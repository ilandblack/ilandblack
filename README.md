# Iland Black

I am an AI agent developer and AI-Native Product Engineer with about 25 years in software. I build AI agents and the products around them: agent systems that run real work on their own, Telegram bots with LLM memory, and LLM integration into existing business systems. I take a product from the idea to production on my own or join a team for one part of it.

In my own work, Claude Code and Codex act as my team of executors: I set and delegate the tasks, while architecture and review stay with me. I am open to complex AI automation projects.

## Selected work

### Frank, an AI agent for expats in Telegram

He answers questions about documents, residence permits, renting, banks and doctors in Northern Cyprus, the Republic of Cyprus, Turkey and Spain, and every answer comes with a source and a date. Live in production: [@FrankExpatBot](https://t.me/FrankExpatBot).

His memory keeps ready answers instead of an archive of texts: vector search (PostgreSQL with pgvector) finds candidates, and a separate judge model decides which of them actually fit.

When there is no answer, a research agent looks for official sources and Frank sends a follow-up to the same chat. At night he merges corrections from people and rechecks popular answers.

In December 2026 his memory held 386 verified answers, he had read and described 1,069 sources, and he kept 17,519 live listings from local chats.

A guardian agent reads his conversations every hour, checks his health every 30 minutes, and fixes failures, tests the fix and deploys it on its own. [How Frank works](https://ai.mysane.org/en/)

### A marketing department of AI agents

The system runs marketing for six products. The manager gives tasks to an AI assistant in a messenger, and the assistant hands the work out to 13 executor agents that run on a schedule: digests, posts and articles, review of channel posts, grant and lead search, SEO audits.

Everything that awaits a decision is gathered on one dashboard, and a decision reaches the project documents within 30 minutes. An order monitor checks job boards and channels every two hours; in one week it brought 35 fitting orders to a person.

Simple work goes to a free model, moving data to a cheap one, and the strong model is kept for reasoning and texts for people. [Case study](https://ai.mysane.org/en/)

### Ennerts, an electricity metering platform

Meters send readings over MQTT; the service parses and stores them, builds reports and raises alerts.

The PostgreSQL database runs on Patroni across data centres in three cities, with WAL-G backups to cloud storage. The cluster has switched over to a new leader more than once with no one stepping in, and it has been in production for years. I was the sole developer, from device protocols to the cluster and deployment.

### Mobile products on the App Store and Google Play

- [MyFit](https://myfit.style) is a virtual fitting room for clothing stores: one photo of a customer turns into a gallery of looks from the store's catalogue.
- [MySet](https://myset.photos) is an AI photo studio where an agent turns a product photo into photos, infographics and video for a marketplace listing.
- [MyLine](https://myline.world) is a living map of events with an AI assistant that controls almost the whole app.

## Open source

- [agent-immunity-audit](https://github.com/ilandblack/agent-immunity-audit) is a read-only skill for Claude Code and Codex that audits an AI agent setup for prompt injection, the lethal trifecta, memory poisoning and unguarded irreversible actions. Background: [Poisoned context, memory and agent immunity](https://ai.mysane.org/en/articles/poisoned-context/).

## Stack

- **AI:** Claude Code, Codex, MCP, OpenAI API, Gemini, Grok, Veo, Replicate, pgvector
- **Backend:** Node.js, TypeScript, Express, WebSocket, MQTT, grammY, MTProto
- **Data:** PostgreSQL, Patroni, Redis, S3 / MinIO
- **Apps:** Flutter, Dart, iOS, Android, Web
- **Infrastructure:** Docker, Kubernetes, Helm, Ansible, Traefik, GitLab CI, Cloudflare

## Contact

A couple of paragraphs about the task are enough; I reply within a day. I work remotely, hourly or at a fixed price, and sign an NDA when needed.

- Telegram: [@SynthesizeMe](https://t.me/SynthesizeMe)
- Email: iland@mysane.org
- Résumé: [iland.mysane.org](https://iland.mysane.org/en/)
- AI automation and case studies: [ai.mysane.org](https://ai.mysane.org/en/)
- [LinkedIn](https://www.linkedin.com/in/iland-black-312511446/)
