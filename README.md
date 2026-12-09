# 🌌 C ile Uzay Yolculuğu Simülasyonu

![C](https://img.shields.io/badge/Dil-C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![Bellek Yönetimi](https://img.shields.io/badge/Odak-Pointer%20%26%20Bellek%20Yönetimi-0F766E?style=flat-square)
![Struct Yapısı](https://img.shields.io/badge/Mimari-Struct%20Bileşimi-17365D?style=flat-square)
![Lisans](https://img.shields.io/badge/Lisans-MIT-0F766E?style=flat-square)

## 📝 Proje Hakkında

Bu proje, nesne yönelimli programlama (OOP) kavramlarının (kalıtım, kapsülleme ve çok biçimlilik benzeri yapılar) saf **C programlama dili** üzerinde `struct` bileşimi ve işaretçiler (pointer) kullanılarak nasıl modellenebileceğini gösteren bir **uzay yolculuğu simülasyonudur**.

Gezegenler arası seyahat eden araçlar, mürettebatın yaşam döngüsü ve her gezegenin kendi saat/gün döngüsüne göre akan göreli zaman, modüler `.c` ve `.h` dosyalarıyla konsol üzerinde simüle edilir.

## ⚙️ Teknik Özellikler

- **Struct Composition (Yapısal Bileşim):** Temel `Gezegen` yapısı genişletilerek `KayacGezegen`, `GazDeviGezegen`, `BuzDeviGezegen` ve `CuceGezegen` yapıları modellenmiştir.
- **Dinamik Bellek Yönetimi:** Gezegenler, araçlar ve kişiler çalışma zamanında `malloc` ile oluşturulur ve simülasyon sonunda `free` ile temizlenir.
- **Dosya Okuma ve Ayrıştırma:** `DosyaOkuyucu` modülü `data/` klasöründeki `.txt` verilerini okuyup `struct` yapılarına dönüştürür.
- **Modüler Mimari:** Her varlık ve yardımcı bileşen kendi `.h` başlık dosyası ve `.c` kaynak dosyasında izole edilmiştir.

## 🛠️ Teknolojiler

- **Dil:** C (GCC)
- **Derleme Aracı:** Makefile (`mingw32-make` / `make`)

## 📁 Proje Yapısı

```text
c-space-simulation/
├── bin/                   # Derlenmiş çalıştırılabilir dosya çıktısı
├── data/
│   ├── Araclar.txt        # Uzay araçları veri dosyası
│   ├── Gezegenler.txt     # Gezegen tanımları
│   └── Kisiler.txt        # Mürettebat kayıtları
├── include/               # Başlık (.h) dosyaları
├── lib/                   # Nesne (.o) dosyaları
├── src/                   # Kaynak (.c) dosyaları
├── .gitignore
├── LICENSE
├── makefile
└── README.md
```

## 🚀 Kurulum ve Çalıştırma

### 1. Depoyu Klonlayın

```bash
git clone https://github.com/aliselman24/c-space-simulation.git
cd c-space-simulation
```

### 2. Derleyin ve Çalıştırın

**Makefile ile (Önerilen - Windows MinGW):**

```powershell
mingw32-make compile
mingw32-make run
```

**GCC ile Doğrudan Derleme:**

```bash
gcc -Iinclude src/*.c -o bin/space-sim
./bin/space-sim
```

## 📄 Lisans

Bu proje [MIT Lisansı](LICENSE) ile lisanslanmıştır.
