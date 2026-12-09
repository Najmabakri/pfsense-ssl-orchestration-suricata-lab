# Troubleshooting log

Each problem follows the same pattern: symptom, cause, fix.

## 1. VMware disk locked
- **Symptom:** the pfSense VM would not start (locked `.vmdk`).
- **Cause:** a leftover VMware process after an abnormal shutdown.
- **Fix:** closed `vmware-vmx.exe` and deleted the `.lck` files.

## 2. ZFS pool corruption
- **Symptom:** boot stopped with these messages.

```
zio_read error: 5
ZFS: i/o error - all block copies unavailable
ZFS: can't read MOS of pool pfSense
Can't find /boot/kernel/kernel
```

![ZFS error](../assets/04-zfs-corruption.png)

- **Cause:** every copy of the pool metadata (MOS) was unreadable, after a hard shutdown.
- **Fix:** repair was not realistic, so I deleted the VM and reinstalled pfSense with GPT + UFS.

![Partitioning](../assets/05-partitioning-gpt-ufs.png)

## 3. `vm_fault: pager read error, pid 1 (init)` loop
- **Cause:** the VM only had 256 MB of RAM.
- **Fix:** increased to 2048 MB. Boot worked right away.

## 4. No connectivity between client and pfSense
- **Cause:** LAN configured as `192.168.1.0/24`, while VMware's VMnet1 used `192.168.244.0/24`.
- **Fix:** read the real subnet in *Virtual Network Editor* and set the LAN to `192.168.244.1/24`.

## 5. "Unable to retrieve package information"
- **Cause 1:** the VM clock was one day behind, which broke TLS validation of the package repository.
- **Fix 1:** resynchronised with `ntpdate`.
- **Cause 2:** the local DNS resolver (Unbound) was failing.
- **Fix 2:** *System > General Setup*, option "Use remote DNS Servers, ignore local DNS".

## 6. SSL Bump not intercepting
- **Symptom:** after installing the CA on the client, `example.com` and `wikipedia.org` still showed their normal commercial certificates.

![Not intercepted](../assets/11-cert-not-intercepted.png)

- **Cause:** "Enable transparent mode" was unchecked after a failed save. The label only mentions port 80, but the pfSense help text says transparent mode also filters port 443 when HTTPS/SSL Interception is enabled.

![Transparent settings](../assets/12-transparent-proxy-settings.png)

- **Fix:** ticked the box again and restarted Squid. The certificate then showed `pfSense-SSL-Inspection` as issuer.

![Intercepted](../assets/13-cert-intercepted.png)

## Lessons learned

- Read the logs before reinstalling anything, but know when a rebuild is cheaper than a repair.
- A wrong clock or DNS can look like a package or certificate problem.
- When a configuration looks complete and still does nothing, check every checkbox on the page, not only the section you are working on.
