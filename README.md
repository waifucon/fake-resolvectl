# fake-resolvectl

`fake-resolvectl` provides a small compatibility wrapper for applications that
expect `resolvectl` on systems without systemd-resolved. It translates common
DNS configuration commands to openresolv's `resolvconf` command.

## Installation

Copy `resolvectl` into a directory on `PATH` and make sure it is executable.
For example:

```sh
sudo install -m 0755 resolvectl /usr/local/bin/resolvectl
```

The wrapper always uses `resolvconf` as its backend.

## Supported commands

```text
resolvectl status
resolvectl dns INTERFACE SERVER...
resolvectl domain INTERFACE DOMAIN...
resolvectl revert INTERFACE
resolvectl flush-caches
```

`status` displays `/etc/resolv.conf`. Cache and server-feature reset commands
return successfully because openresolv does not maintain the corresponding
systemd-resolved state.

## License

This project is licensed under the GNU General Public License, version 3.
See [LICENSE.md](LICENSE.md).
