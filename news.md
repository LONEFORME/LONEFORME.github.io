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
      <span>2026-12-20 21:38 抓取更新</span>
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
        <span class="channel-count">61</span>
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
      <button class="channel-btn" onclick="filterNewsChannel('meimei', this)">
        <span>🌍 西方媒体视角</span>
        <span class="channel-count">1</span>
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
  <div class="ov-item"><span class="ov-num">61</span><span class="ov-label">今日动态</span></div>
  <div class="ov-item"><span class="ov-num">8</span><span class="ov-label">独立信源</span></div>
  <div class="ov-item"><span class="ov-num">5</span><span class="ov-label">覆盖频道</span></div>
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×17 · 天空体育×11</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.chinanews.com.cn/gj/2026/12-20/10752124.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网吉隆坡12月20日电 (记者 刘育英)2026年马来西亚年度汉字20日正式揭晓，“霾”字以24%的得票率从十大候选字中脱颖而出，成为最能代表马来西亚民众过去一年共同记忆与社会关切的年度汉字。" data-title="“霾”字当选2026年马来西亚年度汉字" data-date="12-20 21:35" data-source="中国新闻网">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
        <span class="hero-featured-date">🕒 12-20 21:35</span>
      </div>
      <h2 class="hero-featured-title">“霾”字当选2026年马来西亚年度汉字</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.ithome.com/1/044/825.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 20 日消息，当地时间 12 月 18 日，据路透社报道，印度国家儿童权益保护委员会发布一份指导方针草案，提出针对儿童社交媒体算法及人工智能聊天机器人的限制措施，并面向公众征求意见。该草案并未直接实施“禁令”，但若最终通过，可能迫使包括 Meta 和谷歌在内的科技企业重新设计 18 岁以下用户访问其平台的方式。根据提案，未成年人仍可继续使用相关平台，但企业须为 18 岁以下用户关闭“算法驱动的信息流”、推荐引擎以及自动播放功能；对于 13 至 15 岁的儿童，则需停用人工智能聊天机器人及各类“陪伴型”服务。同时，平台需通过“用户自行申报”之外的方式核实用户年龄，并自动为儿童账户应用保护性设置。印度监管机构表示：“这些保障措施旨在防范危害，而非限制儿童上网本身。”在分龄管理" data-title="印度拟规范未成年人使用社交媒体，要求平台关闭推荐算法" data-date="12-20 21:15" data-source="IT之家">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-cn">🇨🇳 IT之家</span>
      </div>
      <p class="hero-sub-title">印度拟规范未成年人使用社交媒体，要求平台关闭推荐算法</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/football/sunderland-vs-crystal-palace/live/559603" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="No Brobbey in squad for Sunderland vs Crystal Palace LIVE!" data-title="No Brobbey in squad for Sunderland vs Crystal Palace LIVE!" data-date="12-20 20:30" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">桑德兰对阵水晶宫的比赛中，布罗贝没有入选球队阵容！</p>
    </a>
    <a class="hero-sub-card" href="https://www.chinanews.com.cn/sh/2026/12-20/10752119.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网杭州12月20日电(王逸飞 丁鹏 郏丽霞)20日，雨雪和大风降温天气继续影响浙江。据浙江海事部门消息，截至当日18时，浙江有56条水上客运航线因大风停航，141个涉水工程停工。" data-title="浙江56条水上客运航线因大风停航 141个涉水工程停工" data-date="12-20 21:18" data-source="中国新闻网">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
      </div>
      <p class="hero-sub-title">浙江56条水上客运航线因大风停航 141个涉水工程停工</p>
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
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-20/10752124.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网吉隆坡12月20日电 (记者 刘育英)2026年马来西亚年度汉字20日正式揭晓，“霾”字以24%的得票率从十大候选字中脱颖而出，成为最能代表马来西亚民众过去一年共同记忆与社会关切的年度汉字。" data-title="“霾”字当选2026年马来西亚年度汉字" data-date="12-20 21:35" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-20 21:35</span>
          <span class="news-item-title">“霾”字当选2026年马来西亚年度汉字</span>
          <span class="news-value-point">💡 中新网吉隆坡12月20日电 (记者 刘育英)2026年马来西亚年度汉字20日正式揭晓，“霾”字以24%的得票率从十大候选字中脱颖而出，成为最能代…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-20/10752116.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社西宁12月20日电 (记者 孙睿)中山大学80厘米红外望远镜科研团队20日向中新社记者表示，位于青海冷湖赛什腾山的中山大学80厘米红外望远镜，12月18日收到中法天文卫星发来的伽马暴GRB261218D警报后，15秒内开始获取近红外数据；12月16日，它收到中国天关卫星EP261216a警报后约20秒开始观测。团队分别在近红外J、K波段捕捉到两次伽马暴余辉，验证了望远镜常态化快速响应能力。" data-title="中国红外望远镜半分钟内响应伽马暴 填补北天近红外快速观测空白" data-date="12-20 21:14" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-20 21:14</span>
          <span class="news-item-title">中国红外望远镜半分钟内响应伽马暴 填补北天近红外快速观测空白</span>
          <span class="news-value-point">💡 中新社西宁12月20日电 (记者 孙睿)中山大学80厘米红外望远镜科研团队20日向中新社记者表示，位于青海冷湖赛什腾山的中山大学80厘米红外望远…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/20/us/politics/cancer-research-trump.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="正值重大突破之际，美国国家癌症研究所却陷入了特朗普政府推动的科学经费大整顿的漩涡之中。" data-title="Lost Grants, Changed Rules: Cancer Research Has Been Disrupted Under Trump" data-date="12-20 20:26" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-20 20:26</span>
          <span class="news-item-title">资助金流失，规则变更：特朗普执政期间，癌症研究受到干扰</span>
          <span class="news-item-title-en">Lost Grants, Changed Rules: Cancer Research Has Been Disrupted Under Trump</span>
          <span class="news-value-point">💡 正值重大突破之际，美国国家癌症研究所却陷入了特朗普政府推动的科学经费大整顿的漩涡之中</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-20/10752080.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月20日电 据伊朗媒体当地时间20日报道，伊朗德黑兰省马拉德地区发生两辆汽车爆炸事件，爆炸造成人员伤亡。" data-title="伊朗德黑兰省发生两辆汽车爆炸事件" data-date="12-20 19:54" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-20 19:54</span>
          <span class="news-item-title">伊朗德黑兰省发生两辆汽车爆炸事件</span>
          <span class="news-value-point">💡 中新网12月20日电 据伊朗媒体当地时间20日报道，伊朗德黑兰省马拉德地区发生两辆汽车爆炸事件，爆炸造成人员伤亡</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-20/10752062.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月20日电 据美国有线电视新闻网(CNN)当地时间19日报道，多份情报显示，伊朗可能正在制定计划，考虑使用化学武器、生物武器甚至“脏弹”袭击华盛顿特区的高级官员。" data-title="美媒：美情报评估称伊朗可能策划袭击华盛顿高级官员" data-date="12-20 19:16" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-20 19:16</span>
          <span class="news-item-title">美媒：美情报评估称伊朗可能策划袭击华盛顿高级官员</span>
          <span class="news-value-point">💡 中新网12月20日电 据美国有线电视新闻网(CNN)当地时间19日报道，多份情报显示，伊朗可能正在制定计划，考虑使用化学武器、生物武器甚至“脏弹…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-20/10752038.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月20日电 题：5次出访、接待50多国领导人：2026年中国元首外交的往来与定格" data-title="（年终特稿）5次出访、接待50多国领导人：2026年中国元首外交的往来与定格" data-date="12-20 18:50" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-20 18:50</span>
          <span class="news-item-title">（年终特稿）5次出访、接待50多国领导人：2026年中国元首外交的往来与定格</span>
          <span class="news-value-point">💡 中新社北京12月20日电 题：5次出访、接待50多国领导人：2026年中国元首外交的往来与定格</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/18/science/science-under-siege-takeaways-trump.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="特朗普总统动摇了美国研究引擎的根基。" data-title="10 Ways Science Is Under Siege" data-date="12-20 18:38" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-20 18:38</span>
          <span class="news-item-title">科学受到围攻的10种方式</span>
          <span class="news-item-title-en">10 Ways Science Is Under Siege</span>
          <span class="news-value-point">💡 特朗普总统动摇了美国研究引擎的根基</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/20/business/energy-environment/trump-veneuela-oil-betancourt.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="特朗普总统与一位委内瑞拉亿万富翁达成的非常规交易，使他更接近于实现其长期以来一直寻求的目标，即让美国对外国石油实施控制。" data-title="Venezuela Gave Trump the Control Over Oil He Has Long Coveted" data-date="12-20 18:00" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-20 18:00</span>
          <span class="news-item-title">委内瑞拉将特朗普觊觎已久的石油控制权拱手相让</span>
          <span class="news-item-title-en">Venezuela Gave Trump the Control Over Oil He Has Long Coveted</span>
          <span class="news-value-point">💡 特朗普总统与一位委内瑞拉亿万富翁达成的非常规交易，使他更接近于实现其长期以来一直寻求的目标，即让美国对外国石油实施控制</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-20/10751927.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月20日电 综合消息：以色列中部城市特拉维夫当地时间19日晚爆发大规模反对新政府的示威活动，造成43名以色列警察受伤，另有45名抗议者被捕。" data-title="以色列特拉维夫爆发反新政府示威：43名警察受伤45人被捕" data-date="12-20 15:08" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-20 15:08</span>
          <span class="news-item-title">以色列特拉维夫爆发反新政府示威：43名警察受伤45人被捕</span>
          <span class="news-value-point">💡 中新社北京12月20日电 综合消息：以色列中部城市特拉维夫当地时间19日晚爆发大规模反对新政府的示威活动，造成43名以色列警察受伤，另有45名抗…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/20/us/politics/college-sports-act-passes-senate.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="参议院通过了该法案，为特朗普总统的签署铺平了道路，旨在遏制立法者所说的大学体育界的混乱。" data-title="Congress Gives Final Approval to Landmark College Sports Bill" data-date="12-20 14:51" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-20 14:51</span>
          <span class="news-item-title">国会最终批准具有里程碑意义的大学体育法案</span>
          <span class="news-item-title-en">Congress Gives Final Approval to Landmark College Sports Bill</span>
          <span class="news-value-point">💡 参议院通过了该法案，为特朗普总统的签署铺平了道路，旨在遏制立法者所说的大学体育界的混乱</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/c8r4g445ypn6o/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="shizheng" data-summary="前总理内塔尼亚胡（Benjamin Netanyahu）呼吁示威后，数以千计民众走上特拉维夫（Tel Aviv）街头。" data-title="以色列反政府示威演变成暴力冲突  数十人受伤" data-date="12-20 14:01" data-source="BBC">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-20 14:01</span>
          <span class="news-item-title">以色列反政府示威演变成暴力冲突  数十人受伤</span>
          <span class="news-value-point">💡 前总理内塔尼亚胡（Benjamin Netanyahu）呼吁示威后，数以千计民众走上特拉维夫（Tel Aviv）街头</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-20/10751869.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="原标题：一个负责任大国自信站在世界舞台中央" data-title="一个负责任大国自信站在世界舞台中央" data-date="12-20 13:19" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-20 13:19</span>
          <span class="news-item-title">一个负责任大国自信站在世界舞台中央</span>
          <span class="news-value-point">💡 原标题：一个负责任大国自信站在世界舞台中央</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/19/us/politics/vance-turning-point-speech-tensions-interruptions.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="副总统JD·万斯周六在Turning Point USA的年度聚会上发表讲话，期间他多次被打断，并回击了共和党的批评者。" data-title="JD Vance Is Jeered During Speech at Conservative Conference" data-date="12-20 13:02" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-20 13:02</span>
          <span class="news-item-title">JD·万斯在保守派大会上发表演讲时遭到嘲笑</span>
          <span class="news-item-title-en">JD Vance Is Jeered During Speech at Conservative Conference</span>
          <span class="news-value-point">💡 副总统JD·万斯周六在Turning Point USA的年度聚会上发表讲话，期间他多次被打断，并回击了共和党的批评者</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-20/10751872.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="央视网消息(新闻联播)：日前，习近平总书记对做好“三农”工作作出重要指示，他指出，要持续筑牢农业农村发展基础，扎实推进乡村全面振兴。广大干部群众表示，总书记的重要指示为做好“三农”工作提供了重要遵循，要认真学习领会、坚决贯彻落实，以实际行动为农业农村现代化建设贡献力量。" data-title="不断推动农业农村现代化迈出坚实步伐——习近平总书记对做好“三农”工作作出的重要指示引发热烈反响" data-date="12-20 12:21" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-20 12:21</span>
          <span class="news-item-title">不断推动农业农村现代化迈出坚实步伐——习近平总书记对做好“三农”工作作出的重要指示引发热烈反响</span>
          <span class="news-value-point">💡 央视网消息(新闻联播)：日前，习近平总书记对做好“三农”工作作出重要指示，他指出，要持续筑牢农业农村发展基础，扎实推进乡村全面振兴</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-20/10751870.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="原标题：第一观察｜部署明年“三农”工作，总书记强调持续筑牢基础" data-title="部署明年“三农”工作，总书记强调持续筑牢基础" data-date="12-20 12:15" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-20 12:15</span>
          <span class="news-item-title">部署明年“三农”工作，总书记强调持续筑牢基础</span>
          <span class="news-value-point">💡 原标题：第一观察｜部署明年“三农”工作，总书记强调持续筑牢基础</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.ithome.com/1/044/825.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 20 日消息，当地时间 12 月 18 日，据路透社报道，印度国家儿童权益保护委员会发布一份指导方针草案，提出针对儿童社交媒体算法及人工智能聊天机器人的限制措施，并面向公众征求意见。该草案并未直接实施“禁令”，但若最终通过，可能迫使包括 Meta 和谷歌在内的科技企业重新设计 18 岁以下用户访问其平台的方式。根据提案，未成年人仍可继续使用相关平台，但企业须为 18 岁以下用户关闭“算法驱动的信息流”、推荐引擎以及自动播放功能；对于 13 至 15 岁的儿童，则需停用人工智能聊天机器人及各类“陪伴型”服务。同时，平台需通过“用户自行申报”之外的方式核实用户年龄，并自动为儿童账户应用保护性设置。印度监管机构表示：“这些保障措施旨在防范危害，而非限制儿童上网本身。”在分龄管理" data-title="印度拟规范未成年人使用社交媒体，要求平台关闭推荐算法" data-date="12-20 21:15" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-20 21:15</span>
          <span class="news-item-title">印度拟规范未成年人使用社交媒体，要求平台关闭推荐算法</span>
          <span class="news-value-point">💡 IT之家 12 月 20 日消息，当地时间 12 月 18 日，据路透社报道，印度国家儿童权益保护委员会发布一份指导方针草案，提出针对儿童社交媒…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/044/822.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 20 日消息，AMD 当地时间本月 8 日刊发两份安全公告，解释了此前针对 Radeon RX 7000 系列显卡推送固件更新背后的原因。IT之家了解到，本轮更新实际上与跨越多条产品线的合计近 40 个漏洞相关（单一产品不涉及全部漏洞）。攻击者可利用这些漏洞绕过安全措施、泄露机密信息、篡改数据、实施暴力破解攻击、执行恶意代码或导致系统崩溃。对于 &quot;RDNA 1/2&quot; 的 Radeon / Radeon PRO W 独立显卡，由于没有生产后固件更新功能或缺乏用于数据表复制的 SRAM，AMD 没有计划修复；Radeon PRO VII、Radeon RX Vega 已结束安全支持，AMD 也不计划修复。对于 Instinct MI 加速器，相应缓解措施已于 2024~202" data-title="问题实际影响范围更广：AMD 解释 Radeon RX 7000 系列显卡固件更新原因" data-date="12-20 21:03" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-20 21:03</span>
          <span class="news-item-title">问题实际影响范围更广：AMD 解释 Radeon RX 7000 系列显卡固件更新原因</span>
          <span class="news-value-point">💡 IT之家 12 月 20 日消息，AMD 当地时间本月 8 日刊发两份安全公告，解释了此前针对 Radeon RX 7000 系列显卡推送固件更…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/amd-runs-deepseeks-massive-763-billion-parameter-flash-ai-model-on-a-single-192gb-ryzen-chip-by-keeping-a-135gb-lookup-table-on-the-ssd-hits-up-to-32-tokens-per-second-with-a-drafter" target="_blank" rel="noopener" data-cat="keji" data-summary="AMD 表示，配备 192GB 内存的 Ryzen AI Max+ PRO 495 在 SSD 上使用查找表，以高达每秒 32 个 token 的速度运行 DeepSeek V4.1 Flash。" data-title="AMD runs DeepSeek’s 763-billion-parameter V4.1 Flash AI model on a single 192GB Ryzen chip" data-date="12-20 20:50" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-20 20:50</span>
          <span class="news-item-title">AMD 在单颗 192GB 的 Ryzen 芯片上运行了 DeepSeek 的 7630 亿参数 V4.1 Flash AI 模型</span>
          <span class="news-item-title-en">AMD runs DeepSeek’s 763-billion-parameter V4.1 Flash AI model on a single 192GB Ryzen chip</span>
          <span class="news-value-point">💡 AMD 表示，配备 192GB 内存的 Ryzen AI Max+ PRO 495 在 SSD 上使用查找表，以高达每秒 32 个 token …</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/044/819.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 20 日消息，SilverStone（银欣 / 银昕）近日推出了 PCIe AIC 新品 ECU08。这款扩展卡基于祥硕 ASM3142 芯片，可将上行的 PCIe Gen3 &quot;×4&quot; 转换为 4 个 USB-C 10Gbps 下行接口（不支持 DisplayPort Alt）。IT之家注：从 PCB 上的芯片来看，该卡配备 1 颗 ASM3142、2 颗 VL822。ASM3142 上行只有 PCIe Gen3 ×2，下行只有 2 个 USB 10Gbps。这两个 USB 10Gbps 需通过 VL822 分别一分二为一对 USB 10Gbps，才能得到 ECU08 上的 4 个 USB-C。换句话说，两对 USB-C 内部是共享带宽的。▲ ECU08-PDECU08" data-title="银昕推出 4 口 USB-C 10Gbps 扩展卡 ECU08，可选支持 PD 3.0 版本" data-date="12-20 20:35" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-20 20:35</span>
          <span class="news-item-title">银昕推出 4 口 USB-C 10Gbps 扩展卡 ECU08，可选支持 PD 3.0 版本</span>
          <span class="news-value-point">💡 IT之家 12 月 20 日消息，SilverStone（银欣 / 银昕）近日推出了 PCIe AIC 新品 ECU08</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/gpus/flipper-zero-used-as-a-live-gpu-monitor-for-linux-users-the-handy-gadgets-display-can-toggle-between-stats-and-charts-for-up-to-four-gpus" target="_blank" rel="noopener" data-cat="keji" data-summary="Flipper Zero是一款广受欢迎的口袋式硬件黑客和电子多功能工具，现已展示出其作为一款便捷的GPU监控小工具的功能。" data-title="Flipper Zero used as a live GPU monitor for Linux users" data-date="12-20 20:25" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-20 20:25</span>
          <span class="news-item-title">Flipper Zero 可用作 Linux 用户的实时 GPU 监视器</span>
          <span class="news-item-title-en">Flipper Zero used as a live GPU monitor for Linux users</span>
          <span class="news-value-point">💡 Flipper Zero是一款广受欢迎的口袋式硬件黑客和电子多功能工具，现已展示出其作为一款便捷的GPU监控小工具的功能</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/ai-artificial-intelligence/1059950/openai-solves-another-millennium-prize-mathematics-problem" target="_blank" rel="noopener" data-cat="keji" data-summary="OpenAI表示，它已经解决了数学中最棘手的未决问题之一，克服了数十年来让世界上一些最优秀的数学家都束手无策的难题。如果得到证实，这将成为一系列不断增加的突破性人工智能成就之一。" data-title="OpenAI claims to have solved another prestigious Millennium Prize problem in mathematics" data-date="12-20 19:59" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-20 19:59</span>
          <span class="news-item-title">OpenAI声称已解决了数学领域的另一项著名千禧年大奖难题</span>
          <span class="news-item-title-en">OpenAI claims to have solved another prestigious Millennium Prize problem in mathematics</span>
          <span class="news-value-point">💡 OpenAI表示，它已经解决了数学中最棘手的未决问题之一，克服了数十年来让世界上一些最优秀的数学家都束手无策的难题</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/data-centers/grist-report-warns-130-ai-data-center-gas-plants-in-us-could-rival-canadas-entire-2024-emissions-56-added-in-eight-months-highlighting-calls-for-geothermal-and-small-modular-reactors" target="_blank" rel="noopener" data-cat="keji" data-summary="目前已提出至少130座天然气发电厂的建设计划，旨在为美国各地的人工智能数据中心供电。" data-title="Grist report warns 130 AI data center gas plants in US could rival Canada&#39;s entire 2024 emissions" data-date="12-20 19:50" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-20 19:50</span>
          <span class="news-item-title">Grist报告警告称，美国130座人工智能数据中心燃气发电厂的排放量可能与加拿大2024年全年排放量相当</span>
          <span class="news-item-title-en">Grist report warns 130 AI data center gas plants in US could rival Canada's entire 2024 emissions</span>
          <span class="news-value-point">💡 目前已提出至少130座天然气发电厂的建设计划，旨在为美国各地的人工智能数据中心供电</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/518027.html" target="_blank" rel="noopener" data-cat="keji" data-summary="多模态大模型如何重塑科学研究？紫东太初给出AI4S新实践｜MEET2027" data-title="多模态大模型如何重塑科学研究？紫东太初给出AI4S新实践｜MEET2027" data-date="12-20 17:23" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-20 17:23</span>
          <span class="news-item-title">多模态大模型如何重塑科学研究？紫东太初给出AI4S新实践｜MEET2027</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/518025.html" target="_blank" rel="noopener" data-cat="keji" data-summary="4S店炼完直接进客厅，赛力斯造了台真能“过日子”的物理AI助手" data-title="4S店炼完直接进客厅，赛力斯造了台真能“过日子”的物理AI助手" data-date="12-20 17:19" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-20 17:19</span>
          <span class="news-item-title">4S店炼完直接进客厅，赛力斯造了台真能“过日子”的物理AI助手</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/518022.html" target="_blank" rel="noopener" data-cat="keji" data-summary="论文被引超10万次！普林斯顿教授刘壮开源10年顶会写作心得" data-title="论文被引超10万次！普林斯顿教授刘壮开源10年顶会写作心得" data-date="12-20 15:11" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-20 15:11</span>
          <span class="news-item-title">论文被引超10万次！普林斯顿教授刘壮开源10年顶会写作心得</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/518015.html" target="_blank" rel="noopener" data-cat="keji" data-summary="优必选推出 Thinker-RSI，将递归自我改进引入人形机器人全身控制。" data-title="从世界预测到自主进化，优必选 Thinker-RSI 构建机器人持续学习与自我进化新范式" data-date="12-20 15:04" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-20 15:04</span>
          <span class="news-item-title">从世界预测到自主进化，优必选 Thinker-RSI 构建机器人持续学习与自我进化新范式</span>
          <span class="news-value-point">💡 优必选推出 Thinker-RSI，将递归自我改进引入人形机器人全身控制</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/518018.html" target="_blank" rel="noopener" data-cat="keji" data-summary="A社对外限速对内放行，下一代Opus不许外人用于大模型预训练" data-title="A社对外限速对内放行，下一代Opus不许外人用于大模型预训练" data-date="12-20 15:02" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-20 15:02</span>
          <span class="news-item-title">A社对外限速对内放行，下一代Opus不许外人用于大模型预训练</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/044/718.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 20 日消息，卡普空在去年 12 月公布了《洛克人：Dual Override》，本作是《洛克人》系列第 12 部正统续作，也是纪念该系列诞生 40 周年的重磅作品。登陆 Switch、Switch 2、PS4、PS5、XBOX Series X|S、XBOX One 及 PC 平台。目前，官方更新了 Steam 详情页，显示游戏将于明年 4 月 23 日发售。官方同步更新了游戏要求的配置信息，IT之家整理如下：项目最低配置推荐配置基本要求需要 64 位处理器和操作系统需要 64 位处理器和操作系统操作系统 Windows 11 (64 bit)Windows 11 (64 bit) 处理器Intel Core i3-8100 / AMD Ryzen 3 3200GInt" data-title="卡普空《洛克人：Dual Override》定档明年 4 月 23 日发售，PC 版要求 GTX 1650 显卡起步" data-date="12-20 14:53" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-20 14:53</span>
          <span class="news-item-title">卡普空《洛克人：Dual Override》定档明年 4 月 23 日发售，PC 版要求 GTX 1650 显卡起步</span>
          <span class="news-value-point">💡 IT之家 12 月 20 日消息，卡普空在去年 12 月公布了《洛克人：Dual Override》，本作是《洛克人》系列第 12 部正统续作，…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/044/716.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 20 日消息，美国互联网券商 Robinhood 本周（12 月 17 日）宣布在 Muse、ChatGPT 和 Grok Bot 中推出智能体交易。用户可将自己的智能体连接到 Robinhood MCP（模型上下文协议）服务器，用于研究资产、分析投资组合或支出、提议或发起交易等。据介绍，用户只需要在移动端或桌面端 App 进入 Robinhood Muse 连接器、ChatGPT 插件或 Grok Bot 插件，然后按照提示完成操作，整个过程最快不到一分钟。Robinhood 表示，其 MCP 交易功能的设计核心是让客户掌握控制权，IT之家附详情如下：交易只能在专用账户中进行。该账户与客户投资组合的其他资产相互独立，智能体只能使用存入隔离账户的资金。通过 Robinho" data-title="美国券商 Robinhood 推出智能体交易功能，支持 ChatGPT、Muse、Grok Bot 等" data-date="12-20 14:49" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-20 14:49</span>
          <span class="news-item-title">美国券商 Robinhood 推出智能体交易功能，支持 ChatGPT、Muse、Grok Bot 等</span>
          <span class="news-value-point">💡 IT之家 12 月 20 日消息，美国互联网券商 Robinhood 本周（12 月 17 日）宣布在 Muse、ChatGPT 和 Grok …</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/044/715.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 20 日消息，据中国侨网今日报道，英伟达董事会称，恢复黄仁勋职务是因为“别无选择”，符合公司和股东最大利益。英伟达近日致信美国新泽西州民主党参议员布克，说明恢复黄仁勋首席执行官职务是基于现实考量，公司没有明确接替人选，董事会担忧缺少黄仁勋将损害企业发展前景。据IT之家此前报道，英伟达官方在 11 月 23 日宣布，公司董事会已一致投票决定，即日起恢复黄仁勋的总裁、首席执行官及董事职务。本月，英伟达在一份文件中宣布，黄仁勋的年度基本工资将降至 1 美元（IT之家注：现汇率约合 6.7 元人民币），并且在 2028 财年结束前，不再领取任何额外的现金激励或股权奖励。相关阅读：《黄仁勋恢复 CEO 职务：英伟达美股开盘大涨 32%，市值增加超 1 万亿美元》《“感谢大家给我第二" data-title="英伟达董事会称恢复黄仁勋职务是因为“别无选择”，符合公司和股东最大利益" data-date="12-20 14:49" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-20 14:49</span>
          <span class="news-item-title">英伟达董事会称恢复黄仁勋职务是因为“别无选择”，符合公司和股东最大利益</span>
          <span class="news-value-point">💡 IT之家 12 月 20 日消息，据中国侨网今日报道，英伟达董事会称，恢复黄仁勋职务是因为“别无选择”，符合公司和股东最大利益</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.skysports.com/football/sunderland-vs-crystal-palace/live/559603" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="No Brobbey in squad for Sunderland vs Crystal Palace LIVE!" data-title="No Brobbey in squad for Sunderland vs Crystal Palace LIVE!" data-date="12-20 20:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-20 20:30</span>
          <span class="news-item-title">桑德兰对阵水晶宫的比赛中，布罗贝没有入选球队阵容！</span>
          <span class="news-item-title-en">No Brobbey in squad for Sunderland vs Crystal Palace LIVE!</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/brighton-and-hove-albion-vs-ipswich-town/live/559597" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Ipswich change three at Brighton as Flemming and Maeda start LIVE!" data-title="Ipswich change three at Brighton as Flemming and Maeda start LIVE!" data-date="12-20 20:23" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-20 20:23</span>
          <span class="news-item-title">伊普斯维奇在布莱顿客场比赛中做出三处人员调整，弗莱明和前田首发上场！</span>
          <span class="news-item-title-en">Ipswich change three at Brighton as Flemming and Maeda start LIVE!</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/manchester-city-women-vs-everton-women/live/575843" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="WSL: Mead puts City back ahead; Arsenal lead LIVE!" data-title="WSL: Mead puts City back ahead; Arsenal lead LIVE!" data-date="12-20 19:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-20 19:30</span>
          <span class="news-item-title">英格兰女子超级联赛：米德帮助曼城再次领先；阿森纳领先，正在直播！</span>
          <span class="news-item-title-en">WSL: Mead puts City back ahead; Arsenal lead LIVE!</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13625687/xxxx-premier-league-hits-and-misses" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Gakpo shows why Spurs wanted him; Donnarumma proves a problem for Man City" data-title="Gakpo shows why Spurs wanted him; Donnarumma proves a problem for Man City" data-date="12-20 04:20" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-20 04:20</span>
          <span class="news-item-title">加克波展现出热刺看中他的原因；多纳鲁马对曼城构成威胁</span>
          <span class="news-item-title-en">Gakpo shows why Spurs wanted him; Donnarumma proves a problem for Man City</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/videos/cx8dvllr906vo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在一场激烈争夺的比赛中，科迪·加克波梅开二度，帮助利物浦以 2-1 战胜托特纳姆热刺，升至英超联赛第三名。" data-title="Gakpo nets twice as Liverpool beat Spurs to keep pressure on top two" data-date="12-20 04:17" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-20 04:17</span>
          <span class="news-item-title">加克波梅开二度，利物浦击败热刺，继续对前两名施加压力</span>
          <span class="news-item-title-en">Gakpo nets twice as Liverpool beat Spurs to keep pressure on top two</span>
          <span class="news-value-point">💡 在一场激烈争夺的比赛中，科迪·加克波梅开二度，帮助利物浦以 2-1 战胜托特纳姆热刺，升至英超联赛第三名</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13625933/roberto-de-zerbi-demands-answers-over-spurs-penalty-decision-we-will-wait-for-the-excuse" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在利物浦在安菲尔德以 2-1 获胜并于比赛尾声阶段打入制胜球之前，裁判未判给托特纳姆热刺点球的决定让詹姆斯·麦迪逊和罗伯托·德泽尔比感到沮丧。" data-title="De Zerbi: &#39;We will wait for the excuse&#39; after Spurs denied penalty" data-date="12-20 04:09" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-20 04:09</span>
          <span class="news-item-title">德泽尔比：在热刺否认点球后，“我们会等着听借口”</span>
          <span class="news-item-title-en">De Zerbi: 'We will wait for the excuse' after Spurs denied penalty</span>
          <span class="news-value-point">💡 在利物浦在安菲尔德以 2-1 获胜并于比赛尾声阶段打入制胜球之前，裁判未判给托特纳姆热刺点球的决定让詹姆斯·麦迪逊和罗伯托·德泽尔比感到沮丧</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/videos/cmy8611vnp78o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="替补球员坂本达裕在第 89 分钟扳平比分，帮助考文垂城在客场以 1-1 战平伯恩茅斯，而马尔科·罗斯的球队在所有赛事中已六场不胜。" data-title="Coventry earn late point to extend Bournemouth&#39;s winless run" data-date="12-20 04:00" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-20 04:00</span>
          <span class="news-item-title">考文垂在比赛尾声阶段扳平比分，使伯恩茅斯的无胜纪录延续</span>
          <span class="news-item-title-en">Coventry earn late point to extend Bournemouth's winless run</span>
          <span class="news-value-point">💡 替补球员坂本达裕在第 89 分钟扳平比分，帮助考文垂城在客场以 1-1 战平伯恩茅斯，而马尔科·罗斯的球队在所有赛事中已六场不胜</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/videos/cw7v2vjddpv5o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在英超联赛中，哈维·巴恩斯梅开二度，纽卡斯尔联队在落后情况下逆转，在Gtech社区体育场以4-1击败了10人应战的布伦特福德队。" data-title="Barnes scores twice as Newcastle come back to thrash Brentford" data-date="12-20 04:00" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-20 04:00</span>
          <span class="news-item-title">巴恩斯梅开二度，纽卡斯尔队上演逆转，大胜布伦特福德队</span>
          <span class="news-item-title-en">Barnes scores twice as Newcastle come back to thrash Brentford</span>
          <span class="news-value-point">💡 在英超联赛中，哈维·巴恩斯梅开二度，纽卡斯尔联队在落后情况下逆转，在Gtech社区体育场以4-1击败了10人应战的布伦特福德队</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/videos/cmq5v990lle9o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="多米尼克·卡尔弗特-勒温梅开二度，利兹联在埃兰路球场以3-0击败10人应战的富勒姆，升至英超积分榜第五位。" data-title="Calvert-Lewin at the double as Leeds see off 10-man Fulham" data-date="12-20 04:00" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-20 04:00</span>
          <span class="news-item-title">卡尔弗特-勒温梅开二度，利兹联击败10人富勒姆</span>
          <span class="news-item-title-en">Calvert-Lewin at the double as Leeds see off 10-man Fulham</span>
          <span class="news-value-point">💡 多米尼克·卡尔弗特-勒温梅开二度，利兹联在埃兰路球场以3-0击败10人应战的富勒姆，升至英超积分榜第五位</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/videos/ck868ee7wx5no?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="埃尔林·哈兰德在上半场和下半场各进一球，帮助曼城在伊蒂哈德球场以 2-1 战胜赫尔城，这是他们在两个月内的第二场英超胜利，使他们与榜首的卫冕冠军阿森纳的积分差距缩小到 3 分。" data-title="Haaland scores twice as Man City beat Hull to keep pressure on Arsenal" data-date="12-20 04:00" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-20 04:00</span>
          <span class="news-item-title">哈兰德梅开二度，曼城击败赫尔城，继续向阿森纳施压</span>
          <span class="news-item-title-en">Haaland scores twice as Man City beat Hull to keep pressure on Arsenal</span>
          <span class="news-value-point">💡 埃尔林·哈兰德在上半场和下半场各进一球，帮助曼城在伊蒂哈德球场以 2-1 战胜赫尔城，这是他们在两个月内的第二场英超胜利，使他们与榜首的卫冕冠军…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/watch/video/13625914/liverpool-2-1-tottenham-hotspur-premier-league-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="免费观看：利物浦与托特纳姆热刺英超联赛精彩集锦。" data-title="Gakpo double sees Liverpool jump to third in PL table" data-date="12-20 03:39" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-20 03:39</span>
          <span class="news-item-title">加克波梅开二度，利物浦升至英超积分榜第三位</span>
          <span class="news-item-title-en">Gakpo double sees Liverpool jump to third in PL table</span>
          <span class="news-value-point">💡 免费观看：利物浦与托特纳姆热刺英超联赛精彩集锦</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025499/man-city-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Man City latest: &#39;Donnarumma problem looms over Maresca&#39;" data-title="Man City latest: &#39;Donnarumma problem looms over Maresca&#39;" data-date="12-20 03:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-20 03:30</span>
          <span class="news-item-title">曼城最新消息：‘多纳鲁马的问题笼罩着马雷斯卡’</span>
          <span class="news-item-title-en">Man City latest: 'Donnarumma problem looms over Maresca'</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/liverpool-vs-tottenham-hotspur/report/559600" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="科迪·加克波梅入两球，帮助利物浦在安菲尔德球场以 2-1 战胜托特纳姆热刺，升至英超联赛第三名。" data-title="Gakpo hits double to haunt Spurs again as Liverpool go third" data-date="12-20 03:25" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-20 03:25</span>
          <span class="news-item-title">加克波梅开二度再次让热刺心有余悸，利物浦升至第三名</span>
          <span class="news-item-title-en">Gakpo hits double to haunt Spurs again as Liverpool go third</span>
          <span class="news-value-point">💡 科迪·加克波梅入两球，帮助利物浦在安菲尔德球场以 2-1 战胜托特纳姆热刺，升至英超联赛第三名</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13625888/man-city-2-1-hull-enzo-maresca-says-he-was-shaking-after-gianluigi-donnarumma-error" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="恩佐·马雷斯卡承认，在吉安路易吉·多纳鲁马的晚期失误让赫尔城队得分，导致伊蒂哈德体育场以 2-1 的微弱优势紧张收官后，他感到“颤抖”。" data-title="Maresca admits he was &#39;shaking&#39; after Donnarumma error" data-date="12-20 02:34" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-20 02:34</span>
          <span class="news-item-title">马雷斯卡承认，在多纳鲁马的失误之后，他“浑身发抖”</span>
          <span class="news-item-title-en">Maresca admits he was 'shaking' after Donnarumma error</span>
          <span class="news-value-point">💡 恩佐·马雷斯卡承认，在吉安路易吉·多纳鲁马的晚期失误让赫尔城队得分，导致伊蒂哈德体育场以 2-1 的微弱优势紧张收官后，他感到“颤抖”</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/manchester-city-vs-hull-city/report/559601" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="尽管由于詹卢伊吉·多纳鲁马的严重失误，比赛的最后时刻有些紧张，但埃尔林·哈兰德的进球还是帮助曼城在伊蒂哈德体育场以 2-1 击败赫尔城。" data-title="Haaland sees off Hull despite scare after Donnarumma error" data-date="12-20 01:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-20 01:00</span>
          <span class="news-item-title">尽管多纳鲁马的失误令人捏一把汗，但哈兰德还是送走了赫尔城</span>
          <span class="news-item-title-en">Haaland sees off Hull despite scare after Donnarumma error</span>
          <span class="news-value-point">💡 尽管由于詹卢伊吉·多纳鲁马的严重失误，比赛的最后时刻有些紧张，但埃尔林·哈兰德的进球还是帮助曼城在伊蒂哈德体育场以 2-1 击败赫尔城</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-20/10752119.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网杭州12月20日电(王逸飞 丁鹏 郏丽霞)20日，雨雪和大风降温天气继续影响浙江。据浙江海事部门消息，截至当日18时，浙江有56条水上客运航线因大风停航，141个涉水工程停工。" data-title="浙江56条水上客运航线因大风停航 141个涉水工程停工" data-date="12-20 21:18" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-20 21:18</span>
          <span class="news-item-title">浙江56条水上客运航线因大风停航 141个涉水工程停工</span>
          <span class="news-value-point">💡 中新网杭州12月20日电(王逸飞 丁鹏 郏丽霞)20日，雨雪和大风降温天气继续影响浙江</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/044/824.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 20 日消息，据台媒《经济日报》今天报道，华硕董事长施崇棠表示，虽然 PC 市场面临下行期，但华硕仍将以创新与扩张两大策略应对，物理 AI 将是下一波重要发展，华硕也将推出人形机器人。IT之家从原报道获悉，施崇棠称华硕将推出 AI 智能体 PC，并持续扩大 ROG 电竞品牌。在商用 PC 方面，公司近期推出多项创新工具，作为提升市场竞争力的工具。同时，华硕将针对不同使用者、芯片平台持续扩展布局，包括英特尔、AMD、英伟达最新的 DGX Spark PC 等，并通过电竞、消费、商用等路径为不同消费者提供多样解决方案。谈到 AI 与机器人时他表示，华硕从 Zenbo 开始便投入相关领域，近期已成立机器人事业群，公司会在适当时机让外界看到这方面的成果。此外施崇棠表示，人形机器人" data-title="华硕董事长施崇棠：物理 AI 将是下一波重要发展，华硕将推出人形机器人" data-date="12-20 21:12" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-20 21:12</span>
          <span class="news-item-title">华硕董事长施崇棠：物理 AI 将是下一波重要发展，华硕将推出人形机器人</span>
          <span class="news-value-point">💡 IT之家 12 月 20 日消息，据台媒《经济日报》今天报道，华硕董事长施崇棠表示，虽然 PC 市场面临下行期，但华硕仍将以创新与扩张两大策略应…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-20/10752114.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网巴黎12月20日电 由欧洲艺术家协会主办的第八届Dream The World国际儿童艺术展18日至19日在法国巴黎卢浮宫卡鲁塞尔厅举行。据主办方介绍，本届展览展出400余幅艺术作品，80余组家庭参与现场演出及艺术共创环节。" data-title="第八届Dream The World国际儿童艺术展在巴黎举行" data-date="12-20 21:12" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-20 21:12</span>
          <span class="news-item-title">第八届Dream The World国际儿童艺术展在巴黎举行</span>
          <span class="news-value-point">💡 中新网巴黎12月20日电 由欧洲艺术家协会主办的第八届Dream The World国际儿童艺术展18日至19日在法国巴黎卢浮宫卡鲁塞尔厅举行</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-20/10752110.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网北京12月20日电 (艾诺一 刘凯)12月18日，北京铁路公安处北京西站派出所民警刘宇隆收到了一封特殊的感谢信：“是您的善良和伟大再次给予我儿子新的生命，让我们一家人有了希望。”" data-title="为生命继航，北京铁路民警成功捐献造血干细胞" data-date="12-20 21:12" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-20 21:12</span>
          <span class="news-item-title">为生命继航，北京铁路民警成功捐献造血干细胞</span>
          <span class="news-value-point">💡 中新网北京12月20日电 (艾诺一 刘凯)12月18日，北京铁路公安处北京西站派出所民警刘宇隆收到了一封特殊的感谢信：“是您的善良和伟大再次给予…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/gpus/msis-doctor-doom-rtx-5070-hits-the-u-s-at-usd939-99-just-usd10-more-than-the-standard-ventus-2x-oc-with-a-12-cm-doom-figure-included" target="_blank" rel="noopener" data-cat="zonghe" data-summary="跳过普通的Ventus 2X OC。微星的Doctor Doom RTX 5070在Newegg上的售价仅高出10美元，为939.99美元，并附赠一个12厘米的Doom收藏人偶。" data-title="MSI’s Doctor Doom RTX 5070 hits the U.S. at $939.99 — just $10 more than the standard Ventus 2X OC, with a 12 cm Doom figure included" data-date="12-20 21:10" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-20 21:10</span>
          <span class="news-item-title">微星的Doctor Doom RTX 5070在美国的售价为939.99美元，仅比标准版Ventus 2X OC贵10美元，并附赠一个12厘米的Doom手办。</span>
          <span class="news-item-title-en">MSI’s Doctor Doom RTX 5070 hits the U.S. at $939.99 — just $10 more than the standard Ventus 2X OC, with a 12 cm Doom figure included</span>
          <span class="news-value-point">💡 跳过普通的Ventus 2X OC</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-20/10752113.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网昆明12月20日电 (罗婕)20日，云南省飞虎队研究会在昆明市举办纪念飞虎队昆明空战大捷85周年活动，中美民间友好人士、云南省文史专家、抗战老兵及后人等共聚一堂，重温飞虎队浴血援华的历史，共话历史记忆的传承与民间友谊的赓续。" data-title="飞虎队昆明空战大捷85周年 中美民间人士共话友谊赓续" data-date="12-20 21:07" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-20 21:07</span>
          <span class="news-item-title">飞虎队昆明空战大捷85周年 中美民间人士共话友谊赓续</span>
          <span class="news-value-point">💡 中新网昆明12月20日电 (罗婕)20日，云南省飞虎队研究会在昆明市举办纪念飞虎队昆明空战大捷85周年活动，中美民间友好人士、云南省文史专家、抗…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-20/10752109.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网广州12月20日电(郭军 康乐)12月20日凌晨，交通运输部南海救助局空中救助力量紧急出动，在珠海市高栏港以南约20海里的海域执行夜间救助任务，救助进水失电渔船上的8名遇险渔民。" data-title="南海救助局救起8名遇险渔民" data-date="12-20 21:00" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-20 21:00</span>
          <span class="news-item-title">南海救助局救起8名遇险渔民</span>
          <span class="news-value-point">💡 中新网广州12月20日电(郭军 康乐)12月20日凌晨，交通运输部南海救助局空中救助力量紧急出动，在珠海市高栏港以南约20海里的海域执行夜间救助…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/column/1057494/car-dependency-trump-mass-transit" target="_blank" rel="noopener" data-cat="zonghe" data-summary="本期是《The Stepback》，这是一份每周通讯，深入剖析科技界的一件重要事件。如需了解有关汽车所有权成本的更多信息，请关注Andrew J. Hawkins。《The Stepback》于美国东部时间周日上午8点送达订阅者的收件箱。订阅The St" data-title="The US is supercharging car dependency" data-date="12-20 21:00" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-20 21:00</span>
          <span class="news-item-title">美国正在加剧对汽车的依赖</span>
          <span class="news-item-title-en">The US is supercharging car dependency</span>
          <span class="news-value-point">💡 本期是《The Stepback》，这是一份每周通讯，深入剖析科技界的一件重要事件</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/044/821.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 20 日消息，12 月 18 日，在 2026 地平线技术生态大会上，比亚迪集团高级副总裁、汽车新技术研究院院长杨冬生与地平线创始人兼 CEO 余凯对话。双方谈到 L3 级自动驾驶，杨冬生表示，L3 它不光是一个技术（问题），它还有很多法规。L3 出台你上路，车辆要有公告。我们预判是在 28 年，L3 能够上路。为什么我们这样预判？它技术成熟，那像我们也好，行业的主流的这个技术路线好，大家可能是在 27 年在技术上已经做好了准备。但为什么是 28 年呢？因为国家的法律法规。比亚迪深度参加了国内法律法规的一些制定，像工信部的关于自动驾驶产品的准入，产品的法规就要 2027 年 7 月 1 日（正式实施）。那你上路呢？它不是有一个产品法规就够了，它还需要有《道路交通安全法》，" data-title="比亚迪杨冬生：预判在 2028 年 L3 能上路" data-date="12-20 20:57" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-20 20:57</span>
          <span class="news-item-title">比亚迪杨冬生：预判在 2028 年 L3 能上路</span>
          <span class="news-value-point">💡 IT之家 12 月 20 日消息，12 月 18 日，在 2026 地平线技术生态大会上，比亚迪集团高级副总裁、汽车新技术研究院院长杨冬生与地平…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/watch/video/13626047/south-africa-vs-england-first-test-day-four-highlights" target="_blank" rel="noopener" data-cat="zonghe" data-summary="南非与英格兰首场板球对抗赛第四天上午和下午场次的精彩看点。" data-title="Highlights: England close in on South Africa" data-date="12-20 20:53" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-20 20:53</span>
          <span class="news-item-title">精彩看点：英格兰队逼近南非队</span>
          <span class="news-item-title-en">Highlights: England close in on South Africa</span>
          <span class="news-value-point">💡 南非与英格兰首场板球对抗赛第四天上午和下午场次的精彩看点</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/044/820.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 20 日消息，公众号“迪粉之家”今日分享了比亚迪方程豹钛 6 最新测试车谍照，新车预计明年上半年推出。从照片来看，新车延续方盒子外观设计，继续走硬派路线，搭载方正车身、贯穿式 LED 灯带、粗壮前杠，车顶还能看到激光雷达，预计支持高阶辅助驾驶。IT之家注意到，比亚迪方程豹总经理熊甜波在 2026 广州车展期间接受采访时透露，方程豹旗下钛 6 与方程 SL 两款新车计划于 2027 年上半年正式推出，“这两款车也是我们打磨了很久”。据介绍，钛 6 定位介于钛 3 与钛 7 之间，主打城市轻越野。结合此前曝光的谍照，新车采用全新前大灯样式，取消了钛 7 标志性的分体式车灯，同时尾部取消外挂式储物箱，牌照框整体上移至尾门，车顶依旧配备激光雷达。作为参考，方程豹钛 7 EV 闪充" data-title="比亚迪方程豹钛 6 最新测试车谍照曝光，预计明年上半年推出" data-date="12-20 20:51" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-20 20:51</span>
          <span class="news-item-title">比亚迪方程豹钛 6 最新测试车谍照曝光，预计明年上半年推出</span>
          <span class="news-value-point">💡 IT之家 12 月 20 日消息，公众号“迪粉之家”今日分享了比亚迪方程豹钛 6 最新测试车谍照，新车预计明年上半年推出</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-20/10752103.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网西安12月20日电 (记者 阿琳娜)由陕西实验话剧院、陕西省图书馆、西安市群众艺术馆、渭南市文化艺术中心联合主办的“与人民同行”2026年文艺志愿服务成果展演20日在西安举行。" data-title="“与人民同行”2026年文艺志愿服务成果展演在西安举行" data-date="12-20 20:39" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-20 20:39</span>
          <span class="news-item-title">“与人民同行”2026年文艺志愿服务成果展演在西安举行</span>
          <span class="news-value-point">💡 中新网西安12月20日电 (记者 阿琳娜)由陕西实验话剧院、陕西省图书馆、西安市群众艺术馆、渭南市文化艺术中心联合主办的“与人民同行”2026年…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-20/10752089.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网西安12月20日电 题：香港师生走读西安 沉浸式感受秦文明魅力" data-title="香港师生走读西安 沉浸式感受秦文明魅力" data-date="12-20 20:38" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-20 20:38</span>
          <span class="news-item-title">香港师生走读西安 沉浸式感受秦文明魅力</span>
          <span class="news-value-point">💡 中新网西安12月20日电 题：香港师生走读西安 沉浸式感受秦文明魅力</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-20/10752097.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网杭州12月20日电(张煜欢)2026良渚生命科技会议暨第四届博士生amp;博士后创新创业大赛决赛19日至20日在杭州未来科技城举行。大会由良渚实验室主办，以“联动世界，成就青年，创造未来”为主题，首次将学术会议与双创大赛合在一起举办，两天累计参与超千人次。" data-title="聚焦生命健康前沿领域 良渚生命科技会议推动创新转化" data-date="12-20 20:35" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-20 20:35</span>
          <span class="news-item-title">聚焦生命健康前沿领域 良渚生命科技会议推动创新转化</span>
          <span class="news-value-point">💡 中新网杭州12月20日电(张煜欢)2026良渚生命科技会议暨第四届博士生amp;博士后创新创业大赛决赛19日至20日在杭州未来科技城举行</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/robotics/students-make-a-robotic-arm-control-a-mouse-to-play-an-aim-trainer-open-source-so-101-hits-100-percent-accuracy-and-beats-its-creators-without-ai" target="_blank" rel="noopener" data-cat="zonghe" data-summary="德州大学达拉斯分校的学生让一个机器人手臂玩射击训练游戏，甚至击败了它的部分创造者。" data-title="Students use a robotic arm controlling a mouse to play an aim trainer" data-date="12-20 20:30" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-20 20:30</span>
          <span class="news-item-title">学生使用控制鼠标的机械臂来玩瞄准训练器</span>
          <span class="news-item-title-en">Students use a robotic arm controlling a mouse to play an aim trainer</span>
          <span class="news-value-point">💡 德州大学达拉斯分校的学生让一个机器人手臂玩射击训练游戏，甚至击败了它的部分创造者</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🌍</span>
      <span class="news-category-title">西方媒体视角 (外媒看中国 · 奇葩言论集锦)</span>
      <span class="news-category-count">1 条</span>
    </div>
        <a class="news-item" href="https://www.ithome.com/1/044/720.htm" target="_blank" rel="noopener" data-cat="meimei" data-summary="IT之家 12 月 20 日消息，据澎湃新闻报道，12 月 20 日，蔚来创始人、董事长、CEO 李斌在 NIO Day 2026 会后媒体沟通会上表示，3 年内，30 万元级别轿车市场的主要形态一定会变成智能电动旅行车。李斌提到，BBA（奔驰、宝马、奥迪）在大型 SUV 市场中已经失去定价权，燃油车占主流的趋势已经被逆转；而在高端轿车市场上，BBA 依旧占据牢固地位，当前中国 30 万元级别轿车市场的纯电渗透率大约只有两成，这个市场依旧是 BBA 的天下。在李斌看来，旅行车是轿车市场中最有希望挑战 BBA 市场地位的品类。他表示，“智能电动旅行车在空间、续航、驾驶操控方面达成了一个最优解，一定会成为一个主力产品形态。我们对 ET5T 的交付量很有信心。”李斌判断，“3 年内，30 万元级别" data-title="蔚来李斌：旅行车是轿车市场中最有希望挑战 BBA 市场地位的品类" data-date="12-20 14:55" data-source="IT之家">
          <span class="news-cat-tag cat-meimei">🌍 外媒视角</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-20 14:55</span>
          <span class="news-item-title">蔚来李斌：旅行车是轿车市场中最有希望挑战 BBA 市场地位的品类</span>
          <span class="news-value-point">💡 IT之家 12 月 20 日消息，据澎湃新闻报道，12 月 20 日，蔚来创始人、董事长、CEO 李斌在 NIO Day 2026 会后媒体沟通…</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-20 21:38（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
