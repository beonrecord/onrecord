# On Record

![On Record: your claims, confirmed by the people who'd know](images/banner.png)

**Your assistant reads the document. The people who'd know confirm it.**

A company says it has a signed contract with a water utility. Is it true? Usually you take their word for it, or you ask for a call. With On Record, someone at the utility answers one short question, and their yes sits next to the claim with their name, title, company and the date.

This page is for connecting your assistant to [On Record](https://beonrecord.com). It can save the claims it reads, draft the question for the person who'd know, and tell you what came back. You press send. Only the person asked can say yes.

## See how it works





https://github.com/user-attachments/assets/88c4a7e5-559d-4c8d-8fe0-85811c4327f1


From pasting the address to a customer's yes, in 38 seconds. No sound. The people and companies are made up.

## Connect

One address, on every plan, including Free:

```
https://beonrecord.com/mcp
```

You sign in to On Record in your browser and choose which rooms your assistant may open. There is no key to copy.

**Claude**: Settings, Connectors, Add custom connector, then paste the address.

**ChatGPT**: Settings, Apps, add a custom app (developer mode), then paste the address and choose OAuth sign-in.

**Claude Code**

```bash
claude mcp add --transport http onrecord https://beonrecord.com/mcp
```

Then run `/mcp`, pick onrecord and sign in.

<details>
<summary><b>Codex, Cursor, VS Code, Gemini CLI, Windsurf</b></summary>

**Codex**

```bash
codex mcp add onrecord --url https://beonrecord.com/mcp
codex mcp login onrecord
```

**Cursor**, in `~/.cursor/mcp.json`

```json
{ "mcpServers": { "onrecord": { "url": "https://beonrecord.com/mcp" } } }
```

**VS Code with GitHub Copilot**: Command Palette, MCP: Add Server, HTTP, then paste the address. Use it in Copilot Chat, in Agent mode.

**Gemini CLI**

```bash
gemini mcp add --transport http onrecord https://beonrecord.com/mcp
```

Then start `gemini` and run `/mcp auth onrecord`.

**Windsurf**, in its MCP config

```json
{ "mcpServers": { "onrecord": { "serverUrl": "https://beonrecord.com/mcp" } } }
```

</details>

## Try it

**You have a document of your own**

> Read this deck and save every claim that someone outside our company could confirm, with its page. Then draft the questions for our customers.

**Someone sent you one**

> Here is a seller's overview. Open a room about their company, save the claims about customers and contracts, and prepare a request asking the company to stand behind them.

**You're waiting on answers**

> What changed in my On Record rooms this week? Which claims still have nobody outside the company behind them?

**You're reading someone else's room**

> Ask the owner to get the Calder County Water contract confirmed.

## What you get back

Your assistant prepares the questions. They wait for you:

![Two questions ready to send, waiting for your click](images/ready-to-send.png)

When people answer, the record shows who said yes:

![A record with two confirmed claims, one waiting and one said](images/record.png)

*The companies and people in these pictures are made up.*

Every claim is in one of four states:

| State | What it means |
|---|---|
| **Confirmed** | The person who'd know said yes |
| **Said** | The company says so. Nobody outside has confirmed it |
| **Ahead** | It's scheduled and hasn't happened yet |
| **Open** | Someone said no, or it isn't settled |

## What your assistant can't do

- **Confirm a claim.** Only the person asked can, from their own inbox.
- **Send a question, request or invite outside the room.** Each waits until you approve and send it in On Record. It can take back a question you already sent, and that person gets a short note saying so.
- **See anyone else's email address.** People appear by name, title and company domain.
- **Open a room you didn't choose.** You pick the rooms when you connect, and can change them later. A room it opens for you is added.

Everything it does is listed in your account, and you can disconnect it at any time.

## The tools

<details>
<summary><b>All 26</b></summary>

| To do this | It uses |
|---|---|
| See your rooms and open one | `whoami` `list_rooms` `create_room` |
| Read a record and see what changed | `get_record` `whats_new` |
| Keep and organize files | `list_documents` `upload_document` `upload_link` `create_folder` `move_document` |
| Look something up in a file | `search_documents` `get_document_text` |
| Find the claims in a document | `read_document` `get_claims` `save_claims` |
| Save claims read somewhere else | `save_lines` `add_line` `list_captured` `put_lines_in_room` |
| Prepare questions, requests and invites | `questions_to_send` `prepare_questions` `prepare_put_on_record` `prepare_invite` `check_prepared` |
| Ask as a reader, or take a question back | `request_confirmations` `withdraw_question` |

</details>

## Prefer an API?

The same actions are available over REST. Make a key in your account, under Agents and API. The full description is in [openapi.json](https://beonrecord.com/api/v1/openapi.json).

## Links

- [How it works with assistants](https://beonrecord.com/agents)
- [Security: where files live and who can open them](https://beonrecord.com/security)
- [Someone asked you to confirm something?](https://beonrecord.com/references)
- Listed in the [MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=com.beonrecord/onrecord) as `com.beonrecord/onrecord`, and on [Glama](https://glama.ai/mcp/connectors/com.beonrecord/onrecord)

On Record is a hosted service, so there is nothing to install and its source code isn't in this repository. Something not working, or missing? Write to hello@beonrecord.com and a person will answer.
