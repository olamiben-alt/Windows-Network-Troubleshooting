# Lab 01 – Windows network configuration and connectivity

**Olalekan Famuyiwa · Windows home lab · 30 December 2026**

## Simulated support ticket

A laptop user reports intermittent internet access. I checked the Windows network configuration and tested each part of the connection to narrow down where a failure might occur.

**Outcome** — All four checks passed. I could not reproduce the reported interruption during this short test. I made no configuration changes.

## Configuration review

I ran `ipconfig /all` in Command Prompt. The laptop had a private IPv4 address and a recorded DHCP lease. The subnet mask was 255.255.255.0 (/24). The IPv4 gateway was on the same subnet and was also listed as the DHCP server and an IPv4 DNS server. I omitted device and home network addresses from this public report.

## Diagnostic evidence

I tested IPv4 connectivity first so that a DNS problem would not affect the ping results. Replace GATEWAY below with the IPv4 default gateway shown by Windows.

| Command | Replies | Loss | Min / avg / max | What I verified |
| --- | ---: | ---: | --- | --- |
| `ping 127.0.0.1` | 4/4 | 0% | 0 / 0 / 0 ms | The local IPv4 stack responded. |
| `ping GATEWAY` | 4/4 | 0% | 2 / 3 / 4 ms | The laptop could reach the router. |
| `ping 8.8.8.8` | 4/4 | 0% | 9 / 9 / 10 ms | An external IPv4 address responded. |

### DNS resolution

I ran `nslookup google.com` and received six IPv4 addresses and four IPv6 addresses. Examples included `142.251.30.139` and `2a00:1450:4009:c17::8b`.

“Non-authoritative answer” means the responding DNS server was not authoritative for the domain. This is normal when querying a recursive resolver. Receiving IPv6 records alone does not verify IPv6 connectivity.

## If the issue returns

I would record the time of the interruption and run continuous pings to the gateway and external address in separate windows using `ping -t GATEWAY` and `ping -t 8.8.8.8`. Press Ctrl+C in each window to view the summaries.

- If both targets stop responding together, check the local connection and router first.
- If only the external target stops responding, test a second external destination before investigating the upstream connection.
- If both pings succeed but websites fail, repeat the DNS lookup and test the affected website directly.

## Skills demonstrated

Windows Command Prompt, DHCP lease interpretation, IPv4 subnetting, latency and packet loss analysis, DNS troubleshooting and support ticket documentation.
