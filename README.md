# images

Container images of the L77 lab that need patches the upstream does not ship in time.

## cloudnative-vectorchord

`ghcr.io/messmedia-portfolio/cloudnative-vectorchord:17` is the upstream PostgreSQL 17 + VectorChord image for
CloudNativePG (arm64) with the Debian and Python security updates applied. The workflow rebuilds it every Monday and on
every change, scans it with Trivy and publishes only when no fixable CRITICAL or HIGH finding is left.

Tags: `17` (moves with every build) and `17-YYYYMMDD`. Use the date tag together with its digest in the manifests.
