# Privacy

FRR Control Plane Lab is a set of scripts and manifests that build a test network on your own machine
with Docker and kind. It has no account, telemetry or analytics and sends nothing to the developer.

The scripts pull container images from their public registries (Docker Hub, quay.io and the kind node
image), which see your IP address under their own privacy policies. Everything else, including the
lab's routers, traffic and dashboards, stays on local Docker networks and is removed by
`scripts/down.sh`.
