# HIZTESTI CLI

Internet speed and quality measurement from the command line. No browser needed;
runs on servers, in cron and in monitoring systems.

🇹🇷 Türkçe: [README.tr.md](README.tr.md)

[Product page](https://hiztesti.com/apps/cli) · [hiztesti.com](https://hiztesti.com) · a [NETMETRİK](https://netmetrik.com) product

---

## Install

**macOS · Linux — Homebrew**

```bash
brew tap netmetrik/hiztesti
brew update
brew install hiztesti
```

Homebrew keeps you on the latest version; updates arrive through `brew upgrade`.

**Ubuntu · Debian — apt repository**

```bash
sudo apt-get install -y curl gpg
curl -fsSL https://packages.buildkite.com/netmetrik/hiztesti-deb/gpgkey \
  | sudo gpg --dearmor -o /etc/apt/keyrings/netmetrik_hiztesti-archive-keyring.gpg
echo "deb [signed-by=/etc/apt/keyrings/netmetrik_hiztesti-archive-keyring.gpg] https://packages.buildkite.com/netmetrik/hiztesti-deb/any/ any main" \
  | sudo tee /etc/apt/sources.list.d/hiztesti.list
sudo apt-get update && sudo apt-get install -y hiztesti
```

**Fedora · CentOS · RHEL — yum/dnf repository**

```bash
sudo tee /etc/yum.repos.d/hiztesti.repo >/dev/null <<'EOF'
[hiztesti]
name=HIZTESTI CLI
baseurl=https://packages.buildkite.com/netmetrik/hiztesti-rpm/rpm_any/rpm_any/$basearch
enabled=1
repo_gpgcheck=1
gpgcheck=0
gpgkey=https://packages.buildkite.com/netmetrik/hiztesti-rpm/gpgkey
priority=1
EOF
sudo dnf install -y hiztesti
```

Both repositories are public; packages are signed and your package manager
verifies the signature on every update.

**Windows**

```powershell
Invoke-WebRequest https://github.com/netmetrik/hiztesti-cli/releases/latest/download/hiztesti-windows-x86_64.zip -OutFile hiztesti.zip
Expand-Archive hiztesti.zip -DestinationPath "$env:LOCALAPPDATA\Programs\hiztesti"
& "$env:LOCALAPPDATA\Programs\hiztesti\hiztesti.exe"
```

A winget package is going through review; once published, `winget install`
will be available too.

**Direct download — Linux · macOS · FreeBSD**

```bash
curl -fsSL https://github.com/netmetrik/hiztesti-cli/releases/latest/download/hiztesti-linux-x86_64.tgz | tar xz
sudo install -m 755 hiztesti /usr/local/bin/
```

Pick the archive matching your platform: `linux-x86_64`, `linux-aarch64`,
`darwin-arm64`, `darwin-x86_64`, `freebsd-x86_64`, `windows-x86_64`.
Every release ships `SHA256SUMS.hiztesti`; to verify a download:

```bash
curl -fsSLO https://github.com/netmetrik/hiztesti-cli/releases/latest/download/SHA256SUMS.hiztesti
sha256sum -c SHA256SUMS.hiztesti --ignore-missing
```

---

## Usage

```bash
hiztesti                      # measure and display
hiztesti -L                   # server list (id · city · country · capacity)
hiztesti -s 2                 # measure against a specific server by id
hiztesti --simple             # latency, download and upload only
hiztesti -f json | jq         # machine-readable output
hiztesti --no-share           # do not submit the result, no link
hiztesti --help               # all options
```

**On servers / with monitoring systems**

```bash
# node_exporter textfile collector (from cron)
hiztesti -f prometheus > /var/lib/node_exporter/hiztesti.prom

# continuous mode — every 15 minutes, one JSON record per line
hiztesti --interval 900 -f jsonl >> /var/log/hiztesti.jsonl
```

Each phase ends early once the measurement settles — this is the default and
cuts data usage substantially for an agent that runs on a schedule, while the
reported figure deviates by less than 0.2%. Use `--full-duration` when you
need fixed-length phases.

**Language:** the interface is available in English and Turkish. Order:
`--lang tr|en` > system locale > English.

---

## What it measures

| | |
|---|---|
| Download · Upload | Mbps |
| Latency · Jitter | ms |
| **Loaded latency** | ms — measured separately under download and upload |
| **Bufferbloat** | ms — how much latency swells under load |
| **RPM** | RFC 9097 responsiveness: round trips per minute under load |

The measurement methodology is open and published academically:
**[NQF whitepaper](https://hiztesti.com/methodology)** · DOI 10.5281/zenodo.20774011

---

## Exit codes

| Code | Meaning |
|---|---|
| `0` | Success |
| `1` | General error |
| `2` | Usage error |
| `3` | Network unreachable |
| `4` | Download failed |
| `5` | Upload failed |
| `6` | Timeout |
| `130` | Interrupted |

Monitoring systems tell "no network" apart from "server is slow" with these codes.

---

## Privacy

- When a test finishes the result is saved to a shareable page and you get a
  link. Run with `--no-share` to opt out — the result then stays on your machine.
- Command-line measurements **feed** our ISP and infrastructure reports, exactly
  like web tests. Published open datasets are always aggregated so that they do
  not identify anyone.
- The CLI never uses your device's location permission; your location is
  estimated from your IP address at **city and region level** only. Precise
  coordinates are never collected.
- As with our web tests, your IP address **is stored** with the test record on
  access-restricted systems for security and service quality. It never appears
  on your result page or in open datasets, and partner reports show it only in
  shortened form (for example `95.6.X.X`).
- We also record the app version, your operating system, your interface
  language, and whether the test was started by hand or by a scheduled job.
- Details: [Privacy Policy](https://hiztesti.com/en/privacy)

---

## Support

Bug reports and suggestions: [Issues](https://github.com/netmetrik/hiztesti-cli/issues).
Commercial use and enterprise measurement: info@netmetrik.com

This repository hosts **releases and support**; the measurement engine's
source is not published.
