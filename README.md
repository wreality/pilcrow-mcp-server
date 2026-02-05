# Pilcrow MCP Server

An [MCP (Model Context Protocol)](https://modelcontextprotocol.io/) server that allows AI assistants like Claude to interact with a Pilcrow instance through its GraphQL API. Built on [Apollo MCP Server](https://www.apollographql.com/docs/apollo-mcp-server).

## Prerequisites

- A running Pilcrow instance (e.g., via Lando at `https://pilcrow.lndo.site`)
- A Pilcrow user account with a Sanctum API token

## Setup

### 1. Install Apollo MCP Server

**macOS / Linux:**

```bash
curl -sSL https://mcp.apollo.dev/download/nix/latest | sh
```

**Windows (PowerShell):**

```powershell
iwr 'https://mcp.apollo.dev/download/win/latest' | iex
```

Verify the installation:

```bash
apollo-mcp-server --version
```

### 2. Clone this repository

```bash
git clone https://github.com/MESH-Research/pilcrow-mcp.git
cd pilcrow-mcp
```

### 3. Generate a Sanctum API token

Ask your Pilcrow administrator for a token, or generate one yourself if you have access to the Pilcrow backend:

```bash
lando artisan tinker --execute="echo App\Models\User::first()->createToken('mcp')->plainTextToken;"
```

This outputs a token like `4|pUMEDXV6srxkJmWLbTCd9vuFvLw5ht3jnmyaW9Lr59ca2c79`.

### 4. Create your local config

Copy the template and add your token:

```bash
cp config.yaml config.local.yaml
```

Edit `config.local.yaml` and replace `YOUR_TOKEN` with your Sanctum token:

```yaml
headers:
  Authorization: "Bearer 4|pUMEDXV6srxkJmWLbTCd9vuFvLw5ht3jnmyaW9Lr59ca2c79"
```

If your Pilcrow instance is at a different URL, also update the `endpoint` value.

> **Note:** `config.local.yaml` is gitignored. Never commit your API token to version control.

### 5. Configure your AI client

Choose the setup that matches your client below.

---

## Claude Desktop

Add the following to your `claude_desktop_config.json`:

**macOS:** `~/Library/Application Support/Claude/claude_desktop_config.json`
**Windows:** `%APPDATA%\Claude\claude_desktop_config.json`
**Linux:** `~/.config/Claude/claude_desktop_config.json`

```json
{
  "mcpServers": {
    "pilcrow": {
      "command": "apollo-mcp-server",
      "args": ["/absolute/path/to/pilcrow-mcp/config.local.yaml"],
    }
  }
}
```

Replace `/absolute/path/to/pilcrow-mcp/config.local.yaml` with the actual absolute path to your config file.

> **Windows users:** Use forward slashes or escaped backslashes in the path:
> `"C:/Users/yourname/pilcrow-mcp/config.local.yaml"` or `"C:\\Users\\yourname\\pilcrow-mcp\\config.local.yaml"`

Restart Claude Desktop after saving the config.

## Claude Code

From the root of this repository, create a `.mcp.json` file:

```json
{
  "mcpServers": {
    "pilcrow": {
      "type": "stdio",
      "command": "apollo-mcp-server",
      "args": ["/absolute/path/to/pilcrow-mcp/config.local.yaml"],
    }
  }
}
```

Or register it via the CLI:

```bash
claude mcp add pilcrow -s project -- apollo-mcp-server /absolute/path/to/pilcrow-mcp/config.local.yaml
```

> **Important:** The paths in `config.local.yaml` for `schema.path` and `operations.paths` are resolved relative to the **working directory** where the server is launched, not relative to the config file. If you place `.mcp.json` in a different project, use absolute paths in your `config.local.yaml`:
>
> ```yaml
> schema:
>   source: local
>   path: "/absolute/path/to/pilcrow-mcp/schema.graphql"
>
> operations:
>   source: local
>   paths:
>     - "/absolute/path/to/pilcrow-mcp/operations/"
> ```

---

## Available Tools

Once connected, your AI assistant will have access to the following tools:

### Queries

| Tool | Description |
|------|-------------|
| `GetCurrentUser` | Get the authenticated user's profile and roles |
| `SearchUsers` | Search for users by name or email |
| `GetUser` | Get a specific user by ID |
| `ListPublications` | List all publications with optional filters |
| `GetPublication` | Get detailed information about a publication |
| `ListSubmissions` | List all submissions with pagination |
| `GetSubmission` | Get submission details including content and assigned users |
| `GetSubmissionComments` | Get all inline and overall comments for a submission |

### Mutations

| Tool | Description |
|------|-------------|
| `CreateSubmissionDraft` | Create a new draft submission for a publication |
| `UpdateSubmission` | Update a submission's title, status, or comments |
| `UpdateSubmissionContent` | Update the content body of a submission |
| `InviteReviewer` | Invite a reviewer to a submission by email |
| `InviteReviewCoordinator` | Invite a review coordinator to a submission by email |
| `CreatePublication` | Create a new publication |
| `UpdatePublication` | Update an existing publication |

---

## Troubleshooting

### "Failed to connect" in Claude Code

Run `/mcp` in Claude Code to check connection status. Common causes:

- **Wrong config path:** Ensure the path in `.mcp.json` or `claude_desktop_config.json` is an absolute path to `config.local.yaml`.
- **Relative path resolution:** If the schema or operations files can't be found, switch to absolute paths in `config.local.yaml` (see note above).
- **Missing binary:** Run `apollo-mcp-server --version` to confirm it's installed and on your PATH.

### "Unauthenticated" errors

- Verify your token works by testing the GraphQL endpoint directly:
  ```bash
  curl -H "Authorization: Bearer YOUR_TOKEN" \
       -H "Content-Type: application/json" \
       -d '{"query":"{ currentUser { name } }"}' \
       https://pilcrow.lndo.site/graphql
  ```
- Tokens may expire or be revoked. Generate a new one if needed.

### ANSI escape sequences / garbled output (Windows)

Add `logging.filepath` to your `config.local.yaml` to redirect server logs to a file instead of stderr:

```yaml
logging:
  filepath: "/path/to/apollo-mcp.log"
```

---

## Updating the Schema

If the Pilcrow GraphQL schema changes, regenerate the local schema file:

```bash
lando artisan lighthouse:print-schema > schema.graphql
```

## Security

- **Never commit API tokens** to version control. Use `config.local.yaml` (gitignored).
- Tokens can be revoked from Pilcrow's user settings or by an administrator.
- Each developer should generate their own token tied to their user account.
