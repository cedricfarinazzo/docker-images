# rover

[Apollo Rover CLI](https://www.apollographql.com/docs/rover/) + [Supergraph composition plugin](https://www.apollographql.com/docs/federation/) baked into a single multi-arch image. Drop-in for any federated GraphQL stack that needs `rover supergraph compose` during stack bring-up — no per-deploy CLI download, no plugin warmup.

```bash
docker pull ghcr.io/cedricfarinazzo/rover:latest
```

## Tags

Every release publishes immutable per-combo tags plus rolling aliases.

### Immutable

```
<semver>-rover<X.Y.Z>-sg<X.Y.Z>-debian<codename>
```

Example: `2.0.0-rover1.1.0-sg2.15.8-debiantrixie`.

### Rolling aliases

| Tag | Points to |
|---|---|
| `latest` | newest semver, default combo (rover + supergraph + debian defaults from `versions.json`) |
| `<semver>` | newest combo for that semver |
| `<major>.<minor>` | newest patch in that minor |
| `<major>` | newest minor in that major |
| `latest-debian<codename>` | newest semver on that distro |
| `latest-rover<X.Y.Z>` | newest semver pinning that rover version |
| `latest-sg<X.Y.Z>` | newest semver pinning that supergraph version |

### Nightly tags

Rebuilt every night without cache: same rover and supergraph versions, up-to-date Debian packages.

| Tag | Points to |
|---|---|
| `nightly` | last night's default combo |
| `nightly-debian<codename>` | last night, that distro |
| `nightly-rover<X.Y.Z>` | last night, that rover version |
| `nightly-sg<X.Y.Z>` | last night, that supergraph version |
| `nightly-rover<X.Y.Z>-sg<X.Y.Z>-debian<codename>` | last night, that combo |
| `nightly-YYYYMMDD-rover<X.Y.Z>-sg<X.Y.Z>-debian<codename>` | dated snapshot, never moved |

## Architectures

`linux/amd64` + `linux/arm64`. Same manifest. `docker pull` picks the right arch automatically.

## Build args

| Arg | Default | What |
|---|---|---|
| `ROVER_VERSION` | `1.1.0` | Apollo Rover CLI version (pulled from `https://rover.apollo.dev/nix/v<ver>`) |
| `SUPERGRAPH_VERSION` | `2.15.8` | Supergraph plugin version (pulled from `https://rover.apollo.dev/tar/supergraph/<arch>/v<ver>`) |
| `DEBIAN_VERSION` | `trixie` | Debian codename for base image |

## Downstream usage

### As-is (docker-compose example)

```yaml
rover:
  image: ghcr.io/cedricfarinazzo/rover:latest
  command: ["supergraph", "compose", "--config", "/supergraph.yaml", "--output", "/schema/schema.graphql"]
  volumes:
    - ./apollo-router/supergraph.yaml:/supergraph.yaml:ro
    - schema_composed:/schema
  depends_on:
    api-a: { condition: service_healthy }
    api-b: { condition: service_healthy }
```

The image already sets `APOLLO_ELV2_LICENSE=accept` + `APOLLO_ROVER_SKIP_UPDATE_CHECK=1` — no extra env needed for the standard compose flow.

In `supergraph.yaml`, pin the plugin that the image carries:

```yaml
federation_version: =2.15.8
```

Without an exact version, rover looks for a newer plugin online at each run, and uses the one in the image only when it is offline.

### Pin a specific combo

```yaml
image: ghcr.io/cedricfarinazzo/rover:2.0.0-rover1.1.0-sg2.15.8-debiantrixie
```

### Smoke test

```bash
docker run --rm ghcr.io/cedricfarinazzo/rover:latest --version
docker run --rm --entrypoint /root/.rover/bin/supergraph-v2.15.8 \
  ghcr.io/cedricfarinazzo/rover:latest --version
```

## Upstream sources

- Apollo Rover CLI: <https://github.com/apollographql/rover>
- Supergraph plugin: shipped with [`@apollo/composition`](https://www.npmjs.com/package/@apollo/composition); binary distributed via `rover.apollo.dev`.

## License

MIT — see repo root [`LICENSE`](../LICENSE).
