# 📡 E-Warfare-Nexus: Taktik Spektrum Çözümü (Takım Deposu)

[![Teknofest 2026](https://img.shields.io/badge/Teknofest-2026-blue.svg?style=for-the-badge)](https://teknofest.org)
[![ASELSAN](https://img.shields.io/badge/Yürütücü-ASELSAN-orange.svg?style=for-the-badge)](https://aselsan.com.tr)
[![SDR](https://img.shields.io/badge/Tech-SDR%20%2F%20RF-green.svg?style=for-the-badge)]()
[![AI](https://img.shields.io/badge/Intelligence-AI%20%2F%20ML-purple.svg?style=for-the-badge)]()

![E-Warfare-Nexus Banner](assets/banner.png)

> [!NOTE]
> Bu depo **E-Warfare-Nexus Proje Ekibi** kullanımı için düzenlenmiştir. Geliştirme süreçleri takım içi standartlara uygun yürütülmektedir.

## 🌌 Proje Projeksiyonu
**E-Warfare-Nexus**, 2026 ASELSAN Elektronik Harp Yarışması operasyonları için geliştirilmiş **özel ve gizli** bir sistemdir. Bu ekosistem, otonom sistemlerin (İHA/İDA) elektromanyetik ortamdaki durumsal farkındalığını ve saldırı kabiliyetini maksimize etmek için takıma özel olarak optimize edilmiştir.

---

## 📑 Stratejik İçerik
- [🛠 Taktik Donanım Spesifikasyonu (Hardware Spec)](#-taktik-donanım-spesifikasyonu-hardware-spec)
- [🏗 Vizyon ve Bilişsel Strateji](#-vizyon-ve-bilişsel-strateji)
- [🛰 2026 Yarışma Ekosistemi (Derin Dosya)](#-2026-yarışma-ekosistemi-derin-dosya)
  - [Operasyonel Senaryolar](#operasyonel-senaryolar)
  - [Resmi Puanlama ve Performans Metrikleri](#resmi-puanlama-ve-performans-metrikleri)
- [🧬 Teknik Derinlik (Technical Deep Dive)](#-teknik-derinlik-technical-deep-dive)
  - [Bilişsel SIGINT & AI Modülasyon Tanıma](#bilişsel-sigint--ai-modülasyon-tanıma)
  - [Süper-Çözünürlüklü DoA (MUSIC & ESPRIT)](#süper-çözünürlüklü-doa-music--esprit)
  - [Taktik Drone EW & Remote-ID Protokolleri](#taktik-drone-ew--remote-id-protokolleri)
- [🏗 Sistem Mimarisi ve Veri Akışı](#-sistem-mimarisi-ve-veri-akışı)
- [📂 Modüler Altyapı](#-modüler-altyapı)
- [🚀 Kurulum ve Ar-Ge Başlangıç](#-kurulum-ve-ar-ge-başlangıç)
- [🗺 Stratejik Yol Haritası (v2.0 - 2027)](#-stratejik-yol-haritası-v20---2027)
- [📜 Referanslar ve Veri Setleri](#-referanslar-ve-veri-setleri)
- [🛡 Yasal Uyarı](#-yasal-uyarı)

---

## 🛠 Taktik Donanım Spesifikasyonu (Procurement & Engineering Level)

**E-Warfare-Nexus**, 2026 şartnamesindeki yüksek çözünürlüklü yön kestirimi, otonom AMC ve DRFM görevleri için aşağıdaki profesyonel donanım konfigürasyonunu temel alır. Donanım ekibi için satınalma (procurement) listesi ve detaylı linkler için [Satınalma Kılavuzu](assets/hardware/procurement_guide.md) dosyasına bakınız.

### 1. Yazılım Tanımlı Radyo (SDR) Birimleri
| Birim | Marka / Model | Kritik Parametreler | Görev | Procurement |
| :--- | :--- | :--- | :--- | :--- |
| **Coherent DF Receiver** | **KrakenSDR v2** | 5-Kanal Faz-Uyumlu, USB3.0 | MUSIC DoA & Drone-ID | [Satın Al](https://krakenrf.com/products/krakensdr) |
| **Geniş Bant SIGINT** | **Ettus USRP N321** | 200 MHz BW, LO Sharing | LPI Tespit & Karşı-Hopping | [Teklif Al](https://www.egerate.com/tr/ettus-research) |
| **Yüksek Güçlü EA** | **HackRF One V2** | PortaPack H2 + TCXO | GPS Spoofing & Jamming | [Satın Al](https://www.robotzade.com/urun/hackrf-one-portapack-h2-gelistirme-karti) |

### 2. Anten ve RF Ön-Uç (Front-End) Donanımı
*   **DF Anten Dizini (MUSIC/ESPRIT için)**:
    *   **Marka/Model**: [Aaronia HyperLOG 4060](https://aaronia.com/antennas/directional-log-periodic-antennas/hyperlog-series/) (Log-Periodic).
    *   **Yerleşim**: 5 adet dikey polarizasyonlu dipol anten, **Uniform Circular Array (UCA)** formunda monte edilmelidir.
*   **Geniş Bant İzleme**:
    *   **Marka/Model**: [Diamond Antenna D130J Discone](https://www.dxengineering.com/parts/dmn-d130j).
*   **RF Kablolama (Kritik)**:
    *   **Kablo**: **LMR-400 UltraFlex**. Konnektör: *Amphenol SMA-Male Gold Plated*.
*   **Sinyal Koşullandırma**:
    *   **LNA**: [Mini-Circuits ZX60-P103LN+](https://www.minicircuits.com/WebStore/dashboard.html?model=ZX60-P103LN%2B) (+15dB Gain, ultra-low noise).
    *   **Filtreler**: *Mini-Circuits VBPF Serisi* (2.4 GHz ve 433 MHz).

### 3. İşleme Birimi ve Saha Altyapısı
*   **Nexus Core (AI & DSP)**:
    *   **Modül**: [NVIDIA Jetson AGX Orin 64GB](https://www.nvidia.com/en-us/autonomous-machines/embedded-systems/jetson-agx-orin/).
    *   **Taşıyıcı Board**: [Forecr DSBOX-AGX](https://www.forecr.io/products/dsbox-agx-nvidia-jetson-agx-orin-industrial-box-pc) (Sertifikalı EMI/EMC korumalı).
*   **Veri Depolama**: **Samsung 980 Pro 2TB NVMe M.2 SSD**.
*   **Güç Sistemi**:
    *   **Batarya**: *LiFePO4 24V 40Ah* akıllı batarya paketi.
    *   **Konvertör**: *Vicor DC-DC Buck-Boost*.

---

## 🏗 Vizyon ve Bilişsel Strateji

Modern muharebe sahası artık sadece kinetik vuruşlardan ibaret değildir. E-Warfare-Nexus, ASELSAN'ın **PUHU**, **MİRKET** ve **KORAL** gibi sistemlerinden ilham alarak spektrumu bir "canlı organizma" gibi analiz eder.

> **Mantra**: "Tespit edilemeyeni tespit et, karıştırılamayanı karıştır."

---

## 🛰 2026 Yarışma Ekosistemi (Derin Dosya)

### Operasyonel Senaryolar
*   **1x1 km Aktif Saha**: 1000m x 1000m'lik operasyon alanında drone tabanlı mobil hedeflerin takibi.
*   **Hedef Sinyal Seti**: 
    - FHSS (Frequency Hopping Spread Spectrum) telsiz hatları.
    - LoRa ve FSK tabanlı düşük güçlü geniş alan ağı (LPWAN) sensörleri.
    - Drone-ID (Remote-ID) yayınları (Wi-Fi/Bluetooth tabanlı dijital plaka).
*   **Gürültü ve Karıştırma Altında Çalışma**: AWGN (Additive White Gaussian Noise) ve aktif aktif karıştırma ortamında sinyal çıkarımı.

### Resmi Puanlama ve Performans Metrikleri
`Puan_Total = (KTR * 0.15) + (STV * 0.15) + (Görev_Skoru * 0.70)`

*   **Görev Skoru Kriterleri**:
    - **Algılama Latansı**: Sinyal başladığı andan itibaren <500ms'de tespit (Tam puan).
    - **DoA Doğruluğu**: Hata RMS < 2° (MUSIC Algoritması ile).
    - **JSR Optimizasyonu**: Hedef haberleşmesini kesmek için gereken minimum RF çıkış gücü.

---

## 🧬 Teknik Derinlik (Technical Deep Dive)

### Bilişsel SIGINT & AI Modülasyon Tanıma
Geleneksel enerji tespiti yöntemleri düşük SNR değerlerinde başarısız olur. E-Warfare-Nexus, **DeepSig RadioML 2018.01A** veri setinde eğitilmiş **CNN-ResNet** ve **Transformer** modellerini kullanır.
*   **Otonom Tanıma**: 24 farklı modülasyon tipini (QPSK, 16QAM, BPSK vb.) %90+ doğrulukla sınıflandırır.
*   **Denoising Autoencoders**: Gürültülü sinyalleri AI ile temizleyerek parametre çıkarımını kolaylaştırır.

### Süper-Çözünürlüklü DoA (MUSIC & ESPRIT)
Sinyal yönünü bulmak için sadece genlik farkına bakmak yetersizdir.
*   **MUSIC (Multiple Signal Classification)**: Gürültü ve sinyal alt-uzaylarını ayrıştırarak anten dizinindeki faz farklarından süper-çözünürlüklü yön kestirimi yapar.
*   **ESPRIT**: Rotasyonel değişmezlik özelliği ile MUSIC' lere göre daha hızlı ve düşük hesaplama maliyetli alternatif sunar.
*   **KrakenSDR Entegrasyonu**: 5 kanallı faz-uyumlu (coherent) alıcı seti ile interferometrik ölçüm.

### Taktik Drone EW & Remote-ID Protokolleri
*   **Remote-ID Analizi**: Drone'ların yaydığı dijital plaka verilerini (Seri No, Konum, İrtifa) Wi-Fi/Bluetooth protokolleri üzerinden çözer.
*   **Look-through (Arabakış)**: Jammer aktifken mikrosaniye seviyesinde sessizlik pencereleri açarak spektrumu dinlemeye devam eder.

---

## 🏗 Sistem Mimarisi ve Veri Akışı (v2.0)

```mermaid
graph TD
    subgraph "Saha Katmanı"
        A[Anten Dizini / Array] --> B[SDR Frontend]
    end
    
    subgraph "İşleme Katmanı (DSP)"
        B --> C[IQ Çizelgeleme]
        C --> D[Hızlı Fourier Dönüşümü - FFT]
        D --> E[Bilişsel Sinyal Sınıflandırma]
        E --> F[DoA / Yön Kestirimi]
    end
    
    subgraph "Karar ve Eylem"
        F --> G{Merkezi Karar Birimi}
        G -->|ED Bilgisi| H[HUD / Web UI]
        G -->|ET Kararı| I[Akıllı Karıştırma Ünitesi]
        I --> J[RF Power Amp]
    end
```

---

## 📂 Modüler Altyapı (v2.0)

*   **`nexus_control.py`**: **Ana Kontrol Birimi.** Tüm sistemi senaryo bazlı veya SDR canlı modda yöneten merkezi loop.
*   **`src/ai_engine/`**: 
    - `classifier.py`: Kural tabanlı ve AI hibrit sınıflandırma.
    - `autonomy_manager.py`: Otonom strateji belirleme ve risk analizi.
*   **`src/signal_processing/`**:
    - `doa_estimator.py`: **[YENİ]** MUSIC ve ESPRIT algoritmaları ile yön kestirimi.
    - `lpi_detector.py`: Düşük yakalanma olasılıklı radar tespiti.
    - `analyzer.py`: Parametre çıkarımı (PRI, PW, BW).
*   **`src/jamming_logic/`**:
    - `jammers.py`: Akıllı karıştırma, DRFM ve reaktif jamming algoritmaları.
    - `spoofers.py`: **[YENİ]** GNSS/GPS yanıltma (spoofing) arayüzü.
*   **`src/simulation/`**: Şartnameye uygun test senaryoları ve sentetik sinyal üreteci.

---

## 🚀 Kurulum ve Çalıştırma

### Geliştirici Ortamı
```bash
# Bağımlılıkları yükle
pip install -r requirements_competition.txt

# Ana sistemi başlat (Simülasyon Modu)
python nexus_control.py

# Şartname doğrulama testini çalıştır
python verify_eh.py
```
```

---

## 🗺 Stratejik Yol Haritası (v2.0 - 2027)

- [ ] **AI-Driven Jamming**: Karşı tarafın anti-jamming (hopping) desenini öğrenen sinir ağları.
- [ ] **Multi-Static Localization**: 3 ve daha fazla otonom sistemin birbirleriyle veri paylaşarak TDOA ile konum bulması.
- [ ] **Quantum-Resistant RF Crypto**: Spektrumdaki kriptolu haberleşmeyi analiz eden ileri modüller.

---

## 📜 Referanslar ve Veri Setleri
1.  **RadioML 2018.01A**: DeepSig Inc. tarafından sağlanan modülasyon veri seti.
2.  **Schmidt, R.**: "Multiple Signal Classification (MUSIC) Algorithm", 1986.
3.  **ASELSAN PUHU**: Milli Pasif Kestirim ve Yön Bulma Sistemi (Vizyon İlhamı).

---

---

## 🔐 Ekip İçi Kullanım ve Paylaşım

Bu proje takım üyeleri arasındaki iş akışını yönetmek için tasarlanmıştır. Lütfen modüller üzerinde yaptığınız değişiklikleri ilgili daldan (branch) pushladıktan sonra kod gözden geçirme (review) talep ediniz.

---

<p align="center">
  <b>Built for Defense, Designed for Excellence.</b><br>
  <i>"Spektruma hükmeden, geleceğe hükmeder."</i>
</p>
po sadece akademik ve yarışma simülasyonları için tasarlanmıştır.

---

<p align="center">
  <b>ASELSAN 2026 Yarışma Şartnamesine Tam Uyumludur</b><br>
  <i>"Spektruma hükmeden, geleceğe hükmeder."</i>
</p>

---

<!-- ARAT-DYNAMICS-BRAND -->
<div align="center">

<h3>📡 E-Warfare-Nexus: Taktik Spektrum Çözümü (Takım Deposu) — SİBER GÜVENLİK</h3>

<p>
  <i>Dijital güvenlik, dayanıklılık ve stratejik teknoloji odağında geliştirilen çalışma.</i>
</p>

<p>
  <a href="https://github.com/ARAT-DYNAMICS">
    <img src="https://img.shields.io/badge/ARAT_DYNAMICS-ENGINEERING-0B1F3A?style=for-the-badge" alt="Arat Dynamics Engineering" />
  </a>
  <a href="https://github.com/bahattinyunus/E-Warfare-Nexus#readme">
    <img src="https://img.shields.io/badge/PROJECT%20FOCUS-S%C4%B0BER%20G%C3%9CVENL%C4%B0K-C8102E?style=for-the-badge" alt="PROJECT FOCUS: SİBER GÜVENLİK" />
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/OPEN_SOURCE-ARAT_DYNAMICS-1E293B?style=for-the-badge" alt="Open source by Arat Dynamics" />
  </a>
</p>

<p>
  <strong>Building What Comes Next</strong><br/>
  <sub>Tasarım &amp; Mühendislik: <a href="https://github.com/ARAT-DYNAMICS"><strong>Arat Dynamics</strong></a> &nbsp;·&nbsp; <a href="https://github.com/bahattinyunus"><strong>Bahattin Yunus ÇETİN</strong></a></sub>
</p>

<p>
  <sub><a href="https://github.com/bahattinyunus/E-Warfare-Nexus#readme">↑ Başa Dön</a></sub>
</p>

</div>
<!-- /ARAT-DYNAMICS-BRAND -->
