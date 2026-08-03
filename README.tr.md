# HIZTESTI CLI

Komut satırından internet hız ve kalite ölçümü. Tarayıcı gerekmez; sunucuda,
cron'da ve izleme sistemlerinde çalışır.

🇬🇧 English: [README.md](README.md)

[Ürün sayfası](https://hiztesti.com/apps/cli) · [hiztesti.com](https://hiztesti.com) · bir [NETMETRİK](https://netmetrik.com) ürünü

---

## Kurulum

**macOS · Linux — Homebrew**

```bash
brew tap netmetrik/hiztesti
brew update
brew install hiztesti
```

Homebrew sizi her zaman güncel sürümde tutar; yeni sürümler `brew upgrade` ile gelir.

**Ubuntu · Debian — apt deposu**

```bash
sudo apt-get install -y curl gpg
curl -fsSL https://packages.buildkite.com/netmetrik/hiztesti-deb/gpgkey \
  | sudo gpg --dearmor -o /etc/apt/keyrings/netmetrik_hiztesti-archive-keyring.gpg
echo "deb [signed-by=/etc/apt/keyrings/netmetrik_hiztesti-archive-keyring.gpg] https://packages.buildkite.com/netmetrik/hiztesti-deb/any/ any main" \
  | sudo tee /etc/apt/sources.list.d/hiztesti.list
sudo apt-get update && sudo apt-get install -y hiztesti
```

**Fedora · CentOS · RHEL — yum/dnf deposu**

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

İki depo da herkese açıktır; paketler imzalıdır ve paket yöneticiniz imzayı
her güncellemede doğrular.

**Windows**

```powershell
Invoke-WebRequest https://github.com/netmetrik/hiztesti-cli/releases/latest/download/hiztesti-windows-x86_64.zip -OutFile hiztesti.zip
Expand-Archive hiztesti.zip -DestinationPath "$env:LOCALAPPDATA\Programs\hiztesti"
& "$env:LOCALAPPDATA\Programs\hiztesti\hiztesti.exe"
```

winget paketi onay sürecindedir; yayımlandığında `winget install` ile kurulum
da mümkün olacak.

**Doğrudan indirme — Linux · macOS · FreeBSD**

```bash
curl -fsSL https://github.com/netmetrik/hiztesti-cli/releases/latest/download/hiztesti-linux-x86_64.tgz | tar xz
sudo install -m 755 hiztesti /usr/local/bin/
```

Platformunuza uyan arşivi seçin: `linux-x86_64`, `linux-aarch64`,
`darwin-arm64`, `darwin-x86_64`, `freebsd-x86_64`, `windows-x86_64`.
Her sürümde `SHA256SUMS.hiztesti` yayımlanır; indirmeyi doğrulamak için:

```bash
curl -fsSLO https://github.com/netmetrik/hiztesti-cli/releases/latest/download/SHA256SUMS.hiztesti
sha256sum -c SHA256SUMS.hiztesti --ignore-missing
```

---

## Kullanım

```bash
hiztesti                      # ölç ve göster
hiztesti -L                   # sunucu listesi (id · şehir · ülke · kapasite)
hiztesti -s 2                 # listedeki id ile belirli bir sunucuya ölç
hiztesti --simple             # yalnız gecikme, indirme, yükleme
hiztesti -f json | jq         # makine-okunur çıktı
hiztesti --no-share           # sonucu gönderme, bağlantı oluşturma
hiztesti --help               # tüm seçenekler
```

**Sunucuda / izleme sistemleriyle**

```bash
# node_exporter textfile collector (cron'dan)
hiztesti -f prometheus > /var/lib/node_exporter/hiztesti.prom

# sürekli kip — 15 dakikada bir, satır başına bir JSON kaydı
hiztesti --interval 900 -f jsonl >> /var/log/hiztesti.jsonl
```

Faz, ölçüm oturduğunda erkenden biter — bu varsayılan davranıştır ve düzenli
koşan bir ajanda veri kullanımını belirgin biçimde azaltır; raporlanan hız
%0,2'den az sapar. Sabit süreli ölçüm gerekiyorsa `--full-duration` kullanın.

**Dil:** arayüz Türkçe ve İngilizce'dir. Sıra: `--lang tr|en` > sistem
yereli > İngilizce.

---

## Ne ölçer

| | |
|---|---|
| İndirme · Yükleme | Mbps |
| Gecikme · Jitter | ms |
| **Yük altındaki gecikme** | ms — indirme ve yükleme sırasında ayrı ayrı |
| **Bufferbloat** | ms — yük altında gecikmenin ne kadar şiştiği |
| **RPM** | RFC 9097 yanıt verebilirlik; dakikadaki tamamlanabilen istek sayısı |

Ölçüm yöntemi açıktır ve akademik olarak yayımlanmıştır:
**[NQF whitepaper](https://hiztesti.com/methodology)** · DOI 10.5281/zenodo.20774011

---

## Çıkış kodları

| Kod | Anlamı |
|---|---|
| `0` | Başarılı |
| `1` | Genel hata |
| `2` | Kullanım hatası |
| `3` | Ağa ulaşılamadı |
| `4` | İndirme ölçülemedi |
| `5` | Yükleme ölçülemedi |
| `6` | Zaman aşımı |
| `130` | Kullanıcı iptali |

İzleme sistemleri "ağ yok" ile "sunucu yavaş"ı bu kodlarla ayırt eder.

---

## Gizlilik

- Test bitince sonucunuz paylaşılabilir bir sayfaya kaydedilir ve size bağlantı
  verilir. İstemiyorsanız `--no-share` ile çalıştırın — sonuç makinenizde kalır.
- Komut satırı ölçümleri, web testleriyle aynı şekilde sağlayıcı ve altyapı
  raporlarımıza **katılır**. Yayımlanan açık veri kümeleri her durumda kimliği
  belirtmeyecek biçimde toplulaştırılır.
- CLI cihazınızın konum iznini kullanmaz; konumunuz yalnızca IP adresinizden
  **şehir ve bölge düzeyinde** tahmin edilir. Hassas konum (koordinat) hiçbir
  şekilde alınmaz.
- IP adresiniz, web testlerinde olduğu gibi, güvenlik ve hizmet kalitesi
  amacıyla erişimi kısıtlı sistemlerimizde test kaydıyla birlikte **saklanır**.
  Paylaşım sayfanızda ve açık veri kümelerinde yer almaz; iş ortağı
  raporlarında yalnızca kısaltılmış hâliyle (örneğin `95.6.X.X`) görünür.
- Uygulama sürümü, işletim sisteminiz, arayüz diliniz ve ölçümü elle mi yoksa
  zamanlanmış bir görevle mi başlattığınız kaydedilir.
- Ayrıntı: [Gizlilik Politikası](https://hiztesti.com/privacy)

---

## Destek

Hata bildirimi ve öneriler: [Issues](https://github.com/netmetrik/hiztesti-cli/issues).
Ticari kullanım ve kurumsal ölçüm için: info@netmetrik.com

Bu depo **sürüm dağıtımı ve destek** içindir; ölçüm motorunun kaynak kodu
yayımlanmamaktadır.
