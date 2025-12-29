# Deep Dark Diving Blog - Microfeed Custom Theme

Custom styling and templates for the Deep Dark Diving blog powered by Microfeed on Cloudflare.

## Brand Identity

- **Primary Color**: Black (#000000)
- **Accent Color**: Red (#e1201d)
- **Font**: DM Sans
- **Style**: Clean, modern, professional diving theme

## Files Overview

```
microfeed-custom/
├── styles/
│   └── ddd-theme.css          # Complete custom CSS theme
├── templates/
│   ├── header.mustache        # Site header with navigation
│   ├── footer.mustache        # Site footer
│   ├── index.mustache         # Blog post listing page
│   └── post.mustache          # Individual post page
├── wrangler.toml              # Cloudflare Workers configuration
├── microfeed.config.json      # Microfeed settings
└── README.md                  # This file
```

## Setup Instructions

### Prerequisites

1. **Cloudflare Account** with access to:
   - Pages (free tier)
   - R2 Storage (free tier: 10GB, 10M requests/month)
   - D1 Database (free tier: 5GB)
   - Zero Trust (free for up to 50 users)

2. **GitHub Account** for deploying via GitHub Actions

### Step 1: Fork Microfeed Repository

1. Go to https://github.com/microfeed/microfeed
2. Click "Fork" to create your own copy
3. Clone your fork locally:
   ```bash
   git clone https://github.com/YOUR_USERNAME/microfeed.git
   cd microfeed
   ```

### Step 2: Apply Custom Theme

1. Copy the custom files to your Microfeed fork:
   ```bash
   # Copy CSS
   cp /path/to/microfeed-custom/styles/ddd-theme.css public/styles/

   # Copy templates
   cp /path/to/microfeed-custom/templates/* src/templates/

   # Copy configuration
   cp /path/to/microfeed-custom/microfeed.config.json ./
   cp /path/to/microfeed-custom/wrangler.toml ./
   ```

2. Add the DDD logo:
   ```bash
   # Place your logo file in the public directory
   cp /path/to/ddd-logo.png public/images/ddd-logo.png
   ```

### Step 3: Configure Cloudflare Settings

1. **Get your Cloudflare Account ID**:
   - Log into Cloudflare Dashboard
   - Copy Account ID from the right sidebar

2. **Create API Token**:
   - Go to "My Profile" → "API Tokens"
   - Click "Create Token"
   - Use "Edit Cloudflare Workers" template
   - Add permissions for Pages, R2, and D1
   - Copy the token

3. **Create R2 Access Keys**:
   - Go to R2 in Cloudflare Dashboard
   - Click "Manage R2 API Tokens"
   - Create new API token
   - Copy Access Key ID and Secret Access Key

4. **Update wrangler.toml**:
   ```bash
   # Edit wrangler.toml and replace:
   # - YOUR_CLOUDFLARE_ACCOUNT_ID with your actual Account ID
   ```

### Step 4: Configure GitHub Secrets

In your forked Microfeed repository on GitHub:

1. Go to Settings → Secrets and variables → Actions
2. Add these secrets:
   - `CF_ACCOUNT_ID` - Your Cloudflare Account ID
   - `CF_API_TOKEN` - API token from Step 3
   - `R2_ACCESS_KEY_ID` - R2 Access Key ID
   - `R2_SECRET_ACCESS_KEY` - R2 Secret Access Key

### Step 5: Deploy to Cloudflare Pages

1. **Option A: Deploy via GitHub Actions** (Recommended)
   ```bash
   git add .
   git commit -m "Add Deep Dark Diving custom theme"
   git push origin main
   ```
   - The GitHub Action will automatically deploy to Cloudflare Pages

2. **Option B: Deploy via Wrangler CLI**
   ```bash
   # Install Wrangler
   npm install -g wrangler

   # Login to Cloudflare
   wrangler login

   # Create D1 database
   wrangler d1 create ddd-blog-db

   # Update wrangler.toml with the database_id from above

   # Create R2 bucket
   wrangler r2 bucket create ddd-blog-media

   # Deploy
   wrangler pages deploy
   ```

### Step 6: Configure Custom Domain

1. In Cloudflare Dashboard, go to Pages
2. Select your project (ddd-blog)
3. Go to "Custom domains"
4. Click "Set up a custom domain"
5. Enter: `blog.deepdarkdiving.com`
6. Cloudflare will automatically configure DNS (since domain is on same account)

### Step 7: Set Up Zero Trust Authentication

1. Go to Zero Trust dashboard in Cloudflare
2. Navigate to Access → Applications
3. Click "Add an application"
4. Select "Self-hosted"
5. Configure:
   - **Application name**: DDD Blog Admin
   - **Subdomain**: blog
   - **Domain**: deepdarkdiving.com
   - **Path**: /admin/*
6. Add policy:
   - **Policy name**: Admin Access
   - **Action**: Allow
   - **Include**: Emails → Add your admin email(s)
7. Save application

### Step 8: Update Main Website Navigation

Add blog link to your main website's navigation:

```html
<li class="nav-item">
    <a class="nav-link" href="https://blog.deepdarkdiving.com">Blog</a>
</li>
```

Update this in all relevant pages:
- index.html
- about.html
- services.html
- contact.html

## Usage

### Creating a New Post

1. Navigate to `https://blog.deepdarkdiving.com/admin/`
2. Authenticate via Zero Trust (email OTP)
3. Click "New Post"
4. Fill in:
   - Title
   - Content (Markdown supported)
   - Featured image (optional)
   - Tags (optional)
5. Click "Publish"

### Uploading Images

- Images are automatically uploaded to R2 storage
- Supported formats: JPEG, PNG, GIF, WebP
- Max file size: 5MB
- Automatic thumbnail generation (300px, 600px, 1200px)

### Editing Posts

1. Go to admin panel
2. Click on post title
3. Make changes
4. Click "Update"

### Managing Content

- **Drafts**: Save posts without publishing
- **Scheduling**: Set future publish dates (if supported)
- **SEO**: Meta descriptions auto-generated from content
- **RSS**: Automatically generated at `/rss.xml`
- **Sitemap**: Automatically generated at `/sitemap.xml`

## Customization

### Updating Colors

Edit `styles/ddd-theme.css`:
```css
:root {
  --ddd-black: #000000;      /* Background */
  --ddd-red: #e1201d;        /* Accent */
  --ddd-white: #ffffff;      /* Text */
}
```

### Updating Navigation Links

Edit `templates/header.mustache` to modify navigation items.

### Adding Analytics

Edit `microfeed.config.json` and add:
```json
{
  "analytics": {
    "googleAnalyticsId": "G-XXXXXXXXXX"
  }
}
```

Or edit `templates/footer.mustache` to add tracking code.

## Troubleshooting

### Build Fails
- Check GitHub Actions logs
- Verify all secrets are set correctly
- Ensure wrangler.toml has correct Account ID and Database ID

### Images Not Uploading
- Verify R2 bucket was created: `wrangler r2 bucket list`
- Check R2 access keys are correct
- Ensure file size is under 5MB

### Authentication Issues
- Verify Zero Trust policy includes your email
- Check that path is set to `/admin/*`
- Clear browser cache and cookies

### Styling Not Applied
- Verify CSS file is in `public/styles/` directory
- Check browser console for 404 errors
- Clear Cloudflare Pages cache in dashboard

## Cost Estimate

Based on expected usage (weekly posts, moderate traffic):

| Service | Free Tier | Expected Usage | Cost |
|---------|-----------|----------------|------|
| Pages | 500 builds/month | ~10/month | $0 |
| R2 Storage | 10GB, 10M requests | <1GB, <100K requests | $0 |
| D1 Database | 5GB | <100MB | $0 |
| Zero Trust | 50 users | 1-2 users | $0 |
| **Total** | | | **$0/month** |

## Support

- **Microfeed Documentation**: https://github.com/microfeed/microfeed
- **Cloudflare Pages**: https://developers.cloudflare.com/pages/
- **Cloudflare R2**: https://developers.cloudflare.com/r2/
- **Cloudflare D1**: https://developers.cloudflare.com/d1/

## Backup & Migration

### Export Content
```bash
# Export D1 database
wrangler d1 export ddd-blog-db --output=backup.sql

# Download R2 media
wrangler r2 object list ddd-blog-media
```

### Fallback Plan

If Microfeed proves unstable, consider:
- **DropInBlog**: ~$24/month, simple embed solution
- **Ghost CMS**: Self-hosted or managed (~$9-25/month)
- **WordPress**: Via Cloudflare or traditional hosting

## License

Custom theme files are provided for Deep Dark Diving use only.
Microfeed is open source under MIT License.
