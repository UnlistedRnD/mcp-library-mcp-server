# MCP Library MCP server

<!-- mcp-name: io.mcplibrary/mcp-library -->

<!-- Directory badges: add only badges that Martin has approved. -->

MCP Library is a library of MCP servers, MCP clients and agent skills, by Unlisted R&D. Visitors can browse by type or subject, search and filter listings, and copy install commands for their MCP client. Automatic checks look at every listing, and a person looks when something is unclear. The shelf score, from 0 to 100, says how ready a server is for an AI, using published rules. New projects launch every day at midnight UTC, and members vote on their order.

Makers can list, claim and translate their projects, and launch new releases. Listing a project is free, with optional paid options for faster reviews, extra releases and marked promotion. Payment never changes votes, rank or score. Makers can also run a free audit of their MCP server and manage their listings from an AI assistant through the free MCP Library MCP server. Visitors can also read guides and articles, write reviews, and subscribe to the weekly newsletter. The site is available in 15 languages.

This repository contains the documentation and directory metadata for the official remote MCP server of MCP Library. The server is hosted by MCP Library; this repository does not contain its source code.

| | |
| --- | --- |
| Endpoint | `https://www.mcplibrary.io/mcp` |
| Transport | Streamable HTTP |
| Authentication | OAuth |
| Price | Free |
| Registry name | `io.mcplibrary/mcp-library` |

## Connect

MCP Library requires an OAuth sign-in. In your browser, sign in to MCP Library with your email and the 6-digit code sent to it, then choose what the assistant may do. There is no API key to copy. The assistant can change things only if you allow it; otherwise it can only read. You can end the connection at any time under Connections in your account.

### Claude (web and desktop)

1. Open Connectors in Claude on the web or in Claude Desktop. A connector added to your account is used by both.
2. Choose Add, then Add custom connector.
3. Enter MCP Library as the name, paste `https://www.mcplibrary.io/mcp` and choose Continue.
4. Choose OAuth as the way to sign in, then Add, Connect.
5. Sign in in your browser and choose what the assistant may do.

The Free plan allows one custom connector. On Team and Enterprise, an owner adds the connector first.

### Claude Code

```bash
claude mcp add --transport http mcp-library https://www.mcplibrary.io/mcp
```

Start Claude Code, type `/mcp` and choose `mcp-library` to sign in. Add `--scope user` to the command to use the server in all folders.

### Cursor (now Grok Build)

[Add to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=mcp-library&config=eyJ1cmwiOiJodHRwczovL3d3dy5tY3BsaWJyYXJ5LmlvL21jcCJ9)

Or add this to `~/.cursor/mcp.json` for all projects, or to `.cursor/mcp.json` for one project:

```json
{
  "mcpServers": {
    "mcp-library": {
      "url": "https://www.mcplibrary.io/mcp"
    }
  }
}
```

Turn the server on and sign in. In the Grok Build terminal, you can run:

```bash
grok mcp add --transport http mcp-library https://www.mcplibrary.io/mcp
```

### VS Code

Run **MCP: Add Server** from the Command Palette, choose HTTP and enter `https://www.mcplibrary.io/mcp`.

To configure a workspace, add this to `.mcp.json` at the root of the workspace:

```json
{
  "mcpServers": {
    "mcp-library": {
      "type": "http",
      "url": "https://www.mcplibrary.io/mcp"
    }
  }
}
```

For the earlier editor-managed configuration, add this to `.vscode/mcp.json`:

```json
{
  "servers": {
    "mcp-library": {
      "type": "http",
      "url": "https://www.mcplibrary.io/mcp"
    }
  }
}
```

The same earlier configuration can be added from a Bash shell with:

```bash
code --add-mcp '{"name":"mcp-library","type":"http","url":"https://www.mcplibrary.io/mcp"}'
```

### Windsurf

Open Cascade's MCP menu and choose **Open MCP config file**. Add this to the file it opens, then refresh and sign in:

```json
{
  "mcpServers": {
    "mcp-library": {
      "serverUrl": "https://www.mcplibrary.io/mcp"
    }
  }
}
```

### Gemini CLI

Install this repository as an extension:

```bash
gemini extensions install https://github.com/UnlistedRnD/mcp-library-mcp-server
```

Or add the server directly:

```bash
gemini mcp add --transport http mcp-library https://www.mcplibrary.io/mcp
```

Then run `/mcp auth mcp-library` in Gemini CLI.

Manual configuration for `~/.gemini/settings.json`:

```json
{
  "mcpServers": {
    "mcp-library": {
      "httpUrl": "https://www.mcplibrary.io/mcp"
    }
  }
}
```

### ChatGPT

1. Open Plugins and choose +, then Add custom MCP server.
2. Enter MCP Library as the name. Paste `https://www.mcplibrary.io/mcp` under Connection.
3. Choose OAuth as the way to sign in, then I understand and want to continue, Create as a plugin.
4. Sign in in your browser and choose what the assistant may do.

Only on the web. OpenAI names the plans Business, Enterprise and Edu for this.

### Other clients

Add `https://www.mcplibrary.io/mcp` to any client that supports remote MCP servers with OAuth.

## Tools

| Tool | Access | Description |
| --- | --- | --- |
| `list_my_listings` | Read only | Lists the listings of the signed-in maker, with their state, the next step and how many languages have a text. |
| `get_listing` | Read only | Reads one own listing: all fields, the texts in the languages asked for, the state, the latest checks and the edit version that changes need. |
| `get_writing_rules` | Read only | Returns how texts of listings are written: lengths, required fields, what is refused, the 15 languages, the subjects and how to translate. |
| `list_open_texts` | Read only | Lists the languages in which a listing has no text or an old one. Returns the English text and, for up to 3 languages asked for, the guide and the present text. |
| `get_language_guide` | Read only | Returns how to write in one language: form of address, usual words, punctuation and typical mistakes. |
| `create_submission` | Changes data | Starts a draft for a new listing from a GitHub address, a name in the registry or an endpoint, or empty by hand. Nothing is public yet. |
| `update_listing` | Changes data | Changes facts of an own listing. Only fields you send change, but a list replaces the whole old list. |
| `set_listing_texts` | Changes data | Saves the texts of an own listing in up to 3 languages. Call it again for the rest. Show the English text to the maker first and save it after their yes: saving it says that a person has checked it. The answer says what was saved and what to look at again. |
| `restore_text` | Changes data | Brings back an earlier version of the text in one language. The present text stays among the versions. |
| `set_listing_pictures` | Changes data | Saves the logo and the pictures at the top of the page of an own listing from public https addresses: PNG, JPG or WebP. The pictures replace the whole old list. The answer says for each one whether it was saved. |
| `get_score_report` | Read only | Returns the shelf score of an own listing with every finding and how many points fixing it gains. |
| `run_audit` | Changes data | Starts an audit of an MCP server against the rules of the directories of Claude and ChatGPT. The result is ready after about a minute. |
| `get_audit` | Read only | Returns the result of an audit: what to fix, what to improve and why. |
| `list_reviews` | Read only | Lists what members wrote about an own listing, with rating and the maker's reply. The words of members are marked as such. |
| `reply_to_review` | Changes data | Publishes the maker's answer to a member review of an own listing. It replaces an earlier answer. Show the text to the maker first. |
| `list_my_tickets` | Read only | Lists the maker's tickets to the support of MCP Library, newest first, and who has to answer. New tickets and answers are written on the website. |
| `get_ticket` | Read only | Reads one of the maker's tickets with its newest messages. Links in them are left out and stand on its page. |
| `get_ownership_code` | Changes data | Returns the code that proves that a project belongs to the maker, and where to put it: a DNS record, a file on the website or in the repository, or a line in the package. |
| `check_ownership` | Changes data | Looks now for the DNS record, the file or the line with the ownership code. |
| `run_checks` | Changes data | Starts the first checks of an own listing, or repeats them after a repair, also for a page that is hidden because it did not work. While they run, the answer is their progress. |
| `check_link_back` | Changes data | Looks for the link to MCP Library on the maker's page. If it is found, the review becomes a priority: the listing goes to the front of the queue, and has its own color, a followed link and a launch day. The link has to stay. |
| `join_free_queue` | Changes data | Puts a checked listing into the free queue. The maker gives nothing for it: the review takes about a week, and the page is gray, with a nofollow link and without a launch day. A link back or a payment makes it a priority at any time. Ask the maker first. |
| `get_review_options` | Read only | Shows the three ways to a review of an own listing in every state: free, with a link back, or paid. With the HTML of the link, where it has to be, its rules and what is still needed first. |
| `claim_listing` | Changes data | Starts to take over a page that MCP Library added and that nobody owns. The maker then proves the ownership as for a new listing. Call it again for the same draft. |

The server also provides the prompt `translate_my_listing`, which helps write the texts of a listing in other languages.

The server cannot pay, delete, withdraw or hand over a listing, change your email address or your account, or write to support. Every change goes through the same checks as a change you make on the website.

## Links and support

- [MCP Library website](https://www.mcplibrary.io/en)
- [Connection guide](https://www.mcplibrary.io/en/connect)
- [Entry in the official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers/io.mcplibrary%2Fmcp-library/versions/1.1.0)
- [Privacy policy](https://www.mcplibrary.io/en/privacy)
- [Terms](https://www.mcplibrary.io/en/terms)
- Support: [hello@mcplibrary.io](mailto:hello@mcplibrary.io) or the [contact page](https://www.mcplibrary.io/en/contact)

Publisher: mountain explorer, s. r. o.

## License

The contents of this repository are available under the [MIT License](LICENSE). The hosted MCP Library service is a separate service.
