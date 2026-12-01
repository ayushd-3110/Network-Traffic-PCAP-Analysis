# SOC L1 Triage Note — Lab 2

- **Case ID and title:** `LAB-02` — Suspected TCP SYN Port Scan
- **Capture filename and collection point:** `Lab-02-SYN-Patterns.pcap`. This synthetic capture shows traffic between lab hosts. A physical capture point is unknown.
- **Time window and timezone:** The activity occurred 1–2 seconds after the capture started. The timeline uses relative time.
- **Trigger or observation:** One host sent 9 TCP SYN packets to 8 different ports on the same server in less than one second. Port `8080` was tried twice.
- **Source, destination, ports and protocol:** Source `192.0.2.30` contacted server `192.0.2.20` over TCP. The destination ports were `22`, `23`, `25`, `53`, `110`, `443`, `445`, and `8080`.
- **Scope and observed impact:** The suspected scan involved one source and one server. I observed 8 TCP resets and no completed TCP connections between these two hosts in the capture. For port `8080`, the server rejected the first attempt. The capture shows no reply to the second attempt.
- **Severity and confidence:** **Low severity.** I have high confidence in the packet counts and the two different outcomes for port `8080` because Wireshark and Zeek support them. The pattern is consistent with a port scan. Its purpose and authorization are unknown.
- **Disposition:** **Monitor.** Check whether the source was running an approved scan. Escalate if the scan is confirmed unauthorized or similar activity spreads to other hosts.
- **Next evidence to request and team to contact:** Ask the network operations team to identify the source host and check the approved scanning schedule. Request firewall logs or a longer capture if more evidence is needed to determine the scope.

| Timestamp | Tool | Frame, UID or alert ID | Observation |
|---|---|---|---|
| `1–2 s` | Wireshark | [SYN attempts](01%20syn%20attempts.png) | Counted 9 SYN packets across 8 destination ports. |
| `1–2 s` | Wireshark | [Repeated port 8080](02%20repeated%20port%208080.png) | Port `8080` appeared twice. |
| `1–2 s` | Wireshark | [Server TCP resets](03%20server%20tcp%20resets.png) | Counted 8 resets sent by the server. |
| `1–2 s` | Zeek | `CHoIEzCTClAfszIZ` | Port `8080`, state `REJ`. Zeek recorded one packet in each direction. The server rejected this attempt. |
| `1–2 s` | Zeek | `Cuk9XM2a9iDrmeaju5` | Port `8080`, state `S0`. Zeek recorded one packet from the source and zero from the server. |

[Zeek connection states screenshot](04%20zeek%20connection%20states.png)

## Analyst summary

I used Wireshark to find nine TCP connection attempts from one host to eight different ports on the same server. Zeek confirmed that the first attempt to port `8080` was rejected and that the second had no recorded reply. I chose to monitor the activity and check whether it was authorized because the traffic resembled a port scan and I observed no completed connection between the two hosts.