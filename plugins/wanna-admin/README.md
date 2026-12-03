# wanna-admin

**العربية:** إضافة Claude Code لمشرفي منصة WANNA فقط (`MODERATOR` و `SUPER_ADMIN`). تربط Claude بخادم
MCP الإداري `https://api-prod.wannasa.com/mcp/admin` وتضيف مهارة `wanna-admin-ops`. تكافؤ مع لوحة
التحكم (٥٤ أداة، ٢١ منطقة) عدا رفع الملفات وإنشاء حسابات الإدارة وبعض المسارات متعددة الخطوات. كل
أداة تعمل بدور المشرف وصلاحياته الحالية، وضمن الأذونات التي تمنحها لكل منطقة عند الربط
(`admin.<المنطقة>:read|write` و`admin:sensitive`؛ المناطق: analytics وusers وorders وoffers
وpayments وwallet وcatalog وcontent وnotifications وsupport وreviews وsettings وlogs وstaff
وautomated_offers وexternal_providers وproxy_accounts وadmin_providers وwhatsapp وfeature_toggles
وpayment_providers). الإجراءات الحساسة، **ومنها المال** (الاسترداد والسحب وتعديل المحفظة وحذف قيودها
والضريبة وإعدادات مزوّدي الدفع)، ورسائل واتساب والرسائل الجماعية، تمر دائمًا بخطوتين: معاينة تشمل
المبلغ والعملة والشخص أو النص والمستلم، ثم موافقتك الصريحة، ثم تأكيد. إجراء مالي واحد في كل مرة،
ولا يُعاد أي إجراء مالي فشل تلقائيًا: تحقق من لوحة التحكم أولًا. العمليات الجماعية تنفّذ بالضبط ما
عُرض وتُرفض إن تغيّر شيء. مفاتيح الميزات وتغييرات الموظفين للمشرف العام فقط، ولا يغيّر أحد دوره بنفسه. إرسال واتساب وبثه وقائمة الاستثناء للمشرف العام فقط عبر Claude. إضافة مقدّم خدمة إداري (`admin_provider_create`) على خطوتين. `notification_broadcast` للإنتاج فقط. قد تتضمن الردود بيانات
العملاء كاملة (هاتف، بريد، هوية، بيانات بنكية)، فهي حساسة ولا تُنسخ إلى الإشعارات أو الرسائل.
التصدير CSV حتى ٢٥٦ كيلوبايت. كل استدعاء مُسجَّل في «نشاط الذكاء الاصطناعي». بعد التثبيت نفّذ
`/mcp` ← `wanna-admin` ← Authenticate وامنح الأذونات في صفحة الموافقة
`https://admin-prod.wannasa.com/oauth/consent`. إن ظهر `missing scope X` فأعد الربط وامنح `X`.

**English:** Claude Code plugin for WANNA admins only (`MODERATOR`, `SUPER_ADMIN`). It connects
Claude to the admin MCP server `https://api-prod.wannasa.com/mcp/admin` and adds the
`wanna-admin-ops` skill. Dashboard parity (54 tools, 21 areas), except file uploads, admin account
creation and a few multi-step flows. Every tool is bounded by the admin's live role and
privileges and by the permissions you grant per area at connect time (`admin.<area>:read|write`
plus `admin:sensitive`; areas: analytics, users, orders, offers, payments, wallet, catalog,
content, notifications, support, reviews, settings, logs, staff, automated_offers,
external_providers, proxy_accounts, admin_providers, whatsapp, feature_toggles,
payment_providers). Sensitive actions, **money included** (refunds, withdrawals, wallet
adjustments and ledger deletions, VAT, payment provider settings), plus WhatsApp and bulk
messages, are always two-step: a preview with amount, currency and person (or the exact text and
recipient), your explicit yes, then confirm. One money action at a time; a failed money action
is never retried automatically, so check the dashboard first. Bulk confirmations run exactly the
previewed set and are refused if anything changed. Feature toggles and staff changes are
`SUPER_ADMIN` only; nobody can change their own role. WhatsApp sends, broadcasts and the exclusion list are `SUPER_ADMIN` only through Claude. Adding an admin provider (`admin_provider_create`) is two-step. `notification_broadcast` works in production only. Responses can include full customer data (phone, email, national ID, bank
details): treat it as sensitive; it is never copied into notifications or messages. Exports
return CSV up to 256 KB. Every call is recorded in the dashboard's AI activity log. After
installing, run `/mcp` → `wanna-admin` → Authenticate and grant the permissions on the consent
page `https://admin-prod.wannasa.com/oauth/consent`. If a tool answers `missing scope X`,
reconnect and grant `X`.

Install (Claude Code):

```text
/plugin marketplace add waffrah/wanna-admin-claude-plugin
/plugin install wanna-admin@wanna-admin
```

Full install guide (claude.ai connector, permissions table, token lifetime, revoking access, data
disclosure): see the repository root `README.md`.
