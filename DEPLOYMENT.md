# ☁️ PRODUCTION DEPLOYMENT CHECKLIST

## Render (Backend)

### Environment Variables to Add:
```
NODE_ENV=production
MONGODB_URI=<your MongoDB connection string>
CORS_ORIGIN=<your exact frontend origin, e.g. https://your-app.vercel.app>
BACKEND_URL=<your backend origin, e.g. https://your-api.onrender.com>
PORT=<port assigned by your host>
ACCESS_TOKEN_SECRET=<a long random secret>
ACCESS_TOKEN_EXPIRY=1d
REFRESH_TOKEN_SECRET=<a different long random secret>
REFRESH_TOKEN_EXPIRY=10D
CLOUDINARY_CLOUD_NAME=<your Cloudinary cloud name>
CLOUDINARY_API_KEY=<your Cloudinary API key>
CLOUDINARY_API_SECRET=<your Cloudinary API secret>
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret
```

Use the exact frontend origin for `CORS_ORIGIN` (no wildcard when credentials are enabled). Production auth cookies are configured for HTTPS and cross-origin requests automatically.
If real credentials were previously committed in this file, rotate them in the corresponding service dashboards.

### Settings:
- Root Directory: `Backend`
- Build Command: `npm install`
- Start Command: `npm start`

---

## Vercel (Frontend)

### Environment Variables to Add:
```
VITE_API_URL=https://engineer-on-click-2.onrender.com
```

### Settings:
- Framework Preset: Vite
- Root Directory: `frontEnd`
- Build Command: `npm run build`
- Output Directory: `dist`

---

## ✅ Verification

After deployment:

1. Visit your Vercel URL
2. Try to login
3. Check cookies in DevTools
4. Refresh page - should stay logged in
5. Test all features

---

## 🔄 Update Process

1. Make changes locally
2. Test at http://localhost:5173
3. When ready:
   ```bash
   git add .
   git commit -m "Your changes"
   git push
   ```
4. Render & Vercel auto-deploy
5. Wait 2-5 minutes
6. Test production site
