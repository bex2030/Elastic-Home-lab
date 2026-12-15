# Elastic SIEM Home Lab

## 1. نظرة عامة

يهدف هذا المشروع إلى بناء بيئة SOC Home Lab باستخدام Elastic Security (SIEM) لجمع السجلات الأمنية وتحليلها، وكتابة Detection Rules ومراقبة الأحداث الأمنية داخل بيئة Active Directory.

تم تثبيت Elastic Stack مباشرة على الجهاز الشخصي باستخدام Windows 11 دون الحاجة إلى Virtual Machine إضافية.

## 2. بيئة المختبر

| Component | Details |
|-----------|---------|
| Operating System | Windows 11 |
| CPU | Intel Core i5-12400F |
| RAM | 16 GB |
| Storage | 1 TB SSD |
| Hypervisor | VMware Workstation Pro |
| Elasticsearch | 9.6.0 |
| Kibana | 9.6.0 |
| License | Basic (Free) |
| Deployment | Self-Managed |
| JVM Heap | 2 GB (Target) |

## 3. مكونات Elastic Stack

| Component | Function |
|-----------|----------|
| Elasticsearch | تخزين السجلات والبحث فيها وتحليلها |
| Kibana | واجهة رسومية لإدارة البيانات وعرضها |
| Elastic Security | إدارة التنبيهات والتحقيقات الأمنية |
| Elastic Agent | جمع السجلات وإرسالها إلى Elasticsearch |
| Fleet | إدارة Elastic Agents بشكل مركزي |

## 4. تحميل الملفات

تحميل نسخة Windows x86_64 بصيغة ZIP لكلا المكونين بنفس الإصدار.

| Component | Download |
|-----------|----------|
| Elasticsearch 9.6.0 | [Download](https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-9.6.0-windows-x86_64.zip) |
| Kibana 9.6.0 | [Download](https://artifacts.elastic.co/downloads/kibana/kibana-9.6.0-windows-x86_64.zip) |

### Official Websites

- [Elasticsearch](https://www.elastic.co/downloads/elasticsearch)
- [Kibana](https://www.elastic.co/downloads/kibana)
- [Elastic Documentation](https://www.elastic.co/docs)

## 5. التحقق من سلامة الملفات باستخدام SHA-512

للتحقق من سلامة الملفات بعد التحميل، يمكن استخراج SHA-512 Hash باستخدام PowerShell ومقارنته بالقيمة الرسمية من موقع Elastic.

### Elasticsearch

```powershell
Get-FileHash "$env:USERPROFILE\Downloads\elasticsearch-9.6.0-windows-x86_64.zip" -Algorithm SHA512 | Format-List
```

### Kibana

```powershell
Get-FileHash "$env:USERPROFILE\Downloads\kibana-9.6.0-windows-x86_64.zip" -Algorithm SHA512 | Format-List
```

### Official Checksums

- [Elasticsearch SHA-512](https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-9.6.0-windows-x86_64.zip.sha512)
- [Kibana SHA-512](https://artifacts.elastic.co/downloads/kibana/kibana-9.6.0-windows-x86_64.zip.sha512)

يجب أن تتطابق قيمة الـ Hash مع القيمة الرسمية قبل متابعة التثبيت.

## 6. التثبيت

بعد تحميل الملفات يتم فك الضغط عنها ووضعها داخل مجلد واحد.

المسار المستخدم في هذا المشروع:

```text
C:\Users\Zord\Downloads\Elactec\
```

### Directory Structure

```text
Elactec/
├── elasticsearch-9.6.0/
│   ├── bin/
│   ├── config/
│   ├── data/
│   ├── logs/
│   └── jdk/
│
└── kibana-9.6.0/
    ├── bin/
    ├── config/
    ├── data/
    └── node/
```

> تأكد أن مجلد bin موجود مباشرة داخل مجلد كل برنامج، وعدّل أسماء المجلدات عند الحاجة.

## 7. ضبط ذاكرة Elasticsearch

يستخدم Elasticsearch Java Virtual Machine (JVM)، ويتم تحديد حجم Heap Memory تلقائيًا حسب موارد الجهاز بشكل افتراضي.

لتقليل استهلاك الذاكرة وتوفير موارد للأجهزة الافتراضية، يمكن تخصيص 2GB للـ JVM Heap.

### الانتقال إلى مجلد Elasticsearch

```powershell
cd "$env:USERPROFILE\Downloads\Elactec\elasticsearch-9.6.0"
```

### إنشاء ملف heap.options

```powershell
@"
-Xms2g
-Xmx2g
"@ | Set-Content .\config\jvm.options.d\heap.options -Encoding ASCII
```

### التحقق من الإعدادات

```powershell
Get-Content .\config\jvm.options.d\heap.options
```

### Expected Output

```text
-Xms2g
-Xmx2g
```

| Parameter | Description |
|-----------|-------------|
| -Xms2g | الحجم الابتدائي للـ JVM Heap |
| -Xmx2g | الحد الأقصى للـ JVM Heap |

> يتطلب تطبيق الإعدادات إعادة تشغيل Elasticsearch. قد يتجاوز استهلاك العملية الإجمالي 2GB بسبب الذاكرة المستخدمة خارج JVM Heap.

## 8. تشغيل Elasticsearch

فتح PowerShell وتنفيذ الأوامر التالية:

```powershell
cd "$env:USERPROFILE\Downloads\Elactec\elasticsearch-9.6.0"

.\bin\elasticsearch.bat
```

عند التشغيل الأول، يقوم Elasticsearch بإعداد Security تلقائيًا ويعرض المعلومات التالية:

- Elastic Username
- Generated Password
- HTTP CA Certificate Fingerprint (SHA-256)
- Kibana Enrollment Token

يجب حفظ هذه المعلومات في مكان آمن.

### Cluster Health

عند نجاح التشغيل قد تظهر الرسالة التالية:

```text
Cluster health status changed from [YELLOW] to [GREEN]
```

| Status | Description |
|--------|-------------|
| GREEN | جميع Primary وReplica Shards تعمل |
| YELLOW | جميع Primary Shards تعمل وبعض Replica Shards غير مخصصة |
| RED | يوجد Primary Shard واحد على الأقل غير مخصص |

> استمرار نافذة PowerShell دون ظهور أوامر جديدة بعد التشغيل أمر طبيعي لأن Elasticsearch يعمل في Foreground.

### Elasticsearch URL

https://localhost:9200

## 9. إنشاء رمز تسجيل Kibana

يستخدم Enrollment Token لربط Kibana مع Elasticsearch أثناء الإعداد الأولي.

مدة صلاحية التوكن 30 دقيقة.

في حال انتهاء صلاحيته أو فقدانه، يتم إنشاء Token جديد من نافذة PowerShell أخرى.

```powershell
cd "$env:USERPROFILE\Downloads\Elactec\elasticsearch-9.6.0"

.\bin\elasticsearch-create-enrollment-token.bat -s kibana
```

يتم نسخ التوكن الناتج واستخدامه في واجهة Kibana.

## 10. تعيين كلمة مرور elastic

اسم المستخدم الافتراضي:

```text
elastic
```

لتعيين كلمة مرور جديدة أو إعادة تعيين كلمة المرور الحالية:

```powershell
cd "$env:USERPROFILE\Downloads\Elactec\elasticsearch-9.6.0"

.\bin\elasticsearch-reset-password.bat -u elastic -i
```

### Expected Output

```text
Please confirm that you would like to continue [y/N]
```

كتابة:

```text
y
```

ثم إدخال كلمة المرور الجديدة وتأكيدها.

```text
Enter password for [elastic]:
Re-enter password for [elastic]:
```

### Parameters

| Parameter | Description |
|-----------|-------------|
| -u | تحديد اسم المستخدم |
| -i | تعيين كلمة المرور يدويًا باستخدام Interactive Mode |

يجب أن يكون Elasticsearch قيد التشغيل أثناء إعادة تعيين كلمة المرور.

## 11. تشغيل Kibana

فتح نافذة PowerShell جديدة مع إبقاء Elasticsearch قيد التشغيل.

```powershell
cd "$env:USERPROFILE\Downloads\Elactec\kibana-9.6.0"

.\bin\kibana.bat
```

بعد اكتمال التشغيل يتم فتح الرابط التالي:

http://localhost:5601

## 12. ربط Kibana بـ Elasticsearch

عند الدخول إلى Kibana لأول مرة تظهر صفحة:

```text
Configure Elastic to get started
```

### خطوات الربط

1. نسخ Enrollment Token من Elasticsearch.
2. لصق التوكن داخل خانة Enrollment Token.
3. الضغط على Configure Elastic.
4. إدخال Verification Code عند طلبه.
5. انتظار اكتمال الاتصال.

### Generate Verification Code

في حال عدم العثور على Verification Code يمكن استخراجه من خلال PowerShell أثناء تشغيل Kibana.

```powershell
cd "$env:USERPROFILE\Downloads\Elactec\kibana-9.6.0"

.\bin\kibana-verification-code.bat
```

سيظهر رمز تحقق مكون من 6 أرقام يتم إدخاله في المتصفح.

> تتم عملية الربط مرة واحدة فقط طالما بقيت إعدادات الاتصال محفوظة.

## 13. تسجيل الدخول إلى Kibana

بعد نجاح عملية الربط تظهر صفحة تسجيل الدخول.

| Field | Value |
|-------|-------|
| URL | http://localhost:5601 |
| Username | elastic |
| Password | كلمة المرور التي تم تعيينها مسبقًا |

بعد تسجيل الدخول يتم اختيار:

```text
Explore on my own
```

ثم الانتقال إلى:

```text
Security
```

## 14. إعداد مفاتيح التشفير في Kibana

### Problem

عند الدخول إلى Elastic Security ظهرت رسالة الخطأ التالية:

```text
Failed to retrieve detection engine privileges

Unable to create actions client because the
Encrypted Saved Objects plugin is missing encryption key.

Internal Server Error (500)
```

### Root Cause

عدم وجود Encryption Key المطلوبة لتشفير البيانات الحساسة المرتبطة بـ Saved Objects وتشغيل بعض وظائف Rules وAlerts.

### Solution

إيقاف Kibana فقط باستخدام:

```text
Ctrl + C
```

ثم الانتقال إلى مجلد Kibana:

```powershell
cd "$env:USERPROFILE\Downloads\Elactec\kibana-9.6.0"
```

إنشاء مفاتيح التشفير الناقصة وإضافتها إلى ملف kibana.yml:

```powershell
.\bin\kibana-encryption-keys.bat generate -q | Add-Content .\config\kibana.yml -Encoding UTF8
```

### Encryption Keys

| Configuration | Function |
|---------------|----------|
| xpack.security.encryptionKey | تشفير معلومات Sessions |
| xpack.encryptedSavedObjects.encryptionKey | تشفير البيانات الحساسة داخل Saved Objects |
| xpack.reporting.encryptionKey | تشفير بيانات Reporting الحساسة |

### Restart Kibana

```powershell
.\bin\kibana.bat
```

بعد إعادة التشغيل وتحديث المتصفح اختفت رسائل الخطأ السابقة.

> يجب الاحتفاظ بمفاتيح التشفير وعدم تغييرها دون الحاجة أو رفعها إلى GitHub.

## 15. واجهة Elastic Security

بعد نجاح التثبيت والربط يمكن الوصول إلى Elastic Security من القائمة الجانبية.

### Main Features

| Feature | Description |
|---------|-------------|
| Discover | البحث داخل السجلات وتحليل الأحداث باستخدام KQL |
| Dashboards | عرض البيانات والإحصائيات الأمنية |
| Rules | إنشاء وإدارة Detection Rules |
| Detections | متابعة التنبيهات الأمنية والتحقيق فيها |
| Agents | إدارة الأجهزة المرتبطة بالمنصة |
| Workflows | أتمتة إجراءات العمل |
| Findings | مراجعة النتائج الأمنية |
| Cases | إدارة الحوادث الأمنية وتوثيق التحقيقات |
| Explore | استكشاف بيانات الأجهزة والشبكات والمستخدمين |
| Timelines | تحليل التسلسل الزمني للأحداث |
| Intelligence | مراجعة معلومات التهديدات الأمنية |
| Launchpad | إعداد المنصة والبدء باستخدام الخدمات |
| Manage | إدارة إعدادات Elastic Security |

### Security Dashboards

| Dashboard | Description |
|-----------|-------------|
| Overview | نظرة عامة على الأحداث والتنبيهات الأمنية |
| Detection & Response | متابعة التنبيهات والحوادث والاستجابة لها |
| Data Quality | التحقق من جودة البيانات وتوافقها مع ECS |
| Kubernetes | مراقبة بيئات Kubernetes |
| Cloud Security Posture | تقييم الوضع الأمني للبيئات السحابية |
| Cloud Native Vulnerability Management | إدارة الثغرات في البيئات السحابية |

## 16. التشغيل اليومي

بعد الانتهاء من الإعداد الأولي لا توجد حاجة لإعادة إنشاء Enrollment Token أو Verification Code في كل مرة.

### Step 1 - Start Elasticsearch

```powershell
cd "$env:USERPROFILE\Downloads\Elactec\elasticsearch-9.6.0"

.\bin\elasticsearch.bat
```

### Step 2 - Start Kibana

من نافذة PowerShell أخرى:

```powershell
cd "$env:USERPROFILE\Downloads\Elactec\kibana-9.6.0"

.\bin\kibana.bat
```

### Step 3 - Access Kibana

فتح المتصفح والانتقال إلى:

http://localhost:5601

### Stop Services

لإيقاف الخدمات يتم استخدام:

```text
Ctrl + C
```

داخل كل نافذة، مع إيقاف Kibana أولًا ثم Elasticsearch.

## 17. المنافذ الافتراضية

| Service | Port | Protocol |
|---------|------|----------|
| Elasticsearch REST API | 9200 | HTTPS |
| Elasticsearch Transport | 9300 | TCP |
| Kibana | 5601 | HTTP |
| Fleet Server | 8220 | HTTPS |

> تم إعداد Fleet Server في القسم 21.

## 18. ملفات الإعداد المهمة

| File | Function |
|------|----------|
| elasticsearch.yml | إعدادات Elasticsearch |
| kibana.yml | إعدادات Kibana والاتصال والتشفير |
| jvm.options | إعدادات Java الافتراضية |
| jvm.options.d/heap.options | إعدادات JVM Heap المخصصة |
| http_ca.crt | شهادة CA الخاصة باتصال Elasticsearch عبر HTTPS |

## 19. مراقبة بيئة Active Directory

ربطت خادم الدومين `DC-01` في بيئة `cyber.local` بمنصة Elastic على جهاز Windows 11. كان اختبار الربط هو العثور على حدث من سجل Security الخاص بالخادم داخل Kibana.

| الجهاز | الدور | الحالة |
|---|---|---|
| Windows 11 Host | Elasticsearch وKibana | يعمل |
| DC-01 | Windows Server 2022، Active Directory وElastic Agent | وصلت سجلاته |
| WIN10-01 | جهاز مستخدم داخل الدومين | الخطوة القادمة |

### كيف تنتقل البيانات؟

- **الإدارة** — نحدد سياسة الجمع في Kibana عبر Fleet. يتصل Elastic Agent بخادم Fleet Server للحصول على السياسة وإرسال حالة الجهاز.
- **السجلات** — يقرأ Agent الأحداث من Windows Event Log ويرسلها إلى المخرج المحدد في السياسة، وهو Elasticsearch في الإعداد المباشر. نستخدم Kibana للبحث فيها.

لهذا نتحقق من اتصال Agent ومن وصول حدث فعلي بشكل منفصل.

## 20. إعداد شبكة VMware واختبار الاتصال

في شبكة VMware NAT نستخدم عنوان محول VMnet8 على الجهاز الأساسي للوصول إليه من الأجهزة الافتراضية. للتحقق من العنوان على Windows 11 افتح PowerShell وشغّل الأمر التالي.

```powershell
Get-NetIPAddress -AddressFamily IPv4 |
    Where-Object InterfaceAlias -Like '*VMnet8*' |
    Select-Object InterfaceAlias, IPAddress
```

كان عنوان المحول في اللاب `192.168.121.1`. قد يتغير عند إعادة إعداد VMware. العنوان `localhost` داخل DC-01 يشير إلى السيرفر نفسه.

بعد تشغيل الخدمات، اختبر الاتصال من DC-01. المثال يفترض تشغيل Fleet Server على الجهاز الأساسي. غيّر عنوانه حسب الإعداد الظاهر في Fleet.

```powershell
$FleetHost = '192.168.121.1'
$ElasticHost = '192.168.121.1'
Test-NetConnection -ComputerName $FleetHost -Port 8220
Test-NetConnection -ComputerName $ElasticHost -Port 9200
```

| المنفذ | الاستخدام |
|---|---|
| 8220 | اتصال Agent بخادم Fleet Server |
| 9200 | إرسال الأحداث إلى Elasticsearch عند استخدام المخرج المباشر |
| 5601 | الوصول إلى واجهة Kibana من المتصفح |

تعني `TcpTestSucceeded : True` نجاح اتصال TCP فقط. يبقى التحقق من شهادة TLS وصلاحية التسجيل. احصر قواعد Windows Firewall في شبكة اللاب والأجهزة المطلوبة.

## 21. إعداد Fleet Server

1. افتح Kibana وابحث عن **Fleet** ثم اختر **Add Fleet Server** عند إعداد أول خادم.
2. اختر سياسة Fleet Server وحدد عنوان HTTPS الذي تستطيع الأجهزة الافتراضية الوصول إليه، مثل `https://<fleet-host>:8220`.
3. استخدم اسمًا أو عنوانًا مدرجًا في شهادة الخادم. جهّز شهادة CA الموثوقة على الأجهزة التي تحتاجها.
4. أنشئ Service Token من المعالج، ثم اختر Windows إذا كان الجهاز المستضيف يعمل بنظام Windows.
5. نفّذ الأمر الذي يولّده المعالج على الجهاز المستضيف بصلاحيات Administrator. يحتوي الأمر على إعدادات ربط Fleet Server بـ Elasticsearch.
6. انتظر ظهور **Fleet Server connected**. ظهرت هذه الرسالة في اللاب، ثم انتقلت إلى **Continue enrolling Elastic Agent**.
7. راجع **Fleet → Settings → Fleet Server hosts** ثم **Outputs**. تأكد أن عنوان Elasticsearch في المخرج متاح من DC-01 وأن إعداد الثقة بشهادة Elasticsearch موجود في المخرج.

> رمز تسجيل Kibana في القسم 9 مخصص لربط Kibana. يستخدم Fleet Server رمز خدمة، بينما يستخدم Agent على DC-01 رمز تسجيل مرتبطًا بسياسة الجهاز. تُولّد هذه القيم محليًا وتُحفظ خارج المستودع.

## 22. إعداد سياسة جمع سجلات Windows

من **Fleet → Agent policies** أنشئ سياسة لخوادم Windows أو اختر السياسة المستخدمة للسيرفر. مثال للاسم `Windows-Servers`.

1. افتح السياسة وراجع **System** ضمن Integrations. أضفها إذا لم تكن موجودة.
2. راجع قنوات Windows Event Logs المطلوبة ثم احفظ التغييرات.
3. تحقق من ارتباط DC-01 بنفس السياسة بعد التسجيل.

| القناة | أمثلة على البيانات | مثال على data stream |
|---|---|---|
| Security | نجاح وفشل تسجيل الدخول | `logs-system.security-*` |
| System | حالة الخدمات وأحداث النظام | `logs-system.system-*` |
| Application | أخطاء التطبيقات | `logs-system.application-*` |

يمكن إضافة **Windows Integration** لاحقًا لجمع قنوات متخصصة مثل Sysmon بعد تثبيته وتفعيله. الحدث الذي تحققت منه في هذه المرحلة هو فشل تسجيل الدخول من قناة Security.

## 23. تثبيت Elastic Agent على DC-01

1. من **Fleet → Agents → Add agent** اختر سياسة السيرفر ثم **Enroll in Fleet**.
2. اختر Windows وانسخ أوامر التنزيل وفك الضغط التي تعرضها الواجهة للإصدار المتوافق.
3. افتح PowerShell بصلاحيات Administrator داخل DC-01 وانتقل إلى مجلد Agent بعد فك الضغط.
4. شغّل أمر التسجيل الذي ولّدته Fleet. المثال التالي يوضح شكل الأمر عند استخدام ملف CA محلي خاص بخادم Fleet.

```powershell
.\elastic-agent.exe install --url="https://<fleet-host>:8220" --enrollment-token="<POLICY_ENROLLMENT_TOKEN>" --certificate-authorities="C:\Elastic\certs\fleet-ca.crt"
```

استبدل القيم والمسار حسب بيئتك. بعد التثبيت تحقق من الخدمة وحالة المكونات.

```powershell
Get-Service -Name 'Elastic Agent'
& 'C:\Program Files\Elastic\Agent\elastic-agent.exe' status
```

من **Fleet → Agents** ابحث عن `DC-01` وراجع **Status** و**Last check-in** واسم السياسة. الحالة المتوقعة هي **Healthy**.

## 24. التحقق من وصول سجلات Windows إلى Kibana

### Windows Overview

افتح **Dashboards** وابحث عن **Windows Overview**. اختر آخر 15 دقيقة عند اختبار حدث جديد أو حدد فترة تشمل وقت التجربة. استخدم فلتر الجهاز لعزل أحداث DC-01 ثم افتح **Discover** لمراجعة السجلات الفردية.

### Discover — KQL

اختر Data View يشمل `logs-*` واستخدم وضع KQL. ابدأ بعرض كل أحداث Agent.

```kql
agent.name : "DC-01"
```

بعد ظهور النتائج استخدم الفلتر الذي اختبرته في اللاب.

```kql
agent.name : "DC-01" and event.code : "4625"
```

### Discover — ES|QL

في وضع ES|QL يمكن تحديد مصدر البيانات والأعمدة وترتيب النتائج في استعلام واحد.

```esql
FROM logs-*
| WHERE agent.name == "DC-01" AND event.code == "4625"
| KEEP @timestamp, agent.name, host.name, event.code, user.name, source.ip, message
| SORT @timestamp DESC
| LIMIT 50
```

### نتيجة التجربة

ظهر في Kibana سجل بتاريخ 15 ديسمبر 2026 يحمل القيم التالية.

| Field | Value | المعنى |
|---|---|---|
| `agent.name` | `DC-01` | الجهاز الذي جمع الحدث |
| `event.code` | `4625` | فشل تسجيل الدخول |
| `user.name` | `Administrator` | الحساب المستهدف بالمحاولة |
| `source.ip` | `127.0.0.1` | عنوان Loopback كما ظهر في السجل |

تؤكد النتيجة وصول الحدث من السيرفر وإمكانية البحث فيه. لا يكفي حدث واحد لاستنتاج وجود هجوم أو تحديد جهاز خارجي. لفهم السبب افتح تفاصيل الحدث وراجع `winlog.event_data.LogonType` و`Status` و`SubStatus` عند توفرها.

للمقارنة مع المصدر، شغّل الأمر التالي على DC-01 ثم طابق وقت الحدث والحساب مع Kibana مع مراعاة المنطقة الزمنية.

```powershell
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4625} -MaxEvents 5 |
    Select-Object TimeCreated, Id, MachineName, Message
```

## 25. تشخيص مشاكل الربط

| المشكلة | ما الذي أراجعه؟ |
|---|---|
| فشل الاتصال بالمنفذ 8220 | عنوان Fleet Server وحالة الخدمة وقواعد الجدار الناري بين الجهازين |
| خطأ في شهادة TLS | تطابق اسم المضيف مع الشهادة وثقة الجهاز في CA الخاصة بالخدمة |
| Agent يظهر Healthy ولا توجد سجلات | عنوان Output على المنفذ 9200، شهادة Elasticsearch، سياسة الجهاز وقناة Security |
| تظهر أحداث في Discover واللوحة فارغة | الفترة الزمنية وفلاتر اللوحة ومصدر بياناتها |
| لا يظهر 4625 | وجود الحدث في Event Viewer على نفس الجهاز وتفعيل تدقيق فشل تسجيل الدخول |

## 26. الخطوة القادمة — ربط WIN10-01

الخطوة القادمة هي تسجيل جهاز Windows 10 باستخدام **Add agent**. يمكن إعادة استخدام سياسة السيرفر إذا كانت متطلبات الجمع متطابقة أو إنشاء سياسة منفصلة لأجهزة المستخدمين. لا نحتاج إلى تثبيت Fleet Server إضافي. بعد التسجيل نتحقق من حالة الجهاز ثم نبحث عن سجلاته بهذا الفلتر.

```kql
agent.name : "WIN10-01"
```

## 27. تقدم المشروع

- [x] Download Elasticsearch
- [x] Download Kibana
- [x] Install Elasticsearch
- [x] Install Kibana
- [x] Configure Authentication
- [x] Generate Enrollment Token
- [x] Connect Kibana to Elasticsearch
- [x] Configure Encryption Keys
- [x] Access Elastic Security
- [ ] Verify JVM Heap Configuration
- [x] Configure Fleet Server
- [x] Deploy Elastic Agent
- [x] Connect Domain Controller (DC-01)
- [ ] Connect Windows Client (WIN10-01)
- [x] Collect Windows Event Logs
- [ ] Configure Sysmon
- [ ] Create Custom Detection Rules
- [ ] Configure Alerts
- [ ] Build Custom Dashboards

## 28. المراجع

- [Fleet Server](https://www.elastic.co/docs/reference/fleet/add-fleet-server-on-prem)
- [Elastic Agent](https://www.elastic.co/docs/reference/fleet/install-fleet-managed-elastic-agent)
- [System Integration](https://www.elastic.co/docs/reference/integrations/system)

- [Elastic Documentation](https://www.elastic.co/docs)
- [Install Elasticsearch on Windows](https://www.elastic.co/docs/deploy-manage/deploy/self-managed/install-elasticsearch-with-zip-on-windows)
- [Install Kibana on Windows](https://www.elastic.co/docs/deploy-manage/deploy/self-managed/install-kibana-on-windows)
- [JVM Settings](https://www.elastic.co/docs/reference/elasticsearch/jvm-settings)
- [Kibana Encryption Keys](https://www.elastic.co/docs/reference/kibana/commands/kibana-encryption-keys)
- [Elastic Security](https://www.elastic.co/docs/solutions/security)

---

## صاحب المشروع

**Osama Aljohani**

- GitHub: [bex2030](https://github.com/bex2030)
- Related Project: [Active Directory Home Lab](https://github.com/bex2030/AD-Home-Lab)
