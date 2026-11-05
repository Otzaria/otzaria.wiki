<div dir="rtl">

# מדריך פיתוח

מדריך זה מיועד למי שרוצה לבנות או לשנות את אוצריא. להתקנת התוכנה המוכנה, פתח את [[מדריך ההתקנה|User-Installation]]. לכתיבת תוסף HTML/JavaScript בלי שינוי אפליקציית Flutter, פתח את [[פיתוח תוספים|Plugin-Development]].

הקוד הפעיל נמצא בענף `dev`. לפני תחילת שינוי, קרא את [README](https://github.com/Otzaria/otzaria/blob/f4085b9efa12dbf6800c8641b0c5d52342a192ee/README.md), את [AGENTS.md](https://github.com/Otzaria/otzaria/blob/f4085b9efa12dbf6800c8641b0c5d52342a192ee/AGENTS.md) ואת הוראות הרישיון והתרומה הנוכחיות. הקישורים בדף זה מתייחסים לענף הפיתוח, שעשוי לכלול שינוי שעדיין לא הופץ.

## סביבת העבודה

נדרשים Git, גרסת Flutter המתאימה ל־CI וכלי הבנייה של פלטפורמת היעד. ב־Windows נדרשים רכיבי הפיתוח לשולחן העבודה ב־C++ של Visual Studio, ובפלטפורמות האחרות יש לבדוק את דרישות Flutter והחבילות הנייטיביות הרלוונטיות. `flutter doctor -v` מציג רכיבים חסרים.

**התאם את גרסת Flutter לנעילה ב־workflow.** בעת עדכון דף זה, ה־CI משתמש ב־Flutter `3.47.7`, ו־`pubspec.yaml` דורש Dart `>=3.12.0 <4.0.0`. קובצי המקור של התצורה הם הסמכות כאשר הנעילה מתעדכנת.

```bash
git clone --branch dev https://github.com/Otzaria/otzaria.git
cd otzaria
flutter doctor -v
flutter pub get --enforce-lockfile
dart run tool/install_git_hooks.dart
```

לתרומה דרך fork, הגדר את `origin` למאגר שלך ואת `upstream` למאגר אוצריא. התחל ענף מה־`upstream/dev` העדכני; בדוק בקשות משיכה פתוחות הנוגעות לאותו פיצ'ר לפני יצירת מימוש מקביל.

`pubspec.lock` נשמר במאגר. אין להריץ `flutter pub upgrade` כחלק מתיקון שאינו עוסק בתלויות. חלק מהתלויות מגיעות מ־fork-ים נעוצים ומ־`dependency_overrides`; החלפתן בגרסת pub.dev ללא בדיקה עלולה להחזיר תקלה שכבר תוקנה.

## הרצה ראשונה

קובץ הדוגמה לערכי בנייה מקומיים נמצא בשורש המאגר. העתק אותו פעם אחת:

```bash
cp dart_defines.example.json dart_defines.local.json
```

ב־PowerShell השתמש ב־`Copy-Item dart_defines.example.json dart_defines.local.json`. הקובץ המקומי מוחרג מגיט. לפי התצורה הנוכחית אין ערך שחובה להוסיף כדי להתחיל, אך תצורת VS Code מצפה לקיומו.

```bash
flutter run --dart-define-from-file=dart_defines.local.json
```

אפשר לציין מכשיר באמצעות `-d windows`, ‏`-d linux` או מזהה שמופיע ב־`flutter devices`. הרצה ראשונה של אפליקציה אינה יוצרת מעצמה ספרייה מלאה; השתמש בתהליך ההגדרה וההורדה של התוכנה.

## נכסים נייטיביים: חיפוש ועיצוב גופנים

מנוע החיפוש ו־OpenType shaper מסופקים באמצעות Dart build hooks. ה־hook מוריד בינארי חתום המתאים למקורות, ואם אין כזה — בונה ב־Rust באמצעות Cargo. גם `flutter test` מפעיל hooks, ולכן בדיקה יכולה לדרוש התקנת Rust גם אם קוד הבדיקה עצמו הוא Dart.

כאשר משתמשים במנוע מ־Git או מנתיב מקומי, ייתכן שאין בינארי מוכן עבור hash המקורות. יש להתקין את סביבת Rust הנדרשת ולקרוא את הוראות החבילה. אין להעתיק DLL אקראי מגרסה אחרת כדי לעקוף כשל: קוד Dart, bindings והספרייה הנייטיבית צריכים להתאים.

בדיקות מנוע משתמשות בעותק ייעודי דרך `test/support/search_engine_test_init.dart`. אם קובץ נעול, זהה את התהליך שמחזיק אותו; אל תסגור את כל תהליכי Flutter או תהליכי המשתמש ללא בירור.

## מחזור עבודה

1. בדוק היסטוריית Git, קוד קיים, callers ובקשות משיכה חופפות. כשמתקנים באג, נסה לשחזר את התנאים המדווחים.
2. הגדר שינוי ממוקד והסבר מה גורם לבעיה ומה אמור להשתנות.
3. שמור על הפרדת UI, מצב ונתונים ועל רכיבים משותפים קיימים.
4. הרץ `flutter analyze` ואת הבדיקות הנדרשות לפי הוראות המאגר. תקן כשל לפני המשך.
5. עצב רק את הקבצים ששינית, ובדוק את ה־diff כדי להימנע משינויים לא קשורים.
6. לפני PR ולפני push, עדכן את הענף מול `upstream/dev`, פתר קונפליקטים והריץ שוב את הבדיקות שהשינוי משפיע עליהן.

ה־pre-commit hook מריץ פורמט וניתוח לקבצים שב־staging. הוא אינו מחליף את הבדיקות הרלוונטיות ואת בדיקת ההתנהגות בפועל.

## בחירת בדיקות

התחל בחיפוש לפי הפיצ'ר או הסמל:

```bash
rg --files test | rg 'feature_or_symbol'
flutter analyze
flutter test test/path/to/relevant_test.dart
dart format lib/path/to/changed_file.dart
```

מפת הבדיקות נמצאת ב־[docs/agent_test_map.md](https://github.com/Otzaria/otzaria/blob/f4085b9efa12dbf6800c8641b0c5d52342a192ee/docs/agent_test_map.md). שינוי ברכיב משותף מצריך בדיקת צרכניו, ושינוי בחוזה או בליבת הנתונים מצריך כיסוי רחב יותר בהתאם להנחיות המאגר. לתיקון באג, בדיקת רגרסיה שמדגימה את הכשל עדיפה על בדיקה שמעתיקה את המימוש.

בבדיקות widgets, ‏`FakeAsync` אינו משלים I/O אמיתי כמו הרצה רגילה; השתמש ב־`tester.runAsync` במקומות המתאימים. בבדיקה שתלויה ברוחב, הגדר את המידות וה־`MediaQuery` הדרושים במפורש. השתמש בתשתיות האתחול וה־mocks הקיימות כדי לא להפעיל תוסף נייטיבי בטעות.

## קבצים מחוללים וחוזים

| שינוי | פעולה נלווית |
|---|---|
| רשומות חיפוש בהגדרות | `dart run tool/generate_search_index.dart` |
| קטלוג תרגום ההגדרות | `dart run tool/generate_settings_l10n.dart` |
| API או הרשאות תוספים | `dart run tool/plugins/generate_plugin_spec.dart`, ועדכון התיעוד והטיפוסים |
| בדיקת עדכניות מפרט תוספים | `dart run tool/plugins/generate_plugin_spec.dart --check` |
| חוזה דיווחים | בדיקות החבילה `packages/otzaria_report_contract` |
| תפריטים משותפים | בדיקות `packages/otzaria_context_menu` והצרכנים באפליקציה |

אין לערוך פלט מחולל במקום את מקורו. בשינוי API לתוספים, קרא גם את `docs/plugin-sdk/SPEC.md` לגבי סנכרון האתר והוולידטור.

## כללים ארכיטקטוניים שכדאי להכיר

- **תהליך וחלון:** הגדרות ושירותים כלליים ברמת התהליך; טאבים, ניווט ופוקוס ברמת החלון. השתמש ב־`AppWindowKeys` לבעלות UI וב־`ProcessDuties` לעבודה שצריכה לרוץ פעם אחת.
- **נתוני משתמש:** רשימות וסשנים נשמרים כיום ב־`user_state.db`. לשינוי רשימה השתמש ב־`mutate` על המצב הטרי, כדי לא לדרוס שינוי מחלון אחר.
- **ממשק:** השתמש ב־`RtlTextField`, ‏`AppDialog`, ‏`ActionButton`, ‏`UiSnack` ובתפריטים המשותפים. ההנחיות המפורטות ב־`docs/agent_ui_reference.md`.
- **עיצוב:** צבעים וטוקנים מגיעים משכבת התמה. שפת הממשק וכיוון תוכן הספר אינם בהכרח זהים.
- **אתחול:** אל תוסיף עבודה לנתיב הפריים הראשון אם אינה דרושה להצגתו. פעולות נייטיביות סינכרוניות יכולות לחסום גם טיימרים ו־timeouts; דחה אותן או הפעל אותן מחוץ לנתיב הקריטי לפי ההנחיות.
- **תלויות:** שמור על ה־refs הנעוצים, ובמיוחד על התאמה בין רכיבי WebView מאותה משפחה.

## אבחון תקלה וביצועים

האפליקציה שומרת לוגים תחת תיקיית הנתונים. `StartupTimeline` מתעד שלבי אתחול, וב־Windows קיימים גם מנגנוני זיהוי תקיעה נייטיביים. `AGENTS.md` מפרט כיצד לקרוא אותם וכיצד לסמל דוח באמצעות קובץ הסמלים של אותה גרסה.

לאבחון יישום רץ, הפעל `--dev-diagnostics` להצגת החלונית והלוג, או `--dev-diagnostics=log` ללוג בלבד. הלוג הוא `logs/developer_diagnostics.jsonl` תחת שורש הנתונים. הוא כולל מדידות פריימים, זיכרון והקשר המסך; בדוק אותו לפני שיתוף אם הוא מכיל פרטי עבודה אישיים.

כשל תעודת TLS בזמן הורדת תלות או נכס מצריך בדיקת שרשרת האמון, proxy או תעודת הרשת שבה עובדים. פעל לפי מדריך הרשת וההוראות ב־README; אין להפוך ביטול קבוע של אימות TLS לברירת מחדל של סביבת הפיתוח.

## בנייה לעומת הפצה

`flutter build` מייצר build לפלטפורמה; חבילת הפצה למשתמש עשויה לכלול גם מתקין, מסייע הורדה, תוספים ארוזים, ספרייה או אינדקס מוכן. מסלול ההפצה המלא נמצא ב־`.github/workflows/build-and-announce.yml`, ובתיעוד `docs/download_assistant.md`.

אין להניח ש־`flutter build windows` שקול לחבילת FULL, או שקיום יעד iOS במאגר משמעו פרסום עדכני ב־App Store. רשימת ההורדות בפועל נמצאת בדף [Releases](https://github.com/Otzaria/otzaria/releases) וב[[מדריך ההתקנה|User-Installation]].

הספרייה נבנית במאגר נפרד, ומנוע החיפוש הוא חבילה נפרדת. ראו [[הריפואים של אוצריא|Related-Repos]]. לפני הפצה או שימוש בקוד, עיין ב־[LICENSE](https://github.com/Otzaria/otzaria/blob/f4085b9efa12dbf6800c8641b0c5d52342a192ee/LICENSE) ובתנאי התרומה שב־README; אין להסיק רישיון של האפליקציה מרישיון של אחת התלויות.

## דפים קשורים

- [[ארכיטקטורה|Architecture]]
- [[רצף האתחול|App-Startup]]
- [[רכיבי UI|UI-Components]]
- [[מערכת העיצוב|Theme-and-Design]]
- [[פיתוח תוספים|Plugin-Development]]

## מקורות בקוד

- [AGENTS.md](https://github.com/Otzaria/otzaria/blob/f4085b9efa12dbf6800c8641b0c5d52342a192ee/AGENTS.md), [README](https://github.com/Otzaria/otzaria/blob/f4085b9efa12dbf6800c8641b0c5d52342a192ee/README.md)
- [תלויות](https://github.com/Otzaria/otzaria/blob/f4085b9efa12dbf6800c8641b0c5d52342a192ee/pubspec.yaml), [נעילת תלויות](https://github.com/Otzaria/otzaria/blob/f4085b9efa12dbf6800c8641b0c5d52342a192ee/pubspec.lock)
- [בדיקות CI](https://github.com/Otzaria/otzaria/blob/f4085b9efa12dbf6800c8641b0c5d52342a192ee/.github/workflows/flutter_tests.yml), [בנייה והפצה](https://github.com/Otzaria/otzaria/blob/f4085b9efa12dbf6800c8641b0c5d52342a192ee/.github/workflows/build-and-announce.yml)
- [מפת בדיקות](https://github.com/Otzaria/otzaria/blob/f4085b9efa12dbf6800c8641b0c5d52342a192ee/docs/agent_test_map.md), [הנחיות UI](https://github.com/Otzaria/otzaria/blob/f4085b9efa12dbf6800c8641b0c5d52342a192ee/docs/agent_ui_reference.md)
- [הגדרות בנייה לדוגמה](https://github.com/Otzaria/otzaria/blob/f4085b9efa12dbf6800c8641b0c5d52342a192ee/dart_defines.example.json), [מסייע ההורדה](https://github.com/Otzaria/otzaria/blob/f4085b9efa12dbf6800c8641b0c5d52342a192ee/docs/download_assistant.md)

</div>
