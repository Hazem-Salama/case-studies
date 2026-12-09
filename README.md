<p align="center"><img src="assets/banner.jpg" alt="Case studies by Hazem Salama: architecture, not just code" width="100%"></p>

<p align="center">
  <a href="mailto:HazemSalama108@gmail.com"><img src="https://img.shields.io/badge/Email-HazemSalama108%40gmail.com-0b0f1a?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://linkedin.com/in/hazem-salama-290310310"><img src="https://img.shields.io/badge/LinkedIn-hazem--salama-0b0f1a?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://hazemsalama.dev"><img src="https://img.shields.io/badge/Portfolio-hazemsalama.dev-0b0f1a?style=flat-square&logo=vercel&logoColor=white" alt="Portfolio"></a>
  <img src="https://img.shields.io/badge/Languages-English%20%C2%B7%20%D8%A7%D9%84%D8%B9%D8%B1%D8%A8%D9%8A%D8%A9-0b0f1a?style=flat-square" alt="English and Arabic">
</p>

# Case Studies — Hazem Salama

Production systems I designed and built, mostly for the Saudi market. **The code belongs to my clients and stays private.** Each case study covers the problem, the architecture (with diagrams), the decisions behind it and real screens, in English and Arabic.

| Project | What it is | Tags | Read |
|---|---|---|---|
| [**Qusah Engine**](qusah-engine/README.md) | The operations engine behind five Saudi e-commerce brands. Salla orders flow into BigQuery, then into Zoho Books, OTO shipment splitting and WhatsApp campaigns, with Rasid, an AI agent in ClickUp, answering every team from the same data. | `e-commerce` `integrations` `ai-agent` `typescript` `bigquery` `claude` | [EN](qusah-engine/README.md) · [AR](qusah-engine/README.ar.md) |
| [**Sandlee**](sandlee/README.md) | On-demand services marketplace: client app, provider app, admin dashboard and website on one backend. The card is held at quote acceptance and captured on job completion. In-app calls, Arabic-first, hosted in Riyadh. | `marketplace` `payments` `react-native` `node.js` `postgresql` `oracle-cloud` | [EN](sandlee/README.md) · [AR](sandlee/README.ar.md) |
| [**Mowazana**](mowazana/README.md) | Multi-tenant SaaS ERP and POS: sales, purchases, inventory, double-entry books, ZATCA Phase 2 e-invoicing with a per-tenant hash chain, subscription billing and an Arabic AI support assistant. | `saas` `erp` `zatca` `laravel` `react` `aws` | [EN](mowazana/README.md) · [AR](mowazana/README.ar.md) |
| [**Mo3an**](mo3an/README.md) | Installment finance and collections back-office. Contracts generate their own schedule and three Arabic PDFs, payments post in locked transactions, and the treasury balance is summed from the ledger. | `fintech` `ledger` `node.js` `prisma` `next.js` | [EN](mo3an/README.md) · [AR](mo3an/README.ar.md) |
| [**EMT Cloud**](emt-cloud/README.md) | Inventory and warehouse system for a trading company: receipt and issue vouchers, ledger-based stock balances, role privileges, and PDF reports printed from templates the customer designs. | `inventory` `asp.net-core` `sql-server` `next.js` | [EN](emt-cloud/README.md) · [AR](emt-cloud/README.ar.md) |
| [**Ccost**](ccost/README.md) *(consulting)* | Saudi financial-statements and accounting-services platform on iOS, Android, web and an admin. My role: code audit, AWS hosting, the CI/CD pipeline, a staging environment and release management. | `devops` `aws` `ci-cd` `laravel` | [EN](ccost/README.md) · [AR](ccost/README.ar.md) |

### What every case study includes
- **Architecture diagrams:** system, network and deployment, the key state machine, and one hard flow end to end.
- **A decision table:** each decision with what it was chosen over, why, and the trade-off accepted.
- **Real screens** from staging or demo environments, with no real customer data.
- **Numbers counted from the code** (endpoints, models, tests, screens), never estimated.

Want a walkthrough of any of them? **[HazemSalama108@gmail.com](mailto:HazemSalama108@gmail.com)**

---

<div dir="rtl">

# دراسات حالة — حازم سلامة

أنظمة حقيقية صممتها وبنيتها، أغلبها للسوق السعودي. **الشيفرة ملك لعملائي وليست منشورة.** كل دراسة تشرح المشكلة والمعمارية بالمخططات والقرارات خلفها وشاشات حقيقية، بالعربية والإنجليزية.

**محرك قصة:** محرك العمليات خلف خمس علامات سعودية للتجارة الإلكترونية. طلبات سلة تدخل BigQuery، ومنها إلى Zoho Books وتقسيم شحنات OTO وحملات واتساب، وراصد وكيل ذكي داخل ClickUp يجيب كل فريق من البيانات نفسها. [اقرأ بالعربية](qusah-engine/README.ar.md)

**سندلي:** منصة خدمات عند الطلب. تطبيق للعميل وتطبيق للمنشأة ولوحة إدارة وموقع على خادم واحد. يُحجز المبلغ عند قبول العرض ويُلتقط عند اكتمال الخدمة، مع مكالمات داخل التطبيق، والعربية أولاً، والاستضافة في الرياض. [اقرأ بالعربية](sandlee/README.ar.md)

**موازنة:** نظام ERP ونقاط بيع سحابي متعدد المنشآت. مبيعات ومشتريات ومخزون وقيود مزدوجة، وفوترة إلكترونية للمرحلة الثانية من هيئة الزكاة بسلسلة تجزئة لكل منشأة، واشتراكات، ومساعد ذكي بالعربية. [اقرأ بالعربية](mowazana/README.ar.md)

**مُعان:** نظام للتمويل بالتقسيط والتحصيل. العقد يولّد جدول أقساطه وثلاثة مستندات عربية، والدفعات تُقيَّد في معاملات مقفلة، ورصيد الخزينة يُجمع من دفتر الحركة. [اقرأ بالعربية](mo3an/README.ar.md)

**EMT Cloud:** نظام مخزون ومستودعات لشركة تجارية. سندات استلام وصرف، وأرصدة تُحسب من دفتر الحركات، وصلاحيات للأدوار، وتقارير PDF بقوالب يصممها العميل. [اقرأ بالعربية](emt-cloud/README.ar.md)

**Ccost (استشارة):** منصة سعودية لإعداد القوائم المالية والخدمات المحاسبية على iOS وAndroid والويب ولوحة إدارة. دوري: تدقيق الشيفرة، والاستضافة على AWS، ومسار النشر الآلي، وبيئة التجربة، وإدارة الإصدارات. [اقرأ بالعربية](ccost/README.ar.md)

</div>
