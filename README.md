# NullNetSec

**NetSentinel** — a local-first network security scanner and monitor (PyQt6 desktop app). Discover devices, watch connectivity, run security audits, and get plain-English findings without sending your traffic to the cloud.

Fork maintained at [NullSec-Dev0x/NullNetSec](https://github.com/NullSec-Dev0x/NullNetSec). Upstream: [ossianericson/netsentinel](https://github.com/ossianericson/netsentinel).

| | |
|---|---|
| **Version** | 1.9.62 |
| **Python** | 3.11+ |
| **Platforms** | Windows, macOS, Linux |
| **License** | [MIT](LICENSE) |

---

## Quick start (Linux)

```bash
git clone https://github.com/NullSec-Dev0x/NullNetSec.git
cd NullNetSec
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python app.py
```

Use the virtualenv (`python app.py` or `./venv/bin/python3 app.py`). Do **not** run `sudo python3 app.py` — that uses system Python and misses PyQt6 and other dependencies.

For packet-capture features (ARP monitor, storm detection, etc.):

```bash
sudo apt-get install libpcap-dev    # Debian/Ubuntu
sudo ./venv/bin/python3 app.py      # still use the venv interpreter
```

If Qt fails to load on Ubuntu/Debian:

```bash
sudo apt-get install libxcb-cursor0
```

Optional: Linux keyring for stored API secrets — `sudo apt-get install gnome-keyring` (or use your desktop’s secret service).

---

## Quick start (Windows / macOS)

Pre-built installers and `winget` packages are published on the [upstream releases](https://github.com/ossianericson/netsentinel/releases) page.

From source, same pattern as Linux: create a venv, `pip install -r requirements.txt`, then `python app.py`.

---

## What you can do

- Scan and inventory devices on your LAN  
- Monitor DNS, latency, bandwidth, syslog, and SNMP traps (Log Hub)  
- Run security checks: ports, CVEs, TLS, exposure, rogue DHCP, and more  
- Export reports (HTML/PDF) and use optional local REST API  

Admin or Npcap/libpcap is only required for some Layer 2 / capture features.

---

## Development

```bash
source venv/bin/activate
python -m pytest tests/ -q
python tools/debug_launch.py   # verify the GUI starts
```

Sync with upstream:

```bash
git fetch upstream
git merge upstream/main
git push origin main
```

---

## More documentation

- Full feature list, changelog, and architecture: [docs/README.full.md](docs/README.full.md) (copy of upstream README)  
- Upstream project: https://github.com/ossianericson/netsentinel  

---

## License

MIT — see [LICENSE](LICENSE). Copyright (c) 2024 Ossian Ericson (original NetSentinel).
