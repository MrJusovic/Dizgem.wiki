# Tema ve Şablon Sözdizimi (Razor)

Dizgem temaları, özel bir şablonlama dili kullanmaz. Bunun yerine, .NET dünyasında standart olan **ASP.NET Core Razor** sözdizimini kullanır. Eğer daha önce bir ASP.NET Core MVC veya Razor Pages projesi geliştirdiyseniz, Dizgem için tema geliştirmeye anında başlayabilirsiniz.

## Temel Modeller (View Models)

Tema klasörünüzdeki `.cshtml` dosyaları, Dizgem tarafından otomatik olarak doldurulan güçlü "Model" nesnelerine erişir. Her dosyanın hangi modeli kullandığı bellidir:

* **`Post/Index.cshtml`:** `@model PostIndexViewModel`
    * Bu model, genellikle filtrelenmiş bir yazı listesi (`Model.Posts`) ve sayfalama bilgisi içerir.
* **`Post/Detail.cshtml`:** `@model Post`
    * Bu model, `Title`, `RenderedContent`, `CoverPhotoUrl` gibi tek bir blog yazısının tüm ayrıntılarını içerir.
* **`Page/Detail.cshtml`:** `@model Page`
    * Bu model, `Title`, `RenderedContent` gibi tek bir sabit sayfanın (örn: Hakkımızda) tüm ayrıntılarını içerir.

## Temel Kullanım Örnekleri

### 1. Veri Yazdırma (Değişkenler)

Modele ait bir veriyi HTML içinde göstermek için standart `@` karakterini kullanırsınız. Null-referans hatalarından kaçınmak için C#'ın `?.` (null-conditional) operatörünü kullanmak iyi bir pratiktir.

```csharp
<h3 class="mb-4">@Model?.Title</h3>

<img class="card-img" src="@Model?.CoverPhotoUrl" alt="">
```

### 2. HTML İçerik Gösterme (GrapesJS/Editor.js)

GrapesJS veya Editor.js ile oluşturduğunuz zengin içerik, RenderedContent özelliğinde bulunur. Bunu doğrudan sayfaya basmak, kaydedilmiş HTML'in görüntülenmesini sağlar.

```csharp
<div class="content-body">
    @Model?.RenderedContent
</div>
```

### 3. Koşullu İfadeler (If/Else)

Belirli bir koşula göre HTML bloklarını göstermek veya gizlemek için @if bloklarını kullanabilirsiniz.

```csharp
@{
    if (Model?.AreCommentsEnabled ?? false)
    {
        <partial name="_CommentsPartial" />
    }
}
```

### 4. Döngüler (Foreach)

Bir yazı listesi gibi koleksiyonları dönmek için @foreach döngüsünü kullanabilirsiniz.

```csharp
@foreach (var post in Model?.Posts ?? [])
{
    <article class="card mb-4">
        <a asp-route="PostDetail" asp-route-slug="@post.Slug">
            <h4 class="card-title">@post.Title</h4>
        </a>
        <img class="card-img" src="@post.CoverPhotoUrl" alt="">
        <p class="card-text">@post.Excerpt</p>
    </article>
}
```

# Gelişmiş Teknikler

## 1. Link Oluşturma (Routing)

Dizgem, "Tag Helpers" kullanarak doğru URL'leri otomatik olarak oluşturmanızı sağlar. asp-route özelliğini kullanmak, URL yapısı değişse bile linklerinizin çalışmaya devam etmesini sağlar.

### Tanımlı Rotalar:

* **PostDetail**: Tekil yazı detayı. (Parametre: slug)
* **PostArchive**: Yıl ve aya göre arşiv sayfası. (Parametreler: year, month)
* **PostIndex**: Yazı listeleme ana sayfası.
* **PageDetail**: Sabit sayfa detayı. (Parametre: slug)

```html
<a asp-route="PostDetail" asp-route-slug="@post.Slug">
    @post.Title
</a>

<a asp-route="PostArchive" 
   asp-route-year="@archive.Year" 
   asp-route-month="@archive.Month">
    @archive.MonthName @archive.Year
</a>
```

## 2. Servis Enjeksiyonu (Service Injection)

Bazen, _layout.cshtml gibi ana modelin yetersiz kaldığı yerlerde (örn: "Son 5 Yazı" widget'ı yapmak için) doğrudan veri servislerine erişmeniz gerekebilir.

Dizgem, PostService gibi servisleri .cshtml dosyalarınıza "inject" etmenize olanak tanır.

Örnek: Arşiv ve Son Yazılar Widget'ı

Bu örnek, IPostService (veya somut sınıfı PostService) servisini sayfaya enjekte eder ve modelden bağımsız olarak veri çeker.

```csharp
@* Dosyanın en üstüne 'postService' adında bir değişken tanımlar.
   Not: Bu Inject işlemini sadece Themes klasörünün içerisinde _ViewImports.cshtml yok ise uygulayın.
*@
@inject IPostService postService 

@{
    // Servisi çağırıp veriyi asenkron olarak çekiyoruz
    var postsResult = await postService.GetPublishedPostsAsync(page: 1, pageSize: 5);
    var archives = await postService.GetPostArchiveAsync();
}

<h4>Son Yazılar</h4>
<ul>
    @foreach (var post in postsResult?.Posts ?? [])
    {
        <li>
            <a asp-route="PostDetail" asp-route-slug="@post.Slug">
                @post.Title
            </a>
        </li>
    }
</ul>

<h4>Arşiv</h4>
<ol class="list-unstyled mb-0">
    @foreach (var archive in archives ?? [])
    {
        <li>
            <a asp-route="PostArchive" asp-route-year="@archive.Year" asp-route-month="@archive.Month">
                @archive.MonthName @archive.Year (@archive.PostCount)
            </a>
        </li>
    }
</ol>
```