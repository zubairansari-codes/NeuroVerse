# NeuroVerse Website Deployment Guide

## 🚀 Production Deployment Checklist

### Pre-Deployment

- [ ] **Code Review**: All changes reviewed and approved
- [ ] **Testing**: Manual and automated tests passed
- [ ] **Performance**: Lighthouse audit score 95+
- [ ] **Security**: Security headers and SSL configured
- [ ] **Content**: All content reviewed and approved
- [ ] **Analytics**: Tracking codes configured
- [ ] **Backup**: Current site backed up

### Domain & DNS Configuration

1. **Domain Setup**
   ```
   Primary: neuroverse.in
   WWW: www.neuroverse.in (redirect to primary)
   ```

2. **DNS Records**
   ```
   A     @           [SERVER_IP]
   CNAME www         neuroverse.in
   TXT   @           "v=spf1 include:_spf.google.com ~all"
   MX    @           10 mx.google.com
   ```

3. **SSL Certificate**
   - Install SSL certificate (Let's Encrypt recommended)
   - Configure HTTPS redirects
   - Test SSL configuration at ssllabs.com

### Server Configuration

#### Apache (.htaccess)
The included `.htaccess` file provides:
- HTTPS redirects
- Security headers
- Compression
- Caching rules
- Clean URLs

#### Nginx Configuration
```nginx
server {
    listen 80;
    server_name neuroverse.in www.neuroverse.in;
    return 301 https://neuroverse.in$request_uri;
}

server {
    listen 443 ssl http2;
    server_name www.neuroverse.in;
    return 301 https://neuroverse.in$request_uri;
}

server {
    listen 443 ssl http2;
    server_name neuroverse.in;
    root /var/www/neuroverse;
    index index.html;

    # SSL Configuration
    ssl_certificate /path/to/certificate.crt;
    ssl_certificate_key /path/to/private.key;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers ECDHE-RSA-AES256-GCM-SHA512:DHE-RSA-AES256-GCM-SHA512;

    # Security Headers
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload" always;
    add_header X-Frame-Options "DENY" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;

    # Compression
    gzip on;
    gzip_vary on;
    gzip_min_length 1024;
    gzip_types text/plain text/css text/xml text/javascript application/javascript application/xml+rss application/json;

    # Caching
    location ~* \.(css|js|png|jpg|jpeg|gif|ico|svg|woff|woff2)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }

    location ~* \.html$ {
        expires 1h;
        add_header Cache-Control "public";
    }

    # Clean URLs
    location / {
        try_files $uri $uri.html $uri/ =404;
    }

    # Remove .html extension
    if ($request_uri ~ ^/(.*)\.html(\?|$)) {
        return 301 /$1$2;
    }
}
```

### File Upload & Permissions

1. **Upload Files**
   ```bash
   # Using rsync
   rsync -avz --delete ./ user@server:/var/www/neuroverse/

   # Using SCP
   scp -r ./* user@server:/var/www/neuroverse/
   ```

2. **Set Permissions**
   ```bash
   # Set directory permissions
   find /var/www/neuroverse -type d -exec chmod 755 {} \;

   # Set file permissions
   find /var/www/neuroverse -type f -exec chmod 644 {} \;

   # Make .htaccess readable
   chmod 644 /var/www/neuroverse/.htaccess
   ```

### CDN Configuration

#### Cloudflare Settings
```
SSL/TLS: Full (strict)
Always Use HTTPS: On
Minimum TLS Version: 1.2
HSTS: Enabled (6 months)
Brotli Compression: On
Minification: HTML, CSS, JS
Browser Cache TTL: 1 year
```

#### Cache Rules
```
Static Assets (css, js, images):
- Cache Level: Cache Everything
- Edge Cache TTL: 1 year
- Browser Cache TTL: 1 year

HTML Files:
- Cache Level: Standard
- Edge Cache TTL: 1 hour
- Browser Cache TTL: 1 hour
```

### Environment Configuration

#### Production Environment Variables
```bash
# .env.production
NODE_ENV=production
DOMAIN=neuroverse.in
ANALYTICS_ID=G-XXXXXXXXXX
CONTACT_EMAIL=info@neuroverse.in
SUPPORT_EMAIL=support@neuroverse.in
SECURITY_EMAIL=security@neuroverse.in
```

#### Update Configuration Files
1. **Update manifest.json** with production domain
2. **Configure analytics** tracking codes
3. **Update contact forms** with production endpoints
4. **Set up email forwarding** for contact forms

### Post-Deployment Verification

#### Functionality Tests
- [ ] All pages load correctly
- [ ] Navigation works properly
- [ ] Contact forms submit successfully
- [ ] Mobile responsiveness verified
- [ ] Cross-browser compatibility tested

#### Performance Tests
```bash
# Lighthouse audit
lighthouse https://neuroverse.in --output html --output-path ./audit.html

# PageSpeed Insights
curl "https://www.googleapis.com/pagespeedonline/v5/runPagespeed?url=https://neuroverse.in"

# WebPageTest
# Visit webpagetest.org and test the site
```

#### Security Tests
- [ ] SSL Labs test (A+ rating)
- [ ] Security headers verified
- [ ] HSTS preload submitted
- [ ] CSP policy tested
- [ ] XSS protection verified

#### SEO Verification
- [ ] Google Search Console setup
- [ ] Sitemap submitted
- [ ] Robots.txt accessible
- [ ] Structured data validated
- [ ] Meta tags verified

### Monitoring Setup

#### Google Analytics 4
```javascript
// Add to all pages
gtag('config', 'G-XXXXXXXXXX', {
  page_title: document.title,
  page_location: window.location.href
});
```

#### Google Search Console
1. Add property for neuroverse.in
2. Verify ownership via HTML tag
3. Submit sitemap.xml
4. Monitor for crawl errors

#### Uptime Monitoring
```bash
# Pingdom/UptimeRobot configuration
URL: https://neuroverse.in
Check interval: 1 minute
Timeout: 30 seconds
Alert contacts: tech@neuroverse.in
```

### Backup Strategy

#### Automated Backups
```bash
#!/bin/bash
# backup.sh - Daily backup script

DATE=$(date +%Y%m%d)
BACKUP_DIR="/backups/neuroverse"
SITE_DIR="/var/www/neuroverse"

# Create backup
tar -czf "$BACKUP_DIR/neuroverse-$DATE.tar.gz" -C "$SITE_DIR" .

# Keep only last 30 days
find "$BACKUP_DIR" -name "neuroverse-*.tar.gz" -mtime +30 -delete

# Upload to cloud storage (optional)
# aws s3 cp "$BACKUP_DIR/neuroverse-$DATE.tar.gz" s3://backups/neuroverse/
```

#### Cron Job Setup
```bash
# Add to crontab
0 2 * * * /path/to/backup.sh
```

### Rollback Procedure

#### Quick Rollback
```bash
# 1. Stop web server
sudo systemctl stop nginx

# 2. Restore from backup
cd /var/www
sudo rm -rf neuroverse
sudo tar -xzf /backups/neuroverse/neuroverse-YYYYMMDD.tar.gz -C neuroverse

# 3. Set permissions
sudo chown -R www-data:www-data neuroverse
sudo chmod -R 755 neuroverse

# 4. Start web server
sudo systemctl start nginx
```

### Maintenance Schedule

#### Daily
- Monitor uptime and performance
- Check error logs
- Verify form submissions

#### Weekly
- Review analytics data
- Check for broken links
- Update content as needed

#### Monthly
- Security updates
- Performance optimization
- Backup verification

#### Quarterly
- Full security audit
- Performance review
- Content strategy review

### Troubleshooting

#### Common Issues

**SSL Certificate Issues**
```bash
# Check certificate expiry
openssl x509 -in certificate.crt -text -noout | grep "Not After"

# Renew Let's Encrypt certificate
certbot renew --dry-run
```

**Performance Issues**
```bash
# Check server resources
htop
df -h
iostat

# Analyze web server logs
tail -f /var/log/nginx/access.log
tail -f /var/log/nginx/error.log
```

**Form Submission Issues**
- Check email server configuration
- Verify SMTP settings
- Test contact form endpoints
- Review spam filter settings

### Support Contacts

- **Technical Issues**: tech@neuroverse.in
- **Content Updates**: content@neuroverse.in
- **Security Issues**: security@neuroverse.in
- **Emergency**: +91-XXXXXXXXXX

---

**Deployment completed successfully! 🚀**