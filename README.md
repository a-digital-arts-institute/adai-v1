# A(DAI) — A Digital Arts Institute

**Shared cultural infrastructure for the digital arts.**

A(DAI) connects works, people, practices, exhibitions, and histories while keeping track of who contributed each connection and what supports it. Its first layer, the **Digital Arts Commons**, is a public knowledge graph: a shared record that artists, curators, galleries, institutions, researchers, and collectors can explore and contribute to.

The question behind it is simple: **who says this, on what basis, and how can someone respond?** A(DAI) calls this *provenance of meaning*: keeping a cultural claim connected to its source, its contributor, its history, and the replies it receives.

**Status:** closed beta, operated by the founding team. The [whitepaper](https://digitalartsinstitute.io/whitepaper) sets out the thinking behind the project, what works today, and what is still ahead.

**[Explore](https://digitalartsinstitute.io/) · [Whitepaper](https://digitalartsinstitute.io/whitepaper) · [Contribute](https://digitalartsinstitute.io/contribute) · [Run locally](#run-locally) · [Architecture](ARCHITECTURE.md)**

## What this looks like

Nguyen Wahed was among A(DAI)'s first contributors, bringing its programme into the commons. The gallery's contribution connects its exhibitions and fairs with the artists involved, and each relation shows who contributed it.

![Nguyen Wahed Gallery in the field view, linked to its exhibitions, fairs, and represented artists. The selected relation, Paris Photo 2024, reads: claimed by 2 sources, Nguyen Wahed and aurèce vettier.](docs/images/nguyen-wahed-gallery-graph.webp)

*[Nguyen Wahed's programme](https://digitalartsinstitute.io/field/institution/nguyen-wahed-gallery) in the field view. The selected relation is claimed by two sources: Nguyen Wahed and aurèce vettier.*

Other contributions show how that shared record becomes a place for exchange. Chiara Canali contributed *Synthetic Histories*, an exhibition she curated, and recorded Auriea Harvey's participation. From his own archive, aurèce vettier contributed *Liminal Territories*, a group exhibition in which he and Harvey both took part.

![Panel A: Synthetic Histories in the field view, linked to Chiara Canali, Auriea Harvey, the venues, other artists, and works. A selected relation reads: attested by Chiara Canali.](docs/images/synthetic-histories-graph.webp)

![Panel B: Liminal Territories in the field view, linked to aurèce vettier, Auriea Harvey, and the other participants. The selected relation to Auriea Harvey reads: participated in, attested by aurèce vettier.](docs/images/liminal-territories-graph.webp)

*<strong>A:</strong> [Synthetic Histories](https://digitalartsinstitute.io/field/project/synthetic-histories), contributed by Chiara Canali. <strong>B:</strong> [Liminal Territories](https://digitalartsinstitute.io/field/project/liminal-territories), contributed by aurèce vettier. In each panel the selected relation shows its contributor.*

Both contributions name Auriea Harvey, so the two exhibition histories now meet on her page. On her claimed page, she replied to each participation relation with the note "I confirm this."

![Diagram: Chiara Canali and aurèce vettier each contributed a relation recording Auriea Harvey's participation in an exhibition. Harvey's reply, "I confirm this", responds to each relation separately.](docs/images/contributions-and-replies.webp)

*Two contributions and two replies. Each relation keeps its contributor, and Harvey's reply attaches to the relation it addresses.*

![Panel A: the top of Auriea Harvey's page, with her name, the line claimed by @auriea-harvey, and an image of her work The Mystery.](docs/images/auriea-harvey-page.webp)

![Panel B: the start of her shows list. Liminal Territories and Synthetic Histories are each followed by the note "I confirm this", signed @auriea-harvey.](docs/images/auriea-harvey-replies.webp)

*<strong>A:</strong> [Auriea Harvey's page](https://digitalartsinstitute.io/practitioner/auriea-harvey), claimed by @auriea-harvey. <strong>B:</strong> the start of her shows list, where her notes appear beside the relations contributed by Canali and aurèce vettier.*

Here the accounts agree. Harvey's replies address her participation in these exhibitions; they do not imply approval of every other statement in either record. Someone reading later can follow what was contributed, by whom, and how the artist responded.

## Why A(DAI)?

Digital art's knowledge lives across studios, archives, code, catalogues, platforms, and conversations. Websites disappear, platforms close, and works become detached from the conditions in which they were made. A(DAI) helps connect these scattered records while preserving their sources and perspectives.

*A canon, not the canon.* An artist's account and a curator's reading can offer different perspectives on the same work. A(DAI)'s commitment is to keep those perspectives recognisable and give people ways to question or respond to them. The first reply tools are in use; the policies around them are still being written.

## Who says what?

A(DAI) distinguishes between records, people's accounts, and machine suggestions:

| Kind | Example | What supports it |
|---|---|---|
| Documentary record | A work appeared in an exhibition | A catalogue, institutional record, or other source |
| Personal account | An artist identifies an influence on their practice | The artist's attributed testimony |
| Machine-derived pattern | Two works appear visually similar | A comparison made by a model |

Who contributed a claim, what supports it, and whether the artist agrees with it are different questions. Someone contributing a museum record stands behind their use of that source; they are not speaking on the artist's behalf. A(DAI)'s commitment is to make these differences visible.

A source can also support one claim without supporting another. A gallery page may establish its exhibition history without establishing an artist's private intention. Attribution makes a claim accountable; it does not automatically make it true.

AI can help organise sources, prepare proposals, and surface patterns. Its similarity suggestions and suggested concept labels are marked as machine-derived and kept separate from what people contribute. Visual resemblance alone cannot establish influence, intention, or artistic response. The similarity pipeline does not generate those claims; in website intake, influence and response proposals require an answered contributor question.

Keeping these distinctions clear depends on both the software and the people using it. Beta is testing the safeguards, contribution guidance, and review process together.

## Contribute

**A(DAI) is in closed beta.** Anyone can ask to take part, and the founding team accepts contributors one by one while a trusted network forms. We intend to widen contribution beyond invitation as review responsibilities, contributor rights, and dispute procedures are tested and published.

**The primary way to contribute is to [submit a website](https://digitalartsinstitute.io/contribute).** Start with a portfolio, exhibition page, or another public source.

1. **Ask for access.** Enter your email on the contribution page. Once the founding team accepts the request, you receive a sign-in link.
2. **Paste a URL.** An AI assistant reads the page and prepares a draft.
3. **Review the proposals.** Edit, accept, or reject additions and answer questions.
4. **Confirm what to submit.** Your accepted additions form a batch with a receipt you can inspect.

The reading agent cannot publish to the graph. New contributors' submissions go to curator review; trusted contributors' approved additions may publish directly. This publication setting is called a **trust tier**. Contributor approval and curator review are separate steps, and both routes retain attribution and support correction.

You can also use **[adai-contribute](SKILL.md)** through an AI assistant with a personal access token. It helps prepare existing material or a correction for your review and approval. A simpler [signal form](https://digitalartsinstitute.io/contribute/signal) needs no account; each signal is published only after a curator accepts it.

### Claim your page and reply

A person, collective, or institution described in the record can claim their page. A claim connects an account to the page, adds a badge and a handle such as `@name`, and lets the claimant follow what is added about them, with email notifications. An invited claim is immediate; any other claim goes to a curator. Claiming identifies who is speaking. It does not imply agreement with every claim on the page or grant control over other people's accounts.

A claimant can add context to a relation, contest it, or object to a contribution that is still in review. Any contributor can add a **reading** of a relation: a labelled, attributed interpretation that sits beside it.

## Current status

The working system includes public profiles and the field view, website contribution drafts, receipts, curator review, an assistant contribution API, claimable pages with handles and email notifications, replies and readings, and public record exports. **Stewards—the people responsible for reviewing and maintaining the record—** have tools to revoke contributions, retire records, and replace outdated relations while preserving a history of the change.

The service runs as **one instance operated by the founding team**. A public change feed lets anyone pull the public record into their own database and keep it current; private material stays out. Exchange in both directions between independent A(DAI) databases is not implemented. Coverage is partial: inclusion is not a ranking of artistic importance, and absence is not a judgment.

Beta is testing whether people can contribute, understand the result, correct mistakes, and find a reason to return. Still ahead: a route for contributors to request withdrawal and follow the response, appeals, published rules for how trusted status is earned or lost, verification rules for estates and shared practices, and partner stewardship. Review policies and the support needed to sustain this work remain open questions.

The generative [field interface](https://digitalartsinstitute.io/field), designed by **Pixel Symphony**, offers one changing view of the commons. The public API makes the graph available for other research tools and artistic interfaces.

## For developers

### Run locally

**Running locally requires a copy of the database; this repository does not provide a standalone demo dataset.** Obtain a development copy from a maintainer, or pull the public record from the live service as described under [Public sync](CLAUDE.md#public-sync--fork-the-commons). See [operator guidance](CLAUDE.md) for database access and environment setup.

With Node.js 22.5 or later and `adai.db` in the repository root:

```bash
npm install
npm run dev
```

The server runs at `http://localhost:8080`.

To try website intake locally, configure the server and worker environment described in the [URL intake specification](docs/URL-INTAKE-SPEC.md), then run:

```bash
just intake-dev
```

### Architecture at a glance

The main TypeScript/Express application serves the website and APIs and manages a SQLite database with CR-SQLite extensions. A separate worker reads websites and prepares drafts. It never opens the graph database or publishes directly to it.

```mermaid
flowchart TD
    A[Contributor submits a website] --> B[Agent prepares a draft]
    B --> C[Contributor reviews and confirms]
    C --> D{Publication route}
    D -->|New contributor| E[Curator review]
    D -->|Trusted contributor| F[Shared graph]
    E -->|Approved| F
    F --> G[Profiles, field view, and public API]
```

D3 and Canvas power the visualisation; Embeddings support similarity discovery, using Gemini by default or an open-weights model through any OpenAI-compatible endpoint. Fly.io hosts the application, Cloudflare R2 stores mirrored images, and Litestream replicates the database to a separate private backup bucket.

**Deployments are code-only.** The live database persists on its volume. There is no reseed-from-JSON path and no database baked into the Docker image.

See **[Architecture](ARCHITECTURE.md)** for the components, data model, contribution paths, storage, and longer-term direction.

### Public API

| Endpoint | Purpose |
|---|---|
| `GET /api/stats` | Current graph counts |
| `GET /api/graph` | Public graph |
| `GET /api/graph/:slug` | A record and its immediate connections |
| `GET /api/graph/:slug/component` | Its wider connected component |
| `GET /:type/:slug/data` | Individual record export |
| `GET /api/sync/info` | Public change feed: format, schema, and current version |
| `GET /api/sync/changes` | Changes since a cursor, for keeping a copy current |

Authenticated contribution routes and permissions are documented in the [contributor contract](SKILL.md) and [URL intake specification](docs/URL-INTAKE-SPEC.md). Deployment and maintenance commands are in [operator guidance](CLAUDE.md).

## Team

- **Iri** — strategy, editorial, source curation, and the value framework for agents.
- **JB** — market development, artist relations, and field conversations.
- **Gio** — backend architecture, CR-SQLite, protocol, and public data infrastructure.
- **Piyush** — frontend, visual identity, and graph visualisation.

## Licensing

A(DAI) is licensed by layer:

- **Code:** [Apache License 2.0](LICENSE).
- **Knowledge graph and documentation:** [Creative Commons Attribution-ShareAlike 4.0](LICENSE-DATA).
- **Artwork images:** excluded from these licences. Rights remain with the artists and other rights holders. Display in A(DAI) does not grant permission to reuse an image.

The knowledge commons and the artworks it describes have different rights.
