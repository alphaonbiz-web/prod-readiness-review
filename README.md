# AI Automation Lab: Production Readiness Review site

Static site for GitHub Pages: no build step, no JavaScript, no cookies.

## 1. Fill in the placeholders (5 minutes)

Find and replace these in all four `.html` files:

| Placeholder | Replace with | Example |
|---|---|---|
| `{{EMAIL}}` | The email address clients and Stripe will see | `jay@yourdomain.com` or a dedicated Gmail |
| `{{FULL_NAME}}` | Your legal name, matching your Stripe account | `Jay Smith` |
| `{{CITY}}` | Your city | `Regina` |
| `{{DATE}}` | Today's date, for "Last updated" | `December 1, 2026` |

Command-line version (macOS; on Linux drop the `''` after `-i`):
```
sed -i '' -e 's/{{EMAIL}}/you@example.com/g' -e 's/{{FULL_NAME}}/Your Name/g' \
  -e 's/{{CITY}}/Regina/g' -e 's/{{DATE}}/December 1, 2026/g' *.html
```
Then check that nothing is left: `grep -n "{{" *.html` should print nothing.

## 2. Publish on GitHub Pages

1. Create a new **public** repository, for example `readiness-review` (or `<username>.github.io` for a root URL).
2. Upload all files, including `.nojekyll`.
3. Go to **Settings → Pages → Build and deployment**, set Source to *Deploy from a branch*, choose branch `main` and folder `/ (root)`, then click **Save**.
4. After about a minute, the site is live at `https://<username>.github.io/readiness-review/`.
5. Open it on your phone and click every link (Terms, Refund, Privacy and the email links).

## 3. Give it to Stripe

Use the full URL from step 2 as your business website. Stripe checks for: what you sell, prices with the currency (USD is shown), contact email, refund policy, terms and privacy policy. All of these are on the site.

Later, a custom domain (about USD $12 a year) and a matching email address make Stripe's ownership check smoother. Add it under **Settings → Pages → Custom domain**.

## 4. When your employer approval arrives

- Replace the "Join the waitlist" button with your Stripe Payment Link: in `index.html`, change the `mailto:` link on the button to the Payment Link URL and rename the button "Book a review".
- Change "Booking opens soon" in the hero, the "How do I pay?" FAQ and the contact paragraph.
- Update `{{DATE}}` on the policy pages whenever you change them.

## Notes

- The policies are plain-language templates, not legal advice. Have a lawyer look over `terms.html` before you have many clients.
- GitHub Pages can't set HTTP security headers. The pages set a Content-Security-Policy and Referrer-Policy through `<meta>` tags instead. If a prospect runs your own scanner against the site, that's the honest answer. If you move to Cloudflare Pages or Netlify later, add real headers there.
- Edit `style.css` to change colors: `--pen` is the red annotation color, `--mark` is the highlight.
