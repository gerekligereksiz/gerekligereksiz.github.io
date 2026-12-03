---
title: "KeePassXC 2.8: Wayland'de otomatik yazma, Qt6 ve uzak veritabanı desteği"
slug: "keepassxc"
description: "Açık kaynak parola yöneticisi KeePassXC 2.8.0, arayüzü Qt6'ya taşıdı ve XDG Desktop Portal üzerinden Wayland'de Auto-Type ile Polkit tabanlı parmak izi…"
date: 2026-10-22T09:00:00+03:00
lastmod: 2026-10-22T09:00:00+03:00
draft: false
categories: ["Uygulama İncelemesi"]
tags: ["parola-yoneticisi", "acik-kaynak", "qt6", "wayland"]
platforms: ["Linux", "Windows", "macOS"]
developers: ["KeePassXC Team"]
version: "2.8.0"
license: "GPL-2.0 veya GPL-3.0"
website: ""
download_url: "https://github.com/keepassxreboot/keepassxc/releases/tag/2.8.0"
issue_number: 43
---

{{< bulten-inceleme platform="Linux, Windows, macOS"
    lisans="GPL-2.0 veya GPL-3.0"
    kod="github.com/keepassxreboot/keepassxc|https://github.com/keepassxreboot/keepassxc"
    kime="Wayland masaüstünde yerel, kendi kontrolünde parola yöneticisi arayan Linux ve Windows kullanıcıları."
    degerlendirme="2.8.0, Qt6 geçişi ve Wayland'de Auto-Type desteğiyle KeePassXC'yi Linux masaüstünde yerel parola yöneticisi arayanlar için daha kullanışlı hale getiriyor. Auto-Type'ın XDG Remote Desktop portalına bağımlılığı ve deneysel AArch64 AppImage dikkat edilmesi gereken noktalar."
    durum="2.8.0"
    kaynak="KeePassXC GitHub sürümü|https://github.com/keepassxreboot/keepassxc/releases/tag/2.8.0; OMG! Ubuntu|https://www.omgubuntu.co.uk/2026/10/keepassxc-2-8-auto-type-wayland; OMG! Ubuntu Ekim özeti|https://www.omgubuntu.co.uk/2026/11/linux-app-release-roundup-october-2026" >}}

{{< bulten-giris >}}
KeePassXC, parolaları internet bağlantısı gerektirmeyen yerel bir veritabanında tutan, GPL-2.0 veya GPL-3.0 lisanslı açık kaynak bir parola yöneticisi. Linux, Windows ve macOS'ta çalışıyor. Proje ekibi 2.8.0 sürümünü 21 Ekim'de GitHub'da yayımladı; OMG! Ubuntu 22 Ekim akşamı sürümü "uzun zamandır beklenen yeni özellikler" getiren bir güncelleme olarak duyurdu.

Sürümün en görünür değişikliği arayüzün Qt 6'ya taşınması. OMG! Ubuntu'ya göre görünüm ve davranışta köklü bir fark yok, yalnızca yüksek çözünürlüklü ekranlarda biraz daha keskin bir görüntü bekleniyor. Linux tarafında Wayland'de Auto-Type, XDG Desktop Portals üzerinden çalışıyor; Polkit ile Quick Unlock sayesinde parmak izi gibi yöntemlerle ana parola yazmadan kilit açılabiliyor. Sürüm notları, Quick Unlock'ın veritabanının herkese açık meta verisine bir UUID eklediğini ve bu yüzden ilk açılışta veritabanını değiştirilmiş olarak işaretlediğini belirtiyor.

Diğer yenilikler arasında WebDAV ve SFTP gibi uzak konumlardan veritabanı senkronizasyonu ve içe aktarma, yapılandırılabilir klavye kısayolları, RSA, ECDSA ve Ed25519 SSH anahtarı üretimi, Windows için yerel Arm64 derlemeleri ve deneysel AArch64 AppImage yer alıyor. Sürüm ayrıca eski KDB içe aktarıcısı ve tarayıcı eklentisi iletişimiyle ilgili birkaç güvenlik açığını kapatıyor.

Kurulum için resmî site, Ubuntu'da PPA veya Flathub kullanılabilir. Resmî snap paketi tam desteklenmiyor; ekip korumalı biçim isteyenlere Flatpak öneriyor.
{{< /bulten-giris >}}

{{< bulten-artilar >}}
- Wayland'de Auto-Type (XDG Desktop Portals ile)
- Qt6 portu; HiDPI'da daha keskin görünüm
- Polkit ile parmak izi tabanlı hızlı kilit açma (Linux)
- WebDAV/SFTP gibi uzak konumlardan veritabanı desteği
- Yapılandırılabilir klavye kısayolları
{{< /bulten-artilar >}}

{{< bulten-eksiler >}}
- Auto-Type, XDG Remote Desktop portalı yoksa devre dışı kalıyor (forumda bildirildi)
- AArch64 AppImage deneysel
- Resmî snap tam desteklenmiyor; Flatpak öneriliyor
{{< /bulten-eksiler >}}
{{< /bulten-inceleme >}}
