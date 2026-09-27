<div dir="rtl">
 
# ברוכים הבאים לוויקי של אוצריא

**אוצריא** היא אפליקציית קוד למחצה־פתוח לספרייה התורנית — ‏Flutter/Dart, רב־פלטפורמית (Windows‏, Linux‏, Android‏, iOS‏, macOS), עם מנוע חיפוש מהיר ב־Rust‏ (tantivy) ומסד ספרים SQLite‏ (~7000 ספרים).

הוויקי מחולק לשניים: **מדריך למשתמש** (שימוש בתוכנה, בשפה פשוטה) ו**תיעוד למפתחים** (ארכיטקטורת קוד המקור). ראו גם: [האתר הרשמי](https://www.otzaria.org/) ו־[README](https://github.com/Otzaria/otzaria#readme).

## 📖 מדריך למשתמש

- [[התחלת העבודה|User-Getting-Started]] — התקנה, הפעלה ראשונה, המסכים הראשיים
- [[הספרייה|User-Library]] — עיון, חיפוש ספר, דף יומי, התקנת הספרייה
- [[קריאת ספר|User-Reading]] — תצוגות, מפרשים, ניקוד, תפריט ההקשר
- [[קריאת PDF|User-PDF]] — תצוגת ספר, חלוניות, מעבר צילום↔טקסט
- [[חיפוש|User-Search]] — מצבי חיפוש, אפשרויות, סינון
- [[איתור מקורות|User-Find-Ref]] — קפיצה למראה מקום
- [[טאבים ושולחנות עבודה|User-Tabs-Workspaces]]
- [[סימניות, היסטוריה והערות|User-Personal]]
- [[הוספת ספרים אישיים|User-Personal-Books]] — תיקיות אישיות, ייבוא דורות וקישורים
- [[מסדי ספרים אישיים|User-Personal-Databases]] — צירוף ספרייה שלמה בפורמט של אוצריא, ועדכונים לה
- [[הגדרות|User-Settings]] — כל שבע הלשוניות
- [[גיבוי ושחזור|User-Backup]]
- [[עדכונים|User-Updates]] — עדכון התוכנה ועדכון הספרייה
- [[תוספים|User-Plugins]] — התקנה, הרשאות, ניהול
- [[כלים|User-Tools]] — מילונים, גימטריה, לוח שנה, שמור וזכור, תיקון קוראים ועוד
- [[קישורי עומק|User-Deep-Links]] — קישורי `otzaria://` לספר, למקטע, לחיפוש ולכלים
- [[פתרון תקלות|User-Troubleshooting]] — התוכנה לא נפתחת, חסימת Windows, מה לשלוח בדיווח

## 🛠️ תיעוד למפתחים

### יסודות
- [[ארכיטקטורה|Architecture]] — עקרונות, מבנה תיקיות, BLoC/Repository, מקורות אמת, RTL, ‏deep links
- [[רצף האתחול|App-Startup]] — מ־main() ועד חשיפת החלון: splash, אתחול מדורג, providers
- [[הניווט והמסך הראשי|Navigation]] — סרגל הניווט, MainWindowScreen, שורת הכותרת
- [[קישורי עומק|Deep-Links]] — סכמת `otzaria://`: כתובות, ‏ExternalUriRouter, ‏single-instance
- [[מדריך פיתוח|Development-Guide]] — סביבה, כללי קוד, בדיקות, בנייה

### נתונים וספרייה
- [[שכבת הנתונים|Data-Layer]] — שלושת מסדי הנתונים, providers, מודלים, מטמונים
- [[עיון הספרייה|Library-Browser]] — מסך הספרייה, הסתרת ספרים, חיפוש ספר, הורדה ראשונית, קטלוגים חיצוניים
- [[עדכון הספרייה|Library-Update]] — עדכוני דלתא והורדה מלאה
- [[ספרים אישיים|Personal-Books]] — תיקיות מותאמות, סריקה, סנכרון רקע, ייבוא דורות וקישורים
- [[מסדים מצורפים|Attached-Libraries]] — ‏`BookSource`, ‏`DbCapabilities`, פתיחה מוקשחת, קישורים חוצי־מסדים, עדכונים חתומים

### קריאה
- [[קורא הטקסט|Text-Book-Reader]] — ה־BLoC, טעינה עצלה, מצבי תצוגה, צורת הדף, ניקוד ופיסוק
- [[מפרשים וקישורים|Commentaries-and-Links]] — קיבוץ מפרשים, פאנל המפרשים, קישורים הפוכים ו־inline
- [[קורא ה-PDF|PDF-Reader]] — פריסה כפולה, יציבות פריסה, דפדוף מונפש, המרת עמודים
- [[פתיחת ספרים וניווט|Book-Opening]] — ‏openBook, זהות ספר, פתיחת בבלי כ־PDF, מיפוי PDF↔טקסט
- [[הדפסה וייצוא|Printing]] — הדפסה, רסטריזציית RTL, ייצוא ל־Word
- [[טאבים ושולחנות עבודה|Tabs-and-Workspaces]] — סוגי טאבים, מיחזור חכם, side-by-side, שולחנות

### חיפוש
- [[חיפוש מלא־טקסט|Search]] — מנוע tantivy, שלושת המצבים, facets, תחביר @, גימטריה
- [[אינדוקס|Indexing]] — בניית האינדקס, זהות ספרים, תחזוקה
- [[איתור מקורות|Find-Ref]] — קפיצה למראה מקום

### תוכן אישי ומערכת
- [[סימניות, היסטוריה והערות|Personal-Content]]
- [[הגדרות|Settings]] — המנוע, הגדרות פר־ספר, מצב מוגן, מיקום הספרייה
- [[גיבוי ושחזור|Backup]] — מחסן blobs, רוטציית GFS, ארכיון מתגלגל
- [[מערכת התוספים|Plugins]] — מניפסט, גשר RPC, הרשאות, שרת קבצים מקומי
- [[פיתוח תוספים|Plugin-Development]] — מדריך לכותבי תוספים: SDK, מצב פיתוח, אריזה ופרסום
- [[כלים מובנים|Tools]] — מילון, לוח שנה, גימטריה, שמור וזכור, תיקון קוראים ועוד
- [[עדכון האפליקציה|App-Update]] — עדכון מצומצם, מתקינים ואשף ההורדות

### עיצוב ו־UI
- [[מערכת העיצוב|Theme-and-Design]] — ‏ColorScheme, טוקנים, גופנים
- [[רכיבי UI משותפים|UI-Components]] — ‏RtlTextField, ‏RtlIcon, ‏ActionButton, דיאלוגים, UiSnack
- [[קיצורי מקלדת|Keyboard-Shortcuts]]

## ריפואים קשורים

פירוט מלא על כל ריפו והקשרים ביניהם: [[הריפואים של אוצריא|Related-Repos]].

| ריפו | תפקיד |
|---|---|
| [Otzaria/otzaria](https://github.com/Otzaria/otzaria) | האפליקציה |
| [Otzaria/SeforimLibrary](https://github.com/Otzaria/SeforimLibrary) | בניית מסד הספרים והפצת עדכוני דלתא |
| [Otzaria/otzaria_library_updater](https://github.com/Otzaria/otzaria_library_updater) | חבילת Dart לצריכת עדכוני הספרייה (דלתא/מלא) |
| [Otzaria/otzaria_search_engine](https://github.com/Otzaria/otzaria_search_engine) | מנוע החיפוש (Rust/tantivy) |
| [Otzaria/otzaria-plugin-validator](https://github.com/Otzaria/otzaria-plugin-validator) | GitHub Action לאימות ופרסום תוספים לחנות |

## חסר דף? רוצים להוסיף נושא?

הוויקי הוא מסמך חי. אם חסר כאן נושא, או שיש דף שכדאי להרחיב — **[פתחו issue חדש בגיטהאב](https://github.com/Otzaria/otzaria/issues/new)** ותארו איזה דף או תוכן חסר. נשמח להוסיף.

---

*הוויקי נכתב על סמך קוד המקור נכון לגרסה 0.9.95. אם מצאתם אי־דיוק — עדכנו את הדף או [פתחו issue](https://github.com/Otzaria/otzaria/issues/new).*

</div>
