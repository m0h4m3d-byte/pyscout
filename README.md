# PyScout · سكانر ثغرات ويب بسيط من سطر الأوامر · A small web vulnerability scanner for the command line

[العربية](#arabic) · [English](#english)

---

<a id="arabic" name="arabic"></a>
## العربية

سكربت بايثون واحد بياخد رابط موقع، بيعمل عليه تلات فحوصات أمنية معروفة، وبيطبع النتيجة في التيرمنال: XSS من نوع reflected، وSQL injection بطريقة رسائل الخطأ، وفحص الهيدرز الأمنية. الكود كله حوالي 150 سطر، ومكتوب عشان يوضح الفكرة ورا كل ثغرة وإزاي تتكشف برمجيًا.

الأداة مش بديل عن Burp Suite ولا ZAP ولا Nuclei، وده مش هدفها. أداة صغيرة للتعلم والتجربة، وكل نتيجة بتطلع منها محتاجة تتأكد يدويًا.

### الفحوصات التلاتة

| الفحص | بيعمل إيه بالظبط | بيبلّغ إمتى |
|---|---|---|
| Reflected XSS | بيبعت `?q=<script>alert('XSS')</script>` للرابط وبيقرأ رد السيرفر | لو نفس البايلود رجع في الرد زي ما هو |
| Error-Based SQL Injection | بيبعت تلات بايلودات على الباراميتر `?id=` ويدور في الرد على جمل خطأ معروفة من قواعد بيانات مختلفة | لو لقى واحدة منهم |
| Security Headers | بيقرأ هيدرز الرد ويشوف الخمسة هيدرز موجودين ولا لأ | لكل هيدر ناقص، وبيطبع وظيفته جنبه |

بايلودات الـ SQLi التلاتة: `' OR 1=1--` و `' OR '1'='1` و `"; EXEC xp_cmdshell("dir");--`. والجمل اللي بيدور عليها في الرد: `SQL syntax` و `mysql_fetch_array` و `ORA-` و `You have an error in your SQL syntax` و `MariaDB` و `PostgreSQL` و `Microsoft SQL Server`.

الهيدرز الخمسة اللي بيتأكد منها:

| الهيدر | بيمنع إيه |
|---|---|
| `X-Frame-Options` | Clickjacking (المفروض DENY أو SAMEORIGIN) |
| `X-Content-Type-Options` | MIME-sniffing (المفروض nosniff) |
| `Strict-Transport-Security` | HSTS، بيجبر المتصفح يستخدم HTTPS |
| `Content-Security-Policy` | CSP، بيقلل أثر XSS وحقن المحتوى |
| `Referrer-Policy` | بيتحكم في معلومات الـ referrer اللي بتتبعت مع الطلبات |

### الملفات

| الملف | إيه ده |
|---|---|
| `pyscout.py` | السكربت كله: الفحوصات التلاتة والـ CLI. |
| `pyscout-help.jpg` | صورة خيارات سطر الأوامر. |
| `pyscout-scan.jpg` | صورة فحص على صفحة فيها ثغرتين. |
| `pyscout-scan-clean.jpg` | صورة فحص على صفحة متظبطة، مفيش نتايج. |

### التثبيت والتشغيل

```
pip install requests
python pyscout.py -u http://example.com/
```

`-u` أو `--url` مطلوب. لو مبعتش `http://` أو `https://` في أول الرابط، السكربت بيضيف `http://` لوحده.

![خيارات سطر الأوامر](pyscout-help.jpg)

### شكل الناتج

```
python pyscout.py -u http://127.0.0.1:8000/
```

![نتيجة فحص على صفحة فيها XSS وهيدرز ناقصة](pyscout-scan.jpg)

كل سطر بيبدأ بعلامة: `[*]` خطوة بيعملها، `[+]` حاجة تمام، `[!]` لقى مشكلة، `[-]` خطأ في الفحص نفسه زي timeout أو اتصال مرفوض. في الآخر بلوك ملخص فيه عدد النتايج وأسماؤها، أو رسالة إن مفيش حاجة اتلقت.

### نفس الأداة على صفحة متظبطة

![نتيجة فحص على صفحة مفيهاش نتايج](pyscout-scan-clean.jpg)

### المكتبات

بايثون 3، ومكتبة `requests` بس. الباقي من المكتبة القياسية: `argparse` للـ CLI و `re` للمطابقة. مفيش `requirements.txt` في الريبو، فالتبعية الوحيدة اللي محتاج تعملها install هي `requests`.

### اللي الأداة مش بتعمله

- بتفحص صفحة واحدة بس. مش بتزحف على اللينكات، ومش بتلاقي الفورمز لوحدها، ومش بتبعت طلبات POST.
- فحص الـ XSS بيجرب باراميتر واحد اسمه `q` وبايلود واحد. النتيجة معناها إن البايلود رجع زي ما هو في الرد، مش إن المتصفح نفّذه فعلًا.
- فحص الـ SQLi بيدور على رسايل خطأ بس. مفيش فحص boolean ولا time-based، والباراميتر الوحيد اللي بيجربه `id`.
- فحص الهيدرز بيتأكد إنهم موجودين، مش إن قيمتهم صح. وHSTS بيتحسب ناقص على أي موقع HTTP، وده طبيعي لأن HSTS مالوش معنى على HTTP.
- مفيش دعم للوجين ولا للكوكيز ولا لهيدرز مخصصة، والـ User-Agent هو الافتراضي بتاع `requests`.
- الطلبات بتتبعت ورا بعضها، والتايم أوت ثابت 5 ثواني، ومفيش تأخير بين الطلبات.
- مفيش تقرير JSON ولا HTML، ومفيش تصنيف لخطورة كل نتيجة، والـ exit code دايمًا صفر حتى لو لقى حاجة، فمش جاهز يتوصل بـ CI.
- لو الفحص نفسه فشل (timeout أو اتصال مرفوض)، السكربت بيطبع الخطأ ويكمّل، والملخص في الآخر بيحسبها "مفيش نتايج" مش "مش قادر أفحص".
- لازم تبعت الرابط من غير query string. السكربت بيضيف `?q=` و `?id=` بنفسه، ولو الرابط أصلًا فيه `?` الطلب بيطلع مش صح.

### قبل ما تشغّله

شغّله على موقعك، أو على حاجة عندك إذن مكتوب تفحصها. الأداة بتبعت بايلودات فعلية، وده على موقع مش بتاعك مش اختبار.

### عن الصور

الصور دي من تشغيل حقيقي على سيرفر محلي على `127.0.0.1`: صفحة فيها فورم بحث بيرجع البارامتر زي ما هو ومفيهاش هيدرز أمنية، وصفحة تانية بالهيدرز الخمسة. مفيش أي موقع خارجي اتفحص.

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
