# Arcade Newsletter Roadmap

## Phase 1: Data Collectors

- [ ] GitHub releases collector
  - [ ] Fetch latest releases from configured repos
  - [ ] Parse changelog/release notes
  - [ ] Track "last seen" to only show new updates
- [ ] Twitch schedule collector
  - [ ] Authenticate with Twitch API
  - [ ] Pull upcoming scheduled streams
  - [ ] Format dates/times for newsletter
- [ ] Twitch games collector
  - [ ] Fetch recent stream VODs/categories
  - [ ] Deduplicate games list
  - [ ] Include hours played (optional)

## Phase 2: Newsletter Generator

- [ ] Jinja2 template system
- [ ] Markdown output format
- [ ] Placeholder markers for manual sections
- [ ] Preview command (view before publishing)

## Phase 3: Discord Publisher

- [ ] Webhook integration
- [ ] Format newsletter for Discord (embeds or plain text)
- [ ] Character limit handling (split if needed)
- [ ] Test mode (send to private channel first)

## Phase 4: Substack Publisher

- [ ] Research Substack API / email options
- [ ] Draft creation
- [ ] Image handling (if needed)
- [ ] Publish or save as draft option

## Phase 5: Configuration & CLI

- [ ] YAML config file
- [ ] Environment variables for secrets
- [ ] CLI commands:
  - [ ] `collect` — Gather data only
  - [ ] `generate` — Create draft
  - [ ] `publish` — Send to platforms
  - [ ] `run` — Full pipeline
- [ ] Add/remove tools via config

## Phase 6: Scheduling (Optional)

- [ ] Documentation for cron setup (Linux)
- [ ] Documentation for Task Scheduler (Windows)
- [ ] Optional: Self-hosted scheduler

## Phase 7: Website Export

- [ ] Markdown file export
- [ ] Front matter for static site generators (Hugo, Jekyll, etc.)
- [ ] Asset handling (images)

## Future Ideas

- RSS feed generation for the newsletter itself
- Archive of past newsletters
- Analytics integration (open rates, clicks)
- Community submission form for highlights
- Integration with arcade-stream-tools suite
