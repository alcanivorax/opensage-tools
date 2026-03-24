# opensage-tools

<p align="center">
  <img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="License">
  <img src="https://img.shields.io/github/stars/alcanivorax/opensage-tools" alt="Stars">
</p>

Official toolset for [OpenSage CLI](https://github.com/alcanivorax/opensage) — a curated collection of shell-powered tools that extend the assistant with real system capabilities.

## Quick start

```sh
# Install a single tool
/add git_status

# Install all tools at once
/add

# Install from this repo explicitly
/add alcanivorax/opensage-tools git_commit
```

---

## Tool catalogue

### Git

| Tool           | Description                                           |
| -------------- | ----------------------------------------------------- |
| `git_status`   | Show working tree status                              |
| `git_log`      | Recent commit graph (last 20)                         |
| `git_diff`     | Show unstaged changes, optionally for a specific file |
| `git_commit`   | Stage all changes and commit with a message           |
| `git_push`     | Push to a remote and branch                           |
| `git_pull`     | Pull latest changes from upstream                     |
| `git_branch`   | List all local and remote branches                    |
| `git_checkout` | Switch to or create a branch                          |
| `git_stash`    | Push, pop, list, or drop the stash                    |

**Example**

```
/add git_status
/add git_commit
/add git_log
```

---

### Docker

| Tool             | Description                                 |
| ---------------- | ------------------------------------------- |
| `docker_ps`      | List running containers                     |
| `docker_images`  | List local images                           |
| `docker_logs`    | Tail logs from a container                  |
| `docker_stop`    | Stop a container                            |
| `docker_restart` | Restart a container                         |
| `docker_stats`   | Live CPU/memory snapshot for all containers |

---

### NPM

| Tool           | Description                                             |
| -------------- | ------------------------------------------------------- |
| `npm_install`  | Install packages with optional flags (`-D`, `-g`, etc.) |
| `npm_run`      | Run a script from `package.json`                        |
| `npm_outdated` | Show outdated dependencies                              |
| `npm_audit`    | Run a security vulnerability audit                      |

---

### Search & Files

| Tool          | Description                                                 |
| ------------- | ----------------------------------------------------------- |
| `search_code` | Grep pattern search across source files with line numbers   |
| `find_files`  | Find files by name pattern, skips `.git` and `node_modules` |
| `count_lines` | Count lines, words, and chars in a file or glob             |
| `diff_files`  | Unified diff between two files                              |
| `sort_lines`  | Sort lines in a file (alpha, numeric, reverse, unique)      |
| `csv_preview` | Preview first N rows of a CSV file in aligned columns       |

---

### Network

| Tool         | Description                                 |
| ------------ | ------------------------------------------- |
| `http_get`   | HTTP GET with status code and timing        |
| `http_post`  | HTTP POST with JSON body                    |
| `ping_host`  | Ping a host for connectivity and latency    |
| `dns_lookup` | Resolve DNS records (A, MX, NS, TXT, CNAME) |
| `open_ports` | List all TCP ports currently listening      |

---

### System

| Tool             | Description                                      |
| ---------------- | ------------------------------------------------ |
| `disk_usage`     | Disk usage for a path + filesystem summary       |
| `list_processes` | Find running processes by name/keyword           |
| `kill_process`   | Terminate a process by PID                       |
| `system_info`    | CPU, memory, OS, and uptime overview             |
| `env_get`        | Look up environment variables by name or keyword |

---

### Data & Transform

| Tool            | Description                                               |
| --------------- | --------------------------------------------------------- |
| `json_query`    | Query or pretty-print JSON using `jq`                     |
| `base64_encode` | Encode a string to base64                                 |
| `base64_decode` | Decode a base64 string                                    |
| `sha256`        | SHA-256 hash of text or a file                            |
| `md5`           | MD5 hash of text or a file                                |
| `yaml_to_json`  | Convert a YAML file to formatted JSON                     |
| `json_to_yaml`  | Convert a JSON file to YAML                               |
| `url_encode`    | URL-encode a string for query parameters                  |
| `jwt_decode`    | Decode a JWT token header and payload (no verification)   |
| `regex_test`    | Test a regex against a string, return all matches         |
| `calc`          | Evaluate a mathematical expression (`2**32`, `sqrt(144)`) |
| `color_convert` | Convert a hex colour to RGB and HSL                       |

---

### Productivity

| Tool          | Description                                            |
| ------------- | ------------------------------------------------------ |
| `weather`     | Current conditions + 3-day forecast via `wttr.in`      |
| `ip_info`     | Geolocation and ISP info for any IP (or your own)      |
| `timestamp`   | Current time in ISO 8601, Unix epoch, and local format |
| `uuid`        | Generate one or more random UUIDs (v4)                 |
| `qr_code`     | Generate a QR code PNG for any URL or text             |
| `lorem_ipsum` | Generate placeholder Lorem Ipsum text                  |
| `cron_next`   | Show the next 5 run times for a cron expression        |

---

## How tools work

Each tool in `tool.json` has three parts:

```json
{
  "name": "my_tool",
  "description": "What the tool does — the LLM reads this.",
  "input_schema": {
    "type": "object",
    "properties": {
      "param": {
        "type": "string",
        "description": "Parameter description"
      }
    },
    "required": ["param"]
  },
  "executor": {
    "type": "shell",
    "command": "some-cli-command ${input.param} 2>&1"
  }
}
```

When the LLM calls a tool, opensage:

1. Validates the input against `input_schema`
2. Substitutes `${input.field}` placeholders in the command — each value is **single-quote escaped** to prevent injection
3. Runs the command via `child_process.exec` with a 30-second timeout
4. Returns stdout/stderr back to the model as the tool result

### Substitution rules

| Template        | Input value   | Becomes               |
| --------------- | ------------- | --------------------- |
| `${input.city}` | `"London"`    | `'London'`            |
| `${input.msg}`  | `"fix 'bug'"` | `'fix '\''bug'\'''`   |
| `${input.opt}`  | `undefined`   | `` (empty, no quotes) |

Optional parameters should be left out of `required`. When omitted, they expand to an empty string and most CLI tools ignore trailing empty arguments.

---

## Adding your own tools

1. Fork this repo
2. Add entries to `tool.json` — name, description, input_schema, and executor
3. Test the executor shell command manually first
4. Publish to GitHub — opensage fetches `tool.json` from the `main` or `master` branch

```sh
# Install from your own fork
/add yourname/your-tools-repo my_tool
```

---

## Dependencies

Some tools require external CLI tools or Python packages to be installed:

| Tool                                                                             | Requires                                    |
| -------------------------------------------------------------------------------- | ------------------------------------------- |
| `json_query`                                                                     | `jq`                                        |
| `yaml_to_json`, `json_to_yaml`                                                   | Python 3 + `pyyaml`                         |
| `qr_code`                                                                        | Python 3 + `qrcode` (falls back to API)     |
| `cron_next`                                                                      | Python 3 + `croniter`                       |
| `jwt_decode`, `calc`, `regex_test`, `color_convert`, `lorem_ipsum`, `url_encode` | Python 3 (stdlib only)                      |
| `docker_*`                                                                       | Docker daemon running                       |
| `dns_lookup`                                                                     | `dig` (or `nslookup` as fallback)           |
| `open_ports`                                                                     | `ss` (or `netstat` as fallback)             |
| `image_info`                                                                     | `file` + `identify` (ImageMagick) or Pillow |

All git, npm, and network tools only require standard CLI tools available on any developer machine.

---

## License

MIT
