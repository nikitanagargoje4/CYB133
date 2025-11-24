# cPanel Deployment Guide for Cybaem Tech Website

## Overview
This guide explains how to deploy your Vite React application along with standalone HTML files to cPanel.

## What's Been Set Up

### ✅ Automated Build Process
- **Google Analytics**: Moved from body to head section in all HTML files for better SEO
- **Post-build Script**: Automatically updates and copies all standalone HTML files to `dist/` folder
- **Asset References**: All HTML files automatically reference the correct hashed CSS/JS files

### ✅ Files Ready for Deployment
After running `npm run build`, the `dist/` folder contains:
- Main React app (`index.html` + assets)
- 23 standalone HTML pages with correct asset paths
- All images and static assets
- `.htaccess` file for routing

## Deployment Steps

### Step 1: Build Your Application
```bash
npm run build
```

This will:
1. Build the Vite React application
2. Automatically run the post-build script
3. Copy all standalone HTML files to `dist/` with updated asset paths

### Step 2: Prepare Files for Upload

The `dist/` folder now contains everything you need. You should upload:

```
dist/
├── index.html                    # Main React app entry
├── assets/                       # All CSS, JS, and images
│   ├── index-[hash].css
│   ├── index-[hash].js
│   └── [all other assets]
├── AIDataAnalytics.html         # Standalone pages
├── CloudSolutions.html
├── ComputerAMCServices.html
├── CybersecurityServices.html
├── DigitalMarketing.html
├── EnterpriseSolutions.html
├── ITAugmentation.html
├── LifeAtCybaemTech.html
├── ManagedServices.html
├── about.html
├── ai-data-analytics.html
├── cloud-solutions.html
├── computer-amc-services.html
├── contact.html
├── cybersecurity-services.html
├── digital-marketing.html
├── enterprise-solutions.html
├── it-augmentation.html
├── life-at-cybaemtech.html
├── managed-services.html
├── Careers.html
├── Industries.html
├── Leadership.html
└── lovable-uploads/             # Your images/icons
```

### Step 3: Upload .htaccess File

Copy the `.htaccess` file from your project root to the `dist/` folder:

```bash
# On Windows (PowerShell)
Copy-Item .htaccess dist/.htaccess

# On Mac/Linux
cp .htaccess dist/.htaccess
```

### Step 4: Upload to cPanel

#### Option A: File Manager (Recommended for first-time)
1. Log into your cPanel
2. Open **File Manager**
3. Navigate to `public_html` (or your domain's root directory)
4. **Delete old files** (backup first!)
5. Upload **all contents** from the `dist/` folder
6. Ensure `.htaccess` is uploaded (enable "Show Hidden Files" in File Manager)

#### Option B: FTP Client (Faster for updates)
1. Use FileZilla, WinSCP, or similar FTP client
2. Connect to your cPanel FTP
3. Navigate to `public_html`
4. Upload all contents from `dist/` folder
5. Overwrite existing files

### Step 5: Verify Deployment

Visit these URLs to verify everything works:

**Main React App:**
- `https://www.cybaemtech.com/`

**Standalone HTML Pages:**
- `https://www.cybaemtech.com/managed-services`
- `https://www.cybaemtech.com/cybersecurity-services`
- `https://www.cybaemtech.com/cloud-solutions`
- `https://www.cybaemtech.com/about`
- `https://www.cybaemtech.com/contact`
- etc.

**Check:**
- ✅ Pages load correctly
- ✅ Styles are applied
- ✅ Google Analytics is in the `<head>` section (View Page Source)
- ✅ Navigation works
- ✅ No 404 errors in browser console

## Important Notes

### Google Analytics
- ✅ Now in `<head>` section for better tracking
- ✅ Loads before page content
- ✅ Two tracking IDs configured: `G-NHQ9K2Z6NB` and `G-H9RF346Q2X`

### .htaccess Configuration
Your `.htaccess` file handles:
- Clean URLs (removes `.html` extension)
- React Router support (SPA routing)
- API proxy configuration (when enabled)
- CORS headers
- Security settings

### Asset Caching
The hashed filenames (e.g., `index-vOm2VMth.js`) ensure:
- Browser cache busting on updates
- Optimal performance
- No stale content issues

## Troubleshooting

### Issue: Blank pages or 404 errors
**Solution:** Ensure `.htaccess` is uploaded and mod_rewrite is enabled in cPanel

### Issue: Styles not loading
**Solution:** Check that the `assets/` folder is uploaded correctly

### Issue: Google Analytics not tracking
**Solution:** 
1. View page source
2. Verify GA code is in `<head>` section
3. Check browser console for errors
4. Verify tracking IDs in Google Analytics dashboard

### Issue: Old content showing
**Solution:** 
1. Clear browser cache
2. Hard refresh (Ctrl+Shift+R or Cmd+Shift+R)
3. Check cPanel file timestamps

## Future Updates

When you make changes:

1. **Update source files** in your project
2. **Run build**: `npm run build`
3. **Upload only changed files** from `dist/` to cPanel
4. **Clear cache** if needed

## File Structure Reference

### Source Files (Development)
```
D:\Cybaemtech\CYB\
├── src/                         # React source code
├── public/                      # Static assets
├── *.html                       # Standalone HTML files
├── .htaccess                    # Apache config
├── post-build.js               # Auto-update HTML files
└── package.json                # Build scripts
```

### Built Files (Production)
```
D:\Cybaemtech\CYB\dist\
├── index.html                   # Built React app
├── assets/                      # Optimized assets
└── *.html                       # Processed standalone pages
```

## Support

If you encounter issues:
1. Check browser console for errors
2. Verify all files uploaded correctly
3. Check cPanel error logs
4. Ensure PHP/Apache modules are enabled

---

**Last Updated:** 2025-11-21  
**Build System:** Vite 5.4.21  
**Node Version:** Check with `node --version`
