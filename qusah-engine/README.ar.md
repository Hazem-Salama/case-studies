<p align="center"><img src="assets/banner-ar.jpg" alt="محرك قصة: محرك واحد لكل العمليات" width="100%"></p>

<p align="center">
  <a href="README.md">English</a> · <b>العربية</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/TypeScript-5.6-15183a?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Node.js-20%20%C2%B7%20Express-15183a?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js">
  <img src="https://img.shields.io/badge/BigQuery-3%20regions-15183a?style=flat-square&logo=googlebigquery&logoColor=white" alt="BigQuery">
  <img src="https://img.shields.io/badge/Render-web%20%C2%B7%20cron-15183a?style=flat-square&logo=render&logoColor=white" alt="Render">
  <img src="https://img.shields.io/badge/Claude-Haiku%20%C2%B7%20Sonnet%20%C2%B7%20Opus-15183a?style=flat-square&logo=anthropic&logoColor=white" alt="Claude">
  <img src="https://img.shields.io/badge/Python-LightGBM-15183a?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Vitest-506%20tests-15183a?style=flat-square&logo=vitest&logoColor=white" alt="Vitest">
</p>

<div dir="rtl">

# محرك قصة (Qusah Engine): محرك العمليات خلف خمس علامات تجارية سعودية للتجارة الإلكترونية

**محرك واحد لكل العمليات.** تدير مجموعة قصة خمسة متاجر على منصة سلة: قصة ولطافة وبريق وفيرزاسكا ونسمات. كل طلب وسلة وشحنة وفاتورة وريال إعلاني ورسالة واتساب يمر عبر خدمة واحدة هي محرك قصة. يسجّل المحرك البيانات في BigQuery، ويقيّد الحسابات في Zoho Books، ويقسّم الشحنات في OTO، ويرسل حملات واتساب. ويشغّل أيضاً راصد، وهو زميل بالذكاء الاصطناعي يجيب كل فريق داخل ClickUp من أرقام الشركة نفسها.

منصة داخلية · العربية أولاً · لفرق المالية والشحن والتسويق والعلامات التجارية والإدارة · **دوري: قائد الفريق الهندسي. صممت المحرك وكتبته، من أول مزامنة مع سلة في فبراير 2026 حتى الوكيل الذكي المبني فوقه.**

> **الشيفرة ملك للشركة وليست منشورة.** يسعدني شرح المعمارية أو نموذج البيانات أو أي قرار مما يلي:
> **[HazemSalama108@gmail.com](mailto:HazemSalama108@gmail.com)** · [LinkedIn](https://linkedin.com/in/hazem-salama-290310310) · [hazemsalama.dev](https://hazemsalama.dev)

</div>

<p align="center"><img src="assets/engine-map-ar.jpg" alt="محرك قصة في المركز وتتفرع منه: الاستيعاب، وZoho Books، وشحن OTO، وحملات واتساب، وراصد، وخدمات واجهة المتجر" width="100%"></p>
<p align="center"><sub>المحرك وفروعه. كل الفروع تقرأ وتكتب في جداول BigQuery نفسها، وتشترك في تسجيل دخول واحد ونموذج صلاحيات واحد وسجل نشاط واحد.</sub></p>

<div dir="rtl">

---

## نظرة سريعة

| | |
|---|---|
| **ما هو** | خدمة TypeScript واحدة تتفرع منها كل أنظمة التشغيل في المجموعة، ومعها خدمة Python صغيرة للتنبؤ |
| **المتاجر** | 5 متاجر على سلة، لكل متجر رموز OAuth وwebhooks ومجموعة جداول خاصة به |
| **الفروع** | استيعاب الطلبات والسلات · محاسبة سلة إلى Zoho Books · تقسيم شحنات OTO · حملات واتساب · الوكيل الذكي راصد · خدمات واجهة المتجر (عداد العبوات المباشر، والزوار الآن، واستبيان ما بعد الشراء) · متابعة السوشيال والمنافسين |
| **الحجم** | نحو 33,000 سطر TypeScript في `src/` · 126 مساراً (route) · 230 commit منذ 26 فبراير 2026 |
| **الجودة** | 506 اختبارات Vitest في 45 ملفاً. حسابات المال والتقسيم وقواعد الصلاحيات دوال خالصة لها اختباراتها |
| **البيانات** | BigQuery في ثلاث مناطق: منطقة الشرق الأوسط `me-central1` لبيانات المتاجر، و`US` لـ GA4 وتغذية الإعلانات، و`EU` لأرشيف المتجر القديم |
| **الذكاء الاصطناعي** | راصد: 33 أداة، و22 مهمة كل ساعة، وثلاث فئات من Claude تُختار لكل خطوة، ونطاق كل شخص مفروض في الشيفرة |
| **التشغيل** | Render: خدمة ويب، وخدمة Python، ومهام cron تستدعي مسارات محمية |

---

## المعمارية

### المحرك وما يتصل به

</div>

```mermaid
flowchart TB
    subgraph IN["Sources"]
      direction LR
      SOC["ScrapeCreators<br/>Instagram · TikTok"]
      METAIN["Meta WhatsApp<br/>billing analytics"]
      SALLA["Salla · 5 stores<br/>REST API + signed webhooks"]
      OTOIN["OTO<br/>orders · shipment costs"]
      ADS["Snap · TikTok · GA4<br/>Clarity · Coupler feed"]
    end

    subgraph ENGINE["Qusah Engine: Node 20 · Express · one Render web service"]
      direction LR
      ING["Ingestion<br/>orders · carts · wallet<br/>social · WA billing"]
      ZB["Zoho Books bridge<br/>orders · shipping<br/>marketing · wallet"]
      OS["OTO shipping tool<br/>split · bundles · watch"]
      RA["Rasid<br/>AI agent"]
      WA["WhatsApp campaigns<br/>audiences · approval · pacing"]
      SF["Storefront services<br/>packs · visitors · survey"]
    end

    BQ[("BigQuery: me-central1 · US · EU<br/>every branch reads and writes here")]

    subgraph OUT["Services it drives and calls"]
      direction LR
      STAPE["Stape<br/>server-side tracking"]
      ZOHO["Zoho Books"]
      OTOOUT["OTO orders"]
      PY["Forecast service<br/>Python · LightGBM"]
      CU["ClickUp<br/>chat · tasks"]
      LLM["Claude<br/>Haiku · Sonnet · Opus"]
      THIKAA["Thikaa → WhatsApp<br/>Meta template review"]
      THEME["Store themes"]
    end

    SOC --> ING
    METAIN --> ING
    SALLA --> ING
    SALLA --> ZB
    OTOIN --> ZB
    OTOIN --> OS
    ADS --> RA
    ENGINE <==> BQ
    ING --> STAPE
    ZB --> ZOHO
    OS --> OTOOUT
    RA --> PY
    RA <--> CU
    RA <--> LLM
    WA --> THIKAA
    WA -->|"names · gender"| LLM
    SF <--> THEME
```

<div dir="rtl">

**نظام واحد مقسّم إلى وحدات حول مستودع بيانات واحد.** كل فرع مجلد داخل `src/services/` له مساراته ووحدة تخزينه ووحدة منطقه الخالص. تتشارك الفروع تطبيق Express واحداً، وعميل BigQuery واحداً، وتسجيل دخول ونموذج أدوار واحداً، وواجهة واحدة. لا يستدعي فرعٌ داخلَ فرع آخر، بل يقرأ الجداول التي يكتبها الآخر. فريق العمليات نفسه يتابع المحاسبة والشحن، فكان دخول واحد وقائمة جانبية واحدة وسجل نشاط واحد أهم من نشر كل نظام وحده.

### التشغيل: ما يعمل ومتى

</div>

```mermaid
flowchart LR
    CRON["Render cron jobs<br/>POST + x-sync-secret"]
    subgraph WEB["Render web service · Express"]
      direction TB
      HTTP["126 HTTP routes<br/>pages · APIs · webhooks"]
      subgraph TIMERS["In-process timers"]
        direction TB
        T1["WhatsApp sender · every 65 s"]
        T2["OTO auto-split · every 10 min · behind a switch"]
        T3["Rasid hourly · 22 steps · one copy wins the claim"]
        T4["Rasid DM and thread polling"]
        T5["Packs counter · server-sent events"]
      end
    end
    FC["Render web service<br/>Forecast · FastAPI · Python 3.12"]
    CRON -->|"scheduledSync · every 6 h<br/>zohoSync · every 10 min<br/>abandoned carts · WA costs · social"| HTTP
    T3 -->|"forecasts, with a key"| FC
    T4 -->|"forecast questions"| FC
```

<div dir="rtl">

- **مهام cron لا تفعل إلا طلبات HTTP.** كل مسار محمي يتحقق من سرّ مشترك بمقارنة ثابتة الزمن، ويرفض الطلب إذا لم يُضبط السر. والمهام الطويلة (Zoho والسوشيال) ترفض البدء ما دامت دورة سابقة منها تعمل.
- **المؤقتات داخل العملية** للعمل الذي يحتاج ذاكرة (حلقة توقيت إرسال واتساب، والعداد المباشر) أو الذي يجب أن يرد خلال ثوانٍ (محادثة راصد).
- **قد تعمل أكثر من نسخة من الخادم** أثناء النشر أو عند التوسع. قبل كل دورة كل ساعة، تكتب كل نسخة مطالبة في BigQuery وتنتظر لحظة، ولا يكمل إلا صاحب أقدم مطالبة. هذا أوقف الرد على الرسالة نفسها ثلاث مرات.

### البيانات: ثلاث مناطق وقاعدة واحدة

</div>

```mermaid
flowchart LR
    subgraph ME["me-central1 (Doha)"]
      SA["salla_analytics<br/>orders · carts · zoho_orders · oto · wallet"]
      RS["rasid<br/>rollups · memory · usage · plans"]
      W["wa<br/>campaigns · recipients · media"]
    end
    subgraph US["US"]
      GA["GA4 export × 5"]
      CP["coupler<br/>ad spend feed"]
    end
    subgraph EU["EU"]
      LG["SallaDB<br/>legacy archive 2020–2025"]
    end
    GA -->|"read in US, aggregates written to rasid"| RS
    CP -->|"latest refresh per day"| RS
    LG -->|"old carts, aggregates only"| RS
    SA --> RS
```

<div dir="rtl">

لا يستطيع BigQuery الربط بين جداول في مناطق مختلفة، لذلك يقرأ راصد كل منطقة وحدها ولا يكتب إلا مجاميع في `rasid` بجوار جداول المتاجر. **أسماء العملاء وأرقامهم وعناوينهم تبقى في `me-central1`.** ولا تحمل هذه المجاميع تكلفة البضاعة ولا الهامش ولا الربح؛ فهذه تأتي من أداة مالية خاصة، والشيفرة هي التي تقرر من يحق له استدعاؤها.

### طلب واحد عبر Zoho Books

المخطِّط دالة خالصة: يأخذ حالة الطلب في سلة ونوع الدفع وما يوجد فعلاً في Zoho، ويعيد الخطوات الناقصة. كل خطوة آمنة التكرار، فالدورة التي تتوقف في المنتصف تكمل من أول مستند ناقص.

</div>

```mermaid
stateDiagram-v2
    [*] --> waiting: order placed
    waiting --> skipped: cancelled before anything was sent
    waiting --> ordered: sales order<br/>paid online, or COD confirmed
    ordered --> voided: cancelled before the invoice<br/>void + refund the advance
    ordered --> invoiced: invoice at the trigger status<br/>shipped (online) · delivered (COD)
    invoiced --> returned: online return<br/>credit note, refund from it
    invoiced --> manual_return: COD return<br/>credit note, bank refund by finance
    skipped --> [*]
    voided --> [*]
    returned --> [*]
    manual_return --> [*]
```

<div dir="rtl">

تحدد المالية حالة التفعيل لكل متجر من اللوحة. تعمل الحالة المختارة وكل حالة بعدها، فالطلب الذي يتخطى حالة في سلة لا يتأخر. 13 نوع خطوة و7 مراحل، وكلها مغطاة باختبارات.

### سؤال واحد إلى راصد

</div>

```mermaid
sequenceDiagram
    participant P as Team member (ClickUp)
    participant R as Rasid
    participant G as Scope guard (code)
    participant M as Claude
    participant T as Tools
    participant BQ as BigQuery
    P->>R: question, in any dialect, with files
    R->>R: claim the message (one server copy answers)
    R->>G: who is asking, which stores, which tools
    alt outside their scope
      G-->>P: fixed reply written in code
      G->>BQ: log the attempt (3 a day alerts management)
    else in scope
      R->>M: question + their memory + only their tools
      M->>T: tool calls (sales, ad_spend, forecast, sql…)
      T->>BQ: parameterised queries · SQL checked by a dry run against allowed tables
      T-->>M: numbers only
      M-->>R: answer in the asker's dialect, chart if useful
      R-->>P: reply in thread or DM
      R->>BQ: conversation, memory summary, token usage
    end
```

<div dir="rtl">

### حملة واتساب واحدة

</div>

```mermaid
stateDiagram-v2
    [*] --> draft: creator builds it<br/>template · audience · link · pace
    draft --> pending: submit
    pending --> draft: edit
    pending --> rejected: approver rejects
    rejected --> pending: submit again
    pending --> scheduled: approver approves
    scheduled --> sending: start time (system)
    sending --> pilot_done: pilot batch sent (system)
    pilot_done --> sending: approver continues
    sending --> paused: anyone who creates
    scheduled --> paused
    pilot_done --> paused
    paused --> sending: approver resumes
    sending --> sent: last recipient (system)
    sending --> canceled: approver
    sent --> [*]
    canceled --> [*]
```

<div dir="rtl">

أثناء `sending`، يسأل الخادم كل 65 ثانية دالة خالصة واحدة: كم يتسع للحملة الآن؟ داخل ساعات الإرسال، وبعد استراحة الدفعة، وتحت الحد اليومي. إن لم يتسع، تُسجَّل الحملة سبب الانتظار وموعد الاستئناف، وينتقل المرسل إلى الحملة التالية. كل انتقال في المخطط يُتحقق منه في الشيفرة حسب دور الشخص، والمنشئ لا يلغي إلا قبل الاعتماد.

---

## قرارات المعمارية

| # | القرار | بدلاً من | السبب | الثمن المقبول |
|---|---|---|---|---|
| 1 | **نظام واحد مقسّم إلى وحدات، لكل نظام فرع** | خدمة مستقلة لكل تكامل | فريق صغير، ودخول ونموذج أدوار واحد، ومستودع بيانات واحد؛ والفروع تتشارك رموز سلة وجداولها | نشر واحد يحمل كل الفروع، فتُشغَّل الاختبارات قبل كل رفع |
| 2 | **BigQuery مرجعاً لكل ما يعرفه المحرك** | قاعدة بيانات تشغيلية منفصلة | المحللون وLooker وراصد يقرؤون الجداول نفسها التي تكتبها التكاملات، ولا نسخة ثانية تحتاج مزامنة | الكتابة أبطأ وتتم بـ MERGE؛ والحالة الساخنة تبقى في الذاكرة |
| 3 | **الـ webhook يعيد قراءة الطلب كاملاً من سلة ثم يدمجه** | الثقة بجسم الـ webhook | أحياناً يصل الحدث قبل حفظ الطلب في سلة، ونسخة الـ API كاملة. يُعاد المحاولة عند 404، والفشل الأخير يعيد 500 لتعيد سلة الإرسال | طلب API لكل حدث |
| 4 | **خطوات Zoho تخططها دالة خالصة من الحالة والمستندات الموجودة** | استدعاءات لكل حدث | الأحداث تتأخر أو تتكرر أو تأتي بغير ترتيبها؛ والخطة تعتمد على الحالة الحالية فقط، فإعادة أي دورة آمنة | كل دورة تقرأ حالة Zoho للطلبات التي تحركها |
| 5 | **مفتاح تفعيل لكل متجر وتاريخ بداية، وتشغيل تجريبي قبله** | تفعيل كل المتاجر دفعة واحدة | اختبرت المالية متجراً بعد متجر؛ وتفعيل المتجر يرسل كل ما بعد تاريخ البداية فعلياً | إعدادان يجب ضبطهما لكل متجر |
| 6 | **القيود والفواتير يُعثر عليها مجدداً برقمها المرجعي** | حفظ المعرفات فقط | إعادة المحاولة بعد انقطاع لا تكرر قيد استرداد نقدي ولا فاتورة شحن | بحث واحد قبل كل إنشاء |
| 7 | **مصاريف التسويق فاتورة واحدة لكل متجر ومنصة في الفترة** | فاتورة لكل يوم | قائمة الدخل تحمل المصروف دون آلاف الأسطر، والتفصيل اليومي يبقى في BigQuery | لا يُقيَّد اليوم الجاري أبداً، بل حتى الأمس |
| 8 | **تقسيم الشحنات من قاموس قطع لكل متجر بدوال خالصة** | التقسيم بعدد المنتجات | القطعة عند المندوب طرد ملفوف لا وحدة؛ المنتجات الصغيرة تتشارك قطعة والكبيرة تأخذ عدة قطع | القاموس يحتاج عناية من فريق الشحن |
| 9 | **طلبات الأسواق الإلكترونية لا تُعدَّل في OTO** | تقسيمها مثل طلبات سلة | الجزء الذي ينشئه الـ API يفقد ربطه بالسوق ورقم الطرد | الطلبات الكبيرة منها تُشحن كما هي حتى يتيح OTO تلك الحقول |
| 10 | **توقيت إرسال واتساب تقرره دالة خالصة واحدة (المتاح، والانتظار)** | طابور لكل حملة | ساعات الإرسال واستراحة الدفعات والحد اليومي تجتمع في مكان واحد مُختبر؛ والحملة المنتظرة لا تعطل غيرها | المرسل يعيد قراءة الحملة كل دورة |
| 11 | **الوسائط الكبيرة تُخزَّن أجزاءً داخل BigQuery مع ذاكرة مؤقتة صغيرة** | مخزن ملفات منفصل | نظام تخزين واحد يُؤمَّن ويُنسخ احتياطياً؛ والطلب الواحد محدود بنحو 6 ميجا فتُقسَّم الملفات | رفع فيديو كبير يأخذ عشرات الثواني |
| 12 | **أرقام راصد تأتي من الأدوات فقط، والنموذج لا يكتب رقماً من عنده** | أن يجيب النموذج من السياق | الرقم المخترع يصبح قرار إنفاق خاطئاً | كل نوع سؤال جديد يحتاج أداة أو مسار SQL المحروس |
| 13 | **النطاق مفروض في الشيفرة برد ثابت** | أن يُطلب من النموذج احترام الأدوار | التعليمات تقبل الجدال، وقائمة الأدوات المفلترة لا تقبله. والمحاولات المتكررة تنبّه الإدارة | كل شخص جديد يحتاج تعريف نطاق قبل أن يساعده راصد |
| 14 | **الـ SQL يُفحص بتشغيل تجريبي (dry run) في BigQuery مقابل قائمة جداول مسموحة** | قائمة كلمات ممنوعة | التشغيل التجريبي يكشف كل جدول يلمسه الاستعلام فعلاً، بما فيها العروض والاستعلامات الفرعية | طلبان لكل سؤال SQL |
| 15 | **فئة نموذج لكل خطوة: Haiku للفرز، وSonnet للتنفيذ، وOpus للتخطيط والمراجعة** | نموذج واحد لكل شيء | معظم الرسائل بسيطة، والنموذج المكلف يُصرف حيث يهم الحكم. وكل استدعاء مسجل لكل شخص | ثلاثة نماذج تحتاج متابعة |
| 16 | **التنبؤ من عدة نماذج، يُقيَّم كل منها على أشهر المتجر السابقة ثم تُوزن** | نموذج تنبؤ واحد | لا يفوز نموذج واحد في كل متجر؛ والسجل السابق يحكم، والإجابة تحمل مدى وأساساً | خدمة ثانية يجب تشغيلها |
| 17 | **قفل مطالبة في BigQuery بدلاً من شرط النسخة الواحدة** | الأمل في أن نسخة واحدة تعمل | عمليات النشر تتداخل والنسخ تتوسع؛ والمطالبة تجعل المهام والردود تعمل مرة واحدة | انتظار قصير قبل كل مهمة |

---

## تفاصيل أعمق

<details>
<summary><b>الاستيعاب: خمسة متاجر في مستودع واحد</b></summary>

- **مساران.** تأتي webhooks سلة بكل تغيير خلال ثوانٍ. ومزامنة مجدولة كل ست ساعات تلتقط ما فات، وتسحب بيانات أي متجر جديد.
- **موقَّع ومعروف المصدر.** يُتحقق من توقيع كل webhook، ويُربط بمتجره برقم التاجر، ثم يُجلب الطلب أو السلة من الـ API ويُدمج بالمعرّف.
- **الرموز تبقى بعد إعادة التشغيل.** رموز كل متجر محفوظة في BigQuery. عند 401 يُجدَّد الرمز مرة واحدة، أما 401 بسبب صلاحية تطبيق ناقصة فلا، لأن رمز التجديد في سلة يُستخدم مرة واحدة.
- **التوزيع عند الباب.** الحدث نفسه يغذي عداد العبوات المباشر، ويُمرَّر إلى حاوية التتبع من جهة الخادم، ويحفظ جنس العميل من الطلب لتخاطب رسائل الحملات النساء والرجال بشكل صحيح. ولا يستطيع أي منها إفشال الـ webhook.
- **السلات المتروكة وحركات المحفظة وفوترة واتساب وأرقام السوشيال** لها جداولها ومواعيدها.
</details>

<details>
<summary><b>Zoho Books: كل طلب ومرتجع وريال في الدفاتر</b></summary>

- **الطلبات:** أمر بيع، ودفعة مقدمة، وفاتورة، ودفعة عند الاستلام، وإلغاء، وإشعار دائن، واسترداد، تُخطَّط لكل طلب وتُنفَّذ بالترتيب، مع وضع تجريبي ومفتاح تفعيل لكل متجر.
- **التعديل بعد الإنشاء:** الطلب الذي يُعدَّل في سلة بعد إنشاء أمر بيعه يُعلَّم ولا يُستبدل بصمت. ويمكن للمالية إلغاء مستندات طلب وطلب إنشائها من جديد، فيأخذ أمر البيع الجديد اللاحقة التالية لرقم الطلب.
- **المنتجات بلا SKU** توقف الطلب بسبب واضح، وبعد إضافة الـ SKU تعيد المالية إرساله من اللوحة.
- **تكاليف الشحن** تأتي من OTO لكل شحنة وتصبح فواتير مورّد لكل متجر وشركة شحن.
- **محفظة العميل (الاسترداد النقدي):** كل حركة تصبح قيداً، فيبقى رصيد حساب المحفظة صحيحاً خلال الشهر.
- **التسويات:** تُطابَق ملفات تسويات بوابات الدفع مع الطلبات وتُقيَّد على حساب المقاصة لكل بوابة.
- **اللوحة:** بطاقة لكل متجر بألوانه، وما يحتاج انتباهاً وما يجب فعله، وبحث وتصدير وإعادة محاولة، وسجل نشاط لكل إجراء باسم صاحبه.
</details>

<details>
<summary><b>OTO: شحنات يستطيع المندوب حملها</b></summary>

- **القاعدة:** الشحنة لا تزيد عن أربع قطع. القطعة طرد ملفوف واحد، فالقاموس يقول كم وحدة من الـ SKU تملأ قطعة، أو كم قطعة تأخذ الوحدة الواحدة.
- **المنتجات الصغيرة تتشارك القطع.** والمجموعات تُحسب بعدد قطع محدد، ولا تُقسَّم وحدة واحدة أو مجموعة واحدة على شحنتين.
- **الباقات تُفتح.** تصل باقة سلة إلى OTO سطراً واحداً، فيستبدلها المحرك بالعلب التي اختارها العميل قبل الشحن.
- **الأمان:** دور الشحن يرى الطلبات بلا مبالغ، والتشغيل الآلي خلف مفتاح خاص به، ومراقبة تنبّه إذا ضغط أحد المزامنة في OTO، أو أُلغي الطلب الأصلي، أو نقص جزء.
</details>

<details>
<summary><b>حملات واتساب: من الجمهور إلى الطلبات</b></summary>

- **الجمهور من مستودع البيانات:** المشترون حسب المتجر والإنفاق وعدد الطلبات وتاريخ آخر طلب والمدينة والمنتج؛ أو السلات المتروكة حسب عمرها؛ أو الاثنان معاً، صف واحد لكل رقم.
- **الاعتماد:** المنشئ يُعِد والمعتمد يعتمد؛ وبعد الاعتماد لا يستأنف أو يلغي إلا المعتمد، بينما يستطيع المنشئ الإيقاف المؤقت.
- **روابط تقيس:** كل رسالة تحمل رابطاً قصيراً يحوّل إلى صفحة المتجر مع `utm_campaign=YYYYMMDD-name`، فيربط GA4 الزيارة والطلب بالحملة.
- **التوقيت:** ساعات إرسال يحددها المسؤول، ودفعات بينها استراحة، وحد يومي لكل حملة. والحملة المتوقفة أو المنتظرة تُظهر موعد استئنافها.
- **الأسماء:** نموذج يحوّل الأسماء اللاتينية والمختلطة إلى ما يكتبه العميل بالعربية. والأسماء التي لا يقرؤها تنتظر في صفحة مراجعة، والتصحيح يسري على كل حملة لم تُرسل بعد.
- **القوالب:** قوالب نص وصورة وفيديو وكاروسيل تُنشأ من اللوحة وتُرسل إلى Meta للمراجعة.
</details>

<details>
<summary><b>راصد: زميل ذكي لا يتكلم إلا من البيانات</b></summary>

- **أين يعيش:** حسابه الخاص في ClickUp. يراسله الناس مباشرة أو يذكرونه في سلاسل القنوات، ويجيب بلهجة السائل نفسه.
- **ما يستطيع فعله (33 أداة):**
  - المبيعات والإنفاق الإعلاني وأداء الإعلانات وتشبعها
  - التنبؤ والإنفاق اللازم لتحقيق هدف
  - متابعة وتيرة الميزانية، وخطط تسويق بسلسلة اعتماد، وأهداف سنوية يناقشها بالتاريخ
  - موجزات حملات تفتح مهام ClickUp لكل فريق، مجدولة بالعكس من تاريخ الإطلاق
  - توصيات مع تذكير بعد 24 ساعة، وتصعيد بعد 48 ساعة، وقياس النتيجة بعد 14 يوماً
- **ما يفعله من نفسه (22 خطوة كل ساعة):**
  - تنبيهات الإنفاق وفحص البيانات بعد كل إعادة بناء
  - ملخص صباحي لكل علامة، وتقارير أسبوعية للعلامات والإعلانات
  - مراجعة أسبوعية للمهام المتأخرة وبلا مسؤول لكل مدير
  - مزامنة المنافسين والتقييمات
- **الحواجز:**
  - نطاق كل شخص (المتاجر والأدوات والمالية) محدد في الشيفرة
  - المالية في الرسائل الخاصة فقط، ولأدوار محددة فقط
  - مفتاح تشغيل لكل شخص
  - كل استدعاء للنموذج مسجل لكل شخص بنموذجه ورموزه، وهو السجل الذي يُقاس عليه سقف التكلفة الشهري
- **الذاكرة:** ملخص متجدد لكل شخص وآخر محادثاته، فالموضوع الذي يُستأنف بعد أيام يكمل من حيث توقف. والمالية لا تدخل الملخص أبداً.
</details>

<details>
<summary><b>خدمات واجهة المتجر</b></summary>

- **عداد العبوات المباشر:** تعرض واجهة المتجر العبوات المباعة أثناء الحملة. يُعاد الحساب الكامل على فترات متباعدة، وتُبقيه أحداث الـ webhook حياً بينها، وتشترك الصفحات عبر server-sent events.
- **الزوار الآن:** ترسل الصفحات نبضة، والعدد هو الزوار المختلفون داخل النافذة، ويُحفظ في الذاكرة عمداً لأنه يكفي أن يكون صحيحاً لآخر دقائق.
- **استبيان ما بعد الشراء:** ترسل صفحة الشكر تقييماً لكل طلب، يُدمج بالمتجر والطلب، ويُقرأ بجوار الطلب الذي يخصه.
</details>

---

## ما توليته

- **المعمارية:** النظام المقسّم إلى وحدات، ونموذج البيانات القائم على المستودع، وتقسيم المناطق، وبيئة التشغيل.
- **التكاملات:** سلة (OAuth وwebhooks والمزامنة)، وZoho Books (الطلبات والشحن والتسويق والمحفظة والتسويات)، وOTO، وMeta وثكاء لواتساب، وClickUp، وSnap، وTikTok، وGA4، وClarity، وStape.
- **راصد:** الوكيل وأدواته ونطاقاته وذاكرته ومهامه الدورية وتوجيه النماذج وخدمة التنبؤ بـ Python.
- **الواجهات:** لوحات المالية والشحن والحملات، العربية أولاً، على واجهة مشتركة بتسجيل دخول بالاسم وسجل نشاط.
- **الجودة والتشغيل:** 506 اختبارات، وخدمات Render ومهام cron، وفحوص مباشرة على بيانات المتاجر الحقيقية قبل كل تفعيل.

</div>

---

<p align="center" dir="rtl"><b>تريد النسخة الأعمق: مخطِّط Zoho، أو قاموس التقسيم، أو كيف يقرر راصد ما يراه كل شخص؟</b><br>
<a href="mailto:HazemSalama108@gmail.com">HazemSalama108@gmail.com</a> · <a href="https://linkedin.com/in/hazem-salama-290310310">LinkedIn</a> · <a href="https://hazemsalama.dev">hazemsalama.dev</a></p>
