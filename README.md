# Çok Dilli Sözlük ve Çeviri Uygulaması (YMH 219 - Ek Uygulama Ödevi 8)

Bu proje, **Fırat Üniversitesi Teknoloji Fakültesi Yazılım Mühendisliği** bölümü **YMH 219 Nesne Tabanlı Programlama** dersi kapsamında C# Windows Forms kullanılarak geliştirilmiş çok dilli çeviri (API) masaüstü uygulamasıdır.

## Öğrenci Bilgileri
* **Ad Soyad:** Mohammed Moqbel Abduljalil Al Hemyari
* **Öğrenci No:** 240541605
* **Ders:** YMH 219 - Nesne Tabanlı Programlama

## Kullanılan Teknoloji ve Kütüphaneler
* **Dil ve Ortam:** C# (.NET Framework Windows Forms - Visual Studio)
* **API ve İletişim:** Ücretsiz ve API anahtarı gerektirmeyen **MyMemory Translation API** ile `HttpClient` üzerinden asenkron (`async/await`) iletişim
* **JSON Çözümleme:** Sunucudan dönen JSON yanıtının ayrıştırılması (`System.Text.Json`)

## Kurulum ve Çalıştırma Adımları
1. Depodaki kaynak kodları bilgisayarınıza indirin veya klonlayın (`git clone`).
2. `Çoklu dil çeviri uygulaması.slnx` dosyasını Visual Studio ile açın.
3. İnternet bağlantınızın aktif olduğundan emin olun ve `F5` tuşuna basarak uygulamayı çalıştırın.
4. Kaynak dili (`en`), hedef dili (`tr`) seçin, çevrilecek metni girin ve **Çeviri Yap** butonuna tıklayın.

## Uygulamanın Temel Özellikleri
* **Çok Dilli Destek:** `ComboBox` bileşenleri üzerinden kaynak ve hedef dil seçimi.
* **Asenkron Çalışma (`async/await`):** API isteği sırasında kullanıcı arayüzünün donmasını engeller.
* **Hata Yönetimi:** İnternet bağlantısı kesildiğinde veya sunucu hatası oluştuğunda uygulama çökmeden kullanıcıya anlaşılır hata mesajı (`Baglanti hatasi olustu`) gösterir.

## Bilinen Sınırlamalar / Geliştirme Notları
* Uygulama ücretsiz MyMemory API servisini kullandığı için internet bağlantısı gerektirir ve günlük karakter sınırı bulunmaktadır.
* Gelecek sürümlerde çeviri geçmişini yerel dosyaya kaydetme ve sesli okuma (TTS) özellikleri eklenebilir.

## Ekran Görüntüleri
![İngilizce - Türkçe Çeviri Örneği 1 (apple -> elma)](screenshot1.png%20(8).png)
![İngilizce - Türkçe Çeviri Örneği 2 (man -> Adam)](screenshot2.png%20(8).png)
