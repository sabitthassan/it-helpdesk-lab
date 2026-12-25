Ticket #101 – Intermittent Internet / DNS Lookup Check

Issue: User reports websites are not loading despite showing a Wi-Fi connection.

Checks Performed: Ran ipconfig /all to verify a valid IPv4 address (192.168.68.100, confirming no APIPA 169.254.x.x error). Tested raw connectivity with ping 8.8.8.8 (0% packet loss). Verified DNS resolution using nslookup google.com.

Root Cause: Simulated DNS resolution test / healthy baseline.

Fix Applied: Flushed DNS cache using ipconfig /flushdns.

Verification: Confirmed domain name resolves correctly and browser loads pages. Status: Resolved.
