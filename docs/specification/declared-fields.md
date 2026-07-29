<!--
   Copyright 2026 UCP Authors

   Licensed under the Apache License, Version 2.0 (the "License");
   you may not use this file except in compliance with the License.
   You may obtain a copy of the License at

       http://www.apache.org/licenses/LICENSE-2.0

   Unless required by applicable law or agreed to in writing, software
   distributed under the License is distributed on an "AS IS" BASIS,
   WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
   See the License for the specific language governing permissions and
   limitations under the License.
-->

# Declared Fields Extension

> **Status: exploration.** Vendored Shopify extension (`com.shopify.declared_fields`),
> not submitted to the UCP Technical Council. Based on the `declared_fields`
> counter-proposal sketched during review of the closed `additional_fields`
> proposal (PR #481, commit `90d9198c`). Its purpose is to collect incidental
> buyer data safely and to gather the usage evidence that decides which field
> families graduate into first-class UCP capabilities.

## Overview

Businesses routinely need small amounts of buyer-provided context that no core
field carries — a gift note, a PO number, delivery guidance for a courier.
The Declared Fields extension lets a Business advertise, per checkout surface,
a set of **reverse-domain-namespaced data bags**, each described by a standard
JSON Schema, and lets a Platform submit values for them.

The extension is deliberately two-tier:

- **Well-known families** — reserved keys under `com.shopify.fields.*` whose
  semantics, schema, and rendering expectations are fixed by this
  specification. *The key is the contract.* A Platform that models a
  well-known family renders its own native, localized UI for it and ignores
  the advertised inline schema (which is carried for schema-validation
  uniformity and for consumers that do not model the family).
- **Custom families** — any other reverse-domain key, described entirely by
  its advertised schema, constrained to the [renderable
  profile](#custom-tier-renderable-profile). Custom families a Platform cannot
  or chooses not to render are handled by the [fallback
  contract](#fallback-and-escalation) — degraded but honest, never silently
  dropped.

This split is what keeps the mechanism from becoming a "junk drawer": the
common cases are semantically explicit (a Platform can render a gift-message
UI in its own words, satisfying the constraint that Platforms never render
merchant-authored copy), while the long tail remains expressible without
demanding anything of Platforms beyond the fallback.

### Boundary: incidental data only

Declared fields carry **incidental data**. They MUST NOT change available
payment handlers, totals, line items, delivery options, or fulfillment
behavior, and MUST NOT gate completion beyond a recoverable request to
provide or correct a value. Anything effectful belongs in a dedicated
capability. In particular, the following are explicitly **out of scope**:

| Use case | Where it belongs |
| --- | --- |
| Terms / policy acceptance, marketing consent | consent / policies attestation capabilities |
| Tax and government identifiers | dedicated tax identity capability |
| Delivery / ship date and timeslot selection | dedicated fulfillment scheduling |
| Age verification that gates purchase | dedicated capability |
| Address components (city, area, short address) | core address schema |
| Primary buyer email / phone | core buyer fields |
| Product options, personalization affecting the item | product / line item surfaces |

## Discovery

Businesses advertise the extension in their profile. The capability extends
cart and/or checkout; the `config` carries the complete family-schema map.

```json
{
  "ucp": {
    "capabilities": {
      "com.shopify.declared_fields": [
        {
          "version": "2026-07-29",
          "extends": ["dev.ucp.shopping.cart", "dev.ucp.shopping.checkout"],
          "spec": "https://shopify.dev/ucp/declared-fields",
          "schema": "https://ucp.dev/schemas/shopping/declared_fields.json",
          "config": {
            "com.shopify.fields.gifting": {
              "$comment": "Well-known family: advertised schema MUST equal the published family schema.",
              "type": "object",
              "properties": {
                "is_gift": { "type": "boolean" },
                "message": { "type": "string", "maxLength": 1000 },
                "recipient_name": { "type": "string", "maxLength": 128 }
              },
              "additionalProperties": false
            },
            "com.example.fields.installation": {
              "title": "Installation details",
              "type": "object",
              "properties": {
                "floor": { "type": "integer", "minimum": 0, "maximum": 200 },
                "has_elevator": { "type": "boolean", "title": "Elevator available" }
              },
              "additionalProperties": false
            }
          }
        }
      ]
    }
  }
}
```

Because the capability config lives in the Business profile, the set of
declarable families is visible to the Platform **before any checkout is
created** — the Platform can plan its collection UI ahead of
`create_checkout`. Per-cart conditionality of families is out of scope for
this version.

## Schema Composition

When active, cart and checkout carry an optional `declared_fields` object;
the order carries it read-only.

| Surface | Path | Direction |
| --- | --- | --- |
| Cart | `cart.declared_fields` | optional on `create` / `update` |
| Checkout | `checkout.declared_fields` | optional on `create` / `update`; omitted on `complete` |
| Order | `order.declared_fields` | response-only |

Submission and response use the same shape — a map of family key to object
value, each value validated by the family's schema:

```json
{
  "declared_fields": {
    "com.shopify.fields.gifting": {
      "is_gift": true,
      "message": "Happy birthday, Ada!",
      "recipient_name": "Ada"
    },
    "com.example.fields.installation": {
      "floor": 3,
      "has_elevator": false
    }
  }
}
```

Values are native JSON. Booleans are booleans, numbers are numbers — there is
no stringified-value convention and no bespoke input-type vocabulary; the type
system is JSON Schema's.

### Replace semantics

A submitted family object **replaces** the previously stored object for that
key in full. Omitting a family key leaves its stored value untouched;
submitting an empty object `{}` for a key clears it. Platforms MUST NOT rely
on property-level merging.

## Well-Known Families

Reserved namespace: `com.shopify.fields.*`. Published schemas live in the
extension schema under `#/$defs/families`. The initial vocabulary:

| Family | Carries | Notes |
| --- | --- | --- |
| `com.shopify.fields.gifting` | `is_gift`, `message`, `recipient_name`, `recipient_email`, `sender_name` | Priced gift wrap is out of scope (effectful) |
| `com.shopify.fields.order_note` | `note` | Distinct from delivery instructions |
| `com.shopify.fields.delivery_instructions` | `instructions` | Informational; never alters rates or options |
| `com.shopify.fields.procurement` | `po_number`, `account_reference` | Pass-through to the order record |
| `com.shopify.fields.company` | `name` | Distinct from B2B company objects and tax identity |
| `com.shopify.fields.date_of_birth` | `date` | Non-gating collection only |
| `com.shopify.fields.referral_source` | `source`, `detail` | Buyer-reported; technical attribution is core |
| `com.shopify.fields.additional_contact` | `name`, `role`, `email`, `phone` | Never the buyer's primary contact |
| `com.shopify.fields.membership` | `member_id`, `program`, `attendee_name` | Benefit mechanics belong to Loyalty |

Rules:

1. A Business advertising a well-known key MUST advertise a schema equal to
   the published family schema (property subsets are permitted; extensions of
   the family schema are not — extra properties belong in a custom family).
2. A Platform that models a well-known family SHOULD render its own native UI
   and copy for it, MUST treat the advertised inline schema as advisory, and
   MUST NOT render Business-authored display strings for it.
3. A Platform that does not model a well-known family treats it exactly like
   a custom family (renderable profile + fallback). Every well-known family
   schema conforms to the renderable profile, so this degradation is always
   well-defined.
4. Inclusion bar for future well-knowns: demonstrated demand (on the order of
   hundreds of shops), buyer-submitted input, incidental (no checkout side
   effects), and reliably machine-recognizable for assignment. Additions are
   backwards-compatible; removals follow the extension's versioning.

### Recommended presentation order (non-normative)

Field **ordering is intentionally unspecified** in this version;
`declared_fields` and family objects are JSON maps, and a portable ordering
mechanism is deferred to the Technical Council's ordering proposal (#525).
As a non-normative aid, well-known family specifications may state a
recommended presentation order; Platforms own final presentation. Businesses
that require strict ordering of custom fields should treat that as a signal
the data belongs in a dedicated capability.

## Custom-Tier Renderable Profile

Custom-family schemas MUST conform to the following profile. The profile is
deliberately minimal: the evidence behind this extension shows the
hard-to-render tail is also the low-volume tail, so a generous renderer buys
little and costs every implementer.

**Allowed:**

- Root: `type: "object"`, flat — property values MUST NOT be objects or
  arrays (depth 1)
- Property types: `string`, `boolean`, `number`, `integer`
- `enum` (≤ 20 entries) or `oneOf` of `const` + `title` pairs for labeled
  choices
- String `format`: `date`, `email` only
- Constraints: `minLength`, `maxLength`, `minimum`, `maximum`, `title`,
  `description`, `default`, `required`
- ≤ 8 properties per family

**Forbidden:** `$ref`, `pattern`, `patternProperties`, `additionalProperties`
other than `false`, `allOf` / `anyOf` (except the labeled-`oneOf` form),
`if`/`then`/`else`, `dependentSchemas`, nested objects and arrays.

A schema outside the profile is invalid for the custom tier: Platforms MAY
reject the capability config or treat the offending family as
non-renderable (fallback). Anything inexpressible inside the profile is, by
design, a candidate for a dedicated capability rather than a declared field.

### Safety limits

- Per-family schema: ≤ 8 KB. Whole `config`: ≤ 64 KB, ≤ 32 families.
- No external or internal `$ref` resolution — schemas are self-contained.
- No regular expressions anywhere in business-authored schemas (removes the
  ReDoS class entirely).
- Platforms MUST bound validation work and MAY treat any schema exceeding
  these limits as non-renderable.

## Display Metadata

Custom families use JSON Schema's own display vocabulary: `title` and
`description` on the family and on properties, and `const` + `title` pairs
for labeled choices. Display strings are plain text; markdown MUST NOT be
rendered. Well-known families need none of this — Platforms supply their own
localized copy — and only well-known families have a defined display story on
the order surface (e.g., rendering a captured gifting message on a receipt).
Captured-value display for custom families on orders is out of scope for this
version.

## Validation and Errors

Value validation failures surface through the standard `messages[]` channel,
targeting the offending property by JSONPath. Consistent with the incidental
constraint, validation failures are `warning`s on `create`/`update` — a
recoverable request to correct a value — and MUST NOT hard-block completion
beyond the standard recoverable flow.

```json
{
  "messages": [
    {
      "type": "warning",
      "code": "invalid_declared_field",
      "content": "Floor must be between 0 and 200.",
      "path": "$.declared_fields[\"com.example.fields.installation\"].floor"
    }
  ]
}
```

## Fallback and Escalation

Declared fields never force UI. For any family a Platform does not render —
unknown well-knowns, custom families outside its capability, profile
violations — the Platform:

1. MUST NOT invent a rendering from Business-authored strings it cannot
   attribute semantics to;
2. MAY complete checkout without the family (all declared data is optional
   by construction);
3. SHOULD offer the buyer the standard continue-URL handoff when the
   Business indicates the data meaningfully improves the order, so the
   buyer can supply it on the Business's own surface.

This is the honest version of the long tail: expressible, never silently
mis-rendered, and observable — fallback rates per family are exactly the
signal that feeds graduation decisions.

## Normative Requirements

1. Businesses MUST NOT use declared fields to affect totals, payment
   handlers, line items, delivery options, or fulfillment behavior, and MUST
   NOT gate completion on them beyond the recoverable `messages[]` flow.
2. Businesses MUST NOT collect data through custom families that has a
   well-known family, a core field, or a dedicated capability (see the
   boundary table).
3. Well-known family keys carry fixed semantics; Businesses MUST NOT
   repurpose them, and advertised schemas for them MUST match the published
   family schemas (subsets permitted).
4. Platforms MUST tolerate unknown family keys and MUST apply the fallback
   contract rather than failing the checkout.
5. Platforms MUST validate submitted values against the advertised schema
   before forwarding, and Businesses MUST validate on receipt (submission
   values carry no schema; the config is authoritative).
6. Submitted family objects use replace semantics per family key.
7. Custom-family schemas MUST conform to the renderable profile and safety
   limits; Platforms MAY treat violations as non-renderable.

## Graduation Path

This extension doubles as an instrument: per-family adoption, submission,
and fallback rates identify which families deserve promotion. A family
graduates by being proposed as a first-class UCP capability (or into a
hypothetical `dev.ucp.shopping.fields.*` well-known set); capability
negotiation makes migration per-platform with no flag day — Platforms that
adopt the graduated capability get it there, others keep the declared-field
representation until it is sunset in a later extension version.
