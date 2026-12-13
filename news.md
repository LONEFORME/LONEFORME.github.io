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
      <span>2026-12-13 12:44 抓取更新</span>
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
        <span class="channel-count">12</span>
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
  <div class="ov-item"><span class="ov-num">57</span><span class="ov-label">今日动态</span></div>
  <div class="ov-item"><span class="ov-num">8</span><span class="ov-label">独立信源</span></div>
  <div class="ov-item"><span class="ov-num">4</span><span class="ov-label">覆盖频道</span></div>
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×23 · 天空体育×8</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.chinanews.com.cn/gj/2026/12-13/10747750.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月13日电 据朝中社13日报道，朝鲜劳动党总书记、国务委员长金正恩12日视察食品设备综合厂。" data-title="金正恩视察食品设备综合厂" data-date="12-13 12:27" data-source="中国新闻网">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
        <span class="hero-featured-date">🕒 12-13 12:27</span>
      </div>
      <h2 class="hero-featured-title">金正恩视察食品设备综合厂</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.ithome.com/1/041/121.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 13 日消息，七彩虹 (Colorful) 今年 11 月推出了 AMD Socket AM5 平台超频旗舰主板 iGame X870E VULCAN X OC V14。这一型号是原版“火神”iGame X870E VULCAN OC V14 的改款，采用了与 iGame X870E VULCAN W OC V14“白火神”相同的新版 ID 设计。iGame X870E VULCAN X OC V14 的整体规格也与 iGame X870E VULCAN W OC V14 一致：支持双通道 DDR5-10600+MT/s(OC) 内存，5 个 M.2 SSD 插槽中 2 个支持 PCIe Gen5。这款主板具备 2 条 PCIe 插槽，分别支持 Gen5 ×16 和 Ge" data-title="七彩虹推出 iGame X870E VULCAN X OC V14 主板：黑火神改款，强化内存超频" data-date="12-13 12:03" data-source="IT之家">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-cn">🇨🇳 IT之家</span>
      </div>
      <p class="hero-sub-title">七彩虹推出 iGame X870E VULCAN X OC V14 主板：黑火神改款，强化内存超频</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/football/news/12040/13623224/arsenal-transfer-news-real-madrid-star-vinicius-jr-off-the-table-as-club-draw-up-eight-man-january-shortlist-of-forward-targets-paper-talk" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="周日报纸上的头条新闻和转会传闻……" data-title="Papers: Arsenal put eight forwards on shortlist but Vini Jr off the table" data-date="12-13 06:10" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">媒体报道：阿森纳将八名前锋列入候选名单，但维尼修斯不在其中</p>
    </a>
    <a class="hero-sub-card" href="https://www.chinanews.com.cn/sh/2026/12-13/10747749.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="入冬以来，不少网友晒出自己打到“臭车”的经历：车门一开，迎面而来的往往不是暖风，而是一股说不清道不明的味道。为了躲开它，还有人总结出“自救指南”：上车前先看司机评价，上车后礼貌沟通开窗。" data-title="北京专项整治网约车“臭车” 从只罚到奖惩并举 能否破解老难题？" data-date="12-13 12:17" data-source="中国新闻网">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
      </div>
      <p class="hero-sub-title">北京专项整治网约车“臭车” 从只罚到奖惩并举 能否破解老难题？</p>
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
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-13/10747750.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月13日电 据朝中社13日报道，朝鲜劳动党总书记、国务委员长金正恩12日视察食品设备综合厂。" data-title="金正恩视察食品设备综合厂" data-date="12-13 12:27" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-13 12:27</span>
          <span class="news-item-title">金正恩视察食品设备综合厂</span>
          <span class="news-value-point">💡 中新网12月13日电 据朝中社13日报道，朝鲜劳动党总书记、国务委员长金正恩12日视察食品设备综合厂</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-13/10747699.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="二十国集团领导人第二十一次峰会将在美国迈阿密举行。" data-title="美学者：大国良性互动将为世界注入稳定性和确定性" data-date="12-13 12:19" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-13 12:19</span>
          <span class="news-item-title">美学者：大国良性互动将为世界注入稳定性和确定性</span>
          <span class="news-value-point">💡 二十国集团领导人第二十一次峰会将在美国迈阿密举行</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-13/10747705.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="铁鉴丨南京大屠杀最新实证！多国史料紧密咬合 历史真相不容置疑" data-title="南京大屠杀最新实证！多国史料紧密咬合 历史真相不容置疑" data-date="12-13 12:19" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-13 12:19</span>
          <span class="news-item-title">南京大屠杀最新实证！多国史料紧密咬合 历史真相不容置疑</span>
          <span class="news-value-point">💡 铁鉴丨南京大屠杀最新实证</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/12/us/politics/12pol-louisiana-5th-district-runoff.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="两位州议员Gabe Firment和Blake Miguez在共和党占多数的选区击败了民主党的挑战者。" data-title="Midterms End With Republican Victories in Louisiana House Runoffs" data-date="12-13 12:07" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-13 12:07</span>
          <span class="news-item-title">中期选举以共和党在路易斯安那州众议院决胜轮的胜利告终</span>
          <span class="news-item-title-en">Midterms End With Republican Victories in Louisiana House Runoffs</span>
          <span class="news-value-point">💡 两位州议员Gabe Firment和Blake Miguez在共和党占多数的选区击败了民主党的挑战者</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-13/10747721.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月13日电 12月13日上午，中国国家主席习近平乘专机离开北京，应美国总统特朗普邀请，赴迈阿密出席二十国集团领导人第二十一次峰会。" data-title="习近平离京赴迈阿密出席二十国集团领导人第二十一次峰会" data-date="12-13 11:59" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-13 11:59</span>
          <span class="news-item-title">习近平离京赴迈阿密出席二十国集团领导人第二十一次峰会</span>
          <span class="news-value-point">💡 中新社北京12月13日电 12月13日上午，中国国家主席习近平乘专机离开北京，应美国总统特朗普邀请，赴迈阿密出席二十国集团领导人第二十一次峰会</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-13/10747734.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社迈阿密12月12日电 题：从深圳APEC到迈阿密G20：一朵三角梅的“双城记”" data-title="从深圳APEC到迈阿密G20：一朵三角梅的“双城记”" data-date="12-13 11:43" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-13 11:43</span>
          <span class="news-item-title">从深圳APEC到迈阿密G20：一朵三角梅的“双城记”</span>
          <span class="news-value-point">💡 中新社迈阿密12月12日电 题：从深圳APEC到迈阿密G20：一朵三角梅的“双城记”</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-13/10747728.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="来源：12月11日《新华每日电讯》" data-title="没有平原的贵州，为何遍地是“坝”" data-date="12-13 11:29" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-13 11:29</span>
          <span class="news-item-title">没有平原的贵州，为何遍地是“坝”</span>
          <span class="news-value-point">💡 来源：12月11日《新华每日电讯》</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-13/10747725.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="央视网消息(新闻联播)：记者12月12日从国家医保局获悉，2026年全国基本医保基金运行平稳，多项医保惠民政策落地见效，切实减轻群众医药负担。" data-title="医保惠民举措叠加发力 持续减轻百姓医药负担" data-date="12-13 11:21" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-13 11:21</span>
          <span class="news-item-title">医保惠民举措叠加发力 持续减轻百姓医药负担</span>
          <span class="news-value-point">💡 央视网消息(新闻联播)：记者12月12日从国家医保局获悉，2026年全国基本医保基金运行平稳，多项医保惠民政策落地见效，切实减轻群众医药负担</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-13/10747671.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="微纪录片｜寻碑 守证" data-title="寻碑 守证" data-date="12-13 11:06" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-13 11:06</span>
          <span class="news-item-title">寻碑 守证</span>
          <span class="news-value-point">💡 微纪录片｜寻碑 守证</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-13/10747706.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="闪评丨军费五年大增54%还要减税？高市政权藏不住的功利算计" data-title="军费五年大增54%还要减税？高市政权藏不住的功利算计" data-date="12-13 10:45" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-13 10:45</span>
          <span class="news-item-title">军费五年大增54%还要减税？高市政权藏不住的功利算计</span>
          <span class="news-value-point">💡 闪评丨军费五年大增54%还要减税</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-13/10747691.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网马尼拉12月13日电 据菲律宾媒体报道，菲律宾大马尼拉地区马拉邦市一居民区12日下午发生大规模火灾，火势迅速蔓延，消防部门将应急响应级别提升至“阿尔法级”。目前暂无人员伤亡报告。" data-title="菲律宾一居民区发生大规模火灾" data-date="12-13 10:42" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-13 10:42</span>
          <span class="news-item-title">菲律宾一居民区发生大规模火灾</span>
          <span class="news-value-point">💡 中新网马尼拉12月13日电 据菲律宾媒体报道，菲律宾大马尼拉地区马拉邦市一居民区12日下午发生大规模火灾，火势迅速蔓延，消防部门将应急响应级别提…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-13/10747698.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月13日电 综合报道，美国总统特朗普当地时间12日在社交媒体上发文，再次就中国公民梁杰财遇袭身亡案表态。" data-title="特朗普再谈梁杰财案：必须尽快修改有关美国未成年人犯罪的法律" data-date="12-13 10:24" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-13 10:24</span>
          <span class="news-item-title">特朗普再谈梁杰财案：必须尽快修改有关美国未成年人犯罪的法律</span>
          <span class="news-value-point">💡 中新网12月13日电 综合报道，美国总统特朗普当地时间12日在社交媒体上发文，再次就中国公民梁杰财遇袭身亡案表态</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-13/10747686.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="特朗普：梁杰财家属已抵美，将于18日参加葬礼；涉案未成年嫌疑人可能面临的一年半拘禁期限过轻，必须尽快修改有关未成年人犯罪的法律规定" data-title="特朗普：梁杰财家属已抵美，将于18日参加葬礼" data-date="12-13 10:03" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-13 10:03</span>
          <span class="news-item-title">特朗普：梁杰财家属已抵美，将于18日参加葬礼</span>
          <span class="news-value-point">💡 特朗普：梁杰财家属已抵美，将于18日参加葬礼</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-13/10747683.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月13日电 综合外媒报道，塞尔维亚看守政府总理马楚特12日表示，当天凌晨在塞首都贝尔格莱德郊区发生的军工厂爆炸事故已造成11人死亡、1772人就医。" data-title="塞尔维亚全国哀悼三天 军工厂爆炸事故已致11死1772伤" data-date="12-13 09:59" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-13 09:59</span>
          <span class="news-item-title">塞尔维亚全国哀悼三天 军工厂爆炸事故已致11死1772伤</span>
          <span class="news-value-point">💡 中新网12月13日电 综合外媒报道，塞尔维亚看守政府总理马楚特12日表示，当天凌晨在塞首都贝尔格莱德郊区发生的军工厂爆炸事故已造成11人死亡、1…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-13/10747673.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月13日电 据朝中社12日报道，朝鲜劳动党中央军事委员会委员、党中央委员会第一副部长金正植当天严厉谴责日本危险的扩军增兵活动，并警告称，日本“新型军国主义势力”的先发制人打击能力扩张活动给地区安全形势带来严重冲击。" data-title="朝鲜官员严厉谴责日本扩军活动：冲击地区安全形势" data-date="12-13 09:23" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-13 09:23</span>
          <span class="news-item-title">朝鲜官员严厉谴责日本扩军活动：冲击地区安全形势</span>
          <span class="news-value-point">💡 中新网12月13日电 据朝中社12日报道，朝鲜劳动党中央军事委员会委员、党中央委员会第一副部长金正植当天严厉谴责日本危险的扩军增兵活动，并警告称…</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">12 条</span>
    </div>
        <a class="news-item" href="https://www.ithome.com/1/041/121.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 13 日消息，七彩虹 (Colorful) 今年 11 月推出了 AMD Socket AM5 平台超频旗舰主板 iGame X870E VULCAN X OC V14。这一型号是原版“火神”iGame X870E VULCAN OC V14 的改款，采用了与 iGame X870E VULCAN W OC V14“白火神”相同的新版 ID 设计。iGame X870E VULCAN X OC V14 的整体规格也与 iGame X870E VULCAN W OC V14 一致：支持双通道 DDR5-10600+MT/s(OC) 内存，5 个 M.2 SSD 插槽中 2 个支持 PCIe Gen5。这款主板具备 2 条 PCIe 插槽，分别支持 Gen5 ×16 和 Ge" data-title="七彩虹推出 iGame X870E VULCAN X OC V14 主板：黑火神改款，强化内存超频" data-date="12-13 12:03" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-13 12:03</span>
          <span class="news-item-title">七彩虹推出 iGame X870E VULCAN X OC V14 主板：黑火神改款，强化内存超频</span>
          <span class="news-value-point">💡 IT之家 12 月 13 日消息，七彩虹 (Colorful) 今年 11 月推出了 AMD Socket AM5 平台超频旗舰主板 iGame…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/041/063.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 13 日消息，当地时间周六，OpenAI 公布了对十多个长期悬而未决的数学问题的解决方案，进一步扩充了这家 AI 巨头宣称已攻克的重大数学谜题名单。OpenAI 表示，其模型在本次发布中解决的问题包括广义黎曼猜想（extended Riemann Hypothesis）和数论方程。尽管 Anthropic 公司的数学家莱文特 · 阿尔珀格（Levent Alpöge）曾在 11 月解决过黎曼猜想，但 OpenAI 称，他们现在用另一种方法解决了该问题。IT之家注意到，OpenAI 首席执行官萨姆 · 奥尔特曼（Sam Altman）在社交平台 X 上转发了研究负责人丹 · 罗伯茨（Dan Roberts）关于新解决方案的声明，并配文：“享受吧！”（enjoy!）OpenA" data-title="OpenAI 称用内部模型解决了多个数学难题，含广义黎曼猜想新证明" data-date="12-13 07:08" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-13 07:08</span>
          <span class="news-item-title">OpenAI 称用内部模型解决了多个数学难题，含广义黎曼猜想新证明</span>
          <span class="news-value-point">💡 IT之家 12 月 13 日消息，当地时间周六，OpenAI 公布了对十多个长期悬而未决的数学问题的解决方案，进一步扩充了这家 AI 巨头宣称已…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/data-centers/two-thirds-of-planned-texas-data-centers-dont-have-customers-yet-as-phantom-ai-projects-increase-power-requests-risk-driving-homeowners-utility-prices-much-higher" target="_blank" rel="noopener" data-cat="keji" data-summary="ERCOT的审计显示，在429家大负荷申请方中，只有143家有实际客户排队使用其设施。" data-title="Two-thirds of planned Texas data centers don’t have customers yet as &#39;phantom&#39; AI projects increase" data-date="12-13 04:05" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-13 04:05</span>
          <span class="news-item-title">随着“幽灵”人工智能项目的增加，三分之二的德州计划数据中心尚无客户</span>
          <span class="news-item-title-en">Two-thirds of planned Texas data centers don’t have customers yet as 'phantom' AI projects increase</span>
          <span class="news-value-point">💡 ERCOT的审计显示，在429家大负荷申请方中，只有143家有实际客户排队使用其设施</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/ai-artificial-intelligence/1055420/researchers-derailed-ai-cyberattacks-with-video-games" target="_blank" rel="noopener" data-cat="keji" data-summary="安全公司Tracebit展示了，在某些情况下，视频游戏可能会分散负责实施网络攻击的AI代理的注意力。在实验环境中，研究人员要求几个智能体对一个存在漏洞的AWS环境进行安全评估。" data-title="Researchers derailed AI cyberattacks with video games" data-date="12-13 03:13" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-13 03:13</span>
          <span class="news-item-title">研究人员通过视频游戏挫败了人工智能网络攻击</span>
          <span class="news-item-title-en">Researchers derailed AI cyberattacks with video games</span>
          <span class="news-value-point">💡 安全公司Tracebit展示了，在某些情况下，视频游戏可能会分散负责实施网络攻击的AI代理的注意力</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/12/ex-openai-and-anthropic-safety-insiders-turn-to-lawmakers-to-rein-in-former-employers/" target="_blank" rel="noopener" data-cat="keji" data-summary="OpenAI和Anthropic的前安全员工正在推动立法，以放缓尖端人工智能的发展，他们表示担心实验室内部的竞争压力会削弱确保人工智能安全的努力。" data-title="Ex-OpenAI and Anthropic safety insiders turn to lawmakers to rein in former employers" data-date="12-13 02:00" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-13 02:00</span>
          <span class="news-item-title">OpenAI和Anthropic的前安全内部人士向立法者求助，以期约束其前雇主</span>
          <span class="news-item-title-en">Ex-OpenAI and Anthropic safety insiders turn to lawmakers to rein in former employers</span>
          <span class="news-value-point">💡 OpenAI和Anthropic的前安全员工正在推动立法，以放缓尖端人工智能的发展，他们表示担心实验室内部的竞争压力会削弱确保人工智能安全的努力</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/12/openai-reportedly-sees-major-revenue-slowdown/" target="_blank" rel="noopener" data-cat="keji" data-summary="据报道，OpenAI 在 11 月未能实现大部分收入目标。" data-title="OpenAI reportedly sees major revenue slowdown" data-date="12-13 01:27" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-13 01:27</span>
          <span class="news-item-title">据报道，OpenAI的收入大幅放缓</span>
          <span class="news-item-title-en">OpenAI reportedly sees major revenue slowdown</span>
          <span class="news-value-point">💡 据报道，OpenAI 在 11 月未能实现大部分收入目标</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/report/1055225/openai-chatgpt-water-electricity-disclosures" target="_blank" rel="noopener" data-cat="keji" data-summary="OpenAI 用芝麻粒和观看电视的秒数来衡量其环境影响，而不是用数据中心对社区的实际影响来衡量。在最近一周发布的一份新技术报告和博客文章中，OpenAI透露，一次ChatGPT查询u" data-title="OpenAI’s new water and power numbers are missing the big picture" data-date="12-13 01:24" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-13 01:24</span>
          <span class="news-item-title">OpenAI 的新用水量和用电量数据没有反映出整体情况</span>
          <span class="news-item-title-en">OpenAI’s new water and power numbers are missing the big picture</span>
          <span class="news-value-point">💡 OpenAI 用芝麻粒和观看电视的秒数来衡量其环境影响，而不是用数据中心对社区的实际影响来衡量</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/cpus/intels-next-gen-core-ultra-9-4970k-bfc-cpu-breaks-cover-in-early-geekbench-results-unreleased-bllc-chip-leads-9950x3d2-in-single-threaded-perf-but-trails-in-multi-threaded-work" target="_blank" rel="noopener" data-cat="keji" data-summary="随着一款未发布的酷睿Ultra 9 4970K BFC在Geekbench公开基准测试数据库中亮相，与AMD现有的锐龙9 9950X3D2正面交锋，英特尔下一代处理器的发布显得尤为引人注目。" data-title="Intel&#39;s first gaming-optimized chip with massive L3 cache breaks cover in early Geekbench results., challenges AMD&#39;s X3D" data-date="12-12 23:40" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-12 23:40</span>
          <span class="news-item-title">英特尔首款针对游戏优化的芯片配备超大L3缓存，在Geekbench早期测试结果中亮相，向AMD的X3D发起挑战。</span>
          <span class="news-item-title-en">Intel's first gaming-optimized chip with massive L3 cache breaks cover in early Geekbench results., challenges AMD's X3D</span>
          <span class="news-value-point">💡 随着一款未发布的酷睿Ultra 9 4970K BFC在Geekbench公开基准测试数据库中亮相，与AMD现有的锐龙9 9950X3D2正面交…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/data-centers/data-centers-consume-50-percent-of-dublins-power-as-ireland-hits-europes-highest-household-electricity-rates-thousands-march-to-protest-being-held-to-ransom-as-rates-are-28-percent-higher-than-european-median-un-calls-grid-strain-a-cautionary-example" target="_blank" rel="noopener" data-cat="keji" data-summary="由于人工智能数据中心的需求不断增加，爱尔兰的家庭和住户正承受着电费上涨的冲击。一份新报告指出，都柏林一半的能源和爱尔兰23%的能源供应都用于数据中心。" data-title="Data centers consume 50% of Dublin&#39;s power as Ireland hits Europe&#39;s highest household electricity rates" data-date="12-12 22:35" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-12 22:35</span>
          <span class="news-item-title">爱尔兰的居民用电价格创欧洲最高，而数据中心消耗了都柏林50%的电力。</span>
          <span class="news-item-title-en">Data centers consume 50% of Dublin's power as Ireland hits Europe's highest household electricity rates</span>
          <span class="news-value-point">💡 由于人工智能数据中心的需求不断增加，爱尔兰的家庭和住户正承受着电费上涨的冲击</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/billionaire-ai-mogul-dario-amodei-says-he-talks-to-his-horse-when-making-big-decisions-you-can-just-ask-them-what-they-think-and-read-the-expression-on-their-face" target="_blank" rel="noopener" data-cat="keji" data-summary="亿万富翁人工智能巨头Dario Amodei非常喜欢动物，当他在意大利的度假屋时，他会向自己的马“咨询”重大决定。" data-title="Billionaire AI mogul Dario Amodei says he talks to his horse when making big decisions" data-date="12-12 22:19" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-12 22:19</span>
          <span class="news-item-title">亿万富翁人工智能巨头Dario Amodei表示，他在做出重大决定时会与他的马交谈。</span>
          <span class="news-item-title-en">Billionaire AI mogul Dario Amodei says he talks to his horse when making big decisions</span>
          <span class="news-value-point">💡 亿万富翁人工智能巨头Dario Amodei非常喜欢动物，当他在意大利的度假屋时，他会向自己的马“咨询”重大决定</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/desktops/gaming-pcs/grab-a-new-pre-built-gaming-pc-before-the-holidays-starting-from-usd1-099-save-up-to-usd1-800-on-new-rigs-with-nvidia-and-amd-gpus-while-you-can-from-rtx-5060s-to-rtx-5090s" target="_blank" rel="noopener" data-cat="keji" data-summary="以下是一些预装式游戏电脑的最佳优惠，配备当前一代的AMD和Nvidia显卡，您现在就可以在节日前购买。" data-title="Grab a new pre-built gaming PC before the holidays, starting from $1,099" data-date="12-12 21:35" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-12 21:35</span>
          <span class="news-item-title">在节日前购买一台全新的预组装游戏电脑，起售价为 1,099 美元</span>
          <span class="news-item-title-en">Grab a new pre-built gaming PC before the holidays, starting from $1,099</span>
          <span class="news-value-point">💡 以下是一些预装式游戏电脑的最佳优惠，配备当前一代的AMD和Nvidia显卡，您现在就可以在节日前购买</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/cyber-security/ai-agent-cracks-hdmi-video-encryption-with-private-keys-pulled-from-monitor-firmwares-intercepts-and-records-4k-netflix-video-keys-decrypt-hdcp-2-x-protected-hdmi-video-revoking-them-could-cut-off-owners-of-up-to-303-models" target="_blank" rel="noopener" data-cat="keji" data-summary="Xusheng Li 破解了 HDCP 2.x 拷贝保护，在 303 台显示器的公用固件中留下了 12 个私钥，其中包括三星和 LG 的显示器。" data-title="AI agent cracks HDMI video encryption with private keys pulled from monitor firmwares, intercepts and records 4K Netflix video" data-date="12-12 20:35" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-12 20:35</span>
          <span class="news-item-title">AI 代理使用从显示器固件中提取的私钥破解 HDMI 视频加密，截获并录制 4K Netflix 视频</span>
          <span class="news-item-title-en">AI agent cracks HDMI video encryption with private keys pulled from monitor firmwares, intercepts and records 4K Netflix video</span>
          <span class="news-value-point">💡 Xusheng Li 破解了 HDCP 2.x 拷贝保护，在 303 台显示器的公用固件中留下了 12 个私钥，其中包括三星和 LG 的显示器</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13623224/arsenal-transfer-news-real-madrid-star-vinicius-jr-off-the-table-as-club-draw-up-eight-man-january-shortlist-of-forward-targets-paper-talk" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="周日报纸上的头条新闻和转会传闻……" data-title="Papers: Arsenal put eight forwards on shortlist but Vini Jr off the table" data-date="12-13 06:10" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-13 06:10</span>
          <span class="news-item-title">媒体报道：阿森纳将八名前锋列入候选名单，但维尼修斯不在其中</span>
          <span class="news-item-title-en">Papers: Arsenal put eight forwards on shortlist but Vini Jr off the table</span>
          <span class="news-value-point">💡 周日报纸上的头条新闻和转会传闻……</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025499/man-city-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Man City latest: Things haven&#39;t gone our way, says Anderson" data-title="Man City latest: Things haven&#39;t gone our way, says Anderson" data-date="12-13 05:55" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-13 05:55</span>
          <span class="news-item-title">曼城最新消息：安德森表示，事情没有按我们的预期发展</span>
          <span class="news-item-title-en">Man City latest: Things haven't gone our way, says Anderson</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/articles/cm782gl93d3yo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼城与切尔西的比赛以戏剧性的3-3平局收场，这总结了恩佐·马雷斯卡执教的球队本赛季的混乱表现，而101分钟的比赛过程则概括了他们在场上场下都缺乏掌控力的情况。" data-title="Drama, chaos and uncertainty - a game to sum up Man City&#39;s season" data-date="12-13 05:19" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-13 05:19</span>
          <span class="news-item-title">戏剧性、混乱和不确定性——一场总结曼城本赛季的游戏</span>
          <span class="news-item-title-en">Drama, chaos and uncertainty - a game to sum up Man City's season</span>
          <span class="news-value-point">💡 曼城与切尔西的比赛以戏剧性的3-3平局收场，这总结了恩佐·马雷斯卡执教的球队本赛季的混乱表现，而101分钟的比赛过程则概括了他们在场上场下都缺乏…</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/videos/ck1ewq93n71zo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在伊蒂哈德球场一场跌宕起伏、争议不断的英超联赛中，利维·科尔威尔在比赛结束前六分钟的乌龙球帮助曼城以 3-3 战平切尔西。" data-title="Man City draw with Chelsea in six-goal thriller after late own goal" data-date="12-13 05:01" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-13 05:01</span>
          <span class="news-item-title">曼城在最后时刻的乌龙球后，与切尔西上演六球大战，最终握手言和</span>
          <span class="news-item-title-en">Man City draw with Chelsea in six-goal thriller after late own goal</span>
          <span class="news-value-point">💡 在伊蒂哈德球场一场跌宕起伏、争议不断的英超联赛中，利维·科尔威尔在比赛结束前六分钟的乌龙球帮助曼城以 3-3 战平切尔西</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025497/chelsea-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Chelsea latest: Rogers explains his and Palmer&#39;s goal celebration" data-title="Chelsea latest: Rogers explains his and Palmer&#39;s goal celebration" data-date="12-13 04:35" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-13 04:35</span>
          <span class="news-item-title">切尔西最新消息：罗杰斯解释他和帕尔默的进球庆祝动作</span>
          <span class="news-item-title-en">Chelsea latest: Rogers explains his and Palmer's goal celebration</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/watch/video/13623209/kilmarnock-3-1-dundee-scottish-premiership-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="观看基尔马诺克与邓迪之间苏格兰足球超级联赛的精彩集锦。" data-title="Kilmarnock 3" data-date="12-13 04:34" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-13 04:34</span>
          <span class="news-item-title">基尔马诺克 3</span>
          <span class="news-item-title-en">Kilmarnock 3</span>
          <span class="news-value-point">💡 观看基尔马诺克与邓迪之间苏格兰足球超级联赛的精彩集锦</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/manchester-city-vs-chelsea/report/559592" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼城与切尔西在伊蒂哈德球场以 3-3 的惊人比分握手言和，恩佐·马雷斯卡未能战胜他不到一年前离开的球队。" data-title="Man City and Chelsea share dramatic draw as VAR takes centre stage again" data-date="12-13 04:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-13 04:00</span>
          <span class="news-item-title">曼城与切尔西战成平局，VAR再次成为焦点</span>
          <span class="news-item-title-en">Man City and Chelsea share dramatic draw as VAR takes centre stage again</span>
          <span class="news-value-point">💡 曼城与切尔西在伊蒂哈德球场以 3-3 的惊人比分握手言和，恩佐·马雷斯卡未能战胜他不到一年前离开的球队</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/videos/cvx2x6drwgd4o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="马蒂亚斯·费尔南德斯-帕尔多为纽卡斯尔打入了他在英超的首粒进球，客队在波特曼路球场以 3-0 大胜伊普斯维奇镇。这场失利让伊普斯维奇跌入英超降级区。" data-title="Ipswich drop into relegation zone as Newcastle cruise to victory" data-date="12-13 03:59" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-13 03:59</span>
          <span class="news-item-title">纽卡斯尔轻松取胜，伊普斯维奇跌入降级区</span>
          <span class="news-item-title-en">Ipswich drop into relegation zone as Newcastle cruise to victory</span>
          <span class="news-value-point">💡 马蒂亚斯·费尔南德斯-帕尔多为纽卡斯尔打入了他在英超的首粒进球，客队在波特曼路球场以 3-0 大胜伊普斯维奇镇</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/videos/c3n0lwzrze90o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Jaidon Anthony和Keane Lewis-Potter早早破门，帮助布伦特福德在与同城对手富勒姆的比赛中以2-0轻松取胜。这场胜利使客队跻身英超前四。" data-title="Brentford move into top four with comfortable win at Fulham" data-date="12-13 03:59" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-13 03:59</span>
          <span class="news-item-title">布伦特福德轻松战胜富勒姆，跻身前四</span>
          <span class="news-item-title-en">Brentford move into top four with comfortable win at Fulham</span>
          <span class="news-value-point">💡 Jaidon Anthony和Keane Lewis-Potter早早破门，帮助布伦特福德在与同城对手富勒姆的比赛中以2-0轻松取胜</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/videos/c9gkl02n066zo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="利物浦的状态持续低迷，在英超联赛中，他们在安菲尔德球场与利兹联队以 0-0 战平。" data-title="Liverpool frustrated by Leeds in goalless draw at Anfield" data-date="12-13 03:59" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-13 03:59</span>
          <span class="news-item-title">利物浦在安菲尔德球场与利兹联队以 0:0 握手言和，感到沮丧</span>
          <span class="news-item-title-en">Liverpool frustrated by Leeds in goalless draw at Anfield</span>
          <span class="news-value-point">💡 利物浦的状态持续低迷，在英超联赛中，他们在安菲尔德球场与利兹联队以 0-0 战平</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c3qj5x9r1w2yo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="布伦特福德后卫基恩·刘易斯-波特在英格兰主帅托马斯·图赫尔的注视下攻入一球，在对阵富勒姆的比赛中表现抢眼。" data-title="Lewis-Potter catches the eye in front of Tuchel" data-date="12-13 03:54" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-13 03:54</span>
          <span class="news-item-title">刘易斯-波特在图赫尔面前大放异彩</span>
          <span class="news-item-title-en">Lewis-Potter catches the eye in front of Tuchel</span>
          <span class="news-value-point">💡 布伦特福德后卫基恩·刘易斯-波特在英格兰主帅托马斯·图赫尔的注视下攻入一球，在对阵富勒姆的比赛中表现抢眼</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/falkirk-vs-aberdeen/report/558437" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在与阿伯丁队以 0-0 战平后，法尔柯克队在苏格兰超级联赛中连续四场不胜。" data-title="Falkirk fail to win again in Aberdeen stalemate" data-date="12-13 03:46" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-13 03:46</span>
          <span class="news-item-title">法尔柯克在阿伯丁的僵局中再次未能取胜</span>
          <span class="news-item-title-en">Falkirk fail to win again in Aberdeen stalemate</span>
          <span class="news-value-point">💡 在与阿伯丁队以 0-0 战平后，法尔柯克队在苏格兰超级联赛中连续四场不胜</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/dundee-united-vs-st-mirren/report/558436" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="邓迪联队在主场联赛中的糟糕表现仍在持续，他们在坦纳迪斯球场以 0-2 的比分轻松不敌苦苦挣扎的圣米伦队。" data-title="Dundee United&#39;s home woes continue with defeat to St Mirren" data-date="12-13 03:43" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-13 03:43</span>
          <span class="news-item-title">邓迪联队主场苦战再败，不敌圣米伦队</span>
          <span class="news-item-title-en">Dundee United's home woes continue with defeat to St Mirren</span>
          <span class="news-value-point">💡 邓迪联队在主场联赛中的糟糕表现仍在持续，他们在坦纳迪斯球场以 0-2 的比分轻松不敌苦苦挣扎的圣米伦队</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cme394w56vr9o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼城和切尔西球员在激动人心的英超联赛3-3平局中的评分。" data-title="Rogers and Palmer shine against former club - Man City v Chelsea player ratings" data-date="12-13 03:34" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-13 03:34</span>
          <span class="news-item-title">罗杰斯和帕尔默在对阵前东家时大放异彩——曼城对阵切尔西球员评分</span>
          <span class="news-item-title-en">Rogers and Palmer shine against former club - Man City v Chelsea player ratings</span>
          <span class="news-value-point">💡 曼城和切尔西球员在激动人心的英超联赛3-3平局中的评分</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/kilmarnock-vs-dundee/report/558439" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="格雷格·基尔蒂在下半场梅开二度，为新任基尔马诺克主帅大卫·格雷带来了当之无愧的3-1胜利，这是他在橄榄球公园的首秀。" data-title="Gray victorious in first game as Killie come from behind to beat Dundee" data-date="12-13 03:28" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-13 03:28</span>
          <span class="news-item-title">格雷在第一场比赛中获胜，基尔马诺克队后来居上，击败邓迪队</span>
          <span class="news-item-title-en">Gray victorious in first game as Killie come from behind to beat Dundee</span>
          <span class="news-value-point">💡 格雷格·基尔蒂在下半场梅开二度，为新任基尔马诺克主帅大卫·格雷带来了当之无愧的3-1胜利，这是他在橄榄球公园的首秀</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-13/10747749.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="入冬以来，不少网友晒出自己打到“臭车”的经历：车门一开，迎面而来的往往不是暖风，而是一股说不清道不明的味道。为了躲开它，还有人总结出“自救指南”：上车前先看司机评价，上车后礼貌沟通开窗。" data-title="北京专项整治网约车“臭车” 从只罚到奖惩并举 能否破解老难题？" data-date="12-13 12:17" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-13 12:17</span>
          <span class="news-item-title">北京专项整治网约车“臭车” 从只罚到奖惩并举 能否破解老难题？</span>
          <span class="news-value-point">💡 入冬以来，不少网友晒出自己打到“臭车”的经历：车门一开，迎面而来的往往不是暖风，而是一股说不清道不明的味道</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/041/123.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 13 日消息，漫步者旗下 HECATE G2 MAX 无线版头戴式电竞耳机现已在京东发售，定价为 221 元，部分地区国补后低至 199 元。京东漫步者 HECATE G2 MAX 耳机 221 元直达链接该耳机提供三种配色可选，整体重量 260g，耳机采用铝合金头梁与耐水解蛋白皮耳罩，匹配 2.5D 转轴，支持 37.5° 夹角、20° 水平摆动及 9 档调节。该耳机搭载 60mm PEN 振膜单元，获 Hi-Res 认证。支持 THX 空间音效、7.1.4 声道定位、AI 降噪、EQ 调节。内置四款主流 FPS 游戏频响曲线。耳机内置 2000mAh 电池，在 50% 音量下蓝牙续航约 252 小时，2.4G 模式约 171 小时。IT之家附产品参数：" data-title="漫步者 HECATE G2 MAX 无线版头戴式电竞耳机发售：60mm 动圈、2000mAh 电池，221 元" data-date="12-13 12:13" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-13 12:13</span>
          <span class="news-item-title">漫步者 HECATE G2 MAX 无线版头戴式电竞耳机发售：60mm 动圈、2000mAh 电池，221 元</span>
          <span class="news-value-point">💡 IT之家 12 月 13 日消息，漫步者旗下 HECATE G2 MAX 无线版头戴式电竞耳机现已在京东发售，定价为 221 元，部分地区国补后…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-13/10747742.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="眼下正是冬小麦、冬油菜等作物越冬管护关键期。近期多地迎来降温雨雪天气，作物越冬有何影响？农户又该如何科学管护？" data-title="降温雨雪频繁 田间作物如何科学管护？" data-date="12-13 11:54" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-13 11:54</span>
          <span class="news-item-title">降温雨雪频繁 田间作物如何科学管护？</span>
          <span class="news-value-point">💡 眼下正是冬小麦、冬油菜等作物越冬管护关键期</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/041/120.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 13 日消息，据国家网络安全通报中心通报，近日，TeamViewer 披露了一项严重安全漏洞（CVE-2026-125690），攻击者无需身份认证即可通过网络在受影响的设备上执行任意代码。国家网络安全通报中心提到，TeamViewer 远程控制软件在全球部署广泛，常用于远程运维场景，极易成为网络攻击的重点目标。IT之家附漏洞安全风险分析、风险防范建议如下：一、漏洞安全风险分析（一）漏洞位于客户端，影响终端数量庞大。该漏洞影响 TeamViewer Remote、Tensor 和 ONE 三条客户端产品线，涵盖 Windows、macOS、Linux 桌面端（含完整客户端、Host、QuickSupport、便携版及 Windows ARM 版本）、Android 和 iO" data-title="国家网络安全通报中心发布 TeamViewer 远程代码执行高危漏洞预警" data-date="12-13 11:54" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-13 11:54</span>
          <span class="news-item-title">国家网络安全通报中心发布 TeamViewer 远程代码执行高危漏洞预警</span>
          <span class="news-value-point">💡 IT之家 12 月 13 日消息，据国家网络安全通报中心通报，近日，TeamViewer 披露了一项严重安全漏洞（CVE-2026-125690…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-13/10747741.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="近日，AI续写经典影视剧成为社交平台的热门话题。B站一位UP主以“如果《我爱我家》在2026年拍摄”为设定，用AI续写了原剧第121、122集，把新式养生骗局、网络直播等当下议题放进视频中，视频播放量突破百万；更早之前，另一位UP主用AI补拍了《爱情公寓》里“关谷悠悠婚礼”的剧情，播放量超过1500万。" data-title="AI续写经典剧集引发热议 是否涉及侵权 边界在哪里？" data-date="12-13 11:50" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-13 11:50</span>
          <span class="news-item-title">AI续写经典剧集引发热议 是否涉及侵权 边界在哪里？</span>
          <span class="news-value-point">💡 近日，AI续写经典影视剧成为社交平台的热门话题</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-13/10747740.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="12月14日至15日，二十国集团(G20)领导人第二十一次峰会将在美国迈阿密举行，主会场设在迈阿密西郊的特朗普多拉尔高尔夫俱乐部。这一无数高球名将挥杆竞技的场地，即将迎来一场关乎全球经济的重要对话。" data-title="从“蓝魔”到G20：多拉尔球场，将迎来“大场面”" data-date="12-13 11:46" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-13 11:46</span>
          <span class="news-item-title">从“蓝魔”到G20：多拉尔球场，将迎来“大场面”</span>
          <span class="news-value-point">💡 12月14日至15日，二十国集团(G20)领导人第二十一次峰会将在美国迈阿密举行，主会场设在迈阿密西郊的特朗普多拉尔高尔夫俱乐部</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/041/119.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 13 日消息，开发者“雪之下雪乃 official_”和“白洲アズサ_Trinity”在B站发布视频，称成功为小米 YU7 后排控制屏解锁 BL 锁，并获得了 Root 权限。开发者还利用 DevCheck Pro 应用展示了该设备硬件规格细节，该机配备一块 1584 × 712 分辨率 60Hz 面板，搭载联发科 MediaTek Helio G81-Ultra 处理器，提供 4GB RAM 和 64GB 存储空间。公开信息显示，小米 YU7 后排控制屏采用类似智能手机的可拆卸掌上形态设计，方便乘客随时取下顺手操作。主要集成了空调调节、座椅控制、音乐播放、导航设定等车控能力，让后排乘客无需依赖前排即可自主管理座舱环境与行程信息。" data-title="开发者成功为小米 YU7 汽车后排控制屏解锁 BL 锁，并获得 Root 权限" data-date="12-13 11:44" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-13 11:44</span>
          <span class="news-item-title">开发者成功为小米 YU7 汽车后排控制屏解锁 BL 锁，并获得 Root 权限</span>
          <span class="news-value-point">💡 IT之家 12 月 13 日消息，开发者“雪之下雪乃 official_”和“白洲アズサ_Trinity”在B站发布视频，称成功为小米 YU7 …</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/c60md77jgkwlo/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zonghe" data-summary="至少84个城市在周六（12月12日）举行了集会，共超过100场，示威者要求追究杀害梁杰财的责任，并改善公共安全。" data-title="美国多地举行悼念集会，遇害厨师梁杰财的家人呼吁团结" data-date="12-13 11:35" data-source="BBC">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-13 11:35</span>
          <span class="news-item-title">美国多地举行悼念集会，遇害厨师梁杰财的家人呼吁团结</span>
          <span class="news-value-point">💡 至少84个城市在周六（12月12日）举行了集会，共超过100场，示威者要求追究杀害梁杰财的责任，并改善公共安全</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/041/116.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 13 日消息，博主 @一线机哥 昨日在微博抛出疑问“魅族和 Flyme 分家了，魅族如果出手机要用 Flyme 系统是不是还要交钱？”业内人士 @甲叔是正经叔 发文透露：“一直是要交钱的。记得以前买魅族手机开票都是两个产品的事情吗？”值得一提的是，魅族科技在 12 月 8 日正式官宣了魅蓝 30 新机，搭载 Helio G99 处理器、配备 6.56 英寸高刷护眼屏，12 月 12 日开启全款预售，首发 899 元起。参考IT之家此前报道，该机宣传图中并未显示 Flyme 系统页面。目前，魅族京东自营旗舰店客服已确认，魅蓝 30 并未搭载 Flyme 系统。" data-title="业内人士称魅族手机用 Flyme 系统一直需要交钱" data-date="12-13 11:35" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-13 11:35</span>
          <span class="news-item-title">业内人士称魅族手机用 Flyme 系统一直需要交钱</span>
          <span class="news-value-point">💡 IT之家 12 月 13 日消息，博主 @一线机哥 昨日在微博抛出疑问“魅族和 Flyme 分家了，魅族如果出手机要用 Flyme 系统是不是还…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-13/10747720.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新社北京12月13日电 题：罗伟章谈《四千里》：记住，是为了不让悲剧重演" data-title="罗伟章谈《四千里》：记住，是为了不让悲剧重演" data-date="12-13 11:09" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-13 11:09</span>
          <span class="news-item-title">罗伟章谈《四千里》：记住，是为了不让悲剧重演</span>
          <span class="news-value-point">💡 中新社北京12月13日电 题：罗伟章谈《四千里》：记住，是为了不让悲剧重演</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-13/10747719.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新社北京12月13日电 (记者 李百加)2026“光影同舟”两岸电影共创汇12日在北京举行。近200位两岸影视业者齐聚一堂，盘点年度交流成果。" data-title="两岸电影交流“年终复盘”：台片引进大陆数量回升" data-date="12-13 11:07" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-13 11:07</span>
          <span class="news-item-title">两岸电影交流“年终复盘”：台片引进大陆数量回升</span>
          <span class="news-value-point">💡 中新社北京12月13日电 (记者 李百加)2026“光影同舟”两岸电影共创汇12日在北京举行</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/12/us/volunteer-security-guard-bystander-mosque-shooting.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="在今年发生的几起枪击事件中，介入并试图阻止暴力行为的不是专业的执法人员，而是手持武器的旁观者。" data-title="Mosque’s Volunteer Security Guard Was Latest Bystander to Stop a Shooting" data-date="12-13 11:05" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-13 11:05</span>
          <span class="news-item-title">清真寺的志愿保安是阻止枪击事件的最新路人</span>
          <span class="news-item-title-en">Mosque’s Volunteer Security Guard Was Latest Bystander to Stop a Shooting</span>
          <span class="news-value-point">💡 在今年发生的几起枪击事件中，介入并试图阻止暴力行为的不是专业的执法人员，而是手持武器的旁观者</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-13/10747679.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="加号有“渠道”，考证有“套路”？" data-title="加号有“渠道”，考证有“套路”？陪诊市场乱象仍存" data-date="12-13 09:42" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-13 09:42</span>
          <span class="news-item-title">加号有“渠道”，考证有“套路”？陪诊市场乱象仍存</span>
          <span class="news-value-point">💡 加号有“渠道”，考证有“套路”</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-13/10747678.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="听到“冰淇淋小番茄”，您想尝一口吗？最近，这种口感软糯绵密、吃起来像冰激凌一样的小番茄在社交媒体上火了，光听名字就让人忍不住想试试。其实，如今市面上的小番茄早已琳琅满目，颜色五花八门，口感也越来越丰富。" data-title="“冰淇淋小番茄”走红网络 味道如何 育种家们都做了什么" data-date="12-13 09:34" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-13 09:34</span>
          <span class="news-item-title">“冰淇淋小番茄”走红网络 味道如何 育种家们都做了什么</span>
          <span class="news-value-point">💡 听到“冰淇淋小番茄”，您想尝一口吗</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-13/10747677.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中国天气网讯 未来三天(12月13日至15日)，中东部仍有大范围雨雪冰冻天气，雪线将继续南压，可至湖南中部至贵州东部，局地降雪量同期罕见，具有一定极端性，公众需关注预警预报，外出注意交通安全。同时，大部地区气温持续走低，南北方气温将大面积创新低，河南、湖北、陕西气温将接近或跌破历史极值，需加强保暖措施。" data-title="中东部雨雪冰冻天气持续影响 12月中旬大部气温将处于偏低状态" data-date="12-13 09:31" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-13 09:31</span>
          <span class="news-item-title">中东部雨雪冰冻天气持续影响 12月中旬大部气温将处于偏低状态</span>
          <span class="news-value-point">💡 中国天气网讯 未来三天(12月13日至15日)，中东部仍有大范围雨雪冰冻天气，雪线将继续南压，可至湖南中部至贵州东部，局地降雪量同期罕见，具有一…</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-13 12:44（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
