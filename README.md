# Awesome Stripe EU E-Invoicing 2026 (Factur-X PDF/A-3, Peppol BIS 3.0 & XRechnung 3.0)

Convert Stripe Billing invoices and credit notes into structured files. This guide covers document generation and verification. Delivery to recipients, network submission and legal compliance depend on your workflow.

## Why Standard Stripe PDFs Fail 2026 EU B2B E-Invoicing Mandates

| Country | Mandatory B2B Timeline | Required Structured Format | Why Default Stripe PDF Fails |
| --- | --- | --- | --- |
| **France** | Sept 1, 2026 (Receive all / Emit GE+ETI) · Sept 1, 2027 (Emit PME/TPE) | **Factur-X PDF/A-3 (CII)** or **Peppol UBL 2.1** via Plateforme Agréée (PA) | Missing embedded `factur-x.xml` (`/EmbeddedFile` + `/AFRelationship /Alternative`) & ISO 19005-3 XMP `pdfaid:part=3` |
| **Germany** | Jan 1, 2025 (Receive all) · Jan 1, 2027 (Emit >800k€) | **XRechnung 3.0 (UBL/CII)** or **ZUGFeRD 2.3 PDF/A-3** | Plain PDF is no longer a valid B2B E-Rechnung; missing `BR-DE` fields & Leitweg-ID (`BT-10`) |
| **Belgium** | **Jan 1, 2026 (LIVE mandatory B2B)** | **Peppol BIS 3.0 UBL 2.1** (`0208` KBO/BCE) | Stripe does not emit Peppol BIS 3.0 UBL XML or check `0208` OpenPeppol reachability |
| **Italy** | Live (`SdI`) | **FatturaPA v1.2** (`FPR12` / `FPA12`) | Requires structured XML + Codice Destinatario / PEC |
| **Poland** | Feb / Apr 2026 (`KSeF`) | **KSeF FA(2) / FA(3)** | Requires structured `<Faktura>` XML & NIP validation |
| **Spain** | `Veri*Factu` / `Crea y Crece` (2026–2027) | **Facturae 3.2.2** / EN 16931 | Requires structured `<fe:Facturae>` or EN 16931 XML |

---

## Generate a Factur-X PDF from Stripe data in JavaScript

Use a synthetic invoice first. In a webhook integration, [verify Stripe’s signature on the original request body](https://docs.stripe.com/webhooks/signature) and [handle duplicate deliveries](https://docs.stripe.com/webhooks#handle-duplicate-events) before you queue a conversion. These functions take an already verified event or a reviewed invoice or credit note. They send the document and seller details to BLTECH. Remove unrelated metadata and private links first.

The service generates new pages from the invoice. An invoice that totals €120 with €40 already paid should show €80 due. Check that balance, the invoice reference and the recipient before filing or sharing a result.

```javascript
// Server-side JavaScript with fetch. Run once per approved conversion.
export async function upgradeStripeInvoiceToFacturX(stripeEvent, seller, apiKey = "") {
  const { invoice_pdf, hosted_invoice_url, receipt_url, pdf, ...document } =
    stripeEvent.data?.object ?? stripeEvent;
  const response = await fetch("https://compliance.bltech.tech/v1/convert/stripe-to-facturx", {
    method: "POST",
    redirect: "manual",
    signal: AbortSignal.timeout(20000),
    headers: {
      "Content-Type": "application/json",
      Accept: "application/pdf",
      ...(apiKey ? { Authorization: "Bearer " + apiKey } : {}),
    },
    body: JSON.stringify({ stripe_invoice: document, target_format: "pdf_a3", seller }),
  });
  const type = response.headers.get("content-type")?.split(";")[0].trim().toLowerCase();
  if (response.status !== 200 || type !== "application/pdf") {
    throw new Error("Conversion refused (HTTP " + response.status + ")");
  }
  const bytes = new Uint8Array(await response.arrayBuffer());
  const ascii = new TextDecoder("ascii");
  if (ascii.decode(bytes.slice(0, 5)) !== "%PDF-" ||
      !ascii.decode(bytes.slice(-1024)).trimEnd().endsWith("%%EOF")) {
    throw new Error("Invalid or incomplete PDF response");
  }
  return bytes;
}
```

## Generate Peppol UBL in Python

This variant returns the XML string. It checks the response type and the UBL invoice or credit note element. Validate the business rules and recipient requirements separately.

```python
import http.client
import json
from xml.etree import ElementTree

def stripe_event_to_peppol_ubl(stripe_event: dict, seller: dict, api_key: str = "") -> str:
    doc = dict((stripe_event.get("data") or {}).get("object") or stripe_event)
    for field in ("invoice_pdf", "hosted_invoice_url", "receipt_url", "pdf"):
        doc.pop(field, None)
    headers = {"Content-Type": "application/json", "Accept": "application/xml"}
    if api_key:
        headers["Authorization"] = "Bearer " + api_key
    payload = {"stripe_invoice": doc, "target_format": "ubl", "seller": seller}
    conn = http.client.HTTPSConnection("compliance.bltech.tech", timeout=20)
    try:
        conn.request("POST", "/v1/convert/stripe-to-facturx", json.dumps(payload), headers)
        res = conn.getresponse()
        if res.status != 200 or res.headers.get_content_type() != "application/xml":
            raise ValueError(f"Conversion refused (HTTP {res.status})")
        xml = res.read().decode("utf-8")
    finally:
        conn.close()
    namespace = "urn:oasis:names:specification:ubl:schema:xsd:"
    allowed = {"{" + namespace + kind + "-2}" + kind for kind in ("Invoice", "CreditNote")}
    if ElementTree.fromstring(xml).tag not in allowed:
        raise ValueError("Unexpected XML document")
    return xml
```

## Try a sample and check usage

BLTECH operates the API linked in this guide. [Try the Stripe example](https://compliance.bltech.tech/guides/stripe-to-facturx) or [open the French guide](https://compliance.bltech.tech/fr/stripe-vers-factur-x). The [two-invoice example](https://compliance.bltech.tech/tools/csv-to-facturx#two-invoices) lets you compare the generated PDFs with their source rows.

Start without a key. [Compare the free limits, one-time pack and subscriptions](https://compliance.bltech.tech/pricing). A paid key belongs on your server. After a timeout or HTTP 503, [check your balance](https://compliance.bltech.tech/docs/api) with `GET /v1/auth/whoami` before deciding whether to submit again. A balance check costs zero credits. For HTTP 422, inspect the input before retrying.

- **[Live Stripe -> Factur-X / Peppol / XRechnung Converter](https://compliance.bltech.tech/guides/stripe-to-facturx)** (`POST /v1/convert/stripe-to-facturx`)
- **[Bulk Live EU VIES Art. 138 Proof Pack (EC Sales List / DES / ZM CSV)](https://compliance.bltech.tech/tools/bulk-vies-art138)** — check VAT IDs. Provide a requester VAT number if you need a reference and check whether VIES actually returned one
- **[Pan-EU 2026 E-Invoicing Readiness Checker](https://compliance.bltech.tech/tools/einvoice-readiness-2026)** — 1-call live INSEE SIRENE + EU VIES + OpenPeppol (`0208`/`0225`/`9930`)
- **[ISO 20022 SEPA `camt.053` Reconciliation & `pain.001` / `pain.008` XML](https://compliance.bltech.tech/tools/camt053-viewer)**
- **[Remote MCP Server (27 Read-Only Tools for Cursor, Claude Code, VS Code, Codex & Copilot)](https://github.com/usernamap/eu-b2b-compliance-mcp)** — Official MCP Registry `tech.bltech/eu-b2b-compliance-api`

## Official European Standards & Specifications

- [CEN EN 16931-1 Electronic Invoicing Semantic Data Model](https://ec.europa.eu/digital-building-blocks/sites/display/DIGITAL/eInvoicing)
- [FNFE-MPE Factur-X 1.07 / ZUGFeRD 2.3 Specification](https://fnfe-mpe.org/factur-x/)
- [Peppol BIS Billing 3.0 Specification](https://docs.peppol.eu/poacc/billing/3.0/)
- [KoSIT XRechnung 3.0 Specification (Germany)](https://xeinkauf.de/xrechnung/)
- [EU VAT Directive 2006/112/EC Article 138 (VIES Consultation Proofs)](https://ec.europa.eu/taxation_customs/vies/)
- [Stripe Billing Webhooks (`invoice.finalized`, `credit_note.created`)](https://docs.stripe.com/billing/invoices/webhooks)

## License

CC0-1.0 / MIT — Documentation & developer integration blueprints (pure web, zero local binary).
