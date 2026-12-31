# PacketHound

An explainable network watchdog for small networks, built with Python and Scapy. It captures live traffic, shows it in a terminal dashboard, and raises plain-English alerts for unusual hosts, forbidden connections, suspicious uploads and a sensor that has gone blind.

![Demo](demo.gif)

Built as a portfolio project to practice practical networking, Python and cybersecurity.

---

## Features

- **Live capture and dashboard**: IPv4 and IPv6 packets in a color-coded `rich` table
- **CLI options**: protocol filter, packet count, interface and CSV export
- **Session summary**: protocol breakdown, traffic direction and top talkers
- **Traffic direction awareness**: outbound, inbound, internal or external
- **Anomaly detection**: Isolation Forest on per-host features, with guards against false positives
- **Port-scan hints**: based on TCP connection attempts and unsolicited SYN-ACKs, so ordinary replies aren't mistaken for scanning
- **Plain-English alerts**: severity, what happened, what normal looks like and what to check
- **"This machine" labeling**: the capturing machine is excluded from anomaly comparison
- **Sensor health monitoring**: alerts when capture goes silent or stops with an error
- **Zone rules**: define network zones and forbidden paths in `zones.json`
- **Exfiltration watch**: flags large or slow, steady uploads using only size, direction and timing

---

## Tech Stack

| Tool | Purpose |
|---|---|
| Python | Core language |
| [Scapy](https://scapy.net/) | Packet capture and parsing |
| [Rich](https://github.com/Textualize/rich) | Terminal tables and alerts |
| [pandas](https://pandas.pydata.org/) | CSV export |
| [scikit-learn](https://scikit-learn.org/) | Isolation Forest anomaly detection |
| [Npcap](https://npcap.com/) | Packet capture driver on Windows |

Built with the help of AI assistance (Google Antigravity and Claude).

---

## Requirements

- Python 3.9+ (developed with Python 3.10 on Windows 11)
- [Npcap](https://npcap.com/) on Windows, or libpcap on Linux and macOS
- Administrator or root privileges for live capture

On Windows, install Npcap first and select **WinPcap API-compatible mode**.

## Installation

```bash
git clone https://github.com/Sib98-65/PacketHound.git
cd PacketHound
python -m venv venv
source venv/Scripts/activate    # Git Bash on Windows
# venv\Scripts\activate         # Windows Command Prompt
# source venv/bin/activate      # Linux and macOS
pip install -r requirements.txt
```

## Usage

```bash
python sniffer.py                                    # 20 packets
python sniffer.py --protocol tcp --count 50
python sniffer.py --interface "Wi-Fi" --count 100
python sniffer.py --count 50 --export capture.csv
python sniffer.py --count 500 --detect-anomalies
python sniffer.py --count 1000 --stall-seconds 10    # 0 turns the stall alert off
```

Press `Ctrl+C` to stop early and still get the summary.

---

## Example Alert

A real zone alert, raised by a test Telnet connection to the home router:

```
Zone Rules:
  • HIGH — 192.168.0.103
      What: lan reached router (192.168.0.1), destination port(s) 23, 3 packet(s)
      Why: router management over FTP or Telnet sends passwords in plain text
      Check: confirm whether this device should be making this connection
```

---

## Detection

### Anomaly detection
Compares source hosts by packet count, probed ports, average packet size and packet rate. A host needs at least 5 packets to be judged, and at least 5 such hosts are needed. Flood warnings also require 500 packets per second or more.

### Zone rules
Edit `zones.json` to match your network. It is checked after each capture.

- `zones` maps a name to a list of networks. The most specific match wins.
- `internet` (non-local) and `unzoned` (local, but in no zone) are built in.
- Each rule has `from`, `to`, and optionally `ports` (destination ports), `severity` and `reason`.
- A rule without `ports` also matches reply packets going in that direction.

### Exfiltration watch
Alerts when a local device sends at least 3x more than it receives from one external destination, and either sends 1 MB or more, or sends 200 KB or more across six or more 10-second windows. Thresholds and approved destinations are at the top of `exfil.py`.

---

## Running the Tests

```bash
python -m unittest -v
```

The tests use made-up packets, so they need no network or Administrator rights. They cover direction classification, alerts, port-probe counting, the small-sample anomaly guard, sensor health, zone rules and exfiltration. They do not cover live capture or packet parsing.

---

## How It Works

```
Network Interface (Npcap/libpcap)
        |
        v
   Scapy sniff()  --->  BPF filter       Sensor health monitor
        |                                (watches for silence/errors)
        v
  Packet parser (IP / ports / protocol / size / direction / TCP flags)
        |
        +--->  Rich live table
        +--->  CSV export
        +--->  Zone rules  ------------------+
        +--->  Exfiltration watch  ----------+
        +--->  Per-host features             |
                    |                        v
                    v                    Alerts (severity,
             Isolation Forest  ------->  what, normal, check)
```

## Project Structure

```
PacketHound/
├── sniffer.py          # Capture, direction and anomaly detection
├── alerts.py           # Alert class
├── health.py           # Sensor health monitor
├── zones.py            # Zone rule checking
├── zones.json          # Your zones and rules
├── exfil.py            # Exfiltration watch
├── test_analyzer.py    # Unit tests
├── requirements.txt
├── demo.gif
├── LICENSE
├── .gitignore
└── README.md
```

---

## Known Limitations

- With few qualifying hosts, Isolation Forest still flags the most extreme one, so one flag is not proof of an attack.
- Port-scan detection covers SYN and unsolicited SYN-ACK packets. UDP, ACK, FIN, NULL and Xmas scans are not detected. A capture that starts mid-handshake can treat a reply as unsolicited.
- Floods slower than 500 packets per second are not labeled as flooding.
- Exfiltration is judged per destination within one capture, so uploads split across many addresses can be missed, and backups or video calls can trigger alerts.
- Capturing on one computer mostly shows that computer's traffic. Watching a whole network needs a mirror (SPAN) port or gateway.
- Local IPv6 detection assumes a /64 prefix, and "this machine" relies on the interface MAC address.
- Scapy is not built for high-throughput links.

---

## Legal and Ethical Note

Capture traffic only on networks you own or have explicit permission to monitor.

## License

MIT License. See [LICENSE](LICENSE).
