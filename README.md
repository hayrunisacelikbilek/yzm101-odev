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
      Ortalamaya göre harf notu aralığını belirle (Örn: 40-59 CC, 60-79 BB, 80-100 AA).
      Ekrana "Geçti" ve harf notunu yazdır.
6. BİTİR
```
![Akış Şeması](flowchart.drawio.png)
