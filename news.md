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
      <span>2026-12-28 02:09 抓取更新</span>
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
        <span class="channel-count">54</span>
      </button>
      <button class="channel-btn" onclick="filterNewsChannel('shizheng', this)">
        <span>🏛️ 时政与国际</span>
        <span class="channel-count">14</span>
      </button>
      <button class="channel-btn" onclick="filterNewsChannel('keji', this)">
        <span>🤖 AI模型 & 芯片算力</span>
        <span class="channel-count">11</span>
      </button>
      <button class="channel-btn" onclick="filterNewsChannel('zuqiu', this)">
        <span>⚽ 英超与足球风云</span>
        <span class="channel-count">14</span>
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
  <div class="ov-item"><span class="ov-num">54</span><span class="ov-label">今日动态</span></div>
  <div class="ov-item"><span class="ov-num">8</span><span class="ov-label">独立信源</span></div>
  <div class="ov-item"><span class="ov-num">4</span><span class="ov-label">覆盖频道</span></div>
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×15 · 天空体育×9</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.nytimes.com/2026/12/27/world/europe/serbia-russia-explosives-factory.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="周日的选举很可能将开启塞尔维亚的新政治秩序。关于莫斯科轰炸塞尔维亚一家工厂的指控将成为其面临的首批挑战之一。" data-title="Will Serbia’s New Government Take On Russia?" data-date="12-28 00:54" data-source="纽约时报">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
        <span class="hero-featured-date">🕒 12-28 00:54</span>
      </div>
      <h2 class="hero-featured-title">塞尔维亚新政府会与俄罗斯对抗吗？</h2>
      <div class="hero-featured-title-en">Will Serbia’s New Government Take On Russia?</div>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/japans-word-of-the-year-is-slang-for-someone-who-lost-their-job-because-of-ai-gyurareru-recognized-by-countrys-largest-dictionary-we-hope-no-readers-get-gyurarerud-in-2027" target="_blank" rel="noopener" data-cat="keji" data-summary="Japan’s word of the year 2026 is &#39;gyurareru,&#39; internet slang that describes a person who has been made redundant by AI." data-title="Japan’s word of the year is slang for someone who lost their job because of AI" data-date="12-28 00:05" data-source="Tom's Hardware">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
      </div>
      <p class="hero-sub-title">Japan’s word of the year is slang for someone who lost their job because of AI</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/football/crystal-palace-vs-arsenal/live/559606" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Dowman starts for Arsenal against Crystal Palace LIVE!" data-title="Dowman starts for Arsenal against Crystal Palace LIVE!" data-date="12-28 01:15" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">Dowman starts for Arsenal against Crystal Palace LIVE!</p>
    </a>
    <a class="hero-sub-card" href="https://www.tomshardware.com/software/applications/open-source-web-app-turns-pdfs-and-epubs-into-3d-books-you-can-leaf-through-in-a-browser-bookworm-supports-annotations-bookmarks-and-encrypted-multi-device-sync" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Bookworm, an open-source browser-based app, turns PDFs, EPUBs, and more into 3D books with rich lighting and animations. It supports annotations, multi-device syncing, and works offline without an account. Users can also self-host Bookworm, though the official web-based version stores data in the browser, not in a server." data-title="Open-source web app turns PDFs and EPUBs into 3D books you can leaf through in a browser" data-date="12-28 01:58" data-source="Tom's Hardware">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
      </div>
      <p class="hero-sub-title">Open-source web app turns PDFs and EPUBs into 3D books you can leaf through in a browser</p>
    </a>
  </div>
</div>
<div class="news-grid">
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🏛️</span>
      <span class="news-category-title">时政要闻 & 国际动态</span>
      <span class="news-category-count">14 条</span>
    </div>
        <a class="news-item" href="https://www.nytimes.com/2026/12/27/world/europe/serbia-russia-explosives-factory.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="周日的选举很可能将开启塞尔维亚的新政治秩序。关于莫斯科轰炸塞尔维亚一家工厂的指控将成为其面临的首批挑战之一。" data-title="Will Serbia’s New Government Take On Russia?" data-date="12-28 00:54" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-28 00:54</span>
          <span class="news-item-title">塞尔维亚新政府会与俄罗斯对抗吗？</span>
          <span class="news-item-title-en">Will Serbia’s New Government Take On Russia?</span>
          <span class="news-value-point">💡 周日的选举很可能将开启塞尔维亚的新政治秩序</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-27/10755705.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月27日电 据《以色列时报》26日报道，以色列军方26日在黎巴嫩首都贝鲁特以南发动空袭，打死了黎巴嫩真主党武装总参谋长比拉尔·阿布·伊萨。该媒体报道指出，这是本月早些时候以色列新任总理艾森科特领导的政府上台以来“一项重大的军事行动“。" data-title="以军宣布：打死黎巴嫩真主党武装总参谋长阿布·伊萨" data-date="12-27 21:58" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-27 21:58</span>
          <span class="news-item-title">以军宣布：打死黎巴嫩真主党武装总参谋长阿布·伊萨</span>
          <span class="news-value-point">💡 中新网12月27日电 据《以色列时报》26日报道，以色列军方26日在黎巴嫩首都贝鲁特以南发动空袭，打死了黎巴嫩真主党武装总参谋长比拉尔·阿布·伊…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-27/10755689.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网广西贺州12月27日电 (记者 阮煜琳)12月26日至27日，2026年生态文明论坛在广西壮族自治区贺州市举行。本次论坛以“锚定‘十五五’发展目标 精准科学依法推进美丽中国建设”为主题，旨在交流研讨生态文明建设理论成果和实践经验，凝聚美丽中国建设合力。" data-title="2026年生态文明论坛在广西贺州举行" data-date="12-27 20:59" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-27 20:59</span>
          <span class="news-item-title">2026年生态文明论坛在广西贺州举行</span>
          <span class="news-value-point">💡 中新网广西贺州12月27日电 (记者 阮煜琳)12月26日至27日，2026年生态文明论坛在广西壮族自治区贺州市举行</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-27/10755668.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="12月24日至25日，中共中央政治局召开民主生活会强调，持之以恒推进全面从严治党，以实际行动迎接党的二十一大胜利召开。中共中央总书记习近平主持会议并发表重要讲话。" data-title="修好“心学”强党性、注重增强战略思维……习近平总书记这样要求" data-date="12-27 20:39" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-27 20:39</span>
          <span class="news-item-title">修好“心学”强党性、注重增强战略思维……习近平总书记这样要求</span>
          <span class="news-value-point">💡 12月24日至25日，中共中央政治局召开民主生活会强调，持之以恒推进全面从严治党，以实际行动迎接党的二十一大胜利召开</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-27/10755664.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月27日电 据中央纪委国家监委网站消息，江西省委原常委任珠峰涉嫌严重违纪违法，目前正接受中央纪委国家监委纪律审查和监察调查。" data-title="江西省委原常委任珠峰接受审查调查" data-date="12-27 20:03" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-27 20:03</span>
          <span class="news-item-title">江西省委原常委任珠峰接受审查调查</span>
          <span class="news-value-point">💡 中新网12月27日电 据中央纪委国家监委网站消息，江西省委原常委任珠峰涉嫌严重违纪违法，目前正接受中央纪委国家监委纪律审查和监察调查</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-27/10755620.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社加德满都12月27日电(崔楠 郑怡雯)尼泊尔警方27日证实，一架直升机当天上午在该国中部多拉卡县坠毁，机上4人全部遇难。" data-title="尼泊尔一直升机坠毁 机上4人全部遇难" data-date="12-27 19:02" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-27 19:02</span>
          <span class="news-item-title">尼泊尔一直升机坠毁 机上4人全部遇难</span>
          <span class="news-value-point">💡 中新社加德满都12月27日电(崔楠 郑怡雯)尼泊尔警方27日证实，一架直升机当天上午在该国中部多拉卡县坠毁，机上4人全部遇难</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-27/10755628.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京12月27日电 12月26日，第三届首都安全治理论坛在北京召开。会上，中国人民公安大学与社会科学文献出版社联合发布了《平安中国蓝皮书：平安北京建设发展报告(2026)》。" data-title="第三届首都安全治理论坛在北京召开" data-date="12-27 18:34" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-27 18:34</span>
          <span class="news-item-title">第三届首都安全治理论坛在北京召开</span>
          <span class="news-value-point">💡 中新网北京12月27日电 12月26日，第三届首都安全治理论坛在北京召开</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/27/world/europe/ukraine-russia-war-world.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="乌克兰派遣特种部队、无人机部队和技术，在从非洲到中东的多个战线上对俄罗斯发起攻势。" data-title="How Ukraine Is Fighting Russia Around the World" data-date="12-27 18:01" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-27 18:01</span>
          <span class="news-item-title">乌克兰如何在世界各地与俄罗斯抗争</span>
          <span class="news-item-title-en">How Ukraine Is Fighting Russia Around the World</span>
          <span class="news-value-point">💡 乌克兰派遣特种部队、无人机部队和技术，在从非洲到中东的多个战线上对俄罗斯发起攻势</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-27/10755607.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="新华社北京12月27日电 中央军委日前印发《关于表彰全军装备保障先进单位和先进个人的通报》，对10个先进单位、20名先进个人予以表彰。" data-title="中央军委表彰全军装备保障先进单位和先进个人" data-date="12-27 17:14" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-27 17:14</span>
          <span class="news-item-title">中央军委表彰全军装备保障先进单位和先进个人</span>
          <span class="news-value-point">💡 新华社北京12月27日电 中央军委日前印发《关于表彰全军装备保障先进单位和先进个人的通报》，对10个先进单位、20名先进个人予以表彰</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-27/10755587.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月27日电 题：(中国共产党的KPI)习近平：“病树”该拔就拔、该伐就伐" data-title="习言道｜习近平：“病树”该拔就拔、该伐就伐" data-date="12-27 17:08" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-27 17:08</span>
          <span class="news-item-title">习言道｜习近平：“病树”该拔就拔、该伐就伐</span>
          <span class="news-value-point">💡 中新网12月27日电 题：(中国共产党的KPI)习近平：“病树”该拔就拔、该伐就伐</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-27/10755586.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="一颗卫星点亮少年梦想，一封回信照亮少年追“星”之路。2016年，北京市八一学校的同学们观看了自己研制的中国首颗中学生科普卫星被送上太空，也把习近平总书记“保持对知识的渴望，保持对探索的兴趣”的嘱托落实在行动中。十年过去，当年那颗卫星已离轨，但少年的追“星”之旅从未停止。星光所向，是建设科技强国的梦想，更是青少年在民族复兴新征程上挺膺担当的使命。" data-title="少年志｜追“星”少年" data-date="12-27 17:06" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-27 17:06</span>
          <span class="news-item-title">少年志｜追“星”少年</span>
          <span class="news-value-point">💡 一颗卫星点亮少年梦想，一封回信照亮少年追“星”之路</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-27/10755585.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="一段跨越四十余载的情谊，映照中美两国人民相知相亲的双向奔赴；一句“一马当先”的期许，唤起法国学生学好中文、走进中国的热切期望；一场围绕古老文明的对话，鼓舞埃及青年继续投身文明互鉴、民心相通的美好事业……" data-title="习近平主席促进中外人民友好事业谱新篇" data-date="12-27 16:37" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-27 16:37</span>
          <span class="news-item-title">习近平主席促进中外人民友好事业谱新篇</span>
          <span class="news-value-point">💡 一段跨越四十余载的情谊，映照中美两国人民相知相亲的双向奔赴</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-27/10755534.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月27日电 哈瓦那消息：古巴国家主席迪亚斯-卡内尔当地时间26日表示，古巴十分清楚当前面临的挑战及潜在侵略威胁，并一直在为此做准备。古巴不会投降，也不会措手不及。" data-title="古巴国家主席称十分清楚潜在侵略威胁 古巴不会投降" data-date="12-27 13:57" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-27 13:57</span>
          <span class="news-item-title">古巴国家主席称十分清楚潜在侵略威胁 古巴不会投降</span>
          <span class="news-value-point">💡 中新社北京12月27日电 哈瓦那消息：古巴国家主席迪亚斯-卡内尔当地时间26日表示，古巴十分清楚当前面临的挑战及潜在侵略威胁，并一直在为此做准备</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cmree7e004lqo/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="shizheng" data-summary="芬兰国防部长表示，会严肃看待这宗“涉嫌侵犯领土的事件”，并已展开调查。" data-title="芬兰指俄罗斯一周两度侵犯领空，境内击落疑似巡航导弹" data-date="12-27 10:33" data-source="BBC">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-27 10:33</span>
          <span class="news-item-title">芬兰指俄罗斯一周两度侵犯领空，境内击落疑似巡航导弹</span>
          <span class="news-value-point">💡 芬兰国防部长表示，会严肃看待这宗“涉嫌侵犯领土的事件”，并已展开调查</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">11 条</span>
    </div>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/japans-word-of-the-year-is-slang-for-someone-who-lost-their-job-because-of-ai-gyurareru-recognized-by-countrys-largest-dictionary-we-hope-no-readers-get-gyurarerud-in-2027" target="_blank" rel="noopener" data-cat="keji" data-summary="Japan’s word of the year 2026 is &#39;gyurareru,&#39; internet slang that describes a person who has been made redundant by AI." data-title="Japan’s word of the year is slang for someone who lost their job because of AI" data-date="12-28 00:05" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-28 00:05</span>
          <span class="news-item-title">Japan’s word of the year is slang for someone who lost their job because of AI</span>
          <span class="news-value-point">💡 Japan’s word of the year 2026 is 'gyurareru,' internet slang that descri…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/video-games/playstation/ps5-homebrew-unlocks-displayport-output-on-the-front-usb-c-port-native-payload-lets-users-add-custom-adapters-beyond-vr-headsets" target="_blank" rel="noopener" data-cat="keji" data-summary="The PS5 only allows certain devices to negotiate DisplayPort communication on the front USB-C port; this homebrew lets users add devices to that list." data-title="PS5 homebrew unlocks DisplayPort output on the front USB" data-date="12-27 23:40" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-27 23:40</span>
          <span class="news-item-title">PS5 homebrew unlocks DisplayPort output on the front USB</span>
          <span class="news-value-point">💡 The PS5 only allows certain devices to negotiate DisplayPort communicati…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/048/262.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 27 日消息，现代密码学是互联网安全的底层支撑，覆盖私人通信、金融系统、软件更新、云基础设施等核心场景。密码分析领域的最新研究进展显示，在 AI 或量子计算机辅助的攻击下，部分广泛部署的加密方案安全性已不如预期，其中 AI 加速密码分析带来的破解风险正快速上升。近期相关技术进展推动美国国家安全局、网络安全和基础设施安全局、国家网络总监办公室于 12 月 2 日发布联合公告，呼吁加速向后量子加密迁移。谷歌联合另外 7 家 AI 实验室与互联网企业共同发布承诺，全力支持这一关键转型。经过与安全防御方充分研讨、并与美国政府相关部门沟通后，谷歌对现有《生成式 AI 禁用政策》进行更新，延续此前对网络攻击、化学 / 生物 / 放射 / 核（CBRN）滥用风险的限制规则，进一步明确禁" data-title="谷歌为 Gemini 新增密码分析防护：禁止利用模型破解广泛使用的加密体系" data-date="12-27 23:05" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-27 23:05</span>
          <span class="news-item-title">谷歌为 Gemini 新增密码分析防护：禁止利用模型破解广泛使用的加密体系</span>
          <span class="news-value-point">💡 IT之家 12 月 27 日消息，现代密码学是互联网安全的底层支撑，覆盖私人通信、金融系统、软件更新、云基础设施等核心场景</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/048/260.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 27 日消息，继 6 天前提出伯奇和斯温纳顿-戴尔猜想（BSD 猜想）弱形式的证明后，OpenAI 已于当地时间 12 月 25 日在其官方 GitHub 数学仓库中推送了新的预印本论文与配套文件，宣称证明了强 BSD 猜想（包含首项非零系数公式）以及更广泛的数域上阿贝尔簇的 BSD 猜想。根据仓库更新日志，OpenAI 于 12 月 25 日上传了多篇数学手稿，其中包括阿贝尔簇版本论文《The Birch and Swinnerton-Dyer conjecture for abelian varieties over number fields》，以及同期上传的《Synthetic arithmetic cohomology》（I–IV）和《Artin holomor" data-title="再攻数论核心难题：OpenAI 宣称证明强 BSD 猜想，距发布弱形式证明仅隔 6 天" data-date="12-27 22:42" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-27 22:42</span>
          <span class="news-item-title">再攻数论核心难题：OpenAI 宣称证明强 BSD 猜想，距发布弱形式证明仅隔 6 天</span>
          <span class="news-value-point">💡 IT之家 12 月 27 日消息，继 6 天前提出伯奇和斯温纳顿-戴尔猜想（BSD 猜想）弱形式的证明后，OpenAI 已于当地时间 12 月 …</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-27/10755638.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="中新网12月27日电 近日，韩国出版行业一项调查再次引发外界对人工智能企业大规模采购图书、“吸血“实体书用于模型训练的关注。据韩媒报道，在有消息称一家韩国公司曾向美国人工智能企业Anthropic运送约166吨图书后，韩国出版协会于11月6日至15日紧急开展调查，并于12月23日公布结果。" data-title="美国AI企业“吸血”实体书引争议：为训练模型大量购书、扫描后丢弃" data-date="12-27 19:04" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-27 19:04</span>
          <span class="news-item-title">美国AI企业“吸血”实体书引争议：为训练模型大量购书、扫描后丢弃</span>
          <span class="news-value-point">💡 中新网12月27日电 近日，韩国出版行业一项调查再次引发外界对人工智能企业大规模采购图书、“吸血“实体书用于模型训练的关注</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/27/us/sam-altman-prepper-house-artificial-intelligence.html" target="_blank" rel="noopener" data-cat="keji" data-summary="OpenAI首席执行官此前曾警告称，如果不加管制，人工智能可能会威胁到人类。他的公司表示，关于他建造房屋的猜测纯属臆测。" data-title="Sam Altman Is Adding Prepper Amenities to His House. Should We Be Worried?" data-date="12-27 18:01" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-27 18:01</span>
          <span class="news-item-title">萨姆·阿尔特曼正在为他的房子添置末日生存主义者的设施。我们应该担心吗？</span>
          <span class="news-item-title-en">Sam Altman Is Adding Prepper Amenities to His House. Should We Be Worried?</span>
          <span class="news-value-point">💡 OpenAI首席执行官此前曾警告称，如果不加管制，人工智能可能会威胁到人类</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/519794.html" target="_blank" rel="noopener" data-cat="keji" data-summary="AI正式进入许愿创作时代" data-title="模幻2026，鹈鹕只用一年从四肢乱飞到拍上公路大片了" data-date="12-27 12:35" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-27 12:35</span>
          <span class="news-item-title">模幻2026，鹈鹕只用一年从四肢乱飞到拍上公路大片了</span>
          <span class="news-value-point">💡 AI正式进入许愿创作时代</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/519778.html" target="_blank" rel="noopener" data-cat="keji" data-summary="神经网络只是通向AGI的“脚手架”吗？" data-title="237行纯代码干翻神经网络！OpenAI翁家翌颠覆AI圈“常识”" data-date="12-27 12:32" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-27 12:32</span>
          <span class="news-item-title">237行纯代码干翻神经网络！OpenAI翁家翌颠覆AI圈“常识”</span>
          <span class="news-value-point">💡 神经网络只是通向AGI的“脚手架”吗</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/519770.html" target="_blank" rel="noopener" data-cat="keji" data-summary="终极目标是亲手下架Claude Code" data-title="暴论！Claude Code之父：多Agent没涌现，RAG不如纯文本，好框架都在狂删Harness" data-date="12-27 10:20" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-27 10:20</span>
          <span class="news-item-title">暴论！Claude Code之父：多Agent没涌现，RAG不如纯文本，好框架都在狂删Harness</span>
          <span class="news-value-point">💡 终极目标是亲手下架Claude Code</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/519757.html" target="_blank" rel="noopener" data-cat="keji" data-summary="张量的欧几里得几何" data-title="原来OpenAI找到了数学猜想的万能钥匙！" data-date="12-27 10:15" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-27 10:15</span>
          <span class="news-item-title">原来OpenAI找到了数学猜想的万能钥匙！</span>
          <span class="news-value-point">💡 张量的欧几里得几何</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/26/study-finds-ai-chatbots-abandon-safe-medical-advice-when-users-push-back/" target="_blank" rel="noopener" data-cat="keji" data-summary="一项新研究表明，虽然人工智能聊天机器人最初能够提供可靠的医疗建议，但面对用户的抵触情绪，它们往往会放弃这些建议。" data-title="Study finds AI chatbots abandon safe medical advice when users push back" data-date="12-27 02:25" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-27 02:25</span>
          <span class="news-item-title">研究发现，当用户提出异议时，人工智能聊天机器人会放弃提供安全的医疗建议</span>
          <span class="news-item-title-en">Study finds AI chatbots abandon safe medical advice when users push back</span>
          <span class="news-value-point">💡 一项新研究表明，虽然人工智能聊天机器人最初能够提供可靠的医疗建议，但面对用户的抵触情绪，它们往往会放弃这些建议</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">14 条</span>
    </div>
        <a class="news-item" href="https://www.skysports.com/football/crystal-palace-vs-arsenal/live/559606" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Dowman starts for Arsenal against Crystal Palace LIVE!" data-title="Dowman starts for Arsenal against Crystal Palace LIVE!" data-date="12-28 01:15" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-28 01:15</span>
          <span class="news-item-title">Dowman starts for Arsenal against Crystal Palace LIVE!</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13627898/xabi-alonso-special-joao-pedro-among-worlds-best-strikers-but-felt-knock-on-knee-before-substitution" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Chelsea manager Xabi Alonso labelled Joao Pedro one of the world&#39;s best strikers as he marked his first start after two months out with a hat-trick in their 3-1 win at Coventry - but issued a word of caution over a potential knock." data-title="Alonso says Joao Pedro among world&#39;s best strikers and gives injury update" data-date="12-28 01:13" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-28 01:13</span>
          <span class="news-item-title">Alonso says Joao Pedro among world's best strikers and gives injury update</span>
          <span class="news-value-point">💡 Chelsea manager Xabi Alonso labelled Joao Pedro one of the world's best …</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13627898/xabi-alonso-special-joao-pedro-among-worlds-best-strikers-but-felt-knock-on-knee-before-substitution" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Chelsea manager Xabi Alonso labelled Joao Pedro one of the world&#39;s best strikers as he marked his first start after two months out with a hat-trick in their 3-1 win at Coventry - but issued a word of caution over a potential knock." data-title="Alonso says Joao Pedro among world&#39;s best strikers and gives injury update" data-date="12-28 01:13" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-28 01:13</span>
          <span class="news-item-title">Alonso says Joao Pedro among world's best strikers and gives injury update</span>
          <span class="news-value-point">💡 Chelsea manager Xabi Alonso labelled Joao Pedro one of the world's best …</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/coventry-city-vs-chelsea/report/559605" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Joao Pedro scored a hat-trick to guide Chelsea to a 3-1 win over Coventry City at the CBS Arena." data-title="Joao Pedro hat-trick guides Chelsea to win at Coventry" data-date="12-28 00:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-28 00:00</span>
          <span class="news-item-title">Joao Pedro hat-trick guides Chelsea to win at Coventry</span>
          <span class="news-value-point">💡 Joao Pedro scored a hat-trick to guide Chelsea to a 3-1 win over Coventr…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/048/258.htm" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="IT之家 12 月 27 日消息，九号 N5 系列今晚发布，定位城市品质通勤踏板电摩，此前已在意大利米兰国际摩托车展亮相。IT之家从官方介绍获悉，N5 系列搭载 CRS 复合刚性车架，配备 31 芯前减震、五级预载可调后减震，以及双通道阀式 ABS、TCS 牵引力控制系统。动力方面，N5 125 远征版搭载 12 寸高性能电机，峰值功率 5.3kW，最高车速 80km/h，配备 74V 50Ah 大容量锂电池，工况续航 119 公里。同时拥有 31L 座桶、645mm 长坐垫及大平踏设计，结合 RideyFUN™PRO 智驾系统，为城市用户带来兼顾操控、舒适与智能化的品质出行体验。此外还有 N5 90 版本，搭载 72V 24Ah 碳晶电池，10 寸定制电机，额定功率 2.2kW，峰值功率" data-title="九号 N5 系列踏板电摩发布：最高车速 80km/h、续航 119 公里" data-date="12-27 22:24" data-source="IT之家">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-27 22:24</span>
          <span class="news-item-title">九号 N5 系列踏板电摩发布：最高车速 80km/h、续航 119 公里</span>
          <span class="news-value-point">💡 IT之家 12 月 27 日消息，九号 N5 系列今晚发布，定位城市品质通勤踏板电摩，此前已在意大利米兰国际摩托车展亮相</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13627751/gianluigi-donnarumma-man-city-goalkeeper-could-be-taken-out-of-team-for-a-break-after-newcastle-error-says-enzo-maresca" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼城主帅恩佐·马雷斯卡表示，他将考虑让门将吉安路易吉·多纳鲁马离队，“让他休息一下”。" data-title="Donnarumma might &#39;need a rest&#39; after latest error, admits Maresca" data-date="12-27 15:05" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-27 15:05</span>
          <span class="news-item-title">马雷斯卡承认，多纳鲁马在最近的失误后可能“需要休息”</span>
          <span class="news-item-title-en">Donnarumma might 'need a rest' after latest error, admits Maresca</span>
          <span class="news-value-point">💡 曼城主帅恩佐·马雷斯卡表示，他将考虑让门将吉安路易吉·多纳鲁马离队，“让他休息一下”</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13627721/hull-1-1-liverpool-joe-gomez-and-andoni-iraola-frustrated-at-injury-incident-that-cost-reds-win" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="利物浦主帅安多尼·伊拉奥拉表示，在乔·戈麦斯被迫离场、赫尔城随后打入有争议的扳平球的事件中，裁判达伦·英格兰“连续犯了很多错误”。" data-title="&#39;A lot of mistakes in a row&#39; - Iraola on costly ref call in Liverpool draw" data-date="12-27 15:05" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-27 15:05</span>
          <span class="news-item-title">“连续犯了很多错误”——伊拉奥拉谈到利物浦平局中代价高昂的裁判判罚</span>
          <span class="news-item-title-en">'A lot of mistakes in a row' - Iraola on costly ref call in Liverpool draw</span>
          <span class="news-value-point">💡 利物浦主帅安多尼·伊拉奥拉表示，在乔·戈麦斯被迫离场、赫尔城随后打入有争议的扳平球的事件中，裁判达伦·英格兰“连续犯了很多错误”</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/articles/cv366e94dpn1o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼城主帅恩佐·马雷斯卡承认，在对阵纽卡斯尔联队时再次出现失误后，门将吉安路易吉·多纳鲁马可能需要休息。" data-title="Another &#39;huge mistake&#39; - even Maresca says Donnarumma may need rest" data-date="12-27 07:41" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-27 07:41</span>
          <span class="news-item-title">又一个“大错”——就连马雷斯卡也说多纳鲁马可能需要休息</span>
          <span class="news-item-title-en">Another 'huge mistake' - even Maresca says Donnarumma may need rest</span>
          <span class="news-value-point">💡 曼城主帅恩佐·马雷斯卡承认，在对阵纽卡斯尔联队时再次出现失误后，门将吉安路易吉·多纳鲁马可能需要休息</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/videos/cke89lll3pqzo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Jeremy Doku&#39;s brilliant curling effort cancels out another Gianluigi Donnarumma howler, as Manchester City defeat Newcastle United 2-1 to win back-to-back games in the Premier League for the first time since October." data-title="Doku spares Donnarumma&#39;s blushes as Man City beat Newcastle" data-date="12-27 06:37" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-27 06:37</span>
          <span class="news-item-title">Doku spares Donnarumma's blushes as Man City beat Newcastle</span>
          <span class="news-value-point">💡 Jeremy Doku's brilliant curling effort cancels out another Gianluigi Don…</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cmzxxd5jvzkxo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="纽卡斯尔联队和曼城队球员在英超联赛比赛后的评分。" data-title="Cool Haaland, hapless Donnarumma - Newcastle v Man City player ratings" data-date="12-27 06:00" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-27 06:00</span>
          <span class="news-item-title">出色的哈兰德，倒霉的多纳鲁马——纽卡斯尔联队对曼城球员评分</span>
          <span class="news-item-title-en">Cool Haaland, hapless Donnarumma - Newcastle v Man City player ratings</span>
          <span class="news-value-point">💡 纽卡斯尔联队和曼城队球员在英超联赛比赛后的评分</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cxj00r620qvjo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="安多尼·伊拉奥拉表示，在赫尔城对阵利物浦的比赛中，裁判达伦·英格兰在赫尔城扳平比分前“连续犯了很多错误”。" data-title="Referee made &#39;lot of mistakes in a row&#39; - Liverpool angry at Hull goal" data-date="12-27 05:16" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-27 05:16</span>
          <span class="news-item-title">裁判“连续犯了很多错误”——利物浦对赫尔城进球感到不满</span>
          <span class="news-item-title-en">Referee made 'lot of mistakes in a row' - Liverpool angry at Hull goal</span>
          <span class="news-value-point">💡 安多尼·伊拉奥拉表示，在赫尔城对阵利物浦的比赛中，裁判达伦·英格兰在赫尔城扳平比分前“连续犯了很多错误”</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cm7886yxy2qpo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="英超联赛中，赫尔城与利物浦以 1-1 战平，赛后球员评分如下。" data-title="Ngumoha shines but Isak poor - player ratings for Hull v Liverpool" data-date="12-27 03:34" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-27 03:34</span>
          <span class="news-item-title">恩贡戈闪耀，伊萨克表现不佳——赫尔城对阵利物浦的球员评分</span>
          <span class="news-item-title-en">Ngumoha shines but Isak poor - player ratings for Hull v Liverpool</span>
          <span class="news-value-point">💡 英超联赛中，赫尔城与利物浦以 1-1 战平，赛后球员评分如下</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cw8rrj268mdpo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="埃弗顿在主场输给桑德兰，终场哨响时迎来了嘘声，球队的不胜纪录也延长至七场。大卫·莫耶斯能否扭转乾坤？" data-title="Rooney says Moyes criticism is unfair, but can he survive latest slump?" data-date="12-27 03:22" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-27 03:22</span>
          <span class="news-item-title">鲁尼表示，对莫耶斯的批评不公平，但他能否挺过最近的低谷？</span>
          <span class="news-item-title-en">Rooney says Moyes criticism is unfair, but can he survive latest slump?</span>
          <span class="news-value-point">💡 埃弗顿在主场输给桑德兰，终场哨响时迎来了嘘声，球队的不胜纪录也延长至七场</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c6800v9kz447o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼联主教练毛里西奥·波切蒂诺（Mauricio Pochettino）叮嘱球队不要听信转会传闻，并表示如果球员担心自己的未来，他的“办公室24小时全天候开放”。" data-title="Pochettino wants Man Utd players to ignore transfer rumours" data-date="12-27 02:55" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-27 02:55</span>
          <span class="news-item-title">波切蒂诺希望曼联球员无视转会传闻</span>
          <span class="news-item-title-en">Pochettino wants Man Utd players to ignore transfer rumours</span>
          <span class="news-value-point">💡 曼联主教练毛里西奥·波切蒂诺（Mauricio Pochettino）叮嘱球队不要听信转会传闻，并表示如果球员担心自己的未来，他的“办公室24小…</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.tomshardware.com/software/applications/open-source-web-app-turns-pdfs-and-epubs-into-3d-books-you-can-leaf-through-in-a-browser-bookworm-supports-annotations-bookmarks-and-encrypted-multi-device-sync" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Bookworm, an open-source browser-based app, turns PDFs, EPUBs, and more into 3D books with rich lighting and animations. It supports annotations, multi-device syncing, and works offline without an account. Users can also self-host Bookworm, though the official web-based version stores data in the browser, not in a server." data-title="Open-source web app turns PDFs and EPUBs into 3D books you can leaf through in a browser" data-date="12-28 01:58" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-28 01:58</span>
          <span class="news-item-title">Open-source web app turns PDFs and EPUBs into 3D books you can leaf through in a browser</span>
          <span class="news-value-point">💡 Bookworm, an open-source browser-based app, turns PDFs, EPUBs, and more …</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/27/us/politics/air-force-iran-war-china.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="The study, commissioned by the Air Force itself, identified failures that plagued the first weeks of the conflict and warned that if not fixed would leave the U.S. vulnerable in any war with China." data-title="Secret Report Found Air Force Was Unprepared for Iran War" data-date="12-28 01:48" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-28 01:48</span>
          <span class="news-item-title">Secret Report Found Air Force Was Unprepared for Iran War</span>
          <span class="news-value-point">💡 The study, commissioned by the Air Force itself, identified failures tha…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/cyber-security/luxury-yachts-face-a-surge-in-cyber-attacks-including-hacked-cctv-used-for-blackmail-navigation-and-onboard-system-hacks-can-prove-dangerous" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Luxury yachts are increasingly targeted by cyber attackers, say reports." data-title="Luxury yachts face a surge in cyber attacks, including hacked CCTV used for blackmail — navigation and onboard system hacks can prove dangerous" data-date="12-28 01:10" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-28 01:10</span>
          <span class="news-item-title">Luxury yachts face a surge in cyber attacks, including hacked CCTV used for blackmail — navigation and onboard system hacks can prove dangerous</span>
          <span class="news-value-point">💡 Luxury yachts are increasingly targeted by cyber attackers, say reports.</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/27/asia-pacific-ends-2026-on-high-cyber-alert/" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Asia ends 2026 on high cyber alert as a suspected AI-assisted attack hits China’s payment sector and a string of data breaches puts millions of people’s personal information at risk across the region." data-title="Asia-Pacific ends 2026 on high cyber alert" data-date="12-28 01:00" data-source="TechCrunch">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-28 01:00</span>
          <span class="news-item-title">Asia-Pacific ends 2026 on high cyber alert</span>
          <span class="news-value-point">💡 Asia ends 2026 on high cyber alert as a suspected AI-assisted attack hit…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/golf/live-blog/12040/13627890/tgl-golf-2027-latest-scores-reports-highlights-updates-and-news-as-tiger-woods-rory-mcilroy-feature-in-indoor-team-golf-league" target="_blank" rel="noopener" data-cat="zonghe" data-summary="McIlroy kicks off new TGL season with Woods to come LIVE!" data-title="McIlroy kicks off new TGL season with Woods to come LIVE!" data-date="12-28 00:28" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-28 00:28</span>
          <span class="news-item-title">McIlroy kicks off new TGL season with Woods to come LIVE!</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/cyber-security/popular-torrent-site-eztv-hijacked-with-windows-malware-498-of-500-tested-listings-affected-some-antivirus-tools-fail-to-flag-it" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Torrent site EZTV has been compromised, with magnet and .torrent links swapped for malicious .zip files carrying a Windows executable. TorrentFreak found 498 of 500 listings affected, including &#39;Game of Thrones&#39; torrents dating back to 2016." data-title="Popular torrent site EZTV hijacked with Windows malware" data-date="12-28 00:21" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-28 00:21</span>
          <span class="news-item-title">Popular torrent site EZTV hijacked with Windows malware</span>
          <span class="news-value-point">💡 Torrent site EZTV has been compromised, with magnet and .torrent links s…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-28/10755712.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="喀麦隆总理府当地时间27日发布通报说，26日晚，该国首都雅温得一座体育场在一场演唱会开始前发生踩踏事件，造成21人死亡、31人受伤。" data-title="喀麦隆首都发生踩踏事件致21死31伤" data-date="12-28 00:12" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-28 00:12</span>
          <span class="news-item-title">喀麦隆首都发生踩踏事件致21死31伤</span>
          <span class="news-value-point">💡 喀麦隆总理府当地时间27日发布通报说，26日晚，该国首都雅温得一座体育场在一场演唱会开始前发生踩踏事件，造成21人死亡、31人受伤</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-28/10755711.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中国地震台网正式测定：12月27日23时54分在四川攀枝花市盐边县(北纬27.07度，东经101.36度)发生3.1级地震，震源深度9千米。" data-title="四川攀枝花市盐边县发生3.1级地震 震源深度9千米" data-date="12-28 00:10" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-28 00:10</span>
          <span class="news-item-title">四川攀枝花市盐边县发生3.1级地震 震源深度9千米</span>
          <span class="news-value-point">💡 中国地震台网正式测定：12月27日23时54分在四川攀枝花市盐边县(北纬27.07度，东经101.36度)发生3.1级地震，震源深度9千米</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/27/us/nancy-guthrie-kidnapped.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="在第一次采访中，安妮·格思里和丈夫谈到了他们对缺乏答案的沮丧，以及对网络暴民对他们的攻击的恐惧。" data-title="‘No End in Sight.’ Nancy Guthrie’s Family Grieves Under a Withering Spotlight." data-date="12-28 00:09" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-28 00:09</span>
          <span class="news-item-title">“看不到尽头。” 南希·格思里的家人在无情的聚光灯下悲痛不已。</span>
          <span class="news-item-title-en">‘No End in Sight.’ Nancy Guthrie’s Family Grieves Under a Withering Spotlight.</span>
          <span class="news-value-point">💡 在第一次采访中，安妮·格思里和丈夫谈到了他们对缺乏答案的沮丧，以及对网络暴民对他们的攻击的恐惧</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/048/266.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 28 日消息，Epic 今日送出的游戏是《纪念碑谷 3》，一旦领取永久入库，限时 24 小时。下一款免费游戏将于 12 月 29 日公布。领取链接：《纪念碑谷 3》IT之家附《纪念碑谷 3》游戏简介：在这款屡获殊荣的《纪念碑谷》系列游戏的最新作品中扬帆起航，开启冒险之旅。踏上激动人心的新旅程，进入一个迷人的解谜世界。引导年轻的学徒诺尔，穿梭于不断变化的建筑和不断上涨的潮汐之间，努力恢复逐渐消逝的光明。打破常规视角，解开谜题扭转重力。转换视角。重塑古老建筑。每个谜题都是对逻辑、直觉和想象力的全新挑战。探索改变世界从宁静的寺庙到摇摇欲坠的废墟，探索充满色彩、神秘和意义的迷人环境。扬帆起航，穿越涨潮航行于变幻莫测的海洋。你的船友是解开尘封已久的秘密和隐藏道路的关键。游戏核心特色" data-title="Epic 喜加一：《纪念碑谷 3》游戏免费领取" data-date="12-28 00:05" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-28 00:05</span>
          <span class="news-item-title">Epic 喜加一：《纪念碑谷 3》游戏免费领取</span>
          <span class="news-value-point">💡 IT之家 12 月 28 日消息，Epic 今日送出的游戏是《纪念碑谷 3》，一旦领取永久入库，限时 24 小时</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/monitors/gaming-monitors/acer-nitro-xz340ckr-34-inch-wuhd-dual-mode-gaming-monitor-review" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Acer’s 34-inch Ultra-wide Nitro XZ340CKR is a 5120 x 2160 pixel VA panel that runs at 180 Hz. It can also do 360 Hz at 2560 x 1080 with HDR10, Adaptive-Sync, and wide gamut color. It delivers premium game performance for a surprisingly low price." data-title="Acer Nitro XZ340CKR 34-inch WUHD dual-mode gaming monitor review: Extra-fine pixel density with speedy performance" data-date="12-28 00:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-28 00:00</span>
          <span class="news-item-title">Acer Nitro XZ340CKR 34-inch WUHD dual-mode gaming monitor review: Extra-fine pixel density with speedy performance</span>
          <span class="news-value-point">💡 Acer’s 34-inch Ultra-wide Nitro XZ340CKR is a 5120 x 2160 pixel VA panel…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/racing/news/12040/13627881/love-me-tender-impresses-mullins-with-future-champions-success" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Love Me Tender maintained his unbeaten record over obstacles with a comprehensive victory in the Paddy Power Future Champions Novice Hurdle at Leopardstown." data-title="Love Me Tender impresses Mullins with Future Champions success" data-date="12-27 23:59" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-27 23:59</span>
          <span class="news-item-title">Love Me Tender impresses Mullins with Future Champions success</span>
          <span class="news-value-point">💡 Love Me Tender maintained his unbeaten record over obstacles with a comp…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/racing/news/12040/13627878/marine-nationale-back-in-business-at-leopardstown" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Marine Nationale made a brilliant return to action in the Paddy’s Rewards Club Chase at Leopardstown." data-title="Marine Nationale back in business at Leopardstown" data-date="12-27 23:49" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-27 23:49</span>
          <span class="news-item-title">Marine Nationale back in business at Leopardstown</span>
          <span class="news-value-point">💡 Marine Nationale made a brilliant return to action in the Paddy’s Reward…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/27/world/middleeast/eisenkot-netanyahu-protests-israel.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Gadi Eisenkot became Israel’s new leader two weeks ago, vowing to usher in stability after years of war. His rival, now in the opposition, says he will fight at every turn." data-title="Netanyahu-Led Unrest Poses Early Test for Israel’s New Government" data-date="12-27 23:36" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-27 23:36</span>
          <span class="news-item-title">Netanyahu-Led Unrest Poses Early Test for Israel’s New Government</span>
          <span class="news-value-point">💡 Gadi Eisenkot became Israel’s new leader two weeks ago, vowing to usher …</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-27/10755708.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="楼道堆物在不少小区是屡禁不止的老问题，有人图方便随手堆放，有人觉得习以为常。" data-title="楼道堆物屡禁不止 该如何治理？" data-date="12-27 23:31" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-27 23:31</span>
          <span class="news-item-title">楼道堆物屡禁不止 该如何治理？</span>
          <span class="news-value-point">💡 楼道堆物在不少小区是屡禁不止的老问题，有人图方便随手堆放，有人觉得习以为常</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-28 02:09（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
