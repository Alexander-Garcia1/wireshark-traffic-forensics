# Wireshark Network Traffic Forensics

A passive investigation of one user's network activity from a single packet capture. Using only Wireshark, I identified the devices on the network, recovered credentials sent over cleartext protocols, rebuilt an email and a remote terminal session, decrypted TLS traffic with a provided key log, and found configuration weaknesses.

Completed for COMP 447 at Loyola University Chicago, Fall 2026.

## Scenario

A monitored workstation (`172.16.27.17`) on a small network communicates with a home router (`172.16.27.129`), a mail server (`172.16.27.225`), and a web/FTP server (`172.16.27.226`). The task was to answer investigative questions about what the user did, using evidence from specific packets.

## Tools and techniques

- Display filters (`ip.src`, `icmp.type`, `dns`, `http.authorization`, `smtp`, `ftp`, `tcp.stream`, `frame.number`)
- Follow TCP Stream to rebuild TELNET, SMTP and HTTP sessions
- TLS decryption with an SSL key log file, to read HTTP/2 headers
- Decoding HTTP Basic Auth (Base64) and decompressing gzip HTTP bodies
- Export HTTP Objects and searching inside a stream for specific fields

## Findings

| Question | Answer | Evidence |
|---|---|---|
| Monitored device MAC | `7c:f1:7e:3b:39:19` | `ip.src == 172.16.27.17`, packet 3 |
| Gateway MAC | `ba:db:ee:ff:f9:48` | ICMP reply from the gateway, packet 32 |
| First host pinged | `172.16.27.129` (gateway) | `icmp.type == 8 && ip.src == 172.16.27.17`, packet 19 |
| DNS servers | `172.16.27.1` (standard DNS), plus DNS-over-HTTPS to `162.159.61.4` | Packet 67, then DoH traffic |
| duckduckgo.com A record | `40.89.244.232` (through a CNAME from `www`) | Packet 72 |
| Router login (HTTP) | `sstevenson` / `p*********2` | Basic Auth header, packet 4572 |
| Mail server login (TELNET) | `root` / `m****1` | `tcp.stream == 30`, packets 4959–4988 |
| Mail server uptime | 1 h 32 min, 3 users | `uptime` output, around packet 5021 |
| Mail server kernel | `Linux 6.1.0-40-amd64` | Login banner, packet 4954 |
| Email sent (SMTP) | `steve.m.stevenson@aol.com` → `help@security-firm.co.uk`, asking for a quote on an identity protection package | Packets 4869–4907 |
| First search (TLS-decrypted HTTP/2) | "what is quantum cryptography" | HEADERS frame, packet 2913 |
| File downloaded (FTP) | `2024-sstevenson-1040.pdf` (219,857 bytes) | `RETR`, packets 5742–5959 |
| HTTP session to web server | A "Password Vault" page listing credentials for the router, mail server, web server and two email accounts | `/vault.html`, packets 5618–5619 |
| Change made with `pico` over TELNET | Added a Gmail SMTP relay credential to `/etc/postfix/sasl_passwd` | Packets 5512, 5527 |
| Router vendor and model | Linksys E2530 v3 running FreshTomato | `t_model_name` in `/status-data.jsx`, packet 4643 |

Passwords are masked here. They are fictional lab values and appear in full in the report.

## Security findings

1. **Cleartext protocols exposed everything.** HTTP Basic Auth, TELNET, SMTP and FTP gave away credentials, email content, terminal commands and file names to anyone watching the network. Fix: HTTPS, SSH, SMTP with STARTTLS or submission over TLS, and SFTP/FTPS.
2. **A password vault was served over plain HTTP.** One page exposed every stored credential at once.
3. **Password reuse.** The AOL and ProtonMail accounts share a password, and the same password was later written into the Postfix relay config.
4. **Wireless security may be disabled.** The router config shows `wl0_security_mode` set to `disabled` for SSID `FreshTomato24`. This needs confirmation on the device itself.
5. **TLS is only as safe as its keys.** With the session key log, "encrypted" HTTP/2 search traffic was fully readable.

## Screenshots

**DNS queries to the local resolver**
![DNS](01-dns-queries.png)

**HTTP Basic Auth credentials to the router**
![HTTP Basic Auth](02-http-basic-auth-router.png)

**TELNET login rebuilt with Follow TCP Stream**
![TELNET login](03-telnet-cleartext-login.png)

**SMTP session showing sender, recipient and message**
![SMTP](04-smtp-email-reconstructed.png)

**Decrypted HTTP/2 search request**
![HTTP/2 search](05-tls-decrypted-http2-search.png)

**FTP RETR download**
![FTP](06-ftp-retr-download.png)

**Password vault returned over HTTP**
![Vault](07-password-vault-over-http.png)

**`sasl_passwd` edited through TELNET**
![pico](08-telnet-pico-sasl-passwd.png)

**Router model in status data**
![Router model](09-router-model-status-data.png)

## Files

- `report.pdf`: full write-up with step-by-step evidence for every question
- `01`–`09` PNG files: selected screenshots

The packet capture and TLS key log are course-provided and are not included.

## Disclaimer

Academic coursework using a provided capture of a simulated user. All names, accounts and passwords are fictional lab data.
