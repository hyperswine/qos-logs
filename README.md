# Logs

A QOS desktop app: the system log: the recent lines of each severity, newest last.

It is an ordinary QOS SDK project (see QOS `docs/2026-12-18-REAL-APPS.md`):
it builds with the installed SDK alone (0.9.5) and imports only the public
`qos/desktop` and `qos/ui` modules.

Permissions (`qos.toml`): `"/sys/log" = "read"`. A job outside them is refused with a
message saying what to add.

```sh
qos build                                       # build/logs.qa
qos disk create data/test.disk                  # once
qos disk add data/test.disk build/logs.qa       # installs /apps/logs.qa
qos run data/test.disk
```

Keys: N, W, E and H show the normal, warning, error and host logs; arrows, PgUp/PgDn and the wheel scroll; R reads again.
