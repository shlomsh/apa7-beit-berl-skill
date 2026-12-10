# APA7 בית ברל – בדיקת ביבליוגרפיה ואיזכורים | APA 7 Beit Berl skill

**סקיל (Skill) ל־Claude ול־Gemini לבדיקת רשימה ביבליוגרפית (ביבליוגרפיה / בבליוגרפיה) ואיזכורים בתוך הטקסט לפי כללי APA 7 של ספריית המכללה האקדמית בית ברל.**

נותנים לו עבודה סמינריונית, עבודה אקדמית או תזה, והוא מחזיר ציון ורשימת תיקונים מסודרת, בלי לשנות את המסמך.

מילות חיפוש: APA7, APA 7, אי פי איי 7, ביבליוגרפיה, בבליוגרפיה, רשימה ביבליוגרפית, רשימת מקורות, איזכורים, ציטוט בתוך הטקסט, כללי ציטוט, בית ברל, המכללה האקדמית בית ברל, Beit Berl, Beit Berl College.

> **לא רשמי.** הפרויקט אינו קשור לבית ברל ואינו מאושר על ידה. במקרה של ספק, ההנחיות של [ספריית בית ברל](https://www.beitberl.ac.il/libraries/main-library/apa7/) וההנחיות של המרצה קובעות.

## מה הוא עושה

- **בדיקה (ברירת המחדל):** מנתח את המסמך, משווה בין האיזכורים לרשימה הביבליוגרפית, בודק כל פריט לפי סוג המקור, ומציג ציון מתוך 100 ורשימת תיקונים לפי חומרה. המסמך לא נערך.
- **תיקון (רק לפי בקשה):** מנסח פריטים מתוקנים, ויכול גם לעצב ב־Google Docs או ב־Word.
- **סוגי מקורות:** ספר, ספר ערוך, פרק בספר ערוך, מאמר בכתב עת, ספר מתורגם, דף אינטרנט, פייסבוק, דוח, כנס, ותזה ועבודת דוקטור, בעברית ובאנגלית.

## התקנה

**כל סוכן (Claude Code, Gemini CLI, Cursor, Codex ועוד), דרך [skills.sh](https://skills.sh):**

```bash
npx skills add shlomsh/apa7-beit-berl-skill
```

### Gemini

1. התקנה לכל הפרויקטים:
   ```bash
   npx skills add shlomsh/apa7-beit-berl-skill -a gemini-cli -g
   ```
2. הפעלת סקילים: מפעילים את `gemini`, מקלידים ‎`/settings`‎ ומפעילים את Agent Skills (זו עדיין תכונה ניסיונית).
3. בדיקה: מקלידים ‎`/skills list`‎. אם הסקיל לא מופיע, מקלידים ‎`/skills reload`‎.
4. שימוש: "תבדוק את הביבליוגרפיה שלי לפי APA7 בית ברל", ומצרפים את העבודה.

**Gemini באתר או באפליקציה (בלי טרמינל):** מעתיקים את התוכן של [SKILL.md](apa7-beit-berl-bibliography/SKILL.md) ויוצרים Gem חדש (Gems → New Gem) עם התוכן בשדה ההוראות.

### Claude

- **Claude.ai או האפליקציה:** מורידים את התיקייה `apa7-beit-berl-bibliography` כקובץ zip ומעלים אותה כסקיל (Settings → Capabilities → Skills).
- **Claude Code:** הפקודה `npx` שלמעלה, או העתקה של התיקייה אל `~/.claude/skills/`.

**עדכון לגרסה החדשה:** `npx skills update`

## הצעת תיקון

מצאתם כלל שהשתנה או טעות? פתחו **Issue** או **Pull Request** עם קישור לעמוד הרלוונטי במדריך של בית ברל. כל שינוי נשמר בהיסטוריית הגרסאות.

---

## English

An unofficial [Agent Skill](https://agentskills.io) for Claude and Gemini that audits APA 7 reference lists and in-text citations according to the **Beit Berl College library guidelines** (Hebrew and English sources). By default it audits a given document and returns a score plus a prioritized fix list, without editing the document. It fixes only on explicit request.

Install: `npx skills add shlomsh/apa7-beit-berl-skill`

Rules extracted from the guide in December 2026 (guide last updated April 2026). Not affiliated with or endorsed by Beit Berl College.
