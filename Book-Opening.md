<div dir="rtl">

# פתיחת ספרים וניווט

המסלול המרכזי לפתיחת ספרים נמצא ב־`lib/utils/navigation/`. הוא מתאם בין ספריית הנתונים, ההיסטוריה, הכרטיסיות והניווט של **החלון שממנו נפתחה הבקשה**.

להוראות שימוש ראה [[מדריך הקריאה|User-Reading]] ו[[קריאת PDF|User-PDF]].

## נקודות הכניסה

- `openBook` מקבל ספר, אינדקס ושאילתת חיפוש, ומאציל ל־`BookOpenCoordinator`.
- `bookOpenCoordinatorOf(context)` לוקח את ה־blocs ואת רוחב הפריסה מהחלון הנכון.
- `buildTab` בונה כרטיסייה עם סמנטיקת הפתיחה המשותפת, בלי להוסיף אותה מיד.
- `openTab` ו־`openPreparedTab` מטפלים בכרטיסייה שכבר נבנתה, עם לכידת היסטוריה וניווט למסך הקריאה.

אין לפנות ל־bloc של החלון הראשי כאשר ה־context שייך לחלון אחר.

## מיקום מפורש לעומת המשך קריאה

מספור המיקומים שונה לפי סוג הספר:

| סוג | ברירת המחדל בפתיחה | משמעות |
| --- | --- | --- |
| טקסט | `0` | אינדקס שורת המקור הראשונה, ובפתיחה כללית גם סימן לכך שלא נבחר מקום מסוים. |
| PDF | `1` | העמוד הראשון בקובץ; מספור העמודים מבוסס על 1. |

בלי בקשת מיקום מפורשת, המתאם יכול לשחזר מקום מתוך ההיסטוריה לפי `bookIdentity`. מיקום שונה מברירת המחדל, `explicitIndex`, דגלי הדגשה או `ignoreHistory` משנים התנהגות זו.

ההבחנה בין שני פרמטרים חשובה:

- `explicitIndex: true` מכבד את האינדקס גם כשהוא 0 בטקסט או 1 ב־PDF, ויכול עדיין לשחזר העדפות מפרשים מההיסטוריה.
- `ignoreHistory: true` מונע שימוש במצב ההיסטוריה במסלול הבנייה.

`initialCommentators` שומר על שלוש משמעויות שונות: `null` מאפשר fallback להיסטוריה, רשימה ריקה מבקשת לפתוח בלי מפרשים, ורשימה לא ריקה היא בחירה מפורשת. אין להמיר אוטומטית רשימה ריקה ל־null.

אם משוחזר מקום מההיסטוריה, אפשר להעביר גם `readingAnchor` ולא רק מספר שורה. מיקום מפורש אינו אמור לקבל עוגן ישן שאינו שייך לו.

## זהות הספר והדגשות

ההתאמה להיסטוריה נעשית לפי `bookIdentity`. הזהות כוללת מקור ומהדורה, ומבדילה גם בין PDF וטקסט ובין קבצים בעלי אותו שם. התאמה לפי כותרת בלבד עלולה לפתוח ספר במיקום של ספר אחר.

הדגשות יכולות להגיע מכמה מקורות:

- `markText` — הדגשת מילים בתוך הקטע.
- `markSection` — הדגשת הקטע.
- `pinpointHighlight` — התאמה ממוקדת ממסלול פתיחה אחר.
- `searchQuery` ו־`externalMatches` — הקשר של חיפוש ותוצאות חיצוניות.

המתאם נותן קדימות לסימון המקומי המתאים ומגדיר `permanentHighlightLine` במיקום המבוקש. אין להחזיר קישור עם הדגשה להיסטוריה רק משום שהאינדקס שלו הוא 0. מפרט הקדימות של פרמטרי URI נמצא ב[[קישורים ישירים|Deep-Links]].

## הוספה, מיקוד ופתיחה לצד ספר

לפני המעבר נשלח `CaptureStateForHistory` עבור הכרטיסייה הקיימת. לאחר מכן נשלח `OpenOrFocusTab` ונבחר מסך הקריאה.

`TabsBloc` מחליט אם קיימת כרטיסייה או חלונית תואמת. מיקוד כרטיסייה קיימת אינו תמיד בקשה לשנות את מקומה; `navigateToPositionIfReused` מבדיל בין חזרה לספר פתוח לבין ניווט ליעד חדש. טקסט נטען ובקר גלילה שטרם התחבר דורשים החלה של הניווט כשאפשר לבצעו.

`insertAdjacent` מבקש הוספה ליד הכרטיסייה הפעילה. `inSidePane` פותח לצד הכרטיסייה הנוכחית כאשר אפשר ליצור זוג חלוניות. אם הכרטיסייה כבר מפוצלת, או שאין מקור מתאים, הבקשה חוזרת לפתיחת כרטיסייה רגילה; אין יצירת חלונית שלישית או פיצול רקורסיבי.

`requiresStableLayout` משמש במסלולים שצריכים להמתין לפריסה יציבה, ובפרט בניווטי PDF.

## בחירת מהדורת PDF

`talmud_bavli_open_format.dart` מרכז את מדיניות פתיחת מהדורת הטקסט או ה־PDF לקבוצת הספרים הרלוונטית. הזיהוי משתמש בקטגוריה ובזהות הספר, ולא רק במחרוזת של שם.

`resolveTalmudBavliPdfTarget` מנסה למצוא מהדורת PDF ולמפות את מיקום הטקסט. אם אין מהדורה מתאימה או מיפוי אמין, אין להמציא מספר עמוד. `buildLinkTargetTab` משתמש במדיניות גם במסלולי פתיחה מקישורים.

למהדורות מקבילות בכלל, הכפתורים המשותפים נמצאים ב־`book_common/view/parallel_editions_action.dart`.

## מיפוי טקסט ו־PDF

`page_converter.dart` חושף `textToPdfPage` ו־`pdfToTextPage`. הוא מחפש ספר מקביל, בונה מיפוי לזוג הספרים ומשתמש במטמוני נתונים.

`PageMap` נבנה מעוגנים תואמים בין תוכן העניינים של הטקסט לבין ה־outline של ה־PDF:

1. מנסים התאמת נתיבי כותרות מנורמלים.
2. כשאין התאמה מלאה, מותר fallback לסיומת חד־משמעית.
3. נדרשים עוגנים מספקים למיפוי אמין; במסלול ההמרה נדרשים לפחות שניים.
4. בין עוגנים משתמשים בחיפוש ובאינטרפולציה מקומית.

העוגנים וה־outline יכולים להישמר ב־`cache.db` עם נתוני תקפות כגון גודל קובץ וזמן שינוי. שינוי PDF מחייב בדיקת תקפות המטמון.

המיפוי הוא קירוב למקום מתאים, ולא התאמה מובטחת למילה. אם לא נמצאה התאמה, הקורא צריך להודיע על כך או להשתמש בהתנהגות fallback מוגדרת.

## תוכן עניינים וכתובות מקורות

`TocParser` מזהה כותרות Markdown ו־HTML ובונה היררכיית `TocEntry`. הקוד משמש גם ספרים אישיים; זיהוי כותרות חדש צריך להשתלב במנגנון המשותף.

`ref_helper.dart` בונה כתובת קריאה לפי אינדקס טקסט או עמוד PDF: `refFromIndex`, `refFromTocList` ו־`refFromPageNumber`. אותה כתובת יכולה לשמש בסרגל המיקום, בהיסטוריה ובתוצאות חיפוש, אך אינה מחליפה את הזהות והמיקום המספרי.

## דפים קשורים

- [[קורא הטקסט|Text-Book-Reader]]
- [[קורא PDF|PDF-Reader]]
- [[איתור מקורות|Find-Ref]]
- [[כרטיסיות ושולחנות עבודה|Tabs-and-Workspaces]]
- [[קישורים ישירים|Deep-Links]]

## מקורות בקוד

- [נקודות כניסה לפתיחה](https://github.com/Otzaria/otzaria/blob/f4085b9efa12dbf6800c8641b0c5d52342a192ee/lib/utils/navigation/open_book.dart)
- [BookOpenCoordinator](https://github.com/Otzaria/otzaria/blob/f4085b9efa12dbf6800c8641b0c5d52342a192ee/lib/utils/navigation/book_open_coordinator.dart)
- [זהות ומיקום בסימניה](https://github.com/Otzaria/otzaria/blob/f4085b9efa12dbf6800c8641b0c5d52342a192ee/lib/bookmarks/models/bookmark.dart)
- [TabsBloc](https://github.com/Otzaria/otzaria/blob/f4085b9efa12dbf6800c8641b0c5d52342a192ee/lib/tabs/bloc/tabs_bloc.dart)
- [מדיניות פתיחת מהדורת PDF](https://github.com/Otzaria/otzaria/blob/f4085b9efa12dbf6800c8641b0c5d52342a192ee/lib/utils/navigation/talmud_bavli_open_format.dart)
- [כפתור מהדורות מקבילות](https://github.com/Otzaria/otzaria/blob/f4085b9efa12dbf6800c8641b0c5d52342a192ee/lib/book_common/view/parallel_editions_action.dart)
- [המרת מיקומים](https://github.com/Otzaria/otzaria/blob/f4085b9efa12dbf6800c8641b0c5d52342a192ee/lib/utils/file/page_converter.dart) ו[בניית המיפוי](https://github.com/Otzaria/otzaria/blob/f4085b9efa12dbf6800c8641b0c5d52342a192ee/lib/utils/file/page_map_builder.dart)
- [כתובות מקורות](https://github.com/Otzaria/otzaria/blob/f4085b9efa12dbf6800c8641b0c5d52342a192ee/lib/utils/text/ref_helper.dart)
- [פרסור תוכן עניינים](https://github.com/Otzaria/otzaria/blob/f4085b9efa12dbf6800c8641b0c5d52342a192ee/lib/utils/file/toc_parser.dart)

</div>
