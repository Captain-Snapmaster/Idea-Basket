Excellent, Sadik. PowerPoint recording done. Lettuce finish the practical demonstration.

We'll rehearse everything once before recording. Your VM is already configured, so there is no need to reinstall or modify anything unless a test fails.
Live demo — 3 minutes 30 seconds
Step 1 — Verify that the containers are running
Recording time: 00:00–00:20Open your Ubuntu terminal and execute:
cd ~/Engineering/final-app


docker-compose -p engineering-final ps


Expected result: Both Flask and Nginx show Up.

Narrate:
I will now demonstrate the hardened application. Both Flask and Nginx are running, with only Nginx published on the local host.

Step 2 — Demonstrate HTTPS in Firefox
Recording time: 00:20–00:50Open Firefox inside Ubuntu.

Visit:
https://localhost/


Click the padlock icon beside the address bar, then open the connection security information.

Narrate:
The application is accessible over HTTPS, and Firefox trusts the certificate issued by our local certificate authority.

Return to your terminal.
Step 3 — Demonstrate a successful TLS 1.3 connection
Recording time: 00:50–01:20openssl s_client -connect 127.0.0.1:443 \
-servername localhost -tls1_3 \
-CAfile ~/Engineering/lab-ca/ca.crt \
-verify_hostname localhost \
-verify_return_error -brief </dev/null


Look for these results:
CONNECTION ESTABLISHED

Protocol version: TLSv1.3

Ciphersuite: TLS_AES_256_GCM_SHA384

Verification: OK

Verified peername: localhost

Narrate:
OpenSSL confirms a successful TLS 1.3 connection using an allowed AES-GCM cipher suite, with successful certificate verification.

Step 4 — Demonstrate rejection of outdated TLS
Recording time: 01:20–01:45openssl s_client -connect 127.0.0.1:443 \
-servername localhost -tls1_1 \
-cipher 'DEFAULT:@SECLEVEL=0' \
-brief </dev/null


Expected result:
tlsv1 alert protocol version

SSL alert number 70

This error is intentional.

Narrate:
When I attempt to connect using TLS 1.1, the server rejects the connection, confirming that the outdated protocol is disabled.

Step 5 — Demonstrate HTTPS enforcement
Recording time: 01:45–02:10Execute:
curl -4 --noproxy '*' -I http://localhost:443/


Expected result:
HTTP/1.1 400 Bad Request


Then execute:
curl --noproxy '*' --max-time 5 \
-I http://127.0.0.1:5000/


Expected result:
Connection refused


Narrate:
Unencrypted HTTP requests are rejected, and direct access to the Flask service is refused. This prevents direct access through the tested host port.

Step 6 — Demonstrate Wireshark
Recording time: 02:10–02:50Open Wireshark using:
wireshark &


Inside Wireshark:
1. Double-click the Loopback: lo interface.
2. Enter tls into the display filter.
3. Press Enter.
4. Return to your terminal.
5. Execute the following command:
env -u SSLKEYLOGFILE curl -4 \
--cacert ~/Engineering/lab-ca/ca.crt \
-s -o /dev/null \
-w "HTTPS Status: %{http_code}\n" \
https://localhost/


6. Return to Wireshark.
7. Stop the capture using the red square button.
You should see something similar to our previous Wireshark evidence:
tls

Protocol	Info
TLSv1.3	Client Hello
TLSv1.3	Server Hello
TLSv1.3	Change Cipher Spec
TLSv1.3	Application Data
TLSv1.3	Application Data
TLSv1.3	Application Data

Illustrative Wireshark output
Narrate:
Wireshark shows TLS 1.3 traffic and encrypted application data, demonstrating transport encryption between the client and Nginx.

Step 7 — Demonstrate container hardening and conclude
Recording time: 02:50–03:30Return to your terminal.
docker-compose -p engineering-final exec -T flask id


docker-compose -p engineering-final exec -T flask gunicorn --version


grep 'Total:' /tmp/final-flask-scan.txt


Expected results from our previous work:
uid=1001(appuser) gid=1001(appgroup)
gunicorn (version 27.0.1)


The previous Trivy scan reported 392 and 6 findings in its two report sections. If the temporary scan file no longer exists, simply omit the third command; your PowerPoint already contains the evidence.

Narrate:
Finally, the application runs through Gunicorn under a non-root user, reducing its privileges. The vulnerability assessment demonstrates measurable improvements, although some vulnerabilities still require remediation. This concludes my security assessment and practical demonstration. Thank you.


Rehearsal checklist
Demo readiness

0/9


[ ] Both containers running
[ ] Firefox HTTPS working
[ ] TLS 1.3 accepted
[ ] TLS 1.1 rejected
[ ] Plain HTTP rejected
[ ] Direct Flask access refused
[ ] Wireshark capturing TLS traffic
[ ] Gunicorn and non-root user verified
[ ] Trivy report available (optional)

Do not start recording yet. Open your Ubuntu VM, execute Step 1 and send me the terminal screenshot. We'll verify everything before you record the final demonstration.

No more assessment screenshots are necessary; any screenshots you send now are purely for troubleshooting.
