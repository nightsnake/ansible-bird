# ansible-bird

Ansible role to install and configure the [BIRD](https://bird.network.cz/) Internet Routing Daemon.

BIRD 1.x reached end of life at the end of 2023. This role installs the current BIRD release shipped by each target's official repositories — `bird2` (BIRD 2.x) on Debian/Ubuntu and `bird` (BIRD 3.x) on the RHEL family via EPEL — and configures a single `bird` daemon that handles both IPv4 and IPv6. No third-party repository or signing key is required.

## Requirements

- Ansible >= 2.10
- A supported target:
  - Debian 11 / 12 / 13 (bird2 from the Debian archive)
  - Ubuntu 20.04 / 22.04 / 24.04 (bird2 from `universe`)
  - RHEL / Rocky / AlmaLinux / CentOS Stream 8 / 9 (bird 3.x from EPEL)

## Role Variables

| Variable           | Default                       | Description                                                              |
| ------------------ | ----------------------------- | ------------------------------------------------------------------------ |
| `bird_package_state` | `present`                   | Desired state of the BIRD package.                                       |
| `bird_service_name`  | `bird`                      | systemd unit name of the BIRD daemon.                                    |
| `bird_conf_dir`      | `/etc/bird` (Debian) / `/etc` (RedHat) | Directory that holds the configuration file (set per OS family). |
| `bird_config_file`   | `{{ bird_conf_dir }}/bird.conf` | Absolute path of the configuration file.                            |
| `bird_router_id`     | primary IPv4 address        | Router ID (must be an IPv4 address).                                     |
| `bird_includes`      | `[]`                        | List of configuration snippets to `include` verbatim.                    |
| `bird_filters`       | `{}`                        | Mapping of filter name -> filter body.                                   |
| `bird_protocols`     | kernel + device             | Mapping of protocol type -> body string, or name -> body dict for multiple instances of one type. |
| `bird_packages`      | `[bird2]` / `[bird]`        | Package(s) to install (set per OS family).                               |

The default `bird_protocols` renders a minimal `kernel` and `device` protocol so that BIRD starts cleanly. Override it with your own BGP/OSPF/Babel/RIP protocols.

`bird_includes`, `bird_filters` and `bird_protocols` accept the same values, but as top-level variables rather than a per-daemon `bird_configs` list (which existed only to drive the separate bird/bird6 daemons of BIRD 1).

## Example Playbook

```yaml
- name: Install and configure BIRD
  hosts: routers
  become: true
  roles:
    - role: ansible-bird
      bird_router_id: 192.0.2.1
      bird_protocols:
        kernel:
          kernel4:
            scan time 60;
            ipv4 {
              import all;
              export all;
            };
        static:
          static4:
            ipv4;
            route 203.0.113.0/24 reject;
```

## Handling configuration changes

The role validates the generated configuration with `bird -p -c` *before* it is written, and only restarts the daemon when the rendered configuration actually changes (via a handler flushed after validation). A syntax error in a supplied protocol therefore fails the run without touching the running daemon.

## License

Apache-2.0
