# הבית שאנחנו בונים

מפת האני מאמין של המשפחה: חזון, ערכי ליבה, קווים מנחים, קווים אדומים, גבולות ומסורות. בונים אותה יחד במפגש זוגי, ושני בני הזוג עורכים מכל מכשיר.

## איך משתמשים
- **עריכה:** לוחצים על "עריכה" ואז על פתק, כדי לשנות אותו או למחוק. "+ הוספה" בכל ענף מוסיף פתק. גם לחיצה על החזון או על שם המשפחה פותחת עריכה.
- **היסטוריה:** כל שינוי נשמר עם שם מי שערך ושעה. "שחזור" מחזיר את המפה למצב שלפני השינוי, והשחזור עצמו נשמר גם הוא בהיסטוריה.
- **שיתוף:** "פתיחת מפה משותפת" ואז "שליחת הזמנה". בן או בת הזוג פותחים את הקישור ומצטרפים.

## הפעלה
- GitHub Pages מהענף `main`, תיקיית השורש.
- עד שמגדירים Firebase, המפה נשמרת רק במכשיר (localStorage).

## חיבור Firebase (פעם אחת)
1. ב-[Firebase Console](https://console.firebase.google.com) פותחים פרויקט חדש. כדאי לא להשתמש בפרויקט של Baby Boss.
2. Build ← Authentication ← Sign-in method ← מפעילים **Anonymous**.
3. Build ← Firestore Database ← Create database (production mode, אזור `eur3`).
4. Firestore ← Rules ← מדביקים את התוכן של `firestore.rules` ← Publish.
5. Project settings ← Your apps ← Web app ← מעתיקים את האובייקט `firebaseConfig`.
6. ב-`index.html` מחליפים את `const FB_CFG = null;` באובייקט הזה. הוא לא סודי, וההגנה היא ה-rules.
7. Authentication ← Settings ← Authorized domains ← מוסיפים `eigenmodes.github.io`.

## אבטחה
- כמו ב-Baby Boss: כניסה אנונימית ברקע, וקוד משפחה של 28 תווים אקראיים בקישור ההזמנה. מי שמחזיק את הקישור יכול לצפות ולערוך.
- ה-rules מתירים רק `get` לפי קוד, לא `list`, כך שאי אפשר למצוא מפות של אחרים. מחיקה של המפה או של ההיסטוריה חסומה.
- לא לפרסם את הקישור. אם הוא דלף, פותחים מפה חדשה ומעבירים את התוכן אליה.
- עלות: תוכנית Spark החינמית מספיקה בגדול. לא צריך Blaze.

## מבנה
- `index.html`: האפליקציה כולה, כולל התוכן ההתחלתי.
- `firestore.rules`: חוקי הגישה.
- `fonts/`: Secular One ו-Varela Round (SIL OFL), מצומצמים לעברית ולטיניות.

## קרדיטים
תהליך עיצוב: design-router (eigenmodes/design-engineering-toolkit), huashu-design, taste-skill, Anthropic frontend-design. השפה הוויזואלית ממשיכה את eigenmodes/kids-games.
