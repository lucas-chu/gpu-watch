# GPU rental-price board

## Summary

Add a `/rent` market board for on-demand GPU compute. The board compares
prices from AWS, Azure, CoreWeave, Lambda Labs, RunPod and Vast.ai in USD per
GPU-hour. It also identifies SF Compute and Hyperbolic as link-only providers.
Every normalized rate shows the provider's raw hourly price and the GPU count
used in the calculation.

The rental pipeline must remain separate from the purchase pipeline. Purchase
history records one-time USD prices for physical hardware. Rental history
records recurring USD-per-GPU-hour rates for cloud capacity. Mixing these units
would make both datasets and their charts incorrect.

## Decisions taken on the requester's behalf

The factory made these product decisions after the requester gave a general
go-ahead. The requester must confirm them when approving this specification.

1. **Use one canonical hyperscaler region.**
   - AWS uses `us-east-1`.
   - Azure uses `eastus`.
   - The region is part of a quote's identity. It is not optional display
     metadata.
   - The board does not select the cheapest global region. A global minimum can
     be cheap only because the region has no usable capacity or does not meet a
     reader's latency, residency or networking constraints.
2. **Keep marketplace and supply-pool semantics visible.**
   - A Vast.ai row uses the lowest currently rentable on-demand offer as its
     headline.
   - The row also shows the P50 rate, the eligible-offer count and the
     minimum-to-P50 spread.
   - The board never shows the maximum Vast.ai offer. One expensive outlier
     does not describe the market.
   - RunPod Community and RunPod Secure are separate variants. The board does
     not average them or silently select the cheaper pool.
3. **Show purchase prices only for exact GPU matches.**
   - A rental GPU with an exact `purchaseSlug` shows the current purchase price
     and links to `/gpu/[slug]`.
   - A generic or cloud-only GPU shape shows `—`.
   - V1 does not calculate break-even hours. A rental rate includes power,
     cooling, networking and support. A bare-card purchase price does not.

## Product behavior

1. `/rent` shows one group per rental GPU and one row per provider quote
   identity.
   - A quote identity is `(gpuKey, providerId, variant, region)`.
   - Changing the region or supply pool creates a different quote.
   - Rows within a GPU group sort by current normalized rate, lowest first.
   - GPU groups follow the order in the rental catalog.
2. Each normalized row shows:
   - GPU name, form factor and VRAM when known.
   - Provider, provider class, variant and region.
   - The primary USD-per-GPU-hour rate.
   - The raw instance, node or GPU hourly rate.
   - The divisor and a readable derivation, such as
     `$55.04/instance-hr ÷ 8 GPUs = $6.88/GPU-hr`.
   - The observation time.
   - A direct link to the provider's rate or offer surface.
3. The primary rate uses the following display precision:
   - Three decimal places below `$10/GPU-hr`.
   - Two decimal places at or above `$10/GPU-hr`.
   - Calculations and stored values keep their full numeric precision. Display
     rounding never feeds another calculation.
4. The board highlights the cheapest fresh, verified normalization in each GPU
   group.
   - A stale row remains visible with a `stale` label.
   - A stale row cannot win the cheapest highlight.
   - A row with uncertain normalization remains visible if its GPU identity is
     known. Its normalized cell shows `—`, its raw rate remains visible, and
     its status explains which divisor or mapping is missing.
5. Vast.ai means the currently available marketplace, not a list price.
   - Query the offers endpoint with `type: "ondemand"`,
     `verified: { eq: true }`, `rentable: { eq: true }` and
     `rented: { eq: false }`.
   - Do not add a hidden reliability threshold, location filter, port
     requirement or performance threshold. Those constraints describe a
     workload that the board does not know.
   - An eligible offer must also have:
     - A mapped `gpu_name`.
     - A positive integer `num_gpus`. Fractional-GPU offers are out of scope.
     - A finite positive `dph_total`.
   - Normalize every eligible offer as `dph_total / num_gpus`.
   - Sort the normalized rates in ascending order.
   - The floor is the first rate.
   - For an odd count, P50 is the middle rate.
   - For an even count, P50 is the arithmetic mean of the two middle rates.
   - The spread is `floor–P50`.
   - The raw derivation uses the floor offer's `dph_total` and `num_gpus`.
   - Read every available page. If the API imposes a hard result cap, label the
     metric `P50 of N returned offers` instead of claiming a market-wide P50.
   - If no offer remains after filtering, replace the latest row state with
     `no supply right now`. Preserve history, but do not leave the previous
     floor standing as a current quote.
6. RunPod exposes two rows per GPU when both prices exist.
   - `communityPrice` produces the `Community` variant.
   - `securePrice` produces the `Secure` variant.
   - Both are on-demand USD-per-GPU-hour rates.
   - `communitySpotPrice` and `secureSpotPrice` are ignored in v1.
   - A published rate does not claim that capacity is guaranteed. The row says
     `published rate`; the provider remains the source of availability.
7. Fixed-price providers expose one row for each supported offering.
   - AWS uses Linux, Shared tenancy, Used capacity status and On-Demand terms
     in `us-east-1`.
   - Azure uses `Consumption` prices, USD, hourly meters and `eastus`.
     Spot, low-priority, reservation and savings-plan rows are excluded.
   - Lambda Labs parses only cards explicitly labeled on-demand. Commitment
     rates are excluded.
   - CoreWeave parses only the on-demand node prices.
8. SF Compute and Hyperbolic appear in a separate `Link-only providers`
   section below the live board.
   - Their rate cells do not show zero, `N/A`, an estimate or a stale copied
     price.
   - SF Compute says that live order-book data requires an API token and a
     defined delivery window.
   - Hyperbolic says that no public machine-readable rental catalog was
     available at the research date.
   - Each row links to the provider's current product or market surface.
9. The board shows the current purchase price beside an exact rental match.
   - The value comes from the existing purchase quote layer.
   - It links to the existing GPU detail route.
   - Rental rows never write into purchase history.
10. The page supports provider and GPU text filters. Filters do not change the
    underlying quote, URL canonical or JSON-LD.
11. Empty states are explicit.
    - No successful rental sweep yet: `Rental rates are warming up`.
    - One live provider failed: retain its last successful rows, mark them
      stale when required, and show provider freshness.
    - One marketplace has no supply: show `no supply right now`.
    - No rows match local filters: show `No rental rates match these filters`.
12. Desktop uses a comparison table. Narrow screens use stacked rows with the
    same fields and reading order. Raw derivation must not disappear on mobile.

## Technical design

### Current state

The purchase pipeline is centered on `lib/gpus.ts` and the listing contract in
`lib/types.ts:80`. `refreshAll()` in `lib/refresh.ts:90` searches every
configured `(source, GPU)` pair. `lib/store.ts:38` writes purchase observations
to `data/history.json`. `lib/quotes.ts:89` converts those observations into
purchase quotes.

These types cannot represent rental rates safely:

- `Listing` is a title-matched search result for one physical item.
- `Gpu.priceMin` and `Gpu.priceMax` are one-time purchase-price guards.
- `DayStat` is documented and rendered as USD, not USD per hour.
- A cloud instance can contain several GPUs.
- A marketplace returns a changing offer distribution rather than one list
  price.
- Some rental GPUs do not have a physical card entry in `lib/gpus.ts`.

The implementation must not change the meaning of these purchase contracts.

### File layout

Add the rental pipeline under one namespace:

- `lib/rentals/types.ts`
  - Rental-only domain contracts.
- `lib/rentals/catalog.ts`
  - Canonical rental GPU identities.
  - Exact optional purchase-slug links.
  - Provider-name aliases for dynamic catalogs.
- `lib/rentals/provider-skus.ts`
  - Audited provider SKU and node mappings.
  - Raw billing unit, GPU count, region, evidence URL and verification date.
- `lib/rentals/providers.ts`
  - The eight-provider registry, modes, colors, refresh intervals, stale
    thresholds, regions, URLs and notes.
- `lib/rentals/adapters/{aws,azure,coreweave,lambda,runpod,vast}.ts`
  - One adapter per live provider.
- `lib/rentals/adapters/index.ts`
  - Active adapter registry.
- `lib/rentals/normalize.ts`
  - The only raw-rate-to-GPU-rate conversion.
  - Vast.ai aggregation.
- `lib/rentals/refresh.ts`
  - Per-provider scheduling, failure isolation and writes.
- `lib/rentals/store.ts`
  - The only module that reads or writes rental JSON files.
- `lib/rentals/quotes.ts`
  - Freshness, grouping, sorting, cheapest-row selection and purchase joins.
- `data/rental-rates.json`
  - Latest normalized or explicitly unnormalized rows.
- `data/rental-history.json`
  - Daily rental observations.
- `data/rental-meta.json`
  - Per-provider attempts, successes, due times and errors.
- `app/rent/page.tsx`
  - The server-rendered route, metadata and JSON-LD.
- `components/RentalBoard.tsx`
  - Client-side provider/GPU filters and responsive presentation.
- `app/api/rent/refresh/route.ts`
  - Explicit forced rental refresh. Keep `app/api/refresh/route.ts` purchase
    only for compatibility.

Do not add rental fields to `lib/types.ts`, `lib/gpus.ts`, `lib/sources.ts`,
`data/history.json`, `data/listings.json` or `data/meta.json`.

### Core contracts

`lib/rentals/types.ts` must express raw provider data separately from display
snapshots:

```ts
export type RentalBillingUnit = "gpu_hour" | "instance_hour" | "node_hour";

export interface RawRentalOffer {
  providerId: string;
  providerSku: string;
  rawGpuName: string;
  rawHourlyUsd: number;
  currency: "USD";
  billingUnit: RentalBillingUnit;
  reportedGpuCount?: number;
  variant: string;
  region: string;
  tier: "on_demand";
  available: boolean;
  url: string;
  observedAt: string;
}

export type RentalLatest = RentalSnapshot | RentalNoSupply;

export interface RentalSnapshot {
  quoteId: string;
  gpuKey: string;
  providerId: string;
  providerSku: string;
  variant: string;
  region: string;
  usdPerGpuHour: number | null;
  rawHourlyUsd: number;
  billingUnit: RentalBillingUnit;
  gpuCount: number | null;
  normalization: "verified" | "unavailable";
  normalizationReason?: string;
  p50UsdPerGpuHour?: number;
  eligibleOfferCount?: number;
  url: string;
  observedAt: string;
  status: "live" | "normalization_unavailable";
}

export interface RentalNoSupply {
  quoteId: string;
  gpuKey: string;
  providerId: string;
  variant: string;
  region: string;
  url: string;
  observedAt: string;
  status: "no_supply";
}

export interface RentalAdapter {
  id: string;
  fetchOffers(): Promise<RawRentalOffer[]>;
}
```

The exact property order is not important. The separation and meanings are.
Adapters must not calculate a headline marketplace rate or join to purchase
data.

### Canonical rental catalog

`lib/rentals/catalog.ts` is the identity spine. Each entry contains:

- `key`: stable rental identity.
- `name`: reader-facing name.
- `vendor`.
- `vram`: exact capacity when known.
- `formFactor`: PCIe, SXM, NVL, Grace Hopper or `unknown`.
- `purchaseSlug`: optional exact key into `lib/gpus.ts`.
- `aliases`: provider-specific raw names.

#### Initial catalog

The initial catalog covers:

- NVIDIA B200 192GB SXM.
- NVIDIA H200 141GB SXM.
- NVIDIA H100 80GB SXM.
- NVIDIA H100 80GB PCIe.
- NVIDIA H100 NVL.
- NVIDIA GH200.
- NVIDIA A100 80GB SXM.
- NVIDIA A100 40GB PCIe.
- NVIDIA L40S.
- NVIDIA RTX 6000 Ada.
- NVIDIA GeForce RTX 5090.
- NVIDIA GeForce RTX 4090.
- NVIDIA V100 32GB when the provider reports 32GB explicitly.
- Generic H100, A100 and V100 keys when a provider does not expose enough
  memory or form-factor information for an exact key.

Do not ingest every name in a dynamic provider catalog automatically. A new GPU
requires a canonical entry, provider alias, exact memory/form-factor decision
and fixture. This keeps the board datacenter-focused while retaining the
requested RTX 4090 and RTX 5090 comparison.

Identity rules:

1. Form factor and memory are part of the key when the provider supplies them.
2. Map `RTX 4090`, `RTX 5090`, `RTX 6000 Ada`, `L40S`, `V100 32GB`,
   `A100 40GB`, `A100 80GB`, `H100 PCIe`, `H100 SXM`, `H100 NVL`, `H200
   SXM` and `B200 SXM` to existing purchase slugs only when the provider
   identifies the same shape.
3. A provider label such as `H100` without memory or form factor maps to a
   generic rental key such as `h100-unknown`. It does not map to
   `h100-pcie` or `h100-sxm`.
4. Cloud-only products such as GH200 use their own rental keys and have no
   `purchaseSlug`.
5. A provider alias must map to exactly one rental key. Startup validation
   fails on duplicate aliases.
6. Every non-null `purchaseSlug` must resolve through `gpuBySlug()`. Startup
   validation fails on a dangling slug.

This explicit join makes the purchase comparison possible without making the
purchase catalog understand cloud SKUs.

### Audited SKU and node mappings

`lib/rentals/provider-skus.ts` owns every static divisor. An entry contains:

- `providerId`.
- Exact provider SKU or node label.
- `gpuKey`.
- `gpuCount`.
- `billingUnit`.
- `region`.
- Optional variant.
- Public evidence URL.
- `verifiedAt` ISO date.

Provider mappings work as follows:

- AWS instance types map to an exact GPU count. Examples include
  `p5.4xlarge → 1` and `p5.48xlarge → 8`.
- Azure VM SKUs map to an exact GPU count.
- CoreWeave node labels map to their documented node composition.
- Lambda one-GPU cards map to `gpuCount: 1`.
- RunPod's price fields are already per GPU-hour. Their billing unit is
  `gpu_hour`; the divisor is one.
- Vast.ai uses each offer's `num_gpus`. It does not use a static divisor.

The normalizer must not guess a GPU count from an instance-name suffix. It must
not copy the count from a similar SKU. A missing, zero, fractional or
conflicting count produces `normalization_unavailable`.

`pnpm coverage rent` must warn when:

- A fetched static SKU has no mapping.
- A mapping was not observed in the provider payload.
- A mapping evidence URL or verification date is missing.
- A verification date is more than 90 days old.
- An alias or purchase slug is invalid.

This makes normalization drift visible before a wrong derived number reaches
the board.

### Normalization contract

`lib/rentals/normalize.ts` is the only module allowed to assign
`usdPerGpuHour`.

For every offer:

1. Require `tier === "on_demand"`.
2. Require finite `rawHourlyUsd > 0`.
3. Require `currency === "USD"` and an hourly billing interval at the adapter
   boundary.
4. Resolve the provider SKU or dynamic GPU alias.
5. Resolve a positive whole `gpuCount`.
6. Calculate:

   `usdPerGpuHour = rawHourlyUsd / gpuCount`

7. Store the raw value, raw billing unit, divisor and normalized full-precision
   result together.

Provider interpretation:

- **AWS:** `instance hourly USD / mapped GPUs per instance`.
- **Azure:** `VM hourly USD / mapped GPUs per VM`.
- **CoreWeave:** `node hourly USD / mapped GPUs per node`.
- **Lambda Labs:** on-demand card hourly USD / the explicit card GPU count.
- **RunPod:** published per-GPU-hour field / 1.
- **Vast.ai:** each offer's `dph_total / num_gpus`, followed by the marketplace
  aggregation defined above.

Examples that fixture tests must preserve:

- AWS `p5.48xlarge`: `$55.04 / 8 = $6.88/GPU-hr`.
- AWS `p5.4xlarge`: `$6.88 / 1 = $6.88/GPU-hr`.
- CoreWeave HGX H100: `$49.24 / 8 = $6.155/GPU-hr`.
- Vast.ai: an offer at `$0.96/hr` with eight GPUs is `$0.12/GPU-hr`.

The adapter must retain enough provider text or identifiers for
`pnpm why rent` to print the derivation. The latest store does not need to
retain every Vast.ai offer after it records the winning offer, P50 and count.
### Provider registry

`lib/rentals/providers.ts` contains exactly these v1 sources:

| ID | Provider class | Mode | V1 rate surface |
| --- | --- | --- | --- |
| `aws` | Hyperscaler | `api` | Public EC2 regional offer file |
| `azure` | Hyperscaler | `api` | Azure Retail Prices API |
| `coreweave` | Neocloud | `scrape` | Public on-demand node price page |
| `lambda` | Neocloud | `scrape` | Public on-demand price cards |
| `runpod` | Neocloud | `api` | Public GraphQL GPU type catalog |
| `vast` | Marketplace | `api` | Current on-demand offer search |
| `sfcompute` | Marketplace | `link` | Market link; authenticated order book is deferred |
| `hyperbolic` | Neocloud | `link` | Product link; no public rental catalog |

The mode describes how this application obtains a rate. It does not describe
the provider's business model. The registry must not reuse `lib/sources.ts`;
that file describes physical-hardware sellers and powers `/sources`.

### Provider adapters

All adapters may reuse timeout, retry, parsing and header helpers from
`lib/adapters/http.ts`. They must return all supported rates in one provider
call or one paginated provider pass. They must not issue one request per rental
GPU.

- **AWS**
  - Read the public `AmazonEC2` regional offer file for `us-east-1`.
  - Apply an allowlist of mapped instance types before producing offers.
  - Accept Linux, Shared tenancy, Used capacity status and On-Demand terms.
  - Cache the response using ETag/Last-Modified validators and the provider's
    24-hour interval. The large offer file must not download every ten minutes.
- **Azure**
  - Use the Retail Prices API with server-side filters for `eastus`, USD,
    `Consumption` and hourly virtual-machine meters.
  - Follow `NextPageLink` until complete.
  - Apply the mapped VM SKU allowlist.
  - Exclude meter names or product names containing `Spot`, `Low Priority`,
    `Reservation` or `Savings Plan`, case-insensitively.
- **Lambda Labs**
  - Parse the public pricing page.
  - Keep cards explicitly labeled on-demand.
  - Reject commitment, cluster and reserved prices.
- **CoreWeave**
  - Parse the public pricing page.
  - Keep on-demand node/hour entries whose node labels have audited mappings.
- **RunPod**
  - Query `gpuTypes` once.
  - Emit Community and Secure as separate raw offers.
  - Ignore both spot fields.
- **Vast.ai**
  - Use the documented offer filters in Product behavior.
  - Follow pagination or request the documented maximum page size until all
    returned pages are consumed.
  - An optional server-side `VAST_API_KEY` may be used if the endpoint requires
    authentication. Never expose it to the client or persist it.

An adapter failure is isolated to that provider. It cannot prevent other
providers from writing successful snapshots.

### Latest store and history

`data/rental-rates.json` contains only the latest state for each quote identity.
It replaces that provider's prior latest rows after a successful fetch.

- A successful empty Vast.ai result writes `no_supply` for each previously
  represented GPU key and removes those old rows from cheapest consideration.
- A provider error does not replace its last successful rows.
- A normalization error writes the raw row with a null normalized rate and a
  reason.

`data/rental-history.json` uses:

```text
gpuKey → quoteId → YYYY-MM-DD → RentalDayStat
```

`RentalDayStat` contains:

- `floorLo`: lowest headline rate observed that day.
- `floorHi`: highest headline rate observed that day.
- `p50Lo` and `p50Hi`: optional Vast.ai median range for the day.
- `n`: successful snapshots accumulated that day.
- `eligibleOffers`: offer count from the latest snapshot that day.
- `at`: latest observation timestamp.

History keeps full precision and is never used as a current quote after a
marketplace reports no supply. V1 accrues this history but does not add rental
charts or rate deltas.

`data/rental-meta.json` stores:

```text
providers[providerId] = {
  lastAttempt,
  lastSuccess,
  nextDue,
  error
}
```

Link-only providers have no refresh metadata.

### Refresh policy

Use per-provider intervals:

- RunPod: 10 minutes.
- Vast.ai: 10 minutes.
- Lambda Labs: 6 hours.
- CoreWeave: 6 hours.
- AWS: 24 hours.
- Azure: 24 hours.
- SF Compute: never in v1.
- Hyperbolic: never in v1.

Each live provider has its own in-flight promise. Concurrent ticks join that
provider's promise. A slow AWS refresh must not block a due Vast.ai refresh.

`app/api/tick/route.ts` remains the single traffic-driven heartbeat:

1. Call the existing purchase `ensureFresh()`.
2. Call rental `ensureRentalFresh()`.
3. Return the existing `lastRefresh` and `refreshing` properties unchanged.
4. Add `rentalLastRefresh`, `rentalRefreshing` and per-provider freshness.

This is an additive API change. Existing `LiveStatus` clients continue to work.
The rental coordinator runs only providers whose `nextDue` has passed. A fast
provider refresh is one catalog/market request, not one request per GPU. This
keeps rental traffic bounded and avoids rerunning stable hyperscaler catalogs
on the purchase board's ten-minute cadence.

The stale threshold is two missed intervals for each provider. Until that
threshold, a last successful fixed price may remain eligible and shows its
observation time. At the threshold, the row becomes stale and cannot win the
cheapest highlight. `no_supply` takes effect immediately and does not wait for
the stale threshold.

`app/api/rent/refresh/route.ts` and `pnpm rent:refresh` force all live rental
providers and wait for the result. They do not force a purchase sweep.

### Quote and purchase join

`lib/rentals/quotes.ts`:

1. Reads rental latest state and metadata.
2. Marks rows fresh, stale, no-supply or unnormalized.
3. Groups rows by `gpuKey`.
4. Sorts normalized fresh rows by rate.
5. Selects the cheapest fresh verified row.
6. Reads purchase quotes only for exact non-null `purchaseSlug` values.
7. Returns display-ready data to `app/rent/page.tsx`.

The join is read-only. No rental module calls a purchase store writer.

### Page structure

`app/rent/page.tsx` is `force-dynamic` and contains:

1. Breadcrumb: `board / rental prices`.
2. H1: `GPU rental prices`.
3. Intro copy that defines USD per GPU-hour and on-demand scope.
4. Freshness summary by provider.
5. Provider and GPU filters.
6. The responsive rental comparison board.
7. A visible normalization-method note.
8. The link-only provider section.
9. An on-page methodology section that defines:
   - Canonical regions.
   - Instance/node normalization.
   - Vast.ai floor and P50 semantics.
   - Published-rate versus guaranteed-availability limits.
10. A short follow-up note for spot, committed and reserved pricing.

Add a `rent` link to the main navigation in `app/layout.tsx:92`, before
`sources`. Keep `/rent` one hop from every page.

### SEO and structured data

The route metadata contains:

- Canonical `/rent`.
- Title `GPU Rental Prices — Cloud GPU Cost per Hour`.
- A description that names USD per GPU-hour, on-demand rates and representative
  providers.
- Rental-specific keywords.
- Complete Open Graph fields, including `siteName` and `locale`, because Next
  replaces rather than deep-merges the object.
- Matching Twitter metadata.

Add builders to `lib/seo.ts` for:

- `CollectionPage`.
- `Dataset` for the current normalized rental observations.
- `ItemList` for current live quote rows.
- `BreadcrumbList`.

Use `Dataset`, not `Product` or `AggregateOffer`, for the rental collection.
The board records observed rates from heterogeneous services and does not sell
one standardized product. JSON-LD includes only current, verified normalized
rates. Link-only and unnormalized rows remain visible HTML but do not become
numeric dataset observations.

Add `/rent` to `app/sitemap.ts:9`:

- Use `rental-meta.json`'s newest successful observation as `lastModified`.
- Use `changeFrequency: "hourly"`.
- Use priority `0.9`.

### SF Compute token recommendation

Keep SF Compute link-only in v1. Make authenticated order-book support a
follow-up.

A live integration requires:

- A server-only `SF_COMPUTE_API_TOKEN` created by `sf tokens create` or the SF
  Compute account UI.
- Bearer authentication for `https://api.sfcompute.com`.
- A product decision for the delivery window.
- Requests to `/preview/v2/orderbook/depth` or
  `/preview/v2/orderbook/quote` with required `start_at`, `end_at` and
  accelerator requirements.
- An audited SF instance-SKU-to-GPU-count map.
- Conversion from decimal `NodeHour` prices to USD per GPU-hour.
- A defined order-book statistic, such as best ask plus visible depth, that is
  not mislabeled as a static on-demand list price.
- Secret rotation and failure handling. The token must never enter source,
  JSON stores, logs or client bundles.

The token buys authenticated live market depth or a quote for a specific future
delivery interval. It does not buy a timeless public rate. Adding it in v1
would force an arbitrary delivery-window decision and would make SF Compute
look directly comparable when it is not. The link-only row is more honest until
that product behavior is specified.

## Decisions

### Separate rental pipeline

- **Chosen:** Parallel rental types, adapters, store and quotes.
  - Advantage: Units and marketplace semantics stay explicit.
  - Advantage: Purchase behavior and historical charts cannot regress through
    unit mixing.
  - Disadvantage: Some orchestration and storage code is duplicated.
- **Rejected:** Extend `Listing`, `History` and `SourceAdapter`.
  - Advantage: Fewer files.
  - Disadvantage: Purchase bands, listing matching and daily-low semantics do
    not describe rentals.

### Canonical regions

- **Chosen:** AWS `us-east-1` and Azure `eastus`, always shown.
  - Advantage: Stable and auditable comparisons.
  - Disadvantage: The row is not the cheapest rate available worldwide.
- **Rejected:** Cheapest region on each refresh.
  - Advantage: Smaller headline.
  - Disadvantage: Region changes alter the product and can reward unusable
    capacity.
- **Rejected:** Every region in v1.
  - Advantage: Complete hyperscaler coverage.
  - Disadvantage: The board becomes a regional cloud catalog rather than a GPU
    comparison page.

### Marketplace summary

- **Chosen:** Vast.ai floor, P50, eligible count and floor-to-P50 spread.
  - Advantage: Matches the site's low-price orientation without hiding market
    depth.
  - Disadvantage: Does not communicate the full distribution.
- **Rejected:** Floor only.
  - Advantage: Simple.
  - Disadvantage: One scarce offer can make the whole market look cheaper than
    it is.
- **Rejected:** Mean or maximum.
  - Advantage: Easy to calculate.
  - Disadvantage: Expensive outliers dominate both.

### Purchase comparison

- **Chosen:** Exact adjacent purchase quote and detail link.
  - Advantage: Enables a distinctive rent-versus-buy reference without
    inventing equivalence.
  - Disadvantage: Generic cloud shapes have no purchase value.
- **Rejected for v1:** Break-even hours.
  - Advantage: Answers an intuitive reader question.
  - Disadvantage: `purchase price / rental rate` omits utilization and hosting
    costs and produces false precision.

### Per-provider refresh intervals

- **Chosen:** Ten minutes for fast markets, six hours for public price pages and
  24 hours for hyperscaler catalogs.
  - Advantage: Fresh volatile data without repeatedly downloading stable,
    expensive catalogs.
  - Disadvantage: Scheduling and freshness are provider-specific.
- **Rejected:** Run every rental adapter every ten minutes.
  - Advantage: Simpler.
  - Disadvantage: Wasteful traffic and unnecessary load on providers.

### Link-only providers

- **Chosen:** Explicit rows without numeric rates.
  - Advantage: The page represents requested providers without fabricating
    data.
  - Disadvantage: The comparison is incomplete.
- **Rejected:** Hard-coded observed prices.
  - Advantage: More populated launch page.
  - Disadvantage: Values become unauditable and stale immediately.

## Assumptions

- Provider payload fields and public page structures are those observed during
  research on 2026-08-28. Adapter fixture tests and live diagnostics must detect
  upstream changes.
- Provider rates exclude taxes and workload-specific extras unless the
  provider's raw hourly field includes them. The UI labels the values as
  provider-published compute rates, not final invoices.
- V1 runs in the repository's existing single-instance, file-backed deployment
  model.

## Out of scope

- Spot, interruptible, bid, committed-use, reserved and savings-plan rates.
- Currency conversion and non-USD meters.
- More AWS or Azure regions.
- Availability guarantees or launch automation.
- Total-cost-of-ownership comparisons.
- Rental detail routes, charts and deltas. V1 still accrues rental history.
- A live SF Compute adapter.
- A live Hyperbolic adapter without a public rental catalog.
- Changes to the purchase source registry or `/sources` purchase semantics.
- Break-even hours. A follow-up must require:
  - A user-visible assumed utilization rate.
  - A user-visible hosting-cost term for power, cooling, networking and space.
  - A declared ownership horizon.
  - A sensitivity range rather than one authoritative number.

## Validation criteria

### Deterministic data validation

Add minimal recorded fixtures under `scripts/fixtures/rentals/`. Do not commit
full provider catalogs, secrets or user-specific payloads.

Add `pnpm rent:verify` using `tsx` and Node assertions. It must verify:

1. AWS `$55.04 / 8` equals `$6.88/GPU-hr`.
2. AWS `$6.88 / 1` equals `$6.88/GPU-hr`.
3. CoreWeave `$49.24 / 8` equals `$6.155/GPU-hr`.
4. Vast.ai `$0.96 / 8` equals `$0.12/GPU-hr`.
5. Vast.ai eligibility excludes non-on-demand, unverified, non-rentable,
   already-rented, fractional-GPU, zero-count and invalid-price offers.
6. Vast.ai floor, even/odd P50, offer count and spread are exact.
7. A zero-offer Vast.ai snapshot returns `no_supply` and cannot reuse the
   prior floor as current.
8. RunPod Community and Secure remain separate quote identities.
9. Spot fields never enter a v1 snapshot.
10. Missing static GPU counts produce a null normalized rate and preserve the
    raw rate.
11. Stale rows cannot win cheapest selection.
12. Every alias is unique and every `purchaseSlug` resolves.
13. Purchase fixtures and stores are unchanged by a rental refresh.

### Existing diagnostics

Extend the existing commands without breaking their current purchase syntax:

- `pnpm probe rent [provider]`
  - Prints raw offer count, accepted count and the first normalized rows.
  - Prints mode and canonical region.
  - Makes no request for link-only providers.
- `pnpm why rent <gpu-key> <provider>`
  - Prints every relevant candidate's acceptance or rejection reason.
  - Prints raw rate, billing unit, divisor, normalized full-precision result,
    variant and region.
  - For Vast.ai, prints each eligibility field that rejected an offer.
- `pnpm coverage rent [provider ...]`
  - Prints each catalog `(GPU, provider, variant, region)` as `live`,
    `no supply`, `link only`, `unmapped`, `stale mapping` or `error`.
  - Fails with a non-zero exit code for duplicate aliases, dangling purchase
    slugs, invalid divisors and fetched static SKUs without mappings.

Run live diagnostics:

```sh
pnpm probe rent runpod
pnpm probe rent vast
pnpm why rent rtx-4090 vast
pnpm coverage rent
```

### Application validation

1. `pnpm rent:verify` passes.
2. Existing purchase diagnostics keep their current argument forms and pass
   representative invocations:

```sh
pnpm probe newegg "RTX 5090"
pnpm why rtx-5090 newegg
pnpm coverage newegg
```

3. `pnpm build` passes.
4. A forced rental refresh does not modify `data/history.json`,
   `data/listings.json` or `data/meta.json`.
5. `/api/tick` retains the existing response properties and adds rental
   freshness properties.
6. `/sitemap.xml` contains one canonical `/rent` entry.
7. The served `/rent` HTML contains:
   - One canonical link.
   - The expected title and description.
   - `CollectionPage`, `Dataset`, `ItemList` and `BreadcrumbList` JSON-LD.
   - No numeric JSON-LD observation for SF Compute, Hyperbolic or an
     unnormalized row.
8. A fixture-backed page render shows the raw derivation for every normalized
   row and `—` plus a reason for an uncertain divisor.
9. A zero-supply fixture shows `no supply right now` and no stale Vast.ai
   headline.

### Visual proof

Use computer-use against a running production build. Attach one video to the
implementation PR that shows:

1. `/rent` at desktop width.
2. Provider and GPU filtering.
3. A Vast.ai floor, P50, spread and eligible count.
4. Separate RunPod Community and Secure rows.
5. Raw instance/node derivation.
6. An exact purchase-price link.
7. SF Compute and Hyperbolic link-only rows.
8. The responsive stacked layout at mobile width.

Screenshots alone are not sufficient because filtering and responsive behavior
are interactive.
