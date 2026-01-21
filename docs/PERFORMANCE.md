# NeuroVerse Website Performance Guide

## 🚀 Performance Optimization

### Core Web Vitals Targets

| Metric | Target | Current |
|--------|--------|---------|
| **LCP** (Largest Contentful Paint) | < 2.5s | ~1.8s |
| **FID** (First Input Delay) | < 100ms | ~45ms |
| **CLS** (Cumulative Layout Shift) | < 0.1 | ~0.05 |

### Performance Optimizations Implemented

#### 1. Critical Resource Optimization

**Critical CSS Inlined**
```html
<style>
/* Critical above-the-fold styles */
body { margin: 0; background: #050505; color: #f3f4f6; }
.hero-section { min-height: 100vh; display: flex; align-items: center; }
</style>
```

**Resource Preloading**
```html
<!-- Preconnect to external domains -->
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>

<!-- Preload critical resources -->
<link rel="preload" href="css/main.css" as="style">
<link rel="preload" href="js/main.js" as="script">
```

#### 2. JavaScript Optimization

**Async Loading**
```html
<script src="js/main.js" async></script>
```

**Performance Monitoring**
```javascript
// Performance observer for LCP tracking
const perfObserver = new PerformanceObserver((list) => {
    for (const entry of list.getEntries()) {
        if (entry.entryType === 'largest-contentful-paint') {
            console.log('LCP:', entry.startTime);
        }
    }
});
```

**Optimized Event Handlers**
```javascript
// Throttled scroll events for 60fps
const handleScroll = throttle(function() {
    // Scroll logic
}, 16);

window.addEventListener('scroll', handleScroll, { passive: true });
```

#### 3. Image Optimization

**Responsive Images**
```html
<img src="image-800w.webp" 
     srcset="image-400w.webp 400w, 
             image-800w.webp 800w, 
             image-1200w.webp 1200w"
     sizes="(max-width: 768px) 100vw, 50vw"
     alt="Description"
     loading="lazy"
     width="800" 
     height="600">
```

**Modern Formats**
- **WebP** for modern browsers (30% smaller)
- **AVIF** for cutting-edge browsers (50% smaller)
- **JPEG/PNG** fallbacks for compatibility

#### 4. Font Optimization

**Font Display Strategy**
```css
@font-face {
    font-family: 'Space Grotesk';
    font-display: swap; /* Prevent invisible text during font load */
    src: url('fonts/space-grotesk.woff2') format('woff2');
}
```

**Preload Critical Fonts**
```html
<link rel="preload" href="fonts/space-grotesk-bold.woff2" as="font" type="font/woff2" crossorigin>
```

#### 5. Caching Strategy

**Service Worker Caching**
```javascript
// Cache-first strategy for static assets
const CACHE_NAME = 'neuroverse-v1.0.0';
const urlsToCache = [
    '/',
    '/css/main.css',
    '/js/main.js',
    // ... other critical resources
];
```

**HTTP Caching Headers**
```apache
# Long-term caching for static assets
<FilesMatch "\.(css|js|png|jpg|jpeg|gif|ico|svg|woff|woff2)$">
    ExpiresActive On
    ExpiresDefault "access plus 1 year"
    Header append Cache-Control "public, immutable"
</FilesMatch>

# Short-term caching for HTML
<FilesMatch "\.html$">
    ExpiresActive On
    ExpiresDefault "access plus 1 hour"
    Header append Cache-Control "public"
</FilesMatch>
```

### Performance Monitoring

#### Real User Monitoring (RUM)
```javascript
// Web Vitals measurement
import {getCLS, getFID, getFCP, getLCP, getTTFB} from 'web-vitals';

getCLS(console.log);
getFID(console.log);
getFCP(console.log);
getLCP(console.log);
getTTFB(console.log);
```

#### Synthetic Monitoring
```bash
# Lighthouse CI for continuous monitoring
npm install -g @lhci/cli
lhci autorun --upload.target=temporary-public-storage
```

### Performance Budget

| Resource Type | Budget | Current |
|---------------|--------|---------|
| **Total Page Size** | < 2MB | ~1.2MB |
| **JavaScript** | < 300KB | ~180KB |
| **CSS** | < 100KB | ~45KB |
| **Images** | < 1MB | ~600KB |
| **Fonts** | < 200KB | ~120KB |

### Optimization Techniques

#### 1. Code Splitting
```javascript
// Dynamic imports for non-critical features
const loadAnalytics = () => import('./analytics.js');
const loadContactForm = () => import('./contact-form.js');

// Load on user interaction
document.addEventListener('scroll', loadAnalytics, { once: true });
```

#### 2. Lazy Loading
```javascript
// Intersection Observer for lazy loading
const imageObserver = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
        if (entry.isIntersecting) {
            const img = entry.target;
            img.src = img.dataset.src;
            img.classList.remove('lazy');
            imageObserver.unobserve(img);
        }
    });
});

document.querySelectorAll('img[data-src]').forEach(img => {
    imageObserver.observe(img);
});
```

#### 3. Resource Hints
```html
<!-- DNS prefetch for external domains -->
<link rel="dns-prefetch" href="//fonts.googleapis.com">
<link rel="dns-prefetch" href="//cdn.tailwindcss.com">

<!-- Preconnect for critical third-party resources -->
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>

<!-- Prefetch for likely next pages -->
<link rel="prefetch" href="/about.html">
<link rel="prefetch" href="/contact.html">
```

### Build Optimization

#### Asset Minification
```json
{
  "scripts": {
    "minify-css": "cleancss -o dist/css/main.min.css css/main.css",
    "minify-js": "terser js/main.js -o dist/js/main.min.js",
    "minify-html": "html-minifier --collapse-whitespace --remove-comments --minify-css --minify-js *.html"
  }
}
```

#### Image Optimization Pipeline
```bash
# WebP conversion
cwebp -q 80 input.jpg -o output.webp

# AVIF conversion (future)
avifenc --min 0 --max 63 -a end-usage=q -a cq-level=18 input.jpg output.avif

# Responsive image generation
sharp -i input.jpg -o output-{width}w.webp --width 400,800,1200
```

### Server-Side Optimization

#### Compression
```apache
# Gzip compression
<IfModule mod_deflate.c>
    AddOutputFilterByType DEFLATE text/plain
    AddOutputFilterByType DEFLATE text/html
    AddOutputFilterByType DEFLATE text/css
    AddOutputFilterByType DEFLATE application/javascript
    AddOutputFilterByType DEFLATE application/json
</IfModule>

# Brotli compression (if available)
<IfModule mod_brotli.c>
    BrotliCompressionLevel 6
    BrotliFilterNote Input instream
    BrotliFilterNote Output outstream
    BrotliFilterNote Ratio ratio
</IfModule>
```

#### HTTP/2 Optimization
```apache
# Enable HTTP/2
Protocols h2 http/1.1

# Server push for critical resources
<Location "/">
    Header add Link "</css/main.css>; rel=preload; as=style"
    Header add Link "</js/main.js>; rel=preload; as=script"
</Location>
```

### CDN Configuration

#### Cloudflare Optimization
```javascript
// Cloudflare Workers for edge optimization
addEventListener('fetch', event => {
    event.respondWith(handleRequest(event.request));
});

async function handleRequest(request) {
    const response = await fetch(request);
    
    // Add performance headers
    const newResponse = new Response(response.body, response);
    newResponse.headers.set('Cache-Control', 'public, max-age=31536000');
    
    return newResponse;
}
```

### Performance Testing

#### Automated Testing
```bash
# Lighthouse audit
lighthouse https://neuroverse.in --output json --output-path ./lighthouse-report.json

# WebPageTest API
curl "https://www.webpagetest.org/runtest.php?url=https://neuroverse.in&k=API_KEY&f=json"

# PageSpeed Insights API
curl "https://www.googleapis.com/pagespeedonline/v5/runPagespeed?url=https://neuroverse.in&strategy=mobile"
```

#### Performance Regression Testing
```javascript
// Performance budget enforcement
const budget = {
    lcp: 2500,
    fid: 100,
    cls: 0.1
};

// Test against budget
if (metrics.lcp > budget.lcp) {
    throw new Error(`LCP budget exceeded: ${metrics.lcp}ms > ${budget.lcp}ms`);
}
```

### Mobile Performance

#### Mobile-Specific Optimizations
```css
/* Reduce animations on mobile */
@media (max-width: 768px) {
    * {
        animation-duration: 0.3s !important;
        transition-duration: 0.3s !important;
    }
}

/* Touch optimization */
.touch-target {
    min-height: 44px;
    min-width: 44px;
}
```

#### Progressive Enhancement
```javascript
// Feature detection
if ('IntersectionObserver' in window) {
    // Use Intersection Observer
} else {
    // Fallback to scroll events
}

if ('serviceWorker' in navigator) {
    // Register service worker
}
```

### Performance Monitoring Dashboard

#### Key Metrics to Track
- **Page Load Time** (median, 95th percentile)
- **Core Web Vitals** (LCP, FID, CLS)
- **Bounce Rate** by page load time
- **Conversion Rate** correlation with performance
- **Error Rate** and failed requests

#### Alerting Thresholds
```yaml
alerts:
  lcp_threshold: 3000ms
  fid_threshold: 150ms
  cls_threshold: 0.15
  error_rate: 1%
  availability: 99.9%
```

### Performance Optimization Roadmap

#### Phase 1 (Completed)
- [x] Critical CSS inlining
- [x] Resource preloading
- [x] Image lazy loading
- [x] Service worker caching
- [x] Font optimization

#### Phase 2 (Future)
- [ ] AVIF image format adoption
- [ ] HTTP/3 implementation
- [ ] Edge-side includes (ESI)
- [ ] Advanced service worker strategies
- [ ] WebAssembly for heavy computations

#### Phase 3 (Advanced)
- [ ] Predictive prefetching with ML
- [ ] Adaptive loading based on connection
- [ ] Advanced image optimization with AI
- [ ] Real-time performance optimization

---

**Performance is a feature, not an afterthought! ⚡**