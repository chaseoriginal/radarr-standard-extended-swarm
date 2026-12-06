# radarr-standard-extended-swarm

Second STANDARD (1080p) Radarr instance, dedicated to extended / director's
cut / unrated editions. It is a peer of `radarr-extended-swarm`, not a
replacement for it.

| | |
|---|---|
| Purpose | Holds the extended cut of a movie; the primary instance holds the theatrical |
| Root folder | `/movies/Standard-Extended` -> host `/media/Multimedia/Movies/Standard-Extended` |
| Host port | 7880 (host mode, pinned to ore-dock-110-6) |
| Live service | `svc:radarr-standard-extended-swarm_radarr-standard-extended` |
| Git repo | https://github.com/chaseoriginal/radarr-standard-extended-swarm |
| Compose file | `docker-compose.yml` |
| Auto-update poll | every 900s |

## Why a second instance

Radarr stores exactly one file per movie. A second grab of the same title in
the same instance either is rejected ("not an upgrade") or replaces the first
file. Edition variants therefore need one instance per version slot.

## Plex

Plex library section 1 ("Movies") holds several locations
(`/media/Movies/Standard`, `/media/Movies/4K`, ...) and merges the same
title from different locations into one movie with multiple versions. Adding
`/media/Movies/Standard-Extended` as another location of that section makes
the extended cut show up as an extra version of the same movie.

## Edition steering

Custom formats `Edition - Extended`, `Edition - Director's Cut`,
`Edition - Unrated`, `Edition - Special Edition`, `Edition - Ultimate` and
`Edition - Criterion` score +10000 in this instance's quality profile and the
profile's minimum custom format score is 9000, so only releases whose title
carries an edition marker are eligible. The primary instance keeps its own
profile unchanged, so the two instances never fetch the same release.

## Files

- `docker-compose.yml` - derived from the live service spec of the sibling
  `radarr-extended-swarm` stack, with a different config volume, a different
  host port and a different root folder. Named volumes are declared with an
  explicit `name:` on purpose: Docker Swarm prefixes a plain named volume
  with the stack name, and a mismatched name mounts a brand new EMPTY volume.
- `.env.example` - no variables required today.

## How a change is deployed

1. Edit `docker-compose.yml` and push to `main`.
2. Portainer polls the repo and redeploys automatically (15m).

## Verifying a deployment

```bash
docker service ls --filter name=svc:radarr-standard-extended-swarm
docker service inspect svc:radarr-standard-extended-swarm_radarr-standard-extended \
  --format '{{json .Spec.TaskTemplate.ContainerSpec.Mounts}}'
```
A healthy stack shows `1/1` and the same volume names as before.
