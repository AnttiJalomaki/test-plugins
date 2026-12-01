# systemd integration

## Startup ordering through `wg-quick.target`

Enabling a `wg-quick@.service` instance links it into `wg-quick.target` and
orders its startup before the target (1.0.20260223).

Use `Wants=` and `After=` in a dependent unit to pull in the target and wait
for the linked instances' start jobs to finish.

```ini
[Unit]
Wants=wg-quick.target
After=wg-quick.target
```
