<div align="center">

<br />

<img src="assets/aluma-logo.png" alt="Aluma" width="160" />

<h1>Aluma</h1>

**Windows için yerel Flutter & Rust (`libmpv`) ile geliştirilmiş film, dizi, anime ve canlı spor medya oynatıcısı.**<br />
Tek kurulumla 4K/MKV oynatma, akıllı hız & kalite seçimi, Türkçe dublaj/altyazı ve canlı spor yayınları.

<br />

[![Son Sürüm](https://img.shields.io/github/v/release/bugrahh/aluma-updates?label=Son%20S%C3%BCr%C3%BCm&style=flat-square&color=111318&labelColor=232734)](https://github.com/bugrahh/aluma-updates/releases/latest)
[![Windows](https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-0078D4?style=flat-square&logo=windows&logoColor=white)](https://github.com/bugrahh/aluma-updates/releases/latest)
[![Mimari](https://img.shields.io/badge/Flutter%20%2B%20Rust-libmpv-24292F?style=flat-square&logo=rust&logoColor=white)](#performans-kar%C5%9F%C4%B1la%C5%9Ft%C4%B1rmas%C4%B1)
[![İmza](https://img.shields.io/badge/G%C3%BCncelleme-Ed25519%20%C4%B0mzal%C4%B1-16A34A?style=flat-square)](#otomatik-g%C3%BCncelleme)
[![Kapalı Kaynak](https://img.shields.io/badge/Da%C4%9F%C4%B1t%C4%B1m-Kapal%C4%B1%20Kaynak-444954?style=flat-square)](#lisans-ve-da%C4%9F%C4%B1t%C4%B1m)

<br />

[Aluma'yı İndir](#alumay%C4%B1-i%C3%87ndir) · [Aluma 5.0.0 Yenilikleri](#aluma-500-yenilikleri) · [Performans](#performans-kar%C5%9F%C4%B1la%C5%9Ft%C4%B1rmas%C4%B1) · [Otomatik Güncelleme](#otomatik-g%C3%BCncelleme) · [Lisans](#lisans-ve-da%C4%9F%C4%B1t%C4%B1m)

</div>

<br />

---

## Aluma'yı İndir

En güncel resmi ve **Ed25519 imzalı** kurulum paketini [Releases](https://github.com/bugrahh/aluma-updates/releases/latest) üzerinden doğrudan indirebilirsin:

| Platform | Paket | Açıklama | İndirme |
| :--- | :--- | :--- | :---: |
| **Windows 10 / 11 (64-bit)** | `Aluma-Kurulum.exe` | Yerel Flutter + Rust + `libmpv` kurulum paketi (arka planda imzalı otomatik güncelleme destekli) | [**İndir (v5.0.0)**](https://github.com/bugrahh/aluma-updates/releases/latest/download/Aluma-Kurulum.exe) |
| **Android** | *Yakında* | Aluma 5 çekirdeğine uyarlanmış yeni Android sürümü geliştirme aşamasında | — |

> **Veri Notu:** Aluma 5.0.0 sıfırdan yazılmıştır; eski `v4.x` sürümünün profilleri ve izleme geçmişi taşınmaz ancak bilgisayarındaki eski dosyalar olduğu gibi korunur.

---

## Aluma 5.0.0 Yenilikleri

- **Yerel Windows Penceresi:** Tarayıcı bağımlılığı kaldırıldı; Aluma artık kendi penceresinde çalışan yerel bir Flutter + Rust uygulaması.
- **Yeni `libmpv` Oynatıcı:** MKV dahil tarayıcıların desteklemediği biçimleri donanım hızlandırmasıyla oynatır. Hep üstte duran küçük pencere (mini oynatıcı), uyku zamanlayıcısı ve klavye kısayolları eklendi.
- **Akıllı Hız Ölçümü & Kalite Seçimi:** İnternet hızın bulunulan ağa göre ölçülür ve takılmadan akacak en yüksek kalite seçilir; yayın donarsa kalite düşürülür veya yedek kaynağa geçilir.
- **Ses Dili & Gömülü Yabancı Altyazı Denetimi:** Özgün ses dili doğrudan yayının kendisinden okunur; görüntüsüne yabancı altyazı gömülü kopyalar algılanıp geriye alınır, izlerken fark edilirse kaynak otomatik değiştirilir.
- **Çevrimdışı İndirme:** İzleme biletindeki indirme düğmesiyle film ve bölümleri Türkçe altyazısıyla cihazına indirip internetsiz izleyebilirsin.
- **Canlı Altyazı Hizalama:** Altyazıyı o an konuşulan satırı seçerek eşitleyebilirsin; ses, altyazı ve kalite seçimlerin yapım başına hatırlanır.
- **Yenilenen Filtre & Keşif Deneyimi:** Filmler, Diziler ve Animeler için kategori, yıl, sezon, yaş sınırı ve yayın durumu filtre paneli.
- **Yenilenen Sporlar Merkezi:** Günün karşılaşması, canlı yayınlar, program, kanallar ve maç özetleri; açılmayan yayında sıradaki kaynağa otomatik geçiş.
- **Bölüm Bildirimleri, Takvim & Bulut:** İzlediğin/listendeki dizilerin yeni bölümleri haber verilir; Listem'e *Bitirdiklerim* eklendi; Trakt, Simkl ve AniList hesapları profile özel hâle getirildi.
- **Topluluk Depoları & Düzeltmeler:** Topluluk depolarını tek tek kapatıp açabilme; oyuncu fotoğrafları, kişi sayfaları ve benzer yapımlar düzeltildi.

---

## Performans Karşılaştırması

Aynı test eklentileriyle yapılan ölçümler (`v4.6.5` Node.js + Tarayıcı vs `v5.0.0` Rust + Flutter):

| Ölçüm | v4.6.5 (Node.js) | v5.0.0 (Rust) | Fark |
| :--- | :---: | :---: | :---: |
| **Boş eklenti açılışı** | 49 ms | **0,5 ms** | ~98× daha hızlı |
| **HTML ayrıştırma (`cheerio`)** | 179 ms | **47 ms** | ~3,8× daha hızlı |
| **İşlemci yoğun eklenti** | 152 ms | **60 ms** | ~2,5× daha hızlı |
| **8 eklenti aynı anda** | 787 ms | **107 ms** | ~7,4× daha hızlı |
| **Eklenti motoru tepe bellek** | 349 MB | **34 MB** | ~10× daha az RAM |

---

## Sistem Gereksinimleri

| Platform | Gereksinim |
| :--- | :--- |
| **İşletim Sistemi** | Windows 10 veya Windows 11 (64-bit) |
| **Depolama** | Kurulum için ~100 MB boş alan (çevrimdışı indirmeler hariç) |
| **Ağ** | Akış ve otomatik güncelleme denetimi için internet bağlantısı |

---

## Otomatik Güncelleme

Aluma, yeni sürümleri bu depo üzerindeki imzalı `aluma.json` ve `aluma.json.sig` bildirimleriyle otomatik olarak kontrol eder:

- Yeni bir sürüm yayınlandığında **en geç 6 saat içinde** arka planda indirilir (film/dizi izlenirken indirme başlatılmaz).
- İndirilen paket **Ed25519 yayıncı imzası** ve **SHA-256 özeti** doğrulanmadan kurulmaz.
- Doğrulanan güncelleme Aluma kapatıldığında sessizce kurulur; durumunu uygulama içinden **Merkez → Güncellemeler** bölümünden takip edebilirsin.

---

## Lisans ve Dağıtım

Aluma **kapalı kaynaklı (closed-source)** bir uygulamadır. Bu depo yalnızca resmi, imzalı ve sembolleri gizlenmiş kurulum paketlerinin barındırılması ve otomatik güncelleme dağıtımı amacıyla kullanılır; uygulama kaynak kodları bu depoda yer almaz.

- **Yayın ve Dağıtım:** [@bugrahh](https://github.com/bugrahh)
- **Katkıda Bulunan:** [@Renixaus](https://github.com/Renixaus)

<div align="center">
  <sub>© 2026 Aluma · Tüm hakları saklıdır.</sub>
</div>