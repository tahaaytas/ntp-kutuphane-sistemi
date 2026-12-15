# Akıllı Kütüphane ve Üyelik Yönetim Sistemi

## Proje Amacı
Kütüphane kaynaklarının, kullanıcı rollerinin ve ödünç/iade süreçlerinin Nesne Tabanlı Programlama (NTP) temel ilkelerine uygun modüler bir mimariyle yönetilmesini sağlamak.

## NTP Tasarım Prensipleri
- **Kapsülleme (Encapsulation):** Stok adedi ve ceza puanı gibi alanlar dış erişime kapatılıp kontrollü metotlarla yönetilir.
- **Kalıtım (Inheritance):** `Materyal` sınıfından `Kitap` ve `Dergi`; `Kullanici` sınıfından `Ogrenci` ve `Personel` sınıfları türetilir.
- **Çok Biçimlilik (Polymorphism):** `OduncAl()` ve `GecikmeUcretiHesapla()` metotları kullanıcı rolüne göre farklı çalışır.
- **Soyutlama (Abstraction):** Ortak kurallar soyut sınıflar ve arayüzlerle tanımlanır.

## Geliştirici
- Ad Soyad: Taha Aytaş
- Ders: Nesne Tabanlı Programlama
