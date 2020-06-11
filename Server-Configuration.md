The sections below outline configuration options for `jotfs`. Run `jotfs -help` for a full list.

## Chunk Size

By default, JotFS targets an average chunk size of 512KiB. This can be overridden with `-chunk_size` flag. It expects an integer in units of KiB, for example, `chunk_size=1024` targets 1MiB chunks.

> Note: once set, the chunk size for a bucket cannot currently be changed.

## Database

JotFS stores metadata in a local SQLite database at `./jotfs.db` by default. The location of this file can be changed using the `-db` flag.

## File versioning

JotFS can store multiple versions of a file with the same name. File versioning is turned off by default, but can be changed by setting the `-enable_versioning` flag.

## Log level

Logs are written as structured JSON to standard error. The available log levels are:

  1. `debug`: typically only used during development
  2. `info`: logs all requests to the server
  3. `warn`: logs client errors (equivalent to HTTP 4xx) and above
  4. `error`: logs only internal errors (equivalent to HTTP 5xx)

The default log level is `warn`, but can be overridden with the `log_level` flag. During development, the `-debug` flag may be passed to write logs in a more human-readable format.

## TLS

Connections between JotFS clients and servers can be secured using TLS. The TLS certificate and key files are set using the `-tls_cert` and `-tls_key` flags.

```
jotfs -tls_cert="server.crt" -tls_key="server.key" <FLAGS...>
```
## Vacuuming

JotFS requires a vacuum process to clean up chunks from files which have been deleted. The vacuum runs automatically every three hours by default. The schedule can be configured using the `-vacuum_schedule` flag.

```
# Run the vacuum process every 90 minutes 
jotfs -vacuum_schedule=90 <FLAGS...>
```
The vacuum schedule can be turned off completely by setting `-disable_vacuum`. Manual vacuums may be initiated using the `jot` client.