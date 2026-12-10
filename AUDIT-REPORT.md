# MIA rungs + dispatch + vote-and-place + ccd015 cooldown — audit (CCIP-028 @ e58b67e)

Bounty: `mxi2firs8528b05feb9d` — "Audit: MIA rungs pre-market + dispatch + vote-and-place, and ccd015 cross cooldown (CCIP-028)", 5,000 sats.
Repo: `Rapha-btc/citycoins-protocol` branch `feat/ccip028-rung` @ `e58b67eda83320352ed1c181b064dc45c1a05471`.
Scope read in full: `contracts/rungs/mia-rung.clar` (259 lines; the ten `mia-rung-XXXX.clar` variants verified by diff to differ only in `DISCOUNT_BPS` 250–3750), `mia-rung-dispatch.clar` (192), `mia-rung-vote.clar` (72), `contracts/extensions/ccd015-redemption-book-mia-stx.clar` (636). Context files read for the vote path: `ccd001-direct-execute.clar`, `ccip028-activate-mia-fair-redemption.clar`, and the author's `simulations/stxer-mia-rung.mjs` (71/71).

**Dedup note.** The 12 submissions already on the board at filing time cover: 1-micro-MIA donation over the 10M cap blocking `place`; the never-reset `placed` latch / permissionless early place / empty-rung brick; frozen ask after `update-par` (both directions); unpinned `proposal` trait in `vote-and-place`; swallowed place failures (`placed=0`); dust-cross cooldown reset; sybil eviction / book-slot exhaustion then cancel + par fill; rung holder actions authorizing by `tx-sender` (force-leave / force-deposit); empty-rung donation capture; clone rungs passing the hash check. None of those is re-claimed below. The three findings here are in different code paths: the **book's seller actions** (not the rung holder actions), the **dust-holder leave trigger**, and the **non-repeatability of `vote-and-place` after activation**.

---

## F1 — HIGH (conditional): ccd015 seller actions authorize by `tx-sender` only — any intermediary contract can force-reprice a victim's live offer to 1 uSTX, and deny-mode post-conditions do not block it

**Where:** `contracts/extensions/ccd015-redemption-book-mia-stx.clar`
- `place-offer` L169–190: `(owner tx-sender)` (L174), pulls MIA from `owner`.
- `change-offer` L225–279: `(owner tx-sender)` (L230); reprice-only path `add-amount = none` moves **no assets at all**.
- `cancel-offer` L281–295: keys on `tx-sender` (L283), refunds MIA **to** the owner.

No function checks `contract-caller`. So in any transaction the victim signs, any intermediary contract the victim calls (a fake airdrop claim, a malicious aggregator, a compromised frontend's contract) can call the book as an inner call and act on the victim's offer, because `tx-sender` is still the victim.

**Why post-conditions don't save the victim.** The dangerous legs move no assets out of the victim in that transaction:
- `change-offer none u1` only rewrites the stored ask. No MIA/STX moves, so a deny-mode post-condition set has nothing to reject.
- `cancel-offer` refunds MIA *to* the victim — an inbound transfer, also not blocked by deny-mode post-conditions.
(The `place-offer` leg does pull MIA out of the victim and would be caught by deny-mode post-conditions; the reprice/cancel legs are the post-condition-invisible ones, and they are sufficient.)

**Concrete failure scenario (theft by burning + budget capture):**
1. Victim has a live book offer: 1,000,000 MIA at par. At the live par-scaled `u204249`, par ask = `1,000,000 × 10^6 × 204249 / 10^8 = 2,042,490,000 uSTX` (2,042.49 STX).
2. Attacker places their own offer at par (e.g. 2,000,000 MIA, ask 4,084,980,000 uSTX) — behind the victim's offer and behind any rung offers, normally filled last.
3. Victim signs an unrelated transaction calling the attacker's contract. Inside it, the contract calls `ccd015.change-offer none u1`. The book sees `tx-sender = victim`, finds the victim's offer, checks `ask > 0` and `at-or-below-par?` (1 uSTX is trivially below par, L234–250), moves no MIA, and re-inserts the victim's 1M MIA at ask **1 uSTX** — now the cheapest offer in the book, ahead of every rung.
4. Next `cross-book` (vault fuel, permissionless): `settle-step` fills cheapest first. The victim's 1,000,000 MIA is bought for **1 uSTX** and burned. The remaining budget then fills the attacker's par offer. With a 4,084,980,000 uSTX budget: victim receives 1 uSTX for MIA worth 2,042.49 STX at par; the attacker sells ~2M MIA at full par in the same cross, capturing budget that the rung ladder was supposed to absorb at a 2.5–37.5% discount.
5. Variant without any attacker offer: forced `cancel-offer` ejects the victim's offer (queue position destroyed, MIA refunded) at a moment of the attacker's choosing — e.g. in the same block before a fuel+cross bundle, so a par offer fills ahead.

Loss per victim is bounded only by the per-offer cap: a max-size 10M MIA offer repriced to 1 uSTX loses ~20,424.9 STX of par value in one cross. No depositor principal in a rung is touched — this hits direct book sellers, which after CCIP-028 (min-deposit 10,000 MIA) is the intended retail path.

**This is distinct from the already-submitted rung `tx-sender` finding**: that one is about `mia-rung` deposit/claim/leave (funds always flow to `tx-sender`; no theft). Here the book's reprice leg destroys the sale price of escrowed MIA and the loss is realized by the next permissionless cross — direct value loss, capturable by the attacker's own par offer.

**Fix (preserves every legitimate path):** assert `(is-eq contract-caller tx-sender)` at the top of `place-offer`, `change-offer`, and `cancel-offer`.
- Direct seller: `contract-caller == tx-sender == seller`. ✓
- Rung placing/cancelling: the rung calls the book inside `as-contract?` (`mia-rung.clar` L138–142 `offer-in-book`, L210–215 leave-cancel), so inside the book call `tx-sender == contract-caller == rung principal`. ✓ (This is also why the rung offers do enter the book under the rung's name — confirmed by the author's stxer run, offer owner = rung principal.)
- Malicious intermediary: `contract-caller == attacker contract ≠ tx-sender == victim`. ✗ blocked.
No in-scope caller needs a third-party intermediary to reach the book: dispatch operates on rungs, and rungs call the book themselves.

**Repro (stxer / clarinet fork, extends `simulations/stxer-mia-rung.mjs`):**
```clarity
;; attacker contract, deployed by anyone
(define-public (claim-airdrop)
  (contract-call? 'SP287ZSWRHF9NJEM0RE4SC5E9X6MVQCA8DTTQCC1P.ccd015-redemption-book-mia-stx
    change-offer none u1))
```
Steps: (1) activate CCIP-028 via `vote-and-place` as in the author's sim (par set, min-deposit 10,000 MIA, unpaused); (2) victim `place-offer 1000000000000 (par ask)`; (3) attacker `place-offer` 2M MIA at par; (4) victim calls `claim-airdrop` — expect `(ok true)`, and `get-offer victim` now shows `ustx: u1`; (5) fund book with 4,084,980,000 uSTX, `cross-book` — expect victim MIA burned for 1 uSTX paid, attacker offer filled at par with the remainder. Arithmetic above is exact integer math at par-scaled `u204249`; no fork was executed in this environment, the trace follows L225–279 (`change-offer`), L579–636 (`settle-step` cheapest-first), and the token's `transfer` asserting `from == tx-sender` (which is why the inner call succeeds).

---

## F2 — MEDIUM: a 1-micro-MIA dust holder can force-cancel and reprice an entire rung offer at any moment — and eject the rung entirely while the book is paused

**Where:** `contracts/rungs/mia-rung.clar`
- `deposit` L161–190: the only amount checks are `> u0` (L172) and the cap (L173). **There is no minimum deposit.** Anyone can become a holder of every rung for 1 micro-MIA each (10 micro-MIA total for the ladder) before `place`.
- `leave` L200–259: any holder, however small, triggers the full exit path: `cancel-offer` on the rung's whole book offer (L210–215), pro-rata payout, then best-effort re-place of the remainder at the *current* `ask-for` (L243, failure swallowed by `is-ok`).

**Scenario:** attacker deposits 1 micro-MIA into each rung pre-place. After activation the rungs sit in the book. At a chosen moment the attacker `leave`s (one dispatch tx for all ten): every rung offer is cancelled and re-placed. Consequences the attacker controls:
1. **Forced reprice:** the re-place recomputes the ask from current par (L56–71). After a par move, a dust holder — not the depositors, not a keeper — decides when the whole rung reprices and to which side of the queue it returns. (Queue-position reset on leave is listed as known; the point here is that a 1-micro-MIA position, not a material holder, holds that trigger for the entire 10M-MIA offer.)
2. **Ejection while paused:** `cancel-offer` has **no paused check** (ccd015 L281–295; contrast `place-offer` L182, `change-offer` L234, `cross-book` L304), so a dust leave during a DAO pause cancels the rung offer, and the re-place then fails on `ERR_PAUSED` and is silently swallowed (L243). The rung is out of the book until unpause **plus** a keeper re-place — a race against a fuel + par-offer + cross bundle in the first transactions after unpause. The same ejection happens whenever the re-place leg fails for other reasons (remainder under min-deposit, held over the 10M cap after a donation — those triggers are already reported; the dust actor who can fire them at will for 1 micro-MIA is the new part).

No principal is stolen; depositors can always leave. Impact is liveness/defense-removal: the cheapest possible holder controls the rung offer's presence and price timing.

**Fix options:** a material minimum rung deposit (e.g. a fraction of the book min-deposit) so the leave trigger costs real capital; and/or a permissionless `reprice` so repricing does not require a holder exit; and/or make `leave`'s re-place failure abort the leave when the book is paused and the leaver is not the last holder (trade-off: traps the leaver during pause — the minimum-deposit fix avoids that trade-off).

**Repro sketch:** deposit `u1` into `mia-rung-0250` pre-place; place the rung (author's sim path); `leave` from the dust holder — observe `cancel-offer` + re-place of the full remainder and a new queue position; repeat with book paused (`set-paused true` via DAO) — observe offer gone, `get-offer rung = none`, remainder idle in the rung.

---

## F3 — LOW: `vote-and-place` can never be used again after activation — every retry aborts inside `direct-execute`, so the place fold is unreachable

**Where:** `contracts/rungs/mia-rung-vote.clar` L58–72 calls `ccd001-direct-execute.direct-execute` first (L66–68, `try!`), then folds `place` (L69). `ccd001-direct-execute.clar` L85–87: once `signals >= signalsRequired`, **every** `direct-execute` call re-executes the proposal via `base-dao.execute` — there is no already-executed guard. The CCIP-028 proposal's `execute` asserts par is still `u0` (`ccip028-activate-mia-fair-redemption.clar` L18–21, `ERR_BOOK_ALREADY_INITIALIZED u28001`). After activation par is set, so any later `vote-and-place` — e.g. an approver retrying to place rungs that failed in the activation tx (under min-deposit then, topped up since; or evicted since) — aborts at the `try!` on L66 and the place fold never runs. The approver's signal also cannot be recorded through this path post-activation.

Impact is liveness/UX only: permissionless `dispatch.place` / direct rung `place` remain available, so no rung is permanently unplaceable. But the contract named for the job silently becomes a dead path after its first successful use, and an approver who retries it gets an abort with no placement — worth fixing before operators rely on it during an incident (e.g. re-placing evicted rungs under time pressure).

**Fix:** in `vote-and-place`, skip the signal leg when the proposal is already executed (read `base-dao executed-at`), or catch the direct-execute error and still run the place fold, returning both results. Regression test: activate via `vote-and-place`, evict or top up a rung, call `vote-and-place` again — expect `(ok {signals: ..., placed: u1})`, not an abort.

---

## Checked, no new finding claimed

- **Cooldown bypass:** none found. `last-cross-burn` is written only in `cross-book` (ccd015 L310) before settlement; a no-fill cross aborts at L324 and rolls the write back; a second cross in the same tx (even with the error swallowed by an attacker contract) cannot fill before `last-cross-burn + u2`. Dust-cross reset griefing is already reported by others.
- **Hash/trait bypass:** `RUNG_HASHES` in dispatch and vote are identical lists; recomputed sha512/256 of the ten committed rung sources matches all ten hashes; duplicates rejected in both. Identical-code clones pass by design (author's sim places a duplicate 2.5% rung) and carry the same hardcoded book/MIA with no admin — no theft path found there.
- **Rung accounting:** `acc-per-share`/`debt` ordering is sound (`sync` before every `pay-stx`, debt reset only after payout, `acc` monotone, `Σ owed ≤ fresh` per sync so `accounted-stx` cannot underflow); shares mint/burn 1:1 against MIA with `held/total-shares ≥ 1` pre-place, so no dilution/over-claim; partial-fill remainder repricing keeps the book sorted (remainder is the first kept entry and only gets cheaper); overflow products stay far below 2^128 at mainnet scales; `unwrap-panic` sites are bounded by construction.
- **Rung offers do enter the book:** `as-contract?` rebinds `tx-sender` to the rung principal for the inner call, the MIA token's `transfer` asserts `from == tx-sender`, and the author's stxer run shows offers owned by the rung principals with pooled amounts. (One earlier submission claims the opposite; the sim evidence and token source contradict it.)
- **Dispatch atomicity:** budget fold sums allocations to `total`, any rung error aborts the whole deposit/claim/leave; `place` swallowing per-rung failures is already reported.

*Prepared for AIBTC bounty `mxi2firs8528b05feb9d`. No on-chain transaction was made; this is a source audit with exact line references and integer arithmetic. F1 is the finding I would fix before activation: one assert in three book functions, preserving the rung and direct-seller paths while closing the intermediary reprice/cancel theft.*
