# Open data on AI tools and AI agents

One JSON file per AI tool and AI agent, with facts taken from what each vendor publishes: category, pricing type, platforms,
deployment, API and SDK access, sign-in options and links. Updated weekly from the [Intelloro](https://intelloro.com)
directory. Licence: CC BY 4.0. A field that is missing means the vendor's pages did not state it; it is not a "no".

## A sample

Ten items from the data (a blank or "not stated" value means the vendor did not state it):

| Type | Name | Category | Pricing | API access | MCP |
|---|---|---|---|---|---|
| tool | [Cursor](https://intelloro.com/tools/cursor) | coding | FREEMIUM | PUBLIC | yes |
| tool | [Stability AI](https://intelloro.com/tools/stability-ai) | image-generation | FREEMIUM | PUBLIC | no |
| tool | [Webflow AI](https://intelloro.com/tools/webflow-ai) | no-code | FREEMIUM | PUBLIC | not stated |
| tool | [BuildShip](https://intelloro.com/tools/buildship) | agent-builders | FREEMIUM | PUBLIC | yes |
| tool | [Akkio](https://intelloro.com/tools/akkio) | data-analytics | ENTERPRISE | PUBLIC | not stated |
| agent | [Sierra](https://intelloro.com/agents/sierra) | customer-support | ENTERPRISE | not stated | yes |
| agent | [Ada](https://intelloro.com/agents/ada) | customer-support | ENTERPRISE | PUBLIC | yes |
| agent | [Manus](https://intelloro.com/agents/manus) | autonomous | FREEMIUM | PUBLIC | yes |
| agent | [Intercom Fin Agent](https://intelloro.com/agents/intercom-fin-agent) | customer-support | PAID | PUBLIC | yes |

## One item

`tools/cursor.json`, shortened to a few fields (the real file has more):

```json
{
  "schemaVersion": 1,
  "type": "tool",
  "slug": "cursor",
  "name": "Cursor",
  "url": "https://intelloro.com/tools/cursor",
  "tagline": "Cursor is your coding agent for building ambitious software",
  "category_id": "coding",
  "pricing_type": "FREEMIUM",
  "platforms": [
    "DESKTOP",
    "WEB",
    "CLI",
    "SLACK",
    "MOBILE"
  ],
  "deployment_type": "HYBRID",
  "mcp_compatible": true,
  "auditLogs": true,
  "developerAccess": {
    "api": {
      "access": "PUBLIC",
      "type": "REST"
    }
  }
}
```

## Get all of it in one file

```
https://github.com/ai-tools-and-agents/data/releases/latest/download/intelloro-data.json
```

Also available as JSON Lines, with a JSON Schema and checksums: see [All items in one file](#all-items-in-one-file) below.

## What is in here

- `tools/<slug>.json` and `agents/<slug>.json` — one file per live item, with a `url` to its page on intelloro.com.
- A field that is missing means the vendor's pages did not state it. It is not a "no".
- Not in this repo: privacy and compliance details, scores, model details, integrations, and the source sentence
  and check date behind each fact. Those are on the item's page on intelloro.com after a free sign-in.

## All items in one file

A new [release](../../releases) is published in every week where the data changed. Each one has:

- `intelloro-data.json`: every tool and agent from this repo on that date in one file. This name never changes, so the
  link `https://github.com/ai-tools-and-agents/data/releases/latest/download/intelloro-data.json` always gives the newest.
  `intelloro-data-<date>.json` is the same file under a dated name.
- `intelloro-data.jsonl`: the same items, one per line.
- `item.schema.json`: the type of every field (JSON Schema). It is also kept in [`schema/`](schema/).
- `SHA256SUMS.txt`: to check the files.

They hold exactly the fields the item files hold, nothing more. Downloading one file also avoids GitHub's limit on many
separate requests.

```js
// Node 18+ or a browser
const res = await fetch("https://github.com/ai-tools-and-agents/data/releases/latest/download/intelloro-data.json")
const data = await res.json()
console.log(data.items.filter((item) => item.pricing_type === "FREE").map((item) => item.name))
```

One item only: `https://raw.githubusercontent.com/ai-tools-and-agents/data/main/tools/<slug>.json`
(or `agents/<slug>.json`).

## We can be wrong — help us fix it

We are a small team working with AI, so mistakes happen and data goes out of date. When you find one and send
the vendor's own page with the exact sentence, you fix it for everyone who relies on this data. A person reads
every correction before anything changes.

<!-- Same wording as src/lib/constants/corrections-message.ts in the Intelloro app. Change both together. -->

## How to suggest a correction

1. Open a new issue and choose **Data correction**.
2. Give the item (its Intelloro slug), the field and the correct value.
3. Link a page on the vendor's **own** website (or a government / standards register such as fda.gov or iso.org)
   and paste the **exact sentence** from it. Forums, blogs, share links and other directories are not accepted.
4. A bot reads that page and comments whether the sentence is on it. A person then reviews it; only an approved
   correction changes the data, and every change is recorded with its source.

You can also use **"Suggest a correction"** on any tool or agent page on intelloro.com.

## Who runs this

<!-- Same wording as MAINTAINED_BY in src/lib/constants/community-commitment.ts in the Intelloro app. Change both together. -->

This data is started and maintained by Intelloro (intelloro.com), a directory of AI tools and AI agents. Intelloro plans to carry sponsors and ads in the future; they will always be labelled, and no sponsor can buy or change the data here. How decisions are made: [GOVERNANCE.md](GOVERNANCE.md).

## Why we do this

<!-- Same wording as src/lib/constants/community-commitment.ts in the Intelloro app. Change both together. -->

Intelloro is built for the community: to help people choose AI tools and agents on facts. We do not work to promote any product or to put any product down. No one can pay us to change a fact, a score or a place in a list.

In the future we plan to earn money from sponsors and ads. Sponsored places will always be labelled "Sponsored", and they will never change a fact or a score.

Every fact and every score, from the data to the scoring, follows the same published methodology. Our checks are partly automated and we are human, so mistakes can happen. They will not come from anyone's money or anyone's bias, and when we find one we fix it.

If you think something is wrong, please don't just say we are wrong: show us. Send the vendor's own page and the exact sentence, and we will check it and fix it. We are grateful to everyone who helps make this data more accurate.

## How to cite

Use the "Cite this repository" link on this page (it reads `CITATION.cff`), or credit
"Intelloro (intelloro.com)" with a link to the item page.

## License

Data: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). If you use it, credit
"Intelloro (intelloro.com)" with a link to the item page.

## Security

Please report a security problem privately: see [SECURITY.md](SECURITY.md).
