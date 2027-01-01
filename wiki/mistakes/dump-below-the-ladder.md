# Dump below the ladder

Closing a whole add-down position in a single fill priced below every buy in it. The ladder is built down, the last
add is made, and then the entire position is sold at once at a price under even the cheapest contract in it, so the
averaging-down is paid for twice: once on the way down and again on the exit. It is distinct from
[[setups/zero-dte-scalp]], which asks whether the strike should have been traded, and from
[[mistakes/overnight-0-1-dte]], which is about what happens when a ladder is *not* closed. Here the ladder is
closed, immediately, at the worst available price.

The test is mechanical: a sell fill that takes at least half the open position, at a premium below the minimum buy
premium of the lots it closes.

## Evidence




- **2026-12-31: two instances inside one strike, -$279.00, and for the third session running the dump beat
  settlement.** **SPY 12-31 728C** is the only strike that fires and it fires twice. The first ladder took
  **five** contracts at **1.74**, **1.70**, **1.59**, **1.46** and **1.33** (09:33:01–09:36:12) and left in a
  single fill at **1.20** (09:39:17), under the **1.33** floor, for **-$182.00** on **$782.00** of premium.
  **Nine seconds later the same strike was re-entered** at **1.19**, **1.16**, **1.14** and **1.07**
  (09:39:26–09:41:00) and those **four** also left in one fill, at **0.8975** (09:45:10), under the **1.07**
  floor, for **-$97.00** on **$456.00**. **Both fills took the whole open position, so the test fires on the
  maximum.** **SPY closed 723.11 and the strike settled at $0.00 — it never traded at or above 728 again after
  09:33 — so holding either ladder would have lost all of it: the dumps saved $600.00 and $359.00 against
  settlement.** **This is the third consecutive session in which the mechanical test has marked a
  loss-limiting decision on a dead same-day strike as a mistake**, after 2026-12-29's SPY 738C and 2026-12-30's
  TSLA 387.5C. **What the test cannot see here is the re-entry: the second ladder was opened below the price
  the first had just sold at, and it is the only reason the strike lost more than $182.00.** The session's other
  three strikes do not fire — **SPY 727C** sold **two** of two at **1.44** over a **1.30** floor and the rest in
  single pieces above it, **TSLA 01-04 395C** came off one contract at a time over a **1.80** floor, and
  **TSLA 12-31 390C** has no buy in the session to floor. (Verified: raw/2026-12-31.json; SPY 2026-12-31 bars,
  09:33 close 727.33, 15:59 close 723.11, no minute after 09:33 with high ≥ 728)
- **2026-12-30: one instance, -$160.00, and for the second session running the dump was the right trade.**
  **TSLA 12-30 387.5C** took **five** contracts at **0.78**, **0.80**, **0.74**, **0.72** and **0.56**
  (10:32:30–10:35:04) and left in a single fill at **0.40** (10:36:08), under the **0.56** floor and taking
  **5 of 5** open: the test fires on size and on price. **It is the session's only instance and its only loss.**
  **TSLA closed 387.41 and the strike expired worthless, so holding cost the whole $360.00 and the dump saved
  $200.00.** This session adds **1** instance, **5** contracts and **-$160.00** to the **154** instances,
  **868** contracts and **-$45,963.00** the page carried from its 2026-12-28 recomputation, and the dumped leg
  is red for the **155th** time out of **155**. **The red streak is intact and the page's claim is now visibly
  narrower than it reads**: the leg lost money and the decision made money, twice in two sessions — see also
  SPY 738C on [[days/2026-12-29]]. **Both were same-day strikes dumped while already dead.** The other three
  strikes of the session, including a 390C laddered to five contracts twice, were all taken off above their own
  floors. See [[days/2026-12-30]]. (Verified: raw/2026-12-30.json; TSLA 15:59 close 387.41 from the 2026-12-30
  bars; prior totals from this page's 2026-12-28 reading)

**Added 2026-12-29, recomputed over every compiled raw day.** Across **58** compiled days the page stands at
**155** instances, **828** contracts and **-$46,528.00**, and it is still **155 of 155 red**. 2026-12-29 adds
**6** instances, **9** contracts and **-$732.00**. The page has now fired on **24** of the **35** sessions with
fills; the eleven without are 2026-10-16, 2026-10-19, 2026-10-20, 2026-10-21, 2026-10-26, 2026-10-30,
2026-11-12, 2026-11-23, 2026-12-01, 2026-12-03 and [[days/2026-12-28]].
(Verified: computed over raw/2026-10-07…raw/2026-12-29)

**This reading again fails to reproduce the carried base, and the gap moved.** The 2026-12-28 reading carried
**154** instances, **868** contracts and **-$45,963.00** through that day; recomputing the same series with
2026-12-29 removed gives **149**, **819** and **-$45,796.00**. **The instance column is five low, the contract
column forty-nine low and the dollar column $167.00 apart** — a different gap from the one the 2026-12-28
reading recorded against 2026-12-11. **Two consecutive clean recomputations have now disagreed with the carried
series in different directions, so the count columns here should be read as this run's own pass and not as a
trend.** The per-session figures are stable; only the carried totals move.
(Verified: computed over raw/2026-10-07…raw/2026-12-29; the 2026-12-28 reading below)

- **2026-12-29: six instances across five strikes, -$732.00, and the clean session lasted exactly one.**
  [[days/2026-12-28]] was the page's first non-firing traded session in eight; this one fires on **five of the
  nine strikes traded**. The dumped lots cost **-$732.00**, **157%** of the session's **-$467.00** result. The
  instances: SPY 738C, **four** contracts at **0.72** under a **0.90** floor; SPXW 7425C, **three** at **2.60**
  under **2.80** and **one** at **1.60** under **1.80**; SPXW 7415C, **one** at **3.50** under **5.40**; SPXW
  7390P, **three** at **2.65** under **2.90**; NVDA 142P, **one** at **1.24** under **1.31**. **The 2026-12-28
  absence did not start a run.** (Verified: computed over raw/2026-12-29.json)
- **The largest dump of the session is also the one that saved money, which the page's test cannot see.** SPY
  738C went out as **four** contracts at **0.72**, the worst instance by the mechanical test, and **SPY closed
  736.25 so the strike expired worthless**: holding the ladder cost **$418.00** against the **$130.00** the dump
  realized. **A dump below the ladder is a bad price, not necessarily a bad decision, and this is the clearest
  case the page records.** The test stays as written — it reads entries and one exit price, not settlement — but
  this instance belongs beside [[what-ifs/exit-before-the-close]] rather than alone. (Verified:
  raw/2026-12-29.json; SPY 15:59 close 736.25 from the 2026-12-29 bars)

- **2026-12-28: no instance, and the first traded session since 2026-12-03 that the page does not fire on.**
  **Six** sells of SPY 12-28 736C, **every one above every buy then open**, at **1.10**, **1.13**, **1.31**,
  **1.19**, **1.06** and **1.27** against a cheapest lot of **0.89**. Both whole-position closes — four
  contracts at 09:55:39 and two at 10:10:20 — went out **above** the ladder, not below it. **The seven traded
  sessions before it all fired; this one has nothing to record.**
  (Verified: computed over raw/2026-12-28.json)

- **2026-12-24: eight instances over 42 contracts for -$1,301.00 — 81.7% of the session's realized loss, and
  all four strikes traded ended in one.** The session realized **-$1,593.00** on **54** contracts, so **42** of
  everything it sold went out in a dump. All eight closed the **entire** open position: TSLA 12-24 400C **six**
  of six at **0.34**, **38.2%** under **0.55**, **-$292.00**; TSLA 12-24 397.5C **eight** of eight at **0.32**,
  **13.5%** under **0.37**, **-$112.00**; TSLA 12-24 395C four separate times — **nine** at **1.05** (**11.0%**
  under **1.18**, **-$343.00**), **six** at **0.84** (**17.6%** under **1.02**, **-$126.00**), **two** at
  **0.67** (**15.2%** under **0.79**, **-$27.00**) and **three** at **0.55** (**15.4%** under **0.65**,
  **-$52.00**); TSLA 12-24 392.5C twice — **five** at **2.03** (**9.4%** under **2.24**, **-$272.00**) and
  **three** at **1.80** (**9.5%** under **1.99**, **-$77.00**). **All 8 red, as all 154 have been.**
  (Verified: computed over raw/2026-12-24.json)

  **Four dumps of one strike, and the chain is the finding.** The 395C was closed out whole and rebuilt from
  nothing **four** times inside **23.9** minutes. Across the session **four** of the eight dumps were followed
  by a fresh ladder in the same strike after **9**, **10**, **42** and **89** seconds — the **9** seconds and
  the **10** seconds are the two tightest the page records on this day. **A dump here is not an exit; it is a
  reset, and the strike was re-entered at a price the position had just been abandoned at.**
  (Verified: computed over raw/2026-12-24.json)

  **The discount widened at the top of the book and the deepest ladder was not the cheapest dump.** The
  **38.2%** on the 400C is the session's worst and came on its shallowest deep ladder (**six**); the nine-deep
  395C's four dumps averaged **14.8%** under their cheapest lots. **Depth and discount moved independently.**
  (Verified: computed over raw/2026-12-24.json)

- **2026-12-11: three instances over 15 contracts for -$460.00 — 128% of the session's realized loss, and
  three of the four strikes traded ended in one.** The session realized **-$359.00**; the dumped legs account
  for **-$460.00**, so everything else it did made **+$101.00**. **This is the second consecutive session in
  which the dumped legs exceed the whole loss**, after **126%** on 2026-12-10, and the share of the book is
  **75.0%** against that session's **91.7%**. All three closed the **entire** open position: TSLA 12-11 352.5C
  **six** of six at **0.60**, **25.9%** under **0.81**, **-$214.00**; TSLA 12-11 350C **six** of six at
  **0.82**, **9.9%** under **0.91**, **-$173.00**; TSLA 12-11 347.5C **three** of three at **1.18**, **10.6%**
  under **1.32**, **-$73.00**. **All 3 red, as all 155 have been.**
  (Verified: computed over raw/2026-12-11.json)

  **The chain is here too, at one tenth the size.** The 347.5C was dumped at 10:21:10 and re-entered **six
  seconds** later at **1.18** — the same price the three had just been abandoned at — then sold at **1.40** at
  10:23:00 for **+$22.00**, the session's only profitable same-day sell. Where 2026-12-10 recorded three SPX
  ladders dumped in sequence at successively lower strikes, this session dumped three strikes walking **down**
  in strike too: 352.5 at 09:58:33, 350 at 10:18:49, 347.5 at 10:21:10. **The three dumps fit inside 22
  minutes 37 seconds and they are the whole loss.** (Verified: raw/2026-12-11.json)

  **It is the page's mildest firing session since 2026-10-30 and its mildest of December, on a session with a
  single underlying and a four-strike book.** **-$460.00** against **-$470.00** on 2026-10-30 and
  **-$4,570.00** one session earlier. **The pattern held through a nine-fold drop in fill rate**, which is the
  strongest evidence the page has that it is not a function of how busy the session is. See
  [[mistakes/deep-ladder]]. (Verified: computed over raw/2026-10-07…raw/2026-12-11)
- **2026-12-10: 12 instances over 57 contracts for -$4,570.00 — 126% of the session's realized loss, and
  eleven of the twelve strikes traded ended in one.** The session realized **-$3,626.00**; the dumped legs account for
  **-$4,570.00**, so everything else it did made **+$944.00**. **That share of a session's book — 91.7% — is the
  highest the page records**, against **81.8%** on 2026-10-07 and **64.0%** (sixteen of twenty-five strikes)
  on 2026-12-09. By size: SPXW
  12-10 7310C **nine** of nine at **1.35**, **49.1%** under **2.65**, **-$2,000.00**; SPXW 12-10 7300C **nine**
  of nine at **1.05**, **19.2%** under **1.30**, **-$525.00**, then **four** of four at **0.70**, **26.3%**
  under **0.95**, **-$130.00**; NVDA 12-11 140C **eight** of eight at **0.40**, **23.1%** under **0.52**,
  **-$491.00**; SPXW 12-10 7270C **three** of three at **1.35**, **38.6%** under **2.20**, **-$295.00**; NVDA
  12-11 135C **five** of five at **0.80**, **27.3%** under **1.10**, **-$231.00**; NVDA 12-18 145C **five** of
  five at **1.07**, **22.5%** under **1.38**, **-$227.00**; SPY 12-10 725C **three** of three at **0.64**,
  **47.5%** under **1.22**, **-$225.00**; SPY 12-11 724C **three** of three at **1.14**, **29.6%** under
  **1.62**, **-$158.00**; NVDA 12-11 130C **four** of four at **1.96**, **10.9%** under **2.20**,
  **-$150.00**; TSLA 12-11 365C **two** of two at **1.26**, **17.6%** under **1.53**, **-$82.00**; SPY 12-11
  730C **two** of two at **0.72**, **8.9%** under **0.79**, **-$56.00**. **All 12 red, as all 152 have been.**
  (Verified: computed over raw/2026-12-10.json)

  **The session's three SPX ladders were dumped in sequence, each one begun after the last was abandoned.**
  The 7310C went at 10:02:42; the 7300C was opened **sixteen seconds** later at 10:02:58, dumped at 10:18:25,
  added to twice more and dumped again at 10:30:40; the 7270C was opened at 10:19:13, **48 seconds** after the
  7300C's first dump, and went at 10:31:04. **Three strikes, four dumps, -$2,950.00, inside 34 minutes, each
  re-entry made at a lower strike than the one just abandoned.** Where 2026-12-09 recorded one whole-book
  abandonment inside seven minutes, this is a chain: the dump is not the end of the decision but the start of
  the next one. (Verified: raw/2026-12-10.json)

  **Five of the twelve fired inside 32 seconds, and four of those were the session's non-SPX book.** Between
  10:06:12 and 10:10:28 the SPY 12-11 730C, NVDA 12-11 135C, NVDA 12-18 145C and NVDA 12-11 130C all went —
  **16** contracts across four strikes and two underlyings for **-$664.00** — with the SPY 12-10 725C dumped
  101 seconds earlier at 10:04:31. **Every NVDA strike the session held was dumped, and so was every SPY
  strike.** (Verified: computed over raw/2026-12-10.json)

- **2026-12-09: 19 instances over 120 contracts for -$8,230.00 — the most instances ever recorded in one
  session, and 194% of the session's realized loss.** The session realized **-$4,238.00**; the dumped legs
  account for **-$8,230.00**, so everything else it did made **+$3,992.00**. The previous instance high was
  **16** on 2026-11-02; the worst dollar session is still 2026-12-04 at **-$10,878.00**. By size: TSLA 12-11
  380C **15** of 15 open at **0.81**, **15.6%** under **0.96**, **-$941.00**; TSLA 12-09 360C **20** of 20 at
  **0.99**, **23.8%** under **1.30**, **-$1,530.00**; QQQ 12-09 657C **10** of 10 at **0.98**, **18.3%** under
  **1.20**, **-$728.00**; SPXW 12-09 7350C **nine** of nine at **0.25**, **50.0%** under **0.50**,
  **-$690.00**; TSLA 12-09 357.5C **10** of 10 at **0.99**, **26.1%** under **1.34**, **-$683.00**; SPY 12-10
  730C **four** of four at **0.83**, **52.6%** under **1.75**, **-$430.00**; TSLA 12-31 420C **eight** of eight
  at **1.31**, **12.1%** under **1.49**, **-$390.00**; TSLA 12-18 390C **five** of five at **1.65**, **17.5%**
  under **2.00**, **-$360.00**; SPY 12-09 724C **three** of three at **0.58**, **51.3%** under **1.19**,
  **-$342.00**; SPXW 12-09 7325C **two** of two at **0.50**, **72.2%** under **1.80**, **-$315.00**; QQQ 12-09
  655C **three** of three at **0.51**, **64.8%** under **1.45**, **-$291.00**; TSLA 12-09 355C **two** of two at
  **0.87**, **56.9%** under **2.02**, **-$231.00**; then seven smaller — TSLA 12-11 375C (**-$234.00**), SPXW
  12-09 7275C twice (**-$420.00**, **-$100.00**), SPXW 12-09 7260C twice (**-$310.00**, **-$160.00**), TSLA
  12-11 380C again (**-$60.00**) and NVDA 12-09 133C (**-$15.00**). **All 19 red, as all 140 have been.**
  (Verified: computed over raw/2026-12-09.json)

  **Eight of the nineteen fired inside seven minutes, and that cluster is a new shape for this page.** Between
  14:10:59 and 14:17:47 the session closed **36** contracts across **eight** different strikes for
  **$3,031.00** of proceeds and **-$3,049.00** of P&L — SPXW 7350C, SPXW 7325C, SPY 724C, SPY 730C, QQQ 655C,
  TSLA 355C, TSLA 420C and TSLA 390C, in that order, each one a dump by this page's test. Every previous
  session recorded its dumps spread across hours. **This is the page's first whole-book abandonment inside one
  decision window**, and it was followed by re-entry rather than by stopping: the session then traded SPXW and
  SPY same-day calls until the close and the afternoon made **+$3,271.00** of cash.
  (Verified: computed over raw/2026-12-09.json)

  **Dumps far below the floor are four times as common here as in the whole prior base.** **Seven** of the
  nineteen sold at **50%** or more below the cheapest contract in the lot, topping out at **72.2%** on SPXW
  12-09 7325C — **36.8%** of the session's instances, against **11** of **121** (**9.1%**) across every earlier
  compiled day. The prior base does hold worse single readings, up to **99.2%**, so the severity is not new; the
  frequency is. These are not slippage on a block exit, they are positions abandoned after the premium had
  already gone: **six** of the seven are same-day expiry and **five** were first bought at or after 12:00.
  See [[rules/spx-after-1200]] and [[mistakes/deep-ladder]].
  (Verified: computed over raw/2026-10-07…raw/2026-12-09)

  **Carried lots are a small part of this one: 2 of the 19 instances, 23 contracts, -$1,331.00.** TSLA 12-11
  380C's 15-contract dump closed **eight** carried contracts (**-$644.00** of its **-$941.00**) and TSLA 12-31
  420C's closed **three** (**-$200.00** of **-$390.00**). The other **17** instances, **97** contracts and
  **-$6,899.00**, were built and abandoned inside the session — **83.8%** of the session's dump total, against
  **58.4%** carried one session earlier. (Verified: computed over raw/2026-12-09.json)

- **2026-12-08: five instances over 30 contracts for -$913.00, and the whole of the session's realized loss and
  then some.** The session realized **-$182.00**; the dumped legs account for **-$913.00**, so everything else
  it did made **+$731.00**. By event: NVDA 12-11 140C **seven** of seven open at **1.50**, **9.1%** under its
  **1.65** floor, **-$281.00**; NVDA 12-18 148C **eleven** of eleven at **1.55**, **5.5%** under **1.64**,
  **-$252.00**; SPY 12-11 730C **four** of four at **2.95**, **7.8%** under **3.20**, **-$131.00**; AAPL 12-11
  352.5C **five** of five at **2.76**, **4.8%** under **2.90**, **-$131.00**; SPY 12-10 730C **three** of four
  at **2.13**, **11.6%** under **2.41**, **-$118.00**. **All five red, as all 121 have been.**
  (Verified: computed over raw/2026-12-08.json)

  **The carried-book exclusion the previous reading asked for has its first ordinary test, and it changes the
  session's reading by a third.** **Two** of the five instances closed lots carried in from 2026-12-07 — NVDA
  12-11 140C and NVDA 12-18 148C, **18** contracts and **-$533.00**, **58.4%** of the session's dump total.
  Counted on ladders built and dumped inside one session the figure is **three** instances, **12** contracts and
  **-$380.00**. Unlike 2026-12-07, neither carried instance is an expiry-day lot sold at pennies: both strikes
  had three and ten days left and both fills were within **9.1%** of their floors, so here the test is measuring
  a real decision rather than arithmetic. (Verified: computed over raw/2026-12-08.json)

  **The dump is now the session's only failing test, and that is new.** 2026-12-04 and 2026-12-07 paired a dump
  with a deep ladder on almost every losing strike. This session built no ladder past **five** open anywhere —
  [[mistakes/deep-ladder]] added nothing — and still gave up **-$913.00** to one-fill exits. **Four of the five
  blocks closed the entire open position in a single fill.** On a session with no depth to blame, the exit
  remains. See [[days/2026-12-08]]. (Verified: computed over raw/2026-12-08.json)

- **2026-12-07: thirteen instances, 55 contracts, -$4,595.00 — the page's second-worst session, and the first
  where most of the damage was not the exit's.** Only 2026-12-04's **-$10,878.00** is larger. The split matters
  more than the total: **six** instances over **16** contracts, **-$3,360.00**, are the carried book from
  2026-12-04 going out in the first four minutes, where the loss was already in the basis and the dump test is
  firing on positions this session never chose; **seven** instances over **39** contracts, **-$1,235.00**, are
  ladders this session built and dumped. On the narrower figure this is the mildest of the last four sessions.
  (Verified: computed over raw/2026-12-07.json)

  **The carried instances, for the record.** SPY 12-08 735C **11** at **0.5909** at 09:30:55 against a **1.60**
  floor (**-63.1%**, **-$1,756.00**) — the largest single-fill loss on the page outside 2026-12-04. Then the
  three same-day expiries, each sold in two one-contract fills for pennies: TSLA 12-07 415C at **0.03**
  (**-99.2%** and **-99.1%**, **-$704.00**), AMD 12-07 470C at **0.04** (**-98.8%** and **-98.6%**,
  **-$612.00**), NVDA 12-07 139C at **0.10** (**-96.6%**, **-$288.00** on the carried lot). The percentages are
  arithmetically true and analytically empty: a far-out-of-the-money call on its expiry morning has no price
  above pennies to sell at. **This is the page's own test misfiring, and it is worth naming rather than
  counting.** (Verified: raw/2026-12-07.json)

  **The seven instances the session actually earned.** TSLA 12-09 390C **eight** at **0.80** at 10:02:40 against
  **0.99** (**-19.2%**, **-$402.00**); SPY 12-11 735C **seven** at **2.37** at 10:47:03 against **2.49**
  (**-4.8%**, **-$218.00**) and **five** at **1.87** at 12:34:00 against **2.12** (**-11.8%**, **-$200.00**);
  SPY 12-08 729C **eight** at **0.96** at 11:14:02 against **1.07** (**-10.3%**, **-$182.00**) and **five** at
  **0.78** at 11:36:06 against **0.85** (**-8.2%**, **-$68.00**); SPY 12-11 740C **five** at **0.91** at
  12:50:44 against **1.07** (**-15.0%**, **-$137.00**); and NVDA 12-07 139C's one same-session contract at
  **0.10** against **0.38** (**-73.7%**, **-$28.00**). **The depths are shallower than the page is used to** —
  the largest is **eight** contracts, against 2026-12-04's **20** — and so are the shortfalls: five of the seven
  are inside **15.0%** of their floor, where 2026-12-04's three worst ran **18.4%** to **26.8%**.
  (Verified: raw/2026-12-07.json)

  **One of the seven is faulted by the bars and the rest are not.** TSLA rose **1.70%** in the half hour after
  the 390C block went out — the day's largest post-exit move and the one exit the candles say was early. After
  the other six, the underlying fell or was flat. Across all **31** exits of the session the underlying fell
  after **22**, so the session's exits were mostly well-timed even where the price sat under the ladder's floor:
  **a dump below the floor is not the same thing as a dump at the wrong moment**, and this session separates
  the two more cleanly than any the page holds. (Verified: raw/2026-12-07.json)

- **2026-12-04: ten instances, 93 contracts, -$10,878.00 — 2.90× the worst session this page had, and more than
  the session's entire loss.** The session realized **-$8,767.00**, so the dumped legs cost **$2,111.00** more
  than the day did: everything not dumped made money together. The previous worst was 2026-11-13 at
  **-$3,747.00** over **66** contracts. **Three** of the ten fills landed inside **32 seconds** —
  - **SPXW 12-04 7420C.** **Twenty** at **1.80** at 09:47:12 against a **2.40** floor (**-25.0%**,
    **-$3,585.00**). A twenty-contract ladder bought down from **5.40** in **20** separate fills over twelve
    minutes forty seconds, ended in one. The worst single strike the journal holds.
  - **TSLA 12-04 420C.** **Fifteen** at **1.728** at 09:47:39 against a **2.36** floor (**-26.8%**,
    **-$2,493.00**). Second-worst strike recorded.
  - **SPY 12-04 735C.** **Fourteen** at **1.15** at 09:47:44 against a **1.41** floor (**-18.4%**,
    **-$969.00**).

  Those three are **49** contracts and **-$7,047.00**, **80.4%** of the day's realized loss, thirteen minutes
  into the session. The remaining seven ran to 11:16:58 and added **-$3,831.00**: TSLA 12-04 415C **12** at
  **1.68** (**-33.1%** under floor, the deepest shortfall the page has recorded), SPXW 12-04 7400C **10** at
  **1.30**, SPXW 12-04 7390C **six** at **0.95** and **three** at **1.65**, TSLA 12-04 412.5C **seven** at
  **1.58** and **one** at **1.50**, SPXW 12-04 7375C **five** at **1.65**.
  **Two of the ten sit inside strikes that still made money** — SPXW 7375C made **+$805.00** and would have
  made more, SPXW 7400C lost only **-$395.00** after **eight** contracts were scaled out above their floor —
  which is the page's distinction intact at its largest scale: the dump is the exit price, not the decision to
  be out. **124** of the **148** contracts closed on the session went out in blocks of **five** or more.
  Nothing is scored against holding: bars are missing for this session.
  See [[days/2026-12-04]] and [[mistakes/deep-ladder]].
  (Verified: computed over raw/2026-12-04.json; raw/2026-12-04.json, sources.bars = missing)

- **2026-12-03: the test fires nothing, on a session where every strike made money.** **Five** strikes and
  **11** sell fills produced no dump: each sell priced between **11.1%** and **51.2%** above the cheapest
  contract it closed, and the deepest position of the day was **four**. Entries and exits ran close to
  one-for-one — **13** buys to **11** sells — and the session realized **+$636.00**, **five** of five green.
  Taken with the session before it, this is the cleanest paired comparison the page has: 2026-12-02 ran
  **2.72** buys per sell with **four** dumps and lost **-$1,571.00**; this one ran **1.18** with none and made
  money. See [[days/2026-12-03]]. (Verified: computed over raw/2026-12-02…raw/2026-12-03)

- **2026-12-02: four instances, 29 contracts, -$2,129.00 on the dumped legs, and they are the entire session
  loss.** The session realized **-$1,571.00**; the **21** sell fills that are not dumps are **+$558.00**
  together, so the four dumped exits account for the loss and more. Three strikes were hit:
  - **SPXW 12-02 7450C, twice.** **Ten** at **1.50** at 10:18:56 against a **1.80** floor (**-16.7%**,
    **-$1,225.00**), then **eight** at **0.85** at 10:55:53 against a **0.95** floor (**-10.5%**,
    **-$320.00**). An **18**-contract ladder bought down from **3.90** to **0.95** in 18 separate fills and
    taken off in two.
  - **SPY 12-02 739C.** **Seven** at **0.9414** at 10:24:31 against a **1.44** floor, **-34.6%**,
    **-$440.00** — the deepest shortfall against its own floor since 2026-10-23. The whole ladder was bought
    inside eighty-nine seconds and fully exited eight minutes nineteen seconds after the first buy.
  - **NVDA 12-02 150C.** **Four** at **1.19** at 10:24:46 against a **1.46** floor, **-18.5%**, **-$144.00**.

  **Three of the four beat holding to settlement and one did not**, which is the distinction this page exists to
  draw. SPXW 7450C and SPY 739C both settled worthless, so those three fills saved **$2,839.00** of proceeds
  against holding; NVDA 150C settled **1.83** in the money and that dump cost **$256.00**. Being out was right
  in three cases out of four — the price paid to get out was wrong in all four.
  See [[days/2026-12-02]] and [[what-ifs/exit-before-the-close]].
  (Verified: raw/2026-12-02.json, bars present)

- **2026-12-01: the test fires nothing, and nothing lost money.** **Ten** strikes and **69** sell fills produced
  no dump. The session's only full-position single fill — **seven** NVDA 12-02 160C at **1.36** at 14:18:24 —
  closed lots whose cheapest buy was **1.31**, clearing the floor by **3.8%**, so the test passes it. That fill
  still lost **$79.00** against its own basis while the strike stayed green **+$126.00** on its earlier legs,
  which is the distinction this page draws: a full-position exit is not the error, a full-position exit *below
  the ladder* is. This is the sixth zero-dump session of the **24** with fills, and the first since 2026-10-26 in
  which no dump occurred and no strike lost money — on a book of **ten** strikes against that session's
  **three**. The 2026-11-30 reading said the test selected exactly the losing set; here it selected the empty set
  and the losing set was empty too. See [[days/2026-12-01]] and [[mistakes/deep-ladder]].
  (Verified: raw/2026-12-01.json; computed over raw/2026-10-07…raw/2026-12-01)

- **2026-11-30: four instances, 34 contracts, -$991.00 on the legs, and all four beat holding to settlement.**
  QQQ 11-30 659C was dumped twice, **11** contracts at **0.94** against a **1.03** floor (**-8.7%**,
  **-$415.00**) and **eight** at **0.74** against **0.80** (**-7.5%**, **-$123.00**); SPY 11-30 733C twice,
  **seven** at **0.91** against **1.08** (**-15.7%**, **-$237.00**) and **eight** at **0.59** against **0.71**
  (**-16.9%**, **-$216.00**). See [[days/2026-11-30]]. (Verified: raw/2026-11-30.json)

  **These four strikes are the only two that lost money on the session, and the page's test picks both out of
  ten.** The other **eight** strikes were green and the same-day book was **-$249.00**; without the two dumped
  strikes it is **+$637.00**. That is the cleanest separation this page has produced: the mechanical test, run
  over a session it had never seen, selected exactly the losing set and nothing else.
  (Verified: raw/2026-11-30.json)

  **The 2026-11-23 tendency is restored after the single exception of 2026-11-27.** Both dumped strikes settled
  worthless — QQQ closed **658.03** against **659** and SPY **732.12** against **733** — so every one of the
  four dumps beat holding to expiry, by **$1,034.00**, **$592.00**, **$637.00** and **$472.00**, **+$2,735.00**
  together. The 2026-11-27 reading asked that same-day dumps beating holding be stated as a tendency with a
  measured exception rather than a rule; on this session the tendency holds four times out of four and the
  exception count stays at one. The error remains in the adds, not in being out.
  (Verified: raw/2026-11-30.json, bars present)

  **Speed is not the marker on this session, but the re-ladder is.** The gaps between last add and dump are
  **153s**, **487s**, **101s** and **103s**; three sit under two minutes and the fourth is near the
  eighteen-instance median of **472** seconds recorded on 2026-11-23, so the pair-level speed finding of
  2026-11-25 neither holds nor breaks here. What both strikes do show is a dump followed immediately by a fresh
  ladder on the same strike: QQQ re-laddered **eight** deep in **22 seconds** after its first dump and was
  dumped again **eight minutes** later, and SPY re-laddered twice. The whole QQQ episode ran **13 minutes
  51 seconds** from first add to second dump for **-$538.00**. That shape — dump, re-enter lower, dump again —
  is worth a count of its own if it recurs. (Verified: raw/2026-11-30.json)

  **Every dumped leg is also a deep ladder, for the first time unanimously.** All four legs reached **seven**
  or more open before the dump (**11**, **8**, **7**, **8**), so on this session the depth test and the dump
  test select the same strikes. See [[mistakes/deep-ladder]]. (Verified: raw/2026-11-30.json)

- **2026-11-27: two instances, 22 contracts, -$980.00, and the first session where the two disagree about
  whether the dump was the error.** Both are full-position one-fill exits below their own floor, both same-day
  expiry, both NVDA. The **150C** took **12** contracts at **0.4800** at 09:47:02 against a **0.75** floor
  (**-36.0%**), **-$612.00**, **61** seconds after the last add; the **148C** took **10** at **0.6400** at
  10:05:18 against **0.78** (**-17.9%**), **-$368.00** on the dumped leg, **283** seconds after the last add.
  (Verified: raw/2026-11-27.json)

  **This session has bars, so both were scored at once, and they split.** NVDA closed **150.04**. The 150C
  settled **$0.04** in the money, so dumping **36.0%** below the floor still beat holding by **+$528.00**; the
  148C settled **2.04** in the money, so dumping on the better terms gave up **+$1,400.00**. Every same-day
  instance scored before this session fell on the "dump beats holding" side of the 2026-11-23 split. One no
  longer does, and it is the one that was dumped less badly. What decides it is where the close lands relative
  to the strike, which the exit price does not know.
  (Verified: raw/2026-11-27.json; see [[what-ifs/exit-before-the-close]])

  The **-36.0%** is the deepest discount since this count began on 2026-11-10, past the **-30.3%** of
  2026-11-25. Two deeper ones sit in the raw files outside the counted window: **-48.3%** on 2026-10-07
  (TSLA 385C, 9 contracts) and **-47.4%** on 2026-10-22 (SPXW 7690C, 7 contracts).
  (Verified: computed over raw/2026-10-07…raw/2026-11-27)

  **A third ladder, twice as deep, did not trip the test and did not lose.** NVDA 12-04 160C went **fifteen**
  deep and was taken off one contract at a time across **4 hours 21 minutes** for **+$194.00** realized. The
  page's shape is the one-fill exit, not the ladder, and this session is the clearest evidence of that it has:
  the deepest ladder of the day was the profitable one. See [[mistakes/deep-ladder]].
  (Verified: raw/2026-11-27.json)

- **2026-11-25: two instances, 16 contracts, -$915.00, and the two fastest gaps the page has recorded.** Both are
  full-position one-fill exits below the floor of their own ladder, both same-day expiry. TSLA 11-25 372.5C,
  **8** contracts at **0.4813** at 09:45:00 against a **0.69** floor (**-30.3%**), **-$465.00**, **85** seconds
  after the last add; QQQ 11-25 603P, **8** at **1.07** at 09:55:22 against **1.24** (**-13.7%**), **-$450.00**,
  **45** seconds after the last add. The QQQ ladder was built and gone inside **2 minutes 55 seconds** start to
  finish. (Verified: raw/2026-11-25.json)

  The **-30.3%** is the deepest discount since this count began on 2026-11-10, against the **-1.0%** to
  **-28.9%** range the 2026-11-20 block recorded. It is not the deepest in the raw files: a **-47.4%**
  full-position exit on 2026-10-22 (SPXW 7690C, 7 contracts) predates the counted window.
  (Verified: computed over raw/2026-10-07…raw/2026-11-25)

  **A third ladder of the same size lost without tripping the test.** NVDA 11-25 148C went **seven** deep,
  **1.43** down to **0.54**, and left in one fill at **0.73** — above its own floor, so the test correctly does
  not count it, and it still lost **-$142.00**. The three deepest ladders of the session were its only three
  losers, which is the question this page has been asking from the other end since 2026-11-23. It now has its own
  page: [[mistakes/deep-ladder]]. (Verified: raw/2026-11-25.json)

  **The three NVDA legs this page left open are now scored.** The 2026-11-24 block said nothing would be claimed
  about NVDA 11-25 160C, 162.5C and 165C until this run priced them. There is no bars file for 2026-11-25, but
  NVDA's own same-day options bound it: the 143C was bought at **1.87** at 09:43:21, and a call cannot trade
  below intrinsic, so NVDA was at or below **144.91** at that moment. The three strikes needed **160.00** or
  better, a rise of at least **10.4%** in the remaining session. All three dumps therefore beat holding to
  expiry, keeping **$2,968.00** of proceeds that would otherwise have settled at zero, and the same is true of
  the **157.5C** that was not dumped. **Of 24 occurrences, 22 are scored and the two new ones are not**: their
  expiry is the session this run compiles, and without bars the close cannot be priced. The same premium trick
  only narrows them. QQQ was at or above **607.47** at 10:16:45, from the 611P sold at **3.53**, so the **603P**
  needed a fall of more than **4.47** points (**0.74%**) over the rest of the session to be worth anything —
  possible, so nothing is claimed. TSLA was at or below **372.98** at 09:45:00, from the dumped call's own price,
  and needed to finish above **372.50**.
  Likely (basis: raw/2026-11-25.json 143C premium at 09:43:21; raw/2026-11-24.json for the strikes and
  proceeds; no bars file for 2026-11-25, so the close is not priced and the bound stops at 09:49:01.)

- **2026-11-24: four instances in 19 minutes, 18 contracts, -$735.00 on the legs — and three of them cannot be
  scored yet.** Every one of them is a full-position one-fill exit below the floor of the lots it closed, FIFO:
  NVDA 11-25 165C, **5** contracts at **1.03** at 09:47:04 against a **1.10** floor (**-6.4%**), **-$188.00**;
  SPY 11-24 715P, **4** at **1.46** at 10:00:17 against **1.72** (**-15.1%**), **-$226.00**; NVDA 11-25 162.5C,
  **4** at **1.09** at 10:04:07 against **1.37** (**-20.4%**), **-$147.00**; NVDA 11-25 160C, **5** at **1.55**
  at 10:05:54 against **1.70** (**-8.8%**), **-$174.00**. All four ladders were built down and taken out whole
  inside the same 19-minute window, and all four lost on the leg.

  The scoring is split by horizon, which is the lesson 2026-11-23 forced onto this page. The SPY put was same-day
  expiry: SPY fell from **719.33** at the dump to **713.80** by 10:30, **$1.20** inside the strike, so holding
  half an hour would have helped — but SPY closed **718.79** and it settled worthless, so the dump beat holding to
  expiry by **$584.00**. The three NVDA legs expire **2026-11-25**, the session after this one. At the
  2026-11-24 close NVDA was **155.48**, leaving **160.00** and **162.50** and **165.00** out of the money by
  **$4.52** to **$9.52** with no intrinsic, but that is not their expiry and nothing is claimed about them until
  the next run prices them.

  The session's own control is on the same underlying in the same hour. NVDA 11-25 157.5C took **10** contracts
  the same way and was never closed in one fill — six sells of one or two between 10:55:33 and 12:10:05 — and
  returned **+$199.00**, while the three NVDA strikes that were dumped returned **-$454.00** on the dumped legs.
  Same underlying, same tenor, same ladder-down entry, opposite exit shape, opposite sign.
  (Verified: raw/2026-11-24.json)
- **2026-11-23 reverses the verdict on 2026-11-20's eight dumps, on the two that can be priced.** Friday's
  instances were scored against Friday's close and all eight were called right. The next session re-prices two of
  them. TSLA 11-25 385C: **6** contracts dumped at **1.01** for **$606.00** at 12:03:28 Friday; the **2**
  contracts of the same strike carried into Monday sold at **5.70** and **9.95**, so those six were worth
  **$3,420.00 to $5,970.00** at prices actually filled — **$2,814.00 to $5,364.00** given up. NVDA 11-25 149C:
  **9** contracts dumped at **0.95** and **0.78** for **$804.00**; NVDA closed Monday at **165.19**, putting
  intrinsic alone at **16.19**, so the nine were worth at least **$14,571.00** — a floor of **$13,767.00** given
  up. See [[days/2026-11-23]] and [[days/2026-11-20]].
  (Verified: raw/2026-11-20.json, raw/2026-11-23.json)
- **The horizon was the whole of the disagreement.** Friday's three same-day dumps settled worthless and nothing
  changes for them; exiting returned the full premium. The five later-expiry dumps had **5** days or **56** left
  and were scored as if they expired at Friday's bell. Of those five, two are priced or bounded above and both
  gave up multiples of what they took; NVDA 01-15 190C, SPY 11-25 728C and SPY 11-20 729C are not traded on
  2026-11-23 and are out of the money at its close, so **nothing is claimed about them** — the 190C in particular
  had **53** days left and a 175C of the same expiry fetched **6.05–8.50** that morning. A dump of a position
  with time left cannot be scored at the session close; it needs the horizon stated with it.
  (Verified: raw/2026-11-20.json, raw/2026-11-23.json)
- **2026-11-23: the first full-position one-fill exit compiled that clears its own floor, so the count does not
  move.** SPY 11-23 726C was laddered **1.55 → 0.74** over five contracts between 11:35:58 and 11:42:32 and all
  five went out at **11:50:22** at **0.98** — the whole position in one fill, **-$82.00**, **470 seconds** after
  the last add. At **0.98** the price is above the **0.93** and **0.74** buys, so it fails the page's mechanical
  test and is **not** an instance. It is the nearest miss recorded and worth keeping: the shape here is the
  one-fill exit, and what the test isolates is the exit *below the floor*, not the one-fill exit itself.
  The count stands at **18**. (Verified: raw/2026-11-23.json)
- **2026-11-20: eight occurrences in one session, all eight red for -$1,888.00, and all eight right.** This is
  the most instances any compiled session holds, one more than 2026-11-13's seven, over **33** contracts:
  **$4,958.00** of cost against **$3,070.00** of proceeds, a **38.1%** bleed. NVDA 01-15 190C **9** contracts at
  **0.90** against a ladder built across three sessions 2.42 → 1.06, **-$639.00**; TSLA 11-25 385C **6** at
  **1.01** against 2.40 → 1.30, **-$412.00**; NVDA 11-25 149C **6** at **0.95** against 1.85 → 1.11,
  **-$286.00**, and then **3** more at **0.78** against 0.95 → 0.83, **-$39.00**; SPY 11-25 728C **5** at
  **1.03** against 1.90 → 1.31, **-$263.00**; SPY 11-20 729C **1** at **0.30** against **1.99**, **-$169.00**;
  SPXW 11-20 7300C **2** at **0.75** against 1.25 → 0.90, **-$65.00**; SPY 11-20 714C **1** at **1.55** against
  **1.70**, **-$15.00**. See [[days/2026-11-20]]. (Verified: raw/2026-11-20.json)
- **2026-11-20 is the page's first counterexample on the exit, and it is unanimous.** On every one of the eight,
  the underlying was lower at the close than at the moment of the dump — NVDA **140.31 → 125.81**, TSLA
  **352.94 → 345.99**, SPY **700.46 → 690.81**, SPX **7,094.2 → 6,908.1** by the SPY × 10 proxy — and the three
  same-day strikes among them all settled worthless. Holding would have lost more in all eight cases. Seventeen
  of the eighteen instances this page has recorded lost money on the leg; this is the first session where that
  loss was unavoidable by the time the sell was made, because the position should not have been there.
  (Verified: raw/2026-11-20.json)
- **2026-11-20 and 2026-11-13 bound the page from opposite ends.** Both are dump-heavy sessions — eight
  instances and seven — and both are among the two worst compiled, **-$3,195.00** and **-$4,006.00**. On
  2026-11-13 the dumps were wrong: META 11-13 635C was sold at 0.72 and settled **$6.99 in the money**,
  **-$3,762.00** against holding. On 2026-11-20 they were right on all eight. The difference is not the exit
  method, which is identical, but what the underlying did afterwards. The cost the page measures is paid when
  the ladder is built downward; whether the sell adds to it or saves money is decided by the tape.
  (Verified: raw/2026-11-20.json, raw/2026-11-13.json)
- **2026-11-13: seven occurrences in one session, all seven red, -$3,597.00 on the dumped legs.** QQQ 11-18 700C
  dumped **17** contracts at **1.00** at 10:26:13 against a ladder built 2.94 → 1.32, **-$1,925.00** and the
  largest single instance recorded; NVDA 11-18 180C **12** at **1.43** against 2.02 → 1.56, **-$447.00**; NVDA
  11-13 165C **10** at **0.606** against 1.21 → 0.69, **-$360.00**; NVDA 11-13 162.5C **9** at **0.52** against
  1.10 → 0.69, **-$348.00**; NVDA 11-13 167.5C **9** at **0.56** against 1.35 → 0.63, **-$222.00**; META 11-13
  635C **6** at **0.72** against 1.36 → 0.83, **-$197.00**; SPY 11-13 751P **3** at **1.16** against 1.61 →
  1.34, **-$98.00**. The session realized **-$4,006.00**, the worst compiled, and these legs are **90%** of it.
  See [[days/2026-11-13]]. (Verified: raw/2026-11-13.json)
- **2026-11-13 carries the page's cleanest control.** QQQ 11-18 700C and QQQ 11-18 695C are the same underlying
  and the same expiry, with ladders built within half an hour of each other. The 700C was dumped in one fill and
  lost **-$1,925.00**. The 695C was sold in **six** separate fills 12:06:59–15:51:46 at 2.15–2.75 and returned
  **+$43.00** — the session's only green strike. Nothing else distinguishes them.
  (Verified: raw/2026-11-13.json)
- **2026-11-13: the META dump is also the session's largest settlement miss.** The six contracts sold at **0.72**
  closed **$6.99 in the money** and were worth **$4,194.00** held to expiry against the **$432.00** taken,
  **-$3,762.00**. The dump did not merely take the worst price of the ladder; it took it on the one strike of the
  five settled that session that finished in the money. See [[what-ifs/exit-before-the-close]].
  (Verified: raw/2026-11-13.json)
- **2026-11-11: SPXW 11-11 7635C, 13 contracts at 0.60 against a ladder built 2.60 → 0.85, -$1,275.00, and the
  re-entry behind it made money.** The dump came **167 seconds** after the last add. Six contracts were then
  bought back at 0.55–0.75 and sold at 0.85–0.90 for **+$150.00**. Same strike, same half hour, opposite result,
  separated only by whether the exit was taken at the bottom of the ladder. See [[days/2026-11-11]].
  (Verified: raw/2026-11-11.json)
- **2026-11-10: NVDA 11-11 172.5C twice in one session, -$499.00 and -$69.00.** Eight contracts bought
  10:31:16–10:47:36 from 2.34 to 1.45 were sold at **1.2712500001** at 10:53:26, **350 seconds** after the last
  add; four bought 11:57:21–12:03:36 at 1.04–1.10 were sold at **0.91** at 14:39:36. The middle cycle of the same
  strike, **5** contracts bought at 1.24–1.25 and sold at **1.78**, was the only one not dumped and the only one
  that made money, **+$269.00**. See [[days/2026-11-10]]. (Verified: raw/2026-11-10.json)
- **2026-11-12 is the counterexample that bounds the page, and it is a near miss.** The session's one losing
  group, **15** TSLA 11-13 395C contracts sold in one fill at **2.594**, sits below the group's **3.0288**
  average cost but **above** its four cheapest buys, so it does not meet the test. It lost **-$445.00** on
  **$4,846.00** of cost — a **9.2%** bleed against the **40.7%** of the ten qualifying instances — on a session
  that was otherwise six strikes green for **+$1,007.00**. Selling below average cost is ordinary; selling below
  the floor of the ladder is what this page measures. See [[days/2026-11-12]]. (Verified: raw/2026-11-12.json)

## Count so far



**Added 2026-12-31, recomputed over every compiled raw day in one pass.** Across **60** compiled days the page
stands at **162** instances, **850** contracts and **-$47,131.00**, and it is still **162 of 162 red**: a green
dumped leg has never been recorded, now over **37** sessions with fills. 2026-12-31 adds **2** instances, **9**
contracts and **-$279.00** and ranks **23rd of the 29 firing sessions by dollars** — one of the mildest
firings on the page. **The page has now fired on three consecutive sessions** (2026-12-29, 2026-12-30,
2026-12-31) and has been seen on **29** of the **37** sessions with fills; the eight without are 2026-10-21,
2026-10-26, 2026-10-30, 2026-11-12, 2026-11-23, 2026-12-01, 2026-12-03 and 2026-12-28.
(Verified: computed over raw/2026-10-07…raw/2026-12-31)

**This pass still does not reproduce the carried base, and the gap has moved to the contract column alone.**
Running the same mechanical test through 2026-12-28 gives **153** instances, **823** contracts and
**-$45,960.00**, where the 2026-12-28 reading below carried **154**, **868** and **-$45,963.00**. **Dollars now
agree to $3.00 and instances to one, but contracts are 45 apart** — the opposite of the 2026-12-11 reading,
where the dollar column was the one that broke. **Three consecutive readings have disagreed with their
predecessor on the contract base, so the rebuild the 2026-12-28 reading asked for has not happened and no tune
should read a contract trend off this page until it does.** The sessions added since that reading — **6/13/-$732.00**,
**1/5/-$160.00** and **2/9/-$279.00** — are each reproducible on their own day page.
(Verified: computed over raw/2026-10-07…raw/2026-12-31 and raw/2026-10-07…raw/2026-12-28 in the same pass;
the 2026-12-28 and 2026-12-11 readings below)

**Superseded below.** The reading that follows was computed through 2026-12-28.

**Added 2026-12-28, recomputed over every compiled raw day.** Across **57** compiled days the page stands at
**154** instances, **868** contracts and **-$45,963.00**, and it is still **154 of 154 red**: a green dumped
leg has never been recorded. 2026-12-24 adds **8** instances, **42** contracts and **-$1,301.00** and is the
page's **ninth-worst firing session by dollars**; 2026-12-28 adds nothing. **The six-session firing run that
[[days/2026-12-11]] called the longest on record reached seven on 2026-12-24 and ended on 2026-12-28.** The
page has now been seen on **26** of the **34** sessions with fills; the eight without are 2026-10-21,
2026-10-26, 2026-11-12, 2026-11-23, 2026-12-01, 2026-12-03 and 2026-12-28, plus 2026-12-24's absence of a
ninth. (Verified: computed over raw/2026-10-07…raw/2026-12-28)

**This reading is a clean recomputation and it does not reproduce the carried base.** Recomputing the whole
series from the mechanical test gives **146** instances, **826** contracts and **-$44,662.00** through
2026-12-11, where the 2026-12-11 reading carried **155**, **853** and **-$50,984.00**. The gap is **9**
instances and **$6,322.00**, and it predates both new days: every figure above is computed from the raw files
in one pass over all **57** days with no carry. **The 2026-12-11 reading already warned the contract base was
unsettled at ±15; this reading says the instance and dollar columns are unsettled too, and that the carried
series should be rebuilt before the next tune reads a trend off it.**
(Verified: computed over raw/2026-10-07…raw/2026-12-28; the 2026-12-11 and 2026-12-10 readings below)

**Superseded below.** The reading that follows was computed through 2026-12-11.

**Added 2026-12-11, counting 2026-12-11.** The session adds **3** instances over **15** contracts for
**-$460.00**, taking the page to **155** instances and **-$50,984.00** across **47** compiled days, and the
page is still **155 of 155 red**: a green dumped leg has never been recorded. **It is the page's seventh-mildest
firing session by dollars** and its sixth consecutive firing session — 2026-12-04, 12-07, 12-08, 12-09, 12-10
and 12-11 — **the longest unbroken run it records**.
(Verified: computed over raw/2026-10-07…raw/2026-12-11)

**The contract base is still unsettled, and this reading does not adopt the 2026-12-10 correction.**
Recomputing the whole series gives **853** contracts through 2026-12-11 and **838** through 2026-12-10, where
the 2026-12-10 reading carried **823**. The same recomputation reproduces **152** instances and
**-$50,524.00** through 2026-12-10, and **12** instances, **57** contracts and **-$4,570.00** for that session,
exactly. So the disagreement is confined to the cumulative contract tally, it is **15** contracts, and it is
the same **15** that reading moved when it restated the base through 2026-12-09 from **781** to **766** — a
restatement this recomputation does not reproduce, since it returns **781**. **Instances and dollars are
solid at every level; treat the contract base as 853 ± 15 until a third reading settles it.**
(Verified: computed over raw/2026-10-07…raw/2026-12-11)

**Carried-lot split: 17 of the 155, unmoved.** All three new instances closed lots opened in the same session,
so the carried side stays at **17** instances, **91** contracts and **-$7,359.00**, and ladders built and
dumped inside one session go to **138** instances, **762** contracts and **-$43,625.00** — **85.6%** of the
dollars, from **85.4%**. **Five readings and this share has not left a one-point band.**
(Verified: computed over raw/2026-10-07…raw/2026-12-11)

**Seen on 26 of the 32 sessions with fills.** The six with none are unchanged — 2026-10-21, 2026-10-26,
2026-11-12, 2026-11-23, 2026-12-01 and 2026-12-03.
(Verified: computed over raw/2026-10-07…raw/2026-12-11)

**Superseded below.** The reading that follows was computed through 2026-12-10.

**Added 2026-12-10, counting 2026-12-10.** The session adds **12** instances over **57** contracts for
**-$4,570.00**, taking the page to **152** instances, **823** contracts and **-$50,524.00** across **46**
compiled days. **It is the page's fourth-worst session by dollars** — after 2026-12-04's **-$10,878.00**,
2026-12-09's **-$8,230.00** and 2026-12-07's **-$4,595.00** — and the page is still **152 of 152 red**: a green
dumped leg has never been recorded.
(Verified: computed over raw/2026-10-07…raw/2026-12-10)

**Two corrections to the base, both found by recomputing the whole series rather than adding to the running
total.** The contract base through 2026-12-09 is **766**, not the **781** the 2026-12-09 reading carried; every
per-session instance count and dollar figure in that reading reproduces exactly, so the error is in the
cumulative contract tally alone and the page's dollars are unaffected. And the run of consecutive firing
sessions through 2026-12-09 was **four**, not five: counting back from 2026-12-10 the unbroken run is
**five** — 2026-12-04, 2026-12-07, 2026-12-08, 2026-12-09 and 2026-12-10 — because 2026-12-03 recorded none.
(Verified: computed over raw/2026-10-07…raw/2026-12-10)

**Carried-lot split: 17 of the 152.** Instances whose closed lots include a lot carried in from an earlier
session are **17** — **91** contracts, **-$7,359.00** — and ladders built and dumped inside one session are
**135** instances, **732** contracts and **-$43,165.00**. The single-session share is **85.4%** of the
dollars, within a third of a point of the **85.1%** the previous reading recorded across three very different
sessions. **What this page is mostly about has not moved in four readings.**
(Verified: computed over raw/2026-10-07…raw/2026-12-10)

**Seen on 25 of the 31 sessions with fills.** The six with none are unchanged — 2026-10-21, 2026-10-26,
2026-11-12, 2026-11-23, 2026-12-01 and 2026-12-03.
(Verified: computed over raw/2026-10-07…raw/2026-12-10)

**Superseded below.** The reading that follows was computed through 2026-12-09.


**Added 2026-12-09, counting 2026-12-09.** The session adds **19** instances over **120** contracts for
**-$8,230.00**, taking the page to **140** instances, **781** contracts and **-$45,954.00** across **45**
compiled days, from **121**, **661** and **-$37,724.00**. **It is the page's worst single session by instance
count and its second worst by dollars**, after 2026-12-04's **-$10,878.00**, and the page is still **140 of 140
red**: a green dumped leg has never been recorded.
(Verified: computed over raw/2026-10-07…raw/2026-12-09)

**Carried-lot split: 16 of the 140.** Instances whose closed lots include a lot carried in from an earlier
session are **16** — **83** contracts, **-$6,868.00** — and ladders built and dumped inside one session are
**124** instances, **698** contracts and **-$39,086.00**. The single-session figure is **85.1%** of the total,
within a fifth of a point of the **85.3%** the previous reading recorded, so one extreme session has not changed
what this page is mostly about. (Verified: computed over raw/2026-10-07…raw/2026-12-09)

**Seen on 24 of the 30 sessions with fills.** The six with none are unchanged — 2026-10-21, 2026-10-26,
2026-11-12, 2026-11-23, 2026-12-01 and 2026-12-03 — so a fifth consecutive session has fired.
(Verified: computed over raw/2026-10-07…raw/2026-12-09)

**Superseded below.** The reading that follows was computed through 2026-12-08.


**Added 2026-12-08, counting 2026-12-08.** The session adds **5** instances over **30** contracts for
**-$913.00**, taking the page to **121** instances, **661** contracts and **-$37,724.00** across **44** compiled
days, from **116**, **631** and **-$36,811.00**. It is the mildest of the last three sessions by **5.03×**, and
the page is still **121 of 121 red**: a green dumped leg has never been recorded.
(Verified: computed over raw/2026-10-07…raw/2026-12-08)

**Carried-lot instances, counted properly this time: 14 of the 121.** The previous reading reached its
ex-carried figure by subtracting that session's own six instances from the running total, which assumed the
earlier readings held none. Recomputing the split over the whole base, instances whose closed lots include a lot
carried in from an earlier session are **14** — **60** contracts, **-$5,537.00** — and ladders built and dumped
inside one session are **107** instances, **601** contracts and **-$32,187.00**. **The ex-carried figure is
therefore -$32,187.00, not the -$33,451.00 the 2026-12-07 reading carried**, and that reading's **110** and
**615** should be read as **107** and **601**. The conclusion it drew is unaffected: the second figure is the one
that measures what this page is about, and it is **85.3%** of the total.
(Verified: computed over raw/2026-10-07…raw/2026-12-08)

**Seen on 23 of the 29 sessions with fills.** The six with none are unchanged — 2026-10-21, 2026-10-26,
2026-11-12, 2026-11-23, 2026-12-01 and 2026-12-03 — so a fourth consecutive session has fired.
(Verified: computed over raw/2026-10-07…raw/2026-12-08)

**No exit-timing reading this session.** `raw/2026-12-08.json` was written with `sources.bars = missing`, so the
thirty-minute path after each exit that 2026-12-07 could show is not computable, and the five dumps are scored
against their floors only. (Verified: raw/2026-12-08.json, sources.bars = missing)

**Superseded below.** The readings that follow were computed through 2026-12-07.

**Added 2026-12-07, counting 2026-12-07.** The session adds **13** instances over **55** contracts for
**-$4,595.00**, taking the page to **116** instances, **631** contracts and **-$36,811.00** across **43**
compiled days, from **103**, **576** and **-$32,216.00**. It is the second-worst session recorded, behind
2026-12-04 and past 2026-11-13's **-$3,747.00**. (Verified: computed over raw/2026-10-07…raw/2026-12-07)

**The page needs a carried-book exclusion, and this session is the argument for it.** **Six** of the thirteen
instances are lots carried in from a previous session, **16** contracts and **-$3,360.00** — **73.1%** of the
session's dump total — and three of those six are same-day expiries sold at **0.03**–**0.10**, where the
"below every buy in it" test is satisfied by arithmetic no decision could have avoided. Counted that way the
page's cumulative is **-$36,811.00**; counted on ladders built and dumped inside one session it is
**-$33,451.00** over **110** instances and **615** contracts. **The second figure is the one that measures what
the page is about.** Both are carried here because the distinction has never arisen before at this size, and the
earlier readings do not separate them. (Verified: computed over raw/2026-10-07…raw/2026-12-07)

**The exit-timing finding, first available this session.** The page has always measured the fill price against
the ladder's floor and never against what happened next. With bars present, **22** of the session's **31** exits
were followed by the underlying falling over the next thirty minutes and **nine** by it rising, and only **one**
of the **seven** same-session dumps — TSLA 12-09 390C, **-$402.00** — sits in the band the candles fault. Being
under the floor and being early are different failures, and on this session they barely overlap.
(Verified: raw/2026-12-07.json)

**Superseded below.** The readings that follow were computed through 2026-12-04 and count carried lots with the
rest.

**Added 2026-12-04, counting 2026-12-04.** The session adds **10** instances over **93** contracts for
**-$10,878.00** on the dumped legs — **2.90×** the previous worst session (2026-11-13, **-$3,747.00**) and more
instances in one day than any session but 2026-11-02's **16** and 2026-10-22's **10**.
(Verified: computed over raw/2026-12-04.json)

**Full history: 103 instances over 576 contracts, -$32,216.00, and 103 of 103 red.** Seen on **21** of the
**27** sessions with fills; the six with none are unchanged — 2026-10-21, 2026-10-26, 2026-11-12, 2026-11-23,
2026-12-01 and 2026-12-03. **A green dumped leg has still never been recorded.** One session has taken
**33.8%** of everything this page has ever counted.
(Verified: computed over raw/2026-10-07…raw/2026-12-04)

**This recount differs from the carried total by one instance, two contracts and $40.00, and the difference is
not yet located.** Recomputing the page's own test over raw/2026-10-07…raw/2026-12-03 — matched-only P&L, a sell
taking at least half the open position at a premium below the minimum buy premium of the lots it closes — gives
**93** instances, **483** contracts and **-$21,338.00**, where the 2026-12-03 reading carried **92**, **481**
and **-$21,298.00**. The November window reproduces exactly: **30** instances, **-$10,427.00**, distribution
**2**, **1**, **0**, **7**, **7**, **0**, **4**, **2**, **2**, **5**. So this is one borderline fill in October
or early November, not a basis change, and the totals above are the computed ones. Contracts are counted by the
sell fill's quantity; counting only matched contracts gives **561** for the same history. A session with time
for it should find the fill. (Verified: computed over raw/2026-10-07…raw/2026-12-04)

**Every new instance is same-day expiry.** By tenor the full history is **81** same-day, **12** at 1 DTE,
**1** at 2 DTE, **6** at 5 DTE, **2** at 9 DTE and **1** at 56 DTE: **78.6%** of every dump on the page expires
the day it was dumped, up from **76.3%**. (Verified: computed over raw/2026-10-07…raw/2026-12-04)

**Nothing is scored against holding this time.** Bars are missing for 2026-12-04, so there are no settlement
prices and the page's standing shape — the dump as an execution error usually sitting inside a correct decision
to be flat — takes no new evidence. Only the execution side of the worst session on record can be measured.
(Verified: raw/2026-12-04.json, sources.bars = missing)

**Superseded below.** The readings that follow were computed through 2026-12-03.

**Added 2026-12-03, counting 2026-12-02 and 2026-12-03, and the carried cumulative is retired.** The 2026-12-01
reading asked the next session to adopt the recount basis and stop carrying the 2026-11-25-era figures. This
session recomputed the page's test over **every** compiled raw day, not just the November window, and the
recount basis reproduces exactly: over 2026-11-10…2026-11-30 it finds **30** instances, **217** contracts and
**-$10,427.00**, matching the 2026-11-30 recount to the dollar, with the same per-session distribution
**2**, **1**, **0**, **7**, **7**, **0**, **4**, **2**, **2**, **5**.

**The source of the old -$10,949.00 figure is now identified: unmatched sells.** Ten sell fills in the journal
close more contracts than the raw days record buying — nine in October, before `raw/` begins, and two on
2026-11-20 — because the position was opened outside the window. Scoring a dumped leg over only the contracts
whose basis is known gives **-$10,427.00** for the window; counting the unmatched contracts as pure proceeds
gives **-$9,707.00**, a **$720.00** swing concentrated in one fill (NVDA 01-15 190C, **nine** sold at **0.90**
on 2026-11-20 with **one** contract matched). The matched-only basis is the correct one and is used below.
(Verified: computed over raw/2026-10-07…raw/2026-12-03)

**Full history, on the matched-only basis: 92 instances over 481 contracts, -$21,298.00, and 92 of 92 red.**
Seen on **20** of the **26** sessions with fills; **six** sessions produced none — 2026-10-21, 2026-10-26,
2026-11-12, 2026-11-23, 2026-12-01 and 2026-12-03. **A green dumped leg has still never been recorded**, and on
the matched-only basis the three apparent exceptions the previous counting carried disappear: all three were
artifacts of unmatched contracts, not green legs.
(Verified: computed over raw/2026-10-07…raw/2026-12-03)

**2026-12-02 adds four instances, 29 contracts and -$2,129.00, every one same-day expiry.** By tenor the full
history is **71** same-day, **12** at 1 DTE, **1** at 2 DTE, **6** at 5 DTE, **1** at 9 DTE and **1** at
56 DTE: **77.2%** of every dump on the page expires the day it was dumped.
(Verified: computed over raw/2026-10-07…raw/2026-12-03)

**Scored against holding, the four new instances split three to one.** SPXW 7450C's two fills and SPY 739C
settled worthless, so those **25** contracts saved **$2,839.00** by being sold at any price; NVDA 150C settled
**1.83** in the money and its dump cost **$256.00**. That is the page's standing shape again — the dump is an
execution error that usually sits inside a correct decision to be flat — and 2026-12-02 is the clearest case of
it yet, because the session's entire **-$1,571.00** is in these four fills while the decision to be out was
right three times in four. (Verified: raw/2026-12-02.json, bars present)

**Superseded below.** The readings that follow were written against the carried cumulative and its per-session
distribution; where they disagree with the figures above, the figures above are the computed ones.

**Added 2026-12-01, counting 2026-12-01.** No instance, so the cumulative is unmoved at **30** occurrences over
**214** contracts, **-$10,949.00** on the dumped legs, **30 of 30** red. The per-session distribution gains a
**0**: **2**, **1**, **0**, **7**, **8**, **4**, **2**, **2**, **4**, **0**.
(Verified: raw/2026-12-01.json; cumulative carried from the 2026-11-30 reading)

**The 2026-11-20 discrepancy is now resolved, and it is two offsetting errors rather than one.** This session had
the time the 2026-11-27 reading asked for, so the whole window was recounted from `raw/` with the page's own
mechanical test — a sell taking at least half the open position at a premium below the minimum buy premium of the
lots it closes. Over 2026-11-10…2026-11-30 the recount finds **30** instances, the same total the page carries,
but distributed **2**, **1**, **0**, **7**, **7**, **0**, **4**, **2**, **2**, **5** across 2026-11-10,
2026-11-11, 2026-11-12, 2026-11-13, 2026-11-20, 2026-11-23, 2026-11-24, 2026-11-25, 2026-11-27 and 2026-11-30.
Two cells differ from the carried figures and they cancel: **2026-11-20 holds 7, not 8**, confirming the
2026-11-27 recount, and **2026-11-30 holds 5, not 4**. The missing 2026-11-30 instance is SPY 11-30 730C,
**four** contracts sold at **1.95** at 11:39:32 against a **2.10** floor, **-7.1%**, **-$120.00** — a strike the
day page recorded as **+$34.00** overall and never flagged, because its dump sat inside a green strike.
(Verified: computed over raw/2026-11-10…raw/2026-11-30)

On the recount basis the window holds **30** instances over **217** contracts for **-$10,427.00**, against the
carried **214** contracts and **-$10,949.00**: **three** contracts and **$522.00** apart, with the instance count
identical and **30 of 30** still red. The next session to touch this page should adopt the recount figures and
stop carrying the 2026-11-25-era cumulative, since the occurrence count agrees and only the contract and dollar
totals drift. **A green dumped leg has still never been recorded**, across both countings.
(Verified: computed over raw/2026-11-10…raw/2026-11-30)

**Added 2026-11-30, counting 2026-11-30.** The count goes to **30** occurrences over **214** contracts,
**-$10,949.00** on the dumped legs, **30 of 30** red. The four new instances add **34** contracts and
**-$991.00**, and the streak on the leg itself is still unbroken after twenty sessions of looking for a green one.
(Verified: raw/2026-11-30.json; cumulative carried from the 2026-11-27 reading)

**Scored count: 28 of 30 scored, 2 open.** All four new instances were scorable on arrival because the session
has bars, and all four beat holding — the first unanimous pro-dump session since 2026-11-23. The two instances
left open by 2026-11-25 are still open and nothing this session produces can price them.
(Verified: raw/2026-11-30.json, raw/2026-11-25.json sources.bars = missing)

By tenor all four new instances expire the day they were traded, taking the page to **18** same-day, **5** at
1 DTE, **6** at 5 DTE and **1** at 56 DTE. The per-session distribution reads **2**, **1**, **0**, **7**, **8**,
**4**, **2**, **2**, **4**. (Verified: raw/2026-11-30.json)

**The 2026-11-20 discrepancy recorded on 2026-11-27 is still unsettled.** The recount over
2026-11-10…2026-11-27 returned one instance fewer than the carried count, on 2026-11-20. This session adds to
the carried figure as the page's convention requires and does not resolve it; the cumulative above therefore
still inherits that one-instance uncertainty. A session with the time for it should recount the 2026-11-20 block
from `raw/` and restate the cumulative once.
(Verified: carried from the 2026-11-27 reading; not recomputed this session)

**Added 2026-11-27, counting 2026-11-27.** The count goes to **26** occurrences over **180** contracts,
**-$9,958.00** on the dumped legs, **26 of 26** red. The two new instances add **22** contracts and
**-$980.00**, and the streak on the leg itself is still unbroken.
(Verified: raw/2026-11-27.json; cumulative carried from the 2026-11-25 reading)

**The streak on the leg no longer means the dump was wrong.** Both new instances were scorable the same day
because the session has bars, and one beat holding by **+$528.00** while the other gave up **+$1,400.00**. The
2026-11-23 split said same-day dumps beat holding and the error is in the adds; that holds for every same-day
instance scored before this session and fails for one of the two added here. The page should stop stating it as
a rule for same-day strikes and state it as a tendency with a measured exception.
(Verified: raw/2026-11-27.json)

By tenor both new instances expire the day they were traded, taking the page to **14** same-day, **5** at 1 DTE,
**6** at 5 DTE and **1** at 56 DTE. The per-session distribution reads **2**, **1**, **0**, **7**, **8**, **4**,
**2**, **2**. The gaps between last add and dump are **61s** and **283s**; the **61s** is the second fastest
recorded, behind the **45s** of 2026-11-25. (Verified: raw/2026-11-27.json)

**Scored count moves for the first time in three sessions: 24 of 26 scored, 2 open.** The two instances left
open by 2026-11-25 are still open, because scoring them needs the 2026-11-25 close and that session has no bars
file; nothing this session produces can price it. The two added here were scored on arrival.
(Verified: raw/2026-11-27.json, raw/2026-11-25.json sources.bars = missing)

**One discrepancy to settle, recorded rather than silently fixed.** Re-running the mechanical test over
2026-11-10…2026-11-27 returns **25** instances, **179** contracts and **-$9,222.00**, one instance fewer than
the carried count, and the gap is on 2026-11-20: the recount finds **7** there where the carried distribution
records **8**. The cumulative above is the carried figure, as this page's convention has always been. The
2026-11-20 block predates the "at least half the open position" wording, which is the likely cause. A session
with the time for it should recount that block from `raw/` and restate the cumulative once.
(Verified: computed over raw/2026-11-10…raw/2026-11-27 against the carried 2026-11-25 reading)

**Added 2026-11-25, counting 2026-11-25.** The count goes to **24** occurrences over **158** contracts,
**-$8,978.00** on the dumped legs, **24 of 24** red. The two new instances add **16** contracts and
**-$915.00**, and no instance of this shape has yet made money on the leg it closed.
(Verified: raw/2026-11-25.json; cumulative carried from the 2026-11-24 reading)

By tenor the base tilts back to same-day: both new instances expire the day they were traded, taking the page to
**12** same-day, **5** at 1 DTE, **6** at 5 DTE and **1** at 56 DTE. The per-session distribution reads **2**,
**1**, **0**, **7**, **8**, **4**, **2**.

**The speed finding is back, at least for this pair.** The two gaps between last add and dump are **45s** and
**85s**, the two fastest on the page, against the eighteen-instance median of **472** seconds recorded on
2026-11-23. The 2026-11-20 block retired "a ladder is completed and then abandoned inside about three minutes"
because only one of eight landed inside three minutes; both of these do, and two instances do not restore a
finding that eight broke. What holds across all **24** is the shape itself, not its timing.
(Verified: raw/2026-11-25.json; prior median from the 2026-11-23 reading)

**The open instances swapped rather than cleared.** The three left open by 2026-11-24 were bounded this session
from NVDA's own same-day premiums rather than from bars, and all three beat holding to expiry; the two added
today take their place as unscored, because 2026-11-25 has no bars file and both expire that day. **22 of 24
scored, 2 open**, and these two will stay open unless a later run prices the 2026-11-25 close. The page's 2026-11-23 split
therefore stands unchanged: for same-day strikes the dump beats holding and the error is in the adds, while for
strikes with days left on them the sell is an error too — the 2026-11-20 later-dated dumps gave up at least
**8.8×** their realized loss in value that existed one session later. Both new instances are same-day, so they
fall on the first side of that split and neither tests the second.
(Verified: raw/2026-11-25.json; raw/2026-11-20.json via the 2026-11-24 reading)


**Added 2026-11-24, counting 2026-11-24.** The count goes to **22** occurrences over **142** contracts,
**-$8,063.00** on the dumped legs, **22 of 22** red. The four new instances add **18** contracts and
**-$735.00**, and the streak is unbroken: no instance of this shape has ever made money on the leg it closed.

Four in one session is the second-heaviest reading compiled, behind the ten of 2026-11-10 to 2026-11-13, and it
arrived on a session of **88** fills and **+$570.00** of cash — this shape does not need a bad day to appear. The
discount to the floor ranged **-6.4%** to **-20.4%**, against a prior range on this page that the 2026-11-20
block put at **-1.0%** to **-28.9%**, so nothing about the depth is new; the clustering is. All four fell in
**19 minutes**, 09:47:04 to 10:05:54, which is the tightest cluster recorded and the first time four separate
ladders were taken out inside one.

**Three of the four are unscored by design.** Of the 22 occurrences, **19** have been scored against a horizon
and **3** are open pending the 2026-11-25 close. That is the first time this page carries unscored instances, and
it is the direct consequence of 2026-11-23: a verdict without its horizon is not a verdict.
(Verified: raw/2026-11-24.json; cumulative computed over raw/2026-10-07…raw/2026-11-24)

**Added 2026-11-24, counting 2026-11-23.** **No new instance.** The count stays at **18** occurrences over
**124** contracts, **-$7,328.00** on the dumped legs, **18 of 18** red. 2026-11-23 produced one full-position
one-fill exit that cleared its own ladder floor and is therefore not counted.

What this session changes is the scoring, not the count. The 2026-11-20 block below reads "all eight lost on the
leg and all eight beat holding", and that second clause is now wrong for at least two of the eight: measured at
the next session's prices rather than Friday's close, TSLA 11-25 385C gave up **$2,814.00–$5,364.00** and NVDA
11-25 149C at least **$13,767.00**. Against **-$1,888.00** of realized loss on Friday's eight legs, the two
priceable later-expiry dumps alone gave up **at least 8.8×** that figure in value that existed one session
later. The page's conclusion that "the usable rule is about the adds, not the sell" survives for same-day
strikes and does not survive for strikes with days left on them — for those, the sell is the error too.
(Verified: raw/2026-11-20.json, raw/2026-11-23.json)


**Added 2026-11-23, counting 2026-11-20.** **18** occurrences across five sessions, over **124** contracts:
**$18,333.00** of cost against **$11,005.00** of proceeds, **-$7,328.00** on the dumped legs and a **40.0%**
bleed. **18 of 18 lost.** Still no instance has made money on the leg itself. The distribution by session is now
**2**, **1**, **0**, **7**, **8**, and the two heaviest sessions are the last two compiled. By tenor the base has
shifted decisively away from same-day: the eight new instances are **3** same-day, **4** at 5 DTE and **1** at 56
DTE, taking the whole page to **9** same-day, **2** at 1 DTE, **6** at 5 DTE and **1** at 56 DTE. The single
largest instance is still **-$1,925.00** (2026-11-13, 5 DTE); the largest of the new eight is **-$639.00**, and
it is the longest-dated position the page has ever recorded, a **56 DTE** call laddered across three sessions.

The speed finding weakened. The eight new gaps between last add and dump are **78s**, **295s**, **594s**,
**895s**, **903s**, **1,705s**, **3,410s** and one of **76,594s** (the SPY 729C bought the previous session),
against a prior median of **183 seconds**. Only one of the eight landed inside three minutes. The eighteen-instance
median is now **472 seconds**. "A ladder is completed and then abandoned inside about three minutes" held over
four sessions from one week and does not survive the fifth; what survives is that the whole position goes in one
fill, at a price under the floor of its own ladder.

What has changed most is the reading, not the count. Through 2026-11-13 every instance lost on the leg **and**
the session's exits were a mixed bag against settlement. On 2026-11-20 all eight lost on the leg and all eight
beat holding. The leg's loss is therefore not evidence that the sell was the error — it is arithmetic, since a
sell below the ladder floor is a loss by construction. The question the page should be asking is why the ladder
was built downward **124** times into positions that then had to be abandoned.
(Verified: computed over raw/2026-11-10…raw/2026-11-20)

**Through 2026-11-13.** **10** occurrences across the four sessions 2026-11-10 to 2026-11-13, over **91** contracts: **$13,375.00** of
cost against **$7,935.00** of proceeds, **-$5,440.00** on the dumped legs and a **40.7%** bleed. **10 of 10 lost.**
No instance has yet made money.

The distribution by session is **2**, **1**, **0**, **7** — the pattern is not spread evenly; seven of the ten are
2026-11-13, which is also the worst session compiled. By underlying it is NVDA **6**, QQQ **1**, SPXW **1**, META
**1**, SPY **1** and TSLA **0**, and by tenor same-day **6**, 1 DTE **2** and 5 DTE **2** — so it is not a 0DTE
phenomenon, and the single largest instance, **-$1,925.00**, had **five** days to expiry.

The exit comes fast. Nine of the ten fills landed within **15 minutes** of the strike's last add and six within
**3 minutes 30 seconds**: the gaps are **57s**, **102s**, **138s**, **157s**, **167s**, **199s**, **350s**,
**790s**, **883s** and one outlier of **9,360s** (2h 36m, the 2026-11-10 four-contract leg). The median is
**183 seconds**. A ladder is completed and then abandoned inside about three minutes.
(Verified: computed over raw/2026-11-10…raw/2026-11-13)

Four compiled sessions is a short base and three of them come from one week, so the size of the effect is not
settled. What is unusual is that there is no counterexample at all yet: across every one of the ten the leg lost,
and on the two sessions where the same strike was also exited another way — NVDA 172.5C on 2026-11-10 and SPXW
7635C on 2026-11-11 — the other way made money.

## What to do about it
Proposals only, for the Friday tune; Ty decides.

1. **Measure it, as its own line, from here on.** The test is already mechanical: a sell fill taking ≥50% of the
   open position below the minimum buy price of the lots it closes. Record occurrences, contracts and leg P&L per
   session. With **10 of 10** red it is the strongest single-session-shape reading in the wiki and the cheapest to
   keep. (Verified: computed over raw/2026-11-10…raw/2026-11-13)
2. **Split the exit from the ladder before judging the ladder.** [[setups/zero-dte-scalp]] has penalised add-down
   since 2026-10-07 and has never found it losing on a completed round trip. 2026-11-10 and 2026-11-11 each show
   the same strike making money on a non-dumped cycle in the same hour. The evidence points at the exit, not the
   averaging-down. (Verified: raw/2026-11-10.json, raw/2026-11-11.json)
3. **The obvious rule — do not sell the whole position below the cheapest contract in it — is not yet testable as
   a rule.** It says what not to do and nothing about what to do instead, and the post-exit windows disagree with
   each other: on 2026-11-11 the SPX proxy rose **22.00** points after the dump, so holding would have helped,
   while 2026-11-13's META dump was wrong against settlement but its own ten candles rose only **6.89**. Measure
   first. (Verified: raw/2026-11-11.json, raw/2026-11-13.json)
4. **Check whether the trigger is time or price.** The median gap between last add and dump is **183 seconds**,
   which is short enough that the exit looks like a reaction to the add rather than to a level. The number worth
   recording is the underlying's move between the last add and the dump, which `raw/` does not currently hold for
   entries — only `after` paths for exits. That is a collector change, not a trading one.
   (Verified: computed over raw/2026-11-10…raw/2026-11-13; raw/schema.json)
