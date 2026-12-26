# Open Brain

Save a decision in plain English. Find it months later by describing the problem, then follow the links back to the notes that informed it.

I built Open Brain as a [Model Context Protocol (MCP) server](src/index.ts) that combines search by meaning with explicit connections between notes. Search helps when you forget the wording. A link records *why* two thoughts belong together.

## An example with fictional notes

| Step | What you ask your assistant to do |
| --- | --- |
| Capture | Save “The hall echoes when the room is empty.” |
| Decide | Save “Test heavy curtains before buying acoustic panels.” |
| Connect | Link the second note to the first with `follows_up`. |
| Recall | Search for “sound problems at the venue” and show the linked decisions. |

## What the server exposes

| Task | Tools |
| --- | --- |
| Save or revise a note | `capture_thought`, `append_thought`, `update_thought` |
| Find and read notes | `semantic_search`, `search_by_metadata`, `list_recent`, `get_thought` |
| Connect notes | `link_thoughts`, `get_linked`, `unlink_thoughts` |
| Summarise the collection | `stats` |
| Permanently remove a note | `delete_thought` |

You can filter by people, topics, type, dates and context. Set `work` or `personal` explicitly when the distinction matters. Otherwise the classifier infers a label and tends to classify technical notes as work.

## Where the data goes

The server talks to its MCP client over standard input and output. It sends note text to OpenAI for embeddings and to Claude on AWS Bedrock to extract people, topics, note type and action items. Semantic searches send the query to OpenAI for embedding too.

Supabase PostgreSQL stores the original notes, extracted fields and 1,536-dimensional vectors. The [schema](src/db/schema.sql) uses pgvector for similarity search and a separate table for directional links. Work and personal labels are filters within the same database.

## Setup

You need Node.js 20+, pnpm, a Supabase project with pgvector, an OpenAI API key and AWS credentials with Bedrock access.

```bash
pnpm install
pnpm build
```

Use [the environment example](.env.example) as a checklist. Supply these variables to the server process through your environment or a secret manager. The program reads the process environment directly.

```text
SUPABASE_DB_URL    # PostgreSQL connection string (transaction pooler, port 6543)
OPENAI_API_KEY     # For text-embedding-3-small
AWS_REGION         # Region with access to your Bedrock model
AWS_ACCESS_KEY_ID
AWS_SECRET_ACCESS_KEY
BEDROCK_MODEL_ID   # Optional, defaults to us.anthropic.claude-sonnet-4-6
```

With `SUPABASE_DB_URL` set, create the tables, indexes and trigger.

```bash
pnpm setup-db
```

### Register with Claude Code

Configure the environment above for the MCP process, then register the compiled entry point using its absolute path.

```bash
claude mcp add -s user open-brain -- node /path/to/open_brain/dist/index.js
```

Try capturing the fictional notes above and listing recent thoughts before using real data.
