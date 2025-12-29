# Quick Start Guide - Deep Dark Diving Blog

Get your blog up and running in 30 minutes.

## Prerequisites Checklist

- [ ] Cloudflare account (free)
- [ ] GitHub account (free)
- [ ] Domain `deepdarkdiving.com` on Cloudflare DNS

## Setup Steps

### 1. Fork Microfeed (2 minutes)

1. Go to https://github.com/microfeed/microfeed
2. Click "Fork" button (top right)
3. Keep default settings, click "Create fork"

### 2. Get Cloudflare Credentials (5 minutes)

**Account ID:**
1. Log into https://dash.cloudflare.com
2. Copy Account ID from right sidebar

**API Token:**
1. Click profile icon → "My Profile"
2. Go to "API Tokens"
3. Click "Create Token"
4. Use "Edit Cloudflare Workers" template
5. Click "Continue to summary" → "Create Token"
6. **COPY THE TOKEN** (you won't see it again)

**R2 Access Keys:**
1. Go to R2 in left sidebar
2. Click "Manage R2 API Tokens"
3. Click "Create API token"
4. Name it "ddd-blog-r2"
5. Permissions: "Admin Read & Write"
6. **COPY Access Key ID and Secret Access Key**

### 3. Configure GitHub Secrets (3 minutes)

In your forked repository:

1. Go to "Settings" tab
2. Click "Secrets and variables" → "Actions"
3. Click "New repository secret" for each:
   - Name: `CF_ACCOUNT_ID` → Value: [your account ID]
   - Name: `CF_API_TOKEN` → Value: [your API token]
   - Name: `R2_ACCESS_KEY_ID` → Value: [your R2 key ID]
   - Name: `R2_SECRET_ACCESS_KEY` → Value: [your R2 secret]

### 4. Apply Custom Theme (5 minutes)

**Clone your fork:**
```bash
git clone https://github.com/YOUR_USERNAME/microfeed.git
cd microfeed
```

**Copy custom files:**
```bash
# From the microfeed-custom directory, copy files:
cp -r ../microfeed-custom/styles ./public/
cp -r ../microfeed-custom/templates ./src/
cp ../microfeed-custom/microfeed.config.json ./
cp ../microfeed-custom/wrangler.toml ./
```

**Update wrangler.toml:**
```bash
# Open wrangler.toml in a text editor
# Replace YOUR_CLOUDFLARE_ACCOUNT_ID with your actual Account ID
```

**Add your logo:**
```bash
# Copy DDD logo to public/images/
mkdir -p public/images
cp /path/to/ddd-logo.png public/images/ddd-logo.png
```

### 5. Deploy (10 minutes)

**Option A: Automatic (via GitHub Actions)**
```bash
git add .
git commit -m "Setup Deep Dark Diving blog theme"
git push origin main
```

Then:
1. Go to your GitHub repository
2. Click "Actions" tab
3. Watch the deployment (takes ~5 minutes)
4. When complete, note the Cloudflare Pages URL

**Option B: Manual (via CLI)**
```bash
# Install Wrangler if needed
npm install -g wrangler

# Login
wrangler login

# Create database
wrangler d1 create ddd-blog-db
# Copy the database_id from output

# Update wrangler.toml with database_id

# Create R2 bucket
wrangler r2 bucket create ddd-blog-media

# Deploy
wrangler pages deploy
```

### 6. Add Custom Domain (5 minutes)

1. Go to Cloudflare Dashboard → Pages
2. Click your project (ddd-blog)
3. Click "Custom domains" tab
4. Click "Set up a custom domain"
5. Enter: `blog.deepdarkdiving.com`
6. Click "Continue"
7. DNS records auto-configure (same Cloudflare account)
8. Wait 2-3 minutes for DNS propagation

### 7. Set Up Admin Access (5 minutes)

1. Go to https://one.dash.cloudflare.com/ (Zero Trust dashboard)
2. Click "Access" → "Applications"
3. Click "Add an application" → "Self-hosted"
4. Fill in:
   - Application name: `DDD Blog Admin`
   - Session duration: `24 hours`
   - Application domain:
     - Subdomain: `blog`
     - Domain: `deepdarkdiving.com`
     - Path: `/admin`
5. Click "Next"
6. Add policy:
   - Policy name: `Admin Only`
   - Action: `Allow`
   - Configure rules:
     - Selector: `Emails`
     - Value: [your email address]
7. Click "Next" → "Add application"

### 8. Test Your Blog

1. Visit `https://blog.deepdarkdiving.com`
   - Should see empty blog with DDD branding
2. Visit `https://blog.deepdarkdiving.com/admin`
   - Should prompt for email authentication
   - Enter your admin email
   - Check email for OTP code
   - Enter code to access admin panel

### 9. Create First Post

1. In admin panel, click "New Post"
2. Title: `Welcome to Deep Dark Diving Blog`
3. Content:
   ```markdown
   # Welcome!

   This is our new blog powered by Microfeed on Cloudflare.

   Stay tuned for diving insights, trip reports, and updates.
   ```
4. Upload featured image (optional)
5. Click "Publish"
6. View at `https://blog.deepdarkdiving.com`

### 10. Update Main Website

Add blog link to navigation in these files:
- index.html
- about.html
- services.html
- contact.html

```html
<li class="nav-item">
    <a class="nav-link" href="https://blog.deepdarkdiving.com">Blog</a>
</li>
```

## Troubleshooting

**"Account ID not found" during deployment:**
- Double-check Account ID in GitHub Secrets
- Ensure no extra spaces or quotes

**"Database not found":**
- Create D1 database: `wrangler d1 create ddd-blog-db`
- Update `database_id` in wrangler.toml

**"Cannot upload images":**
- Verify R2 bucket exists: `wrangler r2 bucket list`
- Check R2 access keys in GitHub Secrets

**"Custom domain not working":**
- Wait 5-10 minutes for DNS propagation
- Check Cloudflare DNS has CNAME record for `blog`
- Verify domain is on Cloudflare (not external DNS)

**"Access denied to /admin":**
- Verify Zero Trust application is active
- Check your email is in the Allow policy
- Try incognito/private browsing mode

## Next Steps

- [ ] Create 2-3 blog posts to test
- [ ] Set up Google Analytics (optional)
- [ ] Create custom 404 page (optional)
- [ ] Set up RSS reader integration (optional)
- [ ] Add social share buttons (optional)

## Support

Need help? Check:
- Full README.md for detailed docs
- Microfeed: https://github.com/microfeed/microfeed/issues
- Cloudflare Community: https://community.cloudflare.com/

## Estimated Time

- **Minimum setup**: ~30 minutes
- **With customization**: ~60 minutes
- **Monthly maintenance**: ~5 minutes

## Cost

**$0/month** within Cloudflare free tiers for:
- Up to 500 builds/month
- 10GB R2 storage
- 10M R2 requests/month
- 5GB D1 database
- 50 Zero Trust users
