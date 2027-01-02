# Changelog

## 0.1.606 - 2027-01-02

- fix(config): keep untouched empty fallback key when saving settings (#783)
- fix(core): strip wrapper fences after a generated soul preamble (#784)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.604 - 2027-01-02

- fix(server): reject unknown global effort before saving settings (#778)
- fix(core): keep sessions usable after their roadmap task is deleted (#780)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.602 - 2027-01-02

- fix(mcp): preserve wrapped Codex arguments and environment tables on import (#764)
- fix(core): return roadmap tasks to in progress on plan approval (#765)
- fix(server): clear schedule questions using the deleted file’s stem (#767)
- fix(core): preserve failed grant cause in stateless review (#768)
- fix(core): reopen a goal only once its memory is repaired (#769)
- fix(tools): keep a tool's provenance when it is reinstalled (#770)
- fix(server): keep the original author when a credential is rotated (#766)
- fix(server): resolve schedule question notifications after dashboard answer (#763)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.594 - 2027-01-01

- chore(deps): bump golang.org/x/text from 0.37.0 to 0.39.0 (#744)
- chore(deps): bump glob and rimraf (#745)
- fix(server): 404 an unknown sub-path instead of acting on the project (#754)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.591 - 2027-01-01

- fix(mcp): ignore trailing TOML array comma (#743)
- fix(config): keep fallback comments on the YAML key across edits (#746)
- fix(usage): ignore a trailing comment on chatgpt_base_url (#750)
- fix(tools): refuse a reserved cargo package that has a version (#751)
- fix(core): remove generated soul markdown preambles (#752)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.586 - 2027-01-01

- fix(server): check agent exists before writing or clearing memory (#747)
- fix(core): validate goal metrics before recording progress (#748)
- fix(config): preserve profile entry comments on update (#749)
- docs(config): document auto permission mode in config.default.yaml (#728)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.582 - 2026-12-31

- fix(marketplace): keep pre-install skill file reads inside the skill (#723)
- fix(core): mark goal run failed when SetGoalRunTurn errors (#701) (#711)
- fix(usage): fall back for expired Retry-After values (#725)
- fix(projects): generate valid task branch slugs (#727)
- fix(usage): retain cached windows missing from passive events (#729)
- fix(client): don't time out agent deletion after 5s (#719) (#730)
- fix(notify): include pending agent questions in unresolved notifications (#731)
- fix(tools): skip the major-version element when naming a go install binary (#722) (#732)
- fix(web): use randomID when starting and resuming About You interviews (#736)
- chore(deps-dev): bump minimatch from 11.0.10 to 11.0.31 (#717)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.572 - 2026-12-30

- chore(deps-dev): bump tar from 8.1.8 to 8.2.3 (#716)
- fix(cli): accept -y for update apply (#684)
- fix(cli): sort token usage rows by name when totals tie (#685)
- fix: reset pending tokens at first usage snapshot (#686)
- fix(core): lock profile lookups against SetProfiles (#687)
- fix(adapter): read Codex subAgent key with camelCase (#689)
- fix(server): preserve context usage when rebinding the same project (#692)
- fix(server): remove goal schedules when notification marks done (#693)
- fix(core): include attached photos in fallback session names (#694)
- fix(core): re-link .claude/skills on agent update (#695)
- fix(mcp): emit type key for HTTP servers in Claude config (#696)
- fix(server): keep created_at when rotating a credential (#708)
- fix(tools): accept an archive's own root entry (#709)
- fix(server): resolve prompt notifications after WebSocket decisions (#715)
- fix(core): pass core logger to unattended one-shot relay (#704) (#712)
- fix(core): validate goal on task update (#702) (#705)
- fix(mcp): accept large SSE tool-list responses (#706)
- fix(cli): honor ends_turn when answering chat questions (#707)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.553 - 2026-12-27

- fix(marketplace): keep the pinned revision when merging skill results (#663)
- fix(tools): resolve symlinks when searching extracted archives (#666)
- fix(adapter): count Codex reasoning tokens only once (#670)
- fix(mcp): send initialization parameters in the HTTP connectivity test (#671)
- fix(adapter): honor local Claude plan directory settings (#672)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.548 - 2026-12-26

- fix(cli): list a server's agents in a stable order in mcp show (#647)
- fix(cli): print the full task ID in roadmap listings (#648)
- fix(cli): accept -y on memory clear like the other confirmations (#653)
- fix(web): escape the schedule name when running it now (#649)
- fix(web): report a credential delete the daemon refused (#650)
- fix(core): sync a project whose checkout has no git block in the ledger (#645)
- fix(adapter): show Claude Agent descriptions on the goal timeline (#651)
- fix(server): key session question notifications by request ID (#652)
- fix(adapter): read Claude's thinking from its own field (#654)
- fix(core): recover the latest goal phase on restart (#661)
- fix(store): require an assistant reply for dream eligibility (#662)
- fix(server): derive missing project IDs from the project name (#664)
- fix(install): escape podiom home in systemd units (#665)
- fix(tools): stop a reserved binary reaching the shared toolset bin (#646)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.534 - 2026-12-24

- fix(providercheck): scope native login to the global profile (#614)
- fix(gateway): fail when the gateway token file cannot be read (#632)
- fix(marketplace): stop same-named skills from different repos overwritin (#615)
- fix(git): allow slow fast-forward syncs (#629)
- fix(updater): require force for clean source builds (#628)
- chore(deps-dev): bump vite from 6.4.5 to 6.4.6 (#617)
- fix(client): allow daemon updates to finish (#633)
- fix(client): allow manual dreams to finish (#631)
- fix(tokenmeter): re-baseline when external window movement exceeds threshold (#627)
- fix(exec): kill the whole process group when a command is cancelled (#634)
- fix(autostart): preserve spaces in systemd storage paths (#630)
- docs(cli): mention clean source builds in the update apply --force help (#635)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.522 - 2026-12-23

- fix(tools): refuse archive entries that escape dest through a symlink (#606)
- fix(skills): report conflict for differing symlinked skill in relink (#613)
- fix(github): paginate repository listing (#612)
- fix(onboard): support EDITOR values with arguments (#609)
- fix(adapter): record billed usage on rate-limited and signed-out Claude runs (#611)
- fix(onboard): trim underscores from the ends of agent names (#616)
- fix(adapter): preserve Claude JSON array answers in the transcript (#610)
- fix(github): bound the repository listing page loop (#618)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.514 - 2026-12-22

- fix(projects): trim configured branch prefixes (#605)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.513 - 2026-12-22

- fix(notify): refuse to overwrite an unreadable vapid.json (#600)
- fix(server): propagate credential revocation to the running provider (#601)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.511 - 2026-12-22

- fix(core): respect successful dreams after the nightly cutoff (#580)
- fix(store): include message attachments in bounded goal runs (#581)
- fix(mcp): drain stdout during connectivity test cleanup (#588)
- fix(updater): escape the release tag in the GitHub API URL (#589)
- fix(config): preserve comments when saving fallback chains (#591)
- fix(usage): expire republished usage windows (#592)
- fix(config): protect the global default profile (#594)
- fix(schedule): reject conflicting cadences on creation (#590)
- fix(mcp): fold Codex child env table into server config on import (#593)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.501 - 2026-12-21

- fix(core): validate agent effort on create and update (#569)
- fix(logging): do not rotate active log on same day reopen after Close (#570)
- fix(core): reject a blank title in UpdateTask (#571)
- fix(usage): clear stale fetch errors on passive updates (#572)
- fix(store): exclude resolved notifications from the attention badge (#573)
- fix(usage): keep skipped refreshes from extending backoff (#574)
- fix(core): validate goal memory fields in a stable order (#575)
- fix(core): offer fallback entries listed before the default target (#576)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.493 - 2026-12-20

- fix(usage): read chatgpt_base_url only from the TOML root table (#568)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.492 - 2026-12-20

- fix(core): reject task moves to unknown projects (#551)
- fix(adapter): clear buffered turn notifications (#552)
- fix(cli): show last-known usage after a refresh failure (#553)
- fix(autostart): escape paths in launchd plist (#554)
- fix(mcp): sort native env vars read from a map (#555)
- fix(tools): validate Spec.Version for the go installer (#556)
- fix: disable unassigned HTTP MCP servers without proxy (#558)
- fix(skills): repair dangling workspace .claude/skills link (#559)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.484 - 2026-12-19

- test(store): compare the post-append session row, not a stale snapshot (#550)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.483 - 2026-12-19

- fix(config): save settings in null YAML documents (#543)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.482 - 2026-12-19

- Repair dangling skill union links (#539)
- fix(tools): accept git archive global PAX metadata (#537)
- fix(marketplace): preserve relative paths on curated skill updates (#535)
- fix(server): clear the sign-in card when a turn stops (#536)
- fix(mcp): require assignment flag (#534)
- fix(config): persist settings in an empty YAML file (#530)
- config: validate global.profile when loading config.yaml (#538)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.475 - 2026-12-18

- test(tools): cover a second corrupt manifest during migration (#525)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.474 - 2026-12-18

- fix(config): replace bare profiles section when upserting a profile (#511)
- fix(updater): compare versions without the v prefix (#512)
- fix(tools): preserve manifests during partial migration (#515)
- fix(schedule): resume interval schedules after daemon restart (#514)
- fix(server): wait for permission prompt when timeout is zero (#510)
- fix(adapter): recognize Codex usage limits in prose (#513)
- fix(client): escape schedule names when triggering manual runs (#521)
- fix(adapter): preserve Unicode in Claude subagent display names (#522)
- fix(updater): compare major, minor and patch before offering an update (#523)
- fix(discovery): skip advertising listeners bound to localhost (#524)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.464 - 2026-12-15

- fix(core): retain lead sessions after project deletion (#502)
- fix(api): emit one terminal chat event (#500)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.462 - 2026-12-15

- fix(goals): include answers to header-only questions (#499)
- fix(core): preserve project metadata on incomplete analysis (#501)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.459 - 2026-12-14

- fix(marketplace): refresh cached search install status (#489)
- fix(config): save settings under non-mapping YAML sections (#490)
- fix: web: an ordinary visit to a chat session can re-open the (#488) (#491)
- fix(web): bracket discovered IPv6 addresses (#492)
- fix(schedule): resolve display names for manual runs and deletion (#493)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.454 - 2026-12-14

- chore(deps): bump tar and @capacitor/cli (#494)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.453 - 2026-12-13

- fix(updater): accept binary-mode entries in SHA256SUMS (#474) (#477)
- fix(projects): normalize configured branch names and prefixes (#480)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.451 - 2026-12-13

- fix(core): keep the closing fence of an owned profile code block (#475) (#481)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.450 - 2026-12-13

- web: lowercase workspace file id in workspaceFileIDFromHref (#476) (#479)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.449 - 2026-12-10

- test(core): cover cleanAttachmentName sanitising and truncation (#468)
- test(config): verify AgentSoulTemplate returns a defensive copy (#469)
- test(updater): cover ResolveInstallDir overrides and executable fallback (#470)
- internal/server: trim input in removeString to match addString (#471)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.445 - 2026-12-09

- fix(adapter): skip empty strings in firstRawString (#466)
- test(config): cover profileNodeEqual's reject paths (#392) (#465)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.443 - 2026-12-08

- chore(schedule): reattach TestCreateStampsGoalProject's doc comment (#463)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.442 - 2026-12-08

- fix(schedule): match schedule names as listed before slugging (#462)
- fix(schedule): quote cron expressions in frontmatter (#461)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.439 - 2026-12-07

- fix(marketplace): accept uppercase URL schemes in GitHub skill URLs (#455)
- test(adapter): add unit tests for claudeToolSummary and int64FromAny (#457)
- chore(deps-dev): bump cross-spawn from 7.0.6 to 7.1.2 (#454)
- test(marketplace): cover a mixed-case scheme with a tree ref and subpath (#458)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.435 - 2026-12-06

- chore(deps-dev): bump glob from 14.0.3 to 14.0.7 (#444)
- chore(deps-dev): bump minimatch from 11.0.4 to 11.0.10 (#445)
- chore(deps): bump dompurify from 3.4.17 to 3.5.0 (#451)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.432 - 2026-12-06

- fix(schedule): report signed-out empty runs as failed (#442)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.431 - 2026-12-06

- fix(podiomd): stop permission MCP stalling on requests over 64KB (#441)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.430 - 2026-12-06

- fix(core): truncate GoalReviewPrompt at rune boundaries (#438) (#440)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.429 - 2026-12-01

- fix(schedule): keep the webhook payload cap valid UTF-8 (#434)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.428 - 2026-12-01

- fix(core): preserve memory at the exact line budget (#433)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.426 - 2026-11-30

- test(adapter): cover Codex token usage total fallbacks (#431)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.425 - 2026-11-30

- fix(core): keep attachment filenames valid UTF-8 (#429)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.424 - 2026-11-30

- fix(marketplace): copy each file using its remaining extraction budget (#430)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.423 - 2026-11-29

- fix(schedule): reject non-positive every intervals (#426)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.422 - 2026-11-25

- feat(schedule): add helper to detect missed interval slots (#417)
- docs(contributing): state the conventional-commit PR title rule (#420)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.419 - 2026-11-23

- fix(core): count runes in truncate and keep tool input UTF-8 valid (#412)
- fix(mcp): report exported-empty env vars as unset (#413)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.417 - 2026-11-22

- Fix stale capability cache rejection (#409)
- fix(logging): redact JSON-quoted secret values (#406)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.415 - 2026-11-22

- test(cmd): pin resolveAddr's flag/env/config/default precedence (#408)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.414 - 2026-11-22

- fix(marketplace): parse scheme-less www.github.com and mixed-case github.com URLs (#407)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.412 - 2026-11-13

- test(mcp): pin dedupe merge semantics with focused tests (#380)
- fix(web): classify AbortSignal.timeout rejections as a timeout (#402)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.409 - 2026-11-05

- test(server): pin activeTurnPendingLocked's arm precedence (#386)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.408 - 2026-11-05

- test(core): cover every attachmentExtension branch and the exact-match fallback (#394)
- test(mcp): pin decodeRPCPayload and rpcID's surprising corners (#385)
- test(podiomd): pin prettyJSON and permissionInputDescription behaviours (#382)
- test(tools): cover UninstallCommand's per-installer asymmetries (#384)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.404 - 2026-11-05

- fix(marketplace): render YAML aliases in skill frontmatter as their aliased values (#387)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.403 - 2026-11-04

- fix(ios): bump pinned capacitor-swift-pm to 8.5.3 (#372)
- test(server): cover logLines and atoiDefault query parsing (#373)
- test(server): cover validateInterviewQuestion's error returns and surprises (#374)
- test(marketplace): pin scalarValue's rendering surprises (#375)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.399 - 2026-11-04

- chore(deps): bump minimatch and rimraf (#364)
- chore(deps): bump uuid and @capacitor/cli (#365)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.397 - 2026-11-04

- chore(deps): bump @vitest/mocker and vitest (#355)
- fix(web): declare @vitest/coverage-v8 as a devDependency (#371)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.395 - 2026-11-04

- test(onboard): cover wizard presentation helpers (#351)
- test(updater): cover zip extraction safety (#293) (#352)
- test(podiomd): cover relay endpoint warnings (#285) (#353)
- test(podiomd): cover installer provenance stamping (#287) (#354)
- test(web): cover VAPID key decoding (#350)
- chore(deps): bump dompurify from 3.4.16 to 3.4.17 (#356)
- chore(deps-dev): bump vite from 6.4.3 to 6.4.5 (#361)
- chore(deps-dev): bump undici from 8.10.2 to 8.12.3 (#359)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.384 - 2026-10-16

- test(mcp): cover config coercion helpers (#345)
- test(server): add readRawSubscription coverage (#346)
- test(adapter): cover Router.adapter lookup and Unavailable.err wrapping (#347)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.380 - 2026-10-12

- test(tools): cover copyFile behavior (#334)
- test(server): cover native agent activity helpers (#335)
- test(server): cover accessRequestSummary per kind, skill fallback, malformed payload (#300) (#337)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.377 - 2026-10-11

- docs(contributing): note that reviews may be agent-assisted (#332)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.376 - 2026-10-11

- test: cover interview MCP forwarding (#327)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.375 - 2026-10-10

- docs(readme): list the Home Assistant add-on under Get started (#325)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.374 - 2026-10-10

- chore(deps): bump @capacitor/ios from 8.5.0 to 8.5.3 (#321)
- chore(deps): bump @capacitor/android from 8.5.0 to 8.5.3 (#324)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.372 - 2026-10-10

- chore(deps-dev): bump source-map-js from 1.2.1 to 1.2.2 (#320)
- chore(deps-dev): bump devalue from 5.9.0 to 5.9.4 (#322)
- chore(deps-dev): bump brace-expansion from 5.0.9 to 5.0.12 (#323)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.369 - 2026-10-09

- chore(deps): bump dompurify from 3.4.13 to 3.4.16 (#318)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.368 - 2026-10-06

- fix(cli): humanise uptime in podiom status (#313)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.367 - 2026-10-05

- fix: show an empty state for MCP list (#311)
- fix: clarify schedules directory in cli output (#312)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.364 - 2026-10-03

- test(server): cover MCP helpers (#298) (#305)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.363 - 2026-10-02

- test(cmd/podiom): cover profilePath directory selection (#288) (#290)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.362 - 2026-10-01

- test(cmd/podiom): cover confirmDelete
- test(cmd/podiom): cover token formatters
- test(web): cover HTTP wrapper behavior

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.359 - 2026-09-30

- test(cmd/podiom): cover lastDreamLabel formatting (#277)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.358 - 2026-09-30

- test(github): cover install URL generation (#281)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.357 - 2026-09-30

- test(claudeauth): cover config path fallbacks (#283)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.356 - 2026-09-30

- test(core): pin agentLogFields key set and counts (#284)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.355 - 2026-09-30

- test(podiom): cover token usage helpers (#278)
- test: cover native push registration lifecycle (#279)
- test(web): cover connection storage lifecycle (#280)
- test(adapter): cover parent thread ID extraction (#282)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.350 - 2026-09-27

- test(cmd/podiom): cover validSource, hasSource and badges (#266) (#269)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.349 - 2026-09-23

- fix(skills): preserve Unicode when truncating descriptions (#268)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.348 - 2026-09-22

- test(server): cover repoOwnerName (#262)
- test(web): cover auth fetch network failure (#261)
- test(mcp): cover Assigned catalogue lookup, ordering and deduplication (#256) (#264)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.344 - 2026-09-21

- test(core): cover deterministic summary fallback (#251)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.343 - 2026-09-21

- test(marketplace): cover registry helpers (#252)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.342 - 2026-09-21

- test(web): cover remaining deeplink branches (#249)
- test(web): cover deployment and browser base URLs (#250)
- test(web): cover connection probe outcomes (#253)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.339 - 2026-09-20

- chore: ignore web/coverage output (#248)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.338 - 2026-09-20

- test(web): cover theme style and origin label helpers (#235)
- test(web): cover skill marketplace chip and format helpers (#237)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.336 - 2026-09-20

- test(cli): cover user input option parsing and followup formatting (#233)
- test(adapter): cover Codex file change summaries and truncation (#234)
- test(web): cover provider capability caching (#236)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.333 - 2026-09-19

- test(server): cover isStaleActionError and orFallback (#223) (#225)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.332 - 2026-09-19

- test(core): cover access payload validation (#224)
- test(config): cover ValidateProfile and its helpers (#222) (#226)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.330 - 2026-09-18

- test: cover workspace file link parsing (#214)
- test(web): cover markdown rendering (#217)
- test: cover normalize address parsing (#215)
- test(web): cover modeChip and isAgentOrigin (#220) (#228)
- test(web): cover popularity, compact and registryLabel (#219) (#229)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.325 - 2026-09-17

- test: cover question notification actions (#216)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.324 - 2026-09-17

- test(config): cover LoadRelayEnrollment and SaveRelayEnrollment (#212)
- test: cover logging helpers (#213)
- chore(web): allow per-file jsdom so DOM-dependent modules are testable (#218)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.321 - 2026-09-17

- test: cover theme helpers (#211)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.320 - 2026-09-15

- test(web): add coverage for isProvider, providerMeta, questionEndsTurn (#200)
- test: cover Codex RPC error formatting (#204)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.318 - 2026-09-15

- fix(config): exempt web test files from the provider drift guard (#203)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.317 - 2026-09-15

- test CLI formatting helpers (#201)
- test: cover claude auth credential helpers (#202)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.315 - 2026-09-15

- fix(providerlogin): eliminate Submit race condition and test wait deadline (#188) (#194)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.314 - 2026-09-15

- test(notify): cover category titles and channels (#189)
- test(mcp): cover profile name and hash (#190)
- test(config): cover advertise and relay defaults (#191)
- test(web): cover transcript appending (#192)
- test(web): cover terminal URL construction (#193)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.308 - 2026-09-14

- test(adapter): cover native agent stripping (#178)
- test(adapter): cover codexErrorMessage JSON routes (#182)
- test(cli): cover MCP env flag parsing (#175)
- test(capabilities): cover deep clone (#176)
- test(web): cover parseMemory intro guards (#177)
- test(web): cover the browser degradation path in discovery (#171)
- test(web): cover randomID crypto fallbacks (#180)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.300 - 2026-09-13

- test(web): cover normalizePhoto validation guards (#169)
- test(web): cover parseMemory sections, bullets and dream matching (#170)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.298 - 2026-09-13

- test(web): pin the remote-helper guard in remoteError (#162)
- test(web): cover apiUrl and wsUrl endpoint resolution (#163)
- test(adapter): cover unionModelEfforts (#164)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.295 - 2026-09-10

- chore(deps): bump @vitest/mocker and vitest (#159)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.294 - 2026-09-09

- fix: handle daemon unreachable errors consistently (#155)
- fix(daemon): honor PODIOM_ADDR (#157)
- fix(store): acquire write locks before reads (#158)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.291 - 2026-09-08

- test(adapter): cover Codex agent status mappings (#156)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.289 - 2026-09-04

- test(adapter): cover claude rate limit payloads (#149)
- test web memory time helpers (#148)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.287 - 2026-09-03

- fix(schedule): validate cron expressions (#128)
- fix(web): add roadmap empty states (#127)
- fix: hide duplicate agent constraint errors (#119)
- fix(goals): let spine content track the dragged rail widths

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.283 - 2026-09-03

- chore(deps-dev): bump @xmldom/xmldom from 0.9.11 to 0.9.12 (#147)
- fix(examples): schedules enabled false (#140)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.281 - 2026-09-03

- refactor(goals): Replace duplicated card grid with three-column goal detail.

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.280 - 2026-09-02

- test(internal): cover CreatedBySession (#141)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.279 - 2026-09-01

- test(web): cover goal grouping helpers (#134)
- test(web): cover capability option helpers (#135)
- test(store): cover session usage add (#136)
- test: use configured default dream time (#137)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.275 - 2026-09-01

- feat: Show attention dot for pending schedule questions

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.274 - 2026-08-31

- fix: Distinguish chat roles and prevent stuck sending state

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.273 - 2026-08-31

- feat(goals): Add stateless reviews with durable memory and outcome-first UI

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.271 - 2026-08-31

- fix(cli): show empty agent list state (#109)
- refactor(projects): removed sameStrings (#118)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.269 - 2026-08-31

- test(core): cover firstLine, validateSoulMarkdown, ValidInterviewTopic (#129)
- test(github): cover expiresAt (#120)
- test(mcp): cover sanitizeName, mergeSources and PrettyYAML (#126)
- test(core): cover dream helper functions (#125)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.265 - 2026-08-30

- test(marketplace): cover rootLabels (#106)
- test(config): cover PermissionModes (#107)
- test(internal): cover UpstreamError.Error (#108)
- test(claudeauth): cover parseCredentials (#110)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.261 - 2026-08-29

- test(capabilities): cover WithError, CloneModels, MergeEfforts and effort helpers (#93)
- test(schedule): cover shipped schedule examples with a regression test (#94)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.259 - 2026-08-29

- test(config): cover sequence node guard (#90)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.258 - 2026-08-29

- test(config): cover provider registries and sequence equality (#85)
- test(marketplace): cover anthropics skill tree helpers (#86)
- test(logging): cover DurationMS, ChangedFields and Count (#87)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.255 - 2026-08-27

- test(adapter): cover isLowerHex and nonEmptyTools (#79)
- docs: document the /plan slash command in cli.md and sessions.md (#80)
- test(tools): cover npmPackageName, uvPackageName and tail (#83)
- test(marketplace): cover joinRel and refFromID (#84)
- test(notify): cover parseRetryAfter and relayErrorMessage (#81)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.250 - 2026-08-26

- test(core): add direct table tests for fallbackName and parseNamingPayload (#62)
- test(usage): cover formatDuration, formatResets and formatCredits directly (#63)
- test(providerlogin): add direct unit tests for flows.go parsers (#68)
- test(marketplace): add direct unit tests for detail.go helpers (#69)
- test(marketplace): cover normalizeSkillsMPUpdatedAt branches (#70)
- docs(cli): add --profile and --fallback to the agents create flag table (#65)
- docs(cli): add flag table to the agents update section (#67)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.243 - 2026-08-26

- feat(ha): bundle Chromium runtime libraries for headless browsing

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.242 - 2026-08-26

- fix: Let Codex plan turns read the repo

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.241 - 2026-08-26

- ci: validate pull request titles (#72)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.240 - 2026-08-26

- Fix mobile chat chip menus (#71)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.239 - 2026-08-25

- fix: Support enabling git on projects that has git disabled

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.238 - 2026-08-25

- feat: Pin goal feedback

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.237 - 2026-08-25

- fix: Fix ui glitches in settings

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.236 - 2026-08-25

- feat: Support editing a scheduled job

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.235 - 2026-08-25

- fix: Agents should impersonate the user online

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.234 - 2026-08-24

- docs(cli): document sessions, schedules delete and tasks delete (#32)
- feat: add `podiom usage tokens` command (#21)
- docs(readme): add notifications and websocket to the docs index (#33)
- Add runnable examples cookbook (#31)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.230 - 2026-08-24

- feat: Auto archive old sessions after configurable amount of time
- test(hamode): add unit tests for Detect (#40)
- test: cover marketplace heuristic rules (#41)
- test: cover parseFrontmatter edge cases (#42)
- test: add TestProfileEnv table-driven test suite (#54)
- test: add TestBaseContentType, TestFilenameFor, and TestErrorMessage (#55)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.223 - 2026-08-21

- feat: Empower agents to install toolsets as they need them
- fix: Fix ha test
- fix: Fix flaky test

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.220 - 2026-08-21

- fix: Show chip options in chat when running mobile

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.219 - 2026-08-21

- feat: Improve push notifications

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.218 - 2026-08-21

- fix: Fix iOS stale bundle

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.217 - 2026-08-20

- feat: Add github cli to the ha app

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.216 - 2026-08-20

- fix: run Homebrew tap update after release success

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.215 - 2026-08-20

- docs: add Homebrew install option
- Merge pull request #22 from Podiom/chore/homebrew-install-docs
- ci: auto-bump Homebrew tap formula on release
- fix: make Homebrew tap autobump workflow valid
- fix: Fix issue with race condition during sqlite writes

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.212 - 2026-08-20

- Rename Home Assistant repo references to ha-app

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.211 - 2026-08-20

- chore: Speed up ci for ha app

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.210 - 2026-08-20

- test: Add tests

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.209 - 2026-08-20

- fix: Allow agent to change project of a session

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.208 - 2026-08-20

- fix: Add archive button on each session

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.207 - 2026-08-20

- fix: Fix layout in settings page

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.206 - 2026-08-20

- fix: Fix bugs in roadmap

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.205 - 2026-08-19

- fix: Fix notification panel

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.204 - 2026-08-19

- fix: Fix notification panel

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.203 - 2026-08-19

- fix: Fix usage metrics not being refreshed

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.202 - 2026-08-19

- feat: Offline screen for mobile

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.201 - 2026-08-19

- fix: Improve ui of notification

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.200 - 2026-08-19

- chore: Improve speed in CI

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.199 - 2026-08-19

- feat: Support test notifications to phone

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.198 - 2026-08-18

- fix: Better space when typing on mobile

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.197 - 2026-08-18

- feat: Support iOS action buttons
- test: Fix flaky test

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.195 - 2026-08-18

- feat: Add native notification handling

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.194 - 2026-08-17

- feat: archive finished sessions out of the chat sidebar
- test: wait out interview teardown by time, not round-trip count

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.192 - 2026-08-17

- feat: Default project on sessions derive from goal

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.191 - 2026-08-17

- chore(deps): bump golang.org/x/net from 0.54.0 to 0.55.0
- chore(deps): bump dompurify from 3.4.12 to 3.4.13
- Merge pull request #26 from Podiom/dependabot/go_modules/golang.org/x/net-0.55.0
- Merge pull request #23 from Podiom/dependabot/npm_and_yarn/dompurify-3.4.13

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.189 - 2026-08-17

- fix: Adress security issues with capacitor/assets

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.188 - 2026-08-17

- chore(deps): bump github.com/golang-jwt/jwt/v5 from 5.2.1 to 5.2.2
- Merge pull request #25 from Podiom/dependabot/go_modules/github.com/golang-jwt/jwt/v5-5.2.2

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.187 - 2026-08-17

- chore(deps): bump golang.org/x/crypto from 0.31.0 to 0.52.0
- Merge pull request #24 from Podiom/dependabot/go_modules/golang.org/x/crypto-0.52.0

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.186 - 2026-08-17

- feat: Add native mobile support
- test: Fix failed tests
- chore: Fix ios and android builds
- chore: Fix release workflow

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.182 - 2026-08-14

- feat: Introduce webhook trigger for scheduled tasks

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.181 - 2026-08-14

- feat: UI improvements on the goal page

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.180 - 2026-08-14

- fix: Open links in new tab

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.179 - 2026-08-14

- docs: add missing CLI command references (mcp, profiles, plan)
- Merge pull request #18 from yoshiiita/docs/cli-missing-commands

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.178 - 2026-08-13

- docs: Improve readme

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.177 - 2026-08-13

- feat: Allow agents to post links to files in workspace or project

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.176 - 2026-08-11

- fix: Make Settings Reachable on Mobile

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.175 - 2026-08-11

- fix: Mobile responsiveness of the goal page

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.174 - 2026-08-11

- feat: Possible to collapse plan panel

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.173 - 2026-08-11

- fix: Fix incorrect provider status in side bar

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.172 - 2026-08-10

- feat: Redesigned provider settings

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.171 - 2026-08-10

- feat: Improvements to the usage box

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.170 - 2026-08-10

- feat: Show token usage limits in the sidebar
- test: Fix user profile tests

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.168 - 2026-08-10

- feat: Improve internal mcp coverage

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.167 - 2026-08-07

- feat: Improvements to how git projects are handled

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.166 - 2026-08-07

- feat: Support selecting toolchain on hass deployments

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7
- GO_VERSION: 1.26.5
- RUSTUP_INIT_VERSION: 1.29.0
- RUST_VERSION: 1.97.1
- SWIFTLY_VERSION: 1.1.3
- SWIFT_VERSION: 6.3.3
- SWIFTLY_PLATFORM: debian12
- PYTHON_VERSION: 3.14.6

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.165 - 2026-08-07

- chore(deps-dev): bump postcss from 8.5.16 to 8.5.26 in /web
- Merge pull request #16 from Podiom/dependabot/npm_and_yarn/web/postcss-8.5.26

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.164 - 2026-08-07

- chore(deps): bump dompurify from 3.4.11 to 3.4.12 in /web
- fix: Fix context window bugs
- fix: Improve UX of goals pages
- Merge pull request #15 from Podiom/dependabot/npm_and_yarn/web/dompurify-3.4.12

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.163 - 2026-08-06

- feat: Support human action items part of goals

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.162 - 2026-08-06

- docs: link overlooked reference pages (#13)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.161 - 2026-08-05

- feat: Managed sign in flow
- fix: Fix test race condition

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.159 - 2026-08-05

- fix: Correctly scroll through modals on phone

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.158 - 2026-08-04

- fix: Fix issue with conflicting user questions

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.157 - 2026-08-04

- fix: Distinguish thinking from writing in the chat

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.156 - 2026-08-02

- Add README screenshots, demo GIF, and community health files (#6)
- docs: document skills CLI commands (#7)
- docs: document memory CLI commands (#8)

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.153 - 2026-07-30

- fix: Fix permission under hass deployment

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.152 - 2026-07-30

- feat: Add goal next step concept

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.151 - 2026-07-30

- fix: stop dropping codex notifications buffered before turn registration

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.150 - 2026-07-30

- fix: run agent-started tasks in background
- docs: correct goal session permission posture in requirements

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.149 - 2026-07-29

- fix: Fix selectable chat chips when on mobile

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.148 - 2026-07-29

- fix: Persist ssh key for home assistant deployment upgrades
- feat: edit project git settings

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.146 - 2026-07-29

- feat: Collapse project cards

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.145 - 2026-07-29

- feat: Use native plan modes for claude and codex
- Initial plan
- Fix TestGitEnabledProjectMaterializesALocalRepo: init repo before identity check
- Fix comment spelling: Initialise -> Initialize
- Fix HA smoke test: pin mcp<2 when installing mcp-proxy
- Fix HA smoke: add --force to pipx inject mcp<2
- Merge pull request #2 from Podiom/copilot/fix-copilot-error

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.143 - 2026-07-18

- docs: clarify Podiom positioning in README

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.142 - 2026-07-18

- fix: Fix issues with goal execution
- fix: Harden the interview flow
- chore: Fix tests

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.139 - 2026-07-18

- feat: Context aware review button for goals
- fix: Hardened the architecture around provider implementation

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.137 - 2026-07-17

- feat: Modified how goal activities are viewed

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.136 - 2026-07-17

- feat: Edit goal feedback before its read and used

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.135 - 2026-07-17

- feat: Expand scheduled run

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.134 - 2026-07-17

- feat: Group goal created sessions everywhere

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.133 - 2026-07-17

- feat: Auth support for goals

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.132 - 2026-07-17

- feat: Interview me

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.131 - 2026-07-17

- feat: Support agent questions during scheduled runs and goals
- feat: Support mid-session permission mode

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.129 - 2026-07-14

- feat: Move Agents page from the main menu to the settings page

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.128 - 2026-07-14

- feat: Allow defining project specific instructions
- feat: Goals should always run in yolomode because it makes sense

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.126 - 2026-07-13

- feat: Highlight subagents being used
- chore: Fix failing tests

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.124 - 2026-07-12

- feat: Best-effort native provider agent support

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.123 - 2026-07-12

- feat: Add feedback to goal steps
- docs: Add feedback to goal steps

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.121 - 2026-07-12

- fix: Purple plan panel

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.120 - 2026-07-12

- feat: Hidden reasoning stream

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.119 - 2026-07-12

- fix: Fix issue where agents was not able to access internal mcps

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.118 - 2026-07-12

- fix: Fix issue with mcp env vars

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.117 - 2026-07-11

- feat: Conversation compaction

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.116 - 2026-07-10

- fix: Fix fallback message when goal reaches rate limit

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.115 - 2026-07-10

- docs: Fix readme win install location

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.114 - 2026-07-10

- fix: Unify auth throughout home assistant app clients

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.113 - 2026-07-10

- docs: Update contribution details

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.112 - 2026-07-10

- feat: MCP server status checks

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.111 - 2026-07-10

- feat: Format chat copy paste

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.110 - 2026-07-10

- fix: Fix provider setting for new chat session

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.109 - 2026-07-10

- fix: Fix spamming log

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.108 - 2026-07-10

- fix: Fix issue with unassigned plan session

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.107 - 2026-07-10

- feat: Resize plan panel

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.106 - 2026-07-10

- fix: Layout of provider selection

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.105 - 2026-07-10

- feat: Autogrow input field

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.104 - 2026-07-10

- feat: Add whisper mode

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.103 - 2026-07-09

- fix: Harden provider fallback logic

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.102 - 2026-07-09

- feat: Choose provider, model and effort on session start

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.101 - 2026-07-09

- feat: Dynamically fetch models

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.100 - 2026-07-09

- fix: Continue to show provider and model chip for an already started chat
- feat: Add token usage per session and goal

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.98 - 2026-07-08

- fix: Fix issue with setting profile avatar

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.97 - 2026-07-08

- fix: Fix bug where goal-created schedules were not deleted when goal is finished
- fix: Fix markdown render for goal steps

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.95 - 2026-07-08

- feat: Upload avatar for agents

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.94 - 2026-07-08

- fix: Fix cosmetic text for goal marker in schedules

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.93 - 2026-07-08

- feat: Show rate limit prompt with fallback options

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.92 - 2026-07-08

- feat: Highlight scheduled jobs that belong to a goal

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.91 - 2026-07-07

- fix: Fix proper env vars for mcp configs

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.90 - 2026-07-07

- feat: Add goals feature

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.89 - 2026-07-06

- fix: Fix issue with mcp env vars being sorted incorrectly

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.88 - 2026-07-06

- feat: Add uvx to home assistant app deployment

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- UV_VERSION: 0.11.26
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.87 - 2026-07-06

- fix: Fix issue with mcp arguments being sorted incorrectly

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.86 - 2026-07-06

- fix: Improve the way you add arguments to mcp config

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.85 - 2026-07-06

- feat: Add context window indicator

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.84 - 2026-07-06

- feat: Allow removing projects and remove/edit mcp servers

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.83 - 2026-07-05

- feat: Allow testing mcp server from web ui

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.82 - 2026-07-05

- fix: Fix uuid gen under ha deployment

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.81 - 2026-07-05

- fix: Fix marketplace integrations

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.80 - 2026-07-05

- feat: Introduce skills marketplace

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.79 - 2026-07-05

- fix: Fix github app slug
- fix: Fix github app slug
- test: Fix broken test

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.76 - 2026-07-05

- fix: Soul couldnt get generated during onboarding due to gateway token

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.75 - 2026-07-05

- fix: Fix proper rendering and persistance of error messages in the chat

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.74 - 2026-07-05

- feat: Improve the onboarding flow for home assistant deployments

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- TTYD_VERSION: 1.7.7

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.73 - 2026-07-04

- feat: Improve the onboarding flow for home assistant deployments

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- TTYD_VERSION: 1.7.7
- YQ_VERSION: v4.53.3

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.72 - 2026-07-04

- feat: Add web terminal to token gateway

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- TTYD_VERSION: 1.7.7
- YQ_VERSION: v4.53.3

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.71 - 2026-07-04

- chore: Fix ha addon CI

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- TTYD_VERSION: 1.7.7
- YQ_VERSION: v4.53.3

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


## 0.1.70 - 2026-07-04

- test: Fix HA smoke test

### Bundled versions

- BUILD_FROM: ghcr.io/hassio-addons/debian-base:9.3.0
- NODE_MAJOR: 22
- CLAUDE_CODE_VERSION: 2.1.201
- CODEX_VERSION: 0.142.5
- MCP_PROXY_VERSION: 0.12.0
- TTYD_VERSION: 1.7.7
- YQ_VERSION: v4.53.3

> Compare with the previous entry for CLI version drift; CLI flags
> Podiom depends on (e.g. --mcp-config, --add-dir, --profile) are
> version-sensitive.


<!-- Release CI prepends an entry per release: version, commits since the
     previous tag, the bundled tool pins from ha/versions.env, and a note on
     any CLI version drift vs the previous entry. -->

## 0.0.0

- Initial packaging of Podiom as a Home Assistant add-on.
