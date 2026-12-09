# SSL Inspection Lab: pfSense, Squid SSL Bump and Suricata

![pfSense](https://img.shields.io/badge/pfSense-2.7.1_CE-212121?style=flat-square&logo=pfsense&logoColor=white)
![Squid](https://img.shields.io/badge/Proxy-Squid_SSL_Bump-blue?style=flat-square)
![Suricata](https://img.shields.io/badge/IDS-Suricata-orange?style=flat-square)
![VMware](https://img.shields.io/badge/Lab-VMware_Workstation-607078?style=flat-square&logo=vmware&logoColor=white)

End-of-year project (PFA) done during a two-month internship, July to August 2026, as part of my Networks & Computer Engineering studies at EMSI Casablanca. Everything ran in an isolated virtual lab, with no connection to any production network.

## The problem

Almost all web traffic is HTTPS now. A network IDS sitting on the wire only sees the encrypted envelope, so C2 traffic, data exfiltration or a payload download inside a TLS session looks like normal browsing.

I wanted to build the standard fix, decrypting traffic at the gateway (SSL orchestration), with open-source tools only, and prove that it actually works.

## What I built

A pfSense gateway between an Ubuntu client and the internet, with:

- **Squid** as a transparent proxy using **SSL Bump**, which intercepts HTTPS and re-signs certificates with an internal CA
- **Suricata** (IDS mode) on the WAN and LAN interfaces, with the ET Open and abuse.ch SSL blacklist rulesets

```
Ubuntu client  --LAN-->  pfSense (Squid SSL Bump + Suricata)  --WAN-->  Internet
192.168.244.100          192.168.244.1 / DHCP on WAN
```

| Machine | Interface | Address |
| :--- | :--- | :--- |
| pfSense CE 2.7.1 (2 GB RAM, 20 GB disk) | `em0` WAN | `192.168.29.132/24` (DHCP, VMware NAT) |
| pfSense CE 2.7.1 | `em1` LAN | `192.168.244.1/24` (static, DHCP server) |
| Ubuntu 64-bit + Firefox | `ens37` | `192.168.244.100/24` (DHCP lease) |

Hypervisor: VMware Workstation on a Windows 10/11 host.

## How it works

1. An internal Root CA is generated on pfSense (RSA 2048, SHA-256, 10 years, `O=Lab-Stage`, `CN=pfSense-SSL-Inspection`, `C=MA`).
2. The CA certificate is installed on the client, in the Ubuntu system store and separately in Firefox, which keeps its own store.
3. When the client opens an HTTPS site, Squid forges a certificate for that domain, signs it with the internal CA and presents it to the client.
4. Squid opens its own legitimate TLS session to the real server. Two TLS sessions exist, and the traffic is only in cleartext inside the Squid process on the gateway.

## Configuration

**Suricata:** installed from the pfSense package manager, with instances on WAN and LAN. Rulesets are ET Open plus the abuse.ch SSL blacklist (malware, exploit, trojan and current-threat categories).

**Squid:**
- Transparent proxy on the LAN interface, with ports 3128 (HTTP) and 3129 (SSL interception)
- HTTPS/SSL Interception set to *Splice Whitelist, Bump Otherwise*. In the lab I bumped everything, since the whitelist is meant for sensitive sites in production.

**Client CA deployment:**
```bash
sudo cp pfsense-ca.crt /usr/local/share/ca-certificates/pfsense-ca.crt
sudo update-ca-certificates
```
Then Firefox: *Settings > Privacy & Security > Certificates > Authorities > Import*, with trust for websites enabled.

## Results

Test: browse to `wikipedia.org` from the Ubuntu client and inspect the certificate.

| Before the fix | After the fix |
| :---: | :---: |
| ![Not intercepted](assets/cert-not-intercepted.png) | ![Intercepted](assets/cert-intercepted.png) |
| Issued by a commercial CA | Issued by `pfSense-SSL-Inspection` |

The certificate for `*.wikipedia.org` is issued by my internal CA and the browsing is not interrupted. That confirms HTTPS is decrypted at the gateway and re-encrypted towards the destination.

Side note: the forged certificate shows a validity period that starts before the CA was created. This is expected, because Squid copies the dates from the original server certificate and only replaces the signature.

Suricata on the WAN interface logged ET INFO signatures (class *Misc activity*) on real HTTP traffic from the client. These are informational alerts, not attacks, and they show the engine and rules are working.

![Suricata alerts](assets/suricata-wan-alerts.png)

## Problems I ran into

| Problem | Cause | Fix |
| :--- | :--- | :--- |
| VM disk locked | Leftover VMware process after a bad shutdown | Killed `vmware-vmx.exe`, deleted `.lck` files |
| `ZFS: can't read MOS of pool`, no boot | ZFS metadata corrupted after a hard shutdown | Rebuilt the VM with GPT + UFS instead of ZFS |
| `vm_fault: pager read error` loop | Only 256 MB RAM allocated | Raised to 2 GB |
| Client could not reach pfSense | LAN set to `192.168.1.0/24`, but VMnet1 used `192.168.244.0/24` | Checked the Virtual Network Editor, set LAN to `192.168.244.1/24` |
| "Unable to retrieve package information" | VM clock was a day behind, so the repo's TLS check failed | Resynced with `ntpdate` |
| DNS failures | Local Unbound resolver not working | Switched to remote DNS servers (*ignore local DNS*) |
| SSL Bump not triggering | "Enable transparent mode" was unchecked after a failed save, and it also controls port 443 when SSL interception is on | Re-enabled it and restarted Squid |

The last one took the longest. The checkbox label only mentions port 80, and I found the link to HTTPS in the pfSense inline help.

## Limitations

- Suricata runs in detection mode only (IDS), with no blocking.
- Suricata on the LAN sees the client-to-Squid TLS session (SNI, certificates) and plain HTTP, but **not the decrypted HTTPS content**, which only exists inside Squid. Inspecting it needs an ICAP integration, which I did not build.
- I did not measure the latency or throughput cost of the interception.
- Decrypting traffic breaks end-to-end confidentiality. In a real deployment it needs a communicated policy, a whitelist for banking and health sites, and a legal basis under local data-protection rules.

## Next steps

- Inline IPS mode (blocking), which needs Netmap support
- Squid to ICAP integration so Suricata can inspect decrypted content
- Log centralisation (syslog / ELK)
- Performance tests of the interception
- SquidGuard content filtering

## Skills practised

pfSense administration (interfaces, DHCP, DNS, packages), PKI and certificate deployment, transparent proxy and TLS interception, Suricata rule management, VMware virtual networking, log-based troubleshooting.

## References

[pfSense docs](https://docs.netgate.com/pfsense/) · [Suricata guide](https://suricata.readthedocs.io/) · [Squid config manual](http://www.squid-cache.org/Doc/) · [ET Open rules](https://rules.emergingthreats.net/) · [Squid
