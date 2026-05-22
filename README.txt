============================================================
  RetailNova — AI-Powered Size & Fit Recommendation Assistant
  Front-End Prototype (UC4)
============================================================

WHAT THIS PROTOTYPE DOES
------------------------
This is a clickable front-end prototype demonstrating how an AI-powered
Size & Fit Recommendation assistant would work on RetailNova's e-commerce
product pages. It simulates the full customer journey:

1. A customer views a fashion product (Tailored Wool-Blend Blazer).
2. They click "Find My Size" to open the Size & Fit Assistant.
3. They choose one of three input methods:
   - Past Orders: uses simulated purchase history with kept/returned status
   - Quick Fit Quiz: asks height, weight, fit preference, and usual size
   - Brand Comparison: translates sizing from Zara, H&M, Mango, etc.
4. The system returns a recommended size with:
   - A confidence score (e.g. 88%)
   - A plain-language explanation
   - Fit notes (e.g. "This blazer runs slightly small")
5. The recommended size is highlighted on the product page.

WHO USES IT
-----------
- Primary user: Online shoppers on RetailNova's e-commerce platform who
  are uncertain about which size to order.
- Secondary user: RetailNova product and UX teams evaluating the POC.
- Demo audience: Stakeholders and the Board reviewing AI investment cases.

BUSINESS CONTEXT
----------------
- RetailNova's online return rate is 34% (benchmark: 18%)
- 61% of returns are caused by size/fit mismatch
- Returns cost approximately EUR 29M per year
- This POC targets reducing the return rate to 22%, saving ~EUR 10.2M/year

LIMITATIONS
-----------
1. No real ML model — the recommendation logic is a front-end simulation
   using a simplified decision tree based on BMI, fit preference, and
   product-specific adjustments.
2. No real customer data — past orders, brand mappings, and customer
   profiles are all hardcoded sample data.
3. Single product only — the prototype demonstrates the experience for
   one blazer. A production system would need per-product fit profiles.
4. No A/B testing or analytics integration.
5. Brand size mappings are approximate and would require real cross-brand
   measurement data in production.

NEXT STEPS TOWARD PRODUCTION
-----------------------------
1. Integrate with RetailNova's order history API and loyalty programme
   data (6.2M members) to provide real past-order recommendations.
2. Train an ML model on historical purchase-and-return data to replace
   the simulated logic with real predictive sizing.
3. Build a product fit profile system where merchandising teams tag each
   item with garment measurements and fit characteristics.
4. Partner with a body measurement technology provider (e.g. 3D body
   scanning or photo-based estimation) for higher-confidence inputs.
5. Implement A/B testing to measure the impact on return rates and
   conversion before full rollout.
6. Add multilingual support (Spanish, French, Italian, Portuguese) for
   RetailNova's four markets.
7. Connect to the in-store POS system so staff can access size
   recommendations for assisted selling.

HOW TO RUN
----------
Simply open index.html in any modern web browser (Chrome, Firefox,
Safari, Edge). No installation, build step, or server required.

Alternatively, serve it locally:
  python -m http.server 3000
Then open http://localhost:3000 in your browser.

DEMO TIPS
---------
- Click "Demo Panel" (bottom-right corner) to show the admin panel with
  business context, sample data, simulated logic, and target metrics.
- Try all three input methods in the Size & Fit Assistant.
- Change the fit preference from Regular to Slim or Loose and re-submit
  to see the recommendation update dynamically.
- For the low-confidence edge case, use the Quick Fit Quiz with:
  Height: 160cm, Weight: 90kg, Fit: Slim, Usual Size: M
  (conflicting signals produce a lower confidence score)

FILE STRUCTURE
--------------
index.html    — Complete prototype (HTML + CSS + JS in a single file)
README.txt    — This file

============================================================
  BARBM221 — AI in Decision Making — UC4 Prototype
  RetailNova Size & Fit Recommendation Assistant
============================================================
