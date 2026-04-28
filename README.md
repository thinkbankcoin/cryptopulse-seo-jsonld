# CryptoPulse SEO - JSON-LD Structured Data

Structured data (JSON-LD) for all pages of [cryptopulse.top](https://www.cryptopulse.top/).

## Files

| File | Page | Schema Types |
|------|------|-------------|
| `homepage.jsonld` | `/` | Organization, WebSite, SoftwareApplication |
| `news.jsonld` | `/news` | CollectionPage, BreadcrumbList |
| `market.jsonld` | `/market` | WebPage, BreadcrumbList |
| `about.jsonld` | `/about` | AboutPage, BreadcrumbList |
| `contact.jsonld` | `/contact` | ContactPage, BreadcrumbList |
| `privacy.jsonld` | `/privacy` | WebPage, BreadcrumbList |

## How to Use

Add each JSON-LD block into the `<head>` section of the corresponding page:

```html
<script type="application/ld+json">
  <!-- paste content here -->
</script>
```

Or dynamically inject via JavaScript:

```js
const script = document.createElement('script');
script.type = 'application/ld+json';
script.textContent = JSON.stringify(jsonldData);
document.head.appendChild(script);
```

## Validation

Test each file at [Google Rich Results Test](https://search.google.com/test/rich-results) or [Schema.org Validator](https://validator.schema.org/).
