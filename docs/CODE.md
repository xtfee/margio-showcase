# Code samples

Short excerpts from the private Margio codebase, picked to show how the main decisions look in code. They are lightly trimmed (imports and some comments removed), not rewritten.

- [The model can only pick a shown candidate](#the-model-can-only-pick-a-shown-candidate)
- [Rules the model gets, written from measured failures](#rules-the-model-gets-written-from-measured-failures)
- [High-similarity matches are confirmed, never trusted blindly](#high-similarity-matches-are-confirmed-never-trusted-blindly)
- [Technical parameters beat text similarity](#technical-parameters-beat-text-similarity)
- [A dictionary that one wrong click cannot poison](#a-dictionary-that-one-wrong-click-cannot-poison)
- [A test that fails on any SQL query without a tenant filter](#a-test-that-fails-on-any-sql-query-without-a-tenant-filter)
- [Numbers the way Polish price lists write them](#numbers-the-way-polish-price-lists-write-them)
- [A private demo copy for every visitor](#a-private-demo-copy-for-every-visitor)

---

## The model can only pick a shown candidate

`lib/pipeline/layer4-llm-rerank.ts`. The LLM answers with strict structured output. `choice` is an enum of the candidate numbers shown in this request plus `null`, so the model cannot invent a product or return an ID from somewhere else. The answer is still validated, and anything unexpected falls back to human review.

```ts
// choice is a string enum ("1".."N" plus null) — the nullable-enum shape
// documented for strict structured outputs. The model physically cannot
// return a number outside the candidate list. reasoning comes first so a
// non-reasoning model states the deciding parameter before choosing.
export function buildResponseSchema(candidateCount: number): Record<string, unknown> {
  const choices: (string | null)[] = [];
  for (let i = 1; i <= candidateCount; i++) choices.push(String(i));
  choices.push(null);
  return {
    type: 'object',
    additionalProperties: false,
    required: ['reasoning', 'choice', 'confidence'],
    properties: {
      reasoning: { type: 'string' },
      choice: { type: ['string', 'null'], enum: choices },
      confidence: { type: 'integer' },
    },
  };
}

export function parseRerankResponse(content: string, candidateCount: number): LlmRerankAnswer | null {
  let parsed: unknown;
  try {
    parsed = JSON.parse(content);
  } catch {
    return null;
  }
  if (!isRecord(parsed)) return null;

  const { choice, confidence, reasoning } = parsed;
  if (typeof reasoning !== 'string') return null;
  if (typeof confidence !== 'number' || !Number.isInteger(confidence) ||
      confidence < MIN_CONFIDENCE || confidence > MAX_CONFIDENCE) {
    return null;
  }

  let choiceNumber: number | null = null;
  if (choice !== null) {
    if (typeof choice !== 'string' || !/^\d+$/.test(choice)) return null;
    choiceNumber = parseInt(choice, 10);
    if (choiceNumber < 1 || choiceNumber > candidateCount) return null;
  }

  return { choice: choiceNumber, confidence, reasoning: reasoning.trim().slice(0, LLM_REASONING_MAX_CHARS) };
}
```

The candidate type passed to this module has a name and a unit and no price field, so "the model never sees prices" is enforced by the type system, not by a comment.

---

## Rules the model gets, written from measured failures

Same file. Rule 1 lists the parameters that must match exactly. Rule 5 and "number of gangs" were added after the real-data measurement: the model had auto-accepted "connecting wires to terminals" as a connector and "cable line test" as a cable, and confused single and double sockets. After the change, the labour-item errors on the real-data set went from 2 to 0.

```ts
const SYSTEM_PROMPT = `You match one line item from a Polish construction cost estimate (kosztorys) to a product from a wholesaler price list (cennik). You get the item and numbered candidates. Choose the candidate that is the SAME product, or null.

Rules:
1. When the item states a technical parameter, the candidate must have exactly the same value: cross-section (3x1,5 is not 3x2,5), rated current and tripping curve (B16 is not B20 and not C16), residual current (30mA is not 100mA), IP rating, power in W, dimensions, number of modules or poles, number of gangs (single "pojedyncze" is not double "podwójne"), lamp base (E27 is not E14), voltage, wire insulation colour (blue N is not yellow-green PE).
2. The product type must match: corrugated conduit "peszel" is not rigid conduit "RL", flush-mounted "podtynkowa" is not surface-mounted "natynkowa", two-way switch "schodowy" is not series switch "świecznikowy".
3. Words describing installation method or usage ("układany pod tynkiem", "do gniazd") and marketing words are not decisive.
4. If no candidate is the same product, answer null. Never pick the closest one just because it is close. If unsure between a candidate and null, answer null.
5. Some items are only work, with no product to buy: tests and measurements ("badanie", "pomiar"), connecting wires ("podłączenie"), excavation, transport. For them answer null. An item naming the product being installed ("Montaż opraw - Oprawa X") does refer to that product.
...`;
```

---

## High-similarity matches are confirmed, never trusted blindly

`lib/pipeline/match-decision.ts`. The first measurement showed that every wrong automatic match came from vector search with similarity ≥ 0.9, which skipped the LLM entirely. Now those matches go to the LLM too, and if the model does not answer, the fallback is human review, not the auto-accept. After any layer, a unit gate stops an auto-accept that would price the line in the wrong unit.

```ts
export async function rerankStage(normalized, filtered, semanticDecision, baseTrace, rerank): Promise<MatchOutcome> {
  const best = filtered[0];
  const confirmHighSimilarity = rerank?.confirmHighSimilarity ?? LLM_RERANK_CONFIRMS_HIGH_SIMILARITY;
  if (!rerank || !best || !shouldRerank(best.similarity, confirmHighSimilarity)) {
    return { decision: semanticDecision, layer: 3, llmSuggestion: null, trace: baseTrace };
  }
  // A layer 3 auto-accept waiting for confirmation falls back to review, not to accept.
  const fallback = isLayer3AutoAccept(best.similarity)
    ? pendingConfirmation(semanticDecision)
    : semanticDecision;

  const candidates = filtered.slice(0, LLM_RERANK_TOP_K);
  const result = await rerankWithLlm(
    { name: normalized.rawName, unit: normalized.unit },
    toCandidateViews(candidates),
    { model: rerank.model, timeoutMs: rerank.timeoutMs, transport: rerank.transport }
  );
  const llmDecision = decideFromLlm(result, candidates, rerank.autoAcceptConfidence, fallback);
  return {
    decision: llmDecision.decision,
    layer: llmDecision.layer,
    llmSuggestion: llmDecision.suggestion,
    trace: { ...baseTrace, llmCandidateIds: candidates.map((c) => c.itemId), llm: result },
  };
}

/**
 * Unit gate after every layer: an auto-accepted product sold in a different
 * unit with no known conversion (kosztorys "m", cennik "szt") would price
 * the line wrongly, so it goes to manual review instead.
 */
async function applyUnitGate(outcome, normalized, rawName, tenantId): Promise<MatchOutcome> {
  const { decision } = outcome;
  if (decision.status !== 'AUTO_ACCEPT' || !decision.chosenCandidateId) return outcome;
  const units = await resolveItemUnits(tenantId, decision.chosenCandidateId, normalized.unit, rawName);
  if (units === null || units.status !== 'mismatch') return { ...outcome, units };
  return {
    ...outcome,
    units,
    decision: {
      ...decision,
      status: 'HITL',
      reasoning: `Sent to manual review: unit mismatch, no known conversion (${decision.reasoning})`,
    },
  };
}
```

`decideMatch()`, which calls these stages, only reads from the database. The API route and both evaluation scripts call the same function, so the benchmark measures exactly the production code.

---

## Technical parameters beat text similarity

`lib/pipeline/layer2-parameter-extractor.ts`. To an embedding model, a 3×2.5 mm² cable and a 3×1.5 mm² cable are nearly the same text. Before any fuzzy step can choose, candidates whose stated parameters contradict the estimate line are dropped. A parameter missing on one side never counts as a conflict.

```ts
// True when a parameter stated by both sides differs. A parameter missing on
// either side never conflicts — the candidate just doesn't say.
function conflicts(query: TechnicalParameters, candidate: TechnicalParameters): boolean {
  if (query.crossSection && candidate.crossSection) {
    if (query.crossSection !== candidate.crossSection) return true;
  } else {
    const querySize = conductorSizeOf(query);
    const candidateSize = conductorSizeOf(candidate);
    if (querySize && candidateSize && querySize !== candidateSize) return true;
  }
  return EXACT_KEYS.some((key) => query[key] && candidate[key] && query[key] !== candidate[key]);
}

export function filterByParameters(
  candidates: Array<{ candidateId: string; name: string }>,
  query: TechnicalParameters
): Array<{ candidateId: string; name: string }> {
  if (!hasComparableParameters(query)) return candidates;
  return candidates.filter((candidate) => !conflicts(query, extractParameters(candidate.name)));
}
```

`EXACT_KEYS` covers breaker curve and rating, residual current, IP class, power, voltage, lamp base, diameter, volume and insulation colour. All of it is plain parsing, with no AI.

---

## A dictionary that one wrong click cannot poison

`lib/pipeline/dictionary-trust.ts` and `lib/config/dictionary.ts`. A manual decision is saved so the same line resolves instantly next time. One mis-click would otherwise auto-accept the wrong product on every future quote, so a human-sourced entry has to earn trust.

```ts
// pg_trgm similarity(query normalized_name, target normalized_name) at or
// above which a single HITL decision is trusted. Calibrated on real tenant
// data: wrong picks reached ~0.41, so 0.5 keeps a margin.
export const DICTIONARY_TRUSTED_NAME_SIMILARITY = 0.5;

// Below that similarity, a HITL entry is trusted once the user has chosen the
// same target this many times.
export const DICTIONARY_MIN_CONFIRMATIONS = 2;

// Whether layer 1 may auto-accept a dictionary hit. Entries written by the
// pipeline already passed an auto-accept bar when they were created; entries
// written by a human need close wording or repeated confirmation.
export function isDictionaryEntryTrusted(entry: DictionaryEntryEvidence): boolean {
  if (entry.sourceLayer !== HITL_SOURCE_LAYER) return true;
  if (entry.nameSimilarity >= DICTIONARY_TRUSTED_NAME_SIMILARITY) return true;
  return entry.confirmations >= DICTIONARY_MIN_CONFIRMATIONS;
}
```

---

## A test that fails on any SQL query without a tenant filter

`tests/tenant-filter-guard.test.ts`. The project rule is that every SQL query filters by `tenant_id`, taken from the verified JWT session. Instead of trusting code review, a test scans every SQL string in `app/` and `lib/`. A short list of reviewed exceptions (login, registration, cron fan-out, migrations) carries a written reason each.

```ts
const SCANNED_DIRS = ['app', 'lib'];
const SQL_CALL = /(?:\bdb|\.query)\(\s*(`[\s\S]*?`|'(?:[^'\\]|\\.)*')/g;
const DATA_STATEMENT = /\b(SELECT|INSERT|UPDATE|DELETE)\b/i;
const MIN_EXPECTED_QUERIES = 100;

const EXCEPTIONS: Exception[] = [
  {
    file: 'app/api/auth/login/route.ts',
    contains: 'FROM users WHERE lower(email)',
    reason: 'login: the tenant is not known before authentication',
  },
  // ... 7 more, each with a reason
];

function violationsIn(file: string, source: string): string[] {
  const violations: string[] = [];
  for (const match of source.matchAll(SQL_CALL)) {
    const sql = match[1];
    if (!DATA_STATEMENT.test(sql)) continue;
    scannedQueries++;
    if (/tenant_id/i.test(sql) || TENANT_TABLE.test(sql)) continue;
    if (isException(file, sql)) continue;
    violations.push(`${file}: ${sql.replace(/\s+/g, ' ').slice(0, 120)}`);
  }
  return violations;
}

describe('multi-tenant SQL guard', () => {
  it('every data query filters by tenant_id (or is a reviewed exception)', () => {
    expect(findViolations()).toEqual([]);
    // Guards against the scan silently matching nothing.
    expect(scannedQueries).toBeGreaterThan(MIN_EXPECTED_QUERIES);
  });
});
```

The last assertion matters: without it, a refactor that changed how queries are called would make the scan find nothing and pass forever.

---

## Numbers the way Polish price lists write them

`parseLocaleNumber`. Polish files write `1.234,56`, others `1,234.56`, and some just `12,5`. The last separator is the decimal one; a separator that repeats is a thousands separator.

```ts
export function parseLocaleNumber(value: string): number {
  const cleaned = value.replace(/[^\d.,\-]/g, '');
  if (cleaned.length === 0) return NaN;

  const lastComma = cleaned.lastIndexOf(',');
  const lastDot = cleaned.lastIndexOf('.');
  let canonical: string;

  if (lastComma !== -1 && lastDot !== -1) {
    const decimal = lastComma > lastDot ? ',' : '.';
    const thousands = decimal === ',' ? '.' : ',';
    canonical = cleaned.split(thousands).join('').replace(decimal, '.');
  } else if (lastComma !== -1) {
    canonical = isRepeated(cleaned, ',') ? cleaned.split(',').join('') : cleaned.replace(',', '.');
  } else if (lastDot !== -1 && isRepeated(cleaned, '.')) {
    canonical = cleaned.split('.').join('');
  } else {
    canonical = cleaned;
  }

  const n = parseFloat(canonical);
  return Number.isFinite(n) ? n : NaN;
}
```

The same care applies inside product names: an early version turned `3x2,5` into `3x25`, which is a different cable. A data migration rewrote the names and dictionary keys stored that way.

---

## A private demo copy for every visitor

`lib/db/migrations/019_demo_clone_margin.sql` and `lib/demo/sandbox.ts`. Every login with the public demo credentials gets its own copy of a template company, made by one SQL function in one transaction. IDs are derived deterministically from the new tenant ID, and every timestamp is shifted so that "approved 30 days ago" always means 30 days before today. Copies expire after 24 hours, and one IP can create at most 10 per hour.

```sql
BEGIN
  SELECT now() - created_at INTO shift FROM tenants WHERE id = p_template;
  IF shift IS NULL THEN
    RAISE EXCEPTION 'Demo template tenant % not found', p_template;
  END IF;

  INSERT INTO tenants (id, name, plan, status, margin_alert_threshold, price_basis,
                       created_at, demo_expires_at)
  SELECT t, name, plan, status, margin_alert_threshold, price_basis, now(), p_expires_at
  FROM tenants WHERE id = p_template;

  INSERT INTO price_list_items (id, tenant_id, supplier_id, source_id, ean, sku,
                                normalized_name, raw_name, unit, price, currency,
                                created_at, updated_at, embedding)
  SELECT md5(t::text || id::text)::uuid, t, md5(t::text || supplier_id::text)::uuid,
         md5(t::text || source_id::text)::uuid, ean, sku, normalized_name, raw_name,
         unit, price, currency, created_at + shift, updated_at + shift, embedding
  FROM price_list_items WHERE tenant_id = p_template;
  -- ... projects, items, dictionary, snapshots, extra-work annexes
```

```ts
/**
 * Creates a fresh copy of the demo tenant. Sandbox users cannot log in with a
 * password (their hash matches nothing); they only use the token issued here.
 */
export async function createDemoSandbox(): Promise<DemoSandbox> {
  const templateId = await findTemplateTenantId();
  const email = sandboxEmail(randomBytes(SANDBOX_ID_BYTES).toString('hex'));
  const expiresAt = new Date(Date.now() + DEMO_SANDBOX_TTL_SECONDS * 1000);
  const result = await db(
    'SELECT new_tenant_id, new_user_id FROM clone_demo_sandbox($1, $2, $3, $4)',
    [templateId, email, UNUSABLE_PASSWORD_HASH, expiresAt]
  );
  const row = result.rows[0] as CloneRow;
  return { tenantId: row.new_tenant_id, userId: row.new_user_id, email, expiresAt };
}
```

Embeddings are copied with the rows, so a new demo copy costs nothing in OpenAI calls.
