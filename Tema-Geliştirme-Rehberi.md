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