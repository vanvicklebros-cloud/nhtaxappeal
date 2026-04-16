# Terminal Commands — SEO Fixes, GSC Verification & Git Push

Run these commands from your local machine terminal. Each section is independent.

---

## 1. WISCONSIN — SEO Fixes

Navigate to your Wisconsin project folder first:

```bash
cd ~/path/to/wisconsintaxappeal
```

### Fix blog page (Texas/LowerMyCommercialTax copy-paste error)

```bash
sed -i '' 's|title="Resources & Blog | LowerMyCommercialTax.com"|title="Resources \& Blog | WisconsinTaxAppeal.com"|' src/pages/blog/index.astro

sed -i '' 's|description="Texas commercial property tax guides, county-by-county breakdowns, and protest strategies from LowerMyCommercialTax.com experts."|description="Wisconsin property tax appeal guides, county-by-county breakdowns, and Board of Review strategies from WisconsinTaxAppeal.com experts."|' src/pages/blog/index.astro
```

### Fix broken /faq footer link (returns 404 — should point to homepage FAQ section)

```bash
sed -i '' 's|href="/faq"|href="/#faq"|g' src/layouts/BaseLayout.astro
```

### Add Google Search Console verification meta tag

Add this line in `src/layouts/BaseLayout.astro` inside the `<head>` section (right after the viewport meta tag):

```html
<meta name="google-site-verification" content="QmN8HzJ12DP0UBbyJNPUTWGVEsN3cRoPLZG4gTf_SoE" />
```

### Commit and push

```bash
git add -A
git commit -m "Fix blog page Texas references, /faq 404, add GSC verification"
git push origin main
```

After the Netlify deploy finishes, go to Google Search Console > wisconsintaxappeal.com property > Settings > Ownership verification and click VERIFY using the HTML tag method.

---

## 2. NEW HAMPSHIRE — Git Push & GSC Verification

Navigate to your NH project folder:

```bash
cd ~/path/to/nhtaxappeal
```

### Add Google Search Console verification meta tag

In `layouts/BaseLayout.astro`, add this line inside `<head>` (after line 31, the description meta tag):

```html
<meta name="google-site-verification" content="VmRUlaTlnUcP8gqi8V8Gdcu18La4-RDoshTB-yYrju0" />
```

### Initialize git and push to GitHub

```bash
git init
git remote add origin https://github.com/vanvicklebros-cloud/nhtaxappeal.git
git add -A
git commit -m "Initial commit — NH Tax Appeal site with SEO fixes and GSC verification"
git branch -M main
git push -u origin main
```

After push, verify in GSC using the HTML tag method.

---

## 3. VERMONT — Git Push & GSC Verification

Navigate to your VT project folder:

```bash
cd ~/path/to/vermonttaxappeal
```

### Add Google Search Console verification meta tag

In `src/layouts/BaseLayout.astro`, add this line inside `<head>` (after the viewport meta tag):

```html
<meta name="google-site-verification" content="PiZoX6L5aDqBnwcgzpzmxor3ynC0NHC6h3rn93-Lxog" />
```

### Initialize git and push to GitHub

```bash
git init
git remote add origin https://github.com/vanvicklebros-cloud/vermonttaxappeal.git
git add -A
git commit -m "Initial commit — VT Tax Appeal site with SEO fixes and GSC verification"
git branch -M main
git push -u origin main
```

After push, verify in GSC using the HTML tag method.

---

## 4. VERIFY ALL 3 IN GOOGLE SEARCH CONSOLE

After each site deploys with the verification meta tag:

1. Go to https://search.google.com/search-console
2. Select the property (wisconsintaxappeal.com, nhtaxappeal.com, or vermonttaxappeal.com)
3. If it shows "Verify ownership", expand "HTML tag" under "Other verification methods"
4. Click VERIFY

---

## Summary of What Was Fixed

| Site | Issue | Fix |
|------|-------|-----|
| Wisconsin | Blog page says "Texas" and "LowerMyCommercialTax" | Changed to Wisconsin/WisconsinTaxAppeal |
| Wisconsin | Footer /faq link returns 404 | Changed to /#faq (homepage section) |
| All 3 | Not in Google Search Console | Properties added, verification tags provided |
| All 3 | Need to push to GitHub repos | Git commands provided above |
