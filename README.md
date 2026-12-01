# SOC L1 Network Traffic & PCAP Analysis

Six completed SOC analyst labs on packet analysis, network alerts and triage. Each lab includes a synthetic capture, screenshots and a triage note with findings, observed impact and a disposition.

**Start with [Lab 6: End-to-End Network Incident Triage](06-End-to-End%20Network%20Incident%20Triage/Evidence%20SS/triage%20note.md).** It shows how I matched two Suricata alerts to Wireshark frames and Zeek HTTP records using the client ports, then closed them as expected training activity.

| Lab | Tools | What the investigation shows | Capture |
| --- | --- | --- | --- |
| 1. [HTTP baseline and ICMP investigation](01-HTTP%20Baseline%20and%20ICMP%20Traffic%20Investigation/Evidence%20Screenshots/triage-note.md) | Wireshark, Zeek | Compared ICMP rates and confirmed a sampled HTTP request succeeded during the busier window. | [PCAP](01-HTTP%20Baseline%20and%20ICMP%20Traffic%20Investigation/Lab-01-HTTP-ICMP-Training.pcap) |
| 2. [TCP SYN scan detection](02-TCP%20SYN%20Scan%20Detection/Evidence%20SS/triage%20note.md) | Wireshark, Zeek | Identified attempts across eight ports and compared rejected and unanswered connections. | [PCAP](02-TCP%20SYN%20Scan%20Detection/Lab-02-SYN-Patterns.pcap) |
| 3. [Suspicious DNS traffic](03-%20Suspicious%20DNS%20Traffic%20Investigation/Evidence%20SS/triage%20note.md) | Wireshark, Zeek | Compared routine DNS with 12 unique names that returned NXDOMAIN. | [PCAP](03-%20Suspicious%20DNS%20Traffic%20Investigation/Lab-03-DNS-Patterns.pcap) |
| 4. [HTTP alert triage](04-HTTP%20Alert%20Triage/Evidence%20SS/triage%20note.md) | Wireshark, Suricata | Matched an HTTP alert to its request and response in the capture. | [PCAP](04-HTTP%20Alert%20Triage/Lab-04-HTTP-Alert.pcap) |
| 5. [Suspected beaconing analysis](05-Suspected%20Beaconing%20Analysis/Evidence%20SS/triage%20note.md) | Wireshark, Zeek | Measured recurring requests and checked that each used a separate TCP connection. | [PCAP](05-Suspected%20Beaconing%20Analysis/Lab-05-Periodic-Connections.pcap) |
| 6. [End-to-end incident triage](06-End-to-End%20Network%20Incident%20Triage/Evidence%20SS/triage%20note.md) | Wireshark, Zeek, Suricata | Correlated two alerts with HTTP packets, connection evidence and earlier DNS activity. | [PCAP](06-End-to-End%20Network%20Incident%20Triage/Lab-06-Incident-Correlation.pcap) |

## Reproduce the analysis

Use Wireshark to open a bundled PCAP from the table. The linked triage note contains the evidence and the analyst decision.

For Zeek, run the following from this repository's root in Kali or another Linux environment with Podman. This example uses Lab 6. For Labs 1–3 or 5, replace the first line with that lab's path from the table.

```bash
capture="06-End-to-End Network Incident Triage/Lab-06-Incident-Correlation.pcap"
output=$(mktemp -d)
podman run --rm --network=none \
  -v "$PWD/$(dirname "$capture"):/capture:ro" \
  -v "$output:/output" \
  -w /output docker.io/zeek/zeek:lts \
  zeek -r "/capture/$(basename "$capture")" LogAscii::use_json=T
ls "$output"
```

For Labs 4 and 6, use Suricata and jq in Linux. The [training rules](rules/training.rules) flag benign HTTP paths. Use SID `1000001` for Lab 4 and `1000002` for Lab 6.

```bash
capture="04-HTTP Alert Triage/Lab-04-HTTP-Alert.pcap"
sid=1000001
output=$(mktemp -d)
suricata -c /etc/suricata/suricata.yaml -S rules/training.rules \
  -r "$capture" -l "$output"
jq -c --argjson sid "$sid" \
  'select(.event_type == "alert" and .alert.signature_id == $sid)' \
  "$output/eve.json"
```

All six bundled captures are synthetic. Keep private captures and raw logs outside the committed project.
