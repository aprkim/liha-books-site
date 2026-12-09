# Handoff

Where this project left off. Claude Code updates this at the end of every session.
The Command Center project reads it each weekday morning to plan April's day.

## Next from Command Center
(none yet)

## Done
- **URL policy (9 Dec 2026, April, final):** two permanent URLs. `/waitlist/` = always-on signup form with no dates or prices (after the cohort-1 survey, drop the $99 question and the 2027년 1월 label, then leave it alone). `/course/` = course intro + payment / recordings. Until that page exists, `course/index.html` is a tiny redirect to /waitlist/ (JS replace keeps ?utm_ query, meta refresh fallback, noindex, canonical to /waitlist/). The waitlist page moved from /course/ to /waitlist/; canonical and og:url point there, GA buy click uses {from: waitlist}.
- **/waitlist top simplified (9 Dec 2026):** brand line moved to a small "Liha Books" footer link, top is now label + headline + 2-line description only, label "2027년 1월 개강 예정" (page goal is email list + demand data only, so no seat limit, minimum or payment wording), one-line description, format line "녹화 강의 + 줌 라이브 2회 · 4주 과정" moved under the $99 question, centered book block (cover 130px mobile / 160px desktop styled as a thin paperback (soft shadow, one faint spine crease), links to Amazon in a new tab with GA buy_amazon_click {from: waitlist}, caption "이 방법으로 만든 제 책")
- **/course rewrite (9 Dec 2026):** headline "내가 만든 그림책, 아마존에서 실물로 받아보기" with the old title as a small label, tools named (Midjourney, Claude, Figma, KDP), format line "녹화 강의 + 줌 라이브 2회 · 4주 과정 · 1월 개강", book cover + author line, required fields marked with *, a city/time zone box when "그 외" is picked (sent inside the same "where" answer as "그 외 (city)", so the Google Form is unchanged), price question now "$99라면 신청하시겠어요?" 네/고민돼요/아니요, "어떤 그림책" text box replaced by "그림책을 왜 만들고 싶으세요?" multi-select chips: 우리 아이에게 선물 / 가족 이야기 남기기 / 그림책 작가가 꿈이라서 / 아이 교육·수업 자료로 / 아마존에 내 책 올려 보기 / 기타 (기타 opens a text box, saved as "기타 (text)"; all saved in the same book column, comma-joined), "(여러 개 가능)" next to multi-select questions, button "모집 시작 알림 받기", thank-you "알림 신청 완료!" + line break + "모집이 시작되면 제일 먼저 알려드릴게요." under a thin hand-drawn-style check circle (SVG, draws in), no emoji, darker button/chip/small-text colors for contrast.
- **/course: January picture book course waitlist** (0fe9fb0). Live at https://books.lihallc.com/course/.
  - Korean, mobile-first page. It has a title, description, form, and thank-you screen, plus OG tags with the book cover (og.jpg).
  - The form posts to the Google Form "1월 그림책 강의 대기 명단" (April's Google account). The form has 5 short-answer questions, none required, and no sign-in.
  - Responses go to the Google Sheet "그림책 강의 대기 명단 (응답)".
    - The **Form Responses 1** tab keeps every submission with its timestamp.
    - The **명단** tab shows only the latest row for each email (SORTN formula). Download CSV from that tab.
  - The 2 test rows from `waitlist-test@lihallc.com` were kept on purpose (April's call).
  - GA event: `course_waitlist_submit`.
- **Reviews**
  - Two-line attribution: name and role, then "AMAZON REVIEW · US/CANADA" (033e07c).
  - Names and roles come only from what's on Amazon: Sharon, *raising a half-Korean son*; Yoori; Davy, *grandparent*; Sue (9413206, 3ab3da2).
  - On desktop, the attribution sits at the bottom of each card, so cards side by side line up (3700be7).
  - April decided reviewer permission isn't needed for public Amazon reviews. If a reviewer asks, take their name or quote down right away.
- **Buy buttons**
  - Hero cleanup: one accent color, series label above the headline, "Buy on Amazon · $12.99" (f903740).
  - The Peek inside button now matches the hero button (daa1eb0).
  - "In Canada? Buy on Amazon.ca" is under both buttons (bfb6e00, aca38a6).
- Signup card copy is English-first, with a Korean subheading (51619c9).
- Earlier: Book JSON-LD, the Peek inside video (a3b517b), the footer Instagram link (dbe4e9e), the first reviews section (bbfea18), aprkim.com and lihallc.com updates, and the Puddle copy change (onpuddle 95e99d0).
- **Security cleanup (outside this repo, 9 Dec 2026)**
  - `~/.claude/settings.json`: allow rules cut from 494 to 25 read-only ones, and `skipDangerousModePermissionPrompt` removed. Backups are `*.bak-20261209`.
  - Gmail and Google Drive connectors are off.
  - The GitHub CLI token no longer has `delete_repo`.
  - New global rules in `~/.claude/CLAUDE.md`: "go" before any commit or deploy, a mobile check for UI changes, no em-dashes in copy.
- All site changes above are live and were checked on books.lihallc.com.

- Review quotes now match the Amazon text: Sharon's full sentence, and Yoori's ends with "…" because the original continues.
- lihallc.com (`code_LihaLLC`): both "Brand" nav links now point to `/brand/`, so there's no redirect.
- YouTube: public playlist "Raising a Bilingual Kid" (PLI3hAUAVmKNQ): Mommy Short, *Call Me Umma*, *I speak Korean*, then the 4-year-old book Short. The book page links to it under the dedication ("Watch our story: raising a bilingual kid"), starting at the first video. GA event: `youtube_click`. The footer stays Instagram only. The Mommy Short now has an English title and description.
- Security decisions: keep Auto mode for everyday site and copy work, and switch to Ask for sign-ins, payments, production data, or long unattended runs. `Read(//Users/aprkim/**)` stays; April decided reading is fine.

## Unfinished
(none)

## Next step
Post https://books.lihallc.com/waitlist/ on Threads. Check that the preview shows "내가 만든 그림책, 아마존에서 실물로 받아보기" / "2027년 1월 그림책 강의 · 모집 시작 알림 받기" and the book cover. Then check the 명단 tab in the response sheet for the first real signups.

## Blockers
- Goodreads author claim is waiting on approval. After approval, add the Goodreads author URL to `author.sameAs` in the JSON-LD.
- The Spotify infringement report on the spam episode (6CkSFrUsLxaFibrOJknfgQ) is waiting on Spotify. Once the episode is removed, use Google's "Remove outdated content" tool.
- The Sori Blocks App Store link "doesn't open" for April, but the app is live and the link is correct. Next: April says where she opened it and what she saw.
