# Install

Needs Python 3.8+ (`python3 --version`). Nothing to `pip install`. No signup, no API key, until you connect a broker, and even then paper first.

## As a plugin (recommended)

In Claude Code:

```
/plugin marketplace add radarhunter/india-trader-skill
/plugin install india-trader-skill@india-trader-skill
```

Skills then carry a prefix: `/india-trader-skill:nse-scanner`.

## Clone and copy

```bash
mkdir -p ~/.claude/skills
git clone https://github.com/radarhunter/india-trader-skill.git
cp -r india-trader-skill/nse-* ~/.claude/skills/
```

`nse-common/` must be copied along with the skills; every tool imports it. Restart Claude Code; the twelve `/nse-*` commands appear in the `/` list.

## One project only

Copy the same `nse-*` folders into `.claude/skills/` inside the project.

## Check it works

```
/nse-alerts market
```

should print the IST clock, the market phase and the holidays ahead. Then run the tests from the repo root:

```bash
python3 -m unittest discover -s tests -v
```

25 tests, all offline, in about a second.

## Platform notes

- macOS and Linux: desktop notifications on alerts. Windows: the alert prints and beeps in the terminal.
- Python 3.8 or no tzdata: the tools fall back to a fixed +05:30 offset, which is correct for India.
- The tools write everything into a `trader/` folder in the current working directory. Set `TRADER_DIR` to put it elsewhere.
