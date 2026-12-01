# SOC L1 Triage Note — Lab 5

- **Case ID and title:** `LAB-05` — Suspected HTTP Beaconing
- **Capture filename and collection point:** `Lab-05-Periodic-Connections.pcap`. This synthetic capture shows HTTP traffic between a lab client and server. The physical collection point is unspecified.
- **Time window and timezone:** `15.460–76.360 seconds` after the capture started. The timeline uses relative time.
- **Trigger or observation:** I found five `GET /training-poll` requests from the same client to the same server. The gaps were `15.1`, `15.3`, `15.1`, and `15.4` seconds.
- **Source, destination, ports and protocol:** Client `192.0.2.10` used different source ports to connect to server `192.0.2.20:80` over HTTP/TCP.
- **Scope and observed impact:** The activity involved one client and one server. Zeek showed five separate TCP connections, and the server returned HTTP `200 OK` for all five requests. The capture does not identify the application that sent them.
- **Severity and confidence:** **Low severity.** I have high confidence that the requests followed a regular pattern because Wireshark showed the intervals and Zeek confirmed the separate connections. The cause of the activity is still unknown.
- **Disposition:** **Monitor.** First check whether an approved application sends these requests. Escalate if endpoint evidence links them to a suspicious process.
- **Next evidence to request and team to contact:** Ask the endpoint team for process and network activity on `192.0.2.10` during the capture window. Ask the application owner whether `/training-poll` is an expected request.

| Timestamp | Tool | Frame, UID or alert ID | Observation |
|---|---|---|---|
| `15.460–76.360 s` | Wireshark | [Periodic HTTP requests](01-periodic%20http%20requests.png) | Five requests to `/training-poll`, each about 15 seconds apart. |
| `15.460–76.360 s` | Zeek | `CKpDywnkCncoB9Gg6` | [Matching Zeek records](02-zeek%20periodic%20connections.png) show five distinct UIDs and five HTTP `200` responses. The UID listed here identifies the first request's connection. |

## Analyst summary

I found five requests to `/training-poll` about 15 seconds apart. Zeek confirmed that each request used a separate TCP connection and received a successful response. I chose to monitor the activity and check which application sent the requests, because regular polling can also come from legitimate software.