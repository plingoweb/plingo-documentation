# Product feed validation checklist

Use this checklist before integrating a store catalogue with a price comparison service. These are general recommendations, not a specification of a private interface.

| Check | Expected behaviour |
| --- | --- |
| Encoding | Decode the agreed encoding; reject malformed records. |
| Required columns | Map SKU, title, price, currency and availability explicitly. |
| XML | Do not resolve external entities or network references. |
| CSV | Handle quoted commas, quotes and multiline fields with a parser. |
| Numeric values | Reject invalid or negative prices; do not use zero for unavailable products. |
| Identity | Check variant attributes before merging offers from different stores. |
| Imports | Preserve the last valid snapshot when a download or parse fails. |
| Privacy | Do not include private supplier URLs or credentials in fixtures and error reports. |

A companion synthetic fixture can be used to test quoted CSV fields. It contains no production records. Use the actual merchant's agreed format for real integration tests.

Consumer-facing example: [PlinGO](https://plingo.ro/).