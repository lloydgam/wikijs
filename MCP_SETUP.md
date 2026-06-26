# Connecting Wiki.js to the MCP Server

This guide covers how to connect this Wiki.js instance to the
[wiki-js-mcp](https://github.com/AiraGayleFS/wiki-js-mcp) server.

The MCP server lives in a **separate repo** — this guide covers only the
integration steps from the Wiki.js side (getting an API key and confirming
the connection works).

---

## Prerequisites

- This Wiki.js instance is running (`docker compose up -d`)
- You have cloned and set up the wiki-js-mcp repo separately

---

## Step 1 — Generate a Wiki.js API Key

1. Open Wiki.js at `http://localhost` (or whichever port you mapped)
2. Log in as an admin
3. Go to **Administration → API Access**
4. Click **Generate New API Key**
5. Give it a name (e.g. `mcp-server`) and set expiry as needed
6. Copy the token — you will not be able to see it again

---

## Step 2 — Configure the MCP Server

In your wiki-js-mcp repo, open the `.env` file and set:

```env
WIKIJS_API_URL=http://localhost
WIKIJS_TOKEN=your_jwt_token_here
```

> If you changed the port in this repo's `docker compose`, update
> `WIKIJS_API_URL` to match (e.g. `http://localhost:3000`).

---

## Step 3 — Test the Connection

From the wiki-js-mcp repo, run the connection test.

**On Linux/macOS:**
```bash
./test-server.sh
```

**On Windows (Git Bash or WSL):**

The `.sh` files may have Windows-style line endings (CRLF) if cloned on
Windows, which causes a `bad interpreter` error. If this occurs, fix with:

```bash
sed -i 's/\r//' test-server.sh
bash test-server.sh
```

Or run the Python script directly:
```bash
python src/wiki_mcp_server.py
```

---

## Step 4 - Configure Your Editor
 
There are two ways to do this:
 
**Option A — Cursor Settings UI**
Open Cursor → **Settings** → **Features** → **MCP** → click **Add new MCP server**
and fill in the command and args fields. Cursor writes the config file for you.
 
**Option B — Edit the config file manually**
Open `/your/path/.cursor/mcp.json` in any text
editor (Notepad, VS Code, Cursor itself, etc.) and add the block below. If
the file does not exist yet, create it. If it already has other MCP servers,
add the `wikijs` entry inside the existing `mcpServers` object.
 
### Linux / macOS
 
```json
{
  "mcpServers": {
    "wikijs": {
      "command": "/your/path/to/wiki-js-mcp/start-server.sh"
    }
  }
}
```
 
Replace `/your/path/to/wiki-js-mcp/` with the absolute path to where you
cloned the repo.
 
### Windows (WSL)
 
```json
{
  "mcpServers": {
    "wikijs": {
      "command": "wsl",
      "args": [
        "/mnt/c/your/path/to/wiki-js-mcp/start-server.sh"
      ]
    }
  }
}
```
 
Replace `/mnt/c/your/path/to/wiki-js-mcp/` with the WSL path to your
clone. Windows paths map like this: `C:\foo\bar` → `/mnt/c/foo/bar`.
 
> **Why WSL on Windows?** The MCP server uses `.sh` scripts and Python in
> a Linux environment. On Windows, neither `bash` nor `python` will
> resolve correctly from the editor's shell — WSL bridges this by running
> the command inside your Linux subsystem transparently.
 
---

## Troubleshooting

### Wiki.js not reachable from MCP server

- Confirm `docker compose up -d` is running: `docker compose ps`
- Check the port in your `.env` matches `docker-compose.yml`
- Try `curl http://localhost/graphql` — you should get a JSON response

### API key rejected (401 errors)

- Confirm the key was copied in full (no trailing spaces)
- Confirm the key has not expired in the Wiki.js admin panel
- Confirm `WIKIJS_TOKEN` (not `WIKIJS_API_KEY`) is the variable name used
  in the version of the MCP server you cloned

### Shell scripts fail on Windows

See the CRLF fix in Step 3. All `.sh` files in the MCP repo may need this
fix if cloned on Windows.

### Database or container issues

```bash
# View logs
docker compose logs wiki
docker compose logs db

# Full reset (deletes all Wiki.js data)
docker compose down -v
docker compose up -d
```

---

## What Lives Where

| Concern | Repo |
|---|---|
| Wiki.js instance, Docker setup | This repo (`lloydgam/wikijs`) |
| MCP server, tool definitions | `AiraGayleFS/wiki-js-mcp` |
| API key | Generated in Wiki.js admin, stored in MCP `.env` |
| Editor config | `~/.cursor/mcp.json` or VS Code settings |
