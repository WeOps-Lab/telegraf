# BKLite Script Input Plugin

The `bklite_script` plugin runs a user-provided script on each collection
interval and parses **Prometheus text exposition** from stdout. It is the
BlueKing Lite script-monitoring input.

`inputs.exec` is unchanged.

BKLite child configs should only set the user-facing fields below. Sandbox
limits and root policy are **fixed in the plugin** (not toggles). Optional
`timeout` is capped at interval-1s.

## Global configuration options <!-- @/docs/includes/plugin_config.md -->

In addition to the plugin-specific configuration settings, plugins support
additional global and plugin configuration settings. These settings are used to
modify metrics, tags, and field or create aliases and configure ordering, etc.
See the [CONFIGURATION.md][CONFIGURATION.md] for more details.

[CONFIGURATION.md]: ../../../docs/CONFIGURATION.md#plugins

## Configuration

```toml @sample.conf
# BKLite script monitoring: run a user script on each collection interval
# and collect Prometheus text metrics from stdout. Gather never fails the
# Telegraf pipeline; failures are reported via bklite_script health metrics.
#
# Platform-enforced (not configurable in this plugin):
#   - timeout is capped at interval-1s (default = cap; set interval >= 10s)
#   - Linux: empty run_as inherits the Telegraf process user (including root);
#     explicit non-root run_as drops privileges; explicit root / uid 0 is refused
#   - Linux: CPU / memory / process limits (cgroup v2 and/or setrlimit)
#   - per-instance file lock (no overlapping runs)
#   - script body is never placed in process argv
[[inputs.bklite_script]]
  ## Collection interval. Must be at least 10s. Default remains 60s.
  interval = "60s"

  ## Optional script timeout. Unset or "0s" keeps interval-1s (same as
  ## previous behavior). Effective timeout is min(timeout, interval-1s);
  ## values above the cap are clamped and logged once at startup.
  # timeout = "30s"

  ## Optional name used as the "script" tag on health and parsed metrics.
  # script_name = ""

  ## Interpreter used to execute the materialized script file (argv[0]).
  ## The script body is written to a private temp file. Default on Unix:
  ## "/bin/sh". On Windows this is required when using script / script_env.
  ## Windows: temp file suffix follows the interpreter (powershell/pwsh →
  ## .ps1, cmd → .cmd, python → .py). powershell/pwsh get
  ## -NoProfile -ExecutionPolicy Bypass -File; cmd gets /C. Flags already
  ## present in params are not repeated.
  # interpreter = "/bin/sh"

  ## Extra interpreter arguments (before the script path, or before -File
  ## /C on Windows). Example: params = ["-u"]
  # params = []

  ## Directory for the private temp script and lock file. Default is
  ## $TMPDIR/bklite_script. On Windows, a path under \Windows\SystemTemp
  ## or \Windows\Temp is replaced with %ProgramData%\bklite_script
  ## (fallback: the user cache dir).
  # run_dir = ""

  ## Inline script body (preferred). Never appears in `ps` argv.
  script = """
  echo 'my_metric 1'
  """

  ## Alternative: environment variable whose value is the script body.
  ## The variable is stripped from the child environment.
  # script_env = "BKLITE_SCRIPT_BODY"

  ## command / commands / script_file are not supported (exec argv bypass).
  ## Provide the script body via script or script_env only.

  ## Secrets for the child as "KEY=value". Do not put secrets in argv.
  # environment = ["TOKEN=secret"]

  ## Linux: optional account to run the script as. Empty or blank inherits
  ## the Telegraf process user, including root. Set a non-root account to
  ## drop privileges when Telegraf is root. Names that resolve to uid 0
  ## (including "root") are still refused at startup.
  ## Windows: ignored; run the Telegraf service under the desired account.
  # run_as = "telegraf"
```

### User-facing fields

| Field | Notes |
|-------|--------|
| `interval` | Required, **≥ 10s**. Telegraf collection interval for this input. Default example is 60s. |
| `timeout` | Optional. Unset or `0` uses `interval - 1s`. Effective value is `min(timeout, interval - 1s)`. |
| `script` / `script_env` | Script body. Written to a private file; **not** in argv. |
| `interpreter` / `params` | How the file is executed. |
| `environment` | Secrets (`KEY=value`) for the child. |
| `run_as` | Linux: empty inherits the process user (including root); a non-root user drops privileges. Windows: not supported (service account). |

### Platform-enforced behavior (fixed)

- **Timeout cap** = `interval - 1s`. Configured `timeout` cannot exceed this.
  Unset or `0` keeps that default (same as previous behavior). Exceeding the
  cap is clamped and logged once at Init.
- **Linux `run_as`**: Empty or blank `run_as` inherits the Telegraf process
  user, including root. There is still no `allow_root` flag: `run_as = "root"`
  or any account whose uid is 0 is refused at Init. When Telegraf is root and
  `run_as` is a non-root account, the child is launched with `setuid`/`setgid`.
  A non-root Telegraf process with empty `run_as` stays that user and does not
  escalate.
- **Linux resource limits** (always applied, no disable flag):
  - memory: 256MiB (`cgroup v2 memory.max` when writable, plus `RLIMIT_AS`)
  - CPU time: `RLIMIT_CPU` equal to the effective timeout (seconds)
  - processes: 64 via `cgroup v2 pids.max` when writable; if cgroup setup
    fails, `RLIMIT_NPROC=256` (per-UID ceiling) is applied so a fork bomb
    cannot unbounded-spawn. Windows has no CPU/memory/nproc quotas.
  - Linux applies the promised rlimits in the child with `/usr/bin/prlimit`
    (util-linux, fixed path) before exec. If that binary is missing, the
    gather fails with exit 127, the script is not started, and the agent
    continues.
- **Lock**: exclusive per-instance file lock; overlapping gathers are skipped
  (`exit_code = 125`).
- **Output caps**: 50 Prometheus series and 64KiB stdout.

Windows: no user switch and no cgroup/setrlimit; timeout kill is
`Process.Kill()` (best-effort). Run the Telegraf service under the desired
account.

### How the script is launched

```text
Unix:
  <interpreter> [params...] <private_script_path>

Windows PowerShell:
  powershell.exe -NoProfile -ExecutionPolicy Bypass [params...] -File <path>.ps1

Windows cmd:
  cmd.exe [params...] /C <path>.cmd
```

On Windows the temp file also gets a matching suffix (`.ps1` / `.cmd` / `.py`).
The default `run_dir` is not placed under `Windows\SystemTemp` or
`Windows\Temp`; `%ProgramData%\bklite_script` is used instead.

Secrets belong in `environment`, not in a `bash -c '...'` command string.

## Metrics

Business samples from script stdout use the **Prometheus metric name as the
Telegraf measurement** (e.g. stdout `host_cpu_usage_percent 42` → measurement
`host_cpu_usage_percent`, not `prometheus` / `prometheus_host_cpu_usage_percent`).
Untyped samples use field `value`; `# TYPE … gauge|counter` uses `gauge` or
`counter`. This does not require `name_prefix`.

Health measurement `bklite_script` (Prometheus names `bklite_script_*`) is
emitted separately:

- `up` — 1 if the script exited 0 and parsed without error, else 0
- `duration_seconds` — wall time of this gather
- `exit_code` — process exit code, or `124` (timeout), `125` (lock busy),
  `127` (failed to start)
- `parse_errors` — 1 if Prometheus parsing failed, else 0
- `truncated` — 1 if stdout or series count was capped

Tag: `script` = `script_name` (or `default`).

## Example

```toml
[[inputs.bklite_script]]
  interval = "60s"
  script_name = "disk_check"
  run_as = "telegraf"
  interpreter = "/bin/sh"
  environment = ["TOKEN=secret"]
  script = '''
echo '# TYPE my_free_bytes gauge'
echo 'my_free_bytes 123'
  '''
```
