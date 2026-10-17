# Optional AI features

FabKeep works fully **without AI**. Both AI features are **off** until you switch them on — in the first-run setup or in **Settings › Optional features**. While they are off, nothing is sent to any AI.

## AI sorting

FabKeep can ask an AI which of your categories a file belongs in. When none of them fits, it proposes a new category — and you decide whether to create it or use one of yours instead. You review every suggestion, or let FabKeep file a suggestion automatically when the AI is very sure.

**Reviewing suggestions** — under **AI suggestions** in the sidebar. **Accept the sure ones** accepts, in one click, every suggestion the AI is at least 90 % (or 95 / 80 / 70 %) sure of; the rest you go through one by one.

**New files, automatically** — with **Ask the AI about new files automatically** on (Settings › AI assistant), every new download or file you save into a watched folder is asked about a minute after it arrives, so the parts of one download are sorted together. On by default with an AI on your own PC, off for Claude and ChatGPT (each file costs a little).

**It learns from you** — the AI sees a few examples from each of your categories and the corrections you made on similar files, so it follows the way *you* sort.

For each file the AI looks at its file and folder name, the title and description stored in files downloaded from MakerWorld or Printables, the names of the files inside a zip download, its tags (and your notes, if you allow it), its preview picture, and your category list with a few example files from each — so it follows the way *you* sort.

**Which AI?** (Settings › AI assistant)

| Choice | Notes |
| --- | --- |
| **This PC** (LM Studio, Ollama …) | Free and private — nothing leaves your computer. Needs a vision model such as Gemma 3 12B or 27B; a graphics card with 8 GB or more makes it quick. |
| **Claude — API key** | The most accurate. Uses an Anthropic API key. |
| **ChatGPT — API key** | Uses an OpenAI API key. |
| **Claude — my subscription** | No API key: uses your Claude plan. |

## 3D design with AI

Describe an object in plain words — with sizes, function and features — and an AI builds it as real CAD geometry in **Autodesk Fusion 360**, then saves an STL into one of your folders, ready to slice. You can then **Revise…** the design in further steps.

You need Fusion 360 with its MCP server running, and an AI: your Claude subscription, a Claude or ChatGPT API key, or a local AI server (LM Studio, Ollama) with a model that supports tool calling (e.g. Qwen3, gpt-oss 20B, Mistral Small 3.2). The 3D design page shows a checklist of what's still missing.

## Privacy

- With **This PC**, everything stays on your computer.
- With a **cloud AI**, the information listed above (and the preview picture, if you allow it) is sent to that provider to get an answer, under that provider's terms.
- API keys are stored **encrypted** on your PC by Windows and are never written to backups or bug reports.

The built-in user guide (**F1**) covers both features in detail, including model advice and troubleshooting.
