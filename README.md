# 🍛 Zamzama Hotel — Zero-Hallucination AI Customer Support & Order Agent (n8n + Gemini)

An end-to-end, production-ready **AI Customer Support & Automated Order-Taking Agent** built using **n8n**, **Google Gemini**, and **Google Sheets** for **Zamzama Hotel (Gulshan-e-Hadeed, Karachi)**.

Designed to handle real customer queries in **Roman Urdu & English**, prevent LLM hallucinations, calculate exact bills with zone-based delivery fees, and log confirmed orders in real time with accurate Pakistan Standard Time (`Asia/Karachi`).

---

## 🏗️ Workflow Architecture

![n8n Workflow Architecture](assets/workflow-architecture.png)

### Core Components
1. **Chat Trigger & Time Context Injector (`Edit Fields` / Luxon):**
   - Injects live `Asia/Karachi` date and time (`dd-LLL-yy h:mm a`) into every incoming message so the agent never hallucinates dates or restaurant timings.
2. **AI Agent (Google Gemini + Window Buffer Memory):**
   - Configured with strict **Source-of-Truth guardrails**, bilingual **Roman Urdu / English** mirroring, and a 10-message conversation window to retain multi-turn order details.
3. **Knowledge Base & Action Tools:**
   - `Zamzama_Menu` *(Google Sheets — Read)*: Live menu items, half/full portions, pricing, and availability.
   - `Zamzama_FAQs` *(Google Sheets — Read)*: Delivery zones, fees, payment methods (COD, JazzCash, EasyPaisa, Raast), and restaurant policies.
   - `Calculator` *(n8n Tool)*: Computes itemized subtotals and zone-based delivery fees (Rs. 100–150, FREE on orders ≥ Rs. 2,000) with zero arithmetic errors.
   - `Orders_Log` *(Google Sheets — Append Row)*: Automatically logs confirmed orders with a generated Order ID (`ZMZ-XXXX`), PKT timestamp, customer details, and order status.

---

## 🛡️ Key Engineering Highlights
- **Zero-Hallucination Guardrails:** Strictly restricted from inventing dishes, prices, or policies outside the connected Google Sheets.
- **Deterministic Math:** Offloads bill calculation from the LLM to a dedicated Calculator tool.
- **Confirmation Gate:** Enforces mandatory validation of all 5 order fields (Items, Name, 11-digit PK Phone, Complete Address, Payment Method) and explicit customer confirmation before database logging.
- **Timezone Precision:** Solves LLM date/time drift by injecting formatted Luxon timestamps (`Asia/Karachi`) prior to agent execution.

---

## 📊 Sample Order Logged in Google Sheets

![Orders Log Output](assets/orders-log-demo.png)

---

## 🚀 How to Import & Run
1. Download `workflow.json` from this repository.
2. Open your **n8n** instance, create a new workflow, click **`...` → Import from File**, and select `workflow.json`.
3. Connect your **Google Gemini API** and **Google Sheets OAuth2** credentials.
4. Create a Google Sheet with three tabs (`Menu`, `FAQs`, `Orders_Log`) and link them in the respective tool nodes.
5. Open the chat widget and test placing an order!
