# OpenSage Tools

Official toolset for [OpenSage CLI](https://github.com/alcanivorax/opensage).

## Installation

```bash
# From default repo
/add filesystem

# Install all tools
/add git
/add docker
/add npm
```

## Available Tools

| Tool         | Description                                       |
| ------------ | ------------------------------------------------- |
| `filesystem` | File operations - read, write, delete, copy, move |
| `git`        | Git operations - status, commit, push, pull       |
| `docker`     | Docker container management                       |
| `npm`        | NPM package manager                               |
| `grep`       | Pattern search in files                           |
| `process`    | Process management                                |
| `network`    | Network utilities                                 |

## Structure

```
opensage-tools/
├── tool.json          # Manifest with all tool definitions
├── tools/             # Individual tool files (optional)
└── README.md
```

## Creating Tools

Tools are defined in `tool.json`. Each tool needs:

```json
{
  "name": "mytool",
  "description": "What the tool does",
  "input_schema": {
    "type": "object",
    "properties": {
      "param1": {
        "type": "string",
        "description": "Parameter description"
      }
    },
    "required": ["param1"]
  }
}
```

## License

MIT
