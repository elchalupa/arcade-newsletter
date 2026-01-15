# Arcade Newsletter

An automated monthly newsletter generator for streamers. Pulls tool updates, stream schedules, and recent games — then publishes to multiple platforms.

> **Status: In Development**
> This project is currently a placeholder. Core functionality is planned but not yet implemented.

## Concept

Automate the tedious parts of a community newsletter while keeping space for personal voice:

**Automated:**
- Tool/app changelog monitoring (Streamer.bot, OBS, Firebot, etc.)
- Stream schedule from Twitch
- Recent games played

**Manual (you write):**
- Personal commentary
- Community highlights

**One command** compiles everything into a draft, then publishes to Discord, Substack, and your website.

## Planned Features

- **Changelog Monitoring** — Track GitHub releases and RSS feeds for your streaming tools
- **Twitch Integration** — Pull schedule and recent game categories automatically
- **Multi-Platform Publishing** — Discord webhook, Substack email, website export
- **Template System** — Customizable newsletter format
- **Monthly + On-Demand** — Run on schedule or whenever you have updates
- **Easy Tool Management** — Add/remove tracked tools via config file

## Planned Tech Stack

| Component | Technology |
|-----------|------------|
| Data Collection | GitHub API, Twitch API, RSS feeds |
| Template Engine | Jinja2 |
| Discord Publishing | Webhooks |
| Email Publishing | Substack API |
| Configuration | YAML |
| Scheduling (optional) | Cron / Task Scheduler |

## Requirements (Planned)

- Python 3.11
- Twitch API credentials
- Discord webhook URL
- Substack account

## Project Structure (Planned)

```
arcade-newsletter/
├── collectors/
│   ├── github_releases.py    # Monitor tool repos for updates
│   ├── twitch_schedule.py    # Pull stream schedule
│   └── twitch_games.py       # Recent games played
├── generators/
│   └── newsletter.py         # Compile markdown draft
├── publishers/
│   ├── discord.py            # Post to Discord webhook
│   ├── substack.py           # Email via Substack API
│   └── website.py            # Export for blog
├── templates/
│   └── newsletter.md         # Newsletter template
├── config.yaml               # Tools to track, API keys, etc.
├── requirements.txt          # Python dependencies
└── run.py                    # Main script
```

## Tracked Tools (Planned)

| Tool | Source | What to Track |
|------|--------|---------------|
| Streamer.bot | GitHub | Releases, changelogs |
| Firebot | GitHub | Releases, changelogs |
| OBS Studio | GitHub | Releases |
| arcade-tts | GitHub | Releases |
| Chatterbox | GitHub | Releases |
| (expandable) | Config file | Add your own |

## Workflow (Planned)

```
1. Run collector scripts
   └── Pulls latest data from APIs

2. Generate draft
   └── Compiles automated content into template
   └── Leaves placeholders for manual sections

3. You add personal content
   └── Commentary, community highlights

4. Publish
   └── One command pushes to all platforms
```

## Output Targets (Planned)

| Platform | Method | Status |
|----------|--------|--------|
| Discord | Webhook | Planned |
| Substack | API / Email | Planned |
| Website | Markdown export | Future |

## Configuration Example (Planned)

```yaml
# config.yaml
newsletter:
  title: "Arcade Monthly"
  frequency: monthly

tools:
  - name: Streamer.bot
    repo: Streamerbot/Streamer.bot
    type: github
  - name: OBS Studio
    repo: obsproject/obs-studio
    type: github
  - name: Firebot
    repo: crowbartools/Firebot
    type: github

twitch:
  channel: your_channel_name

publishers:
  discord:
    webhook_url: ${DISCORD_WEBHOOK_URL}
  substack:
    publication: your-substack
```

## Related Projects

- [arcade-tts](https://github.com/elchalupa/arcade-tts) — Channel point TTS system
- [arcade-ttv](https://github.com/elchalupa/arcade-ttv) — Jumpscare video generator
- arcade-stream-tools (coming soon) — Unified suite

## Roadmap

See [ROADMAP.md](ROADMAP.md) for detailed development plans.

## Contributing

This project is in early development. Feel free to open issues with ideas or feature requests.

## License

MIT License — See [LICENSE](LICENSE) for details.

---

Part of the Arcade Stream Tools ecosystem
