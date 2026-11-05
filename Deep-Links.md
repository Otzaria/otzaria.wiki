<div dir="rtl">

# קישורים ישירים: מפרט וניתוב

הפרוטוקול `otzaria://` מאפשר לתהליך חיצוני, למסמך או לתוסף לבקש פעולה באוצריא. להוראות שימוש ללא קוד ראה [[מדריך הקישורים למשתמש|User-Deep-Links]].

`ExternalUriRouter` מפריד פענוח URI מהפעלת UI: הוא מחזיר אובייקט פעולה, והחלון המתאים מבצע אותה. URI לא מוכר או לא תקין אינו בקשה לפתיחת מסך ברירת מחדל אקראי.

## ספרים ומיקומים

המזהה `id` הוא מספר חיובי **בתוך מקור מסוים**. אין להניח שכל מזהי הספרים גלובליים.

| כתובת | משמעות |
| --- | --- |
| `otzaria://open/book/1234` | פתיחת ספר טקסט מהמקור הרשמי. |
| `otzaria://open/book/1234?index=0` | בקשת השורה הראשונה במפורש. |
| `otzaria://open/book/1234?index=25&mark` | מעבר למקטע באינדקס 25 והדגשתו. |
| `otzaria://open/book/1234?index=25&m=מילים` | מעבר למקטע והדגשת הטקסט שנמסר. |
| `otzaria://open/pdf/1234?index=12` | פתיחת עמוד 12 בקובץ PDF. |
| `otzaria://open/book/1234?source=user` | ספר מהמאגרים האישיים של ההתקנה. |
| `otzaria://open/book/1234?source=db%3Amy-library` | ספר מהמאגר המצורף בעל slug בשם `my-library`. |

המזהים בדוגמאות הם להמחשה. יש לקודד ערכי query באמצעות `Uri` או בוני הקישורים; הטבלה מציגה עברית קריאה לצורך ההסבר.

### source

- פרמטר חסר, או `source=official`: הספרייה הרשמית.
- `source=user`: המקור האישי.
- `source=db:<slug>`: מאגר מצורף עם slug תקין.
- מקור לא מוכר תחבירית גורם לדחיית הקישור. מקור מצורף תקין שאינו מותקן ייכשל בשלב איתור הספר.

קישור אישי או קישור למאגר מצורף אינו מעביר קובץ, אינו מתקין מאגר ואינו מבטיח שזהות הספר תהיה קיימת במחשב אחר.

### index והמשך קריאה

בטקסט, `index` מבוסס על 0; ב־PDF הוא מספר עמוד מבוסס על 1. ערך שלילי, לא מספרי, או 0 ב־PDF אינו מיקום תקין ומפוענח כמיקום חסר.

קישור לספר בלבד מאפשר לשמר מקום של כרטיסייה פתוחה או לשחזר היסטוריה. `OpenBookAction.hasExplicitPosition` מבדיל בין קישור כללי לבין קישור הכולל אינדקס או הדגשה, כדי שהיסטוריה לא תדרוס בקשה מפורשת לשורה 0.

### הדגשה

הקדימות היא `m > mark > q`:

- `m` לא ריק מבקש הדגשת טקסט מסוים.
- נוכחות `mark` מבקשת הדגשת קטע. זהו דגל לפי עצם נוכחות המפתח: גם `mark=false` נחשב נוכח.
- `q` משמש הקשר חיפוש/הדגשה רק כשאין סימון מקומי ב־`m` או `mark`.

הדגשות `m` ו־`mark` הן חלק ממסלול ספר הטקסט; מסלול PDF משתמש בעמוד ולא באותו חוזה של הדגשת מקטע.

## מסכים, חיפוש וכלים

| נתיב אחרי `otzaria://` | פעולה |
| --- | --- |
| `open/library` | ספרייה. |
| `open/search` | פתיחת מסך החיפוש בלי להריץ שאילתה חדשה. |
| `open/search?q=...&mode=...` | חיפוש חדש; `advanced`, `exact`, `fuzzy` או `smart`. |
| `open/detection?q=...` | איתור מקורות, עם מילוי מוקדם אופציונלי. |
| `open/inspection` | חזרה למסך הקריאה. |
| `open/bookmarks` / `open/history` | חלוניות סימניות והיסטוריה. |
| `open/settings` | הגדרות. |
| `open/settings/<tab>` | לשונית הגדרות: `design`, `text`, `library`, `tools`, `shortcuts`, `system`, `about`. |
| `open/tools` | בורר הכלים. |
| `open/tool/<tool-id>` | פתיחת כלי לפי המזהה המלא בכרטיסיית כלי. |
| `open/plugin/<plugin-id>` | פתיחת תוסף מותקן לפי מזהה. |
| `open/sdk` | ניהול תוספים בהגדרות. |
| `open/tab/<index>` | בחירת כרטיסייה פתוחה לפי מיקום מבוסס על 0. |
| `open/report` | טופס דיווח על התוכנה. |
| `open/reports` | ניהול דיווחים שמורים. |
| `open/daily_page` | הפעולה המובנית לפתיחת הדף היומי. |
| `open/donate` / `open/nedarim` | חלונית התרומה. |
| `window/new` | בקשת חלון חדש; כשאין תמיכת חלונות, הטיפול מותאם למצב החלון הראשי. |

`mode=smart` מסמן חיפוש חכם, בנפרד מ־`SearchMode.fuzzy`. מצב חסר או לא מוכר משתמש במסלול ברירת המחדל. תמיכת ה־URI אינה עוקפת דרישות נתונים, הסכמה או פלטפורמה של החיפוש החכם.

לכלים קיימים גם aliases קצרים, כגון `open/calendar`, `open/gematria` ו־`open/notes`, הממופים למזהי `builtin.*`. רק כלים שמוגדר להם חוזה `ToolQuery` משתמשים ב־`q`; אין להניח שכל כלי מקבל שאילתה באותה צורה.

## רענון ספרייה ומידע אבחוני

`otzaria://library/reindex` מבקש רענון מהדיסק ועדכון האינדקס, למשל לאחר שתוכנה חיצונית שינתה קבצים. הוא אינו שם נרדף למחיקת כל האינדקס.

`otzaria://info` פותח דוח מידע; אפשר לבקש נושא מסוים: `app`, `library`, `folders`, `plugins` או `errors`.

- `limit` מגביל את מספר שגיאות הלוג; ברירת המחדל היא 5 והתקרה 50.
- `files` מגביל את פירוט הקבצים בתיקיות אישיות; 0 מבקש ספירות בלבד והתקרה בקישור היא 500.

הדוח עשוי להכיל נתיבי קבצים ומידע מקומי. פתיחת דוח אינה פעולת שיתוף או שליחה שלו.

## התקנת תוספים

`otzaria://plugin/install?url=...` פותח מסלול התקנה מכתובת HTTP או HTTPS. `overwrite` מבקש טיפול בתוסף קיים, אך אינו מבטל את שלבי האישור ומדיניות ההתקנה.

`token` ו־`callback` משמשים למסירת תוצאת התקנה לחנות. callback מותר רק באותו origin של כתובת ההורדה לפי בדיקות המנתב; אין להפוך את הפרמטר ליעד דיווח חופשי.

`otzaria://plugin/install-local?path=...` משמש לפתיחת חבילת `.otzplugin` מקומית. הנתיב חייב להיות מוחלט, בעל הסיומת המתאימה ואינו יכול להיות נתיב UNC או התקן. מאחר שקישור יכול להגיע מדף אינטרנט, אין לקרוא ממנו קובץ שרירותי בלי בדיקות אלה.

ראה [[מערכת התוספים|Plugins]] ו[[פיתוח תוספים|Plugin-Development]].

## הפעלה חיצונית וריבוי חלונות

הקליטה עוברת דרך רישום הפרוטוקול בפלטפורמה, ערוץ הפעלה ותור הפעלות לפי הצורך.

`ExternalActivationService` הוא שירות ברמת התהליך. הוא מחבר את `ExternalActivationChannel` ואת `ExternalActivationQueue`, מנקז בקשות ומנתב אותן לחלון הגלוי שהיה פעיל לאחרונה. פעולה של יצירת חלון חדש מטופלת כבקשה ייעודית.

חלונות נרשמים ומוסרים עם מחזור החיים שלהם. אין להקים מנקז תור עצמאי בכל חלון או להפעיל כל קישור בכל ה־views של אותו isolate. `CoalescingDrainRunner` מאפשר בקשת ניקוז נוספת בלי לעבד את התור במקביל באופן מתחרה.

`PluginProtocolRegistrationService` רושם את הפרוטוקול ואת שיוך קובצי התוספים בהתקנה רגילה ב־Windows וב־Linux. כאשר `AppPaths.isPortable` הוא `true`, השירות חוזר בלי לרשום שיוכים מערכתיים, כדי שלא להשאיר במחשב המארח נתיב לתוכנה שעלולה לעבור או להיעלם. לכן הפעלה מחדש של התקנה ניידת אינה מתקנת שיוך חסר, ואין להבטיח שקישור חיצוני יפתח אותה. במערכות אחרות חלק מהרישום נמצא בקובצי הפלטפורמה.

## תאימות ובניית קישורים

`zayit://book/<id>/line/<index>` מנורמל לפורמט המקביל של אוצריא. אין להשתמש בתאימות זו כהוכחה שמזהי ספרים מכל מקור חיצוני שקולים למזהי הספרייה המקומית.

`book_link_builder.dart` הוא קוד טהור, ללא תלות ב־Flutter. הוא מרכז קישורים לספר, למקטע, להדגשה ולעמוד PDF, כולל פרמטר המקור וקידוד הטקסט. מומלץ להשתמש בו במקום להרכיב מחרוזת ידנית.

## דפים קשורים

- [[מדריך קישורים למשתמש|User-Deep-Links]]
- [[פתיחת ספרים|Book-Opening]]
- [[כרטיסיות וחלונות|Tabs-and-Workspaces]]
- [[תוספים|Plugins]]

## מקורות בקוד

- [מפרט הפעולות והמנתב](https://github.com/Otzaria/otzaria/blob/f4085b9efa12dbf6800c8641b0c5d52342a192ee/lib/core/external_uri_router.dart)
- [בוני קישורים ומקורות](https://github.com/Otzaria/otzaria/blob/f4085b9efa12dbf6800c8641b0c5d52342a192ee/lib/utils/book_link_builder.dart)
- [מודל מקור ספר](https://github.com/Otzaria/otzaria/blob/f4085b9efa12dbf6800c8641b0c5d52342a192ee/lib/models/book_source.dart)
- [שירות הפעלה חיצונית](https://github.com/Otzaria/otzaria/blob/f4085b9efa12dbf6800c8641b0c5d52342a192ee/lib/app_scope/external_activation_service.dart)
- [ערוץ הפעלה](https://github.com/Otzaria/otzaria/blob/f4085b9efa12dbf6800c8641b0c5d52342a192ee/lib/core/external_activation_channel.dart) ו[תור הפעלות](https://github.com/Otzaria/otzaria/blob/f4085b9efa12dbf6800c8641b0c5d52342a192ee/lib/core/external_activation_queue.dart)
- [רישום הפרוטוקול](https://github.com/Otzaria/otzaria/blob/f4085b9efa12dbf6800c8641b0c5d52342a192ee/lib/plugins/services/plugin_protocol_registration_service.dart)
- [מידע אבחוני](https://github.com/Otzaria/otzaria/blob/f4085b9efa12dbf6800c8641b0c5d52342a192ee/lib/core/info/app_info_service.dart)
- [מתאם פתיחת ספרים](https://github.com/Otzaria/otzaria/blob/f4085b9efa12dbf6800c8641b0c5d52342a192ee/lib/utils/navigation/book_open_coordinator.dart)

</div>
