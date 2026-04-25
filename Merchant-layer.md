To finalize the architecture, you should merge the two versions. The first version provides the technical implementation details (Go/Next.js/Postgres), while the second provides the business logic and functional modules that judges love to see.

Here is the "Master Design Document" for your Merchant Layer. This is the blueprint you can hand to your coding partners or use to structure your separate coding chat.

Final Architecture: Merchant Layer (The Business Intelligence Hub)
1. High-Level Architecture Pattern: The "Hybrid Control"
This architecture follows a Hybrid Cloud/Local model to maximize both merchant control and user privacy.

Cloud (Merchant Layer): Owns the business logic, margins, and real-time inventory/demand signals.

Local (Client Side): Owns the sensitive user data (GPS, mood, history) and the AI creative execution.

The Connection: A thin REST API bridge where "Merchant Intent" meets "User Context."

2. Component Breakdown
A. The Go Backend (The "Engine")
The Go server is responsible for processing heavy signals and maintaining the state of the merchant's business.

pkg/payone_sim (The Signal Provider): A background worker simulating transaction density. It generates a "Demand Score" (0-100) based on time-of-day curves.

pkg/rules (The Campaign Engine): Evaluates active campaigns against the Demand Score. It converts "Business Goals" (e.g., "Liquidate Inventory") into "AI Constraints."

pkg/api (The REST Layer):

GET /api/v1/intent: The most critical endpoint. Returns the "Guardrails" for the AI.

POST /api/v1/validate: Validates the QR code/Token upon physical checkout.

B. The PostgreSQL Database (The "Memory")
A relational structure that ensures the project is production-ready and scalable.

Merchants: Basic shop profile.

Offer_Rules: Stores the merchant’s boundaries (Max discount, focus items, tone).

Transaction_Logs: Stores the fake Payone signals to show historical "Quiet Periods" in the dashboard.

Redemptions: Tracks which AI-generated offers were actually converted into sales.

C. The Next.js Frontend (The "Control Plane")
A modern interface for the merchant to manage their "AI Employee."

Goal-Based Setup: Instead of complex math, the merchant selects "Fill the Cafe" or "Clear the Bakery Case."

Live Traffic Monitor: A real-time visualization of the Payone simulation.

Effectiveness Metrics: Shows a "Conversion Heatmap"—which AI-generated offers are bringing people in.

3. The "Handshake" (Data Contract)
This is the single JSON object that allows your layer to talk to your teammate's layer without sharing private data.

GET /intent?merchant_id=cafe_01

JSON
{
  "offer_metadata": {
    "intent_id": "gen_778899",
    "trigger_type": "LOW_TRAFFIC_PAYONE"
  },
  "business_guardrails": {
    "max_discount": 0.20,
    "target_items": ["Flat White", "Cinnamon Bun"],
    "expiry_window_minutes": 15
  },
  "brand_voice": {
    "tone": "Warm & Welcoming",
    "custom_message_nudge": "The oven just finished a batch of buns!"
  }
}
4. The Functional Journey (Sequence)
Sensing: The Payone Simulator (Go) detects that transaction volume has dropped below 40% of the Tuesday average.

Activation: The Rule Engine (Go) sees an active "Fill Quiet Hours" campaign in Postgres.

Discovery: Mia walks within 100m of the cafe. Her app (Client Side) hits your GET /intent endpoint.

Generation: Your backend sends the Offer Intent Object. Her phone’s SLM combines your "20% off buns" rule with her "Cold & Hungry" status to write the notification.

Redemption: Mia accepts. The app calls your POST /validate to "burn" the token and record a successful sale.