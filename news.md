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
      <span>2026-12-09 21:50 抓取更新</span>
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
  <div class="ov-item"><span class="ov-num">9</span><span class="ov-label">独立信源</span></div>
  <div class="ov-item"><span class="ov-num">4</span><span class="ov-label">覆盖频道</span></div>
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×21 · 天空体育×12</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.chinanews.com.cn/gj/2026/12-09/10745802.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社加德满都12月9日电 (记者 崔楠)“中国西藏之窗”9日在尼泊尔首都加德满都正式开放运营。" data-title="“中国西藏之窗”在尼泊尔开放运营" data-date="12-09 21:39" data-source="中国新闻网">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
        <span class="hero-featured-date">🕒 12-09 21:39</span>
      </div>
      <h2 class="hero-featured-title">“中国西藏之窗”在尼泊尔开放运营</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/microsoft-says-ai-is-veering-off-course-and-will-not-save-itself-firm-calls-for-government-power-to-halt-frontier-ai-releases-and-banking-style-know-your-customer-checks-for-cloud-compute" target="_blank" rel="noopener" data-cat="keji" data-summary="微软呼吁对前沿人工智能实施严格监管，包括客户审查和强制性政府评估——该公司认为人工智能正在偏离正轨，该行业无法自我拯救。" data-title="Microsoft says AI is &#39;veering off course&#39; and &#39;will not save itself&#39;" data-date="12-09 21:30" data-source="Tom's Hardware">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
      </div>
      <p class="hero-sub-title">微软表示，人工智能正在“偏离正轨”，并且“无法自我拯救”</p>
    </a>
    <a class="hero-sub-card" href="https://www.bbc.co.uk/sport/football/articles/cm9d73e63ydxo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在关于114项财务违规指控的完整报告发布后，曼城球迷如何看待他们的俱乐部。" data-title="Concern or defiance? Man City fans&#39; verdict on the club they love" data-date="12-09 21:36" data-source="BBC">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-bbc">🇬🇧 BBC</span>
      </div>
      <p class="hero-sub-title">是担忧还是蔑视？曼城球迷对他们心爱俱乐部的评判</p>
    </a>
    <a class="hero-sub-card" href="https://www.chinanews.com.cn/sh/2026/12-09/10745815.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网广州12月9日电 (记者 孙秋霞)第三届穗港两地社区口述历史剧汇演近日在广州荔湾区逢源街道举办，本次活动以烟火美食为切入点，依托口述历史剧这一鲜活载体，串联起穗港同源的节庆记忆，推动两地文化交融。" data-title="第三届穗港两地社区口述历史剧汇演在广州举行" data-date="12-09 21:42" data-source="中国新闻网">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
      </div>
      <p class="hero-sub-title">第三届穗港两地社区口述历史剧汇演在广州举行</p>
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
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-09/10745802.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社加德满都12月9日电 (记者 崔楠)“中国西藏之窗”9日在尼泊尔首都加德满都正式开放运营。" data-title="“中国西藏之窗”在尼泊尔开放运营" data-date="12-09 21:39" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-09 21:39</span>
          <span class="news-item-title">“中国西藏之窗”在尼泊尔开放运营</span>
          <span class="news-value-point">💡 中新社加德满都12月9日电 (记者 崔楠)“中国西藏之窗”9日在尼泊尔首都加德满都正式开放运营</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-09/10745798.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月9日电 伊斯兰堡消息：巴基斯坦西北部开伯尔-普什图省一处警方检查站当地时间9日遭到武装袭击，多名驻守警察被绑架。" data-title="巴基斯坦一警方检查站遇袭 多名警察遭绑架" data-date="12-09 21:38" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-09 21:38</span>
          <span class="news-item-title">巴基斯坦一警方检查站遇袭 多名警察遭绑架</span>
          <span class="news-value-point">💡 中新社北京12月9日电 伊斯兰堡消息：巴基斯坦西北部开伯尔-普什图省一处警方检查站当地时间9日遭到武装袭击，多名驻守警察被绑架</span>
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
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-09/10745791.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月9日电 综合日媒报道，日本广岛市当地时间9日发生一起枪击事件，已造成两名男子死亡。" data-title="日本广岛发生枪击案致两人死亡，自制枪支问题引发治安担忧" data-date="12-09 21:18" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-09 21:18</span>
          <span class="news-item-title">日本广岛发生枪击案致两人死亡，自制枪支问题引发治安担忧</span>
          <span class="news-value-point">💡 中新网12月9日电 综合日媒报道，日本广岛市当地时间9日发生一起枪击事件，已造成两名男子死亡</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-09/10745784.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网杭州12月9日电 (鲍梦妮)在12月9日于杭州举行的“黄宗羲与中华人文精神”学术研讨会上，由中国社会科学院中国历史研究院与浙江省委宣传部共建的中国历史研究院浙江研究基地正式揭牌。" data-title="中国历史研究院浙江研究基地在杭州揭牌" data-date="12-09 21:16" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-09 21:16</span>
          <span class="news-item-title">中国历史研究院浙江研究基地在杭州揭牌</span>
          <span class="news-value-point">💡 中新网杭州12月9日电 (鲍梦妮)在12月9日于杭州举行的“黄宗羲与中华人文精神”学术研讨会上，由中国社会科学院中国历史研究院与浙江省委宣传部共…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-09/10745783.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网银川12月9日电 (记者 杨迪)12月9日，2026年中国(宁夏)援贝宁“光明行”医疗队(下称“医疗队”)圆满完成公益眼科诊疗援助任务，并对最后一批术后患者进行复查评估。援助期间，医疗队联合贝宁医务人员累计筛查患者近700人次、完成白内障手术315例，帮助数百名患者重见光明。" data-title="宁夏援贝宁“光明行”医疗队为315名患者复明" data-date="12-09 21:15" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-09 21:15</span>
          <span class="news-item-title">宁夏援贝宁“光明行”医疗队为315名患者复明</span>
          <span class="news-value-point">💡 中新网银川12月9日电 (记者 杨迪)12月9日，2026年中国(宁夏)援贝宁“光明行”医疗队(下称“医疗队”)圆满完成公益眼科诊疗援助任务，并…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-09/10745782.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网兰州12月9日电 (记者 闫姣)2026巴蜀文化旅游走廊营销推介活动9日在甘肃兰州举办。“重庆有山水烟火，兰州有黄河与丝路风情，两座城市各有韵味、互补性很强。希望更多重庆游客来兰州看雪景、尝面食、感受丝路文化，也让更多兰州市民去重庆体验热辣的江湖味道。”重庆市文旅推介官张以琳当日接受中新网记者采访时说。" data-title="山城热辣邂逅大漠长风 渝陇文旅携手拓客源" data-date="12-09 21:12" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-09 21:12</span>
          <span class="news-item-title">山城热辣邂逅大漠长风 渝陇文旅携手拓客源</span>
          <span class="news-value-point">💡 中新网兰州12月9日电 (记者 闫姣)2026巴蜀文化旅游走廊营销推介活动9日在甘肃兰州举办</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-09/10745700.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="“文艺创作方法有一百条、一千条，但最根本、最关键、最牢靠的办法是扎根人民、扎根生活。”一直以来，习近平总书记高度重视文艺工作，勉励文艺工作者坚持以人民为中心的创作导向。" data-title="学习新语｜人民是创作的源头活水" data-date="12-09 21:07" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-09 21:07</span>
          <span class="news-item-title">学习新语｜人民是创作的源头活水</span>
          <span class="news-value-point">💡 “文艺创作方法有一百条、一千条，但最根本、最关键、最牢靠的办法是扎根人民、扎根生活</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-09/10745749.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="以色列政坛将迎来关键时刻。" data-title="内塔尼亚胡或将失去总理职位" data-date="12-09 20:31" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-09 20:31</span>
          <span class="news-item-title">内塔尼亚胡或将失去总理职位</span>
          <span class="news-value-point">💡 以色列政坛将迎来关键时刻</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-09/10745709.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社首尔12月9日电 (记者 金旭)韩国执政党共同民主党当地时间9日联合祖国革新党等政党共同提出针对大法院(最高法院)院长曹喜大的弹劾动议案。" data-title="韩国最高法院院长面临弹劾动议" data-date="12-09 20:28" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-09 20:28</span>
          <span class="news-item-title">韩国最高法院院长面临弹劾动议</span>
          <span class="news-value-point">💡 中新社首尔12月9日电 (记者 金旭)韩国执政党共同民主党当地时间9日联合祖国革新党等政党共同提出针对大法院(最高法院)院长曹喜大的弹劾动议案</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-09/10745706.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社东京12月9日电 (记者 朱晨曦)据日本《朝日新闻》报道，东京地方法院9日对向日本自民党总部投掷燃烧瓶并开车冲撞首相官邸的被告人臼田敦伸作出判决，判处其15年监禁。" data-title="日本自民党总部及首相官邸遇袭案被告获刑15年" data-date="12-09 20:27" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-09 20:27</span>
          <span class="news-item-title">日本自民党总部及首相官邸遇袭案被告获刑15年</span>
          <span class="news-value-point">💡 中新社东京12月9日电 (记者 朱晨曦)据日本《朝日新闻》报道，东京地方法院9日对向日本自民党总部投掷燃烧瓶并开车冲撞首相官邸的被告人臼田敦伸作…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-09/10745748.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="当地时间12月9日，以色列方面消息援引一名以官员表态称，以色列与黎巴嫩将于10日举行新一轮军事层级会谈。会谈将通过视频会议进行。" data-title="以官员称以黎将于10日举行新一轮军事层级会谈" data-date="12-09 20:26" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-09 20:26</span>
          <span class="news-item-title">以官员称以黎将于10日举行新一轮军事层级会谈</span>
          <span class="news-value-point">💡 当地时间12月9日，以色列方面消息援引一名以官员表态称，以色列与黎巴嫩将于10日举行新一轮军事层级会谈</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/09/us/epstein-files-missing-documents.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="《纽约时报》的分析发现许多文件缺失，其中包括联邦调查局对杰弗里·爱泼斯坦（Jeffrey Epstein）的同伙进行的讯问记录、一条关于特朗普总统的线索以及他与史蒂夫·班农（Steve Bannon）的讯问视频片段。" data-title="These Documents Are Missing From the Epstein Files" data-date="12-09 18:03" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-09 18:03</span>
          <span class="news-item-title">这些文件在爱泼斯坦档案中缺失</span>
          <span class="news-item-title-en">These Documents Are Missing From the Epstein Files</span>
          <span class="news-value-point">💡 《纽约时报》的分析发现许多文件缺失，其中包括联邦调查局对杰弗里·爱泼斯坦（Jeffrey Epstein）的同伙进行的讯问记录、一条关于特朗普总…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/09/us/politics/supreme-court-third-country-deportations.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="大法官们将审议，在将人们遣送至与其毫无关联的国家之前，特朗普政府是否必须给予他们一个有意义的机会，让他们表达对酷刑或迫害的担忧。" data-title="Supreme Court to Hear Challenge to Rapid Third-Country Deportations" data-date="12-09 18:03" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-09 18:03</span>
          <span class="news-item-title">最高法院将审理对快速遣返至第三国的质疑</span>
          <span class="news-item-title-en">Supreme Court to Hear Challenge to Rapid Third-Country Deportations</span>
          <span class="news-value-point">💡 大法官们将审议，在将人们遣送至与其毫无关联的国家之前，特朗普政府是否必须给予他们一个有意义的机会，让他们表达对酷刑或迫害的担忧</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/microsoft-says-ai-is-veering-off-course-and-will-not-save-itself-firm-calls-for-government-power-to-halt-frontier-ai-releases-and-banking-style-know-your-customer-checks-for-cloud-compute" target="_blank" rel="noopener" data-cat="keji" data-summary="微软呼吁对前沿人工智能实施严格监管，包括客户审查和强制性政府评估——该公司认为人工智能正在偏离正轨，该行业无法自我拯救。" data-title="Microsoft says AI is &#39;veering off course&#39; and &#39;will not save itself&#39;" data-date="12-09 21:30" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-09 21:30</span>
          <span class="news-item-title">微软表示，人工智能正在“偏离正轨”，并且“无法自我拯救”</span>
          <span class="news-item-title-en">Microsoft says AI is 'veering off course' and 'will not save itself'</span>
          <span class="news-value-point">💡 微软呼吁对前沿人工智能实施严格监管，包括客户审查和强制性政府评估——该公司认为人工智能正在偏离正轨，该行业无法自我拯救</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/039/519.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 9 日消息，据新华社，《2026 研究前沿》与《2026 研究前沿热度指数》今日在京发布。该报告由中国科学院科技战略咨询研究院、中国科学院文献情报中心与科睿唯安联合完成，今年是双方连续第 13 年合作发布该系列报告。报告从科睿唯安 ESI 数据库的 14337 个研究前沿中，遴选出 110 个热点前沿与 13 个新兴前沿，合计 123 个，覆盖 11 个大学科领域，整体呈现出人工智能赋能科学研究、健康领域精准化、能源领域绿色化、观测设施大型化以及治理方式计算化等特点。具体来看，报告覆盖农业科学、植物学和动物学，生态与环境科学，地球科学，临床医学，生物科学，化学与材料科学，物理学，天文学与天体物理学，数学，信息科学，以及经济学、心理学及其他社会科学等 11 个领域。根据中国" data-title="中国科学院报告研判 123 个科学研究前沿：AI 成为贯穿性主题" data-date="12-09 21:29" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-09 21:29</span>
          <span class="news-item-title">中国科学院报告研判 123 个科学研究前沿：AI 成为贯穿性主题</span>
          <span class="news-value-point">💡 IT之家 12 月 9 日消息，据新华社，《2026 研究前沿》与《2026 研究前沿热度指数》今日在京发布</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/039/517.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 9 日消息，IBM 公司今日发布公告，宣布与亚马逊 AWS 成立 IBM AWS 转型团队（IATG），助力企业规模化部署经认证的 AI 智能体并应对量子风险。该团队整合了经 IBM 认证的 AI 智能体、核心系统现代化、面向受监管行业的 AI 驱动业务流程，以及由前置部署的工程单元提供的 IBM 后量子密码（PQC）服务。IBM 官方表示，各组织正在投入 AI 转型，但其关键业务数据和上下文仍大量存在于支撑业务的核心应用中，与需要这些数据的 AI 系统相隔离。当组织将这些数据与 AI 系统连接起来时，他们不仅必须考虑如何当前保障其安全，还必须考虑如何防范未来可能出现的量子风险。IATG 整合了 IBM 在企业系统、AI 驱动行业解决方案方面的专长，以及在为客户推进后量子" data-title="IBM 与亚马逊 AWS 官宣联手：帮助企业部署 AI 智能体，应对量子风险" data-date="12-09 21:20" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-09 21:20</span>
          <span class="news-item-title">IBM 与亚马逊 AWS 官宣联手：帮助企业部署 AI 智能体，应对量子风险</span>
          <span class="news-value-point">💡 IT之家 12 月 9 日消息，IBM 公司今日发布公告，宣布与亚马逊 AWS 成立 IBM AWS 转型团队（IATG），助力企业规模化部署经…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/039/513.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 9 日消息，谷歌量子 AI 团队于当地时间 12 月 8 日发布的一篇研究论文显示，通过量子网络连接 13 台容错量子计算机，理论上可以将破解比特币所使用的椭圆曲线私钥的时间缩短至约 21 秒。研究人员估算，这一方案能够将比特币交易确认前遭遇量子攻击的成功概率从 61.4% 提高至 96.6%。这篇题为《Quantum attacks on elliptic curve cryptography within the block times of most cryptocurrencies》（在多数加密货币区块时间内攻击椭圆曲线密码学）论文的作者包括谷歌量子人工智能团队的 Tanuj Khattar、Adam Zalcman、Ryan Babbush 和 Craig Gi" data-title="谷歌最新研究：13 台量子计算机协同计算，理论上 21 秒即可破解比特币私钥" data-date="12-09 21:09" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-09 21:09</span>
          <span class="news-item-title">谷歌最新研究：13 台量子计算机协同计算，理论上 21 秒即可破解比特币私钥</span>
          <span class="news-value-point">💡 IT之家 12 月 9 日消息，谷歌量子 AI 团队于当地时间 12 月 8 日发布的一篇研究论文显示，通过量子网络连接 13 台容错量子计算机…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/chinese-ai-lab-open-sources-method-to-offload-ai-memory-bottleneck-from-hbm-to-ssds-minimaxs-mflashkv-allows-company-to-retain-performance-similar-to-hbm-at-176x-lower-cost" target="_blank" rel="noopener" data-cat="keji" data-summary="MiniMax 推出了开源软件 MFlashKV，该软件使英伟达 GPU 和华为 Ascend 950 芯片能够自行读写 NVMe SSD 数据块。" data-title="MiniMax open-sources MFlashKV, software that lets AI chips read SSDs directly" data-date="12-09 21:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-09 21:00</span>
          <span class="news-item-title">MiniMax 开源 MFlashKV，这是一款让 AI 芯片直接读取 SSD 的软件</span>
          <span class="news-item-title-en">MiniMax open-sources MFlashKV, software that lets AI chips read SSDs directly</span>
          <span class="news-value-point">💡 MiniMax 推出了开源软件 MFlashKV，该软件使英伟达 GPU 和华为 Ascend 950 芯片能够自行读写 NVMe SSD 数据…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/data-centers/elon-musks-spacexsi-ai-data-center-emitting-so-much-pollution-the-nitrogen-dioxide-plume-is-visible-from-space-69-portable-gas-turbines-emit-19x-the-permitted-rate-mississippi-gas-turbines-were-driving-1-200-kg-per-hour-of-emissions" target="_blank" rel="noopener" data-cat="keji" data-summary="一项新研究称，为埃隆·马斯克（Elon Musk）的SpaceXSI田纳西州数据中心供电的燃气轮机正在造成大量二氧化氮排放。" data-title="Elon Musk&#39;s SpaceXSI AI data center emitting so much pollution the nitrogen dioxide plume is visible from space" data-date="12-09 20:28" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-09 20:28</span>
          <span class="news-item-title">埃隆·马斯克的SpaceXSI人工智能数据中心排放的污染物如此之多，以至于从太空中都能看到二氧化氮羽流。</span>
          <span class="news-item-title-en">Elon Musk's SpaceXSI AI data center emitting so much pollution the nitrogen dioxide plume is visible from space</span>
          <span class="news-value-point">💡 一项新研究称，为埃隆·马斯克（Elon Musk）的SpaceXSI田纳西州数据中心供电的燃气轮机正在造成大量二氧化氮排放</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/09/reflection-robotics-new-model-aims-to-one-shot-electronics-manufacturing/" target="_blank" rel="noopener" data-cat="keji" data-summary="这段时间，物理人工智能备受追捧，但Reflection Robotics却采取了一种更为低调的做法。该团队在7月完成了一轮1200万美元的种子轮融资，由Cota Capital和Fusion Fund共同领投，计划训练一个可以快速学习的深度学习模型。" data-title="Reflection Robotics’ new model aims to one-shot electronics manufacturing" data-date="12-09 20:00" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-09 20:00</span>
          <span class="news-item-title">Reflection Robotics的新款机器人旨在实现一次性电子产品制造</span>
          <span class="news-item-title-en">Reflection Robotics’ new model aims to one-shot electronics manufacturing</span>
          <span class="news-value-point">💡 这段时间，物理人工智能备受追捧，但Reflection Robotics却采取了一种更为低调的做法</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/policy/multiple-megaspeed-employees-at-heart-of-nvidia-chip-smuggling-scandal-report-to-chinese-intelligence-report-claims-trump-repeatedly-spoke-of-jensen-huangs-woman-problems-rather-than-national-security" target="_blank" rel="noopener" data-cat="keji" data-summary="情报分析员也正试图弄清Megaspeed是否是专门为了将人工智能芯片走私到中国而成立的。" data-title="Multiple Megaspeed employees at heart of Nvidia chip smuggling scandal report to Chinese intelligence, report claims" data-date="12-09 20:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-09 20:00</span>
          <span class="news-item-title">据报道，多家Megaspeed员工向中国情报部门报告了Nvidia芯片走私丑闻的核心情况。</span>
          <span class="news-item-title-en">Multiple Megaspeed employees at heart of Nvidia chip smuggling scandal report to Chinese intelligence, report claims</span>
          <span class="news-value-point">💡 情报分析员也正试图弄清Megaspeed是否是专门为了将人工智能芯片走私到中国而成立的</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/tech/1049200/tech-expensive-price-hikes" target="_blank" rel="noopener" data-cat="keji" data-summary="2026年初，Mac Mini的性价比极高，以至于一机难求。人工智能狂热者一时兴起，纷纷抢购，用它们来搭建实验性的OpenClaw机器。基础款售价599美元，性价比无与伦比。但多亏了……" data-title="Oof, tech really got expensive this year" data-date="12-09 20:00" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-09 20:00</span>
          <span class="news-item-title">哎呀，今年的科技产品真贵啊</span>
          <span class="news-item-title-en">Oof, tech really got expensive this year</span>
          <span class="news-value-point">💡 2026年初，Mac Mini的性价比极高，以至于一机难求</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/ai-artificial-intelligence/1052708/new-york-governor-kathy-hochul-ai-reforms" target="_blank" rel="noopener" data-cat="keji" data-summary="纽约州州长凯西·霍楚（Kathy Hochul）周三宣布，作为利用人工智能削减官僚主义的全面举措的一部分，将在数十个州政府机构实施数百项监管改革和变更，未来还将有更多变更。" data-title="New York governor says she made ‘over 500’ reforms with the help of AI" data-date="12-09 20:00" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-09 20:00</span>
          <span class="news-item-title">纽约州州长表示，在人工智能的帮助下，她进行了“500多项”改革</span>
          <span class="news-item-title-en">New York governor says she made ‘over 500’ reforms with the help of AI</span>
          <span class="news-value-point">💡 纽约州州长凯西·霍楚（Kathy Hochul）周三宣布，作为利用人工智能削减官僚主义的全面举措的一部分，将在数十个州政府机构实施数百项监管改革…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/desktops/gaming-pcs/save-usd470-on-this-1080p-gaming-pc-with-an-rtx-5060-and-32gb-ddr5-now-usd1-329-budget-friendly-abs-cyclone-aqua-rig-ships-with-20-core-intel-cpu-and-a-1tb-ssd" target="_blank" rel="noopener" data-cat="keji" data-summary="这款由Newegg打造的ABS Cyclone Aqua游戏电脑现可优惠470美元，配备RTX 5060、英特尔酷睿i7-14700F、132GB DDR5和1TB SSD，售价1329.99美元。" data-title="Save $470 on this 1080p gaming PC with an RTX 5060 and 32GB DDR5, now $1,329" data-date="12-09 19:37" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-09 19:37</span>
          <span class="news-item-title">这款配备RTX 5060和32GB DDR5的1080p游戏电脑现价1329美元，立省470美元</span>
          <span class="news-item-title-en">Save $470 on this 1080p gaming PC with an RTX 5060 and 32GB DDR5, now $1,329</span>
          <span class="news-value-point">💡 这款由Newegg打造的ABS Cyclone Aqua游戏电脑现可优惠470美元，配备RTX 5060、英特尔酷睿i7-14700F、132G…</span>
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
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cwm2mpej25zzo/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="keji" data-summary="资深医师警告民众，勿用AI当医生或心理师。两名青少年家属指控ChatGPT鼓励危险用药与自杀念头，导致儿子死亡，并已对OpenAI提告。" data-title="家属指ChatGPT致儿子死亡　医生警告使用人工智能有风险" data-date="12-09 16:53" data-source="BBC">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-09 16:53</span>
          <span class="news-item-title">家属指ChatGPT致儿子死亡　医生警告使用人工智能有风险</span>
          <span class="news-value-point">💡 资深医师警告民众，勿用AI当医生或心理师</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/516144.html" target="_blank" rel="noopener" data-cat="keji" data-summary="代码能力专项TOP10 国模仅剩MiniMax M4" data-title="中国信通院全球大模型测试结果公布 榜单前十中MiniMax M4为“国模独苗”" data-date="12-09 16:49" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-09 16:49</span>
          <span class="news-item-title">中国信通院全球大模型测试结果公布 榜单前十中MiniMax M4为“国模独苗”</span>
          <span class="news-value-point">💡 代码能力专项TOP10 国模仅剩MiniMax M4</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cm9d73e63ydxo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在关于114项财务违规指控的完整报告发布后，曼城球迷如何看待他们的俱乐部。" data-title="Concern or defiance? Man City fans&#39; verdict on the club they love" data-date="12-09 21:36" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-09 21:36</span>
          <span class="news-item-title">是担忧还是蔑视？曼城球迷对他们心爱俱乐部的评判</span>
          <span class="news-item-title-en">Concern or defiance? Man City fans' verdict on the club they love</span>
          <span class="news-value-point">💡 在关于114项财务违规指控的完整报告发布后，曼城球迷如何看待他们的俱乐部</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/darts/news/12040/13621876/premier-league-darts-increased-to-10-players-with-new-format-revealed" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="英超飞镖赛将于2027年采用新赛制，参赛选手将从8人增加到10人。" data-title="Premier League Darts increased to 10 players with new format revealed" data-date="12-09 20:10" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-09 20:10</span>
          <span class="news-item-title">英超飞镖赛参赛选手增至10人，新赛制揭晓</span>
          <span class="news-item-title-en">Premier League Darts increased to 10 players with new format revealed</span>
          <span class="news-value-point">💡 英超飞镖赛将于2027年采用新赛制，参赛选手将从8人增加到10人</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13279280/brentford-transfers-latest-news-rumours-and-gossip-live-updates-goals-and-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Brentford latest: Bees wrongly denied pen and Yoro red vs Man Utd, says panel" data-title="Brentford latest: Bees wrongly denied pen and Yoro red vs Man Utd, says panel" data-date="12-09 19:57" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-09 19:57</span>
          <span class="news-item-title">布伦特福德最新消息：裁判小组表示，对阵曼联时，裁判错误地未判给“蜜蜂”点球，且未对约罗出示红牌</span>
          <span class="news-item-title-en">Brentford latest: Bees wrongly denied pen and Yoro red vs Man Utd, says panel</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13621840/man-city-should-have-been-awarded-penalty-vs-arsenal-after-viktor-gyokeres-handball-rules-key-match-incidents-panel" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="一个小组一致裁定，曼城本应在补时阶段因维克托·吉奥克雷斯的手球而被判对阿森纳的点球。" data-title="Panel unanimously rules Man City wrongly denied penalty after Gyokeres handball" data-date="12-09 18:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-09 18:30</span>
          <span class="news-item-title">专家组一致裁定，在吉奥克雷斯手球犯规后，曼城被错误地判罚点球。</span>
          <span class="news-item-title-en">Panel unanimously rules Man City wrongly denied penalty after Gyokeres handball</span>
          <span class="news-value-point">💡 一个小组一致裁定，曼城本应在补时阶段因维克托·吉奥克雷斯的手球而被判对阿森纳的点球</span>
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
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13621267/arsenal-vs-real-madrid-mikel-arteta-meets-jose-mourinho-with-similar-coaching-philosophies-clashing-in-the-champions-league" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="2020 年 12 月，何塞·穆里尼奥刚刚赢得了北伦敦德比。这位当时的托特纳姆热刺主帅历来经常嘲讽阿森纳。但这一次，他的语气变了。" data-title="Arteta meets Mourinho having won in England the &#39;Jose way&#39;" data-date="12-09 16:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-09 16:00</span>
          <span class="news-item-title">阿尔特塔与穆里尼奥会面，后者曾在英格兰以“何塞式”方式赢得胜利</span>
          <span class="news-item-title-en">Arteta meets Mourinho having won in England the 'Jose way'</span>
          <span class="news-value-point">💡 2020 年 12 月，何塞·穆里尼奥刚刚赢得了北伦敦德比</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025492/man-utd-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Man Utd latest: Longest run without a clean sheet for 62 years" data-title="Man Utd latest: Longest run without a clean sheet for 62 years" data-date="12-09 06:50" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-09 06:50</span>
          <span class="news-item-title">曼联最新消息：62年来最长不零封纪录</span>
          <span class="news-item-title-en">Man Utd latest: Longest run without a clean sheet for 62 years</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13621710/liverpool-transfer-news-reds-increasingly-likely-to-re-sign-jarell-quansah-from-bayer-leverkusen-paper-talk" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="周三报纸的热门报道和转移谣言..." data-title="Papers: Liverpool &#39;increasingly likely&#39; to re" data-date="12-09 06:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-09 06:30</span>
          <span class="news-item-title">媒体报道：利物浦“越来越有可能”重返欧冠</span>
          <span class="news-item-title-en">Papers: Liverpool 'increasingly likely' to re</span>
          <span class="news-value-point">💡 周三报纸的热门报道和转移谣言...</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/barcelona-vs-manchester-city/report/577689" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="随着拉菲尼亚的制胜球帮助球队以 2-1 战胜曼城，巴塞罗那展现了他们在欧冠的实力。" data-title="Raphinha fires Barcelona to statement victory over Man City" data-date="12-09 06:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-09 06:00</span>
          <span class="news-item-title">拉菲尼亚助巴塞罗那大胜曼城，彰显实力</span>
          <span class="news-item-title-en">Raphinha fires Barcelona to statement victory over Man City</span>
          <span class="news-value-point">💡 随着拉菲尼亚的制胜球帮助球队以 2-1 战胜曼城，巴塞罗那展现了他们在欧冠的实力</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/aston-villa-vs-paris-saint-germain/report/577688" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="阿斯顿维拉在对阵巴黎圣日耳曼的欧冠比赛中被残酷地剥夺了一场难忘的胜利，威廉·帕乔的绝杀进球为卫冕冠军扳平了比分，最终以 1-1 战平。" data-title="Late PSG leveller denies Villa memorable win" data-date="12-09 06:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-09 06:00</span>
          <span class="news-item-title">巴黎圣日耳曼队在最后时刻扳平比分，让阿斯顿维拉队错失难忘的胜利</span>
          <span class="news-item-title-en">Late PSG leveller denies Villa memorable win</span>
          <span class="news-value-point">💡 阿斯顿维拉在对阵巴黎圣日耳曼的欧冠比赛中被残酷地剥夺了一场难忘的胜利，威廉·帕乔的绝杀进球为卫冕冠军扳平了比分，最终以 1-1 战平</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/manchester-united-vs-rb-leipzig/report/577691" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="尽管在比赛的大部分时间里都承受着巨大压力，并被对手总共射门 28 次，曼联仍在欧冠比赛中顽强拼搏，与莱比锡红牛队战成 1-1 平。" data-title="Man Utd battle to valiant draw with RB Leipzig despite conceding 28 shots" data-date="12-09 06:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-09 06:00</span>
          <span class="news-item-title">曼联尽管被莱比锡红牛队射门 28 次，仍顽强地与对手战成平局</span>
          <span class="news-item-title-en">Man Utd battle to valiant draw with RB Leipzig despite conceding 28 shots</span>
          <span class="news-value-point">💡 尽管在比赛的大部分时间里都承受着巨大压力，并被对手总共射门 28 次，曼联仍在欧冠比赛中顽强拼搏，与莱比锡红牛队战成 1-1 平</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/12476234/transfer-centre-live-football-transfer-news-updates-and-rumours" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Transfer Centre LIVE! Poch reveals chat with Sir Alex about January transfers" data-title="Transfer Centre LIVE! Poch reveals chat with Sir Alex about January transfers" data-date="12-09 03:45" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-09 03:45</span>
          <span class="news-item-title">转会中心直播！波切蒂诺透露与弗格森爵士关于1月转会的谈话</span>
          <span class="news-item-title-en">Transfer Centre LIVE! Poch reveals chat with Sir Alex about January transfers</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-09/10745815.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网广州12月9日电 (记者 孙秋霞)第三届穗港两地社区口述历史剧汇演近日在广州荔湾区逢源街道举办，本次活动以烟火美食为切入点，依托口述历史剧这一鲜活载体，串联起穗港同源的节庆记忆，推动两地文化交融。" data-title="第三届穗港两地社区口述历史剧汇演在广州举行" data-date="12-09 21:42" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-09 21:42</span>
          <span class="news-item-title">第三届穗港两地社区口述历史剧汇演在广州举行</span>
          <span class="news-value-point">💡 中新网广州12月9日电 (记者 孙秋霞)第三届穗港两地社区口述历史剧汇演近日在广州荔湾区逢源街道举办，本次活动以烟火美食为切入点，依托口述历史剧…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-09/10745797.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新社内蒙古呼伦贝尔12月9日电 (记者 张玮)位于内蒙古自治区东北部的呼伦贝尔市9日迎来今年入冬以来首轮强极寒天气，最低气温达零下42.9℃。" data-title="内蒙古东北部迎今冬首轮强极寒天气 最低气温达零下42.9℃" data-date="12-09 21:26" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-09 21:26</span>
          <span class="news-item-title">内蒙古东北部迎今冬首轮强极寒天气 最低气温达零下42.9℃</span>
          <span class="news-value-point">💡 中新社内蒙古呼伦贝尔12月9日电 (记者 张玮)位于内蒙古自治区东北部的呼伦贝尔市9日迎来今年入冬以来首轮强极寒天气，最低气温达零下42.9℃</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-09/10745794.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新社西宁12月9日电 (记者 孙睿)青海省气象局9日消息，受冷空气影响，12月6日至8日，青海省大部分地区出现明显降雪降温天气，其中三江源腹地玉树、称多、囊谦、久治、达日出现暴雪，最大累计降雪量为玉树扎西科街道甘达村，累计降雪21.4毫米，为青海省最大；玉树城镇累计降雪达13.1毫米。" data-title="雪漫青海三江源" data-date="12-09 21:22" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-09 21:22</span>
          <span class="news-item-title">雪漫青海三江源</span>
          <span class="news-value-point">💡 中新社西宁12月9日电 (记者 孙睿)青海省气象局9日消息，受冷空气影响，12月6日至8日，青海省大部分地区出现明显降雪降温天气，其中三江源腹地…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/039/516.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 9 日消息，大疆 DJI 云台新品预热，确认将于 12 月 17 日 20:00 发布，slogan 为“好上手，跟拍更拿手”。IT之家届时将为大家带来详细报道，敬请期待。相关阅读：《消息称大疆 12 月中下旬或迎来第二波涨价，涉运动相机和无人机》" data-title="大疆云台新品 12 月 17 日发布" data-date="12-09 21:16" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-09 21:16</span>
          <span class="news-item-title">大疆云台新品 12 月 17 日发布</span>
          <span class="news-value-point">💡 IT之家 12 月 9 日消息，大疆 DJI 云台新品预热，确认将于 12 月 17 日 20:00 发布，slogan 为“好上手，跟拍更拿手…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-09/10745775.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网西安12月9日电 (记者 阿琳娜)记者9日从西北大学获悉，该校文化遗产学院与复旦大学生命科学学院、甘肃省文物考古研究所、厦门大学社会与人类学院等单位合作，研究团队基于甘肃与陕西西部14处考古遗址369例古代个体的全基因组数据，系统构建了该地区约3000年的人群遗传历史。相关成果发表于《科学》(Science)。" data-title="西大团队合作研究揭示甘青地区3000年人群遗传历史" data-date="12-09 21:12" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-09 21:12</span>
          <span class="news-item-title">西大团队合作研究揭示甘青地区3000年人群遗传历史</span>
          <span class="news-value-point">💡 中新网西安12月9日电 (记者 阿琳娜)记者9日从西北大学获悉，该校文化遗产学院与复旦大学生命科学学院、甘肃省文物考古研究所、厦门大学社会与人类…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/039/515.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 9 日消息，微软前员工、Windows 任务管理器开发者大卫 · 普卢默昨天在 X 平台透露，当年 Windows 系统内置的每一款游戏，其实都有开发者的小巧思。普卢默表示，《扫雷》的设计初衷是“教会你的妈妈如何点鼠标右键”；《纸牌》游戏实际上是想教用户如何拖动鼠标。IT之家注意到，《红心大战》的真正目的是展示 Windows for Workgroups 网络功能。IT之家了解到，本作最早于 1992 年随 Windows for Workgroups 3.11 一同推出。这是 Windows 3.1 的网络功能升级版本，《红心大战》展示了其中的 NetDDE 协议，允许玩家通过网络联机游戏。《空当接龙》的设计目的是展示兼容性，它随 Win32s （指建构于 Windo" data-title="微软前员工普卢默谈《扫雷》等 Windows 经典游戏设计初衷：教用户如何点鼠标右键" data-date="12-09 21:11" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-09 21:11</span>
          <span class="news-item-title">微软前员工普卢默谈《扫雷》等 Windows 经典游戏设计初衷：教用户如何点鼠标右键</span>
          <span class="news-value-point">💡 IT之家 12 月 9 日消息，微软前员工、Windows 任务管理器开发者大卫 · 普卢默昨天在 X 平台透露，当年 Windows 系统内置…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/039/514.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 9 日消息，长期关注国内手机市场份额的博主 @RD观测 今日曝光了华为子品牌星芒手机的销量最新数据：截至 2026 W48（11.23-11.29）子系 SO-OSTAOSTA O1 Pro 约 1.24 万参考IT之家此前报道，华为全新子品牌星芒于 11 月 20 日发布首款机型 OSTA O1 Pro，12GB+256GB 版本首发价 5499 元，顶配 16GB+1TB 首发 8799 元。新机提供星芒紫、星云白、星空黑三款配色；配备一块 6.39 英寸 16:9.5 比例 1.5K LTPS 直屏；后置 200Mp 1/1.28&quot; RYYB 主摄 + 50Mp 3.7X RYYB 潜望长焦 + 红枫镜头。OSTA O1 Pro 还搭载麒麟 9030S 旗舰 τ 芯" data-title="消息称华为星芒 OSTA O1 Pro 手机销量破万，首发价 5499 元起" data-date="12-09 21:09" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-09 21:09</span>
          <span class="news-item-title">消息称华为星芒 OSTA O1 Pro 手机销量破万，首发价 5499 元起</span>
          <span class="news-value-point">💡 IT之家 12 月 9 日消息，长期关注国内手机市场份额的博主 @RD观测 今日曝光了华为子品牌星芒手机的销量最新数据：截至 2026 W48（…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-09/10745762.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网新疆吉木萨尔12月9日电 (袁鹏冲)央媒看北庭暨“家门口的幸福”主题采访团9日走进新疆吉木萨尔县泉子街镇，实地探访当地特色民宿集群发展情况，近距离感受当地依托生态资源打造的乡村文旅新业态、民生新变化。" data-title="新疆吉木萨尔：文旅赋能乡村绘就山居幸福图景" data-date="12-09 21:06" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-09 21:06</span>
          <span class="news-item-title">新疆吉木萨尔：文旅赋能乡村绘就山居幸福图景</span>
          <span class="news-value-point">💡 中新网新疆吉木萨尔12月9日电 (袁鹏冲)央媒看北庭暨“家门口的幸福”主题采访团9日走进新疆吉木萨尔县泉子街镇，实地探访当地特色民宿集群发展情况…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-09/10745757.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网西宁12月9日电 (张金花)雪豹在高海拔山脊间巡弋、黑颈鹤振翅栖息、藏野驴、岩羊、藏原羚成群出没……青海省海西州德令哈市林草局9日消息称，近年来，德令哈系统修复全市生态环境，高原生物多样性呈现实质性恢复。" data-title="青海德令哈高原生物多样性呈实质性恢复" data-date="12-09 21:06" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-09 21:06</span>
          <span class="news-item-title">青海德令哈高原生物多样性呈实质性恢复</span>
          <span class="news-value-point">💡 中新网西宁12月9日电 (张金花)雪豹在高海拔山脊间巡弋、黑颈鹤振翅栖息、藏野驴、岩羊、藏原羚成群出没……青海省海西州德令哈市林草局9日消息称，…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/software/windows/classic-windows-games-like-minesweeper-were-secretly-used-to-train-users-on-its-operating-system-legendary-developer-reveals-task-manager-creator-dave-plummer-explains-how-microsoft-bundled-games-to-showcase-functions-and-stress-test-new-features" target="_blank" rel="noopener" data-cat="zonghe" data-summary="前微软开发者戴夫·普拉默（Dave Plummer）解释说，像“纸牌”、“红心大战”、“弹球”和“扫雷”这样的游戏被秘密地用于培训用户和展示新功能。" data-title="Classic Windows games like Minesweeper were secretly used to train users on its operating system, legendary developer reveals" data-date="12-09 20:45" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-09 20:45</span>
          <span class="news-item-title">传奇开发者透露，像《扫雷》这样的经典Windows游戏曾被秘密用于培训用户使用其操作系统。</span>
          <span class="news-item-title-en">Classic Windows games like Minesweeper were secretly used to train users on its operating system, legendary developer reveals</span>
          <span class="news-value-point">💡 前微软开发者戴夫·普拉默（Dave Plummer）解释说，像“纸牌”、“红心大战”、“弹球”和“扫雷”这样的游戏被秘密地用于培训用户和展示新功…</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cm62p6j8el7qo/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zonghe" data-summary="日本多地与香港机场一度无法自动办理旅客报到（值机），其中单是日本航空公司（JAL）已有过百航班取消，超过1.4万旅客受影响。" data-title="航空旅客管理软件 Amadeus 故障波及香港日本 影响上万旅客" data-date="12-09 20:10" data-source="BBC">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-09 20:10</span>
          <span class="news-item-title">航空旅客管理软件 Amadeus 故障波及香港日本 影响上万旅客</span>
          <span class="news-value-point">💡 日本多地与香港机场一度无法自动办理旅客报到（值机），其中单是日本航空公司（JAL）已有过百航班取消，超过1.4万旅客受影响</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-09/10745732.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网太原12月9日电 (记者 杨静)“‘扶残助学圆梦工程’已连续4年纳入山西省政府民生实事。”山西省残联副理事长、新闻发言人李俊斌9日表示，项目实施4年来，累计投入资金近1.19亿元，共资助符合条件大学生2.47万人次，其中残疾人大学生5856人次、困难残疾人家庭子女大学生18830人次，年均帮扶6000余名学生。" data-title="山西“扶残助学圆梦工程”4年资助2.47万人次  托举残疾学子大学梦" data-date="12-09 20:01" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-09 20:01</span>
          <span class="news-item-title">山西“扶残助学圆梦工程”4年资助2.47万人次  托举残疾学子大学梦</span>
          <span class="news-value-point">💡 中新网太原12月9日电 (记者 杨静)“‘扶残助学圆梦工程’已连续4年纳入山西省政府民生实事</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-09/10745724.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网大兴安岭12月9日电(白玉 张钊)12月9日，有着“中国最冷小镇”之称的黑龙江省大兴安岭呼中，最低气温低至-42.1℃，再次刷新今冬最低气温。" data-title="-42.1℃ “中国最冷小镇”呼中再次刷新今冬最低气温" data-date="12-09 19:58" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-09 19:58</span>
          <span class="news-item-title">-42.1℃ “中国最冷小镇”呼中再次刷新今冬最低气温</span>
          <span class="news-value-point">💡 中新网大兴安岭12月9日电(白玉 张钊)12月9日，有着“中国最冷小镇”之称的黑龙江省大兴安岭呼中，最低气温低至-42.1℃，再次刷新今冬最低气…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/hdds/wds-new-trackflex-hard-drives-switch-between-performance-killing-smr-or-faster-cmr-recording-with-just-one-command-up-to-25-percent-more-capacity-but-every-switch-erases-the-drive" target="_blank" rel="noopener" data-cat="zonghe" data-summary="WD 的 TrackFlex 技术使数据中心硬盘能够在 CMR 和 UltraSMR 记录方式之间切换，在 UltraSMR 模式下容量最多可增加 25%。" data-title="WD&#39;s TrackFlex hard drives switch between performance-killing SMR or faster CMR recording with just one command" data-date="12-09 19:30" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-09 19:30</span>
          <span class="news-item-title">WD 的 TrackFlex 硬盘只需一条命令，即可在影响性能的 SMR 和更快的 CMR 记录之间切换</span>
          <span class="news-item-title-en">WD's TrackFlex hard drives switch between performance-killing SMR or faster CMR recording with just one command</span>
          <span class="news-value-point">💡 WD 的 TrackFlex 技术使数据中心硬盘能够在 CMR 和 UltraSMR 记录方式之间切换，在 UltraSMR 模式下容量最多可增…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/article/jeffrey-epstein-sex-abuse-times-investigations.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="以下是我们所了解的这位性侵犯者的信息，他的秘密引发了国际社会对金钱、权力和共谋的清算。请稍后回来查看最新消息。" data-title="The Big Questions About Jeffrey Epstein: What The Times Has Learned" data-date="12-09 19:28" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-09 19:28</span>
          <span class="news-item-title">关于杰弗里·爱泼斯坦的重大疑问：《纽约时报》的调查结果</span>
          <span class="news-item-title-en">The Big Questions About Jeffrey Epstein: What The Times Has Learned</span>
          <span class="news-value-point">💡 以下是我们所了解的这位性侵犯者的信息，他的秘密引发了国际社会对金钱、权力和共谋的清算</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-09 21:50（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
