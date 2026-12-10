# Discord Activities & Tutorials Guide Agent

Image Processing - 12th Lab Quiz

This is an agent that helps with building Discord Activities and following the Discord developer tutorials. It uses RAG over the discord-api-docs repo and it has 2 tools:

- `search_discord_docs(query)` - searches the Activities guides (`developers/activities/**/*.mdx`) and the Tutorials (`developers/tutorials/*.mdx`)
- `get_time(timezone)` - returns the current date and time

Everything runs locally with Ollama, the LLM is `qwen3:14b` with temperature 0. The code is in `Filopater_221005930.ipynb`, I ran it on Colab (just Run all, it installs ollama, pulls the models and clones the docs repo).

## 1. Chunking

I split each file on the `## ` headings, so every chunk is one section of the page. Some sections were too long, so if a section is more than 3000 characters I split it again on `###`.

I chose this because the docs are already organized in sections and each section is about one thing (like "Using External Resources" or "Configure your app"). Fixed size chunks would cut code blocks and steps in the middle.

Some other things:
- `#` lines inside code blocks are skipped, they are shell comments not headings
- chunks with 50 characters or less are removed (empty headings)
- each chunk starts with the page title, e.g. `[Configuring App Metadata for Linked Roles]`, because a section alone usually doesn't say which tutorial it's from. The file path is saved in `metadata["source"]`

I ended up with 145 chunks from 18 files.

## 2. Chunk cleaning

Before embedding I clean the text with `clean()`:

- remove the YAML frontmatter at the top of the file. It's just page settings, not content (I read the `title` from it first)
- remove the `import ...` lines, these are JSX imports for snippets/icons
- remove markdown images `![...](/images/...)` since the path doesn't help text search (images are used in bonus 1)
- relative links like `[text](/developers/...)` become just `text`. These links don't work outside the docs site and the model was printing them as broken links. Full links (like github) are kept
- `<Card title="X">`, `<Accordion title="X">` and `<Step title="X">` become `**X**` so the title stays
- all other component tags (`<Note>`, `<Warning>`, `</Card>` ...) are removed but the text inside them stays
- lines like `DISCORD_TOKEN: value` are changed to `DISCORD_TOKEN=value`. The linked roles tutorial writes the .env variables with `:` and the model was copying it like that
- extra empty lines are removed

## 3. Embedding model

`nomic-embed-text` from Ollama. It runs locally and works well with technical English text.

## 4. Vector DB

Chroma with cosine distance (`"hnsw:space": "cosine"`). It returns the top 5 chunks.

## 5. Sample questions and the retrieved context

Top 5 chunks for each question (file + section). The full text is printed in the notebook.

**"My embedded web app inside Discord gets blocked by the browser's Content Security Policy whenever it tries to fetch data from my external backend API. Why is this happening and how do I fix it?"**
1. activities/building-an-activity.mdx - Calling external resources from your activity
2. activities/development-guides/networking.mdx - Security Considerations
3. activities/development-guides/user-actions.mdx - Open External Link
4. activities/development-guides/networking.mdx - Using External Resources
5. activities/how-activities-work.mdx - intro

**"What is the Gateway Close Event code for Invalid Shard, and can you reconnect?"**
1. tutorials/hosting-on-cloudflare-workers.mdx - Code deep dive
2. activities/development-guides/networking.mdx - Security Considerations
3. activities/development-guides/user-actions.mdx - Open Invite Dialog
4. activities/development-guides/multiplayer-experience.mdx - Preventing unwanted activity sessions
5. activities/how-activities-work.mdx - Activity Lifecycle

None of these are related. The gateway close codes are in `developers/topics/opcodes-and-status-codes` which is not in the folders we were asked to index, so the agent should say it can't find it.

**"What are Linked Roles in Discord?"**
1. tutorials/configuring-app-metadata-for-linked-roles.mdx - intro
2. tutorials/configuring-app-metadata-for-linked-roles.mdx - Trying it out
3. tutorials/configuring-app-metadata-for-linked-roles.mdx - Running your app
4. tutorials/configuring-app-metadata-for-linked-roles.mdx - Registering your metadata schema
5. tutorials/using-community-invites.mdx - Role Granting Invite Example

**"Give me the .env variables needed for the Linked Roles tutorial"**
1. tutorials/configuring-app-metadata-for-linked-roles.mdx - Configure your app (this one has the .env)
2. tutorials/configuring-app-metadata-for-linked-roles.mdx - intro
3. tutorials/configuring-app-metadata-for-linked-roles.mdx - Trying it out
4. tutorials/configuring-app-metadata-for-linked-roles.mdx - Running your app
5. activities/building-an-activity.mdx - Fetch Your OAuth2 Credentials

The date question and "Hi" don't use the docs so I didn't search them.

## 6. The agent

The graph:

```
START -> agent -> tools -> agent -> END
```

- `agent` node: qwen3:14b with the 2 tools bound and a system prompt
- `tools` node: `ToolNode([search_discord_docs, get_time])`
- `tools_condition` goes to `tools` if the model called a tool, otherwise END
- `InMemorySaver` checkpointer so each thread remembers the conversation (needed for turn 2 of the linked roles question)

In the system prompt I tell the model to search the docs for every new Discord question, answer only from the search results, say "I could not find this in the Activities and Tutorials docs." if the answer isn't there, always use `get_time` for the date, and answer greetings without tools. At first the model didn't search again in follow up questions, so I added in the prompt and in the tool docstring that old search results aren't enough for a new question.

![graph](graph.png)

## 7. Agent traces

**CSP question (docs only)**
- tool: `search_discord_docs` - query: `Content Security Policy embedded web app fetch external backend API`
- answer: the CSP blocks the Activity from calling external resources directly, so the requests have to go through the Discord proxy (set up a proxy in the frontend to call the backend, from "Calling your backend server from your client"), and the Embedded App SDK handles the communication with Discord.

**Gateway Invalid Shard (docs only)**
- tool: `search_discord_docs` - query: `Gateway Close Event code for Invalid Shard reconnect`
- answer: "I could not find this in the Activities and Tutorials docs."
- this is what I expected since it's not in the indexed docs, and the agent didn't make up an answer.

**"What's today's date?" (time only)**
- tool: `get_time` - timezone: `Africa/Cairo` -> `Thursday 10 December 2026, 17:56:25`
- answer: "Today's date is Thursday, 10 December 2026."

**Linked Roles (both tools, same thread)**

Turn 1: "What are Linked Roles in Discord?"
- tool: `search_discord_docs` - query: `Linked Roles`
- answer: linked roles need the user to connect a 3rd party service and meet some criteria (verified account, stats, followers...). The app defines role connection metadata and needs an OAuth2 flow with the `role_connections.write` scope. Source: tutorials/configuring-app-metadata-for-linked-roles.mdx

Turn 2: "Give me the .env variables needed for that tutorial, with a comment header containing today's date."
- tool: `get_time` - timezone: `Africa/Cairo`
- the variables come from the "Configure your app" chunk that the search in turn 1 already returned (it's in the thread history)
- answer:
```
# Generated on 10 December 2026

DISCORD_CLIENT_ID=<your OAuth2 client Id>
DISCORD_CLIENT_SECRET=<your OAuth2 client secret>
DISCORD_TOKEN=<your bot token>
DISCORD_REDIRECT_URI=https://<your-project-name>.glitch.me/discord-oauth-callback
COOKIE_SECRET=<random generated UUID>
```

**"Hi, what can you help me with?" (no tool)**
- no tools called
- answer: it can help with Discord developer questions (activities, linked roles, cloudflare workers, user-installable apps, community invites), .env setup and the current time.

## Bonus

**1. CLIP images**

I collected all the images that the Activities and Tutorials .mdx files use (both `![]()` and `<img src alt>`), 45 images. SVGs are converted to PNG with cairosvg and transparent images get a white background. I embedded them with `clip-ViT-B-32` and saved them in a second Chroma collection (`discord_images`, cosine) with the alt text and source file.

Example: searching `"popup asking to open an external link"` gives `/images/activities/external-link-modal.png` first (distance 0.678), which is the "Hold up" popup from user-actions.mdx.

**2. FastAPI**

`POST /ask` takes `{"question": ..., "thread_id": ...}` and returns the answer and the tools that were called:

```
{'answer': 'Linked Roles in Discord are a type of role that ...',
 'tools_called': [{'tool': 'search_discord_docs', 'args': {'query': 'Linked Roles'}}]}
```

**3. Live API tool**

`get_discord_status()` calls `https://discordstatus.com/api/v2/summary.json` and returns the current status and incidents.

"Is Discord down right now?" -> calls `get_discord_status` -> `Status: All Systems Operational. Active incidents: none`
![graph with the status tool](graph_bonus.png)
