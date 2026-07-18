# Bouc.io

An opinionated, source-available reference implementation of a cloud-native platform and a working
AI assistant, wired together end to end on Kubernetes: GitOps delivery, service mesh, identity,
observability, LLM inference, agent orchestration, and long-term memory.

Built by one person, on evenings and weekends, as a learning sandbox. It works, but it is not a
product and it is not production-ready out of the box. Fork it, break it, harden it.

## Start Here

- **Why this exists:** [Why I'm Open Sourcing Bouc.io](https://martincote.ca/blog/012-why-i-am-open-sourcing-boucio.html)
- **Run it locally:** [getting-started](https://github.com/bouc-io/getting-started)

## What's Inside

| Area | Repositories |
|---|---|
| GitOps root | [fluxcdboucio](https://github.com/bouc-io/fluxcdboucio) reconciles everything below |
| Platform add-ons | [cert-manager](https://github.com/bouc-io/cert-manager), [istio](https://github.com/bouc-io/istio), [keycloak](https://github.com/bouc-io/keycloak), [oauth2-proxy](https://github.com/bouc-io/oauth2-proxy), [external-dns](https://github.com/bouc-io/external-dns), [external-secrets](https://github.com/bouc-io/external-secrets) |
| Observability | [prometheus](https://github.com/bouc-io/prometheus), [grafana](https://github.com/bouc-io/grafana), [opentelemetry](https://github.com/bouc-io/opentelemetry), [kiali](https://github.com/bouc-io/kiali), [metrics-server](https://github.com/bouc-io/metrics-server), [datadog](https://github.com/bouc-io/datadog) |
| LLM inference | [ollama-chart](https://github.com/bouc-io/ollama-chart) serves open-weight models on-cluster |
| AI agent | [agent-api-server](https://github.com/bouc-io/agent-api-server) (planner/executor loop, tools, SSE), [monochrome-agent-ui](https://github.com/bouc-io/monochrome-agent-ui), [agent-cli](https://github.com/bouc-io/agent-cli) |
| Memory | [memory-api-server](https://github.com/bouc-io/memory-api-server) (pgvector), [memory-distiller](https://github.com/bouc-io/memory-distiller), [monochrome-memory-ui](https://github.com/bouc-io/monochrome-memory-ui) |
| Admin and portal | [admin-api-server](https://github.com/bouc-io/admin-api-server), [monochrome-admin-ui](https://github.com/bouc-io/monochrome-admin-ui), [portal-api-server](https://github.com/bouc-io/portal-api-server), [monochrome-portal-ui](https://github.com/bouc-io/monochrome-portal-ui) |
| Chatbot (legacy) | [chatbot-api-server](https://github.com/bouc-io/chatbot-api-server), [monochrome-chatbot-ui](https://github.com/bouc-io/monochrome-chatbot-ui): the predecessor of the agent stack |
| Web | [monochrome-web-ui](https://github.com/bouc-io/monochrome-web-ui), [web-chart](https://github.com/bouc-io/web-chart) |
| Docs | [getting-started](https://github.com/bouc-io/getting-started), [postman-setup](https://github.com/bouc-io/postman-setup) |

Each service also ships its Helm chart (`*-api-chart` / `*-chart` repos). The full inventory and the
reasoning behind it are in the blog post above.

## License

Everything here is published under the
[Elastic License 2.0](https://www.elastic.co/licensing/elastic-license): use, copy, modify, and
self-host freely, but do not offer it to third parties as a hosted or managed service.

## Contact

Questions, something broken, or a piece you found useful? Open an issue on the relevant repo, or
reach out: [blog](https://martincote.ca) · [LinkedIn](https://www.linkedin.com/in/martincote) ·
[Mastodon](https://mastodon.online/@MartinCote)
