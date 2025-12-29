# Deep Dark Diving Blog - Custom Theme Package

Complete Microfeed customization for Deep Dark Diving's blog at `blog.deepdarkdiving.com`

## Quick Navigation

1. **[QUICK-START.md](QUICK-START.md)** ⭐ START HERE
   - 30-minute setup guide
   - Step-by-step instructions
   - For: First-time deployment

2. **[DEPLOYMENT-CHECKLIST.md](DEPLOYMENT-CHECKLIST.md)**
   - Comprehensive checklist
   - Track your progress
   - For: Ensuring nothing is missed

3. **[README.md](README.md)**
   - Full documentation
   - Detailed explanations
   - For: Reference and troubleshooting

## Package Contents

### Styling
```
styles/
└── ddd-theme.css          # Complete custom theme
                           # - Black background (#000000)
                           # - Red accent (#e1201d)
                           # - DM Sans font
                           # - Responsive design
```

### Templates (Mustache.js)
```
templates/
├── header.mustache        # Site header + navigation
├── footer.mustache        # Site footer
├── index.mustache         # Blog post listing
├── post.mustache          # Individual post view
├── admin.mustache         # Admin dashboard
└── editor.mustache        # Post editor interface
```

### Configuration
```
wrangler.toml              # Cloudflare Workers config
microfeed.config.json      # Microfeed settings
```

### Documentation
```
README.md                  # Full documentation
QUICK-START.md             # Quick setup guide
DEPLOYMENT-CHECKLIST.md    # Deployment tracking
INDEX.md                   # This file
```

## What's Included

### ✅ Complete Styling
- Full CSS theme matching DDD brand
- Black background with red accents
- DM Sans typography
- Responsive mobile design
- Admin panel styling
- Loading states and animations

### ✅ Custom Templates
- Homepage with post listing
- Individual post pages
- Header with DDD logo and navigation
- Footer with links
- Admin dashboard
- Post editor with Markdown support

### ✅ Configuration Files
- Cloudflare Workers setup
- R2 storage configuration
- D1 database configuration
- Microfeed settings

### ✅ Documentation
- Quick start guide (30 min setup)
- Deployment checklist
- Full README with troubleshooting
- Markdown guide for editors

## Installation Overview

### Method 1: Quick Start (Recommended)
Follow **QUICK-START.md** for guided 30-minute setup:
1. Fork Microfeed
2. Get Cloudflare credentials
3. Configure GitHub secrets
4. Apply custom theme
5. Deploy

### Method 2: Manual Setup
Follow **README.md** for detailed step-by-step process:
1. Set up Cloudflare resources
2. Configure wrangler locally
3. Deploy via CLI
4. Configure custom domain
5. Set up authentication

## Requirements

- **Cloudflare account** (free tier sufficient)
- **GitHub account** (free)
- **Domain** on Cloudflare DNS (`deepdarkdiving.com`)
- **30-60 minutes** for setup
- **Basic command line** familiarity (optional, for manual setup)

## Cost

**$0/month** on Cloudflare free tier:
- 500 Pages builds/month
- 10GB R2 storage
- 10M R2 requests/month
- 5GB D1 database
- 50 Zero Trust users

Perfect for weekly blog posts with moderate traffic.

## Architecture

```
Main Site (www.deepdarkdiving.com)
│
└── Blog Subdomain (blog.deepdarkdiving.com)
    │
    ├── Cloudflare Pages (hosting)
    ├── Cloudflare R2 (media storage)
    ├── Cloudflare D1 (database)
    └── Cloudflare Zero Trust (authentication)
```

## Features

### Content Management
- ✅ Markdown editor with preview
- ✅ Image uploads (auto-optimized)
- ✅ Draft/publish workflow
- ✅ Tags and categories
- ✅ SEO metadata
- ✅ Auto-generated RSS feed
- ✅ Auto-generated sitemap

### Design
- ✅ DDD brand colors
- ✅ Custom logo integration
- ✅ Navigation to main site
- ✅ Responsive mobile design
- ✅ Fast page loads
- ✅ Accessible markup

### Security
- ✅ Email-based authentication
- ✅ Admin area protection
- ✅ HTTPS by default
- ✅ Cloudflare DDoS protection
- ✅ No exposed credentials

### Performance
- ✅ Global CDN via Cloudflare
- ✅ Optimized images
- ✅ Minimal JavaScript
- ✅ Fast build times
- ✅ Edge caching

## Customization

### Colors
Edit `styles/ddd-theme.css`:
```css
:root {
  --ddd-black: #000000;
  --ddd-red: #e1201d;
  --ddd-white: #ffffff;
}
```

### Navigation
Edit `templates/header.mustache` to add/remove nav items

### Footer
Edit `templates/footer.mustache` to update links and copyright

### Logo
Replace `public/images/ddd-logo.png`

## Support

### Getting Started
- Read **QUICK-START.md** first
- Follow **DEPLOYMENT-CHECKLIST.md** to track progress
- Reference **README.md** for details

### Troubleshooting
Common issues covered in **README.md**:
- Build failures
- Image upload errors
- Authentication issues
- Styling problems
- DNS configuration

### External Resources
- Microfeed: https://github.com/microfeed/microfeed
- Cloudflare Docs: https://developers.cloudflare.com/
- Markdown Guide: https://www.markdownguide.org/

## Next Steps

1. **Start Here**: Read QUICK-START.md
2. **Deploy**: Follow the 30-minute guide
3. **Test**: Create your first post
4. **Integrate**: Add blog link to main site
5. **Publish**: Start blogging!

## Version

- **Version**: 1.0.0
- **Created**: December 2024
- **Microfeed**: Compatible with latest version
- **Cloudflare**: Workers v2 compatible

## License

Custom theme files for Deep Dark Diving use.
Microfeed is MIT licensed.

---

**Ready to deploy?** → Start with [QUICK-START.md](QUICK-START.md)

**Need details?** → See [README.md](README.md)

**Track progress?** → Use [DEPLOYMENT-CHECKLIST.md](DEPLOYMENT-CHECKLIST.md)
