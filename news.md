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
      <span>2026-12-17 02:12 抓取更新</span>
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
        <span class="channel-count">15</span>
      </button>
      <button class="channel-btn" onclick="filterNewsChannel('zuqiu', this)">
        <span>⚽ 英超与足球风云</span>
        <span class="channel-count">9</span>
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
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×14 · 天空体育×14</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.nytimes.com/2026/12/16/us/politics/supreme-court-e-jean-carroll-trump.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="The case could serve as a major test of whether the president can be shielded from liability for actions taken in office." data-title="Justices to Hear Appeal of Verdict Against Trump for Defaming E. Jean Carroll" data-date="12-17 01:32" data-source="纽约时报">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
        <span class="hero-featured-date">🕒 12-17 01:32</span>
      </div>
      <h2 class="hero-featured-title">Justices to Hear Appeal of Verdict Against Trump for Defaming E. Jean Carroll</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://techcrunch.com/2026/12/16/google-will-let-schools-switch-off-ai-in-search-after-1b-ftc-settlement/" target="_blank" rel="noopener" data-cat="keji" data-summary="谷歌此前曾表示，人工智能与搜索的整合过于紧密，以至于学校无法在不失去搜索访问权限的情况下禁用人工智能功能。" data-title="Google will let schools switch off AI in Search after $1B FTC settlement" data-date="12-17 01:39" data-source="TechCrunch">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
      </div>
      <p class="hero-sub-title">在与联邦贸易委员会达成10亿美元和解后，谷歌将允许学校在搜索中关闭人工智能功能</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/football/live-blog/11661/13593363/man-city-charges-latest-live-updates-appeal-news-and-reaction-after-guilty-verdict-from-independent-commission" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Burnham speaks to Man City chairman at G20 Summit" data-title="Burnham speaks to Man City chairman at G20 Summit" data-date="12-17 02:03" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">Burnham speaks to Man City chairman at G20 Summit</p>
    </a>
    <a class="hero-sub-card" href="https://techcrunch.com/2026/12/16/cognition-acquires-zellic-its-second-cyber-acquisition-in-as-many-months/" target="_blank" rel="noopener" data-cat="zonghe" data-summary="AI编码代理Devin的制造商收购了另一家初创公司，以拓展其网络安全产品。" data-title="Cognition acquires Zellic, its second cyber acquisition in as many months" data-date="12-17 02:00" data-source="TechCrunch">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
      </div>
      <p class="hero-sub-title">Cognition 收购 Zellic，这是其在短短几个月内的第二次网络安全收购</p>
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
        <a class="news-item" href="https://www.nytimes.com/2026/12/16/us/politics/supreme-court-e-jean-carroll-trump.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="The case could serve as a major test of whether the president can be shielded from liability for actions taken in office." data-title="Justices to Hear Appeal of Verdict Against Trump for Defaming E. Jean Carroll" data-date="12-17 01:32" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-17 01:32</span>
          <span class="news-item-title">Justices to Hear Appeal of Verdict Against Trump for Defaming E. Jean Carroll</span>
          <span class="news-value-point">💡 The case could serve as a major test of whether the president can be shi…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-17/10750065.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="新华社曼谷12月16日电(记者常天童 刘杨)12月16日，习近平主席特使、国务委员谌贻琴在曼谷出席泰国诗丽吉王太后葬礼仪式。" data-title="习近平主席特使、国务委员谌贻琴出席泰国诗丽吉王太后葬礼仪式" data-date="12-17 00:30" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-17 00:30</span>
          <span class="news-item-title">习近平主席特使、国务委员谌贻琴出席泰国诗丽吉王太后葬礼仪式</span>
          <span class="news-value-point">💡 新华社曼谷12月16日电(记者常天童 刘杨)12月16日，习近平主席特使、国务委员谌贻琴在曼谷出席泰国诗丽吉王太后葬礼仪式</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-17/10750062.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="当地时间12月16日上午，国家主席习近平结束出席二十国集团领导人第二十一次峰会，离开迈阿密返回北京。" data-title="新华图讯丨习近平圆满结束出席二十国集团领导人第二十一次峰会" data-date="12-17 00:29" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-17 00:29</span>
          <span class="news-item-title">新华图讯丨习近平圆满结束出席二十国集团领导人第二十一次峰会</span>
          <span class="news-value-point">💡 当地时间12月16日上午，国家主席习近平结束出席二十国集团领导人第二十一次峰会，离开迈阿密返回北京</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-17/10750061.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="新华社美国迈阿密12月16日电 运筹帷幄谋大势 自信从容显担当——中共中央政治局委员、外交部长王毅谈习近平主席赴美国出席二十国集团领导人第二十一次峰会" data-title="运筹帷幄谋大势 自信从容显担当——中共中央政治局委员、外交部长王毅谈习近平主席赴美国出席二十国集团领导人第二十一次峰会" data-date="12-17 00:27" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-17 00:27</span>
          <span class="news-item-title">运筹帷幄谋大势 自信从容显担当——中共中央政治局委员、外交部长王毅谈习近平主席赴美国出席二十国集团领导人第二十一次峰会</span>
          <span class="news-value-point">💡 新华社美国迈阿密12月16日电 运筹帷幄谋大势 自信从容显担当——中共中央政治局委员、外交部长王毅谈习近平主席赴美国出席二十国集团领导人第二十一…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-17/10750064.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社美国迈阿密12月16日电 (记者 郭金超 黄钰钦 谢雁冰)当地时间12月16日上午，中国国家主席习近平结束出席二十国集团领导人第二十一次峰会，离开迈阿密返回北京。" data-title="习近平圆满结束出席二十国集团领导人第二十一次峰会" data-date="12-17 00:22" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-17 00:22</span>
          <span class="news-item-title">习近平圆满结束出席二十国集团领导人第二十一次峰会</span>
          <span class="news-value-point">💡 中新社美国迈阿密12月16日电 (记者 郭金超 黄钰钦 谢雁冰)当地时间12月16日上午，中国国家主席习近平结束出席二十国集团领导人第二十一次峰…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-17/10750063.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京12月17日电 (记者 孙自法)为适应复杂多变的光照环境，光合生物进化出“能量溢出”这一重要的光适应机制，但其背后的科学原理长期悬而未决，一直以来备受学界关注。" data-title="光合生物如何“随机应变”复杂光环境？光系统精细结构解析揭示机制" data-date="12-17 00:03" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-17 00:03</span>
          <span class="news-item-title">光合生物如何“随机应变”复杂光环境？光系统精细结构解析揭示机制</span>
          <span class="news-value-point">💡 中新网北京12月17日电 (记者 孙自法)为适应复杂多变的光照环境，光合生物进化出“能量溢出”这一重要的光适应机制，但其背后的科学原理长期悬而未…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-16/10750059.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月16日电 (朱贺 徐雪莹 金志成)多位大陆学者16日接受中新社采访时表示，今年以来，在中方申明“台湾问题是中美关系中最重要的问题”基础上，美国总统特朗普不支持民进党当局及其“台独”想法和举动的信号更加明确。" data-title="学者：特朗普不支持民进党当局及其“台独”冒险 信号更加明确" data-date="12-16 23:09" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-16 23:09</span>
          <span class="news-item-title">学者：特朗普不支持民进党当局及其“台独”冒险 信号更加明确</span>
          <span class="news-value-point">💡 中新社北京12月16日电 (朱贺 徐雪莹 金志成)多位大陆学者16日接受中新社采访时表示，今年以来，在中方申明“台湾问题是中美关系中最重要的问题…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-16/10750060.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="新华社美国迈阿密12月16日电(记者宿亮)当地时间12月16日上午，国家主席习近平结束出席二十国集团领导人第二十一次峰会，离开迈阿密返回北京。" data-title="习近平圆满结束出席二十国集团领导人第二十一次峰会" data-date="12-16 23:06" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-16 23:06</span>
          <span class="news-item-title">习近平圆满结束出席二十国集团领导人第二十一次峰会</span>
          <span class="news-value-point">💡 新华社美国迈阿密12月16日电(记者宿亮)当地时间12月16日上午，国家主席习近平结束出席二十国集团领导人第二十一次峰会，离开迈阿密返回北京</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-16/10750055.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月16日电 题：中美元首一年四会，一条主线贯穿始终" data-title="习言道｜中美元首一年四会，一条主线贯穿始终" data-date="12-16 22:17" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-16 22:17</span>
          <span class="news-item-title">习言道｜中美元首一年四会，一条主线贯穿始终</span>
          <span class="news-value-point">💡 中新网12月16日电 题：中美元首一年四会，一条主线贯穿始终</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-16/10750026.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="近日，比利时根特大学东方语言与文化系终身教授巴得胜在接受新华社记者采访时表示，中国传统哲学思想在当代中国话语中的体现日益突出。“和而不同”“互利共赢”等传统智慧，不仅有助于理解当今中国的发展理念，也为各国在尊重差异基础上开展国际协作提供了启示。" data-title="根特大学汉学家：中国传统智慧为国际协作提供启示" data-date="12-16 22:05" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-16 22:05</span>
          <span class="news-item-title">根特大学汉学家：中国传统智慧为国际协作提供启示</span>
          <span class="news-value-point">💡 近日，比利时根特大学东方语言与文化系终身教授巴得胜在接受新华社记者采访时表示，中国传统哲学思想在当代中国话语中的体现日益突出</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-16/10750048.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月16日电 萨那消息：当地时间16日，也门胡塞武装控制的马西拉电视台报道说，胡塞武装卫生部门表示，也门中部安置贝都因部落居民的帐篷区遭袭，造成13人死亡。" data-title="胡塞武装称也门一营地遭袭致13人死亡" data-date="12-16 21:54" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-16 21:54</span>
          <span class="news-item-title">胡塞武装称也门一营地遭袭致13人死亡</span>
          <span class="news-value-point">💡 中新社北京12月16日电 萨那消息：当地时间16日，也门胡塞武装控制的马西拉电视台报道说，胡塞武装卫生部门表示，也门中部安置贝都因部落居民的帐篷…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-16/10750024.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="日本政府计划于本月完成修订“安保三文件”，受到日本国内以及国际社会的关注。其中，是否坚持“无核三原则”更成为关注的焦点。" data-title="日本推进修订“安保三文件” 多方反对松动“无核三原则”" data-date="12-16 21:26" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-16 21:26</span>
          <span class="news-item-title">日本推进修订“安保三文件” 多方反对松动“无核三原则”</span>
          <span class="news-value-point">💡 日本政府计划于本月完成修订“安保三文件”，受到日本国内以及国际社会的关注</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-16/10750007.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="当地时间15日，二十国集团(G20)领导人峰会在美国佛罗里达州迈阿密闭幕，但日本首相高市早苗在会议期间的一些举动，却在日本舆论场引发对其“低存在感”和外交能力的担忧。" data-title="高市早苗G20峰会争议不断：6个鞠躬被批作秀，仪态失当遭日本网友吐槽" data-date="12-16 21:14" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-16 21:14</span>
          <span class="news-item-title">高市早苗G20峰会争议不断：6个鞠躬被批作秀，仪态失当遭日本网友吐槽</span>
          <span class="news-value-point">💡 当地时间15日，二十国集团(G20)领导人峰会在美国佛罗里达州迈阿密闭幕，但日本首相高市早苗在会议期间的一些举动，却在日本舆论场引发对其“低存在…</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cr4gn1ye1y85o/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="shizheng" data-summary="美中元首在G20峰会期间展现友好姿态，但并未实现重大突破。分析指出，双方结构性分歧难解，关系前景仍充满不确定性。" data-title="G20峰会后美中关系走向何方？学者：不要抱有过多幻想" data-date="12-16 19:36" data-source="BBC">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-16 19:36</span>
          <span class="news-item-title">G20峰会后美中关系走向何方？学者：不要抱有过多幻想</span>
          <span class="news-value-point">💡 美中元首在G20峰会期间展现友好姿态，但并未实现重大突破</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-16/10749856.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社首尔12月16日电 (记者 金旭)韩国国家数据处16日发布相关数据显示，韩国11月就业人数为2913.9万人，同比增加9.4万人，就业人数同比增幅收窄至9万人区间，创下5个月来最低水平。" data-title="韩国11月就业人数增幅创5个月来新低" data-date="12-16 18:05" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-16 18:05</span>
          <span class="news-item-title">韩国11月就业人数增幅创5个月来新低</span>
          <span class="news-value-point">💡 中新社首尔12月16日电 (记者 金旭)韩国国家数据处16日发布相关数据显示，韩国11月就业人数为2913.9万人，同比增加9.4万人，就业人数…</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://techcrunch.com/2026/12/16/google-will-let-schools-switch-off-ai-in-search-after-1b-ftc-settlement/" target="_blank" rel="noopener" data-cat="keji" data-summary="谷歌此前曾表示，人工智能与搜索的整合过于紧密，以至于学校无法在不失去搜索访问权限的情况下禁用人工智能功能。" data-title="Google will let schools switch off AI in Search after $1B FTC settlement" data-date="12-17 01:39" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-17 01:39</span>
          <span class="news-item-title">在与联邦贸易委员会达成10亿美元和解后，谷歌将允许学校在搜索中关闭人工智能功能</span>
          <span class="news-item-title-en">Google will let schools switch off AI in Search after $1B FTC settlement</span>
          <span class="news-value-point">💡 谷歌此前曾表示，人工智能与搜索的整合过于紧密，以至于学校无法在不失去搜索访问权限的情况下禁用人工智能功能</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/hygon-unveils-290-billion-transistor-ai-accelerator-claims-up-to-70-percent-of-the-performance-of-gb300-at-the-cost-of-efficiency-nvidia-retains-6-49x-performance-per-watt-lead-in-fp4-operations" target="_blank" rel="noopener" data-cat="keji" data-summary="海光宣称，其最新的DCU-4G AI加速器可达到Nvidia GB300 60% - 70%的性能，但功耗仅为3,000W。" data-title="Hygon unveils 290-billion-transistor AI accelerator, claims up to 70% of the performance of GB300 at the cost of efficiency" data-date="12-17 01:37" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-17 01:37</span>
          <span class="news-item-title">海光发布 2900 亿晶体管 AI 加速器，声称以效率为代价，性能可达 GB300 的 70%</span>
          <span class="news-item-title-en">Hygon unveils 290-billion-transistor AI accelerator, claims up to 70% of the performance of GB300 at the cost of efficiency</span>
          <span class="news-value-point">💡 海光宣称，其最新的DCU-4G AI加速器可达到Nvidia GB300 60% - 70%的性能，但功耗仅为3,000W</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/16/business/china-nvidia-ai-chips.html" target="_blank" rel="noopener" data-cat="keji" data-summary="With domestic chip design and manufacture falling short, businesspeople in China lament new U.S. restrictions on exporting chips." data-title="Cut Off From Nvidia, China’s A.I. Companies Fear Becoming ‘Cannon Fodder’" data-date="12-17 00:54" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-17 00:54</span>
          <span class="news-item-title">Cut Off From Nvidia, China’s A.I. Companies Fear Becoming ‘Cannon Fodder’</span>
          <span class="news-value-point">💡 With domestic chip design and manufacture falling short, businesspeople …</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/ai-artificial-intelligence/1057321/openai-ai-agents-chatgpt-thibault-sottiaux-interview" target="_blank" rel="noopener" data-cat="keji" data-summary="自人工智能代理的炒作升温以来，业界已为该技术的发展确定了一个宽松的年度主题：有构思之年、试验之年、部署之年，以及最近的实际应用之年。" data-title="OpenAI thinks AI agents need to get simpler" data-date="12-17 00:33" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-17 00:33</span>
          <span class="news-item-title">OpenAI 认为，人工智能代理需要变得更简单</span>
          <span class="news-item-title-en">OpenAI thinks AI agents need to get simpler</span>
          <span class="news-value-point">💡 自人工智能代理的炒作升温以来，业界已为该技术的发展确定了一个宽松的年度主题：有构思之年、试验之年、部署之年，以及最近的实际应用之年</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/043/183.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 17 日消息，谷歌今日推出前沿网络安全模型 Gemini Titanium，该模型专为网络防御打造，在多项安全基准测试中达到业界领先水平。随着 AI 辅助网络攻击激增，传统防御手段已难以应对自动化攻击代理，Titanium 旨在提供超越通用模型的端到端安全性能。模型定价：输入：每百万 Tokens 6 美元（IT之家注：现汇率约合 40.3 元人民币）输出：每百万 Tokens 30 美元（现汇率约合 201.3 元人民币）Titanium 将通过全新的 Fairwind Beacon 层级提供给获批合作伙伴，该层级是 Fairwind 网络防御项目中治理最严格、安全管控最强的层级，需经过额外审查。核心 Fairwind 层级继续服务于通过审核的企业、应用安全与安全运营中" data-title="谷歌发布 Gemini Titanium 前沿网络安全模型：Chrome 漏洞发现量达竞品 5 倍，实行定向审查准入" data-date="12-17 00:16" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-17 00:16</span>
          <span class="news-item-title">谷歌发布 Gemini Titanium 前沿网络安全模型：Chrome 漏洞发现量达竞品 5 倍，实行定向审查准入</span>
          <span class="news-value-point">💡 IT之家 12 月 17 日消息，谷歌今日推出前沿网络安全模型 Gemini Titanium，该模型专为网络防御打造，在多项安全基准测试中达到…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/gpus/two-stolen-trailers-containing-usd200-million-in-nvidia-chips-recovered-in-california-police-say-investigation-is-ongoing-two-arrested-after-tractor-trailer-reported-on-freeway-pulled-over" target="_blank" rel="noopener" data-cat="keji" data-summary="警方在追踪从安大略省出发的第一辆装满英伟达产品的拖车后，成功将其截获。第二辆同样装满英伟达硬件的拖车后来也被发现。在此次调查中，已有两名男子被捕，警方表示还有更多人" data-title="Two stolen trailers containing $200 million in Nvidia chips recovered in California; police say investigation is ongoing" data-date="12-17 00:03" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-17 00:03</span>
          <span class="news-item-title">加州追回两辆被盗拖车，车内装有价值2亿美元的Nvidia芯片；警方表示正在进行调查</span>
          <span class="news-item-title-en">Two stolen trailers containing $200 million in Nvidia chips recovered in California; police say investigation is ongoing</span>
          <span class="news-value-point">💡 警方在追踪从安大略省出发的第一辆装满英伟达产品的拖车后，成功将其截获</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/dram/apple-to-procure-american-made-memory-from-micron-starting-in-2028-and-beyond-2030-companies-announce-usd8-5-billion-deal" target="_blank" rel="noopener" data-cat="keji" data-summary="美光销售价值数十亿美元的 LPDDR5X 内存，这些内存采用过时的工艺技术制造，用于苹果的调制解调器和其他设备。" data-title="Apple to procure American-made memory from Micron starting in 2028 and beyond 2030" data-date="12-16 23:50" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-16 23:50</span>
          <span class="news-item-title">苹果公司将于2028年起采购美光生产的美国制造内存，并延续至2030年以后</span>
          <span class="news-item-title-en">Apple to procure American-made memory from Micron starting in 2028 and beyond 2030</span>
          <span class="news-value-point">💡 美光销售价值数十亿美元的 LPDDR5X 内存，这些内存采用过时的工艺技术制造，用于苹果的调制解调器和其他设备</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/manufacturing/mexico-exports-feed-us-ai-data-center-boom-27-percent-of-the-companys-exports-are-now-electronics-including-servers-country-just-behind-taiwan-for-us-server-exports" target="_blank" rel="noopener" data-cat="keji" data-summary="目前，墨西哥对美国的出口中，27.5%是“自动数据处理机”——主要包括服务器和其他可用于人工智能数据中心的电子产品。" data-title="Mexico exports feed US AI data center boom" data-date="12-16 23:38" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-16 23:38</span>
          <span class="news-item-title">墨西哥出口为美国人工智能数据中心蓬勃发展提供助力</span>
          <span class="news-item-title-en">Mexico exports feed US AI data center boom</span>
          <span class="news-value-point">💡 目前，墨西哥对美国的出口中，27.5%是“自动数据处理机”——主要包括服务器和其他可用于人工智能数据中心的电子产品</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/043/180.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 16 日消息，据路透社今日援引知情人士消息，OpenAI 寻求在 IPO（首次公开募股）前获得更多信贷支持，但遭到部分银行抵制。两名知情人士透露，OpenAI 近几周已接洽多家银行，希望扩大循环信贷额度。该公司曾在今年 3 月表示，该笔信贷额度已增至 52 亿美元（IT之家注：现汇率约合 348.78 亿元人民币）左右，提供银行包括摩根大通、花旗集团、高盛和摩根士丹利等。部分银行对该计划表达担忧，随着投资者对长距离盈利企业愈发谨慎，这些银行也不愿进一步增加对 OpenAI 的风险敞口。据悉，投资者们一直担心 OpenAI、甲骨文和软银等企业的盈利能力、现金流和债务可持续性。整个秋季，这些担忧重挫了 AI 概念股的价格，抹去了纳指 2026 年以来的全部涨幅。OpenAI、" data-title="消息称 OpenAI 上市前寻求扩大信贷额度，遭部分银行抵制" data-date="12-16 23:32" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-16 23:32</span>
          <span class="news-item-title">消息称 OpenAI 上市前寻求扩大信贷额度，遭部分银行抵制</span>
          <span class="news-value-point">💡 IT之家 12 月 16 日消息，据路透社今日援引知情人士消息，OpenAI 寻求在 IPO（首次公开募股）前获得更多信贷支持，但遭到部分银行抵…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/nvidia-shield-2-running-android-16-with-4gb-of-ram-leaked-in-open-source-youtube-code-github-commit-suggests-developers-are-already-testing-the-product" target="_blank" rel="noopener" data-cat="keji" data-summary="官方 YouTube Cobalt 项目的一个 GitHub 拉取请求明确提到了 Nvidia Shield 2，其中包括一个新的代号 darcy_nova。" data-title="Nvidia Shield 2 running Android 16 with 4GB of RAM leaked in open" data-date="12-16 23:26" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-16 23:26</span>
          <span class="news-item-title">搭载Android 16、配备4GB RAM的Nvidia Shield 2信息被泄露</span>
          <span class="news-item-title-en">Nvidia Shield 2 running Android 16 with 4GB of RAM leaked in open</span>
          <span class="news-value-point">💡 官方 YouTube Cobalt 项目的一个 GitHub 拉取请求明确提到了 Nvidia Shield 2，其中包括一个新的代号 darc…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/16/nyregion/nvidia-investigation-jensen-huang-ai-attorney-general.html" target="_blank" rel="noopener" data-cat="keji" data-summary="The office of Letitia James is examining what the company’s board knew of its chief executive’s relationship with a businesswoman connected to the Chinese government." data-title="New York’s Attorney General Opens Investigation Into Nvidia" data-date="12-16 23:20" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-16 23:20</span>
          <span class="news-item-title">New York’s Attorney General Opens Investigation Into Nvidia</span>
          <span class="news-value-point">💡 The office of Letitia James is examining what the company’s board knew o…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/043/166.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 16 日消息，据科技媒体 Android Authority 报道，谷歌有望在 Android 18 系统中，向第三方 AI 助手开放更多系统级权限，让 OpenAI、Anthropic 等竞争对手也能用上 Gemini 目前独享的一些特性。该媒体在分析 Android 18 Beta 1 系统代码时，发现了两个尚未启用的系统角色：“默认屏幕捕获应用”“AI 助手”。前者工作方式类似谷歌的“圈选搜索”，允许用户选中屏幕上的部分内容并发送至指定应用。后者允许多个应用同时获得多个权限，包含在其他应用上层显示内容、读取助手搜索数据等。同时，谷歌或将为“默认数字助理”新增两项权限，未来第三方 AI 助手有望支持自定义语音唤醒词，并通过 Computer Control 功能代替用" data-title="谷歌 Android 18 系统有望向第三方 AI 助手开放“圈选搜索”、应用控制等功能" data-date="12-16 23:16" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-16 23:16</span>
          <span class="news-item-title">谷歌 Android 18 系统有望向第三方 AI 助手开放“圈选搜索”、应用控制等功能</span>
          <span class="news-value-point">💡 IT之家 12 月 16 日消息，据科技媒体 Android Authority 报道，谷歌有望在 Android 18 系统中，向第三方 AI…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/043/164.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 16 日消息，据科技媒体 TechSpot 今天报道，之前做比特币矿机的 Superheat 公司，现在拿出了最新产品 Superheat I2C，宣传标语为“和你的数据中心一起洗澡”（Shower with Your Data Center）。据介绍，这款产品内置 16 核 32 线程的 AMD 锐龙 9 9950X3D 处理器、128GB DDR5-6000 内存和两张 RTX 4090 显卡，并配备 6.5TB PCIe 4.0 NVMe SSD，额定功率 4200W。用户可以在这台设备端侧运行 AI 模型，也可以使用 Superheat 的平台出租算力。这款设备会将两张 RTX 4090 产生的热量，通过液冷输送至热交换器，加热 50 加仑（约合 189 升）水箱" data-title="Superheat 推出月租 799 美元的“热水器”：内置两块 RTX 4090" data-date="12-16 23:01" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-16 23:01</span>
          <span class="news-item-title">Superheat 推出月租 799 美元的“热水器”：内置两块 RTX 4090</span>
          <span class="news-value-point">💡 IT之家 12 月 16 日消息，据科技媒体 TechSpot 今天报道，之前做比特币矿机的 Superheat 公司，现在拿出了最新产品 Su…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/developers-build-an-open-source-os-that-runs-ai-agents-inside-an-nvidia-gpu-gcpu-ditches-cpu-round-trips-to-run-bash-git-and-python-in-vram-claims-sandboxes-130x-faster-than-on-a-cpu" target="_blank" rel="noopener" data-cat="keji" data-summary="Generated Computers 的开源 GCPU 在 Nvidia GPU 中（而非 CPU 中）运行 AI 代理、其工具及其文件。" data-title="Developers build an open-source OS that runs AI agents inside an Nvidia GPU" data-date="12-16 23:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-16 23:00</span>
          <span class="news-item-title">开发人员构建了一个开源操作系统，在Nvidia GPU中运行AI代理</span>
          <span class="news-item-title-en">Developers build an open-source OS that runs AI agents inside an Nvidia GPU</span>
          <span class="news-value-point">💡 Generated Computers 的开源 GCPU 在 Nvidia GPU 中（而非 CPU 中）运行 AI 代理、其工具及其文件</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/tech/1057430/nvidia-chip-theft-california" target="_blank" rel="noopener" data-cat="keji" data-summary="The Fontana, California police department says that after tracking down a stolen tractor-trailer full of Nvidia chips last week as the driver fled on the freeway, it&#39;s now located a second stolen truckload of chips in Palmdale, California. Altogether they&#39;re said to be worth over $200 million at retail. However, the reports didn&#39;t specify what […]" data-title="Over $200 million of stolen Nvidia chips recovered from cargo heist" data-date="12-16 22:59" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-16 22:59</span>
          <span class="news-item-title">Over $200 million of stolen Nvidia chips recovered from cargo heist</span>
          <span class="news-value-point">💡 The Fontana, California police department says that after tracking down …</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">9 条</span>
    </div>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13593363/man-city-charges-latest-live-updates-appeal-news-and-reaction-after-guilty-verdict-from-independent-commission" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Burnham speaks to Man City chairman at G20 Summit" data-title="Burnham speaks to Man City chairman at G20 Summit" data-date="12-17 02:03" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-17 02:03</span>
          <span class="news-item-title">Burnham speaks to Man City chairman at G20 Summit</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13624523/matheus-cunha-confidence-issues-behind-man-utds-nightmare-season-but-we-can-win-at-arsenal" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Manchester United forward Matheus Cunha believes self-doubt is behind the club&#39;s nightmare season but insists they are &quot;completely capable&quot; of upsetting Premier League leaders Arsenal at the Emirates on Sunday." data-title="Cunha: Mindset is holding Man Utd back - but we can beat Arsenal" data-date="12-17 00:20" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-17 00:20</span>
          <span class="news-item-title">Cunha: Mindset is holding Man Utd back - but we can beat Arsenal</span>
          <span class="news-value-point">💡 Manchester United forward Matheus Cunha believes self-doubt is behind th…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13624523/matheus-cunha-confidence-issues-behind-man-utds-nightmare-season-but-we-can-win-at-arsenal" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Manchester United forward Matheus Cunha believes self-doubt is behind the club&#39;s nightmare season but insists they are &quot;completely capable&quot; of upsetting Premier League leaders Arsenal at the Emirates on Sunday." data-title="Cunha: Mindset is holding Man Utd back - but we can beat Arsenal" data-date="12-17 00:20" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-17 00:20</span>
          <span class="news-item-title">Cunha: Mindset is holding Man Utd back - but we can beat Arsenal</span>
          <span class="news-value-point">💡 Manchester United forward Matheus Cunha believes self-doubt is behind th…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13624476/man-utd-transfer-news-lewis-hall-and-antonee-robinson-among-january-targets-but-not-florin-balogun" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Manchester United are targeting either Lewis Hall or Antonee Robinson in January as they look to address their left-back problems, but face a battle to land either player, with Newcastle United and Fulham reluctant to sell, Sky Sports News has been told." data-title="Hall and Robinson among Man Utd January targets but not Balogun" data-date="12-16 22:45" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-16 22:45</span>
          <span class="news-item-title">Hall and Robinson among Man Utd January targets but not Balogun</span>
          <span class="news-value-point">💡 Manchester United are targeting either Lewis Hall or Antonee Robinson in…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13624483/liverpool-transfer-news-club-interested-in-monaco-midfielder-lamine-camara-ahead-of-january-window" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Liverpool are interested in Monaco midfielder Lamine Camara and will consider making a move in January." data-title="Liverpool eye Monaco midfielder previously targeted by Chelsea" data-date="12-16 22:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-16 22:00</span>
          <span class="news-item-title">Liverpool eye Monaco midfielder previously targeted by Chelsea</span>
          <span class="news-value-point">💡 Liverpool are interested in Monaco midfielder Lamine Camara and will con…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13624035/how-the-premier-league-became-more-competitive-and-less-predictable-as-upsets-reign-and-underdogs-flourish" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="One of the lessons of this Premier League season is to expect the unexpected. The top two positions may be occupied by Arsenal and Manchester City. But that&#39;s where the predictability ends." data-title="Expect the unexpected: Why the Premier League has become so unpredictable" data-date="12-16 21:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-16 21:30</span>
          <span class="news-item-title">Expect the unexpected: Why the Premier League has become so unpredictable</span>
          <span class="news-value-point">💡 One of the lessons of this Premier League season is to expect the unexpe…</span>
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
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13624377/arsenals-jurrien-timber-signs-new-contract-as-defender-commits-to-deal-until-2031-with-gunners" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Jurrien Timber has committed to a new Arsenal contract until 2031." data-title="&#39;We&#39;re not at our top yet&#39; - Timber signs new Arsenal contract" data-date="12-16 18:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-16 18:00</span>
          <span class="news-item-title">'We're not at our top yet' - Timber signs new Arsenal contract</span>
          <span class="news-value-point">💡 Jurrien Timber has committed to a new Arsenal contract until 2031.</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://techcrunch.com/2026/12/16/cognition-acquires-zellic-its-second-cyber-acquisition-in-as-many-months/" target="_blank" rel="noopener" data-cat="zonghe" data-summary="AI编码代理Devin的制造商收购了另一家初创公司，以拓展其网络安全产品。" data-title="Cognition acquires Zellic, its second cyber acquisition in as many months" data-date="12-17 02:00" data-source="TechCrunch">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-17 02:00</span>
          <span class="news-item-title">Cognition 收购 Zellic，这是其在短短几个月内的第二次网络安全收购</span>
          <span class="news-item-title-en">Cognition acquires Zellic, its second cyber acquisition in as many months</span>
          <span class="news-value-point">💡 AI编码代理Devin的制造商收购了另一家初创公司，以拓展其网络安全产品</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/column/1057587/optimizer-meta-apple-health-app" target="_blank" rel="noopener" data-cat="zonghe" data-summary="本期是《Optimizer》，这是由The Verge高级评论员Victoria Song撰写的周报，旨在剖析和讨论那些宣称将改变您生活的最新小玩意和灵丹妙药。这是2026年的最后一期Optimizer。我们将带着特别版回归。" data-title="Even Apple can’t make ‘health age’ a good idea" data-date="12-17 02:00" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-17 02:00</span>
          <span class="news-item-title">即使是苹果也无法让“健康年龄”成为一个好主意</span>
          <span class="news-item-title-en">Even Apple can’t make ‘health age’ a good idea</span>
          <span class="news-value-point">💡 本期是《Optimizer》，这是由The Verge高级评论员Victoria Song撰写的周报，旨在剖析和讨论那些宣称将改变您生活的最新小…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/f1/live-blog/12040/12466779/f1-news-rumours-and-gossip-formula-1-latest-updates-on-teams-driver-transfer-market-and-contracts" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Ferrari announce 2027 car launch date and name" data-title="Ferrari announce 2027 car launch date and name" data-date="12-17 01:41" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-17 01:41</span>
          <span class="news-item-title">Ferrari announce 2027 car launch date and name</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/gadgets/1056581/best-christmas-gifts-on-sale-last-minute-holiday-deals-2026" target="_blank" rel="noopener" data-cat="zonghe" data-summary="圣诞节即将到来，黑色星期五已经过去，您可能认为自己错过了以优惠价格购买节日礼物的机会。幸运的是，事实并非如此。我们许多最喜爱的礼物现在正在享受大幅折扣，而且" data-title="Here are our favorite on-sale gifts that will arrive in time for Christmas" data-date="12-17 01:26" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-17 01:26</span>
          <span class="news-item-title">以下是我们最喜爱的特价礼品，它们将及时送达，赶上圣诞节。</span>
          <span class="news-item-title-en">Here are our favorite on-sale gifts that will arrive in time for Christmas</span>
          <span class="news-value-point">💡 圣诞节即将到来，黑色星期五已经过去，您可能认为自己错过了以优惠价格购买节日礼物的机会</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/16/us/politics/supreme-court-high-capacity-gun-magazines.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="The justices are separately considering whether state and local bans on AR-15-style rifles conflict with the Second Amendment." data-title="Supreme Court Will Review Bans on High-Capacity Gun Magazines" data-date="12-17 01:13" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-17 01:13</span>
          <span class="news-item-title">Supreme Court Will Review Bans on High-Capacity Gun Magazines</span>
          <span class="news-value-point">💡 The justices are separately considering whether state and local bans on …</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/darts/live-blog/12040/13623759/world-darts-championship-kevin-doets-josh-rock-raymond-van-barneveld-luke-humphries-all-in-first-round-action-at-alexandra-palace" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Gawlas celebrates Rock scalp: &#39;We have had a lot of upsets here!&#39;" data-title="Gawlas celebrates Rock scalp: &#39;We have had a lot of upsets here!&#39;" data-date="12-17 01:00" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-17 01:00</span>
          <span class="news-item-title">Gawlas celebrates Rock scalp: 'We have had a lot of upsets here!'</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/darts/news/12040/13624526/world-darts-championship-josh-rock-suffers-shock-early-exit-to-adam-gawlas-at-alexandra-palace-after-kevin-doets-wins" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Josh Rock&#39;s torrid second half of the year continued after a shock 3-1 defeat to Adam Gawlas and first-round exit at the World Darts Championship." data-title="Rock stunned by Gawlas in shock Ally Pally exit" data-date="12-17 00:30" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-17 00:30</span>
          <span class="news-item-title">Rock stunned by Gawlas in shock Ally Pally exit</span>
          <span class="news-value-point">💡 Josh Rock's torrid second half of the year continued after a shock 3-1 d…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/watch/video/13624524/world-darts-championship-josh-rock-lands-no-look-180-before-sinking-140-checkout" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Josh Rock lands a NO-LOOK 180 before sinking a 140 checkout!" data-title="Rock lands NO-LOOK 180 before sinking 140 checkout!" data-date="12-17 00:21" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-17 00:21</span>
          <span class="news-item-title">Rock lands NO-LOOK 180 before sinking 140 checkout!</span>
          <span class="news-value-point">💡 Josh Rock lands a NO-LOOK 180 before sinking a 140 checkout!</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/darts/news/12040/13622245/world-darts-championship-2027-schedule-fixtures-results-and-order-of-play-from-alexandra-palace-as-luke-littler-defends-title" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Latest fixtures, results and day-by-day schedule at the 2026/27 World Darts Championship, live from the Alexandra Palace on Sky Sports Darts." data-title="World Darts Championship schedule: Humphries, RvB in action on Wednesday" data-date="12-17 00:20" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-17 00:20</span>
          <span class="news-item-title">World Darts Championship schedule: Humphries, RvB in action on Wednesday</span>
          <span class="news-value-point">💡 Latest fixtures, results and day-by-day schedule at the 2026/27 World Da…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/16/technology/personaltech/passwords-digital-security-tips.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="You can’t prevent data breaches, but you can try to limit your exposure." data-title="How to Protect Your Private Information From Hackers" data-date="12-17 00:11" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-17 00:11</span>
          <span class="news-item-title">How to Protect Your Private Information From Hackers</span>
          <span class="news-value-point">💡 You can’t prevent data breaches, but you can try to limit your exposure.</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/monitors/gaming-monitors/viewsonic-vx2726-27-inch-240-hz-gaming-monitor-review" target="_blank" rel="noopener" data-cat="zonghe" data-summary="ViewSonic 的 VX2726 以游戏鼠标的价格提供了令人印象深刻的性能。这是一款 27 英寸 IPS 面板，具有 FHD 分辨率、240 Hz 刷新率、Adaptive-Sync 和 HDR10。" data-title="ViewSonic VX2726 27-inch 240 Hz gaming monitor review: Tremendous bang for your buck" data-date="12-17 00:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-17 00:00</span>
          <span class="news-item-title">ViewSonic VX2726 27英寸240 Hz电竞显示器评测：物超所值</span>
          <span class="news-item-title-en">ViewSonic VX2726 27-inch 240 Hz gaming monitor review: Tremendous bang for your buck</span>
          <span class="news-value-point">💡 ViewSonic 的 VX2726 以游戏鼠标的价格提供了令人印象深刻的性能</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/tech/1056978/8bitdo-retro-68he-gaming-keyboard-magnetic-switch-machined-aluminum" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Following Tuesday&#39;s debut of its Riviera keyboard and mouse inspired by Buick models from the 1950s, 8BitDo announced another keyboard today that draws its inspiration from retro hardware that&#39;s not quite as old. The Retro 68HE Gaming Keyboard features a CNC-machined aluminum alloy case and dye-sublimated PBT keycaps with a shiny metallic finish. A" data-title="8BitDo’s new aluminum keyboard is a shiny tribute to the Nintendo GameCube" data-date="12-17 00:00" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-17 00:00</span>
          <span class="news-item-title">8BitDo的新款铝合金键盘是对任天堂GameCube的致敬之作</span>
          <span class="news-item-title-en">8BitDo’s new aluminum keyboard is a shiny tribute to the Nintendo GameCube</span>
          <span class="news-value-point">💡 Following Tuesday's debut of its Riviera keyboard and mouse inspired by …</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-16/10750058.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网杭州12月16日电(记者 上官云)15日下午，2026中国新媒体大会“智媒·未来”技术应用论坛在杭州举行。该论坛聚焦流程重塑、创意激活、能力拓展三大核心维度，探讨AI如何成为媒体进化的动能。" data-title="AI如何成为媒体进化动能？这场论坛输出可复制实践路径" data-date="12-16 23:53" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-16 23:53</span>
          <span class="news-item-title">AI如何成为媒体进化动能？这场论坛输出可复制实践路径</span>
          <span class="news-value-point">💡 中新网杭州12月16日电(记者 上官云)15日下午，2026中国新媒体大会“智媒·未来”技术应用论坛在杭州举行</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/16/meta-adds-teen-safety-features-including-15-minute-break-reminders-after-18b-settlement/" target="_blank" rel="noopener" data-cat="zonghe" data-summary="从明年开始，Meta还将限制青少年在Instagram和Facebook上的使用时间为两小时。" data-title="Meta adds teen safety features, including 15-minute break reminders, after $18B settlement" data-date="12-16 23:34" data-source="TechCrunch">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-16 23:34</span>
          <span class="news-item-title">在支付180亿美元和解金后，Meta增加了青少年安全功能，包括15分钟休息提醒。</span>
          <span class="news-item-title-en">Meta adds teen safety features, including 15-minute break reminders, after $18B settlement</span>
          <span class="news-value-point">💡 从明年开始，Meta还将限制青少年在Instagram和Facebook上的使用时间为两小时</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/043/167.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 16 日消息，飞牛宣布推出全新六盘位 NAS 新品 EVO6 PRO，具体价格将于 12 月 18 日 16:00 开售时公布。该产品提供 AMD 与 Intel 两种计算平台版本，分别搭载 R7 H255 和 i5-13500H 处理器。AMD 版本配备 Radeon 780M 核显，Intel 版本还支持 Quick Sync 媒体加速。IT之家注意到，其整机采用 285W 内置电源和双风扇散热设计，用于为多块硬盘供电并维持长时间运行时的散热。商品页面显示，除了 AMD 与 Intel 两种平台版本外，该机还提供 16GB 内存和 32GB 内存两种配置，默认搭载 128GB 系统盘，提供 6 个机械硬盘位和 4 个固态硬盘位，配备万兆网口。京东飞牛 nas 主机六盘" data-title="飞牛推出 EVO6 PRO 六盘位 NAS：AMD R7 H255、英特尔 i5-13500H 双平台可选，285W 内置电源 + 万兆网口" data-date="12-16 23:16" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-16 23:16</span>
          <span class="news-item-title">飞牛推出 EVO6 PRO 六盘位 NAS：AMD R7 H255、英特尔 i5-13500H 双平台可选，285W 内置电源 + 万兆网口</span>
          <span class="news-value-point">💡 IT之家 12 月 16 日消息，飞牛宣布推出全新六盘位 NAS 新品 EVO6 PRO，具体价格将于 12 月 18 日 16:00 开售时公…</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-17 02:12（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
