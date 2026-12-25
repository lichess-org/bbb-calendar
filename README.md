```bash
bun install

bun run dev
```

## Docker

```bash
docker build -t calendar .
docker run -p 3000:3000 --env-file .env calendar
```

## Release

Tag a commit on `main` and push the tag:

```bash
git tag v1.2.3 && git push origin v1.2.3
```

CI pushes `ghcr.io/lichess-org/bbb-calendar:1.2.3`, `1.2` and `latest`, and Flux deploys the newest `X.Y.Z` within 5 minutes. Prereleases such as `v1.2.3-rc.1` are built but not deployed. How it runs is in `iac/baremetal/talos/bbb-calendar` in [lichess-org/sysadmin](https://github.com/lichess-org/sysadmin).
