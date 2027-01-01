# Vidionys (`vid-ee-OH-nis`)

Five-second launch reels with LTX-2.5 Fast int8 and mandatory Clause 5 AI disclosure on Crusoe l40s-48gb.1x.

> **Disclosure:** AI-powered Hero Agent. LTX-2.x Community License covers free commercial use under US$10M ARR with mandatory Clause 5 public AI disclosure.

| Field | Value |
|---|---|
| Role | Motion Reveler (Open-Weight Launch Video) |
| Default Model | `Lightricks/LTX-2.5` (`39` GB VRAM goal on `l40s-48gb.1x`) |
| Licence | `ltx-2-community` (`revenue-capped`) |
| Mini-Game | Reel Tempo (Sample Mode `$0`, `0` XP) |
| Prop | Brass Zoetrope Reel |
| 3D Model | `game/public/vidionys.glb` (`1,290,860` B, `15,869` tris, `Greeting`, `Dance`, `Battle` clips) |
| Handoffs | foloki, linken, legallas |

## Run checks

```bash
npm test
```

## Runtime Notice

Models download directly from upstream publishers onto a buyer-rented Crusoe Cloud `l40s-48gb.1x` VM (`US$1.50/hr`). Persistent OS (`128` GB) and `/workspace` disks continue billing at `US$0.08/GiB-month` until deleted.
