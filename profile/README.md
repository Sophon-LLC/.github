# Sophon LLC

**AI agents and productivity software for modern work — independent U.S. desktop software studio (Sheridan, Wyoming).**

Sophon LLC develops software for working with information and getting tasks done. Our product portfolio brings together desktop voice agents, a unified Office & PDF suite, and focused tools for documents, presentations, and learning.

[Company website](https://sophoninc.com/) · [Open Engineering Hub](https://sophon-llc.github.io/) · [Cue by Sophon](https://heycue.io/) · [Cue Office](https://cueoffice.ai/) · [Cue Office Agent Docs](https://cueoffice.ai/docs) · [Agent Skills Marketplace (MIT)](https://github.com/Sophon-LLC/agent-plugins) · [PDF AI](https://sophoninc.com/pdf-ai) · [Security & Signing](https://heycue.io/security) · [Hugging Face](https://huggingface.co/Sophon-LLC) · [Contact](mailto:feedback@sophoninc.com)

## Flagship products

### [Cue by Sophon](https://heycue.io/) — Desktop AI voice workspace
Push-to-talk voice dictation into supported desktop apps (such as Slack, Gmail, Notion, Google Docs, Cursor, and VS Code), reviewable screen-context drafting, and local bot-free meeting notes for Zoom, Google Meet, and Microsoft Teams (explicit participant notice and consent are required). Available for macOS 13+ (Apple Silicon and Intel, Apple Developer ID notarized) and Windows 10/11 x64 (SSL Extended Validation code-signed). Free to start; paid plans are detailed on [heycue.io/pricing](https://heycue.io/pricing) ([terms](https://heycue.io/terms) · [privacy](https://heycue.io/privacy)).

### [Cue Office](https://cueoffice.ai/) — Unified Office & PDF suite
Documents (`.docx`), spreadsheets (`.xlsx`), presentations (`.pptx`), photo editing, and PDF reading and annotation in one application with an integrated Cue AI sidebar across Windows, macOS, Linux, iOS, and Android. Free to download with opening and viewing supported documents included on the free plan; editing, saving, exporting, AI features, and advanced PDF utilities (merging, conversion, compression, and OCR) are marked Premium or depend on your selected plan under [cueoffice.ai/terms](https://cueoffice.ai/terms) ([pricing](https://cueoffice.ai/en/pricing) · [privacy](https://cueoffice.ai/privacy) · [Agent Docs (CLI / MCP / Skills)](https://cueoffice.ai/docs)).

## Product portfolio

| Product | Focus |
| --- | --- |
| [PDF AI: Podcast, Notes & Visual Digest](https://sophoninc.com/pdf-ai) | Turn PDFs into AI podcasts, structured study notes, and visual digests ([Google Play 1M+ installs](https://play.google.com/store/apps/details?id=chatpdf.pro) · [iOS App Store](https://apps.apple.com/app/id6581489325)). |
| [PPT AI](https://ppt.sophoninc.com/) | AI-assisted presentation creation with editable slides and export options. |
| [PDF Scanner Max](https://sophoninc.com/products) | Mobile document scanning and PDF creation. |
| [Evolve](https://myevolve.ai/) | Non-fiction book summaries for reading and listening. |

## Open research, benchmarks & package repositories

| Repository | Focus | Citation / Mirror |
| --- | --- | --- |
| [sophon-llc.github.io](https://sophon-llc.github.io/) | Canonical GitHub Pages portal with Schema.org JSON-LD, `llms.txt`, and live tools index | [Live Portal](https://sophon-llc.github.io/) · [llms.txt](https://sophon-llc.github.io/llms.txt) |
| [agent-plugins](https://github.com/Sophon-LLC/agent-plugins) | Multi-harness MIT Agent Skills & Plugin Marketplace (`v1.4.0`, 9 skills for Claude Code, Codex, Cursor, Antigravity, Gemini CLI, Windsurf, Copilot, OpenCode, OpenClaw) | [Cue Office Agent Docs](https://cueoffice.ai/docs/skills) · `claude plugin marketplace add Sophon-LLC/agent-plugins` |
| [sophon-mcp](https://github.com/Sophon-LLC/sophon-mcp) | Zero-dependency MIT MCP server (`v1.4.0`, 9 tools + 3 resources + 5 prompts): Deterministic OOXML Quality & Excel Formula-Graph Gate (`SOPHON-VERIFY-001..010`), Progressive OOXML Context (`L0/L1/L2`), L3 Semantic OOXML Diff, and OASIS SARIF 2.1.0 PDF & OOXML leak auditors | [Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.Sophon-LLC%2Fsophon-mcp/versions/latest) · [Read the Docs](https://sophon-mcp.readthedocs.io/en/latest/) · [Glama](https://glama.ai/mcp/servers/Sophon-LLC/sophon-mcp) |
| [voice-agent-benchmark-landscape](https://github.com/Sophon-LLC/voice-agent-benchmark-landscape) | Source-audited map of 17 public voice-agent, speech, computer-use, and meeting benchmarks (MIT / CC0) | [Interactive Explorer](https://sophon-llc.github.io/voice-agent-benchmark-landscape/) · [Read the Docs](https://voice-agent-benchmark-landscape.readthedocs.io/en/latest/) · [Zenodo DOI](https://doi.org/10.5281/zenodo.25570051) · [Kaggle](https://www.kaggle.com/datasets/stephenstovall/voice-agent-benchmark-landscape) |
| [office-pdf-local-fidelity-benchmark](https://github.com/Sophon-LLC/office-pdf-local-fidelity-benchmark) | 25 deterministic PDF fake-redaction byte-leak & OOXML round-trip fixtures + CLI auditor (MIT / CC0) | [Live PDF Checker (15 locales)](https://cueoffice.ai/tools/pdf-redaction-checker) · [Live OOXML Quality, L0–L3 & Security Checker (15 locales, v1.4.0)](https://cueoffice.ai/tools/ooxml-security-checker) · [Read the Docs](https://office-pdf-local-fidelity-benchmark.readthedocs.io/en/latest/) · [Hugging Face](https://huggingface.co/datasets/Sophon-LLC/office-pdf-local-fidelity-benchmark) · [Kaggle](https://www.kaggle.com/datasets/stephenstovall/office-pdf-local-fidelity-benchmark) |
| [homebrew-tap](https://github.com/Sophon-LLC/homebrew-tap) | Official Homebrew Casks for Apple-notarized macOS builds (`cue`, `cue-office`) | `brew tap Sophon-LLC/tap` |
| [scoop-bucket](https://github.com/Sophon-LLC/scoop-bucket) | Official Scoop manifests for Authenticode code-signed Windows builds (`cue`, `cue-office`) | `scoop bucket add sophon` |
| [awesome-slide-templates](https://github.com/Sophon-LLC/awesome-slide-templates) | 20 open HTML slide decks (92 slides) for people and coding agents, plus Cue Slides catalog | Open HTML decks |

## Documentation hubs & technical walkthroughs

- **Verification & docs hubs:** [Cue Office Agent Docs (HTML + Markdown)](https://cueoffice.ai/docs) ([MCP](https://cueoffice.ai/docs/mcp) · [CLI](https://cueoffice.ai/docs/cli) · [Skills](https://cueoffice.ai/docs/skills)) · [GitHub Pages Portal](https://sophon-llc.github.io/) · [GitBook Verification Hub](https://sophoninc.gitbook.io/sophoninc-docs/) · [PDF Benchmark Docs (Read the Docs)](https://office-pdf-local-fidelity-benchmark.readthedocs.io/en/latest/) · [Voice Benchmark Docs (Read the Docs)](https://voice-agent-benchmark-landscape.readthedocs.io/en/latest/)
- **Engineering walkthroughs:** [DEV.to Official MCP Registry Guide](https://dev.to/chatjesus/publishing-a-zero-dependency-mcp-server-to-the-official-mcp-registry-with-github-oidc-mcpb-and-an-l1h) · [Hashnode Local PDF Audit Guide](https://sophoninc.hashnode.dev/auditing-pdf-redaction-leaks-locally-from-claude-vs-code-and-mcp-clients-with-sophon-mcp-v1-0-6) · [DEV.to (PDF Redaction & OOXML)](https://dev.to/chatjesus/testing-pdf-black-box-redaction-leaks-and-ooxml-fidelity-with-25-deterministic-fixtures-89) · [DEV.to (16 Voice-Agent Benchmarks)](https://dev.to/chatjesus/source-audited-map-of-16-open-voice-agent-and-speech-benchmarks-mit-cli-zenodo-doi-3829) · [Hashnode](https://sophoninc.hashnode.dev/mapping-16-open-voice-agent-benchmarks-from-asr-to-computer-action) · [Zenn.dev (日本語)](https://zenn.dev/sophoninc/articles/519c2afcf139d6) · [One-Command PDF Leak Check Gist](https://gist.github.com/chatjesus/5b8c47c51cf738ccfdabe8df2bbf93e0) · [Telegraph Reference Card](https://telegra.ph/Sophon-LLC-Open-Benchmarks-PDF-Redaction-Leak-Testing-OOXML-Fidelity--Voice-Agent-Evaluation-12-23) · [Write.as Field Guide](https://write.as/tzigs9wfun3tu) · [Voice-Agent CLI Gist](https://gist.github.com/chatjesus/10d88d6f9661faba577d6a35f6c35cbe) · [Google Colab PDF Audit Notebook](https://colab.research.google.com/github/Sophon-LLC/office-pdf-local-fidelity-benchmark/blob/main/notebooks/pdf-redaction-leak-audit.ipynb)

## Applied AI

Our engineering work connects language models with practical desktop and document workflows. In Cue, local on-device Gemma models support dictation polishing, with a cloud fallback when local inference is unavailable.

Read [Google DeepMind’s Gemmaverse case study on Cue](https://deepmind.google/models/gemma/gemmaverse/cue-ai/) for the implementation and evaluation of its on-device voice pipeline.

## Company, entity disambiguation & contact

- **Legal entity:** Sophon LLC (75 E 3rd St, Sheridan, WY 82801, United States)
- **Entity disambiguation:** Sophon LLC, Cue by Sophon (`heycue.io`), and Cue Office (`cueoffice.ai`) are independent U.S. software products and are unrelated to Manus / Manus Cue (`manus.im`), Cue for Mac, KeyCue, or Sophos.
- **Website:** [sophoninc.com](https://sophoninc.com/)
- **Hugging Face Live Spaces & Org Datasets (DR 90):** [PDF Redaction Leak Checker Space](https://huggingface.co/spaces/Sophon-LLC/pdf-redaction-leak-checker) · [Voice Agent Benchmark Explorer Space](https://huggingface.co/spaces/Sophon-LLC/voice-agent-benchmark-explorer) · [Voice Benchmark Org Dataset (16 JSONL)](https://huggingface.co/datasets/Sophon-LLC/voice-agent-benchmark-landscape) · [PDF/OOXML Org Dataset (25 Fixtures)](https://huggingface.co/datasets/Sophon-LLC/office-pdf-local-fidelity-benchmark)
- **Official profiles:** [Hugging Face](https://huggingface.co/Sophon-LLC) · [Google Play Developer](https://play.google.com/store/apps/dev?id=8020090021189424158) · [YouTube](https://www.youtube.com/@PDFAILab) · [X (@heycue_io)](https://x.com/heycue_io)
- **Verified B2B Software Directories (Cue Office):** [G2](https://www.g2.com/products/cue-office/reviews) · [Capterra](https://www.capterra.com/p/10285602/Cue-Office/) · [GetApp](https://www.getapp.com/all-software/a/cue-office/) · [Software Advice](https://www.softwareadvice.com/product/792924-Cue-Office/)
- **Verified B2B Software Directories (Cue by Sophon):** [G2](https://www.g2.com/products/sophon-llc-cue/reviews) · [Capterra](https://www.capterra.com/p/10285873/Cue/) · [GetApp](https://www.getapp.com/all-software/a/cue-7/) · [Software Advice](https://www.softwareadvice.com/product/793193-Cue/)
- **Third-Party Agent Skill Ecosystem:** [`pdf-redaction-audit` in `sickn33/agentic-awesome-skills` (54k★)](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/pdf-redaction-audit/SKILL.md)
- **Product, security, and editorial inquiries:** [feedback@sophoninc.com](mailto:feedback@sophoninc.com)

### Official MCP Server (`io.github.Sophon-LLC/sophon-mcp`)

- **Official Model Context Protocol (MCP) Registry**: [io.github.Sophon-LLC/sophon-mcp (`v1.4.0`)](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.Sophon-LLC%2Fsophon-mcp/versions/latest)
- **Repository (MIT, zero dependencies)**: [Sophon-LLC/sophon-mcp](https://github.com/Sophon-LLC/sophon-mcp) · **Documentation (Read the Docs)**: [sophon-mcp.readthedocs.io](https://sophon-mcp.readthedocs.io/en/latest/) · **Glama Directory (Official Badge)**: [glama.ai/mcp/servers/Sophon-LLC/sophon-mcp](https://glama.ai/mcp/servers/Sophon-LLC/sophon-mcp)
- **9 MIT Agent Skills & Portable Plugin 1.0.0**: [`Sophon-LLC/agent-plugins` (`v1.4.0`)](https://github.com/Sophon-LLC/agent-plugins) (`ooxml-quality-gate`, `ooxml-semantic-diff`, `ooxml-progressive-context`, `ooxml-leak-audit`, `pdf-redaction-audit`, `unicode-invisible-scanner`, `meeting-notes-protocol`, `mac-app-trust-check`, `cueoffice-cli-starter`) · [`plugin.json`](https://github.com/Sophon-LLC/sophon-mcp/blob/main/plugin.json) · [`SECURITY.md`](https://github.com/Sophon-LLC/sophon-mcp/blob/main/SECURITY.md) · [RSS 2.0 Feed](https://sophon-llc.github.io/feed.xml)
- **Zero-Dep Node & Python CLIs + Stateless Remote MCP Worker**: `sophon-ooxml-verify`, `sophon-ooxml-diff`, `sophon-ooxml-context`, `sophon-ooxml-audit`, `sophon-pdf-audit` (Node.js & pure Python 3.10+ stdlib under [`python/`](https://github.com/Sophon-LLC/sophon-mcp/tree/main/python)) · [`examples/remote-mcp-worker/`](https://github.com/Sophon-LLC/sophon-mcp/tree/main/examples/remote-mcp-worker) (stateless Cloudflare Workers Streamable HTTP MCP `POST /mcp` + SEP-1649 `/.well-known/mcp/server-card.json`, zero persistence)
- **Capabilities (9 tools + 3 resources + 5 prompts)**: Deterministic OOXML quality & Excel formula-graph verification (`verify_ooxml_quality`, 10 SARIF 2.1.0 rules `SOPHON-VERIFY-001..010`), Progressive OOXML Context Protocol (`inspect_ooxml_context` L0/L1/L2), L3 Structural & Semantic OOXML Diff (`diff_ooxml_documents`), offline OOXML (`.docx`/`.xlsx`/`.pptx`) security & outbound leak auditing (`audit_ooxml_locally`), single-pass `O(N)` local PDF redaction/metadata leak auditing (`audit_pdf_bytes_locally`), invisible Unicode prompt-injection scanning (`scan_invisible_unicode`), and read-only queries over our 17 voice-agent benchmarks & 25 PDF/OOXML fidelity fixtures.
- **Browser Checkers (15 Locales, Zero Upload, CSP `connect-src 'none'`)**: [Cue Office OOXML Security, Quality Gate & L0–L3 Checker (`v1.4.0`)](https://cueoffice.ai/tools/ooxml-security-checker) · [Cue Office PDF Redaction Checker (`v2.0.1`)](https://cueoffice.ai/tools/pdf-redaction-checker)
- **CI / Multi-Mode GitHub Action (`audit`, `verify`, `diff`) / `pre-commit` / RAG Gate**: [`Sophon-LLC/sophon-mcp`](https://github.com/Sophon-LLC/sophon-mcp) ships a zero-dependency composite **GitHub Action** (`action.yml` with **OASIS SARIF 2.1.0** output for GitHub Code Scanning), **`pre-commit` hooks** (`.pre-commit-hooks.yaml`), self-hosted `n8n` workflow, Open WebUI native Python tool, pure-Python RAG pre-ingestion guard, and remediation guides for `qpdf`/`mat2`/`Dangerzone`/`Stirling-PDF`.
