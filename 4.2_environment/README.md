Here is the complete report with all `[1]`, `[4, 1]` bracketed numbers removed, keeping your full **References** section at the bottom so your sources remain documented cleanly without interrupting the text:

---

# REPORT — Environmental Impacts of Data Centres & Digital Platforms

**Selected Entities:**
* **Data-centre operator:** Google
* **Digital platform:** Netflix

---

## 1) Executive summary

While Google reduced its operational (Scope 1 and market-based Scope 2) emissions by 2% in 2025 through clean energy procurement and high facility efficiency, rapid AI infrastructure expansion drove a 37% surge in electricity load, a 25% rise in supply-chain (Scope 3) emissions, and a 34% increase in water consumption. For Netflix, video streaming accounts for a smaller share of its corporate carbon footprint than film and series production, with location-based Scope 2 emissions driven primarily by studio operations and offices while cloud streaming runs on AWS and its Open Connect CDN.

* **Most impactful improvement for Google:** Expand site-level Water Usage Effectiveness (WUE) disclosures and accelerate closed-loop/air-cooled deployments in water-stressed regions, directly mitigating local watershed strain and peak-day water spikes.
* **Most impactful improvement for Netflix:** Implement carbon-aware batch scheduling and region selection for non-urgent cloud workloads (such as video transcoding and catalog analytics), lowering physical grid emissions without affecting viewer playback quality.

---

## 2) Case A — Data‑centre operator: Google

### 2.1 What they report (energy, carbon by scope, water)
* **Total Carbon Footprint:** Google reported an "ambition-based" total carbon footprint (Scope 1, market-based Scope 2, and Scope 3) of approximately 14.5 million tCO₂e in 2025—an 18% year-over-year increase and 81% above its 2019 baseline, largely due to AI hardware and data-centre construction.
* **Scope 1 & Scope 2 Emissions:** In 2025, direct Scope 1 emissions were 86,000 tCO₂e, while Scope 2 emissions stood at 2,815,000 tCO₂e on a market-based basis compared to 15,148,700 tCO₂e on a location-based basis—a 5.4x gap reflecting contractual renewable energy matching versus physical grid intensity.
* **Scope 3 Emissions:** Supply-chain emissions grew 25% in 2025 to represent nearly 80% of Google's total footprint, driven by embodied carbon in servers, chips, and facility construction in grids undersupplied with clean energy.
* **Energy Efficiency & Clean Power:** Total electricity load increased 37% in 2025, tempered by a fleet-wide average Power Usage Effectiveness (PUE) of 1.09 (using 83% less overhead energy than the industry average) and contracts for over 12 GW of net-new clean energy signed in 2025.
* **Water Consumption & Stewardship:** Total freshwater consumption across data centres and offices rose 34% in 2025 to 10.9 billion gallons. Google replenished roughly 7.7 billion gallons (78% of its 2025 freshwater consumption) across 165 watershed projects toward its goal of 120% replenishment by 2030, though it does not publish facility-level WUE.

### 2.2 LB vs MB in practice
Location-based (LB) emissions measure the physical greenhouse gas intensity of the regional electricity grid where energy is actually consumed (in gCO₂e/kWh), whereas market-based (MB) emissions reflect contractual instruments such as Power Purchase Agreements (PPAs) and Renewable Energy Certificates (RECs). Because MB accounting allows clean-energy certificates to zero out annual totals on paper even when fossil-fuel plants are ramping up locally to meet real-time demand, LB intensity is the correct signal for engineering decisions regarding *where* (region) and *when* (time of day) to run compute workloads. Google’s **Cloud Carbon Footprint** tool provides dual reporting—combining hourly grid emission factors for LB metrics with annual factors and clean-energy allocations for MB metrics—allowing cloud engineers to identify high-carbon regions and idle projects for physical emissions reductions.

### 2.3 Risks & trade‑offs (grid & water)
Siting data centres near major population hubs reduces network latency for real-time applications, but these urban grids are frequently constrained and carbon-intensive, creating a direct trade-off between low latency and low LB emissions. Furthermore, cooling high-density AI racks forces a trade-off between energy and water: evaporative cooling towers are highly energy-efficient and keep PUE low, yet they evaporate large volumes of water—with hyperscale facilities capable of consuming 1 to 5 million gallons per day during peak summer heatwaves, straining local municipal supplies in water-stressed watersheds. Conversely, dry air-cooled or closed-loop systems eliminate on-site evaporative water spikes (improving WUE) but require higher fan and compressor electricity, increasing PUE and indirect Scope 2 emissions.

---

## 3) Case B — Digital platform: Netflix

### 3.1 What’s public (policies, metrics)
* **Climate Targets:** Netflix’s Science Based Targets initiative (SBTi)-validated goals commit to a 46% absolute reduction in Scope 1 and 2 emissions by 2030 (from a 2019 baseline) and a 55% intensity reduction in Scope 3 emissions per million dollars of value added.
* **Emissions Breakdown (Scopes 1, 2, and 3):** In its recent ESG disclosures, Netflix reported 50,488 tCO₂e in Scope 1 emissions (primarily fuel from film and series production) and 0 tCO₂e in market-based Scope 2 emissions via renewable electricity matching, compared to 26,594 tCO₂e in location-based Scope 2 emissions. Scope 3 emissions totaled 986,738 tCO₂e market-based (1,234,936 tCO₂e location-based), with corporate and production activities outweighing streaming delivery.
* **Efficiency & Matching Strategy:** Netflix follows an "Optimize, Electrify, Decarbonize" framework—avoiding over 400,000 gallons of production fuel in 2025 through electric vehicles and mobile batteries—and matches remaining operational and value-chain emissions annually using retail energy attribute certificates (EACs) and verified carbon credits.

### 3.2 Operational realities & carbon‑aware opportunities
Netflix’s digital infrastructure splits into two distinct workloads: cloud computing on Amazon Web Services (AWS) for user recommendations, encoding, and analytics, and its proprietary **Open Connect** Content Delivery Network (CDN), which places flash-based storage appliances directly inside Internet Service Provider (ISP) networks to minimize transit energy. While live video playback is latency-sensitive and cannot be delayed, video transcoding (encoding master files into multiple bitrates and resolutions) and catalog recommendation model training are heavy, delay-tolerant batch workloads. Netflix can reduce LB emissions without degrading user quality of experience (QoE) by time-shifting non-urgent transcoding jobs to midday solar or overnight wind peaks and routing batch analytics to low-carbon cloud regions (such as AWS’s hydro-powered Oregon region).

### 3.3 Water awareness
Netflix does not operate large-scale first-party hyperscale data centres, relying instead on AWS cloud regions and colocation facilities for Open Connect appliances. Consequently, Netflix does not publish a standalone corporate water footprint or WUE metric in its ESG reports. However, because AWS data centres consume significant cooling water—disclosing 2.5 billion gallons of direct data-centre water use in 2025 across its fleet, alongside operations in water-stressed regions—Netflix carries an indirect Scope 3 water footprint. To improve transparency, Netflix should require water-consumption allocations from its cloud and colocation providers and publish estimated annual water usage tied to its streaming and cloud compute workloads.

---

## 4) Two concrete recommendations

* **For Google (Data-centre operator):** Direct-to-chip closed-loop liquid cooling paired with recycled/non-potable water backup: Google should use sealed liquid loops directly on hot AI chips—which cool far better than air while avoiding open-evaporation water loss—and rely on treated wastewater or non-potable water rather than local drinking water for any remaining evaporative cooling in water-stressed regions.
* **For Netflix (Digital platform):** Netflix should configure its cloud processing systems to automatically run delay-tolerant tasks—such as preparing video files for different screen sizes and updating recommendation models—in low-carbon regions and during sunny or windy hours when grid emissions are lowest. Alongside this, Netflix should cap ultra-high-definition video bitrates on small mobile screens to reduce unnecessary data transfer without any noticeable drop in picture quality, and begin reporting estimated indirect water usage from its cloud providers.

---

## References

1. Google (2026). *Google 2026 Environmental Report*. [https://sustainability.google/files/google-2026-environmental-report.pdf](https://sustainability.google/files/google-2026-environmental-report.pdf)
2. Google Cloud Documentation (2026). *Carbon Footprint reporting methodology*. [https://docs.cloud.google.com/carbon-footprint/docs/methodology](https://docs.cloud.google.com/carbon-footprint/docs/methodology)
3. Netflix (2026). *Netflix 2025 Environmental, Social & Governance (ESG) Report*. [https://s22.q4cdn.com/959853165/files/doc_downloads/2026/6/2025-Netflix-Environmental-Social-Governance-Report.pdf](https://s22.q4cdn.com/959853165/files/doc_downloads/2026/6/2025-Netflix-Environmental-Social-Governance-Report.pdf)
4. Netflix Technology Blog (2015). *Netflix Streaming — More Energy Efficient than Breathing*. [https://netflixtechblog.com/netflix-streaming-more-energy-efficient-than-breathing-57658d47b9fd](https://netflixtechblog.com/netflix-streaming-more-energy-efficient-than-breathing-57658d47b9fd)
5. International Energy Agency (IEA) (2025). *Energy and AI: Water and Cooling Trade-offs in Hyperscale Data Centres*. [https://www.iea.org/reports/energy-and-ai](https://www.iea.org/reports/energy-and-ai)

---
