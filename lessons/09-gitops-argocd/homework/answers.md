# שיעור 9 — תשובות

## 1. למה ה-pipeline ב-GitHub לא יכול להריץ `helm upgrade` על ה-cluster שלי?
ה-cluster רץ ב-Docker Desktop על המחשב שלי בבית, ואין לו כתובת באינטרנט. ה-runner של GitHub רץ על מחשב בענן, ואין לו דרך להגיע אליו (וגם הייתי צריכה לשמור ב-GitHub מפתח גישה ל-cluster). לכן משתמשים בגישת pull: Argo CD יושב בתוך ה-cluster ויוצא בעצמו אל GitHub, כי יציאה החוצה תמיד מותרת.

## 2. מה ההבדל בין Sync status ל-Health status? דוגמה ל-Synced וגם Degraded.
Sync status עונה על השאלה "האם מה שרץ ב-cluster זהה למה שכתוב ב-Git". Health status עונה על השאלה "האם מה שרץ באמת עובד". הם לא תלויים זה בזה. דוגמה: ב-`values-registry.yaml` כתובה תגית של image שלא קיים ב-ghcr. ה-cluster בדיוק כמו Git, ולכן Synced, אבל ה-pods נתקעים ב-`ImagePullBackOff`, ולכן Degraded.

## 3. למה `helm list -n shop` ריק, למרות ש-ShopList רץ?
Argo CD לא מריץ `helm install`. הוא משתמש ב-Helm רק כדי לייצר YAML עם `helm template` (ראיתי את זה בהודעת השגיאה כשחסרה הסיסמה), ואז מחיל את ה-YAML בעצמו. `helm list` מציג רק releases ש-Helm התקין ושמר עליהם רישום, ולכן אין לו מה להציג.

## 4. מה היה קורה בלי `selfHeal` אחרי `kubectl scale`?
Argo CD היה רואה שב-cluster רצים 4 עותקים וב-Git כתוב 2, ומסמן את האפליקציה OutOfSync. אבל הוא לא היה מתקן, וארבעת ה-pods של stats היו נשארים לרוץ עד שמישהו היה לוחץ SYNC או עושה commit חדש. כלומר הסחף היה מתגלה, אבל לא מתוקן.

## 5. למה חוזרים אחורה עם `git revert`, ולא עם `helm rollback` או הכפתור ב-Argo CD?
Git הוא מקור האמת. `helm rollback` לא רלוונטי, כי אין release של Helm לחזור אליו (שאלה 3). הכפתור ב-Argo CD מחזיר רק את ה-cluster, אבל ב-Git עדיין כתובה הגרסה החדשה, ולכן עם `automated` ו-`selfHeal` הוא היה מחזיר אותה תוך שניות. `git revert` משנה את Git עצמו, ה-cluster הולך אחריו, ונשאר תיעוד של מי ביטל, מתי ולמה.

## 6. למה ה-push של ה-job ‏deploy לא מפעיל את ה-pipeline שוב, בלולאה?
ה-job עושה push עם ה-`GITHUB_TOKEN` של ה-workflow. GitHub לא מפעיל ריצות חדשות של workflows מאירועים שנוצרו עם ה-token הזה, בדיוק כדי למנוע לולאות כאלה. לכן ה-commit של `Deploy ...` נכנס לריפו בלי להפעיל ריצה נוספת.

## 7. למה ה-job של deploy צריך `needs: build`? מה היה קורה בלעדיו?
`needs: build` מבטיח ש-deploy ירוץ רק אחרי ששלושת ה-images נבנו והועלו ל-ghcr בהצלחה. בלעדיו ה-jobs היו רצים במקביל, ו-deploy היה יכול לכתוב את התגית החדשה ב-Git לפני שה-image קיים. אז Argo CD היה מנסה להוריד image שלא קיים, וה-pods היו נתקעים ב-`ImagePullBackOff`. וגם אם build נכשל, היינו כותבים ב-Git תגית שלעולם לא תהיה קיימת.

## 8. איך עונים על "מה רץ עכשיו ב-cluster?" בלי `kubectl`?
מסתכלים ב-Git: בקובץ `helm/shoplist/values-registry.yaml` כתובה התגית שרצה עכשיו, וה-commit האחרון מסוג `Deploy <תגית>` מראה מתי היא נכנסה ומאיזה commit של קוד. אפשר גם להיכנס לאתר של Argo CD, ולראות שם Synced ל-commit האחרון, ובמסך HISTORY AND ROLLBACK את כל הגרסאות שרצו, מי עשה אותן ומתי.
