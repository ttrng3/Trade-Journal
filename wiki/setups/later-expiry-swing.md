# Later-expiry swing

A manual option position opened with days rather than hours left on it, carried through at least one overnight and
closed on a later session. It is the opposite trade to [[setups/zero-dte-scalp]]: the position is allowed to be wrong
for a while, so the result turns on the move rather than on entry timing within one session.

## Evidence



- **2026-12-31: one later-dated strike, +$689.00, and 72.3% of the session from the page's side of the book.**
  **TSLA 01-04 395C** was the only strike traded with time left on it. **The contract carried in from 2026-12-29
  left at 3.85 at 09:30:26 — the strike's best print of the day** — then **one** was bought at **2.30**
  (09:44:02) and sold at **2.69** (09:51:28), and **four** were laddered **2.20**, **2.05**, **1.91**, **1.80**
  (10:25:58–11:21:34) and taken off **one at a time** at **2.37**, **2.32**, **2.62** and **3.30**
  (11:38:30–11:44:40). **Every sell cleared the 1.80 floor and nothing left in a single fill, so
  [[mistakes/dump-below-the-ladder]] does not fire on it** — the contrast with the SPY 0DTE beside it, which
  fired twice, is the session's clearest.
  **Its whole life, 2026-12-29 to 2026-12-31, is +$480.00 on fourteen fills across three sessions.** **None of
  it was intrinsic: TSLA's session high of 393.19 never came within 1.81 of the 395 strike, and the strike had
  one session left (2027-01-04) when Ty went flat**, so **the swing was paid entirely by premium and was closed
  before the page's usual risk — the last overnight — could apply.** **This is the second consecutive session in
  which the later-dated side carried the result** (12-30 split **-$160.00** against **+$462.00**), **but the two
  sessions before it do not extend the run: 12-28 traded no later-dated strike at all and 12-29 lost on both
  sides, -$489.00 and -$473.00.** (Verified: raw/2026-12-31.json; TSLA 2026-12-31 bars, session high 393.19;
  computed over raw/2026-12-28.json…raw/2026-12-31.json)
- **2026-12-30: the swings carried the session, and one of them is still open.** Three later-dated strikes
  traded and all three are green: **TSLA 12-31 390C +$324.00** over nine buys and eight sells, **TSLA 12-31
  387.5C +$87.00** on one contract held **16 minutes 52 seconds**, and **TSLA 01-04 395C +$51.00** on one held
  **4 hours 45 minutes** — **the longest hold of the session.** **Against them the one same-day strike lost
  -$160.00**, so the later expiries are the whole of the session's **+$302.00** of net cash. **The page's own
  premise is tested cleanly here**: the 390C was allowed to be wrong, laddered down twice, and sold above its
  ladder both times, finishing at the session's best and last print of **2.58**. **Two contracts of the 390C
  stay open into expiry week and the 2026-12-29 395C contract at 2.60 stays open with five sessions left** —
  the first is 1 DTE and belongs to [[mistakes/overnight-0-1-dte]]; the second is this page's trade still
  running. (Verified: raw/2026-12-30.json; TSLA 15:59 close 387.41; net open contracts computed over
  data/fills/2026-12.json)

- **2026-12-29: one later-dated strike opened and carried, and a second 1-DTE call alongside it — the first
  overnight the book has taken since 2026-12-11.** **TSLA 01-04 395C** was bought once at **2.60** (11:36:26),
  six days to expiry, and not sold; **TSLA 12-31 390C** was bought at **2.35** (12:09:10) and not sold. **TSLA
  closed 384.08**, leaving them **10.92** and **5.92** out of the money on **$495.00** of cost. The one
  later-dated strike that *was* closed, TSLA 12-30 387.5C, made **+$8.00** on two contracts. **The page's
  later-dated book is 76 strikes, 72.4% green and +$5,039.00 across every compiled day — the only side of the
  journal that is ahead — but this entry is unresolved and both carried strikes are out of the money going into
  2026-12-30.** See [[mistakes/overnight-0-1-dte]]. (Verified: raw/2026-12-29.json; TSLA 15:59 close 384.08;
  computed over raw/2026-10-07…raw/2026-12-29)

- **2026-12-11: one later-dated strike, four contracts, green, +$102.00 — the session's only green strike, and
  the same strike that was the only green one a session earlier.** TSLA 12-18 380C was bought **four** times
  09:40:35–10:19:00 at **1.47**, **1.27**, **1.23** and **1.23** and sold at **1.34** at 10:27:08 and **1.49**,
  **1.61** and **1.78** 13:36:25–13:42:40 — **every sell above every buy**, peak depth **four**, seven days to
  expiry. **It is now green on two consecutive sessions for +$282.00 over six contracts**, after **+$180.00**
  on 2026-12-10. (Verified: raw/2026-12-11.json, raw/2026-12-10.json)

  **This is the cleanest demonstration the page has of its own thesis, because the session held nothing else.**
  The same book, the same underlying and the same direction produced **-$461.00** on three same-day strikes and
  **+$102.00** on this one. **The three best fills of the session are this strike's last three, and they came
  after a 189-minute pause that no same-day position could have survived** — the 0DTE strikes were all closed
  by 10:23:00. See [[setups/zero-dte-scalp]]. (Verified: computed over raw/2026-12-11.json)
- **2026-12-10: six later-dated strikes, 23 contracts, one green, -$613.00 — the side's second-worst session
  ever, after 2026-11-13's -$1,925.00, and it still lost a fifth of what the same-day book did.** The green one is TSLA 12-18 380C,
  **+$180.00**: two contracts at **2.65** and **2.55** 09:30:00–09:31:42, both out at **3.50** at 09:48:23,
  eight days to expiry and eighteen minutes held — **the session's first trade and its best per-contract
  result**. The five red are NVDA 12-18 145C (**-$227.00**), SPY 12-11 724C (**-$158.00**), NVDA 12-11 130C
  (**-$150.00**), NVDA 12-11 135C (**-$225.00**) and SPY 12-11 730C (**-$33.00**).
  (Verified: computed over raw/2026-12-10.json)

  **Five of the six were dumped, which is what separates this session from the side's usual shape.** Every
  strike except TSLA 12-18 380C ended in a single fill below its own cheapest lot, four of them inside 32
  seconds at 10:06:12–10:10:28. **The later-dated book was traded like the same-day one** — laddered down and
  abandoned within the hour — rather than carried, and the one strike that was held to a target is the one that
  made money. See [[mistakes/dump-below-the-ladder]]. (Verified: computed over raw/2026-12-10.json)

  **A later-dated strike reached six deep for the first time in three sessions.** NVDA 12-11 135C was built
  **six** times 09:37:42–09:49:46 from **1.45** to **1.10**, sold one at **1.51** and dumped the other five at
  **0.80**. The later-dated deep band had been frozen at **19** strikes since 2026-12-07.
  See [[mistakes/deep-ladder]]. (Verified: raw/2026-12-10.json)

- **2026-12-09: five later-dated strikes closed for -$37.00, and the side held flat through the journal's
  second-worst session.** **22** contracts, **two** green: SPY 12-11 730C **+$902.00**, AAPL 12-11 352.5C
  **+$35.00**, TSLA 12-11 375C **-$234.00**, TSLA 12-18 390C **-$360.00**, SPY 12-10 730C **-$380.00**. The
  session realized **-$4,238.00** overall, so **this side of the book accounts for 0.9% of the loss while
  holding 18.3% of the contracts**. (Verified: computed over raw/2026-12-09.json)

  **SPY 12-11 730C is the best later-dated strike the page records on a per-contract basis, and the latest
  position the journal has opened.** **Five** contracts bought 15:16:21–15:22:02 at **1.39**, **1.42**,
  **1.37**, **1.29** and **1.01** and all five sold at **3.10** at 16:00:34 — **+$902.00**, **+$180.40** a
  contract, the whole round trip inside **forty-four minutes** in the last hour of the session. Peak depth
  **five**. Against it, the two TSLA strikes and SPY 12-10 730C were all dumped below their own floors in the
  14:10–14:18 cluster. See [[mistakes/dump-below-the-ladder]]. (Verified: raw/2026-12-09.json)

  **Carry legs: two opened, five closed, and the best closed carry the page records.** The five events against
  2026-12-09 — **17** contracts, **$3,686.00** — all closed for **-$225.00**, **93.9%** of basis returned,
  against **87.5%** on the 2026-12-08 book and **24.5%** on 2026-12-07's. **Two** events and **eight**
  contracts (**$1,337.00**) now stand against the next session: NVDA 12-11 140C **four** and TSLA 12-11 365C
  **four**, both two days out, and the book holds nothing dated beyond 2026-12-11.
  (Verified: raw/2026-12-09.json; see [[mistakes/overnight-0-1-dte]])

- **2026-12-08: three strikes closed for +$384.00, and the side's best session since 2026-12-03.** AAPL 12-09
  350C **five** contracts bought 09:30:41–09:31:02 at **2.35** down to **1.97** and sold 09:32:20–09:34:50 at
  **2.60**, **2.72**, **2.81**, **2.94** and **3.60** for **+$396.00** — the best strike of the session, closed
  **three minutes forty-eight seconds** after it opened. AAPL 12-11 352.5C **seven** contracts for **-$17.00**
  and SPY 12-11 730C **eleven** for **+$5.00**. **All three stayed at five or fewer open**, and the AAPL 350C
  round trip is the shortest profitable later-dated hold the page records.
  (Verified: raw/2026-12-08.json)

  **The side also took the whole of the session's carry, and for once the carried legs were the good ones.**
  **Twenty-four** later-dated contracts carried in from 2026-12-07 were closed for **-$543.20**, **87.5%** of
  **$4,338.00** of basis returned; the three green legs — SPY 12-11 735C, SPY 12-11 740C and SPY 12-10 730C —
  made **+$218.00** between them. **Seventeen** contracts at **$3,686.00** carry out, every one of them
  later-dated and **15** of the **17** bought before noon. See [[mistakes/overnight-0-1-dte]] and
  [[days/2026-12-08]]. (Verified: raw/2026-12-08.json, raw/2026-12-07.json)

- **2026-12-04: one strike closed for -$190.00, and the side's smallest footprint on the worst session
  recorded.** TSLA 12-11 450C bought **eight** contracts 09:47:52–10:05:36 from **1.65** down to **1.08** and
  sold all eight at **1.10** at 10:23:59 — **1.9%** *above* the floor of the lots it closed, so this is a basis
  loss, not a dump. NVDA 12-18 148C closed **two** of four contracts for **+$25.00** and SPY 12-08 735C **one**
  of twelve for **+$18.00**; both carry the rest. While the same-day book lost **-$8,620.00** this side gave up
  **-$147.00** in total. (Verified: raw/2026-12-04.json)

  **The afternoon moved entirely to this tenor and none of it was closed.** Every fill after 11:52:09 was a buy
  of a 3–14 day expiry: **14** contracts, **$3,486.00**, carried into 2026-12-07. That is this page's largest
  open leg and it was opened with no sale against it.
  See [[mistakes/overnight-0-1-dte]] and [[days/2026-12-04]]. (Verified: computed over raw/2026-12-04.json)

- **2026-12-03: three later-dated strikes closed inside the session for +$468.00, all three green, and nothing
  carried either way.** TSLA 12-04 425C **+$390.00** on **three** contracts in seventeen minutes, SPY 12-04 740C
  **+$55.00** on **three** across two episodes, NVDA 12-18 170C **+$23.00** on a single contract held forty-one
  minutes. Later-dated was **73.6%** of the session's **+$636.00** on **54.2%** of its fills — **13** of **24**.
  Nothing went deeper
  than **two**, and the TSLA strike finished **0.35** out of the money on expiry eve — within a dollar of the
  money for the third session running. See [[days/2026-12-03]].
  (Verified: raw/2026-12-03.json, bars present)

- **2026-12-02: four later-dated strikes closed inside the session for +$669.00, three green, and they were the
  only thing holding the session up.** TSLA 12-11 450C **+$297.00** on **five** contracts scaled out one at a
  time, TSLA 12-04 430C **+$282.00** on **three**, TSLA 12-04 425C **+$165.00** on **three**, NVDA 12-18 170C
  **-$75.00** on **seven** at **7** deep. The whole same-day book lost **-$1,779.00** the same morning. **The
  three TSLA strikes were the session's only scaled exits**: eleven sell fills for eleven contracts, every one
  above its own floor, against four block exits elsewhere that took 29 contracts at a loss.
  Counting the carried NVDA 12-04 160C position, which is not a round trip, the later-dated side of the session
  is **+$208.00** across five strikes. See [[days/2026-12-02]] and [[mistakes/dump-below-the-ladder]].
  (Verified: raw/2026-12-02.json, bars present)

- **2026-12-01: four later-dated strikes closed inside the session for +$846.00, all four green, and the carried
  book was liquidated into the gap for +$343.00.** TSLA 12-04 425C **+$385.00**, SPY 12-02 740C **+$194.00**,
  TSLA 12-02 425C **+$141.00** and NVDA 12-02 160C **+$126.00**; the **six** NVDA 01-15 190C contracts carried in
  from 2026-11-27 and 2026-11-30 at **$1,243.00** of basis went for **$1,586.00**. A further **+$43.00** came
  from NVDA 12-04 160C, which was closed only in part and carried **three** contracts and **$915.00** out.
  **The later-dated book made +$1,232.00 of the session's +$3,636.00 — 33.9%.** That ends two sessions in which
  it was the whole of the profit, and it ends them by the same-day book earning rather than by this one failing:
  this setup's **+$846.00** intraday is its fifth-best session of the **19** on which it traded, and within
  **$27.00** of 2026-11-30's **+$871.00**.
  See [[days/2026-12-01]] and [[what-ifs/open-bell-liquidation]]. (Verified: raw/2026-12-01.json)

- **2026-11-30: two later-dated strikes closed inside the session for +$871.00, and they are the whole session's
  profit.** TSLA 12-04 420C made **+$802.00** on **six** contracts and TSLA 12-02 420C **+$69.00** on
  **seventeen**. The same-day book lost **-$249.00**, so for the second compiled session running every dollar
  of profit is later-dated. See [[days/2026-11-30]]. (Verified: raw/2026-11-30.json)

  **TSLA 12-04 420C is the cleanest instance of this setup compiled.** Six bought 09:53:18–11:50:00 down a
  shallow ladder from **4.96** to **4.20**, sold in **five** fills 10:04:47–13:42:54 at **6.10**, **4.80**,
  **4.95**, **5.80** and **7.50** — never more than **four** open, nothing sold below its own floor, and the
  last fill is the highest premium Ty took on any contract all day. The strike was still **6.50** out of the
  money at the **413.50** close with four days left, so none of the **+$802.00** depended on direction being
  resolved. (Verified: raw/2026-11-30.json, bars present)

  **TSLA 12-02 420C is the counter-case and it is about depth, not tenor.** Seventeen contracts, **eleven**
  deep, **ten** sell fills over **2 hours 34 minutes**, and **+$69.00** to show for it — the flattest result of
  the session for the most work, on the same underlying and the same strike price as the day's best trade, two
  days nearer expiry. Later-dated protects the ladder; it does not pay for one.
  See [[mistakes/deep-ladder]]. (Verified: raw/2026-11-30.json)

  **The carry from 2026-11-27 closed at a small loss, and the carry streak's first negative leg in this
  measure's recent run is a later-dated one.** The **three** NVDA 12-04 160C contracts carried in at **$767.00**
  of basis were closed by the session's first three sells at **2.46**, **2.44** and **2.43** for **$733.00**,
  a carry leg of **-$34.00**. The strike's whole life in raw/, 2026-11-25 to 2026-11-30, netted **+$722.00** on
  **28** contracts. (Verified: computed over raw/2026-11-25…raw/2026-11-30)

- **2026-11-25: five strikes, 21 contracts, five green, +$873.00, the widest clean sweep this measure has
  recorded.** NVDA 12-04 160C **+$270.00** over seven contracts in two cycles, AAPL 12-04 360C **+$240.00**,
  AAPL 12-18 370C **+$170.00**, TSLA 12-04 400C **+$105.00** and TSLA 11-30 380C **+$88.00**. No position was
  carried into the session or out of it, so every one of these is an intraday later-dated round trip and the
  carry measure contributes nothing. (Verified: raw/2026-11-25.json)

  Against the same session's same-day book at **-$679.00**, the tenor gap is **$1,552.00** inside one session.
  Depth cuts across it: every one of the five stayed at **four or fewer** contracts open, NVDA 160C included —
  it traded **seven** contracts but reached four twice rather than seven once. The session's three losers were its three deepest ladders and
  all three were same-day. See [[mistakes/deep-ladder]] and [[setups/zero-dte-scalp]].
  (Verified: raw/2026-11-25.json)

- **2026-11-24: the carry empties out at +$40.00, and the busiest intraday later-dated session compiled returns
  +$204.00.** The single contract carried out of 2026-11-23 — AAPL 12-04 360C, basis **1.95** — was sold at
  **09:38:16** at **2.35**, a **+$40.00** carry leg, and nothing was carried out of this session. The book ended
  flat for the first time since **2026-11-17**.

  The session's own tenor ladder is the clearest one compiled, because the underlying and the hour are nearly
  held constant. NVDA was traded at four tenors on the same morning: **11-25** (one day out) **30** contracts for
  **-$255.00**, **12-18** (24 days) **6** contracts for **+$186.00**, **01-15** (52 days) **4** contracts for
  **+$30.00**. Add SPY 11-25 725C **+$83.00** and TSLA 11-25 385C **+$160.00**, both one day out and both single
  contracts, and the intraday later-dated book for the session is **8** strikes, **42** contracts, **5 green**,
  **+$204.00** — eight strikes being the most in one session on this measure, against a previous high of five
  (2026-11-12).

  The NVDA 12-18 ladder deserves its own line: six contracts bought down **4.54 → 4.10** and sold in six separate
  fills at **4.45**, **4.45**, **4.60**, **4.75**, **4.85** and **4.60**, **+$186.00**, the day's largest strike
  result. It was built exactly like the near-dated ladders that were dumped whole for **-$735.00** and exited
  nothing like them. See [[mistakes/dump-below-the-ladder]]. (Verified: raw/2026-11-24.json, raw/2026-11-23.json)
- **2026-11-23: the carry record reverses in one session, +$14,931.00 over 18 contracts.** The five later-expiry
  positions carried out of 2026-11-20 on **$3,180.00** of cost were sold into Monday's gap for **$18,111.00**,
  **5.70×** cost: NVDA 11-25 145C **+$7,054.00** (**+1,092%**), TSLA 12-04 400C **+$2,508.00** (**+255%**), NVDA
  01-15 175C **+$2,181.00** (**+312%**), SPY 11-25 725C **+$1,821.00** (**+278%**) and the two contracts of TSLA
  11-25 385C that Friday's dump left behind **+$1,367.00** (**+690%**). Before this session, overnight holding of
  later expiries was **-$1,983.17** over **94** contracts across **16** closing sessions, positive on **5** of
  them; it is now **+$12,947.83** over **112** across **17**, positive on **6**. See [[days/2026-11-23]].
  (Verified: raw/2026-11-23.json; carry legs computed over data/fills/2026-10.json and data/fills/2026-11.json)
- **2026-11-23: the gap did the work, not the tenor.** From Friday's close to the 09:33 candle NVDA went
  **125.81 → 162.30** (**+29.00%**), TSLA **345.99 → 382.04** (**+10.42%**) and SPY **690.81 → 721.42**
  (**+4.43%**). Two of the five strikes never came into the money at all — NVDA 01-15 175C closed **$9.81** out
  and SPY 11-25 725C **$2.58** out — and still returned **+312%** and **+278%**, so most of the result is the
  underlying's move repriced into time still on the clock, not intrinsic value. The page's standing argument for
  the longer tenor, that a bad day can be waited out, finally has an instance where the waiting was what paid.
  (Verified: raw/2026-11-20.json, raw/2026-11-23.json)
- **2026-11-23: the exposure was unchanged, only the outcome.** The **$3,180.00** went into the weekend as four
  ladders built downward into a **-12.34%** NVDA session plus two leftovers, with no exit plan recorded on
  [[days/2026-11-20]]. One contract was carried out of this session: AAPL 12-04 360C, **$195.00**, **11** days to
  run — **6.1%** of the risk carried the session before. The method that produced **+$14,931.00** here produced
  **-$3,389.00** of later-expiry cash on Friday. (Verified: raw/2026-11-23.json, raw/2026-11-20.json)
- **2026-11-20: the later-expiry book lost -$3,389.00 in cash while the same-day book made +$194.00, the widest
  split either way on record.** Eight of the session's twelve strikes had 5 or more days to run and they took
  **46** of the **61** fills and **$6,660.00** of the **$7,825.00** bought. On closed contracts the split is
  **-$1,552.00** later against **-$5.00** same-day, and every one of the **18** contracts carried into the
  weekend — **$3,180.00** of cost — is a later expiry. See [[days/2026-11-20]].
  (Verified: raw/2026-11-20.json; computed over data/fills/2026-11.json)
- **2026-11-20: extra time bought nothing on a -12.34% NVDA day.** NVDA 01-15 190C had **56** days left and
  still lost **-$639.00**, the session's largest, dumped at **0.90** against a ladder built to **1.06** across
  three sessions. NVDA 11-25 145C and 01-15 175C were never sold at all and finished **$19.19** and **$49.19**
  out of the money. The usual argument for the longer tenor — that a bad day can be waited out — requires the
  position to be held, and on this session four later-expiry strikes were dumped and four were held without any
  exit plan at all. (Verified: raw/2026-11-20.json)
- **The three largest later-expiry losses on record are the three most recent sessions that traded them.**
  **-$3,389.00** (2026-11-20), **-$2,781.00** (2026-11-13) and **-$2,402.00** (2026-11-10). Later-expiry cash has
  been negative on **7** of the **18** compiled sessions and positive on **10**, so the count is not the story;
  the size is. The three November losses are each larger than the largest later-expiry gain outside
  2026-11-11's **+$4,990.00**. (Verified: computed over raw/2026-10-07…raw/2026-11-20)
- **2026-11-10 → 2026-11-11: the fifth swing, NVDA 11-18 185C, +$1,112.00 over its whole life and the page's
  second winner.** Eleven contracts bought 09:37:41–11:57:36 on 2026-11-10 from **3.75** down to **2.62** for
  **$3,358.00**; two were sold the same day at 3.85 and 4.00 and the remaining **9** were held overnight with
  **8** days to expiry, then sold 07:54:55–10:40:42 the next morning at 3.70–4.50 for **$3,685.00**. The carry
  leg alone was **+$937.55** on an average-cost basis. It is the largest swing compiled by contracts and by
  result, and the first since 2026-10-09 to make money.
  See [[days/2026-11-10]], [[days/2026-11-11]] and [[mistakes/overnight-0-1-dte]].
  (Verified: raw/2026-11-10.json, raw/2026-11-11.json; whole life computed over data/fills/2026-11.json)
- **2026-11-13: three swings opened and still open, 4 contracts, and the first time this page ends a week
  unresolved.** NVDA 11-18 180C (**2** contracts, 5 DTE), QQQ 11-18 695C (**1**, 5 DTE) and SPCX 11-20 150C
  (**1**, 7 DTE) were all open at the bell with **-$724.00**, **+$43.00** and **-$175.00** of realized cash
  behind them. The export this run read ends 2026-11-13T15:51:46, so their outcomes are not in the repo and are
  excluded from every total on this page. See [[days/2026-11-13]].
  (Verified: raw/2026-11-13.json; open positions computed over data/fills/2026-11.json)
- **2026-11-12: five later-dated strikes opened and closed inside the session for +$824.00, the best intraday
  reading this page has recorded and five of the day's six green strikes.** SPY 11-13 757C **+$265.00**, TSLA
  11-13 400C **+$243.00**, NVDA 11-18 175C **+$205.00** at **+33.3%** on two contracts, TSLA 11-13 397.5C
  **+$60.00** and TSLA 11-13 395C **+$51.00**. Four of the five are next-day expiry.
  See [[days/2026-11-12]]. (Verified: raw/2026-11-12.json)
- **2026-11-11: two intraday later-dated strikes, both green, +$1,305.00.** SPXW 11-12 7660C **+$770.00** at
  **+32.9%** on seven contracts, closing with **2** at **5.80** above every buy in its ladder, and TSLA 11-13
  395C **+$535.00** at **+53.5%** on three. The same add-down shape that lost **-$1,125.00** on the 0DTE strike
  beside them, held one expiry further out. See [[days/2026-11-11]]. (Verified: raw/2026-11-11.json)
- **2026-11-13: QQQ 11-18 700C, -$1,925.00, the largest single loss this page has recorded.** Seventeen contracts
  bought 09:39:57–10:11:30 from 2.94 down to 1.32 for **$3,625.00**, all seventeen sold at **10:26:13** at
  **1.00**, below every buy. Being further from expiry did not protect it: the loss is **-53.1%** of premium in
  47 minutes. See [[mistakes/dump-below-the-ladder]]. (Verified: raw/2026-11-13.json)
- **2026-11-10: SPY 11-12 751C, +$470.00 over 21 contracts and 29 fills, and the morning leg made more than the
  strike kept.** Six bought 09:37:07–09:50:42 at 3.80–3.30 sold 09:58:32–10:09:21 at 4.20–5.00 for
  **+$616.00**; two afternoon legs then returned **-$262.00** and **+$116.00**. The one loss of the three is the
  eight-contract exit at **2.23** at 12:35:01. See [[days/2026-11-10]]. (Verified: raw/2026-11-10.json)
- **2026-11-02: four more later-dated contracts opened and closed inside one session, all green, and together
  they out-earned the eleven before them.** TSLA 11-06 425C took **10** contracts for **+$450.00**, TSLA 11-13
  430C **6** for **+$415.00**, SPY 11-03 760C **8** for **+$325.00** and TSLA 11-04 412.5C **1** for
  **+$155.00** — **+$1,345.00** on **25** contracts carrying **$6,773.00**, a **+19.9%** return on premium. The
  eleven earlier intraday later-dated positions returned **+$627.00** in total, so one session more than doubled
  the group. None is this setup and each result sits on its day page, but the group keeps extending and keeps
  winning. (Verified: raw/2026-11-02.json; computed over raw/2026-10-07…raw/2026-11-02)
- **2026-11-02: the later-dated book is now ahead of the same-day book on realized cash, which reverses this
  page's own reading.** Intraday later-dated positions stand at **+$1,972.00** over **15** and completed swings at
  **+$204.00** over **4**, while same-day strikes round-tripped in equal size stand at **-$154.00** over **53**.
  Through 2026-10-30 this page recorded the opposite — the 0DTE book ahead of every later-dated measure — and a
  single session changed both sides of it. See [[setups/zero-dte-scalp]].
  (Verified: computed over raw/2026-10-07…raw/2026-11-02)
- **2026-11-02: TSLA 11-04 412.5C is the best return on premium the group holds.** One contract bought at
  **09:55:41** at 2.55 and sold at **10:11:57** at **4.10**: **+$155.00**, **+60.8%** in sixteen minutes, against
  the **+35.0%** of TSLA 11-06 410C on 2026-10-30. The smallest position of the session returned the most per
  dollar committed, and it was two days from expiry — the shortest later-dated tenor traded that session.
  (Verified: raw/2026-11-02.json, raw/2026-10-30.json)
- **2026-11-02: the whole later-dated book was closed by 10:16:11, before the session's losses began.** All four
  positions were opened between 09:33:07 and 09:55:41 and every one was out by **10:16:11**; every strike opened
  after that time lost, seven of them for **-$1,931.00**. Holding days rather than hours is this page's premise,
  and on this session none of the four used it. (Verified: raw/2026-11-02.json)
- **2026-10-28 → 2026-10-29: GOOG 11-20 375C is the fourth swing, the longest-dated position compiled, and it
  lost 87% overnight.** One contract bought 2026-10-28 at 14:46:17 at **1.43** and sold 2026-10-29 at 09:36:16 at
  **0.19**, **-$124.00**, with **23** days still to run. Distance from expiry cushioned it barely: **87%** of the
  premium went against **94%** and **96%** on the two 1-DTE carries closed the next morning, so three more weeks of
  time value bought seven points of protection on a position that still lost almost all of itself overnight. The raw day carries no price path for it — GOOG is outside the collector's symbol list —
  so there is no post-exit reading. See [[mistakes/overnight-0-1-dte]].
  (Verified: raw/2026-10-29.json; whole life computed over data/fills/2026-10.json)
- **2026-10-29 and 2026-10-30: three more later-dated contracts opened and closed inside one session, all green.**
  SPY 10-30 766P took **10** contracts on 2026-10-29 for **+$64.00** in 43 minutes; TSLA 11-06 410C took **2** on
  2026-10-30 for **+$144.00**, a **+35.0%** return on premium in fourteen minutes and the best of the group; SPY
  11-02 765C took **1** for **+$13.00**. None is this setup and each result sits on its day page, but the group
  keeps extending and keeps winning. (Verified: raw/2026-10-29.json, raw/2026-10-30.json)
- **2026-10-26: SPY 10-28 764C was scalped intraday, not swung, and it ran beside its own 0DTE twin.** Four
  contracts bought between 09:41:12 and 10:09:36 at 3.66–3.80 for **$1,500.00** and all four sold between
  09:56:05 and 10:11:02 at 3.94–4.19 for **$1,636.00**, **+$136.00**, two days before expiry. As with AAPL 10-30
  on 2026-10-23, the two SPY next-day calls on 2026-10-22 and the TSLA 400C on 2026-10-19 and 2026-10-20, a
  later-dated contract opened and closed inside one session is not this setup and the result belongs to the day.
  What is new is that the same strike was traded at both expiries at once: the fifteen 0DTE 764 calls returned
  **+$246.00** and these four **+$136.00**, so the near leg made more on nearly four times the contracts while
  the later leg returned more per contract — **$34.00** against **$16.40**. One session is not a comparison of
  the two books, but it is the first time they have been run side by side on one strike.
  See [[setups/zero-dte-scalp]]. (Verified: raw/2026-10-26.json)
- **2026-10-26: still nothing open, for the second session running.** Every strike was net flat at the bell and no
  position opened during the month remains open once this session's fills are in. The three negative net
  quantities the month shard shows are September positions closed on 2026-10-02, not open risk.
  (Verified: raw/2026-10-26.json; open positions computed over data/fills/2026-10.json)
- **2026-10-23: the carry closed two seconds after the bell, and it was the right exit.** The eight TSLA 10-23
  387.5 calls left open on 2026-10-22 for **$789.00** were sold in one fill at **09:30:02** at 0.18 for
  **$144.00**. TSLA closed at **372.22**, **$15.28** below the strike, so holding any longer returned nothing: the
  **-$645.00** was already lost at Thursday's bell and the opening exit recovered what was left. The cost belongs
  to the decision to carry, not to the exit. (Verified: raw/2026-10-23.json; carry cost raw/2026-10-22.json)
- **2026-10-23: AAPL 10-30 350C was scalped intraday, not swung.** Two contracts bought at 14:32:06 and 14:47:43
  for **$548.00** and both sold at 15:02:50 and 15:15:22 for **$597.00**, **+$49.00**, a week before expiry. As
  with the two SPY next-day calls on 2026-10-22 and the TSLA 400C on 2026-10-19 and 2026-10-20, a later-dated
  contract opened and closed inside one session is not this setup and the result belongs to the day. It was also
  the only later-dated contract traded that session and the last position closed.
  (Verified: raw/2026-10-23.json)
- **2026-10-22 to 2026-10-23: TSLA 10-23 387.5C, the third completed swing and the worst.** Twenty-two contracts
  were bought across the whole of 2026-10-22, 09:30:48 to 15:59:32, at 0.75–2.05 for **$3,059.00**; fourteen were
  sold the same session for **$2,530.00**, **+$260.00** on their FIFO cost. The **eight** left open at the bell
  carried **$789.00** of cost and were sold on 2026-10-23 at 0.18 for **$144.00**: the overnight carry returned
  **-$645.00**, two and a half times the **+$260.00** the intraday round trips made. TSLA closed 2026-10-22 at
  **374.57**, already **$12.93** below the strike. (Verified: raw/2026-10-22.json; carry computed over
  data/fills/2026-10.json)
- **2026-10-22: holding was wrong here and the morning said otherwise for hours.** The three exits in the first ten
  minutes were each followed by TSLA rallying **+11.72**, **+8.91** and **+5.37** over the next 30 minutes, so the
  carry looked vindicated all morning; the strike was never reached. This is the mirror of the 2026-10-20 case on
  the 400C, where the post-exit rally was real and the close confirmed it.
  (Verified: raw/2026-10-22.json)
- **2026-10-22: two SPY next-day calls were scalped intraday, not swung.** SPY 10-23 768C, 18 contracts for
  **+$80.00**, and SPY 10-23 766C, 5 contracts for **+$142.00**, both opened and closed inside the session. As with
  the 400C on 2026-10-19 and 2026-10-20, a later-dated contract traded inside one session is not this setup; both
  results belong to the day. (Verified: raw/2026-10-22.json)
- 2026-10-13 to 2026-10-19: **TSLA 10-23 410C closed, and it was not the first one's result.** The strike ran for
  five sessions, 14 contracts bought for **$2,256.00** and 14 sold for **$2,216.00**: **-$40.00** over its whole
  life. The leg that was actually carried over a weekend — four contracts bought 2026-10-15 and 2026-10-16 for
  **$615.00** — was closed on 2026-10-19 inside a day that realized **+$84.00** on the strike on FIFO cost.
  (Verified: raw/2026-10-19.json; whole-life and FIFO cost computed over data/fills/2026-10.json)
- 2026-10-19 and 2026-10-20: TSLA 10-23 400C was traded **intraday on both sessions**, +$91.00 then +$83.00, never
  held overnight. A later-dated contract scalped inside a session is not this setup, and both results belong to
  the day rather than to the swing. (Verified: raw/2026-10-19.json, raw/2026-10-20.json)
- 2026-10-20: the clearest cost of exiting a later-dated position early. The three 400C contracts were sold between
  09:34:49 and 09:50:37 into 366–367, TSLA rose after every exit — **+5.74**, **+8.32**, **+6.29** over the next 10
  candles — and the session closed at **373.81**. (Verified: raw/2026-10-20.json)
- 2026-10-16: TSLA 10-23 410C opened, **7 days** to expiry. Three contracts at 1.69, 1.34 and 1.35 for **$438.00**,
  none sold, carried into the next session. No result yet; it is the second later-expiry position compiled and the
  only one currently open. (Verified: raw/2026-10-16.json)
- 2026-10-08 to 2026-10-09: TSLA 10-16 400C, 8 days to expiry when first bought. Four contracts accumulated across
  Thursday at 1.62, 1.46, 1.34 and 1.25 premium, **$567.00** in total, none sold that day. All four were sold on
  Friday morning between 09:30:22 and 09:50:54 at 2.84, 2.86, 3.15 and 4.35 for **$1,320.00**, a **+$753.00** round
  trip. (Verified: raw/2026-10-08.json, raw/2026-10-09.json)
- 2026-10-07 to 2026-10-09: that single position made more than the thirteen same-day contracts of the week lost
  together. Grouping every contract that round-tripped inside the week by how far its expiry sat from its first
  trade: same-day expiry **-$615.00** over 13 contracts with 5 winners, one- and two-day expiry **-$333.00** over 2
  contracts with none, and the one eight-day contract **+$753.00**.
  (Verified: computed over raw/2026-10-07…2026-10-09)
- 2026-10-08: the two TSLA 10-09 calls traded that day, at 1 and 2 days to expiry, both lost: 380C -$213.00 and 385C
  -$120.00. Near-dated is not the same as later-dated and lost like the 0DTE book.
  (Verified: computed over raw/2026-10-07…2026-10-09)

## Count so far


**Added 2026-12-11, counting 2026-12-11.** The intraday later-dated book goes to **74 strikes, 467 contracts,
53 green, +$5,017.00**. The **one** new strike adds **four** contracts and **+$102.00**, and the green rate goes
**71.2% → 71.6%**, its first rise in three readings.
(Verified: computed over raw/2026-10-07…raw/2026-12-11)

**The tenor spread is at a record $22,693.00, and this time it widened from both sides.** Later-dated intraday
**+$5,017.00** against same-day **-$17,676.00**, out from **$22,130.00** at the 2026-12-10 reading — **a
widening of $563.00**, of which the same-day book is **$461.00** and this side added **$102.00**. **After three
readings in which the spread grew only because the other side was falling, this one grew with this side
green.** See [[setups/zero-dte-scalp]]. (Verified: computed over raw/2026-10-07…raw/2026-12-11)

**Depth is unmoved at 20 strikes, 55.0% green, -$594.00**, because this session's strike peaked at **four**.
**The later-dated book has not built a six-deep ladder in three sessions**, while the same-day book built two
in this one. See [[mistakes/deep-ladder]]. (Verified: computed over raw/2026-10-07…raw/2026-12-11)

**Superseded below.** The reading that follows was computed through 2026-12-10.

**Added 2026-12-10, counting 2026-12-10.** The intraday later-dated book goes to **73 strikes, 463 contracts,
52 green, +$4,915.00**. The **six** new strikes add **23** contracts and **-$613.00** — **the side's second-largest
single-session loss, after 2026-11-13's -$1,925.00** — and the green rate goes **76.1% → 71.2%**, a new low for the series,
on **one** green and **five** red.
(Verified: computed over raw/2026-10-07…raw/2026-12-10)

**The tenor spread is at a record $22,130.00, and for the first time in three readings both sides of it
lost.** Later-dated intraday **+$4,915.00** against same-day **-$17,215.00**, out from **$19,671.00** at the
2026-12-09 reading — **a widening of $2,459.00**, of which the same-day book is **$3,072.00** and this side
gave back **$613.00**. **The spread is widening because the same-day book is falling faster, not because this
side is working.** See [[setups/zero-dte-scalp]]. (Verified: computed over raw/2026-10-07…raw/2026-12-10)

**Depth still favours this side of the book, and its deep half has moved for the first time in three
sessions.** Later-dated strikes at six or deeper are **20** strikes, **55.0%** green, **-$594.00**, from
**19**, **57.9%** and **-$369.00**; shallow and later-dated is **53** strikes, **77.4%** green,
**+$5,509.00**, from **48**, **83.3%** and **+$5,897.00**. Five of this session's six strikes were shallow,
peaking at **five**, **four**, **three**, **two** and **two**, and the sixth reached **six**. **Both halves
lost, and the shallow half has now lost on two consecutive sessions.** See [[mistakes/deep-ladder]].
(Verified: computed over raw/2026-10-07…raw/2026-12-10)

**Superseded below.** The reading that follows was computed through 2026-12-09.


**Added 2026-12-09, counting 2026-12-09.** The intraday later-dated book goes to **67 strikes, 440 contracts,
51 green, +$5,528.00**. The **five** new strikes add **22** contracts and **-$37.00** — the side is
**flat to within $37.00 across the journal's second-worst session**. The green rate goes **79.0% → 76.1%**, the
lowest reading the series holds, on **two** green and **three** red.
(Verified: computed over raw/2026-10-07…raw/2026-12-09)

**The tenor spread is at a record $19,671.00, and this time it widened from the same-day side.** Later-dated
intraday **+$5,528.00** against same-day **-$14,143.00**, out from **$16,099.00** at the 2026-12-08 reading —
**the largest one-session widening the page records, $3,572.00**, and **all of it is the same-day book getting
worse**: that side fell **$3,609.00** while this one gave back **$37.00**. See [[setups/zero-dte-scalp]].
(Verified: computed over raw/2026-10-07…raw/2026-12-09)

**Depth still favours this side of the book, and its deep half is frozen for a third session.** Later-dated
strikes at six or deeper are **19** strikes, **57.9%** green, **-$369.00**, unchanged since 2026-12-07 added the last
two — **no later-dated strike has reached six deep in the two sessions since**; shallow and later-dated is **48** strikes, **83.3%**
green, **+$5,897.00**, from **43**, **88.4%** and **+$5,934.00**. Every one of this session's five strikes was
shallow, peaking at **five**, **five**, **four**, **one** and **four**. See [[mistakes/deep-ladder]].
(Verified: computed over raw/2026-10-07…raw/2026-12-09)

**Superseded below.** The reading that follows was computed through 2026-12-08.


**Added 2026-12-08, counting 2026-12-07 and 2026-12-08.** The intraday later-dated book goes to **62 strikes,
418 contracts, 49 green, +$5,565.00**. The **seven** new strikes add **56** contracts and **+$1.00** — the two
sessions cancel almost exactly: 2026-12-07 contributed **four** strikes, **33** contracts and **-$383.00**, and
2026-12-08 **three** strikes, **23** contracts and **+$384.00**. The green rate goes **81.8% → 79.0%**, its
lowest reading since 2026-11-24, because the two sessions split **five** green and **two** red on the first and
**two** green and **one** red on the second. (Verified: computed over raw/2026-10-07…raw/2026-12-08)

**The tenor spread has stopped widening: $16,099.00, down $165.00 from the record.** Later-dated intraday
**+$5,565.00** against same-day **-$10,534.00**, in from **$16,264.00** at 2026-12-03's reading — the first
narrowing the page records, and it comes from the same-day side improving rather than this one gaining.
(Verified: computed over raw/2026-10-07…raw/2026-12-08)

**Carry legs: five opened, eight closed, and the first closed carry that came back nearly whole.** The eight
events against 2026-12-08 — **24** contracts, **$4,338.00** — all closed for **-$543.20**, **15.1%** of basis,
against **75.5%** on the 2026-12-04 book. **Five** events and **17** contracts (**$3,686.00**) now stand
against 2026-12-09: AMD 12-11 460C **one**, NVDA 12-11 135C **three**, TSLA 12-11 380C **eight**, NVDA 12-18
140C **two**, TSLA 12-31 420C **three** — the last of these **23** days out, the longest-dated position the
journal holds. (Verified: raw/2026-12-08.json; see [[mistakes/overnight-0-1-dte]])

**Depth still favours this side of the book, and its deep half is frozen.** Later-dated strikes at six or deeper
are **19** strikes, **57.9%** green, **-$369.00** — untouched for two sessions, because neither traded a deep
later-dated strike — and at five or fewer **43** strikes, **88.4%** green, **+$5,934.00**. The corner that went
negative on 2026-12-07 has had no chance to recover and no chance to worsen.
(Verified: computed over raw/2026-10-07…raw/2026-12-08)

**Superseded below.** The reading that follows was computed through 2026-12-04.

**Added 2026-12-04, counting 2026-12-04.** The intraday later-dated book goes to **55 strikes, 362 contracts,
45 green, +$5,564.00**. The one new strike adds **eight** contracts and **-$190.00**, and the green rate goes
**83.3% → 81.8%**. The side has now lost on one of the last four sessions, by the smallest amount of any of
them. (Verified: computed over raw/2026-10-07…raw/2026-12-04)

**The tenor spread doubles to a record $16,264.00.** Later-dated intraday **+$5,564.00** against same-day
**-$10,700.00**, out from **$7,834.00** at 2026-12-03 — a one-session widening of **$8,430.00**, larger than the
entire spread was two sessions ago. 2026-12-04 moved the same-day side **-$8,620.00** and this side
**-$190.00** on the same morning. (Verified: computed over raw/2026-10-07…raw/2026-12-04)

**Carry legs: five opened, none closed, $4,749.00 of basis against 2026-12-07.** SPY 12-08 735C **11**
contracts at **$2,406.00**, AMD 12-07 470C **two** at **$620.00**, TSLA 12-07 415C **two** at **$710.00**,
NVDA 12-07 139C **one** at **$298.00**, NVDA 12-18 148C **two** at **$715.00**. On the `raw/`-only
recomputation the carry book has closed **12** sessions, **5** of them positive; these five legs score when
they close. (Verified: raw/2026-12-04.json; see [[mistakes/overnight-0-1-dte]])

**Depth still favours this side of the book, and now only just in its deep half.** Later-dated strikes at six or
deeper are **17** strikes, **64.7%** green, **+$270.00**; at five or fewer **38** strikes, **89.5%** green,
**+$5,294.00**. The deep half gave up **-$190.00** of its **+$460.00** on one strike, so a second session like
it would turn that corner negative for the first time.
(Verified: computed over raw/2026-10-07…raw/2026-12-04)

**Superseded below.** The reading that follows was computed through 2026-12-03.

**Added 2026-12-03, counting 2026-12-02 and 2026-12-03.** The intraday later-dated book goes to **54 strikes,
354 contracts, 45 green, +$5,754.00**. The **seven** new strikes add **25** contracts and **+$1,137.00**, **six**
of seven green, and the green rate goes **83.0% → 83.3%**, its highest reading. This page has now gained on
**three** consecutive sessions while [[setups/zero-dte-scalp]] lost on one of them heavily.
(Verified: computed over raw/2026-10-07…raw/2026-12-03)

**The tenor spread widens to a record $7,834.00.** Later-dated intraday **+$5,754.00** against same-day
**-$2,080.00**, out from **$5,086.00** at 2026-12-01 and past the previous record **$6,644.00** of 2026-11-30.
The narrowing that 2026-12-01 produced lasted exactly one session: 2026-12-02 moved the same-day side
**-$1,779.00** and this side **+$669.00** on the same morning, which is the widest one-session divergence the
pair has recorded. (Verified: computed over raw/2026-10-07…raw/2026-12-03)

**Carry legs: the 2026-12-01 carry closed red and the streak of positive closes ends at one.** The **three** NVDA
12-04 160C contracts carried into 2026-12-02 at **$915.00** of basis returned **$435.00**, **-$480.00**. On the
`raw/`-only recomputation the carry book has now closed **12** sessions, **5** of them positive. 2026-12-03
carried nothing out, so no leg is open against 2026-12-04.
(Verified: raw/2026-12-01.json, raw/2026-12-02.json, raw/2026-12-03.json; see [[mistakes/overnight-0-1-dte]])

**Depth still favours this side of the book.** Later-dated strikes at six or deeper are **16** strikes, **68.8%**
green, **+$460.00**; at five or fewer **38** strikes, **89.5%** green, **+$5,294.00**. Both corners remain
positive, which is not true of either same-day corner's deep half.
(Verified: computed over raw/2026-10-07…raw/2026-12-03)

**Superseded below.** The reading that follows was computed through 2026-12-01.

**Added 2026-12-01, counting 2026-12-01.** The intraday later-dated book goes to **47 strikes, 329 contracts,
39 green, +$4,617.00**. The four new strikes add **31** contracts and **+$846.00**, all four green, and the green
rate goes **81.4% → 83.0%**, its highest reading.
(Verified: computed over raw/2026-10-07…raw/2026-12-01)

**Carry legs go to +$13,296.83 over 122 contracts and 44 legs across 20 closing sessions, 8 of them positive.**
The new leg is the **six** NVDA 01-15 190C contracts carried in at **$1,243.00** of basis and closed for
**$1,586.00**, **+$343.00**, with all six lot closes positive: **+$32.00**, **+$34.00**, **+$78.00**,
**+$80.00**, **+$55.00** and **+$64.00**. Recomputed from `raw/` alone, it is the first positive carry close
since 2026-11-24 and it reverses the negative leg of 2026-11-30.
(Verified: raw/2026-12-01.json; carry cumulative carried from the 2026-11-30 reading, this leg computed over
raw/2026-11-27…raw/2026-12-01)

**The tenor spread narrows for the first time, to $5,086.00.** Later-dated intraday **+$4,617.00** against
same-day **-$469.00**, in from the record **$6,644.00** of 2026-11-30. It narrowed because the same-day side
gained **+$2,404.00** while this setup gained **+$846.00** — the first time the gap has closed from the other
side. The 2026-11-30 reading argued a spread that widens only because the other side falls is not evidence for
this setup; the same test applied here says a spread that narrows because the other side rises is not evidence
against it either, but it does retire the spread as this page's headline. What survives is the green rate,
**83.0%** against **60.0%**. See [[setups/zero-dte-scalp]].
(Verified: computed over raw/2026-10-07…raw/2026-12-01)

**Added 2026-11-30, counting 2026-11-30.** The intraday later-dated book goes to **43 strikes, 298 contracts,
35 green, +$3,771.00**, the pause of the last two sessions ended. The two new strikes add **23** contracts and
**+$871.00**, both green, and the green rate stands at **81.4%**.
(Verified: computed over raw/2026-10-07…raw/2026-11-30)

**Carry legs go to +$12,953.83 over 116 contracts and 43 legs across 19 closing sessions, 7 of them positive.**
The new leg is the **three** NVDA 12-04 160C contracts carried in from 2026-11-27 at **$767.00** of basis and
closed for **$733.00**, **-$34.00**. It is the first carry leg since 2026-11-24, as the 2026-11-27 reading said
the next session would supply, and it is negative, so the positive-session count stays at **7** while the
closing-session count rises to **19**.
(Verified: raw/2026-11-30.json; carry cumulative carried from the 2026-11-27 reading)

**The tenor spread is at a new record of $6,644.00 and this time both sides moved.** Later-dated intraday
**+$3,771.00** against same-day **-$2,873.00**, past the **$5,524.00** of 2026-11-27. The 2026-11-27 reading
warned that a spread widening only because the other side falls is not evidence for this setup; here the
later-dated side added **+$871.00** of its own while the same-day side lost **-$249.00**, so **77.7%** of the
widening is this setup earning it. That is the stronger of the two readings.
(Verified: computed over raw/2026-10-07…raw/2026-11-30)

**The book carries out 6 contracts and $1,243.00 of basis, all in one 46-day strike.** NVDA 01-15 190C was
bought four times 10:09:39–13:36:38 at **2.02**, **2.02**, **1.96** and **1.87** for **$787.00** and never sold,
on top of the **two** contracts carried in from 2026-11-27 at **$456.00**. The carry is up from **5** contracts
and **$1,223.00** going in, and for the first time it sits entirely in one strike, **37.55** out of the money at
the **152.45** close. The next session supplies the carry leg.
(Verified: computed over raw/2026-11-27…raw/2026-11-30)

**Added 2026-11-27, counting 2026-11-27.** The intraday later-dated book is **unchanged at 41 strikes, 275
contracts, 33 green, +$2,900.00**, and the reason is the point. Both later-dated strikes traded this session
carried contracts out, so neither closed inside the session and neither enters this measure: NVDA 12-04 160C
sold **12** of **15** and NVDA 01-15 190C sold **3** of **5**. The realized part of both was positive,
**+$194.00** and **+$80.00** matched FIFO, and they are the only positive realized P&L on a session that took
**-$121.00** realized in total. (Verified: raw/2026-11-27.json)

**Carry legs are unchanged at +$12,987.83 over 113 contracts and 42 legs across 18 closing sessions, 7 of them
positive, but the pause ends here.** The session opened flat, so it produced no carry leg; it closes with **5**
contracts and **$1,223.00** of basis open (**3** of the 160C at **$767.00**, **2** of the 190C at **$456.00**).
That is the first book carried out since 2026-11-23, so the pause this page opened on 2026-11-24 ran two
sessions, 2026-11-25 and this one, and the next session supplies the first carry leg since 2026-11-24.
(Verified: raw/2026-11-27.json; position computed over data/fills/2026-11.json)

**The tenor spread is at a new record, and this time the later-dated side did not move.** Later-dated intraday
**+$2,900.00** against same-day **-$2,624.00** is a spread of **$5,524.00**, past the **$5,129.00** of
2026-11-25. Every dollar of the widening came from the same-day book losing, which is a weaker reading than the
2026-11-25 one, where both sides moved. A spread that widens only because the other side falls is not evidence
for this setup. (Verified: computed over raw/2026-10-07…raw/2026-11-27)

**The depth asymmetry gained its sharpest single case.** NVDA 12-04 160C went **fifteen** deep, the joint
second-deepest open position compiled, and realized **+$194.00** while being unwound one contract at a time
across **4 hours 21 minutes**. On the same session two same-day ladders of **ten** and **twelve** were each
ended in one fill for **-$1,022.00**. The later-dated book survives a deep ladder and the same-day book does
not, and the mechanism visible here is the exit, not the tenor.
See [[mistakes/deep-ladder]] and [[mistakes/dump-below-the-ladder]].
(Verified: raw/2026-11-27.json)

**Added 2026-11-25, counting 2026-11-25.** The intraday later-dated book goes to **41 strikes, 275 contracts,
33 green, +$2,900.00** over every compiled raw day, from **36 / 254 / 28 / +$2,027.00** at 2026-11-24. The new
session adds **5** strikes, **21** contracts, **5** green and **+$873.00**, its best since 2026-11-11
(**+$1,305.00**) and behind only that and 2026-11-02 (**+$1,345.00**). The green rate goes **77.8% → 80.5%**.

All-green sessions are not rare on this measure — **12** of the **17** sessions that had positions on it had no
losing strike — but most were one or two strikes wide. At five strikes this session ties 2026-11-12 for the
widest, and the two losing sessions on the measure remain 2026-11-13 (**-$1,925.00**, one strike) and 2026-11-20
(**-$588.00**, two).
(Verified: computed over raw/2026-10-07…raw/2026-11-25)

Carry legs are unchanged at **+$12,987.83** over **113** contracts and **42** legs across **18** closing
sessions, **7** of them positive. The 2026-11-24 session ended flat and this one opened and closed flat, so no
carry leg exists to measure and the pause this page noted on 2026-11-24 continues into a second session.
(Verified: raw/2026-11-25.json; carry legs computed over data/fills/2026-10.json and data/fills/2026-11.json)

**The tenor spread is at a record and widening again.** Later-dated intraday **+$2,900.00** against same-day
**-$2,229.00** is a spread of **$5,129.00**, past the **$4,162.00** peak of 2026-11-13 and well past the
**$3,577.00** of 2026-11-24, which this page read as a cut that was "no longer widening". One session of
**$1,552.00** in opposite directions moved it. (Verified: computed over raw/2026-10-07…raw/2026-11-25)

**What the spread is made of has changed, though.** Split by ladder depth, the later-dated intraday book is
**+$2,560.00** over **28** shallow strikes and **+$340.00** over **13** deep ones, so depth costs money here
too — **+$91.43** a strike against **+$26.15** — but it does not turn the book negative, which is what it does
on expiry day. That asymmetry is the most useful thing on this page: the later-dated book survives a deep
ladder and the same-day book does not. See [[mistakes/deep-ladder]].
(Verified: computed over raw/2026-10-07…raw/2026-11-25)


**Added 2026-11-24, counting 2026-11-24, and the gap this page flagged is closed for the intraday measure.**

Carry legs — a sell whose matched buy is from an earlier session, on a contract that has not reached expiry — go
to **+$12,987.83** over **113** contracts and **42** legs across **18** closing sessions, **7** of them positive.
This session contributes one leg, one contract, **+$40.00**. Nothing is carried out of it, so the next session
starts with no carry for the first time since 2026-11-17 and the measure pauses there.

**The intraday later-dated book is now computed over every compiled raw day: 36 strikes, 254 contracts, 28 green,
+$2,027.00.** The 2026-11-17 reading of **25 strikes, 195 contracts, 22 green, +$2,347.00** stopped at
2026-11-13, and this page has since said that folding 2026-11-16 to 2026-11-20 into it was work for a session
with the time for it. The three sessions that had positions on this measure are 2026-11-20 **-$588.00** (2
strikes, 14 contracts, 0 green), 2026-11-23 **+$64.00** (1, 3, 1) and 2026-11-24 **+$204.00** (8, 42, 5). The
method reproduces the earlier figure exactly at 2026-11-13, so the series is continuous.

The book stays the consistently positive part — **28 green of 36** — but it is **$320.00** below its 2026-11-13
peak, and both of its losing sessions are in the last three weeks: QQQ 11-18 700C **-$1,925.00** (2026-11-13) and
the 2026-11-20 pair **-$588.00**. Against the same-day book at **-$1,550.00** over **70** strikes the spread is
**$3,577.00**, narrower than the **$4,162.00** recorded on 2026-11-13. Tenor remains the most durable cut this
wiki has; it is no longer widening. See [[setups/zero-dte-scalp]].
(Verified: computed over raw/2026-10-07…raw/2026-11-24; carry legs computed over data/fills/2026-10.json and
data/fills/2026-11.json)

**Added 2026-11-24, counting 2026-11-23.** Overnight holding of later expiries, measured as carry legs — a sell
whose matched buy is from an earlier session, on a contract that has not reached expiry — now stands at
**+$12,947.83** over **112** contracts and **41** legs across **17** closing sessions, **6** of them positive.
This session alone is **+$14,931.00** over **18** contracts and **5** legs. Without it the record is
**-$1,983.17** over **94**, which is what every earlier reading of this page described. A single gap moved the
cumulative figure by **$14,931.00** and flipped its sign, so the carry's expectancy is not estimable from
seventeen sessions: the distribution has one leg that is **6.7×** the largest of the other sixteen sessions
(**+$7,054.00**, NVDA 11-25 145C, against **+$1,057.00**, NVDA 11-18 185C on 2026-11-11), and the worst is **-$2,125.00**
(TSLA 11-11 425C, 2026-11-04).

The prior counts on this page are not restated here. The swing taxonomy they use — whole-life results per
strike, counted as five swings of which four closed — was last computed on 2026-11-17 against raw days through
2026-11-13, and the sessions 2026-11-16 to 2026-11-20 were never folded into it. The carry-leg measure above
covers every session in both shards and is the one this update extends; re-deriving the whole-life swing count
over the gap is work for a session with the time for it.
(Verified: computed over data/fills/2026-10.json and data/fills/2026-11.json)

Seen four times on 19 compiled days, and **all four are closed**: TSLA 10-16 400C **+$753.00**, TSLA 10-23 410C
**-$40.00**, TSLA 10-23 387.5C **-$385.00** and GOOG 11-20 375C **-$124.00** over their whole lives, so **1 winner
of 4** and **+$204.00** together. No fifth swing has been opened. The page still rests entirely on the single large
winner of 2026-10-09 and has lost on all three positions since. **No position is open** anywhere in October after
2026-10-30 or in November after 2026-11-02, so nothing has been held overnight since the week of 2026-10-26.

Distinct from the four swings, **fifteen** later-dated contracts have now been opened and closed inside a single
session — TSLA 10-09 380C, TSLA 10-23 400C twice, MSFT 10-21 532.5C, SPY 10-23 768C and 766C, AAPL 10-30 350C, SPY
10-28 764C, SPY 10-30 766P, TSLA 11-06 410C, SPY 11-02 765C, SPY 11-03 760C, TSLA 11-04 412.5C, TSLA 11-06 425C and
TSLA 11-13 430C — returning **+$1,972.00** over the fifteen with **14** green. They outnumber the swings nearly
four to one and are the only part of the later-dated book that is consistently positive: **+$1,972.00** scalped
against **+$204.00** swung, on far less capital at risk per contract. **Seven** of the fifteen are TSLA and
**six** SPY; the TSLA seven carry **+$1,125.00** of the **+$1,972.00**, and three of those seven are from
2026-11-02 alone.

Against both, same-day strikes round-tripped in equal size now return **-$154.00** over 53 strikes, so as of
2026-11-02 the intraday later-dated book is ahead of the 0DTE book on realized cash for the first time — the
reverse of what this section recorded through 2026-10-30. Overnight holding of any tenor cost **-$1,694.67**
across October over 23 carry events; November has recorded none.
See [[mistakes/overnight-0-1-dte]].
(Verified: computed over raw/2026-10-07…raw/2026-11-02; whole-life and carries computed over
data/fills/2026-10.json; open positions computed over data/fills/2026-10.json and data/fills/2026-11.json)

**Added 2026-11-17, counting 2026-11-10 to 2026-11-13.** The swings become **5**, of which **4 are closed** and
**2 green**: TSLA 10-16 400C **+$753.00**, TSLA 10-23 410C **-$40.00**, TSLA 10-23 387.5C **-$385.00**, GOOG
11-20 375C **-$124.00** and NVDA 11-18 185C **+$1,112.00**, together **+$1,316.00**. The page no longer rests on
the single 2026-10-09 winner, but it now rests on two, and the three losses between them are unchanged. **Three
further swings are open** as of 2026-11-13 and are excluded.

The intraday later-dated book, still the consistent part, goes to **25** strikes, **195** contracts, **22** green,
**+$2,347.00**. The ten added this week returned **+$375.00** with **8** green, and the whole of the shortfall
against the previous reading is one strike: QQQ 11-18 700C at **-$1,925.00**, the first intraday later-dated
position to lose more than **$220.00**. Without it the ten returned **+$2,300.00**.

Against the same-day book the gap has widened sharply. 0DTE round trips now stand at **-$1,815.00** over **61**
strikes while intraday later-dated strikes stand at **+$2,347.00** over **25** — a **$4,162.00** spread, against
the **$2,126.00** spread recorded on 2026-11-02, on roughly a third as many positions. Tenor remains the most
durable cut this wiki has, and it survived the worst session compiled.
See [[setups/zero-dte-scalp]] and [[mistakes/overnight-0-1-dte]].
(Verified: computed over raw/2026-10-07…raw/2026-11-13; whole-life, carries and open positions computed over
data/fills/2026-10.json and data/fills/2026-11.json)

## What to do about it
Proposals only, for the Friday tune. **One position is not a strategy** and the sample here is a single contract in a
rising TSLA, so nothing about expiry choice is established. What the week does establish is that the result was
dominated by the one trade that was not 0DTE, which the same-day totals hide.

1. Keep realized result bucketed by days-to-expiry at first trade, so the comparison builds on more than one
   contract. (Verified: computed over raw/2026-10-07…2026-10-09)
2. Note that the exits here were not obviously early or late: 3 of the 4 sells saw TSLA continue up afterwards, but
   the net move across the four was -0.85. (Verified: raw/2026-10-09.json)
3. Do not read this as "hold longer" applied to the 0DTE book: those contracts expire the same day, so the choice is
   not available to them. The question is which book gets the size, and three days cannot answer it.
4. **Added 2026-11-02: give the intraday later-dated book its own page or its own count, because it is no longer
   a footnote.** Fifteen positions, **14** green, **+$1,972.00**, against four swings at **+$204.00** and a 0DTE
   book at **-$154.00**. It is described here as "not this setup" and its results are sent to the day pages, which
   means the one consistently positive part of the book has no page of its own.
   (Verified: computed over raw/2026-10-07…raw/2026-11-02)
5. **Added 2026-11-02: separate tenor from holding time before crediting either.** All four of this session's
   later-dated winners were closed inside **43 minutes** and none was held overnight, so what they share with the
   0DTE losers is the holding period and what differs is the expiry. The testable number is result per contract
   against days-to-expiry at first fill, holding time held constant, which proposal 1 already asks for and
   fifteen positions can now start to answer. (Verified: raw/2026-11-02.json)
