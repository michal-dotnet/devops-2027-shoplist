# שיעור 2 — תשובות

## 1. איזו פקודה תבנה image בשם `greeter` עם התגית `v1`?
מהתיקייה הראשית של הריפו:
```shell
docker build -t greeter:v1 lessons/02-docker-basics/homework/greeter
```
`-t` נותן ל-image שם ותגית, והנתיב בסוף הוא התיקייה שבה נמצא ה-Dockerfile.

## 2. איזו פקודה תריץ אותו ברקע, בשם `greeter`, ב-`http://localhost:9000`?
```shell
docker run -d -p 9000:8000 --name greeter greeter:v1
```
`-d` מריץ ברקע, ו-`-p 9000:8000` מחבר את פורט 9000 במחשב לפורט 8000 בתוך ה-container, שעליו greeter מאזין.

## 3. מה מוסיפים כדי שהברכה תהיה `Shalom`?
את הדגל `-e GREETING=Shalom`, שמגדיר משתנה סביבה בתוך ה-container:
```shell
docker run -d -p 9000:8000 --name greeter -e GREETING=Shalom greeter:v1
```

## 4. מה תחזיר `http://localhost:9000/hello/Rivka` אחרי השינוי?
```json
{"message": "Shalom, Rivka!"}
```

## 5. שיניתן שורה ב-`app.py` ובניתן שוב. מה יסומן `CACHED`?
`FROM`, `WORKDIR`, `COPY requirements.txt` ו-`RUN pip install` יסומנו `CACHED`, כי מה שהם תלויים בו לא השתנה. מ-`COPY app.py` והלאה הכל ירוץ מחדש, כי הקובץ השתנה, ומרגע שאחד השלבים משתנה כל השלבים שאחריו נבנים מחדש. בגלל זה מעתיקים את `requirements.txt` ומתקינים **לפני** שמעתיקים את הקוד: ההתקנה האיטית לא חוזרת על עצמה בכל שינוי קטן בקוד.
