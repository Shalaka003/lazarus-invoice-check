# Invoice review · Lazarus

**Show the reviewer exactly why an invoice stopped.** A reviewer gets the source field next to the extracted amount and can isolate a missing reference even when every cent reconciles.

[Open the interactive concept](https://shalaka003.github.io/lazarus-invoice-check/) · [One-page proposal](brief.pdf) · [Product reference](https://docs.lazarusai.com/prompting-guide/model-specific/extract/)

![Interactive preview of Invoice review](preview.png)

## Try both paths

Start in **Document 8802 · Staging**. These examples use simulated records.

| Choose | Expected behavior |
| --- | --- |
| Flag calculation | The extracted line items differ from the total by 180 cents. Keep the document in review. |
| Request missing ID | The arithmetic passes. The required purchase order is still empty, so export remains paused. |

Open **Explore the model** to inspect the underlying scenarios. You can change inputs and replay the decision without affecting a real account.

## Design rationale

For this narrow invoice format only, the total must equal subtotal plus tax. Keep the source page and version beside the extraction. Missing values, discounts or unsupported formats need review. A valid arithmetic check alone cannot authorize payment.

## Pilot and rollback

**Primary measure** · Incorrect exports per reviewed batch

Replay 100 redacted documents across vendors in a sandbox over one week. Track verified field accuracy and exceptions per document. Include duplicated IDs and a one-cent mismatch. Quarantine any bad pass and roll back the parser version.

## Run locally

Download the repository and open `index.html` in a browser. The preview and `sandbox.html` work without dependencies, accounts, API keys or a build step. Open the proposal from the preview to inspect the experiment design. Reload to reset local state.

## Scope

Independent product exploration by [Shalaka Deshpande](https://github.com/Shalaka003). The examples illustrate a hypothesis. They do not report company performance or imply an affiliation with Lazarus. No production connections, transactions or live writes.
