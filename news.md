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
      <span>2026-12-17 15:51 抓取更新</span>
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
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×17 · 天空体育×17</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.chinanews.com.cn/gn/2026/12-17/10750371.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京12月17日电 (记者 张素 李京泽)12月17日，中国外交部发言人宣布：中共中央政治局委员、外交部长王毅将于12月20日至21日在福建省泉州市主持召开中国—中亚外长第七次会晤。哈萨克斯坦外长特列乌别尔季、吉尔吉斯斯坦外长库鲁巴耶夫、塔吉克斯坦外长穆赫里丁、乌兹别克斯坦外长赛义多夫、土库曼斯坦副外长库尔班诺夫以及中国—中亚机制秘书长孙炜东将与会。" data-title="王毅将主持召开中国—中亚外长第七次会晤  中方介绍安排与期待" data-date="12-17 15:47" data-source="中国新闻网">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
        <span class="hero-featured-date">🕒 12-17 15:47</span>
      </div>
      <h2 class="hero-featured-title">王毅将主持召开中国—中亚外长第七次会晤  中方介绍安排与期待</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.chinanews.com.cn/gn/2026/12-17/10750369.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="中新网北京12月17日电 (记者 张素)中国外交部发言人郭嘉昆17日主持例行记者会。会上，有记者就中美元首在美国迈阿密商定推进芯片合作细节提问。" data-title="外交部：中方在美国输华芯片问题上的立场是一贯、明确的" data-date="12-17 15:47" data-source="中国新闻网">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
      </div>
      <p class="hero-sub-title">外交部：中方在美国输华芯片问题上的立场是一贯、明确的</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/football/live-blog/11661/12476234/transfer-centre-live-football-transfer-news-updates-and-rumours" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Transfer Centre LIVE! Barcelona&#39;s Balde discusses future amid Man Utd links" data-title="Transfer Centre LIVE! Barcelona&#39;s Balde discusses future amid Man Utd links" data-date="12-17 15:40" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">转会中心直播！巴塞罗那的巴尔德在与曼联传出绯闻之际谈论自己的未来</p>
    </a>
    <a class="hero-sub-card" href="https://www.nytimes.com/2026/12/16/us/politics/congress-air-safety-bill.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="该法案是在华盛顿郊外发生致命空中撞机事故近两年后出台的，旨在通过新的技术和风险 Mitigation 标准来降低类似事故发生的可能性。" data-title="Congress Passes Air Traffic Safety Bill to Prevent Midair Collisions" data-date="12-17 15:37" data-source="纽约时报">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
      </div>
      <p class="hero-sub-title">国会通过《空中交通安全法案》，以防止空中碰撞</p>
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
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-17/10750371.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京12月17日电 (记者 张素 李京泽)12月17日，中国外交部发言人宣布：中共中央政治局委员、外交部长王毅将于12月20日至21日在福建省泉州市主持召开中国—中亚外长第七次会晤。哈萨克斯坦外长特列乌别尔季、吉尔吉斯斯坦外长库鲁巴耶夫、塔吉克斯坦外长穆赫里丁、乌兹别克斯坦外长赛义多夫、土库曼斯坦副外长库尔班诺夫以及中国—中亚机制秘书长孙炜东将与会。" data-title="王毅将主持召开中国—中亚外长第七次会晤  中方介绍安排与期待" data-date="12-17 15:47" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-17 15:47</span>
          <span class="news-item-title">王毅将主持召开中国—中亚外长第七次会晤  中方介绍安排与期待</span>
          <span class="news-value-point">💡 中新网北京12月17日电 (记者 张素 李京泽)12月17日，中国外交部发言人宣布：中共中央政治局委员、外交部长王毅将于12月20日至21日在福…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-17/10750360.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="12月17日，外交部发言人郭嘉昆主持例行记者会。有记者就美国参议院通过法案，限制中国汽车相关举措提问。" data-title="外交部：敦促美方停止将经贸问题政治化" data-date="12-17 15:38" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-17 15:38</span>
          <span class="news-item-title">外交部：敦促美方停止将经贸问题政治化</span>
          <span class="news-value-point">💡 12月17日，外交部发言人郭嘉昆主持例行记者会</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-17/10750359.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京12月17日电 (记者 张素)中国外交部发言人郭嘉昆17日主持例行记者会。会上有记者就一名曾在三星电子和长鑫存储工作的韩国工程师因间谍罪在中国获刑一事提问。" data-title="一名韩国工程师因间谍罪在中国获刑？中方回应" data-date="12-17 15:37" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-17 15:37</span>
          <span class="news-item-title">一名韩国工程师因间谍罪在中国获刑？中方回应</span>
          <span class="news-value-point">💡 中新网北京12月17日电 (记者 张素)中国外交部发言人郭嘉昆17日主持例行记者会</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/16/us/politics/house-defense-bill-senate-iran.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="这是年度国防政策法案遭遇的最新挫折，尽管众议院领导人在最后一刻就延长一项监视法达成妥协。" data-title="House Rejects Defense Bill and Reaches Deal on FISA Extension" data-date="12-17 15:34" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-17 15:34</span>
          <span class="news-item-title">众议院否决国防法案，并就《外国情报监视法》（FISA）延期达成协议</span>
          <span class="news-item-title-en">House Rejects Defense Bill and Reaches Deal on FISA Extension</span>
          <span class="news-value-point">💡 这是年度国防政策法案遭遇的最新挫折，尽管众议院领导人在最后一刻就延长一项监视法达成妥协</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-17/10750354.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="12月17日，外交部发言人郭嘉昆主持例行记者会。有记者问，发言人刚刚宣布中方将同中亚国家在泉州共同举行中国—中亚外长第七次会晤。能否介绍一下会议的主要安排和中方期待？" data-title="中国—中亚外长第七次会晤将启动第三届中国—中亚峰会筹备工作" data-date="12-17 15:33" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-17 15:33</span>
          <span class="news-item-title">中国—中亚外长第七次会晤将启动第三届中国—中亚峰会筹备工作</span>
          <span class="news-value-point">💡 12月17日，外交部发言人郭嘉昆主持例行记者会</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-17/10750351.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="新华社北京12月17日电(记者万倩仪、董雪)外交部发言人郭嘉昆17日在例行记者会上答问时表示，中方坚决反对建交国与中国台湾地区商签任何具有主权意涵和官方性质的协定，已向日方提出严正交涉。中方敦促日方恪守一个中国原则和中日四个政治文件精神，停止在台湾问题上挑衅越线。民进党当局打着经贸合作的幌子搞“倚外谋独”注定失败。" data-title="外交部：敦促日方停止在台湾问题上挑衅越线" data-date="12-17 15:30" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-17 15:30</span>
          <span class="news-item-title">外交部：敦促日方停止在台湾问题上挑衅越线</span>
          <span class="news-value-point">💡 新华社北京12月17日电(记者万倩仪、董雪)外交部发言人郭嘉昆17日在例行记者会上答问时表示，中方坚决反对建交国与中国台湾地区商签任何具有主权意…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-17/10750269.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网金边12月17日电(张安琪 杨强)柬埔寨卫生部当地时间17日发布通报称，该国近日发现1例猴痘确诊病例。患者为一名49岁外籍男性，目前正在医院接受治疗。" data-title="柬埔寨再增一例输入性猴痘确诊病例" data-date="12-17 15:18" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-17 15:18</span>
          <span class="news-item-title">柬埔寨再增一例输入性猴痘确诊病例</span>
          <span class="news-value-point">💡 中新网金边12月17日电(张安琪 杨强)柬埔寨卫生部当地时间17日发布通报称，该国近日发现1例猴痘确诊病例</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-17/10750268.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网雅加达12月17日电 印尼教育工作者访华团近日到访中外语言交流合作中心。语合中心副主任于天琪会见代表团，双方就中文教育合作深入座谈并达成共识。" data-title="印尼东努省、巴厘省教育工作者代表团访问语合中心" data-date="12-17 15:18" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-17 15:18</span>
          <span class="news-item-title">印尼东努省、巴厘省教育工作者代表团访问语合中心</span>
          <span class="news-value-point">💡 中新网雅加达12月17日电 印尼教育工作者访华团近日到访中外语言交流合作中心</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-17/10750265.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网首尔12月17日电(金旭 陈艺玲)当地时间17日，韩国两大航空公司大韩航空和韩亚航空正式完成合并程序。" data-title="韩国两大航空公司正式合并" data-date="12-17 15:13" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-17 15:13</span>
          <span class="news-item-title">韩国两大航空公司正式合并</span>
          <span class="news-value-point">💡 中新网首尔12月17日电(金旭 陈艺玲)当地时间17日，韩国两大航空公司大韩航空和韩亚航空正式完成合并程序</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-17/10750257.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网金边12月17日电(张安琪 杨强)12月15日，由中国政府全球发展和南南合作基金支持、中国和平发展基金会实施的柬埔寨绿色可持续发展工程项目在柬埔寨茶胶省举行启动仪式。" data-title="中国和平发展基金会柬埔寨绿色可持续发展工程项目启动" data-date="12-17 15:13" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-17 15:13</span>
          <span class="news-item-title">中国和平发展基金会柬埔寨绿色可持续发展工程项目启动</span>
          <span class="news-value-point">💡 中新网金边12月17日电(张安琪 杨强)12月15日，由中国政府全球发展和南南合作基金支持、中国和平发展基金会实施的柬埔寨绿色可持续发展工程项目…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/17/us/politics/trump-epstein-files-veto-reaction.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="总统的决定遭到了知名民主党和共和党议员的批评，其中许多人发誓要推翻否决。" data-title="Trump’s Veto of Epstein Files Bill Draws Immediate Bipartisan Condemnation" data-date="12-17 14:38" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-17 14:38</span>
          <span class="news-item-title">特朗普否决爱泼斯坦档案法案，立即遭到两党谴责</span>
          <span class="news-item-title-en">Trump’s Veto of Epstein Files Bill Draws Immediate Bipartisan Condemnation</span>
          <span class="news-value-point">💡 总统的决定遭到了知名民主党和共和党议员的批评，其中许多人发誓要推翻否决</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-17/10750283.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月17日电 综合日媒报道，日本执政党自民党与日本维新会17日举行工作磋商，就支持修订“安保三文件”的政府草案达成一致，接下来将分别履行党内程序。日本政府预计于18日在内阁会议上通过新版“安保三文件”。" data-title="日媒：日本政府拟于18日通过新版“安保三文件”" data-date="12-17 14:14" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-17 14:14</span>
          <span class="news-item-title">日媒：日本政府拟于18日通过新版“安保三文件”</span>
          <span class="news-value-point">💡 中新网12月17日电 综合日媒报道，日本执政党自民党与日本维新会17日举行工作磋商，就支持修订“安保三文件”的政府草案达成一致，接下来将分别履行…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-17/10750190.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="国际人士表示，习近平主席在二十国集团领导人第二十一次峰会期间发表的一系列讲话着眼长远，为各国共享发展机遇、实现共同繁荣提供指引和动力。" data-title="视频丨共享机遇 共创繁荣——国际人士高度评价习近平主席在二十国集团领导人第二十一次峰会上的重要讲话" data-date="12-17 13:45" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-17 13:45</span>
          <span class="news-item-title">视频丨共享机遇 共创繁荣——国际人士高度评价习近平主席在二十国集团领导人第二十一次峰会上的重要讲话</span>
          <span class="news-value-point">💡 国际人士表示，习近平主席在二十国集团领导人第二十一次峰会期间发表的一系列讲话着眼长远，为各国共享发展机遇、实现共同繁荣提供指引和动力</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/16/world/canada/carney-trump-china-trade.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="在回顾过去一年时，加拿大总理马克·卡尼表示，他正在努力确保任何一个国家，特别是美国，都不会对加拿大拥有“影响力”。" data-title="Carney, Back From G20 Summit, Says ‘No One Can Tell Us What to Do’" data-date="12-17 08:08" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-17 08:08</span>
          <span class="news-item-title">卡尼从G20峰会归来，表示“没有人能告诉我们该怎么做”</span>
          <span class="news-item-title-en">Carney, Back From G20 Summit, Says ‘No One Can Tell Us What to Do’</span>
          <span class="news-value-point">💡 在回顾过去一年时，加拿大总理马克·卡尼表示，他正在努力确保任何一个国家，特别是美国，都不会对加拿大拥有“影响力”</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/16/us/politics/trump-world-leaders-deference.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="在特朗普总统与G20峰会嘉宾的互动中，出现了一种微妙但显著的变化，许多嘉宾都明确表示，他们认为美国走错了方向。" data-title="World Leaders Push Back on Trump Policies at G20 Summit" data-date="12-17 06:41" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-17 06:41</span>
          <span class="news-item-title">世界各国领导人在G20峰会上对特朗普的政策表示反对</span>
          <span class="news-item-title-en">World Leaders Push Back on Trump Policies at G20 Summit</span>
          <span class="news-value-point">💡 在特朗普总统与G20峰会嘉宾的互动中，出现了一种微妙但显著的变化，许多嘉宾都明确表示，他们认为美国走错了方向</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-17/10750369.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="中新网北京12月17日电 (记者 张素)中国外交部发言人郭嘉昆17日主持例行记者会。会上，有记者就中美元首在美国迈阿密商定推进芯片合作细节提问。" data-title="外交部：中方在美国输华芯片问题上的立场是一贯、明确的" data-date="12-17 15:47" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-17 15:47</span>
          <span class="news-item-title">外交部：中方在美国输华芯片问题上的立场是一贯、明确的</span>
          <span class="news-value-point">💡 中新网北京12月17日电 (记者 张素)中国外交部发言人郭嘉昆17日主持例行记者会</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/043/490.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 17 日消息，Anthropic 今天宣布推出“使用 Claude 登录”（Signing in with Claude）功能，让用户直接使用 Claude 账号注册或登录第三方网站、应用或插件，首批支持 22 款插件。IT之家了解到，这项功能类似“使用 Google 登录”或“使用 Apple 登录”等产品，可以减少重复注册账号、设置密码等操作。该功能目前处于测试阶段，适用于 Free、Pro、Max、Ultra 和 Team 套餐，且仅用于创建账户和登录。开发者可以在 Claude 控制台中创建应用，并按照文档的操作指南，为插件、网站或应用添加 Claude 登录选项。" data-title="对标谷歌、苹果，Anthropic 推出 Claude 一键登录功能" data-date="12-17 15:16" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-17 15:16</span>
          <span class="news-item-title">对标谷歌、苹果，Anthropic 推出 Claude 一键登录功能</span>
          <span class="news-value-point">💡 IT之家 12 月 17 日消息，Anthropic 今天宣布推出“使用 Claude 登录”（Signing in with Claude）功…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/043/489.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 17 日消息，随着 AI 智能体（AI agents）的热度不断攀升，整个行业为这项技术的发展定下了一个宽泛的年度主题：从“概念构思之年”、“实验之年”、“部署之年”，到最近“真正能够处理现实任务之年”。OpenAI 核心产品与平台负责人 Thibault Sottiaux 将明年定义为“精简之年”：尽可能让人们简便地使用智能体 AI。尽管公众对 AI 的担忧依然存在，但 OpenAI 及其他 AI 实验室希望借此策略在 2027 年扩大其客户群。IT之家注意到，在接受 The Verge 采访（当地时间 12 月 16 日发布）时，Sottiaux 表示，OpenAI 的目标是将尽可能多的 ChatGPT 功能整合到一个单一界面中，最近的一步便是合并 ChatGPT 和" data-title="OpenAI 高管定调 2027：AI 智能体进入“精简之年”" data-date="12-17 15:15" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-17 15:15</span>
          <span class="news-item-title">OpenAI 高管定调 2027：AI 智能体进入“精简之年”</span>
          <span class="news-value-point">💡 IT之家 12 月 17 日消息，随着 AI 智能体（AI agents）的热度不断攀升，整个行业为这项技术的发展定下了一个宽泛的年度主题：从“…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-17/10750325.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="中新社上海12月17日电 (记者 许婧 郑莹莹)北京时间12月17日，上海交通大学生命科学技术学院陈海峰教授团队与丹麦哥本哈根大学合作，在国际知名期刊《自然》上发表了新一代生成式深度学习框架IDPFold2，首次在单一AI框架下实现从单个蛋白结构单元到复杂多结构域蛋白及多聚体复合物动态构象的准确预测。" data-title="中外科研团队研发出新一代蛋白质动态结构预测大模型" data-date="12-17 14:57" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-17 14:57</span>
          <span class="news-item-title">中外科研团队研发出新一代蛋白质动态结构预测大模型</span>
          <span class="news-value-point">💡 中新社上海12月17日电 (记者 许婧 郑莹莹)北京时间12月17日，上海交通大学生命科学技术学院陈海峰教授团队与丹麦哥本哈根大学合作，在国际知…</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cw0744k81vmgo/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="keji" data-summary="在上周一场美国国会机密听证会中，辉达黄仁勋坦承，发生婚外性关系的数量超出先前说法，涉及多国女性，包含一名台湾女性。该公司与芯片出口监管问题也再度受质疑。" data-title="Nvidia黄仁勋国会承认与更多外籍人士有过性关系，包含一名台湾女性" data-date="12-17 14:51" data-source="BBC">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-17 14:51</span>
          <span class="news-item-title">Nvidia黄仁勋国会承认与更多外籍人士有过性关系，包含一名台湾女性</span>
          <span class="news-value-point">💡 在上周一场美国国会机密听证会中，辉达黄仁勋坦承，发生婚外性关系的数量超出先前说法，涉及多国女性，包含一名台湾女性</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/c6y977q330z3o/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="keji" data-summary="Google亦表示，即使学校禁止使用人工智能，仍可继续使用其搜索引擎。这是Google对11月公布的决定作出重大逆转。" data-title="Google被指向儿童及学校“强推”人工智能工具  将付破纪录10亿美元和解" data-date="12-17 14:38" data-source="BBC">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-17 14:38</span>
          <span class="news-item-title">Google被指向儿童及学校“强推”人工智能工具  将付破纪录10亿美元和解</span>
          <span class="news-value-point">💡 Google亦表示，即使学校禁止使用人工智能，仍可继续使用其搜索引擎</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/16/metas-muse-can-now-make-images-and-videos-so-brace-for-holiday-ai-slop/" target="_blank" rel="noopener" data-cat="keji" data-summary="Meta的Muse智能体用户现在可以生成图像和视频，并在社交媒体巨头的各种应用程序中分享。" data-title="Meta’s Muse can now make images and videos, so brace for holiday AI slop" data-date="12-17 09:09" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-17 09:09</span>
          <span class="news-item-title">Meta的Muse现在可以制作图像和视频了，所以请做好准备迎接假期AI垃圾</span>
          <span class="news-item-title-en">Meta’s Muse can now make images and videos, so brace for holiday AI slop</span>
          <span class="news-value-point">💡 Meta的Muse智能体用户现在可以生成图像和视频，并在社交媒体巨头的各种应用程序中分享</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/16/former-ai-researchers-allege-openai-and-anthropic-bent-safety-standards-to-stay-competitive/" target="_blank" rel="noopener" data-cat="keji" data-summary="OpenAI和Anthropic前研究人员的宣誓证词引发了人们的疑问：商业压力、员工的经济激励以及激烈的竞争是否会削弱这些公司监管自身人工智能安全实践的能力。" data-title="Former AI researchers allege OpenAI and Anthropic bent safety standards to stay competitive" data-date="12-17 08:21" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-17 08:21</span>
          <span class="news-item-title">前人工智能研究人员指控OpenAI和Anthropic为了保持竞争力而降低安全标准</span>
          <span class="news-item-title-en">Former AI researchers allege OpenAI and Anthropic bent safety standards to stay competitive</span>
          <span class="news-value-point">💡 OpenAI和Anthropic前研究人员的宣誓证词引发了人们的疑问：商业压力、员工的经济激励以及激烈的竞争是否会削弱这些公司监管自身人工智能安…</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/16/state-ags-say-they-dont-need-new-laws-to-rein-in-frontier-ai/" target="_blank" rel="noopener" data-cat="keji" data-summary="四位州总检察长正在援引长期存在的过失、公共滋扰和其他法律，以阻止潜在的危险前沿人工智能开发，而不是等待立法者通过新的安全立法。" data-title="State AGs say they don’t need new laws to rein in frontier AI" data-date="12-17 04:48" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-17 04:48</span>
          <span class="news-item-title">各州总检察长表示，他们不需要新法律来约束前沿人工智能</span>
          <span class="news-item-title-en">State AGs say they don’t need new laws to rein in frontier AI</span>
          <span class="news-value-point">💡 四位州总检察长正在援引长期存在的过失、公共滋扰和其他法律，以阻止潜在的危险前沿人工智能开发，而不是等待立法者通过新的安全立法</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/16/nvidia-ceo-jensen-huangs-affair-with-alleged-chinese-spy-a-timeline/" target="_blank" rel="noopener" data-cat="keji" data-summary="这是我们对英伟达联合创始人兼首席执行官黄仁勋辞职和复职以来所发生事件的最新时间表。" data-title="The unfolding Jensen Huang scandal: a timeline" data-date="12-17 04:40" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-17 04:40</span>
          <span class="news-item-title">正在发酵的黄仁勋丑闻：时间线</span>
          <span class="news-item-title-en">The unfolding Jensen Huang scandal: a timeline</span>
          <span class="news-value-point">💡 这是我们对英伟达联合创始人兼首席执行官黄仁勋辞职和复职以来所发生事件的最新时间表</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/cpus/core-ultra-7-4850k-tops-270k-plus-by-10-percent-in-leaked-multi-core-test-yet-core-ultra-5-4650kf-sample-stumbles" target="_blank" rel="noopener" data-cat="keji" data-summary="泄露的多核基准测试显示，英特尔的酷睿Ultra 7 4850K比酷睿Ultra 7 270K Plus高出10%，而早期的酷睿Ultra 5 4650KF样品则落后。" data-title="Intel&#39;s upcoming Nova Lake Core Ultra 7 4850K beats last-gen flagship 270K Plus by 10% in leaked multi-core test" data-date="12-17 04:30" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-17 04:30</span>
          <span class="news-item-title">英特尔即将推出的 Nova Lake Core Ultra 7 4850K 在泄露的多核测试中比上一代旗舰产品 270K Plus 高出 10%</span>
          <span class="news-item-title-en">Intel's upcoming Nova Lake Core Ultra 7 4850K beats last-gen flagship 270K Plus by 10% in leaked multi-core test</span>
          <span class="news-value-point">💡 泄露的多核基准测试显示，英特尔的酷睿Ultra 7 4850K比酷睿Ultra 7 270K Plus高出10%，而早期的酷睿Ultra 5 4…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/16/nyregion/nvidia-investigation-jensen-huang-ai-attorney-general.html" target="_blank" rel="noopener" data-cat="keji" data-summary="莱蒂蒂亚·詹姆斯（Letitia James）的办公室正在调查该公司董事会对其首席执行官与一位与中国政府有联系的女商人之间关系所知悉的情况。" data-title="Letitia James, NY Attorney General, Opens Nvidia Investigation" data-date="12-17 04:24" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-17 04:24</span>
          <span class="news-item-title">纽约州总检察长莱蒂蒂亚·詹姆斯（Letitia James）对英伟达展开调查</span>
          <span class="news-item-title-en">Letitia James, NY Attorney General, Opens Nvidia Investigation</span>
          <span class="news-value-point">💡 莱蒂蒂亚·詹姆斯（Letitia James）的办公室正在调查该公司董事会对其首席执行官与一位与中国政府有联系的女商人之间关系所知悉的情况</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/data-centers/toronto-passes-1-year-ban-on-ai-data-centers-following-concerns-about-electricity-bills-noise-among-others-city-council-votes-22-2-in-favor-of-temporary-moratorium" target="_blank" rel="noopener" data-cat="keji" data-summary="加拿大最大的城市通过了一项为期一年的暂停令，暂停建设面积超过5.4万平方英尺的数据中心。" data-title="Toronto passes 1-year ban on AI data centers following concerns about electricity bills, noise, among others" data-date="12-17 04:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-17 04:00</span>
          <span class="news-item-title">多伦多因对电费、噪音等问题的担忧，通过了对人工智能数据中心为期一年的禁令</span>
          <span class="news-item-title-en">Toronto passes 1-year ban on AI data centers following concerns about electricity bills, noise, among others</span>
          <span class="news-value-point">💡 加拿大最大的城市通过了一项为期一年的暂停令，暂停建设面积超过5.4万平方英尺的数据中心</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/ai-artificial-intelligence/1057612/meta-ray-ban-ai-glasses-muse" target="_blank" rel="noopener" data-cat="keji" data-summary="Meta正开始在美国的AI智能眼镜上推出Muse，作为一项测试版功能，让用户能够通过Muse的名字唤醒眼镜。Meta表示，您可以在兼容的眼镜上使用该功能，例如为某件商品设置促销提醒。" data-title="You can talk to Muse on Meta’s AI smart glasses now" data-date="12-17 02:30" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-17 02:30</span>
          <span class="news-item-title">您现在可以通过Meta的AI智能眼镜与Muse交谈</span>
          <span class="news-item-title-en">You can talk to Muse on Meta’s AI smart glasses now</span>
          <span class="news-value-point">💡 Meta正开始在美国的AI智能眼镜上推出Muse，作为一项测试版功能，让用户能够通过Muse的名字唤醒眼镜</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/16/google-will-let-schools-switch-off-ai-in-search-after-1b-ftc-settlement/" target="_blank" rel="noopener" data-cat="keji" data-summary="谷歌此前曾表示，人工智能与搜索的整合过于紧密，以至于学校无法在不失去搜索访问权限的情况下禁用人工智能功能。" data-title="Google will let schools switch off AI in Search after $1B FTC settlement" data-date="12-17 01:39" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-17 01:39</span>
          <span class="news-item-title">在与联邦贸易委员会达成10亿美元和解后，谷歌将允许学校在搜索中关闭人工智能功能</span>
          <span class="news-item-title-en">Google will let schools switch off AI in Search after $1B FTC settlement</span>
          <span class="news-value-point">💡 谷歌此前曾表示，人工智能与搜索的整合过于紧密，以至于学校无法在不失去搜索访问权限的情况下禁用人工智能功能</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/12476234/transfer-centre-live-football-transfer-news-updates-and-rumours" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Transfer Centre LIVE! Barcelona&#39;s Balde discusses future amid Man Utd links" data-title="Transfer Centre LIVE! Barcelona&#39;s Balde discusses future amid Man Utd links" data-date="12-17 15:40" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-17 15:40</span>
          <span class="news-item-title">转会中心直播！巴塞罗那的巴尔德在与曼联传出绯闻之际谈论自己的未来</span>
          <span class="news-item-title-en">Transfer Centre LIVE! Barcelona's Balde discusses future amid Man Utd links</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13624655/trey-nyoni-could-be-liverpools-no-6-for-next-decade-after-outstanding-performance-vs-bournemouth-says-jamie-redknapp" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="杰米·雷德克纳普认为，特雷·尼奥尼已经在利物浦的中场变得“几乎不可或缺”，并预测这位少年将在未来十年成为俱乐部的6号球员。" data-title="Redknapp: Nyoni could be Liverpool&#39;s No 6 for next decade" data-date="12-17 07:11" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-17 07:11</span>
          <span class="news-item-title">雷德克纳普：尼奥尼可能是利物浦未来十年的6号球员</span>
          <span class="news-item-title-en">Redknapp: Nyoni could be Liverpool's No 6 for next decade</span>
          <span class="news-value-point">💡 杰米·雷德克纳普认为，特雷·尼奥尼已经在利物浦的中场变得“几乎不可或缺”，并预测这位少年将在未来十年成为俱乐部的6号球员</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13624651/xxxx-paper-talk" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="周四报纸的热门报道和转移谣言..." data-title="Papers: Man Utd make Dortmund defender prime January target" data-date="12-17 07:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-17 07:00</span>
          <span class="news-item-title">媒体报道：曼联将多特蒙德后卫视为1月引援首选目标</span>
          <span class="news-item-title-en">Papers: Man Utd make Dortmund defender prime January target</span>
          <span class="news-value-point">💡 周四报纸的热门报道和转移谣言...</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13624651/xxxx-paper-talk" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="周四报纸的热门报道和转移谣言..." data-title="Papers: Man Utd make Dortmund defender prime January target" data-date="12-17 07:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-17 07:00</span>
          <span class="news-item-title">媒体报道：曼联将多特蒙德后卫视为1月引援首选目标</span>
          <span class="news-item-title-en">Papers: Man Utd make Dortmund defender prime January target</span>
          <span class="news-value-point">💡 周四报纸的热门报道和转移谣言...</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/manchester-city-women-vs-austria-wien-women/report/578280" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="尽管在乔伊球场以 3-0 战胜奥地利维也纳，曼城仍跌入女子欧冠附加赛，争夺八强席位。" data-title="Man City drop into WCL play-offs despite Austria Wien victory" data-date="12-17 06:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-17 06:00</span>
          <span class="news-item-title">曼城尽管战胜奥地利维也纳，仍跌入欧冠附加赛</span>
          <span class="news-item-title-en">Man City drop into WCL play-offs despite Austria Wien victory</span>
          <span class="news-value-point">💡 尽管在乔伊球场以 3-0 战胜奥地利维也纳，曼城仍跌入女子欧冠附加赛，争夺八强席位</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/oud-heverlee-leuven-ladies-vs-chelsea-women/report/578281" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="切尔西在客场以 4-0 大胜 OH 鲁汶，锁定女子欧冠四分之一决赛席位，并在联赛阶段排名中位列第三。" data-title="Chelsea emphatically secure WCL quarters spot with big win in Belgium" data-date="12-17 06:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-17 06:00</span>
          <span class="news-item-title">切尔西在比利时大胜，稳稳锁定女足欧冠四强席位</span>
          <span class="news-item-title-en">Chelsea emphatically secure WCL quarters spot with big win in Belgium</span>
          <span class="news-value-point">💡 切尔西在客场以 4-0 大胜 OH 鲁汶，锁定女子欧冠四分之一决赛席位，并在联赛阶段排名中位列第三</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025501/liverpool-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Liverpool latest: Munoz can make difference up top, says Iraola" data-title="Liverpool latest: Munoz can make difference up top, says Iraola" data-date="12-17 06:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-17 06:00</span>
          <span class="news-item-title">利物浦最新消息：伊拉奥拉表示，穆尼奥斯可以在前锋线上发挥作用</span>
          <span class="news-item-title-en">Liverpool latest: Munoz can make difference up top, says Iraola</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/liverpool-vs-bournemouth/report/579050" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在卡拉宝杯四分之一决赛中，利物浦的年轻球员在安菲尔德以 4-2 的精彩比分战胜伯恩茅斯，维克托·穆尼奥斯梅开二度。" data-title="Munoz scores twice to help Liverpool into Carabao Cup semi" data-date="12-17 05:57" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-17 05:57</span>
          <span class="news-item-title">穆尼奥斯梅开二度，帮助利物浦晋级卡拉宝杯半决赛</span>
          <span class="news-item-title-en">Munoz scores twice to help Liverpool into Carabao Cup semi</span>
          <span class="news-value-point">💡 在卡拉宝杯四分之一决赛中，利物浦的年轻球员在安菲尔德以 4-2 的精彩比分战胜伯恩茅斯，维克托·穆尼奥斯梅开二度</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13279298/crystal-palace-transfers-latest-news-rumours-and-gossip-live-updates-goals-and-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Palace latest: Have Eagles gained edge over Sunderland in battle of strugglers?" data-title="Palace latest: Have Eagles gained edge over Sunderland in battle of strugglers?" data-date="12-17 05:40" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-17 05:40</span>
          <span class="news-item-title">水晶宫最新消息：在保级球队的对决中，老鹰队是否在桑德兰队面前占据了上风？</span>
          <span class="news-item-title-en">Palace latest: Have Eagles gained edge over Sunderland in battle of strugglers?</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/crystal-palace-vs-sunderland/report/579048" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="水晶宫凭借昆滕·廷伯的精彩进球以 1-0 战胜桑德兰，首次挺进卡拉宝杯半决赛，这是他们自 9 月以来首次取得连胜。" data-title="Timber stunner sends Palace past Sunderland into Carabao Cup semis" data-date="12-17 05:36" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-17 05:36</span>
          <span class="news-item-title">蒂姆伯的绝杀进球助水晶宫淘汰桑德兰，晋级卡拉宝杯半决赛</span>
          <span class="news-item-title-en">Timber stunner sends Palace past Sunderland into Carabao Cup semis</span>
          <span class="news-value-point">💡 水晶宫凭借昆滕·廷伯的精彩进球以 1-0 战胜桑德兰，首次挺进卡拉宝杯半决赛，这是他们自 9 月以来首次取得连胜</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/inter-milan-women-vs-arsenal-women/live/578279" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="WCL LIVE! Arsenal 4-0 up, Chelsea and Man City winning and heading to knockouts" data-title="WCL LIVE! Arsenal 4-0 up, Chelsea and Man City winning and heading to knockouts" data-date="12-17 03:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-17 03:00</span>
          <span class="news-item-title">WCL 直播！阿森纳 4-0 领先，切尔西和曼城获胜并晋级淘汰赛</span>
          <span class="news-item-title-en">WCL LIVE! Arsenal 4-0 up, Chelsea and Man City winning and heading to knockouts</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/crystal-palace-vs-sunderland/live/579048" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Timber fires Palace in front vs Sunderland LIVE!" data-title="Timber fires Palace in front vs Sunderland LIVE!" data-date="12-17 02:13" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-17 02:13</span>
          <span class="news-item-title">蒂姆伯点燃战火，水晶宫主场迎战桑德兰，直播！</span>
          <span class="news-item-title-en">Timber fires Palace in front vs Sunderland LIVE!</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13593363/man-city-charges-latest-live-updates-appeal-news-and-reaction-after-guilty-verdict-from-independent-commission" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Burnham speaks to Man City chairman at G20 Summit" data-title="Burnham speaks to Man City chairman at G20 Summit" data-date="12-17 02:03" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-17 02:03</span>
          <span class="news-item-title">伯恩汉姆在G20峰会上与曼城主席交谈</span>
          <span class="news-item-title-en">Burnham speaks to Man City chairman at G20 Summit</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13624523/matheus-cunha-confidence-issues-behind-man-utds-nightmare-season-but-we-can-win-at-arsenal" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼联前锋马蒂乌斯·库尼亚认为，自我怀疑是俱乐部本赛季噩梦般表现的幕后原因，但他坚持认为，他们“完全有能力”在周日于酋酋球场击败英超领头羊阿森纳。" data-title="Cunha: Mindset is holding Man Utd back - but we can beat Arsenal" data-date="12-17 00:20" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-17 00:20</span>
          <span class="news-item-title">昆哈：心态正在拖曼联的后腿，但我们能击败阿森纳</span>
          <span class="news-item-title-en">Cunha: Mindset is holding Man Utd back - but we can beat Arsenal</span>
          <span class="news-value-point">💡 曼联前锋马蒂乌斯·库尼亚认为，自我怀疑是俱乐部本赛季噩梦般表现的幕后原因，但他坚持认为，他们“完全有能力”在周日于酋酋球场击败英超领头羊阿森纳</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13624523/matheus-cunha-confidence-issues-behind-man-utds-nightmare-season-but-we-can-win-at-arsenal" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼联前锋马蒂乌斯·库尼亚认为，自我怀疑是俱乐部本赛季噩梦般表现的幕后原因，但他坚持认为，他们“完全有能力”在周日于酋酋球场击败英超领头羊阿森纳。" data-title="Cunha: Mindset is holding Man Utd back - but we can beat Arsenal" data-date="12-17 00:20" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-17 00:20</span>
          <span class="news-item-title">昆哈：心态正在拖曼联的后腿，但我们能击败阿森纳</span>
          <span class="news-item-title-en">Cunha: Mindset is holding Man Utd back - but we can beat Arsenal</span>
          <span class="news-value-point">💡 曼联前锋马蒂乌斯·库尼亚认为，自我怀疑是俱乐部本赛季噩梦般表现的幕后原因，但他坚持认为，他们“完全有能力”在周日于酋酋球场击败英超领头羊阿森纳</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.nytimes.com/2026/12/16/us/politics/congress-air-safety-bill.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="该法案是在华盛顿郊外发生致命空中撞机事故近两年后出台的，旨在通过新的技术和风险 Mitigation 标准来降低类似事故发生的可能性。" data-title="Congress Passes Air Traffic Safety Bill to Prevent Midair Collisions" data-date="12-17 15:37" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-17 15:37</span>
          <span class="news-item-title">国会通过《空中交通安全法案》，以防止空中碰撞</span>
          <span class="news-item-title-en">Congress Passes Air Traffic Safety Bill to Prevent Midair Collisions</span>
          <span class="news-value-point">💡 该法案是在华盛顿郊外发生致命空中撞机事故近两年后出台的，旨在通过新的技术和风险 Mitigation 标准来降低类似事故发生的可能性</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/16/us/politics/trump-epstein-bill.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="该措施将迫使当局公布杰弗里·爱泼斯坦（Jeffrey Epstein）调查的新档案。立法者誓言迅速否决该否决。" data-title="Trump Announces Veto of Epstein Files Bill Minutes Before It Was to Become Law" data-date="12-17 15:25" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-17 15:25</span>
          <span class="news-item-title">特朗普在《爱泼斯坦档案法案》即将成为法律前几分钟宣布否决该法案</span>
          <span class="news-item-title-en">Trump Announces Veto of Epstein Files Bill Minutes Before It Was to Become Law</span>
          <span class="news-value-point">💡 该措施将迫使当局公布杰弗里·爱泼斯坦（Jeffrey Epstein）调查的新档案</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-17/10750342.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网重庆12月17日电 题：Z世代创客探访重庆古今之美：川江号子寻文脉 潮舞之中见活力" data-title="Z世代创客探访重庆古今之美：川江号子寻文脉 潮舞之中见活力" data-date="12-17 15:25" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-17 15:25</span>
          <span class="news-item-title">Z世代创客探访重庆古今之美：川江号子寻文脉 潮舞之中见活力</span>
          <span class="news-value-point">💡 中新网重庆12月17日电 题：Z世代创客探访重庆古今之美：川江号子寻文脉 潮舞之中见活力</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-17/10750317.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网首尔12月17日电(记者 金旭)据韩国教育部17日消息，在11月举行的2027学年度大学修学能力考试(即韩国高考)中，6名使用智能设备作弊被查的考生将被禁考10年。" data-title="韩国6名高考作弊考生被禁考十年" data-date="12-17 15:19" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-17 15:19</span>
          <span class="news-item-title">韩国6名高考作弊考生被禁考十年</span>
          <span class="news-value-point">💡 中新网首尔12月17日电(记者 金旭)据韩国教育部17日消息，在11月举行的2027学年度大学修学能力考试(即韩国高考)中，6名使用智能设备作弊…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/043/491.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 17 日消息，知名众筹游戏《星际公民》(Star Citizen) 衍生的第一视角科幻题材单人动作冒险游戏《42 中队》(Squadron 42) 现已正式宣布将于 2027 年 6 月 30 日发行。在《42 中队》中，玩家将以新兵身份加入 UEE 海军，成为作战行动的核心人物，与船员战友共同生活、协同工作、抗击敌人。根据 Steam 平台介绍，《42 中队》最低需求 4 核现代 CPU（至少 Sandy Bridge 或 Bulldozer）、8GB 显存 DX 11.1 显卡、16GB 内存、200GB 可用存储空间，系统应搭载固态硬盘。" data-title="《星际公民》衍生单人动作冒险游戏《42 中队》定档 2027 年 6 月 30 日发行" data-date="12-17 15:16" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-17 15:16</span>
          <span class="news-item-title">《星际公民》衍生单人动作冒险游戏《42 中队》定档 2027 年 6 月 30 日发行</span>
          <span class="news-value-point">💡 IT之家 12 月 17 日消息，知名众筹游戏《星际公民》(Star Citizen) 衍生的第一视角科幻题材单人动作冒险游戏《42 中队》(S…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/043/486.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 17 日消息，新海诚作品官网今天（12 月 17 日）发布公告，正式公开全新动画电影《窗》（暂译：《窗》），预计于 2027 年上映。IT之家附上官方微博内容如下：新海诚导演时隔 5 年最新作品‘窗’（暂译：《窗》）预计 2027 年日本上映！先行海报和主角配音演员公开。还有一封信来自新海诚导演写给海外粉丝们的信。敬请期待！■CREDIT作品名：‘窗’（暂译：《窗》）原作・脚本・导演：新海诚配音：稻垣来泉出品：“窗”制作委员会制作：CoMix Wave Films发行：东宝© 2027 “Window between us” Film Partners消息称本片由新海诚一人包办原作、编剧与导演工作。自《你的名字。》（2016）、《天气之子》（2019）和《铃芽之旅》（20" data-title="“壁纸狂魔”回归：新海诚时隔 5 年官宣新电影《窗》，定档 2027 年" data-date="12-17 15:07" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-17 15:07</span>
          <span class="news-item-title">“壁纸狂魔”回归：新海诚时隔 5 年官宣新电影《窗》，定档 2027 年</span>
          <span class="news-value-point">💡 IT之家 12 月 17 日消息，新海诚作品官网今天（12 月 17 日）发布公告，正式公开全新动画电影《窗》（暂译：《窗》），预计于 2027…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/043/485.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 17 日消息，雪铁龙 2CV 概念车 9 月首秀时，凭借主打复古风格的造型吸引了不少关注。早在概念车发布之初，雪铁龙设计负责人就透露，量产版与概念车会非常相似。据英媒 Autocar 当地时间 16 日报道，雪铁龙前瞻设计负责人安托万 · 加约-德雷冯在接受采访时披露，2CV 概念车与量产车有八九分相似。雪铁龙不希望消费者爱上概念车，等到量产车问世时却发现两者大相径庭，公司也不想给消费者开空头支票，而这也是 2CV 概念车的造型“并不十分夸张”的原因。“2CV 概念车有点特殊。放在 10 年前，我们可能会设计出一辆造型相当疯狂的概念车，但 2CV 不一样。我们希望 2CV 能原样量产，所以没必要为了标新立异就把设计做得很夸张。”雪铁龙希望量产版尽可能还原概念车的设计，但要" data-title="“一代经典”雪铁龙 2CV 电动化复活，高管确认量产版将与概念车“有八九分像”" data-date="12-17 15:07" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-17 15:07</span>
          <span class="news-item-title">“一代经典”雪铁龙 2CV 电动化复活，高管确认量产版将与概念车“有八九分像”</span>
          <span class="news-value-point">💡 IT之家 12 月 17 日消息，雪铁龙 2CV 概念车 9 月首秀时，凭借主打复古风格的造型吸引了不少关注</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/043/483.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 17 日消息，微软更新了 KB5135566 官方页面，确认部分 Win11 设备在安装 2026 年 12 月安全更新时，确实存在进度达到 99% 后报错（0x800f081f）的问题。微软表示，这一问题可能与此前安装的 10 月可选预览更新 KB5127936 有关，并于当地时间 12 月 16 日将该问题的状态从“正在调查”调整为“已缓解”。根据微软官方说明，受影响的系统版本包括 Windows 11 24H2、25H2 和 26H2。针对这一问题，微软已通过 Windows Update 启动自动修复流程，以便后续顺利安装更新。如果用户电脑没有自动完成修复，用户也可以通过 Windows 11 自带的系统恢复功能手动处理。IT之家附具体操作步骤：打开“设置” →" data-title="Win11 更新卡在 99% 报错：微软已启用自动修复，24H2、25H2、26H2 受影响" data-date="12-17 15:06" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-17 15:06</span>
          <span class="news-item-title">Win11 更新卡在 99% 报错：微软已启用自动修复，24H2、25H2、26H2 受影响</span>
          <span class="news-value-point">💡 IT之家 12 月 17 日消息，微软更新了 KB5135566 官方页面，确认部分 Win11 设备在安装 2026 年 12 月安全更新时，…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/043/478.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 17 日消息，据韩媒 The Elec 今天报道，三星电子正在开发 Galaxy Z TriFold 2 三折叠手机，该机最早计划使用类似华为 Mate XT 的“Z 字型”折叠结构，但最终决定沿用现有双内折方案，即屏幕两侧均向内折叠。据业内人士透露，三星电子正在为 Galaxy Z TriFold 2 设计更宽、更矮的内屏，屏幕对角线长度也将小幅增加。作为参考，一代机型的内屏为 10 英寸，分辨率为 2160 × 1584。IT之家从原报道获悉，三星在开发二代机型时，对现有双内折方案和 Z 字形折叠方案进行了评估，考虑到零部件开发难度和耐用性，三星最终选择了沿用现有方案。一位业内人士表示：“由于 Z 字形结构需要一侧向内折叠、另一侧向外折叠，因此开发难度高于现有方案。”" data-title="消息称三星 Galaxy Z TriFold 2 三折叠手机放弃“Z 字型”折叠设计，屏幕尺寸进一步增大" data-date="12-17 15:04" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-17 15:04</span>
          <span class="news-item-title">消息称三星 Galaxy Z TriFold 2 三折叠手机放弃“Z 字型”折叠设计，屏幕尺寸进一步增大</span>
          <span class="news-value-point">💡 IT之家 12 月 17 日消息，据韩媒 The Elec 今天报道，三星电子正在开发 Galaxy Z TriFold 2 三折叠手机，该机最…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/darts/news/12040/13622251/peter-wright-ready-to-prove-doubters-wrong-vs-henry-coates-at-world-darts-championship-i-will-win-a-third-world-title" target="_blank" rel="noopener" data-cat="zonghe" data-summary="在很多人看来，彼得·赖特在世界飞镖锦标赛第一轮对阵亨利·科茨的比赛中处于下风，但“蛇咬”将非常乐意证明怀疑者是错误的。" data-title="Wright ready to prove doubters wrong vs Coates at Worlds" data-date="12-17 15:00" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-17 15:00</span>
          <span class="news-item-title">莱特准备在世锦赛上对阵科茨，向怀疑者证明他们是错的</span>
          <span class="news-item-title-en">Wright ready to prove doubters wrong vs Coates at Worlds</span>
          <span class="news-value-point">💡 在很多人看来，彼得·赖特在世界飞镖锦标赛第一轮对阵亨利·科茨的比赛中处于下风，但“蛇咬”将非常乐意证明怀疑者是错误的</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/cricket/live-blog/12040/13624486/south-africa-vs-england-first-test-live-cricket-score-commentary-video-and-analysis-as-joe-roots-side-play-at-wanderers-in-johannesburg" target="_blank" rel="noopener" data-cat="zonghe" data-summary="England bat first vs South Africa as Tribe debuts with Smith ill LIVE!" data-title="England bat first vs South Africa as Tribe debuts with Smith ill LIVE!" data-date="12-17 14:55" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-17 14:55</span>
          <span class="news-item-title">英格兰对阵南斯拉夫先发制人，Tribe首次亮相，史密斯生病，直播！</span>
          <span class="news-item-title-en">England bat first vs South Africa as Tribe debuts with Smith ill LIVE!</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-17/10750321.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="看着新鲜却暗藏隐患 热度不小但少有惊艳产品" data-title="看着新鲜却难有惊艳产品，AI硬件何时才能“真香”？" data-date="12-17 14:46" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-17 14:46</span>
          <span class="news-item-title">看着新鲜却难有惊艳产品，AI硬件何时才能“真香”？</span>
          <span class="news-value-point">💡 看着新鲜却暗藏隐患 热度不小但少有惊艳产品</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/c5m2ll9xx4rlo/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Meta与美国多数州达成180亿美元天价和解后，针对青少年用户推出许多新设定，包括“停止滑动”提醒与家长掌控动态顺序，并呼吁其他社交平台跟进。" data-title="“停止滑动”：Meta支付180亿美元和解金后，推出首波青少年保护措施" data-date="12-17 14:45" data-source="BBC">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-17 14:45</span>
          <span class="news-item-title">“停止滑动”：Meta支付180亿美元和解金后，推出首波青少年保护措施</span>
          <span class="news-value-point">💡 Meta与美国多数州达成180亿美元天价和解后，针对青少年用户推出许多新设定，包括“停止滑动”提醒与家长掌控动态顺序，并呼吁其他社交平台跟进</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-17/10750316.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网成都12月17日电 (韩金雨)17日，四川省政府新闻办举行“万千气象看四川·开局向新见行动”系列主题新闻发布会，介绍建设更高水平平安四川、法治四川的举措成效。四川省公安厅常务副厅长高展在发布会上透露，今年1月至11月，全省刑事、治安案件立案数同比分别下降20.6%、5.2%，破案数同比上升16%、31%，为全省高质量发展营造了安全稳定的政治社会环境。" data-title="四川：今年1月至11月 全省刑事、治安案件立案数双降" data-date="12-17 14:45" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-17 14:45</span>
          <span class="news-item-title">四川：今年1月至11月 全省刑事、治安案件立案数双降</span>
          <span class="news-value-point">💡 中新网成都12月17日电 (韩金雨)17日，四川省政府新闻办举行“万千气象看四川·开局向新见行动”系列主题新闻发布会，介绍建设更高水平平安四川、…</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/ckge339501dvo/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zonghe" data-summary="许多人表示，在没有对食物的强烈渴望下，他们的重心便转向了家庭；但也有人坦言，若圣诞节少了尽情享乐的环节，感觉会有些奇怪。" data-title="“身体在说不”：减肥针如何改变圣诞节" data-date="12-17 14:43" data-source="BBC">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-17 14:43</span>
          <span class="news-item-title">“身体在说不”：减肥针如何改变圣诞节</span>
          <span class="news-value-point">💡 许多人表示，在没有对食物的强烈渴望下，他们的重心便转向了家庭</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-17 15:51（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
