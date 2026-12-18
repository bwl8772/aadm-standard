# Live runtime proof

> When a change names a runtime mechanism, a unit test, a stub, or a fake model does not prove that mechanism produced output. The host's tests and CI still decide pass or fail. This page adds no identifier.

Stack-agnostic. Field names below are generic labels for the facts a host records. They are not a product schema.

## When this applies

This page applies when the plan or slice names one of these mechanisms:

- AI or model inference
- a schedule or cron
- a background job, queue, or worker
- a pipeline
- external I/O (a call the process makes to something outside itself)

If the mechanism is disabled, or the plan or slice names none of these, this page does not apply. Add no acceptance line and treat the rule as not applicable.

## What counts as live proof

Live proof is a run of the **production entry point** with all of the following:

| Fact | Required value |
|------|----------------|
| `execution_count` | Greater than 0 |
| `primary_output_count` | Greater than 0 |
| `fallback_used` | False |
| Required side effects | Each one recorded as verified |

A unit test, a stub, or a fake model offered as that proof is **not live proof**.

## Stop the line

Stop and replan when the mechanism is enabled, `execution_count` is greater than 0, and either:

- `primary_output_count` is 0, or
- `fallback_used` is true

Name the missing fact (`primary_output_count` or `fallback_used`, and `fallback_reason` when one was recorded). Do not keep editing until the plan accounts for it.

## Entry-point parity

Compare the production entry point with the preview, admin, or test entry point at the same stages, in this order:

1. trigger
2. job
3. processor
4. storage
5. reader
6. the stored artifact

Each stage is a short label plus whether that path reached it.

A divergence is the first stage the comparison path reaches while production does not, or a stored artifact that differs between the two paths.

A stage nobody reported is **unknown**. It is not a failure.

## Acceptance line

When this page applies, the plan or slice carries this one line:

> Verify from the production entry point with `primary_output_count` greater than 0, no fallback (`fallback_used` false), and required side effects recorded.

Other plans and slices carry no such line.

## What this page does not do

- It does not add an `AUTH`, `SEAM`, or `TRACE` id. A consumer that reads a different field name than the producer writes for the same value is [TRACE-02](trace-catalog.md) (rename drift), cited with [AUTH-21](auth-catalog.md).
- It does not grade the host. Pasted facts are framing. Pass or fail stays in the host's tests and CI. See [`CONFORMANCE.md`](../CONFORMANCE.md) §3.

## Related

- [`evidence-model.md`](evidence-model.md) — what is not evidence.
- [`trace-catalog.md`](trace-catalog.md) — TRACE-02 for a written-versus-read field name.
- [`../templates/acceptance-criteria.md`](../templates/acceptance-criteria.md) — optional block for this page.
