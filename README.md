# PCOM-DS-Hive-Metastore-Postgresql-Ubuntu

NNP Data Store (DS) component. Pinned upstream image `bde2020/hive-metastore-postgresql:2.3.0` republished under the NNP namespace.

Published to Docker Hub and GitHub Container Registry on every push to `main`:

```
docker.io/nubonativesolution/pcom-ds-hive-metastore-postgresql-ubuntu:2.3.0-v1
docker.io/nubonativesolution/pcom-ds-hive-metastore-postgresql-ubuntu:latest
```

Architecture: `linux/amd64`. CI/CD via the shared [PCOM-CICD](https://github.com/NNP-Platform-Components-PCOM/PCOM-CICD) reusable pipeline.

## Download

The image is available from two registries.

**Docker Hub**

```bash
docker pull docker.io/nubonativesolution/pcom-ds-hive-metastore-postgresql-ubuntu:2.3.0-v1
docker pull docker.io/nubonativesolution/pcom-ds-hive-metastore-postgresql-ubuntu:latest
```

**GitHub Container Registry**

```bash
docker pull ghcr.io/nnp-platform-components-pcom/pcom-ds-hive-metastore-postgresql-ubuntu:2.3.0-v1
docker pull ghcr.io/nnp-platform-components-pcom/pcom-ds-hive-metastore-postgresql-ubuntu:latest
```

## License
Packaging files are Apache-2.0 (see `LICENSE`); the upstream image keeps its own license.
