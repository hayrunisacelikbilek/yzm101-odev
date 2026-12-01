# YZM101 - Ödev: Algoritma ve Dokümantasyon

**Öğrenci Adı Soyadı:** Hayrunisa Çelikbilek  
**Öğrenci Numarası:** 260411261  
**Seçilen Senaryo:** Senaryo B - Öğrenci Not Değerlendirme Sistemi  

---

## Proje Açıklaması
Bu proje, kullanıcının girdiği vize ve final notlarına göre ağırlıklı ortalamayı hesaplayan, ortalama 40'ın altındaysa "Kaldı" uyarısı veren, 40 ve üzerindeyse harf notu aralığını belirleyen algoritmanın tasarımını ve dokümantasyonunu içerir. 

## Sözde Kod (Pseudocode)
```text
1. BAŞLA
2. Kullanıcıdan Vize ve Final notlarını al.
3. Ortalama = (Vize * 0.40) + (Final * 0.60) formülüyle hesapla.
4. EĞER Ortalama < 40 İSE:
      Ekrana "Kaldı" yazdır.
5. DEĞİLSE (Ortalama >= 40):
      Ortalamaya göre harf notu aralığını belirle.
      Ekrana "Geçti" ve harf notunu yazdır.
6. BİTİR
```
![Akış Şeması](flowchart.drawio.png)

## 4. Kullanılan Araçlar ve Karşılaşılan Zorluklar
* **Akış Şeması Aracı:** draw.io
* **Kısa Değerlendirme:** Bu ödevi tamamlarken algoritmadaki karar yapısını standart akış şeması sembolleriyle doğru şekilde ifade etmeye ve GitHub üzerinde Markdown dokümantasyonunu düzenlemeye odaklandım.

## 5. GitHub Depo Bağlantısı
https://github.com/hayrunisacelikbilek/yzm101-odev
