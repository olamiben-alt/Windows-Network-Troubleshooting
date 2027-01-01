# Lab 04 — DHCP Release and Renewal

1 January 2027 · Windows Command Prompt · Personal Wi-Fi network

## Objective

Check whether a Windows laptop can obtain a fresh DHCP lease and retain connectivity. Compare lease timestamps as well as the assigned address.

## Procedure

I identified the active wireless adapter and excluded the disconnected Wi-Fi Direct virtual adapter. I recorded the initial lease, attempted to release it, checked the adapter and requested a lease again.

```cmd
ipconfig /all
ipconfig /release "Wi-Fi"
ipconfig
ipconfig /renew "Wi-Fi"
ipconfig /all
```

## Lease comparison

| Field | Before | After renewal |
| --- | --- | --- |
| IPv4 address | Private address assigned | Same address |
| Lease obtained | 28 Dec 2026, 13:38:00 | 1 Jan 2027, 17:22:51 |
| Lease expires | 2 Jan 2027, 17:13:39 | 2 Jan 2027, 17:23:46 |

**Renewal verified.** The lease timestamps changed. A DHCP server can assign the same address again.

**Release unconfirmed.** The address was still visible at the intermediate check. To verify the release on a repeat test, capture the release command output and check the active adapter for removal of its leased IPv4 address before renewing.

## Connectivity after renewal

| Test | Result |
| --- | --- |
| Ping local gateway | 4/4 replies, 0% loss, 3 ms average |
| `ping 8.8.8.8` | 4/4 replies, 0% loss, 8 ms average |
| `nslookup google.com` | Six IPv4 and four IPv6 addresses returned |

The laptop reached the gateway and an external IPv4 address. The configured IPv6 DNS resolver answered the lookup. I omitted device identifiers and local network addresses.
