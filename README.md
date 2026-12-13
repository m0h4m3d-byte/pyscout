# PyScout · سكانر ثغرات ويب بسيط من سطر الأوامر · A small web vulnerability scanner for the command line

[العربية](#arabic) · [English](#english)

---

<a id="arabic" name="arabic"></a>
## العربية

سكربت بايثون واحد يأخذ رابط موقع، ويجري عليه ثلاثة فحوصات أمنية معروفة، ويطبع النتيجة في الطرفية: XSS من نوع reflected، وحقن SQL عبر رسائل الخطأ، وفحص الترويسات الأمنية. الكود كله نحو 150 سطرًا، ومكتوب لتوضيح الفكرة وراء كل ثغرة وكيف تُكشف برمجيًا.

الأداة ليست بديلًا عن Burp Suite ولا ZAP ولا Nuclei، وليس هذا هدفها. أداة صغيرة للتعلم والتجربة، وكل نتيجة تصدر عنها تحتاج إلى تحقق يدوي.

### الفحوصات الثلاثة

| الفحص | ما يفعله بالضبط | متى يبلّغ |
|---|---|---|
| Reflected XSS | يرسل `?q=<script>alert('XSS')</script>` إلى الرابط ويقرأ رد الخادم | إذا عادت الحمولة نفسها في الرد كما هي |
| Error-Based SQL Injection | يرسل ثلاث حمولات على المعامل `?id=` ويبحث في الرد عن رسائل خطأ معروفة من قواعد بيانات مختلفة | إذا وجد واحدة منها |
| Security Headers | يقرأ ترويسات الرد ويتحقق من وجود الترويسات الخمسة | لكل ترويسة ناقصة، ويطبع وظيفتها بجانبها |

الحمولات الثلاث لـ SQLi: `' OR 1=1--` و `' OR '1'='1` و `"; EXEC xp_cmdshell("dir");--`. والجمل التي يبحث عنها في الرد: `SQL syntax` و `mysql_fetch_array` و `ORA-` و `You have an error in your SQL syntax` و `MariaDB` و `PostgreSQL` و `Microsoft SQL Server`.

الترويسات الخمسة التي يتحقق منها:

| الترويسة | ما تمنعه |
|---|---|
| `X-Frame-Options` | Clickjacking (القيمة المطلوبة DENY أو SAMEORIGIN) |
| `X-Content-Type-Options` | MIME-sniffing (القيمة المطلوبة nosniff) |
| `Strict-Transport-Security` | HSTS، يجبر المتصفح على استخدام HTTPS |
| `Content-Security-Policy` | CSP، يقلل أثر XSS وحقن المحتوى |
| `Referrer-Policy` | يتحكم في معلومات الـ referrer التي تُرسل مع الطلبات |

### الملفات

| الملف | الوصف |
|---|---|
| `pyscout.py` | السكربت كله: الفحوصات الثلاثة وواجهة سطر الأوامر. |
| `pyscout-help.jpg` | صورة خيارات سطر الأوامر. |
| `pyscout-scan.jpg` | صورة فحص على صفحة بها ثغرتان. |
| `pyscout-scan-clean.jpg` | صورة فحص على صفحة مضبوطة، بلا نتائج. |

### التثبيت والتشغيل

```
pip install requests
python pyscout.py -u http://example.com/
```

`-u` أو `--url` مطلوب. وإذا لم تُرسل `http://` أو `https://` في بداية الرابط، يضيف السكربت `http://` من تلقاء نفسه.

![خيارات سطر الأوامر](pyscout-help.jpg)

### شكل المخرجات

```
python pyscout.py -u http://127.0.0.1:8000/
```

![نتيجة فحص على صفحة بها XSS وترويسات ناقصة](pyscout-scan.jpg)

كل سطر يبدأ بعلامة: `[*]` خطوة ينفذها، و`[+]` نتيجة سليمة، و`[!]` مشكلة وجدها، و`[-]` خطأ في الفحص نفسه مثل timeout أو اتصال مرفوض. وفي النهاية كتلة ملخص تضم عدد النتائج وأسماءها، أو رسالة بأنه لم يُعثر على شيء.

### الأداة نفسها على صفحة مضبوطة

![نتيجة فحص على صفحة بلا نتائج](pyscout-scan-clean.jpg)

### المكتبات

بايثون 3، ومكتبة `requests` فقط. والباقي من المكتبة القياسية: `argparse` لواجهة سطر الأوامر و `re` للمطابقة. لا يوجد `requirements.txt` في المستودع، لذا فالتبعية الوحيدة التي تحتاج إلى تثبيتها هي `requests`.

### ما لا تفعله الأداة

- تفحص صفحة واحدة فقط. لا تزحف على الروابط، ولا تكتشف النماذج بنفسها، ولا ترسل طلبات POST.
- فحص XSS يجرّب معاملًا واحدًا اسمه `q` وحمولة واحدة. والنتيجة تعني أن الحمولة عادت كما هي في الرد، لا أن المتصفح نفّذها فعلًا.
- فحص SQLi يبحث عن رسائل الخطأ فقط. لا يوجد فحص boolean ولا time-based، والمعامل الوحيد الذي يجرّبه هو `id`.
- فحص الترويسات يتحقق من وجودها، لا من صحة قيمها. وHSTS يُحسب ناقصًا على أي موقع HTTP، وهذا طبيعي لأن HSTS لا معنى له على HTTP.
- لا دعم لتسجيل الدخول ولا للكوكيز ولا لترويسات مخصصة، و User-Agent هو الافتراضي في `requests`.
- الطلبات تُرسل بالتتابع، ومهلة الانتظار ثابتة 5 ثوانٍ، ولا تأخير بين الطلبات.
- لا تقرير JSON ولا HTML، ولا تصنيف لخطورة كل نتيجة، ورمز الخروج (exit code) صفر دائمًا حتى عند وجود نتيجة، لذا فالأداة غير جاهزة للربط بـ CI.
- إذا فشل الفحص نفسه (timeout أو اتصال مرفوض)، يطبع السكربت الخطأ ويكمل، ويحسبه الملخص في النهاية «بلا نتائج» لا «تعذر الفحص».
- يجب إرسال الرابط دون query string. السكربت يضيف `?q=` و `?id=` بنفسه، وإذا كان الرابط يحتوي أصلًا على `?` يصبح الطلب غير صحيح.

### قبل تشغيله

شغّل الأداة على موقعك، أو على شيء تملك إذنًا مكتوبًا بفحصه. الأداة ترسل حمولات فعلية، وتشغيلها على موقع لا يخصك ليس اختبارًا.

### عن الصور

هذه الصور من تشغيل حقيقي على خادم محلي على `127.0.0.1`: صفحة بها نموذج بحث يعيد المعامل كما هو ولا تحمل ترويسات أمنية، وصفحة أخرى بالترويسات الخمسة. لم يُفحص أي موقع خارجي.

---
---


<a id="english" name="english"></a>
## English

One Python script takes a URL, runs three well-known security checks against it, and prints the result in the terminal: reflected XSS, error-based SQL injection, and a security header check. The whole thing is about 150 lines, written to show the idea behind each flaw and how to look for it in code.

It is not a replacement for Burp Suite, ZAP or Nuclei, and it is not meant to be. It is a small tool for learning and experimenting, and every result it prints needs to be confirmed by hand.

### The three checks

| Check | What it actually does | When it reports |
|---|---|---|
| Reflected XSS | Sends `?q=<script>alert('XSS')</script>` to the URL and reads the response | When the same payload comes back in the response unchanged |
| Error-Based SQL Injection | Sends three payloads on the `?id=` parameter and looks in the response for error strings from several database engines | When it finds one of them |
| Security Headers | Reads the response headers and checks whether the five headers are there | For each missing header, printing its purpose next to it |

The three SQLi payloads: `' OR 1=1--`, `' OR '1'='1` and `"; EXEC xp_cmdshell("dir");--`. The strings it looks for in the response: `SQL syntax`, `mysql_fetch_array`, `ORA-`, `You have an error in your SQL syntax`, `MariaDB`, `PostgreSQL` and `Microsoft SQL Server`.

The five headers it checks:

| Header | What it prevents |
|---|---|
| `X-Frame-Options` | Clickjacking (should be DENY or SAMEORIGIN) |
| `X-Content-Type-Options` | MIME-sniffing (should be nosniff) |
| `Strict-Transport-Security` | HSTS, forces the browser to use HTTPS |
| `Content-Security-Policy` | CSP, limits the impact of XSS and content injection |
| `Referrer-Policy` | Controls the referrer information sent with requests |

### Files

| File | What it is |
|---|---|
| `pyscout.py` | The whole script: the three checks and the CLI. |
| `pyscout-help.jpg` | A screenshot of the command-line options. |
| `pyscout-scan.jpg` | A screenshot of a scan on a page with two findings. |
| `pyscout-scan-clean.jpg` | A screenshot of a scan on a hardened page, no findings. |

### Install and run

```
pip install requests
python pyscout.py -u http://example.com/
```

`-u` or `--url` is required. If the URL has no `http://` or `https://` in front, the script adds `http://` itself.

![The command-line options](pyscout-help.jpg)

### What the output looks like

```
python pyscout.py -u http://127.0.0.1:8000/
```

![A scan on a page with XSS and missing headers](pyscout-scan.jpg)

Every line starts with a marker: `[*]` a step it is running, `[+]` something is fine, `[!]` it found a problem, `[-]` an error in the check itself such as a timeout or a refused connection. At the end there is a summary block with the number of findings and their names, or a message that nothing was found.

### The same tool on a hardened page

![A scan on a page with no findings](pyscout-scan-clean.jpg)

### Tech stack

Python 3, and `requests` for the HTTP calls. Everything else is the standard library: `argparse` for the CLI and `re` for matching. There is no `requirements.txt` in the repo, so `requests` is the only dependency to install.

### What it does not cover

- It scans a single page. It does not crawl links, does not discover forms on its own, and does not send POST requests.
- The XSS check tries one parameter called `q` and one payload. A hit means the payload came back in the response unchanged, not that a browser executed it.
- The SQLi check only matches error strings. There is no boolean or time-based testing, and the only parameter it tries is `id`.
- The header check confirms the headers are present, not that their values are correct. HSTS is reported missing on any plain HTTP site, which is expected, since HSTS means nothing over HTTP.
- No login, cookie or custom header support, and the User-Agent is the `requests` default.
- Requests go one after another, the timeout is fixed at 5 seconds, and there is no delay between them.
- No JSON or HTML report, no severity per finding, and the exit code is always zero even when it finds something, so it is not ready to wire into CI.
- If a check itself fails (timeout or refused connection) the script prints the error and carries on, and the summary at the end counts that as "nothing found" rather than "could not check".
- The URL has to be passed without a query string. The script appends `?q=` and `?id=` itself, and if the URL already contains a `?` the request it builds is malformed.

### Before you run it

Run it against your own site, or something you have written permission to test. The tool sends real payloads, and doing that to a site that is not yours is not a test.

### About the screenshots

These are from a real run against a local server on `127.0.0.1`: one page with a search form that reflects the parameter back unescaped and sets no security headers, and a second page that sets all five headers. No external site was scanned.
