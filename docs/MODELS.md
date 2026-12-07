# Model reference: OpenAI and Claude

The models tested to work with this Action, and a side-by-side of what each provider offers, as
of **2026-12-06** (compatibility tested on **2026-12-07**). It exists so you can compare options
when choosing `openai_model` or `anthropic_model` without opening a dozen provider pages. For
recommendations by cost and use case, see
[Choosing a model](index.md#choosing-a-model).

## ⚠️ Important disclaimer: read this first

> **This page is provided for convenience only. Do not rely on it for pricing, budgeting, or
> purchasing decisions.**
>
> - **The figures may be wrong for you.** They were gathered on the dates above from provider
>   documentation, including pages viewed from a **personal account**, and may not reflect the
>   prices, limits, or model availability that apply to **your** account, tier, region, or
>   contract.
> - **Your costs may differ.** Real cost depends on your usage tier, data-residency or regional
>   surcharges, batch, flex, or fast processing, promotional or negotiated rates, taxes, and
>   how many tokens your pull requests actually use.
> - **It goes out of date.** Providers change prices, add models, and retire them, often with
>   little notice. Nothing here is updated automatically.
> - **It is not a quote, a guarantee, or an endorsement.** The providers' own pages are the only
>   authoritative source (see [Sources](#sources)). Always check them before you rely on a number.
> - **Compatibility is a snapshot, not a promise.** The models under
>   [Compatible models](#compatible-models) worked on 2026-12-07. Providers can change a model's
>   behavior or retire it later, and models not on that list aren't guaranteed to work.
>
> This project is not affiliated with OpenAI or Anthropic. Product and model names belong to
> their owners.

All prices are US dollars per **million tokens** (MTok), for the standard tier, "input / output"
unless stated. Context, output, and cutoff figures are as the providers state them.

## Compatible models

Each model below was run through this Action's own requests on 2026-12-07: the structured
request (title, labels and breaking-change detection on) and the plain-text request, on a real
13-file, 110-line pull request at the default settings. Every one returned a complete
description both ways, without falling back to plain text and without running out of
`max_tokens`. The test cost column is what that structured request cost.

### OpenAI

| Model | Price / MTok (in / out) | Test cost | Notes |
| --- | --- | --- | --- |
| [`gpt-6.2-astra`](https://developers.openai.com/api/docs/models/gpt-6.2-astra) | $8 / $40 | $0.067 | Highest-quality OpenAI option |
| [`gpt-6.2-sol`](https://developers.openai.com/api/docs/models/gpt-6.2-sol) | $2 / $10 | $0.016 | OpenAI's suggested replacement for `gpt-5`, `o3` and `gpt-5.1` |
| [`gpt-6.1-sol`](https://developers.openai.com/api/docs/models/gpt-6.1-sol) | $2 / $10 | $0.019 |  |
| [`gpt-6.1-terra`](https://developers.openai.com/api/docs/models/gpt-6.1-terra) | $1 / $5 | $0.009 | **Default** |
| [`gpt-6-sol`](https://developers.openai.com/api/docs/models/gpt-6-sol) | $2 / $10 | $0.019 |  |
| [`gpt-6-astra`](https://developers.openai.com/api/docs/models/gpt-6-astra) | $10 / $50 | $0.091 | Costs more than `gpt-6.2-astra` |
| [`gpt-6-luna`](https://developers.openai.com/api/docs/models/gpt-6-luna) | $0.10 / $0.50 | $0.001 | Lowest cost |
| [`gpt-5.6-sol`](https://developers.openai.com/api/docs/models/gpt-5.6-sol) | $5 / $30 | $0.051 |  |
| [`gpt-5.6-terra`](https://developers.openai.com/api/docs/models/gpt-5.6-terra) | $2 / $12 | $0.018 |  |
| [`gpt-5.6-luna`](https://developers.openai.com/api/docs/models/gpt-5.6-luna) | $0.20 / $1.20 | $0.002 |  |
| [`gpt-5.5`](https://developers.openai.com/api/docs/models/gpt-5.5) | $5 / $30 | $0.051 |  |
| [`gpt-5.4`](https://developers.openai.com/api/docs/models/gpt-5.4) | $2.50 / $15 | $0.022 |  |
| [`gpt-5.4-mini`](https://developers.openai.com/api/docs/models/gpt-5.4-mini) | $0.75 / $4.50 | $0.007 |  |
| [`gpt-5.2`](https://developers.openai.com/api/docs/models/gpt-5.2) | $1.75 / $14 | $0.017 |  |
| [`gpt-4.1-mini`](https://developers.openai.com/api/docs/models/gpt-4.1-mini) | $0.40 / $1.60 | $0.003 | Not a reasoning model, so `temperature` applies. Its dated snapshots retire Jan 14, 2027 |
| [`gpt-4o-mini`](https://developers.openai.com/api/docs/models/gpt-4o-mini) | $0.15 / $0.60 | $0.001 | Not a reasoning model, so `temperature` applies. Its dated snapshots retire Jan 14, 2027 |

### Claude

| Model | Price / MTok (in / out) | Test cost | Notes |
| --- | --- | --- | --- |
| [`claude-fable-5-2`](https://platform.claude.com/docs/en/models/fable-5-2/overview) | $8 / $40 | $0.157 | Needs 30-day data retention; zero-data-retention organizations are refused |
| [`claude-opus-5-5`](https://platform.claude.com/docs/en/models/opus-5-5/overview) | $4 / $20 | $0.068 | Highest-quality option for most work |
| [`claude-sonnet-5-5`](https://platform.claude.com/docs/en/models/sonnet-5-5/overview) | $2 / $10 | $0.037 |  |
| [`claude-haiku-5-5`](https://platform.claude.com/docs/en/models/haiku-5-5/overview) | $0.10 / $0.50 | $0.002 | **Default**, and the lowest cost. $0.50 / $2.50 for prompts over 100K tokens |
| [`claude-haiku-4-5-20251001`](https://platform.claude.com/docs/en/models/haiku-4-5/overview) | $1 / $5 | $0.009 | The default before 2026-12-07. The only one here that doesn't think by default |
| [`claude-opus-5`](https://platform.claude.com/docs/en/models/opus-5/overview) | $5 / $25 | $0.084 |  |
| [`claude-sonnet-5`](https://platform.claude.com/docs/en/models/sonnet-5/overview) | $2 / $10 | $0.032 |  |
| [`claude-opus-4-8`](https://platform.claude.com/docs/en/models/opus-4-8/overview) | $5 / $25 | $0.064 |  |
| [`claude-sonnet-4-6`](https://platform.claude.com/docs/en/models/sonnet-4-6/overview) | $3 / $15 | $0.032 |  |

### What "compatible" needs, and what wasn't tested

- **OpenAI:** a model that takes Chat Completions requests. Structured Outputs (JSON schema) is
  needed for titles, labels, breaking-change detection and `smart` mode; without it the Action
  falls back to a plain-text description. Every model above supports both.
- **Claude:** the direct Claude API only. Amazon Bedrock, Google Cloud and Microsoft Foundry
  aren't supported.
- **Thinking models need headroom.** Every model above except `gpt-4.1-mini`, `gpt-4o-mini` and
  Claude Haiku 4.5 thinks before answering, and that counts against `max_tokens`. The default of
  6000 was enough for all of them; the most any test call used was 2,584 tokens, by the Claude
  default, Haiku 5.5.
- **Not tested:** OpenAI's `-pro` models (`gpt-5.5-pro`, `gpt-5.4-pro`, `gpt-5.2-pro`), because
  of their price; Azure OpenAI deployments, which work if the deployment supports Chat
  Completions; and models OpenAI is retiring (`gpt-5.1`, `gpt-5.4-nano`, `gpt-5.3-codex`).
- **No longer usable:** `gpt-5`, `gpt-5-mini`, `gpt-5-nano`, `gpt-5-pro`, `o3` and `o3-pro` shut
  down on Dec 11, 2026, and Claude Sonnet 4.5 retired on Nov 30, 2026. See
  [Retirement dates](#retirement-dates).

## OpenAI

### How it compares

| Model | Context | Max input | Max output | Price / MTok (in / out) | Thinking | Default effort | Knowledge cutoff |
| --- | --- | --- | --- | --- | --- | --- | --- |
| GPT-6.2 Astra | 1.05M | 922K | 128K | $8 / $40 | Reasoning; effort `none` rejected | Not stated on the model page | May 18, 2026 |
| GPT-6.2 Sol | 1.05M | 922K | 128K | $2 / $10 | Reasoning; effort `none` rejected | Not stated on the model page | Jun 1, 2026 |
| GPT-6.1 Terra (the Action's default) | 1.05M | 922K | 128K | $1 / $5 | Reasoning; effort `none` to `max` | `medium` | Jun 1, 2026 |
| GPT-6 Luna | 1.05M | 922K | 128K | $0.10 / $0.50 | Reasoning; effort `none` to `max` | `medium` | May 18, 2026 |
| GPT-6 Astra | 1.05M | 922K | 128K | $10 / $50 | Reasoning; effort `low` to `max` (no `none`) | Not stated on the model page | Apr 30, 2026 |
| GPT-5.6 Sol | 1.05M | 922K | 128K | $5 / $30 | Reasoning; effort `none` to `max` | `medium` | Feb 16, 2026 |
| GPT-5.6 Terra | 1.05M | 922K | 128K | $2 / $12 | Reasoning; effort `none` to `max` | `medium` | Feb 16, 2026 |
| GPT-5.6 Luna | 1.05M | 922K | 128K | $0.20 / $1.20 | Reasoning; effort `none` to `max` | `medium` | Feb 16, 2026 |

The OpenAI pages used here give no latency rating. OpenAI offers Fast mode instead (2x the price).
All of these take text and images in and give text out, and all list Chat Completions and
Structured Outputs as supported, which is what this Action uses. The GPT-5.6 spec columns were
carried over from the 2026-09-20 snapshot; only their prices were rechecked.

### Model IDs, pricing detail and availability

| Model | Model ID | Cached input | Cache write | Batch / Flex (50% off) | Released | Retirement |
| --- | --- | --- | --- | --- | --- | --- |
| GPT-6.2 Astra | `gpt-6.2-astra` | $0.40 | $10 | $4 / $20 | Not stated | None announced |
| GPT-6.2 Sol | `gpt-6.2-sol` | $0.10 | $2.50 | $1 / $5 | Not stated | None announced |
| GPT-6.1 Terra | `gpt-6.1-terra` | $0.05 | $1.25 | $0.50 / $2.50 | Not stated | None announced |
| GPT-6 Luna | `gpt-6-luna` | $0.01 | $0.125 | $0.05 / $0.25 | Not stated | None announced |
| GPT-6 Astra | `gpt-6-astra` | $1 | $12.50 | $5 / $25 | Sep 3, 2026 | None announced |
| GPT-5.6 Sol | `gpt-5.6-sol` (alias `gpt-5.6`) | $0.50 | Not rechecked | $2.50 / $15 | Jul 9, 2026 | None announced |
| GPT-5.6 Terra | `gpt-5.6-terra` | $0.20 | $2.50 | $1 / $6 | Jul 9, 2026 | None announced |
| GPT-5.6 Luna | `gpt-5.6-luna` | $0.02 | $0.25 | $0.10 / $0.60 | Jul 9, 2026 | None announced |

- Prompts over 272K input tokens are priced at 2x input and cache rates and 1.5x output for the
  whole request.
- Cache write prices are for 30-minute retention; 12-hour retention costs twice as much.
- Regional processing (data residency) endpoints carry a 10% uplift for eligible models released
  on or after March 5, 2026.
- The pricing page also lists `gpt-6.1-sol` and `gpt-6-sol` (both $2 / $10). They're left out
  of the tables because their model pages weren't checked.
- OpenAI's model pages don't say whether these models accept a custom `temperature`. The Action
  treats every `gpt-5*` and `gpt-6*` model as a reasoning model, so it never sends `temperature`
  to them and uses `max_completion_tokens`.
- `gpt-6-luna` supports function calling on Chat Completions only with `reasoning_effort: none`.
  This Action doesn't use function calling, so that limit doesn't apply here.

## Claude (Anthropic)

### How it compares

| Model | Context | Max output | Price / MTok (in / out) | Latency | Thinking | Default effort | Knowledge cutoff |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Claude Fable 5.2 | 1M | 128K | $8 / $40 | Moderate | Adaptive (always on) | `high` | Jun 2026 |
| Claude Opus 5.5 | 1M | 128K | $4 / $20 | Moderate | Adaptive (always on) | `medium` | Jun 2026 |
| Claude Sonnet 5.5 | 1M | 128K | $2 / $10 | Fast | Adaptive | `high` | Jun 2026 |
| Claude Haiku 5.5 (the Action's default) | 1M | 128K | $0.10 / $0.50 (prompts up to 100K tokens) | Fastest | Adaptive | `medium` | Jun 2026 |
| Claude Haiku 4.5 | 200K | 64K | $1 / $5 | Not stated | Extended (off unless requested) | Not supported | Feb 2025 |

All of these take text and images in and give text out. Haiku 4.5 is no longer in Anthropic's
"latest models" comparison, so it has no latency rating there. Its knowledge cutoff was carried
over from the 2026-09-20 snapshot.

### Model IDs, pricing detail and availability

| Model | Model ID (Claude API) | Cache write (5 min / 1 hour) | Cache read | Batch (in / out) | Retirement |
| --- | --- | --- | --- | --- | --- |
| Claude Fable 5.2 | `claude-fable-5-2` | $10 / $16 | $0.20 | $4 / $20 | Not sooner than Nov 9, 2027 |
| Claude Opus 5.5 | `claude-opus-5-5` | $5 / $8 | $0.20 | $2 / $10 | Not sooner than Sep 22, 2027 |
| Claude Sonnet 5.5 | `claude-sonnet-5-5` | $2.50 / $4 | $0.10 | $1 / $5 | Not sooner than Sep 28, 2027 |
| Claude Haiku 5.5 | `claude-haiku-5-5` | $0.125 / $0.20 | $0.01 | $0.05 / $0.25 | Not sooner than Oct 7, 2027 |
| Claude Haiku 4.5 | `claude-haiku-4-5-20251001` (alias `claude-haiku-4-5`) | $1.25 / $2 | $0.10 | $0.50 / $2.50 | Not sooner than Oct 15, 2026 (no retirement announced) |

- Claude Haiku 5.5 is priced by prompt length: a prompt over 100K tokens pays $0.50 / $2.50, with
  cache writes, cache reads and batch prices scaled to match. With this Action's default
  `max_diff_tokens` of 6000, a run stays well under that threshold.
- The 5.5 models and Fable 5.2 use a newer tokenizer that counts the same text as about 30% more
  tokens than Haiku 4.5 does.
- Anthropic's pages give no release dates for these models.
- Also still available: Claude Opus 5 (`claude-opus-5`, $5 / $25) and Claude Sonnet 5
  (`claude-sonnet-5`, $2 / $10). Claude Sonnet 4.5 was retired on Nov 30, 2026, and Claude
  Opus 4.5 retires on Jan 22, 2027.
- Haiku 4.5's other platform IDs: Amazon Bedrock `anthropic.claude-haiku-4-5`, Google Cloud
  `claude-haiku-4-5@20251001`, Microsoft Foundry `claude-haiku-4-5`. This Action uses the direct
  Claude API only.
- Every model here except Haiku 4.5 thinks by default, and that counts against `max_tokens`.
  Opus 5.5 and Fable 5.2 can't turn thinking off. See
  [Choosing a provider](CONFIGURATION.md#choosing-a-provider).

## Retirement dates

These come from the same sources and carry the same disclaimer.

- **`gpt-6.1-terra`** (the default): no retirement announced.
- **`gpt-5-mini`** (the default before 2026-12-06): OpenAI shuts it down on **Dec 11, 2026**,
  along with `gpt-5`, `gpt-5-nano`, `gpt-5-pro`, `o3` and `o3-pro` and their dated snapshots.
  OpenAI's suggested replacements are `gpt-6.1-terra` for `gpt-5-mini`, `gpt-6-luna` for
  `gpt-5-nano`, and `gpt-6.2-sol` for the rest. If your workflow sets `openai_model` to one of
  these, change it before that date.
- **`gpt-5.1`, `gpt-5.4-nano` and `gpt-5.3-codex`:** shutting down on **Apr 1, 2027**
  (`gpt-6.2-sol`, or `gpt-6-luna` for `gpt-5.4-nano`).
- **`gpt-4o` and `gpt-4o-mini` snapshots, and the `gpt-4.1` / `gpt-4.1-mini` snapshots:**
  shutting down on **Jan 14, 2027**, with `gpt-6-luna` as the replacement.
- **`claude-haiku-5-5`** (the Claude default): not sooner than Oct 7, 2027.
- **`claude-haiku-4-5-20251001`** (the Claude default before 2026-12-07): still **Active**. Its
  listed retirement date, "not sooner than Oct 15, 2026", is a floor that has now passed, but no
  retirement has been announced. Anthropic gives at least 60 days' notice before retiring a model.
  If your workflow sets `anthropic_model` to it, `claude-haiku-5-5` is the newer replacement.

If a default is retired, set `openai_model` or `anthropic_model` explicitly.

## Sources

- OpenAI (2026-12-06): the [pricing](https://developers.openai.com/api/docs/pricing) and
  [deprecations](https://developers.openai.com/api/docs/deprecations) pages, and the individual
  model pages for `gpt-6.2-astra`, `gpt-6.2-sol`, `gpt-6.1-terra`, `gpt-6-luna` and
  `gpt-6-astra`. The GPT-5.6 spec columns come from those models' pages as of 2026-09-20.
- Anthropic (2026-12-06): the [models overview](https://platform.claude.com/docs/en/models/overview),
  [pricing](https://platform.claude.com/docs/en/about-claude/pricing) and
  [model deprecations](https://platform.claude.com/docs/en/about-claude/model-deprecations) pages.
  Haiku 4.5's knowledge cutoff comes from its model page as of 2026-09-20.

**Reminder: check the provider's own pages before relying on any figure above.**
