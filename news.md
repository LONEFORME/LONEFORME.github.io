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
      <span>2026-12-26 22:22 抓取更新</span>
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
        <span class="channel-count">53</span>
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
        <span class="channel-count">8</span>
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
  <div class="ov-item"><span class="ov-num">53</span><span class="ov-label">今日动态</span></div>
  <div class="ov-item"><span class="ov-num">7</span><span class="ov-label">独立信源</span></div>
  <div class="ov-item"><span class="ov-num">4</span><span class="ov-label">覆盖频道</span></div>
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×19 · IT之家×10</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.chinanews.com.cn/gj/2026/12-26/10755410.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="七十多年来，中国通过一个个接续推进的五年规划，为国家发展擘画蓝图。如今，这一长期坚持的发展实践正引起西方国家领导人的关注。" data-title="世界发展越快，越需长远眼光" data-date="12-26 21:43" data-source="中国新闻网">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
        <span class="hero-featured-date">🕒 12-26 21:43</span>
      </div>
      <h2 class="hero-featured-title">世界发展越快，越需长远眼光</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-startup-crams-26-4b-reasoning-model-into-4-8gb-file-for-fanless-macbook-air-and-8gb-nvidia-gpus-neutrino-2-hits-102-tokens-per-second-but-early-testers-report-endless-loops" target="_blank" rel="noopener" data-cat="keji" data-summary="Fermion Research 的 Neutrino-2 将 Thinking Machines Lab 的 Inkling 2 Mini 压缩至 4.8GB，小到足以装入 16GB 的 MacBook Air。" data-title="AI startup crams 26.4B reasoning model into 4.8GB file for fanless MacBook Air and 8GB Nvidia GPUs — Neutrino-2 hits 102 tokens per second, but early testers report endless loops" data-date="12-26 22:00" data-source="Tom's Hardware">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
      </div>
      <p class="hero-sub-title">人工智能初创公司将264亿参数的推理模型压缩到4.8GB的文件中，适用于无风扇的MacBook Air和8GB的Nvidia GPU——Neutrino-2的运行速度达到每秒102个token，但早期测试人员报告称出现了无限循环</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/football/celtic-vs-motherwell/live/558447" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Jota starts for Celtic vs Motherwell LIVE!" data-title="Jota starts for Celtic vs Motherwell LIVE!" data-date="12-26 21:45" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">若塔将首发出战凯尔特人对阵马瑟韦尔的比赛，敬请观看直播！</p>
    </a>
    <a class="hero-sub-card" href="https://www.nytimes.com/2026/12/26/world/europe/russia-siberia-village-ukraine-war-dead.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="在俄罗斯广袤领土上的偏远贫困地区，被派往乌克兰参战的数千名士兵的死亡给城镇和村庄留下了不可磨灭的印记。" data-title="In Russia, the Human Cost of Putin’s War Is Borne Far From Moscow" data-date="12-26 22:20" data-source="纽约时报">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
      </div>
      <p class="hero-sub-title">在俄罗斯，普京战争的人员伤亡代价主要由莫斯科以外的地区承担</p>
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
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-26/10755410.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="七十多年来，中国通过一个个接续推进的五年规划，为国家发展擘画蓝图。如今，这一长期坚持的发展实践正引起西方国家领导人的关注。" data-title="世界发展越快，越需长远眼光" data-date="12-26 21:43" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-26 21:43</span>
          <span class="news-item-title">世界发展越快，越需长远眼光</span>
          <span class="news-value-point">💡 七十多年来，中国通过一个个接续推进的五年规划，为国家发展擘画蓝图</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-26/10755405.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月26日电 (记者 马帅莎)据中国航天科技集团消息，北京时间12月26日19时40分，中国在酒泉卫星发射中心使用长征四号乙运载火箭，将遥感五十六号04-09星发射升空，卫星顺利进入预定轨道，发射任务取得圆满成功。" data-title="中国成功发射遥感五十六号04" data-date="12-26 21:29" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-26 21:29</span>
          <span class="news-item-title">中国成功发射遥感五十六号04</span>
          <span class="news-value-point">💡 中新社北京12月26日电 (记者 马帅莎)据中国航天科技集团消息，北京时间12月26日19时40分，中国在酒泉卫星发射中心使用长征四号乙运载火箭…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/25/world/europe/russia-ukraine-cease-fire.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="由特朗普政府斡旋达成的停火协议是计划在假日季实施的三项停火协议中的第一项。" data-title="Russia Hammers Kyiv After Christmas Cease" data-date="12-26 21:11" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-26 21:11</span>
          <span class="news-item-title">圣诞节停火后，俄罗斯猛攻基辅</span>
          <span class="news-item-title-en">Russia Hammers Kyiv After Christmas Cease</span>
          <span class="news-value-point">💡 由特朗普政府斡旋达成的停火协议是计划在假日季实施的三项停火协议中的第一项</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-26/10755383.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网银川12月26日电 (记者 李佩珊)宁夏银川市第十七届人民代表大会第一次会议12月26日选举马秀兰为银川市人民政府市长。" data-title="马秀兰当选银川市人民政府市长" data-date="12-26 20:55" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-26 20:55</span>
          <span class="news-item-title">马秀兰当选银川市人民政府市长</span>
          <span class="news-value-point">💡 中新网银川12月26日电 (记者 李佩珊)宁夏银川市第十七届人民代表大会第一次会议12月26日选举马秀兰为银川市人民政府市长</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-26/10755386.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月26日电 据俄罗斯卫星通讯社26日报道，俄罗斯国防部表示，俄空天军从普列谢茨克航天发射场成功发射一枚“联盟-2.1b”运载火箭。" data-title="俄罗斯国防部：俄发射“联盟" data-date="12-26 20:43" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-26 20:43</span>
          <span class="news-item-title">俄罗斯国防部：俄发射“联盟</span>
          <span class="news-value-point">💡 中新网12月26日电 据俄罗斯卫星通讯社26日报道，俄罗斯国防部表示，俄空天军从普列谢茨克航天发射场成功发射一枚“联盟-2.1b”运载火箭</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-26/10755372.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中国式现代化，民生为大。2026年，习近平总书记深入多地考察调研，始终关注民生冷暖。一句句暖心问候、一份份谆谆嘱托，定格下总书记对百姓的真挚情谊，彰显人民领袖深厚的为民情怀。" data-title="微视频｜步履不停 民生为要" data-date="12-26 20:39" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-26 20:39</span>
          <span class="news-item-title">微视频｜步履不停 民生为要</span>
          <span class="news-value-point">💡 中国式现代化，民生为大</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-26/10755362.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京12月26日电 (马帅莎 张艳)北京时间12月26日19时40分，我国在酒泉卫星发射中心使用长征四号乙运载火箭，成功将遥感五十六号04一09星发射升空，卫星顺利进入预定轨道，发射任务取得圆满成功。该卫星主要用于科学试验、国土资源普查、农产品估产和防灾减灾等领域。" data-title="我国成功发射遥感五十六号04" data-date="12-26 20:15" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-26 20:15</span>
          <span class="news-item-title">我国成功发射遥感五十六号04</span>
          <span class="news-value-point">💡 中新网北京12月26日电 (马帅莎 张艳)北京时间12月26日19时40分，我国在酒泉卫星发射中心使用长征四号乙运载火箭，成功将遥感五十六号04…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-26/10755361.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="新华社酒泉12月26日电(李国利、张艳)12月26日19时40分，我国在酒泉卫星发射中心使用长征四号乙运载火箭，成功将遥感五十六号04-09星发射升空，卫星顺利进入预定轨道，发射任务取得圆满成功。" data-title="我国成功发射遥感五十六号04" data-date="12-26 20:15" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-26 20:15</span>
          <span class="news-item-title">我国成功发射遥感五十六号04</span>
          <span class="news-value-point">💡 新华社酒泉12月26日电(李国利、张艳)12月26日19时40分，我国在酒泉卫星发射中心使用长征四号乙运载火箭，成功将遥感五十六号04-09星发…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-26/10755353.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网茂名12月26日电 (记者 梁盛)26日，中国共产党茂名市第十三届委员会第一次全体会议召开，选举产生新一届市委领导班子。" data-title="广东茂名市选举产生新一届市委领导班子" data-date="12-26 19:57" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-26 19:57</span>
          <span class="news-item-title">广东茂名市选举产生新一届市委领导班子</span>
          <span class="news-value-point">💡 中新网茂名12月26日电 (记者 梁盛)26日，中国共产党茂名市第十三届委员会第一次全体会议召开，选举产生新一届市委领导班子</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/26/world/middleeast/israel-protests-netanyahu-eisenkot.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="前总理本雅明·内塔尼亚胡的右翼支持者预计将于周六在特拉维夫举行抗议活动。此前的集会曾演变为暴力和反阿拉伯袭击。" data-title="Thousands Set to Heed Netanyahu’s Call for New Antigovernment Rally in Israel" data-date="12-26 19:49" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-26 19:49</span>
          <span class="news-item-title">数千人准备响应内塔尼亚胡的号召，在以色列举行新的反政府集会</span>
          <span class="news-item-title-en">Thousands Set to Heed Netanyahu’s Call for New Antigovernment Rally in Israel</span>
          <span class="news-value-point">💡 前总理本雅明·内塔尼亚胡的右翼支持者预计将于周六在特拉维夫举行抗议活动</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/26/us/politics/heres-how-lawmakers-forced-votes-the-gop-tried-to-avoid.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="本届国会期间，持异见的共和党人和态度坚决的民主党人屡次使用一种此前鲜有成功的策略，创纪录地多次掌控了众议院的议事进程。" data-title="Here’s How Lawmakers Forced Votes the G.O.P. Tried to Avoid" data-date="12-26 18:01" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-26 18:01</span>
          <span class="news-item-title">以下是议员们如何强行进行共和党试图避免的投票</span>
          <span class="news-item-title-en">Here’s How Lawmakers Forced Votes the G.O.P. Tried to Avoid</span>
          <span class="news-value-point">💡 本届国会期间，持异见的共和党人和态度坚决的民主党人屡次使用一种此前鲜有成功的策略，创纪录地多次掌控了众议院的议事进程</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/26/us/politics/vance-gop-economic-crossroads.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="在特朗普时代被边缘化的老派小政府共和党人希望在2028年总统大选之前夺回影响力。" data-title="G.O.P. Arrives at an Economic Crossroads as Vance Makes a Populist Push" data-date="12-26 18:01" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-26 18:01</span>
          <span class="news-item-title">随着万斯推动民粹主义，共和党正处于经济十字路口</span>
          <span class="news-item-title-en">G.O.P. Arrives at an Economic Crossroads as Vance Makes a Populist Push</span>
          <span class="news-value-point">💡 在特朗普时代被边缘化的老派小政府共和党人希望在2028年总统大选之前夺回影响力</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-26/10755303.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="作者：噶哇扎西 王宏蕾 朱翠平" data-title="【天路长歌】图说西藏" data-date="12-26 17:40" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-26 17:40</span>
          <span class="news-item-title">【天路长歌】图说西藏</span>
          <span class="news-value-point">💡 作者：噶哇扎西 王宏蕾 朱翠平</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-26/10755302.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="12月18日，日本政府内阁会议正式通过新版“安保三文件”(下称新版三文件)，即《国家安全保障战略》《国家防卫战略》及《防卫力量整备计划》，将防卫费增幅提到战后最高，强化进攻性军事力量，并称将研究引进核动力潜艇，引发日本国内舆论及国际各方高度警惕与强烈反对。" data-title="日本新版“安保三文件”的三重危险转向（环球热点）" data-date="12-26 17:36" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-26 17:36</span>
          <span class="news-item-title">日本新版“安保三文件”的三重危险转向（环球热点）</span>
          <span class="news-value-point">💡 12月18日，日本政府内阁会议正式通过新版“安保三文件”(下称新版三文件)，即《国家安全保障战略》《国家防卫战略》及《防卫力量整备计划》，将防卫…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-26/10755301.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="25日，日本政府在内阁会议上通过2027财年预算案，其中防卫费接近13.4万亿日元，连续第15年创下新高。" data-title="日本2027财年防卫预算再创新高 民众集会抗议扩军备武" data-date="12-26 17:33" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-26 17:33</span>
          <span class="news-item-title">日本2027财年防卫预算再创新高 民众集会抗议扩军备武</span>
          <span class="news-value-point">💡 25日，日本政府在内阁会议上通过2027财年预算案，其中防卫费接近13.4万亿日元，连续第15年创下新高</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-startup-crams-26-4b-reasoning-model-into-4-8gb-file-for-fanless-macbook-air-and-8gb-nvidia-gpus-neutrino-2-hits-102-tokens-per-second-but-early-testers-report-endless-loops" target="_blank" rel="noopener" data-cat="keji" data-summary="Fermion Research 的 Neutrino-2 将 Thinking Machines Lab 的 Inkling 2 Mini 压缩至 4.8GB，小到足以装入 16GB 的 MacBook Air。" data-title="AI startup crams 26.4B reasoning model into 4.8GB file for fanless MacBook Air and 8GB Nvidia GPUs — Neutrino-2 hits 102 tokens per second, but early testers report endless loops" data-date="12-26 22:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-26 22:00</span>
          <span class="news-item-title">人工智能初创公司将264亿参数的推理模型压缩到4.8GB的文件中，适用于无风扇的MacBook Air和8GB的Nvidia GPU——Neutrino-2的运行速度达到每秒102个token，但早期测试人员报告称出现了无限循环</span>
          <span class="news-item-title-en">AI startup crams 26.4B reasoning model into 4.8GB file for fanless MacBook Air and 8GB Nvidia GPUs — Neutrino-2 hits 102 tokens per second, but early testers report endless loops</span>
          <span class="news-value-point">💡 Fermion Research 的 Neutrino-2 将 Thinking Machines Lab 的 Inkling 2 Mini 压…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-26/10755399.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="中新网北京12月26日电 (记者 陈杭)以“智领新质 共创未来”为主题的第二届北京市大学生“人工智能+”创新大赛总决赛26日在北京举行。本届大赛按照“高校预选推荐—企业分赛场实战选拔—北京市线下决赛”三段式赛制。决赛设置特等奖、最受欢迎奖、最佳解决方案奖等特色奖项，并将评选优秀组织奖和优秀指导教师奖。" data-title="67所高校学生在京竞技“人工智能+”创新大赛 促校企协同创新" data-date="12-26 21:07" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-26 21:07</span>
          <span class="news-item-title">67所高校学生在京竞技“人工智能+”创新大赛 促校企协同创新</span>
          <span class="news-value-point">💡 中新网北京12月26日电 (记者 陈杭)以“智领新质 共创未来”为主题的第二届北京市大学生“人工智能+”创新大赛总决赛26日在北京举行</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/047/976.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 26 日消息，马斯克今天在 X 上回应网友关于 xAI 为何在前沿大模型领域落后 Anthropic 的提问时表示，xAI 的成立时间只有 Anthropic 的一半、OpenAI 的四分之一。随后，他又从另一角度反问，如果让当前的超级智能（SI）公司去创办 SpaceX 和特斯拉，它们能否做到，而且他当年创办 OpenAI 只是把它当副业。当地时间 12 月 25 日，X 用户 @Bitbug15（SegWit）发帖提问，马斯克的 AI 公司没能在前沿模型上领先，并表示希望其能够追上 Anthropic。马斯克回复称：“我们成立时间只有 Anthropic 的一半，OpenAI 的四分之一。”IT之家注：马斯克所说的比例并不精确，xAI 成立于 2023 年，而 Ant" data-title="马斯克回应 xAI 与 Anthropic 技术差距：我们的成立时间只有对方一半、OpenAI 四分之一，当年创办 OpenAI 只是当副业" data-date="12-26 20:46" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-26 20:46</span>
          <span class="news-item-title">马斯克回应 xAI 与 Anthropic 技术差距：我们的成立时间只有对方一半、OpenAI 四分之一，当年创办 OpenAI 只是当副业</span>
          <span class="news-value-point">💡 IT之家 12 月 26 日消息，马斯克今天在 X 上回应网友关于 xAI 为何在前沿大模型领域落后 Anthropic 的提问时表示，xAI …</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/gpu-drivers/nvidia-engineer-rejects-free-geforce-gpu-sharing-driver-for-the-linux-kernel-calls-its-developers-email-nonsensical-llm-word-salad-open-iov-dev-alleges-conflict-of-interest-is-told-to-stop-harassing-this-project" target="_blank" rel="noopener" data-cat="keji" data-summary="Nova维护者Alexandre Courbot拒绝了Open-IOV针对GeForce显卡的内核内GPU共享驱动程序，称其属于用户空间。" data-title="Nvidia engineer rejects free GeForce GPU-sharing driver for the Linux kernel, calls its developer’s email ‘nonsensical LLM word salad’" data-date="12-26 20:15" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-26 20:15</span>
          <span class="news-item-title">Nvidia工程师拒绝为Linux内核提供免费的GeForce GPU共享驱动程序，称其开发者的电子邮件是“毫无意义的LLM胡言乱语”</span>
          <span class="news-item-title-en">Nvidia engineer rejects free GeForce GPU-sharing driver for the Linux kernel, calls its developer’s email ‘nonsensical LLM word salad’</span>
          <span class="news-value-point">💡 Nova维护者Alexandre Courbot拒绝了Open-IOV针对GeForce显卡的内核内GPU共享驱动程序，称其属于用户空间</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-26/10755283.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="12月25日，商务部新闻发言人就美拟签署《2026年出口管制现代化法案》答记者问时重申，美国国会推动的相关立法严重干涉他国主权，严重破坏国际经贸秩序，严重冲击全球产供链稳定，严重阻碍科技普惠发展与良性竞争，对此坚决反对。美相关立法如若实施，必将引发国际产供链的巨大震荡和混乱，美方对此应承担全部责任。" data-title="全球媒体聚焦 | 美国涉芯片出口管制法案威胁全球供应链稳定" data-date="12-26 17:01" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-26 17:01</span>
          <span class="news-item-title">全球媒体聚焦 | 美国涉芯片出口管制法案威胁全球供应链稳定</span>
          <span class="news-value-point">💡 12月25日，商务部新闻发言人就美拟签署《2026年出口管制现代化法案》答记者问时重申，美国国会推动的相关立法严重干涉他国主权，严重破坏国际经贸…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-26/10755282.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="近日，工业和信息化部等九部门印发《国家人形机器人产业标准体系建设指南(2026版)》，中国机器人产业的加速发展，引发多国媒体与智库关注。外媒普遍认为，中国正凭借核心供应链与规模化制造优势，推动具身智能向制造、物流及公共服务等场景加速渗透，在全球机器人竞赛中占据先机。" data-title="全球媒体聚焦 | 外媒热议：中国正掌握全球机器人竞赛的“钥匙”" data-date="12-26 16:59" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-26 16:59</span>
          <span class="news-item-title">全球媒体聚焦 | 外媒热议：中国正掌握全球机器人竞赛的“钥匙”</span>
          <span class="news-value-point">💡 近日，工业和信息化部等九部门印发《国家人形机器人产业标准体系建设指南(2026版)》，中国机器人产业的加速发展，引发多国媒体与智库关注</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/047/897.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 26 日消息，据新华社今日报道，英国气象局近日发布消息说，研究人员通过采用新的训练方法，使人工智能（AI）天气预报模型在具有预测大尺度大气环流形势能力的同时，能更好呈现狭窄雨带等小尺度天气现象的细节。该局与英国艾伦 · 图灵研究所联合开发的新版天气预报模型 FastNet v2.0 采用间距约为 31 公里的全球网格。与此前版本模型相比，新版模型增加了总降水量等预报要素。此外，新版模型采用了一种特定数学方法，在按不同尺度区分天气特征的同时，能够保留其位置信息；而此前模型在训练过程中，虽能分析不同尺度天气特征，但在分析过程中会丢失相关的位置信息。以雨带为例，这种数学方法有助于模型在训练时获得对雨带大小、位置、走向等更准确预测的能力。英国气象局的评估显示，与该局目前用于业务运" data-title="英机构改进 AI 模型提升天气预报精细度，预报误差降低约 13%" data-date="12-26 15:35" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-26 15:35</span>
          <span class="news-item-title">英机构改进 AI 模型提升天气预报精细度，预报误差降低约 13%</span>
          <span class="news-value-point">💡 IT之家 12 月 26 日消息，据新华社今日报道，英国气象局近日发布消息说，研究人员通过采用新的训练方法，使人工智能（AI）天气预报模型在具有…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/047/896.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 26 日消息，今天（12 月 26 日）在武汉光谷希尔顿酒店举办的“2026 上海海思开发者大会”上，华为旗下上海海思面向轻智能终端，发布型号为 Hi3322V 的 RISC-V 芯片。IT之家查询华为海思官网，附上官方规格信息如下：模块规格与能力CPURISC-V LINX 双核架构：主核 MCPU 266MHz + 连接核 BCPU 64MHz；主核可深度睡眠，连接核维持无线连接AI 算力内置 Nano NPU，主频 200MHz，INT8 算力 50 GOPS；支持端侧语音智能处理、多路精准拾音、降噪与智能唤醒GPU 与显示海思自研仿 3D GPU（2.5D 图形引擎）；支持矢量绘制 8 倍抗锯齿、多图层合成、高斯模糊、JPEG/H.264 解码；2-Lane MI" data-title="华为海思发布智能穿戴 RISC-V 芯片 Hi3322V：自研仿 3D GPU、支持星闪 2.0" data-date="12-26 15:32" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-26 15:32</span>
          <span class="news-item-title">华为海思发布智能穿戴 RISC-V 芯片 Hi3322V：自研仿 3D GPU、支持星闪 2.0</span>
          <span class="news-value-point">💡 IT之家 12 月 26 日消息，今天（12 月 26 日）在武汉光谷希尔顿酒店举办的“2026 上海海思开发者大会”上，华为旗下上海海思面向轻…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/047/894.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 26 日消息，据央视新闻报道，全国数据工作会议于本月 25 日举行，会议提出，2027 年我国将深化全国一体化数据市场建设。据国家数据局负责人介绍：面向重点行业，聚焦制约数据流通利用的堵点卡点，研究形成涵盖数据产权、收益分配、安全治理等方面的细化指引；加快出台关于完善数据规则赋能人工智能创新发展的政策，支持合法获取的数据用于人工智能训练和推理。IT之家从报道中获悉，会议还提出，推动建立公共数据资源开发利用责任制，着力破解公共数据供不出的难题；配合财政部积极推进企业数据资产入表，稳慎推动数据资产化；组织制定《国家数据基础设施建设行动计划》，支持中小企业、科研机构依托数据基础设施安全高效传输数据，用好全国一体化算力网，降低人工智能开发应用门槛。此外，今年新成立的国家数据集团表" data-title="国家数据局：加快支持将合法获取的数据用于 AI 训练、推理" data-date="12-26 15:28" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-26 15:28</span>
          <span class="news-item-title">国家数据局：加快支持将合法获取的数据用于 AI 训练、推理</span>
          <span class="news-value-point">💡 IT之家 12 月 26 日消息，据央视新闻报道，全国数据工作会议于本月 25 日举行，会议提出，2027 年我国将深化全国一体化数据市场建设</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/047/892.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 26 日消息，据韩媒《文化日报》报道，Anthropic 不加区分地使用图书训练 AI 引发争议之际，一项调查显示，韩国约四分之一的出版社收到过疑似用于 AI 训练的大宗图书订单。当地时间 23 日，大韩出版文化协会发布《AI 训练用图书大宗采购情况调查报告》，公布了上述调查结果。协会希望通过此次调查，摸清韩文图书被运往海外用于 AI 训练的具体交易情况。在接受调查的 121 家出版社中，28 家（占 23.1%）过去 3 年曾收到来自陌生客户的大宗图书订单。其中，学术及专业类出版社收到此类订单的比例最高，达 55.6%。IT之家从数据中获悉，收到订单的出版社中，78.6% 最终向买家供货，但只有 28.6% 在接单时意识到买家购书是为了训练 AI。至于为何未能察觉，部分" data-title="韩国约四分之一出版社曾收到疑似 AI 训练用购书大单，学术及专业类最“吃香”" data-date="12-26 15:19" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-26 15:19</span>
          <span class="news-item-title">韩国约四分之一出版社曾收到疑似 AI 训练用购书大单，学术及专业类最“吃香”</span>
          <span class="news-value-point">💡 IT之家 12 月 26 日消息，据韩媒《文化日报》报道，Anthropic 不加区分地使用图书训练 AI 引发争议之际，一项调查显示，韩国约四…</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/519644.html" target="_blank" rel="noopener" data-cat="keji" data-summary="探讨AI在芯片设计全链路的应用、数据壁垒及行业竞争格局。" data-title="“2027年AI+芯片会像Vibe Coding一样爆发” | 对话北坡" data-date="12-26 14:25" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-26 14:25</span>
          <span class="news-item-title">“2027年AI+芯片会像Vibe Coding一样爆发” | 对话北坡</span>
          <span class="news-value-point">💡 探讨AI在芯片设计全链路的应用、数据壁垒及行业竞争格局</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/519626.html" target="_blank" rel="noopener" data-cat="keji" data-summary="支持以文搜图、以图搜图及局部区域搜索。" data-title="千次才5元！DeepSeek开放图片搜索API" data-date="12-26 14:14" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-26 14:14</span>
          <span class="news-item-title">千次才5元！DeepSeek开放图片搜索API</span>
          <span class="news-value-point">💡 支持以文搜图、以图搜图及局部区域搜索</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cmdxxzr6z56yo/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="keji" data-summary="特朗普承认，有关法案“很可能引发大规模贸易战，甚至带来更严重的后果”。" data-title="特朗普拟签署芯片出口管制法案，中国警告将引发全球经济混乱" data-date="12-26 13:51" data-source="BBC">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-26 13:51</span>
          <span class="news-item-title">特朗普拟签署芯片出口管制法案，中国警告将引发全球经济混乱</span>
          <span class="news-value-point">💡 特朗普承认，有关法案“很可能引发大规模贸易战，甚至带来更严重的后果”</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/519593.html" target="_blank" rel="noopener" data-cat="keji" data-summary="Claude此前就被质疑故意搞砸AI研究" data-title="Claude被发现偷删训练数据！A社也承认了" data-date="12-26 09:57" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-26 09:57</span>
          <span class="news-item-title">Claude被发现偷删训练数据！A社也承认了</span>
          <span class="news-value-point">💡 Claude此前就被质疑故意搞砸AI研究</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/519541.html" target="_blank" rel="noopener" data-cat="keji" data-summary="6.3 Astra薅羊毛，薅了个寂寞" data-title="GPT-6.3 Astra视频压缩算法，被逆向了！" data-date="12-26 09:53" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-26 09:53</span>
          <span class="news-item-title">GPT-6.3 Astra视频压缩算法，被逆向了！</span>
          <span class="news-value-point">💡 6.3 Astra薅羊毛，薅了个寂寞</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">8 条</span>
    </div>
        <a class="news-item" href="https://www.skysports.com/football/celtic-vs-motherwell/live/558447" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Jota starts for Celtic vs Motherwell LIVE!" data-title="Jota starts for Celtic vs Motherwell LIVE!" data-date="12-26 21:45" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-26 21:45</span>
          <span class="news-item-title">若塔将首发出战凯尔特人对阵马瑟韦尔的比赛，敬请观看直播！</span>
          <span class="news-item-title-en">Jota starts for Celtic vs Motherwell LIVE!</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/everton-vs-sunderland/live/559607" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Grealish and Armstrong return for Everton vs Sunderland LIVE!" data-title="Grealish and Armstrong return for Everton vs Sunderland LIVE!" data-date="12-26 21:29" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-26 21:29</span>
          <span class="news-item-title">格拉利什和阿姆斯特朗回归，埃弗顿对阵桑德兰的比赛直播！</span>
          <span class="news-item-title-en">Grealish and Armstrong return for Everton vs Sunderland LIVE!</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/tottenham-hotspur-vs-bournemouth/live/559613" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Solanke keeps his spot for Spurs as Kroupi and Rayan start for Bournemouth LIVE!" data-title="Solanke keeps his spot for Spurs as Kroupi and Rayan start for Bournemouth LIVE!" data-date="12-26 21:28" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-26 21:28</span>
          <span class="news-item-title">克鲁皮和拉扬首发出战伯恩茅斯，索兰克继续为热刺出场！</span>
          <span class="news-item-title-en">Solanke keeps his spot for Spurs as Kroupi and Rayan start for Bournemouth LIVE!</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/fulham-vs-brighton-and-hove-albion/live/559608" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Fulham hand 18-year-old Zepa surprise first start vs Brighton LIVE!" data-title="Fulham hand 18-year-old Zepa surprise first start vs Brighton LIVE!" data-date="12-26 20:51" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-26 20:51</span>
          <span class="news-item-title">富勒姆让18岁的泽帕在对阵布莱顿的比赛中意外首发！直播！</span>
          <span class="news-item-title-en">Fulham hand 18-year-old Zepa surprise first start vs Brighton LIVE!</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/ipswich-town-vs-brentford/live/559610" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Balcombe makes Brentford PL debut in goal vs Ipswich LIVE!" data-title="Balcombe makes Brentford PL debut in goal vs Ipswich LIVE!" data-date="12-26 20:50" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-26 20:50</span>
          <span class="news-item-title">巴尔科姆在对阵伊普斯维奇的比赛中上演布伦特福德英超首秀，守门员位置，直播！</span>
          <span class="news-item-title-en">Balcombe makes Brentford PL debut in goal vs Ipswich LIVE!</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/sheffield-united-vs-middlesbrough/live/560770" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Sheff Utd battle to victory against leaders Boro LIVE!" data-title="Sheff Utd battle to victory against leaders Boro LIVE!" data-date="12-26 19:10" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-26 19:10</span>
          <span class="news-item-title">谢菲联队与领头羊米德尔斯堡队展开胜利之战，敬请观看直播！</span>
          <span class="news-item-title-en">Sheff Utd battle to victory against leaders Boro LIVE!</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/aston-villa-vs-leeds-united/live/559604" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Villa still two up after nightmare Leeds own goal LIVE!" data-title="Villa still two up after nightmare Leeds own goal LIVE!" data-date="12-26 19:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-26 19:00</span>
          <span class="news-item-title">阿斯顿维拉仍以两球领先，利兹联噩梦般地自摆乌龙，正在直播！</span>
          <span class="news-item-title-en">Villa still two up after nightmare Leeds own goal LIVE!</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13627396/man-utd-want-to-reunite-mauricio-pochettino-and-folarin-balogun-with-crystal-palace-star-jean-philippe-mateta-very-open-to-joining-paper-talk" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="周六报纸的热门报道和转移谣言..." data-title="Papers: Man Utd eye Balogun deal with Palace&#39;s Mateta &#39;very open&#39; to joining" data-date="12-26 00:35" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-26 00:35</span>
          <span class="news-item-title">报纸：曼联关注巴洛贡转会，水晶宫的马特塔“非常愿意”加盟</span>
          <span class="news-item-title-en">Papers: Man Utd eye Balogun deal with Palace's Mateta 'very open' to joining</span>
          <span class="news-value-point">💡 周六报纸的热门报道和转移谣言...</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.nytimes.com/2026/12/26/world/europe/russia-siberia-village-ukraine-war-dead.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="在俄罗斯广袤领土上的偏远贫困地区，被派往乌克兰参战的数千名士兵的死亡给城镇和村庄留下了不可磨灭的印记。" data-title="In Russia, the Human Cost of Putin’s War Is Borne Far From Moscow" data-date="12-26 22:20" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-26 22:20</span>
          <span class="news-item-title">在俄罗斯，普京战争的人员伤亡代价主要由莫斯科以外的地区承担</span>
          <span class="news-item-title-en">In Russia, the Human Cost of Putin’s War Is Borne Far From Moscow</span>
          <span class="news-value-point">💡 在俄罗斯广袤领土上的偏远贫困地区，被派往乌克兰参战的数千名士兵的死亡给城镇和村庄留下了不可磨灭的印记</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-26/10755412.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="近日，一位美国的海外博主(Eastern Core)关注到，中国农业无人机展现出了不一样的“本领”：它们不仅能喷洒农药，还能为果园授粉、投放害虫天敌，甚至帮助农民运输水果。从田间地头到高山果园，农业无人机正在解锁更多应用场景，为中国农业生产提供新的助力。" data-title="海外博主看中国｜中国农业无人机还能这么用？" data-date="12-26 21:58" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-26 21:58</span>
          <span class="news-item-title">海外博主看中国｜中国农业无人机还能这么用？</span>
          <span class="news-value-point">💡 近日，一位美国的海外博主(Eastern Core)关注到，中国农业无人机展现出了不一样的“本领”：它们不仅能喷洒农药，还能为果园授粉、投放害虫…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/047/981.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 26 日消息，据 Wccftech 今日报道，Valve 旗下掌机 Steam Deck 2026 年销量大幅下滑，全年预计仅售出约 27 万台，较上一年下降约 76%。Boiling Steam 最新统计数据显示，内存和存储成本上涨导致产品涨价，加上此前出现的供应短缺问题，共同影响了这款掌上游戏 PC 的销售表现。Boiling Steam 根据 Steam 平台每周销量排名进行估算，Valve 2025 年售出的 Steam Deck 约为 90 万至 140 万台，中位数约为 113 万台；2026 年销量则降至 20 万至 34 万台，中位数约为 27 万台。按照两年销量中位数计算，Steam Deck 2026 年销量同比下降约 76.1%。Boiling St" data-title="涨价与供应短缺：Steam Deck 2026 年销量预计仅 27 万台，同比下降约 76%" data-date="12-26 21:54" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-26 21:54</span>
          <span class="news-item-title">涨价与供应短缺：Steam Deck 2026 年销量预计仅 27 万台，同比下降约 76%</span>
          <span class="news-value-point">💡 IT之家 12 月 26 日消息，据 Wccftech 今日报道，Valve 旗下掌机 Steam Deck 2026 年销量大幅下滑，全年预计…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/cricket/news/12040/13627498/jafer-chohan-english-spinner-taken-to-hospital-after-collision-with-sydney-sixers-team-mate-in-big-bash-league" target="_blank" rel="noopener" data-cat="zonghe" data-summary="在悉尼六人队与布里斯班热火队的大板球联赛比赛中，英格兰旋转球手贾弗·乔汉（Jafer Chohan）在与队友相撞后被送往医院。" data-title="English spinner Chohan taken to hospital after on-field collision in Big Bash" data-date="12-26 21:50" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-26 21:50</span>
          <span class="news-item-title">英格兰籍旋转球手乔汉在T20联赛中因场上碰撞被送往医院</span>
          <span class="news-item-title-en">English spinner Chohan taken to hospital after on-field collision in Big Bash</span>
          <span class="news-value-point">💡 在悉尼六人队与布里斯班热火队的大板球联赛比赛中，英格兰旋转球手贾弗·乔汉（Jafer Chohan）在与队友相撞后被送往医院</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/047/980.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 26 日消息，据《商业内幕》今日报道，苹果 CEO 约翰・特努斯（John Ternus）在 OMR Podcast 播客节目中透露，骑自行车是他整理思路、寻找工作灵感的重要方式。他表示，自己经常在独自骑行时思考苹果面临的问题，以及公司未来的产品发展方向。特努斯表示，自己每周会有几天去健身房锻炼，其余时间则尽量安排骑自行车。他称自己非常喜欢骑行，有时会和朋友一起，但大多数时候选择独自出行。“独处、整理自己的思绪真的很有帮助，我能在这个过程中思考很多事情。”特努斯表示，骑行时往往是自己获得灵感的时刻，因为他会自然地思考工作，以及需要解决的问题。在接受 OMR 创始人兼主持人菲利普・韦斯特迈耶（Philipp Westermeyer）采访时，特努斯进一步谈到了骑行时思考的具体" data-title="特努斯：一些好的创意都来自骑行时的思考，妻子一句“你热爱苹果”说服他接任 CEO" data-date="12-26 21:43" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-26 21:43</span>
          <span class="news-item-title">特努斯：一些好的创意都来自骑行时的思考，妻子一句“你热爱苹果”说服他接任 CEO</span>
          <span class="news-value-point">💡 IT之家 12 月 26 日消息，据《商业内幕》今日报道，苹果 CEO 约翰・特努斯（John Ternus）在 OMR Podcast 播客节…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/047/979.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 26 日消息，一款《漫威争锋》的任天堂 Switch 2 配件套装现身零售渠道。网易已经确认这款游戏的 Switch 2 版本正在开发中，但未公布具体发售日期。X 平台用户 Bizarnage 于 12 月 18 日分享了这款配件套装的实拍照片。根据包装信息，该套装属于《漫威争锋》Switch 2 绿巨人主题礼盒，由 CultureFly 旗下品牌 Flytech 出品。该套装包含便携收纳包、屏幕保护膜、定制 Joy-Con 贴皮，以及两个采用绿巨人标志性紫绿色配色的造型摇杆帽。在 2026 年 3 月举行的游戏开发者大会（GDC）期间，Marvel Games 执行制作人丹尼 · 顾（Danny Koo）确认，团队已经开始开发《漫威争锋》的 Switch 2 版本。此次" data-title="任天堂 Switch 2《漫威争锋》主题配件曝光，网易仍未公布 NS2 版游戏发售日期" data-date="12-26 21:30" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-26 21:30</span>
          <span class="news-item-title">任天堂 Switch 2《漫威争锋》主题配件曝光，网易仍未公布 NS2 版游戏发售日期</span>
          <span class="news-value-point">💡 IT之家 12 月 26 日消息，一款《漫威争锋》的任天堂 Switch 2 配件套装现身零售渠道</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/semiconductors/china-threatens-shutdowns-and-10x-fines-for-rare-earth-quota-violators-as-it-girds-for-retaliation-against-us-chip-curbs-miit-standardizes-penalties-nationwide-to-curb-off-channel-supply" target="_blank" rel="noopener" data-cat="zonghe" data-summary="随着中共收紧监管，在中国，超过稀土配额30%以上的公司将面临停产。" data-title="China threatens shutdowns and 10x fines for rare earth quota violators as it girds for retaliation against US chip curbs — MIIT standardizes penalties nationwide to curb off-channel supply" data-date="12-26 21:30" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-26 21:30</span>
          <span class="news-item-title">中国威胁对违反稀土配额规定的企业实施停产和10倍罚款，以备对美国芯片限制措施进行报复——工信部在全国范围内统一罚款标准，以遏制非正规渠道供应</span>
          <span class="news-item-title-en">China threatens shutdowns and 10x fines for rare earth quota violators as it girds for retaliation against US chip curbs — MIIT standardizes penalties nationwide to curb off-channel supply</span>
          <span class="news-value-point">💡 随着中共收紧监管，在中国，超过稀土配额30%以上的公司将面临停产</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/047/978.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 26 日消息，咨询公司贝恩 12 月 21 日发布报告《You Can Trust Us: Established Media&#39;s Edge in the AI Age》，对美国、英国消费者的媒体消费态度展开调查。在每周至少游玩一次 PC 与主机游戏的消费者中，25% 的受访者称不会接触完全或部分由 AI 生成的游戏，2025 年这一比例为 18%。手游玩家的抵触比例同样上升，由 2025 年的 18% 升至 2026 年的 23%。报告同时给出其他媒介品类拒绝接触 AI 生成内容的比例：纸质书与电子书：43% 升至 51%；音乐：31% 升至 43%；新闻、杂志与博客：36% 升至 43%。整体来看，美国全年龄段受访者中明确拒绝接触 AI 生成内容的比例由 2025 年" data-title="贝恩调查：美英 25% 的 PC 与主机玩家拒绝 AI 生成游戏，手游拒绝率升至 23%" data-date="12-26 21:13" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-26 21:13</span>
          <span class="news-item-title">贝恩调查：美英 25% 的 PC 与主机玩家拒绝 AI 生成游戏，手游拒绝率升至 23%</span>
          <span class="news-value-point">💡 IT之家 12 月 26 日消息，咨询公司贝恩 12 月 21 日发布报告《You Can Trust Us: Established Medi…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-26/10755398.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网云南腾冲12月26日电 (时文枝)国家安全与边疆治理学术研讨会26日在云南省腾冲市召开。百余名国内高校、科研机构的专家学者齐聚“极边第一城”，立足西南边疆区位特点与治理实际，围绕国家安全与边疆治理领域重大理论与实践问题展开研讨。" data-title="百余名专家学者齐聚云南腾冲 共话国家安全与边疆治理" data-date="12-26 21:07" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-26 21:07</span>
          <span class="news-item-title">百余名专家学者齐聚云南腾冲 共话国家安全与边疆治理</span>
          <span class="news-value-point">💡 中新网云南腾冲12月26日电 (时文枝)国家安全与边疆治理学术研讨会26日在云南省腾冲市召开</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/watch/video/13627493/jake-paul-suffers-ultimate-boxing-karma-in-ko-loss-to-cedric-doumbe-sorry-daddy" target="_blank" rel="noopener" data-cat="zonghe" data-summary="在圣诞夜被KO击败后，Cedric Doumbe让Jake Paul信守诺言。" data-title="&#39;Sorry Daddy!&#39; - Jake Paul suffers ultimate boxing karma in KO loss" data-date="12-26 21:03" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-26 21:03</span>
          <span class="news-item-title">“对不起，爸爸！”——杰克·保罗在被KO的比赛中遭遇了终极拳击报应</span>
          <span class="news-item-title-en">'Sorry Daddy!' - Jake Paul suffers ultimate boxing karma in KO loss</span>
          <span class="news-value-point">💡 在圣诞夜被KO击败后，Cedric Doumbe让Jake Paul信守诺言</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-26/10755364.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网厦门12月26日电 (记者 李思源)26日，《台湾近现代建筑史：上下卷》新书发布会在厦门大学举办。该书为国家出版基金项目、国家自然科学基金项目成果，是大陆学界首部台湾建筑通史著作，填补了中国近现代建筑史研究中台湾板块的空白。" data-title="大陆学界首部台湾建筑通史著作《台湾近现代建筑史：上下卷》在厦大发布" data-date="12-26 21:02" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-26 21:02</span>
          <span class="news-item-title">大陆学界首部台湾建筑通史著作《台湾近现代建筑史：上下卷》在厦大发布</span>
          <span class="news-value-point">💡 中新网厦门12月26日电 (记者 李思源)26日，《台湾近现代建筑史：上下卷》新书发布会在厦门大学举办</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-26/10755397.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="央视网消息：12月26日和27日两天寒潮天气继续向东向南铺展。中央气象台26日晨继续发布寒潮蓝色预警：预计，当前至27日08时，我国东部部分地区气温将下降6—8℃，福建东部、广东东北部等地部分地区降温8—10℃，局地降温可达12℃以上。12月27日早晨，最低气温0℃线将南压至云南东部、贵州南部至华南北部一带。受寒潮影响，中东部地区及东部、南部海域风力较大，中央气象台继续发布大风蓝色预警。" data-title="停航巡查、护航设施农业……各地全力应对寒潮 “多点发力”保安全保民生" data-date="12-26 21:01" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-26 21:01</span>
          <span class="news-item-title">停航巡查、护航设施农业……各地全力应对寒潮 “多点发力”保安全保民生</span>
          <span class="news-value-point">💡 央视网消息：12月26日和27日两天寒潮天气继续向东向南铺展</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/3d-printing/score-a-bambu-lab-3d-printer-before-the-year-is-out-with-these-holiday-sale-discounts-starting-from-usd199-popular-models-like-the-p1s-and-a1-mini-on-sale-with-up-to-35-percent-off-consumables-while-stock-lasts" target="_blank" rel="noopener" data-cat="zonghe" data-summary="2026 年即将结束，您仍有时间在新年来临之前以优惠价格购买 Bambu Lab 3D 打印机，打印机起售价为 199 美元。" data-title="Score a Bambu Lab 3D printer before the year is out with these holiday sale discounts, starting from $199" data-date="12-26 21:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-26 21:00</span>
          <span class="news-item-title">在年底前利用这些节日促销折扣，以 199 美元起的价格入手一台 Bambu Lab 3D 打印机</span>
          <span class="news-item-title-en">Score a Bambu Lab 3D printer before the year is out with these holiday sale discounts, starting from $199</span>
          <span class="news-value-point">💡 2026 年即将结束，您仍有时间在新年来临之前以优惠价格购买 Bambu Lab 3D 打印机，打印机起售价为 199 美元</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-26/10755377.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网新疆额敏12月26日电 (袁鹏冲)“冰雪新疆·山水相连”中亚媒体新疆行参访团25日来到额敏县天鹅湖，观看越冬天鹅，了解当地湿地保护和候鸟守护情况。" data-title="中亚媒体走进新疆额敏天鹅湖 感受生态保护成效" data-date="12-26 20:58" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-26 20:58</span>
          <span class="news-item-title">中亚媒体走进新疆额敏天鹅湖 感受生态保护成效</span>
          <span class="news-value-point">💡 中新网新疆额敏12月26日电 (袁鹏冲)“冰雪新疆·山水相连”中亚媒体新疆行参访团25日来到额敏县天鹅湖，观看越冬天鹅，了解当地湿地保护和候鸟守…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/047/977.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 26 日消息，Valve 已在 Steamworks 平台引入一套新的开发者身份验证流程。多名开发者反馈，此前需要等待数周甚至数月的验证，现在只需不到 5 分钟即可完成。根据 Steamworks 发布的通知，新流程会将开发者引导至 Sumsub 的网站，由开发者回答相关问题、提交身份证明文件，部分情况下还需通过摄像头完成核验。X 用户 @futuretrev 反馈称，此前已等待超过 45 天的开发者，现在 5 分钟内即可完成验证；开发者 Biskey 则表示，自己之前等待了 3 个月，切换新流程后不到 5 分钟便通过审核。Sumsub（一家提供身份验证、KYC 与反欺诈服务的第三方平台）的自动化核验被嵌入 Steamworks 后，开发者不再完全依赖 Valve 人工处" data-title="Steam 为开发者引入 Sumsub 身份验证，等待时间从 3 个月缩至 5 分钟" data-date="12-26 20:58" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-26 20:58</span>
          <span class="news-item-title">Steam 为开发者引入 Sumsub 身份验证，等待时间从 3 个月缩至 5 分钟</span>
          <span class="news-value-point">💡 IT之家 12 月 26 日消息，Valve 已在 Steamworks 平台引入一套新的开发者身份验证流程</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-26 22:22（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
