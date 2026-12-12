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
      <span>2026-12-12 08:43 抓取更新</span>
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
        <span class="channel-count">60</span>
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
        <span class="channel-count">15</span>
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
  <div class="ov-item"><span class="ov-num">60</span><span class="ov-label">今日动态</span></div>
  <div class="ov-item"><span class="ov-num">9</span><span class="ov-label">独立信源</span></div>
  <div class="ov-item"><span class="ov-num">4</span><span class="ov-label">覆盖频道</span></div>
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">天空体育×16 · 中国新闻网×13</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.chinanews.com.cn/gj/2026/12-12/10747285.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月12日电 当地时间11日，美军南方司令部在社交媒体发布消息说，美军当天在东太平洋打击一艘“贩毒船”，打死船上2人。" data-title="美军称在东太平洋对一艘“贩毒船”实施打击 致2人死亡" data-date="12-12 08:25" data-source="中国新闻网">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
        <span class="hero-featured-date">🕒 12-12 08:25</span>
      </div>
      <h2 class="hero-featured-title">美军称在东太平洋对一艘“贩毒船”实施打击 致2人死亡</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.ithome.com/1/040/808.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 12 日消息，科技媒体 Business Insider 今天（12 月 12 日）发布博文，报道称 OpenAI 正在加速推进上市进程，乐观预估可在 2027 年上半年完成上市，并有可能刷新人类 IPO 上市纪录。知情人士透露，OpenAI 公司已私下向 IPO 行业人士表示，对 2027 年上半年完成上市持乐观态度，并力争最早在 2027 年初做好上市准备。OpenAI 首席财务官萨拉 · 弗莱尔与总裁格雷格 · 布罗克曼此前曾公开提及，公司可能于 2027 年启动上市。最新消息进一步收窄了外界对上市时间窗口的预期，也让 OpenAI 的资本化进程持续升温。从行业层面看，OpenAI 若按计划推进上市，将成为全球人工智能热潮中的重要标志性事件。大模型研发投入高、算力成" data-title="又一 AI 巨无霸冲刺上市：OpenAI 最快明年初敲钟，有望刷新人类史上 IPO 纪录" data-date="12-12 08:25" data-source="IT之家">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-cn">🇨🇳 IT之家</span>
      </div>
      <p class="hero-sub-title">又一 AI 巨无霸冲刺上市：OpenAI 最快明年初敲钟，有望刷新人类史上 IPO 纪录</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/football/news/12040/13622873/arsenal-end-pursuit-of-vinicius-jr-and-will-look-elsewhere-for-left-winger-in-january-paper-talk" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="周六报纸的热门报道和转移谣言..." data-title="Papers: Arsenal hold further talks over Brazilian teenager" data-date="12-12 07:40" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">Papers: Arsenal hold further talks over Brazilian teenager</p>
    </a>
    <a class="hero-sub-card" href="https://www.ithome.com/1/040/811.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 12 日消息，保时捷希望进一步提高盈利能力，但并不打算通过人为压低产量、抬高售价来实现这一目标。尽管全面重组战略将推动品牌进一步向高端市场转型，保时捷仍强调，不会放弃入门级车型。当地时间 9 日，保时捷北美公司 CEO 蒂莫 · 雷施在接受《汽车新闻》采访时明确表示：“我们的战略绝不是人为压低销量，再以此为由提高价格。恰恰相反。”今年 10 月，保时捷 CEO 骆明楷公布了一份转型计划，使外界担忧品牌会进一步走向“高端化”和“小众化”，甚至牺牲主流消费者的利益。据了解，该战略旨在通过将业务重心更多转向高利润率领域来改善盈利能力。保时捷希望将全球年交付量的盈亏平衡门槛降至 20 万辆以下，但这并不意味着公司要人为制造车型稀缺，或退出更大众化的市场。雷施强调，保时捷仍会保留纯" data-title="保时捷表态：不会人为限制产量，更不会借此提高售价" data-date="12-12 08:33" data-source="IT之家">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-cn">🇨🇳 IT之家</span>
      </div>
      <p class="hero-sub-title">保时捷表态：不会人为限制产量，更不会借此提高售价</p>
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
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-12/10747285.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月12日电 当地时间11日，美军南方司令部在社交媒体发布消息说，美军当天在东太平洋打击一艘“贩毒船”，打死船上2人。" data-title="美军称在东太平洋对一艘“贩毒船”实施打击 致2人死亡" data-date="12-12 08:25" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-12 08:25</span>
          <span class="news-item-title">美军称在东太平洋对一艘“贩毒船”实施打击 致2人死亡</span>
          <span class="news-value-point">💡 中新网12月12日电 当地时间11日，美军南方司令部在社交媒体发布消息说，美军当天在东太平洋打击一艘“贩毒船”，打死船上2人</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/040/807.htm" target="_blank" rel="noopener" data-cat="shizheng" data-summary="IT之家 12 月 12 日消息，据《华尔街日报》报道，美国密西西比州南海文市（Southaven）市长达伦 · 穆塞尔怀特（Darren Musselwhite）在市政会议上透露，SpaceXSI 计划为其位于田纳西州与密西西比州交界附近、负责为 Colossus I 和 Colossus II 数据中心供电的发电厂修建一道围墙。据报道，这道围墙计划于 2027 年 1 月底前完工，高度将达到 64 英尺（约 19.5 米），主要用于降低设施运行产生的噪声，减少对周边社区居民的影响。穆塞尔怀特表示，这可能是“德索托县有史以来规模最大的围墙”。与此同时，SpaceXSI 还计划将此前未经许可安装的涡轮发电机数量从 45 台减少至 21 台，并逐步拆除相关设备，以进一步缓解噪声污染。Space" data-title="SpaceXSI 拟为美国密西西比州南海文市数据中心发电厂修建降噪围墙，以减少对周边居民影响" data-date="12-12 08:20" data-source="IT之家">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-12 08:20</span>
          <span class="news-item-title">SpaceXSI 拟为美国密西西比州南海文市数据中心发电厂修建降噪围墙，以减少对周边居民影响</span>
          <span class="news-value-point">💡 IT之家 12 月 12 日消息，据《华尔街日报》报道，美国密西西比州南海文市（Southaven）市长达伦 · 穆塞尔怀特（Darren Mu…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/11/us/politics/pentagon-kelly-trump-appeals-ruling.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="By a 2-to-1 vote, a three-judge panel found that the retired Navy captain’s message to troops was not a directive to disobey lawful orders." data-title="Pentagon’s Efforts to Punish Mark Kelly Were Unlawful, Appeals Court Rules" data-date="12-12 06:56" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-12 06:56</span>
          <span class="news-item-title">Pentagon’s Efforts to Punish Mark Kelly Were Unlawful, Appeals Court Rules</span>
          <span class="news-value-point">💡 By a 2-to-1 vote, a three-judge panel found that the retired Navy captai…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-12/10747282.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="当地时间12月11日，欧盟委员会主席冯德莱恩表示，欧盟成员国政府常驻欧盟代表委员会已就第22轮对俄罗斯制裁方案达成一致。欧盟外长将于14日在比利时布鲁塞尔举行的会议上对该方案进行正式表决。" data-title="冯德莱恩：欧盟各国代表同意对俄第22轮制裁方案" data-date="12-12 06:42" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-12 06:42</span>
          <span class="news-item-title">冯德莱恩：欧盟各国代表同意对俄第22轮制裁方案</span>
          <span class="news-value-point">💡 当地时间12月11日，欧盟委员会主席冯德莱恩表示，欧盟成员国政府常驻欧盟代表委员会已就第22轮对俄罗斯制裁方案达成一致</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-12/10747281.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="当地时间12月11日，美国威斯康星州密尔沃基市一处伊斯兰中心发生枪击事件，造成1人死亡、1人受伤。" data-title="美国密尔沃基市发生枪击案 造成人员死伤" data-date="12-12 06:41" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-12 06:41</span>
          <span class="news-item-title">美国密尔沃基市发生枪击案 造成人员死伤</span>
          <span class="news-value-point">💡 当地时间12月11日，美国威斯康星州密尔沃基市一处伊斯兰中心发生枪击事件，造成1人死亡、1人受伤</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-12/10747280.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社巴黎12月11日电 (记者 李洋)法国国民议会(议会下院)当地时间11日否决对勒科尔尼政府的两项不信任动议。勒科尔尼政府得以继续履职。" data-title="法国国民议会否决对勒科尔尼政府的不信任动议" data-date="12-12 06:37" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-12 06:37</span>
          <span class="news-item-title">法国国民议会否决对勒科尔尼政府的不信任动议</span>
          <span class="news-value-point">💡 中新社巴黎12月11日电 (记者 李洋)法国国民议会(议会下院)当地时间11日否决对勒科尔尼政府的两项不信任动议</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-12/10747279.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社约翰内斯堡12月11日电 据刚果(金)政府10日公布的数据，该国本轮埃博拉疫情累计确诊病例已达13037例，累计死亡6495例，病死率约为49.8%。" data-title="刚果（金）埃博拉疫情持续近7个月 逾1.3万例确诊" data-date="12-12 06:36" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-12 06:36</span>
          <span class="news-item-title">刚果（金）埃博拉疫情持续近7个月 逾1.3万例确诊</span>
          <span class="news-value-point">💡 中新社约翰内斯堡12月11日电 据刚果(金)政府10日公布的数据，该国本轮埃博拉疫情累计确诊病例已达13037例，累计死亡6495例，病死率约为…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-12/10747277.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社莫斯科12月11日电 俄罗斯总统助理乌沙科夫11日证实，俄总统普京当天与美国总统特朗普通话，并提议俄乌沿军事接触线实行“节日停火”，以及大规模交换战俘。" data-title="俄美总统通电话 普京提议俄乌“节日停火”并大规模换俘" data-date="12-12 06:35" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-12 06:35</span>
          <span class="news-item-title">俄美总统通电话 普京提议俄乌“节日停火”并大规模换俘</span>
          <span class="news-value-point">💡 中新社莫斯科12月11日电 俄罗斯总统助理乌沙科夫11日证实，俄总统普京当天与美国总统特朗普通话，并提议俄乌沿军事接触线实行“节日停火”，以及大…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/11/world/middleeast/israel-eisenkot-cabinet-meeting-netanyahu.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="国防部长表示，他将恢复军队对西岸极端主义定居者实施行政拘留的权力。" data-title="Israel’s New Government Vows to Reinstate Key Tool to Curb Settler Violence" data-date="12-12 03:06" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-12 03:06</span>
          <span class="news-item-title">以色列新政府誓言恢复遏制定居者暴力的重要工具</span>
          <span class="news-item-title-en">Israel’s New Government Vows to Reinstate Key Tool to Curb Settler Violence</span>
          <span class="news-value-point">💡 国防部长表示，他将恢复军队对西岸极端主义定居者实施行政拘留的权力</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/11/world/americas/us-cuba-blockade.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="特朗普政府已停止进口石油近一年，加剧了人道主义危机。" data-title="What to Know About the U.S. Blockade of Cuba" data-date="12-11 23:39" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-11 23:39</span>
          <span class="news-item-title">关于美国对古巴的封锁，您需要了解些什么？</span>
          <span class="news-item-title-en">What to Know About the U.S. Blockade of Cuba</span>
          <span class="news-value-point">💡 特朗普政府已停止进口石油近一年，加剧了人道主义危机</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-11/10747266.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社东京12月11日电 (记者 朱晨曦)据日本广播协会报道，日本首相高市早苗11日晚在记者会上表示，拟将2027财年起5年的防卫预算总额定为约66.3万亿日元，较当前约43万亿日元的五年防卫预算大幅增加。" data-title="日本拟大幅增加未来5年防卫预算" data-date="12-11 23:39" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-11 23:39</span>
          <span class="news-item-title">日本拟大幅增加未来5年防卫预算</span>
          <span class="news-value-point">💡 中新社东京12月11日电 (记者 朱晨曦)据日本广播协会报道，日本首相高市早苗11日晚在记者会上表示，拟将2027财年起5年的防卫预算总额定为约…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-11/10747265.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月11日电 12月11日，中共中央政治局委员、中央外办主任王毅在北京会见英国首相国家安全事务顾问鲍威尔。" data-title="王毅会见英国首相国家安全事务顾问鲍威尔" data-date="12-11 23:37" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-11 23:37</span>
          <span class="news-item-title">王毅会见英国首相国家安全事务顾问鲍威尔</span>
          <span class="news-value-point">💡 中新社北京12月11日电 12月11日，中共中央政治局委员、中央外办主任王毅在北京会见英国首相国家安全事务顾问鲍威尔</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cq1k9y90we1ro/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="shizheng" data-summary="曾经的军队指挥官，加迪·艾森科特（Gadi Eisenkot）终结了本雅明·内塔尼亚胡（Benjamin Netanyahu）的长期执政，实现以色列久违的政治轮替。" data-title="加迪·艾森科特：成功取代内塔尼亚胡的以色列新总理" data-date="12-11 23:35" data-source="BBC">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-11 23:35</span>
          <span class="news-item-title">加迪·艾森科特：成功取代内塔尼亚胡的以色列新总理</span>
          <span class="news-value-point">💡 曾经的军队指挥官，加迪·艾森科特（Gadi Eisenkot）终结了本雅明·内塔尼亚胡（Benjamin Netanyahu）的长期执政，实现以…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-11/10747258.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月11日电 中央纪委国家监委11日通报连打“虎”。其中，十四届全国政协原常委、农业和农村委员会原副主任王晓东严重违纪违法被开除党籍和公职，新疆维吾尔自治区政府原党组成员、副主席朱昌杰严重违纪违法被开除党籍。" data-title="中国官方连打“虎”：王晓东被“双开”、朱昌杰被开除党籍" data-date="12-11 23:34" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-11 23:34</span>
          <span class="news-item-title">中国官方连打“虎”：王晓东被“双开”、朱昌杰被开除党籍</span>
          <span class="news-value-point">💡 中新社北京12月11日电 中央纪委国家监委11日通报连打“虎”</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-11/10747257.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社曼谷12月11日电 (梁峻祥 李映民)泰国公共卫生部11日警告，受大气扩散条件不佳影响，泰国多地PM2.5(细颗粒物)浓度呈上升趋势，预计未来一周部分地区空气污染仍将持续，呼吁民众加强健康防护。" data-title="泰国多地PM2.5浓度超标 未来一周污染或加重" data-date="12-11 23:33" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-11 23:33</span>
          <span class="news-item-title">泰国多地PM2.5浓度超标 未来一周污染或加重</span>
          <span class="news-value-point">💡 中新社曼谷12月11日电 (梁峻祥 李映民)泰国公共卫生部11日警告，受大气扩散条件不佳影响，泰国多地PM2.5(细颗粒物)浓度呈上升趋势，预计…</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.ithome.com/1/040/808.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 12 日消息，科技媒体 Business Insider 今天（12 月 12 日）发布博文，报道称 OpenAI 正在加速推进上市进程，乐观预估可在 2027 年上半年完成上市，并有可能刷新人类 IPO 上市纪录。知情人士透露，OpenAI 公司已私下向 IPO 行业人士表示，对 2027 年上半年完成上市持乐观态度，并力争最早在 2027 年初做好上市准备。OpenAI 首席财务官萨拉 · 弗莱尔与总裁格雷格 · 布罗克曼此前曾公开提及，公司可能于 2027 年启动上市。最新消息进一步收窄了外界对上市时间窗口的预期，也让 OpenAI 的资本化进程持续升温。从行业层面看，OpenAI 若按计划推进上市，将成为全球人工智能热潮中的重要标志性事件。大模型研发投入高、算力成" data-title="又一 AI 巨无霸冲刺上市：OpenAI 最快明年初敲钟，有望刷新人类史上 IPO 纪录" data-date="12-12 08:25" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-12 08:25</span>
          <span class="news-item-title">又一 AI 巨无霸冲刺上市：OpenAI 最快明年初敲钟，有望刷新人类史上 IPO 纪录</span>
          <span class="news-value-point">💡 IT之家 12 月 12 日消息，科技媒体 Business Insider 今天（12 月 12 日）发布博文，报道称 OpenAI 正在加速…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/ai-artificial-intelligence/1055315/google-synthid-c2pa-ai-images-video" target="_blank" rel="noopener" data-cat="keji" data-summary="Now Google&#39;s SynthID Detector can also spot C2PA content credentials, to flag more instances of AI-generated or AI-edited media, and give background on how it was made. SynthID is a Google-developed watermarking approach that can indicate if an upload was made or edited with AI, but it&#39;s only supported by a few companies currently, including […]" data-title="Google’s SynthID Detector is checking for C2PA metadata now" data-date="12-12 07:13" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-12 07:13</span>
          <span class="news-item-title">Google’s SynthID Detector is checking for C2PA metadata now</span>
          <span class="news-value-point">💡 Now Google's SynthID Detector can also spot C2PA content credentials, to…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-12/10747276.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="中新社伦敦12月11日电 (记者 欧阳开宇)英国国家统计局11日发布数据显示，10月国内生产总值环比零增长，不及市场预期。能源与借贷成本走高，影响居民消费和企业经营，人工智能关联产业则表现亮眼，成为经济中的突出亮点。" data-title="英国10月经济增长停滞" data-date="12-12 06:34" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-12 06:34</span>
          <span class="news-item-title">英国10月经济增长停滞</span>
          <span class="news-value-point">💡 中新社伦敦12月11日电 (记者 欧阳开宇)英国国家统计局11日发布数据显示，10月国内生产总值环比零增长，不及市场预期</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/ai-artificial-intelligence/1054987/openai-gpt-6-3-astra" target="_blank" rel="noopener" data-cat="keji" data-summary="OpenAI is rolling out GPT-6.3 Astra, its new, more efficient flagship AI model that the company says can perceive audio and video natively for the first time. Now, instead of using tools that broke motion and sound into still images and text transcripts first, GPT-6.3 Astra can process this information directly. The result is major […]" data-title="OpenAI says GPT-6.3 Astra now natively understands video and audio" data-date="12-12 03:00" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-12 03:00</span>
          <span class="news-item-title">OpenAI says GPT-6.3 Astra now natively understands video and audio</span>
          <span class="news-value-point">💡 OpenAI is rolling out GPT-6.3 Astra, its new, more efficient flagship AI…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/big-tech/nvidia-to-tackle-chip-smuggling-by-leasing-advanced-ai-chips-to-regional-cloud-providers-rather-than-selling-them-end-to-end-compliance-business-model-means-nvidia-will-retain-ownership-of-chips-for-entire-useful-lifespan-starting-with-vera-rubin" target="_blank" rel="noopener" data-cat="keji" data-summary="Nvidia CEO Jensen Huang says it will &quot;retain ownership&quot; of AI systems to prevent reselling to China." data-title="Nvidia to tackle chip smuggling by leasing advanced AI chips to regional cloud providers, rather than selling them" data-date="12-12 01:49" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-12 01:49</span>
          <span class="news-item-title">Nvidia to tackle chip smuggling by leasing advanced AI chips to regional cloud providers, rather than selling them</span>
          <span class="news-value-point">💡 Nvidia CEO Jensen Huang says it will "retain ownership" of AI systems to…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/data-centers/elon-musk-plans-to-build-massive-64ft-wall-around-colossus-ai-data-center-power-plant-to-reduce-noise-pollution-barriers-will-be-taller-than-mexico-border-wall-and-great-wall-of-china" target="_blank" rel="noopener" data-cat="keji" data-summary="The 64-foot-tall wall should help absorb and redirect some of the noise produced by the powerplant away from its neighbors." data-title="Elon Musk plans to build massive 64-foot-tall wall around Colossus AI data center power plant to reduce noise pollution" data-date="12-12 01:27" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-12 01:27</span>
          <span class="news-item-title">Elon Musk plans to build massive 64-foot-tall wall around Colossus AI data center power plant to reduce noise pollution</span>
          <span class="news-value-point">💡 The 64-foot-tall wall should help absorb and redirect some of the noise …</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/tech/1054819/cybersecurity-researcher-passport-immigration-system-flaws" target="_blank" rel="noopener" data-cat="keji" data-summary="一位网络安全研究人员在发现国际边境存在漏洞后，访问了OpenAI首席执行官萨姆·阿尔特曼（Sam Altman）、比尔·盖茨（Bill Gates）、哈里王子（Prince Harry）及其妻子梅根·马克尔（Meghan Markle）以及其他几位知名人士的护照信息。" data-title="Researcher accessed Sam Altman, Bill Gates, and world leaders’ passports after uncovering border control flaws" data-date="12-12 00:40" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-12 00:40</span>
          <span class="news-item-title">研究人员在发现边境管制漏洞后，查阅了萨姆·阿尔特曼、比尔·盖茨和世界各国领导人的护照。</span>
          <span class="news-item-title-en">Researcher accessed Sam Altman, Bill Gates, and world leaders’ passports after uncovering border control flaws</span>
          <span class="news-value-point">💡 一位网络安全研究人员在发现国际边境存在漏洞后，访问了OpenAI首席执行官萨姆·阿尔特曼（Sam Altman）、比尔·盖茨（Bill Gate…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/040/783.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 12 日消息，国际数据公司 IDC 于 12 月 10 日发布报告，2026 年第三季度全球服务器厂商收入达到 2,276 亿美元（IT之家注：现汇率约合 1.52 万亿元人民币），同比增长 97.3%，是该机构统计以来的最高单季数字，比第二季度的 1,663 亿美元（现汇率约合 1.11 万亿元人民币）又涨了 36.8%。按加速类型拆分，GPU 加速服务器贡献 1,304 亿美元（现汇率约合 8,721.41 亿元人民币），占总收入的 57.3%；采用其他加速芯片的服务器为 273 亿美元（现汇率约合 1,825.88 亿元人民币），同比涨幅 134%。非加速服务器则同比增长 102.2%，达 69.9 亿美元（现汇率约合 467.51 亿元人民币）。非 x86 服务器" data-title="IDC：全球服务器市场 Q3 收入几乎同比翻倍，2276 亿美元创历史新高，戴尔、Supermicro、联想前三" data-date="12-12 00:12" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-12 00:12</span>
          <span class="news-item-title">IDC：全球服务器市场 Q3 收入几乎同比翻倍，2276 亿美元创历史新高，戴尔、Supermicro、联想前三</span>
          <span class="news-value-point">💡 IT之家 12 月 12 日消息，国际数据公司 IDC 于 12 月 10 日发布报告，2026 年第三季度全球服务器厂商收入达到 2,276 …</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/11/sex-drugs-and-security-clearances-the-trouble-with-nationalizing-ai/" target="_blank" rel="noopener" data-cat="keji" data-summary="美国官员正在探索对人工智能进行“软国有化”，但外国国籍、吸毒和非传统生活方式可能会使硅谷一些最炙手可热的前沿人工智能研究人员的安全审查变得复杂。" data-title="Sex, drugs, and security clearances: The trouble with nationalizing AI" data-date="12-12 00:05" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-12 00:05</span>
          <span class="news-item-title">性、毒品和安全审查：人工智能国有化的弊端</span>
          <span class="news-item-title-en">Sex, drugs, and security clearances: The trouble with nationalizing AI</span>
          <span class="news-value-point">💡 美国官员正在探索对人工智能进行“软国有化”，但外国国籍、吸毒和非传统生活方式可能会使硅谷一些最炙手可热的前沿人工智能研究人员的安全审查变得复杂</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-11/10747262.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="中新社杭州12月11日电 (鲍梦妮)清华大学教授、苏世民书院院长、人工智能国际治理研究院院长薛澜11日在浙江杭州接受中新社采访时表示，当前人工智能(AI)存在三重风险，即恶意使用风险、技术失灵风险和系统性风险。" data-title="专家谈AI三重风险 提倡“敏捷治理”" data-date="12-11 23:36" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-11 23:36</span>
          <span class="news-item-title">专家谈AI三重风险 提倡“敏捷治理”</span>
          <span class="news-value-point">💡 中新社杭州12月11日电 (鲍梦妮)清华大学教授、苏世民书院院长、人工智能国际治理研究院院长薛澜11日在浙江杭州接受中新社采访时表示，当前人工智…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/040/781.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 11 日消息，技嘉今晚公布了其面向英特尔下一代 Nova Lake-S 桌面平台的 Mini-ITX 主板 AORUS Z990I Pro。该主板采用英特尔 Z990 芯片组和 LGA 1954 插槽，面向英特尔酷睿 Ultra 系列 4 处理器，完整信息将于 2027 年 1 月 5 日公布。这款主板采用 Mini-ITX 板型，较为特别的是配备了一块垂直安装的 M.2 扩展子板。该模块位于 LGA 1954 插槽与 PCIe x16 插槽之间，安装后可提供两个 M.2 SSD 插槽，并由带有鳍片的铝制散热片覆盖，外侧采用银色装饰。主板后置 I/O 装饰罩下方还可以看到用于供电模块的主动散热结构。从技嘉公布的外观图来看，这款主板采用了双 8Pin EPS CPU 供电接" data-title="技嘉预热 Z990 Mini-ITX 主板：垂直 M.2 扩展子板，2027 年 1 月 5 日亮相" data-date="12-11 23:31" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-11 23:31</span>
          <span class="news-item-title">技嘉预热 Z990 Mini-ITX 主板：垂直 M.2 扩展子板，2027 年 1 月 5 日亮相</span>
          <span class="news-value-point">💡 IT之家 12 月 11 日消息，技嘉今晚公布了其面向英特尔下一代 Nova Lake-S 桌面平台的 Mini-ITX 主板 AORUS Z9…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/games/1054215/nintendo-epilogue-operator-sdk-shaders-music-playback-afterplay-steam" target="_blank" rel="noopener" data-cat="keji" data-summary="我一直在听美妙的Game Boy芯片音乐，已经听了好几个小时——我用真正的任天堂游戏卡带播放这些音乐，就像它们是CD一样。然后有一天，我打开了《合金装备》的缔造者小岛秀夫在《Boktai》吸血鬼游戏中随附的太阳能传感器。" data-title="Nintendo game cartridges just joined the vibe-coding party thanks to Epilogue" data-date="12-11 23:00" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-11 23:00</span>
          <span class="news-item-title">得益于Epilogue，任天堂游戏卡带也加入了氛围编码的行列</span>
          <span class="news-item-title-en">Nintendo game cartridges just joined the vibe-coding party thanks to Epilogue</span>
          <span class="news-value-point">💡 我一直在听美妙的Game Boy芯片音乐，已经听了好几个小时——我用真正的任天堂游戏卡带播放这些音乐，就像它们是CD一样</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/data-centers/400-megawatt-texas-ai-data-center-pauses-construction-amid-uncertainty-about-electrical-grid-connection-operator-complains-of-unfair-ercot-reclassification-following-governor-abbot-moratorium" target="_blank" rel="noopener" data-cat="keji" data-summary="位于德克萨斯州坦普尔的Stampede数据中心是少数几个在ERCOT审计后被重新归类且未获准并网的项目之一。" data-title="400-megawatt Texas AI data center pauses construction amid uncertainty about electrical grid connection" data-date="12-11 22:22" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-11 22:22</span>
          <span class="news-item-title">由于对电网连接存在不确定性，400兆瓦的德州人工智能数据中心暂停施工</span>
          <span class="news-item-title-en">400-megawatt Texas AI data center pauses construction amid uncertainty about electrical grid connection</span>
          <span class="news-value-point">💡 位于德克萨斯州坦普尔的Stampede数据中心是少数几个在ERCOT审计后被重新归类且未获准并网的项目之一</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/516661.html" target="_blank" rel="noopener" data-cat="keji" data-summary="两款语音模型，一并放送" data-title="谷歌新版AlphaFold模型发布，但和DeepMind还是各玩各玩的" data-date="12-11 22:12" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-11 22:12</span>
          <span class="news-item-title">谷歌新版AlphaFold模型发布，但和DeepMind还是各玩各玩的</span>
          <span class="news-value-point">💡 两款语音模型，一并放送</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/516571.html" target="_blank" rel="noopener" data-cat="keji" data-summary="SenseNova Realita" data-title="刚刚，国产AI视频模型实现24小时直播！1分钟比离线生成1秒还便宜" data-date="12-11 21:53" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-11 21:53</span>
          <span class="news-item-title">刚刚，国产AI视频模型实现24小时直播！1分钟比离线生成1秒还便宜</span>
          <span class="news-value-point">💡 SenseNova Realita</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13622873/arsenal-end-pursuit-of-vinicius-jr-and-will-look-elsewhere-for-left-winger-in-january-paper-talk" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="周六报纸的热门报道和转移谣言..." data-title="Papers: Arsenal hold further talks over Brazilian teenager" data-date="12-12 07:40" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-12 07:40</span>
          <span class="news-item-title">Papers: Arsenal hold further talks over Brazilian teenager</span>
          <span class="news-value-point">💡 周六报纸的热门报道和转移谣言...</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13622873/arsenal-end-pursuit-of-vinicius-jr-and-will-look-elsewhere-for-left-winger-in-january-paper-talk" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="周六报纸的热门报道和转移谣言..." data-title="Papers: Arsenal hold further talks over Brazilian teenager" data-date="12-12 07:40" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-12 07:40</span>
          <span class="news-item-title">Papers: Arsenal hold further talks over Brazilian teenager</span>
          <span class="news-value-point">💡 周六报纸的热门报道和转移谣言...</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13622866/wrexham-phil-parkinson-criticises-referee-gavin-ward-after-penalty-appeal-controversially-turned-down-in-defeat-to-bolton" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Wrexham manager Phil Parkinson criticised referee Gavin Ward in his post-match interview after his side were denied a penalty during their 1-0 defeat to Bolton." data-title="&#39;I&#39;m not sure how he gets games!&#39; - Parkinson criticises ref after Wrexham denied penalty" data-date="12-12 07:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-12 07:00</span>
          <span class="news-item-title">'I'm not sure how he gets games!' - Parkinson criticises ref after Wrexham denied penalty</span>
          <span class="news-value-point">💡 Wrexham manager Phil Parkinson criticised referee Gavin Ward in his post…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/bolton-wanderers-vs-wrexham/report/560739" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Bolton secured a fourth straight Championship win for the first time since March 2013 as they beat Wrexham 1-0 on Friday night." data-title="Iling-Junior fires Bolton past Wrexham - and to fourth straight win" data-date="12-12 06:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-12 06:00</span>
          <span class="news-item-title">Iling-Junior fires Bolton past Wrexham - and to fourth straight win</span>
          <span class="news-value-point">💡 Bolton secured a fourth straight Championship win for the first time sin…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13622299/andy-burnham-no-10-releases-details-of-54-events-where-prime-minister-met-with-man-city-officials-while-mayor-of-manchester" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Details of Andy Burnham&#39;s dealings with Manchester City while he served as mayor of Greater Manchester have been published in a long-awaited release." data-title="Burnham met with Man City officials at 54 events" data-date="12-12 02:50" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-12 02:50</span>
          <span class="news-item-title">Burnham met with Man City officials at 54 events</span>
          <span class="news-value-point">💡 Details of Andy Burnham's dealings with Manchester City while he served …</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/bolton-wanderers-vs-wrexham/live/560739" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Bolton 1-0 Wrexham highlights" data-title="Bolton 1-0 Wrexham highlights" data-date="12-12 02:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-12 02:30</span>
          <span class="news-item-title">Bolton 1-0 Wrexham highlights</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c6074y703ld1o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="The Premier League reminds clubs that players will continue to be shown yellow cards for kicking balls off cones." data-title="Clubs reminded kicking spare balls will be punished" data-date="12-12 01:42" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-12 01:42</span>
          <span class="news-item-title">Clubs reminded kicking spare balls will be punished</span>
          <span class="news-value-point">💡 The Premier League reminds clubs that players will continue to be shown …</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13622733/enzo-fernandez-praises-man-city-boss-enzo-maresca-ahead-of-their-reunion-with-former-club-chelsea" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Enzo Fernandez has paid tribute to Enzo Maresca as the Manchester City duo prepare to face their former club Chelsea on Saturday." data-title="Fernandez pays tribute to Maresca ahead of Chelsea reunion" data-date="12-12 01:10" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-12 01:10</span>
          <span class="news-item-title">Fernandez pays tribute to Maresca ahead of Chelsea reunion</span>
          <span class="news-value-point">💡 Enzo Fernandez has paid tribute to Enzo Maresca as the Manchester City d…</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cmn80q0dw93lo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="考文垂打算就上周六对阵曼联的比赛延迟开球一事向英超联赛提交报告。" data-title="Coventry to file report over Man Utd delay" data-date="12-11 23:59" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-11 23:59</span>
          <span class="news-item-title">考文垂将就曼联延期比赛一事提交报告</span>
          <span class="news-item-title-en">Coventry to file report over Man Utd delay</span>
          <span class="news-value-point">💡 考文垂打算就上周六对阵曼联的比赛延迟开球一事向英超联赛提交报告</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13622708/why-everton-fans-were-booing-david-moyes-after-fulham-draw-with-january-transfer-window-on-the-horizon-reporter-notebook" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="尽管这可能是老生常谈，但如果埃弗顿没有在对阵富勒姆的比赛中两次痛失领先优势，那么球迷就不会有负面反应。" data-title="Why did Everton fans boo Moyes after Fulham draw?" data-date="12-11 23:35" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-11 23:35</span>
          <span class="news-item-title">为什么埃弗顿球迷在与富勒姆的平局后对莫耶斯发出嘘声？</span>
          <span class="news-item-title-en">Why did Everton fans boo Moyes after Fulham draw?</span>
          <span class="news-value-point">💡 尽管这可能是老生常谈，但如果埃弗顿没有在对阵富勒姆的比赛中两次痛失领先优势，那么球迷就不会有负面反应</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13622708/why-everton-fans-were-booing-david-moyes-after-fulham-draw-with-january-transfer-window-on-the-horizon-reporter-notebook" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="尽管这可能是老生常谈，但如果埃弗顿没有在对阵富勒姆的比赛中两次痛失领先优势，那么球迷就不会有负面反应。" data-title="Why did Everton fans boo Moyes after Fulham draw?" data-date="12-11 23:35" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-11 23:35</span>
          <span class="news-item-title">为什么埃弗顿球迷在与富勒姆的平局后对莫耶斯发出嘘声？</span>
          <span class="news-item-title-en">Why did Everton fans boo Moyes after Fulham draw?</span>
          <span class="news-value-point">💡 尽管这可能是老生常谈，但如果埃弗顿没有在对阵富勒姆的比赛中两次痛失领先优势，那么球迷就不会有负面反应</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13622723/womens-world-cup-draw-live-england-and-republic-of-ireland-to-find-out-opponents-for-2027-tournament-in-brazil" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Women&#39;s World Cup draw LIVE! Who will England and Republic of Ireland play in Brazil?" data-title="Women&#39;s World Cup draw LIVE! Who will England and Republic of Ireland play in Brazil?" data-date="12-11 23:16" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-11 23:16</span>
          <span class="news-item-title">女子世界杯抽签直播！英格兰和爱尔兰共和国将在巴西与谁交手？</span>
          <span class="news-item-title-en">Women's World Cup draw LIVE! Who will England and Republic of Ireland play in Brazil?</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13163353/championship-news-transfer-latest-and-gossip-plus-efl-updates-from-league-one-and-league-two" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="EFL latest: Lankshear set to be out for rest of the year with hamstring injury" data-title="EFL latest: Lankshear set to be out for rest of the year with hamstring injury" data-date="12-11 22:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-11 22:30</span>
          <span class="news-item-title">英格兰足球联赛最新消息：兰克希尔因腿筋受伤将缺席本年度剩余比赛</span>
          <span class="news-item-title-en">EFL latest: Lankshear set to be out for rest of the year with hamstring injury</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025492/man-utd-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Man Utd latest: Pochettino backs Rashford to shine and hails &#39;priceless&#39; Bruno" data-title="Man Utd latest: Pochettino backs Rashford to shine and hails &#39;priceless&#39; Bruno" data-date="12-11 22:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-11 22:00</span>
          <span class="news-item-title">曼联最新消息：波切蒂诺力挺拉什福德将大放异彩，并盛赞布鲁诺“无价”</span>
          <span class="news-item-title-en">Man Utd latest: Pochettino backs Rashford to shine and hails 'priceless' Bruno</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cq4gny1mlnr8o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="利物浦传奇人物史蒂文·杰拉德指出了组织核心弗洛里安·维尔茨状态提升的原因。" data-title="Resurgent Wirtz named Premier League player of month" data-date="12-11 20:46" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-11 20:46</span>
          <span class="news-item-title">状态回升的维尔茨当选英超月度最佳球员</span>
          <span class="news-item-title-en">Resurgent Wirtz named Premier League player of month</span>
          <span class="news-value-point">💡 利物浦传奇人物史蒂文·杰拉德指出了组织核心弗洛里安·维尔茨状态提升的原因</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.ithome.com/1/040/811.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 12 日消息，保时捷希望进一步提高盈利能力，但并不打算通过人为压低产量、抬高售价来实现这一目标。尽管全面重组战略将推动品牌进一步向高端市场转型，保时捷仍强调，不会放弃入门级车型。当地时间 9 日，保时捷北美公司 CEO 蒂莫 · 雷施在接受《汽车新闻》采访时明确表示：“我们的战略绝不是人为压低销量，再以此为由提高价格。恰恰相反。”今年 10 月，保时捷 CEO 骆明楷公布了一份转型计划，使外界担忧品牌会进一步走向“高端化”和“小众化”，甚至牺牲主流消费者的利益。据了解，该战略旨在通过将业务重心更多转向高利润率领域来改善盈利能力。保时捷希望将全球年交付量的盈亏平衡门槛降至 20 万辆以下，但这并不意味着公司要人为制造车型稀缺，或退出更大众化的市场。雷施强调，保时捷仍会保留纯" data-title="保时捷表态：不会人为限制产量，更不会借此提高售价" data-date="12-12 08:33" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-12 08:33</span>
          <span class="news-item-title">保时捷表态：不会人为限制产量，更不会借此提高售价</span>
          <span class="news-value-point">💡 IT之家 12 月 12 日消息，保时捷希望进一步提高盈利能力，但并不打算通过人为压低产量、抬高售价来实现这一目标</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/040/810.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 12 日消息，科技媒体 sammyguru 昨日（12 月 11 日）发布博文，报道称三星计划调整 Galaxy S27 系列旗舰手机定价策略，正考虑对不同机型采取差异化定价，从而遏制涨价对销量的影响。消息源称三星已与韩国运营商进行磋商，暂定方案是让 Galaxy S27 与 Galaxy S27+ 的起售价维持在与前代相同的水平，从而避免入门旗舰再次涨价。IT之家援引博文介绍，定位更高的 Galaxy S27 Pro 与 Galaxy S27 Ultra 则可能小幅上调，其中 Ultra 的涨幅预计控制在个位数百分比区间。该媒体指出这一方案目前仅针对韩国市场，其他地区的定价可能存在明显差异，三星也未承诺在全球采取相同策略。按照现有节奏，新机预计于明年 1 月底或 2 月" data-title="曝三星调控 Galaxy S27 系列手机定价：标准版不涨价、Ultra 涨幅低于 10%" data-date="12-12 08:32" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-12 08:32</span>
          <span class="news-item-title">曝三星调控 Galaxy S27 系列手机定价：标准版不涨价、Ultra 涨幅低于 10%</span>
          <span class="news-value-point">💡 IT之家 12 月 12 日消息，科技媒体 sammyguru 昨日（12 月 11 日）发布博文，报道称三星计划调整 Galaxy S27 系…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/040/809.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 12 日消息，据“京东物流黑板报”，近日首批京东全职骑手、快递小哥已陆续入住位于上海市徐汇区的京东“服务者之家”。这是京东在华东地区落地的首个“服务者之家”，目前对符合入住条件的京东全职骑手及快递小哥免费提供住宿，进一步降低一线服务者居住成本、实现就近安居。据报道，这一“服务者之家”紧邻上海南站交通枢纽，地铁 1 号线、3 号线、15 号线通达，周边商圈密集，方便在附近送单的骑手、快递小哥就近工作和生活。公寓房间均配有空调、独立卫浴，同时设有厨房、洗衣房、会客厅等公共生活设施。例如，京东全职骑手刘志鹏此前租住地距离日常配送商圈七八公里，入住“服务者之家”后，每天能省下近两小时通勤时间，可多配送几十单，增收百余元。京东快递小哥刘俊原先每月房租 1600 元，单程通勤就要 4" data-title="京东首批全职骑手、快递小哥入住上海徐汇“服务者之家”：免费住宿、最多可节省 2 小时上班通勤时间" data-date="12-12 08:28" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-12 08:28</span>
          <span class="news-item-title">京东首批全职骑手、快递小哥入住上海徐汇“服务者之家”：免费住宿、最多可节省 2 小时上班通勤时间</span>
          <span class="news-value-point">💡 IT之家 12 月 12 日消息，据“京东物流黑板报”，近日首批京东全职骑手、快递小哥已陆续入住位于上海市徐汇区的京东“服务者之家”</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/040/806.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 12 日消息，微软今天（12 日）公布了全新的 Windows 11 壁纸系列，多款新设计将取代目前的默认壁纸 Bloom。整个系列分为三组，均可在微软商店下载：面向消费级 PC 的“Dreamscape”、面向商用场景的“Horizons”，以及专为 Surface 设备打造的壁纸。IT之家附对应的商店链接：Dreamscape&amp;Horizons：点此前往Surface 专属：点此前往Windows 11 发布之初，微软曾围绕 Bloom（下图）展开大规模营销，不仅推出了“Bloomberry”冰淇淋，还将其投放到纽约时代广场的知名大屏幕上。面向商用版 Windows 11 Pro 的新壁纸延续了 Bloom 标志性的蓝色调，视觉设计则有所变化，画面主体是一片折叠的彩色" data-title="微软公布多款 Win11 全新壁纸，取代当前默认“Bloom”系列" data-date="12-12 08:20" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-12 08:20</span>
          <span class="news-item-title">微软公布多款 Win11 全新壁纸，取代当前默认“Bloom”系列</span>
          <span class="news-value-point">💡 IT之家 12 月 12 日消息，微软今天（12 日）公布了全新的 Windows 11 壁纸系列，多款新设计将取代目前的默认壁纸 Bloom</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/040/805.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 12 日消息，科技媒体 SamMobile 昨日（12 月 11 日）发布博文，报道称三星正在为 Expert RAW 开发自定义滤镜功能，这也是 Expert RAW 首次支持色彩滤镜。IT之家注：Expert RAW 是三星为 Galaxy 旗舰手机推出的专业相机应用，面向希望掌控曝光、对焦、白平衡等参数的摄影爱好者，主打在拍摄时提供接近单反的手动控制，并保存保留更多细节的 RAW 格式照片，方便后期深度编辑。该媒体深入挖掘 One UI 9.5 首个 Beta 版更新，发现用户可在 Galaxy Enhance-X 中创建专属滤镜，随后在 Expert RAW 拍摄时直接调用。Galaxy Enhance-X 是三星推出的一款 AI 图像编辑应用，主打用一键式的智能" data-title="三星 One UI 9.5 酝酿打通两款影像应用，滤镜创作拍摄一条龙" data-date="12-12 08:07" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-12 08:07</span>
          <span class="news-item-title">三星 One UI 9.5 酝酿打通两款影像应用，滤镜创作拍摄一条龙</span>
          <span class="news-value-point">💡 IT之家 12 月 12 日消息，科技媒体 SamMobile 昨日（12 月 11 日）发布博文，报道称三星正在为 Expert RAW 开发…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/11/us/milwaukee-shooting-attacks-on-american-mosques.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="There was an uptick in instances of anti-Muslim hate against mosques in 2026, according to the Council on American-Islamic Relations." data-title="Milwaukee Shooting Follows Over 70 Attacks or Threats on U.S. Mosques in 2026" data-date="12-12 07:56" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-12 07:56</span>
          <span class="news-item-title">Milwaukee Shooting Follows Over 70 Attacks or Threats on U.S. Mosques in 2026</span>
          <span class="news-value-point">💡 There was an uptick in instances of anti-Muslim hate against mosques in …</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/darts/news/12040/13622870/luke-littler-explains-darts-change-to-gen1s-at-world-championship-to-reverse-recent-slump-in-form" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Luke Littler has revealed he has changed his darts to avert his recent slump in form after he cruised through to the second round of the World Darts Championship." data-title="Littler explains equipment U-turn to reverse TV title slump at Worlds" data-date="12-12 07:40" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-12 07:40</span>
          <span class="news-item-title">Littler explains equipment U-turn to reverse TV title slump at Worlds</span>
          <span class="news-value-point">💡 Luke Littler has revealed he has changed his darts to avert his recent s…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/rugby-union/news/12040/13622816/northampton-run-in-six-tries-to-sink-stade-francais-in-paris-and-move-top-of-pool-four-in-champions-cup" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Northampton ran in six tries to sink Stade Francais 38-31 in Paris and move top of pool four in the Champions Cup with their second straight win." data-title="Northampton runs in six tries to sink Stade Francais in Paris" data-date="12-12 06:57" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-12 06:57</span>
          <span class="news-item-title">Northampton runs in six tries to sink Stade Francais in Paris</span>
          <span class="news-value-point">💡 Northampton ran in six tries to sink Stade Francais 38-31 in Paris and m…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/11/us/politics/supreme-court-trump-us-attorney.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="The justices will decide whether the administration’s appointments violate a federal law outlining the process for filling federal government vacancies." data-title="Supreme Court Will Review Trump’s U.S. Attorney Appointments" data-date="12-12 06:44" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-12 06:44</span>
          <span class="news-item-title">Supreme Court Will Review Trump’s U.S. Attorney Appointments</span>
          <span class="news-value-point">💡 The justices will decide whether the administration’s appointments viola…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-12/10747275.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新社圣保罗12月11日电 巴西海军南里奥格兰德州港务司令部11日举行新闻发布会通报，一艘载有25人的渔船在该州附近海域失事，目前10人获救、15人失联。巴西海军和空军已投入70名人员展开联合搜救。" data-title="巴西一渔船沉没致15人失联10人获救" data-date="12-12 06:34" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-12 06:34</span>
          <span class="news-item-title">巴西一渔船沉没致15人失联10人获救</span>
          <span class="news-value-point">💡 中新社圣保罗12月11日电 巴西海军南里奥格兰德州港务司令部11日举行新闻发布会通报，一艘载有25人的渔船在该州附近海域失事，目前10人获救、1…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/watch/video/13622856/luke-littler-vs-christian-kist-world-darts-championship-highlights" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Highlights of the World Darts Championship first-round match between Luke Littler and Christian Kist." data-title="Littler cruises past Kist to advance into second round" data-date="12-12 06:01" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-12 06:01</span>
          <span class="news-item-title">Littler cruises past Kist to advance into second round</span>
          <span class="news-value-point">💡 Highlights of the World Darts Championship first-round match between Luk…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/darts/news/12040/13622805/world-darts-championship-2027-luke-littler-opens-title-defence-with-dominant-win-over-christian-kist" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Luke Littler was at his dominant best as the two-time reigning champion opened the Paddy Power World Darts Championship with a 3-0 victory over Christian Kist at Alexandra Palace." data-title="Littler opens Worlds defence with dominant win over Kist" data-date="12-12 05:53" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-12 05:53</span>
          <span class="news-item-title">Littler opens Worlds defence with dominant win over Kist</span>
          <span class="news-value-point">💡 Luke Littler was at his dominant best as the two-time reigning champion …</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/tech/676075/switch-2-microsd-express-cards-where-to-buy" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Unlike the original Nintendo Switch, the Switch 2 uses microSD Express cards to store and play games. While physically identical to microSD cards (aside from a small, somewhat easy-to-miss “EX” emblem etched onto the front of the card, as highlighted in the image above), microSD Express cards are significantly faster. They advertise a 4.4x increase" data-title="The best microSD Express card for the Switch 2 is the cheapest one you can find" data-date="12-12 05:30" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-12 05:30</span>
          <span class="news-item-title">The best microSD Express card for the Switch 2 is the cheapest one you can find</span>
          <span class="news-value-point">💡 Unlike the original Nintendo Switch, the Switch 2 uses microSD Express c…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/11/us/politics/mississippi-redistricting-map-state-legislature-republicans.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="The new map is the second time this month that Mississippi has capitalized on a weakened Voting Rights Act to increase the chances of flipping seats to Republicans." data-title="Mississippi Passes State Legislative Redistricting Plan in Bid to Help Republicans" data-date="12-12 05:24" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-12 05:24</span>
          <span class="news-item-title">Mississippi Passes State Legislative Redistricting Plan in Bid to Help Republicans</span>
          <span class="news-value-point">💡 The new map is the second time this month that Mississippi has capitaliz…</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/11/spacex-is-building-a-64-foot-wall-around-its-data-centers-will-it-stop-complaints/" target="_blank" rel="noopener" data-cat="zonghe" data-summary="SpaceX&#39;s Colossus data centers have been the target of lawsuits claiming they&#39;re noise nuisances. Maybe a wall will fix things?" data-title="SpaceX is building a 64-foot wall around its data center. Will it stop complaints?" data-date="12-12 04:57" data-source="TechCrunch">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-12 04:57</span>
          <span class="news-item-title">SpaceX is building a 64-foot wall around its data center. Will it stop complaints?</span>
          <span class="news-value-point">💡 SpaceX's Colossus data centers have been the target of lawsuits claiming…</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-12 08:43（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
