# Sector Risk Library / مكتبة مخاطر القطاعات

Use the section that matches the project. Select only what fits the user's activity; do not paste a whole section. No section contains amounts: values come from quotations, contracts and official schedules gathered in the fieldwork stage.

Each section lists: CAPEX items, variable costs, fixed OPEX, risks and blind spots (choose three for the diagnostic), and key data inputs.

---

## Manufacturing / الصناعة

**CAPEX:** production lines and machinery, installation and commissioning, factory fit-out and utilities connection (power, water, ventilation), molds/tooling, quality-control equipment, industrial licensing and environmental approvals, ERP and production software, initial raw material stock, contingency reserve.

**Variable costs:** raw materials and packaging, direct labor (piece-rate or shift), energy per unit, freight inbound/outbound, scrap and rework.

**Fixed OPEX:** supervisory and admin salaries, factory rent or land lease, maintenance contracts, insurance, quality certification renewals, security.

**Risks:**
- Capacity ramp-up assumed at full utilization from month one, ignoring learning curve and stabilization.
- Wastage, scrap and yield loss left out of unit costing.
- Indirect overhead (energy, maintenance, depreciation) missing from product pricing.
- Dependence on one imported raw material or machinery supplier with currency and lead-time exposure.
- Spare parts and downtime not budgeted.
- Inventory cycle underestimated, so working capital is short.

**Data inputs:** three machinery quotations with delivery and installation terms, bill of materials per product, supplier price lists and payment terms, utility tariffs and connection requirements, installed vs. realistic capacity from the equipment vendor, industrial license requirements.

---

## Healthcare / الرعاية الصحية

**CAPEX:** medical equipment and installation, clinic or facility fit-out to health authority standards, facility and professional licensing, IT/medical records system, initial consumables and pharmacy stock, signage and launch marketing, contingency reserve.

**Variable costs:** consumables and medicines, lab and imaging outsourcing, per-procedure doctor fees or revenue share, payer commissions.

**Fixed OPEX:** medical and nursing salaries, rent, equipment service contracts, malpractice and facility insurance, accreditation and license renewals, software subscriptions.

**Risks:**
- Patient volume and doctor utilization assumed from day one without a referral and reputation build-up period.
- Insurance and payer collection delays treated as cash received at service date.
- Equipment idle time and technology obsolescence ignored.
- Dependence on a few key doctors who can leave or demand revenue share changes.
- Regulatory and accreditation delays pushing the opening date and burning fixed costs.

**Data inputs:** equipment quotations and service terms, payer contracts and tariff schedules, doctor engagement terms, local patient demand and competitor service mix, health authority licensing requirements and timeline.

---

## Logistics and Transport / اللوجستيات والنقل

**CAPEX:** vehicles or fleet, warehouse fit-out and racking, handling equipment, tracking and fleet management software, operating licenses and permits, initial insurance deposits, contingency reserve.

**Variable costs:** fuel, driver trip pay, tolls and fees, maintenance per kilometer, subcontracted capacity, cargo claims.

**Fixed OPEX:** admin and dispatch salaries, warehouse rent, fleet insurance, license renewals, software, depreciation.

**Risks:**
- Fleet and warehouse utilization assumed too high; empty return trips and idle capacity ignored.
- Fuel and maintenance cost swings not reflected in contract pricing.
- Long customer payment terms with short supplier and driver payment cycles, creating a cash gap.
- Cargo damage, claims and insurance excesses omitted.
- Dependence on one or two large customers.

**Data inputs:** vehicle and equipment quotations, route volumes and customer commitments, fuel and toll cost per route, insurance quotations, license requirements, customer payment terms.

---

## Real Estate / العقارات

**CAPEX:** land or property acquisition and transfer costs, design and engineering fees, permits and approvals, construction or fit-out by phase, utilities connections, sales and marketing set-up, financing costs during construction, contingency reserve.

**Variable costs:** construction materials and subcontractors, sales commissions, unit finishing, handover and snagging.

**Fixed OPEX:** project management team, site overheads, insurance, property management (for rental), marketing.

**Risks:**
- Construction cost overrun and schedule delay not stressed in the model.
- Absorption (sales or leasing pace) assumed faster than the local market supports.
- Financing and land costs during delays omitted.
- Pre-sale cash treated as free equity without escrow or delivery obligations.
- Vacancy, rent-free periods and collection losses ignored in rental models.

**Data inputs:** land title and permitted use, contractor bills of quantities and quotations, comparable sale and rent evidence, planning and approval timeline, escrow or off-plan sales rules, financing terms.

---

## Tech, SaaS and Fintech / التقنية والبرمجيات والتقنية المالية

**CAPEX:** capitalized product development, infrastructure set-up, security and compliance set-up, licensing (for fintech and payments), initial hardware, brand and launch, contingency reserve.

**Variable costs:** cloud and hosting per user, payment processing and partner fees, customer support per account, third-party API usage, sales commissions.

**Fixed OPEX:** engineering, product and support salaries, tooling and software subscriptions, compliance and audit, marketing, office.

**Risks:**
- Customer acquisition cost and churn assumed without any pilot or conversion data.
- Development timeline and cost underestimated; product launch slips, burn continues.
- Revenue recognized on contract signing instead of delivery or subscription period.
- Regulatory licensing for payment or financial activity treated as a formality.
- Hosting and third-party fees growing faster than revenue per user.

**Data inputs:** pricing tests or pilot results, funnel and churn benchmarks from comparable products, development estimates with milestones, cloud and partner fee schedules, licensing requirements and timeline.

---

## E-commerce and Retail / التجارة الإلكترونية والتجزئة

**CAPEX:** store fit-out or warehouse set-up, platform and website build, point-of-sale and inventory software, initial inventory, packaging materials, branding and launch, licensing and registration, contingency reserve.

**Variable costs:** cost of goods, shipping and last-mile delivery, payment gateway fees, returns and refunds, platform commissions, performance marketing.

**Fixed OPEX:** salaries, rent, software subscriptions, fixed marketing, insurance, storage.

**Risks:**
- Inventory ties up more cash than planned; slow-moving stock and markdowns not modeled.
- Return rates, damaged goods and cash-on-delivery failures omitted.
- Marketing cost per order underestimated; margin disappears after delivery and ads.
- Pricing set without allocating warehouse, packaging and payment costs.
- Seasonality: working capital peaks before high-demand periods.

**Data inputs:** supplier price lists and minimum order quantities, delivery partner rates, payment gateway terms, competitor price benchmarks, return and COD experience from similar sellers, platform fee schedules.

---

## Hospitality and F&B / الضيافة والمطاعم والمقاهي

**CAPEX:** premises fit-out and decor, kitchen and service equipment, furniture, POS and booking systems, health and trade licensing, pre-opening stock, pre-opening payroll and training, branding and launch, contingency reserve.

**Variable costs:** food and beverage cost, packaging, delivery platform commissions, payment fees, utilities usage, wastage.

**Fixed OPEX:** staff salaries, rent, utilities base load, maintenance, marketing, licenses, insurance.

**Risks:**
- Food cost and wastage (spoilage, portion variance, staff meals) not tracked in pricing.
- Seat or room occupancy assumed at steady-state from the opening month.
- Rent and staffing fixed before the traffic is proven, so the break-even is tied to location quality.
- Delivery platform commissions erode margin on high-volume channels.
- Pre-opening period (fit-out delays, training, licenses) not funded.

**Data inputs:** lease terms and footfall evidence, equipment quotations, recipe costing and supplier prices, comparable venue sales per seat or per room, licensing requirements and timeline.

---

## Vocational Training and Education / التدريب المهني والتعليم

**CAPEX:** classroom and workshop fit-out, training equipment and labs, learning platform and content development, accreditation and licensing, furniture and IT, launch marketing, contingency reserve.

**Variable costs:** instructor pay per hour or cohort, learning materials and consumables, certification and exam fees, payment fees, agent commissions.

**Fixed OPEX:** admin and academic management salaries, rent, accreditation renewals, software, marketing.

**Risks:**
- Enrollment per cohort assumed full from the start, with no lead time to build reputation.
- Tuition collected in installments while instructor and rent costs are paid upfront.
- Accreditation or license delays delay revenue while fixed costs run.
- Equipment for practical courses underused or quickly outdated.
- Refunds, dropouts and discounting not reflected in net revenue.

**Data inputs:** target student demand evidence, competitor course prices and formats, accreditation requirements and timeline, instructor engagement terms, equipment quotations, payment plan and refund policy.

---

## Generic Fallback / قالب عام

Use when the sector is not listed or the activity mixes sectors.

**CAPEX:** premises or site set-up, equipment and technology, licensing and registration, pre-opening costs, initial stock if relevant, branding and launch, contingency reserve.

**Variable costs:** whatever scales with each unit sold or delivered; ask the user to name the unit (product, session, order, project).

**Fixed OPEX:** salaries, rent, utilities, marketing, maintenance, software, insurance, professional fees.

**Risks (choose three):**
- Ramp-up speed assumed faster than the market evidence supports.
- Indirect costs and overhead excluded from pricing.
- Collection cycle longer than supplier payment cycle, leaving a cash gap.
- Single-customer or single-supplier dependence.
- Licensing or approval timeline not funded as pre-revenue time.

**Data inputs:** three quotations for each major purchase, a realistic customer demand test, competitor pricing, licensing steps and timeline, payment terms from customers and suppliers.
