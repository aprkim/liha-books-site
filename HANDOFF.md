# Handoff

Where this project left off. Claude Code updates this at the end of every session.
The Command Center project reads it each weekday morning to plan April's day.

## Next from Command Center
(none yet)

## Done
- **URL policy (9 Dec 2026, April, final):** two permanent URLs. `/waitlist/` = always-on signup form with no dates or prices (the $99 question and the 2027년 1월 label were removed on 14 Dec 2026; leave it alone apart from the banner below). `/course/` = course intro + payment / recordings. Until that page exists, `course/index.html` is a tiny redirect to /waitlist/ (JS replace keeps ?utm_ query, meta refresh fallback, noindex, canonical to /waitlist/). The waitlist page moved from /course/ to /waitlist/; canonical and og:url point there, GA buy click uses {from: waitlist}.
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
  - Names and roles come only from what's on Amazon (9413206, 3ab3da2).
  - Six cards since 10 Dec 2026 (2b17e47): Sharon, Susan / Davy, Cactus Jack / Yoori, R.S. Sue was dropped. Phones show only the first 4; the "Read all reviews on Amazon" link covers the rest. Cards live in the `REVIEWS` array in index.html.
  - On desktop, the attribution sits at the bottom of each card, so cards side by side line up (3700be7).
  - April decided reviewer permission isn't needed for public Amazon reviews. If a reviewer asks, take their name or quote down right away.
- **Buy buttons**
  - Hero cleanup: one accent color, series label above the headline, "Buy on Amazon · $12.99" (f903740).
  - The Peek inside button now matches the hero button (daa1eb0).
  - "In Canada? Buy on Amazon.ca" is under both buttons (bfb6e00, aca38a6).
- Signup card copy is English-first, with a Korean subheading (51619c9). Shortened on 10 Dec 2026 (3c06623): "Free printable: Liha's first 12 Korean words. No Korean needed."
- **English waitlist (10 Dec 2026):** https://books.lihallc.com/waitlist/en/ (a62eae5), same Google Form as the Korean page; English answer values (US / Canada / Other, Yes / Maybe / No) tell the rows apart. GA `course_waitlist_submit` gets `lang: 'en'`. Title is Georgia italic (0c2e19f); April finds it off and still has to pick a font (A Noto Serif like the Korean page, B Lora, C Fraunces + Source Serif). `/course/en/` redirects to `/waitlist/en/` keeping ?utm_ (d2b5e73).
- **Response sheet dashboard (10 Dec 2026, done by April):** 명단 tab formula is split in two cells: A1 `={'Form Responses 1'!A1:F1}`, A2 `=SORTN(SORT(FILTER(...)), 9^9, 2, 2, TRUE)` (one row per email, latest answer). A **Summary** tab (first tab) counts people from 명단: total, English page, where, $99 answer, why, hardest part, plus typed 기타 reasons and cities. All counts skip `waitlist-test@lihallc.com`. A new answer choice on the pages needs a new line in the Summary formula.
- Instagram bio links cleaned up (no ?utm_ in the visible link).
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
- **/course/ cohort 1 sales page:** live since 11 Dec 2026 (6ee71e0); Stripe checkout live since 12 Dec (353d3a9). The "1기 신청하기" button opens the Stripe Payment Link in the same tab (one constant `STRIPE_LINK` at the top of `course/index.html`). GA: `course_checkout_click`. /waitlist/ untouched.
  - Price: top pill "1월 9일 개강 · 4주 · 1기 특가 ~~$99~~ $79". Price card (cleaned up 14 Dec 2026) is three blocks with pink only on the button: (1) gray "1기 · 1월 9일(토) 개강", ~~$99~~ $79, gray "1기 특가 · 2기부터 $99"; (2) thin divider, then "영상 강의 4편 + 줌 라이브 2회 + 자료" and "모집 마감 **1월 2일(토)**"; (3) since 16 Dec 2026 (f306ba5): a row of 12 seat dots (taken #CFC6B8, open rose), "12명 중 8명 신청 완료 · **4자리 남았어요**", the button, and gray "개강 확정! 1월 9일에 만나요." under it. FAQ "인원 제한이 있나요?" (before 환불) says 1기 is 선착순 12명 and links "2기 알림" to /waitlist/. The 12-seat cap is shown on the page only; the Stripe Payment Link does not stop a 13th payment unless a limit is set in Stripe. The "1기 한정 특가" badge is gone.
  - **Seats left (moved 17 Dec 2026 to `/seats.js`):** one number, `var SEATS_TAKEN = 11;` in `/seats.js` (SEATS_TOTAL = 12), loaded by both /course/ and /waitlist/. At 12 the course kicker becomes "1기 마감 · 2기 알림 받기", the "모집 마감 1월 2일(토)" line is removed, and the /waitlist/ "1기 모집 중" banner hides itself. Update it after each payment and push; the hero line, dots and price card text all follow it. The hero now has its own "1기 신청하기" button between the price pill and the book (scrolls to #apply, no GA event) with "**N자리 남았어요** · 1월 2일(토) 마감" under it. At 12, both buttons become "2기 알림 받기" → /waitlist/, both seat lines say "1기 마감됐어요" (hero drops the date), no button links to Stripe and no checkout event fires (the STRIPE_LINK constant itself stays in the code). The 5-person minimum refund is gone: 개강 is confirmed, FAQ 환불 says "1기는 개강이 확정됐어요. 환불 관련 문의는 hello@lihallc.com으로 해 주세요."
  - **Sold-out card (17 Dec 2026):** at 12 of 12 the price card shows only 4 things: "1기 · 3일 만에 마감", "12자리가 모두 찼어요", "2기가 열리면 가장 먼저 알려 드릴게요.", and a "이메일로 알림 받기" button to /waitlist/ (no dots, no price, no bottom line); the hero pill becomes "1기 마감 · 2기 모집 예정" and the hero seat line is dropped. Under 12 nothing changes.
  - 수강 방법 (14 Dec 2026) is three bullets: 결제할 때 영상 볼 이메일(구글 계정) / 유튜브 비공개, 그 이메일로 초대 / 구글 계정은 지금 쓰는 이메일로 바로 만들 수 있음. The 미드저니/클로드 signup line is gone; FAQ "추가 비용이 있나요?" (rewritten 16 Dec 2026, 38de3bb): 미드저니 월 $10~30; 클로드 starts free, on usage limits wait or upgrade to 월 $20; plans are covered at the 개강 라이브, so no need to pay ahead. Nothing on the page tells students to sign up for Claude before VOD 1 (1/6); put that in the welcome email.
  - Copy no longer promises publishing in 4 weeks: "4주 동안 내 그림책을 만들어 / 아마존 출간 준비까지.", FAQ "4주 안에 출간까지 되나요?" (c8b9b2d).
  - **Schedule (changed 14 Dec 2026):** 개강 2027-01-09 (Sat). 개강 라이브 1/9 PT 4pm / ET 7pm = KST 1/10 9am, 90분. Q&A 라이브 1/30 same time = KST 1/31 9am, 60분. VODs on Wednesdays (PT): 1/6 스토리, 1/13 그림, 1/20 레이아웃, 1/27 출간 준비 (KDP publishing process only). 모집 마감 1/2 (Sat). 개강 confirmed (no 5-person minimum since 16 Dec 2026). OG/meta descriptions say 1월 9일 개강.
  - FAQ has a Korea-resident item: same KDP process; Korea-specific parts (본인 인증, 세금 양식, 로열티 받기, 실물 받기) come as a reference guide, and tax/bank details are for each student to confirm. Added 14 Dec 2026: royalties usually go through Payoneer or Wise (Korean banks are hard to receive into directly), and sample copies may not ship straight to Korea. New FAQ "사업자등록이나 입점비가 필요한가요?" (just above 추가 비용): no business registration, KDP signs up under a personal name, no signup/registration/monthly fee; only optional sample copies cost book price + shipping (April paid about $8.50 each in the US). 함께 드리는 자료 lists "한국 거주자 참고 가이드" (April still has to make this guide).
  - Desktop (900px+) has a wider 820px layout; mobile layout unchanged.
- **/waitlist/ is now the always-on form (14 Dec 2026):** $99 question removed (price is no longer sent to the Google Form, so new rows leave that column blank and the Summary $99 counts stop growing), kicker "그림책 강의 · 다음 모집 알림", og/twitter description "그림책 강의 · 다음 모집 알림 받기", meta description has no date, done screen "다음 모집이 시작되면 / 가장 먼저 알려 드릴게요." email, where, book, stuck and the Google Form link are unchanged.
- **Delete the /waitlist/ banner after 2 Jan 2027 (1/2 이후 배너 삭제):** top banner "지금 1기 모집 중이에요 (1월 2일 마감) · 자세히 보기" links to /course/. It is one block in `waitlist/index.html` between `<!-- BANNER` and `<!-- /BANNER -->` (its CSS is inside the block); delete those lines and nothing else.
- Recruit email + 12/29 reminder for the 32 waitlist people: `marketing/recruit-email.md` (kept out of git so it isn't public on the site). **Still has the old schedule** (1월 12일(화), PT 저녁 7시 / ET 밤 10시, 한국 1월 13일 낮 12시) and "같이 출간해요", and "5명이 모이지 않으면 전액 환불해 드립니다." (lines 28 and 59, no longer true on the page); update before sending.

## Next step
After each new Stripe payment, bump `SEATS_TAKEN` in `seats.js` and push. Open https://books.lihallc.com/course/ on a phone, tap "1기 신청하기", and check the Stripe page asks for the viewing email. Then update `marketing/recruit-email.md` to the new schedule (1월 9일 개강) and the "출간 준비" wording, and send it to the 명단 list. Reminder goes out 29 Dec 2026.

## Blockers
- Goodreads author claim is waiting on approval. After approval, add the Goodreads author URL to `author.sameAs` in the JSON-LD.
- The Spotify infringement report on the spam episode (6CkSFrUsLxaFibrOJknfgQ) is waiting on Spotify. Once the episode is removed, use Google's "Remove outdated content" tool.
- The Sori Blocks App Store link "doesn't open" for April, but the app is live and the link is correct. Next: April says where she opened it and what she saw.
