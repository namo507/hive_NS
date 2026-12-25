# Hive · A guided tour of an AI agent runtime

How does a request for a weekly technology briefing become an HTML report with sources? In Hive, three nodes pass the work along. The first turns a conversation into a research brief. The second gathers articles. The third writes the report and returns a file the reader can open.

This fork of [Aden’s Hive framework](https://github.com/aden-hive/hive) uses the included [Tech News Reporter](examples/templates/tech_news_reporter/) to explain how an agent’s goal, tools and execution graph fit together. The framework, examples and original documentation are the work of Aden and the Hive contributors.

[Developer guide](docs/developer-guide.md) · [Architecture](docs/architecture/README.md) · [Demo](https://www.youtube.com/watch?v=XDOG9fOaLjU) · [Original README for this version](https://github.com/aden-hive/hive/blob/f36add83f00e0bdbd8e2dcdf7c405b75bb68c22f/README.md)

[简体中文](docs/i18n/zh-CN.md) · [Español](docs/i18n/es.md) · [हिन्दी](docs/i18n/hi.md) · [Português](docs/i18n/pt.md) · [日本語](docs/i18n/ja.md) · [Русский](docs/i18n/ru.md) · [한국어](docs/i18n/ko.md)

## Trace one request through the graph

```mermaid
flowchart TD
    A["Reader requests a briefing"] --> B["Intake asks about topics"]
    B -->|research_brief| C["Research reads sources and checks article links"]
    C -->|articles_data| D["Compile the HTML report"]
    D -->|report_file| E["Present the report to the reader"]
    F["Goal criteria and constraints"] -.-> C
    F -.-> D
```

Open the [agent definition](examples/templates/tech_news_reporter/agent.py) alongside the [node definitions](examples/templates/tech_news_reporter/nodes/__init__.py). The agent sets targets such as five or more articles, at least three topics and a source URL for every story. The two graph edges advance on success. The nodes describe how to do the work and name the data each stage needs.

| Stage | What crosses the boundary | What to inspect |
| --- | --- | --- |
| Intake | `research_brief` | A client-facing node collects the reader’s preferences. It has no external tools. |
| Research | `articles_data` | The node uses `web_scrape` to read selected publications and check story links. Its instructions call for titles, dates, topics, URLs and short summaries. |
| Compile | `report_file` | The final node can save and append content, then offer the finished file to the reader. |

If a briefing looks polished but contains a broken link, the first place to inspect is the article data passed to the compiler. That separates a problem in source collection from a mistake in the HTML. The quality targets describe what to check in the finished report.

## Under the example

- **Graph and state.** The [graph specification](core/framework/graph/edge.py) describes nodes, entry points and transitions. [GraphExecutor](core/framework/graph/executor.py) runs the graph, evaluates edges and records execution results. The [runtime](core/framework/runtime/) manages shared state and event delivery.
- **Tool access.** The [template configuration](examples/templates/tech_news_reporter/mcp_servers.json) starts an MCP server over standard input and output. Follow the [server entry point](tools/mcp_server.py) into the [tool implementations](tools/src/aden_tools/tools/). Each node declares the subset of tools it can call.
- **Human input.** [Client-facing nodes](docs/key_concepts/graph.md#human-in-the-loop) let the graph pause for a response. The [event bus](core/framework/runtime/event_bus.py) and [execution streams](core/framework/runtime/execution_stream.py) show how runtime events reach consumers.
- **Failure handling.** The [retry tests](core/tests/test_executor_max_retries.py) register a deliberately unreliable node. One case sets `max_retries=2`, fails once and checks that the second attempt succeeds. This isolates the executor’s behavior from the variability of a live model.

## Run a focused check

The [workspace](pyproject.toml) uses `uv` with separate `core` and `tools` packages. With Python 3.11 or later and `uv`, run the executor test from the repository root.

```sh
cd core
uv run python -m pytest tests/test_executor_max_retries.py -q
```

For an interactive session, return to the root and review [quickstart.sh](quickstart.sh) or [quickstart.ps1](quickstart.ps1). Setup installs dependencies and configures the local environment, model provider and credential storage. The web frontend requires Node.js 20 or later. See [getting started](docs/getting-started.md), [configuration](docs/configuration.md) and the [self-hosting guide](https://docs.adenhq.com/getting-started/quickstart).

Select **Try a sample agent** in the interface and choose the reporter. A useful first brief asks for a week of technology news across three topics. Compare the resulting links and dates with the original sources. A live run requires model access and makes external requests.

### Codex CLI

The [MCP configuration](.codex/config.toml) declares the servers for this checkout. The [skill links](.agents/skills/) point to the shared definitions. Review the server commands and required credentials before starting a session. The [contributor notes](docs/contributing-lint-setup.md#codex-cli) describe the entry point.

### Cursor IDE support

The [Cursor configuration](.cursor/mcp.json) and [skill links](.cursor/skills/) expose the same project tools in the editor. The [repository rules](.cursorrules) describe code style and linting expectations.

## Continue exploring

The [template collection](examples/templates/) contains agent implementations. The [recipes](examples/recipes/) describe workflows. For the framework’s design rationale, read about [goals](docs/key_concepts/goals_outcome.md), [worker agents](docs/key_concepts/worker_agent.md) and [agent evolution](docs/key_concepts/evolution.md).

For current project activity, see [Aden](https://adenhq.com), [upstream documentation](https://docs.adenhq.com/), [releases](https://github.com/aden-hive/hive/releases), the [roadmap](docs/roadmap.md) and [community](https://discord.com/invite/MXE49hrKDk). Follow the [contribution guide](CONTRIBUTING.md) and [security policy](SECURITY.md) when reporting issues.

Hive is distributed under the [Apache License 2.0](LICENSE).
