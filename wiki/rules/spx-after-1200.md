# SPX after 12:00

Ty's rule, set 2026-10-24 from the 5A review of 19–23 Oct: no SPX entries at or after 12:00 ET. It runs as a
two-week trial, 23 Oct to 6 Nov 2026, with a P&L-by-time-bucket review on Sat 7 Nov, and the page flags it as
`spxpm` on any SPXW or SPX entry at or after 12:00. The older all-day `SPXW` flag stays. This page collects what
the rule would have caught, session by session, so the review has evidence rather than a recollection.
(Verified: work/261024-personal-rules/spec.md)

## Evidence



- **2026-12-31: nothing to catch, and nothing was eligible on either half of the test.** **No SPX or SPXW fill
  exists in the session**, and **no fill of any kind landed at or after 12:00** — the last of the **31** is
  **11:44:40**, and the whole session ran **09:30:12–11:44:40**, **2 hours 14 minutes 28 seconds** end to end.
  **The 12-30 entry below could still count two post-noon entries in another underlying; this one cannot, so it
  is the first session since the rule was set where neither the instrument nor the clock gives the rule
  anything to read.** **Second consecutive session with no SPX fill; 2026-12-29 had 24.** (Verified:
  raw/2026-12-29.json, raw/2026-12-31.json)
- **2026-12-30: nothing to catch, and for the first time the reason is that no SPX was traded at all.** All
  **25** fills of the session are **TSLA**, across four strikes, so the `spxpm` flag and the all-day `SPXW` flag
  both have an empty set. **Two entries did land after noon — 12:47:57 and 13:10:43, both TSLA 12-31 390C — and
  the rule does not reach them**, which is what a single-ticker session does to this page. **It is the second
  consecutive session the rule would have caught nothing**: 2026-12-29 had fourteen SPXW entries and every one
  was before 10:40. See [[days/2026-12-30]]. (Verified: raw/2026-12-30.json)

- **2026-12-29: SPX traded heavily and the rule had nothing to flag — every entry was before 11:00.** All
  **14** SPXW entries landed **10:01:02–10:39:08**, the latest **1 hour 21 minutes** inside the cutoff, across
  three strikes (7415C, 7425C, 7390P) for **-$385.00**. **The session's only entry at or after 12:00 is TSLA
  12-31 390C at 12:09:10, which the rule does not cover.** **This is the heaviest SPX session the page has
  recorded without a single flag**, and the SPX loss was taken entirely in the permitted window — **the rule
  would not have prevented any of it.** (Verified: raw/2026-12-29.json)

- **2026-12-11: no SPX traded, so the rule had nothing to flag or permit.** The session's **38** fills were all
  TSLA across **four** strikes; SPXW and SPX appear **nowhere**. The book has gone a single session without
  SPX — 2026-12-10 traded **31** SPXW fills — and **35** of the **47** compiled sessions have no SPX at all, so
  an absence is the page's normal case rather than a signal. **Recorded to keep the session-by-session
  collector complete; it moves no bucket.** (Verified: raw/2026-12-11.json; computed over
  raw/2026-10-07…raw/2026-12-11)
- **2026-12-10: no flagged entry at all, and the unflagged book lost -$2,930.00 — the rule's worst evidence to
  date.** SPXW traded **31** fills across **three** strikes and **every entry was before noon**: **25** buy
  fills over **27** contracts, 09:57:08 to 10:19:26, with the last sell at 10:31:04. **The rule would have
  permitted the whole session.** It lost **-$2,930.00**, **-$108.52** a contract — **the worst per-contract
  figure any unflagged session has produced** — and **80.8%** of the session's **-$3,626.00** realized result.
  (Verified: raw/2026-12-10.json)

  **Second consecutive session in which a 12:00 line blocks nothing that matters, and the first in which it
  blocks nothing at all.** On 2026-12-09 the rule would have stopped **35** entries losing **$6.52** a contract
  while permitting **four** that lost **$76.67**. Here there is nothing to stop: the session was over at
  10:31:09. **A restriction keyed to the hour of entry cannot reach a book that is built and abandoned inside
  34 minutes of the morning.** (Verified: raw/2026-12-09.json, raw/2026-12-10.json)

  **What the session does point at is depth and re-entry, not time.** The three strikes were laddered **nine**,
  **nine** and **three** deep and each was opened after the previous one was dumped — 7310C at 09:57:08 dumped
  at 10:02:42, 7300C opened **sixteen seconds** later and dumped twice, 7270C opened 48 seconds after that
  first 7300C dump. **-$2,950.00 of the -$2,930.00 is in the four dump fills**, so the ladders' own scalping
  made **+$20.00**. See [[mistakes/deep-ladder]] and [[mistakes/dump-below-the-ladder]].
  (Verified: computed over raw/2026-12-10.json)

- **2026-12-09: 35 flagged entries, the most of any session since the rule was written, and the rule would
  have blocked the cheaper mistake while permitting the dearer one.** SPXW traded **55** fills across **four**
  strikes for **-$535.00** of realized P&L, **39** of them entries: **35** at or after 12:00 over **35**
  contracts for **$4,515.00** spent, and **four** before noon over **four** contracts. Attributed per contract,
  the **35** flagged entries lost **-$228.33** (**-$6.52** a contract) and the **four** unflagged entries lost
  **-$306.67** (**-$76.67** a contract). **The flagged bucket is 11.8× better per contract than the one the
  rule permits.** (Verified: computed over raw/2026-12-09.json)

  **By strike, with every entry time.** SPXW 12-09 7350C — **nine** entries 11:37:08–14:00:33, **four** before
  noon and **five** after, **-$690.00**, the only strike the rule splits. SPXW 12-09 7325C — **two** entries
  12:39:49 and 12:59:58, **-$315.00**. SPXW 12-09 7275C — **18** entries 14:13:19–15:13:15, **+$455.00**, the
  session's most-worked strike and its best SPX result. SPXW 12-09 7260C — **10** entries 14:52:50–15:15:50,
  **+$15.00**. **The two strikes entered entirely after 14:00 are the two that made money; the two whose entries began
  before 13:00 lost -$1,005.00 between them.** (Verified: raw/2026-12-09.json)

  **This is the first session where the rule has a large flagged sample and a same-session control, and it
  fails on both.** 2026-12-01's **18** flagged entries were positive with no unflagged comparison worth the
  name; here the same session supplies both buckets, four hours apart, and the later bucket is the better one.
  **Across the two post-trial sessions with flagged entries the flagged bucket is +$761.67 over 53 entries and
  the unflagged bucket on those same two sessions is +$648.33 over 22** — the two buckets are within
  **$113.34** of each other, on evidence the rule predicted would be lopsided. See [[mistakes/dump-below-the-ladder]] for what the two
  losing strikes actually did. (Verified: computed over raw/2026-12-01.json, raw/2026-12-09.json)

- **2026-12-04: 66 entries, all unflagged, -$3,475.00 — the worst SPX session recorded, and the rule would again
  have changed nothing.** Four strikes, every entry before noon and the last at 11:28:03: SPXW 12-04 7420C
  **20** entries 09:34:32–09:45:04 for **-$3,585.00**, SPXW 12-04 7400C **18** entries 09:47:29–10:05:57 for
  **-$395.00**, SPXW 12-04 7390C **14** entries 10:21:58–10:58:34 for **-$300.00**, SPXW 12-04 7375C **14**
  entries 10:09:26–11:20:00 for **+$805.00**. That is **-$52.65** a contract, against 2026-12-02's
  **-$66.19**. **Two sessions running, the SPX book's record loss has been set entirely inside the window the
  rule protects** — and this one is **2.50×** the previous record. The damage was depth and exit price again:
  **20** contracts open at the worst of it and the whole position sold **25.0%** under its own floor.
  See [[days/2026-12-04]], [[mistakes/deep-ladder]] and [[mistakes/dump-below-the-ladder]].
  (Verified: computed over raw/2026-12-04.json)
- **2026-12-03: 4 entries, all unflagged, +$130.00 — the rule would have changed nothing.** SPXW 12-03 7410C was
  the session's only SPX strike: **four** entries 10:14:08–10:14:53 at **3.10**, **2.90**, **2.80** and **2.70**,
  all four exited 10:15:39–10:16:21 for **+$130.00**. Nothing was entered at or after 12:00 — the whole session
  ended at 10:42:16. See [[days/2026-12-03]]. (Verified: raw/2026-12-03.json)

- **2026-12-02: 21 entries, all unflagged, -$1,390.00 — the worst SPX session recorded, and every entry was one
  the rule permits.** Two strikes: SPXW 12-02 7450C took **18** entries 10:05:15–10:29:46 for **-$1,545.00**, and
  SPXW 12-02 7430C **three** entries 10:25:32–10:29:46 for **+$155.00**. **The rule has nothing to say about
  this session**, which is the point worth recording: all **21** entries were before noon, inside the window the
  rule protects, and the loss is the largest the SPX book has taken. The damage was depth and exit price —
  **ten** contracts open at the worst of it, and both exits below their own floor — not the time of day.
  A morning-only restriction would not have prevented it. See [[days/2026-12-02]],
  [[mistakes/deep-ladder]] and [[mistakes/dump-below-the-ladder]]. (Verified: raw/2026-12-02.json, bars present)

- **2026-12-01, the first SPX session since 2026-11-20: 18 flagged entries, 18 unflagged, and the rule would
  have cut off the better half.** **Three** SPX strikes were worked, all calls, all same-day. SPXW 7420C took
  **15** of its **23** entries at or after 12:00 (12:22:23 through 14:15:21) and **eight** before; SPXW 7430C
  took **three** of **12** after (12:07:35, 12:14:46, 12:20:21) and **nine** before; SPXW 7425C took its single
  entry at 10:35:30.
  **Matched contract by contract, the two buckets are indistinguishable.** Walking each strike's fills in time
  order and attributing every sold contract to the entry that opened it, the **18** contracts entered at or after
  12:00 returned **+$990.00**, **+$55.00** a contract, and the **18** entered before 12:00 returned
  **+$955.00**, **+$53.06** a contract — a gap of **$1.94** a contract on an even split of the book. This is the
  P&L-by-time-bucket measurement the trial was set up to produce, and on this session it finds nothing to
  separate the buckets.
  **The session falls outside the trial window.** The trial ran 23 Oct to 6 Nov with the review set for Sat
  7 Nov, and the 2026-11-07 run left no wiki commit, so no ruling is recorded anywhere in this repo. SPX has been
  traded on **three** sessions since the window closed — 2026-11-11, 2026-11-20 and this one — and this is the
  first of the three to be measured by bucket. The rule's status is unresolved and the flagged half of this
  session was its more profitable half. See [[days/2026-12-01]].
  (Verified: raw/2026-12-01.json; computed over raw/2026-12-01.json)

- **2026-11-02, the trial's second compiled session: one of four SPX strikes is flagged, and every SPX strike
  lost.** The flagged strike is SPXW 7645C, whose **7** entries all fall between **12:17:30** and **12:30:37** —
  bought down a ladder from 2.35 to **1.10** for **$1,170.00**, all seven closed 12:27:55–12:33:49 at 0.95–1.35
  for **$825.00**, **-$345.00**, or **-$49.29** a contract. The three unflagged strikes took **24** entries all
  before 12:00: 7680C **-$430.00** on 11 contracts, 7675C **-$125.00** on 4 and 7660C **-$120.00** on 9,
  **-$675.00** on **$3,000.00** of cost, or **-$28.12** a contract. On this session the rule would have blocked
  the **worse** book per contract and left the larger loss in place. (Verified: raw/2026-11-02.json)
- **2026-11-02: the whole SPX book is over half the session's same-day loss, and the midday drift into SPX is the
  shape worth naming.** The four SPXW strikes cost **-$1,020.00** of the session's **-$1,867.00** same-day result
  on **31** contracts. The entries walk down the clock and down the strikes — 7680C from **10:52:14**, then
  7675C, then 7660C, then 7645C from **12:17:30** — four strikes in ninety minutes, each opened after the one
  before was already losing. The rule as written catches only the last of the four.
  See [[setups/zero-dte-scalp]]. (Verified: raw/2026-11-02.json)
- **2026-11-02: across both compiled trial sessions the flagged side is still ahead, which is the opposite of what
  the rule assumes.** Flagged: **12** entries on **2** strikes, **12** contracts, **-$130.00**, or **-$10.83** a
  contract. Unflagged: **25** entries on **4** strikes, **25** contracts, **-$605.00**, or **-$24.20** a
  contract. Two sessions is not a verdict and the two point opposite ways per contract — flagged better overall,
  worse on this session — but the rule has yet to catch the expensive half on either of them.
  (Verified: raw/2026-10-23.json, raw/2026-11-02.json)
- **2026-10-23, day one of the trial: five of six SPX entries fall after 12:00, and they made money.** All five
  buys on SPXW 7660C — 13:16:16, 13:24:30, 13:33:06, 13:43:38 and 13:56:18, one contract each at 0.90–1.45 for
  **$585.00** — are at or after 12:00 and would be flagged. The strike returned **+$215.00**, sold between
  13:21:42 and 13:58:28 for **$800.00**, the day's third-best result. The one SPX entry before 12:00, SPXW 7675C
  at 10:26:44, returned **+$70.00**. So on the first session the rule covers, the flagged book beat the unflagged
  one. (Verified: raw/2026-10-23.json)
- **2026-10-23: the trial's first session is the opposite of the case that motivated the rule.** The review window
  the rule came from, 19–23 Oct, recounts `spxpm` at **10 trades / -$1,115.00** across the week, and the whole of
  that loss sits on 2026-10-22, where five SPXW strikes gave back **-$885.00**. One session later the same flag
  catches a winner. See [[setups/zero-dte-scalp]].
  (Verified: work/261024-personal-rules/spec.md; raw/2026-10-22.json, raw/2026-10-23.json)

## Count so far


**Added 2026-12-11: unmoved.** The session traded no SPX, so both buckets stand exactly where the 2026-12-10
reading left them — **53** flagged entries for **+$761.67** and **140** unflagged for **-$7,016.67**
post-trial. **The rule still has no post-trial session in which a 12:00 line would have blocked anything, and
now a session with nothing to block.**
(Verified: raw/2026-12-11.json; cumulative with the 2026-12-10 reading)

**Superseded below.** The reading that follows was computed through 2026-12-10.

**Added 2026-12-10, counting 2026-12-10.** The trial window closed **6 Nov**, so this session is counted
outside it, per-contract as the rows below:

| Session | Flagged (entry ≥ 12:00) | Unflagged (entry < 12:00) |
| --- | --- | --- |
| 2026-12-04 | none (**Verified: raw/2026-12-04.json**) | 66 entries, 4 strikes, **-$3,475.00** (**-$52.65**/contract) (**Verified: raw/2026-12-04.json**) |
| 2026-12-09 | 35 entries, 4 strikes, **-$228.33** (**-$6.52**/contract) (**Verified: raw/2026-12-09.json**) | 4 entries, 1 strike, **-$306.67** (**-$76.67**/contract) (**Verified: raw/2026-12-09.json**) |
| 2026-12-10 | none (**Verified: raw/2026-12-10.json**) | 27 entries, 3 strikes, **-$2,930.00** (**-$108.52**/contract) (**Verified: raw/2026-12-10.json**) |

**Post-trial totals: 53 flagged entries for +$761.67, 140 unflagged for -$7,016.67.** The flagged bucket is
unmoved and still the only one near positive, at **+$14.37** a contract against **-$50.12** for the unflagged
bucket, which has worsened from **-$36.17**. **Three post-trial sessions, and all three run the opposite way to
the rule they were written for.** (Verified: computed over raw/2026-12-01…raw/2026-12-10; cumulative with the
2026-12-09 reading)

**The SPX book across all 12 sessions that traded it is -$8,310.00**, from **-$5,380.00**. 2026-12-04 remains
the worst SPX session recorded at **-$3,475.00** and **2026-12-10 is now the second worst at -$2,930.00**;
2026-12-01 is still the best at **+$1,945.00**. The two worst sessions are **76.9%** of the book's whole loss
and **every entry in both of them was unflagged.**
(Verified: computed over raw/2026-10-07…raw/2026-12-10)

**The review is overdue for a fourth reading, and the evidence has now gone past "no support" to "contrary".**
On three post-trial sessions a morning-only restriction would have blocked **35** entries losing **$6.52** a
contract and permitted **97** losing **$52.65**, **$76.67** and **$108.52** a contract. **The page's
recommendation is that the rule as written be dropped rather than extended, and that the Friday tune take up
ladder depth and same-strike re-entry in its place** — the mechanism that produced both record SPX losses, and
the one a clock cannot see. (Verified: computed over raw/2026-12-01…raw/2026-12-10)

**Superseded below.** The reading that follows was computed through 2026-12-09.


**Added 2026-12-09, counting 2026-12-09.** The trial window closed **6 Nov**, so this session is counted
outside it, per-contract as the rows below:

| Session | Flagged (entry ≥ 12:00) | Unflagged (entry < 12:00) |
| --- | --- | --- |
| 2026-12-04 | none (**Verified: raw/2026-12-04.json**) | 66 entries, 4 strikes, **-$3,475.00** (**-$52.65**/contract) (**Verified: raw/2026-12-04.json**) |
| 2026-12-09 | 35 entries, 4 strikes, **-$228.33** (**-$6.52**/contract) (**Verified: raw/2026-12-09.json**) | 4 entries, 1 strike, **-$306.67** (**-$76.67**/contract) (**Verified: raw/2026-12-09.json**) |

**Post-trial totals: 53 flagged entries for +$761.67, 113 unflagged for -$4,086.67.** The flagged bucket is
still the only one anywhere near positive, now across two sessions rather than one, and it is **+$14.37** a
contract against **-$36.17** for the unflagged bucket. **The post-trial evidence continues to run the opposite
way to the rule it was written for**, and 2026-12-09 is the first session to put both buckets in the same day.
(Verified: computed over raw/2026-12-01…raw/2026-12-09; cumulative with the 2026-12-04 reading)

**The SPX book across all 11 sessions that traded it is -$5,380.00**, from **-$4,845.00**. 2026-12-04 remains
the worst SPX session recorded at **-$3,475.00** and 2026-12-01 the best at **+$1,945.00**; 2026-12-09's
**-$535.00** is the fifth worst. **64.6%** of the book's whole loss is still the single morning of 2026-12-04,
and **every entry in that morning was unflagged.**
(Verified: computed over raw/2026-10-07…raw/2026-12-09)

**The review this page has now asked for three times is overdue, and this session is the one to review it on.**
The rule has never been reviewed. On the post-trial evidence a morning-only restriction leaves both record
losses untouched and would have blocked **35** entries that lost **$6.52** a contract while permitting **four**
that lost **$76.67**. **The page's recommendation is unchanged and now carries a same-session control: the
restriction as written is not supported by the evidence collected for it.**
(Verified: computed over raw/2026-12-01…raw/2026-12-09)

**Superseded below.** The reading that follows was computed through 2026-12-04.


**Added 2026-12-04, counting 2026-12-04.** The trial window closed **6 Nov**, so this session is counted outside
it, per-contract as the rows below:

| Session | Flagged (entry ≥ 12:00) | Unflagged (entry < 12:00) |
| --- | --- | --- |
| 2026-12-04 | none (**Verified: raw/2026-12-04.json**) | 66 entries, 4 strikes, **-$3,475.00** (**-$52.65**/contract) (**Verified: raw/2026-12-04.json**) |

**Post-trial totals: 18 flagged entries for +$990.00, 109 unflagged for -$3,780.00.** The flagged bucket is
still the only positive one, on a single session, and the unflagged bucket is now **12.4×** worse than it was
two sessions ago. **The post-trial evidence runs the opposite way to the rule it was written for**: one flagged
session positive, four unflagged sessions holding the SPX book's two record losses, both set before noon.
(Verified: computed over raw/2026-12-01…raw/2026-12-04)

**2026-12-04 is the worst SPX session recorded, -$3,475.00 over four strikes**, past 2026-12-02's
**-$1,390.00**; 2026-12-01's **+$1,945.00** remains the best. The SPX book across all **10** sessions that
traded it is **-$4,845.00**, and **71.7%** of that loss is one morning.
(Verified: computed over raw/2026-10-07…raw/2026-12-04)

**The review the page has asked for twice is now overdue by a larger margin.** The rule has never been
reviewed; on the post-trial evidence a morning-only restriction leaves both record losses untouched, while the
measurements that do separate them — depth at entry and exit price against the ladder's floor — sit on
[[mistakes/deep-ladder]] and [[mistakes/dump-below-the-ladder]]. A time-of-day rule is not what this book's
losses are made of. (Verified: computed over raw/2026-10-07…raw/2026-12-04)

**Superseded below.** The readings that follow were computed through 2026-12-03.
**Added 2026-12-03, counting 2026-12-02 and 2026-12-03.** The trial table further below is unchanged: the trial
window closed **6 Nov** and these sessions are after it. Counted separately, outside the trial:

| Session | Flagged (entry ≥ 12:00) | Unflagged (entry < 12:00) |
| --- | --- | --- |
| 2026-12-01 | 18 entries, 2 strikes, **+$990.00** (**+$55.00**/contract) | 18 entries, 3 strikes, **+$955.00** (**+$53.06**/contract) |
| 2026-12-02 | none | 21 entries, 2 strikes, **-$1,390.00** (**-$66.19**/contract) |
| 2026-12-03 | none | 4 entries, 1 strike, **+$130.00** (**+$32.50**/contract) |

**Post-trial totals: 18 flagged entries for +$990.00, 43 unflagged for -$305.00.** The flagged bucket is still
the only positive one, on a single session, and the unflagged bucket has gone negative because of 2026-12-02
alone. **This is the opposite of the evidence the rule was written on**, and it now rests on **one** flagged
session against **three** unflagged ones. The rule has never been reviewed (see below), and on the post-trial
evidence a morning-only restriction would have left the SPX book's largest loss untouched: all **21** entries of
2026-12-02 were pre-noon. (Verified: computed over raw/2026-12-01…raw/2026-12-03)

**2026-12-02 is the worst SPX session recorded, -$1,390.00 over two strikes**, against 2026-11-02's
**-$1,020.00**; 2026-12-01's **+$1,945.00** remains the best. The SPX book across all **nine** sessions that
traded it is **-$1,370.00**. (Verified: computed over raw/2026-10-07…raw/2026-12-03)

Attribution here is per contract, not per strike, because both flagged strikes also hold unflagged entries and
cannot be assigned to one bucket the way 2026-10-23's and 2026-11-02's single-bucket strikes could. That is a
better measurement than the table above and it is the one the review wanted; a session with the time for it
should recompute 2026-10-23 and 2026-11-02 the same way before any verdict is drawn, because the existing rows
assign a whole strike's result to the bucket its entries happened to fall in.
(Verified: computed over raw/2026-12-01.json)

**No review outcome is recorded.** The trial window closed 6 Nov with the review set for Sat 7 Nov; the
2026-11-07 run left no wiki commit (see [[days/2026-11-05]]), and nothing in `wiki/` or `work/` records a
decision to extend, drop or keep the rule. SPX has since been traded on 2026-11-11, 2026-11-20 and 2026-12-01.
Until Ty rules, this page is collecting evidence against no live rule, and the first bucket-matched session it
has produced is **+$1.94** a contract in favour of the flagged half.
(Verified: raw/2026-11-11.json, raw/2026-11-20.json, raw/2026-12-01.json; work/261024-personal-rules/spec.md)

Two sessions of the trial compiled, 2026-10-23 and 2026-11-02, the only two since 23 Oct on which SPX was traded.
Counted once each:

| Session | Flagged (entry ≥ 12:00) | Unflagged (entry < 12:00) |
| --- | --- | --- |
| 2026-10-23 | 5 entries, 1 strike, **+$215.00** | 1 entry, 1 strike, **+$70.00** |
| 2026-11-02 | 7 entries, 1 strike, **-$345.00** | 24 entries, 3 strikes, **-$675.00** |
| Both | 12 entries, 2 strikes, **-$130.00** (**-$10.83**/contract) | 25 entries, 4 strikes, **-$605.00** (**-$24.20**/contract) |

(Verified: raw/2026-10-23.json, raw/2026-11-02.json)

The trial window closes **6 Nov** with the review on **Sat 7 Nov**, so at most four more sessions can be added,
and SPX has been traded on only two of the seven sessions compiled since the rule was set. (Verified:
work/261024-personal-rules/spec.md; computed over raw/2026-10-23…raw/2026-11-02)

The two figures on this page must not be added. The page's own recount of `spxpm` reads 10 trades and
**-$1,115.00** over the custom range 2026-10-19 → 2026-10-23, which **includes** 2026-10-23, so Friday's flagged
entries are inside both numbers; the recount also counts trades as the Rules card counts them, not as entry fills.
The trial verdict needs sessions from 2026-10-23 onward counted once, and at present that is this one session.
(Verified: raw/2026-10-23.json; work/261024-personal-rules/spec.md)

## What to do about it
Proposals only; Ty decides at the 7 Nov review.

1. Read the trial on its own window, not on the week that prompted it. The 19–23 Oct recount is the reason the rule
   exists and cannot also be its test, and it overlaps the trial by one session (2026-10-23), so that session must
   not be counted on both sides. Only sessions from 23 Oct onward belong in the verdict, counted once.
   (Verified: work/261024-personal-rules/spec.md)
2. Keep the flagged and unflagged SPX books side by side per session, as above. One session in, the flagged side is
   ahead, which is the outcome least likely to be noticed if only the total is reported.
   (Verified: raw/2026-10-23.json)
3. Note that every SPX result on this page is settled against the **SPY × 10 proxy**, since the collector carries
   no SPX bars. It does not affect the realized P&L the rule is judged on, only any settlement claim.
   (Verified: raw/2026-10-23.json)
4. **Added 2026-11-02: the rule's cut is one strike wide on the session that would have tested it.** Four SPX
   strikes were opened between 10:52:14 and 12:17:30 and only the last is flagged, yet the first three carry
   **-$675.00** of the session's **-$1,020.00** SPX loss. If the concern is midday SPX, a 12:00 line placed on the
   entry fill misses a book that was already three strikes deep by 12:00. Worth putting to the 7 Nov review as a
   question about where the line goes, not whether there should be one. (Verified: raw/2026-11-02.json)
5. **Added 2026-11-02: the trial will finish under-powered and should say so rather than return a verdict.** Two
   compiled sessions, **2** flagged strikes and **12** flagged contracts in total, with at most four sessions
   left. A rule judged on twelve contracts over two sessions cannot be confirmed or rejected; the honest output of
   7 Nov is the table above plus however many sessions arrive, and a decision to extend or drop the trial.
   (Verified: computed over raw/2026-10-23…raw/2026-11-02; work/261024-personal-rules/spec.md)
