# NeuroVerse Website - Organized Folder Structure

## 📁 Project Structure

```
neuroverse/
├── index.html                  # Main homepage (root level for easy access)
├── package.json                # NPM configuration
├── .gitignore                  # Git ignore rules
│
├── assets/                     # Static assets
│   ├── css/
│   │   └── main.css           # Main stylesheet
│   └── js/
│       └── main.js            # Main JavaScript file
│
├── pages/                      # All HTML pages (except index)
│   ├── about.html             # About & Location page
│   ├── compute.html           # AI Compute Platform page
│   ├── contact.html           # Contact & Partnership page
│   ├── energy.html            # Energy Architecture page
│   ├── industries.html        # Industries & Use Cases page
│   ├── investors.html         # Investors page
│   ├── products.html          # Product Portfolio page
│   ├── 404.html               # 404 Error page
│   └── 500.html               # 500 Error page
│
├── config/                     # Configuration files
│   ├── .htaccess              # Apache server configuration
│   ├── manifest.json          # PWA manifest
│   ├── robots.txt             # Search engine crawler rules
│   ├── security.txt           # Security contact information
│   ├── sitemap.xml            # SEO sitemap
│   └── sw.js                  # Service worker for PWA
│
├── docs/                       # Documentation
│   ├── README.md              # Project overview
│   ├── DEPLOYMENT.md          # Deployment guide
│   ├── SECURITY.md            # Security best practices
│   ├── PERFORMANCE.md         # Performance optimization guide
│   ├── PRODUCTION-CHECKLIST.md # Pre-launch checklist
│   ├── CORRECTIONS-APPLIED.md  # Content corrections log
│   ├── AUDIT-CORRECTIONS-FINAL.md # Final audit report
│   └── LOCAL-SERVER-GUIDE.md  # Local development guide
│
└── .vscode/                    # VS Code settings
    └── settings.json          # Editor configuration
```

---

## 🎯 Folder Purpose

### `/` (Root)
- **index.html** - Homepage kept at root for standard web convention
- **package.json** - NPM dependencies and scripts
- **.gitignore** - Version control exclusions

### `/assets/`
All static assets organized by type:
- **css/** - Stylesheets
- **js/** - JavaScript files
- Future: **images/**, **fonts/**, **icons/**

### `/pages/`
All HTML pages except the homepage:
- Keeps root directory clean
- Easy to navigate and maintain
- Clear separation of concerns

### `/config/`
Configuration and meta files:
- Server configuration (.htaccess)
- PWA configuration (manifest.json, sw.js)
- SEO files (robots.txt, sitemap.xml)
- Security files (security.txt)

### `/docs/`
All documentation files:
- Project documentation
- Deployment guides
- Security and performance docs
- Audit reports and checklists

---

## 🔗 Path Updates Required

### In HTML Files

**CSS Links** (in all HTML files):
```html
<!-- OLD -->
<link rel="stylesheet" href="css/main.css">

<!-- NEW -->
<link rel="stylesheet" href="assets/css/main.css">  <!-- For index.html -->
<link rel="stylesheet" href="../assets/css/main.css">  <!-- For pages/*.html -->
```

**JavaScript Links** (in all HTML files):
```html
<!-- OLD -->
<script src="js/main.js"></script>

<!-- NEW -->
<script src="assets/js/main.js"></script>  <!-- For index.html -->
<script src="../assets/js/main.js"></script>  <!-- For pages/*.html -->
```

**Page Links** (in navigation):
```html
<!-- OLD -->
<a href="about.html">About</a>

<!-- NEW (from index.html) -->
<a href="pages/about.html">About</a>

<!-- NEW (from pages/*.html) -->
<a href="about.html">About</a>  <!-- Same folder -->
<a href="../index.html">Home</a>  <!-- Back to root -->
```

---

## 🚀 Running the Website

### Option 1: Python HTTP Server (Recommended)
```bash
# From project root
python -m http.server 8000

# Access at: http://localhost:8000
```

### Option 2: Node.js (if installed)
```bash
npm install
npm run dev

# Access at: http://localhost:3000
```

### Option 3: Direct File Access
Simply open `index.html` in your browser (some features may not work without a server).

---

## 📝 Benefits of This Structure

✅ **Clean Root Directory** - Only essential files at root level
✅ **Logical Organization** - Files grouped by purpose
✅ **Scalable** - Easy to add new assets, pages, or docs
✅ **Professional** - Industry-standard folder structure
✅ **Maintainable** - Clear separation of concerns
✅ **SEO-Friendly** - Proper sitemap and robots.txt location
✅ **Developer-Friendly** - Easy to navigate and understand

---

## 🔄 Migration Checklist

- [✅] Created organized folder structure
- [✅] Moved all documentation to `/docs/`
- [✅] Moved all pages to `/pages/`
- [✅] Moved assets to `/assets/css/` and `/assets/js/`
- [✅] Moved config files to `/config/`
- [ ] Update all HTML file paths (CSS, JS, navigation links)
- [ ] Test all pages locally
- [ ] Verify all links work correctly
- [ ] Update deployment scripts if needed

---

## ⚠️ Important Notes

1. **Path Updates Required**: All HTML files need path updates for CSS, JS, and navigation links
2. **Server Configuration**: Update `.htaccess` paths if using Apache
3. **Service Worker**: Update `sw.js` cache paths to reflect new structure
4. **Sitemap**: Update `sitemap.xml` URLs to include `/pages/` prefix

---

## 📚 Next Steps

1. **Update Paths**: Run the path update script (see below)
2. **Test Locally**: Verify all pages load correctly
3. **Update Documentation**: Ensure all docs reference correct paths
4. **Deploy**: Follow `docs/DEPLOYMENT.md` for production deployment

---

**Last Updated**: January 22, 2026
**Status**: Folder structure organized, path updates required
