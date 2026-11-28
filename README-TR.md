# PoorlyMadeGames — Google Sites paketi

Bu klasör, gönderdiğin `PoorlyMadeGames.html` sayfasını ve iki oyunun gömülü verisini korur. Gönderdiğin görsel, ana sayfanın logosu ve tarayıcı sekmesi simgesi olarak eklenmiştir.

## Dosyalar

- `index.html` — sitenin ana sayfası (iki oyun ve indirme düğmeleri korunmuştur).
- `logo.jpeg` — gönderdiğin PoorlyMadeGames logosu.
- `.nojekyll` — statik sayfanın GitHub Pages üzerinde doğrudan yayınlanmasına yardımcı olur.
- `GoogleSites-embed-code.html` — Google Sites için URL yerleştirme kodu şablonu.

## Neden önce web'de yayınlamak gerekiyor?

Google Sites, bilgisayardaki mevcut bir HTML dosyasını doğrudan site projesi olarak içe aktarmaz. Bunun yerine başka bir yerde yayınlanmış bir sayfayı URL ile gömebilir veya HTML/CSS/JavaScript kodu ekleyebilir. Bu proje yaklaşık 16 MB olduğu ve iki oyunun verisini içerdiği için URL ile gömme yöntemi daha uygundur.

## 1) Sayfayı yayınla (GitHub Pages örneği)

1. GitHub hesabında yeni bir depo (repository) oluştur. Örnek depo adı: `poorlymadegames`.
2. Depoya bu klasördeki **tüm dosyaları** yükle: `index.html`, `logo.jpeg` ve `.nojekyll`.
3. Depoda **Settings → Pages** bölümünü aç.
4. **Build and deployment** kısmında **Deploy from a branch** seç.
5. Branch olarak `main`, klasör olarak `/(root)` seçip **Save** düğmesine bas.
6. Yayın tamamlandığında Pages bölümünde çıkan **Visit site** bağlantısına tıkla. Adresin genellikle `https://KULLANICI-ADIN.github.io/poorlymadegames/` biçiminde olur.

Not: GitHub Pages ile yayınlanan sayfa herkese açık olur. Oyun dosyaları da ziyaretçiler tarafından görüntülenebilir/indirilebilir.

## 2) Google Sites'a ekle

1. [Google Sites](https://sites.google.com/new) sayfasında yeni bir site oluştur.
2. Sağdaki **Ekle (Insert) → Yerleştir (Embed) → URL** yolunu aç.
3. Bir önceki adımda aldığın GitHub Pages adresini yapıştır ve **Ekle (Insert)** seçeneğine bas.
4. Gömülü alanı sayfa genişliğine göre büyüt. İstersen **Sayfalar (Pages) → Yeni sayfa yanındaki ok → Tam sayfa yerleştirme (Full page embed)** seçeneğiyle ayrı sayfa olarak da ekleyebilirsin.
5. Sağ üstten **Yayınla (Publish)** düğmesine bas.

Google Sites sayfasının kendi üst başlığında da logo görünmesini istersen `logo.jpeg` dosyasını ayrıca Google Sites editöründe **Ekle → Resimler → Yükle** ile ekleyebilirsin. Gömülü oyun sayfasında logo zaten hazırdır.

## 3) İsteğe bağlı HTML yerleştirme kodu

GitHub Pages adresin belli olduktan sonra `GoogleSites-embed-code.html` içindeki `https://YOUR-GITHUB-PAGES-URL/` bölümünü kendi adresinle değiştir. Sonra Google Sites'ta **Ekle → Yerleştir → Yerleştirme kodu** alanına bu dosyadaki iframe satırını yapıştır.

## Önemli

Bu paket hazırlandı; ancak senin Google veya GitHub hesabına giriş yapıp siteyi senin adına yayımlamadım. Yayın adresini oluşturmak için yukarıdaki hesap adımlarını senin tamamlaman gerekiyor. Sayfa yayınlandıktan sonra Google Sites içine URL olarak eklenebilir.
