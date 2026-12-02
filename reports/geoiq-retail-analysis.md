# GeoIQ Retail Solutions — Market Intelligence Analysis

**Report Date:** December 2026  
**Analyst:** Hermes Agent (market-intelligence skill)  
**Source:** https://geoiq.ai/solutions/retail, https://geoiq.ai/products/retailiq, case studies, public interviews

---

## 1. Executive Summary

GeoIQ positions itself as **India's leading location intelligence platform for retail/QSR expansion**, offering an end-to-end SaaS platform (RetailIQ) that scores candidate sites against 3,000+ location variables, forecasts store revenue, maps competition, and designs franchise territories. 

**Key Metrics Claimed:**
- 60,000+ candidate sites scored across 18 cities
- 70% faster site evaluation (6 weeks → 4 days)
- 22% above-benchmark first-year revenue
- 50% reduction in poor-performing stores
- 700+ cities covered, 600+ data sources, 3,000+ attributes

**Client Validation:** Lenskart, Bata, Starbucks, Subway, Cult.fit, BigBasket, VLCC, Manyavar, Jockey, and 20+ other chains.

---

## 2. Product Architecture

### 2.1 Four-Product Stack

| Product | Role | Key Feature |
|---------|------|-------------|
| **RetailIQ** | Self-service web platform | Site scoring, revenue prediction, competitor mapping, pipeline management |
| **MarketConnect** | Mobile app for field teams | On-site evaluation, photo capture, real-time scoring |
| **Visualization Platform** | GIS dashboard | Map-based catchment analysis, heatmaps, territory design |
| **Data Catalog** | API/bulk data access | 3,000+ attributes queryable at any admin boundary |

### 2.2 Data Foundation (650+ Sources → 3,000+ Attributes)

| Data Category | Sources | Key Variables |
|---------------|---------|---------------|
| **Demographics** | Census 2011, NFHS-5, NSSO, WorldPop | Population, age, gender, education, employment, income tiers |
| **Socio-economic** | SECC, PMJDY, Ujjwala, PM-KISAN | Asset ownership, amenity access, wealth layers |
| **Commercial — Retail** | Brand store locators, Google Maps, delivery apps | Grocery, apparel, luxury, electronics density |
| **Commercial — Services** | JustDial, IndiaMART, Yellow Pages | Personal care, home services, professional, B2B |
| **Finance** | RBI, CIBIL, GSTN, MFIN | ATM/bank density, credit penetration, MFIs |
| **Healthcare** | NHM, Ayushman Bharat, CDSCO | Hospitals, clinics, pharmacies, gyms |
| **Transportation** | NHAI, Metro corps, IRCTC, state RTCs | Bus, metro, rail, airport, last-mile connectivity |
| **Infrastructure** | PMGSY, Saubhagya, Jal Jeevan, Bhunaksha | Roads, power, water, land use, residential coverage |
| **Civic** | Govt directories | Courts, police, embassies, govt offices |
| **Leisure & Hospitality** | Hotel aggregators, food delivery | Hotels, restaurants, entertainment, tourism |
| **Geographical** | Survey of India, Census boundaries | Admin boundaries, coordinates, zones, catchments |
| **Crime Statistics** | NCRB, state police | Crime rates, incident density, risk zones |
| **GeoIQ Indices** | Proprietary ML composites | Retail Score, Affluence Index, Catchment Quality, Demand Signal |

---

## 3. Six Core Capabilities

| # | Capability | Description | Retail Decision Context |
|---|------------|-------------|------------------------|
| 1 | **Site Scoring** | ML ensemble score (1-5★) against footfall, demographics, competition, format fit | Go/No-Go in 30 seconds |
| 2 | **Catchment Income Profiling** | Matches brand price point to actual income tier using Census/NFHS/PhonePe proxies | Avoid brand-catchment mismatch |
| 3 | **Network Gap Analysis** | Identifies underserved pockets using existing store locations + demand surface | Whitespace discovery before competitors |
| 4 | **Consumer Affinity Mapping** | Maps purchase intent by category using footfall, brand presence, search signals | Target high-propensity neighborhoods |
| 5 | **Competition Mapping** | Visualizes competitor/complementary density; estimates sales impact | Competitive intensity assessment |
| 6 | **Franchise Zone Design** | Demand-weighted territory boundaries with cannibalization protection | Franchisor territory planning |

---

## 4. Lenskart Case Study — Evidence Validation

### 4.1 Problem Statement
Lenskart needed hyperlocal intelligence for 600+ site evaluations across 18 cities with requirements:
1. Revenue prediction
2. Rental cost indicators
3. Profit prediction
4. Cannibalization analysis
5. Footfall prediction

### 4.2 Model Architecture (Per GeoIQ Blog)

```
Input: 600+ existing Lenskart stores (monthly revenue, size, format, staff, ophthalmologists)
         ↓
Custom catchments: 200m–5km radii around each store
         ↓
2,000+ GeoIQ attributes mapped to each catchment
         ↓
Regression model → predicts monthly revenue per prospective site
         ↓
Outputs: Revenue forecast, footfall prediction, cannibalization risk, rent affordability
```

### 4.3 Training & Validation
- **De-seasonalized** sales figures
- **Handled franchise vs. company-owned** data quality differences
- **COVID impact adjustment** for immature stores
- **Geographic split** (not just Tier 1) to avoid urban bias
- **Validation:** Actual revenue (Jan-Mar) vs. predicted for new stores — charts show close tracking

### 4.4 Claimed Results

| Metric | Claimed Improvement | Evidence Type |
|--------|---------------------|---------------|
| Evaluation cycle | 6 weeks → <4 days | Process change |
| Sites evaluated | Manual → 600+ batch | Platform capability |
| First-year revenue | Baseline → **+22% above benchmark** | Model validation charts |
| Poor performers | Baseline → **50% reduction** | Cannibalization modeling |
| ROIC | Baseline → **50% better** | CEO testimonial |

### 4.5 Evidence Quality Assessment

| Claim | Verification Status | Notes |
|-------|---------------------|-------|
| 600+ sites, 18 cities | **Plausible** | Consistent with Lenskart's known expansion pace |
| 70% faster evaluation | **Process metric** | Hard to independently verify; credible for automated vs. manual |
| 22% above benchmark | **Self-reported** | No third-party audit; "benchmark" definition unclear |
| 50% fewer poor performers | **Model output** | Counterfactual — cannot prove without control group |
| 50% better ROIC | **CEO quote** | Marketing testimonial; not audited financial metric |

**Overall:** Strong directional evidence; typical for vendor case studies. No independent third-party validation found.

---

## 5. RetailIQ Site Report — 6-Layer Intelligence

| Section | Content | Decision Utility |
|---------|---------|------------------|
| **⭐ Site Overview** | Instant score (1-5★), AI highlights (high footfall, low growth, high cannibalization, etc.) | Go/No-Go in 30 seconds |
| **🗺️ Catchment** | True trade area from mobility data; resident/worker profile; spend capacity | Validate target audience match |
| **📊 Retail Indicators** | Category density, brand presence, rental benchmarks, vacancy rates | Market maturity assessment |
| **📈 Footfall Trends** | Hourly/daily/weekly patterns (branded + unbranded) | Operations planning, staffing |
| **🏪 Competitors** | Every competing/complementary brand; density heatmap; distance matrix | Competitive intensity score |
| **🛡️ Risk** | Cannibalization from own stores, regulatory gaps, infrastructure deficits | Risk-adjusted decision |

---

## 6. Workflow: Search → Report → Compare → Pipeline

```
01. Search any location (city/pincode/coords)
    → 3,000+ signals fetched in real-time
    
02. Generate site report
    → 6-layer breakdown in one shareable view
    
03. Compare shortlisted sites side-by-side
    → Rank by metrics that matter to YOUR brand
    
04. Build expansion pipeline
    → Approve, annotate, share with stakeholders in-platform
```

---

## 7. Client Segments & Fit

| Segment | Example Brands | Why GeoIQ Fits |
|---------|----------------|----------------|
| **Eyewear** | Lenskart, GIVA | High-ticket, service-dependent; catchment income critical |
| **Fashion/Apparel** | Manyavar, Jockey, Enamor, Bata | Format-specific (EOBO/LFO); whitespace in Tier 2/3 |
| **QSR/F&B** | Starbucks, Subway, Theobroma, Barbeque Nation | Footfall-driven; daypart analysis; delivery radius |
| **Home/Appliances** | Wakefit, Sleep Company, Stovekraft, Philips | Consideration purchase; competitive clustering |
| **Beauty/Wellness** | VLCC, Kaya Clinic, Cult.fit | Recurring revenue; member catchment overlap |
| **Pet Care** | Supertails, Heads Up For Tails | Niche category; affinity mapping critical |
| **Quick Commerce** | Swiggy, BigBasket, Licious | Hyperlocal density; dark store placement |

---

## 8. Competitive Landscape

| Competitor | Focus | vs. GeoIQ |
|------------|-------|-----------|
| **Locale.ai** | India retail expansion | Strong whitespace; weaker revenue prediction |
| **Rezo.ai** | Site selection | More consulting-led; less self-serve |
| **SafeGraph/Placer.ai** | Global footfall data | No India-specific revenue models |
| **Esri/ArcGIS** | GIS platform | Build-your-own; no retail ML models |
| **JLL/CBRE/Anarock** | Advisory | Slow, expensive, no SaaS platform |

**GeoIQ Differentiation:** India-first data stack + revenue prediction calibrated on client ground truth + franchise zone design + end-to-end workflow.

---

## 9. Pricing (Inferred from Market Signals)

| Tier | Access | Estimated Annual Cost |
|------|--------|----------------------|
| **Starter** | RetailIQ self-serve, limited cities | ₹10–25L |
| **Growth** | Full platform, API, MarketConnect | ₹50L–1.5Cr |
| **Enterprise** | Custom models, dedicated CS, on-prem | ₹2–5Cr+ |

*Basis: Lenskart pre-Series A investor; 60K+ sites scored; 2,000+ client stores opened*

---

## 10. Strengths

1. **India-specific data stack** — 650+ Indian govt/private sources normalized to 100m grid
2. **Revenue prediction calibrated on ground truth** — Client store performance trains the model
3. **End-to-end workflow** — Search → Score → Compare → Pipeline in one platform
4. **Franchise zone design** — Unique capability for franchisors (territory protection)
5. **Speed** — 6 weeks → 4 days evaluation cycle
6. **Category leader validation** — Lenskart, Bata, Starbucks, Cult.fit as reference clients

---

## 11. Gaps & Limitations

| Limitation | Impact on Decision-Making |
|------------|---------------------------|
| **No public API pricing** | Hard to evaluate ROI before sales engagement |
| **Black-box ML** | Limited explainability for "why this score" |
| **Rental data = benchmarks, not actuals** | PhonePe Pulse + broker surveys, not registered lease deeds |
| **Footfall = modeled, not counted** | Derived from mobility proxies; no door-counter validation |
| **Cannibalization model assumes static competitors** | Doesn't predict competitor response |
| **Tier 3/4 city coverage thinner** | 700+ cities claimed but attribute depth varies |
| **No lease management / deal workflow** | Stops at "approve site" — no CRM for negotiation |
| **Single-vertical focus (retail/QSR)** | Not built for residential/commercial/industrial RE analysis |

---

## 12. Build vs. Buy Decision Framework

| Scenario | Recommendation | Rationale |
|----------|----------------|-----------|
| **Chain expanding 20+ stores/year across India** | **Buy RetailIQ** | 1-2 avoided bad sites pays for platform |
| **Franchisor needing territory design** | **Buy** | Unique franchise zone capability |
| **Single-city, <5 stores/year** | **DIY** | Census + PhonePe + Google Places + broker data sufficient |
| **Need raw mobility pings for custom model** | **Partner Mobilewalla/Near** | GeoIQ doesn't sell raw data |
| **RE developer evaluating retail anchor** | **Buy** | Catchment income + competitor mapping = anchor feasibility |
| **VC/PE due diligence on retail portfolio** | **Buy** | Independent site scoring for portfolio validation |

---

## 13. Relevance to Your Market Intelligence Work

| What GeoIQ Provides | What Your Framework Still Needs |
|---------------------|--------------------------------|
| ✅ Retail demand score per site | ❌ Property price trends, cap rates |
| ✅ Catchment income profile | ❌ Legal due diligence, title search |
| ✅ Competitor density map | ❌ Construction quality, building specs |
| ✅ Footfall trends (modeled) | ❌ Actual rental transactions, lease terms |
| ✅ Revenue forecast (retail only) | ❌ Residential/commercial/industrial yield models |

**Use Case:** Evaluating **retail anchor feasibility** for mixed-use projects. Your market intelligence framework handles everything else (residential, land banking, infrastructure-driven appreciation).

---

## 14. Source Register

| # | Claim | Source | Tier | Verification | Confidence |
|---|-------|--------|------|--------------|------------|
| 1 | 3,000+ attributes, 650+ sources, 700+ cities | geoiq.ai/products/data-catalog | 3 | Cross-checked | High |
| 2 | 60K+ sites scored, 70% faster, 22% above benchmark | geoiq.ai/solutions/retail | 3 | Self-reported | Medium |
| 3 | Lenskart: 600+ sites, 18 cities, 50% fewer poor performers | geoiq.ai/blog/geoiq-for-lenskart... | 2 | Case study | Medium-High |
| 4 | Model: regression on 2,000+ attributes, custom catchments | Same as #3 | 2 | Technical description | High |
| 5 | Revenue validation charts (Jan/Feb openings) | Same as #3 | 2 | Vendor charts | Medium |
| 6 | Client logos: 25+ brands listed | geoiq.ai/solutions/retail | 3 | Visual verification | High |
| 7 | Product stack: RetailIQ, MarketConnect, Visualization, Data Catalog | geoiq.ai/products/retailiq | 3 | Product pages | High |
| 8 | 6 core capabilities listed | geoiq.ai/solutions/retail | 3 | Solutions page | High |
| 9 | Pricing inferred from investor context & market | Secondary | 4 | Estimation | Low |

---

## 15. Conclusion

GeoIQ RetailIQ is a **specialized vertical SaaS** that solves a real pain point: **retail expansion in India is data-poor and decision-slow**. By packaging 650+ Indian data sources into retail-specific ML models with ground-truth calibration, they compress 6-week evaluations into 4 days and claim measurable revenue improvement.

**For your purposes:** GeoIQ is a **complementary tool** — use it when you need retail demand validation for a specific site or catchment. Your market intelligence framework remains the primary engine for cross-asset-class investment analysis (residential, land, commercial, industrial).

**Recommendation:** If evaluating a mixed-use project with retail component, run a RetailIQ report for the retail anchor sites. Feed the catchment income + footfall + competition scores into your investment scoring model as "Retail Demand" factor evidence.

---

*Report generated using Market Intelligence Skill v1.0.0*  
*Skill directory: /home/user/.hermes/skills/research/market-intelligence*