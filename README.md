# HIZTESTI CLI

Komut satırından internet hız ve kalite ölçümü — tarayıcı gerekmez.
*Internet speed and quality measurement from the command line — no browser needed.*

[hiztesti.com](https://hiztesti.com) · bir [NETMETRİK](https://netmetrik.com) ürünü

---

## Kurulum / Installation

**macOS · Linux**

```bash
brew tap netmetrik/hiztesti
brew install hiztesti
```

**Windows**

```powershell
winget install NETMETRIK.Hiztesti
```

**Doğrudan indirme / Direct install** (Linux · macOS · FreeBSD)

```bash
curl -fsSL https://hiztesti.com/cli.sh | sh
```

Ya da [Releases](https://github.com/netmetrik/hiztesti-cli/releases) sayfasından
kendi platformunuzun arşivini indirin. Her sürümde `SHA256SUMS.hiztesti` vardır.

---

## Kullanım / Usage

```bash
hiztesti                      # ölç ve göster
hiztesti -L                   # sunucuları listele
hiztesti -f json | jq         # makine-okunur çıktı
hiztesti --share              # sonucu paylaş, bağlantı al
hiztesti --help               # tüm seçenekler
```

**Sunucuda / On servers**

```bash
# node_exporter textfile collector
hiztesti --stable-stop -f prometheus > /var/lib/node_exporter/hiztesti.prom

# sürekli kip — 15 dakikada bir, satır başına bir JSON
hiztesti --stable-stop --interval 900 -f jsonl >> /var/log/hiztesti.jsonl
```

`--stable-stop` ölçüm oturunca fazı erken bitirir: veri kullanımı **%71 azalır**,
raporlanan hız %0,2'den az sapar. Düzenli koşan bir ajan için pratikte zorunlu.

*`--stable-stop` ends a phase once the measurement settles: **71% less data**,
under 0.2% deviation in the reported figure.*

---

## Ne ölçer / What it measures

| | |
|---|---|
| İndirme / Upload · Yükleme / Download | Mbps |
| Gecikme / Latency · Jitter | ms |
| **Yük altındaki gecikme** / Loaded latency | ms — indirme ve yükleme ayrı |
| **Bufferbloat** | ms — yük altında gecikmenin şişmesi |
| **RPM** | RFC 9097 yanıt verebilirlik / responsiveness |

Ölçüm metodolojisi açık ve akademik olarak yayımlandı:
**[NQF whitepaper](https://hiztesti.com/methodology)** · DOI 10.5281/zenodo.20774011

---

## Çıkış kodları / Exit codes

| Kod | Anlam / Meaning |
|---|---|
| `0` | Başarılı / Success |
| `2` | Kullanım hatası / Usage error |
| `3` | Ağa ulaşılamadı / Network unreachable |
| `4` | İndirme ölçülemedi / Download failed |
| `5` | Yükleme ölçülemedi / Upload failed |
| `6` | Zaman aşımı / Timeout |
| `130` | İptal / Interrupted |

İzleme sistemleri "ağ yok" ile "sunucu yavaş"ı bu kodlarla ayırt eder.

---

## Gizlilik / Privacy

- Ölçüm sonucu **varsayılan olarak gönderilmez**. `--share` verilmedikçe sonuç
  kendi makinenizde kalır.
- `--share` ile gönderilen sonuçlar paylaşılabilir bir sayfa alır; **tüketici
  istatistiklerine, İSS raporlarına ve yayınlanan veri kümelerine dahil edilmez.**
- CLI konum bilgisi göndermez.

*Results are **not** submitted by default. With `--share`, a result gets a
shareable page but is **excluded** from consumer statistics, ISP reports and
published datasets. The CLI sends no location data.*

---

## Destek / Support

Hata bildirimi ve öneriler için [Issues](https://github.com/netmetrik/hiztesti-cli/issues).
Ticari kullanım ve kurumsal ölçüm için: info@netmetrik.com

Bu depo **sürüm dağıtımı ve destek** içindir; ölçüm motorunun kaynak kodu
yayımlanmamaktadır.

*This repository hosts **releases and support**; the measurement engine's source
is not published.*
