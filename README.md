```
███╗   ██╗ ██████╗ ██╗  ██╗ █████╗ ████████╗ ██████╗  ██████╗ ██╗     ███████╗
████╗  ██║██╔═══██╗╚██╗██╔╝██╔══██╗╚══██╔══╝██╔═══██╗██╔═══██╗██║     ██╔════╝
██╔██╗ ██║██║   ██║ ╚███╔╝ ███████║   ██║   ██║   ██║██║   ██║██║     ███████╗
██║╚██╗██║██║   ██║ ██╔██╗ ██╔══██║   ██║   ██║   ██║██║   ██║██║     ╚════██║
██║ ╚████║╚██████╔╝██╔╝ ██╗██║  ██║   ██║   ╚██████╔╝╚██████╔╝███████╗███████║
╚═╝  ╚═══╝ ╚═════╝ ╚═╝  ╚═╝╚═╝  ╚═╝   ╚═╝    ╚═════╝  ╚═════╝ ╚══════╝╚══════╝
```

# NoxaTools Terminal

> AppID'sini bildiğiniz **tüm Steam oyunlarını** anında kütüphanenize ekleyin ve indirin.  
> Rich tabanlı, hesap gerektirmeyen, terminal üzerinden çalışan gelişmiş bir Steam aracı.

![durum](https://img.shields.io/badge/durum-aktif-75b022)
![lisans](https://img.shields.io/badge/lisans-yok-8f98a0)
![python](https://img.shields.io/badge/python-3.9%2B-66c0f4)

---

## NoxaTools Nedir?

NoxaTools, Steam'in arka plan altyapısını (OpenSteamTool) kullanarak **dilediğiniz oyunu** kütüphanenize eklemenizi, manifestlerini çekmenizi ve indirme işlemini başlatmanızı sağlayan bir terminal aracıdır.

Steam mağazasından arama yapabilir, oyunun detaylarını görebilir ve tek bir tuşla oyunu kütüphanenize tanımlayarak indirme ekranını açabilirsiniz. Steam hesabınızın o oyuna sahip olup olmaması fark etmeksizin, sistem sizin adınıza gerekli DLL enjeksiyonlarını ve lisans tanımlamalarını otomatik yapar.

---

## Özellikler

- 🎮 **Sınırsız Oyun Ekleme** — Steam'de var olan herhangi bir oyunun AppID'sini girerek kütüphanenize ekleyin.
- 🎨 **Rich TUI** — Dönen dünya animasyonlu açılış, şık paneller ve terminal arayüzü.
- 🔍 **Steam Mağaza Araması** — Türkçe fiyat, indirim, inceleme özetleri ve mağaza verileri.
- 🧩 **OpenSteamTool Otomasyonu** — DLL'leri sizin için indirir, SHA256 doğrulaması yapar ve atomik olarak kurar.
- 📜 **Lua & Manifest Motoru** — ManiLuaHub ve steamtools.games üzerinden oyunun depo anahtarlarını ve manifestlerini otomatik çeker.
- 🩺 **Teşhis Ekranı** — Sistemdeki eksik DLL, yanlış yapılandırma veya lisans satırı sorunlarını analiz eder.
- 🛠️ **Düzeltme Kataloğu** — lua.tools üzerinden özel fix paketleri ve manifest güncellemeleri (yedekli uygulanır).
- 🔐 **Opsiyonel Discord Oturumu** — Sadece lua.tools üzerindeki özel fix indirmeleri için gerekli olan PKCE destekli giriş.
- 🖥️ **CLI Desteği** — Hızlı işlemler için komut satırı parametreleri.

---

## Kurulum

Tek bağımlılık `rich`. Python **3.9+** önerilir.

```bash
pip install rich
```

Dosyayı indirip doğrudan çalıştırabilirsiniz:

```bash
python noxatools.py
```

---

## Kullanım

### İnteraktif TUI

```bash
python noxatools.py
```

Açılışta dünya animasyonu oynar, ardından operatör menüsü gelir:

```text
[1] Oyun Ara              → Steam mağazasında arama yapın
[2] Düzeltme Kataloğu     → lua.tools fix tarayıcısı
[3] Steam Durumu          → Klasör, OpenSteamTool ve kütüphane kontrolü
[4] Discord Oturumu       → Fix indirmeleri için opsiyonel giriş
[5] AppID ile Detay       → Bildiğiniz bir oyunun AppID'sini girin
[6] Teşhis Et             → Belirli bir AppID için sistem kontrolü
[7] Log Dosyası           → Hata kayıtlarını aç
[0] Çıkış
```

### CLI Modu (Hızlı İndirme)

```bash
python noxatools.py --fix 239030              # Oyunu tek komutla kütüphaneye ekle ve indir
python noxatools.py --search "Papers Please"  # Steam araması
python noxatools.py --status                  # Steam ve OpenSteamTool durumu
python noxatools.py --diagnose 239030         # Teşhis
python noxatools.py --help                    # Yardım
```

### Debug Modu

Sorun çıkar ve neyin patladığını görmen gerekirse:

```bash
set NOXA_DEBUG=1
python noxatools.py
```

veya

```bash
python noxatools.py --debug
```

Log dosyası: `%LOCALAPPDATA%\NoxaTools\noxatools.log` (Windows) veya `~/NoxaTools/noxatools.log`.

---

## Nasıl Çalışır? (Arka Plan)

Sistem, oyunu kütüphanenize eklerken şu sırayı izler:

1. **Steam Tespiti** — Registry ve ortam değişkenlerinden Steam'i bulur.
2. **Steam'i Kapatma** — DLL enjeksiyonunun başarılı olması için Steam arka planda çalışıyorsa kapatır.
3. **OpenSteamTool Kurulumu** — GitHub üzerinden en güncel sürümü indirir, doğrular ve Steam kök dizinine yerleştirir.
4. **Manifest Temini** — ManiLuaHub ve steamtools.games API'lerini kullanarak oyunun lua dosyasını çeker.
5. **Lisanslama** — İndirilen lua dosyasına `addappid(<appid>, 1)` satırını ekleyerek oyunu geçerli bir lisans gibi tanımlar.
6. **Başlatma** — `steam://install/<appid>` protokolünü tetikleyerek Steam'i açar ve indirme penceresini başlatır.

Herhangi bir adım başarısız olursa net bir hata mesajı ve çözüm önerisi sunulur.

---

## Dosya Konumları

| Yol | Açıklama |
|-----|----------|
| `<Steam>\OpenSteamTool.dll` | Ana payload dosyası |
| `<Steam>\dwmapi.dll`, `<Steam>\xinput1_4.dll` | Loader dosyaları |
| `<Steam>\opensteamtool.toml` | Lua yolu konfigürasyonu |
| `<Steam>\config\stplug-in\<appid>.lua` | Oyunun lisans ve depo bilgileri |
| `<Steam>\config\depotcache\` | Manifest önbelleği (opsiyonel) |

---

## Discord Oturumu (Opsiyonel)

Bazı lua.tools düzeltmeleri (fix slotu) oturum ister. Kurulum gerekmez, tarayıcı üzerinden PKCE akışıyla giriş yapılır. Token'lar `%LOCALAPPDATA%\NoxaTools\auth.json` dosyasında saklanır. Oturum açmadan da arama, katalog, manifest indirme ve oyun ekleme işlemleri sorunsuz çalışır.

---

## Sorun Giderme

### Steam "Lisans yok" diyor ve indirmiyor?

Bu, OpenSteamTool'un düzgün yüklenemediği anlamına gelir. Menüden **Teşhis Et (6)** seçeneğini çalıştırın. Genellikle Steam tamamen kapatılmamıştır (tepsi simgesine dikkat edin). Ayrıca antivirüsün `dwmapi.dll` veya `xinput1_4.dll` dosyalarını silip silmediğini kontrol edin.

### "Steam bulunamadı"

Steam'i bir kez açıp kapatın, ya da `STEAM_PATH` ortam değişkenini manuel ayarlayın:

```cmd
set STEAM_PATH=D:\Steam
```

### "OpenSteamTool indirilemedi (GitHub erişimi?)"

GitHub engelli olabilir. Araç zaten `ghproxy.net` ve `gh-proxy.com` mirror'larını dener; hâlâ olmuyorsa VPN kullanın.

---

## Güvenlik & Sınırlar

- **Hesap Gerektirmez** — Steam kullanıcı adı veya şifresi hiçbir yerde istenmez.
- **Veri Toplamaz** — Dış istekler sadece Steam API, lua.tools, GitHub ve Supabase auth içindir.
- **Dosyaları Yedekler** — Mevcut `.lua` dosyaları `.bak` olarak, fix paketleri `_noxatools_yedek_<appid>` klasörüne yedeklenir.
- **Ticari Değildir** — Tamamen hobi amaçlı geliştirilmiş bir projedir.

---

## Yasal Uyarı

Bu araç eğitim ve kişisel testler için yazılmıştır. Korsanlığı teşvik etmez. Lisansı olmayan oyunları indirmek yerel yasalara göre suç olabilir. Sorumluluk kullanıcıya aittir. Steam Hizmet Şartları'nı ihlal eden kullanımlardan doğacak sonuçlardan geliştirici sorumlu değildir.

---

## Geliştirici

**ApexAİ** tarafından geliştirildi · Resmi sahibi **SushForAhki**

Yabancı kaynaklardan indirmeyiniz, ticari değildir.
