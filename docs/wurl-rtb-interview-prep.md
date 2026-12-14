# Wurl Ad Platform interview prep

**If you have 20 minutes:** spend five on the auction example, seven on the Go request path, five on pod selection, and three rehearsing the questions at the end.

## The job hypothesis

Wurl advertises a Go role on a real-time bidding platform connecting supply and demand with contextual signals. Its Content Intelligence Platform describes joining pre-break scene context to a FAST ad opportunity and enriching the request before it reaches a DSP. A plausible assignment is to own some combination of that join, partner routing, OpenRTB adapters, response handling, and production reliability. Confirm which services the team owns and who clears bids, builds the final pod, and stitches it. The architecture and numbers below are practice examples. [Wurl job posting](https://job-boards.greenhouse.io/wurljobs/jobs/4731769006) · [Wurl Content Intelligence Platform](https://www.wurl.com/blog/introducing-wurls-content-intelligence-platform/)

One impression can involve several decisions. The DSP selects a campaign and decides how much to bid. A supply-side auction can choose the best eligible bid from its demand partners. The publisher ad server can then compare returned candidates with other demand and decide what fills the break. SSAI inserts the selected media. Ownership can vary by integration. AdPool also advertises access to Axon demand, so ask where Axon fits in the flow for this team. [Wurl AdPool](https://www.wurl.com/solutions/adpool/)

## 1. First-price clearing, floors, and deals

For a simple single-impression auction, validate the bid and match it to the impression, check creative and deal eligibility, enforce the applicable floor, then rank comparable bids within the required priority tier. Define a deterministic tie-breaker. Use a common currency and clarify whether ranking uses gross bid or net publisher value. Under first-price clearing, the winner pays its bid. In a simple second-price auction with a reserve, the winner pays the greater of the reserve and the next-highest eligible bid, subject to auction rules. [OpenRTB 2.6](https://github.com/InteractiveAdvertisingBureau/openrtb2.x/blob/main/2.6.md)

| Candidate | Bid | Outcome in a toy open auction with a $12 CPM floor |
|---|---:|---|
| A | $25 | Reject. Creative duration is incompatible. |
| B | $20 | Reject. Arrived after the cutoff. |
| C | $18 | Winner. Eligible and on time. |
| D | $15 | Eligible runner-up. |
| E | $11 | Reject. Below floor. |

C clears at **$18 CPM** in first price and **$15 CPM** in the simple second-price example. If D were an eligible deal with explicit precedence, it could win under that policy. Ask where deal priority comes from and who applies it.

**Fields to recognize.** Request `at` describes auction type, `tmax` is the response time budget in milliseconds including network latency, `imp.id` identifies the offered impression, `imp.bidfloor` sets its floor, and `imp.pmp.deals` carries deal terms. On the bid, `impid` references the impression, `price` is CPM, `dealid` identifies the applicable deal, and `adm` can carry ad markup such as VAST. Distinguish a returned bid, an auction win, and a billable or played impression when discussing measurement. [OpenRTB 2.6](https://github.com/InteractiveAdvertisingBureau/openrtb2.x/blob/main/2.6.md)

## 2. Deadline-aware demand fan-out in Go

Rehearse this design for a request with an illustrative **100 ms** budget. If the caller sends at 0 ms and your service receives at 10 ms, an illustrative cutoff for processing partner responses is 80 ms on that timeline. That leaves 20 ms for final ranking, serialization, and the return trip. In production, use the available caller deadline when propagated, measure network and processing latency, and clamp local and partner deadlines to fit. [OpenRTB 2.6](https://github.com/InteractiveAdvertisingBureau/openrtb2.x/blob/main/2.6.md)

1. **Validate and enrich.** Use a program or channel identifier plus a break identifier or media timestamp to find the pre-break scene. A delayed stream can be playing different content from the live edge. Keep the lookup bounded. If the signal is missing or stale, omit targeting claims that depend on it and continue with eligible baseline demand when policy allows.
2. **Route and dispatch.** Filter by inventory rights, deal, supported format, and partner health. Reuse HTTP transports, pass a Go context into outbound requests, and derive each partner's outbound `tmax` from its remaining budget. Bound concurrent work across the process and per partner so one slow buyer cannot exhaust resources. Use deadline-aware admission when capacity is full.
3. **Collect and return.** Validate responses as they arrive. Stop when all admitted calls finish or the collection deadline expires, cancel outstanding calls, and evaluate the eligible bids collected by then. Make result delivery cancellation-safe so workers can exit after the handler returns. Under overload, prefer serving a bounded subset of demand or returning a clean no-bid according to policy.
4. **Measure the failure modes.** Track p95 and p99 latency, context coverage and freshness, bid and timeout rates, rejection reasons, fill, and revenue per opportunity. Use request-level tracing or sampled logs to explain individual outcomes. Load-test synchronized breaks, a slow partner, and a context-store timeout. Ask whether the business can accept lower fill for a tighter latency budget.

**Follow-up to rehearse.** “What if the highest bidder is also the slowest?” Compare the extra revenue from allowing it more time with the opportunities lost when the whole response misses the publisher deadline. Use partner latency distributions and auction outcomes to estimate the trade-off, then test a capped timeout change.

## 3. CTV pod selection

Fixed or structured pods specify individual slots and their constraints. Dynamic pods describe a pool of break time from which the seller can select a combination of ads. A hybrid pod can combine both. Recognize `poddur` for the dynamic pod's duration budget, `rqddurs` for acceptable exact creative durations, `maxseq` for the maximum number of ads, and `mincpmpersec` for a duration-relative floor. At $0.50 CPM per second, a 15-second creative needs $7.50 CPM and a 30-second creative needs $15 CPM under that floor. [IAB pod bidding guide](https://github.com/InteractiveAdvertisingBureau/openrtb2.x/blob/main/implementation.md#76---pod-bidding-for-video-and-audio) · [OpenRTB 2.6](https://github.com/InteractiveAdvertisingBureau/openrtb2.x/blob/main/2.6.md)

**Example.** A dynamic 60-second pod has bids of $30 CPM for a 60-second creative, $18 for one 30-second creative, and $17 for another. With equal delivery assumptions, comparable net prices, and compatible creatives, the two shorter ads yield **$35 per thousand fully delivered pods** versus $30 for the long ad. If the two short ads are from competing advertisers and policy bars them from the same pod, the $30 ad wins among these candidates.

For duration-only selection, use **0/1 knapsack**. Give each eligible candidate a weight equal to its duration and a value equal to its projected revenue. Iterate candidate by candidate, updating time budgets in descending order so each creative is picked at most once. Track choices to reconstruct the pod. This takes O(bids × break seconds) time, and the scores alone take O(break seconds) space. A maximum ad count adds another state dimension. Advertiser conflicts and slot rules require additional constraints. With a small candidate pool, bounded search over feasible combinations can be easier to reason about. Decide explicitly whether you may leave unused time and fill it with slate or house ads.

**Use your SSAI experience here.** Talk through creative duration accuracy, media readiness, and how a rejected or unplayable creative affects fill. Then ask which of those checks Wurl can enforce before returning a bid.

## 4. Yield and buyer-side concepts

- **Dynamic floors.** Segment by inventory characteristics such as publisher, duration, or content category. Test floor changes against a control, measuring net revenue per eligible opportunity, fill, and latency. If a $12 CPM floor yields 70% fill at $15 average net CPM, the result is $10.50 per thousand opportunities. If an $18 floor yields 45% fill at $21 average net CPM, the result is $9.45. The higher cleared CPM produced less revenue per opportunity under those assumptions.
- **Demand selection.** Start with explicit eligibility and partner limits. If fan-out becomes expensive, estimate each buyer's incremental contribution using response latency, valid bid rate, and observed wins or value. Keep some exploration so a buyer you rarely call can still demonstrate value.
- **Bid shading.** A buyer in a first-price auction estimates how win probability changes with price and trades off winning more often against paying more. **Pacing** spreads a campaign's budget or delivery across time. **Conversion prediction** estimates the chance of a desired outcome and helps a buyer value an impression. Study the mechanics in depth if the team owns buyer-side bidding.

## Questions for the VP

1. “Could you walk me through one FAST impression, from the incoming request to the ad that plays? Where does Wurl enrich it, route it, apply deal or floor policy, and select a winner? Who assembles the final pod?”
2. “What is one feature you’d want me to ship in the first six months? Which service or decision would I own, and what metric would tell us it worked?”
3. “When an engineer sees a way to improve yield or fill, how do they work with product and ad operations to propose and run an experiment?”

**Your 30-second bridge.** “At Tubi I worked on live FAST delivery and the SSAI path, where SCTE-35 timing, VAST, and playable creatives determine whether a monetization decision actually makes it to screen. I’ve also built production Go services at Bird. In SceneBid I explored how to attach scene context to an ad opportunity. I’d like to build on that by owning the Go services that make and measure real-time ad decisions.”
