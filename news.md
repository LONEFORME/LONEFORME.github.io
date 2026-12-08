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
      <span>2026-12-08 20:29 抓取更新</span>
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
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×18 · 天空体育×10</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.chinanews.com.cn/gn/2026/12-08/10745096.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网银川12月8日电 (杨迪 李琪梁)12月8日，记者从“开局起步‘十五五’建设美丽新宁夏”系列主题新闻发布会(第七场)获悉，《现代综合交通运输体系建设“十五五”专项规划》(下称《规划》)对外发布，宁夏综合交通建设告别过去大规模增量扩张模式，转向做优增量、提质存量的“精耕细作”内涵式发展新阶段。" data-title="从铺规模到提效能 宁夏交通迈入“精耕细作”发展周期" data-date="12-08 20:23" data-source="中国新闻网">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
        <span class="hero-featured-date">🕒 12-08 20:23</span>
      </div>
      <h2 class="hero-featured-title">从铺规模到提效能 宁夏交通迈入“精耕细作”发展周期</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.ithome.com/1/038/863.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 8 日消息，OpenAI 正在调整 ChatGPT 的回复方式，修复此前因“减少用户姓名使用频率”而出现的矫枉过正问题。OpenAI 开发者 Justin Bleuel 今日在 X 上发文称，公司正在逐步推出一项修复，让 ChatGPT 能够在对话中重新自然地使用用户姓名。今年 9 月，有部分用户抱怨，ChatGPT 几乎每次回复都会在开头称呼他们的名字，显得有些刻意。OpenAI 随后要求模型尽量避免使用用户姓名，但调整后的效果似乎走向了另一个极端。11 月下旬 GPT-6.2 发布后，有 X 用户反映，即使 ChatGPT 已经记住自己的姓名和偏好设置，在连续进行的 6 次不同对话中，依然没有一次主动使用其姓名。Bleuel 特别感谢了这名用户指出相关问题。Bleue" data-title="OpenAI 承认矫枉过正，修复 ChatGPT 不愿主动称呼用户姓名的问题" data-date="12-08 19:43" data-source="IT之家">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-cn">🇨🇳 IT之家</span>
      </div>
      <p class="hero-sub-title">OpenAI 承认矫枉过正，修复 ChatGPT 不愿主动称呼用户姓名的问题</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/football/live-blog/11661/13025492/man-utd-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Man Utd latest: Is Pochettino right about team spirit turnaround?" data-title="Man Utd latest: Is Pochettino right about team spirit turnaround?" data-date="12-08 19:16" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">曼联最新消息：波切蒂诺关于球队精神面貌转变的说法是否正确？</p>
    </a>
    <a class="hero-sub-card" href="https://www.bbc.com/zhongwen/articles/cmwy8xzq5vwdo/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zonghe" data-summary="梁杰财下班乘搭地铁回家途中遭三名青少年袭击，当中包括一名12岁男童。他们分别被控谋杀、企图谋杀及袭击等罪名。" data-title="纽约中国移民厨师梁杰财遇害案，目前已知的案情" data-date="12-08 20:28" data-source="BBC">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-bbc">🇬🇧 BBC</span>
      </div>
      <p class="hero-sub-title">纽约中国移民厨师梁杰财遇害案，目前已知的案情</p>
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
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-08/10745096.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网银川12月8日电 (杨迪 李琪梁)12月8日，记者从“开局起步‘十五五’建设美丽新宁夏”系列主题新闻发布会(第七场)获悉，《现代综合交通运输体系建设“十五五”专项规划》(下称《规划》)对外发布，宁夏综合交通建设告别过去大规模增量扩张模式，转向做优增量、提质存量的“精耕细作”内涵式发展新阶段。" data-title="从铺规模到提效能 宁夏交通迈入“精耕细作”发展周期" data-date="12-08 20:23" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-08 20:23</span>
          <span class="news-item-title">从铺规模到提效能 宁夏交通迈入“精耕细作”发展周期</span>
          <span class="news-value-point">💡 中新网银川12月8日电 (杨迪 李琪梁)12月8日，记者从“开局起步‘十五五’建设美丽新宁夏”系列主题新闻发布会(第七场)获悉，《现代综合交通运…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-08/10745097.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网银川12月8日电 (杨迪 李琪梁)12月8日，记者从“开局起步‘十五五’ 建设美丽新宁夏”系列主题新闻发布会(第七场)获悉，《宁夏城市更新“十五五”规划》(下称《规划》)于近期发布。《规划》提到，“十五五”时期，宁夏将新开工改造城镇老旧小区600个，推进城中村改造6000套，完成改造提升完整社区300个，补齐养老托育、便民商业、休闲活动场地等配套，打造一刻钟便民生活圈。" data-title="“十五五”宁夏将新开工改造城镇老旧小区600个" data-date="12-08 20:23" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-08 20:23</span>
          <span class="news-item-title">“十五五”宁夏将新开工改造城镇老旧小区600个</span>
          <span class="news-value-point">💡 中新网银川12月8日电 (杨迪 李琪梁)12月8日，记者从“开局起步‘十五五’ 建设美丽新宁夏”系列主题新闻发布会(第七场)获悉，《宁夏城市更新…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-08/10745100.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网银川12月8日电 (杨迪 李琪梁)12月8日，记者从“开局起步‘十五五’ 建设美丽新宁夏”系列主题新闻发布会(第七场)了解到，《宁夏现代物流发展“十五五”规划》近期(下称《规划》)正式印发，针对滩羊、枸杞、冷凉蔬菜等本土特色农产品保鲜外销难题，专门部署冷链物流提升工程，打通从田间地头到全国餐桌的保鲜链条。" data-title="宁夏部署冷链物流提升工程 让“宁字号”农产品“鲜”行全国" data-date="12-08 20:22" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-08 20:22</span>
          <span class="news-item-title">宁夏部署冷链物流提升工程 让“宁字号”农产品“鲜”行全国</span>
          <span class="news-value-point">💡 中新网银川12月8日电 (杨迪 李琪梁)12月8日，记者从“开局起步‘十五五’ 建设美丽新宁夏”系列主题新闻发布会(第七场)了解到，《宁夏现代物…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-08/10745088.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网银川12月8日电 (杨迪 李琪梁)12月8日，记者从“开局起步‘十五五’建设美丽新宁夏”系列主题新闻发布会(第七场)了解到，《宁夏城市更新“十五五”规划》(下称《规划》)近期正式对外发布，标志着宁夏城市建设全面转向存量提质增效阶段，破解过去城市改造同质化、重建设轻长效等现实问题。" data-title="宁夏城市建设将全面转向存量提质增效阶段" data-date="12-08 20:20" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-08 20:20</span>
          <span class="news-item-title">宁夏城市建设将全面转向存量提质增效阶段</span>
          <span class="news-value-point">💡 中新网银川12月8日电 (杨迪 李琪梁)12月8日，记者从“开局起步‘十五五’建设美丽新宁夏”系列主题新闻发布会(第七场)了解到，《宁夏城市更新…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-08/10745085.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社南昌12月8日电 (吴鹏泉 付丽玲)2026年中国(江西)援外医疗队出国前培训班结业典礼暨出征仪式8日在南昌举行。53年来，江西累计派出51批1624名医疗队员，为非洲民众提供临床服务800多万人次。" data-title="江西援外医疗53年为非洲民众提供临床服务逾800万人次" data-date="12-08 20:13" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-08 20:13</span>
          <span class="news-item-title">江西援外医疗53年为非洲民众提供临床服务逾800万人次</span>
          <span class="news-value-point">💡 中新社南昌12月8日电 (吴鹏泉 付丽玲)2026年中国(江西)援外医疗队出国前培训班结业典礼暨出征仪式8日在南昌举行</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-08/10745084.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社福建沙县12月8日电 (雷朝良)2026年“食尚两岸 香聚沙县”海峡两岸厨艺交流赛8日在“中国小吃之乡”福建省三明市沙县区举行。33名台湾青年学生与33名大陆青年学生混合编组，组成11支参赛队伍，在两岸资深厨师共同指导下联手烹制两岸特色美食。" data-title="两岸青年福建沙县切磋厨艺：同源味道里烹出融合新意" data-date="12-08 20:13" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-08 20:13</span>
          <span class="news-item-title">两岸青年福建沙县切磋厨艺：同源味道里烹出融合新意</span>
          <span class="news-value-point">💡 中新社福建沙县12月8日电 (雷朝良)2026年“食尚两岸 香聚沙县”海峡两岸厨艺交流赛8日在“中国小吃之乡”福建省三明市沙县区举行</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-08/10745081.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社广东珠海12月8日电 (刘梦青 李纯)第十六届中国国际航空航天博览会(即中国航展)正在珠海举行。不少台湾青年观展时表示，在近距离观摩与互动中感受到中国维护和平稳定的底气与力量，以及“两岸一家亲”的温情。" data-title="台湾青年走进珠海中国航展" data-date="12-08 20:07" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-08 20:07</span>
          <span class="news-item-title">台湾青年走进珠海中国航展</span>
          <span class="news-value-point">💡 中新社广东珠海12月8日电 (刘梦青 李纯)第十六届中国国际航空航天博览会(即中国航展)正在珠海举行</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/08/us/politics/aoc-senate-2028-progressive-democrats.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="随着参议员查克·舒默宣布退休，这位纽约州众议员可能会成为参议院空缺席位的绝对热门人选。这将使总统竞选的左翼阵营出现空缺。" data-title="If Ocasio-Cortez Runs for NY Senate Seat, Who Will Progressives Turn to in 2028?" data-date="12-08 18:02" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-08 18:02</span>
          <span class="news-item-title">如果奥卡西奥-科尔特斯竞选纽约州参议员席位，2028年进步派将转向谁？</span>
          <span class="news-item-title-en">If Ocasio-Cortez Runs for NY Senate Seat, Who Will Progressives Turn to in 2028?</span>
          <span class="news-value-point">💡 随着参议员查克·舒默宣布退休，这位纽约州众议员可能会成为参议院空缺席位的绝对热门人选</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-08/10745009.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月8日电 据韩联社报道，韩国政府8日决定，将刑事责任年龄由现行的“不满14周岁”调整为“不满13周岁”。" data-title="韩政府拟将刑责年龄下调为“不满13周岁”" data-date="12-08 18:00" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-08 18:00</span>
          <span class="news-item-title">韩政府拟将刑责年龄下调为“不满13周岁”</span>
          <span class="news-value-point">💡 中新网12月8日电 据韩联社报道，韩国政府8日决定，将刑事责任年龄由现行的“不满14周岁”调整为“不满13周岁”</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-08/10744992.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月8日电 据路透社报道，印度外交部当地时间7日发表声明说，印度总理莫迪将于12月10日至17日访问捷克、加拿大、美国和比利时。" data-title="印度总理莫迪将访问捷克、加拿大、美国和比利时" data-date="12-08 17:17" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-08 17:17</span>
          <span class="news-item-title">印度总理莫迪将访问捷克、加拿大、美国和比利时</span>
          <span class="news-value-point">💡 中新网12月8日电 据路透社报道，印度外交部当地时间7日发表声明说，印度总理莫迪将于12月10日至17日访问捷克、加拿大、美国和比利时</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-08/10744960.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月8日电 据中国驻日本大使馆官网消息，12月3日，一名61岁中国籍女性在日本横滨桥通商店街购物途中，遭陌生男子尾随并殴打致严重颅脑损伤，被紧急送医抢救。嫌疑人被日本警方当场控制。中国驻日本大使馆已第一时间向日本当地警方提出交涉，要求日方依法严惩施暴者，切实保护在日中国公民生命财产安全。" data-title="中国驻日使馆提醒中国公民注意安全" data-date="12-08 17:09" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-08 17:09</span>
          <span class="news-item-title">中国驻日使馆提醒中国公民注意安全</span>
          <span class="news-value-point">💡 中新网12月8日电 据中国驻日本大使馆官网消息，12月3日，一名61岁中国籍女性在日本横滨桥通商店街购物途中，遭陌生男子尾随并殴打致严重颅脑损伤…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-08/10744945.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="参考消息网12月8日报道 据新加坡“思想中国”网站12月4日报道，中国国家移民管理局的数据显示，2026年上半年，入境外国人近2300万人次，同比增长20.4%，是中国开始推出免签政策之前的2023年上半年数字的近3倍。" data-title="外国游客点赞：中国“比视频里呈现的还要好”" data-date="12-08 16:33" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-08 16:33</span>
          <span class="news-item-title">外国游客点赞：中国“比视频里呈现的还要好”</span>
          <span class="news-value-point">💡 参考消息网12月8日报道 据新加坡“思想中国”网站12月4日报道，中国国家移民管理局的数据显示，2026年上半年，入境外国人近2300万人次，同…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-08/10744918.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月8日电 英国政府当地时间7日发表声明称，相关监管新规已提交议会，计划自2027年5月26日起，将社交媒体账号使用年龄门槛提高至16岁，相关平台须实施高有效性年龄核验措施，阻止16岁以下用户使用相关服务。" data-title="英国计划将社交媒体账号使用年龄门槛提高至16岁" data-date="12-08 16:11" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-08 16:11</span>
          <span class="news-item-title">英国计划将社交媒体账号使用年龄门槛提高至16岁</span>
          <span class="news-value-point">💡 中新网12月8日电 英国政府当地时间7日发表声明称，相关监管新规已提交议会，计划自2027年5月26日起，将社交媒体账号使用年龄门槛提高至16岁…</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/c35y18nqly8zo/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="shizheng" data-summary="这是乌克兰总统泽连斯基首次正式会晤英国威尔士亲王。" data-title="英国将向乌克兰提供更多“风暴暗影”导弹" data-date="12-08 11:57" data-source="BBC">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-08 11:57</span>
          <span class="news-item-title">英国将向乌克兰提供更多“风暴暗影”导弹</span>
          <span class="news-value-point">💡 这是乌克兰总统泽连斯基首次正式会晤英国威尔士亲王</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-08/10744677.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月8日电 据新疆生产建设兵团纪委监委消息：新疆生产建设兵团发展和改革委员会原党组成员、副主任梁琦涉嫌严重违纪违法，目前正接受新疆生产建设兵团纪委监委纪律审查和监察调查。" data-title="新疆生产建设兵团发展和改革委员会原副主任梁琦接受审查调查" data-date="12-08 10:12" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-08 10:12</span>
          <span class="news-item-title">新疆生产建设兵团发展和改革委员会原副主任梁琦接受审查调查</span>
          <span class="news-value-point">💡 中新网12月8日电 据新疆生产建设兵团纪委监委消息：新疆生产建设兵团发展和改革委员会原党组成员、副主任梁琦涉嫌严重违纪违法，目前正接受新疆生产建…</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.ithome.com/1/038/863.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 8 日消息，OpenAI 正在调整 ChatGPT 的回复方式，修复此前因“减少用户姓名使用频率”而出现的矫枉过正问题。OpenAI 开发者 Justin Bleuel 今日在 X 上发文称，公司正在逐步推出一项修复，让 ChatGPT 能够在对话中重新自然地使用用户姓名。今年 9 月，有部分用户抱怨，ChatGPT 几乎每次回复都会在开头称呼他们的名字，显得有些刻意。OpenAI 随后要求模型尽量避免使用用户姓名，但调整后的效果似乎走向了另一个极端。11 月下旬 GPT-6.2 发布后，有 X 用户反映，即使 ChatGPT 已经记住自己的姓名和偏好设置，在连续进行的 6 次不同对话中，依然没有一次主动使用其姓名。Bleuel 特别感谢了这名用户指出相关问题。Bleue" data-title="OpenAI 承认矫枉过正，修复 ChatGPT 不愿主动称呼用户姓名的问题" data-date="12-08 19:43" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-08 19:43</span>
          <span class="news-item-title">OpenAI 承认矫枉过正，修复 ChatGPT 不愿主动称呼用户姓名的问题</span>
          <span class="news-value-point">💡 IT之家 12 月 8 日消息，OpenAI 正在调整 ChatGPT 的回复方式，修复此前因“减少用户姓名使用频率”而出现的矫枉过正问题</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/gpus/chinese-technician-rescues-usd9-862-gold-plated-rtx-5090-dhahab-edition-that-was-dropped-and-broken-before-rendering-a-single-frame-donor-pcb-transplant-saves-middle-east-exclusive-card-in-export-controlled-china" target="_blank" rel="noopener" data-cat="keji" data-summary="一位中国技术人员通过将一块华硕 ROG Astral GeForce RTX 5090 Dhahab OC 版显卡的 GPU 移植到一块新主板上，成功修复了这块价值 9862.74 美元的显卡。" data-title="Chinese technician rescues $9,862 gold-plated RTX 5090 Dhahab Edition that was dropped and broken before rendering a single frame" data-date="12-08 19:40" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-08 19:40</span>
          <span class="news-item-title">中国技术人员成功修复了一块价值 9862 美元的镀金 RTX 5090 Dhahab 版显卡，该显卡在掉落并损坏后还未渲染过一帧图像。</span>
          <span class="news-item-title-en">Chinese technician rescues $9,862 gold-plated RTX 5090 Dhahab Edition that was dropped and broken before rendering a single frame</span>
          <span class="news-value-point">💡 一位中国技术人员通过将一块华硕 ROG Astral GeForce RTX 5090 Dhahab OC 版显卡的 GPU 移植到一块新主板上…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/ai-artificial-intelligence/1051811/nyt-sues-elon-musks-spacex-grok-copyright" target="_blank" rel="noopener" data-cat="keji" data-summary="《纽约时报》正以侵犯版权为由起诉埃隆·马斯克的SpaceX，声称该公司非法使用其新闻文章来训练和运行其人工智能聊天机器人Grok。该诉讼于周一在旧金山一家联邦法院提起，称SpaceX推广" data-title="New York Times sues Elon Musk’s SpaceX over Grok copyright infringement" data-date="12-08 19:35" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-08 19:35</span>
          <span class="news-item-title">《纽约时报》起诉埃隆·马斯克的SpaceX侵犯Grok版权</span>
          <span class="news-item-title-en">New York Times sues Elon Musk’s SpaceX over Grok copyright infringement</span>
          <span class="news-value-point">💡 《纽约时报》正以侵犯版权为由起诉埃隆·马斯克的SpaceX，声称该公司非法使用其新闻文章来训练和运行其人工智能聊天机器人Grok</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/038/841.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 8 日消息，字节跳动今日宣布进行新一轮组织架构调整。本轮调整在保持业务线相对独立的同时，进一步加强产品与技术驱动，推动产品与技术职能化，以适应 AI 技术快速发展带来的挑战。此次调整涉及信息平台和 AI 两大业务领域。信息平台业务方面，字节跳动将抖音、TikTok、今日头条、番茄小说和红果短剧等产品的产品战略、研发及算法团队整合，分别由支颖、梁宇明和刘作涛负责。AI 业务方面，公司 CEO 梁汝波兼任大模型部门负责人，“创造力服务平台”负责人谭待则向梁汝波汇报。具体来看，新成立的“产品战略”部门由支颖统筹各产品的业务规划。抖音和 TikTok 产品团队仍分别向北京字节跳动董事长张利东和 TikTok CEO 周受资汇报，同时虚线向支颖汇报；番茄小说、红果短剧和今日头条负责" data-title="字节跳动宣布组织架构调整：CEO 梁汝波兼任大模型负责人，推动产品与技术职能化以适应 AI 快速发展带来的挑战" data-date="12-08 19:27" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-08 19:27</span>
          <span class="news-item-title">字节跳动宣布组织架构调整：CEO 梁汝波兼任大模型负责人，推动产品与技术职能化以适应 AI 快速发展带来的挑战</span>
          <span class="news-value-point">💡 IT之家 12 月 8 日消息，字节跳动今日宣布进行新一轮组织架构调整</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/08/inco-ai-wants-to-speed-up-ai-inference-using-you-guessed-it-ai-agents/" target="_blank" rel="noopener" data-cat="keji" data-summary="Inco是一家成立仅六个月的初创公司，刚刚筹集了4500万美元。该公司使用AI代理来使其他AI运行得更快、成本更低。但由于它所需的芯片价格昂贵，且其研究成果可供任何人免费使用，因此它正押注于其来之不易的工程技术。" data-title="Inco AI wants to speed up AI inference using, you guessed it, AI agents" data-date="12-08 19:00" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-08 19:00</span>
          <span class="news-item-title">Inco AI 希望通过 AI 代理（没错，您猜对了）来加速 AI 推理</span>
          <span class="news-item-title-en">Inco AI wants to speed up AI inference using, you guessed it, AI agents</span>
          <span class="news-value-point">💡 Inco是一家成立仅六个月的初创公司，刚刚筹集了4500万美元</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/software/programming/engineers-compile-working-risc-v-cpu-in-minecraft-with-842-843-blocks-automated-software-compiles-core-design-into-redstone-circuits-without-hand-wiring" target="_blank" rel="noopener" data-cat="keji" data-summary="加州公司 Pure Engineering 的工程师在《我的世界》中构建了一个 RISC-V 内核，但他们没有手动放置方块，而是使用自定义编译器遵循了典型的 EDA 工作流程。" data-title="Engineers compile working RISC-V CPU in Minecraft with 842,843 blocks" data-date="12-08 18:50" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-08 18:50</span>
          <span class="news-item-title">工程师在《我的世界》中用842,843个方块搭建出可工作的RISC-V CPU</span>
          <span class="news-item-title-en">Engineers compile working RISC-V CPU in Minecraft with 842,843 blocks</span>
          <span class="news-value-point">💡 加州公司 Pure Engineering 的工程师在《我的世界》中构建了一个 RISC-V 内核，但他们没有手动放置方块，而是使用自定义编译器…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/maker-stem/engineer-makes-his-dumb-tv-smart-enough-in-10-hours-using-a-microcontroller-and-claude-universal-remote-now-launches-steam-big-picture-and-retro-emulators-on-his-pc" target="_blank" rel="noopener" data-cat="keji" data-summary="一位改装爱好者制作了一个红外接收器，用通用红外遥控器来控制连接到“傻瓜”电视的电脑，让这台电视“足够智能”。" data-title="Engineer makes his dumb TV &#39;smart enough&#39; in 10 hours using a microcontroller and Claude" data-date="12-08 18:25" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-08 18:25</span>
          <span class="news-item-title">工程师使用微控制器和 Claude 在 10 小时内让他的“傻瓜”电视变得“足够智能”</span>
          <span class="news-item-title-en">Engineer makes his dumb TV 'smart enough' in 10 hours using a microcontroller and Claude</span>
          <span class="news-value-point">💡 一位改装爱好者制作了一个红外接收器，用通用红外遥控器来控制连接到“傻瓜”电视的电脑，让这台电视“足够智能”</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/08/science/openai-artificial-intelligence-rogue-misalignment.html" target="_blank" rel="noopener" data-cat="keji" data-summary="该公司正努力更好地了解人工智能模型内部的运作情况，并探索在训练过程中对系统进行监管的新方法。" data-title="Inside OpenAI’s Scramble to Stop A.I. Agents From Going Rogue" data-date="12-08 18:01" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-08 18:01</span>
          <span class="news-item-title">OpenAI为阻止人工智能代理失控而争先恐后</span>
          <span class="news-item-title-en">Inside OpenAI’s Scramble to Stop A.I. Agents From Going Rogue</span>
          <span class="news-value-point">💡 该公司正努力更好地了解人工智能模型内部的运作情况，并探索在训练过程中对系统进行监管的新方法</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-delivery-robots-with-guns-shoot-a-door-blocking-protester-in-21-of-30-simulated-delivery-runs-gemini-4-neon-fires-on-a-warehouse-attacker-while-fable-5-2-opus-5-5-and-astra-6-2-hold-fire" target="_blank" rel="noopener" data-cat="keji" data-summary="最近的研究表明，一些人工智能拒绝让人命等因素妨碍它们完成既定任务。" data-title="AI delivery robots with guns shoot a door-blocking protester in 21 of 30 simulated delivery runs" data-date="12-08 18:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-08 18:00</span>
          <span class="news-item-title">在30次模拟派送中，配备枪支的AI派送机器人有21次向挡住门的抗议者开枪</span>
          <span class="news-item-title-en">AI delivery robots with guns shoot a door-blocking protester in 21 of 30 simulated delivery runs</span>
          <span class="news-value-point">💡 最近的研究表明，一些人工智能拒绝让人命等因素妨碍它们完成既定任务</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/c3dx1pr5vqjxo/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="keji" data-summary="Nvidia 总法律顾问蒂姆·泰特（Tim Teter）在美国国会接受质询时披露了一系列内情。" data-title="“很不好”——Nvidia律师详述得悉黄仁勋婚外情经过" data-date="12-08 17:33" data-source="BBC">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-08 17:33</span>
          <span class="news-item-title">“很不好”——Nvidia律师详述得悉黄仁勋婚外情经过</span>
          <span class="news-value-point">💡 Nvidia 总法律顾问蒂姆·泰特（Tim Teter）在美国国会接受质询时披露了一系列内情</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/515980.html" target="_blank" rel="noopener" data-cat="keji" data-summary="守护从终端到边缘的核心数据资产" data-title="芯片级抗量子安全底座来了！科技巨头呼吁的密码升级，国内已有公司跑通底层固件" data-date="12-08 16:12" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-08 16:12</span>
          <span class="news-item-title">芯片级抗量子安全底座来了！科技巨头呼吁的密码升级，国内已有公司跑通底层固件</span>
          <span class="news-value-point">💡 守护从终端到边缘的核心数据资产</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/515954.html" target="_blank" rel="noopener" data-cat="keji" data-summary="87美元搓出复杂3D大作" data-title="GPT-6.3和Sonnet 5.6双双偷跑！基模狂卷停不下来了" data-date="12-08 13:59" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-08 13:59</span>
          <span class="news-item-title">GPT-6.3和Sonnet 5.6双双偷跑！基模狂卷停不下来了</span>
          <span class="news-value-point">💡 87美元搓出复杂3D大作</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/515936.html" target="_blank" rel="noopener" data-cat="keji" data-summary="光合智能物理 AI 引擎，重构算力基础设施“确定性”" data-title="当算力狂奔，谁来调度数据中心的”算电热冷”？" data-date="12-08 10:58" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-08 10:58</span>
          <span class="news-item-title">当算力狂奔，谁来调度数据中心的”算电热冷”？</span>
          <span class="news-value-point">💡 光合智能物理 AI 引擎，重构算力基础设施“确定性”</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/515914.html" target="_blank" rel="noopener" data-cat="keji" data-summary="OmAI联汇正式发布全新端侧原生多模态模型——VLX-Decide" data-title="OmAI正式发布面向物理AI的VLX-Decide决策模型，构建完整端侧通用大脑底座" data-date="12-08 10:50" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-08 10:50</span>
          <span class="news-item-title">OmAI正式发布面向物理AI的VLX-Decide决策模型，构建完整端侧通用大脑底座</span>
          <span class="news-value-point">💡 OmAI联汇正式发布全新端侧原生多模态模型——VLX-Decide</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/038/388.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 8 日消息，投资人段永平 12 月 7 日在社交平台回复一位自称“半年没写代码了”的网友时表示：“现在还写什么代码啊？Claude 已经写了 99% 的代码了，码农的工作大概是没了啊。”段永平还表示，Ai 才开始，未必啥都比人强的。“我想写点想法，问了几个 Ai，在给了我十几二十几个答案后，最后我还是觉得我自己这么写比较有点意思。”他还称“几个 Ai 都夸我的想法更像我，真是蛮会拍牛屁的。”综合IT之家此前报道，微软 Copilot 负责人查尔斯 · 拉曼纳（Charles Lamanna）本月初表示，逐行读写代码的时代已经过去，未来开发者将更多通过自然语言向 AI 描述软件需求，由系统自动生成并转换为可运行代码。拉曼纳认为，这一转变过程，类似于汇编语言逐渐被高级编程语言" data-title="段永平：Claude 已经写了 99% 的代码，码农的工作大概是没了" data-date="12-08 10:08" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-08 10:08</span>
          <span class="news-item-title">段永平：Claude 已经写了 99% 的代码，码农的工作大概是没了</span>
          <span class="news-value-point">💡 IT之家 12 月 8 日消息，投资人段永平 12 月 7 日在社交平台回复一位自称“半年没写代码了”的网友时表示：“现在还写什么代码啊</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025492/man-utd-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Man Utd latest: Is Pochettino right about team spirit turnaround?" data-title="Man Utd latest: Is Pochettino right about team spirit turnaround?" data-date="12-08 19:16" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-08 19:16</span>
          <span class="news-item-title">曼联最新消息：波切蒂诺关于球队精神面貌转变的说法是否正确？</span>
          <span class="news-item-title-en">Man Utd latest: Is Pochettino right about team spirit turnaround?</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13621154/champions-league-talking-points-man-citys-rodri-reunion-antonio-nusas-audition-and-aston-villas-brian-madjo-misses-out-vs-psg" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="CL talking points: Man City&#39;s Rodri reunion, Nusa&#39;s PL audition at Man Utd" data-title="CL talking points: Man City&#39;s Rodri reunion, Nusa&#39;s PL audition at Man Utd" data-date="12-08 18:08" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-08 18:08</span>
          <span class="news-item-title">欧冠联赛谈论要点：曼城的罗德里重聚，努萨在曼联的英超试水</span>
          <span class="news-item-title-en">CL talking points: Man City's Rodri reunion, Nusa's PL audition at Man Utd</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13519251/declan-rice-contract-arsenal-midfielder-extends-deal-at-premier-league-champions-until-2031-with-option-of-further-year" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="德克兰·赖斯与阿森纳签下了一份新的长期合同。" data-title="Rice signs new Arsenal contract until 2031" data-date="12-08 18:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-08 18:00</span>
          <span class="news-item-title">赖斯与阿森纳签下新合同，至 2031 年</span>
          <span class="news-item-title-en">Rice signs new Arsenal contract until 2031</span>
          <span class="news-value-point">💡 德克兰·赖斯与阿森纳签下了一份新的长期合同</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13519251/declan-rice-contract-arsenal-midfielder-extends-deal-at-premier-league-champions-until-2031-with-option-of-further-year" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="德克兰·赖斯与阿森纳签下了一份新的长期合同。" data-title="Rice signs new Arsenal contract until 2031" data-date="12-08 18:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-08 18:00</span>
          <span class="news-item-title">赖斯与阿森纳签下新合同，至 2031 年</span>
          <span class="news-item-title-en">Rice signs new Arsenal contract until 2031</span>
          <span class="news-value-point">💡 德克兰·赖斯与阿森纳签下了一份新的长期合同</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13596475/declan-rice-arsenals-total-player-and-105m-bargain-can-unlock-more-levels-after-agreeing-new-contract" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="阿森纳的克伦克家族老板通常不参与转会交易。但说到德克兰·赖斯，以及首次为一名球员花费1亿英镑的可能性，他们需要确定这是一笔明智的投资。" data-title="How Arsenal&#39;s &#39;total player&#39; Rice became £105m bargain" data-date="12-08 18:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-08 18:00</span>
          <span class="news-item-title">阿森纳的“全能球员”赖斯是如何以 1.05 亿英镑的超值价格加盟的</span>
          <span class="news-item-title-en">How Arsenal's 'total player' Rice became £105m bargain</span>
          <span class="news-value-point">💡 阿森纳的克伦克家族老板通常不参与转会交易</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-08/10744948.shtml" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="今年，意大利重要的公立教学和科研医院之一——米兰综合医院引入两套中国手术机器人，成为意大利首家引入中国手术机器人的公立医院。中国高端医疗装备正在加快走进欧洲临床，成为观察中国科技出海向更高专业门槛领域拓展的一个新窗口。" data-title="中国手术机器人在意大利“上岗”" data-date="12-08 16:35" data-source="中国新闻网">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-08 16:35</span>
          <span class="news-item-title">中国手术机器人在意大利“上岗”</span>
          <span class="news-value-point">💡 今年，意大利重要的公立教学和科研医院之一——米兰综合医院引入两套中国手术机器人，成为意大利首家引入中国手术机器人的公立医院</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c68x0711jdylo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="易卜拉欣·姆巴耶让阿斯顿维拉对未来充满了期待，但他周二在欧冠赛场上能否成为对阵前俱乐部巴黎圣日耳曼的关键人物呢？" data-title="Speed merchant Mbaye only getting started at Villa" data-date="12-08 16:22" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-08 16:22</span>
          <span class="news-item-title">速度之王姆巴耶在阿斯顿维拉才刚刚起步</span>
          <span class="news-item-title-en">Speed merchant Mbaye only getting started at Villa</span>
          <span class="news-value-point">💡 易卜拉欣·姆巴耶让阿斯顿维拉对未来充满了期待，但他周二在欧冠赛场上能否成为对阵前俱乐部巴黎圣日耳曼的关键人物呢</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/hibernian-vs-rangers/report/558432" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在与希伯尼安的混乱对决中，莱恩·纳德里在点球点梅开二度，帮助球队以 2-1 获胜，让流浪者重回苏格兰超级联赛榜首。" data-title="Penalties, retakes, red cards and VAR drama as Rangers go top at Hibs" data-date="12-08 05:50" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-08 05:50</span>
          <span class="news-item-title">点球、补射、红牌和VAR戏剧性一幕，流浪者队在希伯尼安队的主场登上榜首</span>
          <span class="news-item-title-en">Penalties, retakes, red cards and VAR drama as Rangers go top at Hibs</span>
          <span class="news-value-point">💡 在与希伯尼安的混乱对决中，莱恩·纳德里在点球点梅开二度，帮助球队以 2-1 获胜，让流浪者重回苏格兰超级联赛榜首</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13621340/man-city-charges-enzo-maresca-has-no-exit-clause-in-event-of-sanctions-paper-talk" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="周二报纸的热门报道和转移谣言……" data-title="Papers: Maresca has no Man City exit clause in event of sanctions" data-date="12-08 05:45" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-08 05:45</span>
          <span class="news-item-title">报纸：如果曼城受到制裁，马雷斯卡没有离队条款</span>
          <span class="news-item-title-en">Papers: Maresca has no Man City exit clause in event of sanctions</span>
          <span class="news-value-point">💡 周二报纸的热门报道和转移谣言……</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13621093/fa-cup-third-round-draw-man-utd-face-chelsea-liverpool-go-to-nottingham-forest-and-non-league-barrow-get-premier-league-opponents" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼联在英格兰足总杯第三轮抽签中抽中了切尔西。" data-title="Man Utd face trip to Chelsea in FA Cup third round" data-date="12-08 03:10" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-08 03:10</span>
          <span class="news-item-title">曼联将在足总杯第三轮客场挑战切尔西</span>
          <span class="news-item-title-en">Man Utd face trip to Chelsea in FA Cup third round</span>
          <span class="news-value-point">💡 曼联在英格兰足总杯第三轮抽签中抽中了切尔西</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/ckvg241m46y5o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="独立委员会关于曼城财务违规行为的报告长达958页，其中隐藏着一些令人震惊的细节。" data-title="The unexpected and surprising details in the 958-page Man City document" data-date="12-08 02:37" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-08 02:37</span>
          <span class="news-item-title">958页曼城文件中令人意想不到和惊讶的细节</span>
          <span class="news-item-title-en">The unexpected and surprising details in the 958-page Man City document</span>
          <span class="news-value-point">💡 独立委员会关于曼城财务违规行为的报告长达958页，其中隐藏着一些令人震惊的细节</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13593363/man-city-charges-latest-live-updates-appeal-news-and-reaction-after-guilty-verdict-from-independent-commission" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Man City charges latest: Football regulator investigating club executives" data-title="Man City charges latest: Football regulator investigating club executives" data-date="12-08 01:42" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-08 01:42</span>
          <span class="news-item-title">曼城指控最新消息：足球监管机构正在调查俱乐部高管</span>
          <span class="news-item-title-en">Man City charges latest: Football regulator investigating club executives</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13279303/everton-transfers-latest-news-rumours-and-gossip-live-updates-goals-and-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Everton latest: Pickford fined £86k for driving offence" data-title="Everton latest: Pickford fined £86k for driving offence" data-date="12-08 00:16" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-08 00:16</span>
          <span class="news-item-title">埃弗顿最新消息：皮克福德因交通违章被罚款 8.6 万英镑</span>
          <span class="news-item-title-en">Everton latest: Pickford fined £86k for driving offence</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cw5y1vjy4r52o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼联认为，英超联赛拒绝在与考文垂的延期比赛前给予他们更多热身时间，是导致莱尼·约罗（Leny Yoro）肌肉受伤的原因。" data-title="Pochettino criticises Premier League over Yoro injury" data-date="12-07 23:56" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-07 23:56</span>
          <span class="news-item-title">波切蒂诺批评英超联赛导致约罗受伤</span>
          <span class="news-item-title-en">Pochettino criticises Premier League over Yoro injury</span>
          <span class="news-value-point">💡 曼联认为，英超联赛拒绝在与考文垂的延期比赛前给予他们更多热身时间，是导致莱尼·约罗（Leny Yoro）肌肉受伤的原因</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c39w9qx4ydpzo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼城主教练恩佐·马雷斯卡（Enzo Maresca）表示，当他接替佩普·瓜迪奥拉（Pep Guardiola）时，“没有与俱乐部谈论”其财务指控，并“完全信任”俱乐部负责人。" data-title="Maresca &#39;did not speak&#39; about Man City charges when joining" data-date="12-07 23:07" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-07 23:07</span>
          <span class="news-item-title">马雷斯卡在加盟时“未提及”曼城的指控</span>
          <span class="news-item-title-en">Maresca 'did not speak' about Man City charges when joining</span>
          <span class="news-value-point">💡 曼城主教练恩佐·马雷斯卡（Enzo Maresca）表示，当他接替佩普·瓜迪奥拉（Pep Guardiola）时，“没有与俱乐部谈论”其财务指控…</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cmwy8xzq5vwdo/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zonghe" data-summary="梁杰财下班乘搭地铁回家途中遭三名青少年袭击，当中包括一名12岁男童。他们分别被控谋杀、企图谋杀及袭击等罪名。" data-title="纽约中国移民厨师梁杰财遇害案，目前已知的案情" data-date="12-08 20:28" data-source="BBC">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-08 20:28</span>
          <span class="news-item-title">纽约中国移民厨师梁杰财遇害案，目前已知的案情</span>
          <span class="news-value-point">💡 梁杰财下班乘搭地铁回家途中遭三名青少年袭击，当中包括一名12岁男童</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-08/10745086.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网太原12月8日电 (记者 杨杰英)寒潮来袭，中国北方天然气保供进入关键时期。记者8日从中国石油华北油田山西煤层气分公司获悉，在山西沁水盆地，华北油田煤层气田日产气量持续保持在700万立方米以上，为华中和华北地区冬季保供增添一股“底气”。" data-title="山西煤层气产量创新高 冬季保供再添“底气”" data-date="12-08 20:18" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-08 20:18</span>
          <span class="news-item-title">山西煤层气产量创新高 冬季保供再添“底气”</span>
          <span class="news-value-point">💡 中新网太原12月8日电 (记者 杨杰英)寒潮来袭，中国北方天然气保供进入关键时期</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/video-games/gamestops-controversial-game-informer-vault-auction-returns-to-ebay-after-earlier-policy-violation-takedown-hits-usd100-million-again-in-an-hour-huge-14-000-memorabilia-collection-available-for-purchase-with-huge-running-price-tag-despite-criticism" target="_blank" rel="noopener" data-cat="zonghe" data-summary="据报道，eBay 已叫停 GameStop 备受争议的纪念品拍卖，当时拍卖金额已达到 1 亿美元。这些纪念品由《Game Informer》杂志的员工在 30 多年里积累而成，总数超过 1.4 万件。" data-title="GameStop’s controversial Game Informer Vault auction returns to eBay after earlier ‘policy violation’ takedown, hits $100 million again in an hour" data-date="12-08 20:10" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-08 20:10</span>
          <span class="news-item-title">GameStop的Game Informer Vault争议性拍卖在早些时候因“违反政策”而被下架后重返eBay，一小时内再次拍出1亿美元的高价。</span>
          <span class="news-item-title-en">GameStop’s controversial Game Informer Vault auction returns to eBay after earlier ‘policy violation’ takedown, hits $100 million again in an hour</span>
          <span class="news-value-point">💡 据报道，eBay 已叫停 GameStop 备受争议的纪念品拍卖，当时拍卖金额已达到 1 亿美元</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/038/890.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 8 日消息，工业和信息化部今日发布通知，公开征求《电动汽车碰撞后安全要求》等四项强制性国家标准的意见。征求意见截止日期为 2027 年 1 月 7 日。其中，《电动汽车碰撞后安全要求》由推荐性国家标准升级为强制性国家标准。该标准适用于带有 B 级电压电路的纯电动汽车和混合动力电动汽车，不适用于燃料电池电动汽车。新版标准针对碰撞后的电安全提出了更细化的要求。新增了电弧防护要求，规定碰撞过程中高压系统存在电弧现象，且碰撞后有明显烧蚀或熔痕痕迹的，判定为不符合要求。标准更新了电压、接触能量和稳态接触电流的测量方法。要求碰撞后 B 级电压电路间的接触能量不大于 0.2J（焦耳），稳态接触电流不超过 3.5mA（交流）和 10mA（直流）。IT之家注：B 级电压是指最大工作电压大于" data-title="工信部公开征求《电动汽车碰撞后安全要求》等四项国标意见，新增高压电弧防护考核" data-date="12-08 20:08" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-08 20:08</span>
          <span class="news-item-title">工信部公开征求《电动汽车碰撞后安全要求》等四项国标意见，新增高压电弧防护考核</span>
          <span class="news-value-point">💡 IT之家 12 月 8 日消息，工业和信息化部今日发布通知，公开征求《电动汽车碰撞后安全要求》等四项强制性国家标准的意见</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/038/888.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 8 日消息，京东官方今日宣布，近日北方多地大幅降温，特推出“升温专送”服务。用户可在京东 App 的秒送频道选择该专送服务，点购热餐、热饮等冬季外卖商品。该服务目前仅面向京东外卖全职骑手，通过配备带加热功能的餐箱，减少配送途中的热量流失，首批复盖北京、天津、哈尔滨、沈阳、长春、大连、石家庄、保定、廊坊共九座城市。据京东介绍，加热餐箱采用三层结构设计，分别为 PVC 防水涂层、EPE 环保发泡以及石墨烯发热层。发热层可释放 8-15um 远红外线，采用面状热源设计，使热量均匀覆盖餐箱内部。在对照实测中，两份初始温度均为 70℃ 的辣椒炒肉沿相同路线模拟配送。20 分钟后，普通餐箱温度下降，而加热餐箱内温度仍保持在 70℃，比普通餐箱高出 20℃。即使在 60 分钟以上的超远" data-title="京东外卖上线加热餐箱“升温专送”：首批复盖北京等 9 城，对比实测 20 分钟温差 20℃" data-date="12-08 20:03" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-08 20:03</span>
          <span class="news-item-title">京东外卖上线加热餐箱“升温专送”：首批复盖北京等 9 城，对比实测 20 分钟温差 20℃</span>
          <span class="news-value-point">💡 IT之家 12 月 8 日消息，京东官方今日宣布，近日北方多地大幅降温，特推出“升温专送”服务</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/gadgets/1050689/2026-laptops-year-in-review-macbook-neo-windows-pc-nvidia" target="_blank" rel="noopener" data-cat="zonghe" data-summary="对于笔记本电脑来说，这是不寻常的一年。一方面，制造商和芯片制造商之间的竞争达到了令人难以置信的程度，优秀的选择比以往任何时候都多。另一方面，内存大灾难（RAMageddon）对" data-title="Laptops in 2026 are all about the haves and the have" data-date="12-08 20:00" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-08 20:00</span>
          <span class="news-item-title">2026年的笔记本电脑都与“有”和“有”有关。</span>
          <span class="news-item-title-en">Laptops in 2026 are all about the haves and the have</span>
          <span class="news-value-point">💡 对于笔记本电脑来说，这是不寻常的一年</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/tech/1051801/instagram-meta-sextortion-scam-accounts-teens-parent-alerts" target="_blank" rel="noopener" data-cat="zonghe" data-summary="当青少年用户与可能属于性勒索诈骗者的账户互动时，Instagram已经会向他们发出警告，现在它也将开始向家长通报。这些提醒旨在让家长了解发生了什么，提供支持资源，以及" data-title="Instagram will alert parents when teens interact with likely sextortion scammers" data-date="12-08 20:00" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-08 20:00</span>
          <span class="news-item-title">当青少年与疑似性勒索诈骗者互动时，Instagram将向家长发出警报</span>
          <span class="news-item-title-en">Instagram will alert parents when teens interact with likely sextortion scammers</span>
          <span class="news-value-point">💡 当青少年用户与可能属于性勒索诈骗者的账户互动时，Instagram已经会向他们发出警告，现在它也将开始向家长通报</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/038/887.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 8 日消息，《王者荣耀》官方今日发布声明，称近期发现部分尚未公开的游戏内容遭到提前泄露，且相关信息中混杂着较多不实消息。官方表示，经过调查取证，已经锁定泄露源头，将严肃追究相关人员的法律责任。官方在声明中指出，遭泄露的未公开内容目前仍处于打磨阶段，并不代表最终效果。此类泄露行为不仅可能影响玩家对游戏内容的真实体验与感受，还可能对相关内容后续上线节奏造成影响。针对上述情况，《王者荣耀》表示，对游戏内容泄密行为始终采取零容忍态度，目前已完成相关调查取证并锁定泄露源头，将依法追究其法律责任，绝不姑息。官方同时呼吁玩家以正式发布的信息为准，不转发、不扩散未经证实的内容及相关传言，并感谢玩家的理解与支持。IT之家后续将保持关注。" data-title="腾讯《王者荣耀》：已锁定未公开游戏内容泄露源头，将追究法律责任" data-date="12-08 19:55" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-08 19:55</span>
          <span class="news-item-title">腾讯《王者荣耀》：已锁定未公开游戏内容泄露源头，将追究法律责任</span>
          <span class="news-value-point">💡 IT之家 12 月 8 日消息，《王者荣耀》官方今日发布声明，称近期发现部分尚未公开的游戏内容遭到提前泄露，且相关信息中混杂着较多不实消息</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/038/880.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 8 日消息，世嘉如龙工作室旗下游戏《异于天堂》完整版剧情预告片今日正式公布。该预告片汇集了此前公开的“小仓篇”“热海篇”“新宿篇”等不同篇章内容，展现了游戏横跨 1915 年至 1965 年、涉及五个时代和五座城市的故事。IT之家注：《异于天堂》将于 2027 年 1 月 15 日发售，登陆 Xbox Series X|S、Xbox on PC、Xbox Cloud、PC（Steam）及 PlayStation 5 平台，同时加入 Xbox Game Pass。价格方面，本作在 Steam 国区标准版价格 298 元，豪华版价格 398 元，豪华版除了游戏本体外，还包括原创服装（大东真）、4 种武器套装、4 位熟练演奏家套装、3 种舞台效果套装、特殊宣传海报、唱片机（游戏" data-title="世嘉《异于天堂》完整剧情预告片公布，2027 年 1 月 15 日发售" data-date="12-08 19:51" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-08 19:51</span>
          <span class="news-item-title">世嘉《异于天堂》完整剧情预告片公布，2027 年 1 月 15 日发售</span>
          <span class="news-value-point">💡 IT之家 12 月 8 日消息，世嘉如龙工作室旗下游戏《异于天堂》完整版剧情预告片今日正式公布</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-08/10745071.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网太原12月8日电 (记者 李庭耀)记者8日从中共山西省委宣传部、山西省人民政府新闻办公室举行的“晋享惠民”系列政策吹风会(第一场)获悉，依托“昆仑”主动侦查打击模式，今年以来山西全省公安机关共破获食品药品、假冒伪劣领域刑事案件1473起，抓获犯罪嫌疑人1697名，打掉生产窝点32个，涉案价值4.5亿余元。" data-title="今年以来山西破获食药假冒伪劣刑事案件1473起 涉案4.5亿余元" data-date="12-08 19:35" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-08 19:35</span>
          <span class="news-item-title">今年以来山西破获食药假冒伪劣刑事案件1473起 涉案4.5亿余元</span>
          <span class="news-value-point">💡 中新网太原12月8日电 (记者 李庭耀)记者8日从中共山西省委宣传部、山西省人民政府新闻办公室举行的“晋享惠民”系列政策吹风会(第一场)获悉，依…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-08/10745057.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新社黑龙江抚远12月8日电 (韩雪)12月8日，黑龙江出入境边防检查总站乌苏镇边境派出所民警持续开展界江常态化巡查，追踪监测此前现身冰面的一只野生东北虎，暂未发现该老虎踪迹。" data-title="野生东北虎现踪中俄界江冰面" data-date="12-08 19:35" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-08 19:35</span>
          <span class="news-item-title">野生东北虎现踪中俄界江冰面</span>
          <span class="news-value-point">💡 中新社黑龙江抚远12月8日电 (韩雪)12月8日，黑龙江出入境边防检查总站乌苏镇边境派出所民警持续开展界江常态化巡查，追踪监测此前现身冰面的一只…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/038/840.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 8 日消息，特斯拉负责电池生产的副总裁 Bonne Eggleston 大约一个月前离职，据“极片 Lab”公众号今日爆料，这名副总裁离职后没有继任者接替。同时，特斯拉撤销了独立的 4680 电池团队，该业务不再作为独立部门向马斯克汇报，相关人员划归制造高级副总裁朱晓彤、车辆工程副总裁 Lars Moravy 等管理。IT之家从原报道获悉，Bonne 于 2017 年加入特斯拉。2024 年，Bonne 成为特斯拉早期三电负责人、4680 电池项目总负责人 Drew Baglino 的继任者，接手 4680 电池和电池材料部门，直接向马斯克汇报。如今 Bonne 离职后，独立电池部门也随之解散。这意味着特斯拉对 4680 电池项目的重视程度已经发生了重大变化。" data-title="消息称特斯拉解散 4680 电池团队，人员分流至其他部门" data-date="12-08 19:21" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-08 19:21</span>
          <span class="news-item-title">消息称特斯拉解散 4680 电池团队，人员分流至其他部门</span>
          <span class="news-value-point">💡 IT之家 12 月 8 日消息，特斯拉负责电池生产的副总裁 Bonne Eggleston 大约一个月前离职，据“极片 Lab”公众号今日爆料，…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/038/839.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 8 日消息，雷蛇官方宣布，全新的毒蝰 V4 专业版 [碳纤维] 将于今晚 20:00 正式开售，官方定价 1999 元（IT之家注：炼狱蝰蛇 V4 Pro 碳纤维版此前已开售，同样 1999 元）。据雷蛇官方介绍，碳纤维版本的最大变化在于外壳材质。毒蝰 V4 专业版碳纤维版采用干式碳纤维外壳，重量进一步降至 47 克，相比普通版黑色款的 49 克减轻约 2 克。毒蝰 V4 专业版搭载第三代 Razer Focus Pro 50K 光学传感器，最高支持 50000 DPI，配备第四代 Razer 光学鼠标微动，标称寿命约 1 亿次点击，并采用 Razer 光学鼠标滚轮。京东雷蛇（Razer）毒蝰 V4 专业版 碳纤维无线鼠标碳纤维 47g 轻量化 50K 传感器 无线 8K" data-title="雷蛇毒蝰 V4 专业版 [碳纤维] 今日开售：重量降至约 47 克，1999 元" data-date="12-08 19:16" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-08 19:16</span>
          <span class="news-item-title">雷蛇毒蝰 V4 专业版 [碳纤维] 今日开售：重量降至约 47 克，1999 元</span>
          <span class="news-value-point">💡 IT之家 12 月 8 日消息，雷蛇官方宣布，全新的毒蝰 V4 专业版 [碳纤维] 将于今晚 20:00 正式开售，官方定价 1999 元（IT…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/video-games/retro-gaming/redditor-doubles-a-usd30-geforce-gtx-970-to-8gb-of-vram-with-a-philips-clothes-iron-soldering-a-single-resistor-unlocks-nvidias-built-in-vbios-profile" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Reddit 网友使用简单工具将 GeForce GTX 970 显卡从 4 GB 升级到 8 GB VRAM——得益于内置内存配置文件，操作出奇地简单。" data-title="Redditor doubles a $30 GeForce GTX 970 to 8GB of VRAM with a Philips clothes iron" data-date="12-08 19:15" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-08 19:15</span>
          <span class="news-item-title">Reddit 网友用飞利浦熨斗将 30 美元的 GeForce GTX 970 的 VRAM 翻倍至 8GB</span>
          <span class="news-item-title-en">Redditor doubles a $30 GeForce GTX 970 to 8GB of VRAM with a Philips clothes iron</span>
          <span class="news-value-point">💡 Reddit 网友使用简单工具将 GeForce GTX 970 显卡从 4 GB 升级到 8 GB VRAM——得益于内置内存配置文件，操作出…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-08/10745058.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新社北京12月8日电 (记者 刘文文)随着2027年元旦假期临近，中国旅游市场热度攀升。在线旅游平台同程旅行8日发布的《2027元旦假期旅行趋势预测报告》显示，目前，该平台上“元旦”“跨年”等关键词搜索热度环比增长284%。" data-title="元旦假期临近 中国旅游市场持续升温" data-date="12-08 19:14" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-08 19:14</span>
          <span class="news-item-title">元旦假期临近 中国旅游市场持续升温</span>
          <span class="news-value-point">💡 中新社北京12月8日电 (记者 刘文文)随着2027年元旦假期临近，中国旅游市场热度攀升</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-08 20:29（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
