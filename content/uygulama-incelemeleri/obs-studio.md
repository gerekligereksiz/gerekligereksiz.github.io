---
title: "OBS Studio 33.0: eklenti kurulum konumları değişti, Chromium 150'ye çıktı"
slug: "obs-studio"
description: "OBS Studio 33.0, yerleşik ve üçüncü taraf eklentileri ayrı konumlara yerleştiriyor; eski konumdaki eklentiler 34.0'a kadar çalışmaya devam ediyor. Gömülü…"
date: 2026-10-24T09:00:00+03:00
lastmod: 2026-10-24T09:00:00+03:00
draft: false
categories: ["Uygulama İncelemesi"]
tags: ["yayin", "ekran-kaydi", "acik-kaynak"]
platforms: ["Linux", "Windows", "macOS"]
developers: ["OBS Project"]
version: "33.0.0"
license: "GPL-2.0-or-later"
website: "https://obsproject.com"
download_url: "https://github.com/obsproject/obs-studio/releases/tag/33.0.0"
issue_number: 43
---

{{< bulten-inceleme platform="Linux, Windows, macOS"
    lisans="GPL-2.0-or-later"
    kod="github.com/obsproject/obs-studio|https://github.com/obsproject/obs-studio"
    kime="Yayıncılar, ekran kaydı alanlar ve eklenti geliştiricileri."
    degerlendirme="OBS Studio 33.0, eklenti konumlarını ayırması ve gömülü Chromium'u 150'ye çıkarmasıyla bakım odaklı bir güncelleme. Eklenti geliştiricilerinin yeni konumlara hazırlanması ve Ubuntu 24.04 LTS kullanıcılarının PPA'dan 33.0 alamaması dikkat gerektiriyor."
    durum="33.0.0"
    kaynak="OBS Studio GitHub sürümü|https://github.com/obsproject/obs-studio/releases/tag/33.0.0; Phoronix|https://phoronix.com/news/OBS-Studio-33.0; OBS Bilgi Bankası|https://obsproject.com/kb/legacy-plugin-locations" >}}

{{< bulten-giris >}}
OBS Studio, ekran kaydı ve canlı yayın için kullanılan, GPL-2.0-or-later lisanslı açık kaynak bir uygulama; Linux, Windows ve macOS için sunuluyor. OBS Project, 33.0.0 sürümünü 23 Ekim'de GitHub'da yayımladı. Sürüm notlarına göre en büyük teknik değişiklik, tarayıcı kaynakları ve dock'lar için kullanılan CEF çerçevesinin 127'den 150 sürümüne güncellenmesi; geliştiriciler bunu Temmuz 2024 sürümünden Eylül 2026'ya uzanan kapsamlı bir arka plan işi olarak tanımlıyor ve kullanıcılardan tarayıcı kaynaklarındaki yeni sorunları bildirmesini istiyor.

İkinci ana başlık eklenti yükleme sisteminin elden geçirilmesi. Resmî eklentiler artık "core" adlı klasörden yükleniyor, üçüncü taraf eklentiler için yeni bir konum ve klasör yapısı belirlendi. OBS Bilgi Bankası'na göre eski konumlardaki eklentiler çalışmaya devam ediyor ama eklenti yöneticisinde "Legacy" göstergesiyle işaretleniyor; bu destek en az 34.0'a, yani Ağustos 2027 civarına kadar sürecek.

Arayüzde önizlemedeki kaynak yakalama (snapping) iyileştirildi: yeni bir görsel gösterge eklendi ve gizli kaynaklara artık yakalama yapılmıyor. Sayı kutularının davranışı da düzeltildi. Arm64 üzerinde NVENC etkinleştirildi, ses izleme için kısayollar eklendi ve çeşitli çökme hataları giderildi. Öte yandan Ubuntu 24.04 desteği kaldırıldı. Güncelleme özellikle yayıncılar ve eklenti geliştiricileri için önem taşıyor.
{{< /bulten-giris >}}

{{< bulten-artilar >}}
- Önizlemede kenar yakalama göstergeleri
- Gizli kaynaklar artık konumlandırma sırasında seçilmiyor
- Gömülü Chromium 127'den 150'ye güncellendi
- ARM'li NVIDIA dizüstülerde NVENC desteği
{{< /bulten-artilar >}}

{{< bulten-eksiler >}}
- Ubuntu 24.04 LTS desteği düştü; PPA 33.0'ı sunmayacak
- Eklenti konumları değişti; eski konumlar 34.0'da desteklenmeyecek
{{< /bulten-eksiler >}}
{{< /bulten-inceleme >}}
