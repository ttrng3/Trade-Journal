# Exit before the close

A same-day option closed for a small gain that would have been worth far more held to expiry, where the next half
hour of price action agreed with the exit and the session close did not. It is the mirror of an early stop: nothing
went wrong in the window the post-exit candles cover, so the exit cannot be faulted on the evidence the day page
normally carries. Only the settlement price shows the cost.

## Evidence




- **2026-12-31: the page does not fire on any of the session's three same-day strikes, because all three
  settled at zero.** **SPY 12-31 728C**, **SPY 12-31 727C** and **TSLA 12-31 390C** were every same-day strike
  traded, and **SPY closed 723.11 and TSLA 389.78**, leaving all three out of the money by **4.89**, **3.89**
  and **0.22**. **The page needs a settlement that disagrees with the exit; here settlement agreed with all
  three, so there is nothing to score and the session is recorded as a clean one.** **Measured against
  settlement, selling rather than holding saved $959.00 on the 728C, $584.00 on the 727C and $478.00 on the
  390C — $2,021.00 of premium that would otherwise have gone to nothing.**
  **The one figure worth carrying forward is not a settlement and so is not a firing.** The **390C** was sold
  at **2.27** and **2.51** on the opening two seconds for **$478.00**; **TSLA's session high of 393.19 at 15:35
  gave that strike 3.19 of intrinsic, $638.00 on two contracts — $160.00 more than the exit took.** **TSLA
  printed at or above the 390 strike in 48 of the session's 390 minutes and still settled below it.** **No
  contract traded at that high and the strike has no fill after 09:30:13, so this is a bars figure and the page
  records it without counting it** — the same treatment [[days/2026-12-30]] gave the 390C's 15:55 print, except
  that there the better price was an actual fill and here it is not. See [[what-ifs/open-bell-liquidation]].
  (Verified: raw/2026-12-31.json; SPY and TSLA 2026-12-31 bars, 15:59 closes 723.11 and 389.78, TSLA session
  high 393.19 at 15:35, 48 minutes with high ≥ 390)
- **2026-12-30: the ledger's two tests point opposite ways in one session, and the same-day strike is the one
  the exit saved.** **TSLA 12-30 387.5C** was dumped at **0.40** and **expired worthless at a 387.41 close —
  0.09 below the strike — so exiting beat settlement by $200.00** on five contracts. **TSLA 12-31 390C** runs
  the other way against the session's own prints: **five** contracts sold **10:51:33–10:52:34** at **1.84**,
  **2.03** and **2.12** (three at once) took **$1,023.00**, and the strike's last fill of the day, at
  **15:55:00**, printed **2.58** — **$1,290.00** for the same five, **$267.00** given up. **The post-exit
  candles argued for the exit and the session argued against it**: TSLA fell to **384.70** over the next half
  hour and sat at **384.85**, then closed **387.41**. **That is this page's exact shape — nothing visible went
  wrong in the window the day page normally reads, and the cost only appears later** — but here the later price
  is the strike's own fill rather than a settlement, because the 390C expires 12-31 and **two contracts of it
  are still open**, so it cannot be scored at settlement at all. **The one strike this session can settle is the
  one where exiting was right.** See [[days/2026-12-30]]. (Verified: raw/2026-12-30.json premiums and
  `after.candles`; TSLA 2026-12-30 bars, 15:59 close 387.41)

- **2026-12-29: two SPY strikes scored, exiting beat holding by $219.00 net, and the page records its first
  worthless-tail save on a dumped ladder.** SPY closed **736.25**. The **738C** expired worthless: **four**
  contracts cost **$418.00** and fetched **$288.00** for **-$130.00**, where holding lost the full **$418.00** —
  **exiting beat holding by $288.00**. The **739P** settled **2.75** in the money: **$206.00** taken against
  **$275.00** at settlement — **exiting cost $69.00**, the page's **30th** miss. **Both sit on the same
  underlying and the same expiry, 22 minutes apart, and they land on opposite sides of the ledger.**
  (Verified: raw/2026-12-29.json; SPY 15:59 close 736.25 from the 2026-12-29 bars)
- **The three SPXW strikes of 2026-12-29 are recorded as UNSCORED, and the reason puts the carried SPXW entries
  in doubt.** The bars collect **SPY**, not **SPX**, and scoring an SPX strike needs an SPX settlement print.
  The `SPY x 10` proxy will not substitute: at 10:27 it reads **7373.10** while a **7390 put** was bought for
  **3.50**, and a put **16.40** points in the money cannot trade at **3.50** — **SPX was above 7390 and the put
  was out of the money.** The implied ratio is at least **10.0229**, and nearer **10.0561** on the 7425C bought
  at **4.10**: **15 to 40 SPX points of error, against strikes 15 to 35 points away.** Scored on the proxy the
  7390P would read as **27.50** in the money and a **$17,315.00** miss — **the single largest entry the page
  would hold, and it is an artefact of the proxy, not a trade.** It is not recorded.
  (Verified: raw/2026-12-29.json premiums; SPY 1-minute bars, 2026-12-29)
- **What this means for the count below.** The carried ledger of **117** strikes was built with same-day SPXW
  strikes scored against a proxy level, and **SPX is the book's most-traded same-day underlying**. The totals
  are therefore left exactly as the 2026-12-28 reading set them and are **not** recomputed here: this run can
  verify two SPY strikes from its own bars and cannot verify any SPX strike at all. **Proposed for the Friday
  tune: collect an SPX settlement print, re-score every SPXW entry in this ledger against it, and treat the net
  until then as unverified.** Proposals only; Ty decides. (Verified: raw/2026-12-29.json; SPY 1-minute bars,
  2026-12-29; the 2026-12-28 reading below)

- **2026-12-28: one same-day strike, and exiting cost $884.00 — the session's whole result was a sixth of what
  holding would have paid.** SPY closed at **738.65** and the 736C settled **2.65** in the money. **Six**
  contracts cost **$579.00** and fetched **$706.00**, realizing **+$127.00**; held to settlement they were
  worth **$1,590.00**, for **+$1,011.00**. The miss is **-$884.00**, the **13th-largest of the 29** the page
  records. **This is the first session in the ledger whose only strike is a miss.**
  (Verified: raw/2026-12-28.json; computed over raw/2026-10-07…raw/2026-12-28)

  **The post-exit candles do not excuse it, which is unusual for this page.** The page normally covers exits
  the next half hour agreed with; here **737.69** is the high of the following thirty minutes on **all six**
  paths, the underlying never traded back below **735.35** after the first exit, and it finished **+2.96**
  above the price at that exit. **Every one of the six sells was followed by a move against it.**
  (Verified: `after.candles` of all six sells, raw/2026-12-28.json)

- **2026-12-24: four same-day strikes with a settlement price, exiting beat holding by $4,716.00 net, and for
  once it beat it on every strike.** TSLA closed at **392.83**. The 400C, 397.5C and 395C all settled
  worthless, so the **$476.00**, **$824.00** and **$2,125.00** taken for them beat holding by all of it; the
  392.5C settled **0.33** in the money, worth **$264.00** against the **$1,904.00** paid, and holding would
  have cost a further **-$1,291.00**. **The in-the-money strike is a beat here, which is the exception to the
  page's own property.** (Verified: raw/2026-12-24.json)

  **It is the sixth-largest session margin the ledger holds and the third-largest clean sweep.** Twelve of the
  **30** sessions in the ledger had every same-day strike beat holding; only **four** of those ran four strikes
  or more — 2026-11-02 (**8** strikes, **+$10,499.00**), 2026-10-22 (**6**, **+$9,035.00**), this session
  (**4**, **+$4,716.00**) and 2026-12-10 (**4**, **+$4,039.00**).
  (Verified: computed over raw/2026-10-07…raw/2026-12-28)

- **2026-12-11: three same-day strikes with a settlement price, exiting beat holding by $1,461.00 net, and the
  single miss is the only strike that finished in the money.** TSLA closed at **349.08**. The 352.5C and 350C
  settled worthless, so the **$485.00** and **$1,114.00** taken for them beat holding by all of it; the 347.5C
  was worth **1.58** at settlement against **$494.00** taken for four contracts, a miss of **-$138.00**.
  **Two right, one wrong, and the wrong one was in the money — the page's defining property survives a 122nd
  strike.** (Verified: raw/2026-12-11.json)

  **Read beside the session's cash, this page endorses a losing day again, and the gap is the whole point.**
  The three strikes it scores returned **+$1,461.00** against holding while realizing **-$461.00**. **The
  exits were right and the entries were the loss** — the same separation 2026-12-10 produced at nine times the
  size. **The one strike worth holding, the 347.5C, is also the only same-day strike the session did not
  ladder past three deep.** See [[setups/zero-dte-scalp]] and [[mistakes/deep-ladder]].
  (Verified: computed over raw/2026-12-11.json)
- **2026-12-10: four same-day strikes with a settlement price, all four worthless at the close, and exiting
  beat holding by the whole $4,039.00 taken for them.** The four sold for **$4,039.00**; at settlement the same
  contracts were worth **$0.00**. **SPY closed at 703.42, NVDA at 125.52, TSLA at 347.77 and SPX at 7034.20**
  (via the **SPY × 10** proxy). The strikes were SPXW 12-10 7300C (**15** contracts, **$1,645.00**), SPXW 12-10
  7310C (**nine**, **$1,215.00**), SPY 12-10 725C (**six**, **$774.00**) and SPXW 12-10 7270C (**three**,
  **$405.00**) — **the nearest of them finished 21.58 points out of the money on SPY and 235.80 points out on
  SPX.** (Verified: raw/2026-12-10.json)

  **This is the page's first session in which every scored strike is a win, with no miss to balance it, since
  the ledger passed 100 strikes.** Four of four right takes the worthless tail to **76 of 76** by construction
  and leaves the in-the-money tail untouched at **13 of 40**. **No miss has ever sat outside that tail, now
  across 116 strikes.** (Verified: computed over raw/2026-10-07…raw/2026-12-10)

  **The post-exit candles agree with the settlement for once, which is unusual enough to say plainly.** Across
  all **27** exits the session made — not only the four scored here — the underlying moved **further against
  the trade** in the following thirty minutes on **22**, and with the trade on **five**, every one of those
  five a TSLA exit in the 09:40–09:46 unwind. **The window this page normally finds blameless was itself
  falling**, so the session offers no case where the exit looked wrong on either measure.
  (Verified: raw/2026-12-10.json)

- **2026-12-09: thirteen same-day strikes with a settlement price — the page's largest single-session intake,
  after two sessions that gave it almost nothing — and exiting beat holding by $9,031.00.** The thirteen sold
  for **$11,479.00**; at settlement the same contracts were worth **$2,448.00**. **SPY closed at 724.64, TSLA
  at 349.02, QQQ at 653.84, NVDA at 132.91 and SPXW at 7246.40.** Eleven of the thirteen settled worthless, so
  **eleven exits were right by the full proceeds**: TSLA 360C **$1,980.00**, SPXW 7275C **$2,910.00**, SPXW
  7260C **$1,335.00**, TSLA 357.5C **$990.00**, QQQ 657C **$980.00**, SPY 727C **$726.00**, NVDA 133C
  **$479.00**, SPXW 7350C **$225.00**, TSLA 355C **$174.00**, QQQ 655C **$153.00**, SPXW 7325C **$100.00**.
  (Verified: raw/2026-12-09.json)

  **SPY 12-09 719C is the largest miss the page has recorded: exiting cost $1,003.00.** Four contracts bought
  14:15:52–14:36:19 at **2.10**, **1.76**, **1.59** and **1.50** were scaled out at **3.15**, **3.18**, **3.84**
  and **2.36** 14:38:13–15:00:34 for **$1,253.00** — a **+$558.00** winner, closed well. SPY then closed at
  **724.64**, **5.64** above the strike, so the four contracts settled at **$2,256.00**. **The exit was right
  on every candle it can be judged by and wrong by a thousand dollars at the bell.** SPY 12-09 724C is the
  session's second miss and a trivial one: **$174.00** taken against **$192.00** at settlement, **-$18.00**.
  (Verified: raw/2026-12-09.json)

  **Both misses are in-the-money strikes, and both are SPY.** The session's eleven right calls are all
  worthless settlements and the two misses are the only two strikes that finished in the money — **the page's
  central property holds again without a single exception**, on the largest sample it has ever taken in one
  day. Every TSLA, QQQ, NVDA and SPXW same-day strike expired out of the money while SPY
  closed **5.64** through 719. (Verified: computed over raw/2026-12-09.json)

- **2026-12-07: one same-day strike with a settlement price, and exiting took all of it.** TSLA 12-07 370C,
  **three** contracts, sold at **1.70**, **1.88** and **1.71** 11:37:12–11:47:26 for **$529.00**. TSLA closed at
  **368.07**, **1.93** below the strike, so the calls settled worthless and holding would have returned
  **$0.00**: **exiting beat holding by the full $529.00**, the cleanest margin the page can record.
  (Verified: raw/2026-12-07.json)

  **The post-exit candles agreed with the exits before the settlement did.** TSLA fell after all three fills —
  **-0.40%**, **-0.20%** and **-0.50%** over the following half hour — and its session peak after the first exit,
  **368.98**, was still **1.02** under the strike. This is the ordinary case the page's count series is built
  from: a worthless settlement, agreed with by the window, and no decision to second-guess.
  (Verified: raw/2026-12-07.json)

  **The session's other same-day contracts carry no reading.** AMD 12-07 470C, TSLA 12-07 415C and NVDA 12-07
  139C expired that day and were sold for **$24.00** against **$1,628.00** of basis, but they were bought on
  2026-12-04 and are not strikes bought and sold within one session, so the ledger does not take them. All three
  settled worthless, so exiting beat holding on them too — by **$24.00**, which is the whole of what was left.
  See [[mistakes/overnight-0-1-dte]]. (Verified: raw/2026-12-04.json, raw/2026-12-07.json)

- **2026-12-04: not scored, bars missing.** The Mac collector did not upload `Raw Records/Bars/2026-12-04.json`,
  so the session has no post-exit candles and no settlement prices. **29** exits over **148** contracts — the
  worst session the journal holds, **-$8,767.00** realized — cannot be scored against holding, and this page
  takes no evidence from it. The exits themselves are measured on
  [[mistakes/dump-below-the-ladder]], which needs no bars. If the bars file arrives later it cannot be added:
  `raw/2026-12-04.json` is written once. See [[days/2026-12-04]].
  (Verified: raw/2026-12-04.json, sources.bars = missing)

- **2026-12-03: two same-day strikes, one right, one wrong, +$854.00 in favour of exiting.** SPXW 12-03 7410C
  settled worthless **19.4** below the strike on the proxy close **7390.6**, saving the whole **$1,280.00**
  taken; SPY 12-03 735C settled **4.06** in the money and was worth **$812.00** against **$386.00** taken, a
  **$426.00** miss. An even count with a positive net is the page's shape in miniature. The SPY miss also failed
  on the candles — SPY went **735.88 → 738.93** in the thirty minutes after the 10:39:55 exit — so it is one of
  the rarer cases where the post-exit window and the settlement price agree with each other.
  See [[days/2026-12-03]]. (Verified: raw/2026-12-03.json, bars present)

- **2026-12-02: five same-day strikes, four right, one wrong, +$3,654.00 in favour of exiting, and three of the
  four right ones were dumped below their own floor.** SPXW 12-02 7450C settled worthless **61.8** out of the
  money and saved **$2,180.00**; SPXW 12-02 7430C worthless **41.8** out, saving **$900.00**; SPY 12-02 739C
  worthless by **0.18** — the third-narrowest margin in the ledger — saving **$659.00**. SPY 12-02 737C settled
  **1.82** in the money but had been sold above intrinsic, so exiting still gained **$171.00**. The one miss is
  NVDA 12-02 150C: settled **1.83** in the money, worth **$732.00** against **$476.00** taken, a **$256.00**
  miss, and the candles disagreed with that exit too (**149.66 → 151.31**).
  **This session separates the two questions the page keeps conflating.** Three exits that this ledger scores as
  correct were, as executions, the worst of the month: SPXW 7450C's two fills and SPY 739C went out **16.7%**,
  **10.5%** and **34.6%** below the cheapest contract they closed, and together they cost **-$1,985.00** against
  their own basis while saving **$2,839.00** against holding. Being flat was right; the price was not.
  See [[days/2026-12-02]] and [[mistakes/dump-below-the-ladder]].
  (Verified: raw/2026-12-02.json, bars present)

- **2026-12-01: four same-day strikes, three right, one wrong, +$8,639.00 in favour of exiting — the ledger's
  third-largest session, behind 2026-11-02's +$10,499.00 and 2026-10-22's +$9,035.00.** SPY closed **739.13**, which is **7391.3** on the page's SPY × 10 proxy for SPX. The
  three SPX calls settled worthless against **$9,150.00** taken — SPXW 7420C **$6,220.00**, SPXW 7430C
  **$2,550.00** and SPXW 7425C **$380.00** — so exiting saved all three in full. SPY 12-01 735C settled **4.13**
  in the money, worth **$1,652.00** against **$1,141.00** taken on **four** contracts, giving up **$511.00**.
  **The three saves were never in doubt and the proxy proves it:** the session high **7402.4** at 15:49 left
  even the nearest strike **17.6** away, so those strikes had no intrinsic value at any minute of the session.
  The one miss is again in the in-the-money tail. See [[days/2026-12-01]].
  (Verified: raw/2026-12-01.json, bars present)

- **2026-11-30: six same-day strikes, three right, three wrong, +$2,764.00 in favour of exiting.** TSLA closed
  **413.50**, SPY **732.12**, NVDA **152.45** and QQQ **658.03**. QQQ 11-30 659C settled worthless against
  **$1,626.00** taken and SPY 11-30 733C worthless against **$1,565.00**, saving both in full; TSLA 11-30
  412.5C settled **1.00** in the money, worth **$1,100.00** against **$2,247.00** taken, saving **$1,147.00**.
  Against that, NVDA 11-30 148C settled **4.45** in against **$816.00** on five contracts, giving up
  **$1,409.00**; TSLA 11-30 410C settled **3.50** in against **$580.00**, giving up **$120.00**; SPY 11-30 730C
  settled **2.12** in against **$2,287.00**, giving up **$45.00**. See [[days/2026-11-30]].
  (Verified: raw/2026-11-30.json)

  **The settlement-margin cut is confirmed on a session where the in-the-money line would have failed.** Four
  of the six settled in the money and only three of the six exits were wrong, because TSLA 412.5C settled past
  its strike by **1.00** while **$2,247.00** had already been taken on **11** contracts. Sorted by margin
  against premium the six separate without a single crossing: **-$1,409.00**, **-$120.00**, **-$45.00**, then
  **+$1,147.00**, **+$1,565.00**, **+$1,626.00**. The cut this page has stated since 2026-10-26 now holds on
  every strike of the last two sessions, **ten** in a row.
  (Verified: computed over raw/2026-11-27…raw/2026-11-30)

  **This is the page's classic shape in reverse, and it is worth naming.** The page exists for exits the
  post-exit candles endorse and the settlement contradicts. Here the candles mostly contradicted the exit too —
  of the **47** exits on the session the next thirty minutes went the trade's way on **23** and against on
  **24** — and yet the settlement endorsed the exits on net. Three of the four underlyings closed at or near
  the session high (NVDA **152.45** against a **153.47** high at 15:55, SPY **732.12** against **735.74**,
  QQQ **658.03** against **661.76**) and the close still stood above the exit on **46** of **47**; what saved
  the book is that the two biggest positions were in strikes the close never reached.
  (Verified: raw/2026-11-30.json, bars present)

  **The 2026-11-27 session and this one together are the page's strongest argument that the exit timing is not
  the problem.** Both sessions sold into a rising tape and both left the book flat hours before the close —
  **12:59:55** then, **13:42:54** here, against bars running to 15:59 both times. One cost **-$4,232.00** and
  one saved **+$2,764.00**. The variable that flipped is strike selection relative to the close, not the hour
  of the exit. (Verified: raw/2026-11-27.json, raw/2026-11-30.json)

- **2026-11-27: four same-day strikes, all four settled in the money, three wrong, -$4,232.00.** NVDA closed
  **150.04** and SPY **731.00**. NVDA 11-27 146C took **$1,895.00** and settled **4.04** in the money, giving
  up **+$2,145.00**; NVDA 11-27 148C took **$1,054.00** and settled **2.04** in, giving up **+$1,598.00**;
  SPY 11-27 723C took **$583.00** on two contracts and settled **8.00** in, giving up **+$1,017.00**. Only
  NVDA 11-27 150C was right, settling **$0.04** in the money against **$576.00** taken, saving **$528.00**.
  See [[days/2026-11-27]]. (Verified: raw/2026-11-27.json)

  **This is the widest all-in-the-money session compiled, and the margin cut explains the whole result.** Four
  other sessions settled every same-day strike in the money and none was wider than **two** strikes. The one
  correct exit is the strike whose close landed **$0.04** past it; the three wrong ones landed **2.04**,
  **4.04** and **8.00** past theirs. The cut this page has stated since 2026-10-26, that what separates right
  from wrong is how far past the strike the close lands relative to the premium taken, holds on all four.
  (Verified: raw/2026-11-27.json; computed over raw/2026-10-07…raw/2026-11-27)

  **Only one of the four is this page's classic shape; the other three were wrong immediately.** The page
  exists for exits the post-exit candles endorse and the settlement contradicts, and on this session the
  candles mostly contradicted the exit too: of the **52** contracts exited, the next thirty minutes went
  against the exit on **41** and with it on **11**. The single strike that fits the definition exactly is
  SPY 11-27 723C, where SPY slipped from **724.97** to **724.55** over the next thirty minutes and then closed
  **731.00**, **6.45** above that window's end. The three NVDA strikes needed no settlement price to be judged: NVDA was already rising
  within three minutes of each of them. (Verified: raw/2026-11-27.json, bars present)

  **The exits were early by hours, not by minutes.** Both underlyings bottomed in the first thirty-five
  minutes, NVDA at **145.39** at 09:48 and SPY at **719.61** at 10:05, and closed at or near the day's high.
  The last fill of the session was at 12:59:55 against bars running to 15:59, so the book was flat for the
  larger part of the recovery it had been positioned for.
  (Verified: raw/2026-11-27.json, bars present)

- **2026-11-24: three same-day strikes, all three right, +$1,237.00 — the first clean sweep since 2026-11-17.**
  SPY closed **718.79** and QQQ **638.12**. SPY 11-24 715P took **$743.00** over five contracts and settled
  worthless; QQQ 11-24 635P took **$267.00** and settled worthless; SPY 11-24 718C took **$306.00** and was worth
  **$79.00** held, **$0.79** inside the strike. Together **$1,316.00** taken against **$79.00** of held-to-close
  value.

  The 715P is the interesting one, because the half-hour window and the close disagree in the opposite direction
  to this page's usual case. SPY was **719.33** when four of the five went out at **1.46** at 10:00:17 and fell to
  **713.80** by 10:30, **$1.20** inside the strike — so the post-exit candles say the exit was early, and the
  settlement says it saved **$584.00**. That is the mirror of the shape this page was opened for, and it is also
  an instance of [[mistakes/dump-below-the-ladder]]. (Verified: raw/2026-11-24.json)
- **2026-11-23: 2 of 3 right for +$2,172.00, and the one miss is the only put on the ledger since
  2026-11-13.** SPY 11-23 726C took **$2,090.00** over **12** contracts against a **$0.00** settlement — SPY
  closed **722.42**, **$3.58** below the strike — and SPY 11-23 722C took **$252.00** against **$42.00**, the
  close landing **$0.42** inside it. TSLA 11-23 387.5P took **$520.00** over four contracts against **$648.00**:
  TSLA closed **385.88**, **$1.62** inside the strike, so exiting cost **-$128.00**. See [[days/2026-11-23]].
  (Verified: raw/2026-11-23.json)
- **2026-11-23 is the session that shows what this ledger cannot see, from the opposite side to 2026-11-02.** It
  scores **+$2,172.00** on a session that took **+$18,160.00** in cash — and **$14,931.00** of that cash is
  later-expiry carry this page does not measure at all, because it has no settlement price. The 2026-11-02
  warning was that a unanimous reading can describe the worst session compiled; the mirror is that on the best
  session compiled the ledger reads **2 of 3** and accounts for **12.0%** of the day. Same-day settlement is a
  small corner of this account's outcomes. See [[setups/later-expiry-swing]].
  (Verified: raw/2026-11-23.json; carry computed over data/fills/2026-11.json)
- **2026-11-20: 4 of 4 pro-exit for +$1,359.00, on the second-worst session compiled.** Every same-day strike
  settled worthless — SPY closed **690.81** against strikes of **714**, **720** and **729**, and SPX closed
  **6,908.1** by the SPY × 10 proxy against **7,300**. SPY 11-20 720C returned **$674.00**, SPXW 7300C
  **$500.00**, SPY 714C **$155.00** and SPY 729C **$30.00**; holding any of them to expiry returned **$0.00**.
  The session's cash was **-$3,195.00**. See [[days/2026-11-20]]. (Verified: raw/2026-11-20.json)
- **2026-11-20 is the fourth unanimous reading and the clearest case yet for the 2026-11-02 warning.** A page
  that scores **4 of 4** and **+$1,359.00** is describing a day on which every one of twelve strikes finished out
  of the money and **18** contracts were carried into the weekend on **$3,180.00** of cost. Exiting was right
  because the positions were wrong, and the ledger cannot see the difference.
  (Verified: raw/2026-11-20.json; open positions computed over data/fills/2026-11.json)
- **2026-11-13: META 11-13 635C, -$3,762.00, the fourth-largest miss on this page and the first since
  2026-10-30.** Six contracts were sold at **10:46:24** at **0.72** — below every buy in their own ladder — and
  META closed at **641.99**, **$6.99** above the strike, so the six were worth **$4,194.00** held to expiry
  against the **$432.00** taken. The realized loss on the strike was the session's smallest at **-$197.00**; the
  opportunity cost was its largest by a factor of nineteen. It ranks behind only **-$5,084.00** and
  **-$4,318.00** (2026-10-30) and **-$4,304.00** (2026-10-16).
  See [[days/2026-11-13]] and [[mistakes/dump-below-the-ladder]]. (Verified: raw/2026-11-13.json)
- **2026-11-13: the session entry is -$2,124.00, only the second negative session this page has recorded since
  2026-10-30.** Four of the five settled strikes were right to exit, for **+$1,638.00** — NVDA 167.5C
  **+$504.00**, NVDA 165C **+$606.00**, NVDA 162.5C **+$180.00** and SPY 751P **+$348.00** — and the fifth took
  **-$3,762.00**. One in-the-money settlement outweighed four worthless ones by more than two to one.
  (Verified: raw/2026-11-13.json)
- **2026-11-11: +$2,408.00 over three strikes, all three right, and the largest clean session entry since
  2026-10-23.** NVDA 175C returned **+$1,005.00** against a strike that settled **$1.15** out, SPXW 7635C
  **+$1,310.00** against **37.10** points out on the proxy, and NVDA 172.5C **+$93.00** — the smallest margin of
  the month and the one strike of the three that settled in the money, by **$1.35**.
  See [[days/2026-11-11]]. (Verified: raw/2026-11-11.json)
- **2026-11-12: SPY 756C, +$315.00, and the page's first entry on a 0DTE strike re-opened in the last hour.**
  Four contracts across two cycles returned **$795.00** against a **$480.00** settlement value, SPY closing
  **$1.20** above the strike. Three of the four were bought between 15:06:47 and 15:18:10 and sold at 15:19:11,
  so the margin was earned in thirteen minutes at the end of the session.
  See [[days/2026-11-12]]. (Verified: raw/2026-11-12.json)
- **2026-11-10 adds nothing, because no same-day strike was traded.** The first such session compiled, so the
  page's day count and its strike count now diverge. (Verified: raw/2026-11-10.json)
- **2026-11-13: the post-exit window and the settlement disagreed on the same strike again.** META rose only
  **6.89** in the ten candles after its exit, which reads as a near-miss, while the settlement shows
  **-$3,762.00**. On 2026-11-11 the disagreement ran the other way: the SPX proxy rose **22.00** points after the
  SPXW dump and the strike still settled **37.10** points out of the money. Ten candles is not a proxy for
  expiry, in either direction. (Verified: raw/2026-11-13.json, raw/2026-11-11.json)
- **2026-11-02 is the largest pro-exit session recorded and the clearest refutation of this page as a measure of
  the day.** All **eight** same-day strikes settled worthless — SPY at **752.12** against 760, 761 and 763, the
  SPX proxy at **7521.20** against 7645, 7660, 7675 and 7680, QQQ at **681.13** against 693 — so exiting was
  right **8 of 8** and the **+$10,499.00** of proceeds is the whole gain against holding, ahead of the
  **+$9,035.00** of 2026-10-22. The running net went **+$8,283.00** → **+$18,782.00**, a new high, and the count
  **36 of 50** → **44 of 58**, **72.0%** → **75.9%**, also a new high. The session realized **-$522.00**.
  (Verified: raw/2026-11-02.json; computed over raw/2026-10-07…raw/2026-11-02)
- **2026-11-02: the in-the-money tail did not move at all, which is where this page's whole risk lives.** The
  eight strikes added are all worthless settlements, so the worthless count goes **31** → **39** and stays
  **right by construction** on every one, while the in-the-money count stands unchanged at **19** with exiting
  right on **5**. A session that moves the headline net by **$10,499.00** and the tail by **nothing** is the
  argument for proposal 10 — the only question this ledger asks is what happens in that tail.
  (Verified: computed over raw/2026-10-07…raw/2026-11-02)
- **2026-11-02: SPY 11-02 760C is the second largest pro-exit entry the page holds.** Nineteen contracts bought
  09:33:52–12:03:58 for **$2,904.00** and all nineteen sold 09:41:38–12:08:24 for **$2,968.00**, **+$64.00** on
  the round trip, against a **$7.88** out-of-the-money settlement — so the margin over holding is the full
  **$2,968.00**, behind only **+$3,580.00** (SPXW 7710C, 2026-10-22). The strike that beat holding by most this
  session is also the only same-day strike of the session that made money.
  (Verified: raw/2026-11-02.json; computed over raw/2026-10-07…raw/2026-11-02)
- **2026-11-02: the third all-worthless session, and the two multi-strike ones are the two worst 0DTE sessions
  compiled.** Every same-day strike settled worthless on 2026-10-19 (one strike), 2026-10-22 (six) and
  2026-11-02 (eight). The 2026-10-19 case was a **+$188.00** session, but 2026-10-22 realized **-$806.00** and
  this one **-$1,867.00** on the same-day book — the two worst on [[setups/zero-dte-scalp]]. When this page reads
  unanimously pro-exit across a wide book, the cash has gone the other way both times.
  (Verified: computed over raw/2026-10-07…raw/2026-11-02)
- **2026-11-02: the window argued for holding on 34 of 59 exits and holding would have paid nothing on any
  same-day strike.** TSLA rose after **all 17** of its exits — those were later-dated contracts and the day's
  only winners — SPXW fell after **9** of 11, and SPY split **14** up and **14** down. Extremes were **-17.55**
  on the SPX proxy at 12:09:35 and **+7.58** on TSLA at 10:02:39. Third consecutive reading in which the window
  and the settlement disagree, which is proposal 11 holding. (Verified: raw/2026-11-02.json)
- **2026-10-30 is the session this page has been predicting: the net halved and the count did not move.** Six
  strikes, three of them in-the-money misses, for **-$9,597.00** — the worst day recorded, nearly three times the
  previous worst. TSLA closed at **399.83** and both same-day TSLA calls settled deep in: 395C sold for
  **$1,678.00** against **$6,762.00** held, **-$5,084.00**, and 392.5C sold for **$1,546.00** against
  **$5,864.00**, **-$4,318.00**. SPY 760P added **-$1,040.00**. Those two TSLA entries are now the largest and
  second largest in the ledger, displacing **-$4,304.00** from 2026-10-16. The running net went from
  **+$17,880.00** to **+$8,283.00**; the running count went from **33 of 44** to **36 of 50**, **75.0%** to
  **72.0%**. (Verified: raw/2026-10-30.json; computed over raw/2026-10-07…raw/2026-10-30)
- **2026-10-30 also sets both new extremes at the small end, and they are carry closes rather than trades.** TSLA
  10-30 410C and SPY 10-30 770C were sold into the open for **$15.00** and **$16.00** against worthless
  settlements, the two smallest entries on the page, below the **$25.00** from 2026-10-26. A strike that is left
  open overnight and closed for pennies registers here as a win, which is worth naming as a limitation of the
  measure: both were **losses** of **-$371.00** and **-$234.00** on the position.
  See [[mistakes/overnight-0-1-dte]]. (Verified: raw/2026-10-30.json; carry computed over data/fills/2026-10.json)
- **2026-10-29: exiting was right on all three settled strikes for +$1,873.00, against $395.00 of cash taken.**
  QQQ 713P settled **$2.33** worthless and the **$1,568.00** taken was the whole gain; SPY 768P settled worthless
  for **+$110.00** on a strike that realized **$5.00**; SPY 768C settled **$1.50** in and exiting still won by
  **$195.00**. The gap between exit margin and cash — **$1,873.00** against **$395.00** — is the widest on any
  single session, and it is the mirror of 2026-10-30, where the cash was good and the margin catastrophic.
  (Verified: raw/2026-10-29.json)
- **2026-10-26 is the first session where every same-day strike settled in the money and exiting still beat
  holding on all of them — and it is the margin that does it, not the direction.** Two strikes, both settled in:
  SPY 764C by **$1.29** against a **765.29** close and NVDA 215C by **$0.97** against **215.97**. Held, the
  fifteen SPY calls were worth **$1,935.00** against the **$2,205.00** taken and the two NVDA calls **$194.00**
  against **$219.00**, so exiting beat holding by **$270.00** and **$25.00**. Average exit premiums were
  **$1.47** and **$1.10** against intrinsics of **$1.29** and **$0.97** — 18 and 12.5 cents a contract of time
  value that the settlement did not pay for. Across the nine earlier sessions 13 same-day strikes settled in the
  money and exiting beat holding on just **2**; this session takes that to **4 of 15**.
  (Verified: raw/2026-10-26.json; computed over raw/2026-10-07…raw/2026-10-26)
- **2026-10-26 refutes the page's own framing from the other side: the candles said hold 20 times out of 21 and
  holding would have lost.** SPY rose over the following 30 minutes after **all nineteen** SPY exits, by
  **1.12** to **2.50**, and the close went further the same way on the 0DTE strike; NVDA rose after one of its
  two exits. The page opens by saying the post-exit window cannot fault an exit. Here the window *endorsed*
  holding, unanimously on SPY, and the settlement still favoured the exit. The window is no better as evidence
  for holding than against it: half an hour of favourable movement says nothing about an expiry four hours out.
  This is the mirror of 2026-10-21, where both measures said hold and holding won.
  (Verified: raw/2026-10-26.json, raw/2026-10-21.json)
- **2026-10-26 is the quietest update this ledger has had, which is proposal 5's demonstration.** Two strikes
  moved the net by **+$295.00**, from **+$15,712.00** to **+$16,007.00** — the smallest single-session move of
  the ten, against **+$9,035.00** on 2026-10-22 and **-$3,780.00** on 2026-10-16. The count moved usefully and
  the net did not: exiting is now right on **30 of 41** strikes, **73.2%**, after **71.8%** and **66.7%** on the
  two sessions before. (Verified: computed over raw/2026-10-07…raw/2026-10-26)
- **2026-10-26: NVDA 215C is the narrowest call this ledger holds.** Two contracts, **$141.00** of cost for
  **$219.00**, and exiting beat holding by **$25.00** — against a next-narrowest of **$113.00** on 2026-10-08.
  A strike this close is the undecidable case proposal 6 asked to be recorded as undecided rather than counted;
  it is counted here, and it is worth noting that it could go either way on a cent of settlement.
  (Verified: raw/2026-10-26.json; computed over raw/2026-10-07…raw/2026-10-26)
- **2026-10-23: the two strikes that settled in the money are exactly the two where holding won, and the candles
  said so both times.** Twelve same-day strikes with a settlement price: ten settled worthless and exiting took
  **$7,677.00** that holding would have returned as nothing, while SPY 762P cost **$780.00** and TSLA 370C
  **$207.00**. The day's net is **+$6,690.00**. What makes the session useful is not the net but that the two
  wrong exits were both visible at the time — the post-exit candles went the trade's way in both cases — which is
  the opposite of the 2026-10-16 case the page opens with.
  (Verified: raw/2026-10-23.json; computed over raw/2026-10-07…raw/2026-10-23)
- **2026-10-23: SPY 762P is the cleanest counter-case compiled — both measures said hold and the exit was taken
  anyway.** The session's only put: seven contracts bought 11:43:39 to 12:04:24 for **$835.00**, six sold at
  12:00:12 at 0.96 and one at 12:05:23 at 1.07 for **$683.00**, **-$152.00**. SPY **fell** after both exits,
  **-1.22** and **-0.58** over the next 30 minutes, which is the put's direction, and closed at **759.91**, so the
  put settled **$2.09** in the money. Held, the seven were worth **$1,463.00**: **+$628.00** instead of -$152.00,
  **$780.00** forgone. The page's own framing — "nothing went wrong in the window the post-exit candles cover" —
  does not apply here. (Verified: raw/2026-10-23.json)
- **2026-10-23 makes the put asymmetry the most interesting thing on this page.** Split the 39 strikes by side:
  **33 calls** return **+$21,276.00** with exiting right on 26 of them, while **6 puts** return **-$5,564.00**
  with exiting right on only 2. Puts are 6 of 39 strikes but **4 of the 11 misses**, and those four carry
  **-$6,326.00** of cost — including the three largest put misses, which are the first, third and fourth largest
  misses overall: **-$4,304.00** (QQQ 720P, 2026-10-16), **-$906.00** (QQQ 753P, 2026-10-08) and **-$780.00**
  (SPY 762P, 2026-10-23). Six strikes is a small sample and the two profitable put exits are real, so this is a
  question, not a finding: it is the first split of this ledger that does not reverse every session.
  (Verified: computed over raw/2026-10-07…raw/2026-10-23)
- **2026-10-23: the day the morning TSLA exits were right, which reverses Thursday.** TSLA 375C, fifteen contracts
  for **$1,547.00** sold for **$2,087.00** in nine exits inside 25 minutes: TSLA was **lower** 30 minutes later
  after 7 of the 9 and closed **$2.78** below the strike, so the whole position settled worthless. On 2026-10-22
  the same morning pattern on the same underlying was followed by rallies of **+11.72**, **+8.91** and **+5.37**
  and looked wrong all day. Same trade shape, same symbol, opposite answer one session apart.
  (Verified: raw/2026-10-23.json, raw/2026-10-22.json)
- **2026-10-22 is the first session where every same-day strike agreed, and it broke the aggregate.** Six same-day
  strikes, all six settled worthless: five SPXW calls at 7670–7710 against a **7639.70** proxy close, and SPY 767C
  against **763.97**. Holding the six would have cost the full **$9,841.00** of premium they carried; exiting
  returned **$9,035.00** more than holding. That single session took the running total from **-$13.00** to
  **+$9,022.00**. (Verified: raw/2026-10-22.json; computed over raw/2026-10-07…raw/2026-10-22)
- **2026-10-22 shows what the aggregate is worth.** One ordinary session moved it by **$9,035.00**, from
  **-$13.00** to **+$9,022.00**, on a sample of 27 strikes. The proposal added 2026-10-21 said to stop reporting
  the net; this is the demonstration, and it happens to point the other way from the 2026-10-16 tail.
  (Verified: computed over raw/2026-10-07…raw/2026-10-22)
- **2026-10-22: the clean case where the candles and the close agreed 15 times out of 15.** SPY 10-22 767C, twenty
  contracts for **$2,581.00** sold for **$2,660.00**, **+$79.00**. SPY was lower 30 minutes after **every one of
  the 15 exits**, by **0.15** to **3.77**, and closed **$3.03** below the strike. The usual defence of an exit and
  the usual refutation of it are both absent: nothing here argues for holding. (Verified: raw/2026-10-22.json)
- **2026-10-22: the largest single pro-exit entry so far.** SPXW 10-22 7710C, 22 contracts carrying **$3,625.00**,
  sold for **$3,580.00** across 14 exits, then settled **70.30** out of the money. Holding returned **-$3,625.00**,
  so exiting beat it by **$3,580.00** — second only in magnitude to the **-$4,304.00** of 2026-10-16, and opposite
  in sign. The two tails now face each other. (Verified: raw/2026-10-22.json)
- **2026-10-21 erased the reversal with two contracts.** SPY 10-21 769C, two contracts bought for **$291.00** and
  both sold for **$358.00**, **+$67.00**. SPY closed at **773.10**, so the call settled **$4.10** in the money,
  **$410.00** a contract. Held, the two were worth **$820.00**: **+$529.00** instead of +$67.00, so exiting cost
  **$462.00**. That one strike took the running total from **+$449.00** to **-$13.00** across 21 strikes — the
  smallest position in the series moving the aggregate further than the direction the previous two sessions had
  established. (Verified: raw/2026-10-21.json; computed over raw/2026-10-07…raw/2026-10-21)
- **2026-10-21 is the case where the candles agreed with the settlement.** Both exits were followed by SPY rising,
  **+1.58** and **+0.95** over the next 30 minutes, and the close went further the same way. The usual defence of
  an exit — that the next half hour looked fine — is not available here. (Verified: raw/2026-10-21.json)
- **2026-10-19 and 2026-10-20 reversed the ledger.** The two sessions added **+$3,386.00**, turning a running
  **-$2,937.00** through 2026-10-16 into **+$449.00** across all 20 compiled same-day strikes. On the evidence to
  2026-10-16 exiting early looked like the expensive habit; across 20 strikes it is now slightly the cheaper one.
  (Verified: computed over raw/2026-10-07…raw/2026-10-20)
- 2026-10-20: SPY 10-20 768C. Nineteen contracts bought for **$3,179.00** and all nineteen sold for **$3,590.00**,
  **+$411.00**. SPY closed at **769.01**, so the call settled only **$1.01** in the money, **$101.00** a contract.
  Held, the nineteen were worth **$1,919.00** — **-$1,260.00** against cost. Exiting beat holding by **$1,671.00**,
  the largest margin either way so far. (Verified: raw/2026-10-20.json)
- 2026-10-20: the same session also shows the other side, small. SPY 10-20 766C, two contracts for **$236.00** sold
  for **$287.00**, settled **$3.01** in the money. Held they were worth **$602.00**, so exiting cost **$315.00**.
  Two same-day SPY calls, three strikes apart, opposite answers. (Verified: raw/2026-10-20.json)
- 2026-10-19: SPY 10-19 767C. Sixteen contracts bought for **$1,842.00** and all sixteen sold for **$2,030.00**.
  SPY closed at **766.54**, **$0.46** short of the strike, so the whole position settled worthless and holding
  would have returned **-$1,842.00**. Exiting beat holding by **$2,030.00**. (Verified: raw/2026-10-19.json)
- 2026-10-16: QQQ 10-16 720P. Five contracts bought for **$639.00** and all five sold by 10:19:58 for **$766.00**,
  a **+$127.00** day. QQQ closed at **709.86**, so the put settled **$10.14** in the money, **$1,014.00** a
  contract. Held, the five were worth **$5,070.00**: **+$4,431.00** instead of +$127.00, and **$4,304.00** forgone.
  (Verified: raw/2026-10-16.json)
- 2026-10-16: the 10-candle window hid it completely. QQQ rose after every one of the four exits, **+1.46**,
  **+2.01**, **+1.98** and **+1.98** over the following 30 minutes, so each exit read as correct at the time and
  for half an hour after. (Verified: raw/2026-10-16.json)
- 2026-10-16: for contrast, the same session's TSLA 10-16 377.5C was exited on the same logic twelve minutes earlier
  and that exit was right — TSLA closed at **354.59** against a 377.50 strike, so holding would have cost the full
  **$378.00**. One rule, two opposite outcomes, one day. (Verified: raw/2026-10-16.json)

## Count so far



**Added 2026-12-28, recomputed over every compiled raw day.** The ledger stands at **117 same-day strikes**
with a settlement price, seen on **30** compiled days. Exiting beat holding on **88** and cost money on **29**,
a count rate of **75.2%**; the net is **+$52,554.00**. The two new sessions move it **+$3,832.00** — 2026-12-24
**+$4,716.00** on four beats, 2026-12-28 **-$884.00** on its single miss.
(Verified: computed over raw/2026-10-07…raw/2026-12-28)

**Twenty-nine misses, one added, and the in-the-money property has its first exception.** The worthless tail
goes to **74 of 74** right by construction, taking 2026-12-24's three worthless strikes. The in-the-money tail
is **43** strikes, **14** right, **32.6%** — and it now contains **both** a beat and a miss from this reading:
2026-12-24's 392.5C settled **0.33** in the money and exiting still beat holding by **$1,291.00**, while
2026-12-28's 736C settled **2.65** in the money and exiting cost **$884.00**. **Every miss the page records
still sits in the in-the-money tail, across all 117 strikes; what is new is that depth in the money is what
separates a beat from a miss inside it.**
(Verified: computed over raw/2026-10-07…raw/2026-12-28)

**This reading is a clean recomputation and it sits below the carried base.** Recomputing the whole series
gives **112** strikes through 2026-12-11 against the **119** that reading carried, with **84** beats and
**28** misses against **91** and **28**, and a net of **+$48,722.00** against **+$50,888.00**. The 2026-12-11
reading already recorded a recomputation at **122** and flagged the open question — whether a same-day strike
closed in unequal size belongs in the ledger — and this pass excludes them, which is the likely source of the
gap in both directions. **The miss column is stable across all three passes at 28–29; the strike count is
not.** (Verified: computed over raw/2026-10-07…raw/2026-12-28; the 2026-12-11 reading below)

**Superseded below.** The reading that follows was computed through 2026-12-11.

**Added 2026-12-11, counting 2026-12-11, cumulative with the 2026-12-10 reading.** The ledger goes to **119
same-day strikes** with a settlement price, seen on **28** compiled days: the previous reading's **116** plus
this session's **three**. Exiting beat holding on **91** and cost money on **28**, so the count series reads
57.1%, 66.7%, 71.8%, 73.2%, 75.0%, 72.0%, 75.9%, 77.6%, 78.9%, 78.4%, 79.2%, 76.5%, 74.7%, 74.7%, 74.5%,
74.7%, 75.9%, 76.7%, **76.5%**. The net is **+$50,888.00**, moved **+$1,461.00** by the three new strikes.
**The three-reading rise has stopped, at two-tenths of a point, and nineteen readings now sit inside 22.1
points.** (Verified: raw/2026-12-11.json; cumulative with the 2026-12-10 reading)

**Twenty-eight misses, one added, and the in-the-money property still holds without exception.** The two
worthless strikes take the worthless tail to **78 of 78** right by construction; the in-the-money tail goes to
**13 of 41**, **31.7%**, from 13 of 40. **No miss has ever sat outside that tail across 119 strikes**, and
this session's miss is the 28th.
(Verified: computed over raw/2026-10-07…raw/2026-12-11)

**An independent recomputation of the whole series disagrees with the base by three strikes, all in the
worthless tail.** Recomputing every compiled day gives **122** strikes through 2026-12-11 and **119** through
2026-12-10, where that reading carried **116**; the three extra are worthless-tail strikes worth **$34.00**
between them, and the recomputation reproduces the in-the-money tail (**40** strikes, **13** right) and the
miss column (**27**) through 2026-12-10 exactly. **The figures above follow the page's cumulative convention;
the open question is whether a same-day strike closed in unequal size belongs in the ledger, and it changes
the rate by less than a point either way.** (Verified: computed over raw/2026-10-07…raw/2026-12-11)

**Superseded below.** The reading that follows was computed through 2026-12-10.

**Added 2026-12-10, counting 2026-12-10, cumulative with the 2026-12-09 reading.** The ledger goes to **116
same-day strikes** with a settlement price, seen on **27** compiled days: the previous reading's **112** plus
this session's **four**. Exiting beat holding on **89** and cost money on **27**, so the count series reads
57.1%, 66.7%, 71.8%, 73.2%, 75.0%, 72.0%, 75.9%, 77.6%, 78.9%, 78.4%, 79.2%, 76.5%, 74.7%, 74.7%, 74.5%,
74.7%, 75.9%, **76.7%** — eighteen readings inside **22.1** points and the last six inside **2.0**. The net is
**+$49,427.00**, moved **+$4,039.00** by the four new strikes. **The count rate has now risen for a third consecutive reading — 74.5%, 75.9%, 76.7% — on a session that
added only four strikes.**
(Verified: raw/2026-12-10.json; cumulative with the 2026-12-09 reading)

**Twenty-seven misses, unmoved, and the in-the-money property still holds without exception.** All four new
strikes settled worthless, so the worthless tail goes to **76 of 76** right by construction and the
in-the-money tail stays at **13 of 40**, **32.5%**. **No miss has ever sat outside that tail across 116
strikes**, and the miss column is unmoved at **27**.
(Verified: computed over raw/2026-10-07…raw/2026-12-10)

**Two consecutive sessions have now supplied the page, after a three-session drought.** 2026-12-09 gave
**13** strikes and this session **four** — **14.7%** of the whole ledger across two days — because both traded
same-day strikes with bars present. **The intake is a function of what gets traded, not of the market**: this
session ran one hour and still produced four scorable strikes, while 2026-12-08 ran three and produced none.
(Verified: raw/2026-12-08.json, raw/2026-12-09.json, raw/2026-12-10.json)

**Superseded below.** The reading that follows was computed through 2026-12-09.


**Added 2026-12-09, counting 2026-12-09, cumulative with the 2026-12-07 reading.** The ledger goes to **112
same-day strikes** with a settlement price, seen on **26** compiled days: the previous reading's **99** plus
this session's **13**. Exiting beat holding on **85** and cost money on **27**, so the count series reads
57.1%, 66.7%, 71.8%, 73.2%, 75.0%, 72.0%, 75.9%, 77.6%, 78.9%, 78.4%, 79.2%, 76.5%, 74.7%, 74.7%, 74.5%,
74.7%, **75.9%** — seventeen readings inside **22.1** points and the last five inside **1.4**. The net is
**+$45,388.00**, moved **+$9,031.00** by the thirteen new strikes — **the largest single-session move the net
has ever taken** — while the count rate moved **1.2** of a point. **The page's standing reading survives its
largest test by a wide margin: the count is the series and the net is noise.**
(Verified: raw/2026-12-09.json; cumulative with the 2026-12-07 reading)

**Twenty-seven misses, and the in-the-money property still holds without exception.** Eleven of the thirteen
new strikes settled worthless, so the worthless tail goes to **72 of 72** right by construction; the two that
finished in the money are both misses, so the in-the-money tail is **13 of 40**, **32.5%**, down from **13 of
38** and **34.2%**. **No miss has ever sat outside that tail across 112 strikes.**
(Verified: computed over raw/2026-10-07…raw/2026-12-09)

**The three-session drought broke all at once.** 2026-12-04 had **29** exits and no bars, so none could be
scored; 2026-12-07 gave **one** strike and 2026-12-08 **none**. This session gave **13** — more than the
previous four sessions combined and **11.6%** of the whole ledger in one day — because it traded same-day
strikes on five underlyings and had bars for all of them.
(Verified: raw/2026-12-04.json, raw/2026-12-07.json, raw/2026-12-08.json, raw/2026-12-09.json)

**Superseded below.** The reading that follows was computed through 2026-12-07.


**Added 2026-12-07, counting 2026-12-07.** The ledger goes to **99 same-day strikes** with a settlement price,
seen on **25** compiled days: the 2026-12-03 reading's **98** plus this session's one. Exiting beat holding on
**74** and cost money on **25**, so the count series reads 57.1%, 66.7%, 71.8%, 73.2%, 75.0%, 72.0%, 75.9%,
77.6%, 78.9%, 78.4%, 79.2%, 76.5%, 74.7%, 74.7%, 74.5%, **74.7%** — sixteen readings inside **22.1** points and
the last five inside **0.5**. The net is **+$36,357.00**, moved **+$529.00** by the one new strike, which
changed the count rate by **0.2** of a point. **The page's standing reading survives a fourth consecutive test:
the count is the series and the net is noise.** (Verified: raw/2026-12-07.json; cumulative with the 2026-12-03
reading)

**Twenty-five misses, and the in-the-money property still holds without exception.** The new strike settled
worthless, so the worthless tail goes to **61 of 61** right by construction and the in-the-money tail is
unchanged at **13 of 38**, **34.2%**. No miss has ever sat outside that tail, and this session supplied no
candidate for one. (Verified: computed over raw/2026-10-07…raw/2026-12-07)

**Two sessions in a row have given the page almost nothing, for opposite reasons.** 2026-12-04 had **29** exits
over **148** contracts and no bars, so none of it could be scored; 2026-12-07 has bars and **31** exits but only
**one** strike that is both same-day and bought-and-sold inside the session. The ledger has moved by one strike
in two of the journal's three largest sessions by fill count.
(Verified: raw/2026-12-04.json, raw/2026-12-07.json)

**Superseded below.** The reading that follows was computed through 2026-12-03.

**Added 2026-12-03, counting 2026-12-02 and 2026-12-03.** The ledger goes to **98 same-day strikes** with a
settlement price, seen on **24** compiled days. Exiting beat holding on **73** and cost money on **25**, so the
count series reads 57.1%, 66.7%, 71.8%, 73.2%, 75.0%, 72.0%, 75.9%, 77.6%, 78.9%, 78.4%, 79.2%, 76.5%, 74.7%,
74.7%, **74.5%** — fifteen readings inside **22.1** points and the last four inside **0.5**. The net is
**+$35,828.00**, moved **+$4,508.00** by the seven new strikes, and that move changed the count rate by
**0.2** of a point. The page's standing reading survives a third consecutive test: the count is the series and
the net is noise. (Verified: computed over raw/2026-10-07…raw/2026-12-03)

**Twenty-five misses, and the in-the-money property still holds without exception.** Of the **98** strikes,
**38** settled in the money and **60** worthless: right on **60 of 60** worthless by construction and **13 of
38**, **34.2%**, on the rest, against 12 of 35 and 34.3% at the previous reading. All **25** misses sit in the
in-the-money tail, which is **38.8%** of the ledger. The two new misses — NVDA 12-02 150C and SPY 12-03 735C —
are both in-the-money calls, as every miss on the page has been.
(Verified: computed over raw/2026-10-07…raw/2026-12-03)

Split by side, calls go to **+$39,524.00** over **85** strikes and puts are unchanged at **-$3,696.00** over
**13**. All seven new strikes are calls; no put has been traded on expiry day since the ledger last moved.
(Verified: computed over raw/2026-10-07…raw/2026-12-03)

**A distinction worth carrying forward.** 2026-12-02 scored **four** of **five** exits as correct while three of
those exits were dumps below their own ladder, costing **-$1,985.00** against basis. This ledger measures only
whether being out beat holding to settlement; it is silent on the price paid to get out. Read it beside
[[mistakes/dump-below-the-ladder]] rather than on its own.
(Verified: raw/2026-12-02.json, bars present)

**Superseded below.** The reading that follows was computed through 2026-12-01.

**Added 2026-12-01, counting 2026-12-01.** The ledger goes to **91 same-day strikes** with a settlement price,
seen on **22** compiled days. Exiting beat holding on **68** and cost money on **23**, so the count series is
flat for the first time: 57.1%, 66.7%, 71.8%, 73.2%, 75.0%, 72.0%, 75.9%, 77.6%, 78.9%, 78.4%, 79.2%, 76.5%,
74.7%, **74.7%**, fourteen readings inside **22.1** points. The net is **+$31,320.00**, moved **+$8,639.00** by
four strikes — the third-largest single-session move the net has taken — and that move changed the count rate by
**0.01** of a point. That is the sharpest demonstration the page has of its own standing reading: the count is the series and
the net is noise. (Verified: computed over raw/2026-10-07…raw/2026-12-01)

**Twenty-three misses, and the in-the-money property still holds without exception.** Of the 91 strikes, **35**
settled in the money and **56** worthless: right on **56 of 56** worthless by construction and **12 of 35**,
**34.3%**, on the rest, down from 12 of 34 and 35.3%. All **23** misses sit in the in-the-money tail, which is
**38.5%** of the ledger. The three new worthless strikes are the largest block added to that column since
2026-11-20. (Verified: computed over raw/2026-10-07…raw/2026-12-01)

Split by side, calls go to **+$35,016.00** over **78** strikes and puts are unchanged at **-$3,696.00** over
**13**. All four new strikes are calls, so the call book takes the whole of the gain and the call miss count
rises from **16** to **17**. Puts are **14.3%** of the strikes and **26.1%** of the misses, continuing the drift
away from the **37.5%** ratio held until 2026-11-27. No put has reached this ledger since 2026-11-24.
(Verified: computed over raw/2026-10-07…raw/2026-12-01)

**Added 2026-11-30, counting 2026-11-30.** The ledger goes to **87 same-day strikes** with a settlement price,
seen on **21** compiled days. Exiting beat holding on **65** and cost money on **22**, so the count series falls
for the second reading running: 57.1%, 66.7%, 71.8%, 73.2%, 75.0%, 72.0%, 75.9%, 77.6%, 78.9%, 78.4%, 79.2%,
76.5%, **74.7%**, thirteen readings inside **22.1** points. The net is **+$22,681.00**, moved **+$2,764.00** by
six strikes. The count remains the stable series and the net remains noise.
(Verified: computed over raw/2026-10-07…raw/2026-11-30)

**Twenty-two misses, and the in-the-money property still holds without exception.** Of the 87 strikes, **34**
settled in the money and **53** worthless: right on **53 of 53** worthless by construction and **12 of 34**,
**35.3%**, on the rest, down from 11 of 30 and 36.7%. All **22** misses sit in the in-the-money tail, which is
**39.1%** of the ledger — a property that has now held on every reading this page has made. The two new
worthless strikes are the first added to that column since 2026-11-24.
(Verified: computed over raw/2026-10-07…raw/2026-11-30)

Split by side, calls go to **+$26,377.00** over **74** strikes and puts are unchanged at **-$3,696.00** over
**13**. All six new strikes are calls, so the call book takes the whole of the gain and the call miss count
rises from **13** to **16**. Puts are **14.9%** of the strikes and **27.3%** of the misses, continuing away from
the **37.5%** ratio held until 2026-11-27, and this time it moved because the calls were right rather than
because they were wrong. **27** of the **38** compiled sessions have produced no put at all.
(Verified: computed over raw/2026-10-07…raw/2026-11-30)

**Added 2026-11-27, counting 2026-11-27.** The ledger goes to **81 same-day strikes** with a settlement price,
seen on **20** compiled days. Exiting beat holding on **62** and cost money on **19**, so the count series falls
for the first time in three readings: 57.1%, 66.7%, 71.8%, 73.2%, 75.0%, 72.0%, 75.9%, 77.6%, 78.9%, 78.4%,
79.2%, **76.5%**, twelve readings inside **22.1** points. The net is **+$19,917.00**, moved **-$4,232.00** by
four strikes. That is the fifth-largest single-session move by size and the second-largest loss, behind the
**-$9,597.00** of 2026-10-30. The count remains the stable series and the net remains noise.
(Verified: raw/2026-11-27.json; computed over raw/2026-10-07…raw/2026-11-27)

**Nineteen misses, and three of them arrived at once — the heaviest single-session addition to the miss column
this page has taken.** Of the 81 strikes, **30** settled in the money and **51** worthless: right on **51 of
51** worthless by construction and **11 of 30**, **36.7%**, on the rest, down from **10 of 26** and 38.5%. All
four new strikes settled in the money, which is the first time a session added nothing to the worthless column
while adding four to the ledger. The in-the-money tail is **37.0%** of the ledger and still carries **all 19**
misses, a property that has held on every reading this page has made.
(Verified: raw/2026-11-27.json; computed over raw/2026-10-07…raw/2026-11-27)

Split by side, calls go to **+$23,613.00** over **68** strikes and puts are unchanged at **-$3,696.00** over
**13**. All four new strikes are calls, so the call book takes the whole of the loss and the call miss count
rises from **10** to **13**. Puts are now **16.0%** of the strikes and **31.6%** of the misses, the first
reading to break the **37.5%** ratio the page has recorded since 2026-10-30, and it broke because the calls
missed rather than because the puts improved.
(Verified: raw/2026-11-27.json; computed over raw/2026-10-07…raw/2026-11-27)

**Added 2026-11-24, counting 2026-11-24.** The ledger goes to **77 same-day strikes** with a settlement price,
seen on **19** compiled days. Exiting beat holding on **61** and cost money on **16** — unchanged in absolute
terms, so the count series rises to 57.1%, 66.7%, 71.8%, 73.2%, 75.0%, 72.0%, 75.9%, 77.6%, 78.9%, 78.4%,
**79.2%**, its highest reading and eleven readings inside **22.1** points. The net is **+$24,149.00**, moved
**+$1,237.00** by three small strikes.

**Sixteen misses, and none added in two sessions.** The settlement-margin cut holds: of the 77 strikes, **26**
settled in the money and **51** worthless, right on **51 of 51** worthless by construction and **10 of 26**,
**38.5%**, on the rest, up from **9 of 25** and 36.0%. The new in-the-money strike, SPY 718C, settled **$0.79**
past its strike against **$3.06** of premium taken — the third consecutive in-the-money addition to settle inside
**$1.62** of the strike, and the second of those three to be right. The in-the-money tail is **33.8%** of the
ledger and still carries **all 16** misses.

Split by side, calls go to **+$27,845.00** over **64** strikes and puts to **-$3,696.00** over **13**. Both new
puts are right, which is the first pair of correct puts on this page since 2026-11-13 and cuts the put deficit by
**$1,010.00** in one session; puts are now **16.9%** of the strikes and **37.5%** of the misses, the ratio this
page has recorded since 2026-10-30.
(Verified: raw/2026-11-24.json; computed over raw/2026-10-07…raw/2026-11-24)

**Added 2026-11-24, counting 2026-11-23.** The ledger stands at **74 same-day strikes** with a settlement price,
seen on **18** compiled days. Exiting beat holding on **58** and cost money on **16**, and the net is
**+$22,912.00**. Three strikes were added, **2** right for **+$2,300.00** and **1** wrong for **-$128.00**. The
count series reads 57.1%, 66.7%, 71.8%, 73.2%, 75.0%, 72.0%, 75.9%, 77.6%, 78.9%, **78.4%** — ten readings inside
21.8 points, against a net that has now moved by **+$2,172.00** after **+$1,359.00**, **+$599.00**,
**+$10,499.00** and **-$9,597.00** on single updates. The count remains the stable series and the net remains
noise.

The settlement-margin cut takes its first in-the-money addition since 2026-11-17 and splits it. Of the 74
strikes, **25** settled in the money and **49** worthless: right on **49 of 49** worthless by construction, and
**9 of 25**, **36.0%**, on the rest, up from **8 of 23** and **34.8%**. Both new in-the-money strikes settled
within **$1.62** of their strike — SPY 722C **$0.42** inside and right, TSLA 387.5P **$1.62** inside and wrong —
which is the cut working exactly as the page has stated it since 2026-10-26: what separates the right from the
wrong is how far past the strike the close lands relative to the premium taken. The in-the-money tail is now
**33.8%** of the ledger and still carries **all 16** misses.

Split by side, calls go to **+$27,618.00** over **63** strikes and puts to **-$4,706.00** over **11**. The TSLA
387.5P is the first put traded since 2026-11-13 and the **6th** of the **16** misses; puts are **14.9%** of the
strikes and **37.5%** of the misses, a ratio that has held across every update since 2026-10-30.
(Verified: raw/2026-11-23.json; computed over raw/2026-10-07…raw/2026-11-23)

Seen on 13 compiled days, over **58 same-day strikes** with a settlement price. Exiting beat holding on **44** of
them and cost money on **14**, and the net is **+$18,782.00**. The net is now demonstrably not a statistic: it has
read **-$2,937.00**, **+$449.00**, **-$13.00**, **+$9,022.00**, **+$15,712.00**, **+$16,007.00**, **+$17,880.00**,
**+$8,283.00** and **+$18,782.00** on consecutive updates, changing sign on three of the nine, **halving** on the
eighth and **more than doubling** on the ninth. The count is the stable series: **44 of 58**, **75.9%**, having run
**57.1%**, **66.7%**, **71.8%**, **73.2%**, **75.0%**, **72.0%** and **75.9%** — an 18.8-point spread across seven
updates against a net that has moved by **$9,597.00** and then **$10,499.00** in single sessions. The two largest
entries are still **-$5,084.00** and **-$4,318.00**, both from 2026-10-30; the largest positives are
**+$3,580.00** (2026-10-22) and **+$2,968.00** (2026-11-02) and the smallest are **$15.00** and **$16.00**
(2026-10-30). Split by side, calls are **+$23,708.00** over **49** strikes and puts **-$4,926.00** over **9**;
puts are 15.5% of the strikes and **5** of the **14** misses, and no put has been traded since 2026-10-30.

The settlement-margin cut added on 2026-10-26 is now the page's firmest finding, and 2026-11-02 sharpened it by
adding nothing to it. Of the 58 strikes, **19** settled in the money and **39** settled worthless; exiting was
right on **39 of 39** of the worthless ones by construction and on only **5 of 19** of the rest. The eight strikes
added on 2026-11-02 are all worthless settlements, so a session that moved the net by **+$10,499.00** left the
in-the-money count exactly where 2026-10-30 put it. The whole of this ledger's risk sits in that tail, and within
it what separates the 5 from the 14 is how far past the strike the close lands relative to the premium taken.
(Verified: computed over raw/2026-10-07…raw/2026-11-02)

**Added 2026-11-23, counting 2026-11-20.** The ledger stands at **71 same-day strikes** with a settlement
price, seen on **17** compiled days. Exiting beat holding on **56** and cost money on **15**, and the net is
**+$20,740.00**. The count series reads **57.1%**, 66.7%, 71.8%, 73.2%, 75.0%, 72.0%, 75.9%, 77.6%, **78.9%** —
a nine-reading spread of 21.8 points. Four strikes were added, all right, for **+$1,359.00**, the fourth
unanimous session.

The settlement-margin cut is untouched by this session and that is the point. All four new strikes settled
worthless, so the split moves to **23** in the money and **48** worthless: right on **48 of 48** worthless by
construction, and still **8 of 23**, **34.8%**, on the rest. The in-the-money tail last grew at the 2026-11-17
update, which added **4** of them and with them the **-$3,762.00** miss on META 11-13 635C. It holds every one
of the **15** misses and both of the two largest entries, **-$5,084.00** and **-$4,318.00**, and it is **32.4%**
of the ledger carrying **100%** of its downside.

Split by side, calls are **+$25,318.00** over **61** strikes and puts **-$4,578.00** over **10**. No put has been
traded since 2026-11-13; all four new strikes are calls.
(Verified: raw/2026-11-20.json; computed over raw/2026-10-07…raw/2026-11-20)

**Added 2026-11-17, counting 2026-11-11 to 2026-11-13.** The ledger stands at **67 same-day strikes** with a
settlement price, seen on **16** compiled days. Exiting beat holding on **52** and cost money on **15**, and the
net is **+$19,381.00**. The count series continues its narrow drift — **57.1%**, 66.7%, 71.8%, 73.2%, 75.0%,
72.0%, 75.9%, **77.6%** — an eight-reading spread of 20.5 points, against a net that has now moved by
**-$9,597.00**, **+$10,499.00** and **+$599.00** in single sessions. Nine strikes were added for a net of
**+$599.00**: eight of them right for **+$4,361.00**, one wrong for **-$3,762.00**. The page's own instruction to
report the count and the two tails rather than the net holds up well here, since the net barely moved while the
session underneath it was the worst compiled.

The settlement-margin cut is now the firmest finding in the wiki. Of the 67 strikes, **23** settled in the money
and **44** settled worthless; exiting was right on **44 of 44** worthless by construction and on **8 of 23** of
the rest, **34.8%**. The four in-the-money strikes added this week split **3** right and **1** wrong, and the one
wrong is **-$3,762.00** against **+$588.00** from the three right — the same shape as every earlier reading, where
the in-the-money tail carries all of the risk and most of the magnitude.

Split by side, calls are **+$23,959.00** over **57** strikes and puts **-$4,578.00** over **10**. SPY 11-13 751P
is the first put traded since 2026-10-30 and was right, by **+$348.00**; puts remain 14.9% of the strikes and
**5** of the **15** misses. (Verified: computed over raw/2026-10-07…raw/2026-11-13)

## What to do about it
Proposals only; Ty decides.

1. Record the settlement price of every same-day strike traded, not just the next 10 candles. One day's evidence
   already shows the two disagreeing, and the day page would have read "exits were fine" on the candles alone.
   (Verified: raw/2026-10-16.json)
2. Do not turn this into "hold 0DTE to expiry". The same session's other strike expired worthless, and holding it
   would have cost **$378.00**; a single pair of opposite outcomes settles nothing.
   (Verified: raw/2026-10-16.json)
3. The testable question is narrower: when a same-day position is closed for a gain of under $100 per contract and
   the underlying later settles further the trade's way, how often and by how much. That needs more than one day.
   (Assumption: one observation, no rule proposed yet)
4. **Added 2026-10-20: drop "exiting early is costing money" as a working conclusion.** It was read off one strike
   on 2026-10-16 and two sessions reversed it — 12 of 20 strikes now favour exiting and the net is **+$449.00**.
   What survives is that the result is driven by tails, not by the typical strike: the two biggest entries are
   **+$2,030.00** and **-$4,304.00**. Size the position, not the exit rule.
   (Verified: computed over raw/2026-10-07…raw/2026-10-20)
5. **Added 2026-10-21: stop reporting the net at all.** Two contracts took it from +$449.00 to -$13.00 in one
   session, which is the clearest possible demonstration that the sign of this total carries no information at 21
   strikes. Report the per-strike distribution and the two tails; leave the aggregate out of the weekly until the
   sample is large enough that one strike cannot flip it.
   (Verified: computed over raw/2026-10-07…raw/2026-10-21)
6. **Added 2026-10-22: separate the proxy-settled strikes from the rest.** Five of the six strikes this session
   were SPXW, and the collector carries no SPX bars, so their settlement check is the **SPY × 10** proxy. Here the
   margin was 30 to 70 points and the answer is safe either way, but a strike within a few points of the proxy
   close is not decidable and should be recorded as undecided rather than counted in this ledger.
   (Verified: raw/2026-10-22.json)
7. **Added 2026-10-22: the net is now confirmed useless and proposal 5 stands.** It has read -$2,937.00,
   +$449.00, -$13.00 and +$9,022.00 on four consecutive updates. Report the count of strikes each way and the two
   tails, and nothing else, until the sample is large enough that one session cannot move it by $9,035.00.
   (Verified: computed over raw/2026-10-07…raw/2026-10-22)

8. **Added 2026-10-23: split this ledger by call and put before anything else.** It is the only cut that has not
   reversed on the next session: 33 calls **+$21,276.00** with exiting right 26 times, 6 puts **-$5,564.00** with
   exiting right twice, and three of the four largest misses are puts. The action is to keep the two counts
   separately from here on, not to change an exit rule on six strikes. If the put side still reads this way at
   fifteen or twenty strikes, the question becomes whether a falling underlying is being treated as a reason to
   close a put. (Verified: computed over raw/2026-10-07…raw/2026-10-23)
9. **Added 2026-10-23: the candles are not always the alibi.** The page opens by saying the post-exit window
   cannot fault these exits. On both of this session's misses the window went the trade's way and the close went
   further, so both were visible without the settlement price. Record, per miss, whether the 10-candle window
   agreed with the exit or not — that separates the misses that were knowable at the time from the ones only
   settlement reveals. (Verified: raw/2026-10-23.json)
10. **Added 2026-10-26: split this ledger on settlement margin, not on in-the-money or not.** All 26 strikes that
    settled worthless favoured exiting by construction, and only **4 of the 15** that settled in the money did,
    so the only question this ledger really asks is what happens in that tail. The measurable version is
    intrinsic-at-settlement minus average exit premium, per contract: on 2026-10-26 it was **-$0.18** and
    **-$0.125** and exiting won, on 2026-10-16 it was **+$8.61** on the QQQ put and holding won by $4,304.00.
    Record that one number per strike and the 11 misses should separate from the 4 cleanly, which neither the net
    nor the 10-candle window does. (Verified: computed over raw/2026-10-07…raw/2026-10-26)
11. **Added 2026-10-26: drop the 10-candle window as evidence either way.** Proposal 9 asked whether the window
    agreed with each miss. Run on this session it agreed with holding on 20 of 21 exits and holding lost on both
    settled strikes, so the window has now been wrong in both directions — it hid the cost completely on
    2026-10-16 and it argued for a hold that would have lost on 2026-10-26. Keep recording it, because it is what
    a decision could actually see at the time, but stop treating agreement or disagreement with it as evidence
    about the exit. (Verified: raw/2026-10-26.json, raw/2026-10-16.json)
12. **Added 2026-11-02: report this ledger beside the session's realized cash, never alone.** This session scored
    **8 of 8** pro-exit and **+$10,499.00**, its best ever, on a day the account lost **$522.00** and the same-day
    book lost **$1,867.00**. The ledger asks only whether the exit beat holding to expiry; it is silent on whether
    the position should have been opened, and read on its own it endorses the worst 0DTE session compiled. Pair
    every update with the realized result of the same strikes so a unanimous page cannot be mistaken for a good
    day. (Verified: raw/2026-11-02.json; computed over raw/2026-10-07…raw/2026-11-02)
13. **Added 2026-11-02: test the all-worthless signature.** On all three sessions where every same-day strike
    settled worthless the strikes were bought above a market that fell away, and the two with a wide book are the
    two worst same-day sessions on record: **-$806.00** over six strikes (2026-10-22) and **-$1,867.00** over
    eight (2026-11-02). The measurable version is the sign and size of the underlying's move from first entry to
    settlement, recorded per session. If a unanimous pro-exit reading keeps coinciding with the worst cash, this
    page is detecting a bad session rather than a good exit.
    (Verified: computed over raw/2026-10-07…raw/2026-11-02)
