[← All JurisAtlas Jurisdictions](https://github.com/jurisatlas) · [Unified Multi-Country Installer](https://github.com/jurisatlas/cli) · [English README](../README.md)

**Languages:** [English](../README.md) | [Français](README.fr.md) | [Deutsch](README.de.md) | **Lëtzebuergesch**

# Offiziell juristesch Recherche fir Ären KI-Assistent — Lëtzebuerg (`lu-legal-mcp`)

Dëse gratis Model Context Protocol (MCP) Server am Lies-Modus verbënnt Är KI-Applikatioun (Claude Desktop & Claude Code CLI, Cursor, VS Code (GitHub Copilot / Cline / Roo Code), Windsurf, Google Antigravity & Gemini CLI, LM Studio, OpenAI Codex CLI, and Continue.dev) direkt mat Legilux (`legilux.public.lu`) an de Jurisprudenz-Datebanke fir **Lëtzebuerg** (`justice.public.lu`).

**Gratis & Open Source (MIT) · Nëmme liesen op offizielle Portaler · Keng API-Schlësselen · Keen Zougrëff op perséinlech Fichieren · 1-Klick-Desinstallatioun**

---

## Einfach Installatioun (Ouni Programméieren, ouni ZIP)

> [!TIP]
> **1-Fichier Installateur (Keng ZIP-Extraktioun néideg):** Luet einfach déi eng Datei hei ënnen erof an duebelklickt drop — si luet automatesch all néideg Fichieren vu GitHub am Hannergrond erof a mécht den Installatiounsassistent op. De komplette ZIP (`<> Code` → `Download ZIP`) bleift optional disponibel.
> - **Windows:** [`Click_Here_To_Install_Windows.bat`](https://github.com/jurisatlas/lu-legal-mcp/raw/main/Click_Here_To_Install_Windows.bat)
> - **macOS:** [`Click_Here_To_Install_Mac.command`](https://github.com/jurisatlas/lu-legal-mcp/raw/main/Click_Here_To_Install_Mac.command)
> - Méi Länner gläichzäiteg? Benotzt den **[Unified Multi-Country Installer (jurisatlas/cli)](https://github.com/jurisatlas/cli)** oder **[jurisatlas-mcp](https://github.com/jurisatlas/jurisatlas-mcp)**.

1. **1 Fichier eroflueden:** Klickt op de Windows- (`.bat`) oder macOS-Link (`.command`) uewen (oder optional de komplette ZIP).
2. **Duebelklicken fir ze starten:** De Starter luet automatesch déi aktuell Fichieren vu GitHub erof a mécht den Installateur op.
3. **KI-Apps verbannen:** Iwwerpréift Är automatesch erkannt KI-Programmer (Claude Desktop & Claude Code CLI, Cursor, VS Code (GitHub Copilot / Cline / Roo Code), Windsurf, Google Antigravity & Gemini CLI, LM Studio, OpenAI Codex CLI, and Continue.dev), klickt op **Install to Selected AI Clients** a start Är KI-App nei.

**Hiwäis fir ChatGPT Desktop / Web & Claude Web:** Dës Apps benotzen eng Remote-HTTPS-MCP-URL (`--transport streamable-http`, kuckt ënnen).

### Verbindung iwwer MCP-Link oder JSON

- **1-Click Links & Claude `.mcpb`:** [jurisatlas.github.io](https://jurisatlas.github.io) (Cursor `cursor://`, VS Code `vscode:mcp/`, Claude Desktop `.mcpb`).
- **Local MCP JSON (`uvx`):** `lu-legal-mcp` via `https://github.com/jurisatlas/lu-legal-mcp/archive/refs/heads/main.zip` (see Developer Reference below; no Git required).
- **Remote HTTPS MCP (`https://.../mcp`):** `lu-legal-mcp --transport streamable-http --host 0.0.0.0 --port 8000` or 1-click deploy on FastMCP Cloud / Render via [`jurisatlas-mcp`](https://github.com/jurisatlas/jurisatlas-mcp).

<details>
<summary><b>Windows SmartScreen oder macOS Gatekeeper Warnung gesinn? (Normal & Sécher)</b></summary>

- **Windows (SmartScreen):** Klickt op **More info** → **Run anyway**.
- **macOS (Gatekeeper / Sequoia):** Maacht **System Settings → Privacy & Security** op a klickt op **Open Anyway**.

</details>

**Sécherheet & 1-Klick-Desinstallatioun:** Funktionéiert ausschliisslech am Lies-Modus a gräift net op perséinlech Fichieren zou. Fir ze läschen, maacht den Installateur erëm op a klickt op **Uninstall / Remove**.

---

## Direkt ausprobéieren: 3 Beispill-Ufroen

1. > Iwwerpréif d'Zitat `ECLI:LU:CASS:2024:10 or Legilux Mémorial A` an den offizielle Regëstere fir Lëtzebuerg a faass d'Haaptregel zesummen.
2. > Sich gülteg Gesetzer a Jurisprudenz fir Lëtzebuerg zu enger konkreter juristescher Fro mat offizielle Linken.
3. > Weis d'Geriichtshierarchie zu Lëtzebuerg fir en zivil- oder verwaltungsrechtleche Sträitfall a sich aktuell Urteeler vun der Cour d'appel.

---

## Geriichtsinstanzen an offiziell Quellen

| Instanz | Geriichter |
|:---|:---|
| **1. Instanz (Justices de paix, Tribunaux d'arrondissement & Tribunal administratif)** | 3 Justices de paix (Luxembourg, Esch-sur-Alzette, Diekirch), 2 Tribunaux d'arrondissement & Tribunal administratif |
| **2. Instanz (Cour d'appel & Cour administrative)** | Cour d'appel (Chambres civiles, commerciales, criminelles et sociales) & Cour administrative |
| **Cour de cassation & Cour constitutionnelle** | Cour de cassation (Cour supérieure de justice) & Cour constitutionnelle du Grand-Duché de Luxembourg |

- **Legilux Official Legislation Portal (legilux.public.lu - ELI):** [https://legilux.public.lu](https://legilux.public.lu) (`legilux.public.lu`, `chd.lu`)
- **JuCha / Justice.public.lu Base de Jurisprudence (Judiciaire, Administratif & Constitutionnel):** [https://justice.public.lu/fr/jurisprudence.html](https://justice.public.lu/fr/jurisprudence.html) (`justice.public.lu`, `legilux.public.lu`)

---

<details>
<summary><b>Technesch Referenz fir Entwéckler (6 MCP-Tools, 3 Prompts, uvx, manuelle JSON & Streamable HTTP)</b></summary>

### Standardized MCP Tools (6 Tools)

| Tool | Description |
|:---|:---|
| `search_legislation` | Searches enacted statutes, codes, regulations, and official gazettes in Luxembourg. Returns `source_tier` (`official_registry_api` vs `web_search_fallback`) and structured `warnings`. |
| `search_case_law` | Searches national jurisprudence and judicial archives for Luxembourg, tagging official API vs web fallback hits. |
| `search_tiered_court_decisions` | Filters case law by judicial instance (`first_instance`, `appellate_regional` — Court of Appeal & Administrative Court, `supreme_constitutional`) or a sub-portal key. |
| `list_court_hierarchy` | Returns the complete 3-tier court structure and official sub-portal keys for Luxembourg. |
| `get_legal_document_markdown` | Fetches full statutory or judgment text (HTML or `.pdf`) and converts it to clean paginated Markdown. |
| `verify_citation` | Verifies legal citations against live sources, returning `VERIFIED_OFFICIAL_RECORD` only for official registry API hits, `UNCONFIRMED_WEB_MATCH` for web fallback hits, or `NOT_FOUND`. |

### Built-in MCP Prompts (3 Native Prompts)

- `verify_citations_in_draft` — Extract and audit every Luxembourg citation in a legal brief, memo, or contract.
- `research_statute_and_precedent` — Research controlling statutes and multi-tier case law for a legal issue.
- `map_court_hierarchy` — Map the 3-tier court escalation path and locate appellate decisions.

### Run Directly with `uvx` (No Git Required)

```bash
uvx --from https://github.com/jurisatlas/lu-legal-mcp/archive/refs/heads/main.zip lu-legal-mcp
```

### Remote HTTPS / Streamable HTTP Mode (ChatGPT Desktop / Web & Claude Web)

```bash
uvx --from https://github.com/jurisatlas/lu-legal-mcp/archive/refs/heads/main.zip lu-legal-mcp --transport streamable-http --host 127.0.0.1 --port 8000
```

### Manual JSON Configuration

**Claude Desktop / Cursor / Windsurf / Antigravity / LM Studio (`mcpServers`):**

```json
{
  "mcpServers": {
    "lu-legal-mcp": {
      "command": "uvx",
      "args": [
        "--from",
        "https://github.com/jurisatlas/lu-legal-mcp/archive/refs/heads/main.zip",
        "lu-legal-mcp"
      ],
      "env": {
        "PYTHONIOENCODING": "utf-8"
      }
    }
  }
}
```

**VS Code (`Code/User/mcp.json` — uses `"servers"` + `"type": "stdio"`):**

```json
{
  "servers": {
    "lu-legal-mcp": {
      "type": "stdio",
      "command": "uvx",
      "args": [
        "--from",
        "https://github.com/jurisatlas/lu-legal-mcp/archive/refs/heads/main.zip",
        "lu-legal-mcp"
      ],
      "env": {
        "PYTHONIOENCODING": "utf-8"
      }
    }
  }
}
```

</details>

---

> **Keng Rechtsberodung:** JurisAtlas ass en Hëllefsmëttel fir d'Recherche. Iwwerpréift Texter ëmmer an den offizielle Quellen. Nëmmen `VERIFIED_OFFICIAL_RECORD` kënnt aus enger offizieller API. ([MIT License](../LICENSE))
