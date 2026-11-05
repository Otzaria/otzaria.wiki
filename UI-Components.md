<div dir="rtl">

# רכיבי UI משותפים

אוצריא מרכזת רכיבי ממשק ב־`lib/widgets/` ובחבילות המקומיות. דף זה הוא מפת שימוש בענף `dev`; הנחיות המימוש המחייבות נמצאות ב־`AGENTS.md` וב־`docs/agent_ui_reference.md`.

השתמש ברכיב המשותף לפני יצירת חלופה. מעבר למראה, הרכיבים מטפלים בפוקוס, מקלדת, כיווניות, חלונות וצפיפות — התנהגויות שקל לאבד בבנייה מקומית של אותו פקד.

## בחירת רכיב

| צורך | רכיב או משפחה |
|---|---|
| קלט טקסט | `RtlTextField` |
| שדה חיפוש עם פעולות | `OtzariaSearchField`, ‏`OtzariaSearchAction` |
| פעולה עם כותרת | `ActionButton` |
| אישור או אזהרה | `AppDialog` ופונקציות העזר שלו |
| הודעה קצרה ללא דיאלוג | `UiSnack` |
| חלונית ניווט | `NavSidePanel` עם רכיבי עץ הניווט |
| תפריט הקשר או תפריט כפתור | עטיפות התפריטים המשותפות |
| בחירה בין מעט אפשרויות | `AppSegmentedControl` |
| רשימת פריטים עם חיפוש | `ItemsListView` |
| כרטיס הגדרות | `SettingsCard`, ‏`SettingsActionTile` |
| טקסט עשיר מתוך ספר | רכיבי `smart_text/` |

## קלט, חיפוש ו־RTL

### `RtlTextField`

הנתיב הנוכחי הוא `widgets/text/rtl_text_field.dart`. השדה מרכז תיקוני קלט דו־כיווני, תנועת סמן ובחירה, תפריט הקשר והתנהגות פוקוס. השתמש בו במקום `TextField` רגיל.

בעת שינוי קלט, בדוק עברית עם מספרים או מילים באנגלית, חיצים עם ובלי בחירה, Home/End, העתקה והדבקה ומעבר פוקוס. התנהגות נכונה בטקסט עברי קצר לבדו אינה מכסה את מקרי הטקסט המעורב.

### `OtzariaSearchField`

הרכיב מוסיף לשדה הקלט עיצוב וצפיפות אחידים, אייקון חיפוש, ניקוי ופעולות. `OtzariaSearchAction` מספק מונה תוצאות, תוצאה קודמת/הבאה ופעולות נוספות. `OtzariaSearchClearButton` זמין לשדה אחר שצריך אותה התנהגות ניקוי.

בחר אייקון לפי תחום החיפוש והעבר אותו בפרמטר המיועד; החלפת כל אזור האייקון ב־widget מקומי עלולה לאבד צבע פוקוס ומידות. שדות שתומכים בפעולות תוספים צריכים לעבור דרך הרישום המשותף של פעולות שדה החיפוש.

### אייקונים ותוכן

`RtlIcon` מטפל באייקוני Fluent כיווניים שנרשמו במפותיו. אייקוני `OtzariaIcons` תמיד עוברים ל־`Icon` רגיל. פרטי הבחירה והחריגים ב[[מערכת העיצוב|Theme-and-Design]].

`smart_text/` מפריד פענוח HTML, עיבוד סגנון ורינדור. רכיבים כמו `SmartText`, ‏`SimpleInlineHtml` ו־`TextRendererService` משותפים לקוראים. אין להוסיף הסרת תגיות או שינוי סימני טקסט בתוך widget מקומי כאשר המסלול המשותף כבר מטפל בכך.

## כפתורים

`ActionButton` מציע בנאים לפי משמעות הפעולה:

| בנאי | שימוש |
|---|---|
| `.recommended` | הפעולה הראשית או המומלצת |
| `.neutral` | פעולה ניטרלית |
| `.ghost` | פעולה משנית קלה |
| `.warning` | אישור פעולה הרסנית |

הכפתור תומך בטעינה, אייקון, פוקוס, tooltip וביטול זמינות. `isLoading` אינו תחליף למניעת שליחה כפולה בשכבת הלוגיקה; יש להתאים גם את הפעולה עצמה למצב העבודה.

באותה משפחה נמצאים כפתורי אייקון וסרגל. `CustomSwitch` ו־`AppSegmentedControl` מאפשרים להמשיך את אותה שפת ממשק בבחירות ובהגדרות.

## דיאלוגים

`AppDialog.singleAction`, ‏`AppDialog.twoActions` ו־`AppDialog.warning` מספקים מבנה, פוקוס וניווט מקלדת משותפים. באזהרה, הביטול הוא ברירת המחדל הבטוחה והאישור מסומן כפעולה הרסנית.

פונקציות העזר `showSingleActionDialog`, ‏`showTwoActionsDialog` ו־`showWarningDialog` מתאימות למסלולים הרגילים. לתוכן מורכב קיימים `customContent`, רכיבי מסגרת וכותרת ודיאלוגים ייעודיים. `onConfirm` בבנאי שתומך בו יכול למנוע סגירה כשהקלט אינו תקין; אין להניח שהוא פרמטר של כל בנאי.

הקפד שהדיאלוג יהיה בבעלות החלון שפתח אותו. לאחר המתנה אסינכרונית בדוק שה־context או בעל החלון עדיין תקפים. רכיבי `core/windowing/dialog_owner.dart` ושירותי בוררי הקבצים מטפלים גם בבעלות על דיאלוג נייטיבי.

## הודעות קצרות: `UiSnack`

`UiSnack` משתמש ב־Overlay ומשויך לחלון. `navigatorKey` הוא accessor לחלון הנוכחי, ולא Navigator יחיד לכל התהליך.

הפעולות הנפוצות הן `show`, ‏`showError`, ‏`showSuccess`, ‏`showWarning`, ‏`showQuick` ו־`showWithAction`. לפעולה מתמשכת קיימת `showChecking`, ו־`hide` מסיר הודעה.

כאשר הפעולה קשורה לחלון מסוים, העבר `window` במתודות שתומכות בכך. `showChecking` תומך גם ב־`owner`; סגירה באמצעות אותו owner מונעת מסיום של משימה ישנה להסתיר הודעה של משימה חדשה. אין להסתמך על החלון שקיבל פוקוס בזמן שהמשימה מסתיימת.

טקסט ההודעה מגיע מקטלוגי `lib/core/messages/`: כלליים, ספרייה, קוראי טקסט ו־PDF, הגדרות, הערות, תוספים, דיווחים, כלים, חיפוש סמנטי וחלונות. טקסט קבוע נשמר כקבוע וטקסט עם פרמטרים כפונקציה. אין להוסיף `SnackBar`, ספריית toast או מחרוזת מקומית במקום המסלול המשותף.

## חלוניות, רשימות וגלילה

`NavSidePanel` הוא המעטפת האחידה לחלונית ניווט. הוא קובע מראה ומשתמש ב־`AdaptiveSidePane` למכניקה: מקום לצד התוכן, overlay במסך צר, שינוי רוחב ונעיצה. תוכן העץ מורכב מרכיבי `NavTreeTile` והמשפחה שלו. אין לשחזר בכל מסך רקע חלונית, פינה, קו הפרדה וכפתור נעיצה.

רכיבים שימושיים נוספים:

- `ResponsiveActionBar` להתאמת שורת פעולות לרוחב.
- `ReaderNavCenter`, ‏`BookViewActions` ו־`PanelTabHeader` למבנה סרגלים.
- `AppCard`, ‏`ExpandableCard`, ‏`FloatingPanel` ו־`ResizableDragHandle` לפריסה.
- `ItemsListView`, רכיבי סינון ו־`ScrollablePositionedListScrollbar` לרשימות.
- `LoadingIndicator`, ‏`AppFutureBuilder` ומצבי כלי ריק לתגובה לטעינה ולחוסר תוכן.

בקר גלילה שייך לרכיב או למופע הכרטיסייה שלו. ריבוי חלונות וטאבים אינו מאפשר להעביר אותו controller לשני עצי widgets. גלילה בגלגלת, קיצורי ניווט וגלילה אוטומטית בלחצן האמצעי עוברים דרך רכיבי `misc/`; בדוק שהוספת מאזין מקומי אינה צורכת את האירוע פעמיים.

## תפריטים

חבילת `packages/otzaria_context_menu` מחזיקה תשתית תפריטים משותפת. באפליקציה משתמשים בעטיפות כגון `AppContextMenuRegion`, ‏`AppPopupMenuButton` ו־`AppDropdownField` ובייצואים מתוך `app_menu_exports.dart`.

הצפיפות, האייקונים, קיצורי המקלדת ומיקום התפריט צריכים להישאר עקביים. השתמש ב־API המשותף גם לפריטים מושבתים ולתתי־תפריטים, במקום לחקות תפריט באמצעות דיאלוג או Column מקומי.

## כרטיסי הגדרות

`SettingsCard` מציג כותרת, הסבר ושורות, ו־`cardId` מחבר אותו לחיפוש ההגדרות. `SettingsActionTile` מציע שורות פעולה, switch, dropdown ובחירה מקוטעת. מזהה הכרטיס צריך להישאר יציב גם כשהטקסט מתורגם או משתנה.

## דפים קשורים

- [[מערכת העיצוב|Theme-and-Design]]
- [[מערכת ההגדרות|Settings]]
- [[ניווט וחלונות|Navigation]]
- [[מדריך פיתוח|Development-Guide]]

## מקורות בקוד

- [רכיבי widgets](https://github.com/Otzaria/otzaria/tree/f4085b9efa12dbf6800c8641b0c5d52342a192ee/lib/widgets)
- [קלט RTL](https://github.com/Otzaria/otzaria/blob/f4085b9efa12dbf6800c8641b0c5d52342a192ee/lib/widgets/text/rtl_text_field.dart), [שדה חיפוש](https://github.com/Otzaria/otzaria/blob/f4085b9efa12dbf6800c8641b0c5d52342a192ee/lib/widgets/text/otzaria_search_field.dart)
- [כפתורים](https://github.com/Otzaria/otzaria/blob/f4085b9efa12dbf6800c8641b0c5d52342a192ee/lib/widgets/controls/action_buttons.dart), [דיאלוגים](https://github.com/Otzaria/otzaria/blob/f4085b9efa12dbf6800c8641b0c5d52342a192ee/lib/widgets/dialogs/app_dialogs.dart)
- [UiSnack](https://github.com/Otzaria/otzaria/blob/f4085b9efa12dbf6800c8641b0c5d52342a192ee/lib/core/ui_snack.dart), [קטלוגי הודעות](https://github.com/Otzaria/otzaria/tree/f4085b9efa12dbf6800c8641b0c5d52342a192ee/lib/core/messages)
- [חלונית ניווט](https://github.com/Otzaria/otzaria/blob/f4085b9efa12dbf6800c8641b0c5d52342a192ee/lib/widgets/navigation/nav_side_panel.dart), [חבילת התפריטים](https://github.com/Otzaria/otzaria/tree/f4085b9efa12dbf6800c8641b0c5d52342a192ee/packages/otzaria_context_menu)
- [כרטיסי הגדרות](https://github.com/Otzaria/otzaria/blob/f4085b9efa12dbf6800c8641b0c5d52342a192ee/lib/settings/widgets/settings_card.dart), [הנחיות הממשק](https://github.com/Otzaria/otzaria/blob/f4085b9efa12dbf6800c8641b0c5d52342a192ee/docs/agent_ui_reference.md)

</div>
