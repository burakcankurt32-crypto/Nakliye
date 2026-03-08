# 🚚 NakliyePro - Nakliye & Kamyonet Kiralama Platformu

Türkiye genelinde onaylı nakliyecileri müşterilerle buluşturan, WhatsApp entegrasyonlu, SEO odaklı Next.js 14 platformu.

---

## 📁 Dosya Yapısı

```
nakliye-marketplace/
├── app/
│   ├── layout.tsx              ← Kök layout + SEO metadata + Schema.org
│   ├── page.tsx                ← Ana sayfa (SSG/ISR)
│   ├── globals.css             ← Tailwind + özel CSS animasyonları
│   ├── sitemap.ts              ← Otomatik XML sitemap
│   ├── robots.ts               ← robots.txt
│   └── api/
│       └── track-click/
│           └── route.ts        ← ⭐ WhatsApp tıklama takibi + e-posta bildirimi
├── components/
│   ├── Header.tsx              ← Sticky navigasyon
│   ├── HeroSection.tsx         ← Büyük başlık + istatistikler
│   ├── ListingCard.tsx         ← ⭐ İlan kartı + WhatsApp butonu
│   ├── ListingsGrid.tsx        ← Filtrelenebilir ilan grid'i
│   ├── HowItWorks.tsx          ← 4 adımlı süreç açıklaması
│   ├── AboutSection.tsx        ← Misyon + değerler
│   └── Footer.tsx              ← Linkler + telif
├── lib/
│   └── listings.ts             ← ⭐ İlan verileri + TypeScript tipleri
├── .env.local                  ← Ortam değişkenleri (e-posta)
├── next.config.js
├── tailwind.config.js
└── tsconfig.json
```

---

## 🚀 Kurulum

### 1. Bağımlılıkları Yükle

```bash
cd nakliye-marketplace
npm install
```

### 2. Ortam Değişkenlerini Ayarla

`.env.local` dosyasını düzenleyin:

#### Seçenek A: Gmail + Nodemailer (Ücretsiz)

```env
EMAIL_PROVIDER=nodemailer
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USER=gmail-adresiniz@gmail.com
EMAIL_PASS=uygulama-sifresi-buraya  # Google'dan App Password oluşturun
EMAIL_TO=burakcankurt.media@gmail.com
```

> **Gmail App Password oluşturmak için:**
> Google Hesabı → Güvenlik → 2FA aktif et → Uygulama Şifreleri → "Mail" için şifre oluştur

#### Seçenek B: Resend (Önerilen - 100 e-posta/gün ücretsiz)

```env
EMAIL_PROVIDER=resend
RESEND_API_KEY=re_xxxxxxxxxxxxxxxx
EMAIL_TO=burakcankurt.media@gmail.com
```

> [resend.com](https://resend.com) ücretsiz hesap aç → API Keys → Create Key

### 3. Geliştirme Sunucusu

```bash
npm run dev
# → http://localhost:3000
```

### 4. Production Build

```bash
npm run build
npm start
```

---

## ⭐ Temel Özellikler

### WhatsApp Tıklama Takibi

`ListingCard.tsx` → `handleWhatsAppClick()` fonksiyonu:

1. Müşteri "WhatsApp'tan Ulaş" butonuna tıklar
2. **Aynı anda** `/api/track-click` endpoint'ine POST gönderilir
3. Yeni sekmede WhatsApp açılır
4. Backend e-posta bildirimini gönderir:

```
Bildirim: [Tarih/Saat] itibarıyla, #0001 / Mehmet Yılmaz profiline 
bir müşteri girdi ve WhatsApp yönlendirmesi başlatıldı.
```

### SEO Yapısı

- ✅ Next.js Metadata API (title, description, keywords)
- ✅ Open Graph + Twitter Card
- ✅ Schema.org yapısal verisi (Organization, WebSite, ItemList)
- ✅ Otomatik sitemap.xml
- ✅ robots.txt
- ✅ ISR (her saat yeniden build)
- ✅ Canonical URL'ler

### Tasarım

- 🎨 Lacivert + Turuncu kurumsal palet
- 🔤 Bebas Neue (başlıklar) + DM Sans (metin) fontları
- ✨ CSS animasyonları (hover, fade, shimmer)
- 📱 Tam responsive (mobile-first)

---

## 🔧 İlan Verisi Güncelleme

`lib/listings.ts` dosyasını düzenleyin:

```typescript
export const listings: Listing[] = [
  {
    id: 7,
    slug: 'yeni-nakliyeci-istanbul',
    driverName: 'Yeni Şoför',
    companyName: 'Yeni Nakliyat A.Ş.',
    whatsappNumber: '905XXXXXXXXX', // Başında 90 ile
    // ... diğer alanlar
  },
];
```

---

## 🗄️ Veritabanı Entegrasyonu (İleriki Adım)

Şu an veriler `lib/listings.ts`'de statik. Supabase veya PlanetScale ile:

```typescript
// app/page.tsx
import { createClient } from '@supabase/supabase-js';

const supabase = createClient(url, key);
const { data: listings } = await supabase.from('listings').select('*');
```

---

## 📊 Tıklama Takibi Geliştirme

`/api/track-click` endpoint'ine veritabanı logu ekleyin:

```typescript
// Supabase'e kaydet
await supabase.from('click_logs').insert({
  listing_id: body.listingId,
  clicked_at: new Date().toISOString(),
  ip: request.ip,
});
```

---

## 📄 Lisans

Bu proje MIT lisansı ile lisanslanmıştır.
