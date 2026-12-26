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
      <span>2026-12-27 01:46 抓取更新</span>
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
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×17 · 天空体育×11</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.nytimes.com/2026/12/26/world/middleeast/israel-protests-netanyahu-eisenkot.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="前总理本雅明·内塔尼亚胡的右翼支持者预计将于周六在特拉维夫举行抗议活动。此前的集会曾演变为暴力和反阿拉伯袭击。" data-title="Thousands Set to Heed Netanyahu’s Call for New Antigovernment Rally in Israel" data-date="12-26 23:37" data-source="纽约时报">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
        <span class="hero-featured-date">🕒 12-26 23:37</span>
      </div>
      <h2 class="hero-featured-title">数千人准备响应内塔尼亚胡的号召，在以色列举行新的反政府集会</h2>
      <div class="hero-featured-title-en">Thousands Set to Heed Netanyahu’s Call for New Antigovernment Rally in Israel</div>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.tomshardware.com/pc-components/gpus/thermalrights-new-gpu-support-bracket-packs-a-4-58-inch-lcd-usd60-anti-sag-accessory-shows-system-stats-and-gifs-while-propping-up-your-graphics-card" target="_blank" rel="noopener" data-cat="keji" data-summary="Thermalright 的最新配件将可调节的显卡支撑支架与可定制的显示屏相结合，后者可以显示系统统计数据、图像和 GIF。" data-title="Thermalright’s new GPU support bracket packs a 4.58-inch LCD — $60 anti-sag accessory shows system stats and GIFs while propping up your graphics card" data-date="12-27 01:30" data-source="Tom's Hardware">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
      </div>
      <p class="hero-sub-title">Thermalright 的新款 GPU 支撑支架配备 4.58 英寸液晶屏——这款售价 60 美元的防下垂配件可显示系统状态和 GIF 图，同时还能支撑显卡</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/football/live-blog/12040/13279286/bournemouth-transfers-latest-news-rumours-and-gossip-live-updates-goals-and-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Bournemouth latest: Rose ready to move on from Evanilson incident" data-title="Bournemouth latest: Rose ready to move on from Evanilson incident" data-date="12-27 01:30" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">伯恩茅斯最新消息：罗斯已准备好从埃瓦尼尔森事件中走出来</p>
    </a>
    <a class="hero-sub-card" href="https://www.tomshardware.com/peripherals/gaming-keyboards/logitech-g-pro-x2-rapid-review" target="_blank" rel="noopener" data-cat="zonghe" data-summary="罗技 G Pro X2 Rapid 键盘具有坚固的结构和出色的打字体验，还配备了内置 OLED 屏幕，无需 G Hub 即可调整设置，且轮询率高达 8000 Hz。但它仍然是一款主流键盘，而且它在……" data-title="Logitech G Pro X2 Rapid review: Surprisingly refined but still mainstream" data-date="12-27 01:00" data-source="Tom's Hardware">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
      </div>
      <p class="hero-sub-title">罗技 G Pro X2 快速评测：出人意料的精致，但仍属主流</p>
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
        <a class="news-item" href="https://www.nytimes.com/2026/12/26/world/middleeast/israel-protests-netanyahu-eisenkot.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="前总理本雅明·内塔尼亚胡的右翼支持者预计将于周六在特拉维夫举行抗议活动。此前的集会曾演变为暴力和反阿拉伯袭击。" data-title="Thousands Set to Heed Netanyahu’s Call for New Antigovernment Rally in Israel" data-date="12-26 23:37" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-26 23:37</span>
          <span class="news-item-title">数千人准备响应内塔尼亚胡的号召，在以色列举行新的反政府集会</span>
          <span class="news-item-title-en">Thousands Set to Heed Netanyahu’s Call for New Antigovernment Rally in Israel</span>
          <span class="news-value-point">💡 前总理本雅明·内塔尼亚胡的右翼支持者预计将于周六在特拉维夫举行抗议活动</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/26/us/politics/heres-how-lawmakers-forced-votes-the-gop-tried-to-avoid.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="本届国会期间，持异见的共和党人和态度坚决的民主党人屡次使用一种此前鲜有成功的策略，创纪录地多次掌控了众议院的议事进程。" data-title="Here’s How Lawmakers Forced Votes the G.O.P. Tried to Avoid" data-date="12-26 23:00" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-26 23:00</span>
          <span class="news-item-title">以下是议员们如何强行进行共和党试图避免的投票</span>
          <span class="news-item-title-en">Here’s How Lawmakers Forced Votes the G.O.P. Tried to Avoid</span>
          <span class="news-value-point">💡 本届国会期间，持异见的共和党人和态度坚决的民主党人屡次使用一种此前鲜有成功的策略，创纪录地多次掌控了众议院的议事进程</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/26/us/politics/vance-gop-economic-crossroads.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="在特朗普时代被边缘化的老派小政府共和党人希望在2028年总统大选之前夺回影响力。" data-title="G.O.P. Arrives at an Economic Crossroads as Vance Makes a Populist Push" data-date="12-26 22:58" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-26 22:58</span>
          <span class="news-item-title">随着万斯推动民粹主义，共和党正处于经济十字路口</span>
          <span class="news-item-title-en">G.O.P. Arrives at an Economic Crossroads as Vance Makes a Populist Push</span>
          <span class="news-value-point">💡 在特朗普时代被边缘化的老派小政府共和党人希望在2028年总统大选之前夺回影响力</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-26/10755417.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社台北12月26日电 综合台湾媒体26日报道，仓颉输入法发明人朱邦复25日凌晨离世，享年89岁。" data-title="仓颉输入法发明人朱邦复离世 享年89岁" data-date="12-26 22:34" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-26 22:34</span>
          <span class="news-item-title">仓颉输入法发明人朱邦复离世 享年89岁</span>
          <span class="news-value-point">💡 中新社台北12月26日电 综合台湾媒体26日报道，仓颉输入法发明人朱邦复25日凌晨离世，享年89岁</span>
        </a>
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
        <a class="news-item" href="https://www.tomshardware.com/pc-components/gpus/thermalrights-new-gpu-support-bracket-packs-a-4-58-inch-lcd-usd60-anti-sag-accessory-shows-system-stats-and-gifs-while-propping-up-your-graphics-card" target="_blank" rel="noopener" data-cat="keji" data-summary="Thermalright 的最新配件将可调节的显卡支撑支架与可定制的显示屏相结合，后者可以显示系统统计数据、图像和 GIF。" data-title="Thermalright’s new GPU support bracket packs a 4.58-inch LCD — $60 anti-sag accessory shows system stats and GIFs while propping up your graphics card" data-date="12-27 01:30" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-27 01:30</span>
          <span class="news-item-title">Thermalright 的新款 GPU 支撑支架配备 4.58 英寸液晶屏——这款售价 60 美元的防下垂配件可显示系统状态和 GIF 图，同时还能支撑显卡</span>
          <span class="news-item-title-en">Thermalright’s new GPU support bracket packs a 4.58-inch LCD — $60 anti-sag accessory shows system stats and GIFs while propping up your graphics card</span>
          <span class="news-value-point">💡 Thermalright 的最新配件将可调节的显卡支撑支架与可定制的显示屏相结合，后者可以显示系统统计数据、图像和 GIF</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/start-your-amd-gaming-build-off-right-by-saving-usd184-with-this-three-item-bundle-speedy-ryzen-7-7800x3d-cpu-32gb-v-color-ddr5-6000-and-quality-asus-tuf-x870e-motherboard-at-a-discount" target="_blank" rel="noopener" data-cat="keji" data-summary="错过了黑色星期五/网络星期一的优惠？立省 $184，仅需 $1,004 即可获得 3 件套组合，包括 Ryzen 7 7800X3D、32GB DDR5-6000 内存和华硕 X870E 主板。" data-title="Start your AMD gaming build off right by saving $184 with this three-item bundle – speedy Ryzen 7 7800X3D CPU, 32GB V-Color DDR5-6000, and quality Asus TUF X870E motherboard at a discount" data-date="12-27 00:30" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-27 00:30</span>
          <span class="news-item-title">通过购买这款包含三件产品的套装，节省 184 美元，为您的 AMD 游戏主机奠定良好开端——快速的 Ryzen 7 7800X3D CPU、32GB V-Color DDR5-6000 和优质的华硕 TUF X870E 主板，均享受折扣优惠。</span>
          <span class="news-item-title-en">Start your AMD gaming build off right by saving $184 with this three-item bundle – speedy Ryzen 7 7800X3D CPU, 32GB V-Color DDR5-6000, and quality Asus TUF X870E motherboard at a discount</span>
          <span class="news-value-point">💡 错过了黑色星期五/网络星期一的优惠</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/047/989.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 26 日消息，据共同社 24 日报道称，卡普空社长辻本春弘在接受采访时强调，游戏中的角色设计、操作手感等创意性环节，应当由人类来完成。他表示，人工智能将主要用于检查错误等旨在提升业务效率的方面。卡普空已明确方针，不会在产品中使用由 AI 生成的素材。辻本春弘表示，对于那些需要开发者发挥创造力的工作，“我们并不打算用 AI 来替代”。IT之家注意到，辻本春弘这一立场与此前的表态保持一致。在 5 月召开的财报说明会上，卡普空曾表示，由于游戏需要提供超越用户期待的体验，因此“作为核心的创造性工作，应当由人工来完成”。据悉，生成式 AI 被卡普空定位为一种辅助工具，用于信息收集、生成参考资料、错误检查以及整理会议记录等环节。目的是缩短处理常规业务所需的时间，从而让创作者能有更多时" data-title="卡普空社长辻本春弘谈 AI：角色设计、操作手感等创意性环节应由人类完成" data-date="12-26 23:04" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-26 23:04</span>
          <span class="news-item-title">卡普空社长辻本春弘谈 AI：角色设计、操作手感等创意性环节应由人类完成</span>
          <span class="news-value-point">💡 IT之家 12 月 26 日消息，据共同社 24 日报道称，卡普空社长辻本春弘在接受采访时强调，游戏中的角色设计、操作手感等创意性环节，应当由人…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/047/985.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 26 日消息，奇瑞全新艾瑞泽 7 将于 12 月 28 日在山城重庆正式上市，官方现已公布这款新车的部分规格。据介绍，全新艾瑞泽 7 采用自然力量美学设计，从水的动静变化中汲取灵感，采用 80% 高强度钢车身结构，并全系标配 6 安全气囊。此外，全新艾瑞泽 7 拥有 2770mm 轴距和 88.4% 的超高得房率。全新艾瑞泽 7 全系搭载全新 1.5T 鲲鹏动力，最大功率 115kW、最大扭矩 235N·m，在保障动力输出的同时兼顾燃油经济性，官方实测百公里综合油耗仅为 5.33L/100km。座舱方面，全新艾瑞泽 7 搭载高通骁龙 8155 车规级芯片与 15.6 英寸 2.5K 高清大屏，车机响应流畅跟手、画面清晰细腻；同时支持多种手机互联功能。IT之家注意到，该车已" data-title="奇瑞全新艾瑞泽 7 部分规格公布，12 月 28 日全球上市" data-date="12-26 22:31" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-26 22:31</span>
          <span class="news-item-title">奇瑞全新艾瑞泽 7 部分规格公布，12 月 28 日全球上市</span>
          <span class="news-value-point">💡 IT之家 12 月 26 日消息，奇瑞全新艾瑞泽 7 将于 12 月 28 日在山城重庆正式上市，官方现已公布这款新车的部分规格</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-startup-crams-26-4b-reasoning-model-into-4-8gb-file-for-fanless-macbook-air-and-8gb-nvidia-gpus-neutrino-2-hits-102-tokens-per-second-but-early-testers-report-endless-loops" target="_blank" rel="noopener" data-cat="keji" data-summary="Fermion Research 的 Neutrino-2 将 Thinking Machines Lab 的 Inkling 2 Mini 压缩至 4.8GB，小到足以装入 16GB 的 MacBook Air。" data-title="AI startup crams 26.4B reasoning model into 4.8GB file for fanless MacBook Air and 8GB Nvidia GPUs" data-date="12-26 22:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-26 22:00</span>
          <span class="news-item-title">人工智能初创公司将264亿参数的推理模型压缩至4.8GB文件，适用于无风扇的MacBook Air和8GB显存的Nvidia显卡</span>
          <span class="news-item-title-en">AI startup crams 26.4B reasoning model into 4.8GB file for fanless MacBook Air and 8GB Nvidia GPUs</span>
          <span class="news-value-point">💡 Fermion Research 的 Neutrino-2 将 Thinking Machines Lab 的 Inkling 2 Mini 压…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-26/10755399.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="中新网北京12月26日电 (记者 陈杭)以“智领新质 共创未来”为主题的第二届北京市大学生“人工智能+”创新大赛总决赛26日在北京举行。本届大赛按照“高校预选推荐—企业分赛场实战选拔—北京市线下决赛”三段式赛制。决赛设置特等奖、最受欢迎奖、最佳解决方案奖等特色奖项，并将评选优秀组织奖和优秀指导教师奖。" data-title="67所高校学生在京竞技“人工智能+”创新大赛 促校企协同创新" data-date="12-26 21:07" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-26 21:07</span>
          <span class="news-item-title">67所高校学生在京竞技“人工智能+”创新大赛 促校企协同创新</span>
          <span class="news-value-point">💡 中新网北京12月26日电 (记者 陈杭)以“智领新质 共创未来”为主题的第二届北京市大学生“人工智能+”创新大赛总决赛26日在北京举行</span>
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
        <a class="news-item" href="https://www.qbitai.com/2026/12/519504.html" target="_blank" rel="noopener" data-cat="keji" data-summary="产业AI走向去中心化" data-title="产业AI的下一站，是让每家企业拥有自己的智能｜Agnes AI张毅泷@MEET2027" data-date="12-26 09:41" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-26 09:41</span>
          <span class="news-item-title">产业AI的下一站，是让每家企业拥有自己的智能｜Agnes AI张毅泷@MEET2027</span>
          <span class="news-value-point">💡 产业AI走向去中心化</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/25/2026-was-the-year-ai-pace-quitting-became-a-thing/" target="_blank" rel="noopener" data-cat="keji" data-summary="别再谈论愤怒辞职了——人工智能研究人员正在因为担心发展速度超过安全速度而纷纷辞职，这进一步推动了对监管的呼声，而监管可能会在2027年及以后重塑通往超级智能的竞赛。" data-title="2026 was the year AI pace-quitting became a thing" data-date="12-26 07:25" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-26 07:25</span>
          <span class="news-item-title">2026 年是“AI 减速”成为热门话题的一年</span>
          <span class="news-item-title-en">2026 was the year AI pace-quitting became a thing</span>
          <span class="news-value-point">💡 别再谈论愤怒辞职了——人工智能研究人员正在因为担心发展速度超过安全速度而纷纷辞职，这进一步推动了对监管的呼声，而监管可能会在2027年及以后重塑…</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13279286/bournemouth-transfers-latest-news-rumours-and-gossip-live-updates-goals-and-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Bournemouth latest: Rose ready to move on from Evanilson incident" data-title="Bournemouth latest: Rose ready to move on from Evanilson incident" data-date="12-27 01:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-27 01:30</span>
          <span class="news-item-title">伯恩茅斯最新消息：罗斯已准备好从埃瓦尼尔森事件中走出来</span>
          <span class="news-item-title-en">Bournemouth latest: Rose ready to move on from Evanilson incident</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/ipswich-town-vs-brentford/report/559610" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在临时主帅索内·阿卢科的带领下，伊普斯维奇展现出活力，但在与布伦特福德的比赛中以 0-0 战平，未能全取三分，令人遗憾。" data-title="Ipswich show signs of life in draw with Brentford" data-date="12-27 01:05" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-27 01:05</span>
          <span class="news-item-title">伊普斯维奇在与布伦特福德的平局中展现出活力</span>
          <span class="news-item-title-en">Ipswich show signs of life in draw with Brentford</span>
          <span class="news-value-point">💡 在临时主帅索内·阿卢科的带领下，伊普斯维奇展现出活力，但在与布伦特福德的比赛中以 0-0 战平，未能全取三分，令人遗憾</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/everton-vs-sunderland/report/559607" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="埃弗顿在以 0-2 输给桑德兰后遭到嘘声，他们在联赛中惨淡的无胜纪录已延长至七场。" data-title="Everton continue to slide after worrying Sunderland defeat" data-date="12-27 01:02" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-27 01:02</span>
          <span class="news-item-title">埃弗顿在令人担忧的输给桑德兰的比赛后继续下滑</span>
          <span class="news-item-title-en">Everton continue to slide after worrying Sunderland defeat</span>
          <span class="news-value-point">💡 埃弗顿在以 0-2 输给桑德兰后遭到嘘声，他们在联赛中惨淡的无胜纪录已延长至七场</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/fulham-vs-brighton-and-hove-albion/report/559608" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="富勒姆在克拉文小屋球场被嘘下场，布莱顿以 4-0 的大比分获胜，加剧了主教练阿尔瓦罗·阿尔维罗拉的压力。" data-title="Fulham thrashed by Brighton as fans turn on Arbeloa" data-date="12-27 01:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-27 01:00</span>
          <span class="news-item-title">布莱顿大胜富勒姆，球迷对阿尔贝罗亚不满</span>
          <span class="news-item-title-en">Fulham thrashed by Brighton as fans turn on Arbeloa</span>
          <span class="news-value-point">💡 富勒姆在克拉文小屋球场被嘘下场，布莱顿以 4-0 的大比分获胜，加剧了主教练阿尔瓦罗·阿尔维罗拉的压力</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/blackburn-rovers-vs-birmingham-city/report/560762" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="伯明翰在上半场和下半场临近结束时各进一球，以 2-0 的比分艰难取胜，而布莱克本则以 10 人应战。" data-title="Birmingham back to winning ways at Blackburn" data-date="12-27 01:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-27 01:00</span>
          <span class="news-item-title">伯明翰在对阵布莱克本的比赛中重返胜利轨道</span>
          <span class="news-item-title-en">Birmingham back to winning ways at Blackburn</span>
          <span class="news-value-point">💡 伯明翰在上半场和下半场临近结束时各进一球，以 2-0 的比分艰难取胜，而布莱克本则以 10 人应战</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/portsmouth-vs-watford/report/560767" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="伊克尔·布拉沃为面临降级威胁的沃特福德挽回一分，他们在对阵朴茨茅斯的比赛中从 0-3 和 2-4 落后奋起反击，最终以 4-4 战平。" data-title="Watford battle back to hold Pompey in eight" data-date="12-27 01:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-27 01:00</span>
          <span class="news-item-title">沃特福德奋力反击，将朴茨茅斯逼平 8-8</span>
          <span class="news-item-title-en">Watford battle back to hold Pompey in eight</span>
          <span class="news-value-point">💡 伊克尔·布拉沃为面临降级威胁的沃特福德挽回一分，他们在对阵朴茨茅斯的比赛中从 0-3 和 2-4 落后奋起反击，最终以 4-4 战平</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/lincoln-city-vs-west-bromwich-albion/report/560766" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="西布朗错失了与英冠领头羊米德尔斯堡积分扳平的机会，他们在与苦苦挣扎的林肯的比赛中以 0-0 战平。" data-title="West Brom held at Lincoln" data-date="12-27 01:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-27 01:00</span>
          <span class="news-item-title">西布朗在林肯战平</span>
          <span class="news-item-title-en">West Brom held at Lincoln</span>
          <span class="news-value-point">💡 西布朗错失了与英冠领头羊米德尔斯堡积分扳平的机会，他们在与苦苦挣扎的林肯的比赛中以 0-0 战平</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/west-ham-united-vs-norwich-city/report/560772" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在半空荡荡的伦敦体育场，西汉姆联与诺维奇战成 1-1 平局，这对于双方争取直接晋级的目标帮助甚微。" data-title="West Ham denied Boxing Day win by Norwich" data-date="12-27 01:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-27 01:00</span>
          <span class="news-item-title">西汉姆联在节礼日被诺维奇逆转</span>
          <span class="news-item-title-en">West Ham denied Boxing Day win by Norwich</span>
          <span class="news-value-point">💡 在半空荡荡的伦敦体育场，西汉姆联与诺维奇战成 1-1 平局，这对于双方争取直接晋级的目标帮助甚微</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/tottenham-hotspur-vs-bournemouth/report/559613" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="詹姆斯·麦迪逊打入了本场比赛的唯一一粒进球，热刺以 1-0 战胜伯恩茅斯，结束了四场不胜的颓势，并在英超联赛中超越了樱桃军团。" data-title="Maddison lifts Spurs above Bournemouth" data-date="12-27 00:55" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-27 00:55</span>
          <span class="news-item-title">麦迪逊助热刺力克伯恩茅斯</span>
          <span class="news-item-title-en">Maddison lifts Spurs above Bournemouth</span>
          <span class="news-value-point">💡 詹姆斯·麦迪逊打入了本场比赛的唯一一粒进球，热刺以 1-0 战胜伯恩茅斯，结束了四场不胜的颓势，并在英超联赛中超越了樱桃军团</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/ckx22vxv7l0xo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="阿斯顿维拉主教练乌奈·埃梅里表示，阿莱杭德罗·加尔纳乔希望在 1 月的转会窗口离开俱乐部。" data-title="Garnacho wants to leave Villa in January" data-date="12-27 00:51" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-27 00:51</span>
          <span class="news-item-title">加尔纳乔想在 1 月离开维拉</span>
          <span class="news-item-title-en">Garnacho wants to leave Villa in January</span>
          <span class="news-value-point">💡 阿斯顿维拉主教练乌奈·埃梅里表示，阿莱杭德罗·加尔纳乔希望在 1 月的转会窗口离开俱乐部</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cmvggpk43q1vo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="利兹联的伊利亚·格鲁耶夫在球队输给阿斯顿维拉的比赛中打入一个灾难性的乌龙球——它在令人震惊的乌龙球榜单上排名第几？" data-title="&#39;Absolute calamity&#39; - where does Gruev rank in list of shocking own goals?" data-date="12-27 00:28" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-27 00:28</span>
          <span class="news-item-title">“绝对灾难”——格鲁耶夫在令人震惊的乌龙球榜单上排名第几？</span>
          <span class="news-item-title-en">'Absolute calamity' - where does Gruev rank in list of shocking own goals?</span>
          <span class="news-value-point">💡 利兹联的伊利亚·格鲁耶夫在球队输给阿斯顿维拉的比赛中打入一个灾难性的乌龙球——它在令人震惊的乌龙球榜单上排名第几</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c6800v9kz447o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼联主教练毛里西奥·波切蒂诺（Mauricio Pochettino）叮嘱球队不要听信转会传闻，并表示如果球员担心自己的未来，他的“办公室24小时全天候开放”。" data-title="Pochettino wants Man Utd players to ignore transfer rumours" data-date="12-26 23:56" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-26 23:56</span>
          <span class="news-item-title">波切蒂诺希望曼联球员无视转会传闻</span>
          <span class="news-item-title-en">Pochettino wants Man Utd players to ignore transfer rumours</span>
          <span class="news-value-point">💡 曼联主教练毛里西奥·波切蒂诺（Mauricio Pochettino）叮嘱球队不要听信转会传闻，并表示如果球员担心自己的未来，他的“办公室24小…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/hull-city-vs-liverpool/live/559609" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Isak misses big early chance to give Liverpool lead at Hull LIVE!" data-title="Isak misses big early chance to give Liverpool lead at Hull LIVE!" data-date="12-26 23:55" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-26 23:55</span>
          <span class="news-item-title">伊萨克错失了早早为利物浦取得领先的绝佳机会，正在对阵赫尔城的比赛中！</span>
          <span class="news-item-title-en">Isak misses big early chance to give Liverpool lead at Hull LIVE!</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cm4gg503g18yo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="托尼·普利斯解释了他会如何处理像曼城门将詹卢伊吉·多纳鲁马本赛季这样频频犯错的门将。" data-title="Why Donnarumma is struggling - and what Man City should do" data-date="12-26 16:28" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-26 16:28</span>
          <span class="news-item-title">为什么多纳鲁马表现不佳——以及曼城应该怎么做</span>
          <span class="news-item-title-en">Why Donnarumma is struggling - and what Man City should do</span>
          <span class="news-value-point">💡 托尼·普利斯解释了他会如何处理像曼城门将詹卢伊吉·多纳鲁马本赛季这样频频犯错的门将</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025489/tottenham-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Spurs latest: Marmoush left out to improve &#39;physical condition&#39;, says De Zerbi" data-title="Spurs latest: Marmoush left out to improve &#39;physical condition&#39;, says De Zerbi" data-date="12-26 16:28" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-26 16:28</span>
          <span class="news-item-title">热刺最新消息：德泽尔比表示，马穆什被排除在外是为了改善“身体状况”</span>
          <span class="news-item-title-en">Spurs latest: Marmoush left out to improve 'physical condition', says De Zerbi</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.tomshardware.com/peripherals/gaming-keyboards/logitech-g-pro-x2-rapid-review" target="_blank" rel="noopener" data-cat="zonghe" data-summary="罗技 G Pro X2 Rapid 键盘具有坚固的结构和出色的打字体验，还配备了内置 OLED 屏幕，无需 G Hub 即可调整设置，且轮询率高达 8000 Hz。但它仍然是一款主流键盘，而且它在……" data-title="Logitech G Pro X2 Rapid review: Surprisingly refined but still mainstream" data-date="12-27 01:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-27 01:00</span>
          <span class="news-item-title">罗技 G Pro X2 快速评测：出人意料的精致，但仍属主流</span>
          <span class="news-item-title-en">Logitech G Pro X2 Rapid review: Surprisingly refined but still mainstream</span>
          <span class="news-value-point">💡 罗技 G Pro X2 Rapid 键盘具有坚固的结构和出色的打字体验，还配备了内置 OLED 屏幕，无需 G Hub 即可调整设置，且轮询率高…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/047/992.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 27 日消息，Epic 今日送出的游戏是《UNBEATABLE》，原价 98 元，一旦领取永久入库，限时 24 小时。下一款免费游戏将于 12 月 28 日公布。领取链接：《UNBEATABLE》IT之家附《UNBEATABLE》游戏简介：《UNBEATABLE》是一款充满日式动画气息的节奏冒险游戏。在这里，你将在舞台上大杀四方，同时真的把舞台砸个稀烂。在节奏玩法中，你只需要两个按键，一个管上，一个管下 – 超级好懂！而复杂的地方就在于真正做到。不要翻车喔。游戏的一半内容是四处游走，自顾自玩。另一半则需要追上他人。有个粉红色头发的女孩，名叫节拍 – 也就是你。你有许多事情要操心：警察到处都是，而且还都不明不白就生你的气。不过你也真是的，非要去结交那些明明白白招警察恨的家伙" data-title="Epic 喜加一：原价 98 元《UNBEATABLE》游戏免费领取" data-date="12-27 00:05" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-27 00:05</span>
          <span class="news-item-title">Epic 喜加一：原价 98 元《UNBEATABLE》游戏免费领取</span>
          <span class="news-value-point">💡 IT之家 12 月 27 日消息，Epic 今日送出的游戏是《UNBEATABLE》，原价 98 元，一旦领取永久入库，限时 24 小时</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/3d-printing/morpho-uv-desktop-3d-printer-review-bigger-vibrant-prints-with-less-odor" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Morpho携手冠军进军UV纹理打印领域。" data-title="Morpho UV desktop 3D printer review: Bigger, vibrant prints with less odor" data-date="12-27 00:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-27 00:00</span>
          <span class="news-item-title">Morpho UV桌面式3D打印机评测：打印尺寸更大、色彩更鲜艳、气味更小</span>
          <span class="news-item-title-en">Morpho UV desktop 3D printer review: Bigger, vibrant prints with less odor</span>
          <span class="news-value-point">💡 Morpho携手冠军进军UV纹理打印领域</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/047/991.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 26 日消息，科学家发现人体免疫系统能够天然产生阻断幽门螺杆菌的抗体，并以此为基础开发出一种实验性疫苗，在小鼠实验中成功预防了胃癌。这两项研究由瑞典于默奥大学、哥德堡大学、卡罗琳斯卡医学院等机构的研究人员参与完成，研究团队来自 15 个国家，共有 70 多名论文合著者。研究揭示了人体免疫系统抵御幽门螺杆菌的一种天然机制，并探索了通过疫苗或抗体治疗预防相关胃部疾病的可能性。相关研究于当地时间 12 月 23 日发表于《Science Translational Medicine》。▲ 普通抗体无法治愈幽门螺杆菌感染。相反，这种细菌会利用这些抗体（红色）来伪装自己。幸运的是，阻断性抗体（黄色）能够通过破坏细菌的黏附蛋白（绿色爪子）来减少细菌的附着，从而发挥作用。幽门螺杆菌是一" data-title="科学家发现幽门螺杆菌天然抗体，在小鼠实验中成功预防胃癌" data-date="12-26 23:58" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-26 23:58</span>
          <span class="news-item-title">科学家发现幽门螺杆菌天然抗体，在小鼠实验中成功预防胃癌</span>
          <span class="news-value-point">💡 IT之家 12 月 26 日消息，科学家发现人体免疫系统能够天然产生阻断幽门螺杆菌的抗体，并以此为基础开发出一种实验性疫苗，在小鼠实验中成功预防…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/047/990.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 26 日消息，华为商城在 12 月 19 日前后上架了 Mate 80 系列官方翻新机，涵盖 Mate 80、Mate 80 Pro、Mate 80 Pro Max 和 Mate 80 RS 非凡大师四款机型，售价 4199 元至 9999 元。官方翻新版本中，Mate 80 官方翻新版仅提供 12GB+512GB 曜石黑版本，售价 4199 元；Mate 80 Pro 提供 12GB+512GB 曜石黑、雪域白版本，售价 5299 元，以及 16GB+512GB 雪域白版本，售价 5799 元。华为 Mate 80 Pro Max 官方翻新版提供 16GB+512GB 极夜黑、极地银版本，售价 6299 元，以及 16GB+1TB 极夜黑版本，售价 7199 元。华为" data-title="4199 元起华为 Mate 80/Pro 系列官方翻新机上市：非凡大师最高 9999 元，较新机低 1200~2300 元" data-date="12-26 23:34" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-26 23:34</span>
          <span class="news-item-title">4199 元起华为 Mate 80/Pro 系列官方翻新机上市：非凡大师最高 9999 元，较新机低 1200~2300 元</span>
          <span class="news-value-point">💡 IT之家 12 月 26 日消息，华为商城在 12 月 19 日前后上架了 Mate 80 系列官方翻新机，涵盖 Mate 80、Mate 80…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/26/world/middleeast/christians-have-lived-in-gaza-for-about-2000-years-they-wonder-how-much-longer.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="在这个节日季，加沙的许多圣诞庆祝活动都显得朴素。战前巴勒斯坦基督徒人口中仅有约一半留了下来。" data-title="Christians Have Lived in Gaza for About 2,000 Years. They Wonder How Much Longer." data-date="12-26 23:33" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-26 23:33</span>
          <span class="news-item-title">基督徒在加沙生活了大约2000年。他们想知道还能再待多久。</span>
          <span class="news-item-title-en">Christians Have Lived in Gaza for About 2,000 Years. They Wonder How Much Longer.</span>
          <span class="news-value-point">💡 在这个节日季，加沙的许多圣诞庆祝活动都显得朴素</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/samsungs-32-inch-odyssey-g8-240hz-4k-qd-oled-gaming-monitor-is-a-ridiculous-38-percent-usd420-off-upgrade-your-monitor-to-the-premium-g80sh-oled-for-only-usd679-an-all-time-low-price" target="_blank" rel="noopener" data-cat="zonghe" data-summary="三星 32 英寸 Odyssey OLED G8 4K 240Hz 电竞显示器在 W00t 降价 420 美元！这款“编辑之选”显示器以历史最低价 679.99 美元出售，以超值价格提供令人惊叹的升级体验。" data-title="Samsung’s 32-inch Odyssey G8 240Hz 4K QD-OLED gaming monitor is a ridiculous 38% ($420) off– upgrade your monitor to the premium G80SH OLED for only $679, an all-time low price" data-date="12-26 23:30" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-26 23:30</span>
          <span class="news-item-title">三星 32 英寸 Odyssey G8 240Hz 4K QD-OLED 游戏显示器现享超值 38%（420 美元）折扣——仅需 679 美元即可将您的显示器升级为高端 G80SH OLED，这是有史以来的最低价格</span>
          <span class="news-item-title-en">Samsung’s 32-inch Odyssey G8 240Hz 4K QD-OLED gaming monitor is a ridiculous 38% ($420) off– upgrade your monitor to the premium G80SH OLED for only $679, an all-time low price</span>
          <span class="news-value-point">💡 三星 32 英寸 Odyssey OLED G8 4K 240Hz 电竞显示器在 W00t 降价 420 美元</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-26/10755425.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="记者26日从安徽省铜陵市消防救援局等部门了解到，铜陵市“12·25”事故系检修时转炉喷爆致人员死亡。" data-title="安徽铜陵“12·25”事故系检修时转炉喷爆致人员死亡" data-date="12-26 23:12" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-26 23:12</span>
          <span class="news-item-title">安徽铜陵“12·25”事故系检修时转炉喷爆致人员死亡</span>
          <span class="news-value-point">💡 记者26日从安徽省铜陵市消防救援局等部门了解到，铜陵市“12·25”事故系检修时转炉喷爆致人员死亡</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/047/988.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 26 日消息，华为 Mate 90 Air 今日推送鸿蒙 HarmonyOS 7.0.0.136 SP9 版本，本次更新新增录屏批注功能，边录屏边批注更直观，同时“关怀和无障碍”新增“随选朗读”功能，轻触内容即可朗读。IT之家整理如下：系统新增录屏批注功能，录屏时支持实时手写、圈画、标注重点，边录边批注，内容更直观 (开启录屏&gt; 点击录屏实况胶囊，进入实况卡片 &gt; 点击画笔图标)优化系统稳定性，让您的手机运行更稳定关怀和无障碍新增随选朗读功能，开启后点击工具栏的手指图标，轻触内容即可朗读；点击工具栏播放图标还可自动朗读全文，为您带来更便捷、更贴心的使用体验 (设置&gt; 关怀和无障碍 &gt; 随选朗读)显示优化桌面壁纸的显示效果应用优化部分应用的视频播放体验安全合入 2026 年" data-title="华为 Mate 90 Air 推送鸿蒙 HarmonyOS 7.0.0.136 SP9 版本：新增录屏批注、随选朗读等功能" data-date="12-26 23:03" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-26 23:03</span>
          <span class="news-item-title">华为 Mate 90 Air 推送鸿蒙 HarmonyOS 7.0.0.136 SP9 版本：新增录屏批注、随选朗读等功能</span>
          <span class="news-value-point">💡 IT之家 12 月 26 日消息，华为 Mate 90 Air 今日推送鸿蒙 HarmonyOS 7.0.0.136 SP9 版本，本次更新新增…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/peripherals/docking-stations-hubs/9-in-1-blu-ray-hub-hits-kickstarter-for-usd59-has-a-built-in-phone-charger-burns-100gb-bdxl-and-100-year-m-discs" target="_blank" rel="noopener" data-cat="zonghe" data-summary="这款9合1集线器让您在为手机充电和将文件传输到设备的同时，还能刻录CD、DVD和蓝光光盘。" data-title="9-in-1 Blu-ray hub hits Kickstarter for $59, has a built-in phone charger — burns 100GB BDXL and 100-year M-Discs" data-date="12-26 23:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-26 23:00</span>
          <span class="news-item-title">9 合 1 蓝光集线器在 Kickstarter 上售价 59 美元，内置手机充电器——可刻录 100GB BDXL 和 100 年 M-Disc</span>
          <span class="news-item-title-en">9-in-1 Blu-ray hub hits Kickstarter for $59, has a built-in phone charger — burns 100GB BDXL and 100-year M-Discs</span>
          <span class="news-value-point">💡 这款9合1集线器让您在为手机充电和将文件传输到设备的同时，还能刻录CD、DVD和蓝光光盘</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/047/987.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 26 日消息，1900 年，敦煌藏经洞被意外发现，出土 7.3 万余件文物。藏经洞究竟何时封闭，是全球敦煌学界百余年来持续关注的学术问题。据新华社今日报道，敦煌研究院与西北大学、英国牛津大学等机构联合开展的最新研究，通过碳十四测年等方法，将藏经洞最终封闭时间确定在公元 1002 年至 1022 年。1900 年，看守洞窟的王圆箓道士在清理积沙时，偶然发现一条裂缝，由此打开了藏经洞窟门。这间面积不足 8 平方米的窟室内，出土了涉及汉文、藏文、于阗文等多种文字的文物，内容涵盖佛经、官府文书、契约、账簿等，为研究古代敦煌的政治、经济、宗教与社会生活提供了丰富的一手材料。不过，洞内多数文物后来流失至英国、法国、俄罗斯、日本等 10 余个国家的 40 多家收藏机构。藏经洞的发现被视" data-title="科学家通过碳十四测年破解敦煌藏经洞百年谜题，封闭年代锁定公元 1002 年至 1022 年" data-date="12-26 22:55" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-26 22:55</span>
          <span class="news-item-title">科学家通过碳十四测年破解敦煌藏经洞百年谜题，封闭年代锁定公元 1002 年至 1022 年</span>
          <span class="news-value-point">💡 IT之家 12 月 26 日消息，1900 年，敦煌藏经洞被意外发现，出土 7.3 万余件文物</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/raspberry-pi/macos-27-runs-natively-on-a-raspberry-pi-5-with-a-single-command-open-source-project-malum-and-pectin-tools-use-custom-metal-drivers-and-kernelcache-translation-no-emulation-required" target="_blank" rel="noopener" data-cat="zonghe" data-summary="名为 Project Malum 和 Pectin 的两款开源工具可以通过内核缓存转换和自定义 Metal 图形驱动程序，直接在 Raspberry Pi 5、Compute Module 5（IO 板）或 Pi 500+ 上安装和运行 macOS 27.2.1。" data-title="macOS 27 runs natively on a Raspberry Pi 5 with a single command" data-date="12-26 22:30" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-26 22:30</span>
          <span class="news-item-title">macOS 27 可在 Raspberry Pi 5 上原生运行，只需一条命令</span>
          <span class="news-item-title-en">macOS 27 runs natively on a Raspberry Pi 5 with a single command</span>
          <span class="news-value-point">💡 名为 Project Malum 和 Pectin 的两款开源工具可以通过内核缓存转换和自定义 Metal 图形驱动程序，直接在 Raspber…</span>
        </a>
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
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-26/10755398.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网云南腾冲12月26日电 (时文枝)国家安全与边疆治理学术研讨会26日在云南省腾冲市召开。百余名国内高校、科研机构的专家学者齐聚“极边第一城”，立足西南边疆区位特点与治理实际，围绕国家安全与边疆治理领域重大理论与实践问题展开研讨。" data-title="百余名专家学者齐聚云南腾冲 共话国家安全与边疆治理" data-date="12-26 21:07" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-26 21:07</span>
          <span class="news-item-title">百余名专家学者齐聚云南腾冲 共话国家安全与边疆治理</span>
          <span class="news-value-point">💡 中新网云南腾冲12月26日电 (时文枝)国家安全与边疆治理学术研讨会26日在云南省腾冲市召开</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-27 01:46（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
