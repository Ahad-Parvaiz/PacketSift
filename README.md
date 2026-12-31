# PacketSift: Network Traffic Triage Tool

Created by Ahad Parvaiz.

Put your logo in the project folder as `logo.png` (square, about 200 by 200 pixels works well). The same file is used as the browser tab icon. If the file is missing, a built-in mark is shown in both places instead. The Light mode / Dark mode button in the header switches themes. It starts in whichever your system uses, and nothing is saved between visits.

A browser-based, educational tool. You export a Wireshark packet list as CSV, load it here, and get a plain-English triage report showing which activity deserves investigation and why.

**Central lesson:** an anomaly is a starting point for investigation, not proof of compromise. Detection tells an analyst where to look. Investigation determines what actually happened.

## Run it locally (Windows)
1. Keep all files together in one folder (`index.html`, `styles.css`, `script.js`, `samples/`).
2. Double-click `index.html`. It opens in Edge, Chrome or Firefox.
3. Press **Load Normal Sample**, **Load Suspicious Sample** or **Load Mixed SOC Lab**, or upload your own CSV.

Nothing to install. To host it, upload the same files to any static host.

## Export from Wireshark
1. Open Wireshark and capture traffic only on networks and systems you own or are authorised to monitor.
2. Stop the capture.
3. File, Export Packet Dissections, As CSV. Keep the default packet list columns (No., Time, Source, Destination, Protocol, Length, Info).
4. Upload the CSV.

## Supported CSV fields
Header names are matched loosely. Source and Destination are required, the rest are optional.

| Field | Accepted names (examples) | If missing |
|---|---|---|
| Source | Source, Source IP, src, ip.src | Cannot analyse |
| Destination | Destination, Destination IP, dst, ip.dst | Cannot analyse |
| Protocol | Protocol, proto | No protocol charts, ICMP and DNS rules off |
| Length | Length, len, frame.len | No average length |
| Info | Info, Information | Port and SYN rules off |

## Detection rules and default thresholds
| Rule | Triggers when | Default | Base points |
|---|---|---|---|
| High Activity Host | packets from one source exceed | 50 | 20 |
| Possible Host Scanning | unique destinations from one source exceed. Destinations that only saw web (ports 80, 443), DNS or QUIC traffic, and broadcast or multicast addresses, are not counted, because normal browsing touches many such hosts | 10 | 15 |
| Possible Port Scanning | unique destination ports for one source/destination pair exceed (ports read from Info text, counting only packets sent to a lower port than they came from, so server replies are ignored) | 10 | 15 |
| High ICMP Activity | ICMP packets from one source exceed | 30 | 15 |
| High DNS Activity | DNS queries from one source exceed. DNS responses are not counted, so a resolver answering clients does not trigger it | 30 | 10 |
| Repeated Source-to-Destination | packets from one host to another exceed (pairs that are mostly DNS responses are skipped). Both directions of a conversation appear on one card showing packets sent and received | 40 | 10 |
| TCP SYN Heavy (best effort) | `[SYN]` packets from one source exceed (read from Info text) | 30 | 15 |

Severity (Informational, Low, Medium, High) is investigative priority, never certainty. It rises with how far a value is above its threshold (2x gives Medium, 5x gives High). The scanning rules start at Medium. Each alert lists the observed activity, threshold, why it could matter, benign explanations and investigation steps.

**Investigation score:** each rule that fires adds its base points once, and the screen lists every contribution. 0 to 14 is Normal Activity, 15 to 34 Elevated Activity, 35 and above High Investigative Priority. It is a transparent tally, not a probability.

## Why thresholds are not universal
The defaults are educational. A busy server may legitimately send thousands of packets, while the same activity from a laptop might deserve a look. Tune thresholds to the environment, using the settings panel (Reset Defaults restores them).

## Limitations
- A CSV holds far less than a PCAP.
- Encrypted traffic limits visibility.
- Packet volume alone does not indicate malicious activity.
- Thresholds vary greatly by environment, and counts cover the whole capture, not time windows.
- NAT can affect host attribution.
- Protocol labels depend on Wireshark's interpretation. TLS versions are grouped as HTTPS/TLS, and plain TCP packets on port 443 or 80 are grouped with HTTPS/TLS or HTTP so both directions of one conversation share a label.
- Port-based filters are heuristics. A scan of ports 80 or 443 across many hosts would not be counted by the host scanning rule, and the tool cannot see failed connections.
- Ports and SYN flags are read from Info text and only work for Wireshark's usual format.
- It does not perform malware analysis and does not replace Wireshark, an IDS, a SIEM or professional monitoring.
- Only the first 200 matching packets are listed. Files over 25 MB are refused.

## False positives
Backups, updates, file transfers, vulnerability scanners, monitoring tools and busy servers all trigger these rules. Treat every alert as a question to answer.

## Privacy and security design
- All analysis runs in your browser. The code makes no network requests, and a Content Security Policy blocks them (`connect-src 'none'`).
- No analytics, cookies, telemetry, tracking, ads, external APIs or storage.
- CSV values are untrusted. They are only ever inserted as plain text (`textContent`), never as HTML, and are never executed. `samples/xss-test.csv` contains HTML and script text to prove this.
- Wrong file types, empty files, binary files and malformed CSVs show a clear message and do not crash the page. `samples/malformed-test.csv` demonstrates this.

## Sample data (all fictional)
Uses private ranges (192.168.x.x, 10.x.x.x, 172.16.x.x) and documentation ranges (203.0.113.x, 198.51.100.x).
- `normal-traffic.csv`: ordinary traffic, no alerts.
- `high-volume-traffic.csv`: one source sends 183 packets, which triggers High Activity Host.
- `mixed-soc-lab.csv`: normal traffic, one high-volume host, ICMP activity, one host contacting 24 destinations, a repeated pair and SYN activity.

The demo buttons use copies embedded in `script.js` and label results "Demo Data".

## Suggested demo
1. Normal sample: no alerts.
2. Suspicious sample: High Activity Host alert.
3. Mixed SOC Lab: Possible Host Scanning, ICMP and others.
4. Open any alert and read "Possible benign explanations" to show why none of this proves an attack.

## Educational use
Use only on traffic you own or are authorised to monitor. Alerts are discussion prompts for learning triage.

## Future improvements
Direct .pcap and .pcapng support, richer TCP flag analysis, time-window detections, traffic baselining, network graphs, GeoIP, threat intelligence enrichment, DNS-domain analysis, exportable SOC report, IDS-style rules.
