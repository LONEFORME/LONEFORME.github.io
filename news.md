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
      <span>2026-12-23 23:02 抓取更新</span>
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
        <span class="channel-count">57</span>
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
        <span class="channel-count">12</span>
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
  <div class="ov-item"><span class="ov-num">57</span><span class="ov-label">今日动态</span></div>
  <div class="ov-item"><span class="ov-num">7</span><span class="ov-label">独立信源</span></div>
  <div class="ov-item"><span class="ov-num">4</span><span class="ov-label">覆盖频道</span></div>
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×23 · IT之家×10</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.chinanews.com.cn/gj/2026/12-23/10753825.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="编者按：" data-title="记者世界·2026丨危险的油门" data-date="12-23 22:40" data-source="中国新闻网">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
        <span class="hero-featured-date">🕒 12-23 22:40</span>
      </div>
      <h2 class="hero-featured-title">记者世界·2026丨危险的油门</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/custom-ai-chips-projected-to-outsell-gpus-in-2027-how-ai-agents-threaten-nvidias-cuda-moat-why-hyperscalers-are-building-their-own-silicon-and-the-risk-of-going-custom" target="_blank" rel="noopener" data-cat="keji" data-summary="定制芯片的普及将如何影响未来的人工智能和 HPC 市场？我们还将探讨专用 GPU 的未来。" data-title="Custom AI chips projected to outsell GPUs in 2027 — how AI agents threaten Nvidia’s CUDA moat, why hyperscalers are building their own silicon, and the risk of going custom" data-date="12-23 23:00" data-source="Tom's Hardware">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
      </div>
      <p class="hero-sub-title">定制AI芯片预计将在2027年销量超过GPU——AI代理如何威胁英伟达的CUDA护城河，超大规模企业为何要打造自己的芯片，以及采用定制芯片的风险</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/football/live-blog/11661/13025501/liverpool-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Liverpool latest: Iraola says Ngumoha not unsettled by Bayern interest" data-title="Liverpool latest: Iraola says Ngumoha not unsettled by Bayern interest" data-date="12-23 22:55" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">利物浦最新消息：伊拉奥拉表示恩古莫哈并未因拜仁的兴趣而心烦意乱</p>
    </a>
    <a class="hero-sub-card" href="https://www.theverge.com/entertainment/1058313/werwulf-review-robert-eggers" target="_blank" rel="noopener" data-cat="zonghe" data-summary="在过去十年里，罗伯特·艾格斯（Robert Eggers）已稳固确立了自己在深挖恐怖片类型根源的混乱恐怖片领域的首选导演地位，无论是《女巫》（The Witch）中的哥特式民间传说，还是对《诺斯费拉图》（Nosferatu）的精妙重塑。" data-title="Werwulf is Robert Eggers’ nastiest nightmare yet" data-date="12-23 23:00" data-source="The Verge">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-theverge">🌐 The Verge</span>
      </div>
      <p class="hero-sub-title">《狼人》是罗伯特·艾格斯迄今为止最可怕的噩梦</p>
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
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-23/10753825.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="编者按：" data-title="记者世界·2026丨危险的油门" data-date="12-23 22:40" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-23 22:40</span>
          <span class="news-item-title">记者世界·2026丨危险的油门</span>
          <span class="news-value-point">💡 编者按：</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-23/10753770.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网兰州12月23日电 (刘薛梅 缪宇翔)甘肃是打好“三北”工程攻坚战和科学推进国土绿化的主战场，“十四五”期间，全省累计完成林草沙综合治理6930万亩，连续5年稳居全国前列。" data-title="甘肃以林草织锦绣" data-date="12-23 22:16" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-23 22:16</span>
          <span class="news-item-title">甘肃以林草织锦绣</span>
          <span class="news-value-point">💡 中新网兰州12月23日电 (刘薛梅 缪宇翔)甘肃是打好“三北”工程攻坚战和科学推进国土绿化的主战场，“十四五”期间，全省累计完成林草沙综合治理6…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-23/10753760.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网绍兴12月23日电(项菁)同样一条河，科研人员看到的是一串水质指标，老百姓记住的却是童年戏水的那条河。水生态文明怎样从实验室走向大众，从治理成效变成人人记得住的故事？" data-title="跨界对话：水生态故事怎样讲给大众听？" data-date="12-23 22:13" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-23 22:13</span>
          <span class="news-item-title">跨界对话：水生态故事怎样讲给大众听？</span>
          <span class="news-value-point">💡 中新网绍兴12月23日电(项菁)同样一条河，科研人员看到的是一串水质指标，老百姓记住的却是童年戏水的那条河</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-23/10753756.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网西宁12月23日电(李隽)“统筹保护与利用，不是简单的‘一边保、一边用’，而是要把保护要求贯穿利用全链条，把利用效益反哺保护长效化，构建双向赋能、共生共赢格局。”青海省自然资源厅党组书记、厅长谢宝恩23日在该省“开局起步‘十五五’”主题系列新闻发布会自然资源发展专场发布会上说。" data-title="青海：自然资源保护利用将实现全链条和长效化" data-date="12-23 22:11" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-23 22:11</span>
          <span class="news-item-title">青海：自然资源保护利用将实现全链条和长效化</span>
          <span class="news-value-point">💡 中新网西宁12月23日电(李隽)“统筹保护与利用，不是简单的‘一边保、一边用’，而是要把保护要求贯穿利用全链条，把利用效益反哺保护长效化，构建双…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-23/10753777.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网绍兴12月23日电 (钱晨菲)江南多水，人们多流连于河湖清波，却容易忽略：守护这一汪清水的屏障，藏在连绵山林之中。" data-title="一汪清水背后，山林何以成为“水盾”" data-date="12-23 22:10" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-23 22:10</span>
          <span class="news-item-title">一汪清水背后，山林何以成为“水盾”</span>
          <span class="news-value-point">💡 中新网绍兴12月23日电 (钱晨菲)江南多水，人们多流连于河湖清波，却容易忽略：守护这一汪清水的屏障，藏在连绵山林之中</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-23/10753720.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月23日电 (徐雪莹 王朝东)国务院台办23日在北京举行例行新闻发布会，发言人张晗就美国总统特朗普近期涉台表态等热点答记者问。" data-title="国台办回应特朗普近期涉台表态等热点" data-date="12-23 22:09" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-23 22:09</span>
          <span class="news-item-title">国台办回应特朗普近期涉台表态等热点</span>
          <span class="news-value-point">💡 中新社北京12月23日电 (徐雪莹 王朝东)国务院台办23日在北京举行例行新闻发布会，发言人张晗就美国总统特朗普近期涉台表态等热点答记者问</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-23/10753706.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网诸暨12月23日电(记者 王逸飞)23日，水脉生态影像传播高峰对话在浙江诸暨举行。中国环境新闻工作者协会主席，生态环境部宣教司原司长、新闻发言人刘友宾作《推进生态文明国际传播》主旨演讲时表示，做好生态文明国际传播，一定要主动融入国际环境主流叙事、持续放大“中国声量”。" data-title="中国环境记协主席刘友宾：深度融入国际环境主流叙事" data-date="12-23 22:03" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-23 22:03</span>
          <span class="news-item-title">中国环境记协主席刘友宾：深度融入国际环境主流叙事</span>
          <span class="news-value-point">💡 中新网诸暨12月23日电(记者 王逸飞)23日，水脉生态影像传播高峰对话在浙江诸暨举行</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-23/10753813.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社阿斯塔纳12月23日电 比什凯克消息：吉尔吉斯斯坦中央选举委员会当地时间23日宣布，该国总统选举竞选活动当天正式启动。包括现任总统扎帕罗夫在内的9名候选人获准参选。" data-title="吉尔吉斯斯坦总统选举竞选活动启动 扎帕罗夫等9人参选" data-date="12-23 21:59" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-23 21:59</span>
          <span class="news-item-title">吉尔吉斯斯坦总统选举竞选活动启动 扎帕罗夫等9人参选</span>
          <span class="news-value-point">💡 中新社阿斯塔纳12月23日电 比什凯克消息：吉尔吉斯斯坦中央选举委员会当地时间23日宣布，该国总统选举竞选活动当天正式启动</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-23/10753790.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社吉隆坡12月23日电 (记者 刘育英)马来西亚马来民族统一机构(巫统)副主席兼国防部长穆罕默德·哈立德·努尔丁23日宣布，将于24日辞去国防部长职务，他同时明确拒绝接受副总理任命。" data-title="马来西亚国防部长宣布将辞职" data-date="12-23 21:58" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-23 21:58</span>
          <span class="news-item-title">马来西亚国防部长宣布将辞职</span>
          <span class="news-value-point">💡 中新社吉隆坡12月23日电 (记者 刘育英)马来西亚马来民族统一机构(巫统)副主席兼国防部长穆罕默德·哈立德·努尔丁23日宣布，将于24日辞去国…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/article/venezuela-government-us-trump.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="在一次美国突袭行动俘虏委内瑞拉总统近一年后，特朗普政府掌控着该国的主要决策权和大部分石油收入。" data-title="Here’s How the United States Is Ruling Venezuela" data-date="12-23 21:52" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-23 21:52</span>
          <span class="news-item-title">美国是如何统治委内瑞拉的</span>
          <span class="news-item-title-en">Here’s How the United States Is Ruling Venezuela</span>
          <span class="news-value-point">💡 在一次美国突袭行动俘虏委内瑞拉总统近一年后，特朗普政府掌控着该国的主要决策权和大部分石油收入</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/23/us/politics/venezuela-trump-maduro-rodriguez-oil.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="美国推翻尼古拉斯·马杜罗一年后，委内瑞拉的政治未来正在华盛顿被塑造。特朗普总统将该国的民主派反对派晾在一边，转而支持一位愿意满足其要求的未经选举产生的领导人。" data-title="The U.S. Takeover of Venezuela: Backroom Deals and Democracy Deferred" data-date="12-23 19:00" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-23 19:00</span>
          <span class="news-item-title">美国对委内瑞拉的接管：幕后交易与民主延宕</span>
          <span class="news-item-title-en">The U.S. Takeover of Venezuela: Backroom Deals and Democracy Deferred</span>
          <span class="news-value-point">💡 美国推翻尼古拉斯·马杜罗一年后，委内瑞拉的政治未来正在华盛顿被塑造</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/23/world/middleeast/eisenkot-israel-trump-mar-a-lago.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="加迪·艾森科特总理与特朗普总统的首次面对面会晤展示了一种有别于其前任本雅明·内塔尼亚胡的处事方式。" data-title="Eisenkot Strikes a New Tone to Reset Israel’s Relationship With the U.S." data-date="12-23 18:50" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-23 18:50</span>
          <span class="news-item-title">艾森科特采取新态度，以重塑以色列与美国的关系</span>
          <span class="news-item-title-en">Eisenkot Strikes a New Tone to Reset Israel’s Relationship With the U.S.</span>
          <span class="news-value-point">💡 加迪·艾森科特总理与特朗普总统的首次面对面会晤展示了一种有别于其前任本雅明·内塔尼亚胡的处事方式</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-23/10753635.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月23日电 综合消息：巴基斯坦军方当地时间23日对阿富汗境内的“巴基斯坦塔利班”目标发动空袭，巴方称打死19名“恐怖分子”。阿富汗方面表示，此次空袭造成30多名平民伤亡。" data-title="巴基斯坦空袭阿富汗境内“恐怖分子” 阿方称有平民伤亡" data-date="12-23 17:33" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-23 17:33</span>
          <span class="news-item-title">巴基斯坦空袭阿富汗境内“恐怖分子” 阿方称有平民伤亡</span>
          <span class="news-value-point">💡 中新社北京12月23日电 综合消息：巴基斯坦军方当地时间23日对阿富汗境内的“巴基斯坦塔利班”目标发动空袭，巴方称打死19名“恐怖分子”</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-23/10753628.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="乌克兰总统泽连斯基12月23日表示，俄罗斯对乌克兰的大规模袭击仍在持续。从22日晚开始，俄军分多个波次发动袭击，基辅市及基辅州、第聂伯罗彼得罗夫斯克州、波尔塔瓦州、切尔卡瑟州等地遭到攻击，已有人员死亡。" data-title="泽连斯基：俄军对乌克兰发动大规模袭击" data-date="12-23 17:02" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-23 17:02</span>
          <span class="news-item-title">泽连斯基：俄军对乌克兰发动大规模袭击</span>
          <span class="news-value-point">💡 乌克兰总统泽连斯基12月23日表示，俄罗斯对乌克兰的大规模袭击仍在持续</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-23/10753523.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="本报讯：中共中央批准，汤勇同志任重庆市委委员、常委。" data-title="中共中央批准 汤勇同志任重庆市委委员、常委" data-date="12-23 15:49" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-23 15:49</span>
          <span class="news-item-title">中共中央批准 汤勇同志任重庆市委委员、常委</span>
          <span class="news-value-point">💡 本报讯：中共中央批准，汤勇同志任重庆市委委员、常委</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/custom-ai-chips-projected-to-outsell-gpus-in-2027-how-ai-agents-threaten-nvidias-cuda-moat-why-hyperscalers-are-building-their-own-silicon-and-the-risk-of-going-custom" target="_blank" rel="noopener" data-cat="keji" data-summary="定制芯片的普及将如何影响未来的人工智能和 HPC 市场？我们还将探讨专用 GPU 的未来。" data-title="Custom AI chips projected to outsell GPUs in 2027 — how AI agents threaten Nvidia’s CUDA moat, why hyperscalers are building their own silicon, and the risk of going custom" data-date="12-23 23:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-23 23:00</span>
          <span class="news-item-title">定制AI芯片预计将在2027年销量超过GPU——AI代理如何威胁英伟达的CUDA护城河，超大规模企业为何要打造自己的芯片，以及采用定制芯片的风险</span>
          <span class="news-item-title-en">Custom AI chips projected to outsell GPUs in 2027 — how AI agents threaten Nvidia’s CUDA moat, why hyperscalers are building their own silicon, and the risk of going custom</span>
          <span class="news-value-point">💡 定制芯片的普及将如何影响未来的人工智能和 HPC 市场</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/046/591.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 23 日消息，Reddit 用户 u/M4RKJORDAN 近日发文称，他的技嘉 AORUS 15 XE4 游戏本在合盖待机一晚上后过热，键盘甚至都直接变形。据该用户所述，他的笔记本合盖后本应处于待机状态，可是第二天一早他发现电脑严重受损，CPU / GPU 热管上方的几十个键帽直接被烤变形了。并且他看到笔记本损坏时，主板的电源指示灯仍然亮着，这证明系统在温度失控的情况下仍保持通电，没有触发过热保护机制。同时，这台笔记本的电池表面完全平整，没有鼓包或损坏。所有熔化现象都集中在热管正上方的键盘区域，掌托和电池所在区域完好无损。该用户称事发时他还在房间里睡觉，这台笔记本带来了严重的火灾隐患。此外这台笔记本已经过保，但该用户还是向技嘉提交了售后工单，希望他们的工程团队能够检测设" data-title="技嘉 AORUS 游戏本待机过热致键盘变形，用户质疑过热保护机制失效" data-date="12-23 22:48" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-23 22:48</span>
          <span class="news-item-title">技嘉 AORUS 游戏本待机过热致键盘变形，用户质疑过热保护机制失效</span>
          <span class="news-value-point">💡 IT之家 12 月 23 日消息，Reddit 用户 u/M4RKJORDAN 近日发文称，他的技嘉 AORUS 15 XE4 游戏本在合盖待机…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/gpu-drivers/community-made-noexcuse-mod-brings-6x-ml-multi-frame-generation-and-rx-9000-upscaling-to-amd-rx-6000-and-7000-gpus-works-on-rx-9000-cards-too" target="_blank" rel="noopener" data-cat="keji" data-summary="NoExcuse-FG 升频器为 AMD 7000 和 6000 系列显卡带来高达 6 倍的 ML 驱动多帧生成——SR 版本还升级了 FSR 升频" data-title="Community-made NoExcuse mod brings 6x ML multi-frame generation and RX 9000 upscaling to AMD RX 6000 and 7000 GPUs — works on RX 9000 cards too" data-date="12-23 22:30" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-23 22:30</span>
          <span class="news-item-title">社区开发的 NoExcuse 模组为 AMD RX 6000 和 7000 系列 GPU 带来了 6x ML 多帧生成和 RX 9000 级超分功能——同样适用于 RX 9000 系列显卡</span>
          <span class="news-item-title-en">Community-made NoExcuse mod brings 6x ML multi-frame generation and RX 9000 upscaling to AMD RX 6000 and 7000 GPUs — works on RX 9000 cards too</span>
          <span class="news-value-point">💡 NoExcuse-FG 升频器为 AMD 7000 和 6000 系列显卡带来高达 6 倍的 ML 驱动多帧生成——SR 版本还升级了 FSR …</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/046/585.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 23 日消息，Android Headlines 于当地时间 12 月 23 日曝光了 Nothing 旗下首款 C 系列机型 Nothing Phone (4c)。这是一款面向印度市场的入门级手机，预计于新年期间发布（预计在圣诞节后开启预热，正式发布则定于 12 月下旬至 1 月上旬之间）。IT之家获悉，C 系列定位比今年推出的 B 系列更加亲民（价格更低），Nothing Phone (4c) 将成为 Nothing 旗下首款既没有透明后盖，也不具备背部灯光设计的手机。Nothing Phone (4c) 采用聚碳酸酯边框和后盖，配备平面 LCD 屏幕。消息人士透露，该机型的存储容量最高为 128GB。该媒体预计该机将配备 5000 万像素主摄、联发科天玑 6000" data-title="Nothing 首款 C 系列手机 Phone (4c) 曝光：采用聚碳酸酯机身与 LCD 屏" data-date="12-23 22:14" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-23 22:14</span>
          <span class="news-item-title">Nothing 首款 C 系列手机 Phone (4c) 曝光：采用聚碳酸酯机身与 LCD 屏</span>
          <span class="news-value-point">💡 IT之家 12 月 23 日消息，Android Headlines 于当地时间 12 月 23 日曝光了 Nothing 旗下首款 C 系列机…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/046/584.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 23 日消息，得益于华为工程师 Luo Gengkun 最新提交的代码，AMD EPYC 服务器处理器有望从 Linux 7.5 内核调度器更新中获得更多额外性能提升。最新合并到 Linux 7.5 的开发分支，其中有一项针对缓存感知调度（Cache Aware Scheduling，CAS）的优化，在 Valkey 服务器测试中进一步降低了 p99 延迟，并在 Hackbench 调度器基准测试中取得最高 19.8% 的性能提升。缓存感知调度技术从 Linux 7.2 开始引入，其主要目标是将同一进程的线程尽可能安排到共享末级缓存（LLC）的 CPU 核心上运行，从而减少缓存未命中和缓存数据迁移带来的开销。此次 Linux 7.5 的改进重点在于降低 task_cach" data-title="华为工程师助力 Linux 7.5 优化，进一步降低 AMD EPYC 服务器延迟" data-date="12-23 22:11" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-23 22:11</span>
          <span class="news-item-title">华为工程师助力 Linux 7.5 优化，进一步降低 AMD EPYC 服务器延迟</span>
          <span class="news-value-point">💡 IT之家 12 月 23 日消息，得益于华为工程师 Luo Gengkun 最新提交的代码，AMD EPYC 服务器处理器有望从 Linux 7…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-23/10753718.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="中新社拉萨12月23日电 (记者 贡桑拉姆)记者23日从西藏大学获悉，西藏大学与北京智谱华章科技有限公司联合研发的“阳光清言V1.0”迎来全新版本升级，研发完成阳光清言V1.0-flash版本。" data-title="首个藏语底层全链路适配大模型新版完成研发" data-date="12-23 22:08" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-23 22:08</span>
          <span class="news-item-title">首个藏语底层全链路适配大模型新版完成研发</span>
          <span class="news-value-point">💡 中新社拉萨12月23日电 (记者 贡桑拉姆)记者23日从西藏大学获悉，西藏大学与北京智谱华章科技有限公司联合研发的“阳光清言V1.0”迎来全新版…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/046/582.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 23 日消息，前英特尔 CEO 帕特 · 基辛格 12 月 16 日在 Semafor《Future Proof》播客节目中谈及中国半导体产业的发展时，提到了自由电子激光器（FEL）技术。他指出，中国企业很明白短期内难以追赶现有 EUV 光刻技术，因此可能通过新技术实现跨越式发展，并以中国自由电子激光器相关研究近年不再公开发表进展为例，表达了对这一技术路线的关注。不过，FEL 并非传统意义上直接取代 EUV 光刻机的整机方案，而是一种可能用于改进 EUV 光源的技术路线。自由电子激光器是一种利用加速电子产生高强度光束的装置，其技术基础与粒子加速器密切相关。与目前主流 EUV 光刻机采用的激光产生等离子体（LPP）光源不同，FEL 方案试图通过自由电子激光直接产生所需的极紫" data-title="前英特尔 CEO 基辛格谈中国半导体技术突破，提及自由电子激光器 FEL 路线" data-date="12-23 22:02" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-23 22:02</span>
          <span class="news-item-title">前英特尔 CEO 基辛格谈中国半导体技术突破，提及自由电子激光器 FEL 路线</span>
          <span class="news-value-point">💡 IT之家 12 月 23 日消息，前英特尔 CEO 帕特 · 基辛格 12 月 16 日在 Semafor《Future Proof》播客节目中…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/semiconductors/samsungs-semiconductor-employees-get-a-100-percent-bonus-on-base-salary-for-h2-2026-alongside-usd340-000-payouts-previous-bonus-payouts-reduced-productivity-in-other-samsung-electronics-divisions" target="_blank" rel="noopener" data-cat="keji" data-summary="三星电子将向半导体工人发放2026年下半年最高可达其基本工资100%的绩效奖金。这不包括工会成员5月份批准的三星利润分享计划。三星设备部门的员工" data-title="Samsung&#39;s semiconductor employees get a 100% bonus on base salary for H2 2026 alongside $340,000 payouts — previous bonus payouts reduced productivity in other Samsung Electronics divisions" data-date="12-23 22:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-23 22:00</span>
          <span class="news-item-title">三星半导体部门的员工将在2026年下半年获得相当于基本工资100%的奖金，以及34万美元的奖金——此前发放的奖金导致三星电子其他部门的生产力下降。</span>
          <span class="news-item-title-en">Samsung's semiconductor employees get a 100% bonus on base salary for H2 2026 alongside $340,000 payouts — previous bonus payouts reduced productivity in other Samsung Electronics divisions</span>
          <span class="news-value-point">💡 三星电子将向半导体工人发放2026年下半年最高可达其基本工资100%的绩效奖金</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/software/linux/latest-steamos-preview-makes-nvidia-gpus-workable-at-last-near-stable-support-comes-with-the-caveat-of-an-awkward-installation-process" target="_blank" rel="noopener" data-cat="keji" data-summary="Valve将SteamOS 3.10.2称为“小更新”，但Reddit用户表示，它解锁了接近稳定的Nvidia GPU支持，且不需要任何黑客式变通方案。这是朝着Valve今年早些时候承诺的开箱即用“绿色阵营”支持迈出的重要一步。" data-title="Latest SteamOS preview makes Nvidia GPUs workable at last — near-stable support comes with the caveat of an awkward installation process" data-date="12-23 21:18" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-23 21:18</span>
          <span class="news-item-title">最新的SteamOS预览版终于让Nvidia显卡能够正常工作——近乎稳定的支持伴随着一个笨拙的安装过程的警告。</span>
          <span class="news-item-title-en">Latest SteamOS preview makes Nvidia GPUs workable at last — near-stable support comes with the caveat of an awkward installation process</span>
          <span class="news-value-point">💡 Valve将SteamOS 3.10.2称为“小更新”，但Reddit用户表示，它解锁了接近稳定的Nvidia GPU支持，且不需要任何黑客式变…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/save-usd456-on-a-new-pc-build-with-32gb-of-memory-with-this-bundle-ddr5-6000-ram-amd-ryzen-7-9800x3d-and-msi-mag-b850-tomahawk-for-usd849" target="_blank" rel="noopener" data-cat="keji" data-summary="只需849美元，即可通过百思买套装获得一台功能强大的全新游戏电脑" data-title="Save $456 on a new PC build with 32GB of memory with this bundle — DDR5-6000 RAM, AMD Ryzen 7 9800X3D and MSI MAG B850 Tomahawk for $849" data-date="12-23 20:50" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-23 20:50</span>
          <span class="news-item-title">购买此套装，可节省 456 美元，打造一台配备 32GB 内存的新电脑——DDR5-6000 内存、AMD Ryzen 7 9800X3D 和 MSI MAG B850 Tomahawk，仅需 849 美元</span>
          <span class="news-item-title-en">Save $456 on a new PC build with 32GB of memory with this bundle — DDR5-6000 RAM, AMD Ryzen 7 9800X3D and MSI MAG B850 Tomahawk for $849</span>
          <span class="news-value-point">💡 只需849美元，即可通过百思买套装获得一台功能强大的全新游戏电脑</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/gadgets/1061905/violet-phone-vibe-code-ai-apps-os" target="_blank" rel="noopener" data-cat="keji" data-summary="使用人工智能来编写自己的定制应用程序正在慢慢兴起，现在有一款手机可以让您通过Vibe-Code编写其几乎所有软件。Immortal Protocols推出的99美元Violet Phone旨在为现有操作系统提供替代方案。" data-title="This $99 phone has a vibe" data-date="12-23 18:39" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-23 18:39</span>
          <span class="news-item-title">这款99美元的手机很有感觉</span>
          <span class="news-item-title-en">This $99 phone has a vibe</span>
          <span class="news-value-point">💡 使用人工智能来编写自己的定制应用程序正在慢慢兴起，现在有一款手机可以让您通过Vibe-Code编写其几乎所有软件</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/519067.html" target="_blank" rel="noopener" data-cat="keji" data-summary="TensorAxiom 探索物理 AI 全新的 Scaling 方向，在 12 个领域的 30 项仿真任务中达到工业级精度" data-title="物原科技发布 TensorAxiom，推动工业仿真迈入通用物理基础模型时代" data-date="12-23 18:32" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-23 18:32</span>
          <span class="news-item-title">物原科技发布 TensorAxiom，推动工业仿真迈入通用物理基础模型时代</span>
          <span class="news-value-point">💡 TensorAxiom 探索物理 AI 全新的 Scaling 方向，在 12 个领域的 30 项仿真任务中达到工业级精度</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/046/341.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 23 日消息，LM Studio 现已在苹果 iOS 平台推出 AI 智能体应用 Bionic，用户可使用 iPhone 或 iPad 远程调用电脑的智能体。IT之家注意到，该应用采用 LM Studio 的 LM Link，使用 Swift 原生开发，针对 iPhone、iPhone Duo 和 iPad 优化界面，并具备 Tailscale 提供技术支持的后量子端到端加密技术，保障远程连接安全。功能方面，用户可以先在 Mac 或 Windows 电脑上启动 Bionic 并打开远程访问，然后就可以在手机上远程使用电脑的算力，处理各种任务。此外，用户还可以选择云端 AI 模型，订阅 Bionic Pro 后还可调用 OpenAI GPT 和 Anthropic Clau" data-title="LM Studio 为苹果 iPhone / iPad 带来 AI 智能体应用 Bionic，支持远程调用电脑算力、本地部署" data-date="12-23 15:41" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-23 15:41</span>
          <span class="news-item-title">LM Studio 为苹果 iPhone / iPad 带来 AI 智能体应用 Bionic，支持远程调用电脑算力、本地部署</span>
          <span class="news-value-point">💡 IT之家 12 月 23 日消息，LM Studio 现已在苹果 iOS 平台推出 AI 智能体应用 Bionic，用户可使用 iPhone 或…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/046/302.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 23 日消息，Anthropic 昨天（22 日）发布了 Claude Opus 5.6 和 Sonnet 5.6 两款模型，在多项任务上的能力有所提升，其中 3D 渲染和科学研究表现尤为突出。微软随即宣布将两款最新模型引入 Copilot，与此前接入的 OpenAI GPT-6.3 Astra 一样，供用户选择使用。目前，Claude Opus 5.6 和 Sonnet 5.6 已覆盖 Copilot Cowork、Copilot Studio、Copilot Chat，以及 Word、Excel 和 PowerPoint 等 Office 应用，均已通过公司的负责任 AI 标准审核，符合面向公众开放的安全要求。两款新模型重点提升了编程、法律事务等专业工作能力，在相关基" data-title="微软 Copilot 接入 Claude Opus / Sonnet 5.6 模型，Office 应用内也能用" data-date="12-23 15:27" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-23 15:27</span>
          <span class="news-item-title">微软 Copilot 接入 Claude Opus / Sonnet 5.6 模型，Office 应用内也能用</span>
          <span class="news-value-point">💡 IT之家 12 月 23 日消息，Anthropic 昨天（22 日）发布了 Claude Opus 5.6 和 Sonnet 5.6 两款模型…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-23/10753508.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="中新网北京12月23日电 (记者 曾玥)中国外交部发言人郭嘉昆23日主持例行记者会。" data-title="特朗普称仍在考虑是否否决美国输华芯片法案 中方回应" data-date="12-23 15:26" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-23 15:26</span>
          <span class="news-item-title">特朗普称仍在考虑是否否决美国输华芯片法案 中方回应</span>
          <span class="news-value-point">💡 中新网北京12月23日电 (记者 曾玥)中国外交部发言人郭嘉昆23日主持例行记者会</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">12 条</span>
    </div>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025501/liverpool-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Liverpool latest: Iraola says Ngumoha not unsettled by Bayern interest" data-title="Liverpool latest: Iraola says Ngumoha not unsettled by Bayern interest" data-date="12-23 22:55" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-23 22:55</span>
          <span class="news-item-title">利物浦最新消息：伊拉奥拉表示恩古莫哈并未因拜仁的兴趣而心烦意乱</span>
          <span class="news-item-title-en">Liverpool latest: Iraola says Ngumoha not unsettled by Bayern interest</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025486/arsenal-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Arsenal latest: Could Saka return this weekend?" data-title="Arsenal latest: Could Saka return this weekend?" data-date="12-23 20:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-23 20:00</span>
          <span class="news-item-title">阿森纳最新消息：萨卡本周末能否回归？</span>
          <span class="news-item-title-en">Arsenal latest: Could Saka return this weekend?</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13627042/man-citys-nico-oreilly-agrees-contract-extension-as-appeal-verdict-looms-in-case-against-premier-league" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="自俱乐部被认定违反英超联赛超过100条财务规则以来，尼科·奥莱利已成为首位同意续签新合同的曼城球员。" data-title="O&#39;Reilly agrees contract extension as Man City appeal verdict looms" data-date="12-23 18:44" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-23 18:44</span>
          <span class="news-item-title">随着曼城对判决提出上诉，奥莱利同意延长合同</span>
          <span class="news-item-title-en">O'Reilly agrees contract extension as Man City appeal verdict looms</span>
          <span class="news-value-point">💡 自俱乐部被认定违反英超联赛超过100条财务规则以来，尼科·奥莱利已成为首位同意续签新合同的曼城球员</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13627042/man-citys-nico-oreilly-agrees-contract-extension-as-appeal-verdict-looms-in-case-against-premier-league" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="自俱乐部被认定违反英超联赛超过100条财务规则以来，尼科·奥莱利已成为首位同意续签新合同的曼城球员。" data-title="O&#39;Reilly agrees contract extension as Man City appeal verdict looms" data-date="12-23 18:44" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-23 18:44</span>
          <span class="news-item-title">随着曼城对判决提出上诉，奥莱利同意延长合同</span>
          <span class="news-item-title-en">O'Reilly agrees contract extension as Man City appeal verdict looms</span>
          <span class="news-value-point">💡 自俱乐部被认定违反英超联赛超过100条财务规则以来，尼科·奥莱利已成为首位同意续签新合同的曼城球员</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025499/man-city-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Man City latest: Maresca defends Donnarumma again after error against Hull" data-title="Man City latest: Maresca defends Donnarumma again after error against Hull" data-date="12-23 18:15" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-23 18:15</span>
          <span class="news-item-title">曼城最新消息：马雷斯卡在多纳鲁马对阵赫尔城时犯错后再次为他辩护</span>
          <span class="news-item-title-en">Man City latest: Maresca defends Donnarumma again after error against Hull</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-23/10753607.shtml" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="中新网12月23日电 据英国广播公司(BBC)等外媒报道，当地时间12月22日，阿根廷一法院公布了足球名宿迭戈·马拉多纳死亡案件6名被告的判罚。" data-title="马拉多纳死亡案宣判：6名医护人员获刑 最高被判10年" data-date="12-23 16:44" data-source="中国新闻网">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-23 16:44</span>
          <span class="news-item-title">马拉多纳死亡案宣判：6名医护人员获刑 最高被判10年</span>
          <span class="news-value-point">💡 中新网12月23日电 据英国广播公司(BBC)等外媒报道，当地时间12月22日，阿根廷一法院公布了足球名宿迭戈·马拉多纳死亡案件6名被告的判罚</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/046/342.htm" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="IT之家 12 月 23 日消息，微软今天（12 月 23 日）发布安全公告（编号 MC1603750），指出 iOS 27 版“连接助手”（Connectivity Assist）存在功能缺陷，可能导致 Microsoft Defender for Endpoint（MDE）的网页防护（Web Protection）功能失效。IT之家注：“连接助手”（Connectivity Assist）是 iOS 27 中的一项网络功能，在 Wi-Fi 连接较弱情况下，会在有蜂窝数据可用的情况下，用蜂窝数据补充 Wi-Fi 连接。在安全公告中，微软称由于该功能存在缺陷，导致 MDE 的网页防护功能失效，本应被拦截的受限网站也能实现打开。微软指出，这不仅会让用户绕过企业设定的访问限制，还会给钓鱼、诈骗类" data-title="微软提醒 iOS 27 版连接助手存在缺陷，员工可访问被禁网站" data-date="12-23 15:42" data-source="IT之家">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-23 15:42</span>
          <span class="news-item-title">微软提醒 iOS 27 版连接助手存在缺陷，员工可访问被禁网站</span>
          <span class="news-value-point">💡 IT之家 12 月 23 日消息，微软今天（12 月 23 日）发布安全公告（编号 MC1603750），指出 iOS 27 版“连接助手”（C…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13626869/premier-league-predictions-jones-knows-best-bets-manchester-united-vs-nottingham-forest-crystal-palace-vs-arsenal-and-more" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="我们的顶级投注顾问刘易斯·琼斯（又名Jones Knows）提供他对英超联赛的分析和投注见解。" data-title="PL Predictions: How will your team fare on Boxing Day?" data-date="12-23 03:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-23 03:00</span>
          <span class="news-item-title">英超预测：您的球队在节礼日表现如何？</span>
          <span class="news-item-title-en">PL Predictions: How will your team fare on Boxing Day?</span>
          <span class="news-value-point">💡 我们的顶级投注顾问刘易斯·琼斯（又名Jones Knows）提供他对英超联赛的分析和投注见解</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13626862/sam-kerr-chelseas-joint-record-womens-goalscorer-rejoins-on-three-and-a-half-year-deal" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="萨姆·克尔将于 1 月份从哥谭足球俱乐部重返切尔西，签约三年半。" data-title="Club legend Kerr to rejoin Chelsea Women" data-date="12-23 00:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-23 00:30</span>
          <span class="news-item-title">俱乐部传奇人物科尔将重返切尔西女足</span>
          <span class="news-item-title-en">Club legend Kerr to rejoin Chelsea Women</span>
          <span class="news-value-point">💡 萨姆·克尔将于 1 月份从哥谭足球俱乐部重返切尔西，签约三年半</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13626432/premier-league-fixtures-on-sky-sports-arsenal-vs-liverpool-and-man-utd-vs-arsenal-among-live-games" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="阿森纳与利物浦和曼联的强强对决是2月份英超联赛中将在天空体育频道直播的比赛之一。" data-title="Arsenal&#39;s clashes with Man Utd and Liverpool among games live on Sky in February" data-date="12-23 00:15" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-23 00:15</span>
          <span class="news-item-title">2月份，阿森纳与曼联和利物浦的对决将在天空体育频道（Sky）直播</span>
          <span class="news-item-title-en">Arsenal's clashes with Man Utd and Liverpool among games live on Sky in February</span>
          <span class="news-value-point">💡 阿森纳与利物浦和曼联的强强对决是2月份英超联赛中将在天空体育频道直播的比赛之一</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13626432/premier-league-fixtures-on-sky-sports-arsenal-vs-liverpool-and-man-utd-vs-arsenal-among-live-games" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="阿森纳与利物浦和曼联的强强对决是2月份英超联赛中将在天空体育频道直播的比赛之一。" data-title="Arsenal&#39;s clashes with Man Utd and Liverpool among games live on Sky in February" data-date="12-23 00:15" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-23 00:15</span>
          <span class="news-item-title">2月份，阿森纳与曼联和利物浦的对决将在天空体育频道（Sky）直播</span>
          <span class="news-item-title-en">Arsenal's clashes with Man Utd and Liverpool among games live on Sky in February</span>
          <span class="news-value-point">💡 阿森纳与利物浦和曼联的强强对决是2月份英超联赛中将在天空体育频道直播的比赛之一</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13626854/man-utd-transfer-news-ivan-toney-among-striker-targets-as-united-consider-january-move-for-al-ahli-forward" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼联正在考虑在 1 月份签下英格兰前锋伊万·托尼，以期增强球队的进攻实力。" data-title="Man Utd consider Toney move as January striker search intensifies" data-date="12-23 00:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-23 00:00</span>
          <span class="news-item-title">随着 1 月份对前锋的搜寻加剧，曼联正在考虑引进托尼</span>
          <span class="news-item-title-en">Man Utd consider Toney move as January striker search intensifies</span>
          <span class="news-value-point">💡 曼联正在考虑在 1 月份签下英格兰前锋伊万·托尼，以期增强球队的进攻实力</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.theverge.com/entertainment/1058313/werwulf-review-robert-eggers" target="_blank" rel="noopener" data-cat="zonghe" data-summary="在过去十年里，罗伯特·艾格斯（Robert Eggers）已稳固确立了自己在深挖恐怖片类型根源的混乱恐怖片领域的首选导演地位，无论是《女巫》（The Witch）中的哥特式民间传说，还是对《诺斯费拉图》（Nosferatu）的精妙重塑。" data-title="Werwulf is Robert Eggers’ nastiest nightmare yet" data-date="12-23 23:00" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-23 23:00</span>
          <span class="news-item-title">《狼人》是罗伯特·艾格斯迄今为止最可怕的噩梦</span>
          <span class="news-item-title-en">Werwulf is Robert Eggers’ nastiest nightmare yet</span>
          <span class="news-value-point">💡 在过去十年里，罗伯特·艾格斯（Robert Eggers）已稳固确立了自己在深挖恐怖片类型根源的混乱恐怖片领域的首选导演地位，无论是《女巫》（T…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/046/590.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 23 日消息，据四川观察今日报道，蔡磊团队参与推动的 SOD1 基因突变型渐冻症候选药已完成 Ⅰ 期临床，进入 Ⅱ 期。该药物的受试者之一、成都患者仇佳说，这款药让她的病情得到了明显的改善。她还直言：“蔡总配享太庙，真的。”IT之家注：“配享太庙”是中国古代朝廷给予大臣的最高礼遇，原指功臣去世后祔祀于帝王宗庙、接受祭拜；如今网络上常用来夸赞某人或某件事“功劳极大、实至名归”。蔡磊今晚转发了该视频，并表示：每当看到那些曾被判定“必然死亡”的病友，如今病情被一个个拦下、甚至逆转 —— 死神被封印，生命被救回 —— 我总激动得热泪盈眶。这份激动，大概只有被宣判过“死刑”的绝症患者才体会得到。真正伟大的，是这个科技爆发、和平发展的时代；是敢于向难题发起挑战的科研与医学团队；更是身" data-title="被团队研发药物的受试者夸“配享太庙”，蔡磊回应称真正伟大的是这个科技爆发、和平发展的时代" data-date="12-23 22:32" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-23 22:32</span>
          <span class="news-item-title">被团队研发药物的受试者夸“配享太庙”，蔡磊回应称真正伟大的是这个科技爆发、和平发展的时代</span>
          <span class="news-value-point">💡 IT之家 12 月 23 日消息，据四川观察今日报道，蔡磊团队参与推动的 SOD1 基因突变型渐冻症候选药已完成 Ⅰ 期临床，进入 Ⅱ 期</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/23/nyregion/nyc-subway-crime-safety-data.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="今年，纽约地铁系统内的谋杀和重罪袭击案件有所增加，继续令乘客感到不安。总体而言，自2018年以来，地铁上的重大犯罪呈下降趋势。" data-title="How Safe Is the Subway? Here’s What the Data Shows." data-date="12-23 22:28" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-23 22:28</span>
          <span class="news-item-title">地铁有多安全？以下是数据所揭示的情况。</span>
          <span class="news-item-title-en">How Safe Is the Subway? Here’s What the Data Shows.</span>
          <span class="news-value-point">💡 今年，纽约地铁系统内的谋杀和重罪袭击案件有所增加，继续令乘客感到不安</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/046/587.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 23 日消息，据 Windows Latest 今日报道，微软承认 WinUI 框架存在大量缺陷，Windows 11 原生应用甚至可能在调整窗口大小时出现严重内存泄漏。微软已经在着手修复相关问题，其中一项针对 WinUI 3 的优化已于当地时间 12 月 22 日合并至开发分支，使相同测试场景下的额外内存占用从 138.7MB 降至 11.3MB。IT之家注：WinUI 是微软面向 Windows 应用开发推出的现代原生 UI 框架，微软希望开发者使用它构建 Windows 11 应用。不过，原生框架并不意味着没有资源占用问题，此前部分 WinUI 应用在调整窗口尺寸时就被发现存在内存泄漏。微软内部测试发现，将一个 WinUI 应用窗口从 500 像素扩大到 1500" data-title="微软承认 WinUI 存在内存泄漏 Bug：修复后 Win11 窗口缩放额外占用从 138.7MB 降至 11.3MB" data-date="12-23 22:20" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-23 22:20</span>
          <span class="news-item-title">微软承认 WinUI 存在内存泄漏 Bug：修复后 Win11 窗口缩放额外占用从 138.7MB 降至 11.3MB</span>
          <span class="news-value-point">💡 IT之家 12 月 23 日消息，据 Windows Latest 今日报道，微软承认 WinUI 框架存在大量缺陷，Windows 11 原生…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-23/10753793.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网北京12月23日电 (记者 孙自法)余震预测是地震科学领域长期以来亟待攻克的科学难题，也是各国震后应急决策高度关注的现实问题。" data-title="中国发起并举办首次余震预测技术国际大赛" data-date="12-23 22:20" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-23 22:20</span>
          <span class="news-item-title">中国发起并举办首次余震预测技术国际大赛</span>
          <span class="news-value-point">💡 中新网北京12月23日电 (记者 孙自法)余震预测是地震科学领域长期以来亟待攻克的科学难题，也是各国震后应急决策高度关注的现实问题</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-23/10753773.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网银川12月23日电 题：包银高铁全线贯通一周年：“草原钢城”与“塞上明珠”牵手成环" data-title="包银高铁全线贯通一周年：“草原钢城”与“塞上明珠”牵手成环" data-date="12-23 22:19" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-23 22:19</span>
          <span class="news-item-title">包银高铁全线贯通一周年：“草原钢城”与“塞上明珠”牵手成环</span>
          <span class="news-value-point">💡 中新网银川12月23日电 题：包银高铁全线贯通一周年：“草原钢城”与“塞上明珠”牵手成环</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-23/10753798.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网兰州12月23日电 (刘薛梅 缪宇翔)新修订的《甘肃省自然保护区条例》《甘肃祁连山国家级自然保护区管理条例》将于2027年1月1日起正式施行，构建起规划编制、设立审批、分区管控、执法监督全链条闭环管理体系，为自然保护地体系建设筑牢法治根基。" data-title="甘肃自然保护地管理全链条闭环" data-date="12-23 22:18" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-23 22:18</span>
          <span class="news-item-title">甘肃自然保护地管理全链条闭环</span>
          <span class="news-value-point">💡 中新网兰州12月23日电 (刘薛梅 缪宇翔)新修订的《甘肃省自然保护区条例》《甘肃祁连山国家级自然保护区管理条例》将于2027年1月1日起正式施…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-23/10753778.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网清远12月23日电(王华 邓泳怡)广东清远长隆森林王国(简称：清远长隆)内新生的金毛羚牛幼崽23日与游客见面。据悉，清远长隆2026年内新生25头金毛羚牛，目前清远长隆金毛羚牛种群总数已超120头，实现“五代同堂”。" data-title="清远长隆金毛羚牛种群实现“五代同堂” 幼崽23日亮相" data-date="12-23 22:17" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-23 22:17</span>
          <span class="news-item-title">清远长隆金毛羚牛种群实现“五代同堂” 幼崽23日亮相</span>
          <span class="news-value-point">💡 中新网清远12月23日电(王华 邓泳怡)广东清远长隆森林王国(简称：清远长隆)内新生的金毛羚牛幼崽23日与游客见面</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-23/10753769.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网贵阳12月23日电 (记者 刘美伶)“这个冬天，跟着阳光去罗甸，跟着赛事趣旅行”罗甸暖冬系列活动推介会23日在贵州省贵阳市举行。" data-title="贵州罗甸诚邀游客赴北纬25度暖冬之约" data-date="12-23 22:16" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-23 22:16</span>
          <span class="news-item-title">贵州罗甸诚邀游客赴北纬25度暖冬之约</span>
          <span class="news-value-point">💡 中新网贵阳12月23日电 (记者 刘美伶)“这个冬天，跟着阳光去罗甸，跟着赛事趣旅行”罗甸暖冬系列活动推介会23日在贵州省贵阳市举行</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-23/10753804.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网武汉12月23日电 (王梦媛)2027年元旦期间，武汉将以“山海寻梦江城追光——2027相约武汉迎新年”为主题，推出五大系列、百余项文旅活动，以盛大仪式感邀约八方游客赴江城跨年迎新。" data-title="武汉以百余项文旅活动诚邀四海宾朋来汉跨年" data-date="12-23 22:16" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-23 22:16</span>
          <span class="news-item-title">武汉以百余项文旅活动诚邀四海宾朋来汉跨年</span>
          <span class="news-value-point">💡 中新网武汉12月23日电 (王梦媛)2027年元旦期间，武汉将以“山海寻梦江城追光——2027相约武汉迎新年”为主题，推出五大系列、百余项文旅活…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-23/10753766.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网北京12月23日电 (记者 孙自法)中国科技馆12月23日发布消息说，作为该馆拓展科普服务场景、推动优质科普资源向基层延伸的一次创新实践，全国首家科学加能站——太阳宫科学加能站当天在北京正式亮相。" data-title="为社区科学加能 全国首家科学加能站亮相北京" data-date="12-23 22:16" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-23 22:16</span>
          <span class="news-item-title">为社区科学加能 全国首家科学加能站亮相北京</span>
          <span class="news-value-point">💡 中新网北京12月23日电 (记者 孙自法)中国科技馆12月23日发布消息说，作为该馆拓展科普服务场景、推动优质科普资源向基层延伸的一次创新实践，…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-23/10753768.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网梅州12月23日电 (郭军 彭国曦 许艾湖)12月23日，随着最后一孔T梁精准落位，瑞梅铁路(广东段)486孔T梁架设任务全部完成，项目建设取得阶段性成果。此次架梁任务的收官，彻底打通了施工关键节点，为后续轨道铺设、附属工程施工及全线按期通车目标落地筑牢了坚实基础。" data-title="瑞梅铁路（广东段）完成全部架梁任务" data-date="12-23 22:16" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-23 22:16</span>
          <span class="news-item-title">瑞梅铁路（广东段）完成全部架梁任务</span>
          <span class="news-value-point">💡 中新网梅州12月23日电 (郭军 彭国曦 许艾湖)12月23日，随着最后一孔T梁精准落位，瑞梅铁路(广东段)486孔T梁架设任务全部完成，项目建…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/22/movies/clint-eastwood-dead.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="他是《肮脏的哈里》（Dirty Harry）和《不饶恕》（Unforgiven）的明星，也是奥斯卡获奖导演和制片人，几十年来一直是电影制作界的标志性人物。" data-title="Clint Eastwood, Hollywood’s Tough Guy Titan and Oscar-Winning Director, Dies at 96" data-date="12-23 22:11" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-23 22:11</span>
          <span class="news-item-title">好莱坞硬汉巨星、奥斯卡获奖导演克林特·伊斯特伍德去世，享年96岁</span>
          <span class="news-item-title-en">Clint Eastwood, Hollywood’s Tough Guy Titan and Oscar-Winning Director, Dies at 96</span>
          <span class="news-value-point">💡 他是《肮脏的哈里》（Dirty Harry）和《不饶恕》（Unforgiven）的明星，也是奥斯卡获奖导演和制片人，几十年来一直是电影制作界的标…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/22/movies/clint-eastwood-career-acting-characters.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="在《荒野大镖客》（High Plains Drifter）、《父辈的旗帜》（Flags of Our Fathers）和《硫磺岛的来信》（Letters From Iwo Jima）等电影中，他挑战了充斥着错误描绘的好莱坞历史。" data-title="Clint Eastwood Challenged American Myths and Reality Throughout His Career" data-date="12-23 22:09" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-23 22:09</span>
          <span class="news-item-title">克林特·伊斯特伍德在其整个职业生涯中挑战了美国的迷思和现实</span>
          <span class="news-item-title-en">Clint Eastwood Challenged American Myths and Reality Throughout His Career</span>
          <span class="news-value-point">💡 在《荒野大镖客》（High Plains Drifter）、《父辈的旗帜》（Flags of Our Fathers）和《硫磺岛的来信》（Let…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/046/583.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 23 日消息，外媒 MIXED 近日曝光摩托罗拉即将推出的 Moto AI Pin 吊坠，该产品设计小巧，定位日常穿戴设备，预计将在 CES 2027 亮相。IT之家从原报道获悉，这款产品采用圆形外观，提供黑色和银色两种配色。设备带有一枚 1600 万像素方形摄像头，用户可通过语音指令拍摄横向或纵向照片，并支持 4K 30fps 视频录制。摩托罗拉还为该设备配备了隐私遮挡盖，当摄像头不工作时就会自动闭合。录像时指示灯会自动亮起，采集的数据则采用端到端加密保护。此外，该摄像头还可与联想的 Qira AI 助手协同工作，为用户提供周围环境的视觉信息。" data-title="摩托罗拉 Moto AI Pin 吊坠曝光，预计 CES 2027 亮相" data-date="12-23 22:07" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-23 22:07</span>
          <span class="news-item-title">摩托罗拉 Moto AI Pin 吊坠曝光，预计 CES 2027 亮相</span>
          <span class="news-value-point">💡 IT之家 12 月 23 日消息，外媒 MIXED 近日曝光摩托罗拉即将推出的 Moto AI Pin 吊坠，该产品设计小巧，定位日常穿戴设备，…</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-23 23:02（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
