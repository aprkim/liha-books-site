# Handoff

Where this project left off. Claude Code updates this at the end of every session.
The Command Center project reads it each weekday morning to plan April's day.

## Next from Command Center
(none yet)

## Done
- Book JSON-LD: Book details, character (Liha), author sameAs (aprkim.com, Amazon author page), publisher sameAs (Instagram). Validated on validator.schema.org.
- Peek inside: 36-second look-inside video (click to play, poster, `preload="none"`) plus a second Buy on Amazon button that copies the hero's Amazon link (a3b517b).
- Footer: Instagram link to @lihabooks with a "책 소식 · Follow along" label (dbe4e9e).
- "What readers say": 4 five-star Amazon reviews, no reviewer names. Edit the `REVIEWS` list in `index.html` to add more. Includes a "Read all reviews on Amazon →" link (bbfea18).
- Other repos, same session:
  - aprkim.com Links section now links to the book.
  - lihallc.com: Puddle and Sori Blocks cards added, products reordered, founder line added; the brand page has Puddle and Sori Blocks dots.
- All of the above is live and was checked on the live sites.

## Unfinished
- lihallc.com (`code_LihaLLC`): the two "Brand" links point to `/brand`, which redirects to `/brand/`. The fix is to change them to `/brand/` in `index.html:246` and `brand/index.html:302`. April hasn't approved it yet.
- Puddle (`~/00_dev/onpuddle`): April said not to do Puddle work from this project. Copy edits are sitting there uncommitted in `public/index.html`, `src/i18n/ko.js` and `src/listings.js`:
  - remove "Apps made by moms go first." in English and Korean
  - new "Your app here" text
  - That clone is 90 commits behind origin, and `src/admin.js` also has a change that this session didn't make.
  - Whoever works on Puddle next should look at it before pulling.

## Next step
On a real iPhone, open https://books.lihallc.com in Safari and in the Instagram in-app browser. Play the Peek inside video with sound, then tap both Buy on Amazon buttons and "Read all reviews on Amazon →". Each should open the Amazon page for B0HJD826DJ.

## Blockers
- Goodreads author claim is waiting on approval. After approval, add the Goodreads author URL to `author.sameAs` in the JSON-LD.
- Reviewer names can't go on the page until each reviewer gives permission. Until then, attributions show region and role only.
- The Spotify infringement report on the spam episode (6CkSFrUsLxaFibrOJknfgQ) is waiting on Spotify. Once the episode is removed, use Google's "Remove outdated content" tool.
- The Sori Blocks App Store link "doesn't open" for April, but the app is live and the link is correct. Next step: April says where she opened it and what she saw.
