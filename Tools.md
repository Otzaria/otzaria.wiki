<div dir="rtl">

# כלים מובנים

`lib/tools/` — מסך "כלים" (`tools_screen.dart`) מציג את הכלים המובנים (`built_in_tools_catalog.dart`) ואת התוספים המותקנים. כלים ניתנים להסתרה ולהצמדה לסרגל הניווט (דרך ההגדרות), ולפתיחה בקיצור מקלדת (deep link‏ `otzaria://open/tool/<id>`).

## הכלים

### מילון — `dictionary/`
חיפוש במילון מתוך הקריאה (גם מתפריט ההקשר). ‏`DictionaryLookupRepository` — מנוע החיפוש, עם מטמון שמתחמם בעליית האפליקציה.

### מילון ראשי תיבות — `acronyms_dictionary/`
פענוח ראשי תיבות תורניים.

### מילון ארמי — `aramaic_dictionary/`
מילון ארמי–עברי, כולל פענוח סימוני עזר בתצוגה.

### תיקון קוראים — `tikkun_korim/`
כלי מובנה (`builtin.tikkun_korim`) לתיקון קוראים: טור סת"ם וטור מנוקד, עם אינדקסים מחוללים (`data/*.g.dart`) של פרשות, עליות, הפטרות וקריאות מיוחדות, ומנוע עימוד ב־`engine/`. ‏`TikkunKorimBloc` מנהל את המצב; הייצוא ל־PDF ב־`export/`, והגופנים (אשכנזי/ספרדי) ב־`fonts/tikkun_korim/`. הגדרות ב־`tikkun_korim_settings_panel.dart`, וקיצורי מעבר עמוד ייעודיים ב־`ShortcutValidator`.

### גימטריה — `gematria/`
חיפוש ביטויים לפי ערך גימטרי — שלוש שיטות (רגילה, קטנה, אותיות סופיות), "עם הכולל", "פסוק שלם בלבד". פירוט ב[[חיפוש|Search]].

### ממיר מידות — `measurement_converter/`
המרת מידות חז"ל (אורך, נפח, משקל, זמן) לפי שיטות הפוסקים.

### לוח שנה — `calendar/`
לוח שנה עברי מלא: תאריכים, זמנים, אירועים (עם צבעי אירועים מ־`lib/theme/calendar_event_colors.dart`). נגיש גם מסרגל הניווט.

### שמור וזכור — `shamor_zachor/`
כלי מעקב לימוד (חזרות) שפותח במקור כפרויקט עצמאי ושולב באוצריא. ‏API ציבורי ב־`shamor_zachor.dart` (widget + config), עם providers משלו (`ShamorZachorDataProvider`/`ProgressProvider` — ‏ChangeNotifier, נרשמים ב־`AppBootstrap`). משתמש ב־`TocParser` המשותף לסריקת מבנה ספרים. הנתונים (מפתחות `sz:` ב־Hive) נכללים ב[[גיבוי|Backup]].

## שירותים כלליים — `lib/services/`

- `commentary_service.dart` — קיבוץ ומיון קישורים לפי דורות (משותף לקוראים).
- `book_details_service.dart` — איסוף מטא־דטה לדיאלוג "אודות הספר".
- `direct_error_report_service.dart` / `phone_report_service.dart` — דיווחי שגיאה (דוא"ל ישיר עם תור לא־מקוון / endpoint של Apps Script).
- `data_collection_service.dart` — נתונים לדיווחים (גרסת ספרייה, זיהוי ספר).
- `ad_popup_service.dart` — ניהול חלון הודעה תקופתי ("אל תציג שוב" / דחייה).

## תשתיות UX נלוות

- **`lib/work_status/`** — חיווי צף של עבודות רקע (אינדוקס, סנכרון): ‏`WorkStatusCubit` עם פריטי `WorkStatusItem` (התקדמות, כשל, ביטול).
- **`lib/tour/`** — ‏`TourCubit` מנהל שני מנגנונים: **סיור מודרך** למשתמש חדש (צעדים עם spotlight, ‏autoplay), ו**טיפים חיים "הידעת?"** — מבוססי ותק (רמז לתיקיות מותאמות/קיצורים/גיבוי לפי מספר הפעלות) ומבוססי התנהגות (זיהוי הזדמנות למפרשים, ‏side-by-side, מילון). טיפ אחד לכל היותר בסשן.

## דפים קשורים

- [[מערכת התוספים|Plugins]]
- [[הגדרות|Settings]]

</div>
