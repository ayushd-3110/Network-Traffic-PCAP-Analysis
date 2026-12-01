# SOC L1 Triage Note — Lab 6

- **Case ID and title:** `LAB-06` — End-to-End Network Incident Triage
- **Capture filename and collection point:** `Lab-06-Incident-Correlation.pcap`. This synthetic capture shows traffic between a lab client, DNS server, and web server. The physical collection point is unspecified.
- **Time window and timezone:** First 18 seconds of the capture. The timeline uses seconds relative to the capture start at `07:00:00 UTC`.
- **Trigger or observation:** Suricata rule `1000002` flagged two `GET` requests to `/training-incident-marker`. The requests were 10 seconds apart and used different client ports.
- **Source, destination, ports and protocol:** Client `192.0.2.10` sent DNS queries to `192.0.2.30` on UDP port `53`. The client then used TCP source ports `41002` and `41003` to send HTTP requests to `192.0.2.20:80`.
- **Scope and observed impact:** Both DNS names resolved to `192.0.2.20`. The web server returned `200 OK` for both flagged requests. The capture shows the order of events and leaves the originating application unknown.
- **Severity and confidence:** **Informational, high confidence.** I matched both alerts to the Wireshark packets and Zeek HTTP records using the client and server IP addresses and ports. Both requests matched the bundled training rule.
- **Disposition:** **Close as expected training activity.** The rule fired on the intended request path.
- **Next evidence to request and team to contact:** For a similar production alert, I would ask the web application team for access logs and the endpoint team for the process that made the requests.

| Time into capture | Tool | Frame, UID or alert ID | Observation |
|---|---|---|---|
| `0.000 s` | Zeek | `CL4c0u4VgqNIluzb59` | `status.training.invalid` resolved to `192.0.2.20`. |
| `1.000 s` | Zeek | `CsWWYq4d90RcCWY4gk` | `review.training.invalid` resolved to `192.0.2.20`. |
| `7.060 s` | Wireshark, Suricata, Zeek | Frame `14`, SID `1000002`, flow ID `1970328393812835`, UID `CNhNtB4bIWHALiIBsj` | The request from client port `41002` matched the rule. Zeek recorded HTTP status `200`. |
| `17.060 s` | Wireshark, Suricata, Zeek | Frame `20`, SID `1000002`, flow ID `281478517199390`, UID `CN7Cgd1B2AJIaZkbF5` | The request from client port `41003` matched the rule. Zeek recorded HTTP status `200`. |

## Analyst summary

I used the client ports to match two Suricata alerts to the corresponding requests in Wireshark and HTTP records in Zeek. Both requests received `200 OK`, and Zeek showed two successful DNS lookups from the same client earlier in the capture. I closed the case because both alerts matched the expected training rule.

## Evidence screenshots

- [HTTP marker requests in Wireshark](01-http%20marker%20requests.png)
- [Suricata alerts and flow IDs](02-suricata%20incident%20alert.png)
- [Zeek HTTP and DNS timeline](03-zeek%20http%20and%20dns%20timeline.png)