# מתחילים מ-image רשמי של Python, בגרסה מדויקת וקטנה
FROM python:3.11-slim

# תיקיית העבודה בתוך ה-container: כל הפקודות הבאות רצות בה
WORKDIR /app

# מעתיקים קודם רק את רשימת הספריות, כדי שה-cache של השלב הבא יישמר כשמשנים רק את הקוד
COPY requirements.txt .

# מתקינים את Flask. הדגלים trusted-host נדרשים ברשת של נטפרי
RUN pip install --no-cache-dir --trusted-host pypi.org --trusted-host files.pythonhosted.org -r requirements.txt

# רק עכשיו מעתיקים את הקוד עצמו
COPY app.py .

# מתעדים שהשרת מאזין בפורט 8000 (כך כתוב ב-app.py)
EXPOSE 8000

# הפקודה שמפעילה את השרת, בצורת exec (עם סוגריים מרובעים)
CMD ["python", "app.py"]
