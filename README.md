# Daily Element Horoscope

A personal daily horoscope based on the Chinese five elements (五行). It's a single static page with no build step and no server.

On first visit, a pop-up asks for name, birth date and time, place of birth, gender, a focus area and an optional email. From those it calculates the person's four-pillar chart (年月日時) and reads each day against it:

- **Luck score** (0–100) for the day, plus scores for career, money, love and health
- **Ten Gods reading**: today's element against the person's Day Master
- **Animal check**: today's animal against the birth-year and birth-day animals (clash, harmony, trine)
- **10-year luck cycle** (direction set by gender and the year's polarity)
- **Western Sun sign** and how today's Sun sign relates to it
- **Lucky element, colour, direction and numbers**, and good and careful hours
- Thai day colours
- **Today's card**: a card that can only be drawn on the day itself and saved as an image. There are 60 to collect, one per day pillar.
- **Today's guide**: what to wear, eat and skip, which direction to face, the best time of day, a two-minute ritual, and who to spend time with or give space to
- **Sky**: the moon phase and solar term, plus alerts for special days (birthday, pillar return, clash day, new solar term, new or full moon)
- **Week ahead** with a teaser for tomorrow, a **daily streak**, an **evening check-in** that compares the reading with how the day actually went, and a downloadable **calendar reminder** (.ics)
- **Copy**, **Open in mail app**, **Share** (on phones) and an optional **Send email** via EmailJS

Profiles are saved in the visitor's own browser (localStorage). Nothing is sent anywhere unless the visitor emails a summary.

## Deploy on GitHub Pages

1. Create a new repository on GitHub, for example `daily-horoscope`.
2. Upload `index.html` and this `README.md` to the root of the repo (**Add file → Upload files**), then commit.
3. Go to **Settings → Pages**. Under **Build and deployment**, set **Source: Deploy from a branch**, **Branch: `main`**, folder **`/ (root)`**, then **Save**.
4. After a minute or two, the site is live at `https://<your-username>.github.io/daily-horoscope/`.

To change anything later, edit `index.html` on GitHub and commit. Pages redeploys automatically.

## How the page remembers visitors

Everything (profile, collected cards, check-ins and streak; email is not part of the profile, the share box only remembers the last address used) is saved on the visitor's device, with no account or server:

- It's stored in three places at once: localStorage, IndexedDB and a cookie for the profile. If the browser clears one, the page restores it from the others on the next visit.
- Each visit refreshes the saved copies, so the memory keeps rolling forward.
- The page asks the browser for persistent storage, so Chrome, Edge and Firefox shouldn't clear it under storage pressure.
- **Forget me** at the bottom of the page erases everything after a second tap.

**iPhone / Safari:** Safari deletes a website's saved data after 7 days with no visit, so visitors who come back at least once a week keep everything. Private browsing never keeps data.

## Audience and safety

- **For ages 13 and up.** Wording is written for everyday life: "Study & work" and "Money" instead of career and wealth, and the almanac's adult items in everyday terms ("Making big commitments" instead of signing contracts). Day types have friendly names (Pressure, Rivalry, Rebel), with the traditional Chinese names shown alongside.
- **A safety note sits under the almanac lists:** never delay medical care, safety decisions or deadlines because of it.
- **Scores are centred on a normal day.** In a simulation of 60 people aged 13–25 over a year: about 8% Low-key, 27% Mixed, 27% Fair, 25% Good and 14% Excellent days. Rare cards need a score of 90 or more, or a special day.
- **Privacy:** the pop-up says what's stored (on the device only) and that the birthplace name is sent to Open-Meteo to find its time zone. Only the name the visitor goes by is needed; a first name is fine.
- **Thai weekday colours** are optional (a tick box in the profile, off by default), so the Chinese and Thai colour systems never contradict each other for people who don't follow both.
- **Leap-day birthdays** (29 February) are celebrated on 28 February in non-leap years.
- **Accessibility:** checked with axe-core against WCAG 2 AA, with no violations.

## Turn on real email sending (optional)

Without setup, **Open in mail app** and **Copy summary** already work. To send directly from the page:

1. Sign up at <https://www.emailjs.com> (the free tier is about 200 emails a month).
2. **Email Services → Add New Service**: connect your Gmail or other mailbox and note the **Service ID**.
3. **Email Templates → Create New Template**:
   - **To Email:** `{{to_email}}`
   - **Subject:** `{{subject}}`
   - **Content:**
     ```
     Hi {{to_name}},

     {{message}}
     ```
   Save it and note the **Template ID**.
4. **Account → General**: copy your **Public Key**.
5. In `index.html`, find this line near the top of the second `<script>` and fill in the three values:
   ```js
   const EMAILJS={publicKey:"",serviceId:"",templateId:""};
   ```
6. Commit. A red **Send email** button appears in the summary box.

The public key is meant to be visible in browser code. To stop others from using your quota, add your Pages domain under EmailJS **Account → Security → Allowed origins**.

## How the calculations work

- **Day pillar**: counted from a fixed reference (1 Jan 2000 = 戊午). It's checked against known dates, for example 1 Oct 1949 = 甲子.
- **Year and month**: these change at the solar terms (節). The year starts at Li Chun, when the Sun reaches 315°, about 4 February. The Sun's position comes from a standard astronomical formula and is accurate to about ±10 minutes.
- **Hour**: uses true solar time, meaning clock time corrected for the birthplace's longitude and the equation of time. A birth at 23:00 solar time or later counts as the next day.
- **Luck cycles**: the starting age is the number of days to the next or previous solar term divided by 3. Cycles run forward for a Yang year + male or Yin year + female, and backward otherwise.
- **Daily colours**: use the Chinese daily dressing method (五行穿衣), based on the element of the day's animal. The top colour (大吉) is the element it produces, the second (次吉) is the same element, and the colour to avoid (不宜) is the element it controls. These are the same for everyone, and the page adds a note when they also suit the person's chart.
- **Lucky directions**: the traditional Wealth God (財神) and Joy God (喜神) directions for the day.
- **Lucky hours**: each day's 6 auspicious Yellow Path hours (黃道吉時) from the almanac, which change with the day's animal. The page ranks them for you, using your birth hour, day animal and helpful elements, and only recommends waking hours (05:00–21:00). The careful hour is the one that clashes with the day, plus any that clash with your own day animal.
- **Lucky numbers**: today's element number (yang days take the first of the traditional pair, yin days the second), your numerology personal day number, and the two combined into a two-digit number.
- **Thai colours**: the Maha Taksa (ทักษา) weekday system, giving work (เดช), money (มูละ), luck (ศรี) and avoid (กาลกิณี).
- **Personal signals**: each profile detail adds its own line and score effect:
  - **Birth date**: Chinese birth-year and day animals against today's animal, and today's Moon sign against your Sun sign.
  - **Birth time**: your birth-hour animal against today's animal, and personal best hours.
  - **Birthplace** (with time): corrects your birth time to local sun time and gives your Rising sign. Each day it shows which house (area of life) today's Moon lights up, which lifts or lowers the matching area score. Your Rising sign is also printed on your card.
  - **Name**: Pythagorean numerology name number against today's personal day number (from your birth date).
  - **Gender** (male or female): sets the direction of the 10-year luck cycles. Each day, today's element is read against your current luck period (or your childhood pillar before it starts). It also flags your partner star (Wealth for men, Officer for women) and children-and-legacy star (Officer for men, Output for women). Career, money and health advice is the same for everyone, and gender moves the score by at most ±1.
- **Daily card**: personal to each visitor and each date. It shows the day's pillar read against the visitor's own Day Master (for example, "tests your Gentle Rain"), a message matched to that relationship, a word of the day, the personal day number and Moon sign, and constellation art generated from the date, name and birth date. A **Rare card** badge appears on special days: birthday, pillar return, number day, Moon in your sign or a high-luck day.
- **Astronomy**: Sun, Moon and Rising sign come from standard formulas. Checked against the PyEphem library, the Moon is within 0.03° and the Rising sign within 0.05°.
- **Chart strength and helpful elements**: a simple count of the visible stems and branches, with the month branch counted double. Hidden stems aren't used.

**Birthplace** is free text. The page looks it up with the free Open-Meteo geocoding service (no key needed) to get its longitude and time zone. The UTC offset at the moment of birth comes from the browser's time-zone history, so daylight saving and old offsets (for example Singapore's UTC+7:30 before 1982) are handled automatically. If the lookup fails, the page uses a built-in list of about 70 cities, then the visitor's device time zone. Visitors can see which place was used under **My chart**, and can set longitude and time zone themselves under **Advanced** in the profile pop-up.

This is for entertainment and reflection, not a substitute for professional advice.
