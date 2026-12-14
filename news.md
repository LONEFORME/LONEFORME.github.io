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
      <span>2026-12-15 00:28 抓取更新</span>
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
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×20 · 天空体育×13</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.chinanews.com.cn/gn/2026/12-14/10748681.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="新华社美国迈阿密12月14日电 当地时间12月14日上午，国家主席习近平在迈阿密出席二十国集团领导人第二十一次峰会。" data-title="习近平出席二十国集团领导人第二十一次峰会" data-date="12-14 23:58" data-source="中国新闻网">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
        <span class="hero-featured-date">🕒 12-14 23:58</span>
      </div>
      <h2 class="hero-featured-title">习近平出席二十国集团领导人第二十一次峰会</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.ithome.com/1/041/811.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 14 日消息，程序员问答平台 Stack Overflow CEO Prashanth Chandrasekar 今日接受 The Verge 采访，他认为有关 Stack Overflow 正在走向消亡的观点被严重夸大。这名 CEO 表示，Stack Overflow 正在从传统编程问答网站，转型为面向开发者、企业和 AI 系统的知识基础设施。同时，Stack Overflow 已面向 AI 智能体打造 Stack Overflow for Agents 平台，上线仅数周便吸引约 2 万个智能体参与。在该平台上，基于 OpenAI、Anthropic 等公司模型构建的智能体可以相互交流、分享解决问题的经验并验证答案，从而减少重复劳动及 Token 消耗。IT之家注意到，" data-title="程序员问答平台 Stack Overflow CEO 否认自家平台正在消亡，称已为 AI 打造专属编程社区" data-date="12-14 23:43" data-source="IT之家">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-cn">🇨🇳 IT之家</span>
      </div>
      <p class="hero-sub-title">程序员问答平台 Stack Overflow CEO 否认自家平台正在消亡，称已为 AI 打造专属编程社区</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/football/news/12040/13623742/gary-neville-man-citys-guilty-verdict-and-uncertainty-over-potential-sanctions-has-to-be-affecting-enzo-marescas-squad" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Sky Sports&#39; Gary Neville insists Man City players will have been impacted by the current uncertainty surrounding the club." data-title="Gary Neville: Man City players must be affected by guilty verdict" data-date="12-14 23:05" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">Gary Neville: Man City players must be affected by guilty verdict</p>
    </a>
    <a class="hero-sub-card" href="https://www.chinanews.com.cn/sh/2026/12-15/10748683.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="记者从国网甘肃省电力公司获悉，截至14日22时15分，经全力抢修，会宁5.8级地震震区全面恢复供电，安置点等重点区域电力供应保障全部到位。" data-title="甘肃会宁地震震区全面恢复供电" data-date="12-15 00:22" data-source="中国新闻网">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
      </div>
      <p class="hero-sub-title">甘肃会宁地震震区全面恢复供电</p>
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
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-14/10748681.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="新华社美国迈阿密12月14日电 当地时间12月14日上午，国家主席习近平在迈阿密出席二十国集团领导人第二十一次峰会。" data-title="习近平出席二十国集团领导人第二十一次峰会" data-date="12-14 23:58" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-14 23:58</span>
          <span class="news-item-title">习近平出席二十国集团领导人第二十一次峰会</span>
          <span class="news-value-point">💡 新华社美国迈阿密12月14日电 当地时间12月14日上午，国家主席习近平在迈阿密出席二十国集团领导人第二十一次峰会</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-14/10748680.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="新华社快讯：习近平出席二十国集团领导人第二十一次峰会。" data-title="习近平出席二十国集团领导人第二十一次峰会" data-date="12-14 23:35" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-14 23:35</span>
          <span class="news-item-title">习近平出席二十国集团领导人第二十一次峰会</span>
          <span class="news-value-point">💡 新华社快讯：习近平出席二十国集团领导人第二十一次峰会</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-14/10748665.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月14日电 题：抵达迈阿密首日，习近平这两场会见意涵深远" data-title="抵达迈阿密首日，习近平这两场会见意涵深远" data-date="12-14 22:35" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-14 22:35</span>
          <span class="news-item-title">抵达迈阿密首日，习近平这两场会见意涵深远</span>
          <span class="news-value-point">💡 中新社北京12月14日电 题：抵达迈阿密首日，习近平这两场会见意涵深远</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-14/10748593.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="以中国之稳 应世界之变(和音)" data-title="以中国之稳 应世界之变" data-date="12-14 22:32" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-14 22:32</span>
          <span class="news-item-title">以中国之稳 应世界之变</span>
          <span class="news-value-point">💡 以中国之稳 应世界之变(和音)</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-14/10748601.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="新华时评丨推动共同发展、完善全球治理的中国担当" data-title="推动共同发展、完善全球治理的中国担当" data-date="12-14 22:30" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-14 22:30</span>
          <span class="news-item-title">推动共同发展、完善全球治理的中国担当</span>
          <span class="news-value-point">💡 新华时评丨推动共同发展、完善全球治理的中国担当</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-14/10748629.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="当地时间12月13日，国家主席习近平乘专机抵达迈阿密，应美国总统特朗普邀请，出席二十国集团(G20)领导人第二十一次峰会。" data-title="全球洞察｜美国学者：元首外交作用无可替代 期待美中合作惠及世界" data-date="12-14 22:28" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-14 22:28</span>
          <span class="news-item-title">全球洞察｜美国学者：元首外交作用无可替代 期待美中合作惠及世界</span>
          <span class="news-value-point">💡 当地时间12月13日，国家主席习近平乘专机抵达迈阿密，应美国总统特朗普邀请，出席二十国集团(G20)领导人第二十一次峰会</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-14/10748657.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网马尼拉12月14日电 菲律宾海关局14日表示，执法部门近日在马尼拉国际集装箱港查获约1.12吨被当地人称作“沙雾”的冰毒，估值约76亿比索(约合1.2亿美元)，创该局历史上毒品查获数量新高。" data-title="菲律宾海关查获该局史上最大毒品案 缴获1.12吨冰毒" data-date="12-14 21:59" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-14 21:59</span>
          <span class="news-item-title">菲律宾海关查获该局史上最大毒品案 缴获1.12吨冰毒</span>
          <span class="news-value-point">💡 中新网马尼拉12月14日电 菲律宾海关局14日表示，执法部门近日在马尼拉国际集装箱港查获约1.12吨被当地人称作“沙雾”的冰毒，估值约76亿比索…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-14/10748654.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月14日电 当地时间14日，俄罗斯国防部在社交媒体上发布消息称，自2026年12月24日至2027年1月8日期间，将在特别军事行动交火线上停火3次，每次持续2天。" data-title="节日期间实施3次停火 俄罗斯国防部公布停火安排" data-date="12-14 21:50" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-14 21:50</span>
          <span class="news-item-title">节日期间实施3次停火 俄罗斯国防部公布停火安排</span>
          <span class="news-value-point">💡 中新网12月14日电 当地时间14日，俄罗斯国防部在社交媒体上发布消息称，自2026年12月24日至2027年1月8日期间，将在特别军事行动交火…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-14/10748649.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月14日电 据俄罗斯卫星通讯社及俄新社报道，当地时间14日，俄罗斯总统新闻秘书佩斯科夫表示，俄罗斯总统普京将以视频连线方式参加G20峰会。" data-title="克宫证实普京将线上参加G20峰会：“莫斯科时间18时后发表讲话”" data-date="12-14 21:35" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-14 21:35</span>
          <span class="news-item-title">克宫证实普京将线上参加G20峰会：“莫斯科时间18时后发表讲话”</span>
          <span class="news-value-point">💡 中新网12月14日电 据俄罗斯卫星通讯社及俄新社报道，当地时间14日，俄罗斯总统新闻秘书佩斯科夫表示，俄罗斯总统普京将以视频连线方式参加G20峰…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-14/10748648.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="总台记者观察丨日拟修订“安保三文件”草案内容曝光 引发日本各界反对" data-title="日拟修订“安保三文件”草案内容曝光 引发日本各界反对" data-date="12-14 21:35" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-14 21:35</span>
          <span class="news-item-title">日拟修订“安保三文件”草案内容曝光 引发日本各界反对</span>
          <span class="news-value-point">💡 总台记者观察丨日拟修订“安保三文件”草案内容曝光 引发日本各界反对</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-14/10748568.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月14日电 据日本广播协会(NHK)报道，当地时间14日，日本东京江户川区一住宅发生火灾，造成1人死亡。" data-title="日本东京发生火灾致1人死亡 30多辆消防车等赶赴现场" data-date="12-14 20:19" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-14 20:19</span>
          <span class="news-item-title">日本东京发生火灾致1人死亡 30多辆消防车等赶赴现场</span>
          <span class="news-value-point">💡 中新网12月14日电 据日本广播协会(NHK)报道，当地时间14日，日本东京江户川区一住宅发生火灾，造成1人死亡</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-14/10748533.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月14日电 综合消息：伊朗伊斯兰革命卫队14日对位于科威特阿里·萨利姆美军基地的无人机通信中心发动导弹和无人机打击，并强调，伊朗保持对霍尔木兹海峡的管控。" data-title="伊朗打击科威特美军基地   强调保持对霍尔木兹海峡管控" data-date="12-14 19:39" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-14 19:39</span>
          <span class="news-item-title">伊朗打击科威特美军基地   强调保持对霍尔木兹海峡管控</span>
          <span class="news-value-point">💡 中新社北京12月14日电 综合消息：伊朗伊斯兰革命卫队14日对位于科威特阿里·萨利姆美军基地的无人机通信中心发动导弹和无人机打击，并强调，伊朗保…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-14/10748482.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="新华社布宜诺斯艾利斯12月13日电(记者王钟毅)多名阿根廷学者日前就4个中国乡村入选联合国旅游组织“最佳旅游乡村”接受新华社记者采访时表示，发展乡村旅游不仅能促进当地就业和居民增收，也为外国游客深入了解中国文化、自然风貌和社会发展打开了新窗口。" data-title="阿根廷学者：乡村旅游为外国游客了解中国打开新窗口" data-date="12-14 18:30" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-14 18:30</span>
          <span class="news-item-title">阿根廷学者：乡村旅游为外国游客了解中国打开新窗口</span>
          <span class="news-value-point">💡 新华社布宜诺斯艾利斯12月13日电(记者王钟毅)多名阿根廷学者日前就4个中国乡村入选联合国旅游组织“最佳旅游乡村”接受新华社记者采访时表示，发展…</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cqp830jvvnzeo/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="shizheng" data-summary="台北上海城市论坛（双城论坛）将于本周三举行。上海代表团此次共有100人来台，包括上海市副市长卢山，但上海市台办正、副主任均未获准入境，为历年首次没有台办的领导层参与论坛。" data-title="“双城论坛”：蒋万安连任后首次在台北举行  有哪些看点？" data-date="12-14 17:13" data-source="BBC">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-14 17:13</span>
          <span class="news-item-title">“双城论坛”：蒋万安连任后首次在台北举行  有哪些看点？</span>
          <span class="news-value-point">💡 台北上海城市论坛（双城论坛）将于本周三举行</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cjy5xzqy2039o/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="shizheng" data-summary="习近平抵美出席G20，特朗普未亲自接机。白宫提前降低会晤期待，专家分析接待规格及中美关系难有突破的原因。" data-title="习近平抵美出席G20：特朗普未亲自接机，白宫为何降低“习特会”期待？" data-date="12-14 15:16" data-source="BBC">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-14 15:16</span>
          <span class="news-item-title">习近平抵美出席G20：特朗普未亲自接机，白宫为何降低“习特会”期待？</span>
          <span class="news-value-point">💡 习近平抵美出席G20，特朗普未亲自接机</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.ithome.com/1/041/811.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 14 日消息，程序员问答平台 Stack Overflow CEO Prashanth Chandrasekar 今日接受 The Verge 采访，他认为有关 Stack Overflow 正在走向消亡的观点被严重夸大。这名 CEO 表示，Stack Overflow 正在从传统编程问答网站，转型为面向开发者、企业和 AI 系统的知识基础设施。同时，Stack Overflow 已面向 AI 智能体打造 Stack Overflow for Agents 平台，上线仅数周便吸引约 2 万个智能体参与。在该平台上，基于 OpenAI、Anthropic 等公司模型构建的智能体可以相互交流、分享解决问题的经验并验证答案，从而减少重复劳动及 Token 消耗。IT之家注意到，" data-title="程序员问答平台 Stack Overflow CEO 否认自家平台正在消亡，称已为 AI 打造专属编程社区" data-date="12-14 23:43" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-14 23:43</span>
          <span class="news-item-title">程序员问答平台 Stack Overflow CEO 否认自家平台正在消亡，称已为 AI 打造专属编程社区</span>
          <span class="news-value-point">💡 IT之家 12 月 14 日消息，程序员问答平台 Stack Overflow CEO Prashanth Chandrasekar 今日接受 …</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/041/810.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 14 日消息，据科技媒体 TechPower Up 今天报道，英特尔“Arrow Lake”和“Arrow Lake Refresh”处理器在美国亚马逊销量环比大幅增长，从 10 月的 950 颗跃升至 11 月的 6450 颗。据悉，此次增长主要得益于 Arrow Lake Refresh，其中酷睿 Ultra 7 270K Plus 售出 4000 颗，酷睿 Ultra 5 250K Plus 售出 1000 颗。初代 Arrow Lake 的酷睿 Ultra 9 285K 销量则从 10 月的 500 颗增至 1000 颗。另一方面，AMD 处理器的销量仍领先于英特尔，其中表现最突出的是锐龙 7 9800X3D，销量达到 8000 颗，超过了上述三款英特尔处理器的销" data-title="美亚数据：英特尔“Arrow Lake”处理器 11 月销量环比大涨 578.9%" data-date="12-14 23:39" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-14 23:39</span>
          <span class="news-item-title">美亚数据：英特尔“Arrow Lake”处理器 11 月销量环比大涨 578.9%</span>
          <span class="news-value-point">💡 IT之家 12 月 14 日消息，据科技媒体 TechPower Up 今天报道，英特尔“Arrow Lake”和“Arrow Lake Ref…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/tsmc-targets-830x-ai-memory-bandwidth-leap-by-2029-with-3d-stacked-sram-cowos-roadmap-scales-to-24-hbm5e-stacks-on-massive-interposers-over-12-000-mm2" target="_blank" rel="noopener" data-cat="keji" data-summary="Larger CoWoS packages, advanced HBM base dies, and vertically integrated memory enable unprecedented bandwidth for future AI accelerators." data-title="TSMC targets 830x AI memory bandwidth leap by 2029 with 3D" data-date="12-14 23:37" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-14 23:37</span>
          <span class="news-item-title">TSMC targets 830x AI memory bandwidth leap by 2029 with 3D</span>
          <span class="news-value-point">💡 Larger CoWoS packages, advanced HBM base dies, and vertically integrated…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/tech/1055677/meta-project-vellum-book-scanning" target="_blank" rel="noopener" data-cat="keji" data-summary="Meta aimed to avoid book piracy concerns when training its AI models by purchasing millions of physical copies and running them through industrial scanners - potentially destroying them in the process, according to a report from Politico. Internal documents revealed as part of copyright lawsuits against Meta lay out &quot;Project Vellum,&quot; an operation t" data-title="Publishers say Meta planned book-scanning operation to train AI on millions of titles" data-date="12-14 23:27" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-14 23:27</span>
          <span class="news-item-title">Publishers say Meta planned book-scanning operation to train AI on millions of titles</span>
          <span class="news-value-point">💡 Meta aimed to avoid book piracy concerns when training its AI models by …</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/041/809.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 14 日消息，同德（Palit）今日发布旗下首款迷你主机。该产品采用英伟达 RTX Spark 芯片，预装 Windows 11 操作系统，面向开发者、内容创作者、游戏玩家及 AI 爱好者。据IT之家了解，这款迷你主机搭载英伟达 RTX Spark N1X 超级芯片，集成 20 核英伟达 Grace CPU 和 Blackwell 架构的 RTX GPU。FP4 AI 算力最高可达 1 PFLOPS（每秒 1000 万亿次浮点运算），拥有最高 128GB LPDDR5X 统一内存。同时，该产品可通过 LM Studio 或 Ollama 等应用本地部署大模型。得益于对英伟达 CUDA 的原生支持，开发者还可以使用 GPU 加速工具评估受支持的英伟达 Nemotron 模型" data-title="同德推出旗下首款迷你主机：RTX Spark N1X 芯片" data-date="12-14 23:18" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-14 23:18</span>
          <span class="news-item-title">同德推出旗下首款迷你主机：RTX Spark N1X 芯片</span>
          <span class="news-value-point">💡 IT之家 12 月 14 日消息，同德（Palit）今日发布旗下首款迷你主机</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/041/808.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 14 日消息，快手可灵 AI 今晚宣布，可灵视频模型 Kling 4.5 Preview 面向会员开放体验，并向部分企业客户与开发者开放 API 接入，同时支持 MCP 和 CLI 调用。 据介绍，Kling 4.5 Preview 的核心亮点如下：45 秒直出，理解与叙事能力进阶：一次最长生成 45 秒，铺垫、推进、转折都放得下。理解力也更强：16,000 token 的提示词同时安排镜头顺序、画面特征、人物动作和叙事节奏，也能照着执行；没写到的部分，模型会在不跑偏的前提下自己补。有脚本或分镜的企业用户，可用 API 的“精准模式”把自己的提示词能力用满。大场面稳得住，细微情绪演得出：高速运动与大幅动作连贯展开，跟拍、环绕、穿行等复杂运镜保持稳定，让大场面既有冲击力，关" data-title="快手可灵视频模型 Kling 4.5 Preview 发布：45 秒直出、新增样片模式，会员抢先体验" data-date="12-14 23:11" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-14 23:11</span>
          <span class="news-item-title">快手可灵视频模型 Kling 4.5 Preview 发布：45 秒直出、新增样片模式，会员抢先体验</span>
          <span class="news-value-point">💡 IT之家 12 月 14 日消息，快手可灵 AI 今晚宣布，可灵视频模型 Kling 4.5 Preview 面向会员开放体验，并向部分企业客户…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/podcast/1049447/stack-overflow-ceo-prashanth-chandrasekar-ai-coding-agents-claude-code-codex" target="_blank" rel="noopener" data-cat="keji" data-summary="Today, I’m talking with Stack Overflow CEO Prashanth Chandrasekar. It’s Prasanth’s third time on the show, and it’s fair to say our conversations about what Stack Overflow is and who it’s for have been radically different every time. That’s because of AI, of course; agents are now writing an enormous amount of code, and Stack […]" data-title="Stack Overflow’s boss insists it isn’t dying" data-date="12-14 23:00" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-14 23:00</span>
          <span class="news-item-title">Stack Overflow’s boss insists it isn’t dying</span>
          <span class="news-value-point">💡 Today, I’m talking with Stack Overflow CEO Prashanth Chandrasekar. It’s …</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/wikipedia-owner-says-hardware-costs-have-tripled-in-one-year-pushing-usd13-million-ai-bots-and-scrapers-are-putting-a-big-strain-on-its-servers" target="_blank" rel="noopener" data-cat="keji" data-summary="Wikimedia estimates a tripling in hardware costs due to the AI data center craze." data-title="Wikipedia owner says hardware costs have tripled in one year, pushing $13 million" data-date="12-14 22:47" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-14 22:47</span>
          <span class="news-item-title">Wikipedia owner says hardware costs have tripled in one year, pushing $13 million</span>
          <span class="news-value-point">💡 Wikimedia estimates a tripling in hardware costs due to the AI data cent…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/gpus/sapphire-japan-warns-that-amd-radeon-graphics-card-prices-will-get-another-hike-soon-dont-wait-too-long-recommends-the-firms-social-media-team" target="_blank" rel="noopener" data-cat="keji" data-summary="Sapphire Japan has dropped a heavy hint to suggest that its Radeon graphics card prices are set to rise again soon." data-title="Sapphire Japan warns that AMD Radeon graphics card prices will get another hike soon" data-date="12-14 20:26" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-14 20:26</span>
          <span class="news-item-title">Sapphire Japan warns that AMD Radeon graphics card prices will get another hike soon</span>
          <span class="news-value-point">💡 Sapphire Japan has dropped a heavy hint to suggest that its Radeon graph…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/anthropic-ceo-dario-amodei-says-the-risk-of-human-extinction-from-ai-is-actually-much-lower-than-10-percent-but-warns-ai-is-still-unpredictable-claims-rival-tech-leaders-treat-safety-like-a-simple-bug-to-fix-and-calls-for-regulatory-speed-limit" target="_blank" rel="noopener" data-cat="keji" data-summary="In an interview with CBS&#39; 60 Minutes program, Anthropic CEO Dario Amodei shared his belief that AI has a &quot;much lower&quot; than 10% chance of eliminating the human race, but that government regulation needs to be better." data-title="Anthropic CEO Dario Amodei says the risk of human extinction from AI is actually ‘much lower’ than 10%, but warns AI is still unpredictable" data-date="12-14 20:18" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-14 20:18</span>
          <span class="news-item-title">Anthropic CEO Dario Amodei says the risk of human extinction from AI is actually ‘much lower’ than 10%, but warns AI is still unpredictable</span>
          <span class="news-value-point">💡 In an interview with CBS' 60 Minutes program, Anthropic CEO Dario Amodei…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/gpus/devs-open-source-program-lets-nvidia-and-amd-gpus-share-vram-directly-in-one-pc-rtx-3080-and-radeon-rx-6800-xt-train-an-ai-model-20-percent-faster-by-skipping-system-ram-using-vramshare" target="_blank" rel="noopener" data-cat="keji" data-summary="Kamil Skowron’s open-source VRAMShare lets Nvidia and AMD Radeon GPUs in one Linux PC share VRAM directly, skipping system RAM." data-title="Dev&#39;s open-source program lets Nvidia and AMD GPUs share VRAM directly in one PC" data-date="12-14 19:05" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-14 19:05</span>
          <span class="news-item-title">Dev's open-source program lets Nvidia and AMD GPUs share VRAM directly in one PC</span>
          <span class="news-value-point">💡 Kamil Skowron’s open-source VRAMShare lets Nvidia and AMD Radeon GPUs in…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/14/technology/private-market-start-up-ipo.html" target="_blank" rel="noopener" data-cat="keji" data-summary="Privately held start-ups have matured into a major investment arena with trillion-dollar companies like OpenAI. But only the wealthy can access them." data-title="Privately Held Start-Ups Like OpenAI Are Making Investors Rich. Few Can Participate." data-date="12-14 18:01" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-14 18:01</span>
          <span class="news-item-title">Privately Held Start-Ups Like OpenAI Are Making Investors Rich. Few Can Participate.</span>
          <span class="news-value-point">💡 Privately held start-ups have matured into a major investment arena with…</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/517230.html" target="_blank" rel="noopener" data-cat="keji" data-summary="调库侠的尽头是手搓算子" data-title="2万+大学生涌入CANN开源社区搞开发" data-date="12-14 16:29" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-14 16:29</span>
          <span class="news-item-title">2万+大学生涌入CANN开源社区搞开发</span>
          <span class="news-value-point">💡 调库侠的尽头是手搓算子</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/517194.html" target="_blank" rel="noopener" data-cat="keji" data-summary="“智效比”是模型落地的关键" data-title="蚂蚁顾进杰：医疗模型的真正考场不在榜单｜MEET2027" data-date="12-14 15:28" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-14 15:28</span>
          <span class="news-item-title">蚂蚁顾进杰：医疗模型的真正考场不在榜单｜MEET2027</span>
          <span class="news-value-point">💡 “智效比”是模型落地的关键</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/517193.html" target="_blank" rel="noopener" data-cat="keji" data-summary="2026 年 12 月 14 日，百曜科技宣布完成连续两轮融资" data-title="百曜科技半年内完成四轮融资，启动“登月计划”攻克虚拟细胞三座大山" data-date="12-14 15:27" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-14 15:27</span>
          <span class="news-item-title">百曜科技半年内完成四轮融资，启动“登月计划”攻克虚拟细胞三座大山</span>
          <span class="news-value-point">💡 2026 年 12 月 14 日，百曜科技宣布完成连续两轮融资</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13623742/gary-neville-man-citys-guilty-verdict-and-uncertainty-over-potential-sanctions-has-to-be-affecting-enzo-marescas-squad" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Sky Sports&#39; Gary Neville insists Man City players will have been impacted by the current uncertainty surrounding the club." data-title="Gary Neville: Man City players must be affected by guilty verdict" data-date="12-14 23:05" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-14 23:05</span>
          <span class="news-item-title">Gary Neville: Man City players must be affected by guilty verdict</span>
          <span class="news-value-point">💡 Sky Sports' Gary Neville insists Man City players will have been impacte…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13623742/gary-neville-man-citys-guilty-verdict-and-uncertainty-over-potential-sanctions-has-to-be-affecting-enzo-marescas-squad" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Sky Sports&#39; Gary Neville insists Man City players will have been impacted by the current uncertainty surrounding the club." data-title="Gary Neville: Man City players must be affected by guilty verdict" data-date="12-14 23:05" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-14 23:05</span>
          <span class="news-item-title">Gary Neville: Man City players must be affected by guilty verdict</span>
          <span class="news-value-point">💡 Sky Sports' Gary Neville insists Man City players will have been impacte…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13593363/man-city-charges-latest-live-updates-appeal-news-and-reaction-after-guilty-verdict-from-independent-commission" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="&#39;I’m always confident&#39; - Lord Pannick KC leads Man City appeal" data-title="&#39;I’m always confident&#39; - Lord Pannick KC leads Man City appeal" data-date="12-14 22:27" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-14 22:27</span>
          <span class="news-item-title">'I’m always confident' - Lord Pannick KC leads Man City appeal</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13623781/all-108-efl-matches-from-three-festive-rounds-exclusively-live-on-sky-sports" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="For the first time, Sky Sports will show all 108 EFL matches from the Sky Bet Championship, League One, and League Two exclusively live across three complete rounds of fixtures, running from Boxing Day to Saturday, January 2 2027." data-title="All 108 EFL matches over festive period on Sky" data-date="12-14 22:11" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-14 22:11</span>
          <span class="news-item-title">All 108 EFL matches over festive period on Sky</span>
          <span class="news-value-point">💡 For the first time, Sky Sports will show all 108 EFL matches from the Sk…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13623728/man-city-must-avoid-cupset-against-bradford-and-an-opportunity-everton-cannot-miss-carabao-cup-talking-points" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Carabao Cup talking points: Man City must be aware of Bradford cupset" data-title="Carabao Cup talking points: Man City must be aware of Bradford cupset" data-date="12-14 22:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-14 22:00</span>
          <span class="news-item-title">Carabao Cup talking points: Man City must be aware of Bradford cupset</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13622408/russell-martin-interview-the-two-years-that-aged-the-leicester-manager-and-the-young-stars-guiding-the-promotion-push" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="&quot;I&#39;m still a reasonably young coach, I think, at 40!&quot;" data-title="Martin on Leicester&#39;s young stars" data-date="12-14 22:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-14 22:00</span>
          <span class="news-item-title">Martin on Leicester's young stars</span>
          <span class="news-value-point">💡 "I'm still a reasonably young coach, I think, at 40!"</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/watch/video/13623738/analysis-are-manchester-utd-going-backwards-under-mauricio-pochettino" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Sky Sports&#39; senior football journalist Peter Smith take a closer look at the statistics that suggest Mauricio Pochettino still has much to do to turn around the fortunes of Manchester United." data-title="Are Man Utd going backwards under Pochettino?" data-date="12-14 20:20" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-14 20:20</span>
          <span class="news-item-title">Are Man Utd going backwards under Pochettino?</span>
          <span class="news-value-point">💡 Sky Sports' senior football journalist Peter Smith take a closer look at…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13576553/ref-watch-premier-league-weekend-reaction-live-dermot-gallagher-assesses-the-big-refereeing-decisions" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Ref Watch: Should Colwill&#39;s OG vs Man City have been disallowed?" data-title="Ref Watch: Should Colwill&#39;s OG vs Man City have been disallowed?" data-date="12-14 20:16" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-14 20:16</span>
          <span class="news-item-title">Ref Watch: Should Colwill's OG vs Man City have been disallowed?</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13623707/keeping-man-utd-in-premier-league-isnt-as-hard-as-mauricio-pochettino-claims-says-paul-merson" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="In his latest column, Sky Sports&#39; Paul Merson believes keeping Manchester United in the Premier League is not difficult and that he could guide them to safety." data-title="Merson: Keeping Man Utd up isn&#39;t hard - I could do it for free!" data-date="12-14 20:15" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-14 20:15</span>
          <span class="news-item-title">Merson: Keeping Man Utd up isn't hard - I could do it for free!</span>
          <span class="news-value-point">💡 In his latest column, Sky Sports' Paul Merson believes keeping Mancheste…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13615719/premier-league-qa-sky-sports-news-kaveh-solhekol-answers-your-questions-on-man-utd-liverpool-arsenal-and-more" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="#AskKaveh: Man City? Man Utd? Get YOUR questions in!" data-title="#AskKaveh: Man City? Man Utd? Get YOUR questions in!" data-date="12-14 20:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-14 20:00</span>
          <span class="news-item-title">#AskKaveh: Man City? Man Utd? Get YOUR questions in!</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13623661/manchester-united-worse-under-mauricio-pochettino-key-stats-declining-as-problems-ramp-up-after-crystal-palace-defeat" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="New manager bounce? Man Utd have slumped to joint-bottom of the Premier League and have regressed in key stats at both ends of the pitch since Mauricio Pochettino&#39;s arrival." data-title="Worse under Poch? Man Utd&#39;s stats are declining as problems ramp up" data-date="12-14 17:46" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-14 17:46</span>
          <span class="news-item-title">Worse under Poch? Man Utd's stats are declining as problems ramp up</span>
          <span class="news-value-point">💡 New manager bounce? Man Utd have slumped to joint-bottom of the Premier …</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13623511/manchester-united-mauricio-pochettino-says-squad-good-enough-to-avoid-premier-league-relegation-despite-crystal-palace-defeat" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Manchester United head coach Mauricio Pochettino insisted his squad are &quot;good enough&quot; to avoid relegation despite now being level on points with bottom-of-the-table Crystal Palace after their 2-1 defeat at Selhurst Park." data-title="Poch insists Man Utd are &#39;good enough&#39; to stay up despite Palace defeat" data-date="12-14 14:34" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-14 14:34</span>
          <span class="news-item-title">Poch insists Man Utd are 'good enough' to stay up despite Palace defeat</span>
          <span class="news-value-point">💡 Manchester United head coach Mauricio Pochettino insisted his squad are …</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/videos/cr5y199ld370o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在让-菲利普·马泰塔梅开二度为垫底球队水晶宫赢得宝贵胜利后，曼联仍处于英超联赛的降级区。" data-title="Man Utd stay in relegation zone after defeat by bottom side Palace" data-date="12-14 05:37" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-14 05:37</span>
          <span class="news-item-title">曼联在输给垫底球队水晶宫后仍处于降级区</span>
          <span class="news-item-title-en">Man Utd stay in relegation zone after defeat by bottom side Palace</span>
          <span class="news-value-point">💡 在让-菲利普·马泰塔梅开二度为垫底球队水晶宫赢得宝贵胜利后，曼联仍处于英超联赛的降级区</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/videos/c8e39dd2w1x4o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="马丁·厄德高梅开二度，阿森纳在酋长球场以一场酣畅淋漓的胜利击败伯恩茅斯，重回英超卫冕正轨。" data-title="Arsenal thrash Bournemouth to extend lead at top of table" data-date="12-14 05:29" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-14 05:29</span>
          <span class="news-item-title">阿森纳大胜伯恩茅斯，扩大榜首领先优势</span>
          <span class="news-item-title-en">Arsenal thrash Bournemouth to extend lead at top of table</span>
          <span class="news-value-point">💡 马丁·厄德高梅开二度，阿森纳在酋长球场以一场酣畅淋漓的胜利击败伯恩茅斯，重回英超卫冕正轨</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/videos/cq808mmg0k5no?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在两家俱乐部25年来首次的英超联赛中，尼古拉斯·杰克逊上演帽子戏法，阿斯顿维拉大胜考文垂城。" data-title="Jackson hits hat-trick as Aston Villa demolish Coventry" data-date="12-14 05:28" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-14 05:28</span>
          <span class="news-item-title">杰克逊上演帽子戏法，阿斯顿维拉大胜考文垂</span>
          <span class="news-item-title-en">Jackson hits hat-trick as Aston Villa demolish Coventry</span>
          <span class="news-value-point">💡 在两家俱乐部25年来首次的英超联赛中，尼古拉斯·杰克逊上演帽子戏法，阿斯顿维拉大胜考文垂城</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-15/10748683.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="记者从国网甘肃省电力公司获悉，截至14日22时15分，经全力抢修，会宁5.8级地震震区全面恢复供电，安置点等重点区域电力供应保障全部到位。" data-title="甘肃会宁地震震区全面恢复供电" data-date="12-15 00:22" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-15 00:22</span>
          <span class="news-item-title">甘肃会宁地震震区全面恢复供电</span>
          <span class="news-value-point">💡 记者从国网甘肃省电力公司获悉，截至14日22时15分，经全力抢修，会宁5.8级地震震区全面恢复供电，安置点等重点区域电力供应保障全部到位</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/14/technology/ai-data-center-companies-financing.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Known as “neoclouds,” young A.I. infrastructure companies appear increasingly at risk as concerns rise over their financing." data-title="The Deepening Challenges Facing A.I. Data Center Companies" data-date="12-15 00:04" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-15 00:04</span>
          <span class="news-item-title">The Deepening Challenges Facing A.I. Data Center Companies</span>
          <span class="news-value-point">💡 Known as “neoclouds,” young A.I. infrastructure companies appear increas…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/14/science/brain-evolution-dreams.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="You might wonder what your nocturnal reveries mean. Scientists also want to know why we evolved to have them." data-title="Why Did We Evolve to Dream? Scientists Want to Know." data-date="12-14 23:53" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-14 23:53</span>
          <span class="news-item-title">Why Did We Evolve to Dream? Scientists Want to Know.</span>
          <span class="news-value-point">💡 You might wonder what your nocturnal reveries mean. Scientists also want…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/f1/news/12040/13623791/fred-vasseur-the-potential-candidates-for-ferraris-next-team-principal-including-christian-horner-andrea-stella-massimo-rivola" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Ferrari are searching for their sixth team principal in 13 years after Fred Vasseur&#39;s exit from Formula 1&#39;s most-scrutinised job was confirmed." data-title="Who could replace Vasseur at Ferrari?" data-date="12-14 23:53" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-14 23:53</span>
          <span class="news-item-title">Who could replace Vasseur at Ferrari?</span>
          <span class="news-value-point">💡 Ferrari are searching for their sixth team principal in 13 years after F…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-14/10748679.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网北京12月14日电 (记者 孙自法)中国地震局12月14日晚间向媒体通报说，针对甘肃白银市会宁县当天清晨发生的5.8级地震，该局启动一级地震应急响应，快速启动地震系统联防联建机制，全力做好地震应急处置工作。" data-title="中国地震局全力应急处置甘肃会宁5.8级地震 快速启动联防联建机制" data-date="12-14 23:24" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-14 23:24</span>
          <span class="news-item-title">中国地震局全力应急处置甘肃会宁5.8级地震 快速启动联防联建机制</span>
          <span class="news-value-point">💡 中新网北京12月14日电 (记者 孙自法)中国地震局12月14日晚间向媒体通报说，针对甘肃白银市会宁县当天清晨发生的5.8级地震，该局启动一级地…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-14/10748678.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网甘肃会宁12月14日电 (记者 闫姣 高莹)甘肃省政府新闻办12月14日20时许在会宁县老君坡镇召开会宁5.8级地震抗震救灾工作新闻发布会。雪夜中，多方力量挺进震区，救援车辆车灯耀眼，排成长队一眼望不到头。" data-title="甘肃会宁5.8级地震：雪夜救援进行时" data-date="12-14 23:22" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-14 23:22</span>
          <span class="news-item-title">甘肃会宁5.8级地震：雪夜救援进行时</span>
          <span class="news-value-point">💡 中新网甘肃会宁12月14日电 (记者 闫姣 高莹)甘肃省政府新闻办12月14日20时许在会宁县老君坡镇召开会宁5.8级地震抗震救灾工作新闻发布会</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/14/us/politics/supreme-court-ten-commandments-schools.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="The justices declined to intervene and review lower-court rulings upholding laws in Texas and Louisiana requiring public schools to display the commandments in classrooms." data-title="Ten Commandments Can Be Required in Some Classrooms After Supreme Court Acts" data-date="12-14 23:19" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-14 23:19</span>
          <span class="news-item-title">Ten Commandments Can Be Required in Some Classrooms After Supreme Court Acts</span>
          <span class="news-value-point">💡 The justices declined to intervene and review lower-court rulings uphold…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/14/us/bar-exam-tampering-lawyers-arkansas.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Samantha Stephenson was told her law license will no longer be valid after a court employee was accused of tampering with tests. Now she’s trying to salvage her career." data-title="Rigged Bar Exam Scores Mean These Lawyers May Lose Their Licenses" data-date="12-14 23:18" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-14 23:18</span>
          <span class="news-item-title">Rigged Bar Exam Scores Mean These Lawyers May Lose Their Licenses</span>
          <span class="news-value-point">💡 Samantha Stephenson was told her law license will no longer be valid aft…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-14/10748676.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网12月14日电 据美国有线电视新闻网(CNN)及美联社报道，当地时间14日，多国领导人陆续抵达位于美国佛罗里达州迈阿密的特朗普多拉尔高尔夫俱乐部，参加G20峰会。" data-title="美媒：多国领导人陆续抵达G20峰会主会场" data-date="12-14 23:08" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-14 23:08</span>
          <span class="news-item-title">美媒：多国领导人陆续抵达G20峰会主会场</span>
          <span class="news-value-point">💡 中新网12月14日电 据美国有线电视新闻网(CNN)及美联社报道，当地时间14日，多国领导人陆续抵达位于美国佛罗里达州迈阿密的特朗普多拉尔高尔夫…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/041/806.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 14 日消息，拉瑞安工作室今日宣布，《神界》游戏将在明年的 PAX East 游戏展首次公布实机演示，该展会将在 2027 年 4 月 22 日进行。IT之家注意到，《神界》最初亮相于 TGA 2025，后续拉瑞安承认本作概念设计阶段使用了生成式 AI，引发玩家争议。拉瑞安工作室随后表示，本作的概念图、对话文本创作将完全不使用 AI。今年 12 月初，拉瑞安首席执行官斯温 · 文克在一部最新的迷你纪录片中透露，工作室正在进一步提升游戏的叙事自由度。他暗示道，《神界》将为玩家提供非常丰富的选择。" data-title="拉瑞安工作室新作：《神界》实机演示将于 2027 年 4 月公布" data-date="12-14 23:03" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-14 23:03</span>
          <span class="news-item-title">拉瑞安工作室新作：《神界》实机演示将于 2027 年 4 月公布</span>
          <span class="news-value-point">💡 IT之家 12 月 14 日消息，拉瑞安工作室今日宣布，《神界》游戏将在明年的 PAX East 游戏展首次公布实机演示，该展会将在 2027 …</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/tech/1055401/first-love-synthesizer-hands-on" target="_blank" rel="noopener" data-cat="zonghe" data-summary="The first instrument from Reykjavik-based Love Synthesizers is a bit strange-looking. There&#39;s no keyboard, just a large touchscreen with a handful of knobs and oddly shaped buttons scattered almost haphazardly across the front. It seems almost friendly, which is kind of the point. The appropriately named First Love is pitched as a decent option for" data-title="First Love is the most charming synth I’ve played in a long time" data-date="12-14 23:00" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-14 23:00</span>
          <span class="news-item-title">First Love is the most charming synth I’ve played in a long time</span>
          <span class="news-value-point">💡 The first instrument from Reykjavik-based Love Synthesizers is a bit str…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/041/804.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 14 日消息，领英（LinkedIn）最新研究显示，近三分之一（29%）美国人曾是网络招聘诈骗的受害者。尽管人们普遍认为年轻人的受骗概率更低，但实际上 Z 世代受骗的比例为 39%。57% 受访者表示，AI 让招聘骗局变得更加难识别。52% 美国人担心，承认自己上当受骗会让雇主觉得他们不够专业。IT之家注意到，近一半受访者表示，他们承认受骗会让自己感到难堪，另有 46% 受访者索性选择闭口不谈。相比之下，73% 招聘人员更青睐主动核实招聘信息。半数招聘人员曾被诈骗分子冒用身份，但仅有 38% 的人就此发布过公开警告或声明。领英指出，许多诈骗分子会诱导求职者转移至平台外沟通，以绕过安全检测机制。该公司建议求职者尽量在平台内交流，核实对方身份，警惕条件过于优厚的工作机会，并注" data-title="领英调查：近三分之一美国人遇到过求职诈骗，近半数受害者选择沉默" data-date="12-14 22:53" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-14 22:53</span>
          <span class="news-item-title">领英调查：近三分之一美国人遇到过求职诈骗，近半数受害者选择沉默</span>
          <span class="news-value-point">💡 IT之家 12 月 14 日消息，领英（LinkedIn）最新研究显示，近三分之一（29%）美国人曾是网络招聘诈骗的受害者</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-14/10748670.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网12月14日电 据应急管理部网站消息，12月14日5时13分许，甘肃白银市会宁县发生5.8级地震，造成重大人员伤亡。截至14日21时30分，国家防减救灾委办公室、应急管理部会同国家粮食和储备局调拨的棉帐篷、火炉、防寒服等1.3万件中央救灾物资已运抵甘肃、宁夏地震灾区，并陆续发放到受灾群众手中，确保受灾群众吃上热饭、喝上热水，有棉衣被、有温暖临时住所。其余中央救灾物资已全部发车正在运输途中。根据受灾群众实际需要，应急管理部通过政社协同保障机制协调20家基金会援助取暖器、温暖包、应急热餐等各类物资13万件，全力支持甘肃、宁夏做好受灾群众生活救助等工作。" data-title="1.3万件中央救灾物资运抵甘肃、宁夏地震灾区" data-date="12-14 22:25" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-14 22:25</span>
          <span class="news-item-title">1.3万件中央救灾物资运抵甘肃、宁夏地震灾区</span>
          <span class="news-value-point">💡 中新网12月14日电 据应急管理部网站消息，12月14日5时13分许，甘肃白银市会宁县发生5.8级地震，造成重大人员伤亡</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-14/10748644.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网天津12月14日电 (记者 江莹)14日，记者从天津市和平区退役军人事务局了解到，抗美援朝老战士、电影《上甘岭》女卫生员“王兰”原型之一、天津市和平区志愿者标兵、全国模范退役军人吴炯，于2026年12月10日0时12分在天津安详离世，享年94岁。遵照她生前遗愿，遗体捐献给医学院，丧事从简，不设灵堂，不举行追悼仪式。一位从枪林弹雨中走来、把一生都交给“为人民服务”的老兵，用最朴素也最壮阔的方式，完成了人生最后一次“冲锋”。" data-title="94岁，她完成人生最后一次“冲锋”" data-date="12-14 21:55" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-14 21:55</span>
          <span class="news-item-title">94岁，她完成人生最后一次“冲锋”</span>
          <span class="news-value-point">💡 中新网天津12月14日电 (记者 江莹)14日，记者从天津市和平区退役军人事务局了解到，抗美援朝老战士、电影《上甘岭》女卫生员“王兰”原型之一、…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-14/10748646.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网甘肃会宁12月14日电 (记者 闫姣 高莹)甘肃省政府新闻办12月14日20时许在甘肃白银市会宁县老君坡镇召开会宁5.8级地震新闻发布会介绍，截至14日18时，地震共造成甘肃60人遇难，共救治伤员142人。" data-title="会宁5.8级地震致甘肃60人遇难  共救治伤员142人" data-date="12-14 21:52" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-14 21:52</span>
          <span class="news-item-title">会宁5.8级地震致甘肃60人遇难  共救治伤员142人</span>
          <span class="news-value-point">💡 中新网甘肃会宁12月14日电 (记者 闫姣 高莹)甘肃省政府新闻办12月14日20时许在甘肃白银市会宁县老君坡镇召开会宁5.8级地震新闻发布会介…</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-15 00:28（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
