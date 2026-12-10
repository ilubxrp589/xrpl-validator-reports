# Our validator without xrpld: 24 hours, and its first live cold start from peers

*XRPL mainnet · 10 December 2026 · Halcyon validator report*

**Summary.** On 9 December at 10:27:54 EST our mainnet validator was switched to run with no xrpld node beside it.
Every ledger now comes from mainnet peers, our Rust engine computes it, and the validator signs only a ledger hash its
own engine computed. The C++ library (libxrpl 3.5.0) still runs alongside, as a comparison-only checker that writes
nothing. Over the first 24 hours it signed **22,429 ledgers in a row, every one on its own hash, with 0 gaps and 0
divergences**. On 10 December at 10:33 EST we stopped it and ran the validator's first live cold start (earlier ones were
rehearsals on a test machine): the old database moved aside and the whole ledger state rebuilt from mainnet peers,
with no xrpld and no RPC server. The rebuilt state has **exactly the network's state
hash**, and the validator was **back signing at the network's tip about 11.5 minutes after the stop**, on the first try.

| | |
|---|---|
| Validator | domain `halcyon-names.io` (set, not verified), master key `nHUZefPL…Yh5Sf`, XRPL mainnet. It signs validations. It is not on the published UNL (data.xrpl.org: unl false) and does not propose |
| Engine | our Rust engine, rippled 3.5.0's rules: open source (MIT), github.com/ilubxrp589/xrpl-validator, commit `faffe5e` (deploy cycle 198). libxrpl 3.5.0 alongside, comparison only |
| Windows | 24 hours without xrpld: 12-09 10:27:54 → 12-10 10:33:15 EST. The cold start: 12-10 10:33:19 → 10:44:46 EST |
| Status | **both passed.** The cold start has been tested once on mainnet, on this code. One open item (§3): blocked connection attempts from another process on the validator's machine, source not yet confirmed |

## Results at a glance

| | Result |
|---|---|
| 24 hours without xrpld | **22,429 validations signed in a row** (#108,873,359 → #108,895,787), **0 gaps, all on our own hash**; 0 divergence, panic or ERROR lines |
| Our engine vs the network, to the last heartbeat | own-hash tracker: 22,273 ledgers judged, **0 differ**. Transaction order and results: 22,273 of 22,273 ledgers exact, 2,295,281 transactions applied, 0 differences in order, results, bytes or total XRP |
| Public tracker (data.xrpl.org), last 24 h to 10:29 12-10 | **4 missed of 22,347 (99.982%)**. The 4 are the 4 ledgers around the switch-on restart (§1); 0 missed since |
| Public tracker, cold start (fetched 10:58 12-10) | **86 in the cold-start window**: #108,895,788–870 (83, no vote during the rebuild) and #108,895,910–912 (3 skipped). Last hour 86 missed of 925 (90.70%); last 24 h 86 of 22,351. The late catch-up votes counted as received |
| Cold start: the stop to the tip | stopped 10:33:15; **rebuilt in 7 min 35 s**; first vote 10:43:13; **at the tip by about 10:44:45**. Estimated beforehand: 12–30 minutes |
| State fetched from peers | **28,849,432 nodes in 318 s** (20,364,844 state objects), from 25 peers; 0 rejected, 0 missing; 13 timeouts out of 3,638 requests |
| Rebuilt state vs the network | root `BAC0289833030FE0…78AB` for ledger #108,895,790: **the same account hash** as s2.ripple.com, xrplcluster.com and our old xrpld node report for that validated ledger |
| After the cold start | the engine's full copy loaded with 0 undecodable and 0 re-encode errors; own-hash 182 judged, **0 differ**; 3 ledgers skipped during catch-up (§2); our votes seen from outside all match the network |
| Isolation | the validator's RPC and WebSocket settings point at a dead local port; a firewall blocks the old xrpld node's RPC and the main public RPC servers (Ripple's s1/s2, xrplcluster.com); **0 validator connections to the old xrpld node** at every check |

## 1. Twenty-four hours without xrpld

At switch-on the validator restarted warm onto a new launcher (`[resume] OK: #108873354 verified … rebuilt in 30.1s, 2
ledgers behind`). From then on it had no upstream xrpld: ledgers came from mainnet peers, each one proven to the hash
the trusted validators' quorum named.

| What | Number |
|---|---|
| Validations signed | **22,429 in a row**, #108,873,359 → #108,895,787, **0 gaps**, all on our own hash (22,429 of 22,429) |
| Own-hash tracker (last heartbeat, #108,895,627) | 22,273 judged; own 22,269; partial 4; **differ 0**. The trusted validators agreed with us on 22,272, differed on 0, and named no hash for 1 |
| The 4 partial ledgers | #108,873,355–358, the first 4 after the restart, built partly from borrowed pieces while the chain re-seeded. They are exactly the 4 it did not sign; the streak from #108,873,359 is unbroken |
| Transaction order and results | 22,273 of 22,273 ledgers exact; order, results and bytes differ 0; total XRP matched on 22,272, differed on 0; 2,295,281 transactions applied |
| Divergence, panic, ERROR lines in the log | **0, 0, 0** |
| Lag behind the network | "behind" lines over 24 hours: 2 ledgers ×472, 3 ×97, 4 ×29, 5 ×13, 7 ×2, 8 ×1, 10 ×1 (the 8 and the 10 at start-up). Every ledger was still signed |
| Memory (RSS) | 39.1 GB after 1 hour, 39.8 GB after 5.7 hours, 40.3 GB after 24 hours (peak 40.4 GB), on a 128 GB machine |
| Peers | about 125–130 connected all day |

**The public tracker** (data.xrpl.org, as of 10:29 EST 12-10): the last 24 hours 4 missed of 22,347 (99.982%); the
last hour 0 of 925; the UTC day of 12-09 4 missed of 21,464 (0.99981), 12-10 to 10:29 0 of 13,062. The 4 misses are the
switch-on: the old process signed up to #108,873,354 and the new one from #108,873,359, so #108,873,355–358 went
unsigned.

## 2. The cold start from peers

A cold start throws away the shortcut of a database on disk. The launcher moved the old database aside and asked the
peer tool for the newest ledger a quorum of trusted validators had validated (#108,895,790, ledger hash
`7D832443…1759`, with the quorum (28 of 35 trusted validators) reached). It then fetched every node of that ledger's
state tree from mainnet peers, every reply checked, then the whole tree recomputed bottom-up to the ledger's account
hash: ROOT PROVEN. Nothing came from xrpld or from any
RPC server.

| Time (EST) | Step |
|---|---|
| 10:33:15 | last vote before the stop: #108,895,787 |
| 10:33:19 | `START mode=cold`; `COLD` (try 1 of 2); the old database moved aside |
| 10:38:37 | `FETCHED secs=318`, **`ROOT PROVEN`** `BAC0289833030FE0AEE918F2DF30FF9DEF82B4F49CC809CE702E49EBE7EE78AB` |
| 10:40:54 | `COLD_OK secs=455`: ready at #108,895,790, 20,364,844 objects written in 137 s |
| 10:40:56 | `LAUNCH`: the engine starts warm on the rebuilt state |
| 10:41:35 | `WARM_OK`: `[resume] OK: #108895790 verified (root bac0289833030fe0) — rebuilt in 30.8s, 117 ledgers behind` |
| (during the warm start) | the engine's full copy loaded: 20,364,844 objects in 57 s, 0 undecodable, 0 re-encode errors |
| 10:43:13 | first vote back, #108,895,871 (catching up) |
| about 10:44:45 | at the tip: at 10:44:46 our last signed ledger was the network's last validated one, #108,895,966 |

**On the public tracker** (data.xrpl.org, fetched 10:58): **86 missed in the cold-start window**, #108,895,788–870 (83,
no vote during the rebuild) and #108,895,910–912 (the 3 skipped); the late catch-up votes counted as received.

**The fetch.**

| | |
|---|---|
| Nodes fetched | **28,849,432** (8,484,588 inner, 20,364,844 leaves); 0 rejected, 0 unasked, 0 missing |
| State objects | 20,364,844 (4.13 GB) |
| Received from peers | 7.12 GB, 5.80 GB of it state nodes |
| Peers | 25 used (24 at the end), 26 dialled, 1 refused us (503, full); 222 addresses known |
| Requests | 3,638 for state and 1 for the header; 3,625 replies; **13 timeouts**; 0 peer errors |
| Peer tool's memory at the end | 0.20 GB |
| Recheck | 20,364,844 leaves, 0 repeated, root = the ledger's account hash: **ROOT PROVEN** |

**The network agrees.** Checked outside the validator at 10:50 EST, ledger #108,895,790 is validated with account hash
`BAC0289833030FE0AEE918F2DF30FF9DEF82B4F49CC809CE702E49EBE7EE78AB` and ledger hash `7D832443…1759` on
**s2.ripple.com**, on **xrplcluster.com**, and on **our old xrpld node** (which the validator no longer uses). All three
match what the validator rebuilt from peers.

**Catching up.** The engine resumed 117 ledgers behind and caught up on its own computed hashes. Its first 36 votes
(from #108,895,871) went out on a warm-up basis: our own fully computed hash, nothing borrowed, matching the ledger
header the peers gave, signed before this node had heard the trusted quorum name it. From #108,895,907 every vote is on
the usual basis: our own hash, once the trusted quorum names the same one (266 OWN, 0 WITNESS since, as of 10:58).
**Three ledgers were skipped**, ledgers #108,895,910–912, the only gap: the quorum had named them and our engine's hashes for them matched the network, but
those hashes were not yet in the signer's table when it picked the next ledger. The exact timing has not been traced
further. There were no repeated or backward votes. Since the launch the own-hash tracker shows 182 judged, 181 own, 1
partial (the first ledger at resume) and **0 differ**.

**Seen from outside.** Two listens on the old xrpld node's validations stream, which hears mainnet's validators: at
about 10:47, 20 of 20 of our votes were full validations of the network's ledger hash; from 10:50:42 to 10:55:42, 76
ledgers closed and our votes for 75 of them arrived (the 76th closed as the listen ended): all 75 full validations, all
under our one signing key, **all 75 matching the network's ledger hash**.

## 3. Isolation, and one open item

- **The validator's settings.** Its RPC and WebSocket URLs point at a dead local port (127.0.0.1:9). There is no
  witness RPC. Ledgers come from mainnet peers only.
- **The firewall** on the validator's machine (nftables, loaded at boot since 12-09 11:25) rejects the old xrpld node's
  RPC and WebSocket ports (5005, 6006), Ripple's s1 and s2 public RPC and WebSocket ports (80, 443, 51233, 51234; their
  peer port 51235 stays open), and xrplcluster.com (80, 443, IPv4 and IPv6). Open: peer ports, and HTTPS to
  vl.ripple.com for the validator list. Re-checked at 10:45 on 12-10: the old node's ports 5005 and 6006 are refused.
- **The validator's connections to the old xrpld node:** 0 outbound at every check (12-09 11:24 and 16:11, 12-10 10:32
  and 10:41). The only traffic was inbound: monitoring reading the validator's status port.
- **Open item: blocked attempts from another process.** The firewall's "no xrpld" rule rejected **174,970** packets in
  total between the firewall loading (12-09 11:25) and the first read (12-10 10:47); none since (unchanged 10:47 →
  11:00). When they happened is not recorded. The s1/s2 and xrplcluster rules rejected 3, 3 and 3, consistent with our
  own reachability tests at switch-on. The 174,970 were **blocked attempts from a
  process on the same machine, very likely not the validator; the source is not yet confirmed; none reached the old
  node.** They are
  very unlikely to be the validator process: the one running since 10:41 is the same binary with the same settings and
  has added none, and no setting it reads names the old node.

## 4. What this does not show yet

- **It signs only once the trusted quorum** (or, during warm-up, the peers' ledger header) names the same hash as its
  own. Signing straight on its own computation (our step 5b) comes after run #2.
- **The C++ library is still linked**, as a checker. A Rust-only build (our step 6) comes later.
- **It depends on Ripple's validator list and on mainnet peers.** On 12-10 the peer tool used 25 peers and 1 refused it
  (503, full).
- **The cold start has been tested once on mainnet**, on the current code.
- It is not on the published UNL and does not propose, so it does not steer consensus.

## 5. What's left before run #2 (30 days, 2027-01-01 → 01-30; freeze 12-28)

1. **The encoding-library update (cycle 199).**
   - What it is: the validator moves to the Halcyon codec 0.9.1. The signing path changes, and the author's byte-for-byte check shows identical signatures.
   - What's needed: James's tap, then the gate, the windows and the deploy. Then one day running.
2. **A second cold start from peers, on the cycle 199 code.** Cycle 199 changes the peer handshake, the peer ledger source and the codec that the cold-start tools use.
   - A separate tap; ~10–12 min without votes going by today.
3. **Freeze on 12-28:** record the validator binary's fingerprint (`binary_md5` in run.json), so the run strip checks "frozen ✓". No code changes after that.
4. **Watch items, not blockers:**
   - memory (+~1.2 GB/day over the first 24 h);
   - the firewall's "no xrpld" counter staying flat.

## 6. Side effects and lessons

- **The launcher removed the oldest database backup** (from 24 September), as stated when the cold start was approved.
  Two are kept: 8 October and the one moved aside at 10:33:19 on 12-10.
- **The 3 ledgers skipped during catch-up** (§2) are the one place the cold start was not perfect. The trusted quorum
  and our own hashes agreed on all three; the signer passed them by. It is noted for follow-up.
- **The 174,970 blocked attempts** (§3) are what the firewall is for: a process that still pointed at the old node was
  blocked at the machine's edge. The next job is to name it.

## 7. Screenshots

Both from our monitoring screen at 10:49 EST, 8 minutes after the warm start, with machine names removed.

![The main page](report-main.png)

*The main page. The header's "242 in a row" counts ledgers whose whole-state hash matched mainnet since the restart (the
SIGNING GATE panel), not consecutive votes: at that moment 159 votes had gone out and 3 had been skipped during
catch-up.*

![The Independence page](report-indep.png)

*The Independence page: the road from "switch on what's built" to a Rust-only validator. Step 4, ledgers from peers,
now reads "cold start from peers · tested 2026-12-10".*

## Environment

- **Validator:** our Rust engine (`live_viewer`, commit `faffe5e`, deploy cycle 198, rippled 3.5.0's rules), libxrpl
  3.5.0 linked as a comparison-only checker; a launcher with a peer cold start (40-minute cap per try, 2 tries); an
  nftables egress firewall. AMD Ryzen 5 5500, 128 GB RAM, Linux.
- **Listening node:** our old xrpld 3.5.0 node, which the validator no longer uses; it served only as an outside
  listener and as one of the three account-hash checks.
- **Sources:** the validator's logs and launcher status, its own-hash and transaction-order heartbeats, the peer tool's
  run log and proof file, data.xrpl.org, s2.ripple.com and xrplcluster.com JSON-RPC, and the old node's validations
  stream. All times EST.
