# בוחן שיעור 3: מיכל ארונספלד

1. ב
2. ג
3. שרת שעומד בכניסה, מקבל את כל הבקשות מהדפדפן ומעביר כל אחת לשירות המתאים מאחוריו (אצלנו Nginx מעביר את `/api/` ל-backend).
4. ב
5. היא מגיעה כ-`/products`. בגלל הלוכסן בסוף `proxy_pass http://backend:5000/`, ‏Nginx מוריד את החלק `/api/` שהתאים ל-location, ומדביק את השאר אחרי הכתובת.
6. כי רק Nginx מדבר איתו, דרך הרשת הפנימית של Compose ולפי השם `backend`. אין סיבה לפתוח אותו מהמחשב, וזה גם בטוח יותר.
7. `down` עוצר ומוחק את ה-containers ואת הרשת, אבל ה-volumes נשארים. `down -v` מוחק גם את ה-volumes, ולכן גם את המידע (המוצרים).
8. ב
9. `depends_on` רק דואג שה-container של postgres **יתחיל** לפני ה-backend, אבל לא מחכה שמסד הנתונים יהיה **מוכן** לקבל חיבורים. בשביל זה צריך `healthcheck` ו-`condition: service_healthy`.
10. ב
11. הראשונה היא named volume: ‏Docker מנהל אותו ושומר בו את המידע של postgres לאורך זמן. השנייה היא bind mount: קובץ מהמחשב שלנו שמוצג בתוך ה-container (אצלנו כדי ש-postgres יריץ אותו בהפעלה הראשונה).
12. ב
13. `docker compose config`
14. כי הקובץ נכנס ל-Git וכל מי שרואה את הריפו רואה את הסיסמה. במקום זה שמים את הסיסמה בקובץ `.env` (שמוסיפים ל-`.gitignore`) ומפנים אליו מה-compose עם `${POSTGRES_PASSWORD}`.
15. כי ב-`nginx.conf` יש `proxy_pass` לשמות `backend` ו-`stats`. מחוץ לרשת של Compose השמות האלה לא קיימים, Nginx לא מצליח למצוא אותם בהפעלה ונופל עם שגיאה (host not found in upstream).
