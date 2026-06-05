# streamingin-releases

Public distribution channel for **Streamingin** desktop-app installers and
auto-update metadata (`latest.yml`, `*.exe` / `*.dmg`, blockmaps).

> ⚠️ **Release assets only — NO source code is ever pushed here.**
> The application source lives in a **private** repository. This public repo
> exists solely so the in-app auto-updater (electron-updater) can read release
> metadata **anonymously** while the source stays private.

## Channels (one repo, two release types)

| CI branch | Publishes as | Who consumes it |
|---|---|---|
| `staging` | GitHub **pre-release** (`rc.*`) | Pre-Prod builds (`allowPrerelease = true`) |
| `main`    | GitHub **full release**        | Prod builds (`allowPrerelease = false`) |

Assets are produced and uploaded by CI via `electron-builder --publish`.
**Do not commit source here.**
