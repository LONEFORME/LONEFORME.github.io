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
      <span>2026-12-30 23:25 抓取更新</span>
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
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×20 · 天空体育×10</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.chinanews.com.cn/gj/2026/12-30/10757612.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="日本政府12月正式通过新版“安保三文件”，决定大幅提升防卫费，提出进一步强化所谓“对敌基地攻击能力”，并计划建造可垂直发射远程导弹的新型潜艇。日方以“安保”为幌子扩军备武，严重背离日方承诺的“专守防卫”原则。" data-title="日本有识之士：必须正视侵略历史 警惕重蹈战争覆辙" data-date="12-30 23:13" data-source="中国新闻网">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
        <span class="hero-featured-date">🕒 12-30 23:13</span>
      </div>
      <h2 class="hero-featured-title">日本有识之士：必须正视侵略历史 警惕重蹈战争覆辙</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-researcher-claims-to-have-completely-solved-the-kv-cache-problem-with-10x-savings-lastkvs-memory-cut-is-conditionally-valid-but-the-post-follows-a-trend-of-hype" target="_blank" rel="noopener" data-cat="keji" data-summary="LastKV 通过让各层共享一个副本，将测试模型的 KV 缓存从 36 GiB 降至 3.75 GiB（12.8 万个 token）。" data-title="AI researcher claims to have ‘completely solved’ the KV cache problem with 10x savings" data-date="12-30 23:08" data-source="Tom's Hardware">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
      </div>
      <p class="hero-sub-title">人工智能研究人员声称已“彻底解决”KV缓存问题，并实现了10倍的节省</p>
    </a>
    <a class="hero-sub-card" href="https://www.chinanews.com.cn/gn/2026/12-30/10757551.shtml" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="新疆喀什的绿茵场上，一个足球转动少年的梦想。2014年，习近平总书记来到疏附县托克扎克镇中心小学，听孩子们朗读课文，在操场上同师生合影。如今，当年的土操场变成了标准足球场，旧平房翻建为新教学楼；课间，孩子们在绿茵场上奔跑传球，欢呼阵阵。体育运动强健体魄，也教会少年协作与担当。这群像石榴籽一样紧紧抱在一起的新时代少年，正以同心同向的姿态，奔向德智体美劳全面发展的广阔天地。" data-title="少年志｜我们的足球梦" data-date="12-30 22:30" data-source="中国新闻网">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
      </div>
      <p class="hero-sub-title">少年志｜我们的足球梦</p>
    </a>
    <a class="hero-sub-card" href="https://www.theverge.com/tech/1063552/snapchat-child-safety-lawsuit-settlement" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Snapchat已同意对青少年实施每天90分钟的时长限制、夜间限制以及对其算法推送的新管控措施，这是其与美国各州达成的儿童安全和解协议的一部分。在周三的一份公告中，" data-title="Snapchat will add a 90-minute time limit for teens as part of child safety settlement" data-date="12-30 23:23" data-source="The Verge">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-theverge">🌐 The Verge</span>
      </div>
      <p class="hero-sub-title">作为儿童安全协议的一部分，Snapchat将为青少年添加90分钟的时间限制</p>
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
        <a class="news-item" href="https://www.nytimes.com/2026/12/30/world/europe/france-europe-le-pen-eu.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="法国极右翼总统候选人玛丽娜·勒庞（Marine Le Pen）的胜选将是对欧洲一体化理念迄今为止的最大考验之一。" data-title="How a Far-Right President in France Would Deliver a New Kind of Shock to Europe" data-date="12-30 20:31" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-30 20:31</span>
          <span class="news-item-title">法国的极右翼总统将如何给欧洲带来一种新的冲击</span>
          <span class="news-item-title-en">How a Far-Right President in France Would Deliver a New Kind of Shock to Europe</span>
          <span class="news-value-point">💡 法国极右翼总统候选人玛丽娜·勒庞（Marine Le Pen）的胜选将是对欧洲一体化理念迄今为止的最大考验之一</span>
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
        <a class="news-item" href="https://www.nytimes.com/2026/12/30/us/politics/adam-hamilton-senate-kansas-congress.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="这位堪萨斯州的民主党人和大型教会牧师当选为该保守派州的代表，他是为国会山带来新视角的新面孔之一。" data-title="After Senate Win, Adam Hamilton Prepares for Swearing-In and Says He Aims to Unite Americans" data-date="12-30 18:01" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-30 18:01</span>
          <span class="news-item-title">在参议院选举获胜后，亚当·汉密尔顿正准备宣誓就职，并表示他的目标是团结美国人民</span>
          <span class="news-item-title-en">After Senate Win, Adam Hamilton Prepares for Swearing-In and Says He Aims to Unite Americans</span>
          <span class="news-value-point">💡 这位堪萨斯州的民主党人和大型教会牧师当选为该保守派州的代表，他是为国会山带来新视角的新面孔之一</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-30/10757394.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月30日电 据英国广播公司(BBC)报道，当地时间12月29日，芬兰总统斯图布谈及俄军导弹误入芬兰领空一事时表示，俄总统普京就此事“向他致歉”，并称俄方作出这样的道歉“相当罕见”。" data-title="芬兰总统：普京就俄导弹误入芬兰领空道歉，“这很罕见”" data-date="12-30 17:01" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-30 17:01</span>
          <span class="news-item-title">芬兰总统：普京就俄导弹误入芬兰领空道歉，“这很罕见”</span>
          <span class="news-value-point">💡 中新网12月30日电 据英国广播公司(BBC)报道，当地时间12月29日，芬兰总统斯图布谈及俄军导弹误入芬兰领空一事时表示，俄总统普京就此事“向…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-30/10757319.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="年终岁末，全球多地的中餐馆生意兴隆。" data-title="欢迎来中餐馆丨多国食客：“中国菜是最棒的美食”" data-date="12-30 16:58" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-30 16:58</span>
          <span class="news-item-title">欢迎来中餐馆丨多国食客：“中国菜是最棒的美食”</span>
          <span class="news-value-point">💡 年终岁末，全球多地的中餐馆生意兴隆</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-researcher-claims-to-have-completely-solved-the-kv-cache-problem-with-10x-savings-lastkvs-memory-cut-is-conditionally-valid-but-the-post-follows-a-trend-of-hype" target="_blank" rel="noopener" data-cat="keji" data-summary="LastKV 通过让各层共享一个副本，将测试模型的 KV 缓存从 36 GiB 降至 3.75 GiB（12.8 万个 token）。" data-title="AI researcher claims to have ‘completely solved’ the KV cache problem with 10x savings" data-date="12-30 23:08" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-30 23:08</span>
          <span class="news-item-title">人工智能研究人员声称已“彻底解决”KV缓存问题，并实现了10倍的节省</span>
          <span class="news-item-title-en">AI researcher claims to have ‘completely solved’ the KV cache problem with 10x savings</span>
          <span class="news-value-point">💡 LastKV 通过让各层共享一个副本，将测试模型的 KV 缓存从 36 GiB 降至 3.75 GiB（12.8 万个 token）</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/050/050.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 30 日消息，字节 TRAE 昨日（29 日）宣布，TRAE Agent Team 现已支持本地运行。可直接访问本地文件与工具，支持连接多台设备，云端与本地按需协同。TRAE 此前上线了 Agent Team，支持用户根据具体工作场景创建多角色 AI 团队。在该协作模式下，用户保留目标设定与决策判断的职责，而团队助理则承担拆解任务并协调多个 Agent 共同执行的工作。无需将项目上传至 GitHub，Agent Team 就能直接读写本地代码、文档，使用本机已有的开发环境和工具。IT之家注：将 TRAE 更新至最新版本，切换到 Agent Team，点击右侧“电脑”Tab，即可查看已连接的本地设备。新创建的团队和已有团队均已支持本地运行。如果用户平时使用不止一台电脑，现在" data-title="字节 TRAE Agent Team 官宣支持本地运行：直接访问本地文件、工具，可连接多台电脑" data-date="12-30 22:41" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-30 22:41</span>
          <span class="news-item-title">字节 TRAE Agent Team 官宣支持本地运行：直接访问本地文件、工具，可连接多台电脑</span>
          <span class="news-value-point">💡 IT之家 12 月 30 日消息，字节 TRAE 昨日（29 日）宣布，TRAE Agent Team 现已支持本地运行</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/tech/1063534/google-gemini-hydrogen-carbon-ai-code-theft-fbi" target="_blank" rel="noopener" data-cat="keji" data-summary="据报道，美国联邦调查局（FBI）正在调查针对谷歌的网络攻击，该攻击使黑客能够窃取两款近期发布的Gemini AI模型的代码。《金融时报》援引“一位知情人士”的话报道称，谷歌正在与……合作。" data-title="Google’s Gemini AI code breach is being investigated by the FBI" data-date="12-30 22:28" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-30 22:28</span>
          <span class="news-item-title">美国联邦调查局正在调查谷歌Gemini人工智能代码泄露事件</span>
          <span class="news-item-title-en">Google’s Gemini AI code breach is being investigated by the FBI</span>
          <span class="news-value-point">💡 据报道，美国联邦调查局（FBI）正在调查针对谷歌的网络攻击，该攻击使黑客能够窃取两款近期发布的Gemini AI模型的代码</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/050/048.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 30 日消息，华为 nova 17 系列及全场景新品发布会已定档 2027 年 1 月 5 日 14:30 举行。华为官方昨日也公布了 nova 17 标准版的外观。IT之家注意到，目前 nova 17 标准版已现身华为官网，并公布了部分配置信息：颜色幻彩蓝幻彩粉幻夜黑幻彩白版本12GB+256GB12GB+512GB幻彩蓝幻彩粉幻夜黑幻彩白据IT之家此前报道，最新爆料显示，nova 17 超能版中端线搭载 10000mAh+ 巨容量电池，芯片是麒麟 8020；阔直板是天马 OLED (PXV 和星芒也是) 显示屏，搭载 7000mAh 电池 + 麒麟 9015s 芯片；标准版麒麟 9 系芯片 + 超 7000mAh 电池，采用方圆大矩阵 Deco 设计。根据 @数码闲聊" data-title="华为 nova 17 标准版手机现身官网：四色高清外观图公开，1 月 5 日发布" data-date="12-30 22:24" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-30 22:24</span>
          <span class="news-item-title">华为 nova 17 标准版手机现身官网：四色高清外观图公开，1 月 5 日发布</span>
          <span class="news-value-point">💡 IT之家 12 月 30 日消息，华为 nova 17 系列及全场景新品发布会已定档 2027 年 1 月 5 日 14:30 举行</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/050/046.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 30 日消息，据路透社 12 月 30 日报道，尽管埃隆・马斯克（Elon Musk）在 2026 年淡化了汽车业务、将重心转向自动驾驶汽车和人形机器人，但在欧洲市场复苏的推动下，特斯拉仍有望实现三年来首次年度交付量增长。Visible Alpha 汇集的华尔街分析师一致预期显示，这家电动汽车制造商预计将在本周六（2027 年 1 月 2 日）公布第四季度交付量增长数据。汽车业务仍贡献了特斯拉近四分之三的营收和约 70% 的毛利，为其 Robotaxi（无人驾驶出租车）、人形机器人以及储能业务的支出提供资金支撑。不过，投资者当前更关注的仍是特斯拉能否完善支撑其 Robotaxi 服务和完全自动驾驶（FSD）软件的自动驾驶技术，并随后扩大 Cybercab 的生产规模。特斯" data-title="欧洲市场复苏抵消中美下滑，特斯拉有望三年来首次实现年度交付量增长" data-date="12-30 22:14" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-30 22:14</span>
          <span class="news-item-title">欧洲市场复苏抵消中美下滑，特斯拉有望三年来首次实现年度交付量增长</span>
          <span class="news-value-point">💡 IT之家 12 月 30 日消息，据路透社 12 月 30 日报道，尽管埃隆・马斯克（Elon Musk）在 2026 年淡化了汽车业务、将重心…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/050/039.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 30 日消息，英伟达（NVIDIA）已逐步放弃消费级显卡的 SLI（可扩展链接接口）技术，但玩家没有放弃。根据 Madness! 今日分享的测试结果，他成功在 RTX 50 系列显卡上解锁了 SLI 功能，然后使用两张华硕 RTX 5090 显卡完成 3DMark 基准测试，并在 Time Spy Extreme 排行榜中取得第三名的成绩，一举打入 3DMark “名人堂”。该测试平台采用了两张经过水冷改造的华硕 RTX 5090 显卡，以及英特尔酷睿 i9-14900K 处理器，最终 3DMark Time Spy Extreme 总分达 40160 分（其中显卡得分为 55507 分，CPU 得分为 15647 分）。3DMark 页面已收录并验证这项成绩。这一尝试的" data-title="没有 NVLink 接口也能组 SLI？英伟达 RTX 5090 双卡跑分跻身 3DMark 前三" data-date="12-30 22:08" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-30 22:08</span>
          <span class="news-item-title">没有 NVLink 接口也能组 SLI？英伟达 RTX 5090 双卡跑分跻身 3DMark 前三</span>
          <span class="news-value-point">💡 IT之家 12 月 30 日消息，英伟达（NVIDIA）已逐步放弃消费级显卡的 SLI（可扩展链接接口）技术，但玩家没有放弃</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/dram/chinas-innosilicon-demos-shipping-dram-on-logic-chip-with-32-tb-s-of-bandwidth-matches-16-stacks-of-hbm4-mystery-client-and-application-kept-under-wraps" target="_blank" rel="noopener" data-cat="keji" data-summary="芯原将 DRAM 置于逻辑处理器之上，声称内存带宽可达 32 TB/s，但未披露客户或应用。" data-title="China&#39;s Innosilicon demos shipping DRAM-on-Logic chip with 32 TB/s of bandwidth, matches 16 stacks of HBM4 — mystery client and application kept under wraps" data-date="12-30 21:20" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-30 21:20</span>
          <span class="news-item-title">中国嘉楠科技展示了具有32 TB/s带宽的DRAM-on-Logic芯片，相当于16个HBM4堆栈——神秘客户和应用仍处于保密状态</span>
          <span class="news-item-title-en">China's Innosilicon demos shipping DRAM-on-Logic chip with 32 TB/s of bandwidth, matches 16 stacks of HBM4 — mystery client and application kept under wraps</span>
          <span class="news-value-point">💡 芯原将 DRAM 置于逻辑处理器之上，声称内存带宽可达 32 TB/s，但未披露客户或应用</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/gpus/free-tool-gives-nvidia-rtx-20-series-and-16-series-cards-the-resizable-bar-support-nvidia-never-did-rtx-2070-owner-reports-17-percent-higher-fps-in-dead-space-remake-after-driver-tweaks" target="_blank" rel="noopener" data-cat="keji" data-summary="Scorpion’s Rebar 可通过 U 盘在 Nvidia GeForce RTX 20 系列和 GTX 16 系列显卡上启用可调整大小的 BAR，无需刷写 BIOS。" data-title="Free tool gives Nvidia RTX 20-series and 16-series cards the Resizable BAR support Nvidia never did — RTX 2070 owner reports 17% higher FPS in Dead Space remake after driver tweaks" data-date="12-30 21:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-30 21:00</span>
          <span class="news-item-title">这款免费工具为Nvidia RTX 20系列和16系列显卡提供了Nvidia从未提供过的可调整大小的BAR支持——RTX 2070用户报告称，在驱动程序调整后，《死亡空间》重制版的帧率提高了17%</span>
          <span class="news-item-title-en">Free tool gives Nvidia RTX 20-series and 16-series cards the Resizable BAR support Nvidia never did — RTX 2070 owner reports 17% higher FPS in Dead Space remake after driver tweaks</span>
          <span class="news-value-point">💡 Scorpion’s Rebar 可通过 U 盘在 Nvidia GeForce RTX 20 系列和 GTX 16 系列显卡上启用可调整大小的…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/ai-artificial-intelligence/1063028/nvidia-neocloud-coreweave-financing" target="_blank" rel="noopener" data-cat="keji" data-summary="新云公司（Neoclouds）是购买英伟达芯片并将计算能力租赁给开发和运行人工智能模型的公司的企业，它们正准备迎接动荡的2027年。该行业是在英伟达的大力支持下建立起来的。这家芯片制造商已投资于Neocloud。" data-title="Nvidia funded an explosion of AI companies — now it might leave them hanging" data-date="12-30 21:00" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-30 21:00</span>
          <span class="news-item-title">英伟达资助了众多人工智能公司的蓬勃发展——如今，它可能会让这些公司陷入困境</span>
          <span class="news-item-title-en">Nvidia funded an explosion of AI companies — now it might leave them hanging</span>
          <span class="news-value-point">💡 新云公司（Neoclouds）是购买英伟达芯片并将计算能力租赁给开发和运行人工智能模型的公司的企业，它们正准备迎接动荡的2027年</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/liquid-cooling/broadcoms-upcoming-ai-chip-packages-to-consume-3-000w-ai-xpus-pack-6-000-mm2-of-stacked-silicon-and-12-hbm-stacks-frores-multistage-liquidjet-coldplates-step-in-to-cool-extreme-hotspots" target="_blank" rel="noopener" data-cat="keji" data-summary="Frore Systems 为博通即将推出的 3000W XPU 开发定制 LiquidJet 冷板。" data-title="Broadcom&#39;s upcoming AI chip packages to consume 3,000W" data-date="12-30 20:40" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-30 20:40</span>
          <span class="news-item-title">博通即将推出的AI芯片封装将消耗3000W的功率</span>
          <span class="news-item-title-en">Broadcom's upcoming AI chip packages to consume 3,000W</span>
          <span class="news-value-point">💡 Frore Systems 为博通即将推出的 3000W XPU 开发定制 LiquidJet 冷板</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/gpus/modder-uses-two-rtx-5090-cards-in-sli-to-nearly-top-the-3dmark-fire-strike-extreme-leaderboards-modded-setup-leverages-a-pair-of-gpus-for-a-world-first" target="_blank" rel="noopener" data-cat="keji" data-summary="Modder在“SLI”中使用两块RTX 5090显卡，几乎登顶3D Mark Fire Strike Extreme排行榜——这种改装配置利用两块GPU，堪称全球首创" data-title="Modder uses two RTX 5090 cards in &#39;SLI&#39; to nearly top the 3DMark Fire Strike Extreme leaderboards" data-date="12-30 20:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-30 20:00</span>
          <span class="news-item-title">Modder 在“SLI”中使用两块 RTX 5090 显卡，几乎登顶 3DMark Fire Strike Extreme 排行榜</span>
          <span class="news-item-title-en">Modder uses two RTX 5090 cards in 'SLI' to nearly top the 3DMark Fire Strike Extreme leaderboards</span>
          <span class="news-value-point">💡 Modder在“SLI”中使用两块RTX 5090显卡，几乎登顶3D Mark Fire Strike Extreme排行榜——这种改装配置利用…</span>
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
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/cyber-security/google-reports-that-hackers-got-their-hands-on-copies-of-code-related-to-its-latest-gemini-4-models-company-stops-short-of-saying-that-crucial-model-weights-were-stolen" target="_blank" rel="noopener" data-cat="keji" data-summary="谷歌表示，黑客使用一名员工的凭证，从测试环境中窃取了与其Gemini 4 Hydrogen和Gemini 4 Carbon人工智能模型相关的“代码副本”，但并未透露黑客是否访问了这些模型的权重。" data-title="Hackers steal &#39;copies of code&#39; for Google&#39;s Gemini 4 Hydrogen and Carbon models" data-date="12-30 19:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-30 19:00</span>
          <span class="news-item-title">黑客窃取谷歌Gemini 4 Hydrogen和Carbon模型的“代码副本”</span>
          <span class="news-item-title-en">Hackers steal 'copies of code' for Google's Gemini 4 Hydrogen and Carbon models</span>
          <span class="news-value-point">💡 谷歌表示，黑客使用一名员工的凭证，从测试环境中窃取了与其Gemini 4 Hydrogen和Gemini 4 Carbon人工智能模型相关的“代…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/30/technology/nvidia-jensen-huang-megaspeed-spy-trump.html" target="_blank" rel="noopener" data-cat="keji" data-summary="调查人员盯上了Megaspeed高管Alice Huang，Nvidia的首席执行官与她有染，这引发了一系列戏剧性的连锁反应。" data-title="A Spy Warning, Trump’s Silence and the Undoing of Nvidia CEO Jensen Huang" data-date="12-30 18:18" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-30 18:18</span>
          <span class="news-item-title">间谍警告、特朗普的沉默以及英伟达首席执行官黄仁勋的败局</span>
          <span class="news-item-title-en">A Spy Warning, Trump’s Silence and the Undoing of Nvidia CEO Jensen Huang</span>
          <span class="news-value-point">💡 调查人员盯上了Megaspeed高管Alice Huang，Nvidia的首席执行官与她有染，这引发了一系列戏剧性的连锁反应</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">15 条</span>
    </div>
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
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13279295/brighton-transfers-latest-news-rumours-and-gossip-live-updates-goals-and-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Brighton latest: Hurzeler happy with &#39;incredible&#39; set" data-title="Brighton latest: Hurzeler happy with &#39;incredible&#39; set" data-date="12-30 20:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-30 20:00</span>
          <span class="news-item-title">布莱顿最新消息：许策尔对“令人难以置信”的阵容感到满意</span>
          <span class="news-item-title-en">Brighton latest: Hurzeler happy with 'incredible' set</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13279303/everton-transfers-latest-news-rumours-and-gossip-live-updates-goals-and-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Everton latest: &#39;Be careful what you wish for,&#39; Moyes tells fans" data-title="Everton latest: &#39;Be careful what you wish for,&#39; Moyes tells fans" data-date="12-30 20:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-30 20:00</span>
          <span class="news-item-title">埃弗顿最新消息：莫耶斯对球迷说：“小心你许的愿望。”</span>
          <span class="news-item-title-en">Everton latest: 'Be careful what you wish for,' Moyes tells fans</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cr1eenwx0y47o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="据报道，道格·弗里德曼（Dougie Freedman）与重返英超联赛的传闻有关，他已卸任沙特球队德拉伊耶（Diriyah）的职务。" data-title="Freedman leaves role amid Premier League return links" data-date="12-30 19:47" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-30 19:47</span>
          <span class="news-item-title">弗里德曼在与英超回归传闻之际离职</span>
          <span class="news-item-title-en">Freedman leaves role amid Premier League return links</span>
          <span class="news-value-point">💡 据报道，道格·弗里德曼（Dougie Freedman）与重返英超联赛的传闻有关，他已卸任沙特球队德拉伊耶（Diriyah）的职务</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13279317/ipswich-transfers-latest-news-rumours-and-gossip-live-updates-goals-and-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Ipswich latest: Aluko set to take charge for Arsenal visit" data-title="Ipswich latest: Aluko set to take charge for Arsenal visit" data-date="12-30 19:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-30 19:00</span>
          <span class="news-item-title">伊普斯维奇最新消息：阿卢科将率队迎战阿森纳</span>
          <span class="news-item-title-en">Ipswich latest: Aluko set to take charge for Arsenal visit</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13279316/nottingham-forest-transfers-latest-news-rumours-and-gossip-live-updates-goals-and-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Forest latest: Talks opened over Sporting left" data-title="Forest latest: Talks opened over Sporting left" data-date="12-30 19:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-30 19:00</span>
          <span class="news-item-title">诺丁汉森林最新消息：已就斯波尔廷左后卫的转会开启谈判</span>
          <span class="news-item-title-en">Forest latest: Talks opened over Sporting left</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13176154/scottish-premiership-news-transfers-rumours-gossip-and-more" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Scot Prem: Under-fire Mackay sacked as Hibs reveal January transfer plans" data-title="Scot Prem: Under-fire Mackay sacked as Hibs reveal January transfer plans" data-date="12-30 18:45" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-30 18:45</span>
          <span class="news-item-title">苏超：希伯尼安公布1月转会计划，饱受诟病的麦凯被解雇</span>
          <span class="news-item-title-en">Scot Prem: Under-fire Mackay sacked as Hibs reveal January transfer plans</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025492/man-utd-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Man Utd latest: Director of football target Freedman leaves Al Diriyah" data-title="Man Utd latest: Director of football target Freedman leaves Al Diriyah" data-date="12-30 18:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-30 18:00</span>
          <span class="news-item-title">曼联最新消息：足球总监人选弗里德曼离开德拉耶俱乐部</span>
          <span class="news-item-title-en">Man Utd latest: Director of football target Freedman leaves Al Diriyah</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13628549/man-utd-and-everton-interested-in-bringing-john-stones-back-to-england-as-doubts-grow-over-lisandro-martinezs-united-future-paper-talk" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="周三报纸的热门报道和转移谣言..." data-title="Papers: Everton and Man Utd keen on Stones" data-date="12-30 07:39" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-30 07:39</span>
          <span class="news-item-title">报纸：埃弗顿和曼联都对斯通斯很感兴趣</span>
          <span class="news-item-title-en">Papers: Everton and Man Utd keen on Stones</span>
          <span class="news-value-point">💡 周三报纸的热门报道和转移谣言...</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cm3vvw70lek6o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="首席足球撰稿人菲尔·麦克纳尔蒂表示，除非托特纳姆热刺在 1 月份签下一名有实力的前锋，否则在罗伯托·德泽尔比的带领下，球队的明显进步就有可能停滞不前。" data-title="Spurs on the up but De Zerbi must fix obvious striker flaw" data-date="12-30 07:23" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-30 07:23</span>
          <span class="news-item-title">热刺势头正盛，但德泽尔比必须解决前锋的明显缺陷</span>
          <span class="news-item-title-en">Spurs on the up but De Zerbi must fix obvious striker flaw</span>
          <span class="news-value-point">💡 首席足球撰稿人菲尔·麦克纳尔蒂表示，除非托特纳姆热刺在 1 月份签下一名有实力的前锋，否则在罗伯托·德泽尔比的带领下，球队的明显进步就有可能停滞…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13628032/premier-league-talking-points-as-alvaro-arbeloa-faces-arsenal-test-man-utd-chase-back-to-back-wins-aston-villa-and-liverpool-prepare-for-shoot-out" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="PL talking points: Man Utd set for six-pointer as Arbeloa faces Arsenal test" data-title="PL talking points: Man Utd set for six-pointer as Arbeloa faces Arsenal test" data-date="12-30 07:16" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-30 07:16</span>
          <span class="news-item-title">英超联赛谈论要点：曼联将迎来六分大战，阿尔韦洛亚将接受阿森纳的考验</span>
          <span class="news-item-title-en">PL talking points: Man Utd set for six-pointer as Arbeloa faces Arsenal test</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025499/man-city-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Man City latest: Maresca stays coy on goalkeeper choice" data-title="Man City latest: Maresca stays coy on goalkeeper choice" data-date="12-30 07:16" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-30 07:16</span>
          <span class="news-item-title">曼城最新消息：马雷斯卡对门将人选守口如瓶</span>
          <span class="news-item-title-en">Man City latest: Maresca stays coy on goalkeeper choice</span>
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
        <a class="news-item" href="https://www.theverge.com/tech/1063552/snapchat-child-safety-lawsuit-settlement" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Snapchat已同意对青少年实施每天90分钟的时长限制、夜间限制以及对其算法推送的新管控措施，这是其与美国各州达成的儿童安全和解协议的一部分。在周三的一份公告中，" data-title="Snapchat will add a 90-minute time limit for teens as part of child safety settlement" data-date="12-30 23:23" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-30 23:23</span>
          <span class="news-item-title">作为儿童安全协议的一部分，Snapchat将为青少年添加90分钟的时间限制</span>
          <span class="news-item-title-en">Snapchat will add a 90-minute time limit for teens as part of child safety settlement</span>
          <span class="news-value-point">💡 Snapchat已同意对青少年实施每天90分钟的时长限制、夜间限制以及对其算法推送的新管控措施，这是其与美国各州达成的儿童安全和解协议的一部分</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-30/10757605.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网杭州12月30日电(张煜欢)灶台前，浙江山村的妇女架起手机，把家乡风味卖向全国；舟山海岛上，家政员凭一枚“安心码”上岗，老人点点手指便可享受便利服务；在万里之外的摩洛哥，当地女性运用在浙江义乌学习到的跨境电商直播知识，开始用数字技能改写人生……" data-title="数字之光，照亮“她”的共富路" data-date="12-30 23:06" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-30 23:06</span>
          <span class="news-item-title">数字之光，照亮“她”的共富路</span>
          <span class="news-value-point">💡 中新网杭州12月30日电(张煜欢)灶台前，浙江山村的妇女架起手机，把家乡风味卖向全国</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-30/10757602.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网北京12月30日电 (记者 杜燕)“丰采永定——丰台历史文化展”30日在首都博物馆地下一层M展厅开幕。展期三个月，135件(组)文物、600余平方米展陈空间，系统梳理北京丰台历史脉络，呈现其作为北京都城文明重要源头、古都文化重要承载区的独特地位。" data-title="135件组文物讲述“丰采永定” 系统呈现北京建都源头与古都文脉" data-date="12-30 23:01" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-30 23:01</span>
          <span class="news-item-title">135件组文物讲述“丰采永定” 系统呈现北京建都源头与古都文脉</span>
          <span class="news-value-point">💡 中新网北京12月30日电 (记者 杜燕)“丰采永定——丰台历史文化展”30日在首都博物馆地下一层M展厅开幕</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/30/technology/snapchat-child-safety-claims-penalties.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="该公司表示，为了避免更多诉讼，将对青少年使用Snapchat的时间设置限制。" data-title="Snap Will Pay $350 Million and Change Snapchat App Over Social Media Addiction Claims" data-date="12-30 22:56" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-30 22:56</span>
          <span class="news-item-title">Snap将支付3.5亿美元并修改Snapchat应用，以应对社交媒体成瘾索赔</span>
          <span class="news-item-title-en">Snap Will Pay $350 Million and Change Snapchat App Over Social Media Addiction Claims</span>
          <span class="news-value-point">💡 该公司表示，为了避免更多诉讼，将对青少年使用Snapchat的时间设置限制</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/050/052.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 30 日消息，据 Production Weekly 报道，《变形金刚 8》计划于 2027 年 5 月开拍（具体约 5 月 17 日至 9 月 17 日），拍摄地包括亚特兰大（乔治亚州）和洛杉矶。同时，迈克尔 · 贝（Michael Bay）有望回归执导，史蒂文 · 斯皮尔伯格（Steven Spielberg）将继续担任执行制片人，并更多参与创意把控。IT之家注意到，迈克尔 · 贝曾执导《变形金刚》系列前五部真人电影，最近一次执导该系列作品是 2017 年的《变形金刚 5：最后的骑士》。斯皮尔伯格则曾参与系列早期作品的制作，并担任后续多部真人电影的执行制片人。此前，Variety 于 2026 年 10 月报道称，斯皮尔伯格将与系列资深制片人洛伦佐 · 迪 · 博纳文" data-title="派拉蒙《变形金刚 8》电影被曝 2027 年 5 月开拍，迈克尔 · 贝、史蒂文 · 斯皮尔伯格有望重聚" data-date="12-30 22:48" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-30 22:48</span>
          <span class="news-item-title">派拉蒙《变形金刚 8》电影被曝 2027 年 5 月开拍，迈克尔 · 贝、史蒂文 · 斯皮尔伯格有望重聚</span>
          <span class="news-value-point">💡 IT之家 12 月 30 日消息，据 Production Weekly 报道，《变形金刚 8》计划于 2027 年 5 月开拍（具体约 5 月…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-30/10757601.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网眉山12月30日电 (记者 刘忠俊)12月30日晚，2027四川“蜀里安逸·百县迎春”消费季在眉山市仁寿县启幕。消费季以县域消费为主线，自当日起至2027年2月28日，贯穿元旦、春节消费节点，10个县先行启动，带动四川128个县域在岁末年初掀起消费热潮。" data-title="四川“蜀里安逸·百县迎春”消费季在眉山市仁寿县启幕" data-date="12-30 22:44" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-30 22:44</span>
          <span class="news-item-title">四川“蜀里安逸·百县迎春”消费季在眉山市仁寿县启幕</span>
          <span class="news-value-point">💡 中新网眉山12月30日电 (记者 刘忠俊)12月30日晚，2027四川“蜀里安逸·百县迎春”消费季在眉山市仁寿县启幕</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-30/10757595.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网海口12月30日电 (记者 王子谦)海口市交通运输局30日20时30分发布提示：根据气象预测，海口新海港、秀英港和铁路南港或将于31日凌晨因雾停运。" data-title="琼州海峡海口“三港”或将于31日凌晨因雾停运" data-date="12-30 22:42" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-30 22:42</span>
          <span class="news-item-title">琼州海峡海口“三港”或将于31日凌晨因雾停运</span>
          <span class="news-value-point">💡 中新网海口12月30日电 (记者 王子谦)海口市交通运输局30日20时30分发布提示：根据气象预测，海口新海港、秀英港和铁路南港或将于31日凌晨…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-30/10757593.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网广州12月30日电 (记者 蔡敏婕)广东省交通运输厅30日发布消息称，2027年元旦假期(1月1日至3日，共3天)，预计该省高速公路网日均车流量约848.23万车次，1月1日将迎来假期车流高峰。" data-title="广东预判元旦假期车流高峰 高速日均约848.23万车次" data-date="12-30 22:33" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-30 22:33</span>
          <span class="news-item-title">广东预判元旦假期车流高峰 高速日均约848.23万车次</span>
          <span class="news-value-point">💡 中新网广州12月30日电 (记者 蔡敏婕)广东省交通运输厅30日发布消息称，2027年元旦假期(1月1日至3日，共3天)，预计该省高速公路网日均…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/050/049.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 30 日消息，OneXPlayer 3 EVA 初号机联名限量版已于昨晚上架京东开启预售，仅有 32GB 内存 + 2TB 硬盘版本，定价为 12999 元。京东 OneXPlayer 3 EVA 初号机联名限量版 8.8 英寸 OLED 原生横屏 win 游戏掌机 三合一笔记本游戏机掌机 OneXPlayer 3 G3e EVA 限量版 32GB+2TB12999 元直达链接该机采用 EVA 初号机经典紫绿橙配色，机身表面印有初号机线稿图案，可拆卸手柄、背部支架、磁吸键盘均完成主题定制，整体视觉辨识度拉满。该机采用模块化磁吸配件系统，支持掌机、平板、笔记本三种形态无缝切换：装上分体手柄即可畅玩 3A 大作；卸下手柄变身 779g 随身平板；吸附专属磁吸键盘后成为便携轻薄" data-title="壹号掌机 OneXPlayer 3 EVA 初号机联名版预售：英特尔 G3 Extreme 处理器、32GB+2TB 存储，首发 12999 元" data-date="12-30 22:33" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-30 22:33</span>
          <span class="news-item-title">壹号掌机 OneXPlayer 3 EVA 初号机联名版预售：英特尔 G3 Extreme 处理器、32GB+2TB 存储，首发 12999 元</span>
          <span class="news-value-point">💡 IT之家 12 月 30 日消息，OneXPlayer 3 EVA 初号机联名限量版已于昨晚上架京东开启预售，仅有 32GB 内存 + 2TB …</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-30/10757587.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网北京12月30日电 (记者 应妮)“歌华创意·羊年生肖文创”30日在京正式揭幕，同步推出全新系列产品“五羊献瑞”。" data-title="“五羊献瑞”生肖文创在京亮相" data-date="12-30 22:31" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-30 22:31</span>
          <span class="news-item-title">“五羊献瑞”生肖文创在京亮相</span>
          <span class="news-value-point">💡 中新网北京12月30日电 (记者 应妮)“歌华创意·羊年生肖文创”30日在京正式揭幕，同步推出全新系列产品“五羊献瑞”</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/050/045.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 30 日消息，当地时间 12 月 30 日，美国汽车媒体《Car and Driver》报道，根据规划，玛莎拉蒂下一代全尺寸 SUV Levante 将于 2028 年回归，全新一代总裁（Quattroporte）则将在两年后（2030 年）推出。两款车型均基于改进后的 Alfieri 平台打造，但将在全球市场采取“双版本”策略：与尊界 S800 共享电池、电机及电子架构的版本，将主要在中国、欧洲及部分出口市场销售；北美市场则仅提供搭载 Nettuno 3.0 升 V6 发动机的混合动力版本，预计最大功率可达 550 马力。▲ 玛莎拉蒂 Levante玛莎拉蒂首席产品官 Daniele Chiari 表示：“虽然外观造型完全一致，但内部构造却截然不同。例如，车辆将配备两套" data-title="玛莎拉蒂两款新车被曝在中国、欧洲市场与尊界 S800 共享电池、电机及电子架构" data-date="12-30 22:11" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-30 22:11</span>
          <span class="news-item-title">玛莎拉蒂两款新车被曝在中国、欧洲市场与尊界 S800 共享电池、电机及电子架构</span>
          <span class="news-value-point">💡 IT之家 12 月 30 日消息，当地时间 12 月 30 日，美国汽车媒体《Car and Driver》报道，根据规划，玛莎拉蒂下一代全尺寸…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-30/10757573.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="原标题：新年戏曲晚会在京举行 习近平李强赵乐际王沪宁蔡奇丁薛祥李希韩正出席观看" data-title="新年戏曲晚会在京举行 习近平等出席观看" data-date="12-30 22:09" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-30 22:09</span>
          <span class="news-item-title">新年戏曲晚会在京举行 习近平等出席观看</span>
          <span class="news-value-point">💡 原标题：新年戏曲晚会在京举行 习近平李强赵乐际王沪宁蔡奇丁薛祥李希韩正出席观看</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/tech/1056125/switchbot-e-ink-ai-art-frame-2-hands-on" target="_blank" rel="noopener" data-cat="zonghe" data-summary="我从来都不是彩色电子墨水屏的忠实粉丝。我喜欢色彩丰富、鲜艳的艺术品和照片，而电子墨水的柔和色调从来没有吸引过我。但在使用 SwitchBot 第二代 Art Frame 一段时间后，我慢慢地……" data-title="SwitchBot’s new AI Art Frame made me rethink color E Ink" data-date="12-30 22:00" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-30 22:00</span>
          <span class="news-item-title">SwitchBot 的全新 AI 艺术画框让我重新审视彩色电子墨水</span>
          <span class="news-item-title-en">SwitchBot’s new AI Art Frame made me rethink color E Ink</span>
          <span class="news-value-point">💡 我从来都不是彩色电子墨水屏的忠实粉丝</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/30/world/americas/cuba-military-weaknesses.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="古巴人曾向全球各地派遣军队，向美国发起挑战。如今，一位资深情报官员表示，“他们的船只无法航行，他们的飞机无法飞行。”" data-title="Cuba’s Military Suffers From Fuel Shortages and Old Equipment" data-date="12-30 21:33" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-30 21:33</span>
          <span class="news-item-title">古巴军队面临燃料短缺和装备老旧的问题</span>
          <span class="news-item-title-en">Cuba’s Military Suffers From Fuel Shortages and Old Equipment</span>
          <span class="news-value-point">💡 古巴人曾向全球各地派遣军队，向美国发起挑战</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-30/10757531.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网12月30日电 据青海省纪委监委消息：青海省青海湖景区保护利用管理局党组书记、局长尕玛朋措涉嫌严重违纪违法，主动投案，目前正接受青海省纪委监委纪律审查和监察调查。" data-title="青海省青海湖景区保护利用管理局党组书记、局长尕玛朋措被查" data-date="12-30 21:19" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-30 21:19</span>
          <span class="news-item-title">青海省青海湖景区保护利用管理局党组书记、局长尕玛朋措被查</span>
          <span class="news-value-point">💡 中新网12月30日电 据青海省纪委监委消息：青海省青海湖景区保护利用管理局党组书记、局长尕玛朋措涉嫌严重违纪违法，主动投案，目前正接受青海省纪委…</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-30 23:25（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
