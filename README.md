# MvcCv

Kendi CV'mi yönetebildiğim web sitesi. Ön yüzde CV, giriş yaptıktan sonra admin paneli.

**GitHub:** https://github.com/berferhat/MvcCv

---

## Proje Hakkında

ASP.NET MVC öğrenirken yaptığım kişisel bir projedir. CV bilgilerimi sitede gösteriyorum, admin panelinden güncelliyorum.

- **Ziyaretçi:** Deneyim, eğitim, hobiler ve diğer CV bölümleri
- **Admin:** Giriş yapıp içerikleri düzenleme

---

## Proje Yapısı

```
MvcCv/
├── MvcCv.sln
├── MvcCv/              (web uygulaması)
├── Database/
│   └── DbCv.bak        (veritabanı yedeği)
└── README.md
```

---

## Kullanılan Teknolojiler

<table>
<tr><td><strong>Backend</strong></td><td>C#, ASP.NET MVC 5</td></tr>
<tr><td><strong>Veritabanı</strong></td><td>SQL Server, Entity Framework (EDMX)</td></tr>
<tr><td><strong>Admin paneli</strong></td><td>AdminLTE</td></tr>
<tr><td><strong>CV arayüzü</strong></td><td>Start Bootstrap Resume</td></tr>
<tr><td><strong>Giriş</strong></td><td>Forms Authentication</td></tr>
</table>

---

## Öğrendiklerim

- Controller'dan View'a veri gönderme (model, ViewBag)
- Partial view kullanımı
- EDMX ile CRUD işlemleri
- Login ve panele yönlendirme
- Admin ve CV için farklı layout
- Web.config connection string ayarı

---

## Kurulum ve Çalıştırma

### Gereksinimler

- Visual Studio 2019 veya 2022
- SQL Server (LocalDB olur)
- .NET Framework 4.7.2

### Adımlar

1. Repoyu klonla:

```bash
git clone https://github.com/berferhat/MvcCv.git
cd MvcCv
```

2. `Database/DbCv.bak` dosyasını SSMS ile geri yükle. Veritabanı adı: **DbCv**

3. `MvcCv/Web.config` içinde connection string:

- Sunucu: `localhost`
- Veritabanı: `DbCv`
- `integrated security=True`

4. `MvcCv.sln` dosyasını aç, NuGet restore yap, **F5** ile çalıştır.

### Sayfalar

| Sayfa        | Adres              |
|--------------|--------------------|
| CV           | /Default/Index     |
| Giriş        | /Login/Index       |
| Panel örneği | /Deneyim/Index     |

CV için `/Default/Index` kullan (varsayılan route `Home/Index`).

### Test kullanıcısı

- Kullanıcı adı: `test`
- Şifre: `test`

---

## Veritabanı yedeği

`DbCv.bak` dosyası `Database` klasöründedir.
