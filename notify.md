# notify

Notification matchers. Proxmox VE 9.3 accepts a nested JSON expression so one matcher can combine several conditions.

## Usage

```bash
pvecli notify matchers list
pvecli notify matchers create <name> [flags]
pvecli notify matchers update <name> [flags]
pvecli notify matchers delete <name>
```

## Nested expression

`--expression` is inline JSON and cannot be combined with `--mode`, `--match-field`, `--match-severity`, `--match-calendar`, or `--invert-match`.

```bash
pvecli notify matchers create backup-hours \
  --expression '<json>' \
  --target mail-ops
```

The JSON is the nested expression stored by the API. It can represent the same conditions as the flat fields, including a group that matches when only one of its rules matches. One 9.3 example is a single matcher for backup notifications that are sent during business hours or have a high severity. Copy the expression from the matcher editor, or build it to match the notification expression schema. Do not combine `--expression` with the flat match flags.

## Flat rules

When no expression is set, the older fields still work. `--mode any` matches when one rule matches. `--mode all` requires every rule.

```bash
pvecli notify matchers create ceph-errors \
  --mode all \
  --match-field exact:type=ceph \
  --match-severity error \
  --target mail-ops

pvecli notify matchers update ceph-errors --disable
pvecli notify matchers delete ceph-errors
```

| Flag | Description |
|------|-------------|
| `--expression` | Nested match expression as JSON |
| `--mode` | `all` or `any` |
| `--target` | Notification targets |
| `--comment` | Comment |
| `--match-field` | Field match, for example `exact:type=vzdump` |
| `--match-severity` | Severities to match |
| `--match-calendar` | Calendar match |
| `--disable` | Disable the matcher |
| `--invert-match` | Invert the whole matcher |

## Confirmation

`create` does not ask. `update` and `delete` ask first, because alerts may stop reaching their
target: `Change notification matcher ceph-errors (disable)? Alerts may stop reaching their target.` and
`Delete notification matcher ceph-errors?`. Without a terminal, or with `-o json`/`-o yaml`, they
refuse unless `--yes` (`-y`) is given.

## API endpoints

```text
GET    /api2/json/cluster/notifications/matchers
POST   /api2/json/cluster/notifications/matchers
PUT    /api2/json/cluster/notifications/matchers/{name}
DELETE /api2/json/cluster/notifications/matchers/{name}
```

## Required permissions

- `create`/`update`/`delete`: `Mapping.Modify` on `/mapping/notifications`

## See also

- [backup](backup) - `--notification-mode none` skips mail for one manual backup
