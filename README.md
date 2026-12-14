# Elastic-Home-lab

# Elastic SIEM Home Lab

## 1. Overview

يهدف هذا المشروع إلى بناء بيئة SOC Home Lab باستخدام Elastic Security (SIEM) لجمع السجلات الأمنية وتحليلها، وكتابة Detection Rules ومراقبة الأحداث الأمنية داخل بيئة Active Directory.

تم تثبيت Elastic Stack مباشرة على الجهاز الشخصي باستخدام Windows 11 دون الحاجة إلى Virtual Machine إضافية.

## 2. Lab Environment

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

## 3. Elastic Stack Components

| Component | Function |
|-----------|----------|
| Elasticsearch | تخزين السجلات والبحث فيها وتحليلها |
| Kibana | واجهة رسومية لإدارة البيانات وعرضها |
| Elastic Security | إدارة التنبيهات والتحقيقات الأمنية |
| Elastic Agent | جمع السجلات وإرسالها إلى Elasticsearch |
| Fleet | إدارة Elastic Agents بشكل مركزي |

## 4. Download

تحميل نسخة Windows x86_64 بصيغة ZIP لكلا المكونين بنفس الإصدار.

| Component | Download |
|-----------|----------|
| Elasticsearch 9.6.0 | [Download](https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-9.6.0-windows-x86_64.zip) |
| Kibana 9.6.0 | [Download](https://artifacts.elastic.co/downloads/kibana/kibana-9.6.0-windows-x86_64.zip) |

### Official Websites

- [Elasticsearch](https://www.elastic.co/downloads/elasticsearch)
- [Kibana](https://www.elastic.co/downloads/kibana)
- [Elastic Documentation](https://www.elastic.co/docs)

## 5. Verify File Hash (SHA-512)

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

## 6. Installation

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

## 7. Configure Elasticsearch Memory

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

## 8. Start Elasticsearch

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

## 9. Generate Enrollment Token

يستخدم Enrollment Token لربط Kibana مع Elasticsearch أثناء الإعداد الأولي.

مدة صلاحية التوكن 30 دقيقة.

في حال انتهاء صلاحيته أو فقدانه، يتم إنشاء Token جديد من نافذة PowerShell أخرى.

```powershell
cd "$env:USERPROFILE\Downloads\Elactec\elasticsearch-9.6.0"

.\bin\elasticsearch-create-enrollment-token.bat -s kibana
```

يتم نسخ التوكن الناتج واستخدامه في واجهة Kibana.

## 10. Configure Elastic Password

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

## 11. Start Kibana

فتح نافذة PowerShell جديدة مع إبقاء Elasticsearch قيد التشغيل.

```powershell
cd "$env:USERPROFILE\Downloads\Elactec\kibana-9.6.0"

.\bin\kibana.bat
```

بعد اكتمال التشغيل يتم فتح الرابط التالي:

http://localhost:5601

## 12. Connect Kibana to Elasticsearch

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

## 13. Login to Kibana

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

## 14. Configure Kibana Encryption Keys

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

## 15. Elastic Security Main Interface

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

## 16. Daily Startup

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

## 17. Default Ports

| Service | Port | Protocol |
|---------|------|----------|
| Elasticsearch REST API | 9200 | HTTPS |
| Elasticsearch Transport | 9300 | TCP |
| Kibana | 5601 | HTTP |
| Fleet Server | 8220 | HTTPS |

> Fleet Server لم يتم إعداده في هذه المرحلة.

## 18. Important Configuration Files

| File | Function |
|------|----------|
| elasticsearch.yml | إعدادات Elasticsearch |
| kibana.yml | إعدادات Kibana والاتصال والتشفير |
| jvm.options | إعدادات Java الافتراضية |
| jvm.options.d/heap.options | إعدادات JVM Heap المخصصة |
| http_ca.crt | شهادة CA الخاصة باتصال Elasticsearch عبر HTTPS |

## 19. Project Progress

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
- [ ] Configure Fleet Server
- [ ] Deploy Elastic Agent
- [ ] Connect Domain Controller (DC-01)
- [ ] Connect Windows Client (WIN10-01)
- [ ] Collect Windows Event Logs
- [ ] Configure Sysmon
- [ ] Create Custom Detection Rules
- [ ] Configure Alerts
- [ ] Build Custom Dashboards

## 20. References

- [Elastic Documentation](https://www.elastic.co/docs)
- [Install Elasticsearch on Windows](https://www.elastic.co/docs/deploy-manage/deploy/self-managed/install-elasticsearch-with-zip-on-windows)
- [Install Kibana on Windows](https://www.elastic.co/docs/deploy-manage/deploy/self-managed/install-kibana-on-windows)
- [JVM Settings](https://www.elastic.co/docs/reference/elasticsearch/jvm-settings)
- [Kibana Encryption Keys](https://www.elastic.co/docs/reference/kibana/commands/kibana-encryption-keys)
- [Elastic Security](https://www.elastic.co/docs/solutions/security)

---

## Author

**Osama Aljohani**

- GitHub: [bex2030](https://github.com/bex2030)
- Related Project: [Active Directory Home Lab](https://github.com/bex2030/AD-Home-Lab)
