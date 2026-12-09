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
      <span>2026-12-10 06:40 抓取更新</span>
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
  <div class="ov-item"><span class="ov-num">9</span><span class="ov-label">独立信源</span></div>
  <div class="ov-item"><span class="ov-num">4</span><span class="ov-label">覆盖频道</span></div>
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×11 · 天空体育×10</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.chinanews.com.cn/gj/2026/12-10/10745876.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="哥伦比亚总统德拉埃斯普列亚12月9日透露，他在该国西南部纳里尼奥省首府帕斯托遭遇一起针对他的未遂袭击。" data-title="哥伦比亚总统称遭遇未遂袭击 事件致一死一重伤" data-date="12-10 06:13" data-source="中国新闻网">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
        <span class="hero-featured-date">🕒 12-10 06:13</span>
      </div>
      <h2 class="hero-featured-title">哥伦比亚总统称遭遇未遂袭击 事件致一死一重伤</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.tomshardware.com/tech-industry/policy/asml-warns-of-unintended-consequences-if-us-passes-tighter-export-controls-proposed-rules-threaten-16-percent-of-companys-revenue-from-china" target="_blank" rel="noopener" data-cat="keji" data-summary="The MATCH Act has ASML concerned that it will lose control of its equipment deployed in China." data-title="ASML warns of ‘unintended consequences’ if US passes tighter export controls" data-date="12-10 06:00" data-source="Tom's Hardware">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
      </div>
      <p class="hero-sub-title">ASML warns of ‘unintended consequences’ if US passes tighter export controls</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/football/liverpool-vs-fc-porto/report/577700" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Liverpool suffered a late collapse as they were beaten 2-1 by Porto at Anfield despite leading the game with little over 10 minutes to go." data-title="Liverpool stunned at Anfield as Porto complete late comeback win" data-date="12-10 06:00" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">Liverpool stunned at Anfield as Porto complete late comeback win</p>
    </a>
    <a class="hero-sub-card" href="https://www.tomshardware.com/pc-components/ssds/global-retail-ssd-shipments-fell-19-percent-in-2025-amid-sky-high-nand-prices-seven-of-the-top-10-brands-are-now-chinese-as-smaller-firms-get-pushed-out" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Retail SSD shipments worldwide took a 19% year-on-year hit thanks to high chip prices, lower demand, and NAND factories&#39; continued focus on the enterprise space" data-title="Global retail SSD shipments fell 19% in 2025 amid sky-high NAND prices — seven of the top 10 brands are now Chinese as smaller firms get pushed out" data-date="12-10 06:30" data-source="Tom's Hardware">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
      </div>
      <p class="hero-sub-title">Global retail SSD shipments fell 19% in 2025 amid sky-high NAND prices — seven of the top 10 brands are now Chinese as smaller firms get pushed out</p>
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
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-10/10745876.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="哥伦比亚总统德拉埃斯普列亚12月9日透露，他在该国西南部纳里尼奥省首府帕斯托遭遇一起针对他的未遂袭击。" data-title="哥伦比亚总统称遭遇未遂袭击 事件致一死一重伤" data-date="12-10 06:13" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-10 06:13</span>
          <span class="news-item-title">哥伦比亚总统称遭遇未遂袭击 事件致一死一重伤</span>
          <span class="news-value-point">💡 哥伦比亚总统德拉埃斯普列亚12月9日透露，他在该国西南部纳里尼奥省首府帕斯托遭遇一起针对他的未遂袭击</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-10/10745875.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="当地时间9日，巴西东南部米纳斯吉拉斯州博卡尤瓦市发生一起输电塔倒塌事故，造成6人死亡。" data-title="巴西一输电塔倒塌 造成6人死亡" data-date="12-10 06:12" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-10 06:12</span>
          <span class="news-item-title">巴西一输电塔倒塌 造成6人死亡</span>
          <span class="news-value-point">💡 当地时间9日，巴西东南部米纳斯吉拉斯州博卡尤瓦市发生一起输电塔倒塌事故，造成6人死亡</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-10/10745874.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="俄罗斯莫斯科列福尔托沃区法院9日决定，将涉嫌间谍案的日本《北海道新闻》记者的羁押期限由今年12月12日到期延长至2027年3月13日。" data-title="俄法院延长涉间谍案日本记者羁押期至明年3月" data-date="12-10 06:03" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-10 06:03</span>
          <span class="news-item-title">俄法院延长涉间谍案日本记者羁押期至明年3月</span>
          <span class="news-value-point">💡 俄罗斯莫斯科列福尔托沃区法院9日决定，将涉嫌间谍案的日本《北海道新闻》记者的羁押期限由今年12月12日到期延长至2027年3月13日</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-10/10745870.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社金边12月9日电 (张安琪 杨强)亚洲开发银行当地时间9日宣布向柬埔寨提供3000万美元优惠贷款，用于改善该国暹粒省公路交通网络，提升道路基础设施抵御极端天气的能力。" data-title="亚洲开发银行批准3000万美元贷款支持柬埔寨公路建设" data-date="12-10 05:53" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-10 05:53</span>
          <span class="news-item-title">亚洲开发银行批准3000万美元贷款支持柬埔寨公路建设</span>
          <span class="news-value-point">💡 中新社金边12月9日电 (张安琪 杨强)亚洲开发银行当地时间9日宣布向柬埔寨提供3000万美元优惠贷款，用于改善该国暹粒省公路交通网络，提升道路…</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/09/senator-hawley-introduces-a-data-center-moratorium-bill-the-first-from-a-republican/" target="_blank" rel="noopener" data-cat="shizheng" data-summary="Republican lawmakers may face more constituent pressure after the midterm elections proved how unpopular data centers are among voters." data-title="Senator Hawley introduces a data center moratorium bill, the first from a Republican" data-date="12-10 04:53" data-source="TechCrunch">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-10 04:53</span>
          <span class="news-item-title">Senator Hawley introduces a data center moratorium bill, the first from a Republican</span>
          <span class="news-value-point">💡 Republican lawmakers may face more constituent pressure after the midter…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/09/us/politics/nancy-pelosi-farewell-congress-trump.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="Making her farewell rounds on Capitol Hill, the former speaker said Congress had failed to serve as a check on President Trump but could renew its role as Democrats assume power next month." data-title="Pelosi Departs Seeing ‘Darkness’ of Trump and Hope in a New Congress" data-date="12-10 04:28" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-10 04:28</span>
          <span class="news-item-title">Pelosi Departs Seeing ‘Darkness’ of Trump and Hope in a New Congress</span>
          <span class="news-value-point">💡 Making her farewell rounds on Capitol Hill, the former speaker said Cong…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/09/business/economy/trump-interest-rates.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="Few economists agreed with President Trump’s argument that high interest rates were stifling growth and threatening a fiscal “disaster.”" data-title="Trump Wants Lower Interest Rates. Here’s What’s Driving Them Higher." data-date="12-10 03:05" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-10 03:05</span>
          <span class="news-item-title">Trump Wants Lower Interest Rates. Here’s What’s Driving Them Higher.</span>
          <span class="news-value-point">💡 Few economists agreed with President Trump’s argument that high interest…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-09/10745854.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京12月9日电 记者9日从中华全国台湾同胞联谊会获悉，由中华全国台湾同胞联谊会主办、陕西省台湾同胞联谊会承办的第三十四届台湾民情学术研讨会8日在西安举行。" data-title="第三十四届台湾民情学术研讨会在西安举行" data-date="12-09 23:05" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-09 23:05</span>
          <span class="news-item-title">第三十四届台湾民情学术研讨会在西安举行</span>
          <span class="news-value-point">💡 中新网北京12月9日电 记者9日从中华全国台湾同胞联谊会获悉，由中华全国台湾同胞联谊会主办、陕西省台湾同胞联谊会承办的第三十四届台湾民情学术研讨…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-09/10745838.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网佛山12月9日电 (记者 程景伟)2026年中国设计活动日暨广东工业设计城创新设计周9日在广东省佛山市顺德区启动。活动现场举行“世界绿色设计之都”揭牌仪式，并开展绿色设计研究成果发布、绿色设计人才授证和绿色设计地标项目授牌。" data-title="“世界绿色设计之都”揭牌仪式在广东顺德举行" data-date="12-09 22:07" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-09 22:07</span>
          <span class="news-item-title">“世界绿色设计之都”揭牌仪式在广东顺德举行</span>
          <span class="news-value-point">💡 中新网佛山12月9日电 (记者 程景伟)2026年中国设计活动日暨广东工业设计城创新设计周9日在广东省佛山市顺德区启动</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-09/10745830.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网百色12月9日电(莫小斌 郑凯 黄正湖)12月9日上午，西部陆海新通道标志性工程——新建贵州黄桶至广西百色(以下简称黄百铁路)广西段那吉1号隧道实现安全贯通，至此黄百铁路广西段隧道贯通数量已超过7成，工程建设持续稳步推进。" data-title="黄百铁路那吉1号隧道安全贯通 广西段隧道贯通数量破七成" data-date="12-09 21:55" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-09 21:55</span>
          <span class="news-item-title">黄百铁路那吉1号隧道安全贯通 广西段隧道贯通数量破七成</span>
          <span class="news-value-point">💡 中新网百色12月9日电(莫小斌 郑凯 黄正湖)12月9日上午，西部陆海新通道标志性工程——新建贵州黄桶至广西百色(以下简称黄百铁路)广西段那吉1…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-09/10745819.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="12月9日，应土库曼斯坦国民会议主席古尔马诺娃邀请，全国人大常委会委员长赵乐际在“中立之友小组”成员国议会领导人第三次会议上发表视频致辞。新华社记者 庞兴雷 摄 新华社北京12月9日电 应土库曼斯坦国民会议主席古尔马诺娃邀请，全国人大常委会委员长赵乐际9日在“中立之友小组”成员国议会领导人第三次会议上发表视频致辞。" data-title="赵乐际在“中立之友小组”成员国议会领导人第三次会议上发表视频致辞" data-date="12-09 21:55" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-09 21:55</span>
          <span class="news-item-title">赵乐际在“中立之友小组”成员国议会领导人第三次会议上发表视频致辞</span>
          <span class="news-value-point">💡 12月9日，应土库曼斯坦国民会议主席古尔马诺娃邀请，全国人大常委会委员长赵乐际在“中立之友小组”成员国议会领导人第三次会议上发表视频致辞</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-09/10745804.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社广东珠海12月9日电 (记者 阮煜琳)“目前，中国自主研制的多用途民用直升机AC332两架原型机已经完成取证所需的全部适航试验试飞，相关取证文件均已获中国民航局批准。”航空工业哈尔滨飞机工业集团有限责任公司(航空工业哈飞)AC332负责人李生伟9日在第十六届中国航展上接受记者采访时表示，AC332预计2027年取得型号合格证。" data-title="中国多用途民用直升机AC332完成取证所需全部适航试验试飞" data-date="12-09 21:28" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-09 21:28</span>
          <span class="news-item-title">中国多用途民用直升机AC332完成取证所需全部适航试验试飞</span>
          <span class="news-value-point">💡 中新社广东珠海12月9日电 (记者 阮煜琳)“目前，中国自主研制的多用途民用直升机AC332两架原型机已经完成取证所需的全部适航试验试飞，相关取…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-09/10745808.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社深圳12月9日电 (记者 索有为)2026海峡两岸(深圳)孔子文化交流学术研讨会9日在深圳举行。研讨会以“儒家文化与城市文明”为主题，专家学者围绕儒家伦理建构、传统仁礼思想当代转化、儒家治理智慧赋能城市文明建设等议题深入阐释，解读儒家文化时代价值。" data-title="2026海峡两岸（深圳）孔子文化交流学术研讨会举行" data-date="12-09 21:26" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-09 21:26</span>
          <span class="news-item-title">2026海峡两岸（深圳）孔子文化交流学术研讨会举行</span>
          <span class="news-value-point">💡 中新社深圳12月9日电 (记者 索有为)2026海峡两岸(深圳)孔子文化交流学术研讨会9日在深圳举行</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-09/10745784.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网杭州12月9日电 (鲍梦妮)在12月9日于杭州举行的“黄宗羲与中华人文精神”学术研讨会上，由中国社会科学院中国历史研究院与浙江省委宣传部共建的中国历史研究院浙江研究基地正式揭牌。" data-title="中国历史研究院浙江研究基地在杭州揭牌" data-date="12-09 21:16" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-09 21:16</span>
          <span class="news-item-title">中国历史研究院浙江研究基地在杭州揭牌</span>
          <span class="news-value-point">💡 中新网杭州12月9日电 (鲍梦妮)在12月9日于杭州举行的“黄宗羲与中华人文精神”学术研讨会上，由中国社会科学院中国历史研究院与浙江省委宣传部共…</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cx30g211574zo/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="shizheng" data-summary="专家判断，这次任命等于为张国清盖上了干净的“政治印章”：除非他将在“二十一大”进入政治局常委会，否则不会有这样的安排。他的下一站，可能是常务副总理。" data-title="陈吉宁落马后，为何派副总理张国清赴上海“救火”？" data-date="12-09 16:03" data-source="BBC">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-09 16:03</span>
          <span class="news-item-title">陈吉宁落马后，为何派副总理张国清赴上海“救火”？</span>
          <span class="news-value-point">💡 专家判断，这次任命等于为张国清盖上了干净的“政治印章”：除非他将在“二十一大”进入政治局常委会，否则不会有这样的安排</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/policy/asml-warns-of-unintended-consequences-if-us-passes-tighter-export-controls-proposed-rules-threaten-16-percent-of-companys-revenue-from-china" target="_blank" rel="noopener" data-cat="keji" data-summary="The MATCH Act has ASML concerned that it will lose control of its equipment deployed in China." data-title="ASML warns of ‘unintended consequences’ if US passes tighter export controls" data-date="12-10 06:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-10 06:00</span>
          <span class="news-item-title">ASML warns of ‘unintended consequences’ if US passes tighter export controls</span>
          <span class="news-value-point">💡 The MATCH Act has ASML concerned that it will lose control of its equipm…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/entertainment/1052942/dune-part-three-review" target="_blank" rel="noopener" data-cat="keji" data-summary="With each of his previous Dune films, Denis Villeneuve managed to realize Frank Herbert&#39;s fantastical world of spice-fueled palace intrigue with a beauty and narrative clarity that felt almost supernatural. Dune: Part One and Part Two made Paul Atreides&#39; universe feel like prime examples of what is captivating about classic cinema. Dune: Part Three" data-title="Dune: Part Three ends the trilogy in breathtaking form" data-date="12-10 06:00" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-10 06:00</span>
          <span class="news-item-title">Dune: Part Three ends the trilogy in breathtaking form</span>
          <span class="news-value-point">💡 With each of his previous Dune films, Denis Villeneuve managed to realiz…</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/09/nvidia-has-reduced-jensen-huangs-salary-to-1/" target="_blank" rel="noopener" data-cat="keji" data-summary="In an 8-K notice filed after the closing bell on Wednesday, the company announced that CEO Jensen Huang&#39;s salary would be reduced to $1 through the end of the fiscal year." data-title="Nvidia has reduced CEO Jensen Huang’s salary to $1" data-date="12-10 05:48" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-10 05:48</span>
          <span class="news-item-title">Nvidia has reduced CEO Jensen Huang’s salary to $1</span>
          <span class="news-value-point">💡 In an 8-K notice filed after the closing bell on Wednesday, the company …</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/policy/nvidia-admits-company-didnt-follow-policy-reporting-relationships-as-ajay-puri-marriage-to-supermicro-executive-scrutinized-company-has-delayed-its-quarterly-filing-over-material-weaknesses-in-its-internal-control-over-financial-reporting" target="_blank" rel="noopener" data-cat="keji" data-summary="Nvidia also delayed the filing of its December quarterly financial report because of &#39;material weaknesses in its internal control over financial reporting.&#39;" data-title="Nvidia admits company didn’t follow policy reporting relationships as Ajay Puri marriage to Supermicro executive scrutinized" data-date="12-10 05:30" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-10 05:30</span>
          <span class="news-item-title">Nvidia admits company didn’t follow policy reporting relationships as Ajay Puri marriage to Supermicro executive scrutinized</span>
          <span class="news-value-point">💡 Nvidia also delayed the filing of its December quarterly financial repor…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/039/576.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 10 日消息，博通今日发布 2026 财年（2025年11月3日～2026年11月1日）全年及第四财季（2026年8月3日～2026年11月1日）报告： 2026 财年全年 营业总收入：1065.31 亿美元（IT之家注：现汇率约合 7121.53 亿元人民币），同比增长 67% 毛利润：730.13 亿美元（现汇率约合 4880.87 亿元人民币），同比增长 68.64% 毛利率：68.54% 归母净利润：454.66 亿美元（现汇率约合 3039.37 亿元人民币），同比增长 97% 经营现金流：472.39 亿美元（现汇率约合 3157.9 亿元人民币），同比增长 72% 自由现金流：452.81 亿美元（现汇率约合 3027.01 亿元人民币），同比增长 68%" data-title="博通 2026 财年全年归母净利润 454.66 亿美元，同比增长 97%" data-date="12-10 05:21" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-10 05:21</span>
          <span class="news-item-title">博通 2026 财年全年归母净利润 454.66 亿美元，同比增长 97%</span>
          <span class="news-value-point">💡 IT之家 12 月 10 日消息，博通今日发布 2026 财年（2025年11月3日～2026年11月1日）全年及第四财季（2026年8月3日～…</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/09/world-mechanics-launches-with-30-million-to-peer-inside-the-ai-that-powers-robots/" target="_blank" rel="noopener" data-cat="keji" data-summary="A neolab says it will go deep inside neural networks to understand how generative AI understands the physical world." data-title="World Mechanics launches with $30 million to peer inside the AI that powers robots" data-date="12-10 05:17" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-10 05:17</span>
          <span class="news-item-title">World Mechanics launches with $30 million to peer inside the AI that powers robots</span>
          <span class="news-value-point">💡 A neolab says it will go deep inside neural networks to understand how g…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/report/1053267/trump-grift-huang-market-manipulation-nvidia" target="_blank" rel="noopener" data-cat="keji" data-summary="In late November, the stock market rallied immediately after Jensen Huang was reappointed as CEO of Nvidia - and so, likely, did President Donald Trump&#39;s portfolio. Trump reportedly faced up to $104 million in losses from the volatility that followed Huang&#39;s departure. When he pushed the board into bringing Huang back, the move fit a […]" data-title="Just how shady is Trump’s Nvidia stock?" data-date="12-10 05:00" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-10 05:00</span>
          <span class="news-item-title">Just how shady is Trump’s Nvidia stock?</span>
          <span class="news-value-point">💡 In late November, the stock market rallied immediately after Jensen Huan…</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/09/claudes-new-explore-page-will-let-you-find-artifacts-created-by-your-colleagues/" target="_blank" rel="noopener" data-cat="keji" data-summary="Anthropic is also releasing a curated page of public artifacts." data-title="Claude’s new explore page will let you find artifacts created by your colleagues" data-date="12-10 03:00" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-10 03:00</span>
          <span class="news-item-title">Claude’s new explore page will let you find artifacts created by your colleagues</span>
          <span class="news-value-point">💡 Anthropic is also releasing a curated page of public artifacts.</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/tech/1052926/matthew-prince-x-crypto-vs-cloudflare" target="_blank" rel="noopener" data-cat="keji" data-summary="Cloudflare CEO Matthew Prince has ignited a firestorm on X, turning the crypto community against him after vaguely alluding to security flaws in Bitcoin. On Tuesday, Prince quote-posted X user Sami Ferahi. Ferahi lashed out at Bitcoin holders, accusing them of being naive and failing to take the threat of quantum computing seriously. Prince chimed" data-title="Matthew Prince’s security warning has turned X into crypto vs. Cloudflare" data-date="12-10 02:20" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-10 02:20</span>
          <span class="news-item-title">Matthew Prince’s security warning has turned X into crypto vs. Cloudflare</span>
          <span class="news-value-point">💡 Cloudflare CEO Matthew Prince has ignited a firestorm on X, turning the …</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/09/as-google-launches-its-ai-agent-minis-metas-muse-comes-to-messenger/" target="_blank" rel="noopener" data-cat="keji" data-summary="The expansion will put Muse in front of more people in a format that already feels familiar to them — a messaging app — rather than requiring them to download a separate application just to run the AI assistant." data-title="As Google launches its AI agent ‘minis,’ Meta’s Muse comes to Messenger" data-date="12-10 01:50" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-10 01:50</span>
          <span class="news-item-title">As Google launches its AI agent ‘minis,’ Meta’s Muse comes to Messenger</span>
          <span class="news-value-point">💡 The expansion will put Muse in front of more people in a format that alr…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/ssds/ssd-pricing-relief-could-be-coming-as-flash-pricing-plummets-more-than-20-percent-in-spot-market-as-demand-weakens-ddr5-memory-spot-prices-also-slip-by-just-over-4-percent" target="_blank" rel="noopener" data-cat="keji" data-summary="A sustained drop in NAND flash spot prices has reached a head this week, with TrendForce reporting a drop of over 20% for 512Gb TLC wafers over the past week." data-title="SSD pricing relief could be coming as flash pricing plummets more than 20% in spot market as demand weakens" data-date="12-10 00:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-10 00:00</span>
          <span class="news-item-title">SSD pricing relief could be coming as flash pricing plummets more than 20% in spot market as demand weakens</span>
          <span class="news-value-point">💡 A sustained drop in NAND flash spot prices has reached a head this week,…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/039/549.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 9 日消息，Unity 中国与吉利汽车研究院（宁波）有限公司共建的“吉利汽车 | Unity 中国联合研究中心”于 12 月 4 日在上海正式签约成立。研究中心聚焦下一代人机交互范式与空间智能体领域，开展前瞻研究、关键技术攻关与工程验证，设三大合作方向：AI 座舱交互新范式：面向 AI 原生座舱（AIOS）演进趋势，围绕“人找服务”到“服务找人”的零层级交互变革，共建空间智能体架构、智能体记忆驱动的千人千面生成式 UI、超级 Launcher 与 AI 3D 空间交互评价体系。视听感官升维：突破传统屏幕媒介的体验边界，攻关新质视觉呈现、2D 结合 3D 的空间渲染、空间音频与多感官联动技术，构建沉浸式智能座舱“第三空间”。智能关怀主动服务：依托空间智能体的多模态交互与记忆" data-title="Unity 中国与吉利汽车共建联合研究中心，探索 AI 座舱千人千面生成式 UI" data-date="12-09 23:53" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-09 23:53</span>
          <span class="news-item-title">Unity 中国与吉利汽车共建联合研究中心，探索 AI 座舱千人千面生成式 UI</span>
          <span class="news-value-point">💡 IT之家 12 月 9 日消息，Unity 中国与吉利汽车研究院（宁波）有限公司共建的“吉利汽车 | Unity 中国联合研究中心”于 12 月…</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/516225.html" target="_blank" rel="noopener" data-cat="keji" data-summary="高端腱绳驱动灵巧手，至今仍是一门少数玩家才能做的生意。这也暴露了物理AI竞争的另一面：算法再强，硬件上的功课也省不了。" data-title="国产灵巧手赛道跑出黑马！成立半年，在迪拜爆火！" data-date="12-09 23:49" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-09 23:49</span>
          <span class="news-item-title">国产灵巧手赛道跑出黑马！成立半年，在迪拜爆火！</span>
          <span class="news-value-point">💡 高端腱绳驱动灵巧手，至今仍是一门少数玩家才能做的生意</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/516163.html" target="_blank" rel="noopener" data-cat="keji" data-summary="整个11月都焦头烂额的英伟达，在12月迎来了学术界的最高认可。" data-title="浙大校友三年2夺NeurIPS最佳论文！英伟达开源模型加冕" data-date="12-09 17:56" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-09 17:56</span>
          <span class="news-item-title">浙大校友三年2夺NeurIPS最佳论文！英伟达开源模型加冕</span>
          <span class="news-value-point">💡 整个11月都焦头烂额的英伟达，在12月迎来了学术界的最高认可</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/516148.html" target="_blank" rel="noopener" data-cat="keji" data-summary="全球大模型代码能力强弱分化明显" data-title="信通院公布全球大模型评测结果，前十席位中仅MiniMax M4来自国内" data-date="12-09 17:03" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-09 17:03</span>
          <span class="news-item-title">信通院公布全球大模型评测结果，前十席位中仅MiniMax M4来自国内</span>
          <span class="news-value-point">💡 全球大模型代码能力强弱分化明显</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">12 条</span>
    </div>
        <a class="news-item" href="https://www.skysports.com/football/liverpool-vs-fc-porto/report/577700" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Liverpool suffered a late collapse as they were beaten 2-1 by Porto at Anfield despite leading the game with little over 10 minutes to go." data-title="Liverpool stunned at Anfield as Porto complete late comeback win" data-date="12-10 06:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-10 06:00</span>
          <span class="news-item-title">Liverpool stunned at Anfield as Porto complete late comeback win</span>
          <span class="news-value-point">💡 Liverpool suffered a late collapse as they were beaten 2-1 by Porto at A…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/arsenal-vs-real-madrid/report/577696" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Arsenal were given a Champions League reality check by Real Madrid as Jose Mourinho&#39;s side produced a rampant first-half performance to win 4-2 at the Emirates Stadium." data-title="Arsenal handed Champions League lesson by rampant Real Madrid" data-date="12-10 06:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-10 06:00</span>
          <span class="news-item-title">Arsenal handed Champions League lesson by rampant Real Madrid</span>
          <span class="news-value-point">💡 Arsenal were given a Champions League reality check by Real Madrid as Jo…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/arsenal-vs-real-madrid/live/577696" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Arsenal suffer 4-2 defeat to Real Madrid after first-half collapse LIVE!" data-title="Arsenal suffer 4-2 defeat to Real Madrid after first-half collapse LIVE!" data-date="12-10 02:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-10 02:00</span>
          <span class="news-item-title">Arsenal suffer 4-2 defeat to Real Madrid after first-half collapse LIVE!</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13622008/norwich-head-coach-philippe-clement-diagnosed-with-pancreatic-cancer" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Norwich City head coach Philippe Clement has been diagnosed with pancreatic cancer." data-title="Norwich head coach Clement diagnosed with pancreatic cancer" data-date="12-10 01:10" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-10 01:10</span>
          <span class="news-item-title">Norwich head coach Clement diagnosed with pancreatic cancer</span>
          <span class="news-value-point">💡 Norwich City head coach Philippe Clement has been diagnosed with pancrea…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13593363/man-city-charges-latest-live-updates-appeal-news-and-reaction-after-guilty-verdict-from-independent-commission" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Burnham under pressure to release details of meetings with senior Man City executives" data-title="Burnham under pressure to release details of meetings with senior Man City executives" data-date="12-10 00:43" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-10 00:43</span>
          <span class="news-item-title">Burnham under pressure to release details of meetings with senior Man City executives</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/news/articles/c5rmgpnkwr4xo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="The scandal hasn&#39;t done Abu Dhabi&#39;s reputation in the UK any good, but whether that applies more broadly is up for debate." data-title="Why Man City scandal has been met by wall of silence in Abu Dhabi" data-date="12-09 22:44" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-09 22:44</span>
          <span class="news-item-title">Why Man City scandal has been met by wall of silence in Abu Dhabi</span>
          <span class="news-value-point">💡 The scandal hasn't done Abu Dhabi's reputation in the UK any good, but w…</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cm9d73e63ydxo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在关于114项财务违规指控的完整报告发布后，曼城球迷如何看待他们的俱乐部。" data-title="Concern or defiance? Man City fans&#39; verdict on the club they love" data-date="12-09 21:36" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-09 21:36</span>
          <span class="news-item-title">是担忧还是蔑视？曼城球迷对他们心爱俱乐部的评判</span>
          <span class="news-item-title-en">Concern or defiance? Man City fans' verdict on the club they love</span>
          <span class="news-value-point">💡 在关于114项财务违规指控的完整报告发布后，曼城球迷如何看待他们的俱乐部</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13279280/brentford-transfers-latest-news-rumours-and-gossip-live-updates-goals-and-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Brentford latest: Bees wrongly denied pen and Yoro red vs Man Utd, says panel" data-title="Brentford latest: Bees wrongly denied pen and Yoro red vs Man Utd, says panel" data-date="12-09 19:57" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-09 19:57</span>
          <span class="news-item-title">布伦特福德最新消息：裁判小组表示，对阵曼联时，裁判错误地未判给“蜜蜂”点球，且未对约罗出示红牌</span>
          <span class="news-item-title-en">Brentford latest: Bees wrongly denied pen and Yoro red vs Man Utd, says panel</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13621840/man-city-should-have-been-awarded-penalty-vs-arsenal-after-viktor-gyokeres-handball-rules-key-match-incidents-panel" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="一个小组一致裁定，曼城本应在补时阶段因维克托·吉奥克雷斯的手球而被判对阿森纳的点球。" data-title="Panel unanimously rules Man City wrongly denied penalty after Gyokeres handball" data-date="12-09 18:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-09 18:30</span>
          <span class="news-item-title">专家组一致裁定，在吉奥克雷斯手球犯规后，曼城被错误地判罚点球。</span>
          <span class="news-item-title-en">Panel unanimously rules Man City wrongly denied penalty after Gyokeres handball</span>
          <span class="news-value-point">💡 一个小组一致裁定，曼城本应在补时阶段因维克托·吉奥克雷斯的手球而被判对阿森纳的点球</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cwx2e13n83z7o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="KMI 小组裁定，阿森纳在主场对阵曼城时扳平比分的进球本应因对詹卢伊吉·多纳鲁马的犯规而被判无效。" data-title="Arsenal equaliser v Man City among VAR errors" data-date="12-09 18:22" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-09 18:22</span>
          <span class="news-item-title">VAR 判罚失误包括阿森纳对曼城的扳平进球</span>
          <span class="news-item-title-en">Arsenal equaliser v Man City among VAR errors</span>
          <span class="news-value-point">💡 KMI 小组裁定，阿森纳在主场对阵曼城时扳平比分的进球本应因对詹卢伊吉·多纳鲁马的犯规而被判无效</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13621820/man-city-attacking-stats-have-dropped-off-and-cost-them-in-recent-premier-league-and-champions-league-run" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼城可能是英超联赛的并列最佳得分球队，但缺乏尖端实力已成为一个问题，在所有赛事中，他们最近11场比赛仅赢得了2场。" data-title="Man City&#39;s attacking drop" data-date="12-09 17:33" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-09 17:33</span>
          <span class="news-item-title">曼城的进攻下滑</span>
          <span class="news-item-title-en">Man City's attacking drop</span>
          <span class="news-value-point">💡 曼城可能是英超联赛的并列最佳得分球队，但缺乏尖端实力已成为一个问题，在所有赛事中，他们最近11场比赛仅赢得了2场</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c8wy521e9p62o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="哪些球队的实际表现出色，哪些球队面临降级风险？BBC体育分析了英超联赛的xG数据，以找出答案。" data-title="What xG tells us about how well Premier League teams are playing" data-date="12-09 16:24" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-09 16:24</span>
          <span class="news-item-title">xG能告诉我们英超球队的比赛表现如何</span>
          <span class="news-item-title-en">What xG tells us about how well Premier League teams are playing</span>
          <span class="news-value-point">💡 哪些球队的实际表现出色，哪些球队面临降级风险</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/ssds/global-retail-ssd-shipments-fell-19-percent-in-2025-amid-sky-high-nand-prices-seven-of-the-top-10-brands-are-now-chinese-as-smaller-firms-get-pushed-out" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Retail SSD shipments worldwide took a 19% year-on-year hit thanks to high chip prices, lower demand, and NAND factories&#39; continued focus on the enterprise space" data-title="Global retail SSD shipments fell 19% in 2025 amid sky-high NAND prices — seven of the top 10 brands are now Chinese as smaller firms get pushed out" data-date="12-10 06:30" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-10 06:30</span>
          <span class="news-item-title">Global retail SSD shipments fell 19% in 2025 amid sky-high NAND prices — seven of the top 10 brands are now Chinese as smaller firms get pushed out</span>
          <span class="news-value-point">💡 Retail SSD shipments worldwide took a 19% year-on-year hit thanks to hig…</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/09/former-product-chief-at-x-launches-trust-infrastructure-startup-called-foil/" target="_blank" rel="noopener" data-cat="zonghe" data-summary="A new startup seeks to help companies tell the difference between good bots and bad bots, as agents increasingly become integrated into the flow of digital life." data-title="Former product chief at X launches trust infrastructure startup called Foil" data-date="12-10 06:26" data-source="TechCrunch">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-10 06:26</span>
          <span class="news-item-title">Former product chief at X launches trust infrastructure startup called Foil</span>
          <span class="news-value-point">💡 A new startup seeks to help companies tell the difference between good b…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/snooker/news/12040/13622089/bai-yulu-makes-snooker-history-as-first-woman-to-beat-world-no-1-or-reigning-world-champion" target="_blank" rel="noopener" data-cat="zonghe" data-summary="China&#39;s Bai Yulu made snooker history by becoming the first woman to defeat a reigning world champion or world No 1 at a ranking event, beating fellow Chinese player Wu Yize at the 2026 Snooker Shoot Out." data-title="Bai becomes first woman in snooker history to defeat world No 1 with win vs Wu" data-date="12-10 05:18" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-10 05:18</span>
          <span class="news-item-title">Bai becomes first woman in snooker history to defeat world No 1 with win vs Wu</span>
          <span class="news-value-point">💡 China's Bai Yulu made snooker history by becoming the first woman to def…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/09/us/politics/supreme-court-third-country-deportations.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="A majority of the justices questioned whether migrants were provided enough notice before the Trump administration sent them to third countries." data-title="Supreme Court Justices Appear Skeptical of Trump’s Third-Country Deportation Process" data-date="12-10 05:00" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-10 05:00</span>
          <span class="news-item-title">Supreme Court Justices Appear Skeptical of Trump’s Third-Country Deportation Process</span>
          <span class="news-value-point">💡 A majority of the justices questioned whether migrants were provided eno…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/3d-printing/lego-is-mass-producing-3d-printed-pieces-to-add-to-its-sets-next-offering-includes-nylon-3d-printed-functional-clock-piece-with-moving-hands" target="_blank" rel="noopener" data-cat="zonghe" data-summary="LEGO&#39;s upcoming Clock Tower set will be the third mass-produced set to have a 3D-printed piece, solidifying the manufacturing method as part of LEGO&#39;s repertoire." data-title="Lego is mass-producing 3D-printed pieces to add to its sets" data-date="12-10 05:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-10 05:00</span>
          <span class="news-item-title">Lego is mass-producing 3D-printed pieces to add to its sets</span>
          <span class="news-value-point">💡 LEGO's upcoming Clock Tower set will be the third mass-produced set to h…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/gadgets/1024777/best-gifts-for-dad-2026" target="_blank" rel="noopener" data-cat="zonghe" data-summary="您再也不用像以前那样，随便给父亲买一条领带、一个包着皮革的酒具或一套剃须套装了。爸爸们想要——不，他们值得拥有——一件令人难忘的礼物。幸运的是，找到他会喜欢的特别礼物并不难。" data-title="The Verge’s 2026 gift guide for dads" data-date="12-10 04:30" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-10 04:30</span>
          <span class="news-item-title">The Verge 2026年父亲节礼物指南</span>
          <span class="news-item-title-en">The Verge’s 2026 gift guide for dads</span>
          <span class="news-value-point">💡 您再也不用像以前那样，随便给父亲买一条领带、一个包着皮革的酒具或一套剃须套装了</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/09/us/politics/supreme-court-privacy-video-streaming.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="In a unanimous decision, the justices cleared a path for a newsletter subscriber’s suit against a website covering college sports." data-title="VHS-Era Law May Protect Internet Privacy, Supreme Court Rules" data-date="12-10 04:10" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-10 04:10</span>
          <span class="news-item-title">VHS-Era Law May Protect Internet Privacy, Supreme Court Rules</span>
          <span class="news-value-point">💡 In a unanimous decision, the justices cleared a path for a newsletter su…</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/09/ais-jevons-paradox-may-be-losing-steam/" target="_blank" rel="noopener" data-cat="zonghe" data-summary="New research from Citadel Securities and corporate spending platform Ramp suggests AI&#39;s Jevons paradox, which has justified the AI infrastructure spending boom, is starting to show cracks." data-title="AI’s Jevons paradox may be losing steam" data-date="12-10 04:04" data-source="TechCrunch">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-10 04:04</span>
          <span class="news-item-title">AI’s Jevons paradox may be losing steam</span>
          <span class="news-value-point">💡 New research from Citadel Securities and corporate spending platform Ram…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/gadgets/1053233/holiday-christmas-shipping-deadlines-2026-usps-ups-fedex" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Let’s face it, the same thing happens year after year. Things get busy with work, school, and life in general until you’re suddenly up against the clock, racing your gifts to your local post office, FedEx store, or UPS location. We’ve all been there, and we’d like to help as you plan your next move […]" data-title="Here are the shipping deadlines to send your holiday gifts on time" data-date="12-10 04:00" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-10 04:00</span>
          <span class="news-item-title">Here are the shipping deadlines to send your holiday gifts on time</span>
          <span class="news-value-point">💡 Let’s face it, the same thing happens year after year. Things get busy w…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/streaming/1053263/youtube-dynamic-different-thumbnails" target="_blank" rel="noopener" data-cat="zonghe" data-summary="The YouTube thumbnail you see might now be different than what the platform shows to somebody else thanks to dynamic thumbnails, which are rolling out now. Creators can upload up to three thumbnails for one video and &quot;YouTube will show the version that resonates best with different audiences,&quot; according to YouTube CEO Neal Mohan. &quot;Someone […]" data-title="YouTube now shows different thumbnails to different people" data-date="12-10 03:47" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-10 03:47</span>
          <span class="news-item-title">YouTube now shows different thumbnails to different people</span>
          <span class="news-value-point">💡 The YouTube thumbnail you see might now be different than what the platf…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/gadgets/1053041/anker-charger-140w-4-port-pd-3-1-with-usb-c-cable-deal-sale" target="_blank" rel="noopener" data-cat="zonghe" data-summary="If you’re traveling for the holidays and want to pack light, Anker’s 140W four-port charger can save you from having to lug around multiple power adapters. And right now, you can pick it up at Amazon and directly from Anker (with code WS24GCIUE2) in one of two colors for $59.99 ($30 off) , which matches […]" data-title="Anker’s 140W charger can power four gadgets at once, and it’s down to $60" data-date="12-10 03:30" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-10 03:30</span>
          <span class="news-item-title">Anker’s 140W charger can power four gadgets at once, and it’s down to $60</span>
          <span class="news-value-point">💡 If you’re traveling for the holidays and want to pack light, Anker’s 140…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/darts/news/12040/13621842/fallon-sherrock-says-she-would-have-been-silly-not-to-have-played-on-netflixs-beat-luke-littler-show" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Fallon Sherrock says she would have been &quot;silly&quot; not to have played on Netflix&#39;s Beat Luke Littler show, saying she &quot;didn&#39;t break any rules&quot;." data-title="Sherrock: I&#39;d have been silly not to have played on Beat Luke Littler" data-date="12-10 03:13" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-10 03:13</span>
          <span class="news-item-title">Sherrock: I'd have been silly not to have played on Beat Luke Littler</span>
          <span class="news-value-point">💡 Fallon Sherrock says she would have been "silly" not to have played on N…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/09/us/ohio-prayer-gathering-supreme-court.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="在俄亥俄州郊区的一处住宅举行正统犹太教祈祷仪式（即“米尼扬”）的计划引发了一场地方争端，该争端已提交至最高法院。" data-title="He Invited Neighbors Over to Pray. Now It’s a Supreme Court Case." data-date="12-10 03:00" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-10 03:00</span>
          <span class="news-item-title">他邀请邻居来家祈祷。现在这成了一桩最高法院的案件。</span>
          <span class="news-item-title-en">He Invited Neighbors Over to Pray. Now It’s a Supreme Court Case.</span>
          <span class="news-value-point">💡 在俄亥俄州郊区的一处住宅举行正统犹太教祈祷仪式（即“米尼扬”）的计划引发了一场地方争端，该争端已提交至最高法院</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/09/us/politics/house-spending-bill.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="The House approved a measure to fund the government through March, but the Senate was still hoping to move a different one including a big year-end policy package." data-title="House Passes Bill to Avert Government Shutdown, but a Deal Is Elusive" data-date="12-10 02:43" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-10 02:43</span>
          <span class="news-item-title">House Passes Bill to Avert Government Shutdown, but a Deal Is Elusive</span>
          <span class="news-value-point">💡 The House approved a measure to fund the government through March, but t…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/gadgets/1052959/steelseries-arctis-nova-3-headset-macbook-neo-deal-sale" target="_blank" rel="noopener" data-cat="zonghe" data-summary="If heavy gaming headsets are giving you neck pain, the lightweight SteelSeries Arctis Nova 3 Wireless is on sale at Best Buy for an all-time low of $69.99 ($40 off) until 1AM ET tomorrow, December 10th. It’s an impressively comfortable wireless headset for the price, one that’s compatible with PC, the original Nintendo Switch and […]" data-title="SteelSeries’ lightweight gaming headset is on sale for under $70 for the first time" data-date="12-10 02:31" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-10 02:31</span>
          <span class="news-item-title">SteelSeries’ lightweight gaming headset is on sale for under $70 for the first time</span>
          <span class="news-value-point">💡 If heavy gaming headsets are giving you neck pain, the lightweight Steel…</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-10 06:40（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
