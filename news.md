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
      <span>2026-12-17 22:31 抓取更新</span>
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
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×18 · 天空体育×17</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.nytimes.com/2026/12/17/world/europe/burnham-uk-abolish-house-of-lords.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="首相安迪·伯纳姆（Andy Burnham）公布了一项提案，提议废除这个存在了几个世纪之久的非选举产生的议院，作为该国10年计划的一部分。" data-title="UK Leader Burnham Vows to Abolish House of Lords and Replace With Elected Senate" data-date="12-17 22:01" data-source="纽约时报">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
        <span class="hero-featured-date">🕒 12-17 22:01</span>
      </div>
      <h2 class="hero-featured-title">英国工党领袖伯纳姆誓言废除上议院，并以民选参议院取而代之</h2>
      <div class="hero-featured-title-en">UK Leader Burnham Vows to Abolish House of Lords and Replace With Elected Senate</div>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://techcrunch.com/2026/12/17/lutnick-testifies-on-megaspeed-delay-as-senators-ask-who-knew-what-and-when/" target="_blank" rel="noopener" data-cat="keji" data-summary="商务部长霍华德·卢特尼克（Howard Lutnick）在参议院银行委员会就Nvidia丑闻作证，参议员们向他施压，质问尽管有四个机构敦促采取行动，但商务部为何拖延将Megaspeed列入黑名单。" data-title="Lutnick testifies on Megaspeed delay as senators ask, ‘Who knew what and when?’" data-date="12-17 22:30" data-source="TechCrunch">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
      </div>
      <p class="hero-sub-title">应参议员要求，卢特尼克就Megaspeed延迟一事作证，参议员提问：“谁在什么时候知道什么？”</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/football/news/12040/13624807/nick-cushing-to-arsenal-women-who-is-the-former-man-city-women-head-coach-and-why-do-the-gunners-want-him" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在英格兰女子足球界，很难找到比尼克·库欣（Nick Cushing）更受尊敬的教练。现在，他即将以阿森纳新任主教练的身份重返英超女足联赛（WSL）——枪手终于迎来了他们苦苦追寻了两年的目标人选。" data-title="Who is Nick Cushing and why do Arsenal want him?" data-date="12-17 21:15" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">尼克·库欣是谁？阿森纳为什么想要他？</p>
    </a>
    <a class="hero-sub-card" href="https://www.chinanews.com.cn/sh/2026/12-17/10750715.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新社杭州12月17日电 (钱晨菲)杭州出入境边防检查站(以下简称“杭州边检”)17日发布消息称，截至当天18时许，杭州口岸今年出入境人员数量突破500万人次。" data-title="今年入境杭州外国人超49万人次  创历史新高" data-date="12-17 22:03" data-source="中国新闻网">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
      </div>
      <p class="hero-sub-title">今年入境杭州外国人超49万人次  创历史新高</p>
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
        <a class="news-item" href="https://www.nytimes.com/2026/12/17/world/europe/burnham-uk-abolish-house-of-lords.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="首相安迪·伯纳姆（Andy Burnham）公布了一项提案，提议废除这个存在了几个世纪之久的非选举产生的议院，作为该国10年计划的一部分。" data-title="UK Leader Burnham Vows to Abolish House of Lords and Replace With Elected Senate" data-date="12-17 22:01" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-17 22:01</span>
          <span class="news-item-title">英国工党领袖伯纳姆誓言废除上议院，并以民选参议院取而代之</span>
          <span class="news-item-title-en">UK Leader Burnham Vows to Abolish House of Lords and Replace With Elected Senate</span>
          <span class="news-value-point">💡 首相安迪·伯纳姆（Andy Burnham）公布了一项提案，提议废除这个存在了几个世纪之久的非选举产生的议院，作为该国10年计划的一部分</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-17/10750711.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="日本广岛县广岛市议会17日通过决议案，要求日本政府今后继续坚持“无核三原则”。" data-title="日本广岛市通过决议 要求坚持“无核三原则”" data-date="12-17 21:56" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-17 21:56</span>
          <span class="news-item-title">日本广岛市通过决议 要求坚持“无核三原则”</span>
          <span class="news-value-point">💡 日本广岛县广岛市议会17日通过决议案，要求日本政府今后继续坚持“无核三原则”</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-17/10750660.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="当地时间12月15日晚，习近平主席在迈阿密同美国总统特朗普举行会晤。这是中美元首今年第四次会晤。2026年，从北京、华盛顿、深圳到迈阿密，两国元首一年四度聚首，实现两次互访，再次刷新中美交往历史。作为世界上最复杂、最重要的双边关系之一，中美竞争与合作交织，如何跨越所谓“修昔底德陷阱”，开创大国交往互动的新范式，全世界都在等一个答案。本期《时评》带你读懂元首高频互动背后，两个大国的相处之道。" data-title="时评丨元首高频互访 中美重新定义大国相处之道" data-date="12-17 21:53" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-17 21:53</span>
          <span class="news-item-title">时评丨元首高频互访 中美重新定义大国相处之道</span>
          <span class="news-value-point">💡 当地时间12月15日晚，习近平主席在迈阿密同美国总统特朗普举行会晤</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-17/10750701.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网湛江12月17日电 (方伟彬 陈立武 陈思颖)珠海边检总站湛江边检站17日快速处置一起口岸紧急救助警情，为“帝荣”轮一名中国台湾籍摔伤船员开辟救助通道，为伤员及时送医救治争取宝贵时间。" data-title="广东湛江边检开通紧急救助通道 送医救治中国台湾籍船员" data-date="12-17 21:53" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-17 21:53</span>
          <span class="news-item-title">广东湛江边检开通紧急救助通道 送医救治中国台湾籍船员</span>
          <span class="news-value-point">💡 中新网湛江12月17日电 (方伟彬 陈立武 陈思颖)珠海边检总站湛江边检站17日快速处置一起口岸紧急救助警情，为“帝荣”轮一名中国台湾籍摔伤船员…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-17/10750702.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="全球媒体聚焦｜巴媒：中国展现全球合作新机制构建者的担当" data-title="巴媒：中国展现全球合作新机制构建者的担当" data-date="12-17 21:51" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-17 21:51</span>
          <span class="news-item-title">巴媒：中国展现全球合作新机制构建者的担当</span>
          <span class="news-value-point">💡 全球媒体聚焦｜巴媒：中国展现全球合作新机制构建者的担当</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-17/10750679.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网马尼拉12月17日电 菲律宾渔业和水产资源局17日表示，该国中东部东维萨亚斯地区受赤潮影响的海域已增至9处，涉及萨马省、莱特省、东萨马省和比利兰省。有关部门提醒民众，禁止采集、销售和食用受影响海域的贝类及小虾。" data-title="菲律宾中东部9处海域受赤潮影响 贝类及小虾禁采禁食" data-date="12-17 21:48" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-17 21:48</span>
          <span class="news-item-title">菲律宾中东部9处海域受赤潮影响 贝类及小虾禁采禁食</span>
          <span class="news-value-point">💡 中新网马尼拉12月17日电 菲律宾渔业和水产资源局17日表示，该国中东部东维萨亚斯地区受赤潮影响的海域已增至9处，涉及萨马省、莱特省、东萨马省和…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/17/us/politics/trump-epstein-files-veto-reaction.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="总统的决定遭到了知名民主党和共和党议员的批评，其中许多人发誓要推翻否决。" data-title="Trump’s Veto of Epstein Files Bill Draws Immediate Bipartisan Condemnation" data-date="12-17 21:47" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-17 21:47</span>
          <span class="news-item-title">特朗普否决爱泼斯坦档案法案，立即遭到两党谴责</span>
          <span class="news-item-title-en">Trump’s Veto of Epstein Files Bill Draws Immediate Bipartisan Condemnation</span>
          <span class="news-value-point">💡 总统的决定遭到了知名民主党和共和党议员的批评，其中许多人发誓要推翻否决</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-17/10750684.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网乌鲁木齐12月17日电 (胡嘉琛)新疆坎儿井保护范围不仅限于工程本体，其保护传承利用工作也纳入法规保护框架。" data-title="新疆修订法规守护坎儿井" data-date="12-17 21:46" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-17 21:46</span>
          <span class="news-item-title">新疆修订法规守护坎儿井</span>
          <span class="news-value-point">💡 中新网乌鲁木齐12月17日电 (胡嘉琛)新疆坎儿井保护范围不仅限于工程本体，其保护传承利用工作也纳入法规保护框架</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-17/10750670.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月17日电 综合美国有线电视新闻网及美国《国会山报》报道，当地时间12月16日晚(以下均为当地时间)，美国总统特朗普在一项要求强制公开更多爱泼斯坦案相关文件的透明法案即将自动生效前，否决了该法案。美国众议院将于17日上午就推翻特朗普的否决进行表决。" data-title="最后一刻，特朗普否决涉爱泼斯坦案文件透明法案，法案面临再表决" data-date="12-17 21:24" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-17 21:24</span>
          <span class="news-item-title">最后一刻，特朗普否决涉爱泼斯坦案文件透明法案，法案面临再表决</span>
          <span class="news-value-point">💡 中新网12月17日电 综合美国有线电视新闻网及美国《国会山报》报道，当地时间12月16日晚(以下均为当地时间)，美国总统特朗普在一项要求强制公开…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-17/10750657.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月17日电 新德里消息：印度媒体17日报道说，印度东部西孟加拉邦一处煤矿13日晚发生爆炸事故，截至17日，事故已造成33人死亡，仍有数十人被困井下。" data-title="印度矿难遇难人数升至33人" data-date="12-17 21:18" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-17 21:18</span>
          <span class="news-item-title">印度矿难遇难人数升至33人</span>
          <span class="news-value-point">💡 中新社北京12月17日电 新德里消息：印度媒体17日报道说，印度东部西孟加拉邦一处煤矿13日晚发生爆炸事故，截至17日，事故已造成33人死亡，仍…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-17/10750625.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社马尼拉12月17日电(记者 周璟)菲律宾参议院弹劾法庭17日裁定，副总统莎拉·杜特尔特弹劾案罪名成立。根据菲律宾宪法，莎拉被免去副总统职务，并被永久取消担任公职的资格。" data-title="菲律宾副总统莎拉遭弹劾 永久取消担任公职资格" data-date="12-17 21:15" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-17 21:15</span>
          <span class="news-item-title">菲律宾副总统莎拉遭弹劾 永久取消担任公职资格</span>
          <span class="news-value-point">💡 中新社马尼拉12月17日电(记者 周璟)菲律宾参议院弹劾法庭17日裁定，副总统莎拉·杜特尔特弹劾案罪名成立</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/tech/1058002/tiktok-eu-dsa-fine-addictive-design-features" target="_blank" rel="noopener" data-cat="shizheng" data-summary="根据欧盟的在线保护法，TikTok因“忽视其上瘾性设计对用户的有害影响”而被处以19.1亿欧元（约合16亿美元）的罚款。欧盟委员会表示，其发现TikTok的功能，例如……" data-title="TikTok hit with record $1.6 billion EU fine over ‘addictive’ design" data-date="12-17 21:07" data-source="The Verge">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-17 21:07</span>
          <span class="news-item-title">TikTok因“成瘾性”设计被欧盟处以创纪录的16亿美元罚款</span>
          <span class="news-item-title-en">TikTok hit with record $1.6 billion EU fine over ‘addictive’ design</span>
          <span class="news-value-point">💡 根据欧盟的在线保护法，TikTok因“忽视其上瘾性设计对用户的有害影响”而被处以19.1亿欧元（约合16亿美元）的罚款</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/17/us/politics/the-election-is-over-the-justice-department-is-still-seeking-sensitive-voter-data.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="这一举措反映了特朗普总统对选民欺诈的执念，而这种执念源于他的虚假言论，即非公民投票现象普遍存在，2020年大选对他“作弊”。" data-title="Trump’s Justice Department Is Still Seeking Sensitive Voter Data From States" data-date="12-17 18:04" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-17 18:04</span>
          <span class="news-item-title">特朗普的司法部仍在向各州索取敏感选民数据</span>
          <span class="news-item-title-en">Trump’s Justice Department Is Still Seeking Sensitive Voter Data From States</span>
          <span class="news-value-point">💡 这一举措反映了特朗普总统对选民欺诈的执念，而这种执念源于他的虚假言论，即非公民投票现象普遍存在，2020年大选对他“作弊”</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-17/10750371.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京12月17日电 (记者 张素 李京泽)12月17日，中国外交部发言人宣布：中共中央政治局委员、外交部长王毅将于12月20日至21日在福建省泉州市主持召开中国—中亚外长第七次会晤。哈萨克斯坦外长特列乌别尔季、吉尔吉斯斯坦外长库鲁巴耶夫、塔吉克斯坦外长穆赫里丁、乌兹别克斯坦外长赛义多夫、土库曼斯坦副外长库尔班诺夫以及中国—中亚机制秘书长孙炜东将与会。" data-title="王毅将主持召开中国—中亚外长第七次会晤  中方介绍安排与期待" data-date="12-17 15:47" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-17 15:47</span>
          <span class="news-item-title">王毅将主持召开中国—中亚外长第七次会晤  中方介绍安排与期待</span>
          <span class="news-value-point">💡 中新网北京12月17日电 (记者 张素 李京泽)12月17日，中国外交部发言人宣布：中共中央政治局委员、外交部长王毅将于12月20日至21日在福…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-17/10750360.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="12月17日，外交部发言人郭嘉昆主持例行记者会。有记者就美国参议院通过法案，限制中国汽车相关举措提问。" data-title="外交部：敦促美方停止将经贸问题政治化" data-date="12-17 15:38" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-17 15:38</span>
          <span class="news-item-title">外交部：敦促美方停止将经贸问题政治化</span>
          <span class="news-value-point">💡 12月17日，外交部发言人郭嘉昆主持例行记者会</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://techcrunch.com/2026/12/17/lutnick-testifies-on-megaspeed-delay-as-senators-ask-who-knew-what-and-when/" target="_blank" rel="noopener" data-cat="keji" data-summary="商务部长霍华德·卢特尼克（Howard Lutnick）在参议院银行委员会就Nvidia丑闻作证，参议员们向他施压，质问尽管有四个机构敦促采取行动，但商务部为何拖延将Megaspeed列入黑名单。" data-title="Lutnick testifies on Megaspeed delay as senators ask, ‘Who knew what and when?’" data-date="12-17 22:30" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-17 22:30</span>
          <span class="news-item-title">应参议员要求，卢特尼克就Megaspeed延迟一事作证，参议员提问：“谁在什么时候知道什么？”</span>
          <span class="news-item-title-en">Lutnick testifies on Megaspeed delay as senators ask, ‘Who knew what and when?’</span>
          <span class="news-value-point">💡 商务部长霍华德·卢特尼克（Howard Lutnick）在参议院银行委员会就Nvidia丑闻作证，参议员们向他施压，质问尽管有四个机构敦促采取行…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-17/10750716.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="12月16日，研修班学员在宇树科技观看四足机器人功能展示。 新华社记者 黄宗治 摄 12月16日，第三期经济、社会及文化权利人才研修班外方学员在浙江杭州参观宇树科技，感受中国人工智能技术发展。" data-title="第三期经济、社会及文化权利人才研修班外方学员在浙江杭州参观" data-date="12-17 21:59" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-17 21:59</span>
          <span class="news-item-title">第三期经济、社会及文化权利人才研修班外方学员在浙江杭州参观</span>
          <span class="news-value-point">💡 12月16日，研修班学员在宇树科技观看四足机器人功能展示</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/gpus/usd80-medical-imaging-gpu-converted-into-a-gaming-card-with-8gb-of-vram-runs-fortnite-at-75-fps-runs-games-on-windows-11-thanks-to-unofficial-radeon-id-driver-packager" target="_blank" rel="noopener" data-cat="keji" data-summary="YouTuber RandomGaminginHD 购买了一款用于医学成像的 Barco MXRT-6700 显卡（售价 80 美元），并将其改造成一款经济型游戏显卡。" data-title="$80 medical imaging GPU converted into a gaming card with 8GB of VRAM, runs Fortnite at 75 FPS" data-date="12-17 21:35" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-17 21:35</span>
          <span class="news-item-title">80 美元的医学影像 GPU 改造成了配备 8GB VRAM 的游戏显卡，可以以 75 FPS 的帧率运行《堡垒之夜》</span>
          <span class="news-item-title-en">$80 medical imaging GPU converted into a gaming card with 8GB of VRAM, runs Fortnite at 75 FPS</span>
          <span class="news-value-point">💡 YouTuber RandomGaminginHD 购买了一款用于医学成像的 Barco MXRT-6700 显卡（售价 80 美元），并将其改…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/17/us/politics/nvidia-secretive-influence-campaign.html" target="_blank" rel="noopener" data-cat="keji" data-summary="黄仁勋与一名与中国情报部门有联系的女性的婚外情只是故事的一部分。英伟达的密集游说活动导致特朗普政府的出口管制政策发生重大转变。" data-title="How Nvidia’s Secretive, High-Pressure Influence Campaign Reshaped A.I. Rules" data-date="12-17 21:34" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-17 21:34</span>
          <span class="news-item-title">英伟达如何通过秘密的高压游说活动重塑人工智能规则</span>
          <span class="news-item-title-en">How Nvidia’s Secretive, High-Pressure Influence Campaign Reshaped A.I. Rules</span>
          <span class="news-value-point">💡 黄仁勋与一名与中国情报部门有联系的女性的婚外情只是故事的一部分</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/043/740.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 17 日消息，据 Phoronix 今日报道，Oracle 虚拟机软件 VirtualBox 或将迎来社区分叉。VirtualBox 前开发者 Alexander Eichner 表示，部分前项目成员正在评估以新名称继续开发这款软件，希望延续过去二十多年积累的项目成果。不过，目前相关计划仍处于评估阶段。他在 VirtualBox 的 GitHub 项目页面发表个人声明称，Oracle 原开发团队几乎已经全部离开，项目目前基本处于维护模式。他表示，自己为团队过去二十年打造的产品感到骄傲，不希望看到它就此消亡。他表示，VirtualBox 的开源基础版本已经包含绝大多数用户需要的功能，目前闭源扩展包主要只剩下 Intel PXE ROM 和 OCI（IT之家注：Oracle" data-title="Oracle VirtualBox 开发团队几乎全部离开，前成员考虑接手维护" data-date="12-17 21:32" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-17 21:32</span>
          <span class="news-item-title">Oracle VirtualBox 开发团队几乎全部离开，前成员考虑接手维护</span>
          <span class="news-value-point">💡 IT之家 12 月 17 日消息，据 Phoronix 今日报道，Oracle 虚拟机软件 VirtualBox 或将迎来社区分叉</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/report/1057810/ai-agents-liability-banking-shopping-law" target="_blank" rel="noopener" data-cat="keji" data-summary="在过去几个月里，包括花旗银行、美国银行和摩根大通在内的多家金融机构都警告过他们的客户：如果您允许人工智能代理访问您的账户，出了问题就别来找我们哭诉。随着用户开始向代理授予访问权限，" data-title="Who’s responsible for what an AI agent does with your money? No one’s sure" data-date="12-17 21:30" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-17 21:30</span>
          <span class="news-item-title">谁对AI代理如何处置您的资金负责？没人能确定。</span>
          <span class="news-item-title-en">Who’s responsible for what an AI agent does with your money? No one’s sure</span>
          <span class="news-value-point">💡 在过去几个月里，包括花旗银行、美国银行和摩根大通在内的多家金融机构都警告过他们的客户：如果您允许人工智能代理访问您的账户，出了问题就别来找我们哭…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-17/10750668.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="中新网12月17日电 综合外媒16日报道，美国加利福尼亚州警方在一起追捕行动中，追回了价值逾2亿美元(约人民币13.4亿元)的被盗英伟达芯片。" data-title="涉案逾2亿美元：美国警方追回被盗英伟达芯片，逮捕两名非法入境印度公民" data-date="12-17 21:23" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-17 21:23</span>
          <span class="news-item-title">涉案逾2亿美元：美国警方追回被盗英伟达芯片，逮捕两名非法入境印度公民</span>
          <span class="news-value-point">💡 中新网12月17日电 综合外媒16日报道，美国加利福尼亚州警方在一起追捕行动中，追回了价值逾2亿美元(约人民币13.4亿元)的被盗英伟达芯片</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/cpus/leaked-intel-nova-lake-die-shot-shows-off-massive-144-mb-game-boosting-l3-cache-bfc-cache-and-tiled-cpu-layout-to-challenge-amds-stacked-x3d-tech" target="_blank" rel="noopener" data-cat="keji" data-summary="一张新泄露的英特尔Nova Lake台式机CPU渲染图似乎证实了关于144 MB“BFC”缓存的传闻。这次重大的CPU升级应有助于英特尔夺回AMD通过其X3D缓存获得的内存延迟优势，为游戏性能提供助力。" data-title="Leaked Intel Nova Lake ‘die shot’ shows off massive 144 MB game" data-date="12-17 21:14" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-17 21:14</span>
          <span class="news-item-title">泄露的英特尔Nova Lake“裸片”展示了巨大的144 MB游戏</span>
          <span class="news-item-title-en">Leaked Intel Nova Lake ‘die shot’ shows off massive 144 MB game</span>
          <span class="news-value-point">💡 一张新泄露的英特尔Nova Lake台式机CPU渲染图似乎证实了关于144 MB“BFC”缓存的传闻</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/semiconductors/samsung-expands-taylor-texas-site-to-five-fabs-in-up-to-usd133-billion-plan-adds-2nm-and-below-logic-hbm-base-dies-and-packaging-support" target="_blank" rel="noopener" data-cat="keji" data-summary="三星计划在德克萨斯州泰勒市再建三座晶圆厂，这将使其在该州的投资额增至高达1330亿美元。" data-title="Samsung expands Taylor, Texas site to five fabs in up to $133 billion plan" data-date="12-17 21:05" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-17 21:05</span>
          <span class="news-item-title">三星斥资高达1330亿美元，将德州泰勒工厂扩建至五座晶圆厂</span>
          <span class="news-item-title-en">Samsung expands Taylor, Texas site to five fabs in up to $133 billion plan</span>
          <span class="news-value-point">💡 三星计划在德克萨斯州泰勒市再建三座晶圆厂，这将使其在该州的投资额增至高达1330亿美元</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/semiconductors/chinese-state-media-claims-trump-is-open-to-expanding-chip-exports-no-u-s-confirmation-or-policy-changes-yet" target="_blank" rel="noopener" data-cat="keji" data-summary="据中国媒体报道，华盛顿和北京已同意在半导体领域“合作”，但具体细节仍不清楚。" data-title="Chinese state media claims Trump is open to expanding chip exports" data-date="12-17 20:40" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-17 20:40</span>
          <span class="news-item-title">中国官媒称特朗普愿意扩大芯片出口</span>
          <span class="news-item-title-en">Chinese state media claims Trump is open to expanding chip exports</span>
          <span class="news-value-point">💡 据中国媒体报道，华盛顿和北京已同意在半导体领域“合作”，但具体细节仍不清楚</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/policy/us-govt-was-warned-of-systemic-industrial-scale-smuggling-of-ai-chips-in-taiwan-sensitive-memo-contradicts-commerce-sec-lutnicks-claims-of-toughest-export-enforcement-record" target="_blank" rel="noopener" data-cat="keji" data-summary="消息人士称，多名商务部官员对该部领导层的不作为感到沮丧。" data-title="US gov’t was warned of ‘systemic, industrial-scale’ smuggling of AI chips in Taiwan" data-date="12-17 20:10" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-17 20:10</span>
          <span class="news-item-title">美国政府曾被警告称，台湾存在“系统性、工业规模”的AI芯片走私行为</span>
          <span class="news-item-title-en">US gov’t was warned of ‘systemic, industrial-scale’ smuggling of AI chips in Taiwan</span>
          <span class="news-value-point">💡 消息人士称，多名商务部官员对该部领导层的不作为感到沮丧</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/desktops/gaming-pcs/modder-gives-a-2003-alienware-predator-1-custom-loop-cooling-and-a-ryzen-5800x3d-update-and-alienware-itself-approves" target="_blank" rel="noopener" data-cat="keji" data-summary="Alienware Predator 凭借其梦寐以求的组件焕发新生。" data-title="PC modder gives father&#39;s old 2003 Alienware Predator a custom watercooling loop and Ryzen 5800X3D update" data-date="12-17 19:50" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-17 19:50</span>
          <span class="news-item-title">PC 玩家为父亲的 2003 款老式 Alienware Predator 电脑定制了水冷循环系统，并升级了 Ryzen 5800X3D 处理器</span>
          <span class="news-item-title-en">PC modder gives father's old 2003 Alienware Predator a custom watercooling loop and Ryzen 5800X3D update</span>
          <span class="news-value-point">💡 Alienware Predator 凭借其梦寐以求的组件焕发新生</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/17/business/economy/chips-china-russia-nvidia.html" target="_blank" rel="noopener" data-cat="keji" data-summary="美国长期以来一直限制对竞争对手的出口。但芯片仍不断落入中国和俄罗斯之手，且几乎没有受到任何处罚。" data-title="Chip Makers Have Dodged Accountability for Years. Will Nvidia Be Different?" data-date="12-17 18:03" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-17 18:03</span>
          <span class="news-item-title">多年来，芯片制造商一直在逃避责任。英伟达会与众不同吗？</span>
          <span class="news-item-title-en">Chip Makers Have Dodged Accountability for Years. Will Nvidia Be Different?</span>
          <span class="news-value-point">💡 美国长期以来一直限制对竞争对手的出口</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-17/10750369.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="中新网北京12月17日电 (记者 张素)中国外交部发言人郭嘉昆17日主持例行记者会。会上，有记者就中美元首在美国迈阿密商定推进芯片合作细节提问。" data-title="外交部：中方在美国输华芯片问题上的立场是一贯、明确的" data-date="12-17 15:47" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-17 15:47</span>
          <span class="news-item-title">外交部：中方在美国输华芯片问题上的立场是一贯、明确的</span>
          <span class="news-value-point">💡 中新网北京12月17日电 (记者 张素)中国外交部发言人郭嘉昆17日主持例行记者会</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/043/490.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 17 日消息，Anthropic 今天宣布推出“使用 Claude 登录”（Signing in with Claude）功能，让用户直接使用 Claude 账号注册或登录第三方网站、应用或插件，首批支持 22 款插件。IT之家了解到，这项功能类似“使用 Google 登录”或“使用 Apple 登录”等产品，可以减少重复注册账号、设置密码等操作。该功能目前处于测试阶段，适用于 Free、Pro、Max、Ultra 和 Team 套餐，且仅用于创建账户和登录。开发者可以在 Claude 控制台中创建应用，并按照文档的操作指南，为插件、网站或应用添加 Claude 登录选项。" data-title="对标谷歌、苹果，Anthropic 推出 Claude 一键登录功能" data-date="12-17 15:16" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-17 15:16</span>
          <span class="news-item-title">对标谷歌、苹果，Anthropic 推出 Claude 一键登录功能</span>
          <span class="news-value-point">💡 IT之家 12 月 17 日消息，Anthropic 今天宣布推出“使用 Claude 登录”（Signing in with Claude）功…</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13624807/nick-cushing-to-arsenal-women-who-is-the-former-man-city-women-head-coach-and-why-do-the-gunners-want-him" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在英格兰女子足球界，很难找到比尼克·库欣（Nick Cushing）更受尊敬的教练。现在，他即将以阿森纳新任主教练的身份重返英超女足联赛（WSL）——枪手终于迎来了他们苦苦追寻了两年的目标人选。" data-title="Who is Nick Cushing and why do Arsenal want him?" data-date="12-17 21:15" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-17 21:15</span>
          <span class="news-item-title">尼克·库欣是谁？阿森纳为什么想要他？</span>
          <span class="news-item-title-en">Who is Nick Cushing and why do Arsenal want him?</span>
          <span class="news-value-point">💡 在英格兰女子足球界，很难找到比尼克·库欣（Nick Cushing）更受尊敬的教练</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13623727/sydie-peck-interview-it-still-hurts-sheffield-united-midfielder-determined-to-make-up-for-play-off-final-defeat" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="就个人而言，这无疑是Sydie Peck迄今为止职业生涯的巅峰之夜。" data-title="&#39;It still hurts&#39; - Peck determined to lead Sheff Utd to PL after Wembley heartache" data-date="12-17 20:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-17 20:00</span>
          <span class="news-item-title">“还是会痛”——温布利之痛后，佩克决心带领谢菲联升入英超</span>
          <span class="news-item-title-en">'It still hurts' - Peck determined to lead Sheff Utd to PL after Wembley heartache</span>
          <span class="news-value-point">💡 就个人而言，这无疑是Sydie Peck迄今为止职业生涯的巅峰之夜</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13624379/rio-ngumoha-and-luca-williams-barnett-to-showcase-talent-of-englands-next-generation-when-liverpool-host-spurs" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="周六，利物浦的里奥·恩古莫哈和托特纳姆热刺的卢卡·威廉姆斯-巴内特将上演对决，届时英格兰两位最令人瞩目的年轻天才将登场亮相，比赛将在天空体育频道直播。" data-title="Believe the hype: Ngumoha and Williams-Barnett shining ahead of Anfield clash" data-date="12-17 20:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-17 20:00</span>
          <span class="news-item-title">相信炒作：恩古莫哈和威廉姆斯-巴尼特在安菲尔德大战前大放异彩</span>
          <span class="news-item-title-en">Believe the hype: Ngumoha and Williams-Barnett shining ahead of Anfield clash</span>
          <span class="news-value-point">💡 周六，利物浦的里奥·恩古莫哈和托特纳姆热刺的卢卡·威廉姆斯-巴内特将上演对决，届时英格兰两位最令人瞩目的年轻天才将登场亮相，比赛将在天空体育频道…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025492/man-utd-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Man Utd latest: Bruno can stay but the rest can go, says Scholes" data-title="Man Utd latest: Bruno can stay but the rest can go, says Scholes" data-date="12-17 19:35" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-17 19:35</span>
          <span class="news-item-title">曼联最新消息：斯科尔斯表示，布鲁诺可以留下，但其他人都可以走人。</span>
          <span class="news-item-title-en">Man Utd latest: Bruno can stay but the rest can go, says Scholes</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13623798/nahki-wells-exclusive-lutons-36-year-old-striker-is-in-hot-form-and-just-one-away-from-200-goals-in-english-football" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="按照传统的足球标准，纳基·威尔斯应该开始结束他的职业生涯了。" data-title="Wells: I hit rock bottom last season - now I&#39;m as good as ever" data-date="12-17 18:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-17 18:00</span>
          <span class="news-item-title">威尔斯：我上赛季跌入谷底——现在我状态和以前一样好</span>
          <span class="news-item-title-en">Wells: I hit rock bottom last season - now I'm as good as ever</span>
          <span class="news-value-point">💡 按照传统的足球标准，纳基·威尔斯应该开始结束他的职业生涯了</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/12476234/transfer-centre-live-football-transfer-news-updates-and-rumours" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Transfer Centre LIVE! Barcelona&#39;s Balde discusses future amid Man Utd links" data-title="Transfer Centre LIVE! Barcelona&#39;s Balde discusses future amid Man Utd links" data-date="12-17 15:40" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-17 15:40</span>
          <span class="news-item-title">转会中心直播！巴塞罗那的巴尔德在与曼联传出绯闻之际谈论自己的未来</span>
          <span class="news-item-title-en">Transfer Centre LIVE! Barcelona's Balde discusses future amid Man Utd links</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13624655/trey-nyoni-could-be-liverpools-no-6-for-next-decade-after-outstanding-performance-vs-bournemouth-says-jamie-redknapp" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="杰米·雷德克纳普认为，特雷·尼奥尼已经在利物浦的中场变得“几乎不可或缺”，并预测这位少年将在未来十年成为俱乐部的6号球员。" data-title="Redknapp: Nyoni could be Liverpool&#39;s No 6 for next decade" data-date="12-17 07:11" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-17 07:11</span>
          <span class="news-item-title">雷德克纳普：尼奥尼可能是利物浦未来十年的6号球员</span>
          <span class="news-item-title-en">Redknapp: Nyoni could be Liverpool's No 6 for next decade</span>
          <span class="news-value-point">💡 杰米·雷德克纳普认为，特雷·尼奥尼已经在利物浦的中场变得“几乎不可或缺”，并预测这位少年将在未来十年成为俱乐部的6号球员</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13624651/xxxx-paper-talk" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="周四报纸的热门报道和转移谣言..." data-title="Papers: Man Utd make Dortmund defender prime January target" data-date="12-17 07:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-17 07:00</span>
          <span class="news-item-title">媒体报道：曼联将多特蒙德后卫视为1月引援首选目标</span>
          <span class="news-item-title-en">Papers: Man Utd make Dortmund defender prime January target</span>
          <span class="news-value-point">💡 周四报纸的热门报道和转移谣言...</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13624651/xxxx-paper-talk" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="周四报纸的热门报道和转移谣言..." data-title="Papers: Man Utd make Dortmund defender prime January target" data-date="12-17 07:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-17 07:00</span>
          <span class="news-item-title">媒体报道：曼联将多特蒙德后卫视为1月引援首选目标</span>
          <span class="news-item-title-en">Papers: Man Utd make Dortmund defender prime January target</span>
          <span class="news-value-point">💡 周四报纸的热门报道和转移谣言...</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025501/liverpool-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Liverpool latest: Munoz can make difference up top, says Iraola" data-title="Liverpool latest: Munoz can make difference up top, says Iraola" data-date="12-17 06:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-17 06:00</span>
          <span class="news-item-title">利物浦最新消息：伊拉奥拉表示，穆尼奥斯可以在前锋线上发挥作用</span>
          <span class="news-item-title-en">Liverpool latest: Munoz can make difference up top, says Iraola</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/manchester-city-women-vs-austria-wien-women/report/578280" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="尽管在乔伊球场以 3-0 战胜奥地利维也纳，曼城仍跌入女子欧冠附加赛，争夺八强席位。" data-title="Man City drop into WCL play-offs despite Austria Wien victory" data-date="12-17 06:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-17 06:00</span>
          <span class="news-item-title">曼城尽管战胜奥地利维也纳，仍跌入欧冠附加赛</span>
          <span class="news-item-title-en">Man City drop into WCL play-offs despite Austria Wien victory</span>
          <span class="news-value-point">💡 尽管在乔伊球场以 3-0 战胜奥地利维也纳，曼城仍跌入女子欧冠附加赛，争夺八强席位</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/oud-heverlee-leuven-ladies-vs-chelsea-women/report/578281" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="切尔西在客场以 4-0 大胜 OH 鲁汶，锁定女子欧冠四分之一决赛席位，并在联赛阶段排名中位列第三。" data-title="Chelsea emphatically secure WCL quarters spot with big win in Belgium" data-date="12-17 06:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-17 06:00</span>
          <span class="news-item-title">切尔西在比利时大胜，稳稳锁定女足欧冠四强席位</span>
          <span class="news-item-title-en">Chelsea emphatically secure WCL quarters spot with big win in Belgium</span>
          <span class="news-value-point">💡 切尔西在客场以 4-0 大胜 OH 鲁汶，锁定女子欧冠四分之一决赛席位，并在联赛阶段排名中位列第三</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/liverpool-vs-bournemouth/report/579050" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在卡拉宝杯四分之一决赛中，利物浦的年轻球员在安菲尔德以 4-2 的精彩比分战胜伯恩茅斯，维克托·穆尼奥斯梅开二度。" data-title="Munoz scores twice to help Liverpool into Carabao Cup semi" data-date="12-17 05:57" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-17 05:57</span>
          <span class="news-item-title">穆尼奥斯梅开二度，帮助利物浦晋级卡拉宝杯半决赛</span>
          <span class="news-item-title-en">Munoz scores twice to help Liverpool into Carabao Cup semi</span>
          <span class="news-value-point">💡 在卡拉宝杯四分之一决赛中，利物浦的年轻球员在安菲尔德以 4-2 的精彩比分战胜伯恩茅斯，维克托·穆尼奥斯梅开二度</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13279298/crystal-palace-transfers-latest-news-rumours-and-gossip-live-updates-goals-and-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Palace latest: Have Eagles gained edge over Sunderland in battle of strugglers?" data-title="Palace latest: Have Eagles gained edge over Sunderland in battle of strugglers?" data-date="12-17 05:40" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-17 05:40</span>
          <span class="news-item-title">水晶宫最新消息：在保级球队的对决中，老鹰队是否在桑德兰队面前占据了上风？</span>
          <span class="news-item-title-en">Palace latest: Have Eagles gained edge over Sunderland in battle of strugglers?</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/crystal-palace-vs-sunderland/report/579048" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="水晶宫凭借昆滕·廷伯的精彩进球以 1-0 战胜桑德兰，首次挺进卡拉宝杯半决赛，这是他们自 9 月以来首次取得连胜。" data-title="Timber stunner sends Palace past Sunderland into Carabao Cup semis" data-date="12-17 05:36" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-17 05:36</span>
          <span class="news-item-title">蒂姆伯的绝杀进球助水晶宫淘汰桑德兰，晋级卡拉宝杯半决赛</span>
          <span class="news-item-title-en">Timber stunner sends Palace past Sunderland into Carabao Cup semis</span>
          <span class="news-value-point">💡 水晶宫凭借昆滕·廷伯的精彩进球以 1-0 战胜桑德兰，首次挺进卡拉宝杯半决赛，这是他们自 9 月以来首次取得连胜</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-17/10750715.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新社杭州12月17日电 (钱晨菲)杭州出入境边防检查站(以下简称“杭州边检”)17日发布消息称，截至当天18时许，杭州口岸今年出入境人员数量突破500万人次。" data-title="今年入境杭州外国人超49万人次  创历史新高" data-date="12-17 22:03" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-17 22:03</span>
          <span class="news-item-title">今年入境杭州外国人超49万人次  创历史新高</span>
          <span class="news-value-point">💡 中新社杭州12月17日电 (钱晨菲)杭州出入境边防检查站(以下简称“杭州边检”)17日发布消息称，截至当天18时许，杭州口岸今年出入境人员数量突…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-17/10750718.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网杭州12月17日电(林波)12月17日，杭州市文化广电旅游局在杭州河坊街举办欢迎仪式，迎接2026年第200万名入境过夜游客。" data-title="杭州2026年入境过夜游客突破200万人次" data-date="12-17 22:02" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-17 22:02</span>
          <span class="news-item-title">杭州2026年入境过夜游客突破200万人次</span>
          <span class="news-value-point">💡 中新网杭州12月17日电(林波)12月17日，杭州市文化广电旅游局在杭州河坊街举办欢迎仪式，迎接2026年第200万名入境过夜游客</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-17/10750717.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网南京12月17日电 (记者 徐珊珊)17日，江苏省人民政府在南京召开新闻发布会，介绍近日出版的《淮河历史图谱》。这部作品以淮河全线为编纂线索，选编自历代文献的淮河河道图、沿河风物图、治淮工程图，系统反映淮河全域历史风貌。" data-title="《淮河历史图谱》出版 收录已知最早淮河全程地图" data-date="12-17 22:01" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-17 22:01</span>
          <span class="news-item-title">《淮河历史图谱》出版 收录已知最早淮河全程地图</span>
          <span class="news-value-point">💡 中新网南京12月17日电 (记者 徐珊珊)17日，江苏省人民政府在南京召开新闻发布会，介绍近日出版的《淮河历史图谱》</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/entertainment/1056276/gta-6-photography-photo-mode" target="_blank" rel="noopener" data-cat="zonghe" data-summary="《侠盗猎车手6》就像一块被埋藏的巨石，从当今时代的沙砾中露出一角，玩家们不断从中发掘出新的东西。一句流行的话是“每个人都在玩不同的游戏”——热衷于观鸟的人、喜欢《十一罗汉》的人、" data-title="GTA VI has made me obsessed with virtual photography" data-date="12-17 22:00" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-17 22:00</span>
          <span class="news-item-title">《GTA VI》让我迷上了虚拟摄影</span>
          <span class="news-item-title-en">GTA VI has made me obsessed with virtual photography</span>
          <span class="news-value-point">💡 《侠盗猎车手6》就像一块被埋藏的巨石，从当今时代的沙砾中露出一角，玩家们不断从中发掘出新的东西</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/043/746.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 17 日消息，一加小魔盒今日正式开售。这款 140W 三口超级闪充氮化镓充电器主打“双路 140W MAX 快速补能、三口盲插超级闪充、智能动态功率调峰”，定价 349 元、限时优惠价 329 元。 京东 一加小魔盒 双路 140W MAX | 三口盲插超级闪充 329 元 直达链接 一加小魔盒采用 2 个 USB-C 接口 + 1 个 USB-A 接口的组合设计，C1、C2、A1 任意单口均支持最高 120W SUPERVOOC 超级闪充，适配目前官网在售的一加、OPPO 和 realme 手机。多口输出方面，该充电器配备双口独立功率通道，支持 80W Max + 60W Max 功率分配；在双 SUPERVOOC 超级闪充模式下，还可实现 80W Max + 67W" data-title="一加小魔盒发布：双路 140W MAX、三口盲插超级闪充，首发 329 元" data-date="12-17 21:57" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-17 21:57</span>
          <span class="news-item-title">一加小魔盒发布：双路 140W MAX、三口盲插超级闪充，首发 329 元</span>
          <span class="news-value-point">💡 IT之家 12 月 17 日消息，一加小魔盒今日正式开售</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/16/upshot/democrats-midterm-wave-trump.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="从某种意义上说，这是有史以来最大的一次浪潮，它打破了这样一个假设，即由于国家的分裂，势均力敌的选举是不可避免的。" data-title="The Democrats’ Midterm Wave Was Even Bigger Than It Appeared" data-date="12-17 21:56" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-17 21:56</span>
          <span class="news-item-title">民主党的中期选举大胜比表面上看起来还要大</span>
          <span class="news-item-title-en">The Democrats’ Midterm Wave Was Even Bigger Than It Appeared</span>
          <span class="news-value-point">💡 从某种意义上说，这是有史以来最大的一次浪潮，它打破了这样一个假设，即由于国家的分裂，势均力敌的选举是不可避免的</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/043/745.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 17 日消息，华硕现已发布 Radeon RX 9060 XT LP 显卡坞。该产品已在欧洲部分市场开售，定价 1,199 欧元（IT之家注：现汇率约合 8,611 元人民币）。据介绍，这款显卡坞内置 Radeon RX 9060 XT LP GPU，功耗被限制在 75W。默认游戏频率为 1010MHz，加速频率为 1600MHz。同时，该产品内置 2048 个流处理器，配备 16GB GDDR6 显存，显存速率为 20Gbps，位宽 128 位，用户可通过 GPU Tweak III 软件对 GPU 超频。此外，该产品尺寸为 144 × 117 × 39 毫米，兼容 40Gbps USB4、雷电 3。该机拥有独立的 USB-C 供电接口，以及 HDMI 2.1b 和 D" data-title="华硕发布 Radeon RX 9060 XT LP 显卡坞：1199 欧元，75W 功耗" data-date="12-17 21:53" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-17 21:53</span>
          <span class="news-item-title">华硕发布 Radeon RX 9060 XT LP 显卡坞：1199 欧元，75W 功耗</span>
          <span class="news-value-point">💡 IT之家 12 月 17 日消息，华硕现已发布 Radeon RX 9060 XT LP 显卡坞</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/043/744.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 17 日消息，根据国际数据公司（IDC）12 月 16 日发布的《全球可穿戴设备市场季度跟踪报告》，2026 年前三季度全球腕戴设备市场出货量为 1.5 亿台，同比下滑 1.3%。腕戴设备市场包含智能手表和手环产品。其中，全球智能手表市场出货量 1.2 亿台，同比下滑 1.1%。手环市场出货量 3,297 万台，同比下滑 2.1%。报告提到，2026 年前三季度，全球腕戴设备市场区域表现分化明显。中国市场维持持平，拉美和日本市场小幅增长，其他地区均有不同程度同比下滑。中国市场受益于本土品牌新品迭代及多价位段布局；日本和拉美市场则受到新品换机需求释放、渠道促销及部分市场消费需求回暖的带动。相比之下，其他区域受到消费需求疲软、购买力不足及价格敏感度较高等因素影响，增长承压。整" data-title="IDC 报告：2026 全球腕戴市场前三季度出货 1.5 亿台同比下滑 1.3%，华为小米苹果前三" data-date="12-17 21:53" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-17 21:53</span>
          <span class="news-item-title">IDC 报告：2026 全球腕戴市场前三季度出货 1.5 亿台同比下滑 1.3%，华为小米苹果前三</span>
          <span class="news-value-point">💡 IT之家 12 月 17 日消息，根据国际数据公司（IDC）12 月 16 日发布的《全球可穿戴设备市场季度跟踪报告》，2026 年前三季度全球…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/watch/video/13624902/denzel-bentley-warns-aaron-mckenna-ill-come-to-ireland-and-cause-an-upset" target="_blank" rel="noopener" data-cat="zonghe" data-summary="丹泽尔·本特利声称，他愿意前往爱尔兰挑战阿伦·麦肯纳的IBF中量级冠军头衔。" data-title="Bentley warns McKenna: I&#39;ll come to Ireland and cause an upset!" data-date="12-17 21:51" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-17 21:51</span>
          <span class="news-item-title">本特利警告麦肯纳：我会去爱尔兰搅局！</span>
          <span class="news-item-title-en">Bentley warns McKenna: I'll come to Ireland and cause an upset!</span>
          <span class="news-value-point">💡 丹泽尔·本特利声称，他愿意前往爱尔兰挑战阿伦·麦肯纳的IBF中量级冠军头衔</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-17/10750685.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网广州12月17日电 (记者 王坚)据广东省水利厅17日消息，当前，全省各地正抢抓冬春黄金窗口期，积极开展今冬明春水塘河道清淤，陆续开现场会、上作业面，把清淤任务压到一线。" data-title="广东抢抓冬春窗口期 多地加速水塘河道清淤" data-date="12-17 21:46" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-17 21:46</span>
          <span class="news-item-title">广东抢抓冬春窗口期 多地加速水塘河道清淤</span>
          <span class="news-value-point">💡 中新网广州12月17日电 (记者 王坚)据广东省水利厅17日消息，当前，全省各地正抢抓冬春黄金窗口期，积极开展今冬明春水塘河道清淤，陆续开现场会…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/043/742.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 17 日消息，长期以来，谷歌允许用户在不登录账号的情况下使用搜索服务。然而该公司最近实施了一项调整，要求用户查看第 3 页以后搜索结果时需要登录账号。据科技媒体 Android Authority 今天报道，谷歌发言人确认了这一变化：“我们会定期采取措施，保护旗下服务免受垃圾信息和滥用行为的侵害。”IT之家从原报道获悉，谷歌表示，此次调整旨在打击大规模自动化数据抓取行为。普通用户仍可在不登录账号的情况下使用谷歌搜索，因为绝大多数人都能在第 1 页找到自己想要的搜索结果。相关阅读：《谷歌搜索也搞起登录墙了？不登录只能看搜索结果前 3 页》" data-title="打击爬虫：谷歌确认查看第 4 页及以后的搜索结果需登录账号" data-date="12-17 21:41" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-17 21:41</span>
          <span class="news-item-title">打击爬虫：谷歌确认查看第 4 页及以后的搜索结果需登录账号</span>
          <span class="news-value-point">💡 IT之家 12 月 17 日消息，长期以来，谷歌允许用户在不登录账号的情况下使用搜索服务</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/golf/news/12040/13624369/pnc-championship-field-format-prize-purse-as-brooks-koepka-headlines-field-while-tiger-woods-opts-to-skip-team-event" target="_blank" rel="noopener" data-cat="zonghe" data-summary="内莉·科达和布鲁克斯·科普卡将成为今年PNC锦标赛的明星球员，但泰格·伍兹将不会参赛。以下是您需要了解的有关这项年度家庭团体赛事的所有信息……" data-title="Koepka, Korda headline PNC Championship, as Woods skips team event" data-date="12-17 21:28" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-17 21:28</span>
          <span class="news-item-title">科尔卡、科达领衔 PNC 锦标赛，伍兹缺席团体赛</span>
          <span class="news-item-title-en">Koepka, Korda headline PNC Championship, as Woods skips team event</span>
          <span class="news-value-point">💡 内莉·科达和布鲁克斯·科普卡将成为今年PNC锦标赛的明星球员，但泰格·伍兹将不会参赛</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/043/739.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 17 日消息，博主 @数码闲聊站 刚刚发文，爆料了小米 18 标准版手机首周（12 月 10 日-12 月 13 日）激活销量 —— 8.5 万台。京东小米 18 标准版第六代骁龙 8 至尊版国补价 4999 元起直达链接据IT之家此前报道，小米 2026 年度收官之作 —— Xiaomi 18 标准版手机已于 12 月 10 日正式发布。该机搭载第六代骁龙 8 至尊版处理器、徕卡“双 2 亿”影像系统，定价 5,499 元起、国补到手价 4,999 元起。12GB+256GB：定价 5,499 元、国补到手价 4,999 元12GB+512GB：定价 5,999 元、首销优惠价 5,799 元、首销优惠 + 国补价 5,299 元16GB+512GB：定价 6,499" data-title="消息称小米 18 标准版手机首周激活销量约 8.5 万台" data-date="12-17 21:20" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-17 21:20</span>
          <span class="news-item-title">消息称小米 18 标准版手机首周激活销量约 8.5 万台</span>
          <span class="news-value-point">💡 IT之家 12 月 17 日消息，博主 @数码闲聊站 刚刚发文，爆料了小米 18 标准版手机首周（12 月 10 日-12 月 13 日）激活销…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/video-games/nintendo/retro-enthusiast-vibe-codes-prototype-3d-engine-for-nes-with-gpt-6-3-astra-bx3d-brings-mario64-style-action-to-the-43-year-old-8-bit-console" target="_blank" rel="noopener" data-cat="zonghe" data-summary="一款为20世纪80年代的初代任天堂游戏机开发的氛围风格原型3D引擎似乎为这款老旧平台带来了次世代的图形效果。" data-title="Retro enthusiast vibe codes prototype 3D engine for NES with GPT" data-date="12-17 21:08" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-17 21:08</span>
          <span class="news-item-title">复古爱好者使用 GPT 为 NES 编写 3D 引擎原型代码</span>
          <span class="news-item-title-en">Retro enthusiast vibe codes prototype 3D engine for NES with GPT</span>
          <span class="news-value-point">💡 一款为20世纪80年代的初代任天堂游戏机开发的氛围风格原型3D引擎似乎为这款老旧平台带来了次世代的图形效果</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/tech/1057665/govee-hack-fix-15-million-accounts-remote-control-shenzhen-intellirocks" target="_blank" rel="noopener" data-cat="zonghe" data-summary="在这个季节，您可能会羡慕邻居的房子，那里灯火通明，洋溢着节日气氛。也许是时候添置一串智能LED灯了？但在您购买之前，您可能想了解一下该领域的领先品牌之一Govee是如何应对大规模……的。" data-title="Your Govee smart Christmas lights could have given a hacker your home address" data-date="12-17 21:00" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-17 21:00</span>
          <span class="news-item-title">您的Govee智能圣诞灯可能已将您的家庭住址泄露给黑客</span>
          <span class="news-item-title-en">Your Govee smart Christmas lights could have given a hacker your home address</span>
          <span class="news-value-point">💡 在这个季节，您可能会羡慕邻居的房子，那里灯火通明，洋溢着节日气氛</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-17 22:31（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
