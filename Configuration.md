# Configuration

AGR uses a TOML configuration file at `~/.config/agr/config.toml`.

## Quick Commands

```bash
agr config show    # View current configuration
agr config edit    # Open in your editor
```

## Configuration Sections

### [storage]

| Option | Default | Description |
|--------|---------|-------------|
| `directory` | `~/recorded_agent_sessions` | Base directory for recordings |
| `size_threshold_gb` | `5.0` | Storage warning threshold in GB |
| `age_threshold_days` | `30` | Default age for cleanup suggestions |

### [agents]

| Option | Default | Description |
|--------|---------|-------------|
| `enabled` | `["claude", "codex", "gemini"]` | List of agents to auto-wrap |
| `no_wrap` | `[]` | Agents to exclude from auto-wrapping |

### [shell]

| Option | Default | Description |
|--------|---------|-------------|
| `auto_wrap` | `true` | Automatically wrap agent commands |

### [recording]

| Option | Default | Description |
|--------|---------|-------------|
| `auto_analyze` | `false` | Run AI analysis after recording |
| `analysis_agent` | `"claude"` | Agent to use for analysis |
| `filename_template` | `"{directory}_{date}_{time}"` | Template for auto-generated filenames |
| `directory_max_length` | `50` | Maximum chars for directory in filename |

## Filename Templates

Customize how recording filenames are generated using template tags.

### Available Tags

| Tag | Description | Example Output |
|-----|-------------|----------------|
| `{directory}` | Current working directory name | `my-project` |
| `{date}` | Date in YYMMDD format | `260129` |
| `{date:FORMAT}` | Date with custom strftime | `{date:%Y-%m-%d}` → `2026-01-29` |
| `{time}` | Time in HHMM format | `1430` |
| `{time:FORMAT}` | Time with custom strftime | `{time:%H:%M}` → `14:30` |

### Example Templates

```toml
[recording]
# Default: project_260129_1430.cast
filename_template = "{directory}_{date}_{time}"

# ISO date: project_2026-01-29.cast
filename_template = "{directory}_{date:%Y-%m-%d}"

# Simple timestamp: 260129-143022.cast
filename_template = "{date:%y%m%d}-{time:%H%M%S}"

# Custom separator: project--260129--1430.cast
filename_template = "{directory}--{date}--{time}"
```

### Sanitization

Directory names are automatically sanitized:
- Spaces → hyphens
- Invalid characters removed (`/\:*?"<>|`)
- Unicode → ASCII transliteration
- Truncated to `directory_max_length`
- Windows reserved names handled (CON, NUL, etc.)

## Example Configuration

```toml
[storage]
directory = "~/recorded_agent_sessions"
size_threshold_gb = 10.0
age_threshold_days = 14

[agents]
enabled = ["claude", "codex", "gemini", "aider"]
no_wrap = ["gemini"]

[shell]
auto_wrap = true

[recording]
auto_analyze = false
analysis_agent = "claude"
filename_template = "{directory}_{date:%Y%m%d}_{time:%H%M}"
directory_max_length = 40
```
