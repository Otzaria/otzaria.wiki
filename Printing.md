<div dir="rtl">

# הדפסה וייצוא

`lib/printing/` — הדפסת ספרים וייצוא ל־Word.

## רכיבים

- **`view/printing_screen.dart`** — מסך ההדפסה (בחירת טווח, תצוגה מקדימה, אפשרויות). בספר טקסט כל קצה של הטווח הוא עוגן עצמאי — כותרת, כותרת משנה או שורה. קצה סיום שהוא כותרת מסתיים בסוף **הסעיף** שלה, כולל תתי־הכותרות: `headerSectionEndLine` מחפש את הכותרת הבאה שרמתה אינה עמוקה יותר, או את סוף הספר (ולא את הפריט הבא ברשימה השטוחה, שהוא הילד הראשון).
- הפקת הפלט (הדפסה ושמירה) אינה תלויה בתצוגה המקדימה: שינוי הגדרה באמצע ההפקה מבטל רק את רינדור התצוגה המקדימה, לא את הפלט.
- **`pdf_text_rasterizer.dart`** — ‏`PdfTextRasterizer.renderRtlTextLines`: מרנדר טקסט עברי RTL לתמונות PNG שורה־שורה, כדי לעקוף בעיות RTL בספריית ה־PDF. מזהה סימני ניקוד וטעמים (טווח ‏U+0591–U+05C7), ומרנדר עם `TextPainter` ב־pixelRatio ‏3.
- **`printing_helpers.dart`** — עוזרים טהורים: תוויות עמודים מה־outline ("דף ב'"), חישוב עמוד סיום, סנכרון לתחילת spread בתצוגת ספר, חיפוש בינארי לטווח ברירת מחדל.
- **`commentary_print_builder.dart`** — בניית תוכן הדפסה הכולל מפרשים.
- **`serial_latest_runner.dart`** — מריץ רק את המשימה האחרונה (throttle) לרינדור תצוגה מקדימה בזמן שינוי הגדרות.

## ייצוא ל־Word — `word_export_service.dart`

`WordExportService.createWordDocument` יוצר קובץ `.docx` **מאפס** — בונה ידנית את ה־XML של OOXML‏ (Content_Types‏, document.xml‏, styles‏, numbering‏, footnotes‏, header/footer) ואורז ב־Archive. תומך בהערות שוליים, מיפוי גופנים, ‏landscape ושוליים.

## דפים קשורים

- [[קורא ה-PDF|PDF-Reader]]
- [[קורא הטקסט|Text-Book-Reader]]

</div>
