# Overnight 0–1 DTE

Leaving a contract open overnight when it expires that day or the next. The position has one session left to work
and no time value to fall back on, so an open that gaps the wrong way takes most of the premium before any decision
can be made. It is distinct from [[setups/later-expiry-swing]], where the hold is the point; here the hold is what
is left after a scalp was not finished.

## Evidence



- **2026-12-31: the carry the page flagged on 2026-12-30 resolved, and it resolved in the carry's favour by
  two seconds.** The **two TSLA 12-31 390C** left open at the 12-30 close were **0 DTE** at this open and went
  out at **2.27** and **2.51** at **09:30:12** and **09:30:13** — **the first two fills of the session, for
  $478.00.** **TSLA closed 389.78 and the strike settled at $0.00, 0.22 out of the money**, so **the overnight
  risk this page exists to record was real and the entire $478.00 was recovered only because the position was
  closed on the bell rather than held.** **The whole three-session trade, opened 2026-12-29, returned
  +$567.00.** **The page's 2026-12-30 warning that the contracts carried "no time value to fall back on" was
  correct on the facts — TSLA traded at or above 390 in 48 minutes of the session and still settled below it —
  and the decision the 12-30 page proposed, a recorded decision rather than a default carry, is what the open
  bell delivered.** **The session ended flat on all four strikes, so nothing is carried into the next one and
  the page has nothing open to track for the first time in three sessions.** (Verified: raw/2026-12-31.json;
  TSLA 2026-12-31 bars, session high 393.19 at 15:35, 15:59 close 389.78, 48 minutes with high ≥ 390; computed
  over raw/2026-12-29.json, raw/2026-12-30.json; net open contracts computed over data/fills/2026-12.json)
- **2026-12-30: the page fires for the first time in thirteen compiled sessions, on the position it named a day
  in advance.** The 2026-12-29 entry below wrote that it "fires at the 2026-12-30 close if the 390C is still
  open". **It is open: two contracts of TSLA 12-31 390C, and 12-31 is the next session — 1 DTE.** One contract
  is 2026-12-29's **2.35** buy, carried a second night; the other is from this session's nine buys against eight
  sells. **TSLA closed 387.41, leaving the strike 2.59 out of the money**, and **the session high of 390.50 means
  the contracts traded through their own level intraday and were not sold there.** **TSLA 01-04 395C also stays
  open — one contract at 2.60 from 2026-12-29, 9.59 out of the money — but at five sessions out it does not fire
  this page**; it belongs to [[setups/later-expiry-swing]]. **The open book is three contracts against zero for
  the five sessions before 2026-12-29**, and this is the first 0–1 DTE carry the page has recorded since its
  October events. (Verified: raw/2026-12-30.json; TSLA 2026-12-30 bars, 15:59 close 387.41, session high 390.50;
  net open contracts computed over data/fills/2026-12.json)

- **2026-12-29: the book carried two contracts overnight for the first time since 2026-12-11, and neither is
  0–1 DTE yet.** **TSLA 12-31 390C** (**2.35**) and **TSLA 01-04 395C** (**2.60**) were bought and not sold,
  **$495.00** of cost. By this page's test — expiring that day or the next — **neither fires**: the next session
  is 2026-12-30 and the nearer strike expires 12-31, **two** sessions out. **It fires at the 2026-12-30 close if
  the 390C is still open**, which is the first time the page has had a position to watch in **12** compiled
  sessions. **TSLA closed 384.08, so both carried strikes are out of the money — 5.92 and 10.92 — and the
  overnight is being taken on positions that are currently worthless at expiry.** (Verified: raw/2026-12-29.json;
  TSLA 15:59 close 384.08 from the 2026-12-29 bars)

- **2026-12-16: a third frozen session, and the page still has nothing open to lose.** The book has carried
  **zero** contracts since it closed flat on 2026-12-11, so none of the three frozen pages costs a settlement
  outcome. **The November freeze cost three; this one costs none, and the only difference is what the book was
  carrying when the export stopped.** 2026-12-17 is deferred and the book is still flat going into it.
  (Verified: net open contracts computed over data/fills/*.json; raw/2026-12-16.json)
- **2026-12-15: second blank session of the gap, and its first compile is already `--final`.** No deferral run
  reached it, because no run fired on 2026-12-16 or 2026-12-17. Nothing was at expiry, so the page is unmoved.
  (Verified: git log of main, read 2026-12-18; net open contracts computed over data/fills/*.json)
- **2026-12-14: unmoved, and the flat book is now four compiled sessions old.** The 2026-12-11 reading closed
  with "nothing unscored going into 2026-12-14"; this page confirms it — **0** fills, **0** open contracts,
  **$0.00** of basis. **The flat-to-flat state that began on 2026-12-10 has survived the whole export gap,
  which is the one thing that makes this freeze cheap.**
  (Verified: raw/2026-12-14.json; net open contracts computed over data/fills/*.json)
- **2026-12-11: nothing carried in, nothing carried out, and the page is unmoved for the first time since
  2026-12-01.** The book opened flat, the session's **25** contracts were bought and sold inside it, and it
  closed flat — **the second consecutive session to end with no open position**. Realized and cash were both
  **-$359.00**, with no gap between them, which is what a flat-to-flat session looks like on this page.
  **The 2026-12-10 reading asked that this page stop leading the day pages once the carry went to zero; this
  is the first session where there was nothing here to report at all.**
  (Verified: raw/2026-12-11.json, raw/2026-12-10.json)
- **2026-12-10: the 2026-12-09 carry closed for -$262.00 — 80.4% of basis returned, and the book that
  replaced it is empty.** Both **events** and all **eight** contracts closed: **$1,337.00** of basis returned
  **$1,075.00**, against **93.9%** one session earlier and **87.5%** before that, so **the run of improving
  recoveries has broken at two**. The two events split sharply: TSLA 12-11 365C returned **$915.00** on
  **$761.00**, **120.2%** and **+$154.00** — the 2–4 day bucket's **seventh** green event in **23** — while NVDA 12-11 140C returned **$160.00** on **$576.00**, **27.8%** and **-$416.00**, **the
  worst recovery any event on this page has produced**.
  (Verified: raw/2026-12-09.json, raw/2026-12-10.json)

  **The two events were handled in opposite ways and the results follow the handling, not the underlying.**
  The TSLA four were scaled out in four fills 09:40:43–09:41:04 at **2.27**, **2.27**, **2.28** and **2.33**,
  part of a seven-fill unwind that ran to **2.56**; the NVDA four were sold with four contracts bought that
  morning in **one** fill of eight at **0.40** at 09:35:06, **23.1%** under the cheapest lot in it. **The
  carried leg that was sold piece by piece made money and the one that left in a block lost 72.2% of its
  basis.** See [[mistakes/dump-below-the-ladder]]. (Verified: raw/2026-12-10.json)

  **The open book against the next session is nothing — zero contracts, $0.00 — for the first time since
  2026-12-02.** The session closed a carried book and opened none, so the entry-timing restriction this page
  proposed has nothing to permit or block, and the basis series over five closings reads **$4,749.00**,
  **$4,338.00**, **$3,686.00**, **$1,337.00**, **$0.00**. **This page's subject has, for now, stopped
  happening.** (Verified: computed over raw/2026-12-04…raw/2026-12-10)

- **2026-12-09: the 2026-12-08 carry closed for -$225.00 — 93.9% of basis returned, the best figure the page
  records, and its second consecutive near-whole recovery.** All **17** contracts and all **five** events
  closed: **$3,686.00** of basis returned **$3,461.00**, against **87.5%** one session earlier and **24.5%**
  two. By event — NVDA 12-11 135C **three** contracts **+$404.00**, AMD 12-11 460C **one** **+$95.00**, NVDA
  12-18 140C **two** **+$120.00**, TSLA 12-31 420C **three** **-$200.00**, TSLA 12-11 380C **eight**
  **-$644.00**. **Three of the five events are green**, the best event ratio the page has recorded, and the one
  large loss is the one strike that was dumped **15.6%** below its own floor.
  See [[mistakes/dump-below-the-ladder]]. (Verified: raw/2026-12-09.json, raw/2026-12-08.json)

  **The carry was not liquidated into the open this time, and it made no difference.** Only **two** strikes and
  **five** contracts left before 09:45; the rest went at 09:44:26, 10:03:56, 10:43:01 and 14:17:37, the last of
  them nearly five hours after the bell. The book still returned **93.9%**, and measured against each strike's
  own best fill of the session it gave up **$65.00** — **1.9%**. **Two sessions running, the exits have not
  been the problem on this page.** See [[what-ifs/open-bell-liquidation]].
  (Verified: computed over raw/2026-12-09.json)

  **The new open book is the page's smallest in a month, and the first assembled in the last hour of a session.**
  **Eight** contracts, **$1,337.00**, **two** events, both at **two** days out: NVDA 12-11 140C **four**
  (**$576.00**) and TSLA 12-11 365C **four** (**$761.00**). The basis is down **63.7%** from **$3,686.00** and
  **69.2%** from the record **$4,338.00**. **But seven of the eight contracts were bought at or after 14:00 and
  five at or after 15:00**, against **15** of **17** bought before noon one session earlier — so the
  entry-timing restriction this page has proposed would have permitted **$168.00** of the **$1,337.00**, the
  single contract bought before noon. The one behaviour that improved on 2026-12-08 has fully reversed.
  (Verified: computed over raw/2026-12-09.json)

- **2026-12-08: the 2026-12-07 carry closed for -$543.20 — 87.5% of basis returned, against 24.5% one session
  earlier, and the page's first carry that came back nearly whole.** All **24** contracts and all **eight**
  events closed: **$4,338.00** of basis returned **$3,794.80**. **Sixteen** of the **24** went before 10:00 and
  the last at 12:11:23. By event — SPY 12-11 735C **three** contracts **+$123.00**, SPY 12-11 740C **three**
  **+$65.00**, SPY 12-10 730C **two** **+$30.00**, NVDA 12-11 135C **one** **-$20.00**, TSLA 12-11 400C **two**
  **-$150.20**, NVDA 12-18 148C **seven** **-$169.00**, TSLA 12-09 380C **one** **-$178.00**, NVDA 12-11 140C
  **five** **-$244.00**. **Three of eight green, the page's best count on a closed carry.**
  (Verified: raw/2026-12-07.json, raw/2026-12-08.json)

  **The comparison with the 2026-12-04 carry is the reading, and the difference is tenor, not exit skill.** That
  book was **18** contracts, **$4,749.00**, **-$3,585.00**, and **five** of its strikes carried **0–1** days to
  expiry. This one was **24** contracts at **$4,338.00** with **nothing** nearer than two days, and it lost
  **15.1%** of basis against **75.5%**. Both were liquidated into the first minutes of the session and both gave
  up almost nothing against their own best fills — **$20.00** and **$40.00**. **What separated them was how much
  time the contracts had left when the hold was taken, which is the cut this page was built on and the one the
  previous reading had set aside.** (Verified: computed over raw/2026-12-04.json, raw/2026-12-07.json,
  raw/2026-12-08.json; see [[what-ifs/open-bell-liquidation]])

  **The new carry reverses the entry-timing pattern as well: 17 contracts, $3,686.00, and 15 of the 17 bought
  before noon.** **Five** events — AMD 12-11 460C **one** (**$325.00**), NVDA 12-11 135C **three**
  (**$806.00**), TSLA 12-11 380C **eight** (**$1,292.00**), NVDA 12-18 140C **two** (**$670.00**) and TSLA 12-31
  420C **three** (**$593.00**). **Three** events at **2–4** days over **12** contracts (**$2,423.00**) and
  **two** at **5+** days over **five** (**$1,263.00**); **no 0–1 DTE contract was carried for a sixth
  consecutive session.** Only the **two** TSLA 12-11 380C contracts at 12:15:07 (**$250.00**) were bought at or
  after noon, against **20** of **24** one session earlier, and **none** came after the session's last sale.
  **The entry-timing restriction the previous reading argued for would have permitted this carry almost
  entirely — and it is the one the page has no complaint about yet.** Scoring waits on the next session that can
  see these closed. (Verified: computed over raw/2026-12-08.json)

- **2026-12-07: the 2026-12-04 carry is closed and it cost -$3,585.00 — the largest carry loss the page holds,
  by 5.56×, and 89.8% of the session that absorbed it.** The previous largest was 2026-10-22's book, closed the
  next session for **-$645.00**. All **18** contracts came back: **$4,749.00** of basis returned **$1,164.00**. By event — SPY 12-08 735C **11** contracts, **-$1,756.00**; TSLA 12-07 415C **two**,
  **-$704.00**; AMD 12-07 470C **two**, **-$612.00**; NVDA 12-18 148C **two**, **-$225.00**; NVDA 12-07 139C
  **one**, **-$288.00**. The receiving session realized **-$3,993.00** in all, so everything it opened and
  closed itself came to **-$408.00**: the carry is the session.
  (Verified: raw/2026-12-04.json, raw/2026-12-07.json)

  **The three same-day-expiry events are the clean result, and they are near-total losses.** AMD 12-07 470C,
  TSLA 12-07 415C and NVDA 12-07 139C were **five** contracts bought in the last seven minutes of 2026-12-04
  for **$1,628.00** and sold at **0.04**, **0.03** and **0.10** in the first four minutes of expiry day for
  **$24.00** — **98.5%** of the basis gone, **-$1,604.00**. Every one was far out of the money at the open
  (AMD **424.61** against **470**, TSLA **362.42** against **415**, NVDA **128.42** against **139**), so no exit
  decision is available to blame: the position was lost while it was being held.
  (Verified: raw/2026-12-04.json, raw/2026-12-07.json)

  **The one-day event is the costliest and the only one with a real exit.** SPY 12-08 735C's **11** contracts,
  **$2,406.00** of basis at **2.19** average, were sold in a single fill at **0.5909** fifty-five seconds into
  the session, **63.1%** below the **1.60** floor of the lots it closed. SPY then rose to **725.64** inside half
  an hour — still **9.36** under the strike. Holding would not have rescued it either, which is the point: by
  the open the only question left was how much of **$2,406.00** came back.
  (Verified: raw/2026-12-07.json)

  **Scored by tenor, the bucket this page is named for finally takes an entry.** The **2–4** day bucket closes
  **four** events over **16** contracts for **-$3,360.00**, and the **5+** bucket closes **one** event over
  **two** contracts for **-$225.00**. Both were opened on 2026-12-04 after 15:50.
  (Verified: raw/2026-12-04.json, raw/2026-12-07.json)

- **2026-12-07 also carried out 24 contracts at $4,338.00 — the most contracts the journal records, and 20 of
  them were bought after noon.** Past 2026-12-04's **18** at **$4,749.00**: **six** more contracts for
  **$411.00** less basis. By tenor from the carry date: **2–4 days**, **seven** events over **17** contracts at
  **$3,084.00** — NVDA 12-11 140C **five** at **$994.00**, SPY 12-11 735C **three** at **$510.00**, SPY 12-11
  740C **three** at **$240.00**, SPY 12-10 730C **two** at **$548.00**, TSLA 12-11 400C **two** at **$241.00**,
  NVDA 12-11 135C **one** at **$315.00**, TSLA 12-09 380C **one** at **$236.00**;
  **5+ days**, one event, NVDA 12-18 148C **seven** contracts at **$1,254.00** (11 DTE). **Thirteen** of the
  **24** were bought after the session's last sale at 12:50:44, for **$2,147.00**, and the final fill of the day
  — SPY 12-11 740C at **0.75** at 14:45:10 — is a carried one.
  (Verified: computed over raw/2026-12-07.json)

  **No same-day or one-day position was carried for the fifth session running**, and the nearest expiry in the
  book is **two** days out. That streak now covers the two largest carries the page has recorded, which is the
  awkward part: the tenor rule this page proposed is being kept while the carry itself grows.
  (Verified: raw/2026-12-07.json)

- **2026-12-04: five events, 18 contracts, $4,749.00 of basis carried into the weekend — the largest carry the
  journal records, and ten of the eighteen were bought after 15:30.** 2026-11-20 carried the same **18**
  contracts but at **$3,180.00** of basis. By tenor from the carry date: **2–4 days**, four events over **16**
  contracts — SPY 12-08 735C **11** contracts at **$2,406.00** (4 DTE), AMD 12-07 470C **two** at **$620.00**,
  TSLA 12-07 415C **two** at **$710.00**, NVDA 12-07 139C **one** at **$298.00** (3 DTE each); **5+ days**, one
  event, NVDA 12-18 148C **two** contracts at **$715.00** (14 DTE). No same-day or 1 DTE position was carried —
  every 12-04 expiry was closed — so this page's own bucket takes no new event for the fourth session running.
  All five events are open at the time of writing and score nothing yet.
  (Verified: raw/2026-12-04.json)

  **This is the fourth session with closing-minutes buys held overnight and by far the largest.** 2026-10-22
  bought **seven** TSLA 10-23 387.5C in the last four minutes, 2026-10-29 **one** SPY 10-30 770C at 16:01:36,
  2026-12-01 **two** NVDA 12-04 160C at 15:58:55–15:58:56 — that last one cost **-$310.00** of the
  **-$480.00** the carry lost. Here it is **ten** contracts for **$2,490.00**: AMD, TSLA 12-07 and NVDA 12-07
  entirely (**five** contracts, **three** underlyings, 15:53:02–15:59:30) plus **five** SPY 12-08 735C adds at
  **1.76**, **1.76**, **1.80**, **1.70** and **1.60**, the last at 16:07:30.
  (Verified: raw/2026-12-04.json, raw/2026-12-01.json)

  **The session's last sale was at 11:52:09.** Everything after it — **13** fills, **14** contracts,
  **$3,486.00** — was buying, over four hours fifteen minutes, with nothing sold against it. The carry is
  therefore not what was left over from a scalp; it is a position opened across the afternoon and finished at
  the bell. The specific thing this page has warned about twice is now the whole of the afternoon.
  See [[days/2026-12-04]]. (Verified: computed over raw/2026-12-04.json)

- **2026-12-03: nothing carried out, for the first time in four sessions.** All **five** strikes ended flat at
  10:42:16 and no event opens against 2026-12-04. The session realized **+$636.00**.
  See [[days/2026-12-03]]. (Verified: raw/2026-12-03.json)

- **2026-12-02: the 3 DTE carry opened on 2026-12-01 closed for -$480.00, and the two 15:58 adds are most of
  it.** The **three** NVDA 12-04 160C contracts came in at **$915.00** of basis and went out at **1.45** inside
  the morning's **14**-contract sell, returning **$435.00**. NVDA had closed **156.635** on 2026-12-01 and
  **151.83** here. The **two** contracts bought at **3.00** at 15:58:55 and 15:58:56 — the previous page flagged
  them as a late add to a position about to be carried — account for **-$310.00**; the **3.15** contract from
  13:41:37 for **-$170.00**. The strike's own trading inside 2026-12-02 made **+$19.00**, so the carry is the
  whole of its **-$461.00**. A **2–4** day expiry gave no more protection than a 0–1 DTE carry would have:
  **8.17** out of the money at the close with two days left. See [[days/2026-12-02]] and
  [[mistakes/deep-ladder]]. (Verified: raw/2026-12-01.json, raw/2026-12-02.json, bars present)

- **2026-12-01: no 0–1 DTE carry, and a 3 DTE carry opened at the bell.** The session closed its inherited book
  — **six** NVDA 01-15 190C contracts, **45** days out — into the morning gap and carried **three** NVDA 12-04
  160C contracts out at **$915.00** of basis, **three** days to expiry. Nothing of same-day or one-day tenor was
  left open, so this page's own bucket takes no new event for the second session running.
  **Two** of the three contracts were bought at **3.00** at 15:58:55 and 15:58:56, seconds before the close, so
  the carry was opened deliberately rather than left over from a scalp. That makes it the third session with
  closing-minutes buys held overnight, and the first at a tenor this page does not cover: 2026-10-22 bought
  **seven** TSLA 10-23 387.5C in the last four minutes and 2026-10-29 **one** SPY 10-30 770C at 16:01:36, both
  **1** DTE and both inside this page's bucket, against **3** DTE here. The distinction the page draws — the hold
  is the point, or the hold is what is left — reads as deliberate on all three, which is an argument against
  treating late buys as unfinished scalps. See [[days/2026-12-01]] and
  [[setups/later-expiry-swing]]. (Verified: raw/2026-12-01.json)

- **2026-11-24: no carry event, and the book went flat.** Twelve strikes were traded and all twelve closed, so
  nothing of any tenor was carried out — the first flat close since **2026-11-17** and the end of four consecutive
  sessions that carried risk. The session did hold **30** contracts of one-day-out NVDA calls at once (**11-25**
  strikes 157.50 to 165.00), which is the largest 0–1 DTE position compiled, and closed every one of them inside
  the session for **-$255.00**. Had they been carried they would have faced expiry the next day with NVDA at
  **155.48**, below all four strikes; nothing is claimed about the 2026-11-25 session, which this run cannot
  price. (Verified: raw/2026-11-24.json; open positions computed over data/fills/2026-11.json)
- **2026-11-20: SPY 11-20 729C, one contract carried into its own expiry day and sold for -84.9%.** Bought
  2026-11-19 at 12:15:57 at **1.99** and sold the next morning at 09:32:31 at **0.30**, **-$169.00** — the
  largest proportional loss on [[days/2026-11-20]] and a 1 DTE carry by the page's own definition. SPY closed
  **690.81** against the **729** strike, so the contract would have settled worthless: the carry cost
  **-$169.00** and the exit saved the remaining **$30.00**. (Verified: raw/2026-11-20.json; entry date computed
  over data/fills/2026-11.json)
- **2026-11-20: NVDA 01-15 190C, 8 contracts carried two nights into a -12.34% session.** The ladder was built
  2026-11-18 and 2026-11-19 from **2.42** down to **1.43**; one more was added at the open at **1.06** and all
  **9** were dumped at 09:45:06 at **0.90**, **-$639.00** on the session and **-$608.00** over the strike's whole
  life. At **56** DTE this is the longest-dated carry the page records, and it shows the 5+ bucket is not safe
  from the same mechanism — the position was abandoned on the morning after the carry, not held for the tenor it
  was bought for. See [[mistakes/dump-below-the-ladder]].
  (Verified: raw/2026-11-20.json; whole life computed over data/fills/2026-11.json)
- **2026-11-20 carried 18 contracts into the weekend on $3,180.00 of cost, the largest carry the page has
  recorded.** NVDA 01-15 175C (**4**, $699.00), NVDA 11-25 145C (**4**, $646.00), TSLA 12-04 400C (**4**,
  $982.00), SPY 11-25 725C (**4**, $655.00) and TSLA 11-25 385C (**2**, $198.00). Four of the five strikes were
  never sold at all during the session. **10** of the 18 expire 2026-11-25, **4** on 2027-01-15 and **4** on
  2026-12-04; all were out of the money at the close, by **$19.19** to **$54.01**. The export this run read ends
  2026-11-20T13:43:47, so no outcome is claimed. (Verified: raw/2026-11-20.json; open positions computed over
  data/fills/2026-11.json)
- **The three carries the 2026-11-17 update was waiting on are resolved, and none of them expired.** All three
  were closed on 2026-11-16, a page frozen blank: NVDA 11-18 180C took **4** more contracts at 1.22 → 1.04 and
  then **6** went out at **0.90** at 12:14:57; QQQ 11-18 695C's last contract was sold at **0.41** at 10:25:00
  against a **1.60**–**2.58** ladder; SPCX 11-20 150C took one add at **0.73** and both contracts were sold at
  **0.66** at 10:26:28, **-$116.00** over its life. [[weekly/2026-W47]] recorded the first two as "expired in a
  session frozen with no export" and the third as a risk that one run would decide; the export filed 2026-11-21
  shows all three were closed by hand four days earlier.
  (Verified: computed over data/fills/2026-11.json; [[weekly/2026-W47]])
- **2026-11-19: the last of the four contracts spent this session at 1 DTE, and the next run decides whether its
  expiry is recorded at all.** NVDA 11-18 180C (**2**) and QQQ 11-18 695C (**1**) expired in the previous
  session, frozen `--final` with no export. SPCX 11-20 150C (**1**) stood at **1** day to expiry here, down from
  **7** when bought on 2026-11-13, and expires 2026-11-20 — the day this run deferred and the next run freezes.
  All four are still open in the shard, which still ends **2026-11-13T15:51:46**; this Thursday added **0**
  fills. The gap behind it is **131.7** hours. If no export is filed before the next run, this carry event closes
  with **4** of **4** contracts unresolved on any page, and the uncountable-event note added on 2026-11-18 below
  becomes permanent for the whole event rather than three quarters of it.
  See [[days/2026-11-19]] and [[setups/later-expiry-swing]].
  (Verified: open positions and fill dates computed over data/fills/2026-11.json; raw/2026-11-19.json;
  Drive modifiedTime of the Raw Records exports, read 2026-11-21; docs/wiki.md, "Which day")
- **2026-11-18: three of the four contracts expired in this session and the outcome is permanently outside the
  record.** NVDA 11-18 180C (**2**) and QQQ 11-18 695C (**1**) reached **0** days to expiry here, SPCX 11-20 150C
  (**1**) reached **2**, and all four are still open in the shard, which still ends **2026-11-13T15:51:46**; this
  Wednesday added **0** fills. The 2026-11-16 and 2026-11-17 entries below both named this run as the last one
  that could record the resolution, because the day is written `--final` here. No export arrived — the newest is
  still **2026-11-15T16:23:09Z**, **107.7** hours before this run's fire time — so the carry that this page has
  tracked since 2026-11-13 closes with its result unknown rather than measured. It is not counted as a win or a
  loss in any figure on this page, and it never can be.
  See [[days/2026-11-18]] and [[setups/later-expiry-swing]].
  (Verified: open positions and fill dates computed over data/fills/2026-11.json; raw/2026-11-18.json;
  Drive modifiedTime of the Raw Records exports, read 2026-11-20; docs/wiki.md, "Which day")
- **2026-11-17: the same four contracts sat through a second uncovered session, this one at 1 DTE, and the expiry
  itself is outside the record.** NVDA 11-18 180C (**2**), QQQ 11-18 695C (**1**) and SPCX 11-20 150C (**1**) are
  still open in the shard, which ends **2026-11-13T15:51:46**; this Tuesday added **0** fills. The two 11-18
  strikes stood at **1** day to expiry here, down from **5** when bought, and SPCX at **3**, down from **7** —
  so three of the four contracts spent their last full session in exactly the tenor this page is about, having
  been opened outside it. They expired the next session, 2026-11-18, which this run deferred and the next run
  freezes `--final`. Nothing is claimed about the outcome: no export covers either day, and if none is filed
  before that run the resolution of **3** of the **4** contracts never reaches a page.
  See [[days/2026-11-17]] and [[setups/later-expiry-swing]].
  (Verified: open positions and fill dates computed over data/fills/2026-11.json; raw/2026-11-17.json;
  docs/wiki.md, "Which day")
- **2026-11-16: the same four contracts sat through a session the export does not cover, and their tenor halved
  while nobody was looking.** NVDA 11-18 180C (**2**), QQQ 11-18 695C (**1**) and SPCX 11-20 150C (**1**) are
  still open in the shard, which ends **2026-11-13T15:51:46**; this Monday added **0** fills, so the position is
  unchanged on the record. What did change is time: the two 11-18 strikes went from **5** days to expiry when
  bought to **2** at this session, and SPCX from 7 to **4**. A 5+ DTE carry is only a 5+ DTE carry on the day it
  is opened, and this page's tenor buckets are keyed on that day — three of these four contracts entered 0–1 DTE
  territory two sessions later without a single fill to mark it. Nothing is claimed about their outcome: the
  export for this session has not been filed. See [[days/2026-11-16]] and [[setups/later-expiry-swing]].
  (Verified: open positions and fill dates computed over data/fills/2026-11.json; raw/2026-11-16.json)
- **2026-11-13: four contracts went out over the weekend across three strikes, all 5+ DTE, and the export cannot
  say what happened.** NVDA 11-18 180C (**2**), QQQ 11-18 695C (**1**) and SPCX 11-20 150C (**1**) were open at
  the bell. The CSV this run read ends **2026-11-13T15:51:46**, so these are recorded as open, not as resolved,
  and nothing is claimed about their outcome. See [[days/2026-11-13]].
  (Verified: raw/2026-11-13.json; open positions computed over data/fills/2026-11.json)
- **2026-11-12 → 2026-11-13: the month's first 0–1 DTE carry, 1 contract, -$94.00, and the cheapest instance
  compiled.** NVDA 11-13 167.5C bought at **15:30:47** at **1.50**, twenty-six minutes before the close and with
  one day to expiry, went out the next morning at **09:41:34** at **0.56** inside the nine-contract dump that
  opened that session. The strike's whole life was **-$372.00**. It is the eighth event in this bucket and the
  fifth loser; at one contract it is also the smallest, which is the only reason it cost less than October's.
  See [[mistakes/dump-below-the-ladder]].
  (Verified: raw/2026-11-12.json, raw/2026-11-13.json; whole life computed over data/fills/2026-11.json)
- **2026-11-10 → 2026-11-11: 9 contracts of NVDA 11-18 185C, the largest carry compiled and the largest winner,
  +$937.55.** Eleven were bought 09:37:41–11:57:36 on 2026-11-10 from 3.75 down to 2.62; two were sold the same
  day and the other nine were left on. They were sold out 07:54:55–10:40:42 the next morning at 3.70–4.50,
  average **4.0944** against the **3.0527** average of the eleven, and the strike's whole life was
  **+$1,112.00**. The first fill, **2** contracts at **4.50**, came **before the open** and was the best of the
  nine. At **8** days to expiry this is a 5+ DTE carry and belongs beside [[setups/later-expiry-swing]], not in
  the 0–1 DTE bucket — the distinction this page has argued for since 2026-10-29 now has its clearest case.
  (Verified: raw/2026-11-10.json, raw/2026-11-11.json; carry and whole life computed over data/fills/2026-11.json)
- **2026-11-10: the carry itself was an unfinished ladder, which is the mechanism, not the decision.** Nine of
  the eleven contracts bought that session were still open at the bell, and the strike was never exited — there
  is no sell fill on it after 10:09:59. Adding down and then stopping is what produced the position.
  See [[mistakes/dump-below-the-ladder]]. (Verified: raw/2026-11-10.json)
- **2026-11-02: nothing carried in, nothing carried out, and the first session of November leaves this page
  empty.** All **12** strikes were net flat and the last fill of the day was at **12:39:28**, three hours and
  seventeen minutes before the **15:57** session end; the November shard holds **no** open position after the
  session. October ended flat as well, so no contract of any tenor has been held overnight since the night of
  2026-10-29 → 2026-10-30. The session still lost **-$522.00**, all of it inside the day, which is the point of
  separating this page from the scalp: flat at the bell removes this cost and no other.
  See [[setups/zero-dte-scalp]]. (Verified: raw/2026-11-02.json; open positions computed
  over data/fills/2026-11.json)
- 2026-10-29 → 2026-10-30: **5** contracts, **-$605.00**, the largest carry cost compiled. SPY 10-30 770C, **2**
  contracts at average **1.25**, went out at **0.08** for **-$234.00**; TSLA 10-30 410C, **3** contracts at
  average **1.2867**, went out at 0.07, 0.05 and 0.03 for **-$371.00**. Both were closed inside the first **84
  seconds** of Friday and both strikes settled out of the money, by **$14.31** and **$10.17**, so the exits were
  right and the whole cost belongs to carrying. The two strikes stood at **+$139.00** and **-$71.00** on the legs
  that round-tripped on Thursday, so the carry is what made them losers: **-$192.00** and **-$305.00** all in.
  (Verified: raw/2026-10-29.json, raw/2026-10-30.json; carry and whole life computed over data/fills/2026-10.json)
- 2026-10-29: **the carried contracts were the late ones.** Of the ten TSLA 410 calls bought that session the
  three left on were bought at 15:26:06, 15:36:02 and 15:45:32 at 1.42, 1.26 and 1.18 — the three cheapest fills
  of the ten. The last SPY 770C buy was at **16:01:36**, after the bell, into a position already being closed.
  Adding down into the close is the mechanism; the carry is the consequence.
  (Verified: raw/2026-10-29.json)
- 2026-10-27 → 2026-10-28: **1** contract of NVDA 10-28 217.5C bought at **1.66** and sold next morning at
  **2.00**, **+$34.00**. The one 0–1 DTE carry in the compiled set that worked, and the smallest.
  (Verified: computed over data/fills/2026-10.json; raw/2026-10-27.json and raw/2026-10-28.json are frozen with
  no fills, so this carry has no day page)
- 2026-10-22 → 2026-10-23: **8** contracts of TSLA 10-23 387.5C left open for **$789.00** were sold at 09:30:02
  for **$144.00**, **-$645.00**. TSLA closed **$15.28** below the strike, so again the exit was right and the cost
  was the carry. (Verified: raw/2026-10-22.json, raw/2026-10-23.json)
- 2026-10-15 → 2026-10-16: **1** contract of TSLA 10-16 377.5C, **-$11.00**. 2026-10-06 → 2026-10-07: **5**
  contracts of TSLA 10-07 385C, **+$112.00**. 2026-10-01 → 2026-10-02: **2** contracts of META 10-02 750C,
  **+$131.00**. The three oldest instances, and the two winners are both from the first week of the month.
  (Verified: computed over data/fills/2026-10.json)

## Count so far


**Added 2026-12-14 → 2026-12-16: unmoved, across three sessions at once.** No event opened or closed in any of
the three, so the page stands exactly where the 2026-12-11 reading left it — **2–4 days** at **23** closed
events, **67** contracts, **7** green, **-$5,415.20**; **0–1 DTE** at **7** October events over **22**
contracts, **3** green, **-$984.00**; **5+ days** at **4** events, **14** contracts, **1** green,
**-$474.00**; **34** closed events, **103** contracts and **-$6,873.20** in total. **The open book is zero
contracts and $0.00 for a fifth consecutive compiled session.** The three sessions are frozen blank for want of
an export, not known to be flat, so this reading is what the record holds rather than what the account did.
(Verified: raw/2026-12-14.json, raw/2026-12-15.json, raw/2026-12-16.json; net open contracts computed over
data/fills/*.json; cumulative with the 2026-12-11 reading)

**Superseded below.** The reading that follows was computed through 2026-12-11.

**Added 2026-12-11: unmoved.** No event opened or closed, so the page stands exactly where the 2026-12-10
reading left it — **2–4 days** at **23** closed events, **67** contracts, **7** green, **-$5,415.20**; **0–1
DTE** at **7** October events over **22** contracts, **3** green, **-$984.00**; **5+ days** at **4** events,
**14** contracts, **1** green, **-$474.00**; **34** closed events, **103** contracts and **-$6,873.20** in
total. **The open book is zero contracts and $0.00 for a second consecutive session**, so there is nothing
unscored going into 2026-12-14.
(Verified: raw/2026-12-11.json; cumulative with the 2026-12-10 reading)

**Superseded below.** The reading that follows was computed through 2026-12-10.

**Added 2026-12-10, counting 2026-12-10, cumulative with the 2026-12-09 reading.** The two events carried out
of 2026-12-09 both closed: **2–4 days** goes to **23** closed events, **67** contracts, **7** green,
**-$5,415.20** (from **21** events, **59** contracts, **6** green, **-$5,153.20**). The **0–1 DTE** bucket is
unmoved at **7** October events over **22** contracts, green on **3**, net **-$984.00**, and **5+ days** is
unmoved at **4** events, **14** contracts, **1** green, **-$474.00**. The page in total is **34** closed
events, **103** contracts and **-$6,873.20**.
(Verified: raw/2026-12-09.json, raw/2026-12-10.json; cumulative with the 2026-12-09 reading)

**The session added -$262.00 over eight contracts, -$32.75 a contract — the page's third-mildest closing.**
The 2–4 day bucket's average goes from **-$87.34** to **-$80.82** a contract and its green count from **6** of
21 to **7** of 23. Against **-$199.17** a contract on 2026-12-04's book, **-$22.01** on 2026-12-08's and
**-$13.24** on 2026-12-09's, **the three-session improvement has reversed by one step**, and the four
closings the page can score per contract now read **-$199.17**, **-$22.01**, **-$13.24** and **-$32.75**.
(Verified: computed over raw/2026-10-07…raw/2026-12-10)

**The open book against the next session is $0.00 over zero contracts, and that is the reading that matters
more than the averages.** Nothing was carried out of 2026-12-10 — no event at 0–1 days, none at 2–4, none at
5+ — the first empty book since 2026-12-02 and the end of a run of **four** consecutive sessions that carried
something — 2026-12-04, 2026-12-07, 2026-12-08 and 2026-12-09. **The page should be re-read in a week rather than extended: on this evidence the behaviour has
stopped, and one empty session is not proof that it has.**
(Verified: computed over raw/2026-12-01…raw/2026-12-10)

**Superseded below.** The reading that follows was computed through 2026-12-09.


**Added 2026-12-09, counting 2026-12-09, cumulative with the 2026-12-08 reading.** **The second consecutive
near-whole recovery, and the 2–4 day bucket's second improvement running.** The five events carried out of
2026-12-08 all closed: **2–4 days** goes to **21** closed events, **59** contracts, **6** green,
**-$5,153.20** (from **18** events, **47** contracts, **4** green, **-$5,008.20**), and **5+ days** to **4**
events, **14** contracts, **1** green, **-$474.00** (from **2**, **nine**, **0** and **-$394.00**). The **0–1
DTE** bucket is unmoved at **7** October events over **22** contracts, green on **3**, net **-$984.00**. The
page in total is **32** closed events, **95** contracts and **-$6,611.20**.
(Verified: raw/2026-12-08.json, raw/2026-12-09.json; cumulative with the 2026-12-08 reading)

**The session added -$225.00 over 17 contracts, -$13.24 a contract — the mildest carry the page has closed.**
The 2–4 day bucket's average goes from **-$106.56** to **-$87.34** a contract and its green count from **4** of
18 to **6** of 21; the 5+ bucket takes its first green event. Against **-$199.17** a contract on 2026-12-04's
book and **-$22.01** on 2026-12-08's, **the trend across three closings is unambiguous even though the bucket is
still red overall**. (Verified: computed over raw/2026-10-07…raw/2026-12-09)

**The open book against the next session is $1,337.00 over eight contracts — the smallest basis since
2026-11-24 and down 69.2% from the record.** **Two** events, both at **2–4** days, nothing at 0–1 and nothing
at 5+. **Seven** of the **eight** contracts were bought at or after 14:00 and **five** at or after 15:00, so the
entry-timing restriction this page proposed would have permitted **$168.00** of the **$1,337.00** — **12.6%**,
against **93.2%** of the previous book. **The book got smaller and later at the same time**, and the page now
has two separate things to watch rather than one.
(Verified: computed over raw/2026-12-09.json)

**Superseded below.** The reading that follows was computed through 2026-12-08.


**Added 2026-12-08, counting 2026-12-08.** **The 2–4 day bucket has its best session and the page's open book
falls for the first time in three.** The eight events carried out of 2026-12-07 all closed: **2–4 days** goes to
**18** closed events, **47** contracts, **4** green, **-$5,008.20** (from **11** events, **30** contracts, **1**
green, **-$4,634.00**), and **5+ days** to **2** events, **nine** contracts, **0** green, **-$394.00** (from
**1**, **two** and **-$225.00**). The **0–1 DTE** bucket is unmoved at **7** October events over **22**
contracts, green on **3**, net **-$984.00**. The page in total is **27** closed events, **78** contracts and
**-$6,386.20**. (Verified: raw/2026-12-07.json, raw/2026-12-08.json)

**The session added -$374.20 over 17 contracts to a bucket that had been losing -$154.47 a contract.** The 2–4
day bucket's average goes from **-$154.47** to **-$106.56** a contract, and its green count from **1** of 11 to
**4** of 18. One session has not reversed the bucket, but it is the first evidence in it that a 2–4 day carry
can come back: **-$22.01** a contract on this book against **-$199.17** on 2026-12-04's.
(Verified: computed over raw/2026-10-07…raw/2026-12-08)

**The open book against 2026-12-09 is $3,686.00 over 17 contracts — down from the record $4,338.00 over 24.**
**Five** events: **three** at **2–4** days over **12** contracts (**$2,423.00**) and **two** at **5+** days over
**five** (**$1,263.00**). **Fifteen** of the **17** were bought before noon and **none** after the last sale, so
the entry-timing restriction this page proposed would have permitted **$3,436.00** of the **$3,686.00**. The
basis is the **third**-largest the journal records and the contract count the **fourth**.
(Verified: computed over raw/2026-12-08.json)

**What this session does to the previous reading's finding.** That reading concluded the tenor split was no
longer where the loss sat and that entry timing was. This session carries both cuts the same way for the first
time: the carry it closed was later-dated **and** largely bought late, and it lost **15.1%** of basis; the carry
it opened is later-dated **and** bought early. **Neither cut is yet separated from the other, and the next
closed carry is the test** — if this book comes back whole, the two readings agree and nothing distinguishes
them. (Verified: computed over raw/2026-12-07.json, raw/2026-12-08.json)

**Four contracts of November basis are still open in the ledger and are not part of this.** NVDA 11-18 180C
(**two**), QQQ 11-18 695C (**one**) and SPCX 11-20 150C (**one**), **$640.00** in all, were bought on compiled
days and never sold; their expiries have passed, so they are expired lots rather than a carry, and the carry
figures above exclude them, as they did at the previous two readings.
(Verified: computed over raw/2026-10-07…raw/2026-12-08)

**Superseded below.** The readings that follow were computed through 2026-12-07.

**Added 2026-12-07, counting 2026-12-07.** **The 2–4 day bucket has its worst reading and the page's open book
is at a record.** The five events carried out of 2026-12-04 all closed: **2–4 days** goes to **11** closed
events, **30** contracts, **1** green, **-$4,634.00** (from **7** events, **14** contracts, **-$1,274.00**), and
**5+ days** opens its ledger at **1** closed event, **two** contracts, **0** green, **-$225.00**. The **0–1
DTE** bucket is unmoved at **7** October events over **22** contracts, green on **3**, net **-$984.00** — a
fifth consecutive session has carried nothing of same-day or one-day tenor.
(Verified: raw/2026-12-04.json, raw/2026-12-07.json)

**The open book against 2026-12-08 is $4,338.00 over 24 contracts — the largest contract count the journal
records, on $411.00 less basis than 2026-12-04's 18.** **Eight** events: **seven** at **2–4** days over **17**
contracts (**$3,084.00**) and **one** at **5+** days over **seven** (**$1,254.00**). **Twenty** of the **24**
were bought at or after 12:00 (**$3,665.00**) and **13** after the last sale at 12:50:44 (**$2,147.00**); the
only four bought before noon are NVDA 12-18 148C lots taken 09:32:19–09:38:13. Scoring waits on the next
session that can see these closed. (Verified: computed over raw/2026-12-07.json)

**What the first full scoring says about the page's proposal.** Every closed event of the two carries now on the
books was opened after 15:50 or after the session's last sale, and the combined result is **-$4,634.00** over
**30** contracts in the 2–4 day band against **-$984.00** over **22** in the 0–1 band the page was built around.
The tenor split is no longer where the loss is: **the timing of the entry is**. A restriction written on days to
expiry would have permitted all **18** of the 2026-12-04 contracts, and all **24** of 2026-12-07's.
(Verified: computed over raw/2026-10-07…raw/2026-12-07)

**Four contracts of November basis are still open in the ledger and are not part of this.** NVDA 11-18 180C
(**two**), QQQ 11-18 695C (**one**) and SPCX 11-20 150C (**one**), **$640.00** in all, were bought on compiled
days and never sold; their expiries have passed, so they are expired lots rather than a carry, and the carry
figures above exclude them, as they did at the previous reading.
(Verified: computed over raw/2026-10-07…raw/2026-12-07)

**Superseded below.** The readings that follow were written through 2026-12-04, before the carry was scored.

**Added 2026-12-04, counting 2026-12-04.** **The 0–1 DTE bucket is unmoved at 7 October events over 22
contracts, green on 3, net -$984.00** — a fourth consecutive session has carried nothing of same-day or one-day
tenor. The **2–4** day bucket stays at **7** closed events, **14** contracts, **1** green, **-$1,274.00**, and
opens **four** new events over **16** contracts at **$4,034.00** of basis; the **5+** day bucket opens **one**
event, **two** contracts, **$715.00**. Nothing closed this session, so no bucket's result moves.
(Verified: raw/2026-12-04.json)

**The open book against 2026-12-07 is $4,749.00 over 18 contracts, the largest the journal records.** The
previous largest was 2026-11-20's **18** contracts at **$3,180.00**. **Ten** of the **18** were bought after
15:30 for **$2,490.00** and **14** of the **18** after 12:00; the session's last sale was at 11:52:09. Scoring
waits on 2026-12-08's session, which is the first run that can see these closed.
(Verified: computed over raw/2026-12-04.json)

**Four contracts of November basis are still open in the ledger and are not part of this.** NVDA 11-18 180C
(**two**), QQQ 11-18 695C (**one**) and SPCX 11-20 150C (**one**), **$640.00** in all, were bought on compiled
days and never sold; their expiries have passed, so they are expired lots rather than a carry, and the carry
figures above exclude them. They are named here so a later reading does not count them twice.
(Verified: computed over raw/2026-10-07…raw/2026-12-04)

**Superseded below.** The readings that follow were written through 2026-12-03.
**Added 2026-12-03, counting 2026-12-02.** **The 2–4 day event the previous reading left open has closed, and it
closed red.** The **three** NVDA 12-04 160C contracts carried out of 2026-12-01 at **$915.00** of basis
(**3.15**, **3.00**, **3.00**) were closed on 2026-12-02 inside a **14**-contract sell at **1.45** at 10:11:41,
returning **$435.00** for **-$480.00**. That takes the 2–4 day bucket to **7** closed events, **14** contracts,
**1** green, **-$1,274.00**. The 0–1 DTE bucket is unmoved at **7** October events over **22** contracts, green
on **3**, net **-$984.00**. (Verified: raw/2026-12-01.json, raw/2026-12-02.json)

**Two of the three carried contracts were bought in the session's last two seconds.** The 2026-12-01 page
recorded **two** NVDA 12-04 160C bought at **3.00** at 15:58:55 and 15:58:56, seconds before the close, and
flagged them here. NVDA closed **156.635** that session and **151.83** the next: those two contracts alone
account for **-$310.00** of the **-$480.00**, and the third, bought at **3.15** at 13:41:37, for the remaining
**-$170.00**. The warning this page carried about late same-session adds to a carried position is the specific
thing that cost the money. (Verified: raw/2026-12-01.json, raw/2026-12-02.json)

**2026-12-03 opened no event.** The session ended flat on all five strikes, so nothing is carried into
2026-12-04 and the buckets above are complete as at the close of 2026-12-03.
(Verified: raw/2026-12-03.json)

**Superseded below.** The reading that follows was written while the event above was still open.

**Added 2026-12-01.** The 0–1 DTE bucket is unmoved: **7** carry events in October over **22** contracts, green
on **3**, net **-$984.00**. December opens a **2–4** day event — **three** NVDA 12-04 160C contracts, **$915.00**
of basis — which is open at the time of writing and so scores nothing; that bucket stands at **6** closed
events, **11** contracts, **1** green, **-$794.00** until it closes.
(Verified: raw/2026-12-01.json; October figures carried from the 2026-11-24 reading)

**The 5+ day bucket takes its first event since October and it is positive.** The **six** NVDA 01-15 190C
contracts closed here at **+$343.00** were bought **49** and **46** days before expiry, taking that bucket to
**11** events and **25** contracts. Recomputed from `raw/` alone the carry book across all tenors has now closed
**11** sessions, **5** of them positive, so the running claim that overnight holding has cost money across every
tenor needs its October basis restated against `raw/` before it is repeated: the two countings do not agree, and
this page has never recomputed its October figures from the raw days.
(Verified: raw/2026-12-01.json; computed over raw/2026-10-07…raw/2026-12-01)

**7** carry events in October over **22** contracts, green on **3**, for a net of **-$984.00**. The split is the
point: the three winners are **+$131.00**, **+$112.00** and **+$34.00** — **+$277.00** over **8** contracts — and
the four losers are **-$645.00**, **-$371.00**, **-$234.00** and **-$11.00**, **-$1,261.00** over **14**. No
winner has exceeded **$131.00** and two losers have exceeded **$230.00**, so the distribution is not symmetric
around a coin flip even though the count nearly is. The largest event by size, **8** contracts, is also the largest
loss, and the three biggest losers — **8**, **3** and **2** contracts — carry **-$1,250.00** of the **-$1,261.00**.

Against the other tenors: carries with **2–4** days left are **6** events, **11** contracts, **1** green,
**-$794.00**; carries with **5+** days are **10** events, **19** contracts, **2** green, **+$83.33**. Every bucket
is negative or near zero, and all tenors together are **-$1,694.67** over **23** events — so overnight holding has
cost money across the month regardless of expiry, and the 0–1 DTE bucket is simply where the single largest hits
are. (Verified: computed over data/fills/2026-10.json)

**November has recorded no carry of any tenor.** The month's only session with fills, 2026-11-02, ended with every
strike flat and nothing was carried into it, so the running figures above are still October's. The **five**
sessions compiled since — [[days/2026-11-03]], [[days/2026-11-04]], [[days/2026-11-05]], [[days/2026-11-06]] and
[[days/2026-11-09]] — are all frozen with no fills, so none adds a carry event nor rules one out: the shard holds
nothing for any of the five. A full week and a day have now been compiled without a single carry event recorded
either way.
(Verified: computed over data/fills/2026-11.json; raw/2026-11-03.json, raw/2026-11-04.json, raw/2026-11-05.json,
raw/2026-11-06.json, raw/2026-11-09.json)

**Added 2026-11-09: treat those five as unknown, not flat.** Of the eleven zero-manual pages compiled so far,
**six** have since received fills — **117** in all, including **5** on 2026-10-27 and **58** on 2026-10-28, both
of which were described as frozen on earlier pages and are not frozen any more. A page frozen blank has a better
than even record of later turning out to have traded, so the absence of a November carry event is an absence of
evidence here, not evidence of absence. The nine-day filing gap behind these five is the cause.
(Verified: computed over data/fills/2026-10.json, data/fills/2026-11.json and raw/2026-10-07…raw/2026-11-09;
Drive modifiedTime of the Raw Records export, read 2026-11-11)

**Added 2026-11-17: November has carries now, and the 2026-11-09 warning on this page was right.** The nine-day
filing gap closed on 2026-11-15 and brought **669** fills for 2026-11-03 to 2026-11-13. Three carry events fall in
the new window and **4** contracts are still open, so the earlier line that "November has recorded no carry of any
tenor" was an absence of evidence, exactly as the 2026-11-09 paragraph above predicted. It is not corrected here by
deletion but superseded: the shard now holds what those sessions did.

The **0–1 DTE** bucket becomes **8** events over **23** contracts, **3** green, **-$1,078.00** — October's seven
plus 2026-11-12 → 2026-11-13 at **-$94.00**. The split the page has tracked holds: no winner exceeds **$131.00**
and the losers now run **-$645.00**, **-$371.00**, **-$234.00**, **-$94.00** and **-$11.00**.

The **5+ DTE** bucket gains its largest and best instance, **+$937.55** on nine contracts, taking it from
**+$83.33** over 10 events to **+$1,020.88** over **11**, with **3** of 11 green. That bucket is no longer
"negative or near zero", and it is no longer carried by the single 2026-10-09 event: removing both the +$753.00 of
2026-10-09 and this one still leaves **-$669.67**, so the tenor reading is that 5+ DTE carries are bimodal — two
large winners and nine small losers — rather than profitable.

Across all tenors November's two **closed** carries are **+$843.55** over 10 contracts against October's
**-$1,694.67** over 23 events, which is the first positive month this page has recorded and rests on one event.
The four open contracts are deliberately excluded from every figure above.
(Verified: computed over data/fills/2026-10.json and data/fills/2026-11.json; raw/2026-11-10.json,
raw/2026-11-11.json, raw/2026-11-12.json, raw/2026-11-13.json)

**Added 2026-11-18: one carry event is now uncountable, and the page should say so permanently.** The 2026-11-13
carry of **4** contracts across three strikes is the only event in the compiled set whose resolution no page will
ever hold: **3** of the **4** expired in a session frozen `--final` with no export, and the fourth, SPCX 11-20
150C, expires 2026-11-20. Every bucket figure above therefore describes **23** October events plus November's two
closed carries and excludes this one, which is a gap in the evidence rather than a neutral result. The cause is
filing latency, not a trading decision: **107.7** hours between the newest export and this run.
(Verified: open positions computed over data/fills/2026-11.json; computed over raw/2026-10-07…raw/2026-11-18;
Drive modifiedTime of the Raw Records exports, read 2026-11-20)

## What to do about it
Proposals only, for the Friday tune; Ty decides.

1. **Treat "flat at the bell" as the measurement, not an aspiration, and count the exceptions per week.** Five of
   the month's twenty-three carry events fall on or after 2026-10-22, and the two most expensive are both in that
   window. (Verified: computed over data/fills/2026-10.json)
2. **Separate the add-down from the carry before judging either.** Add-down has not lost on a round trip in the
   compiled set, including the deepest one on 2026-10-30; what loses is the part of the ladder that never gets
   sold. The number worth keeping is contracts bought after 15:00 that were still open at the bell — on
   2026-10-29 that is **4** of the **5** carried. See [[setups/zero-dte-scalp]].
   (Verified: raw/2026-10-29.json, raw/2026-10-30.json)
3. **Do not read the exits as mistimed.** On all four losing events the strike settled out of the money, so
   selling at the open beat holding to expiry every time. The decision under review is the previous afternoon's,
   not the morning's. (Verified: computed over data/fills/2026-10.json)
4. **One bucket is not a verdict on tenor.** The 5+ DTE bucket is positive only because of one **+$753.00**
   event of **4** contracts closed on 2026-10-09; without it that bucket is **-$669.67** over **9** events.
   See [[setups/later-expiry-swing]]. (Verified: computed over data/fills/2026-10.json)
