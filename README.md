# 🔐 SecretSentry

**SecretSentry** is a zero-dependency Python CLI tool that scans local projects for accidentally exposed secrets — API keys, tokens, passwords, private keys, and database credentials — *before* they're pushed to GitHub.

---

## Why This Matters

Developers accidentally commit sensitive credentials every day. Once a secret is pushed to a public (or even private) repository, it should be considered compromised. SecretSentry helps you catch leaks at the source.

---

## Features

- 🔍 **15+ detection patterns** — AWS, GitHub, Stripe, Slack, Google, Twilio, JWT, and more
- 📁 **Recursive directory scanning** with smart file filtering
- 📍 **Exact file + line number** for every finding
- 🎨 **Color-coded severity** — HIGH / MEDIUM / INFO
- 📊 **Risk scoring** (0–100) for each finding
- 📝 **JSON report output** for CI/CD integration
- 🚫 **False-positive filtering** — placeholders, env-var reads, and comments suppressed
- 🛑 **Pre-commit hook** to block commits with HIGH severity issues
- ⚙️  **GitHub Actions workflow** included
- 🧪 **Full test suite** with pytest

---

## Quick Start

```bash
# Clone or copy the project
git clone https://github.com/SpyMactans67/secretsentry.git
cd secretsentry

# No installation required — runs on Python 3.8+ with stdlib only
python secretsentry.py scan ./my-project
```

---

## Usage

```
python secretsentry.py scan <target> [options]
```

### Options

| Flag | Description |
|------|-------------|
| `--json <file>` | Save JSON report to file |
| `--severity HIGH\|MEDIUM\|INFO` | Minimum severity to report (default: INFO) |
| `--ignore <glob>` | Glob pattern to skip (repeatable) |
| `--ignore-file <file>` | Path to a `.secretsentry_ignore` file |
| `--no-color` | Disable ANSI color output |
| `--quiet` / `-q` | Suppress banner, show only findings |
| `--max-file-size <MB>` | Skip files larger than N MB (default: 5) |
| `--exit-zero` | Always exit 0 (for non-blocking CI) |

---

## Example Output

```
  SecretSentry Scan Report

  ────────────────────────────────────────────────────────────
  📄 config/settings.py
  ────────────────────────────────────────────────────────────
  [HIGH]   🔴  Possible AWS Access Key ID detected
           Line 12: AWS_KEY = "AKIA****EXAMPLE"
           Risk score: 80/100

  ────────────────────────────────────────────────────────────
  📄 app/database.py
  ────────────────────────────────────────────────────────────
  [MED]    🟡  Possible hardcoded password detected
           Line 8: password = "hunt****word"
           Risk score: 50/100

  ────────────────────────────────────────────────────────────
  📄 .env
  ────────────────────────────────────────────────────────────
  [INFO]   🔵  .env file detected — may contain sensitive variables

  ════════════════════════════════════════════════════════════
  SecretSentry Scan Report
  ════════════════════════════════════════════════════════════
  Files scanned : 24
  Files skipped : 3
  Scan time     : 0.04s

  Findings:
    🔴  HIGH   : 1
    🟡  MEDIUM : 1
    🔵  INFO   : 1

  Total: 3 potential issues found.
```

---

## Detected Secret Types

| Pattern | Severity |
|---------|----------|
| AWS Access Key ID | HIGH |
| AWS Secret Access Key | HIGH |
| GitHub Personal Access Token | HIGH |
| Private Key (PEM / RSA / OpenSSH) | HIGH |
| Database URL with credentials | HIGH |
| Stripe API Key (live & test) | HIGH |
| Slack Token | HIGH |
| Google API Key | HIGH |
| Twilio API Key | HIGH |
| Generic API Key assignment | MEDIUM |
| Generic Secret / Token assignment | MEDIUM |
| JWT Token (hardcoded) | MEDIUM |
| Password assignment | MEDIUM |
| `.env` file detected | INFO |

---

## JSON Report

```bash
python secretsentry.py scan ./my-project --json report.json
```

The JSON report includes:
- Scan metadata (timestamp, duration, file counts)
- Summary counts by severity
- Full findings list with redacted line content and risk scores
- Any scan errors

---

## Pre-commit Hook

Automatically block commits containing HIGH severity secrets:

```bash
cp hooks/pre-commit .git/hooks/pre-commit
chmod +x .git/hooks/pre-commit
```

The hook scans only staged files, so it's fast.

---

## GitHub Actions

Add secret scanning to every push and pull request:

```bash
# The workflow is already at .github/workflows/secret-scan.yml
# Just push to GitHub and it runs automatically.
```

---

## Ignore Rules

Create a `.secretsentry_ignore` file in your project root:

```
# Skip test fixtures
tests/sample_files/*

# Skip vendor code
vendor/*
```

Or pass patterns directly:

```bash
python secretsentry.py scan . --ignore "tests/*" --ignore "*.md"
```

---

## Running Tests

```bash
pip install pytest
pytest tests/ -v
```

---

## Project Structure

```
secretsentry/
├── secretsentry/
│   ├── __init__.py       # Package metadata
│   ├── patterns.py       # All regex patterns & constants
│   ├── scanner.py        # Core scanning engine
│   ├── reporter.py       # CLI & JSON output
│   └── cli.py            # Argument parsing & entry point
├── tests/
│   ├── test_scanner.py   # Unit tests (pytest)
│   └── sample_files/     # Test fixtures
│       ├── sample_bad_config.py
│       ├── sample_clean.py
│       └── .env
├── hooks/
│   └── pre-commit        # Git pre-commit hook
├── .github/
│   └── workflows/
│       └── secret-scan.yml
├── secretsentry.py       # Entry point script
├── requirements.txt
├── .gitignore
├── .secretsentry_ignore
└── README.md
```

---

## Future Improvements

- [ ] Entropy-based detection (Shannon entropy for high-randomness strings)
- [ ] Custom pattern definitions via YAML config
- [ ] Git history scanning (`--history` flag)
- [ ] SARIF output format for GitHub Advanced Security
- [ ] `--fix` flag to replace secrets with environment variable references
- [ ] VS Code extension

---

## License

MIT — see [LICENSE](LICENSE)
