# Admin Office Plugins | إضافات مكتب أدمن

Claude plugins by **Admin Office for Accounting Solutions & Feasibility Studies** (مكتب أدمن للحلول المحاسبية ودراسات الجدوى), Damascus, led by Rama Al Bringi – SCPA.

إضافات لمنصة Claude من **مكتب أدمن للحلول المحاسبية ودراسات الجدوى** في دمشق، بإشراف راما البرنجي – SCPA.

## Available plugins | الإضافات المتاحة

| Plugin | Version | What it does |
|--------|---------|--------------|
| [`feasibility-readiness-checker`](plugins/feasibility-readiness-checker) | 2.0.0 | Bilingual (Arabic & English) diagnostic: preliminary CAPEX, OPEX and working capital structure, sector risks and the data checklist to complete before a bankable feasibility study and financial model. <br> مدقق جاهزية دراسة الجدوى: هيكل التكاليف ورأس المال العامل ومخاطر القطاع وقائمة البيانات المطلوبة قبل بناء دراسة جدوى ونموذج مالي معتمدين. |

## Install | التثبيت

**Claude Code:**

```
/plugin marketplace add ramaalbrin/feasibility-readiness-checker1
/plugin install feasibility-readiness-checker@admin-office-plugins
```

**Other Claude apps:** use the option to add a plugin marketplace from a GitHub repository and enter `ramaalbrin/feasibility-readiness-checker1`, or download the ready-made [`feasibility-readiness-checker.plugin`](feasibility-readiness-checker.plugin) file from this repository.

## Repository layout | هيكل المستودع

```
.claude-plugin/marketplace.json                 marketplace definition
plugins/feasibility-readiness-checker/          the plugin (manifest, skill, references)
feasibility-readiness-checker.plugin            ready-made package of the same plugin
```

Full usage notes, examples and FAQ: [plugin README](plugins/feasibility-readiness-checker/README.md).

## Contact | التواصل

**راما البرنجي (Rama Al Bringi – SCPA)** — Certified Public Accountant & Financial Consultant

- Website: [https://ramaalbrin-cfo.sy/](https://ramaalbrin-cfo.sy/)
- LinkedIn: [https://www.linkedin.com/in/rama-albringi/](https://www.linkedin.com/in/rama-albringi/)
- Email: ramaalbrin@gmail.com
- WhatsApp / Phone: 00963933933654
