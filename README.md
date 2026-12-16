<!-- SPDX-License-Identifier: MIT; Copyright (c) 2026 Sven Hotzkow -->

# Stratum V2 four-container deployment

This repository is a deployment snapshot for the four services Pool, Job Declarator Client (JDC), Translator, and Web UI. Miner workers connect as external clients; they are not separate Docker services. This repository does not contain the upstream SV2 implementation source tree.

## Licensing

The authored deployment files under `deployment/` are licensed under MIT by Sven Hotzkow; see [deployment/LICENSE-MIT](deployment/LICENSE-MIT). Root license texts are preserved from Forgejo project `svensons/StratumV1-2-BTC-Tools`, commit `8ce503b5a9be8a2be5540744532392b8bb6f3c2d`. Their Git blob IDs at that source ref are `LICENSE.md`: `c3f44cabda20f1754eadb77366dfc0d5e1454ea9`, `LICENSE-MIT`: `9d982a4d63256f23b8cc0854024d134e1140f4f3`, and `LICENSE-APACHE`: `261eeb9e9f8b2b4b0d119366dda99c6fd7d35c64`. This is a verifiable source reference, not a claim that the GitHub deployment snapshot contains the full upstream source tree. Container images and upstream binaries are not relicensed by the deployment license; their respective licenses apply.

## Worker capacity

Compose defines no fixed worker count or replica limit. Actual capacity above 100 simultaneous workers is unverified: this deployment has not been load-tested at that scale, and no throughput guarantee is made. The number cannot be open-ended; software, host resources, networking, and workload impose limits. See [deployment/README.md](deployment/README.md).

## Security

The UI receives the Docker socket read-write, which gives it effectively host-administrative control over the Docker daemon. Keep the UI loopback-bound or restrict it to trusted administrators through an authenticated path. The Bitcoin data directory is mounted read-only into the UI; read-only does not prevent disclosure of wallet files or RPC cookies, so use a dedicated node data directory without wallet material. Mining ports bind on all host interfaces; restrict them with the host firewall or security group. Full details are in [deployment/README.md](deployment/README.md).

## Deployment

The deployment includes pinned image references, redacted configuration templates, separate pool/JDC payout destinations, and setup instructions. Runtime secrets, authority private keys, live runtime configuration, UI state, and worker inventories are intentionally excluded.

Follow [deployment/README.md](deployment/README.md) to prepare the host and start the four-service stack. No 100+ worker load test or production-container change is included in this repository snapshot.
