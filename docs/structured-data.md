# Product structured data example

A fictional example (not a live offer):

```json
{
  "@context": "https://schema.org",
  "@type": "Product",
  "name": "Example travel mug",
  "offers": {
    "@type": "Offer",
    "price": "49.90",
    "priceCurrency": "RON",
    "availability": "https://schema.org/InStock",
    "url": "https://example.invalid/mug"
  }
}
```

Publish only values that match the visible page. Do not invent ratings, reviews, stock or offers. Validate the appropriate product experience using [Google's documentation](https://developers.google.com/search/docs/appearance/structured-data/product). Eligibility is not a guarantee of rich results. This fixture uses a reserved, non-operational domain.
