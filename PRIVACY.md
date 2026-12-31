# ThreadHaul privacy policy

Effective date: 31 December 2026

This policy covers the ThreadHaul service (`ThreadHaulDaemon.exe`, and `threadhauld` on Linux), its web dashboard, the optional controller (`ThreadHaulController.exe`) and their installers.

## Summary

- ThreadHaul keeps its data on the computer where it runs.
- The ThreadHaul project receives nothing. There is no telemetry sent to us, and no analytics, advertising, account, crash reporting or automatic update check.
- Data leaves the computer only if an administrator sets up an alert webhook, a controller, or a tool that collects the logs or metrics.

## Who is responsible for the data

The person or organisation that installs and configures ThreadHaul (the "operator") decides what it monitors, where data is sent and how long it is kept. The project's maintainers have no access to it.

## What is recorded on the computer

| Where | What | On by default |
|---|---|---|
| Activity log: `C:\ProgramData\ThreadHaulDaemon\logs\threadhaul.jsonl` (Linux: `/var/log/threadhaul/threadhaul.jsonl`) | Process names and process IDs; CPU, memory and I/O readings for critical processes; the state and priority changes ThreadHaul makes; process starts, exits and exit codes; commands and role changes made by operators; configuration reloads and errors; service events. If identity pinning is configured, also the file path and publisher of a program that fails the check. | Yes |
| Windows Event Log, *Application* log, source `ThreadHaulDaemon` (Linux: the system journal) | Process names and IDs, the action taken, and service errors | Yes |
| Configuration: `C:\ProgramData\ThreadHaulDaemon\config.json` (Linux: `/etc/threadhaul`) | Your settings, including program names and any paths, user names or command-line text you put in matching rules | Yes |
| Controller log: `controller.jsonl` in the folder the controller is started from, or the path given with `--log` | Server names and network addresses, connections and rejected connections, and the heartbeats, events and command results received from servers | Only if you run the controller |

The dashboard also shows every running process with its path, CPU and memory use. That list is read live and is not saved.

ThreadHaul does not record the contents of documents, keystrokes, screens, browsing or network traffic. It has no field for personal details, but process names, file paths and server names can contain them, for example a user name inside a folder path.

## What can leave the computer

All of these are off until an administrator configures them.

| Feature | What is sent | Where | Protection |
|---|---|---|---|
| Alert webhook (`alerts.webhook_url`) | When a batch process is suspended: its name and ID, the critical process ID, the action, the old and new state, CPU percentage and trigger. The receiver also sees the sender's IP address. | The URL you enter | Encrypted if the URL starts with `https://`. An `http://` URL is not encrypted. |
| Controller (`coordination`) | Server name; pressure and thresholds; names, IDs and state of critical and batch processes; configured signals, groups and schedules; state changes; results of commands | The controller you run | Both sides prove they know a shared token, then traffic is encrypted with AES-256-GCM. The server name is sent before encryption starts. |
| Metrics (`metrics`) | The same kind of process and machine figures, for Prometheus | Served only on `127.0.0.1`. A collector you run may send them on. | Optional access token |

**Exports.** The dashboard can save log entries as a CSV file through your browser. The file goes where you save it, and ThreadHaul does not track or delete it.

**Processors.** The project uses no processors and shares no data with third parties. If you point a webhook at an outside service, such as a chat or incident tool, or forward logs or metrics to one, that provider handles the data under its own terms and privacy policy. Choosing it is the operator's responsibility.

## Secrets

- The webhook URL, controller token and metrics token are stored in the configuration file. They are plain text unless you encrypt them with the `protect-secret` command, which uses Windows DPAPI (on Linux, AES-256-GCM with a key kept on the machine). An administrator of that computer can still decrypt them.
- The dashboard's access key is random, expires after 30 minutes without use or 12 hours in total, and is held in the browser tab's session storage. ThreadHaul sets no cookies.

## How long data is kept, and how to delete it

- **Activity log:** limited by size, not by age. By default the current file grows to 50 MB and 5 older files are kept; the oldest is then deleted. Change this with `logging.max_file_size_mb` and `logging.max_rotated_files`.
- **Windows Event Log and system journal:** kept according to the operating system's own settings.
- **Controller log:** has no automatic limit. Delete or archive it yourself while the controller is stopped.
- **Data already sent** to a webhook, controller or collector is kept by whoever runs it. Ask them to delete it.
- **Uninstalling** keeps the configuration and logs, so that a reinstall can use them. To delete them on Windows, uninstall ThreadHaul and then delete `C:\ProgramData\ThreadHaulDaemon`. On Linux, delete `/etc/threadhaul` and `/var/log/threadhaul`. If you changed `logging.log_path`, delete that log too. Event Log entries are removed by clearing the *Application* log, which also clears other programs' entries.

## Consent and your controls

Installing and starting ThreadHaul starts the local recording described above. The features that send data stay off until an administrator turns them on, and can be turned off again at any time. ThreadHaul does not show a consent prompt to other people who use the computer. If your law or workplace rules require you to inform them or get their consent, the operator must do that.

Administrators can:

- stop recording every reading with `telemetry.log_samples: false`;
- leave `alerts.webhook_url` empty, and `coordination.enabled` and `metrics.enabled` set to `false`, so that nothing is sent or served to collectors;
- turn the dashboard off with `dashboard.enabled: false`;
- choose which programs are watched, and turn off `auto_protect`;
- read, copy or delete the log files at any time;
- stop or uninstall the service.

If ThreadHaul runs on a computer that someone else manages, send requests to see or delete data to that operator. The project holds no data and cannot answer them.

## Changes and contact

Changes to this policy are published at this address, and the effective date above is updated. The file's history shows every earlier version.

For questions, open an issue at <https://github.com/Hikunokyojin/ThreadHaul-Daemon/issues>. Issues are public, so do not include logs or personal information. Report security problems privately, as described in [SECURITY.md](https://github.com/Hikunokyojin/ThreadHaul-Daemon/blob/main/SECURITY.md).
