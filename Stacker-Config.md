# Stacker config

## Command line options

Most of these are options for [glog](http://github.com/golang/glog). 

The main config option for stacker is `-config_file`, which points to the configuration file.

```
  -alsologtostderr=false: log to standard error as well as files
  -config_file="/etc/stacker/stacker.toml": path to our config file
  -log_backtrace_at=:0: when logging hits line file:N, emit a stack trace
  -log_dir="": If non-empty, write log files in this directory
  -logtostderr=false: log to standard error instead of files
  -stderrthreshold=0: logs at or above this threshold go to stderr
  -v=0: log level for V logs
  -vmodule=: comma-separated list of pattern=N settings for file-filtered logging
```

## Config file
Stacker uses [toml][] files for its configuration. The format is as follows:

```
[modulename]
module_option = "value"
```

The two modules that must be defined are `stacker` and `docker`

### \[stacker\] options
  * `config_dir`:string - where to look for container config files.
  * `watch`:bool - to watch for and react to changes in files in `config_dir`

### \[docker\] options
  * `socket`:string - the docker socket to connect to.
    - `http:/example.host.local:2375/`
    - `unix:///var/run/docker.sock`

NOTE: at this time, ssl connection to docker socket is not supported. It will be added, though

## example config file
```toml
[stacker]
config_dir = "conf.d"
watch = true

[docker]
socket = "/var/run/docker.sock"
```


[toml]: https://github.com/toml-lang/toml