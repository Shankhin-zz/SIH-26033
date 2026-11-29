# Smart India Hackathon Workshop
# Date:26:11:2026
## Reference Number:26007980
## Name:Shankhin K

## Problem Title
SIH 26033: Multiple intermediaries reduce farmers earnings and increase consumer prices.

## Problem Creater's Organization
Ministry of Consumer Affairs, Food & Public Distribution

## Theme
Agriculture, FoodTech & Rural Development

## Problem Description
Expected Solution: Create a digital marketplace that:

• Connects farmers/FPOs directly with consumers and bulk buyers.
• Provides logistics support.
• Uses AI for demand forecasting and route optimization.

Benefits:

• Better prices for farmers.
• Lower prices for consumers.
• Reduced supply chain inefficiencies.

## Proposed Solution
Our proposed solution, AgriDirect, is an AI-enabled B2B2C digital marketplace and shared logistics platform that directly connects farmers and Farmer Producer Organizations (FPOs) with bulk buyers (retailers, restaurants, institutions) and retail consumers. Farmers list their harvested or upcoming produce through a vernacular, voice-assisted mobile interface, allowing buyers to place direct orders or participate in transparent reverse bidding without paying multi-tier middleman commissions. By eliminating the traditional four-to-six-layer intermediary chain, farmers retain 20–35% higher net earnings while consumers purchase fresher produce at 15–25% lower prices. What makes this solution uniquely innovative is its combination of hyperlocal FPO order aggregation with an AI-driven "milk-run" routing engine that clusters neighboring farm pickups into shared truckloads based on crop perishability, alongside smartphone-based computer-vision quality grading and offline SMS/IVR accessibility for low-connectivity rural areas.

## Technical Approach
The platform will be built using Flutter with offline SQLite caching for the farmer and driver mobile apps, React.js for the bulk buyer and FPO web portals, and a microservices backend powered by Node.js for marketplace transactions and Python (FastAPI) for machine learning workflows. Spatial queries and real-time order matching will run on PostgreSQL with PostGIS and Redis, while PyTorch/Prophet models forecast regional crop demand using historical Agmarknet data, Google OR-Tools solves capacitated multi-stop vehicle routing, and MobileNetV3/OpenCV performs on-device crop quality grading. Implementation follows a four-stage methodology: first building core onboarding, vernacular voice integration via the Bhashini API, and instant UPI escrow settlements; second training the demand forecasting and quality grading modules; third integrating dynamic route optimization with third-party logistics (3PL) fleets; and finally validating the end-to-end workflow through a four-week regional pilot with local FPOs and retail buyers.

## Feasibility and Viability
The solution is highly feasible both technically and economically because it relies on proven open-source AI frameworks and India's existing digital public infrastructure (UPI, Aadhaar e-KYC, and Bhashini) without requiring expensive hardware at the farm level, while operating on an asset-light model that partners with existing local transport fleets and collects a sustainable 3–5% facilitation fee exclusively from bulk buyers. Key adoption risks include low digital literacy, farmer reliance on local commission agents for instant cash liquidity, potential quality disputes upon delivery, and rural network gaps. We will overcome these challenges by onboarding farmers through trusted local FPOs, guaranteeing instant T+0 UPI bank payouts upon farm-gate pickup verification, holding buyer funds in escrow backed by timestamped AI quality scans until delivery confirmation, and supporting offline listing queues with SMS alerts.

## Impact and Benefits
AgriDirect directly empowers small and marginal farmers and FPOs with transparent price discovery, predictable market demand, and immediate digital payouts, while giving consumers and bulk buyers reliable access to traceable, farm-fresh produce at lower costs. Economically, the platform increases rural household income by 20–35% and reduces consumer food expenditure by 15–25%, stimulating local agricultural economies. Socially, data-driven demand forecasting helps farmers plan sowing schedules and avoid distress sales or debt cycles, while environmentally, AI-optimized shared logistics minimizes empty truck miles and fuel emissions and faster farm-to-fork transit significantly reduces post-harvest food spoilage and associated greenhouse gas emissions.

## Research and References
Our solution design and forecasting models are grounded in established agricultural datasets and open digital infrastructure frameworks, including historical commodity arrival and pricing records from Agmarknet (Directorate of Marketing & Inspection, Ministry of Agriculture & Farmers Welfare - https://agmarknet.gov.in/), interoperable trade and assaying standards from e-NAM (https://enam.gov.in/) and ONDC (https://ondc.org/), vernacular speech-to-text APIs from Bhashini (MeitY - https://bhashini.gov.in/), vehicle routing algorithms from Google OR-Tools (https://developers.google.com/optimization/routing), and quantitative post-harvest loss benchmarks published by ICAR-CIPHET (https://ciphet.icar.gov.in/).
