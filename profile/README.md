<a href="https://specstream.ai">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/readme-banner-night.png">
    <img src="assets/readme-banner-day.png" alt="SpecStream" width="100%">
  </picture>
</a>

### The live web data engine.

One platform to build, search, extract, enrich, map, and monitor data across the entire web.

Ask for any dataset in plain words, and SpecStream builds it from the entire live web: every match found, extracted and enriched into structured records, then monitored for change. It runs through the API and MCP, and inside Sheets, CRMs, Slack, n8n, Zapier and the other tools teams already use.

| Product | What it does | Price |
| --- | --- | --- |
| [Search API](https://specstream.ai/search-api) | `GET /v1/web-search`. The most accurate web search API in the world ([scores and method](https://specstream.ai/benchmarks)). | $5 per 1,000 searches, or $1 per 1,000 on the fast tier at a 937 ms median |
| [Extract API](https://specstream.ai/extract-api) | `POST /v1/extract`. The main text of up to 20 web pages, PDF, Word or Excel files a call. | $0.80 per 1,000 pages. |
| [Deep Search](https://specstream.ai/deep-search) | Ask in plain words. Get every match on the live web, in structured rows. | 5¢, 15¢ or $1 a row |

* Source URL and read time on every value.
* The most a run can cost is shown and approved before it runs. Only delivered rows are billed, and a run that finds nothing costs nothing.
* A saved request reruns hourly to yearly, and each row is labeled changed, unchanged or no longer matching.
* Your agent works on your account, inside the spending limits you set.

**First on WideSearch and 99 on SimpleQA Verified**, the most accurate web search API in the world, on our own index of 6.7 billion web pages hosted in Frankfurt, Germany, in the EU. [Scores and method](https://specstream.ai/benchmarks).

## Switch from another search API by changing one base URL

Every drop-in route runs the fast tier: $1 per 1,000 searches at a 937 ms median, on the same key, limits and history.

| You call today | Base URL on SpecStream | Guide |
| --- | --- | --- |
| Google Custom Search JSON API (ends January 1, 2027) | `https://api.specstream.ai` | [/migrate/google-cse](https://specstream.ai/migrate/google-cse) |
| Tavily | `https://api.specstream.ai/tavily` | [/migrate/tavily](https://specstream.ai/migrate/tavily) |
| Exa | `https://api.specstream.ai/exa` | [/migrate/exa](https://specstream.ai/migrate/exa) |
| Firecrawl | `https://api.specstream.ai/firecrawl` | [/migrate/firecrawl](https://specstream.ai/migrate/firecrawl) |

[Every drop-in route](https://specstream.ai/migrate): 70 APIs on 78 routes, from SerpApi and Brave to Perplexity and Bright Data.

## Flagship repos

| Repo | What is in it | Live |
| --- | --- | --- |
| [google-custom-search-replacement](https://github.com/Specstreamai/google-custom-search-replacement) | Google closes the Custom Search JSON API on January 1, 2027. Drop-in `/customsearch/v1` wrappers for Python, LangChain, TypeScript, Go and cURL, with a parity benchmark. $1 per 1,000 searches, against $5 per 1,000 at Google. | [Migration tool](https://specstream.ai/tools/google-cse-migrator) |
| [awesome-web-search-benchmarks](https://github.com/Specstreamai/awesome-web-search-benchmarks) | Public web search, research and extraction benchmarks, with scores, prices and a runner that reproduces a comparison on any search API. | [Scores and method](https://specstream.ai/benchmarks) · [Raw traces](https://huggingface.co/datasets/SpecStreamAI/benchmark-results) |
| [specstream-agent-starters](https://github.com/Specstreamai/specstream-agent-starters) | Starters for the hosted remote MCP server at `https://api.specstream.ai/mcp`: Claude, Cursor, Windsurf, OpenAI Agents SDK, LangChain, CrewAI and Vercel AI SDK, plus an agent that pays per call in USDC on Base with x402. | [MCP setup](https://specstream.ai/docs/mcp) |
| [saas-ai-subprocessors-2026](https://github.com/Specstreamai/saas-ai-subprocessors-2026) | The GDPR subprocessor lists of 10,566 SaaS and AI companies across 19,055 tracked vendors, mapped to EU DORA RoI fields and GLEIF LEIs. | [Sub-processor checker](https://specstream.ai/tools/subprocessor-checker) · [Dataset](https://huggingface.co/datasets/SpecStreamAI/saas-ai-subprocessors-2026) |
| [specstream-clay-templates](https://github.com/Specstreamai/specstream-clay-templates) | Copy-paste Clay HTTP API column templates: live web search at $1 per 1,000 searches and page extraction at $0.80 per 1,000 pages. | [Search API](https://specstream.ai/search-api) · [Extract API](https://specstream.ai/extract-api) |
| [wiki-binary-int8-bench](https://github.com/Specstreamai/wiki-binary-int8-bench) | 47 million Wikipedia vectors searched in 6 GB of RAM: binary Hamming on AVX-512 VPOPCNTDQ, then an int8 rescore from NVMe. Standalone C and Python. | [Paper](https://specstream.ai/blog/millisecond-semantic-retrieval-47m-wikipedia-6gb-ram) |

## Starters and data kits

122+ public repos: [github.com/specstream](https://github.com/orgs/specstream/repositories).

| Repo | What is in it |
| --- | --- |
| [google-custom-search-api-migration](https://github.com/specstream/google-custom-search-api-migration) | Google's Custom Search JSON API ends January 1, 2027. The same request and JSON at `api.specstream.ai` in Python, Node.js, Go and cURL, and a scanner that finds every call in your code. |
| [serpapi-serper-brave-dropin](https://github.com/specstream/serpapi-serper-brave-dropin) | SerpApi, Serper, Brave Search API and DataForSEO code kept as is: change the base address, read the same JSON, pay $1 per 1,000 searches. |
| [vercel-ai-sdk-specstream](https://github.com/specstream/vercel-ai-sdk-specstream) | A Next.js chat on the Vercel AI SDK with `tool()` calls for live web search, page text as Markdown and Deep Search tables. |
| [n8n-make-zapier-specstream-workflows](https://github.com/specstream/n8n-make-zapier-specstream-workflows) | Import-ready n8n workflows, Make blueprints and Zapier code steps: search digests, URLs to Markdown, weekly feeds of new rows. |
| [deep-research-agent-specstream](https://github.com/specstream/deep-research-agent-specstream) | A research agent in two Python files: cited briefs, cited reports and Deep Search tables checked against their pages. |
| [sec-form-d-edgar-python](https://github.com/specstream/sec-form-d-edgar-python) | SEC Form D raises, Form C crowdfunding, Form ADV advisers and 13F holdings in Python, each row with its EDGAR filing. |
| [fda-510k-warning-letters-tracker](https://github.com/specstream/fda-510k-warning-letters-tracker) | FDA 510(k) and PMA clearances, FDA warning letters and industry clinical trials, with a weekly competitor watch. |
| [govcon-sam-usaspending-recompete-kit](https://github.com/specstream/govcon-sam-usaspending-recompete-kit) | Federal contracts expiring by 2028 with their incumbents, open SAM.gov solicitations and awards by NAICS code. |
| [sanctions-ofac-eu-uk-kyb-checker](https://github.com/specstream/sanctions-ofac-eu-uk-kyb-checker) | Name screening against OFAC, EU and UK sanctioned entities and vessels, and a vendor's subprocessors from its trust center. |
| [commercial-permits-osha-cre-kit](https://github.com/specstream/commercial-permits-osha-cre-kit) | Commercial building permits of $250K and up, OSHA citations and WARN notices, with weekly triggers for one state. |
| [openai-agents-sdk-specstream](https://github.com/specstream/openai-agents-sdk-specstream) | OpenAI Agents SDK agent with `function_tool` web search and page reading, and the same agent on our MCP server through `HostedMCPTool`. |
| [claude-agent-sdk-specstream](https://github.com/specstream/claude-agent-sdk-specstream) | Claude three ways: client tools on the anthropic tool runner, the Messages API MCP connector and a Claude Agent SDK agent. |
| [google-adk-gemini-specstream](https://github.com/specstream/google-adk-gemini-specstream) | A Google ADK `root_agent` for `adk run` and `adk web`, and Gemini automatic function calling on the same two Python functions. |
| [llamaindex-specstream-search](https://github.com/specstream/llamaindex-specstream-search) | A LlamaIndex retriever over the live web, a reader that turns pages and PDFs into Markdown Documents, and `FunctionAgent` tools. |
| [smolagents-huggingface-specstream](https://github.com/specstream/smolagents-huggingface-specstream) | Hugging Face smolagents `Tool` classes for live web search and page reading, in a `CodeAgent` on Inference Providers. |
| [h1b-visa-wages-dol-python](https://github.com/specstream/h1b-visa-wages-dol-python) | 182,280 US H-1B and PERM sponsors from DOL filings: certified cases, median offered wage and hiring by role, state and city. |
| [uk-companies-france-sirene-python](https://github.com/specstream/uk-companies-france-sirene-python) | UK Companies House, France SIRENE and BODACC notices, and the global LEI register as ready lists by industry, place and date. |
| [eu-uk-public-tenders-ted-python](https://github.com/specstream/eu-uk-public-tenders-ted-python) | 28,513 open EU and UK public tenders with buyer, value, deadline and CPV code, and a weekly feed of new tenders. |
| [ecommerce-tech-stack-subprocessors-python](https://github.com/specstream/ecommerce-tech-stack-subprocessors-python) | 155,704 enterprise stores by catalog size, tech stacks of the most linked websites and the subprocessor pages of 6,743 SaaS and AI companies. |
| [sec-13f-ria-private-funds-python](https://github.com/specstream/sec-13f-ria-private-funds-python) | SEC Form ADV advisers ranked by AUM, 126,391 private funds and 8,717 Form 13F managers, each row with its SEC identifier. |
| [go-specstream-search](https://github.com/specstream/go-specstream-search) | Go on `net/http`: live web search, page text as Markdown, and Google Custom Search, Bing v7, Tavily and Exa requests answered in their own JSON. |
| [rust-specstream-search](https://github.com/specstream/rust-specstream-search) | A Rust crate and CLI on `ureq`: live web search, Markdown extraction and the Google Custom Search, Bing v7, Tavily and Exa drop-ins. |
| [ruby-specstream-search](https://github.com/specstream/ruby-specstream-search) | One Ruby file on `net/http`: live web search, Markdown extraction, Google Custom Search, Bing v7, Tavily and Exa, and ready data lists. |
| [php-specstream-search](https://github.com/specstream/php-specstream-search) | PHP `curl` for the Google Custom Search shutdown on January 1, 2027: the same `/customsearch/v1` request, plus SerpApi and Bing v7. |
| [dspy-specstream-retriever](https://github.com/specstream/dspy-specstream-retriever) | A `dspy.Retrieve` over the live web for RAG modules you compile, and `dspy.ReAct` tools for search, page reading and ready lists. |
| [mastra-specstream-tools](https://github.com/specstream/mastra-specstream-tools) | Mastra `createTool` tools with zod schemas: live web search, page text as Markdown, ready list search and samples. |
| [haystack-specstream-component](https://github.com/specstream/haystack-specstream-component) | Haystack 2.x and 3.x components for live web search and page reading into Documents, a RAG pipeline and an Agent. |
| [agno-specstream-tools](https://github.com/specstream/agno-specstream-tools) | An Agno toolkit for live web search, page reading as Markdown and ready data lists, for any Agno model or team. |
| [fmcsa-trucking-warn-layoffs-python](https://github.com/specstream/fmcsa-trucking-warn-layoffs-python) | The FMCSA register of 2,226,052 active carriers as lists by state, cargo and fleet size, with inspections and crashes, and 52,709 WARN layoff notices. |
| [cms-healthcare-epa-cfpb-python](https://github.com/specstream/cms-healthcare-epa-cfpb-python) | 5,435 CMS hospitals, 14,686 nursing homes with fines, 58,155 EPA enforcement facilities and 5,422 companies with CFPB complaints. |
| [java-spring-specstream-search](https://github.com/specstream/java-spring-specstream-search) | Java 21 on `java.net.http` with no dependency, ready as a Spring Boot bean: live web search, Markdown extraction and the Google Custom Search, Bing v7, Tavily and Exa drop-ins. |
| [csharp-dotnet-specstream-search](https://github.com/specstream/csharp-dotnet-specstream-search) | .NET 8 `HttpClient` client and a Semantic Kernel plugin: live web search and page reading, with Bing Web Search v7 and Google Custom Search answered in their own shapes. |
| [swift-specstream-search](https://github.com/specstream/swift-specstream-search) | A Swift Package on `URLSession` async/await for iOS, macOS and visionOS AI apps: live search, Markdown extraction and the four drop-ins. |
| [elixir-specstream-search](https://github.com/specstream/elixir-specstream-search) | Elixir on `:httpc` and built-in `JSON` for Phoenix and LiveView: live web search, Markdown extraction and the four drop-ins. |
| [cloudflare-workers-specstream](https://github.com/specstream/cloudflare-workers-specstream) | A Cloudflare Worker that serves live search, Markdown extraction and the Google Custom Search, Bing v7, Tavily and Exa routes at the edge, with edge caching on your own domain. |
| [supabase-edge-functions-specstream](https://github.com/specstream/supabase-edge-functions-specstream) | Supabase Edge Functions in Deno: RAG web grounding with cited context, and clean Markdown from any page for `pgvector`. |
| [duckdb-polars-specstream-datasets](https://github.com/specstream/duckdb-polars-specstream-datasets) | DuckDB SQL on Polars frames over the whole catalog of ready lists and their free samples, and rows to Parquet with a key. |
| [airflow-dbt-specstream-pipelines](https://github.com/specstream/airflow-dbt-specstream-pipelines) | An Airflow 2 and 3 DAG that loads ready lists into Postgres every day, paying only for new rows, and dbt models for Postgres, BigQuery and Snowflake. |
| [aws-bedrock-strands-specstream](https://github.com/specstream/aws-bedrock-strands-specstream) | Strands Agents tools for Amazon Bedrock: live web search, page reading as Markdown and ready data lists. |
| [nonprofits-funders-grants-research-python](https://github.com/specstream/nonprofits-funders-grants-research-python) | US nonprofits from the IRS master file, 129,222 private foundations and their grants, open federal grants and 176,803 NIH and NSF research awards, as Python recipes. |
| [google-sheets-apps-script-specstream](https://github.com/specstream/google-sheets-apps-script-specstream) | One `Code.gs` for Google Sheets: `=SPECSTREAM_SEARCH()`, `=SPECSTREAM_ANSWER()`, `=SPECSTREAM_EXTRACT()` and public data list formulas, with a 6 hour cache so recalculation never searches twice. |
| [excel-power-query-specstream](https://github.com/specstream/excel-power-query-specstream) | Power Query (M) for Excel and Power BI and Office Scripts: live search, page text and ready list rows on a scheduled refresh that pays only for new rows. |
| [open-webui-specstream-search](https://github.com/specstream/open-webui-specstream-search) | Open WebUI web search and page loader in two settings, a SearXNG query URL, and a Tool for search, page reading and data lists with sources under each reply. |
| [flowise-langflow-specstream-tools](https://github.com/specstream/flowise-langflow-specstream-tools) | Flowise custom tools and Langflow components for live search, page to Markdown and public data lists, run in each app's own runtime. |
| [streamlit-specstream-explorer](https://github.com/specstream/streamlit-specstream-explorer) | A Streamlit app that browses public data lists with no key, searches the live web and reads any page as Markdown. |
| [gradio-specstream-research-app](https://github.com/specstream/gradio-specstream-research-app) | A Gradio research app for local runs or Hugging Face Spaces, with every button callable as an API endpoint. |
| [r-tidyverse-specstream-datasets](https://github.com/specstream/r-tidyverse-specstream-datasets) | An R package: SEC filers, bank failures, crowdfunding, business registrations, clinical trials and federal contracts as tibbles, plus live search and extraction. |
| [kotlin-specstream-search](https://github.com/specstream/kotlin-specstream-search) | One Kotlin file for the JVM and Android: live search, Markdown extraction and the Google Custom Search, Bing v7, Tavily and Exa routes on one key. |
| [specstream-cli-raycast-scripts](https://github.com/specstream/specstream-cli-raycast-scripts) | A zero dependency CLI and five Raycast Script Commands: search, read a page, copy a clipboard URL as Markdown, and find data lists. |
| [sec-public-companies-banks-crowdfunding-python](https://github.com/specstream/sec-public-companies-banks-crowdfunding-python) | 6,761 SEC annual reporters, 4,119 US bank failures since 1934, 9,225 Reg CF crowdfunding raises and 248,153 new business registrations, as standard library Python recipes. |
| [cursor-windsurf-cline-mcp-specstream](https://github.com/specstream/cursor-windsurf-cline-mcp-specstream) | MCP configs for Cursor, Windsurf, Cline, Roo Code and Continue, each tested with its own key syntax, plus agent rules and live research recipes for upgrades, API docs and advisories. |
| [claude-desktop-claude-code-mcp-specstream](https://github.com/specstream/claude-desktop-claude-code-mcp-specstream) | A ready Claude Code project (`.mcp.json`, `CLAUDE.md`, `/web-facts`, `/read` and `/dataset` commands) and the Claude Desktop config, tested with Claude Code 2.1.333. |
| [codex-gemini-cli-mcp-specstream](https://github.com/specstream/codex-gemini-cli-mcp-specstream) | `config.toml` for OpenAI Codex CLI and `settings.json` for Gemini CLI with `AGENTS.md` and `GEMINI.md`, checked by the real CLIs in Docker. |
| [python-async-specstream-enricher](https://github.com/specstream/python-async-specstream-enricher) | Async CSV enrichment of companies and domains: website, description, emails and social profiles with sources, a hard spend cap and resume. |
| [node-typescript-specstream-dropin](https://github.com/specstream/node-typescript-specstream-dropin) | A zero dependency Node 22+ TypeScript client for the Tavily, Exa, Serper, SerpApi, Firecrawl, Google CSE and Bing v7 routes, with one normalized `search()`. |
| [firecrawl-jina-reader-dropin-specstream](https://github.com/specstream/firecrawl-jina-reader-dropin-specstream) | URL to Markdown moved from Firecrawl and Jina Reader in one line at $0.80 per 1,000 pages, with a CLI and a check with the official `firecrawl-py`. |
| [perplexity-rag-grounding-specstream](https://github.com/specstream/perplexity-rag-grounding-specstream) | Answers with numbered citations on any open model: fast search and passage extraction feed Llama, Qwen or any OpenAI compatible endpoint. |
| [sqlite-vec-rag-specstream-starter](https://github.com/specstream/sqlite-vec-rag-specstream-starter) | A live web RAG index in one SQLite file: FTS5 with BM25, sqlite-vec vectors fused by rank, and a refresh that reads old pages again. |
| [us-business-licenses-permits-python](https://github.com/specstream/us-business-licenses-permits-python) | 235,111 new business licenses, 49,107 commercial permits of $250K and up and 160,570 building permits, with sub-lists by city, type and value. |
| [us-healthcare-npi-medtech-python](https://github.com/specstream/us-healthcare-npi-medtech-python) | New NPIs by state and specialty, 5,435 CMS hospitals, 12,409 home health agencies and 11,085 FDA 510(k) and PMA decisions. |
| [brave-search-api-migration-specstream](https://github.com/specstream/brave-search-api-migration-specstream) | The Brave Search API moved in one line: the same `/res/v1/web/search` path, parameters, `X-Subscription-Token` header and reply, in Python, Node and cURL. |
| [serper-api-migration-specstream](https://github.com/specstream/serper-api-migration-specstream) | Serper moved in one line: `https://api.specstream.ai/serper` answers `/search`, `/news` and `/images` with the same body, header and `organic` results. |
| [linkup-api-migration-specstream](https://github.com/specstream/linkup-api-migration-specstream) | Linkup moved with the official `linkup-sdk` for Python and JavaScript: set `base_url`, keep `depth`, `outputType` and structured answers. |
| [yandex-search-api-migration-specstream](https://github.com/specstream/yandex-search-api-migration-specstream) | The Yandex Search API v2 moved in one line: the same body, `Api-Key` header and base64 XML reply, with no Yandex Cloud folder or IAM token. |
| [dataforseo-serp-migration-specstream](https://github.com/specstream/dataforseo-serp-migration-specstream) | The DataForSEO SERP API moved with the official `dataforseo-client`: set `host`, keep the task array, Basic auth and `status_code` handling. |
| [nextjs-app-router-specstream-search](https://github.com/specstream/nextjs-app-router-specstream-search) | A Next.js 16 App Router starter: cited web search and any page as Markdown from server actions, with the key kept on the server by `server-only`. |
| [fastapi-specstream-agent-backend](https://github.com/specstream/fastapi-specstream-agent-backend) | An async FastAPI backend for agents: web search, extraction and ready datasets behind typed routes and your own token, with offline tests. |
| [slack-bot-specstream-research](https://github.com/specstream/slack-bot-specstream-research) | A Bolt for Python Slack bot: `/specstream` answers from the live web with sources, reads any page and opens datasets in escaped Block Kit. |
| [discord-bot-specstream-search](https://github.com/specstream/discord-bot-specstream-search) | A discord.py bot with `/search`, `/read` and `/dataset`, deferred within Discord's 3 seconds and posted with mentions off. |
| [webhook-receivers-specstream-monitors](https://github.com/specstream/webhook-receivers-specstream-monitors) | Python and Node receivers: signed webhooks checked and deduplicated, and the 8 weekly monitor feeds, carriers included, filed as CSV. |
| [us-retail-store-locations-python](https://github.com/specstream/us-retail-store-locations-python) | 1,065,546 store locations of 1,451 brands in 16,670 lists by brand, category, city and state, and 744,273 chain locations in 5,605 cities, each with its store page. |
| [us-federal-grants-osha-epa-python](https://github.com/specstream/us-federal-grants-osha-epa-python) | 1,097 open federal grants from Grants.gov, 177,584 OSHA inspections with citations and 58,260 facilities with EPA enforcement, as Python recipes. |
| [snowflake-external-access-specstream](https://github.com/specstream/snowflake-external-access-specstream) | Snowflake SQL functions through an External Access Integration: `specstream_search` as a table, cited answers and page reads from any worksheet, the key kept in a Snowflake secret. |
| [bigquery-remote-function-specstream](https://github.com/specstream/bigquery-remote-function-specstream) | A BigQuery remote function on Cloud Run: `web_search`, `web_answer` and `read_page` in SQL, each repeated value sent once per batch. |
| [duckdb-specstream-live-tables](https://github.com/specstream/duckdb-specstream-live-tables) | DuckDB table macros: `SELECT * FROM web_search(...)` and `read_page(...)`, plus the free catalog of 326,361 ready lists as tables. |
| [databricks-specstream-enrichment](https://github.com/specstream/databricks-specstream-enrichment) | PySpark enrichment through `mapInPandas` for Databricks shared and serverless compute, paced per partition, with a source URL on every value. |
| [airflow-specstream-monitor-dag](https://github.com/specstream/airflow-specstream-monitor-dag) | A weekly Airflow DAG for the 8 monitors: tiers, new list rows within a spending cap and watched searches into Postgres and S3, run on Airflow 2.10 and 3.4. |
| [dbt-specstream-enrichment-seed](https://github.com/specstream/dbt-specstream-enrichment-seed) | dbt seeds and typed models for expiring federal contracts, SEC Form D, FDA 510(k), EU tenders and new FMCSA carriers, with a recompete mart. |
| [temporal-workflow-specstream-agent](https://github.com/specstream/temporal-workflow-specstream-agent) | A durable research workflow on Temporal in Python and TypeScript: parallel searches and page reads, retried without paying twice. |
| [modal-serverless-specstream-research](https://github.com/specstream/modal-serverless-specstream-research) | Hundreds of questions researched at once on Modal: searches and page reads fanned out across containers, every answer with its sources. |
| [cloudflare-workers-specstream-edge](https://github.com/specstream/cloudflare-workers-specstream-edge) | An edge endpoint for browser apps: search, answers and page reads with the key as a Worker secret, a CORS allowlist and a rate per visitor. |
| [vercel-ai-sdk-specstream-tools](https://github.com/specstream/vercel-ai-sdk-specstream-tools) | `webSearch`, `extractUrl` and `catalogLookup` tools for AI SDK 7, server side only, tested on the SDK's mock model. |
| [fmcsa-new-trucking-carriers-python](https://github.com/specstream/fmcsa-new-trucking-carriers-python) | The trucking companies FMCSA newly registers, about 2,500 a week, by state with contact and fleet: free samples, budgeted rows and a weekly recipe. |
| [perplexity-search-migration-specstream](https://github.com/specstream/perplexity-search-migration-specstream) | The Perplexity Search API moved in one line with the official Python and Node SDKs: set `base_url`, keep the request and reply. |

## Live datasets

Each page is a dataset we keep current, with a source URL on every row. The same request runs on a schedule as a monitor, hourly to yearly.

| Dataset | Rows today | Open sample |
| --- | --- | --- |
| [Companies using a technology](https://specstream.ai/data/companies-using) | 374,916 companies across 265 technologies | [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/companies-using-tech-stacks-2026) · [Kaggle](https://www.kaggle.com/datasets/specstream/companies-using-tech-stacks-2026) |
| [Companies adopting AI infrastructure](https://specstream.ai/data/ai-adoption) | 3,232 companies | [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/saas-ai-subprocessors-2026) |
| [Commercial building permits, $250K and up](https://specstream.ai/data/commercial-permits) | 49,107 permits | [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/us-commercial-building-permits-2026) |
| [Funded startups on SEC Form D](https://specstream.ai/data/funded-startups) | 12,444 startups | [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/us-sec-form-d-startup-funding-2026) · [Kaggle](https://www.kaggle.com/datasets/specstream/us-startup-funding-rounds) |
| [Enterprise e-commerce stores](https://specstream.ai/data/enterprise-stores) | 166,928 stores | [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/enterprise-ecommerce-stores-tech-2026) |
| [H-1B sponsors and PERM employers](https://specstream.ai/data/h1b-sponsors) | 182,280 employers | [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/us-h1b-perm-visa-sponsors-2026) · [Kaggle](https://www.kaggle.com/datasets/specstream/us-h1b-perm-employers-sample) |
| [OSHA violations and penalties](https://specstream.ai/data/osha-violations) | 177,584 inspections | [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/us-osha-safety-inspections-penalties-2026) · [Kaggle](https://www.kaggle.com/datasets/specstream/osha-workplace-citations-sample) |
| [SEC investment advisers by AUM](https://specstream.ai/data/ria-by-aum) | 18,156 advisers | [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/sec-investment-advisers) · [Kaggle](https://www.kaggle.com/datasets/specstream/sec-investment-advisers-sample) |
| [E-commerce brands by platform](https://specstream.ai/data/ecommerce-brands) | 898,095 brands | |
| [Chain store and restaurant locations](https://specstream.ai/data/chain-locations) | 744,273 locations in 5,605 US cities | [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/us-fast-food-chain-locations-2026) · [Kaggle](https://www.kaggle.com/datasets/specstream/us-fast-food-chain-locations-2026) |
| [Store locations by brand](https://specstream.ai/data/store-locations) | 1,065,546 locations of 1,451 brands | [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/us-fast-food-chain-locations-2026) · [Kaggle](https://www.kaggle.com/datasets/specstream/us-fast-food-chain-locations-2026) |
| [B2B buying intent](https://specstream.ai/data/buying-intent) | 4,598 accounts | [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/b2b-buying-intent-signals-2026) · [Kaggle](https://www.kaggle.com/datasets/specstream/b2b-buying-intent-signals-2026) |
| [SaaS companies and their AI stacks](https://specstream.ai/data/saas-companies) | 6,743 companies | [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/saas-ai-subprocessors-2026) · [Kaggle](https://www.kaggle.com/datasets/specstream/saas-ai-subprocessors-2026) |
| [Federal contracts expiring soon](https://specstream.ai/data/expiring-contracts) | 178,986 contracts in the next 180 days | [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/us-federal-contracts-awards-2026) · [Kaggle](https://www.kaggle.com/datasets/specstream/us-federal-contracts-awards-2026) |
| [Product recalls from FDA, CPSC and NHTSA](https://specstream.ai/data/recalls) | 21,905 recalls | [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/us-product-safety-recalls-2026) · [Kaggle](https://www.kaggle.com/datasets/specstream/us-product-safety-recalls-2026) |
| [FDA drug products and labelers](https://specstream.ai/data/drug-companies) | 137,696 products | [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/us-fda-ndc-drug-products-2026) · [Kaggle](https://www.kaggle.com/datasets/specstream/us-fda-ndc-drug-products-2026) |
| [EPA regulated facilities (ECHO)](https://specstream.ai/data/epa-facilities) | 1,412,521 facilities | [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/epa-regulated-facilities-us-2026) · [Kaggle](https://www.kaggle.com/datasets/specstream/epa-regulated-facilities-us-2026) · [Python](https://github.com/specstream/epa-regulated-facilities-dataset-python) |
| [FDA GUDID medical devices](https://specstream.ai/data/medical-device) | 5,292,224 devices | [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/fda-gudid-medical-devices-2026) · [Kaggle](https://www.kaggle.com/datasets/specstream/fda-gudid-medical-devices-2026) · [Python](https://github.com/specstream/fda-gudid-medical-devices-dataset-python) |
| [Australia ABN business register](https://specstream.ai/data/au-company) | 4,769,677 active entities | [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/australia-abn-businesses-2026) · [Kaggle](https://www.kaggle.com/datasets/specstream/australia-abn-businesses-2026) · [Python](https://github.com/specstream/australia-abn-businesses-dataset-python) |
| [Norway Brønnøysund company register](https://specstream.ai/data/no-company) | 703,328 entities | [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/norway-companies-register-2026) · [Kaggle](https://www.kaggle.com/datasets/specstream/norway-companies-register-2026) · [Python](https://github.com/specstream/norway-companies-register-dataset-python) |
| [UK company verified websites](https://specstream.ai/data/uk-company-websites) | 9,339 companies across 556 lists | [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/uk-company-websites-2026) · [Kaggle](https://www.kaggle.com/datasets/specstream/uk-company-websites-2026) · [Python](https://github.com/specstream/uk-company-websites-dataset-python) |
| [US aviation fleets (FAA)](https://specstream.ai/data/us-aviation-fleets) | Corporate and business jet fleets | [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/us-aviation-fleets-faa-2026) · [Kaggle](https://www.kaggle.com/datasets/specstream/us-aviation-fleets-faa-2026) · [Python](https://github.com/specstream/us-aviation-fleets-dataset-python) |
| [US credit unions (NCUA)](https://specstream.ai/data/us-credit-unions) | Active chartered credit unions | [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/us-credit-unions-ncua-2026) · [Kaggle](https://www.kaggle.com/datasets/specstream/us-credit-unions-ncua-2026) · [Python](https://github.com/specstream/us-credit-unions-dataset-python) |
| [US franchise brands (SBA)](https://specstream.ai/data/us-franchise-brands) | SBA Franchise Directory brands | [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/us-franchise-brands-sba-2026) · [Kaggle](https://www.kaggle.com/datasets/specstream/us-franchise-brands-sba-2026) · [Python](https://github.com/specstream/us-franchise-brands-sba-dataset-python) |
| [US public school districts (NCES)](https://specstream.ai/data/us-school-districts) | Nationwide public districts | [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/us-school-districts-nces-2026) · [Kaggle](https://www.kaggle.com/datasets/specstream/us-school-districts-nces-2026) · [Python](https://github.com/specstream/us-school-districts-nces-dataset-python) |
| [US municipal business licenses](https://specstream.ai/data/business-licenses) | 235,111+ active licenses across 6,782 lists | [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/us-business-licenses-2026) · [Kaggle](https://www.kaggle.com/datasets/specstream/us-business-licenses-2026) · [Python](https://github.com/specstream/us-business-licenses-dataset-python) |
| [US private foundations and grants (990 PF)](https://specstream.ai/data/funders) | 129,222+ grantmakers | [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/us-private-foundations-grants-2026) · [Kaggle](https://www.kaggle.com/datasets/specstream/us-private-foundations-grants-2026) · [Python](https://github.com/specstream/us-private-foundations-grants-dataset-python) |
| [US private funds (SEC Form ADV)](https://specstream.ai/data/private-funds) | 126,391+ funds | [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/us-private-funds-sec-form-adv-2026) · [Kaggle](https://www.kaggle.com/datasets/specstream/us-private-funds-sec-form-adv-2026) · [Python](https://github.com/specstream/us-private-funds-sec-form-adv-dataset-python) |
| [US commercial permits ($250K+)](https://specstream.ai/data/commercial-permits) | 49,107+ high value permits | [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/us-commercial-permits-250k-2026) · [Kaggle](https://www.kaggle.com/datasets/specstream/us-commercial-permits-250k-2026) · [Python](https://github.com/specstream/us-commercial-permits-250k-dataset-python) |
| [Companies using AI infrastructure](https://specstream.ai/data/companies-using) | 357,045 companies across 370 technologies | [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/companies-using-ai-infrastructure-2026) · [Kaggle](https://www.kaggle.com/datasets/specstream/companies-using-ai-infrastructure-2026) · [Python](https://github.com/specstream/companies-using-ai-infrastructure-dataset-python) |
| [Global GLEIF LEI entities](https://specstream.ai/data/lei) | Active global legal entity identifiers | [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/global-gleif-lei-entities-2026) · [Kaggle](https://www.kaggle.com/datasets/specstream/global-gleif-lei-entities-2026) · [Python](https://github.com/specstream/global-gleif-lei-entities-dataset-python) |
| [US health organizations (CMS NPI)](https://specstream.ai/tools/npi-healthcare-provider-lookup) | 1.99M Type 2 healthcare organizations | [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/us-health-organizations-npi-2026) · [Kaggle](https://www.kaggle.com/datasets/specstream/us-health-organizations-npi-2026) · [Python](https://github.com/specstream/us-health-organizations-npi-dataset-python) |
| [Global business directory (Overture 2026)](https://specstream.ai/data/businesses) | 36.1M+ global business places | [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/global-business-directory-overture-2026) · [Kaggle](https://www.kaggle.com/datasets/specstream/global-business-directory-overture-2026) · [Python](https://github.com/specstream/global-business-directory-overture-dataset-python) |
| [US SEC EDGAR public companies](https://specstream.ai/data/public-companies) | 687,875 SEC EDGAR filers | [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/us-sec-edgar-public-companies-2026) · [Kaggle](https://www.kaggle.com/datasets/specstream/us-sec-edgar-public-companies-2026) · [Python](https://github.com/specstream/us-sec-edgar-public-companies-dataset-python) |
| [US FMCSA trucking carriers](https://specstream.ai/data/carriers) | 2,226,654 active USDOT motor carriers | [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/us-fmcsa-trucking-carriers-2026) · [Kaggle](https://www.kaggle.com/datasets/specstream/us-fmcsa-trucking-carriers-2026) · [Python](https://github.com/specstream/us-fmcsa-trucking-carriers-dataset-python) |
| [France INSEE SIRENE companies](https://specstream.ai/data/france-companies) | 6,854,344 active French companies | [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/france-sirene-companies-2026) · [Kaggle](https://www.kaggle.com/datasets/specstream/france-sirene-companies-2026) · [Python](https://github.com/specstream/france-sirene-companies-dataset-python) |
| [Brazil Receita Federal CNPJ companies](https://specstream.ai/data/businesses) | 9,283,760 active Brazilian companies | [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/brazil-cnpj-companies-2026) · [Kaggle](https://www.kaggle.com/datasets/specstream/brazil-cnpj-companies-2026) · [Python](https://github.com/specstream/brazil-cnpj-companies-dataset-python) |
| [US nonprofit organizations (IRS Master File)](https://specstream.ai/data/nonprofits) | 1,229,696 IRS tax exempt organizations | [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/us-nonprofit-organizations-irs-2026) · [Kaggle](https://www.kaggle.com/datasets/specstream/us-nonprofit-organizations-irs-2026) · [Python](https://github.com/specstream/us-nonprofit-organizations-irs-dataset-python) |
| [US USPTO corporate trademarks](https://specstream.ai/data/trademark) | 8,940,446 corporate trademarks | [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/uspto-trademarks-2026) · [Kaggle](https://www.kaggle.com/datasets/specstream/uspto-trademarks-2026) · [Python](https://github.com/specstream/uspto-trademarks-dataset-python) |
| [US SEC Form C crowdfunding](https://specstream.ai/data/sec-form-c) | Active Reg CF crowdfunding raises | [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/us-sec-form-c-crowdfunding-2026) · [Kaggle](https://www.kaggle.com/datasets/specstream/us-sec-form-c-crowdfunding-2026) · [Python](https://github.com/specstream/us-sec-form-c-crowdfunding-dataset-python) |
| [Germany company websites register](https://specstream.ai/data/de-company) | 2,234,670 German Handelsregister entities | [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/germany-company-websites-2026) · [Kaggle](https://www.kaggle.com/datasets/specstream/germany-company-websites-2026) · [Python](https://github.com/specstream/germany-company-websites-dataset-python) |
| [US hospitals (CMS ratings)](https://specstream.ai/data/us-hospitals) | Live CMS hospital quality ratings | [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/us-hospitals-cms-2026) · [Kaggle](https://www.kaggle.com/datasets/specstream/us-hospitals-cms-2026) · [Python](https://github.com/specstream/us-hospitals-cms-dataset-python) |
| [US nursing homes (CMS ratings & fines)](https://specstream.ai/data/us-nursing-homes) | Live CMS nursing home ratings | [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/us-nursing-homes-cms-2026) · [Kaggle](https://www.kaggle.com/datasets/specstream/us-nursing-homes-cms-2026) · [Python](https://github.com/specstream/us-nursing-homes-cms-dataset-python) |
| [Japan NTA corporate register](https://specstream.ai/data/jp-company) | 5,056,687 active Japan corporations | [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/japan-nta-companies-2026) · [Kaggle](https://www.kaggle.com/datasets/specstream/japan-nta-companies-2026) · [Python](https://github.com/specstream/japan-nta-companies-2026-python) |
| [Canada federal corporations (ISED)](https://specstream.ai/data/ca-company) | 697,736 active federal corporations | [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/canada-federal-corporations-2026) · [Kaggle](https://www.kaggle.com/datasets/specstream/canada-federal-corporations-2026) · [Python](https://github.com/specstream/canada-federal-corporations-2026-python) |
| [NVD CVE vulnerability catalog](https://specstream.ai/data/cve) | 419,883 published CVE records | [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/nvd-cve-vulnerabilities-2026) · [Kaggle](https://www.kaggle.com/datasets/specstream/nvd-cve-vulnerabilities-2026) · [Python](https://github.com/specstream/nvd-cve-vulnerabilities-2026-python) |
| [Open Food Facts global barcodes](https://specstream.ai/data) | 4,577,858 EAN/UPC food products | [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/openfoodfacts-products-2026) · [Kaggle](https://www.kaggle.com/datasets/specstream/openfoodfacts-products-2026) · [Python](https://github.com/specstream/openfoodfacts-products-2026-python) |
| [Finland PRH corporate register](https://specstream.ai/data/fi-company) | 464,761 active Finnish companies | [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/finland-prh-companies-2026) · [Kaggle](https://www.kaggle.com/datasets/specstream/finland-prh-companies-2026) · [Python](https://github.com/specstream/finland-prh-companies-2026-python) |
| [Australia ABN companies register](https://specstream.ai/data/au-company) | 4,769,677 active Australian entities | [Hugging Face](https://huggingface.co/datasets/SpecStreamAI/australia-abn-companies-2026) · [Kaggle](https://www.kaggle.com/datasets/specstream/australia-abn-companies-2026) · [Python](https://github.com/specstream/australia-abn-companies-2026-python) |

| [Web Domain Authority Link Graph 2026](https://specstream.ai/data/web-domain-authority) | 202,279,453 | [HF](https://huggingface.co/datasets/SpecStreamAI/web-domain-authority-link-graph-2026) · [Kaggle](https://www.kaggle.com/datasets/specstream/web-domain-authority-link-graph-2026) · [GitHub](https://github.com/specstream/web-domain-authority-link-graph-2026-python) |
| [OpenAlex Scientific Works 2026](https://specstream.ai/data/research-work) | 80,130,137 | [HF](https://huggingface.co/datasets/SpecStreamAI/openalex-scientific-works-2026) · [Kaggle](https://www.kaggle.com/datasets/specstream/openalex-scientific-works-2026) · [GitHub](https://github.com/specstream/openalex-scientific-works-2026-python) |
| [USPTO Granted Corporate Patents 2026](https://specstream.ai/data/patent) | 7,911,763 | [HF](https://huggingface.co/datasets/SpecStreamAI/uspto-granted-patents-2026) · [Kaggle](https://www.kaggle.com/datasets/specstream/uspto-granted-patents-2026) · [GitHub](https://github.com/specstream/uspto-granted-patents-2026-python) |
| [Colombia RUES Companies 2026](https://specstream.ai/data/co-company) | 1,783,479 | [HF](https://huggingface.co/datasets/SpecStreamAI/colombia-rues-companies-2026) · [Kaggle](https://www.kaggle.com/datasets/specstream/colombia-rues-companies-2026) · [GitHub](https://github.com/specstream/colombia-rues-companies-2026-python) |
| [Singapore ACRA Companies 2026](https://specstream.ai/data/sg-company) | 482,813 | [HF](https://huggingface.co/datasets/SpecStreamAI/singapore-acra-companies-2026) · [Kaggle](https://www.kaggle.com/datasets/specstream/singapore-acra-companies-2026) · [GitHub](https://github.com/specstream/singapore-acra-companies-2026-python) |
| [Estonia e-Business Register 2026](https://specstream.ai/data/ee-company) | 348,329 | [HF](https://huggingface.co/datasets/SpecStreamAI/estonia-business-register-2026) · [Kaggle](https://www.kaggle.com/datasets/specstream/estonia-business-register-2026) · [GitHub](https://github.com/specstream/estonia-business-register-2026-python) |

Row counts read on December 6, 2026 (423.4M+ live public register and dataset pages). All datasets: [specstream.ai/data](https://specstream.ai/data) · [Hugging Face](https://huggingface.co/SpecStreamAI) · [Kaggle](https://www.kaggle.com/specstream)

## December 2026 Empirical Research

Original data reports compiled from live public registers, trust centers, and benchmark traces in December 2026:

* [State of AI Subprocessors December 2026](https://specstream.ai/blog/state-of-ai-subprocessors-december-2026): Anthropic (3,263) vs OpenAI (3,014) across 10,566 verified SaaS trust centers and 19,055 vendors.
* [Google Custom Search API Shutdown 2026 Benchmark](https://specstream.ai/blog/google-custom-search-api-shutdown-2026-benchmark): Drop in `/customsearch/v1` replacement benchmarked at $1 per 1,000 calls against Google, Exa, Brave, Tavily, and SerpApi.
* [US Hiring vs WARN Layoffs Index 2026](https://specstream.ai/blog/us-hiring-vs-warn-layoffs-index-2026): 182,280 H-1B and PERM employers, 2,621,107 certified cases, and 52,709 WARN layoff notices across 35 states.
* [US Corporate Aviation and Freight Fleets 2026](https://specstream.ai/blog/us-corporate-aviation-and-freight-fleets-2026): 14,876 FAA corporate aircraft fleets (80,464 aircraft) and 2,226,654 active FMCSA motor carriers.
* [US Medical Device Manufacturers FDA GUDID 2026](https://specstream.ai/blog/us-medical-device-manufacturers-fda-gudid-2026): 5,292,224 FDA GUDID medical device records analyzed by manufacturer, class, and product code.
* [Global Business Registers UK France Australia Norway 2026](https://specstream.ai/blog/global-business-registers-uk-france-australia-norway-2026): 17,363,878 active corporate entities across Companies House, INSEE SIRENE, ABR, and Brønnøysund.
* [US Retail Chain Footprint and Franchise Index 2026](https://specstream.ai/blog/us-retail-chain-footprint-and-franchise-index-2026): 1,065,546 store locations across 1,451 brands and 2,657 SBA franchise directory brands.
* [EU DORA ICT Third Party Concentration Report 2026](https://specstream.ai/blog/eu-dora-ict-third-party-concentration-report-2026): 10,566 trust centers, 19,199 ICT vendors, and 118,620 vendor dependencies mapped with GLEIF LEI crosswalks.
* [Japan Corporate Registry (NTA) Structure Report 2026](https://specstream.ai/blog/japan-corporate-registry-nta-structure-2026): 5,056,687 active Japan NTA corporations by prefecture, Kabushiki Kaisha vs Godo Kaisha classification, and English name disclosure.
* [Germany Handelsregister Corporate Landscape Report 2026](https://specstream.ai/blog/germany-handelsregister-corporate-landscape-2026): 2,234,670 active German Handelsregister entities by Bundesland, legal form (GmbH, e.V., GmbH & Co. KG, UG, AG), and Amtsgericht court.
* [USPTO Corporate Trademarks Analysis 2026](https://specstream.ai/blog/uspto-corporate-trademarks-2026-analysis): 8,940,446 live USPTO corporate trademark case files by status, entity type, and Nice goods/services class.
* [Global Food Products and Open Food Facts Barcodes 2026](https://specstream.ai/blog/global-food-products-openfoodfacts-barcodes-2026): 4,577,858 Open Food Facts EAN/UPC products by country, Nutri-Score grade, NOVA group, and labels.
* [Global Web Link Graph Distribution Report 2026](https://specstream.ai/blog/web-link-graph-202m-domain-authority-distribution-2026): 202,279,453 live web domains analyzed by authority tier, TLD, referring domains, and top authority leaders.
* [Global Scientific Publishing 80M OpenAlex Works 2026](https://specstream.ai/blog/global-scientific-publishing-80m-openalex-works-2026): 80,130,137 OpenAlex CC0 scholarly works analyzed by open access status, work type, research field, language, and citations.
* [USPTO Granted Corporate Patents 2026](https://specstream.ai/blog/uspto-granted-patents-corporate-assignees-2026): 7,911,763 granted US corporate patents analyzed by patent type, US vs foreign corporate assignees, top assignees, and claims count.
* [Nordic, Baltic, and Singapore Open Corporate Registers 2026](https://specstream.ai/blog/nordic-baltic-singapore-open-corporate-registers-2026): 1,999,231 live corporate entities compared across Norway Brreg (703K), Singapore ACRA (483K), Finland PRH (465K), and Estonia RIK (348K).

## Connect

**Connect an agent:** `https://api.specstream.ai/mcp` (Streamable HTTP, also in the [official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=ai.specstream) as `ai.specstream/specstream`). Setup for each client: [specstream.ai/docs/mcp](https://specstream.ai/docs/mcp).

**Pay per call, no account:** one search or one page read can be paid in USDC with [x402](https://docs.x402.org). Terms and an example of each call: `https://api.specstream.ai/.well-known/x402`. Both routes are verified with settled payments on PayAPI Market: [Search API](https://payapi.market/api/specstream-search-api) · [Extract API](https://payapi.market/api/specstream-extract-api).

[![Add to Replit](https://replit.com/badge?caption=Add%20to%20Replit)](https://replit.com/integrations?mcp=eyJkaXNwbGF5TmFtZSI6IlNwZWNTdHJlYW0iLCJiYXNlVXJsIjoiaHR0cHM6Ly9hcGkuc3BlY3N0cmVhbS5haS9tY3AifQ==)

| Install | For |
| --- | --- |
| `pip install specstream-client` | Python, plus the `specstream` command |
| `npm i @specstream/sdk` | TypeScript and Node |
| `npm i @specstream/ai-sdk` | Vercel AI SDK tools |
| `pip install langchain-specstream` | LangChain tools and a retriever |
| `pip install llama-index-tools-specstream` | LlamaIndex |
| `pip install crewai-specstream` | CrewAI |
| `pip install specstream-haystack` | Haystack |
| `pip install specstream-mcp-stdio` | MCP clients that only start local servers |

Plugins for Claude Code, Cursor, VS Code, OpenCode, OpenClaw, Pi, Kiro and Grok Build, the n8n node and a GitHub Action live in [specstream-tools](https://github.com/specstream/specstream-tools).

New accounts start with $2 of free credit, enough for 2,000 fast searches, and need no card. [Website](https://specstream.ai) · [Docs](https://specstream.ai/docs) · [Pricing](https://specstream.ai/pricing) · [support@specstream.ai](mailto:support@specstream.ai)

[![SPONSORED BY E2B FOR STARTUPS](https://img.shields.io/badge/SPONSORED%20BY-E2B%20FOR%20STARTUPS-ff3001?style=for-the-badge&labelColor=black)](https://e2b.dev/startups)

## Related data and plans

* Side by side: [SerpApi alternative](https://specstream.ai/alternatives/serpapi), [Exa alternative](https://specstream.ai/alternatives/exa), [Tavily alternative](https://specstream.ai/alternatives/tavily), [Firecrawl alternative](https://specstream.ai/alternatives/firecrawl)
* Open samples with DOIs: [SpecStream tools](https://zenodo.org/records/23904369) and [Open Web Authority 100K](https://zenodo.org/records/24798026)
* API reference, quickstarts and the MCP server: [specstream.ai/docs](https://specstream.ai/docs)
* Every request ready to run in Postman: [SpecStream Public Workspace](https://www.postman.com/specstream) (including Google Custom Search 2027 Drop-In and Live Datasets API collections)
* Free live lookup tools (no signup): [FDA Medical Device Lookup](https://specstream.ai/tools/fda-medical-device-lookup), [EPA Facility Lookup](https://specstream.ai/tools/epa-facility-lookup), [Subprocessor Checker](https://specstream.ai/tools/subprocessor-checker), [Google CSE Migrator](https://specstream.ai/tools/google-cse-migrator)
* Ready datasets searched in plain words: [dataset finder](https://specstream.ai/tools/dataset-finder)
* Current offers: [specstream.ai/deals](https://specstream.ai/deals)
* Monthly plans: Starter $49, Growth $199 and Scale $499, each fee paid back as API credit; Enterprise from $2,500 a month. Every new account starts with $2 of credit, no card: [specstream.ai/pricing](https://specstream.ai/pricing)
