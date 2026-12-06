---
title: "Compare reference-image costs before quoting an ecommerce batch"
slug: quote-reference-image-batches
description: "Read a public image catalog, check the selected pricing row and estimate two product-photo variants without submitting generation requests."
category: data-ai
tags: [image-generation, ecommerce, cost-estimation, json-schema]
---

# Compare reference-image costs before quoting an ecommerce batch

## The Problem

A merchandising engineer needs to price two visual variants for each of 12 products. The team can work from one approved product photo per output or pair it with a second brand-reference photo. A unit price for generated images misses any charge for the extra input, which can change whether the batch fits its USD 0.90 draft budget.

## The Solution

Ask the agent to keep this task in planning mode. Validate the synthetic input against the current model schema and find the one price row that matches the operation, resolution, and quality. Calculate the price for both reference counts before anyone starts generation.

The example uses the public [Giky API](https://gikyapi.com/) catalog and Python with `jsonschema`. The [visual-planning collection](https://github.com/shisan12323/giky-api-visual-planner/tree/7e894edac96bd933d539e4aea6cf74e843b023b6) documents optional Gemini CLI planning workflows. Running the script below needs no assistant or service credentials.

## Step-by-Step Walkthrough

### 1. Give the agent a budget and two explicit scenarios

```text
Estimate two image variants for each of 12 ceramic mugs at 1K and low quality.
Compare one reference photo per output with two reference photos per output.
The draft budget is USD 0.90. Show the matching public rate row, the reference
allowance, both totals, and the result against the cap. Submit no jobs.
```

### 2. Read the public catalog and calculate the comparison

Save the Python example as `estimate.py`, then run it against a catalog snapshot.

```sh
curl -fsS https://gikyapi.com/api/catalog -o catalog.json
python3 estimate.py < catalog.json
```

```python
import json
import sys
from decimal import Decimal

from jsonschema import Draft202012Validator

catalog = json.load(sys.stdin)
if catalog["currency"] != "USD":
    raise ValueError("Unexpected currency")
model = next(item for item in catalog["models"] if item["slug"] == "gpt-image-2")
if not model["generationAvailable"]:
    raise ValueError("Model unavailable")

operation = "image-to-image"
schema = model["parameters"][operation]
base = {
    "prompt": "Place this ceramic mug on a pale stone counter. Preserve its glaze and logo.",
    "quality": "low",
    "resolution": "1K",
    "aspect_ratio": "1:1",
    "output_format": "png",
}

rows = [
    price for price in model["prices"]
    if price["operation"] == operation
    and price["resolution"] == base["resolution"]
    and price["unit"] == "image"
    and price["duration"] == 0
    and all(base.get(key) == value for key, value in price.get("when", {}).items())
]
if len(rows) != 1:
    raise ValueError("Expected exactly one matching rate")
rate = rows[0]
extra_image = rate["inputImageFee"]
print(f"Pricing revision {rate['revision']}, USD {rate['amount']} per output")

assets = [
    "https://example.com/ceramic-mug-packshot.png",
    "https://example.com/stone-counter-reference.png",
]
budget = Decimal("0.90")
outputs = 12 * 2
for references in (1, 2):
    payload = {**base, "image_urls": assets[:references]}
    Draft202012Validator(schema).validate(payload)
    if set(payload) - schema["properties"].keys():
        raise ValueError("Unexpected request field")
    billed_inputs = max(0, references - extra_image["free"])
    unit_cost = Decimal(rate["amount"]) + billed_inputs * Decimal(extra_image["amount"])
    total = outputs * unit_cost
    decision = "within draft budget" if total <= budget else "over draft budget"
    print(f"{references} reference(s) per output, USD {total:.6f}, {decision}")
```

### 3. Give the merchandiser the decision and its assumptions

The public rate row on December 6, 2026, listed USD 0.026600 per output and USD 0.016800 for each reference above the allowance of one. The script returned:

```text
Pricing revision 1, USD 0.026600 per output
1 reference(s) per output, USD 0.638400, within draft budget
2 reference(s) per output, USD 1.041600, over draft budget
```

Record the model, pricing revision, operation, quality, resolution and reference count with the estimate. If the brief changes, run the comparison again. Stop the plan if the schema or price selection is ambiguous.

## Real-World Example

In this synthetic scenario, the merchandiser can ask the designer whether one reference carries enough context for a review. With the observed rates, the one-reference plan leaves USD 0.261600 under the draft cap. A second reference for every output adds USD 0.403200. Those figures describe one output per request and do not measure image quality.

The script reads the catalog and validates request objects locally. It does not fetch either placeholder image, submit a generation job, or bill the account. Real generation requires approved input assets, separate authentication and prepaid credits. Recheck the rate before submission and keep any assistant host charges outside this estimate. The [setup guide](https://gikyapi.com/docs/mcp/) and [billing documentation](https://gikyapi.com/docs/billing/) explain those prerequisites.
