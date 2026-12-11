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
      <span>2026-12-12 01:15 抓取更新</span>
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
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×19 · 天空体育×11</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.nytimes.com/2026/12/11/world/middleeast/israel-eisenkot-cabinet-meeting-netanyahu.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="国防部长表示，他将恢复军队对西岸极端主义定居者实施行政拘留的权力。" data-title="Israel’s New Government Vows to Reinstate Key Tool to Curb Settler Violence" data-date="12-12 00:57" data-source="纽约时报">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
        <span class="hero-featured-date">🕒 12-12 00:57</span>
      </div>
      <h2 class="hero-featured-title">以色列新政府誓言恢复遏制定居者暴力的重要工具</h2>
      <div class="hero-featured-title-en">Israel’s New Government Vows to Reinstate Key Tool to Curb Settler Violence</div>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.theverge.com/tech/1054819/cybersecurity-researcher-passport-immigration-system-flaws" target="_blank" rel="noopener" data-cat="keji" data-summary="一位网络安全研究人员在发现国际边境存在漏洞后，访问了OpenAI首席执行官萨姆·阿尔特曼（Sam Altman）、比尔·盖茨（Bill Gates）、哈里王子（Prince Harry）及其妻子梅根·马克尔（Meghan Markle）以及其他几位知名人士的护照信息。" data-title="Researcher accessed Sam Altman, Bill Gates, and world leaders’ passports after uncovering border control flaws" data-date="12-12 00:40" data-source="The Verge">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-theverge">🌐 The Verge</span>
      </div>
      <p class="hero-sub-title">研究人员在发现边境管制漏洞后，查阅了萨姆·阿尔特曼、比尔·盖茨和世界各国领导人的护照。</p>
    </a>
    <a class="hero-sub-card" href="https://www.bbc.co.uk/sport/football/articles/cmn80q0dw93lo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="考文垂打算就上周六对阵曼联的比赛延迟开球一事向英超联赛提交报告。" data-title="Coventry to file report over Man Utd delay" data-date="12-11 23:59" data-source="BBC">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-bbc">🇬🇧 BBC</span>
      </div>
      <p class="hero-sub-title">考文垂将就曼联延期比赛一事提交报告</p>
    </a>
    <a class="hero-sub-card" href="https://www.nytimes.com/2026/12/11/us/politics/trump-cuba-leaders-exile.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="该计划似乎遇到了障碍，古巴领导人怀疑美国是否会实施其入侵的威胁。" data-title="Trump Administration Escalates Pressure on Cuba’s Leadership to Take Exile" data-date="12-12 00:44" data-source="纽约时报">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
      </div>
      <p class="hero-sub-title">特朗普政府加紧施压古巴领导层流亡海外</p>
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
        <a class="news-item" href="https://www.nytimes.com/2026/12/11/world/middleeast/israel-eisenkot-cabinet-meeting-netanyahu.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="国防部长表示，他将恢复军队对西岸极端主义定居者实施行政拘留的权力。" data-title="Israel’s New Government Vows to Reinstate Key Tool to Curb Settler Violence" data-date="12-12 00:57" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-12 00:57</span>
          <span class="news-item-title">以色列新政府誓言恢复遏制定居者暴力的重要工具</span>
          <span class="news-item-title-en">Israel’s New Government Vows to Reinstate Key Tool to Curb Settler Violence</span>
          <span class="news-value-point">💡 国防部长表示，他将恢复军队对西岸极端主义定居者实施行政拘留的权力</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/11/jensen-huang-had-another-bad-day-in-congress/" target="_blank" rel="noopener" data-cat="shizheng" data-summary="“我不知道这是犯罪行为，还是仅仅是令人难以置信的疏忽。”众议员帕特·法伦（Pat Fallon）对记者表示。“总之不是什么好事。”" data-title="Jensen Huang had another bad day in Congress" data-date="12-11 23:59" data-source="TechCrunch">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-11 23:59</span>
          <span class="news-item-title">Jensen Huang 在国会又度过了糟糕的一天</span>
          <span class="news-item-title-en">Jensen Huang had another bad day in Congress</span>
          <span class="news-value-point">💡 “我不知道这是犯罪行为，还是仅仅是令人难以置信的疏忽</span>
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
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-11/10747253.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社曼谷12月11日电 泰国国会下议院11日举行不信任动议投票，泰国总理阿努廷获得346票支持、148票反对、5票弃权，在国会499名议员中赢得多数支持，成功通过不信任动议。" data-title="泰国总理阿努廷赢得国会不信任动议投票" data-date="12-11 23:31" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-11 23:31</span>
          <span class="news-item-title">泰国总理阿努廷赢得国会不信任动议投票</span>
          <span class="news-value-point">💡 中新社曼谷12月11日电 泰国国会下议院11日举行不信任动议投票，泰国总理阿努廷获得346票支持、148票反对、5票弃权，在国会499名议员中赢…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-11/10747252.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社吉隆坡12月11日电 (记者 刘育英)从突发涌水、岩爆到高温高湿，中国自主研制的两台大型掘进机在马来西亚半岛的群山中克服多重地质和气候挑战，打通了东南亚最长的铁路隧道——云顶隧道。" data-title="中国装备打通东南亚最长铁路隧道" data-date="12-11 23:31" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-11 23:31</span>
          <span class="news-item-title">中国装备打通东南亚最长铁路隧道</span>
          <span class="news-value-point">💡 中新社吉隆坡12月11日电 (记者 刘育英)从突发涌水、岩爆到高温高湿，中国自主研制的两台大型掘进机在马来西亚半岛的群山中克服多重地质和气候挑战…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-11/10747245.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网云南丽江12月11日电 (周柄帆 艾芯羽)11日，由新海航航空集团旗下祥鹏航空执飞的8L9833航班平稳落地宁蒗泸沽湖机场，标志着昆明往返泸沽湖独飞航线顺利开通。" data-title="云南省会昆明往返旅游胜地泸沽湖航线开通" data-date="12-11 23:26" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-11 23:26</span>
          <span class="news-item-title">云南省会昆明往返旅游胜地泸沽湖航线开通</span>
          <span class="news-value-point">💡 中新网云南丽江12月11日电 (周柄帆 艾芯羽)11日，由新海航航空集团旗下祥鹏航空执飞的8L9833航班平稳落地宁蒗泸沽湖机场，标志着昆明往返…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-11/10747227.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网哈尔滨12月11日电(记者 赵宇航)“提升农村客运服务品质，让村民在家门口享受便捷的出行服务。”11日，在“开局起步‘十五五’——奋力谱写中国式现代化黑龙江新篇章”系列主题新闻发布会上，黑龙江省交通运输厅党组成员、副厅长杨楠表示，“十五五”时期，将推动农村客运从“通得了”向“通得好、服务优”转变，多措并举提升农村客运服务品质。" data-title="从“通得了”到“通得好” 黑龙江提质农村交通服务" data-date="12-11 23:13" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-11 23:13</span>
          <span class="news-item-title">从“通得了”到“通得好” 黑龙江提质农村交通服务</span>
          <span class="news-value-point">💡 中新网哈尔滨12月11日电(记者 赵宇航)“提升农村客运服务品质，让村民在家门口享受便捷的出行服务</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-11/10747221.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网伯明翰12月11日电 (记者 欧阳开宇)中国驻英国大使郑泽光日前访问伯明翰大学，会见该校校长蒂克尔教授等负责人。" data-title="中国驻英大使郑泽光访问伯明翰大学并看望中国留学生" data-date="12-11 23:08" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-11 23:08</span>
          <span class="news-item-title">中国驻英大使郑泽光访问伯明翰大学并看望中国留学生</span>
          <span class="news-value-point">💡 中新网伯明翰12月11日电 (记者 欧阳开宇)中国驻英国大使郑泽光日前访问伯明翰大学，会见该校校长蒂克尔教授等负责人</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-11/10747215.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网西宁12月11日电(祁增蓓)青海省知识产权局11日对外发布消息，青海省知识产权一体化综合服务平台正式上线运行，标志着青海省级知识产权一站式数字化公共服务枢纽建成投用，改变以往服务分散、数据不通、渠道多元的状况，实现“一个平台集成办”，降低各类主体获取知识产权信息与办事的成本。" data-title="青海省知识产权一体化综合服务平台上线" data-date="12-11 23:04" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-11 23:04</span>
          <span class="news-item-title">青海省知识产权一体化综合服务平台上线</span>
          <span class="news-value-point">💡 中新网西宁12月11日电(祁增蓓)青海省知识产权局11日对外发布消息，青海省知识产权一体化综合服务平台正式上线运行，标志着青海省级知识产权一站式…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-11/10747184.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社雅加达12月11日电 印度尼西亚人民协商会议11日选举农业部长阿姆兰·苏莱曼为副总统，接替上月辞职的吉布兰。" data-title="阿姆兰·苏莱曼当选印尼副总统" data-date="12-11 22:44" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-11 22:44</span>
          <span class="news-item-title">阿姆兰·苏莱曼当选印尼副总统</span>
          <span class="news-value-point">💡 中新社雅加达12月11日电 印度尼西亚人民协商会议11日选举农业部长阿姆兰·苏莱曼为副总统，接替上月辞职的吉布兰</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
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
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/policy/lawmakers-say-jensen-huang-should-not-be-nvidia-ceo-after-another-closed-door-hearing-house-permanent-select-committee-on-intelligence-reps-saddened-and-concerned-by-answers-to-questions-on-national-security-alice-huang" target="_blank" rel="noopener" data-cat="keji" data-summary="“虽然我赞赏他对整个委员会所表现出的合作态度和透明度，但我对他无法回答一些问题感到失望。”众议员里克·克劳福德（共和党-阿肯色州）对记者表示。" data-title="Lawmakers say Jensen Huang should not be Nvidia CEO after another closed" data-date="12-11 20:27" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-11 20:27</span>
          <span class="news-item-title">立法者表示，在又一次闭门会议后，黄仁勋不应再担任英伟达首席执行官</span>
          <span class="news-item-title-en">Lawmakers say Jensen Huang should not be Nvidia CEO after another closed</span>
          <span class="news-value-point">💡 “虽然我赞赏他对整个委员会所表现出的合作态度和透明度，但我对他无法回答一些问题感到失望</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/ssds/with-flash-prices-dropping-ssds-are-primed-to-get-cheaper-steep-declines-in-spot-pricing-are-set-to-collide-with-more-capacity-coming-online" target="_blank" rel="noopener" data-cat="keji" data-summary="本周，闪存再次成为头条新闻，因为有报道称，TLC 512Gb 晶圆的现货价格下降了 20%，并且本月现货价格的下降趋势更为明显。我们分析了市场的当前状况，以及它可能的发展方向。" data-title="With flash prices dropping, SSDs are primed to get cheaper — steep declines in spot pricing are set to collide with more capacity coming online" data-date="12-11 20:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-11 20:00</span>
          <span class="news-item-title">随着闪存价格的下跌，SSD 即将变得更加便宜——现货价格的急剧下跌注定要与更多容量的上线相碰撞。</span>
          <span class="news-item-title-en">With flash prices dropping, SSDs are primed to get cheaper — steep declines in spot pricing are set to collide with more capacity coming online</span>
          <span class="news-value-point">💡 本周，闪存再次成为头条新闻，因为有报道称，TLC 512Gb 晶圆的现货价格下降了 20%，并且本月现货价格的下降趋势更为明显</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/516558.html" target="_blank" rel="noopener" data-cat="keji" data-summary="“部分前沿研究能力超出预期”" data-title="MiniMax还有高手！内部模型MIM，今起向科研机构分级开放" data-date="12-11 18:59" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-11 18:59</span>
          <span class="news-item-title">MiniMax还有高手！内部模型MIM，今起向科研机构分级开放</span>
          <span class="news-value-point">💡 “部分前沿研究能力超出预期”</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cq702yd3896yo/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="keji" data-summary="人工智能代理能协助用户“办事”，但科技专家警告，免费的应用背后有代价，大量个资或会被科技公司利用。“你觉得Meta和Muse会做慈善吗？大家要醒一醒，不要只顾著使用，你使用会贡献很多资料。”" data-title="Muse登陆台湾香港：AI代理能做什么？风险怎么防？" data-date="12-11 18:07" data-source="BBC">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-11 18:07</span>
          <span class="news-item-title">Muse登陆台湾香港：AI代理能做什么？风险怎么防？</span>
          <span class="news-value-point">💡 人工智能代理能协助用户“办事”，但科技专家警告，免费的应用背后有代价，大量个资或会被科技公司利用</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/516554.html" target="_blank" rel="noopener" data-cat="keji" data-summary="网易有道CEO周枫在个人公众号发表《2026 年终观察：生产力 AI 的起点》" data-title="网易有道CEO周枫：2026 年终观察" data-date="12-11 16:36" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-11 16:36</span>
          <span class="news-item-title">网易有道CEO周枫：2026 年终观察</span>
          <span class="news-value-point">💡 网易有道CEO周枫在个人公众号发表《2026 年终观察：生产力 AI 的起点》</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/516549.html" target="_blank" rel="noopener" data-cat="keji" data-summary="攻坚整机推理、端云协同与内生安全三道关" data-title="无问芯穹中标广东联通产互AI+PC项目，以端云协同全栈技术加速端侧智能落地" data-date="12-11 16:31" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-11 16:31</span>
          <span class="news-item-title">无问芯穹中标广东联通产互AI+PC项目，以端云协同全栈技术加速端侧智能落地</span>
          <span class="news-value-point">💡 攻坚整机推理、端云协同与内生安全三道关</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cmn80q0dw93lo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="考文垂打算就上周六对阵曼联的比赛延迟开球一事向英超联赛提交报告。" data-title="Coventry to file report over Man Utd delay" data-date="12-11 23:59" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-11 23:59</span>
          <span class="news-item-title">考文垂将就曼联延期比赛一事提交报告</span>
          <span class="news-item-title-en">Coventry to file report over Man Utd delay</span>
          <span class="news-value-point">💡 考文垂打算就上周六对阵曼联的比赛延迟开球一事向英超联赛提交报告</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13622708/why-everton-fans-were-booing-david-moyes-after-fulham-draw-with-january-transfer-window-on-the-horizon-reporter-notebook" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="尽管这可能是老生常谈，但如果埃弗顿没有在对阵富勒姆的比赛中两次痛失领先优势，那么球迷就不会有负面反应。" data-title="Why did Everton fans boo Moyes after Fulham draw?" data-date="12-11 23:35" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-11 23:35</span>
          <span class="news-item-title">为什么埃弗顿球迷在与富勒姆的平局后对莫耶斯发出嘘声？</span>
          <span class="news-item-title-en">Why did Everton fans boo Moyes after Fulham draw?</span>
          <span class="news-value-point">💡 尽管这可能是老生常谈，但如果埃弗顿没有在对阵富勒姆的比赛中两次痛失领先优势，那么球迷就不会有负面反应</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13622708/why-everton-fans-were-booing-david-moyes-after-fulham-draw-with-january-transfer-window-on-the-horizon-reporter-notebook" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="尽管这可能是老生常谈，但如果埃弗顿没有在对阵富勒姆的比赛中两次痛失领先优势，那么球迷就不会有负面反应。" data-title="Why did Everton fans boo Moyes after Fulham draw?" data-date="12-11 23:35" data-source="天空体育">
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
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cqvg250ejgz3o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="乔什·金和瑞安·塞塞尼翁在富勒姆周日与埃弗顿2-2战平的比赛中受伤，将面临长时间的休战。" data-title="Fulham lose King and Sessegnon for several weeks" data-date="12-11 20:06" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-11 20:06</span>
          <span class="news-item-title">富勒姆将失去金和塞塞尼翁数周时间</span>
          <span class="news-item-title-en">Fulham lose King and Sessegnon for several weeks</span>
          <span class="news-value-point">💡 乔什·金和瑞安·塞塞尼翁在富勒姆周日与埃弗顿2-2战平的比赛中受伤，将面临长时间的休战</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13622310/mauricio-pochettino-how-man-utd-boss-is-embracing-chaos-and-showing-signs-of-progress-amid-fan-unrest" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在混乱已成常态的曼联，毛里西奥·波切蒂诺正坦然面对压力。" data-title="Pochettino embracing Man Utd chaos as signs of progress emerge" data-date="12-11 20:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-11 20:00</span>
          <span class="news-item-title">随着进步迹象的出现，波切蒂诺拥抱曼联的混乱局面</span>
          <span class="news-item-title-en">Pochettino embracing Man Utd chaos as signs of progress emerge</span>
          <span class="news-value-point">💡 在混乱已成常态的曼联，毛里西奥·波切蒂诺正坦然面对压力</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cw7725yz0pvzo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="如果曼城对违反盈利和可持续性规则的上诉失败，他们可能面临什么样的处罚？" data-title="207? 77? 42? Calculating how many points Man City could be deducted" data-date="12-11 17:48" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-11 17:48</span>
          <span class="news-item-title">207分？77分？42分？计算曼城可能被扣掉多少分</span>
          <span class="news-item-title-en">207? 77? 42? Calculating how many points Man City could be deducted</span>
          <span class="news-value-point">💡 如果曼城对违反盈利和可持续性规则的上诉失败，他们可能面临什么样的处罚</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13622626/arsenal-transfer-news-antonio-nusa-interest-intensifying-ahead-of-january-transfer-window" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="据信，阿森纳正在加紧对RB莱比锡边锋安东尼奥·努萨的关注，以备1月转会窗口的到来。" data-title="Arsenal stepping up Nusa interest ahead of January" data-date="12-11 17:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-11 17:00</span>
          <span class="news-item-title">阿森纳在1月转会窗开启前加紧对努萨的关注</span>
          <span class="news-item-title-en">Arsenal stepping up Nusa interest ahead of January</span>
          <span class="news-value-point">💡 据信，阿森纳正在加紧对RB莱比锡边锋安东尼奥·努萨的关注，以备1月转会窗口的到来</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13612918/premier-league-predictor-predict-the-fixtures-each-gameweek-generate-your-table-and-share-results" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Premier League predictor - play and see how the table could look!" data-title="Premier League predictor - play and see how the table could look!" data-date="12-11 16:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-11 16:30</span>
          <span class="news-item-title">英超联赛预测器 - 玩一玩，看看积分榜会是什么样子！</span>
          <span class="news-item-title-en">Premier League predictor - play and see how the table could look!</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c6kgvpdy1jd9o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="纽卡斯尔正苦于将机会转化为胜利，而尼克·沃尔特马德则在尤文图斯崭露头角，他正是从喜鹊队租借加盟尤文图斯的。" data-title="Have Newcastle made a mistake letting Woltemade go?" data-date="12-11 15:45" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-11 15:45</span>
          <span class="news-item-title">纽卡斯尔放走沃尔特梅德是不是犯了个错误？</span>
          <span class="news-item-title-en">Have Newcastle made a mistake letting Woltemade go?</span>
          <span class="news-value-point">💡 纽卡斯尔正苦于将机会转化为胜利，而尼克·沃尔特马德则在尤文图斯崭露头角，他正是从喜鹊队租借加盟尤文图斯的</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cr868ey95edeo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="引进布鲁诺·费尔南德斯？继续使用阿森纳的后防线？Fantasy Premier League经理在第15轮比赛中面临的困境。" data-title="Too late to sign Fernandes? FPL gameweek 15 dilemmas" data-date="12-11 15:44" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-11 15:44</span>
          <span class="news-item-title">签下费尔南德斯为时已晚？FPL第15轮比赛周的难题</span>
          <span class="news-item-title-en">Too late to sign Fernandes? FPL gameweek 15 dilemmas</span>
          <span class="news-value-point">💡 引进布鲁诺·费尔南德斯</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13621754/premier-league-predictions-jones-knows-best-bets-manchester-city-vs-chelsea-arsenal-vs-bournemouth-and-more" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="我们的顶级投注顾问刘易斯·琼斯（又名Jones Knows）提供他对英超联赛的分析和投注见解。" data-title="PL Predictions: How will your team fare this weekend?" data-date="12-11 02:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-11 02:00</span>
          <span class="news-item-title">PL预测：您的团队本周末的表现如何？</span>
          <span class="news-item-title-en">PL Predictions: How will your team fare this weekend?</span>
          <span class="news-value-point">💡 我们的顶级投注顾问刘易斯·琼斯（又名Jones Knows）提供他对英超联赛的分析和投注见解</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.nytimes.com/2026/12/11/us/politics/trump-cuba-leaders-exile.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="该计划似乎遇到了障碍，古巴领导人怀疑美国是否会实施其入侵的威胁。" data-title="Trump Administration Escalates Pressure on Cuba’s Leadership to Take Exile" data-date="12-12 00:44" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-12 00:44</span>
          <span class="news-item-title">特朗普政府加紧施压古巴领导层流亡海外</span>
          <span class="news-item-title-en">Trump Administration Escalates Pressure on Cuba’s Leadership to Take Exile</span>
          <span class="news-value-point">💡 该计划似乎遇到了障碍，古巴领导人怀疑美国是否会实施其入侵的威胁</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/10/world/middleeast/palestinians-gaza-israel-government.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="加沙和约旦河西岸的居民表示，他们希望以色列的新领导人加迪·艾森科特（Gadi Eisenkot）能改善他们严峻的处境。" data-title="Palestinians React to New Israeli Government and Netanyahu’s Ouster" data-date="12-12 00:16" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-12 00:16</span>
          <span class="news-item-title">巴勒斯坦人对以色列新政府和内塔尼亚胡下台的反应</span>
          <span class="news-item-title-en">Palestinians React to New Israeli Government and Netanyahu’s Ouster</span>
          <span class="news-value-point">💡 加沙和约旦河西岸的居民表示，他们希望以色列的新领导人加迪·艾森科特（Gadi Eisenkot）能改善他们严峻的处境</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/11/spacex-inspired-heat-pump-startup-raises-320m-to-cool-data-centers/" target="_blank" rel="noopener" data-cat="zonghe" data-summary="热泵初创公司Karman Industries在转向数据中心冷却领域后，获得了高达3.2亿美元的B轮融资。" data-title="SpaceX-inspired heat pump startup raises $320M to cool data centers" data-date="12-12 00:10" data-source="TechCrunch">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-12 00:10</span>
          <span class="news-item-title">受SpaceX启发的热泵初创公司筹集3.2亿美元用于数据中心冷却</span>
          <span class="news-item-title-en">SpaceX-inspired heat pump startup raises $320M to cool data centers</span>
          <span class="news-value-point">💡 热泵初创公司Karman Industries在转向数据中心冷却领域后，获得了高达3.2亿美元的B轮融资</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/darts/live-blog/12040/13622273/world-darts-championship-live-scores-updates-highlights-as-luke-littler-headlines-opening-night-at-alexandra-palace" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Littler headlines opening night at World Darts Championship LIVE!" data-title="Littler headlines opening night at World Darts Championship LIVE!" data-date="12-12 00:00" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-12 00:00</span>
          <span class="news-item-title">利特勒将成为世界飞镖锦标赛开幕之夜的焦点人物，敬请观看直播！</span>
          <span class="news-item-title-en">Littler headlines opening night at World Darts Championship LIVE!</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/software/applications/discord-rebuilt-using-rust-to-reduce-impact-on-pc-resources-and-gaming-performance-early-access-program-up-to-10x-less-resource-intensive-using-less-ram-and-cpu" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Discord正在使用Rust语言进行全面重构，目前正处于Nitro会员抢先体验阶段。" data-title="Discord rebuilt using Rust to reduce impact on PC resources and gaming performance" data-date="12-11 23:50" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-11 23:50</span>
          <span class="news-item-title">Discord使用Rust进行重构，以减少对PC资源和游戏性能的影响</span>
          <span class="news-item-title-en">Discord rebuilt using Rust to reduce impact on PC resources and gaming performance</span>
          <span class="news-value-point">💡 Discord正在使用Rust语言进行全面重构，目前正处于Nitro会员抢先体验阶段</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/gadgets/1054043/amazon-alexa-photo-frame-govee-floor-lamp-3-deal-sale" target="_blank" rel="noopener" data-cat="zonghe" data-summary="如果您正在为这个节日季寻找一件有纪念意义的礼物，亚马逊全新推出的Alexa相框可以让您轻松重温旧照片，而无需自己定期更换相框中的照片。现在，您可以在亚马逊上购买黑色款数字相框。" data-title="The Alexa Photo Frame is a great gift now that it’s nearly 50 percent off" data-date="12-11 23:42" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-11 23:42</span>
          <span class="news-item-title">Alexa相框现在有近五折优惠，是一款很棒的礼物。</span>
          <span class="news-item-title-en">The Alexa Photo Frame is a great gift now that it’s nearly 50 percent off</span>
          <span class="news-value-point">💡 如果您正在为这个节日季寻找一件有纪念意义的礼物，亚马逊全新推出的Alexa相框可以让您轻松重温旧照片，而无需自己定期更换相框中的照片</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/040/782.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 11 日消息，外媒 Android Headlines 今日曝光了摩托罗拉下一代耳夹式耳机，可以看到耳机上搭载了摄像头，报道称很可能是为联想 AI 助手 Qira 打造的。外媒表示，更多细节预计将在明年 1 月 6 日的 CES 2027 联想科技创新大会上公布。报道称，摩托罗拉尚未公布这款耳机的名称，从设计来看显然是 Moto Buds Loop 的下一代，外媒猜测命名为 Moto Buds Loop 27，以呼应摩托罗拉近期为 Moto Buds Ultra 27 和 Signature 27 所采用的命名方式。综合IT之家此前报道，在今年的 CES 2026 展会期间，联想推出了全新 AI 助手 Qira。联想将 Qira 定义为一种“环境感知型”（Ambient）" data-title="摩托罗拉首款带摄像头的耳夹式耳机曝光，让 AI 陪用户看世界" data-date="12-11 23:38" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-11 23:38</span>
          <span class="news-item-title">摩托罗拉首款带摄像头的耳夹式耳机曝光，让 AI 陪用户看世界</span>
          <span class="news-value-point">💡 IT之家 12 月 11 日消息，外媒 Android Headlines 今日曝光了摩托罗拉下一代耳夹式耳机，可以看到耳机上搭载了摄像头，报道…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/darts/news/12040/13622714/who-will-win-the-2027-world-darts-championship-have-your-say-with-sky-sports-match-by-match-tournament-predictor" target="_blank" rel="noopener" data-cat="zonghe" data-summary="世界飞镖锦标赛将于周五晚开赛，但谁将赢得备受瞩目的西德·沃德尔奖杯？使用天空体育的逐场比赛预测器发表您的看法。" data-title="Who will win the World Darts Championship? Make your match-by-match predictions" data-date="12-11 23:28" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-11 23:28</span>
          <span class="news-item-title">谁将赢得世界飞镖锦标赛？逐场预测比赛结果</span>
          <span class="news-item-title-en">Who will win the World Darts Championship? Make your match-by-match predictions</span>
          <span class="news-value-point">💡 世界飞镖锦标赛将于周五晚开赛，但谁将赢得备受瞩目的西德·沃德尔奖杯</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-11/10747246.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网广州12月11日电 (记者 孙秋霞)广州环帽峰山高质量发展大会暨山水艺术计划启动仪式11日在白云区帽峰山举行，近百名业界代表齐聚一堂，为打造都市轻度假文旅目的地样板建言献策。" data-title="广州环帽峰山山水艺术计划启幕" data-date="12-11 23:26" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-11 23:26</span>
          <span class="news-item-title">广州环帽峰山山水艺术计划启幕</span>
          <span class="news-value-point">💡 中新网广州12月11日电 (记者 孙秋霞)广州环帽峰山高质量发展大会暨山水艺术计划启动仪式11日在白云区帽峰山举行，近百名业界代表齐聚一堂，为打…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-11/10747244.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网三亚12月11日电 (张月和)当地时间12月10日，联合国旅游组织在阿根廷布宜诺斯艾利斯公布2026年“最佳旅游乡村”名单，三亚市吉阳区博后村成功入选，成为海南省首个获此世界级荣誉的乡村。" data-title="三亚博后村：向世界展示中国热带黎乡的振兴画卷" data-date="12-11 23:25" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-11 23:25</span>
          <span class="news-item-title">三亚博后村：向世界展示中国热带黎乡的振兴画卷</span>
          <span class="news-value-point">💡 中新网三亚12月11日电 (张月和)当地时间12月10日，联合国旅游组织在阿根廷布宜诺斯艾利斯公布2026年“最佳旅游乡村”名单，三亚市吉阳区博…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-11/10747243.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网哈尔滨12月11日电(记者 赵宇航)11日，记者在由中共黑龙江省委宣传部、黑龙江省人民政府新闻办公室举办的“开局起步‘十五五’——奋力谱写中国式现代化黑龙江新篇章”系列主题新闻发布会上获悉，目前，哈尔滨对俄航线达到11条，航线数量居中国首位，构建起中国东北三省与俄罗斯远东地区“2小时”航空出行圈。" data-title="哈尔滨对俄航线达11条 航线数量居中国首位" data-date="12-11 23:24" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-11 23:24</span>
          <span class="news-item-title">哈尔滨对俄航线达11条 航线数量居中国首位</span>
          <span class="news-value-point">💡 中新网哈尔滨12月11日电(记者 赵宇航)11日，记者在由中共黑龙江省委宣传部、黑龙江省人民政府新闻办公室举办的“开局起步‘十五五’——奋力谱写…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-11/10747239.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网南宁12月11日电 (吴练荣 彭定人 许为斌)广西壮族自治区林业局11日介绍，近日，该局组织广西植物研究所、广西林业勘测设计院等单位共同编研的《广西高等植物名录》(以下简称《名录》)正式出版发行。《名录》共收录广西野生高等植物10767种，较2023年的10466种增加301种。" data-title="《广西高等植物名录》出版 广西野生高等植物增至10767种" data-date="12-11 23:21" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-11 23:21</span>
          <span class="news-item-title">《广西高等植物名录》出版 广西野生高等植物增至10767种</span>
          <span class="news-value-point">💡 中新网南宁12月11日电 (吴练荣 彭定人 许为斌)广西壮族自治区林业局11日介绍，近日，该局组织广西植物研究所、广西林业勘测设计院等单位共同编…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-11/10747236.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网哈尔滨12月11日电 (李宁 韩雪)12月11日，黑龙江同江出入境边防检查站民警协同俄方边检部门，完成一名在俄罗斯境内突发脑出血的中国籍旅客跨境转运，为患者回国救治争取了宝贵时间。" data-title="黑龙江同江边检开通生命绿色通道 完成跨境危重旅客转运救治" data-date="12-11 23:17" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-11 23:17</span>
          <span class="news-item-title">黑龙江同江边检开通生命绿色通道 完成跨境危重旅客转运救治</span>
          <span class="news-value-point">💡 中新网哈尔滨12月11日电 (李宁 韩雪)12月11日，黑龙江同江出入境边防检查站民警协同俄方边检部门，完成一名在俄罗斯境内突发脑出血的中国籍旅…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-11/10747233.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网东京12月11日电 (记者 朱晨曦)据日本气象厅消息，当地时间11日21时58分(北京时间11日20时58分)，日本浦河近海地区发生5.0级地震。" data-title="日本浦河近海地区发生5.0级地震" data-date="12-11 23:16" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-11 23:16</span>
          <span class="news-item-title">日本浦河近海地区发生5.0级地震</span>
          <span class="news-value-point">💡 中新网东京12月11日电 (记者 朱晨曦)据日本气象厅消息，当地时间11日21时58分(北京时间11日20时58分)，日本浦河近海地区发生5.0…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-11/10747225.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网福州12月11日电 (陈俊桥)以“融台一家亲·同心话团圆”为主题的福清市婚姻家庭暨在融台胞迎新联谊活动11日在福州福清市台商会馆举行。" data-title="福清市婚姻家庭暨在融台胞迎新联谊活动在福清举行" data-date="12-11 23:11" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-11 23:11</span>
          <span class="news-item-title">福清市婚姻家庭暨在融台胞迎新联谊活动在福清举行</span>
          <span class="news-value-point">💡 中新网福州12月11日电 (陈俊桥)以“融台一家亲·同心话团圆”为主题的福清市婚姻家庭暨在融台胞迎新联谊活动11日在福州福清市台商会馆举行</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-12 01:15（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
