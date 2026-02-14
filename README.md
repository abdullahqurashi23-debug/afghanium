<div align="center">

# 🌙 AFGHANIUM

### A Modern Donation Platform for Afghan Humanitarian Relief

[![React](https://img.shields.io/badge/React-19.2-61DAFB?style=for-the-badge&logo=react&logoColor=white)](https://reactjs.org/)
[![Vite](https://img.shields.io/badge/Vite-7.2-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vitejs.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.4-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white)](https://supabase.com/)
[![Stripe](https://img.shields.io/badge/Stripe-Payments-635BFF?style=for-the-badge&logo=stripe&logoColor=white)](https://stripe.com/)

<br/>

**🇦🇫 Empowering lives through transparent, secure, and accessible donations.**

[Live Demo](https://afghanium.vercel.app) · [Report Bug](https://github.com/abdullahqurashi23-debug/afghanium/issues) · [Request Feature](https://github.com/abdullahqurashi23-debug/afghanium/issues)

<br/>

<img src="public/cover-photo.png" alt="AFGHANIUM Platform Preview" width="90%" />

</div>

<br/>

---

## 📌 Table of Contents

- [About](#-about)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Architecture](#-architecture)
- [Getting Started](#-getting-started)
- [Project Structure](#-project-structure)
- [Payment Methods](#-payment-methods)
- [Multi-Language Support](#-multi-language-support)
- [Admin Dashboard](#-admin-dashboard)
- [Screenshots](#-screenshots)
- [Contributing](#-contributing)
- [License](#-license)
- [Contact](#-contact)

---

## 🌟 About

**AFGHANIUM** is a full-featured, transparent donation platform designed to connect donors worldwide with Afghan humanitarian causes. Built with modern web technologies, it provides a seamless experience for making donations, tracking their impact, and ensuring every contribution reaches those in need.

> *"Transparency is the foundation of trust. Every donation tells a story."*

---

## ✨ Features

<table>
<tr>
<td width="50%">

### 🎯 Core Features
- 🏥 **10 Humanitarian Departments** — Orphans, widows, education, medical aid & more
- 💳 **Multiple Payment Methods** — Stripe, PayPal, Crypto & Bank Transfer
- 🔍 **Donation Tracking** — Track by unique ID (`AFG-XXXXXX`) or donor name
- 📊 **Live Statistics** — Real-time donation counters and impact metrics
- 🛡️ **Admin Dashboard** — Full control panel for managing donations

</td>
<td width="50%">

### 🎨 User Experience
- 🌐 **Multi-Language** — English, Dari & Pashto
- 📱 **Fully Responsive** — Beautiful on all devices
- 🎭 **Afghan-Inspired Design** — Culturally authentic color palette
- ⚡ **Lightning Fast** — Built on Vite for optimal performance
- 📸 **Impact Proofs** — Visual documentation of donation impact

</td>
</tr>
</table>

---

## 🛠️ Tech Stack

<div align="center">

| Category | Technology |
|:--------:|:----------:|
| **Frontend** | React 19 + JavaScript |
| **Build Tool** | Vite 7 |
| **Styling** | Tailwind CSS 3.4 |
| **Database** | Supabase (PostgreSQL) |
| **Authentication** | Supabase Auth |
| **File Storage** | Supabase Storage |
| **Payments** | Stripe · PayPal · Crypto |
| **Routing** | React Router v7 |
| **Charts** | Recharts |
| **Icons** | Lucide React |
| **i18n** | i18next + react-i18next |
| **Forms** | React Hook Form |
| **PDF** | jsPDF |

</div>

---

## 🏗️ Architecture

```
┌────────────────────────────────────────────────────────┐
│                    AFGHANIUM Platform                   │
├──────────────┬──────────────┬──────────────────────────┤
│   Frontend   │   Backend    │       Services           │
│              │              │                          │
│  React 19    │  Supabase    │  Stripe (Payments)       │
│  Vite 7      │  PostgreSQL  │  PayPal (Payments)       │
│  Tailwind    │  Auth        │  Crypto Wallets          │
│  Router v7   │  Storage     │  Bank Transfer           │
│  Recharts    │  Real-time   │  i18n (3 Languages)      │
└──────────────┴──────────────┴──────────────────────────┘
```

---

## 🚀 Getting Started

### Prerequisites

- **Node.js** ≥ 18
- **npm** ≥ 9
- A [Supabase](https://supabase.com) account (free tier works)

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/abdullahqurashi23-debug/afghanium.git

# 2. Navigate to project
cd afghanium

# 3. Install dependencies
npm install

# 4. Set up environment variables
cp .env.example .env
# Edit .env with your Supabase credentials
```

### Environment Variables

Create a `.env` file in the root directory:

```env
# Supabase (Required)
VITE_SUPABASE_URL=your_supabase_project_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key

# Stripe (Optional)
VITE_STRIPE_PUBLISHABLE_KEY=your_stripe_key

# PayPal (Optional)
VITE_PAYPAL_CLIENT_ID=your_paypal_client_id

# Crypto Wallets (Optional)
VITE_CRYPTO_WALLET_BTC=your_btc_address
VITE_CRYPTO_WALLET_ETH=your_eth_address
VITE_CRYPTO_WALLET_USDT=your_usdt_address
VITE_CRYPTO_WALLET_USDC=your_usdc_address

# Bank Transfer (Optional)
VITE_BANK_NAME=Your Bank Name
VITE_BANK_IBAN=Your IBAN Number
VITE_BANK_SWIFT=Your SWIFT Code
VITE_BANK_ACCOUNT_NAME=Account Holder Name
```

### Run Development Server

```bash
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser.

### Build for Production

```bash
npm run build
npm run preview
```

---

## 📁 Project Structure

```
afghanium/
├── public/
│   ├── locales/              # Translation files (en, dari, pashto)
│   ├── cover-photo.png       # Hero images
│   └── logo.jpg              # Brand logo
├── src/
│   ├── components/
│   │   ├── Admin/            # Admin dashboard components
│   │   │   ├── AdminDashboard.jsx
│   │   │   ├── AdminLogin.jsx
│   │   │   ├── AdminStats.jsx
│   │   │   ├── Charts/
│   │   │   ├── DailyReport.jsx
│   │   │   ├── DonationsList.jsx
│   │   │   └── ImpactList.jsx
│   │   ├── Hero.jsx          # Landing hero section
│   │   ├── Navbar.jsx        # Navigation bar
│   │   ├── Footer.jsx        # Site footer
│   │   ├── Departments.jsx   # Department cards
│   │   ├── StatsSection.jsx  # Live statistics
│   │   ├── TopDonors.jsx     # Donor leaderboard
│   │   └── ...               # Other UI components
│   ├── pages/
│   │   ├── Home.jsx          # Landing page
│   │   ├── Donate.jsx        # Donation form
│   │   ├── TrackDonation.jsx # Track donations
│   │   ├── ImpactStories.jsx # Impact gallery
│   │   ├── About.jsx         # About us
│   │   ├── DepartmentsPage.jsx
│   │   ├── AdminPage.jsx     # Admin panel
│   │   └── ...               # Other pages
│   ├── contexts/             # React contexts
│   ├── hooks/                # Custom hooks
│   ├── supabase/             # Supabase client & services
│   ├── services/             # Payment services
│   ├── utils/                # Utility functions
│   └── App.jsx               # Root component
├── .env                      # Environment variables (not tracked)
├── index.html                # Entry HTML
├── vite.config.js            # Vite configuration
├── tailwind.config.js        # Tailwind configuration
└── package.json
```

---

## 💳 Payment Methods

<div align="center">

| Method | Status | Description |
|:------:|:------:|:-----------:|
| 💳 **Stripe** | ✅ Ready | Visa, Mastercard via Stripe Checkout |
| 🅿️ **PayPal** | ✅ Ready | PayPal account & card payments |
| ₿ **Bitcoin** | ✅ Ready | Direct BTC wallet transfer |
| ⟠ **Ethereum** | ✅ Ready | ETH & ERC-20 tokens |
| 💵 **USDT/USDC** | ✅ Ready | Stablecoin donations |
| 🏦 **Bank Transfer** | ✅ Ready | International wire transfer |

</div>

---

## 🌐 Multi-Language Support

The platform supports **three languages** for maximum accessibility:

- 🇬🇧 **English** — Fully translated
- 🇦🇫 **Dari (دری)** — Native Afghan Persian
- 🇦🇫 **Pashto (پښتو)** — Native Afghan Pashto

Translation files are located in `/public/locales/`.

---

## 🔐 Admin Dashboard

Access the admin panel at `/admin` with Supabase-authenticated credentials.

**Admin Features:**
- 📊 Dashboard with donation analytics & charts
- 📋 Manage all donations (approve, reject, update status)
- 📸 Upload impact proof photos
- 💬 Inbox for donor messages
- 🚨 Emergency campaign management
- 📈 Daily reports & statistics
- ⚙️ Platform settings

---

## 📸 Screenshots

<div align="center">

| Home Page | Departments |
|:---------:|:----------:|
| <img src="public/cover-photo.png" width="400"/> | <img src="public/Deparments.jpg" width="400"/> |

| Donation Page | Track Donation |
|:------------:|:--------------:|
| <img src="public/Donation.png" width="400"/> | <img src="public/Track.jpg" width="400"/> |

| Impact Stories | About Us |
|:-------------:|:--------:|
| <img src="public/Impect-Stories.jpg" width="400"/> | <img src="public/About As.png" width="400"/> |

| Contact | FAQ |
|:-------:|:---:|
| <img src="public/Contact.png" width="400"/> | <img src="public/FAQ.png" width="400"/> |

</div>

---

## 🎨 Color Palette

<div align="center">

| Color | Hex | Usage |
|:-----:|:---:|:-----:|
| 🟢 Emerald Green | `#3A9D58` | Primary actions & branding |
| 🌿 Pale Sage | `#C4D7C4` | Backgrounds & cards |
| 🏆 Accent Gold | `#D4AF37` | Highlights & badges |
| 🌲 Dark Green | `#1F5130` | Headers & footers |

</div>

---

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. **Fork** the repository
2. **Create** a feature branch (`git checkout -b feature/amazing-feature`)
3. **Commit** your changes (`git commit -m 'Add amazing feature'`)
4. **Push** to the branch (`git push origin feature/amazing-feature`)
5. **Open** a Pull Request

---

## 📄 License

© 2024 **AFGHANIUM**. All rights reserved.

---

## 📬 Contact

<div align="center">

**Abdullah Qurashi** — Developer

[![GitHub](https://img.shields.io/badge/GitHub-abdullahqurashi23--debug-181717?style=for-the-badge&logo=github)](https://github.com/abdullahqurashi23-debug)
[![Email](https://img.shields.io/badge/Email-abdullahqurashi23@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:abdullahqurashi23@gmail.com)

---

<br/>

**If this project helped you, please consider giving it a ⭐**

<br/>

*Built with ❤️ for Afghanistan*

</div>
