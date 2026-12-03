---
title: "Dux Shell 2.0 — Wayland masaüstü kabuğu (eski DankMaterialShell)"
slug: "dux-shell"
description: "Quickshell ve Go ile yazılan Wayland masaüstü kabuğu Dux Shell, 2.0 sürümüyle Material 3 Expressive tasarım, pano/dock eklentileri ve widget destekli kilit ekranı getiriyor. Kime uygun?"
date: 2026-10-20T09:00:00+03:00
lastmod: 2026-10-20T09:00:00+03:00
draft: false
categories: ["Uygulama İncelemesi"]
tags: ["linux", "wayland", "masaustu-kabugu", "acik-kaynak"]
platforms: ["Linux"]
developers: ["Dux Labs"]
version: "2.0.0"
license: "MIT"
website: "https://duxlabs.dev"
download_url: "https://github.com/duxlabs-dev/dux-shell/releases/tag/v2.0.0"
issue_number: 43
---

{{< bulten-inceleme
    platform="Linux, yalnızca Wayland"
    lisans="MIT"
    kod="github.com/duxlabs-dev/dux-shell|https://github.com/duxlabs-dev/dux-shell"
    durum="2.0.0"
    kime="niri, Hyprland veya Sway gibi Wayland kompozitörü kullanıp bar, kilit ekranı, bildirim ve başlatıcıyı tek pakette toplayan, temalanabilir bir masaüstü kabuğu isteyen Linux kullanıcıları."
    degerlendirme="Dux Shell 2.0, ayrı araçları tek kabukta toplamak isteyen Wayland kullanıcıları için kapsamlı bir paket; ancak yepyeni bir uygulama değil, yeniden markalanmış bir projenin büyük sürümü. Eski Dank kimliklerinden geçiş yapacaklar paket ve masaüstü dosyası değişikliklerini önce test etmeli."
    kaynak="It's FOSS|https://itsfoss.com/news/dank-linux-dux-labs-rebrand/; GitHub v2.0.0 sürüm notları|https://github.com/duxlabs-dev/dux-shell/releases/tag/v2.0.0; Kaynak kodu|https://github.com/duxlabs-dev/dux-shell; Dux Labs v2.0 duyurusu|https://duxlabs.dev/blog/v2-0-release" >}}

{{< bulten-giris >}}
DankMaterialShell, Dank Linux'un Dux Labs olarak yeniden markalanmasıyla Dux Shell adını aldı; 2.0 sürümü v2.0.0 ve "Heisenberg" kod adıyla yayımlandı. Quickshell ve Go ile yazılan kabuk, waybar, swaylock, mako ve fuzzel gibi araçların işlevlerini tek pakette toplamayı hedefliyor. Sürümle birlikte Material 3 Expressive yeniden tasarımı, pano/dock eklentileri, widget kabul eden kilit ekranı, Dux Dot ve bağımsız Dux Files dosya yöneticisi geldi.
{{< /bulten-giris >}}

{{< bulten-artilar >}}
- MIT lisanslı ve kaynak kodu GitHub'da; Quickshell ve Go ile yazılıyor.
- Bar, kilit ekranı, bildirimler, başlatıcı ve kontrol merkezini tek pakette topluyor; ayrı araç kurma ihtiyacını azaltıyor.
- Material 3 Expressive yeniden tasarımı, pano/dock eklentileri, widget kabul eden kilit ekranı, Dux Dot ve Dux Files 2.0 ile birlikte geliyor.
- Duvar kâğıdına göre GTK/Qt/terminal teması ve eklenti sistemi sunuyor; niri, Hyprland, Sway, MangoWC ve labwc destekleniyor.
{{< /bulten-artilar >}}

{{< bulten-eksiler >}}
- Yalnızca Wayland'da çalışıyor; Wayland dışı bir oturumda kullanılamıyor.
- Yeniden adlandırma nedeniyle eski Dank depo, paket ve uygulama kimlikleri değişti; masaüstü dosyaları ve ikonlar artık dev.duxlabs.shell kimliğini kullanıyor, pencere kuralları etkilenebilir.
- Derlemek için Go 1.27.1 veya üzeri gerekiyor.
- Haberde teknik ayrıntı ve sistem gereksinimleri sınırlı; günlük kullanım öncesi test önerilir.
{{< /bulten-eksiler >}}
{{< /bulten-inceleme >}}
