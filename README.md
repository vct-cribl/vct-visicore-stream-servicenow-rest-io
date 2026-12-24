# VisiCore - ServiceNow

## About this Pack

Collects ServiceNow tables through the Table API, with one Collector for each of the 23 inputs of the Splunk Add-on for
ServiceNow. The events look the same as those of the add-on, so its field extractions, tags and dashboards keep working.
If you do not use Splunk, the Pack writes JSON instead.

Any other table works too. Clone a Collector and change one line.

**This version is tested against a mock of the API, not yet against a live ServiceNow.**

## Installation

You need Cribl Stream 4.21.0 or later. Use 4.21.2 if you can: it fixes a bug that made a Destination's persistent queue
send some events twice.

1. In Cribl, open **Processing > Packs** and add the Pack.
2. In the Pack, open **Knowledge > Variables** and set the first three variables below.
3. Commit and deploy.

| Variable | Value |
| --- | --- |
| `vct_servicenow_url` | `https://{instance}.service-now.com`, without a slash at the end |
| `vct_servicenow_user` | A user that can read the tables |
| `vct_servicenow_password` | The password of that user. Cribl encrypts it here |
| `vct_index_servicenow` | The Splunk index. `main` by default |
| `vct_enable_splunk_fields` | `true` for the events of the add-on, `false` for JSON |
| `vct_servicenow_page_size` | Records per request. 3000 by default, as in the add-on |

**The user must be able to read every record of a table.** ServiceNow leaves out hidden records without an error, and a
page of only hidden records looks like the end of the table.

### If you use the Splunk add-on today

1. Turn off the inputs of the add-on. Otherwise you get every record twice.
2. Keep the add-on on your search heads. It has the field extractions, tags and lookups.
3. Before the first run, set *Earliest* of each Collector to the time when you turned off its input.

## Usage

### 1. Pick the tables

1. In the Pack, open **Sources > Collectors > REST** and open a Collector.
2. Do a **Preview** run, then turn on the schedule.

| Collector `vct_in_servicenow_…` | Collects |
| --- | --- |
| `incident`, `problem` | Incidents and problems, without the `description` field |
| `change_request`, `change_task` | Changes and their tasks |
| `em_event` | Events of Event Management |
| `sysevent` | System events, such as logins |
| `syslog_transaction` | Who opened which page, and how long it took |
| `syslog` | System log. ServiceNow and Splunk advise `sysevent` instead |
| `sys_audit`, `sys_audit_delete` | Field changes and deleted records of audited tables |
| `cmdb` | Everything in the CMDB |
| `cmdb_ci` | All configuration items |
| `cmdb_ci_server`, `cmdb_ci_vm`, `cmdb_ci_app_server`, `cmdb_ci_db_instance`, `cmdb_ci_infra_service`, `cmdb_ci_service` | One kind of configuration item |
| `cmdb_rel_ci` | Relations between configuration items |
| `cmn_location`, `sys_user`, `sys_user_group`, `sys_choice` | Locations, users, groups, and labels of choice fields |

`cmdb` contains `cmdb_ci`, and `cmdb_ci` contains the six kinds. Pick one level, or you get the same item more than once.

The `datatype` and `sourcetype` of an event are `snow:` and the table, such as `snow:incident`.

### 2. Change what a Collector asks for

Each Collector has one settings line, in **Discover result**:

```json
{ "table": "incident", "time": "sys_updated_on", "exclude": "description", "filter": "active=true^priority=1" }
```

| Key | Meaning |
| --- | --- |
| `table` | The table |
| `time` | The time field that shows what is new |
| `include` | Fields to ask for, separated by commas. Without it, all of them |
| `exclude` | Fields to drop, separated by commas. The label of a field has its own name, such as `dv_state` |
| `filter` | An encoded query. In ServiceNow, filter a list, right-click the filter and select **Copy query**. Do not use `^NQ` |
| `key` | A field that is different for every record. Without it, `sys_id` |
| `event_time` | The field with the time of the event, if that is not `time` |

### 3. Collect another table

1. Clone a Collector and give it a new ID. Every clone remembers its own last record.
2. Change `table` in the settings line. Use `sys_created_on` as `time` for a log, and `sys_updated_on` for records that
   change.
3. If you use another `time` or `key`, add it to **Pagination > Response attributes** with `.value` at the end, such as
   `u_changed_on.value`.

### Where the settings of the add-on are

| Splunk add-on | This Pack |
| --- | --- |
| Interval, 60 seconds | Cron schedule, every 5 minutes |
| Delay, 0 | *Latest*, 5 minutes ago |
| Start date, one week ago | *Earliest*, one week ago. It counts only for the first run |
| Table, time field, included and excluded properties, filter, ID field | The settings line |
| Record count | `vct_servicenow_page_size` |
| Index | `vct_index_servicenow` |
| Checkpoint | **Manage state** in the Collector |
| Basic authentication | `vct_servicenow_user` and `vct_servicenow_password` |
| OAuth | In the Collector, delete the `Authorization` header and set **Authentication** to OAuth |

One input is different on purpose. The add-on follows `em_event` by `time_of_event`, which a monitoring tool sets. This
Pack follows it by `sys_created_on`, so that an event that arrives late is not missed. Its `_time` is still
`time_of_event`.

## How it avoids duplicates and gaps

- A Collector remembers the time and the key of the last record. The next request asks for what comes after it, also when
  many records have the same time.
- It does not page by number. A record that changes while pages are read would move the others, and one would be missed.
- Every run stops 5 minutes behind the clock, so that late records have time to arrive.
- If a request fails, the next run goes on after the last record that arrived.
- One run at a time. A run that takes longer than 5 minutes is not started again beside itself.

If a record changes twice between two runs, you get only the last version. That is how the Table API works, and the add-on
does the same. Use `sys_audit` for every single change.

**Keep these settings if you clone a Collector:** max concurrent runs `1`, skippable on, resume missed runs off, disable
time filter on, and the event breaker buffer timeout at 120 seconds.

Cribl also has a ServiceNow Table API Source, which is quicker to set up. This Pack uses Collectors to continue exactly
after the last record and to wait 5 minutes for late ones.

### Load on ServiceNow

ServiceNow stops a request after about 60 seconds. If you see timeouts, lower `vct_servicenow_page_size`, or use `include`
to ask for fewer fields. Cribl runs 8 scheduled jobs at once by default. If you turn on more than 8 Collectors, raise
**Concurrent job limit** in the Group settings.

## Sample events

The sample is made up. It holds one record each of four tables, as they look after the Event Breaker. The Pipeline needs
the fields that a Collector adds, so do not use it in a Datagen Source.

## Upgrades

See [Upgrade an Existing Pack][upgrade] in the Cribl docs.

## Release Notes

### Version 0.1.0 - 2026-12-23

- Initial release

## Authors

- VisiCore Tech - <CriblPacks@VisiCoreTech.com>

## Contributing to the Pack

Open an issue or a pull request in this repository.

## License

This Pack uses the following license: [Apache 2.0](LICENSE).

[upgrade]: https://docs.cribl.io/stream/packs/#upgrading
