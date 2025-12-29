# Deep Dark Diving Blog - Deployment Checklist

Use this checklist to track your setup progress.

## Pre-Deployment

### Cloudflare Account Setup
- [ ] Cloudflare account created
- [ ] Account ID copied and saved
- [ ] API Token created with correct permissions
  - [ ] Edit Cloudflare Workers
  - [ ] Read/Write Pages
  - [ ] Read/Write R2
  - [ ] Read/Write D1
- [ ] R2 Access Key ID created and saved
- [ ] R2 Secret Access Key created and saved

### GitHub Setup
- [ ] GitHub account created
- [ ] Microfeed repository forked
- [ ] Repository cloned locally

## Configuration

### GitHub Secrets
- [ ] `CF_ACCOUNT_ID` added
- [ ] `CF_API_TOKEN` added
- [ ] `R2_ACCESS_KEY_ID` added
- [ ] `R2_SECRET_ACCESS_KEY` added

### Local Files
- [ ] Custom CSS copied to `public/styles/`
- [ ] Templates copied to `src/templates/`
- [ ] `microfeed.config.json` copied to root
- [ ] `wrangler.toml` copied to root
- [ ] Account ID updated in `wrangler.toml`
- [ ] DDD logo added to `public/images/`

### Cloudflare Resources
- [ ] D1 database created (`wrangler d1 create ddd-blog-db`)
- [ ] Database ID updated in `wrangler.toml`
- [ ] R2 bucket created (`wrangler r2 bucket create ddd-blog-media`)

## Deployment

### Initial Deploy
- [ ] Code committed to GitHub
- [ ] GitHub Actions workflow triggered
- [ ] Deployment successful (check Actions tab)
- [ ] Cloudflare Pages project visible in dashboard
- [ ] Test URL working (e.g., `ddd-blog.pages.dev`)

### Custom Domain
- [ ] Custom domain added in Pages settings
- [ ] Domain: `blog.deepdarkdiving.com` configured
- [ ] DNS records auto-created
- [ ] SSL certificate issued (automatic)
- [ ] HTTPS working on custom domain

### Authentication
- [ ] Zero Trust dashboard accessed
- [ ] Application created for `/admin` path
- [ ] Admin email(s) added to Allow policy
- [ ] Test login to `/admin` successful
- [ ] Email OTP received and working

## Testing

### Homepage
- [ ] Homepage loads at `blog.deepdarkdiving.com`
- [ ] DDD branding visible (black background, red accent)
- [ ] DM Sans font loading
- [ ] Navigation menu working
- [ ] Logo displaying
- [ ] Links to main site working

### Admin Panel
- [ ] Can access `/admin` with authentication
- [ ] "New Post" button working
- [ ] Post editor loads correctly
- [ ] Can write Markdown content
- [ ] Image upload works
- [ ] Draft saving works
- [ ] Publishing works

### Blog Post
- [ ] First test post created
- [ ] Post visible on homepage
- [ ] Individual post page loads
- [ ] Formatting looks correct
- [ ] Images display properly
- [ ] Navigation between posts works
- [ ] Back to homepage works

### Mobile Responsive
- [ ] Test on mobile device or DevTools
- [ ] Navigation responsive
- [ ] Content readable
- [ ] Images scale correctly
- [ ] Admin panel usable on mobile

## Integration

### Main Website
- [ ] "Blog" link added to navigation
- [ ] Link added to `index.html`
- [ ] Link added to `about.html`
- [ ] Link added to `services.html`
- [ ] Link added to `contact.html`
- [ ] All links tested

### SEO & Discovery
- [ ] RSS feed working (`/rss.xml`)
- [ ] Sitemap generated (`/sitemap.xml`)
- [ ] Open Graph tags working (test with social media)
- [ ] Twitter Card tags working
- [ ] Favicon visible

### Optional Enhancements
- [ ] Google Analytics added (if desired)
- [ ] Social share buttons added (if desired)
- [ ] Comment system configured (if desired)
- [ ] Newsletter signup added (if desired)

## Post-Deployment

### Documentation
- [ ] Admin login credentials documented
- [ ] Deployment process documented for team
- [ ] Backup procedure documented
- [ ] Troubleshooting guide reviewed

### Monitoring
- [ ] Cloudflare Pages analytics reviewed
- [ ] R2 usage checked (should be minimal)
- [ ] D1 usage checked (should be minimal)
- [ ] Build quota checked (should be well under 500/month)

### Content Plan
- [ ] First 3-5 blog posts drafted
- [ ] Publishing schedule determined
- [ ] Author guidelines created (if multiple authors)
- [ ] Image requirements documented

## Maintenance Schedule

### Weekly
- [ ] Check for new blog post to publish
- [ ] Review analytics (if configured)
- [ ] Check for broken links

### Monthly
- [ ] Review Cloudflare usage (should stay in free tier)
- [ ] Backup D1 database (`wrangler d1 export`)
- [ ] Check for Microfeed updates
- [ ] Review and update content as needed

### Quarterly
- [ ] Review and update templates if needed
- [ ] Audit old posts for accuracy
- [ ] Consider new features or improvements

## Rollback Plan

If issues occur:
- [ ] Previous deployment URL saved
- [ ] Cloudflare Pages allows instant rollback
- [ ] D1 backup available for restore
- [ ] Contact info for support ready

## Success Criteria

Blog is successfully deployed when:
- [x] Blog loads at `blog.deepdarkdiving.com`
- [x] DDD branding matches main site
- [x] Admin can create and publish posts
- [x] Posts display correctly on frontend
- [x] Mobile experience is good
- [x] All navigation works
- [x] Authentication protects admin area
- [x] Costs remain $0/month

## Support Resources

- **Microfeed**: https://github.com/microfeed/microfeed
- **Cloudflare Pages**: https://developers.cloudflare.com/pages/
- **Cloudflare R2**: https://developers.cloudflare.com/r2/
- **Cloudflare D1**: https://developers.cloudflare.com/d1/
- **Zero Trust**: https://developers.cloudflare.com/cloudflare-one/

## Notes

Add any deployment-specific notes here:
- Deployment date: _______________
- Deployed by: _______________
- Initial post count: _______________
- Custom configurations: _______________

---

**Status**: [ ] Not Started | [ ] In Progress | [ ] Complete

**Completion Date**: _______________
