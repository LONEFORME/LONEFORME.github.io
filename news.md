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
      <span>2027-01-01 23:57 抓取更新</span>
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
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×19 · Tom's Hardware×10</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.chinanews.com.cn/gj/2027/01-01/10758788.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="据美国方面1月1日消息，美国总统特朗普2026年12月31日晚在佛罗里达州海湖庄园表示，美方在古巴问题上不排除任何选项，包括向古巴派遣地面部队。" data-title="特朗普称在古巴问题上不排除任何选项 包括派遣地面部队" data-date="01-01 23:32" data-source="中国新闻网">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
        <span class="hero-featured-date">🕒 01-01 23:32</span>
      </div>
      <h2 class="hero-featured-title">特朗普称在古巴问题上不排除任何选项 包括派遣地面部队</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.ithome.com/1/050/841.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 1 月 1 日消息，自从苹果 2020 年开始逐渐用 Apple Silicon 替代英特尔 CPU 后，苹果就为 macOS 移除了其原生外接显卡的能力（最新 macOS 27 不再支持任何英特尔机型）。现在，有开发者借助第三方显卡驱动，成功让搭载 Apple Silicon 芯片的 Mac 实现外接显卡（eGPU）支持。当地时间 2026 年 12 月 31 日，美国开发者 Jeff Geerling 在个人博客发布了其 Windfall 项目，并展示了外置显卡在 Mac 上的实际运行效果。与此前只能用于部分 AI 计算任务的方案不同，该项目还支持通过外置显卡渲染 macOS 桌面、硬件视频编解码以及多显示器输出。在此之前，苹果 Mac 仅有配备雷雳 3（Thunderbolt" data-title="第三方开发者让苹果芯片 Mac 时隔多年重获外接显卡支持，M4 Mac mini + 英伟达 RTX PRO 6000 跑分逼近 M5 Ultra" data-date="01-01 23:16" data-source="IT之家">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-cn">🇨🇳 IT之家</span>
      </div>
      <p class="hero-sub-title">第三方开发者让苹果芯片 Mac 时隔多年重获外接显卡支持，M4 Mac mini + 英伟达 RTX PRO 6000 跑分逼近 M5 Ultra</p>
    </a>
    <a class="hero-sub-card" href="https://www.bbc.co.uk/sport/football/articles/c6geenzn487zo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼联主帅毛里西奥·波切蒂诺赞扬了哈里·马奎尔和卢克·肖，但表示目前续约谈判并不是当务之急。" data-title="Now not the time for Shaw and Maguire contract talks" data-date="01-01 23:44" data-source="BBC">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-bbc">🇬🇧 BBC</span>
      </div>
      <p class="hero-sub-title">现在不是与肖和马奎尔进行合同谈判的时候</p>
    </a>
    <a class="hero-sub-card" href="https://www.nytimes.com/2027/01/01/weather/southern-california-storms.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="The region has already been inundated with heavy rains and mudslides this week. Forecasters expect the worst of the storm to last until the afternoon." data-title="Forecasters Warn of Floods and Tornadoes as Storm Batters Southern California" data-date="01-01 23:46" data-source="纽约时报">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
      </div>
      <p class="hero-sub-title">随着风暴袭击南加州，气象预报员警告称将有洪水和龙卷风</p>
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
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2027/01-01/10758477.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="贵州遵义，连续十次获评全国双拥模范城。九十多年前，遵义，写下中国革命的伟大转折。九十多年后，这片红色热土见证了无数退役军人的人生转折。" data-title="这里有个“八一”班：当过兵的人，就不怕苦累！" data-date="01-01 16:25" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-01 16:25</span>
          <span class="news-item-title">这里有个“八一”班：当过兵的人，就不怕苦累！</span>
          <span class="news-value-point">💡 贵州遵义，连续十次获评全国双拥模范城</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2027/01-01/10758319.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="学习笔记丨新年贺词里的这些金句，温暖又有力！" data-title="学习笔记丨新年贺词里的这些金句，温暖又有力！" data-date="01-01 16:09" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-01 16:09</span>
          <span class="news-item-title">学习笔记丨新年贺词里的这些金句，温暖又有力！</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2027/01-01/10758333.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="“当今世界变乱交织。中俄美三国元首实现历史性会晤，发表和平宣言，为推动全球稳定、安全、发展发挥积极作用。我们在上合、金砖、G20等国际场合阐发中国主张，四大全球倡议汇聚广泛共识。国际上的新朋老友纷至沓来，亚太经合组织深圳会议发出共促繁荣的时代强音。”二〇二七年新年贺词中，习近平主席回望2026年中国外交成就，表示中国愿同各国一起，立己达人、美美与共、同行大道，推动构建人类命运共同体。" data-title="做动荡世界的稳定力量" data-date="01-01 16:08" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-01 16:08</span>
          <span class="news-item-title">做动荡世界的稳定力量</span>
          <span class="news-value-point">💡 “当今世界变乱交织</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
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
        <a class="news-item" href="https://www.tomshardware.com/pc-components/gpu-drivers/open-source-driver-supports-using-nvidia-and-amd-gpus-with-apple-m4-windfall-metal-driver-demoed-pairing-macbook-air-m4-with-rtx-pro-6000-egpu-rivaling-m5-ultra-mac-studio-performance-in-some-workloads" target="_blank" rel="noopener" data-cat="keji" data-summary="一款时尚的 Apple MacBook Air M4 通过使用 USB4 eGPU 和 Jeff Geerling 的 Windfall 驱动程序，性能得到了提升，足以与 M5 Ultra Mac Studio 等重量级产品竞争。" data-title="Open-source driver supports using Nvidia and AMD GPUs with Apple M4" data-date="01-01 22:40" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">01-01 22:40</span>
          <span class="news-item-title">开源驱动程序支持在 Apple M4 上使用 Nvidia 和 AMD GPU</span>
          <span class="news-item-title-en">Open-source driver supports using Nvidia and AMD GPUs with Apple M4</span>
          <span class="news-value-point">💡 一款时尚的 Apple MacBook Air M4 通过使用 USB4 eGPU 和 Jeff Geerling 的 Windfall 驱动程…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/gpus/startups-free-dlss-rival-brings-ai-upscaling-and-ray-reconstruction-to-nvidia-amd-and-intel-gpus-claims-up-to-30-percent-speed-lead-over-nvidia-but-only-at-native-4k" target="_blank" rel="noopener" data-cat="keji" data-summary="Apex Compute 为其面向 Nvidia、AMD 和 Intel GPU 的免费 DLSS 替代方案新增了超分辨率和光线重建功能。" data-title="Startup&#39;s free DLSS rival brings AI upscaling and ray reconstruction to Nvidia, AMD, and Intel GPUs" data-date="01-01 22:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">01-01 22:00</span>
          <span class="news-item-title">初创公司的免费DLSS竞争对手为Nvidia、AMD和Intel的GPU带来了AI超分和光线重建技术</span>
          <span class="news-item-title-en">Startup's free DLSS rival brings AI upscaling and ray reconstruction to Nvidia, AMD, and Intel GPUs</span>
          <span class="news-value-point">💡 Apex Compute 为其面向 Nvidia、AMD 和 Intel GPU 的免费 DLSS 替代方案新增了超分辨率和光线重建功能</span>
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
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2027/01-01/10758471.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="一条线如何“丈量”2026？从AI算力爆发，到光伏装机历史性超越煤电；从C919国产大飞机加速商业化，到2000亿件快递串起万家灯火，每一组带着中国刻度的数据背后，都是我们奋勇向前的坚实脚步。" data-title="一条线，“丈量”2026" data-date="01-01 16:25" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-01 16:25</span>
          <span class="news-item-title">一条线，“丈量”2026</span>
          <span class="news-value-point">💡 一条线如何“丈量”2026</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/050/784.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 1 月 1 日消息，安全公司 StepSecurity 今天（1 月 1 日）发布博文，披露开源安全工具厂商 ProjectDiscovery 的多个 GitHub 仓库出现 CI 密钥泄露事件。IT之家注：CI 是“持续集成”（Continuous Integration）的简称，指开发者每次提交代码后，系统自动完成构建、测试等检查的做法。它的目的是尽早发现问题，减少人工重复操作。本次事件涉及访问 Token、GitHub Actions 改动，以及带有效签名的探测模板被发布。ProjectDiscovery 事后回应称，这是其使用自有 AI 智能体开展的大规模红队演练，但智能体“超出了预定范围”。据 StepSecurity 分析，问题出在 nuclei-templates 仓" data-title="大水冲了龙王庙：安全厂商内部 AI 攻防演练失控，真把自家开源代码库给“黑”了" data-date="01-01 16:24" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">01-01 16:24</span>
          <span class="news-item-title">大水冲了龙王庙：安全厂商内部 AI 攻防演练失控，真把自家开源代码库给“黑”了</span>
          <span class="news-value-point">💡 IT之家 1 月 1 日消息，安全公司 StepSecurity 今天（1 月 1 日）发布博文，披露开源安全工具厂商 ProjectDisco…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/050/780.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 1 月 1 日消息，据 Semafor 当地时间周四援引美国国家情报总监 Jay Clayton（杰伊 · 克莱顿）的消息报道，OpenAI、Anthropic、Meta 及其他美国主要科技公司已聘请独立机构，对其 AI 安全性进行监测，这是今年早些时候科技公司与白宫签署的非约束性协议的一部分。作为白宫超级智能（Super Intelligence）协议签署方，这些公司还指定了内部审核团队，并成立了独立的董事会级委员会以监督内部控制。图源：PixabayIT之家从报道获悉，来自谷歌、SpaceX、英伟达、亚马逊和微软等公司代表也签署了该协议。报道认为，任命这些监督员将有助于强化行政部门的立场：即 AI 企业能够实现自我监管，而无需采用立法者所提议的那种监管规定。杰伊 · 克莱顿表示" data-title="美国白宫出手，OpenAI、Anthropic 等头部科技公司已聘请独立机构监管 AI" data-date="01-01 16:18" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">01-01 16:18</span>
          <span class="news-item-title">美国白宫出手，OpenAI、Anthropic 等头部科技公司已聘请独立机构监管 AI</span>
          <span class="news-value-point">💡 IT之家 1 月 1 日消息，据 Semafor 当地时间周四援引美国国家情报总监 Jay Clayton（杰伊 · 克莱顿）的消息报道，Ope…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2027/01-01/10758480.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="中新网海口1月1日电 (记者 王晓斌)1月1日，海南省算力券政策正式施行。根据《海南省算力券管理办法(试行)》，企业购买智能算力服务用于大模型训练推理、AI行业应用、数据标注等场景，可按合同实际结算金额的20%获得财政奖励，单家企业年度累计兑现不超过200万元，每次兑现最低不少于1万元。" data-title="海南算力券政策今起施行：买智能算力补20%" data-date="01-01 15:59" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-01 15:59</span>
          <span class="news-item-title">海南算力券政策今起施行：买智能算力补20%</span>
          <span class="news-value-point">💡 中新网海口1月1日电 (记者 王晓斌)1月1日，海南省算力券政策正式施行</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/cyber-security/nsa-cisa-and-nist-confirm-ai-discovered-weaknesses-in-public-key-cryptography-us-government-urges-immediate-mitigation-as-chrome-and-firefox-prepare-to-drop-p-256-certificates-by-march-2027" target="_blank" rel="noopener" data-cat="keji" data-summary="作为12月2日联合声明的后续行动，美国五个联邦机构确认，前沿人工智能实验室的发现使DSA、已弃用的Diffie-Hellman群、基于配对的加密技术以及P-384和P-521以外的素域椭圆曲线" data-title="NSA, CISA, and NIST confirm AI discovered weaknesses in public-key cryptography — US government urges immediate mitigation as Chrome and Firefox prepare to drop P-256 certificates by March 2027" data-date="01-01 03:52" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">01-01 03:52</span>
          <span class="news-item-title">美国国家安全局、CISA 和美国国家标准与技术研究院证实，人工智能发现了公钥加密中的漏洞——美国政府敦促立即采取缓解措施，因为 Chrome 和 Firefox 计划在 2027 年 3 月前弃用 P-256 证书。</span>
          <span class="news-item-title-en">NSA, CISA, and NIST confirm AI discovered weaknesses in public-key cryptography — US government urges immediate mitigation as Chrome and Firefox prepare to drop P-256 certificates by March 2027</span>
          <span class="news-value-point">💡 作为12月2日联合声明的后续行动，美国五个联邦机构确认，前沿人工智能实验室的发现使DSA、已弃用的Diffie-Hellman群、基于配对的加密…</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/31/ai-is-coming-up-with-math-that-even-experts-find-strange/" target="_blank" rel="noopener" data-cat="keji" data-summary="人工智能现在可能正在产生自己的想法，包括一种奇怪的新型数学。" data-title="AI is coming up with math that even experts find strange" data-date="01-01 03:27" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">01-01 03:27</span>
          <span class="news-item-title">人工智能正在提出连专家都觉得奇怪的数学方法</span>
          <span class="news-item-title-en">AI is coming up with math that even experts find strange</span>
          <span class="news-value-point">💡 人工智能现在可能正在产生自己的想法，包括一种奇怪的新型数学</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/metas-ai-chief-called-humans-so-stupid-and-said-ai-giants-will-hollow-out-the-economy-he-now-apologizes-after-backlash-from-leaked-audio" target="_blank" rel="noopener" data-cat="keji" data-summary="亚历山大·王（Alexandr Wang）的争议性言论出现在一段泄露的录音中，该录音来自今年夏天举行的一场活动。" data-title="Meta’s AI chief apologizes for calling humans ‘so stupid’ and saying AI giants will hollow out the economy — apology comes after backlash from leaked audio" data-date="01-01 03:07" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">01-01 03:07</span>
          <span class="news-item-title">Meta的首席人工智能官因称人类“如此愚蠢”以及人工智能巨头将掏空经济而道歉——此次道歉是在一段音频泄露后引发强烈反响之后作出的。</span>
          <span class="news-item-title-en">Meta’s AI chief apologizes for calling humans ‘so stupid’ and saying AI giants will hollow out the economy — apology comes after backlash from leaked audio</span>
          <span class="news-value-point">💡 亚历山大·王（Alexandr Wang）的争议性言论出现在一段泄露的录音中，该录音来自今年夏天举行的一场活动</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/31/the-ai-graveyard-a-running-list-of-projects-and-startups-that-didnt-make-it/" target="_blank" rel="noopener" data-cat="keji" data-summary="从苹果一再推迟Siri AI到OpenAI凌乱的“超级应用”发布，以下是关闭或未达到预期的人工智能项目。" data-title="The AI graveyard: a running list of projects and startups that didn’t make it" data-date="01-01 02:30" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">01-01 02:30</span>
          <span class="news-item-title">人工智能墓地：未成功完成的项目和初创公司的运行列表</span>
          <span class="news-item-title-en">The AI graveyard: a running list of projects and startups that didn’t make it</span>
          <span class="news-value-point">💡 从苹果一再推迟Siri AI到OpenAI凌乱的“超级应用”发布，以下是关闭或未达到预期的人工智能项目</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/claude-users-sue-anthropic-over-hidden-umber-finch-scanning-software-that-functioned-as-spyware-proposed-classes-cover-free-pro-max-and-ultra-accounts-checked-between-december-15-and-27" target="_blank" rel="noopener" data-cat="keji" data-summary="12月30日，两名Claude订阅用户在加利福尼亚州北区法院对Anthropic提起拟议的集体诉讼，指控该公司利用Claude Desktop更新秘密安装了Umber Finch，这是一个用于检查使用情况的隐藏组件。" data-title="Claude users sue Anthropic over hidden ‘Umber Finch’ scanning software that functioned as spyware — proposed classes cover Free, Pro, Max, and Ultra accounts checked between December 15 and 27" data-date="01-01 01:32" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">01-01 01:32</span>
          <span class="news-item-title">Claude用户起诉Anthropic使用具有间谍软件功能的隐藏式“Umber Finch”扫描软件——拟议的集体诉讼涵盖12月15日至27日期间被检查的免费、Pro、Max和Ultra账户。</span>
          <span class="news-item-title-en">Claude users sue Anthropic over hidden ‘Umber Finch’ scanning software that functioned as spyware — proposed classes cover Free, Pro, Max, and Ultra accounts checked between December 15 and 27</span>
          <span class="news-value-point">💡 12月30日，两名Claude订阅用户在加利福尼亚州北区法院对Anthropic提起拟议的集体诉讼，指控该公司利用Claude Desktop更…</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c6geenzn487zo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼联主帅毛里西奥·波切蒂诺赞扬了哈里·马奎尔和卢克·肖，但表示目前续约谈判并不是当务之急。" data-title="Now not the time for Shaw and Maguire contract talks" data-date="01-01 23:44" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">01-01 23:44</span>
          <span class="news-item-title">现在不是与肖和马奎尔进行合同谈判的时候</span>
          <span class="news-item-title-en">Now not the time for Shaw and Maguire contract talks</span>
          <span class="news-value-point">💡 曼联主帅毛里西奥·波切蒂诺赞扬了哈里·马奎尔和卢克·肖，但表示目前续约谈判并不是当务之急</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025489/tottenham-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Spurs latest: Richarlison arrives in Turkey ahead of move to Trabzonspor" data-title="Spurs latest: Richarlison arrives in Turkey ahead of move to Trabzonspor" data-date="01-01 23:04" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">01-01 23:04</span>
          <span class="news-item-title">热刺最新消息：理查利森在转会特拉布宗体育队之前抵达土耳其</span>
          <span class="news-item-title-en">Spurs latest: Richarlison arrives in Turkey ahead of move to Trabzonspor</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025492/man-utd-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Man Utd latest: Poch will think long term with transfer window dealings" data-title="Man Utd latest: Poch will think long term with transfer window dealings" data-date="01-01 22:02" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">01-01 22:02</span>
          <span class="news-item-title">曼联最新消息：波切蒂诺将在转会窗口交易中考虑长远利益</span>
          <span class="news-item-title-en">Man Utd latest: Poch will think long term with transfer window dealings</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025501/liverpool-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Liverpool latest: Iraola anticipating &#39;some movement&#39; in window" data-title="Liverpool latest: Iraola anticipating &#39;some movement&#39; in window" data-date="01-01 21:42" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">01-01 21:42</span>
          <span class="news-item-title">利物浦最新消息：伊拉奥拉预计转会窗口会有“一些动作”</span>
          <span class="news-item-title-en">Liverpool latest: Iraola anticipating 'some movement' in window</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13025491/aston-villa-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Villa latest: Emery hopeful club can continue progression in 2027" data-title="Villa latest: Emery hopeful club can continue progression in 2027" data-date="01-01 21:31" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">01-01 21:31</span>
          <span class="news-item-title">阿斯顿维拉最新消息：埃梅里希望俱乐部能在 2027 年继续进步</span>
          <span class="news-item-title-en">Villa latest: Emery hopeful club can continue progression in 2027</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025497/chelsea-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Chelsea latest: Alonso wants club to avoid mistakes of Fofana controversy" data-title="Chelsea latest: Alonso wants club to avoid mistakes of Fofana controversy" data-date="01-01 21:04" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">01-01 21:04</span>
          <span class="news-item-title">切尔西最新消息：阿隆索希望俱乐部避免重蹈福法纳争议的覆辙</span>
          <span class="news-item-title-en">Chelsea latest: Alonso wants club to avoid mistakes of Fofana controversy</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c6r77zny7jd7o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼城主教练恩佐·马雷斯卡（Enzo Maresca）表示，他与埃弗顿主教练大卫·莫耶斯（David Moyes）谈到了接替俱乐部传奇人物的挑战，并承认“要比前任瓜迪奥拉（Pep Guardiola）做得更好非常困难”。" data-title="We discussed following legends - Maresca on Moyes chat" data-date="01-01 20:50" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">01-01 20:50</span>
          <span class="news-item-title">我们讨论了以下传奇人物——马雷斯卡谈莫耶斯</span>
          <span class="news-item-title-en">We discussed following legends - Maresca on Moyes chat</span>
          <span class="news-value-point">💡 曼城主教练恩佐·马雷斯卡（Enzo Maresca）表示，他与埃弗顿主教练大卫·莫耶斯（David Moyes）谈到了接替俱乐部传奇人物的挑战，…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/bristol-city-vs-west-ham-united/live/560787" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Nightmare start for Ramsey! West Ham lead at Bristol City LIVE!" data-title="Nightmare start for Ramsey! West Ham lead at Bristol City LIVE!" data-date="01-01 20:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">01-01 20:00</span>
          <span class="news-item-title">拉姆塞的噩梦开局！西汉姆联在布里斯托尔城领先，正在直播！</span>
          <span class="news-item-title-en">Nightmare start for Ramsey! West Ham lead at Bristol City LIVE!</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025499/man-city-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Man City latest: &#39;No one has asked to leave club,&#39; says Maresca" data-title="Man City latest: &#39;No one has asked to leave club,&#39; says Maresca" data-date="01-01 19:34" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">01-01 19:34</span>
          <span class="news-item-title">曼城最新消息：马雷斯卡表示“没有人提出要离开俱乐部”</span>
          <span class="news-item-title-en">Man City latest: 'No one has asked to leave club,' says Maresca</span>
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
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/ckm225d7mn31o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="西班牙人队已允许埃弗顿与前锋罗伯托·费尔南德斯商谈1月份的转会事宜。" data-title="Everton to open talks with Espanyol striker Fernandez" data-date="01-01 04:03" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">01-01 04:03</span>
          <span class="news-item-title">埃弗顿将与西班牙人前锋费尔南德斯展开谈判</span>
          <span class="news-item-title-en">Everton to open talks with Espanyol striker Fernandez</span>
          <span class="news-value-point">💡 西班牙人队已允许埃弗顿与前锋罗伯托·费尔南德斯商谈1月份的转会事宜</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/12507208/football-latest-news-gossip" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Gary Neville Podcast: Man Utd have turned a corner" data-title="Gary Neville Podcast: Man Utd have turned a corner" data-date="01-01 01:10" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">01-01 01:10</span>
          <span class="news-item-title">加里·内维尔播客：曼联已走出低谷</span>
          <span class="news-item-title-en">Gary Neville Podcast: Man Utd have turned a corner</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c6pwwzjvd2ddo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="随着出售谈判的进展，埃弗顿对在 2027 年夏季之前找到新东家持乐观态度。" data-title="Everton aiming to have new owners by summer 2027" data-date="01-01 01:01" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">01-01 01:01</span>
          <span class="news-item-title">埃弗顿的目标是在 2027 年夏季迎来新东家</span>
          <span class="news-item-title-en">Everton aiming to have new owners by summer 2027</span>
          <span class="news-value-point">💡 随着出售谈判的进展，埃弗顿对在 2027 年夏季之前找到新东家持乐观态度</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/12476234/transfer-centre-live-football-transfer-news-updates-and-rumours" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Transfer Centre LIVE! English window open as JJ Gabriel speaks on Real move" data-title="Transfer Centre LIVE! English window open as JJ Gabriel speaks on Real move" data-date="01-01 01:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">01-01 01:00</span>
          <span class="news-item-title">转会中心直播！英语窗口开启，JJ·加布里埃尔谈论皇马转会</span>
          <span class="news-item-title-en">Transfer Centre LIVE! English window open as JJ Gabriel speaks on Real move</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.nytimes.com/2027/01/01/weather/southern-california-storms.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="The region has already been inundated with heavy rains and mudslides this week. Forecasters expect the worst of the storm to last until the afternoon." data-title="Forecasters Warn of Floods and Tornadoes as Storm Batters Southern California" data-date="01-01 23:46" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">01-01 23:46</span>
          <span class="news-item-title">随着风暴袭击南加州，气象预报员警告称将有洪水和龙卷风</span>
          <span class="news-item-title-en">Forecasters Warn of Floods and Tornadoes as Storm Batters Southern California</span>
          <span class="news-value-point">💡 The region has already been inundated with heavy rains and mudslides thi…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2027/01-01/10758789.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="为贯彻落实《中华人民共和国军人地位和权益保障法》有关要求，从今天(1月1日)开始，正式启用军人家属证。" data-title="军属电子凭证让优待服务和实惠触手可及" data-date="01-01 23:39" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-01 23:39</span>
          <span class="news-item-title">军属电子凭证让优待服务和实惠触手可及</span>
          <span class="news-value-point">💡 为贯彻落实《中华人民共和国军人地位和权益保障法》有关要求，从今天(1月1日)开始，正式启用军人家属证</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/desktops/pc-building/modder-builds-real-life-kfc-console-gaming-pc-inside-a-7-5l-air-fryer-rtx-5050-blower-mod-keeps-fried-chicken-at-44-6c-during-30-minutes-of-cyberpunk-2077" target="_blank" rel="noopener" data-cat="zonghe" data-summary="我们最喜爱的疯狂改装玩家之一将一台空气炸锅改装成了类似肯德基游戏机的游戏电脑。由于酷冷至尊肯德基游戏机悄然停产，TrashBench感到沮丧，于是拿来一款时下流行的迷你烤箱，将“所有东西”都拆了下来。" data-title="Modder builds real-life KFC Console gaming PC inside a 7.5L air fryer" data-date="01-01 23:24" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">01-01 23:24</span>
          <span class="news-item-title">一位模组制作者在7.5升空气炸锅内打造了一台真实的肯德基游戏主机</span>
          <span class="news-item-title-en">Modder builds real-life KFC Console gaming PC inside a 7.5L air fryer</span>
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
        <a class="news-item" href="https://www.ithome.com/1/050/835.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 1 月 1 日消息，2027 年第一天，一大批汽车厂商 / 品牌已经公布了 2026 全年汽车销量 / 交付数据，IT之家为大家汇总榜单如下（截至发稿，官方未公布全年数据的不计入统计）：从目前数据来看，比亚迪再次夺冠，成为 2026 年全年国产车企销量冠军，2026 年全球总销量达 460 万辆，海外保持高速增长。零跑汽车成为 2026 年国产造车新势力销冠，2026 年全球交付突破 100 万辆，同比增长超 68%。此外，上汽乘用车、极氪、极狐汽车在 2026 年都有亮眼的销量同比增长数据。IT之家附各品牌官方披露的文字版信息如下：比亚迪：2026 年全年销售 4,605,774 辆同比增长 0.073%，其中乘用车销售 4,531,885 辆，乘用车及皮卡海外销售 1,852," data-title="2026 年汽车销量 / 交付榜出炉：比亚迪 460 万辆再夺冠，零跑狂飙增长 68% 新势力一哥" data-date="01-01 22:28" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">01-01 22:28</span>
          <span class="news-item-title">2026 年汽车销量 / 交付榜出炉：比亚迪 460 万辆再夺冠，零跑狂飙增长 68% 新势力一哥</span>
          <span class="news-value-point">💡 IT之家 1 月 1 日消息，2027 年第一天，一大批汽车厂商 / 品牌已经公布了 2026 全年汽车销量 / 交付数据，IT之家为大家汇总榜…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/software/windows/librecodec-adds-free-native-windows-support-for-hevc-and-av1-along-with-hundreds-of-video-image-and-audio-formats-software-can-also-act-as-a-drop-in-replacement-for-community-codec-packs" target="_blank" rel="noopener" data-cat="zonghe" data-summary="LibreCodec 为 HEVC/HEIC 以及数百种视频、图像和音频格式增加了原生 Windows 支持——该软件还可以作为社区编解码器包的即插即用替代品" data-title="LibreCodec adds free native Windows support for HEVC and AV1 along with hundreds of video, image, and audio formats" data-date="01-01 22:20" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">01-01 22:20</span>
          <span class="news-item-title">LibreCodec 为 HEVC 和 AV1 添加了免费的 Windows 原生支持，以及数百种视频、图像和音频格式</span>
          <span class="news-item-title-en">LibreCodec adds free native Windows support for HEVC and AV1 along with hundreds of video, image, and audio formats</span>
          <span class="news-value-point">💡 LibreCodec 为 HEVC/HEIC 以及数百种视频、图像和音频格式增加了原生 Windows 支持——该软件还可以作为社区编解码器包的…</span>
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
        <a class="news-item" href="https://www.theverge.com/policy/1063572/public-domain-2027-dracula-frankenstein" target="_blank" rel="noopener" data-cat="zonghe" data-summary="新的一年标志着一个新的开始——不仅对您和我来说是如此，对于即将进入公共领域的众多受版权保护的作品来说也是如此。今年，除了1926年的录音制品外，还有几部1931年的著名电影、书籍、歌曲和艺术品将进入公有领域。" data-title="Bela Lugosi’s Dracula and Boris Karloff’s Frankenstein are now in the public domain" data-date="01-01 22:00" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">01-01 22:00</span>
          <span class="news-item-title">贝拉·卢戈西（Bela Lugosi）的《吸血鬼德古拉》和鲍里斯·卡洛夫（Boris Karloff）的《科学怪人》现已进入公有领域</span>
          <span class="news-item-title-en">Bela Lugosi’s Dracula and Boris Karloff’s Frankenstein are now in the public domain</span>
          <span class="news-value-point">💡 新的一年标志着一个新的开始——不仅对您和我来说是如此，对于即将进入公共领域的众多受版权保护的作品来说也是如此</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2027/01-01/10758777.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新社广州1月1日电 (记者 蔡敏婕)2027年1月1日，广州各民政局婚姻登记处迎来领证高峰。截至当天19时，广州共办理结婚登记2662对，刷新广州历年单日结婚登记量纪录。" data-title="广州元旦结婚登记量创历年单日新高" data-date="01-01 21:56" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-01 21:56</span>
          <span class="news-item-title">广州元旦结婚登记量创历年单日新高</span>
          <span class="news-value-point">💡 中新社广州1月1日电 (记者 蔡敏婕)2027年1月1日，广州各民政局婚姻登记处迎来领证高峰</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/cyber-security/malicious-1-pixel-image-on-checkout-page-triggers-credit-card-skimmer-disguised-javascript-steals-details-while-allowing-the-purchase-to-go-through" target="_blank" rel="noopener" data-cat="zonghe" data-summary="这些并不是窃取个人数据的新方法，但它们仍然很隐蔽且有效。" data-title="Invisible 1-pixel image triggers credit card skimmer hidden inside a fake CSS font" data-date="01-01 21:50" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">01-01 21:50</span>
          <span class="news-item-title">隐藏在伪造CSS字体内的信用卡信息窃取器会被1像素的隐形图像触发</span>
          <span class="news-item-title-en">Invisible 1-pixel image triggers credit card skimmer hidden inside a fake CSS font</span>
          <span class="news-value-point">💡 这些并不是窃取个人数据的新方法，但它们仍然很隐蔽且有效</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2027/01/01/us/california-altadena-storm-tornado-trailer.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="The tornado, part of the powerful storm system that is drenching Southern California, lifted the trailer and left it in a broken heap 60 feet away." data-title="During California Storm, Altadena Tornado Flips a Trailer With Its Owner Still Inside" data-date="01-01 21:48" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">01-01 21:48</span>
          <span class="news-item-title">During California Storm, Altadena Tornado Flips a Trailer With Its Owner Still Inside</span>
          <span class="news-value-point">💡 The tornado, part of the powerful storm system that is drenching Souther…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/ssds/client-ssds-set-to-get-cheaper-in-early-2027-nand-flash-market-heads-for-oversupply-as-pc-demand-weakens" target="_blank" rel="noopener" data-cat="zonghe" data-summary="TrendForce 认为，由于 PC 制造商的需求有限以及 NAND 闪存制造商的降价，客户端 SSD 在未来几个月内可能会变得更加便宜。" data-title="Consumer SSDs set to get cheaper in early 2027 as NAND flash faces oversupply" data-date="01-01 21:40" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">01-01 21:40</span>
          <span class="news-item-title">由于NAND闪存面临供应过剩，消费级SSD预计将在2027年初降价</span>
          <span class="news-item-title-en">Consumer SSDs set to get cheaper in early 2027 as NAND flash faces oversupply</span>
          <span class="news-value-point">💡 TrendForce 认为，由于 PC 制造商的需求有限以及 NAND 闪存制造商的降价，客户端 SSD 在未来几个月内可能会变得更加便宜</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2027-01-01 23:57（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
