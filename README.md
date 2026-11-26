# Website Scraping Toolkit

A packaged website collection toolkit that brings together **Browsertrix**, **HTTrack**, and **Scrapy** for different website acquisition and analysis needs. The repository includes a downloadable toolkit archive and a more detailed Word instruction guide.

> Use only on websites and data you are authorized to access and collect. Respect applicable law, access restrictions, privacy, site terms, and rate limits.

## What's included

| Tool | Typical purpose |
| --- | --- |
| **Browsertrix** | Browser-based capture of modern, JavaScript-heavy webpages and web archives |
| **HTTrack** | Offline mirroring of conventional websites and their linked resources |
| **Scrapy** | Programmable extraction of structured information using Python spiders |

These are complementary tools, not interchangeable modes. Actual capture fidelity, login support, and output formats depend on the installed tool versions and how the packaged toolkit configures them.

## Start here

The repository currently provides:

- [`website_case_toolkit.zip`](website_case_toolkit.zip) — downloadable toolkit archive.
- [`Website_Case_Toolkit_Instructions.docx`](Website_Case_Toolkit_Instructions.docx) — detailed operating instructions.
- [`README.md`](README.md) — this overview.

The original project instructions specify extracting the archive and launching the included menu:

```bash
./menu.sh
```

### Step-by-step

1. Download `website_case_toolkit.zip` from this repository.
2. Extract it to a dedicated working directory on your Linux machine.
3. Open a terminal in the extracted directory containing `menu.sh`.
4. Read `Website_Case_Toolkit_Instructions.docx` for the tool-specific prerequisites, setup, and workflow.
5. Launch the menu using `./menu.sh`.
6. Choose the appropriate tool and follow its on-screen instructions.

If Linux reports **Permission denied**, inspect the file and its permissions before changing them. Only grant execute permission to a script you have reviewed and trust.

## Choosing a tool

### Browsertrix

Consider Browsertrix when browser rendering is important: dynamic pages, JavaScript interactions, or capture workflows that need to preserve what a browser loaded. Dynamic content may require additional configuration or manual interaction.

### HTTrack

Consider HTTrack for a conventional offline mirror of a website. It can download pages and related assets, but may not fully reproduce modern JavaScript-driven sites, authenticated sessions, or content generated only after interaction.

### Scrapy

Consider Scrapy when you need a repeatable extraction process: following links, selecting fields, and exporting structured data. A spider must be configured for the target site's structure. Scrapy is not a substitute for a full browser-rendered archive.

## Suggested collection workflow

For a defensible and reproducible investigation:

1. Record the collection purpose, authorization, target domain, and time window.
2. Document the environment, tool/version, configuration, and relevant access constraints.
3. Collect only within the authorized scope and avoid excessive request rates.
4. Keep original output separate from analysis or transformed copies.
5. Record timestamps and calculate hashes for collected artifacts where appropriate.
6. Review the capture for missing resources, redirects, or dynamic content.
7. Preserve notes on limitations so others can reproduce and interpret the collection.

These are **recommended evidence-handling practices**, not a claim that the included menu automatically performs hashing, chain-of-custody logging, or forensic validation.

## Important limitations

- The repository's runnable toolkit is distributed as a **ZIP archive**, not as individual source files in the repository root.
- The detailed tool setup and exact menu options are documented in the accompanying **Word guide**; consult it rather than assuming a particular menu command or dependency is available.
- Some websites prohibit scraping or restrict automated access.
- Browser-based captures and offline mirrors can be incomplete.
- Do not bypass authentication, paywalls, technical access controls, or other restrictions without authorization.
- Collected pages may contain sensitive or personal information; protect case data accordingly.

## Troubleshooting

| Issue | First check |
| --- | --- |
| `./menu.sh: No such file or directory` | Confirm you extracted the ZIP and are in the directory containing the script |
| `Permission denied` | Review the script and its executable permission |
| A tool is missing | Follow the installation/prerequisite steps in the Word guide |
| Pages are incomplete | Try the collection method appropriate to static vs. dynamic content |
| Collection is blocked or throttled | Stop and review authorization, site policy, and request limits |
| Output is hard to interpret | Record the exact command/configuration and consult tool documentation |

## Documentation and maintenance

Read [Website_Case_Toolkit_Instructions.docx](Website_Case_Toolkit_Instructions.docx) before operational use. The README is an orientation guide, not a replacement for the packaged instructions.

Maintained by [CaptnCrypto](https://github.com/CaptnCrypto).
