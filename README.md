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
| External URL | https://radarr-sp.echoinggreen.net (Nginx Proxy Manager vhost 103, cert from Let's Encrypt DNS-01) |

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

## Reverse proxy and DNS

The instance is published at `https://radarr-sp.echoinggreen.net`.

- Nginx Proxy Manager (local edge `10.77.110.10`, container `local-npm`)
  proxies the name to `10.77.110.60:7880` over plain HTTP. The proxy host row
  carries the shared "Private Site Access" access list (id 1), the same as the
  other Radarr vhosts.
- The certificate is a Let's Encrypt cert issued with a Route 53 DNS-01
  challenge; a new hostname needs its own certificate id.
- DNS is split-horizon and both authorities must carry the name:
  - Route 53 (public): `CNAME radarr-sp.echoinggreen.net -> lproxy.echoinggreen.net`
  - AD DNS (internal, zone `echoinggreen.net`): the same CNAME
- After creating the AD record, flush the Pi-hole resolvers
  (`pihole reloaddns`) or they keep serving the cached NXDOMAIN for the
  zone's negative TTL.

Verify from a client VLAN that can reach the proxy (`10.77.110.0/24`, or
`10.77.100.0/24`); `10.77.101.x` and `10.77.104.x` are firewalled to the DMZ
and return `000` regardless of the vhost's health.

```bash
curl -sk --resolve radarr-sp.echoinggreen.net:443:10.77.110.10 \
  https://radarr-sp.echoinggreen.net/api/v3/system/status   # 401 = vhost healthy, app wants auth
```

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
