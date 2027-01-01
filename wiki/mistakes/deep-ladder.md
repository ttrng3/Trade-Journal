# Deep ladder

Adding down a single strike until six or more contracts are open before anything is sold. The test is mechanical
and reads only the entries: take a strike bought and sold in equal size within one session, walk its fills in
time order, and record the largest open position it ever reached. Six or more is a deep ladder; five or fewer is
a shallow one.

It is about the adds, not the exit. [[mistakes/dump-below-the-ladder]] tests the sell — whether the whole
position left in one fill below its own floor — and this page tests how big the position was allowed to get
before any sell happened at all. The two overlap often and are not the same: a deep ladder can be taken off in
pieces, and a shallow one can still be dumped. This page exists because the dump page asked, on 2026-11-23, why
the ladder was built downward into positions that then had to be abandoned, and the depth turns out to answer
more than the exit does.

## Evidence




- **2026-12-31: four strikes, all shallow, and for a fourth consecutive session nothing reached six.** Peak
  open depth was **2** on **TSLA 12-31 390C**, **4** on **TSLA 01-04 395C**, **5** on **SPY 12-31 728C** and
  **2** on **SPY 12-31 727C**. **The five-deep one is the session's only loss, -$279.00, and the two-deep SPY
  strike beside it made +$65.00** — the same ordering the last three sessions produced, **and still a
  correlation rather than a test.**
  **Two of the four depths need their opening position stated, which the mechanical test as written does not
  read.** **The 390C's peak of 2 is the carry it began the session with and sold in the opening second; it was
  never bought here at all.** **The 395C opened at +1 and peaked at 4 — counted from zero its walk reads 3, so
  the carried contract is the difference between a three-deep and a four-deep reading.** **Neither changes the
  six threshold, but the page's test says "a strike bought and sold in equal size within one session", and on a
  session that opens with a book those two strikes do not qualify on a strict reading.** **The only two strikes
  that qualify cleanly are the SPY pair, at 5 and 2.** (Verified: computed over raw/2026-12-31.json; opening
  position computed over data/fills/2026-12.json)
- **2026-12-30: three equal-size strikes, all shallow, and the deepest is the session's only loss.** Peak depths
  were **five** (TSLA 12-30 387.5C, **-$160.00**), **one** (TSLA 12-31 387.5C, **+$87.00**) and **one** (TSLA
  01-04 395C, **+$51.00**): **-$22.00** across the three, **two green of three**. **No strike reached six for a
  third consecutive session**, so nothing moves in the six-exactly or seven-or-more buckets, which stand where the
  2026-12-28 recomputation left them at **77** strikes and **-$22,540.00**. **The five-deep strike is the whole
  of the session's red and the two one-deep strikes are the whole of its green**, which is the shallow band's
  usual direction at its own extremes. **TSLA 12-31 390C reached five open contracts twice and is excluded**: it
  sold **eight** against **nine** bought, so the equal-size test does not admit it. See [[days/2026-12-30]].
  (Verified: computed over raw/2026-12-30.json; prior totals from this page's 2026-12-28 reading)

**Added 2026-12-29, computed over every compiled raw day.** Across **58** compiled days and **214** strikes
bought and sold in equal size:

- **Five or fewer: 137 strikes, 97 green (70.8%), +$7,948.00**, averaging **+$58.01** a strike.
- **Six exactly: 20 strikes, 6 green (30.0%), -$1,553.00**, averaging **-$77.65** — unmoved.
- **Seven or more: 57 strikes, 21 green (36.8%), -$20,987.00**, averaging **-$368.19** — unmoved.

**2026-12-29 added seven strikes and all seven are shallow**, so everything **six or deeper** holds at **77**
strikes and **-$22,540.00** for the first session since the deep buckets started moving. The shallow band took
the whole session: **+$8,415.00 → +$7,948.00**, average **+$64.73 → +$58.01**, green rate **72.3% → 70.8%**.
**Two consecutive sessions have now been fought entirely in the shallow band, for +$127.00 and -$467.00 — the
depth rule is being kept and the band's average is falling.**
(Verified: computed over raw/2026-10-07…raw/2026-12-29)

**The depth-by-tenor split is unchanged, because no new strike qualified.** Deep and same-day stays **57**
strikes, **28.1%** green, **-$21,946.00**; deep and later-dated stays **20** strikes, **55.0%** green,
**-$594.00**. **Across all depths the tenor split is the sharper line: 138 same-day strikes at 50.0% green and
-$19,631.00, against 76 later-dated at 72.4% green and +$5,039.00.**
(Verified: computed over raw/2026-10-07…raw/2026-12-29)

- **2026-12-29: nine strikes, peak four, and not one deep ladder — the second consecutive session in the
  shallow band.** The seven strikes bought and sold in equal size peaked at **four** (SPY 738C), **three**
  (SPXW 7425C), **three** (SPXW 7390P), **three** (NVDA 142P), **two** (TSLA 387.5C), **one** (SPXW 7415C) and
  **one** (SPY 739P). **Nothing reached six**, so the deep buckets are unmoved at **77** strikes and
  **-$22,540.00**, and the depth-by-tenor split is unchanged at **57** same-day strikes, **28.1%** green,
  **-$21,946.00** and **20** later-dated, **55.0%** green, **-$594.00**. (Verified: computed over
  raw/2026-10-07…raw/2026-12-29)
- **The shallow band absorbed a losing session and its average fell again.** Five or fewer is now **137**
  strikes, **97** green (**70.8%**), **+$7,948.00**, averaging **+$58.01** — from **130**, **72.3%**,
  **+$8,415.00** and **+$64.73** at the 2026-12-28 reading. **Seven shallow strikes were added and the band lost
  $467.00**, its second consecutive fall. **Two sessions of shallow discipline have now produced +$127.00 and
  -$467.00: the band is where the book is trading, and it is not yet where the book is making money.**
  (Verified: computed over raw/2026-10-07…raw/2026-12-29)

- **2026-12-28: one strike, peak four, green — the shallow band's first green of December's second half.** SPY
  12-28 736C reached **four** open and made **+$127.00**. **The session never built a ladder at all by this
  page's test**, and it is the only traded session since 2026-12-03 with no strike at six or deeper.
  (Verified: computed over raw/2026-12-28.json)

- **2026-12-24: three six-deep-or-worse ladders, all red, -$1,244.00 — and the one strike that stopped at five
  was the session's smallest loss.** Four strikes were bought and sold in equal size. TSLA 12-24 395C reached
  **nine** open and lost **-$566.00**; TSLA 12-24 397.5C reached **eight** twice over and lost **-$403.00**;
  TSLA 12-24 400C reached **six** and lost **-$275.00**; TSLA 12-24 392.5C stopped at **five** and lost
  **-$349.00**. **The ordering by depth is the ordering by loss for the three deep strikes, and the shallow one
  breaks out of it.** All four were same-day. (Verified: computed over raw/2026-12-24.json)

  **The nine-deep strike reached nine twice** — 09:35:23–10:10:52 and again 10:29:24–10:33:00 — and was
  dumped at the bottom of both builds. It is not near the page's deepest: **20** is the record, set on
  2026-12-04 and matched on 2026-12-09. See [[mistakes/dump-below-the-ladder]].
  (Verified: computed over raw/2026-10-07…raw/2026-12-28)

- **2026-12-11: two six-deep ladders, both red, -$410.00 — and the two strikes that stayed shallow were the
  session's least-red and its only green.** Four strikes were bought and sold in equal size. TSLA 12-11 352.5C
  reached **six** open across seven single-contract buys and lost **-$236.00**; TSLA 12-11 350C reached **six**
  across ten and lost **-$174.00**. Against them, TSLA 12-11 347.5C peaked at **three** for **-$51.00** and
  TSLA 12-18 380C at **four** for **+$102.00**. **The ordering by depth is the ordering by result, with no
  exception, on a session where every strike shared one underlying and one direction.**
  (Verified: computed over raw/2026-12-11.json)

  **Both ladders were built from nothing inside this session, and both were then dumped in a single fill.**
  The 352.5C walked **1.47** down to **0.81** in **15 minutes 49 seconds** and left at **0.60**; the 350C
  walked **1.71** down to **0.91** in **24 minutes 51 seconds**, was scaled out of four times, and the
  remaining **six** left at **0.82**. **Depth of six was reached on both before either produced a sell above
  its own average.** See [[mistakes/dump-below-the-ladder]]. (Verified: raw/2026-12-11.json)
- **2026-12-10: three deep strikes, 24 contracts, none green, -$2,860.00 — and two nine-deep ladders built
  from nothing in one session.** Of the **ten** strikes bought and sold in equal size, **three** reached six or
  more open: SPXW 12-10 7310C **nine**, **-$2,000.00**; SPXW 12-10 7300C **nine**, **-$635.00**; NVDA 12-11
  135C **six**, **-$225.00**. **The two nine-deep ladders are the first pair of equally deep ladders the page
  has recorded in a single session**, and unlike 2026-12-09's record depth neither carried a contract in: both
  were assembled and abandoned inside the hour the session lasted.
  (Verified: computed over raw/2026-12-10.json)

  **The SPXW 7310C ladder is the fastest the page holds.** **Nine** single-contract buys ran 09:57:08 to
  10:01:21 — **four minutes thirteen seconds**, a buy every **32** seconds — walking **4.40** to **2.65** with
  no sell at any point, and the whole position left at **1.35** at 10:02:42. 2026-12-09's twenty-deep TSLA
  ladder took one hour thirty-eight minutes to build; this one took four minutes. **Depth is not a function of
  how long a session runs.** (Verified: raw/2026-12-10.json)

  **The shallow band lost money for a second consecutive session, which is now a pattern rather than a first.**
  The **seven** shallow strikes added **26** contracts and **-$825.00**, taking the band's net from
  **+$9,411.00** to **+$8,586.00** — a larger fall than 2026-12-09's **-$470.00**, and **one** of the seven was
  green against six of thirteen. The band's average is down to **+$68.14** a strike from **+$79.08**, against
  **-$290.08** at six or deeper. **The page's finding still holds in rank order, and the shallow band has now
  given back $1,295.00 across two sessions.**
  (Verified: computed over raw/2026-10-07…raw/2026-12-10)

- **2026-12-10 also puts a later-dated strike back in the deep band, the first in three sessions.** NVDA 12-11
  135C reached **six** open — **six** single-contract buys 09:37:42–09:49:46 from **1.45** to **1.10** — and
  lost **-$225.00**. The later-dated deep band had been frozen at **19** strikes and **-$369.00** since
  2026-12-07. (Verified: raw/2026-12-10.json)

- **2026-12-09: the deep ladder returns at record depth — five strikes, 67 contracts, one green,
  -$3,176.00, and a 20-contract ladder that ties the deepest the journal records.** After a session that added
  none at all, **five** of the **18** strikes bought and sold in equal size reached six or more open. By depth:
  TSLA 12-09 360C **20** open, **-$1,530.00**; TSLA 12-09 357.5C **10**, **-$683.00**; QQQ 12-09 657C **10**,
  **-$728.00**; SPXW 12-09 7350C **nine**, **-$690.00**; SPXW 12-09 7275C **eight**, **+$455.00**. **All five
  are same-day expiry**, and the one green is the strike that was unwound in ten fills rather than one.
  (Verified: computed over raw/2026-12-09.json)

  **The TSLA 12-09 360C ladder is the page's cleanest single exhibit.** Twenty single-contract buys
  09:43:23–11:21:27 walked the price from **2.65** to **1.30** with no sell at any point in one hour
  thirty-eight minutes, and the whole position left at **0.99** at 11:32:23. The strike never sold a contract
  while it was being built, so the depth is not an artefact of turnover: it is twenty decisions to add.
  It ties 2026-12-04's **20** for the deepest ladder recorded. (Verified: raw/2026-12-09.json)

  **The shallow band lost money on a session that added to it, for the first time.** The **13** shallow strikes
  this session added **53** contracts and **-$470.00**, taking the band's net down from **+$9,881.00** to
  **+$9,411.00**. Every prior reading had the shallow band gaining whenever it grew; six of the thirteen were
  green. The band is still **+$79.08** a strike against **-$261.25** at six or deeper, so the page's finding
  stands — but it is no longer true that shallow is safe, only that it is cheaper.
  (Verified: computed over raw/2026-10-07…raw/2026-12-09)

- **2026-12-08: no deep strike at all, the first session since 2026-12-03 to add none, and the shallow four made
  +$493.00.** The session closed **four** strikes in equal size and the deepest reached **five** open: AAPL
  12-09 350C (**+$396.00**, five deep), AAPL 12-11 352.5C (**-$17.00**, five), SPY 12-08 723C (**+$109.00**,
  four) and SPY 12-11 730C (**+$5.00**, four). **Three of four green, no exception on the shallow side for a
  sixth consecutive session.** (Verified: raw/2026-12-08.json)

  **The session is the page's first clean test of the reading it was forced into on 2026-12-07 — and it passes
  by absence.** That reading said every corner involving depth now loses and both shallow corners make money.
  Here a session traded **104** fills across **16** strikes and never let one past five open, and it lost
  **-$182.00** in total while its four closed strikes made **+$493.00**. Depth is not the only thing that can go
  wrong — five dumps took **-$913.00** — but nothing was lost to the ladder, and the bands below are untouched
  for it. See [[mistakes/dump-below-the-ladder]] and [[days/2026-12-08]].
  (Verified: computed over raw/2026-12-08.json)

  **What the strike that was re-entered shows.** AAPL 12-11 352.5C sold **five** of five open at **2.76**, then
  bought **two** back at **2.77** and **2.79** within ninety seconds and sold them at **3.35**. Peak depth stayed
  at **five** because the position was rebuilt after the exit rather than added to before it — the same sequence
  2026-12-04's TSLA 12-04 415C ran at **12** contracts, where it reached **eight** open twice and lost
  **-$1,704.00**. Here it reached five, once, and made **+$114.00** on the rebuilt pair. **The depth cut and the
  re-entry cut are not the same thing, and this session separates them.**
  (Verified: raw/2026-12-08.json, raw/2026-12-04.json)

- **2026-12-07: two deep strikes, both red, -$639.00 — and the deep-and-later corner loses its gain.** The
  session closed **five** strikes in equal size. The two that went **eight** open are SPY 12-08 729C
  (**-$271.00**) and TSLA 12-09 390C (**-$368.00**); the three that stayed at **five** or fewer are TSLA 12-11
  395C (**+$130.00**, five deep), AMD 12-11 480C (**+$126.00**, three) and TSLA 12-07 370C (**+$57.00**, three).
  **Three shallow strikes, three green; two deep strikes, two red.** The split held for a fifth session running
  with no exception in either direction. (Verified: raw/2026-12-07.json)

  **Both deep strikes were later-dated, which is new and it costs the page its one positive corner.**
  Deep-and-later had been **17** strikes, **64.7%** green, **+$270.00** — the only corner of the depth-by-tenor
  split still in profit. The two additions take it to **19** strikes, **57.9%** green, **-$369.00**. Every corner
  of the split that involves depth is now negative, and the claim this page has carried since 2026-12-03 — that
  depth only costs money on expiry day — does not survive. **Depth with days left is not safe; it was
  unmeasured.** (Verified: computed over raw/2026-10-07…raw/2026-12-07)

  **What the exits looked like is consistent with the two previous sessions.** Both deep strikes ended in a
  block fill under their own floor (**-19.2%** on TSLA 390C, **-10.3%** and **-8.2%** on the two SPY 729C
  blocks); all three shallow strikes were scaled out in two to four fills, every one above its basis. The
  session repeats the pairing 2026-12-04 showed at four times the size, in a session whose own trading lost only
  **-$408.00**. See [[mistakes/dump-below-the-ladder]] and [[days/2026-12-07]].
  (Verified: raw/2026-12-07.json)

- **2026-12-04: nine deep strikes, one green, -$9,615.00 — the band's worst session by 3.40×, past
  2026-11-13's -$2,830.00, and the deepest position the journal records.** SPXW 12-04 7420C reached **20** open, past 2026-11-13's **17**; TSLA 12-04
  420C reached **15**, SPY 12-04 735C **14**, TSLA 12-04 415C **12**, SPXW 12-04 7400C **10**, TSLA 12-11 450C
  and SPY 12-04 733C **eight** each, TSLA 12-04 412.5C **seven**, SPXW 12-04 7390C **six**. The one strike that
  stayed shallow — SPXW 12-04 7375C at **five** deep — is the session's best result at **+$805.00**, and the one
  green deep strike is SPY 733C at **+$305.00**. **Nine** deep against **one** shallow, **-$9,615.00** against
  **+$805.00**. (Verified: raw/2026-12-04.json)

  **Depth and the exit arrived together, which is what this session adds.** Every one of the four deepest
  ladders ended in a single fill below its own floor; the two strikes taken off in pieces (SPXW 7375C in four
  fills, SPY 733C in two) are the two that made money. The 2026-12-01 session had shown depth with no dump and
  no loss; this one shows the opposite pair at the largest size recorded, and the band's cumulative is now
  decisively negative again. See [[mistakes/dump-below-the-ladder]] and [[days/2026-12-04]].
  (Verified: computed over raw/2026-12-04.json)

  **The ladder was rebuilt under a position just abandoned.** TSLA 12-04 415C sold **12** contracts at **1.68**
  at 10:02:28 and then bought **eight** more at **1.73** and below over the next three minutes, reaching
  **eight** open again before the second exit at **1.65**. The strike lost **-$1,704.00** across the two
  episodes. This is the first time the page can show the depth being re-established within minutes of a block
  exit on the same strike. (Verified: raw/2026-12-04.json)

- **2026-12-01: three deep strikes, three green, +$1,931.00 — the band's largest result on record and its first
  all-green session since 2026-11-12.** NVDA 12-02 160C went **nine** deep for **+$126.00**; SPXW 12-01 7420C
  and SPXW 12-01 7430C went **eight** each for **+$1,355.00** and **+$450.00**. The **five** shallow strikes made
  **+$1,319.00**, so the deep band beat the shallow one — the **eighth** session on which that has happened and
  by far the widest margin, past 2026-11-12's **+$559.00**.
  **What separates this session from the deep losses is the exit, not the depth.** Every deep strike was taken
  off in pieces: the SPX ladders in **eight** and **twelve** fills, NVDA 12-02 160C in **eleven**. The one
  full-position single fill of the day cleared its own floor by **3.8%** and so is not a dump. The two pages
  have now produced a session where depth was high, no dump occurred, and nothing lost money — the combination
  the 2026-11-30 reading predicted but had not seen.
  See [[days/2026-12-01]] and [[mistakes/dump-below-the-ladder]]. (Verified: raw/2026-12-01.json)

- **2026-11-30: four deep strikes, -$547.00, against four shallow ones at +$1,169.00 — the third straight
  session the cut splits the book.** Three strikes reached **11** open (QQQ 11-30 659C, TSLA 11-30 412.5C,
  TSLA 12-02 420C) and one reached **8** (SPY 11-30 733C); the shallow four peaked at **4**, **4**, **4** and
  **2**. The shallow band was **four of four** green, the deep band **two of four**, and both losing strikes on
  the session are deep. See [[days/2026-11-30]]. (Verified: raw/2026-11-30.json)

  **The session is this page's cleanest statement that depth loses large rather than often.** The deep band was
  half green by count — TSLA 11-30 412.5C made **+$270.00** and TSLA 12-02 420C **+$69.00** — and still lost
  **-$547.00**, because the two red ones lost **-$538.00** and **-$348.00**. The shallow band made more money
  on **24** contracts than the deep band lost on **66**, so the loss per contract runs **+$48.71** shallow
  against **-$8.29** deep. (Verified: raw/2026-11-30.json)

  **Depth did not decide the exit, and the comparison is inside the deep band.** TSLA 11-30 412.5C went
  **eleven** deep, the same as the QQQ loser, and was unwound in **ten** separate fills none of which was below
  its own floor, for **+$270.00**; QQQ 11-30 659C went **eleven** deep and was ended in one fill **8.7%** under
  its floor, for **-$538.00**. On this session every deep strike that was sold in pieces was green and every
  deep strike ended in a single dump was red. That is a two-by-two on one session, not a finding, but it is the
  first time the two tests separate this cleanly inside one band.
  See [[mistakes/dump-below-the-ladder]]. (Verified: raw/2026-11-30.json)

- **2026-11-27: both tails clean for a second consecutive session, and the deep side is same-day again.** The
  two same-day strikes that went **ten** and **twelve** deep both lost, **-$1,022.00** (NVDA 11-27 150C **12**
  contracts **-$612.00**, NVDA 11-27 148C **13** contracts over a **10**-deep ladder **-$410.00**). The two
  that stayed at **five or fewer** both made money, **+$627.00** (NVDA 11-27 146C **+$374.00** at **five**
  deep, SPY 11-27 723C **+$253.00** at **two**). Four closed strikes, no exception either way.
  (Verified: raw/2026-11-27.json)

  **The session also supplies the page's counter-example on tenor.** The deepest ladder of the day was
  later-dated and it was the only deep one that worked: NVDA 12-04 160C went **fifteen** deep, the joint
  second-deepest open position compiled, and realized **+$194.00** while being unwound one contract at a time
  over **4 hours 21 minutes**. The two same-day ladders of **ten** and **twelve** were each ended in a single
  fill. Depth plus a one-fill exit is the losing combination here, not depth alone.
  (Verified: raw/2026-11-27.json; see [[mistakes/dump-below-the-ladder]])

- **2026-11-25: the cut is clean in both tails, the first session where it is.** Three strikes went seven or
  eight deep and **all three lost**, **-$1,057.00**: TSLA 11-25 372.5C **8** contracts **-$465.00**, QQQ 11-25
  603P **8** contracts **-$450.00**, NVDA 11-25 148C **7** contracts **-$142.00**. Eight strikes never went
  past **five** and **all eight made money**, **+$1,251.00**, the largest being NVDA 12-04 160C at **+$270.00**
  over seven contracts traded in two cycles of four and three. Eleven strikes, no exception either way.
  (Verified: raw/2026-11-25.json)

  The session also separates depth from tenor, which matters because tenor is the cut this wiki has leaned on.
  The three deep ladders are all same-day expiry, but the shallow eight contain three same-day strikes that made
  **+$378.00** between them, and the same underlying ran both shapes inside ten minutes: QQQ's **603P** went
  eight deep and lost **$450.00** while its **610P** stopped at five and made **$138.00**. TSLA did the same, a
  dumped eight-deep **372.5C** against a four-deep **380C** opened **33** seconds earlier that made **$88.00**.
  (Verified: raw/2026-11-25.json)

## Count so far



**Added 2026-12-28, computed over every compiled raw day.** Across **57** compiled days and **207** strikes
bought and sold in equal size:

- **Five or fewer: 130 strikes, 94 green (72.3%), +$8,415.00**, averaging **+$64.73** a strike.
- **Six exactly: 20 strikes, 6 green (30.0%), -$1,553.00**, averaging **-$77.65** — a third consecutive move.
- **Seven or more: 57 strikes, 21 green (36.8%), -$20,987.00**, averaging **-$368.19**.

Everything **six or deeper** is **77** strikes and **-$22,540.00**, from **74** and **-$21,296.00**: **a fourth
consecutive session of movement at depth**, and the **-$1,244.00** added is larger than 2026-12-11's
**-$410.00**. The shallow band grew by **two** strikes and *fell* by **$222.00** — the 392.5C's **-$349.00**
against the 736C's **+$127.00** — and its average slipped **+$67.48 → +$64.73**. **The six-exactly bucket has
now lost on three consecutive sessions and its green rate has fallen 35.3% → 31.6% → 30.0%.**
(Verified: computed over raw/2026-10-07…raw/2026-12-28)

**The depth-by-tenor split holds and the same corner took all of it again.** Deep and same-day is **57**
strikes, **28.1%** green, **-$21,946.00**, from **54**, **29.6%** and **-$20,702.00** — **the green rate has
fallen for a third consecutive session and is at a new low**. Deep and later-dated is unmoved at **20**
strikes, **55.0%** green, **-$594.00**: **neither new session traded a later-dated strike at all**, and the
later-dated book has now gone four traded sessions without a six-deep ladder. **All three deep ladders added
this reading were same-day, as 53 of the 57 in that corner have been.**
(Verified: computed over raw/2026-10-07…raw/2026-12-28)

**This reading reproduces the carried base exactly.** Recomputing the whole series returns **202** strikes
through 2026-12-11 with **128** shallow, **93** green and **+$8,637.00** — the 2026-12-11 reading's figures to
the dollar. **The page's base is sound; the divergence flagged on [[mistakes/dump-below-the-ladder]] does not
affect this one.** (Verified: computed over raw/2026-10-07…raw/2026-12-28)

**Superseded below.** The reading that follows was computed through 2026-12-11.

**Added 2026-12-11, computed over every compiled raw day.** Across **47** compiled days and **202** strikes
bought and sold in equal size:

- **Five or fewer: 128 strikes, 93 green (72.7%), +$8,637.00**, averaging **+$67.48** a strike.
- **Six exactly: 19 strikes, 6 green (31.6%), -$1,278.00**, averaging **-$67.26** — a second consecutive move.
- **Seven or more: 55 strikes, 21 green (38.2%), -$20,018.00**, averaging **-$363.96**, unmoved.

Everything **six or deeper** is **74** strikes and **-$21,296.00**, from **72** and **-$20,886.00**: **a third
consecutive session of movement at depth**, though at **-$410.00** this is much the smallest of the three. The
shallow band grew by **two** strikes and *rose* by **$51.00**, breaking its two-session slide, while its average
slipped **+$68.14 → +$67.48**. **The six-exactly bucket has now lost on two consecutive sessions and its green
rate has fallen 35.3% → 31.6%.** (Verified: computed over raw/2026-10-07…raw/2026-12-11)

**The depth-by-tenor split holds and the same corner took all of it.** Deep and same-day is **54** strikes,
**29.6%** green, **-$20,702.00**, from **52**, **30.8%** and **-$20,292.00** — **the green rate has fallen for
a second consecutive session and is at a new low**. Deep and later-dated is unmoved at **20** strikes,
**55.0%** green, **-$594.00**, because this session's later-dated strike stayed at **four**. **The two
six-deep ladders this session added were both same-day, as 50 of the 54 in that corner have been.**
(Verified: computed over raw/2026-10-07…raw/2026-12-11)

**Superseded below.** The reading that follows was computed through 2026-12-10.

**Added 2026-12-10, computed over every compiled raw day.** Across **46** compiled days and **198** strikes
bought and sold in equal size:

- **Five or fewer: 126 strikes, 92 green (73.0%), +$8,586.00**, averaging **+$68.14** a strike.
- **Six exactly: 17 strikes, 6 green (35.3%), -$868.00**, averaging **-$51.06** — its first move in eight sessions.
- **Seven or more: 55 strikes, 21 green (38.2%), -$20,018.00**, averaging **-$363.96**.

Everything **six or deeper** is **72** strikes and **-$20,886.00**, from **69** and **-$18,026.00**: **a second
consecutive session of movement at depth**, and the **-$2,860.00** added is the band's second-largest
single-session loss after 2026-12-04. The shallow band grew by **seven** strikes and *fell* by **$825.00**, so
**both bands have now lost on two consecutive sessions**. (Verified: computed over raw/2026-10-07…raw/2026-12-10)

**The depth-by-tenor split holds and the one corner keeps taking the money.** Deep and same-day is **52**
strikes, **30.8%** green, **-$20,292.00**, from **50**, **32.0%** and **-$17,657.00** — **both new nine-deep
ladders landed here**; deep and later-dated **20** strikes, **55.0%** green, **-$594.00**, from **19**,
**57.9%** and **-$369.00**, its first movement in three sessions; shallow and same-day **73** strikes,
**69.9%** green, **+$3,077.00**, from **71**, **71.8%** and **+$3,514.00**; shallow and later-dated **53**
strikes, **77.4%** green, **+$5,509.00**, from **48**, **83.3%** and **+$5,897.00**. **Deep-and-same-day holds
97.2% of the page's entire loss**, and **every one of the four buckets lost money this session** — the first
reading in which that is true. (Verified: computed over raw/2026-10-07…raw/2026-12-10)

**Superseded below.** The reading that follows was computed through 2026-12-09.


**Added 2026-12-09, computed over every compiled raw day.** Across **45** compiled days and **188** strikes
bought and sold in equal size:

- **Five or fewer: 119 strikes, 91 green (76.5%), +$9,411.00**, averaging **+$79.08** a strike.
- **Six exactly: 16 strikes, 6 green (37.5%), -$643.00**, averaging **-$40.19** — untouched for a seventh session.
- **Seven or more: 53 strikes, 21 green (39.6%), -$17,383.00**, averaging **-$327.98**.

Everything **six or deeper** is **69** strikes and **-$18,026.00**, from **64** and **-$14,850.00**: **the
first movement at depth in three readings, and it is the largest single-session move the band has taken since
2026-12-04**. The shallow band grew by **13** strikes and *fell* by **$470.00**, so both bands lost on the same
session. (Verified: computed over raw/2026-10-07…raw/2026-12-09)

**The depth-by-tenor split holds, and the damage is all in one corner.** Deep and same-day is **50** strikes,
**32.0%** green, **-$17,657.00**, from **45**, **33.3%** and **-$14,481.00** — **all five new deep strikes
landed here**; deep and later-dated **19** strikes, **57.9%** green, **-$369.00** (unmoved for a third
session); shallow and same-day **71** strikes, **71.8%** green, **+$3,514.00**, from **63**, **74.6%** and
**+$3,947.00**; shallow and later-dated **48** strikes, **83.3%** green, **+$5,897.00**, from **43**, **88.4%**
and **+$5,934.00**. **Deep-and-same-day now holds 97.9% of the page's entire loss.**
(Verified: computed over raw/2026-10-07…raw/2026-12-09)

**Superseded below.** The reading that follows was computed through 2026-12-08.


**Added 2026-12-08, computed over every compiled raw day.** Across **44** compiled days and **170** strikes
bought and sold in equal size:

- **Five or fewer: 106 strikes, 85 green (80.2%), +$9,881.00**, averaging **+$93.22** a strike.
- **Six exactly: 16 strikes, 6 green (37.5%), -$643.00**, averaging **-$40.19** — untouched for a sixth session.
- **Seven or more: 48 strikes, 20 green (41.7%), -$14,207.00**, averaging **-$295.98** — untouched.

Everything **six or deeper** is **64** strikes and **-$14,850.00**, unmoved. **The session added four strikes and
all four are shallow**, the first time that has happened since 2026-12-03, and the shallow band's average result
improves by **$1.18** a strike. Two consecutive readings have now moved nothing at six or deeper.
(Verified: computed over raw/2026-10-07…raw/2026-12-08)

**The depth-by-tenor split is unchanged where it matters and both shallow corners grew.** Deep and same-day is
**45** strikes, **33.3%** green, **-$14,481.00** (unmoved); deep and later-dated **19** strikes, **57.9%** green,
**-$369.00** (unmoved); shallow and same-day **63** strikes, **74.6%** green, **+$3,947.00**, from **62**,
**74.2%** and **+$3,838.00**; shallow and later-dated **43** strikes, **88.4%** green, **+$5,934.00**, from
**40**, **90.0%** and **+$5,550.00**. The 2026-12-07 reading — that every deep corner loses and both shallow
corners gain — survives its first session, on evidence that only adds to the shallow side.
(Verified: computed over raw/2026-10-07…raw/2026-12-08)

**Superseded below.** The reading that follows was computed through 2026-12-07.

**Added 2026-12-07, computed over every compiled raw day.** Across **43** compiled days and **166** strikes
bought and sold in equal size:

- **Five or fewer: 102 strikes, 82 green (80.4%), +$9,388.00**, averaging **+$92.04** a strike.
- **Six exactly: 16 strikes, 6 green (37.5%), -$643.00**, averaging **-$40.19** — untouched for a fifth session.
- **Seven or more: 48 strikes, 20 green (41.7%), -$14,207.00**, averaging **-$295.98**.

Everything **six or deeper** is **64** strikes and **-$14,850.00**, from **-$14,211.00**. The session added
**two** strikes at **eight** deep, both red, for **-$639.00**, and **three** shallow ones, all green, for
**+$313.00**. The bands move very little; what moved is the tenor split below.
(Verified: computed over raw/2026-10-07…raw/2026-12-07)

**The depth-by-tenor split has no positive corner left, and that is this reading's finding.** Deep and same-day
is **45** strikes, **33.3%** green, **-$14,481.00** (unmoved — the session traded no deep same-day strike); deep
and later-dated **19** strikes, **57.9%** green, **-$369.00**, from **17** strikes, **64.7%** and **+$270.00**;
shallow and same-day **62** strikes, **74.2%** green, **+$3,838.00**; shallow and later-dated **40** strikes,
**90.0%** green, **+$5,550.00**. **Deep-and-later was the corner this page used to argue that depth is only
dangerous on expiry day. Two strikes took it negative.** The honest reading is now simpler and worse: every
deep corner loses money and both shallow corners make it, with tenor deciding only how fast.
(Verified: computed over raw/2026-10-07…raw/2026-12-07)

**Superseded below.** The reading that follows was computed through 2026-12-04.

**Added 2026-12-04, computed over every compiled raw day.** Across **42** sessions and **161** strikes bought and
sold in equal size:

- **Five or fewer: 99 strikes, 79 green (79.8%), +$9,075.00**, averaging **+$91.67** a strike.
- **Six exactly: 16 strikes, 6 green (37.5%), -$643.00**, averaging **-$40.19**.
- **Seven or more: 46 strikes, 20 green (43.5%), -$13,568.00**, averaging **-$294.96**.

Everything **six or deeper** is **62** strikes and **-$14,211.00**, out from **-$4,596.00** one session ago.
**One session has tripled the band's cumulative loss.** 2026-12-04 added **nine** deep strikes, **one** green,
for **-$9,615.00**; the seven-or-deeper green rate goes **50.0% → 43.5%** and its average loss per strike
**-$111.92 → -$294.96**. The shallow band took **one** strike and **+$805.00** on the same day and remains
**+$9,075.00** over **99** strikes. (Verified: computed over raw/2026-10-07…raw/2026-12-04)

**Deep-and-same-day is now the whole of the page's loss and then some.** Deep and same-day is **45** strikes,
**33.3%** green, **-$14,481.00**; deep and later-dated **17** strikes, **64.7%** green, **+$270.00**; shallow and
same-day **61** strikes, **73.8%** green, **+$3,781.00**; shallow and later-dated **38** strikes, **89.5%**
green, **+$5,294.00**. 2026-12-04 put **-$9,425.00** into the deep-and-same-day corner in one morning — more
than that corner's entire loss before it (**-$5,056.00**) — while the other three corners stayed positive or
unmoved. It remains the only losing corner on the page. (Verified: computed over raw/2026-10-07…raw/2026-12-04)

**Superseded below.** The reading that follows was computed through 2026-12-03.

**Added 2026-12-03, computed over every compiled raw day.** Across **41** sessions and **151** strikes bought and
sold in equal size:

- **Five or fewer: 98 strikes, 78 green (79.6%), +$8,270.00**, averaging **+$84.39** a strike.
- **Six exactly: 15 strikes, 6 green (40.0%), -$343.00**, averaging **-$22.87** — untouched for a fourth session.
- **Seven or more: 38 strikes, 19 green (50.0%), -$4,253.00**, averaging **-$111.92**.

Everything **six or deeper** is **53** strikes and **-$4,596.00**. **The single session that had argued against
this page has been more than undone by the one after it.** 2026-12-01 took the band to **-$2,536.00** with three
deep strikes all green for **+$1,931.00**; 2026-12-02 added three more deep strikes, **none** green, for
**-$2,060.00**, and the band is now worse than before that session. The seven-or-deeper green rate goes
**54.3% → 50.0%** and its average loss per strike nearly doubles, **-$62.66 → -$111.92**. 2026-12-03 added
nothing to the band: its deepest position was **four**, and all five of its strikes were green.
(Verified: computed over raw/2026-10-07…raw/2026-12-03)

**Crossed with tenor, deep-and-same-day is decisively the worst corner again.** Deep and same-day is **37**
strikes, **37.8%** green, **-$5,056.00**; deep and later-dated **16** strikes, **68.8%** green, **+$460.00**;
shallow and same-day **60** strikes, **73.3%** green, **+$2,976.00**; shallow and later-dated **38** strikes,
**89.5%** green, **+$5,294.00**. The 2026-12-01 reading recorded deep-and-same-day's first gaining session since
2026-10-30; 2026-12-02 ended that immediately, adding **-$1,985.00** through SPXW 12-02 7450C (**10** deep,
**-$1,545.00**) and SPY 12-02 739C (**7** deep, **-$440.00**). It remains the only losing corner on the page and
its loss is now the largest it has been. (Verified: computed over raw/2026-10-07…raw/2026-12-03)

**Two sessions, opposite behaviour, and the depth reading survives both.** Taken together 2026-12-01 and
2026-12-02 contribute **17** round-trip strikes: **six** deep ones netting **-$129.00** — close to nothing
across two of the most active sessions compiled — against **11** shallow ones netting **+$2,269.00**. Add
2026-12-03's **five** shallow strikes at **+$636.00** and the three sessions give **16** shallow strikes for
**+$2,905.00** and six deep for **-$129.00**. The shape the page has carried since October is unchanged:
shallow is where the money is, and depth loses large rather than often.
(Verified: computed over raw/2026-10-07…raw/2026-12-03)

**Superseded below.** The reading that follows was computed through 2026-12-01.

**Added 2026-12-01, computed over every compiled raw day.** Across **39** sessions and **137** strikes bought and
sold in equal size:

- **Five or fewer: 87 strikes, 68 green (78.2%), +$6,684.00**, averaging **+$76.83** a strike.
- **Six exactly: 15 strikes, 6 green (40.0%), -$343.00**, averaging **-$22.87** — untouched for a second session.
- **Seven or more: 35 strikes, 19 green (54.3%), -$2,193.00**, averaging **-$62.66**.

Everything **six or deeper** is **50** strikes and **-$2,536.00**, improved by **$1,931.00** in a single session,
the largest one-session move this page has recorded in either direction. All three new strikes are seven or
deeper and all three are green, so that band's green rate goes **50.0% → 54.3%** and its average improves by
**$66.21** a strike. The shape still loses large rather than often — **-$2,536.00** over **50** strikes against
**+$6,684.00** over **87** — but one session has now shown it can win large as well, which the page had not
recorded before. (Verified: computed over raw/2026-10-07…raw/2026-12-01)

**Crossed with tenor, three corners are green and the fourth improved.** Deep and same-day is **35** strikes,
**40.0%** green, **-$3,071.00**; deep and later-dated **15** strikes, **73.3%** green, **+$535.00**; shallow and
same-day **55** strikes, **72.7%** green, **+$2,602.00**; shallow and later-dated **32** strikes, **87.5%**
green, **+$4,082.00**. Deep-and-same-day remains the only losing corner on the page, and it took its first
gaining session since 2026-10-30, ending **six** consecutive losing ones — 2026-11-02 **-$847.00**, 2026-11-11
**-$938.00**, 2026-11-13 **-$905.00**, 2026-11-25 **-$1,057.00**, 2026-11-27 **-$1,022.00** and 2026-11-30
**-$616.00** — with the two SPX ladders adding **+$1,805.00**.
(Verified: computed over raw/2026-10-07…raw/2026-12-01)

**Added 2026-11-30, computed over every compiled raw day.** Across **38** sessions and **129** strikes bought and
sold in equal size:

- **Five or fewer: 82 strikes, 63 green (76.8%), +$5,365.00**, averaging **+$65.43** a strike.
- **Six exactly: 15 strikes, 6 green (40.0%), -$343.00**, averaging **-$22.87** — untouched this session.
- **Seven or more: 32 strikes, 16 green (50.0%), -$4,124.00**, averaging **-$128.87**.

Everything **six or deeper** is **47** strikes and **-$4,467.00**. The four strikes added to the deep band split
two green and two red, so the green rate at seven or more holds at exactly **50.0%** while the average result
worsens by **$1.12** a strike. The shape still loses large rather than often, and this session is the sharpest
instance of it: half the deep band green and the band still **-$547.00**.
(Verified: computed over raw/2026-10-07…raw/2026-11-30)

**Crossed with tenor, every corner moved for the first time in three sessions.** Deep and same-day is **33**
strikes, **36.4%** green, **-$4,876.00**; deep and later-dated **14** strikes, **71.4%** green, **+$409.00**;
shallow and same-day **53** strikes, **71.7%** green, **+$2,003.00**; shallow and later-dated **29** strikes,
**86.2%** green, **+$3,362.00**. The later-dated bands moved because this session's later-dated strikes closed
flat instead of carrying contracts out, which is what froze them on 2026-11-27.
(Verified: computed over raw/2026-10-07…raw/2026-11-30)

The deep same-day corner at **-$4,876.00** is now **$2,003.00** worse than the entire compiled same-day book of
equal-size strikes, which stands at **-$2,873.00**; the decomposition is still exact, **-$4,876.00** plus
**+$2,003.00**. Depth on expiry day remains the one corner that carries the loss, and it got worse this session
while the same-day book as a whole improved.
(Verified: computed over raw/2026-10-07…raw/2026-11-30)

**Added 2026-11-27, computed over every compiled raw day.** Across **37** sessions and **121** strikes bought and
sold in equal size:

- **Five or fewer: 78 strikes, 59 green (75.6%), +$4,196.00**, averaging **+$53.79** a strike.
- **Six exactly: 15 strikes, 6 green (40.0%), -$343.00**, averaging **-$22.87**.
- **Seven or more: 28 strikes, 14 green (50.0%), -$3,577.00**, averaging **-$127.75**.

Everything **six or deeper** is **43** strikes and **-$3,920.00**. The two strikes added to the deep band both
lost and both were same-day, so the green rate at seven or more falls to an even **50.0%** while the average
result worsens by **$29.48** a strike. The shape still loses large rather than often.
(Verified: computed over raw/2026-10-07…raw/2026-11-27)

**Crossed with tenor, the losing corner deepened and nothing else moved.** Deep and same-day is **30** strikes,
**36.7%** green, **-$4,260.00**; deep and later-dated is unchanged at **13** strikes, **69.2%** green,
**+$340.00**; shallow and same-day is **50** strikes, **70.0%** green, **+$1,636.00**; shallow and later-dated is
unchanged at **28** strikes, **85.7%** green, **+$2,560.00**. Both later-dated bands are untouched because
2026-11-27's two later-dated strikes carried contracts out and so are not closed strikes. The whole of the
session's effect on this page sits inside same-day expiry, where it widened both tails at once.
(Verified: computed over raw/2026-10-07…raw/2026-11-27)

The deep same-day corner at **-$4,260.00** is now **$1,636.00** worse than the entire compiled same-day book,
which stands at **-$2,624.00** on [[setups/zero-dte-scalp]]; the decomposition is still exact,
**-$4,260.00** plus **+$1,636.00**. Depth on expiry day remains the one corner that carries the loss.
(Verified: computed over raw/2026-10-07…raw/2026-11-27)

**Added 2026-11-25, computed over every compiled raw day.** Across **36** sessions and **117** strikes bought and
sold in equal size, depth splits the book:

- **Five or fewer: 76 strikes, 57 green (75.0%), +$3,569.00**, averaging **+$46.96** a strike.
- **Six exactly: 15 strikes, 6 green (40.0%), -$343.00**, averaging **-$22.87**.
- **Seven or more: 26 strikes, 14 green (53.8%), -$2,555.00**, averaging **-$98.27**.

Everything **six or deeper** is **41** strikes and **-$2,898.00**. The green rate at depth seven or more is
**53.8%**, not far off a coin, so this is not a shape that loses often; it is a shape that loses large when it
loses. (Verified: computed over raw/2026-10-07…raw/2026-11-25)

**Crossed with tenor, the account's whole compiled loss sits in one corner.** Deep and same-day is **28**
strikes, **39.3%** green, **-$3,238.00**; deep and later-dated is **13** strikes, **69.2%** green, **+$340.00**;
shallow and same-day is **48** strikes, **68.8%** green, **+$1,009.00**; shallow and later-dated is **28**
strikes, **85.7%** green, **+$2,560.00**. The decomposition is exact: the same-day book's **-$2,229.00** on
[[setups/zero-dte-scalp]] is **-$3,238.00** of deep ladders plus **+$1,009.00** of shallow ones, and the
later-dated intraday **+$2,900.00** on [[setups/later-expiry-swing]] is **+$340.00** plus **+$2,560.00**.
(Verified: computed over raw/2026-10-07…raw/2026-11-25)

That reframes the tenor finding rather than replacing it. Same-day expiry is not losing money on its own: the
shallow same-day book is **+$1,009.00** over **48** strikes. What loses is depth on same-day expiry, and depth
carries signal inside both tenors — **+$21.02** against **-$115.64** a strike within same-day, and **+$91.43**
against **+$26.15** within later-dated. Both cuts are real and depth is the one with the losing corner.
(Verified: computed over raw/2026-10-07…raw/2026-11-25)

The base is **36** sessions from one account and the depth bands are uneven: **76** strikes sit at five or fewer
against **15** at exactly six, so the middle band is thin and its **-$343.00** should not be read as a level.
The ordering of the three bands is monotonic in average result, which the earlier size tests on
[[setups/zero-dte-scalp]] never produced.
(Verified: computed over raw/2026-10-07…raw/2026-11-25)

## What to do about it
Proposals only, for the Friday tune; Ty decides.

1. **Record the deepest open position per strike, every session, as its own line.** It is computable from the
   fills already in `raw/`, needs no collector change, and it is the first cut in this wiki whose average result
   orders monotonically across three bands. (Verified: computed over raw/2026-10-07…raw/2026-11-25)
2. **A cap at five contracts per strike is the obvious test and it is testable.** The shallow book is **76**
   strikes at **+$3,569.00** and **75.0%** green; the question a cap asks is what the deep **41** would have
   returned had they stopped at five, which `raw/` can answer for every one of them because the ladder's fills
   and times are all recorded. That measurement should come before the rule.
   (Verified: computed over raw/2026-10-07…raw/2026-11-25)
3. **Watch it against same-day expiry specifically.** The deep same-day corner is **-$3,238.00** over **28**
   strikes, which is more than the whole compiled loss of the same-day book. If only one thing is capped, cap
   depth on expiry day. (Verified: computed over raw/2026-10-07…raw/2026-11-25)
4. **Do not retire the dump test.** Depth explains more of the money, but the dump test catches a distinct and
   still unbroken shape, and on 2026-11-25 one seven-deep ladder lost while clearing its own floor. Keep both
   lines. (Verified: raw/2026-11-25.json; see [[mistakes/dump-below-the-ladder]])
