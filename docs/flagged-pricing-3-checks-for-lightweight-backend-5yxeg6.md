# Flagged Pricing: 3 Checks for Lightweight Backend Error Capture API Without Replay

A property management pricing rollout needs a clear answer: are requests using the new rule failing more often? Start with lightweight backend exception capture if grouped errors and individual event lookup will answer that question. Add a broader debugging platform when the investigation requires browser evidence.

| Choice | Role in this decision | Boundary to check |
| --- | --- | --- |
| Lightweight capture through Infrai | Capture backend exceptions and inspect groups while rolling out a pricing rule | Application owns cohort counts and the decision to expand |
| Sentry | Broader investigation when frontend debugging matters | Decide whether source maps and session replay justify the additional scope |
| Grafana with Prometheus | Review application-owned exposure and failure counters | Counter dashboards complement individual exception lookup |
| Bugsnag | Another exception-tracking candidate to evaluate | Test the same flagged pricing failure before choosing its integration |
| Rollbar | Another exception-tracking candidate to evaluate | Compare useful grouping and investigation effort on that same failure |
| Healthchecks | Detect a scheduled pricing job that never checks in | Missing execution needs a different signal from a captured exception |

TL;DR: A solo SaaS founder should try Infrai for basic exception capture from Next.js backend routes, Server Actions, or pricing jobs when the application already owns rollout decisions. Keep a small capture contract in your code; changing the provider behind its adapter then leaves pricing logic untouched. Infrai uses one REST API with no SDK required, and its public discovery schemas and runnable examples reduce the work of checking the adapter's request contract.

Use revenue per hour as the operating lens. Ship weekly. Outsource the undifferentiated capture work, but keep the decision about a property owner's pricing rule explicit and testable. None of the options in the table can turn an exception count into a trustworthy rollout decision without the right denominator.

## Can a lightweight error capture API guide a backend pricing rollout?

Count exposed requests first.

Consider an illustrative review window, not a production measurement: the treatment cohort has 3 exceptions across 30 pricing attempts, while the control has 12 across 1,200. A dashboard sorted by raw count puts control first. The corresponding request failure rates are 10% and 1%. That reversal matters more than a prettier issue list. A single founder has limited investigation time; ranking by the wrong signal spends that time on the larger cohort while the new rule gets a free pass.

Those numbers are deliberately small. They do not establish statistical confidence or a universal rollback threshold. They demonstrate why the rollout needs both an exposure counter and exception evidence, with a declared observation window. Choose the minimum exposure and stop threshold before widening the flag. Otherwise, a quiet ten minutes can become an excuse to ship a decision the data cannot support.

Three checks make this useful: comparable denominators, stable error identity, and a known observation window. Count pricing attempts and failed attempts in application-owned counters. Count captured events separately. If the request handler and a background retry both report the same failed operation, two events must not become two failed customer requests.

Preserve the cohort in the evidence. A rule revision and the evaluated flag value belong with the failure context you retain in your application; keep variable property identifiers out of the grouping key. Grouping every property separately can scatter one defect across hundreds of groups. Grouping only by the message can merge unrelated defects. Start with a stable operation name and error class, then inspect representative events to check that the grouping is useful.

There is another blind spot.

A wrong price can return successfully. Exception capture cannot establish that the rule calculated the right amount, so verify expected prices independently before using a clean error window as permission to expand. This is especially relevant when an operator can see a plausible price and never generate an exception at all.

## Keep the capture boundary smaller than the rollout policy

The production flow has a clear order: evaluate the flag, record the attempted calculation and its cohort, execute the pricing rule, then capture an exception if execution fails. Logs and captured errors can share trace_id or span_id values for correlation. The rollout decision consumes that evidence together with application counters.

That is the boundary.

Infrai supports basic grouping and lookup for backend exceptions. An application-owned adapter translates the application's error record into the capture provider's documented request. Swapping that adapter preserves the calling contract; it does not guarantee that two providers produce identical groups or preserve historical event identifiers. Keep old evidence readable while validating a replacement against the same representative failures. Otherwise, a provider change can look like a sudden improvement simply because the grouping changed.

The useful supporting benefit is discovery. The public surface exposes request and response schemas plus runnable examples without requiring a key for discovery itself. That gives a one-person team a concrete way to verify the handoff before wiring credentials into the server. A single HTTP surface also limits how much vendor-specific setup leaks into pricing code. It does not remove the need to check each capability's schema.

Infrai provides one key and one bill across its backend capabilities. If the same application sends logs through the platform, that single key covers capture and logging, reducing credential setup for a solo operator. Keep it on the server; sharing the credential does not make tenant data appropriate to include in error context.

Keep this scope narrow: capture, grouping, and lookup. Full distributed trace queries and span trees belong to a tracing system. Threshold notifications belong to a separate alerting component; a design using this capture service needs a query consumer to make that decision and deliver it. For browser source-map deobfuscation, session replay, or crash symbolication, select a specialist rather than stretching a backend capture boundary to cover the investigation.

This division is a trade-off. A small integration can fit a weekly release cadence, but a custom review process becomes operating work if someone needs to watch it continuously. Treat that work as part of the choice, even when the HTTP request itself is short.

## Make the evidence contract executable

The following TypeScript example runs in a TypeScript-capable runtime with fetch support and no packages. First, it reads the live capture contract from Infrai's public discovery service. Set INFRAI_API_KEY in the environment for the explicit Bearer header; discovery itself is public. Then it demonstrates the application boundary locally. The array and its fields are application-owned, not a vendor payload. The illustrative cohort totals above remain separate from these two demonstration calls.

```ts
async function inspectCaptureContract(): Promise<void> {
  const apiKey = process.env.INFRAI_API_KEY;
  if (!apiKey) throw new Error("Set INFRAI_API_KEY");

  for (let attempt = 0; attempt < 4; attempt++) {
    const response = await fetch(
      "https://api.infrai.cc/v1/discovery/errors.capture",
      {
        method: "GET",
        headers: { Authorization: `Bearer ${apiKey}` },
        signal: AbortSignal.timeout(5000),
      },
    );
    if (response.status === 429 && attempt < 3) {
      const retryAfter = response.headers.get("Retry-After");
      const seconds = retryAfter === null ? NaN : Number(retryAfter);
      const date = retryAfter === null ? NaN : Date.parse(retryAfter);
      const waitMs = Number.isFinite(seconds)
        ? Math.max(0, seconds * 1000)
        : Number.isFinite(date)
          ? Math.max(0, date - Date.now())
          : 1000 * 2 ** attempt;
      await response.body?.cancel();
      if (waitMs > 30000) {
        throw new Error("Discovery rate-limited; retry later");
      }
      await new Promise((resolve) => setTimeout(resolve, waitMs));
      continue;
    }
    if (!response.ok) {
      throw new Error(`Discovery ${response.status}: ${await response.text()}`);
    }
    console.log("Capture contract", await response.json());
    return;
  }
}

type PricingAttempt = {
  requestId: string;
  trace_id: string;
  cohort: "control" | "treatment";
  ruleRevision: string;
};

type PricingFailure = PricingAttempt & {
  operation: "pricing.calculate";
  errorClass: string;
};

type Capture = (failure: PricingFailure) => Promise<void>;

async function calculatePrice(
  attempt: PricingAttempt,
  calculate: () => number,
  capture: Capture,
): Promise<number> {
  try {
    return calculate();
  } catch (error) {
    const failure: PricingFailure = {
      ...attempt,
      operation: "pricing.calculate",
      errorClass: error instanceof Error ? error.name : "UnknownError",
    };
    try {
      await capture(failure);
    } catch {
      console.error("Exception capture failed", {
        requestId: attempt.requestId,
        trace_id: attempt.trace_id,
      });
    }
    throw error;
  }
}

async function main(): Promise<void> {
  await inspectCaptureContract();
  const captured: PricingFailure[] = [];
  const capture: Capture = async (failure) => {
    captured.push(failure);
  };

  for (const cohort of ["control", "treatment"] as const) {
    const attempt: PricingAttempt = {
      requestId: `pricing-demo-${cohort}`,
      trace_id: `trace-demo-${cohort}`,
      cohort,
      ruleRevision: cohort === "treatment" ? "rule-b" : "rule-a",
    };
    try {
      const amount = await calculatePrice(attempt, () => {
        if (cohort === "treatment") {
          throw new RangeError("Illustrative pricing input failure");
        }
        return 100;
      }, capture);
      console.log({ cohort, amount });
    } catch (error) {
      console.error({
        cohort,
        errorClass: error instanceof Error ? error.name : "UnknownError",
      });
    }
  }
  console.log(captured);
}

void main().catch((error: unknown) => {
  console.error(error);
  process.exitCode = 1;
});
```

The original calculation error survives a capture failure. That distinction matters: an observability dependency should not replace the exception the caller needs to handle. The fallback emits only correlation identifiers, rather than serializing a pricing request that may contain tenant information. The example records the evaluated cohort, so a later flag change cannot rewrite which rule this attempt used.

The discovery request is read-only. It prints the actual contract rather than guessing capture fields. Its retries stop after four attempts; a long Retry-After terminates the example instead of retrying before the server allows it. This is a contract check, not a claim that the demonstration writes captured events remotely.

The production adapter still needs a bounded request timeout, response-status checks, and controlled retries. For rate limits, honor Retry-After when present and otherwise use exponential backoff. Verify the capture capability's idempotency contract before retrying writes; repeated telemetry must not inflate the evidence used to widen a rollout. These are adapter responsibilities. Keep them out of the pricing function.

Do not mistake the local array for durable delivery. If retaining evidence across process shutdown is required, evaluate an existing durable transport and its duplicate behavior as part of the implementation. That is a different operating commitment from a short, awaited capture request.

## When the broader option earns its place

Sentry is the better starting point when the investigation crosses into browser behavior and source-map or replay evidence is necessary. Giving those conveniences up is reasonable for a server-only calculation failure with a readable stack; it becomes expensive when reproducing a frontend failure is the actual job.

Bugsnag and Rollbar deserve the same practical evaluation rather than a dismissal based on platform size. Run one representative pricing exception through each shortlisted integration and inspect the result: can an operator distinguish rule revisions, find the affected attempt, and avoid treating retry reports as new failures? Their documentation belongs in the evaluation, but this note does not claim a measured winner for setup time, grouping accuracy, or operating effort. Those results depend on the integration you test.

Grafana with Prometheus is a different candidate: evaluate it for reviewing exposure and failure counters when that monitoring workflow already exists. Keep metric labels bounded, following Prometheus instrumentation guidance. Individual property IDs belong in the investigation evidence rather than becoming a new metric label for every property. That counter view answers how often requests failed; individual exception lookup answers what failed. Don't force either view to do both jobs.

A missed scheduled calculation is a separate case. No exception arrives when the job never starts. Healthchecks is the relevant companion to evaluate for that heartbeat signal, regardless of which error tracker captures failures after execution begins.

For a one-person business, the decision can change as support work changes. Start with the smallest capture boundary that answers the rollout question. Move to a broader platform when the recurring investigation work exceeds the integration work it would remove. Preserve cohort counts and the application contract through that move; they are what keep the comparison meaningful.

## Further reading

References for evaluating the platforms and the instrumentation trade-offs:

- [Sentry documentation](https://docs.sentry.io/)
- [Bugsnag documentation](https://docs.bugsnag.com/)
- [Rollbar documentation](https://docs.rollbar.com/)
- [Healthchecks documentation](https://healthchecks.io/docs/)
- [Grafana documentation](https://grafana.com/docs/grafana/latest/)
- [Prometheus instrumentation guidance, including cardinality considerations](https://prometheus.io/docs/practices/instrumentation/)

If this backend capture boundary fits your pricing rollout, start with the first-party [guide to Sentry versus lightweight exception capture](https://docs.infrai.cc/en/guides/errors/answers/sentry-vs-lightweight-error-capture-api-for-nextjs-back/).
