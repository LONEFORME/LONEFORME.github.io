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
      <span>2026-12-12 13:59 抓取更新</span>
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
  <div class="ov-item"><span class="ov-num">8</span><span class="ov-label">独立信源</span></div>
  <div class="ov-item"><span class="ov-num">4</span><span class="ov-label">覆盖频道</span></div>
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×22 · 天空体育×14</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.chinanews.com.cn/gj/2026/12-12/10747370.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网金边12月12日电 (张安琪 杨强)当地时间12月11日，中国浙江省微笑明天慈善基金会在金边向柬埔寨外交与国际合作部捐赠救护车、心电监护仪、除颤器等一批医疗急救设备。柬外交部常务国务秘书易索菲、微笑明天慈善基金会理事长吴伟等出席捐赠仪式。" data-title="中国慈善机构向柬埔寨捐赠医疗急救设备" data-date="12-12 13:25" data-source="中国新闻网">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
        <span class="hero-featured-date">🕒 12-12 13:25</span>
      </div>
      <h2 class="hero-featured-title">中国慈善机构向柬埔寨捐赠医疗急救设备</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.ithome.com/1/040/897.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 12 日消息，OpenAI 高管蒂博 · 索蒂奥（Thibault Sottiaux）今天（12 月 12 日）在 X 平台发布推文，在欢庆 GPT-6.3 Astra 模型发布同时，宣布已经完成额度重置。索蒂奥在今天的推文中提到，12 月 11 日是 OpenAI 成立 11 周年纪念日，本次额度重置将于太平洋标准时间 12 月 11 日 20 点（北京时间 12 月 12 日中午 12 点）开启重置，在北京时间今天中午 12 点 09 分发布的推文中，索蒂奥宣布已完成重置。在额度方面，ChatGPT Plus、Pro 和 Business 用户在 ChatGPT 与 Codex 中的 Astra 使用额度，达到同档套餐下 GPT-6.2 Astra 的 3 倍。新模型" data-title="AI 额度已重置：OpenAI 欢庆 GPT-6.3 Astra 发布，ChatGPT Plus 等享 3x 额度" data-date="12-12 13:30" data-source="IT之家">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-cn">🇨🇳 IT之家</span>
      </div>
      <p class="hero-sub-title">AI 额度已重置：OpenAI 欢庆 GPT-6.3 Astra 发布，ChatGPT Plus 等享 3x 额度</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/football/news/12040/13622873/arsenal-end-pursuit-of-vinicius-jr-and-will-look-elsewhere-for-left-winger-in-january-paper-talk" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="周六报纸的热门报道和转移谣言..." data-title="Papers: Arsenal hold further talks over Brazilian teenager" data-date="12-12 07:40" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">报纸：阿森纳就巴西小将的转会事宜进行进一步谈判</p>
    </a>
    <a class="hero-sub-card" href="https://www.chinanews.com.cn/sh/2026/12-12/10747394.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="“一份二三十页的知情同意书，几分钟就签完。”" data-title="临床试验乱象背后：谁来为受试者的安全“兜底”？" data-date="12-12 13:46" data-source="中国新闻网">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
      </div>
      <p class="hero-sub-title">临床试验乱象背后：谁来为受试者的安全“兜底”？</p>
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
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-12/10747370.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网金边12月12日电 (张安琪 杨强)当地时间12月11日，中国浙江省微笑明天慈善基金会在金边向柬埔寨外交与国际合作部捐赠救护车、心电监护仪、除颤器等一批医疗急救设备。柬外交部常务国务秘书易索菲、微笑明天慈善基金会理事长吴伟等出席捐赠仪式。" data-title="中国慈善机构向柬埔寨捐赠医疗急救设备" data-date="12-12 13:25" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-12 13:25</span>
          <span class="news-item-title">中国慈善机构向柬埔寨捐赠医疗急救设备</span>
          <span class="news-value-point">💡 中新网金边12月12日电 (张安琪 杨强)当地时间12月11日，中国浙江省微笑明天慈善基金会在金边向柬埔寨外交与国际合作部捐赠救护车、心电监护仪…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-12/10747367.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网重庆12月12日电 (记者 钟旖)记者12日获悉，当地时间12月10日，“长江之约·文明对话——长江遇见亚马孙”文明对话会在巴西里约热内卢开幕，系列活动将持续至14日。" data-title="“长江之约·文明对话" data-date="12-12 13:24" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-12 13:24</span>
          <span class="news-item-title">“长江之约·文明对话</span>
          <span class="news-value-point">💡 中新网重庆12月12日电 (记者 钟旖)记者12日获悉，当地时间12月10日，“长江之约·文明对话——长江遇见亚马孙”文明对话会在巴西里约热内卢…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-12/10747362.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网巴黎12月12日电 2026中欧年度演讲大会当地时间11日在位于巴黎的联合国教科文组织总部举行。" data-title="2026中欧年度演讲大会在巴黎联合国教科文组织总部举行" data-date="12-12 13:23" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-12 13:23</span>
          <span class="news-item-title">2026中欧年度演讲大会在巴黎联合国教科文组织总部举行</span>
          <span class="news-value-point">💡 中新网巴黎12月12日电 2026中欧年度演讲大会当地时间11日在位于巴黎的联合国教科文组织总部举行</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-12/10747356.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网曼彻斯特12月12日电 (记者 欧阳开宇)中国驻英国大使郑泽光日前访问大曼彻斯特市，会见该市副市长兼索尔福德市长丹尼特。双方就加强中国同大曼彻斯特和索尔福德市的友好交流合作深入交换意见。" data-title="中国驻英大使郑泽光会见大曼彻斯特副市长兼索尔福德市长丹尼特" data-date="12-12 13:23" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-12 13:23</span>
          <span class="news-item-title">中国驻英大使郑泽光会见大曼彻斯特副市长兼索尔福德市长丹尼特</span>
          <span class="news-value-point">💡 中新网曼彻斯特12月12日电 (记者 欧阳开宇)中国驻英国大使郑泽光日前访问大曼彻斯特市，会见该市副市长兼索尔福德市长丹尼特</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-12/10747364.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="新华社纽约12月11日电(记者刘亚南)美国国会参议院11日晚以82票赞成、14票反对的表决结果通过一项短期政府支出法案，以避免联邦政府从美东时间12日开始陷入部分停摆。" data-title="美国会参议院通过短期政府支出法案" data-date="12-12 12:54" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-12 12:54</span>
          <span class="news-item-title">美国会参议院通过短期政府支出法案</span>
          <span class="news-value-point">💡 新华社纽约12月11日电(记者刘亚南)美国国会参议院11日晚以82票赞成、14票反对的表决结果通过一项短期政府支出法案，以避免联邦政府从美东时间…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-12/10747316.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="“我没想到，作为一位国家主席，他没有任何架子。”“他非常热情友善，和我们每个人都聊了很多。”国际舞台上，习近平主席广交朋友、以诚相待，与各界人士、普通民众广泛交流，留下无数动人瞬间，许多国际友人深切感受到习主席平易近人的风范。" data-title="我眼中的习主席｜平易近人的领袖" data-date="12-12 11:05" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-12 11:05</span>
          <span class="news-item-title">我眼中的习主席｜平易近人的领袖</span>
          <span class="news-value-point">💡 “我没想到，作为一位国家主席，他没有任何架子</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/watch/video/13622878/highlights-martin-bakole-demolishes-deontay-wilder-with-huge-ko" target="_blank" rel="noopener" data-cat="shizheng" data-summary="马丁·巴科莱在第三回合中以凶狠的攻势将“青铜轰炸机”迪昂泰·怀尔德击倒，证明自己对后者来说体型过大、力量过强。富里与约书亚的对决现已在全球上线，仅在 Netflix 上观看。" data-title="Highlights: Bakole DEMOLISHES Wilder with HUGE KO!" data-date="12-12 09:48" data-source="天空体育">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-12 09:48</span>
          <span class="news-item-title">精彩瞬间：巴科勒以惊天KO击败怀尔德！</span>
          <span class="news-item-title-en">Highlights: Bakole DEMOLISHES Wilder with HUGE KO!</span>
          <span class="news-value-point">💡 马丁·巴科莱在第三回合中以凶狠的攻势将“青铜轰炸机”迪昂泰·怀尔德击倒，证明自己对后者来说体型过大、力量过强</span>
        </a>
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
        <a class="news-item" href="https://www.nytimes.com/2026/12/11/us/politics/pentagon-kelly-trump-appeals-ruling.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="由三名法官组成的合议庭以2比1的表决结果认定，这位退役海军上校向官兵发出的信息并非要求他们违抗合法命令。" data-title="Pentagon’s Efforts to Punish Mark Kelly Were Unlawful, Appeals Court Rules" data-date="12-12 06:57" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-12 06:57</span>
          <span class="news-item-title">上诉法院裁定，五角大楼惩处马克·凯利的做法不合法</span>
          <span class="news-item-title-en">Pentagon’s Efforts to Punish Mark Kelly Were Unlawful, Appeals Court Rules</span>
          <span class="news-value-point">💡 由三名法官组成的合议庭以2比1的表决结果认定，这位退役海军上校向官兵发出的信息并非要求他们违抗合法命令</span>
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
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.ithome.com/1/040/897.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 12 日消息，OpenAI 高管蒂博 · 索蒂奥（Thibault Sottiaux）今天（12 月 12 日）在 X 平台发布推文，在欢庆 GPT-6.3 Astra 模型发布同时，宣布已经完成额度重置。索蒂奥在今天的推文中提到，12 月 11 日是 OpenAI 成立 11 周年纪念日，本次额度重置将于太平洋标准时间 12 月 11 日 20 点（北京时间 12 月 12 日中午 12 点）开启重置，在北京时间今天中午 12 点 09 分发布的推文中，索蒂奥宣布已完成重置。在额度方面，ChatGPT Plus、Pro 和 Business 用户在 ChatGPT 与 Codex 中的 Astra 使用额度，达到同档套餐下 GPT-6.2 Astra 的 3 倍。新模型" data-title="AI 额度已重置：OpenAI 欢庆 GPT-6.3 Astra 发布，ChatGPT Plus 等享 3x 额度" data-date="12-12 13:30" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-12 13:30</span>
          <span class="news-item-title">AI 额度已重置：OpenAI 欢庆 GPT-6.3 Astra 发布，ChatGPT Plus 等享 3x 额度</span>
          <span class="news-value-point">💡 IT之家 12 月 12 日消息，OpenAI 高管蒂博 · 索蒂奥（Thibault Sottiaux）今天（12 月 12 日）在 X 平台…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/040/894.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 12 日消息，科技媒体 The Verge 今天（12 月 12 日）发布博文，报道称当地时间 12 月 10 日周三举办的外交关系委员会上，参议员伊丽莎白 · 沃伦（Elizabeth Warren）指出，她将在上任参议院银行委员会主席后，将把 AI 监管和对英伟达的调查列为首要议程。IT之家查询公开资料，目前该委员会主席是共和党参议员蒂姆 · 斯科特（Tim Scott），他自 2025 年 1 月 3 日起任职。而民主党将在 1 月 3 日宣誓就任多数党，沃伦有望会接任该职位。她于当地时间 12 月 10 日发表讲话称，企业和高管不应逃避 AI 模型造成危害的民事和刑事责任。如果有人因此受伤，放任风险 AI 上线的管理者应面临严重后果，甚至牢狱之灾。沃伦主张设立专门" data-title="即将执掌美国银行委员会：沃伦盯上英伟达，称黄仁勋证词前后矛盾" data-date="12-12 13:13" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-12 13:13</span>
          <span class="news-item-title">即将执掌美国银行委员会：沃伦盯上英伟达，称黄仁勋证词前后矛盾</span>
          <span class="news-value-point">💡 IT之家 12 月 12 日消息，科技媒体 The Verge 今天（12 月 12 日）发布博文，报道称当地时间 12 月 10 日周三举办的…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/040/890.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 12 日消息，科技媒体 phoronix 昨日（12 月 11 日）发布博文，报道称英特尔给开发者送上“圣诞礼物”，开源推出纹理集神经压缩技术 TSNC。IT之家注：TSNC 全称为 Texture Set Neural Compression，主要用于优化实时渲染，针对基于物理的渲染材质占用资源过多的问题，解决降低存储、流传输、显存和 GPU 内存带宽的开销。英特尔称，与未压缩的原始纹理相比，TSNC 最多可将显存占用缩小至 18 分之一。通俗地说，游戏里一块材质往往由多张贴图叠加而成，体积很大。TSNC 借助神经网络压缩整套贴图，利用同一材质内各贴图之间的相关性，把整套纹理编码成一份紧凑的潜在表示，再配一个小型多层感知机（MLP），再在渲染时还原，因此能让显存更宽裕，" data-title="英特尔开源 TSNC：游戏贴图最高可缩小至 1/18" data-date="12-12 12:47" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-12 12:47</span>
          <span class="news-item-title">英特尔开源 TSNC：游戏贴图最高可缩小至 1/18</span>
          <span class="news-value-point">💡 IT之家 12 月 12 日消息，科技媒体 phoronix 昨日（12 月 11 日）发布博文，报道称英特尔给开发者送上“圣诞礼物”，开源推出…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/11/us/politics/congress-gives-trump-power-over-copyright-office.html" target="_blank" rel="noopener" data-cat="keji" data-summary="由共和党起草的该条款将赋予白宫在人工智能时代制定知识产权法规的权力，这引发了民主党的担忧。" data-title="Congress Gives Trump Power Over Copyright Office, Stoking A.I. Fears" data-date="12-12 10:18" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-12 10:18</span>
          <span class="news-item-title">国会赋予特朗普对版权局的掌控权，加剧了人们对人工智能的担忧</span>
          <span class="news-item-title-en">Congress Gives Trump Power Over Copyright Office, Stoking A.I. Fears</span>
          <span class="news-value-point">💡 由共和党起草的该条款将赋予白宫在人工智能时代制定知识产权法规的权力，这引发了民主党的担忧</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/040/808.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 12 日消息，科技媒体 Business Insider 今天（12 月 12 日）发布博文，报道称 OpenAI 正在加速推进上市进程，乐观预估可在 2027 年上半年完成上市，并有可能刷新人类 IPO 上市纪录。知情人士透露，OpenAI 公司已私下向 IPO 行业人士表示，对 2027 年上半年完成上市持乐观态度，并力争最早在 2027 年初做好上市准备。OpenAI 首席财务官萨拉 · 弗莱尔与总裁格雷格 · 布罗克曼此前曾公开提及，公司可能于 2027 年启动上市。最新消息进一步收窄了外界对上市时间窗口的预期，也让 OpenAI 的资本化进程持续升温。从行业层面看，OpenAI 若按计划推进上市，将成为全球人工智能热潮中的重要标志性事件。大模型研发投入高、算力成" data-title="又一 AI 巨无霸冲刺上市：OpenAI 最快明年初敲钟，有望刷新人类史上 IPO 纪录" data-date="12-12 08:25" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-12 08:25</span>
          <span class="news-item-title">又一 AI 巨无霸冲刺上市：OpenAI 最快明年初敲钟，有望刷新人类史上 IPO 纪录</span>
          <span class="news-value-point">💡 IT之家 12 月 12 日消息，科技媒体 Business Insider 今天（12 月 12 日）发布博文，报道称 OpenAI 正在加速…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/ai-artificial-intelligence/1055315/google-synthid-c2pa-ai-images-video" target="_blank" rel="noopener" data-cat="keji" data-summary="现在，Google 的 SynthID 检测器还可以识别 C2PA 内容凭证，从而标记更多由 AI 生成或 AI 编辑的媒体内容，并提供有关其制作方式的背景信息。SynthID 是 Google 开发的一种水印方法，可以指示上传内容是否……" data-title="Google’s SynthID Detector is checking for C2PA metadata now" data-date="12-12 07:13" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-12 07:13</span>
          <span class="news-item-title">Google 的 SynthID 检测器正在检查 C2PA 元数据</span>
          <span class="news-item-title-en">Google’s SynthID Detector is checking for C2PA metadata now</span>
          <span class="news-value-point">💡 现在，Google 的 SynthID 检测器还可以识别 C2PA 内容凭证，从而标记更多由 AI 生成或 AI 编辑的媒体内容，并提供有关其制…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-12/10747276.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="中新社伦敦12月11日电 (记者 欧阳开宇)英国国家统计局11日发布数据显示，10月国内生产总值环比零增长，不及市场预期。能源与借贷成本走高，影响居民消费和企业经营，人工智能关联产业则表现亮眼，成为经济中的突出亮点。" data-title="英国10月经济增长停滞" data-date="12-12 06:34" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-12 06:34</span>
          <span class="news-item-title">英国10月经济增长停滞</span>
          <span class="news-value-point">💡 中新社伦敦12月11日电 (记者 欧阳开宇)英国国家统计局11日发布数据显示，10月国内生产总值环比零增长，不及市场预期</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/ai-artificial-intelligence/1054987/openai-gpt-6-3-astra" target="_blank" rel="noopener" data-cat="keji" data-summary="OpenAI 正在推出 GPT-6.3 Astra，这是该公司一款全新、更高效的旗舰人工智能模型，据该公司称，该模型首次能够原生感知音频和视频。现在，不再使用将动作和声音分解为静态图像和文本转录的工具。" data-title="OpenAI says GPT-6.3 Astra now natively understands video and audio" data-date="12-12 03:00" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-12 03:00</span>
          <span class="news-item-title">OpenAI 表示，GPT-6.3 Astra 现在能够原生理解视频和音频</span>
          <span class="news-item-title-en">OpenAI says GPT-6.3 Astra now natively understands video and audio</span>
          <span class="news-value-point">💡 OpenAI 正在推出 GPT-6.3 Astra，这是该公司一款全新、更高效的旗舰人工智能模型，据该公司称，该模型首次能够原生感知音频和视频</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/big-tech/nvidia-to-tackle-chip-smuggling-by-leasing-advanced-ai-chips-to-regional-cloud-providers-rather-than-selling-them-end-to-end-compliance-business-model-means-nvidia-will-retain-ownership-of-chips-for-entire-useful-lifespan-starting-with-vera-rubin" target="_blank" rel="noopener" data-cat="keji" data-summary="英伟达首席执行官黄仁勋表示，该公司将“保留”人工智能系统的所有权，以防止转售给中国。" data-title="Nvidia to tackle chip smuggling by leasing advanced AI chips to regional cloud providers, rather than selling them" data-date="12-12 01:49" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-12 01:49</span>
          <span class="news-item-title">英伟达将通过向区域云服务提供商租赁先进的人工智能芯片而非出售，来打击芯片走私行为</span>
          <span class="news-item-title-en">Nvidia to tackle chip smuggling by leasing advanced AI chips to regional cloud providers, rather than selling them</span>
          <span class="news-value-point">💡 英伟达首席执行官黄仁勋表示，该公司将“保留”人工智能系统的所有权，以防止转售给中国</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/data-centers/elon-musk-plans-to-build-massive-64ft-wall-around-colossus-ai-data-center-power-plant-to-reduce-noise-pollution-barriers-will-be-taller-than-mexico-border-wall-and-great-wall-of-china" target="_blank" rel="noopener" data-cat="keji" data-summary="这堵64英尺高的墙应该有助于吸收发电厂产生的部分噪音，并将其从邻近区域引开。" data-title="Elon Musk plans to build massive 64-foot-tall wall around Colossus AI data center power plant to reduce noise pollution" data-date="12-12 01:27" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-12 01:27</span>
          <span class="news-item-title">埃隆·马斯克计划在 Colossus AI 数据中心发电厂周围建造一座 64 英尺高的巨型墙体，以减少噪音污染</span>
          <span class="news-item-title-en">Elon Musk plans to build massive 64-foot-tall wall around Colossus AI data center power plant to reduce noise pollution</span>
          <span class="news-value-point">💡 这堵64英尺高的墙应该有助于吸收发电厂产生的部分噪音，并将其从邻近区域引开</span>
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
          <span class="news-item-title">报纸：阿森纳就巴西小将的转会事宜进行进一步谈判</span>
          <span class="news-item-title-en">Papers: Arsenal hold further talks over Brazilian teenager</span>
          <span class="news-value-point">💡 周六报纸的热门报道和转移谣言...</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13622873/arsenal-end-pursuit-of-vinicius-jr-and-will-look-elsewhere-for-left-winger-in-january-paper-talk" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="周六报纸的热门报道和转移谣言..." data-title="Papers: Arsenal hold further talks over Brazilian teenager" data-date="12-12 07:40" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-12 07:40</span>
          <span class="news-item-title">报纸：阿森纳就巴西小将的转会事宜进行进一步谈判</span>
          <span class="news-item-title-en">Papers: Arsenal hold further talks over Brazilian teenager</span>
          <span class="news-value-point">💡 周六报纸的热门报道和转移谣言...</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13622866/wrexham-phil-parkinson-criticises-referee-gavin-ward-after-penalty-appeal-controversially-turned-down-in-defeat-to-bolton" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在雷克瑟姆队以 0-1 输给博尔顿队的比赛中，雷克瑟姆队被判无效点球。赛后，雷克瑟姆队主教练菲尔·帕金森在采访中批评了裁判加文·沃德。" data-title="&#39;Not sure how he gets games!&#39; - Parkinson criticises ref after Wrexham denied pen" data-date="12-12 07:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-12 07:00</span>
          <span class="news-item-title">“真不知道他是怎么得到执法比赛的机会的！- 帕金森在雷克瑟姆被判无点球后批评裁判</span>
          <span class="news-item-title-en">'Not sure how he gets games!' - Parkinson criticises ref after Wrexham denied pen</span>
          <span class="news-value-point">💡 在雷克瑟姆队以 0-1 输给博尔顿队的比赛中，雷克瑟姆队被判无效点球</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/bolton-wanderers-vs-wrexham/report/560739" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="博尔顿周五晚以 1-0 击败雷克瑟姆，自 2013 年 3 月以来首次取得英冠联赛四连胜。" data-title="Iling-Junior fires Bolton past Wrexham - and to fourth straight win" data-date="12-12 06:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-12 06:00</span>
          <span class="news-item-title">伊林-朱尼尔助博尔顿击败雷克瑟姆，豪取四连胜</span>
          <span class="news-item-title-en">Iling-Junior fires Bolton past Wrexham - and to fourth straight win</span>
          <span class="news-value-point">💡 博尔顿周五晚以 1-0 击败雷克瑟姆，自 2013 年 3 月以来首次取得英冠联赛四连胜</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13622299/andy-burnham-no-10-releases-details-of-54-events-where-prime-minister-met-with-man-city-officials-while-mayor-of-manchester" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="安迪·伯纳姆（Andy Burnham）在大曼彻斯特市长任职期间与曼城俱乐部的往来详情，已在备受期待的发布中公布。" data-title="Burnham met with Man City officials at 54 events" data-date="12-12 02:50" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-12 02:50</span>
          <span class="news-item-title">伯纳姆在54场活动中与曼城官员会面</span>
          <span class="news-item-title-en">Burnham met with Man City officials at 54 events</span>
          <span class="news-value-point">💡 安迪·伯纳姆（Andy Burnham）在大曼彻斯特市长任职期间与曼城俱乐部的往来详情，已在备受期待的发布中公布</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/bolton-wanderers-vs-wrexham/live/560739" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Bolton 1-0 Wrexham highlights" data-title="Bolton 1-0 Wrexham highlights" data-date="12-12 02:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-12 02:30</span>
          <span class="news-item-title">博尔顿 1-0 雷克瑟姆精彩集锦</span>
          <span class="news-item-title-en">Bolton 1-0 Wrexham highlights</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c6074y703ld1o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="英超联赛提醒各俱乐部，如果球员踢倒标志筒，仍将被出示黄牌。" data-title="Clubs reminded kicking spare balls will be punished" data-date="12-12 01:42" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-12 01:42</span>
          <span class="news-item-title">俱乐部提醒称，踢备用球将被处罚</span>
          <span class="news-item-title-en">Clubs reminded kicking spare balls will be punished</span>
          <span class="news-value-point">💡 英超联赛提醒各俱乐部，如果球员踢倒标志筒，仍将被出示黄牌</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13622733/enzo-fernandez-praises-man-city-boss-enzo-maresca-ahead-of-their-reunion-with-former-club-chelsea" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="恩佐·费尔南德斯向恩佐·马雷斯卡致敬，这对曼城组合将于周六迎战他们的前俱乐部切尔西。" data-title="Fernandez pays tribute to Maresca ahead of Chelsea reunion" data-date="12-12 01:10" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-12 01:10</span>
          <span class="news-item-title">费尔南德斯在与切尔西重逢前向马雷斯卡致敬</span>
          <span class="news-item-title-en">Fernandez pays tribute to Maresca ahead of Chelsea reunion</span>
          <span class="news-value-point">💡 恩佐·费尔南德斯向恩佐·马雷斯卡致敬，这对曼城组合将于周六迎战他们的前俱乐部切尔西</span>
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
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-12/10747394.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="“一份二三十页的知情同意书，几分钟就签完。”" data-title="临床试验乱象背后：谁来为受试者的安全“兜底”？" data-date="12-12 13:46" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-12 13:46</span>
          <span class="news-item-title">临床试验乱象背后：谁来为受试者的安全“兜底”？</span>
          <span class="news-value-point">💡 “一份二三十页的知情同意书，几分钟就签完</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-12/10747386.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网武汉12月12日电 (马芙蓉 江慧)记者12日从中国科学院武汉植物园获悉，该园科研团队发现景天科石莲属新种，并根据其花色，将其命名为粉花石莲。相关成果于近日发表于国际期刊《植物分类》(Phytotaxa)。" data-title="武汉科研团队发现植物新种粉花石莲" data-date="12-12 13:31" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-12 13:31</span>
          <span class="news-item-title">武汉科研团队发现植物新种粉花石莲</span>
          <span class="news-value-point">💡 中新网武汉12月12日电 (马芙蓉 江慧)记者12日从中国科学院武汉植物园获悉，该园科研团队发现景天科石莲属新种，并根据其花色，将其命名为粉花石…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/040/895.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 12 日消息，博主 @数码闲聊站 今日发文透露，华为畅享 100 系列 3 款机型在 W49 (11 月 30 日-12 月 6 日) 期间累计激活销量突破 100 万台。另外，下一代机型（或命名 110 系列）也在打磨中，其中 Pro Max 内部代号“祁连山”。参考IT之家此前报道，华为畅享 100 系列手机于 10 月 28 日发布，10 月 31 日 10:08 首销，售价 1399 元起。其中标准版搭载麒麟 8000S 处理器，配备 6.56 英寸 720P LCD 水滴屏；Pro 搭载麒麟 8020A 处理器，内置 6100mAh 电池；Pro Max 至高搭载麒麟 8020 处理器，并 8800mAh 巨鲸电池。11 月初，博主 @RD观测 今日曝光了系列新" data-title="曝华为畅享 100 系列 3 款机型累计激活量突破百万，下一代“祁连山”打磨中" data-date="12-12 13:21" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-12 13:21</span>
          <span class="news-item-title">曝华为畅享 100 系列 3 款机型累计激活量突破百万，下一代“祁连山”打磨中</span>
          <span class="news-value-point">💡 IT之家 12 月 12 日消息，博主 @数码闲聊站 今日发文透露，华为畅享 100 系列 3 款机型在 W49 (11 月 30 日-12 月…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-12/10747379.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网吉林12月12日电 (记者 苍雁 石洪宇)12日，吉林市政府新闻办公室召开新闻发布会介绍，新雪季吉林市将全面推动六大升级，持续擦亮“雾凇之都”金字招牌，全方位提升游客游览体验。" data-title="六重胜境赏琼花 “雾凇之都”吉林市升级赏凇体验迎客" data-date="12-12 13:13" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-12 13:13</span>
          <span class="news-item-title">六重胜境赏琼花 “雾凇之都”吉林市升级赏凇体验迎客</span>
          <span class="news-value-point">💡 中新网吉林12月12日电 (记者 苍雁 石洪宇)12日，吉林市政府新闻办公室召开新闻发布会介绍，新雪季吉林市将全面推动六大升级，持续擦亮“雾凇之…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-12/10747378.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网天津12月12日电 (记者 江莹)天津铁路运输法院11日召开新闻发布会，发布《天津铁路运输法院实质化解环保行政争议工作情况(2021-2026)》白皮书，通报该院集中管辖环保行政案件以来，以司法手段推动生态环境行政争议实质化解的工作成效。" data-title="天津铁路运输法院发布白皮书 实质化解环保行政争议" data-date="12-12 13:13" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-12 13:13</span>
          <span class="news-item-title">天津铁路运输法院发布白皮书 实质化解环保行政争议</span>
          <span class="news-value-point">💡 中新网天津12月12日电 (记者 江莹)天津铁路运输法院11日召开新闻发布会，发布《天津铁路运输法院实质化解环保行政争议工作情况(2021-20…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/040/891.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 12 日消息，科技媒体 TechPowerUp 今天（12 月 12 日）发布博文，报道称暴力熊（Thermal Grizzly）联合追风者（Phanteks），推出 WireView II Phanteks Edition 显卡供电监控与保护设备。IT之家援引博文介绍，这款配件是 Phanteks EX6 Ultra 套装的专属配件，为 12V-2x6（16 针）供电接口加入被动负载均衡功能。它可以实时读取 12V-2x6 接口六条 +12V 供电线各自的电流，同时监测电压、温度和总功率。读数可通过 NexLinq 应用显示在机箱自带的 10 英寸 1600x720 屏幕上。一旦检测到异常，设备能触发蜂鸣警报、通过感应线切断显卡供电，或直接关闭 Windows 系统。该" data-title="暴力熊推出追风者联名款 WireView II，给 16 针显卡供电加上负载均衡" data-date="12-12 12:58" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-12 12:58</span>
          <span class="news-item-title">暴力熊推出追风者联名款 WireView II，给 16 针显卡供电加上负载均衡</span>
          <span class="news-value-point">💡 IT之家 12 月 12 日消息，科技媒体 TechPowerUp 今天（12 月 12 日）发布博文，报道称暴力熊（Thermal Grizz…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-12/10747357.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新社北京12月12日电 题：专访赖冠霖：从“前偶像”到“准导演”，重新认识生活" data-title="专访赖冠霖：从“前偶像”到“准导演”，重新认识生活" data-date="12-12 12:52" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-12 12:52</span>
          <span class="news-item-title">专访赖冠霖：从“前偶像”到“准导演”，重新认识生活</span>
          <span class="news-value-point">💡 中新社北京12月12日电 题：专访赖冠霖：从“前偶像”到“准导演”，重新认识生活</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/040/888.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 12 日消息，《巫师 4》再次在昨天（11 日）的 TGA 颁奖典礼上大放异彩，展示的新内容让玩家看到了更多希里的画面，短暂展现了 Lady Gaga 参与游戏的内容，甚至还透露了利维亚的杰洛特将回归。不过，这次展示唯独缺少了游戏实机演示。距离《巫师 4》正式推出仍有相当长的时间，目前最早也要等到 2028 年。此前，CD Projekt Red 发布了多部电影式预告片和一段技术演示。这次，CDPR 也意识到了玩家的期待，并希望让大家相信，未来公开的游戏画面不会令人失望。在接受外媒 Find Your Next Game 采访时，CDPR 的开发人员谈到了《巫师 4》的实际玩法和画面表现。针对最新发布的电影式预告片，公司电影动画总监卡耶坦 · 卡普希钦斯基解释道：“这些都" data-title="CDPR 确认：《巫师 4》实机效果将与预告片“相当接近”" data-date="12-12 12:40" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-12 12:40</span>
          <span class="news-item-title">CDPR 确认：《巫师 4》实机效果将与预告片“相当接近”</span>
          <span class="news-value-point">💡 IT之家 12 月 12 日消息，《巫师 4》再次在昨天（11 日）的 TGA 颁奖典礼上大放异彩，展示的新内容让玩家看到了更多希里的画面，短暂…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/040/887.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 12 日消息，雷柏现已在京东上架 MT760 PRO 办公鼠标，该产品采用霍尔磁感应侧滚轮，支持三模连接，定价为 229 元。京东雷柏 MT760PRO 229 元直达链接该产品尺寸为 125mm×81mm×47mm，重量约为 110g±5g。其采用非对称右手人体工学造型，并在不同区域运用了差异化材质与纹理：主按键区使用硬硅胶磨砂质感材质，拇指托位则覆有软硅胶亲肤材质，侧裙带有刻度纹理以增强防滑防汗效果。该鼠标配备了两颗金属滚轮，其中顶部的正滚轮为不锈钢飞梭滚轮，利用磁阻尼结构实现慢滚时的清晰刻度感与快滚时的顺滑无阻状态切换；拇指位设有独立的霍尔磁感应铝合金侧滚轮，采用非接触式磁感应原理，支持在表格或画布软件中进行横向滚动操作。全机身均采用轻音按键设计，以降低点击声响。该" data-title="雷柏推出 MT760 PRO 办公鼠标：霍尔磁感应侧滚轮、PAW 3220 传感器，229 元" data-date="12-12 12:37" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-12 12:37</span>
          <span class="news-item-title">雷柏推出 MT760 PRO 办公鼠标：霍尔磁感应侧滚轮、PAW 3220 传感器，229 元</span>
          <span class="news-value-point">💡 IT之家 12 月 12 日消息，雷柏现已在京东上架 MT760 PRO 办公鼠标，该产品采用霍尔磁感应侧滚轮，支持三模连接，定价为 229 元</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-12/10747350.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="“不以利益为重，大家才会把你当家人；只想挣钱，就别做医生” ，一对父子村医守了乡邻一辈子" data-title="“不以利益为重，大家才会把你当家人”一对父子村医守了乡邻一辈子" data-date="12-12 12:32" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-12 12:32</span>
          <span class="news-item-title">“不以利益为重，大家才会把你当家人”一对父子村医守了乡邻一辈子</span>
          <span class="news-value-point">💡 “不以利益为重，大家才会把你当家人</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-12/10747345.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="临近年底，“铁路畅行会员积分将于12月31日统一清零”的说法，在社交平台上流传，不少旅客连忙打开12306App查询积分、集中兑换车票。有旅客担心跨年后积分全部作废，也有旅客才刚刚留意到原来自己账户里还有会员积分可以使用。" data-title="辟谣：铁路畅行积分不会12月31日统一清零" data-date="12-12 12:06" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-12 12:06</span>
          <span class="news-item-title">辟谣：铁路畅行积分不会12月31日统一清零</span>
          <span class="news-value-point">💡 临近年底，“铁路畅行会员积分将于12月31日统一清零”的说法，在社交平台上流传，不少旅客连忙打开12306App查询积分、集中兑换车票</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-12/10747340.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网北京12月12日电 纪录片《中老铁路纪行》在全球107个国家和地区播出，记录铁路职工成长梦想的纪录片《认识你很温暖》获香港紫荆花国际电影节最佳纪录短片奖，讲述抗美援朝铁路英模事迹的评书《挑“滑车”》荣获中国曲艺牡丹奖……" data-title="宋强太：5年来，铁路文艺百花竞放、硕果累累" data-date="12-12 11:56" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-12 11:56</span>
          <span class="news-item-title">宋强太：5年来，铁路文艺百花竞放、硕果累累</span>
          <span class="news-value-point">💡 中新网北京12月12日电 纪录片《中老铁路纪行》在全球107个国家和地区播出，记录铁路职工成长梦想的纪录片《认识你很温暖》获香港紫荆花国际电影节…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/11/us/milwaukee-islamic-center-shooting-mosque.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="周五，威斯康星州一家伊斯兰中心发生枪击事件，另有一人受伤。官员表示，枪手也被击毙。" data-title="One Killed in ‘Targeted Attack’ at Milwaukee Mosque, Police Say" data-date="12-12 11:53" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-12 11:53</span>
          <span class="news-item-title">警方称，密尔沃基清真寺发生“有针对性的袭击”，造成一人死亡</span>
          <span class="news-item-title-en">One Killed in ‘Targeted Attack’ at Milwaukee Mosque, Police Say</span>
          <span class="news-value-point">💡 周五，威斯康星州一家伊斯兰中心发生枪击事件，另有一人受伤</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/11/us/milwaukee-mosque-shooting-suspect.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="据称，这名来自威斯康星州小镇埃哲顿的19岁男子在袭击时身穿饰有纳粹标志的战术装备，这让认识他的人感到震惊。" data-title="What We Know About the Suspect in the Mosque Shooting" data-date="12-12 11:50" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-12 11:50</span>
          <span class="news-item-title">我们对清真寺枪击案嫌疑人的了解</span>
          <span class="news-item-title-en">What We Know About the Suspect in the Mosque Shooting</span>
          <span class="news-value-point">💡 据称，这名来自威斯康星州小镇埃哲顿的19岁男子在袭击时身穿饰有纳粹标志的战术装备，这让认识他的人感到震惊</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/watch/video/13622880/highlights-anthony-joshua-humbles-the-gypsy-king-aj-outwits-tyson-fury-in-tactical-battle" target="_blank" rel="noopener" data-cat="zonghe" data-summary="在普林西帕里蒂体育场举行的重量级超级大战中，安东尼·约书亚展现了巅峰状态的拳击技巧，智取泰森·富里，并以点数获胜。富里与约书亚的对决现已在全球上线，仅在 Netflix 上独家播出。" data-title="Highlights: Heavyweight humbling as Joshua and Fury finally settle rivalry" data-date="12-12 11:50" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-12 11:50</span>
          <span class="news-item-title">精彩看点：约书亚与富里终于了结宿怨，上演一场精彩的重量级拳王争霸赛</span>
          <span class="news-item-title-en">Highlights: Heavyweight humbling as Joshua and Fury finally settle rivalry</span>
          <span class="news-value-point">💡 在普林西帕里蒂体育场举行的重量级超级大战中，安东尼·约书亚展现了巅峰状态的拳击技巧，智取泰森·富里，并以点数获胜</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-12 13:59（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
