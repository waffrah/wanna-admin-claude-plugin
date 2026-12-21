# wanna-admin — Claude plugin for WANNA admins

> **للموظفين فقط / Staff only.** المستودع عام، لكن الإضافة تعمل لحسابات إدارة WANNA فقط:
> الخادم يرفض تسجيل الدخول لغير الموظفين. / The repository is public, but only WANNA admin
> accounts can sign in.

[العربية](#العربية) · [English](#english)

---

## العربية

إضافة (plugin) لـ Claude Code تربط Claude بخادم MCP الخاص بإدارة منصة **WANNA** لخدمات السيارات
([wannasa.com](https://www.wannasa.com))، وتضيف مهارة `wanna-admin-ops` للعمليات الإدارية: مؤشرات
الأداء، الطلبات والعروض، طابور الدعم والمحادثات، الكتالوج والمحتوى والإشعارات، الإعدادات والسجلات،
المدفوعات والاسترداد والسحب والمحافظ وضريبة القيمة المضافة ومزوّدي الدفع، العروض التلقائية، مقدّمو
الخدمة الخارجيون، حسابات الوكيل (proxy)، مقدّمو الخدمة الإداريون، واتساب، مفاتيح الميزات، وإدارة
الموظفين.

- **خادم MCP:** `https://api-prod.wannasa.com/mcp/admin`
- **مَن يستخدمها:** موظفو WANNA فقط (حسابات `MODERATOR` و `SUPER_ADMIN`).
- **تكافؤ مع لوحة التحكم (٥٢ أداة، ٢١ منطقة):** كل ما تفعله لوحة التحكم متاح تقريبًا، عدا رفع الملفات
  (multipart) وإنشاء حسابات الإدارة وبعض المسارات متعددة الخطوات، فهذه من لوحة التحكم فقط.
- **الصلاحيات:** كل أداة تعمل بدور المشرف وصلاحياته الحالية، ضمن الأذونات التي تمنحها عند الربط —
  لا أكثر. انظر جدول الأذونات أدناه.
- **كل أداة تؤدي نوعًا واحدًا من العمل:** قراءة أو إنشاء أو تعديل، ولا تحذف أي أداة عادية شيئًا.
- **الإجراءات الحساسة على خطوتين:** أداة طلب حسب نوع الإجراء (`admin_request_delete` للحذف،
  و`admin_request_update` للحظر والعروض والإعدادات والموظفين ومفاتيح الميزات والمال،
  و`admin_request_broadcast` للرسائل الجماعية، و`admin_request_send` لإرسال رسالة واحدة نيابةً عن
  المنصة) تعرض معاينة ورقم تأكيد (`confirmationId`، صالح ٥ دقائق ولمرة واحدة)، ثم
  `admin_confirm_action` ينفّذ بعد موافقتك الصريحة. المهارة تمنع Claude من التنفيذ دون موافقتك،
  وتمنع تنفيذ عدة إجراءات حساسة دفعة واحدة.
- **المال مسموح للمشرف، وبخطوتين دائمًا:** اعتماد الاسترداد أو رفضه، علامة «تم الاسترداد خارج
  المنصة»، اعتماد السحب أو معالجته أو رفضه (فردي وجماعي)، تعديل المحفظة، حذف قيود المحفظة، تعديل
  الضريبة، وإعدادات مزوّدي الدفع. كلها: `admin_request_update` / `admin_request_delete` ← معاينة
  (المبلغ والعملة والشخص) ← موافقتك الصريحة ← `admin_confirm_action`. إجراء مالي واحد في كل مرة.
- **أخطاء المال نهائية:** إن فشل إجراء مالي فلن يعيد Claude المحاولة تلقائيًا؛ تحقق من
  لوحة التحكم قبل أي محاولة جديدة، فقد يكون الطلب وصل إلى بوابة الدفع.
- **إرسال الرسائل على خطوتين:** رسائل واتساب (نص، قوالب، بث لطلب) ورسائل حساب الوكيل والإشعارات
  الجماعية تُعرض بنصّها ومستلمها قبل الإرسال، ولا يمكن سحبها بعد إرسالها. مفاتيح الميزات وتغييرات
  الموظفين للمشرف العام (`SUPER_ADMIN`) فقط، ولا يمكن لأي موظف تغيير دوره بنفسه
  (`CANNOT_CHANGE_OWN_ROLE`).
- **واتساب عبر Claude للمشرف العام فقط عند الإرسال:** كل إرسال أو بث واتساب (نص، قوالب، تذكير
  العروض، رسالة الاختبار، بث الطلبات) وقائمة استثناء المزوّدين تتطلب `SUPER_ADMIN`، وهذا أشد من لوحة
  التحكم التي لا تزال تتيح للمشرف (`MODERATOR`) الإرسال منها. القراءة وتعليم المحادثة كمقروءة وحذفها
  متاحة لأي موظف.
- **إضافة مقدّم خدمة إداري على خطوتين:** الإجراء `admin_provider_create` عبر `admin_request_update`؛
  تتحقق المعاينة أن المستخدم موجود وغير محظور، وأن مقدم الخدمة معتمد.
- **إضافة مقدّم خدمة خارجي أو تعديله على خطوتين:** الإجراءان `external_provider_create` و
  `external_provider_update` عبر `admin_request_update`؛ تذكر المعاينة أثر ذلك على بث واتساب للطلبات
  الجديدة (يبدأ الاستلام، أو يتوقف، أو ينتقل إلى الهاتف الجديد).
- **الاسترداد:** يُرفض اعتماده بالرمز `NO_COMPLETED_PAYMENT` ما لم تكن الدفعة مكتملة، ويُرفض طلب
  استرداد ثانٍ مفتوح لنفس الطلب بالرمز `REFUND_ALREADY_PENDING`.
- **البث للجميع (`notification_broadcast`) للإنتاج فقط:** يُرفض بالرمز `TOPIC_BROADCAST_DISABLED` خارج
  الإنتاج؛ أما الإرسال الجماعي لمعرّفات مستخدمين (`notification_bulk_send`) فلا يتأثر.
- **العمليات الجماعية** تنفّذ بالضبط المجموعة التي عُرضت في المعاينة، وتُرفض كاملة إن تغيّر شيء
  بعدها (`CONFIRMATION_STATE_CHANGED`).
- **بيانات العملاء كاملة:** قد تتضمن الردود الهاتف والبريد والهوية الوطنية والبيانات البنكية
  كما في لوحة التحكم. تُعامَل كبيانات حساسة: يعرض Claude ما طلبته فقط ولا يضعها في الإشعارات أو
  الرسائل.
- **التصدير:** يعيد ملف CSV نصيًا بحد أقصى ٢٥٦ كيلوبايت.
- **كل استدعاء مُسجَّل** في سجل التدقيق ويظهر في لوحة التحكم.
- **إنشاء الحسابات من لوحة التحكم فقط:** إنشاء مستخدم أو حساب إداري غير متاح عبر Claude.

#### الأذونات حسب المنطقة

عند الربط تختار أذونات كل منطقة. الصلاحية الفعلية = الأذونات الممنوحة ∩ دورك وصلاحياتك الحالية.
إن ردّت أداة بـ `missing scope X` فأعد الربط (`/mcp` ← `wanna-admin` ← Authenticate) وامنح الإذن `X`.

| المنطقة | الأذونات | تغطي |
|---|---|---|
| analytics | `admin.analytics:read` | مؤشرات الطلبات والمستخدمين والمدفوعات والدعم والمحفظة |
| users | `admin.users:read` · `:write` | العملاء ومقدمو الخدمة، الحظر والحذف |
| orders | `admin.orders:read` · `:write` | الطلبات والبلاغات والتصدير |
| offers | `admin.offers:read` · `:write` | العروض وقبولها ورفضها |
| payments | `admin.payments:read` · `:write` | المدفوعات والاسترداد (الكتابة مالية) |
| wallet | `admin.wallet:read` · `:write` | المحافظ والسحب (الكتابة مالية) |
| catalog | `admin.catalog:read` · `:write` | الخدمات وماركات السيارات |
| content | `admin.content:read` · `:write` | السلايدر والأقسام |
| notifications | `admin.notifications:read` · `:write` | الإشعارات والبث وسجل التسليم |
| support | `admin.support:read` · `:write` | التذاكر والمحادثات |
| reviews | `admin.reviews:read` · `:write` | التقييمات |
| settings | `admin.settings:read` · `:write` | الضريبة (مالية) وساعات العمل |
| logs | `admin.logs:read` | سجل الطلبات ونشاط الذكاء الاصطناعي وسجل استدعاءات النماذج |
| staff | `admin.staff:read` · `:write` | الأدوار والصلاحيات وربط التطبيقات الذكية (`SUPER_ADMIN` فقط) |
| automated_offers | `admin.automated_offers:read` · `:write` | محرك العروض التلقائية |
| external_providers | `admin.external_providers:read` · `:write` | مقدّمو الخدمة الخارجيون واستيرادهم |
| proxy_accounts | `admin.proxy_accounts:read` · `:write` | حسابات الوكيل ومحادثاتها |
| admin_providers | `admin.admin_providers:read` · `:write` | مقدّمو الخدمة الإداريون |
| whatsapp | `admin.whatsapp:read` · `:write` | صندوق واتساب والإرسال (الإرسال للمشرف العام `SUPER_ADMIN` فقط) |
| feature_toggles | `admin.feature_toggles:read` · `:write` | مفاتيح الميزات (`SUPER_ADMIN` فقط) |
| payment_providers | `admin.payment_providers:read` · `:write` | إعدادات مزوّدي الدفع (الكتابة مالية) |
| الإجراءات الحساسة | `admin:sensitive` | أي إجراء على خطوتين (حذف، حظر، بث، إرسال، مال، موظفون) |

الإجراء المالي يحتاج إذن الكتابة الخاص بمنطقته **ممنوحًا بالاسم**، مع `admin:sensitive`.

> الأمان لا يعتمد على هذا المستودع: الخادم يتحقق من نوع الحساب والدور والصلاحيات الحالية في كل
> استدعاء.

### ١. الوصول إلى الإضافة

المستودع عام ولا يحتاج إلى حساب GitHub خاص. التحديث التلقائي معطّل افتراضياً لهذا السوق. فعّله من
`/plugin` ← **Marketplaces** ← `wanna-admin` ← auto-update، أو حدّث يدوياً بـ
`/plugin marketplace update wanna-admin`. تسجيل الدخول إلى الخادم يقتصر على حسابات الإدارة.

### ٢. التثبيت في Claude Code

داخل Claude Code نفّذ:

```text
/plugin marketplace add waffrah/wanna-admin-claude-plugin
/plugin install wanna-admin@wanna-admin
```

في الجلسة، يفتح أمر التثبيت لوحة `/plugin` على صفحة الإضافة؛ أكّد التثبيت منها. من الطرفية:

```bash
claude plugin marketplace add waffrah/wanna-admin-claude-plugin
```

```bash
claude plugin install wanna-admin@wanna-admin
```

ثم سجّل الدخول:

1. نفّذ `/mcp` واختر الخادم `wanna-admin` ثم **Authenticate**.
2. يفتح المتصفح صفحة الموافقة في **لوحة تحكم WANNA**: `https://admin-prod.wannasa.com/oauth/consent`.
   سجّل الدخول بحساب الإدارة.
3. راجع الأذونات التي سيرثها Claude، ثم اضغط **موافقة**.
4. عُد إلى Claude Code واكتب مثلاً: «صباح الخير، أعطني ملخص اليوم».

### ٣. claude.ai وتطبيق سطح المكتب والجوال

افتح `claude.ai/customize/connectors` ← أضف موصلاً مخصصاً (custom connector) ← الصق الرابط:

```text
https://api-prod.wannasa.com/mcp/admin
```

ثم **Connect** وأكمل تسجيل الدخول والموافقة في لوحة التحكم (`https://admin-prod.wannasa.com/oauth/consent`).
في خطط Team/Enterprise يضيف مالك المؤسسة (Owner) الموصل من **Organization settings ← Connectors**.
هذا الموصل خاص بالإدارة ولا يُنشر في أي دليل عام. المهارة `wanna-admin-ops` متاحة في Claude Code عبر
هذه الإضافة فقط.

### ٤. مدة صلاحية الجلسة

- رمز الوصول: **١٥ دقيقة** · رمز التحديث: **٧ أيام** (يتجدد تلقائياً عند الاستخدام).
- بعد ٧ أيام دون استخدام، أو بعد إلغاء الوصول أو تغيير كلمة المرور، نفّذ `/mcp` ← Authenticate
  من جديد.

### ٥. مراقبة النشاط وإلغاء الوصول (لوحة التحكم)

- **نشاط الذكاء الاصطناعي (AI activity):** كل استدعاء أداة — المنفّذ، الأداة، الهدف، النتيجة،
  الوقت.
- **التطبيقات الذكية المتصلة (Connected AI apps):** اعرض اتصالاتك وألغِ أياً منها فوراً.
  `SUPER_ADMIN` يرى اتصالات جميع المشرفين ويستطيع إلغاءها.

---

## English

A Claude Code plugin that connects Claude to the WANNA **admin MCP server** (WANNA car-services
marketplace, [wannasa.com](https://www.wannasa.com)) and adds the `wanna-admin-ops` skill for
operations: KPIs, orders and offers, the support queue and chats, catalog, content and
notifications, settings and logs, payments, refunds, withdrawals, wallets, VAT and payment
providers, the automated-offer engine, external providers, proxy accounts, admin providers,
WhatsApp, feature toggles, and staff management.

- **MCP server:** `https://api-prod.wannasa.com/mcp/admin`
- **Who:** WANNA staff only (`MODERATOR`, `SUPER_ADMIN` accounts).
- **Dashboard parity (52 tools, 21 areas):** nearly everything the dashboard does is available,
  except multipart file uploads, admin account creation and a few multi-step flows, which stay
  dashboard-only.
- **Permissions:** every tool runs with the signed-in admin's live role and privileges, within
  the permissions you grant at connect time. Never more. See the table below.
- **Each tool does one kind of thing:** it reads, creates or updates; no plain tool deletes.
- **Sensitive actions are two-step:** a request tool per kind (`admin_request_delete` for
  deletions, `admin_request_update` for blocks, offers, settings, staff, feature toggles and
  money, `admin_request_broadcast` for messages to many recipients, `admin_request_send` for one
  message sent on the platform's behalf) returns a preview and a `confirmationId` (valid
  5 minutes, single use); `admin_confirm_action` executes it after your explicit approval. The
  skill forbids Claude from confirming without your approval and from batching sensitive
  actions.
- **Money actions are allowed for admins, always two-step:** refund approve / reject, the
  "refunded outside the platform" mark on a payment, withdrawal approve / process / reject
  (single and bulk), wallet adjustment, wallet ledger deletion, VAT updates and payment provider
  settings. Each goes `admin_request_update` / `admin_request_delete` → preview (amount,
  currency, person) → your explicit yes → `admin_confirm_action`. One money action at a time.
- **Money errors are final:** if a money action errors, Claude does not retry it. Check the
  dashboard before trying again: the request may already have reached the payment gateway.
- **Messages are two-step too:** WhatsApp texts and templates, proxy-account chat messages and
  bulk notifications show the exact text and recipient before sending, and cannot be recalled
  once sent. Feature toggles and staff changes are `SUPER_ADMIN` only, and nobody can change
  their own role (`CANNOT_CHANGE_OWN_ROLE`).
- **WhatsApp sends are `SUPER_ADMIN` only through Claude:** every WhatsApp send or broadcast
  (text, templates, offers reminder, test message, order broadcasts) and the provider exclusion
  list need `SUPER_ADMIN`. This is stricter than the dashboard, where a `MODERATOR` can still send.
  Reading, marking a conversation read and deleting one stay open to any staff member.
- **Adding an admin provider is two-step:** the action `admin_provider_create` via
  `admin_request_update`; the preview checks that the user exists, is not blocked and, if a provider, is approved.
- **Adding or editing an external provider is two-step:** the actions `external_provider_create`
  and `external_provider_update` via `admin_request_update`; the preview states the effect on the
  WhatsApp new-order broadcast (starts receiving, stops receiving, or moves to the new phone).
- **Refunds:** approval is refused with `NO_COMPLETED_PAYMENT` unless the payment is COMPLETED,
  and a second open refund request for the same order is refused with `REFUND_ALREADY_PENDING`.
- **Topic broadcasts are production only:** `notification_broadcast` (to `CLIENT`, `PROVIDER` or
  `ALL`) is refused with `TOPIC_BROADCAST_DISABLED` outside production; `notification_bulk_send`
  (a list of user ids) is not affected.
- **Bulk confirmations** run exactly the previewed set and are refused entirely if anything
  changed since (`CONFIRMATION_STATE_CHANGED`).
- **Full customer data is visible:** responses can include phone, email, national ID and bank
  details, as in the dashboard. Treat it as sensitive: Claude shows only what you asked for and
  never puts it in notifications or messages.
- **Exports** return CSV as text, up to 256 KB.
- **Every call is audited** and visible in the dashboard.
- **Accounts are created in the dashboard only:** creating a user or an admin account is not
  available through Claude.

#### Permissions by area

At connect time you grant permissions per area. Effective access = granted permissions ∩ your
live role and privileges. If a tool answers `missing scope X`, reconnect (`/mcp` →
`wanna-admin` → Authenticate) and grant `X`.

| Area | Permissions | Covers |
|---|---|---|
| analytics | `admin.analytics:read` | order, user, payment, support and wallet KPIs |
| users | `admin.users:read` · `:write` | clients and providers, blocking, deletion |
| orders | `admin.orders:read` · `:write` | orders, reports, CSV export |
| offers | `admin.offers:read` · `:write` | offers, accept, reject |
| payments | `admin.payments:read` · `:write` | payments and refunds (writes are money) |
| wallet | `admin.wallet:read` · `:write` | wallets and withdrawals (writes are money) |
| catalog | `admin.catalog:read` · `:write` | services and car makes |
| content | `admin.content:read` · `:write` | sliders and sections |
| notifications | `admin.notifications:read` · `:write` | notifications, broadcasts, delivery log |
| support | `admin.support:read` · `:write` | tickets and chats |
| reviews | `admin.reviews:read` · `:write` | reviews |
| settings | `admin.settings:read` · `:write` | VAT (money) and working hours |
| logs | `admin.logs:read` | request log, AI activity and AI model call log |
| staff | `admin.staff:read` · `:write` | roles, privileges, admins' AI connections (`SUPER_ADMIN` only) |
| automated_offers | `admin.automated_offers:read` · `:write` | the automated-offer engine |
| external_providers | `admin.external_providers:read` · `:write` | external providers and their import |
| proxy_accounts | `admin.proxy_accounts:read` · `:write` | proxy accounts and their chats |
| admin_providers | `admin.admin_providers:read` · `:write` | admin providers |
| whatsapp | `admin.whatsapp:read` · `:write` | the WhatsApp inbox and sends (sends are `SUPER_ADMIN` only) |
| feature_toggles | `admin.feature_toggles:read` · `:write` | feature toggles (`SUPER_ADMIN` only) |
| payment_providers | `admin.payment_providers:read` · `:write` | payment provider settings (writes are money) |
| sensitive actions | `admin:sensitive` | any two-step action (delete, block, broadcast, send, money, staff) |

A money action needs its area's `write` permission **granted by name**, plus `admin:sensitive`.

> Security does not depend on this repo: the server checks account type, role and live
> privileges on every call.

### 1. Access

The repository is public: no GitHub account setup is needed. Auto-update is off by default for
this marketplace. Turn it on in `/plugin` → **Marketplaces** → `wanna-admin` → auto-update, or
update manually with `/plugin marketplace update wanna-admin`. Sign-in to the server is limited
to admin accounts.

### 2. Install in Claude Code

Inside Claude Code:

```text
/plugin marketplace add waffrah/wanna-admin-claude-plugin
/plugin install wanna-admin@wanna-admin
```

In a session, the install command opens the `/plugin` panel on the plugin's page; confirm the
install there. From a shell:

```bash
claude plugin marketplace add waffrah/wanna-admin-claude-plugin
```

```bash
claude plugin install wanna-admin@wanna-admin
```

Then sign in:

1. Run `/mcp`, pick `wanna-admin`, choose **Authenticate**.
2. Your browser opens the consent page on the **WANNA dashboard**:
   `https://admin-prod.wannasa.com/oauth/consent`. Sign in with your admin account.
3. Review the permissions Claude will inherit, then click **Approve**.
4. Back in Claude Code, try: "Good morning — give me today's briefing."

### 3. claude.ai, Desktop and mobile

Open `claude.ai/customize/connectors` → add a custom connector → paste:

```text
https://api-prod.wannasa.com/mcp/admin
```

Click **Connect** and finish sign-in + consent on the dashboard
(`https://admin-prod.wannasa.com/oauth/consent`). On Team/Enterprise plans an Owner adds it under
**Organization settings → Connectors**. This connector is admin-only and is never listed in any
public directory. The `wanna-admin-ops` skill ships with this Claude Code plugin only.

### 4. Token lifetime

- Access token: **15 minutes** · refresh token: **7 days** (rotated on use).
- After 7 idle days, a revoke, or a password change, run `/mcp` → Authenticate again.

### 5. Monitor activity and revoke access (dashboard)

- **AI activity:** every tool call — actor, tool, target, outcome, timestamp.
- **Connected AI apps:** see your connections and revoke any of them instantly.
  `SUPER_ADMIN` sees and can revoke every admin's AI connections.

---

## Maintainers

Validate before every release (Claude Code ≥ 2.1.281):

```bash
claude plugin validate . && claude plugin validate plugins/wanna-admin --strict --profile directory
```

Bump `version` in both `plugins/wanna-admin/.claude-plugin/plugin.json` and the marketplace
entry when you change the plugin, or users will not receive the update.

## Repository layout

```text
wanna-admin-claude-plugin/
├── .claude-plugin/marketplace.json        # marketplace "wanna-admin"
├── .claude-plugin/icon.png
├── plugins/wanna-admin/
│   ├── .claude-plugin/plugin.json
│   ├── .claude-plugin/icon.png
│   ├── .mcp.json                          # wanna-admin → https://api-prod.wannasa.com/mcp/admin
│   ├── README.md                          # short summary (ar + en)
│   └── skills/wanna-admin-ops/SKILL.md
└── README.md
```

## What this plugin runs, sends and fetches / ماذا تشغّل الإضافة وماذا ترسل

- **Who can use it:** only WANNA staff (MODERATOR / SUPER_ADMIN). Anyone can install it, but sign-in is refused for non-staff accounts.
- **Runs:** nothing locally. No scripts, hooks or binaries; only a skill (Markdown) and one remote MCP server entry.
- **Connects to:** `https://api-prod.wannasa.com/mcp/admin` only. Sign-in is OAuth 2.1 on the admin dashboard; the plugin never sees your password.
- **Sends:** the tool arguments Claude chooses (ids, filters, amounts for a money action you confirmed, the text of a reply, notification or WhatsApp message you asked it to send).
- **Receives:** dashboard data limited to your own privileges and granted permissions. **Full customer data may be returned**: phone, email, national ID and bank details, as the dashboard shows them (never passwords, tokens or one-time codes). Exports return CSV text up to 256 KB. Treat everything returned as sensitive.
- **Can change money, only in two steps:** refunds, withdrawals, wallet adjustments, ledger deletions, VAT and payment provider settings, each after a preview and your explicit yes.
- **Can send messages, only in two steps:** WhatsApp messages (`SUPER_ADMIN` only), proxy-account chat messages and bulk notifications, each after a preview of the exact text and recipient.
- **Stores:** nothing in the plugin. Claude Code keeps the OAuth token (15-minute access) in your system credential store. The server logs every call in the dashboard's AI activity page (180 days). A super admin can revoke any admin's access.

- **من يستخدمها:** موظفو WANNA فقط (مشرف / مشرف عام). يمكن لأي شخص تثبيتها، لكن تسجيل الدخول مرفوض لغير الموظفين.
- **التشغيل:** لا شيء على جهازك؛ مهارة (Markdown) وخادم MCP بعيد واحد فقط.
- **الاتصال:** فقط بـ `https://api-prod.wannasa.com/mcp/admin` عبر OAuth 2.1 على لوحة التحكم، ولا ترى الإضافة كلمة مرورك.
- **ما يُرسَل:** مدخلات الأدوات التي يختارها Claude (أرقام، فلاتر، مبالغ إجراء مالي أكّدته، نص رد أو إشعار أو رسالة واتساب طلبت إرسالها).
- **ما يُستقبَل:** بيانات لوحة التحكم ضمن صلاحياتك والأذونات الممنوحة. **قد تُعاد بيانات العملاء كاملة**: الهاتف والبريد والهوية الوطنية والبيانات البنكية كما تعرضها لوحة التحكم (دون كلمات المرور أو الرموز). التصدير يعيد نص CSV حتى ٢٥٦ كيلوبايت. تعامل مع كل ما يُعاد كبيانات حساسة.
- **قد تغيّر المال، بخطوتين فقط:** الاسترداد والسحب وتعديل المحفظة وحذف قيودها والضريبة وإعدادات مزوّدي الدفع، كلٌّ بعد معاينة وموافقتك الصريحة.
- **قد ترسل رسائل، بخطوتين فقط:** رسائل واتساب (للمشرف العام فقط) ورسائل حساب الوكيل والإشعارات الجماعية، كلٌّ بعد معاينة النص والمستلم بدقة.
- **ما يُحفَظ:** لا شيء داخل الإضافة. كل عملية تُسجَّل في صفحة نشاط الذكاء الاصطناعي في لوحة التحكم لمدة 180 يومًا، ويمكن للمشرف العام إلغاء وصول أي مشرف.

## License

MIT — see [LICENSE](LICENSE).
