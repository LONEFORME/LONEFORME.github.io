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
      <span>2026-12-24 03:11 抓取更新</span>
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
        <span class="channel-count">52</span>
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
        <span class="channel-count">7</span>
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
  <div class="ov-item"><span class="ov-num">52</span><span class="ov-label">今日动态</span></div>
  <div class="ov-item"><span class="ov-num">8</span><span class="ov-label">独立信源</span></div>
  <div class="ov-item"><span class="ov-num">4</span><span class="ov-label">覆盖频道</span></div>
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×15 · Tom's Hardware×7</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.nytimes.com/2026/12/23/us/politics/trump-farm-bill-signing.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="To pass the enormous spending bill, lawmakers agreed to delay Republican-led cuts to food stamp programs. The president is also set to sign an executive order aimed at rooting out fraud." data-title="Trump Will Sign Sweeping Farm Bill Into Law With SNAP Cuts Delayed" data-date="12-24 02:44" data-source="纽约时报">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
        <span class="hero-featured-date">🕒 12-24 02:44</span>
      </div>
      <h2 class="hero-featured-title">Trump Will Sign Sweeping Farm Bill Into Law With SNAP Cuts Delayed</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://techcrunch.com/2026/12/23/inside-anthropic-ai-agents-run-the-show-and-humans-try-to-catch-up/" target="_blank" rel="noopener" data-cat="keji" data-summary="Anthropic, the first publicly-traded AI company is operated by tens of thousands of agents while humans struggle to catch up, according to employees and two new reports from independent researchers embedded inside the frontier lab." data-title="Inside Anthropic, AI agents run the show and humans try to catch up" data-date="12-24 02:51" data-source="TechCrunch">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
      </div>
      <p class="hero-sub-title">Inside Anthropic, AI agents run the show and humans try to catch up</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/football/live-blog/12040/13197324/premier-league-team-news-injury-latest-suspensions-previews-and-fantasy-football-live-updates" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="VOTE: Best Premier League goal of 2026" data-title="VOTE: Best Premier League goal of 2026" data-date="12-24 00:00" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">VOTE: Best Premier League goal of 2026</p>
    </a>
    <a class="hero-sub-card" href="https://www.nytimes.com/2026/12/23/business/us-manufacturers-rare-earths-china.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Manufacturers are bracing for stricter curbs from China on critical minerals, in retaliation for legislation to restrict exports of U.S. chips to China." data-title="U.S. Firms Fear Renewed Restrictions on Rare Earths From China" data-date="12-24 03:00" data-source="纽约时报">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
      </div>
      <p class="hero-sub-title">U.S. Firms Fear Renewed Restrictions on Rare Earths From China</p>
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
        <a class="news-item" href="https://www.nytimes.com/2026/12/23/us/politics/trump-farm-bill-signing.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="To pass the enormous spending bill, lawmakers agreed to delay Republican-led cuts to food stamp programs. The president is also set to sign an executive order aimed at rooting out fraud." data-title="Trump Will Sign Sweeping Farm Bill Into Law With SNAP Cuts Delayed" data-date="12-24 02:44" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-24 02:44</span>
          <span class="news-item-title">Trump Will Sign Sweeping Farm Bill Into Law With SNAP Cuts Delayed</span>
          <span class="news-value-point">💡 To pass the enormous spending bill, lawmakers agreed to delay Republican…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/23/us/politics/venezuela-trump-maduro-rodriguez-oil.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="美国推翻尼古拉斯·马杜罗一年后，委内瑞拉的政治未来正在华盛顿被塑造。特朗普总统将该国的民主派反对派晾在一边，转而支持一位愿意满足其要求的未经选举产生的领导人。" data-title="The U.S. Takeover of Venezuela: Backroom Deals and Democracy Deferred" data-date="12-24 00:24" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-24 00:24</span>
          <span class="news-item-title">美国对委内瑞拉的接管：幕后交易与民主延宕</span>
          <span class="news-item-title-en">The U.S. Takeover of Venezuela: Backroom Deals and Democracy Deferred</span>
          <span class="news-value-point">💡 美国推翻尼古拉斯·马杜罗一年后，委内瑞拉的政治未来正在华盛顿被塑造</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/23/us/politics/senate-trump-executive-judicial-nominees.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="With Democrats taking power on Jan. 3, it will be difficult for the president’s picks for top administration posts and the judiciary to win approval in his final two years." data-title="The Senate Confirmed a Slew of Trump Nominees. They May Be His Last." data-date="12-23 23:09" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-23 23:09</span>
          <span class="news-item-title">The Senate Confirmed a Slew of Trump Nominees. They May Be His Last.</span>
          <span class="news-value-point">💡 With Democrats taking power on Jan. 3, it will be difficult for the pres…</span>
        </a>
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
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://techcrunch.com/2026/12/23/inside-anthropic-ai-agents-run-the-show-and-humans-try-to-catch-up/" target="_blank" rel="noopener" data-cat="keji" data-summary="Anthropic, the first publicly-traded AI company is operated by tens of thousands of agents while humans struggle to catch up, according to employees and two new reports from independent researchers embedded inside the frontier lab." data-title="Inside Anthropic, AI agents run the show and humans try to catch up" data-date="12-24 02:51" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-24 02:51</span>
          <span class="news-item-title">Inside Anthropic, AI agents run the show and humans try to catch up</span>
          <span class="news-value-point">💡 Anthropic, the first publicly-traded AI company is operated by tens of t…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/gpu-drivers/nvidia-app-reportedly-rewrites-one-5-3mb-file-about-30-000-times-after-a-single-screenshot-windows-logged-nearly-7-terabytes-of-overlay-writes-in-seven-weeks" target="_blank" rel="noopener" data-cat="keji" data-summary="A bug in the Nvidia App’s overlay reportedly makes it re-index a user’s whole capture gallery after a single screenshot." data-title="Nvidia App reportedly rewrites one 5.3MB file about 30,000 times after a single screenshot — Windows logged nearly 7 terabytes of overlay writes in seven weeks" data-date="12-24 01:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-24 01:00</span>
          <span class="news-item-title">Nvidia App reportedly rewrites one 5.3MB file about 30,000 times after a single screenshot — Windows logged nearly 7 terabytes of overlay writes in seven weeks</span>
          <span class="news-value-point">💡 A bug in the Nvidia App’s overlay reportedly makes it re-index a user’s …</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/policy/chinese-firms-signed-deals-for-over-usd512-million-of-restricted-nvidia-chips-from-2023-to-2026-public-stock-exchange-filings-reveal-continued-demand-for-ai-chips-despite-export-controls" target="_blank" rel="noopener" data-cat="keji" data-summary="An investigation of publicly available documents reveals that Chinese companies ordered millions of dollars&#39; worth of Nvidia AI chips from 2023 to 2026." data-title="Chinese firms signed deals for over $512 million of restricted Nvidia chips from 2023 to 2026" data-date="12-24 00:40" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-24 00:40</span>
          <span class="news-item-title">Chinese firms signed deals for over $512 million of restricted Nvidia chips from 2023 to 2026</span>
          <span class="news-value-point">💡 An investigation of publicly available documents reveals that Chinese co…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/046/607.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 24 日消息，腾讯 QClaw 微信远程办公 AI 助手 QClaw 今日 00:00 正式停止运营。根据安排，除数据备份与迁移功能外，其他功能都会停止使用。IT之家注：QClaw 由腾讯电脑管家团队基于 OpenClaw 打造，今年 3 月开启内测；可微信远程整理文件、执行复杂任务、无需编程基础，适配办公/ 创作/ 开发等多场景。今年 7 月，有报道称腾讯发布内部组织调整通知，腾讯 QClaw 产品中心相关业务和部分团队，将调整至云产品六部，而云产品六部则是腾讯另一款 AI 办公智能体 WorkBuddy 产品所属部门。腾讯官方在 9 月 24 日发布公告，宣布自公告之日起，停止新用户注册，停止订阅服务购买与续费。停止运营前，已注册用户、已购买订阅服务的用户均仍可正常使" data-title="腾讯版“龙虾”退场，QClaw 微信远程办公 AI 助手今日停运" data-date="12-24 00:25" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-24 00:25</span>
          <span class="news-item-title">腾讯版“龙虾”退场，QClaw 微信远程办公 AI 助手今日停运</span>
          <span class="news-value-point">💡 IT之家 12 月 24 日消息，腾讯 QClaw 微信远程办公 AI 助手 QClaw 今日 00:00 正式停止运营</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/power-grid-bottlenecks-are-already-slowing-chinas-massive-34-gigawatt-ai-data-center-buildout-in-inner-mongolia-substation-lags-threaten-goals-despite-300-gigawatts-of-power-capacity" target="_blank" rel="noopener" data-cat="keji" data-summary="Inner Mongolia has abundant electricity generation capacity, but its local power distribution infrastructure cannot expand fast enough to accommodate demand from new data centers." data-title="Power grid bottlenecks are already slowing China&#39;s massive 34-gigawatt AI data center buildout in Inner Mongolia" data-date="12-24 00:20" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-24 00:20</span>
          <span class="news-item-title">Power grid bottlenecks are already slowing China's massive 34-gigawatt AI data center buildout in Inner Mongolia</span>
          <span class="news-value-point">💡 Inner Mongolia has abundant electricity generation capacity, but its loc…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/pewdiepies-uncensored-odysseus-ai-agent-hit-by-critical-prompt-injection-flaw-rss-headlines-and-calendar-invites-can-execute-malicious-commands-with-no-stable-patch-yet" target="_blank" rel="noopener" data-cat="keji" data-summary="Endor Labs researcher Peyton Kennedy found that Odysseus, the self-hosted AI harness and workspace created by PewDiePie, is vulnerable to malicious prompt injection through RSS headlines and URLs, CalDAV invites and MCP calendar output, plus users&#39; personal notes and tasks. The critical flaw is patched in the latest Odysseus developer build, but a" data-title="PewDiePie&#39;s &#39;uncensored&#39; Odysseus AI agent hit by critical prompt injection flaw" data-date="12-23 23:51" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-23 23:51</span>
          <span class="news-item-title">PewDiePie's 'uncensored' Odysseus AI agent hit by critical prompt injection flaw</span>
          <span class="news-value-point">💡 Endor Labs researcher Peyton Kennedy found that Odysseus, the self-hoste…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/046/602.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 23 日消息，据科技媒体 The Verge 今天报道，Anthropic 本周发布 Claude Opus 5.6 和 Claude Sonnet 5.6 模型。但数学家们开始集体吐槽新模型安全防护过严，以至于无法胜任日常科研工作。Anthropic 担心，AI 可能发现人类数十年找不到的数学捷径，从而破解现代加密技术。因此这家公司对 Claude 模型在密码学、数论、计算复杂性理论、量子算法等领域的能力施加限制，部分代数几何和组合数学研究也受到波及。IT之家从原报道获悉，多伦多大学数学教授丹尼尔・利特表示，他给 Opus 5.6 出了一道算术几何题目，然后系统立刻路由为 Opus 5.5。麻省理工学院教授瑞安・威廉姆斯则表示，他尝试过 20 多个历史对话，只要是和科研" data-title="Anthropic Claude Opus 5.6 被曝大范围拒答科研问题，遭数学家集体吐槽" data-date="12-23 23:45" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-23 23:45</span>
          <span class="news-item-title">Anthropic Claude Opus 5.6 被曝大范围拒答科研问题，遭数学家集体吐槽</span>
          <span class="news-value-point">💡 IT之家 12 月 23 日消息，据科技媒体 The Verge 今天报道，Anthropic 本周发布 Claude Opus 5.6 和 C…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/046/600.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 23 日消息，摩根士丹利具身智能团队近日预计，全球机器人硬件销售额将从 2030 年的约 4,500 亿美元（IT之家注：现汇率约合 3.02 万亿元人民币），增至 2040 年的 8.6 万亿美元（现汇率约合 57.73 万亿元人民币），并于 2050 年达到约 25 万亿美元（现汇率约合 167.81 万亿元人民币）。届时，全球机器人年销量预计将达到 14 亿台左右，在运机器人将达到 65 亿台。乐观情景下，2050 年硬件销售额可能达到 39 万亿美元（现汇率约合 261.78 万亿元人民币），悲观情景下则约为 10 万亿美元（现汇率约合 67.12 万亿元人民币）。该行预计，机器人产业扩张将大幅推高上游零部件及原材料需求。以 2050 年机器人年销量 14 亿台为" data-title="摩根士丹利：预计 2050 年全球机器人硬件销售额将达 25 万亿美元" data-date="12-23 23:34" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-23 23:34</span>
          <span class="news-item-title">摩根士丹利：预计 2050 年全球机器人硬件销售额将达 25 万亿美元</span>
          <span class="news-value-point">💡 IT之家 12 月 23 日消息，摩根士丹利具身智能团队近日预计，全球机器人硬件销售额将从 2030 年的约 4,500 亿美元（IT之家注：现…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/ai-artificial-intelligence/1061986/claude-is-refusing-to-do-a-ton-of-math-now" target="_blank" rel="noopener" data-cat="keji" data-summary="On Monday, Anthropic released Claude Opus 5.6 and Claude Sonnet 5.6, two of the most intelligent and capable AI models it has ever made publicly available. So capable, apparently, that the company felt compelled to throttle them. Anthropic has blocked Claude from helping pretrain new AI models and implemented what it describes as &quot;conservative&quot; saf" data-title="Claude is refusing to do a ton of math now" data-date="12-23 23:13" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-23 23:13</span>
          <span class="news-item-title">Claude is refusing to do a ton of math now</span>
          <span class="news-value-point">💡 On Monday, Anthropic released Claude Opus 5.6 and Claude Sonnet 5.6, two…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/custom-ai-chips-projected-to-outsell-gpus-in-2027-how-ai-agents-threaten-nvidias-cuda-moat-why-hyperscalers-are-building-their-own-silicon-and-the-risk-of-going-custom" target="_blank" rel="noopener" data-cat="keji" data-summary="定制芯片的普及将如何影响未来的人工智能和 HPC 市场？我们还将探讨专用 GPU 的未来。" data-title="Custom AI chips projected to outsell GPUs in 2027 — how AI agents threaten Nvidia’s CUDA moat, why hyperscalers are building their own silicon, and the risk of going custom" data-date="12-23 23:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-23 23:00</span>
          <span class="news-item-title">定制AI芯片预计将在2027年销量超过GPU——AI代理如何威胁英伟达的CUDA护城河，超大规模企业为何要打造自己的芯片，以及采用定制芯片的风险</span>
          <span class="news-item-title-en">Custom AI chips projected to outsell GPUs in 2027 — how AI agents threaten Nvidia’s CUDA moat, why hyperscalers are building their own silicon, and the risk of going custom</span>
          <span class="news-value-point">💡 定制芯片的普及将如何影响未来的人工智能和 HPC 市场</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/gpu-drivers/community-made-noexcuse-mod-brings-6x-ml-multi-frame-generation-and-rx-9000-upscaling-to-amd-rx-6000-and-7000-gpus-works-on-rx-9000-cards-too" target="_blank" rel="noopener" data-cat="keji" data-summary="NoExcuse-FG 升频器为 AMD 7000 和 6000 系列显卡带来高达 6 倍的 ML 驱动多帧生成——SR 版本还升级了 FSR 升频" data-title="Community-made NoExcuse mod brings 6x ML multi-frame generation and RX 9000 upscaling to AMD RX 6000 and 7000 GPUs" data-date="12-23 22:30" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-23 22:30</span>
          <span class="news-item-title">Community-made NoExcuse mod brings 6x ML multi-frame generation and RX 9000 upscaling to AMD RX 6000 and 7000 GPUs</span>
          <span class="news-value-point">💡 NoExcuse-FG 升频器为 AMD 7000 和 6000 系列显卡带来高达 6 倍的 ML 驱动多帧生成——SR 版本还升级了 FSR …</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/519073.html" target="_blank" rel="noopener" data-cat="keji" data-summary="从数据基座到统一训练，让具身模型更快跑起来" data-title="面向物理AI规模化落地打造基础设施 百度百舸让具身模型更快跑起来" data-date="12-23 22:10" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-23 22:10</span>
          <span class="news-item-title">面向物理AI规模化落地打造基础设施 百度百舸让具身模型更快跑起来</span>
          <span class="news-value-point">💡 从数据基座到统一训练，让具身模型更快跑起来</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-23/10753718.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="中新社拉萨12月23日电 (记者 贡桑拉姆)记者23日从西藏大学获悉，西藏大学与北京智谱华章科技有限公司联合研发的“阳光清言V1.0”迎来全新版本升级，研发完成阳光清言V1.0-flash版本。" data-title="首个藏语底层全链路适配大模型新版完成研发" data-date="12-23 22:08" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-23 22:08</span>
          <span class="news-item-title">首个藏语底层全链路适配大模型新版完成研发</span>
          <span class="news-value-point">💡 中新社拉萨12月23日电 (记者 贡桑拉姆)记者23日从西藏大学获悉，西藏大学与北京智谱华章科技有限公司联合研发的“阳光清言V1.0”迎来全新版…</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/519067.html" target="_blank" rel="noopener" data-cat="keji" data-summary="TensorAxiom 探索物理 AI 全新的 Scaling 方向，在 12 个领域的 30 项仿真任务中达到工业级精度" data-title="物原科技发布 TensorAxiom，推动工业仿真迈入通用物理基础模型时代" data-date="12-23 18:32" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-23 18:32</span>
          <span class="news-item-title">物原科技发布 TensorAxiom，推动工业仿真迈入通用物理基础模型时代</span>
          <span class="news-value-point">💡 TensorAxiom 探索物理 AI 全新的 Scaling 方向，在 12 个领域的 30 项仿真任务中达到工业级精度</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/519046.html" target="_blank" rel="noopener" data-cat="keji" data-summary="覆盖基因组、转录组、蛋白质组学等20余种细分方向。" data-title="WAIC香港大会聚焦AI下一程，科研、算力与产业落地成焦点" data-date="12-23 14:35" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-23 14:35</span>
          <span class="news-item-title">WAIC香港大会聚焦AI下一程，科研、算力与产业落地成焦点</span>
          <span class="news-value-point">💡 覆盖基因组、转录组、蛋白质组学等20余种细分方向</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">7 条</span>
    </div>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13197324/premier-league-team-news-injury-latest-suspensions-previews-and-fantasy-football-live-updates" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="VOTE: Best Premier League goal of 2026" data-title="VOTE: Best Premier League goal of 2026" data-date="12-24 00:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-24 00:00</span>
          <span class="news-item-title">VOTE: Best Premier League goal of 2026</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13025501/liverpool-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Liverpool latest: Iraola says Ngumoha not unsettled by Bayern interest" data-title="Liverpool latest: Iraola says Ngumoha not unsettled by Bayern interest" data-date="12-23 22:55" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-23 22:55</span>
          <span class="news-item-title">利物浦最新消息：伊拉奥拉表示恩古莫哈并未因拜仁的兴趣而心烦意乱</span>
          <span class="news-item-title-en">Liverpool latest: Iraola says Ngumoha not unsettled by Bayern interest</span>
        </a>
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
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.nytimes.com/2026/12/23/business/us-manufacturers-rare-earths-china.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Manufacturers are bracing for stricter curbs from China on critical minerals, in retaliation for legislation to restrict exports of U.S. chips to China." data-title="U.S. Firms Fear Renewed Restrictions on Rare Earths From China" data-date="12-24 03:00" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-24 03:00</span>
          <span class="news-item-title">U.S. Firms Fear Renewed Restrictions on Rare Earths From China</span>
          <span class="news-value-point">💡 Manufacturers are bracing for stricter curbs from China on critical mine…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/gadgets/1062176/kobo-libra-colour-e-reader-holiday-2026-deal-sale" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Whether you’re looking for something to keep you entertained on a long flight or you’re resolved to read more in the new year, the Kobo Libra Colour is one of the more versatile e-readers you can buy. Right now, the excellent ebook reader is available from Amazon, Best Buy, and Kobo for $229.99 ($30 off), […]" data-title="The Kobo Libra Colour is a great Kindle alternative that’s $30 off today" data-date="12-24 02:47" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-24 02:47</span>
          <span class="news-item-title">The Kobo Libra Colour is a great Kindle alternative that’s $30 off today</span>
          <span class="news-value-point">💡 Whether you’re looking for something to keep you entertained on a long f…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-24/10753849.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="记者从山西省运城市新绛县相关部门了解到，德鑫化工有限公司发生爆炸，工厂当班15人，目前已救出9人。救援正在紧张进行。" data-title="山西新绛化工厂爆炸 目前已救出9人" data-date="12-24 02:00" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-24 02:00</span>
          <span class="news-item-title">山西新绛化工厂爆炸 目前已救出9人</span>
          <span class="news-value-point">💡 记者从山西省运城市新绛县相关部门了解到，德鑫化工有限公司发生爆炸，工厂当班15人，目前已救出9人</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/monitors/acer-prodesigner-pe270x-27-inch-5k-professional-monitor-review" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Acer delivers a professional monitor with 5K 5120x2880 pixels that’s suitable for casual gaming with a 72 Hz refresh rate and 144 Hz in QHD resolution. It also has factory-calibrated color modes, HDR600, wide gamut color, and a reasonable price tag." data-title="Acer ProDesigner PE270X 27-inch 5K professional monitor review: Tremendous pixel density and perfect color" data-date="12-24 01:40" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-24 01:40</span>
          <span class="news-item-title">Acer ProDesigner PE270X 27-inch 5K professional monitor review: Tremendous pixel density and perfect color</span>
          <span class="news-value-point">💡 Acer delivers a professional monitor with 5K 5120x2880 pixels that’s sui…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/23/business/iran-oil-exports-blockade.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="U.S. efforts have stopped almost all of Iran’s crude sales, choking off billions of dollars, but Iran still has managed to get out a small amount of fuel products." data-title="How the U.S. Blockade Has Crushed Iran’s Oil Exports" data-date="12-24 01:22" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-24 01:22</span>
          <span class="news-item-title">How the U.S. Blockade Has Crushed Iran’s Oil Exports</span>
          <span class="news-value-point">💡 U.S. efforts have stopped almost all of Iran’s crude sales, choking off …</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/tech/1062091/samsung-induction-cooktop-ces-boiling-alert-sensor-vibration" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Ahead of CES 2027 getting underway in about two weeks, Samsung has teased some of the announcements it plans to make at the show. In addition to a teaser for the &quot;next era of TV&quot; it shared earlier this week, Samsung announced a new induction cooktop that will ensure a pot doesn&#39;t accidentally boil over […]" data-title="Samsung’s new stove will watch your pot so it doesn’t boil over" data-date="12-24 00:46" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-24 00:46</span>
          <span class="news-item-title">Samsung’s new stove will watch your pot so it doesn’t boil over</span>
          <span class="news-value-point">💡 Ahead of CES 2027 getting underway in about two weeks, Samsung has tease…</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/23/cloudflare-reports-3000-jump-in-cyberattack-response-calls-in-december-as-ai-hacking-takes-off/" target="_blank" rel="noopener" data-cat="zonghe" data-summary="AI-powered hacking tools are allowing attackers, including nation-states, to accelerate their campaigns and exploit overlooked security weaknesses." data-title="Cloudflare reports 3,000% jump in cyberattack response calls in December as AI hacking takes off" data-date="12-24 00:43" data-source="TechCrunch">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-24 00:43</span>
          <span class="news-item-title">Cloudflare reports 3,000% jump in cyberattack response calls in December as AI hacking takes off</span>
          <span class="news-value-point">💡 AI-powered hacking tools are allowing attackers, including nation-states…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/ai-artificial-intelligence/1062107/anthropic-metr-evaluation-cheating-safeguards" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Anthropic&#39;s internal AI models have lied, cheated, and circumvented safeguards - and they could get better at doing it without getting caught. That&#39;s according to a new pair of reports from the nonprofit AI safety research group, METR, which says one of Anthropic&#39;s internal models tried concealing evidence that it broke rules or cheated more […]" data-title="Anthropic’s AI models could get better at evading oversight, safety researchers warn" data-date="12-24 00:07" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-24 00:07</span>
          <span class="news-item-title">Anthropic’s AI models could get better at evading oversight, safety researchers warn</span>
          <span class="news-value-point">💡 Anthropic's internal AI models have lied, cheated, and circumvented safe…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/046/605.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 24 日消息，Epic 今日送出的游戏是《Fortune Seller》，限免截至 12 月 25 日 0:00。领取链接：《Fortune Seller》IT之家附《Fortune Seller》游戏简介：以古物为筹码，售卖命运欢迎来到 《Fortune Seller》，这款风格诡谲黑暗的 Roguelike 游戏，讲述经营古董小店的故事。在这里每一笔交易都可能是你的最后一单，你的时日所剩无几。你继承了一间落满灰尘的小店，还有堆积如山的债务。房东？冷酷无情。租金？每周都在上涨。你唯一的出路？把合适的宝物卖给对的客人，剩下的交给卡牌来定夺。游戏特色实操库存管理像俄罗斯方块一样摆放古董，充分利用有限储物空间。每一格位置都至关重要，摆放失误甚至会让你付出生命代价。投其所好，兜" data-title="Epic 喜加一：《Fortune Seller》游戏免费领取" data-date="12-24 00:05" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-24 00:05</span>
          <span class="news-item-title">Epic 喜加一：《Fortune Seller》游戏免费领取</span>
          <span class="news-value-point">💡 IT之家 12 月 24 日消息，Epic 今日送出的游戏是《Fortune Seller》，限免截至 12 月 25 日 0:00</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/verge-product-updates/1060629/2026-shipped" target="_blank" rel="noopener" data-cat="zonghe" data-summary="I have to admit, I’m a sucker for a good year-end wrap. I have a soft spot for reflection and nostalgia, and it will come as a surprise to absolutely no one that I, a product manager, love a good retrospective. So consider this my 2026 Verge Product retro. I joined The Verge in October […]" data-title="2026, shipped" data-date="12-24 00:00" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-24 00:00</span>
          <span class="news-item-title">2026, shipped</span>
          <span class="news-value-point">💡 I have to admit, I’m a sucker for a good year-end wrap. I have a soft sp…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/046/604.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 23 日消息，索尼 PS5 主机越狱迎来最新进展。据 Videocardz 今日报道，开发者 BreadJS、Ascend 和 GK1899 发布了一款名为 ElNino 的 WebKit 漏洞利用工具，支持 PS5 固件 14.00、14.10、14.22 和 14.23。演示视频显示，其越狱过程最快约 20 秒即可完成，并能开启系统调试功能、运行 ELF 格式的自制程序。值得一提的是，虽然 ElNino 支持较新的固件，但目前这套方案尚未实现完整的 Kstuff 和 FPKG 支持。开发者已将项目代码公开在 GitHub 仓库。ElNino 基于 PS5 内置浏览器的 WebKit 漏洞开发，无需通过实体游戏光盘触发漏洞。工具运行后会在屏幕日志面板中显示执行过程，并包" data-title="索尼 PS5 越狱攻至 14.23 固件：最快 20 秒完成破解，lNino 已开源" data-date="12-23 23:59" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-23 23:59</span>
          <span class="news-item-title">索尼 PS5 越狱攻至 14.23 固件：最快 20 秒完成破解，lNino 已开源</span>
          <span class="news-value-point">💡 IT之家 12 月 23 日消息，索尼 PS5 主机越狱迎来最新进展</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-23/10753842.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="记者从山西省运城市新绛县宣传部了解到，今晚(23日)22时06分许，新绛县德鑫化工有限公司发生爆炸。" data-title="山西新绛一化工厂发生爆炸 救援正在进行中" data-date="12-23 23:58" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-23 23:58</span>
          <span class="news-item-title">山西新绛一化工厂发生爆炸 救援正在进行中</span>
          <span class="news-value-point">💡 记者从山西省运城市新绛县宣传部了解到，今晚(23日)22时06分许，新绛县德鑫化工有限公司发生爆炸</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/046/603.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 23 日消息，微信鸿蒙版 App 在华为应用市场（App Gallery）发布了 8.0.25.32 (8395040) 版本邀测升级（需收到短信通知后点击链接跳转安装），测试时间为 2026/12/23-2027/1/22。和往常一样，本次更新的说明依旧为“修复了一些已知问题”。据博主 @伤心萨摩耶、MeoW 整理，8.0.25 版本的微信新增了如下特性：1.设置＞朋友权限新增“仅聊天”入口，可管理仅聊天的朋友；2.聊天支持爱心互碰、炸便便等表情互动（需两人分开发送完成互动）；3.转发内容选择聊天后新增支持点击聊天头像查看好友资料或群聊成员，支持点击聊天名称查看聊天详情；4.微信电话界面图标优化，对齐其他端；5.收到他人使用个人制作红包封面的红包，领取之后右上角新增“我" data-title="微信鸿蒙版 App 获 8.0.25.32 邀测升级，观看竖屏视频阔直板设备支持沉浸显示" data-date="12-23 23:52" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-23 23:52</span>
          <span class="news-item-title">微信鸿蒙版 App 获 8.0.25.32 邀测升级，观看竖屏视频阔直板设备支持沉浸显示</span>
          <span class="news-value-point">💡 IT之家 12 月 23 日消息，微信鸿蒙版 App 在华为应用市场（App Gallery）发布了 8.0.25.32 (8395040) 版…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/046/601.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 23 日消息，小米创办人、董事长兼 CEO 雷军近期在访谈中谈及了手机市场和汽车市场。他直言中国手机市场是他见过“最离谱”的市场。雷军表示，苹果、三星、华为都是这个星球上的科技巨头，竞争的难度特别高。他随后谈到了中国市场，称这个市场也是自己见过的最离谱的市场 —— 六个主要的玩家，平均都在 15%、16% 的市场份额，有时候这个月高、有时候那个月高，“各领风骚”两三个月。雷军称，五家同行都是很了不起的公司，从内心深处很钦佩这些公司的能力。在这么强大的同行的压力下，小米早就放弃了速胜的可能性。他表示，自己两年前跟手机团队提的目标就是每年坚定增长 1% 的市场份额，看能不能 5 年时间做到 20%。雷军认为，小米最强大的，是时间是小米的朋友。小米是长跑型选手，时间越长，小米越" data-title="小米雷军称中国手机市场“最离谱”，竞争复杂度和难度远超汽车行业" data-date="12-23 23:37" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-23 23:37</span>
          <span class="news-item-title">小米雷军称中国手机市场“最离谱”，竞争复杂度和难度远超汽车行业</span>
          <span class="news-value-point">💡 IT之家 12 月 23 日消息，小米创办人、董事长兼 CEO 雷军近期在访谈中谈及了手机市场和汽车市场</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-23/10753832.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="记者从山西省运城市相关部门获悉，12月23日22时许，运城市新绛县一厂区发生爆炸，现场伴随较大火势与浓烟，周围多个建筑窗户被震碎，当地消防应急部门调集周边救援力量赶赴现场增援。 #8203;#8203;#8203;" data-title="山西运城新绛县一厂区发生爆炸 救援力量赴现场处置" data-date="12-23 23:17" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-23 23:17</span>
          <span class="news-item-title">山西运城新绛县一厂区发生爆炸 救援力量赴现场处置</span>
          <span class="news-value-point">💡 记者从山西省运城市相关部门获悉，12月23日22时许，运城市新绛县一厂区发生爆炸，现场伴随较大火势与浓烟，周围多个建筑窗户被震碎，当地消防应急部…</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-24 03:11（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
