<div align="center">

# 🧰 Awesome Chinese Video Tools

**Tools, APIs & MCP servers for parsing and downloading videos from Chinese platforms**

*Douyin · Bilibili · Xiaohongshu · Kuaishou · WeChat Channels*

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
![Updated](https://img.shields.io/badge/updated-weekly-orange)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

</div>

---

## Why this list

Most Western downloaders and APIs cover YouTube, TikTok, and Instagram — and stop there. The Chinese platforms are where a huge share of short-video content actually lives, and they need signing, cookie maintenance, and platform-specific parsers that generic tools don't have.

This list collects the services and open-source projects that **actually handle Chinese platforms**, verified one by one. No affiliate spam, no dead links left to rot.

**Updated weekly.**

## 🌐 Hosted services & APIs

| Tool | Platforms | Notes |
|---|---|---|
| [TubeSavely](https://tubesavely.com) | Douyin, Bilibili, Xiaohongshu, Kuaishou + Western platforms | Web UI; API and MCP in progress |
| [TikHub](https://github.com/TikHub/TikHub-API-Python-SDK) | Douyin, Xiaohongshu, Bilibili, Kuaishou, WeChat, Weibo + Western platforms | Hosted REST API (API key required) with official Python SDK; also offers MCP integration |
| [DouParse](https://www.qiaiwan.top) | Douyin, Xiaohongshu, Kuaishou, Bilibili, WeChat Channels, Zhihu + more | Hosted watermark-free link parser with open API and a remote MCP server (per its MCP registry listing) |

## 🔓 Open-source projects

| Tool | Platforms | Notes |
|---|---|---|
| [ALLParse](https://github.com/hey-yx/allparse) | Douyin, Xiaohongshu, Kuaishou, Bilibili, Weibo + X, YouTube, Instagram, TikTok | Self-hosted parse API returning direct media links; Docker deployment, admin console |
| [DYParse](https://github.com/a2137190676/DYParse) | Douyin, Kuaishou, Bilibili, Xiaohongshu, WeChat Channels + many more | Android client that parses share links locally and downloads video / image sets |
| [ClipDownloader](https://github.com/tanker420/ClipDownloader) | Douyin, Kuaishou, Bilibili, Xiaohongshu, Weibo + Western platforms | Android clipboard/share downloader with batch and creator-profile downloads |
| [yt-dlp](https://github.com/yt-dlp/yt-dlp) | Bilibili, Douyin + thousands of other sites | General-purpose CLI downloader; Chinese-platform extractors vary in reliability — check its supported-sites list |
| [f2](https://github.com/johnserf-seed/f2) | Douyin, TikTok, Twitter/X, Weibo | Async Python library & CLI for post data and media downloads; cookie configuration expected |
| [BBDown](https://github.com/nilaoda/BBDown) | Bilibili | Long-standing Bilibili CLI downloader; repository archived in 2026, so treat as unmaintained |

## 🤖 MCP servers

| Tool | Platforms | Notes |
|---|---|---|
| [Everything Down](https://github.com/hzwym8912-code/dsh-everything-down) | Kuaishou, Xiaohongshu, Douyin, Bilibili, Weibo + Western platforms | Local downloader with CLI, web panel and MCP tools; Douyin requires login per its README |
| [Social Media Toolkit](https://github.com/risingjerry/social-media-toolkit) | Douyin, Xiaohongshu, Bilibili, YouTube | Python SDK, CLI and MCP server for metadata, transcripts and media download from public links (alpha) |
| [MediaVault MCP](https://github.com/Majiturbo/mediavault-mcp) | Douyin, Kuaishou, Xiaohongshu, Bilibili, Weibo + yt-dlp sites | Local stdio MCP server chaining f2 / gallery-dl / yt-dlp, with local transcript and keyframes |
| [VidTidy MCP](https://github.com/langgoo5249-a11y/vidtidy-mcp) | Douyin, Bilibili, Xiaohongshu, Kuaishou + more | Remote MCP server at https://mcp.vidtidy.cn/mcp; video parsing, subtitle/watermark removal, HD restoration; Freemium |

## 🤝 Contributing

Know a tool that belongs here? Open a PR with the name, link, supported platforms, and a one-line description. Only real, verifiable projects — no affiliate spam.

## 📄 License

MIT.

---

<div align="center">

*Curated weekly · Every entry checked before it lands*

</div>
| [VidTidy MCP](https://github.com/langgoo5249-a11y/vidtidy-mcp) | Douyin, Bilibili, Xiaohongshu, Kuaishou + more | Remote MCP server at https://mcp.vidtidy.cn/mcp; video parsing, subtitle/watermark removal, HD restoration; Freemium |