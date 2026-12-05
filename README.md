<div align="center">

# 🔬 Mikroskop Görüntülerinde Hücre Sayımı

**Periferik kan yayması görüntülerinde alyuvar, akyuvar ve trombositlerin klasik görüntü işleme ile bölütlenip sayılması ve Cellpose ile karşılaştırılması**

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-classic%20CV-5C3EE8?logo=opencv&logoColor=white)
![Cellpose](https://img.shields.io/badge/AI-Cellpose-FF7F0E)
![Dataset](https://img.shields.io/badge/Dataset-BCCD%20(MIT)-2ea44f)
![Ders](https://img.shields.io/badge/Ders-G%C3%B6r%C3%BCnt%C3%BC%20%C4%B0%C5%9Fleme%20%C2%B7%20Konu%205-8E3B8A)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Sena-Demirci/Hucre-Sayimi-Goruntu-Isleme-Grup15/blob/main/ImageProcessing_HucreSayimi.ipynb)

</div>

<p align="center"><img src="ornekler_M2.png" width="95%" alt="M2 yöntemi: hücre merkezleri ve referans kutuları"></p>
<p align="center"><sub>M2 (Otsu + Watershed) çıktısı: beyaz kutu = referans · nokta = tahmin (🔴 alyuvar · 🔵 akyuvar · 🟢 trombosit)</sub></p>

---

## 📌 Proje özeti

| | |
|---|---|
| **Girdi** | RGB kan yayması görüntüsü (Giemsa/Wright boyalı, 640×480) |
| **Çıktı** | Hücre başına merkez, alan, çap, sınıf · görüntü başına RBC / WBC / trombosit sayısı · numaralı görselleştirme · CSV raporu |
| **Amaç** | 5 klasik yöntemi **aynı test görüntülerinde** karşılaştırmak ve 2 yapay zekâ (Cellpose) varyantıyla kıyaslamak |
| **Veri** | [BCCD Dataset](https://github.com/Shenggan/BCCD_Dataset) (MIT) · 364 görüntü · eğitim 205 / doğrulama 87 / test 72 |

## 🧭 Yöntem hattı

```mermaid
flowchart LR
    A[🖼️ RGB görüntü] --> B["<b>Modül 1</b><br/>Ön işleme<br/>Filtre · Black Top-Hat · S kanalı"]
    B --> C["<b>Modül 2</b><br/>Eşikleme + morfoloji<br/>Otsu · Adaptif · K-means"]
    C --> D["<b>Modül 3</b><br/>CCA + watershed<br/>Sınıflama (0,2:1:2 + çekirdek)"]
    D --> E["<b>Modül 4</b><br/>Raporlama<br/>CSV · grafik · numaralı görsel"]
```

<p align="center"><img src="modul_adimlari.png" width="95%" alt="Modül adımları"></p>
<p align="center"><sub>Bir görüntü üzerinde adım adım: orijinal → S kanalı → Black Top-Hat → eşikleme → morfoloji → CCA ve ayrıştırma → akyuvar çekirdek denetimi</sub></p>

### Karşılaştırılan yöntemler

| Kod | Yöntem | Tür |
|:--:|---|:--:|
| M1 | Otsu | 🟣 Klasik |
| M2 | Otsu + Watershed | 🟣 Klasik |
| M3 | Adaptif eşik | 🟣 Klasik |
| M4 | Adaptif + Watershed | 🟣 Klasik |
| M5 | K-means + Watershed | 🟣 Klasik |
| M6 | Cellpose (önceden eğitilmiş) | 🟠 Yapay zekâ |
| M7 | Cellpose + klasik süzgeç (hibrit) | 🟠 Yapay zekâ |

Parametreler **Taguchi L9** ile (81 yerine 9 deney) yalnızca eğitim bölümünde ayarlandı; yöntem seçimi doğrulamada, nihai karşılaştırma testte yapıldı.

## 📊 Sonuçlar (test bölümü, 72 görüntü)

| Yöntem | MAE_ort ↓ | F1_ALL ↑ | Dice ↑ | Yanlılık | sn/görüntü |
|---|:--:|:--:|:--:|:--:|:--:|
| 🥇 **M2 Otsu + Watershed** | **1,833** | 0,580 | 0,620 | +0,36 | 0,038 |
| M5 K-means + Watershed | 1,852 | 0,583 | 0,661 | +0,31 | 0,080 |
| M4 Adaptif + Watershed | 1,898 | 0,623 | 0,644 | +3,19 | 0,055 |
| M3 Adaptif | 1,931 | 0,559 | 0,622 | +1,21 | 0,030 |
| M1 Otsu | 2,000 | 0,519 | 0,620 | −2,72 | 0,029 |
| M7 Cellpose + klasik süzgeç | 2,986 | 0,643 | 0,637 | +7,40 | 3,815 |
| M6 Cellpose | 3,028 | 0,648 | 0,640 | +7,67 | 3,832 |

<p align="center"><img src="karsilastirma_grafik.png" width="95%" alt="Yöntem karşılaştırma grafiği"></p>
<p align="center"><sub>Yöntemlerin sınıf bazlı sayım hatası (MAE) ve tespit başarısı (F1)</sub></p>

### 🎯 Gerçek ve tahmin edilen sayı (M2, test)

<p align="center"><img src="gercek_vs_tahmin.png" width="95%" alt="Gerçek ve tahmin sayı dağılımı"></p>
<p align="center"><sub>Noktalar kesikli çizgiye ne kadar yakınsa sayım o kadar doğru. Akyuvar neredeyse mükemmel; alyuvar dağınık (eksik etiketler, yapışık hücreler); trombosit zayıf.</sub></p>

### 🔑 Öne çıkanlar

- ✅ **M2** karar kuralına (en düşük MAE_ort) göre en iyi yöntem, ama klasik yöntemler arasındaki fark **istatistiksel olarak anlamlı değil** (Wilcoxon p = 0,196–0,925).
- 🧬 **Çekirdek boyası denetimi** akyuvar F1'ini **0,374 → 0,966**'ya çıkardı.
- 🎛️ **Taguchi ayarı** doğrulamada tüm yöntemlerde MAE_ort'u %21–35 düşürdü.
- 🤖 **Cellpose** en yüksek F1'i (0,648) verdi ama görüntü başına 7–8 fazla hücre saydı (p < 0,001) ve ~100 kat yavaş.
- ⚠️ **Trombosit** tespiti zayıf (F1 ≈ 0,08).

## 🖼️ Örnek çıktılar

<p align="center"><img src="ornekler_M2.png" width="95%" alt="Başarılı ve başarısız örnekler"></p>
<p align="center"><sub>Üst sıra: sayının tuttuğu örnekler (00319, 00407, 00137) · Alt sıra: başarısız örnekler (00303, 00375, 00327)</sub></p>

> Beyaz kutu: referans · nokta: tahmin (🔴 alyuvar, 🔵 akyuvar, 🟢 trombosit).
> "Başarılı" = toplam sayı tuttu. Başarısız örneklerin çoğunda hata yöntemden değil, BCCD'deki **eksik alyuvar etiketlerinden** gelir.

## 🚀 Çalıştırma (Google Colab, ücretsiz)

1. `ImageProcessing_HucreSayimi.ipynb` dosyasını Colab'a yükleyin (ya da yukarıdaki **Open in Colab** rozetini kullanın).
2. Veriyi hazırlayın: [BCCD_Dataset](https://github.com/Shenggan/BCCD_Dataset) `.zip` dosyasını Colab'ın *Dosyalar* paneline yükleyin ve bölüm 3'te `USE_DRIVE = False` yapın (ya da `BCCD` klasörünü `MyDrive/GoruntuIsleme/BCCD/` altına koyup `USE_DRIVE = True` bırakın).
3. **Çalışma zamanı → Tümünü çalıştır.** GPU gerekmez; T4 GPU Cellpose bölümünü hızlandırır.
4. Çıktılar `cikti/` klasörüne yazılır.

> 💡 Cellpose kurulumu takılırsa ilk hücrede `USE_CELLPOSE = False` yapın; M1–M5 etkilenmez.

## 📁 Depo yapısı

```text
├── README.md
├── ImageProcessing_HucreSayimi.ipynb   # Tüm kod ve kayıtlı çıktılar
├── yontem_karsilastirma.csv            # Yöntem karşılaştırma tablosu
├── hucre_raporu_M2.csv                 # Her hücre: merkez, alan, çap, sınıf
├── goruntu_ozeti_M2.csv                # Görüntü başına sayımlar
├── taguchi_sonuclari.json              # Taguchi L9 sonuçları
├── parametreler.json                   # Seçilen parametreler
├── modul_adimlari.png                  # Modül adımları
├── karsilastirma_grafik.png            # Yöntem karşılaştırma grafiği
├── ornekler_M2.png                     # Başarılı / başarısız örnekler
└── gercek_vs_tahmin.png                # Gerçek-tahmin dağılımı
```

## 🔄 Literatür planından sapmalar

| Planda | Uygulamada ve nedeni |
|---|---|
| Watershed kapısı: Alan **ve** Solidity > 0,7 | Yalnız alan. Yapışık kümelerin solidity'si düşüktü (doğrulama MAE_ort 2,195 → 1,958) |
| Akyuvar yalnızca çapla | Çekirdek boyası denetimiyle (F1 0,374 → 0,966) |
| Sabit minimum nesne alanı | Taguchi ile ayarlandı (800 px) |
| BCCD + Cell Segmentation | Yalnız BCCD (zaman kısıtı) |
| Birkaç YZ algoritması | Cellpose (M6) + hibrit (M7) |

## 👥 Ekip ve katkılar

| Üye | Bölüm | Çıktı |
|---|---|---|
| **Beyzanur Altuntaş** | Modül 1: ön işleme ve ablasyon | `modul_adimlari.png` |
| **Merve Nur Bakır** | Modül 2: eşikleme, morfoloji, Taguchi | `taguchi_sonuclari.json` |
| **Muhammet Ali Güvenç** | Modül 3: CCA, watershed, sınıflama, Cellpose | çap oranı ve sınıflama tabloları |
| **Sena Demirci** | Modül 4: raporlama, değerlendirme, örnek analizi | `hucre_raporu_M2.csv`, `yontem_karsilastirma.csv` |

## ⚠️ Sınırlılıklar

Tek veri kümesi ve 72 test görüntüsü · BCCD'de alyuvar etiketleri sık eksik · referans yalnızca kutu olduğundan Dice/IoU yaklaşık · trombosit tespiti zayıf · Cellpose ince ayar yapılmadan ve CPU'da çalıştırıldı.

## 📚 Kaynaklar

Ghane vd. 2017 · Miao & Xiao 2018 · Schmidt vd. 2018 (StarDist) · Stringer vd. 2021 (Cellpose) · Lin vd. 2022 · Chen, Tsai & Ho 2022 · Gan, Li & Wang 2025. Tam künye: `rapor/Literatur_Arastirmasi_ve_Yontem_Plani.docx`.

**Veri:** [BCCD Dataset](https://github.com/Shenggan/BCCD_Dataset) (Shenggan), MIT lisansı.
