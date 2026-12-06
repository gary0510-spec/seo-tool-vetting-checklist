# SEO Tool Vetting Checklist

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

The **SEO tool vetting checklist** is a free, open checklist for deciding whether a GitHub SEO, marketing or automation tool is safe and useful **before** you install it, run it, or hand it your website. It works by hand or as a skill file for AI assistants, and every review ends in one of three verdicts: **Use**, **Use part of it**, or **Avoid**.

![How the checklist works: read safely, confirm in code, follow the data, check security flags, check rules and cost, then a Use / Use part of it / Avoid verdict](https://www.netembark.com/wp-content/uploads/2026/12/seo-tool-vetting-flow.png)

![23 skills for white-hat backlinks: the weekly backlink checklist and the SEO tool vetting checks](https://www.netembark.com/wp-content/uploads/2026/12/seo-tool-vetting-checklist-graphic.png)

## Contents

- [What is the SEO tool vetting checklist?](#what-is-the-seo-tool-vetting-checklist)
- [Why does this checklist exist?](#why-does-this-checklist-exist)
- [What does the checklist cover?](#what-does-the-checklist-cover)
- [How do I use it with an AI assistant?](#how-do-i-use-it-with-an-ai-assistant)
- [How do I use it by hand?](#how-do-i-use-it-by-hand)
- [What do the verdicts mean?](#what-do-the-verdicts-mean)
- [What does a real review look like?](#what-does-a-real-review-look-like)
- [FAQ](#faq)
- [License](#license)
- [Contributing](#contributing)
- [Maintained by](#maintained-by)

## What is the SEO tool vetting checklist?

A short, repeatable process for reviewing open-source SEO and marketing tools: backlink generators, rank trackers, "AI SEO agents", MCP servers, browser extensions and scripts. You read the code as data, confirm what it really does, and write down a verdict with evidence. Nothing gets installed or connected during the review.

The full process lives in [`SKILL.md`](SKILL.md).

## Why does this checklist exist?

Search GitHub for "backlink" or "SEO automation" and you'll find hundreds of tools. Some are good. Many quietly do things their README doesn't mention:

- submit your URL to thousands of low-quality pages at once
- load hidden iframes or popups in your visitors' browsers
- pull target lists from the author's server, so behavior can change after you install
- send your URLs, API keys or content to a hosted service
- turn off TLS certificate checks or store tokens in plain text

Search engines treat automated link creation as link spam (see [Google's spam policies](https://developers.google.com/search/docs/essentials/spam-policies#link-spam)). A tool that looks free can cost you rankings, trust or security. We built this checklist for our own client work and decided to publish it.

## What does the checklist cover?

1. **Read it safely.** Shallow clone into a temp folder or read files through the GitHub API. Never install or run during the review.
2. **Basics.** Owner type, account age, last commit, stars and forks, license, open issues.
3. **What it really does.** Read entry points, package scripts, MCP tool definitions, Dockerfiles and workflows. Describe the behavior in plain words. Confirm in code, not in the README.
4. **Network and data flow.** Outbound hosts, remote lists or config loaded at runtime, telemetry, and where your data goes.
5. **Security red flags.** Obfuscated code, `eval` of downloaded text, credential or cookie reading, plaintext tokens, disabled TLS checks, hidden iframes, captcha solvers, proxy rotation.
6. **Cost and lock-in.** Is the free version a teaser for a paid key? Do requests route through the author's server?
7. **Policy fit.** Check against white-hat rules and search engine spam policies.
8. **Salvage.** Note any idea worth rebuilding yourself, even when the verdict is Avoid.
9. **Write it up.** Verdict, evidence (file names and behavior), security notes, cost, useful pieces.

## How do I use it with an AI assistant?

`SKILL.md` follows the common skill-file format (YAML front matter plus Markdown), so it drops into tools that support skills or project rules, such as Claude skills, Cursor rules or a custom GPT's instructions.

1. Copy `SKILL.md` into your assistant's skills or rules folder.
2. Ask: "Vet this repo before I install it: https://github.com/owner/repo".
3. The assistant reads the code without running it and returns a verdict with evidence.

Tip: tell the assistant your own rules (for example, "no automated submissions, brand anchors only") and it will check the tool against them.

## How do I use it by hand?

Open the repo, work through the nine steps above, and fill in a short findings note:

```text
Repo:
Verdict: Use / Use part of it / Avoid
What it really does (with file names):
Where data goes:
Security notes:
Cost / lock-in:
Policy fit:
Useful pieces to rebuild:
```

Most reviews take 20 to 40 minutes.

## What do the verdicts mean?

| Verdict | Meaning |
|---|---|
| **Use** | Does what it claims, fits your rules, no security issues, sensible license. |
| **Use part of it** | The core is risky or breaks the rules, but one idea or list is worth rebuilding or screening by hand. |
| **Avoid** | Spam mechanics, hidden behavior, remote control by the author, or a security risk. |

## What does a real review look like?

Two tools we reviewed in December 2026 (names left out; behavior described from the code at the time):

**An "AI SEO agent" package: Use part of it.** MIT-licensed. The free mode bundles a short site list; the full list sits behind a paid key, and with a key every request is proxied to the vendor's server. Its playbooks fill and submit open web forms automatically, and the paid tier offers captcha-solver and SMS hookups. It also turns off TLS checks in one module and stores an OAuth token in plain text. Verdict: don't install. One idea is worth rebuilding: a small link checker that confirms a link is a real hyperlink, records its anchor text, and reads its `rel` value (nofollow, ugc, sponsored).

**A "free backlink generator" account: Avoid.** Several repos, no license. The main script opens thousands of URL templates (stats, whois and "website worth" pages, plus open-redirect URLs) in hidden iframes or popups with your domain filled in. A companion embed script makes each visitor's browser load hidden iframes every 30 seconds, using a list fetched live from the author's site. Verdict: avoid. None of it creates editorial links, and embedding it would hand a third party control over what your visitors' browsers load.

## FAQ

### Are free backlink generators safe to use?

Usually not. Most create links on auto-generated pages that search engines ignore. Some go further and auto-submit your site at scale, which Google's spam policies list as link spam. The time is wasted at best, and at worst you get a manual action.

### Can I run this checklist without coding skills?

Yes, with an AI assistant. Give it `SKILL.md` and a repo URL. You'll get a plain-language verdict and the file names behind it.

### Does the checklist install or run anything?

No. It reads code only. Installing, running, signing up or pasting keys is out of scope until you've decided the tool passes.

### Does it work for tools that aren't on GitHub?

Mostly. Steps 3 to 7 apply to any tool or service. Without source code you rely more on network behavior, terms of service and documentation.

### Who maintains this?

Netembark, a digital marketing agency in Freehold, NJ. Issues and pull requests are welcome.

## License

Licensed under [Creative Commons Attribution 4.0 (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). Share and adapt it freely, including commercially; please credit "Netembark (https://www.netembark.com/seo-tool-vetting-checklist/)".

## Contributing

Spotted a red flag we missed? Open an issue or pull request with the pattern, a short code example, and why it matters. Please don't submit reviews that name or accuse individuals; describe behavior.

## Maintained by

Maintained by Netembark: https://www.netembark.com/seo-tool-vetting-checklist/ · info@netembark.com

Plain-English write-up for business owners: https://www.netembark.com/seo-tool-vetting-checklist/
