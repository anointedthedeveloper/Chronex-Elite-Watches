# Deployment Guide - Chronex Elite Watches

## 🚀 GitHub Pages Deployment

### Step 1: Push to GitHub

```bash
# Navigate to your project
cd Chronex-Elite-Watches

# Initialize git (if not already done)
git init

# Add all files
git add .

# Commit changes
git commit -m "Initial commit: Chronex Elite Watches premium website"

# Add remote repository
git remote add origin https://github.com/anointedthedeveloper/Chronex-Elite-Watches.git

# Push to GitHub
git branch -M main
git push -u origin main
```

### Step 2: Enable GitHub Pages

1. Go to your repository: https://github.com/anointedthedeveloper/Chronex-Elite-Watches
2. Click on **Settings** tab
3. Scroll down to **Pages** section (left sidebar)
4. Under **Source**, select:
   - Branch: `main`
   - Folder: `/ (root)`
5. Click **Save**
6. Wait 2-3 minutes for deployment
7. Your site will be live at: https://anointedthedeveloper.github.io/Chronex-Elite-Watches/

### Step 3: Verify Deployment

Visit your live site and check:
- ✅ All pages load correctly
- ✅ Images display properly
- ✅ CSS styling is applied
- ✅ JavaScript animations work
- ✅ Typewriter effect is running
- ✅ Custom cursor appears (on desktop)
- ✅ Mobile responsiveness works

## 🔄 Updating Your Site

After making changes:

```bash
# Add changes
git add .

# Commit with descriptive message
git commit -m "Update: [describe your changes]"

# Push to GitHub
git push origin main
```

GitHub Pages will automatically rebuild and deploy your changes within 2-3 minutes.

## 🌐 Custom Domain (Optional)

To use a custom domain:

1. Purchase a domain from a registrar (GoDaddy, Namecheap, etc.)
2. In your repository Settings > Pages:
   - Enter your custom domain
   - Click Save
3. Configure DNS records at your domain registrar:
   ```
   Type: CNAME
   Name: www
   Value: anointedthedeveloper.github.io
   ```
4. Wait for DNS propagation (up to 48 hours)

## 📊 Analytics (Optional)

Add Google Analytics:

1. Get your tracking ID from Google Analytics
2. Add this code before `</head>` in all HTML files:

```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=YOUR_TRACKING_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'YOUR_TRACKING_ID');
</script>
```

## 🔒 HTTPS

GitHub Pages automatically provides HTTPS for your site. Make sure:
- "Enforce HTTPS" is checked in Settings > Pages
- All external resources use HTTPS URLs

## 🐛 Troubleshooting

### Site Not Loading
- Check if GitHub Pages is enabled in Settings
- Verify the branch and folder are correct
- Wait a few minutes for initial deployment

### CSS/JS Not Working
- Check file paths are relative (not absolute)
- Verify all files are committed and pushed
- Clear browser cache and hard refresh (Ctrl+F5)

### Images Not Displaying
- Ensure image URLs are correct
- Check if using external images (Unsplash links should work)
- Verify image files are in the repository

## 📱 Testing

Test your site on:
- ✅ Chrome (Desktop & Mobile)
- ✅ Firefox
- ✅ Safari (Desktop & iOS)
- ✅ Edge
- ✅ Different screen sizes

Use browser DevTools to test responsive design:
- Press F12
- Click device toolbar icon
- Test various device sizes

## 🎉 Success!

Your premium luxury watch website is now live and accessible worldwide!

**Live URL**: https://anointedthedeveloper.github.io/Chronex-Elite-Watches/

---

**Developed by [anointedthedeveloper](https://github.com/anointedthedeveloper)** | © 2025
