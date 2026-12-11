# Awesome Stripe EU E-Invoicing 2026 (Factur-X PDF/A-3, Peppol BIS 3.0 & XRechnung 3.0)

Curated developer engineering blueprints, standards references, and zero-dependency webhook templates to make **Stripe Billing** (`invoice.finalized`, `credit_note.created`) compliant with **2026–2027 mandatory European B2B e-invoicing** — without hosting Java (`verapdf`/`mustangproject`) or headless Chrome.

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

## 10-Line Zero-Dependency Stripe Webhook -> Hybrid Factur-X PDF/A-3B (Node.js / Cloudflare Workers / Next.js)

Test live in your browser with zero signup at **[compliance.bltech.tech/guides/stripe-to-facturx](https://compliance.bltech.tech/guides/stripe-to-facturx)** (FR: **[/fr/stripe-vers-factur-x](https://compliance.bltech.tech/fr/stripe-vers-factur-x)**).

```javascript
// Handles Stripe webhook: invoice.finalized or credit_note.created
export async function upgradeStripeInvoiceToFacturX(stripeEvent, seller, apiKey) {
  const stripeInvoice = stripeEvent.data?.object ?? stripeEvent;
  const pdfBase64 = stripeInvoice.invoice_pdf
    ? Buffer.from(await (await fetch(stripeInvoice.invoice_pdf)).arrayBuffer()).toString("base64")
    : undefined;

  const resp = await fetch("https://compliance.bltech.tech/v1/convert/stripe-to-facturx", {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      "Accept": "application/pdf", // or "application/xml" for target_format: "ubl" | "xrechnung" | "cii"
      ...(apiKey ? { Authorization: `Bearer ${apiKey}` } : {}),
    },
    body: JSON.stringify({
      stripe_invoice: stripeEvent, // auto-unwraps Event, maps cents, multi-VAT, reverse charge & Credit Notes (381)
      pdf_base64: pdfBase64,       // optional: preserves 100% of Stripe's branded PDF layout (PDF 1.5+ XRef supported)
      target_format: "pdf_a3",     // "pdf_a3" | "cii" | "ubl" | "xrechnung"
      seller,                      // { name, siren, country, iban }
    }),
  });
  return new Uint8Array(await resp.arrayBuffer());
}
```

## Python (`urllib` Zero Dependencies — Django / FastAPI / Flask)

```python
import json, urllib.request

def stripe_event_to_peppol_ubl(stripe_event: dict, seller: dict, api_key: str = "") -> str:
    headers = {"Content-Type": "application/json", "Accept": "application/xml"}
    if api_key:
        headers["Authorization"] = f"Bearer {api_key}"
    req = urllib.request.Request(
        "https://compliance.bltech.tech/v1/convert/stripe-to-facturx",
        data=json.dumps({"stripe_invoice": stripe_event, "target_format": "ubl", "seller": seller}).encode(),
        headers=headers,
        method="POST",
    )
    with urllib.request.urlopen(req, timeout=15) as r:
        return r.read().decode("utf-8")
```

## Essential Companion Compliance Tools (Free Tier-0 Sandbox · Instant Polar Keys from 9 €/mo)

- **[Live Stripe -> Factur-X / Peppol / XRechnung Converter](https://compliance.bltech.tech/guides/stripe-to-facturx)** (`POST /v1/convert/stripe-to-facturx`)
- **[Bulk Live EU VIES Art. 138 Proof Pack (EC Sales List / DES / ZM CSV)](https://compliance.bltech.tech/tools/bulk-vies-art138)** — verify Stripe customer VAT IDs in parallel with official EU Commission `consultation_number` proofs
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
