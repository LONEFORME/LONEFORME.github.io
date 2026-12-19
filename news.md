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
      <span>2026-12-20 01:13 抓取更新</span>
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
        <span class="channel-count">49</span>
      </button>
      <button class="channel-btn" onclick="filterNewsChannel('shizheng', this)">
        <span>🏛️ 时政与国际</span>
        <span class="channel-count">13</span>
      </button>
      <button class="channel-btn" onclick="filterNewsChannel('keji', this)">
        <span>🤖 AI模型 & 芯片算力</span>
        <span class="channel-count">15</span>
      </button>
      <button class="channel-btn" onclick="filterNewsChannel('zuqiu', this)">
        <span>⚽ 英超与足球风云</span>
        <span class="channel-count">6</span>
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
  <div class="ov-item"><span class="ov-num">49</span><span class="ov-label">今日动态</span></div>
  <div class="ov-item"><span class="ov-num">7</span><span class="ov-label">独立信源</span></div>
  <div class="ov-item"><span class="ov-num">4</span><span class="ov-label">覆盖频道</span></div>
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×14 · 天空体育×9</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.nytimes.com/2026/12/19/us/politics/randy-villegas-central-valley-california.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="兰迪·维列加斯（Randy Villegas）在加州一个长期由共和党人占据的选区竞选国会议员，并以36个百分点的优势获胜。他对于哪些因素发挥了作用有一些看法。" data-title="How Randy Villegas Won in California by Defying the Democrats’ Playbook" data-date="12-19 23:34" data-source="纽约时报">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
        <span class="hero-featured-date">🕒 12-19 23:34</span>
      </div>
      <h2 class="hero-featured-title">兰迪·维列加斯如何通过不按民主党的套路出牌而在加利福尼亚州赢得胜利</h2>
      <div class="hero-featured-title-en">How Randy Villegas Won in California by Defying the Democrats’ Playbook</div>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.tomshardware.com/pc-components/ram/memory-shortage-pushes-brand-new-gaming-pcs-to-ship-with-used-ram-unitcom-pairs-a-single-refurbished-16gb-ddr4-stick-with-ryzen-chip-starting-at-usd1-112" target="_blank" rel="noopener" data-cat="keji" data-summary="Unitcom 推出了 Memory Re 系列游戏电脑，该系列将 AMD Ryzen 7 5700X CPU 与一个翻新的 16GB DDR4-3200 内存模块搭配使用。" data-title="Memory shortage pushes brand-new gaming PCs to ship with used RAM" data-date="12-20 00:20" data-source="Tom's Hardware">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
      </div>
      <p class="hero-sub-title">内存短缺导致全新游戏电脑配备二手内存条</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/football/bournemouth-vs-coventry-city/report/559595" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="坂本达裕的晚期头球攻门为考文垂城队在伯恩茅斯队艰难地以 1-1 战平，而马尔科·罗斯的球队则延续了五场不胜的势头。" data-title="Sakamoto&#39;s late header earns Coventry crucial point at Bournemouth" data-date="12-20 01:00" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">坂本最后一刻的头球为考文垂在伯恩茅斯赢得关键一分</p>
    </a>
    <a class="hero-sub-card" href="https://www.tomshardware.com/raspberry-pi/raspberry-pi-confirms-it-will-close-its-flagship-store-in-cambridge-firm-gives-no-reason-for-dec-31-shutdown-hasnt-ruled-out-future-pop-up-stores" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Raspberry Pi表示，其位于剑桥的旗舰店将在今年年底前关闭。" data-title="Raspberry Pi confirms it will close its flagship store in Cambridge" data-date="12-20 00:50" data-source="Tom's Hardware">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
      </div>
      <p class="hero-sub-title">Raspberry Pi确认将关闭其位于剑桥的旗舰店</p>
    </a>
  </div>
</div>
<div class="news-grid">
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🏛️</span>
      <span class="news-category-title">时政要闻 & 国际动态</span>
      <span class="news-category-count">13 条</span>
    </div>
        <a class="news-item" href="https://www.nytimes.com/2026/12/19/us/politics/randy-villegas-central-valley-california.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="兰迪·维列加斯（Randy Villegas）在加州一个长期由共和党人占据的选区竞选国会议员，并以36个百分点的优势获胜。他对于哪些因素发挥了作用有一些看法。" data-title="How Randy Villegas Won in California by Defying the Democrats’ Playbook" data-date="12-19 23:34" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-19 23:34</span>
          <span class="news-item-title">兰迪·维列加斯如何通过不按民主党的套路出牌而在加利福尼亚州赢得胜利</span>
          <span class="news-item-title-en">How Randy Villegas Won in California by Defying the Democrats’ Playbook</span>
          <span class="news-value-point">💡 兰迪·维列加斯（Randy Villegas）在加州一个长期由共和党人占据的选区竞选国会议员，并以36个百分点的优势获胜</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/19/nyregion/tisch-mamdani-liang-crime.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="局长杰西卡·蒂施（Jessica Tisch）对联邦政府介入两起地铁犯罪案件的支持似乎与佐兰·马姆达尼（Zohran Mamdani）市长的意愿背道而驰，但他有理由支持她。" data-title="As Tisch Steps Up Anti-Crime Rhetoric, Mamdani Gives Tacit Backing" data-date="12-19 23:06" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-19 23:06</span>
          <span class="news-item-title">随着蒂施加强反犯罪言论，马姆达尼给予默许支持</span>
          <span class="news-item-title-en">As Tisch Steps Up Anti-Crime Rhetoric, Mamdani Gives Tacit Backing</span>
          <span class="news-value-point">💡 局长杰西卡·蒂施（Jessica Tisch）对联邦政府介入两起地铁犯罪案件的支持似乎与佐兰·马姆达尼（Zohran Mamdani）市长的意愿…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-19/10751818.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="俄罗斯南部军区19日通报称，伏尔加格勒一处军方医院当天发生火灾，造成7名军人死亡。" data-title="7名军人在俄军方医院火灾中死亡" data-date="12-19 22:35" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-19 22:35</span>
          <span class="news-item-title">7名军人在俄军方医院火灾中死亡</span>
          <span class="news-value-point">💡 俄罗斯南部军区19日通报称，伏尔加格勒一处军方医院当天发生火灾，造成7名军人死亡</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-19/10751808.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月19日电 (记者 孙自法)记者19日从中国科学院近代物理研究所获悉，由该所承担建设的国家重大科技基础设施——加速器驱动嬗变研究装置(CiADS)近日迎来里程碑节点，其超导直线加速器顺利实现4K液氦低温下真空全线贯通，标志着世界上最大规模的强流质子超导直线加速器建成。" data-title="中国建成世界最大规模强流质子超导直线加速器" data-date="12-19 22:21" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-19 22:21</span>
          <span class="news-item-title">中国建成世界最大规模强流质子超导直线加速器</span>
          <span class="news-value-point">💡 中新社北京12月19日电 (记者 孙自法)记者19日从中国科学院近代物理研究所获悉，由该所承担建设的国家重大科技基础设施——加速器驱动嬗变研究装…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-19/10751768.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="新华社北京12月17日电(记者乔继红 孙浩)当地时间12月15日晚，迈阿密多拉尔庄园，在此间出席二十国集团领导人峰会的习近平主席应邀出席美国总统特朗普举行的晚宴，双方实现年内4次会晤。" data-title="战略引领，2026年中美元首互动的重要时刻" data-date="12-19 21:34" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-19 21:34</span>
          <span class="news-item-title">战略引领，2026年中美元首互动的重要时刻</span>
          <span class="news-value-point">💡 新华社北京12月17日电(记者乔继红 孙浩)当地时间12月15日晚，迈阿密多拉尔庄园，在此间出席二十国集团领导人峰会的习近平主席应邀出席美国总统…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-19/10751767.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="12月13日至16日" data-title="时政纪录片丨运筹帷幄谋大势 自信从容显担当——习近平主席赴美国出席二十国集团领导人第二十一次峰会纪实" data-date="12-19 21:32" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-19 21:32</span>
          <span class="news-item-title">时政纪录片丨运筹帷幄谋大势 自信从容显担当——习近平主席赴美国出席二十国集团领导人第二十一次峰会纪实</span>
          <span class="news-value-point">💡 12月13日至16日</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-19/10751774.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网南宁12月19日电(陈秋霞 肖晴 韦丽莉)从基层卫生立法到生态环保监督，今年以来，广西人大通过网络话题宣传，把履职现场变为传播现场，让人大立法、监督工作与公众的距离更近。两项活动累计推出报道397篇(条)，全网阅读量超3.3亿次。" data-title="广西人大网络宣传 “破圈” 立法监督更接地气" data-date="12-19 21:24" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-19 21:24</span>
          <span class="news-item-title">广西人大网络宣传 “破圈” 立法监督更接地气</span>
          <span class="news-value-point">💡 中新网南宁12月19日电(陈秋霞 肖晴 韦丽莉)从基层卫生立法到生态环保监督，今年以来，广西人大通过网络话题宣传，把履职现场变为传播现场，让人大…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-19/10751787.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="东观军情 | 一边喊缺钱 一边扩舰队：日本打的什么算盘？" data-title="一边喊缺钱 一边扩舰队：日本打的什么算盘？" data-date="12-19 20:59" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-19 20:59</span>
          <span class="news-item-title">一边喊缺钱 一边扩舰队：日本打的什么算盘？</span>
          <span class="news-value-point">💡 东观军情 | 一边喊缺钱 一边扩舰队：日本打的什么算盘</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-19/10751785.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="当地时间12月18日下午，日本政府通过内阁决议确定新版“安保三文件”，日本民众自发在首相官邸前举行多场集会。" data-title="大量日本民众举行集会反对通过新版“安保三文件”" data-date="12-19 20:56" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-19 20:56</span>
          <span class="news-item-title">大量日本民众举行集会反对通过新版“安保三文件”</span>
          <span class="news-value-point">💡 当地时间12月18日下午，日本政府通过内阁决议确定新版“安保三文件”，日本民众自发在首相官邸前举行多场集会</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-19/10751779.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="历史上，日本军国主义曾给中国、亚洲乃至世界带来深重灾难，80多年过去了，日本执政当局仍在竭力否认和美化侵略历史，妄图为军国主义招魂，妄图摆脱所谓“战后束缚”。" data-title="日本推动在菲律宾建“神风特攻队”纪念设施 以“和平”之名美化侵略" data-date="12-19 20:55" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-19 20:55</span>
          <span class="news-item-title">日本推动在菲律宾建“神风特攻队”纪念设施 以“和平”之名美化侵略</span>
          <span class="news-value-point">💡 历史上，日本军国主义曾给中国、亚洲乃至世界带来深重灾难，80多年过去了，日本执政当局仍在竭力否认和美化侵略历史，妄图为军国主义招魂，妄图摆脱所谓…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-19/10751763.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="全球媒体聚焦丨西班牙媒体从海外“中国热”看中国软实力提升" data-title="西班牙媒体从海外“中国热”看中国软实力提升" data-date="12-19 20:36" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-19 20:36</span>
          <span class="news-item-title">西班牙媒体从海外“中国热”看中国软实力提升</span>
          <span class="news-value-point">💡 全球媒体聚焦丨西班牙媒体从海外“中国热”看中国软实力提升</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/19/us/politics/justice-department-trump-blanche.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="没有什么比特朗普总统决心击败对其日益增多的宠爱建设项目所面临的法律挑战更能鲜明地体现他的亲力亲为的作风了。" data-title="At the Justice Dept., the Client Is Always Right. The Client Is Still Donald Trump." data-date="12-19 18:01" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-19 18:01</span>
          <span class="news-item-title">在司法部，客户永远是对的。客户仍然是唐纳德·特朗普。</span>
          <span class="news-item-title-en">At the Justice Dept., the Client Is Always Right. The Client Is Still Donald Trump.</span>
          <span class="news-value-point">💡 没有什么比特朗普总统决心击败对其日益增多的宠爱建设项目所面临的法律挑战更能鲜明地体现他的亲力亲为的作风了</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/18/us/politics/vance-populism-economy.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="随着特朗普总统即将卸任，副总统对保守派正统观念的挑战，在其党内引发了一场关于共和党人身份意义的激烈辩论。" data-title="Warning of ‘Revolution,’ Vance Tests Populist Themes With an Eye on 2028" data-date="12-19 01:27" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-19 01:27</span>
          <span class="news-item-title">警告“革命”来临，万斯着眼于2028年大选，试水民粹主义议题</span>
          <span class="news-item-title-en">Warning of ‘Revolution,’ Vance Tests Populist Themes With an Eye on 2028</span>
          <span class="news-value-point">💡 随着特朗普总统即将卸任，副总统对保守派正统观念的挑战，在其党内引发了一场关于共和党人身份意义的激烈辩论</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/ram/memory-shortage-pushes-brand-new-gaming-pcs-to-ship-with-used-ram-unitcom-pairs-a-single-refurbished-16gb-ddr4-stick-with-ryzen-chip-starting-at-usd1-112" target="_blank" rel="noopener" data-cat="keji" data-summary="Unitcom 推出了 Memory Re 系列游戏电脑，该系列将 AMD Ryzen 7 5700X CPU 与一个翻新的 16GB DDR4-3200 内存模块搭配使用。" data-title="Memory shortage pushes brand-new gaming PCs to ship with used RAM" data-date="12-20 00:20" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-20 00:20</span>
          <span class="news-item-title">内存短缺导致全新游戏电脑配备二手内存条</span>
          <span class="news-item-title-en">Memory shortage pushes brand-new gaming PCs to ship with used RAM</span>
          <span class="news-value-point">💡 Unitcom 推出了 Memory Re 系列游戏电脑，该系列将 AMD Ryzen 7 5700X CPU 与一个翻新的 16GB DDR4…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/044/633.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 20 日消息，Epic 今日送出的游戏是《1000xRESIST》，限免截至 12 月 21 日 0:00。领取链接：《1000xRESIST》IT之家附《1000xRESIST》游戏简介：《1000xRESIST》是一款扣人心弦的科幻冒险游戏。故事发生的年代不详；一场由外星入侵引发的疫病，将人类困在了地下。你名为“观察者”（Watcher），始终尽职尽责地侍奉着“全母”（ALLMOTHER）—— 直到某一天，你发现了一个足以颠覆一切的惊人秘密。" data-title="Epic 喜加一：《1000xRESIST》游戏免费领取" data-date="12-20 00:05" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-20 00:05</span>
          <span class="news-item-title">Epic 喜加一：《1000xRESIST》游戏免费领取</span>
          <span class="news-value-point">💡 IT之家 12 月 20 日消息，Epic 今日送出的游戏是《1000xRESIST》，限免截至 12 月 21 日 0:00</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/nvidias-new-rules-force-ai-clouds-to-track-who-really-rents-their-ai-gpus-move-targets-chinese-remote-access-risks-shipment-delays" target="_blank" rel="noopener" data-cat="keji" data-summary="Nvidia 将其硬件未经授权访问的责任转嫁给云服务提供商。" data-title="Nvidia’s new rules force AI clouds to track who really rents their AI GPUs" data-date="12-19 23:50" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-19 23:50</span>
          <span class="news-item-title">英伟达的新规迫使人工智能云跟踪谁才是其人工智能GPU的真正租用者</span>
          <span class="news-item-title-en">Nvidia’s new rules force AI clouds to track who really rents their AI GPUs</span>
          <span class="news-value-point">💡 Nvidia 将其硬件未经授权访问的责任转嫁给云服务提供商</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/044/632.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="12 月 19 日消息，万万没想到，程序员还没来得及转行学汽修，AI 已经先学会了。爽玩 GPT-6.3 Astra 的过程中，有海外网友把一段汽车异响录音扔给了它。仅凭汽车发出的异响，GPT-6.3 Astra 就判断出故障源于外侧等速万向节磨损。完事儿 GPT-6.3 Astra 还手搓了一个交互式 3D 模型，把零件怎么坏的、为什么会发出这种声音，都给演示了一遍。这位网友一共拿 6 个汽车故障案例考了考 Astra，结果 5 个一次答对，唯一没答对的那个，正确答案也出现在了第二候选项里。笑死，硅谷的 AI 人才争夺战，怎么还打到汽修城去了？？？随着越来越多网友加入测试，玩法就像线面繁殖一样发展得逐渐离谱起来。还有网友让 GPT-6.3 Astra 手搓了一个去马赛克工具，尝试还原肉眼已" data-title="OpenAI GPT-6.3 Astra 学会汽修了，听声就能修" data-date="12-19 23:40" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-19 23:40</span>
          <span class="news-item-title">OpenAI GPT-6.3 Astra 学会汽修了，听声就能修</span>
          <span class="news-value-point">💡 12 月 19 日消息，万万没想到，程序员还没来得及转行学汽修，AI 已经先学会了</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/semiconductors/teslas-r-and-d-terafab-chip-fab-cost-jumps-167-percent-to-usd8-billion-in-under-eight-months-massive-2-million-square-foot-fab-is-larger-than-americas-largest-chip-research-complex" target="_blank" rel="noopener" data-cat="keji" data-summary="据报道，特斯拉的半导体研发设施将比奥尔巴尼纳米技术研发园区更大，预计耗资80亿美元。" data-title="Tesla’s R&amp;D Terafab chip fab cost jumps 167% to $8 billion in under eight months" data-date="12-19 23:20" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-19 23:20</span>
          <span class="news-item-title">特斯拉的研发Terafab芯片制造厂的成本在不到八个月的时间里飙升了167%，达到80亿美元</span>
          <span class="news-item-title-en">Tesla’s R&D Terafab chip fab cost jumps 167% to $8 billion in under eight months</span>
          <span class="news-value-point">💡 据报道，特斯拉的半导体研发设施将比奥尔巴尼纳米技术研发园区更大，预计耗资80亿美元</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/044/628.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 19 日消息，神舟电脑京东自营店新上架了一款搭载英特尔酷睿 i7-13650HX 处理器 + RTX 5070Ti 显卡的战神 T10 游戏本，定价为 10999 元。京东神舟（HASEE）战神 T10 16 英寸游戏本笔记本电脑 (i7-13650HX RTX 5070Ti 16G 1TB 180HZ)10999 元直达链接英特尔酷睿 i7-13650HX 处理器采用 intel 7 制程，为 14 核心 20 线程设计（6 个性能核 + 8 个能效核），最大睿频频率 4.9GHz，配备 24MB L3 高速缓存，性能释放约 120W。该机配备 NVIDIA GeForce RTX 5070Ti Laptop 12GB 独立显卡，拥有 140W 性能释放，GPU AI" data-title="神舟战神 T10 游戏本新增 i7-13650HX + RTX 5070Ti 配置：16GB 内存 +1TB SSD，首发 10999 元" data-date="12-19 23:19" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-19 23:19</span>
          <span class="news-item-title">神舟战神 T10 游戏本新增 i7-13650HX + RTX 5070Ti 配置：16GB 内存 +1TB SSD，首发 10999 元</span>
          <span class="news-value-point">💡 IT之家 12 月 19 日消息，神舟电脑京东自营店新上架了一款搭载英特尔酷睿 i7-13650HX 处理器 + RTX 5070Ti 显卡的战…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/podcast/1059120/ai-backlash-2026-anthropic-openai-jensen-huang-nvidia-year-end-review" target="_blank" rel="noopener" data-cat="keji" data-summary="今天，The Verge高级人工智能记者Hayden Field将再次与我们一起进行年终人工智能回顾，我们将深入探讨大家对人工智能的疑问，以及我们如何报道人工智能。我们有很多内容要谈。今年，人工智能从聊天机器人发展到智能体，模型也经历了冲击。" data-title="The year AI got better, and the backlash got worse" data-date="12-19 23:00" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-19 23:00</span>
          <span class="news-item-title">人工智能进步的一年，反弹也更加剧烈的一年</span>
          <span class="news-item-title-en">The year AI got better, and the backlash got worse</span>
          <span class="news-value-point">💡 今天，The Verge高级人工智能记者Hayden Field将再次与我们一起进行年终人工智能回顾，我们将深入探讨大家对人工智能的疑问，以及我…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/pc-cases/gaming-pc-stuffed-inside-an-outdoor-air-conditioning-unit-runs-30c-cooler-on-the-rtx-3080-gpu-intel-core-i9-14900k-cpu-temps-drop-to-20c" target="_blank" rel="noopener" data-cat="keji" data-summary="TrashBench将一台旧空调室外机的内部掏空，然后在里面装入了一颗英特尔酷睿i9-14900K处理器和一块RTX 3080显卡。" data-title="Gaming PC stuffed inside an outdoor air conditioning unit runs 30C cooler on the RTX 3080 GPU" data-date="12-19 22:50" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-19 22:50</span>
          <span class="news-item-title">将游戏电脑塞进室外空调机中，RTX 3080 GPU 的运行温度降低了 30 摄氏度</span>
          <span class="news-item-title-en">Gaming PC stuffed inside an outdoor air conditioning unit runs 30C cooler on the RTX 3080 GPU</span>
          <span class="news-value-point">💡 TrashBench将一台旧空调室外机的内部掏空，然后在里面装入了一颗英特尔酷睿i9-14900K处理器和一块RTX 3080显卡</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-19/10751800.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="2026年12月19日，中共中央政治局委员、外交部长王毅在上海出席世界人工智能合作组织理事会全体会议时表示，作为东道国，中国政府将为合作组织开展工作提供全力支持。" data-title="王毅发布中方支持世界人工智能合作组织发展务实举措" data-date="12-19 21:34" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-19 21:34</span>
          <span class="news-item-title">王毅发布中方支持世界人工智能合作组织发展务实举措</span>
          <span class="news-value-point">💡 2026年12月19日，中共中央政治局委员、外交部长王毅在上海出席世界人工智能合作组织理事会全体会议时表示，作为东道国，中国政府将为合作组织开展…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-19/10751798.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="2026年12月19日，中共中央政治局委员、外交部长王毅在上海出席世界人工智能合作组织理事会全体会议时表示，世界人工智能合作组织今天正式投入实体化运行。各成员国要同心聚力、接续耕耘，为了我们共同的事业而不懈努力。中方提出以下几点建议：" data-title="王毅宣布世界人工智能合作组织正式投入实体化运行" data-date="12-19 21:33" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-19 21:33</span>
          <span class="news-item-title">王毅宣布世界人工智能合作组织正式投入实体化运行</span>
          <span class="news-value-point">💡 2026年12月19日，中共中央政治局委员、外交部长王毅在上海出席世界人工智能合作组织理事会全体会议时表示，世界人工智能合作组织今天正式投入实体…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-19/10751791.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="中新网肇庆12月19日电 (记者 蔡敏婕)广东省肇庆市启动中小学人工智能教育全覆盖项目，计划2027年起，该市中小学全面开设人工智能通识课，构建“小学感知体验、初中理解应用、高中设计创造”的梯度培养体系，用两到三年时间推进中小学人工智能教育全覆盖。" data-title="破解县域资源短板 广东肇庆铺开中小学AI教育" data-date="12-19 21:17" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-19 21:17</span>
          <span class="news-item-title">破解县域资源短板 广东肇庆铺开中小学AI教育</span>
          <span class="news-value-point">💡 中新网肇庆12月19日电 (记者 蔡敏婕)广东省肇庆市启动中小学人工智能教育全覆盖项目，计划2027年起，该市中小学全面开设人工智能通识课，构建…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/ai-artificial-intelligence/1059712/openai-chatgpt-skydive-windows-voice-control" target="_blank" rel="noopener" data-cat="keji" data-summary="OpenAI本周早些时候刚刚推出了适用于macOS电脑的Skydive语音控制模式，但OpenAI今天宣布，该模式现已在适用于Windows的ChatGPT桌面应用程序上推出。该公司还将向更实惠的ChatGPT订阅用户开放Skydive的访问权限。" data-title="ChatGPT’s Skydive voice control is now on Windows" data-date="12-19 07:04" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-19 07:04</span>
          <span class="news-item-title">ChatGPT 的 Skydive 语音控制现已登陆 Windows</span>
          <span class="news-item-title-en">ChatGPT’s Skydive voice control is now on Windows</span>
          <span class="news-value-point">💡 OpenAI本周早些时候刚刚推出了适用于macOS电脑的Skydive语音控制模式，但OpenAI今天宣布，该模式现已在适用于Windows的C…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/policy/1059671/ftc-doj-reverse-acquihires-antitrust" target="_blank" rel="noopener" data-cat="keji" data-summary="一家公司从另一家公司收购人才和技术的交易已成为科技巨头吞并初创企业的常见做法，在人工智能时代尤其如此。现在，联邦贸易委员会（FTC）和司法部（DOJ）发布了一项政策。" data-title="FTC and DOJ say that reverse acquihires need to go through antitrust review" data-date="12-19 06:37" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-19 06:37</span>
          <span class="news-item-title">美国联邦贸易委员会（FTC）和司法部（DOJ）表示，反向收购需要经过反垄断审查</span>
          <span class="news-item-title-en">FTC and DOJ say that reverse acquihires need to go through antitrust review</span>
          <span class="news-value-point">💡 一家公司从另一家公司收购人才和技术的交易已成为科技巨头吞并初创企业的常见做法，在人工智能时代尤其如此</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/18/eff-calls-on-google-to-let-everyone-turn-off-ai-in-search-launches-an-ai-removing-extension/" target="_blank" rel="noopener" data-cat="keji" data-summary="该数字权利组织还推出了一款免费的浏览器扩展程序，可从Google和Bing中删除由人工智能生成的摘要。" data-title="EFF calls on Google to let everyone turn off AI in Search, launches an AI" data-date="12-19 06:19" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-19 06:19</span>
          <span class="news-item-title">EFF呼吁Google允许所有人关闭搜索中的AI功能，并推出AI</span>
          <span class="news-item-title-en">EFF calls on Google to let everyone turn off AI in Search, launches an AI</span>
          <span class="news-value-point">💡 该数字权利组织还推出了一款免费的浏览器扩展程序，可从Google和Bing中删除由人工智能生成的摘要</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/18/anthropic-wants-to-pace-ai-development-wall-street-is-betting-on-acceleration/" target="_blank" rel="noopener" data-cat="keji" data-summary="华尔街预计Anthropic的收入将达到万亿美元，即使这家人工智能公司、安全研究人员和立法者正在推动对日益强大的人工智能模型的发展速度实施限制。" data-title="Anthropic wants to pace AI development. Wall Street is betting on acceleration." data-date="12-19 04:48" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-19 04:48</span>
          <span class="news-item-title">Anthropic 希望放缓人工智能的发展步伐。华尔街则押注于加速发展。</span>
          <span class="news-item-title-en">Anthropic wants to pace AI development. Wall Street is betting on acceleration.</span>
          <span class="news-value-point">💡 华尔街预计Anthropic的收入将达到万亿美元，即使这家人工智能公司、安全研究人员和立法者正在推动对日益强大的人工智能模型的发展速度实施限制</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">6 条</span>
    </div>
        <a class="news-item" href="https://www.skysports.com/football/bournemouth-vs-coventry-city/report/559595" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="坂本达裕的晚期头球攻门为考文垂城队在伯恩茅斯队艰难地以 1-1 战平，而马尔科·罗斯的球队则延续了五场不胜的势头。" data-title="Sakamoto&#39;s late header earns Coventry crucial point at Bournemouth" data-date="12-20 01:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-20 01:00</span>
          <span class="news-item-title">坂本最后一刻的头球为考文垂在伯恩茅斯赢得关键一分</span>
          <span class="news-item-title-en">Sakamoto's late header earns Coventry crucial point at Bournemouth</span>
          <span class="news-value-point">💡 坂本达裕的晚期头球攻门为考文垂城队在伯恩茅斯队艰难地以 1-1 战平，而马尔科·罗斯的球队则延续了五场不胜的势头</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/liverpool-vs-tottenham-hotspur/live/559600" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Liverpool vs Tottenham: Szoboszlai at RB, Fernandes starts LIVE!" data-title="Liverpool vs Tottenham: Szoboszlai at RB, Fernandes starts LIVE!" data-date="12-19 23:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-19 23:30</span>
          <span class="news-item-title">利物浦对阵托特纳姆热刺：索博斯洛伊出任右后卫，费尔南德斯首发，正在直播！</span>
          <span class="news-item-title-en">Liverpool vs Tottenham: Szoboszlai at RB, Fernandes starts LIVE!</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/bournemouth-vs-coventry-city/live/559595" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Sakamoto&#39;s late header earns Coventry a point at Bournemouth LIVE!" data-title="Sakamoto&#39;s late header earns Coventry a point at Bournemouth LIVE!" data-date="12-19 22:48" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-19 22:48</span>
          <span class="news-item-title">坂本最后一刻的头球为考文垂在伯恩茅斯客场扳平比分！</span>
          <span class="news-item-title-en">Sakamoto's late header earns Coventry a point at Bournemouth LIVE!</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/brentford-vs-newcastle-united/report/559596" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="哈维·巴恩斯的梅开二度帮助纽卡斯尔以 4-1 的比分逆转击败了布伦特福德。布伦特福德在凯莱赫被红牌罚下前以 1-0 领先，随后以 10 人应战。" data-title="Barnes hits double as Newcastle run riot at 10-man Brentford after Kelleher red" data-date="12-19 22:20" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-19 22:20</span>
          <span class="news-item-title">凯莱赫被罚下后，纽卡斯尔在10人布伦特福德队面前大开杀戒，巴恩斯梅开二度</span>
          <span class="news-item-title-en">Barnes hits double as Newcastle run riot at 10-man Brentford after Kelleher red</span>
          <span class="news-value-point">💡 哈维·巴恩斯的梅开二度帮助纽卡斯尔以 4-1 的比分逆转击败了布伦特福德</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/manchester-city-vs-hull-city/live/559601" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Donnarumma howler but Man City hang on against Hull LIVE!" data-title="Donnarumma howler but Man City hang on against Hull LIVE!" data-date="12-19 21:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-19 21:00</span>
          <span class="news-item-title">多纳鲁马大失误，但曼城在对阵赫尔城的比赛中顽强守住领先！</span>
          <span class="news-item-title-en">Donnarumma howler but Man City hang on against Hull LIVE!</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/leeds-united-vs-fulham/live/559599" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Leeds up to fourth after late goals to beat Fulham LIVE!" data-title="Leeds up to fourth after late goals to beat Fulham LIVE!" data-date="12-19 21:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-19 21:00</span>
          <span class="news-item-title">利兹联队在补时阶段进球击败富勒姆队，升至第四名！</span>
          <span class="news-item-title-en">Leeds up to fourth after late goals to beat Fulham LIVE!</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.tomshardware.com/raspberry-pi/raspberry-pi-confirms-it-will-close-its-flagship-store-in-cambridge-firm-gives-no-reason-for-dec-31-shutdown-hasnt-ruled-out-future-pop-up-stores" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Raspberry Pi表示，其位于剑桥的旗舰店将在今年年底前关闭。" data-title="Raspberry Pi confirms it will close its flagship store in Cambridge" data-date="12-20 00:50" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-20 00:50</span>
          <span class="news-item-title">Raspberry Pi确认将关闭其位于剑桥的旗舰店</span>
          <span class="news-item-title-en">Raspberry Pi confirms it will close its flagship store in Cambridge</span>
          <span class="news-value-point">💡 Raspberry Pi表示，其位于剑桥的旗舰店将在今年年底前关闭</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/19/nyregion/at-mangiones-federal-sentencing-two-families-destroyed-by-a-killing.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="在法庭听证会上，遇害的医疗保健高管布莱恩·汤普森的几位家人首次公开谈论他们的丧亲之痛。" data-title="At Luigi Mangione’s Federal Sentencing, Two Families ‘Destroyed’ by a Killing" data-date="12-20 00:46" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-20 00:46</span>
          <span class="news-item-title">在Luigi Mangione的联邦判决中，两个家庭因一起谋杀案而被“摧毁”</span>
          <span class="news-item-title-en">At Luigi Mangione’s Federal Sentencing, Two Families ‘Destroyed’ by a Killing</span>
          <span class="news-value-point">💡 在法庭听证会上，遇害的医疗保健高管布莱恩·汤普森的几位家人首次公开谈论他们的丧亲之痛</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/racing/news/12040/13625754/ascot-gavin-sheehan-shines-as-wade-out-causes-long-walk-hurdle-upset" target="_blank" rel="noopener" data-cat="zonghe" data-summary="加文·希恩（Gavin Sheehan）带领Wade Out在阿斯科特赛马场（Ascot）的豪登长途障碍赛（Howden Long Walk Hurdle）中夺冠，赢得了喝彩。" data-title="Sheehan shines as Wade Out causes Long Walk upset" data-date="12-20 00:30" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-20 00:30</span>
          <span class="news-item-title">Wade Out爆冷击败Long Walk，Sheehan表现出色</span>
          <span class="news-item-title-en">Sheehan shines as Wade Out causes Long Walk upset</span>
          <span class="news-value-point">💡 加文·希恩（Gavin Sheehan）带领Wade Out在阿斯科特赛马场（Ascot）的豪登长途障碍赛（Howden Long Walk H…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/watch/video/13625736/south-africa-vs-england-first-test-day-three-highlights" target="_blank" rel="noopener" data-cat="zonghe" data-summary="南非与英格兰首场板球对抗赛第三天的精彩瞬间。" data-title="Highlights: England take control as Root and Ackerman hit centuries" data-date="12-20 00:08" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-20 00:08</span>
          <span class="news-item-title">精彩回顾：鲁特和阿克曼双双百位数得分，英格兰队掌控局面</span>
          <span class="news-item-title-en">Highlights: England take control as Root and Ackerman hit centuries</span>
          <span class="news-value-point">💡 南非与英格兰首场板球对抗赛第三天的精彩瞬间</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/monitors/gaming-monitors/asus-rog-strix-xg259qwpg-ace-25-inch-oled-esports-gaming-monitor-review" target="_blank" rel="noopener" data-cat="zonghe" data-summary="华硕 ROG Strix XG259QWPG Ace 是一款电竞比赛显示器，采用 25 英寸串联 WOLED FHD 面板，刷新率达 540 Hz。凭借特殊的色彩模式和独特的功能组合，它已准备好迎接并服务于技术最娴熟、最狂热的游戏玩家。" data-title="Asus ROG Strix XG259QWPG Ace 25-inch OLED eSports gaming monitor review: FHD at 540 Hz" data-date="12-20 00:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-20 00:00</span>
          <span class="news-item-title">华硕 ROG Strix XG259QWPG Ace 25 英寸 OLED 电竞游戏显示器评测：FHD 分辨率，540Hz 刷新率</span>
          <span class="news-item-title-en">Asus ROG Strix XG259QWPG Ace 25-inch OLED eSports gaming monitor review: FHD at 540 Hz</span>
          <span class="news-value-point">💡 华硕 ROG Strix XG259QWPG Ace 是一款电竞比赛显示器，采用 25 英寸串联 WOLED FHD 面板，刷新率达 540 H…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/044/631.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 19 日消息，据科乐美数码娱乐 12 月 17 日公告，旗下日本在线商城“科乐美 Style”于 12 月 16 日遭第三方未授权访问，最多约 224 万条注册信息存在外泄可能。IT之家从公告获悉，可能涉及的注册信息涵盖 2003 年 7 月 24 日至 2026 年 12 月 16 日的客户记录，包括姓名、出生日期、电话号码、地址、电子邮箱、购买记录（商品 ID、金额、日期）及登录 ID，密码不在外泄范围；注册件数最多约 224 万件。同期配送信息涉及姓名、电话号码、地址，最多约 600 万件。官方说明，600 万件为配送单等交易累计处理件数，与注册信息涉及对象可能重合。公告另称，部分 PC 游戏及追加下载内容（DLC）数字兑换码（含已售出）可能外泄。官方确认，信用卡信" data-title="科乐美 Style 商城遭未授权访问：最多约 224 万条注册信息或外泄，可追溯至 2003 年" data-date="12-19 23:33" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-19 23:33</span>
          <span class="news-item-title">科乐美 Style 商城遭未授权访问：最多约 224 万条注册信息或外泄，可追溯至 2003 年</span>
          <span class="news-value-point">💡 IT之家 12 月 19 日消息，据科乐美数码娱乐 12 月 17 日公告，旗下日本在线商城“科乐美 Style”于 12 月 16 日遭第三方…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/044/630.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 19 日消息，《白银之城》官方今日发布致歉信，就游戏上线后的体验问题向玩家道歉，并公布补偿方案与多项优化计划。相关补偿已于 18:00 通过游戏内邮件发放。此次发放的补偿包括【助手简历集 ·5 星】与【无心谜题集 ·5 星】各一份，领取条件为完成“焚尽灰姑娘”第一幕“旧识与新交”第二节“档案”并解锁【破幕】功能。官方同时披露，“限时剧目”与“限时独白”在特定情况下下一轮限定保底计数会分别变为 90 次与 70 次的问题已修复，修复后按公示规则恢复，不涉及原有保底继承规则调整。针对该问题额外补偿“审视弹”“解谜弹”“演绎弹”各 10 个。官方借此机会补充说明 5 星角色与动机的破幕机制（IT之家注：即游戏内的抽卡系统）。“限时剧目”当期限定 5 星角色基础概率 0.4%，综" data-title="《白银之城》就公测问题致歉并发放补偿：送自选五星与抽卡资源，华为鸿蒙适配与云游戏开发中" data-date="12-19 23:31" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-19 23:31</span>
          <span class="news-item-title">《白银之城》就公测问题致歉并发放补偿：送自选五星与抽卡资源，华为鸿蒙适配与云游戏开发中</span>
          <span class="news-value-point">💡 IT之家 12 月 19 日消息，《白银之城》官方今日发布致歉信，就游戏上线后的体验问题向玩家道歉，并公布补偿方案与多项优化计划</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/cricket/news/12040/13625700/englands-joe-root-scores-superb-century-vs-south-africa-in-first-test-before-marques-ackerman-slams-87-ball-ton" target="_blank" rel="noopener" data-cat="zonghe" data-summary="在对阵南非的首场系列赛第三天，尽管马库斯·阿克曼（Marques Ackerman）狂砍87球百垒，但英格兰队仍将优势牢牢握在手中。乔·鲁特（Joe Root）在短暂的伤病惊魂之前，打出了精彩而令人动容的第42个百垒。" data-title="Root scores sublime century as England on top despite Ackerman fireworks" data-date="12-19 23:30" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-19 23:30</span>
          <span class="news-item-title">尽管阿克曼表现出色，但英格兰仍占据上风，鲁特打出精彩的百球</span>
          <span class="news-item-title-en">Root scores sublime century as England on top despite Ackerman fireworks</span>
          <span class="news-value-point">💡 在对阵南非的首场系列赛第三天，尽管马库斯·阿克曼（Marques Ackerman）狂砍87球百垒，但英格兰队仍将优势牢牢握在手中</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/044/629.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 19 日消息，特斯拉 CEO 马斯克今日发文称，二手特斯拉的价格正在快速上涨。其猜测，搭载 AI4 系统的 Model S 或 X 最终会超过其新车时的原价，因为它们已不再生产。一辆状况良好的原版特斯拉 Roadster 价格高于其新车价格。今年 5 月，特斯拉确认将在 2026 年第二季度结束 Model S 与 Model X 生产，这 2 款自 2012 年以来的旗舰车型正式退场。上市十余载后，这两款初代旗舰轿车与 SUV 平台正式走到了生命周期的终点。全新 Model S 与 Model X 已停止生产，定制订单也在 4 月初悄然关停。Model S 于 2012 年推出，凭借迅猛的加速性能、整车 OTA 升级以及豪华的内饰，重新定义了电动汽车。2015 年面世的" data-title="马斯克：二手特斯拉价格正上涨，已停产的 Model S/X 未来或比新车还贵" data-date="12-19 23:19" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-19 23:19</span>
          <span class="news-item-title">马斯克：二手特斯拉价格正上涨，已停产的 Model S/X 未来或比新车还贵</span>
          <span class="news-value-point">💡 IT之家 12 月 19 日消息，特斯拉 CEO 马斯克今日发文称，二手特斯拉的价格正在快速上涨</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/044/627.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 19 日消息，NEXON 于 12 月 18 日发布了《洛奇英雄传：反抗命运》公测预告片，宣布游戏将于 2027 年 1 月 7 日 11:00 开启公测，持续至 1 月 14 日 16:59，面向 PC 和 PS5 玩家开放，并支持跨平台联机。此次公开的预告片以游戏战斗场面为主，再次展示了即将开启的测试安排。此前，NEXON 已在 12 月 11 日举行的 The Game Awards 2026 颁奖典礼上公开该作预告片，并在片尾宣布后续将举行测试。IT之家注：《洛奇英雄传：反抗命运》是 NEXON 基于《洛奇英雄传》开发的全新动作角色扮演游戏，背景设定在一个受凯尔特神话启发的中世纪黑暗奇幻世界。在游戏中，玩家可以从战斗风格各异的英雄角色中选择一名进行冒险，既可以独自" data-title="NEXON《洛奇英雄传：反抗命运》预告片发布：2027 年 1 月 7 日开启公测" data-date="12-19 23:10" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-19 23:10</span>
          <span class="news-item-title">NEXON《洛奇英雄传：反抗命运》预告片发布：2027 年 1 月 7 日开启公测</span>
          <span class="news-value-point">💡 IT之家 12 月 19 日消息，NEXON 于 12 月 18 日发布了《洛奇英雄传：反抗命运》公测预告片，宣布游戏将于 2027 年 1 月…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/044/618.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 19 日消息，中国科学院近代物理研究所今日宣布，近日，国家重大科技基础设施加速器驱动嬗变研究装置（CiADS）建设迎来里程碑节点，超导直线加速器顺利实现全线真空贯通。IT之家获悉，本次全线真空贯通，标志着世界上最大规模的强流质子超导直线加速器建成，加速器所有超导加速单元、束流管道、配套泵组与测量设备完成精准对接，整体达到超高真空低温运行指标，是我国在大型超导加速器研制领域自主创新的又一标志性成果。延伸阅读加速器驱动嬗变研究装置（CiADS）采用“超导直线加速器＋高功率散裂靶＋次临界反应堆”的技术路线。其原理是用加速器产生的高能质子束轰击铅铋散裂靶，产生外源中子，驱动次临界反应堆运行，把长寿命高放核素“嬗变”为短寿命或低放核素，可将核废料的放射性危害期从数十万年缩短至数百年" data-title="我国建成世界最大规模强流质子超导直线加速器，CiADS 超导直线加速器全线真空贯通" data-date="12-19 23:01" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-19 23:01</span>
          <span class="news-item-title">我国建成世界最大规模强流质子超导直线加速器，CiADS 超导直线加速器全线真空贯通</span>
          <span class="news-value-point">💡 IT之家 12 月 19 日消息，中国科学院近代物理研究所今日宣布，近日，国家重大科技基础设施加速器驱动嬗变研究装置（CiADS）建设迎来里程碑…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/gadgets/1056926/best-gifts-for-kids-2026" target="_blank" rel="noopener" data-cat="zonghe" data-summary="为朋友或亲人挑选一份好礼物可能并不容易，但为孩子们挑选礼物可能更难。玩具和游戏的潮流变化太快，而且要考虑的年龄段和玩法多种多样，因此要找到能让孩子们喜欢的节日礼物并不容易。" data-title="The Verge’s 2026 holiday gift guide for kids" data-date="12-19 23:00" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-19 23:00</span>
          <span class="news-item-title">The Verge 2026年儿童节日礼物指南</span>
          <span class="news-item-title-en">The Verge’s 2026 holiday gift guide for kids</span>
          <span class="news-value-point">💡 为朋友或亲人挑选一份好礼物可能并不容易，但为孩子们挑选礼物可能更难</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-19/10751821.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="今天，我们为什么需要社区景点？|文旅观察" data-title="今天，我们为什么需要社区景点？" data-date="12-19 22:54" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-19 22:54</span>
          <span class="news-item-title">今天，我们为什么需要社区景点？</span>
          <span class="news-value-point">💡 今天，我们为什么需要社区景点</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/19/nyregion/jacky-liang-obituary.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="梁介凯离开了一个以萝卜闻名的村庄，在委内瑞拉和布鲁克林找到了餐馆工作。他被殴打致死一事引发了一场抗议运动。" data-title="An Immigrant Chef, Liang “Jacky” Jiecai Became a Symbol After a Brutal Death" data-date="12-19 22:48" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-19 22:48</span>
          <span class="news-item-title">移民厨师梁杰才（“Jacky”）在惨遭杀害后成为一个象征</span>
          <span class="news-item-title-en">An Immigrant Chef, Liang “Jacky” Jiecai Became a Symbol After a Brutal Death</span>
          <span class="news-value-point">💡 梁介凯离开了一个以萝卜闻名的村庄，在委内瑞拉和布鲁克林找到了餐馆工作</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-19/10751820.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="12月16日至18日，2026年全国网络执法规范化“大比武”活动暨网络执法技能竞赛决赛在四川成都举行。" data-title="2026年全国网络执法规范化“大比武”活动暨网络执法技能竞赛决赛在四川成都举行" data-date="12-19 22:48" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-19 22:48</span>
          <span class="news-item-title">2026年全国网络执法规范化“大比武”活动暨网络执法技能竞赛决赛在四川成都举行</span>
          <span class="news-value-point">💡 12月16日至18日，2026年全国网络执法规范化“大比武”活动暨网络执法技能竞赛决赛在四川成都举行</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-20 01:13（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
