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
      <span>2026-12-02 19:01 抓取更新</span>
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
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×23 · 天空体育×11</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.chinanews.com.cn/gn/2026/12-02/10741536.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京12月2日电 聚焦“中餐——中国人关于食物烹饪及享用的知识和实践”的中国非物质文化遗产前沿论坛(2026)第三期日前在京举行。论坛在“中餐”申遗审议前召开，邀请专家、饮食文化研究者和餐饮行业代表，围绕中餐的传承、保护与国际传播展开讨论。" data-title="专家学者行业代表共议“中餐”申遗 就推进保护实践集思广益" data-date="12-02 18:43" data-source="中国新闻网">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
        <span class="hero-featured-date">🕒 12-02 18:43</span>
      </div>
      <h2 class="hero-featured-title">专家学者行业代表共议“中餐”申遗 就推进保护实践集思广益</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/georgia-city-manager-had-chatgpt-write-a-data-center-ordinance-the-council-later-rescinded-reword-this-without-sound-ing-like-we-broke-the-law-manager-reportedly-prompted-after-skipping-public-hearing" target="_blank" rel="noopener" data-cat="keji" data-summary="佐治亚州金斯兰市的市政经理李·斯佩尔（Lee Spell）使用ChatGPT起草条例，其中包括一项后来被市议会废除的数据中心法。" data-title="Georgia city manager used ChatGPT to draft a data center ordinance with a zoning district the city reportedly doesn&#39;t have" data-date="12-02 19:00" data-source="Tom's Hardware">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
      </div>
      <p class="hero-sub-title">据报道，佐治亚州某市的市政经理使用ChatGPT起草了一项数据中心条例，其中涉及一个该市并不存在的分区。</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/darts/news/12040/13619100/bobby-george-darts-legend-auctioning-his-amputated-toe-kept-in-vodka-for-over-20-years-as-part-of-22-lot-charity-sale" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="飞镖传奇人物鲍比·乔治（Bobby George）正在拍卖他被截肢的脚趾，这根脚趾被保存在伏特加中超过20年，是22件慈善拍卖品之一。" data-title="Darts legend George auctions amputated toe" data-date="12-02 18:46" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">飞镖传奇人物乔治拍卖被截肢的脚趾</p>
    </a>
    <a class="hero-sub-card" href="https://www.chinanews.com.cn/sh/2026/12-02/10741535.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网沈阳12月2日电 (记者 李𬀪)据辽宁省政府新闻办12月2日召开的发布会消息，《辽宁省“十五五”残疾人保障和发展规划》(以下简称《规划》)正式印发。" data-title="《辽宁省“十五五”残疾人保障和发展规划》正式印发" data-date="12-02 18:42" data-source="中国新闻网">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
      </div>
      <p class="hero-sub-title">《辽宁省“十五五”残疾人保障和发展规划》正式印发</p>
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
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-02/10741536.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京12月2日电 聚焦“中餐——中国人关于食物烹饪及享用的知识和实践”的中国非物质文化遗产前沿论坛(2026)第三期日前在京举行。论坛在“中餐”申遗审议前召开，邀请专家、饮食文化研究者和餐饮行业代表，围绕中餐的传承、保护与国际传播展开讨论。" data-title="专家学者行业代表共议“中餐”申遗 就推进保护实践集思广益" data-date="12-02 18:43" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-02 18:43</span>
          <span class="news-item-title">专家学者行业代表共议“中餐”申遗 就推进保护实践集思广益</span>
          <span class="news-value-point">💡 中新网北京12月2日电 聚焦“中餐——中国人关于食物烹饪及享用的知识和实践”的中国非物质文化遗产前沿论坛(2026)第三期日前在京举行</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-02/10741533.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月2日电 据中国人民解放军东部战区社交平台官方账号12月2日发布的消息，东部战区新闻发言人徐承华陆军大校就战区部队位东海相关空域战备巡航行动发表谈话。" data-title="解放军东部战区组织军机位东海相关空域开展战备巡航" data-date="12-02 18:36" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-02 18:36</span>
          <span class="news-item-title">解放军东部战区组织军机位东海相关空域开展战备巡航</span>
          <span class="news-value-point">💡 中新社北京12月2日电 据中国人民解放军东部战区社交平台官方账号12月2日发布的消息，东部战区新闻发言人徐承华陆军大校就战区部队位东海相关空域战…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-02/10741521.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网济南12月2日电 (吕妍)面向“十五五”，山东承担着建设美丽中国省域先行区的重大使命，山东省委、省人民政府将美丽山东建设工程列入“十五五”强省建设“十大工程”。此前，山东省人民政府印发《美丽山东建设“十五五”规划》(以下简称《规划》)，为齐鲁大地绘就绿色发展新蓝图。" data-title="“美丽山东”绘就新蓝图：擦亮高质量发展“生态底色”" data-date="12-02 18:33" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-02 18:33</span>
          <span class="news-item-title">“美丽山东”绘就新蓝图：擦亮高质量发展“生态底色”</span>
          <span class="news-value-point">💡 中新网济南12月2日电 (吕妍)面向“十五五”，山东承担着建设美丽中国省域先行区的重大使命，山东省委、省人民政府将美丽山东建设工程列入“十五五”…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-02/10741467.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网马尼拉12月2日电 菲律宾卫生部数据显示，2026年第三季度，菲律宾新增报告4400例艾滋病病毒(HIV)感染病例，平均每天新增约48例。其中，15至34岁人群占新增病例总数的76%。" data-title="菲律宾第三季度新增4400例HIV感染病例 青年群体占逾四分之三" data-date="12-02 18:31" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-02 18:31</span>
          <span class="news-item-title">菲律宾第三季度新增4400例HIV感染病例 青年群体占逾四分之三</span>
          <span class="news-value-point">💡 中新网马尼拉12月2日电 菲律宾卫生部数据显示，2026年第三季度，菲律宾新增报告4400例艾滋病病毒(HIV)感染病例，平均每天新增约48例</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-02/10741448.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月2日电 阿布贾消息：当地时间11月30日至12月1日，尼日利亚中部尼日尔州多地遭武装人员袭击，造成至少52人死亡。" data-title="尼日利亚中部多地发生武装袭击  至少52人死亡" data-date="12-02 18:31" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-02 18:31</span>
          <span class="news-item-title">尼日利亚中部多地发生武装袭击  至少52人死亡</span>
          <span class="news-value-point">💡 中新社北京12月2日电 阿布贾消息：当地时间11月30日至12月1日，尼日利亚中部尼日尔州多地遭武装人员袭击，造成至少52人死亡</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/02/business/silicon-valley-spying-ai-nvidia.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="早在黄仁勋丑闻发生之前，情报官员和大型科技公司就已经对来自外国敌对势力的日益严重的威胁感到担忧。特朗普政府对此兴趣寥寥。" data-title="Silicon Valley’s A.I. Giants Have Become Prize Targets for Spies" data-date="12-02 18:02" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-02 18:02</span>
          <span class="news-item-title">硅谷的人工智能巨头已成为间谍的头号目标</span>
          <span class="news-item-title-en">Silicon Valley’s A.I. Giants Have Become Prize Targets for Spies</span>
          <span class="news-value-point">💡 早在黄仁勋丑闻发生之前，情报官员和大型科技公司就已经对来自外国敌对势力的日益严重的威胁感到担忧</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-02/10741499.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月2日电 据“东部战区”微信公众号消息，东部战区新闻发言人徐承华陆军大校表示，近日，中国人民解放军东部战区组织军机位东海相关空域开展战备巡航，这是对日方近期一系列侵权挑衅活动的必要回应。战区部队时刻保持高度戒备，坚决捍卫国家主权安全和地区和平稳定。" data-title="东部战区新闻发言人就战区部队位东海相关空域战备巡航行动发表谈话" data-date="12-02 17:48" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-02 17:48</span>
          <span class="news-item-title">东部战区新闻发言人就战区部队位东海相关空域战备巡航行动发表谈话</span>
          <span class="news-value-point">💡 中新网12月2日电 据“东部战区”微信公众号消息，东部战区新闻发言人徐承华陆军大校表示，近日，中国人民解放军东部战区组织军机位东海相关空域开展战…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-02/10741320.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社广州12月2日电 12月1日至3日，2026年“读懂中国”国际会议在广州举办，主题是“读懂天下大势——中国发展的确定性与世界共同繁荣的新机遇”。2日，中共中央政治局委员、中宣部部长李书磊出席开幕式，宣读习近平主席给“读懂中国之友”的复信并作主旨演讲。中共中央政治局委员、广东省委书记黄坤明出席开幕式并致辞。" data-title="2026年“读懂中国”国际会议在广州举办" data-date="12-02 17:33" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-02 17:33</span>
          <span class="news-item-title">2026年“读懂中国”国际会议在广州举办</span>
          <span class="news-value-point">💡 中新社广州12月2日电 12月1日至3日，2026年“读懂中国”国际会议在广州举办，主题是“读懂天下大势——中国发展的确定性与世界共同繁荣的新机…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-02/10741488.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="新华社北京12月2日电 中华人民共和国主席习近平根据全国人民代表大会常务委员会的决定任免下列驻外大使：" data-title="国家主席习近平任免驻外大使" data-date="12-02 17:29" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-02 17:29</span>
          <span class="news-item-title">国家主席习近平任免驻外大使</span>
          <span class="news-value-point">💡 新华社北京12月2日电 中华人民共和国主席习近平根据全国人民代表大会常务委员会的决定任免下列驻外大使：</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-02/10741480.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月2日电 综合日媒报道，当地时间12月2日，日本首相高市早苗的社交媒体账号发文承认，近日发布的帖文中，“有一张照片发布时未获得使用许可”。帖文还标注称，“(内容)来自宣传工作人员”。" data-title="高市早苗账号致歉承认此前帖文配图未经授权，遭日本民众批评" data-date="12-02 17:12" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-02 17:12</span>
          <span class="news-item-title">高市早苗账号致歉承认此前帖文配图未经授权，遭日本民众批评</span>
          <span class="news-value-point">💡 中新网12月2日电 综合日媒报道，当地时间12月2日，日本首相高市早苗的社交媒体账号发文承认，近日发布的帖文中，“有一张照片发布时未获得使用许可…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-02/10741456.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月2日电 据路透社报道，美国国会众议院12月1日以419票赞成、4票反对的结果，通过一项要求强制公开更多已故富商杰弗里·爱泼斯坦案相关文件的法案。该法案还需经参议院通过后，才能提交美国总统特朗普签署。" data-title="美国众议院通过法案 要求强制公开更多爱泼斯坦案文件" data-date="12-02 16:44" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-02 16:44</span>
          <span class="news-item-title">美国众议院通过法案 要求强制公开更多爱泼斯坦案文件</span>
          <span class="news-value-point">💡 中新网12月2日电 据路透社报道，美国国会众议院12月1日以419票赞成、4票反对的结果，通过一项要求强制公开更多已故富商杰弗里·爱泼斯坦案相关…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-02/10741364.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京12月2日电 伊斯兰堡消息：巴基斯坦媒体2日报道称，日前在该国俾路支省瓦舒克(Washuk)地区的纳格(Nag)一带，一伙武装人员袭击了巴缉毒部队(ANF)的车队，造成6名禁毒执法人员殉职，其中包括两名警官。" data-title="巴基斯坦缉毒部队遭袭致6人身亡" data-date="12-02 15:53" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-02 15:53</span>
          <span class="news-item-title">巴基斯坦缉毒部队遭袭致6人身亡</span>
          <span class="news-value-point">💡 中新网北京12月2日电 伊斯兰堡消息：巴基斯坦媒体2日报道称，日前在该国俾路支省瓦舒克(Washuk)地区的纳格(Nag)一带，一伙武装人员袭击…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-02/10741261.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="云南省应急管理厅12月1日公布《红河元阳“4·30”较大道路交通事故调查报告》。" data-title="云南元阳“4·30”较大道路交通事故调查报告发布" data-date="12-02 12:45" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-02 12:45</span>
          <span class="news-item-title">云南元阳“4·30”较大道路交通事故调查报告发布</span>
          <span class="news-value-point">💡 云南省应急管理厅12月1日公布《红河元阳“4·30”较大道路交通事故调查报告》</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-02/10741246.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月2日电 (记者 张素)记者2日从中国最高人民法院获悉，今年前三季度，全国法院受理破产案件2.6万余件，审结1.8万余件，破产制度效能不断释放。" data-title="今年前三季度中国法院审结破产案件1.8万余件" data-date="12-02 12:20" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-02 12:20</span>
          <span class="news-item-title">今年前三季度中国法院审结破产案件1.8万余件</span>
          <span class="news-value-point">💡 中新社北京12月2日电 (记者 张素)记者2日从中国最高人民法院获悉，今年前三季度，全国法院受理破产案件2.6万余件，审结1.8万余件，破产制度…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-02/10741254.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月2日电 12月2日，国务院台办举行例行新闻发布会。国台办发言人朱凤莲回应中国国民党副主席张荣恭率金门县长当选人陈玉珍等人赴北京相关提问时表示，在坚持“九二共识”、反对“台独”的共同政治基础上，我们与中国国民党及有关县市加强交流交往，增进政治互信，保持良性互动，对维护台海和平稳定、增进同胞亲情福祉具有重要积极意义。金门各界期望参与两岸融合发展的声音，我们听到了。我们会积极研究金门乡亲代表提出的诉求。只要有利于金门发展的措施，只要是有利于增进金门乡亲利益福祉的事，我们都会记在心上、做实做好。(中新网“燕新台”工作室)" data-title="陈玉珍当选金门县长后赴京 国台办回应" data-date="12-02 12:19" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-02 12:19</span>
          <span class="news-item-title">陈玉珍当选金门县长后赴京 国台办回应</span>
          <span class="news-value-point">💡 中新网12月2日电 12月2日，国务院台办举行例行新闻发布会</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/georgia-city-manager-had-chatgpt-write-a-data-center-ordinance-the-council-later-rescinded-reword-this-without-sound-ing-like-we-broke-the-law-manager-reportedly-prompted-after-skipping-public-hearing" target="_blank" rel="noopener" data-cat="keji" data-summary="佐治亚州金斯兰市的市政经理李·斯佩尔（Lee Spell）使用ChatGPT起草条例，其中包括一项后来被市议会废除的数据中心法。" data-title="Georgia city manager used ChatGPT to draft a data center ordinance with a zoning district the city reportedly doesn&#39;t have" data-date="12-02 19:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-02 19:00</span>
          <span class="news-item-title">据报道，佐治亚州某市的市政经理使用ChatGPT起草了一项数据中心条例，其中涉及一个该市并不存在的分区。</span>
          <span class="news-item-title-en">Georgia city manager used ChatGPT to draft a data center ordinance with a zoning district the city reportedly doesn't have</span>
          <span class="news-value-point">💡 佐治亚州金斯兰市的市政经理李·斯佩尔（Lee Spell）使用ChatGPT起草条例，其中包括一项后来被市议会废除的数据中心法</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/035/904.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 2 日消息，据韩国产业通商资源部当地时间昨日公布的数据，该国半导体出口额在 2026 年 11 月达到 629.8 亿美元，首次突破 600 亿美元大关，较去年同期大增 264.9%；同时连续第三个月位于 500 亿美元上方。在半导体等板块的强劲推动下，该国 11 月出口总额达到 1216.4 亿美元，亦为历史新高，同比增长 100.2%。这也意味着半导体在该国整体出口额中的占比已突破五成。图源：Pexels韩国 20 类主要出口商品中有 17 类实现了出口额增长。全体 IT 出口类别连续第二个月实现增长。计算机出口额飙升 410.3%，达到 71.3 亿美元。二次电池出口额增长 22.7%，达到 8.2 亿美元。而从贸易对象来看，韩国对九大主要市场中的七个市场的出口均在" data-title="韩国 2026 年 11 月半导体出口额达 629.8 亿美元，首次突破 600 亿美元大关" data-date="12-02 18:32" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-02 18:32</span>
          <span class="news-item-title">韩国 2026 年 11 月半导体出口额达 629.8 亿美元，首次突破 600 亿美元大关</span>
          <span class="news-value-point">💡 IT之家 12 月 2 日消息，据韩国产业通商资源部当地时间昨日公布的数据，该国半导体出口额在 2026 年 11 月达到 629.8 亿美元，…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/02/technology/nvidia-tim-teter-congress.html" target="_blank" rel="noopener" data-cat="keji" data-summary="蒂姆·泰特（Tim Teter）在英伟达担任总法律顾问近十年，如今正处于该公司日益严峻的审查漩涡之中。" data-title="Nvidia’s Top Lawyer to Testify Before Congress Behind Closed Doors" data-date="12-02 18:04" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-02 18:04</span>
          <span class="news-item-title">英伟达首席律师将在国会闭门作证</span>
          <span class="news-item-title-en">Nvidia’s Top Lawyer to Testify Before Congress Behind Closed Doors</span>
          <span class="news-value-point">💡 蒂姆·泰特（Tim Teter）在英伟达担任总法律顾问近十年，如今正处于该公司日益严峻的审查漩涡之中</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-02/10741436.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="中新网12月2日电 据住房和城乡建设部网站消息，住房城乡建设部、国家发展改革委等9部门近日联合印发《关于实施“人工智能+城市治理”行动的意见》(以下简称《意见》)。《意见》要求，到2030年建成一批“人工智能+城市治理”标志性创新工程，打造一批高水平、自主可控的“城市治理智能体”。" data-title="我国将实施“人工智能+城市治理”行动" data-date="12-02 17:19" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-02 17:19</span>
          <span class="news-item-title">我国将实施“人工智能+城市治理”行动</span>
          <span class="news-value-point">💡 中新网12月2日电 据住房和城乡建设部网站消息，住房城乡建设部、国家发展改革委等9部门近日联合印发《关于实施“人工智能+城市治理”行动的意见》(…</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/514404.html" target="_blank" rel="noopener" data-cat="keji" data-summary="万亿参数，2200 Token/s" data-title="刚刚，“云计算一哥”首个开源大模型发布！有美版DeepSeek那味儿了" data-date="12-02 14:22" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-02 14:22</span>
          <span class="news-item-title">刚刚，“云计算一哥”首个开源大模型发布！有美版DeepSeek那味儿了</span>
          <span class="news-value-point">💡 万亿参数，2200 Token/s</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/514400.html" target="_blank" rel="noopener" data-cat="keji" data-summary="OmAI 联汇正以端侧原生多模态基础模型，推动人工智能在真实物理世界的规模化落地" data-title="OmAI联汇再获资本青睐完成新一轮融资，加速领跑物理AI基础模型" data-date="12-02 14:04" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-02 14:04</span>
          <span class="news-item-title">OmAI联汇再获资本青睐完成新一轮融资，加速领跑物理AI基础模型</span>
          <span class="news-value-point">💡 OmAI 联汇正以端侧原生多模态基础模型，推动人工智能在真实物理世界的规模化落地</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-02/10741265.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="中新网12月2日电 据美联社报道，当地时间12月1日，英伟达首席执行官黄仁勋在美国国会山结束了一场长达约12小时的闭门质询。" data-title="美媒：黄仁勋接受约12小时闭门质询 再次致歉" data-date="12-02 12:50" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-02 12:50</span>
          <span class="news-item-title">美媒：黄仁勋接受约12小时闭门质询 再次致歉</span>
          <span class="news-value-point">💡 中新网12月2日电 据美联社报道，当地时间12月1日，英伟达首席执行官黄仁勋在美国国会山结束了一场长达约12小时的闭门质询</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cqx2xe7x66n2o/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="keji" data-summary="Nvidia黄仁勋在国会山庄接受委员质询。他不认为自己向黄乐提供过敏感资讯，并承认在个人生活方面犯下的错误。特朗普（川普）称其声明诚实。" data-title="辉达黄仁勋美国国会作证：不认为曾向黄乐泄漏感资讯" data-date="12-02 12:50" data-source="BBC">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-02 12:50</span>
          <span class="news-item-title">辉达黄仁勋美国国会作证：不认为曾向黄乐泄漏感资讯</span>
          <span class="news-value-point">💡 Nvidia黄仁勋在国会山庄接受委员质询</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/01/us/politics/congress-jensen-huang-hearings.html" target="_blank" rel="noopener" data-cat="keji" data-summary="国会议员在与英伟达首席执行官进行长时间的会谈后表示，他未能回答关键问题，并且故意对自己的行为视而不见。" data-title="Nvidia’s Jensen Huang Tells Congress He Doesn’t Think He Revealed Secrets During Affair" data-date="12-02 11:52" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-02 11:52</span>
          <span class="news-item-title">英伟达的黄仁勋向国会表示，他不认为自己在婚外情期间泄露了机密</span>
          <span class="news-item-title-en">Nvidia’s Jensen Huang Tells Congress He Doesn’t Think He Revealed Secrets During Affair</span>
          <span class="news-value-point">💡 国会议员在与英伟达首席执行官进行长时间的会谈后表示，他未能回答关键问题，并且故意对自己的行为视而不见</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/514391.html" target="_blank" rel="noopener" data-cat="keji" data-summary="12月9日，锁定MEET2027智能未来大会" data-title="倒计时7天！一年一度的AI年度大戏，不要错过！" data-date="12-02 11:17" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-02 11:17</span>
          <span class="news-item-title">倒计时7天！一年一度的AI年度大戏，不要错过！</span>
          <span class="news-value-point">💡 12月9日，锁定MEET2027智能未来大会</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-02/10741133.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="黄仁勋接受超8小时质询，现场就婚外情道歉；特朗普：应该让他回到正事上；英伟达领涨AI股 | 国际早察" data-title="黄仁勋接受超8小时质询 特朗普：应该让他回到正事上" data-date="12-02 10:14" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-02 10:14</span>
          <span class="news-item-title">黄仁勋接受超8小时质询 特朗普：应该让他回到正事上</span>
          <span class="news-value-point">💡 黄仁勋接受超8小时质询，现场就婚外情道歉</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/01/business/nvidia-china-ai-chips.html" target="_blank" rel="noopener" data-cat="keji" data-summary="公司备案文件显示，近400台配备英伟达最强大的人工智能芯片的服务器最终落入了与黄仁勋及其家人有联系的公司手中。" data-title="Restricted Nvidia Chips Found at Firms in China Linked to Alice Huang" data-date="12-02 08:50" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-02 08:50</span>
          <span class="news-item-title">在中国与Alice Huang有关联的公司发现受限的Nvidia芯片</span>
          <span class="news-item-title-en">Restricted Nvidia Chips Found at Firms in China Linked to Alice Huang</span>
          <span class="news-value-point">💡 公司备案文件显示，近400台配备英伟达最强大的人工智能芯片的服务器最终落入了与黄仁勋及其家人有联系的公司手中</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/514331.html" target="_blank" rel="noopener" data-cat="keji" data-summary="明年要把72颗Rubin送进太空" data-title="黄仁勋缺席GTC，英伟达照样放开源大招：旗舰开源模型更新，主攻Coding和Agent" data-date="12-02 08:05" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-02 08:05</span>
          <span class="news-item-title">黄仁勋缺席GTC，英伟达照样放开源大招：旗舰开源模型更新，主攻Coding和Agent</span>
          <span class="news-value-point">💡 明年要把72颗Rubin送进太空</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/01/nvidia-ceo-jensen-huangs-affair-with-alleged-chinese-spy-a-timeline/" target="_blank" rel="noopener" data-cat="keji" data-summary="这是我们对英伟达联合创始人兼首席执行官黄仁勋辞职和复职以来所发生事件的最新时间表。" data-title="The unfolding Jensen Huang scandal: a timeline" data-date="12-02 07:45" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-02 07:45</span>
          <span class="news-item-title">正在发酵的黄仁勋丑闻：时间线</span>
          <span class="news-item-title-en">The unfolding Jensen Huang scandal: a timeline</span>
          <span class="news-value-point">💡 这是我们对英伟达联合创始人兼首席执行官黄仁勋辞职和复职以来所发生事件的最新时间表</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/01/you-can-now-use-claude-by-talking-to-your-apple-watch/" target="_blank" rel="noopener" data-cat="keji" data-summary="全新的Apple Watch专用Claude应用程序意味着用户可以通过简单的语音指令与聊天机器人进行互动。" data-title="You can now use Claude by talking to your Apple Watch" data-date="12-02 07:25" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-02 07:25</span>
          <span class="news-item-title">您现在可以通过与 Apple Watch 对话来使用 Claude 了</span>
          <span class="news-item-title-en">You can now use Claude by talking to your Apple Watch</span>
          <span class="news-value-point">💡 全新的Apple Watch专用Claude应用程序意味着用户可以通过简单的语音指令与聊天机器人进行互动</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.skysports.com/darts/news/12040/13619100/bobby-george-darts-legend-auctioning-his-amputated-toe-kept-in-vodka-for-over-20-years-as-part-of-22-lot-charity-sale" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="飞镖传奇人物鲍比·乔治（Bobby George）正在拍卖他被截肢的脚趾，这根脚趾被保存在伏特加中超过20年，是22件慈善拍卖品之一。" data-title="Darts legend George auctions amputated toe" data-date="12-02 18:46" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-02 18:46</span>
          <span class="news-item-title">飞镖传奇人物乔治拍卖被截肢的脚趾</span>
          <span class="news-item-title-en">Darts legend George auctions amputated toe</span>
          <span class="news-value-point">💡 飞镖传奇人物鲍比·乔治（Bobby George）正在拍卖他被截肢的脚趾，这根脚趾被保存在伏特加中超过20年，是22件慈善拍卖品之一</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cqm2jv435g2po?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="英超联赛关键比赛事件小组裁定，裁判萨姆·巴罗特（Sam Barrott）在曼联对阵利物浦的比赛中将曼联的莱尼·约罗（Leny Yoro）罚下场是正确的。" data-title="Yoro red card unanimously backed by panel" data-date="12-02 18:20" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-02 18:20</span>
          <span class="news-item-title">专家小组一致支持对约罗的红牌判罚</span>
          <span class="news-item-title-en">Yoro red card unanimously backed by panel</span>
          <span class="news-value-point">💡 英超联赛关键比赛事件小组裁定，裁判萨姆·巴罗特（Sam Barrott）在曼联对阵利物浦的比赛中将曼联的莱尼·约罗（Leny Yoro）罚下场是…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13197324/premier-league-team-news-injury-latest-suspensions-previews-and-fantasy-football-live-updates" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="VOTE: Premier League Goal of the Month December 2006" data-title="VOTE: Premier League Goal of the Month December 2006" data-date="12-02 18:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-02 18:00</span>
          <span class="news-item-title">投票：2006年12月英超月度最佳进球</span>
          <span class="news-item-title-en">VOTE: Premier League Goal of the Month December 2006</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025492/man-utd-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Man Utd latest: The man who brought in Hazard &amp; Kante and the candidates to replace Wilcox" data-title="Man Utd latest: The man who brought in Hazard &amp; Kante and the candidates to replace Wilcox" data-date="12-02 18:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-02 18:00</span>
          <span class="news-item-title">曼联最新消息：引进阿扎尔和坎特的功臣，以及威尔科克斯的继任候选人</span>
          <span class="news-item-title-en">Man Utd latest: The man who brought in Hazard & Kante and the candidates to replace Wilcox</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13619080/man-utd-director-of-football-search-jordi-cruyff-paul-mitchell-and-michael-emenalo-among-names-considered-to-replace-jason-wilcox" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼联目前正在拟定新任足球总监的候选人名单。" data-title="Man Utd drawing up shortlist for director of football to replace Wilcox" data-date="12-02 17:50" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-02 17:50</span>
          <span class="news-item-title">曼联正在拟定足球总监候选人名单，以接替威尔科克斯</span>
          <span class="news-item-title-en">Man Utd drawing up shortlist for director of football to replace Wilcox</span>
          <span class="news-value-point">💡 曼联目前正在拟定新任足球总监的候选人名单</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13025496/newcastle-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Newcastle latest: Club launch Shearer-inspired pre-match shirt with adidas" data-title="Newcastle latest: Club launch Shearer-inspired pre-match shirt with adidas" data-date="12-02 17:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-02 17:00</span>
          <span class="news-item-title">纽卡斯尔最新消息：俱乐部与阿迪达斯联手推出以希勒为灵感的赛前T恤</span>
          <span class="news-item-title-en">Newcastle latest: Club launch Shearer-inspired pre-match shirt with adidas</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c61k900r0yleo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="前锋埃马纽埃尔·埃梅加的影响力是切尔西最近唯一的真正亮点——那么，这个成功故事的背后是什么？他能否取代若昂·佩德罗？" data-title="Emegha - the poster boy who could save Chelsea" data-date="12-02 14:51" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-02 14:51</span>
          <span class="news-item-title">埃梅加——有望拯救切尔西的代言人</span>
          <span class="news-item-title-en">Emegha - the poster boy who could save Chelsea</span>
          <span class="news-value-point">💡 前锋埃马纽埃尔·埃梅加的影响力是切尔西最近唯一的真正亮点——那么，这个成功故事的背后是什么</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cq0mdx42exzgo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="节日赛程是足球界最混乱的时期之一，但阿森纳直到1月16日才会再次离开伦敦。" data-title="Staying in London for 53 days - how Arsenal schedule compares to rivals" data-date="12-02 14:15" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-02 14:15</span>
          <span class="news-item-title">在伦敦停留53天——阿森纳的赛程与对手的比较</span>
          <span class="news-item-title-en">Staying in London for 53 days - how Arsenal schedule compares to rivals</span>
          <span class="news-value-point">💡 节日赛程是足球界最混乱的时期之一，但阿森纳直到1月16日才会再次离开伦敦</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cm3vgnznd6zqo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="周三，状态正佳的利兹联队将在英超联赛中客场挑战曼城，詹姆斯·特拉福德将与吉安路易吉·多纳鲁马再次展开门将之争。" data-title="Did Man City make a mistake in selling Trafford to Leeds?" data-date="12-02 14:10" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-02 14:10</span>
          <span class="news-item-title">曼城在将特拉福德卖给利兹联时是否犯了错误？</span>
          <span class="news-item-title-en">Did Man City make a mistake in selling Trafford to Leeds?</span>
          <span class="news-value-point">💡 周三，状态正佳的利兹联队将在英超联赛中客场挑战曼城，詹姆斯·特拉福德将与吉安路易吉·多纳鲁马再次展开门将之争</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cqe8762x3w35o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="考文垂城前锋布兰登·托马斯-阿桑特在对阵伊普斯维奇的比赛中攻入英超首球，完成了从非联赛球队到英超的童话般崛起。" data-title="From non-league to Premier League - Thomas-Asante relishes fairytale rise" data-date="12-02 07:44" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-02 07:44</span>
          <span class="news-item-title">从非联赛到英超联赛——托马斯-阿桑特享受着童话般的崛起</span>
          <span class="news-item-title-en">From non-league to Premier League - Thomas-Asante relishes fairytale rise</span>
          <span class="news-value-point">💡 考文垂城前锋布兰登·托马斯-阿桑特在对阵伊普斯维奇的比赛中攻入英超首球，完成了从非联赛球队到英超的童话般崛起</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13618823/aston-villa-transfer-news-alejandro-garnacho-offered-way-out-of-villa-park-by-spanish-side-getafe-paper-talk" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="周三报纸的热门报道和转移谣言..." data-title="Papers: Garnacho offered Aston Villa exit by LaLiga club" data-date="12-02 07:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-02 07:00</span>
          <span class="news-item-title">报纸：西甲俱乐部向加尔纳乔提供离开阿斯顿维拉的机会</span>
          <span class="news-item-title-en">Papers: Garnacho offered Aston Villa exit by LaLiga club</span>
          <span class="news-value-point">💡 周三报纸的热门报道和转移谣言...</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13618823/aston-villa-transfer-news-alejandro-garnacho-offered-way-out-of-villa-park-by-spanish-side-getafe-paper-talk" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="周三报纸的热门报道和转移谣言..." data-title="Papers: Garnacho offered Aston Villa exit by LaLiga club" data-date="12-02 07:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-02 07:00</span>
          <span class="news-item-title">报纸：西甲俱乐部向加尔纳乔提供离开阿斯顿维拉的机会</span>
          <span class="news-item-title-en">Papers: Garnacho offered Aston Villa exit by LaLiga club</span>
          <span class="news-value-point">💡 周三报纸的热门报道和转移谣言...</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13618908/womens-world-cup-qualifying-play-offs-wales-and-scotland-beaten-but-republic-of-ireland-win-in-poland" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在卡迪夫城体育场举行的女子世界杯预选赛第二轮附加赛首回合比赛中，威尔士队以 1-2 负于挪威队。" data-title="Ireland win but Wales and Scotland beaten in World Cup qualifying play" data-date="12-02 06:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-02 06:00</span>
          <span class="news-item-title">爱尔兰队在世界杯预选赛中获胜，但威尔士队和苏格兰队落败</span>
          <span class="news-item-title-en">Ireland win but Wales and Scotland beaten in World Cup qualifying play</span>
          <span class="news-value-point">💡 在卡迪夫城体育场举行的女子世界杯预选赛第二轮附加赛首回合比赛中，威尔士队以 1-2 负于挪威队</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/coventry-city-vs-ipswich-town/report/559568" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="考文垂队凭借布兰登·托马斯-阿桑特的梅开二度，以 2-0 战胜另一支新晋升球队伊普斯维奇队，从而将与英超联赛降级区的分差拉大到 6 分。" data-title="Coventry move six points clear of drop zone with win over Ipswich" data-date="12-02 06:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-02 06:00</span>
          <span class="news-item-title">考文垂队在战胜伊普斯维奇队后，领先降级区六分</span>
          <span class="news-item-title-en">Coventry move six points clear of drop zone with win over Ipswich</span>
          <span class="news-value-point">💡 考文垂队凭借布兰登·托马斯-阿桑特的梅开二度，以 2-0 战胜另一支新晋升球队伊普斯维奇队，从而将与英超联赛降级区的分差拉大到 6 分</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13279303/everton-transfers-latest-news-rumours-and-gossip-live-updates-goals-and-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Everton latest: Norgaard to see Achilles specialists" data-title="Everton latest: Norgaard to see Achilles specialists" data-date="12-02 03:50" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-02 03:50</span>
          <span class="news-item-title">埃弗顿最新消息：诺尔加德将就跟腱问题咨询专家</span>
          <span class="news-item-title-en">Everton latest: Norgaard to see Achilles specialists</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-02/10741535.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网沈阳12月2日电 (记者 李𬀪)据辽宁省政府新闻办12月2日召开的发布会消息，《辽宁省“十五五”残疾人保障和发展规划》(以下简称《规划》)正式印发。" data-title="《辽宁省“十五五”残疾人保障和发展规划》正式印发" data-date="12-02 18:42" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-02 18:42</span>
          <span class="news-item-title">《辽宁省“十五五”残疾人保障和发展规划》正式印发</span>
          <span class="news-value-point">💡 中新网沈阳12月2日电 (记者 李𬀪)据辽宁省政府新闻办12月2日召开的发布会消息，《辽宁省“十五五”残疾人保障和发展规划》(以下简称《规划》)…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/035/921.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="苹果 iPad mini（A20 Pro）搭载 8.5 英寸 OLED 屏幕，比上一代薄了 14%，采用 A20 Pro 芯片，定价 5499 元起。京东每日 0 点可蹲点领 500 元叠加券（非常好领），标准版国补后低至 4499 元起，较日常大促再减 200 元：点此领券。如果手中有“平板、笔记本”类目旧机，且估值高于 200 元，今日部分账号选择以旧换新至高补贴 400 元（不同账号补贴金额略有差异），折合 4099 元起：京东 iPad mini A20 Pro128G 起 标准版券后 4499 元起直达链接教育优惠版 128G 国补后 4299 元，同理叠加以旧换新后，仅需 3999 元起。京东 iPad mini A20 Pro 教育优惠版券后 4299 元起直达链接新款 iPa" data-title="5499 → 4499 元：苹果 iPad mini 8 国补京东直降，无需教育优惠 + 以旧换新" data-date="12-02 18:40" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-02 18:40</span>
          <span class="news-item-title">5499 → 4499 元：苹果 iPad mini 8 国补京东直降，无需教育优惠 + 以旧换新</span>
          <span class="news-value-point">💡 苹果 iPad mini（A20 Pro）搭载 8.5 英寸 OLED 屏幕，比上一代薄了 14%，采用 A20 Pro 芯片，定价 5499 …</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/035/915.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 2 日消息，任天堂昨日宣布 Switch 2 新作《星之卡比：跃然世界》将于 2027 年 3 月 4 日发售，实体版本采用钥匙卡形式，部分玩家对此表示不满。消息人士 NateTheHate 今日表示，任天堂未来将根据具体游戏，逐一决定发行格式是传统实体卡带还是钥匙卡。《星之卡比：跃然世界》采用钥匙卡的决定是由任天堂自身作出，而非开发商 HAL 研究所。该人士认为，任天堂此举可能是为了推动钥匙卡普及，让这种颇具争议的卡带不再局限于第三方游戏。IT之家注意到，任天堂曾于 2025 年 5 月对游戏媒体 Nintendo Life 表示：“我们目前没有计划在任天堂开发的游戏上使用钥匙卡。”" data-title="《星之卡比：跃然世界》采用钥匙卡引玩家争议，消息人士暗示任天堂将做出改变" data-date="12-02 18:36" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-02 18:36</span>
          <span class="news-item-title">《星之卡比：跃然世界》采用钥匙卡引玩家争议，消息人士暗示任天堂将做出改变</span>
          <span class="news-value-point">💡 IT之家 12 月 2 日消息，任天堂昨日宣布 Switch 2 新作《星之卡比：跃然世界》将于 2027 年 3 月 4 日发售，实体版本采用…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/035/914.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 2 日消息，腾讯混元今日宣布，Hy4 系列模型单日 Tokens 调用量首次突破 100 万亿（100T），刷新混元模型单日调用记录。官方表示，海外开发者也在加速使用。据 OpenCode 数据，11 月 16 日至 30 日两周内，Hy4 flash 在该平台累计处理 125 万亿 Tokens，试用该模型的独立用户达 16.48 万。Hy4 和 Hy4 flash 分别于 11 月 4 日和 16 日发布。Hy4 首次引入视觉理解、支持电脑操作（Computer Use），主攻复杂任务。Hy4 flash 则面向日常高频场景，拥有极致性价比。按内部评测集 WorkIndex 测算，Hy4 flash 单任务成本约为 Hy4 的 1/20，定价上做到了每百万 Token" data-title="腾讯混元：Hy4 系列模型单日 Tokens 调用量首次突破 100 万亿" data-date="12-02 18:36" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-02 18:36</span>
          <span class="news-item-title">腾讯混元：Hy4 系列模型单日 Tokens 调用量首次突破 100 万亿</span>
          <span class="news-value-point">💡 IT之家 12 月 2 日消息，腾讯混元今日宣布，Hy4 系列模型单日 Tokens 调用量首次突破 100 万亿（100T），刷新混元模型单日…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-02/10741523.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网广州12月2日电 (记者 王坚)广东2日气温继续升高，2日早晨，粤北市县最低气温较1日上升了1℃至4℃，2日白天，全省最高气温达30.4℃。广东气温部门表示，近期升温且干燥，要注意森林防火。" data-title="广东继续升温 全省最高气温达30.4℃" data-date="12-02 18:34" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-02 18:34</span>
          <span class="news-item-title">广东继续升温 全省最高气温达30.4℃</span>
          <span class="news-value-point">💡 中新网广州12月2日电 (记者 王坚)广东2日气温继续升高，2日早晨，粤北市县最低气温较1日上升了1℃至4℃，2日白天，全省最高气温达30.4℃</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/035/900.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 2 日消息，吉利官方今日宣布，吉利星愿 11 月销量达到 82270 辆，首次突破 8 万辆，刷新上市以来单月新高，并打破 2016 年 12 月哈弗 H6 创下的 80495 辆中国乘用车单月销量纪录。另外，吉利银河 11 月整体销量为 163386 辆，同比增长 23%，全球累计销量突破 300 万。星愿最初于 2024 年 10 月上市，定位 A0 级纯电小车，2026 款于 5 月 28 日推出，指导价区间 6.48 万至 9.48 万元。与过去 A0 级车型以低价和基础代步为核心卖点不同，星愿在入门版本上即提供后置后驱、独立悬架和液冷电池，高配车型则覆盖长续航、辅助驾驶和智能座舱等功能。乘联分会数据显示，2026 年 9 月 A0 级纯电动车批发销量 39.6" data-title="全品类车型销冠：吉利星愿 11 月销量 82270 辆，打破哈弗 H6 保持十年的单月纪录" data-date="12-02 18:31" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-02 18:31</span>
          <span class="news-item-title">全品类车型销冠：吉利星愿 11 月销量 82270 辆，打破哈弗 H6 保持十年的单月纪录</span>
          <span class="news-value-point">💡 IT之家 12 月 2 日消息，吉利官方今日宣布，吉利星愿 11 月销量达到 82270 辆，首次突破 8 万辆，刷新上市以来单月新高，并打破 …</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/peripherals/printers/qr-code-stickers-on-some-xerox-uk-printers-reroute-to-adult-website-firm-allegedly-let-domain-registry-expire-new-owner-buys-url-to-siphon-to-nsfw-site" target="_blank" rel="noopener" data-cat="zonghe" data-summary="一位匿名所有者购买了此前由施乐实体拥有的一个域名，并将其转变为成人网站。" data-title="QR code stickers on some Xerox UK printers reroute to adult website — firm allegedly let domain registry expire, new owner buys URL to siphon to NSFW site" data-date="12-02 18:30" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-02 18:30</span>
          <span class="news-item-title">一些Xerox UK打印机上的二维码贴纸会重定向至成人网站——据称该公司让域名注册过期，新所有者购买了该网址，将其导向NSFW网站</span>
          <span class="news-item-title-en">QR code stickers on some Xerox UK printers reroute to adult website — firm allegedly let domain registry expire, new owner buys URL to siphon to NSFW site</span>
          <span class="news-value-point">💡 一位匿名所有者购买了此前由施乐实体拥有的一个域名，并将其转变为成人网站</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-02/10741517.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网宁夏灵武12月2日电 (记者 李佩珊)12月2日一早，宁夏银川灵武市崇兴镇大寨子集市比往日醒得更早。八宝茶的甜香混着油香、馓子的热气在人堆里打转，十里八乡的乡亲拎着布袋往集市深处走。" data-title="赶一场“文明大集” 宁夏灵武移风易俗宣传月启幕" data-date="12-02 18:29" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-02 18:29</span>
          <span class="news-item-title">赶一场“文明大集” 宁夏灵武移风易俗宣传月启幕</span>
          <span class="news-value-point">💡 中新网宁夏灵武12月2日电 (记者 李佩珊)12月2日一早，宁夏银川灵武市崇兴镇大寨子集市比往日醒得更早</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-02/10741515.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网西安12月2日电 题：从一张躺椅到一间驿站 西安站温情服务旅客出行路" data-title="从一张躺椅到一间驿站 西安站温情服务旅客出行路" data-date="12-02 18:28" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-02 18:28</span>
          <span class="news-item-title">从一张躺椅到一间驿站 西安站温情服务旅客出行路</span>
          <span class="news-value-point">💡 中新网西安12月2日电 题：从一张躺椅到一间驿站 西安站温情服务旅客出行路</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-02/10741514.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网银川12月2日电 (记者 李佩珊)记者2日从宁夏银川市政府办公室获悉，全新印发的《银川市安全生产领域举报奖励实施办法(试行)》(下称《办法》)鼓励社会公众参与安全生产监督，对查实的重大事故隐患、安全生产违法行为以及瞒报谎报生产安全事故给予奖励，奖励上限为30万元。" data-title="银川出台安全生产举报奖励新规 最高可奖30万元" data-date="12-02 18:27" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-02 18:27</span>
          <span class="news-item-title">银川出台安全生产举报奖励新规 最高可奖30万元</span>
          <span class="news-value-point">💡 中新网银川12月2日电 (记者 李佩珊)记者2日从宁夏银川市政府办公室获悉，全新印发的《银川市安全生产领域举报奖励实施办法(试行)》(下称《办法…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/035/885.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 2 日消息，微信鸿蒙版 App 今日在华为应用市场（App Gallery）发布了 8.0.24.45 (8394797) 版本邀测升级（需收到短信通知后点击链接跳转安装），测试时间为 2026/12/2-2027/1/1。和往常一样，本次更新的说明依旧为“修复了一些已知问题”。据博主 @伤心萨摩耶、MeoW 整理，8.0.24 版本的微信新增了如下特性：1.设置＞朋友权限变更为通讯录权限；2.我＞收藏＞笔记点击右上角三点新增小图模式、大图模式切换；3.视频号＞发起直播＞更多＞互动与变现新增奖品；4.视频号评论区左上角新增“问小微”入口（逐步开放）；5.发现＞直播预览界面支持长按直播预览卡片快捷转发给朋友或分享到朋友圈；6.发现＞听一听＞搜索底部新增“按住问小微”，可按住" data-title="微信鸿蒙版 App 获 8.0.24.45 邀测升级，朋友圈图片灰度支持“问小微”功能等" data-date="12-02 18:26" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-02 18:26</span>
          <span class="news-item-title">微信鸿蒙版 App 获 8.0.24.45 邀测升级，朋友圈图片灰度支持“问小微”功能等</span>
          <span class="news-value-point">💡 IT之家 12 月 2 日消息，微信鸿蒙版 App 今日在华为应用市场（App Gallery）发布了 8.0.24.45 (8394797) …</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/035/880.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 2 日消息，富士胶片今日发布了富士 X-T6 相机与富士龙 XF 50-140mm F2.8 R LM OIS WR II 镜头。富士 X-T6 相机单机身售价 13390 元，将于 12 月 17 日上市；富士龙 XF 50-140mm F2.8 R LM OIS WR II 镜头售价 10690 元，将于 1 月中下旬上市。IT之家附两款新品介绍：富士 X-T6 相机富士 X-T6 相机搭载新开发的 4020 万像素背照式“X-Trans CMOS 6 HR”传感器，以及高速“X-Processor 6”影像处理器。X-T6 引入了新的“高 ISO 降噪”、“区域优化动态范围”设置，以及新推出的“FORTE CHROME”胶片模拟模式。X-T6 的自动对焦算法进行了大" data-title="富士发布 X-T6 相机与 XF 50-140mm F2.8 II 镜头，13390 / 10690 元" data-date="12-02 18:25" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-02 18:25</span>
          <span class="news-item-title">富士发布 X-T6 相机与 XF 50-140mm F2.8 II 镜头，13390 / 10690 元</span>
          <span class="news-value-point">💡 IT之家 12 月 2 日消息，富士胶片今日发布了富士 X-T6 相机与富士龙 XF 50-140mm F2.8 R LM OIS WR II …</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/cricket/live-blog/12040/13618863/australia-vs-england-fifth-t20-live-latest-cricket-score-and-updates-from-canberra-as-thomas-rew-makes-debut-and-tom-banton-captains" target="_blank" rel="noopener" data-cat="zonghe" data-summary="England slump to 12-5 chasing 165 after Australia&#39;s late collapse LIVE!" data-title="England slump to 12-5 chasing 165 after Australia&#39;s late collapse LIVE!" data-date="12-02 18:10" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-02 18:10</span>
          <span class="news-item-title">澳大利亚队在比赛后期崩盘，英格兰队在追逐165分时以12-5落后，正在直播！</span>
          <span class="news-item-title-en">England slump to 12-5 chasing 165 after Australia's late collapse LIVE!</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-02/10741504.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网银川12月2日电 (记者 于晶)12月2日，记者从宁夏农林科学院获悉，该院动物科学与动物疫病防治研究所团队研发的“哺乳期犊牛脾肺系中兽医保健技术”，入选2026年科学养殖减抗替抗案例集。该成果在福州举办的第四届中兽医药传承创新发展大会上发布。" data-title="宁夏中兽医保健技术入选全国科学养殖减抗替抗案例集" data-date="12-02 18:03" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-02 18:03</span>
          <span class="news-item-title">宁夏中兽医保健技术入选全国科学养殖减抗替抗案例集</span>
          <span class="news-value-point">💡 中新网银川12月2日电 (记者 于晶)12月2日，记者从宁夏农林科学院获悉，该院动物科学与动物疫病防治研究所团队研发的“哺乳期犊牛脾肺系中兽医保…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/02/us/politics/supreme-court-semiautomatic-rifles.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="两起重大的第二修正案案件正在检验州和地方法律的合宪性，其中一起案件来自康涅狄格州，该州在桑迪胡克小学发生大规模枪击事件后通过了相关法律。" data-title="Supreme Court to Consider Constitutionality of Bans on AR" data-date="12-02 18:03" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-02 18:03</span>
          <span class="news-item-title">最高法院将审议AR禁令的合宪性</span>
          <span class="news-item-title-en">Supreme Court to Consider Constitutionality of Bans on AR</span>
          <span class="news-value-point">💡 两起重大的第二修正案案件正在检验州和地方法律的合宪性，其中一起案件来自康涅狄格州，该州在桑迪胡克小学发生大规模枪击事件后通过了相关法律</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-02 19:01（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
