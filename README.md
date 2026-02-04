# Google Colab Enterprise Doc Mirror

A lightweight bash tool that mirrors [Google Colab Enterprise documentation](https://cloud.google.com/colab/docs) locally, with automatic change detection, HTML-to-markdown conversion, and changelog generation.

## Why This Exists

- **Offline Access**: Read Colab Enterprise docs without internet
- **Change Tracking**: Know when Google updates their documentation
- **Version History**: Maintain a changelog of documentation changes
- **LLM Context**: Feed complete, up-to-date docs into your AI workflows
- **Graph Integration**: Optionally record every change in your knowledge graph

## Mirrored Sources

| Category | Pages | Description |
|----------|-------|-------------|
| Getting Started | 4 | Introduction, quickstart, runtimes, code completion |
| Gemini Integration | 3 | Overview, setup, disable |
| AI Features | 5 | Chat, explain cells/errors, data science agent, SQL |
| Execution | 4 | ADC, tuning, experiments, scheduling |
| Runtime Management | 7 | Templates, startup scripts, idle shutdown, GPUs, reservations |
| Infrastructure | 3 | Terraform, custom constraints, visualization |
| Security & Access | 4 | Access control, notebooks, templates, service controls |
| Reference | 7 | CMEK, troubleshooting, reference, quotas, releases, locations |

**Total: 37 documentation pages**

## Setup

```bash
# Create runtime directories
mkdir -p data/colab/en logs

# Ensure sync script is executable
chmod +x bin/colab-docs-sync.sh

# Set your base path
export DOC_MIRROR_BASE="/opt/colab-doc-mirror"
```

## Configuration

| Variable | Default | Description |
|----------|---------|-------------|
| `DOC_MIRROR_BASE` | `.` (current dir) | Root directory of this tool |
| `GRAPH` | (empty) | Optional path to JSONL knowledge graph |

## Usage

```bash
# Full sync
./bin/colab-docs-sync.sh

# Force re-download all pages
./bin/colab-docs-sync.sh --force

# With graph integration
export GRAPH="/path/to/nodes.jsonl"
./bin/colab-docs-sync.sh
```

## Output

- `data/colab/en/*.md` - Downloaded documentation pages (converted from HTML)
- `data/colab/CHANGELOG.md` - Change history
- `data/colab/hashes.manifest` - SHA-256 hashes for change detection
- `logs/sync.log` - Sync run logs

## Cron Setup

```bash
# Sync twice daily at 7 AM and 7 PM
0 7,19 * * * cd /opt/colab-doc-mirror && DOC_MIRROR_BASE=/opt/colab-doc-mirror ./bin/colab-docs-sync.sh >> logs/cron.log 2>&1
```

## Requirements

- Bash 4.0+
- curl
- python3 with html2text module
- sha256sum (coreutils)
- Standard POSIX utilities (mktemp, date, tee, stat)

## License

MIT
