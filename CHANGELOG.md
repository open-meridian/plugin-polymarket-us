# Changelog

## 0.9.0

SDK 0.38.0, contract 31: runs on a core of contract 31, which refuses older plugins.

## 0.8.2

SDK 0.37.0: waits for a lost sidecar.

SDK 0.37.1: a raw record kept from two threads at once waits instead of being dropped.

## 0.8.1

On open-meridian 0.36.2, contract 30, on core aae501d's harness (contract v30,
chart 0.1.538).

- **open-meridian 0.36.2** (`meridian plugin migrate --to 0.36.2`, pins only;
  nothing left by hand): the row-key rule (spec/the-lake rule 5, ruled
  2026-11-12) in the SDK's event-contract feed. Each contract's outcome
  (`<code>:outcome`) keeps its first determination's valid time; a later
  stage, an amended or disputed result or a re-proposal is a new version of
  the same key, its own determination's time its `event` source time where
  Polymarket US states it. No code of the plugin's changed: its outcomes are
  the SDK's.
- **Pins**: open-meridian 0.36.2 and its base by digest; meridian 0.1.60 in
  the check workflow and core's `aae501d` runtime and harness images, as
  before.

## 0.8.0

On open-meridian 0.36.1, contract 30, on core aae501d's harness (contract v30,
chart 0.1.538).

- **Polymarket US's terms in words** (ruling 1032): `licence_default` is gone
  from the contract. `meridian plugin migrate --to 0.36.0` wrote each licence
  as words ("Kept by the lake; kept 2 days at most."), which said what the
  lake did; each dataset now describes Polymarket US's terms
  (`declared.TERMS`): its public gateway free, no key; no rate limit and no
  terms of its own for the data stated in its documentation, beyond its
  Terms of Service; its exchange (QCX LLC, MIC QCEX) open to eligible
  persons in the United States. The plugin declares no licence: until a
  deployment admin sets one on Data sources, the lake keeps the rows and
  reads every use right restrictively.
- **How a gap is recovered** (W10.14): both datasets `stream_only` --
  Polymarket US serves no history of a book, nor of a settlement before it
  is final, and a want of `outcomes` is not answered. No sessions calendar,
  no `most_shards`.
- **A contract's category stated** (1035): the market's own `category`, in
  its word (`sports`, `crypto`), stated with its terms at ResolveIdentifier.
- **open-meridian 0.36.1** (`meridian plugin migrate --to 0.36.1`, pins
  only): on 0.36.0 a range market's bounds were stated with no unit, which
  core refuses; 0.36.1 states bounds only with their unit, which a price
  bound here leaves empty.
- **Pins**: open-meridian 0.36.1 and its base by digest; meridian 0.1.60 in
  the check workflow; core's runtime and harness at `aae501d`, by digest. The
  e2e reads each dataset's terms in words, its gap recovery and no licence
  set before the admin licenses them.
- The tests' raw store stand-in takes `RawStore.tend`'s signature (mypy).

## 0.7.0

On open-meridian 0.35.1, contract v29 (rulings 1003, 1004, 1005, 1009 to
1029), on core v29's harness.

- **One class for its role** (open-meridian 0.35: each role is one class). The
  data role's work is `Lake`, the SDK's `event_contracts.Feed` over Polymarket
  US's conversion, registered with `meridian.run`, which applies the first
  settings (`Lake.on_settings`: sample data switched, the raw store tended)
  before anything is heard and watches them again should their stream break,
  serves the pages, sets the figures on each heartbeat, hands what the lake
  wants to the class and starts `Lake.run` -- the SDK's feed's work and the
  plugin's health -- again after a backoff should it fail. Each minute the
  licences are read again and whether Polymarket US answers is said on its
  health. The tasks and the process exit it wired by hand are gone.
- **`meridian plugin migrate --to 0.35.0`** moved the pins and rewrote the
  feed's construction and handlers (the connection no longer given to it;
  `on_want` and `on_withdrawn` as `on_observations_wanted` and
  `on_want_withdrawn`). The entry point, the preview's hearing
  (`Recorder.hear`) and the e2e's reader (three role classes -- `custody`,
  `reporting`, `signal` -- on `meridian.run_async`, its acts made through
  them) were moved by hand.
- **The venue resolved through the role** (ruling 1023): open-meridian
  0.35.0's feed resolved its venue through the connection, which makes no
  act under `meridian.run`, so the e2e's wants were declined; 0.35.1 fixes
  it, and the pin moved there (`meridian plugin migrate --to 0.35.1`: only
  the pins move). The e2e's reader hears only what is recorded once it
  follows (`seed = False`), so its first read is the lake's first ask.
- **A market's category** (ruling 954) is not recorded yet: contract v29
  gives a data plugin no act carrying `BinaryEventContract.category`.
- **The pins:** open-meridian 0.35.1 and plugin-python:0.35.1 by tag and
  digest (`sha256:cdc92bc9...71a9b614`); core's runtime and harness
  `1ae36f0` (merged as 3f99222, chart 0.1.339) by digest; meridian 0.1.56
  in check.yaml.

## 0.6.1

SDK 0.33.4: raw-record writes and enum conversion fixes (ruling 937).

- **The pins:** open-meridian 0.33.1 to 0.33.4, and plugin-python:0.33.4 by tag
  and digest (`meridian plugin migrate --to 0.33.4`: only the pins move).

## 0.6.0

On open-meridian 0.33.1, contract v28 (rulings 624 to 626), on core v28's
harness.

- **No bars, and why** (624): open-meridian 0.33.1 lets an event-contract
  venue keep hourly and daily bars (`Market.bars`, `Feed.keep_bars`);
  Polymarket's and Kalshi's plugins do from 0.11.0. This one keeps none and
  declares no `bars` dataset: Polymarket US's public price history is
  "book-derived Yes and No display prices", which "are not individual
  trades" (docs.polymarket.us, "Get Price History", read 2026-10-26), and
  its public trades are only on its WebSocket, which this REST-polled
  plugin does not hold. The README says so; `a-daily-bar` stays not
  presented.
- **The feed delay** (626): the SDK's producer now stands its want on the
  quote where the last trade states no time; this plugin's last trade
  states one, so its case passes as before, on the SDK's producer.
- **The pins**: open-meridian 0.33.1 and plugin-python:0.33.1 by tag and
  digest (`sha256:75ec238c...d5f46bac`); core's runtime and harness stay at
  `8def82a` (chart 0.1.313); `meridian` stays 0.1.52 in check.yaml.

## 0.5.0

On open-meridian 0.33.0, contract v28 (meridian-design `plans/the-v28-build.md`;
task `sdk-contract/venue-plugins-keep-outcome-stages-and-bars`), on core
v28's harness.

- **Fees by market category** (571's category column; task
  `sdk-contract/event-contract-fees-vary-by-market-category`): Connection's
  "Limits and use" gains a "Fees" row, and `read_connection` a `fees`
  record -- Polymarket US's published taker fee rate by market category
  (0.0695; Table Tennis 0.10; combos their own curve), what makers get back,
  the formula, and its source and the day it was read (docs.polymarket.us,
  "Fee Schedule", read 2026-10-26, effective 2026-10-19), for the options
  sample's fee schedule to take (`fees.py`). Each market states its own
  `category` and `feeCoefficient`, which applies to it.
- **Outcomes stay final.** Polymarket US publishes no proposed, determined
  or disputed stage ("All resolutions are final"), so an outcome is still
  recorded once, final, and `challenge_ends_at_ns` stays 0.
- **The suite's v28 cases**: `reports-its-feed-delay` is presented (518: the
  latency cases are required again), a standing want kept current, its
  rows' age at the edge; `a-crossed-quote-is-recorded-invalid` on a
  synthetic market whose book is crossed (`CROSSED`); the option-chain,
  filings, duplicate and gap cases not presented, the SDK's list
  (`EVENT_CONTRACTS_NOT_PRESENTED`, ruling 602).
- **`meridian plugin migrate`** (to_0_33_0): e2e/reader.py's SubjectRefs
  handed to the SDK are `meridian.SubjectRef` (ruling 599).
- **The pins**: open-meridian 0.33.0 and plugin-python:0.33.0 by tag and
  digest (`sha256:c95f1a03...c0fe39c6`); core v28's runtime and harness at
  `8def82a` (chart 0.1.313) by digest; `meridian` stays 0.1.52 in
  check.yaml until 0.1.53 is released.
- The README's "not released" line is gone.

## 0.4.0

On open-meridian 0.32.2, contract v27 (meridian-design `plans/the-v27-build.md`,
§B and §G), on core v27's harness.

- **The e2e in full.** Core v27's stand-in platform (a5da59a) holds
  Polymarket US in its venue master by its MIC, QCEX, so the custodian's
  records are minted by their ticker under QCEX, paying one dollar:
  `HARNESS_HOLDS_NO_QCEX` and the harness-limited path are gone, and every
  step runs -- prices, the quote, no event group, the decline, the outcome,
  both read tools and the lake's record. Each row now names the venue by
  its `VEN-` ID, with no miss.
- **No challenge deadline.** Contract v27's `Outcome.challenge_ends_at_ns`
  stays 0 ("deadline not reported"): every Polymarket US resolution is
  final, so it states no window. Said in the README, AGENTS.md and
  docs/overview.md.
- **The suite's v27 cases** are named not presented through the SDK's
  `EVENT_CONTRACTS_NOT_PRESENTED`: the seven rates cases;
  `records-a-datasets-liveness` (Polymarket US is polled each second, and no
  stream gives a heartbeat); `queries-the-lake-within-bounds`, about trades
  from v27 (it records none); and `reports-its-feed-delay`, about latency,
  with ruling 518's reason (core receives ReportLatency from contract v28,
  ruling 515).
- **No events loop.** It reports no event group, so it runs no
  `Feed.keep_events`, and a range market's bounds, sent with a group's
  report from contract v27 (ruling 464), reach no row here yet.
- **The pins**: open-meridian 0.32.2 and plugin-python:0.32.2 by tag and
  digest (`sha256:2235d96d...54020b80`); core v27's runtime and harness at
  `a5da59a` (chart 0.1.310) by digest; `meridian` 0.1.52 in check.yaml.
  e2e-latest.yaml keeps the harness's hidden logs (`include-hidden-files`).
- Its `DatasetLicence` sets none of 0.32.2's five new fields: core v27
  refuses a registration carrying them until a core that accepts them is
  published. The terms page is unchanged.

## 0.3.1

On open-meridian 0.31.1: a range market's bounds on its contract (the gaps
spec's A4).

- **Bounds on the contract.** `convert.contract` sets `Contract.floor` and
  `.cap` from the market's `assetPriceTerms` -- a range bucket's
  `rangeLower` and `rangeUpper`, each inclusive, a tail's open side none;
  an above/below market's `strike`, an inclusive floor -- which 0.3.0 read
  but held off it: 0.31.1's contract map keeps a bound and reads it back.
  `bound_unit` stays empty (a bound here is a price, whose unit is an
  instrument's ID). A bound reaches no row in contract v26; its data path
  is contract v27's (ruling 464).
- **The SDK's check restored.** 0.31.1's
  `test_a_record_already_complete_is_not_resolved_again` holds ruling 312's
  ticker itself, so this plugin's override is gone.
- **The pins**: open-meridian 0.31.1 and plugin-python:0.31.1 by tag and
  digest (`sha256:67781f14...a3535b39`); core v26's runtime and harness and
  `meridian` 0.1.49 as 0.3.0 set them.

## 0.3.0

On open-meridian 0.31.0, contract v26: the data role's work is the SDK's
(sdk-contract/the-sdk-carries-each-roles-common-logic; ruling 234: the v26
plan's "Polymarket US adopts event_contracts"), on core v26's harness. One
version for v26: it carries 0.2.0 (contract v25: the whole declaration and
docs/), which never merged on its own.

- **The data role from the SDK's helpers.** `market.py`, `dgm.py`,
  `contracts.py` and `raw.py` are gone: the work is
  `meridian.roles.data.event_contracts.Feed` (prices, quotes and outcomes)
  over this venue's values (`convert.PolymarketUsMarket`) and
  `ContractMap`, raw records `meridian.edge.RawStore`, and the pages the
  SDK's for an event-contract venue (`page.py` builds them; `templates/`
  gone), answering the kind's `ConnectionRead` and `DatasetsRead`. What it
  records is unchanged: one market one binary contract, its YES side,
  prices in dollars from `{"value", "currency"}`, the book read once for
  the quote and the last trade, outcomes from `/settlement` once a market is
  `MARKET_STATUS_RESOLVED`, final. From open-meridian 0.31.0 each contract
  is sent with its ticker (its slug under `QCEX`) beside its symbol (ruling
  312). `e2e/reader.py` stays as this plugin's own e2e stand-in.
- **suite-same retired.** The tests copied from plugin-kalshi
  (`test_suite`, `test_dgm`, `test_page`, `test_raw`, `conftest`) are one
  class, `tests/test_data_role.py`, running the SDK's `EventContractsChecks`
  against this plugin's conversion and the data suite by name; raw records
  are tested in the SDK. The SDK check
  `test_a_record_already_complete_is_not_resolved_again` is held to ruling
  312's ticker until open-meridian 0.31.1 corrects its own.
- **Event groups are not reported.** Polymarket US groups its markets into
  events (`/v1/events/slug/{slug}`), but a market's answer names no event
  and no public read answers a market's event; the plugin never reads the
  venue's event list, and Polymarket US says not to parse a slug. Its event
  answer states no flag either. So the data suite's `reports-an-event-group`
  and `reports-a-flag-the-venue-does-not-state` are not presented, with why.
- **A range market's bounds** (A4) are read in `convert.py` from its
  `assetPriceTerms` (a bucket's `rangeLower` and `rangeUpper`, each
  inclusive, a tail's open side none; an above/below market's `strike`, a
  floor inclusive), but not yet set on the contract: open-meridian 0.31.0's
  contract map cannot keep a bound and sends none.
- **e2e on core v26's harness**: the custodian states the contract's ticker
  under `QCEX` beside its own symbol (ruling 199), and step 5a reads no
  event group by the contract. The stand-in platform (core 17a13a2,
  `deploy/harness/platform.py`) holds no `QCEX` in its venue master, so it
  mints no Polymarket US contract and the custodian's records stay
  provisional, which the lake does not price: the run proves what that
  harness can (the datasets, nothing asked before a want, the records
  provisional, a price read unanswered, no row) and its later steps wait
  behind `HARNESS_HOLDS_NO_QCEX` for the stand-in to hold Polymarket US.
  On a failure it logs the instruments, the plugin's Datasets record and
  the lake's record, and e2e.yaml keeps the hidden `.e2e/` logs.
- **The pins**: open-meridian 0.31.0 and plugin-python:0.31.0 by tag and
  digest (`sha256:e041f83c...24cf5d2`), which `make image` builds on as an
  upload does; core v26's runtime and harness (17a13a2, merged as 648e25f)
  by digest; `meridian` 0.1.49, the first CLI carrying contract v26's
  suites.

Earlier versions are described in the git history.
