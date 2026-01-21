# NeuroVerse Website - Visual Folder Structure

## 📊 Complete Directory Tree

```
neuroverse/
│
├── 📄 index.html                    # Homepage (root for easy access)
├── 📦 package.json                  # NPM dependencies & scripts
├── 🚫 .gitignore                    # Git exclusions
├── 📖 README.md                     # Main project documentation
├── 📋 FOLDER-STRUCTURE.md           # Folder organization guide
└── 📊 STRUCTURE-VISUAL.md           # This file
│
├── 🎨 assets/                       # Static Assets
│   ├── 🎨 css/
│   │   └── main.css                # Main stylesheet (Tailwind + custom)
│   └── ⚡ js/
│       └── main.js                 # Main JavaScript (navigation, forms, etc.)
│
├── 📄 pages/                        # HTML Pages
│   ├── about.html                  # About & Location
│   ├── compute.html                # AI Compute Platform
│   ├── contact.html                # Contact & Partnership
│   ├── energy.html                 # Energy Architecture
│   ├── industries.html             # Industries & Use Cases
│   ├── investors.html              # Investment Information
│   ├── products.html               # Product Portfolio
│   ├── 404.html                    # 404 Error Page
│   └── 500.html                    # 500 Error Page
│
├── ⚙️ config/                       # Configuration Files
│   ├── .htaccess                   # Apache server config + security headers
│   ├── manifest.json               # PWA manifest
│   ├── robots.txt                  # Search engine rules
│   ├── security.txt                # Security contact info
│   ├── sitemap.xml                 # SEO sitemap
│   └── sw.js                       # Service worker (PWA)
│
├── 📚 docs/                         # Documentation
│   ├── README.md                   # Project overview
│   ├── DEPLOYMENT.md               # Deployment guide
│   ├── SECURITY.md                 # Security best practices
│   ├── PERFORMANCE.md              # Performance optimization
│   ├── PRODUCTION-CHECKLIST.md     # Pre-launch checklist
│   ├── CORRECTIONS-APPLIED.md      # Content corrections log
│   ├── AUDIT-CORRECTIONS-FINAL.md  # Final audit report
│   └── LOCAL-SERVER-GUIDE.md       # Local development guide
│
└── 🔧 .vscode/                      # VS Code Settings
    └── settings.json               # Editor configuration
```

---

## 🗂️ File Count Summary

| Category | Count | Purpose |
|----------|-------|---------|
| **HTML Pages** | 10 | Website pages (1 root + 9 in /pages/) |
| **CSS Files** | 1 | Main stylesheet |
| **JS Files** | 1 | Main JavaScript |
| **Config Files** | 6 | Server & PWA configuration |
| **Documentation** | 8 | Guides, audits, checklists |
| **Total Files** | ~30 | Complete website |

---

## 📏 File Sizes (Approximate)

```
index.html              ~25 KB   ████████░░
pages/energy.html       ~30 KB   ██████████
pages/compute.html      ~28 KB   █████████░
pages/investors.html    ~32 KB   ███████████
pages/products.html     ~26 KB   ████████░░
pages/industries.html   ~27 KB   █████████░
pages/about.html        ~24 KB   ████████░░
pages/contact.html      ~22 KB   ███████░░░
assets/css/main.css     ~15 KB   █████░░░░░
assets/js/main.js       ~8 KB    ███░░░░░░░
```

---

## 🔗 File Relationships

### Homepage (index.html)
```
index.html
├── → assets/css/main.css
├── → assets/js/main.js
├── → pages/energy.html
├── → pages/compute.html
├── → pages/products.html
├── → pages/industries.html
├── → pages/investors.html
├── → pages/about.html
└── → pages/contact.html
```

### Page Files (pages/*.html)
```
pages/[any].html
├── → ../assets/css/main.css
├── → ../assets/js/main.js
├── → ../index.html (home)
└── → [other-page].html (same folder)
```

### Configuration Files
```
config/
├── .htaccess          → Server configuration
├── manifest.json      → PWA settings
├── sw.js             → Caches assets/*, pages/*
├── robots.txt        → SEO rules
├── sitemap.xml       → All page URLs
└── security.txt      → Security contact
```

---

## 🎯 Access Patterns

### From Root (index.html)
```
CSS:    assets/css/main.css
JS:     assets/js/main.js
Pages:  pages/about.html
```

### From Pages (pages/*.html)
```
CSS:    ../assets/css/main.css
JS:     ../assets/js/main.js
Home:   ../index.html
Pages:  about.html (same folder)
```

### From Config (config/*)
```
Referenced by:  index.html, pages/*.html
Served by:      Web server root
```

---

## 📦 Deployment Structure

### Development
```
neuroverse/
├── All files as shown above
└── Run: python -m http.server 8000
```

### Production
```
production/
├── index.html
├── assets/
├── pages/
├── config/
└── (docs/ optional - can be excluded)
```

---

## 🔄 Migration Path

### Before (Old Structure)
```
neuroverse/
├── index.html
├── about.html
├── compute.html
├── ...
├── css/main.css
├── js/main.js
├── README.md
├── DEPLOYMENT.md
└── ...
```

### After (New Structure)
```
neuroverse/
├── index.html
├── assets/
│   ├── css/main.css
│   └── js/main.js
├── pages/
│   ├── about.html
│   ├── compute.html
│   └── ...
├── config/
│   └── ...
└── docs/
    ├── README.md
    ├── DEPLOYMENT.md
    └── ...
```

---

## 🎨 Visual Flow

```
┌─────────────────────────────────────────────────────────┐
│                     NEUROVERSE ROOT                      │
│                     (index.html)                         │
└─────────────────────────────────────────────────────────┘
                            │
        ┌───────────────────┼───────────────────┐
        │                   │                   │
        ▼                   ▼                   ▼
┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│   ASSETS/    │    │   PAGES/     │    │   CONFIG/    │
│              │    │              │    │              │
│ • CSS        │    │ • About      │    │ • .htaccess  │
│ • JS         │    │ • Compute    │    │ • manifest   │
│              │    │ • Energy     │    │ • robots.txt │
│              │    │ • Products   │    │ • sitemap    │
│              │    │ • Industries │    │ • sw.js      │
│              │    │ • Investors  │    │              │
│              │    │ • Contact    │    │              │
│              │    │ • 404/500    │    │              │
└──────────────┘    └──────────────┘    └──────────────┘
        │                   │                   │
        └───────────────────┼───────────────────┘
                            │
                            ▼
                    ┌──────────────┐
                    │    DOCS/     │
                    │              │
                    │ • README     │
                    │ • DEPLOYMENT │
                    │ • SECURITY   │
                    │ • AUDIT      │
                    └──────────────┘
```

---

## 📊 Folder Size Distribution

```
Total Project Size: ~500 KB

assets/         ~25 KB   █████░░░░░░░░░░░░░░░
pages/          ~220 KB  ████████████████████████████████████████████
config/         ~15 KB   ███░░░░░░░░░░░░░░░░░
docs/           ~240 KB  ████████████████████████████████████████████████
```

---

## ✅ Organization Benefits

| Benefit | Description |
|---------|-------------|
| 🎯 **Clarity** | Each folder has a clear, single purpose |
| 📦 **Scalability** | Easy to add new pages, assets, or docs |
| 🔍 **Discoverability** | Intuitive structure for new developers |
| 🚀 **Performance** | Optimized asset loading paths |
| 🛡️ **Security** | Config files separated from content |
| 📱 **Maintainability** | Easy to update and manage |
| 🎨 **Professional** | Industry-standard organization |

---

## 🔧 Quick Navigation

```bash
# View structure
tree -L 2

# Count files
find . -type f | wc -l

# Find HTML files
find . -name "*.html"

# Find documentation
ls docs/

# Check assets
ls assets/css/ assets/js/
```

---

**Last Updated**: January 22, 2026  
**Status**: Fully Organized ✅
