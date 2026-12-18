# Preloading Detail Data from Cached Lists

**Status** — implementation proposed in BIYD-1523. Read-only details display authorized cached fields immediately and replace the projection upon confirmation. Both complete own-list rows and partial Movements rows use one projection resolver.

The optional preload configuration in `createQueryGroupCRUD<Id, Preview>(entity, { schema, prepare, sources })` defines a destination Zod schema. The factory checks matching IDs and active rows, then automatically applies the destination schema's `safeParse` to the candidate, removing fields outside its declared shape. Use stripping object schemas, including nested objects. Optional `prepare(candidate, context)` checks access, adds known display data or redacts restricted fields. Return undefined to reject a candidate. The default source is the group's own authenticated array or paginated `{ items }` list; ordered `sources` follow it. The context includes the ID, user ID and `read<Data>(key)` to read a fresh authorized dependency without a request.

```typescript
import { z } from 'zod';
import { createQueryGroupCRUD, inyectKeysToQueries } from 'src/queries';
import { withDetailPreview } from 'src/queries/detailPreview';

const schema = z.object({ id: z.string(), title: z.string().optional().catch(undefined) });
type Preview = z.infer<typeof schema>;
const owner = z.object({ userId: z.string() }).passthrough();

const group = inyectKeysToQueries(createQueryGroupCRUD<string, Preview>('example', {
  schema,
  prepare: (candidate, { userId }) => {
    const row = owner.safeParse(candidate);
    return row.success && row.data.userId === userId ? row.data : undefined;
  },
  sources: [{
    key: () => ({ entity: 'example-feed', scope: 'read' }),
    project: candidate => {
      const row = z.object({
        id: z.string(), label: z.string(), userId: z.string(),
      }).safeParse(candidate);
      return row.success ? { ...row.data, title: row.data.label } : undefined;
    },
  }],
}), { auth: true });

// Inside a wrapper hook, with the matching read route enabled:
const { query, preview } = group.detail.useQueryOptions(id, isReadRoute);
return withDetailPreview(generatedDetail(id, { query }), preview);
```

The destination schema strips authorization metadata and unrelated source fields. A custom candidate changes only fields whose semantics differ. For example, transaction and recurrence list projections simply reuse membership evidence and an authorized account label; they do not enumerate the visual fields twice. A transfer with no source-account membership clears the protected fields before schema filtering.

**Observation and cache.** The generated hook returns canonical `data`, ordinary request status, and the separate typed `preview`. It performs the ordinary GET exactly once on a cold detail key, except transient-error retries. The preview neither seeds query data nor changes its pending status. `withDetailPreview` exposes it only before first success/failure; after success it disappears instead of merging with the response. The wrapper hides prior canonical data on denied access. `detailPreview.ts` subscribes to list-cache changes while a projection is eligible, including invalidated or modified membership evidence, and expires projections at 60 seconds. 400/401/403/404 invalidate source lists without refetch and stop retries. A transient first failure also removes preview during retries.

**Authorization and freshness.** Only authenticated successful, non-stale, non-invalidated list queries under 60 seconds old qualify. Sources are ordered and pages checked newest first. Login/logout or refresh to another subject purges authenticated queries without bulk refetching old IDs. Financial resource requests are generation-scoped; public responses continue normally. Restricted or replaced sessions cannot use preview. A remotely revoked membership may remain locally unknown until the cache is refreshed/invalidated or the canonical GET fails; the GET always enforces backend authorization.

**Types and available values.** The small Zod validators in `src/queries/detailContracts.ts` validate independent visual fields. These are not complete generated DTOs. Transaction's backend Date/TIMESTAMP serializes as ISO datetime; accept that or a valid date-only string. Recurrence read DTO omits the unloaded category relation.

| Detail | Safe projection |
| --- | --- |
| Transaction | Authorized account label/currency, amount, date, type, category, description and provenance if actually present. Movements supplies the ordinary amount and date; adjusted CPI and recurrence link wait for the canonical GET. |
| Recurrence | Authorized account label/currency, amount, type, name, description and start date if present. The derived schedule summary requires a valid complete rule. A Movements description is the name, and its date is creation time, not the rule start date. Do not invent schedule or generated-transaction description. |
| Transfer | Destination account membership required. Incoming amount/date/description/currency available from incoming movement. Source fields additionally require live source membership. Reciprocal legs in the same page with matching version/date can provide both amounts; fees and exchange rate never inferred. Own-list fields such as real cost display only if origin is authorized. |
| Account | Name, total and known currency from the member's authorized list row. No roles, invitation, or entity graph leaks through the projection. Opt in with `useAccount(id, true)` for read-only account screens and related labels. |
| Reminder | Owner's title, description and known start date, including paginated lists. The derived schedule summary requires a valid complete rule. Linked recurrence is fetched only after the reminder GET provides its ID. |

**Presentation.** Read pages select canonical data if present, otherwise the typed preview, for visual fields only. Dependent account GETs, attachment, recurrence link, share receipt, mutation actions and edit/forms are gated by canonical detail. An independently pending related Account GET can display its own authorized account preview. Transfer actions are enabled only for the full confirmed sides. Account administration and subqueries use only the confirmed account. The shared `ReadOnlyAmountField` exported from the existing ReadOnlyTransactionFields module reuses its original stylesheet and renderer for amounts and optional currency, displaying an em dash for an absent amount; no assumed symbol or retained WCL input state. Read-only date widgets remount when the visible date changes to avoid retaining withdrawn values.

**Verification.** The route test loads actual `useMovements` into cache and navigates to the actual TransactionPage with held detail GET and no seeded Transaction list. Verify immediate amount/currency, replacement on GET (including changed account/date), receipt and attachment gates, denied/expired/invalidated projections, transfer redaction and reciprocal legs, account summary, and canonical-only editing. Assert no projection enters the canonical cache.
