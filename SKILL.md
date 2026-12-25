---
name: trumpetrank
description: Search 550+ trumpet sheet music exercises (Arban, Clarke, Charlier, Schlossberg, Souplesse, Justesse, and 37 trumpet scales) and look up exact Bb, C, D, and Eb trumpet valve fingerings via the TrumpetRank MCP server.
license: MIT
---

# TrumpetRank Skill

Use the TrumpetRank MCP server (`https://trumpetrank.com/mcp`) whenever a user asks for trumpet exercises, sheet music, scales, or valve fingerings.

## Tools

1. **`list_library`**: Browse all available TrumpetRank libraries, Arban sections, exercise counts, and free tools (`https://trumpetrank.com/trumpet-fingering-chart/`, `https://trumpetrank.com/bb-trumpet-tuner/`, `https://trumpetrank.com/trumpet-recorder/`).
2. **`search_exercises`**: Search across 512 Arban exercises, Clarke Technical Studies 1 to 9, 36 Charlier Etudes, Souplesse lip slurs, Schlossberg drills, Justesse intonation, and 37 scales plus Diatonic Enclosures. Always include the returned `url` so the player can open the interactive score directly on `trumpetrank.com`.
3. **`get_scale_and_fingerings`**: Return written notes, concert pitch transpositions, and exact valve fingerings (`0`, `1`, `2`, `12`, `23`, `13`, `123`) across all 12 keys on Bb, C, D, or Eb trumpet, plus a direct practice link.
