# EventSourcery::Postgres

A PostgreSQL event store and projections adapter for
[EventSourcery](https://github.com/envato/event_sourcery).

## Development Status

EventSourcery::Postgres is in production use at [Envato](https://envato.com).

## Requirements

- Ruby >= 2.6.0
- PostgreSQL

The event store relies on the `uuid-ossp` PostgreSQL extension (enabled
automatically by `EventSourcery::Postgres::Schema.create_event_store`) and the
Sequel `pg_json` extension (loaded automatically when you assign a database
connection in the configuration).

## Installation

Add this line to your application's Gemfile:

```ruby
gem 'event_sourcery-postgres'
```

## Configure

```ruby
EventSourcery::Postgres.configure do |config|
  config.event_store_database = Sequel.connect(ENV.fetch('EVENT_STORE_DATABASE_URL'))
  config.projections_database = Sequel.connect(ENV.fetch('PROJECTIONS_DATABASE_URL'))
end
```

The event store and the projections can use the same database or two
different ones. The events, the aggregates and the `writeEvents` function are
in the event store database. Projector tables and the tracker table are in the
projections database.

In this README, a processor is a projector or a reactor. EventSourcery calls
these event stream processors (ESPs).

| Option | Default | Purpose |
|---|---|---|
| `event_store_database` | `nil` | Sequel connection to the database that holds the events. |
| `projections_database` | `nil` | Sequel connection to the database that holds projector tables and the tracker table. |
| `events_table_name` | `:events` | Name of the events table. |
| `aggregates_table_name` | `:aggregates` | Name of the table that records the current version of each aggregate. |
| `write_events_function_name` | `'writeEvents'` | Name of the database function that writes events. |
| `tracker_table_name` | `:projector_tracker` | Name of the table that records the last event each processor handled. |
| `auto_create_projector_tracker` | `true` | Create the tracker table when a processor starts, if it doesn't exist. |
| `lock_table_to_guarantee_linear_sequence_id_growth` | `true` | Allow only one transaction at a time to write events. See [Event ID ordering](#event-id-ordering). |
| `callback_interval_if_no_new_events` | `10` | Seconds a processor waits for a notification from `writeEvents` before it reads the events table anyway. |
| `projector_transaction_size` | `1` | Number of events a projector processes in one transaction. |
| `on_events_recorded` | no-op | Proc called with the array of events after `EventStore#sink` writes them. |

- Set `tracker_table_name` before `projections_database`. Assigning
  `projections_database` creates the tracker object, which reads
  `tracker_table_name` at that point.
- A larger `projector_transaction_size` means fewer commits when a projector
  catches up. Setting it to the EventSourcery `subscription_batch_size` makes
  each batch of events one transaction.

## Database setup

Create the tables and database functions before storing or projecting events.
Once the databases are configured (see above), create the event store schema:

```ruby
# Creates the events table, the aggregates table, and the `writeEvents`
# database function on the event store database.
EventSourcery::Postgres::Schema.create_event_store
```

Projectors and reactors track their progress in a tracker table. By default
this table is created automatically the first time a processor runs (via the
`auto_create_projector_tracker` config option). To create it explicitly
instead:

```ruby
EventSourcery::Postgres::Schema.create_projector_tracker
```

Both methods take their arguments from the configuration by default. To
override them, `create_event_store` accepts `db:`, `events_table_name:`,
`aggregates_table_name:` and `write_events_function_name:`, and
`create_projector_tracker` accepts `db:` and `table_name:`.

If several processors start at the same time and the tracker table doesn't
exist, more than one can try to create it. The others fail with
`PG::DuplicateTable`, and the default EventSourcery error handler retries
them. Creating the table explicitly avoids these errors.

## Usage

### Event Store

```ruby
require 'securerandom'

ItemAdded = Class.new(EventSourcery::Event)

event_store = EventSourcery::Postgres.config.event_store
item_id = SecureRandom.uuid

event_store.sink(ItemAdded.new(aggregate_id: item_id, body: { 'title' => 'Teapot' }))

event_store.get_next_from(1).each do |event|
  puts event.inspect
end
```

- `get_next_from(id)` returns events with an ID greater than or equal to
  `id`, in ID order. It returns at most 1000 events unless you pass `limit:`.
- `sink` takes one event or an array of events and writes them in one
  transaction. They must belong to the same aggregate.
- `sink(events, expected_version: n)` raises `EventSourcery::ConcurrencyError`
  if the aggregate's current version isn't `n`.

### Projectors & Reactors

```ruby
UserSignedUp = Class.new(EventSourcery::Event)
SignUpEmailSent = Class.new(EventSourcery::Event)

class ItemProjector
  include EventSourcery::Postgres::Projector

  table :items do
    column :item_uuid, 'UUID NOT NULL'
    column :title, 'VARCHAR(255) NOT NULL'
  end

  project ItemAdded do |event|
    table(:items).insert(item_uuid: event.aggregate_id,
                         title: event.body.fetch('title'))
  end
end

# ItemAdded is defined in the Event Store example.
# UserMailer stands for your application's mailer.
class UserEmailer
  include EventSourcery::Postgres::Reactor

  emits_events SignUpEmailSent

  process UserSignedUp do |event|
    emit_event SignUpEmailSent.new(aggregate_id: event.aggregate_id,
                                   body: { 'email' => event.body.fetch('email') }) do |body|
      UserMailer.signed_up(body.fetch('email')).deliver
    end
  end
end

EventSourcery::EventProcessing::ESPRunner.new(
  event_processors: [ItemProjector.new, UserEmailer.new],
  event_source: EventSourcery::Postgres.config.event_source
).start!
```

- When a processor starts, it creates each table declared with `table` if the
  table doesn't exist. Inside a handler, `table(:name)` returns the Sequel
  dataset for that table.
- A projector processes each group of `projector_transaction_size` events
  and updates the tracker in one transaction.
- A reactor can only emit the event types listed in `emits_events`. Others
  raise `EventSourcery::Postgres::Reactor::UndeclaredEventEmissionError`.
- `emit_event` calls its block with the new event's body, then writes the
  event. The new event's `causation_id` is the UUID of the event being
  processed, and its `correlation_id` is copied from that event.
- `ESPRunner#start!` runs each processor in its own child process and waits.
  When the runner's process receives `TERM` or `INT`, the runner stops the
  child processes and exits. See
  [Running Multiple ESPs](https://github.com/envato/event_sourcery#running-multiple-esps)
  in the EventSourcery README.

### Event ID ordering

Processors read events in ID order and remember the last ID they handled.
PostgreSQL takes an ID from the sequence when a row is inserted, but the row
is visible to other connections only after its transaction commits. With
several writers, an event with a higher ID can be visible before one with a
lower ID. A processor reading at that moment skips the lower ID and never
returns to it.

`lock_table_to_guarantee_linear_sequence_id_growth` prevents this. Despite its
name, it doesn't lock a table. The `writeEvents` function takes a
transaction-level advisory lock with key `-1`,
so only one transaction at a time writes events, which limits write
throughput. Turn it off only if events are never written by more than one
transaction at a time. Don't use advisory lock key `-1` for anything else in
the event store database.

`script/demonstrate_event_sequence_id_gaps.rb` shows concurrent writers making
events visible out of ID order.

## Development

You need a PostgreSQL server. The tests connect to the
`event_sourcery_test` database at `POSTGRESQL_URL`, which defaults to
`postgres://127.0.0.1:5432/`. The tests append the database name to it, so
the URL must end with `/`.

`bin/setup` installs dependencies and recreates `event_sourcery_test` using
`dropdb` and `createdb`. To use a PostgreSQL container instead:

```sh
docker run --rm -d -p 25432:5432 -e POSTGRES_PASSWORD=secretdb -e POSTGRES_DB=event_sourcery_test postgres
export POSTGRESQL_URL=postgres://postgres:secretdb@localhost:25432/
```

Run `bundle exec rake` to run the tests and RuboCop. Run `bin/console` for an
interactive prompt with the gem loaded.

To install this gem onto your local machine, run `bundle exec rake install`.

To release a new version:

1. Update the version number in `lib/event_sourcery/postgres/version.rb`
   and move the Unreleased entries in `CHANGELOG.md` under the new version.
2. Get this change onto main via the normal PR process.
3. Run `bundle exec rake release`. This creates a git tag for the version,
   pushes it to GitHub, and uploads the gem to rubygems.org.

## Contributing

Bug reports and pull requests are welcome on GitHub at https://github.com/envato/event_sourcery-postgres.

## License

The gem is available as open source under the terms of the
[MIT License](LICENSE.txt).
