# حل المشاكل

تُستعمل هذه البطاقات فقط إذا لم يعمل INDIM@J بشكل صحيح بعد التثبيت، أو إذا ظهر خطأ عند استيراد الشهادة.

!!! tip "انتهت صلاحية الشهادة؟"
    إذا عرض Firefox الرمز `SSL_ERROR_EXPIRED_CERT_ALERT`، فاتبع بدلاً من ذلك دليل [تجديد الشهادة](../renouvellement/index.md).

## أ — إفراغ الملفات المؤقتة لـ Java { #dep-a }

<figure markdown="span">
  ![إعدادات الملفات المؤقتة](cache-java-parametres.png){ width="760" }
  <figcaption>Java › Général › Paramètres des fichiers temporaires (الخطوات الفرعية من 1 إلى 3)</figcaption>
</figure>

1. في لوحة Java، تبويب **Général**، اضغط على **Paramètres…** (Fichiers Internet temporaires).
2. اضغط على **Supprimer les fichiers…** ثم أكّد.
3. ضع مؤشر مساحة القرص على **0**، ثم اضغط على **OK**.
4. اضغط على **Appliquer**.
5. أعد فتح **Paramètres…** وأرجع حجم التخزين إلى قيمته السابقة، ثم اضغط على **OK**.
6. اضغط مرة أخرى على **Appliquer**.

<figure markdown="span">
  ![تطبيق التعديل](cache-java-appliquer.png){ width="560" }
  <figcaption>تطبيق التعديل (الخطوة الفرعية 4)</figcaption>
</figure>

<figure markdown="span">
  ![إرجاع حجم التخزين](cache-java-retablir.png){ width="560" }
  <figcaption>إرجاع حجم التخزين (الخطوتان الفرعيتان 5 و 6)</figcaption>
</figure>

## ب — التأكد من وجود إصدار واحد فقط من Java { #dep-b }

<figure markdown="span">
  ![إصدارات Java المثبتة](versions-java.png){ width="760" }
  <figcaption>Java › onglet Java › Visualiser</figcaption>
</figure>

1. في لوحة Java، اضغط على تبويب **Java** ثم على **Visualiser…**
2. تأكد من ظهور **سطر واحد فقط** في اللائحة.
3. إذا ظهرت عدة إصدارات، احذف الإصدارات الأخرى عبر **Panneau de configuration** › **Programmes et fonctionnalités**.

## ج — الخطأ « Keystore was tampered with » عند استيراد الشهادة { #dep-c }

عند استيراد الشهادة إلى Java ([الخطوة 12](../installation/java/index.md#etape-12))، قد تعرض نافذة **Erreur d'application — Exception générale** الرسالة التالية:

`IOException: Keystore was tampered with, or password was incorrect`

<figure markdown="span">
  ![خطأ Java: Keystore was tampered with, or password was incorrect](erreur-keystore.png){ width="480" }
  <figcaption>Java › Sécurité › Gérer les certificats (رسالة الخطأ عند الاستيراد)</figcaption>
</figure>

يعني هذا الخطأ أن Java لا يستطيع قراءة ملف الشهادات الخاص به: فالملف على الأرجح تالف، أو محمي بكلمة مرور أخرى. لحل المشكل، احذف الملفين **trusted.certs** و **trusted.clientcerts**، ثم أعد الاستيراد.

1. في رسالة الخطأ، اضغط على **OK**، ثم على **Fermer**.
2. أغلق لوحة إعدادات Java، وكذلك INDIM@J والمتصفح إذا كانا مفتوحين.
3. افتح **Explorateur de fichiers** في Windows.
4. في شريط العنوان، ألصق المسار التالي، ثم اضغط على **Entrée**:

    ```text
    %USERPROFILE%\AppData\LocalLow\Sun\Java\Deployment\security
    ```

    يوافق هذا المسار المجلد التالي (مع اسم المستعمل الخاص بك مكان `<votre_nom>`):

    `C:\Users\<votre_nom>\AppData\LocalLow\Sun\Java\Deployment\security`

    !!! info "للعلم"
        المجلد **AppData** مخفي تلقائياً في Windows. إلصاق المسار في شريط العنوان يتيح الوصول إليه دون إظهار العناصر المخفية.

5. حدّد مكان الملفين **trusted.certs** و **trusted.clientcerts**، كما في الصورة.

    <figure markdown="span">
      ![مجلد security الخاص بـ Java مع تأطير الملفين trusted.certs و trusted.clientcerts](fichiers-trusted.png){ width="630" }
      <figcaption>مجلد security: الملفان المطلوب حذفهما هما trusted.certs و trusted.clientcerts</figcaption>
    </figure>

6. اختر الملفين **trusted.certs** و **trusted.clientcerts** (أبقِ الضغط على زر **Ctrl** لاختيارهما معاً).
7. احذفهما: اضغط على زر **Suppr**، أو انقر بالزر الأيمن ثم اختر **Supprimer**.

    !!! warning "مهم"
        **لا** تحذف الملف **exception.sites**: فهو يحتوي على لائحة المواقع المسموح بها في Java ([الخطوة 11](../installation/java/index.md#etape-11)).

8. أعد فتح لوحة إعدادات Java (انظر [الخطوة 10](../installation/java/index.md#etape-10)).
9. أعد استيراد الشهادة (انظر [الخطوة 12](../installation/java/index.md#etape-12)): **Sécurité** › **Gérer les certificats**.

!!! info "للعلم"
    تُحذف الشهادات المستوردة سابقاً في Java مع هذين الملفين، لذلك يجب إعادة استيراد الشهادة. ويعيد Java إنشاء الملفين تلقائياً عند الاستيراد الجديد.

!!! info "المشكل مستمر؟"
    اتصل بفريق INDIM@J: [equipe_indimaj@tgr.gov.ma](mailto:equipe_indimaj@tgr.gov.ma)
