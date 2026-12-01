# SOC L1 Triage Note — Lab 3

- **Case ID and title:** `LAB-03` — Unusual DNS Queries and NXDOMAIN Replies
- **Capture filename and collection point:** `Lab-03-DNS-Patterns.pcap`. This synthetic capture shows traffic between a lab client and a DNS server. The physical capture point is unspecified.
- **Time window and timezone:** Routine queries occurred during the first 2 seconds. The unusual queries began about 5 seconds into the capture. The timeline uses seconds relative to the capture start at `07:00:00 UTC`.
- **Trigger or observation:** The client queried `status.training.invalid` four times. Later, it queried 12 different names under `telemetry.invalid` in quick succession. All 12 received `NXDOMAIN`, meaning the DNS server reported that the names did not exist.
- **Source, destination, ports and protocol:** Client `192.0.2.10` sent DNS queries over UDP to server `192.0.2.30` on port `53`.
- **Scope and observed impact:** I observed one client and one DNS server. The server replied to all 12 unusual queries, and those names did not resolve. The impact on the client application is unknown.
- **Severity and confidence:** **Low severity.** I have high confidence in the query count and response codes because Wireshark and Zeek showed the same results. The capture leaves the originating application and its purpose unknown.
- **Disposition:** **Monitor.** Check which application generated the requests. Escalate if endpoint evidence links the activity to a suspicious process.
- **Next evidence to request and team to contact:** Ask the endpoint team for process and DNS activity from `192.0.2.10`. Ask the DNS or network team whether the same query pattern occurs on other hosts.

| Timestamp | Tool | Frame, UID or alert ID | Observation |
|---|---|---|---|
| `0–2 s` | Wireshark | [Routine DNS queries](01-dns%20baseline.png) | The client queried `status.training.invalid` four times. |
| `5–7 s` | Wireshark | [Unusual DNS queries](02-dns%20query%20brust.png) | The client queried 12 distinct names under `telemetry.invalid`. |
| `5–7 s` | Wireshark | [NXDOMAIN replies](03-dns%20nxdomain%20replies.png) | The DNS server returned `NXDOMAIN` for all 12 queries. |
| `5–7 s` | Zeek | 'CuGlgn41gWYklNTl2a' | [Zeek DNS results](04-zeek%20dns%20result.png) confirmed the query names and response codes. The UID identifies the entry for `client-check-00.telemetry.invalid`. |

## Analyst summary

I compared the routine DNS queries with a later burst from the same client. Wireshark and Zeek showed that all 12 names in the burst received `NXDOMAIN` replies. I chose to monitor the activity and check which application generated the queries before deciding whether to escalate.