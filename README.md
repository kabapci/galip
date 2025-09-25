# Personel Takip ve Yönetim Sistemi

Çok katmanlı, tam çalışır durumda bir personel takip ve yönetim sistemi. Elektrik/data şirketleri için özel olarak tasarlanmış, 4 farklı kullanıcı seviyesi ile kapsamlı bir çözüm.

## 🚀 Özellikler

### 4 Katmanlı Sistem Yapısı

#### 1. Ana Yönetici Paneli (Admin)
- Elektrik/data şirketleri için hesap oluşturma
- Aylık kiralama yönetimi
- Sistem genel ayarları
- Kullanıcı yönetimi
- Sistem geneli istatistikler

#### 2. Şirket Yetkilisi Paneli
- Personel hesapları oluşturma/yönetimi
- İş planları girişi (checkbox listeleri)
- Mesai başlangıç/bitiş saatleri belirleme
- Günlük iş raporları görüntüleme (pasta grafik + normal grafik)
- Tüm personelden gelen günlük özet raporlar
- Taşeron firma yetkilendirme ayarları

#### 3. Personel Uygulaması
- Mesai başlat/bitir butonları
- Günlük iş planından yapılan işleri seçme (checkbox)
- Her seçilen iş için resim yükleme zorunluluğu
- İş tamamlama yüzdesi gösterimi
- Günlük rapor oluşturma

#### 4. Taşeron Firma Paneli
- Şirket yetkilisinin verdiği izinler dahilinde erişim
- Grafik, resim, personel listesi görüntüleme (yetki bazlı)
- Sınırlı veri erişimi

## 🛠 Teknoloji Stack

### Backend
- **Node.js** + **Express.js**
- **Firebase Firestore** (Veritabanı)
- **Firebase Admin SDK**
- **JWT** (Authentication)
- **Multer** (Dosya yükleme)
- **bcryptjs** (Şifre hashleme)

### Frontend
- **React 18**
- **React Router v6**
- **Tailwind CSS**
- **Axios** (HTTP client)
- **React Hot Toast** (Bildirimler)
- **Heroicons** (İkonlar)
- **Chart.js** (Grafikler)

### PWA Özellikleri
- **Service Worker** (Offline çalışma)
- **Web App Manifest**
- **Push Notifications**
- **Responsive Design**
- **Mobile-First Approach**

## 📦 Kurulum

### Gereksinimler
- Node.js (v16 veya üzeri)
- npm veya yarn
- Firebase projesi

### 1. Projeyi İndirin
```bash
git clone <repository-url>
cd personel-takip-sistemi
```

### 2. Bağımlılıkları Yükleyin
```bash
# Ana proje bağımlılıkları
npm install

# Server bağımlılıkları
cd server && npm install

# Client bağımlılıkları
cd ../client && npm install
```

### 3. Firebase Konfigürasyonu

#### Firebase Console'dan:
1. Yeni bir Firebase projesi oluşturun
2. Firestore Database'i etkinleştirin
3. Service Account key'i indirin
4. Authentication'ı etkinleştirin

#### Environment Variables:
`server/.env` dosyasını düzenleyin:

```env
# Server Configuration
PORT=5000
NODE_ENV=development
CLIENT_URL=http://localhost:3000

# Firebase Configuration
FIREBASE_PROJECT_ID=your-project-id
FIREBASE_PRIVATE_KEY_ID=your-private-key-id
FIREBASE_PRIVATE_KEY="-----BEGIN PRIVATE KEY-----\nyour-private-key\n-----END PRIVATE KEY-----\n"
FIREBASE_CLIENT_EMAIL=your-client-email
FIREBASE_CLIENT_ID=your-client-id
FIREBASE_AUTH_URI=https://accounts.google.com/o/oauth2/auth
FIREBASE_TOKEN_URI=https://oauth2.googleapis.com/token
FIREBASE_AUTH_PROVIDER_X509_CERT_URL=https://www.googleapis.com/oauth2/v1/certs
FIREBASE_CLIENT_X509_CERT_URL=your-client-cert-url

# JWT Secret
JWT_SECRET=your-super-secret-jwt-key-change-this-in-production

# File Upload Configuration
MAX_FILE_SIZE=10485760
UPLOAD_PATH=./uploads
```

### 4. Uygulamayı Başlatın

#### Development Mode:
```bash
# Ana dizinde (hem server hem client'ı başlatır)
npm run dev

# Veya ayrı ayrı:
# Server
cd server && npm run dev

# Client (yeni terminal)
cd client && npm start
```

#### Production Build:
```bash
# Client build
cd client && npm run build

# Server production
cd server && npm start
```

## 🌐 Erişim

- **Frontend**: http://localhost:3000
- **Backend API**: http://localhost:5000
- **API Health Check**: http://localhost:5000/health

## 👥 Demo Hesapları

Sistem test etmek için aşağıdaki demo hesapları kullanabilirsiniz:

- **Admin**: admin@demo.com / 123456
- **Şirket Yetkilisi**: company@demo.com / 123456
- **Personel**: employee@demo.com / 123456
- **Taşeron**: contractor@demo.com / 123456

## 📱 PWA Özellikleri

### Mobil Kurulum
1. Tarayıcıda siteyi açın
2. "Ana ekrana ekle" seçeneğini kullanın
3. Uygulama native app gibi çalışacak

### Offline Çalışma
- Service Worker ile temel sayfalar offline erişilebilir
- Veriler cache'lenir
- Bağlantı geri geldiğinde senkronize olur

## 🔧 API Endpoints

### Authentication
- `POST /api/auth/login` - Kullanıcı girişi
- `POST /api/auth/register` - Kullanıcı kaydı
- `GET /api/auth/verify` - Token doğrulama
- `PUT /api/auth/change-password` - Şifre değiştirme

### Admin
- `GET /api/admin/stats` - Sistem istatistikleri
- `GET /api/admin/companies` - Şirket listesi
- `POST /api/admin/companies` - Şirket oluşturma
- `GET /api/admin/users` - Kullanıcı listesi

### Company
- `GET /api/company/employees` - Personel listesi
- `POST /api/company/employees` - Personel oluşturma
- `POST /api/company/work-plans` - İş planı oluşturma
- `GET /api/company/reports` - Raporlar

### Employee
- `POST /api/employee/start-work` - Mesai başlatma
- `POST /api/employee/end-work` - Mesai bitirme
- `GET /api/employee/work-plan` - İş planı
- `POST /api/employee/complete-task` - Görev tamamlama

### File Upload
- `POST /api/upload/single` - Tek dosya yükleme
- `POST /api/upload/multiple` - Çoklu dosya yükleme

## 🗂 Proje Yapısı

```
personel-takip-sistemi/
├── server/                 # Backend
│   ├── config/            # Konfigürasyon dosyaları
│   ├── middleware/        # Express middleware'ler
│   ├── routes/           # API route'ları
│   ├── uploads/          # Yüklenen dosyalar
│   └── index.js          # Ana server dosyası
├── client/               # Frontend
│   ├── public/          # Statik dosyalar
│   ├── src/
│   │   ├── components/  # React bileşenleri
│   │   ├── contexts/    # React context'leri
│   │   └── App.js       # Ana uygulama
└── package.json         # Ana proje konfigürasyonu
```

## 🔒 Güvenlik

- JWT tabanlı authentication
- Rol bazlı yetkilendirme
- Şifre hashleme (bcrypt)
- Rate limiting
- CORS koruması
- Helmet.js güvenlik başlıkları
- Dosya yükleme güvenliği

## 📊 Veritabanı Şeması

### Collections:
- **users** - Kullanıcı bilgileri
- **companies** - Şirket bilgileri
- **workPlans** - İş planları
- **workReports** - İş raporları
- **workSessions** - Mesai oturumları
- **contractorPermissions** - Taşeron yetkileri

## 🚀 Production Deployment

### Vercel/Netlify (Frontend)
```bash
cd client
npm run build
# Build klasörünü deploy edin
```

### Heroku/Railway (Backend)
```bash
# Heroku CLI ile
heroku create your-app-name
git push heroku main
```

### Environment Variables
Production'da tüm environment variable'ları ayarlamayı unutmayın.

## 🤝 Katkıda Bulunma

1. Fork edin
2. Feature branch oluşturun (`git checkout -b feature/amazing-feature`)
3. Commit edin (`git commit -m 'Add amazing feature'`)
4. Push edin (`git push origin feature/amazing-feature`)
5. Pull Request oluşturun

## 📝 Lisans

Bu proje MIT lisansı altında lisanslanmıştır.

## 📞 İletişim

Herhangi bir sorunuz için lütfen iletişime geçin.

---

**Not**: Bu sistem canlı ortamda kullanıma hazırdır. Firebase konfigürasyonunu tamamladıktan sonra tüm özellikler çalışacaktır.
