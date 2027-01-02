# Supplier Feeds examples

[Sameagol Studios](https://sameagolstudios.com/imports) · [Setup guide](https://sameagolstudios.com/imports/docs) · [Sample run](https://sameagolstudios.com/imports/demo) · [Synthetic sample ZIP](https://mcp.sameagolstudios.com/imports/demo/demo.zip)

The Studio sample uses synthetic data and needs no account. Studio signup is private. The hosted instructions below apply to existing organizations. Keep credentials on the service that issued them.

<!-- contentsweep-proven-capability:begin -->
> Reuse last week’s approved supplier mapping on this week’s delivery.

Accepted JSONL and job receipts for both deliveries, a review decision for the changed header, and the original job on an exact retry.

Flat CSV/JSONL, approved mappings, 10 MiB, 50,000 records, 100 fields. No automatic destination writes. Five trials per verified organization; $20/10 evaluations or $99/month/100. Completed rejections consume an evaluation; exact retries do not.

Two compatible deliveries reuse one approved profile, preserve SKU 000123 and price 19.90, verify complete output hashes, and stop changed headers. Exact retries reuse the original job.

[Setup guide](https://sameagolstudios.com/imports/docs) · [Workflow example](recurring-import-reviewed.n8n.json) · [Recorded output](demo/expected.json)
<!-- contentsweep-proven-capability:end -->


<!-- agent-current-status:start -->
## Release notes — November 8, 2026

Hosted engine feeds-1.0; MCP server reports 1.1.0 and the existing active Registry descriptor is 1.1.1. These version labels describe different artifacts. Five trials once per verified organization; $20/10 evaluations or $99/month for 100. Existing organization key required. The owner approved the corrected n8n workflow and documentation on November 8. Download [the reviewed workflow](recurring-import-reviewed.n8n.json) and follow [the setup guide](RECURRING_IMPORT_GUIDE.md). [Published n8n template #20893](https://n8n.io/workflows/20893-validate-and-normalize-product-feeds-with-contentsweep-feeds-api/) · [Submission history](N8N_SUBMISSION.md)

[Agent setup](skills/contentsweep-supplier-feeds/AGENT_SETUP.md) · [Product skill](skills/contentsweep-supplier-feeds/SKILL.md) · [Task-to-tool reference](skills/contentsweep-supplier-feeds/TOOL_REFERENCE.md). Skills support Codex and Claude Code and grant no upload, business-meaning approval, spending or destination-write permission. The historical tests used synthetic examples.
<!-- agent-current-status:end -->

Turn recurring supplier CSV/JSONL into an approved destination schema, validate the complete file, and stop for review when its source structure changes.

## Should n8n import a file after the supplier renames a column?

Pause the import even when the values look familiar. In the [supplier sample](https://sameagolstudios.com/imports/demo), the desk lamp has the same six-digit code in two files. Only one file matches the reviewed profile.

Download the sample ZIP, extract it and run this from the directory containing `fixtures`. This reads the inputs and the recorded decision offline.

```python
import csv, json
from pathlib import Path

for name in ("later", "drift"):
    with Path("fixtures", name + ".csv").open(newline="") as f:
        header, first = list(csv.reader(f))[:2]
    print(header[0], first[0], first[-1])
print(json.loads(Path("expected.json").read_text())["result"]["drift"]["status"])
```

The two lines are `product_code 000123 13` and `vendor_sku 000123 12`. The recorded decision is `review_required`. The later delivery passes with two rows. With the changed header, the old profile stops before evaluating any rows. A stock of 12 is still just an input.

In n8n, route that stop to a reviewer before the stock update. Ask whether the new field really identifies the same product. In a copy of this synthetic file, restoring the agreed header and checking again produces SKU `000123` with stock 12. For a real format change, get a corrected export or review the new mapping. Keep the original delivery intact.

## Did my import pick up last week's supplier file?

A worker can pick up a valid output and its matching receipt from the wrong week. The checksum passes, but the shop still shows 12 lamps when the supplier has 13.

Open the [Supplier Feeds sample](https://sameagolstudios.com/imports/demo) in your browser and select **Download sample files**. Save it as `demo.zip`. Use the [setup guide](https://sameagolstudios.com/imports/docs) to follow the two deliveries and the changed header.

<details>
<summary>Check the sample locally with Python 3.12</summary>

Save this as `check_delivery.py` beside the ZIP. The sample has input files and a recorded result in `expected.json`. The script verifies the input hashes, reconstructs compact JSON Lines from the recorded rows in the original field order, then compares each row with its supplier CSV. It reads only the sample and uses the Python standard library.

```python
"""Compare the two recorded supplier outputs with the CSVs in the public demo."""
import csv
import hashlib
import io
import json
import sys
from zipfile import BadZipFile, ZipFile


def require(condition, message):
    if not condition:
        raise ValueError(message)


def check(archive):
    def read(name):
        return archive.read(name)

    def source(name):
        text = read(f"fixtures/{name}.csv").decode("utf-8")
        return csv.DictReader(io.StringIO(text, newline=""))

    evidence = json.loads(read("expected.json"))
    require(evidence["product"] == "Supplier Feeds" and evidence["synthetic"] is True, "wrong demo")
    for filename in ("supplier.csv", "later.csv", "drift.csv", "profile.json"):
        actual = hashlib.sha256(read("fixtures/" + filename)).hexdigest()
        require(actual == evidence["fixtures_sha256"][filename], "fixture changed")
    result = evidence["result"]
    require(result["same_approved_profile"] is True, "profile reuse unconfirmed")
    first, later = result["deliveries"]

    def output(receipt, case):
        require(receipt["case"] == case and receipt["retry_same_job"] is True, "check retry")
        rows = receipt["rows"]
        require(receipt["report"]["verdict"] == "passed", "check report")
        keys = ("sku", "title", "price", "currency", "stock")
        # Recreate this sample's compact JSONL in the recorded output field order.
        lines = [json.dumps({k: row[k] for k in keys}, separators=(",", ":")) for row in rows]
        raw = ("\n".join(lines) + "\n").encode("utf-8")
        require(hashlib.sha256(raw).hexdigest() == receipt["output_sha256"], "output changed")
        require(len(rows) == 2 and all(type(r["stock"]) is int for r in rows), "check row types")
        return rows

    def expected(name):
        # Only the published fixture uses these headers and this decimal convention.
        records = source(name)
        fields = ["product_code", "product_name", "unit_price", "currency", "available"]
        require(records.fieldnames == fields, "unexpected input header")
        rows = list(records)
        require(all(None not in r and None not in r.values() for r in rows), "ragged CSV")
        return [dict(sku=r["product_code"], title=r["product_name"], currency=r["currency"],
                     price=r["unit_price"].replace(",", "."), stock=int(r["available"]))
                for r in rows]

    old, new = output(first, "first"), output(later, "later")
    today = expected("later")
    require(old == expected("supplier") and new == today, "delivery mismatch")
    require(old != today, "stale control did not detect a difference")
    require(old[0] == dict(new[0], stock=12) and new[0]["stock"] == 13 and old[1] == new[1],
            "unexpected change between deliveries")
    require((new[0]["sku"], new[0]["price"], new[0]["currency"]) == ("000123", "19.90", "EUR"),
            "identifier, price or currency changed")
    header = source("drift").fieldnames
    require(header == ["vendor_sku", *source("supplier").fieldnames[1:]], "unexpected header")
    require(result["drift"]["status"] == "review_required", "review stop missing")
    require(result["drift"]["source_structure"]["fields"] == sorted(header), "check drift report")
    print("Matched both outputs | SKU 000123 | EUR 19.90 | stock 12 -> 13")
    print("Stale pair rejected | first output has 12, later CSV requires 13")
    print("Recorded decisions | same job on exact retry | vendor_sku needs review")


if __name__ == "__main__":
    if len(sys.argv) != 2:
        sys.exit("Usage: python3.12 check_delivery.py demo.zip")
    try:
        with ZipFile(sys.argv[1]) as demo:
            check(demo)
    except (BadZipFile, OSError, KeyError, TypeError, ValueError, csv.Error) as error:
        sys.exit(f"Check stopped: {error}")
```

```sh
python3.12 check_delivery.py demo.zip
```

</details>

Expected output

```text
Matched both outputs | SKU 000123 | EUR 19.90 | stock 12 -> 13
Stale pair rejected | first output has 12, later CSV requires 13
Recorded decisions | same job on exact retry | vendor_sku needs review
```

The first output has a valid recorded digest, yet it fails the comparison against the later file. The stock count changed even though both prices and row counts stayed the same. If `product_code` becomes `vendor_sku`, ask the owner of the mapping to confirm its meaning before proceeding.

This exercise checks the internal consistency of two synthetic deliveries. The ZIP has no original output files. Rebuilding the example's JSON Lines cannot prove which bytes a real worker received or whether a live job ran. Identical deliveries would need independent job evidence.

[Review a sample delivery](https://sameagolstudios.com/imports/demo) and compare the [normalized row](normalized-example.jsonl) with the [source file](supplier.csv). Review the field mapping before running an evaluation.

Historical recipe evidence records n8n 2.42.5 and an HTTPS first-import proof. Current recurring-template testing and screenshots are in the [review record](N8N_REVIEW.md). Keep existing entry 20893 rather than creating another submission.

- `approved-import.n8n.json`: supplier feed → explicit mapping approval → validated JSONL.
- `drift-review.n8n.json`: saved profile → changed source → review notification.
- `correction-replay.n8n.json`: original rejection → corrected feed → re-evaluation.

Import an inactive workflow, set its Config values, and select an HTTP Header Auth credential named ContentSweep X-API-Key with header X-API-Key. Review field meanings, EUR currency, comma decimals, and contract rules before setting approvedByOperator=true. Use a fresh idempotency key per evaluation; retry the same request with its ORIGINAL quote and key. For recurring/corrected feeds, supply the saved profile ID. Correction replay also needs the original rejected job ID. Drift notification requires your SMTP credential and verified sender.

## Reference HTTP client

Set CONTENTSWEEP_API_KEY in your environment. Run:

```bash
python client.py --base-url https://mcp.contentsweep.ai
# After reviewing mapping and spending decisions:
python client.py --base-url https://mcp.contentsweep.ai --approve-mapping --approve-evaluation
```

The first command uploads the repository-owned fixture and prints the proposal. Evaluation requires an existing provisioned account and explicit flags. A completed rejection report uses one evaluation; previews and platform failures do not. Use the existing verified product account and live funding portal; purchases need separate authorization.

The approved fixture preserves SKU 000123 as a string and price 19.90 as an exact decimal string. normalized-example.jsonl is regenerated and checked before publication. These examples demonstrate supported behavior; they establish no comparative superiority or customer ROI.

Supported service bounds: flat UTF-8 CSV/JSONL, 10 MiB, 50,000 records. Raw uploads expire in 24 hours; results in seven days; job receipts in 30 days. Saved approved profiles remain until deletion. Use existing account authorization; never put real keys or customer files into examples.

MCP endpoint: https://mcp.contentsweep.ai/v1/feeds/mcp/ (Streamable HTTP). Authentication is an existing organization key via X-API-Key. OpenAPI, llms.txt, capabilities and emerging discovery metadata are available on the service domain.

The service is [published in the official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/ai.contentsweep%2Fsupplier-feeds/versions/latest). Registry inclusion makes the descriptor available to clients that use that registry; configuring a client and obtaining account access are separate steps.

## Release verification

The verification workflow checks the examples, Studio sample checksum and descriptor on manual dispatch or a matching release tag. Run `python publish-registry.py --verify-only` to check the active 1.1.1 entry. The published record retains the original repository address. The local descriptor points to the transferred repository. Both checks are read-only.

See the [submission record](N8N_SUBMISSION.md) for the published supplier workflow.

Example assets are published under Apache-2.0. The hosted service is operated separately. No customer files, contacts, keys, or private marketing records are included.

## Run the second delivery

Open [n8n template #20893](https://n8n.io/workflows/20893-validate-and-normalize-product-feeds-with-contentsweep-feeds-api/). The template is free to import. Hosted evaluation uses credits from your verified organization. Start with an approved delivery, then reuse its profile on the next compatible file. Keep the original evaluation identity for a retry and send a changed header back for operator review. [Run the two-delivery example](RECURRING_IMPORT_GUIDE.md)

## Recurring imports and recovery

Follow the [repository walkthrough](RECURRING_IMPORT_GUIDE.md) for approved-profile reuse,
structural drift, rejection, genuinely corrected replay and uncertain-request
recovery. Download [the reviewed recurring workflow](recurring-import-reviewed.n8n.json).
It checks the complete output hash and presents a local inventory preview without
a storefront write or external email. Five trials; $20/10 evaluations or optional
$99/month/100, with no automatic overages. Completed rejections use one evaluation.

These are owned synthetic examples. The current workflow replaces the October version after owner approval. Its checksum and nineteen imported n8n test results are recorded in [N8N_REVIEW.md](N8N_REVIEW.md). The provider’s current state is recorded separately in [n8n-submission-status.json](n8n-submission-status.json); no acceptance or customer adoption is implied.

<!-- contentsweep-skill-distribution:begin -->
## Install the agent skill

Install this skill in the intended project, then choose the coding agents you use:

```sh
npx skills add SameagolStudios/supplier-feed-examples --skill supplier-feed-import
```

For Claude Code, add the Sameagol Studios marketplace and install this product:

```sh
claude plugin marketplace add SameagolStudios/supplier-feed-examples
claude plugin install contentsweep-supplier-feeds@contentsweep
```

The marketplace contains Supplier Feeds, Data Quality Gate, Inspector, Schema Mapper, DAG Doctor and Deployment Fixer. Each plugin loads its existing product skill and companion references. Installation grants no upload, spending, business-rule approval or destination-write permission. MCP connections and runtime dependencies are configured separately using the bundled [agent setup](skills/contentsweep-supplier-feeds/AGENT_SETUP.md). Review the supported scope, privacy, free/local options and current hosted pricing before use.
<!-- contentsweep-skill-distribution:end -->

<!-- contentsweep-client-distribution:begin -->
## Gemini, Kilo, Cline and Cursor

Proven recurring supplier imports: approve and reuse profiles, preserve SKUs and decimals, and stop drift. Repeatable demo with verified receipts.

Follow [client installation and recovery](CLIENTS.md). Native configuration examples, required settings, the existing skill and supported scope are included. Catalog submission and acceptance are recorded separately.
<!-- contentsweep-client-distribution:end -->

<!-- contentsweep-product-demo:begin -->
## Reproduce the product demo

Reuse a supplier mapping and stop structural drift.

[Sample walkthrough](https://sameagolstudios.com/imports/demo) · [Runnable package](demo/README.md) · [Native agent evidence](demo/agent-evidence.json)

Owned synthetic input, actual recorded output, expected stop cases, checksums, installation and pricing. The page reports native agent verification separately from deterministic MCP checks. Live hosted execution uses your own private credentials and explicit evaluation allowance.
<!-- contentsweep-product-demo:end -->

## Do two supplier deliveries still refer to the same SKU?

A stock-only update should replace the count for an existing SKU. A spreadsheet that converts `000123` to `123` changes the key before that decision is made. Use the two deliveries in the [supplier demo](https://sameagolstudios.com/imports/demo) to compare them without touching a store.

Run this with Python 3 from the extracted demo directory.

```python
import csv
from decimal import Decimal
from pathlib import Path

def read_stock(name):
    with Path("fixtures", name + ".csv").open(newline="") as source:
        return {row["product_code"]: row for row in csv.DictReader(source)}

before, after = read_stock("supplier"), read_stock("later")
for sku, current in after.items():
    original = before[sku]
    price = Decimal(current["unit_price"].replace(",", "."))
    print(sku, format(price, ".2f"), original["available"], current["available"])
```

The lamp is still `000123`, at `19.90` EUR, while stock moves from 12 to 13. The reading light stays at eight. The reviewed demo profile copies the key as text, converts a comma-decimal price to a decimal string and converts the stock to an integer. Keep those types separate. Preview the later export against the reviewed profile and match on the original SKU before letting n8n update inventory. If a supplier really changes the key, get the identity mapping reviewed first.

[Download the supplier fixtures and profile](https://sameagolstudios.com/imports/demo).

## Should n8n choose one of two stock rows with the same supplier SKU?

The [supplier sample](https://sameagolstudios.com/imports/demo) uses a contract that requires unique output SKUs. If a later export contains two rows for the desk lamp, choosing the last row would hide a supplier conflict. The order of rows in a file does not establish which count is current.

From the extracted sample run this Python 3 example. It adds a conflicting row in memory and lists the input records that would need review.

```python
import csv
from collections import defaultdict
from pathlib import Path

with Path("fixtures", "later.csv").open(newline="") as source:
    rows = list(csv.DictReader(source))
rows.append(dict(rows[0], available="99"))
counts = defaultdict(list)
for number, row in enumerate(rows, start=1):
    counts[row["product_code"]].append((number, row["available"]))
for sku, values in counts.items():
    if len(values) > 1:
        print(sku, values)
```

Expect `000123 [(1, '13'), (3, '99')]`, where the numbers are data records excluding the header. Adding the conflicting row to the sample also stops normalization under `unique-sku`. Hold the delivery for a corrected file or an explicit rule approved by the source owner. Ask whether records are duplicates or distinct stock locations. If they represent separate locations, keep that field in the reviewed key or aggregation plan before enabling an inventory update.

[Download the profile and later delivery](https://sameagolstudios.com/imports/demo).

## Does a blank stock value mean the same thing as zero?

A zero count and a blank cell can lead to different inventory decisions. In the [supplier demo](https://sameagolstudios.com/imports/demo), the reviewed profile converts `available` to an integer and permits zero. A missing count still needs review.

Run this Python 3 example from the extracted sample. It compares two hypothetical values for the same stock record without changing the file.

```python
import csv
from pathlib import Path

with Path("fixtures", "later.csv").open(newline="") as source:
    lamp = next(csv.DictReader(source))
for stock in ("0", ""):
    try:
        print(lamp["product_code"], int(stock))
    except ValueError:
        print(lamp["product_code"], "missing count")
```

Expect `000123 0` and `000123 missing count`. The local import engine accepts the explicit zero with the reviewed profile and blocks the blank value. Ask the supplier what a blank means before treating it as stock. If the value can mean “count pending,” keep that case away from the inventory update until the rule is reviewed.

[Try the sample profile and delivery](https://sameagolstudios.com/imports/demo).
