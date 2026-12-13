# Ecommerce Multi-Agent Workflow using ADK

A multi-agent e-commerce shopping assistant built with **Google's Agent Development Kit (ADK)** and **Gemini 3.5 Flash** (`gemini-3,5-flash`). Instead of relying on a single monolithic agent, the shopping workflow is split across specialized LLM sub-agents that hand off control sequentially and share data through ADK's session state.

For a beginner-friendly walkthrough and visual guide, see [`DOCUMENTATION.pdf`](./DOCUMENTATION.pdf).

---

## Architecture & Agent Hierarchy

The agents are organized in a sequential parent–child delegation chain:

```text
ecommerce_agent (Root Agent)
└── catalog_agent
    └── checkout_agent
        └── order_summary_agent
```

### Workflow Overview

1. **Greeting & User Intake (`ecommerce_agent`)** — Collects the user's `name`, `email`, and `mobile` one at a time, stores them in session state, determines intent, and delegates to `catalog_agent`.
2. **Product Browsing & Cart (`catalog_agent`)** — Presents the demo catalog by category, answers product/pricing questions, saves the selected item to session state, and transfers to `checkout_agent` when ready.
3. **Shipping Details (`checkout_agent`)** — Collects and saves the user's `shipping_address` to session state, then hands off to `order_summary_agent`.
4. **Order Receipt (`order_summary_agent`)** — Reads all accumulated fields from session state (read-only) and generates a structured, Amazon/Flipkart-style order summary.

---

## Agent Breakdown

| Agent | File | Role | Tools | Sub-Agents |
| :--- | :--- | :--- | :--- | :--- |
| `ecommerce_agent` | [`ecommerce_agent/agent.py`](./ecommerce_agent/agent.py) | Root orchestrator; collects user contact details and routes intent | `save_user_info(name, email, mobile)` | `catalog_agent` |
| `catalog_agent` | [`catalog_agent/agent.py`](./catalog_agent/agent.py) | Product catalog expert; browses categories, compares items, and updates cart (`output_key="catalog_output"`) | `save_cart(category, item, quantity, price)` | `checkout_agent` |
| `checkout_agent` | [`checkout_agent/agent.py`](./checkout_agent/agent.py) | Checkout specialist; captures delivery address | `save_shipping_address(address)` | `order_summary_agent` |
| `order_summary_agent` | [`order_summary_agent/agent.py`](./order_summary_agent/agent.py) | Final receipt generator; formats session state into an order summary | None (read-only) | None |

> **Note:** The root agent's prompt also references `tracking_agent` (and direct `checkout_agent` routing) as part of the broader e-commerce concept, though `catalog_agent` is currently the wired sub-agent on `ecommerce_agent`.

---

## Demo Product Catalog

Defined in `catalog_agent`:

| Category | Product | Price (₹) |
| :--- | :--- | ---: |
| Smartphones | Pixel 9 | 70,000 |
| Smartphones | iPhone 16 | 90,000 |
| Smartphones | Galaxy S25 | 75,000 |
| Laptops | MacBook Air M3 | 1,10,000 |
| Laptops | Dell Inspiron | 65,000 |
| Headphones | Sony WH-1000XM6 | 30,000 |
| Headphones | Boat Rockerz | 2,000 |

---

## Shared Session State

Each tool writes to `tool_context.state`, allowing downstream agents to read earlier inputs without redundant prompts:

```python
{
    # Written by ecommerce_agent -> save_user_info()
    "name": "John Doe",
    "email": "john@example.com",
    "mobile": "+91 9876543210",

    # Written by catalog_agent -> save_cart()
    "category": "Smartphones",
    "item": "iPhone 16",
    "quantity": "1",
    "price": 90000,

    # Written by checkout_agent -> save_shipping_address()
    "shipping_address": "123 Main St, Mumbai, 400001",
}
```

`order_summary_agent` interpolates `{name}`, `{email}`, `{mobile}`, `{item}`, `{quantity}`, `{price}`, and `{shipping_address}` directly from session state.

---

## Project Structure

```text
ADK_Shopping/
├── ecommerce_agent/
│   ├── __init__.py
│   └── agent.py
├── catalog_agent/
│   ├── __init__.py
│   └── agent.py
├── checkout_agent/
│   ├── __init__.py
│   └── agent.py
├── order_summary_agent/
│   ├── __init__.py
│   └── agent.py
├── requirements.txt
├── DOCUMENTATION.pdf
└── README.md
```

---

## Getting Started

### 1. Prerequisites

- Python 3.10+
- A Google Gemini API key

### 2. Install Dependencies

```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```

Dependencies in [`requirements.txt`](./requirements.txt):
- `google-adk`
- `python-dotenv`

### 3. Configure Environment Variables

Create a `.env` file in the project root with your Gemini API key:

```env
GOOGLE_API_KEY=your_gemini_api_key_here
```

### 4. Run the Application

Run via the ADK CLI (interactive terminal):

```bash
adk run ecommerce_agent
```

Or launch the ADK Web UI:

```bash
adk web
```

Then select `ecommerce_agent` from the UI dropdown.

You can also import `root_agent` directly in Python:

```python
from ecommerce_agent.agent import root_agent
```
