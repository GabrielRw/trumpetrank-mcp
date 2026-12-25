# TrumpetRank MCP Server

Public, stateless Model Context Protocol (MCP) server for [TrumpetRank](https://trumpetrank.com), connecting AI assistants (Claude, Cursor, ChatGPT, Gemini CLI, and custom agents) to a catalog of 550+ interactive trumpet exercises and exact valve fingerings.

* **Remote Endpoint:** `https://trumpetrank.com/mcp`
* **Transport:** Streamable HTTP (JSON RPC 2.0)
* **Authentication:** None (free, read only, no API key required)
* **Documentation:** [https://trumpetrank.com/mcp/](https://trumpetrank.com/mcp/)
* **Discovery Card:** [https://trumpetrank.com/.well-known/mcp.json](https://trumpetrank.com/.well-known/mcp.json)

## Tools

### `list_library`
Browse all available TrumpetRank sheet music libraries, all 19 Arban sections with exact exercise counts, free practice tools, and canonical URLs.

### `search_exercises`
Search across 550+ trumpet exercises with accent folding and musical synonym matching:
* **Arban's Complete Conservatory Method (512 exercises across 19 sections):** First Studies, Syncopation, Dotted Rhythms, Fanfare Rhythms, 6/8 Studies, Legato, Intervals, Chromatic, Ornaments, Gruppetto, Trills, Arpeggios, Dominant & Diminished 7ths, Cadenzas, Triple Tonguing, Double Tonguing, Art of Phrasing, Characteristic Studies, and all 12 Celebrated Fantasies & Airs Variés (including Carnival of Venice and Fantaisie Brillante).
* **Clarke Technical Studies (Studies 1 to 9)**
* **Charlier 36 Transcendental Etudes**
* **Souplesse (Lip Slurs)** across all 7 valve positions
* **Schlossberg Daily Drills Excerpts** (#31, #13, #15)
* **Justesse (Drone Intonation)**
* **Trumpet Scales (37 scales across 12 keys + Diatonic Enclosures)**

### `get_scale_and_fingerings`
Return written notes, concert pitch transpositions, and exact valve fingerings (`0`, `1`, `2`, `12`, `23`, `13`, `123`) for any scale across 12 keys on Bb, C, D, or Eb trumpet, along with a direct link to practice it interactively on TrumpetRank.

## Quick Setup

### Claude Code
```bash
claude mcp add --transport http trumpetrank https://trumpetrank.com/mcp
```

### Cursor / Claude Desktop / Generic MCP Client
```json
{
  "mcpServers": {
    "trumpetrank": {
      "url": "https://trumpetrank.com/mcp"
    }
  }
}
```

### Example Test via `curl`
```bash
curl -s -X POST https://trumpetrank.com/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

## License

MIT
