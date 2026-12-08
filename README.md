# AI crawler access at the largest U.S. law firms, health systems and wealth managers, December 2026

Summary figures from a study by [AI Search Guru](https://aisearchguru.com): what the robots.txt files of 295 of the largest U.S. law firms, health systems and wealth managers tell AI crawlers, and how many publish an llms.txt file. Requested between 20:59 and 21:08 UTC on December 7, 2026.

**The study, its method and its limits:** https://aisearchguru.com/research/ai-crawler-access-professional-services-2026

## Findings

- The rules of 266 of the 295 sites could be established.
- **AI search crawlers are rarely shut out.** 5 of 266 sites (1.9%) close the site to at least one of OpenAI's OAI-SearchBot, Anthropic's Claude-SearchBot and PerplexityBot. None closes it to all three.
- **Training is where the line is drawn.** 23 of 266 (8.6%) close the site to a crawler that collects training text. Of the 19 that close OpenAI's GPTBot, 18 do not close OAI-SearchBot, which feeds ChatGPT search.
- **Part of that choice is a vendor's.** 9 of those 23 files carry the block Cloudflare writes into robots.txt for sites that turn on its managed setting.
- **About one in five publishes an llms.txt file:** 53 of 260 (20.4%).

## The file

`summary.json` holds the figures for all sites (`all`) and for each profession (`law`, `medicine`, `wealth`), plus the method (`method`). Every share is given as `n`, its denominator `of`, `pct`, and a 95% Wilson score interval (`low`, `high`).

- **Crawler names:** thirteen robots.txt names. AI search: OAI-SearchBot, Claude-SearchBot, PerplexityBot. Search: Googlebot, Bingbot. Training: GPTBot, ClaudeBot, Google-Extended, Applebot-Extended, CCBot, meta-externalagent, Amazonbot. User fetch: Claude-User.
- **Closed** means no sampled path may be read, or only the home page.
- **Crawler identification:** `Mozilla/5.0 (compatible; AISearchGuruResearch/1.0; +https://aisearchguru.com/research)`

Observations for individual organizations are not published.

## License and credit

[Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/). Credit AI Search Guru and link to the study page.

> AI Search Guru (2026). *AI crawler access at the largest U.S. law firms, health systems and wealth managers, December 2026.* https://aisearchguru.com/research/ai-crawler-access-professional-services-2026

Questions about the data: [sales@aisearchguru.com](mailto:sales@aisearchguru.com)
