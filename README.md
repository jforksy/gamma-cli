# gamma-cli

A lightweight Bash CLI for generating presentations, documents, and social posts via the [Gamma API](https://gamma.app) v1.0.

Built as a replacement for broken MCP packages. Works standalone or as a tool inside Claude Code sessions.

## Prerequisites

- bash
- python3 (for JSON handling)
- curl
- A Gamma API key (get one at [gamma.app](https://gamma.app))

## Installation

**One-liner:**

```bash
curl -fsSL https://raw.githubusercontent.com/jforksy/gamma-cli/main/gamma -o ~/.local/bin/gamma && chmod +x ~/.local/bin/gamma
```

Make sure `~/.local/bin` is in your `PATH`. If not:

```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

**Set your API key:**

```bash
echo 'export GAMMA_API_KEY="your-key-here"' >> ~/.zshrc
source ~/.zshrc
```

## Usage

```bash
# Simple presentation
gamma "3 reasons AI is transforming fintech" --cards 5

# From a file
gamma "$(cat notes.md)" --mode condense --format document

# Piped input
echo "quarterly results summary" | gamma --format presentation --cards 8

# With brand instructions
gamma "product launch deck" --instructions "Use blue and white colors, clean sans-serif fonts"

# Export to PDF
gamma "team update" --export pdf

# Fire and forget (returns generation ID immediately)
gamma "quick social post" --format social --no-poll
```

## Options

| Flag | Values | Default | Description |
|------|--------|---------|-------------|
| `--format` | presentation, document, social, webpage | presentation | Output format |
| `--mode` | generate, condense, preserve | generate | How to process input text |
| `--cards` | 1-60 | 10 | Number of slides/cards |
| `--amount` | brief, medium, detailed, extensive | medium | Text density per card |
| `--export` | pdf, pptx | (none) | Export format after generation |
| `--instructions` | text | (none) | Additional generation instructions |
| `--no-poll` | | | Return generation ID without waiting |

## Output

- Progress messages go to stderr
- The final Gamma URL is printed to stdout (easy to capture in scripts)
- Export URLs are printed to stderr when `--export` is used

```bash
# Capture just the URL
URL=$(gamma "my deck" --cards 3)
echo "View at: $URL"
```

## Claude Code Integration

Use this CLI from Claude Code sessions by calling it via the Bash tool:

```
gamma "your content here" --cards 5 --format presentation
```

Since the output URL goes to stdout, Claude Code can capture and share the link directly.

For longer content, write to a temp file first:

```bash
cat <<'EOF' > /tmp/deck-content.txt
Your multi-line content here...
EOF
gamma "$(cat /tmp/deck-content.txt)" --cards 8
```

## How It Works

1. Sends your text to Gamma's generation API
2. Polls every 5 seconds until the presentation is ready (up to 5 minutes)
3. Returns the URL to your generated Gamma

## License

MIT
