# I'm Alive - Legal Documentation

Official Privacy Policy, Terms of Service, and Documentation Hub for the I'm Alive mobile application.

## 📁 Files

- **`index.html`** - Main documentation hub (landing page)
- **`privacy-policy.html`** - Complete GDPR/CCPA compliant privacy policy
- **`terms-of-service.html`** - Comprehensive terms of service agreement

## 🚀 Deployment to GitHub Pages

### Option 1: Quick Deploy (Recommended)

1. **Create a new repository** on GitHub:
   ```
   Repository name: imalive-docs
   Description: Legal documentation for I'm Alive app
   Public repository (for GitHub Pages)
   ```

2. **Upload files**:
   - Go to your repository
   - Click "Add file" → "Upload files"
   - Drag and drop: `index.html`, `privacy-policy.html`, `terms-of-service.html`
   - Commit changes

3. **Enable GitHub Pages**:
   - Go to repository Settings → Pages
   - Source: Deploy from a branch
   - Branch: `main` / `root`
   - Save

4. **Access your site**:
   ```
   https://codesci-ai.github.io/im-alive/
   ```

### Option 2: Using Git CLI

```bash
# Create new repository on GitHub first, then:

cd /Users/apple/Claude-Scie

# Initialize git repository
git init

# Add files
git add index.html privacy-policy.html terms-of-service.html

# Create README (optional)
git add README.md

# Commit
git commit -m "Initial commit: Add legal documentation"

# Add remote
git remote add origin https://github.com/codesci-ai/im-alive.git

# Push to GitHub
git branch -M main
git push -u origin main

# Enable GitHub Pages in repository settings
```

## 🔗 Using These URLs in Your App

### iOS (Swift/SwiftUI)

```swift
struct SettingsView: View {
    var body: some View {
        List {
            Section("Legal") {
                Link("Privacy Policy", destination: URL(string: "https://codesci-ai.github.io/im-alive/privacy-policy.html")!)
                Link("Terms of Service", destination: URL(string: "https://codesci-ai.github.io/im-alive/terms-of-service.html")!)
            }
        }
    }
}
```

### Android (Kotlin)

```kotlin
// In your Settings Fragment/Activity
binding.privacyPolicyButton.setOnClickListener {
    val intent = Intent(Intent.ACTION_VIEW).apply {
        data = Uri.parse("https://codesci-ai.github.io/im-alive/privacy-policy.html")
    }
    startActivity(intent)
}
```

### App Store Connect

When submitting to App Store, use these URLs:
- **Privacy Policy URL**: `https://codesci-ai.github.io/im-alive/privacy-policy.html`
- **Terms of Service URL**: `https://codesci-ai.github.io/im-alive/terms-of-service.html`
- **Support URL**: `https://codesci-ai.github.io/im-alive/`

### Google Play Console

In App Content → Privacy Policy:
- **Privacy Policy URL**: `https://codesci-ai.github.io/im-alive/privacy-policy.html`

## 📋 Customization Checklist

Before deploying, replace placeholder text:

### In all HTML files:

- [ ] `[Your Company Name]` → Your actual company name
- [ ] `privacy@imalive.app` → Your actual email
- [ ] `support@imalive.app` → Your actual support email
- [ ] `legal@imalive.app` → Your actual legal email
- [ ] `dpo@imalive.app` → Your DPO email (if applicable)
- [ ] `[Your Jurisdiction]` → Your legal jurisdiction (e.g., "California, USA")
- [ ] `[Street Address]` → Your business address
- [ ] `[City, State ZIP]` → Complete address
- [ ] `https://imalive.app` → Your actual website
- [ ] App Store/Play Store links → Your actual app links

### Custom Domain (Optional)

To use a custom domain (e.g., `docs.imalive.app`):

1. **Add CNAME file** to repository root:
   ```
   docs.imalive.app
   ```

2. **Configure DNS** (at your domain registrar):
   ```
   Type: CNAME
   Name: docs
   Value: codesci-ai.github.io
   ```

3. **Update GitHub Pages settings**:
   - Settings → Pages → Custom domain
   - Enter: `docs.imalive.app`
   - Enable "Enforce HTTPS"

4. **Update URLs in app** to use custom domain:
   ```
   https://docs.imalive.app/privacy-policy.html
   https://docs.imalive.app/terms-of-service.html
   ```

## 🎨 Design System

All HTML files use a consistent design system:

### Colors
- Primary Orange: `#FF6B35`
- Primary Pink: `#FFB5A7`
- Primary Blue: `#4A90E2`
- Background: `#F7F7F7`
- Text Primary: `#2C2C2C`
- Text Secondary: `#8C8C8C`

### Typography
- Font Family: SF Pro (Apple) / Roboto (Android)
- Headings: Bold, 32-48px
- Body Text: Regular, 16px
- Line Height: 1.6-1.8

### Responsive Design
- Mobile-first approach
- Breakpoint: 768px
- Touch-friendly tap targets (44px minimum)

## ✅ Compliance Checklist

### Privacy Policy Compliance

- [x] GDPR compliant (EU)
- [x] CCPA compliant (California)
- [x] COPPA compliant (Children's privacy)
- [x] App Store guidelines compliant
- [x] Google Play policies compliant

### Terms of Service Compliance

- [x] Clear user agreement
- [x] Intellectual property protection
- [x] Limitation of liability
- [x] Dispute resolution process
- [x] Emergency contact feature disclaimers

### Required Sections Included

**Privacy Policy:**
- ✓ Data collection practices
- ✓ Data usage and sharing
- ✓ User rights (GDPR/CCPA)
- ✓ Security measures
- ✓ Children's privacy
- ✓ Contact information
- ✓ Policy change notifications

**Terms of Service:**
- ✓ Eligibility requirements
- ✓ License grant and restrictions
- ✓ User conduct rules
- ✓ Payment terms
- ✓ Disclaimers and warranties
- ✓ Limitation of liability
- ✓ Termination conditions

## 📱 App Store Requirements

### iOS App Store

Required before submission:
- ✓ Privacy Policy URL
- ✓ Support URL
- ✓ Marketing URL (optional)

Privacy manifest required in Xcode:
- Declare all data collection
- Link to privacy policy
- Specify third-party SDKs

### Google Play

Required before submission:
- ✓ Privacy Policy URL (public, accessible)
- ✓ Data safety section filled out
- ✓ Target audience and content rating

## 🔄 Updating Documents

### When to Update

Update privacy policy when:
- Adding new data collection
- Changing data usage practices
- Adding third-party services
- Legal requirements change

Update terms of service when:
- Adding new features
- Changing pricing
- Modifying user rights
- Legal requirements change

### Update Process

1. **Edit HTML files** with changes
2. **Update "Last Updated" date** at top of document
3. **Add version entry** in "Changes" section
4. **Commit to GitHub**:
   ```bash
   git add privacy-policy.html
   git commit -m "Update: [description of changes]"
   git push
   ```
5. **Notify users** via in-app notification (for material changes)
6. **Update version number** in Version History section

## 🧪 Testing

Before going live, test:

### Accessibility
- [ ] Screen reader compatible
- [ ] Keyboard navigation works
- [ ] Color contrast meets WCAG 2.1 AA standards
- [ ] Text scales properly (zoom 200%)

### Responsiveness
- [ ] Renders correctly on mobile (320px width)
- [ ] Renders correctly on tablet (768px width)
- [ ] Renders correctly on desktop (1200px width)
- [ ] All links work on touch devices

### Browser Compatibility
- [ ] Safari (iOS)
- [ ] Chrome (Android)
- [ ] Firefox
- [ ] Edge

### Links
- [ ] All internal links work
- [ ] All email links open mail client
- [ ] All external links open in new tab
- [ ] Navigation between documents works

## 📊 Analytics (Optional)

To track page views, add Google Analytics or Plausible:

### Google Analytics

Add before `</head>` in all HTML files:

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

### Plausible (Privacy-focused)

```html
<script defer data-domain="yourdomain.com" src="https://plausible.io/js/script.js"></script>
```

## 🛡️ Security

### HTTPS
- GitHub Pages provides free SSL
- Enforce HTTPS in repository settings
- Update all URLs to use `https://`

### Content Security Policy

Add to `<head>` for enhanced security:

```html
<meta http-equiv="Content-Security-Policy" content="default-src 'self'; style-src 'self' 'unsafe-inline'; script-src 'self' 'unsafe-inline' https://www.googletagmanager.com;">
```

## 📞 Support

If you need help customizing these documents:

- **Legal Questions**: Consult with a qualified attorney in your jurisdiction
- **Technical Issues**: Create an issue in this repository
- **Design Customization**: Modify CSS styles in `<style>` tags

## 📄 License

These template documents are provided as-is for use with the I'm Alive app. You may modify them to suit your needs, but you should have them reviewed by a qualified attorney before using in production.

---

## 🚀 Quick Start Commands

```bash
# Clone/download files
cd /path/to/your/project

# Preview locally (Python)
python3 -m http.server 8000
# Then open: http://localhost:8000

# Preview locally (Node.js)
npx serve
# Then open: http://localhost:3000

# Deploy to GitHub Pages
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/codesci-ai/im-alive.git
git push -u origin main
```

## 📝 File Structure

```
imalive-docs/
├── index.html              # Documentation hub (landing page)
├── privacy-policy.html     # Privacy Policy
├── terms-of-service.html   # Terms of Service
└── README.md              # This file
```

## ⚡ Next Steps

1. [ ] Customize all placeholder text
2. [ ] Create GitHub repository
3. [ ] Upload files to repository
4. [ ] Enable GitHub Pages
5. [ ] Test all links and pages
6. [ ] Add URLs to App Store/Play Store listings
7. [ ] Link from within your app
8. [ ] Have documents reviewed by attorney (recommended)

---

**Need Help?** Open an issue or contact support@imalive.app

**Last Updated**: January 11, 2026
