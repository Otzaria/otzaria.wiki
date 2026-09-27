<div dir="rtl">

# אינדוקס החיפוש

`lib/indexing/` — בניית אינדקס ה־tantivy שעליו רץ [[החיפוש|Search]]. הליבה: `repository/indexing_repository.dart`.

## זרימת האינדוקס המלא — `indexAllBooks`

1. **סדר אינדוקס** — ‏`orderBooksForIndexing`: ספרי טקסט קודם, ‏PDF בסוף (חילוץ טקסט מ־PDF איטי פי ~10 — כך רוב הספרייה זמינה לחיפוש מוקדם).
2. בדיקת תאימות מנוע (`requiresManualReindex`) ו־fast path אם הכל כבר מאונדקס.
3. `setBulkIndexing(true)` — ללא מיזוגי סגמנטים תוך כדי; ‏optimize בסוף ממזג הכל.
4. חימום מטמונים במקביל (דורות, ספרי יסוד, מטא־דטה של facets).
5. **Prefetch של PDF** — חילוץ ה־PDF הבא רץ ברקע בזמן אינדוקס הספרים שלפניו (החילוץ היה 41% מזמן האינדוקס).
6. ‏commit כל 100 ספרים; ‏optimize סופי.

## זהות ספר באינדקס — טקסט לפי id‏, PDF לפי נתיב

`buildIndexedBookFilePath(book)`:
- **PDF** ← נתיב הקובץ המוחלט (נשבר בהעברת ספרייה — ראו תחזוקה למטה).
- **כל השאר** ← `catalogueOrderKey` — מפתח id יציב: ‏`id:<id>` (רשמי) / `uid:<id>` (אישי) / `ext:<id>` (חיצוני) / `db:<slug>:<id>` ([[מסד מצורף|Attached-Libraries]]). חשוב כי id מספרי חופף בין ה־DBs.

מזהה מסמך: `buildCatalogueDocumentId` = ‏`(catalogueOrder+1) << 32 + (ordinal+1)`.

## אינדוקס טקסט מול PDF

- **טקסט** — `_indexTextBook` קורא bytes גולמיים מ־SQLite ומעבירם ל־`addTextBookBytes` בקריאת FFI אחת (בלי פענוח/קידוד חוזר — חיסכון ~180ms/MB).
- **PDF** — `_indexPdfBook` מחלץ עמודים בחלונות של 8 במקביל, בונה reference לכל עמוד (`refFromPageNumber` מה־outline), ושולח למנוע. אם אין טקסט — מנסה **sidecar OCR** (קובץ `.txt` נלווה מפוצל ב־`\f`); אם עדיין אין — נכתב marker של "ספר ריק" כדי שלא יעובד שוב.

## תחזוקת האינדקס

- `_discardPartialBookWrites` — ניקוי כתיבות חלקיות אחרי כשל.
- `dropOrphanedIndexEntries` — הסרת ספרים יתומים (שמרני: רק `uid:` ונתיבי PDF שהקובץ שלהם נעלם). מפתח `db:` נמחק רק כשהמסד הוסר מהרשימה או כשהספר נעלם ממסד נטען ונגיש — מסד לא זמין לעולם אינו גורם למחיקה.
- `reindexChangedBooks` / `reconcileIndexWithLibrary` — השוואת טביעות אצבע (fingerprints) ואינדוקס מחדש רק של מה שהשתנה (טקסט בלבד — ל־PDF אין fingerprint).
- `dropRelocatedFileBookEntries` — ניקוי אחרי העברת מיקום הספרייה.
- **ספרים מוסתרים** — `booksForIndexing` מדלג על ספר מוסתר (ישירות או דרך קטגוריה). הסתרה או ביטולה שולחים `ApplyHiddenIndexDelta`: מוסתרים נמחקים מהאינדקס, ומי שחזר להיות גלוי מאונדקס; `ReconcileHiddenIndex` משלים עבודה שנקטעה לפי סמן שנשמר בהגדרות. ראו [[עיון הספרייה|Library-Browser]].

## `IndexingBloc`

מצבים: ‏`Initial / InProgress / Complete / Error`, עם `_activeWorkId` למניעת התנגשות בין עבודות ו־transformer‏ `sequential()`. ההחלטה מתי לאנדקס בעליית האפליקציה — ב[[רצף האתחול|App-Startup]] (`decideStartupIndexing`); היא מתקבלת רק אחרי שלב עדכון התוכנה והספרייה, כך שמאנדקסים תוכן עדכני פעם אחת.

## דפים קשורים

- [[חיפוש|Search]]
- [[שכבת הנתונים|Data-Layer]]
- [[רצף האתחול|App-Startup]]

</div>
