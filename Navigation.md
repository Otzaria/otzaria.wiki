<div dir="rtl">

# הניווט והמסך הראשי

`lib/navigation/` — סרגל הניווט, מעבר בין המסכים הראשיים, וניהול המסך הראשי.

## `NavigationBloc`

- **`Screen` enum** — ‏`library / find / reading / search / more / settings`.
- מסך הפתיחה: "עיון" אם יש טאבים שמורים, אחרת "ספרייה".
- `CheckLibrary` — בדיקה אם הספרייה ריקה (קיום נתיב + ‏`seforim.db`).
- `NavigationRepository.refreshLibrary()` — רענון מלא: איפוס providers, ניקוי כל המטמונים, פתיחת אינדקס החיפוש מחדש.

## `MainWindowScreen` — הקובץ המרכזי

`view/main_window_screen.dart` (~3550 שורות) — הלב של ה־UI:

- **סרגל הניווט** — רשימה קבועה: ספרייה / איתור / עיון / חיפוש / כלים / הגדרות, עם אייקוני Fluent (‏regular+filled) וקיצורי מקלדת. תוספים וכלים מוצמדים משתלבים בין "כלים" ל"הגדרות" (`_PinnedToolNavItem`).
- **PageView מנוהל ידנית** עם מנגנון slide חוצה — מעבר ישיר בין מסכים לא סמוכים בלי להציג את מסכי הביניים.
- **חשיפת החלון** — תיאום עם ה־splash הנייטיבי; אם המסך ההתחלתי הוא ספר שנטען, ממתינים לטעינה (עם failsafe של 8 שניות). ראו [[רצף האתחול|App-Startup]].
- **אינדוקס בעלייה** — דרך הפונקציה הטהורה `decideStartupIndexing`, כולל דיאלוג אינדוקס ידני בעת הצורך.
- **הפעלות חיצוניות** — ה־dispatcher‏ `_dispatchExternalUriAction` מטפל בכל סוגי ה־deep links: פתיחת מסך, כלי, תוסף, ספר, ‏PDF, חיפוש, התקנת תוסף, לוח שנה, סימניות, היסטוריה, הגדרות.
- אינטגרציות: לוח שנה, סיור מודרך, ‏Jump List של Windows, מעקב מיקום קריאה לתוספים, סנכרון מסך מלא, שחזור פוקוס.

## שורת הכותרת — `CustomTitleBar`

החלון רץ בלי title bar נייטיבי; `view/custom_title_bar.dart` מכיל את פס הטאבים, כפתורי החלון, גישה להיסטוריה/סימניות/שולחנות עבודה והגדרות קריאה.

## מסכים נוספים

- `view/favorites_screen.dart` — מסך סימניות + היסטוריה.
- `view/startup_work_gate.dart` — שער עבודות ה־startup (ראו [[רצף האתחול|App-Startup]]).

## דפים קשורים

- [[רצף האתחול|App-Startup]]
- [[טאבים ושולחנות עבודה|Tabs-and-Workspaces]]
- [[קיצורי מקלדת|Keyboard-Shortcuts]]

</div>
