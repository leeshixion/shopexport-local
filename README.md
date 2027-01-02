# ShopExport Local — Shopify Product Exporter without Monthly Subscription — Local Store & Image ZIP Downloader

Export Shopify products and variants to CSV or JSON, detect themes and apps, and save HD product images. ShopExport Local is a Shopify product exporter without a monthly subscription and a local store and image ZIP downloader. It works with the public catalog of the Shopify storefront you already have open, requiring neither a Shopify admin login nor an API key. Preview any accessible public catalog and export up to 25 products for free. As an alternative to ecommerce research SaaS, **Pro costs $24 once**, compared with about $468 to $1,188 per year for PPSPY.

**[Install Free on Microsoft Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/lncliiapnfiikhnpdlnkgmainekoadak)** &nbsp;&nbsp;·&nbsp;&nbsp; **[Unlock Pro Lifetime on Payhip ($24 one-time)](https://payhip.com/b/etMWS)**

One-time lifetime purchase. Works across Chrome, Edge, and Firefox. Pure offline activation. For personal use across your own browsers.

[Screenshots](#screenshots) · [Free vs. Pro](#free-vs-pro-one-time-lifetime) · [How It Works](#how-it-works-3-steps) · [Privacy](#100-local-privacy-architecture) · [FAQ](#faq)

## Screenshots

![ShopExport Local detecting a Shopify theme and apps and previewing product variants](assets/screenshot-1-store-detect-preview-1280x800.png)

*Check the store's detected theme, apps, and catalog statistics.*

## Free vs. Pro (One-Time Lifetime)

| Feature | Free | Pro — $24 one-time lifetime |
|---|---|---|
| Theme and app detection | Yes | Yes |
| Catalog stats preview | Yes | Yes |
| CSV or JSON export | Up to 25 products | Full store |
| Full-store export of every product and variant | No | Yes |
| Shopify import-ready CSV | No | Yes |
| Collection-filtered export | No | Yes |
| Price and tag analytics CSV | No | Yes |
| Bulk HD product image ZIP | No | Yes |
| Billing | Free | One payment; no automatic renewal |

**[Unlock Pro Lifetime on Payhip ($24 one-time)](https://payhip.com/b/etMWS)**

![ShopExport Local Pro downloading Shopify product images into a bulk ZIP](assets/screenshot-2-pro-image-zip-1280x800.png)

*Pro bundles HD product images into a ZIP and shows download progress.*

![ShopExport Local Pro previewing products filtered to a Shopify collection](assets/screenshot-3-analytics-collection-1280x800.png)

*Limit a Pro export to a selected collection.*

## What gets exported

- Flat spreadsheet CSV with one row per variant: product ID, title, handle, vendor, product type, tags, variant title, SKU, price, compare-at price, availability, image URLs, product URL, and creation and update dates.
- Theme name, theme ID, currency, and detected apps such as Klaviyo, Judge.me, Loox, Recharge, Yotpo, Privy, Smile.io, Gorgias, and PageFly.
- Catalog stats: product, variant, and image counts, price range, top vendors, and top tags.

Pro can export the full store or a selected collection and create price and tag analytics, including compare-at markdown percentages by vendor, product type, and tag. Bulk HD image downloads run four images at a time, with a 200 ms pause between batches, automatic retries when the image CDN returns a rate-limit response, a progress bar, and a Cancel option.

## Limitations

ShopExport Local works with public Shopify storefront data. If the page is not a Shopify store, or the store blocks its public products feed, the extension shows a message instead of creating a broken file. Review any CSV before importing it into a store you control, and use only content you have the rights to use.

## How It Works (3 Steps)

1. **Install** [ShopExport Local](https://microsoftedge.microsoft.com/addons/detail/lncliiapnfiikhnpdlnkgmainekoadak) in Microsoft Edge and open the Shopify storefront whose catalog you need.
2. **Inspect** the store by clicking the ShopExport Local icon and choosing **Open ShopExport Studio**. Check the detected theme, apps, prices, and variants.
3. **Download** CSV or JSON. Upgrade to Pro when you need the full catalog, a single collection, price and tag analytics, or a ZIP of HD product images.

## 100% Local Privacy Architecture

Catalog and image requests go only to the Shopify store and image CDN you are viewing. ShopExport Local does not upload the catalog to our servers. No analytics, no account, and no remote license check.

- `activeTab`: grants access to the current tab when you click the extension.
- `scripting`: reads the public catalog from the current tab.
- `storage`: stores extension data and your Pro activation locally.

Zero cloud upload and zero telemetry: the only catalog and image traffic is between your browser, the Shopify store, and the image CDN.

Read the [Privacy Policy](https://printpackmaker.com/privacy). This repository hosts the product overview; install the extension from the official Microsoft Edge Add-ons link above.

## FAQ

### Does it work on Chrome / Brave / Arc / Edge?

ShopExport Local is distributed through [Microsoft Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/lncliiapnfiikhnpdlnkgmainekoadak) for desktop Edge. Although Chrome, Brave, and Arc share the Chromium extension platform, the supported installation and updates for this release come through Edge. Open the storefront in Edge before launching the studio.

### Is this a monthly subscription?

No recurring billing is involved. Use the free catalog preview indefinitely, or buy [ShopExport Local Pro for $24](https://payhip.com/b/etMWS) when a full-store export or image download is needed.

### Does it send my data to any server?

No catalog is uploaded to PrintPackMaker, and the extension collects no analytics. Your browser downloads public product data from the store and, for image ZIPs, downloads images from its CDN before packing the ZIP locally.

### How do I activate my Pro license key?

Retrieve your Pro key from the Payhip receipt or confirmation email. Open ShopExport Studio, click **Unlock Pro** in the top-right corner, enter the key, and click **Activate**. No remote license check is performed.

### How do I export all Shopify products and variants to CSV?

Launch ShopExport Local on the public storefront. The free export includes up to 25 products; Pro exports the full store. The flat CSV puts each variant on its own row with its SKU, price, compare-at price, availability, and image URLs.

### Can I bulk download Shopify product images without saving each one?

Yes. Pro downloads HD product images four at a time and packages them into one ZIP. A progress bar and Cancel option let you monitor or stop the download.

### How do I find out which Shopify theme and apps a store uses?

Open the free studio on that store. Theme and app detection shows the theme name and ID, the currency, and detected apps such as Klaviyo, Judge.me, Recharge, and Yotpo.

### Can I export only one Shopify collection?

Yes. Pro supports collection-filtered exports and can also generate a Shopify import-ready CSV. Review the file before importing it into a store you own.

### Why can't the extension export a particular store?

Some stores block access to their public products feed, and some sites do not run on Shopify. In those cases ShopExport Local displays an explanatory message. It cannot access private store data.

### What if my Shopify exporter key is missing or rejected?

Copy the complete key again from the Payhip email for ShopExport Local; keys for the other PrintPackMaker tools are separate. If the key is still rejected, reply to the purchase receipt so support can check your order.

## Support and non-affiliation

Support: [PrintPackMaker](https://printpackmaker.com), [contact support](https://printpackmaker.com/contact), or reply to your Payhip receipt email.

ShopExport Local is an independent browser extension. Shopify is a trademark of Shopify Inc. PPSPY and other product names belong to their respective owners. This product is not affiliated with, sponsored by, or endorsed by Shopify or PPSPY.

## More Local-First Browser Tools by PrintPackMaker

Sellers and researchers can pair ShopExport Local with these other PrintPackMaker extensions, each processed locally in the browser.

| Tool | What it does | GitHub overview | Install free | Pro lifetime |
|---|---|---|---|---|
| **AI Chat Local Exporter** | Save ChatGPT, Claude, Gemini, and Grok chats as Markdown, PDF, JSON, or Word | [ai-chat-local-exporter](https://github.com/leeshixion/ai-chat-local-exporter) | [Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/ccbgkdlpfnidjgbcimknoopellmmbaim) | [Payhip — $12](https://payhip.com/b/0d3I2) |
| **MailVault Local** | Archive open Gmail threads as tax and legal PDF binders | [mailvault-local](https://github.com/leeshixion/mailvault-local) | [Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/nhdphbehjgplhboocpjnihkmpccmiecj) | [Payhip — $25](https://payhip.com/b/GzSCF) |
| **MapLeads Local** | Export Google Maps business leads and find prospects without websites | [mapleads-local](https://github.com/leeshixion/mapleads-local) | [Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/acmbhliipehhfbcnlponfjbmobbpkfcc) | [Payhip — $29](https://payhip.com/b/MBCyg) |
| **ShopExport Local** | Export Shopify products and variants, detect themes, and download images | [shopexport-local](https://github.com/leeshixion/shopexport-local) | [Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/lncliiapnfiikhnpdlnkgmainekoadak) | [Payhip — $24](https://payhip.com/b/etMWS) |
| **KDP Profit Lens** | Estimate Amazon KDP sales and calculate book royalties | [kdp-profit-lens](https://github.com/leeshixion/kdp-profit-lens) | [Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/ndpldgjccnkoggeckmofnaeccabfnenc) | [Payhip — $24](https://payhip.com/b/zjgl7) |
| **PrintPack Ratio Cropper** | Crop artwork into five print ratios with embedded DPI metadata | [printpack-ratio-cropper](https://github.com/leeshixion/printpack-ratio-cropper) | [Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/cppgijicaajnkdihonccfbnbbdpbejda) | [Payhip — $15](https://payhip.com/b/bo4Fk) |
