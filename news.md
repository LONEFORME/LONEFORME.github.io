---
layout: default
title: 热点新闻
---

<div class="news-header-box">
  <div class="news-title-row">
    <div>
      <h1 class="news-main-title">📰 热点新闻速览</h1>
      <p class="news-main-desc">时政国际、AI 与芯片、足球及综合资讯</p>
    </div>
    <div class="news-date-tag">
      <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="10"></circle><polyline points="12 6 12 12 16 14"></polyline></svg>
      <span>2026-12-29 02:01 抓取更新</span>
    </div>
  </div>
  <div class="news-search-bar">
    <svg class="news-search-icon" width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="11" cy="11" r="8"></circle><line x1="21" y1="21" x2="16.65" y2="16.65"></line></svg>
    <input type="search" id="news-search-input" class="news-search-input" aria-label="搜索新闻" placeholder="搜索标题、摘要、人物或信源" oninput="onNewsSearch(this.value)">
    <span id="news-search-count" class="news-search-count"></span>
  </div>
  <div class="news-nav-composite">
    <div class="news-channel-bar">
      <button class="channel-btn active" onclick="filterNewsChannel('all', this)">
        <span>🌟 全部动态</span>
        <span class="channel-count">58</span>
      </button>
      <button class="channel-btn" onclick="filterNewsChannel('shizheng', this)">
        <span>🏛️ 时政与国际</span>
        <span class="channel-count">15</span>
      </button>
      <button class="channel-btn" onclick="filterNewsChannel('keji', this)">
        <span>🤖 AI模型 & 芯片算力</span>
        <span class="channel-count">15</span>
      </button>
      <button class="channel-btn" onclick="filterNewsChannel('zuqiu', this)">
        <span>⚽ 英超与足球风云</span>
        <span class="channel-count">13</span>
      </button>
      <button class="channel-btn" onclick="filterNewsChannel('zonghe', this)">
        <span>📰 综合与社会</span>
        <span class="channel-count">15</span>
      </button>
      <button class="channel-btn" onclick="filterNewsChannel('source', this)">
        <span>🌐 媒体信源</span>
      </button>
    </div>
    <a href="{{ "/archive" | relative_url }}" class="archive-btn-compact" title="翻阅往期历史档案">
      <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="10"></circle><polyline points="12 6 12 12 16 14"></polyline></svg>
      <span>往期归档</span>
      <svg width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><polyline points="9 18 15 12 9 6"></polyline></svg>
    </a>
  </div>
</div>
<div class="news-overview-bar">
  <div class="ov-item"><span class="ov-num">58</span><span class="ov-label">今日动态</span></div>
  <div class="ov-item"><span class="ov-num">8</span><span class="ov-label">独立信源</span></div>
  <div class="ov-item"><span class="ov-num">4</span><span class="ov-label">覆盖频道</span></div>
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×15 · BBC×10</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.nytimes.com/2026/12/28/world/americas/cuba-us-strike-trump-gang-of-eight.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="The military operation, undertaken without congressional authorization, sets up another fight over presidential war powers just days before Democrats take control." data-title="Trump’s Decision to Strike Cuba Draws Swift Rebukes From Congress" data-date="12-29 01:38" data-source="纽约时报">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
        <span class="hero-featured-date">🕒 12-29 01:38</span>
      </div>
      <h2 class="hero-featured-title">Trump’s Decision to Strike Cuba Draws Swift Rebukes From Congress</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/china-calls-for-international-cooperation-in-new-all-encompassing-ai-bill-draft-guardrails-have-been-in-development-since-2017" target="_blank" rel="noopener" data-cat="keji" data-summary="China&#39;s top legislators set to review a sweeping AI law draft that hopes to unify existing rules, create an oversight body, and set tiered safety standards for domestic and foreign AI. The law is expected to pass next year." data-title="China calls for ‘international cooperation’ in new all-encompassing 81-article law — draft guardrails have been in development since 2017" data-date="12-29 02:00" data-source="Tom's Hardware">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
      </div>
      <p class="hero-sub-title">China calls for ‘international cooperation’ in new all-encompassing 81-article law — draft guardrails have been in development since 2017</p>
    </a>
    <a class="hero-sub-card" href="https://www.bbc.co.uk/sport/football/articles/cqzrrl5lxvlgo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Manchester United are open to the idea of selling Amad Diallo next month if it generates funds to bolster Mauricio Pochettino&#39;s squad." data-title="Man Utd transfer stance could open door to Amad exit" data-date="12-29 01:25" data-source="BBC">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-bbc">🇬🇧 BBC</span>
      </div>
      <p class="hero-sub-title">Man Utd transfer stance could open door to Amad exit</p>
    </a>
    <a class="hero-sub-card" href="https://www.theverge.com/gadgets/1062901/apple-watch-series-12-crunchyroll-deal-sale" target="_blank" rel="noopener" data-cat="zonghe" data-summary="If you didn’t get the Apple Watch you were hoping for this Christmas, you can still treat yourself to one for considerably less ahead of the new year. Right now, Amazon, Best Buy, and Target are once again selling the 42mm, GPS-enabled Apple Watch Series 12 for $299 ($100 off), which is its best price […]" data-title="The Apple Watch Series 12 is back to its best price ahead of the new year" data-date="12-29 01:16" data-source="The Verge">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-theverge">🌐 The Verge</span>
      </div>
      <p class="hero-sub-title">The Apple Watch Series 12 is back to its best price ahead of the new year</p>
    </a>
  </div>
</div>
<div class="news-grid">
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🏛️</span>
      <span class="news-category-title">时政要闻 & 国际动态</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.nytimes.com/2026/12/28/world/americas/cuba-us-strike-trump-gang-of-eight.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="The military operation, undertaken without congressional authorization, sets up another fight over presidential war powers just days before Democrats take control." data-title="Trump’s Decision to Strike Cuba Draws Swift Rebukes From Congress" data-date="12-29 01:38" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-29 01:38</span>
          <span class="news-item-title">Trump’s Decision to Strike Cuba Draws Swift Rebukes From Congress</span>
          <span class="news-value-point">💡 The military operation, undertaken without congressional authorization, …</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-29/10756334.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="据日本《每日新闻》12月28日报道，日本政府正在全国范围内推进用于储存枪弹、导弹等的弹药库扩建工作。" data-title="闪评 | 日本在全国范围增建弹药库 暗藏怎样的军事野心？" data-date="12-29 00:24" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-29 00:24</span>
          <span class="news-item-title">闪评 | 日本在全国范围增建弹药库 暗藏怎样的军事野心？</span>
          <span class="news-value-point">💡 据日本《每日新闻》12月28日报道，日本政府正在全国范围内推进用于储存枪弹、导弹等的弹药库扩建工作</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-29/10756333.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="澜沧江-湄公河合作第五次领导人会议于12月27日至29日在广西桂林举行。28日，会议通过《桂林宣言》等9份成果文件。" data-title="全球媒体聚焦 | 澜湄合作迈向2.0 六国共启金色新十年" data-date="12-29 00:17" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-29 00:17</span>
          <span class="news-item-title">全球媒体聚焦 | 澜湄合作迈向2.0 六国共启金色新十年</span>
          <span class="news-value-point">💡 澜沧江-湄公河合作第五次领导人会议于12月27日至29日在广西桂林举行</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/28/world/middleeast/arab-citizen-attacks-israeli-protesters.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="A spate of violence, mostly during antigovernment protests encouraged by former Prime Minister Benjamin Netanyahu, has left some Arabs afraid for their lives." data-title="Attacks on Arab Citizens by Israeli Protesters Create Climate of Fear" data-date="12-28 23:58" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-28 23:58</span>
          <span class="news-item-title">Attacks on Arab Citizens by Israeli Protesters Create Climate of Fear</span>
          <span class="news-value-point">💡 A spate of violence, mostly during antigovernment protests encouraged by…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-28/10756328.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月28日电(记者 刁炜)据报道，在遭到美军空袭后，古巴武装力量进入全面战备状态，古方还宣布将予以军事回应。" data-title="古巴可能对美做出哪些军事回应？" data-date="12-28 23:51" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-28 23:51</span>
          <span class="news-item-title">古巴可能对美做出哪些军事回应？</span>
          <span class="news-value-point">💡 中新网12月28日电(记者 刁炜)据报道，在遭到美军空袭后，古巴武装力量进入全面战备状态，古方还宣布将予以军事回应</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-28/10756281.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月28日电 综合消息：古巴国家主席迪亚斯-卡内尔28日在社交媒体上驳斥了美国政府对古巴发动军事袭击的理由。他强调，古巴从未采购或研制用于攻击美国领土的进攻性武器，今后也不会这样做。" data-title="古巴国家主席否认美国指控 多国发声谴责美方军事行动" data-date="12-28 23:16" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-28 23:16</span>
          <span class="news-item-title">古巴国家主席否认美国指控 多国发声谴责美方军事行动</span>
          <span class="news-value-point">💡 中新社北京12月28日电 综合消息：古巴国家主席迪亚斯-卡内尔28日在社交媒体上驳斥了美国政府对古巴发动军事袭击的理由</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-28/10756275.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社吉隆坡12月28日电 (记者 刘育英)随着马来西亚近期政治风波持续发酵，最高元首易卜拉欣介入政局，谕令联邦政府维持现状，并同意总理安瓦尔提出的内阁小幅改组建议。安瓦尔28日表示，将于29日在霹雳州怡保宣布内阁小幅改组安排。" data-title="马来西亚最高元首介入政局 总理安瓦尔将小幅改组内阁" data-date="12-28 23:16" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-28 23:16</span>
          <span class="news-item-title">马来西亚最高元首介入政局 总理安瓦尔将小幅改组内阁</span>
          <span class="news-value-point">💡 中新社吉隆坡12月28日电 (记者 刘育英)随着马来西亚近期政治风波持续发酵，最高元首易卜拉欣介入政局，谕令联邦政府维持现状，并同意总理安瓦尔提…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-28/10756267.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网吉隆坡12月28日电 (记者 刘育英)据马来西亚当地媒体28日报道，马来西亚南部柔佛州水灾灾情加剧，截至当日下午4时，全州临时安置的灾民人数增至407人，较当日中午的206人接近翻倍。" data-title="马来西亚柔佛州水灾灾情加剧 临时安置灾民增至407人" data-date="12-28 23:15" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-28 23:15</span>
          <span class="news-item-title">马来西亚柔佛州水灾灾情加剧 临时安置灾民增至407人</span>
          <span class="news-value-point">💡 中新网吉隆坡12月28日电 (记者 刘育英)据马来西亚当地媒体28日报道，马来西亚南部柔佛州水灾灾情加剧，截至当日下午4时，全州临时安置的灾民人…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-28/10756261.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京12月28日电 哈瓦那消息：综合路透社、法新社报道，包括德国汉莎航空和美国航空在内的多家航空公司28日取消了飞往古巴的航班，或宣布将避开古巴领空。当天早些时候，美国对古巴发动军事袭击，古巴航空运输受到干扰。" data-title="美国袭击古巴波及国际航班 多家航司调整古巴航线" data-date="12-28 23:14" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-28 23:14</span>
          <span class="news-item-title">美国袭击古巴波及国际航班 多家航司调整古巴航线</span>
          <span class="news-value-point">💡 中新网北京12月28日电 哈瓦那消息：综合路透社、法新社报道，包括德国汉莎航空和美国航空在内的多家航空公司28日取消了飞往古巴的航班，或宣布将避…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-28/10756324.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月28日电 综合外媒报道，古巴外长罗德里格斯28日表示，在美国袭击古巴这“卑鄙的军事侵略”之前、期间、之后，古巴没有与美国政府进行任何谈判。" data-title="古巴外长：美国袭击古巴是卑鄙的军事侵略，之前、期间、之后，古巴从未与美国谈判" data-date="12-28 23:11" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-28 23:11</span>
          <span class="news-item-title">古巴外长：美国袭击古巴是卑鄙的军事侵略，之前、期间、之后，古巴从未与美国谈判</span>
          <span class="news-value-point">💡 中新网12月28日电 综合外媒报道，古巴外长罗德里格斯28日表示，在美国袭击古巴这“卑鄙的军事侵略”之前、期间、之后，古巴没有与美国政府进行任何…</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cq622ekp6e36o/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="shizheng" data-summary="特朗普（川普）称，美军部队在其指示下对古巴发动“精确打击”，摧毁对方“数量相当庞大”的武器。" data-title="特朗普称美军“精准攻击”哈瓦那设施 古巴宣布断交" data-date="12-28 22:43" data-source="BBC">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-28 22:43</span>
          <span class="news-item-title">特朗普称美军“精准攻击”哈瓦那设施 古巴宣布断交</span>
          <span class="news-value-point">💡 特朗普（川普）称，美军部队在其指示下对古巴发动“精确打击”，摧毁对方“数量相当庞大”的武器</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-28/10756284.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月28日电 12月28日，中国国务院总理李强在广西桂林会见来华出席澜沧江－湄公河合作第五次领导人会议的老挝总理沙伦赛。" data-title="李强会见老挝总理沙伦赛" data-date="12-28 22:07" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-28 22:07</span>
          <span class="news-item-title">李强会见老挝总理沙伦赛</span>
          <span class="news-value-point">💡 中新社北京12月28日电 12月28日，中国国务院总理李强在广西桂林会见来华出席澜沧江－湄公河合作第五次领导人会议的老挝总理沙伦赛</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-28/10756280.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月28日电 12月28日，中国国务院总理李强在广西桂林会见来华出席澜沧江－湄公河合作第五次领导人会议的越南总理黎明兴。" data-title="李强会见越南总理黎明兴" data-date="12-28 22:07" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-28 22:07</span>
          <span class="news-item-title">李强会见越南总理黎明兴</span>
          <span class="news-value-point">💡 中新社北京12月28日电 12月28日，中国国务院总理李强在广西桂林会见来华出席澜沧江－湄公河合作第五次领导人会议的越南总理黎明兴</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-28/10756227.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="丨天天学习丨“十五五”开局之年，中国元首外交蹄疾步稳，世界各国“向东看”的态势愈加鲜明。" data-title="近观2026｜元首外交引领双向奔赴" data-date="12-28 22:06" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-28 22:06</span>
          <span class="news-item-title">近观2026｜元首外交引领双向奔赴</span>
          <span class="news-value-point">💡 丨天天学习丨“十五五”开局之年，中国元首外交蹄疾步稳，世界各国“向东看”的态势愈加鲜明</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-28/10756226.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="2026年是中国共产党成立105周年，中国工农红军长征胜利90周年，也是“十五五”开局之年。" data-title="我将无我 不负人民" data-date="12-28 22:05" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-28 22:05</span>
          <span class="news-item-title">我将无我 不负人民</span>
          <span class="news-value-point">💡 2026年是中国共产党成立105周年，中国工农红军长征胜利90周年，也是“十五五”开局之年</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/china-calls-for-international-cooperation-in-new-all-encompassing-ai-bill-draft-guardrails-have-been-in-development-since-2017" target="_blank" rel="noopener" data-cat="keji" data-summary="China&#39;s top legislators set to review a sweeping AI law draft that hopes to unify existing rules, create an oversight body, and set tiered safety standards for domestic and foreign AI. The law is expected to pass next year." data-title="China calls for ‘international cooperation’ in new all-encompassing 81-article law — draft guardrails have been in development since 2017" data-date="12-29 02:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-29 02:00</span>
          <span class="news-item-title">China calls for ‘international cooperation’ in new all-encompassing 81-article law — draft guardrails have been in development since 2017</span>
          <span class="news-value-point">💡 China's top legislators set to review a sweeping AI law draft that hopes…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/big-tech/u-s-sanctioned-irish-kinahan-cartel-allegedly-bribed-senior-nvidia-employee-for-ai-chips-for-middle-eastern-supply-chain-report-cites-usd100-000-cash-payment-perks-and-fixer-photo" target="_blank" rel="noopener" data-cat="keji" data-summary="Nvidia&#39;s Middle Eastern supply chain may have been infiltrated by the Kinahan cartel amid claims that a senior employee has been bribed in exchange for the company&#39;s AI chips." data-title="U.S.-sanctioned Irish Kinahan cartel allegedly bribed senior Nvidia employee for AI chips for Middle Eastern supply chain — report cites $100,000 cash payment, perks, and fixer photo" data-date="12-29 01:35" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-29 01:35</span>
          <span class="news-item-title">U.S.-sanctioned Irish Kinahan cartel allegedly bribed senior Nvidia employee for AI chips for Middle Eastern supply chain — report cites $100,000 cash payment, perks, and fixer photo</span>
          <span class="news-value-point">💡 Nvidia's Middle Eastern supply chain may have been infiltrated by the Ki…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/motherboards/asrock-shows-off-new-intel-z990-motherboards-other-pc-components-ahead-of-ces-2027-next-gen-boards-520hz-triple-mode-gaming-monitor-3-000w-supply-and-more-teased-before-the-show-opens" target="_blank" rel="noopener" data-cat="keji" data-summary="ASRock&#39;s sneak peek gives us a lot to look forward to at CES 2027. From new Z990 boards with M.2 sockets above the PCIe slot to massive 3,000W power supplies, new monitors, and AIOs, we&#39;ll be busy at CES" data-title="ASRock shows off new Intel Z990 motherboards, other PC components ahead of CES 2027 — next-gen boards, 520Hz triple-mode gaming monitor, 3,000W supply,and more teased before the show opens" data-date="12-29 00:50" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-29 00:50</span>
          <span class="news-item-title">ASRock shows off new Intel Z990 motherboards, other PC components ahead of CES 2027 — next-gen boards, 520Hz triple-mode gaming monitor, 3,000W supply,and more teased before the show opens</span>
          <span class="news-value-point">💡 ASRock's sneak peek gives us a lot to look forward to at CES 2027. From …</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/anthropic-engineer-says-claude-should-be-allowed-to-kill-in-some-circumstances-compares-lethal-ai-autonomy-to-police-military-and-congressionally-authorized-acts-of-war" target="_blank" rel="noopener" data-cat="keji" data-summary="In a now-deleted X post, Anthropic engineer Michael Graczyk said that Claude &quot;should be allowed to kill in some circumstances,&quot; with guardrails similar to those employed for police, the military, or governments. The post centers around Anthropic&#39;s revised &quot;Claude Constitution,&quot; which forbids killing &quot;a large fraction of humanity&quot; but makes no menti" data-title="Anthropic engineer says Claude &#39;should be allowed to kill in some circumstances&#39;" data-date="12-29 00:27" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-29 00:27</span>
          <span class="news-item-title">Anthropic engineer says Claude 'should be allowed to kill in some circumstances'</span>
          <span class="news-value-point">💡 In a now-deleted X post, Anthropic engineer Michael Graczyk said that Cl…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/power-supplies/cooler-master-mwe-gold-1000-v4-power-supply-review" target="_blank" rel="noopener" data-cat="keji" data-summary="Cooler Master scales its fourth-generation MWE Gold up to 1000W, keeping GPU Shield and the compact 140 mm chassis while adding Cybenetics Platinum certification at a sensible price." data-title="Cooler Master MWE Gold 1000 V4 power supply review: Platinum certified, accurately priced" data-date="12-29 00:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-29 00:00</span>
          <span class="news-item-title">Cooler Master MWE Gold 1000 V4 power supply review: Platinum certified, accurately priced</span>
          <span class="news-value-point">💡 Cooler Master scales its fourth-generation MWE Gold up to 1000W, keeping…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/048/808.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 28 日消息，据美通社（PR Newswire）于美国东部时间 12 月 28 日发布的官方新闻稿，LG Innotek CEO 文赫洙（Moon Hyuksoo）当天宣布将参加 CES 2027 消费电子展，发布多款面向物理 AI（Physical AI）时代的机器人与自动驾驶创新解决方案。CES 2027 将于 2027 年 1 月 6 日至 9 日在美国拉斯维加斯举行，LG Innotek 将在拉斯维加斯会议中心（LVCC）西厅入口处设立展位，集中展出约 40 款融合传感、连接、边缘 AI 计算与控制等底层核心技术的物理 AI 产品。LG Innotek 相关负责人表示，此次展出的设计目标是展示公司在整个物理 AI 生态中的综合解决方案能力，覆盖从识别物体、处理信息" data-title="LG Innotek 将在 CES 2027 展出约 40 款物理 AI 产品，含人形机器人掌心镜头" data-date="12-28 23:15" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-28 23:15</span>
          <span class="news-item-title">LG Innotek 将在 CES 2027 展出约 40 款物理 AI 产品，含人形机器人掌心镜头</span>
          <span class="news-value-point">💡 IT之家 12 月 28 日消息，据美通社（PR Newswire）于美国东部时间 12 月 28 日发布的官方新闻稿，LG Innotek C…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/ai-artificial-intelligence/1062867/trump-export-controls-modernization-act" target="_blank" rel="noopener" data-cat="keji" data-summary="President Donald Trump says he won&#39;t sign an export control bill limiting China&#39;s access to advanced AI chips, but will allow it to become law, as reported earlier by CNBC. In a Truth Social post on Sunday, Trump writes that the new legislation is &quot;misguided&quot; and will do &quot;serious damage to our relationship with China.&quot; […]" data-title="Trump refuses to sign tougher AI export control bill — but will let it become law" data-date="12-28 23:13" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-28 23:13</span>
          <span class="news-item-title">Trump refuses to sign tougher AI export control bill — but will let it become law</span>
          <span class="news-value-point">💡 President Donald Trump says he won't sign an export control bill limitin…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/048/787.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 28 日消息，腾讯混元今日公布了物理世界智能体研究成果 Hypa（Hunyuan Physical Agent），探索将通用 AI 智能体从数字世界拓展至物理世界的方法，并基于 Hy4 基座模型训练出了专门面向机器人操作的 Hy4-Hypa 模型。腾讯混元团队认为，物理世界并不需要一套与数字世界完全割裂的新智能，而是可以在现有通用数字智能体的基础上继续发展。 编程智能体和计算机操作智能体已经具备机器人所需的推理、任务规划、工具调用及长程执行等核心能力。任务成功率与 Token 费用的帕累托前沿。横轴为对数刻度的每个任务平均 Token 费用，纵轴为模型在 RoboDojo 和 RoboTwin 2.0 上的平均任务成功率。绿色连线表示帕累托前沿。基于这一思路，Hypa 直" data-title="腾讯混元发布物理世界智能体 Hypa，让通用 AI 智能体也能操控机器人" data-date="12-28 22:47" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-28 22:47</span>
          <span class="news-item-title">腾讯混元发布物理世界智能体 Hypa，让通用 AI 智能体也能操控机器人</span>
          <span class="news-value-point">💡 IT之家 12 月 28 日消息，腾讯混元今日公布了物理世界智能体研究成果 Hypa（Hunyuan Physical Agent），探索将通用…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-28/10756304.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="中新网杭州12月28日电 (郭其钰)当生成式人工智能加速改写内容生产逻辑，“只闻其声、不见其人”的语音直播，反而站在了技术与人文交汇的聚光灯下。" data-title="AI浪潮中语音直播向何处去？业界共探声音经济人本价值" data-date="12-28 22:11" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-28 22:11</span>
          <span class="news-item-title">AI浪潮中语音直播向何处去？业界共探声音经济人本价值</span>
          <span class="news-value-point">💡 中新网杭州12月28日电 (郭其钰)当生成式人工智能加速改写内容生产逻辑，“只闻其声、不见其人”的语音直播，反而站在了技术与人文交汇的聚光灯下</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/ai-artificial-intelligence/1062169/gmail-ai-inbox-meta-muse-chatgpt-dots-agents" target="_blank" rel="noopener" data-cat="keji" data-summary="I never want to look directly into my email inbox ever again. I delete the emails, then they come right back the next day. I unsubscribe from a list, and then somehow I&#39;m signed right back up. Managing an inbox is a chore that&#39;s rarely worth the effort. But I think the time is near […]" data-title="I’m ready to hand my inbox over to AI" data-date="12-28 21:00" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-28 21:00</span>
          <span class="news-item-title">I’m ready to hand my inbox over to AI</span>
          <span class="news-value-point">💡 I never want to look directly into my email inbox ever again. I delete t…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/ai-artificial-intelligence/1061012/ai-race-rush-openai-anthropic-win" target="_blank" rel="noopener" data-cat="keji" data-summary="Whatever it is we&#39;re trying to achieve with AI, it feels like we&#39;re not doing it fast enough. We hear so much about the great AI race - the wonderfully versatile excuse for everything from spending extraordinary sums of money on compute and unleashing torrents of slop to relaxing safety standards and accelerating the development […]" data-title="The AI race to where?" data-date="12-28 20:00" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-28 20:00</span>
          <span class="news-item-title">The AI race to where?</span>
          <span class="news-value-point">💡 Whatever it is we're trying to achieve with AI, it feels like we're not …</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/519945.html" target="_blank" rel="noopener" data-cat="keji" data-summary="巨头集体拉闸" data-title="突发！谷歌给Gemini数学能力上锁，碰这三条红线直接拒答" data-date="12-28 15:32" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-28 15:32</span>
          <span class="news-item-title">突发！谷歌给Gemini数学能力上锁，碰这三条红线直接拒答</span>
          <span class="news-value-point">💡 巨头集体拉闸</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/519915.html" target="_blank" rel="noopener" data-cat="keji" data-summary="成本节省率最高达66.5%" data-title="openJiuwen JiuwenRouter拿下模型路由双榜第一：在质量不降的前提下实现显著降本" data-date="12-28 15:02" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-28 15:02</span>
          <span class="news-item-title">openJiuwen JiuwenRouter拿下模型路由双榜第一：在质量不降的前提下实现显著降本</span>
          <span class="news-value-point">💡 成本节省率最高达66.5%</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/519897.html" target="_blank" rel="noopener" data-cat="keji" data-summary="通过一条可以持续数月的主对话，最多同时推进20项独立任务。" data-title="MiniMax公开AI管家Bunny底层架构，一个窗口统筹20项并行任务" data-date="12-28 13:51" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-28 13:51</span>
          <span class="news-item-title">MiniMax公开AI管家Bunny底层架构，一个窗口统筹20项并行任务</span>
          <span class="news-value-point">💡 通过一条可以持续数月的主对话，最多同时推进20项独立任务</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cmy00p53r1nko/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="keji" data-summary="这家公司因涉嫌走私芯片，以及一名前高层与黄仁勋的婚外情而受到审查。" data-title="Nvidia 芯片丑闻：新加坡率先起诉 Megaspeed" data-date="12-28 12:43" data-source="BBC">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-28 12:43</span>
          <span class="news-item-title">Nvidia 芯片丑闻：新加坡率先起诉 Megaspeed</span>
          <span class="news-value-point">💡 这家公司因涉嫌走私芯片，以及一名前高层与黄仁勋的婚外情而受到审查</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">13 条</span>
    </div>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cqzrrl5lxvlgo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Manchester United are open to the idea of selling Amad Diallo next month if it generates funds to bolster Mauricio Pochettino&#39;s squad." data-title="Man Utd transfer stance could open door to Amad exit" data-date="12-29 01:25" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-29 01:25</span>
          <span class="news-item-title">Man Utd transfer stance could open door to Amad exit</span>
          <span class="news-value-point">💡 Manchester United are open to the idea of selling Amad Diallo next month…</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c6700jl72718o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="BBC Sport football expert Chris Sutton takes on superstar DJ Paul Oakenfold, plus the BBC readers and AI, with his predictions for the midweek Premier League fixtures." data-title="Sutton&#39;s predictions v superstar DJ Paul Oakenfold" data-date="12-29 00:21" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-29 00:21</span>
          <span class="news-item-title">Sutton's predictions v superstar DJ Paul Oakenfold</span>
          <span class="news-value-point">💡 BBC Sport football expert Chris Sutton takes on superstar DJ Paul Oakenf…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13628032/premier-league-talking-points-as-spurs-face-brighton-test-man-utd-chase-back-to-back-wins-aston-villa-and-liverpool-prepare-for-shoot-out" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="PL talking points: Spurs attack face tough test as pressure ramps up on Moyes" data-title="PL talking points: Spurs attack face tough test as pressure ramps up on Moyes" data-date="12-28 23:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-28 23:30</span>
          <span class="news-item-title">PL talking points: Spurs attack face tough test as pressure ramps up on Moyes</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c64gg9rz24pxo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="BBC Sport chief football writer Phil McNulty gives his verdict on every Premier League team so far this season." data-title="McNulty&#39;s Premier League half-term report: How have teams fared so far?" data-date="12-28 20:02" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-28 20:02</span>
          <span class="news-item-title">McNulty's Premier League half-term report: How have teams fared so far?</span>
          <span class="news-value-point">💡 BBC Sport chief football writer Phil McNulty gives his verdict on every …</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025492/man-utd-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Man Utd latest: Tielemans backs Rashford to play &#39;massive&#39; role after ending goal drought" data-title="Man Utd latest: Tielemans backs Rashford to play &#39;massive&#39; role after ending goal drought" data-date="12-28 20:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-28 20:00</span>
          <span class="news-item-title">Man Utd latest: Tielemans backs Rashford to play 'massive' role after ending goal drought</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13628030/diego-gomez-brightons-midfielder-turned-winger-is-the-premier-leagues-most-unique-player" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Alvaro Arbeloa had warned his Fulham players to be wary of Brighton&#39;s diagonal passes out to Diego Gomez. &quot;We knew that they like to play long to the right side and try to win the second ball,&quot; he said afterwards. But stopping them is another thing." data-title="Why Gomez is the Premier League&#39;s most unusual player" data-date="12-28 17:29" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-28 17:29</span>
          <span class="news-item-title">Why Gomez is the Premier League's most unusual player</span>
          <span class="news-value-point">💡 Alvaro Arbeloa had warned his Fulham players to be wary of Brighton's di…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13627816/geronimo-rulli-who-is-the-manchester-city-goalkeeper-set-to-replace-gianluigi-donnarumma-in-enzo-marescas-side" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="In the summer, Geronimo Rulli received a phone call from Manchester City that presented him with a major career decision: remain at Marseille as their first-choice goalkeeper or move to the Etihad Stadium to become Gianluigi Donnarumma&#39;s deputy." data-title="Geronimo! Is Rulli good enough to replace Donnarumma for Man City?" data-date="12-28 16:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-28 16:00</span>
          <span class="news-item-title">Geronimo! Is Rulli good enough to replace Donnarumma for Man City?</span>
          <span class="news-value-point">💡 In the summer, Geronimo Rulli received a phone call from Manchester City…</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c9kggrzydz8ko?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在本赛季英超联赛的每一轮比赛之后，特洛伊·迪尼（ Troy Deeney ）都给了我们本周最佳球队。你同意他的选择吗？" data-title="Who has made Troy&#39;s Premier League team of the week?" data-date="12-28 07:56" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-28 07:56</span>
          <span class="news-item-title">谁入选了特洛伊本周的英超联赛球队？</span>
          <span class="news-item-title-en">Who has made Troy's Premier League team of the week?</span>
          <span class="news-value-point">💡 在本赛季英超联赛的每一轮比赛之后，特洛伊·迪尼（ Troy Deeney ）都给了我们本周最佳球队</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/ck86634eg437o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Arsenal are top of the Premier League, but nine games without a clean sheet has given their title rivals hope." data-title="Two wins and no clean sheets in nine - Arsenal keep giving other clubs hope" data-date="12-28 07:21" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-28 07:21</span>
          <span class="news-item-title">Two wins and no clean sheets in nine - Arsenal keep giving other clubs hope</span>
          <span class="news-value-point">💡 Arsenal are top of the Premier League, but nine games without a clean sh…</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cqrkkej1kjmro?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Crystal Palace boss Thomas Frank praises his side&#39;s performance against Arsenal, but feels the Premier League leaders&#39; goal should have been ruled out for handball." data-title="&#39;VAR needs more cameras&#39; - Frank unhappy but was Havertz goal handball?" data-date="12-28 07:01" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-28 07:01</span>
          <span class="news-item-title">'VAR needs more cameras' - Frank unhappy but was Havertz goal handball?</span>
          <span class="news-value-point">💡 Crystal Palace boss Thomas Frank praises his side's performance against …</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13627908/arsenal-accused-of-complacency-after-crystal-palace-draw-as-premier-league-lead-cut-to-four-points" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Roy Keane accused Arsenal off &quot;slacking off&quot; and &quot;giving teams hope&quot; after throwing away their lead in a 1-1 draw at Crystal Palace." data-title="Keane: &#39;Complacent&#39; Arsenal slacking and giving teams hope" data-date="12-28 06:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-28 06:00</span>
          <span class="news-item-title">Keane: 'Complacent' Arsenal slacking and giving teams hope</span>
          <span class="news-value-point">💡 Roy Keane accused Arsenal off "slacking off" and "giving teams hope" aft…</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cqn44m149vjro?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Marcus Rashford ends his 756-day wait for a Manchester United goal - but no corners have been turned just yet, writes Simon Stone." data-title="Rashford ends two-year wait for Man Utd goal - but no corner turned yet" data-date="12-28 05:11" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-28 05:11</span>
          <span class="news-item-title">Rashford ends two-year wait for Man Utd goal - but no corner turned yet</span>
          <span class="news-value-point">💡 Marcus Rashford ends his 756-day wait for a Manchester United goal - but…</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cr744enppxeeo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="How Crystal Palace and Arsenal&#39;s players rated following their Premier League draw at Selhurst Park." data-title="Disasi defiant, Tzolis struggles - Palace v Arsenal ratings" data-date="12-28 05:09" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-28 05:09</span>
          <span class="news-item-title">Disasi defiant, Tzolis struggles - Palace v Arsenal ratings</span>
          <span class="news-value-point">💡 How Crystal Palace and Arsenal's players rated following their Premier L…</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.theverge.com/gadgets/1062901/apple-watch-series-12-crunchyroll-deal-sale" target="_blank" rel="noopener" data-cat="zonghe" data-summary="If you didn’t get the Apple Watch you were hoping for this Christmas, you can still treat yourself to one for considerably less ahead of the new year. Right now, Amazon, Best Buy, and Target are once again selling the 42mm, GPS-enabled Apple Watch Series 12 for $299 ($100 off), which is its best price […]" data-title="The Apple Watch Series 12 is back to its best price ahead of the new year" data-date="12-29 01:16" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-29 01:16</span>
          <span class="news-item-title">The Apple Watch Series 12 is back to its best price ahead of the new year</span>
          <span class="news-value-point">💡 If you didn’t get the Apple Watch you were hoping for this Christmas, yo…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/dram/us-removes-ban-from-chinas-premiere-memory-chip-maker-to-allow-more-dram-to-flow-to-federal-contractors-cxmt-removed-from-list-of-barred-chinese-military-companies" target="_blank" rel="noopener" data-cat="zonghe" data-summary="The U.S. Department of Defense issued a notice removing Chinese memory maker ChangXin Memory Technologies, or CXMT, from a list of Chinese military companies." data-title="US removes ban from China’s premiere memory chip maker to allow more DRAM to flow to federal contractors — CXMT removed from list of barred Chinese military companies" data-date="12-29 01:15" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-29 01:15</span>
          <span class="news-item-title">US removes ban from China’s premiere memory chip maker to allow more DRAM to flow to federal contractors — CXMT removed from list of barred Chinese military companies</span>
          <span class="news-value-point">💡 The U.S. Department of Defense issued a notice removing Chinese memory m…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/27/weather/noreaster-storm-snow-rain-wind.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="The Mid-Atlantic and Northeast on Monday contended with what a forecaster called “just nasty” weather conditions, days after another storm disrupted holiday travel." data-title="Nor’easter Batters the East Coast With Rain, Snow and High Winds" data-date="12-29 00:43" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-29 00:43</span>
          <span class="news-item-title">Nor’easter Batters the East Coast With Rain, Snow and High Winds</span>
          <span class="news-value-point">💡 The Mid-Atlantic and Northeast on Monday contended with what a forecaste…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/28/business/media/taylor-swift-kansas-city.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="The pop princess pledged her loyalty to Travis Kelce’s team and vibes. Their love story has created a mini industry for boutiques, hair salons and even a look-alike." data-title="Kansas City’s Taylor Swift Era Has Been Good for Business" data-date="12-29 00:39" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-29 00:39</span>
          <span class="news-item-title">Kansas City’s Taylor Swift Era Has Been Good for Business</span>
          <span class="news-value-point">💡 The pop princess pledged her loyalty to Travis Kelce’s team and vibes. T…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-29/10756335.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="热雪新疆e起来·冰雪丝路向未来丨在青河县感受边境小城的“热”雪沸腾" data-title="在青河县感受边境小城的“热”雪沸腾" data-date="12-29 00:30" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-29 00:30</span>
          <span class="news-item-title">在青河县感受边境小城的“热”雪沸腾</span>
          <span class="news-value-point">💡 热雪新疆e起来·冰雪丝路向未来丨在青河县感受边境小城的“热”雪沸腾</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/darts/news/12040/13627181/world-darts-championship-luke-littler-and-beau-greaves-are-a-couple-of-wins-away-from-a-quarter-final-showdown-at-alexandra-palace" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Luke Littler and Beau Greaves return to the Alexandra Palace stage on Tuesday evening with the pair just ONE win away from a blockbuster quarter-final showdown." data-title="Are Littler and Greaves heading for a quarter-final showdown at Ally Pally?" data-date="12-29 00:25" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-29 00:25</span>
          <span class="news-item-title">利特勒和格里夫斯是否将会在阿里·帕利上演四分之一决赛的对决？</span>
          <span class="news-item-title-en">Are Littler and Greaves heading for a quarter-final showdown at Ally Pally?</span>
          <span class="news-value-point">💡 Luke Littler and Beau Greaves return to the Alexandra Palace stage on Tu…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/darts/live-blog/12040/13627284/world-darts-championship-live-latest-scores-highlights-as-luke-humphries-gary-anderson-archie-self-feature-at-alexandra-palace" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Anderson delivers Ally Pally statement | &#39;Hood struggled and I took advantage!&#39;" data-title="Anderson delivers Ally Pally statement | &#39;Hood struggled and I took advantage!&#39;" data-date="12-29 00:25" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-29 00:25</span>
          <span class="news-item-title">Anderson delivers Ally Pally statement | 'Hood struggled and I took advantage!'</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/048/811.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 29 日消息，Epic 今日送出的游戏是《异形：隔离（Alien: Isolation）》，原价 198 元，游戏不支持中文，一旦领取永久入库，限时 24 小时。下一款免费游戏将于 12 月 30 日公布。领取链接：《Alien: Isolation》IT之家附《Alien: Isolation》游戏简介：在《Alien: Isolation》这款以持续恐惧和致命危险气氛为背景的生存恐怖游戏中，发掘恐惧的真正意义。你将如何生存下来？Ellen Ripley 离开地球的时候向她的女儿承诺，她将在女儿 11 岁生日时归来一同庆祝。但她一直没有回来。十五年后，Amanda Ripley 了解到，她的母亲所在的船上的飞行记录仪已经被找了回来。于是，Amanda 来到 Sevast" data-title="Epic 喜加一：原价 198 元《异形：隔离》游戏免费领取" data-date="12-29 00:05" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-29 00:05</span>
          <span class="news-item-title">Epic 喜加一：原价 198 元《异形：隔离》游戏免费领取</span>
          <span class="news-value-point">💡 IT之家 12 月 29 日消息，Epic 今日送出的游戏是《异形：隔离（Alien: Isolation）》，原价 198 元，游戏不支持中文…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/watch/video/13628118/watch-fishery-lane-takes-them-all-the-way-in-the-welsh-grand-national" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Fishery Lane crowns a Dan Skelton four-timer at Chepstow with a hard-fought success in the Welsh Grand National" data-title="Fishery Lane takes them all the way in the Welsh Grand National!" data-date="12-28 23:58" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-28 23:58</span>
          <span class="news-item-title">Fishery Lane takes them all the way in the Welsh Grand National!</span>
          <span class="news-value-point">💡 Fishery Lane crowns a Dan Skelton four-timer at Chepstow with a hard-fou…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/27/weather/rain-snow-california.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="The additional precipitation this week follows back-to-back storms." data-title="Days of Rain and Snow Predicted for California" data-date="12-28 23:56" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-28 23:56</span>
          <span class="news-item-title">Days of Rain and Snow Predicted for California</span>
          <span class="news-value-point">💡 The additional precipitation this week follows back-to-back storms.</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/tech/1062898/springer-nature-outage-cyberattack" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Nature, BioMed Central, and other websites from Springer Nature have been unavailable for three days after the publisher detected a cyberattack on December 24th, Bleeping Computer reports. Springer Nature said in a LinkedIn post on Friday that it had &quot;proactively suspended some systems&quot; while it investigated the cybersecurity incident, noting that" data-title="Springer Nature’s websites have been offline for days after a cyberattack" data-date="12-28 23:46" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-28 23:46</span>
          <span class="news-item-title">Springer Nature’s websites have been offline for days after a cyberattack</span>
          <span class="news-value-point">💡 Nature, BioMed Central, and other websites from Springer Nature have bee…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-28/10756330.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="2026年即将过去，这一年，国家发展照亮每个人的前行路。新年前夕，我们走近三位普通劳动者，看他们如何一路向前，一路收获，把日子越过越有盼头。" data-title="日子越过越有盼头！2026一路向前一路收获" data-date="12-28 23:46" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-28 23:46</span>
          <span class="news-item-title">日子越过越有盼头！2026一路向前一路收获</span>
          <span class="news-value-point">💡 2026年即将过去，这一年，国家发展照亮每个人的前行路</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/cricket/news/12040/13628076/david-bedinghams-monster-knock-spurs-south-africa-to-commanding-385-run-lead-over-england-on-third-day-of-second-test" target="_blank" rel="noopener" data-cat="zonghe" data-summary="David Bedingham&#39;s epic 182 pushed South Africa into the driving seat at stumps on day three of the second Test, as they took a 385-run lead on what was a frustrating day for England&#39;s bowlers." data-title="Bedingham&#39;s monster knock spurs South Africa to big lead over England" data-date="12-28 23:40" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-28 23:40</span>
          <span class="news-item-title">Bedingham's monster knock spurs South Africa to big lead over England</span>
          <span class="news-value-point">💡 David Bedingham's epic 182 pushed South Africa into the driving seat at …</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/racing/news/12040/13628119/final-demand-roared-home-to-be-crowned-savills-king-at-leopardstown" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Final Demand confirmed his John Durkan success was no fluke when again seeing off his top-class stablemates to land the Savills Chase at Leopardstown." data-title="Final Demand roared home to be crowned Savills king" data-date="12-28 23:37" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-28 23:37</span>
          <span class="news-item-title">Final Demand roared home to be crowned Savills king</span>
          <span class="news-value-point">💡 Final Demand confirmed his John Durkan success was no fluke when again s…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/video-games/nintendo/unreleased-nintendo-switch-2-homebrew-said-to-put-pc-games-on-the-console-ounce86-runs-linux-with-windows-and-x86-translation-layers-to-play-various-3d-titles-smoothly" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Ounce86 is an upcoming homebrew for the Switch 2, making PC games playable using Linux and Windows compatibility layers." data-title="Unreleased Nintendo Switch 2 homebrew said to put PC games on the console" data-date="12-28 23:35" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-28 23:35</span>
          <span class="news-item-title">Unreleased Nintendo Switch 2 homebrew said to put PC games on the console</span>
          <span class="news-value-point">💡 Ounce86 is an upcoming homebrew for the Switch 2, making PC games playab…</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-29 02:01（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
