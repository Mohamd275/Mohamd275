# قارئ البطاقة الشخصية السورية - Sketchware Pro

تطبيق يفتح الكاميرا، يصوّر البطاقة، يقرا البيانات بـ **Google Cloud Vision**، ويحطها في EditText.

| الملف | الوظيفة |
|---|---|
| `sketchware/IdScanActivity.java` | شاشة مسح زي البنوك: كاميرا لايف + إطار + فلاش + قراءة تلقائية |
| `sketchware/OfflineIdReader.java` | ⭐ القراءة الأوفلاين (Tesseract للأسماء + قارئ أرقام مخصوص) |
| `sketchware/DigitReader.java` | قارئ الأرقام العربية: الرقم الوطني الأحمر وتاريخ الولادة |
| `sketchware/FieldVoter.java` | بيقرا كذا فريم ويختار القيمة اللي اتكررت (دقة أعلى) |
| `sketchware/SyrianIdParser.java` | بيطلّع الحقول من النص |
| `sketchware/OcrSpaceScanner.java` | قراءة بـ OCR.space (اختياري - بس لازم يكون موجود في المشروع) |
| `sketchware/CloudVisionScanner.java` | قراءة بـ Google Cloud (اختياري - بس لازم يكون موجود في المشروع) |
| `assets/tessdata/ara.traineddata` | ملف اللغة العربي لـ Tesseract (tessdata_fast، رخصة Apache 2.0) |
| `optional-egypt/` | النسخة القديمة للبطاقة المصرية - **متضيفهمش** |

## ⭐ النسخة الأوفلاين (الافتراضية) - ببلاش ومن غير نت

1. **المكتبة (للأوفلاين بس - مع OCR.space أو Google مش لازمة):** `Library Manager` ← `Local libraries` ← Download:
   ```
   cz.adaptech.tesseract4android:tesseract4android:4.7.0
   ```
   وفعّلها للمشروع.
2. **ملف اللغة:** نزّل `assets/tessdata/ara.traineddata` من الريبو ده، وفي `Asset Manager` اعمل فولدر `tessdata` وحطه جواه.
3. **ملفات الـ Java (7):** `IdScanActivity` ، `OfflineIdReader` ، `DigitReader` ، `FieldVoter` ، `SyrianIdParser` ، `OcrSpaceScanner` ، `CloudVisionScanner`
   (غيّر سطر `package` في كل واحد لو الباكدج مختلف).
4. `IdScanActivity` متسجلة في AndroidManifest، وكود الزرار زي ما هو.

## تغيير طريقة القراءة
في أول `IdScanActivity.java`:
```java
public static int ENGINE = ENGINE_OFFLINE;    // على الموبايل - ببلاش ومن غير نت
public static int ENGINE = ENGINE_OCR_SPACE;  // OCR.space - المفتاح في OcrSpaceScanner.java
public static int ENGINE = ENGINE_GOOGLE;     // Google Cloud - المفتاح في CloudVisionScanner.java
```
(سطر واحد بس منهم.) في وضع OCR.space و Google، الرقم الوطني والتاريخ بيتقروا كمان على الموبايل بقارئ الأرقام للتأكيد.

**مفتاح OCR.space المجاني:** https://ocr.space/ocrapi/freekey ← إيميلك ← المفتاح بيوصل على الإيميل ← حطه في
`public static String API_KEY = "...";` جوه `OcrSpaceScanner.java`.

---|---|
| `sketchware/CloudVisionScanner.java` | يرفع الصورة لـ Cloud Vision ويرجّع النتيجة (**الأساسي**) |
| `sketchware/IdScanActivity.java` | شاشة مسح زي البنوك: كاميرا لايف + إطار + فلاش + قراءة تلقائية |
| `sketchware/SyrianIdParser.java` | يطلّع الرقم الوطني والاسم والنسبة واسم الأب والأم ومكان وتاريخ الولادة والقيد |
| `optional-egypt/` | النسخة القديمة للبطاقة المصرية + Tesseract - **متضيفهمش** |
| `server/` | Firebase Function عشان المفتاح ميبقاش جوه التطبيق (اختياري بس أأمن) |

> Cloud Vision **مش محتاج أي مكتبة** في Sketchware - بيستخدم حاجات موجودة في أندرويد أصلاً. محتاج بس **Sketchware Pro** عشان ملفات الـ Java.

---

## الجزء الأول: تجهيز Google Cloud (مرة واحدة)

1. ادخل https://console.cloud.google.com واعمل مشروع جديد.
2. فعّل الفوترة (Billing) - محتاج كارت، بس أول 1000 صورة كل شهر ببلاش.
3. `APIs & Services` ← `Library` ← دوّر على **Cloud Vision API** ← `Enable`.
4. `APIs & Services` ← `Credentials` ← `Create credentials` ← **API key**.
5. **اقفل المفتاح** (مهم جداً):
   - `Application restrictions` ← **Android apps** ← `Add`:
     - Package name: اسم الباكدج بتاع تطبيقك (مثلاً `com.my.idreader`)
     - SHA-1: بصمة التوقيع (شوف تحت إزاي تجيبها)
   - `API restrictions` ← **Restrict key** ← اختار **Cloud Vision API** بس.
6. (اختياري) `Billing` ← `Budgets & alerts` ← حط حد شهري، مثلاً 5$، عشان يجيلك تنبيه.

**إزاي تجيب SHA-1 في Sketchware Pro؟**
- لو بتصدّر APK موقّع بـ keystore بتاعك: `keytool -list -v -keystore my.jks` واخد سطر SHA1.
- لو مش عارف: شغّل التطبيق مرة بالمفتاح من غير قيود، وفي `onError` هتظهر رسالة فيها
  `The Android package name and signing-certificate fingerprint ... are blocked`. أو اطبع البصمة مؤقتاً.
- ⚠️ نسخة الـ Debug ونسخة الـ Release ليهم بصمتين مختلفتين - ضيف الاتنين في Console.

---

## الجزء التاني: Sketchware Pro

### 1) ملفات الـ Java
`Java/Kotlin Manager` ← ضيف:
- `CloudVisionScanner.java`
- `SyrianIdParser.java`

**غيّر السطر الأول** `package com.my.idreader;` في الملفين لاسم الباكدج بتاع مشروعك.
وفي `CloudVisionScanner.java` حط مفتاحك:
```java
public static String API_KEY = "AIza....";
```

### 2) التصميم (main.xml)
- `Button` id: `btn_scan` ← "صوّر البطاقة"
- `EditText`: `edit_name` ، `edit_father` ، `edit_last` ، `edit_mother` ، `edit_id` ، `edit_birth` (أو استورد `sketchware/main.xml`)
- `ProgressBar` id: `progress` (Visibility = GONE)

### 3) المكونات والصلاحيات
- Component: `Camera` اسمه `cam`
- Permissions: `INTERNET` ، `CAMERA` ، `READ/WRITE_EXTERNAL_STORAGE`

### 4) البلوكات
**btn_scan → onClick** ← بلوك `Camera cam takePicture`

**cam → onPictureTaken(filePath)** ← بلوك `add source directly`:
```java
progress.setVisibility(View.VISIBLE);
btn_scan.setEnabled(false);
CloudVisionScanner.scan(MainActivity.this, _filePath, new CloudVisionScanner.Callback() {
    @Override
    public void onResult(SyrianIdParser.Result r, String rawText) {
        progress.setVisibility(View.GONE);
        btn_scan.setEnabled(true);
        edit_name.setText(r.firstName);       // الاسم
        edit_father.setText(r.fatherName);    // اسم الأب
        edit_last.setText(r.lastName);        // النسبة
        edit_mother.setText(r.motherName);    // اسم الأم ونسبتها
        edit_id.setText(r.nationalId);        // الرقم الوطني
        edit_birth.setText(r.birthDate);      // تاريخ الولادة dd/MM/yyyy
        // متاح كمان: r.fullName, r.birthPlace
        if (!r.isValid()) {
            SketchwareUtil.showMessage(getApplicationContext(), "مقدرتش أقرا البطاقة، صوّر تاني");
        }
    }
    @Override
    public void onError(String msg) {
        progress.setVisibility(View.GONE);
        btn_scan.setEnabled(true);
        SketchwareUtil.showMessage(getApplicationContext(), "خطأ: " + msg);
    }
});
```
(لو اسم المتغير في الحدث مش `_filePath` استخدم الاسم اللي ظاهر عندك.)

---

## شاشة المسح زي البنوك (IdScanActivity) ⭐

بدل الـ Camera component، الشاشة دي بتفتح كاميرا لايف وإطار للبطاقة، وبتختار أوضح فريم وتقرا لوحدها.

1. ضيف `IdScanActivity.java` في **Java/Kotlin Manager** (وغيّر سطر `package`).
2. **⋮ ← AndroidManifest Manager ← Activities ← +** واكتب: `IdScanActivity`
3. امسح بلوك `cam takePicture` وحدث `onPictureTaken` (والـ Camera component لو عايز).
4. **btn_scan → onClick** ← `add source directly`:
```java
IdScanActivity.start(MainActivity.this, new IdScanActivity.Listener() {
    @Override
    public void onScanned(SyrianIdParser.Result r) {
        edit_name.setText(r.firstName);       // الاسم
        edit_father.setText(r.fatherName);    // اسم الأب
        edit_last.setText(r.lastName);        // النسبة
        edit_mother.setText(r.motherName);    // اسم الأم ونسبتها
        edit_id.setText(r.nationalId);        // الرقم الوطني
        edit_birth.setText(r.birthDate);      // تاريخ الولادة dd/MM/yyyy
        // متاح كمان: r.fullName, r.birthPlace
    }
});
```
> كل محاولة قراءة = طلب واحد لـ Cloud Vision. الشاشة بتعمل 6 محاولات تلقائي بالكتير، وبعدها بتستنى المستخدم يدوس على الشاشة.
> تقدر تغيّر الرقم من `MAX_AUTO_TRIES` في أول الملف.

---

## الجزء التالت (اختياري - الأأمن): سيرفر Firebase

حتى لو المفتاح مقفول على تطبيقك، ممكن حد يفك الـ APK ويزوّر الهيدرز. الأأمن إن المفتاح ميبقاش في التطبيق خالص:

1. اعمل مشروع Firebase مربوط بنفس مشروع Google Cloud (لازم خطة **Blaze**).
2. على الكمبيوتر:
   ```bash
   npm install -g firebase-tools
   firebase login
   cd server && npm install && cp .env.example .env   # وغيّر APP_TOKEN لكلمة عشوائية
   cd .. && firebase use --add        # اختار مشروعك
   firebase deploy --only functions
   ```
3. هيطلعلك رابط زي `https://ocr-xxxxx-uc.a.run.app`. في `CloudVisionScanner.java`:
   ```java
   public static String API_KEY   = "";                         // مش محتاجه
   public static String PROXY_URL = "https://ocr-xxxxx-uc.a.run.app";
   public static String APP_TOKEN = "نفس الكلمة اللي في .env";
   ```
وخلاص - نفس البلوكات من غير أي تغيير.

---

## بيطلّع إيه؟
بيدوّر على كل حقل **باسمه** على البطاقة (الاسم، النسبة/الكنية، اسم الأب، اسم الأم، مكان وتاريخ الولادة، القيد، الجنس، الرقم الوطني)،
فبيشتغل حتى لو ترتيب السطور اختلف، أو لو الحقل في سطر وقيمته في السطر اللي بعده.
لو عدد خانات الرقم الوطني مختلف، غيّر `NATIONAL_ID_LENGTH` في `SyrianIdParser.java`.

## التكلفة
أول 1000 صورة/شهر ببلاش، بعدها 1.5$ لكل 1000 صورة. (https://cloud.google.com/vision/pricing)

## نصايح
- صوّر البطاقة قريبة، إضاءة كويسة، من غير فلاش.
- خلي الـ EditText قابلة للتعديل عشان المستخدم يراجع.
- بيانات البطاقة بيانات شخصية حساسة: متخزنش الصور، واكتب سياسة خصوصية لو هتنزل التطبيق على Play Store.

## بديل أوفلاين (Tesseract)
لو عايز من غير نت وببلاش: استخدم `IdCardScanner.java` بدل `CloudVisionScanner` (نفس الـ Callback)،
وضيف مكتبة `cz.adaptech.tesseract4android:tesseract4android:4.7.0` وملف `assets/tessdata/ara.traineddata`. الدقة أقل.
