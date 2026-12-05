# AI crawler user agents and robots.txt rules

A maintained list of the 18 crawlers that decide whether AI assistants (ChatGPT, Claude, Perplexity, Gemini, Copilot and others) can read your website, with copy-paste robots.txt rules.

Check your own site in ten seconds with the free **[AI Crawler Checker](https://searchlofthq.com/tools/ai-crawler-checker/)**. It reads your robots.txt and also tests whether your server or CDN quietly blocks each crawler.

Maintained by [Searchloft](https://searchlofthq.com), an engineering-led AI search optimization studio.

## The crawlers

| robots.txt token | Company | Type | What it does |
|---|---|---|---|
| `OAI-SearchBot` | OpenAI | AI search / answers | Finds pages for ChatGPT search answers |
| `ChatGPT-User` | OpenAI | User-triggered fetch | Opens pages when a ChatGPT user asks it to |
| `GPTBot` | OpenAI | Model training | Collects content to train OpenAI models |
| `Claude-SearchBot` | Anthropic | AI search / answers | Finds pages for Claude's search answers |
| `Claude-User` | Anthropic | User-triggered fetch | Opens pages when a Claude user asks it to |
| `ClaudeBot` | Anthropic | Model training | Collects content to train Claude models |
| `PerplexityBot` | Perplexity | AI search / answers | Indexes pages for Perplexity answers |
| `Perplexity-User` | Perplexity | User-triggered fetch | Opens pages when a Perplexity user asks |
| `Googlebot` | Google | AI search / answers | Google Search, including AI Overviews and AI Mode |
| `Google-Extended` | Google | Model training | robots.txt control for Gemini training and grounding |
| `Bingbot` | Microsoft | AI search / answers | Bing and Copilot. Bing results also feed ChatGPT search |
| `Applebot` | Apple | AI search / answers | Siri and Spotlight suggestions |
| `Applebot-Extended` | Apple | Model training | robots.txt control for Apple AI training |
| `DuckAssistBot` | DuckDuckGo | AI search / answers | DuckDuckGo AI answers |
| `Amazonbot` | Amazon | AI search / answers | Alexa answers and Amazon services |
| `Meta-ExternalAgent` | Meta | Model training | Collects content for Meta AI |
| `CCBot` | Common Crawl | Model training | Open web archive used to train many AI models |
| `Bytespider` | ByteDance | Model training | Collects content for ByteDance AI (Doubao) |

**Types**

- **AI search / answers**: finds pages to show or cite in answers. Block these and you disappear from that assistant's answers.
- **User-triggered fetch**: opens a page because a user asked the assistant to. Some providers say these requests may not follow robots.txt.
- **Model training**: collects content to train models. Blocking these does not remove you from AI search answers.

Full user-agent strings are in [`ai-crawlers.json`](ai-crawlers.json).

## Ready-made robots.txt rules

| File | Use it when |
|---|---|
| [`robots/allow-all-ai.txt`](robots/allow-all-ai.txt) | You want to be found and recommended by AI tools (most businesses). |
| [`robots/allow-search-block-training.txt`](robots/allow-search-block-training.txt) | You want to appear in AI answers but not be used for training. |
| [`robots/block-all-ai.txt`](robots/block-all-ai.txt) | You want out of AI tools entirely (you will lose AI visibility). |

Paste the rules into your `robots.txt` alongside your existing ones. A crawler follows the most specific group that names it, so a named group overrides `User-agent: *` for that crawler.

## Common mistakes

1. **Blocking GPTBot and thinking you've blocked ChatGPT search.** ChatGPT search uses `OAI-SearchBot`. GPTBot is for training.
2. **A CDN or firewall rule blocking bots** even though robots.txt allows them. robots.txt is only half the check; test the server response too.
3. **Blocking `Google-Extended` to leave AI Overviews.** It doesn't: AI Overviews use normal Googlebot crawling. `Google-Extended` controls Gemini training and grounding.

## Sources

- OpenAI: https://platform.openai.com/docs/bots
- Google: https://developers.google.com/search/docs/crawling-indexing/google-common-crawlers
- Perplexity: https://docs.perplexity.ai/guides/bots
- Apple: https://support.apple.com/en-us/119829
- Common Crawl: https://commoncrawl.org/ccbot

Spotted a new crawler or a change? Open an issue or a pull request.

## License

CC0 1.0: use it however you like, no attribution needed.
