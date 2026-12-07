<!-- Generated from README.md by scripts/sync_docs_index.py. Edit README.md, not this file. -->

# `devsetgo/ai-pr-assistant` GitHub Action

[![Tests](badges/tests-badge.svg)](https://github.com/devsetgo/ai-pr-assistant/actions/workflows/test.yml)
[![Test coverage](badges/coverage-badge.svg)](https://github.com/devsetgo/ai-pr-assistant/actions/workflows/test.yml)
[![Quality gate status](https://sonarcloud.io/api/project_badges/measure?project=devsetgo_ai-pr-assistant&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=devsetgo_ai-pr-assistant)
[![Coverage](https://sonarcloud.io/api/project_badges/measure?project=devsetgo_ai-pr-assistant&metric=coverage)](https://sonarcloud.io/summary/new_code?id=devsetgo_ai-pr-assistant)
[![Security Rating](https://sonarcloud.io/api/project_badges/measure?project=devsetgo_ai-pr-assistant&metric=security_rating)](https://sonarcloud.io/summary/new_code?id=devsetgo_ai-pr-assistant)
[![Reliability Rating](https://sonarcloud.io/api/project_badges/measure?project=devsetgo_ai-pr-assistant&metric=reliability_rating)](https://sonarcloud.io/summary/new_code?id=devsetgo_ai-pr-assistant)
[![Maintainability Rating](https://sonarcloud.io/api/project_badges/measure?project=devsetgo_ai-pr-assistant&metric=sqale_rating)](https://sonarcloud.io/summary/new_code?id=devsetgo_ai-pr-assistant)
[![Technical Debt](https://sonarcloud.io/api/project_badges/measure?project=devsetgo_ai-pr-assistant&metric=sqale_index)](https://sonarcloud.io/summary/new_code?id=devsetgo_ai-pr-assistant)

Autofill the description (and optionally the title and labels) of your pull requests with the power of OpenAI or Claude!

Inspired by the excellent work of [`platisd/openai-pr-description`](https://github.com/platisd/openai-pr-description)
by Dimitris Platis, this project has since gone in its own direction —
substantially updated for current OpenAI models (including the `gpt-6`
family) and extended with optional title generation, auto-labeling and
breaking-change detection. See the [migration guide](MIGRATING.md) for
its history and how it differs from upstream.

![openai-pr-description-screenshot](media/repo-1.png)

## What does it do?

`ai-pr-assistant` is a GitHub Action that looks at the title as well as the contents
of your pull request and uses the [OpenAI API](https://openai.com/blog/openai-api) (or Claude, via the
[Anthropic API](https://platform.claude.com/docs/en/api/overview)) to automatically
fill up the description of your pull request. Just like ChatGPT would! 🎉<br>
The Action tries to focus on **why** the changes are needed rather on **what** they are,
like any proper pull request description should.

By default it only runs when a PR description is not already provided, so it
will never accidentally overwrite an existing one unless you opt in via
`overwrite_description`: `always` regenerates it, and `smart` has the model keep a
good description, extend it for changes it missed, or replace it if it's generic.
Titles and labels have the same three modes. You can also restrict it to only run for specific
PR authors, e.g. the repository's maintainers.

Optionally, it can also:
- propose (or apply) an improved **pull request title**
- **auto-label** the pull request from a configurable taxonomy
- flag likely **breaking changes** with a note in the description and a `breaking-change` label

All of these are opt-in and default to off, so a minimal workflow keeps the
plain-description behavior described above. Generated descriptions end with a small
`Created using devsetgo/ai-pr-assistant with <model>` footer; set `attribution: false`
to omit it. See
the [configuration reference](CONFIGURATION.md) for every input and how these
features interact.

Keep in mind the OpenAI and Anthropic APIs are not free to use. That being said, so far OpenAI has been rather cheap,
i.e. around ~$0.10 for 15-20 pull requests.

## Quickstart

1. Get an API key: create an account with OpenAI, set up a payment method and get your [OpenAI API key]
   — or do the same with Anthropic to get an [Anthropic API key] for Claude. The
   [setup guide](SETUP.md#get-an-api-key) has step-by-step instructions for both.
2. Add the key as a [secret] in your repository's settings, named `OPENAI_API_KEY` or `ANTHROPIC_API_KEY`.
3. Create a workflow YAML file, e.g. `.github/workflows/ai-pr-assistant.yml`:

```yaml
name: Autofill PR description

on: pull_request

jobs:
  ai-pr-assistant:
    runs-on: ubuntu-latest

    steps:
      - uses: devsetgo/ai-pr-assistant@main
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          openai_api_key: ${{ secrets.OPENAI_API_KEY }}
          openai_model: gpt-6.1-terra
          max_tokens: '6000'
          max_diff_tokens: '6000'
```

That's it — every new pull request without a description will get one.

To use Claude instead of OpenAI, set `provider: anthropic` and pass an Anthropic key
(the model defaults to `claude-haiku-5-5`; pick another with `anthropic_model`):

```yaml
      - uses: devsetgo/ai-pr-assistant@main
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          provider: anthropic
          anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
```

## Choosing a model

Pick by how much each run may cost and how much your pull requests ask of the model. Set
`openai_model` or `anthropic_model` to use one of these instead of the default.

| Use case | OpenAI | Claude |
| --- | --- | --- |
| **Lowest cost:** high volume, routine pull requests | [`gpt-6-luna`](https://developers.openai.com/api/docs/models/gpt-6-luna)<br>$0.10 / $0.50, about $0.001 a run | [`claude-haiku-5-5`](https://platform.claude.com/docs/en/models/haiku-5-5/overview)<br>$0.10 / $0.50, about $0.002 a run |
| **Default:** what you get with no model set | [`gpt-6.1-terra`](https://developers.openai.com/api/docs/models/gpt-6.1-terra)<br>$1 / $5, about $0.009 a run | [`claude-haiku-5-5`](https://platform.claude.com/docs/en/models/haiku-5-5/overview)<br>same as the lowest-cost row |
| **Large or complex pull requests** | [`gpt-6.2-sol`](https://developers.openai.com/api/docs/models/gpt-6.2-sol)<br>$2 / $10, about $0.02 a run | [`claude-sonnet-5-5`](https://platform.claude.com/docs/en/models/sonnet-5-5/overview)<br>$2 / $10, about $0.04 a run |
| **Highest quality** | [`gpt-6.2-astra`](https://developers.openai.com/api/docs/models/gpt-6.2-astra)<br>$8 / $40, about $0.07 a run | [`claude-opus-5-5`](https://platform.claude.com/docs/en/models/opus-5-5/overview)<br>$4 / $20, about $0.07 a run |

- **Prices** are US dollars per million tokens, input / output, from the providers' pricing
  pages on 2026-12-07. Providers change them; check before relying on a figure.
- **"A run"** is one request with title, labels and breaking-change detection turned on, for a
  13-file, 110-line pull request at the default settings, measured on 2026-12-07. Bigger pull
  requests cost more, up to the `max_diff_tokens` limit.
- **For most repositories the lowest-cost row is enough.** On Claude that's already the default:
  in testing, `claude-haiku-5-5` wrote descriptions as good as or better than
  `claude-haiku-4-5-20251001`, the default before 2026-12-07, at about a sixth of the cost.
- **Every model in the [compatible models list](MODELS.md#compatible-models) works**,
  including older and in-between ones not shown here.

## Documentation

- [**GitHub Pages site**](https://devsetgo.github.io/ai-pr-assistant/) — published docs built with Zensical
- [**Setup guide**](SETUP.md) — a full-capability example workflow and a step-by-step walkthrough
- [**Configuration reference**](CONFIGURATION.md) — every input, defaults,
  classic vs. structured mode, and required permissions
- [**Model reference**](MODELS.md) — the models tested to work with this Action, and OpenAI and
  Claude models side by side (convenience only, with a disclaimer: check the providers for real pricing)
- [**Changelog**](CHANGELOG.md)
- [**Troubleshooting**](TROUBLESHOOTING.md) — the `403` error, missing
  labels, and other common issues
- [**History & migrating from `platisd/openai-pr-description`**](MIGRATING.md)
- [**Action metadata (`action.yml`)**](https://github.com/devsetgo/ai-pr-assistant/blob/main/action.yml)

## Demo

These examples show the kind of developer tooling and product surfaces this project is designed to complement.

### [BumpCalver](https://github.com/devsetgo/bumpcalver)

BumpCalver is my calendar-versioning library for Python that helps manage versions while also maintaining a changelog. It keeps versioning and release notes aligned, making release management more predictable and easier to automate.

![BumpCalver dashboard screenshot](media/bumpcalver-1.png)

### [pydantic-schemaforms](https://github.com/devsetgo/pydantic-schemaforms)

`pydantic-schemaforms` is a modern Python library that generates dynamic HTML forms from Pydantic 2.x+ models. It is designed for server-rendered apps: you define a model and optional UI hints, and get back ready-to-embed HTML with validation and framework styling.

![pydantic-schemaforms screenshot](media/pydantic-schemaform-1.png)

## License

MIT — see [LICENSE](https://github.com/devsetgo/ai-pr-assistant/blob/main/LICENSE). This project retains the original upstream
copyright notice as required by the license, alongside a copyright line for
its own modifications.

[OpenAI API key]: https://help.openai.com/en/articles/4936850-where-do-i-find-my-secret-api-key
[Anthropic API key]: https://platform.claude.com/settings/keys
[secret]: https://docs.github.com/en/actions/security-guides/encrypted-secrets
