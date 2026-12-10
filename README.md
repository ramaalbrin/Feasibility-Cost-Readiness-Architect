# Feasibility & Cost Readiness Architect | مدقق جاهزية دراسة الجدوى

A bilingual (Arabic & English) diagnostic plugin for Claude. It turns a raw project idea into a structured readiness picture: preliminary CAPEX, OPEX and working capital structure, sector risks, and the data checklist to complete before an investor-grade feasibility study and financial model.

أداة تشخيصية ثنائية اللغة (عربية وإنجليزية) على منصة كلود. تحوّل فكرة المشروع إلى صورة منظّمة للجاهزية: هيكل التكاليف الرأسمالية والتشغيلية ورأس المال العامل، ومخاطر القطاع، وقائمة البيانات المطلوبة قبل بناء دراسة جدوى ونموذج مالي معتمدين.

Built on 16+ years of CPA and CFO practice and 400+ feasibility studies and funding rounds across Syria, Saudi Arabia and the Gulf.

---

## How to use | طريقة الاستخدام

Describe your project in Arabic or English; Claude replies in the same language. Examples:

- "I want to open a bakery in Damascus. Is my project ready for a feasibility study?"
- "ما هي تكاليف التأسيس ورأس المال العامل لمصنع تعبئة مواد غذائية في السعودية؟"
- "What data do I need before building a financial model for a clinic in Dubai?"

Claude asks for any missing core inputs (sector, country, revenue model, optional capital), then returns four sections:

1. Preliminary CAPEX structure, with the verification standard for each item
2. OPEX and working capital framework
3. Three sector-specific risks and blind spots
4. Data room and fieldwork checklist, with Critical and Important items

It then offers a branded Word report you can send to a client. The plugin never invents cost figures: every cost item comes with the evidence that fixes its value (quotations, lease terms, official fee schedules).

## Install | التثبيت

Claude Code (version 2.1.275 or later), one command:

```
/plugin install feasibility-readiness-checker --marketplace ramaalbrin/Feasibility-Cost-Readiness-Architect
```

## What is inside | المحتويات

| Part | Purpose |
|------|---------|
| `skills/feasibility-readiness-checker/SKILL.md` | Workflow, ground rules, bilingual contact block |
| `references/sector-risk-library.md` | CAPEX, OPEX, risk and data lists for manufacturing, healthcare, logistics, real estate, tech/fintech, e-commerce, hospitality/F&B, vocational training, plus a generic fallback |
| `references/market-context-prompts.md` | What to verify for Syria, Saudi Arabia, UAE/GCC and other countries (licensing, tax, currency, labor) |
| `references/word-report-outline.md` | Layout for the optional Word report |

## FAQ | الأسئلة الشائعة

**What is the difference between CAPEX and OPEX? / ما الفرق بين CAPEX و OPEX؟**
CAPEX is one-time spending on long-term assets (machinery, fit-out, initial licensing, ERP). OPEX is recurring running cost (payroll, rent, materials, marketing, utilities).
التكاليف الرأسمالية إنفاق لمرة واحدة على أصول طويلة الأجل، والتشغيلية مصاريف دورية لاستمرار العمل.

**How is working capital estimated? / كيف يُقدَّر رأس المال العامل؟**
As a cash runway covering operating costs until collections sustain the business: typically 3–6 months for commercial and service ventures and 6–12 months for industrial projects, adjusted to the project's collection and inventory cycles.
عادةً 3–6 أشهر للمشاريع التجارية والخدمية و6–12 شهراً للصناعية، مع تعديلها وفق دورتي التحصيل والمخزون.

**Does this replace a full feasibility study? / هل يغني عن دراسة الجدوى الكاملة؟**
No. It is the structural blueprint. Bank, fund or investor submissions need a full study and dynamic financial model (cash flows, break-even, NPV, IRR, payback, sensitivity) built on verified quotations.
لا. هو الخريطة الهيكلية الأولية؛ التقدم للبنوك والمستثمرين يتطلب دراسة جدوى كاملة ونموذجاً مالياً ديناميكياً.

---

## Contact & Advisory | التواصل والخدمات الاستشارية

**راما البرنجي (Rama Al Bringi – SCPA)** — Certified Public Accountant & Financial Consultant, General Manager of Admin Office for Accounting Solutions & Feasibility Studies (مكتب أدمن للحلول المحاسبية ودراسات الجدوى), Damascus.

- Website: [https://ramaalbrin-cfo.sy/](https://ramaalbrin-cfo.sy/)
- LinkedIn: [https://www.linkedin.com/in/rama-albringi/](https://www.linkedin.com/in/rama-albringi/)
- Email: ramaalbrin@gmail.com
- WhatsApp / Phone: 00963933933654

## Version history

- **2.0.1** — Manifest cleanup for directory submission (single-script author name, display name, repository link) and a short disclosure line at the end of every diagnostic.
- **2.0.0** — Rebuilt: sector risk library, country verification prompts, critical vs. important checklist items, optional Word report, no-invented-figures rule made explicit.
- **1.2.0** — Single-skill diagnostic with contact block.
