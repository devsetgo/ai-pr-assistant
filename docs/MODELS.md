# Model reference: OpenAI and Claude

A side-by-side of the models you can point this Action at. The OpenAI section is as of
**2026-12-06** and the Claude section as of **2026-09-20**. It exists so
you can compare options when choosing `openai_model` or `anthropic_model` without opening a
dozen provider pages.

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
> - **Being listed here does not mean the Action supports a model.** The Action's defaults are
>   `gpt-6.1-terra` and `claude-haiku-4-5-20251001`; other models are not guaranteed to work.
>
> This project is not affiliated with OpenAI or Anthropic. Product and model names belong to
> their owners.

All prices are US dollars per **million tokens** (MTok), for the standard tier, "input / output"
unless stated. Context, output, and cutoff figures are as the providers state them.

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
| Claude Fable 5.1 | 1M | 128K | $10 / $50 | Slower | Adaptive (always on) | `high` | Jun 2026 |
| Claude Opus 5 | 1M | 128K | $5 / $25 | Moderate | Adaptive | `high` | May 2026 |
| Claude Sonnet 5 | 1M | 128K | $2 / $10 | Fast | Adaptive | `high` | Jan 2026 |
| Claude Haiku 4.5 (the Action's default) | 200K | 64K | $1 / $5 | Fastest | Extended | Not supported | Feb 2025 |

All of these take text and images in and give text out. Only the comparison row was captured for
Claude Fable 5.1, so it has no detail row below.

### Model IDs, pricing detail and availability

| Model | Model ID (Claude API) | Cache write (5 min / 1 hour) | Cache read | Batch | Released | Retirement |
| --- | --- | --- | --- | --- | --- | --- |
| Claude Opus 5 | `claude-opus-5` | $6.25 / $10 | $0.50 | 50% off input and output | Jul 24, 2026 | Not sooner than Jul 24, 2027 |
| Claude Sonnet 5 | `claude-sonnet-5` | $2.50 / $4 | $0.20 | 50% off input and output | Jun 30, 2026 | Not sooner than Jun 30, 2027 |
| Claude Haiku 4.5 | `claude-haiku-4-5-20251001` (alias `claude-haiku-4-5`) | $1.25 / $2 | $0.10 | 50% off input and output | Oct 15, 2025 | Not sooner than Oct 15, 2026 |

- Sonnet 5 and Opus 5 list a larger maximum output for the Batch API (300K tokens, beta).
- Haiku 4.5's other platform IDs: Amazon Bedrock `anthropic.claude-haiku-4-5`, Google Cloud
  `claude-haiku-4-5@20251001`, Microsoft Foundry `claude-haiku-4-5`. This Action uses the direct
  Claude API only.
- Haiku 4.5 lists a reliable knowledge cutoff of Feb 2025 and a training-data cutoff of Jul 2025;
  Sonnet 5 lists Jan 2026 for both, and Opus 5 lists May 2026 for both.
- Sonnet 5 and Opus 5 think by default, and that counts against `max_tokens`. See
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
- **`claude-haiku-4-5-20251001`:** Anthropic lists its retirement as **not sooner than Oct 15,
  2026**. That is a floor, not a scheduled shutdown date.

If a default is retired, set `openai_model` or `anthropic_model` explicitly.

## Sources

- OpenAI (2026-12-06): the [pricing](https://developers.openai.com/api/docs/pricing) and
  [deprecations](https://developers.openai.com/api/docs/deprecations) pages, and the individual
  model pages for `gpt-6.2-astra`, `gpt-6.2-sol`, `gpt-6.1-terra`, `gpt-6-luna` and
  `gpt-6-astra`. The GPT-5.6 spec columns come from those models' pages as of 2026-09-20.
- Anthropic (2026-09-20): the [Claude models overview](https://platform.claude.com/docs/en/models/overview)
  and the individual model pages for Haiku 4.5, Sonnet 5 and Opus 5, transcribed from
  screenshots taken from a personal account.

**Reminder: check the provider's own pages before relying on any figure above.**
