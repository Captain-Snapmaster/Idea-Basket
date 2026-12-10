# Cyber Security Engineering — Final Live Demonstration

**Application 3 | Sadikul Islam Khan**  
**Target duration:** 3 minutes 30 seconds  
**Presentation order:** PowerPoint → Ubuntu VM demonstration

> [!important] Before recording
> Your VM, Docker containers, Firefox and Wireshark are already working. Do not repeat the setup during the recording. Keep all three applications open and use `Alt + Tab` to switch between them. Keep this note on your other screen.

## Timing guide

| Demo | Action | Time |
|---|---|---|
| 1 | Running containers | 00:00–00:20 |
| 2 | Firefox HTTPS and certificate | 00:20–00:50 |
| 3 | TLS 1.3 success | 00:50–01:20 |
| 4 | TLS 1.1 rejection | 01:20–01:45 |
| 5 | HTTP and direct Flask rejection | 01:45–02:10 |
| 6 | Wireshark capture | 02:10–02:50 |
| 7 | Container hardening and conclusion | 02:50–03:30 |

## Before pressing Record — off camera

- [ ] Both containers are running.
- [ ] Firefox is open at `https://127.0.0.1/` or `https://localhost/` (use whichever verified HTTPS address worked during rehearsal).
- [ ] Wireshark is open with the **Loopback: lo** interface available.
- [ ] Terminal is in `~/Engineering/final-app`.
- [ ] No passwords, private keys or encryption keys are visible.
- [ ] This note is ready on the second screen.

If you have restarted the VM again, use the recovery commands at the bottom of this note before recording.

---

## Step 1 — Running containers

**00:00–00:20 | Terminal**

```bash
docker-compose -p engineering-final ps
```

**Show:** Both Flask and Nginx are `Up`; Nginx has the host mapping `127.0.0.1:443->443/tcp`, whereas Flask has no published host port.

> [!quote] Say
> I will now demonstrate the hardened deployment. Both containers are running, and only Nginx is published on the local host.

**Transition:** Switch to Firefox at 00:20.

---

## Step 2 — Firefox HTTPS and certificate

**00:20–00:50 | Firefox**

1. Show the already loaded application at the working HTTPS address.
2. Click the padlock beside the address bar.
3. Click **Connection secure**. If readily available, open **More Information → View Certificate**.
4. Show the certificate issuer, **Engineering Lab CA**. Do not spend time hunting for menus if the secure connection is already visible.

> [!quote] Say
> The application is accessible through HTTPS. Firefox trusts our local certificate authority, which authenticates the server in this lab environment.

**Transition:** Return to Terminal at 00:50.

---

## Step 3 — Successful TLS 1.3 connection

**00:50–01:20 | Terminal**

```bash
openssl s_client -connect 127.0.0.1:443 \
-servername localhost -tls1_3 \
-CAfile ~/Engineering/lab-ca/ca.crt \
-verify_hostname localhost \
-verify_return_error -brief </dev/null
```

**Expected output (excerpt):**

```text
CONNECTION ESTABLISHED
Protocol version: TLSv1.3
Ciphersuite: TLS_AES_256_GCM_SHA384
Verification: OK
Verified peername: localhost
```

The other configured AES-GCM suite is also a valid result if negotiated.

> [!quote] Say
> OpenSSL confirms a successful TLS 1.3 connection using an allowed AES-GCM cipher suite, with successful certificate verification.

**Transition:** Stay in Terminal for Step 4 at 01:20.

---

## Step 4 — Reject outdated TLS

**01:20–01:45 | Terminal**

```bash
openssl s_client -connect 127.0.0.1:443 \
-servername localhost -tls1_1 \
-cipher 'DEFAULT:@SECLEVEL=0' \
-brief </dev/null
```

**Expected output (excerpt):**

```text
tlsv1 alert protocol version
SSL alert number 70
```

> [!note] Expected failure
> The protocol-version alert is intentional: the server is rejecting the outdated protocol. The security-level option applies only to this test client, not the server configuration.

> [!quote] Say
> When I attempt to connect using TLS 1.1, the server rejects the connection. This confirms that the outdated protocol is disabled.

**Transition:** Stay in Terminal for Step 5 at 01:45.

---

## Step 5 — Reject plaintext HTTP and direct Flask access

**01:45–02:10 | Terminal**

Run both commands:

```bash
curl -4 --noproxy '*' --max-time 5 -I http://localhost:443/
```

Expected: `HTTP/1.1 400 Bad Request`.

```bash
curl --noproxy '*' --max-time 5 -I http://127.0.0.1:5000/
```

Expected: `Connection refused`.

> [!quote] Say
> Plain HTTP on port 443 is rejected, and direct access to Flask on port 5000 is refused. This demonstrates that the tested host ports cannot be used to bypass the intended HTTPS entry point.

**Transition:** Switch to Wireshark at 02:10.

---

## Step 6 — Wireshark network verification

**02:10–02:50 | Wireshark and Terminal**

1. Double-click **Loopback: lo** to start capturing.
2. Type `tls` into the display filter and press Enter.
3. Switch to Terminal and run:

```bash
env -u SSLKEYLOGFILE curl -4 --noproxy '*' \
--cacert ~/Engineering/lab-ca/ca.crt \
--max-time 10 -sS -o /dev/null \
-w 'HTTPS Status: %{http_code}\n' \
https://localhost/
```

4. Switch back to Wireshark and stop the capture with the red square.
5. Point to the **TLSv1.3** protocol and **Application Data** rows.

> [!quote] Say
> Wireshark captures TLS 1.3 traffic and encrypted application data. This demonstrates transport encryption between the client and Nginx.

> [!tip] If no packets appear
> Ensure capture is running on `lo`, then repeat the curl command. If time is tight, use the Wireshark evidence already shown in your PowerPoint rather than troubleshooting on camera.

**Transition:** Return to Terminal at 02:50.

---

## Step 7 — Container hardening and conclusion

**02:50–03:30 | Terminal**

```bash
docker-compose -p engineering-final exec -T flask id
```

```bash
docker-compose -p engineering-final exec -T flask gunicorn --version
```

Expected output:

```text
uid=1001(appuser) gid=1001(appgroup)
gunicorn (version 27.0.1)
```

If time permits, show the live security headers:

```bash
curl -4 --noproxy '*' --max-time 5 \
--cacert ~/Engineering/lab-ca/ca.crt -sS -I https://localhost/
```

Point to `Strict-Transport-Security` and `X-Frame-Options: DENY`.

> [!quote] Say
> Finally, the application runs through Gunicorn under a non-root user, reducing its privileges. Our security assessment also showed fewer reported Flask image vulnerabilities, although further remediation is required. This concludes my practical demonstration. Thank you.

**Stop recording at approximately 03:30.**

---

## Backup evidence — optional, not required during the recording

The previous Trivy report may have disappeared when the VM restarted. Check it off camera if needed:

```bash
if [ -f /tmp/final-flask-scan.txt ]; then
  grep 'Total:' /tmp/final-flask-scan.txt
else
  echo 'Temporary scan report unavailable; use PowerPoint evidence.'
fi
```

Do not run a new Trivy scan during the recording. Your slides already contain the original and final results.

## Recovery commands — only if the VM restarts again

Run these off camera:

```bash
cd ~/Engineering/final-app
sudo systemctl start docker
docker-compose -p engineering-final up -d
docker-compose -p engineering-final ps
```

```bash
curl -4 --noproxy '*' --cacert ~/Engineering/lab-ca/ca.crt \
--max-time 10 -sS -o /dev/null \
-w 'HTTPS Status: %{http_code}\n' https://localhost/
```

Expected: `HTTPS Status: 200`.

Open Firefox and Wireshark if not already open:

```bash
firefox https://127.0.0.1/ &
wireshark &
```

If Firefox hangs but curl returns 200, check Firefox's Network Settings and the working IPv4 address. Temporarily use **No proxy** if needed, noting the original setting for restoration afterwards. Do not bypass certificate warnings or rebuild the application.

## Final rehearsal checklist

- [ ] Running containers shown
- [ ] Firefox secure connection shown
- [ ] TLS 1.3 accepted
- [ ] TLS 1.1 rejected
- [ ] Plain HTTP rejected
- [ ] Direct Flask access refused
- [ ] Wireshark TLS Application Data shown
- [ ] Non-root user and Gunicorn shown
- [ ] Conclusion delivered
- [ ] Recording saved and checked

> [!success] Target
> PowerPoint: 3:30 + practical demonstration: 3:30 = approximately 7:00 total. Timings are rehearsal targets; do not rush or claim tests passed unless their output supports that conclusion.
