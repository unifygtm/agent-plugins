---
name: enrichment
description: Enrichment with Unify; find work emails, phone numbers, firmographics, funding, technographics, job postings, and fresh employment data for known companies or people. Use when the user has specific entities (names, domains, LinkedIn URLs, a DataTable, CRM records) and needs more data on them, including email verification before outreach.
---

# Enrichment: adding data to known entities

For work emails and phone numbers of known people, individually or in batches,
use `create_person_email_enrichment_job` for work email and
`create_person_phone_enrichment_job` for phone when the corresponding tools
are available.

When both fields are requested, start with work email for each person. As soon
as that lookup finishes, start the same person’s phone lookup with the original
identifiers and the returned work email in `input.email`. The email gives phone
providers another way to match the person. If the lookup returns no email,
continue with the identifiers you have. For phone-only requests, use any
supplied email directly.

Use `run_agent` (see `agent-runs`) for company and profile enrichment, personal
email lookups, and explicit email deliverability verification.

## Bulk contact enrichment

Use the supplied list or page through the source DataTable with
`load_datatable`. Start one job per person and requested field, in batches
within the client's concurrency limits. Keep each task or job ID associated
with its source row and collect results from those same jobs.

Treat completion notifications as updates to the same batch. If the client
has an editable table, update its cells in place. In chat, collect rows
silently and send one table after every requested lookup has finished,
including misses. If a batch is taking a while, group completions into an
occasional count such as “5 of 5 email lookups complete, 3 of 5 phone lookups
complete.” Share partial rows early if the user asks for them.

## Getting a direct job result

- If the client tracks an MCP task, wait for its result.
- For multiple standalone `STARTED` responses, use `get_enrichment_jobs` if
  available. Send up to 100 `{ jobId, kind }` entries in `jobs`; email and
  phone jobs can be checked together. Use `PERSON_EMAIL_ASYNC` for email and
  `PERSON_PHONE_ASYNC` for phone. Keep completed results and recheck only
  entries with `IN_PROGRESS` or `LOOKUP_ERROR` after their `retryAfterMs`.
- For one standalone job, or if bulk get is unavailable, use
  `get_enrichment_job` with its `jobId` and `kind`. On `IN_PROGRESS`, wait
  at least `retryAfterMs` before checking it again. For either tool,
  `SUCCESS` and `FAILURE` end the lookup.

Leave the provider unset for a direct job and describe the desired outcome
in an agent brief. Naming a provider replaces the workspace waterfall.

## Identifying entities

Give every identity field you have per entity. Unify uses all of them and fills
in missing identity fields itself.

- Person: LinkedIn URL/slug, first + last name + company domain, email. Contact
  enrichment needs a LinkedIn URL or all three of first name, last name, and
  company domain (phone lookups also accept an email); rows without one are
  skipped. Use public
  `linkedin.com/in/` URLs, not Sales Navigator links.
- Company: domain (best) or LinkedIn URL.

## What to ask for

Name each field you want. A vague company request ("enrich", "what do we know
about", "snapshot") returns standard firmographics only, and a "tell me
everything" request gets a first pass plus a question about what to go deeper
on.

- **Work emails**: found via a managed multi-provider waterfall. When outreach
  is the goal, ask for validation: only `valid` (and cautiously `catch-all`)
  emails are safe to send to. Asking for "verified emails" validates and
  annotates; it keeps every found email and records the status in a separate
  column. Say "leave non-valid emails blank" if you want only sendable
  addresses in the email column.
- **Personal emails**: not part of the managed waterfall. The agent looks them
  up through specific providers only when the brief explicitly asks for
  personal email.
- **Phone numbers**: a separate phone waterfall. Numbers are labeled mobile or
  direct dial only when the source says so. Hit rates are lower than for email;
  set expectations with the user.
- **Person profile data**: title, location, headline, work history, and
  education come free from Universal Data first. A live LinkedIn refresh is
  paid and runs only when the brief asks for current or live data.
- **Company data**: firmographics, a company's job postings, and the
  technologies mentioned in those postings come free from Universal Data first.
  Funding rounds, deeper hiring data, web-detected and backend technographics,
  news, ad activity, and web traffic come from paid vendors.
- **Employment validation**: "confirm these contacts still work at these
  companies" (checks current employer and can refresh stale LinkedIn data).

## Cost control

Contact enrichment bills per field found; misses are free. Other vendor data
bills per record or per call depending on the source. For bulk enrichment, limit
scope: "enrich at most N rows", "email only, skip phones", or "free sources
only, mark the gaps". "Prefer cheaper providers" lowers the cost of each lookup
at some loss of coverage; it does not cap the total.

When the brief asks for the enrichment, the agent runs it across the agreed
scope without asking again. It pauses with a clarification question for paid
enrichment the brief didn't ask for, for cost or scope well beyond what was
agreed, and before writing the results to CRM or Unify records. Answer or relay
it (see `agent-runs`). Say in the brief if the results should be saved to
records.

## Patterns

- **Enrich-then-engage**: enrich and validate emails *before* an outreach
  brief. If prospect context is thin, the outreach agent researches first and
  may pause once to offer paid enrichment; if that is declined, it writes
  generic copy from known facts and notes the gap.
- **Scout before scale**: for large batches of paid vendor or research columns,
  enrich a few rows first, review the results with the user, then run the
  remainder. For email and phone a scout is optional, since misses are free;
  use one only to check the hit rate.
- When an agent run returns a DataTable, page with `load_datatable`. If its
  `metadata.hasActiveJob` is true, enrichment is still filling cells. Load it
  again before reporting empty cells as misses.
