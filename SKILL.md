---
name: hebrew-microcopy-guide
description: Hebrew guidance for writing and reviewing product UI text, such as buttons, instructions, forms, messages, counts, prices, and mixed Hebrew-English lines. A companion to general microcopy guidance, not a replacement for it.
---

# Hebrew microcopy guide

Use this guide to write or review Hebrew interface text. For general microcopy principles, see [better-microcopy](https://github.com/rileycx/better-microcopy) by Riley Hennigh.

Keep the product's existing Hebrew when it is already consistent. A point marked **optional** is a house-style choice; don't change acceptable text just to match it.

## Addressing the reader

1. **Don't default to masculine singular for a mixed audience.** Use wording that includes everyone: `אפשר להמשיך` or `החשבון שלך מוכן`, rather than `אתה יכול להמשיך`. Address one gender when the product is meant for that gender or the person's preference is known. [N] [M1]
2. **Choose a neutral form that fits the sentence.** Use an impersonal phrase (`יש להזין כתובת`, `ניתן לשנות את ההגדרות`), words spelled the same for both genders (`שמרת`, `שלך`, `איתך`), or the plural (`תוכלו לשנות את ההגדרות`). The plural is grammatically masculine but widely accepted for groups. [A] [M1] [N]
3. **Replace gender slashes and dots inside words with a whole neutral phrase.** Write `יש לבחור קובץ` instead of `בחר/י קובץ`. These split forms make reading harder and can trouble people using a screen reader. Microsoft allows a slash only as a last resort, after a placeholder for a person's name. [A] [M1]
4. **Keep one form of address within a line or paragraph**, and preferably across the page. Write `בחרו קובץ ולחצו על „העלאה”`, not `בחרו קובץ ואז לחץ על „העלאה”`. [N]

## Buttons and instructions

5. **Label buttons with a verbal noun.** Write `שמירה`, `הדפסה`, or `שליחת הודעה`, rather than `שמור` or `לשמור`. [M1]
6. **Write instructions in the plural imperative.** Write `לחצו על „שמירה”` or `בחרו קובץ`. If the product addresses readers impersonally throughout, `יש ללחוץ על „שמירה”` is also neutral. [M1] [A]
7. **Optional:** if an existing product consistently uses another clear button form, such as the infinitive `לשמור`, keep that form unless there is another reason to change it. [N]

## Counts

8. **Give each count the right Hebrew form.** Hebrew plural categories in CLDR are `one`, `two`, and `other`. For integers, 1 is `one`, 2 is `two`, and 0 and 3 upward are `other`. Example: `הודעה אחת`, `שתי הודעות`, `5 הודעות`. Check the output with 0, 1, 2, and 5, and with decimals if they can occur. [C1]
9. **Use dual forms for two units of time.** Write `יומיים`, `שעתיים`, `שנתיים`, and likewise `פעמיים`. Other nouns take the plural: `שני קבצים`, `2 קבצים`. If the interface shows digits throughout, `2 ימים` is understandable; prefer the dual in full sentences. [A4]
10. **Match numbers, verbs, and adjectives to the noun's grammatical gender.** Write `שני קבצים חדשים` and `שתי הודעות חדשות`. Check the surrounding words in every count: `נותר קובץ אחד`, `נותרה הודעה אחת`. [A5] [A6] [M1]
11. **Check how many plural forms your i18n system supports** before writing count templates, for example whether it can output a separate string for 2. Current CLDR no longer has a `many` category for Hebrew; it was removed in CLDR 42. [C1]

## Mixed Hebrew, Latin, and numbers

12. **Set the page direction to right-to-left:** `<html lang="he" dir="rtl">`. [W3C2]
13. **Isolate names and other inserted text whose direction may vary.** In HTML: `הקובץ <bdi>report.pdf</bdi> נשמר`. In plain text, put U+2068 before the inserted text and U+2069 after it. Use isolates instead of the older embedding controls U+202A, U+202B, and U+202C. [W3C1]
14. **Join a one-letter Hebrew prefix to a number or Latin text with a maqaf or hyphen and no spaces.** Write `ב־12` and `ל־PDF`, not `ב- 12`. The Academy uses the Hebrew maqaf (U+05BE). A hyphen-minus, as in `ל-PDF`, is also common; keep whichever one the product already uses. [A2] [M1]

## Prices and percentages

15. **Generate prices with locale formatting and use the same format throughout**, for example `new Intl.NumberFormat('he-IL', { style: 'currency', currency: 'ILS' }).format(100)`. In Hebrew text, the shekel sign appears to the left of the number. The Academy and CLDR agree on that position and differ only on spacing: the Academy describes no space as customary, while CLDR inserts a non-breaking space. [A3] [C2]
16. **Write percentages with the percent sign directly after the digits; the sign appears to the right of the number**, as in `הנחה של 15%`. [A3]

## Terminology

17. **Use the term your readers know, even if it isn't a literal translation.** A familiar transliteration such as `צ'אט` or `אינטרנט` can read better than a rare Hebrew equivalent. Transliterate only words that are familiar in that form; otherwise choose a natural Hebrew phrase. [N] [M1]
18. **Check short Hebrew labels for a second meaning.** `ביטול` can mean dismissing a dialog or undoing an action. If a dialog has both actions, label the second one `שחזור השינוי הקודם`. Similarly, use `סיום ניווט` rather than `יציאה` to stop navigation. [N]

## Sources

- [A] Academy of the Hebrew Language, [על כתיבה שוויונית](https://hebrew-academy.org.il/%d7%a2%d7%9c-%d7%9b%d7%aa%d7%99%d7%91%d7%94-%d7%a9%d7%95%d7%95%d7%99%d7%95%d7%a0%d7%99%d7%aa/), published 15.03.2021.
- [A2] Academy of the Hebrew Language, [מקף](https://hebrew-academy.org.il/category/%d7%9e%d7%a7%d7%a3/), section "32 – מקף: שימושים", item ה and note א.
- [A3] Academy of the Hebrew Language, [כתיבת מספרים](https://hebrew-academy.org.il/%d7%9b%d7%aa%d7%99%d7%91%d7%aa-%d7%9e%d7%a1%d7%a4%d7%a8%d7%99%d7%9d/), section ה, updated 21.09.2021.
- [A4] Academy of the Hebrew Language, [בארבע עיניים – זוגי בתפקיד ריבוי](https://hebrew-academy.org.il/%d7%91%d7%90%d7%a8%d7%91%d7%a2-%d7%a2%d7%99%d7%a0%d7%99%d7%99%d7%9d-%d7%96%d7%95%d7%92%d7%99-%d7%91%d7%aa%d7%a4%d7%a7%d7%99%d7%93-%d7%a8%d7%99%d7%91%d7%95%d7%99/).
- [A5] Academy of the Hebrew Language, [4.3 השימוש בשם המספר](https://hebrew-academy.org.il/topic/hahlatot/grammardecisions/terminology-ordinance/4-3-%d7%94%d7%a9%d7%99%d7%9e%d7%95%d7%a9-%d7%91%d7%a9%d7%9d-%d7%94%d7%9e%d7%a1%d7%a4%d7%a8/).
- [A6] Academy of the Hebrew Language, [שני פנים או שתי פנים?](https://hebrew-academy.org.il/%d7%a9%d7%a0%d7%99-%d7%a4%d7%a0%d7%99%d7%9d-%d7%90%d7%95-%d7%a9%d7%aa%d7%99-%d7%a4%d7%a0%d7%99%d7%9d/).
- [C1] Unicode CLDR, [plurals.xml](https://github.com/unicode-org/cldr/blob/main/common/supplemental/plurals.xml), cardinal rules for `he`, checked on `main` and on tags release-41 through release-49-1.
- [C2] Unicode CLDR, [he.xml](https://github.com/unicode-org/cldr/blob/main/common/main/he.xml), Hebrew number and currency format patterns.
- [M1] Microsoft, [Hebrew Localization Style Guide](https://download.microsoft.com/download/a/2/f/a2ff07cc-afca-4db8-9ed7-fd1b706abf1c/heb-isr-StyleGuide.pdf), sections 3.1, 4.1.3, 4.1.4, and 4.1.12.
- [N] Inbal Reshef, [מיקרו-קופי כחול-לבן: אתגרים ופתרונות לכתיבה בעברית](https://www.microcopim.co.il/post/hebrew-challenges), Nemala, 2018. The gender-neutral options listed there are drawn from Kinneret Yifrah's book.
- [W3C1] W3C Internationalization, [Inline markup and bidirectional text in HTML](https://www.w3.org/International/articles/inline-bidi-markup/).
- [W3C2] W3C Internationalization, [Structural markup and right-to-left text in HTML](https://www.w3.org/International/questions/qa-html-dir).
