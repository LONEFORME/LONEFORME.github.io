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
      <span>2026-12-16 20:56 抓取更新</span>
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
  <div class="ov-item"><span class="ov-num">7</span><span class="ov-label">独立信源</span></div>
  <div class="ov-item"><span class="ov-num">4</span><span class="ov-label">覆盖频道</span></div>
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×20 · 天空体育×16</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.chinanews.com.cn/gn/2026/12-16/10749918.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社美国迈阿密12月15日电 题：中美元首交往的相册，又添一张新照片" data-title="（近观中国）中美元首交往的相册，又添一张新照片" data-date="12-16 20:03" data-source="中国新闻网">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
        <span class="hero-featured-date">🕒 12-16 20:03</span>
      </div>
      <h2 class="hero-featured-title">（近观中国）中美元首交往的相册，又添一张新照片</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.tomshardware.com/tech-industry/policy/jensen-huang-admits-to-more-affairs-with-foreign-women-during-intelligence-committee-hearing-embattled-ceo-will-struggle-to-survive-as-nvidia-chief-in-the-long-run-us-ambassador-says" target="_blank" rel="noopener" data-cat="keji" data-summary="These relationships highlighted the risks that Jensen Huang put on his security clearances." data-title="Jensen Huang admits to more affairs with foreign during Intelligence Committee hearing" data-date="12-16 20:47" data-source="Tom's Hardware">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
      </div>
      <p class="hero-sub-title">Jensen Huang admits to more affairs with foreign during Intelligence Committee hearing</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/football/news/12040/13624403/newcastle-united-have-revealed-plans-to-explore-building-a-new-world-class-stadium-to-replace-st-james-park" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Newcastle have announced plans to build a new stadium to replace St James&#39; Park." data-title="Newcastle to explore development of new &#39;world" data-date="12-16 20:00" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">Newcastle to explore development of new 'world</p>
    </a>
    <a class="hero-sub-card" href="https://www.chinanews.com.cn/sh/2026/12-16/10749972.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新社四川乐山12月16日电 (袁牟知博)12月16日11时许，四川航空3U6237航班从浙江杭州飞抵四川乐山机场，乐山机场正式通航。对希望游览峨眉山—乐山大佛这一世界文化与自然双重遗产的旅客而言，多了一条直接的空中通道。" data-title="四川乐山机场通航 游客可直抵世界文化与自然双重遗产地" data-date="12-16 20:50" data-source="中国新闻网">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
      </div>
      <p class="hero-sub-title">四川乐山机场通航 游客可直抵世界文化与自然双重遗产地</p>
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
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-16/10749918.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社美国迈阿密12月15日电 题：中美元首交往的相册，又添一张新照片" data-title="（近观中国）中美元首交往的相册，又添一张新照片" data-date="12-16 20:03" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-16 20:03</span>
          <span class="news-item-title">（近观中国）中美元首交往的相册，又添一张新照片</span>
          <span class="news-value-point">💡 中新社美国迈阿密12月15日电 题：中美元首交往的相册，又添一张新照片</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-16/10749951.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网海南文昌12月16日电 (记者 王晓斌)海南文昌是全国唯一兼具“低纬度+滨海发射”双重优势的航天之城，也是中国首个商业航天发射场所在地。记者16日跟随“寻美中国海南行”考察交流活动走进当地发现，文昌航天发射带来的红利早已溢出了发射塔架，在当地形成了两个代表性延伸业态：一是“屋里超算”，一是“露台观看”。" data-title="文昌航天发射的两个延伸业态：屋里超算、露台观看" data-date="12-16 19:46" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-16 19:46</span>
          <span class="news-item-title">文昌航天发射的两个延伸业态：屋里超算、露台观看</span>
          <span class="news-value-point">💡 中新网海南文昌12月16日电 (记者 王晓斌)海南文昌是全国唯一兼具“低纬度+滨海发射”双重优势的航天之城，也是中国首个商业航天发射场所在地</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-16/10749945.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网宜昌12月16日电 (郭晓莹 俞星亮)据长江三峡通航管理局消息，葛洲坝一号船闸于16日启动危险品船舶过闸试运行。" data-title="葛洲坝一号船闸启动危险品船舶过闸试运行" data-date="12-16 19:43" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-16 19:43</span>
          <span class="news-item-title">葛洲坝一号船闸启动危险品船舶过闸试运行</span>
          <span class="news-value-point">💡 中新网宜昌12月16日电 (郭晓莹 俞星亮)据长江三峡通航管理局消息，葛洲坝一号船闸于16日启动危险品船舶过闸试运行</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-16/10749937.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="九十年前" data-title="社科青年重走长征路 | 跨越时空的会师" data-date="12-16 19:41" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-16 19:41</span>
          <span class="news-item-title">社科青年重走长征路 | 跨越时空的会师</span>
          <span class="news-value-point">💡 九十年前</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-16/10749917.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月16日电 (记者 张杨彬 黄欣欣)国务院台办例行新闻发布会16日在北京举行，发言人陈斌华就同一天在台举办的“2026上海台北城市论坛”(以下称“双城论坛”)、台陆委会扬言处罚参加中国文联十二大与中国作协十一大的台湾文艺界人士等热点回答记者提问。" data-title="国台办发布会聚焦“双城论坛”、台艺文人士大陆参会受威胁等热点" data-date="12-16 19:39" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-16 19:39</span>
          <span class="news-item-title">国台办发布会聚焦“双城论坛”、台艺文人士大陆参会受威胁等热点</span>
          <span class="news-value-point">💡 中新社北京12月16日电 (记者 张杨彬 黄欣欣)国务院台办例行新闻发布会16日在北京举行，发言人陈斌华就同一天在台举办的“2026上海台北城市…</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cr4gn1ye1y85o/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="shizheng" data-summary="美中元首在G20峰会期间展现友好姿态，但并未实现重大突破。分析指出，双方结构性分歧难解，关系前景仍充满不确定性。" data-title="G20峰会后美中关系走向何方？学者：不要抱有过多幻想" data-date="12-16 19:36" data-source="BBC">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-16 19:36</span>
          <span class="news-item-title">G20峰会后美中关系走向何方？学者：不要抱有过多幻想</span>
          <span class="news-value-point">💡 美中元首在G20峰会期间展现友好姿态，但并未实现重大突破</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-16/10749910.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="当地时间12月15日晚，国家主席习近平在迈阿密同美国总统特朗普举行会晤。" data-title="时政微纪录丨2026年中美元首四次会晤的精彩瞬间" data-date="12-16 19:29" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-16 19:29</span>
          <span class="news-item-title">时政微纪录丨2026年中美元首四次会晤的精彩瞬间</span>
          <span class="news-value-point">💡 当地时间12月15日晚，国家主席习近平在迈阿密同美国总统特朗普举行会晤</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/16/world/europe/europe-g20-sidelines-trump.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="The summit in Florida showcased President Trump’s ties with strongmen and the fading role of multilateralism." data-title="On Trump’s G20 Stage, Europe Remained in the Wings" data-date="12-16 18:11" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-16 18:11</span>
          <span class="news-item-title">On Trump’s G20 Stage, Europe Remained in the Wings</span>
          <span class="news-value-point">💡 The summit in Florida showcased President Trump’s ties with strongmen an…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-16/10749856.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社首尔12月16日电 (记者 金旭)韩国国家数据处16日发布相关数据显示，韩国11月就业人数为2913.9万人，同比增加9.4万人，就业人数同比增幅收窄至9万人区间，创下5个月来最低水平。" data-title="韩国11月就业人数增幅创5个月来新低" data-date="12-16 18:05" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-16 18:05</span>
          <span class="news-item-title">韩国11月就业人数增幅创5个月来新低</span>
          <span class="news-value-point">💡 中新社首尔12月16日电 (记者 金旭)韩国国家数据处16日发布相关数据显示，韩国11月就业人数为2913.9万人，同比增加9.4万人，就业人数…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-16/10749732.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="12月14日至15日，国家主席习近平在美国迈阿密出席二十国集团(G20)领导人第二十一次峰会并发表重要讲话。" data-title="全球洞察│美学者：期待美中携手合作，带动各方渡难关谋发展" data-date="12-16 17:09" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-16 17:09</span>
          <span class="news-item-title">全球洞察│美学者：期待美中携手合作，带动各方渡难关谋发展</span>
          <span class="news-value-point">💡 12月14日至15日，国家主席习近平在美国迈阿密出席二十国集团(G20)领导人第二十一次峰会并发表重要讲话</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-16/10749775.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月16日电 新德里消息：印度媒体16日报道称，印度东部西孟加拉邦煤矿爆炸事故已造成至少18人遇难，约40名矿工仍被困井下。" data-title="印度矿难已致18人遇难  约40人仍被困井下" data-date="12-16 16:30" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-16 16:30</span>
          <span class="news-item-title">印度矿难已致18人遇难  约40人仍被困井下</span>
          <span class="news-value-point">💡 中新社北京12月16日电 新德里消息：印度媒体16日报道称，印度东部西孟加拉邦煤矿爆炸事故已造成至少18人遇难，约40名矿工仍被困井下</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-16/10749761.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月16日电 12月16日，中国外交部发言人毛宁在社交媒体平台上发布国家主席习近平同美国总统特朗普的合照。" data-title="毛宁发布中美元首合照：今年内中美元首第四次会晤 ，“创造了历史”" data-date="12-16 16:08" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-16 16:08</span>
          <span class="news-item-title">毛宁发布中美元首合照：今年内中美元首第四次会晤 ，“创造了历史”</span>
          <span class="news-value-point">💡 中新网12月16日电 12月16日，中国外交部发言人毛宁在社交媒体平台上发布国家主席习近平同美国总统特朗普的合照</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-16/10749665.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社雅加达12月16日电 (李志全 魏之强)天贝(Tempe)是印度尼西亚的“平民美食”，也是印尼人餐桌上的常客。但最近，随着价格上涨，很多人表示吃不起了。" data-title="印尼“平民美食”天贝涨价背后" data-date="12-16 16:00" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-16 16:00</span>
          <span class="news-item-title">印尼“平民美食”天贝涨价背后</span>
          <span class="news-value-point">💡 中新社雅加达12月16日电 (李志全 魏之强)天贝(Tempe)是印度尼西亚的“平民美食”，也是印尼人餐桌上的常客</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-16/10749696.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月16日电 据印度媒体16日报道，印度东部西孟加拉邦13日晚发生的煤矿爆炸事故已造成18人死亡，另有约40名矿工仍被困井下。" data-title="印度东部矿难已造成18人死亡 约40人仍被困" data-date="12-16 15:23" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-16 15:23</span>
          <span class="news-item-title">印度东部矿难已造成18人死亡 约40人仍被困</span>
          <span class="news-value-point">💡 中新网12月16日电 据印度媒体16日报道，印度东部西孟加拉邦13日晚发生的煤矿爆炸事故已造成18人死亡，另有约40名矿工仍被困井下</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/ckz74xyy5202o/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="shizheng" data-summary="美国总统特朗普宣布，古巴政权“即将”倒台。专家接受BBC国际部访问时表示，未来三周对哈瓦那来说将是“一个特别危险的时刻”。" data-title="特朗普警告古巴“可能有事发生”，美国会发动入侵吗？" data-date="12-16 14:00" data-source="BBC">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-16 14:00</span>
          <span class="news-item-title">特朗普警告古巴“可能有事发生”，美国会发动入侵吗？</span>
          <span class="news-value-point">💡 美国总统特朗普宣布，古巴政权“即将”倒台</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/policy/jensen-huang-admits-to-more-affairs-with-foreign-women-during-intelligence-committee-hearing-embattled-ceo-will-struggle-to-survive-as-nvidia-chief-in-the-long-run-us-ambassador-says" target="_blank" rel="noopener" data-cat="keji" data-summary="These relationships highlighted the risks that Jensen Huang put on his security clearances." data-title="Jensen Huang admits to more affairs with foreign during Intelligence Committee hearing" data-date="12-16 20:47" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-16 20:47</span>
          <span class="news-item-title">Jensen Huang admits to more affairs with foreign during Intelligence Committee hearing</span>
          <span class="news-value-point">💡 These relationships highlighted the risks that Jensen Huang put on his s…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/gpus/nvidia-may-not-be-restarting-rtx-3070-ti-production-after-all-new-gpus-reportedly-use-2022-silicon-from-a-stalled-chip-order" target="_blank" rel="noopener" data-cat="keji" data-summary="RTX 3070 Ti factory restart rumors may be false: a reputable Chinese hardware modder says incoming GPUs use silicon from a stalled order." data-title="Nvidia may not be restarting RTX 3070 Ti production after all" data-date="12-16 20:45" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-16 20:45</span>
          <span class="news-item-title">Nvidia may not be restarting RTX 3070 Ti production after all</span>
          <span class="news-value-point">💡 RTX 3070 Ti factory restart rumors may be false: a reputable Chinese har…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/043/131.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 16 日消息，JetBrains 于当地时间 12 月 15 日发布博客，宣布将重新定义传统集成开发环境（IDE），逐步转向以 AI 编程智能体为核心的软件开发模式，并推出全新开发环境 JetBrains Focus。JetBrains 表示，未来 IDE 不再只是集成代码编辑器、编译器和调试器的桌面软件，而是将开发者、AI 智能体和代码智能能力整合在一起，让开发者能够在不同环境中管理和审查智能体的工作。JetBrains 指出，随着 AI 承担越来越多过去由 IDE 完成的开发任务，开发者正在减少直接使用 IDE 的时间，更多时候是向 AI 智能体分配任务，再检查和修改智能体生成的代码。JetBrains 认为，传统 IDE 以代码编辑器为中心的模式正在发生变化，但 I" data-title="JetBrains 宣布转向 AI 智能体开发模式，推出全新开发环境 Focus 及 IDE CLI 计划" data-date="12-16 20:27" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-16 20:27</span>
          <span class="news-item-title">JetBrains 宣布转向 AI 智能体开发模式，推出全新开发环境 Focus 及 IDE CLI 计划</span>
          <span class="news-value-point">💡 IT之家 12 月 16 日消息，JetBrains 于当地时间 12 月 15 日发布博客，宣布将重新定义传统集成开发环境（IDE），逐步转向…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/043/130.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 16 日消息，华为升腾官方今日宣布，清程极智联合升腾发布基于升腾 950DT 的 DeepSeek 超高速推理方案。该方案在一台搭载 8 张升腾 950DT 加速卡的服务器上部署 DeepSeek-V4.1-Flash 大模型，面向单用户单请求提供推理服务。清程极智称，在文本生成场景下输出速度最高可达 1321 Token/s，在面向智能体任务的 AgentX 测试中平均输出速度为 843 Token/s，刷新国内算力运行数千亿参数旗舰大模型的单请求生成速度记录。国内算力优化多聚焦 Prefill 预填充阶段，Decode 解码阶段成为瓶颈。随着 Token 需求增长，使用国内算力提供高性能 Decode 服务成为待解决问题。清程极智介绍，超高速推理场景生成一个 Toke" data-title="单请求 1321 Token/s，清程极智首发华为升腾 950DT + DeepSeek" data-date="12-16 20:22" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-16 20:22</span>
          <span class="news-item-title">单请求 1321 Token/s，清程极智首发华为升腾 950DT + DeepSeek</span>
          <span class="news-value-point">💡 IT之家 12 月 16 日消息，华为升腾官方今日宣布，清程极智联合升腾发布基于升腾 950DT 的 DeepSeek 超高速推理方案</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/tech-engineer-used-an-ai-agent-to-complete-an-entire-associates-degree-without-learning-a-single-thing-riley-walz-even-used-ai-assistance-to-dodge-one-on-one-instructor-meetings-meant-to-combat-cheating" target="_blank" rel="noopener" data-cat="keji" data-summary="Tech provocateur Riley Walz set out to find out how little work he could actually do in the pursuit of an online associate&#39;s degree and discovered that an AI agent could do virtually all of his assignments — including navigating him through one-on-one meetings with instructors meant to catch cheating." data-title="Tech engineer used an AI agent to complete an entire associate&#39;s degree &#39;without learning a single thing&#39;" data-date="12-16 20:20" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-16 20:20</span>
          <span class="news-item-title">Tech engineer used an AI agent to complete an entire associate's degree 'without learning a single thing'</span>
          <span class="news-value-point">💡 Tech provocateur Riley Walz set out to find out how little work he could…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-16/10749948.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="中新网北京12月16日电 (记者 刘文文)近日，北京科技大学召开具身智能研究院成立大会。当日，学校师生代表以及行业各界来宾等百余人参加活动，来自启元新创、宇树科技、北京人形机器人创新中心等45家企业代表参会。" data-title="北京科技大学成立具身智能研究院" data-date="12-16 19:45" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-16 19:45</span>
          <span class="news-item-title">北京科技大学成立具身智能研究院</span>
          <span class="news-value-point">💡 中新网北京12月16日电 (记者 刘文文)近日，北京科技大学召开具身智能研究院成立大会</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-16/10749935.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="中新网北京12月16日电 (记者 徐雪莹)和五子棋机器人对垒、用人工智能(AI)生成音乐、借助虚拟现实(VR)探索太空……12月初，来自新疆和北京的数百名青少年走进中国宋庆龄青少年科技文化交流中心，共同体验科技的魅力。" data-title="凝聚力量 启航未来" data-date="12-16 19:38" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-16 19:38</span>
          <span class="news-item-title">凝聚力量 启航未来</span>
          <span class="news-value-point">💡 中新网北京12月16日电 (记者 徐雪莹)和五子棋机器人对垒、用人工智能(AI)生成音乐、借助虚拟现实(VR)探索太空……12月初，来自新疆和北…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/desktops/gaming-pcs/unbelievable-asus-gaming-pc-deal-ships-9950x3d-with-64gb-of-ddr5-for-usd2-799-get-usd300-off-9070xt-rig-with-2tb-ssd" target="_blank" rel="noopener" data-cat="keji" data-summary="You can currently save $300 on this powerful AMD-based Asus Republic of Gamers desktop gaming PC at B&amp;H Photo. Packed inside are the 9950X3D and RX 9070 XT, alongside 64GB of DDR5 RAM." data-title="Unbelievable Asus gaming PC deal ships 9950X3D with 64GB of DDR5 for $2,799" data-date="12-16 19:30" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-16 19:30</span>
          <span class="news-item-title">Unbelievable Asus gaming PC deal ships 9950X3D with 64GB of DDR5 for $2,799</span>
          <span class="news-value-point">💡 You can currently save $300 on this powerful AMD-based Asus Republic of …</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/ssds/micron-5x00-ssds-throttle-to-1-mb-s-after-65-535-hours-due-to-a-16-bit-counter-bug-continuous-debug-logging-clogs-controller-resources" target="_blank" rel="noopener" data-cat="keji" data-summary="Several Micron 5X00 family SSDs are heading towards serious performance degradation if users don&#39;t upgrade the firmware, says Dell." data-title="Micron 5X00 SSDs throttle to 1 MB/s after 65,535 hours due to a 16" data-date="12-16 19:05" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-16 19:05</span>
          <span class="news-item-title">Micron 5X00 SSDs throttle to 1 MB/s after 65,535 hours due to a 16</span>
          <span class="news-value-point">💡 Several Micron 5X00 family SSDs are heading towards serious performance …</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/16/technology/hackers-ai-cyberattack-ransom.html" target="_blank" rel="noopener" data-cat="keji" data-summary="They are using artificial intelligence to find easy targets, extract compromising information, and shake down patients and consumers." data-title="How Hackers Are Stealing Your Deepest Secrets" data-date="12-16 18:02" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-16 18:02</span>
          <span class="news-item-title">How Hackers Are Stealing Your Deepest Secrets</span>
          <span class="news-value-point">💡 They are using artificial intelligence to find easy targets, extract com…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/042/681.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 16 日消息，科技媒体 The Information 今天（12 月 16 日）发布博文，报道称上周在美国国会众议院情报委员会的闭门听证会（10 天内第三场）上，英伟达首席执行官黄仁勋承认与多名外国女性有染。IT之家此前报道，他于 11 月 8 日向员工致信，承认曾对结婚 40 多年的妻子不忠。在黄仁勋被免职前一天，有媒体报道称，其与英伟达医疗保健业务副总裁、直接下属金伯利 · 鲍威尔存在婚外情。其辞职后，又有报道称其与另一名未具名员工存在亲密关系。报道称在本次闭门听证会上，黄仁勋作证承认与外国女性发生性关系的人数，多于此前公开承认的范围。根据 CNBC 报道，其中一名是斯洛文尼亚籍女性，此前并未被报道。消息称在本次闭门听证会上，黄仁勋没有说出相关女性的身份，也没有提供" data-title="10 天内第三场：英伟达黄仁勋承认更多婚外情对象，涉及多名外国女性" data-date="12-16 13:35" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-16 13:35</span>
          <span class="news-item-title">10 天内第三场：英伟达黄仁勋承认更多婚外情对象，涉及多名外国女性</span>
          <span class="news-value-point">💡 IT之家 12 月 16 日消息，科技媒体 The Information 今天（12 月 16 日）发布博文，报道称上周在美国国会众议院情报委…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/042/676.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 16 日消息，在今天的 2026 火山引擎原动力大会上，字节跳动火山引擎正式推出 Seedance 2.6 模型。根据介绍，新版本在多模态任务、基础稳定性、专业视频质量、创意发挥四大方向都迎来了升级：强化参考、编辑、延长任务能力，改善运动稳定性、指令遵循、内容一致性，提升剪辑、调度、特效成片效果。火山引擎总裁谭待介绍，Seedance 2.6 将提供旗舰版和 Flash 版两个版本，API 将于近期上线。该模型是目前能力覆盖最全面、表现最均衡的新一代 SOTA 视频生成模型。目前，Seedance 已落地广告、制造、影视，用户破 4000 万，同步合作 Adobe、Canva 等，还牵手吕克 · 贝松、李连杰等参与 IP 创作。火山引擎最后透露，Seedance 3.0" data-title="AI“再现”李连杰武打场面：字节跳动发布 Seedance 2.6，号称能力覆盖最全面、表现最均衡新一代 SOTA 视频生成模型" data-date="12-16 13:15" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-16 13:15</span>
          <span class="news-item-title">AI“再现”李连杰武打场面：字节跳动发布 Seedance 2.6，号称能力覆盖最全面、表现最均衡新一代 SOTA 视频生成模型</span>
          <span class="news-value-point">💡 IT之家 12 月 16 日消息，在今天的 2026 火山引擎原动力大会上，字节跳动火山引擎正式推出 Seedance 2.6 模型</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cm930zv221dyo/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="keji" data-summary="Anthropic共同创办人克拉克表示，人工智能界多名领军人物长期预言的所谓“奇点”，如今已开始出现。" data-title="Anthropic：人类无法再跟上AI发展的时代已经来临" data-date="12-16 12:48" data-source="BBC">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-16 12:48</span>
          <span class="news-item-title">Anthropic：人类无法再跟上AI发展的时代已经来临</span>
          <span class="news-value-point">💡 Anthropic共同创办人克拉克表示，人工智能界多名领军人物长期预言的所谓“奇点”，如今已开始出现</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/15/us/politics/trump-xi-china-detente-artificial-intelligence.html" target="_blank" rel="noopener" data-cat="keji" data-summary="For President Trump, the goal of his four meetings with Xi Jinping was to make China a partner. But export controls on chips and differences on A.I. are fueling anxieties." data-title="The Nvidia Scandal and A.I. Are Disrupting Trump’s Détente With China" data-date="12-16 11:09" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-16 11:09</span>
          <span class="news-item-title">The Nvidia Scandal and A.I. Are Disrupting Trump’s Détente With China</span>
          <span class="news-value-point">💡 For President Trump, the goal of his four meetings with Xi Jinping was t…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/042/608.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 16 日消息，据《科创板日报》，在今天（16 日）上午的 OPPO INNO DAY 未来科技大会上，OPPO 首席产品官刘作虎宣布智能影像产品线正式成立，旗下首款云台相机即将亮相。本月起，刘作虎就曾密集预热一款“新相机”：双摄、1 英寸、超大光圈、17 档动态范围样样都有。他强调：“对这台相机来说，参数是最不重要的。”早在今年 6 月，博主 @数码闲聊站 便爆料称 OPPO 和 vivo 的手持 Pocket 云台相机将采用 200Mp 1/1.12&quot; 超级大底主摄，有望与哈苏 / 蔡司联名，内置“旗舰级”芯片，支持生态互联，无缝存图修图发图。据悉，OPPO 此前已成立 AI 新硬件实验室，并推出全天候主动式 AI 硬件 ——AI 心力球。据IT之家了解，这是一款可穿戴" data-title="OPPO 成立智能影像产品线，旗下首款云台相机即将亮相" data-date="12-16 10:33" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-16 10:33</span>
          <span class="news-item-title">OPPO 成立智能影像产品线，旗下首款云台相机即将亮相</span>
          <span class="news-value-point">💡 IT之家 12 月 16 日消息，据《科创板日报》，在今天（16 日）上午的 OPPO INNO DAY 未来科技大会上，OPPO 首席产品官刘…</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13624403/newcastle-united-have-revealed-plans-to-explore-building-a-new-world-class-stadium-to-replace-st-james-park" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Newcastle have announced plans to build a new stadium to replace St James&#39; Park." data-title="Newcastle to explore development of new &#39;world" data-date="12-16 20:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-16 20:00</span>
          <span class="news-item-title">Newcastle to explore development of new 'world</span>
          <span class="news-value-point">💡 Newcastle have announced plans to build a new stadium to replace St Jame…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13624403/newcastle-united-have-revealed-plans-to-explore-building-a-new-world-class-stadium-to-replace-st-james-park" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Newcastle have announced plans to build a new stadium to replace St James&#39; Park." data-title="Newcastle to explore development of new &#39;world" data-date="12-16 20:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-16 20:00</span>
          <span class="news-item-title">Newcastle to explore development of new 'world</span>
          <span class="news-value-point">💡 Newcastle have announced plans to build a new stadium to replace St Jame…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025496/newcastle-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Newcastle latest: Have your say as reasons behind new stadium revealed" data-title="Newcastle latest: Have your say as reasons behind new stadium revealed" data-date="12-16 20:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-16 20:00</span>
          <span class="news-item-title">Newcastle latest: Have your say as reasons behind new stadium revealed</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13624377/arsenals-jurrien-timber-signs-new-contract-as-defender-commits-to-deal-until-2031-with-gunners" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Jurrien Timber has committed to a new Arsenal contract until 2031." data-title="&#39;We&#39;re not at our top yet&#39; - Timber signs new Arsenal contract" data-date="12-16 18:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-16 18:00</span>
          <span class="news-item-title">'We're not at our top yet' - Timber signs new Arsenal contract</span>
          <span class="news-value-point">💡 Jurrien Timber has committed to a new Arsenal contract until 2031.</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13624377/arsenals-jurrien-timber-signs-new-contract-as-defender-commits-to-deal-until-2031-with-gunners" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Jurrien Timber has committed to a new Arsenal contract until 2031." data-title="&#39;We&#39;re not at our top yet&#39; - Timber signs new Arsenal contract" data-date="12-16 18:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-16 18:00</span>
          <span class="news-item-title">'We're not at our top yet' - Timber signs new Arsenal contract</span>
          <span class="news-value-point">💡 Jurrien Timber has committed to a new Arsenal contract until 2031.</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/042/682.htm" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="IT之家 12 月 16 日消息，比亚迪已就方程豹钛 7（英国市场名称为 Ti 7）的外观设计纠纷向英国高等法院提起诉讼，依法应对海外设计权争议。案件目前已提交至该院专利法院，比亚迪请求宣告捷豹路虎卫士（Defender）SUV 的相关外观设计权无效。比亚迪英国方面表示，钛 7 车型由公司自主、独立设计，公司否认该车型侵犯捷豹路虎的知识产权，并将通过一切可用的法律途径维护自身立场。此前，荷兰海牙地区法院于 11 月 20 日发布临时禁令，限制涉案比亚迪企业在欧盟境内生产和销售 Ti 7。比亚迪表示将提起上诉。据IT之家此前报道，当地时间 11 月 11 日，荷兰海牙法院正式驳回捷豹路虎提出的证据保全申请，不同意其对比亚迪相关办公资料开展突击搜查、调取内部研发文件的诉求。捷豹路虎曾以外观争议为" data-title="比亚迪在英国起诉捷豹路虎，请求宣告卫士相关外观设计权无效" data-date="12-16 13:45" data-source="IT之家">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-16 13:45</span>
          <span class="news-item-title">比亚迪在英国起诉捷豹路虎，请求宣告卫士相关外观设计权无效</span>
          <span class="news-value-point">💡 IT之家 12 月 16 日消息，比亚迪已就方程豹钛 7（英国市场名称为 Ti 7）的外观设计纠纷向英国高等法院提起诉讼，依法应对海外设计权争议</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13375102/sunderland-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Sunderland latest: Le Bris missing Le Fee and Xhaka for quarter" data-title="Sunderland latest: Le Bris missing Le Fee and Xhaka for quarter" data-date="12-16 06:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-16 06:00</span>
          <span class="news-item-title">桑德兰最新消息：勒·布里斯将缺席四分之一决赛，勒·费和扎卡也将缺席</span>
          <span class="news-item-title-en">Sunderland latest: Le Bris missing Le Fee and Xhaka for quarter</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/manchester-city-vs-bradford-city/report/579051" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼城以 5-0 大胜 10 人应战的布拉德福德城，轻松晋级卡拉宝杯半决赛。" data-title="Man City hammer 10-man Bradford to reach Carabao Cup semis" data-date="12-16 05:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-16 05:30</span>
          <span class="news-item-title">曼城大胜10人布拉德福德，晋级卡拉宝杯半决赛</span>
          <span class="news-item-title-en">Man City hammer 10-man Bradford to reach Carabao Cup semis</span>
          <span class="news-value-point">💡 曼城以 5-0 大胜 10 人应战的布拉德福德城，轻松晋级卡拉宝杯半决赛</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13624231/jarell-quansah-chelsea-and-man-utd-monitor-bayer-leverkusen-centreback" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="切尔西和曼联是有意将贾雷尔·夸萨带回英超的几家俱乐部之一。" data-title="Chelsea and Man Utd monitor Quansah" data-date="12-16 05:16" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-16 05:16</span>
          <span class="news-item-title">切尔西和曼联关注夸萨</span>
          <span class="news-item-title-en">Chelsea and Man Utd monitor Quansah</span>
          <span class="news-value-point">💡 切尔西和曼联是有意将贾雷尔·夸萨带回英超的几家俱乐部之一</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13025497/chelsea-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Chelsea latest: Blues unlikely to sign midfielder in January" data-title="Chelsea latest: Blues unlikely to sign midfielder in January" data-date="12-16 05:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-16 05:00</span>
          <span class="news-item-title">切尔西最新消息：蓝军不太可能在 1 月签下中场球员</span>
          <span class="news-item-title-en">Chelsea latest: Blues unlikely to sign midfielder in January</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025497/chelsea-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Chelsea latest: Blues unlikely to sign midfielder in January" data-title="Chelsea latest: Blues unlikely to sign midfielder in January" data-date="12-16 05:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-16 05:00</span>
          <span class="news-item-title">切尔西最新消息：蓝军不太可能在 1 月签下中场球员</span>
          <span class="news-item-title-en">Chelsea latest: Blues unlikely to sign midfielder in January</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/12507208/football-latest-news-gossip" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Football latest: Toney breaks Ronaldo&#39;s SPL season" data-title="Football latest: Toney breaks Ronaldo&#39;s SPL season" data-date="12-16 04:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-16 04:00</span>
          <span class="news-item-title">足球最新消息：托尼打破C罗的英超赛季纪录</span>
          <span class="news-item-title-en">Football latest: Toney breaks Ronaldo's SPL season</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/manchester-city-vs-bradford-city/live/579051" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Lewis fires in Man City second vs 10" data-title="Lewis fires in Man City second vs 10" data-date="12-16 02:32" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-16 02:32</span>
          <span class="news-item-title">曼城对阵10人利物浦，刘易斯破门</span>
          <span class="news-item-title-en">Lewis fires in Man City second vs 10</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13208899/wsl-news-transfers-rumours-gossip-and-womens-football-latest" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Carpenter ready for Chelsea&#39;s ‘must-win’ match in Champions League" data-title="Carpenter ready for Chelsea&#39;s ‘must-win’ match in Champions League" data-date="12-16 02:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-16 02:00</span>
          <span class="news-item-title">卡彭特已准备好迎接切尔西在欧冠的“必胜”之战</span>
          <span class="news-item-title-en">Carpenter ready for Chelsea's ‘must-win’ match in Champions League</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025491/aston-villa-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Aston Villa latest: Emery&#39;s new deal discussed - Transfer Talk Podcast" data-title="Aston Villa latest: Emery&#39;s new deal discussed - Transfer Talk Podcast" data-date="12-16 01:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-16 01:30</span>
          <span class="news-item-title">阿斯顿维拉最新消息：讨论埃梅里新合同——转会谈话播客</span>
          <span class="news-item-title-en">Aston Villa latest: Emery's new deal discussed - Transfer Talk Podcast</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-16/10749972.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新社四川乐山12月16日电 (袁牟知博)12月16日11时许，四川航空3U6237航班从浙江杭州飞抵四川乐山机场，乐山机场正式通航。对希望游览峨眉山—乐山大佛这一世界文化与自然双重遗产的旅客而言，多了一条直接的空中通道。" data-title="四川乐山机场通航 游客可直抵世界文化与自然双重遗产地" data-date="12-16 20:50" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-16 20:50</span>
          <span class="news-item-title">四川乐山机场通航 游客可直抵世界文化与自然双重遗产地</span>
          <span class="news-value-point">💡 中新社四川乐山12月16日电 (袁牟知博)12月16日11时许，四川航空3U6237航班从浙江杭州飞抵四川乐山机场，乐山机场正式通航</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/entertainment/1057352/avengers-doomsday-post-credits-scene-infinity-vision" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Post-credits scenes and stingers are an integral part of the Marvel cinematic experience, but that&#39;s about to change with Avengers: Doomsday. Citing confirmation from a Disney representative, IGN reports that Avengers: Doomsday&#39;s post-credits scene will only be shown in Infinity Vision screenings of the film - a format limited to around 5,500 scree" data-title="Avengers: Doomsday’s post-credits scene is exclusive to ‘Infinity Vision’" data-date="12-16 20:50" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-16 20:50</span>
          <span class="news-item-title">Avengers: Doomsday’s post-credits scene is exclusive to ‘Infinity Vision’</span>
          <span class="news-value-point">💡 Post-credits scenes and stingers are an integral part of the Marvel cine…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/043/136.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 16 日消息，一款名为 LIT Tiny Retro Camera 的复古迷你相机近日现身 Kickstarter 众筹平台，该产品仅重 80g，提供 800 万像素镜头、翻转屏幕，支持外接 6 种附加镜。据介绍，这款相机采用 800 万像素 CMOS 传感器，外观小巧，可以安装钥匙扣。其具备 1080P 视频拍摄能力，并带有内置闪光灯、microSD 卡槽。同时，该相机配备支持向上翻转 180° 的显示屏，方便用户自拍。内置 500mAh 电池，还可加装一块 1000mAh 的卡扣式外接电池。用户可通过配套应用将照片传输至手机，也支持远程遥控。该机还支持 6 种附加镜，分别为鱼眼镜头、超广角镜头、偏振镜、可将曝光时间延长至原来 32 倍的 ND 减光镜、微距镜及星光镜。" data-title="LIT 复古迷你相机现身众筹：支持 6 种附加镜、800 万像素" data-date="12-16 20:33" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-16 20:33</span>
          <span class="news-item-title">LIT 复古迷你相机现身众筹：支持 6 种附加镜、800 万像素</span>
          <span class="news-value-point">💡 IT之家 12 月 16 日消息，一款名为 LIT Tiny Retro Camera 的复古迷你相机近日现身 Kickstarter 众筹平台…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/golf/news/12040/13624444/rory-mcilroy-to-design-2031-ryder-cup-venue-at-camiral-in-spain-alongside-golf-course-architect-gil-hanse" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Rory McIlroy will work alongside esteemed golf course architect Gil Hanse to design the venue for the 2031 Ryder Cup at Camiral on the Costa Brava in Spain." data-title="McIlroy to design 2031 Ryder Cup course in Spain" data-date="12-16 20:30" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-16 20:30</span>
          <span class="news-item-title">McIlroy to design 2031 Ryder Cup course in Spain</span>
          <span class="news-value-point">💡 Rory McIlroy will work alongside esteemed golf course architect Gil Hans…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/043/132.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 16 日消息，一汽红旗官方今日发文宣布，红旗天工全系在售车型：天工 05（不含青春版）、天工 07、全新一代天工 08 组合辅助驾驶系统终身免费。IT之家查询获悉，红旗司南智驾是红旗品牌开发的智能驾驶辅助系统，支持全景环视、泊车领航辅助、遥控泊车辅助、记忆泊车辅助、循迹倒车辅助等泊车辅助功能；支持高快领航辅助，智能调车速、转弯、绕行障碍物、会车、停车避让行人等行车辅助功能。延伸阅读红旗 G919、红旗天工 07 率先搭载由中国一汽联合卓驭打造的红旗司南组合辅助驾驶 5.0 系统，采用“激光 + 视觉前融合”方案，配备 384 线动态可变焦激光雷达，城区 120° 广角模式缩小视野盲区，高速 30° 长焦模式可在 220 米外精准识别 50 厘米见方障碍物。天工 07 于" data-title="一汽红旗官宣：天工全系在售车型组合辅助驾驶系统终身免费" data-date="12-16 20:27" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-16 20:27</span>
          <span class="news-item-title">一汽红旗官宣：天工全系在售车型组合辅助驾驶系统终身免费</span>
          <span class="news-value-point">💡 IT之家 12 月 16 日消息，一汽红旗官方今日发文宣布，红旗天工全系在售车型：天工 05（不含青春版）、天工 07、全新一代天工 08 组合…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-16/10749969.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网西宁12月16日电(祁增蓓)“我们坚持试点先行、示范引领，构建‘国家级示范+省级示范’两级联动的更新示范体系，以示范探索路径、检验机制、积累经验，带动全省城市更新工作整体提升。”16日，青海省住房和城乡建设厅厅长吴志城说。" data-title="青海构建两级联动示范体系 探索高原城市更新路径" data-date="12-16 20:22" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-16 20:22</span>
          <span class="news-item-title">青海构建两级联动示范体系 探索高原城市更新路径</span>
          <span class="news-value-point">💡 中新网西宁12月16日电(祁增蓓)“我们坚持试点先行、示范引领，构建‘国家级示范+省级示范’两级联动的更新示范体系，以示范探索路径、检验机制、积…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-16/10749967.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网西宁12月16日电 (祁增蓓)16日，记者从青海省“开局起步‘十五五’”主题系列新闻发布会城市更新专场获悉，“十五五”时期，该省将全面铺开城市更新行动，走内涵式城市发展道路，着力建设具有青海高原特色的创新、宜居、美丽、韧性、文明、智慧的现代化人民城市。" data-title="青海“十五五”全面推进城市更新 打造高原宜居韧性城市" data-date="12-16 20:21" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-16 20:21</span>
          <span class="news-item-title">青海“十五五”全面推进城市更新 打造高原宜居韧性城市</span>
          <span class="news-value-point">💡 中新网西宁12月16日电 (祁增蓓)16日，记者从青海省“开局起步‘十五五’”主题系列新闻发布会城市更新专场获悉，“十五五”时期，该省将全面铺开…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-16/10749966.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网天津12月16日电 (孙翼飞)记者16日从天津市蓟州区获悉，目前正值候鸟越冬重要窗口期，作为京津冀重要生态涵养区和东亚—澳大利西亚候鸟迁徙通道上的关键停歇地，该区河湖湿地迎来大批越冬水鸟，绿头鸭、斑嘴鸭、骨顶鸡等鸟类成群栖息，黑鹳、东方白鹳、大鸨等国家一级保护野生动物稳定现身。" data-title="天津蓟州：全链条守护越冬候鸟家园" data-date="12-16 20:18" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-16 20:18</span>
          <span class="news-item-title">天津蓟州：全链条守护越冬候鸟家园</span>
          <span class="news-value-point">💡 中新网天津12月16日电 (孙翼飞)记者16日从天津市蓟州区获悉，目前正值候鸟越冬重要窗口期，作为京津冀重要生态涵养区和东亚—澳大利西亚候鸟迁徙…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-16/10749961.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网南宁12月16日电 (韦璐璐)12月16日，受冷空气影响，广西桂林市资源县隘门界路段银装素裹、雾凇挂满枝头，独特冬日美景吸引约8000名游客前来观赏。面对冰雪路面带来的通行压力，资源县交警周密部署、24小时值守，在重点路段设置警示标志、开启警灯、喊话提醒车辆减速慢行，并手把手帮助游客安装防滑链；巡逻途中还紧急护送一名因路面结冰摔倒骨折的70多岁老人就医。寒冬冰雪中，交警的暖心守护成为当地旅游安全保障的一道风景。" data-title="桂林资源雾凇引客约8000人 柳州受结冰影响多路段交通管制" data-date="12-16 20:14" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-16 20:14</span>
          <span class="news-item-title">桂林资源雾凇引客约8000人 柳州受结冰影响多路段交通管制</span>
          <span class="news-value-point">💡 中新网南宁12月16日电 (韦璐璐)12月16日，受冷空气影响，广西桂林市资源县隘门界路段银装素裹、雾凇挂满枝头，独特冬日美景吸引约8000名游…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/darts/live-blog/12040/13623759/world-darts-championship-kevin-doets-josh-rock-raymond-van-barneveld-luke-humphries-all-in-first-round-action-at-alexandra-palace" target="_blank" rel="noopener" data-cat="zonghe" data-summary="World Darts Championship LIVE! Doets and Rock headline afternoon session" data-title="World Darts Championship LIVE! Doets and Rock headline afternoon session" data-date="12-16 20:10" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-16 20:10</span>
          <span class="news-item-title">World Darts Championship LIVE! Doets and Rock headline afternoon session</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/video-games/retro-gaming/modder-gets-doom-running-on-a-2014-android-touchscreen-light-switch-surprisingly-fun-project-turns-discontinued-wink-relay-into-a-wall-mounted-retro-game-machine-for-classic-shooter" target="_blank" rel="noopener" data-cat="zonghe" data-summary="A developer has ported Doom to a 2014 Android-powered touchscreen light switch, sharing the process on Reddit." data-title="Modder gets Doom running on a 2014 Android touchscreen light switch" data-date="12-16 20:05" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-16 20:05</span>
          <span class="news-item-title">Modder gets Doom running on a 2014 Android touchscreen light switch</span>
          <span class="news-value-point">💡 A developer has ported Doom to a 2014 Android-powered touchscreen light …</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/report/1054844/agentic-shopping-bots-blockers-capitalism" target="_blank" rel="noopener" data-cat="zonghe" data-summary="The spirit of enterprise was alive and well in September 1916 at a new grocery store in Memphis, Tennessee. There, at the opening of the first Piggly Wiggly, a novel way to shop was introduced: Customers walked the aisles, inspected the store&#39;s offerings, and selected and grabbed their own groceries. Until then, grocery shopping as […]" data-title="AI shopping is glitchy, messy, and maybe great for business" data-date="12-16 20:00" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-16 20:00</span>
          <span class="news-item-title">AI shopping is glitchy, messy, and maybe great for business</span>
          <span class="news-value-point">💡 The spirit of enterprise was alive and well in September 1916 at a new g…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/transportation/1057014/congress-ban-chinese-cars-ev-protectionism-privacy" target="_blank" rel="noopener" data-cat="zonghe" data-summary="This month, the House of Representatives unanimously passed the Connected Vehicle Security Act of 2026, a bipartisan bill backed by General Motors, Ford, and Stellantis (Detroit&#39;s so-called &quot;Big Three&quot; automakers) that bans the import and sale of Chinese cars in the US through at least 2042. While the bill faces friction in the Senate - […]" data-title="Detroit can’t hide from Chinese cars forever" data-date="12-16 20:00" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-16 20:00</span>
          <span class="news-item-title">Detroit can’t hide from Chinese cars forever</span>
          <span class="news-value-point">💡 This month, the House of Representatives unanimously passed the Connecte…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/dram/smartphone-makers-are-melting-used-ram-off-discarded-devices-to-build-over-50-million-new-phones-in-2027-reballed-memory-surges-150-percent-to-cover-4-9-percent-of-global-shipments" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Some OEM manufacturers are putting used memory chips on new phones to save on costs, with more considering engaging in the practice for the first time." data-title="Smartphone makers are melting used RAM off discarded devices to build over 50 million new phones in 2027" data-date="12-16 19:55" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-16 19:55</span>
          <span class="news-item-title">Smartphone makers are melting used RAM off discarded devices to build over 50 million new phones in 2027</span>
          <span class="news-value-point">💡 Some OEM manufacturers are putting used memory chips on new phones to sa…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-16/10749953.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网乌鲁木齐12月16日电 (杨阳 江珊)立足新疆生产建设兵团区域医疗中心的功能定位，第一师医院依托中组部浙江省医疗人才“组团式”援疆资源，聚焦疑难危重症救治、学科内涵建设、人才梯队培养等高质量发展核心领域，持续突破医疗技术瓶颈，不断拓展疑难危重症诊疗的深度和广度，推动医院综合实力和医疗服务能力迈上新台阶。" data-title="浙江省医疗人才“组团式”援疆助力受援地医院高质量发展" data-date="12-16 19:48" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-16 19:48</span>
          <span class="news-item-title">浙江省医疗人才“组团式”援疆助力受援地医院高质量发展</span>
          <span class="news-value-point">💡 中新网乌鲁木齐12月16日电 (杨阳 江珊)立足新疆生产建设兵团区域医疗中心的功能定位，第一师医院依托中组部浙江省医疗人才“组团式”援疆资源，聚…</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-16 20:56（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
