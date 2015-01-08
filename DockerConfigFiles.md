# Configure your containers

Stacker will read (recursively) all `.toml` files in the directory specified in the `[stacker]` config section `config_dir`. The default is `conf.d`

The format is [toml][]

## General format

The format is `[[container]]`, `[[image]]`, or `[[registry]]` followed by the options for said section.

## Container
### \[\[container\]\] options
  * `name`:string - name of the container. This is a mandatory field.
  * `hostname`:string - hostname of the container.
  * `user`:string - user to run as in the container.
  * `memory`:string - memory limits to place on the container. minimum of 512K.
  * `cpu_shares`:int - relative weight of CPU usage vs other containers.
  * `cpu_set`:string - CPU's in which to allow execution (0-3, 0,1)
  * `attach`:list - attach to `stdin`, `stdout`, `stderr`
  * `expose`:list - expose a port from the container. This does not publish it to the host.
  * `tty`:bool - allocate a pseudo-tty.
  * `env`:list - list of environment variables. `["FOO=bar", "FOO2=baz"]`
  * `cmd`:list - docker CMD list.
  * `image`:string - docker image to use.
  * `volumes`:list - list of volumes.
  * `workdir`:string - working directory inside the container.
  * `entrypoint`:list - overwrite the default entrypoint set by the image.

  * `cap_add`:list - add Linux capabilities.
  * `cap_drop`:list - drop Linux capabilities.
  * `cid_file`:string - write the container ID to the file.
  * `lxc_conf`:list - add custom lxc options.
  * `privileged`:bool - give extended privileges to this container.
  * `publish`:list - publish a container᾿s port to the host. (format: ip:hostPort:containerPort | ip::containerPort | hostPort:containerPort | containerPort)
  * `publish_all`:bool - publish all exposed ports to the host interfaces.
  * `link`:list - add link to another container (name:alias)
  * `dns`:list - set custom dns servers for the container.
  * `dns_search`:list - set costom dns search domain for the container.
  * `volumes_from`:list - mount all volumes from the given container(s).
  * `net`:string - set the Network mode for the container. (`bridge`, `none`, `container:<name|id>`, `host`)  [ref](http://docs.docker.com/reference/run/#network-settings)
  * `remove`:bool - are we allowed to remove this container? NOTE: this differs from the `docker run` option.

#### Example \[\[container\]\]
```toml
[[container]]
name = "stacker_test"
publish = ["8001:8001"]
image = "ubuntu:latest"
cmd = ["/bin/true"]
state = "running"
```

### \[\[image\]\] options
  * `name`:string - name of the image. This is a mandatory field.
    - example: "debian:8" or "yourname/yourapp:tag"
  * `state`:string - valid values are:
    - `present`
    - `updated`
    - `removed`

#### Example \[\[image\]\]
```toml
[[image]]
name = "ubuntu:latest"
state = "present"
```


[toml]: https://github.com/toml-lang/toml