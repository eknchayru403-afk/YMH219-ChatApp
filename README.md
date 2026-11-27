# YMH 219 - TCP/IP İstemci-Sunucu Chat Uygulaması

* **Öğrenci Adı Soyadı:** Hayrunnisa Ekinci
* **Öğrenci Numarası:** 240541043
* **Ders:** YMH 219 - Görsel Programlama / Nesne Yönelimli Programlama

## Proje Hakkında

Bu proje, C# Windows Forms (.NET 10.0) kullanılarak geliştirilmiş; `TcpListener` ve `TcpClient` sınıfları ile yerel ağ veya `localhost` (`127.0.0.1`) üzerinden çoklu istemcilerin eş zamanlı mesajlaşmasını sağlayan nesne yönelimli bir **İstemci-Sunucu Sohbet Uygulamasıdır**.

## Kullanılan Teknoloji ve Kütüphaneler

* **Programlama Dili:** C#
* **Arayüz Çatısı:** Windows Forms (.NET 10.0)
* **Ağ İletişimi & Akış Yönetimi:** `System.Net.Sockets` (`TcpListener`, `TcpClient`), `System.IO` (`StreamReader`, `StreamWriter`) — harici NuGet paketi gerektirmez.

## Uygulamanın Temel Özellikleri

* **Sunucu İstemci Modeli (`ClientInfo` Sınıfı):** Bağlanan her istemcinin TCP soketi, `StreamWriter` akışı, kullanıcı adı, IP:Port adresi ve bağlantı zamanı kapsüllenmiştir.
* **İstemci Ağ Yönetimi (`ChatClientConnection` Sınıfı):** Sunucuya asenkron TCP bağlantısı (`ConnectAsync`), arka planda sürekli veri dinleme döngüsü, özel protokol ayrıştırma (`JOIN|`, `MSG|`, `SYS|`) ve güvenli bağlantı sonlandırma davranışları ayrı bir sınıfta toplanmıştır.
* **Asenkron Mimari (`async/await`):** Arayüz donmalarını önlemek için istemci kabulü, mesaj yayını (`BroadcastAsync`) ve okuma işlemleri tamamen asenkron yürütülür.
* **Çoklu İstemci & Zaman Damgası:** Birden fazla kullanıcı aynı anda ortak odaya katılabilir; tüm mesajlar saat bilgisiyle (`[HH:mm:ss]`) hem sunucu günlüğünde hem de bağlı istemcilerde anlık listelenir.

## Ekran Görüntüleri

### 1. Sunucu Başlatma ve İlk İstemci (`Kullanici1`) Bağlantı Görünümü
![Sunucu ve Tek İstemci Bağlantısı](ekran1.png)

### 2. Çoklu İstemci (`Kullanici1` ve `Kullanici2`) Eş Zamanlı Mesajlaşma Görünümü
![Çoklu İstemci Mesajlaşma](ekran2.png)

## Bilinen Sınırlamalar ve Geliştirme Notları

* Uygulama yerel ağ (`127.0.0.1` / LAN) üzerinde TCP soket iletişimi kurar; farklı ağlar üzerinden bağlantı için port yönlendirme (NAT/Port Forwarding) gerekir.
* İletilen mesajlar düz metin UTF-8 akışı üzerinden gönderilmektedir; uçtan uca şifreleme (TLS/AES) ve dosya transferi desteği sonraki sürümlerde eklenebilir.

## Kurulum ve Çalıştırma Adımları

1. **Depoyu Bilgisayarınıza İndirin (Clone):**
   - Terminal veya PowerShell üzerinde `git clone https://github.com/eknchayru403-afk/YMH219-ChatApp.git` komutunu çalıştırın.
   - Alternatif olarak GitHub sayfasında sağ üstteki **Code** -> **Download ZIP** seçeneğiyle projeyi arşiv olarak indirip klasöre çıkartın.

2. **Visual Studio ile Açın:**
   - İndirdiğiniz klasörün içindeki çözüm (`.slnx` / `.sln`) veya proje dosyalarına çift tıklayarak projeyi **Visual Studio 2026** (.NET 10.0) ile açın.

3. **Projeyi Derleyin:**
   - Bu proje yalnızca .NET 10.0 ile yerleşik gelen `System.Net.Sockets` ve `System.IO` kütüphanelerini kullandığından harici bir NuGet paketi kurulumu gerekmez.
   - Üst menüden **Derle -> Çözümü Derle** (`Ctrl + Shift + B`) seçeneğiyle hem sunucu (`YMH219-ChatApp`) hem de istemci (`ChatClient`) projelerinin hatasız derlendiğini doğrulayın.

4. **Uygulamayı Başlatın:**
   - Önce sunucu uygulamasını başlatıp portu (`5000`) dinlemeye alın; ardından bir veya birden fazla istemci (`ChatClient`) örneği çalıştırarak farklı kullanıcı adlarıyla bağlanın.
