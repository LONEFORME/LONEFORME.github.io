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
      <span>2027-01-02 04:11 抓取更新</span>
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
        <span class="channel-count">15</span>
      </button>
      <button class="channel-btn" onclick="filterNewsChannel('keji', this)">
        <span>🤖 AI模型 & 芯片算力</span>
        <span class="channel-count">11</span>
      </button>
      <button class="channel-btn" onclick="filterNewsChannel('zuqiu', this)">
        <span>⚽ 英超与足球风云</span>
        <span class="channel-count">13</span>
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
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×14 · 天空体育×12</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.nytimes.com/2027/01/01/us/texas-new-attorney-general-sees-a-fight-ahead-with-trump.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="内森·约翰逊（Nathan Johnson）是近几十年来的首位民主党州议员，他表示不会强制执行课堂上的“十诫”规定，并将反对对堕胎旅行的限制。" data-title="Texas Attorney General Nathan Johnson Takes Aim at GOP Policies" data-date="01-02 02:15" data-source="纽约时报">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
        <span class="hero-featured-date">🕒 01-02 02:15</span>
      </div>
      <h2 class="hero-featured-title">德克萨斯州总检察长内森·约翰逊瞄准共和党政策</h2>
      <div class="hero-featured-title-en">Texas Attorney General Nathan Johnson Takes Aim at GOP Policies</div>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.tomshardware.com/pc-components/gpus/amds-next-gen-rdna-5-gpus-could-pack-3x-the-compute-units-of-the-flagship-rx-9070-xt-latest-adrenalin-driver-reportedly-leaves-room-for-up-to-192" target="_blank" rel="noopener" data-cat="keji" data-summary="据报道，AMD 的 Adrenalin 26.12.1 驱动程序允许 RDNA 5 上有 12 个着色器引擎，这足以让下一代 GPU 理论上拥有 192 个计算单元。" data-title="AMD’s next-gen RDNA 5 GPUs could pack 3X the compute units of the flagship RX 9070 XT — latest Adrenalin driver reportedly leaves room for up to 192" data-date="01-02 03:10" data-source="Tom's Hardware">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
      </div>
      <p class="hero-sub-title">AMD 的下一代 RDNA 5 GPU 的计算单元数量可能是旗舰级 RX 9070 XT 的 3 倍——据报道，最新的 Adrenalin 驱动程序留出了最多 192 个计算单元的空间</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/football/live-blog/11661/13025492/man-utd-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Man Utd latest: Would you sell Amad to AC Milan? Have your say!" data-title="Man Utd latest: Would you sell Amad to AC Milan? Have your say!" data-date="01-02 04:00" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">曼联最新消息：您会把阿马德卖给AC米兰吗？发表您的看法！</p>
    </a>
    <a class="hero-sub-card" href="https://www.nytimes.com/2027/01/01/us/new-laws-taking-effect-january-2027.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="周五，新年伊始，数百项新法律在全国范围内生效。以下是一些需要了解的法律。" data-title="Diet Pills, Pets and Jet Skis: New U.S. Laws Taking Effect on Jan. 1" data-date="01-02 02:46" data-source="纽约时报">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
      </div>
      <p class="hero-sub-title">减肥药、宠物和摩托艇：美国新法律将于1月1日生效</p>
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
        <a class="news-item" href="https://www.nytimes.com/2027/01/01/us/texas-new-attorney-general-sees-a-fight-ahead-with-trump.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="内森·约翰逊（Nathan Johnson）是近几十年来的首位民主党州议员，他表示不会强制执行课堂上的“十诫”规定，并将反对对堕胎旅行的限制。" data-title="Texas Attorney General Nathan Johnson Takes Aim at GOP Policies" data-date="01-02 02:15" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">01-02 02:15</span>
          <span class="news-item-title">德克萨斯州总检察长内森·约翰逊瞄准共和党政策</span>
          <span class="news-item-title-en">Texas Attorney General Nathan Johnson Takes Aim at GOP Policies</span>
          <span class="news-value-point">💡 内森·约翰逊（Nathan Johnson）是近几十年来的首位民主党州议员，他表示不会强制执行课堂上的“十诫”规定，并将反对对堕胎旅行的限制</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2027/01/01/us/politics/sherrod-brown-transgender-issues-campaign.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="2024年，俄亥俄州的谢罗德·布朗（Sherrod Brown）在铺天盖地的广告攻势下失去了参议院席位，这些广告抨击他支持跨性别者权利。2026年，他找到了新的方法。" data-title="How One Democrat Overcame Attacks on Transgender Issues" data-date="01-02 00:33" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">01-02 00:33</span>
          <span class="news-item-title">一位民主党人如何应对跨性别问题方面的攻击</span>
          <span class="news-item-title-en">How One Democrat Overcame Attacks on Transgender Issues</span>
          <span class="news-value-point">💡 2024年，俄亥俄州的谢罗德·布朗（Sherrod Brown）在铺天盖地的广告攻势下失去了参议院席位，这些广告抨击他支持跨性别者权利</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2027/01-01/10758788.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="据美国方面1月1日消息，美国总统特朗普2026年12月31日晚在佛罗里达州海湖庄园表示，美方在古巴问题上不排除任何选项，包括向古巴派遣地面部队。" data-title="特朗普称在古巴问题上不排除任何选项 包括派遣地面部队" data-date="01-01 23:32" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-01 23:32</span>
          <span class="news-item-title">特朗普称在古巴问题上不排除任何选项 包括派遣地面部队</span>
          <span class="news-value-point">💡 据美国方面1月1日消息，美国总统特朗普2026年12月31日晚在佛罗里达州海湖庄园表示，美方在古巴问题上不排除任何选项，包括向古巴派遣地面部队</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/050/836.htm" target="_blank" rel="noopener" data-cat="shizheng" data-summary="IT之家 1 月 1 日消息，据央视新闻 1 月 1 日报道，退役军人事务部、中央军委政治工作部、全国双拥工作领导小组办公室印发《关于做好军人家属证发放和使用管理工作的通知》。《通知》确定，自 2027 年 1 月 1 日起，正式启用军人家属证。据官方介绍，军人家属证以电子证件形式制发，是证明军人家属身份的有效凭证。符合条件的军人家属可根据需要自愿申领，并持证依法享受国家、军队和社会提供的各类优待保障。申领范围按《中华人民共和国军人地位和权益保障法》界定。解放军和武警部队现役军官（含警官）、军士（含警士）、义务兵、军队院校生长军官学员、军士学员，以及改革期间现役干部转改文职人员的家属可以申领，家属包括配偶、父母（扶养人）、未成年子女、不能独立生活的成年子女。目前持证人可享受 4 方面优待：军" data-title="全国统一军人家属证今日启用：电子证件形式制发，线上即可申领" data-date="01-01 22:30" data-source="IT之家">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">01-01 22:30</span>
          <span class="news-item-title">全国统一军人家属证今日启用：电子证件形式制发，线上即可申领</span>
          <span class="news-value-point">💡 IT之家 1 月 1 日消息，据央视新闻 1 月 1 日报道，退役军人事务部、中央军委政治工作部、全国双拥工作领导小组办公室印发《关于做好军人家…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2027/01-01/10758786.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网1月1日电 题：习近平牵挂的甘肃会宁受灾群众，过了个暖乎乎的新年" data-title="习言道丨习近平牵挂的甘肃会宁受灾群众，过了个暖乎乎的新年" data-date="01-01 22:27" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-01 22:27</span>
          <span class="news-item-title">习言道丨习近平牵挂的甘肃会宁受灾群众，过了个暖乎乎的新年</span>
          <span class="news-value-point">💡 中新网1月1日电 题：习近平牵挂的甘肃会宁受灾群众，过了个暖乎乎的新年</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2027/01-01/10758756.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中国国际电视台(CGTN)开播10周年之际，习近平总书记致信祝贺，向电视台全体同志和支持中国国际传播事业的外国专家、友人致以问候，并对加强国际传播能力建设提出殷切期望。总书记的贺信在中央广播电视总台广大干部职工和外国专家、友人中引发热烈反响。" data-title="加强国际传播能力建设 为深化文明交流互鉴 推动构建人类命运共同体作出新贡献——习近平总书记致信祝贺中国国际电视台开播10周年引发热烈反响" data-date="01-01 21:59" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-01 21:59</span>
          <span class="news-item-title">加强国际传播能力建设 为深化文明交流互鉴 推动构建人类命运共同体作出新贡献——习近平总书记致信祝贺中国国际电视台开播10周年引发热烈反响</span>
          <span class="news-value-point">💡 中国国际电视台(CGTN)开播10周年之际，习近平总书记致信祝贺，向电视台全体同志和支持中国国际传播事业的外国专家、友人致以问候，并对加强国际传…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2027/01-01/10758746.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="让我们循着习近平总书记的足迹，回顾2026年“十五五”开局起步的精彩画卷，团结一心、拼搏进取，带着热爱和期许，一起奔赴2027。" data-title="足迹·2026" data-date="01-01 21:59" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-01 21:59</span>
          <span class="news-item-title">足迹·2026</span>
          <span class="news-value-point">💡 让我们循着习近平总书记的足迹，回顾2026年“十五五”开局起步的精彩画卷，团结一心、拼搏进取，带着热爱和期许，一起奔赴2027</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2027/01-01/10758745.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="时代滚滚向前，正是砥砺实干、勇毅担当，让一个个关键时刻化为镌刻征程的历史坐标。" data-title="2026年，习近平总书记带领我们开局起步" data-date="01-01 21:56" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-01 21:56</span>
          <span class="news-item-title">2026年，习近平总书记带领我们开局起步</span>
          <span class="news-value-point">💡 时代滚滚向前，正是砥砺实干、勇毅担当，让一个个关键时刻化为镌刻征程的历史坐标</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2027/01-01/10758753.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="去探索，去打破" data-title="纪录片《同心而行｜青春与梦想》" data-date="01-01 21:45" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-01 21:45</span>
          <span class="news-item-title">纪录片《同心而行｜青春与梦想》</span>
          <span class="news-value-point">💡 去探索，去打破</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/c6d77g3qdypxo/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="shizheng" data-summary="赖清德元旦新年谈话在国际社会高度关注台海情势、中国人民解放军建军百年，以及香港移交30周年的背景下登场。" data-title="赖清德称“和平不能只靠一纸协定” 元旦演说能看到些什么" data-date="01-01 21:44" data-source="BBC">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">01-01 21:44</span>
          <span class="news-item-title">赖清德称“和平不能只靠一纸协定” 元旦演说能看到些什么</span>
          <span class="news-value-point">💡 赖清德元旦新年谈话在国际社会高度关注台海情势、中国人民解放军建军百年，以及香港移交30周年的背景下登场</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2027/01-01/10758773.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="新华社贵阳12月31日电 题：集市“摆摊”听民声 合力化解心头难" data-title="五中全会精神在基层丨集市“摆摊”听民声　合力化解心头难" data-date="01-01 21:29" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-01 21:29</span>
          <span class="news-item-title">五中全会精神在基层丨集市“摆摊”听民声　合力化解心头难</span>
          <span class="news-value-point">💡 新华社贵阳12月31日电 题：集市“摆摊”听民声 合力化解心头难</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2027/01-01/10758739.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京1月1日电 (记者 孙自法)中国科学院工程热物理研究所1月1日发布讣告：中国科学院院士、卓越的工程热物理学家、中国科学院工程热物理研究所研究员徐建中因病医治无效，于当天清晨在北京逝世，享年86岁。" data-title="中国卓越工程热物理学家徐建中院士逝世" data-date="01-01 21:01" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-01 21:01</span>
          <span class="news-item-title">中国卓越工程热物理学家徐建中院士逝世</span>
          <span class="news-value-point">💡 中新网北京1月1日电 (记者 孙自法)中国科学院工程热物理研究所1月1日发布讣告：中国科学院院士、卓越的工程热物理学家、中国科学院工程热物理研究…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2027/01-01/10758730.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社加德满都1月1日电 (记者 崔楠)尼泊尔旅游委员会1月1日公布的数据显示，2026年，尼泊尔共接待国际游客约122.83万人次，同比增长6%，创历史新高。其中，中国游客同比增长约38.5%。" data-title="尼泊尔2026年入境游客量创新高 中国游客增近四成" data-date="01-01 20:46" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-01 20:46</span>
          <span class="news-item-title">尼泊尔2026年入境游客量创新高 中国游客增近四成</span>
          <span class="news-value-point">💡 中新社加德满都1月1日电 (记者 崔楠)尼泊尔旅游委员会1月1日公布的数据显示，2026年，尼泊尔共接待国际游客约122.83万人次，同比增长6…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2027/01/01/us/republicans-majority-democrats.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="共和党议员正处于一个进退两难的境地，他们被充满活力的民主党人和一位提议削减开支、同时又威胁要否决的总统夹在中间。" data-title="A New Dilemma for Republicans in Congress: Cooperate or Capitulate" data-date="01-01 18:01" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">01-01 18:01</span>
          <span class="news-item-title">国会共和党人面临的新困境：合作还是屈服</span>
          <span class="news-item-title-en">A New Dilemma for Republicans in Congress: Cooperate or Capitulate</span>
          <span class="news-value-point">💡 共和党议员正处于一个进退两难的境地，他们被充满活力的民主党人和一位提议削减开支、同时又威胁要否决的总统夹在中间</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2027/01-01/10758400.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网1月1日电 据美国全国广播公司(NBC)报道，当地时间2026年12月31日，美国总统特朗普对该媒体表示，其政府正努力帮助滞留在古巴的美国公民离开该国。" data-title="特朗普：正努力帮助滞留在古巴的美国公民离开" data-date="01-01 12:17" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-01 12:17</span>
          <span class="news-item-title">特朗普：正努力帮助滞留在古巴的美国公民离开</span>
          <span class="news-value-point">💡 中新网1月1日电 据美国全国广播公司(NBC)报道，当地时间2026年12月31日，美国总统特朗普对该媒体表示，其政府正努力帮助滞留在古巴的美国…</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">11 条</span>
    </div>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/gpus/amds-next-gen-rdna-5-gpus-could-pack-3x-the-compute-units-of-the-flagship-rx-9070-xt-latest-adrenalin-driver-reportedly-leaves-room-for-up-to-192" target="_blank" rel="noopener" data-cat="keji" data-summary="据报道，AMD 的 Adrenalin 26.12.1 驱动程序允许 RDNA 5 上有 12 个着色器引擎，这足以让下一代 GPU 理论上拥有 192 个计算单元。" data-title="AMD’s next-gen RDNA 5 GPUs could pack 3X the compute units of the flagship RX 9070 XT — latest Adrenalin driver reportedly leaves room for up to 192" data-date="01-02 03:10" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">01-02 03:10</span>
          <span class="news-item-title">AMD 的下一代 RDNA 5 GPU 的计算单元数量可能是旗舰级 RX 9070 XT 的 3 倍——据报道，最新的 Adrenalin 驱动程序留出了最多 192 个计算单元的空间</span>
          <span class="news-item-title-en">AMD’s next-gen RDNA 5 GPUs could pack 3X the compute units of the flagship RX 9070 XT — latest Adrenalin driver reportedly leaves room for up to 192</span>
          <span class="news-value-point">💡 据报道，AMD 的 Adrenalin 26.12.1 驱动程序允许 RDNA 5 上有 12 个着色器引擎，这足以让下一代 GPU 理论上拥有…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/amds-ryzen-7-7800x3d-drops-to-usd329-at-amazon-hitting-the-lowest-price-since-november-get-usd120-off-one-of-the-best-gaming-cpus-on-am5" target="_blank" rel="noopener" data-cat="keji" data-summary="锐龙7 7800X3D仍然是一款性能出众的CPU，现在您可享受120美元的优惠。" data-title="AMD&#39;s Ryzen 7 7800X3D drops to $329 at Amazon, hitting the lowest price since November" data-date="01-02 02:20" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">01-02 02:20</span>
          <span class="news-item-title">AMD的Ryzen 7 7800X3D在亚马逊降至329美元，创下自11月以来的最低价格</span>
          <span class="news-item-title-en">AMD's Ryzen 7 7800X3D drops to $329 at Amazon, hitting the lowest price since November</span>
          <span class="news-value-point">💡 锐龙7 7800X3D仍然是一款性能出众的CPU，现在您可享受120美元的优惠</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/policy/china-releases-full-ai-law-draft-enables-retaliation-against-foreign-restrictions-proposed-rules-allow-beijing-and-state-departments-to-tighten-llm-guardrails-regulate-offshore-providers" target="_blank" rel="noopener" data-cat="keji" data-summary="该人工智能法律草案包含81条，旨在成为中国关于该技术的总体法律框架。" data-title="China releases full AI law draft, enables retaliation against foreign restrictions — proposed rules allow Beijing and State departments to tighten LLM guardrails, regulate offshore providers" data-date="01-02 02:02" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">01-02 02:02</span>
          <span class="news-item-title">中国发布完整版人工智能法律草案，允许对外国限制措施采取反制措施——拟议的规则允许北京和各部委收紧对大语言模型（LLM）的监管，并对境外提供商进行监管。</span>
          <span class="news-item-title-en">China releases full AI law draft, enables retaliation against foreign restrictions — proposed rules allow Beijing and State departments to tighten LLM guardrails, regulate offshore providers</span>
          <span class="news-value-point">💡 该人工智能法律草案包含81条，旨在成为中国关于该技术的总体法律框架</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/ai-artificial-intelligence/1063985/anthropic-claude-chat-location-data-sift" target="_blank" rel="noopener" data-cat="keji" data-summary="Anthropic表示，其“无意中”将Claude聊天标题和位置数据发送给了第三方欺诈防范平台Sift，且已持续两年多。Anthropic 在周五的更新中写道：“Sift 不需要所有这些数据，我们也不应该" data-title="Anthropic says it ‘unintentionally’ sent chat and location data to a third party" data-date="01-02 00:56" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">01-02 00:56</span>
          <span class="news-item-title">Anthropic表示“无意中”将聊天和位置数据发送给了第三方</span>
          <span class="news-item-title-en">Anthropic says it ‘unintentionally’ sent chat and location data to a third party</span>
          <span class="news-value-point">💡 Anthropic表示，其“无意中”将Claude聊天标题和位置数据发送给了第三方欺诈防范平台Sift，且已持续两年多</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2027/01/01/nyregion/mamdani-campaign-promises-report-card.html" target="_blank" rel="noopener" data-cat="keji" data-summary="佐兰·马姆达尼市长曾承诺，在担任市长期间将“不断改善”纽约市民的生活。他兑现了一些竞选承诺，但放弃了其他承诺。" data-title="Mamdani Ran on Big Promises. How Has He Done So Far?" data-date="01-02 00:54" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">01-02 00:54</span>
          <span class="news-item-title">马姆达尼竞选时许下宏大承诺。到目前为止，他做得怎么样？</span>
          <span class="news-item-title-en">Mamdani Ran on Big Promises. How Has He Done So Far?</span>
          <span class="news-value-point">💡 佐兰·马姆达尼市长曾承诺，在担任市长期间将“不断改善”纽约市民的生活</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/anthropics-ongoing-privacy-firestorm-tests-the-case-for-locally-run-ai-2027-sets-the-stage-for-a-fierce-battle-between-open-weights-and-cloud-models" target="_blank" rel="noopener" data-cat="keji" data-summary="Anthropic持续不断的隐私风波引发了一个重要问题，而这个问题又陷入了监管官僚主义的泥潭。投资本地人工智能系统是否值得？" data-title="Anthropic&#39;s ongoing privacy firestorm tests the case for locally run AI" data-date="01-02 00:20" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">01-02 00:20</span>
          <span class="news-item-title">Anthropic持续不断的隐私风波正在考验本地运行人工智能的案例</span>
          <span class="news-item-title-en">Anthropic's ongoing privacy firestorm tests the case for locally run AI</span>
          <span class="news-value-point">💡 Anthropic持续不断的隐私风波引发了一个重要问题，而这个问题又陷入了监管官僚主义的泥潭</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/050/845.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 1 月 1 日消息，据日本媒体 AKIBA PC Hotline! 今日报道，AMD 高管确认 2027 年将继续延长 AM4 平台支持，并扩大入门级处理器产品阵容，同时继续布局游戏、创作和 AI 等市场。AMD 日本公司组件渠道（APJ）售前负责人佐藤美明在采访中表示，AMD 将继续提供适合游戏、创作和 AI 等不同需求的产品，并通过延长 AM4 插槽支持、扩充低端产品阵容，让用户继续升级和完善 PC。在处理器方面，他还特别推荐了面向 AM4 平台的 R5 5500F，以及面向 AM5 平台的 R5 7500F。前者采用 Zen 3 架构，兼容 DDR4 内存，可供现有 AM4 用户升级时考虑。在 AM4 产品方面，R5 5500F 是 AMD 于 2026 年 9 月最新推出的" data-title="DDR5 太贵：AMD 宣布让 AM4 再战一年，2027 继续支持并扩充入门级 CPU 产品线" data-date="01-01 23:44" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">01-01 23:44</span>
          <span class="news-item-title">DDR5 太贵：AMD 宣布让 AM4 再战一年，2027 继续支持并扩充入门级 CPU 产品线</span>
          <span class="news-value-point">💡 IT之家 1 月 1 日消息，据日本媒体 AKIBA PC Hotline! 今日报道，AMD 高管确认 2027 年将继续延长 AM4 平台支…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/050/841.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 1 月 1 日消息，自从苹果 2020 年开始逐渐用 Apple Silicon 替代英特尔 CPU 后，苹果就为 macOS 移除了其原生外接显卡的能力（最新 macOS 27 不再支持任何英特尔机型）。现在，有开发者借助第三方显卡驱动，成功让搭载 Apple Silicon 芯片的 Mac 实现外接显卡（eGPU）支持。当地时间 2026 年 12 月 31 日，美国开发者 Jeff Geerling 在个人博客发布了其 Windfall 项目，并展示了外置显卡在 Mac 上的实际运行效果。与此前只能用于部分 AI 计算任务的方案不同，该项目还支持通过外置显卡渲染 macOS 桌面、硬件视频编解码以及多显示器输出。在此之前，苹果 Mac 仅有配备雷雳 3（Thunderbolt" data-title="第三方开发者让苹果芯片 Mac 时隔多年重获外接显卡支持，M4 Mac mini + 英伟达 RTX PRO 6000 跑分逼近 M5 Ultra" data-date="01-01 23:16" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">01-01 23:16</span>
          <span class="news-item-title">第三方开发者让苹果芯片 Mac 时隔多年重获外接显卡支持，M4 Mac mini + 英伟达 RTX PRO 6000 跑分逼近 M5 Ultra</span>
          <span class="news-value-point">💡 IT之家 1 月 1 日消息，自从苹果 2020 年开始逐渐用 Apple Silicon 替代英特尔 CPU 后，苹果就为 macOS 移除了…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/googles-tpus-emerge-as-nvidias-chief-rival-in-the-ai-race-with-over-25-percent-of-compute-in-mid-2026-report-claims-the-green-team-slid-slightly-but-still-provided-over-62-percent-of-ai-compute" target="_blank" rel="noopener" data-cat="keji" data-summary="根据Epoch AI的市场份额估算，到2026年中期，谷歌的TPU将占据超过四分之一的AI计算能力，成为英伟达市场主导地位的主要竞争对手。" data-title="Google&#39;s TPUs emerge as Nvidia&#39;s chief rival in the AI race with over 25% of compute in mid" data-date="01-01 23:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">01-01 23:00</span>
          <span class="news-item-title">在人工智能竞赛中，谷歌的TPU已成为英伟达的主要竞争对手，在中端市场占有超过25%的计算份额。</span>
          <span class="news-item-title-en">Google's TPUs emerge as Nvidia's chief rival in the AI race with over 25% of compute in mid</span>
          <span class="news-value-point">💡 根据Epoch AI的市场份额估算，到2026年中期，谷歌的TPU将占据超过四分之一的AI计算能力，成为英伟达市场主导地位的主要竞争对手</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2027/01-01/10758748.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="“‘新新三样’擦亮中国名片”，在2027年新年贺词里，习近平总书记点赞以人工智能、机器人、创新药为代表的中国创新产业。" data-title="学习手记·聆听新年贺词｜“新新三样”擦亮中国名片" data-date="01-01 21:58" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-01 21:58</span>
          <span class="news-item-title">学习手记·聆听新年贺词｜“新新三样”擦亮中国名片</span>
          <span class="news-value-point">💡 “‘新新三样’擦亮中国名片”，在2027年新年贺词里，习近平总书记点赞以人工智能、机器人、创新药为代表的中国创新产业</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/policy/1062472/state-tech-ai-laws-2027" target="_blank" rel="noopener" data-cat="keji" data-summary="截至今日，许多州的人工智能和社交媒体用户正生活在新规之下，这些新规旨在限制在线心理健康危害、不断上涨的能源成本、未披露的人工智能深度伪造等。这些法律包括禁止向儿童提供基于算法的社交媒体信息流，以及……" data-title="Meet the new tech laws of 2027" data-date="01-01 21:00" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">01-01 21:00</span>
          <span class="news-item-title">了解2027年的新科技法律</span>
          <span class="news-item-title-en">Meet the new tech laws of 2027</span>
          <span class="news-value-point">💡 截至今日，许多州的人工智能和社交媒体用户正生活在新规之下，这些新规旨在限制在线心理健康危害、不断上涨的能源成本、未披露的人工智能深度伪造等</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">13 条</span>
    </div>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025492/man-utd-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Man Utd latest: Would you sell Amad to AC Milan? Have your say!" data-title="Man Utd latest: Would you sell Amad to AC Milan? Have your say!" data-date="01-02 04:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">01-02 04:00</span>
          <span class="news-item-title">曼联最新消息：您会把阿马德卖给AC米兰吗？发表您的看法！</span>
          <span class="news-item-title-en">Man Utd latest: Would you sell Amad to AC Milan? Have your say!</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/burnley-vs-sheffield-united/live/560788" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Championship round-up: Leaders Boro crush Preston; WBA beat Stoke to go second" data-title="Championship round-up: Leaders Boro crush Preston; WBA beat Stoke to go second" data-date="01-02 03:50" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">01-02 03:50</span>
          <span class="news-item-title">英冠联赛综述：领头羊米德尔斯堡大胜普雷斯顿；西布朗击败斯托克城，升至第二名</span>
          <span class="news-item-title-en">Championship round-up: Leaders Boro crush Preston; WBA beat Stoke to go second</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025497/chelsea-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Chelsea latest: &#39;Roma in talks to sign Garnacho&#39;" data-title="Chelsea latest: &#39;Roma in talks to sign Garnacho&#39;" data-date="01-02 03:28" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">01-02 03:28</span>
          <span class="news-item-title">切尔西最新消息：“罗马正在商谈签下加纳乔”</span>
          <span class="news-item-title-en">Chelsea latest: 'Roma in talks to sign Garnacho'</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/12476234/transfer-centre-live-football-transfer-news-updates-and-rumours" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Transfer Centre LIVE! AC Milan approach Man Utd for Amad" data-title="Transfer Centre LIVE! AC Milan approach Man Utd for Amad" data-date="01-02 02:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">01-02 02:30</span>
          <span class="news-item-title">转会中心直播！AC米兰向曼联求购阿马德</span>
          <span class="news-item-title-en">Transfer Centre LIVE! AC Milan approach Man Utd for Amad</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/leeds-united-vs-everton/live/559629" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Leeds go in front early on vs Everton LIVE!" data-title="Leeds go in front early on vs Everton LIVE!" data-date="01-02 02:28" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">01-02 02:28</span>
          <span class="news-item-title">利兹联对阵埃弗顿，早早取得领先！直播中！</span>
          <span class="news-item-title-en">Leeds go in front early on vs Everton LIVE!</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13548674/hull-city-transfers-latest-news-rumours-and-gossip-live-updates-goals-and-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Hull latest: Tigers interested in Liverpool&#39;s Elliott" data-title="Hull latest: Tigers interested in Liverpool&#39;s Elliott" data-date="01-02 01:35" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">01-02 01:35</span>
          <span class="news-item-title">赫尔城最新消息：老虎队对利物浦的埃利奥特感兴趣</span>
          <span class="news-item-title-en">Hull latest: Tigers interested in Liverpool's Elliott</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025501/liverpool-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Liverpool latest: Van Dijk injury update ahead of Coventry game" data-title="Liverpool latest: Van Dijk injury update ahead of Coventry game" data-date="01-02 01:17" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">01-02 01:17</span>
          <span class="news-item-title">利物浦最新消息：范迪克在对阵考文垂的比赛前伤情更新</span>
          <span class="news-item-title-en">Liverpool latest: Van Dijk injury update ahead of Coventry game</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025499/man-city-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Man City latest: Donnarumma aware we are &#39;not happy&#39; with errors, says Maresca" data-title="Man City latest: Donnarumma aware we are &#39;not happy&#39; with errors, says Maresca" data-date="01-02 00:44" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">01-02 00:44</span>
          <span class="news-item-title">曼城最新消息：马雷斯卡表示，多纳鲁马知道我们对他的失误“不满意”</span>
          <span class="news-item-title-en">Man City latest: Donnarumma aware we are 'not happy' with errors, says Maresca</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c6geenzn487zo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼联主帅毛里西奥·波切蒂诺赞扬了哈里·马奎尔和卢克·肖，但表示目前续约谈判并不是当务之急。" data-title="Now not the time for Shaw and Maguire contract talks" data-date="01-01 23:44" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">01-01 23:44</span>
          <span class="news-item-title">现在不是与肖和马奎尔进行合同谈判的时候</span>
          <span class="news-item-title-en">Now not the time for Shaw and Maguire contract talks</span>
          <span class="news-value-point">💡 曼联主帅毛里西奥·波切蒂诺赞扬了哈里·马奎尔和卢克·肖，但表示目前续约谈判并不是当务之急</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13025491/aston-villa-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Villa latest: Emery hopeful club can continue progression in 2027" data-title="Villa latest: Emery hopeful club can continue progression in 2027" data-date="01-01 21:31" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">01-01 21:31</span>
          <span class="news-item-title">阿斯顿维拉最新消息：埃梅里希望俱乐部能在 2027 年继续进步</span>
          <span class="news-item-title-en">Villa latest: Emery hopeful club can continue progression in 2027</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c6r77zny7jd7o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼城主教练恩佐·马雷斯卡（Enzo Maresca）表示，他与埃弗顿主教练大卫·莫耶斯（David Moyes）谈到了接替俱乐部传奇人物的挑战，并承认“要比前任瓜迪奥拉（Pep Guardiola）做得更好非常困难”。" data-title="We discussed following legends - Maresca on Moyes chat" data-date="01-01 20:50" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">01-01 20:50</span>
          <span class="news-item-title">我们讨论了以下传奇人物——马雷斯卡谈莫耶斯</span>
          <span class="news-item-title-en">We discussed following legends - Maresca on Moyes chat</span>
          <span class="news-value-point">💡 曼城主教练恩佐·马雷斯卡（Enzo Maresca）表示，他与埃弗顿主教练大卫·莫耶斯（David Moyes）谈到了接替俱乐部传奇人物的挑战，…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/rugby-union/news/12040/13629058/england-to-host-ireland-france-and-italy-at-twickenhams-allianz-stadium-this-year-ahead-of-2027-rugby-world-cup" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="作为备战2027年澳大利亚男子橄榄球世界杯的一部分，英格兰队将于今年晚些时候在安联球场（Allianz Stadium）与爱尔兰、法国和意大利进行三场主场比赛。" data-title="England to host Ireland, France and Italy ahead of 2027 Rugby World Cup" data-date="01-01 18:50" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">01-01 18:50</span>
          <span class="news-item-title">英格兰将在2027年橄榄球世界杯前主场迎战爱尔兰、法国和意大利</span>
          <span class="news-item-title-en">England to host Ireland, France and Italy ahead of 2027 Rugby World Cup</span>
          <span class="news-value-point">💡 作为备战2027年澳大利亚男子橄榄球世界杯的一部分，英格兰队将于今年晚些时候在安联球场（Allianz Stadium）与爱尔兰、法国和意大利进…</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cknvv58z779mo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="BBC体育FPL专家霍莉·尚德（Holly Shand）分析了Fantasy英超联赛经理在第19轮比赛前所面临的一些最大难题。" data-title="Which striker is top priority? FPL gameweek 19 dilemmas" data-date="01-01 16:50" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">01-01 16:50</span>
          <span class="news-item-title">哪位前锋是首选？FPL第19轮困扰</span>
          <span class="news-item-title-en">Which striker is top priority? FPL gameweek 19 dilemmas</span>
          <span class="news-value-point">💡 BBC体育FPL专家霍莉·尚德（Holly Shand）分析了Fantasy英超联赛经理在第19轮比赛前所面临的一些最大难题</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.nytimes.com/2027/01/01/us/new-laws-taking-effect-january-2027.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="周五，新年伊始，数百项新法律在全国范围内生效。以下是一些需要了解的法律。" data-title="Diet Pills, Pets and Jet Skis: New U.S. Laws Taking Effect on Jan. 1" data-date="01-02 02:46" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">01-02 02:46</span>
          <span class="news-item-title">减肥药、宠物和摩托艇：美国新法律将于1月1日生效</span>
          <span class="news-item-title-en">Diet Pills, Pets and Jet Skis: New U.S. Laws Taking Effect on Jan. 1</span>
          <span class="news-value-point">💡 周五，新年伊始，数百项新法律在全国范围内生效</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/darts/live-blog/12040/13628868/world-darts-championship-live-luke-littler-luke-humphries-gary-anderson-in-quarter-final-action-at-alexandra-palace" target="_blank" rel="noopener" data-cat="zonghe" data-summary="World Darts Championship: Humphries leads Gilding, Littler vs Cross to come LIVE!" data-title="World Darts Championship: Humphries leads Gilding, Littler vs Cross to come LIVE!" data-date="01-02 02:30" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">01-02 02:30</span>
          <span class="news-item-title">世界飞镖锦标赛：汉弗莱斯领先吉尔丁，利特勒对阵克罗斯的比赛即将直播！</span>
          <span class="news-item-title-en">World Darts Championship: Humphries leads Gilding, Littler vs Cross to come LIVE!</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2027/01/01/us/politics/kennedy-center-trump.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="根据法律规定，肯尼迪中心的董事会负责维护和保护该机构。然而，表演艺术中心及其董事会却陷入一片混乱。" data-title="The Role of Trump’s Trustees in the Kennedy Center Chaos" data-date="01-02 02:18" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">01-02 02:18</span>
          <span class="news-item-title">特朗普的受托人在肯尼迪中心混乱事件中的角色</span>
          <span class="news-item-title-en">The Role of Trump’s Trustees in the Kennedy Center Chaos</span>
          <span class="news-value-point">💡 根据法律规定，肯尼迪中心的董事会负责维护和保护该机构</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/tech/1063999/google-pixel-11-price-hike" target="_blank" rel="noopener" data-cat="zonghe" data-summary="正如Tom&#39;s Guide和Droid Life此前发现的那样，Google已上调其整个Pixel 11系列的价格，其中512GB机型的价格从1019美元上调至1099美元。价格上涨对Pixel 11 Pro机型的影响最大，因为入门级Pixel 11 Pro的价格" data-title="Google raises Pixel 11 prices by up to $350" data-date="01-02 02:03" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">01-02 02:03</span>
          <span class="news-item-title">谷歌将 Pixel 11 系列价格最高上调 350 美元</span>
          <span class="news-item-title-en">Google raises Pixel 11 prices by up to $350</span>
          <span class="news-value-point">💡 正如Tom's Guide和Droid Life此前发现的那样，Google已上调其整个Pixel 11系列的价格，其中512GB机型的价格从1…</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2027/01/01/social-medias-next-evolution-user-controlled-algorithms/" target="_blank" rel="noopener" data-cat="zonghe" data-summary="戒掉社交媒体说起来容易，做起来难。但是，如果您厌倦了信息流，但又不想完全放弃社交媒体，您可以采取一些措施来重新掌控信息流，让它再次为您所用。" data-title="How to regain control of your feed if you’re sticking with social media" data-date="01-02 02:00" data-source="TechCrunch">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">01-02 02:00</span>
          <span class="news-item-title">如果您坚持使用社交媒体，如何重新掌控您的信息流</span>
          <span class="news-item-title-en">How to regain control of your feed if you’re sticking with social media</span>
          <span class="news-value-point">💡 戒掉社交媒体说起来容易，做起来难</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/monitors/gaming-monitors/asus-rog-strix-xg27ucmg-27-inch-4k-triple-mode-gaming-monitor-review" target="_blank" rel="noopener" data-cat="zonghe" data-summary="华硕 ROG Strix XG27UCMG 是一款 27 英寸 4K IPS 电竞显示器，具有 240 至 488 Hz 的刷新率、Adaptive-Sync、ELMB Sync、DisplayHDR 400 和广色域。它可以适应各种各样的游戏系统和情况。" data-title="Asus ROG Strix XG27UCMG 27-inch 4K triple-mode gaming monitor review: A true chameleon delivering up to 488 Hz at FHD" data-date="01-02 01:36" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">01-02 01:36</span>
          <span class="news-item-title">华硕ROG Strix XG27UCMG 27英寸4K三模电竞显示器评测：一款真正的“变色龙”，在FHD下可达488 Hz</span>
          <span class="news-item-title-en">Asus ROG Strix XG27UCMG 27-inch 4K triple-mode gaming monitor review: A true chameleon delivering up to 488 Hz at FHD</span>
          <span class="news-value-point">💡 华硕 ROG Strix XG27UCMG 是一款 27 英寸 4K IPS 电竞显示器，具有 240 至 488 Hz 的刷新率、Adapti…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/cooling/frore-fanless-airjet-mini-g3-doubles-airflow-with-its-revamped-solid-state-mems-design-laptop-cooling-system-consumes-40-percent-less-power-packs-2-000-pa-of-back-pressure-into-a-2-75mm-slab" target="_blank" rel="noopener" data-cat="zonghe" data-summary="MEMS 的重新设计使第 3 代 AirJet Mini 的净散热量提高了 107%，但功耗也提高了 20%。" data-title="Frore fanless AirJet Mini G3 doubles airflow with its revamped solid" data-date="01-02 00:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">01-02 00:00</span>
          <span class="news-item-title">Frore 无风扇 AirJet Mini G3 通过其经过改进的固态设计使气流增加了一倍</span>
          <span class="news-item-title-en">Frore fanless AirJet Mini G3 doubles airflow with its revamped solid</span>
          <span class="news-value-point">💡 MEMS 的重新设计使第 3 代 AirJet Mini 的净散热量提高了 107%，但功耗也提高了 20%</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/darts/news/12040/13629061/world-darts-championship-ross-smith-hammers-gary-anderson-as-ryan-joyce-defeats-alan-soutar-to-reach-semi-finals" target="_blank" rel="noopener" data-cat="zonghe" data-summary="罗斯·史密斯在元旦以压倒性优势战胜两届世界冠军加里·安德森，强势晋级个人首个世界锦标赛半决赛。" data-title="Smith storms past Anderson to set up semi" data-date="01-02 00:00" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">01-02 00:00</span>
          <span class="news-item-title">史密斯横扫安德森，晋级半决赛</span>
          <span class="news-item-title-en">Smith storms past Anderson to set up semi</span>
          <span class="news-value-point">💡 罗斯·史密斯在元旦以压倒性优势战胜两届世界冠军加里·安德森，强势晋级个人首个世界锦标赛半决赛</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2027/01-01/10758789.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="为贯彻落实《中华人民共和国军人地位和权益保障法》有关要求，从今天(1月1日)开始，正式启用军人家属证。" data-title="军属电子凭证让优待服务和实惠触手可及" data-date="01-01 23:39" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-01 23:39</span>
          <span class="news-item-title">军属电子凭证让优待服务和实惠触手可及</span>
          <span class="news-value-point">💡 为贯彻落实《中华人民共和国军人地位和权益保障法》有关要求，从今天(1月1日)开始，正式启用军人家属证</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/desktops/pc-building/modder-builds-real-life-kfc-console-gaming-pc-inside-a-7-5l-air-fryer-rtx-5050-blower-mod-keeps-fried-chicken-at-44-6c-during-30-minutes-of-cyberpunk-2077" target="_blank" rel="noopener" data-cat="zonghe" data-summary="我们最喜爱的疯狂改装玩家之一将一台空气炸锅改装成了类似肯德基游戏机的游戏电脑。由于酷冷至尊肯德基游戏机悄然停产，TrashBench感到沮丧，于是拿来一款时下流行的迷你烤箱，将“所有东西”都拆了下来。" data-title="Modder builds real-life KFC Console by jamming gaming PC and fried chicken inside a 7.5L air fryer" data-date="01-01 23:24" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">01-01 23:24</span>
          <span class="news-item-title">一位“模组玩家”将游戏电脑和炸鸡塞进7.5升空气炸锅，打造出真实的肯德基游戏机。</span>
          <span class="news-item-title-en">Modder builds real-life KFC Console by jamming gaming PC and fried chicken inside a 7.5L air fryer</span>
          <span class="news-value-point">💡 我们最喜爱的疯狂改装玩家之一将一台空气炸锅改装成了类似肯德基游戏机的游戏电脑</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/050/840.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 1 月 1 日消息，据 CBS News 于 2026 年 12 月 31 日报道，AI 辅助的网络攻击激增，使网络安全事件响应团队长期处于满负荷状态，部分公司已开始拒接新的委托。据该媒体报道，网络安全公司 Counter Hack 创始人 Ed Skoudis 表示，这些公司严重超出服务能力，甚至无法履行与客户签订的预付服务协议。他估算，能够处理入侵事件的专家每周工作达 80 小时。据 2026 年 12 月发布的 ISC2 劳动力研究，对全球 1.7 万余名网络安全从业者的调查显示，近三分之二（63%）称所在组织缺少预防和排查安全问题所需的人手，77% 处于中度到高度工作压力之下。报道称，攻击侧数据来自 CrowdStrike 年度威胁报告。2026 年 7 月至 11 月，该" data-title="AI 辅助攻击 4 个月增 91 倍：网安团队满负荷，超六成从业者称缺人" data-date="01-01 23:15" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">01-01 23:15</span>
          <span class="news-item-title">AI 辅助攻击 4 个月增 91 倍：网安团队满负荷，超六成从业者称缺人</span>
          <span class="news-value-point">💡 IT之家 1 月 1 日消息，据 CBS News 于 2026 年 12 月 31 日报道，AI 辅助的网络攻击激增，使网络安全事件响应团队长…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/050/839.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 1 月 1 日消息，法国轮胎制造商米其林集团于当地时间 1 月 1 日发布公告，宣布公司目前正遭遇网络安全事件，部分信息系统已受到影响。米其林表示，在检测到该事件后，集团立即调动相关团队，隔离受影响的系统并采取必要的防护措施。米其林警告，这些防护措施可能导致部分运行环境和应用程序出现中断，进而影响公司提供的服务。目前，相关团队正全力减少事件对客户造成的影响，并争取尽快逐步恢复正常运营。米其林强调，保障信息系统安全、保护数据，以及为客户、合作伙伴和员工提供支持，是公司的首要任务。截至IT之家发稿，米其林暂未披露网络安全事件的具体原因，也未说明是否涉及数据泄露及预计恢复时间。" data-title="米其林承认遭遇网络安全事件：已着手隔离受影响系统，争取尽快恢复正常运营" data-date="01-01 22:52" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">01-01 22:52</span>
          <span class="news-item-title">米其林承认遭遇网络安全事件：已着手隔离受影响系统，争取尽快恢复正常运营</span>
          <span class="news-value-point">💡 IT之家 1 月 1 日消息，法国轮胎制造商米其林集团于当地时间 1 月 1 日发布公告，宣布公司目前正遭遇网络安全事件，部分信息系统已受到影响</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/050/837.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 1 月 1 日消息，距离正式发售还有半个月，如龙工作室新作《异于天堂》（STRANGER THAN HEAVEN）实体版已出现偷跑案例，有玩家称自己已经拿到游戏光盘并开始游玩。居住在法国北部的玩家 CaptainCookWW 于 2026 年 12 月 31 日在 X 上发帖称，他已经提前拿到了《异于天堂》的 PS5 实体版，并成功玩上了游戏。在此次偷跑消息传出之前，德国零售店就已被曝提前将这款游戏摆上货架。据 TheGamer 此前报道，德国网友 ruoraen 发现，当地一家 Müller 零售店的货架上已摆放着内含游戏光盘的完整实体版，顾客可以直接拿取。不过，有网友表示，自己或朋友尝试提前购买时遭到店员拒绝，对方要求等到正式发售后再来购买。随着实体版提前流入玩家手中，未来几天" data-title="抢先全球 99.99% 的人：距发售还有半个月，世嘉《异于天堂》实体版已流入玩家手中" data-date="01-01 22:46" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">01-01 22:46</span>
          <span class="news-item-title">抢先全球 99.99% 的人：距发售还有半个月，世嘉《异于天堂》实体版已流入玩家手中</span>
          <span class="news-value-point">💡 IT之家 1 月 1 日消息，距离正式发售还有半个月，如龙工作室新作《异于天堂》（STRANGER THAN HEAVEN）实体版已出现偷跑案例…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2027/01-01/10758784.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新社安徽黄山1月1日电 题：飞天鳌鱼带火古村夜游 安徽唐模留住八方游客" data-title="（走进中国乡村）飞天鳌鱼带火古村夜游 安徽唐模留住八方游客" data-date="01-01 22:19" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-01 22:19</span>
          <span class="news-item-title">（走进中国乡村）飞天鳌鱼带火古村夜游 安徽唐模留住八方游客</span>
          <span class="news-value-point">💡 中新社安徽黄山1月1日电 题：飞天鳌鱼带火古村夜游 安徽唐模留住八方游客</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2027/01-01/10758785.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新社西安1月1日电 (记者 杨英琦 梅镱泷)2027年1月1日晚，随着2027长安灯会亮灯仪式举行，西安城墙、西安大唐芙蓉园两处的数十组花灯次第点亮，有600多年历史的西安明城墙迎来第四十届新春灯会。" data-title="四十载灯火映长安 西安城墙新春灯会启幕" data-date="01-01 22:18" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-01 22:18</span>
          <span class="news-item-title">四十载灯火映长安 西安城墙新春灯会启幕</span>
          <span class="news-value-point">💡 中新社西安1月1日电 (记者 杨英琦 梅镱泷)2027年1月1日晚，随着2027长安灯会亮灯仪式举行，西安城墙、西安大唐芙蓉园两处的数十组花灯次…</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2027-01-02 04:11（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
