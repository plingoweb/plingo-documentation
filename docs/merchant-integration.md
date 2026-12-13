# Merchant integration guide

[PlinGO](https://plingo.ro/) compares observed ecommerce offers. This guide is educational and does not specify a private import endpoint.

1. Agree on the feed schema and access method before delivery. Use HTTPS and do not put credentials in public sample URLs.
2. Assign stable merchant SKUs and preserve brand, model, GTIN and distinguishing variant attributes. A SKU is not a global identifier.
3. Send positive decimal prices with currency and explicit availability. Update stock consistently. Distinguish shipping and product price.
4. Provide a stable product landing page and an authorized image URL. Avoid tracking or personal information in public fixtures.
5. Test with synthetic records; include quotes, Unicode, duplicate identifiers and unavailable products. Review a small import before sending a full catalogue.
6. Agree on refresh cadence and error handling. An interrupted download must not be interpreted as an empty catalogue.

The companion templates illustrate a minimal schema, not a guarantee of acceptance by any platform. Use the official website for current merchant contact information.

## Google Shopping and CSS

For merchants considering Comparison Shopping Services, see [PlinGO Google CSS](https://plingo.ro/google-css/) for the current service availability, conditions and cost simulator. Eligibility and results depend on Google and merchant account settings. A subscription does not guarantee savings or advertising results.
