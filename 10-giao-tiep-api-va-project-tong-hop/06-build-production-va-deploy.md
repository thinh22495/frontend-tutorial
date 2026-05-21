# Giai đoạn 10 - Bài 6: Build production và checklist deploy

## Mục tiêu

**BÀI CUỐI CỦA KHOÁ HỌC** 🎉

Sau bài này bạn sẽ:

- Build app cho production với `npm run build`.
- Hiểu output của Vite build và optimize.
- Checklist trước khi deploy: env vars, security, performance.
- Deploy Vue app lên các platform: **Netlify**, **Vercel**, **Cloudflare Pages**, **Nginx server**.
- Cấu hình server cho SPA history mode.
- Setup CI/CD đơn giản với GitHub Actions.
- Monitoring & logging cơ bản cho production.
- **Hoàn thành khoá học!**

## Lý thuyết

### 1. `npm run build` — Output

```powershell
cd blog-app
npm run build
```

Output trong `dist/`:

```
dist/
├── index.html
├── assets/
│   ├── index-[hash].js          # main bundle ~50KB gzipped
│   ├── index-[hash].css         # styles
│   ├── HomeView-[hash].js       # lazy chunk
│   ├── PostListView-[hash].js   # lazy chunk
│   ├── AdminLayout-[hash].js
│   └── ...
└── favicon.ico
```

Đặc điểm:
- **Minified**: JS/CSS compressed.
- **Hashed names**: cache busting khi deploy version mới.
- **Code split**: mỗi route 1 chunk.
- **Tree-shaken**: code unused bị loại.

Test local:

```powershell
npm run preview   # serve dist/ at localhost:4173
```

### 2. Analyze bundle size

```powershell
npm install -D rollup-plugin-visualizer
```

`vite.config.js`:

```javascript
import { visualizer } from 'rollup-plugin-visualizer';

export default defineConfig({
  plugins: [
    vue(),
    visualizer({ open: true, gzipSize: true }),
  ],
});
```

`npm run build` → mở visualization → xem chunk nào lớn → optimize.

### 3. Optimization checklist

#### A. Code level

✅ Lazy load routes (đã làm GĐ8).
✅ Dynamic import cho component nặng (chart, editor).
✅ `v-show` thay `v-if` cho toggle thường xuyên.
✅ `computed` thay tính trong template.
✅ `key` đúng trong v-for.

#### B. Asset level

✅ **Images**:
- Compress (TinyPNG, ImageOptim).
- Lazy load: `<img loading="lazy">`.
- Modern formats: WebP, AVIF.
- Responsive: `<img srcset>`.

✅ **Fonts**:
- Subset (chỉ ký tự cần).
- `font-display: swap` để tránh FOIT.
- Preload critical fonts: `<link rel="preload">`.

✅ **CSS**:
- Critical CSS inline.
- Defer non-critical CSS.

#### C. Network level

✅ Gzip / Brotli compression (server config).
✅ HTTP/2 hoặc HTTP/3.
✅ CDN cho static assets.
✅ Cache-Control headers đúng.

#### D. Runtime level

✅ Performance monitoring (Sentry, LogRocket).
✅ Error tracking.
✅ Web Vitals tracking.

### 4. Env vars trong production

`.env.production`:

```
VITE_API_BASE_URL=https://api.vhec.vn
VITE_APP_TITLE=VHEC Blog
VITE_SENTRY_DSN=https://...
```

⚠️ **Quan trọng**:
- Mọi `VITE_*` được **embed vào bundle** → public.
- KHÔNG đặt secret (API key BE, DB password) ở đây.
- Secret để ở server-side (.NET API).

### 5. Pre-deploy checklist

```
☐ npm run build không error/warning
☐ npm run preview test local OK
☐ Tất cả env vars set đúng cho production
☐ API base URL trỏ production server
☐ HTTPS enabled (cả FE + BE)
☐ CORS config đúng domain production
☐ JWT secret key thay đổi (KHÔNG dùng default)
☐ Error monitoring setup (Sentry)
☐ Google Analytics / matomo
☐ SEO meta tags đúng
☐ Favicon + manifest.json
☐ Robots.txt
☐ Sitemap.xml
☐ Privacy policy + Terms
☐ Cookie consent (GDPR nếu EU users)
☐ Performance: Lighthouse > 90
☐ Accessibility: a11y check
☐ Cross-browser test (Chrome, Edge, Firefox, Safari)
☐ Mobile test (real devices)
☐ Test login → admin → CRUD flow đầy đủ
☐ Test error scenarios (network off, 500, 401)
☐ Backup database trước launch
☐ Rollback plan có sẵn
```

### 6. Deploy lên Netlify (đơn giản nhất)

#### Bước 1: Push code lên GitHub

```powershell
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/your-user/blog-app.git
git push -u origin main
```

#### Bước 2: Connect Netlify

1. Vào <https://app.netlify.com/>.
2. "Add new site" → "Import from Git".
3. Authorize GitHub → chọn repo.
4. Config:
   - **Build command**: `npm run build`
   - **Publish directory**: `dist`
5. **Environment variables**:
   - `VITE_API_BASE_URL` = `https://api.vhec.vn`
6. Click "Deploy site".

Netlify tự build + deploy. URL dạng `https://random-name.netlify.app`.

#### Bước 3: SPA history mode

Vue Router history mode cần redirect mọi route → `index.html`. Tạo file `public/_redirects`:

```
/*    /index.html   200
```

Hoặc `netlify.toml` ở root:

```toml
[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200
```

Không có file này → F5 vào `/posts/abc` → 404.

#### Bước 4: Custom domain

- Settings → Domain management → Add custom domain.
- Add DNS records theo Netlify hướng dẫn.
- HTTPS tự động (Let's Encrypt).

### 7. Deploy lên Vercel

Tương tự Netlify, thậm chí đơn giản hơn:

```powershell
npm install -g vercel
cd blog-app
vercel
```

CLI hỏi vài câu, deploy ngay. Tự detect Vite, no config needed.

`vercel.json` cho SPA:

```json
{
  "rewrites": [
    { "source": "/(.*)", "destination": "/index.html" }
  ]
}
```

### 8. Deploy lên Cloudflare Pages

Cloudflare Pages free 500 builds/month, CDN cực mạnh.

1. <https://dash.cloudflare.com/> → Pages → Create.
2. Connect GitHub repo.
3. Build settings:
   - Framework preset: Vue
   - Build command: `npm run build`
   - Output directory: `dist`
4. Env vars: `VITE_API_BASE_URL`.
5. Deploy.

`_redirects` cũng work với Cloudflare:

```
/*  /index.html  200
```

### 9. Deploy lên VPS với Nginx

Cho production tự host (Linux VPS):

#### Build local + upload

```powershell
npm run build
scp -r dist/* user@server:/var/www/blog-app/
```

#### Nginx config `/etc/nginx/sites-available/blog`:

```nginx
server {
    listen 80;
    server_name blog.vhec.vn;

    root /var/www/blog-app;
    index index.html;

    # Gzip
    gzip on;
    gzip_types text/plain text/css application/javascript application/json image/svg+xml;
    gzip_min_length 1000;

    # Cache static
    location /assets/ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }

    # HTML không cache (để update version mới)
    location = /index.html {
        add_header Cache-Control "no-cache, no-store, must-revalidate";
    }

    # SPA fallback - quan trọng!
    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

```bash
sudo ln -s /etc/nginx/sites-available/blog /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

#### HTTPS với Let's Encrypt

```bash
sudo apt install certbot python3-certbot-nginx
sudo certbot --nginx -d blog.vhec.vn
```

### 10. CI/CD với GitHub Actions

`.github/workflows/deploy.yml`:

```yaml
name: Deploy

on:
  push:
    branches: [main]

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - name: Setup Node
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'

      - name: Install
        run: npm ci

      - name: Lint
        run: npm run lint

      - name: Build
        run: npm run build
        env:
          VITE_API_BASE_URL: ${{ secrets.VITE_API_BASE_URL }}

      - name: Deploy to Netlify
        uses: nwtgck/actions-netlify@v2
        with:
          publish-dir: './dist'
          production-deploy: true
        env:
          NETLIFY_AUTH_TOKEN: ${{ secrets.NETLIFY_AUTH_TOKEN }}
          NETLIFY_SITE_ID: ${{ secrets.NETLIFY_SITE_ID }}
```

Push lên main → tự build + deploy.

### 11. Performance monitoring

#### Web Vitals tracking

```javascript
// src/main.js
if (import.meta.env.PROD) {
  import('web-vitals').then(({ onCLS, onFCP, onLCP, onTTFB }) => {
    function sendToAnalytics(metric) {
      console.log(metric.name, metric.value);
      // Gửi tới Google Analytics, Sentry, etc.
    }
    onCLS(sendToAnalytics);
    onFCP(sendToAnalytics);
    onLCP(sendToAnalytics);
    onTTFB(sendToAnalytics);
  });
}
```

#### Error tracking với Sentry

```powershell
npm install @sentry/vue
```

```javascript
// src/main.js
import * as Sentry from '@sentry/vue';

if (import.meta.env.PROD) {
  Sentry.init({
    app,
    dsn: import.meta.env.VITE_SENTRY_DSN,
    integrations: [
      Sentry.browserTracingIntegration({ router }),
    ],
    tracesSampleRate: 0.1,
  });
}
```

Tracks: exceptions, performance, navigation. Free tier 5,000 events/month.

### 12. SEO basics

#### Meta tags động

```javascript
// src/composables/useMeta.js
import { watch } from 'vue';

export function useMeta(getOptions) {
  watch(getOptions, (options) => {
    if (options.title) document.title = options.title;

    if (options.description) {
      let tag = document.querySelector('meta[name="description"]');
      if (!tag) {
        tag = document.createElement('meta');
        tag.setAttribute('name', 'description');
        document.head.appendChild(tag);
      }
      tag.setAttribute('content', options.description);
    }

    // OG tags
    if (options.image) {
      let tag = document.querySelector('meta[property="og:image"]');
      if (!tag) {
        tag = document.createElement('meta');
        tag.setAttribute('property', 'og:image');
        document.head.appendChild(tag);
      }
      tag.setAttribute('content', options.image);
    }
  }, { immediate: true });
}
```

Sử dụng trong PostDetailView:

```vue
<script setup>
import { computed } from 'vue';
import { useMeta } from '@/composables/useMeta';

const post = ref(null);
// ... fetch post

useMeta(() => ({
  title: post.value?.title,
  description: post.value?.excerpt,
  image: post.value?.coverImage,
}));
</script>
```

**Quan trọng**: SPA Vue không có SSR → Google bot không thấy meta. Nếu cần SEO mạnh → dùng **Nuxt 3** (SSR/SSG).

#### sitemap.xml

Tạo `public/sitemap.xml`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://blog.vhec.vn/</loc>
    <priority>1.0</priority>
  </url>
  <url>
    <loc>https://blog.vhec.vn/posts</loc>
    <priority>0.9</priority>
  </url>
</urlset>
```

Để auto-generate, viết script Node đọc DB → sitemap → submit GSC.

#### robots.txt

`public/robots.txt`:

```
User-agent: *
Allow: /

Sitemap: https://blog.vhec.vn/sitemap.xml
```

### 13. Bảo mật production

#### Headers (Nginx)

```nginx
add_header X-Frame-Options "SAMEORIGIN" always;
add_header X-Content-Type-Options "nosniff" always;
add_header Referrer-Policy "strict-origin-when-cross-origin" always;
add_header Permissions-Policy "geolocation=(), microphone=(), camera=()" always;
add_header Content-Security-Policy "default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' data: https:; connect-src 'self' https://api.vhec.vn" always;
```

#### Sanitize user content

Mọi user input render qua `v-html` → DOMPurify:

```javascript
import DOMPurify from 'dompurify';
const safe = computed(() => DOMPurify.sanitize(post.body));
```

#### Rate limiting

BE limit requests (vd: 100 req/min/IP). FE biết handle 429 status.

### 14. Monitoring sau deploy

#### Check 5 phút sau deploy:

1. **Lighthouse audit**:
   - Performance > 90
   - Accessibility > 90
   - Best Practices > 90
   - SEO > 90

2. **Test critical flow**:
   - Home → Login → Dashboard.
   - Create post → View detail.
   - Test mobile.

3. **Monitor**:
   - Sentry: có error nào không?
   - Google Analytics: traffic OK?
   - Server logs: status codes?

4. **Rollback ready**:
   - Netlify: 1 click revert.
   - Nginx: keep previous build folder.

## Mô tả & Giải thích

### Khi nào nên SSR (Nuxt) thay vì SPA?

| Yêu cầu | SPA (Vue) | SSR (Nuxt) |
|---|---|---|
| Dashboard/internal app | ✅ | overkill |
| Blog/marketing site | OK | ✅ Better SEO |
| E-commerce | OK | ✅ |
| Real-time app (chat) | ✅ | ✅ |
| First page load < 1s | Khó | ✅ |
| SEO critical | Khó | ✅ |
| Deploy đơn giản | ✅ Static host | Cần Node server |

Blog VHEC này: nếu mục đích chính là SEO → migrate sang Nuxt. Nếu internal/community → SPA OK.

### Hosting cost (2026)

| Platform | Free tier | Production |
|---|---|---|
| **Netlify** | 100GB bandwidth, 300 build min/month | $19+/month |
| **Vercel** | 100GB bandwidth, hobby | $20+/month |
| **Cloudflare Pages** | Unlimited bandwidth!, 500 builds/month | $0 (free tier rất mạnh) |
| **VPS (DigitalOcean, Linode)** | $4-6/month | tự setup |
| **GitHub Pages** | Free, public repo only | Limited |

**Khuyến nghị**: bắt đầu với **Cloudflare Pages** (free + CDN tốt nhất).

### Production .NET API hosting

| Platform | Mô tả |
|---|---|
| **Azure App Service** | First-party, dễ deploy .NET |
| **AWS Elastic Beanstalk** | AWS equivalent |
| **DigitalOcean Droplet + Nginx reverse proxy** | $6/month, full control |
| **Render** | Free tier có hạn |
| **Railway** | Modern, pay-per-use |

### Common deploy issues

1. **Routes 404 sau deploy**: thiếu SPA fallback (`_redirects` / nginx rewrite).
2. **API calls fail**: VITE_API_BASE_URL sai hoặc CORS ở BE chưa allow domain prod.
3. **Bundle quá lớn**: chưa lazy load, chưa optimize images.
4. **HTTPS mixed content**: FE HTTPS gọi BE HTTP → browser block.
5. **Env vars không có**: Vite cần `VITE_` prefix.

## Code mẫu

### `vite.config.js` production tuning

```javascript
import { fileURLToPath, URL } from 'node:url';
import { defineConfig } from 'vite';
import vue from '@vitejs/plugin-vue';
import { visualizer } from 'rollup-plugin-visualizer';

export default defineConfig(({ mode }) => ({
  plugins: [
    vue(),
    mode === 'analyze' && visualizer({ open: true, gzipSize: true }),
  ].filter(Boolean),

  resolve: {
    alias: {
      '@': fileURLToPath(new URL('./src', import.meta.url)),
    },
  },

  build: {
    target: 'es2020',
    sourcemap: mode === 'development',
    rollupOptions: {
      output: {
        manualChunks: {
          // Vendor chunk
          'vue-vendor': ['vue', 'vue-router', 'pinia'],
          'axios': ['axios'],
        },
      },
    },
    // Chunk warning size
    chunkSizeWarningLimit: 600,
  },
}));
```

### `package.json` scripts

```json
{
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview --port 4173",
    "analyze": "vite build --mode analyze",
    "lint": "eslint . --ext .vue,.js --fix",
    "format": "prettier --write src/"
  }
}
```

### `public/_redirects` (Netlify/Cloudflare)

```
/api/*  https://api.vhec.vn/:splat  200
/*      /index.html                  200
```

API proxy + SPA fallback.

### `.github/workflows/deploy.yml`

```yaml
name: Deploy

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: '20', cache: 'npm' }
      - run: npm ci
      - run: npm run lint
      # - run: npm run test

  deploy:
    needs: test
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: '20', cache: 'npm' }
      - run: npm ci
      - run: npm run build
        env:
          VITE_API_BASE_URL: ${{ secrets.API_URL_PROD }}
      - name: Deploy to Cloudflare Pages
        uses: cloudflare/pages-action@v1
        with:
          apiToken: ${{ secrets.CF_API_TOKEN }}
          accountId: ${{ secrets.CF_ACCOUNT_ID }}
          projectName: blog-app
          directory: dist
```

## Thực hành

### Bài 1 — Bài chính: Deploy Blog App (~60 phút)

1. **Build local**:
   ```powershell
   npm run build
   npm run preview
   ```
   Test `http://localhost:4173` → mọi page work.

2. **Push lên GitHub**:
   ```powershell
   git init
   git add .
   git commit -m "Blog app ready for deploy"
   git remote add origin https://github.com/yourname/blog-app.git
   git push -u origin main
   ```

3. **Deploy lên Cloudflare Pages** (free, CDN tốt):
   - <https://dash.cloudflare.com/> → Pages → Create.
   - Connect GitHub → chọn repo.
   - Build: `npm run build`, output: `dist`.
   - Env var: `VITE_API_BASE_URL=https://your-api.com` (hoặc URL .NET API thật).
   - Deploy.

4. **Tạo `public/_redirects`**:
   ```
   /*    /index.html    200
   ```
   Commit + push → Cloudflare auto rebuild.

5. **Test**:
   - URL public: `https://blog-app-xxx.pages.dev`.
   - F5 vào `/posts/abc` → vẫn render đúng (không 404).
   - Test login/CRUD nếu BE có sẵn.

6. **Custom domain** (optional):
   - Mua domain (Namecheap, Cloudflare Registrar).
   - Add CNAME trong DNS.
   - HTTPS tự động.

### Bài 2 — Optimize bundle (~30 phút)

1. Run analyzer:
   ```powershell
   npm install -D rollup-plugin-visualizer
   npm run analyze   # build với --mode analyze
   ```

2. Mở visualization. Tìm chunks lớn nhất.

3. Optimize:
   - Vendor chunk separation.
   - Lazy load thêm components nặng.
   - Compress images.
   - Replace heavy libs với alternatives nhẹ hơn.

4. So sánh bundle size trước/sau. Mục tiêu: main bundle < 100KB gzipped.

### Bài 3 — CI/CD setup (~45 phút)

1. Tạo `.github/workflows/deploy.yml` (xem mẫu trên).
2. Add secrets trong GitHub repo settings:
   - `API_URL_PROD`
   - `CF_API_TOKEN` (Cloudflare API token)
   - `CF_ACCOUNT_ID`
3. Push lên branch khác (vd: `develop`) → Action chạy lint + build (preview).
4. Merge vào `main` → Action deploy production.

Verify:
- Vào Actions tab → thấy workflows.
- Test fail case: push code lỗi lint → workflow fail → không deploy.

## Tự kiểm tra

- [ ] Tôi build production thành công với `npm run build`.
- [ ] Tôi deploy được lên Netlify / Vercel / Cloudflare Pages.
- [ ] Tôi config SPA history fallback (`_redirects`).
- [ ] Tôi setup env vars trong hosting platform.
- [ ] Tôi pass Lighthouse audit > 90 mọi tiêu chí.
- [ ] Tôi biết cách rollback nếu deploy lỗi.
- [ ] Tôi nắm checklist pre-deploy đầy đủ.

## 🎓 Kết thúc Khoá học!

**Chúc mừng!** Bạn đã hoàn thành khoá học **Frontend từ HTML căn bản đến Vue 3 SPA full-stack production-ready**.

Bạn vừa đi qua:

```
GĐ1 — HTML căn bản              ✅
GĐ2 — CSS căn bản & Layout       ✅
GĐ3 — JavaScript căn bản          ✅
GĐ4 — JavaScript hiện đại + DOM   ✅
GĐ5 — Khởi đầu Vue 3              ✅
GĐ6 — Vue Core: Template & Reactivity ✅
GĐ7 — Components & Composition API ✅
GĐ8 — Vue Router                  ✅
GĐ9 — State management Pinia      ✅
GĐ10 — API & Project Blog App     ✅
```

**Kỹ năng đã có**:
- HTML semantic, CSS modern (Flexbox/Grid/responsive).
- JavaScript ES6+ vững (closure, async/await, modules).
- Vue 3 Composition API thành thạo.
- Build SPA full-stack với Router + Pinia + axios.
- Connect với .NET API (CORS, JWT auth).
- Deploy production.

### Bước tiếp theo cho sự nghiệp FE

1. **TypeScript** (1-2 tuần) — dev .NET sẽ thấy quen ngay. Production Vue projects gần như đều TS.

2. **Nuxt 3** (1-2 tuần) — SSR/SSG framework cho Vue. SEO mạnh, full-stack capability.

3. **Tailwind CSS** mastery — utility-first CSS, productivity cao.

4. **VueUse** library — 200+ composables sẵn có.

5. **Testing**:
   - **Vitest** — unit test.
   - **Vue Test Utils** — component test.
   - **Playwright** / **Cypress** — E2E.

6. **Advanced patterns**:
   - Composables sâu hơn.
   - Render functions / JSX trong Vue.
   - Custom directives nâng cao.

7. **DevOps cho FE**:
   - Docker container hóa.
   - Kubernetes basics.
   - Monitoring (Datadog, New Relic).

8. **Real-time**:
   - WebSocket / SignalR (.NET).
   - Server-Sent Events.

9. **Mobile**:
   - **Ionic Vue** — hybrid mobile.
   - **Capacitor** — native wrapper.

10. **Khám phá framework khác** (sau khi vững Vue):
    - **React** — bạn sẽ học cực nhanh.
    - **Svelte** / **SvelteKit**.
    - **Solid.js** — fine-grained reactivity.

### Lời cuối

Bạn đi từ "BE dev không biết HTML" đến "build được SPA full-stack production". Đó là một bước nhảy lớn.

**Khoảng cách giữa "biết Vue" và "thành thạo Vue" là 6-12 tháng thực hành**. Hãy:

1. **Build personal project** — tự nghĩ idea, code, deploy.
2. **Đóng góp open source** — Vue ecosystem cần contributors.
3. **Đọc code Vue official** — `<https://github.com/vuejs>`.
4. **Theo dõi**:
   - Evan You (creator) — [@youyuxi](https://twitter.com/youyuxi).
   - Anthony Fu (VueUse) — [@antfu7](https://twitter.com/antfu7).
   - Vue blog: <https://blog.vuejs.org/>.

Cảm ơn bạn đã theo khoá học. Chúc bạn thành công với Vue 3! 🚀

## Tham khảo

- Vue.js docs: <https://vuejs.org/>
- Vite docs: <https://vitejs.dev/>
- Vue Router docs: <https://router.vuejs.org/>
- Pinia docs: <https://pinia.vuejs.org/>
- VueUse: <https://vueuse.org/>
- Awesome Vue: <https://github.com/vuejs/awesome-vue>
- Vue.js News (newsletter): <https://news.vuejs.org/>

---

⬅ [Bài 5: Blog App phần 2](./05-project-blog-app-phan-2-crud.md) &nbsp;|&nbsp; 🎓 **Kết thúc Khoá học!** Quay về [README](../README.md)
