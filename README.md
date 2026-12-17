# Conduit Connector Log

A [Conduit](https://conduitdata.io) destination connector that simply logs records.

<!-- readmegen:description -->
## Destination

The destination connector logs records using the built-in Conduit logger.

By default a record is logged **without its key or payload**: only the
operation, a salted hash of the position (`position_hash`), a salted hash of
the key (`key_hash`) and an allowlist of metadata keys are written. This keeps
record data out of logs, which matters because Conduit's default dead-letter
queue writes through this connector. Set `payload: true` to log the full
record.

The hashes are HMAC-SHA-256 under a random salt that is generated when the
connector starts: the same key or position gives the same hash during one run
(so records can be correlated) and a different one after a restart, and a
hash cannot be brute-forced offline from the logs alone.

The metadata that is logged as it is: `opencdc.version`,
`conduit.source.plugin.name`, `conduit.source.plugin.version`,
`conduit.destination.plugin.name`, `conduit.destination.plugin.version`,
`conduit.source.connector.id` and `conduit.dlq.nack.node.id`. Processors can
set the collection and the timestamps from the payload, so `opencdc.collection`
is logged as a salted hash (`opencdc.collection.hash`), and `opencdc.createdAt`
and `opencdc.readAt` only when they are integers (otherwise as a hash). The
value of every other key is dropped and only their number is logged
(`dropped`). For `conduit.dlq.nack.error` the text is never logged, because
error text often echoes the value that failed: only a Go qualifier of a known
package such as `strconv.Atoi` (at most 64 characters, otherwise `redacted`)
and a salted hash of the text are written.

Example log message (default):

```
{"level":"info","position_hash":"9c1f...","operation":"create","key_hash":"5f...","metadata":{"opencdc.version":"v1","opencdc.collection.hash":"c04e...","dropped":1}}
```

Example log message with `payload: true`:

```
{"level":"info","record":{"position":"cjI=","operation":"create","metadata":{"foo":"bar","opencdc.version":"v1"},"key":{"my-id-field":1},"payload":{"before":nil,"after":{"my-payload-field":false}}}}
```

With `payload: true` the full record is logged as before: metadata unfiltered,
and the `position` field is base64 encoded, same goes for a key or payload that
contains raw byte data.

Keep in mind that Conduit's log level needs to be configured lower or equal to
the log level of the connector in order for the records to show up in the logs.

### Known issues

- **Only when using as a [standalone connector](https://conduitdata.io/docs/core-concepts#standalone-connector)**: Messages larger than 64KB will not be logged when using `log.level` as `info`.
  This is a known issue caused by the default buffer value of `go-plugin`. More information can be found in [this comment](https://github.com/ConduitIO/conduit-connector-log/issues/81#issuecomment-2904224580).
<!-- /readmegen:description -->

## Configuration

<!-- readmegen:destination.parameters.yaml -->
```yaml
version: 2.2
pipelines:
  - id: example
    status: running
    connectors:
      - id: example
        plugin: "log"
        type: destination
        settings:
          # The log level used to log records.
          # Type: string
          # Required: no
          level: "info"
          # Optional message that should be added to the log output of every
          # record.
          # Type: string
          # Required: no
          message: ""
          # Log the full record, including key and payload. Disabled by default
          # because log output is commonly shipped to systems that are not
          # authorized to read record data (the default Conduit DLQ writes
          # through this connector). When disabled, only a salted hash of the
          # position and of the key, the operation and an allowlist of safe
          # metadata keys are logged; every other metadata value is dropped.
          # Type: bool
          # Required: no
          payload: "false"
          # Maximum delay before an incomplete batch is written to the
          # destination.
          # Type: duration
          # Required: no
          sdk.batch.delay: "0"
          # Maximum size of batch before it gets written to the destination.
          # Type: int
          # Required: no
          sdk.batch.size: "0"
          # Allow bursts of at most X records (0 or less means that bursts are
          # not limited). Only takes effect if a rate limit per second is set.
          # Note that if `sdk.batch.size` is bigger than `sdk.rate.burst`, the
          # effective batch size will be equal to `sdk.rate.burst`.
          # Type: int
          # Required: no
          sdk.rate.burst: "0"
          # Maximum number of records written per second (0 means no rate
          # limit).
          # Type: float
          # Required: no
          sdk.rate.perSecond: "0"
          # The format of the output record. See the Conduit documentation for a
          # full list of supported formats
          # (https://conduitdata.io/docs/using/connectors/configuration-parameters/output-format).
          # Type: string
          # Required: no
          sdk.record.format: "opencdc/json"
          # Options to configure the chosen output record format. Options are
          # normally key=value pairs separated with comma (e.g.
          # opt1=val2,opt2=val2), except for the `template` record format, where
          # options are a Go template.
          # Type: string
          # Required: no
          sdk.record.format.options: ""
          # Whether to extract and decode the record key with a schema.
          # Type: bool
          # Required: no
          sdk.schema.extract.key.enabled: "true"
          # Whether to extract and decode the record payload with a schema.
          # Type: bool
          # Required: no
          sdk.schema.extract.payload.enabled: "true"
```
<!-- /readmegen:destination.parameters.yaml -->

## How to build?

Run `make build` to build the connector.

## Testing

Run `make test` to run all the unit tests.
