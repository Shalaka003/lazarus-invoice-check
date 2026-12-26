# Lazarus — Which invoice field should block export?

Work sample for **Forward Deployed Software Engineer** by [Shalaka Deshpande](https://www.linkedin.com/in/shalaka3/)

An extracted invoice can balance and still lack the purchase order needed to process it.

[Open the demo](https://shalaka003.github.io/lazarus-invoice-check/)  •  [Read the brief](brief.pdf)  •  [Try the sandbox](https://shalaka003.github.io/lazarus-invoice-check/sandbox.html)  •  [Product reference](https://docs.lazarusai.com/prompting-guide/model-specific/extract/)

## Try it

- **Flag calculation** — The extracted line items differ from the total by 180 cents. Keep the document in review.
- **Request missing ID** — The arithmetic passes. The required purchase order is still empty, so export remains paused.

## Decision rule

Replay 100 redacted documents across vendors in one week. Track field accuracy and exceptions per document. Roll back the parser if any invalid invoice passes.

---

Independent proposal with simulated examples. To run locally, open `index.html` in a browser.
