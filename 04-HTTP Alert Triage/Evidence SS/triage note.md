# SOC L1 Triage Note — Lab 4

- **Case ID and title:** `LAB-04` — HTTP Alert Triage
- **Capture filename and collection point:** `Lab-04-HTTP-Alert.pcap`. Synthetic training capture showing HTTP traffic between a lab client and server. The physical capture point is unspecified.
- **Time window and timezone:** The request and response occurred about 1 second into the capture. The timeline below uses seconds relative to the capture start at `07:00:00 UTC`.
- **Trigger or observation:** Suricata rule `1000001` (`TRAINING HTTP web review marker`) flagged the request path `/training-web-alert`. The alert recorded flow ID `281477331609868`.
- **Source, destination, ports and protocol:** Client `192.0.2.10:41002` sent an HTTP request over TCP to server `192.0.2.20:80`.
- **Scope and observed impact:** I reviewed one flagged HTTP transaction between two lab hosts. The server returned `200 OK` to the sampled request. That response confirms the server answered the request.
- **Severity and confidence:** **Informational.** I have high confidence in the match because the alert's IP addresses and ports match the Wireshark request. The request path also matches the bundled training rule.
- **Disposition:** **Close as expected training activity.** The rule fired on the intended training marker.
- **Next evidence to request and team to contact:** No follow-up is needed for this lab. For a similar production alert, I would ask the web application team for access and application logs to check how the request was handled.

| Timestamp | Tool | Frame, UID or alert ID | Observation |
|---|---|---|---|
| `1.060 s` | Wireshark | Frame `10` | The client sent `GET /training-web-alert` to the web server. |
| About `1.06 s` | Suricata | SID `1000001`, flow ID `281477331609868` | The training rule matched the request path. The source and destination matched frame `10`. |
| `1.080 s` | Wireshark | Frame `11` | The server replied with `200 OK`. |

## Analyst summary

I reviewed a Suricata alert for an HTTP request to `/training-web-alert`. I matched the alert to Wireshark using the source and destination IP addresses and ports, then confirmed that the server returned `200 OK`. I closed the alert because the request matched the expected training rule.

## Evidence screenshots

- [HTTP request and response](01-http%20request%20response.png)
- [Suricata alert and flow ID](02-suricata%20http%20alert.png)
- [Alert matched to Wireshark packets](03-alert%20to%20packet%20match.png)