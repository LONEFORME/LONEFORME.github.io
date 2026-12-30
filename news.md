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
      <span>2026-12-31 03:46 抓取更新</span>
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
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×16 · 天空体育×13</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.chinanews.com.cn/gj/2026/12-31/10757621.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="当地时间30日，美国总统特朗普称，他与俄罗斯总统普京刚刚进行了通话。双方讨论了有关俄乌战事的问题。" data-title="美总统特朗普称其与俄总统普京进行通话 讨论俄乌战事" data-date="12-31 00:09" data-source="中国新闻网">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
        <span class="hero-featured-date">🕒 12-31 00:09</span>
      </div>
      <h2 class="hero-featured-title">美总统特朗普称其与俄总统普京进行通话 讨论俄乌战事</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-is-destroying-the-job-market-in-the-uk-a-recruitment-firm-reports-a-near-80-drop-in-jobs-for-graduates-and-programming-roles-are-among-the-most-impacted" target="_blank" rel="noopener" data-cat="keji" data-summary="英国最大的招聘公司Reed表示，在其网站上发布的毕业生职位数量大幅下降。" data-title="AI is destroying the UK job market — recruitment firm reports a near 80% drop in jobs for graduates, and programming roles are among the most impacted" data-date="12-31 02:59" data-source="Tom's Hardware">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
      </div>
      <p class="hero-sub-title">人工智能正在摧毁英国的就业市场——一家招聘公司报告称，面向毕业生的职位数量下降了近80%，其中受影响最大的是编程岗位。</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/football/aston-villa-vs-liverpool/live/559614" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Aston Villa vs Liverpool team news as Barcola and Wirtz start LIVE!" data-title="Aston Villa vs Liverpool team news as Barcola and Wirtz start LIVE!" data-date="12-31 02:45" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">阿斯顿维拉对阵利物浦的球队消息：巴尔科拉和维尔茨首发，敬请关注直播！</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/darts/live-blog/12040/13628306/world-darts-championship-latest-scores-highlights-with-martin-schindler-daryl-gurney-and-gary-anderson-in-action-at-alexandra-palace" target="_blank" rel="noopener" data-cat="zonghe" data-summary="World Darts Championship: Bunting leads Smith with Humphries to come LIVE!" data-title="World Darts Championship: Bunting leads Smith with Humphries to come LIVE!" data-date="12-31 02:40" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">世界飞镖锦标赛：邦廷领先史密斯，汉弗莱斯即将登场！</p>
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
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-31/10757621.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="当地时间30日，美国总统特朗普称，他与俄罗斯总统普京刚刚进行了通话。双方讨论了有关俄乌战事的问题。" data-title="美总统特朗普称其与俄总统普京进行通话 讨论俄乌战事" data-date="12-31 00:09" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-31 00:09</span>
          <span class="news-item-title">美总统特朗普称其与俄总统普京进行通话 讨论俄乌战事</span>
          <span class="news-value-point">💡 当地时间30日，美国总统特朗普称，他与俄罗斯总统普京刚刚进行了通话</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-30/10757618.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="乌克兰最高拉达“人民公仆”党议会党团主席、乌方谈判代表阿拉哈米亚12月30日在社交媒体发布消息称，乌俄双方已就大规模被俘人员交换第三阶段达成最终协议，计划于2027年1月7日各自交换500名被俘人员。阿拉哈米亚说，在释放乌克兰平民的问题上也取得了实质性进展，乌方将适时向公众通报后续安排。(总台记者 王晋燕)" data-title="乌官员称乌俄预计1月7日再交换被俘人员" data-date="12-30 23:49" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-30 23:49</span>
          <span class="news-item-title">乌官员称乌俄预计1月7日再交换被俘人员</span>
          <span class="news-value-point">💡 乌克兰最高拉达“人民公仆”党议会党团主席、乌方谈判代表阿拉哈米亚12月30日在社交媒体发布消息称，乌俄双方已就大规模被俘人员交换第三阶段达成最终…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-30/10757532.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社马尼拉12月30日电 (记者 周璟)据菲律宾媒体30日报道，菲律宾农业部最新数据表示，持续性厄尔尼诺现象已造成该国农业损失约111.5亿比索(约合1.74亿美元)，超过36万名农民和渔民受到影响。" data-title="厄尔尼诺致菲律宾农业损失逾110亿比索" data-date="12-30 23:28" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-30 23:28</span>
          <span class="news-item-title">厄尔尼诺致菲律宾农业损失逾110亿比索</span>
          <span class="news-value-point">💡 中新社马尼拉12月30日电 (记者 周璟)据菲律宾媒体30日报道，菲律宾农业部最新数据表示，持续性厄尔尼诺现象已造成该国农业损失约111.5亿比…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-30/10757612.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="日本政府12月正式通过新版“安保三文件”，决定大幅提升防卫费，提出进一步强化所谓“对敌基地攻击能力”，并计划建造可垂直发射远程导弹的新型潜艇。日方以“安保”为幌子扩军备武，严重背离日方承诺的“专守防卫”原则。" data-title="日本有识之士：必须正视侵略历史 警惕重蹈战争覆辙" data-date="12-30 23:13" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-30 23:13</span>
          <span class="news-item-title">日本有识之士：必须正视侵略历史 警惕重蹈战争覆辙</span>
          <span class="news-value-point">💡 日本政府12月正式通过新版“安保三文件”，决定大幅提升防卫费，提出进一步强化所谓“对敌基地攻击能力”，并计划建造可垂直发射远程导弹的新型潜艇</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-30/10757611.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="全球@中国|2026中国热词刷屏海外社媒 外国人从“走近中国”到“带走中国”" data-title="2026中国热词刷屏海外社媒 外国人从“走近中国”到“带走中国”" data-date="12-30 23:12" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-30 23:12</span>
          <span class="news-item-title">2026中国热词刷屏海外社媒 外国人从“走近中国”到“带走中国”</span>
          <span class="news-value-point">💡 全球@中国|2026中国热词刷屏海外社媒 外国人从“走近中国”到“带走中国”</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-30/10757550.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="百舸争流，万象更新。我们即将告别2026年，迎来2027年。" data-title="时习之丨重温习近平主席新年贺词，句句暖心!" data-date="12-30 22:29" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-30 22:29</span>
          <span class="news-item-title">时习之丨重温习近平主席新年贺词，句句暖心!</span>
          <span class="news-value-point">💡 百舸争流，万象更新</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-30/10757554.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="日月其迈，岁律更新。时间的答卷上，一个个目标铭刻奋斗历程，指明前进方向。" data-title="一见·从“全年主要目标”到“百年奋斗目标”" data-date="12-30 22:29" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-30 22:29</span>
          <span class="news-item-title">一见·从“全年主要目标”到“百年奋斗目标”</span>
          <span class="news-value-point">💡 日月其迈，岁律更新</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/30/us/politics/dsa-cuban-government-statement.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="美国民主社会主义者组织表示，古巴政府是世界的“榜样”。一位民主党众议员表示，该组织“荒谬地天真”。" data-title="The D.S.A. Extols the Cuban Government, and Some Democrats Wince" data-date="12-30 21:54" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-30 21:54</span>
          <span class="news-item-title">DSA 赞扬古巴政府，一些民主党人感到不快</span>
          <span class="news-item-title-en">The D.S.A. Extols the Cuban Government, and Some Democrats Wince</span>
          <span class="news-value-point">💡 美国民主社会主义者组织表示，古巴政府是世界的“榜样”</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-30/10757517.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月30日电 (记者 张晓曦 陈建新)国务院台办12月30日在北京举行2026年最后一场例行新闻发布会。发言人朱凤莲就民进党当局指责美国总统特朗普发表“错误言论”、武汉至台南航线复航等热点回答记者提问。" data-title="国台办发布会聚焦特朗普涉台言论遭指责、武汉至台南航线复航等热点" data-date="12-30 21:21" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-30 21:21</span>
          <span class="news-item-title">国台办发布会聚焦特朗普涉台言论遭指责、武汉至台南航线复航等热点</span>
          <span class="news-value-point">💡 中新社北京12月30日电 (记者 张晓曦 陈建新)国务院台办12月30日在北京举行2026年最后一场例行新闻发布会</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-30/10757530.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月30日电 据广西壮族自治区纪委监委消息：经广西壮族自治区党委批准，自治区纪委监委对自治区政务服务监督管理办公室原副巡视员徐建光严重违纪违法问题进行了立案审查调查。" data-title="广西壮族自治区政务服务监督管理办公室原副巡视员徐建光被开除党籍" data-date="12-30 21:18" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-30 21:18</span>
          <span class="news-item-title">广西壮族自治区政务服务监督管理办公室原副巡视员徐建光被开除党籍</span>
          <span class="news-value-point">💡 中新网12月30日电 据广西壮族自治区纪委监委消息：经广西壮族自治区党委批准，自治区纪委监委对自治区政务服务监督管理办公室原副巡视员徐建光严重违…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-30/10757525.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月30日电 据甘肃省纪委监委消息：甘肃省住房和城乡建设厅原党组成员、副厅长蔡林峥涉嫌严重违纪违法，主动投案，目前正接受甘肃省纪委监委纪律审查和监察调查。" data-title="甘肃省住房和城乡建设厅原党组成员、副厅长蔡林峥被查" data-date="12-30 21:18" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-30 21:18</span>
          <span class="news-item-title">甘肃省住房和城乡建设厅原党组成员、副厅长蔡林峥被查</span>
          <span class="news-value-point">💡 中新网12月30日电 据甘肃省纪委监委消息：甘肃省住房和城乡建设厅原党组成员、副厅长蔡林峥涉嫌严重违纪违法，主动投案，目前正接受甘肃省纪委监委纪…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-30/10757497.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网吉隆坡12月30日电 (记者 刘育英)马来西亚航空(马航)30日宣布，自2027年1月1日起，禁止乘客携带额定容量超过100瓦时(Wh)的充电宝登机，每名乘客最多可携带两个充电宝。" data-title="马航明年元旦起禁带逾100瓦时充电宝登机" data-date="12-30 20:46" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-30 20:46</span>
          <span class="news-item-title">马航明年元旦起禁带逾100瓦时充电宝登机</span>
          <span class="news-value-point">💡 中新网吉隆坡12月30日电 (记者 刘育英)马来西亚航空(马航)30日宣布，自2027年1月1日起，禁止乘客携带额定容量超过100瓦时(Wh)的…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-30/10757507.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="法国巴黎巴诗威百货公司(BHV)在经营170年后，于当地时间27日关门歇业。" data-title="法国老牌百货经营170年后关门" data-date="12-30 20:09" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-30 20:09</span>
          <span class="news-item-title">法国老牌百货经营170年后关门</span>
          <span class="news-value-point">💡 法国巴黎巴诗威百货公司(BHV)在经营170年后，于当地时间27日关门歇业</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/ck4ggpy2zp71o/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="shizheng" data-summary="部分美国民众欢迎这次军事行动，但也有人担心，美国可能因此卷入另一场冲突。" data-title="“极度失望”还是“充满期待”：美国民众如何看待轰炸古巴？" data-date="12-30 18:13" data-source="BBC">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-30 18:13</span>
          <span class="news-item-title">“极度失望”还是“充满期待”：美国民众如何看待轰炸古巴？</span>
          <span class="news-value-point">💡 部分美国民众欢迎这次军事行动，但也有人担心，美国可能因此卷入另一场冲突</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cqx22g63dpl4o/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="shizheng" data-summary="美国向古巴开火，引发委内瑞拉似曾相识感。但古巴缺乏合适替代领导人、体制高度凝聚且反对派难以整合等，白宫因此难以复制对委内瑞拉的行动。" data-title="美国突袭委内瑞拉经验为何难以沿用到古巴？" data-date="12-30 16:37" data-source="BBC">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-30 16:37</span>
          <span class="news-item-title">美国突袭委内瑞拉经验为何难以沿用到古巴？</span>
          <span class="news-value-point">💡 美国向古巴开火，引发委内瑞拉似曾相识感</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-is-destroying-the-job-market-in-the-uk-a-recruitment-firm-reports-a-near-80-drop-in-jobs-for-graduates-and-programming-roles-are-among-the-most-impacted" target="_blank" rel="noopener" data-cat="keji" data-summary="英国最大的招聘公司Reed表示，在其网站上发布的毕业生职位数量大幅下降。" data-title="AI is destroying the UK job market — recruitment firm reports a near 80% drop in jobs for graduates, and programming roles are among the most impacted" data-date="12-31 02:59" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-31 02:59</span>
          <span class="news-item-title">人工智能正在摧毁英国的就业市场——一家招聘公司报告称，面向毕业生的职位数量下降了近80%，其中受影响最大的是编程岗位。</span>
          <span class="news-item-title-en">AI is destroying the UK job market — recruitment firm reports a near 80% drop in jobs for graduates, and programming roles are among the most impacted</span>
          <span class="news-value-point">💡 英国最大的招聘公司Reed表示，在其网站上发布的毕业生职位数量大幅下降</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/30/technology/ai-elon-musk-spacex-anthropic-openai.html" target="_blank" rel="noopener" data-cat="keji" data-summary="马斯克先生的SpaceX公司的工程师秘密使用Anthropic的人工智能模型来训练其Grok聊天机器人。Anthropic发现了这一点，并切断了访问权限。" data-title="How Elon Musk Copied Anthropic’s A.I. and Got Caught" data-date="12-31 02:35" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-31 02:35</span>
          <span class="news-item-title">埃隆·马斯克是如何抄袭Anthropic的人工智能并被抓包的</span>
          <span class="news-item-title-en">How Elon Musk Copied Anthropic’s A.I. and Got Caught</span>
          <span class="news-value-point">💡 马斯克先生的SpaceX公司的工程师秘密使用Anthropic的人工智能模型来训练其Grok聊天机器人</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/gpus/early-moore-threads-s180-rt-performance-falls-short-of-its-paper-potential-new-chinese-flagship-card-trades-blows-with-the-rtx-5060-in-ray-traced-3dmark-speed-way-test" target="_blank" rel="noopener" data-cat="keji" data-summary="摩尔线程全新的 S180 GPU 在纸面上与 RTX 5080 旗鼓相当，但来自光线追踪 3DMark Speed Way 基准测试的早期性能结果表明，其 RT 性能更接近入门级 RTX 5060。" data-title="Early Moore Threads S180 RT performance falls short of its paper potential — new Chinese flagship card trades blows with the RTX 5060 in ray-traced 3DMark Speed Way test" data-date="12-31 02:15" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-31 02:15</span>
          <span class="news-item-title">早期摩尔线程S180 RT的性能未达到其理论潜力——这款中国新旗舰显卡在3DMark Speed Way光线追踪测试中与RTX 5060不相上下</span>
          <span class="news-item-title-en">Early Moore Threads S180 RT performance falls short of its paper potential — new Chinese flagship card trades blows with the RTX 5060 in ray-traced 3DMark Speed Way test</span>
          <span class="news-value-point">💡 摩尔线程全新的 S180 GPU 在纸面上与 RTX 5080 旗鼓相当，但来自光线追踪 3DMark Speed Way 基准测试的早期性能结…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/policy/chinese-chip-smuggler-builds-legitimate-data-center-business-while-selling-usd400-million-worth-of-banned-b200-chips-increasingly-common-scheme-gives-front-companies-financing-and-political-backing-to-buy-substantial-quantity-of-ai-chips" target="_blank" rel="noopener" data-cat="keji" data-summary="芯片走私与合法业务的交织凸显了美国出口管制所面临的复杂性。" data-title="Chinese chip smuggler builds legitimate data center business while selling $400 million worth of banned Nvidia chips" data-date="12-31 01:45" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-31 01:45</span>
          <span class="news-item-title">中国芯片走私者在经营合法的数据中心业务的同时，出售价值4亿美元的被禁Nvidia芯片</span>
          <span class="news-item-title-en">Chinese chip smuggler builds legitimate data center business while selling $400 million worth of banned Nvidia chips</span>
          <span class="news-value-point">💡 芯片走私与合法业务的交织凸显了美国出口管制所面临的复杂性</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/30/us/politics/china-spying-wilmerhale-lawyer.html" target="_blank" rel="noopener" data-cat="keji" data-summary="这名女子能够进入美国驻北京大使馆，这让她得以发展美国人脉并试图收集机密，直到当局发现为止。2024年，她所在的律师事务所威尔默·黑利律师事务所（WilmerHale）将她解雇。" data-title="Chinese Intelligence Used WilmerHale Lawyer to Target U.S. Diplomats With Sex" data-date="12-31 01:40" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-31 01:40</span>
          <span class="news-item-title">中国情报部门利用威尔默律师事务所的律师通过性关系来针对美国外交官</span>
          <span class="news-item-title-en">Chinese Intelligence Used WilmerHale Lawyer to Target U.S. Diplomats With Sex</span>
          <span class="news-value-point">💡 这名女子能够进入美国驻北京大使馆，这让她得以发展美国人脉并试图收集机密，直到当局发现为止</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/050/061.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 30 日消息，据《纽约时报》报道，马斯克旗下 SpaceX 工程师秘密利用 Anthropic 的人工智能模型训练自家 Grok 聊天机器人，被 Anthropic 发现后，相关访问权限遭到切断，涉及数百名参与数据标注和模型训练的员工。Anthropic 发现后向 SpaceX 管理层提出交涉，SpaceX 随后关闭相关员工的模型访问权限，并叫停利用 Anthropic 模型训练 Grok 的项目。十余名 SpaceX 现任、前员工受访时称，一年多以来，SpaceX 一直借助 Anthropic 的模型优化 Grok，每次被 Anthropic 封禁后都会寻找新的规避办法。IT之家从报道获悉，SpaceX 曾计划收集 100 万个 Anthropic 模型完成编程任务的逐" data-title="马斯克被曝利用 Anthropic 模型训练 Grok 遭封禁，SpaceX 相关员工被永久切断访问权限" data-date="12-30 23:58" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-30 23:58</span>
          <span class="news-item-title">马斯克被曝利用 Anthropic 模型训练 Grok 遭封禁，SpaceX 相关员工被永久切断访问权限</span>
          <span class="news-value-point">💡 IT之家 12 月 30 日消息，据《纽约时报》报道，马斯克旗下 SpaceX 工程师秘密利用 Anthropic 的人工智能模型训练自家 Gr…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/050/060.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 30 日消息，Wccftech 今日报道，索尼 PlayStation 6（PS6）芯片研发可能已经进入较为成熟的阶段。AnandTech 论坛用户 SixPie 今日在 AMD 即将推出的 Alpha Trion（RDNA 5）Windows 驱动中，发现了疑似与索尼下一代游戏主机有关的芯片代号，其中 ATLite1 已标记为 B0 修订版本。驱动中出现的相关条目包括 ATLite1 B0 和 ATLite3。由于 AMD 此前曾使用 Lite 后缀命名游戏主机 GPU，例如 PS5 的 GPU 代号为 Navi10Lite，因此他推测这两款芯片将与索尼下一代游戏硬件有关。其中，两种不同配置可能分别对应传闻中的 PS6 家用主机 Orion，以及 PS6 掌机 Cani" data-title="索尼 PS6 芯片疑遭曝光，AMD RDNA 5 驱动显示“ATLite1”已达 B0 修订" data-date="12-30 23:57" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-30 23:57</span>
          <span class="news-item-title">索尼 PS6 芯片疑遭曝光，AMD RDNA 5 驱动显示“ATLite1”已达 B0 修订</span>
          <span class="news-value-point">💡 IT之家 12 月 30 日消息，Wccftech 今日报道，索尼 PlayStation 6（PS6）芯片研发可能已经进入较为成熟的阶段</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/video-games/handheld-gaming/handheld-enthusiast-taps-the-npu-for-frame-generation-on-the-rog-xbox-ally-x-ally-framegen-reduces-fps-losses-and-input-lag-compared-to-gpu-based-frame-generation-on-ryzen-ai-z2-extreme" target="_blank" rel="noopener" data-cat="keji" data-summary="一位发烧友希望在不提高 ROG Xbox Ally X 功耗的情况下获得更高的帧率，因此他让未充分利用的 NPU 来处理帧生成。" data-title="Handheld enthusiast taps the NPU for frame generation on the ROG Xbox Ally X — Ally FrameGen reduces FPS losses and input lag compared to GPU-based frame generation on Ryzen AI Z2 Extreme" data-date="12-30 23:45" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-30 23:45</span>
          <span class="news-item-title">手持设备爱好者在 ROG Xbox Ally X 上使用 NPU 进行帧生成——与基于 Ryzen AI Z2 Extreme 的 GPU 帧生成相比，Ally FrameGen 可减少帧率损失和输入延迟</span>
          <span class="news-item-title-en">Handheld enthusiast taps the NPU for frame generation on the ROG Xbox Ally X — Ally FrameGen reduces FPS losses and input lag compared to GPU-based frame generation on Ryzen AI Z2 Extreme</span>
          <span class="news-value-point">💡 一位发烧友希望在不提高 ROG Xbox Ally X 功耗的情况下获得更高的帧率，因此他让未充分利用的 NPU 来处理帧生成</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/050/058.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 30 日消息，X 用户 @ayro0x 昨日发帖称，OpenAI 最新 GPT-6.3 Astra 模型仅用 3 分钟 51 秒就找到了 MH370。相比之下，人类耗时 12 年，花费约 2 亿美元（IT之家注：现汇率约合 13.36 亿元人民币），扫描超过 12 万平方公里海域，仍未找到飞机主体残骸。这一消息很快在各大平台传播开来，仅 X 平台原文目前浏览量就已经超过 56 万次。但实际上，目前没有任何证据证明 AI 找到了飞机残骸。或者说，目前能找到的 GPT-6.3 Astra 关于 MH370 的唯一公开成果，是六天前发布的一次明确标注为“模拟”的声呐扫描。此次传播的内容属于是混合了真实的 AI 模型、真实的深海搜寻行动和模拟声呐演示结果的一条假新闻，但模拟结果与" data-title="AI 用 4 分钟破解马航 MH370 坠毁之谜？真相令人失望，模拟扫描被包装成真实发现" data-date="12-30 23:39" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-30 23:39</span>
          <span class="news-item-title">AI 用 4 分钟破解马航 MH370 坠毁之谜？真相令人失望，模拟扫描被包装成真实发现</span>
          <span class="news-value-point">💡 IT之家 12 月 30 日消息，X 用户 @ayro0x 昨日发帖称，OpenAI 最新 GPT-6.3 Astra 模型仅用 3 分钟 51…</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/30/how-to-turn-off-ai-in-your-google-docs/" target="_blank" rel="noopener" data-cat="keji" data-summary="以下是让那些烦人的“使用Gemini撰写”弹出窗口消失的方法。" data-title="How to get the AI pop-ups in your Google Docs to go away" data-date="12-30 23:27" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-30 23:27</span>
          <span class="news-item-title">如何让 Google 文档中的 AI 弹出窗口消失</span>
          <span class="news-item-title-en">How to get the AI pop-ups in your Google Docs to go away</span>
          <span class="news-value-point">💡 以下是让那些烦人的“使用Gemini撰写”弹出窗口消失的方法</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-researcher-claims-to-have-completely-solved-the-kv-cache-problem-with-10x-savings-lastkvs-memory-cut-is-conditionally-valid-but-the-post-follows-a-trend-of-hype" target="_blank" rel="noopener" data-cat="keji" data-summary="LastKV 通过让各层共享一个副本，将测试模型的 KV 缓存从 36 GiB 降至 3.75 GiB（12.8 万个 token）。" data-title="AI researcher claims to have ‘completely solved’ the KV cache problem with 10x savings" data-date="12-30 23:08" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-30 23:08</span>
          <span class="news-item-title">人工智能研究人员声称已“彻底解决”KV缓存问题，并实现了10倍的节省</span>
          <span class="news-item-title-en">AI researcher claims to have ‘completely solved’ the KV cache problem with 10x savings</span>
          <span class="news-value-point">💡 LastKV 通过让各层共享一个副本，将测试模型的 KV 缓存从 36 GiB 降至 3.75 GiB（12.8 万个 token）</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/tech/1063534/google-gemini-hydrogen-carbon-ai-code-theft-fbi" target="_blank" rel="noopener" data-cat="keji" data-summary="据报道，美国联邦调查局（FBI）正在调查针对谷歌的网络攻击，该攻击使黑客能够窃取两款近期发布的Gemini AI模型的代码。《金融时报》援引“一位知情人士”的话报道称，谷歌正在与……合作。" data-title="Google’s Gemini AI code breach is being investigated by the FBI" data-date="12-30 22:28" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-30 22:28</span>
          <span class="news-item-title">美国联邦调查局正在调查谷歌Gemini人工智能代码泄露事件</span>
          <span class="news-item-title-en">Google’s Gemini AI code breach is being investigated by the FBI</span>
          <span class="news-value-point">💡 据报道，美国联邦调查局（FBI）正在调查针对谷歌的网络攻击，该攻击使黑客能够窃取两款近期发布的Gemini AI模型的代码</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/ai-artificial-intelligence/1063028/nvidia-neocloud-coreweave-financing" target="_blank" rel="noopener" data-cat="keji" data-summary="新云公司（Neoclouds）是购买英伟达芯片并将计算能力租赁给开发和运行人工智能模型的公司的企业，它们正准备迎接动荡的2027年。该行业是在英伟达的大力支持下建立起来的。这家芯片制造商已投资于Neocloud。" data-title="Nvidia funded an explosion of AI companies — now it might leave them hanging" data-date="12-30 21:00" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-30 21:00</span>
          <span class="news-item-title">英伟达资助了众多人工智能公司的蓬勃发展——如今，它可能会让这些公司陷入困境</span>
          <span class="news-item-title-en">Nvidia funded an explosion of AI companies — now it might leave them hanging</span>
          <span class="news-value-point">💡 新云公司（Neoclouds）是购买英伟达芯片并将计算能力租赁给开发和运行人工智能模型的公司的企业，它们正准备迎接动荡的2027年</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/ai-artificial-intelligence/1061417/ai-security-hugging-face-openai-anthropic" target="_blank" rel="noopener" data-cat="keji" data-summary="2026年是“纤维增肌”的元年，罗伯特·帕丁森无处不在，尼克斯队也取得了历史性的总冠军。毫无疑问，这一年也是人工智能安全灾难频发的一年，同时也是人们试图阻止这些灾难的一年。从4月开始，人工智能网络安全问题频发。" data-title="The year AI hacked it all" data-date="12-30 20:00" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-30 20:00</span>
          <span class="news-item-title">人工智能全面入侵的一年</span>
          <span class="news-item-title-en">The year AI hacked it all</span>
          <span class="news-value-point">💡 2026年是“纤维增肌”的元年，罗伯特·帕丁森无处不在，尼克斯队也取得了历史性的总冠军</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/520127.html" target="_blank" rel="noopener" data-cat="keji" data-summary="10余款新品齐发，开发者突破100万" data-title="国产GPU高光时刻：这片晶圆，纯国产的！" data-date="12-30 19:51" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-30 19:51</span>
          <span class="news-item-title">国产GPU高光时刻：这片晶圆，纯国产的！</span>
          <span class="news-value-point">💡 10余款新品齐发，开发者突破100万</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.skysports.com/football/aston-villa-vs-liverpool/live/559614" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Aston Villa vs Liverpool team news as Barcola and Wirtz start LIVE!" data-title="Aston Villa vs Liverpool team news as Barcola and Wirtz start LIVE!" data-date="12-31 02:45" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-31 02:45</span>
          <span class="news-item-title">阿斯顿维拉对阵利物浦的球队消息：巴尔科拉和维尔茨首发，敬请关注直播！</span>
          <span class="news-item-title-en">Aston Villa vs Liverpool team news as Barcola and Wirtz start LIVE!</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/newcastle-united-vs-nottingham-forest/live/559622" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Barnes gives Newcastle early lead against Forest LIVE!" data-title="Barnes gives Newcastle early lead against Forest LIVE!" data-date="12-31 02:16" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-31 02:16</span>
          <span class="news-item-title">巴恩斯帮助纽卡斯尔在对阵诺丁汉森林的比赛中早早取得领先！</span>
          <span class="news-item-title-en">Barnes gives Newcastle early lead against Forest LIVE!</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/manchester-united-vs-sunderland/live/559621" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Rashford stuns Sunderland to give Man Utd early lead LIVE!" data-title="Rashford stuns Sunderland to give Man Utd early lead LIVE!" data-date="12-31 02:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-31 02:00</span>
          <span class="news-item-title">拉什福德让桑德兰措手不及，为曼联早早取得领先！直播中！</span>
          <span class="news-item-title-en">Rashford stuns Sunderland to give Man Utd early lead LIVE!</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/coventry-city-vs-brentford/live/559615" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Brentford ahead inside five minutes at Coventry LIVE!" data-title="Brentford ahead inside five minutes at Coventry LIVE!" data-date="12-31 02:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-31 02:00</span>
          <span class="news-item-title">布伦特福德在对阵考文垂的比赛中开场五分钟就取得领先！</span>
          <span class="news-item-title-en">Brentford ahead inside five minutes at Coventry LIVE!</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/ipswich-town-vs-chelsea/live/559620" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Teenage striker starts for Chelsea with Joao Pedro on bench vs Ipswich LIVE!" data-title="Teenage striker starts for Chelsea with Joao Pedro on bench vs Ipswich LIVE!" data-date="12-31 02:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-31 02:00</span>
          <span class="news-item-title">对阵伊普斯维奇的比赛中，切尔西派出少年前锋首发，若昂·佩德罗坐在替补席上，正在直播！</span>
          <span class="news-item-title-en">Teenage striker starts for Chelsea with Joao Pedro on bench vs Ipswich LIVE!</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/crystal-palace-vs-bournemouth/live/559616" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Henderson denies Rayan early on in Palace vs Bournemouth LIVE!" data-title="Henderson denies Rayan early on in Palace vs Bournemouth LIVE!" data-date="12-31 01:59" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-31 01:59</span>
          <span class="news-item-title">在水晶宫对阵伯恩茅斯的直播中，亨德森早早扑出了拉扬的射门！</span>
          <span class="news-item-title-en">Henderson denies Rayan early on in Palace vs Bournemouth LIVE!</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/fulham-vs-arsenal/live/559618" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Fulham take early lead against Arsenal LIVE!" data-title="Fulham take early lead against Arsenal LIVE!" data-date="12-31 01:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-31 01:30</span>
          <span class="news-item-title">富勒姆在对阵阿森纳的比赛中早早取得领先！</span>
          <span class="news-item-title-en">Fulham take early lead against Arsenal LIVE!</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13628262/aaron-ramsey-appointed-bristol-city-head-coach-former-cardiff-city-captain-joins-robins-from-oxford-united" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="牛津联队老板兼威尔士前队长阿隆·拉姆塞（Aaron Ramsey）被任命为布里斯托尔城队的新任主教练，双方签约三年半。" data-title="Bristol City appoint Ramsey as head coach" data-date="12-31 01:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-31 01:00</span>
          <span class="news-item-title">布里斯托尔城任命拉姆塞为主教练</span>
          <span class="news-item-title-en">Bristol City appoint Ramsey as head coach</span>
          <span class="news-value-point">💡 牛津联队老板兼威尔士前队长阿隆·拉姆塞（Aaron Ramsey）被任命为布里斯托尔城队的新任主教练，双方签约三年半</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025492/man-utd-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Man Utd latest: Poch can&#39;t risk Rashford exit without replacement, says Neville" data-title="Man Utd latest: Poch can&#39;t risk Rashford exit without replacement, says Neville" data-date="12-31 00:01" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-31 00:01</span>
          <span class="news-item-title">曼联最新消息：内维尔表示，如果没有替补球员，波切蒂诺不能冒拉什福德离队的风险</span>
          <span class="news-item-title-en">Man Utd latest: Poch can't risk Rashford exit without replacement, says Neville</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-30/10757551.shtml" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="新疆喀什的绿茵场上，一个足球转动少年的梦想。2014年，习近平总书记来到疏附县托克扎克镇中心小学，听孩子们朗读课文，在操场上同师生合影。如今，当年的土操场变成了标准足球场，旧平房翻建为新教学楼；课间，孩子们在绿茵场上奔跑传球，欢呼阵阵。体育运动强健体魄，也教会少年协作与担当。这群像石榴籽一样紧紧抱在一起的新时代少年，正以同心同向的姿态，奔向德智体美劳全面发展的广阔天地。" data-title="少年志｜我们的足球梦" data-date="12-30 22:30" data-source="中国新闻网">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-30 22:30</span>
          <span class="news-item-title">少年志｜我们的足球梦</span>
          <span class="news-value-point">💡 新疆喀什的绿茵场上，一个足球转动少年的梦想</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13548674/hull-city-transfers-latest-news-rumours-and-gossip-live-updates-goals-and-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Hull latest: Jakirovic hoping returning trio can boost Tigers" data-title="Hull latest: Jakirovic hoping returning trio can boost Tigers" data-date="12-30 21:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-30 21:00</span>
          <span class="news-item-title">赫尔城最新消息：雅基罗维奇希望回归的三人组能为老虎队注入活力</span>
          <span class="news-item-title-en">Hull latest: Jakirovic hoping returning trio can boost Tigers</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cr1eenwx0y47o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="据报道，道格·弗里德曼（Dougie Freedman）与重返英超联赛的传闻有关，他已卸任沙特球队德拉伊耶（Diriyah）的职务。" data-title="Freedman leaves role amid Premier League return links" data-date="12-30 19:47" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-30 19:47</span>
          <span class="news-item-title">弗里德曼在与英超回归传闻之际离职</span>
          <span class="news-item-title-en">Freedman leaves role amid Premier League return links</span>
          <span class="news-value-point">💡 据报道，道格·弗里德曼（Dougie Freedman）与重返英超联赛的传闻有关，他已卸任沙特球队德拉伊耶（Diriyah）的职务</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cm3vvw70lek6o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="首席足球撰稿人菲尔·麦克纳尔蒂表示，除非托特纳姆热刺在 1 月份签下一名有实力的前锋，否则在罗伯托·德泽尔比的带领下，球队的明显进步就有可能停滞不前。" data-title="Spurs on the up but De Zerbi must fix obvious striker flaw" data-date="12-30 07:23" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-30 07:23</span>
          <span class="news-item-title">热刺势头正盛，但德泽尔比必须解决前锋的明显缺陷</span>
          <span class="news-item-title-en">Spurs on the up but De Zerbi must fix obvious striker flaw</span>
          <span class="news-value-point">💡 首席足球撰稿人菲尔·麦克纳尔蒂表示，除非托特纳姆热刺在 1 月份签下一名有实力的前锋，否则在罗伯托·德泽尔比的带领下，球队的明显进步就有可能停滞…</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cqrkkn8jzlgpo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="利兹联队目前在英超联赛中排名第四，这是他们自 2002 年以来在这个赛季阶段取得的最佳排名。" data-title="Leeds fans dreaming of Europe after hammering Hull to reach top four" data-date="12-30 07:12" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-30 07:12</span>
          <span class="news-item-title">利兹联队大胜赫尔城队，跻身前四，球迷憧憬征战欧洲赛场</span>
          <span class="news-item-title-en">Leeds fans dreaming of Europe after hammering Hull to reach top four</span>
          <span class="news-value-point">💡 利兹联队目前在英超联赛中排名第四，这是他们自 2002 年以来在这个赛季阶段取得的最佳排名</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cm3vvwn7z75wo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="阿森纳主教练米克尔·阿尔特塔表示，小将马克斯·多曼是一位“特殊的天才”，阿森纳“需要利用”他来争取卫冕英超冠军。" data-title="Arsenal must use &#39;special talent&#39; Dowman" data-date="12-30 06:31" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-30 06:31</span>
          <span class="news-item-title">阿森纳必须启用“特殊天才”多曼</span>
          <span class="news-item-title-en">Arsenal must use 'special talent' Dowman</span>
          <span class="news-value-point">💡 阿森纳主教练米克尔·阿尔特塔表示，小将马克斯·多曼是一位“特殊的天才”，阿森纳“需要利用”他来争取卫冕英超冠军</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.skysports.com/darts/live-blog/12040/13628306/world-darts-championship-latest-scores-highlights-with-martin-schindler-daryl-gurney-and-gary-anderson-in-action-at-alexandra-palace" target="_blank" rel="noopener" data-cat="zonghe" data-summary="World Darts Championship: Bunting leads Smith with Humphries to come LIVE!" data-title="World Darts Championship: Bunting leads Smith with Humphries to come LIVE!" data-date="12-31 02:40" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-31 02:40</span>
          <span class="news-item-title">世界飞镖锦标赛：邦廷领先史密斯，汉弗莱斯即将登场！</span>
          <span class="news-item-title-en">World Darts Championship: Bunting leads Smith with Humphries to come LIVE!</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/30/weather/southern-califonia-rain-atmospheric-river-la.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="一些城市因暴雨和暴雪的严峻预警而取消了除夕庆祝活动。" data-title="California Storm Threatens Heavy Rain and Significant Flooding Through New Year’s Day" data-date="12-31 01:37" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-31 01:37</span>
          <span class="news-item-title">加利福尼亚州风暴将带来大雨和严重洪涝，一直持续到元旦</span>
          <span class="news-item-title-en">California Storm Threatens Heavy Rain and Significant Flooding Through New Year’s Day</span>
          <span class="news-value-point">💡 一些城市因暴雨和暴雪的严峻预警而取消了除夕庆祝活动</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/30/us/politics/supreme-court-public-appearances.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="《纽约时报》的一项分析发现，这九位大法官的公开露面经过精心安排，通常仅限于志同道合的人群，有时甚至不予事先宣布。" data-title="Supreme Court Justices Often Shielded From Increasingly Skeptical Public" data-date="12-31 01:27" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-31 01:27</span>
          <span class="news-item-title">最高法院大法官往往免受日益怀疑的公众的质疑</span>
          <span class="news-item-title-en">Supreme Court Justices Often Shielded From Increasingly Skeptical Public</span>
          <span class="news-value-point">💡 《纽约时报》的一项分析发现，这九位大法官的公开露面经过精心安排，通常仅限于志同道合的人群，有时甚至不予事先宣布</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/30/style/2027-trend-predictions.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="明年我们会吃什么、穿什么，以及会担心什么。" data-title="12 Trend Predictions for Life in 2027" data-date="12-31 00:46" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-31 00:46</span>
          <span class="news-item-title">2027年生活的12大趋势预测</span>
          <span class="news-item-title-en">12 Trend Predictions for Life in 2027</span>
          <span class="news-value-point">💡 明年我们会吃什么、穿什么，以及会担心什么</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/darts/news/12040/13628595/world-darts-championship-gary-anderson-sweeps-to-victory-against-daryl-gurney-as-andrew-gilding-and-alan-soutar-win-thrillers" target="_blank" rel="noopener" data-cat="zonghe" data-summary="周三，加里·安德森以4-0的绝对优势战胜达里尔·格尼，强势挺进第11次PDC世界飞镖锦标赛四分之一决赛。" data-title="Anderson produces another vintage performance to reach last eight at Worlds" data-date="12-31 00:45" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-31 00:45</span>
          <span class="news-item-title">安德森再次上演巅峰表现，挺进世锦赛八强</span>
          <span class="news-item-title-en">Anderson produces another vintage performance to reach last eight at Worlds</span>
          <span class="news-value-point">💡 周三，加里·安德森以4-0的绝对优势战胜达里尔·格尼，强势挺进第11次PDC世界飞镖锦标赛四分之一决赛</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-31/10757622.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="2026年12月30日是香港艺人梅艳芳逝世23周年，挚友刘培基及香港组合“草蜢”成员先后在社交平台发文，以旧照、影片寄托哀思。" data-title="梅艳芳骨灰尚未找回，挚友与徒弟最新发文" data-date="12-31 00:42" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-31 00:42</span>
          <span class="news-item-title">梅艳芳骨灰尚未找回，挚友与徒弟最新发文</span>
          <span class="news-value-point">💡 2026年12月30日是香港艺人梅艳芳逝世23周年，挚友刘培基及香港组合“草蜢”成员先后在社交平台发文，以旧照、影片寄托哀思</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/watch/video/13628664/world-darts-championship-gary-anderson-vs-daryl-gurney-highlights" target="_blank" rel="noopener" data-cat="zonghe" data-summary="加里·安德森与达里尔·格尼在世界飞镖锦标赛第四轮比赛的精彩瞬间。" data-title="Anderson thrashes Gurney to reach quarter" data-date="12-31 00:42" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-31 00:42</span>
          <span class="news-item-title">安德森横扫格尼，晋级八强</span>
          <span class="news-item-title-en">Anderson thrashes Gurney to reach quarter</span>
          <span class="news-value-point">💡 加里·安德森与达里尔·格尼在世界飞镖锦标赛第四轮比赛的精彩瞬间</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/monitors/gaming-monitors/get-usd220-off-this-32-inch-samsung-4-5-star-4k-qd-oled-gaming-monitor-240-hz-odyssey-oled-g8-g80sh-drops-to-usd679-at-woot" target="_blank" rel="noopener" data-cat="zonghe" data-summary="就在上个月，当这款显示器的售价为 900 美元时，我们的显示器专家称其为“我评测过的最佳 HDR OLED 显示器之一”，并认为它“物有所值”。" data-title="Get $220 off this 32-inch Samsung 4.5-star 4K QD-OLED gaming monitor  — 240 Hz Odyssey OLED G8 G80SH drops to $679 at Woot" data-date="12-31 00:39" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-31 00:39</span>
          <span class="news-item-title">这款 32 英寸三星 4.5 星 4K QD-OLED 游戏显示器可享 220 美元优惠 — 240Hz Odyssey OLED G8 G80SH 在 Woot 降至 679 美元</span>
          <span class="news-item-title-en">Get $220 off this 32-inch Samsung 4.5-star 4K QD-OLED gaming monitor  — 240 Hz Odyssey OLED G8 G80SH drops to $679 at Woot</span>
          <span class="news-value-point">💡 就在上个月，当这款显示器的售价为 900 美元时，我们的显示器专家称其为“我评测过的最佳 HDR OLED 显示器之一”，并认为它“物有所值”</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/050/062.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 31 日消息，Epic 今日送出的是类魂冒险游戏《蟹蟹寻宝奇遇》（Another Crab&#39;s Treasure），支持中文。一旦领取永久入库，限时 24 小时。下一款免费游戏将于 1 月 1 日公布。领取链接：《蟹蟹寻宝奇遇》IT之家附《蟹蟹寻宝奇遇》游戏简介：一款在摇摇欲坠的世界里的类魂冒险游戏。你作为寄居蟹克里尔，需要将周围的垃圾用作外壳，以抵御比你大很多倍的敌人的攻击。踏上史诗般的寻宝之旅，去买回被收回了的贝壳，并发现被污染的海洋背后的黑暗秘密。垃圾还是宝藏？在这个海底社会，垃圾不仅是一种生活方式，更是一种宝贵的资源，从时尚到武器，它能被用于各种用途。但随着垃圾的出现，一种被称为“污泥”的神秘感染也随之而来，这可能会给整个海洋带来厄运。向自然学习当克里尔探索海洋时" data-title="Epic 喜加一：类魂冒险游戏《蟹蟹寻宝奇遇》免费领，限时 24 小时" data-date="12-31 00:05" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-31 00:05</span>
          <span class="news-item-title">Epic 喜加一：类魂冒险游戏《蟹蟹寻宝奇遇》免费领，限时 24 小时</span>
          <span class="news-value-point">💡 IT之家 12 月 31 日消息，Epic 今日送出的是类魂冒险游戏《蟹蟹寻宝奇遇》（Another Crab's Treasure），支持中文</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-31/10757620.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="年终岁末，当你打开常用的外卖、音乐或出行App，一份为你专属生成的“个人年度报告”很可能已经悄然上线，它记录着你过去一年的消费习惯、音乐品味和足迹地图，也有越来越多的人选择把它晒在社交平台，当作过去一年的数字总结。" data-title="App生成个人年度报告会否泄露隐私？背后是怎样的互动策略？" data-date="12-31 00:02" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-31 00:02</span>
          <span class="news-item-title">App生成个人年度报告会否泄露隐私？背后是怎样的互动策略？</span>
          <span class="news-value-point">💡 年终岁末，当你打开常用的外卖、音乐或出行App，一份为你专属生成的“个人年度报告”很可能已经悄然上线，它记录着你过去一年的消费习惯、音乐品味和足…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-31/10757619.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="记者从交通运输部了解到，元旦假期七座及以下小型客车通行正常收取通行费，三个短时出行高峰要注意。" data-title="元旦高速不免费 三个短时出行高峰要注意→" data-date="12-31 00:02" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-31 00:02</span>
          <span class="news-item-title">元旦高速不免费 三个短时出行高峰要注意→</span>
          <span class="news-value-point">💡 记者从交通运输部了解到，元旦假期七座及以下小型客车通行正常收取通行费，三个短时出行高峰要注意</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/peripherals/docking-stations-hubs/wavlink-wl-utd62m-15-port-thunderbolt-5-dock-review" target="_blank" rel="noopener" data-cat="zonghe" data-summary="WL-UTD62M 是 Wavlink 推出的坚固型 Thunderbolt 5 扩展坞，提供丰富的端口和稳定的性能。" data-title="Wavlink WL-UTD62M 15-port Thunderbolt 5 dock review: Delivering an internal M.2 SSD slot and support for up to four 4K monitors" data-date="12-31 00:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-31 00:00</span>
          <span class="news-item-title">Wavlink WL-UTD62M 15端口Thunderbolt 5扩展坞评测：提供一个内置M.2固态硬盘插槽，并支持多达四台4K显示器</span>
          <span class="news-item-title-en">Wavlink WL-UTD62M 15-port Thunderbolt 5 dock review: Delivering an internal M.2 SSD slot and support for up to four 4K monitors</span>
          <span class="news-value-point">💡 WL-UTD62M 是 Wavlink 推出的坚固型 Thunderbolt 5 扩展坞，提供丰富的端口和稳定的性能</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/050/057.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 30 日消息，华为官方今日宣布，Mate XT 非凡大师初代三折叠手机开启鸿蒙 HarmonyOS 7.0.0.130 SP6 版本升级。据介绍，新版本桌面新增 AI 快捷栏，同时带来了智感畅行模式、待机屏保、三分屏窗口等功能。▲ IT之家开箱：华为 Mate XT 非凡大师图赏IT之家附华为 Mate XT 非凡大师本次更新内容如下：亮点功能桌面1. 桌面新增 AI 快捷栏，按住 AI 圆环可直接说话，点击可探索更多 AI 服务 (设置&gt; 桌面和个性化 &gt; 桌面设置 &gt; AI 快捷栏)2. 新增待机屏保功能，可自定义切换数字时钟、萌宠时钟、沉浸卡片、氛围播控；数字时钟支持自定义字体颜色和样式，萌宠时钟支持点击或隔空手势互动；氛围播控支持舞台灯光效果，营造沉浸式光影氛围3" data-title="华为 Mate XT 非凡大师三折叠手机获 HarmonyOS 7.0.0.130 升级，新增三分屏窗口等功能" data-date="12-30 23:36" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-30 23:36</span>
          <span class="news-item-title">华为 Mate XT 非凡大师三折叠手机获 HarmonyOS 7.0.0.130 升级，新增三分屏窗口等功能</span>
          <span class="news-value-point">💡 IT之家 12 月 30 日消息，华为官方今日宣布，Mate XT 非凡大师初代三折叠手机开启鸿蒙 HarmonyOS 7.0.0.130 SP…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/050/056.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 30 日消息，《矩阵：零日危机》运营团队今日宣布，由于业务调整，腾讯将于 2027 年 3 月 2 日 11 点正式停止《矩阵：零日危机》在中国大陆地区的运营。《矩阵：零日危机》是一款融合了虚拟多元世界题材的合作射击 PVE 端游，研发方为无端科技旗下的 PewPew Games 工作室，由腾讯负责发行，于 2025 年 7 月 30 日正式上线。IT之家附停运具体事项安排如下：2026 年 12 月 30 日 11 点，停止游戏充值和新用户注册；2027 年 3 月 2 日 11 点，正式停止游戏运营，关闭游戏服务器，用户无法登陆游戏，同时关闭游戏官网；2027 年 3 月 2 日 11 点，论坛、专属客服关闭。官方称准备了补偿活动，该补偿活动所涉及的礼包 / 点券 /" data-title="腾讯宣布游戏《矩阵：零日危机》2027 年 3 月 2 日在中国大陆停运" data-date="12-30 23:24" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-30 23:24</span>
          <span class="news-item-title">腾讯宣布游戏《矩阵：零日危机》2027 年 3 月 2 日在中国大陆停运</span>
          <span class="news-value-point">💡 IT之家 12 月 30 日消息，《矩阵：零日危机》运营团队今日宣布，由于业务调整，腾讯将于 2027 年 3 月 2 日 11 点正式停止《矩…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/tech/1063552/snapchat-child-safety-lawsuit-settlement" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Snapchat已同意对青少年实施每天90分钟的时长限制、夜间限制以及对其算法推送的新管控措施，这是其与美国各州达成的儿童安全和解协议的一部分。在周三的一份公告中，" data-title="Snapchat will add a 90-minute time limit for teens as part of child safety settlement" data-date="12-30 23:23" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-30 23:23</span>
          <span class="news-item-title">作为儿童安全协议的一部分，Snapchat将为青少年添加90分钟的时间限制</span>
          <span class="news-item-title-en">Snapchat will add a 90-minute time limit for teens as part of child safety settlement</span>
          <span class="news-value-point">💡 Snapchat已同意对青少年实施每天90分钟的时长限制、夜间限制以及对其算法推送的新管控措施，这是其与美国各州达成的儿童安全和解协议的一部分</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-31 03:46（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
