# שיעור 4 — תשובות

## 1. ל-backend אין `ports`. איך stats מגיע אליו, ואיך הדפדפן?
stats מגיע אליו דרך הרשת הפנימית ש-Compose יצר, לפי השם: `http://backend:5000`. הדפדפן לא מגיע אליו ישירות בכלל: הוא מדבר רק עם Nginx בפורט 8080, ו-Nginx מעביר את הבקשות של `/api/` ל-backend בתוך הרשת.

## 2. מה קורה למוצרים אחרי `down` ו-`up`? ואחרי `down -v`?
אחרי `down` ו-`up` המוצרים נשארים, כי הם שמורים ב-named volume ‏`postgres-data`, ו-`down` מוחק את ה-containers אבל לא את ה-volumes. ‏`down -v` מוחק גם את ה-named volumes, ולכן המוצרים נמחקים, ובהפעלה הבאה `init.sql` ירוץ שוב על מסד ריק.

## 3. איזה סוג volume הוא `../sql/init.sql:/docker-entrypoint-initdb.d/init.sql`?
זה bind mount: הצד השמאלי הוא נתיב לקובץ במחשב (מתחיל ב-`..`), ולא שם של volume. אם משנים את `init.sql` אחרי שהמסד כבר נוצר, לא קורה כלום, כי postgres מריץ את הקבצים בתיקייה הזו רק בהפעלה הראשונה, כשתיקיית הנתונים ריקה.

## 4. מה שם הרשת ומה שם ה-volume?
הרשת נקראת `docker_default` וה-volume נקרא `docker_postgres-data`. ‏Compose מוסיף לכל שם את שם הפרויקט, שהוא שם התיקייה שבה נמצא הקובץ (`docker`). לרשת הוא נותן את השם `default` כי לא הגדרנו רשת בעצמנו, ול-volume את השם שכתבנו תחת `volumes:`.

## 5. מה יש ב-image הסופי של `Dockerfile.multistage`, ולמה אין `CMD`?
ב-image הסופי יש רק Nginx, תיקיית `dist` המוכנה (`index.html`, `app.js`, `style.css`) ו-`nginx.conf`. אין בו Node, אין את `build.js` ואין את קבצי המקור. אין `CMD` כי ה-image של `nginx:alpine` כבר מגדיר פקודת הפעלה שמריצה את Nginx, והיא עוברת בירושה. ל-stats לא צריך multi-stage כי אין לו שלב בנייה: אותו Node שמריץ אותו הוא כל מה שצריך, ואין מה להשאיר מאחור.

## 6. שלושת הגדלים, ולמה `multi` כמעט בגודל של `single`
מהפלט של `docker images shoplist-frontend`:

| image | DISK USAGE | CONTENT SIZE |
|---|---|---|
| `single` | 102MB | 28.8MB |
| `multi` | 102MB | 28.8MB |
| `kitchen` | 244MB | 62.8MB |

`kitchen` הוא השלב הראשון, עם כל Node, ולכן הוא גדול בהרבה. `multi` ו-`single` שניהם מבוססים על `nginx:alpine` עם אותם שלושה קבצים קטנים, ולכן הגודל כמעט זהה. ההבדל היחיד הוא שב-`multi` הקבצים עברו בנייה (`app.js` בלי הערות, ושורת Build ב-HTML), וזה הבדל של בתים בודדים.

## 7. למה `/api/stats` מגיע ל-stats, ומה קורה ל-`/api/products`?
‏Nginx בוחר את ה-location עם התחילית **הארוכה ביותר** שמתאימה. ‏`/api/stats` ארוך יותר מ-`/api/`, ולכן הוא מנצח והבקשה עוברת ל-stats. בבקשה ל-`/api/products`, הלוכסן בסוף `http://backend:5000/` גורם ל-Nginx להחליף את החלק `/api/` שהתאים בלוכסן, ולכן backend מקבל `/products`, שזה הנתיב שהוא באמת מכיר.
