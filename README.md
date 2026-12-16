# Pocket Network's Agentic Marketplace

AI agents are becoming capable of planning and acting, but their usefulness still depends on reliable access to external data. Search, web extraction, document tools, inference, and blockchain RPC are all services an agent may need during a single task.

The hard part is not only finding an endpoint. Developers also need a clear service contract, a payment boundary, and controls that prevent an autonomous tool call from becoming an uncontrolled spend.

## Why pay-per-call services matter

Traditional APIs often require a separate account, API key, billing relationship, and secret-management process. Pay-per-call services offer a different model: discover a capability, inspect its price and request schema, and authorize a specific call when it is needed.

Pocket Network presents its Agentic Marketplace as a catalogue for data APIs, LLM inference, MCP servers, document tools, and blockchain RPC. Its documentation describes a model where payment acts as the request credential rather than a long-lived provider API key.

## How the marketplace works

The practical lifecycle is:

**Discover → quote → authorize → retry → validate**

A developer or agent first finds a service card in the Agentic Portal. The card can describe the service ID, protocol, endpoint, supported inputs, pricing, payment networks, and status.

The first paid request may return `402 Payment Required` with payment terms. That response is a decision point: the caller reviews the terms, signs through a payment-aware client, and retries with the payment attached. The service provider then returns the requested result.

A `402` response should not be treated as a generic error. It is an authorization boundary that should be visible to the operator and bounded by a spending policy.

## Safe MCP and HTTP integration

An MCP wrapper should expose a narrow tool contract, such as `search_web(query, max_results)`, and enforce limits before a payment is attempted. An HTTP integration should keep the endpoint, service ID, price, request ID, status, source URL, and response metadata together.

A safe implementation should:

- set per-run and per-day spending limits;
- allow only approved service IDs and payment networks;
- keep signing keys outside prompts, workflow exports, and logs;
- validate response schema, provenance, status, content type, and truncation;
- stop on payment or validation errors rather than guessing.

The full guide includes service-discovery diagrams, the `402`/x402/MPP payment boundary, MCP and HTTP request examples, and an operator checklist.

## Read the full guide

[Open the Pocket Agentic Marketplace Guide](https://github.com/frenzoblings57-dot/pocket-agentic-marketplace-guide)

## Sources

- [Pocket Network documentation](https://docs.pocket.network/)
- [Pocket Agentic Portal services](https://agent.pocket.network/services)
- [AgentSearch service card](https://agent.pocket.network/services/agentsearch-web-search-v1)
- [Web Extract service card](https://agent.pocket.network/services/agentsearch-web-extract-v1)

Prices, payment networks, service status, schemas, and endpoints can change. Verify the live service card before running a paid request. The examples explain request shapes and safety controls; they do not claim that a paid call succeeded.
