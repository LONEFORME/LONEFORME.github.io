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
      <span>2026-12-29 23:54 抓取更新</span>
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
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×21 · 天空体育×10</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.nytimes.com/2026/12/29/world/middleeast/hezbollah-rebuilding-syria.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="巴沙尔·阿萨德在叙利亚的垮台被视为对黎巴嫩武装分子及其支持者伊朗的打击。《纽约时报》的调查发现，真主党利用该政权的残余力量进行了重建。" data-title="Hezbollah Rebuilt With Aid of Ousted Assad’s Regime’s Arms in Syria" data-date="12-29 23:51" data-source="纽约时报">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
        <span class="hero-featured-date">🕒 12-29 23:51</span>
      </div>
      <h2 class="hero-featured-title">真主党在叙利亚被推翻的阿萨德政权的武器援助下重建</h2>
      <div class="hero-featured-title-en">Hezbollah Rebuilt With Aid of Ousted Assad’s Regime’s Arms in Syria</div>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.ithome.com/1/049/430.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 29 日消息，乐享科技旗下 Zeroth 元点机器人今日在苏州举行 5,000 台人形机器人量产下线交付仪式。官方表示，这一节点标志着元点 M1 成为全球首款达成这一量产规模的消费级人形机器人。目前，乐享科技已累计完成百余项原创专利布局，其中发明专利占比超 70%。在发布会现场，元点机器人还邀请媒体和用户走进元点自建的人形机器人量产工厂，成为全球首家向媒体全链路开放自建量产工厂的消费级人形机器人企业。IT之家从元点机器人官方获悉，元点机器人自建了约 2,000 平方米的元点机器人自主量产工厂，目前日产能保持超过 100 台。作为参考，今年 1 月，元点在美国发布了人形机器人 M1。该机器人高度约 38.1cm，起售价 2,899 美元（IT之家注：现汇率约合 19,399" data-title="元点机器人官宣达成全球首个 5000 台消费级人形机器人量产交付" data-date="12-29 22:56" data-source="IT之家">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-cn">🇨🇳 IT之家</span>
      </div>
      <p class="hero-sub-title">元点机器人官宣达成全球首个 5000 台消费级人形机器人量产交付</p>
    </a>
    <a class="hero-sub-card" href="https://www.bbc.co.uk/sport/football/articles/c90kkgz05eg3o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="切尔西后卫韦斯利·福法纳（Wesley Fofana）向球迷道歉，称在上个月接受一位YouTuber的争议性采访后“保持沉默是一个错误”。" data-title="&#39;Mistake to stay quiet&#39; - Fofana apologises to Chelsea fans" data-date="12-29 22:17" data-source="BBC">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-bbc">🇬🇧 BBC</span>
      </div>
      <p class="hero-sub-title">“保持沉默是错误的”——福法纳向切尔西球迷道歉</p>
    </a>
    <a class="hero-sub-card" href="https://www.nytimes.com/2026/12/29/world/americas/cuba-strikes-blackouts-food-economy.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="在周一的军事打击之前，古巴人已经忍受了数月的停电、排队买粮和物价飞涨。这些苦难也对古巴政府的生存构成威胁。" data-title="U.S. Attack on Cuba Comes After Year of Economic Crisis and Blackouts" data-date="12-29 23:47" data-source="纽约时报">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
      </div>
      <p class="hero-sub-title">美国对古巴的袭击发生在一年的经济危机和停电之后</p>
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
        <a class="news-item" href="https://www.nytimes.com/2026/12/29/world/middleeast/hezbollah-rebuilding-syria.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="巴沙尔·阿萨德在叙利亚的垮台被视为对黎巴嫩武装分子及其支持者伊朗的打击。《纽约时报》的调查发现，真主党利用该政权的残余力量进行了重建。" data-title="Hezbollah Rebuilt With Aid of Ousted Assad’s Regime’s Arms in Syria" data-date="12-29 23:51" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-29 23:51</span>
          <span class="news-item-title">真主党在叙利亚被推翻的阿萨德政权的武器援助下重建</span>
          <span class="news-item-title-en">Hezbollah Rebuilt With Aid of Ousted Assad’s Regime’s Arms in Syria</span>
          <span class="news-value-point">💡 巴沙尔·阿萨德在叙利亚的垮台被视为对黎巴嫩武装分子及其支持者伊朗的打击</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-29/10756944.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社莫斯科12月29日电 俄罗斯总统普京29日同古巴国家主席迪亚斯-卡内尔通电话，表达了对古巴政府和人民的坚定支持。" data-title="普京与古巴国家主席通话" data-date="12-29 23:46" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-29 23:46</span>
          <span class="news-item-title">普京与古巴国家主席通话</span>
          <span class="news-value-point">💡 中新社莫斯科12月29日电 俄罗斯总统普京29日同古巴国家主席迪亚斯-卡内尔通电话，表达了对古巴政府和人民的坚定支持</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-29/10756926.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="新华社快讯：联合国安理会29日就古巴局势举行紧急会议。" data-title="联合国安理会就古巴局势举行紧急会议" data-date="12-29 23:10" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-29 23:10</span>
          <span class="news-item-title">联合国安理会就古巴局势举行紧急会议</span>
          <span class="news-value-point">💡 新华社快讯：联合国安理会29日就古巴局势举行紧急会议</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/29/technology/musk-altman-zuckerberg-congress-ai-safety.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="在由民主党领导的新一届众议院举行的第一次重要听证会上，议员们将于2月对科技公司高管进行严厉质询，因为人们对其技术的担忧日益加剧。" data-title="Musk, Altman, Zuckerberg and Others to Testify in Congress on A.I. Safety" data-date="12-29 23:03" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-29 23:03</span>
          <span class="news-item-title">马斯克、奥特曼、扎克伯格等人将在国会就人工智能安全问题作证</span>
          <span class="news-item-title-en">Musk, Altman, Zuckerberg and Others to Testify in Congress on A.I. Safety</span>
          <span class="news-value-point">💡 在由民主党领导的新一届众议院举行的第一次重要听证会上，议员们将于2月对科技公司高管进行严厉质询，因为人们对其技术的担忧日益加剧</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-29/10756909.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月29日电 题：巴基斯坦航天员齐尚·阿里：从太空归来，向孩子们讲述梦想" data-title="巴基斯坦航天员齐尚·阿里：从太空归来，向孩子们讲述梦想" data-date="12-29 22:16" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-29 22:16</span>
          <span class="news-item-title">巴基斯坦航天员齐尚·阿里：从太空归来，向孩子们讲述梦想</span>
          <span class="news-value-point">💡 中新社北京12月29日电 题：巴基斯坦航天员齐尚·阿里：从太空归来，向孩子们讲述梦想</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-29/10756913.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="“吃中餐时我们围坐一桌，加深了友谊，也巩固了亲情。”" data-title="欢迎来中餐馆｜中国味道 融入各国民众烟火日常" data-date="12-29 22:07" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-29 22:07</span>
          <span class="news-item-title">欢迎来中餐馆｜中国味道 融入各国民众烟火日常</span>
          <span class="news-value-point">💡 “吃中餐时我们围坐一桌，加深了友谊，也巩固了亲情</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/c5744kdrkerpo/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="shizheng" data-summary="贝安德称，英国政府尚未看到足以证明美国采取军事行动有正当理由的证据。" data-title="跨党派施压后 贝安德称英国“不能支持”美国轰炸古巴" data-date="12-29 21:59" data-source="BBC">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-29 21:59</span>
          <span class="news-item-title">跨党派施压后 贝安德称英国“不能支持”美国轰炸古巴</span>
          <span class="news-value-point">💡 贝安德称，英国政府尚未看到足以证明美国采取军事行动有正当理由的证据</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-29/10756907.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="12月29日，外交部发言人毛宁主持例行记者会。有记者就澜沧江-湄公河合作第五次领导人会议有关情况提问。" data-title="外交部介绍澜沧江－湄公河合作第五次领导人会议相关情况" data-date="12-29 21:56" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-29 21:56</span>
          <span class="news-item-title">外交部介绍澜沧江－湄公河合作第五次领导人会议相关情况</span>
          <span class="news-value-point">💡 12月29日，外交部发言人毛宁主持例行记者会</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-29/10756900.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月29日电 (记者 郭超凯)美军28日对古巴发动精准打击。事件发生后，中国外交部28日第一时间阐明严正立场，敦促美方立即停止对古巴的军事行动、封锁制裁等任何形式的胁迫施压。" data-title="中方谴责美国对古巴发动打击 专家：中国站在公平正义一边" data-date="12-29 21:50" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-29 21:50</span>
          <span class="news-item-title">中方谴责美国对古巴发动打击 专家：中国站在公平正义一边</span>
          <span class="news-value-point">💡 中新社北京12月29日电 (记者 郭超凯)美军28日对古巴发动精准打击</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-29/10756873.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="2026年的大国关系，有诸多历史性大事件。中美两国构建“建设性战略稳定关系”，中俄元首四次会晤，中俄美元首历史上首次会晤并发表《中俄美元首和平宣言》。大国之大，既在于能力，更在于如何运用能力。中国始终从大国对世界的责任出发，为和平尽责，为合作聚力。" data-title="大国外交2026｜大国关系" data-date="12-29 21:48" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-29 21:48</span>
          <span class="news-item-title">大国外交2026｜大国关系</span>
          <span class="news-value-point">💡 2026年的大国关系，有诸多历史性大事件</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-29/10756850.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月29日电 (记者 李京泽)“要修好‘心学’强党性。”12月24日至25日，中共中央政治局召开民主生活会，中共中央总书记习近平如是强调。" data-title="（近观中国）修好“心学”，习近平在民主生活会上提的这项要求有深意" data-date="12-29 21:17" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-29 21:17</span>
          <span class="news-item-title">（近观中国）修好“心学”，习近平在民主生活会上提的这项要求有深意</span>
          <span class="news-value-point">💡 中新社北京12月29日电 (记者 李京泽)“要修好‘心学’强党性</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-29/10756881.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月29日电 据美国《华盛顿邮报》28日报道，美国国会参议院外交关系委员会候任主席、民主党籍参议员克里斯·孔斯已要求美国国务卿鲁比奥出席听证会，就伊朗战争及本周美国对古巴采取军事行动打击等问题接受质询。" data-title="涉对古巴动武，鲁比奥被美参议院传唤" data-date="12-29 21:07" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-29 21:07</span>
          <span class="news-item-title">涉对古巴动武，鲁比奥被美参议院传唤</span>
          <span class="news-value-point">💡 中新网12月29日电 据美国《华盛顿邮报》28日报道，美国国会参议院外交关系委员会候任主席、民主党籍参议员克里斯·孔斯已要求美国国务卿鲁比奥出席…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-29/10756875.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月29日电 据英国《每日电讯报》29日报道，古巴革命领袖劳尔·卡斯特罗已指示家人：若美军入侵古巴，就将他杀死，以免被活捉。" data-title="外媒：古巴革命领袖已指示家人“若美军入侵古巴，就杀死他”" data-date="12-29 21:01" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-29 21:01</span>
          <span class="news-item-title">外媒：古巴革命领袖已指示家人“若美军入侵古巴，就杀死他”</span>
          <span class="news-value-point">💡 中新网12月29日电 据英国《每日电讯报》29日报道，古巴革命领袖劳尔·卡斯特罗已指示家人：若美军入侵古巴，就将他杀死，以免被活捉</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-29/10756870.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月29日电 综合报道，日本首相高市早苗当地时间28日晚在首相官邸接受媒体采访时，回避就美国军事打击古巴一事作出评价，遭到日本日本政界人士批评“对美依附”，“是非不分”。" data-title="高市早苗遭日本政界批评：对美国依附到是非不分的地步" data-date="12-29 20:54" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-29 20:54</span>
          <span class="news-item-title">高市早苗遭日本政界批评：对美国依附到是非不分的地步</span>
          <span class="news-value-point">💡 中新网12月29日电 综合报道，日本首相高市早苗当地时间28日晚在首相官邸接受媒体采访时，回避就美国军事打击古巴一事作出评价，遭到日本日本政界人…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-29/10756849.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京12月29日电 (记者 周昕 谢雁冰)国务院关于促进公立医院改革和发展工作情况的报告29日提请十四届全国人大常委会会议审议。报告称，2025年全国公立医院卫生人员总数达717万人，占医院卫生人员总数的比例超过70%，学历层次、职称结构持续优化。" data-title="国务院报告：2025年全国公立医院卫生人员总数达717万人" data-date="12-29 20:45" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-29 20:45</span>
          <span class="news-item-title">国务院报告：2025年全国公立医院卫生人员总数达717万人</span>
          <span class="news-value-point">💡 中新网北京12月29日电 (记者 周昕 谢雁冰)国务院关于促进公立医院改革和发展工作情况的报告29日提请十四届全国人大常委会会议审议</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.ithome.com/1/049/430.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 29 日消息，乐享科技旗下 Zeroth 元点机器人今日在苏州举行 5,000 台人形机器人量产下线交付仪式。官方表示，这一节点标志着元点 M1 成为全球首款达成这一量产规模的消费级人形机器人。目前，乐享科技已累计完成百余项原创专利布局，其中发明专利占比超 70%。在发布会现场，元点机器人还邀请媒体和用户走进元点自建的人形机器人量产工厂，成为全球首家向媒体全链路开放自建量产工厂的消费级人形机器人企业。IT之家从元点机器人官方获悉，元点机器人自建了约 2,000 平方米的元点机器人自主量产工厂，目前日产能保持超过 100 台。作为参考，今年 1 月，元点在美国发布了人形机器人 M1。该机器人高度约 38.1cm，起售价 2,899 美元（IT之家注：现汇率约合 19,399" data-title="元点机器人官宣达成全球首个 5000 台消费级人形机器人量产交付" data-date="12-29 22:56" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-29 22:56</span>
          <span class="news-item-title">元点机器人官宣达成全球首个 5000 台消费级人形机器人量产交付</span>
          <span class="news-value-point">💡 IT之家 12 月 29 日消息，乐享科技旗下 Zeroth 元点机器人今日在苏州举行 5,000 台人形机器人量产下线交付仪式</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/049/429.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 29 日消息，字节跳动今日发文，宣布正式推出 SeedWorld 世界模型，并探索 Programmable World Model（可编程世界模型）新范式。世界模型不仅需要模拟真实世界的外观，还需要理解并呈现世界运行的内在规律。据字节官方介绍，SeedWorld 支持生成具有高真实感、原生音效和清晰几何结构的动态世界，允许用户精准控制场景空间布局、物体运动、相机视角及事件逻辑。SeedWorld 具备世界场景生成和多视角一致性呈现能力，可模拟物理规律并进行长时间场景推演。官方称，该模型在多项公开世界模型基准测试中取得最佳成绩，涉及物理预测、视听物理、相机控制、交互导航和长时模拟等方面。在场景构建方面，SeedWorld 支持通过文本提示词、图片、视频、草图和三维几何体创" data-title="字节跳动发布 SeedWorld 世界模型：支持 4D 场景构建、子弹时间及多视角生成" data-date="12-29 22:53" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-29 22:53</span>
          <span class="news-item-title">字节跳动发布 SeedWorld 世界模型：支持 4D 场景构建、子弹时间及多视角生成</span>
          <span class="news-value-point">💡 IT之家 12 月 29 日消息，字节跳动今日发文，宣布正式推出 SeedWorld 世界模型，并探索 Programmable World M…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/049/428.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 29 日消息，蔚来宣布为当前 Banyan 榕 3.5.0 及以上的 ES6、EC7、ET7、ES8、ET5、ET5T 车主开启 Banyan 榕 4.0.0 CN 版本的分批次推送（EC6 与 ES7 因备案流程尚未启动）。这是 Banyan 榕智能系统的第 44 个版本，覆盖智能辅助驾驶与智能座舱两大板块，新增及优化功能超过 40 项。本次升级的核心是辅助驾驶技术架构全面切换至蔚来世界模型 NWM 3.0。NWM 3.0 引入 Tubelet 时空联合编码与 4D 时空压缩技术，将注意力机制的端侧计算资源降低 36 倍，同时通过算法、芯片与底盘控制的整车联合优化，实现底盘控制时延降低 78%、整车控制时延下降 54%。在训练端，新版本采用显式空间与隐式空间双闭环强化学" data-title="蔚来 Banyan 榕 4.0.0 开启推送：更新超 40 项功能，世界模型 NWM 3.0 正式上车" data-date="12-29 22:47" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-29 22:47</span>
          <span class="news-item-title">蔚来 Banyan 榕 4.0.0 开启推送：更新超 40 项功能，世界模型 NWM 3.0 正式上车</span>
          <span class="news-value-point">💡 IT之家 12 月 29 日消息，蔚来宣布为当前 Banyan 榕 3.5.0 及以上的 ES6、EC7、ET7、ES8、ET5、ET5T 车主…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/software/programming/hobbyists-run-neural-networks-and-doom-inside-1985s-super-mario-bros-game-controller-only-memory-exploit-injects-code-right-into-nes-ram" target="_blank" rel="noopener" data-cat="keji" data-summary="一项借助工具的速通挑战揭示了《超级马里奥兄弟》中的一种新的任意代码执行方法，让玩家仅通过控制器输入即可注入6502条指令。爱好者们现在正在利用这一漏洞来运行神经网络、微型语言模组。" data-title="Hobbyists run neural networks and DOOM inside 1985&#39;s Super Mario Bros. game — controller-only memory exploit injects code right into NES RAM" data-date="12-29 22:46" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-29 22:46</span>
          <span class="news-item-title">爱好者在1985年的《超级马里奥兄弟》游戏中运行神经网络和《毁灭战士》——仅限控制器的内存漏洞利用将代码直接注入NES RAM</span>
          <span class="news-item-title-en">Hobbyists run neural networks and DOOM inside 1985's Super Mario Bros. game — controller-only memory exploit injects code right into NES RAM</span>
          <span class="news-value-point">💡 一项借助工具的速通挑战揭示了《超级马里奥兄弟》中的一种新的任意代码执行方法，让玩家仅通过控制器输入即可注入6502条指令</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/data-centers/big-tech-offers-up-to-usd295-000-a-year-salaries-for-community-managers-to-win-over-residents-near-data-centers-anthropic-openai-and-meta-ramp-up-local-outreach-amid-over-500-bans-and-moratoriums" target="_blank" rel="noopener" data-cat="keji" data-summary="Anthropic、OpenAI 和其他科技公司正在花费数十万美元，用于聘请人员来帮助他们使数据中心更易被周边社区接受。" data-title="Big Tech offers up to $295,000 a year salaries for community managers to win over residents near data centers — Anthropic, OpenAI, and Meta ramp up local outreach amid over 500 bans and moratoriums" data-date="12-29 22:15" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-29 22:15</span>
          <span class="news-item-title">大型科技公司为社区经理提供高达29.5万美元的年薪，以赢得数据中心附近居民的支持——Anthropic、OpenAI和Meta在超过500项禁令和暂停措施的情况下加大了本地宣传力度。</span>
          <span class="news-item-title-en">Big Tech offers up to $295,000 a year salaries for community managers to win over residents near data centers — Anthropic, OpenAI, and Meta ramp up local outreach amid over 500 bans and moratoriums</span>
          <span class="news-value-point">💡 Anthropic、OpenAI 和其他科技公司正在花费数十万美元，用于聘请人员来帮助他们使数据中心更易被周边社区接受</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/games/1063188/sony-playstation-policy-update-ai-training" target="_blank" rel="noopener" data-cat="keji" data-summary="索尼可能在过去几个月里一直在使用从PlayStation账户自动收集的个人数据来训练其人工智能系统，尽管上周才告知用户这一变化。根据发送给PlayStation用户的通知（i" data-title="PlayStation has been training AI on your personal data for months" data-date="12-29 21:57" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-29 21:57</span>
          <span class="news-item-title">PlayStation 已经使用您的个人数据训练人工智能数月之久</span>
          <span class="news-item-title-en">PlayStation has been training AI on your personal data for months</span>
          <span class="news-value-point">💡 索尼可能在过去几个月里一直在使用从PlayStation账户自动收集的个人数据来训练其人工智能系统，尽管上周才告知用户这一变化</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/gpus/free-tool-unlocks-disabled-cuda-cores-on-rtx-40-series-gpus-without-a-vbios-flash-rtx-4080-hits-rtx-4080-super-core-count-while-rtx-4050-laptop-gains-20-percent-more-cores" target="_blank" rel="noopener" data-cat="keji" data-summary="通过免费的nv-uefi-unlocker工具，改装者正在启用Nvidia GeForce RTX 40系列GPU上被禁用的CUDA核心。" data-title="Free tool unlocks disabled CUDA cores on RTX 40-series GPUs without a VBIOS flash" data-date="12-29 21:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-29 21:00</span>
          <span class="news-item-title">免费工具无需刷写VBIOS即可解锁RTX 40系列GPU的禁用CUDA核心</span>
          <span class="news-item-title-en">Free tool unlocks disabled CUDA cores on RTX 40-series GPUs without a VBIOS flash</span>
          <span class="news-value-point">💡 通过免费的nv-uefi-unlocker工具，改装者正在启用Nvidia GeForce RTX 40系列GPU上被禁用的CUDA核心</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/ai-artificial-intelligence/1058674/claude-docs-slides-office-suite-ai-slop" target="_blank" rel="noopener" data-cat="keji" data-summary="Claude版的Google Docs非常合理。如果你在工作中与Claude相处的时间很多，而我知道有这样的人，那么为什么不在聊天机器人旁边有一个方便的地方来创建可共享的文档呢？但有些难以捉摸的东西一直在困扰着我，" data-title="Claude’s office suite is a logical step toward workplace slopification" data-date="12-29 21:00" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-29 21:00</span>
          <span class="news-item-title">Claude 的办公套件是朝着工作场所简化方向迈出的合乎逻辑的一步</span>
          <span class="news-item-title-en">Claude’s office suite is a logical step toward workplace slopification</span>
          <span class="news-value-point">💡 Claude版的Google Docs非常合理</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/policy/1062287/democrats-congress-tech-policy-ai-data-centers" target="_blank" rel="noopener" data-cat="keji" data-summary="在2026年中期选举中，民主党人在大科技公司和人工智能监管问题上大放厥词。到了1月3日，他们将有机会将这些计划付诸实施。这场选举的主导信息是问责制和可负担性，其中一些" data-title="A guide to Congress’ big plans for Big Tech" data-date="12-29 21:00" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-29 21:00</span>
          <span class="news-item-title">国会对大型科技公司宏大计划的指南</span>
          <span class="news-item-title-en">A guide to Congress’ big plans for Big Tech</span>
          <span class="news-value-point">💡 在2026年中期选举中，民主党人在大科技公司和人工智能监管问题上大放厥词</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/ai-artificial-intelligence/1063167/anthropic-claude-umber-finch-module-device-scanner" target="_blank" rel="noopener" data-cat="keji" data-summary="在人们将检测功能称为“间谍软件”并引发强烈反弹后，Anthropic已从Claude Desktop应用中删除了一个侵入性模块，该模块曾被用于在用户不知情的情况下收集某些用户设备的信息。未公开的“Umber Finch”模块" data-title="Anthropic removes Claude feature that silently scanned your devices" data-date="12-29 19:11" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-29 19:11</span>
          <span class="news-item-title">Anthropic移除了Claude在后台悄悄扫描您设备的该功能</span>
          <span class="news-item-title-en">Anthropic removes Claude feature that silently scanned your devices</span>
          <span class="news-value-point">💡 在人们将检测功能称为“间谍软件”并引发强烈反弹后，Anthropic已从Claude Desktop应用中删除了一个侵入性模块，该模块曾被用于在…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/29/technology/nvidia-jensen-huang-megaspeed-china-ai-chips.html" target="_blank" rel="noopener" data-cat="keji" data-summary="内部文件显示，Megaspeed高管Alice Huang在Huang先生和其他人的帮助下，将她名不见经传的新加坡公司转变为向中国输送美国人工智能芯片的渠道。" data-title="How Megaspeed Became a Conduit for Nvidia Chips to China" data-date="12-29 18:01" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-29 18:01</span>
          <span class="news-item-title">Megaspeed如何成为英伟达芯片进入中国的渠道</span>
          <span class="news-item-title-en">How Megaspeed Became a Conduit for Nvidia Chips to China</span>
          <span class="news-value-point">💡 内部文件显示，Megaspeed高管Alice Huang在Huang先生和其他人的帮助下，将她名不见经传的新加坡公司转变为向中国输送美国人工智…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-29/10756686.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="中新网12月29日电(燕新台)美国总统特朗普当地时间27日在社交媒体发文称，他不会签署《2026年出口管制现代化法案》，理由是“它没有必要，且会严重损害美中关系”。他强调，几乎所有芯片都是中国台湾制造。另据新加坡《联合早报》报道，特朗普还称，“无论你喜不喜欢，台湾都被所有人视为中国的一部分”。" data-title="特朗普接连称“中国台湾”，民进党崩溃一次又一次" data-date="12-29 16:43" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-29 16:43</span>
          <span class="news-item-title">特朗普接连称“中国台湾”，民进党崩溃一次又一次</span>
          <span class="news-value-point">💡 中新网12月29日电(燕新台)美国总统特朗普当地时间27日在社交媒体发文称，他不会签署《2026年出口管制现代化法案》，理由是“它没有必要，且会…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/049/223.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 29 日消息，深度操作系统昨日发布 deepin 27 前瞻，提出打造面向各类 AI Agent 的操作系统安全底座 ——Agent OS。该方案围绕系统上下文、任务执行、权限管理、记忆和安全审计等能力展开，希望通过操作系统层面的统一管理，让不同 Agent 在获得系统能力的同时，受到可追踪、可撤销的权限约束。据深度 deepin 官方介绍，小 U 同学已经历多个版本迭代：1.0 主要提供 AI 问答能力，2.0 开始支持文档编写和应用调用，3.0 则进一步具备任务规划与执行能力。随着 Agent 从提供建议转向直接操作电脑，如何获取完整上下文、保证任务稳定执行、管理权限以及追踪操作记录，成为系统层面需要解决的问题。deepin 将 Agent OS 定义为操作系统内部专" data-title="深度 deepin 27 系统前瞻：锚定 Agent OS，计划向 ChatGPT、Claude、WorkBuddy 等智能体开放系统上下文与安全能力" data-date="12-29 16:20" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-29 16:20</span>
          <span class="news-item-title">深度 deepin 27 系统前瞻：锚定 Agent OS，计划向 ChatGPT、Claude、WorkBuddy 等智能体开放系统上下文与安全能力</span>
          <span class="news-value-point">💡 IT之家 12 月 29 日消息，深度操作系统昨日发布 deepin 27 前瞻，提出打造面向各类 AI Agent 的操作系统安全底座 ——A…</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/520025.html" target="_blank" rel="noopener" data-cat="keji" data-summary="国产算力快速适配" data-title="视频模型新源神来了！Sand.ai开源MAGI" data-date="12-29 14:47" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-29 14:47</span>
          <span class="news-item-title">视频模型新源神来了！Sand.ai开源MAGI</span>
          <span class="news-value-point">💡 国产算力快速适配</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cwm22y797r2lo/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="keji" data-summary="特朗普（Donald Trump；川普）表态拒绝签署国会通过的芯片出口管制法案，却又不愿否决。他强调美中关系与农民利益优先，并把台湾芯片说成“中国（台湾！）制造”。他是否真正在意的是短期贸易成果与稀土杠杆？而台湾是否被当成美中谈判的筹码？" data-title="特朗普拒签芯片管制法案：对北京示好，还是把台湾当筹码？" data-date="12-29 13:47" data-source="BBC">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-29 13:47</span>
          <span class="news-item-title">特朗普拒签芯片管制法案：对北京示好，还是把台湾当筹码？</span>
          <span class="news-value-point">💡 特朗普（Donald Trump</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c90kkgz05eg3o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="切尔西后卫韦斯利·福法纳（Wesley Fofana）向球迷道歉，称在上个月接受一位YouTuber的争议性采访后“保持沉默是一个错误”。" data-title="&#39;Mistake to stay quiet&#39; - Fofana apologises to Chelsea fans" data-date="12-29 22:17" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-29 22:17</span>
          <span class="news-item-title">“保持沉默是错误的”——福法纳向切尔西球迷道歉</span>
          <span class="news-item-title-en">'Mistake to stay quiet' - Fofana apologises to Chelsea fans</span>
          <span class="news-value-point">💡 切尔西后卫韦斯利·福法纳（Wesley Fofana）向球迷道歉，称在上个月接受一位YouTuber的争议性采访后“保持沉默是一个错误”</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/12507208/football-latest-news-gossip" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Balogun controversy had negative impact on USA&#39;s World Cup, admits Pochettino" data-title="Balogun controversy had negative impact on USA&#39;s World Cup, admits Pochettino" data-date="12-29 22:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-29 22:00</span>
          <span class="news-item-title">波切蒂诺承认，巴洛贡的争议对美国队的世界杯征程产生了负面影响</span>
          <span class="news-item-title-en">Balogun controversy had negative impact on USA's World Cup, admits Pochettino</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025501/liverpool-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Liverpool latest: Iraola waiting on key players ahead trip to Aston Villa" data-title="Liverpool latest: Iraola waiting on key players ahead trip to Aston Villa" data-date="12-29 21:40" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-29 21:40</span>
          <span class="news-item-title">利物浦最新消息：伊拉奥拉在球队前往阿斯顿维拉客场比赛前等待关键球员的归队</span>
          <span class="news-item-title-en">Liverpool latest: Iraola waiting on key players ahead trip to Aston Villa</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13628325/wesley-fofana-chelsea-defender-apologises-to-fans-and-the-club-and-admits-his-message-was-wrong-in-youtube-interview" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="韦斯利·福法纳就其与一位 YouTuber 的争议性采访向切尔西球迷道歉。" data-title="&#39;My message was wrong&#39;: Fofana apologises to Chelsea fans over interview" data-date="12-29 21:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-29 21:30</span>
          <span class="news-item-title">“我的话错了”：福法纳就采访言论向切尔西球迷道歉</span>
          <span class="news-item-title-en">'My message was wrong': Fofana apologises to Chelsea fans over interview</span>
          <span class="news-value-point">💡 韦斯利·福法纳就其与一位 YouTuber 的争议性采访向切尔西球迷道歉</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13025497/chelsea-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Chelsea latest: Joao Pedro avoids serious knee injury" data-title="Chelsea latest: Joao Pedro avoids serious knee injury" data-date="12-29 20:19" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-29 20:19</span>
          <span class="news-item-title">切尔西最新消息：若昂·佩德罗避免了严重的膝盖受伤</span>
          <span class="news-item-title-en">Chelsea latest: Joao Pedro avoids serious knee injury</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c3lyyd8g4v44o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="前曼联中场球员保罗·博格巴敦促前球员在俱乐部本赛季陷入困境之际，停止在媒体上“抨击”现役球队。" data-title="Pogba urges legends to stop &#39;killing&#39; Man Utd in media" data-date="12-29 19:39" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-29 19:39</span>
          <span class="news-item-title">博格巴敦促传奇人物停止在媒体上“抹黑”曼联</span>
          <span class="news-item-title-en">Pogba urges legends to stop 'killing' Man Utd in media</span>
          <span class="news-value-point">💡 前曼联中场球员保罗·博格巴敦促前球员在俱乐部本赛季陷入困境之际，停止在媒体上“抨击”现役球队</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cq9vvm2yjp9yo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="BBC体育盘点了今年1月可能转会的几名中锋。" data-title="The potential striker signings that could save a club&#39;s season" data-date="12-29 16:21" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-29 16:21</span>
          <span class="news-item-title">可能拯救俱乐部赛季的潜在前锋签约</span>
          <span class="news-item-title-en">The potential striker signings that could save a club's season</span>
          <span class="news-value-point">💡 BBC体育盘点了今年1月可能转会的几名中锋</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-29/10756564.shtml" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="当地时间12月28日，海军“吉祥方舟”号医院船结束在肯尼亚为期7天的友好访问，起航前往下一站，这是中国海军医院船继2010年“和谐使命”系列任务首次远航后，时隔16年第二次来到肯尼亚蒙巴萨港。" data-title="“Hakuna Matata！”跨越山海的祝福，续写中肯情谊" data-date="12-29 15:32" data-source="中国新闻网">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-29 15:32</span>
          <span class="news-item-title">“Hakuna Matata！”跨越山海的祝福，续写中肯情谊</span>
          <span class="news-value-point">💡 当地时间12月28日，海军“吉祥方舟”号医院船结束在肯尼亚为期7天的友好访问，起航前往下一站，这是中国海军医院船继2010年“和谐使命”系列任务…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13628095/premier-league-watch-every-game-of-midweek-matchweek-18-festive-fixtures-on-sky-sports-and-stream-with-no-contract-on-now" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="节日足球盛宴仍在继续，12月29日和30日将进行一轮完整的英超联赛周中赛事——您可以在Sky Sports上观看每场比赛。" data-title="How to watch every midweek PL game on Sky Sports this week" data-date="12-29 15:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-29 15:00</span>
          <span class="news-item-title">本周如何在Sky Sports上观看所有英超周中赛事</span>
          <span class="news-item-title-en">How to watch every midweek PL game on Sky Sports this week</span>
          <span class="news-value-point">💡 节日足球盛宴仍在继续，12月29日和30日将进行一轮完整的英超联赛周中赛事——您可以在Sky Sports上观看每场比赛</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13628095/premier-league-watch-every-game-of-midweek-matchweek-18-festive-fixtures-on-sky-sports-and-stream-with-no-contract-on-now" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="节日足球盛宴仍在继续，12月29日和30日将进行一轮完整的英超联赛周中赛事——您可以在Sky Sports上观看每场比赛。" data-title="How to watch every midweek PL game on Sky Sports this week" data-date="12-29 15:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-29 15:00</span>
          <span class="news-item-title">本周如何在Sky Sports上观看所有英超周中赛事</span>
          <span class="news-item-title-en">How to watch every midweek PL game on Sky Sports this week</span>
          <span class="news-value-point">💡 节日足球盛宴仍在继续，12月29日和30日将进行一轮完整的英超联赛周中赛事——您可以在Sky Sports上观看每场比赛</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cqvggey73kp7o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="BBC体育分析了可能影响阿森纳下个月以及未来转会窗口转会运作的情况。" data-title="Youth, exits and a left-side issue - Arsenal&#39;s transfer dilemmas" data-date="12-29 14:53" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-29 14:53</span>
          <span class="news-item-title">年轻球员、离队和左路问题——阿森纳的转会困境</span>
          <span class="news-item-title-en">Youth, exits and a left-side issue - Arsenal's transfer dilemmas</span>
          <span class="news-value-point">💡 BBC体育分析了可能影响阿森纳下个月以及未来转会窗口转会运作的情况</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13628206/rayan-cherki-considering-his-future-at-manchester-city-after-losing-starting-place-paper-talk" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="周二报纸的热门报道和转移谣言……" data-title="Papers: Cherki considering his Man City future" data-date="12-29 06:15" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-29 06:15</span>
          <span class="news-item-title">媒体报道：切尔基正在考虑他在曼城的未来</span>
          <span class="news-item-title-en">Papers: Cherki considering his Man City future</span>
          <span class="news-value-point">💡 周二报纸的热门报道和转移谣言……</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13628206/rayan-cherki-considering-his-future-at-manchester-city-after-losing-starting-place-paper-talk" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="周二报纸的热门报道和转移谣言……" data-title="Papers: Cherki considering his Man City future" data-date="12-29 06:15" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-29 06:15</span>
          <span class="news-item-title">媒体报道：切尔基正在考虑他在曼城的未来</span>
          <span class="news-item-title-en">Papers: Cherki considering his Man City future</span>
          <span class="news-value-point">💡 周二报纸的热门报道和转移谣言……</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c6jrr8v1y9e5o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="首席足球记者菲尔·麦克纳尔蒂（Phil McNulty）表示，埃弗顿的缺席老板是俱乐部最新危机的核心，但主教练大卫·莫耶斯（David Moyes）也难辞其咎。" data-title="Everton owners at heart of crisis - but Moyes must also take blame" data-date="12-29 03:25" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-29 03:25</span>
          <span class="news-item-title">埃弗顿老板身陷危机漩涡——但莫耶斯也难辞其咎</span>
          <span class="news-item-title-en">Everton owners at heart of crisis - but Moyes must also take blame</span>
          <span class="news-value-point">💡 首席足球记者菲尔·麦克纳尔蒂（Phil McNulty）表示，埃弗顿的缺席老板是俱乐部最新危机的核心，但主教练大卫·莫耶斯（David Moye…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13628176/should-players-get-a-red-card-for-feigning-injury-after-mason-mount-and-ousmane-diomande-went-down-in-man-utd-vs-nottingham-forest" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在曼联与诺丁汉森林的激烈对决之后，是否该对假摔的球员出示红牌了？" data-title="Should players be sent off for feigning injury?" data-date="12-29 01:48" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-29 01:48</span>
          <span class="news-item-title">球员假摔是否应被罚下场？</span>
          <span class="news-item-title-en">Should players be sent off for feigning injury?</span>
          <span class="news-value-point">💡 在曼联与诺丁汉森林的激烈对决之后，是否该对假摔的球员出示红牌了</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.nytimes.com/2026/12/29/world/americas/cuba-strikes-blackouts-food-economy.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="在周一的军事打击之前，古巴人已经忍受了数月的停电、排队买粮和物价飞涨。这些苦难也对古巴政府的生存构成威胁。" data-title="U.S. Attack on Cuba Comes After Year of Economic Crisis and Blackouts" data-date="12-29 23:47" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-29 23:47</span>
          <span class="news-item-title">美国对古巴的袭击发生在一年的经济危机和停电之后</span>
          <span class="news-item-title-en">U.S. Attack on Cuba Comes After Year of Economic Crisis and Blackouts</span>
          <span class="news-value-point">💡 在周一的军事打击之前，古巴人已经忍受了数月的停电、排队买粮和物价飞涨</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/049/436.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 29 日消息，今年 9 月，在小米秋季旗舰新品发布会上，小米中折叠手机 —— Xiaomi 18 Fold 正式发布，首发自研旗舰芯玄戒 O3，定价 10999 元起（本月初，该机全版本涨价 1000 元，起售价升至 11999 元）。▲ IT之家实拍：小米 18 Fold 暖金白折叠屏手机图赏小米创办人、董事长兼 CEO 雷军在发布会现场表示，Xiaomi 18 Fold 中折叠手机在两年前立项，研发了 20 个月，是小米迄今为止最高端手机。IT之家注意到，今日有网友向博主 @数码闲聊站 询问，小米的下一代中折叠手机有没有可能采用骁龙处理器。博主回复称：“没可能，最高端的系列当然得是自研芯。”这意味着，小米下一代中折叠旗舰手机将继续搭载自研的玄戒旗舰芯片。" data-title="没可能选骁龙：消息称小米中折叠手机属最高端系列产品，下一代继续搭载自研芯片" data-date="12-29 23:43" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-29 23:43</span>
          <span class="news-item-title">没可能选骁龙：消息称小米中折叠手机属最高端系列产品，下一代继续搭载自研芯片</span>
          <span class="news-value-point">💡 IT之家 12 月 29 日消息，今年 9 月，在小米秋季旗舰新品发布会上，小米中折叠手机 —— Xiaomi 18 Fold 正式发布，首发自…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/desktops/pc-building/premium-build-atlas-eyrie-building-a-boutique-home-server-with-consumer-components" target="_blank" rel="noopener" data-cat="zonghe" data-summary="曾经有人赋予了我自由意志，但大家都认为这是一个糟糕的主意。" data-title="Premium Build: Atlas’ Eyrie – building a boutique home server with consumer components" data-date="12-29 23:30" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-29 23:30</span>
          <span class="news-item-title">高端配置：Atlas’ Eyrie——使用消费级组件打造精品家用服务器</span>
          <span class="news-item-title-en">Premium Build: Atlas’ Eyrie – building a boutique home server with consumer components</span>
          <span class="news-value-point">💡 曾经有人赋予了我自由意志，但大家都认为这是一个糟糕的主意</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/darts/live-blog/12040/13627295/world-darts-championship-live-latest-scores-highlights-with-michael-van-gerwen-beau-greaves-and-luke-littler-in-action-at-alexandra-palace" target="_blank" rel="noopener" data-cat="zonghe" data-summary="World Darts Championship LIVE! Bunting plays Barney after Chisnall wins thriller" data-title="World Darts Championship LIVE! Bunting plays Barney after Chisnall wins thriller" data-date="12-29 23:30" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-29 23:30</span>
          <span class="news-item-title">世界飞镖锦标赛直播！奇斯纳尔在精彩对决中获胜后，邦廷将对阵巴尼</span>
          <span class="news-item-title-en">World Darts Championship LIVE! Bunting plays Barney after Chisnall wins thriller</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/laptops/gaming-laptops/lg-teases-the-worlds-lightest-3-46-pound-17-inch-rtx-5060-laptop-it-weighs-less-than-a-14-inch-razer-blade" target="_blank" rel="noopener" data-cat="zonghe" data-summary="对于一款配备独立显卡的笔记本电脑来说，LG gram Pro 17英寸版很轻，但仍有一些细节尚不清楚。" data-title="LG teases the world&#39;s lightest 3.46-pound 17-inch RTX 5060 laptop" data-date="12-29 23:25" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-29 23:25</span>
          <span class="news-item-title">LG 预告全球最轻的 17 英寸 RTX 5060 笔记本电脑，重 3.46 磅</span>
          <span class="news-item-title-en">LG teases the world's lightest 3.46-pound 17-inch RTX 5060 laptop</span>
          <span class="news-value-point">💡 对于一款配备独立显卡的笔记本电脑来说，LG gram Pro 17英寸版很轻，但仍有一些细节尚不清楚</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-29/10756937.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网广州12月29日电 (记者 王华)12月29日14时28分，一架身披大美湾区号涂装的国产大飞机C919，降落在广州白云国际机场(简称：白云机场)，见证该机场年旅客吞吐量首次突破9000万人次的历史性时刻。这个数字，标记着该机场作为国际航空枢纽的热度、中国民航跃升的刻度，也彰显中国高水平开放的吸引力。" data-title="评论：C919见证9000万人次，广州白云机场写下开放新刻度" data-date="12-29 23:24" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-29 23:24</span>
          <span class="news-item-title">评论：C919见证9000万人次，广州白云机场写下开放新刻度</span>
          <span class="news-value-point">💡 中新网广州12月29日电 (记者 王华)12月29日14时28分，一架身披大美湾区号涂装的国产大飞机C919，降落在广州白云国际机场(简称：白云…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/049/433.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 29 日消息，魅族 AI 小方块已定档 1 月 6 日 14:30 发布。根据魅族科技官方最新预热，魅族花费 3000 万为 AI 小方块定制了一块 4 英寸柔性 AMOLED 小方屏，支持原生 10bit 色深、120Hz 多档高刷。DreamGoGo 创始人、前星纪魅族中国区 CMO 万志强今日发文，谈及了魅族花 3000 万定制 4 英寸小方屏。他表示：一块屏幕定制费 3000 万，大旗舰手机都很少这么干的。再不会有人为了行业创新干这种“傻事”了，目前我看到所有的手机厂商，那些年产值几千亿的巨头们，之前在单款新形态 AI Device 上的投入，没有超过魅族小方块的。有网友质疑，称花 3000 万定制小方屏不如采购当年的骁龙 8 至尊版旗舰芯给魅族 22 手机。对此" data-title="万志强谈魅族花 3000 万定制 4 英寸小方屏，称再不会有人为行业创新干这种“傻事”" data-date="12-29 23:24" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-29 23:24</span>
          <span class="news-item-title">万志强谈魅族花 3000 万定制 4 英寸小方屏，称再不会有人为行业创新干这种“傻事”</span>
          <span class="news-value-point">💡 IT之家 12 月 29 日消息，魅族 AI 小方块已定档 1 月 6 日 14:30 发布</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-29/10756935.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网南昌12月29日电 (记者 刘占昆)2027年中央广播电视总台春晚分会场落户江西南昌。消息发布后，英雄城人民倍感振奋。这一年恰逢建军百年，春晚分会场与英雄城在同一时间节点相遇，让这场相聚多了一层历史意味。一场全民文化盛宴把聚光灯交给南昌，是对这座城市的关注，也是一次让世界重新认识南昌的机会。" data-title="世界看南昌，春晚只是一个开场" data-date="12-29 23:21" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-29 23:21</span>
          <span class="news-item-title">世界看南昌，春晚只是一个开场</span>
          <span class="news-value-point">💡 中新网南昌12月29日电 (记者 刘占昆)2027年中央广播电视总台春晚分会场落户江西南昌</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-29/10756934.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网哈尔滨12月29日电(记者 王妮娜)黑龙江省气象台29日19时50分发布道路结冰预报：预计12月29日夜间至12月31日白天，受降雪影响，大兴安岭、黑河、伊春、齐齐哈尔大部、大庆北部、绥化、哈尔滨、鹤岗、佳木斯、双鸭山、七台河、鸡西、牡丹江将出现对交通有较大影响的道路结冰或积雪。" data-title="黑龙江发布道路结冰预报 多地将出现结冰或积雪" data-date="12-29 23:20" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-29 23:20</span>
          <span class="news-item-title">黑龙江发布道路结冰预报 多地将出现结冰或积雪</span>
          <span class="news-value-point">💡 中新网哈尔滨12月29日电(记者 王妮娜)黑龙江省气象台29日19时50分发布道路结冰预报：预计12月29日夜间至12月31日白天，受降雪影响，…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-29/10756933.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网南宁12月29日电 (曾广宇)广西林业部门29日介绍，广西喀斯特区域大型木生真菌资源科考取得重要进展，广西林科院、北京林业大学联合科考团队两年多时间累计发现并正式发表大型木生真菌新种35个、广西新记录种700余种。此次发现使广西已知大型木生真菌由212种增至900余种。" data-title="广西发现大型木生真菌新种35个" data-date="12-29 23:19" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-29 23:19</span>
          <span class="news-item-title">广西发现大型木生真菌新种35个</span>
          <span class="news-value-point">💡 中新网南宁12月29日电 (曾广宇)广西林业部门29日介绍，广西喀斯特区域大型木生真菌资源科考取得重要进展，广西林科院、北京林业大学联合科考团队…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-29/10756932.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网海口12月29日电 (尹瑞芝)29日下午，三亚大东海旅游区的沙滩上，游客三三两两踩着水散步、拍照。2027年元旦将近，海南的“跨年+暖冬度假”已经提前热了起来。" data-title="元旦假期好天气 海南跨年度假热度攀升" data-date="12-29 23:18" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-29 23:18</span>
          <span class="news-item-title">元旦假期好天气 海南跨年度假热度攀升</span>
          <span class="news-value-point">💡 中新网海口12月29日电 (尹瑞芝)29日下午，三亚大东海旅游区的沙滩上，游客三三两两踩着水散步、拍照</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-29/10756928.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网乌鲁木齐12月29日电 (袁鹏冲)12月24日至28日，“冰雪新疆·山水相连”中亚媒体新疆行参访团先后走进塔城地区和阿勒泰地区，实地走访口岸、湿地湖区、冰雪场馆、特色加工厂，聚焦向西开放、生态保护、冰雪文旅、农产品加工等领域。在阿勒泰市举办的中国新疆—中亚媒体沙龙上，中外媒体代表围绕冰雪文化合作深入交流，用实地见闻搭建新疆与中亚沟通的传播桥梁。" data-title="中亚媒体看新疆：冰雪运动架起交流新通道" data-date="12-29 23:15" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-29 23:15</span>
          <span class="news-item-title">中亚媒体看新疆：冰雪运动架起交流新通道</span>
          <span class="news-value-point">💡 中新网乌鲁木齐12月29日电 (袁鹏冲)12月24日至28日，“冰雪新疆·山水相连”中亚媒体新疆行参访团先后走进塔城地区和阿勒泰地区，实地走访口…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/049/432.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 29 日消息，据游戏媒体 Game Rant 美国东部时间 12 月 29 日报道，尽管《侠盗猎车手 6》（Grand Theft Auto 6，简称《GTA 6》）上月发售后打破了多项纪录，但其在直播平台 Twitch 上的观众人数目前已被前作《GTA 5》远远甩在身后。在经历了长达 13 年的期待与多次跳票后，Rockstar 的最新大作《GTA 6》于上个月正式发售，凭借极佳口碑成为史上规模最大的娱乐产品发售，并在随后数周主导了流行文化话题。然而在 Twitch 平台上，该作的直播热度却迅速回落。截至撰稿时，《GTA 6》在 Twitch 上的观众人数仅为 2.46 万（24.6K），而相比之下，《GTA 5》分区的观众人数高达 9.24 万（92.4K）。 这一差" data-title="发售仅一个多月，《GTA 6》Twitch 直播观众数已远落后于《GTA 5》" data-date="12-29 23:15" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-29 23:15</span>
          <span class="news-item-title">发售仅一个多月，《GTA 6》Twitch 直播观众数已远落后于《GTA 5》</span>
          <span class="news-value-point">💡 IT之家 12 月 29 日消息，据游戏媒体 Game Rant 美国东部时间 12 月 29 日报道，尽管《侠盗猎车手 6》（Grand Th…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-29/10756925.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网辽宁锦州12月29日电 (陶思阅)12月29日，央企与地方国企合作余热供暖项目——国投锦石化零碳热源项目意向协议签约仪式在锦州市举行。" data-title="央地合作余热供暖项目意向协议签约 将落地辽宁锦州" data-date="12-29 23:09" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-29 23:09</span>
          <span class="news-item-title">央地合作余热供暖项目意向协议签约 将落地辽宁锦州</span>
          <span class="news-value-point">💡 中新网辽宁锦州12月29日电 (陶思阅)12月29日，央企与地方国企合作余热供暖项目——国投锦石化零碳热源项目意向协议签约仪式在锦州市举行</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/049/431.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 29 日消息，漫威最新电影《复仇者联盟 5：毁灭之日》官宣密钥延期，延长上映至 2027 年 2 月 15 日。本片已于 2026 年 12 月 16 日在国内上映，据猫眼专业版数据，截至当前累计票房 10.20 亿。IT之家注：《复仇者联盟 5》讲述了漫威多元宇宙的故事，链接 X 战警、神奇四侠等超级英雄及团体的世界。而毁灭博士在故事里执行着他的计划 —— 多元宇宙碰撞导致了他的家庭破碎，因此他决定创造一个全新秩序的宇宙，名为“斗界”。本片由罗素兄弟回归执导，小罗伯特・唐尼、克里斯・埃文斯、克里斯・海姆斯沃斯、佩德罗・帕斯卡、凡妮莎・柯比、汤姆・希德勒斯顿、安东尼・麦凯、塞巴斯蒂安・斯坦等人主演，北美上映日期（2026 年 12 月 18 日）晚于中国大陆。IT之家小伙" data-title="漫威《复仇者联盟 5：毁灭之日》密钥延期，延长上映至 2027 年 2 月 15 日" data-date="12-29 23:03" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-29 23:03</span>
          <span class="news-item-title">漫威《复仇者联盟 5：毁灭之日》密钥延期，延长上映至 2027 年 2 月 15 日</span>
          <span class="news-value-point">💡 IT之家 12 月 29 日消息，漫威最新电影《复仇者联盟 5：毁灭之日》官宣密钥延期，延长上映至 2027 年 2 月 15 日</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-29 23:54（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
