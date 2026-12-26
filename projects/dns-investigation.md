# Cybersecurity Incident Report — DNS Resolution Failure

## Part 1 — tcpdump summary

After reproducing the customer-reported error, the analyst started tcpdump and retried the website. The capture shows three DNS A-record queries over UDP from 192.51.100.15:52444 to resolver 203.0.113.2 on UDP port 53. Each query received an ICMP “udp port 53 unreachable” reply. No DNS answer appeared.

```text
13:24:32.192571 IP 192.51.100.15.52444 > 203.0.113.2.domain: 35084+ A?
yummyrecipesforme.com. (24)
13:24:36.098564 IP 203.0.113.2 > 192.51.100.15: ICMP 203.0.113.2
udp port 53 unreachable length 254
```

The query ID is 35084. The plus sign indicates that recursion was requested, and A? identifies an IPv4 address query. DNS was the affected service, UDP carried the queries, and ICMP reported the delivery failure. Without a DNS answer, the browser could not resolve the name to proceed with HTTPS. The capture does not establish the web server’s status.

## Part 2 — Analysis and proposed solution

- **First customer report** — Time not provided. Customers reported that www.yummyrecipesforme.com failed to load and displayed “destination port unreachable” after they waited for the page.
- **First observed in the capture** — 13:24:32.192571, followed by the first ICMP error at 13:24:36.098564.
- **Last observed error and current status** — The final ICMP error was recorded at 13:28:50.022967. The issue was escalated to the supervisor, and security engineers were investigating. Recovery was not confirmed.

**Suspected cause.** The resolver’s DNS service may have stopped, leaving UDP port 53 without a listener. Confirm by checking the listener and looking for a shutdown or startup failure in the resolver logs before the first captured error. If the resolver is listening, review firewall logs and recent rule changes for a rejection of UDP port 53.

**Proposed solution.** If the service is stopped, restore it and confirm it is listening on UDP port 53. From an affected client, repeat the DNS A-record query against the same resolver. Verify that it returns an IPv4 address without an ICMP error and that the website loads over HTTPS.
