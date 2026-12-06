Use this system to design every Inxhiniering Prokim post, story and share image for Instagram and Facebook. Start from a template in Components, take values from `tokens.json`, and follow the rules below. Write all copy in Albanian.

## Content fundamentals

- Write the company name as "Inxhiniering Prokim", never "Prokim Inxhiniering". The logo artwork itself stays as designed.
- Address the reader with the formal "ju": "Matni pH-në", "Kërkoni ofertë", "Na shkruani në WhatsApp".
- Write plain, technically precise standard Albanian, like an engineer explaining a task. Use familiar Kosovo trade terms: "me shumicë", "porosi", "ofertë", "dërgesë".
- Use "cilësi", not "kualitet", in written copy.
- Use no superlatives and no comparatives: no "më i madh", "kryesor", "numri një", "më i mirë". State facts instead: "që nga 1993", "nga 25 L deri në IBC 1000 L", "furnizim në të gjithë Kosovën".
- Do not state where the company manufactures or where products come from. No "prodhuar në ...", no origin or sourcing lines.
- Never play down a hazard. No emoji, no memes, no exclamation marks on industrial or safety posts.
- Never show a price on acids, chlorine or hypochlorite. Close the sale with "Kërkoni ofertë në WhatsApp".
- Never write "pa rrezik", "jo toksik", "natyral" or "miqësor me mjedisin" about a disinfectant or biocide.
- Put this line on every post that mentions a disinfectant, chlorine or biocide: "Përdorni biocidet në mënyrë të sigurt. Lexoni gjithmonë etiketën dhe informacionin e produktit para përdorimit." Counsel has not yet confirmed it as the legal wording for Kosovo.
- Do not claim ISO, REACH or any certificate unless the certificate exists.
- Other brands of the company never appear in Prokim templates, handles, links or ad accounts.

Real examples (sample copy, verify facts before publishing):

- "Hapja e pishinës në 5 hapa"
- "Kurrë mos përzieni klorin me acid."
- "Nga 25 L deri në IBC 1000 L: sasia që ju duhet, kur ju duhet."
- "Fletët e sigurisë (SDS) jepen me kërkesë."

## Visual foundations

**Colour.** The brand is black, white and cardboard tan, taken from the logo and the box.

- Paper posts: ground `surface`, text `foreground`, secondary text `muted-foreground`.
- Ink posts (safety, announcements): ground `background` in the Ink theme, text `foreground`.
- Kraft posts (product): ground `kraft`, all text and the mark in `on-kraft`.
- `kraft` is a fill, a rule or the eyebrow diamond. Never set text in `kraft` on `background` in Paper (2.1:1).
- `destructive` marks a hazard, on safety posts only, as the `tag hazard`. Its text must be 24px or larger or bold 19px or larger.
- Add no further hue. Do not use separate colours for pool, industry and production: tell the lines apart by the eyebrow label and the headline.

**Type.** Montserrat for headlines, Inter for everything else (both from Google Fonts).

- Headlines: `post-headline` 88px / 800, or `post-headline-sm` 64px / 700 when copy runs past 40 characters. Line height 1.15.
- Body: `post-body` 36px / 400, 40 words at most.
- Eyebrow: `post-eyebrow` in capitals with the kraft diamond before it.
- Footer lines: `post-footer`.
- Stories: `story-headline` and `story-body`.
- Do not use any other typeface or monospace.

**Layout.**

- Feed posts are 1080 x 1350 px (`feed-w`, `feed-h`). Keep text and the logo inside the centred 1012 px (`feed-safe-w`) so they survive the Instagram profile-grid crop to 3:4.
- Outer margin is `space-6` (72px) on every side. Every feed post ends in the 96px footer band (`space-7`) with the lockup on the left and `prokimchem.com` on the right.
- One headline, one supporting idea and one call to action per post.
- Stories are 1080 x 1920 px. Keep text and the logo out of the top `story-safe-top` (250px) and bottom `story-safe-bottom` (340px).
- Facebook link previews and website share images are 1200 x 630 px (`link-w`, `link-h`).
- Use the same 1080 x 1350 export for Facebook feed posts as for Instagram.

**Shape.** Flat, no shadows, no gradients. Corners use `radius-lg` (photos, cards), `radius-md` (spec boxes, buttons, tags) and `radius-sm` (the diamond). Hairlines use `border`.

**Photography and graphics.** Posts are graphic-led. Tip cards, checklists, do and don't columns, fact tiles, Q&A and dosing tables carry the message with type, the kraft diamond and the grounds alone, with no photograph.

- Use a real photograph only when it is clean: a tight pack shot on a plain kraft or paper backdrop with the label readable, a label close-up, a truck or van outdoors, or a team portrait in gloves and goggles.
- Never show a wide interior of the warehouse, floors, shelving, stacked pallets or clutter. If a frame needs cropping to hide the setting, crop it or use a graphic template.
- Photo-led posts are at most 1 in 10. Never stock images, never bare hands on an acid, never an unlabelled container.
- Pack-shot tip: shoot at a window, on a kraft or white sheet, label facing the camera, close enough that nothing else is in frame, then export 4:5.
- Use the official GHS pictograms where a post shows a hazard class; do not redraw them.

**Motion.** None in the system. Reels are planned separately.

## Logo

- The mark is a rotated rounded square with two cut channels. Use `assets/Logos/prokim-mark-ink.svg`, `-paper.svg` or `-kraft.svg`; never alter the path.
- The lockup is the mark plus the two-line wordmark: PROKIM (Montserrat 800) over INXHINIERING (Montserrat 600, capitals, wide tracking). The wordmark is typeset live; there is no official wordmark file yet.
- Colour: `foreground` on Paper and Ink, `on-kraft` on kraft. Never white on kraft.
- Clear space: half the mark's height on every side. Minimum mark height: 36px on a 1080px canvas.
- Profile photo: the mark alone, centred at about 56% of the circle, on `background` (Ink) or `kraft`. The same image serves Instagram, Facebook, WhatsApp Business and Viber.

## Iconography

- No icon set. Use the kraft diamond for bullets and eyebrows, and official GHS pictograms for hazards.
- No emoji in any post. Use the arrow character "→" only for the carousel cue.

## Templates

| Template | Use it for | Ground |
|---|---|---|
| PostTip | Tips and tricks, numbered checklists, how-to (default) | Paper (`surface`) |
| PostEducation | Longer guides and step carousels | Paper (`surface`) |
| PostCompare | Do and don't, myth and fact, storage and mixing rules | Paper or Ink |
| PostSafety | One hazard warning, PPE, first aid | Ink (`background`, dark theme) |
| PostFacts | Coverage, pack sizes, how to order, FAQ | Paper (`surface`) |
| PostProduct | One product, pack sizes, SDS available | Kraft |
| PostDelivery | Clean outdoor or portrait photograph, rare | Photo, Paper text panel |
| Story | Tip of the week, reminder, delivery alert | Paper |
| LinkPreview | Facebook link share, website share image | Ink band with kraft panel |

See `social-playbook.md` for content mix, cadence and the caption structure.
