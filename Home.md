<!-- Copied from docs/README.md in the repository; edit it there, not here. -->
# baton documentation

| Page | For |
|---|---|
| [README](https://github.com/Onethybeing/baton#readme) | What baton is, install, the main commands, how it works |
| [Command reference](Commands) | Every command and option |
| [Handoff and shared memory](Handoff-and-Shared-Memory) | Switching accounts and tools without losing context; `baton note` and `baton context` |
| [Configuration](Configuration) | Environment variables and the files in `~/.baton` |
| [Troubleshooting](Troubleshooting) | Common problems and fixes |
| [Contributing](https://github.com/Onethybeing/baton/blob/main/CONTRIBUTING.md) | Building, testing and sending changes |

The source of these pages is the repo's `docs/` folder, checked by `go test ./tests/repo`: every `baton` command, setting and link they mention must exist,
and every setting baton reads must be documented.
