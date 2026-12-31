# Lab 03 — DHCP and DNS troubleshooting on Windows

31 December 2026 · Personal lab · Windows Command Prompt

## Objective

Check how a Windows laptop obtained its network settings, then verify that name resolution works after clearing the local DNS cache.

## Procedure and evidence

| Step | Command | Observation |
| --- | --- | --- |
| Inspect the lease | `ipconfig /all` | DHCP was enabled. The adapter held a private IPv4 address on a /24 network with an active lease. The DHCP server and default gateway shared an address. |
| Test the resolver | `nslookup google.com` | The resolver returned six IPv4 (A) and four IPv6 (AAAA) addresses. The server label was Unknown, but the query succeeded. |
| Inspect cached data | `ipconfig /displaydns` | A Microsoft alias (CNAME, type 5) had five seconds remaining before expiry. |
| Clear the cache | `ipconfig /flushdns` | Windows confirmed that it successfully flushed the DNS resolver cache. |
| Test name resolution and reachability | `ping google.com` | Windows resolved the name to IPv6. All four requests received replies. |
| Check the cache again | `ipconfig /displaydns \| findstr /i "google.com"` | Ten record-name lines for google.com appeared after the flush. |

## Results

| Packets sent | Received | Loss | Minimum | Average | Maximum |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 4 | 4 | 0% | 8 ms | 9 ms | 13 ms |

The laptop had an active IPv4 lease and successfully reached Google over IPv6. The final cache check confirmed that Windows had stored records for google.com again. The filtered output showed names only, so I could not verify the types of those ten entries.

## Troubleshooting lessons

- A missing resolver name can coexist with successful DNS answers. Check the returned records before diagnosing a failure.
- A DNS flush clears the local resolver cache. It does not renew a DHCP lease.
- A successful ping tests reachability to one destination. Testing a website would also require checking HTTPS.
- This was a verification exercise. I observed no DHCP or DNS outage during the lab.

## Privacy

I omitted device identifiers, local network addresses, internal hostnames and unrelated DNS cache entries.
