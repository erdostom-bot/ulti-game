# Ulti — UX review (December 2026)

Reviewed at `origin/main` 2f84212. No production code was changed: this is a write-up with
screenshots and proposals. Hand sort order is out of scope (per tamas).

**How it was tested.** The real server and a production client build ran locally. Three and
four seats were driven in headless Chromium through the actual UI (every click is a real
button or card), with a few rigged deals to reach the rare paths. Hands played: félkez Ulti
with a kontra → rekontra chain and a refused claim; félkez Betli with the mandatory kontra,
szubkontra and *Kimutattom*; base-game red Parti with talon robbing; Parti with trump choice
and 40 + 20; terített no-trump Durchmars; a 4-player buli hand with the dealer sitting out,
then buli end, receipt, settlement; profile, stats and replay with accounts. Every state was
captured at desktop 1440×900 (`-d`), phone portrait 390×844 (`-pp`) and phone landscape
844×390 (`-pl`); seat 3 ran in English (`-en`). All ~240 screenshots are in [`shots/`](shots).

Two things in the screenshots are artefacts of my headless browser, not app bugs: the chat
button and the replay step buttons show an empty box (no emoji font on the server). It is
still a hint that those glyphs depend on the device's fonts.

Severity: **blocks** (cannot do the thing / wrong information) · **slows** (works, costs
time or causes mistakes) · **polish**. Effort: **S** ≤ half a day · **M** 1–2 days · **L** more.

---

## The five changes with the most impact

1. **One action strip, one place for the confirming button** (slows, M). Today the button
   that commits is left, centre, right or full-width, and gold, red, dark red, purple, green
   or brown depending on the screen; three bars commit with no button at all. Proposed
   pattern and before → after for every overlay are in [section 3](#3-interaction-pattern-sheet).
2. **Phones: the table is a 1280×820 desktop canvas shrunk to fit** (blocks on portrait,
   slows on landscape, L). In portrait everything is drawn at 30 % (button text ≈ 4 px,
   cards 28 px wide, two thirds of the screen is empty felt); in landscape at 48 %.
   A landscape-first phone layout is the real fix; a "turn your phone" hint is the S stopgap.
3. **Common actions first, rare ones folded** (slows, S–M). In play the rare *Ellen ulti* /
   *Ellen négy ász* are listed **before** *Kontra Parti* in the same loud red; in bidding the
   nine contract chips are a flat unordered list with no values and no *Parti* chip.
4. **The top bar hides the contract's value, the declarer and the second kontra tag in buli
   games** (blocks, S), and a split premium prints as `-313.3333333333333`, which pushes
   the Rules button off the screen (blocks, S, plain bug).
5. **Suit icons** (slows, S). Suits are named by word only (trump picker, félkez suit row,
   *Makk 20* marriage chips) or by a coloured dot (top-bar trump chip). There are no suit
   assets in the repo beyond the 32 card PNGs, so four small SVGs are needed.

---

## What already works well — please keep

- The brown card-room look, the paper score sheets, and the speech bubbles at each seat.
  Sayings feel like they are said by a person, and they stay until the trick is swept.
- The **action strip above your hand** during play: kontra, jelentés, claim and talon all
  live in one box and never cover the cards. This is the right home for everything
  (the proposal extends it rather than replacing it).
- **Discard + declare in one step** when robbing, with a live preview line
  (*Bemondás: Szimpla — 1 pont*) and talon cards ringed in gold.
- Jelentés announced by default with opt-out; legal cards lit and illegal ones dimmed
  with opacity as well as colour (#7); last card plays itself (#8).
- *Te jössz* in gold at the bottom of the felt, and the glowing ring on the active seat.
- The round sheet's **Parti részletezés** (ütés + jelentés + utolsó ütés + talon) is
  exactly the explanation people ask for at a real table.
- Invite link, rejoin by tab or by account (a second tab took the seat over instantly),
  points history, receipt, replay.
- Ulti's own words stay Hungarian in English; `aria-live` on announcements;
  `prefers-reduced-motion` honoured; Esc closes Rules / Chat / Replay.

---

## 1. Inventory: where the confirming action is today

| Screen | Primary (commits) | Secondary / decline | Notes |
|---|---|---|---|
| Bid, félkez turn ([a05](shots/a05-bid-kontra-options-d.jpg), [a07](shots/a07-bid-kontra-staged-d.jpg)) | **Bemondom**, gold, bottom-left, half width. A second primary **Kontrázok (1)**, red, appears at the far right once a kontra chip is picked | **Passz**, brown, next to Bemondom | Two primaries in one row; the gold one stays on screen (greyed) while the red one is the real commit. Passz goes disabled when anything is picked; the reason is a hover tooltip only |
| Bid, opener with 12 cards ([c18](shots/c18-discard-declare-hu-d.jpg)) | **Bemondom**, gold, full width | none | Label never mentions the talon it also puts down |
| Rob offer ([c04](shots/c04-rob-offer-d.jpg)) | **Talon felvétele**, gold, left | **Passz**, brown, right, same size | |
| Talon + hozámondás ([a14](shots/a14-postdeal-ready-hozam-picked-d.jpg)) | full-width gold; label changes *Válassz 2 lapot* → *Talon lerakása* → *Talon + hozámondás* | none | Last label is identical to the panel title; the instruction is repeated above the hand |
| Trump choice ([c19](shots/c19-trump-choice-d.jpg)) | three brown text buttons in a **centred modal**; one click commits | none, no way back | The overlay dims the hand you are choosing from |
| Kontra with a card ([a18](shots/a18-play-defender-first-card-kontra-d.jpg)) | **no button** — the card commits | *Mégse* only when all are staged | Red toggle buttons; the 11 px italic *kártya lerakásakor véglegesül* appears twice |
| Jelentés ([c20](shots/c20-after-trump-marriage-bar-d.jpg)) | **no button** — the card commits | click a chip to opt out | Gold chips, different look from the kontra toggles next to them |
| Kontra negotiation ([a22](shots/a22-nego-declarer-d.jpg), [a24](shots/a24-nego-declarer-staged-d.jpg)) | **Rekontra (1)**, dark red, centre — it *replaces* Mehet | **Mehet**, same dark red, same slot | Decline and commit share one slot and one colour |
| Negotiation, betli ([b08](shots/b08-betli-nego-defender-d.jpg)) | **Szubkontra**, one click, no staging | **Mehet** | Different model from the trump negotiation |
| Declarer between tricks ([a28](shots/a28-play-declarer-between-tricks-d.jpg)) | **Nincs több ütés**, purple — **no confirm**, shows your hand at once | **Bedobom**, brown → *Igen* (red, left) / *Mégse* (outline, right) ([a33](shots/a33-bedobom-confirm-d.jpg)) | The less reversible of the two has no confirm |
| Claim vote ([a29](shots/a29-claim-vote-defender-d.jpg)) | **Elfogadom**, green, left | **Elutasítom**, red, right | |
| Round sheet ([a37](shots/a37-round-result-declarer-d.jpg)) | **Következő leosztás**, dark brown, centred | none | |
| Buli end ([g01](shots/g01-buli-over-d.jpg)) | **Következő buli** and **Elszámolás**, identical, side by side; **Nyugta** below | | No hierarchy between three buttons |
| Elszámolás ([g03](shots/g03-elszamolas-host-d.jpg)) | **Lezárás**, red, right | **Vissza**, dark, left | |
| Room options ([02](shots/02-options-d.jpg)) | **Szoba létrehozása**, gold, **left** | **Mégse**, right | |
| Sign in / register | **Belépek**, gold, **right** | **Mégse**, left | Opposite order to the options modal |

Six colours mean "go" (gold, red, dark red, purple, green, dark brown); the commit button is
in five different positions; three bars have none.

---

## 2. Findings by phase

### Lobby, options, waiting room

- **House rules are invisible until you have joined** (slows, S). The invite screen
  ([03](shots/03-invite-d.jpg)) asks for a name only; the *Házirend* list appears after you
  sit ([04](shots/04-waiting-d.jpg)). → Show the same list on the invite screen.
- **Waiting room on a phone** ([04-pp](shots/04-waiting-pp.jpg)): the room-code pill is
  wider than the screen, and *Játék indítása* sits below Players, House rules and Chat
  (slows, S). → Wrap the pill; pin the start button to the bottom.
- **Options modal** ([02-pp](shots/02-options-pp.jpg)) is clear and its defaults are visible.
  Small things: the redeal toggle changes its own label instead of being a two-way choice;
  primary is on the left here and on the right in sign-in (polish, S).
- The draw screen ([05](shots/05-draw-d.jpg)) is good. With seat order and first dealer
  shown, it could also say who sits out first with four players (polish, S).

### Bidding

- **No *Parti* chip** (slows, S). A plain Parti is "pick nothing, pick a suit, press
  Bemondom" ([a01](shots/a01-bid-myturn-d.jpg)); the most common bid in the game is the only
  one without a button. The hint line *Válassz színt vagy Színtelen* does not say so.
- **Chips are unordered and carry no value** (slows, M). Ulti · Négy ász · 40-100 · 20-100 ·
  Durchmars · Betli · Piros betli · Terített betli · Terített durchmars. You learn that a
  pick is too low only afterwards, from the button text *Magasabbat kell mondani*
  ([c07](shots/c07-rob-too-low-d.jpg)). → Order by value, print the value on each chip for the
  current round (×4 in félkez), dim what cannot beat the standing bid. Grouping in section 4.
- **Passz silently disables** when anything is selected, explained only by a `title`
  tooltip, which never shows on touch (slows, S). → Keep Passz enabled and let it clear the
  selection, or show the reason as text.
- **Mandatory kontra** ([b02](shots/b02-bid-mandatory-kontra-d.jpg)) is handled well
  (pre-selected, one press). The explanation is 11 px at the very bottom; move it into the
  prompt line (polish, S).
- **Bemutatott ulti** covers the revealer's seat tag ([a05](shots/a05-bid-kontra-options-d.jpg),
  "Ulti (Zöld)" is cut) (polish, S).
- **Four players** ([f03](shots/f03-4p-bid-myturn-d.jpg)): the chips wrap to a third row and
  the panel touches two seats. Folding rare contracts fixes this as a side effect.
- **Waiting state** ([a02](shots/a02-bid-waiting-d.jpg)) is a big empty panel saying
  *X következik…*; fine, but it could show what each player has said so far in one line
  (polish, S).

### Talon and trump

- **Trump choice dims your cards and cannot be undone** (slows, S). One click on a
  word-only button fixes the trump ([c19](shots/c19-trump-choice-d.jpg)); after that there is
  no control to change it even though nothing has been sent to the server yet
  ([c20](shots/c20-after-trump-marriage-bar-d.jpg)). → Move it into the action strip, leave
  the hand lit, show suit icons and how many cards you hold of each, allow changing until
  the lead.
- **The talon instruction is in two places** with different wording
  ([a14](shots/a14-postdeal-ready-hozam-picked-d.jpg)) (polish, S).
- *Talon megtekintése* works well ([a17](shots/a17-talon-peek-d.jpg)).

### Play

- **Top bar clips the contract in buli games** (blocks, S). At 1440 px the buli scoreboard
  keeps its width and the contract side gives way: *érték*, *felvevő* and the second kontra
  tag are cut ([a34](shots/a34-midplay-declarer-d.jpg) shows only "Ulti: Rekontra", cut
  mid-pill; the Parti tag is missing). Without buli the same bar is complete
  ([c16](shots/c16-trickpile-hover-s1-d.jpg)). → Never clip the contract: let kontra tags wrap
  to a second line, or move the scoreboard's U/B badges into its click-through.
- **Kontra is shown twice in two notations** — "Ulti: Rekontra" in the top bar and
  "Ulti ×16" in the strip (polish, S). → One tag: *Ulti ×16 · Rekontra*.
- **Rare before common** (slows, S): a defender's first card offers *Ellen ulti · Ellen négy
  ász · Kontra Parti* in that order, all red ([c10](shots/c10-defender-first-card-base-d.jpg));
  when the partner has already kontra'd, the two ellen buttons are the only loud thing on
  screen ([f10](shots/f10-4p-play-myturn-pl.jpg)).
- **A single tap plays a card, and takes the staged kontra and jelentés with it**
  (slows, M). Fine with a mouse (hover lifts the card first); on touch there is no preview,
  and a mis-tap is a card *and* a ×2. → Setting "tap to lift, tap again to play", on by
  default on touch devices; never applied to the auto-played last card (#8).
- **Nincs több ütés has no confirm** and immediately shows your hand to the defenders;
  *Bedobom* next to it does have one (slows, S).
- **The claimed hand is covered by speech bubbles** ([a29](shots/a29-claim-vote-defender-d.jpg):
  *Rekontra: Parti* and *Mehet* sit on the cards you are asked to judge) (slows, S).
- **Open hands are unreadable** (slows, S–M). Terített, the sitter's view and claims overlap
  the cards so far that only the last one shows its face
  ([d04](shots/d04-teritett-revealed-defender-d.jpg), [f09](shots/f09-sitter-during-play-d.jpg));
  court cards have no corner index at all. → Two rows or a wider fan for open hands, with at
  least the top third of every card visible. (This is spacing, not sort order.)
- **Won tricks open on hover only** ([c16](shots/c16-trickpile-hover-s1-d.jpg)) — unreachable
  on touch (slows, S). → Tap to open, tap outside to close.
- **Negotiation labels**: the declarer's button always says *Rekontra* and a defender's
  always *Szubkontra*, whatever the step is ([b11](shots/b11-betli-declarer-nego-plus-claim-en-d.jpg):
  after a szubkontra the declarer is still offered "Rekontra") (polish, S).
- **Waiting text is tiny** — *Kontra-egyeztetés — az ellenfelek szubkontrázhat…* is 11 px
  italic ([a26](shots/a26-nego-declarer-waiting-d.jpg)) (polish, S).

### Whose turn, slow players, connection

- **No sign that you are offline** (blocks, S). `connected` is used on the lobby only; at the
  table nothing changes when the network drops ([c12](shots/c12-me-offline-d.jpg), taken 4 s
  after cutting the connection). → A banner *Nincs kapcsolat — újracsatlakozás…* and a
  short *Visszacsatlakoztál* when the resync lands.
- **Others' absence shows late**: a *nincs itt* chip appears only once the server notices
  the socket is gone ([c11](shots/c11-other-player-offline-d.jpg): nothing yet after 4 s)
  (slows, S).
- **No turn timer and no nudge** (slows, M). Nothing says how long someone has been
  thinking; there is no sound or tab-title change when it becomes your turn. → A quiet
  elapsed-time ring on the active seat after ~15 s, *(●) Te jössz* in the tab title, and an
  optional chime. I would not add a forced timeout without asking the table.
- **A replaced tab looks alive** ([c14](shots/c14-replaced-toast-en-d.jpg)): a 5-second toast,
  then the old table stays on screen, frozen (slows, S). → Full-screen *A játék egy másik
  ablakban folytatódik* with a *Folytatom itt* button.

### Errors

- Toasts sit **on top of your cards** at the bottom centre and vanish after 5 s
  ([h02](shots/h02-chat-open-ratelimit-toast-d.jpg)) (polish, S). → Show them in the action
  strip's prompt line.
- Most engine errors are bare (*Not your turn*, *Cannot pass now*, *Illegal card play*,
  translated one-to-one). The UI already prevents most of them, so the ones that still
  reach a player should carry the rule: *Színre színt kell tenni*, *Felül kell ütni*,
  *Az ulti hetesét csak utolsónak játszhatod ki* (polish, M — needs the server to say why).

### End of hand

- **The Tét column is a row of bare factors**: `4 ×16 ×4 ×2 (bukó)` wrapped over two lines
  ([a37](shots/a37-round-result-declarer-d.jpg)) (slows, M). → Labelled factors:
  *alap 4 · rekontra ×16 · félkéz ×4 · bukott ulti ×2 = −512*.
- **A defender has to work out their own result.** The sheet speaks from the declarer's
  side (*Összesen (felvevő) vesztett −534*), and in buli everybody else shows +0 with no
  explanation; the sentence *Buliban csak a felvevő pontja számít* exists only in the
  history modal ([b14](shots/b14-history-modal-d.jpg)) (slows, S). → Add that line to the
  sheet, and a one-line "for you" summary.
- **The sheet hides the table** (slows, S): you cannot look at the last trick or the cards
  once it is up. → A *Mutasd az asztalt* press-and-hold, or show the last trick on the sheet.
- **Unrounded numbers** (blocks, S, bug). A premium split three ways prints
  `+16.666666666666668` and totals `-313.3333333333333` on the buli sheet, the scoreboard
  and the settlement ([g01](shots/g01-buli-over-d.jpg), [g03](shots/g03-elszamolas-host-d.jpg));
  the scoreboard then pushes Rules and the language switch off the screen.
- **Buli end** has three equal buttons; *Következő buli* should be the primary, the other
  two secondary (polish, S).
- **Elszámolás** is clear: who pays whom with the fewest transfers is exactly what is
  wanted. It would help to say in one line how the balance comes from the points
  (*mindenki mindenkivel: (pontod − az övé) × tét*) (polish, S).

### Four players, dealer sitting out

- Works: the sitter sees the three hands, hidden ones are labelled, the top bar goes compact.
- The sitter's own area is one italic sentence ([f09](shots/f09-sitter-during-play-d.jpg)),
  while the hands they came to watch are the unreadable overlapped strips above. → Give the
  sitter the open-hands layout from the Play section (slows, S–M).
- The *Elrejtem / Megmutatom* control is 11 px under the seat
  ([f05](shots/f05-hand-hidden-toggle-d.jpg)); easy to miss, and its state is a small dot
  (polish, S).
- The sitter still gets *Következő leosztás* and must press it, which is right, but nothing
  tells the others who they are waiting for; *2/4 kész* could name the missing players
  (polish, S).

### Phone

- **Portrait** ([a18-pp](shots/a18-play-defender-first-card-kontra-pp.jpg),
  [a05-pp](shots/a05-bid-kontra-options-pp.jpg)): scale 0.30. The canvas becomes 1280 × 2769
  design pixels, so the felt is a tall empty column and every control is a third of its
  size. Not playable.
- **Landscape** ([a18-pl](shots/a18-play-defender-first-card-kontra-pl.jpg),
  [c19-pl](shots/c19-trump-choice-pl.jpg)): scale 0.48. Readable with effort; kontra buttons
  are about 15 px tall, chips 17 px, far under a 44 px touch target; cards are 44 px wide.
- Lobby, options, waiting room, rules and profile are ordinary responsive pages and are
  fine on a phone.
- Recommendation: (S) below ~700 px wide in portrait, show *Fordítsd el a telefont*;
  (L) a landscape phone layout — hand across the full width at the bottom, action strip
  directly above it at full size, top bar reduced to contract · trump · value, opponents
  as compact name plates, scoreboard behind a tap. The shared action strip from section 3
  is the prerequisite, which is one more reason to do it first.

### English

- The policy is "Ulti words stay Hungarian", but it is applied three ways: left alone
  (*Mehet*, *Ellen négy ász*, *Szubkontra Ulti*), glossed (*Bedobom (concede)*,
  *Kimutattom (show hand)*, *Nincs több ütés (claim rest)*, *Settlement (Elszámolás)*), and
  translated outright (*Színtelen* → *No trump*, *Sima* → *Normal*, *jelentés* →
  *marriages*, *Bemondom* → *Declare*). → One rule: game terms stay Hungarian with the
  gloss in a tooltip / the Rules glossary; pure UI verbs are translated (polish, S).
- *Normal* for *Sima* reads as a difficulty level; *Plain* or *Sima (not Piros)* is clearer.
- *1 tricks* ([c14](shots/c14-replaced-toast-en-d.jpg)) — no plural handling (polish, S).
- Card images have alt text from internal ids in both languages (`makk kiraly`).

### Accessibility

- **Cards are `<img onClick>`**: not focusable, no role, no keyboard play. Tab moves through
  buttons only (blocks for keyboard users, M).
- **No `:focus-visible` style**; the browser's default ring is nearly invisible on the dark
  panels (slows, S).
- **Kontra toggles differ mostly by colour**: staged vs. not is `#a8352b` vs `#8f2a22`
  (about 1.2 : 1) plus a thin outline (slows, S). → Same selected look as the bid chips, with a ✓.
- Trump is a coloured dot plus a word; fine with the word, better with the suit icon.
- Text contrast is mostly good (cream on dark ≥ 10 : 1; hint text 5.5 : 1 but 11 px).
  Disabled buttons at 40 % opacity fall under 3 : 1.
- Icon buttons have labels (*Chat*, *Némítás*); the HU / EN pair is a proper radiogroup.

### Sound and settings

- The speaker toggle is fine where it is. With custom sounds (#13) arriving, and tap-to-play
  and a turn chime proposed here, the top bar should get **one settings popover** (voice,
  own actions, chime, tap behaviour, language) rather than more buttons (polish, M).

### Profile, stats, replay

- **Settings checkbox is broken** ([e01](shots/e01-profile-d.jpg)): the global
  `input { width: 100% }` stretches the checkbox, so the box floats in the middle and its
  label sits at the far right (polish, S).
- Stats and replay are solid ([e02](shots/e02-advanced-stats-d.jpg), [e04](shots/e04-replay-d.jpg)).
  The kontra table states that ellen mondások are not counted — worth adding, since it is
  the data needed for the frequency question.

---

## 3. Interaction pattern sheet

Written so it can be adopted as a rule in `CLAUDE.md`.

**One action strip.** Everything the game asks of a player is asked in one box docked
directly above their hand. It never covers the hand or the trick. The bid panel may be
taller, but its bottom row is this same strip.

![pattern](shots/mock-0.jpg)

1. **Prompt** (left, serif, gold): what is being asked, in one line, with the context that
   matters beside it (what you must beat, what stands, what it costs). Errors appear here.
2. **Choices** are chips. A chip only ever toggles; it never commits. Selected = filled gold
   with a ✓, the same everywhere. Unavailable = dimmed, still visible.
3. **Rare options** sit behind one dashed *Több ▾* / *Ellen… ▾* chip at the end of the row.
4. **Decline** (Passz / Mehet / Mégse / Elutasítom): brown, immediately left of the primary,
   always enabled.
5. **Primary**: the right-most button, 44 px high, at least 150 px wide, gold. Its label is a
   first-person verb that names the result: *Bemondom*, *Kontrázok*, *Rekontrázok*,
   *Lerakom*, *Makk az adu*, *Elfogadom*. Exactly one per strip. While nothing valid is
   selected it is disabled and the prompt says what is missing.
6. **Red is for the one destructive action** (*Bedobom*, *Lezárás*). Kontra is not red.
7. **Sayings that ride on a card** (kontra in teljes kéz, jelentés) keep the game's rule —
   the card is the confirmation — and the primary slot shows *what the card will carry*
   instead of a button.
8. **Keyboard**: Enter = primary; Esc = clear the selection or cancel a confirm, never a
   game move; one letter for the decline (P Passz, M Mehet); 1–9 toggle the chips; ← → and
   Enter for cards. Shortcuts are printed on the buttons.
9. **Confirm only what cannot be taken back and gives information away**: *Bedobom* and
   *Nincs több ütés / Kimutattom*. Nothing else gets an "are you sure".

Before → proposed:

| Screen | Today | Proposed |
|---|---|---|
| Bidding | ![](shots/a07-bid-kontra-staged-d.jpg) | ![](shots/mock-1.jpg) |
| Talon + hozámondás | ![](shots/a14-postdeal-ready-hozam-picked-d.jpg) | ![](shots/mock-2.jpg) |
| Trump choice | ![](shots/c19-trump-choice-d.jpg) | ![](shots/mock-3.jpg) |
| Kontra + jelentés with a card | ![](shots/a18-play-defender-first-card-kontra-d.jpg) | ![](shots/mock-4.jpg) |
| Kontra negotiation | ![](shots/a24-nego-declarer-staged-d.jpg) | ![](shots/mock-5.jpg) |
| Claim vote | ![](shots/a29-claim-vote-defender-d.jpg) | ![](shots/mock-6.jpg) |
| Bedobás confirm | ![](shots/a33-bedobom-confirm-d.jpg) | ![](shots/mock-7.jpg) |
| Top bar | ![](shots/a34-midplay-declarer-d.jpg) | ![](shots/mock-8.jpg) |

The mock-ups are static HTML made for this review, using the app's own colours; the suit
glyphs in them are quick sketches, not final art.

---

## 4. Prominence by frequency

**Where the ranking comes from.** The kontra statistics (#10) count kontra per saying and
step, but my local database holds a handful of scripted hands and I have no access to the
live one; ellen mondások are not counted at all. So the order below is from Ulti practice,
not from data. A screenshot of your own *Részletes statisztika → Kontra* table would confirm
or correct it, and counting ellen mondások there is a small follow-up.

**Bidding**

- Always visible, in rising value: **Parti · 40-100 · Ulti · Betli · Durchmars**, each
  with its value for this round, plus the suit / colour row (Makk · Zöld · Tök · Piros ×2 ·
  Színtelen) with icons.
- Under *Több ▾*: Négy ász · 20-100 · Piros betli · Terített betli · Terített durchmars.
- Whatever is selected from *Több* shows as a normal chip in the main row while selected.
- In a kötelező buli, the chip that would satisfy a still-missing requirement gets a small
  U / B badge (the scoreboard already knows this).

**Kontra and ellen**

- Always visible: one chip per component the declarer said, most common first
  (**Parti**, then Ulti, 40-100, Betli, Durchmars), each showing what it makes the lane
  worth, and *Mind* when there are two or more.
- Under *Ellen… ▾*: Ellen ulti, Ellen négy ász, each with its value. Still one tap away,
  still honouring the Négy ász room option (#6).
- If ellen is the only thing a defender can say (partner already kontra'd), the group is
  shown closed with its label, not as two loud buttons.

---

## 5. Suit icons

- **Assets today**: only the 32 card PNGs (181×293) and the back. A pip cropped out of
  them is about 30 px and blurry, so cropping is not a real option; I tried it for the
  mock-ups. → Four small SVGs (acorn, leaf, bell, heart) drawn in the deck's own colours,
  one `SuitIcon` component, about 1 KB in total.
- **Where**: trump picker; félkez suit row and hozámondás label in the bid panel; top-bar
  trump chip (replaces the dot); jelentés chips (*Makk 20* → icon + 20); replay header,
  history rows and stats where a suit is printed.
- **Colour-blind safety**: the four shapes are distinct on their own; makk and tök share
  yellow-red in the Tell deck and zöld and makk both carry green, so colour alone would not
  do. Always icon **and** word in pickers; icon alone only where space is tight and a
  tooltip / `aria-label` carries the name.
- **Size**: 18–20 px inside chips, 40 px in the trump picker, on a 44 px minimum target.

---

## 6. Suggested sequence of small PRs

Each one stands alone and is sized for someone else's repository.

| # | PR | Size | Depends on |
|---|---|---|---|
| 1 | Round split premiums / format every number shown (buli sheet, scoreboard, settlement) | S | — |
| 2 | Top bar never clips the contract; one kontra tag notation | S | — |
| 3 | `SuitIcon` + use in trump picker, suit row, trump chip, jelentés chips | S | — |
| 4 | Shared `ActionStrip` + button / chip styles; move ClaimBar and KontraNegoBar onto it (incl. confirm on *Nincs több ütés*, correct step names) | M | — |
| 5 | Bid panel bottom row and talon discard on the strip (one primary, Passz always enabled) | M | 4 |
| 6 | Trump choice in the strip: icons, card counts, changeable until the lead | S | 3, 4 |
| 7 | Kontra / jelentés with a card: common first, *Ellen… ▾*, "the card will carry" summary | S | 4 |
| 8 | Bid chips: *Parti* chip, order by value, values on chips, dim what cannot outbid, *Több ▾* | M | 5 |
| 9 | Connection banner, replaced-tab screen, turn nudge (tab title, elapsed ring, optional chime) | M | — |
| 10 | Touch safety: tap-to-lift setting, won tricks open on tap | M | — |
| 11 | Open hands readable (terített, sitter, claim); bubbles never cover a claimed hand | S–M | — |
| 12 | Round sheet: labelled factors, "for you" line, buli note, peek at the table | M | 1 |
| 13 | Keyboard and focus: `:focus-visible`, cards as buttons, Enter / Esc / letters | M | 4 |
| 14 | English pass: one glossing rule, plurals, card alt text | S | — |
| 15 | Lobby: house rules on the invite screen, phone waiting room, profile checkbox | S | — |
| 16 | Portrait "turn your phone" hint | S | — |
| 17 | Landscape phone layout | L | 4, 5, 7 |
| 18 | Stats: count ellen mondások | S | — |

**Overlap with the open and recent PRs**

- **#13 custom sounds (open)** touches the speaker button and profile settings. PR 9's chime
  and the settings popover should wait for it or build on it; nothing else here collides.
- **#14 server test suite (open)** is server-only; no overlap. The client has no tests at
  all, so the multi-seat Playwright harness used for this review could become a smoke test
  alongside PR 4.
- **#6, #7, #8, #10, #12 are merged.** PR 7 must keep the Négy ász option gate (#6); PR 10
  must keep the `aria-disabled` dimming (#7) and must not put a second tap in front of the
  auto-played last card (#8); PR 11 builds on the sitter view (#12); PR 18 extends #10.

---

## 7. Questions for tamas

1. Which first? My order would be 1 and 2 (bugs, a few hours), then 3 and 4, then 5–8.
2. Should these go to ZakariasE as issues before any code? Suggestion: one issue with the
   pattern sheet (section 3) to agree the rule, since PRs 4–8 all follow from it; the two
   bug fixes can go straight in as PRs.
3. Phone or desktop, and if phone: landscape or portrait? That decides whether PR 17 (the
   only large item) is worth doing, and whether tap-to-lift should default on.
4. Do you want a forced turn timer, or only the gentle nudge?
5. Is the frequency ranking in section 4 right for your table — in particular, how often do
   Négy ász and 20-100 really come up, and is ellen ulti as rare as I assumed?
6. Enter to confirm, Esc never passes: acceptable, or do you play with the mouse only?
