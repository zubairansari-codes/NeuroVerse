# NeuroVerse AI Compute Infrastructure Website

> Energy-First AI Data Center | Selaqui, Dehradun, Uttarakhand, India

[![Production Ready](https://img.shields.io/badge/status-production--ready-green)]()
[![Content Audited](https://img.shields.io/badge/content-audited-blue)]()
[![Python 3.12](https://img.shields.io/badge/python-3.12-blue)]()

---

## 🎯 Project Overview

Professional website for NeuroVerse, a ₹105 Crore AI compute and data center infrastructure project. The website is designed for institutional investors, enterprise customers, and government stakeholders.

### Key Features
- ✅ **Production-Ready** - All content audited and corrected
- ✅ **Investor-Safe** - Conservative, defensible language throughout
- ✅ **Responsive Design** - Mobile-first approach using Tailwind CSS
- ✅ **PWA-Enabled** - Progressive Web App capabilities
- ✅ **SEO-Optimized** - Proper meta tags, sitemap, and structured data
- ✅ **Security-Hardened** - Security headers and best practices implemented

---

## 🚀 Quick Start

### Prerequisites
- Python 3.12+ (installed) OR
- Node.js 14+ (optional)

### Running Locally

**Option 1: Python HTTP Server (Recommended)**
```bash
# Navigate to project directory
cd neuroverse

# Start server
python -m http.server 8000

# Open browser to: http://localhost:8000
```

**Option 2: Node.js (if installed)**
```bash
npm install
npm run dev

# Opens automatically at: http://localhost:3000
```

**Option 3: Direct File Access**
Simply open `index.html` in your browser (limited functionality without server).

---

## 📁 Project Structure

```
neuroverse/
├── index.html                  # Homepage
├── package.json                # NPM configuration
│
├── assets/                     # Static assets
│   ├── css/main.css           # Styles
│   └── js/main.js             # Scripts
│
├── pages/                      # All pages
│   ├── about.html
│   ├── compute.html
│   ├── contact.html
│   ├── energy.html
│   ├── industries.html
│   ├── investors.html
│   ├── products.html
│   ├── 404.html
│   └── 500.html
│
├── config/                     # Configuration
│   ├── .htaccess
│   ├── manifest.json
│   ├── robots.txt
│   ├── security.txt
│   ├── sitemap.xml
│   └── sw.js
│
└── docs/                       # Documentation
    ├── README.md
    ├── DEPLOYMENT.md
    ├── SECURITY.md
    ├── PERFORMANCE.md
    ├── AUDIT-CORRECTIONS-FINAL.md
    └── ...
```

See [FOLDER-STRUCTURE.md](FOLDER-STRUCTURE.md) for detailed structure documentation.

---

## 📄 Website Pages

| Page | Purpose | Status |
|------|---------|--------|
| **index.html** | Homepage with project overview | ✅ Ready |
| **energy.html** | Energy architecture & cost model | ✅ Ready |
| **compute.html** | AI compute platform specifications | ✅ Ready |
| **products.html** | Planned service offerings | ✅ Ready |
| **industries.html** | Target industries & use cases | ✅ Ready |
| **investors.html** | Investment information | ✅ Ready |
| **about.html** | Location & company information | ✅ Ready |
| **contact.html** | Contact forms & information | ✅ Ready |

---

## 🔍 Content Audit Status

All content has been professionally audited and corrected:

### ✅ Corrections Applied
- **Energy Costs**: Changed from absolute values to "~₹5.0–5.1/kWh (projected)"
- **PUE Claims**: Updated to "Target PUE ~1.27 (projected)"
- **24-Hour Cycle**: Corrected logic - TES shifts cooling, not compute
- **Phase Status**: All pages show "Under Development" not "Live"
- **Revenue Claims**: All removed
- **Marketing Language**: Removed unsubstantiated claims
- **Disclaimers**: Added comprehensive disclaimer

See [docs/AUDIT-CORRECTIONS-FINAL.md](docs/AUDIT-CORRECTIONS-FINAL.md) for complete audit report.

---

## 🛠️ Technology Stack

- **HTML5** - Semantic markup
- **Tailwind CSS** - Utility-first CSS framework (via CDN)
- **Vanilla JavaScript** - No framework dependencies
- **PWA** - Progressive Web App capabilities
- **Python** - Local development server

---

## 📚 Documentation

| Document | Description |
|----------|-------------|
| [FOLDER-STRUCTURE.md](FOLDER-STRUCTURE.md) | Detailed folder organization |
| [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md) | Production deployment guide |
| [docs/SECURITY.md](docs/SECURITY.md) | Security best practices |
| [docs/PERFORMANCE.md](docs/PERFORMANCE.md) | Performance optimization |
| [docs/LOCAL-SERVER-GUIDE.md](docs/LOCAL-SERVER-GUIDE.md) | Local development guide |
| [docs/AUDIT-CORRECTIONS-FINAL.md](docs/AUDIT-CORRECTIONS-FINAL.md) | Content audit report |

---

## ⚙️ Configuration Files

- **config/.htaccess** - Apache server configuration with security headers
- **config/manifest.json** - PWA manifest for app-like experience
- **config/robots.txt** - Search engine crawler instructions
- **config/sitemap.xml** - SEO sitemap for search engines
- **config/security.txt** - Security contact information
- **config/sw.js** - Service worker for offline capabilities

---

## 🎨 Design System

### Colors
- **Void**: `#050505` - Primary background
- **Rack**: `#121212` - Secondary background
- **Compute**: `#00F0FF` - Primary accent (cyan)
- **Energy**: `#FFD700` - Secondary accent (gold)
- **Surface**: `#1a1a1a` - Card backgrounds
- **Muted**: `#A1A1AA` - Text muted

### Typography
- **Heading**: Space Grotesk
- **Body**: Inter
- **Mono**: JetBrains Mono

---

## 🔒 Security Features

- ✅ Security headers configured
- ✅ Content Security Policy (CSP)
- ✅ XSS protection
- ✅ Clickjacking protection
- ✅ HTTPS enforcement ready
- ✅ Security.txt file included

---

## 📈 Performance

- ✅ Optimized CSS delivery
- ✅ Lazy loading images
- ✅ Minified assets
- ✅ CDN for Tailwind CSS
- ✅ Service worker caching
- ✅ Target PUE ~1.27 (website performance, not data center)

---

## 🚢 Deployment

### Pre-Deployment Checklist
1. Review [docs/PRODUCTION-CHECKLIST.md](docs/PRODUCTION-CHECKLIST.md)
2. Test all pages locally
3. Verify all links work
4. Check mobile responsiveness
5. Run Lighthouse audit
6. Update sitemap.xml with production URLs

### Deployment Options
- **Static Hosting**: Netlify, Vercel, GitHub Pages
- **Traditional Hosting**: Apache, Nginx
- **CDN**: Cloudflare, AWS CloudFront

See [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md) for detailed instructions.

---

## 🧪 Testing

```bash
# Run local server
python -m http.server 8000

# Test pages
- Homepage: http://localhost:8000
- Energy: http://localhost:8000/pages/energy.html
- Compute: http://localhost:8000/pages/compute.html
- etc.
```

---

## 📞 Support & Contact

For questions about the website or project:
- **Email**: info@neuroverse.in
- **Investors**: invest@neuroverse.in
- **Sales**: sales@neuroverse.in

---

## 📝 License

MIT License - See LICENSE file for details

---

## 🏗️ Project Status

**Current Phase**: Phase-1 Under Development  
**Website Status**: Production-Ready  
**Last Updated**: January 22, 2026  
**Content Audit**: Complete ✅  
**Folder Organization**: Complete ✅  

---

## 🎯 Target Audience

- Infrastructure investors
- Private equity & debt funds
- Banks & NBFCs
- Government & PSU stakeholders
- Enterprise customers (future)

---

**Built with precision for institutional credibility** 🚀
