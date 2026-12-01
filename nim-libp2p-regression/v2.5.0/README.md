# Nim-libp2p v2.5.0 Regression Report

We ran nim-libp2p v2.5.0 with lsquic 0.11.3 at 1000 nodes with kad-dht discovery, 1 msg/s, 600 messages, across the three muxers, at 1KB and 50KB, on the cluster and in Shadow. Nodes ran at the default connection cap of 250. The v2.4.0 cluster runs used 1100, so we also ran the v2.5.0 cluster runs at 1100. The tables give the cap in brackets.

## Headline

- **Formation:** at cap 250 the network now forms fully, with all 1000 nodes at dLow 13.5 min after creation.
- **Reliability:** 100% on every cluster and Shadow run. ~~v2.4.0 Shadow at cap 250 was 94 to 97%.~~
- **Latency:** same as v2.4.0 at cap 1100. At cap 250 the 1KB p99 is about 10 ms higher on mplex and yamux.
- **Resources:** WAN 50KB bandwidth is down by a third on mplex and yamux. At the same cap, yamux uses 13 to 15 MB more memory per node. Another run with a different chronos version confirms that it comes from chronos 4.2.2. With chronos 4.4.1, yamux matches v2.4.0.

| run | status |
|---|---|
| Formation at cap 250, cluster, mplex 1KB | pass |
| Cluster, 1KB, mplex / yamux / quic | pass |
| Cluster, 50KB, mplex / yamux / quic | pass |
| Cluster WAN matrix, 1KB | pass |
| Cluster WAN matrix, 50KB | pass |
| Scenario 1: cluster, 1KB, quic, degraded link | pass |
| Scenario 2: cluster, 1KB, quic, node churn | pass |
| Scenario 3: cluster, 1KB, quic, network partition | pass |
| Shadow, 1KB and 50KB, three muxers | pass |

## Cluster runs, 1KB

| version (cap) | muxer | delivery | p50 (ms) | p95 (ms) | p99 (ms) | max (ms) |
|---|---|---|---|---|---|---|
| v2.5.0 (250) | mplex | 100% | 8 | 17 | 31 | 230 |
| v2.5.0 (250) | yamux | 100% | 8 | 17 | 30 | 363 |
| v2.5.0 (250) | quic | 100% | 8 | 15 | 26 | 632 |
| v2.5.0 (1100) | mplex | 100% | 8 | 16 | 21 | 153 |
| v2.5.0 (1100) | yamux | 100% | 8 | 15 | 20 | 213 |
| v2.5.0 (1100) | quic | 100% | 8 | 16 | 22 | 291 |
| v2.4.0 (1100) | mplex | 100% | 8 | 15 | 21 | 127 |
| v2.4.0 (1100) | yamux | 100% | 8 | 15 | 25 | 230 |
| v2.4.0 (1100) | quic | 100% | 8 | 16 | 24 | 277 |

![latency_1k_xversion](img/latency_1k_xversion.jpg)

Resources per node (bandwidth mean over the publishing window, other columns medians):

| version (cap) | muxer | bandwidth in/out KB/s | container MB | nim-GC MB | connections per node | mesh peers per node |
|---|---|---|---|---|---|---|
| v2.5.0 (250) | mplex | 10.4 / 10.4 | 51 | 50 | 227 | 6 |
| v2.5.0 (250) | yamux | 11.0 / 11.0 | 53 | 51 | 221 | 6 |
| v2.5.0 (250) | quic | 9.5 / 9.5 | 47 | 36 | 230 | 6 |
| v2.5.0 (1100) | mplex | 12.1 / 12.1 | 45 | 41 | 233 | 8 |
| v2.5.0 (1100) | yamux | 12.8 / 12.8 | 55 | 52 | 230 | 8 |
| v2.5.0 (1100) | quic | 11.0 / 11.0 | 46 | 34 | 229 | 8 |
| v2.4.0 (1100) | mplex | 12.2 / 12.2 | 42 | 40 | 232 | 8 |
| v2.4.0 (1100) | yamux | 12.7 / 12.7 | 41 | 40 | 232 | 7 |
| v2.4.0 (1100) | quic | 11.1 / 11.1 | 44 | 32 | 225 | 8 |

![xver_1k_bandwidth](img/xver_1k_bandwidth.jpg)

![xver_1k_memory](img/xver_1k_memory.jpg)

![xver_1k_connections](img/xver_1k_connections.jpg)

## Cluster runs, 50KB

| version (cap) | muxer | delivery | p50 (ms) | p95 (ms) | p99 (ms) | max (ms) |
|---|---|---|---|---|---|---|
| v2.5.0 (250) | mplex | 100% | 43 | 94 | 123 | 269 |
| v2.5.0 (250) | yamux | 100% | 39 | 78 | 108 | 365 |
| v2.5.0 (250) | quic | 100% | 69 | 140 | 309 | 945 |
| v2.5.0 (1100) | mplex | 100% | 39 | 89 | 120 | 360 |
| v2.5.0 (1100) | yamux | 100% | 37 | 78 | 113 | 922 |
| v2.5.0 (1100) | quic | 100% | 72 | 405 | 617 | 879 |
| v2.4.0 (1100) | mplex | 100% | 35 | 88 | 122 | 485 |
| v2.4.0 (1100) | yamux | 100% | 34 | 75 | 100 | 259 |
| v2.4.0 (1100) | quic | 100% | 73 | 378 | 674 | 1130 |

![latency_50k_xversion](img/latency_50k_xversion.jpg)

| version (cap) | muxer | bandwidth in/out KB/s | container MB | nim-GC MB | connections per node | mesh peers per node |
|---|---|---|---|---|---|---|
| v2.5.0 (250) | mplex | 251.3 / 251.1 | 56 | 54 | 226 | 6 |
| v2.5.0 (250) | yamux | 234.9 / 234.9 | 59 | 56 | 230 | 6 |
| v2.5.0 (250) | quic | 256.9 / 256.9 | 57 | 42 | 210 | 6 |
| v2.5.0 (1100) | mplex | 248.0 / 247.9 | 53 | 50 | 237 | 8 |
| v2.5.0 (1100) | yamux | 242.4 / 242.3 | 62 | 60 | 236 | 8 |
| v2.5.0 (1100) | quic | 254.5 / 254.6 | 58 | 42 | 232 | 8 |
| v2.4.0 (1100) | mplex | 254.6 / 254.8 | 49 | 47 | 231 | 7 |
| v2.4.0 (1100) | yamux | 254.7 / 254.7 | 48 | 47 | 229 | 8 |
| v2.4.0 (1100) | quic | 250.8 / 250.9 | 55 | 38 | 223 | 7 |

![xver_50k_bandwidth](img/xver_50k_bandwidth.jpg)

![xver_50k_memory](img/xver_50k_memory.jpg)

![xver_50k_connections](img/xver_50k_connections.jpg)

## Cluster runs with WAN profile (50 ms, 50 Mbit), 1KB

| version (cap) | muxer | delivery | p50 (ms) | p95 (ms) | p99 (ms) | max (ms) |
|---|---|---|---|---|---|---|
| v2.5.0 (250) | mplex | 100% | 123 | 206 | 218 | 488 |
| v2.5.0 (250) | yamux | 100% | 123 | 206 | 220 | 568 |
| v2.5.0 (250) | quic | 100% | 128 | 196 | 214 | 311 |
| v2.5.0 (1100) | mplex | 100% | 127 | 209 | 226 | 322 |
| v2.5.0 (1100) | yamux | 100% | 127 | 210 | 225 | 406 |
| v2.5.0 (1100) | quic | 100% | 130 | 210 | 220 | 284 |
| v2.4.0 (1100) | mplex | 100% | 124 | 207 | 216 | 311 |
| v2.4.0 (1100) | yamux | 100% | 131 | 215 | 249 | 309 |
| v2.4.0 (1100) | quic | 100% | 130 | 210 | 220 | 375 |

![latency_wan_1k_xversion](img/latency_wan_1k_xversion.jpg)

| version (cap) | muxer | bandwidth in/out KB/s | container MB | nim-GC MB | connections per node | mesh peers per node |
|---|---|---|---|---|---|---|
| v2.5.0 (250) | mplex | 11.2 / 11.2 | 53 | 50 | 238 | 6 |
| v2.5.0 (250) | yamux | 11.5 / 11.5 | 55 | 52 | 237 | 6 |
| v2.5.0 (250) | quic | 9.8 / 9.8 | 47 | 36 | 231 | 6 |
| v2.5.0 (1100) | mplex | 13.3 / 13.3 | 45 | 42 | 236 | 8 |
| v2.5.0 (1100) | yamux | 14.0 / 13.9 | 56 | 53 | 235 | 8 |
| v2.5.0 (1100) | quic | 11.3 / 11.3 | 44 | 32 | 222 | 8 |
| v2.4.0 (1100) | mplex | 13.2 / 13.2 | 41 | 39 | 232 | 8 |
| v2.4.0 (1100) | yamux | 14.1 / 14.1 | 41 | 37 | 229 | 8 |
| v2.4.0 (1100) | quic | 11.2 / 11.2 | 42 | 31 | 221 | 8 |

![xver_wan_1k_bandwidth](img/xver_wan_1k_bandwidth.jpg)

![xver_wan_1k_memory](img/xver_wan_1k_memory.jpg)

![xver_wan_1k_connections](img/xver_wan_1k_connections.jpg)

## Cluster runs with WAN profile (50 ms, 50 Mbit), 50KB

| version (cap) | muxer | delivery | p50 (ms) | p95 (ms) | p99 (ms) | max (ms) |
|---|---|---|---|---|---|---|
| v2.5.0 (250) | mplex | 100% | 1153 | 1700 | 1863 | 3170 |
| v2.5.0 (250) | yamux | 100% | 1142 | 1736 | 1923 | 2726 |
| v2.5.0 (250) | quic | 100% | 486 | 694 | 825 | 2237 |
| v2.5.0 (1100) | mplex | 100% | 1281 | 1791 | 1972 | 2867 |
| v2.5.0 (1100) | yamux | 100% | 1252 | 1755 | 1922 | 2742 |
| v2.5.0 (1100) | quic | 100% | 562 | 793 | 1787 | 2799 |
| v2.4.0 (1100) | mplex | 100% | 1253 | 1786 | 1972 | 2702 |
| v2.4.0 (1100) | yamux | 100% | 1203 | 1744 | 1908 | 2582 |
| v2.4.0 (1100) | quic | 100% | 569 | 841 | 1992 | 2953 |

![latency_wan_50k_xversion](img/latency_wan_50k_xversion.jpg)

| version (cap) | muxer | bandwidth in/out KB/s | container MB | nim-GC MB | connections per node | mesh peers per node |
|---|---|---|---|---|---|---|
| v2.5.0 (250) | mplex | 290.9 / 290.8 | 58 | 56 | 232 | 6 |
| v2.5.0 (250) | yamux | 294.0 / 294.2 | 61 | 58 | 236 | 6 |
| v2.5.0 (250) | quic | 291.8 / 291.8 | 59 | 38 | 233 | 6 |
| v2.5.0 (1100) | mplex | 317.5 / 317.5 | 52 | 50 | 236 | 8 |
| v2.5.0 (1100) | yamux | 311.5 / 311.4 | 62 | 59 | 235 | 8 |
| v2.5.0 (1100) | quic | 313.1 / 312.9 | 64 | 41 | 233 | 8 |
| v2.4.0 (1100) | mplex | 487.8 / 487.8 | 51 | 48 | 235 | 8 |
| v2.4.0 (1100) | yamux | 462.2 / 462.2 | 49 | 46 | 231 | 8 |
| v2.4.0 (1100) | quic | 361.8 / 361.7 | 62 | 36 | 221 | 8 |

![xver_wan_50k_bandwidth](img/xver_wan_50k_bandwidth.jpg)

![xver_wan_50k_memory](img/xver_wan_50k_memory.jpg)

![xver_wan_50k_connections](img/xver_wan_50k_connections.jpg)

- The bandwidth drop comes with fewer duplicates and pulls. At cap 1100 the duplicate ratio is 5.35 / 5.27 / 5.20 (mplex / yamux / quic) against 8.35 / 8.10 / 6.05 on v2.4.0, and the mean IWANT sent per node is 520 / 512 / 437 against 1769 / 1564 / 859. On the unshaped 50KB runs both counters stay about the same.
- Both match [#3016](https://github.com/iftech/nim-libp2p/pull/3016) (a queued relay is cancelled when the peer already has the message) and [#3043](https://github.com/iftech/nim-libp2p/pull/3043) (an IWANT already in flight is not sent again).

## Adverse conditions, quic 1KB

**Scenario 1: Degraded link** (200 ms delay, 50 ms jitter, 1% loss on every pod):

| item | expectation | v2.5.0 (250) | v2.5.0 (1100) | v2.4.0 (1100) |
|---|---|---|---|---|
| delivery | 100% | 100% (600000 log lines, counter 599400) | 100% | 100% |
| median latency | 2 to 4 hops of injected delay | 412 ms = 2.1 hops | 375 ms = 1.9 hops | 380 ms = 1.9 hops |
| latency tail (ms) | p99 within a few times the median, max not running away | p95 660, p99 761, max 1543 | p95 644, p99 741, max 1048 | p95 611, p99 697, max 1041 |
| mesh peers per node | unchanged from the plain run | 6 vs 6 | 8 vs 8 | 7 vs 8 |

**Scenario 2: Node churn** (200 of 1000 nodes scaled down 120 s into publishing, held 90 s, rejoined):

| item | expectation | v2.5.0 (250) | v2.5.0 (1100) | v2.4.0 (1100) |
|---|---|---|---|---|
| delivery, whole run | below 100% | 571533 of 600000 (95.3%) | 570424 (95.1%) | 567922 (94.7%) |
| delivery, nodes that stayed up | 100%, every one | 600 of 600 on all 800 | 600 of 600 on all 800 | 600 of 600 on all 800 |
| delivery, churned nodes | every miss inside one unbroken gap per node | 142.3 missed on average, 135.9 in one stretch | 147.9 missed on average, all in one stretch | 160.4 missed on average, all in one stretch |
| misses outside that gap | 0 | 149 of 200 nodes, all while their mesh was still forming (worst 26 messages over 30 s) | 2 of 200 nodes, worst 2 messages over 3 s | 2 of 200 nodes, worst 3 messages over 4 s |
| observed outage per node | measured from the gap, next to the configured 90 s | 145 s median, 176 s worst | 158 s median, 178 s worst | 168 s median, 188 s worst |
| mesh peers after rejoin | back to the plain-run value | median 6, range 4 to 8 (plain run 6) | median 5, range 4 to 8 (plain run 8) | median 5, range 4 to 8 (plain run 8) |

- At cap 250 most churned nodes get one message about 41 s after rejoining, while their mesh is still forming, and then miss a few more (median 5). That splits their gap in two, so the check counts the later misses as outside it. At cap 1100 they get nothing until the mesh is back. The last miss comes at the same point at both caps, median 52 s after the rejoin and at most 70 s, so the recovery is the same.

**Scenario 3: Network partition** (halves split before formation, healed at message 300 of 900):

| item | expectation | v2.5.0 (250) | v2.5.0 (1100) | v2.4.0 (1100) |
|---|---|---|---|---|
| delivery under the split, own half | every message reaches its whole half | 299 of 299 | 299 of 299 | 299 of 299 |
| delivery under the split, other half | 0 | 0 | 0 | 0 |
| time to reconverge after the heal | under 10 s | 7 s | 6 s | 5 s |
| delivery after reconvergence | 100% of all nodes | 595 of 595 messages reached all 1000 | 596 of 596 | 598 of 601; the other 3 were published before reconvergence |
| latency in the first 30 s after the heal (ms) | a brief spike | p50 9 / p99 2873 / max 2912 | p50 9 / p99 2382 / max 2392 | p50 9 / p99 2537 / max 2612 |
| latency after that (ms) | back to baseline | p50 11 / p99 333 / max 1722 | p50 11 / p99 92 / max 560 | p50 11 / p99 245 / max 550 |

- The tail after the merge is on deliveries across the two halves. From 2 min after the heal, same-half p95/p99 is 11/28 ms at cap 250 and 13/31 ms at cap 1100. Cross-half p95/p99 is 281/417 ms at cap 250, 61/117 ms at cap 1100, and 194/278 ms on v2.4.0.

![latency_scenarios](img/latency_scenarios.jpg)

## Shadow

Same setup as the v2.4.0 Shadow runs: 1000 nodes, kad-dht, seed 1, one node per /24, 600 messages at 1 msg/s, and the default cap of 250 on both versions. quic runs on the tick-floor image (floor 10000, jitter 60 ms).

- **Delivery is fixed at cap 250.** v2.5.0 gets every message to all 1000 nodes on all six runs. v2.4.0 lost 3 to 6%: 8 to 32 nodes received nothing, 9 to 50 were still below dLow at the end, and most runs kept grafting and pruning while publishing. On v2.5.0 no node ends below dLow and nothing is grafted while publishing.
- **The mplex and yamux latency tail is formation.** About 220 nodes stay below dLow until 9.5 min of simulated time, but publishing starts at 5 min, so the first 300 messages carry a p99 of 700 to 800 ms. From message 300 on, p99 is at most 6 ms at 1KB and 12 ms at 50KB. quic forms faster and has no tail.
- **Gossip overhead is the same on mplex and yamux.** Duplicate ratios are within 0.3 of v2.4.0 and bandwidth within about 10%.
- **quic keeps more connections.** Nodes hold 211 when publishing starts against 116 on v2.4.0, while mplex moved from 114 to 132. More connections bring more IHAVE, more duplicates and 20 to 25% more bandwidth. This most likely comes from the nim-lsquic bump in [#3265](https://github.com/iftech/nim-libp2p/pull/3265): since nim-lsquic 0.11.1 both sides ping idle QUIC connections, and since 0.11.2 a connection is no longer closed after 60 s without stream data. The cluster shows the same change: v2.4.0 quic nodes drop most of their connections about a minute after the last message, v2.5.0 nodes keep all of them.
- **yamux uses 10 to 11 MB more nim-GC memory than mplex**, the same gap as on the cluster with chronos 4.2.2 (see Notes).

| Shadow, 1KB / 50KB | v2.5.0 mplex | v2.5.0 yamux | v2.5.0 quic | v2.4.0 mplex | v2.4.0 yamux | v2.4.0 quic |
|---|---|---|---|---|---|---|
| delivery | 100% | 100% | 100% | 94.1 / 94.9% | 94.1 / 94.8% | 95.5 / 97.2% |
| nodes below dLow at the end of publishing | 0 / 0 | 0 / 0 | 0 / 0 | 50 / 44 | 43 / 40 | 22 / 9 |
| bandwidth in KB/s | 10.8 / 212 | 11.7 / 216 | 10.1 / 275 | 9.8 / 216 | 10.5 / 214 | 8.1 / 225 |
| nim-GC MB | 24 / 33 | 35 / 43 | 23 / 32 | 30 / 42 | 39 / 55 | 24 / 30 |

<details>
<summary><b>All per-node counters</b></summary>

Counters are per-node totals over the publishing window, medians unless stated.

| Shadow, 1000 nodes, 1KB | v2.5.0 mplex | v2.5.0 yamux | v2.5.0 quic | v2.4.0 mplex | v2.4.0 yamux | v2.4.0 quic |
|---|---|---|---|---|---|---|
| delivery | 100% | 100% | 100% | 94.1% (564472) | 94.1% (564469) | 95.5% (572704) |
| nodes that received nothing | 0 | 0 | 0 | 24 | 32 | 13 |
| nodes reached per message, median (min) | 1000 (1000) | 1000 (1000) | 1000 (1000) | 941 (1) | 942 (871) | 964 (1) |
| latency p50 / p95 / p99 / max (ms) | 3 / 8 / 792 / 2445 | 3 / 6 / 705 / 2371 | 2 / 4 / 5 / 1088 | 3 / 526 / 914 / 3789 | 3 / 578 / 937 / 3988 | 2 / 103 / 424 / 3472 |
| deliveries over 100 ms | 3.7% | 2.6% | 275 of 600000 | 8.1% | 9.1% | 5.0% |
| mesh peers per node at the end of publishing (nodes below dLow) | 8 (0) | 8 (0) | 8 (0) | 8 (50) | 8 (43) | 8 (22) |
| connections per node | 160 | 161 | 216 | 154 | 157 | 134 |
| GRAFT sent during publishing (per node) | 0 | 0 | 0 | 19 | 14 | 26 |
| PRUNE received (per node) | 0 | 1 | 0 | 22 | 17 | 27 |
| IHAVE received (per node) | 15461 | 16234 | 24142 | 15994 | 15305 | 15020 |
| IWANT sent per node, median (mean, max) | 0 (21, 285) | 0 (16, 283) | 0 (1, 210) | 0 (137, 2698) | 0 (117, 2678) | 0 (30, 207) |
| duplicate ratio (duplicates per received message) | 5.15 | 5.28 | 5.98 | 5.30 | 5.38 | 4.72 |
| nim-GC memory | 24 MB | 35 MB | 23 MB | 30 MB | 39 MB | 24 MB |
| bandwidth in / out KB/s | 10.8 / 10.8 | 11.7 / 11.7 | 10.1 / 10.2 | 9.8 / 9.9 | 10.5 / 10.4 | 8.1 / 8.1 |

| Shadow, 1000 nodes, 50KB | v2.5.0 mplex | v2.5.0 yamux | v2.5.0 quic | v2.4.0 mplex | v2.4.0 yamux | v2.4.0 quic |
|---|---|---|---|---|---|---|
| delivery | 100% | 100% | 100% | 94.9% (569434) | 94.8% (568886) | 97.2% (583026) |
| nodes that received nothing | 0 | 0 | 0 | 20 | 15 | 8 |
| nodes reached per message, median (min) | 1000 (1000) | 1000 (1000) | 1000 (1000) | 959 (1) | 958 (1) | 979 (1) |
| latency p50 / p95 / p99 / max (ms) | 7 / 12 / 743 / 2356 | 7 / 13 / 778 / 2255 | 9 / 12 / 14 / 1998 | 7 / 474 / 913 / 3839 | 7 / 231 / 858 / 3706 | 9 / 70 / 335 / 5767 |
| deliveries over 100 ms | 3.3% | 3.8% | 2 of 600000 | 8.3% | 5.8% | 4.2% |
| mesh peers per node at the end of publishing (nodes below dLow) | 8 (0) | 8 (0) | 8 (0) | 8 (44) | 8 (40) | 8 (9) |
| connections per node | 170 | 178 | 216 | 160 | 162 | 133 |
| GRAFT sent during publishing (per node) | 0 | 0 | 0 | 21 | 0 | 43 |
| PRUNE received (per node) | 0 | 2 | 0 | 25 | 0 | 43 |
| IHAVE received (per node) | 18818 | 19832 | 24131 | 17475 | 18613 | 13598 |
| IWANT sent per node, median (mean, max) | 3 (22, 518) | 4 (27, 259) | 6 (9, 139) | 1 (124, 2170) | 5 (113, 1657) | 6 (31, 207) |
| duplicate ratio (duplicates per received message) | 3.24 | 3.24 | 4.54 | 3.50 | 3.48 | 3.60 |
| nim-GC memory | 33 MB | 43 MB | 32 MB | 42 MB | 55 MB | 30 MB |
| bandwidth in / out KB/s | 212 / 215 | 216 / 213 | 275 / 275 | 216 / 213 | 214 / 215 | 225 / 229 |

</details>

## Notes

- Pin and node: nim-libp2p `release/v2.5` at `25f728a9a` (there was no v2.5.0 tag when we ran), with lsquic 0.11.3, chronos 4.2.2, boringssl 0.0.14 and Nim 2.2.10, the versions nim-libp2p CI tests with. Cluster and Shadow ran master's two-binary node with this lock (`radiken/dst-test-node-regression:v2.5.0`, `radiken/dst-test-node-shadow:v2.5.0`).
- At cap 250 the cluster runs wait 900 s after the nodes are ready before publishing, since formation takes 13.5 min. The runs at cap 1100 wait 420 s, as in v2.4.0.
- The v2.4.0 Shadow runs used our single-binary node and v2.5.0 used master's two-binary node. Both build the switch, run the keepalive ping and stagger startup the same way. In v2.5.0 the bootstrap is a separate binary.
- The new outbound queue limits ([#3255](https://github.com/iftech/nim-libp2p/pull/3255)) count drops only when nim-libp2p is built with `libp2p_expensive_metrics`. Our node does not enable it, so we cannot report drops. Delivery is 100% on every run.
- yamux memory: the v2.4.0 cluster images were built with chronos 4.4 and Nim 2.2.12. Ours use chronos 4.2.2 and Nim 2.2.10, the versions nim-libp2p CI tests with. Every build on chronos 4.2 has yamux above mplex, and the v2.4.0 cluster build does not. Open streams per node are the same on both versions (about 230 yamux streams each way).

| build | chronos | yamux minus mplex nim-GC, 1KB / 50KB (MB) |
|---|---|---|
| v2.3.0 cluster | 4.2.4 | 9 / 9 |
| v2.4.0 cluster | 4.4 | 0 / 0 |
| v2.4.0 Shadow | 4.2.5 | 9 / 13 |
| v2.5.0 cluster (1100) | 4.2.2 | 11 / 10 |
| v2.5.0 Shadow | 4.2.2 | 11 / 10 |
| v2.5.0 cluster (1100), rebuilt | 4.4.1 | 0 / not run |

- We rebuilt v2.5.0 with only chronos moved to 4.4.1 (with the bearssl 0.2.13, httputils 0.5.1 and stew 0.5.2 it requires) and reran yamux 1KB at cap 1100. nim-GC memory is 41 MB against 52 MB on chronos 4.2.2, the same as mplex (41 MB) and v2.4.0 yamux (40 MB). It also stays flat while publishing (41 to 41 MB against 50 to 59 MB). Delivery, latency and bandwidth are the same as the chronos 4.2.2 run.
