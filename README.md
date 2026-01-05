# Healthcare Platform - Sağlık Platformu

Modern sağlık yönetim platformu - SDG 3 Sağlık & Kaliteli Yaşam odaklı

##  Teknolojiler

### Frontend
- **Next.js 16** - React framework
- **Tailwind CSS** - Utility-first CSS
- **Recharts** - Data visualization
- **Shadcn UI** - UI components
- **React Simple Maps** - Türkiye haritası görselleştirme

### Backend
- **Node.js & Express** - RESTful API
- **MongoDB & Mongoose** - Database
- **JWT** - Authentication
- **OpenAI API** - AI risk analysis
- **Nodemailer** - Email service

## Proje Yapısı

```
├── src/                    # Frontend (Next.js)
│   ├── app/               # Next.js App Router pages
│   ├── components/        # React components
│   ├── hooks/            # Custom React hooks
│   └── lib/              # Utilities
├── api/                   # Backend (Express)
│   └── src/
│       ├── controllers/  # Route controllers
│       ├── models/       # MongoDB models
│       ├── routes/       # API routes
│       └── server.js     # Express server
└── public/               # Static files
```

##  Kurulum

### Gereksinimler
- Node.js 18+
- MongoDB (local veya Atlas)
- npm veya yarn





4. **Environment variables:**

Frontend için `.env.example` dosyasını `.env.local` olarak kopyalayın:
```bash
# Windows (PowerShell)
Copy-Item .env.example .env.local

# Linux/Mac
cp .env.example .env.local
```

Backend için `api/.env.example` dosyasını `api/.env` olarak kopyalayın:
```bash
# Windows (PowerShell)
cd api
Copy-Item .env.example .env
cd ..

# Linux/Mac
cd api
cp .env.example .env
cd ..
```

**Önemli:** `.env` dosyalarını düzenleyerek kendi değerlerinizi girin:
- `MONGO_DB_URI`: MongoDB bağlantı string'iniz (local veya MongoDB Atlas)
- `JWT_SECRET`: Güvenli bir random string (örnek: `openssl rand -base64 32`)
- `OPENAI_API_KEY`: OpenAI API anahtarınız (https://platform.openai.com/api-keys)
- `EMAIL_USER` ve `EMAIL_PASSWORD`: Email servisi için (opsiyonel - şifre sıfırlama özelliği için)

5. **MongoDB'yi başlatın:**
```bash
# MongoDB local ise
mongod

# Veya MongoDB Atlas kullanın
```

6. **Backend'i başlatın:**
```bash
cd api
npm start
```

7. **Frontend'i başlatın:**
```bash
npm run dev
```

8. **Tarayıcıda açın:**
- Frontend: http://localhost:3000
- Backend: http://localhost:5000

##  Sisteme Giriş





### Giriş Bilgileri

Test hesabı ile sisteme giriş yapabilirsiniz:

- **Email:** `test@hasta.com`
- **Şifre:** `12345678`

Giriş yaptıktan sonra hasta dashboard'una erişebilir, ölçüm kayıtlarını görüntüleyebilir, risk analizi yapabilir ve diğer özellikleri kullanabilirsiniz.

##  Özellikler

-  Kullanıcı authentication (JWT)
-  Hasta dashboard'u
-  Ölçüm kayıtları (tansiyon, kan şekeri, nabız, vb.)
-  Tanı kayıtları
-  AI destekli risk analizi
-  Türkiye haritası üzerinde istatistikler
-  Responsive design

##  Güvenlik

- Passwords bcrypt ile hash'lenir
- JWT token authentication
- CORS yapılandırması
- Environment variables ile secret yönetimi

