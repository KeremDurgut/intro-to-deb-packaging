---
title: "Paket Yöneticileri ve Debian Paket Sistemine Derin bir Dalış."
author: "Kerem Durgut"
---

<!-- jump_to_middle -->

# Paket Yöneticileri

#  APT Paket Yönetim Sistemi

# dpkg, APT Ailesi 

# Debian Paketleme Temelleri

<!-- end_slide -->

# Paket Yöneticisi Nedir?

Yazılımların **paketler** halinde yönetilmesini sağlayan araçtır.

> 💡 "Akıllı telefonunuzdaki uygulama mağazasının komut satırındaki,
> çok daha esnek ve şeffaf halidir."

<!-- pause -->

```
                    ┌──────────────────────┐
        ┌──────────►│  📦 Kurulum (install) │
        │           └──────────────────────┘
        │           ┌──────────────────────┐
        ├──────────►│  🗑️  Kaldırma (remove) │
        │           └──────────────────────┘
   ┌────┴─────┐     ┌──────────────────────┐
   │  PAKET   ├────►│  🔄 Güncelleme        │
   │ YÖNETİCİ │     └──────────────────────┘
   └────┬─────┘     ┌──────────────────────┐
        ├──────────►│  🔍 Arama/Listeleme   │
        │           └──────────────────────┘
        │           ┌──────────────────────┐
        ├──────────►│  🧩 Bağımlılık Yönet. │
        │           └──────────────────────┘
        │           ┌──────────────────────┐
        └──────────►│  ✅ Bütünlük Kontrolü │
                    └──────────────────────┘
```

<!-- end_slide -->

# Paket Yöneticileri Olmadan Hayat 😱

<!-- column_layout: [1, 1] -->

<!-- column: 0 -->

### Eski Yöntem: Kaynak Koddan Derleme

```bash
./configure && make && make install
```

<!-- pause -->

- Bağımlılıklar **derleme hatası aldıkça** keşfedilirdi
- Her bağımlılığın da kendi bağımlılıkları vardı
- `make uninstall` çoğu zaman **yoktu**
- Dosyalar sisteme **saçılırdı**

<!-- column: 1 -->

### 🔥 Bağımlılık Cehennemi

```
    libA v1.2
     ├── libB v2.0
     │    └── libC v3.1
     │         └── libD v??? ← Bulunamadı!
     └── libE v1.0
          └── libB v1.8 ← ÇAKIŞMA!

  make: *** [all] Error 1
  "Hangi sürüm?! Hangisi?!"
```

<!-- pause -->

> ⚠️   Windows'taki karşılığı:  **"DLL Hell"**

<!-- reset_layout -->

<!-- end_slide -->

# İlk ve Erken Dönem Paket Yöneticileri

Bugünkü yapının tarihsel temelleri:

<!-- pause -->

```
 1989          1993          1994          1995          1998-99
  │             │             │             │             │
  ▼             ▼             ▼             ▼             ▼
┌─────┐     ┌────────┐   ┌───────┐     ┌───────┐     ┌───────┐
│ pkg │     │pkgtool │   │ dpkg  │     │  rpm  │     │  APT  │
│AT&T │     │Slackw. │   │Debian │     │RedHat │     │Debian │
└──┬──┘     └───┬────┘   └───┬───┘     └───┬───┘     └───┬───┘
   │            │            │             │             │
   ▼            ▼            ▼             ▼             ▼
 Basit        .tgz        .deb          .rpm         Bağımlılık
 arşiv        arşiv       formatı       formatı       ÇÖZÜMÜ! ✅
```

<!-- pause -->

- `pkg`, `pkgtool`, `dpkg`, `rpm` → Hepsi **"paket motoru"**
- Bağımlılıkları çözmek hâlâ **kullanıcının sorumluluğundaydı**
- **APT**, bu boşluğu kapatmak için doğdu

<!-- end_slide -->

# Ana Araçlara Kısa Bakış

| Araç | Rolü | Açıklama |
|------|------|----------|
| **dpkg** | Paket motoru | `.deb` kurar/kaldırır. Bağımlılık çözmez |
| **APT** | Üst seviye yönetici | Depo + bağımlılık çözümleme sistemi |
| **apt-get** | Klasik CLI | Kararlı, script dostu |
| **apt** | Modern CLI | Renkli çıktı, ilerleme çubuğu |
| **aptitude** | Etkileşimli | Neden-sonuç zinciri, TUI |
| **debhelper** | Paket üretici | `.deb` **üretmek** için araç seti |

<!-- pause -->

> 🔧 `dpkg` bir **tornavida** ise,
> APT tornavidayı akıllıca kullanan **robot el**dir.
> `debhelper` ise tornavidayla mobilya yapmanızı sağlayan **fabrika**dır.

<!-- end_slide -->

# Araç İlişki Haritası

```
  ┌─────────────────────────────────────────────┐
  │              KULLANICI                       │
  │                                             │
  │    apt        apt-get        aptitude        │
  │  (modern)    (klasik)     (etkileşimli)     │
  └──────────────────┬──────────────────────────┘
                     │
              ┌──────▼──────┐
              │   libapt    │  ← Bağımlılık Çözümleyici
              └──────┬──────┘
                     │
              ┌──────▼──────┐
              │    dpkg     │  ← Paket Motoru
              └──────┬──────┘
                     │
              ┌──────▼──────┐
              │   Sistem    │
              └─────────────┘

       ═══════════════════════════
       debhelper → .deb üretimi
       (Ayrı bir dünya)
```

<!-- end_slide -->

<!-- jump_to_middle -->

# 🏗️ Bölüm 2

## Paket Yönetim Katmanları, dpkg İşleyişi ve APT Ailesi

- Katmanlı mimari: Arayüz → Çözümleyici → Kurucu
- dpkg'nin alt seviye işleyişi
- APT ailesinin detaylı karşılaştırılması

<!-- end_slide -->

# Katmanlı Mimari: Arayüz – Çözümleyici – Kurucu

```
  ┌─────────────────────────────────────────────────┐
  │  🖥️  ARAYÜZ (Frontend)                          │
  │  apt, apt-get, aptitude, synaptic               │
  │  Kullanıcıdan komutu alır                       │
  └────────────────────┬────────────────────────────┘
                       │ komut
                       ▼
  ┌─────────────────────────────────────────────────┐
  │  🧠 ÇÖZÜMLEYİCİ (Resolver)                     │
  │  libapt (kalp) / aptitude kendi çözümleyicisi   │
  │  Bağımlılıkları hesaplar, depoları okur         │
  └────────────────────┬────────────────────────────┘
                       │ .deb dosyaları
                       ▼
  ┌─────────────────────────────────────────────────┐
  │  ⚙️  KURUCU (Backend)                            │
  │  dpkg (tek hakim)                               │
  │  .deb paketini sisteme kurar/kaldırır           │
  └─────────────────────────────────────────────────┘
```

<!-- pause -->

> 🍽️ **Restoran benzetmesi:** Arayüz = garson, Çözümleyici = şef,
> Kurucu = aşçı. Kullanıcı sadece garsonla muhatap olur.

<!-- end_slide -->

# `apt install htop` Yazdığınızda Neler Olur?

```
  Kullanıcı
     │
     ▼
  apt (Arayüz)              → "htop kur" isteğini alır
     │
     ▼
  libapt (Çözümleyici)      → /var/lib/apt/lists/* okur
                             → bağımlılıkları hesaplar
                             → çakışma kontrolü yapar
     │
     ▼
  libapt (İndirme)          → .deb dosyalarını indirir
                             → /var/cache/apt/archives/
     │
     ▼
  dpkg (Kurucu)             → dpkg -i paket1.deb
                             → dpkg -i paket2.deb ...
     │
     ▼
  Sistem ✅                  → htop kurulmuş ve hazır!
```

<!-- pause -->

> Tek bir `apt install htop` → arka planda **onlarca** `dpkg -i` çağrısı!

<!-- end_slide -->

# Bir `.deb` Paketinin İçinde Ne Var?

```
  htop_3.3.0_amd64.deb    ← Bu bir "ar" arşividir!
  │
  ├── debian-binary        → Format sürümü (2.0)
  │
  ├── control.tar.gz       → Meta veriler ve betikler
  │   ├── control          → Paket adı, sürüm, bağımlılıklar
  │   ├── preinst          → Kurulumdan önce çalışır
  │   ├── postinst         → Kurulumdan sonra çalışır
  │   ├── prerm            → Kaldırma öncesi çalışır
  │   ├── postrm           → Kaldırma sonrası çalışır
  │   └── md5sums          → Dosya bütünlük kontrolü
  │
  └── data.tar.gz          → Asıl kurulacak dosyalar
      ├── usr/bin/htop
      ├── usr/share/man/...
      └── ...
```

<!-- pause -->

- `.deb` paketi `ar` arşividir, `tar` **değil**! (dpkg tar yerine ar komutunu kullanarak son paketlemeyi yapar)
- `control.tar.gz` → paketin **beyni**
- `data.tar.gz` → sisteme **kopyalanacak** dosyalar

<!-- end_slide -->

# dpkg: Paket Motorunun Temel Komutları

| Komut | İşlevi |
|-------|--------|
| `dpkg -i paket.deb` | Paketi kurar (bağımlılık → hata) |
| `dpkg -r paketadi` | Kaldırır, config dosyaları **kalır** |
| `dpkg -P paketadi` | Tamamen siler (config dahil) |
| `dpkg --configure -a` | Yarım kurulumları tamamlar |
| `dpkg -c paket.deb` | Paketin içeriğini listeler |
| `dpkg -I paket.deb` | Meta verileri gösterir |
| `dpkg -l` | Tüm paketleri listeler |
| `dpkg -S /usr/bin/htop` | Dosyanın hangi pakete ait olduğu |

<!-- pause -->

> 📁 dpkg veri tabanı: `/var/lib/dpkg/status`
>
> ⚠️ dpkg **asla internete bağlanmaz**, depo bilmez.
> Sadece eline verilen `.deb` dosyasını işler.

<!-- end_slide -->

# dpkg Kurar, debhelper Üretir

Bu iki aracı **karıştırmamak** çok önemli!

<!-- column_layout: [1, 1] -->

<!-- column: 0 -->

### 🏭 debhelper (Üretici)

```
  Kaynak Kod
      │
      ▼
  dh_make
  dpkg-buildpackage
      │
      ▼
  ┌──────────┐
  │ .deb     │
  │ paketi   │
  └──────────┘
```

**Üretir** → `.deb` dosyası oluşturur

<!-- column: 1 -->

### ⚙️ dpkg (Tüketici)

```
  ┌──────────┐
  │ .deb     │
  │ paketi   │
  └─────┬────┘
        │
        ▼
  dpkg -i paket.deb
        │
        ▼
  ✅ Sisteme kuruldu
```

**Tüketir** → `.deb` dosyasını kurar

<!-- reset_layout -->

<!-- end_slide -->

# APT Ailesi: `apt-get` vs `apt` vs `aptitude`

| Özellik | `apt-get` | `apt` | `aptitude` |
|---------|-----------|-------|------------|
| **Çıkış** | 1998 | 2014 | 1999 |
| **Felsefe** | Kararlı, script | İnsan dostu | Etkileşimli |
| **Renkli çıktı** | ❌ | ✅ | ❌ |
| **İlerleme çubuğu** | ❌ | ✅ | ❌ |
| **Betiklerde** | ✅ Tavsiye | ❌ | ❌ |
| **Çözümleyici** | libapt | libapt | Kendine özel |
| **Çakışmada** | Hata verir | Hata verir | Alternatif önerir |

<!-- pause -->

> Üçü de aynı ailenin üyesidir.
> Hiçbiri diğerinin yerini **tamamen almaz**, birlikte yaşarlar.

<!-- end_slide -->

# Aynı İşi Yapan Komutların Karşılaştırması

| İşlev | `apt-get` | `apt` | `aptitude` |
|-------|-----------|-------|------------|
| Depo güncelle | `apt-get update` | `apt update` | `aptitude update` |
| Paket kur | `apt-get install` | `apt install` | `aptitude install` |
| Paket kaldır | `apt-get remove` | `apt remove` | `aptitude remove` |
| Sistem yükselt | `apt-get upgrade` | `apt upgrade` | `aptitude safe-upgrade` |
| Sürüm atlama | `apt-get dist-upgrade` | `apt full-upgrade` | `aptitude full-upgrade` |
| Paket ara | `apt-cache search` | `apt search` | `aptitude search` |
| Paket bilgisi | `apt-cache show` | `apt show` | `aptitude show` |
| Neden kurulu? | ❌ | ❌ | `aptitude why` ✅ |

<!-- pause -->

> `apt` → `apt-get` + `apt-cache` birleşimi
> `aptitude why` → benzersiz özellik!

<!-- end_slide -->

# Hangi Durumda Hangi Araç?

<!-- column_layout: [1, 1] -->

<!-- column: 0 -->

### 🖥️ Günlük Kullanım → `apt`

```bash
$ sudo apt update && sudo apt upgrade
$ sudo apt install htop
```

Renkli çıktı, ilerleme çubuğu, basit.

<!-- pause -->

### 🤖 Betik/Otomasyon → `apt-get`

```bash
$ sudo apt-get update -qq
$ sudo apt-get install -y nginx
```

Sabit format, sessiz mod, etkileşimsiz.

<!-- column: 1 -->

### 🔧 Karmaşık Sorun → `aptitude`

```bash
$ sudo aptitude install python3.11
# Alternatif çözüm önerileri sunar

$ aptitude why python3.11
# Neden-sonuç zinciri gösterir
```

<!-- pause -->

> 🏆 **Altın kural:**
> Doğru aracı doğru yerde kullanmak!

<!-- reset_layout -->

<!-- end_slide -->

# Özet: Hepsi Aynı Ekosistemin Parçası

```
  Kullanıcı
     │
     ├── apt          (modern, günlük)
     ├── apt-get      (klasik, betik)
     └── aptitude     (etkileşimli, çözümleyici)
            │
            ▼
         libapt       (bağımlılık çözümleyici)
            │
            ▼
          dpkg         (paket motoru)
            │
            ▼
       Linux Sistemi
```

<!-- pause -->

> **APT ailesi akıllı yöneticidir, dpkg ise işçidir.**
> Hepsi aynı hedefe hizmet eder: **bağımlılık cehennemini tarihe gömmek.**

<!-- end_slide -->

<!-- jump_to_middle -->

# 📜 Bölüm 3

## Debian'ın Katı Kuralları, Paket Politikası ve Paket Anatomisi

<!-- end_slide -->

# Debian Politikası: Neden Kurallar?

Debian'ı **"Debian"** yapan nedir?

<!-- pause -->

- Sadece teknik araçlar değil, **yazılı kurallar bütünüdür**
- **Debian Politikası (Debian Policy Manual):**
  - Paket isimlendirmesinden dosya hiyerarşisine
  - Betik davranışlarından lisans uyumluluğuna
  - **59.000+** paket bu kurallara uymak zorunda

<!-- pause -->

> 🔒 Debian'ın meşhur kararlılığının sırrı bu **katı kurallardır**.
> Debian Özgür Yazılım Yönergeleri (DFSG) de bu politikanın parçasıdır.

<!-- end_slide -->

# Politika Neden Var?

| Amaç | Açıklama |
|------|----------|
| 🎯 **Tutarlılık** | Her paket benzer davranır (`/etc`, `/usr`, betik yapıları) |
| 🤝 **Birlikte çalışabilirlik** | Binlerce paket uyum içinde çalışır |
| ✅ **Kalite güvencesi** | Her paket bir eşikten geçer |
| 👥 **Topluluk denetimi** | Kurallar herkes için aynıdır |

<!-- pause -->

> Bu kurallar **keyfi değildir**. Yılların birikimi, hatalar, çakışmalar
> ve binlerce geliştiricinin deneyimiyle şekillenmiştir.
>
> `debhelper` bu kuralların bir kısmını bizim için **otomatik uygular**.

<!-- end_slide -->

<!-- jump_to_middle -->

# 🔬 Debian Paket Anatomisi ve Derleme Altyapısı

- `debhelper` ve `dh_make` ekosistemi
- `debian/` dizini ve her dosyanın görevi
- Sürdürücü betikleri (`preinst`, `postinst`, `prerm`, `postrm`)
- Canlı örnek: Pardus Boot Repair
- `lintian` ile kalite kontrolü

<!-- end_slide -->

# debhelper: Paket Üretim Fabrikası

```
  kaynak-1.0.tar.gz
         │
         ▼
     dh_make              → debian/ dizini iskeletini oluşturur
         │
         ▼
     debian/ dizini       → control, rules, changelog düzenlenir
         │
         ▼
     dpkg-buildpackage    → debhelper araçlarını sırayla çağırır
         │                   dh_auto_configure
         │                   dh_auto_build
         │                   dh_install
         │                   dh_compress
         │                   dh_md5sums ...
         ▼
     paket_1.0_amd64.deb  ✅
```

<!-- pause -->

- Her `dh_*` komutu **tek bir iş** yapar
- `dh_make` → "Al sana iskelet, gerisini sen doldur"

<!-- end_slide -->

# debian/ Dizini: Bir Paketin Kalbi 💜

```
  proje-1.0/
  ├── kaynak_kod/
  │   └── ...
  └── debian/                    ← İşte burası!
      ├── control                → Paket adı, sürüm, bağımlılıklar
      ├── rules                  → Derleme tarifi (Makefile benzeri)
      ├── changelog              → Değişiklik geçmişi (zorunlu)
      ├── copyright              → Lisans bilgisi
      ├── compat                 → debhelper uyumluluk seviyesi
      ├── install                → Dosya yerleştirme talimatları
      ├── docs                   → Eklenecek belgeler
      ├── dirs                   → Oluşturulacak boş dizinler
      ├── preinst                → Kurulumdan ÖNCE
      ├── postinst               → Kurulumdan SONRA
      ├── prerm                  → Kaldırma ÖNCESİ
      └── postrm                 → Kaldırma SONRASI
```

<!-- pause -->

> 🏠 Bu dizin, bir apartmanın **elektrik tesisatı** gibidir.
> Dışarıdan görünmez ama binanın çalışması için **hayatidir**.

<!-- end_slide -->


## `debian/control` — Paketin Kimlik Kartı

<!-- column_layout: [1, 1] -->

<!-- column: 0 -->

```
╔═══════════════════════════╗
║    PAKET KİMLİK KARTI     ║
╠═══════════════════════════╣
║ Ad      : boot-repair     ║
║ Bölüm   : utils           ║
║ Öncelik : optional        ║
║ Mimari  : all              ║
║ Bağımlı : python3, grub   ║
║ Öneri   : os-prober       ║
║ Bakımcı : Pardus Ekibi    ║
╚═══════════════════════════╝
```

<!-- column: 1 -->

```
Source: boot-repair
Section: utils
Priority: optional
Maintainer: Pardus Ekibi
Build-Depends:
  debhelper-compat (= 13),
  dh-python

Package: boot-repair
Architecture: all
Depends: python3, grub-common,
  ${misc:Depends}
Recommends: os-prober
Description: Pardus için
 önyükleme onarım aracı
```

<!-- reset_layout -->

<!-- pause -->

| Alan | Anlamı |
|------|--------|
| `Source` | Kaynak paketin adı |
| `Package` | İkili paketin adı |
| `Version` | Sürüm (changelog'dan alınır) |
| `Depends` | Çalışması için **zorunlu** paketler |
| `Recommends` | Tavsiye edilen (zorunlu olmayan) paketler |

<!-- pause -->

> `Depends` → `dpkg` okur ama **çözemez**
> `APT` buraya bakarak eksikleri **otomatik indirir**

<!-- end_slide -->

## `debian/rules` — Paket Nasıl Pişer?

```
┌─────────────────────────────────────┐
│         DERLEME TARİFİ              │
│  ┌───────────────────────────────┐  │
│  │  #!/usr/bin/make -f           │  │
│  │                               │  │
│  │  %:                           │  │
│  │      dh $@                    │  │
│  └───────────────────────────────┘  │
│    Sadece 2 satır = tam otomasyon   │
└─────────────────────────────────────┘
```

<!-- pause -->

- `dh $@` → `debhelper`'in **sihirli komutu**
<!-- pause -->
- Gelen hedefe göre şu zinciri otomatik çalıştırır:

```
dh_auto_configure
    └──► dh_auto_build
            └──► dh_auto_test
                    └──► dh_auto_install
                            └──► dh_install ...
```

<!-- pause -->

**Override ile özelleştirme:**
```makefile
%:
	dh $@

override_dh_auto_install:
	python3 setup.py install --root=debian/boot-repair
```

> `override_` ön ekiyle herhangi bir adımı **ezebilirsiniz**

<!-- end_slide -->

## `changelog` ve `copyright` — Zorunlu Kayıtlar

<!-- column_layout: [1, 1] -->

<!-- column: 0 -->

### `debian/changelog`

```
boot-repair (1.2.3-pardus1)
  stable; urgency=medium

  * GRUB için yeni tema desteği
    eklendi.
  * Pardus 23 uyumluluğu
    sağlandı.

 -- Ahmet Yılmaz
    <ahmet@pardus.org.tr>
    Cts, 15 Mar 2025 14:30 +0300
```

<!-- pause -->

- `dch` komutuyla düzenlenir
- Sürüm numarası buradan okunur
- Hedef dağıtım buradan belirlenir

<!-- column: 1 -->

### `debian/copyright`

```
Format: https://www.debian.org/
  doc/packaging-manuals/
  copyright-format/1.0/

Upstream-Name: boot-repair
Source: https://git.pardus.org.tr

Files: *
Copyright: 2025 Pardus Ekibi
License: GPL-3+
```

<!-- pause -->

- Lisans ve telif bilgisi
- Debian Politikası gereği **zorunlu**
- **DEP-5** formatında yazılır

<!-- reset_layout -->

<!-- pause -->

> `dch -i` → yeni giriş aç · `dch -r` → yayına hazır işaretle

<!-- end_slide -->

## Dosya Yerleştirme Talimatları

```
┌──────────────────────────────────────────────────────────────┐
│                  debian/ YERLEŞTİRME DOSYALARI              │
├────────────────────┬──────────────────┬──────────────────────┤
│   debian/install   │   debian/docs    │    debian/dirs       │
├────────────────────┼──────────────────┼──────────────────────┤
│ Kaynak → Hedef     │ Dökümantasyon    │ Boş dizin oluşturma  │
│ eşlemesi           │ dosyaları        │                      │
├────────────────────┼──────────────────┼──────────────────────┤
│ boot-repair.py     │ README.md        │ var/log/             │
│   usr/bin/         │ CHANGELOG        │   boot-repair/       │
│ boot-repair.conf   │                  │ etc/                 │
│   etc/             │                  │   boot-repair/       │
└────────────────────┴──────────────────┴──────────────────────┘
```

<!-- pause -->

- **`debian/install`** → En sık kullanılan; kaynak dosyayı hedef yola eşler
<!-- pause -->
- **`debian/docs`** → `/usr/share/doc/` altına eklenecek belgeler
<!-- pause -->
- **`debian/dirs`** → Oluşturulacak boş dizinler

<!-- pause -->

> **DİKKAT:** `debian/install` yoksa `dh_install` hiçbir şey yapmaz
> Paketiniz **boş** çıkar!

<!-- end_slide -->

## Sürdürücü Betikleri (Maintainer Scripts)

```
  KURULUM SÜRECİ                        KALDIRMA SÜRECİ
  ═══════════════                        ═══════════════

  ┌─────────┐    ┌──────────┐            ┌────────┐    ┌─────────┐
  │ preinst │───►│ postinst │            │ prerm  │───►│ postrm  │
  └─────────┘    └──────────┘            └────────┘    └─────────┘
       │              │                       │             │
       ▼              ▼                       ▼             ▼
   Dosyalar       Dosyalar                Dosyalar      Dosyalar
   yazılmadan     yazıldıktan             silinmeden    silindikten
   HEMEN ÖNCE     HEMEN SONRA             HEMEN ÖNCE    HEMEN SONRA
```

<!-- pause -->

- **`preinst`** → Kurulumdan **önce** çalışır
<!-- pause -->
- **`postinst`** → Kurulumdan **sonra** çalışır *(en sık kullanılan)*
<!-- pause -->
- **`prerm`** → Kaldırmadan **önce** çalışır
<!-- pause -->
- **`postrm`** → Kaldırmadan **sonra** çalışır

<!-- pause -->

> Bu betikler **root** yetkisiyle çalışır — dikkatli yazılmalıdır!

<!-- end_slide -->

## Betikler Gerçekte Ne Yapar?

<!-- column_layout: [1, 1] -->

<!-- column: 0 -->

### `postinst` (servis başlatma)
```bash
#!/bin/sh
set -e
if [ "$1" = "configure" ]; then
    # Servisi etkinleştir ve başlat
    systemctl enable \
      boot-repair.service
    systemctl start \
      boot-repair.service || true
fi
#DEBHELPER#
```

<!-- column: 1 -->

### `postrm` (temizlik)
```bash
#!/bin/sh
set -e
if [ "$1" = "purge" ]; then
    # Konfigürasyonları temizle
    rm -rf /etc/boot-repair/
fi
#DEBHELPER#
```

<!-- reset_layout -->

<!-- pause -->

```
┌──────────────────────────────────────────────────┐
│  #DEBHELPER# işareti nedir?                      │
│                                                  │
│  debhelper bu işareti görür ve kendi otomatik     │
│  kodlarını buraya ekler. Elinizle SİLMEYİN!      │
└──────────────────────────────────────────────────┘
```

<!-- pause -->

> `$1` parametresi: `configure` | `remove` | `purge`
> `set -e` → hata olursa betik durur, bozuk kurulum önlenir

<!-- end_slide -->

## Pardus Boot Repair — Proje Yapısı

<!-- jump_to_middle -->

```
boot-repair/
│
├── boot-repair.py          ← Ana uygulama betiği
├── boot-repair.conf        ← Konfigürasyon dosyası
├── README.md               ← Proje dokümantasyonu
│
└── debian/                 ← PAKETLEME DİZİNİ
    ├── control             ← Kimlik kartı
    ├── rules               ← Derleme tarifi
    ├── changelog           ← Sürüm geçmişi
    ├── copyright           ← Lisans bilgisi
    ├── compat              ← debhelper seviyesi
    ├── install             ← Dosya yerleştirme
    └── postinst            ← Kurulum sonrası betik
```

<!-- end_slide -->

## Pardus Boot Repair — Dosya İçerikleri

<!-- column_layout: [1, 1] -->

<!-- column: 0 -->

### `control`
```
Package: boot-repair
Depends: python3, grub-common
Description: Pardus için
 önyükleme onarım aracı
```

### `rules`
```makefile
%:
	dh $@
```
> Sadece 2 satır — tam otomatik!

<!-- column: 1 -->

### `install`
```
boot-repair.py  usr/bin/
boot-repair.conf  etc/
```

### `postinst`
```bash
systemctl enable \
  boot-repair.service
```
> Kurulumdan sonra servis başlatılıyor

<!-- reset_layout -->

<!-- pause -->

```
 control ──► Kim?    ──► "boot-repair, python3'e bağlı"
 rules   ──► Nasıl?  ──► "dh $@ ile otomatik derle"
 install ──► Nereye? ──► "betiği /usr/bin, ayarı /etc altına"
 postinst──► Sonra?  ──► "servisi etkinleştir ve başlat"
```

<!-- end_slide -->

## `lintian` — Paket Polisi

```
╔══════════════════════════════════════════════════════════════╗
║  $ lintian paket_1.0_amd64.deb                              ║
║                                                              ║
║  W: boot-repair: binary-without-manpage usr/bin/boot-repair ║
║  I: boot-repair: package-contains-empty-directory            ║
║  E: boot-repair: no-copyright-file                           ║
╚══════════════════════════════════════════════════════════════╝
```

<!-- pause -->

| Kod | Seviye | Anlamı |
|-----|--------|--------|
| **E** | Error | Kesin hata — paket **reddedilir** |
| **W** | Warning | Uyarı — düzeltilmeli |
| **I** | Info | Bilgi — tavsiye niteliğinde |
| **P** | Pedantic | Aşırı titizlik — deneyimliler için |

<!-- pause -->

> Debian'a paket göndermeden önce `lintian` kontrolü **şarttır**
> Hatalar (**E**) varsa paket **kabul edilmez**

<!-- end_slide -->

## Özet: Paket Üretiminin Yapı Taşları

```
     ┌────────────────┐
     │   debhelper     │ ──► Paket üretim fabrikası
     └───────┬────────┘
             │
     ┌───────▼────────┐
     │   debian/       │
     │   ┄┄┄┄┄┄┄┄┄┄┄  │
     │   control       │ ──► Kimlik kartı
     │   rules         │ ──► Derleme tarifi
     │   changelog     │ ──► Değişiklik geçmişi
     │   install       │ ──► Dosya yerleştirme
     │   postinst      │ ──► Kurulum sonrası
     │   ...           │
     └───────┬────────┘
             │
     ┌───────▼────────┐
     │   lintian       │ ──► Kalite kontrolü
     └────────────────┘
```

<!-- pause -->

> "İyi bir paket, sadece **çalışan** değil, kurallara **uyan**,
> denetlenmiş ve **belgelenmiş** pakettir."

<!-- pause -->

Sırada: Tüm bu bilgileri **pratiğe dökme** zamanı!

<!-- end_slide -->

# Bölüm 4
## Uygulama: Sıfırdan Bir DEB Paketi Oluşturma

<!-- jump_to_middle -->

<!-- end_slide -->

## Bu Bölümde Neler Yapacağız?

<!-- pause -->

- Küçük bir uygulama betiği ve konfigürasyon dosyası hazırlayacağız
<!-- pause -->
- `dh_make` ile `debian/` iskeletini kuracağız
<!-- pause -->
- Gerekli dosyaları düzenleyip bir `.deb` paketi üreteceğiz
<!-- pause -->
- Paketi inceleyip test edeceğiz

<!-- pause -->

```
 ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐
 │  Kaynak  │──►│  dh_make │──►│  Düzenle  │──►│  Derle   │
 │  Hazırla │   │  İskelet │   │  & Ayarla │   │  & Test  │
 └──────────┘   └──────────┘   └──────────┘   └──────────┘
```

<!-- end_slide -->

## Gerekli Araçları Kurma ve Ortam Ayarı

```bash
# Gerekli paketleri kuralım
sudo apt update
sudo apt install -y dpkg-dev dh-make devscripts lintian
```

<!-- pause -->

```bash
# Bakımcı bilgilerimizi tanımlayalım
export DEBEMAIL="ahmet@pardus.org.tr"
export DEBFULLNAME="Ahmet Yılmaz"
```

<!-- pause -->

```
┌─────────────────────────────────────────────┐
│  dpkg-dev    → Paket derleme temel araçları   │
│  dh-make     → dh_make komutu                 │
│  devscripts  → dch komutu (changelog düzenle) │
│  lintian     → Kalite kontrol aracı           │
├─────────────────────────────────────────────┤
│  DEBEMAIL    → changelog & control'e        │
│  DEBFULLNAME → otomatik işlenir             │
└─────────────────────────────────────────────┘
```

<!-- end_slide -->

## Küçük Bir Uygulama Hazırlayalım

```bash
# Proje dizinini oluştur
mkdir -p pardus-hello-1.0
cd pardus-hello-1.0
```

<!-- pause -->

```bash
# Uygulama betiğimiz: pardus-hello
cat > pardus-hello << 'EOF'
#!/bin/bash
CONFIG="/etc/pardus-hello.conf"
[ -f "$CONFIG" ] && source "$CONFIG"
echo "Merhaba ${MESAJ:-Dünya}!"
EOF
chmod +x pardus-hello
```

<!-- pause -->

```bash
# Konfigürasyon dosyamız
cat > pardus-hello.conf << 'EOF'
MESAJ="Pardus, Türkiye'nin gözbebeği!"
EOF
```

<!-- pause -->

```
pardus-hello-1.0/
├── pardus-hello       ← Uygulama betiği
└── pardus-hello.conf  ← Konfigürasyon dosyası
```

<!-- end_slide -->

## `dh_make` ile `debian/` İskeletini Oluştur

```bash
# Kaynak arşivini oluştur (dh_make için gerekli)
cd ..
tar -czf pardus-hello-1.0.tar.gz pardus-hello-1.0/
cd pardus-hello-1.0
```

> 💡 **İnce bir Detay:** Başlangıçta bahsettiğimiz deb paketleri tar değil ar arşividir muhabbetini anlayacak kadar bilgiye sahip olduk. Az önce oluşturduğumuz tar dosyası, dh_make toolunun çalışması için bir upstream source tarball'dır. Nihai debian paketini oluştururken dpkg-buildpackage ar archiver'i kullanacaktır yani bizim son deb paketimiz bir ar arşivi olacaktır.
<!-- pause -->

```bash
# dh_make ile debian/ dizinini oluştur
dh_make --single --createorig
```

<!-- pause -->

| Seçenek | Açıklama |
|---------|----------|
| `--single` | Tek bir ikili paket üretilecek |
| `--createorig` | `.orig.tar.gz` arşivi oluşturur |

<!-- pause -->

> Ardından gelen soruya **`s`** (single binary) yanıtı veriyoruz

<!-- end_slide -->

## `debian/` Dizinini Sadeleştirelim

```bash
cd debian
ls
# Çıktı: control  rules  changelog  copyright  compat  ...+ .ex dosyalar
```

<!-- pause -->

```bash
# İhtiyacımız olmayan şablon dosyaları silelim
rm -f *.ex *.EX README.* docs
```

<!-- pause -->

```
┌───────────────────────────────────────────────────┐
│           debian/ İÇİNDE KALANLAR                 │
├──────────────┬────────────────────────────────────┤
│ control      │ ✏️  Düzenleyeceğiz                  │
│ rules        │ ✅ Sadece iki satır (ellemiyoruz)   │
│ changelog    │ ✏️  Bir satır güncelleyeceğiz       │
│ copyright    │ ✏️  Düzenleyeceğiz (isteğe bağlı)  │
│ compat       │ ✅ debhelper seviyesi (ellemiyoruz) │
│ source/format│ ✅ Ellemiyoruz                      │
├──────────────┼────────────────────────────────────┤
│ install      │ 🆕 Elle oluşturacağız               │
│ postinst     │ 🆕 Elle oluşturacağız               │
└──────────────┴────────────────────────────────────┘
```

<!-- pause -->

> ⚠️ `dh_make` her dosyayı oluşturmaz! `install` ve `postinst`
> dosyalarını **elle yaratmamız** gerekecek.

<!-- end_slide -->


# ✏️ debian/control: Paket Kimliğini Yazalım

`dh_make` şablonunu düzenliyoruz:

<!-- column_layout: [1, 1] -->

<!-- column: 0 -->

### Önce (şablon)

```
Source: pardus-hello
Maintainer: Ahmet Yılmaz
Build-Depends: debhelper-compat (= 13)
Standards-Version: 4.6.0

Package: pardus-hello
Architecture: any
Depends: ${shlibs:Depends},
         ${misc:Depends}
Description: <insert description>
 <insert long description>
```

<!-- column: 1 -->

### Sonra (düzenlenmiş)

```
Source: pardus-hello
Maintainer: Ahmet Yılmaz
Build-Depends: debhelper-compat (= 13)
Standards-Version: 4.6.0

Package: pardus-hello
Architecture: all
Depends: bash, ${misc:Depends}
Description: Pardus hoş geldin betiği
 Bu paket /usr/bin/pardus-hello
 betiği ve /etc altında bir
 konfigürasyon dosyası kurar.
```

<!-- reset_layout -->

<!-- pause -->

**Değişiklikler:**
- `Architecture: all` → betik her mimaride çalışır
- `Depends: bash` → çalışması için bash gerekli
- `Description` alanı dolduruldu

<!-- end_slide -->

# 📋 Yeni Dosyalar Oluşturalım: `install` ve `postinst`

> ⚠️ Bu dosyalar `dh_make` tarafından **oluşturulmaz** — elle yaratıyoruz!

<!-- column_layout: [1, 1] -->

<!-- column: 0 -->

### debian/install 🆕

```
pardus-hello usr/bin/
pardus-hello.conf etc/
```

> Kaynak dosyaları hedef sisteme eşler.
> `dh_install` bu dosyayı okuyup kopyalar.

<!-- column: 1 -->

### debian/postinst 🆕

```bash
#!/bin/sh
set -e
if [ "$1" = "configure" ]; then
    echo "Hoş geldiniz!"
    echo "Pardus-hello kuruldu."
    echo "Config: /etc/pardus-hello.conf"
fi
#DEBHELPER#
```

```bash
chmod +x debian/postinst
```

<!-- reset_layout -->

<!-- pause -->

> ⚠️ `#DEBHELPER#` satırını **silmeyin**!
> `debhelper` kendi kodunu buraya ekler.

<!-- end_slide -->

# 📅 debian/changelog Güncelleme

`dch -r` ile son girişi yayına hazır hale getirebiliriz:

```bash
dch -r
```

<!-- pause -->

Veya doğrudan düzenleyebiliriz:

```
pardus-hello (1.0-1) UNRELEASED; urgency=medium

  * İlk Pardus paketi oluşturuldu.

 -- Ahmet Yılmaz <ahmet@pardus.org.tr>  Prş, 08 May 2025 14:30:00 +0300
```

<!-- pause -->

- **`1.0`** → kaynak sürüm
- **`-1`** → Debian revizyonu
- Pardus'a özel: `1.0-pardus1` gibi kullanılabilir

<!-- end_slide -->

# 🔨 dpkg-buildpackage ile Paket Üretimi

```bash
cd ..    # debian/ dizininden bir üste çıkın
dpkg-buildpackage -us -uc
```

<!-- pause -->

**Seçenekler:**
- `-us` → kaynak paketi imzalama (atlıyoruz)
- `-uc` → `.changes` dosyasını imzalama (atlıyoruz)

<!-- pause -->

**Çıktıda görülecekler:**

```
 dpkg-buildpackage: info: source package pardus-hello
 ...
 dh clean
 dh build
 dh binary
 ...
 dpkg-deb: building package 'pardus-hello' in
   '../pardus-hello_1.0-1_all.deb'    ← 🎉 İşte paketimiz!
```

<!-- pause -->

> `dh` komutu sırasıyla tüm `dh_*` adımlarını çalıştırdı.
> `rules` dosyasına elle bir şey eklemedik — **debhelper her şeyi otomatik yaptı!**

<!-- end_slide -->

# 🔍 Paketi İnceleyelim

<!-- column_layout: [1, 1] -->

<!-- column: 0 -->

### İçerik Listesi

```bash
dpkg -c ../pardus-hello_1.0-1_all.deb
```

```
./usr/
./usr/bin/
./usr/bin/pardus-hello      ✅
./etc/
./etc/pardus-hello.conf     ✅
```

<!-- column: 1 -->

### Meta Veriler

```bash
dpkg -I ../pardus-hello_1.0-1_all.deb
```

```
 Package: pardus-hello
 Version: 1.0-1
 Architecture: all
 Depends: bash
 Description: Pardus için
  hoş geldin betiği
```

<!-- reset_layout -->

<!-- pause -->

> Her şey tam istediğimiz gibi:
> betik → `/usr/bin`, konfigürasyon → `/etc`

<!-- end_slide -->

# ✅ lintian: Paket Polisinden Geçelim

```bash
lintian ../pardus-hello_1.0-1_all.deb
```

<!-- pause -->

**Olası çıktı:**

```
W: pardus-hello: binary-without-manpage usr/bin/pardus-hello
I: pardus-hello: no-upstream-changelog
P: pardus-hello: ...
```

<!-- pause -->

| Kod | Anlamı | Durum |
|-----|--------|-------|
| **E** (Error) | Politika ihlali — paket reddedilir | ❌ Yok (iyi!) |
| **W** (Warning) | Olası sorun — düzeltilmeli | ⚠️ Man sayfası eksik |
| **I** (Info) | Bilgi — zorunlu değil | ℹ️ Changelog eksik |
| **P** (Pedantic) | Aşırı titizlik | 🔬 Opsiyonel |

<!-- pause -->

> Hata (E) çıkmaması sevindirici!
> Gerçek bir depoya koymadan önce tüm **W**'leri gidermek iyi pratiktir.

<!-- end_slide -->

# 🚀 Paketi Kurup Test Edelim

```bash
sudo dpkg -i ../pardus-hello_1.0-1_all.deb
```

<!-- pause -->

**`postinst` mesajı:**

```
Hoş geldiniz! Pardus-hello kuruldu.
Konfigürasyon: /etc/pardus-hello.conf
```

<!-- pause -->

**Betiği çalıştıralım:**

```bash
$ /usr/bin/pardus-hello
Merhaba Pardus, Türkiye'nin gözbebeği!    ← 🎉
```

<!-- pause -->

**Konfigürasyonu kontrol edelim:**

```bash
$ cat /etc/pardus-hello.conf
MESAJ="Pardus, Türkiye'nin gözbebeği!"
```

> Paketimiz başarıyla kuruldu ve çalışıyor! ✅

<!-- end_slide -->

# 🧽 Sistemi Eski Haline Döndürelim

<!-- column_layout: [1, 1] -->

<!-- column: 0 -->

### Kaldırma (config kalır)

```bash
sudo dpkg -r pardus-hello
```

- Paket kaldırılır
- `/etc/pardus-hello.conf` **kalır**
- Kullanıcı tercihleri korunur

<!-- column: 1 -->

### Tam Silme (purge)

```bash
sudo dpkg -P pardus-hello
```

- Paket kaldırılır
- Konfigürasyon dosyaları da **silinir**
- `postrm` betiği `purge` ile çağrılır

<!-- reset_layout -->

<!-- pause -->

> `apt purge` komutu da aynı işlemi yapar.
> `postrm` betiği `purge` parametresiyle çağrılır.

<!-- end_slide -->

# Ne Yaptık? – Demo Özeti

Sıfırdan bir `.deb` paketi oluşturduk! 🎉

<!-- pause -->

1. ✅ Araçları kurduk (`dpkg-dev`, `dh-make`, `lintian`)

<!-- pause -->

2. ✅ Basit bir betik ve konfigürasyon dosyası hazırladık

<!-- pause -->

3. ✅ `dh_make` ile `debian/` iskeletini oluşturduk

<!-- pause -->

4. ✅ `debian/control`, `install`, `postinst` dosyalarını düzenledik

<!-- pause -->

5. ✅ `dpkg-buildpackage` ile `.deb` paketini ürettik

<!-- pause -->

6. ✅ `lintian` ile kalite kontrolünden geçirdik

<!-- pause -->

7. ✅ `dpkg -i` ile kurup test ettik

<!-- pause -->

> 🏆 **Artık siz de bir paket bakımcısı olarak Pardus'a katkıda bulunabilirsiniz!**

<!-- end_slide -->

# Bugün Neler Öğrendik?

<!-- column_layout: [1, 1] -->

<!-- column: 0 -->

### Paket Yönetim Ekosistemi

```
  Kullanıcı
     │
     ├── apt        (modern)
     ├── apt-get    (klasik)
     └── aptitude   (etkileşimli)
            │
            ▼
         libapt     (çözümleyici)
            │
            ▼
          dpkg       (paket motoru)
            │
            ▼
       Linux Sistemi
```

<!-- column: 1 -->

### Paket Üretim Hattı

```
  Kaynak Kod
     │
     ▼
  debhelper
     │
     ▼
  debian/ dizini
     │
     ▼
  .deb paketi
     │
     ▼
  dpkg → Sistem ✅
```

<!-- reset_layout -->

<!-- pause -->

> 🎯 **Paket yönetimi, özgür yazılımın bel kemiğidir.**
> Bir sonraki Pardus sürümünde **sizin paketiniz** de olabilir!

<!-- end_slide -->

<!-- jump_to_middle -->

# 🙏 Teşekkürler!

## Sorularınız?

> *"İyi bir paket, sadece çalışan değil,
> kurallara uyan, denetlenmiş ve belgelenmiş pakettir."*

<!-- end_slide -->

