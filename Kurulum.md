# Kurulum (Installation)

Dizgem, sunucunuza kolayca kurabileceğiniz bir İçerik Yönetim Sistemi (CMS) olarak tasarlanmıştır. Kurulum, sizi adım adım yönlendiren bir sihirbaz aracılığıyla tamamlanır.

## Ön Gereksinimler

Kuruluma başlamadan önce, sunucunuzda aşağıdakilerin hazır olduğundan emin olun:

1.  **.NET 8 Runtime:** Sunucunuzda .NET 8 (veya üstü) yüklü olmalıdır.
2.  **MSSQL Veritabanı:** Sizin için oluşturulmuş boş bir MSSQL veritabanı ve bu veritabanına erişim yetkisi olan bir kullanıcı (username/password).

## Kurulum Adımları

1.  **Dosyaları İndirin:** Projenin [GitHub Releases](https://github.com/MrJusovic/Dizgem/releases) sayfasından en son sürümü (release) indirin.
2.  **Sunucuya Yükleyin:** İndirdiğiniz proje dosyalarını sunucunuzdaki web sitenizin kök dizinine (root) yükleyin.
3.  **Sihirbazı Başlatın:** Sitenizin ana URL'sine (örn: `https://domain.com`) bir tarayıcıdan gidin. Dizgem, kurulumun yapılmadığını algılayacak ve sizi otomatik olarak kurulum sihirbazına yönlendirecektir.

## Kurulum Sihirbazı

Sihirbaz sizden 3 adımda bilgi isteyecektir:

### 1. Adım: Veritabanı Bilgileri

Bu adımda, sistemin veritabanına bağlanması için gerekli bilgileri girmeniz istenir:

* **Veritabanı Sunucusu:** (örn: `localhost` veya bir IP adresi)
* **Veritabanı Adı:** (Önceden oluşturduğunuz boş veritabanının adı)
* **Kullanıcı Adı ve Şifre:** Veritabanı kullanıcı bilgileri.

Bilgileri girdikten sonra bağlantıyı test edebilirsiniz.

### 2. Adım: Site Bilgileri

Bu adımda, web sitenizin temel kimliğini belirlersiniz:

* **Site Başlığı:** Sitenizin genel başlığı.
* **Site Açıklaması:** Siteniz için kısa bir açıklama (meta description için de kullanılabilir).

### 3. Adım: Yönetici Hesabı

Bu adımda, sitenin yönetim paneline (`/Dizgem`) giriş yapmak için kullanılacak olan ilk yönetici (admin) hesabını oluşturursunuz.

---

Tüm bu adımlar başarıyla tamamlandığında, Dizgem sizi otomatik olarak yönetim paneli giriş ekranına yönlendirecektir.

Yönetim paneline her zaman `https://sizindomain.com/Dizgem` adresinden ulaşabilirsiniz.