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
      <span>2026-12-02 02:13 抓取更新</span>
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
        <span class="channel-count">59</span>
      </button>
      <button class="channel-btn" onclick="filterNewsChannel('shizheng', this)">
        <span>🏛️ 时政与国际</span>
        <span class="channel-count">14</span>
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
  <div class="ov-item"><span class="ov-num">59</span><span class="ov-label">今日动态</span></div>
  <div class="ov-item"><span class="ov-num">9</span><span class="ov-label">独立信源</span></div>
  <div class="ov-item"><span class="ov-num">4</span><span class="ov-label">覆盖频道</span></div>
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×14 · 天空体育×14</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.nytimes.com/2026/12/01/world/middleeast/eisenkot-coalition-forming-new-government.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="Gadi Eisenkot said he had struck coalition agreements with parties opposed to Prime Minister Benjamin Netanyahu. A vote and a transition of power could come within days." data-title="Israel’s Eisenkot Poised to Form New Government Without Netanyahu" data-date="12-02 01:44" data-source="纽约时报">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
        <span class="hero-featured-date">🕒 12-02 01:44</span>
      </div>
      <h2 class="hero-featured-title">Israel’s Eisenkot Poised to Form New Government Without Netanyahu</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.tomshardware.com/laptops/gaming-laptops/this-sub-usd900-asus-v16-gaming-laptop-packs-an-rtx-5050-gpu-along-with-a-vibrant-16-inch-144hz-display-still-usd750-off-at-best-buy" target="_blank" rel="noopener" data-cat="keji" data-summary="Grab a budget gaming laptop with an Nvidia RTX 5050 GPU for less than $900." data-title="This sub-$900 Asus V16 gaming laptop packs an RTX 5050 GPU along with a vibrant 16-inch 144Hz display" data-date="12-02 01:50" data-source="Tom's Hardware">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
      </div>
      <p class="hero-sub-title">This sub-$900 Asus V16 gaming laptop packs an RTX 5050 GPU along with a vibrant 16-inch 144Hz display</p>
    </a>
    <a class="hero-sub-card" href="https://www.bbc.co.uk/sport/football/articles/c6gm3ny71ydxo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Chelsea manager Xabi Alonso says their fans are &quot;entitled to those reactions&quot; after booing Wesley Fofana during Friday&#39;s loss at Nottingham Forest." data-title="Chelsea fans &#39;entitled&#39; to boo Fofana, says boss Alonso" data-date="12-02 01:19" data-source="BBC">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-bbc">🇬🇧 BBC</span>
      </div>
      <p class="hero-sub-title">Chelsea fans 'entitled' to boo Fofana, says boss Alonso</p>
    </a>
    <a class="hero-sub-card" href="https://www.nytimes.com/2026/12/01/movies/michael-caine-dead.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="He rose from poverty to become a star in films like “Alfie,” “Hannah and Her Sisters” and three Batman pictures, and won two Academy Awards." data-title="Michael Caine Dies: Oscar-Winning Actor Appeared in More Than 100 Films" data-date="12-02 01:58" data-source="纽约时报">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
      </div>
      <p class="hero-sub-title">Michael Caine Dies: Oscar-Winning Actor Appeared in More Than 100 Films</p>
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
        <a class="news-item" href="https://www.nytimes.com/2026/12/01/world/middleeast/eisenkot-coalition-forming-new-government.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="Gadi Eisenkot said he had struck coalition agreements with parties opposed to Prime Minister Benjamin Netanyahu. A vote and a transition of power could come within days." data-title="Israel’s Eisenkot Poised to Form New Government Without Netanyahu" data-date="12-02 01:44" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-02 01:44</span>
          <span class="news-item-title">Israel’s Eisenkot Poised to Form New Government Without Netanyahu</span>
          <span class="news-value-point">💡 Gadi Eisenkot said he had struck coalition agreements with parties oppos…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/01/us/politics/schumer-van-hollen-senate-majority-leader-contest.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="Senator Chuck Schumer, the longtime party leader, beat Senator Chris Van Hollen, who was backed by progressives, in a contest that exposed Democratic divides." data-title="Chuck Schumer Elected Senate Majority Leader, Defeating Chris Van Hollen" data-date="12-02 01:34" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-02 01:34</span>
          <span class="news-item-title">Chuck Schumer Elected Senate Majority Leader, Defeating Chris Van Hollen</span>
          <span class="news-value-point">💡 Senator Chuck Schumer, the longtime party leader, beat Senator Chris Van…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-02/10741045.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="12月1日，我国申报的“中餐——中国人关于食物烹饪及享用的知识和实践”在福建厦门召开的联合国教科文组织保护非物质文化遗产政府间委员会第21届常会上通过评审，列入联合国教科文组织人类非物质文化遗产代表作名录。至此，中国共有46个项目列入联合国教科文组织非物质文化遗产名录、名册。" data-title="“中餐”申遗成功！" data-date="12-02 01:13" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-02 01:13</span>
          <span class="news-item-title">“中餐”申遗成功！</span>
          <span class="news-value-point">💡 12月1日，我国申报的“中餐——中国人关于食物烹饪及享用的知识和实践”在福建厦门召开的联合国教科文组织保护非物质文化遗产政府间委员会第21届常会…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-02/10741041.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="两岸观察丨“以武拒统”救不了“台独”" data-title="“以武拒统”救不了“台独”" data-date="12-02 01:04" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-02 01:04</span>
          <span class="news-item-title">“以武拒统”救不了“台独”</span>
          <span class="news-value-point">💡 两岸观察丨“以武拒统”救不了“台独”</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-02/10741040.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="据日本方面12月1日消息，一名政府相关人士11月30日透露，日本政府正考虑从“防卫装备转移三原则”的序言中删除“坚持‘无核三原则’”的相关表述。" data-title="消息人士：日本政府考虑删除武器出口文件中核相关表述" data-date="12-02 01:01" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-02 01:01</span>
          <span class="news-item-title">消息人士：日本政府考虑删除武器出口文件中核相关表述</span>
          <span class="news-value-point">💡 据日本方面12月1日消息，一名政府相关人士11月30日透露，日本政府正考虑从“防卫装备转移三原则”的序言中删除“坚持‘无核三原则’”的相关表述</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-02/10741039.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="以色列外交部11月29日宣布，以安全内阁当天决定允许“国际稳定部队”首批试点人员进入巴勒斯坦加沙地带。据知情人士披露，该部队预计最早明年1月进驻加沙。在11月30日举行的联合国安理会会议上，美国、以色列和巴勒斯坦方面对“国际稳定部队”以及加沙的重建工作表达了不同诉求。" data-title="“国际稳定部队”获准进入加沙 各方就其功能分歧难解" data-date="12-02 01:00" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-02 01:00</span>
          <span class="news-item-title">“国际稳定部队”获准进入加沙 各方就其功能分歧难解</span>
          <span class="news-value-point">💡 以色列外交部11月29日宣布，以安全内阁当天决定允许“国际稳定部队”首批试点人员进入巴勒斯坦加沙地带</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-02/10741037.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="全球媒体聚焦｜“中餐”申遗成功！外媒：中餐早已融入世界" data-title="“中餐”申遗成功！外媒：中餐早已融入世界" data-date="12-02 00:44" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-02 00:44</span>
          <span class="news-item-title">“中餐”申遗成功！外媒：中餐早已融入世界</span>
          <span class="news-value-point">💡 全球媒体聚焦｜“中餐”申遗成功</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-02/10741036.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="全球媒体聚焦 | “承诺落地生根”中国—东盟自贸开启新篇章" data-title="“承诺落地生根”中国" data-date="12-02 00:37" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-02 00:37</span>
          <span class="news-item-title">“承诺落地生根”中国</span>
          <span class="news-value-point">💡 全球媒体聚焦 | “承诺落地生根”中国—东盟自贸开启新篇章</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-01/10741022.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="全国征兵(男兵)" data-title="2027全国征兵，今起报名！" data-date="12-01 23:21" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-01 23:21</span>
          <span class="news-item-title">2027全国征兵，今起报名！</span>
          <span class="news-value-point">💡 全国征兵(男兵)</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-01/10740985.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="12月1日，中共中央总书记、国家主席习近平在北京人民大会堂同来华进行国事访问的朝鲜劳动党总书记、国务委员长金正恩举行会谈。习近平指出——" data-title="习言道｜让中朝传统友好“百尺竿头更进一步”" data-date="12-01 22:47" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-01 22:47</span>
          <span class="news-item-title">习言道｜让中朝传统友好“百尺竿头更进一步”</span>
          <span class="news-value-point">💡 12月1日，中共中央总书记、国家主席习近平在北京人民大会堂同来华进行国事访问的朝鲜劳动党总书记、国务委员长金正恩举行会谈</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/01/world/middleeast/israel-war-crimes-lebanon-un.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="A United Nations report suggests that in Israel’s conflict with the militant group Hezbollah, both sides may have acted unlawfully. Israel denounced the claims against it." data-title="Israel Likely Committed War Crimes in Lebanon During War With Hezbollah, U.N. Investigation Says" data-date="12-01 22:33" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-01 22:33</span>
          <span class="news-item-title">Israel Likely Committed War Crimes in Lebanon During War With Hezbollah, U.N. Investigation Says</span>
          <span class="news-value-point">💡 A United Nations report suggests that in Israel’s conflict with the mili…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-01/10740970.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社莫斯科12月1日电 俄罗斯外交部12月1日召见丹麦驻俄临时代办，就丹麦日前驱逐俄驻丹麦国防武官提出强烈抗议，并宣布驱逐丹麦驻俄国防武官作为回应。" data-title="俄方宣布驱逐丹麦驻俄国防武官" data-date="12-01 22:20" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-01 22:20</span>
          <span class="news-item-title">俄方宣布驱逐丹麦驻俄国防武官</span>
          <span class="news-value-point">💡 中新社莫斯科12月1日电 俄罗斯外交部12月1日召见丹麦驻俄临时代办，就丹麦日前驱逐俄驻丹麦国防武官提出强烈抗议，并宣布驱逐丹麦驻俄国防武官作为…</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/ck4gnjx4xee0o/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="shizheng" data-summary="据中国央视报道，朝鲜（北韩）领导人金正恩与中国国家主席习近平在北京举行的双边会谈已经结束。对于这次访华，目前我们都知道什么？" data-title="金正恩国事访问中国并与习近平会谈 目前我们都知道什么" data-date="12-01 19:51" data-source="BBC">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-01 19:51</span>
          <span class="news-item-title">金正恩国事访问中国并与习近平会谈 目前我们都知道什么</span>
          <span class="news-value-point">💡 据中国央视报道，朝鲜（北韩）领导人金正恩与中国国家主席习近平在北京举行的双边会谈已经结束</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cq8e0yexzd5go/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="shizheng" data-summary="黄仁勋将面对民主、共和两党议员的严厉质询。这场风波也使美国总统特朗普面临政治上的棘手局面。他此前曾亲自介入，推动黄仁勋重返辉达领导层。" data-title="黄仁勋涉“中国间谍”争议，赴国会接受质询" data-date="12-01 17:41" data-source="BBC">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-01 17:41</span>
          <span class="news-item-title">黄仁勋涉“中国间谍”争议，赴国会接受质询</span>
          <span class="news-value-point">💡 黄仁勋将面对民主、共和两党议员的严厉质询</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.tomshardware.com/laptops/gaming-laptops/this-sub-usd900-asus-v16-gaming-laptop-packs-an-rtx-5050-gpu-along-with-a-vibrant-16-inch-144hz-display-still-usd750-off-at-best-buy" target="_blank" rel="noopener" data-cat="keji" data-summary="Grab a budget gaming laptop with an Nvidia RTX 5050 GPU for less than $900." data-title="This sub-$900 Asus V16 gaming laptop packs an RTX 5050 GPU along with a vibrant 16-inch 144Hz display" data-date="12-02 01:50" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-02 01:50</span>
          <span class="news-item-title">This sub-$900 Asus V16 gaming laptop packs an RTX 5050 GPU along with a vibrant 16-inch 144Hz display</span>
          <span class="news-value-point">💡 Grab a budget gaming laptop with an Nvidia RTX 5050 GPU for less than $9…</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/01/amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust/" target="_blank" rel="noopener" data-cat="keji" data-summary="AWS 首个内部开发的开放权重人工智能模型旨在成为一个美国（而非中国）模型，将保护企业免于与专有模型制造商共享其提示和数据。" data-title="Amazon releases its first open-weight model, Ergo, to protect enterprise ‘exhaust’" data-date="12-02 01:45" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-02 01:45</span>
          <span class="news-item-title">亚马逊发布首款开放权重模型Ergo，以保护企业“废气”</span>
          <span class="news-item-title-en">Amazon releases its first open-weight model, Ergo, to protect enterprise ‘exhaust’</span>
          <span class="news-value-point">💡 AWS 首个内部开发的开放权重人工智能模型旨在成为一个美国（而非中国）模型，将保护企业免于与专有模型制造商共享其提示和数据</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/tech/1037317/meta-muse-charm-ai-agent-gadget-price-release-date" target="_blank" rel="noopener" data-cat="keji" data-summary="Meta has revealed that its Muse Charm AI gadget costs $299 and that you can order one right now by asking your Muse AI agent. It will launch in Meta&#39;s stores on Thursday, according to Bloomberg. The Muse Charm is a tiny gadget with a screen that resembles something like an AI-focused Tamagotchi. The idea […]" data-title="Muse Charm launches this week, and it’s going on sale today" data-date="12-02 01:34" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-02 01:34</span>
          <span class="news-item-title">Muse Charm launches this week, and it’s going on sale today</span>
          <span class="news-value-point">💡 Meta has revealed that its Muse Charm AI gadget costs $299 and that you …</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/01/us-judge-admonishes-lawyer-who-almost-entirely-depended-on-real-time-ai-use-in-court/" target="_blank" rel="noopener" data-cat="keji" data-summary="即使在法官点名批评他之后，该律师在听证会的剩余时间里仍继续使用人工智能来回答问题。" data-title="US judge admonishes lawyer who ‘almost entirely depended’ on real-time AI use in court" data-date="12-02 01:15" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-02 01:15</span>
          <span class="news-item-title">美国法官告诫“几乎完全依赖”实时使用人工智能的律师</span>
          <span class="news-item-title-en">US judge admonishes lawyer who ‘almost entirely depended’ on real-time AI use in court</span>
          <span class="news-value-point">💡 即使在法官点名批评他之后，该律师在听证会的剩余时间里仍继续使用人工智能来回答问题</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/cpus/intel-upgrades-bundle-cpu-coolers-for-14th-gen-cpus-new-rh3-and-rm3-stock-coolers-surface-ahead-of-expected-raptor-lake-next-reveal-next-year" target="_blank" rel="noopener" data-cat="keji" data-summary="Intel is updating the bundled coolers it offers for select 14th-Gen Raptor Lake Refresh CPUs, perhaps ahead of the reportedly Raptor Lake Next reveal we could see next year." data-title="Intel upgrades bundled CPU coolers for 14th" data-date="12-02 00:45" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-02 00:45</span>
          <span class="news-item-title">Intel upgrades bundled CPU coolers for 14th</span>
          <span class="news-value-point">💡 Intel is updating the bundled coolers it offers for select 14th-Gen Rapt…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/policy/jensen-huang-says-he-didnt-know-alice-huang-was-a-spy-denies-involvement-in-chip-smuggling-nvidia-chief-releases-5-page-statement-for-private-session-with-house-select-committee-on-china" target="_blank" rel="noopener" data-cat="keji" data-summary="The statement details some of Jensen Huang&#39;s personal history, the story of Nvidia, and the CEO&#39;s views on the use of American AI hardware across the world." data-title="Jensen Huang says he didn’t know Alice Huang was a spy, denies involvement in chip smuggling" data-date="12-01 23:42" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-01 23:42</span>
          <span class="news-item-title">Jensen Huang says he didn’t know Alice Huang was a spy, denies involvement in chip smuggling</span>
          <span class="news-value-point">💡 The statement details some of Jensen Huang's personal history, the story…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/tech/1048093/nvidia-jensen-huang-opening-remarks-congress" target="_blank" rel="noopener" data-cat="keji" data-summary="Nvidia CEO Jensen Huang says he &quot;did not believe&quot; Alice Huang was a spy or a Chinese asset during his &quot;interactions&quot; with her. Huang shared the opening remarks today as part of his testimony on Capitol Hill, where lawmakers will question him over the national security concerns posed by his relationship with the former Megaspeed […]" data-title="Read Jensen Huang’s opening remarks to Congress: ‘I made serious mistakes’" data-date="12-01 23:21" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-01 23:21</span>
          <span class="news-item-title">Read Jensen Huang’s opening remarks to Congress: ‘I made serious mistakes’</span>
          <span class="news-value-point">💡 Nvidia CEO Jensen Huang says he "did not believe" Alice Huang was a spy …</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/01/huang-defends-china-chip-strategy-denies-national-security-violations/" target="_blank" rel="noopener" data-cat="keji" data-summary="Nvidia CEO Jensen Huang defended selling AI chips to China in congressional testimony, denying export control violations and addressing his relationship with a suspected Chinese intelligence asset amid national security scrutiny." data-title="Huang defends China chip strategy, denies national security violations" data-date="12-01 23:10" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-01 23:10</span>
          <span class="news-item-title">Huang defends China chip strategy, denies national security violations</span>
          <span class="news-value-point">💡 Nvidia CEO Jensen Huang defended selling AI chips to China in congressio…</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/514312.html" target="_blank" rel="noopener" data-cat="keji" data-summary="“造车不是主要瓶颈了”" data-title="万台无人车集体变身老司机！九识世界模型+VLA上车，专治马路“鬼探头”" data-date="12-01 23:03" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-01 23:03</span>
          <span class="news-item-title">万台无人车集体变身老司机！九识世界模型+VLA上车，专治马路“鬼探头”</span>
          <span class="news-value-point">💡 “造车不是主要瓶颈了”</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/035/371.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 1 日消息，当地时间 12 月 1 日，英伟达 CEO 黄仁勋向美国国会提交书面声明，否认新加坡云计算公司 Megaspeed 将英伟达芯片转运至中国。黄仁勋表示，他在与黄乐（Alice Huang）交往期间不认为自己曾向对方泄露英伟达敏感或机密信息。据他所知，Megaspeed 也没有将英伟达芯片转运至中国。他强调，英伟达遵守所有适用的出口管制和国家安全法律，也没有向任何其认为存在或将会存在向中国转移芯片行为的客户出售受限芯片。同样，Megaspeed 也已否认存在向中国转运芯片的行为。在这份长达 5 页的声明中，黄仁勋还回顾了自己的成长经历、英伟达的发展历程，并阐述了美国人工智能产业竞争和芯片出口管制政策方面的立场。在谈及个人生活时，黄仁勋公开承认自己曾对妻子不忠，并" data-title="英伟达 CEO 黄仁勋：公司遵守美国出口管制，承诺 Megaspeed 未向中国转运芯片" data-date="12-01 22:56" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-01 22:56</span>
          <span class="news-item-title">英伟达 CEO 黄仁勋：公司遵守美国出口管制，承诺 Megaspeed 未向中国转运芯片</span>
          <span class="news-value-point">💡 IT之家 12 月 1 日消息，当地时间 12 月 1 日，英伟达 CEO 黄仁勋向美国国会提交书面声明，否认新加坡云计算公司 Megaspee…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/desktops/gaming-pcs/grab-an-rtx-5070-gaming-pc-with-32gb-ddr5-for-usd1-899-99-right-now-saving-usd400-abs-pre-built-from-newegg-ships-with-a-20-core-intel-cpu-and-a-1tb-ssd" target="_blank" rel="noopener" data-cat="keji" data-summary="Secure this 1440p and 4K capable gaming PC from Newegg&#39;s ABS brand for just $1,899.99. This pre-built comes with a 20-core Intel CPU, an Nvidia GeForce RTX 5070, a 1TB SSD, and 32GB of DDR5 RAM." data-title="Grab an RTX 5070 gaming PC with 32GB DDR5 for $1,899.99 right now, saving $400" data-date="12-01 22:21" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-01 22:21</span>
          <span class="news-item-title">Grab an RTX 5070 gaming PC with 32GB DDR5 for $1,899.99 right now, saving $400</span>
          <span class="news-value-point">💡 Secure this 1440p and 4K capable gaming PC from Newegg's ABS brand for j…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/policy/nvidia-announced-expanded-national-security-and-export-controls-compliance-programs-company-hiring-three-new-compliance-roles-reporting-to-ceo" target="_blank" rel="noopener" data-cat="keji" data-summary="The company opened three new positions — Chief Compliance Officer, Chief Security Office, and Vice President of Global Intelligence/National Security (GINS) — to help the company stay out of trouble." data-title="Nvidia announces expanded National Security and Export Controls Compliance programs" data-date="12-01 20:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-01 20:00</span>
          <span class="news-item-title">Nvidia announces expanded National Security and Export Controls Compliance programs</span>
          <span class="news-value-point">💡 The company opened three new positions — Chief Compliance Officer, Chief…</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/514239.html" target="_blank" rel="noopener" data-cat="keji" data-summary="车上做决定和车下改模型，可以沿着同一条记录往回查" data-title="自动驾驶大模型的六个问题，小米想明白了什么？深入解读小米自驾团队最新技术报告DriveFoundry" data-date="12-01 18:30" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-01 18:30</span>
          <span class="news-item-title">自动驾驶大模型的六个问题，小米想明白了什么？深入解读小米自驾团队最新技术报告DriveFoundry</span>
          <span class="news-value-point">💡 车上做决定和车下改模型，可以沿着同一条记录往回查</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/01/technology/nvidia-huang-china-warning-signs.html" target="_blank" rel="noopener" data-cat="keji" data-summary="The Silicon Valley A.I. chip maker favored business as usual over U.S. policies designed to limit China, according to an examination by The New York Times." data-title="Nvidia Ignored Warning Signs as Chinese Chip Smuggling Fears Rose" data-date="12-01 18:04" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-01 18:04</span>
          <span class="news-item-title">Nvidia Ignored Warning Signs as Chinese Chip Smuggling Fears Rose</span>
          <span class="news-value-point">💡 The Silicon Valley A.I. chip maker favored business as usual over U.S. p…</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/514193.html" target="_blank" rel="noopener" data-cat="keji" data-summary="用更少的Token，兑现更强的智能。" data-title="阶跃发布全新旗舰Step 5，1T以下全球第一！5块钱直出《饥饿游戏》宣传片" data-date="12-01 17:39" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-01 17:39</span>
          <span class="news-item-title">阶跃发布全新旗舰Step 5，1T以下全球第一！5块钱直出《饥饿游戏》宣传片</span>
          <span class="news-value-point">💡 用更少的Token，兑现更强的智能</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c6gm3ny71ydxo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Chelsea manager Xabi Alonso says their fans are &quot;entitled to those reactions&quot; after booing Wesley Fofana during Friday&#39;s loss at Nottingham Forest." data-title="Chelsea fans &#39;entitled&#39; to boo Fofana, says boss Alonso" data-date="12-02 01:19" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-02 01:19</span>
          <span class="news-item-title">Chelsea fans 'entitled' to boo Fofana, says boss Alonso</span>
          <span class="news-value-point">💡 Chelsea manager Xabi Alonso says their fans are "entitled to those react…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13618826/ezri-konsa-arsenal-defender-discusses-competition-with-the-returning-william-saliba-and-importance-of-mikel-arteta" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Ezri Konsa has welcomed the healthy competition William Saliba will bring as he returns from injury - and says Mikel Arteta has a &quot;headache&quot; in terms of Arsenal centre-backs." data-title="Konsa relishing Saliba competition as Arteta faces &#39;headache&#39;" data-date="12-02 01:11" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-02 01:11</span>
          <span class="news-item-title">Konsa relishing Saliba competition as Arteta faces 'headache'</span>
          <span class="news-value-point">💡 Ezri Konsa has welcomed the healthy competition William Saliba will brin…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13618826/ezri-konsa-arsenal-defender-discusses-competition-with-the-returning-william-saliba-and-importance-of-mikel-arteta" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Ezri Konsa has welcomed the healthy competition William Saliba will bring as he returns from injury - and says Mikel Arteta has a &quot;headache&quot; in terms of Arsenal centre-backs." data-title="Konsa relishing Saliba competition as Arteta faces &#39;headache&#39;" data-date="12-02 01:11" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-02 01:11</span>
          <span class="news-item-title">Konsa relishing Saliba competition as Arteta faces 'headache'</span>
          <span class="news-value-point">💡 Ezri Konsa has welcomed the healthy competition William Saliba will brin…</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c920xkmdz55no?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Manchester United director of football Jason Wilcox leaves the club after two and a half years with the Premier League strugglers." data-title="Man Utd director of football Wilcox leaves club" data-date="12-02 00:32" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-02 00:32</span>
          <span class="news-item-title">Man Utd director of football Wilcox leaves club</span>
          <span class="news-value-point">💡 Manchester United director of football Jason Wilcox leaves the club afte…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13618720/jason-wilcox-leaves-man-utd-director-of-football-sacked-but-what-now-for-mauricio-pochettino-key-questions-answered" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Manchester United director of football Jason Wilcox has left the club less than three weeks after the sacking of head coach Michael Carrick." data-title="What does Wilcox&#39;s exit mean for Man Utd and Pochettino?" data-date="12-02 00:32" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-02 00:32</span>
          <span class="news-item-title">What does Wilcox's exit mean for Man Utd and Pochettino?</span>
          <span class="news-value-point">💡 Manchester United director of football Jason Wilcox has left the club le…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13618720/jason-wilcox-leaves-man-utd-director-of-football-sacked-but-what-now-for-mauricio-pochettino-key-questions-answered" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Manchester United director of football Jason Wilcox has left the club less than three weeks after the sacking of head coach Michael Carrick." data-title="What does Wilcox&#39;s exit mean for Man Utd and Pochettino?" data-date="12-02 00:32" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-02 00:32</span>
          <span class="news-item-title">What does Wilcox's exit mean for Man Utd and Pochettino?</span>
          <span class="news-value-point">💡 Manchester United director of football Jason Wilcox has left the club le…</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cj1dvzpd63zlo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Mikel Arteta has said that Arsenal are &quot;still owed a lot&quot; of decisions in their favour after backlash against the Viktor Gyokeres handball incident." data-title="Arsenal &#39;owed a lot&#39; by VAR" data-date="12-02 00:26" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-02 00:26</span>
          <span class="news-item-title">Arsenal 'owed a lot' by VAR</span>
          <span class="news-value-point">💡 Mikel Arteta has said that Arsenal are "still owed a lot" of decisions i…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13618637/premier-league-predictions-jones-knows-best-bets-newcastle-vs-manchester-united-liverpool-vs-sunderland-and-more" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="我们的顶级投注顾问刘易斯·琼斯（又名Jones Knows）提供他对英超联赛的分析和投注见解。" data-title="PL Predictions: How will your team fare this midweek?" data-date="12-01 22:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-01 22:00</span>
          <span class="news-item-title">PL Predictions: How will your team fare this midweek?</span>
          <span class="news-value-point">💡 我们的顶级投注顾问刘易斯·琼斯（又名Jones Knows）提供他对英超联赛的分析和投注见解</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13618716/jason-wilcox-leaves-manchester-united-director-of-football-role-with-the-club-in-the-premier-league-relegation-zone" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Jason Wilcox has been sacked as Manchester United&#39;s director of football following the internal review the club held in early November." data-title="Wilcox sacked after Man Utd internal review" data-date="12-01 20:10" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-01 20:10</span>
          <span class="news-item-title">Wilcox sacked after Man Utd internal review</span>
          <span class="news-value-point">💡 Jason Wilcox has been sacked as Manchester United's director of football…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13618415/premier-league-talking-points-can-man-utd-get-worse-after-back-to-back-4-0-defeats-under-mauricio-pochettino" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="With a full round of Premier League fixtures coming up and all 10 games live on Sky Sports, here&#39;s the lowdown on why you should pick up the remote and tune in this midweek..." data-title="PL talking points: Liverpool need consistency, can it get worse for Man Utd?" data-date="12-01 19:45" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-01 19:45</span>
          <span class="news-item-title">PL talking points: Liverpool need consistency, can it get worse for Man Utd?</span>
          <span class="news-value-point">💡 With a full round of Premier League fixtures coming up and all 10 games …</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cwr5gzn49pjzo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Manchester City manager Enzo Maresca says the &quot;entire world&quot; needs to see an explanation following his side&#39;s controversial draw at Arsenal on Sunday but the Italian says the club still &quot;trust&quot; the video assistant referee (VAR)." data-title="&#39;Entire world&#39; needs to see answers from VAR" data-date="12-01 18:48" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-01 18:48</span>
          <span class="news-item-title">'Entire world' needs to see answers from VAR</span>
          <span class="news-value-point">💡 Manchester City manager Enzo Maresca says the "entire world" needs to se…</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cm702j22zwp3o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="BBC Sport speaks to a number of sources connected to the Manchester City squad in an attempt to build a picture of what players are feeling about the club&#39;s guilty verdict." data-title="Man City&#39;s guilty verdict and the growing concerns of their players" data-date="12-01 17:20" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-01 17:20</span>
          <span class="news-item-title">Man City's guilty verdict and the growing concerns of their players</span>
          <span class="news-value-point">💡 BBC Sport speaks to a number of sources connected to the Manchester City…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13618344/are-manchester-united-the-worst-team-in-england-relegation-stats-775m-squad-and-damning-numbers-behind-crisis" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="One win. Eight points. 19th place. And a growing list of numbers that make uncomfortable reading." data-title="The damning numbers behind Man Utd crisis" data-date="12-01 16:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-01 16:00</span>
          <span class="news-item-title">The damning numbers behind Man Utd crisis</span>
          <span class="news-value-point">💡 One win. Eight points. 19th place. And a growing list of numbers that ma…</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cw782zm8erkpo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="After yet more VAR controversy, the EFL Trophy might be about to offer a solution - manager challenges. Could it be the answer?" data-title="After yet more VAR controversy - is a challenge system the answer?" data-date="12-01 14:47" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-01 14:47</span>
          <span class="news-item-title">After yet more VAR controversy - is a challenge system the answer?</span>
          <span class="news-value-point">💡 After yet more VAR controversy, the EFL Trophy might be about to offer a…</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c64gnwre1z9wo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼联目前排名英超倒数第二，自8月以来未尝胜绩。现在是时候开始考虑他们降级会发生什么了。" data-title="Tactics, January spending and financial fears as Man Utd face relegation fight" data-date="12-01 02:28" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-01 02:28</span>
          <span class="news-item-title">战术、1月引援支出和财务担忧：曼联面临保级大战</span>
          <span class="news-item-title-en">Tactics, January spending and financial fears as Man Utd face relegation fight</span>
          <span class="news-value-point">💡 曼联目前排名英超倒数第二，自8月以来未尝胜绩</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.nytimes.com/2026/12/01/movies/michael-caine-dead.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="He rose from poverty to become a star in films like “Alfie,” “Hannah and Her Sisters” and three Batman pictures, and won two Academy Awards." data-title="Michael Caine Dies: Oscar-Winning Actor Appeared in More Than 100 Films" data-date="12-02 01:58" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-02 01:58</span>
          <span class="news-item-title">Michael Caine Dies: Oscar-Winning Actor Appeared in More Than 100 Films</span>
          <span class="news-value-point">💡 He rose from poverty to become a star in films like “Alfie,” “Hannah and…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/darts/news/12040/13618783/world-darts-championship-2027-schedule-and-dates-for-luke-littler-michael-van-gerwen-beau-greaves-matches-confirmed" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Beau Greaves will play her blockbuster World Darts Championship first-round tie against James Wade during the evening session on Saturday December 12." data-title="Wade vs Greaves date revealed as World Darts Championship schedule confirmed" data-date="12-02 01:42" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-02 01:42</span>
          <span class="news-item-title">Wade vs Greaves date revealed as World Darts Championship schedule confirmed</span>
          <span class="news-value-point">💡 Beau Greaves will play her blockbuster World Darts Championship first-ro…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-02/10741050.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中青报·中青网记者 蒋肖斌 戴纳" data-title="中餐申遗成功：一日三餐皆是非遗传承 | 文化中国行" data-date="12-02 01:35" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-02 01:35</span>
          <span class="news-item-title">中餐申遗成功：一日三餐皆是非遗传承 | 文化中国行</span>
          <span class="news-value-point">💡 中青报·中青网记者 蒋肖斌 戴纳</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-02/10741048.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="原标题：科学与健康｜世界艾滋病日：织密“服务网”“关爱网”" data-title="世界艾滋病日：织密“服务网”“关爱网”" data-date="12-02 01:31" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-02 01:31</span>
          <span class="news-item-title">世界艾滋病日：织密“服务网”“关爱网”</span>
          <span class="news-value-point">💡 原标题：科学与健康｜世界艾滋病日：织密“服务网”“关爱网”</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/snooker/news/12040/13618825/mark-allen-makes-winning-return-at-uk-championship-after-mental-health-battle-admitting-recent-weeks-have-been-very-tough" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Mark Allen said recent weeks have been &quot;very tough&quot; after closing out a 6-3 win against Yuan Sijun to reach the last 16 of the UK Championship in York on his return to action following mental health struggles." data-title="Allen makes winning return at UK Championship after mental health battle" data-date="12-02 01:30" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-02 01:30</span>
          <span class="news-item-title">Allen makes winning return at UK Championship after mental health battle</span>
          <span class="news-value-point">💡 Mark Allen said recent weeks have been "very tough" after closing out a …</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-02/10741046.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="一问到底丨如何一眼看清买的是不是“贴牌”食品？新规明确" data-title="如何一眼看清买的是不是“贴牌”食品？新规明确" data-date="12-02 01:15" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-02 01:15</span>
          <span class="news-item-title">如何一眼看清买的是不是“贴牌”食品？新规明确</span>
          <span class="news-value-point">💡 一问到底丨如何一眼看清买的是不是“贴牌”食品</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-02/10741043.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="12月1日，我国申报的“中餐——中国人关于食物烹饪及享用的知识和实践”在福建厦门召开的联合国教科文组织保护非物质文化遗产政府间委员会第21届常会上通过评审，成功列入联合国教科文组织人类非物质文化遗产代表作名录。至此，中国共有46个项目列入联合国教科文组织非物质文化遗产名录、名册，总数位居世界第一。" data-title="中餐申遗成功！一餐通山海 看美食如何搭起文明交流之桥" data-date="12-02 01:09" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-02 01:09</span>
          <span class="news-item-title">中餐申遗成功！一餐通山海 看美食如何搭起文明交流之桥</span>
          <span class="news-value-point">💡 12月1日，我国申报的“中餐——中国人关于食物烹饪及享用的知识和实践”在福建厦门召开的联合国教科文组织保护非物质文化遗产政府间委员会第21届常会…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/darts/news/12040/13618807/jayden-walker-14-retains-international-darts-school-league-title-at-lakeside-with-unstoppable-performance" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Fourteen-year-old Jayden Walker defeated Owen Bryceland 5-0 to retain his International Darts School League (IDSL) Finals title at Lakeside on Tuesday." data-title="Walker, 14, retains school title at Lakeside in just over seven minutes" data-date="12-02 01:02" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-02 01:02</span>
          <span class="news-item-title">Walker, 14, retains school title at Lakeside in just over seven minutes</span>
          <span class="news-value-point">💡 Fourteen-year-old Jayden Walker defeated Owen Bryceland 5-0 to retain hi…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/tech/1047869/xbox-arkane-lyon-blade-buyer-notepad" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Microsoft is close to finalizing a deal to divest Arkane Lyon, the development studio behind the Dishonored games and the upcoming Blade title. Sources familiar with Xbox&#39;s plans tell me that Microsoft&#39;s gaming arm has weighed up several options for the French studio, including selling to Ubisoft. Bloomberg reported last month that bidders for Arka" data-title="Xbox finds a way forward for its Blade game and Arkane" data-date="12-02 01:00" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-02 01:00</span>
          <span class="news-item-title">Xbox finds a way forward for its Blade game and Arkane</span>
          <span class="news-value-point">💡 Microsoft is close to finalizing a deal to divest Arkane Lyon, the devel…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/boxing/news/12040/13618785/jack-massey-hopes-victory-over-andrew-tabiti-will-lead-to-cheavon-clarke-rematch-first-fight-was-stopped-too-soon" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Jack Massey goes into Friday’s fight against Andrew Tabiti with a point to prove." data-title="Massey wants Clarke rematch: &#39;First fight was stopped too soon&#39;" data-date="12-02 01:00" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-02 01:00</span>
          <span class="news-item-title">Massey wants Clarke rematch: 'First fight was stopped too soon'</span>
          <span class="news-value-point">💡 Jack Massey goes into Friday’s fight against Andrew Tabiti with a point …</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-02/10741038.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="最近，“定轴高光美瞳”在社交平台走红，这类产品戴上后自带“水光感”，通常会在瞳孔下方位置固定透出一抹高光，拍照氛围感拉满，被网友称作“拍照神器”。" data-title="定轴高光美瞳，是拍照神器还是伤眼隐患？" data-date="12-02 00:57" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-02 00:57</span>
          <span class="news-item-title">定轴高光美瞳，是拍照神器还是伤眼隐患？</span>
          <span class="news-value-point">💡 最近，“定轴高光美瞳”在社交平台走红，这类产品戴上后自带“水光感”，通常会在瞳孔下方位置固定透出一抹高光，拍照氛围感拉满，被网友称作“拍照神器”</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/f1/news/12822277/the-f1-show-podcast-sky-sports" target="_blank" rel="noopener" data-cat="zonghe" data-summary="The F1 Show: Antonelli&#39;s Russell offer &amp; have Ferrari set new ground rules?" data-title="The F1 Show: Antonelli&#39;s Russell offer &amp; have Ferrari set new ground rules?" data-date="12-02 00:36" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-02 00:36</span>
          <span class="news-item-title">The F1 Show: Antonelli's Russell offer & have Ferrari set new ground rules?</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/golf/news/12040/13618645/tiger-woods-ready-for-pga-tour-comeback-at-hero-world-challenge-and-opens-up-on-past-fears-his-career-could-be-over" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Tiger Woods insists he is “on the good side” of his recovery ahead of his latest Hero World Challenge comeback, having feared he may never play again on the PGA Tour." data-title="Woods on &#39;good side&#39; of recovery after fears his career could be over" data-date="12-02 00:30" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-02 00:30</span>
          <span class="news-item-title">Woods on 'good side' of recovery after fears his career could be over</span>
          <span class="news-value-point">💡 Tiger Woods insists he is “on the good side” of his recovery ahead of hi…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/01/books/review/10-best-books-2026.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="The staff of The New York Times Book Review choose the year’s top fiction and nonfiction." data-title="The 10 Best Books of 2026" data-date="12-02 00:25" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-02 00:25</span>
          <span class="news-item-title">The 10 Best Books of 2026</span>
          <span class="news-value-point">💡 The staff of The New York Times Book Review choose the year’s top fictio…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/networking/routers/amazon-launches-eero-enterprise-hardware-subscription-service-brings-consumer-centric-simplicity-to-enterprise-wi-fi-networks" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Eero Enterprise runs on a mix of existing Eero consumer Wi-Fi and new dedicated enterprise-grade switches." data-title="Amazon launches Eero Enterprise hardware subscription service" data-date="12-02 00:11" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-02 00:11</span>
          <span class="news-item-title">Amazon launches Eero Enterprise hardware subscription service</span>
          <span class="news-value-point">💡 Eero Enterprise runs on a mix of existing Eero consumer Wi-Fi and new de…</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-02 02:13（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
