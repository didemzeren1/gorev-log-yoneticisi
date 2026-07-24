# Mission Log Manager

Mission Log Manager, görevleri (missions) ve bu görevlere ait log kayıtlarını (log entries) merkezi bir şekilde yönetmek, izlemek ve raporlamak için geliştirilmiş .NET tabanlı bir web API projesidir.

## Proje Hakkında

Bu proje, özellikle karmaşık operasyonların, uzay/havacılık görevlerinin veya sistem süreçlerinin kayıtlarını tutmak üzere tasarlanmıştır. Sistem üzerinden;
- Yeni görevler tanımlayabilir, durumlarını (Aktif, Tamamlandı vb.) güncelleyebilirsiniz.
- Görevler sırasında oluşan logları (bilgi, uyarı, hata, sayısal ölçümler vb.) kaynağına ve seviyesine göre sisteme kaydedebilirsiniz.
- Kaydedilen tüm logları ve görev özetlerini bir web arayüzü (dashboard) üzerinden görüntüleyebilirsiniz.
- Logları belirli kriterlere göre filtreleyebilir, dışa aktarabilirsiniz.

## Özellikler

- **Görev Yönetimi:** Görev oluşturma, detaylandırma, başlatma/bitirme zamanlarını takip etme.
- **Detaylı Loglama:** Her bir log kaydında zaman damgası, seviye (INFO, WARN, ERROR), kaynak, mesaj, kanal ve opsiyonel sayısal değer/birim takibi.
- **RESTful API:** Modern bir mimariyle oluşturulmuş, dış sistemlerle entegre olabilen, hızlı ve güvenli API uç noktaları (Endpoints).
- **Gerçek Zamanlı İzleme (Opsiyonel):** LogStreamHub gibi SignalR altyapılarıyla desteklenen anlık veri akışı.

## Teknolojiler ve Araçlar

- **Backend:** C#, .NET, ASP.NET Core Web API
- **Veritabanı Erişimi:** Entity Framework Core
- **Frontend / Arayüz:** HTML, CSS, JavaScript (wwwroot altında yer alan basit arayüz veya Dashboard)
- **Mimari:** Katmanlı yapıya (Models, Dtos, Services, Endpoints, Data) dayalı temiz kod (Clean Code) prensipleri.

## Kurulum ve Çalıştırma

1. Projeyi bilgisayarınıza klonlayın (veya indirin).
2. Tercih ettiğiniz IDE'de (Visual Studio, Rider veya VS Code) çözüm dosyasını (`.sln` veya `Program.cs`'in bulunduğu klasörü) açın.
3. Projedeki NuGet paketlerini yükleyin / geri yükleyin (`dotnet restore`).
4. Gerekli veritabanı ayarlarını (migration) uygulamak için terminal üzerinden `dotnet ef database update` komutunu çalıştırın.
5. Projeyi derleyip çalıştırın (`dotnet run` veya IDE üzerinden Start). 
6. Tarayıcınızda veya Postman gibi bir araçla API uç noktalarına erişebilirsiniz. Genellikle başlangıçta Swagger/OpenAPI arayüzü sizi karşılayacaktır.

## Lisans ve Katkıda Bulunma

Bu proje geliştirme aşamasındadır ve ihtiyaçlar doğrultusunda genişletilebilir.
