The `jot` client CLI is used to interact with a JotFS server. For a full list of commands run `jot help`.

`jot` configuration may be set with command line options, or with a config file.

## Config file

`jot` can read its configuration from a file located at `$HOME/.jot/config.toml` or at the file specified by setting the `$JOT_CONFIG_FILE` environment variable. The config file may have multiple profiles for connecting to different JotFS servers. The `default` profile is used by default, but this can be changed using the `--profile` option.

Example `config.toml`:
```toml
[[profile]]
name = "default"
endpoint = "https://jotfs.example.com"

[[profile]]
name = "testing"
endpoint = "http://localhost:6777"
tls_skip_verify = true
```

## Reference

```
NAME:
   jot - A CLI tool for working with a JotFS server

USAGE:
   jot [global options] command [command options] [arguments...]

DESCRIPTION:
   
   jot will look for its configuration file at $HOME/.jot/config.toml 
   by default. Alternatively, its path may be specified by setting the 
   JOT_CONFIG_FILE environment variable, or with the --config option.
   The server endpoint URL may be overridden with the --endpoint option.

COMMANDS:
   cp       copy files to / from JotFS
   ls       list files
   rm       remove files
   admin    server administration commands
   version  output version info
   help, h  Shows a list of commands or help for one command

GLOBAL OPTIONS:
   --config value     path to config file
   --profile value    config profile to use (default: "default")
   --endpoint value   set the server endpoint
   --tls_skip_verify  skip TLS certificate verification (default: false)
   --help, -h         show help (default: false)
```