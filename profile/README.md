# CBFX Labs

VFX pipeline, tooling and web properties for CBFX. Everything live is in this
org; the personal `biggieAI` account holds only archived predecessors.

## Naming

`cbfx-<domain>-<name>` — the domain says where it runs.

| Domain | Runs on |
|---|---|
| `pipeline` | Nuke / the Linux box / the farm |
| `sgtk` | ShotGrid Toolkit apps, launched from SG Desktop |
| `service` | Cloudflare Workers and APIs |
| `web` | Sites and front ends |

## Repos

### Pipeline
| Repo | What it is |
|---|---|
| [cbfx-pipeline-nuke](https://github.com/cbfx-labs/cbfx-pipeline-nuke) | The Nuke workspace — gizmos, tools, submitters, ToolSets (Nuke 16 / Qt6). The deploy source for `/shows/studio/_apps`. |

### ShotGrid Toolkit apps
| Repo | What it is |
|---|---|
| [cbfx-sgtk-ingest](https://github.com/cbfx-labs/cbfx-sgtk-ingest) | Plate / media ingest |
| [cbfx-sgtk-delivery](https://github.com/cbfx-labs/cbfx-sgtk-delivery) | Delivery build and render |
| [cbfx-sgtk-timelogger](https://github.com/cbfx-labs/cbfx-sgtk-timelogger) | Time logging |
| [cbfx-sgtk-archiver](https://github.com/cbfx-labs/cbfx-sgtk-archiver) | Shot / project archiving |
| [cbfx-sgtk-deleter](https://github.com/cbfx-labs/cbfx-sgtk-deleter) | Safe entity and media deletion |

### Services and web
| Repo | What it is |
|---|---|
| [cbfx-web-labs](https://github.com/cbfx-labs/cbfx-web-labs) | `labs.biggie.pro` — Labs site + project-manager module (Worker, D1, R2, KV) |
| [cbfx-service-hub-api](https://github.com/cbfx-labs/cbfx-service-hub-api) | Hub API — Cloudflare Worker behind Access (ShotGrid / EC2 / Deadline proxy) |
| [cbfx-web-hub](https://github.com/cbfx-labs/cbfx-web-hub) | Hub — internal dashboard and landing pages |
| [cbfx-web-hangar](https://github.com/cbfx-labs/cbfx-web-hangar) | VTEK // Hangar — VFX production tracker |
| [cbfx-web-ai-router](https://github.com/cbfx-labs/cbfx-web-ai-router) | AI Router — GPT-ideation to Claude-execution routing UI |

### Scaffolding
| Repo | What it is |
|---|---|
| [cbfx-template](https://github.com/cbfx-labs/cbfx-template) | Starting point for a new CBFX repo |

## Conventions

- **`STATE.md` in every repo** — current status, what is next, what is blocked.
  Read it before touching anything; it is the handoff note.
- **`main` only.** Branch for a change, merge, delete the branch.
- **`.gitattributes` carries `* -text`.** Several of these working trees are the
  deploy source for a Linux box; git must not rewrite line endings on checkout.
- **Backups (`archive/`, `_archive/`, `.bak`) are ignored.** Git is the history.
