# שיעור 3 — תשובות

## 1. כמה containers ירוצו, וכמה images ייבנו?
ירוצו **שני containers**, אחד לכל service. מבחינת הבנייה, Compose בונה image לכל service שיש לו `build` (שניהם מאותה תיקייה ומאותו Dockerfile, ולכן התוכן שלהם זהה ו-Docker משתמש ב-cache). ההבדל ביניהם הוא רק בזמן ההרצה: משתנה הסביבה `GREETING` והפורט.

## 2. מה מחזירות הכתובות?
- `http://localhost:9001/hello/Rivka` מחזירה `{"message": "Shalom, Rivka!"}`
- `http://localhost:9002/hello/Rivka` מחזירה `{"message": "Hello, Rivka!"}`

אותו קוד, ורק הערך של `GREETING` שונה.

## 3. למה אי אפשר אותו פורט במחשב, אבל אפשר אותו פורט בתוך ה-container?
במחשב יש רק פורט 9001 אחד, ורק תוכנה אחת יכולה להאזין עליו. אם שני services יבקשו אותו פורט, השני ייכשל עם שגיאה שהפורט תפוס. לעומת זאת לכל container יש רשת ו-IP משלו, ולכן שניהם יכולים להאזין על 8000 בתוכם בלי להפריע זה לזה (זה הפורט ש-`app.py` של greeter מאזין עליו).

## 4. מה מוסיפים ל-greeter שלישי בצרפתית?
service שלישי באותה רמה של השניים האחרים:
```yaml
  # greeter בצרפתית: עונה "Bonjour", נגיש בפורט 9003
  greeter-fr:
    build:
      context: ../../02-docker-basics/homework/greeter
    environment:
      GREETING: Bonjour
    ports:
      - "9003:8000"
```

## 5. למה greeter לא צריך volume, ו-postgres כן?
greeter לא שומר שום מידע: הוא רק עונה על בקשות לפי משתנה סביבה, וכשה-container נמחק לא הולך לאיבוד כלום. postgres שומר את המוצרים בקבצים בתוך ה-container, ובלי volume הם היו נמחקים יחד עם ה-container. ה-volume שומר את המידע מחוץ ל-container, כך שהוא נשאר גם אחרי `down` ו-`up`.
