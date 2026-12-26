# AI Newsletter Agent | Source-to-Draft Automation

A two-stage AI-assisted newsletter workflow that turns RSS articles into a structured research queue and creates reviewable drafts in Google Docs.

## Problem

Recurring newsletter creation requires finding relevant articles, reading them, selecting what is useful, writing drafts and organizing outputs. Manual work repeats across each issue.

## Build walkthrough

**[How To Make AI Agents Write Blogs IN YOUR SLEEP (Copy This!)](https://www.youtube.com/watch?v=PHGSouFfDi8)** (2025-03-23)

Despite the video title mentioning blogs, the transcript explicitly demonstrates the two-automation newsletter system: RSS articles are collected into Airtable, then specialized model assistants generate bullet points, key takeaways, TL;DR, a title and an image-generation prompt before compiling a Google Docs draft.

### Video chapters

- [01:03 — Set up RSS sources](https://www.youtube.com/watch?v=PHGSouFfDi8&t=63s)
- [03:54 — Scrape and parse article text](https://www.youtube.com/watch?v=PHGSouFfDi8&t=234s)
- [07:31 — Build the Airtable queue](https://www.youtube.com/watch?v=PHGSouFfDi8&t=451s)
- [20:09 — Generate article bullet points](https://www.youtube.com/watch?v=PHGSouFfDi8&t=1209s)
- [22:31 — Create takeaway and summary stages](https://www.youtube.com/watch?v=PHGSouFfDi8&t=1351s)
- [27:36 — Compile a newsletter in Google Docs](https://www.youtube.com/watch?v=PHGSouFfDi8&t=1656s)

## Architecture

**Stack:** Make.com, RSS, HTTP, OpenAI, Airtable, Google Docs

```mermaid

flowchart LR
    R[RSS feed] --> E[Fetch and extract article text]
    E --> X[AI processing and selection]
    X --> A[(Airtable research queue)]
    A --> W[Summary, takeaway, title and image prompt stages]
    W --> G[Google Docs draft]
    W --> O[(Airtable output record)]

```

## Design choices

- Split research collection from drafting, so a queue of source records can be reviewed and reused.

- Use specialized model-assisted writing stages for content transformation.

- Create a document rather than automatically sending a newsletter, preserving an editorial review step.

### Implementation details from the walkthrough

- Use specialized, small-narrowly-defined content generation tasks, then compile their outputs into one editorial draft.
- The demonstrated image stage produces an image-generation prompt, not automatically generated finished artwork.

## Repository contents and reproduction

- `workflow-templates/` contains redacted historical workflow exports with the original module topology preserved; private mappings, credentials and long prompt values have been stripped or replaced.
- `workflow-specs/` contains machine-readable module and connection inventory.
- The templates are **not guaranteed to import or run without reconfiguration**; use the exact build video to restore the necessary settings and test before connecting live services.

### Reproduction steps

1. Recreate or configure the two Make.com blueprint structures into your own workspace.

2. Connect a test RSS feed, Airtable and Google Docs account, and configure model assistants with your own prompts.

3. Generate one draft and inspect it against the input articles.

## Suggested verification cases

These are recommended tests for the sanitized demo, not historical measured evaluation results.

- Check source faithfulness, duplicate article handling and missing text.

- Review drafts for factual errors and tone before distribution.

- Verify that reruns do not make duplicate docs or output records.

## Status

Historical Digital Peak Strategy tutorial resources. The public copy separates demonstration logic from account credentials and private source materials. No quantified production outcomes or deployment scale are claimed for this individual demo. Public materials are redacted demonstration references; the full archived resource is retained privately.
