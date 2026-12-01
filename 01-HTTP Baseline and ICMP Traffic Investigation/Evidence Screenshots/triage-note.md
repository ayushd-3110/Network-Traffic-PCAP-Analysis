# SOC L1 Triage Note — Lab 1

- **Case ID and title:** `LAB-01` — HTTP Baseline and Increased ICMP Traffic
- **Capture filename and collection point:** `Lab-01-HTTP-ICMP-Training.pcap`. This synthetic capture contains traffic to and from the lab web server.
- **Time window and timezone:** Baseline `0–5 s`. Increased activity `10–15 s`. Times below are relative to the capture start at `07:00:00 UTC`.
- **Trigger or observation:** The server received 4 ping requests in the first window and 20 in the second. The rate went from 0.8 to 4 requests per second. The two windows had different source hosts, so I compared the traffic received by the server.
- **Source, destination, ports and protocol:** The baseline ICMP traffic came from `192.0.2.10`. The later ICMP traffic came from `192.0.2.30`. Both sent requests to `192.0.2.20`. ICMP uses no ports. For HTTP, client `192.0.2.10:41002` connected to server `192.0.2.20:80` over TCP.
- **Scope and observed impact:** The review covered one server and two client IPs. In the busier window, I observed 20 ICMP Echo Requests and 20 Echo Replies. The sampled HTTP request returned `200 OK` in 50 ms.
- **Severity and confidence:** Low severity. I have high confidence in the packet counts and the successful HTTP response because I checked them in Wireshark and matched the HTTP transaction to its Zeek connection record. The service impact assessment covers the sampled request.
- **Disposition:** Close the lab case. The sampled HTTP request succeeded during the increase in ping traffic.
- **Next evidence to request and team to contact:** If the pattern repeats or users report slowness, ask the network operations team for a longer capture and the web server team for access logs and response-time metrics.

| Timestamp | Tool | Frame, UID or alert ID | Observation |
|---|---|---|---|
| `0–5 s` | Wireshark | [Baseline ICMP screenshot](02-icmp-baseline.png) | Counted 4 ICMP Echo Requests. |
| `10–15 s` | Wireshark | [Increased ICMP screenshot](03-icmp-increased-activity.png) | Counted 20 ICMP Echo Requests from `192.0.2.30` to `192.0.2.20`. |
| `12.075 s` | Wireshark | Frame `36` | The client sent `GET /health`. |
| `12.125 s` | Wireshark | Frame `37` | The server returned `200 OK`, 50 ms after the request. |
| `10–15 s` | Zeek | `CDWrhDO9S39PhcDr` | The same UID appeared in `http.log` and `conn.log`, linking the HTTP transaction to its TCP connection. |

## Analyst summary

I compared two five-second windows in Wireshark and found that ping requests to the web server increased from 4 to 20. During the busier window, the server answered the `/health` request with `200 OK` in 50 ms. I used the Zeek UID to link the HTTP record to its TCP connection. I closed the lab case because the sampled request succeeded during the increase in ping traffic.

## Evidence screenshots

- [Baseline HTTP request and response](01-http-baseline.png)
- [Baseline ICMP count](02-icmp-baseline.png)
- [Increased ICMP count](03-icmp-increased-activity.png)
- [HTTP response during increased ICMP traffic](04-http-during-icmp.png)
- [Matching UID in both Zeek logs](05-zeek-http-corelation.png)