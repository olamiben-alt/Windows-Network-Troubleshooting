# Lab 02 – Network connectivity troubleshooting

**Olalekan Famuyiwa · Windows home lab · Simulated support ticket 002**

## Ticket summary

A remote employee reports that Microsoft Teams calls occasionally freeze while websites continue to load. I used Windows Command Prompt to check for packet loss and delays between the laptop and two external destinations.

**Status — Open for further investigation.** All 162 ping requests received replies. I could not establish the cause of the freezes because the tests did not capture an affected Teams call.

## End-to-end measurements

| Destination | Command | Replies / sent | Loss | Min | Average | Max |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Google Public DNS | `ping -t 8.8.8.8` | 62 / 62 | 0% | 6 ms | 9 ms | 22 ms |
| Cloudflare | `ping -n 100 1.1.1.1` | 100 / 100 | 0% | 6 ms | 8 ms | 21 ms |

I stopped the continuous Google test with **Ctrl+C**. The Cloudflare test stopped automatically after 100 requests. Google's average round-trip time matched the 9 ms baseline from Lab 01.

These tests measured ICMP reachability. They did not measure DNS lookup speed, available bandwidth or Teams media quality.

## Route investigation

### 1. Trace the route with `tracert 8.8.8.8`

| Hop | Probe responses | Observation |
| --- | --- | --- |
| 1 | 2, 2, 3 ms | The home gateway responded to all three probes. |
| 2 | 5, 5, 5 ms | The upstream router responded. |
| 3 | No replies | All three probes timed out. |
| 4 | Timeout, 6 ms, timeout | One probe received a reply. |
| 5–8 | 6–13 ms | All four hops responded. |
| 9 | 9, 9, 7 ms | The destination responded to all three probes. |

The trace reached Google at hop 9. A router can forward traffic while limiting replies to diagnostic probes, so the timeouts at hops 3 and 4 alone do not establish a forwarding fault.

### 2. Investigate the timeouts with `pathping 8.8.8.8`

The route discovery stopped at hop 3. After 50 seconds of sampling, the gateway showed 0/100 lost and a 3 ms round-trip time. The source-to-hop measurement for hop 2 showed 100/100 lost.

**Why I kept the result inconclusive** — PathPing did not collect destination statistics. The 100% figure describes missing replies in the measurement to hop 2. It cannot establish how much traffic reached Google during that interval. ICMP filtering or rate limiting could explain the result. The separate successful ping tests also cannot rule out a temporary interruption.

## Next steps during a freeze

1. Record the time and check Teams call health for packet loss, jitter and round-trip time.
2. Run continuous pings to the local gateway and an external address in separate windows. Compare the timing of delays with the call symptoms.
3. If both targets slow down together, check Wi-Fi signal and repeat over Ethernet. If only the external target slows down, check competing traffic and compare a second external target.
4. If the pings remain steady, review Teams media statistics and laptop CPU and memory usage before closing or escalating the ticket.

## Skills demonstrated

Windows command-line diagnostics, route tracing, interpretation of ICMP timeouts, comparison of packet loss and latency, and support ticket documentation.
