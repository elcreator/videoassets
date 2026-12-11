# aFina architecture

The aFina architecture diagram and animated walkthroughs of the main flows. These are drawn from the diagram, not recorded on a site. An arrow from A to B means A sends B requests or data at runtime; a two-way arrow means both do.

![aFina architecture](architecture.svg)

[SVG](architecture.svg)

## 01 Tour
![Tour](01-overview.webp)

Each area in turn: payment providers, intake, the finance layer, the durable core, state, governance, the site and its surfaces, and the packages that receive events. [MP4](01-overview.mp4)

## 02 Card or PayPal payment to accounting
![Card or PayPal payment to accounting](02-card-payment-to-accounting.webp)

Checkout in sCommerce, an idempotent payment request to Stripe or PayPal, the signed webhook kept as a verified receipt, the PaymentCaptured event, delivery to the invoicing and ERP packages, and the issued document in the legal document register. [MP4](02-card-payment-to-accounting.mp4)

## 03 Ko-fi and Buy Me a Coffee webhooks
![Ko-fi and Buy Me a Coffee webhooks](03-support-webhooks.webp)

Connector, verified receipt, one deduplicated fact, references, the event in the durable core, and the packages subscribed to it. [MP4](03-support-webhooks.mp4)

## 04 Reliable delivery
![Reliable delivery](04-reliable-delivery.webp)

Outbox, per-consumer delivery, idempotent operations, a failing service retried with backoff or parked, recovery of an unknown outcome, then success; checkpoints in state and the optional hosted transport. [MP4](04-reliable-delivery.mp4)

## 05 Operators and AI agents
![Operators and AI agents](05-operators-and-agents.webp)

The manager module, eMCP agents and the scheduler act through the same operations; governance checks permissions, masks secrets, asks for confirmation on destructive actions and minimises personal data; connections and mappings live in state. [MP4](05-operators-and-agents.mp4)
