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
      <span>2026-12-08 10:23 抓取更新</span>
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
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×18 · 天空体育×11</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.chinanews.com.cn/gn/2026/12-08/10744677.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月8日电 据新疆生产建设兵团纪委监委消息：新疆生产建设兵团发展和改革委员会原党组成员、副主任梁琦涉嫌严重违纪违法，目前正接受新疆生产建设兵团纪委监委纪律审查和监察调查。" data-title="新疆生产建设兵团发展和改革委员会原副主任梁琦接受审查调查" data-date="12-08 10:12" data-source="中国新闻网">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
        <span class="hero-featured-date">🕒 12-08 10:12</span>
      </div>
      <h2 class="hero-featured-title">新疆生产建设兵团发展和改革委员会原副主任梁琦接受审查调查</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.ithome.com/1/038/388.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 8 日消息，投资人段永平 12 月 7 日在社交平台回复一位自称“半年没写代码了”的网友时表示：“现在还写什么代码啊？Claude 已经写了 99% 的代码了，码农的工作大概是没了啊。”段永平还表示，Ai 才开始，未必啥都比人强的。“我想写点想法，问了几个 Ai，在给了我十几二十几个答案后，最后我还是觉得我自己这么写比较有点意思。”他还称“几个 Ai 都夸我的想法更像我，真是蛮会拍牛屁的。”综合IT之家此前报道，微软 Copilot 负责人查尔斯 · 拉曼纳（Charles Lamanna）本月初表示，逐行读写代码的时代已经过去，未来开发者将更多通过自然语言向 AI 描述软件需求，由系统自动生成并转换为可运行代码。拉曼纳认为，这一转变过程，类似于汇编语言逐渐被高级编程语言" data-title="段永平：Claude 已经写了 99% 的代码，码农的工作大概是没了" data-date="12-08 10:08" data-source="IT之家">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-cn">🇨🇳 IT之家</span>
      </div>
      <p class="hero-sub-title">段永平：Claude 已经写了 99% 的代码，码农的工作大概是没了</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/football/hibernian-vs-rangers/report/558432" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在与希伯尼安的混乱对决中，莱恩·纳德里在点球点梅开二度，帮助球队以 2-1 获胜，让流浪者重回苏格兰超级联赛榜首。" data-title="Penalties, retakes, red cards and VAR drama as Rangers go top at Hibs" data-date="12-08 05:50" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">点球、补射、红牌和VAR戏剧性一幕，流浪者队在希伯尼安队的主场登上榜首</p>
    </a>
    <a class="hero-sub-card" href="https://www.chinanews.com.cn/sh/2026/12-08/10744679.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="12月1日，《咬文嚼字》编辑部发布“2026年十大流行语”，依次为：词元、手搓、××友好型、新大众××、夯爆了、不烧心、中国购物开箱、大结果、一人公司、中式DNA觉醒。其中，“手搓”位列第二，仅次于“词元”。" data-title="AI时代 手搓为何能成为年度流行语？" data-date="12-08 10:13" data-source="中国新闻网">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
      </div>
      <p class="hero-sub-title">AI时代 手搓为何能成为年度流行语？</p>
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
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-08/10744677.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月8日电 据新疆生产建设兵团纪委监委消息：新疆生产建设兵团发展和改革委员会原党组成员、副主任梁琦涉嫌严重违纪违法，目前正接受新疆生产建设兵团纪委监委纪律审查和监察调查。" data-title="新疆生产建设兵团发展和改革委员会原副主任梁琦接受审查调查" data-date="12-08 10:12" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-08 10:12</span>
          <span class="news-item-title">新疆生产建设兵团发展和改革委员会原副主任梁琦接受审查调查</span>
          <span class="news-value-point">💡 中新网12月8日电 据新疆生产建设兵团纪委监委消息：新疆生产建设兵团发展和改革委员会原党组成员、副主任梁琦涉嫌严重违纪违法，目前正接受新疆生产建…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-08/10744672.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月8日电 据最高人民检察院官方微博消息，水利部原党组成员、副部长田学斌涉嫌受贿一案，由国家监察委员会调查终结，移送检察机关审查起诉。最高人民检察院依法以涉嫌受贿罪对田学斌作出逮捕决定，并交由北京市人民检察院第一分院审查起诉。近日，北京市人民检察院第一分院已向北京市第一中级人民法院提起公诉。" data-title="水利部原党组成员、副部长田学斌被提起公诉" data-date="12-08 10:01" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-08 10:01</span>
          <span class="news-item-title">水利部原党组成员、副部长田学斌被提起公诉</span>
          <span class="news-value-point">💡 中新网12月8日电 据最高人民检察院官方微博消息，水利部原党组成员、副部长田学斌涉嫌受贿一案，由国家监察委员会调查终结，移送检察机关审查起诉</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-08/10744641.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="一张蓝图，怎么决定一座两千多万人口大城的未来？十年前，北京给出了一个历史性的方案。放弃“摊大饼”的老路，成为全国首个减量发展的超大城市。" data-title="《首善答卷·展翼十年∣落笔千年》" data-date="12-08 09:58" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-08 09:58</span>
          <span class="news-item-title">《首善答卷·展翼十年∣落笔千年》</span>
          <span class="news-value-point">💡 一张蓝图，怎么决定一座两千多万人口大城的未来</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-08/10744658.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="昨天(7日)，空军“八一”飞行表演队在珠海上空带来了精彩的空中飞行展示。6架歼-10战机同时拉烟，在空中不断变换队形，拖着红、黄、蓝三色彩烟画出一道道“彩虹”，在天空停留许久才散去。" data-title="飞行表演中战机拉的彩烟是什么？有没有污染？" data-date="12-08 09:41" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-08 09:41</span>
          <span class="news-item-title">飞行表演中战机拉的彩烟是什么？有没有污染？</span>
          <span class="news-value-point">💡 昨天(7日)，空军“八一”飞行表演队在珠海上空带来了精彩的空中飞行展示</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/07/us/politics/trump-dc-projects-public-money.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="特朗普总统在对华盛顿进行大刀阔斧的改造之际，悄然从日益难以追踪的收入来源中挪用公共资金。" data-title="Trump Says He’s Paying for His D.C. Projects. He’s Actually Using Public Money." data-date="12-08 09:23" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-08 09:23</span>
          <span class="news-item-title">特朗普声称他正在为自己的华盛顿特区项目出资。他实际上是在使用公共资金。</span>
          <span class="news-item-title-en">Trump Says He’s Paying for His D.C. Projects. He’s Actually Using Public Money.</span>
          <span class="news-value-point">💡 特朗普总统在对华盛顿进行大刀阔斧的改造之际，悄然从日益难以追踪的收入来源中挪用公共资金</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-08/10744618.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社联合国12月7日电 联合国安理会7日以13票赞成、0票反对、2票弃权的结果通过关于在武装冲突中保护医务人员和设施的决议。美国和俄罗斯投了弃权票。中国常驻联合国代表傅聪在表决后作解释性发言强调，医务人员和设施不能成为军事行动的目标。" data-title="中国代表：医务人员和设施不能成为军事行动的目标" data-date="12-08 08:22" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-08 08:22</span>
          <span class="news-item-title">中国代表：医务人员和设施不能成为军事行动的目标</span>
          <span class="news-value-point">💡 中新社联合国12月7日电 联合国安理会7日以13票赞成、0票反对、2票弃权的结果通过关于在武装冲突中保护医务人员和设施的决议</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-08/10744615.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月8日电 据日本共同社援引相关人士7日报道，日本政府已开始协调2027财年防卫省预算案，规模或将突破10万亿日元，创历史新高。" data-title="日本2027财年防卫费或突破10万亿日元创新高 民众广泛担忧" data-date="12-08 08:10" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-08 08:10</span>
          <span class="news-item-title">日本2027财年防卫费或突破10万亿日元创新高 民众广泛担忧</span>
          <span class="news-value-point">💡 中新网12月8日电 据日本共同社援引相关人士7日报道，日本政府已开始协调2027财年防卫省预算案，规模或将突破10万亿日元，创历史新高</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/07/us/politics/trump-fund-raising-secret-donors.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="2025年，特朗普的政治运作筹集了超过5亿的资金，他将这笔钱的大部分用于他失败的中期选举竞选活动。" data-title="Trump Team Raised Over $250 Million in His First Year From Secret Donors" data-date="12-08 07:38" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-08 07:38</span>
          <span class="news-item-title">特朗普团队在其第一年从秘密捐款人那里筹集了超过2.5亿美元的资金</span>
          <span class="news-item-title-en">Trump Team Raised Over $250 Million in His First Year From Secret Donors</span>
          <span class="news-value-point">💡 2025年，特朗普的政治运作筹集了超过5亿的资金，他将这笔钱的大部分用于他失败的中期选举竞选活动</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-08/10744603.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="近日，央视新闻披露了一起特大走私人类遗传资源材料案，查证走私出境孕妇血样3.8万余份，另有2000余管血样在境内被截下。目前案件已移送检察机关审查起诉。" data-title="3.8万余份孕妇血样被非法走私出境 国家安全部最新提示" data-date="12-08 07:26" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-08 07:26</span>
          <span class="news-item-title">3.8万余份孕妇血样被非法走私出境 国家安全部最新提示</span>
          <span class="news-value-point">💡 近日，央视新闻披露了一起特大走私人类遗传资源材料案，查证走私出境孕妇血样3.8万余份，另有2000余管血样在境内被截下</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-08/10744602.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月8日电 据路透社报道，当地时间12月7日，乌克兰总统泽连斯基在英国访问期间，呼吁美国停止在俄乌之间采取平衡的外交策略，并表示美国应果断支持乌克兰。" data-title="泽连斯基：无法判断特朗普是不是“朋友”" data-date="12-08 07:18" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-08 07:18</span>
          <span class="news-item-title">泽连斯基：无法判断特朗普是不是“朋友”</span>
          <span class="news-value-point">💡 中新网12月8日电 据路透社报道，当地时间12月7日，乌克兰总统泽连斯基在英国访问期间，呼吁美国停止在俄乌之间采取平衡的外交策略，并表示美国应果…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/07/us/politics/trump-government-shutdown-ukraine-aid.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="特朗普总统在资金即将到期前几天在社交媒体上发出威胁。" data-title="Trump Threatens to Halt Ukraine Aid if Government Shuts Down" data-date="12-08 06:59" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-08 06:59</span>
          <span class="news-item-title">特朗普威胁称，如果政府关门，将停止对乌克兰的援助</span>
          <span class="news-item-title-en">Trump Threatens to Halt Ukraine Aid if Government Shuts Down</span>
          <span class="news-value-point">💡 特朗普总统在资金即将到期前几天在社交媒体上发出威胁</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-08/10744601.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月8日电 据卡塔尔半岛电视台等外媒7日报道，伊朗原子能组织主席伊斯拉米表示，伊朗最高领袖穆杰塔巴未授权开展核谈判，伊方目前也并无相关计划。" data-title="外媒：伊朗方面称最高领袖穆杰塔巴未授权开展核谈判" data-date="12-08 06:51" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-08 06:51</span>
          <span class="news-item-title">外媒：伊朗方面称最高领袖穆杰塔巴未授权开展核谈判</span>
          <span class="news-value-point">💡 中新网12月8日电 据卡塔尔半岛电视台等外媒7日报道，伊朗原子能组织主席伊斯拉米表示，伊朗最高领袖穆杰塔巴未授权开展核谈判，伊方目前也并无相关计…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-08/10744600.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社纽约12月7日电 (记者 王帆)美国特斯拉公司与太空探索技术公司(SpaceX)7日宣布，终止双方合并业务的谈判并解散各自成立的特别委员会。" data-title="特斯拉与SpaceX宣布终止合并谈判" data-date="12-08 06:50" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-08 06:50</span>
          <span class="news-item-title">特斯拉与SpaceX宣布终止合并谈判</span>
          <span class="news-value-point">💡 中新社纽约12月7日电 (记者 王帆)美国特斯拉公司与太空探索技术公司(SpaceX)7日宣布，终止双方合并业务的谈判并解散各自成立的特别委员会</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-08/10744597.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="据也门胡塞武装方面当地时间7日消息，沙特阿拉伯战机当天对也门多地发动空袭，造成至少6人死亡。" data-title="胡塞武装称沙特空袭也门多地 致6人死亡" data-date="12-08 06:12" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-08 06:12</span>
          <span class="news-item-title">胡塞武装称沙特空袭也门多地 致6人死亡</span>
          <span class="news-value-point">💡 据也门胡塞武装方面当地时间7日消息，沙特阿拉伯战机当天对也门多地发动空袭，造成至少6人死亡</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/07/us/politics/haley-stevens-trump-meeting.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="这位密歇根州众议员因在州参议院选举中迟迟不肯支持共和党候选人而惹怒了本党，她表示预计本周将前往白宫拜访总统。" data-title="Haley Stevens, Democratic Outcast, Plans to Meet With Trump" data-date="12-08 06:00" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-08 06:00</span>
          <span class="news-item-title">民主党弃儿海莉·史蒂文斯计划与特朗普会面</span>
          <span class="news-item-title-en">Haley Stevens, Democratic Outcast, Plans to Meet With Trump</span>
          <span class="news-value-point">💡 这位密歇根州众议员因在州参议院选举中迟迟不肯支持共和党候选人而惹怒了本党，她表示预计本周将前往白宫拜访总统</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.ithome.com/1/038/388.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 8 日消息，投资人段永平 12 月 7 日在社交平台回复一位自称“半年没写代码了”的网友时表示：“现在还写什么代码啊？Claude 已经写了 99% 的代码了，码农的工作大概是没了啊。”段永平还表示，Ai 才开始，未必啥都比人强的。“我想写点想法，问了几个 Ai，在给了我十几二十几个答案后，最后我还是觉得我自己这么写比较有点意思。”他还称“几个 Ai 都夸我的想法更像我，真是蛮会拍牛屁的。”综合IT之家此前报道，微软 Copilot 负责人查尔斯 · 拉曼纳（Charles Lamanna）本月初表示，逐行读写代码的时代已经过去，未来开发者将更多通过自然语言向 AI 描述软件需求，由系统自动生成并转换为可运行代码。拉曼纳认为，这一转变过程，类似于汇编语言逐渐被高级编程语言" data-title="段永平：Claude 已经写了 99% 的代码，码农的工作大概是没了" data-date="12-08 10:08" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-08 10:08</span>
          <span class="news-item-title">段永平：Claude 已经写了 99% 的代码，码农的工作大概是没了</span>
          <span class="news-value-point">💡 IT之家 12 月 8 日消息，投资人段永平 12 月 7 日在社交平台回复一位自称“半年没写代码了”的网友时表示：“现在还写什么代码啊</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/038/386.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 8 日消息，AMD 当地时间 7 日宣布收购总部位于波兰华沙的 Robotec.ai。这家企业在机器人和自动驾驶车辆仿真领域拥有深厚的专业知识，拥有端到端的仿真工具堆栈。随着人工智能逐渐应用于物理世界，开发可靠的机器人和自主系统需要在复杂多变的环境中进行广泛的测试。仿真技术使开发人员能够在部署前评估运行条件、识别潜在故障、改进系统。AMD 表示此举将扩展其物理 AI 能力，并加速在 AMD 硬件上开发和部署机器人和自主系统。通过吸收 Robotec.ai 的仿真专业知识，AMD 可以简化仿真工作流程，降低集成复杂性，并帮助客户更快地将机器人和自主系统推向市场。" data-title="AMD 收购机器人仿真技术企业 Robotec.ai" data-date="12-08 10:08" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-08 10:08</span>
          <span class="news-item-title">AMD 收购机器人仿真技术企业 Robotec.ai</span>
          <span class="news-value-point">💡 IT之家 12 月 8 日消息，AMD 当地时间 7 日宣布收购总部位于波兰华沙的 Robotec.ai</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/038/385.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 8 日消息，微软当地时间 12 月 5 日发布了一套本地 AI 模型，能够替用户操作安卓应用。这套模型统一命名为 Sico-GUI，一共有四种参数规格，参数量分别为 8 亿、20 亿、40 亿和 90 亿。比较特别的是，Sico-GUI 没有基于自家 Phi Silica 或 MAI 系列，而是以阿里 Qwen3.5 模型为基础开发。早在今年 3 月就有消息，轻量版 Qwen3.5 可以流畅跑在手机上，但当时大多用来做通用对话。现在微软找到了一个新方向。Sico-GUI 的工作方式：截取屏幕画面，识别当前界面内容，再根据用户的指令判断下一步操作，实现点击按钮、滑动页面、输入文字等动作。举个例子，用户可以让它打开手机上的 YouTube，或是关闭 Wi‑Fi。因为是本地运行" data-title="微软发布 Sico-GUI 本地 AI 模型：基于阿里千问 3.5，可自主操作安卓应用" data-date="12-08 10:05" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-08 10:05</span>
          <span class="news-item-title">微软发布 Sico-GUI 本地 AI 模型：基于阿里千问 3.5，可自主操作安卓应用</span>
          <span class="news-value-point">💡 IT之家 12 月 8 日消息，微软当地时间 12 月 5 日发布了一套本地 AI 模型，能够替用户操作安卓应用</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/038/383.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 8 日消息，据《纽约时报》当地时间昨日报道，Meta 同日表示将不再要求政府官员就参与数据中心项目签署保密协议。为建立当地社区的信任，该企业从今年 8 月开始考虑这一改变。Meta 在相关声明中提到：地方官员应当能够公开分享这些信息，并回答其所代表民众提出的问题。在过去的几周里，我们已就终止与各数据中心所在地州及地方政府之间的现有保密协议采取行动，今后也将继续评估现有保密协议。▲ Meta 美国内华达州 Kuna 数据中心IT之家注意到，Meta 的友商中微软早在今年 3 月就宣布终止与地方政府签署保密协议，亚马逊 AWS、谷歌也在今年 10 月作出了此类决定，OpenAI 则在 11 月表示将严格限定开发方要求公职人员签署保密协议的情形。另一方面，美国众议院司法委员会资" data-title="Meta 跟随友商脚步，不再要求政府官员就数据中心项目签署保密协议" data-date="12-08 10:02" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-08 10:02</span>
          <span class="news-item-title">Meta 跟随友商脚步，不再要求政府官员就数据中心项目签署保密协议</span>
          <span class="news-value-point">💡 IT之家 12 月 8 日消息，据《纽约时报》当地时间昨日报道，Meta 同日表示将不再要求政府官员就参与数据中心项目签署保密协议</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/07/technology/tim-teter-nvidia-lawyer-testimony.html" target="_blank" rel="noopener" data-cat="keji" data-summary="英伟达首席法律顾问蒂姆·泰特（Tim Teter）告诉议员们，在黄仁勋承认与一名与中国情报部门有联系的女性有染之后，他不再确定黄仁勋的动机。" data-title="Nvidia’s Top Lawyer Says He Wonders if Affair Colored Jensen Huang’s Decisions" data-date="12-08 09:53" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-08 09:53</span>
          <span class="news-item-title">英伟达首席律师表示，他想知道婚外情是否影响了黄仁勋的决策</span>
          <span class="news-item-title-en">Nvidia’s Top Lawyer Says He Wonders if Affair Colored Jensen Huang’s Decisions</span>
          <span class="news-value-point">💡 英伟达首席法律顾问蒂姆·泰特（Tim Teter）告诉议员们，在黄仁勋承认与一名与中国情报部门有联系的女性有染之后，他不再确定黄仁勋的动机</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/515891.html" target="_blank" rel="noopener" data-cat="keji" data-summary="做出“影像云平台+大模型”长期运营新模式" data-title="1万例未公开病例盲测第一！讯飞医疗影像大模型登顶哈佛ReXrank" data-date="12-08 09:01" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-08 09:01</span>
          <span class="news-item-title">1万例未公开病例盲测第一！讯飞医疗影像大模型登顶哈佛ReXrank</span>
          <span class="news-value-point">💡 做出“影像云平台+大模型”长期运营新模式</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/515883.html" target="_blank" rel="noopener" data-cat="keji" data-summary="MiniMax M4还在发力" data-title="KV Cache成本狂降99.4%！MiniMax源神启动" data-date="12-08 08:50" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-08 08:50</span>
          <span class="news-item-title">KV Cache成本狂降99.4%！MiniMax源神启动</span>
          <span class="news-value-point">💡 MiniMax M4还在发力</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/games/1051715/acer-best-buy-atlas-8-handheld-price-hike" target="_blank" rel="noopener" data-cat="keji" data-summary="您是否对以 1300 美元的价格从宏碁那里买到当今最好的掌机游戏处理器感到兴奋？而配备英特尔 G3 Extreme 的微星掌机则需要 1800 美元。恐怕这不可能实现——事实证明，只有宏碁的首批产品" data-title="Confirmed: Acer and Best Buy’s $1,300 gaming handheld price was too good to be true" data-date="12-08 07:51" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-08 07:51</span>
          <span class="news-item-title">已确认：宏碁和百思买1300美元的游戏掌机价格好得令人难以置信</span>
          <span class="news-item-title-en">Confirmed: Acer and Best Buy’s $1,300 gaming handheld price was too good to be true</span>
          <span class="news-value-point">💡 您是否对以 1300 美元的价格从宏碁那里买到当今最好的掌机游戏处理器感到兴奋</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/07/instinct-and-doordash-team-up-for-agent-led-deliveries/" target="_blank" rel="noopener" data-cat="keji" data-summary="想让人工智能为您点一份墨西哥卷饼吗？Instinct与DoorDash之间的新合作关系有望将餐饮外卖的自动化提升到一个新的水平。" data-title="Instinct and DoorDash team up for agent" data-date="12-08 07:21" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-08 07:21</span>
          <span class="news-item-title">Instinct 与 DoorDash 携手为客服代表提供支持</span>
          <span class="news-item-title-en">Instinct and DoorDash team up for agent</span>
          <span class="news-value-point">💡 想让人工智能为您点一份墨西哥卷饼吗</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/07/us/politics/jd-vance-jensen-huang.html" target="_blank" rel="noopener" data-cat="keji" data-summary="与硅谷有着深厚渊源的副总统J·D·万斯在黄先生重任英伟达掌门人一事上发挥了关键作用。" data-title="Vance Defends Jensen Huang and Calls on Congress to Strengthen Export Controls" data-date="12-08 06:16" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-08 06:16</span>
          <span class="news-item-title">万斯为黄仁勋辩护，并呼吁国会加强出口管制</span>
          <span class="news-item-title-en">Vance Defends Jensen Huang and Calls on Congress to Strengthen Export Controls</span>
          <span class="news-value-point">💡 与硅谷有着深厚渊源的副总统J·D·万斯在黄先生重任英伟达掌门人一事上发挥了关键作用</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/investor-reportedly-sues-nvidia-over-jensen-huangs-reinstatement-claiming-he-lied-to-the-board-for-a-year-the-board-acts-at-his-direction-the-complaint-alleges" target="_blank" rel="noopener" data-cat="keji" data-summary="一位投资者已对英伟达董事会提起诉讼，指控他们是在特朗普政府的压力下以及应Jensen Huang本人的意愿行事。" data-title="Investor reportedly sues Nvidia over Jensen Huang’s reinstatement, claiming he lied to the board for a year" data-date="12-08 06:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-08 06:00</span>
          <span class="news-item-title">据报道，投资者起诉英伟达，原因是黄仁勋复职，并声称他向董事会撒谎长达一年。</span>
          <span class="news-item-title-en">Investor reportedly sues Nvidia over Jensen Huang’s reinstatement, claiming he lied to the board for a year</span>
          <span class="news-value-point">💡 一位投资者已对英伟达董事会提起诉讼，指控他们是在特朗普政府的压力下以及应Jensen Huang本人的意愿行事</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/cpus/intel-core-2000-raptor-lake-next-desktop-and-mobile-sku-leak-reveals-almost-identical-specs-to-older-raptor-lake-cpus-chips-said-to-offer-affordable-ddr4-compatible-alternatives-to-nova-lake-chips" target="_blank" rel="noopener" data-cat="keji" data-summary="英特尔酷睿 2000 系列的泄露信息显示，它似乎是经过略微升级并更名的第 13 代和第 14 代 Raptor Lake 处理器。" data-title="Intel Core 2000 &#39;Raptor Lake Next&#39; desktop and mobile SKU leak reveals almost identical specs to older Raptor Lake CPUs — chips said to offer affordable DDR4-compatible alternatives to Nova Lake chips" data-date="12-08 05:30" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-08 05:30</span>
          <span class="news-item-title">英特尔酷睿2000“Raptor Lake Next”台式机和移动版SKU泄露信息显示，其规格与旧款Raptor Lake处理器几乎完全相同——据称，这些芯片将提供与Nova Lake芯片兼容的DDR4的经济型替代方案。</span>
          <span class="news-item-title-en">Intel Core 2000 'Raptor Lake Next' desktop and mobile SKU leak reveals almost identical specs to older Raptor Lake CPUs — chips said to offer affordable DDR4-compatible alternatives to Nova Lake chips</span>
          <span class="news-value-point">💡 英特尔酷睿 2000 系列的泄露信息显示，它似乎是经过略微升级并更名的第 13 代和第 14 代 Raptor Lake 处理器</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/07/nvidias-secret-deal-with-beijing-regulators-helped-chinese-ai-labs-catch-up/" target="_blank" rel="noopener" data-cat="keji" data-summary="DeepSeek表示，它使用了受Nvidia与中国政府之间秘密协议约束的技术，于2024年训练了一个前沿大语言模型。" data-title="Nvidia’s secret deal with Beijing regulators helped Chinese AI labs catch up" data-date="12-08 05:23" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-08 05:23</span>
          <span class="news-item-title">英伟达与北京监管机构的秘密交易帮助中国人工智能实验室迎头赶上</span>
          <span class="news-item-title-en">Nvidia’s secret deal with Beijing regulators helped Chinese AI labs catch up</span>
          <span class="news-value-point">💡 DeepSeek表示，它使用了受Nvidia与中国政府之间秘密协议约束的技术，于2024年训练了一个前沿大语言模型</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/07/suno-wants-to-redefine-what-counts-as-ai-generated-music-with-new-label/" target="_blank" rel="noopener" data-cat="keji" data-summary="新标签并不表示在创作过程中没有使用或很少使用人工智能。" data-title="Suno wants to redefine what counts as AI-generated music with new label" data-date="12-08 04:00" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-08 04:00</span>
          <span class="news-item-title">Suno 希望通过新标签重新定义什么是 AI 生成的音乐</span>
          <span class="news-item-title-en">Suno wants to redefine what counts as AI-generated music with new label</span>
          <span class="news-value-point">💡 新标签并不表示在创作过程中没有使用或很少使用人工智能</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/ai-artificial-intelligence/1051371/nvidia-microsoft-openai-ai-agents-connect" target="_blank" rel="noopener" data-cat="keji" data-summary="正如彭博社此前报道的那样，OpenAI、英伟达、微软和Notion正在支持一项旨在跨平台连接AI代理的新举措。在周一的公告中，这些公司承诺采用新的和现有的“互操作内容”。" data-title="Nvidia, Microsoft, and OpenAI team up to connect AI agents" data-date="12-08 02:26" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-08 02:26</span>
          <span class="news-item-title">Nvidia、微软和OpenAI联手打造AI代理连接</span>
          <span class="news-item-title-en">Nvidia, Microsoft, and OpenAI team up to connect AI agents</span>
          <span class="news-value-point">💡 正如彭博社此前报道的那样，OpenAI、英伟达、微软和Notion正在支持一项旨在跨平台连接AI代理的新举措</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">15 条</span>
    </div>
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
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025492/man-utd-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Man Utd latest: Protocols followed after kick-off delay, document shows" data-title="Man Utd latest: Protocols followed after kick-off delay, document shows" data-date="12-08 00:48" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-08 00:48</span>
          <span class="news-item-title">曼联最新消息：文件显示，开球延迟后遵循了相关规程</span>
          <span class="news-item-title-en">Man Utd latest: Protocols followed after kick-off delay, document shows</span>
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
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13621218/man-city-charges-enzo-maresca-denies-knowledge-of-draft-guilty-verdict-in-july-after-premier-league-publish-written-reasons" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="恩佐·马雷斯卡表示，他并不知晓独立委员会于7月20日向曼城发出的有罪判决草案，而当时距离他被任命为俱乐部新任主教练已过去数周。" data-title="Maresca denies knowledge of Man City&#39;s draft guilty verdict in July" data-date="12-07 23:05" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-07 23:05</span>
          <span class="news-item-title">马雷斯卡否认知悉曼城7月份的初步有罪判决</span>
          <span class="news-item-title-en">Maresca denies knowledge of Man City's draft guilty verdict in July</span>
          <span class="news-value-point">💡 恩佐·马雷斯卡表示，他并不知晓独立委员会于7月20日向曼城发出的有罪判决草案，而当时距离他被任命为俱乐部新任主教练已过去数周</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13621219/man-utd-boss-mauricio-pochettino-believes-premier-league-handling-of-coventry-delay-to-blame-for-leny-yoro-muscular-injury" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在曼联后卫莱尼·约罗将职业生涯中首次肌肉受伤归咎于热身时间缩短后，毛里西奥·波切蒂诺指责英超联赛将球员当作“机器人”对待。" data-title="Pochettino &#39;disappointed with Premier League&#39; over Yoro injury" data-date="12-07 22:15" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-07 22:15</span>
          <span class="news-item-title">波切蒂诺对英超联赛在约罗受伤一事上的处理方式感到失望</span>
          <span class="news-item-title-en">Pochettino 'disappointed with Premier League' over Yoro injury</span>
          <span class="news-value-point">💡 在曼联后卫莱尼·约罗将职业生涯中首次肌肉受伤归咎于热身时间缩短后，毛里西奥·波切蒂诺指责英超联赛将球员当作“机器人”对待</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c6pv9x1yzwlzo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="BBC体育频道对独立委员会认定在俱乐部财务违规行为中发挥核心作用的九名曼城俱乐部官员进行了分析。" data-title="Who are the Man City officials in &#39;sham&#39; funding &#39;circle of trust&#39;?" data-date="12-07 21:57" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-07 21:57</span>
          <span class="news-item-title">“信任圈”中“虚假”融资的曼城俱乐部官员是谁？</span>
          <span class="news-item-title-en">Who are the Man City officials in 'sham' funding 'circle of trust'?</span>
          <span class="news-value-point">💡 BBC体育频道对独立委员会认定在俱乐部财务违规行为中发挥核心作用的九名曼城俱乐部官员进行了分析</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025499/man-city-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Man City latest: Maresca &#39;trusts&#39; ownership despite judgement" data-title="Man City latest: Maresca &#39;trusts&#39; ownership despite judgement" data-date="12-07 21:15" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-07 21:15</span>
          <span class="news-item-title">曼城最新消息：尽管有判决，马雷斯卡仍“相信”所有权</span>
          <span class="news-item-title-en">Man City latest: Maresca 'trusts' ownership despite judgement</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13621190/liverpool-key-questions-answered-as-jeff-bezos-consortium-wins-ifr-approval-to-buy-reds-stake" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="包括全球第三大富豪、亚马逊创始人杰夫·贝索斯在内的一个财团已获得监管机构批准，将从利物浦的所有者芬威体育集团（FSG）手中收购近40%的股份——天空体育新闻首席记者卡韦·索尔赫科尔（Kaveh Solhekol）报道。" data-title="Liverpool&#39;s Bezos deal: All the key questions answered" data-date="12-07 20:51" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-07 20:51</span>
          <span class="news-item-title">利物浦的贝索斯交易：所有关键问题的解答</span>
          <span class="news-item-title-en">Liverpool's Bezos deal: All the key questions answered</span>
          <span class="news-value-point">💡 包括全球第三大富豪、亚马逊创始人杰夫·贝索斯在内的一个财团已获得监管机构批准，将从利物浦的所有者芬威体育集团（FSG）手中收购近40%的股份——…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13576553/ref-watch-premier-league-weekend-reaction-live-dermot-gallagher-assesses-the-big-refereeing-decisions" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Ref Watch: Barcola red, Tyne-Wear incidents and Mykolenko &#39;leg-breaker&#39; analysed" data-title="Ref Watch: Barcola red, Tyne-Wear incidents and Mykolenko &#39;leg-breaker&#39; analysed" data-date="12-07 20:12" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-07 20:12</span>
          <span class="news-item-title">裁判观察：巴尔科拉红牌、泰恩-威尔德比事件和米科连科“断腿”动作分析</span>
          <span class="news-item-title-en">Ref Watch: Barcola red, Tyne-Wear incidents and Mykolenko 'leg-breaker' analysed</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-08/10744679.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="12月1日，《咬文嚼字》编辑部发布“2026年十大流行语”，依次为：词元、手搓、××友好型、新大众××、夯爆了、不烧心、中国购物开箱、大结果、一人公司、中式DNA觉醒。其中，“手搓”位列第二，仅次于“词元”。" data-title="AI时代 手搓为何能成为年度流行语？" data-date="12-08 10:13" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-08 10:13</span>
          <span class="news-item-title">AI时代 手搓为何能成为年度流行语？</span>
          <span class="news-value-point">💡 12月1日，《咬文嚼字》编辑部发布“2026年十大流行语”，依次为：词元、手搓、××友好型、新大众××、夯爆了、不烧心、中国购物开箱、大结果、一…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/07/world/canada/hegseth-military-exercises.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="《泰晤士报》查阅的内部通信显示，这两个数十年来一直团结协作的军队之间出现了日益加深的裂痕。" data-title="U.S. Plans to Oust Canadian Military From Key American" data-date="12-08 10:11" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-08 10:11</span>
          <span class="news-item-title">美国计划将加拿大军队驱逐出美国关键地区</span>
          <span class="news-item-title-en">U.S. Plans to Oust Canadian Military From Key American</span>
          <span class="news-value-point">💡 《泰晤士报》查阅的内部通信显示，这两个数十年来一直团结协作的军队之间出现了日益加深的裂痕</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/038/390.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 8 日消息，小米蓝牙音箱 Max 今日 10 点全渠道开售，售价 1299 元。小米蓝牙音箱 Max 宣称拥有 150W 旗舰音效，低音一键增强，搭载两个 30W 高音单元 + 一个 90W 低音单元，支持蓝牙 6.0 连接。小米蓝牙音箱 Max 搭载全新幻彩触控条，滑动无极调光，缤纷色彩随心选，还支持 IP68 防尘防水。小米蓝牙音箱 Max 搭载 9700mAh 电池，标称续航约 28 小时，支持 NFC 一触即连，以及 Auracast 互联，还支持 Type-C 有线连接播放。IT之家附小米蓝牙音箱 Max 配置对比表如下：京东小米蓝牙音箱 Max1299 元直达链接" data-title="小米蓝牙音箱 Max 开售：全新幻彩触控条、防尘防水，售价 1299 元" data-date="12-08 10:10" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-08 10:10</span>
          <span class="news-item-title">小米蓝牙音箱 Max 开售：全新幻彩触控条、防尘防水，售价 1299 元</span>
          <span class="news-value-point">💡 IT之家 12 月 8 日消息，小米蓝牙音箱 Max 今日 10 点全渠道开售，售价 1299 元</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-08/10744675.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网12月8日电 据“中国水利”微信公众号消息，受近日降雨影响，安徽滁河水位快速上涨，12月7日21时48分襄河口闸(安徽滁州)闸上水位涨至警戒水位(11.00米)，依据主要江河洪水编号规定，此次洪水编号为“滁河2026年第2号洪水”。" data-title="滁河发生2026年第2号洪水" data-date="12-08 10:09" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-08 10:09</span>
          <span class="news-item-title">滁河发生2026年第2号洪水</span>
          <span class="news-value-point">💡 中新网12月8日电 据“中国水利”微信公众号消息，受近日降雨影响，安徽滁河水位快速上涨，12月7日21时48分襄河口闸(安徽滁州)闸上水位涨至警…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/038/387.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 8 日消息，当地时间 7 日，玛莎拉蒂通过社交媒体发布了一组新跑车预告图。12 月 10 日，品牌将在意大利摩德纳举行活动，公布未来几年的发展战略。官方尚未透露新车名称、技术参数或具体亮相时间。有限的画面透露出一些新车设计线索，也留下了不少猜测空间。三张图片展示的内容都不多，只有一张能够看到部分可辨认的车身外观。其中一处细节，展示了集成摄像头的电子外后视镜。侧面通风口、车身侧面的锐利斜线以及造型特殊的后视镜，共同构成了大量棱角分明的造型和断续线条，预示着玛莎拉蒂未来车型将采用全新的设计语言。这次预告还伴随着玛莎拉蒂社交媒体策略的重大调整。据IT之家了解，品牌最近清空了 Instagram 主页原有的帖子，改为展示一组精心挑选的图片，以此呈现品牌的历史与身份。这一调整象征着" data-title="玛莎拉蒂预告神秘新车：电子外后视镜吸睛，或有全新设计加持" data-date="12-08 10:08" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-08 10:08</span>
          <span class="news-item-title">玛莎拉蒂预告神秘新车：电子外后视镜吸睛，或有全新设计加持</span>
          <span class="news-value-point">💡 IT之家 12 月 8 日消息，当地时间 7 日，玛莎拉蒂通过社交媒体发布了一组新跑车预告图</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-08/10744673.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网北京12月8日电 (张小雨) 12月6日，舟山群岛马拉松赛事现场，一名选手在补给站口中含满饮用水后，故意用力喷吐向志愿者，同时喷吐的水还溅洒、污染补给台上摆放的公共饮用水杯，恶劣行径引发网友热议。随后，组委会发布处罚决定，取消其比赛资格，禁止其两年内参加舟山群岛马拉松赛，同时报请浙江省马拉松及路跑协会和中国田径协会追加处罚。" data-title="中新网评马拉松选手向志愿者吐水：赛道失德不能一禁了之" data-date="12-08 10:07" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-08 10:07</span>
          <span class="news-item-title">中新网评马拉松选手向志愿者吐水：赛道失德不能一禁了之</span>
          <span class="news-value-point">💡 中新网北京12月8日电 (张小雨) 12月6日，舟山群岛马拉松赛事现场，一名选手在补给站口中含满饮用水后，故意用力喷吐向志愿者，同时喷吐的水还溅…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/038/382.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 8 日消息，科技媒体 Android Authority 昨日（12 月 7 日）发布博文，通过拆解 18.3.164954 版本 Android Auto 文件，并手动启用车载小部件功能。IT之家附上相关演示视频如下：根据启用后的界面显示，用户可在车载仪表盘上添加最多 6 个小部件，用于查看天气、时钟、照片、智能家居等信息。用户可在车机端或手机端开启该功能。在车载屏幕上，用户可使用“显示汽车小部件”开关；在手机端，则需进入 Android Auto 设置中的“车载小部件”页面进行管理。功能开启后，系统会默认添加天气和模拟时钟两个小部件。在设置方面，添加与配置小部件需要在手机端完成，车载屏幕主要提供展示和切换操作。用户可在“精选”列表中选择天气、时钟、Google 相册及" data-title="史诗级更新：谷歌 Android Auto 小组件曝光，最多支持 6 个、支持自定义排序" data-date="12-08 10:02" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-08 10:02</span>
          <span class="news-item-title">史诗级更新：谷歌 Android Auto 小组件曝光，最多支持 6 个、支持自定义排序</span>
          <span class="news-value-point">💡 IT之家 12 月 8 日消息，科技媒体 Android Authority 昨日（12 月 7 日）发布博文，通过拆解 18.3.164954…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/038/381.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 8 日消息，央视军事今日报道了一款扛着枪的机器蜘蛛，来自兵器工业集团。这款机器蜘蛛在 2026 中国航展亮相，IT之家注意到，机器蜘蛛的机身扛着一把枪，底部的六足平台类似蜘蛛造型，还可以切换为三轮足行走模式。根据官方介绍，机器蜘蛛相比四足机器人多了两只脚，通过性和适应性会更好。此外，这款机器蜘蛛的名字还没有确定，官方面向广大网友进行征名。" data-title="扛着枪的机器蜘蛛亮相 2026 中国航展，可六足、三足自由切换" data-date="12-08 09:54" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-08 09:54</span>
          <span class="news-item-title">扛着枪的机器蜘蛛亮相 2026 中国航展，可六足、三足自由切换</span>
          <span class="news-value-point">💡 IT之家 12 月 8 日消息，央视军事今日报道了一款扛着枪的机器蜘蛛，来自兵器工业集团</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-08/10744631.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网12月8日电 据中央气象台网站消息，昨日，新疆北部、青海东部、甘肃东部、陕西中部、山西南部、河南中北部、山东南部、吉林东部、辽宁东部等地出现中到大雪或雨夹雪，局地暴雪；江苏西南部、安徽南部、浙江南部等地部分地区出现大到暴雨，局地大暴雨，并伴有强对流天气。" data-title="陕西湖北河南等地有强降雪 江南华南等地降温明显" data-date="12-08 09:27" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-08 09:27</span>
          <span class="news-item-title">陕西湖北河南等地有强降雪 江南华南等地降温明显</span>
          <span class="news-value-point">💡 中新网12月8日电 据中央气象台网站消息，昨日，新疆北部、青海东部、甘肃东部、陕西中部、山西南部、河南中北部、山东南部、吉林东部、辽宁东部等地出…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-08/10744629.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="清晨7点，北京大学第一医院门诊楼刚开门，陪诊护士孙蕊接上了一位82岁的老人。" data-title="陪诊服务如何“各归其位”" data-date="12-08 09:06" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-08 09:06</span>
          <span class="news-item-title">陪诊服务如何“各归其位”</span>
          <span class="news-value-point">💡 清晨7点，北京大学第一医院门诊楼刚开门，陪诊护士孙蕊接上了一位82岁的老人</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/gadgets/1051747/lego-is-beginning-to-ship-3d-printed-parts-like-this-working-clock-gearbox" target="_blank" rel="noopener" data-cat="zonghe" data-summary="乐高智能积木可能并不是乐高集团今年推出的真正技术奇迹。该公司已开始生产含有微型工作机制的新型乐高积木——据报道，这些积木是通过3D打印由熔融塑料制成。" data-title="Lego is beginning to ship 3D-printed parts, like this working clock gearbox" data-date="12-08 08:40" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-08 08:40</span>
          <span class="news-item-title">乐高开始供应3D打印零件，例如这款可正常运转的时钟齿轮箱</span>
          <span class="news-item-title-en">Lego is beginning to ship 3D-printed parts, like this working clock gearbox</span>
          <span class="news-value-point">💡 乐高智能积木可能并不是乐高集团今年推出的真正技术奇迹</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cr742vlyq389o/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zonghe" data-summary="真人短剧遇冷之际，横店推出游客自费拍摄短剧体验。从《甄嬛传》到“龙王归来”，普通人花388元圆主角梦，在镜头前宣泄现实生活中无法释放的情绪。" data-title="当中国真人短剧遇冷，观众自费赴横店拍戏：“都喜欢演坏人”" data-date="12-08 08:39" data-source="BBC">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-08 08:39</span>
          <span class="news-item-title">当中国真人短剧遇冷，观众自费赴横店拍戏：“都喜欢演坏人”</span>
          <span class="news-value-point">💡 真人短剧遇冷之际，横店推出游客自费拍摄短剧体验</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-08/10744624.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="近年来，“拼豆”玩具逐渐走红。这类玩具的玩法，是把彩色塑料“豆粒”摆成图案，再用熨斗烫一下定型，操作性和趣味性十足。不过，先拼后烫的玩法看似简单，其中却藏着不少安全隐患。" data-title="高温烫伤、触电……警惕“拼豆”玩具的安全隐患" data-date="12-08 08:34" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-08 08:34</span>
          <span class="news-item-title">高温烫伤、触电……警惕“拼豆”玩具的安全隐患</span>
          <span class="news-value-point">💡 近年来，“拼豆”玩具逐渐走红</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-08/10744619.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网12月8日电 据中央气象台网站消息，昨日，西北地区、华北、东北地区等地部分地区出现明显雨雪天气，江苏、安徽、浙江等地出现大到暴雨，局地大暴雨，伴有强对流天气。预计8日，强冷空气继续影响中东部，带来明显大风降温天气，西北、华北南部、黄淮、江汉等地部分地区有雨雪天气，未来三天南方多降雨，局地伴有短时强降水、雷暴大风或冰雹等强对流天气。各地需关注大风降温和雨雪天气对交通、人体健康、城市运行、能源保供等方面的影响，防范局地次生灾害。" data-title="中东部仍有大范围雨雪天气 江南南部华南等地有强降温" data-date="12-08 08:32" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-08 08:32</span>
          <span class="news-item-title">中东部仍有大范围雨雪天气 江南南部华南等地有强降温</span>
          <span class="news-value-point">💡 中新网12月8日电 据中央气象台网站消息，昨日，西北地区、华北、东北地区等地部分地区出现明显雨雪天气，江苏、安徽、浙江等地出现大到暴雨，局地大暴…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/science/1051726/nasa-roman-space-telescope-photos" target="_blank" rel="noopener" data-cat="zonghe" data-summary="美国宇航局发布了南希·格雷斯·罗曼太空望远镜的前七张图像，该望远镜于8月发射，用于研究系外行星、暗物质和暗能量。这些图像包括一张银河系中心的100亿像素图像，以及一张“10亿像素图像”。" data-title="Here are the first photos from NASA’s new Roman Space Telescope" data-date="12-08 07:46" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-08 07:46</span>
          <span class="news-item-title">以下是美国宇航局新罗曼太空望远镜拍摄的首批照片</span>
          <span class="news-item-title-en">Here are the first photos from NASA’s new Roman Space Telescope</span>
          <span class="news-value-point">💡 美国宇航局发布了南希·格雷斯·罗曼太空望远镜的前七张图像，该望远镜于8月发射，用于研究系外行星、暗物质和暗能量</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-08 10:23（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
