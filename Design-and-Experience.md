# Design and experience

The design brief was one sentence: **a reader should get the point in ten seconds and find proof in one click.**

## Layout

- **Sticky identity column** (desktop): name, rotating headline, status, location, work authorization, resume, and a section index that tracks your scroll.
- **One long page**, in the order a reader's questions come:

| Section | Answers |
|---|---|
| About | Who is this, in one line? |
| **Leadership** | What has he led, and can I check it? |
| Approach | How does he think? Six principles, each with proof |
| Work | What has he built? Cards with live demos and code |
| Experience | Where did the numbers come from? |
| Skills | Can he really do X? Hover a skill for its evidence |
| Research | Thesis result and papers |
| Shipping | What has he pushed lately? Live from GitHub |
| Contact | Email, or question the AI first |

## The Leadership section

- **Role card** with a "Counted from GitHub" date badge and an **Ask my AI to verify this** button.
- **Six numbers**, each linking to the GitHub search it was counted from.
- **Radius of impact**: concentric rings from me, to the team, to 28 engineers, to three partner teams, to the people using the platform. Hover or tap a ring to light up its row.
- **Four case studies**: problem → what I did → outcome → receipts.
- **Programs I scoped**, with the volunteer PRs shipped under each.

## Motion with a purpose

- Numbers count up on scroll, but the server HTML has the real values, so crawlers, link previews and no-JS readers see them.
- Headings split in, cards reveal, rings scale in.
- Everything turns off under `prefers-reduced-motion`.

## Details

- Dark and light themes from shared color tokens.
- ⌘K command menu for sections and projects.
- Responsive from 375 px phones up; the impact map switches layout by container width, not screen width.
- Open Graph card, JSON-LD, sitemap, robots, and security headers (`nosniff`, `DENY` framing, strict referrer, no camera, mic or location).

Next: [Deploy and operations](Deploy-and-Operations)
