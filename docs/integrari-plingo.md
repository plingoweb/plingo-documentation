# Integrări PlinGO pentru WordPress, WooCommerce, OpenCart și API

[English version](#english)

Catalogul public de integrări este destinat editorilor WordPress, comercianților și dezvoltatorilor care conectează cataloage de produse la PlinGO. Separă componentele de afișare de componentele de export și de automatizarea prin API.

## Module și extensii

| Integrare | Utilizare | Documentație și distribuție |
| --- | --- | --- |
| **PlinGO pentru WordPress** | Afișează widgeturi cu comparații de produse, istoricul prețurilor și colecții de produse în pagini sau articole. | [Română](https://ro.wordpress.org/plugins/plingo/) · [English](https://wordpress.org/plugins/plingo/) |
| **PlinGO Merchant Connect** | Generează local un feed privat Google Merchant XML din catalogul WooCommerce. Comerciantul conectează adresa feedului în PlinGO. | [Română](https://ro.wordpress.org/plugins/plingo-merchant-connect/) · [English](https://wordpress.org/plugins/plingo-merchant-connect/) |
| **PlinGO pentru OpenCart** | Exportă catalogul de produse din OpenCart pentru integrarea pe bază de feed. | [OpenCart Marketplace](https://www.opencart.com/index.php?route=marketplace%2Fextension%2Finfo&extension_id=52032) |

Verifică cerințele, compatibilitatea, instalarea și starea traducerilor în fiecare director oficial. Instalarea unui modul de export nu înseamnă că produsele vor fi publicate automat.

## API pentru dezvoltatori

API-ul de integrare este independent de platforma e-commerce. Documentația publică prezintă înregistrarea surselor Google Merchant XML, consultarea datelor magazinului și a feedurilor, programarea sincronizării și mediul de testare.

- [Documentație API în română](https://plingo.ro/dezvoltatori/)
- [Mediu de testare Sandbox](https://plingo.ro/dezvoltatori/sandbox/)
- [Specificație OpenAPI 3.1 - producție](https://plingo.ro/api/v1/openapi/?lang=ro)
- [Specificație OpenAPI 3.1 - Sandbox](https://plingo.ro/api/sandbox/v1/openapi/?lang=ro)
- [Solicită acces API](https://plingo.ro/dezvoltatori/sandbox/#api-request)

### Verificare în Sandbox

1. Consultă documentația și cere o cheie de test. Accesul Sandbox nu necesită cont de comerciant; solicitarea este supusă aprobării.
2. Descarcă feedul demonstrativ de mai jos și validează-l. Nu folosi produse, credențiale sau domenii de producție.
3. Utilizează domeniul demonstrativ returnat de operația de consultare a magazinului, înregistrează o sursă de test și verifică starea înainte de a programa sincronizarea.
4. Pentru producție, solicită autorizarea magazinului verificat și utilizează exclusiv chei de producție. Cheile Sandbox nu funcționează în producție.

```bash
curl -fsS 'https://plingo.ro/api/sandbox/v1/status/?lang=ro'
curl -fsS 'https://plingo.ro/api/sandbox/v1/sample-feed/?lang=ro' -o catalog-test.xml
curl -fsS -X POST 'https://plingo.ro/api/sandbox/v1/validate-feed/?lang=ro' \
  -H "Authorization: Bearer ${PLINGO_SANDBOX_KEY}" \
  -H 'Content-Type: application/xml' \
  --data-binary @catalog-test.xml
```

Variabila `PLINGO_SANDBOX_KEY` trebuie configurată local cu cheia obținută după aprobare. Nu copia cheia în fișiere publice.

### Câmpuri și stări

Pentru XML, păstrează identificatorii produselor, titlul, descrierea, URL-ul, imaginea, prețul și moneda, disponibilitatea și starea produsului. Furnizează marca, GTIN și MPN atunci când sunt aplicabile și disponibile; nu inventa identificatori. Verifică documentația pentru setul complet de câmpuri și regulile acestora.

Validarea structurii XML în Sandbox nu garantează validarea fiecărui produs sau acceptarea în producție. Răspunsul HTTP 202 la înregistrare sau sincronizare semnalează acceptarea solicitării, nu finalizarea importului. Consultă stările returnate de API și respectă permisiunile și limitele de utilizare.

Site oficial: [PlinGO](https://plingo.ro/).

---

<a id="english"></a>

# English

## PlinGO integration resources for developers

The public integration catalogue distinguishes content widgets, merchant catalogue exports, and API-based source management.

| Integration | Purpose | Official distribution |
| --- | --- | --- |
| **PlinGO for WordPress** | Embed product comparisons, observed price history and product collections in WordPress content. | [English](https://wordpress.org/plugins/plingo/) · [Română](https://ro.wordpress.org/plugins/plingo/) |
| **PlinGO Merchant Connect** | Generate a private Google Merchant XML feed locally from a WooCommerce catalogue; the merchant connects its feed URL to PlinGO. | [English](https://wordpress.org/plugins/plingo-merchant-connect/) · [Română](https://ro.wordpress.org/plugins/plingo-merchant-connect/) |
| **PlinGO for OpenCart** | Export product catalogue data for feed-based integration. | [OpenCart Marketplace](https://www.opencart.com/index.php?route=marketplace%2Fextension%2Finfo&extension_id=52032) |

Check each official listing for current compatibility, installation instructions and translation availability. Installing an export plugin does not automatically publish a catalogue.

## Developer API and Sandbox

- [English API documentation](https://plingo.ro/en/developers/)
- [English Sandbox documentation](https://plingo.ro/en/developers/sandbox/)
- [Production OpenAPI 3.1 specification](https://plingo.ro/api/v1/openapi/?lang=en)
- [Sandbox OpenAPI 3.1 specification](https://plingo.ro/api/sandbox/v1/openapi/?lang=en)
- [Request API access](https://plingo.ro/en/developers/sandbox/#api-request)

The integration API supports Google Merchant XML sources and is not tied to one ecommerce platform. A Sandbox access request does not require a merchant account and is subject to approval. Use the approved test key, synthetic catalogue and the demo domain returned by the API to test registration, feed listing, validation and synchronization scheduling. The Sandbox does not publish real products. Production access requires authorization for a verified merchant and separate production credentials.

For a reproducible XML validation example, use the commands in the Romanian section; set the language parameter to `en` if preferred. Preserve real product identifiers, including GTIN and MPN when applicable, plus titles, descriptions, URLs, images, prices, currencies and availability. Never fabricate missing identifiers.

Sandbox structural validation is not full product validation. HTTP 202 means a request was accepted rather than completed; retrieve feed status and handle API errors and limits. Consult the current public documentation for the supported contract.

Official website: [PlinGO](https://plingo.ro/).
