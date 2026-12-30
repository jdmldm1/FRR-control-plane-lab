# Third-Party Notices

FRR Control Plane Lab's own files are licensed under the [MIT License](LICENSE). The lab pulls and runs
the third-party images and tools below; none of them is copied into this repository, and each keeps
its own license.

## Container images

| Image | License | Source |
|---|---|---|
| `quay.io/frrouting/frr:10.2.1` | GPL-2.0-or-later | <https://github.com/FRRouting/frr> |
| `busybox:1.37` | GPL-2.0 | <https://busybox.net> |
| `networkstatic/iperf3` | BSD-3-Clause (iperf3) | <https://github.com/esnet/iperf> |
| kind node image (`kindest/node`) | Apache-2.0 (Kubernetes) plus Debian packages under their own licenses | <https://github.com/kubernetes-sigs/kind> |
| `frr-control-plane/agent:dev`, built from [FRR-control-plane](https://github.com/jdmldm1/FRR-control-plane) | MIT, on the FRR image above | See that repository's notices |

## Tools you install

[Docker](https://www.docker.com), [kind](https://github.com/kubernetes-sigs/kind) (Apache-2.0) and
[kubectl](https://github.com/kubernetes/kubectl) (Apache-2.0) are installed separately under their own
licenses.

The Go program in `cmd/mover` uses only the Go standard library (BSD-3-Clause).
