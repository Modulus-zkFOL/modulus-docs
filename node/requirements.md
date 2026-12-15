---
description: What a machine needs to run a Modulus testnet node.
---

# Requirements

| | |
| --- | --- |
| Operating system | Linux on x86_64 with glibc 2.34 or newer. Going by their published glibc versions, Ubuntu 22.04, Debian 12 and RHEL 9 or later meet this. |
| Java | A Java runtime. The node is built and tested with OpenJDK 8. One validating node has also run on OpenJDK 21. |
| Memory | The start command on these pages gives the node a 2 GB heap. Nodes in our rehearsals used between 0.4 and 1.3 GB of resident memory. |
| Disk | 12 to 17 MB per node at 770 blocks. It grows with the chain. |
| Network | TCP port 9023 for peers, reachable from the other operators. The REST API listens on port 9052 and should stay private. |
| Clock | Keep the system clock synchronised. Blocks carry timestamps, and a node with a wrong clock rejects valid blocks or produces ones others reject. |

## Why Linux on x86_64

The node itself is a Java program and runs anywhere Java does. The requirement comes from the verifier library, `libzkfol_zinc_plus.so`, which is a native library built for Linux on x86_64. It uses the plain x86_64 instruction set, so it does not need a recent processor.

A node that cannot load the library still starts and follows the chain, but it refuses every predicate spend and stops at the first block that contains one. The node logs this at startup. See [Troubleshooting](troubleshooting.md).

## Two nodes on one machine

Several nodes can run on one machine for testing, each with its own data directory and ports. Start them one at a time, a few seconds apart. Two nodes started in the same instant can leave one of them with an empty network configuration, and that node comes up on a different chain. [Start and check](start-and-check.md) shows how to tell.
