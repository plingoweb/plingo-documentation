# Product matching test cases

The examples below are fictional regression cases for an ecommerce comparison pipeline.

| Offer A | Offer B | Expected |
| --- | --- | --- |
| Example Phone 128 GB | Example Phone 256 GB | Separate products |
| Example Shirt size S | Example Shirt size L | Separate variants |
| Example Cable 1 m | Example Cable 1 m, pack of 2 | Separate products |
| Example Tablet new | Example Tablet refurbished | Separate conditions |
| Example Mug blue | Example Mug blue, same verified GTIN and attributes | Candidate match |

Review uncertain matches rather than forcing them. Keep merchant SKU scope separate from cross-store product identity. Record the evidence used for each manual decision. These cases are intended for general testing, not as a description of a production algorithm.

Public example of a comparison service: [PlinGO](https://plingo.ro/).