# Configuration steps

Everything below was done on pfSense CE 2.7.1 through the web interface unless stated otherwise.

## 1. Virtual machines (VMware Workstation)

| VM | Resources | Network |
| :--- | :--- | :--- |
| pfSense | 2 GB RAM, 20 GB disk | NIC 1: NAT (WAN), NIC 2: Host-only VMnet1 (LAN) |
| Ubuntu client | default | Host-only VMnet1 |

Check the real subnet of VMnet1 in *Virtual Network Editor* before choosing the LAN address. In my lab it was `192.168.244.0/24`.

## 2. pfSense installation

- Official AMD64 ISO, GPT + UFS partitioning:

| Partition | Role |
| :--- | :--- |
| `da0p1` (512 KB) | freebsd-boot |
| `da0p2` (19 GB) | UFS root `/` |
| `da0p3` (1 GB) | swap |

- Console interface assignment: `em0` = WAN (DHCP), `em1` = LAN (static `192.168.244.1/24`).
- DHCP server enabled on LAN. The Ubuntu client received `192.168.244.100`.

![WAN up](../assets/06-pfsense-wan-up.png)
![DHCP lease](../assets/07-ubuntu-dhcp-lease.png)
![Web GUI](../assets/08-pfsense-webgui.png)

## 3. Suricata

1. *System > Package Manager*: install `suricata`.
2. *Services > Suricata*: create an instance on WAN, then a second one on LAN.
3. *Global Settings*: enable **ET Open** and the **abuse.ch SSL blacklist** rules.
4. Select rule categories (malware, exploit, trojan, current threats).
5. Start the instances. Mode: detection (IDS), no blocking.

## 4. Internal Certificate Authority

*System > Cert Manager > CAs > Add*:

| Field | Value |
| :--- | :--- |
| Descriptive name | `pfSense-SSL-Bump-CA` |
| Method | Create an internal Certificate Authority |
| Key length | RSA 2048 |
| Digest | SHA-256 |
| Lifetime | 3650 days |
| Common Name | `pfSense-SSL-Inspection` |
| Organization | `Lab-Stage` |
| Country | `MA` |

![Internal CA](../assets/10-internal-ca.png)

## 5. Squid and SSL Bump

*Services > Squid Proxy Server*:

1. Install the `squid` package.
2. **Local Cache / General**: enable the proxy on the **LAN** interface. Ports: 3128 (HTTP) and 3129 (SSL interception).
3. **Transparent Proxy Settings**: tick **Enable transparent mode** and select **LAN** as the interface. This box also controls port 443 when SSL interception is enabled.
4. **HTTPS/SSL Interception**: enable it, choose the CA created above, mode **Splice Whitelist, Bump Otherwise**. In the lab I bumped all traffic. In production, add banking and health sites to the whitelist.
5. Save and restart Squid.

![Transparent proxy settings](../assets/12-transparent-proxy-settings.png)

## 6. CA deployment on the Ubuntu client

Export the CA from *System > Cert Manager > CAs* (certificate only, never the private key), then:

```bash
sudo cp pfsense-ca.crt /usr/local/share/ca-certificates/pfsense-ca.crt
sudo update-ca-certificates
```

Firefox uses its own store: *Settings > Privacy & Security > Certificates > View Certificates > Authorities > Import*, then tick "Trust this CA to identify websites".
