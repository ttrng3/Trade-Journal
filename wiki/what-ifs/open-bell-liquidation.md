# Open-bell liquidation

Closing a whole carried book into the first minutes of a gap-up session, before the opening move has finished
setting its range. The exit is right in direction — the gap is the reason the position is worth anything — and the
question is only what the same contracts fetched a few minutes later. It is distinct from
[[what-ifs/exit-before-the-close]], which needs a settlement price and so covers same-day strikes only; these
positions have days left and no settlement to score against.

The test uses only prices actually filled that morning: each strike's proceeds against what the same contracts
would have returned at that strike's own best fill of the session.

## Evidence

- **2026-12-31: the whole carried book went out in the first 26 seconds, and on both strikes the open-bell
  price was the best price the session offered.** **This was not a gap-up — TSLA opened 387.44 against a 387.41
  close, +0.03 — so, as on 2026-12-10, it is recorded rather than scored as the page's named pattern; the
  proceeds test below still applies.** **Three carried contracts**
  — **two TSLA 12-31 390C** and **one TSLA 01-04 395C** — left at **2.27** and **2.51** (09:30:12–09:30:13) and
  at **3.85** (09:30:26), for **$863.00**. **Scored the page's way, on each strike's own best fill of the
  session: 2.51 is the higher of the 390C's only two sells, and 3.85 is the highest of the six the 395C took
  all day** — the next best that strike managed was **3.30** at **11:44:40**, **0.55 lower.** **The
  liquidation therefore gave up nothing measurable by fills on either strike.**
  **Only the 395C is scorable by this page's rule — it had days left and no settlement.** **The 390C expired
  that afternoon and belongs to [[what-ifs/exit-before-the-close]]**, which scores it against a settlement of
  **$0.00**. **One qualifier, recorded so the page does not overclaim: TSLA's session high of 393.19 at 15:35
  put 3.19 of intrinsic in the 390C, $160.00 more than the open bell took on two contracts — but no contract
  traded there and the strike has no fill after 09:30:13, so it is a bars figure and outside the test.**
  (Verified: raw/2026-12-31.json; TSLA 2026-12-31 bars, session high 393.19 at 15:35, 15:59 close 389.78; net
  open contracts at the 2026-12-30 close computed over data/fills/2026-12.json)
- **2026-12-10: the carried book did go out into the open bell — all eight contracts before 09:42 — but the
  session was not a gap-up, so it is recorded and not scored.** Both carried strikes left early: NVDA 12-11
  140C's four went inside a single eight-contract fill at **0.40** at 09:35:06, and TSLA 12-11 365C's four at
  **2.27**, **2.27**, **2.28** and **2.33** 09:40:43–09:41:04. **The precondition fails on direction**: SPY
  opened near its prior close of **724.64** and fell to **703.42**, and NVDA came in under its **132.91**
  close. Only TSLA gapped up, from **349.02** to the **356.47** it traded at the first carried exit.
  (Verified: raw/2026-12-09.json, raw/2026-12-10.json)

  **The measure that does resolve returns $109.00 on $1,075.00 — 10.1%, five times the worst rate the page had
  recorded.** Against each strike's own best fill of the session, the carried eight would have returned
  **$1,184.00**. All of the shortfall is TSLA: its four left at an average **2.29** while the same strike
  filled at **2.56** at 09:46:23, five minutes later — **$109.00** given up. NVDA gave up **$0.00**, for the
  blunt reason that its single fill of the morning was the only price it traded. The two previous resolving
  readings were **1.9%** and **1.0%**. (Verified: computed over raw/2026-12-10.json)

  **Five consecutive recorded-but-unscored sessions, and this one fails the precondition for a new reason.**
  2026-11-24 and 2026-12-07 were excluded for no spread between fills, 2026-12-08 for that and missing bars,
  2026-12-09 because the book was not liquidated into the open at all — and this session liquidated it on time,
  with bars present and a spread to measure, into a market that was **falling**. **The page has now been
  unable to score a session since 2026-12-01 for four different reasons, which is the strongest argument yet
  that the gap-up condition is too narrow to be worth a page.**
  (Verified: computed over raw/2026-11-24.json, raw/2026-12-07.json, raw/2026-12-08.json, raw/2026-12-09.json,
  raw/2026-12-10.json)

- **2026-12-09: the carried book was not liquidated into the open, so the pattern this page tracks did not
  occur — and that is the finding.** The session had **17** carried contracts across **five** strikes to sell
  and bars were present, the first time both conditions have held since the page was written. Only **two**
  strikes and **five** contracts left before 09:45 (NVDA 12-11 135C at 09:36:27 and 09:38:53, NVDA 12-18 140C
  at 09:44:26); the rest went at 10:03:56, 10:43:01 and 14:17:37, the last **four hours thirty-four minutes**
  after the bell. **There is no open-bell liquidation to score.**
  (Verified: computed over raw/2026-12-09.json)

  **What the spread measure does say, on a book sold across the session instead of into the open: $65.00 given
  up on $3,461.00, 1.9%.** Against each strike's own best fill of the session, AMD 12-11 460C gave up
  **$45.00** (sold **4.20** at 10:03:56 against a **4.65** best fill) and NVDA 12-11 135C **$20.00** (**4.10**
  and **4.00** against a **4.10** best); the other three strikes left in one fill apiece, so their best fill
  *is* the liquidation fill and their spread is **$0.00**. The book still returned **93.9%** of basis, the best
  figure the journal records. See [[mistakes/overnight-0-1-dte]].
  (Verified: computed over raw/2026-12-09.json)

  **The under-$50.00 streak the page noticed has ended, at $65.00, and the reading it supported is stronger for
  it.** Across 2026-11-24, 2026-12-07, 2026-12-08 and now 2026-12-09 the carried books gave up **$41.00**,
  **$20.00**, **$40.00** and **$65.00** against their own best fills — on **one**, **18**, **24** and **17**
  contracts. **Four liquidations, none of which cost more than $65.00, on 60 contracts in total.** Holding the
  book longer is where this journal loses money (**-$225.00** on this one before any exit was timed, and
  **-$543.20** on the last); when exactly the contracts leave has never cost more than a rounding error.
  (Verified: computed over raw/2026-11-24.json, raw/2026-12-07.json, raw/2026-12-08.json, raw/2026-12-09.json)

- **2026-12-08: a second whole carried book liquidated into the open, recorded here and again not scorable —
  but this time the measure that does resolve says the exit was close to optimal.** **Sixteen** of the **24**
  contracts carried out of 2026-12-07 — **$4,338.00** of basis across **eight** strikes — were sold between
  09:34:04 and 09:49:06, and the remaining eight by 12:11:23, for **$3,794.80** in all. Against each strike's
  own best fill of the session the book gave up **$40.00**, **1.0%**.
  (Verified: computed over raw/2026-12-08.json)

  **Why it is not scored: the same two reasons as 2026-12-07, and the first is now a pattern.** `raw/2026-12-08.json`
  carries `sources.bars = missing`, so whether the session gapped at all cannot be computed from the journal and
  the page's gap-up precondition cannot be checked. And **four** of the **eight** carried strikes left in a
  single fill — NVDA 12-11 140C, NVDA 12-18 148C, TSLA 12-09 380C and TSLA 12-11 400C — so their best fill *is*
  the liquidation fill and their spread is **$0.00** by construction. **Two of the last two liquidation
  sessions have been unscorable for want of bars, which is a collector problem rather than a test problem.**
  (Verified: raw/2026-12-08.json, sources.bars = missing)

  **What the resolved part says, for the record.** The **$40.00** sits in four strikes: NVDA 12-11 135C
  **$20.00** on one contract (sold at **2.95** at 12:11:23 against a **3.15** best fill at 12:42:01), SPY 12-11
  735C **$12.00** on three, SPY 12-10 730C **$4.00** on two and SPY 12-11 740C **$4.00** on three. **The widest
  of these is the one contract held longest, not the ones sold first** — the opposite of the shape this page was
  built to catch, where the cost is in selling too early. On the fills available, the open-bell exits were the
  session's best prices for those strikes. (Verified: computed over raw/2026-12-08.json)

  **The boundary 2026-12-07 drew holds, and the cost again sits in the hold rather than the exit.**
  [[mistakes/overnight-0-1-dte]] scores this book at **-$543.20** — **15.1%** of basis against that session's
  **75.5%** — so the same behaviour produced a seventh of the loss on a later-dated book. See
  [[days/2026-12-08]]. (Verified: raw/2026-12-07.json, raw/2026-12-08.json)

- **2026-12-07: a whole carried book liquidated into the first four minutes, recorded here and not scorable by
  this page's test.** **Sixteen** of the **18** contracts carried out of 2026-12-04 — **$4,749.00** of basis —
  were sold between 09:30:55 and 09:34:13 for **$674.00**, and the last **two** at 10:56–10:57 for **$490.00**.
  It is by far
  the largest open-bell liquidation the journal holds, and **three** reasons keep it out of the measure:
  (Verified: raw/2026-12-04.json, raw/2026-12-07.json)

  **One: the session did not gap the position into profit, and whether it gapped at all cannot be computed.**
  This page measures gap-up mornings where the exit is right in direction and only the price is in question.
  Here the book was deeply underwater — SPY 12-08 735C went out **63.1%** below the floor of its own lots — and
  the overnight move cannot be quantified from the journal, because `raw/2026-12-04.json` was written with
  `sources.bars = missing` and carries no closing price to compare against the 12-07 open.
  (Verified: raw/2026-12-04.json, sources.bars = missing)

  **Two: there is no spread to measure.** The test compares each strike's proceeds against what the same
  contracts would have fetched at that strike's own best fill of the session. Four of the five carried strikes
  were closed in a single fill, or in two fills at the same price, so their best fill *is* the liquidation fill
  and the difference is **$0.00**. Across all five the measure returns **$1,164.00** against **$1,184.00** —
  **$20.00**, **1.7%** — and **all $20.00 of it is NVDA 12-18 148C**, whose three sells ran **2.40**, **2.50**
  and **2.55**. A measure that resolves to one strike and twenty dollars is not a reading.
  (Verified: computed over raw/2026-12-07.json)

  **Three: three of the five strikes expired that day, far out of the money.** AMD 12-07 470C, TSLA 12-07 415C
  and NVDA 12-07 139C were sold at **0.04**, **0.03** and **0.10** with their underlyings **45.39**, **52.58**
  and **10.58** below the strikes. There was no better price available later in the session or at any other
  moment; the question this page asks does not apply to them.
  (Verified: raw/2026-12-07.json)

  **What the session does contribute is a boundary for the page.** Every reading here so far has come from a
  gap-up morning where holding a few minutes longer was a live option. This one shows the same behaviour — the
  entire book out at the first opportunity — in a session where it was very nearly the only option, and the
  cost sits in the overnight hold rather than in the exit. The decision belongs to
  [[mistakes/overnight-0-1-dte]], which scores it at **-$3,585.00**. See [[days/2026-12-07]].
  (Verified: raw/2026-12-07.json)

- **2026-12-01: the page's second scorable session, and the spread is a seventh of the first one's.** NVDA gapped
  **+4.585** overnight, from a **152.45** close to a **157.035** open, and the whole carried book — **six** NVDA
  01-15 190C contracts, **$1,243.00** of basis — was sold in **five** fills 09:31:39–10:48:46 at **2.62**,
  **2.60**, **2.80**, **2.82** and **2.51** (×2) for **$1,586.00**. At the strike's own best fill of the session,
  **2.82**, the six would have returned **$1,692.00**: **$106.00** more, **6.3%**.
  **The best fill landed in the same minute as the underlying's session high.** NVDA printed **159.98** at 09:58
  and the **2.82** went at 09:58:31, so on this session the exit found the top rather than missing it. The cost
  sits entirely in the last **two** contracts, sold at **2.51** at 10:48:46 after the high was given back. The
  widest-to-narrowest fill range is **1.12×**, against **1.85×** and **1.41×** on 2026-11-23 — a far tighter
  morning. See [[days/2026-12-01]] and [[setups/later-expiry-swing]].
  (Verified: raw/2026-12-01.json, bars present)

- **2026-11-24: the carried book was one contract, and the measure cannot be taken.** AAPL 12-04 360C, carried
  out of 2026-11-23 at **1.95**, was sold at **09:38:16** at **2.35** for a **+$40.00** carry leg. One contract in
  one fill has no first-fill-versus-best-fill spread, and the session did not gap: AAPL opened into **350.33** at
  09:39 against a **354.19** close. The two contracts of the same strike bought that morning went out at **2.45**
  and **2.76** by 09:39:15, so the carried contract was sold at the lowest of the three prints its own strike
  traded that minute — **$0.41** below the best, **$41.00** on one contract. Too small to score, recorded so the
  session is not missing from the series. (Verified: raw/2026-11-24.json, raw/2026-11-23.json)
- **2026-11-23: 18 contracts in 22 minutes, and 19.8% of the proceeds left on the table at the day's own
  prices.** Five strikes carried out of 2026-11-20 were sold between **09:30:00** and **09:51:50** for
  **$18,111.00**. Priced at each strike's best fill that morning the same **18** contracts return
  **$21,706.00** — a difference of **$3,595.00**, against a realized gain of **+$14,931.00**. Per strike: TSLA
  12-04 400C **$770.00**, NVDA 11-25 145C **$1,300.00**, SPY 11-25 725C **$580.00**, NVDA 01-15 175C **$520.00**
  and TSLA 11-25 385C **$425.00**. See [[days/2026-11-23]].
  (Verified: raw/2026-11-23.json)
- **2026-11-23: the dispersion inside a single strike reached 1.85× in eight minutes.** TSLA 12-04 400C sold at
  **5.75** at 09:30:00 and at **10.65** at 09:37:51, **+85.2%**; TSLA 11-25 385C at **5.70** then **9.95**,
  **+74.6%**. The other three ran the other way: NVDA 11-25 145C **22.50 → 16.00** (**-28.9%**), NVDA 01-15 175C
  **8.50 → 6.05** (**-28.8%**) and SPY 11-25 725C **7.64 → 4.81** (**-37.0%**), each a later fill at a worse
  price. Waiting was not reliably better — it was reliably *different*, by up to 85% on the same contract inside
  one eight-minute window. (Verified: raw/2026-11-23.json)
- **2026-11-23: the underlyings kept going after every exit, which is why the up-dispersion is not luck.** NVDA
  was **162.30** at the 09:30:02 fill and **159.54** at 09:34:05, then made **169.56** by 10:00 and **170.72** by
  10:21, closing **165.19** — above every exit level. TSLA was **382.04** at the first fill and reached
  **390.28**, closing **385.88**. SPY was **721.42**, dipped to **717.51** at the 09:35:19 fill and closed
  **722.42**. Three of the five strikes were sold, in part, into the morning's low rather than its range.
  (Verified: raw/2026-11-23.json)

## Count so far

**Added 2026-12-10.** Still **two** scorable sessions. 2026-12-10 liquidated its whole carried book — **eight**
contracts across **two** strikes, all before 09:42 — with bars present and a measurable spread, and is recorded
above but **not scored**: the session fell rather than gapped up, so the precondition the page is built on did
not apply. The measure that does resolve returns **$109.00** on **$1,075.00** (**10.1%**) across two strikes,
**the worst rate the resolving measure has produced**, against **1.9%** and **1.0%**. The scored measure
therefore stands unchanged at **6** strikes, **24** contracts, **20** fills, **$19,697.00** against
**$23,398.00**, **$3,701.00** and **15.8%**.
(Verified: raw/2026-12-10.json; cumulative with the 2026-12-09 reading)

**Five consecutive sessions recorded and none scorable, for four different reasons, and the page should be
retired or rewritten at the Friday tune.** The previous reading asked whether the page was measuring something
that no longer happens or measuring it wrongly. This session answers it: **the behaviour happened, on time,
with everything needed to measure it — and the page still could not score it, because it also requires the
market to have gapped up.** The resolving measure works on every session with a carried book and a spread; the
gap-up condition is what keeps failing. **The recommendation is to drop the gap-up precondition and score the
give-up against each strike's own best fill on any session that liquidates a carried book early** — which would
have scored this session — one of the last five — instead of none. Proposal only; Ty decides.
(Verified: computed over raw/2026-11-24.json, raw/2026-12-07.json, raw/2026-12-08.json, raw/2026-12-09.json,
raw/2026-12-10.json)

**Superseded below.** The reading that follows was computed through 2026-12-09.


**Added 2026-12-09.** Still **two** scorable sessions. 2026-12-09 had a carried book, had bars, and **did not
liquidate it into the open**: two of five strikes and five of 17 contracts left before 09:45 and the last went
at 14:17:37, so the session is recorded above and **not scored** — the gap-up precondition the page is about
never applied. Three of the five strikes left in a single fill apiece. The measure that does resolve returns
**$65.00** on **$3,461.00** (**1.9%**) across two strikes. The measure therefore stands unchanged at **6**
strikes, **24** contracts, **20** fills, **$19,697.00** against **$23,398.00**, **$3,701.00** and **15.8%**.
(Verified: raw/2026-12-09.json; cumulative with the 2026-12-01 reading)

**Four consecutive recorded-but-unscored sessions, and the page should now say what that means.** 2026-11-24
and 2026-12-07 were excluded for having no spread between fills; 2026-12-08 for that and for missing bars;
2026-12-09 for the plainest reason of all — **the behaviour stopped**. A page that has gone four sessions
without being able to score anything is either measuring something that no longer happens or measuring it
wrongly, and the Friday tune should decide which. The bars limit named in the previous reading is fixed: this
session had them. (Verified: computed over raw/2026-11-24.json, raw/2026-12-07.json, raw/2026-12-08.json,
raw/2026-12-09.json)

**Superseded below.** The reading that follows was computed through 2026-12-08.


**Added 2026-12-08.** Still **two** scorable sessions. 2026-12-08 liquidated **24** carried contracts across
**eight** strikes, **16** of them before 10:00, and is recorded above but **not scored**: bars are missing so the
gap-up precondition cannot be checked, and four of the eight strikes left in a single fill. The measure that does
resolve returns **$40.00** on **$3,794.80** (**1.0%**) across four strikes. The measure therefore stands
unchanged at **6** strikes, **24** contracts, **20** fills, **$19,697.00** against **$23,398.00**, **$3,701.00**
and **15.8%**. (Verified: raw/2026-12-08.json; cumulative with the 2026-12-01 reading)

**Three consecutive recorded-but-unscored sessions, and the reasons have shifted.** 2026-11-24 and 2026-12-07
were excluded for having no spread between fills; 2026-12-08 is excluded for that **and** for missing bars. The
page's stated limit — that the test can only see books sold in pieces — now has a second limit beside it: **it
can only see sessions whose bars reached Drive.** Both belong in the Friday tune, and the second is fixable by
the collector rather than by the test. (Verified: computed over raw/2026-11-23.json, raw/2026-11-24.json,
raw/2026-12-01.json, raw/2026-12-07.json, raw/2026-12-08.json)

**What the three unscored sessions say taken together, as a weaker reading than the measure.** Across
2026-11-24, 2026-12-07 and 2026-12-08 the carried books returned **$41.00**, **$20.00** and **$40.00** less than
their own best fills of the session — on **one**, **18** and **24** contracts. **On every liquidation this page
has recorded but could not score, the money left on the table was under $50.00.** That is not the measure and it does not answer the gap question, but
it is the opposite of what the page was worried about, and it should be said plainly rather than left out
because the test could not run. (Verified: computed over raw/2026-11-24.json, raw/2026-12-07.json,
raw/2026-12-08.json)

**Superseded below.** The reading that follows was written through 2026-12-07.

**Added 2026-12-07.** Still **two** scorable sessions. 2026-12-07 liquidated **18** carried contracts across
**five** strikes into the first four minutes and is recorded above but **not scored**: the session was not a
gap-up, four of the five strikes left in a single fill so there is no spread to measure, and the measure that
does resolve returns **$20.00** on **$1,184.00** (**1.7%**), all of it in one strike. The measure therefore
stands unchanged at **6** strikes, **24** contracts, **20** fills, **$19,697.00** against **$23,398.00**,
**$3,701.00** and **15.8%**, and proposal 1 below still needs more gap sessions.
(Verified: raw/2026-12-07.json; cumulative with the 2026-12-01 reading)

**The page now has a stated exclusion, which it did not before.** Both sessions it has recorded without scoring
(2026-11-24, 2026-12-07) were excluded for the same reason — no spread between fills — and the second was
excluded despite being the biggest liquidation in the journal. **The test as written can only see
books that were sold in pieces.** A book sold in one fill produces no measurement at all, which means the page
systematically cannot score the behaviour it is most worried about. Recorded here as a limit of the test, for
the Friday tune. (Verified: computed over raw/2026-11-23.json, raw/2026-11-24.json, raw/2026-12-01.json,
raw/2026-12-07.json)

**Superseded below.** The reading that follows was written through 2026-12-01.

**Added 2026-12-01, counting 2026-12-01.** **Two** scorable sessions now. The measure goes to **6** strikes,
**24** contracts, **20** fills, proceeds **$19,697.00** against **$23,398.00** at each strike's own best fill, a
difference of **$3,701.00**, **15.8%** — down from **19.8%** on one session. The new session contributes
**1** strike, **6** contracts, **5** fills, **$1,586.00** against **$1,692.00**, **6.3%**.
(Verified: raw/2026-12-01.json; cumulative with the 2026-11-23 reading)

**The magnitude finding weakens on its second session.** The first session's fill ranges were at least **1.40×**
on all five strikes; this one's single strike ran **1.12×**, and its shortfall is **6.3%** against that session's
**19.8%**. Two sessions is not a series, but the one number the page claimed to have — a magnitude of roughly a
fifth — does not survive the second observation unchanged, and the sessions differ in a way worth recording: the
2026-11-23 book was liquidated inside twenty minutes, this one over **77** minutes, with the best price taken at
minute **27**. Proposal 1 below still needs more gap sessions, and should now be read as needing them to
establish whether the spread is large at all. (Verified: computed over raw/2026-11-23.json, raw/2026-12-01.json)

**Added 2026-11-24.** Still **one** scorable session. 2026-11-24 carried **1** contract into the session and is
recorded above but not scored: a single fill has no spread to measure, and the session did not gap. The
measure therefore stands unchanged at **5** strikes, **18** contracts, **15** fills, **$3,595.00** and **19.8%**,
and proposal 1 below still needs three or four more gap sessions. (Verified: raw/2026-11-24.json)
One session, **5** strikes, **18** contracts, **15** fills. Proceeds **$18,111.00**; at each strike's best fill of
the morning **$21,706.00**; difference **$3,595.00**, **19.8%**. **2** of the 5 strikes improved after their first
fill and **3** got worse, so the page has no directional finding yet — what it has is a magnitude: the price range
a single carried contract traded through in the first twenty minutes of a gap-up session was **1.85×** at the
widest and **1.41×** at the narrowest, on all five strikes at least **1.40×**.
(Verified: computed over raw/2026-11-23.json)

## What to do about it
Proposals only; Ty decides.

1. **Record the first-fill-versus-best-fill spread on every carried book from here on.** One session cannot say
   whether selling the open is costly or merely noisy, and the measure is cheap: it needs only the fills already
   in the raw day. Three or four gap sessions will settle it.
2. **If the spread persists, the lever is scaling the exit, not delaying it.** On 2026-11-23 the strikes sold in
   several fills across the twenty minutes captured both tails; a single fill captures one. SPY 11-20 720C on
   2026-11-20 is the same observation from a losing session — the only strike sold piecemeal was the only clear
   winner. See [[setups/zero-dte-scalp]].
3. **Do not read this page as an argument for holding longer.** It measures minutes inside one session. The
   overnight question is [[setups/later-expiry-swing]], where the same book's record is **+$12,947.83** over
   **112** contracts with **$14,931.00** of that from this one session.
