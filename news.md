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
      <span>2026-12-06 04:44 抓取更新</span>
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
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×15 · 天空体育×13</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.chinanews.com.cn/gj/2026/12-05/10743553.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="沙特阿拉伯主导的多国联军发言人图尔基·马利基5日在社交媒体上说，联军已开始对也门胡塞武装“采取坚决的军事反击行动”。" data-title="沙特主导联军宣布对胡塞武装展开“坚决的军事行动”" data-date="12-05 23:41" data-source="中国新闻网">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
        <span class="hero-featured-date">🕒 12-05 23:41</span>
      </div>
      <h2 class="hero-featured-title">沙特主导联军宣布对胡塞武装展开“坚决的军事行动”</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://techcrunch.com/2026/12/05/openai-and-anthropic-say-newfound-cryptography-vulnerabilities-arent-an-immediate-threat/" target="_blank" rel="noopener" data-cat="keji" data-summary="OpenAI和Anthropic发布了一份联合声明，讨论了最近的一项研究，该研究显然引起了联邦安全机构的警觉。" data-title="OpenAI and Anthropic say newfound cryptography vulnerabilities ‘aren’t an immediate threat’" data-date="12-06 04:22" data-source="TechCrunch">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
      </div>
      <p class="hero-sub-title">OpenAI和Anthropic表示，新发现的加密漏洞“并非迫在眉睫的威胁”</p>
    </a>
    <a class="hero-sub-card" href="https://www.bbc.co.uk/sport/football/articles/c5y4jwxkmr74o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="当多米尼克·卡尔弗特-勒温于2025年8月来到埃兰路球场时，很少有人能想象到他会改变利兹联的命运，或者重返英格兰队。" data-title="&#39;People wrote me off&#39; - critics fuel Calvert-Lewin&#39;s Leeds revival" data-date="12-06 04:32" data-source="BBC">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-bbc">🇬🇧 BBC</span>
      </div>
      <p class="hero-sub-title">“人们不看好我”——批评声音助推卡尔弗特-勒温在利兹联的复苏</p>
    </a>
    <a class="hero-sub-card" href="https://www.nytimes.com/2026/12/05/us/politics/nidal-hasan-fort-hood-execution-firing-squad.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="前陆军精神病医生尼达尔·马利克·哈桑（Nidal Malik Hasan）于2009年在得克萨斯州胡德堡（Fort Hood）开枪打死13人。" data-title="Nidal Hasan, Fort Hood Shooter, Is Executed by Firing Squad" data-date="12-06 04:42" data-source="纽约时报">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
      </div>
      <p class="hero-sub-title">胡德堡枪击案凶手尼达尔·哈桑被行刑队枪决</p>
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
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-05/10743553.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="沙特阿拉伯主导的多国联军发言人图尔基·马利基5日在社交媒体上说，联军已开始对也门胡塞武装“采取坚决的军事反击行动”。" data-title="沙特主导联军宣布对胡塞武装展开“坚决的军事行动”" data-date="12-05 23:41" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-05 23:41</span>
          <span class="news-item-title">沙特主导联军宣布对胡塞武装展开“坚决的军事行动”</span>
          <span class="news-value-point">💡 沙特阿拉伯主导的多国联军发言人图尔基·马利基5日在社交媒体上说，联军已开始对也门胡塞武装“采取坚决的军事反击行动”</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-05/10743544.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社华盛顿12月5日电 美国总统特朗普4日晚宣布，任命迈克尔·华尔兹(Michael Waltz)为白宫新闻秘书。华尔兹目前担任美国常驻联合国代表，他将于明年1月1日履新。" data-title="特朗普宣布迈克尔·华尔兹出任白宫新闻秘书" data-date="12-05 23:17" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-05 23:17</span>
          <span class="news-item-title">特朗普宣布迈克尔·华尔兹出任白宫新闻秘书</span>
          <span class="news-value-point">💡 中新社华盛顿12月5日电 美国总统特朗普4日晚宣布，任命迈克尔·华尔兹(Michael Waltz)为白宫新闻秘书</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/04/us/politics/trump-michael-waltz-white-house-press-secretary.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="沃尔兹先生是美国驻联合国大使，此前曾担任特朗普总统的国家安全顾问。" data-title="Trump Chooses Michael Waltz to Be White House Press Secretary" data-date="12-05 22:20" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-05 22:20</span>
          <span class="news-item-title">特朗普选择迈克尔·沃尔兹担任白宫新闻秘书</span>
          <span class="news-item-title-en">Trump Chooses Michael Waltz to Be White House Press Secretary</span>
          <span class="news-value-point">💡 沃尔兹先生是美国驻联合国大使，此前曾担任特朗普总统的国家安全顾问</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-05/10743523.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社曼谷12月5日电 (王茜 李映民)泰国总理阿努廷5日表示，泰国将推动泰丝、地方织物和传统服饰与现代设计结合，开发适合不同年龄群体和日常穿着的时尚产品，进一步拓展国内外市场。" data-title="泰国总理提出拓展泰丝和泰服国际市场" data-date="12-05 22:02" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-05 22:02</span>
          <span class="news-item-title">泰国总理提出拓展泰丝和泰服国际市场</span>
          <span class="news-value-point">💡 中新社曼谷12月5日电 (王茜 李映民)泰国总理阿努廷5日表示，泰国将推动泰丝、地方织物和传统服饰与现代设计结合，开发适合不同年龄群体和日常穿着…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-05/10743512.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社澳大利亚珀斯12月5日电 题：在皮尔巴拉看中澳携手“绿”动矿山" data-title="在皮尔巴拉看中澳携手“绿”动矿山" data-date="12-05 21:56" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-05 21:56</span>
          <span class="news-item-title">在皮尔巴拉看中澳携手“绿”动矿山</span>
          <span class="news-value-point">💡 中新社澳大利亚珀斯12月5日电 题：在皮尔巴拉看中澳携手“绿”动矿山</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-05/10743490.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="宪法是国家的根本法，是治国安邦的总章程。" data-title="一习话·良法善治｜“树立宪法法律至上、法律面前人人平等的法治理念”" data-date="12-05 21:12" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-05 21:12</span>
          <span class="news-item-title">一习话·良法善治｜“树立宪法法律至上、法律面前人人平等的法治理念”</span>
          <span class="news-value-point">💡 宪法是国家的根本法，是治国安邦的总章程</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-05/10743489.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="宪法是国家的根本法，是治国安邦的总章程。党的十八大以来，习近平总书记高度重视宪法在治国理政中的重要作用，强调“全面依法治国是国家治理的一场深刻革命，关系党执政兴国，关系人民幸福安康，关系党和国家长治久安”。今年12月4日是第十三个国家宪法日，一起重温总书记重要论述，弘扬宪法精神，维护宪法权威，做社会主义法治的忠实崇尚者、自觉遵守者、坚定捍卫者。" data-title="学习新语｜坚定维护宪法权威和尊严" data-date="12-05 21:11" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-05 21:11</span>
          <span class="news-item-title">学习新语｜坚定维护宪法权威和尊严</span>
          <span class="news-value-point">💡 宪法是国家的根本法，是治国安邦的总章程</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-05/10743511.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网宁德12月5日电 (记者 吕巧琴 叶茂)5日20时许，中新网记者在现场看到，因火灾事故封闭的沈海高速A道吉坑隧道已恢复单道通行。" data-title="沈海高速福鼎段事故隧道已恢复单道通行" data-date="12-05 21:07" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-05 21:07</span>
          <span class="news-item-title">沈海高速福鼎段事故隧道已恢复单道通行</span>
          <span class="news-value-point">💡 中新网宁德12月5日电 (记者 吕巧琴 叶茂)5日20时许，中新网记者在现场看到，因火灾事故封闭的沈海高速A道吉坑隧道已恢复单道通行</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-05/10743510.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网石家庄12月5日电 题：河北锚定“一地三区”，京津冀生态环境支撑区建设为何要系统性重塑？" data-title="河北锚定“一地三区”，京津冀生态环境支撑区建设为何要系统性重塑？" data-date="12-05 21:06" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-05 21:06</span>
          <span class="news-item-title">河北锚定“一地三区”，京津冀生态环境支撑区建设为何要系统性重塑？</span>
          <span class="news-value-point">💡 中新网石家庄12月5日电 题：河北锚定“一地三区”，京津冀生态环境支撑区建设为何要系统性重塑</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-05/10743488.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="新华社北京12月5日电#8195;题：习近平总书记同文艺工作者的故事" data-title="习近平总书记同文艺工作者的故事" data-date="12-05 20:55" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-05 20:55</span>
          <span class="news-item-title">习近平总书记同文艺工作者的故事</span>
          <span class="news-value-point">💡 新华社北京12月5日电#8195;题：习近平总书记同文艺工作者的故事</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-05/10743390.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月5日电 综合消息：巴基斯坦西南部俾路支省贾盖地区一处采矿项目营地当地时间4日发生恐怖袭击事件。截至5日上午，此次袭击以及之后发生的交火造成5人死亡，另有3名恐怖分子被打死，仍有人质未获救。" data-title="巴基斯坦一矿区营地遇袭致多人伤亡" data-date="12-05 20:08" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-05 20:08</span>
          <span class="news-item-title">巴基斯坦一矿区营地遇袭致多人伤亡</span>
          <span class="news-value-point">💡 中新社北京12月5日电 综合消息：巴基斯坦西南部俾路支省贾盖地区一处采矿项目营地当地时间4日发生恐怖袭击事件</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-05/10743364.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网约翰内斯堡12月5日电 中国驻莱索托大使馆与莱索托卫生部在马塞卢地区医院共同举行医疗物资捐赠活动。中国(湖北)第20批援莱索托医疗队向马塞卢地区医院和马费腾医院捐赠89个品规药械。" data-title="中国援莱索托医疗队向马塞卢两家医院捐赠药械" data-date="12-05 20:07" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-05 20:07</span>
          <span class="news-item-title">中国援莱索托医疗队向马塞卢两家医院捐赠药械</span>
          <span class="news-value-point">💡 中新网约翰内斯堡12月5日电 中国驻莱索托大使馆与莱索托卫生部在马塞卢地区医院共同举行医疗物资捐赠活动</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-05/10743403.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月5日电 据《纽约时报》等美媒报道，当地时间4日，美国总统特朗普为对伊朗采取军事行动辩护，称即使这一行动对共和党中期选举造成不利影响，也是值得付出的“小代价”，并暗示美国可能再次对伊朗发动军事打击。" data-title="特朗普谈对伊军事行动：选举受损是“小代价”，暗示不排除再次动武" data-date="12-05 18:39" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-05 18:39</span>
          <span class="news-item-title">特朗普谈对伊军事行动：选举受损是“小代价”，暗示不排除再次动武</span>
          <span class="news-value-point">💡 中新网12月5日电 据《纽约时报》等美媒报道，当地时间4日，美国总统特朗普为对伊朗采取军事行动辩护，称即使这一行动对共和党中期选举造成不利影响，…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/05/us/politics/maxine-waters-house-of-representatives.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="这位女议员无视换代的呼声，希望获得最后一次主持众议院重要委员会的机会。" data-title="Facing a Younger Challenger, Maxine Waters, 88, Pushes to Keep Her Post" data-date="12-05 18:02" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-05 18:02</span>
          <span class="news-item-title">面对年轻的挑战者，88 岁的麦克斯·沃特斯（Maxine Waters）力争保住自己的职位</span>
          <span class="news-item-title-en">Facing a Younger Challenger, Maxine Waters, 88, Pushes to Keep Her Post</span>
          <span class="news-value-point">💡 这位女议员无视换代的呼声，希望获得最后一次主持众议院重要委员会的机会</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/05/us/politics/trump-republican-party-chairman-fight.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="总统亲自挑选的共和党全国委员会主席正面临一项挑战，这场挑战揭示了该党在中期选举惨败后如何向前迈进的分歧。" data-title="G.O.P. Leadership Fight Reveals the Party’s Trump Conundrum" data-date="12-05 18:01" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-05 18:01</span>
          <span class="news-item-title">共和党领导层之争揭示了该党对特朗普的困惑</span>
          <span class="news-item-title-en">G.O.P. Leadership Fight Reveals the Party’s Trump Conundrum</span>
          <span class="news-value-point">💡 总统亲自挑选的共和党全国委员会主席正面临一项挑战，这场挑战揭示了该党在中期选举惨败后如何向前迈进的分歧</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://techcrunch.com/2026/12/05/openai-and-anthropic-say-newfound-cryptography-vulnerabilities-arent-an-immediate-threat/" target="_blank" rel="noopener" data-cat="keji" data-summary="OpenAI和Anthropic发布了一份联合声明，讨论了最近的一项研究，该研究显然引起了联邦安全机构的警觉。" data-title="OpenAI and Anthropic say newfound cryptography vulnerabilities ‘aren’t an immediate threat’" data-date="12-06 04:22" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-06 04:22</span>
          <span class="news-item-title">OpenAI和Anthropic表示，新发现的加密漏洞“并非迫在眉睫的威胁”</span>
          <span class="news-item-title-en">OpenAI and Anthropic say newfound cryptography vulnerabilities ‘aren’t an immediate threat’</span>
          <span class="news-value-point">💡 OpenAI和Anthropic发布了一份联合声明，讨论了最近的一项研究，该研究显然引起了联邦安全机构的警觉</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/ai-artificial-intelligence/1050928/openai-anthropic-weaknesses-internet-cryptography" target="_blank" rel="noopener" data-cat="keji" data-summary="OpenAI和Anthropic发布了一份联合声明，表示他们分别发现了互联网安全所依赖的加密技术中的漏洞。这些缺陷根植于我们当前加密系统的数学原理之中。两家公司表示，" data-title="OpenAI and Anthropic found ‘weaknesses’ in internet cryptography" data-date="12-06 03:49" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-06 03:49</span>
          <span class="news-item-title">OpenAI和Anthropic发现了互联网加密技术的“弱点”</span>
          <span class="news-item-title-en">OpenAI and Anthropic found ‘weaknesses’ in internet cryptography</span>
          <span class="news-value-point">💡 OpenAI和Anthropic发布了一份联合声明，表示他们分别发现了互联网安全所依赖的加密技术中的漏洞</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/05/jensen-huang-does-not-recall/" target="_blank" rel="noopener" data-cat="keji" data-summary="英伟达首席执行官黄仁勋在国会闭门作证期间138次表示“我不记得”，122次表示“我不知道”。" data-title="Jensen Huang does not recall" data-date="12-06 00:45" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-06 00:45</span>
          <span class="news-item-title">Jensen Huang 不记得了</span>
          <span class="news-item-title-en">Jensen Huang does not recall</span>
          <span class="news-value-point">💡 英伟达首席执行官黄仁勋在国会闭门作证期间138次表示“我不记得”，122次表示“我不知道”</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/037/558.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 5 日消息，中国科学技术大学潘建伟、朱晓波、彭承志、陈福升等科学家，联合清华大学陈建鑫课题组等，首次在超导体系上成套演示了表面码逻辑运算。这一成果标志着超导量子纠错从“受保护的逻辑存储”迈向“主动的容错逻辑运算”，为通用容错量子计算奠定了关键技术基础。相关成果于 12 月 4 日发表于《科学》（Science）。▲ 基于“Patch”的表面码逻辑操作架构：数据 Patch 存储逻辑比特，辅助 Patch 承担路由与联合测量，魔术态工厂提供非 Clifford 资源；绿色实线框为本工作演示的容错原语层与克利福德门集据中国科学技术大学介绍，容错通用量子计算机需要先通过量子纠错，将多个物理量子比特编码为一个逻辑量子比特，从而降低量子信息存储和处理过程中的错误率。表面码是目前较成" data-title="我国科学家取得量子纠错突破：首次在超导体系成套演示表面码逻辑运算，107 比特“祖冲之 3.2 号”取得新进展" data-date="12-05 23:38" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-05 23:38</span>
          <span class="news-item-title">我国科学家取得量子纠错突破：首次在超导体系成套演示表面码逻辑运算，107 比特“祖冲之 3.2 号”取得新进展</span>
          <span class="news-value-point">💡 IT之家 12 月 5 日消息，中国科学技术大学潘建伟、朱晓波、彭承志、陈福升等科学家，联合清华大学陈建鑫课题组等，首次在超导体系上成套演示了表…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/037/556.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 5 日消息，据英国《独立报》报道，美国新泽西州多个家庭正起诉微软以及一座人工智能数据中心背后的两家公司，称该中心持续不断的噪音导致孩子无法入睡、房屋震颤，并影响居民健康。根据起诉书，居民们表示，60 多台燃气发电机发出持续的轰鸣声，堪比“喷气发动机”，在夜间尤为明显。提起诉讼的三名房主之一杰森 · 埃尔南德斯（Jason Hernandez）住在距离该设施约 1.2 公里的地方。起诉书称，尽管他已尽力对房间进行隔音处理，他和五岁的女儿仍难以入睡。这项于周三提起的联邦集体诉讼指控微软、DataOne 和 Nebius 未能控制位于瓦恩兰（Vineland）的这座 300 兆瓦数据中心的噪音。根据与微软达成的一项价值 170 亿美元（IT之家注：现汇率约合 1,135.7 亿" data-title="62 台燃气发电机昼夜轰鸣如“喷气发动机”：美国新泽西州居民起诉微软等公司，指控 AI 数据中心严重扰民" data-date="12-05 23:15" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-05 23:15</span>
          <span class="news-item-title">62 台燃气发电机昼夜轰鸣如“喷气发动机”：美国新泽西州居民起诉微软等公司，指控 AI 数据中心严重扰民</span>
          <span class="news-value-point">💡 IT之家 12 月 5 日消息，据英国《独立报》报道，美国新泽西州多个家庭正起诉微软以及一座人工智能数据中心背后的两家公司，称该中心持续不断的噪…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/podcast/1049436/odyssey-ceo-oliver-cameron-ai-world-models-robotics-self-driving-cars-automation" target="_blank" rel="noopener" data-cat="keji" data-summary="今天，我们有一期有趣的Decoder节目——我们在AWS re:Invent大会上与Oliver Cameron一起进行的现场录制。他是Odyssey的首席执行官，这是一家人工智能公司，致力于构建所谓的“世界模型”，这些模型可以控制机器人和其他机械设备，" data-title="How to train your robot, with Odyssey CEO Oliver Cameron" data-date="12-05 23:00" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-05 23:00</span>
          <span class="news-item-title">Odyssey首席执行官Oliver Cameron教您如何训练机器人</span>
          <span class="news-item-title-en">How to train your robot, with Odyssey CEO Oliver Cameron</span>
          <span class="news-value-point">💡 今天，我们有一期有趣的Decoder节目——我们在AWS re:Invent大会上与Oliver Cameron一起进行的现场录制</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/04/technology/jensen-huang-congress-testimony.html" target="_blank" rel="noopener" data-cat="keji" data-summary="在一次闭门会议上，黄仁勋还向众议院议员透露，在5月陪同特朗普总统访华后，他曾与一名与中国情报部门有联系的女性会面。" data-title="Nvidia C.E.O. Said He Met With Alice Huang After Trump’s May Visit to China" data-date="12-05 21:08" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-05 21:08</span>
          <span class="news-item-title">英伟达首席执行官表示，他在特朗普5月访华后会见了黄仁勋的母亲黄仁爱</span>
          <span class="news-item-title-en">Nvidia C.E.O. Said He Met With Alice Huang After Trump’s May Visit to China</span>
          <span class="news-value-point">💡 在一次闭门会议上，黄仁勋还向众议院议员透露，在5月陪同特朗普总统访华后，他曾与一名与中国情报部门有联系的女性会面</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-05/10743508.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="中新社上海12月5日电 (记者 许婧)2026高等教育国际论坛年会5日在同济大学开幕。来自36个国家和地区以及20余个国际组织和政府机构代表，近500位中外大学校长、专家学者齐聚一堂，围绕人工智能浪潮下高等教育变革、拔尖创新人才培养等议题展开深入研讨。" data-title="中外专家学者在上海共论新科技革命时代的大学人才培养" data-date="12-05 21:00" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-05 21:00</span>
          <span class="news-item-title">中外专家学者在上海共论新科技革命时代的大学人才培养</span>
          <span class="news-value-point">💡 中新社上海12月5日电 (记者 许婧)2026高等教育国际论坛年会5日在同济大学开幕</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-05/10743497.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="中新网广州12月5日电 (记者 蔡敏婕)自国家部署实施“人工智能+医疗卫生”行动以来，仅1年的时间，医疗AI已经从“有没有”转向“好不好用”，而且转得很快。" data-title="钟南山：医疗AI 要回到临床，还要经得住多重考验" data-date="12-05 20:50" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-05 20:50</span>
          <span class="news-item-title">钟南山：医疗AI 要回到临床，还要经得住多重考验</span>
          <span class="news-value-point">💡 中新网广州12月5日电 (记者 蔡敏婕)自国家部署实施“人工智能+医疗卫生”行动以来，仅1年的时间，医疗AI已经从“有没有”转向“好不好用”，而…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/car-owner-uses-claude-to-diagnose-car-problem-from-2-minute-audio-recording-ai-identifies-odd-throbbing-sound-qualified-mechanic-confirms-claudes-spectrogram-analysis-diagnosis" target="_blank" rel="noopener" data-cat="keji" data-summary="该人工智能工具使用音频频谱图和NVH分析来确定汽车的故障所在。" data-title="Car owner uses Claude AI to correctly diagnose car problem from 2-minute audio recording" data-date="12-05 20:42" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-05 20:42</span>
          <span class="news-item-title">车主使用 Claude AI 通过 2 分钟的录音正确诊断车辆故障</span>
          <span class="news-item-title-en">Car owner uses Claude AI to correctly diagnose car problem from 2-minute audio recording</span>
          <span class="news-value-point">💡 该人工智能工具使用音频频谱图和NVH分析来确定汽车的故障所在</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/05/world/asia/sympathy-china-huang-congress.html" target="_blank" rel="noopener" data-cat="keji" data-summary="一些中国评论员在听证会上看到了种族因素，而分析人士则认为，两党对加强对先进芯片出口管制的共识正在变得更加强硬。" data-title="Sympathy and Indignation in China After Huang’s Grilling in Congress" data-date="12-05 17:55" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-05 17:55</span>
          <span class="news-item-title">黄在美国国会接受质询后，中国民众表现出同情和愤慨</span>
          <span class="news-item-title-en">Sympathy and Indignation in China After Huang’s Grilling in Congress</span>
          <span class="news-value-point">💡 一些中国评论员在听证会上看到了种族因素，而分析人士则认为，两党对加强对先进芯片出口管制的共识正在变得更加强硬</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/515552.html" target="_blank" rel="noopener" data-cat="keji" data-summary="循环放进编码器，真的更有用吗？" data-title="DeepSeek爆改成循环Transformer！4张GPU就能循环8轮" data-date="12-05 17:22" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-05 17:22</span>
          <span class="news-item-title">DeepSeek爆改成循环Transformer！4张GPU就能循环8轮</span>
          <span class="news-value-point">💡 循环放进编码器，真的更有用吗</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/515539.html" target="_blank" rel="noopener" data-cat="keji" data-summary="Anthropic公开历代Claude训练底牌" data-title="Claude预训练loss曲线公开！烧掉的算力远低预期" data-date="12-05 17:19" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-05 17:19</span>
          <span class="news-item-title">Claude预训练loss曲线公开！烧掉的算力远低预期</span>
          <span class="news-value-point">💡 Anthropic公开历代Claude训练底牌</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/515519.html" target="_blank" rel="noopener" data-cat="keji" data-summary="1999年，Agent就得有记忆了" data-title="上世纪国产Agent论文火了！满篇当今AI热词，武汉理工出品" data-date="12-05 17:13" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-05 17:13</span>
          <span class="news-item-title">上世纪国产Agent论文火了！满篇当今AI热词，武汉理工出品</span>
          <span class="news-value-point">💡 1999年，Agent就得有记忆了</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/515507.html" target="_blank" rel="noopener" data-cat="keji" data-summary="两条技术路线，寻找四维空间的反例" data-title="刚刚，OpenAI宣称证伪四维光滑庞加莱猜想！" data-date="12-05 17:05" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-05 17:05</span>
          <span class="news-item-title">刚刚，OpenAI宣称证伪四维光滑庞加莱猜想！</span>
          <span class="news-value-point">💡 两条技术路线，寻找四维空间的反例</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c5y4jwxkmr74o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="当多米尼克·卡尔弗特-勒温于2025年8月来到埃兰路球场时，很少有人能想象到他会改变利兹联的命运，或者重返英格兰队。" data-title="&#39;People wrote me off&#39; - critics fuel Calvert-Lewin&#39;s Leeds revival" data-date="12-06 04:32" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-06 04:32</span>
          <span class="news-item-title">“人们不看好我”——批评声音助推卡尔弗特-勒温在利兹联的复苏</span>
          <span class="news-item-title-en">'People wrote me off' - critics fuel Calvert-Lewin's Leeds revival</span>
          <span class="news-value-point">💡 当多米尼克·卡尔弗特-勒温于2025年8月来到埃兰路球场时，很少有人能想象到他会改变利兹联的命运，或者重返英格兰队</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13619847/england-verdict-200-days-until-the-start-of-world-cup-2027-in-brazil-how-are-the-lionesses-shaping-up" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="英格兰队已锁定2027年世界杯参赛资格。距离世界杯在巴西开幕还有 200 多天，萨莉娜·维赫曼的球队目前状态如何？她们是否具备在赛事中走得更远的实力？" data-title="200 days until Women&#39;s World Cup 2027: What shape are England in?" data-date="12-06 04:10" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-06 04:10</span>
          <span class="news-item-title">距离 2027 年女足世界杯还有 200 天：英格兰队的状态如何？</span>
          <span class="news-item-title-en">200 days until Women's World Cup 2027: What shape are England in?</span>
          <span class="news-value-point">💡 英格兰队已锁定2027年世界杯参赛资格</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13620577/womens-world-cup-anna-patten-and-emily-murphy-send-ireland-through" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="爱尔兰共和国连续第二次晋级女足世界杯，都柏林创纪录的观众人数见证了球队以 2-0 战胜波兰，总比分 3-0 获胜。" data-title="Ireland seal 2027 Women&#39;s World Cup spot" data-date="12-06 04:04" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-06 04:04</span>
          <span class="news-item-title">爱尔兰锁定 2027 年女足世界杯参赛资格</span>
          <span class="news-item-title-en">Ireland seal 2027 Women's World Cup spot</span>
          <span class="news-value-point">💡 爱尔兰共和国连续第二次晋级女足世界杯，都柏林创纪录的观众人数见证了球队以 2-0 战胜波兰，总比分 3-0 获胜</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/st-mirren-vs-hearts/report/558434" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="哈茨队以 5-0 大胜圣米伦队，继续保持出色的得分势头，在苏格兰超级联赛的冠军争夺战中保持领先。" data-title="Hearts stretch winning run with rampant win at St Mirren" data-date="12-06 04:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-06 04:00</span>
          <span class="news-item-title">哈茨在对阵圣米伦的比赛中大获全胜，延续连胜势头</span>
          <span class="news-item-title-en">Hearts stretch winning run with rampant win at St Mirren</span>
          <span class="news-value-point">💡 哈茨队以 5-0 大胜圣米伦队，继续保持出色的得分势头，在苏格兰超级联赛的冠军争夺战中保持领先</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/nottingham-forest-vs-brighton-and-hove-albion/report/559582" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在城市球场一场精彩的0-0平局后，诺丁汉森林和布莱顿各得一分。" data-title="Brighton held at Forest and now four PL games without a win" data-date="12-06 03:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-06 03:30</span>
          <span class="news-item-title">布莱顿被诺丁汉森林逼平，目前已在英超联赛中四场不胜</span>
          <span class="news-item-title-en">Brighton held at Forest and now four PL games without a win</span>
          <span class="news-value-point">💡 在城市球场一场精彩的0-0平局后，诺丁汉森林和布莱顿各得一分</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cm5y1gl3n5e4o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="排名垫底的水晶宫在过去几天里曾两次在补时阶段领先，但最终都未能取得胜利。" data-title="Frank stunned as Palace suffer late heartbreak twice in four days" data-date="12-06 02:48" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-06 02:48</span>
          <span class="news-item-title">水晶宫四天内两次在临近终场时被绝杀，弗兰克感到震惊</span>
          <span class="news-item-title-en">Frank stunned as Palace suffer late heartbreak twice in four days</span>
          <span class="news-value-point">💡 排名垫底的水晶宫在过去几天里曾两次在补时阶段领先，但最终都未能取得胜利</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/manchester-united-vs-coventry-city/report/559580" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="尽管球迷抗议导致开球时间延迟，曼联仍在老特拉福德以 3-1 战胜考文垂，结束了 11 场不胜的颓势。" data-title="Man Utd earn first win under Pochettino after protests delay game vs Coventry" data-date="12-06 02:35" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-06 02:35</span>
          <span class="news-item-title">在对阵考文垂的比赛因抗议而延迟后，曼联在波切蒂诺的带领下取得首场胜利</span>
          <span class="news-item-title-en">Man Utd earn first win under Pochettino after protests delay game vs Coventry</span>
          <span class="news-value-point">💡 尽管球迷抗议导致开球时间延迟，曼联仍在老特拉福德以 3-1 战胜考文垂，结束了 11 场不胜的颓势</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/brentford-vs-manchester-city/live/559576" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Brentford and Man City pushing for opener LIVE!" data-title="Brentford and Man City pushing for opener LIVE!" data-date="12-06 02:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-06 02:30</span>
          <span class="news-item-title">布伦特福德和曼城力争开门红，敬请观看直播！</span>
          <span class="news-item-title-en">Brentford and Man City pushing for opener LIVE!</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13620207/moises-caicedo-energises-chelsea-as-andoni-iraolas-liverpool-stall-amid-squad-depth-issues-premier-league-hits-and-misses" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Hits and misses: Caicedo energises Chelsea while Liverpool&#39;s progress stalls" data-title="Hits and misses: Caicedo energises Chelsea while Liverpool&#39;s progress stalls" data-date="12-06 02:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-06 02:00</span>
          <span class="news-item-title">喜与忧：凯塞多为切尔西注入活力，利物浦的进步停滞不前</span>
          <span class="news-item-title-en">Hits and misses: Caicedo energises Chelsea while Liverpool's progress stalls</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13620207/moises-caicedo-energises-chelsea-as-andoni-iraolas-liverpool-stall-amid-squad-depth-issues-premier-league-hits-and-misses" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Hits and misses: Caicedo energises Chelsea while Liverpool&#39;s progress stalls" data-title="Hits and misses: Caicedo energises Chelsea while Liverpool&#39;s progress stalls" data-date="12-06 02:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-06 02:00</span>
          <span class="news-item-title">喜与忧：凯塞多为切尔西注入活力，利物浦的进步停滞不前</span>
          <span class="news-item-title-en">Hits and misses: Caicedo energises Chelsea while Liverpool's progress stalls</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/celtic-vs-st-johnstone/report/558430" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="詹姆斯·福雷斯特连续第18个赛季进球，凯尔特人队以5-1的大比分战胜圣约翰斯顿队，强势重返苏格兰超级联赛榜首。" data-title="Forrest scores in 18th consecutive season as Celtic return top" data-date="12-06 01:09" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-06 01:09</span>
          <span class="news-item-title">凯尔特人重返榜首，福雷斯特连续第18个赛季进球</span>
          <span class="news-item-title-en">Forrest scores in 18th consecutive season as Celtic return top</span>
          <span class="news-value-point">💡 詹姆斯·福雷斯特连续第18个赛季进球，凯尔特人队以5-1的大比分战胜圣约翰斯顿队，强势重返苏格兰超级联赛榜首</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cqx2w4jwkvv1o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在利物浦以 0-3 惨败给切尔西，创下本赛季上半程最差战绩后，本周对安多尼·伊拉奥拉的“长腿”球队来说是一次现实的考验。" data-title="Lethargic Liverpool struggle to maintain Iraola intensity" data-date="12-06 00:39" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-06 00:39</span>
          <span class="news-item-title">萎靡不振的利物浦苦苦支撑，难以跟上伊拉奥拉的节奏</span>
          <span class="news-item-title-en">Lethargic Liverpool struggle to maintain Iraola intensity</span>
          <span class="news-value-point">💡 在利物浦以 0-3 惨败给切尔西，创下本赛季上半程最差战绩后，本周对安多尼·伊拉奥拉的“长腿”球队来说是一次现实的考验</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cwm2mr8v3z47o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="哈维·阿隆索表示，切尔西在斯坦福桥球场以 3-0 大胜利物浦，打出了“本年度最完美的表现”。" data-title="Caicedo in midfield, Welbeck up top - Alonso&#39;s Chelsea click" data-date="12-06 00:36" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-06 00:36</span>
          <span class="news-item-title">凯塞多在中场，韦尔贝克在前锋——阿隆索的切尔西运转良好</span>
          <span class="news-item-title-en">Caicedo in midfield, Welbeck up top - Alonso's Chelsea click</span>
          <span class="news-value-point">💡 哈维·阿隆索表示，切尔西在斯坦福桥球场以 3-0 大胜利物浦，打出了“本年度最完美的表现”</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cqn0de2xn63wo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="尽管球迷抗议并阻止球员离开老特拉福德俱乐部的卡灵顿训练基地，但曼联与考文垂城的比赛仍将于周六如期举行。" data-title="Man Utd v Coventry to kick off at 16:35 after fans blockade training ground" data-date="12-06 00:11" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-06 00:11</span>
          <span class="news-item-title">在球迷封锁训练场后，曼联对考文垂的比赛将于 16:35 开球</span>
          <span class="news-item-title-en">Man Utd v Coventry to kick off at 16:35 after fans blockade training ground</span>
          <span class="news-value-point">💡 尽管球迷抗议并阻止球员离开老特拉福德俱乐部的卡灵顿训练基地，但曼联与考文垂城的比赛仍将于周六如期举行</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c3pw40qpy217o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="凭借莫伊塞斯·凯塞多、埃马纽埃尔·埃梅加和埃斯特瓦奥的进球，切尔西以 3-0 击败了 10 人应战的利物浦。以下是我们对球员的评分，以及您的评分。" data-title="Nightmare for Barcola and Caicedo runs show - Chelsea v Liverpool player ratings" data-date="12-05 22:34" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-05 22:34</span>
          <span class="news-item-title">巴尔科拉的噩梦，凯塞多大放异彩——切尔西对阵利物浦球员评分</span>
          <span class="news-item-title-en">Nightmare for Barcola and Caicedo runs show - Chelsea v Liverpool player ratings</span>
          <span class="news-value-point">💡 凭借莫伊塞斯·凯塞多、埃马纽埃尔·埃梅加和埃斯特瓦奥的进球，切尔西以 3-0 击败了 10 人应战的利物浦</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.nytimes.com/2026/12/05/us/politics/nidal-hasan-fort-hood-execution-firing-squad.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="前陆军精神病医生尼达尔·马利克·哈桑（Nidal Malik Hasan）于2009年在得克萨斯州胡德堡（Fort Hood）开枪打死13人。" data-title="Nidal Hasan, Fort Hood Shooter, Is Executed by Firing Squad" data-date="12-06 04:42" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-06 04:42</span>
          <span class="news-item-title">胡德堡枪击案凶手尼达尔·哈桑被行刑队枪决</span>
          <span class="news-item-title-en">Nidal Hasan, Fort Hood Shooter, Is Executed by Firing Squad</span>
          <span class="news-value-point">💡 前陆军精神病医生尼达尔·马利克·哈桑（Nidal Malik Hasan）于2009年在得克萨斯州胡德堡（Fort Hood）开枪打死13人</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/games/1050746/fortnite-infinite-battle-royale-first-person" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Epic Games将再次重启《堡垒之夜》，这款游戏的“下一个时代”名为《堡垒之夜：无限》，将带来重大变化。如果你赢得一场大逃杀比赛，你可以带着上一场比赛的装备出现在另一场直播比赛中。当" data-title="Fortnite launches its ‘next era’ with a new way to play" data-date="12-06 04:33" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-06 04:33</span>
          <span class="news-item-title">《堡垒之夜》以全新玩法开启“下一个时代”</span>
          <span class="news-item-title-en">Fortnite launches its ‘next era’ with a new way to play</span>
          <span class="news-value-point">💡 Epic Games将再次重启《堡垒之夜》，这款游戏的“下一个时代”名为《堡垒之夜：无限》，将带来重大变化</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/05/youtube-says-its-cutting-off-fully-ai-tracks-from-subscription-payouts/" target="_blank" rel="noopener" data-cat="zonghe" data-summary="YouTube没有删除或完全取消AI生成音乐的变现功能。" data-title="YouTube says it’s cutting off ‘fully AI’ tracks from subscription payouts" data-date="12-06 02:51" data-source="TechCrunch">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-06 02:51</span>
          <span class="news-item-title">YouTube表示，将从订阅收入中剔除“完全由人工智能生成”的曲目</span>
          <span class="news-item-title-en">YouTube says it’s cutting off ‘fully AI’ tracks from subscription payouts</span>
          <span class="news-value-point">💡 YouTube没有删除或完全取消AI生成音乐的变现功能</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/golf/news/12040/13620360/nedbank-golf-challenge-justin-rose-one-shot-adrift-ahead-of-final-round-with-bryson-dechambeau-five-strokes-off-lead" target="_blank" rel="noopener" data-cat="zonghe" data-summary="贾斯汀·罗斯（Justin Rose）在内德班克高尔夫挑战赛（Nedbank Golf Challenge）的最后一轮比赛中落后领先者一杆，而布莱森·德尚博（Bryson DeChambeau）在退出LIV高尔夫并加入DP世界巡回赛后的首场比赛中落后领先者戴维斯·布莱恩特（Davis Bryant）五杆。" data-title="Rose one off pace at Nedbank Challenge with DeChambeau lurking" data-date="12-06 00:20" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-06 00:20</span>
          <span class="news-item-title">罗斯在尼德班克挑战赛中领先一杆，德尚博紧随其后</span>
          <span class="news-item-title-en">Rose one off pace at Nedbank Challenge with DeChambeau lurking</span>
          <span class="news-value-point">💡 贾斯汀·罗斯（Justin Rose）在内德班克高尔夫挑战赛（Nedbank Golf Challenge）的最后一轮比赛中落后领先者一杆，而布…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/tech/1050315/telepathic-instruments-charl-laubscher-interview" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Charl Laubscher的名气不及Tame Impala的Kevin Parker。但如果没有他，风靡网络的Orchid合成器就不会存在。十四年前，Laubscher创立了设计公司Love and Money，这家公司最终促成了" data-title="Telepathic Instruments co-founder Charl Laubscher feels ‘gross’ about how much he relies on Google" data-date="12-06 00:00" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-06 00:00</span>
          <span class="news-item-title">Telepathic Instruments联合创始人Charl Laubscher对自己的Google依赖程度感到“恶心”</span>
          <span class="news-item-title-en">Telepathic Instruments co-founder Charl Laubscher feels ‘gross’ about how much he relies on Google</span>
          <span class="news-value-point">💡 Charl Laubscher的名气不及Tame Impala的Kevin Parker</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/gadgets/1050844/hallmark-keepsake-sony-playstation-console-ornament-deal-sale" target="_blank" rel="noopener" data-cat="zonghe" data-summary="作为90年代的孩子，我坦白说，我对索尼的初代PlayStation游戏机情有独钟，这款游戏机在1995年那个美好的年代上架销售。这也许就是为什么 Hallmark 推出的这款新式 Keepsake 装饰品如此吸引我，即使其建议零售价为" data-title="Hallmark’s PlayStation ornament is a great console replica for just $20" data-date="12-05 23:58" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-05 23:58</span>
          <span class="news-item-title">Hallmark的PlayStation装饰品是一款出色的游戏机模型，售价仅20美元</span>
          <span class="news-item-title-en">Hallmark’s PlayStation ornament is a great console replica for just $20</span>
          <span class="news-value-point">💡 作为90年代的孩子，我坦白说，我对索尼的初代PlayStation游戏机情有独钟，这款游戏机在1995年那个美好的年代上架销售</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/037/557.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 5 日消息，华为董事、终端 BG CEO 何刚今日发文称，鸿蒙终端设备数突破一亿是全新起点，华为将持续加码鸿蒙投入。IT之家注意到，今年 11 月 24 日，华为鸿蒙 HarmonyOS 终端设备数官宣破亿。针对“鸿蒙终端设备数量突破 1 亿台，对鸿蒙生态发展意味着什么？这个里程碑为何有意义？”这一问题，华为官方在官网中也给出了解答：这标志着鸿蒙生态跨越规模临界点，已融入日常生活，深入千行百业，进入发展新阶段。这是由众多合作伙伴、开发者协同攻坚和集体冲锋的结果，他们将中国互联网的应用创新、用户服务和商业实践带入了鸿蒙，奠定了生态可持续发展的基础。▲ IT之家开箱：华为鸿蒙一亿感恩有礼实体纪念章华为鸿蒙一亿感恩有礼实体纪念章领取活动于今天 10:00 开启报名，用户可以在“" data-title="华为何刚：鸿蒙终端设备数突破一亿是全新起点，将持续加码鸿蒙投入" data-date="12-05 23:29" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-05 23:29</span>
          <span class="news-item-title">华为何刚：鸿蒙终端设备数突破一亿是全新起点，将持续加码鸿蒙投入</span>
          <span class="news-value-point">💡 IT之家 12 月 5 日消息，华为董事、终端 BG CEO 何刚今日发文称，鸿蒙终端设备数突破一亿是全新起点，华为将持续加码鸿蒙投入</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/racing/news/12040/13620345/il-etait-temps-cruises-to-tingle-creek-chase-victory-at-sandown-for-willie-mullins-and-paul-townend" target="_blank" rel="noopener" data-cat="zonghe" data-summary="在桑当赛马场举行的Betfair Tingle Creek障碍赛中，Il Etait Temps以势不可挡的表现，在两英里障碍赛中展现了其卓越的实力。" data-title="Il Etait Temps cruises to Tingle Creek victory at Sandown" data-date="12-05 23:22" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-05 23:22</span>
          <span class="news-item-title">Il Etait Temps在桑当赛马场轻松赢得Tingle Creek大奖赛冠军</span>
          <span class="news-item-title-en">Il Etait Temps cruises to Tingle Creek victory at Sandown</span>
          <span class="news-value-point">💡 在桑当赛马场举行的Betfair Tingle Creek障碍赛中，Il Etait Temps以势不可挡的表现，在两英里障碍赛中展现了其卓越的…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/racing/news/12040/13620334/kabral-du-mathan-lives-up-to-billing-in-henry-viii-novices-chase-at-sandown-with-win-for-dan-skelton" target="_blank" rel="noopener" data-cat="zonghe" data-summary="在桑当举行的精彩Betfair亨利八世新秀障碍赛中，丹·斯凯尔顿（Dan Skelton）的赛马Kabral Du Mathan在最后两道障碍前跃出两记漂亮的飞越，击败了Cristal d&#39;Estruval，但这场比赛却笼罩着一丝悲伤。" data-title="Kabral Du Mathan lives up to billing in Sandown&#39;s Henry VIII" data-date="12-05 23:14" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-05 23:14</span>
          <span class="news-item-title">Kabral Du Mathan在桑当赛马场的亨利八世赛中不负众望</span>
          <span class="news-item-title-en">Kabral Du Mathan lives up to billing in Sandown's Henry VIII</span>
          <span class="news-value-point">💡 在桑当举行的精彩Betfair亨利八世新秀障碍赛中，丹·斯凯尔顿（Dan Skelton）的赛马Kabral Du Mathan在最后两道障碍前…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/037/555.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 5 日消息，Windows XP 经典壁纸的拍摄者查尔斯 · 奥里尔（Charles O&#39;Rear）于 11 月 17 日在北卡罗来纳州亨德森维尔（Hendersonville）因癌症病逝，享年 84 岁。据《圣海伦娜星报》（St. Helena Star）当地时间 12 月 3 日报道，奥里尔曾是圣海伦娜居民，以拍摄 Windows XP 默认壁纸《Bliss》（原名《Bucolic Green Hills》）而闻名。这张照片拍摄于 1996 年 1 月。奥里尔当时驱车前往加州马林县看望妻子拉金，途中在索诺玛县被一片连绵的翠绿山丘吸引，用玛米亚（Mamiya）RZ67 相机搭配富士胶卷拍下这一画面。微软于 2000 年左右购得版权，2001 年将其作为 Windows" data-title="微软 Windows XP 经典壁纸《Bliss》摄影师查尔斯 · 奥里尔去世：享年 84 岁，作品摄于 1996 年" data-date="12-05 23:11" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-05 23:11</span>
          <span class="news-item-title">微软 Windows XP 经典壁纸《Bliss》摄影师查尔斯 · 奥里尔去世：享年 84 岁，作品摄于 1996 年</span>
          <span class="news-value-point">💡 IT之家 12 月 5 日消息，Windows XP 经典壁纸的拍摄者查尔斯 · 奥里尔（Charles O'Rear）于 11 月 17 日在…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/laptops/gaming-laptops/best-buy-slashes-usd890-off-the-rtx-5070-powered-hp-hyperx-omen-15-gaming-laptop-16-core-ryzen-9-8940hx-180-hz-2-5k-display-and-upgradeable-memory" target="_blank" rel="noopener" data-cat="zonghe" data-summary="HP HyperX Omen 15 搭载 16 核 Ryzen 9 处理器、RTX 5070 显卡和 180Hz 2.5K 显示屏，带来引人入胜的游戏体验。" data-title="Best Buy slashes $890 off the RTX 5070-powered HP HyperX Omen 15 gaming laptop — 16-core Ryzen 9 8940HX, 180 Hz 2.5K display, and upgradeable memory" data-date="12-05 23:11" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-05 23:11</span>
          <span class="news-item-title">Best Buy 将搭载 RTX 5070 的 HP HyperX Omen 15 游戏笔记本电脑降价 890 美元——配备 16 核 Ryzen 9 8940HX、180Hz 2.5K 显示屏和可升级内存</span>
          <span class="news-item-title-en">Best Buy slashes $890 off the RTX 5070-powered HP HyperX Omen 15 gaming laptop — 16-core Ryzen 9 8940HX, 180 Hz 2.5K display, and upgradeable memory</span>
          <span class="news-value-point">💡 HP HyperX Omen 15 搭载 16 核 Ryzen 9 处理器、RTX 5070 显卡和 180Hz 2.5K 显示屏，带来引人入胜…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/05/us/politics/execution-nidal-hasan-firing-squad-fort-hood.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="最高法院拒绝为哈桑先生出面干预，一支行刑队将于周六在得克萨斯州胡德堡将他枪决。此前，该处决原定进行直播。" data-title="Army Set to Execute Nidal Hasan, Fort Hood Shooter, by Firing Squad" data-date="12-05 23:10" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-05 23:10</span>
          <span class="news-item-title">陆军将以行刑队枪决的方式处决福特胡德枪击案凶手尼达尔·哈桑</span>
          <span class="news-item-title-en">Army Set to Execute Nidal Hasan, Fort Hood Shooter, by Firing Squad</span>
          <span class="news-value-point">💡 最高法院拒绝为哈桑先生出面干预，一支行刑队将于周六在得克萨斯州胡德堡将他枪决</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/f1/news/12040/13620179/abu-dhabi-gp-qualifying-isack-hadjar-claims-maiden-f1-pole-after-outpacing-red-bull-team-mate-max-verstappen-at-season-finale" target="_blank" rel="noopener" data-cat="zonghe" data-summary="在阿布扎比大奖赛排位赛中，伊萨克·哈贾尔（Isack Hadjar）在表现上超越了红牛车队队友马克斯·维斯塔潘（Max Verstappen），获得了自己F1生涯的第一个杆位。" data-title="Hadjar claims maiden F1 pole at Abu Dhabi GP" data-date="12-05 23:10" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-05 23:10</span>
          <span class="news-item-title">哈贾尔在阿布扎比大奖赛上夺得F1首个杆位</span>
          <span class="news-item-title-en">Hadjar claims maiden F1 pole at Abu Dhabi GP</span>
          <span class="news-value-point">💡 在阿布扎比大奖赛排位赛中，伊萨克·哈贾尔（Isack Hadjar）在表现上超越了红牛车队队友马克斯·维斯塔潘（Max Verstappen），…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/037/553.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 5 日消息，国产科幻动画《灵笼》全新主线篇章《灵笼：落子无悔》前瞻 PV 今日正式发布。该作品由哔哩哔哩与艺画开天联合出品，剧情承接《灵笼》第二季结局，已确认将于 2027 年下半年在 B 站独播。根据官方公布的剧情简介，第二季收官后，龙骨村已经锁定雨燕号的坠落地点，并发现马克的踪迹。车队即将驶入一片陌生区域，当地的玛娜生态呈现出此前未曾出现过的新形态。《灵笼：落子无悔》将以车队成员的视角展开故事，讲述他们在末日绝境中的选择。官方介绍称，新篇章将继续围绕人类生存、个体情感与文明延续等主题展开。此次推出的《灵笼：落子无悔》属于第二季结束后的全新主线剧情，并非番外篇。前瞻 PV 还透露了新篇章的重要剧情悬念：马克将面临怎样的抉择，以及复活挚爱的希望与人类存续危机之间的冲突。此" data-title="国产科幻动画《灵笼：落子无悔》前瞻 PV 发布：承接第二季剧情，2027 年 B 站独播" data-date="12-05 22:58" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-05 22:58</span>
          <span class="news-item-title">国产科幻动画《灵笼：落子无悔》前瞻 PV 发布：承接第二季剧情，2027 年 B 站独播</span>
          <span class="news-value-point">💡 IT之家 12 月 5 日消息，国产科幻动画《灵笼》全新主线篇章《灵笼：落子无悔》前瞻 PV 今日正式发布</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-05/10743543.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="26名遇难者均为鲁BC3986乘客，隧道内墙体大面积破损变黑，涉事客车被熏黑……沈海高速福鼎隧道着火事故最新消息汇总(现场视频+图片)" data-title="沈海高速福鼎隧道着火事故最新消息汇总（现场视频+图片）" data-date="12-05 22:51" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-05 22:51</span>
          <span class="news-item-title">沈海高速福鼎隧道着火事故最新消息汇总（现场视频+图片）</span>
          <span class="news-value-point">💡 26名遇难者均为鲁BC3986乘客，隧道内墙体大面积破损变黑，涉事客车被熏黑……沈海高速福鼎隧道着火事故最新消息汇总(现场视频+图片)</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-06 04:44（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
