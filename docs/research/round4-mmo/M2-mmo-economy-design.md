# M2 · MMO Economy Design — Virtual Economies at Parallel-Optimizer Scale

> **Consumer note:** This document is a knowledge base for an autonomous AI game-design agent (Claude Code, headless). Every rule is stated as a testable imperative. Failure modes are named. Each major claim is tagged: ✅ verified (≥2 independent/primary sources) · ⚠️ sourced-but-unverified (1 source, secondary, or a self-reported estimate) · ❌ refuted / insufficient evidence.

---

## TL;DR

- **Use the open faucet-and-drain model, never a closed-loop resource bank.** Ultima Online's original fixed-quantity economy collapsed when thousands of players hoarded and mass-crafted in parallel; designers had to disconnect output from input — resources spawn from thin air (the faucet), get destroyed on use (the drain). Single-player circulation intuitions do not survive parallel optimization. (Simpson, *The In-game Economics of Ultima Online*; Koster) ✅
- **Sinks only work when the player feels they received value.** Consumables are the most politically feasible drain; taxes, confiscation, and raised decay rates read as punishment and get rejected by the playerbase. A currency tax alone does not fix *item* oversupply — you also need scalable item deletion. (Simpson; Jagex OSRS) ✅/⚠️
- **Mudflation is endemic, not a tuning bug.** It is implicit in any level-and-power system with infinite inflows; raising the cap is a discrete inflation shock on top of the continuous baseline. Refusing cap raises (plus orthogonal advancement, item binding, and decay) slows it but never cures it. (Koster) ⚠️
- **The gold standard is instrumentation, not tuning.** EVE Online hired the first MMO staff economist in 2007 and still publishes itemized faucet/sink accounting, direct money-supply measurement, and Laspeyres price indices — and lets the index drive sink design. (CCP Quarterly/Monthly Economic Reports) ✅/⚠️
- **Sanctioned RMT is harm reduction that turns you into a central banker.** Once EVE's PLEX became the highest-trade-value item, CCP had to monitor velocity of money (MV=PQ) and reserve unannounced market intervention. The safe generator-tunable surface is sink rates, consumable costs, and buyback caps gated by telemetry; faucet architecture, binding boundaries, and sanctioned-RMT policy demand hand-authoring and an economist's eye. (CCP QEN Q4 2010) ⚠️

---

## Key Findings

1. **A closed-loop economy fails under parallel hoarding.** UO's original design recirculated a fixed global resource pool; players drained the bank faster than it recovered (mass-crafting wool to grind skills until it could no longer spawn sheep), forcing the switch to open faucet-and-drain. ✅
2. **A progression system silently becomes an economic faucet.** UO's improve-by-doing skills gave players a non-demand incentive to over-produce, and designers made NPC shopkeepers print gold to buy the unsellable output — turning skill training itself into a gold faucet. ⚠️
3. **Exploits are found faster than fixes can ship.** A single UO dupe caused hyperinflation estimated in the hundreds-of-thousands-to-millions range; per "Hacker's Law," the server can never patch as fast as it is exploited, making dupe-*detection telemetry* (not just patching) a structural requirement. ⚠️
4. **Sink acceptability is political, not just mathematical.** Consumables are the most acceptable drain because players feel they get value; increased decay, property taxes, and maintenance fees read as confiscation and are politically unfeasible. ⚠️
5. **Mudflation is endemic to level-and-power systems with infinite inflows.** It runs continuously and worsens discretely each time the cap is raised; the single biggest slowdown is refusing to raise the cap and adding orthogonal advancement instead. ⚠️
6. **A currency tax alone does not drain item oversupply.** Instanced boss/raid content lets unlimited players farm concurrently, so high-end items enter faster than there are players to hold them; the fix is a telemetry-gated buyback-and-delete item sink funded by tax revenue. ✅
7. **Destruction is the master material sink.** EVE's large-scale PvP ship losses drive measured Destruction Value up while Mining and Production fall — a material/commodity sink distinct from ISK-currency sinks, and the reason a loss-heavy game self-regulates its item supply. ✅
8. **Instrumentation beats tuning.** CCP measures money supply directly, itemizes faucets and sinks to the individual item, and computes formal price indices that directly trigger sink-design proposals. ⚠️
9. **A market-driven MMO makes nearly all items player-crafted.** Albion Online removes meaningful NPC gear vendors and balances the resulting economy with a named, staged methodology (balance anchors, core balance relationships, constraint-driven design). ⚠️
10. **Sanctioned RMT converts the operator into a central banker.** Once PLEX became EVE's highest-trade-value item, CCP had to monitor velocity of money and reserve unannounced intervention, while explicitly refusing any price or inflation target. ⚠️

---

## Details

### Sub-domain 1: Faucet-and-Drain at Parallel-Optimizer Scale

> **Why single-player intuition breaks:** In a single-player economy the designer controls both inflow and outflow and can reason about circulation directly. At MMO scale, thousands of players optimize simultaneously — hoarding, grinding progression that over-produces, and exploiting dupes — and each behavior breaks a different single-player assumption (that resources circulate, that production tracks demand, that a bug can be patched before it matters). The architecture must be robust to all three at once. ✅ (Simpson; Koster; merged research synthesis)

---

**Rule 1.1 — Use an open faucet-and-drain model; never build a closed-loop fixed-resource bank.**

Create currency and materials from nothing at controlled faucets, and destroy them at controlled drains. Do not recirculate a fixed global pool, because parallel hoarding will freeze circulation and starve the spawner.

- **Exemplar:** *Ultima Online* (1997) shipped a closed-loop economy where drains fed a fixed global resource bank that spawned creatures and loot. Players mass-crafted (wool → shirts) to grind skills, draining the bank until it "ran out of wool, and then couldn't spawn more sheep." The fix, in Simpson's words: "disconnect the output from the input... new resources are created out of thin air (the faucet)." The famed dynamic-ecology AI never shipped as intended — it was disabled in beta after an engineer's rewrite. (Simpson, *The In-game Economics of Ultima Online* — mobiledevmemo.com PDF; Koster, "Did players destroy the UO ecology?" and "UO's resource system" — raphkoster.com) ✅
- **Test for:** In the design spec, grep for any resource whose total quantity is conserved (moved between pools but never created or destroyed). Every currency and material must have at least one declared faucet (creation event) and one declared drain (destruction event); a resource with a drain but no faucet, or a faucet but no drain, is a modelling error. Confirm no spawner's input supply can be exhausted by player action.
- **Failure mode:** *Circulation freeze* — a conserved resource pool is drained faster than it recovers, so content that depends on it (spawns, vendors, quests) silently stops functioning.

**Rule 1.2 — Audit every progression and crafting system for whether it is secretly a faucet.**

Any system that rewards *activity* rather than *demand* will over-produce. If the sink for that over-production is an NPC that pays cash, the progression system has become a gold faucet — declare it as one and meter it.

- **Exemplar:** *Ultima Online*'s improve-by-doing skill system: "players have a non-demand incentive to produce — they improve by doing... Shopkeepers now effectively print gold in order to pay for the useless goods... the improve-by-doing system is inflating the gold supply." NPC buy-back was rate-limited (~10 items/hour) to blunt macros. Simpson notes this inflation was minor next to dupe-driven hyperinflation, but the mechanism is the canonical case of a progression loop silently becoming an economic faucet. (Simpson — mobiledevmemo.com PDF) ⚠️ *(single primary source, verbatim)*
- **Test for:** Enumerate every way a player gains currency or sellable goods. For each, mark whether the reward is gated by *player demand* (someone wants the item) or by *player activity* (repetition, skill grind). Every activity-gated source is a faucet; verify it appears in the faucet ledger (Rule 6.2) and has a rate limit or diminishing return.
- **Failure mode:** *Grind-driven inflation* — an XP/skill loop that also mints currency, so the more players optimize progression the more the currency supply inflates, independent of any demand.

**Rule 1.3 — Treat mudflation as endemic and refuse casual cap raises.**

Assume continuous inflation of accomplishment and prices is the default state of any level-and-power system with infinite inflows. Do not raise the level or power cap unless you accept a discrete inflation shock; prefer orthogonal advancement paths that add breadth without raising the ceiling.

- **Exemplar:** Koster (UO lead designer, SWG creative director): mudflation "is endemic because it's implicit in the core assumptions [of] a level-and-hp-increase based system with infinite inflows," and "Every level-based game hits it when they raise the level cap." His prescribed slowdowns: "Refusing to up the level limit, and instead introducing orthogonal advancement paths. This single mechanism is probably the single biggest slowdown you can effect," plus "restrictions on trade, such as soulbinding items," and "reducing the amount of value in the economy via... item decay, item deletion." (Koster, "'Flation" — raphkoster.com) ⚠️ *(single primary source; the "single-player intuitions can't fix it" framing is a derived extension, not Koster's words; Koster hedges the cap-freeze lever with "probably")*
- **Test for:** Check whether the progression spec has a hard numeric power ceiling that increases on a content cadence (each expansion raises it). If it does, flag it as a recurring mudflation event and require a paired sink or squish. Confirm at least one advancement axis is *orthogonal* (adds options, not raw power) so that "more play" does not always mean "more power."
- **Failure mode:** *Cap-raise inflation shock* — each expansion resets the power ceiling, obsoletes prior gear and currency values overnight, and compresses the entire returning-player and market structure below the new floor.

> **Small-team / AI-authored implication:** A generator can safely author *faucet and drain events* as data (every generated currency/item source carries a declared `faucet` or `drain` tag and a rate parameter), and the open-loop invariant in Rule 1.1 is a mechanical pre-generation check. What a generator cannot safely decide alone is the *faucet architecture* — which activities are allowed to mint value and at what rate — because that choice determines the entire inflation trajectory and must be reasoned about globally, not per-item. Hand-author the faucet policy; let the generator fill drains and consumables against it.

---

### Sub-domain 2: Sinks That Actually Work

> **A sink is only effective if it is both large enough to matter and acceptable enough to survive contact with the playerbase.** UO's study is explicit that the binding constraint is usually political, not mathematical: the most powerful drain you can compute is worthless if players revolt against it. ⚠️ (Simpson)

---

**Rule 2.1 — Prefer value-received sinks (consumables) over taxes, fees, and forced decay.**

Design drains where the player perceives a fair exchange for the cost. Avoid drains that read as taxes, confiscation, or maintenance penalties — they are politically unfeasible even when the arithmetic is sound.

- **Exemplar:** *Ultima Online*, per Simpson: "Increasing the consumables is by far the most politically feasible drain because the players feel they are getting something for their cost — i.e. it isn't a tax," whereas "significantly increasing the decay or degradation rates is politically unfeasible," and proposed property taxes/maintenance fees were listed as "politically unacceptable." Later upkeep backlash in other MMOs (e.g. FFXIV housing-demolition anger) is consistent with the prediction. (Simpson — mobiledevmemo.com PDF) ⚠️ *(single primary source, verbatim)*
- **Test for:** For each drain in the spec, classify it as *value-received* (player gets a consumable, service, or cosmetic) or *value-taken* (tax, upkeep, decay, confiscation). Compute the fraction of total intended drain volume coming from value-taken sinks; if it exceeds a small minority, flag the economy as politically fragile.
- **Failure mode:** *Tax revolt* — a mathematically sufficient sink (upkeep, wealth tax, punitive decay) that players experience as the game stealing from them, generating backlash that forces a rollback and leaves the economy un-drained.

**Rule 2.2 — Do not rely on a currency tax to drain item oversupply.**

A transaction tax removes *currency*, but instanced content lets unlimited players farm the same boss concurrently, so *items* can enter faster than there are players to hold them. Pair any currency sink with a scalable item-deletion mechanism.

- **Exemplar:** Jagex on OSRS (Nov 2021): "the number of players is unlimited... more items coming into the game via drops than there are actual players to use them! Old School has almost no mechanisms whereby such items may be removed." The proposed Grand Exchange sales tax (blogged at 2%, shipped at 1% in Dec 2021, capped 5M GP/item, deducted from the seller so the buyer price is unchanged) was framed as a currency sink — explicitly *not* sufficient on its own for item oversupply. (Jagex, "Old School Economy — Future Plans" — secure.runescape.com; OSRS Wiki archive) ✅
- **Test for:** For each high-value item, check whether its source is instanced/repeatable (unlimited concurrent farming). If yes, verify a corresponding item-*deletion* sink exists; a currency tax does not count. Ratio to watch: estimated daily item inflow vs. estimated daily item deletion — if inflow > deletion with no cap, the item deflates indefinitely.
- **Failure mode:** *Item glut* — a currency sink is in place and currency looks stable, but a specific high-end item's price collapses because supply from instanced content outpaces the number of players who can ever hold it.

**Rule 2.3 — Build the item sink as a telemetry-gated, parameterized buyback-and-delete.**

Fund a virtual coffer from transaction-tax revenue. When a designated item is offered for sale, if the coffer can afford it and the per-item daily deletion cap is not yet hit, buy it, pay the seller (minus tax), and destroy the item. Tune the daily cap to estimated daily inflow.

- **Exemplar:** Jagex's OSRS design (shipped Dec 2021): "If the virtual coffer has enough funds, and the number of items removed for the day hasn't yet hit the limit... we delete the item, and immediately pay the player... (minus the Grand Exchange's tax)." Applied to designated items (Twisted Bow, Nightmare Staff, God Swords), with both gates — coffer affordability and an inflow-tuned per-item daily cap — explicit in the source. This is the clearest shipped blueprint for a parameterized, telemetry-gated item sink an agent can copy. (Jagex — secure.runescape.com; OSRS Wiki archive) ✅
- **Test for:** The item-sink spec must expose four parameters as data: the funding source (tax %), the coffer balance, the set of designated items, and a per-item daily deletion cap. Verify the cap is derived from a measured/estimated daily inflow figure, not a constant guess, and that the buyback price tracks the live market price rather than a fixed value.
- **Failure mode:** *Uncapped buyback drain* — a buyback with no daily cap or coffer gate either exhausts its funding instantly or props up a price floor indefinitely, converting a targeted sink into an uncontrolled currency faucet.

**Rule 2.4 — Use destruction and loss as the master material sink.**

Make item and material loss a routine consequence of play (PvP destruction, death costs) so the economy self-regulates its item supply. This is a material/commodity sink and is distinct from — and must be metered separately from — currency sinks.

- **Exemplar:** *EVE Online* — CCP's April 2026 Monthly Economic Report attributes a rise in Destruction Value (with falling Mining and Production Values) to two large battles: "the Battle of Atioth at the beginning of the month and the Battle of 4-HWWF at the end... contributed to higher Destruction Value." Ship loss on death is the game's central material sink; the report tracks it on a dashboard separate from ISK faucets/sinks. (CCP, EVE Online Monthly Economic Report April 2026 — eveonline.com; official forums mirror) ✅ *("master sink" is standard interpretive framing; CCP states the relationship correlationally)*
- **Test for:** Confirm the economy declares at least one recurring *material* sink (item/material destruction) independent of its currency sinks, and that destruction volume is measured on its own axis. Check that the expected loss rate for a typical player is high enough that produced goods have a continuous replacement demand rather than accumulating forever.
- **Failure mode:** *Permanent-inventory saturation* — durable items are never destroyed, so every item ever crafted still exists; production demand collapses once the playerbase is saturated and crafters have nothing to make.

**Rule 2.5 — Remove standing value through decay, deletion, and binding.**

Beyond flow sinks, actively reduce the *stock* of value already in the world: item decay, scheduled deletion of obsolete tiers, and binding that prevents high-value gear from being handed down. Frame all three as mudflation *mitigations*, not cures.

- **Exemplar:** Koster's countermeasure list pairs "restrictions on trade, such as soulbinding items, so they cannot be handed down" with "reducing the amount of value in the economy via... item decay, item deletion." Shipped practice matches: WoW BoP/BoE, OSRS side-grades and item sinks, EVE ship destruction. (Koster, "'Flation" — raphkoster.com) ⚠️ *(single primary source; framed explicitly as mitigation, not cure)*
- **Test for:** Check that at least one stock-reduction mechanism exists (decay, deletion, or binding) for durable high-value items. For binding specifically, verify the spec acknowledges the trade-off in Rule 4.2 (liquidity cost) rather than binding everything by default.
- **Failure mode:** *Value hand-me-down cascade* — unbound, non-decaying best-in-slot gear is passed from mains to alts to new players, so the market for that tier never clears and every new player starts near the ceiling.

> **Small-team / AI-authored implication:** Sink *rates* — consumable costs, tax percentages, buyback caps, decay speeds — are exactly the surface a generator can tune safely, because they are scalar parameters that respond monotonically to telemetry (raise the sink if the index climbs). The buyback-and-delete blueprint (Rule 2.3) is directly implementable by a small team as a parameterized service. What still needs a human is the *political read* of Rule 2.1: whether a given drain will feel like value or like theft is a judgment about player perception that a generator cannot evaluate from telemetry alone. Default new sinks to value-received (consumables, cosmetics) and reserve taxes/decay for human review.

---

### Sub-domain 3: Market Design

> **The market's architecture (global vs. regional vs. local) and its friction (fees, transport, taxes) are simultaneously the price-discovery mechanism and a design lever — and market fees double as a low-friction currency sink.** The verified evidence here is thinner than the other sub-domains; regional-order-book and transport-gameplay specifics did not survive verification and are flagged in Caveats. ⚠️

---

**Rule 3.1 — Decide market-driven vs. vendor-driven supply before building the item economy.**

Choose deliberately: either NPC vendors are the primary source of gear (vendor-driven) or nearly all items come from players (market-driven). A market-driven MMO must remove meaningful NPC gear vendors, because they cap prices and short-circuit the player economy.

- **Exemplar:** *Albion Online* is "a market-driven MMO" — player-market-centric, nearly all items player-crafted, with no meaningful NPC gear vendors. Sandbox Interactive (with ex-EVE designers) balances it with a named, staged methodology: "balance anchors, core balance relationships, and constraint-driven design, using real examples from Albion to illustrate each stage." (Matt Woodward, "Balancing the Economy for Albion Online," GDC 2017 — gdcvault.com; YouTube) ⚠️ *(verified via the GDC session blurb, not slide-level content; documents 2017 practice)*
- **Test for:** In the spec, check whether a player can buy best-relevant gear from an NPC vendor at a fixed price. If yes, the economy is (at least partly) vendor-driven and NPC prices set an effective ceiling; if the intent is market-driven, flag the NPC vendor as a price cap to remove. Confirm the sourcing model (market-driven vs. vendor-driven) is stated once, globally, and that every item source conforms to it.
- **Failure mode:** *Vendor price ceiling* — an NPC that sells or buys a tradeable item at a fixed price silently pins the player-market price to that value, collapsing price discovery for the whole item class.

**Rule 3.2 — Use transaction fees and taxes as low-friction currency sinks and price-discovery friction.**

A percentage fee on trades removes currency continuously and proportionally to economic activity, and — kept small — costs almost nothing in trading volume. Deduct it from the seller so the displayed buyer price is unaffected.

- **Exemplar:** OSRS's Grand Exchange tax (shipped 1%, capped 5M GP/item, Dec 2021) was placed on "the venue where the vast majority of trades occur," "removed from the final sale value... no change to what the buyer pays," and framed as a wealth-removal sink to slow inflation. (Jagex — secure.runescape.com; OSRS Wiki archive) ✅
- **Test for:** If the game has a central market/auction house, verify a percentage transaction fee exists and that its revenue is booked as a measured sink (Rule 6.2). Check the rate is small (single-digit %) and, if a cap exists, that the cap is expressed per-item. Confirm the fee is seller-deducted so buyer-facing prices are not distorted.
- **Failure mode:** *Friction that kills the market* — a transaction fee set high enough to noticeably suppress trading volume, pushing players to untaxed direct trades and defeating both the sink and the price-discovery function.

> **Small-team / AI-authored implication:** The single global market-architecture decision (market-driven vs. vendor-driven; global vs. regional vs. local) is a hand-authored, one-time choice with sweeping downstream effects and should not be left to a generator. Transaction-fee *rates*, by contrast, are safe generator-tunable scalars. A small team should note that a global auction house is far cheaper to build and reason about than regional order books with transport gameplay — but the evidence base for the regional/local trade-offs is thin (see Caveats), so treat any regional design as needing its own research and human playtest.

---

### Sub-domain 4: Economic Security

> **At scale, the threat model is exploits, dupes, botting, and real-money trading — and the structural defenses are detection telemetry, item binding as a firewall, and (optionally) sanctioned RMT as harm reduction.** The verified evidence covers dupes/Hacker's Law, binding, and PLEX; gold-farming and botting economics beyond PLEX did not survive verification and are flagged in Caveats. ⚠️

---

**Rule 4.1 — Assume exploits outrun patches; invest in detection telemetry, not just fixes.**

Design on the premise that any exploit (especially duplication) will be discovered and abused faster than you can ship a fix. The structural defense is continuous economic monitoring that *detects* anomalies (impossible wealth/item creation rates), because prevention alone is insufficient.

- **Exemplar:** *Ultima Online* — a gold/reagent dupe caused hyperinflation Simpson estimates "range[d] from multiples of hundreds of thousands to millions," which "destroyed the gold economy and players resorted to bartering." Simpson's "Hacker's Law": "exploits will always be found faster than fixes." (Simpson — mobiledevmemo.com PDF) ⚠️ *(single primary source; the magnitude is the author's internal estimate with an undefined metric, correctly presented as an estimate)*
- **Test for:** Verify the telemetry spec (Rule 6.1) can detect duplication signatures: sudden money-supply jumps, per-account item-creation rates exceeding any legitimate faucet, and price crashes in a single item class. Confirm there is an alerting threshold, not just a dashboard — detection must be automated because manual review cannot keep pace.
- **Failure mode:** *Undetected dupe hyperinflation* — a duplication exploit runs long enough to multiply the money or item supply before a human notices, at which point patching the bug does not undo the inflation and the currency is already destroyed.

**Rule 4.2 — Use item binding (BoP/BoE) as a deliberate economic firewall, accepting its liquidity cost.**

Bind high-value items to the acquirer (bind-on-pickup) or on first use (bind-on-equip) to block the hand-me-down cascade and compartmentalize value between the acquisition game and the market. Treat binding as a firewall with a known cost: every bound item is a trade that can never happen.

- **Exemplar:** Koster lists "soulbinding items, so they cannot be handed down" among the core mudflation countermeasures; shipped practice spans WoW's BoP/BoE and OSRS/EVE/Albion's contrasting (largely bind-free) approaches. Binding slows mudflation by preventing value transfer, at the cost of player trading. (Koster, "'Flation" — raphkoster.com) ⚠️ *(single primary source; the quantified liquidity cost of binding is an open question — see Caveats)*
- **Test for:** For each item tier, check whether it is bound and whether the binding is *justified* by an anti-inflation or anti-RMT goal versus applied reflexively. Compute the fraction of high-value items that are tradeable; a bind-everything spec has a liquidity problem (nothing to trade), a bind-nothing spec has a hand-me-down problem (Rule 2.5).
- **Failure mode:** *Firewall over-binding* — binding so much of the item space that the player market has little of value to trade, hollowing out the crafting and trading gameplay the economy was built to support.

**Rule 4.3 — If you sanction RMT as harm reduction, budget for the central-banker obligations it creates.**

Offering an official real-money item (buy game time with in-game currency, or vice versa) can convert black-market RMT demand into a monitored channel — but the moment that item becomes a major price anchor, you inherit central-banking duties: monitoring velocity of money and reserving the right to intervene.

- **Exemplar:** *EVE Online*'s PLEX: by December 2010 it "was EVE's highest-trade-value item (24.3% of the CPI)," forcing CCP to "monitor... how fast money flows (known as velocity of money in the money supply equation MV=PQ)" and to reserve that "the Central Bank might intervene in the PLEX market in order to curb inflation or avoid sudden deflation," while explicitly stating "[we] do not have a specific price target for PLEX or a specific inflation target." Intervention is a reserved exception to a stated hands-off principle. (CCP, EVE Online Quarterly Economic Newsletter Q4 2010 — cdn1.eveonline.com PDF) ⚠️ *(single primary source, verbatim; Q4 2010 snapshot — the practice, not the numbers, is the lesson)*
- **Test for:** If the design includes any sanctioned RMT item, verify the telemetry spec tracks (a) that item's share of total market value, (b) velocity of money, and (c) a documented, pre-authorized intervention policy. If sanctioned RMT exists but velocity is not measured, flag it as an unmonitored central-bank exposure.
- **Failure mode:** *Accidental central bank* — a sanctioned-RMT item becomes the economy's primary price anchor while the operator still treats it as a cosmetic convenience, so a demand shock swings the whole currency with no monitoring or intervention capacity in place.

> **Small-team / AI-authored implication:** Detection telemetry (Rule 4.1) is the highest-leverage security investment for a tiny team and is fully automatable — anomaly thresholds on money supply and item-creation rates catch the failure class that patching cannot. Item-binding *boundaries* (which tiers bind, where the firewall sits) are hand-authored policy, not a generator scalar, because they trade off directly against the trading gameplay. Sanctioned RMT should be treated as out of scope for a small team unless it can commit to the ongoing central-banking obligations; it is not a fire-and-forget monetization feature.

---

### Sub-domain 5: Player-Driven Production

> **How goods enter the world — loot-driven (dropped by content) vs. crafting-driven (made by players from gathered inputs) — determines the depth of the production chain and how much of the economy is player-run.** Verified evidence covers the market-driven/player-crafted model and the non-demand-production hazard; SWG's resource system and deep crafting-chain specifics did not survive verification and are flagged in Caveats. ⚠️

---

**Rule 5.1 — Decide loot-driven vs. crafting-driven supply, and make the split explicit per item class.**

Declare, for each item class, whether its supply comes from drops or from player crafting. A market-driven economy pushes nearly all supply to crafting (players make almost everything); a loot-driven economy sources gear from content and uses crafting for consumables and side-grades.

- **Exemplar:** *Albion Online* pushes the dial fully to crafting-driven — "nearly all items player-crafted," no meaningful NPC gear vendors — which is what makes it a functioning market-driven MMO. (Matt Woodward, GDC 2017 — gdcvault.com; YouTube) ⚠️ *(GDC blurb-level verification; 2017 practice)*
- **Test for:** For each item class in the spec, confirm exactly one primary supply source is declared (drop table or crafting recipe). Compute the fraction of tradeable item value that originates from crafting; a "market-driven" claim requires that fraction to be high, and every crafted item's inputs must trace back to a declared gathering faucet.
- **Failure mode:** *Supply-source ambiguity* — an item is available both as a common drop and as a craftable, and the drop supply undercuts crafters to the point that the crafting profession for that item is dead on arrival.

**Rule 5.2 — Guard crafting against non-demand production incentives.**

If crafting or gathering is also a progression path (skill-up by making), players will produce far beyond demand. Ensure the sink for over-produced goods is metered (Rule 1.2) rather than an uncapped NPC buyer, or the crafting economy becomes a faucet.

- **Exemplar:** *Ultima Online*'s improve-by-doing crafting drove systemic over-production and deflated prices; the "fix" (NPC shopkeepers printing gold to buy the surplus) turned crafting skill-up into a gold faucet. (Simpson — mobiledevmemo.com PDF) ⚠️ *(single primary source, verbatim)*
- **Test for:** Check whether crafting/gathering grants progression (XP, skill levels) for the act of producing. If it does, verify that surplus output is absorbed by a *metered* sink (rate-limited, capped, or player-demand-gated) and not an unlimited NPC buyer. Watch the ratio of goods produced to goods consumed by real player demand.
- **Failure mode:** *Craft-to-grind glut* — players mass-produce low-value goods purely to level the profession, flooding the market and forcing an NPC buyback that inflates currency.

**Rule 5.3 — Instrument production, gathering, and destruction as measured flows.**

Track the material economy — how much is mined/gathered, how much is manufactured, how much is destroyed — as first-class telemetry, separate from the currency economy, so you can see whether production and consumption are in balance.

- **Exemplar:** *EVE Online*'s Monthly Economic Report tracks Mining Value, Production Value, and Destruction Value as distinct series; the April 2026 report shows destruction rising while mining and production fall around two large battles — a legible material-flow balance the operator can act on. (CCP, EVE Online Monthly Economic Report April 2026 — eveonline.com) ✅
- **Test for:** Verify the telemetry spec measures gathering, production, and destruction as three separate flows (not folded into currency). Confirm you can compute production-minus-destruction per material to see whether stock is accumulating (heading for glut) or depleting (heading for scarcity).
- **Failure mode:** *Blind material economy* — only currency is measured, so an item/material glut or shortage builds invisibly until prices have already collapsed or spiked.

> **Small-team / AI-authored implication:** A generator can safely author *recipe graphs and gathering nodes* as data and vary their inputs, because production chains are compositional. What a small team cannot cheaply sustain is *deep* interdependence (long multi-stage chains across many player roles) — that demands either a large playerbase to fill every role or heavy automation, and the shipped exemplars for it (EVE, SWG) are big-studio systems. Keep the production chain shallow enough that the available player population can fill every step, and let the generator vary breadth (many items) rather than depth (long chains) until telemetry shows the population can support more.

---

### Sub-domain 6: Instrumenting the Economy

> **The single most transferable lesson from the best-instrumented MMO is that economic control comes from measurement, not intuition — direct money-supply measurement, itemized faucet/sink accounting, and formal price indices that drive design decisions.** This is the sub-domain with the deepest verified evidence, resting on CCP's primary economic reports. ⚠️ (mostly single-primary-source; figures verbatim)

---

**Rule 6.1 — Measure the money supply directly, not by inference.**

Sum the actual currency held across all accounts on a fixed cadence. Break it down by account type so you can see where currency accumulates.

- **Exemplar:** CCP measured EVE's money supply directly: "The money supply rose by 11% in Q4 2010 and there is now a combined 445 trillion ISK on all accounts" — 258T on active paying accounts, 33T on player-corporation accounts. (CCP QEN Q4 2010 — cdn1.eveonline.com PDF) ⚠️ *(single primary source, verbatim; Q4 2010 snapshot — the practice is the lesson)*
- **Test for:** The telemetry spec must include a periodic, direct sum of all currency in existence (banks, wallets, escrow), reported on a fixed cadence with a period-over-period delta. Inferring supply from faucet-minus-sink estimates does not count; the direct measurement is the ground truth that validates the estimates.
- **Failure mode:** *Supply blindness* — the operator tracks faucets and sinks but never measures the actual total, so estimation errors compound and a real inflation trend is discovered months late.

**Rule 6.2 — Itemize faucets and sinks down to the individual source, not aggregates.**

Break inflows and outflows into named line items (this faucet, that sink) so you can see which specific source is driving a change and which lever to pull. Aggregate totals hide the actionable signal.

- **Exemplar:** CCP's Q4 2010 accounting itemized faucets (NPC bounties the largest, 67.6T → 75.7T; NPC commodity purchases ~19T; mission rewards 5.7T) and sinks to the individual item (top sinks: LP store, blueprints, skills — the Nyx capital-ship blueprint alone sank 2.6T, ~19% of the entire blueprint sink), and showed sinks responding sharply to design levers (the skills sink rose 34% in one quarter after learning skills were removed). (CCP QEN Q4 2010 — cdn1.eveonline.com PDF) ⚠️ *(single primary source, verbatim)*
- **Test for:** The faucet/sink ledger must list individual named sources, each with a per-period volume, ranked. Verify you can answer "which single faucet grew most this period" and "which single sink absorbed the most" from the data. A ledger that reports only total-in and total-out fails this test.
- **Failure mode:** *Aggregate blindness* — inflation is visible in the totals but the operator cannot tell which faucet caused it, so tuning is guesswork and often hits the wrong lever.

**Rule 6.3 — Compute a price index and let it drive sink design.**

Build a formal price index (a basket of representative items, Laspeyres-style with periodically rebased weights) and treat a rising index as the trigger for adding or increasing sinks. The index is the feedback signal that closes the tuning loop.

- **Exemplar:** CCP computed Laspeyres price indices "in which the base is updated monthly... ranging from eight items for the Mineral Price Index to over 4,000 for the Consumer Price Index." When "the CPI rose by 4.7% in Q4" (MPI +12.9%), "the bank... proposed that in 2011 there should be a focus on increasing ISK sinks in order to curb potential inflation" — index telemetry directly drove sink design. (CCP QEN Q4 2010 — cdn1.eveonline.com PDF) ⚠️ *(single primary source, verbatim)*
- **Test for:** Verify a price index exists over a defined item basket with a documented rebasing cadence, and that a written policy ties an index threshold to a sink action ("if CPI rises > X% per period, increase sinks"). An index that is merely displayed, with no linked action, fails the test.
- **Failure mode:** *Dashboard theater* — rich economic dashboards exist but no rule connects a metric crossing a threshold to a specific design action, so the instrumentation informs nobody and inflation runs unchecked.

**Rule 6.4 — If you run sanctioned RMT, add velocity of money to the instrument set.**

Once currency can be created/destroyed via a real-money item, supply alone is insufficient — monitor how fast money changes hands (velocity), per the MV=PQ identity, because a velocity shift moves prices even with a stable supply.

- **Exemplar:** After PLEX became EVE's top-value item, CCP stated it must "not only... monitor the total amount of ISK within the game, but also how fast money flows (known as velocity of money in the money supply equation MV=PQ)." (CCP QEN Q4 2010 — cdn1.eveonline.com PDF) ⚠️ *(single primary source, verbatim; conditional on sanctioned RMT — see Rule 4.3)*
- **Test for:** If sanctioned RMT exists, confirm velocity of money is measured (transaction volume ÷ money supply) alongside the supply figure. Absent sanctioned RMT, velocity is optional; with it, its absence is a monitoring gap.
- **Failure mode:** *Velocity blind spot* — money supply looks stable so the operator assumes prices are stable, while a velocity spike (e.g. a PLEX-driven trading surge) inflates prices unobserved.

**Rule 6.5 — Staff the economy: assign an owner and publish reports on a fixed cadence.**

Give the economy a dedicated owner with a formal remit to measure, report, and recommend — and publish the reports (with raw data where possible) to keep the operator honest and the community informed. This institutionalizes economic oversight rather than leaving it to ad-hoc tuning.

- **Exemplar:** CCP "appointed Dr. Eyjólfur Guðmundsson as EVE Online's first dedicated in-world economist" in June 2007 with a remit to "publish quarterly reports... inflation, economic growth and price trends" — a practice that persists in 2026 as the Monthly Economic Report (destruction/mining/production, ISK faucets/sinks, money supply, velocity, price indices) with downloadable raw data. (CCP press release, "EVE Online Appoints In-World Economist," 26 Jun 2007 — community.eveonline.com; EVE Online Monthly Economic Report April 2026 — eveonline.com; CCP QEN Q4 2010 — cdn1.eveonline.com PDF) ✅
- **Test for:** Confirm the project plan names an economy owner and a fixed reporting cadence, and that the report template covers the six instruments above (money supply, itemized faucets, itemized sinks, price index, velocity-if-RMT, material flows). For a small team the "economist" may be a scheduled automated report — but the owner and cadence must be declared.
- **Failure mode:** *Ownerless economy* — no one is accountable for the economy's health, telemetry is collected but never reviewed on a schedule, and problems surface only as player-visible crises.

> **Small-team / AI-authored implication:** This is the sub-domain where a headless team can most nearly match a big studio, because the instruments are code, not headcount — a scheduled job that sums the money supply, ranks the top-N faucets/sinks, and computes a coarse price index over a small representative basket captures most of the diagnostic value of EVE's stack (the open question of the *minimum* viable subset is flagged in Caveats). What still needs a human (or a carefully bounded auto-tuner) is the *interpretation* — deciding that a 4.7% CPI rise warrants a new sink, and which sink, is the economist's judgment. Automate the measurement and alerting; keep a human in the loop on the intervention until an auto-tuner is proven against telemetry.

---

## Recommendations

**Stage 0 (Pre-design) — Declare the economic architecture in writing.**

Answer, once and globally: open faucet-and-drain (required — never closed-loop); market-driven or vendor-driven supply; loot-driven or crafting-driven per item class; sanctioned RMT yes/no; item-binding policy. These are hand-authored decisions with sweeping downstream effects; changing them after launch is a crisis, not a patch.

**Stage 1 (System design) — Give every resource a faucet and a drain, and default sinks to value-received.**

Tag every currency and material with at least one creation event and one destruction event (Rule 1.1). Build the primary sinks as consumables/cosmetics (Rule 2.1). If any item comes from instanced/repeatable content, spec a telemetry-gated buyback-and-delete item sink alongside the currency tax (Rules 2.2–2.3).

**Stage 2 (Pre-launch) — Stand up the telemetry before the economy goes live.**

Implement direct money-supply measurement, an itemized faucet/sink ledger, a coarse price index over a representative basket, and material-flow tracking (Rules 6.1–6.3, 5.3). Wire dupe-detection alerts on money-supply and item-creation anomalies (Rule 4.1). Assign an owner and a reporting cadence (Rule 6.5). The economy must be observable on day one — retrofitting instrumentation after an inflation event is too late.

**Stage 3 (Live) — Tune sinks against the index, not against intuition.**

Connect a written threshold to an action ("CPI up > X% per period → increase sinks / raise buyback caps"). Adjust sink *rates* (a safe scalar surface) in bounded steps; leave faucet architecture, binding boundaries, and any sanctioned-RMT policy to human review.

**Stage 4 (Expansion) — Treat every cap raise as a scheduled inflation event.**

Before raising a power/level cap, pair it with a matching sink or a value squish and prefer orthogonal advancement instead (Rule 1.3). Update the price-index basket and the faucet/sink ledger for new content in the same release, never after.

**Thresholds that change the plan:**

- **If the game is single-shard / loss-heavy PvP (EVE-like)** → destruction is your master sink (Rule 2.4); lean on it and instrument material flows as the primary economic axis.
- **If content is instanced and repeatable (raid/dungeon-driven, OSRS/WoW-like)** → a currency tax is not enough; the telemetry-gated item sink (Rule 2.3) becomes mandatory, not optional.
- **If the economy is market-driven (Albion-like)** → remove NPC gear vendors (Rule 3.1), expect nearly all supply from crafting (Rule 5.1), and keep production chains shallow enough for your population to fill every role.
- **If you add sanctioned RMT** → promote velocity monitoring and a pre-authorized intervention policy to Stage 2 (Rules 4.3, 6.4); you are now a central bank.
- **If the team is tiny / headless** → the economist is a scheduled automated report; automate measurement and anomaly alerting fully, but keep a human on the intervention decision until an auto-tuner is proven.

---

## Caveats

1. **The strongest instrumentation evidence rests on a single primary source (CCP's Q4 2010 QEN).** All figures are verbatim and 3-0 verified, but they are single-source and a Q4 2010 snapshot — cite the *practice* (direct money-supply measurement, itemized ledgers, index-driven sinks), not the specific numbers, which are historical. The Rules 6.1–6.4 tags are ⚠️ for this reason, despite the source being authoritative and primary.

2. **Proposed vs. shipped figures diverge — cite the shipped value.** Jagex blogged a 2% GE tax but shipped 1% (capped 5M GP/item, Dec 2021). The document uses the shipped 1% for design guidance; the 2% appears only as the proposal history.

3. **Interpretive glosses are attributed, not asserted as source language.** "Single-player faucet intuitions cannot fix mudflation" is a derived extension of Koster's *endemic* claim, not his words. "Master sink" for EVE destruction is standard interpretive framing, and destruction is a *material* sink, not an ISK sink. Koster hedges the cap-freeze lever with "probably" and pairs it with orthogonal advancement.

4. **Source-quality edges to keep in mind.** The UO hyperinflation magnitude is Simpson's unsourced internal estimate with an undefined metric (tagged ⚠️). Jagex's economists are unnamed and self-reported. The Albion methodology (Rules 3.1, 5.1) was verified via the GDC *session blurb*, likely speaker-authored, not slide-level content, and reflects 2017 practice — hence ⚠️ despite a 3-0 vote.

5. **Thin sub-domains — written from what survived verification, gaps named here.** **Market design (§3):** no verified findings covered WoW's global auction house, EVE's regional order-book mechanics, or Albion's local markets and transport-risk gameplay in specifics; §3 rests on the market-driven model and transaction-tax sink only. **Economic security (§4):** RMT/gold-farming/botting *economics beyond PLEX* (e.g. whether gold farming actually causes inflation, botting-ban scale, dupe house-burning enforcement) did not survive into the verified set; §4 covers dupes/Hacker's Law, binding, and sanctioned RMT only. **Player-driven production (§5):** SWG's resource system and quantified crafting-chain-depth guidance did not survive; §5 rests on the market-driven/player-crafted model and the non-demand-production hazard. Any design leaning on these thin areas needs its own research and a human playtest.

6. **Open questions the evidence did not close.** (a) Whether the OSRS GE tax and item sink *measurably* slowed inflation post-Dec 2021, and which buyback-cap parameters proved right. (b) The *quantified* liquidity cost of item binding (bind-heavy WoW/FFXIV vs. bind-free EVE/Albion/OSRS market health) — Rule 4.2's trade-off is directional, not measured. (c) The *minimum* viable telemetry subset for a small team — §6 lists the full instrument stack; which subset delivers most of the value is unestablished. (d) Whether WoW Token imposed central-banking obligations comparable to PLEX. Surface these to the human designer rather than resolving them by default.

7. **AI-authoring adds a risk the source literature predates.** These MMO economies were tuned by human economists reading dashboards. A generator that emits faucets, sinks, recipes, and drop tables at scale can introduce an unintended faucet or a supply-source collision (Rules 1.2, 5.1) faster than any human review — which is exactly why the faucet/drain invariant, the itemized ledger, and the dupe-detection alerting in this document are framed as *automated pre-generation and runtime checks*, not review guidelines.

---

## Sources

- Zachary Booth Simpson, *The In-game Economics of Ultima Online* (Origin Research Fellow, 1999). https://mobiledevmemo.com/wp-content/uploads/2021/09/The-In-game-Economics-of-Ultima-Online.pdf
- Raph Koster, "Did players destroy the UO ecology?" raphkoster.com. https://www.raphkoster.com/games/snippets/did-players-destroy-the-uo-ecology/
- Raph Koster, "UO's resource system," raphkoster.com. https://www.raphkoster.com/2006/06/03/uos-resource-system/
- Raph Koster, "'Flation," raphkoster.com (17 Jan 2007). https://www.raphkoster.com/2007/01/17/flation/
- Matt Woodward, "Balancing the Economy for 'Albion Online,'" GDC 2017. GDC Vault: https://www.gdcvault.com/play/1024070/Balancing-the-Economy-for-Albion · YouTube: https://www.youtube.com/watch?v=aX8f1lE09uY
- Jagex, "Old School Economy — Future Plans" (4 Nov 2021). https://secure.runescape.com/m=news/a=415/old-school-economy---future-plans?oldschool=1 · OSRS Wiki archive: https://oldschool.runescape.wiki/w/Update:Old_School_Economy_-_Future_Plans
- CCP Games, *EVE Online Quarterly Economic Newsletter, Q4 2010* (authored under lead economist Dr. Eyjólfur Guðmundsson). https://cdn1.eveonline.com/community/QEN/QEN_Q4-2010.pdf
- CCP Games, *EVE Online Monthly Economic Report — April 2026*. https://www.eveonline.com/news/view/monthly-economic-report-april-2026 · Forums mirror: https://forums.eveonline.com/t/monthly-economic-report-april-2026/511406
- CCP Games press release, "EVE Online Appoints In-World Economist" (26 Jun 2007). https://community.eveonline.com/news/news-channels/press-releases/eve-online-appoints-in-world-economist-1/
