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

## İçerik Editörleri ve Gelişmiş Özellikler

Dizgem, oluşturduğunuz içeriğin türüne (Blog Yazısı veya Sabit Sayfa) göre özelleşmiş iki farklı ve güçlü içerik editörü sunar:

### 1. Blog Yazıları (Post) için: Editor.js + AI Desteği

Blog yazılarınızı oluştururken, blok tabanlı modern [Editor.js](https://editorjs.io/) kütüphanesi kullanılır. Bu editör, temiz ve yapısal içerikler üretmenizi sağlar.

Bu editör, **AIAssistant** özelliği ile Gemini AI desteğiyle güçlendirilmiştir. Bu entegrasyon sayesinde:

* Yazılarınız için yapay zekadan **başlık önerileri** alabilirsiniz.
* Mevcut içeriğinizi zenginleştirebilir veya yeniden yazdırabilirsiniz.

### 2. Sabit Sayfalar (Pages) için: GrapesJS Sürükle-Bırak Editör

"Hakkımızda", "İletişim" gibi sabit sayfalarınızı oluşturmak için ise [GrapesJS](https://grapesjs.com/) editörü entegre edilmiştir.

* **Sürükle-Bırak Mantığı:** GrapesJS ile kod yazmadan, sürükle-bırak mantığı ile istediğiniz sayfayı kolayca tasarlayabilirsiniz.
* **Bootstrap 5 Entegrasyonu:** Editör, Bootstrap 5 bileşenlerini içerir, bu sayede güncel ve modern tasarımlara kolayca ayak uydurabilirsiniz.
* **Özel Sınıflar (Class):** HTML etiketlerine özel sınıflar verebilir ve bu stilleri sayfa özelinde düzenleyebilirsiniz.

#### Gelişmiş Form Yönetimi: FormHandler

GrapesJS editörü, Dizgem CMS üzerinde geliştirilen **FormHandler** modülü ile tam entegrasyon sağlar.

* Formlarınızı sürükle-bırak ile hızlı ve kolayca oluşturabilirsiniz.
* FormHandler, toplanan verilerin nasıl işleneceğine karar vermenizi sağlar:
    * Verileri **e-posta** ile size gönderebilir.
    * Verileri doğrudan **veritabanına (DB) kaydedebilir**.

# Global Devralma (Inheritance) ve Servisler

ÖNEMLİ: Tema geliştiricisi olarak using Dizgem.Models; veya @inject IPostService postService gibi direktifleri her sayfaya eklemenize gerek yoktur.

Dizgem, Themes/ ana klasöründe bulunan global bir _ViewImports.cshtml dosyası içerir. Sizin temanız da dahil olmak üzere tüm temalar bu dosyadaki tanımlamaları otomatik olarak miras alır.

Bu global dosya sayesinde, tüm .cshtml dosyalarınız aşağıdaki servis ve helper'lara doğrudan erişebilir:

* IPostService (değişken adı: postService)
* ISettingsService (değişken adı: SettingsService)
* IMenuService (değişken adı: MenuService)
* ICommentService (değişken adı: CommentService)
* Dizgem.Helpers

Ve tüm Microsoft.AspNetCore.Mvc.TagHelpers (örn: asp-route)