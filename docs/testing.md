# How to reproduce the validation

## Test 1: is the traffic intercepted?

From the Ubuntu client, with the CA installed:

1. Open `https://www.wikipedia.org` in Firefox.
2. Click the padlock, then *Connection secure > More information > View Certificate*.
3. Check the **Issuer**:
   - `pfSense-SSL-Inspection` (Org `Lab-Stage`, Country `MA`) = traffic is intercepted
   - a commercial CA = not intercepted, check the transparent mode checkbox

Command line check (the client must trust the CA):

```bash
openssl s_client -connect www.wikipedia.org:443 -servername www.wikipedia.org </dev/null 2>/dev/null | openssl x509 -noout -issuer -subject -dates
```

Expected: the issuer contains `pfSense-SSL-Inspection`.

## Test 2: does Suricata see traffic?

1. Browse a few plain HTTP sites from the client.
2. In pfSense: *Services > Suricata > Alerts*, select the WAN instance.
3. ET INFO entries (class *Misc activity*) should appear.

## Test 3: is browsing still smooth?

Open several HTTPS sites. There must be no certificate warning once the CA is trusted. Banking and health sites should be in the whitelist in any real deployment.

## What is not tested

- Inspection of decrypted HTTPS content (needs ICAP)
- Blocking in inline IPS mode
- Latency and throughput impact
