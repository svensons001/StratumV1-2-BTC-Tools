<!-- SPDX-License-Identifier: MIT; Copyright (c) 2026 Sven Hotzkow -->

# Stratum V2 four-container deployment

Deployment snapshot for the four services Pool, Job Declarator Client (JDC), Translator, and Web UI. Miner workers connect as external clients and are not separate Docker services.

The authored files in `deployment/` are licensed under MIT; see [deployment/LICENSE-MIT](deployment/LICENSE-MIT). The root license texts are preserved unchanged from the original Stratum repository. This snapshot does not relicense upstream source, container images, binaries, or third-party components; their respective upstream licenses continue to apply.

The Compose stack has no fixed worker-count setting and is intended to support more than 100 connected workers. Practical capacity depends on software limits, host resources, networking, and miner workload. This is not a measured throughput guarantee; see [deployment/README.md](deployment/README.md) for documented limits and setup instructions.

The pool and JDC payout destinations are intentionally included in the deployment documentation. Do not add wallet secrets, authority private keys, live runtime configuration, or worker inventories.

This repository contains a deployment snapshot, not a mirror of the full Forgejo source tree.
