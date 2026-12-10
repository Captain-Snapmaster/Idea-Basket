# Cyber Security Engineering — Live Demo

**Application 3 | Sadikul Islam Khan**  
**Target duration:** 3 minutes 30 seconds  
**Environment:** Ubuntu VM — already configured

> [!note] Recording plan
> Demonstrate the existing security controls only. No installations, rebuilding, or repetition of AZM's encryption and logging demonstration. Rehearse once before recording.

## Step 1 — Verify the running containers
**00:00–00:20 | 20 seconds**

Open the Ubuntu terminal and run:

```bash
cd ~/Engineering/final-app
docker-compose -p engineering-final ps
```

**Expected:** Both Flask and Nginx show `Up`. Only Nginx is published to the host, on `127.0.0.1:443`.

> [!quote] Narration
> I will now demonstrate the hardened application. Both Flask and Nginx are running, with only Nginx published on the local host.

**Next:** Switch to Firefox at **00:20**.

---

## Step 2 — Demonstrate HTTPS in Firefox
**00:20–00:50 | 30 seconds**

1. Open Firefox inside Ubuntu.
2. Visit `https://localhost/`.
3. Click the padlock beside the address bar.
4. Open the connection security information and show that the certificate is trusted.

> [!quote] Narration
> The application is accessible over HTTPS, and Firefox trusts the certificate issued by our local certificate authority.

**Next:** Return to the terminal at **00:50**.

---

## Step 3 — Successful TLS 1.3 connection
**00:50–01:20 | 30 seconds**

```bash
openssl s_client -connect 127.0.0.1:443 \
-servername localhost -tls1_3 \
-CAfile ~/Engineering/lab-ca/ca.crt \
-verify_hostname localhost \
-verify_return_error -brief </dev/null
```

**Expected output from our previous tests:**

```text
CONNECTION ESTABLISHED
Protocol version: TLSv1.3
Ciphersuite: TLS_AES_256_GCM_SHA384
Verification: OK
Verified peername: localhost
```

Point at the protocol version, cipher suite and verification result.

> [!quote] Narration
> OpenSSL confirms a successful TLS 1.3 connection using an allowed AES-GCM cipher suite, with successful certificate verification.

**Next:** Stay in the terminal at **01:20**.

---

## Step 4 — Reject outdated TLS
**01:20–01:45 | 25 seconds**

```bash
openssl s_client -connect 127.0.0.1:443 \
-servername localhost -tls1_1 \
-cipher 'DEFAULT:@SECLEVEL=0' \
-brief </dev/null
```

**Expected output:**

```text
tlsv1 alert protocol version
SSL alert number 70
```

> [!important] This error is intentional.
> A server protocol-version alert demonstrates rejection of the outdated TLS version. A client-side error alone would not establish this.

> [!quote] Narration
> When I attempt to connect using TLS 1.1, the server rejects the connection, confirming that the outdated protocol is disabled.

**Next:** Stay in the terminal at **01:45**.

---

## Step 5 — HTTPS enforcement and direct Flask access
**01:45–02:10 | 25 seconds**

Run:

```bash
curl -4 --noproxy '*' -I http://localhost:443/
```

**Expected:**

```text
HTTP/1.1 400 Bad Request
```

Then run:

```bash
curl --noproxy '*' --max-time 5 \
-I http://127.0.0.1:5000/
```

**Expected:**

```text
Connection refused
```

> [!quote] Narration
> Unencrypted HTTP requests on port 443 are rejected, and direct access to the Flask service is refused. This prevents direct access through the tested host port.

**Next:** Open Wireshark at **02:10**.

---

## Step 6 — Wireshark demonstration
**02:10–02:50 | 40 seconds**

Open Wireshark:

```bash
wireshark &
```

1. Double-click the **Loopback: lo** interface.
2. Type `tls` into the display filter and press Enter.
3. Return to the terminal.
4. Generate HTTPS traffic using the following command:

```bash
env -u SSLKEYLOGFILE curl -4 \
--cacert ~/Engineering/lab-ca/ca.crt \
-s -o /dev/null \
-w "HTTPS Status: %{http_code}\n" \
https://localhost/
```

5. Return to Wireshark.
6. Stop the capture using the red square button.
7. Point to TLS 1.3 and Application Data records.

**Illustrative output:**

| Protocol | Info |
| --- | --- |
| TLSv1.3 | Client Hello |
| TLSv1.3 | Server Hello |
| TLSv1.3 | Change Cipher Spec |
| TLSv1.3 | Application Data |
| TLSv1.3 | Application Data |

> [!quote] Narration
> Wireshark shows TLS 1.3 traffic and encrypted application data, demonstrating transport encryption between the client and Nginx.

**Next:** Return to the terminal at **02:50**.

---

## Step 7 — Container hardening and conclusion
**02:50–03:30 | 40 seconds**

```bash
docker-compose -p engineering-final exec -T flask id
```

```bash
docker-compose -p engineering-final exec -T flask gunicorn --version
```

```bash
grep 'Total:' /tmp/final-flask-scan.txt
```

**Expected output from our previous tests:**

```text
uid=1001(appuser) gid=1001(appgroup)
gunicorn (version 27.0.1)
```

The previous Trivy scan reported 392 and 6 findings in its two report sections.

> [!tip] Optional Trivy command
> If the temporary scan file no longer exists, skip the third command. The PowerPoint already contains the scan evidence.

> [!quote] Narration
> Finally, the application runs through Gunicorn under a non-root user, reducing its privileges. The vulnerability assessment demonstrates measurable improvements, although some vulnerabilities still require remediation. This concludes my security assessment and practical demonstration. Thank you.

**Stop recording at approximately 03:30.**

---

## Quick timing reference

| Step | Demonstration | Time |
| --- | --- | --- |
| 1 | Running containers | 00:00–00:20 |
| 2 | Firefox HTTPS and certificate | 00:20–00:50 |
| 3 | TLS 1.3 accepted | 00:50–01:20 |
| 4 | TLS 1.1 rejected | 01:20–01:45 |
| 5 | HTTP and direct Flask access rejected | 01:45–02:10 |
| 6 | Wireshark | 02:10–02:50 |
| 7 | Non-root execution and conclusion | 02:50–03:30 |

## Rehearsal checklist

- [ ] Both containers running
- [ ] Firefox HTTPS working
- [ ] TLS 1.3 accepted
- [ ] TLS 1.1 rejected
- [ ] Plain HTTP on port 443 rejected
- [ ] Direct Flask access refused
- [ ] Wireshark capturing TLS traffic
- [ ] Gunicorn and non-root user verified
- [ ] Trivy report available (optional)

> [!warning] Before recording
> Rehearse all seven steps. Only narrate results that you actually observe. No additional assessment screenshots are necessary; screenshots during rehearsal are for troubleshooting.
