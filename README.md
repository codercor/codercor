# Mustafa Çor

**Data & AI Engineer at Siemens** · [Portfolio](https://codercor.com) · [LinkedIn](https://www.linkedin.com/in/codercor/)

At Siemens, I build supply chain data products with Snowflake, dbt and SAP IBP. I also build tools that help engineers review model dependencies and AI-drafted documentation changes.

My open-source projects explore how to test AI outputs and decide when a person needs to review them.

## Selected projects

### [pruf](https://github.com/codercor/pruf) · Rust

A model can return perfectly valid JSON and still mark an outage as a routine ticket. I built pruf to test both the response format and the decision. It runs a subset of Promptfoo YAML against OpenAI, Anthropic or Ollama and produces JUnit results for CI and a standalone HTML report for reviewers.

[Download a release](https://github.com/codercor/pruf/releases/latest) · [Try the Ollama example](https://github.com/codercor/pruf/tree/main/examples/quickstart) · [See the benchmark](https://github.com/codercor/pruf#benchmark)

### [DiffToRule](https://github.com/codercor/difftorule) · TypeScript

Which rule explains a spreadsheet edit? In one example, two rules matched all 59 training days and all 31 days in March. Over the next 275 days, one made 14 mistakes. DiffToRule finds a row where the rules disagree so an analyst can choose between them before exporting SQL.

The example uses daily counts from BPI Challenge 2019 with an illustrative flag. A separate [local model comparison](https://github.com/codercor/difftorule/blob/main/docs/benchmark-report.md#three-arm-model-comparison) shows how an extractor missed a supplier shortfall despite quoting the right note.

[Try the calendar](https://codercor.github.io/difftorule/) · [Run the CLI](https://www.npmjs.com/package/difftorule) · [Inspect the rules and results](https://github.com/codercor/difftorule/blob/main/docs/benchmark-report.md#bpi-challenge-2019-rule-comparison)

### [Takhrij](https://github.com/codercor/takhrij) · Rust and WebAssembly

I built an offline verifier for Quran and hadith quotations. It checks wording and references against local texts, including cases where a missing negation changes the meaning. The same engine runs in a browser, in CI and through read-only MCP tools.

[Try the verifier](https://codercor.github.io/takhrij/) · [Test cases](https://github.com/codercor/takhrij/blob/v2.5.0/bench/RESULTS.md) · [CLI](https://crates.io/crates/takhrij-cli) · [Chrome](https://chromewebstore.google.com/detail/apabnfahgnlcecdfkbeoblbdobilpmai) · [Edge](https://microsoftedge.microsoft.com/addons/detail/hngknpcokfahbnbbadojnmdeconafeed)

## More work

- **[SQL Practice Lab](https://github.com/codercor/sql-practice-lab)** runs a PostgreSQL retail dataset in Docker. It checks 58 query results automatically and includes 12 exercises for manual review.
- **[Documentation Q&A](https://github.com/codercor/documentation-with-openai)** is a Turkish RAG prototype I built in April 2023. It retrieves MDX passages, fits them into a token budget and streams an answer.
- **[Ollama image generation for Dify](https://github.com/codercor/ollama-flux2-klein-image-tool)** runs FLUX.2 Klein on a user-managed Ollama server and returns PNGs and model metadata to the next workflow step. [Dify Marketplace](https://marketplace.dify.ai/plugin/codercor/ollama_flux2_klein_image_tool)
- **[Event photo search](https://github.com/codercor/face-rekognition-album)** used Amazon Rekognition to help participants find their photos in an event album. The project won first place at PROCENGA in 2022.

[Browse all repositories](https://github.com/codercor?tab=repositories)

<details>
<summary>GitHub activity</summary>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/generated/profile-status-dark.svg">
  <source media="(prefers-color-scheme: light), (prefers-color-scheme: no-preference)" srcset="./assets/generated/profile-status-light.svg">
  <img width="100%" alt="Live public GitHub engineering metrics for Mustafa Çor" src="./assets/generated/profile-status-light.svg">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/generated/contribution-snake-dark.svg">
  <source media="(prefers-color-scheme: light), (prefers-color-scheme: no-preference)" srcset="./assets/generated/contribution-snake-light.svg">
  <img width="100%" alt="Animated GitHub contribution history" src="./assets/generated/contribution-snake-light.svg">
</picture>

</details>
