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
      <span>2026-12-11 08:30 抓取更新</span>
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
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×17 · 天空体育×13</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.chinanews.com.cn/gj/2026/12-11/10746625.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月11日电(管娜)当地时间12月10日，以色列议会通过对正直党领导人艾森科特组建新一届政府的信任投票。以色列第38届政府正式成立，艾森科特宣誓就任以色列总理，终结了内塔尼亚胡累计近20年的长期执政。" data-title="叱咤风云近二十载，内塔尼亚胡下台，以色列真能走出“内塔尼亚胡时代”吗？" data-date="12-11 08:18" data-source="中国新闻网">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
        <span class="hero-featured-date">🕒 12-11 08:18</span>
      </div>
      <h2 class="hero-featured-title">叱咤风云近二十载，内塔尼亚胡下台，以色列真能走出“内塔尼亚胡时代”吗？</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.chinanews.com.cn/sh/2026/12-11/10746633.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="见微" data-title="“手搓论文”也有“AI味儿”？AIGC检测正在扰乱“原创”" data-date="12-11 08:24" data-source="中国新闻网">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
      </div>
      <p class="hero-sub-title">“手搓论文”也有“AI味儿”？AIGC检测正在扰乱“原创”</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/football/live-blog/12040/13279295/brighton-transfers-latest-news-rumours-and-gossip-live-updates-goals-and-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Brighton latest: &#39;Everyone thought Monaco game was over,&#39; says Hurzeler" data-title="Brighton latest: &#39;Everyone thought Monaco game was over,&#39; says Hurzeler" data-date="12-11 07:45" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">Brighton latest: 'Everyone thought Monaco game was over,' says Hurzeler</p>
    </a>
    <a class="hero-sub-card" href="https://www.theverge.com/entertainment/1053900/the-game-awards-2026-news-trailers-announcements" target="_blank" rel="noopener" data-cat="zonghe" data-summary="The beginning of December is a time for holiday shopping, prepping for some well-earned time off, and a multihour show full of video game reveals. That’s right, it’s The Game Awards. Geoff Keighley’s annual extravaganza is ostensibly a place to celebrate the last year in games, which included heavy hitters like Control Resonant, The Legend […]" data-title="The Game Awards 2026: All the biggest news and trailers" data-date="12-11 08:30" data-source="The Verge">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-theverge">🌐 The Verge</span>
      </div>
      <p class="hero-sub-title">The Game Awards 2026: All the biggest news and trailers</p>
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
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-11/10746625.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月11日电(管娜)当地时间12月10日，以色列议会通过对正直党领导人艾森科特组建新一届政府的信任投票。以色列第38届政府正式成立，艾森科特宣誓就任以色列总理，终结了内塔尼亚胡累计近20年的长期执政。" data-title="叱咤风云近二十载，内塔尼亚胡下台，以色列真能走出“内塔尼亚胡时代”吗？" data-date="12-11 08:18" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-11 08:18</span>
          <span class="news-item-title">叱咤风云近二十载，内塔尼亚胡下台，以色列真能走出“内塔尼亚胡时代”吗？</span>
          <span class="news-value-point">💡 中新网12月11日电(管娜)当地时间12月10日，以色列议会通过对正直党领导人艾森科特组建新一届政府的信任投票</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-11/10746627.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="内塔尼亚胡，下台！艾森科特，任新总理；以色列政坛“一夜变天”；政局与中东走向暗流涌动 | 国际早察" data-title="内塔尼亚胡，下台！艾森科特，任新总理；以色列政坛“一夜变天”" data-date="12-11 07:44" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-11 07:44</span>
          <span class="news-item-title">内塔尼亚胡，下台！艾森科特，任新总理；以色列政坛“一夜变天”</span>
          <span class="news-value-point">💡 内塔尼亚胡，下台</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-11/10746622.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月11日电 据路透社报道，美国白宫表示，美国总统特朗普10日签署一项行政令，旨在与各州州长及立法者建立打击暴力犯罪的合作机制，推动立法改革，对犯下严重暴力罪行的未成年人可按成年人标准起诉。" data-title="特朗普签行政令：再提梁杰财遇害案，拟对严重暴力罪行未成年嫌犯按成人起诉" data-date="12-11 07:23" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-11 07:23</span>
          <span class="news-item-title">特朗普签行政令：再提梁杰财遇害案，拟对严重暴力罪行未成年嫌犯按成人起诉</span>
          <span class="news-value-point">💡 中新网12月11日电 据路透社报道，美国白宫表示，美国总统特朗普10日签署一项行政令，旨在与各州州长及立法者建立打击暴力犯罪的合作机制，推动立法…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-11/10746621.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月11日电(冯小妍)当地时间12月10日，以色列议会通过对正直党领导人艾森科特组建新一届政府的信任投票。以色列第38届政府正式成立，艾森科特宣誓就任以色列总理。" data-title="从军营走向权力巅峰，艾森科特凭什么击败内塔尼亚胡？" data-date="12-11 07:16" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-11 07:16</span>
          <span class="news-item-title">从军营走向权力巅峰，艾森科特凭什么击败内塔尼亚胡？</span>
          <span class="news-value-point">💡 中新网12月11日电(冯小妍)当地时间12月10日，以色列议会通过对正直党领导人艾森科特组建新一届政府的信任投票</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/10/us/israel-eisenkot-american-jews-reaction.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="Many expressed hope that Gadi Eisenkot’s ascent to prime minister would give Israel a chance to repair its fraying ties with the international community." data-title="Many American Jews See New Israeli Government as ‘Important Turning Point’" data-date="12-11 07:02" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-11 07:02</span>
          <span class="news-item-title">Many American Jews See New Israeli Government as ‘Important Turning Point’</span>
          <span class="news-value-point">💡 Many expressed hope that Gadi Eisenkot’s ascent to prime minister would …</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-11/10746618.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社纽约12月10日电 当地时间9日，中国驻纽约总领事馆举办“青春遇见中国”中小学专场开放日活动，来自美国纽约、新泽西、康涅狄格州10所学校的近300名师生参加。" data-title="近300名美国师生在纽约参加“青春遇见中国”开放日活动" data-date="12-11 07:00" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-11 07:00</span>
          <span class="news-item-title">近300名美国师生在纽约参加“青春遇见中国”开放日活动</span>
          <span class="news-value-point">💡 中新社纽约12月10日电 当地时间9日，中国驻纽约总领事馆举办“青春遇见中国”中小学专场开放日活动，来自美国纽约、新泽西、康涅狄格州10所学校的…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/video/podcasts/the-daily/100000011338571/netanyahu-is-out-what-now.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="In this episode of “The Call,” the host Natalie Kitroeff speaks with The Times’s Jerusalem Bureau Chief David Halbfinger following newly elected Prime Minister Gadi Eisenkot’s historic victory over Benjamin Netanyahu." data-title="Netanyahu Is Out. What Now?" data-date="12-11 06:32" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-11 06:32</span>
          <span class="news-item-title">Netanyahu Is Out. What Now?</span>
          <span class="news-value-point">💡 In this episode of “The Call,” the host Natalie Kitroeff speaks with The…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/10/us/politics/israel-eisenkot-netanyahu-democrats.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="Democrats, who have grown increasingly critical of Israel in recent years, voiced measured optimism about the ascent of Gadi Eisenkot. But some were more circumspect." data-title="Netanyahu’s Ouster as Israel’s Prime Minister Gives Democrats Hope, and Some Caution" data-date="12-11 06:26" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-11 06:26</span>
          <span class="news-item-title">Netanyahu’s Ouster as Israel’s Prime Minister Gives Democrats Hope, and Some Caution</span>
          <span class="news-value-point">💡 Democrats, who have grown increasingly critical of Israel in recent year…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-11/10746614.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="由于保加利亚等国提出异议，在多轮磋商后，欧盟成员国9日未能就第22轮对俄制裁方案达成一致，相关谈判陷入僵局。" data-title="欧盟第22轮对俄制裁谈判陷入僵局" data-date="12-11 05:57" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-11 05:57</span>
          <span class="news-item-title">欧盟第22轮对俄制裁谈判陷入僵局</span>
          <span class="news-value-point">💡 由于保加利亚等国提出异议，在多轮磋商后，欧盟成员国9日未能就第22轮对俄制裁方案达成一致，相关谈判陷入僵局</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-11/10746613.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="当地时间10日20时，黎巴嫩总理纳瓦夫·萨拉姆向全国发表电视讲话。萨拉姆重申政府的坚定立场，强调战争与和平的决定权必须完全掌握在国家手中，并依靠国家自身力量，将国家权力延伸至黎巴嫩全境。" data-title="黎巴嫩总理发表电视讲话 强调维护国家安全" data-date="12-11 05:56" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-11 05:56</span>
          <span class="news-item-title">黎巴嫩总理发表电视讲话 强调维护国家安全</span>
          <span class="news-value-point">💡 当地时间10日20时，黎巴嫩总理纳瓦夫·萨拉姆向全国发表电视讲话</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/10/world/middleeast/eisenkot-speech-israel-parliament.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="Before he was voted in as prime minister on Thursday, Mr. Eisenkot praised President Trump and promised a sharp break from Benjamin Netanyahu’s policies." data-title="Read Gadi Eisenkot’s Speech to Israel’s Parliament" data-date="12-11 05:54" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-11 05:54</span>
          <span class="news-item-title">Read Gadi Eisenkot’s Speech to Israel’s Parliament</span>
          <span class="news-value-point">💡 Before he was voted in as prime minister on Thursday, Mr. Eisenkot prais…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-11/10746611.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="当地时间10日晚，以色列第38届政府宣誓就职，正直党主席埃森科特出任第15任以色列总理。" data-title="以色列新一届政府宣誓就职 埃森科特出任总理" data-date="12-11 05:52" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-11 05:52</span>
          <span class="news-item-title">以色列新一届政府宣誓就职 埃森科特出任总理</span>
          <span class="news-value-point">💡 当地时间10日晚，以色列第38届政府宣誓就职，正直党主席埃森科特出任第15任以色列总理</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-11/10746607.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月11日电 12月10日，中共中央政治局委员、外交部长王毅在北京同法国外长巴罗举行会谈。" data-title="王毅同法国外长巴罗会谈" data-date="12-11 01:05" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-11 01:05</span>
          <span class="news-item-title">王毅同法国外长巴罗会谈</span>
          <span class="news-value-point">💡 中新社北京12月11日电 12月10日，中共中央政治局委员、外交部长王毅在北京同法国外长巴罗举行会谈</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-11/10746605.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月11日电 12月10日，中共中央政治局委员、外交部长王毅在北京会见慕尼黑安全会议主席伊辛格。" data-title="王毅会见慕尼黑安全会议主席伊辛格" data-date="12-11 00:26" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-11 00:26</span>
          <span class="news-item-title">王毅会见慕尼黑安全会议主席伊辛格</span>
          <span class="news-value-point">💡 中新社北京12月11日电 12月10日，中共中央政治局委员、外交部长王毅在北京会见慕尼黑安全会议主席伊辛格</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-10/10746602.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社伦敦12月10日电 (记者 欧阳开宇)英国内政部10日宣布，暂停向厄立特里亚公民签发访客签证，以此施压厄方配合接收遣返移民。这是英国首次针对单一国家实施全覆盖访客签证暂停措施。" data-title="英国暂停向厄立特里亚公民发放访客签证" data-date="12-10 23:55" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-10 23:55</span>
          <span class="news-item-title">英国暂停向厄立特里亚公民发放访客签证</span>
          <span class="news-value-point">💡 中新社伦敦12月10日电 (记者 欧阳开宇)英国内政部10日宣布，暂停向厄立特里亚公民签发访客签证，以此施压厄方配合接收遣返移民</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-11/10746633.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="见微" data-title="“手搓论文”也有“AI味儿”？AIGC检测正在扰乱“原创”" data-date="12-11 08:24" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-11 08:24</span>
          <span class="news-item-title">“手搓论文”也有“AI味儿”？AIGC检测正在扰乱“原创”</span>
          <span class="news-value-point">💡 见微</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/040/222.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 11 日消息，谷歌昨日（12 月 10 日）发布博文，宣布为桌面版 Chrome 浏览器中的 Gemini 推出三项 AI skill 技能更新，即日起已逐步推送。IT之家注：AI skill 是可重复使用的指令集，用来让 Gemini 稳定完成特定任务。用户此前只能手动编写，现在只需用日常语言描述想要的功能，Gemini 便会自动生成，并在过程中追问细节，确保结果符合预期。自 AI skill 推出以来，用户已创建数百万个技能，用于比较商品、总结研究资料等重复性网页任务。第一项更新是参考文件。用户不必再在提示词里长篇说明，可以在 skill 里附加参考文件，例如团队风格指南、家庭饮食禁忌，或个人写作样本。早期测试用户已把它用在三类场景：对照团队清单检查稿件和项目文档，把" data-title="零门槛玩转自动化：谷歌 Chrome 浏览器升级 AI 体验，帮你比价、查资料等" data-date="12-11 07:55" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-11 07:55</span>
          <span class="news-item-title">零门槛玩转自动化：谷歌 Chrome 浏览器升级 AI 体验，帮你比价、查资料等</span>
          <span class="news-value-point">💡 IT之家 12 月 11 日消息，谷歌昨日（12 月 10 日）发布博文，宣布为桌面版 Chrome 浏览器中的 Gemini 推出三项 AI …</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/10/technology/nvidia-ceo-jensen-huang-hearing.html" target="_blank" rel="noopener" data-cat="keji" data-summary="The embattled Nvidia chief executive outlined new security measures in a statement released before he faced a House panel. He is expected to discuss classified matters behind closed doors." data-title="Jensen Huang Pledges to Remake Nvidia’s Chip Business to Prevent Smuggling" data-date="12-11 07:03" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-11 07:03</span>
          <span class="news-item-title">Jensen Huang Pledges to Remake Nvidia’s Chip Business to Prevent Smuggling</span>
          <span class="news-value-point">💡 The embattled Nvidia chief executive outlined new security measures in a…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/tech/1054113/apple-homeview-software-version-27-3-update-ai-assistants" target="_blank" rel="noopener" data-cat="keji" data-summary="Apple now lets HomeView users talk with third-party AI chatbots like ChatGPT, Gemini, and Claude thanks to HomeView Software Version 27.3, which launched today as the first major software update for the recently-released smart display, as reported by 9to5Mac. As part of the update, &quot;Supported third-party voice-based conversation apps automatically" data-title="The HomeView’s first big update lets you chat with AI assistants like ChatGPT and Claude" data-date="12-11 05:59" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-11 05:59</span>
          <span class="news-item-title">The HomeView’s first big update lets you chat with AI assistants like ChatGPT and Claude</span>
          <span class="news-value-point">💡 Apple now lets HomeView users talk with third-party AI chatbots like Cha…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/tech/1054033/jensen-huang-nvidia-house-intelligence-hearing" target="_blank" rel="noopener" data-cat="keji" data-summary="Nvidia CEO Jensen Huang says the company will adopt a new compliance policy in response to concerns about chip smuggling. In remarks prepared for a closed-door hearing before the US House Intelligence Committee, Huang says Nvidia will &quot;retain ownership&quot; of the computer systems it supplies to regional cloud providers, as reported earlier by Bloomber" data-title="Jensen Huang says Nvidia will ‘retain ownership’ of AI cloud systems to combat chip smuggling" data-date="12-11 05:28" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-11 05:28</span>
          <span class="news-item-title">Jensen Huang says Nvidia will ‘retain ownership’ of AI cloud systems to combat chip smuggling</span>
          <span class="news-value-point">💡 Nvidia CEO Jensen Huang says the company will adopt a new compliance pol…</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/10/here-is-jensen-huangs-plan-to-stop-nvidia-chip-diversion/" target="_blank" rel="noopener" data-cat="keji" data-summary="The embattled Nvidia CEO testified in Congress for the third time this month." data-title="Here is Jensen Huang’s plan to stop Nvidia chip diversion" data-date="12-11 05:20" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-11 05:20</span>
          <span class="news-item-title">Here is Jensen Huang’s plan to stop Nvidia chip diversion</span>
          <span class="news-value-point">💡 The embattled Nvidia CEO testified in Congress for the third time this m…</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/10/google-engineer-resigns-over-reckless-pace-of-ai-development/" target="_blank" rel="noopener" data-cat="keji" data-summary="After 14 years at Google, engineer Jeff Klingner has publicly resigned over the firm&#39;s break with its stance on building AI weapons and its &quot;reckless pace of AI development.&quot;" data-title="Google engineer resigns over ‘reckless pace of AI development’" data-date="12-11 05:14" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-11 05:14</span>
          <span class="news-item-title">Google engineer resigns over ‘reckless pace of AI development’</span>
          <span class="news-value-point">💡 After 14 years at Google, engineer Jeff Klingner has publicly resigned o…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/news/1053977/google-gemini-transcribe-live-1-ai-audio-model" target="_blank" rel="noopener" data-cat="keji" data-summary="Google is launching two new AI models for audio transcription, and they&#39;ll be available to use inside the Gemini app, the company says. The models, Gemini Transcribe Live 1 and Gemini Transcribe 1, &quot;deliver higher accuracy&quot; and let users add as many as 1,000 custom terms, according to Google. Here&#39;s how Google describes the new […]" data-title="Google’s new Gemini transcription models are built right into the app" data-date="12-11 03:29" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-11 03:29</span>
          <span class="news-item-title">Google’s new Gemini transcription models are built right into the app</span>
          <span class="news-value-point">💡 Google is launching two new AI models for audio transcription, and they'…</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/10/gemini-in-chrome-can-now-automatically-apply-saved-ai-skills/" target="_blank" rel="noopener" data-cat="keji" data-summary="You can now have Chrome automatically apply skills, chat with Gemini to create a skill, and add reference files alongside your instructions." data-title="Gemini in Chrome can now automatically apply saved AI skills" data-date="12-11 02:49" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-11 02:49</span>
          <span class="news-item-title">Gemini in Chrome can now automatically apply saved AI skills</span>
          <span class="news-value-point">💡 You can now have Chrome automatically apply skills, chat with Gemini to …</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/10/instinct-brings-its-ai-agent-to-google-messages-with-rcs-support/" target="_blank" rel="noopener" data-cat="keji" data-summary="The AI assistant is expanding its reach through a Google partnership that lets users interact with it via RCS, with no new app to download." data-title="Instinct brings its AI agent to Google Messages with RCS support" data-date="12-11 00:39" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-11 00:39</span>
          <span class="news-item-title">Instinct brings its AI agent to Google Messages with RCS support</span>
          <span class="news-value-point">💡 The AI assistant is expanding its reach through a Google partnership tha…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/policy/nvidia-warns-it-may-face-export-control-fines-over-shipments-to-taiwan-customer-company-vows-to-self-report-any-violations-says-penalties-reasonably-possible-and-could-be-material" target="_blank" rel="noopener" data-cat="keji" data-summary="While investigations about Nvidia’s role in AI chip diversion are still under underway, it seems that the company is preparing for every contingency." data-title="Nvidia warns it may face export control fines over shipments to Taiwan customer" data-date="12-11 00:19" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-11 00:19</span>
          <span class="news-item-title">Nvidia warns it may face export control fines over shipments to Taiwan customer</span>
          <span class="news-value-point">💡 While investigations about Nvidia’s role in AI chip diversion are still …</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/040/189.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 10 日消息，Siri 联合创始人汤姆 · 格鲁伯（Tom Gruber）正与 AI 企业家本 · 维戈达（Ben Vigoda）合作成立非营利组织 Agentic Ecommerce Commons，计划制定一套面向 AI 购物智能体的开放通信协议，希望让 AI 智能体在网购过程中更好地维护消费者利益，帮助用户识别虚假商品信息、筛选可靠商家并争取更合适的交易条件。据《连线》（WIRED）当地时间 12 月 9 日报道，随着 AI 智能体逐渐具备自主搜索商品、比较价格乃至完成购买的能力，格鲁伯认为，消费者需要关注一个问题：这些 AI 智能体究竟代表谁的利益？他指出，现有 AI 服务背后的商业模式可能影响商品推荐结果。例如，Meta 和 OpenAI 均拥有广告业务，理论上" data-title="AI 购物也能货比三家：苹果 Siri 联合创始人拟制定 AI 购物智能体开放协议，希望能帮消费者争取到最优惠的价格" data-date="12-10 23:26" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-10 23:26</span>
          <span class="news-item-title">AI 购物也能货比三家：苹果 Siri 联合创始人拟制定 AI 购物智能体开放协议，希望能帮消费者争取到最优惠的价格</span>
          <span class="news-value-point">💡 IT之家 12 月 10 日消息，Siri 联合创始人汤姆 · 格鲁伯（Tom Gruber）正与 AI 企业家本 · 维戈达（Ben Vigo…</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/10/sunflowers-ai-email-app-is-designed-to-make-your-inbox-a-calmer-place/" target="_blank" rel="noopener" data-cat="keji" data-summary="Sunflower 获得了 420 万美元的种子轮融资，利用人工智能来个性化您的收件箱，减少杂乱无章的邮件，并帮助您以自己的语气回复电子邮件。" data-title="Sunflower’s AI email app is designed to make your inbox a calmer place" data-date="12-10 23:20" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-10 23:20</span>
          <span class="news-item-title">Sunflower的AI电子邮件应用旨在让您的收件箱变得更清爽</span>
          <span class="news-item-title-en">Sunflower’s AI email app is designed to make your inbox a calmer place</span>
          <span class="news-value-point">💡 Sunflower 获得了 420 万美元的种子轮融资，利用人工智能来个性化您的收件箱，减少杂乱无章的邮件，并帮助您以自己的语气回复电子邮件</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/040/187.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 10 日消息，技嘉董事长叶培城今日出席技嘉旗下技钢科技 GAIFA 算力中心启用暨技算力正式营运记者会时，谈到了有关英伟达受管制 AI 芯片疑似经第三地流入中国的争议。他表示，技嘉将进一步加强客户审核机制，未来必须完成事先送审、事先审核，确认通过后才会安排服务器生产和发货。他强调，公司与客户签订的合约明确禁止产品转运，若发现客户违规，公司将依法依约追究责任。他还表示，技嘉一直按照法规执行出货，确保相关业务合法合规，但部分媒体报道存在偏颇和穿凿附会，对一家负责任的企业并不公平。对于客户擅自将产品转运至其他国家或地区的情况，叶培城表示，技嘉在出货合约中已经明确约定禁止转运，货物交付至哪个国家，就应当留在该国。如果客户私下违规转运，公司将依法依约处理，不允许类似情况反复发生。此" data-title="技嘉董事长叶培城回应英伟达 Blackwell 服务器不小心流入上海：合约明确禁止转运，违规将依法追责" data-date="12-10 23:19" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-10 23:19</span>
          <span class="news-item-title">技嘉董事长叶培城回应英伟达 Blackwell 服务器不小心流入上海：合约明确禁止转运，违规将依法追责</span>
          <span class="news-value-point">💡 IT之家 12 月 10 日消息，技嘉董事长叶培城今日出席技嘉旗下技钢科技 GAIFA 算力中心启用暨技算力正式营运记者会时，谈到了有关英伟达受…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/cpus/hp-confirms-next-gen-amd-zen-6-mobile-processors-will-arrive-by-summer-next-year-elitebook-x-g3-launches-with-amd-and-intel-nova-lake-in-2027" target="_blank" rel="noopener" data-cat="keji" data-summary="惠普确认，其EliteBook G3a将于夏季搭载新一代AMD处理器上市，这终于为备受期待的AMD Zen 6的发布确定了时间表。" data-title="HP confirms next-gen AMD Zen 6 mobile processors will arrive by summer next year" data-date="12-10 23:02" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-10 23:02</span>
          <span class="news-item-title">惠普确认下一代AMD Zen 6移动处理器将于明年夏季面世</span>
          <span class="news-item-title-en">HP confirms next-gen AMD Zen 6 mobile processors will arrive by summer next year</span>
          <span class="news-value-point">💡 惠普确认，其EliteBook G3a将于夏季搭载新一代AMD处理器上市，这终于为备受期待的AMD Zen 6的发布确定了时间表</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13279295/brighton-transfers-latest-news-rumours-and-gossip-live-updates-goals-and-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Brighton latest: &#39;Everyone thought Monaco game was over,&#39; says Hurzeler" data-title="Brighton latest: &#39;Everyone thought Monaco game was over,&#39; says Hurzeler" data-date="12-11 07:45" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-11 07:45</span>
          <span class="news-item-title">Brighton latest: 'Everyone thought Monaco game was over,' says Hurzeler</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13575723/european-football-news-and-transfers-barcelona-real-madrid-psg-bayern-munich-latest-and-more" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Hearts secure first European win of season" data-title="Hearts secure first European win of season" data-date="12-11 07:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-11 07:00</span>
          <span class="news-item-title">Hearts secure first European win of season</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13621754/premier-league-predictions-jones-knows-best-bets-manchester-city-vs-chelsea-arsenal-vs-bournemouth-and-more" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="我们的顶级投注顾问刘易斯·琼斯（又名Jones Knows）提供他对英超联赛的分析和投注见解。" data-title="PL Predictions: How will your team fare this weekend?" data-date="12-11 02:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-11 02:00</span>
          <span class="news-item-title">PL预测：您的团队本周末的表现如何？</span>
          <span class="news-item-title-en">PL Predictions: How will your team fare this weekend?</span>
          <span class="news-value-point">💡 我们的顶级投注顾问刘易斯·琼斯（又名Jones Knows）提供他对英超联赛的分析和投注见解</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c6kgvyp91vwwo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="BBC Sport football expert Chris Sutton takes on The Twang frontman Phil Etheridge, plus the BBC readers and AI, with his predictions for this weekend&#39;s Premier League fixtures." data-title="Sutton&#39;s predictions v The Twang frontman Phil Etheridge" data-date="12-11 01:35" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-11 01:35</span>
          <span class="news-item-title">Sutton's predictions v The Twang frontman Phil Etheridge</span>
          <span class="news-value-point">💡 BBC Sport football expert Chris Sutton takes on The Twang frontman Phil …</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13279303/everton-transfers-latest-news-rumours-and-gossip-live-updates-goals-and-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Everton latest: Norgaard undergoes surgery" data-title="Everton latest: Norgaard undergoes surgery" data-date="12-11 01:35" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-11 01:35</span>
          <span class="news-item-title">Everton latest: Norgaard undergoes surgery</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13622308/why-have-liverpool-not-kicked-on-under-andoni-iraola-after-manchester-united-thrashing-in-november" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="利物浦回来了。弗洛里安·维尔茨这块拼图的最后一块终于拼上了，主场以 4-0 大胜曼联，让人看到了希望，安多尼·伊拉奥拉已经打造出了一支与他的理念相符的球队。" data-title="Why has Liverpool&#39;s uptick stalled under Iraola?" data-date="12-10 23:50" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-10 23:50</span>
          <span class="news-item-title">为什么利物浦在伊拉奥拉的带领下势头停滞不前？</span>
          <span class="news-item-title-en">Why has Liverpool's uptick stalled under Iraola?</span>
          <span class="news-value-point">💡 利物浦回来了</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13622308/why-have-liverpool-not-kicked-on-under-andoni-iraola-after-manchester-united-thrashing-in-november" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="利物浦回来了。弗洛里安·维尔茨这块拼图的最后一块终于拼上了，主场以 4-0 大胜曼联，让人看到了希望，安多尼·伊拉奥拉已经打造出了一支与他的理念相符的球队。" data-title="Why has Liverpool&#39;s uptick stalled under Iraola?" data-date="12-10 23:50" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-10 23:50</span>
          <span class="news-item-title">为什么利物浦在伊拉奥拉的带领下势头停滞不前？</span>
          <span class="news-item-title-en">Why has Liverpool's uptick stalled under Iraola?</span>
          <span class="news-value-point">💡 利物浦回来了</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13622328/david-gray-new-kilmarnock-boss-says-time-was-right-to-return-to-dugout-after-hibernian-departure" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="大卫·格雷（David Gray）在接受天空体育新闻采访时表示，在被希伯尼安解雇仅三个月后，现在是重返教练席的“最佳时机”。" data-title="&#39;Time was right&#39; for new Kilmarnock boss Gray" data-date="12-10 23:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-10 23:00</span>
          <span class="news-item-title">对于新任基尔马诺克主帅格雷来说，“时机正好”</span>
          <span class="news-item-title-en">'Time was right' for new Kilmarnock boss Gray</span>
          <span class="news-value-point">💡 大卫·格雷（David Gray）在接受天空体育新闻采访时表示，在被希伯尼安解雇仅三个月后，现在是重返教练席的“最佳时机”</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/watch/video/13622388/why-are-english-clubs-are-struggling-in-the-champions-league" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="欧洲足球专家安迪·布拉塞尔表示，尽管英格兰俱乐部在本赛季欧冠联赛中表现不佳，但没有理由感到恐慌。" data-title="&#39;Nothing to panic about&#39; - Why are English clubs struggling in the Champions League?" data-date="12-10 22:37" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-10 22:37</span>
          <span class="news-item-title">“没什么好担心的”——为什么英格兰俱乐部在欧冠中表现不佳？</span>
          <span class="news-item-title-en">'Nothing to panic about' - Why are English clubs struggling in the Champions League?</span>
          <span class="news-value-point">💡 欧洲足球专家安迪·布拉塞尔表示，尽管英格兰俱乐部在本赛季欧冠联赛中表现不佳，但没有理由感到恐慌</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025489/tottenham-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Spurs latest: De Zerbi has &#39;good relationship&#39; with Udogie after cryptic messages" data-title="Spurs latest: De Zerbi has &#39;good relationship&#39; with Udogie after cryptic messages" data-date="12-10 22:15" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-10 22:15</span>
          <span class="news-item-title">热刺最新消息：在神秘信息之后，德泽尔比与乌多吉“关系良好”</span>
          <span class="news-item-title-en">Spurs latest: De Zerbi has 'good relationship' with Udogie after cryptic messages</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13025489/tottenham-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Spurs latest: De Zerbi has &#39;good relationship&#39; with Udogie after cryptic messages" data-title="Spurs latest: De Zerbi has &#39;good relationship&#39; with Udogie after cryptic messages" data-date="12-10 22:15" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-10 22:15</span>
          <span class="news-item-title">热刺最新消息：在神秘信息之后，德泽尔比与乌多吉“关系良好”</span>
          <span class="news-item-title-en">Spurs latest: De Zerbi has 'good relationship' with Udogie after cryptic messages</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c6g7l42881vvo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼联预计要等到 2 月 1 日转会窗口关闭后才会任命杰森·威尔科克斯的继任者担任足球总监。" data-title="Man Utd unlikely to get Wilcox replacement before transfer window shuts" data-date="12-10 21:00" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-10 21:00</span>
          <span class="news-item-title">曼联不太可能在转会窗口关闭前找到威尔科克斯的替代者</span>
          <span class="news-item-title-en">Man Utd unlikely to get Wilcox replacement before transfer window shuts</span>
          <span class="news-value-point">💡 曼联预计要等到 2 月 1 日转会窗口关闭后才会任命杰森·威尔科克斯的继任者担任足球总监</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13622342/man-utd-director-of-football-search-paul-mitchell-and-dougie-freedman-leading-contenders-to-succeed-jason-wilcox" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼联正在缩小对新足球总监的选拔范围，保罗·米切尔（Paul Mitchell）和道吉·弗里德曼（Dougie Freedman）已成为接替杰森·威尔科克斯（Jason Wilcox）的两大热门人选。" data-title="Mitchell and Freedman frontrunners in Man Utd director of football search" data-date="12-10 20:55" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-10 20:55</span>
          <span class="news-item-title">米切尔和弗里德曼是曼联足球总监人选的热门候选人</span>
          <span class="news-item-title-en">Mitchell and Freedman frontrunners in Man Utd director of football search</span>
          <span class="news-value-point">💡 曼联正在缩小对新足球总监的选拔范围，保罗·米切尔（Paul Mitchell）和道吉·弗里德曼（Dougie Freedman）已成为接替杰森·…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025491/aston-villa-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Aston Villa latest: Why Emery was one exit the club could not allow" data-title="Aston Villa latest: Why Emery was one exit the club could not allow" data-date="12-10 19:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-10 19:30</span>
          <span class="news-item-title">阿斯顿维拉最新消息：为什么埃梅里是俱乐部不能允许的离队人选</span>
          <span class="news-item-title-en">Aston Villa latest: Why Emery was one exit the club could not allow</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c6z0v0r9n5vko?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="阿斯顿维拉主教练乌奈·埃梅里签下新合同，合同期至 2031 年。" data-title="Emery signs new Villa deal until 2031" data-date="12-10 19:03" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-10 19:03</span>
          <span class="news-item-title">埃梅里与阿斯顿维拉签下新合同，直至 2031 年</span>
          <span class="news-item-title-en">Emery signs new Villa deal until 2031</span>
          <span class="news-value-point">💡 阿斯顿维拉主教练乌奈·埃梅里签下新合同，合同期至 2031 年</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.theverge.com/entertainment/1053900/the-game-awards-2026-news-trailers-announcements" target="_blank" rel="noopener" data-cat="zonghe" data-summary="The beginning of December is a time for holiday shopping, prepping for some well-earned time off, and a multihour show full of video game reveals. That’s right, it’s The Game Awards. Geoff Keighley’s annual extravaganza is ostensibly a place to celebrate the last year in games, which included heavy hitters like Control Resonant, The Legend […]" data-title="The Game Awards 2026: All the biggest news and trailers" data-date="12-11 08:30" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-11 08:30</span>
          <span class="news-item-title">The Game Awards 2026: All the biggest news and trailers</span>
          <span class="news-value-point">💡 The beginning of December is a time for holiday shopping, prepping for s…</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/c5evrl2wlmm8o/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zonghe" data-summary="国际科学家团体“酒精宿醉研究小组”成员安德鲁·斯科利博士就一夜豪饮后的早晨应该吃什么提供建议。" data-title="你常吃的解酒食品可能让宿醉更糟糕 不妨试试这四种替代品" data-date="12-11 08:12" data-source="BBC">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-11 08:12</span>
          <span class="news-item-title">你常吃的解酒食品可能让宿醉更糟糕 不妨试试这四种替代品</span>
          <span class="news-value-point">💡 国际科学家团体“酒精宿醉研究小组”成员安德鲁·斯科利博士就一夜豪饮后的早晨应该吃什么提供建议</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/040/226.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 11 日消息，继此前的 MAG Z990 TOMAHAWK WIFI7 后，微星 (MSI) 官方昨日又对 MPG Z990 CARBON 主板进行了预热。遗憾的是，此次预热视频中包含的产品细节相对较少，仅可确认该主板延续了传统的“暗黑”风格设计，右上角散热装甲上的龙盾徽标灯区从仅有轮廓升级到更丰富细节，配备 2 条金属加固 PCIe 插槽。" data-title="微星预热 MPG Z990 CARBON 主板：RGB 龙盾徽标灯效迎更新" data-date="12-11 08:11" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-11 08:11</span>
          <span class="news-item-title">微星预热 MPG Z990 CARBON 主板：RGB 龙盾徽标灯效迎更新</span>
          <span class="news-value-point">💡 IT之家 12 月 11 日消息，继此前的 MAG Z990 TOMAHAWK WIFI7 后，微星 (MSI) 官方昨日又对 MPG Z990…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/040/225.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 11 日消息，科技媒体 YtechB 昨日（12 月 10 日）发布博文，分享了一组渲染图，展示了小米 REDMI Pad 3 平板，并首次曝光了银色、灰色和粉色 3 种配色。小米 REDMI Pad 3 平板近期已通过印度标准局（BIS）机构认证，显示该平板会推出 WiFi 和 LTE 两个版本。爆料称，该平板将搭载 10000mAh 大电池，支持 15W 充电，最高配备 8GB 内存和 256GB 存储，并具备 IP52 级防尘防水能力。外观方面，根据曝光的渲染图，小米 REDMI Pad 3 平板沿用前代设计，机身背部仍为单摄方案，摄像头位于一条竖向长条形模组内，并带有 AI Camera 标识。渲染图仅展示了机身正面、背面和侧面，未显示顶部和底部边缘，因此充电接口" data-title="小米 REDMI Pad 3 平板渲染图首曝：10000mAh 电池，3 种配色抢先看" data-date="12-11 08:10" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-11 08:10</span>
          <span class="news-item-title">小米 REDMI Pad 3 平板渲染图首曝：10000mAh 电池，3 种配色抢先看</span>
          <span class="news-value-point">💡 IT之家 12 月 11 日消息，科技媒体 YtechB 昨日（12 月 10 日）发布博文，分享了一组渲染图，展示了小米 REDMI Pad …</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/040/224.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 11 日消息，据《商业内幕》今天（11 日）凌晨报道，在谷歌工作 14 年、几乎整个任职期间都在谷歌翻译团队的资深员工杰夫 · 克林格纳，因对 AI 发展速度感到担忧而决定离职。他在公开辞职信中写道：“我见过一些比我更优秀的人，他们比我更聪明、更有见识，也更有影响力。他们曾试图让谷歌采取更加谨慎的态度，但最终都没有成功。随着我对公司的不信任日益加深，我也意识到自己提出的意见无法推动公司改变，因此决定离开。”克林格纳对谷歌的信任逐渐消退。最初，让他产生这种不信任的，是他看到谷歌背离了不协助开发 AI 驱动武器的承诺。谷歌发言人对此重申，公司反对在缺乏适当人类监督的情况下将 AI 用于自主武器。“正如我们此前所说，我们仍坚持公共部门和私营部门达成的共识，即 AI 不应在缺乏适" data-title="14 年谷歌老兵杰夫 · 克林格纳离职：AI 发展太快，难以阻止这种疯狂" data-date="12-11 08:00" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-11 08:00</span>
          <span class="news-item-title">14 年谷歌老兵杰夫 · 克林格纳离职：AI 发展太快，难以阻止这种疯狂</span>
          <span class="news-value-point">💡 IT之家 12 月 11 日消息，据《商业内幕》今天（11 日）凌晨报道，在谷歌工作 14 年、几乎整个任职期间都在谷歌翻译团队的资深员工杰夫 …</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/040/223.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 11 日消息，微软宣布为 B 社旗下发行超过 20 年的经典角色扮演游戏《上古卷轴 3：晨风（The Elder Scrolls III：Morrowind）》正式加入 XBOX 成就系统，玩家现在可以在游戏中解锁 50 项成就，累计获得 1000 点 Gamerscore 成就分数。公开信息显示，《上古卷轴 3：晨风》最初于 2002 年发售，此次更新是该游戏首次正式支持 XBOX 成就系统。新增的 50 项成就涵盖主线剧情、派系加入、角色成长，以及《审判席（Tribunal）和》《血月（Bloodmoon）》两部扩展内容。玩家可以通过加入不同公会、将角色提升至 50 级，甚至变身狼人等方式解锁相应成就。这些成就适用于兼容的 XBOX 主机，以及微软通过向下兼容计划在" data-title="微软为经典游戏《上古卷轴 3：晨风》加入 XBOX 成就系统，提供 50 项成就" data-date="12-11 07:57" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-11 07:57</span>
          <span class="news-item-title">微软为经典游戏《上古卷轴 3：晨风》加入 XBOX 成就系统，提供 50 项成就</span>
          <span class="news-value-point">💡 IT之家 12 月 11 日消息，微软宣布为 B 社旗下发行超过 20 年的经典角色扮演游戏《上古卷轴 3：晨风（The Elder Scrol…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/040/221.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 11 日消息，据央视新闻报道，中国铁路广州局集团有限公司联合广州白云机场推出了“经广飞 · 广湛畅行”活动，12 月 31 日前符合条件的旅客可享受指定广湛高铁车次票价 8 折等优惠。据报道，两类旅客可参与“经广飞 · 广湛畅行”活动：48 小时内搭乘广湛高铁指定车次从粤西地区抵达广州站或广州白云站，且持有当日白云机场出港机票的旅客；持有当日白云机场抵达机票，48 小时内从广州站、广州白云站搭乘广湛高铁指定车次前往粤西地区的旅客。除优惠福利外，铁路广州局还对空铁联运换乘流程进行了优化。广州白云站新增空铁联运宣传提示牌，在出站层等关键点位配备电子屏滚动播报服务信息，方便旅客快速定位服务点位、知晓办理流程。旅客亦可在广州白云站东下沉广场南侧的空铁联运服务中心快速办理航空值机、" data-title="国铁联合白云机场推出“经广飞 · 广湛畅行”活动，粤西民众去广州坐飞机可享高铁或机票折扣" data-date="12-11 07:52" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-11 07:52</span>
          <span class="news-item-title">国铁联合白云机场推出“经广飞 · 广湛畅行”活动，粤西民众去广州坐飞机可享高铁或机票折扣</span>
          <span class="news-value-point">💡 IT之家 12 月 11 日消息，据央视新闻报道，中国铁路广州局集团有限公司联合广州白云机场推出了“经广飞 · 广湛畅行”活动，12 月 31 …</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-11/10746629.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="真相来了丨网传“无人机打药坑害百姓”，是谣言！" data-title="网传“无人机打药坑害百姓”，是谣言！" data-date="12-11 07:51" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-11 07:51</span>
          <span class="news-item-title">网传“无人机打药坑害百姓”，是谣言！</span>
          <span class="news-value-point">💡 真相来了丨网传“无人机打药坑害百姓”，是谣言</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/040/220.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 11 日消息，主板制造商铭瑄 (Maxsun) 昨日放出了其旗舰“电竞之心”主板 MS-iCraft Z990 Vertex“珠峰”的预告。这一型号延续了此前的内存超频优化设计，同时拥有不俗的扩展性。可以看到，这款主板配备 2L-ILM 双杠杆处理器固定结构，拥有 2 条 DDR5 内存插槽、4 条 PCIe 插槽（其中 2 个为全长 PCIe Gen5，主 PCIe 插槽配备释放结构），内存插槽右侧设有 M.2 SSD 盘位。该主板的右上方装甲处延续了前代产品的无限镜美学设计，而后置 I/O 面板除 HDMI、DisplayPort、多个 USB-A、Wi-Fi 天线接口、多个 3.5mm 音频插孔、S/PDIF 输出外，还提供了 1 个 10GbE RJ-45、2 个" data-title="铭瑄 MS-iCraft Z990 Vertex 主板亮相：万兆网口，双 USB 80Gbps" data-date="12-11 07:50" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-11 07:50</span>
          <span class="news-item-title">铭瑄 MS-iCraft Z990 Vertex 主板亮相：万兆网口，双 USB 80Gbps</span>
          <span class="news-value-point">💡 IT之家 12 月 11 日消息，主板制造商铭瑄 (Maxsun) 昨日放出了其旗舰“电竞之心”主板 MS-iCraft Z990 Vertex…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-11/10746624.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="还没抵达机场" data-title="火车站内就能值机！还可享高铁票8折优惠！" data-date="12-11 07:32" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-11 07:32</span>
          <span class="news-item-title">火车站内就能值机！还可享高铁票8折优惠！</span>
          <span class="news-value-point">💡 还没抵达机场</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-11/10746617.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="试飞前写下遗书、“升空不久意外就发生了”、为中国战机“打得赢”而拼......歼轰-7、歼-20、歼-35试飞员亮相中国航展分享背后故事" data-title="试飞前写下遗书、“升空不久意外就发生了”......空军试飞员亮相中国航展分享背后故事" data-date="12-11 06:53" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-11 06:53</span>
          <span class="news-item-title">试飞前写下遗书、“升空不久意外就发生了”......空军试飞员亮相中国航展分享背后故事</span>
          <span class="news-value-point">💡 试飞前写下遗书、“升空不久意外就发生了”、为中国战机“打得赢”而拼......歼轰-7、歼-20、歼-35试飞员亮相中国航展分享背后故事</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-11/10746615.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="新华社快讯：当地时间12月10日，联合国旅游组织在阿根廷布宜诺斯艾利斯公布了2026年“最佳旅游乡村”名单。我国申报的浙江径山村、安徽西溪南村、海南博后村、云南芒景村等4个乡村入选。至此，我国“最佳旅游乡村”总数达到23个。" data-title="我国新增4个联合国旅游组织“最佳旅游乡村”" data-date="12-11 06:32" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-11 06:32</span>
          <span class="news-item-title">我国新增4个联合国旅游组织“最佳旅游乡村”</span>
          <span class="news-value-point">💡 新华社快讯：当地时间12月10日，联合国旅游组织在阿根廷布宜诺斯艾利斯公布了2026年“最佳旅游乡村”名单</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/darts/news/12040/13622548/world-darts-championship-phil-taylor-beats-raymond-van-barneveld-to-rivals-reunited-title-as-curtain-raised-on-2027-tournament" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Phil Taylor captained a team of professionals and celebrities to a 5-1 victory over old adversary Raymond van Barneveld in Rivals Reunited at a revamped Alexandra Palace." data-title="Taylor prevails in Rivals Reunited victory over Van Barneveld" data-date="12-11 06:05" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-11 06:05</span>
          <span class="news-item-title">Taylor prevails in Rivals Reunited victory over Van Barneveld</span>
          <span class="news-value-point">💡 Phil Taylor captained a team of professionals and celebrities to a 5-1 v…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/tech/1053988/odyssey-4k-blu-ray-look-is-deliberate-choice" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Christopher Nolan isn&#39;t a stranger to criticism when it comes to the choices made for the disc releases of his films. Even some theatrical decisions have sent the internet into rage: Tenet&#39;s dialogue was criticized for being low in the mix, and I remember missing most of what Tom Hardy said behind Bane&#39;s mask in […]" data-title="The Odyssey 4K Blu-ray is supposed to look that way" data-date="12-11 06:01" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-11 06:01</span>
          <span class="news-item-title">The Odyssey 4K Blu-ray is supposed to look that way</span>
          <span class="news-value-point">💡 Christopher Nolan isn't a stranger to criticism when it comes to the cho…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-11/10746612.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中国地震台网正式测定：12月11日02时01分在西藏阿里地区改则县(北纬34.06度，东经82.60度)发生3.9级地震，震源深度10千米。" data-title="西藏阿里地区改则县发生3.9级地震 震源深度10千米" data-date="12-11 05:55" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-11 05:55</span>
          <span class="news-item-title">西藏阿里地区改则县发生3.9级地震 震源深度10千米</span>
          <span class="news-value-point">💡 中国地震台网正式测定：12月11日02时01分在西藏阿里地区改则县(北纬34.06度，东经82.60度)发生3.9级地震，震源深度10千米</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-11 08:30（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
