# Lab 05 — APIPA Troubleshooting

1 January 2027 · Windows 11 Home · Oracle VirtualBox

## Objective

Reproduce Automatic Private IP Addressing (APIPA) on an isolated adapter, test DHCP renewal and restore the original IPv4 settings.

## Setup and observations

I matched Ethernet 3 to VirtualBox Host-Only Ethernet Adapter #2. VirtualBox showed its DHCP server was disabled. I recorded the static address before changing only this adapter to obtain an IPv4 address automatically through Network Connections (`ncpa.cpl`).

| Setting | Baseline | During test | Restored |
| --- | --- | --- | --- |
| IPv4 address | 192.168.253.1 | 169.254.223.93 | 192.168.253.1 |
| Subnet mask | 255.255.255.0 | 255.255.0.0 | 255.255.255.0 |
| DHCP client | Disabled | Enabled | Disabled |
| Default gateway | None | None | None |

## Diagnosis

I checked `ipconfig /all` and saw Windows label the 169.254 address as autoconfigured. I then requested a lease on the isolated adapter.

```cmd
ipconfig /renew "Ethernet 3"
```

Windows reported “unable to contact your DHCP server. Request has timed out.” This matched the known server configuration. The missing gateway alone could not explain APIPA because the baseline also had no gateway.

## Recovery and verification

I restored the original static address and subnet mask, leaving gateway and DNS blank. I checked the result with:

```cmd
netsh interface ipv4 show config name="Ethernet 3"
```

The output confirmed 192.168.253.1 on 192.168.253.0/24 with DHCP disabled and no static DNS servers. This verified configuration recovery. The exercise did not test a restored DHCP service or connectivity to another host.
