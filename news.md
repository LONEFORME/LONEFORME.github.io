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
      <span>2026-12-17 05:17 抓取更新</span>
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
        <span class="channel-count">15</span>
      </button>
      <button class="channel-btn" onclick="filterNewsChannel('zuqiu', this)">
        <span>⚽ 英超与足球风云</span>
        <span class="channel-count">12</span>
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
  <div class="ov-item"><span class="ov-num">7</span><span class="ov-label">独立信源</span></div>
  <div class="ov-item"><span class="ov-num">4</span><span class="ov-label">覆盖频道</span></div>
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">天空体育×16 · 中国新闻网×12</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.nytimes.com/2026/12/16/us/jesus-ochoa-pretti-killing-democrats-immigration.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="在各州和华盛顿新近掌权的民主党人誓言要让特朗普政府对其所说的联邦特工的滥用职权行为负责。" data-title="Murder Charges in Alex Pretti Shooting Signal Democrats’ New Fight on Immigration" data-date="12-17 04:39" data-source="纽约时报">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
        <span class="hero-featured-date">🕒 12-17 04:39</span>
      </div>
      <h2 class="hero-featured-title">亚历克斯·普雷蒂枪击案的谋杀指控标志着民主党在移民问题上的新斗争</h2>
      <div class="hero-featured-title-en">Murder Charges in Alex Pretti Shooting Signal Democrats’ New Fight on Immigration</div>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://techcrunch.com/2026/12/16/state-ags-say-they-dont-need-new-laws-to-rein-in-frontier-ai/" target="_blank" rel="noopener" data-cat="keji" data-summary="四位州总检察长正在援引长期存在的过失、公共妨害和其他法律来阻止潜在的危险前沿人工智能开发，而不是等待立法者通过新的安全立法。" data-title="State AGs say they don’t need new laws to rein in frontier AI" data-date="12-17 04:48" data-source="TechCrunch">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
      </div>
      <p class="hero-sub-title">各州总检察长表示，他们不需要新法律来约束前沿人工智能</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/football/inter-milan-women-vs-arsenal-women/live/578279" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="WCL LIVE! Arsenal 4-0 up, Chelsea and Man City winning and heading to knockouts" data-title="WCL LIVE! Arsenal 4-0 up, Chelsea and Man City winning and heading to knockouts" data-date="12-17 03:00" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">WCL 直播！阿森纳 4-0 领先，切尔西和曼城获胜并晋级淘汰赛</p>
    </a>
    <a class="hero-sub-card" href="https://techcrunch.com/2026/12/16/muse-arrives-on-meta-ai-glasses-in-the-us/" target="_blank" rel="noopener" data-cat="zonghe" data-summary="升级后，佩戴者将能够访问Muse的互联应用程序和服务，在不同设备之间继续对话，并使用自定义唤醒词。" data-title="Muse arrives on Meta AI glasses in the US" data-date="12-17 04:38" data-source="TechCrunch">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
      </div>
      <p class="hero-sub-title">Muse登陆美国Meta AI眼镜</p>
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
        <a class="news-item" href="https://www.nytimes.com/2026/12/16/us/jesus-ochoa-pretti-killing-democrats-immigration.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="在各州和华盛顿新近掌权的民主党人誓言要让特朗普政府对其所说的联邦特工的滥用职权行为负责。" data-title="Murder Charges in Alex Pretti Shooting Signal Democrats’ New Fight on Immigration" data-date="12-17 04:39" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-17 04:39</span>
          <span class="news-item-title">亚历克斯·普雷蒂枪击案的谋杀指控标志着民主党在移民问题上的新斗争</span>
          <span class="news-item-title-en">Murder Charges in Alex Pretti Shooting Signal Democrats’ New Fight on Immigration</span>
          <span class="news-value-point">💡 在各州和华盛顿新近掌权的民主党人誓言要让特朗普政府对其所说的联邦特工的滥用职权行为负责</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/16/us/doj-lawsuit-houston-ice-cooperation-restrictions.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="该诉讼表明，随着民主党在德克萨斯州掌权，特朗普政府将试图阻止对移民执法工作的变动。" data-title="Justice Department Sues Houston Over Limits on ICE Cooperation" data-date="12-17 02:30" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-17 02:30</span>
          <span class="news-item-title">司法部就移民和海关执法局（ICE）合作限制问题起诉休斯敦</span>
          <span class="news-item-title-en">Justice Department Sues Houston Over Limits on ICE Cooperation</span>
          <span class="news-value-point">💡 该诉讼表明，随着民主党在德克萨斯州掌权，特朗普政府将试图阻止对移民执法工作的变动</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/16/us/politics/supreme-court-e-jean-carroll-trump.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="该案可能成为一项重大考验，检验总统是否能免于对其在任期间所采取的行动承担责任。" data-title="Justices to Hear Appeal of Verdict Against Trump for Defaming E. Jean Carroll" data-date="12-17 01:32" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-17 01:32</span>
          <span class="news-item-title">大法官将审理针对特朗普诽谤E.·让·卡罗尔的判决的上诉案</span>
          <span class="news-item-title-en">Justices to Hear Appeal of Verdict Against Trump for Defaming E. Jean Carroll</span>
          <span class="news-value-point">💡 该案可能成为一项重大考验，检验总统是否能免于对其在任期间所采取的行动承担责任</span>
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
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://techcrunch.com/2026/12/16/state-ags-say-they-dont-need-new-laws-to-rein-in-frontier-ai/" target="_blank" rel="noopener" data-cat="keji" data-summary="四位州总检察长正在援引长期存在的过失、公共妨害和其他法律来阻止潜在的危险前沿人工智能开发，而不是等待立法者通过新的安全立法。" data-title="State AGs say they don’t need new laws to rein in frontier AI" data-date="12-17 04:48" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-17 04:48</span>
          <span class="news-item-title">各州总检察长表示，他们不需要新法律来约束前沿人工智能</span>
          <span class="news-item-title-en">State AGs say they don’t need new laws to rein in frontier AI</span>
          <span class="news-value-point">💡 四位州总检察长正在援引长期存在的过失、公共妨害和其他法律来阻止潜在的危险前沿人工智能开发，而不是等待立法者通过新的安全立法</span>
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
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/hygon-unveils-290-billion-transistor-ai-accelerator-claims-up-to-70-percent-of-the-performance-of-gb300-at-the-cost-of-efficiency-nvidia-retains-6-49x-performance-per-watt-lead-in-fp4-operations" target="_blank" rel="noopener" data-cat="keji" data-summary="海光宣称，其最新的DCU-4G AI加速器可达到Nvidia GB300 60% - 70%的性能，但功耗仅为3,000W。" data-title="Hygon unveils 290-billion-transistor AI accelerator, claims up to 70% of the performance of GB300 at the cost of efficiency" data-date="12-17 01:37" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-17 01:37</span>
          <span class="news-item-title">海光发布 2900 亿晶体管 AI 加速器，声称以效率为代价，性能可达 GB300 的 70%</span>
          <span class="news-item-title-en">Hygon unveils 290-billion-transistor AI accelerator, claims up to 70% of the performance of GB300 at the cost of efficiency</span>
          <span class="news-value-point">💡 海光宣称，其最新的DCU-4G AI加速器可达到Nvidia GB300 60% - 70%的性能，但功耗仅为3,000W</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/16/climate/trump-environmental-enforcement-pollution.html" target="_blank" rel="noopener" data-cat="keji" data-summary="政府对被指控违反《清洁空气法》和《清洁水法》等基本环境法的公司提起诉讼的案件要少得多。" data-title="Toxic Gases and Diesel Leaks: Under Trump, Polluters Are Going Unpunished" data-date="12-17 01:32" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-17 01:32</span>
          <span class="news-item-title">有毒气体和柴油泄漏：在特朗普执政期间，污染者逍遥法外</span>
          <span class="news-item-title-en">Toxic Gases and Diesel Leaks: Under Trump, Polluters Are Going Unpunished</span>
          <span class="news-value-point">💡 政府对被指控违反《清洁空气法》和《清洁水法》等基本环境法的公司提起诉讼的案件要少得多</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/16/business/china-nvidia-ai-chips.html" target="_blank" rel="noopener" data-cat="keji" data-summary="由于国内芯片设计和制造能力不足，中国商界人士对美国对芯片出口的新限制感到不满。" data-title="Cut Off From Nvidia, China’s A.I. Companies Fear Becoming ‘Cannon Fodder’" data-date="12-17 00:54" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-17 00:54</span>
          <span class="news-item-title">被英伟达切断供应，中国人工智能公司担心沦为“炮灰”</span>
          <span class="news-item-title-en">Cut Off From Nvidia, China’s A.I. Companies Fear Becoming ‘Cannon Fodder’</span>
          <span class="news-value-point">💡 由于国内芯片设计和制造能力不足，中国商界人士对美国对芯片出口的新限制感到不满</span>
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
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">12 条</span>
    </div>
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
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13624476/man-utd-transfer-news-lewis-hall-and-antonee-robinson-among-january-targets-but-not-florin-balogun" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="据天空体育新闻报道，曼联正瞄准在1月份签下刘易斯·霍尔或安托尼·罗宾逊，以解决左后卫问题，但他们面临着争夺这两名球员的激烈竞争，因为纽卡斯尔联和富勒姆都不愿意出售。" data-title="Hall and Robinson among Man Utd January targets but not Balogun" data-date="12-16 22:45" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-16 22:45</span>
          <span class="news-item-title">曼联1月引援目标包括霍尔和罗宾逊，但不包括巴洛贡</span>
          <span class="news-item-title-en">Hall and Robinson among Man Utd January targets but not Balogun</span>
          <span class="news-value-point">💡 据天空体育新闻报道，曼联正瞄准在1月份签下刘易斯·霍尔或安托尼·罗宾逊，以解决左后卫问题，但他们面临着争夺这两名球员的激烈竞争，因为纽卡斯尔联和…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13624483/liverpool-transfer-news-club-interested-in-monaco-midfielder-lamine-camara-ahead-of-january-window" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="利物浦对摩纳哥中场球员拉明·卡马拉 (Lamine Camara) 感兴趣，并将考虑在 1 月份采取行动。" data-title="Liverpool eye Monaco midfielder previously targeted by Chelsea" data-date="12-16 22:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-16 22:00</span>
          <span class="news-item-title">利物浦盯上此前曾被切尔西看中的摩纳哥中场球员</span>
          <span class="news-item-title-en">Liverpool eye Monaco midfielder previously targeted by Chelsea</span>
          <span class="news-value-point">💡 利物浦对摩纳哥中场球员拉明·卡马拉 (Lamine Camara) 感兴趣，并将考虑在 1 月份采取行动</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13624035/how-the-premier-league-became-more-competitive-and-less-predictable-as-upsets-reign-and-underdogs-flourish" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="本赛季英超的一个教训是，要做好迎接意外的准备。前两名的位置可能由阿森纳和曼城占据。但可预测性到此为止。" data-title="Expect the unexpected: Why the Premier League has become so unpredictable" data-date="12-16 21:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-16 21:30</span>
          <span class="news-item-title">意想不到的事情：为什么英超联赛变得如此难以预测</span>
          <span class="news-item-title-en">Expect the unexpected: Why the Premier League has become so unpredictable</span>
          <span class="news-value-point">💡 本赛季英超的一个教训是，要做好迎接意外的准备</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13624403/newcastle-united-have-revealed-plans-to-explore-building-a-new-world-class-stadium-to-replace-st-james-park" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="纽卡斯尔已宣布计划建造一座新体育场，以取代圣詹姆斯公园球场。" data-title="Newcastle to explore development of new &#39;world" data-date="12-16 20:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-16 20:00</span>
          <span class="news-item-title">纽卡斯尔将探索新“世界”的发展</span>
          <span class="news-item-title-en">Newcastle to explore development of new 'world</span>
          <span class="news-value-point">💡 纽卡斯尔已宣布计划建造一座新体育场，以取代圣詹姆斯公园球场</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025496/newcastle-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Newcastle latest: Have your say as reasons behind new stadium revealed" data-title="Newcastle latest: Have your say as reasons behind new stadium revealed" data-date="12-16 20:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-16 20:00</span>
          <span class="news-item-title">纽卡斯尔最新消息：新球场背后的原因揭晓，欢迎发表您的看法</span>
          <span class="news-item-title-en">Newcastle latest: Have your say as reasons behind new stadium revealed</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13624377/arsenals-jurrien-timber-signs-new-contract-as-defender-commits-to-deal-until-2031-with-gunners" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="尤里恩·廷伯已与阿森纳签下新合同，直至2031年。" data-title="&#39;We&#39;re not at our top yet&#39; - Timber signs new Arsenal contract" data-date="12-16 18:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-16 18:00</span>
          <span class="news-item-title">“我们还没有达到最佳状态”——廷伯与阿森纳签下新合同</span>
          <span class="news-item-title-en">'We're not at our top yet' - Timber signs new Arsenal contract</span>
          <span class="news-value-point">💡 尤里恩·廷伯已与阿森纳签下新合同，直至2031年</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/liverpool-vs-bournemouth/live/579050" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Munoz scores his second as Liverpool go three up on Bournemouth LIVE!" data-title="Munoz scores his second as Liverpool go three up on Bournemouth LIVE!" data-date="12-16 17:31" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-16 17:31</span>
          <span class="news-item-title">穆尼奥斯攻入第二球，利物浦在对阵伯恩茅斯的直播比赛中以三球领先！</span>
          <span class="news-item-title-en">Munoz scores his second as Liverpool go three up on Bournemouth LIVE!</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://techcrunch.com/2026/12/16/muse-arrives-on-meta-ai-glasses-in-the-us/" target="_blank" rel="noopener" data-cat="zonghe" data-summary="升级后，佩戴者将能够访问Muse的互联应用程序和服务，在不同设备之间继续对话，并使用自定义唤醒词。" data-title="Muse arrives on Meta AI glasses in the US" data-date="12-17 04:38" data-source="TechCrunch">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-17 04:38</span>
          <span class="news-item-title">Muse登陆美国Meta AI眼镜</span>
          <span class="news-item-title-en">Muse arrives on Meta AI glasses in the US</span>
          <span class="news-value-point">💡 升级后，佩戴者将能够访问Muse的互联应用程序和服务，在不同设备之间继续对话，并使用自定义唤醒词</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/watch/video/13624598/world-darts-championship-gemma-hayter-stuns-raymond-van-barneveld-with-spectacular-135-checkout" target="_blank" rel="noopener" data-cat="zonghe" data-summary="杰玛·海特尔（Gemma Hayter）以惊艳的135分收官，在第二盘中对阵雷蒙德·范·巴尼维尔德（Raymond van Barneveld）时取得领先。" data-title="&#39;A bolt from the blue!&#39; - Hayter stuns Barney with spectacular 135 checkout" data-date="12-17 04:34" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-17 04:34</span>
          <span class="news-item-title">“晴天霹雳！- 海特以惊艳的135分结镖让巴尼大跌眼镜</span>
          <span class="news-item-title-en">'A bolt from the blue!' - Hayter stuns Barney with spectacular 135 checkout</span>
          <span class="news-value-point">💡 杰玛·海特尔（Gemma Hayter）以惊艳的135分收官，在第二盘中对阵雷蒙德·范·巴尼维尔德（Raymond van Barneveld）…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/gadgets/1057643/baseus-picogo-ar11-power-bank-two-usb-c-cablesdeal-sale" target="_blank" rel="noopener" data-cat="zonghe" data-summary="无论您是想在假期轻装出行，还是想减少日常携带的物品，带内置线缆的便携式充电器都是一款非常实用的配件。即日起至12月31日，黑色款Baseus PicoGo AR11正在以29美元的优惠价格出售。" data-title="This compact 45W power bank with two built-in cables is down to $30" data-date="12-17 04:30" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-17 04:30</span>
          <span class="news-item-title">这款小巧的45W移动电源内置两条充电线，现价仅30美元</span>
          <span class="news-item-title-en">This compact 45W power bank with two built-in cables is down to $30</span>
          <span class="news-value-point">💡 无论您是想在假期轻装出行，还是想减少日常携带的物品，带内置线缆的便携式充电器都是一款非常实用的配件</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/tech/1057759/apple-vision-pro-low-supply" target="_blank" rel="noopener" data-cat="zonghe" data-summary="彭博社报道称，Vision Pro 在苹果几乎所有美国门店都已无法提货，这表明苹果可能正在“缩减规模”，转而将注意力转向智能眼镜。有传言称苹果将推出一款价格更低的版本。" data-title="Apple Vision Pro availability has reportedly dried up at most of Apple’s stores" data-date="12-17 04:21" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-17 04:21</span>
          <span class="news-item-title">据报道，大多数苹果零售店的Apple Vision Pro均已售罄。</span>
          <span class="news-item-title-en">Apple Vision Pro availability has reportedly dried up at most of Apple’s stores</span>
          <span class="news-value-point">💡 彭博社报道称，Vision Pro 在苹果几乎所有美国门店都已无法提货，这表明苹果可能正在“缩减规模”，转而将注意力转向智能眼镜</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/tech/1057600/amazon-alexa-smart-assistant-photos-mobile-app-search" target="_blank" rel="noopener" data-cat="zonghe" data-summary="亚马逊最近推出的Alexa相框的一个最实用功能即将登陆Amazon Photos移动应用。Alexa 将被添加到该应用程序中，因此，您无需手动搜索和整理可能多达数千张的图片，而是可以……" data-title="Alexa is coming to the Amazon Photos app" data-date="12-17 04:06" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-17 04:06</span>
          <span class="news-item-title">Alexa即将上线Amazon Photos应用</span>
          <span class="news-item-title-en">Alexa is coming to the Amazon Photos app</span>
          <span class="news-value-point">💡 亚马逊最近推出的Alexa相框的一个最实用功能即将登陆Amazon Photos移动应用</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/watch/video/13624586/the-masters-rory-mcilroy-relives-retaining-green-jacket-at-augusta" target="_blank" rel="noopener" data-cat="zonghe" data-summary="罗里·麦克罗伊回顾了他在奥古斯塔连续第二年赢得美国名人赛的过程。" data-title="&#39;What took you so long?!&#39; - Rory relives retaining green jacket at Masters" data-date="12-17 03:55" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-17 03:55</span>
          <span class="news-item-title">“你怎么这么久才来？！' - 罗里重温在名人赛上卫冕绿夹克的情景</span>
          <span class="news-item-title-en">'What took you so long?!' - Rory relives retaining green jacket at Masters</span>
          <span class="news-value-point">💡 罗里·麦克罗伊回顾了他在奥古斯塔连续第二年赢得美国名人赛的过程</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/entertainment/1057402/avengers-doomsday-review" target="_blank" rel="noopener" data-cat="zonghe" data-summary="现代超级英雄漫画最令人沮丧的一点在于，它们往往会陷入重复的模式中无法自拔。角色很少会发生真正有意义的变化，他们通常会一次又一次地经历同样的战斗。" data-title="Avengers: Doomsday is the quintessential Marvel disappointment" data-date="12-17 03:45" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-17 03:45</span>
          <span class="news-item-title">《复仇者联盟：末日》是漫威的典型败笔</span>
          <span class="news-item-title-en">Avengers: Doomsday is the quintessential Marvel disappointment</span>
          <span class="news-value-point">💡 现代超级英雄漫画最令人沮丧的一点在于，它们往往会陷入重复的模式中无法自拔</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/watch/video/13624581/world-darts-championship-david-munyua-steals-the-show-with-epic-walk-on" target="_blank" rel="noopener" data-cat="zonghe" data-summary="大卫·穆纽亚（David Munyua）在世界飞镖锦标赛揭幕战中对阵卡雷尔·塞德拉切克（Karel Sedlacek），以一场精彩的开场秀让亚历山德拉宫（Ally Pally）的观众兴奋不已。" data-title="Absolute Cinemunyua! Munyua steals the show with EPIC walk" data-date="12-17 03:37" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-17 03:37</span>
          <span class="news-item-title">绝对的 Cinemunyua！Munyua以史诗般的走秀方式成为全场焦点</span>
          <span class="news-item-title-en">Absolute Cinemunyua! Munyua steals the show with EPIC walk</span>
          <span class="news-value-point">💡 大卫·穆纽亚（David Munyua）在世界飞镖锦标赛揭幕战中对阵卡雷尔·塞德拉切克（Karel Sedlacek），以一场精彩的开场秀让亚历…</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/16/cyera-a-cybersecurity-startup-focused-on-agent-safety-raises-1b/" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Cyera是一家销售软件平台的公司，该平台旨在帮助公司监控和批准代理行为，该公司目前的估值为200亿美元。" data-title="Cyera, a cybersecurity startup focused on agent safety, raises $1B" data-date="12-17 03:13" data-source="TechCrunch">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-17 03:13</span>
          <span class="news-item-title">专注于代理安全的网络安全初创公司Cyera筹集了10亿美元</span>
          <span class="news-item-title-en">Cyera, a cybersecurity startup focused on agent safety, raises $1B</span>
          <span class="news-value-point">💡 Cyera是一家销售软件平台的公司，该平台旨在帮助公司监控和批准代理行为，该公司目前的估值为200亿美元</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/16/us/austin-ice-shooting-assault-guilty-plea-texas.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="检察官称，这名男子在试图逃离交通拦截时，用其汽车的侧视镜撞击了一名警官。" data-title="Man Shot by ICE Agent in Austin Pleads Guilty to Assaulting Officer" data-date="12-17 03:01" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-17 03:01</span>
          <span class="news-item-title">在奥斯汀被移民和海关执法局特工开枪击中的男子对袭击警官的罪行认罪</span>
          <span class="news-item-title-en">Man Shot by ICE Agent in Austin Pleads Guilty to Assaulting Officer</span>
          <span class="news-value-point">💡 检察官称，这名男子在试图逃离交通拦截时，用其汽车的侧视镜撞击了一名警官</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/reviews/691319/best-switch-2-cases" target="_blank" rel="noopener" data-cat="zonghe" data-summary="把辛苦攒钱买来的Switch 2装进保护壳里，您可能会觉得有点难过。对我来说，这是一种解脱。当然，它可能会影响光滑的设计。但使用保护壳让我不再担心游戏机上会积累大量小划痕。" data-title="I tested several cases for the Switch 2 and these are the best" data-date="12-17 02:31" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-17 02:31</span>
          <span class="news-item-title">我测试了多款 Switch 2 保护壳，这些是最好的</span>
          <span class="news-item-title-en">I tested several cases for the Switch 2 and these are the best</span>
          <span class="news-value-point">💡 把辛苦攒钱买来的Switch 2装进保护壳里，您可能会觉得有点难过</span>
        </a>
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
          <span class="news-item-title">法拉利宣布2027年新车发布日期和名称</span>
          <span class="news-item-title-en">Ferrari announce 2027 car launch date and name</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/gadgets/1056581/best-christmas-gifts-on-sale-last-minute-holiday-deals-2026" target="_blank" rel="noopener" data-cat="zonghe" data-summary="圣诞节即将到来，黑色星期五已经过去，您可能认为自己错过了以优惠价格购买节日礼物的机会。幸运的是，事实并非如此。我们许多最喜爱的礼物现在正在享受大幅折扣，而且" data-title="Here are our favorite on-sale gifts that will arrive in time for Christmas" data-date="12-17 01:26" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-17 01:26</span>
          <span class="news-item-title">以下是我们最喜爱的特价礼品，它们将及时送达，赶上圣诞节。</span>
          <span class="news-item-title-en">Here are our favorite on-sale gifts that will arrive in time for Christmas</span>
          <span class="news-value-point">💡 圣诞节即将到来，黑色星期五已经过去，您可能认为自己错过了以优惠价格购买节日礼物的机会</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-17 05:17（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
