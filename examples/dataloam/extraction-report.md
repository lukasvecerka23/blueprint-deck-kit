# Extraction report: DataLoam, how it works

Generated 2026-12-04 with Blueprint Deck Kit 0.7.3 from `examples/dataloam/diagram.config.yaml`. Output:
`examples/dataloam/index.html`.

## Sources read

Public sources only, read on 2026-12-04:

- https://www.dataloam.io/ (home page: hero, the AI demo, "The index that makes AI reliable", MongoDB, "Practical by
  default", the free-start notes)
- https://www.dataloam.io/pricing (Free and Pro plans)
- https://github.com/VPALGO-s-r-o/DataLoam#readme (the public README: features, supported databases, links)
- Linked install pages: the VS Code Marketplace and Open VSX listings (for their names and purpose only)

On purpose, the deck says nothing about how DataLoam is built: no internal services, hosting, third-party vendors,
endpoints or code. The config's `comments` ask for that.

## Structure

`confirm_structure` is false, so the structure was not confirmed before writing.

| Area | Why |
|---|---|
| Who uses it | 3 personas on the map (`personas.on_map: true`) |
| Get DataLoam | The website and the two extension stores; how people start |
| Database work in the editor | The database client: explorer, console, autocomplete, results, formatting |
| AI assistant | The chat in the editor, query fixing, adding context |
| DataLoam service | The online part: the AI and the account with its plan |
| Schema index | What DataLoam learns about your schema, kept on your machine |
| Your databases | Customer-owned (`boundary: customer`): the five supported databases |

There is no frame: the editor zones run on the user's machine and the service zone runs online, so a single frame
around "ours" would mislead.

## Inventory (id → source)

| id | source |
|---|---|
| website | dataloam.io, /docs, /pricing |
| market, openvsx | README "Links"; Marketplace and Open VSX listings |
| explorer | README "Work In The Editor"; the explorer shown on the home page |
| console | home page (query files tied to a database); pricing (saved queries, history) |
| autocomplete | README "Schema-Aware Autocomplete"; home page "LSP" |
| results | README "Export Results"; pricing (CSV, JSON) |
| format | README "Fast SQL Editing"; home page (SQL autoformatting, Vim mode, keyboard navigation) |
| chat, mention | home page AI demo; README "AI For Real Database Work" |
| fix | pricing (query fixing) |
| agent | pricing (schema-aware query agent, SQL and MongoDB help); home page demo |
| account, plans | home page ("Sign In", free AI trial, no registration); pricing |
| learn, docs, enums | home page "The index that makes AI reliable" (living documentation, enum detection, local by default) |
| pg, mysql, mssql, sqlite, mongo | README "Supported Workflows"; home page MongoDB section |

### Connection evidence

| connection | evidence |
|---|---|
| website → market → explorer, openvsx → explorer | download links on the website; README "Install" |
| explorer → console, autocomplete/format → console, console → results | README and home page feature descriptions |
| editor → your databases | README: "browse connected databases" |
| your databases → schema index, docs/enums → index, index → autocomplete | home page: "Index your schema locally", "feeds that context into the index" |
| chat → DataLoam AI → schema index, chat → console | home page demo: the AI lists tables, inspects them, then writes the query into the open file |
| AI → plans, account → plans | pricing: free AI trial, Pro for the query agent |

## Conflicts

None found between the three sources.

## Gaps

- No usage figures, customers or prices beyond the pricing page are shown. The 4.8 Marketplace rating is from the home
  page.
- Team plans are mentioned only as "contact us" on the pricing page.
- The personas are derived from the roles the website addresses (developers, people trying it for free, Pro
  subscribers), not from user research.

## Status evidence

The product is running (released extension, public pricing); `status` is off.

## Branding

From https://www.dataloam.io/: the logo (stacked bars with eyes, stored inline as SVG) and the site's code palette as
colours (primary `#79c0ff`, secondary `#7ee787`) on the `midnight` preset. Inline links in text fields are not
styled by the engine, so the links to dataloam.io live in the boxes' sources and the hero mentions it as text.

## Assumptions

- "Connects directly" from the editor to your databases follows from the README's description of browsing connected
  databases inside the editor.
- The free AI trial needs no account (home page: "No registration, no credit card"); the account comes in with Pro.
