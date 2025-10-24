# Tema Geliştirme Rehberi

Dizgem, WordPress'e benzer bir esneklikle kendi temalarınızı oluşturmanıza olanak tanır. Temel HTML, CSS ve (isteğe bağlı) JavaScript bilgisiyle, Notepad++ veya Visual Studio Code gibi bir metin editörü kullanarak kendi temanızı kolayca tasarlayabilirsiniz.

Eğer sıfırdan bir tema geliştirmek istemiyorsanız, `dizgem.org` (yakında) adresinden ücretsiz temaları inceleyebilirsiniz.

## Tema Dosya Yapısı

Bir Dizgem temasının çalışması için belirli bir klasör ve dosya hiyerarşisine uyması gerekir. Sistem, `theme.json` dosyasını okuyarak temanın meta verilerini ve `assets` klasörünü okuyarak stil dosyalarını tanır.

Standart bir tema klasörünün şeması aşağıdaki gibi olmalıdır:

```bash
/TemaKlasörünüz
├── Home
│   └── Index.cshtml      # Ana sayfa görünümü
├── Post
│   ├── Index.cshtml      # Blog listeleme sayfası
│   └── Detail.cshtml     # Tekil blog yazısı detayı
├── Page
│   └── Detail.cshtml     # Tekil sayfa (örn: Hakkımızda) detayı
├── Shared
│   └── _layout.cshtml    # Ana şablon (header, footer vb.)
├── assets
│   ├── css
│   ├── js
│   └── image
├── theme.json            # Temanın kimlik dosyası (ÇOK ÖNEMLİ)
├── screenshot.png        # Yönetim panelinde görünecek tema önizleme resmi
└── _ViewStart.cshtml
```

## Anahtar Dosyalar
### 1. theme.json
Bu dosya, temanızın "beynidir". Dizgem'e temanızın adını, sürümünü, geliştiricisini ve en önemlisi hangi menü konumlarını desteklediğini bildirir.

Örnek bir theme.json içeriği:

```bash
 { 
   "name": "Dizgem Varsayılan Tema",
   "version": "1.0.0",
   "author": "Dizgem Geliştirici Ekibi",
   "description": "Dizgem için resmi, temiz ve modern varsayılan tema.",
   "menuLocations": {
     "primary_navigation": "Ana Menü (Header)",
     "footer_navigation": "Alt Bilgi Menüsü (Footer)",
     "social_links_menu": "Sosyal Medya Linkleri Menüsü"
   } 
 }
```

Not: *menuLocations* içindeki anahtarlar (key) ve değerler (value) tamamen size bağlıdır. Yönetim panelinden menü oluştururken burada tanımladığınız konumlar görünecektir.

### 2. assets Klasörü
Bu klasör, temanızın tüm statik dosyalarını (CSS, JavaScript, resimler, fontlar) barındırır. Tema geliştiricileri, istedikleri kütüphaneleri (Bootstrap, jQuery vb.) doğrudan bu klasöre ekleyerek projelerine entegre edebilirler.

Geliştirici Yardımcıları (Helpers)
Dizgem, tema geliştiricilerin işini kolaylaştırmak için bazı yerleşik Razor yardımcı fonksiyonları sunar.

Meta Etiketleri Oluşturma
SEO için kritik öneme sahip olan title, description gibi meta etiketlerini otomatik olarak oluşturmak için DizgemHelper sınıfını kullanabilirsiniz.

_layout.cshtml dosyanızın <head> bölümüne aşağıdaki kodu eklemeniz yeterlidir:

```bash
@DizgemHelper.CreateMetaTags(SettingsService, Context.Request, Model)
```

Bu fonksiyon, eğer Model (örneğin bir Post veya Page detayı) dolu gelirse, o içeriğe özel meta etiketleri; Model boş gelirse (örn: ana sayfa) genel site ayarlarındaki meta etiketlerini basar.

## Hata Ayıklama (Logging)

**LoggHelper** sınıfı, geliştirme sürecinde hata tespiti için kullanılabilir. **_appsettings.json_** dosyanız içerisinden loglamayı aktif hale getirerek olası hataları takip edebilirsiniz.