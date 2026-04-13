---
name: tech-news-watch
description: Monitor major China and global technology news from the past 12 hours, including AI, compute, chips, cloud, internet platforms, brain-computer interfaces, robotics, embodied intelligence, frontier research, and public updates from influential technology leaders or researchers, then judge whether each item is worth publishing for a Chinese technology media or self-media audience. Use when the user asks to query, screen, rank, summarize, or recommend recent 科技热点/AI/算力/互联网/脑机接口/具身智能 news for Chinese publication.
---

# Tech News Watch

## Workflow

Use web browsing for every run; do not rely on memory for "past 12 hours" news. Treat the user's locale/timezone as the default unless they specify another market or time window.

1. Define the exact time window.
   - Use the current date/time and timezone.
   - State the window explicitly in the final answer, for example: `2026-04-13 02:00 to 2026-04-13 14:00 CST`.
   - Include items published or materially updated inside the window. Include older items only if a new official announcement, demo, paper update, product launch, regulatory action, funding/M&A disclosure, outage, security incident, or influential public-figure comment appeared inside the window.

2. Monitor source buckets in this order.
   - Official/primary sources: company blogs, product blogs, investor-relations pages, GitHub repositories/releases, research lab blogs, paper pages, regulator/government notices, exchange filings, and conference pages.
   - Major global technology media: The Verge, TechCrunch, Wired, Ars Technica, MIT Technology Review, The Information, Bloomberg Technology, Reuters Technology, CNBC Technology, WSJ Technology, Financial Times Technology, VentureBeat, Semafor Technology, IEEE Spectrum, Nature/Science technology coverage, and credible wire-service releases.
   - China technology and business media: 36Kr, LatePost, Jiemian, Caixin, Yicai, Leiphone, QbitAI, Machine Heart, InfoQ China, CSDN, IT Home, The Paper technology coverage, Securities Times technology coverage, and other reputable Chinese sources surfaced by search.
   - Public-figure signals: verified/public posts, interviews, and replies from notable founders, executives, researchers, investors, or policy voices. Prioritize OpenAI, Anthropic, Google DeepMind, Meta AI, xAI, Microsoft AI, Nvidia, AMD, TSMC, Broadcom, Apple, Tesla, Figure, Boston Dynamics, Unitree, DeepSeek, Moonshot, Zhipu, Baidu, Alibaba, Tencent, ByteDance, Huawei, Xiaomi, Tencent Robotics X, Neuralink, Synchron, Paradromics, and other entities the user names.

3. Use targeted queries rather than broad "tech news" searches.
   - AI/frontier model queries: `site:openai.com/blog OR site:anthropic.com/news AI`, `site:deepmind.google news model`, `site:meta.com AI research`, `site:x.ai news`, `AI model release benchmark safety eval`.
   - Compute/chips queries: `Nvidia GPU AI data center`, `AMD AI accelerator`, `TSMC advanced packaging`, `HBM supply`, `data center power AI`, `chip export controls`.
   - Internet/platform queries: `Google Microsoft Meta Apple ByteDance Tencent Alibaba product launch`, `antitrust platform AI search`, `cloud outage AI service`.
   - BCI/embodied intelligence queries: `brain computer interface Neuralink Synchron Paradromics`, `humanoid robot embodied AI Figure Tesla Optimus Unitree`, `robotics foundation model`.
   - Public-figure queries: `site:x.com <name> AI`, `site:linkedin.com/posts <name> AI`, `<name> said AI`, `<name> announces`, `<company> CEO AI`, `<researcher> model release`.
   - Chinese queries: `AI 大模型 最新`, `算力 芯片 数据中心 最新`, `脑机接口 最新`, `具身智能 机器人 最新`, `互联网 平台 AI 最新`.

4. Verify and deduplicate.
   - Merge duplicated reposts of the same event across media, official posts, and social platforms.
   - Prefer primary sources for facts: company announcement, paper, code release, filing, regulator page, official post, or conference page.
   - Use media reports for context and independent interpretation.
   - For each candidate, capture: event, source, publish/update time, URL, involved company/person/technology, geography, and the core factual change.
   - For social-media-only items, label the evidence level. If the post cannot be accessed or independently confirmed, mark it as `待核实` and do not rate it above `B`.
   - Separate verified facts from inference. Say when a recommendation is an inference from sources.

## What Counts As A Candidate

Include:

- Frontier AI: model launches, major capability/safety evaluations, agent products, multimodal products, pricing/API changes, major open-source releases, benchmark controversies, policy or safety shifts.
- Compute and chips: GPUs/AI accelerators, HBM, advanced packaging, data-center buildouts, cloud capacity, export controls, power/cooling, major orders or supply-chain constraints.
- Internet platforms: search, social, cloud, app-store, creator economy, advertising, antitrust, AI product integration, major outages/security incidents, and platform policy changes.
- Brain-computer interfaces: human trials, regulatory milestones, product demos, implants, clinical data, ethical/safety debates, and major funding or partnerships.
- Embodied intelligence and robotics: humanoid robots, robot foundation models, autonomous manipulation, factory/service deployment, safety incidents, hardware breakthroughs, and high-signal demos from credible labs or companies.
- Important people: founder/executive/researcher statements or personnel moves that change strategy, product direction, market expectations, or public debate.

Exclude:

- Low-quality market reports, SEO content, rumor reposts, anonymous screenshots, and generic listicles.
- Routine marketing posts, conference attendance, awards, minor app feature updates, and duplicate translations with no new facts.
- Pure finance/stock commentary unless tied to a concrete technology, product, supply-chain, regulatory, or strategy event.

## Topic Committee

Evaluate publication value like a compact Chinese tech self-media topic committee. Do not imitate any single outlet's style; distill the shared editorial instincts of strong domestic technology accounts: fast trend recognition, clear conflict, Chinese relevance, headline transmissibility, credible technical context, and risk control.

For every meaningful candidate, run these roles mentally:

- 流量主编: judge whether the event has a clear hook in the first 3 seconds. Look for famous names, model/GPU/robot/BCI keywords, dramatic capability change, business conflict, scarcity, controversy, "China vs global" comparison, practical user impact, or a strong visual/demo.
- 技术审稿: judge whether the technical claim is real, new, and explainable. Penalize vague demos, cherry-picked benchmarks, unverifiable screenshots, and "paper-only" items with no clear consequence.
- 产业编辑: judge whether the event changes competition, cost, supply chain, commercialization, regulation, talent, or platform power.
- 中国化编辑: judge whether Chinese readers have a reason to care now. Translate the event into a China angle: domestic benchmark, policy implication, supply-chain pressure, founder/developer opportunity, platform competition, consumer impact, or public debate.
- 社交传播编辑: judge whether the item can travel on WeChat, X/微博, 即刻, 视频号, 抖音/B站, or newsletters. Look for a crisp headline, contrast, quote, chart, demo clip, timeline, ranking, or "one chart explains" format.
- 风险编辑: judge whether the account could be misled or exposed by rumor, investment hype, medical/BCI claims, national-security framing, defamation, privacy, or overclaiming.

Use the committee to produce:

- `流量判断`: high / medium / low.
- `传播钩子`: the one strongest hook, not a generic summary.
- `反对意见`: the strongest reason not to publish.
- `委员会结论`: publish now, follow up, brief only, or pass.

## Publication Value Rubric

Score each candidate from 0 to 100 for a Chinese technology media or self-media account:

- Traffic potential, 0-25: has a strong hook, famous company/person, visible demo, controversy, practical impact, emotional tension, or topic density that can drive clicks/shares without clickbait.
- Technology significance, 0-20: reveals a meaningful capability jump, bottleneck, safety issue, product shift, research milestone, infrastructure change, or competitive move.
- China relevance, 0-20: affects Chinese companies, developers, supply chains, regulators, users, investors, AI/robotics/chip strategy, or global competition involving China.
- Source strength, 0-10: official/primary source or reputable major media; social-only items must be treated cautiously.
- Timeliness and novelty, 0-10: new inside the 12-hour window and not stale repackaging.
- Story packaging potential, 0-10: can become a clear Chinese angle with a headline, opening paragraph, comparison object, chart/demo/quote, and takeaway for founders, developers, product teams, investors, policy watchers, or general tech readers.
- Content risk control, 0-5: low legal, investment-advice, privacy, defamation, national-security, medical-claim, or rumor risk.

Classify recommendations:

- `A: 立即发布`: 80-100. Strong significance, verified source, and clear Chinese tech angle.
- `B: 值得跟进`: 65-79. Useful as a short item, newsletter entry, or article angle needing one more confirmation.
- `C: 可放入简讯`: 50-64. Mention briefly if space allows.
- `D: 暂不建议`: below 50, or fails hard-stop checks.

Hard-stop checks:

- Do not recommend items based only on rumors, anonymous posts, unverifiable screenshots, or inaccessible social-media claims.
- Do not turn demos into deployed products unless the source supports it.
- Do not overstate benchmark meaning, clinical claims for BCI, robot autonomy, safety, revenue, user adoption, or geopolitical implications.
- Do not rate a social-media-only claim above `B` unless confirmed by an official page, paper, code release, filing, or reputable media report.
- Do not recommend old news unless the new update inside the 12-hour window materially changes the story.

## Output Format

Default to Chinese. Keep the answer executive-readable and source-linked.

Start with:

- 检索时间窗
- 检索源清单: 官方/公司/论文代码、海外媒体、中国媒体、名人/社交信号分别列出
- 结论摘要: number of candidates found and the top recommendation

Then provide a ranked table:

| 排名 | 事件 | 来源/时间 | 来源类型 | 分数 | 级别 | 流量判断 | 传播钩子 | 中国发布角度 | 风险/待核实 |
|---|---|---|---|---:|---|---|---|---|---|

For each `A` or `B` item, add a short editorial brief:

- `一句话`: the core news in one sentence.
- `为什么重要`: 2-4 bullets focused on Chinese readers.
- `建议标题`: 2-3 Chinese headline options, avoiding clickbait.
- `写作角度`: choose one main angle: AI model/product, compute/chips, internet platform, BCI, embodied intelligence/robotics, policy/regulation, company strategy, research-to-product, public-figure signal, security/risk.
- `选题委员会`: summarize the committee view with `流量主编`, `技术审稿`, `中国化编辑`, and `风险编辑` in one short line each.
- `还需核实`: list missing facts or source gaps before publication.

If no publishable item is found, say so clearly and still list the strongest monitored leads with reasons for not publishing.

## Editorial Tone

Write for a professional Chinese technology account. Be concise, factual, and commercially aware. Prefer "这个海外/国内科技信号对中国读者意味着什么" over simple translation. Avoid hype, stock recommendations, unsupported geopolitical claims, and speculation about private motives.
