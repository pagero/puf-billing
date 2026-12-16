# India E-Invoicing Examples

This directory contains example PUF files for invoicing in India, where invoices are cleared through the government Invoice Registration Portal (IRP). All values in the files are example values only.

The country specific rules are described in the [India section](https://pagero.github.io/puf-billing/#_india) of the PUF specification.

## Overview

| File | Document | Supply type | Tax | Shows |
|------|----------|-------------|-----|-------|
| `PUF_India_Invoice.xml` | Invoice (`380`) | `B2B` | CGST and SGST | Standard domestic invoice |
| `PUF_India_Debit note.xml` | Debit note (`383`) | `B2B` | CGST and SGST | Debit note with a reference to the preceding invoice |
| `PUF_India_Export.xml` | Debit note (`383`) | `EXPWP` | IGST | Export with payment of tax, buyer outside India |
| `PUF_India_Invoice_SEZWP.xml` | Invoice (`380`) | `SEZWP` | IGST | Supply to an SEZ with payment of tax |
| `PUF_India_Invoice_SEZWPA.xml` | Invoice (`380`) | `SEZWPA` | IGST | SEZ with payment, authorised operations |
| `PUF_India_Invoice_SEZWPNA.xml` | Invoice (`380`) | `SEZWPNA` | IGST | SEZ with payment, non-authorised operations |
| `PUF_India_Invoice_RCMDOM.xml` | Invoice (`380`) | `RCMDOM` | CGST and SGST, category `AE` | Domestic reverse charge, unregistered supplier |
| `PUF_India_Invoice_RCMIMP.xml` | Invoice (`380`) | `RCMIMP` | IGST, category `AE` | Import of services, self-billed |

## Common elements

- **Supply type** is mandatory and is set with the `SupplyType` extension (`puf:SupplyType/puf:Code`).
- **Place of supply** is sent as a `RestrictedInformation` extension with key `POS`.
- **Parties** are identified with `IN:GSTIN` in `cac:PartyIdentification` and `IN:PAN` in `cac:PartyLegalEntity/cbc:CompanyID`. Each Indian party has a two digit state code in `cbc:CountrySubentityCode` and a PIN code in `cbc:PostalZone`. Seller and buyer also have a trading name in `cac:PartyName/cbc:Name`, and the buyer has a contact email in `cac:Contact/cbc:ElectronicMail`, which is used to distribute the document.
- **Items** carry an HSN code (goods) or a service accounting code (services) in `cbc:ItemClassificationCode` with `listID="HS"`.
- **Currency** is INR.

## Example files

### PUF_India_Invoice.xml

Standard domestic invoice (`B2B`) between two parties in the same state. Tax is split into CGST and SGST, and the place of supply is the state of the buyer. Two goods lines with different HSN codes.

### PUF_India_Debit note.xml

Debit note sent as an `Invoice` with type code `383`. It refers to the preceding invoice in `cac:BillingReference`. Same tax and supply type as the standard invoice.

### PUF_India_Export.xml

Export with payment of tax (`EXPWP`). The buyer is outside India, so the buyer GSTIN is `URP` and the place of supply is `96`. The tax is IGST.

### PUF_India_Invoice_SEZWP.xml, PUF_India_Invoice_SEZWPA.xml and PUF_India_Invoice_SEZWPNA.xml

Supply to a unit or developer in a Special Economic Zone (SEZ) with payment of tax. The buyer is registered in another state (state code `29`), the tax is IGST and the place of supply is the state of the buyer. One goods line and one service line.

The three files have the same structure and differ only in the supply type code:

- `SEZWP` is the supply type without the split into authorised and non-authorised operations.
- `SEZWPA` is used for authorised operations.
- `SEZWPNA` is used for non-authorised operations.

### PUF_India_Invoice_RCMDOM.xml

Domestic supply where the buyer pays the tax under reverse charge, and the supplier is unregistered.

- Supply type `RCMDOM`.
- The supplier has no GSTIN. The buyer is identified with its GSTIN.
- Tax category `AE` on the tax lines marks the invoice as reverse charge.
- One goods line and one service line.

### PUF_India_Invoice_RCMIMP.xml

Import of services where the buyer pays the tax under reverse charge, and the supplier is outside India.

- Supply type `RCMIMP`.
- The document is self-billed, flagged with the `SelfBilled` extension set to `true`.
- The supplier is in the United States, so no Indian state code or PIN code is given.
- Services only. The line has item type `SERVICE`, a service accounting code as HSN code and a country of origin outside India in `cac:Item/cac:OriginCountry`.
- Tax is IGST with category `AE`.
