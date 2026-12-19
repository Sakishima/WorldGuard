# Sakishima WorldGuard — guidance for coding assistants

Project: maintained WorldGuard fork for the Sakishima Minecraft server network.
Canonical source: https://github.com/Sakishima/WorldGuard
Start with [docs/sakishima/README.md](docs/sakishima/README.md) and read the linked topic files before modifying code.

## Source and branch safety

- Current Minecraft 26.3 line: `sakishima/26.3`, derived from official EngineHub WorldGuard 7.0.22. Develop the 26.3 release here.
- Preserved Minecraft 26.2 line: `sakishima/26.2`, derived from official WorldGuard 7.0.19. Do not change it unintentionally.
- `version/7.0.x` is the fork's upstream-tracking branch; do not overwrite Sakishima changes with upstream or force-push.
- `sakishima/development` is an earlier experimental branch, not the authoritative release branch.
- The owner explicitly allowed changes to development branches without approval. Still validate changes, record results, and avoid deploying to the live server without testing.

## Non-negotiable functional requirements

- Preserve WorldGuard's permission checks and the original action of commands and clickable components.
- In /rg flags, show only region flags the sender can actually change. The current implementation is in FlagHelperBox + FlagVisibility.
- **Never translate or rename flag identifiers**, command names, permission nodes, configuration keys, enum literals, or machine-readable values such as allow/deny, true/false and unset in commands.
- Player-facing Russian text is welcome; the state flag menu labels are exactly **Разр** and **Запр**, without periods. Do not change the existing colors/contrast.
- Do not modify FAWE's red prefix; it originates outside WorldGuard.
- Preserve custom region-defined deny-message values; localize only built-in defaults and their built-in action explanations.
- External/custom flags must remain supported. Preserve pagination after filtering.
- Honor inherited and value-specific LuckPerms permissions; never use UI hiding as a security boundary.

## Engineering discipline

- Follow upstream's LGPLv3 licensing and copyright notices.
- Read current source before editing; carry forward upstream 26.3 fixes rather than copying old 26.2 files blindly.
- Keep modifications narrow and easy to port across versions. Build for Java 25, Paper API 26.3 and WorldEdit 7.4.6 as currently pinned.
- Compile and run tests with Gradle. Report passing tests only if actually run.
- Test flag visibility, access denied, player/group changes, region ownership, admin bypass, custom flags, pagination and localization on a disposable server.
- Do not publish server IPs, tokens, forwarding secrets, internal configs or personal data in the public GitHub repository.
- Record each new release change in docs/sakishima/02-implementation-status.md and future work in 04-roadmap-and-issues.md.

## Reading order

1. [01-code-requirements.md](docs/sakishima/01-code-requirements.md)
2. [02-implementation-status.md](docs/sakishima/02-implementation-status.md)
3. [03-architecture-permissions.md](docs/sakishima/03-architecture-permissions.md)
4. [04-roadmap-and-issues.md](docs/sakishima/04-roadmap-and-issues.md)
5. [05-build-test-release.md](docs/sakishima/05-build-test-release.md)
6. [06-server-context.md](docs/sakishima/06-server-context.md)
7. [07-decisions-log.md](docs/sakishima/07-decisions-log.md)
8. [08-handoff.md](docs/sakishima/08-handoff.md)

Last consolidated: 2026-12-19. This file documents known state, not a claim of passing CI or live Minecraft 26.3 testing.
