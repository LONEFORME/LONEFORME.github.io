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
      <span>2026-12-18 01:58 抓取更新</span>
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
        <span class="channel-count">14</span>
      </button>
      <button class="channel-btn" onclick="filterNewsChannel('keji', this)">
        <span>🤖 AI模型 & 芯片算力</span>
        <span class="channel-count">15</span>
      </button>
      <button class="channel-btn" onclick="filterNewsChannel('zuqiu', this)">
        <span>⚽ 英超与足球风云</span>
        <span class="channel-count">10</span>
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
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">天空体育×14 · 中国新闻网×10</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.nytimes.com/2026/12/17/world/europe/burnham-uk-abolish-house-of-lords.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="首相安迪·伯纳姆（Andy Burnham）公布了一项提案，提议废除这个存在了几个世纪之久的非选举产生的议院，作为该国10年计划的一部分。" data-title="UK Leader Burnham Vows to Abolish House of Lords and Replace With Elected Senate" data-date="12-18 01:53" data-source="纽约时报">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
        <span class="hero-featured-date">🕒 12-18 01:53</span>
      </div>
      <h2 class="hero-featured-title">英国工党领袖伯纳姆誓言废除上议院，并以民选参议院取而代之</h2>
      <div class="hero-featured-title-en">UK Leader Burnham Vows to Abolish House of Lords and Replace With Elected Senate</div>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://techcrunch.com/2026/12/17/nvidias-board-told-to-testify-publicly-about-chip-smuggling-next-year/" target="_blank" rel="noopener" data-cat="keji" data-summary="Exasperated lawmakers want more answers about Nvidia&#39;s role in alleged AI chip smuggling to China." data-title="Nvidia’s board told to testify publicly about chip smuggling next year" data-date="12-18 01:42" data-source="TechCrunch">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
      </div>
      <p class="hero-sub-title">Nvidia’s board told to testify publicly about chip smuggling next year</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/football/news/12040/13624811/bruno-fernandes-sums-up-man-utds-shooting-problem-as-ben-whites-overlaps-unlock-arsenals-attack-the-radar" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Fernandes sums up Man Utd&#39;s shot problem as White unlocks Arsenal" data-title="Fernandes sums up Man Utd&#39;s shot problem as White unlocks Arsenal" data-date="12-18 01:25" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">Fernandes sums up Man Utd's shot problem as White unlocks Arsenal</p>
    </a>
    <a class="hero-sub-card" href="https://www.ithome.com/1/043/787.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 18 日消息，清华大学昨晚对外发布讣告，中国工程院院士、我国著名的光学工程专家、教育家，我国光学仪器、光学信息处理和二元光学领域的主要奠基人之一，清华大学精密仪器系教授金国藩同志，因病医治无效，于 2026 年 12 月 17 日 19 时 10 分在北京逝世，享年 97 岁。讣告提到，金国藩院士于 1929 年 1 月 7 日出生于辽宁沈阳，籍贯浙江绍兴。1946 年至 1950 年就读于北京大学工学院机械系，获学士学位，毕业后留校任教。1952 年进入清华大学工作，历任机械制造系助教、讲师、副教授，1983 年晋升教授，1994 年当选中国工程院院士。1965 年起，历任清华大学光学仪器教研组主任、精密仪器与机械学系主任、机械工程学院院长，并曾担任国家自然科学基金委员" data-title="我国光学信息处理和二元光学领域的主要奠基人之一金国藩去世，享年 97 岁" data-date="12-18 01:37" data-source="IT之家">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-cn">🇨🇳 IT之家</span>
      </div>
      <p class="hero-sub-title">我国光学信息处理和二元光学领域的主要奠基人之一金国藩去世，享年 97 岁</p>
    </a>
  </div>
</div>
<div class="news-grid">
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🏛️</span>
      <span class="news-category-title">时政要闻 & 国际动态</span>
      <span class="news-category-count">14 条</span>
    </div>
        <a class="news-item" href="https://www.nytimes.com/2026/12/17/world/europe/burnham-uk-abolish-house-of-lords.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="首相安迪·伯纳姆（Andy Burnham）公布了一项提案，提议废除这个存在了几个世纪之久的非选举产生的议院，作为该国10年计划的一部分。" data-title="UK Leader Burnham Vows to Abolish House of Lords and Replace With Elected Senate" data-date="12-18 01:53" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-18 01:53</span>
          <span class="news-item-title">英国工党领袖伯纳姆誓言废除上议院，并以民选参议院取而代之</span>
          <span class="news-item-title-en">UK Leader Burnham Vows to Abolish House of Lords and Replace With Elected Senate</span>
          <span class="news-value-point">💡 首相安迪·伯纳姆（Andy Burnham）公布了一项提案，提议废除这个存在了几个世纪之久的非选举产生的议院，作为该国10年计划的一部分</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/17/world/europe/what-is-house-lords-uk-burnham.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="Prime Minister Andy Burnham’s plan to abolish the Lords and replace it with an elected British senate would represent a profound shift, likely to face robust opposition." data-title="What Is the UK’s House of Lords and Why Does Burnham Want to Abolish It?" data-date="12-18 01:09" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-18 01:09</span>
          <span class="news-item-title">What Is the UK’s House of Lords and Why Does Burnham Want to Abolish It?</span>
          <span class="news-value-point">💡 Prime Minister Andy Burnham’s plan to abolish the Lords and replace it w…</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cw4gnn562v56o/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="shizheng" data-summary="奥克兰市长韦恩·布朗（Wayne Brown）事发时向提问记者连番爆粗，并发出死亡威胁。" data-title="因涉华提问威胁杀掉记者 新西兰市长将接受冲突解决培训" data-date="12-17 23:53" data-source="BBC">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-17 23:53</span>
          <span class="news-item-title">因涉华提问威胁杀掉记者 新西兰市长将接受冲突解决培训</span>
          <span class="news-value-point">💡 奥克兰市长韦恩·布朗（Wayne Brown）事发时向提问记者连番爆粗，并发出死亡威胁</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/podcast/1057751/signal-meredith-whittaker-privacy-ai-cybersecurity-post-quantum-encryption" target="_blank" rel="noopener" data-cat="shizheng" data-summary="Today, I’m talking with Meredith Whittaker, president of the Signal Foundation, the nonprofit that oversees the encrypted messaging app Signal. Meredith is also the cofounder and chief advisor of the AI Now Institute, an independent AI research group. And until recently, her extensive work in both AI and secure messaging was relatively distinct. Th" data-title="Signal’s Meredith Whittaker warns AI could end private messaging within two years" data-date="12-17 23:00" data-source="The Verge">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-17 23:00</span>
          <span class="news-item-title">Signal’s Meredith Whittaker warns AI could end private messaging within two years</span>
          <span class="news-value-point">💡 Today, I’m talking with Meredith Whittaker, president of the Signal Foun…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-17/10750723.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月17日电 (记者 李百加)由台盟中央举办的第十三届大江论坛17日在北京开幕。活动以“推动两岸交流 共图民族复兴”为主题，吸引两岸学者、台湾政党及协会代表、台胞代表等300余人与会。" data-title="第十三届大江论坛吁推动两岸交流、共图民族复兴" data-date="12-17 22:45" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-17 22:45</span>
          <span class="news-item-title">第十三届大江论坛吁推动两岸交流、共图民族复兴</span>
          <span class="news-value-point">💡 中新社北京12月17日电 (记者 李百加)由台盟中央举办的第十三届大江论坛17日在北京开幕</span>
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
        <a class="news-item" href="https://www.theverge.com/tech/1058002/tiktok-eu-dsa-fine-addictive-design-features" target="_blank" rel="noopener" data-cat="shizheng" data-summary="根据欧盟的在线保护法，TikTok因“忽视其上瘾性设计对用户的有害影响”而被处以19.1亿欧元（约合16亿美元）的罚款。欧盟委员会表示，其发现TikTok的功能，例如……" data-title="TikTok hit with record $1.6 billion EU fine over ‘addictive’ design" data-date="12-17 21:07" data-source="The Verge">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-17 21:07</span>
          <span class="news-item-title">TikTok因“成瘾性”设计被欧盟处以创纪录的16亿美元罚款</span>
          <span class="news-item-title-en">TikTok hit with record $1.6 billion EU fine over ‘addictive’ design</span>
          <span class="news-value-point">💡 根据欧盟的在线保护法，TikTok因“忽视其上瘾性设计对用户的有害影响”而被处以19.1亿欧元（约合16亿美元）的罚款</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://techcrunch.com/2026/12/17/nvidias-board-told-to-testify-publicly-about-chip-smuggling-next-year/" target="_blank" rel="noopener" data-cat="keji" data-summary="Exasperated lawmakers want more answers about Nvidia&#39;s role in alleged AI chip smuggling to China." data-title="Nvidia’s board told to testify publicly about chip smuggling next year" data-date="12-18 01:42" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-18 01:42</span>
          <span class="news-item-title">Nvidia’s board told to testify publicly about chip smuggling next year</span>
          <span class="news-value-point">💡 Exasperated lawmakers want more answers about Nvidia's role in alleged A…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/17/technology/alice-huang-kang-wei-indictments-nvidia-lutnick.html" target="_blank" rel="noopener" data-cat="keji" data-summary="During a Senate hearing, the commerce department secretary said that the Justice Department would soon indict the woman at the center of a scandal embroiling Nvidia as well as her associate." data-title="Lutnick Says Indictment Coming for Alice Huang Over Nvidia Scandal" data-date="12-18 01:20" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-18 01:20</span>
          <span class="news-item-title">Lutnick Says Indictment Coming for Alice Huang Over Nvidia Scandal</span>
          <span class="news-value-point">💡 During a Senate hearing, the commerce department secretary said that the…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/17/nyregion/amazon-delivery-mamdani-nyc-regulations.html" target="_blank" rel="noopener" data-cat="keji" data-summary="The City Council is expected to approve a bill, backed by Mayor Zohran Mamdani and vigorously opposed by Amazon, that would regulate the company’s delivery practices." data-title="NYC Is Set to Approve Changes Aimed at Regulating Amazon Deliveries" data-date="12-18 00:39" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-18 00:39</span>
          <span class="news-item-title">NYC Is Set to Approve Changes Aimed at Regulating Amazon Deliveries</span>
          <span class="news-value-point">💡 The City Council is expected to approve a bill, backed by Mayor Zohran M…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/manufacturing/broadcom-is-reportedly-adding-a-glass-substrate-pilot-line-to-its-ai-chip-supply-chain-toppan-joint-venture-plans-a-15-000-sheet-a-month-line-in-singapore-for-2027" target="_blank" rel="noopener" data-cat="keji" data-summary="Broadcom and TOPPAN’s AST joint venture reportedly plans a glass substrate pilot line in Singapore, targeting operation in 2027." data-title="Broadcom-TOPPAN venture reportedly plans glass substrate pilot line for 2027" data-date="12-18 00:35" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-18 00:35</span>
          <span class="news-item-title">Broadcom-TOPPAN venture reportedly plans glass substrate pilot line for 2027</span>
          <span class="news-value-point">💡 Broadcom and TOPPAN’s AST joint venture reportedly plans a glass substra…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/manufacturing/former-samsung-employee-sentenced-to-eight-years-in-prison-over-alleged-cxmt-information-leak-suspects-family-states-he-was-tipping-off-south-korean-intelligence-on-leaked-samsung-technologies-from-chinese-memory-maker" target="_blank" rel="noopener" data-cat="keji" data-summary="A former Samsung and CXMT employee was sentenced to eight years in prison yesterday for handing over a CXMT organizational chart and employee names to South Korean intelligence." data-title="Former Samsung employee sentenced to eight years in prison over alleged CXMT information leak" data-date="12-18 00:15" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-18 00:15</span>
          <span class="news-item-title">Former Samsung employee sentenced to eight years in prison over alleged CXMT information leak</span>
          <span class="news-value-point">💡 A former Samsung and CXMT employee was sentenced to eight years in priso…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/17/technology/lutnick-blame-bessent-nvidia-chips.html" target="_blank" rel="noopener" data-cat="keji" data-summary="Commerce Secretary Howard Lutnick said that Treasury Secretary Scott Bessent was “wrong” about his handling of the export control blacklist." data-title="Lutnick Blames Bessent and Everyone But Himself for Nvidia Chips Sold to China" data-date="12-18 00:07" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-18 00:07</span>
          <span class="news-item-title">Lutnick Blames Bessent and Everyone But Himself for Nvidia Chips Sold to China</span>
          <span class="news-value-point">💡 Commerce Secretary Howard Lutnick said that Treasury Secretary Scott Bes…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/laptops/gaming-laptops/lenovo-could-bring-nvidias-rtx-spark-to-its-legion-gaming-lineup-legion-7n-to-make-ces-2027-debut" target="_blank" rel="noopener" data-cat="keji" data-summary="Lenovo could unveil the Legion 7n at its January 6 Tech World event, potentially giving RTX Spark its first dedicated Legion gaming laptop." data-title="Lenovo could bring Nvidia&#39;s RTX Spark to its Legion gaming lineup" data-date="12-17 23:59" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-17 23:59</span>
          <span class="news-item-title">Lenovo could bring Nvidia's RTX Spark to its Legion gaming lineup</span>
          <span class="news-value-point">💡 Lenovo could unveil the Legion 7n at its January 6 Tech World event, pot…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/043/784.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 17 日消息，据《日经亚洲》今日报道，鸿海集团旗下 AI 服务器制造商工业富联子公司鸿佰科技解雇了数名涉嫌参与英伟达 B200 芯片盗窃事件的员工，涉案芯片数量达到近百颗。鸿海表示，鸿佰科技在发现货运数据存在异常、并观察到包括生产线员工在内的多名员工行为可疑后，启动内部调查并报警处理。鸿海发言人表示，公司发现异常后主动向警方报案，并全力配合调查，同时加强内部管理及安全管控机制。由于案件已经进入司法程序，公司暂不便透露更多细节，但强调目前整体营运正常，未受事件影响。中国台湾《中央社》报道称，鸿佰科技新竹湖口厂疑有近百片英伟达芯片失窃，涉案人员可能至少有 10 名主管及员工。初步估计涉案金额超过 2,000 万新台币（IT之家注：现汇率约合 404.8 万元人民币）。《联合报" data-title="曝鸿海子公司近百颗英伟达 B200 芯片失窃，涉事员工已被羁押" data-date="12-17 23:55" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-17 23:55</span>
          <span class="news-item-title">曝鸿海子公司近百颗英伟达 B200 芯片失窃，涉事员工已被羁押</span>
          <span class="news-value-point">💡 IT之家 12 月 17 日消息，据《日经亚洲》今日报道，鸿海集团旗下 AI 服务器制造商工业富联子公司鸿佰科技解雇了数名涉嫌参与英伟达 B20…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/043/783.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 17 日消息，DeepSeek 近日迎来功能上新，带来了“语音助手”功能，支持陪聊、回答问题、查信息、帮写、帮分析等能力。IT之家实测，DeepSeek“语音助手”功能支持音色更换，提供贝壳（百变活泼）、白浪（明朗坚定）、海星（俏皮甜美）和暗潮（低沉浑厚）四种音色，并提供“智能搜索”功能开关。值得一提的是，DeepSeek“语音助手”功能还接入了苹果 iOS 端的灵动岛 / 实时活动功能，可在锁屏等界面挂断和关闭麦克风。安卓阵营这边，DeepSeek 也接入了荣耀灵动胶囊、小米超级岛等。" data-title="可以给“大肥鱼”打电话了，DeepSeek 语音聊天功能上线" data-date="12-17 23:53" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-17 23:53</span>
          <span class="news-item-title">可以给“大肥鱼”打电话了，DeepSeek 语音聊天功能上线</span>
          <span class="news-value-point">💡 IT之家 12 月 17 日消息，DeepSeek 近日迎来功能上新，带来了“语音助手”功能，支持陪聊、回答问题、查信息、帮写、帮分析等能力</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/software/video-editing-graphic-design/free-vibe-coded-project-brings-gpu-enhancement-and-10x-frame-generation-to-movies-and-videos-on-pc-mpc-hc-and-separate-browser-extension-work-on-hd-fhd-and-even-uhd" target="_blank" rel="noopener" data-cat="keji" data-summary="The free utility adds CUDA-based frame interpolation alongside NVIDIA&#39;s Video Effects SDK for both local and browser playback." data-title="Free vibe coded project brings GPU enhancement and 10x frame generation to movies and videos on PC" data-date="12-17 23:45" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-17 23:45</span>
          <span class="news-item-title">Free vibe coded project brings GPU enhancement and 10x frame generation to movies and videos on PC</span>
          <span class="news-value-point">💡 The free utility adds CUDA-based frame interpolation alongside NVIDIA's …</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/043/779.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 17 日消息，据外媒 CNBC 今天报道，摩根大通正在推出全新 AI 平台。该机构近 1.1 万名财富管理顾问，每人都能分到 25 个专业智能体。摩根大通私人银行 AI 与创新负责人穆 · 哈利法表示，这些智能体将与财管顾问合作完成大部分工作，包含贷款或授信额度审批、投资组合分析、信托管理和税务策略制定等。哈利法说道：“在用户看来，这只是一个工具，但其背后实际上有超过 25 个智能体，每个智能体都具备不同的能力。”这些智能体将帮助摩根大通员工处理最消耗时间的任务，让他们将更多时间放在服务客户、拓展业务上。并且 AI 智能体还能参考顶尖银行家的工作方式，为员工提供建议。从长远来看，这套系统将加快新员工和初级银行家的成长速度，帮助他们更好应对错综复杂的业务体系。并且银行也有望" data-title="摩根大通推出全新 AI 平台：近 1.1 万名财富顾问每人配 25 个智能体，能模仿顶级银行家工作方式" data-date="12-17 23:22" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-17 23:22</span>
          <span class="news-item-title">摩根大通推出全新 AI 平台：近 1.1 万名财富顾问每人配 25 个智能体，能模仿顶级银行家工作方式</span>
          <span class="news-value-point">💡 IT之家 12 月 17 日消息，据外媒 CNBC 今天报道，摩根大通正在推出全新 AI 平台</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/semiconductors/foxconn-fires-subsidiary-employees-for-stealing-nvidia-b200-gpus-ingrasys-workers-accused-of-lifting-hundreds-of-chips-and-selling-them-in-china" target="_blank" rel="noopener" data-cat="keji" data-summary="The theft has been going on for months and even involved employees working directly on the production line." data-title="Foxconn fires subsidiary employees for stealing Nvidia B200 GPUs" data-date="12-17 23:15" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-17 23:15</span>
          <span class="news-item-title">Foxconn fires subsidiary employees for stealing Nvidia B200 GPUs</span>
          <span class="news-value-point">💡 The theft has been going on for months and even involved employees worki…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/desktops/mini-pcs/acemagic-retro-x5-2026-review" target="_blank" rel="noopener" data-cat="keji" data-summary="AceMagic has rejigged its Retro X5 NES-a-like mini PC, powering it with an AMD Ryzen AI 9 365 this time, and packing 32GB of soldered LPDDR5-7500 RAM. It offers nostalgic looks for retro fans, plus quiet and capable performance." data-title="AceMagic Retro X5 2026 review: modern Ryzen muscle hides in a nostalgic plastic case" data-date="12-17 23:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-17 23:00</span>
          <span class="news-item-title">AceMagic Retro X5 2026 review: modern Ryzen muscle hides in a nostalgic plastic case</span>
          <span class="news-value-point">💡 AceMagic has rejigged its Retro X5 NES-a-like mini PC, powering it with …</span>
        </a>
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
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">10 条</span>
    </div>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13624811/bruno-fernandes-sums-up-man-utds-shooting-problem-as-ben-whites-overlaps-unlock-arsenals-attack-the-radar" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Fernandes sums up Man Utd&#39;s shot problem as White unlocks Arsenal" data-title="Fernandes sums up Man Utd&#39;s shot problem as White unlocks Arsenal" data-date="12-18 01:25" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-18 01:25</span>
          <span class="news-item-title">Fernandes sums up Man Utd's shot problem as White unlocks Arsenal</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13624811/bruno-fernandes-sums-up-man-utds-shooting-problem-as-ben-whites-overlaps-unlock-arsenals-attack-the-radar" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Fernandes sums up Man Utd&#39;s shot problem as White unlocks Arsenal" data-title="Fernandes sums up Man Utd&#39;s shot problem as White unlocks Arsenal" data-date="12-18 01:25" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-18 01:25</span>
          <span class="news-item-title">Fernandes sums up Man Utd's shot problem as White unlocks Arsenal</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13025491/aston-villa-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Aston Villa latest: &#39;PL financial rules not fit for purpose,&#39; says Prince of Wales" data-title="Aston Villa latest: &#39;PL financial rules not fit for purpose,&#39; says Prince of Wales" data-date="12-18 01:22" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-18 01:22</span>
          <span class="news-item-title">Aston Villa latest: 'PL financial rules not fit for purpose,' says Prince of Wales</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13625004/destiny-udogie-two-men-charged-after-tottenham-and-italy-star-threatened-with-gun-by-football-agent" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Two men have been charged after Tottenham Hotspur defender Destiny Udogie was allegedly threatened with a gun by a football agent." data-title="Two charged after Spurs&#39; Udogie threatened with gun by football agent" data-date="12-18 01:12" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-18 01:12</span>
          <span class="news-item-title">Two charged after Spurs' Udogie threatened with gun by football agent</span>
          <span class="news-value-point">💡 Two men have been charged after Tottenham Hotspur defender Destiny Udogi…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13625004/destiny-udogie-two-men-charged-after-tottenham-and-italy-star-threatened-with-gun-by-football-agent" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Two men have been charged after Tottenham Hotspur defender Destiny Udogie was allegedly threatened with a gun by a football agent." data-title="Two charged after Spurs&#39; Udogie threatened with gun by football agent" data-date="12-18 01:12" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-18 01:12</span>
          <span class="news-item-title">Two charged after Spurs' Udogie threatened with gun by football agent</span>
          <span class="news-value-point">💡 Two men have been charged after Tottenham Hotspur defender Destiny Udogi…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13624917/chelsea-transfer-news-xabi-alonso-insists-the-blues-do-not-need-a-new-striker-in-january-and-he-does-not-regret-letting-nicolas-jackson-leave" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Chelsea manager Xabi Alonso has said he does not regret selling Nicolas Jackson to Aston Villa last summer - and is adamant that he does not need to sign a striker in January despite injury issues up front." data-title="Alonso: Chelsea don&#39;t need a new striker - and I don&#39;t regret selling Jackson" data-date="12-17 22:14" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-17 22:14</span>
          <span class="news-item-title">Alonso: Chelsea don't need a new striker - and I don't regret selling Jackson</span>
          <span class="news-value-point">💡 Chelsea manager Xabi Alonso has said he does not regret selling Nicolas …</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13624095/premier-league-predictions-jones-knows-best-bets-liverpool-vs-tottenham-arsenal-vs-manchester-united-and-more" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="我们的顶级投注顾问刘易斯·琼斯（又名Jones Knows）提供他对英超联赛的分析和投注见解。" data-title="PL Predictions: How will your team fare this weekend?" data-date="12-17 22:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-17 22:00</span>
          <span class="news-item-title">PL预测：您的团队本周末的表现如何？</span>
          <span class="news-item-title-en">PL Predictions: How will your team fare this weekend?</span>
          <span class="news-value-point">💡 我们的顶级投注顾问刘易斯·琼斯（又名Jones Knows）提供他对英超联赛的分析和投注见解</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13624095/premier-league-predictions-jones-knows-best-bets-liverpool-vs-tottenham-arsenal-vs-manchester-united-and-more" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="我们的顶级投注顾问刘易斯·琼斯（又名Jones Knows）提供他对英超联赛的分析和投注见解。" data-title="PL Predictions: How will your team fare this weekend?" data-date="12-17 22:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-17 22:00</span>
          <span class="news-item-title">PL预测：您的团队本周末的表现如何？</span>
          <span class="news-item-title-en">PL Predictions: How will your team fare this weekend?</span>
          <span class="news-value-point">💡 我们的顶级投注顾问刘易斯·琼斯（又名Jones Knows）提供他对英超联赛的分析和投注见解</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13624655/trey-nyoni-could-be-liverpools-no-6-for-next-decade-after-outstanding-performance-vs-bournemouth-says-jamie-redknapp" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="杰米·雷德克纳普认为，特雷·尼奥尼已经在利物浦的中场变得“几乎不可或缺”，并预测这位少年将在未来十年成为俱乐部的6号球员。" data-title="Redknapp: Nyoni could be Liverpool&#39;s No 6 for next decade" data-date="12-17 07:11" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-17 07:11</span>
          <span class="news-item-title">雷德克纳普：尼奥尼可能是利物浦未来十年的6号球员</span>
          <span class="news-item-title-en">Redknapp: Nyoni could be Liverpool's No 6 for next decade</span>
          <span class="news-value-point">💡 杰米·雷德克纳普认为，特雷·尼奥尼已经在利物浦的中场变得“几乎不可或缺”，并预测这位少年将在未来十年成为俱乐部的6号球员</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025501/liverpool-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Liverpool latest: Munoz can make difference up top, says Iraola" data-title="Liverpool latest: Munoz can make difference up top, says Iraola" data-date="12-17 06:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-17 06:00</span>
          <span class="news-item-title">利物浦最新消息：伊拉奥拉表示，穆尼奥斯可以在前锋线上发挥作用</span>
          <span class="news-item-title-en">Liverpool latest: Munoz can make difference up top, says Iraola</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.ithome.com/1/043/787.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 18 日消息，清华大学昨晚对外发布讣告，中国工程院院士、我国著名的光学工程专家、教育家，我国光学仪器、光学信息处理和二元光学领域的主要奠基人之一，清华大学精密仪器系教授金国藩同志，因病医治无效，于 2026 年 12 月 17 日 19 时 10 分在北京逝世，享年 97 岁。讣告提到，金国藩院士于 1929 年 1 月 7 日出生于辽宁沈阳，籍贯浙江绍兴。1946 年至 1950 年就读于北京大学工学院机械系，获学士学位，毕业后留校任教。1952 年进入清华大学工作，历任机械制造系助教、讲师、副教授，1983 年晋升教授，1994 年当选中国工程院院士。1965 年起，历任清华大学光学仪器教研组主任、精密仪器与机械学系主任、机械工程学院院长，并曾担任国家自然科学基金委员" data-title="我国光学信息处理和二元光学领域的主要奠基人之一金国藩去世，享年 97 岁" data-date="12-18 01:37" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-18 01:37</span>
          <span class="news-item-title">我国光学信息处理和二元光学领域的主要奠基人之一金国藩去世，享年 97 岁</span>
          <span class="news-value-point">💡 IT之家 12 月 18 日消息，清华大学昨晚对外发布讣告，中国工程院院士、我国著名的光学工程专家、教育家，我国光学仪器、光学信息处理和二元光学…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/video-games/grand-theft-auto-and-ocarina-of-time-broke-video-game-records-in-november-spending-hits-usd7-13-billion-gta-vi-dethrones-avengers-endgame-as-highest-grossing-entertainment-launch-of-all-time" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Video game sales rebounded after an otherwise stagnant year due to the launch of Grand Theft Auto VI and The Legend of Zelda: Ocarina of Time in November. Console and accessory sales also increased year-over-year, though the Nintendo Switch 2 maintained its title as the best-selling console of 2026." data-title="Grand Theft Auto and Ocarina of Time broke video game records in November, spending hits $7.13 billion" data-date="12-18 01:13" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-18 01:13</span>
          <span class="news-item-title">Grand Theft Auto and Ocarina of Time broke video game records in November, spending hits $7.13 billion</span>
          <span class="news-value-point">💡 Video game sales rebounded after an otherwise stagnant year due to the l…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/17/us/census-us-population.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="More people left the country than arrived in the last year, according to the U.S. Census Bureau." data-title="Immigration in Outright Decline, for First Time Since 1930s" data-date="12-18 01:12" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-18 01:12</span>
          <span class="news-item-title">Immigration in Outright Decline, for First Time Since 1930s</span>
          <span class="news-value-point">💡 More people left the country than arrived in the last year, according to…</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/17/pocket-says-it-has-sold-600k-devices-as-it-preps-to-launch-an-agent-for-work-automation/" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Pocket currently has annualized, run-rate revenue of $200 million, up from $100 million earlier this year, and software counts for 30% to 40% of its revenue." data-title="Pocket says it has sold 600k devices as it preps to launch an agent for work automation" data-date="12-18 01:00" data-source="TechCrunch">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-18 01:00</span>
          <span class="news-item-title">Pocket says it has sold 600k devices as it preps to launch an agent for work automation</span>
          <span class="news-value-point">💡 Pocket currently has annualized, run-rate revenue of $200 million, up fr…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/gadgets/1057694/google-fitbit-air-edge-fitness-tracker-holiday-sale-2026-deals" target="_blank" rel="noopener" data-cat="zonghe" data-summary="For anyone looking to track their fitness progress in the new year, the Fitbit Air and Fitbit Edge are now on sale for $89.99 and $149.99, respectively, marking the first discount we’ve seen on either fitness tracker. You can get the screenless Air for $10 off at Amazon, Best Buy, or Google, while the Edge […]" data-title="The Fitbit Air and Fitbit Edge are both on sale for the first time" data-date="12-18 00:32" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-18 00:32</span>
          <span class="news-item-title">The Fitbit Air and Fitbit Edge are both on sale for the first time</span>
          <span class="news-value-point">💡 For anyone looking to track their fitness progress in the new year, the …</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/ssds/grab-a-2tb-ssd-from-msi-for-14-cents-per-gb-right-now-saving-usd160-a-budget-friendly-upgrade-for-your-gaming-pc-is-the-cheapest-gen-5-drive-on-sale-right-now-down-to-usd279-99" target="_blank" rel="noopener" data-cat="zonghe" data-summary="There&#39;s a $160 saving on a 2TB MSI Spatium M560 SSD to be had right now, $60 cheaper than any other Gen 5 drive and down to $279.99 right now." data-title="Grab a 2TB SSD from MSI for 14 cents per GB right now, saving $160" data-date="12-18 00:30" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-18 00:30</span>
          <span class="news-item-title">Grab a 2TB SSD from MSI for 14 cents per GB right now, saving $160</span>
          <span class="news-value-point">💡 There's a $160 saving on a 2TB MSI Spatium M560 SSD to be had right now,…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/043/786.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 18 日消息，PHP 团队于 12 月 17 日发布多项安全更新，包括 PHP 8.2.37、8.3.38、8.4.29、8.5.14 和 8.6.1，涉及目前受支持的多个 PHP 分支。本次更新主要修复安全漏洞，官方建议所有相关版本用户尽快升级。根据 PHP 官方公告，此次更新属于安全版本发布，共修复 15 个 CVE 安全漏洞，其中包含多个被评定为严重（Critical）等级的问题。其中，严重级别漏洞涉及多个关键组件：Apache 模块：修复内部重定向期间发生的释放后使用（Use-After-Free）漏洞，以及被包含脚本异常终止后可能引发的内存破坏问题。MySQLnd：修复 MySQL 字符串转义绕过漏洞，攻击者可能利用 GB18030 字符集绕过转义机制，进而实施" data-title="PHP 8.6.1 等五大版本同步更新：修复多个高危漏洞" data-date="12-18 00:10" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-18 00:10</span>
          <span class="news-item-title">PHP 8.6.1 等五大版本同步更新：修复多个高危漏洞</span>
          <span class="news-value-point">💡 IT之家 12 月 18 日消息，PHP 团队于 12 月 17 日发布多项安全更新，包括 PHP 8.2.37、8.3.38、8.4.29、8…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/watch/video/13624970/a-festive-winner-at-ffos-las-merry-away-has-a-bright-future-for-ben-pauling" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Ffos Las hosted a hot Novice Hurdle on Thursday where Merry Away got the better of a great tussle with Moments in Time" data-title="A festive winner at Ffos Las! Merry Away has a bright future for Ben Pauling" data-date="12-18 00:10" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-18 00:10</span>
          <span class="news-item-title">A festive winner at Ffos Las! Merry Away has a bright future for Ben Pauling</span>
          <span class="news-value-point">💡 Ffos Las hosted a hot Novice Hurdle on Thursday where Merry Away got the…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/boxing/news/12040/13624715/martin-bakole-signs-with-zuffa-boxing-and-will-fight-on-sky-sports-i-will-take-over-the-heavyweight-division" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Martin Bakole has signed a multi-fight promotional deal with Zuffa Boxing and will box on Sky Sports." data-title="Bakole signs with Zuffa Boxing: &#39;I will take over heavyweight division&#39;" data-date="12-18 00:00" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-18 00:00</span>
          <span class="news-item-title">Bakole signs with Zuffa Boxing: 'I will take over heavyweight division'</span>
          <span class="news-value-point">💡 Martin Bakole has signed a multi-fight promotional deal with Zuffa Boxin…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/watch/video/13624964/south-africa-vs-england-first-test-day-one-highlights" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Highlights from day one of the first Test between South Africa and England." data-title="Highlights: Nortje stars as England collapse after super start in South Africa" data-date="12-17 23:55" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-17 23:55</span>
          <span class="news-item-title">Highlights: Nortje stars as England collapse after super start in South Africa</span>
          <span class="news-value-point">💡 Highlights from day one of the first Test between South Africa and Engla…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/tech/1058134/slug-halide-mark-iii-update-faster-process-zero-capture-prora" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Lux Optics&#39; Halide camera app for the iPhone and iPad just got a big speed boost when taking photos as part of an update to Halide Mark III released yesterday. Capturing photos using the app&#39;s Process Zero option that skips all of Apple&#39;s AI and image processing is now 500 percent faster, while yesterday&#39;s update […]" data-title="The Halide camera app is now faster at capturing photos" data-date="12-17 23:50" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-17 23:50</span>
          <span class="news-item-title">The Halide camera app is now faster at capturing photos</span>
          <span class="news-value-point">💡 Lux Optics' Halide camera app for the iPhone and iPad just got a big spe…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/entertainment/1058193/spotify-local-files-streaming-sharing" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Spotify is rolling out a local files update on mobile and desktop for free and Premium users that lets you upload audio from your devices to the cloud so you can listen to it on other devices, like your phone, smart home speaker, TV, or anywhere else where you can stream Spotify. Uploaded audio won&#39;t […]" data-title="Spotify will let you stream your own uploaded music and podcast files anywhere" data-date="12-17 23:41" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-17 23:41</span>
          <span class="news-item-title">Spotify will let you stream your own uploaded music and podcast files anywhere</span>
          <span class="news-value-point">💡 Spotify is rolling out a local files update on mobile and desktop for fr…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/043/782.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 17 日消息，小米澎湃 OS 4.0.100.1 Beta 测试版已推送，新增录屏上岛、信号堆叠、应用多音量改版、三方密码管理器、相册切换浏览顺序等，更新机型包括 Xiaomi 18 Fold、Xiaomi 18 Pro Max、REDMI K100 Pro Max 等。▲ IT之家实拍：小米 18 Fold 折叠屏手机体验IT之家注意到，在更新该版本后，小米 18 Fold 中折叠手机的“传奇一瞬”和“调色盘”功能上线。新增“传奇一瞬”模式，直出相机级质感与景深虚化，还可以在相册后期处理获得更极致的表现，让每张照片拥有独特的氛围与质感。新增调色盘，支持更多参数项调节（影调、饱和度、色温及柔光等），可导入和分享滤镜配方，轻松打造专属影像表达。根据规划，待正式版系统发布后，" data-title="澎湃 OS 4.0.100.1 Beta 测试版推送，小米 18 Fold“传奇一瞬”、“调色盘”上线" data-date="12-17 23:37" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-17 23:37</span>
          <span class="news-item-title">澎湃 OS 4.0.100.1 Beta 测试版推送，小米 18 Fold“传奇一瞬”、“调色盘”上线</span>
          <span class="news-value-point">💡 IT之家 12 月 17 日消息，小米澎湃 OS 4.0.100.1 Beta 测试版已推送，新增录屏上岛、信号堆叠、应用多音量改版、三方密码管…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/cricket/news/12040/13624937/england-collapse-against-south-africa-in-first-test-as-anrich-nortje-stars-after-runs-for-ben-duckett-emilio-gay-and-asa-tribe" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Stephen Fleming&#39;s tenure as England Test coach began with a day of two halves in Johannesburg as his side raced to 173-0 before slumping to 342-9 against South Africa after a stirring fightback led by ferocious six-wicket seamer Anrich Nortje." data-title="England collapse against Nortje-inspired South Africa after brilliant start" data-date="12-17 23:30" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-17 23:30</span>
          <span class="news-item-title">England collapse against Nortje-inspired South Africa after brilliant start</span>
          <span class="news-value-point">💡 Stephen Fleming's tenure as England Test coach began with a day of two h…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/043/781.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 17 日消息，Valve 近日为 Steam 客户端推送更新。对 Steam Deck 掌机用户来说，本次更新将允许断网后手动切换至离线模式。据了解，这项限制最早可以追溯至 2022 年 8 月。当时，V社在 Steam Deck 出货不到半年加入了这个限制。官方当时给出的解释是，在断网状态下尝试切换离线模式可能导致掌机陷入“异常状态”，因此决定禁用相应按钮。此外，本次更新还改善了游戏库的离线浏览体验，支持在本地缓存成就图标、好友及家庭成员和群组头像，断网后仍可查看此前浏览过的大部分游戏动态。IT之家注意到，V社建议用户断网前最好先更新一下游戏，或者至少启动一次。部分依赖第三方身份验证的游戏仍可能无法离线游玩。" data-title="V社 Steam Deck 掌机迎更新：允许断网后手动切换离线模式" data-date="12-17 23:29" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-17 23:29</span>
          <span class="news-item-title">V社 Steam Deck 掌机迎更新：允许断网后手动切换离线模式</span>
          <span class="news-value-point">💡 IT之家 12 月 17 日消息，Valve 近日为 Steam 客户端推送更新</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-18 01:58（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
