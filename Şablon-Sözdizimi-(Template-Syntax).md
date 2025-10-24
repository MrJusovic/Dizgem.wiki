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

## Global Olarak Kullanılabilen Servisler

Dizgem'in global `Themes/_ViewImports.cshtml` dosyası sayesinde, tüm tema dosyalarınız (`.cshtml`) aşağıdaki servislere doğrudan erişebilir.

Bu servisler, sayfanızın ana `@model` nesnesinden bağımsız olarak veri çekmenize olanak tanır (örn: Footer'da "Son Yazılar" widget'ı yapmak için).

### 1. `postService` (`IPostService`)

Blog sistemiyle ilgili tüm verileri çekmek için kullanılır.

* **Metotlar:** `GetPublishedPostsAsync()`, `GetPostBySlugAsync()`, `GetPostArchiveAsync()`
* **Örnek (Son 5 Yazı Widget'ı):**
    ```csharp
    @{
        var latestPosts = await postService.GetPublishedPostsAsync(page: 1, pageSize: 5);
    }
    <ul>
        @foreach (var post in latestPosts?.Posts ?? [])
        {
            <li>
                <a asp-route="PostDetail" asp-route-slug="@post.Slug">
                    @post.Title
                </a>
            </li>
        }
    </ul>
    ```

### 2. `MenuService` (`IMenuService`)

Yönetim panelinde oluşturulan ve `theme.json` dosyanızda tanımlanan menüleri çekmek ve HTML olarak render etmek için kullanılır.

* **Örnek (Ana Menüyü Çekme):**
    ```csharp
    @* 'theme.json' dosyanızda tanımladığınız 'primary_navigation' 
       adlı menü konumunu render eder. *@
    
    @Html.Raw(await MenuService.RenderMenuAsync("primary_navigation"))
    ```

### 3. `SettingsService` (`ISettingsService`)

Genel site ayarlarını (Site Başlığı, Açıklaması vb.) çekmek için kullanılır. `DizgemHelper.CreateMetaTags` zaten bu servisi kullanır, ancak siz de doğrudan erişebilirsiniz.

* **Örnek (Site Başlığını Gösterme):**
    ```csharp
    <a class="navbar-brand" href="/">
        @SettingsService.Current.SiteTitle
    </a>
    ```

### 4. `CommentService` (`ICommentService`)
```csharp
// ilgili sayfalarda otomatik olarak ViewData kısmına eklenir

var postId = ViewData["PostId"] as Guid?;
var pageId = ViewData["PageId"] as Guid?;

var settings = SettingsService.Current;
var comments = await CommentService.GetCommentsAsync(postId, pageId);
```
Bir yazıya ait yorumları listelemek veya yeni yorum göndermek (form yönetimi) için kullanılır. `_CommentsPartial.cshtml` dosyasında sıkça kullanılır.