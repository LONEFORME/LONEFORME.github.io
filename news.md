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
      <span>2026-11-30 00:26 抓取更新</span>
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
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×13 · BBC×10</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.chinanews.com.cn/gn/2026/11-29/10739782.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京11月29日电 (记者 马帅莎)据中国载人航天工程办公室消息，北京时间11月29日23时42分，神舟二十三号载人飞船与空间站组合体成功分离。" data-title="神舟二十三号载人飞船顺利撤离空间站组合体" data-date="11-29 23:52" data-source="中国新闻网">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
        <span class="hero-featured-date">🕒 11-29 23:52</span>
      </div>
      <h2 class="hero-featured-title">神舟二十三号载人飞船顺利撤离空间站组合体</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://techcrunch.com/2026/11/29/rocket-an-indian-rival-to-lovable-and-replit-is-shutting-down/" target="_blank" rel="noopener" data-cat="keji" data-summary="Backed by Accel and Salesforce Ventures, Rocket says it was left with just months of runway after investors canceled a planned funding round." data-title="Rocket, an Indian rival to Lovable and Replit, is shutting down" data-date="11-29 23:36" data-source="TechCrunch">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
      </div>
      <p class="hero-sub-title">Rocket, an Indian rival to Lovable and Replit, is shutting down</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/football/sunderland-vs-tottenham-hotspur/report/559563" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="James Maddison&#39;s double, including a goal directly from a corner, gave Tottenham a 2-0 win at 10-man Sunderland to leave the Black Cats in the relegation zone." data-title="Maddison scores direct from a corner as Spurs win at 10" data-date="11-30 00:00" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">Maddison scores direct from a corner as Spurs win at 10</p>
    </a>
    <a class="hero-sub-card" href="https://www.theverge.com/science/1045688/iran-starlink-war" target="_blank" rel="noopener" data-cat="zonghe" data-summary="According to The Washington Post, Iran used Starlink satellites to aid in strikes on American military bases across the Middle East during the early days of the war with the US. The incident reportedly &quot;enraged&quot; CEO Elon Musk, and SpaceX imposed strict identity-verification requirements to try to rein in abuse of the Starlink system. Those […]" data-title="Iran reportedly used Starlink in war with US" data-date="11-30 00:07" data-source="The Verge">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-theverge">🌐 The Verge</span>
      </div>
      <p class="hero-sub-title">Iran reportedly used Starlink in war with US</p>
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
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/11-29/10739782.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京11月29日电 (记者 马帅莎)据中国载人航天工程办公室消息，北京时间11月29日23时42分，神舟二十三号载人飞船与空间站组合体成功分离。" data-title="神舟二十三号载人飞船顺利撤离空间站组合体" data-date="11-29 23:52" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-29 23:52</span>
          <span class="news-item-title">神舟二十三号载人飞船顺利撤离空间站组合体</span>
          <span class="news-value-point">💡 中新网北京11月29日电 (记者 马帅莎)据中国载人航天工程办公室消息，北京时间11月29日23时42分，神舟二十三号载人飞船与空间站组合体成功…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/11/29/world/europe/spain-election-what-to-know.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="在执政八年后，西班牙左翼总理佩德罗·桑切斯（Pedro Sánchez）正面临着来自保守派和极右翼阵营的强有力挑战。" data-title="Spain’s Far Right Could Break Through in Elections on Sunday: What to Know" data-date="11-29 23:47" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">11-29 23:47</span>
          <span class="news-item-title">西班牙极右翼政党可能在周日的选举中取得突破：你需要了解的要点</span>
          <span class="news-item-title-en">Spain’s Far Right Could Break Through in Elections on Sunday: What to Know</span>
          <span class="news-value-point">💡 在执政八年后，西班牙左翼总理佩德罗·桑切斯（Pedro Sánchez）正面临着来自保守派和极右翼阵营的强有力挑战</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/11-29/10739779.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="伊拉克最高司法委员会当地时间11月29日发表声明称，伊拉克卡尔赫刑事法院以加入极端组织“伊斯兰国”的罪名，判处该组织7名法国籍成员终身监禁，另外两名法国籍成员被判处15年监禁。" data-title="伊拉克判处7名法国籍“伊斯兰国”成员终身监禁" data-date="11-29 22:59" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-29 22:59</span>
          <span class="news-item-title">伊拉克判处7名法国籍“伊斯兰国”成员终身监禁</span>
          <span class="news-value-point">💡 伊拉克最高司法委员会当地时间11月29日发表声明称，伊拉克卡尔赫刑事法院以加入极端组织“伊斯兰国”的罪名，判处该组织7名法国籍成员终身监禁，另外…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/11-29/10739757.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京11月29日电 (刘梦青)“美国和中国是朋友，希望我们能建立更深厚的友谊。”美国杜立特突袭者协会荣誉队员、董事马修·科尔曼29日在北京接受中新社记者采访时表示，希望以“杜立特情谊”为纽带，推动两国人民相知相亲。" data-title="美国杜立特突袭者协会董事：冀以“杜立特情谊”为纽带促美中友谊" data-date="11-29 21:21" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-29 21:21</span>
          <span class="news-item-title">美国杜立特突袭者协会董事：冀以“杜立特情谊”为纽带促美中友谊</span>
          <span class="news-value-point">💡 中新社北京11月29日电 (刘梦青)“美国和中国是朋友，希望我们能建立更深厚的友谊</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/11-29/10739750.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="定格两个瞬间，读懂一堂大课。" data-title="良法善治·回响｜把法律交给人民" data-date="11-29 21:19" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-29 21:19</span>
          <span class="news-item-title">良法善治·回响｜把法律交给人民</span>
          <span class="news-value-point">💡 定格两个瞬间，读懂一堂大课</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/11-29/10739751.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网昆明11月29日电 (记者 陈静 缪超)中共云南省委十二届一次全会29日在昆明举行。会议选举莫高义为省委书记，刘奇凡、刘洪建为省委副书记。" data-title="新一届云南省委领导班子选举产生 莫高义当选省委书记" data-date="11-29 21:10" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-29 21:10</span>
          <span class="news-item-title">新一届云南省委领导班子选举产生 莫高义当选省委书记</span>
          <span class="news-value-point">💡 中新网昆明11月29日电 (记者 陈静 缪超)中共云南省委十二届一次全会29日在昆明举行</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/11-29/10739737.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网金华11月29日电(董易鑫)时间回到约一万年前，浙江金华浦江的先民尝试种稻。" data-title="从一粒稻米起，如何讲述万年前的浙江？" data-date="11-29 20:48" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-29 20:48</span>
          <span class="news-item-title">从一粒稻米起，如何讲述万年前的浙江？</span>
          <span class="news-value-point">💡 中新网金华11月29日电(董易鑫)时间回到约一万年前，浙江金华浦江的先民尝试种稻</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/11-29/10739734.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京11月29日电 (记者 孙自法)中国青少年科技教育工作者协会11月29日向媒体发布信息说，2026中国青少年科技教育工作者协会年会暨科技教育成果展览28日在深圳开幕，作为该协会首个五年规划，《中国青少年科技教育工作者协会“十五五”发展规划(2026—2030年)》在开幕式上发布，迎接智能时代，提出“赋能成长、点燃梦想”的核心理念。" data-title="迎接智能时代 中国青少年科技教育工作者协会发布首个五年规划" data-date="11-29 20:34" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-29 20:34</span>
          <span class="news-item-title">迎接智能时代 中国青少年科技教育工作者协会发布首个五年规划</span>
          <span class="news-value-point">💡 中新网北京11月29日电 (记者 孙自法)中国青少年科技教育工作者协会11月29日向媒体发布信息说，2026中国青少年科技教育工作者协会年会暨科…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/11-29/10739731.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="11月29日下午，中国共产党河北省第十一届委员会在石家庄举行第一次全体会议。" data-title="罗文当选河北省委书记" data-date="11-29 20:28" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-29 20:28</span>
          <span class="news-item-title">罗文当选河北省委书记</span>
          <span class="news-value-point">💡 11月29日下午，中国共产党河北省第十一届委员会在石家庄举行第一次全体会议</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/11-29/10739723.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京11月29日电 (记者 曾玥)北京师范大学中国文化国际传播研究院第17届年会暨“文明的多元共生与互鉴发展”学术论坛近日在北京开幕。近百名来自中、美、法、德、意等国的专家学者齐聚一堂，围绕文化主体性、文明交流史等命题展开研讨，探讨不同文明在平等对话中相互理解、共同发展的路径。" data-title="聚焦文明互鉴，中外学者共探平等对话与共同发展之道" data-date="11-29 20:03" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-29 20:03</span>
          <span class="news-item-title">聚焦文明互鉴，中外学者共探平等对话与共同发展之道</span>
          <span class="news-value-point">💡 中新网北京11月29日电 (记者 曾玥)北京师范大学中国文化国际传播研究院第17届年会暨“文明的多元共生与互鉴发展”学术论坛近日在北京开幕</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/11-29/10739703.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社广东揭阳11月29日电 (记者 陈建新)11月23日至29日，以全国人大常委会委员、全国台联会长郑建闽为调研组组长的台湾省第十四届全国人大代表团，深入广州、东莞、汕头、潮州、揭阳等地，围绕推进粤台融合发展、台胞台青共享粤港澳大湾区发展机遇及促进两岸文化交流等展开调研。" data-title="台湾省全国人大代表赴广东调研：以湾区机遇促两岸融合发展" data-date="11-29 19:55" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-29 19:55</span>
          <span class="news-item-title">台湾省全国人大代表赴广东调研：以湾区机遇促两岸融合发展</span>
          <span class="news-value-point">💡 中新社广东揭阳11月29日电 (记者 陈建新)11月23日至29日，以全国人大常委会委员、全国台联会长郑建闽为调研组组长的台湾省第十四届全国人大…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/11-29/10739710.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网11月29日电 综合《基辅独立报》《乌克兰真理报》等乌媒29日报道，乌克兰总统泽连斯基当天在接受采访时表示，乌方愿意沿军事接触线停火，并转向与俄罗斯进行外交谈判。他表示，这是一种非常重大的妥协，但乌克兰已准备好。" data-title="泽连斯基：乌方愿沿当前战线停火并与俄方谈判" data-date="11-29 19:10" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-29 19:10</span>
          <span class="news-item-title">泽连斯基：乌方愿沿当前战线停火并与俄方谈判</span>
          <span class="news-value-point">💡 中新网11月29日电 综合《基辅独立报》《乌克兰真理报》等乌媒29日报道，乌克兰总统泽连斯基当天在接受采访时表示，乌方愿意沿军事接触线停火，并转…</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cmwy4lkq7jq7o/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="shizheng" data-summary="台湾开票夜反复唱出十六字全名。“王妃天崩开局穿越整顿霸凌者佀广洋”在桃园一选区何以拿下最高票。寻找她及其他素人参政的小商人又是谁？为何二战二胜？" data-title="台湾地方选举：16字全名“王妃”如何高票当选桃园市议员？" data-date="11-29 18:46" data-source="BBC">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">11-29 18:46</span>
          <span class="news-item-title">台湾地方选举：16字全名“王妃”如何高票当选桃园市议员？</span>
          <span class="news-value-point">💡 台湾开票夜反复唱出十六字全名</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cqr7g0k8ek4no/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="shizheng" data-summary="最受瞩目的台北市长选战中，争取连任的国民党候选人蒋万安胜出。但民进党候选人沈伯洋创下民进党近两届在台北最佳成绩。他在选战中掀起的“洋流”效应，有助扩大民进党支持基础，带动其他县市选情。" data-title="台湾“九合一”选举结果分析：蒋万安连任、绿营翻转六县市、各党备战2028" data-date="11-29 18:39" data-source="BBC">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">11-29 18:39</span>
          <span class="news-item-title">台湾“九合一”选举结果分析：蒋万安连任、绿营翻转六县市、各党备战2028</span>
          <span class="news-value-point">💡 最受瞩目的台北市长选战中，争取连任的国民党候选人蒋万安胜出</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/11-29/10739689.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网11月29日电 据巴基斯坦媒体报道，巴基斯坦三军新闻局当地时间29日发表声明称，巴基斯坦陆军28日为即将前往沙特阿拉伯的部队举行欢送仪式。巴基斯坦国防部长阿西夫、沙特阿拉伯驻巴基斯坦大使等出席仪式。" data-title="巴基斯坦宣布：向沙特阿拉伯派遣部队" data-date="11-29 18:25" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-29 18:25</span>
          <span class="news-item-title">巴基斯坦宣布：向沙特阿拉伯派遣部队</span>
          <span class="news-value-point">💡 中新网11月29日电 据巴基斯坦媒体报道，巴基斯坦三军新闻局当地时间29日发表声明称，巴基斯坦陆军28日为即将前往沙特阿拉伯的部队举行欢送仪式</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://techcrunch.com/2026/11/29/rocket-an-indian-rival-to-lovable-and-replit-is-shutting-down/" target="_blank" rel="noopener" data-cat="keji" data-summary="Backed by Accel and Salesforce Ventures, Rocket says it was left with just months of runway after investors canceled a planned funding round." data-title="Rocket, an Indian rival to Lovable and Replit, is shutting down" data-date="11-29 23:36" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">11-29 23:36</span>
          <span class="news-item-title">Rocket, an Indian rival to Lovable and Replit, is shutting down</span>
          <span class="news-value-point">💡 Backed by Accel and Salesforce Ventures, Rocket says it was left with ju…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/034/243.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 11 月 29 日消息，据科技媒体 Tom&#39;s Hardware 昨天报道，玩家 CKx 最近在 itch.io 平台上架了《RAM Altman》游戏。你将在游戏中扮演 OpenAI CEO 萨姆 · 奥尔特曼的恶搞形象，挨家挨户偷走内存，目标是提高 RAM Altman 每个季度的业绩。据介绍，这款游戏采用等距视角和像素美术风格，如果玩家被汽车撞到，就会掉落一部分内存，这些内存可能会被加入工会的地精偷走。这款游戏还藏着许多小彩蛋和恶搞内容。例如玩家可以打开一台笔记本电脑、阅读服务条款并诱导用户同意捐出自己的内存，或者关掉智能冰箱上的广告、将所有受害者的照片上传到云端。IT之家从原报道获悉，这款游戏的作者 CKx 承认自己在创作中使用了生成式 AI，甚至连游戏说明也采用了诙谐的写" data-title="OpenAI CEO 奥尔特曼被玩家恶搞进游戏：挨家挨户“偷”内存" data-date="11-29 23:03" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">11-29 23:03</span>
          <span class="news-item-title">OpenAI CEO 奥尔特曼被玩家恶搞进游戏：挨家挨户“偷”内存</span>
          <span class="news-value-point">💡 IT之家 11 月 29 日消息，据科技媒体 Tom's Hardware 昨天报道，玩家 CKx 最近在 itch.io 平台上架了《RAM …</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/034/242.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 11 月 29 日消息，据科技媒体 ComputerBase 今天报道，数据挖掘者 Tex2 近日从《GTA6》的配置文件中提取出信息，揭示 Rockstar 如何为 PS5、PS5 Pro、XSX、XSS 四台主机调整游戏画面设置，以及 PS5 Pro 额外的图形性能究竟用在哪些地方。据报道，PS5 Pro 版《GTA6》的纹理、植被和水体模拟画质等级，均与普通版 PS5 和 Xbox Series X 版相同。R 星主要将 PS5 Pro 多出来的 GPU 性能用于光线追踪。除全局光照之外，该机的包围体层次结构（BVH）质量也比其他主机高出一个等级，这种数据结构能够加快光追过程中，对光线可能击中物体的搜索速度。IT之家附 Tex2 曝光《GTA6》各主机画质设置详情如下：设置项" data-title="《GTA6》各大主机画质详情曝光：PS5 Pro 独占两项光追，XSS NPC 密度最低" data-date="11-29 22:54" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">11-29 22:54</span>
          <span class="news-item-title">《GTA6》各大主机画质详情曝光：PS5 Pro 独占两项光追，XSS NPC 密度最低</span>
          <span class="news-value-point">💡 IT之家 11 月 29 日消息，据科技媒体 ComputerBase 今天报道，数据挖掘者 Tex2 近日从《GTA6》的配置文件中提取出信息…</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/11/513767.html" target="_blank" rel="noopener" data-cat="keji" data-summary="辍学并加入AI实验室" data-title="o1之父劝优秀学生抓紧辍学，“等毕业再来搞AI就晚了！”" data-date="11-29 22:27" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">11-29 22:27</span>
          <span class="news-item-title">o1之父劝优秀学生抓紧辍学，“等毕业再来搞AI就晚了！”</span>
          <span class="news-value-point">💡 辍学并加入AI实验室</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/034/240.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 11 月 29 日消息，据韩媒 Money Today 今天报道，三星电机拒绝某全球科技巨头提出的零部件降价要求。受人工智能行业需求旺盛影响，MLCC（IT之家注：多层陶瓷电容器）供应能力持续收紧。零部件供应商在与全球科技巨头的价格谈判中占据上风，这种局面十分罕见。据报道，有观点认为，三星电机与该巨头在价格谈判中掌握主动权，属公司成立以来首次。三星电机内部认为，如果该公司不愿意提高采购价格，那么专门为其分配产能就没有实际意义。此次谈判的导火索是内存价格大幅上涨带来的成本压力。随着内存成本上升，制造商面临的生产成本负担不断加重。如今各大 IT 企业普遍开始尝试压低非内存零部件的采购价格，弥补内存涨价带来的影响。但三星电机仍然拒绝这家科技巨头的压价要求，主要得益于其对大客户的交易依赖度" data-title="曝三星电机首次拒绝某全球科技巨头压价要求，MLCC 供应收紧成谈判筹码" data-date="11-29 22:27" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">11-29 22:27</span>
          <span class="news-item-title">曝三星电机首次拒绝某全球科技巨头压价要求，MLCC 供应收紧成谈判筹码</span>
          <span class="news-value-point">💡 IT之家 11 月 29 日消息，据韩媒 Money Today 今天报道，三星电机拒绝某全球科技巨头提出的零部件降价要求</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/11/513753.html" target="_blank" rel="noopener" data-cat="keji" data-summary="无需Agent！Manifold AI流形空间登顶RoboDojo主榜，物理AI开始创造生产力" data-title="无需Agent！Manifold AI流形空间登顶RoboDojo主榜，物理AI开始创造生产力" data-date="11-29 22:27" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">11-29 22:27</span>
          <span class="news-item-title">无需Agent！Manifold AI流形空间登顶RoboDojo主榜，物理AI开始创造生产力</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/gpus/melting-rtx-5090-cable-sets-off-users-air-quality-monitor-alarm-due-to-hazardous-airborne-particles-alarm-came-too-late-to-save-the-gpu-but-potentially-prevented-a-house-fire" target="_blank" rel="noopener" data-cat="keji" data-summary="A PC DIYer&#39;s indoor air quality monitor alarm alerted them of their melting GPU power cables." data-title="Melting RTX 5090 cable sets off user’s air quality monitor alarm due to ‘hazardous airborne particles’" data-date="11-29 22:18" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">11-29 22:18</span>
          <span class="news-item-title">Melting RTX 5090 cable sets off user’s air quality monitor alarm due to ‘hazardous airborne particles’</span>
          <span class="news-value-point">💡 A PC DIYer's indoor air quality monitor alarm alerted them of their melt…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/gift-guides-seasonal-sales/the-cheapest-cyber-monday-deals-on-ram-ssds-cpus-and-gpus-the-lowest-price-on-chips-storage-and-ddr4-and-ddr5-memory-weve-found" target="_blank" rel="noopener" data-cat="keji" data-summary="If you&#39;re trying to buy PC parts on Cyber Monday, these are all the cheapest deals that we&#39;ve found on SSDs, RAM, GPUs, and CPUs." data-title="The cheapest Cyber Monday deals on RAM, SSDs, CPUs, and GPUs" data-date="11-29 21:33" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">11-29 21:33</span>
          <span class="news-item-title">The cheapest Cyber Monday deals on RAM, SSDs, CPUs, and GPUs</span>
          <span class="news-value-point">💡 If you're trying to buy PC parts on Cyber Monday, these are all the chea…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/gpu-drivers/bilibili-creator-proves-gigabyte-gpu-rgb-effects-cause-gaming-performance-drops-gigabyte-china-allegedly-told-investigators-it-fired-the-entire-gcc-team" target="_blank" rel="noopener" data-cat="keji" data-summary="An Nvidia Game Ready Driver Update caused the GCC app to introduce stutters to the rhythm of its RGB display." data-title="Bilibili creator proves Gigabyte GPU RGB effects cause gaming performance drops" data-date="11-29 21:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">11-29 21:00</span>
          <span class="news-item-title">Bilibili creator proves Gigabyte GPU RGB effects cause gaming performance drops</span>
          <span class="news-value-point">💡 An Nvidia Game Ready Driver Update caused the GCC app to introduce stutt…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/data-centers/ai-data-centers-are-moving-into-downtown-skyscrapers-developers-propose-11-to-13-story-urban-towers-despite-heavy-floor-retrofits-and-electrical-grid-strain" target="_blank" rel="noopener" data-cat="keji" data-summary="Putting data centers in skyscrapers looks like a good idea, but they come with more challenges and constraints compared to what sprawling sites face." data-title="AI data centers are moving into downtown skyscrapers" data-date="11-29 20:50" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">11-29 20:50</span>
          <span class="news-item-title">AI data centers are moving into downtown skyscrapers</span>
          <span class="news-value-point">💡 Putting data centers in skyscrapers looks like a good idea, but they com…</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/11/513721.html" target="_blank" rel="noopener" data-cat="keji" data-summary="腾讯AI赛马：WorkBuddy已立" data-title="腾讯AI赛马：WorkBuddy已立" data-date="11-29 14:48" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">11-29 14:48</span>
          <span class="news-item-title">腾讯AI赛马：WorkBuddy已立</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/11/513695.html" target="_blank" rel="noopener" data-cat="keji" data-summary="“AI股神”167页内部信曝光：A社之外，皆为输家" data-title="“AI股神”167页内部信曝光：A社之外，皆为输家" data-date="11-29 14:37" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">11-29 14:37</span>
          <span class="news-item-title">“AI股神”167页内部信曝光：A社之外，皆为输家</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/11/513654.html" target="_blank" rel="noopener" data-cat="keji" data-summary="机器人也有“三折叠”了！明年量产进家庭" data-title="机器人也有“三折叠”了！明年量产进家庭" data-date="11-29 12:53" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">11-29 12:53</span>
          <span class="news-item-title">机器人也有“三折叠”了！明年量产进家庭</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/11/513627.html" target="_blank" rel="noopener" data-cat="keji" data-summary="怕是要被Claude给搅黄了" data-title="审稿人匿名的时代结束了！Claude一句话就能找出谁是谁" data-date="11-29 12:20" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">11-29 12:20</span>
          <span class="news-item-title">审稿人匿名的时代结束了！Claude一句话就能找出谁是谁</span>
          <span class="news-value-point">💡 怕是要被Claude给搅黄了</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/11/513611.html" target="_blank" rel="noopener" data-cat="keji" data-summary="马斯克：亟需反内鬼机制" data-title="刚刚，A社否认“投毒AI研究”：恩…Claude有时会犯错" data-date="11-29 11:30" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">11-29 11:30</span>
          <span class="news-item-title">刚刚，A社否认“投毒AI研究”：恩…Claude有时会犯错</span>
          <span class="news-value-point">💡 马斯克：亟需反内鬼机制</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.skysports.com/football/sunderland-vs-tottenham-hotspur/report/559563" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="James Maddison&#39;s double, including a goal directly from a corner, gave Tottenham a 2-0 win at 10-man Sunderland to leave the Black Cats in the relegation zone." data-title="Maddison scores direct from a corner as Spurs win at 10" data-date="11-30 00:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">11-30 00:00</span>
          <span class="news-item-title">Maddison scores direct from a corner as Spurs win at 10</span>
          <span class="news-value-point">💡 James Maddison's double, including a goal directly from a corner, gave T…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/fulham-vs-bournemouth/report/559558" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Bournemouth&#39;s incredible winning run extended to 11 games in all competitions as Marco Rose&#39;s inspired substitutions led them to a 2-1 win over Fulham." data-title="Ruthless Bournemouth make it 11 in a row with Fulham victory" data-date="11-30 00:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">11-30 00:00</span>
          <span class="news-item-title">Ruthless Bournemouth make it 11 in a row with Fulham victory</span>
          <span class="news-value-point">💡 Bournemouth's incredible winning run extended to 11 games in all competi…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/brighton-and-hove-albion-vs-newcastle-united/report/559555" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="High-flying Brighton suffered a second successive Premier League defeat as Harvey Barnes’ early penalty earned Newcastle a 1-0 success at the Amex Stadium." data-title="Brighton beaten again as Newcastle secure big win for Jaissle" data-date="11-30 00:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">11-30 00:00</span>
          <span class="news-item-title">Brighton beaten again as Newcastle secure big win for Jaissle</span>
          <span class="news-value-point">💡 High-flying Brighton suffered a second successive Premier League defeat …</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cmvg2r22dpg1o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Kiernan Dewsbury-Hall was Everton&#39;s shining light again but will make an appearance for England?" data-title="Dewsbury-Hall is Everton&#39;s jewel - but will he ever play for England?" data-date="11-29 23:43" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">11-29 23:43</span>
          <span class="news-item-title">Dewsbury-Hall is Everton's jewel - but will he ever play for England?</span>
          <span class="news-value-point">💡 Kiernan Dewsbury-Hall was Everton's shining light again but will make an…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/arsenal-vs-manchester-city/live/559554" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Raya starts but Rice out for Arsenal against Man City LIVE!" data-title="Raya starts but Rice out for Arsenal against Man City LIVE!" data-date="11-29 22:40" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">11-29 22:40</span>
          <span class="news-item-title">Raya starts but Rice out for Arsenal against Man City LIVE!</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/everton-vs-liverpool/report/559557" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Liverpool had their recent winning momentum halted by rivals Everton in a lively 1-1 draw at the Hill Dickinson Stadium." data-title="Liverpool held by Everton in lively derby as Szoboszlai scores stunner" data-date="11-29 22:15" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">11-29 22:15</span>
          <span class="news-item-title">Liverpool held by Everton in lively derby as Szoboszlai scores stunner</span>
          <span class="news-value-point">💡 Liverpool had their recent winning momentum halted by rivals Everton in …</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cv62pzkpdklgo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="How Everton and Liverpool&#39;s players rated in their Premier League match" data-title="Who had a game to forget? - player ratings for Everton v Liverpool" data-date="11-29 21:53" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">11-29 21:53</span>
          <span class="news-item-title">Who had a game to forget? - player ratings for Everton v Liverpool</span>
          <span class="news-value-point">💡 How Everton and Liverpool's players rated in their Premier League match</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/crystal-palace-vs-hull-city/live/559556" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Palace stay bottom despite late fight back in defeat vs Hull LIVE!" data-title="Palace stay bottom despite late fight back in defeat vs Hull LIVE!" data-date="11-29 20:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">11-29 20:30</span>
          <span class="news-item-title">Palace stay bottom despite late fight back in defeat vs Hull LIVE!</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/ck9q8yj9893do?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="阿森纳和曼城将在争冠大战中狭路相逢，但这场比赛最终可能毫无意义。" data-title="Arsenal v Man City: The title showdown that probably doesn&#39;t matter" data-date="11-29 14:25" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">11-29 14:25</span>
          <span class="news-item-title">阿森纳对曼城：可能无关紧要的冠军争夺战</span>
          <span class="news-item-title-en">Arsenal v Man City: The title showdown that probably doesn't matter</span>
          <span class="news-value-point">💡 阿森纳和曼城将在争冠大战中狭路相逢，但这场比赛最终可能毫无意义</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cmn4k7vdqx4vo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="随着进攻终于火力全开，利物浦的后防也显得更加稳固，安多尼·伊拉奥拉让球迷们重拾信心。正好赶上德比日。" data-title="Derby day arrives as Liverpool find belief again with Iraola" data-date="11-29 14:08" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">11-29 14:08</span>
          <span class="news-item-title">德比日即将到来，利物浦在伊拉奥拉的带领下重拾信心</span>
          <span class="news-item-title-en">Derby day arrives as Liverpool find belief again with Iraola</span>
          <span class="news-value-point">💡 随着进攻终于火力全开，利物浦的后防也显得更加稳固，安多尼·伊拉奥拉让球迷们重拾信心</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13617797/manchester-united-get-worse-by-the-week-is-this-rock-bottom-or-can-new-levels-of-low-be-found-in-the-perils-of-the-premier-league-relegation-scrap" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="毛里西奥·波切蒂诺对这一切还很陌生。这不是他的错。但有人可能会说，从5月初到上周六，约书亚·齐尔克泽一直没有在英超联赛中首发，是有原因的。他不太行。" data-title="How much worse can it possibly get for Man Utd?" data-date="11-29 06:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">11-29 06:30</span>
          <span class="news-item-title">曼联的情况还能糟糕到什么地步？</span>
          <span class="news-item-title-en">How much worse can it possibly get for Man Utd?</span>
          <span class="news-value-point">💡 毛里西奥·波切蒂诺对这一切还很陌生</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/videos/ckj05yl2lzgmo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Manchester United lose back-to-back league games by four goals after being thumped by Brentford in Mauricio Pochettino&#39;s first Premier League game in charge at Old Trafford." data-title="Pochettino&#39;s Man Utd in crisis after Brentford battering" data-date="11-29 04:00" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">11-29 04:00</span>
          <span class="news-item-title">Pochettino's Man Utd in crisis after Brentford battering</span>
          <span class="news-value-point">💡 Manchester United lose back-to-back league games by four goals after bei…</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/videos/cq5y1pn7j72ro?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Sean Longstaff scores two goals and sets up another as Leeds United cruises past Coventry City to boost their hopes of playing European football next season." data-title="Longstaff scores twice as Leeds stay in hunt for Europe" data-date="11-29 04:00" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">11-29 04:00</span>
          <span class="news-item-title">Longstaff scores twice as Leeds stay in hunt for Europe</span>
          <span class="news-value-point">💡 Sean Longstaff scores two goals and sets up another as Leeds United crui…</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/videos/c65y1ee1qzx7o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Ipswich hold Aston Villa to a draw in their Premier League clash, leaving the Tractor Boys six games without a win while Villa have yet to take victory in seven." data-title="Ipswich and Villa extend winless runs with draw" data-date="11-29 04:00" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">11-29 04:00</span>
          <span class="news-item-title">Ipswich and Villa extend winless runs with draw</span>
          <span class="news-value-point">💡 Ipswich hold Aston Villa to a draw in their Premier League clash, leavin…</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cq62pz0ew2kno?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="毛里西奥·波切蒂诺在担任曼联主教练后遭遇了噩梦般的开局，三场比赛失球 10 个。俱乐部有办法摆脱这种困境吗？" data-title="A defence fit for relegation - no Man Utd honeymoon for Pochettino" data-date="11-29 03:36" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">11-29 03:36</span>
          <span class="news-item-title">防守水平堪称降级球队——波切蒂诺在曼联没有蜜月期</span>
          <span class="news-item-title-en">A defence fit for relegation - no Man Utd honeymoon for Pochettino</span>
          <span class="news-value-point">💡 毛里西奥·波切蒂诺在担任曼联主教练后遭遇了噩梦般的开局，三场比赛失球 10 个</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.theverge.com/science/1045688/iran-starlink-war" target="_blank" rel="noopener" data-cat="zonghe" data-summary="According to The Washington Post, Iran used Starlink satellites to aid in strikes on American military bases across the Middle East during the early days of the war with the US. The incident reportedly &quot;enraged&quot; CEO Elon Musk, and SpaceX imposed strict identity-verification requirements to try to rein in abuse of the Starlink system. Those […]" data-title="Iran reportedly used Starlink in war with US" data-date="11-30 00:07" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">11-30 00:07</span>
          <span class="news-item-title">Iran reportedly used Starlink in war with US</span>
          <span class="news-value-point">💡 According to The Washington Post, Iran used Starlink satellites to aid i…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/monitors/gaming-monitors/best-gaming-monitor-deals-oled-discount" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Save big with one of these great Cyber Monday monitor deals. We’re hard at work updating this list with the best deals across all your favorite big tech retailers." data-title="Best Cyber Monday gaming monitor deals 2026" data-date="11-30 00:04" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">11-30 00:04</span>
          <span class="news-item-title">Best Cyber Monday gaming monitor deals 2026</span>
          <span class="news-value-point">💡 Save big with one of these great Cyber Monday monitor deals. We’re hard …</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/11/28/arts/music/mike-love-dead.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="他是乐队紧密和声的重要组成部分，为经典歌曲撰写了歌词，但因多次起诉乐队成员而招致粉丝的愤怒。" data-title="Mike Love, Polarizing and Litigious Beach Boys Singer, Dies at 85" data-date="11-30 00:03" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">11-30 00:03</span>
          <span class="news-item-title">备受争议且官司缠身的“海滩男孩”乐队歌手迈克·洛夫去世，享年85岁</span>
          <span class="news-item-title-en">Mike Love, Polarizing and Litigious Beach Boys Singer, Dies at 85</span>
          <span class="news-value-point">💡 他是乐队紧密和声的重要组成部分，为经典歌曲撰写了歌词，但因多次起诉乐队成员而招致粉丝的愤怒</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/034/245.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 11 月 30 日消息，据中国载人航天工程办公室消息，北京时间 2026 年 11 月 29 日 23 时 42 分，神舟二十三号载人飞船与空间站组合体成功分离。分离前，航天员在地面人员的配合下，完成了空间站组合体状态设置、实验数据整理下传、留轨物资清理转运等撤离前各项工作，并进行了工作交接和在轨工作经验交流。后续，神舟二十三号载人飞船返回舱将在地面指令控制下择机再入返回，航天员张志远、黎家盈、穆罕默德 · 齐尚 · 阿里即将返回地球家园。综合IT之家此前报道，11 月 28 日，神舟二十三号和神舟二十四号航天员进行交接仪式，移交了中国空间站的钥匙。根据任务计划安排，首名外籍航天员穆罕默德 · 齐尚 · 阿里将乘坐神舟二十三号飞船返回，航天员朱杨柱将留轨完成一年期在轨驻留试验，与指" data-title="神舟二十三号载人飞船顺利撤离空间站组合体" data-date="11-30 00:02" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">11-30 00:02</span>
          <span class="news-item-title">神舟二十三号载人飞船顺利撤离空间站组合体</span>
          <span class="news-value-point">💡 IT之家 11 月 30 日消息，据中国载人航天工程办公室消息，北京时间 2026 年 11 月 29 日 23 时 42 分，神舟二十三号载人…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/led-embedded-credit-cards-light-up-when-you-tap-an-nfc-reader-samples-of-these-led-infused-bank-cards-will-be-shown-at-trustech-in-paris-this-week" target="_blank" rel="noopener" data-cat="zonghe" data-summary="AUSTRIACARD is making payment cards with LEDs powered by NFC terminals using Infineon&#39;s SECORA Pay solutions." data-title="LED-embedded credit cards light up when you tap an NFC reader" data-date="11-29 23:35" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">11-29 23:35</span>
          <span class="news-item-title">LED-embedded credit cards light up when you tap an NFC reader</span>
          <span class="news-value-point">💡 AUSTRIACARD is making payment cards with LEDs powered by NFC terminals u…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/034/244.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 11 月 29 日消息，据游戏媒体 GamesRadar 今天报道，《上古卷轴 6：哨兵》游戏已在 B 社内部开发很长一段时间。如今该工作室总监陶德 · 霍华德表示，他们对这款游戏的开发进展感到满意。IT之家从原报道获悉，陶德表示：“我们每天都在开发这款游戏。这是目前工作的重心。工作室的大多数成员都在参与其中。…… 我们正在以非常好的速度完成大量开发工作，每天都会实际游玩它。”本月早些时候，B 社终于公布了《上古卷轴 6》的副标题“哨兵”，并暗示游戏以落锤省为背景。陶德补充道：“我们很早以前就已经确定，游戏的背景设定在落锤省，也确定了游戏的整体方向、主题和故事。我们始终从世界观入手：玩家将探索怎样的世界？游戏整体会呈现怎样的基调？我们目前的进度符合原定计划，对游戏目前呈现出来的样子" data-title="B 社陶德称《上古卷轴 6：哨兵》开发已达到工作室预定进度，落锤省设定坐实" data-date="11-29 23:16" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">11-29 23:16</span>
          <span class="news-item-title">B 社陶德称《上古卷轴 6：哨兵》开发已达到工作室预定进度，落锤省设定坐实</span>
          <span class="news-value-point">💡 IT之家 11 月 29 日消息，据游戏媒体 GamesRadar 今天报道，《上古卷轴 6：哨兵》游戏已在 B 社内部开发很长一段时间</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/gadgets/1045423/best-early-cyber-monday-2026-deals-tech-gadgets-gift-ideas" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Cyber Monday is just around the corner, giving you one last chance to save big on our favorite goods and gear before the holidays. We’ve been monitoring the deal landscape since Black Friday kicked off in earnest, and the good news is that not much has changed since then. Many of the best deals are […]" data-title="The best Cyber Monday deals you can already shop" data-date="11-29 23:14" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">11-29 23:14</span>
          <span class="news-item-title">The best Cyber Monday deals you can already shop</span>
          <span class="news-value-point">💡 Cyber Monday is just around the corner, giving you one last chance to sa…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/11/29/arts/music/mike-love-brian-wilson-beach-boys.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="In the band’s real and mythologized history, Love was antagonist to Brian Wilson’s damaged hero. He was also an essential ingredient in the Beach Boys’ success." data-title="Mike Love Hated (and Relished) Being the Beach Boys’ ‘Villain’" data-date="11-29 23:10" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">11-29 23:10</span>
          <span class="news-item-title">Mike Love Hated (and Relished) Being the Beach Boys’ ‘Villain’</span>
          <span class="news-value-point">💡 In the band’s real and mythologized history, Love was antagonist to Bria…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/11-29/10739781.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="为了躲避监管，骗子不再只诱导线上转账，而是哄骗受害人购买黄金，并把黄金藏在奶粉罐里寄出。近日，湖北武汉一名女子就遭遇了这样的骗局。" data-title="奶粉罐里藏了120克黄金寄出去？警惕诈骗新套路！" data-date="11-29 23:02" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-29 23:02</span>
          <span class="news-item-title">奶粉罐里藏了120克黄金寄出去？警惕诈骗新套路！</span>
          <span class="news-value-point">💡 为了躲避监管，骗子不再只诱导线上转账，而是哄骗受害人购买黄金，并把黄金藏在奶粉罐里寄出</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/cricket/news/12040/13617965/england-captain-harry-brook-leaves-australia-with-different-feelings-to-ashes-in-january-as-side-seal-t20-series-win" target="_blank" rel="noopener" data-cat="zonghe" data-summary="The last time Harry Brook left Sydney, he did so in scandal." data-title="&#39;Mature&#39; Brook goes from scandal to smiles in Sydney" data-date="11-29 23:00" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">11-29 23:00</span>
          <span class="news-item-title">'Mature' Brook goes from scandal to smiles in Sydney</span>
          <span class="news-value-point">💡 The last time Harry Brook left Sydney, he did so in scandal.</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/rugby-union/scotland-vs-argentina/report/111704" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Scotland ended their Nations Championship campaign in disappointing fashion, as they were outplayed and outscored 34-26 by Argentina at Allianz Stadium Twickenham on Sunday." data-title="Poor Scotland beaten by Argentina in Nations Championship at Twickenham" data-date="11-29 23:00" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">11-29 23:00</span>
          <span class="news-item-title">Poor Scotland beaten by Argentina in Nations Championship at Twickenham</span>
          <span class="news-value-point">💡 Scotland ended their Nations Championship campaign in disappointing fash…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/gadgets/1043912/best-smart-home-deals-black-friday" target="_blank" rel="noopener" data-cat="zonghe" data-summary="If you were in too much of a post-turkey haze to snap up some of the best smart home deals this weekend, I have good news: most of them are still going through Cyber Monday. Smart home is one of the best categories to shop around Black Friday/Cyber Monday, as this is traditionally when robot […]" data-title="The best Cyber Monday deals on our favorite smart home gear" data-date="11-29 22:50" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">11-29 22:50</span>
          <span class="news-item-title">The best Cyber Monday deals on our favorite smart home gear</span>
          <span class="news-value-point">💡 If you were in too much of a post-turkey haze to snap up some of the bes…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/034/241.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 11 月 29 日消息，阿里 Qoder 今日宣布，Qoder IDE V1.42 更新后，Qoder 移动端现在也可以远程遥控 IDE 里的任务了。离开电脑后，手机上随时能看进度、点确认、追加指令，也可以新建或停掉任务。IT之家注：Qoder IDE 是阿里巴巴推出的 AI 编程 IDE，为 Qoder 产品矩阵的组成部分。据介绍，之前 Qoder IDE 的移动端远程控制只做在 Quest 视窗里。Quest 视窗下线后，这项功能也就跟着下线了。这次 V1.42 把移动端远程控制重新加回 Qoder IDE。把 Qoder IDE 升级到 V1.42、Qoder Mobile 升级到 1.48.0 及以上（目前仅支持 iOS），在 IDE“设置 &gt; 移动端”里打开远程控制和保持" data-title="阿里 Qoder IDE V1.42 手机远程控制回归：手机能看进度、点确认、追加指令，目前仅支持 iOS" data-date="11-29 22:48" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">11-29 22:48</span>
          <span class="news-item-title">阿里 Qoder IDE V1.42 手机远程控制回归：手机能看进度、点确认、追加指令，目前仅支持 iOS</span>
          <span class="news-value-point">💡 IT之家 11 月 29 日消息，阿里 Qoder 今日宣布，Qoder IDE V1.42 更新后，Qoder 移动端现在也可以远程遥控 ID…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/034/239.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 11 月 29 日消息，中国计算机学会（CCF）宣布，CCF 计算机博物馆（CCM）今日在浙江东阳横店正式开馆。博物馆占地约 120 亩，建筑面积约 6 万平方米，是目前全球规模最大的计算机专题博物馆。IT之家获悉，计算机博物馆首创性提出了历史馆（相当于美国计算机历史博物馆 CHM）、科普馆（相当于计算机科学中心）、未来馆（相当于计算机主题乐园）三馆合一的思路。历史馆位于博物馆最下层，展陈面积约 6000 平方米，以人类计算科学技术史上的伟大发现和发明为主线，按时间线分为元计算时代、主机计算时代、网络计算机时代、移动计算与万物互联时代、计算 + 与计算未来五大展区，突出展示世界计算机发展史特别是中国计算机发展史的成就。科普馆以生活化场景和互动展项普及计算机知识，未来馆以沉浸式体验为" data-title="全球规模最大：CCF 计算机博物馆在横店正式开馆，建筑面积约 6 万平方米" data-date="11-29 22:23" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">11-29 22:23</span>
          <span class="news-item-title">全球规模最大：CCF 计算机博物馆在横店正式开馆，建筑面积约 6 万平方米</span>
          <span class="news-value-point">💡 IT之家 11 月 29 日消息，中国计算机学会（CCF）宣布，CCF 计算机博物馆（CCM）今日在浙江东阳横店正式开馆</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/gadgets/1045326/outin-fino-portable-espresso-grinder-cyber-monday-2026" target="_blank" rel="noopener" data-cat="zonghe" data-summary="After more than a decade of covering tech events fueled by crappy hotel coffee, last year I finally said “Enough of this.” I seriously considered shipping a whole espresso machine to my hotel in Vegas for CES until I came to my senses and found something more practical: travel espresso gear. At the heart of […]" data-title="The tech blogger’s portable espresso grinder of choice is on sale" data-date="11-29 22:15" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">11-29 22:15</span>
          <span class="news-item-title">The tech blogger’s portable espresso grinder of choice is on sale</span>
          <span class="news-value-point">💡 After more than a decade of covering tech events fueled by crappy hotel …</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-11-30 00:26（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
