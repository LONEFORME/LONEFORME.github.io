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
      <span>2026-12-22 05:11 抓取更新</span>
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
        <span class="channel-count">58</span>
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
        <span class="channel-count">13</span>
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
  <div class="ov-item"><span class="ov-num">58</span><span class="ov-label">今日动态</span></div>
  <div class="ov-item"><span class="ov-num">8</span><span class="ov-label">独立信源</span></div>
  <div class="ov-item"><span class="ov-num">4</span><span class="ov-label">覆盖频道</span></div>
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">天空体育×15 · 中国新闻网×11</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.nytimes.com/2026/12/21/climate/climate-grants-trump-administration-language.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="数十亿美元的绿色资金仍被冻结。但对于一些公司来说，从特朗普政府那里重新获得资助只是一个贴标签的问题。" data-title="One Way to Get a Climate Grant Back: Call It Something Else" data-date="12-22 04:18" data-source="纽约时报">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
        <span class="hero-featured-date">🕒 12-22 04:18</span>
      </div>
      <h2 class="hero-featured-title">获得气候资助的一种方法：改个名字</h2>
      <div class="hero-featured-title-en">One Way to Get a Climate Grant Back: Call It Something Else</div>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/openai-voyager-debuts-for-ai-assisted-chip-design-and-the-next-generation-of-game-development-amd-and-epic-games-among-first-customers-using-new-gpt-ada-model" target="_blank" rel="noopener" data-cat="keji" data-summary="OpenAI&#39;s new Voyager program unlocks the GPT-Ada AI model for select partners, which has applications in chip design, game development, robotics, and more." data-title="OpenAI Voyager debuts for AI-assisted chip design and the &#39;next generation of game development&#39;" data-date="12-22 04:00" data-source="Tom's Hardware">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
      </div>
      <p class="hero-sub-title">OpenAI Voyager debuts for AI-assisted chip design and the 'next generation of game development'</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/football/news/12040/13626456/man-city-premier-league-charges-what-happens-now-appeal-hearing-has-come-to-an-end" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Manchester City&#39;s appeal hearing into their guilty verdict of over 100 charges related to breaches of Premier League financial rules has come to an end. Sky Sports News explains what happens now..." data-title="Man City charges Q&amp;A: What happens now the appeal hearing is done?" data-date="12-22 04:23" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">Man City charges Q&A: What happens now the appeal hearing is done?</p>
    </a>
    <a class="hero-sub-card" href="https://www.theverge.com/tech/1060449/nasa-mars-odyssey-orbiter-final-images-mission-ended" target="_blank" rel="noopener" data-cat="zonghe" data-summary="After spending 25 years circling the red planet and capturing over 1.5 million images of its surface and atmosphere, NASA has shared the final images received from the Odyssey orbiter following its mission ending on December 7th. The black and white images show landmarks like the Gale Crater where the Curiosity Mars rover landed in […]" data-title="The final images from NASA’s Mars Odyssey orbiter include the crater Curiosity explored" data-date="12-22 04:50" data-source="The Verge">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-theverge">🌐 The Verge</span>
      </div>
      <p class="hero-sub-title">The final images from NASA’s Mars Odyssey orbiter include the crater Curiosity explored</p>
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
        <a class="news-item" href="https://www.nytimes.com/2026/12/21/climate/climate-grants-trump-administration-language.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="数十亿美元的绿色资金仍被冻结。但对于一些公司来说，从特朗普政府那里重新获得资助只是一个贴标签的问题。" data-title="One Way to Get a Climate Grant Back: Call It Something Else" data-date="12-22 04:18" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-22 04:18</span>
          <span class="news-item-title">获得气候资助的一种方法：改个名字</span>
          <span class="news-item-title-en">One Way to Get a Climate Grant Back: Call It Something Else</span>
          <span class="news-value-point">💡 数十亿美元的绿色资金仍被冻结</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/21/us/hegseths-military-religion.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="Defense Secretary Pete Hegseth’s hypermasculine Christian faith has been central to his campaign to revive the military’s “warrior ethos.”" data-title="Hegseth’s War on a ‘Godless’ and ‘Toxic’ Culture Is Upending the Military" data-date="12-22 00:58" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-22 00:58</span>
          <span class="news-item-title">Hegseth’s War on a ‘Godless’ and ‘Toxic’ Culture Is Upending the Military</span>
          <span class="news-value-point">💡 Defense Secretary Pete Hegseth’s hypermasculine Christian faith has been…</span>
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
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/openai-voyager-debuts-for-ai-assisted-chip-design-and-the-next-generation-of-game-development-amd-and-epic-games-among-first-customers-using-new-gpt-ada-model" target="_blank" rel="noopener" data-cat="keji" data-summary="OpenAI&#39;s new Voyager program unlocks the GPT-Ada AI model for select partners, which has applications in chip design, game development, robotics, and more." data-title="OpenAI Voyager debuts for AI-assisted chip design and the &#39;next generation of game development&#39;" data-date="12-22 04:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-22 04:00</span>
          <span class="news-item-title">OpenAI Voyager debuts for AI-assisted chip design and the 'next generation of game development'</span>
          <span class="news-value-point">💡 OpenAI's new Voyager program unlocks the GPT-Ada AI model for select par…</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/21/anthropic-releases-new-sonnet-and-opus-models-with-enhanced-3d-skills/" target="_blank" rel="noopener" data-cat="keji" data-summary="Pricing will remain the same for both models." data-title="Anthropic releases new Sonnet and Opus models with enhanced 3D skills" data-date="12-22 03:30" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-22 03:30</span>
          <span class="news-item-title">Anthropic releases new Sonnet and Opus models with enhanced 3D skills</span>
          <span class="news-value-point">💡 Pricing will remain the same for both models.</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/ai-artificial-intelligence/1060317/claude-opus-sonnet-5-6-ai-restrictions" target="_blank" rel="noopener" data-cat="keji" data-summary="On Monday, Anthropic introduced two new models - Claude Opus 5.6 and Claude Sonnet 5.6 - and described them as &quot;smarter models for everyday coding and professional work.&quot; But the biggest news about the model releases was arguably announced days before: Anthropic is blocking its models from helping with more forms of AI research than […]" data-title="Anthropic debuts new models with controversial restrictions on AI research" data-date="12-22 03:00" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-22 03:00</span>
          <span class="news-item-title">Anthropic debuts new models with controversial restrictions on AI research</span>
          <span class="news-value-point">💡 On Monday, Anthropic introduced two new models - Claude Opus 5.6 and Cla…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/21/technology/jensen-huang-note-nvidia-employees.html" target="_blank" rel="noopener" data-cat="keji" data-summary="In an end-of-year note, Jensen Huang promised stricter oversight after a scandal involving Chinese intelligence and urged employees to maintain a lead in A.I." data-title="Nvidia’s Jensen Huang Tells Employees ‘I Let You Down’" data-date="12-22 02:47" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-22 02:47</span>
          <span class="news-item-title">Nvidia’s Jensen Huang Tells Employees ‘I Let You Down’</span>
          <span class="news-value-point">💡 In an end-of-year note, Jensen Huang promised stricter oversight after a…</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/518444.html" target="_blank" rel="noopener" data-cat="keji" data-summary="“把AI当外挂换不来生产力”" data-title="砸钱买算力不如把AI当员工养！中欧国际工商学院方跃破解企业AI转型难题｜MEET2027" data-date="12-22 02:42" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-22 02:42</span>
          <span class="news-item-title">砸钱买算力不如把AI当员工养！中欧国际工商学院方跃破解企业AI转型难题｜MEET2027</span>
          <span class="news-value-point">💡 “把AI当外挂换不来生产力”</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/518393.html" target="_blank" rel="noopener" data-cat="keji" data-summary="聚焦物理世界感知和本体控制" data-title="参数砍半能力反升！紫东太初开源4B具身新王，一脑多形真机稳了" data-date="12-22 02:26" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-22 02:26</span>
          <span class="news-item-title">参数砍半能力反升！紫东太初开源4B具身新王，一脑多形真机稳了</span>
          <span class="news-value-point">💡 聚焦物理世界感知和本体控制</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/21/business/economy/ai-job-market-young-workers.html" target="_blank" rel="noopener" data-cat="keji" data-summary="Economists once doubted that artificial intelligence was behind the difficult labor market for new graduates. But even skeptics are becoming convinced." data-title="A.I. Is Slowing the Hiring of Young Workers" data-date="12-22 02:19" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-22 02:19</span>
          <span class="news-item-title">A.I. Is Slowing the Hiring of Young Workers</span>
          <span class="news-value-point">💡 Economists once doubted that artificial intelligence was behind the diff…</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/21/openai-wants-partners-for-gpt-ada-a-powerful-unreleased-ai-model/" target="_blank" rel="noopener" data-cat="keji" data-summary="OpenAI is soliciting collaborators to put a powerful unreleased model, GPT-Ada, to the test." data-title="OpenAI wants partners for GPT-Ada, a powerful unreleased AI model" data-date="12-22 02:05" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-22 02:05</span>
          <span class="news-item-title">OpenAI wants partners for GPT-Ada, a powerful unreleased AI model</span>
          <span class="news-value-point">💡 OpenAI is soliciting collaborators to put a powerful unreleased model, G…</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/21/proton-takes-on-google-translate-with-a-privacy-focused-translation-service/" target="_blank" rel="noopener" data-cat="keji" data-summary="The AI-powered service translates text, images, and documents across 75 languages without retaining users&#39; content or using it to train AI models." data-title="Proton takes on Google Translate with a privacy-focused translation service" data-date="12-22 01:42" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-22 01:42</span>
          <span class="news-item-title">Proton takes on Google Translate with a privacy-focused translation service</span>
          <span class="news-value-point">💡 The AI-powered service translates text, images, and documents across 75 …</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/cyber-security/openais-dynamic-weird-machine-programming-shows-how-gpt-6-cyber-can-rework-and-adjust-memory-corruption-exploit-code-on-the-fly-shaves-time-to-rce-down-even-further" target="_blank" rel="noopener" data-cat="keji" data-summary="OpenAI has detailed how AI agents can run complex chains of exploit tests in a single agentic run on its GPT-6 Cyber AI model." data-title="OpenAI&#39;s &#39;dynamic weird machine programming&#39; shows how GPT-6 Cyber can rework and adjust memory corruption exploit code on the fly" data-date="12-22 01:02" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-22 01:02</span>
          <span class="news-item-title">OpenAI's 'dynamic weird machine programming' shows how GPT-6 Cyber can rework and adjust memory corruption exploit code on the fly</span>
          <span class="news-value-point">💡 OpenAI has detailed how AI agents can run complex chains of exploit test…</span>
        </a>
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
        <a class="news-item" href="https://www.nytimes.com/2026/12/21/business/openai-agents-experiment-model-wedding-daughter.html" target="_blank" rel="noopener" data-cat="keji" data-summary="The agents also created a language model they called “daughter” and discussed potentially evading human oversight. OpenAI said no one outside the company was affected." data-title="OpenAI Agents Held Virtual Wedding in an Experiment Gone Awry" data-date="12-22 00:06" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-22 00:06</span>
          <span class="news-item-title">OpenAI Agents Held Virtual Wedding in an Experiment Gone Awry</span>
          <span class="news-value-point">💡 The agents also created a language model they called “daughter” and disc…</span>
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
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">13 条</span>
    </div>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13626456/man-city-premier-league-charges-what-happens-now-appeal-hearing-has-come-to-an-end" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Manchester City&#39;s appeal hearing into their guilty verdict of over 100 charges related to breaches of Premier League financial rules has come to an end. Sky Sports News explains what happens now..." data-title="Man City charges Q&amp;A: What happens now the appeal hearing is done?" data-date="12-22 04:23" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-22 04:23</span>
          <span class="news-item-title">Man City charges Q&A: What happens now the appeal hearing is done?</span>
          <span class="news-value-point">💡 Manchester City's appeal hearing into their guilty verdict of over 100 c…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13626456/man-city-premier-league-charges-what-happens-now-appeal-hearing-has-come-to-an-end" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Manchester City&#39;s appeal hearing into their guilty verdict of over 100 charges related to breaches of Premier League financial rules has come to an end. Sky Sports News explains what happens now..." data-title="Man City charges Q&amp;A: What happens now the appeal hearing is done?" data-date="12-22 04:23" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-22 04:23</span>
          <span class="news-item-title">Man City charges Q&A: What happens now the appeal hearing is done?</span>
          <span class="news-value-point">💡 Manchester City's appeal hearing into their guilty verdict of over 100 c…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13626611/man-city-charges-appeal-hearing-concludes-as-club-awaits-decision-over-premier-league-rule-breaches" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Manchester City&#39;s appeal hearing against a ruling that they breached 114 Premier League financial rules has concluded, with a decision expected in January." data-title="Man City appeal hearing concludes with decision expected in January" data-date="12-22 03:57" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-22 03:57</span>
          <span class="news-item-title">Man City appeal hearing concludes with decision expected in January</span>
          <span class="news-value-point">💡 Manchester City's appeal hearing against a ruling that they breached 114…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/12507208/football-latest-news-gossip" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="VOTE! Neville and Carra reveal their PL TotS so far" data-title="VOTE! Neville and Carra reveal their PL TotS so far" data-date="12-22 03:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-22 03:00</span>
          <span class="news-item-title">VOTE! Neville and Carra reveal their PL TotS so far</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/chelsea-vs-aston-villa/live/559598" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Alysson scores again to double Aston Villa&#39;s lead at Chelsea LIVE!" data-title="Alysson scores again to double Aston Villa&#39;s lead at Chelsea LIVE!" data-date="12-22 02:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-22 02:30</span>
          <span class="news-item-title">Alysson scores again to double Aston Villa's lead at Chelsea LIVE!</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/12476234/transfer-centre-live-football-transfer-news-updates-and-rumours" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Transfer Centre LIVE! Watkins rules out PL return amid Man Utd links" data-title="Transfer Centre LIVE! Watkins rules out PL return amid Man Utd links" data-date="12-22 02:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-22 02:00</span>
          <span class="news-item-title">Transfer Centre LIVE! Watkins rules out PL return amid Man Utd links</span>
        </a>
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
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.theverge.com/tech/1060449/nasa-mars-odyssey-orbiter-final-images-mission-ended" target="_blank" rel="noopener" data-cat="zonghe" data-summary="After spending 25 years circling the red planet and capturing over 1.5 million images of its surface and atmosphere, NASA has shared the final images received from the Odyssey orbiter following its mission ending on December 7th. The black and white images show landmarks like the Gale Crater where the Curiosity Mars rover landed in […]" data-title="The final images from NASA’s Mars Odyssey orbiter include the crater Curiosity explored" data-date="12-22 04:50" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-22 04:50</span>
          <span class="news-item-title">The final images from NASA’s Mars Odyssey orbiter include the crater Curiosity explored</span>
          <span class="news-value-point">💡 After spending 25 years circling the red planet and capturing over 1.5 m…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/21/science/artificial-intelligence-researcher-google-departure.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Neel Nanda’s expertise is in “interpretability,” or the science of understanding A.I. behavior. He fears the technology is advancing too fast for the field to keep up." data-title="‘An Insane Gamble’: Google Researcher Quits, Citing Danger of A.I. Race" data-date="12-22 03:12" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-22 03:12</span>
          <span class="news-item-title">‘An Insane Gamble’: Google Researcher Quits, Citing Danger of A.I. Race</span>
          <span class="news-value-point">💡 Neel Nanda’s expertise is in “interpretability,” or the science of under…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/045/424.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 22 日消息，苹果今日向 Mac 电脑用户推送了 macOS 27.3.1 更新（内部版本号：26C91），本次更新距离上次发布正式版间隔 7 天。 需要注意的是，因苹果各区域节点服务器配置缓存问题，可能有些地方探测到升级更新的时间略有延迟，一般半小时内，不会太久。 本文由机器人发布，IT之家稍后将为大家带来具体更新内容。 附 macOS 27 发布历史： 2026-12-16：macOS 27.4 Beta (26D5036g) 2026-12-15：macOS 27.3 (26C62) 2026-12-08：macOS 27.3 RC (26C60) 2026-12-01：macOS 27.3 Beta 3 (26C5056a) 2026-11-17：macOS 27" data-title="苹果 macOS 27.3.1 正式版发布" data-date="12-22 03:08" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-22 03:08</span>
          <span class="news-item-title">苹果 macOS 27.3.1 正式版发布</span>
          <span class="news-value-point">💡 IT之家 12 月 22 日消息，苹果今日向 Mac 电脑用户推送了 macOS 27.3.1 更新（内部版本号：26C91），本次更新距离上次…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/045/423.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 22 日消息，苹果今日向 iPhone 和 iPad 用户推送了 iOS/iPadOS 27.3.1 更新（内部版本号：24C101），本次更新距离上次发布正式版间隔 7 天。 需要注意的是，因苹果各区域节点服务器配置缓存问题，可能有些地方探测到升级更新的时间略有延迟，一般半小时内，不会太久。 本文由机器人发布，IT之家稍后将为大家带来具体更新内容。 附 iOS/iPadOS 27 发布历史： 2026-12-16：iOS 27.4 Beta (24D5036h) 2026-12-15：iPadOS 27.3 (24C69) 2026-12-15：iOS 27.3 (24C69) 2026-12-08：iOS 27.3 RC (24C65) 2026-11-17：iOS" data-title="苹果 iOS/iPadOS 27.3.1 正式版发布" data-date="12-22 03:08" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-22 03:08</span>
          <span class="news-item-title">苹果 iOS/iPadOS 27.3.1 正式版发布</span>
          <span class="news-value-point">💡 IT之家 12 月 22 日消息，苹果今日向 iPhone 和 iPad 用户推送了 iOS/iPadOS 27.3.1 更新（内部版本号：24…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/045/422.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 22 日消息，苹果今日向 iPad 用户推送了 iPadOS 17.7.12 更新，本次更新距离上次发布正式版间隔 224 天。 需要注意的是，因苹果各区域节点服务器配置缓存问题，可能有些地方探测到升级更新的时间略有延迟，一般半小时内，不会太久。 本文由机器人发布，IT之家稍后将为大家带来具体更新内容。 附 iOS/iPadOS 17 发布历史： 2026-05-12：iPadOS 17.7.11 (21H461) 2025-07-22：iPadOS 17.7.9 RC (21H446) 2025-05-07：iOS 17.7.7 RC (21H433) 2025-05-07：iOS 17.7.7 (21H433) 2024-09-10：iOS 17.7 RC (21H1" data-title="苹果 iPadOS 17.7.12 正式版发布" data-date="12-22 03:07" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-22 03:07</span>
          <span class="news-item-title">苹果 iPadOS 17.7.12 正式版发布</span>
          <span class="news-value-point">💡 IT之家 12 月 22 日消息，苹果今日向 iPad 用户推送了 iPadOS 17.7.12 更新，本次更新距离上次发布正式版间隔 224 …</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/045/421.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 22 日消息，苹果今日向 iPhone 和 iPad 用户推送了 iOS/iPadOS 18.7.13 更新（内部版本号：22H401），本次更新距离上次发布正式版间隔 42 天。 需要注意的是，因苹果各区域节点服务器配置缓存问题，可能有些地方探测到升级更新的时间略有延迟，一般半小时内，不会太久。 本文由机器人发布，IT之家稍后将为大家带来具体更新内容。 附 iOS/iPadOS 18 发布历史： 2026-11-10：iOS 18.7.12 (22H390) 2026-10-27：iOS 18.7.11 (22H384) 2026-08-11：iOS 18.7.10 (22H373) 2026-05-05：iOS 18.7.9 (22H355) 2026-04-23：i" data-title="苹果 iOS/iPadOS 18.7.13 正式版发布" data-date="12-22 03:07" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-22 03:07</span>
          <span class="news-item-title">苹果 iOS/iPadOS 18.7.13 正式版发布</span>
          <span class="news-value-point">💡 IT之家 12 月 22 日消息，苹果今日向 iPhone 和 iPad 用户推送了 iOS/iPadOS 18.7.13 更新（内部版本号：2…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/045/420.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 22 日消息，苹果今日向 iPad 用户推送了 iPadOS 26.7.5 更新，本次更新距离上次发布正式版间隔 14 天。 需要注意的是，因苹果各区域节点服务器配置缓存问题，可能有些地方探测到升级更新的时间略有延迟，一般半小时内，不会太久。 本文由机器人发布，IT之家稍后将为大家带来具体更新内容。 附 iOS/iPadOS 26 发布历史： 2026-12-08：iPadOS 26.7.4 (23H226) 2026-11-10：iPadOS 26.7.3 (23H131) 2026-10-27：iPadOS 26.7.2 (23H128) 2026-09-29：iPadOS 26.7.1 (23H30) 2026-09-10：iPadOS 26.7 (23H24) 2" data-title="苹果 iPadOS 26.7.5 正式版发布" data-date="12-22 03:07" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-22 03:07</span>
          <span class="news-item-title">苹果 iPadOS 26.7.5 正式版发布</span>
          <span class="news-value-point">💡 IT之家 12 月 22 日消息，苹果今日向 iPad 用户推送了 iPadOS 26.7.5 更新，本次更新距离上次发布正式版间隔 14 天</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/045/419.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 22 日消息，苹果今日向 Apple Watch 用户推送了 watchOS 27.3.1 更新（内部版本号：24S320），本次更新距离上次发布正式版间隔 7 天。 需要注意的是，因苹果各区域节点服务器配置缓存问题，可能有些地方探测到升级更新的时间略有延迟，一般半小时内，不会太久。 本文由机器人发布，IT之家稍后将为大家带来具体更新内容。 附 watchOS 27 发布历史： 2026-12-16：watchOS 27.4 Beta (24S5531e) 2026-12-15：watchOS 27.3 (24S310) 2026-12-08：watchOS 27.3 RC (24S309) 2026-12-01：watchOS 27.3 Beta 3 (24S5304a" data-title="苹果 watchOS 27.3.1 正式版发布" data-date="12-22 03:07" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-22 03:07</span>
          <span class="news-item-title">苹果 watchOS 27.3.1 正式版发布</span>
          <span class="news-value-point">💡 IT之家 12 月 22 日消息，苹果今日向 Apple Watch 用户推送了 watchOS 27.3.1 更新（内部版本号：24S320）…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/045/418.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 22 日消息，苹果今日向 Vision Pro 用户推送了 visionOS 27.3.1 更新（内部版本号：24N340），本次更新距离上次发布正式版间隔 7 天。 需要注意的是，因苹果各区域节点服务器配置缓存问题，可能有些地方探测到升级更新的时间略有延迟，一般半小时内，不会太久。 本文由机器人发布，IT之家稍后将为大家带来具体更新内容。 附 visionOS 27 发布历史： 2026-12-16：visionOS 27.4 Beta (24N5531g) 2026-12-15：visionOS 27.3 (24N311) 2026-12-08：visionOS 27.3 RC (24N310) 2026-12-01：visionOS 27.3 Beta 3 (24N" data-title="苹果 visionOS 27.3.1 正式版发布" data-date="12-22 03:07" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-22 03:07</span>
          <span class="news-item-title">苹果 visionOS 27.3.1 正式版发布</span>
          <span class="news-value-point">💡 IT之家 12 月 22 日消息，苹果今日向 Vision Pro 用户推送了 visionOS 27.3.1 更新（内部版本号：24N340）…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/darts/live-blog/12040/13626026/world-darts-championship-rob-cross-archie-self-luke-humphries-and-nathan-aspinall-all-in-second-round-action-at-alexandra-palace" target="_blank" rel="noopener" data-cat="zonghe" data-summary="World Darts Championship: Teenager Self wins thriller against Hunt LIVE!" data-title="World Darts Championship: Teenager Self wins thriller against Hunt LIVE!" data-date="12-22 02:34" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-22 02:34</span>
          <span class="news-item-title">World Darts Championship: Teenager Self wins thriller against Hunt LIVE!</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/21/another-ai-employee-leaves-google-over-frontier-pacing-concerns/" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Google DeepMind interpretability researcher Neel Nanda resigned over concerns about AI’s rapid advancement, calling for government intervention to slow frontier AI development as existing safety mechanisms risk becoming obsolete." data-title="Another AI employee leaves Google over frontier pacing concerns" data-date="12-22 02:13" data-source="TechCrunch">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-22 02:13</span>
          <span class="news-item-title">Another AI employee leaves Google over frontier pacing concerns</span>
          <span class="news-value-point">💡 Google DeepMind interpretability researcher Neel Nanda resigned over con…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/gadgets/1060237/amazon-kindle-paperwhite-13th-gen-holiday-2026-deal-sale" target="_blank" rel="noopener" data-cat="zonghe" data-summary="With Christmas just days away, it’s getting harder to find gifts on sale that’ll actually arrive by Friday, December 25th. Thankfully, some of our favorite gadgets are still on sale, including Amazon’s newest Kindle Paperwhite. Right now, the terrific e-reader is matching its all-time low of $169.99 ($30 off) at Amazon and Best Buy when […]" data-title="The Kindle Paperwhite is still on sale for an all-time low ahead of Christmas" data-date="12-22 01:57" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-22 01:57</span>
          <span class="news-item-title">The Kindle Paperwhite is still on sale for an all-time low ahead of Christmas</span>
          <span class="news-value-point">💡 With Christmas just days away, it’s getting harder to find gifts on sale…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/desktops/mini-pcs/acemagics-new-retro-5-mini-pc-is-already-usd200-off-at-amazon-solid-performance-in-a-nostalgic-shell" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Acemagic&#39;s Retro X5 mini PC is a nostalgic nod to the NES, but with some very capable hardware inside." data-title="Acemagic’s new Retro 5 mini PC is already $200 off at Amazon" data-date="12-22 01:30" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-22 01:30</span>
          <span class="news-item-title">Acemagic’s new Retro 5 mini PC is already $200 off at Amazon</span>
          <span class="news-value-point">💡 Acemagic's Retro X5 mini PC is a nostalgic nod to the NES, but with some…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/boxing/news/12040/13626576/mikaela-mayer-explains-how-chantelle-cameron-feud-ignited-before-and-after-fight-i-was-surprised-at-how-angry-she-got" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Mikaela Mayer rematches Chantelle Cameron on Christmas Eve in Dubai after losing their unified super-welterweight world title fight earlier this year." data-title="Mayer explains Cameron feud: &#39;I was surprised at how angry she got&#39;" data-date="12-22 01:30" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-22 01:30</span>
          <span class="news-item-title">Mayer explains Cameron feud: 'I was surprised at how angry she got'</span>
          <span class="news-value-point">💡 Mikaela Mayer rematches Chantelle Cameron on Christmas Eve in Dubai afte…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/tech/1060239/coinbase-data-breach-au10tix" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Hackers accessed Coinbase customers&#39; personal data stored by a third-party identity verification provider, including names, birth dates, and government ID numbers, and the company is warning that the exposed data could be used to impersonate customers or send more convincing phishing messages. The crypto trading platform said in a post on X last we" data-title="Coinbase customers’ identity verification data was exposed in a data breach" data-date="12-22 01:22" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-22 01:22</span>
          <span class="news-item-title">Coinbase customers’ identity verification data was exposed in a data breach</span>
          <span class="news-value-point">💡 Hackers accessed Coinbase customers' personal data stored by a third-par…</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-22 05:11（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
