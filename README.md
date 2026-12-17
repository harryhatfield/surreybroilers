# surreybroilers.co.uk

Static website for Surrey Broilers Limited (company no. 17641036), a Tyler's Chicken Farms company (no. 17640924) and a franchisee of The Zero Miles Meat Company.

## Structure

```
index.html                  The whole site, one page: header, hero, collection, how we farm,
                            butcher quote, Tyler's story, ZMMC network, contact, footer
brand/index.html            Brand guidelines page (linked from the footer)
brand/*.svg                 Logo files: stacked, stacked reversed, horizontal (green and cream),
                            mark in circle, hen only
img/*.jpg, img/*.png        Photos and the Back British Farming badge
```

No build step. Plain HTML and CSS, with one Google Fonts stylesheet (Roboto Slab). Open `index.html` in a browser to preview.

## Brand

- Bottle green `#006A4E` (hover `#00503B`) replaces the Berkshire Broilers rust red
- Cream `#FBF2E2`, cream dark `#F3E6CC`, ink `#2B2118`
- ZMMC charcoal `#161E1E` and gold `#D1BD82`, used only on the network band and badge
- Headings in Roboto Slab, body text in the system sans, matching berkshirebroilers.co.uk
- The hen is traced from the Berkshire Broilers artwork. The wordmark is set in Caprasimo with a slight wobble filter, as a stand-in for the Berkshire logo font. Swap in the real font once it's known.

## Open items before launch

- [ ] Confirm the info@surreybroilers.co.uk mailbox exists
- [ ] Add Facebook and Instagram links to the contact section and footer once the accounts exist
- [ ] Replace the photos with Hampton Estate shots once the first Surrey flock is out
- [ ] Add collection dates once Hampton Estate Beef Days for 2027 are set
- [ ] Update the vending machine card when it's approved
- [ ] Reset the logo wordmark in the original Berkshire Broilers font
- [ ] Add a favicon (use `brand/surrey-broilers-mark.svg`) and Open Graph image
- [ ] Add privacy policy and terms pages, as on berkshirebroilers.co.uk

## Deploy

Hosted on GitHub Pages from the `main` branch root, with the custom domain set in `CNAME`.
DNS is on Cloudflare: apex A records to GitHub Pages (185.199.108.153, .109.153, .110.153, .111.153)
and `www` CNAME to `harryhatfield.github.io`, all DNS only (grey cloud).
