# 🚀 Deployment Guide

Deploy your AI Document Intelligence System to various platforms.

## Table of Contents
- [GitHub Pages](#github-pages) (Free, Easy)
- [Vercel](#vercel) (Free, Fast)
- [Netlify](#netlify) (Free, Popular)
- [Custom Server](#custom-server)

---

## GitHub Pages

**Best for**: Free hosting, simple setup, version control

### Step 1: Push to GitHub

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/yourusername/ai-document-intelligence.git
git push -u origin main
```

### Step 2: Enable GitHub Pages

1. Go to repository on GitHub
2. Click **Settings**
3. Scroll to **Pages** section
4. Under **Source**, select `main` branch
5. Select `/root` or `/docs` folder
6. Click **Save**

### Step 3: Access Your Site

Visit: `https://yourusername.github.io/ai-document-intelligence/frontend/`

### Step 4: Update URL (Optional)

Add custom domain in settings or use the GitHub URL.

**Pros:**
- ✅ Free
- ✅ Automatic updates on push
- ✅ SSL certificate included

**Cons:**
- ❌ Slower than other options
- ❌ No server-side processing

---

## Vercel

**Best for**: Fast deployment, automatic CI/CD, excellent performance

### Step 1: Install Vercel CLI

```bash
npm install -g vercel
```

### Step 2: Deploy

```bash
cd ai-document-intelligence/frontend
vercel
```

### Step 3: Follow Prompts

```
? Set up and deploy? Yes
? Which scope? Your username
? Link to existing project? No
? What's your project's name? ai-document-intelligence
? In which directory is your code located? ./
```

### Step 4: Production Deploy

```bash
vercel --prod
```

### Alternative: Deploy via GitHub

1. Go to [vercel.com](https://vercel.com)
2. Click "New Project"
3. Import your GitHub repository
4. Set root directory to `frontend`
5. Click "Deploy"

**Pros:**
- ✅ Fastest CDN
- ✅ Automatic HTTPS
- ✅ Preview deployments
- ✅ Zero config

**Cons:**
- ❌ Free tier limits
- ❌ Complex pricing

---

## Netlify

**Best for**: Easy drag-and-drop, great UI, popular choice

### Method 1: Drag & Drop

1. Go to [netlify.com](https://netlify.com)
2. Sign up / Log in
3. Drag `frontend` folder onto the deploy zone
4. Wait for deployment
5. Access via provided URL

### Method 2: GitHub Integration

1. Click "New site from Git"
2. Connect GitHub
3. Select your repository
4. Set:
   - Base directory: `frontend`
   - Build command: (leave empty)
   - Publish directory: `.`
5. Click "Deploy site"

### Method 3: Netlify CLI

```bash
# Install
npm install -g netlify-cli

# Deploy
cd frontend
netlify deploy

# Production
netlify deploy --prod
```

**Pros:**
- ✅ Simple interface
- ✅ Great for beginners
- ✅ Generous free tier
- ✅ Form handling

**Cons:**
- ❌ Slower than Vercel
- ❌ Build minutes limit

---

## Custom Server

**Best for**: Full control, existing infrastructure

### Option 1: Node.js Server

```javascript
// server.js
const express = require('express');
const path = require('path');
const app = express();

app.use(express.static('frontend'));

app.get('*', (req, res) => {
    res.sendFile(path.join(__dirname, 'frontend', 'index.html'));
});

const PORT = process.env.PORT || 3000;
app.listen(PORT, () => {
    console.log(`Server running on port ${PORT}`);
});
```

```bash
# Install dependencies
npm init -y
npm install express

# Run
node server.js
```

### Option 2: Nginx

```nginx
server {
    listen 80;
    server_name yourdomain.com;
    root /var/www/ai-document-intelligence/frontend;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }

    # Enable gzip
    gzip on;
    gzip_types text/plain text/css application/json application/javascript;
}
```

### Option 3: Apache

```apache
<VirtualHost *:80>
    ServerName yourdomain.com
    DocumentRoot /var/www/ai-document-intelligence/frontend

    <Directory /var/www/ai-document-intelligence/frontend>
        Options Indexes FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>

    # Enable compression
    AddOutputFilterByType DEFLATE text/html text/plain text/css application/javascript
</VirtualHost>
```

---

## Environment Configuration

### For Production

Update the HTML file if needed:

```javascript
// Change API endpoint if using proxy
const API_URL = process.env.NODE_ENV === 'production' 
    ? 'https://api.yourdomain.com'
    : 'http://localhost:8000';
```

---

## Performance Optimization

### 1. Enable Compression

**Vercel/Netlify**: Automatic

**Custom Server**: Add gzip middleware

```javascript
// Express
const compression = require('compression');
app.use(compression());
```

### 2. Add Caching Headers

```javascript
// Express
app.use(express.static('frontend', {
    maxAge: '1y',
    etag: true
}));
```

### 3. Minify Assets

```bash
# Install terser for JS minification
npm install -g terser

# Minify (if needed)
terser index.html -o index.min.html
```

---

## Monitoring & Analytics

### Add Google Analytics

In `<head>` of index.html:

```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXXXX');
</script>
```

### Add Error Tracking (Sentry)

```html
<script src="https://browser.sentry-cdn.com/7.x.x/bundle.min.js"></script>
<script>
  Sentry.init({ dsn: 'YOUR_DSN' });
</script>
```

---

## SSL/HTTPS

### Free SSL Options

1. **GitHub Pages**: Automatic
2. **Vercel**: Automatic
3. **Netlify**: Automatic
4. **Let's Encrypt** (Custom server):

```bash
# Install certbot
sudo apt install certbot python3-certbot-nginx

# Get certificate
sudo certbot --nginx -d yourdomain.com
```

---

## Custom Domain

### GitHub Pages

1. Add `CNAME` file with your domain
2. Update DNS:
   ```
   Type: A
   Name: @
   Value: 185.199.108.153
   ```

### Vercel/Netlify

1. Go to project settings
2. Add custom domain
3. Follow DNS instructions
4. Wait for verification

---

## Continuous Deployment

### GitHub Actions (GitHub Pages)

Create `.github/workflows/deploy.yml`:

```yaml
name: Deploy

on:
  push:
    branches: [ main ]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      
      - name: Deploy to GitHub Pages
        uses: JamesIves/github-pages-deploy-action@4.1.5
        with:
          branch: gh-pages
          folder: frontend
```

### Auto-deploy on Git Push

Vercel and Netlify do this automatically when connected to GitHub.

---

## Troubleshooting

### 404 Errors

**Problem**: Direct URLs return 404

**Solution**: Configure redirects

**Vercel** - Create `vercel.json`:
```json
{
  "routes": [
    { "src": "/(.*)", "dest": "/" }
  ]
}
```

**Netlify** - Create `_redirects`:
```
/*    /index.html   200
```

### CORS Issues

**Problem**: API calls blocked by CORS

**Solution**: Set up a proxy or configure CORS headers

### Slow Loading

**Problem**: Site loads slowly

**Solutions**:
1. Enable compression
2. Add caching headers
3. Use CDN
4. Optimize images
5. Minify code

---

## Cost Comparison

| Platform | Free Tier | Paid Plans |
|----------|-----------|------------|
| GitHub Pages | Unlimited public repos | N/A |
| Vercel | 100GB bandwidth/month | $20/mo team |
| Netlify | 100GB bandwidth/month | $19/mo pro |
| Custom Server | $5-50/mo VPS | Variable |

---

## Recommendations

**For Portfolio/Demo**:
→ GitHub Pages or Vercel

**For Production**:
→ Vercel (performance) or Netlify (features)

**For Learning**:
→ Custom server with Node.js

**For Enterprise**:
→ Custom infrastructure with load balancing

---

## Checklist Before Deployment

- [ ] Test in multiple browsers
- [ ] Check mobile responsiveness
- [ ] Verify all links work
- [ ] Test file upload functionality
- [ ] Confirm API calls work
- [ ] Check for console errors
- [ ] Add analytics (optional)
- [ ] Set up error tracking (optional)
- [ ] Configure custom domain (optional)
- [ ] Enable HTTPS
- [ ] Test performance
- [ ] Update README with live URL

---

## Post-Deployment

### Share Your Project

- Add to portfolio website
- Share on LinkedIn
- Tweet about it
- Post on Reddit (r/webdev, r/SideProject)
- Submit to Product Hunt

### Monitor Performance

- Check Google PageSpeed Insights
- Use Lighthouse in Chrome DevTools
- Monitor uptime
- Track user analytics

---

## Need Help?

- 📧 Email: your.email@example.com
- 💬 GitHub Discussions
- 📚 Check platform-specific docs

Happy deploying! 🚀
