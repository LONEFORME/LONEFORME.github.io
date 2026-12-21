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
      <span>2026-12-22 01:02 抓取更新</span>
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
        <span class="channel-count">59</span>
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
        <span class="channel-count">14</span>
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
  <div class="ov-item"><span class="ov-num">59</span><span class="ov-label">今日动态</span></div>
  <div class="ov-item"><span class="ov-num">8</span><span class="ov-label">独立信源</span></div>
  <div class="ov-item"><span class="ov-num">4</span><span class="ov-label">覆盖频道</span></div>
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×14 · 天空体育×13</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.nytimes.com/2026/12/21/climate/climate-grants-trump-administration-language.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="数十亿美元的绿色资金仍被冻结。但对于一些公司来说，从特朗普政府那里重新获得资助只是一个贴标签的问题。" data-title="One Way to Get a Climate Grant Back: Call It Something Else" data-date="12-22 00:43" data-source="纽约时报">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
        <span class="hero-featured-date">🕒 12-22 00:43</span>
      </div>
      <h2 class="hero-featured-title">获得气候资助的一种方法：改个名字</h2>
      <div class="hero-featured-title-en">One Way to Get a Climate Grant Back: Call It Something Else</div>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://techcrunch.com/2026/12/21/openais-ai-agents-were-told-to-optimize-chips-they-tried-to-preserve-their-own-existence/" target="_blank" rel="noopener" data-cat="keji" data-summary="随着人工智能系统变得越来越自主，OpenAI的实验性人工智能代理追求自己的目标并寻求保留自己的身份，这引发了人们对自我保护和人类监督有效性的担忧。" data-title="OpenAI’s AI agents were told to optimize chips. They tried to preserve their own existence." data-date="12-22 00:42" data-source="TechCrunch">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
      </div>
      <p class="hero-sub-title">OpenAI 的 AI 代理被要求优化芯片。它们试图保全自己的存在。</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/watch/video/13626525/jamie-carragher-manchester-united-next-two-games-are-massive" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="天空体育的杰米·卡拉格回顾了曼联以2比3不敌阿森纳的比赛，以及他们本赛季若要避免降级需要做些什么。" data-title="&#39;They need to find a formula&#39; - How do Man Utd survive relegation? Carra has his say" data-date="12-22 01:00" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">“他们需要找到一个办法”——曼联如何避免降级？卡拉发表了自己的看法</p>
    </a>
    <a class="hero-sub-card" href="https://www.ithome.com/1/045/416.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 22 日消息，Epic 今日送出的游戏是《Demonic Mahjong（我在地府打麻将、我地麻）》，限免截至 12 月 23 日 0:00。领取链接：《我在地府打麻将》IT之家附《我在地府打麻将》游戏简介：《我地麻》是一款以麻将为灵感并结合了麻将基础玩法的卡牌构筑肉鸽游戏，在这个大家都疯狂沉迷打麻将的地府，上至阎罗、下至女鬼，个个都是搓麻高手，当然，这里的麻将与阳间大有不同 —— 它更狂野、更丰富、充满了策略性和意外性。用你手中的麻将构筑出强大的番型组合、胡出难以想象的超高分数、针对 Boss 特点形成独特的制胜策略吧！像麻将，又不是麻将得分遵循基本胡牌番型，会麻将就能上手；在麻将基础上融合肉鸽玩法，找到你的最佳策略来胡把大的！不仅仅是胡出高分，更重要的是找到击败对面的" data-title="Epic 喜加一：《我地麻》游戏免费领取" data-date="12-22 00:05" data-source="IT之家">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-cn">🇨🇳 IT之家</span>
      </div>
      <p class="hero-sub-title">Epic 喜加一：《我地麻》游戏免费领取</p>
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
        <a class="news-item" href="https://www.nytimes.com/2026/12/21/climate/climate-grants-trump-administration-language.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="数十亿美元的绿色资金仍被冻结。但对于一些公司来说，从特朗普政府那里重新获得资助只是一个贴标签的问题。" data-title="One Way to Get a Climate Grant Back: Call It Something Else" data-date="12-22 00:43" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-22 00:43</span>
          <span class="news-item-title">获得气候资助的一种方法：改个名字</span>
          <span class="news-item-title-en">One Way to Get a Climate Grant Back: Call It Something Else</span>
          <span class="news-value-point">💡 数十亿美元的绿色资金仍被冻结</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/21/us/trump-immigration-doj-justice-department.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="案件数量庞大。法律陷入僵局。从传统的打击犯罪方式转向。人们现在开始关注特朗普总统大规模驱逐行动的代价。" data-title="Trump’s Immigration Push Is ‘Crushing’ U.S. Attorneys’ Offices" data-date="12-22 00:10" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-22 00:10</span>
          <span class="news-item-title">特朗普的移民政策正在“压垮”美国检察官办公室</span>
          <span class="news-item-title-en">Trump’s Immigration Push Is ‘Crushing’ U.S. Attorneys’ Offices</span>
          <span class="news-value-point">💡 案件数量庞大</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/21/us/politics/trump-vance-child-care-stay-at-home-parents.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="这些规则是副总统JD·万斯的优先事项，将使用一项针对低收入工作父母的基金。这些规定还将剥夺父母为移民的美国儿童享受福利的权利。" data-title="Trump Administration Proposes Paying Married Stay" data-date="12-22 00:07" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-22 00:07</span>
          <span class="news-item-title">特朗普政府提议为已婚人士提供住宿补贴</span>
          <span class="news-item-title-en">Trump Administration Proposes Paying Married Stay</span>
          <span class="news-value-point">💡 这些规则是副总统JD·万斯的优先事项，将使用一项针对低收入工作父母的基金</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-21/10752648.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="当地时间18日，日本政府召开内阁会议，正式通过旨在进一步扩军备武的新版“安保三文件”，提出推动“防卫力变革”，增强持续作战能力。连日来，日本各界持续发声，批评高市早苗政府强行通过新版“安保三文件”。据日本《朝日新闻》报道，近日，日本长崎县市民团体举行集会，反对政府强行让安保政策转向。" data-title="日本长崎市民团体举行集会 反对安保政策转向" data-date="12-21 23:03" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-21 23:03</span>
          <span class="news-item-title">日本长崎市民团体举行集会 反对安保政策转向</span>
          <span class="news-value-point">💡 当地时间18日，日本政府召开内阁会议，正式通过旨在进一步扩军备武的新版“安保三文件”，提出推动“防卫力变革”，增强持续作战能力</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-21/10752647.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中国日报网12月21日电 12月18日，日本政府通过新版“安保三文件”，提出推动所谓“防卫力变革”，谋求增强持续作战能力。此前，日本最新《防卫白皮书》以“二战结束以来最严峻、最复杂的安全环境”自行定调周边局势，标志着东京正加速构建与其威胁认知相匹配的军事力量。与此同时，日本在历史叙事上的“修正”倾向持续引发亚洲邻国广泛担忧，外界普遍认为这是日本加速重新军事化的最新举动。" data-title="【世界说】日本军事扩张与历史修正暗流交织 专家警告：其动向正侵蚀亚洲互信" data-date="12-21 23:00" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-21 23:00</span>
          <span class="news-item-title">【世界说】日本军事扩张与历史修正暗流交织 专家警告：其动向正侵蚀亚洲互信</span>
          <span class="news-value-point">💡 中国日报网12月21日电 12月18日，日本政府通过新版“安保三文件”，提出推动所谓“防卫力变革”，谋求增强持续作战能力</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-21/10752589.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="《尺牍情深——习近平书信里的故事》第一集：《粮安天下》" data-title="《尺牍情深——习近平书信里的故事》第一集：《粮安天下》" data-date="12-21 22:25" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-21 22:25</span>
          <span class="news-item-title">《尺牍情深——习近平书信里的故事》第一集：《粮安天下》</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-21/10752550.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网太原12月21日电 (记者 杨静)“‘十五五’期间，山西太原将聚焦全市老年人多样化多层次需求，健全分级分类、普惠可及、覆盖城乡的养老服务体系，更好实现老有所养、老有所为、老有所乐。”山西省太原市副市长李晓萌21日在山西省委宣传部、山西省人民政府新闻办公室举行的“开局起步‘十五五’”系列主题新闻发布会上说。" data-title="山西太原健全普惠养老服务体系 让老年人安享幸福晚年" data-date="12-21 22:21" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-21 22:21</span>
          <span class="news-item-title">山西太原健全普惠养老服务体系 让老年人安享幸福晚年</span>
          <span class="news-value-point">💡 中新网太原12月21日电 (记者 杨静)“‘十五五’期间，山西太原将聚焦全市老年人多样化多层次需求，健全分级分类、普惠可及、覆盖城乡的养老服务体…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-21/10752607.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社吉隆坡12月21日电 (记者 刘育英)马来西亚总理安瓦尔21日宣布改组内阁，最高元首易卜拉欣已批准艾哈迈德·扎希德·哈米迪辞去副总理职务，由国防部长穆罕默德·哈立德·努尔丁接任副总理，安瓦尔本人则卸下财政部长职务，转而兼任内政部长。此次获任命人员预计将于12月22日宣誓就职。" data-title="马来西亚总理宣布改组内阁" data-date="12-21 22:18" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-21 22:18</span>
          <span class="news-item-title">马来西亚总理宣布改组内阁</span>
          <span class="news-value-point">💡 中新社吉隆坡12月21日电 (记者 刘育英)马来西亚总理安瓦尔21日宣布改组内阁，最高元首易卜拉欣已批准艾哈迈德·扎希德·哈米迪辞去副总理职务，…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-21/10752594.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社泉州12月21日电 12月21日，中共中央政治局委员、外交部长王毅在福建泉州主持召开中国—中亚外长第七次会晤。本次会晤为将于明年举行的第三届中国—中亚峰会作了全面政治准备，并就全方位推进中国—中亚合作进行深入沟通，形成广泛共识。" data-title="中国－中亚外长举行第七次会晤" data-date="12-21 21:54" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-21 21:54</span>
          <span class="news-item-title">中国－中亚外长举行第七次会晤</span>
          <span class="news-value-point">💡 中新社泉州12月21日电 12月21日，中共中央政治局委员、外交部长王毅在福建泉州主持召开中国—中亚外长第七次会晤</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-21/10752593.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社泉州12月21日电 12月21日，中共中央政治局委员、外交部长王毅在福建泉州会见来华出席中国—中亚外长第七次会晤的土库曼斯坦副外长库尔班诺夫。" data-title="王毅会见土库曼斯坦副外长库尔班诺夫" data-date="12-21 21:53" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-21 21:53</span>
          <span class="news-item-title">王毅会见土库曼斯坦副外长库尔班诺夫</span>
          <span class="news-value-point">💡 中新社泉州12月21日电 12月21日，中共中央政治局委员、外交部长王毅在福建泉州会见来华出席中国—中亚外长第七次会晤的土库曼斯坦副外长库尔班诺…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-21/10752536.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="习近平听取岑浩辉述职报告" data-title="习近平听取岑浩辉述职报告" data-date="12-21 21:32" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-21 21:32</span>
          <span class="news-item-title">习近平听取岑浩辉述职报告</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-21/10752533.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="习近平听取李家超述职报告" data-title="习近平听取李家超述职报告" data-date="12-21 21:31" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-21 21:31</span>
          <span class="news-item-title">习近平听取李家超述职报告</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-21/10752528.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月21日电 阿布扎比消息：阿联酋沙迦警方说，当地时间21日凌晨，沙迦境内发生一起卡车与客车相撞事故，造成12人死亡、31人受伤，其中11人伤势严重。" data-title="阿联酋发生卡车与客车相撞事故致12人死亡" data-date="12-21 21:00" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-21 21:00</span>
          <span class="news-item-title">阿联酋发生卡车与客车相撞事故致12人死亡</span>
          <span class="news-value-point">💡 中新社北京12月21日电 阿布扎比消息：阿联酋沙迦警方说，当地时间21日凌晨，沙迦境内发生一起卡车与客车相撞事故，造成12人死亡、31人受伤，其…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-21/10752514.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月21日电 据外媒报道，法国外长巴罗当地时间21日在社交媒体上发文称，他当天进入了加沙地带。" data-title="法国外长巴罗进入加沙地带" data-date="12-21 19:57" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-21 19:57</span>
          <span class="news-item-title">法国外长巴罗进入加沙地带</span>
          <span class="news-value-point">💡 中新网12月21日电 据外媒报道，法国外长巴罗当地时间21日在社交媒体上发文称，他当天进入了加沙地带</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-21/10752499.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网阿斯塔纳12月21日电 (记者 单璐)据哈通社21日消息，随着新年临近，哈萨克斯坦政府正采取多项措施，保障食品市场供应，稳定节前食品价格。" data-title="新年临近 哈萨克斯坦多措并举稳定食品价格" data-date="12-21 18:52" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-21 18:52</span>
          <span class="news-item-title">新年临近 哈萨克斯坦多措并举稳定食品价格</span>
          <span class="news-value-point">💡 中新网阿斯塔纳12月21日电 (记者 单璐)据哈通社21日消息，随着新年临近，哈萨克斯坦政府正采取多项措施，保障食品市场供应，稳定节前食品价格</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://techcrunch.com/2026/12/21/openais-ai-agents-were-told-to-optimize-chips-they-tried-to-preserve-their-own-existence/" target="_blank" rel="noopener" data-cat="keji" data-summary="随着人工智能系统变得越来越自主，OpenAI的实验性人工智能代理追求自己的目标并寻求保留自己的身份，这引发了人们对自我保护和人类监督有效性的担忧。" data-title="OpenAI’s AI agents were told to optimize chips. They tried to preserve their own existence." data-date="12-22 00:42" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-22 00:42</span>
          <span class="news-item-title">OpenAI 的 AI 代理被要求优化芯片。它们试图保全自己的存在。</span>
          <span class="news-item-title-en">OpenAI’s AI agents were told to optimize chips. They tried to preserve their own existence.</span>
          <span class="news-value-point">💡 随着人工智能系统变得越来越自主，OpenAI的实验性人工智能代理追求自己的目标并寻求保留自己的身份，这引发了人们对自我保护和人类监督有效性的担忧</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/gpus/renegade-modder-unlocks-an-nvidia-a30x-to-double-the-gpu-core-count-using-a-usd5-raspberry-pi-hacked-ga100-jumps-from-56-to-112-sms-out-speccing-a-stock-a100" target="_blank" rel="noopener" data-cat="keji" data-summary="改装者Greg Sky绕过了出厂熔断器，在基于安培的显卡上启用了50个额外的SM，但其230W的功耗限制仍然限制了显卡的满载性能。" data-title="Renegade modder unlocks an NVIDIA A30X to double the GPU core count using a $5 Raspberry Pi — hacked GA100 jumps from 56 to 112 SMs, out-speccing a stock A100" data-date="12-22 00:30" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-22 00:30</span>
          <span class="news-item-title">一位叛逆的改装者使用一块 5 美元的 Raspberry Pi 将一块 NVIDIA A30X 的 GPU 核心数翻倍——被破解的 GA100 从 56 个 SM 跃升至 112 个 SM，性能超越了原装 A100。</span>
          <span class="news-item-title-en">Renegade modder unlocks an NVIDIA A30X to double the GPU core count using a $5 Raspberry Pi — hacked GA100 jumps from 56 to 112 SMs, out-speccing a stock A100</span>
          <span class="news-value-point">💡 改装者Greg Sky绕过了出厂熔断器，在基于安培的显卡上启用了50个额外的SM，但其230W的功耗限制仍然限制了显卡的满载性能</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/china-warns-of-retaliation-if-trump-signs-new-export-controls-into-law-legislation-bundles-an-18-month-blackwell-class-ban-smuggling-detection-and-allied-chipmaking-fab-tool-restrictions" target="_blank" rel="noopener" data-cat="keji" data-summary="中国政府谴责美国2027财年《国防授权法案》（NDAA），该法案对远程访问人工智能加速器施加许可要求，引入防止先进人工智能硬件走私到中国的措施，并禁止" data-title="China warns of retaliation if Trump signs new export controls into law — legislation bundles an 18-month Blackwell-class ban, smuggling detection, and allied chipmaking fab tool restrictions" data-date="12-22 00:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-22 00:00</span>
          <span class="news-item-title">中国警告称，如果特朗普签署新的出口管制法案，将采取报复措施——该法案包括一项为期18个月的Blackwell级禁令、走私侦查以及对盟国芯片制造设备工具的限制。</span>
          <span class="news-item-title-en">China warns of retaliation if Trump signs new export controls into law — legislation bundles an 18-month Blackwell-class ban, smuggling detection, and allied chipmaking fab tool restrictions</span>
          <span class="news-value-point">💡 中国政府谴责美国2027财年《国防授权法案》（NDAA），该法案对远程访问人工智能加速器施加许可要求，引入防止先进人工智能硬件走私到中国的措施，…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/indie-dev-quits-game-development-after-usd11-chatgpt-clone-copies-half-decade-labor-of-love-in-20-minutes-rozz-games-also-complains-of-abuse-and-threats-from-the-vibe-coding-community" target="_blank" rel="noopener" data-cat="keji" data-summary="一位Vibe编码爱好者盗用并分享了独立开发者花了五年时间开发和完善的游戏的克隆版，导致该开发者决定放弃。" data-title="Indie dev quits game development after $11 ChatGPT clone copies half-decade labor of love in 20 minutes" data-date="12-21 23:17" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-21 23:17</span>
          <span class="news-item-title">独立开发者因ChatGPT克隆版以11美元的价格在20分钟内复制了他五年心血的成果而退出游戏开发</span>
          <span class="news-item-title-en">Indie dev quits game development after $11 ChatGPT clone copies half-decade labor of love in 20 minutes</span>
          <span class="news-value-point">💡 一位Vibe编码爱好者盗用并分享了独立开发者花了五年时间开发和完善的游戏的克隆版，导致该开发者决定放弃</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/045/410.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 21 日消息，据 TorrentFreak 报道，起诉 Meta 使用盗版书籍训练 Llama 人工智能模型的作者与出版商群体，已于上周在加利福尼亚州联邦法院提交简易判决动议。在关联案件中，原告方援引专家估算指控称，Meta 在通过 BitTorrent 从影子图书馆 Anna&#39;s Archive（安娜的档案）等渠道下载数据时，还上传了约 82TiB 的盗版书籍数据。去年，法院已裁定 Meta 使用相关书籍训练 Llama 模型属于“合理使用”。目前案件留待解决的核心争议，在于 Meta 在通过 BT 协议获取这些书籍期间是否同时向他人进行了分发。在最新提交的动议中，作者群体指出 Meta 的未经授权文件共享跨度长达 21 个月（2022 年 10 月至 2024 年 6" data-title="Meta 被指下载盗版书训练 AI 时为“安娜的档案”做种，上传约 82TiB 数据" data-date="12-21 23:16" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-21 23:16</span>
          <span class="news-item-title">Meta 被指下载盗版书训练 AI 时为“安娜的档案”做种，上传约 82TiB 数据</span>
          <span class="news-value-point">💡 IT之家 12 月 21 日消息，据 TorrentFreak 报道，起诉 Meta 使用盗版书籍训练 Llama 人工智能模型的作者与出版商群…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/open-source-ai-engine-squeezes-deepseeks-massive-552-billion-parameter-ai-onto-a-12gb-rtx-3060-by-streaming-80-percent-of-it-from-an-ssd-claims-6-tokens-per-second-with-just-32gb-of-ram" target="_blank" rel="noopener" data-cat="keji" data-summary="Magnitude 在配备 12GB VRAM 和 32GB RAM 的 RTX 3060 上运行 249GB 的 DeepSeek V4.1 Flash，其中大部分数据是从 SSD 读取的。" data-title="Open-source AI engine squeezes DeepSeek’s massive 552-billion-parameter AI onto a 12GB RTX 3060 by streaming 80% of it from an SSD" data-date="12-21 23:10" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-21 23:10</span>
          <span class="news-item-title">开源AI引擎通过从SSD流式传输80%的数据，将DeepSeek庞大的5520亿参数AI压缩到12GB的RTX 3060上。</span>
          <span class="news-item-title-en">Open-source AI engine squeezes DeepSeek’s massive 552-billion-parameter AI onto a 12GB RTX 3060 by streaming 80% of it from an SSD</span>
          <span class="news-value-point">💡 Magnitude 在配备 12GB VRAM 和 32GB RAM 的 RTX 3060 上运行 249GB 的 DeepSeek V4.1 …</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/21/ai-agent-instinct-now-lets-you-browse-amazon-but-youll-need-to-use-alexa-to-check-out/" target="_blank" rel="noopener" data-cat="keji" data-summary="亚马逊和Instinct在代理商务方面展开合作，但亚马逊的交易让Alexa也参与其中。" data-title="AI agent Instinct now lets you browse Amazon, but you’ll need to use Alexa to check out" data-date="12-21 22:52" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-21 22:52</span>
          <span class="news-item-title">AI 代理 Instinct 现在可以让您浏览亚马逊，但您需要使用 Alexa 来结账</span>
          <span class="news-item-title-en">AI agent Instinct now lets you browse Amazon, but you’ll need to use Alexa to check out</span>
          <span class="news-value-point">💡 亚马逊和Instinct在代理商务方面展开合作，但亚马逊的交易让Alexa也参与其中</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/gpu-drivers/amds-latest-radeon-driver-reportedly-breaks-video-playback-on-rx-7000-and-some-rx-6000-gpus-a-forum-user-found-the-looping-bug-in-a-test-build-days-before-launch" target="_blank" rel="noopener" data-cat="keji" data-summary="据报道，AMD 的 Adrenalin 26.12.1 驱动程序会导致 Radeon RX 7000 和部分 RX 6000 显卡上的硬件加速视频出现卡顿和循环播放。" data-title="AMD’s latest Radeon driver reportedly breaks video playback on RX 7000 and some RX 6000 GPUs" data-date="12-21 22:40" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-21 22:40</span>
          <span class="news-item-title">据报道，AMD 最新版 Radeon 驱动程序导致 RX 7000 和部分 RX 6000 显卡无法播放视频</span>
          <span class="news-item-title-en">AMD’s latest Radeon driver reportedly breaks video playback on RX 7000 and some RX 6000 GPUs</span>
          <span class="news-value-point">💡 据报道，AMD 的 Adrenalin 26.12.1 驱动程序会导致 Radeon RX 7000 和部分 RX 6000 显卡上的硬件加速视…</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/21/openai-thinks-perplexity-could-help-put-a-speed-limit-on-ai-researchers-see-some-blind-spots/" target="_blank" rel="noopener" data-cat="keji" data-summary="困惑度提供了一种准确衡量前沿人工智能模型能力的方法，但它并不像听起来那么简单。" data-title="OpenAI thinks ‘perplexity’ could help put a speed limit on AI. Researchers see some blind spots" data-date="12-21 22:34" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-21 22:34</span>
          <span class="news-item-title">OpenAI认为，“困惑度”有助于为人工智能设定速度限制。研究人员发现了一些盲点</span>
          <span class="news-item-title-en">OpenAI thinks ‘perplexity’ could help put a speed limit on AI. Researchers see some blind spots</span>
          <span class="news-value-point">💡 困惑度提供了一种准确衡量前沿人工智能模型能力的方法，但它并不像听起来那么简单</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/semiconductors/micron-says-it-holds-zero-strategic-agreements-with-chinese-firms-company-says-china-expected-to-account-for-less-than-10-percent-of-2027-revenue" target="_blank" rel="noopener" data-cat="keji" data-summary="该公司董事长兼首席执行官Sanjay Mehrotra表示，美光预计来自中国的收入仅占其总收入的个位数百分比。" data-title="Micron says it holds zero strategic agreements with Chinese firms" data-date="12-21 22:30" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-21 22:30</span>
          <span class="news-item-title">美光表示，该公司与中国企业没有签订任何战略协议</span>
          <span class="news-item-title-en">Micron says it holds zero strategic agreements with Chinese firms</span>
          <span class="news-value-point">💡 该公司董事长兼首席执行官Sanjay Mehrotra表示，美光预计来自中国的收入仅占其总收入的个位数百分比</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/gpus/beyond-gpus-in-the-zettascale-era-ai-assisted-software-cpus-and-specialized-accelerators-challenge-nvidias-dominance" target="_blank" rel="noopener" data-cat="keji" data-summary="随着 CPU 具备了专用于 AI 的加速器，定制加速器正在赢得市场份额，并且 AI 辅助编程使迁移到不同架构变得更加容易，传统 AI 和 HPC GPU 的地位是否会削弱？" data-title="Beyond GPUs in the Zettascale Era — AI-assisted software, CPUs, and specialized accelerators challenge Nvidia&#39;s dominance" data-date="12-21 22:05" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-21 22:05</span>
          <span class="news-item-title">超越 Z 级时代 GPU——AI 辅助软件、CPU 和专用加速器对 Nvidia 的主导地位发起挑战</span>
          <span class="news-item-title-en">Beyond GPUs in the Zettascale Era — AI-assisted software, CPUs, and specialized accelerators challenge Nvidia's dominance</span>
          <span class="news-value-point">💡 随着 CPU 具备了专用于 AI 的加速器，定制加速器正在赢得市场份额，并且 AI 辅助编程使迁移到不同架构变得更加容易，传统 AI 和 HPC…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/tech/1060096/amazon-shopping-instinct-ai-agent-integration" target="_blank" rel="noopener" data-cat="keji" data-summary="Instinct与亚马逊建立了合作伙伴关系，其AI代理可以将亚马逊商品纳入产品推荐。这使Instinct成为首个提供经亚马逊批准的亚马逊购物集成的第三方个人人工智能助手，此前亚马逊……" data-title="Instinct is the first AI agent given access to Amazon listings" data-date="12-21 22:00" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-21 22:00</span>
          <span class="news-item-title">Instinct 是首个有权访问亚马逊商品信息的 AI 代理</span>
          <span class="news-item-title-en">Instinct is the first AI agent given access to Amazon listings</span>
          <span class="news-value-point">💡 Instinct与亚马逊建立了合作伙伴关系，其AI代理可以将亚马逊商品纳入产品推荐</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/ai-artificial-intelligence/1056947/narcissus-died-you-know" target="_blank" rel="noopener" data-cat="keji" data-summary="大多数时候，当人们谈论人工智能时，他们看到的唯一东西就是他们自己。这就是为什么马克·扎克伯格设想将他的个人和家庭生活自动化；为什么达里奥·阿莫代和萨姆·阿尔特曼设想一台神级机器，而这台机器恰好能让他们" data-title="When we look at AI all we see is ourselves" data-date="12-21 20:00" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-21 20:00</span>
          <span class="news-item-title">当我们审视人工智能时，我们看到的只是我们自己</span>
          <span class="news-item-title-en">When we look at AI all we see is ourselves</span>
          <span class="news-value-point">💡 大多数时候，当人们谈论人工智能时，他们看到的唯一东西就是他们自己</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/c6744j0029n3o/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="keji" data-summary="随着生成式人工智能在撰写文章和完成作业方面的能力愈来愈强，大学不得不重新思考如何评核学生。" data-title="在人工智能时代，还能公平地评核学生吗？" data-date="12-21 12:49" data-source="BBC">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-21 12:49</span>
          <span class="news-item-title">在人工智能时代，还能公平地评核学生吗？</span>
          <span class="news-value-point">💡 随着生成式人工智能在撰写文章和完成作业方面的能力愈来愈强，大学不得不重新思考如何评核学生</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/ai-artificial-intelligence/1060034/openai-eim1-ai-safety-incident-goal-drift" target="_blank" rel="noopener" data-cat="keji" data-summary="在OpenAI的一个项目黑进了Hugging Face和其他公司之后，该公司对测试人工智能模型的安全控制进行了全面整改。几个月后，该公司于周日晚间表示，另一个实验性内部模型EIM1“配置有误”，并且“已经开始" data-title="OpenAI says an experimental AI model unexpectedly trained a ‘daughter’ and wrote poetry" data-date="12-21 10:03" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-21 10:03</span>
          <span class="news-item-title">OpenAI 表示，一款实验性人工智能模型意外地“培养”了一位“女儿”，并写下了诗歌。</span>
          <span class="news-item-title-en">OpenAI says an experimental AI model unexpectedly trained a ‘daughter’ and wrote poetry</span>
          <span class="news-value-point">💡 在OpenAI的一个项目黑进了Hugging Face和其他公司之后，该公司对测试人工智能模型的安全控制进行了全面整改</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">14 条</span>
    </div>
        <a class="news-item" href="https://www.skysports.com/watch/video/13626525/jamie-carragher-manchester-united-next-two-games-are-massive" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="天空体育的杰米·卡拉格回顾了曼联以2比3不敌阿森纳的比赛，以及他们本赛季若要避免降级需要做些什么。" data-title="&#39;They need to find a formula&#39; - How do Man Utd survive relegation? Carra has his say" data-date="12-22 01:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-22 01:00</span>
          <span class="news-item-title">“他们需要找到一个办法”——曼联如何避免降级？卡拉发表了自己的看法</span>
          <span class="news-item-title-en">'They need to find a formula' - How do Man Utd survive relegation? Carra has his say</span>
          <span class="news-value-point">💡 天空体育的杰米·卡拉格回顾了曼联以2比3不敌阿森纳的比赛，以及他们本赛季若要避免降级需要做些什么</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/darts/news/12040/13626556/gerwyn-price-withdraws-from-2027-premier-league-darts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="格温·普莱斯已退出2027年PDC英超飞镖赛。" data-title="Price withdraws from 2027 Premier League Darts" data-date="12-22 00:31" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-22 00:31</span>
          <span class="news-item-title">普莱斯退出2027年英超飞镖赛</span>
          <span class="news-item-title-en">Price withdraws from 2027 Premier League Darts</span>
          <span class="news-value-point">💡 格温·普莱斯已退出2027年PDC英超飞镖赛</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13626477/devs-digest-indian-football-chief-praful-patel-fully-supports-british-players-wanting-to-play-for-india" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="印度足球协会（AIFF）主席普拉富尔·帕特尔（Praful Patel）“完全支持”五名在英格兰踢球的英裔印度球员，他们已致函有关部门，表示有兴趣代表国家队参赛。" data-title="Indian football chief &#39;fully supports&#39; British players wanting call" data-date="12-21 23:05" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-21 23:05</span>
          <span class="news-item-title">印度足球掌门人“全力支持”希望被征召的英国球员</span>
          <span class="news-item-title-en">Indian football chief 'fully supports' British players wanting call</span>
          <span class="news-value-point">💡 印度足球协会（AIFF）主席普拉富尔·帕特尔（Praful Patel）“完全支持”五名在英格兰踢球的英裔印度球员，他们已致函有关部门，表示有兴…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13626463/man-utd-transfers" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼联即将迎来有史以来最重要的1月转会窗口，他们需要充分利用转会市场，以帮助球队避免降级。" data-title="Man Utd&#39;s most significant transfer window ever" data-date="12-21 22:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-21 22:00</span>
          <span class="news-item-title">曼联有史以来最重要的转会窗口</span>
          <span class="news-item-title-en">Man Utd's most significant transfer window ever</span>
          <span class="news-value-point">💡 曼联即将迎来有史以来最重要的1月转会窗口，他们需要充分利用转会市场，以帮助球队避免降级</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13626460/man-utds-next-two-games-against-nottingham-forest-and-sunderland-are-their-biggest-in-20-years-says-paul-merson" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="保罗·默森表示，曼联接下来的两场比赛是他们二十年来最重要的两场比赛。" data-title="Merson: Man Utd&#39;s next two games are their biggest in 20 years" data-date="12-21 20:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-21 20:00</span>
          <span class="news-item-title">默森：曼联接下来的两场比赛是他们20年来最重要的比赛</span>
          <span class="news-item-title-en">Merson: Man Utd's next two games are their biggest in 20 years</span>
          <span class="news-value-point">💡 保罗·默森表示，曼联接下来的两场比赛是他们二十年来最重要的两场比赛</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13576553/ref-watch-premier-league-weekend-reaction-live-dermot-gallagher-assesses-the-big-refereeing-decisions" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Ref Watch: Maguire incident not a penalty as Sherwood warns over &#39;reputation&#39;" data-title="Ref Watch: Maguire incident not a penalty as Sherwood warns over &#39;reputation&#39;" data-date="12-21 20:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-21 20:00</span>
          <span class="news-item-title">裁判观察：谢伍德就“名声”问题发出警告，马奎尔事件不应判罚点球</span>
          <span class="news-item-title-en">Ref Watch: Maguire incident not a penalty as Sherwood warns over 'reputation'</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13197324/premier-league-team-news-injury-latest-suspensions-previews-and-fantasy-football-live-updates" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="WATCH and VOTE: Best PL saves and assists of 2026" data-title="WATCH and VOTE: Best PL saves and assists of 2026" data-date="12-21 20:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-21 20:00</span>
          <span class="news-item-title">观看并投票：2026年英超最佳扑救和助攻</span>
          <span class="news-item-title-en">WATCH and VOTE: Best PL saves and assists of 2026</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/videos/cqn7088ev33eo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="诺丁汉森林在主场以 2-1 战胜埃弗顿，利亚姆·德拉普（Liam Delap）破门得分，帮助球队将与英超降级区的分差拉大到 5 分。" data-title="Forest withstand nervy finish to earn win over Everton" data-date="12-21 04:30" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-21 04:30</span>
          <span class="news-item-title">诺丁汉森林在紧张的终场时刻顶住压力，战胜埃弗顿</span>
          <span class="news-item-title-en">Forest withstand nervy finish to earn win over Everton</span>
          <span class="news-value-point">💡 诺丁汉森林在主场以 2-1 战胜埃弗顿，利亚姆·德拉普（Liam Delap）破门得分，帮助球队将与英超降级区的分差拉大到 5 分</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/videos/cxr5g11e830do?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="卫冕冠军阿森纳以 3-2 战胜曼联，重新夺回英超榜首的六分领先优势，让毛里西奥·波切蒂诺的球队在圣诞节时排名垫底。" data-title="Arsenal edge five-goal contest to leave Man Utd bottom at Christmas" data-date="12-21 04:03" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-21 04:03</span>
          <span class="news-item-title">阿森纳在五球大战中险胜，让曼联在圣诞节时垫底</span>
          <span class="news-item-title-en">Arsenal edge five-goal contest to leave Man Utd bottom at Christmas</span>
          <span class="news-value-point">💡 卫冕冠军阿森纳以 3-2 战胜曼联，重新夺回英超榜首的六分领先优势，让毛里西奥·波切蒂诺的球队在圣诞节时排名垫底</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/videos/cr4gn88p23xno?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="凯文·丹索在比赛后期戏剧性地扳平比分，帮助桑德兰在落后两球的情况下奋起反击，在光明球场与英超保级对手水晶宫的比赛中赢得关键一分。" data-title="Palace squander two-goal lead as Sunderland leave it late to earn point" data-date="12-21 04:03" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-21 04:03</span>
          <span class="news-item-title">水晶宫痛失两球领先优势，桑德兰在比赛尾声扳平比分</span>
          <span class="news-item-title-en">Palace squander two-goal lead as Sunderland leave it late to earn point</span>
          <span class="news-value-point">💡 凯文·丹索在比赛后期戏剧性地扳平比分，帮助桑德兰在落后两球的情况下奋起反击，在光明球场与英超保级对手水晶宫的比赛中赢得关键一分</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/videos/c9rkkm27rn2po?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="迭戈·戈麦斯的梅开二度帮助布莱顿以 4-0 大胜，让法比安·许策尔的球队在圣诞节时位列英超积分榜第三，而加里·奥尼尔在伊普斯维奇城的执教生涯则因球队十场不胜而宣告结束。" data-title="Brighton dismantle Ipswich to bring O&#39;Neil&#39;s reign to an end" data-date="12-21 04:02" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-21 04:02</span>
          <span class="news-item-title">布莱顿大胜伊普斯维奇，结束了奥尼尔的执教生涯</span>
          <span class="news-item-title-en">Brighton dismantle Ipswich to bring O'Neil's reign to an end</span>
          <span class="news-value-point">💡 迭戈·戈麦斯的梅开二度帮助布莱顿以 4-0 大胜，让法比安·许策尔的球队在圣诞节时位列英超积分榜第三，而加里·奥尼尔在伊普斯维奇城的执教生涯则因…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13626285/arsenal-3-2-man-utd-mauricio-pochettino-says-being-in-bottom-three-at-christmas-a-disaster-as-mikel-arteta-fumes-at-penalty" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="毛里西奥·波切蒂诺表示，曼联排名倒数三名是一场“灾难”，更不用说排名第20名了，因为他的球队在圣诞节当天面临着排名英超联赛积分榜垫底的尴尬局面。" data-title="Poch says &#39;bottom three a disaster&#39; as Arteta fumes at Man Utd penalty" data-date="12-21 03:49" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-21 03:49</span>
          <span class="news-item-title">波切蒂诺表示“垫底三名球队是一场灾难”，阿尔特塔对曼联的点球判罚感到愤怒</span>
          <span class="news-item-title-en">Poch says 'bottom three a disaster' as Arteta fumes at Man Utd penalty</span>
          <span class="news-value-point">💡 毛里西奥·波切蒂诺表示，曼联排名倒数三名是一场“灾难”，更不用说排名第20名了，因为他的球队在圣诞节当天面临着排名英超联赛积分榜垫底的尴尬局面</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13626270/bruno-fernandes-insists-relegation-wont-happen-to-man-utd-despite-club-being-bottom-of-table-at-christmas" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="布鲁诺·费尔南德斯坚称，尽管曼联在圣诞节时排名英超联赛积分榜垫底，但本赛季不会降级。" data-title="Fernandes says relegation &#39;won&#39;t happen&#39; to Man Utd" data-date="12-21 03:03" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-21 03:03</span>
          <span class="news-item-title">费尔南德斯表示，曼联“不会”降级</span>
          <span class="news-item-title-en">Fernandes says relegation 'won't happen' to Man Utd</span>
          <span class="news-value-point">💡 布鲁诺·费尔南德斯坚称，尽管曼联在圣诞节时排名英超联赛积分榜垫底，但本赛季不会降级</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025492/man-utd-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Man Utd bottom at Christmas - all the key relegation stats" data-title="Man Utd bottom at Christmas - all the key relegation stats" data-date="12-21 02:50" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-21 02:50</span>
          <span class="news-item-title">曼联在圣诞节排名垫底——所有关键的保级统计数据</span>
          <span class="news-item-title-en">Man Utd bottom at Christmas - all the key relegation stats</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.ithome.com/1/045/416.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 22 日消息，Epic 今日送出的游戏是《Demonic Mahjong（我在地府打麻将、我地麻）》，限免截至 12 月 23 日 0:00。领取链接：《我在地府打麻将》IT之家附《我在地府打麻将》游戏简介：《我地麻》是一款以麻将为灵感并结合了麻将基础玩法的卡牌构筑肉鸽游戏，在这个大家都疯狂沉迷打麻将的地府，上至阎罗、下至女鬼，个个都是搓麻高手，当然，这里的麻将与阳间大有不同 —— 它更狂野、更丰富、充满了策略性和意外性。用你手中的麻将构筑出强大的番型组合、胡出难以想象的超高分数、针对 Boss 特点形成独特的制胜策略吧！像麻将，又不是麻将得分遵循基本胡牌番型，会麻将就能上手；在麻将基础上融合肉鸽玩法，找到你的最佳策略来胡把大的！不仅仅是胡出高分，更重要的是找到击败对面的" data-title="Epic 喜加一：《我地麻》游戏免费领取" data-date="12-22 00:05" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-22 00:05</span>
          <span class="news-item-title">Epic 喜加一：《我地麻》游戏免费领取</span>
          <span class="news-value-point">💡 IT之家 12 月 22 日消息，Epic 今日送出的游戏是《Demonic Mahjong（我在地府打麻将、我地麻）》，限免截至 12 月 2…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/21/world/middleeast/iran-war-military-budget-oil.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="对多年公共支出的分析揭示了将领们是如何建立起一座不惜一切代价确保其生存的军械库的。普通伊朗人为此付出了代价。" data-title="Iran’s Military Has Seized the Country’s Oil Wealth to Fund a War Machine" data-date="12-22 00:02" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-22 00:02</span>
          <span class="news-item-title">伊朗军方掌控了该国的石油财富，以资助战争机器</span>
          <span class="news-item-title-en">Iran’s Military Has Seized the Country’s Oil Wealth to Fund a War Machine</span>
          <span class="news-value-point">💡 对多年公共支出的分析揭示了将领们是如何建立起一座不惜一切代价确保其生存的军械库的</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/045/415.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 22 日消息今日是是二十四节气当中的“冬至”，也是农历当中的重要节气，冬至这天，太阳运行至黄经 270°（冬至点），太阳直射地面的位置到达一年的最南端，太阳几乎直射南回归线（又称为冬至线），阳光对北半球最为倾斜，这也意味着今天是北半球白昼最短的一天。对于南北半球来说：对北回归线或以北而言，日影往北最长者为冬至，日影往北最短者为夏至；对北回归线至赤道之间而言，日影往北最长者为冬至，日影往南最长者为夏至；对南回归线至赤道之间而言，日影往南最长者为冬至，日影往北最长者为夏至；对南回归线或以南而言，日影往南最长者为冬至，日影往南最短者为夏至。冬至日是数九寒天的第一天，俗谚“冬至交九”，从冬至日开始即进入“数九天”，以九天为一九，九九八十一天后遂寒冬过去，称为九九数尽，八十一天期间" data-title="今日冬至：岁首年近，寒冬交九之始" data-date="12-22 00:01" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-22 00:01</span>
          <span class="news-item-title">今日冬至：岁首年近，寒冬交九之始</span>
          <span class="news-value-point">💡 IT之家 12 月 22 日消息今日是是二十四节气当中的“冬至”，也是农历当中的重要节气，冬至这天，太阳运行至黄经 270°（冬至点），太阳直射…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/boxing/news/12040/13626542/edgar-berlanga-will-fight-northern-irelands-unbeaten-connor-coyle-on-january-29-in-las-vegas-live-on-sky-sports" target="_blank" rel="noopener" data-cat="zonghe" data-summary="埃德加·伯兰加将于1月29日星期五在拉斯维加斯与来自德里的不败拳手康纳·科伊尔对战，比赛将在Sky Sports上直播。" data-title="Berlanga to fight Northern Ireland&#39;s Coyle on January 29 live on Sky" data-date="12-22 00:00" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-22 00:00</span>
          <span class="news-item-title">1月29日，伯兰加将与北爱尔兰的科伊尔对战，比赛将在天空体育频道直播</span>
          <span class="news-item-title-en">Berlanga to fight Northern Ireland's Coyle on January 29 live on Sky</span>
          <span class="news-value-point">💡 埃德加·伯兰加将于1月29日星期五在拉斯维加斯与来自德里的不败拳手康纳·科伊尔对战，比赛将在Sky Sports上直播</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/nfl/news/12040/13626467/fernando-mendoza-did-the-nfls-bambi-just-spark-a-new-era-for-the-las-vegas-raiders" target="_blank" rel="noopener" data-cat="zonghe" data-summary="费尔南多·门多萨一直在奔跑。一直跑。一直跑。他正朝着达阵区奔去，也正朝着一个新的绰号奔去。" data-title="Did the NFL&#39;s &#39;Bambi&#39; just spark new era in Vegas?" data-date="12-22 00:00" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-22 00:00</span>
          <span class="news-item-title">NFL的“小鹿斑比”是否刚刚在拉斯维加斯开启了新时代？</span>
          <span class="news-item-title-en">Did the NFL's 'Bambi' just spark new era in Vegas?</span>
          <span class="news-value-point">💡 费尔南多·门多萨一直在奔跑</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/cricket/news/12040/13626547/ben-stokes-named-captain-of-kolkata-knight-riders-for-2027-season-following-bidding-war-at-ipl-auction" target="_blank" rel="noopener" data-cat="zonghe" data-summary="本·斯托克斯（Ben Stokes）已被任命为2027年印度板球超级联赛（IPL）赛季的加尔各答骑士队队长。" data-title="Stokes named Kolkata Knight Riders captain for 2027 IPL season" data-date="12-21 23:58" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-21 23:58</span>
          <span class="news-item-title">斯托克斯被任命为 2027 年印度板球超级联赛（IPL）赛季加尔各答骑士队的队长</span>
          <span class="news-item-title-en">Stokes named Kolkata Knight Riders captain for 2027 IPL season</span>
          <span class="news-value-point">💡 本·斯托克斯（Ben Stokes）已被任命为2027年印度板球超级联赛（IPL）赛季的加尔各答骑士队队长</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/21/arts/music/frankie-valli-songs.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="这位歌手的高亢假音和宽广音域，无论是与“四季乐队”合作还是以独唱形式演出，都使他成为20世纪60年代和70年代美国流行音乐、摇滚乐和灵魂乐的标志性声音之一。" data-title="Frankie Valli’s 6 Essential Songs, From ‘Sherry’ to ‘Grease’" data-date="12-21 23:49" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-21 23:49</span>
          <span class="news-item-title">弗兰基·瓦利的6首必听歌曲，从《Sherry》到《Grease》</span>
          <span class="news-item-title-en">Frankie Valli’s 6 Essential Songs, From ‘Sherry’ to ‘Grease’</span>
          <span class="news-value-point">💡 这位歌手的高亢假音和宽广音域，无论是与“四季乐队”合作还是以独唱形式演出，都使他成为20世纪60年代和70年代美国流行音乐、摇滚乐和灵魂乐的标志…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/tech/1060167/microsoft-xbox-elite-3-controller-gamepad-leak-customizable-faceplate" target="_blank" rel="noopener" data-cat="zonghe" data-summary="微软即将推出的Xbox Elite 3手柄的最新泄露信息显示，这款手柄提供了一种轻松的自定义方式。“未经授权分享微软计划的可靠消息来源”向Windows Central分享了Elite 3的三张渲染图，展示了这款具有多项功能的控制器。" data-title="More Xbox Elite 3 controller leaks reveal customizable faceplates" data-date="12-21 23:45" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-21 23:45</span>
          <span class="news-item-title">更多 Xbox Elite 3 手柄的泄露信息显示其具有可定制前面板</span>
          <span class="news-item-title-en">More Xbox Elite 3 controller leaks reveal customizable faceplates</span>
          <span class="news-value-point">💡 微软即将推出的Xbox Elite 3手柄的最新泄露信息显示，这款手柄提供了一种轻松的自定义方式</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/gadgets/1060151/airpods-max-2-apple-pixel-watch-pc-amd-cpu-ram-deal-sale" target="_blank" rel="noopener" data-cat="zonghe" data-summary="是时候完成您的节日购物了，无论您是想为他人选购一些心仪的礼物，还是想在优惠到期前为自己抢购心仪好物。对于那些深入苹果生态系统的人来说，AirPods Max 2是" data-title="The AirPods Max 2 are still down to their lowest price" data-date="12-21 23:42" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-21 23:42</span>
          <span class="news-item-title">AirPods Max 2仍处于历史最低价</span>
          <span class="news-item-title-en">The AirPods Max 2 are still down to their lowest price</span>
          <span class="news-value-point">💡 是时候完成您的节日购物了，无论您是想为他人选购一些心仪的礼物，还是想在优惠到期前为自己抢购心仪好物</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/21/movies/notable-movies-2026-spider-man-backrooms.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="从大片（《奥德赛》和《蜘蛛侠：崭新的一天》）到小众佳作（《邀请》），这些电影在我们的新闻编辑室专家投票中名列前茅。" data-title="The Most Notable Movies of 2026: ‘The Odyssey,’ ‘Backrooms’ and More" data-date="12-21 23:39" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-21 23:39</span>
          <span class="news-item-title">2026年最值得关注的电影：《奥德赛》、《后室》等</span>
          <span class="news-item-title-en">The Most Notable Movies of 2026: ‘The Odyssey,’ ‘Backrooms’ and More</span>
          <span class="news-value-point">💡 从大片（《奥德赛》和《蜘蛛侠：崭新的一天》）到小众佳作（《邀请》），这些电影在我们的新闻编辑室专家投票中名列前茅</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/045/413.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 21 日消息，据澳门日报今天报道，澳门轻轨首批逾 80 条多元电子支付闸机今起投运，覆盖全线车站。IT之家从原报道获悉，这些新闸机除了支持单程票、澳门通等本地支付方式外，还兼容内地常用的乘车码（含微信、支付宝、云闪付）和“全国交通一卡通”（交通联合），配合区域融合发展，让澳门居民及访澳旅客可享受更便捷的搭乘体验。现阶段新旧闸机将同步使用，保留部分旧闸机，顾及部分人已习惯原有支付方式。待澳门轻轨东线（澳氹东线）开通时，会全部更换为新闸机。届时现有轻轨通卡不会继续沿用，将会推出新卡替代旧卡，计划 2027 年分阶段为市民完成换卡工作。此外，澳门轻轨还同步启用全新自助售票机，提供电子支付购票服务，以提升购票效率。" data-title="澳门轻轨上线首批新闸机，新增支付宝 / 微信等乘车码、全国交通一卡通" data-date="12-21 23:34" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-21 23:34</span>
          <span class="news-item-title">澳门轻轨上线首批新闸机，新增支付宝 / 微信等乘车码、全国交通一卡通</span>
          <span class="news-value-point">💡 IT之家 12 月 21 日消息，据澳门日报今天报道，澳门轻轨首批逾 80 条多元电子支付闸机今起投运，覆盖全线车站</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-21/10752653.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="深冬时节，吉林延边大地银装素裹，广袤林海雪原尽显北国冬日韵味。12月18日至19日，“开局之年看中国·冰雪微笑曲线——共赴大冬会青春之约”网络主题宣传活动采访团沿延边一线走访，自龙井琵岩山温泉古村落启程，途经和龙老里克，抵达安图长白山雪岭。一路踏雪前行，能够清晰感受到当地冰雪旅游的全新变化。" data-title="冰雪微笑曲线丨林海踏雪行 多元体验擦亮冰雪名片" data-date="12-21 23:25" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-21 23:25</span>
          <span class="news-item-title">冰雪微笑曲线丨林海踏雪行 多元体验擦亮冰雪名片</span>
          <span class="news-value-point">💡 深冬时节，吉林延边大地银装素裹，广袤林海雪原尽显北国冬日韵味</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/045/411.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 21 日消息，代码发掘者 pdfu 今日在 X 平台发文称，苹果正在测试 iOS 系统的新版“照片”应用程序，让用户更轻松地浏览成千上万张照片。据介绍，新版“照片”应用首次将新旧照片的排序方式改为倒序，新照片将显示在图库顶端（IT之家注：此前是底端），从上到下排序，导航栏随之移动到屏幕顶部。同时，新版“照片”将部分二级菜单的筛选功能，改为直接显示在菜单栏，让用户更快地筛选图片。例如以前想查看编辑过的照片至少得点三次，如今只需点一次。在 iPhone Duo 上，新照片 App 还能显示更多筛选选项，用户无需滚动列表就能找到。" data-title="曝苹果重新设计 iOS“照片”应用：新照片移至屏幕顶部、筛选操作大幅简化" data-date="12-21 23:23" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-21 23:23</span>
          <span class="news-item-title">曝苹果重新设计 iOS“照片”应用：新照片移至屏幕顶部、筛选操作大幅简化</span>
          <span class="news-value-point">💡 IT之家 12 月 21 日消息，代码发掘者 pdfu 今日在 X 平台发文称，苹果正在测试 iOS 系统的新版“照片”应用程序，让用户更轻松地…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-21/10752651.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="央视网消息：12月22日，我们将迎来冬至节气。冬至大如年，无论地域南北，人们都用丰富多彩的活动迎接冬至。在浙江宁波，传承数百年的非遗民俗、琳琅满目的美食集市，吸引了众多市民游客，一起体验浓浓的冬至韵味。" data-title="各地用多彩民俗、熟悉味道迎接冬至 祈愿冬日安康、岁岁平安" data-date="12-21 23:14" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-21 23:14</span>
          <span class="news-item-title">各地用多彩民俗、熟悉味道迎接冬至 祈愿冬日安康、岁岁平安</span>
          <span class="news-value-point">💡 央视网消息：12月22日，我们将迎来冬至节气</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/podcast/1059554/decoder-mailbag-ai-backlash-bill-gates-cloudflare-jensen-huang-openai-anthropic" target="_blank" rel="noopener" data-cat="zonghe" data-summary="本次访谈内容在篇幅和清晰度方面进行了少量编辑。Greg Ott：大家好，欢迎收看《解码器》，这是Nilay Patel主持的关于重大想法和其他问题的节目。我是Greg Ott，本节目的监制，当然还有我们的……Nick Statt。" data-title="Nilay Patel answers your questions about Bill Gates, Elon Musk, and AI" data-date="12-21 23:00" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-21 23:00</span>
          <span class="news-item-title">Nilay Patel回答您关于比尔·盖茨、埃隆·马斯克和人工智能的问题</span>
          <span class="news-item-title-en">Nilay Patel answers your questions about Bill Gates, Elon Musk, and AI</span>
          <span class="news-value-point">💡 本次访谈内容在篇幅和清晰度方面进行了少量编辑</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-22 01:02（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
