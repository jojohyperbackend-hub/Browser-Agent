# 🤖 Browser Agent — Custom Build

> Autonomous web intelligence powered by **Mastra** + **Stagehand** + **OpenRouter**

---

## Apa ini?

Project ini adalah AI agent yang bisa browsing internet secara mandiri — bukan cuma scraping biasa, tapi agent yang **berpikir, beradaptasi, dan belajar** dari setiap interaksi.

Dibangun di atas:
- **[Mastra](https://mastra.ai/)** — framework untuk orchestrasi AI agent
- **[Stagehand by Browserbase](https://stagehand.dev)** — browser automation berbasis AI
- **[OpenRouter](https://openrouter.ai/)** — gateway ke berbagai model AI (pengganti OpenAI langsung)

---

## Apa yang diubah dari template asli?

Template asli menggunakan **OpenAI API** secara langsung. Build ini menggantinya dengan **OpenRouter** supaya bisa pakai model apapun yang tersedia di OpenRouter.

### Perubahan di `src/mastra/agents/web-agent.ts`:

| Aspek | Template Asli | Build Ini |
|---|---|---|
| Provider | OpenAI langsung | OpenRouter via `createOpenAI` custom baseURL |
| Model | `openai/gpt-4o-mini` | `xiaomi/mimo-v2-flash` |
| Memory | `new Memory()` default | Memory penuh dengan vector store + semantic recall |
| System prompt | Instruksi dasar | Framework THINK→ACT→REFLECT→ADAPT |
| Embedder | — | `openai/text-embedding-3-small` via OpenRouter |
| Vector store | — | LibSQL lokal (`memory.db`) |

---

## Fitur tambahan di build ini

**🔄 Reasoning Loop Wajib**
Sebelum setiap action, agent menjalankan loop internal: THINK → ACT → REFLECT → ADAPT. Agent tidak asal eksekusi.

**🔁 Auto-Retry Engine**
Kalau gagal, agent tidak langsung menyerah. Ada 5 eskalasi strategi berbeda sebelum akhirnya report ke user.

**📚 Long-Term Memory**
Agent ingat pattern dari sesi-sesi sebelumnya menggunakan semantic recall + LibSQL vector store lokal. Semakin sering dipakai, semakin pintar.

**⚡ Working Memory**
Agent bisa update "mental state"-nya sendiri secara real-time selama sesi berjalan.

**🧠 Self-Improvement Directive**
Di akhir setiap task, agent evaluasi dirinya sendiri: *"Apa yang versi 10x lebih pintar dari saya lakukan berbeda?"*

---

## Prerequisites

- [OpenRouter API key](https://openrouter.ai/) — pengganti OpenAI key
- [Browserbase API key](https://browserbase.com/) — untuk browser automation

---

## Quickstart 🚀

### 1. Clone & install

```bash
npx create-mastra@latest --template browsing-agent
cd template-browsing-agent
npm install @mastra/vector-libsql
```

### 2. Setup `.env`

```dotenv
OPENROUTER_API_KEY=sk-or-v1-xxxxxx
BROWSERBASE_API_KEY=bb_live_xxxxxx
BROWSERBASE_PROJECT_ID=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```

### 3. Run

```bash
npm run dev
```

Buka [localhost:4111](http://localhost:4111) → pilih agent **"Web Assistant"**

---

## Struktur Project

```
└── 📁template-browsing-agent
    └── 📁src
        └── 📁lib
            └── stage-hand.ts        # Stagehand session manager
        └── 📁mastra
            └── 📁agents
                └── web-agent.ts     # ⭐ Agent utama (file yang dimodifikasi)
            └── 📁tools
                ├── page-act-tool.ts
                ├── page-extract-tool.ts
                ├── page-navigate-tool.ts
                └── page-observe-tool.ts
            └── index.ts
    ├── memory.db                    # Auto-generated: vector store lokal
    ├── .env
    └── package.json
```

---

## Cara Kerja Agent

```
User Request
     │
     ▼
[DECOMPOSE] Pecah jadi atomic steps
     │
     ▼
[THINK] Recall memory + form hypothesis
     │
     ▼
[ACT] Execute tool (navigate/observe/act/extract)
     │
     ▼
[REFLECT] Evaluasi hasil → OPTIMAL / ACCEPTABLE / SUBOPTIMAL
     │
     ├── SUBOPTIMAL → [ADAPT] Ganti strategi, retry
     │
     └── OPTIMAL → [STORE] Simpan pattern ke memory
          │
          ▼
    [REPORT] Summary + confidence score
```

---

## Tech Stack

| Library | Versi | Fungsi |
|---|---|---|
| `@mastra/core` | latest | Agent framework |
| `@mastra/memory` | latest | Memory management |
| `@mastra/vector-libsql` | latest | Vector store lokal |
| `@ai-sdk/openai` | latest | OpenAI-compatible provider |
| `@browserbasehq/stagehand` | latest | Browser automation |

---

## Credits

- Template asli: [Mastra Templates](https://mastra.ai/templates)
- Browser automation: [Stagehand by Browserbase](https://stagehand.dev)
- Model gateway: [OpenRouter](https://openrouter.ai/)
