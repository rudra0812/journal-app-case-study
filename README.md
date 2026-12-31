# Journal · A calendar that grows with you

A writing app with two ways to revisit the same entries. The calendar answers “What did I write that day?” The garden shows how a writing practice develops over time.

![Three entries in seven days](docs/overview.svg)

## A week in Journal

Illustrative journey with fictional entries. No personal journal text is included.

| Monday | Tuesday | Wednesday | Thursday | Friday | Saturday | Sunday |
| --- | --- | --- | --- | --- | --- | --- |
| Seed | — | Sprout | — | — | Leaf | — |
| First entry | | Return | | | Reflect | |

The plant labels illustrate the garden metaphor. They do not specify an implemented growth formula.

## How an entry moves through the app

```mermaid
flowchart LR
  A[Sign in] --> B[Entry editor]
  P[Optional AI prompt] --> B
  B --> C[Saved entry]
  C --> D[Revisit by date]
  C --> E[Garden view]
  C --> F[Optional summary]
```

## Design decisions

| Need | Design response | What to check |
| --- | --- | --- |
| Start writing | An optional prompt alongside the editor | Can someone start with their own words? |
| Find a memory | Calendar navigation | Can a reader return to a specific day? |
| See progress | Entries contribute to a garden | Does returning after a gap still feel welcoming? |

## Implementation and limits

The React and TypeScript interface includes sign-in, editing, calendar navigation, a garden and optional AI prompts and summaries. A summary can lose nuance, so the original entry remains the reference for reflection.

This public case study describes the private application. The review questions are proposed usability checks. No user studies or retention results are claimed.
