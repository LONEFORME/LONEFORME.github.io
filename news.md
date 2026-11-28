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
      <span>2026-11-29 00:18 抓取更新</span>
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
        <span class="channel-count">48</span>
      </button>
      <button class="channel-btn" onclick="filterNewsChannel('shizheng', this)">
        <span>🏛️ 时政与国际</span>
        <span class="channel-count">13</span>
      </button>
      <button class="channel-btn" onclick="filterNewsChannel('keji', this)">
        <span>🤖 AI模型 & 芯片算力</span>
        <span class="channel-count">8</span>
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
  <div class="ov-item"><span class="ov-num">48</span><span class="ov-label">今日动态</span></div>
  <div class="ov-item"><span class="ov-num">9</span><span class="ov-label">独立信源</span></div>
  <div class="ov-item"><span class="ov-num">4</span><span class="ov-label">覆盖频道</span></div>
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×12 · 天空体育×11</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.chinanews.com.cn/gn/2026/11-28/10739463.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="记者从水利部了解到，受超强厄尔尼诺影响，当前和今后一个时期，水旱灾害防御面临的气候条件将极为不利。目前，黄河上游内蒙古河段已出现首凌，预计12月上中旬出现首封，都较常年同期偏晚。气温波动变化更容易形成冰塞、冰坝，增加黄河凌汛风险。初步研判，长江流域、太湖流域、松花江流域也存在发生流域性洪水的风险，其他流域也会发生不同程度的洪水。水利部动态滚动研判，强化对极端性洪水、干旱、旱涝急转等的防范应对。" data-title="水利部：强化防范应对极端性水旱灾害" data-date="11-28 22:34" data-source="中国新闻网">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
        <span class="hero-featured-date">🕒 11-28 22:34</span>
      </div>
      <h2 class="hero-featured-title">水利部：强化防范应对极端性水旱灾害</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/banned-nvidia-blackwell-ai-racks-surface-in-china-data-center-tied-to-usd14m-loan-and-alleged-spy-alice-huang" target="_blank" rel="noopener" data-cat="keji" data-summary="英伟达的Blackwell人工智能芯片被安装在一家与疑似间谍Alice Huang有关联的中国数据中心。尽管高性能AI服务器芯片受到出口管制，但情况仍是如此。" data-title="Banned Nvidia Blackwell AI racks surface in China — data center tied to $14M loan and alleged spy Alice Huang" data-date="11-28 23:22" data-source="Tom's Hardware">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
      </div>
      <p class="hero-sub-title">被禁的Nvidia Blackwell AI机架在中国现身——数据中心与1400万美元贷款和涉嫌间谍活动的Alice Huang有关</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/watch/video/13617579/manchester-utd-vs-brentford-paul-merson-reacts-to-both-goals-from-the-visitors" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼联在毛里西奥·波切蒂诺执教老特拉福德的首场比赛中以 0-2 落后，保罗·默森对这两个进球做出了反应。" data-title="&#39;They&#39;re in trouble&#39; - Merse reacts to Brentford&#39;s goals at Man Utd" data-date="11-28 23:37" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">“他们有麻烦了”——默森对布伦特福德在曼联进球的反应</p>
    </a>
    <a class="hero-sub-card" href="https://www.theverge.com/gadgets/1045251/what-verge-readers-bought-black-friday" target="_blank" rel="noopener" data-cat="zonghe" data-summary="到目前为止，我们已经介绍了许多我们认为在黑色星期五期间非常棒的优惠，但读者对其中一些优惠的关注度更高。不出所料，价格是一个主要因素，但对于节日来说，有些人最看重的是新颖性。" data-title="Here’s what other Verge readers bought during Black Friday" data-date="11-29 00:17" data-source="The Verge">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-theverge">🌐 The Verge</span>
      </div>
      <p class="hero-sub-title">以下是其他Verge读者在黑色星期五期间购买的产品</p>
    </a>
  </div>
</div>
<div class="news-grid">
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🏛️</span>
      <span class="news-category-title">时政要闻 & 国际动态</span>
      <span class="news-category-count">13 条</span>
    </div>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/11-28/10739463.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="记者从水利部了解到，受超强厄尔尼诺影响，当前和今后一个时期，水旱灾害防御面临的气候条件将极为不利。目前，黄河上游内蒙古河段已出现首凌，预计12月上中旬出现首封，都较常年同期偏晚。气温波动变化更容易形成冰塞、冰坝，增加黄河凌汛风险。初步研判，长江流域、太湖流域、松花江流域也存在发生流域性洪水的风险，其他流域也会发生不同程度的洪水。水利部动态滚动研判，强化对极端性洪水、干旱、旱涝急转等的防范应对。" data-title="水利部：强化防范应对极端性水旱灾害" data-date="11-28 22:34" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-28 22:34</span>
          <span class="news-item-title">水利部：强化防范应对极端性水旱灾害</span>
          <span class="news-value-point">💡 记者从水利部了解到，受超强厄尔尼诺影响，当前和今后一个时期，水旱灾害防御面临的气候条件将极为不利</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/11-28/10739450.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网昆明11月28日电 (记者 缪超 陈静)初冬的云南，暖阳洒满群山。正在昆明召开的云南省第十二次党代会，解锁了云岭大地团结和睦幸福新图景。" data-title="从“临居”到“邻居”：“旅居云南”有了新内涵" data-date="11-28 22:05" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-28 22:05</span>
          <span class="news-item-title">从“临居”到“邻居”：“旅居云南”有了新内涵</span>
          <span class="news-value-point">💡 中新网昆明11月28日电 (记者 缪超 陈静)初冬的云南，暖阳洒满群山</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/11-28/10739449.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网昆明11月28日电 (记者 陈静 缪超)“在善洲林场的日日夜夜，风吹树响，满目青翠，那就是‘绿色低碳的美丽云南’的具体模样。”云南省党代表、杨善洲干部学院副主任周波说。他18岁就跟着杨善洲上大亮山种树，一种就是20年。" data-title="如何“树”立美丽云南新形象" data-date="11-28 22:05" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-28 22:05</span>
          <span class="news-item-title">如何“树”立美丽云南新形象</span>
          <span class="news-value-point">💡 中新网昆明11月28日电 (记者 陈静 缪超)“在善洲林场的日日夜夜，风吹树响，满目青翠，那就是‘绿色低碳的美丽云南’的具体模样</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/11-28/10739447.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="据日本方面消息，日本长崎市27日召开长崎原子弹爆炸资料馆运营审议会，公布了展陈解说文本方案，其中，竟然将有关南京大屠杀的解说文案改为所谓“杀害大量平民和俘虏的南京事件”。" data-title="日本长崎篡改“南京大屠杀”展陈表述引发不满" data-date="11-28 21:57" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-28 21:57</span>
          <span class="news-item-title">日本长崎篡改“南京大屠杀”展陈表述引发不满</span>
          <span class="news-value-point">💡 据日本方面消息，日本长崎市27日召开长崎原子弹爆炸资料馆运营审议会，公布了展陈解说文本方案，其中，竟然将有关南京大屠杀的解说文案改为所谓“杀害大…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/11-28/10739425.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网圭亚那林登11月28日电 (张浩 周树林)由中国铁建承建的圭亚那林登新麦肯锡-维斯马大桥日前正式建成通车。圭亚那总统穆罕默德·阿里、中国驻圭亚那大使杨扬共同出席通车仪式。" data-title="中企承建圭亚那新麦肯锡" data-date="11-28 21:35" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-28 21:35</span>
          <span class="news-item-title">中企承建圭亚那新麦肯锡</span>
          <span class="news-value-point">💡 中新网圭亚那林登11月28日电 (张浩 周树林)由中国铁建承建的圭亚那林登新麦肯锡-维斯马大桥日前正式建成通车</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/11-28/10739444.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网兴安盟11月28日电 题：内蒙古边关民警用坚守筑牢祖国北疆钢铁长城" data-title="内蒙古边关民警用坚守筑牢祖国北疆钢铁长城" data-date="11-28 21:35" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-28 21:35</span>
          <span class="news-item-title">内蒙古边关民警用坚守筑牢祖国北疆钢铁长城</span>
          <span class="news-value-point">💡 中新网兴安盟11月28日电 题：内蒙古边关民警用坚守筑牢祖国北疆钢铁长城</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/11/28/world/europe/ukraine-russia-long-range-strikes.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="旨在切断莫斯科战争机器的燃料、武器和资金供应的运动遭到了特朗普政府的批评。" data-title="Ukraine’s Deep Strikes Grow in Scale and Scope Across Russia and Beyond" data-date="11-28 21:25" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">11-28 21:25</span>
          <span class="news-item-title">乌克兰对俄罗斯境内外实施的深度打击在规模和范围上不断扩大</span>
          <span class="news-item-title-en">Ukraine’s Deep Strikes Grow in Scale and Scope Across Russia and Beyond</span>
          <span class="news-value-point">💡 旨在切断莫斯科战争机器的燃料、武器和资金供应的运动遭到了特朗普政府的批评</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/11-28/10739436.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网天津11月28日电 (记者 周昕)第十届中央文献翻译与研究研讨会28日在天津外国语大学开幕，与会专家学者共同探讨中央文献对外翻译与国际传播。" data-title="中央文献翻译与研究研讨会专家谈：以“译”为桥，融通中外" data-date="11-28 21:23" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-28 21:23</span>
          <span class="news-item-title">中央文献翻译与研究研讨会专家谈：以“译”为桥，融通中外</span>
          <span class="news-value-point">💡 中新网天津11月28日电 (记者 周昕)第十届中央文献翻译与研究研讨会28日在天津外国语大学开幕，与会专家学者共同探讨中央文献对外翻译与国际传播</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/11-28/10739429.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网深圳11月28日电 (记者 王坚 索有为)中国社会科学院副院长、党组成员赵芮28日在深圳表示，当前，亚太合作进入共建“共同体”新阶段，合作的重心正从经贸议题向发展、创新、联通、包容等多维度拓展。" data-title="多部亚太与湾区研究的最新学术成果在深发布" data-date="11-28 21:18" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-28 21:18</span>
          <span class="news-item-title">多部亚太与湾区研究的最新学术成果在深发布</span>
          <span class="news-value-point">💡 中新网深圳11月28日电 (记者 王坚 索有为)中国社会科学院副院长、党组成员赵芮28日在深圳表示，当前，亚太合作进入共建“共同体”新阶段，合作…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/11-28/10739424.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="新华社巴西戈亚尼亚11月28日电 专访｜期待巴中科研合作结出更多硕果——访巴西科学院院长纳德尔" data-title="期待巴中科研合作结出更多硕果" data-date="11-28 21:09" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-28 21:09</span>
          <span class="news-item-title">期待巴中科研合作结出更多硕果</span>
          <span class="news-value-point">💡 新华社巴西戈亚尼亚11月28日电 专访｜期待巴中科研合作结出更多硕果——访巴西科学院院长纳德尔</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/11-28/10739414.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京11月28日电 喀布尔消息：当地时间28日，阿富汗东部库纳尔省一所中学附近发生爆炸，造成至少10人死亡、110余人受伤。" data-title="阿富汗东部一学校附近发生爆炸致10死110伤" data-date="11-28 21:02" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-28 21:02</span>
          <span class="news-item-title">阿富汗东部一学校附近发生爆炸致10死110伤</span>
          <span class="news-value-point">💡 中新社北京11月28日电 喀布尔消息：当地时间28日，阿富汗东部库纳尔省一所中学附近发生爆炸，造成至少10人死亡、110余人受伤</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/11-28/10739368.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网11月28日电 据英国广播公司(BBC)最新报道，阿富汗内政部表示，东部库纳尔省一所中学附近28日发生爆炸，已造成至少10人死亡、110人受伤。" data-title="阿富汗一中学附近爆炸致10死110伤 疑涉及人为疏忽" data-date="11-28 19:57" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-28 19:57</span>
          <span class="news-item-title">阿富汗一中学附近爆炸致10死110伤 疑涉及人为疏忽</span>
          <span class="news-value-point">💡 中新网11月28日电 据英国广播公司(BBC)最新报道，阿富汗内政部表示，东部库纳尔省一所中学附近28日发生爆炸，已造成至少10人死亡、110人…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/11-28/10739304.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网11月28日电 综合报道，日本政府谋求调整核政策等扩军动向持续引发担忧。日媒指出，“无核三原则”绝非一句口号，日本政府应当坚持这一基本国策。另一方面，日本多方批评高市政府推进“再军事化”，警告政府绝不能再次走上错误的道路。" data-title="日本多方呼吁坚持“无核三原则”：绝不能重蹈历史覆辙" data-date="11-28 17:02" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-28 17:02</span>
          <span class="news-item-title">日本多方呼吁坚持“无核三原则”：绝不能重蹈历史覆辙</span>
          <span class="news-value-point">💡 中新网11月28日电 综合报道，日本政府谋求调整核政策等扩军动向持续引发担忧</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">8 条</span>
    </div>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/banned-nvidia-blackwell-ai-racks-surface-in-china-data-center-tied-to-usd14m-loan-and-alleged-spy-alice-huang" target="_blank" rel="noopener" data-cat="keji" data-summary="英伟达的Blackwell人工智能芯片被安装在一家与疑似间谍Alice Huang有关联的中国数据中心。尽管高性能AI服务器芯片受到出口管制，但情况仍是如此。" data-title="Banned Nvidia Blackwell AI racks surface in China — data center tied to $14M loan and alleged spy Alice Huang" data-date="11-28 23:22" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">11-28 23:22</span>
          <span class="news-item-title">被禁的Nvidia Blackwell AI机架在中国现身——数据中心与1400万美元贷款和涉嫌间谍活动的Alice Huang有关</span>
          <span class="news-item-title-en">Banned Nvidia Blackwell AI racks surface in China — data center tied to $14M loan and alleged spy Alice Huang</span>
          <span class="news-value-point">💡 英伟达的Blackwell人工智能芯片被安装在一家与疑似间谍Alice Huang有关联的中国数据中心</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/11/513577.html" target="_blank" rel="noopener" data-cat="keji" data-summary="这可能是有史以来，ROI（投资回报率）最高的个人博客。" data-title="200亿美元…史上最贵AI自媒体" data-date="11-28 22:38" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">11-28 22:38</span>
          <span class="news-item-title">200亿美元…史上最贵AI自媒体</span>
          <span class="news-value-point">💡 这可能是有史以来，ROI（投资回报率）最高的个人博客</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/11/513555.html" target="_blank" rel="noopener" data-cat="keji" data-summary="这两天转投Gemini的有福了！" data-title="谷歌Tibo亲授Gemini 4 Neon内部打开方式！第一步：删光旧规则" data-date="11-28 22:29" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">11-28 22:29</span>
          <span class="news-item-title">谷歌Tibo亲授Gemini 4 Neon内部打开方式！第一步：删光旧规则</span>
          <span class="news-value-point">💡 这两天转投Gemini的有福了</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/11/513535.html" target="_blank" rel="noopener" data-cat="keji" data-summary="国产芯片训千亿大模型，终于有人把施工图纸摊开了" data-title="刚刚，8192张升腾训出285B大模型！权重开源，32页训练手册全公开" data-date="11-28 22:12" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">11-28 22:12</span>
          <span class="news-item-title">刚刚，8192张升腾训出285B大模型！权重开源，32页训练手册全公开</span>
          <span class="news-value-point">💡 国产芯片训千亿大模型，终于有人把施工图纸摊开了</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/11/28/sakana-ais-ceo-says-its-homegrown-models-are-about-more-than-japans-national-security/" target="_blank" rel="noopener" data-cat="keji" data-summary="Sakana AI 致力于通过本土人工智能模型来增强日本的产业竞争力。" data-title="Sakana AI’s CEO says its homegrown models are about more than Japan’s national security" data-date="11-28 22:00" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">11-28 22:00</span>
          <span class="news-item-title">Sakana AI的首席执行官表示，其自主研发的模型不仅仅关系到日本的国家安全</span>
          <span class="news-item-title-en">Sakana AI’s CEO says its homegrown models are about more than Japan’s national security</span>
          <span class="news-value-point">💡 Sakana AI 致力于通过本土人工智能模型来增强日本的产业竞争力</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/caveman-repurposes-old-mining-rig-for-local-ai-pools-72gb-vram-across-mismatched-gpus-pcie-x1-slot-hits-just-10-percent-load-while-running-a-120b-model" target="_blank" rel="noopener" data-cat="keji" data-summary="Caveman 使用挖矿设备来运行本地 AI，发现 PCIe x1 插槽绰绰有余——即使使用多块显卡，链路占用率也仅为 10%。" data-title="Caveman repurposes old mining rig for local AI, pools 72GB VRAM across mismatched GPUs" data-date="11-28 22:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">11-28 22:00</span>
          <span class="news-item-title">Caveman将旧的挖矿设备改造用于本地人工智能，跨不匹配的GPU整合72GB VRAM</span>
          <span class="news-item-title-en">Caveman repurposes old mining rig for local AI, pools 72GB VRAM across mismatched GPUs</span>
          <span class="news-value-point">💡 Caveman 使用挖矿设备来运行本地 AI，发现 PCIe x1 插槽绰绰有余——即使使用多块显卡，链路占用率也仅为 10%</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/034/016.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 11 月 28 日消息，麻辣车评官方微博今日发文称，在 2026 广州车展上，上汽奥迪营销事业部副总经理谢施奇接受媒体采访时表示，上汽奥迪对 Momenta 的要求最高 —— 既要智能，也要安全和操控；R7 因激光雷达、后轮转向、quattro 四驱及从中国场景定义底层架构而差异化。谈到奥迪 E7X 车型，他表示目前新车带 R7 已经能够实现端到端、极限泊车可用；并已申请 L3 路测，法规允许后将首批落地，成为奥迪全球首个 L3 车型，也会是 Momenta 首发的 L3。IT之家注意到，上汽奥迪 AUDI E7X 于今年 5 月上市，全系标配前双叉臂独立悬挂、奥迪助手，可选 6 种高定配色，售价 26.98 万元起。奥迪 AUDI E7X 长宽高为 5049mm/1997mm/1" data-title="上汽奥迪 E7X 将成奥迪全球首个 L3 车型，搭载 Momenta R7 世界模型" data-date="11-28 21:59" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">11-28 21:59</span>
          <span class="news-item-title">上汽奥迪 E7X 将成奥迪全球首个 L3 车型，搭载 Momenta R7 世界模型</span>
          <span class="news-value-point">💡 IT之家 11 月 28 日消息，麻辣车评官方微博今日发文称，在 2026 广州车展上，上汽奥迪营销事业部副总经理谢施奇接受媒体采访时表示，上汽…</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/11/513463.html" target="_blank" rel="noopener" data-cat="keji" data-summary="为了证明黎曼猜想，他已经准备了十几年" data-title="用Claude证明黎曼猜想的90后数学家，收到了致命威胁" data-date="11-28 20:25" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">11-28 20:25</span>
          <span class="news-item-title">用Claude证明黎曼猜想的90后数学家，收到了致命威胁</span>
          <span class="news-value-point">💡 为了证明黎曼猜想，他已经准备了十几年</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">12 条</span>
    </div>
        <a class="news-item" href="https://www.skysports.com/watch/video/13617579/manchester-utd-vs-brentford-paul-merson-reacts-to-both-goals-from-the-visitors" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼联在毛里西奥·波切蒂诺执教老特拉福德的首场比赛中以 0-2 落后，保罗·默森对这两个进球做出了反应。" data-title="&#39;They&#39;re in trouble&#39; - Merse reacts to Brentford&#39;s goals at Man Utd" data-date="11-28 23:37" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">11-28 23:37</span>
          <span class="news-item-title">“他们有麻烦了”——默森对布伦特福德在曼联进球的反应</span>
          <span class="news-item-title-en">'They're in trouble' - Merse reacts to Brentford's goals at Man Utd</span>
          <span class="news-value-point">💡 曼联在毛里西奥·波切蒂诺执教老特拉福德的首场比赛中以 0-2 落后，保罗·默森对这两个进球做出了反应</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/ipswich-town-vs-aston-villa/live/559559" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Emersonn returns in attack for Ipswich vs Aston Villa LIVE!" data-title="Emersonn returns in attack for Ipswich vs Aston Villa LIVE!" data-date="11-28 23:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">11-28 23:00</span>
          <span class="news-item-title">埃默森在伊普斯维奇对阵阿斯顿维拉的比赛中重返进攻阵容，敬请观看直播！</span>
          <span class="news-item-title-en">Emersonn returns in attack for Ipswich vs Aston Villa LIVE!</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13617492/chelsea-must-beat-crystal-palace-but-are-the-players-behind-under-fire-boss-xabi-alonso-asks-paul-merson" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="据天空体育的保罗·默森（Paul Merson）称，水晶宫周三在英超联赛中客场挑战斯坦福桥，这是切尔西很长一段时间以来最重要的一场比赛。" data-title="Merson: Chelsea must beat Palace, but are the players behind Alonso?" data-date="11-28 21:31" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">11-28 21:31</span>
          <span class="news-item-title">默森：切尔西必须击败水晶宫，但球员们是否支持阿隆索？</span>
          <span class="news-item-title-en">Merson: Chelsea must beat Palace, but are the players behind Alonso?</span>
          <span class="news-value-point">💡 据天空体育的保罗·默森（Paul Merson）称，水晶宫周三在英超联赛中客场挑战斯坦福桥，这是切尔西很长一段时间以来最重要的一场比赛</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/manchester-united-vs-brentford/live/559561" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="It&#39;s two! Wilson doubles Brentford lead at Man Utd LIVE!" data-title="It&#39;s two! Wilson doubles Brentford lead at Man Utd LIVE!" data-date="11-28 21:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">11-28 21:00</span>
          <span class="news-item-title">2-0！威尔逊扩大了布伦特福德对曼联的领先优势，正在直播！</span>
          <span class="news-item-title-en">It's two! Wilson doubles Brentford lead at Man Utd LIVE!</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/leeds-united-vs-coventry-city/live/559560" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Longstaff doubles Leeds&#39; lead vs Coventry LIVE!" data-title="Longstaff doubles Leeds&#39; lead vs Coventry LIVE!" data-date="11-28 21:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">11-28 21:00</span>
          <span class="news-item-title">朗斯塔夫梅开二度，利兹联对阵考文垂的领先优势扩大！直播中！</span>
          <span class="news-item-title-en">Longstaff doubles Leeds' lead vs Coventry LIVE!</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cwzd9yj44190o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="科尔·帕尔默的状态下滑反映了切尔西最近的低迷，在球队最近输给利兹联后，他的沮丧显而易见——但他还能重回巅峰吗？" data-title="Will 2024 version of Palmer ever re" data-date="11-28 19:53" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">11-28 19:53</span>
          <span class="news-item-title">2024款帕尔默是否会重新……</span>
          <span class="news-item-title-en">Will 2024 version of Palmer ever re</span>
          <span class="news-value-point">💡 科尔·帕尔默的状态下滑反映了切尔西最近的低迷，在球队最近输给利兹联后，他的沮丧显而易见——但他还能重回巅峰吗</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c6d91j5geepqo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼联行使了队长布鲁诺·费尔南德斯合同中的续约选项，将其合同延长至 2028 年。" data-title="Man Utd trigger Fernandes&#39; one-year contract extension" data-date="11-28 18:28" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">11-28 18:28</span>
          <span class="news-item-title">曼联启动与费尔南德斯续约一年的条款</span>
          <span class="news-item-title-en">Man Utd trigger Fernandes' one-year contract extension</span>
          <span class="news-value-point">💡 曼联行使了队长布鲁诺·费尔南德斯合同中的续约选项，将其合同延长至 2028 年</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cjzx97dz149qo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="英超联赛历史上最出色的任意球专家是谁？BBC体育深入研究了各项数据，并评选出了前10名。" data-title="Ranking the Premier League&#39;s ultimate free" data-date="11-28 16:14" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">11-28 16:14</span>
          <span class="news-item-title">英超联赛终极自由球员排名</span>
          <span class="news-item-title-en">Ranking the Premier League's ultimate free</span>
          <span class="news-value-point">💡 英超联赛历史上最出色的任意球专家是谁</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cm3egnw0y0d0o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="帕斯卡尔·格罗斯表示，他父亲对他练习任意球的“尴尬”反应，在他成为如今布莱顿队球员的过程中起到了重要作用。" data-title="How dad&#39;s embarrassment was making of Gross at Brighton" data-date="11-28 15:25" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">11-28 15:25</span>
          <span class="news-item-title">爸爸的尴尬是如何让格罗斯在布莱顿成名的</span>
          <span class="news-item-title-en">How dad's embarrassment was making of Gross at Brighton</span>
          <span class="news-value-point">💡 帕斯卡尔·格罗斯表示，他父亲对他练习任意球的“尴尬”反应，在他成为如今布莱顿队球员的过程中起到了重要作用</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13617391/xabi-alonso-called-for-chelsea-to-get-back-to-fundamentals-before-slipping-to-new-low-at-nottingham-forest" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="哈维·阿隆索在开球前呼吁他的切尔西队回归基本功，然后眼睁睁地看着他们在与诺丁汉森林的比赛中被对手压制并完败，以 2:3 的惨痛比分落败。" data-title="What went wrong for Alonso&#39;s Chelsea at Forest?" data-date="11-28 07:40" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">11-28 07:40</span>
          <span class="news-item-title">阿隆索执教的切尔西在诺丁汉森林队身上出了什么问题？</span>
          <span class="news-item-title-en">What went wrong for Alonso's Chelsea at Forest?</span>
          <span class="news-value-point">💡 哈维·阿隆索在开球前呼吁他的切尔西队回归基本功，然后眼睁睁地看着他们在与诺丁汉森林的比赛中被对手压制并完败，以 2:3 的惨痛比分落败</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cmwy85xxjgxvo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="摩根·吉布斯-怀特梅开二度，诺丁汉森林在城市球场以 3-2 击败切尔西，这是自 1997 年以来的首次。" data-title="Gibbs-White stars, Fofana struggles - player ratings for Forest v Chelsea" data-date="11-28 05:59" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">11-28 05:59</span>
          <span class="news-item-title">吉布斯-怀特闪耀，福法纳表现不佳——诺丁汉森林对阵切尔西的球员评分</span>
          <span class="news-item-title-en">Gibbs-White stars, Fofana struggles - player ratings for Forest v Chelsea</span>
          <span class="news-value-point">💡 摩根·吉布斯-怀特梅开二度，诺丁汉森林在城市球场以 3-2 击败切尔西，这是自 1997 年以来的首次</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cmqlqeqd4wg5o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在切尔西于英超联赛中不敌诺丁汉森林的比赛中，切尔西后卫韦斯利·福法纳因一次有争议的采访而遭到自家球迷的嘘声。" data-title="&#39;You&#39;re not welcome here&#39; - fans turn on Fofana as Chelsea lose again" data-date="11-28 05:31" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">11-28 05:31</span>
          <span class="news-item-title">“这里不欢迎你”——切尔西再次失利，球迷对福法纳群起而攻之</span>
          <span class="news-item-title-en">'You're not welcome here' - fans turn on Fofana as Chelsea lose again</span>
          <span class="news-value-point">💡 在切尔西于英超联赛中不敌诺丁汉森林的比赛中，切尔西后卫韦斯利·福法纳因一次有争议的采访而遭到自家球迷的嘘声</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.theverge.com/gadgets/1045251/what-verge-readers-bought-black-friday" target="_blank" rel="noopener" data-cat="zonghe" data-summary="到目前为止，我们已经介绍了许多我们认为在黑色星期五期间非常棒的优惠，但读者对其中一些优惠的关注度更高。不出所料，价格是一个主要因素，但对于节日来说，有些人最看重的是新颖性。" data-title="Here’s what other Verge readers bought during Black Friday" data-date="11-29 00:17" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">11-29 00:17</span>
          <span class="news-item-title">以下是其他Verge读者在黑色星期五期间购买的产品</span>
          <span class="news-item-title-en">Here’s what other Verge readers bought during Black Friday</span>
          <span class="news-value-point">💡 到目前为止，我们已经介绍了许多我们认为在黑色星期五期间非常棒的优惠，但读者对其中一些优惠的关注度更高</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/tech/1045256/indian-police-reportedly-turn-water-cannons-on-protesters-outside-meta-offices" target="_blank" rel="noopener" data-cat="zonghe" data-summary="据路透社报道，印度哈里亚纳邦的警察对聚集在Meta办公室外、来自反对党国大党的抗议者使用了高压水枪。这些抗议活动只是该党青年团体的最新行动，该团体指责Meta向……屈服。" data-title="Police reportedly turn water cannons on protesters outside Meta offices in India" data-date="11-29 00:04" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">11-29 00:04</span>
          <span class="news-item-title">据报道，警方对印度Meta办公室外的抗议者使用了高压水枪</span>
          <span class="news-item-title-en">Police reportedly turn water cannons on protesters outside Meta offices in India</span>
          <span class="news-value-point">💡 据路透社报道，印度哈里亚纳邦的警察对聚集在Meta办公室外、来自反对党国大党的抗议者使用了高压水枪</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/racing/news/12040/13617600/long-term-snowden-plan-comes-to-fruition-with-wendigo" target="_blank" rel="noopener" data-cat="zonghe" data-summary="随着温迪戈在纽伯里举行的Coral金杯赛中让支持热门赛马的投注者欢欣鼓舞，杰米·斯诺登的长期计划终于结出了硕果。" data-title="Long-term Snowden plan comes to fruition with Wendigo" data-date="11-29 00:00" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">11-29 00:00</span>
          <span class="news-item-title">斯诺登的长期计划通过Wendigo得以实现</span>
          <span class="news-item-title-en">Long-term Snowden plan comes to fruition with Wendigo</span>
          <span class="news-value-point">💡 随着温迪戈在纽伯里举行的Coral金杯赛中让支持热门赛马的投注者欢欣鼓舞，杰米·斯诺登的长期计划终于结出了硕果</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/f1/news/12040/13617464/qatar-gp-kimi-antonelli-fastest-in-final-practice-from-george-russell-as-mercedes-domination-continues-ahead-of-qualifying" target="_blank" rel="noopener" data-cat="zonghe" data-summary="在卡塔尔大奖赛的最后一次练习赛中，基米·安东尼利（Kimi Antonelli）超越了梅赛德斯队友乔治·拉塞尔（George Russell），银箭车队继续保持领先地位。" data-title="Antonelli fastest in Qatar final practice as Mercedes continue domination" data-date="11-28 23:30" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">11-28 23:30</span>
          <span class="news-item-title">安东尼利在卡塔尔的最后一次练习赛中跑出最快圈速，梅赛德斯车队继续保持领先地位</span>
          <span class="news-item-title-en">Antonelli fastest in Qatar final practice as Mercedes continue domination</span>
          <span class="news-value-point">💡 在卡塔尔大奖赛的最后一次练习赛中，基米·安东尼利（Kimi Antonelli）超越了梅赛德斯队友乔治·拉塞尔（George Russell），…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/034/026.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 11 月 28 日消息，首款为 AI 而生的鸿蒙手机 —— 华为星芒 OSTA O1 Pro 已于 11 月 20 日下午正式发布，叠加国补后 4999 元起。华为星芒品牌总经理刘赫也已开通微博，持续解答网友疑惑。▲ IT之家开箱：华为全新子品牌星芒 OSTA O1 Pro 手机实拍针对近日关于星芒 OSTA O1 Pro 开售 3 天首销激活销量约 4700 台的爆料，刘赫回应：“呵呵，不予置评。”参考IT之家此前报道，OSTA O1 Pro 提供星芒紫、星云白、星空黑三款配色；配备一块 6.39 英寸 16:9.5 比例 1.5K LTPS 直屏；后置 200Mp 1/1.28&quot; RYYB 主摄 + 50Mp 3.7X RYYB 潜望长焦 + 红枫镜头。新机还搭载麒麟 9030" data-title="华为星芒刘赫回应 OSTA O1 Pro 首销 3 天激活量约 4700 台：呵呵，不予置评" data-date="11-28 23:21" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">11-28 23:21</span>
          <span class="news-item-title">华为星芒刘赫回应 OSTA O1 Pro 首销 3 天激活量约 4700 台：呵呵，不予置评</span>
          <span class="news-value-point">💡 IT之家 11 月 28 日消息，首款为 AI 而生的鸿蒙手机 —— 华为星芒 OSTA O1 Pro 已于 11 月 20 日下午正式发布，叠…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/gadgets/1045110/best-black-friday-still-happening-2026-deals-tech-gadgets-gift-ideas" target="_blank" rel="noopener" data-cat="zonghe" data-summary="黑色星期五已经过去了，但这并不意味着您错过了机会。绝非如此。几乎所有昨天的优惠都仍然有效，但一些零售商计划在周日凌晨结束优惠。没错，您错过的已过期优惠" data-title="Almost every great Black Friday deal is still happening this weekend" data-date="11-28 23:17" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">11-28 23:17</span>
          <span class="news-item-title">几乎所有超值黑色星期五优惠本周末仍在进行中</span>
          <span class="news-item-title-en">Almost every great Black Friday deal is still happening this weekend</span>
          <span class="news-value-point">💡 黑色星期五已经过去了，但这并不意味着您错过了机会</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/gadgets/1044917/kodak-charmera-keychain-digital-camera-black-friday-deal-sale-2026" target="_blank" rel="noopener" data-cat="zonghe" data-summary="我们通常不会推荐一款差劲的相机，但对于柯达Charmera，我们会破例。正如我的同事安德鲁·利谢夫斯基（Andrew Liszewski）在其评测中指出的那样，这款小巧的复古钥匙扣相机拍出的照片相当平庸，但它却魅力十足，以至于" data-title="Kodak’s adorable Charmera keychain camera is on sale for just $30" data-date="11-28 23:13" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">11-28 23:13</span>
          <span class="news-item-title">柯达的可爱Charmera钥匙扣相机现正特价销售，仅售30美元</span>
          <span class="news-item-title-en">Kodak’s adorable Charmera keychain camera is on sale for just $30</span>
          <span class="news-value-point">💡 我们通常不会推荐一款差劲的相机，但对于柯达Charmera，我们会破例</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/rugby-union/wales-vs-japan/report/111702" target="_blank" rel="noopener" data-cat="zonghe" data-summary="威尔士队在特威克纳姆的安联体育场以40-10的比分击败了埃迪·琼斯执教的日本队，圆满结束了他们的六国锦标赛征程。" data-title="Wales rout Japan to round off Nations Championship" data-date="11-28 23:00" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">11-28 23:00</span>
          <span class="news-item-title">威尔士大胜日本，结束国家锦标赛征程</span>
          <span class="news-item-title-en">Wales rout Japan to round off Nations Championship</span>
          <span class="news-value-point">💡 威尔士队在特威克纳姆的安联体育场以40-10的比分击败了埃迪·琼斯执教的日本队，圆满结束了他们的六国锦标赛征程</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/034/023.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 11 月 28 日消息，据新浪汽车，在 2026 广州车展，长安汽车品牌部总经理赵春艳透露 2026 年长安出海规模将突破 100 万辆。出海业务上，长安已完成年初出海目标，1‑10 月长安海外销量 83 万辆，同比增长 58.7%，预计全年海外销量突破 100 万。采用多品牌分层出海，阿维塔主攻高端、深蓝面向科技年轻群体，长安启源与 V 标燃油车覆盖主流市场。此外，长安计划到 2030 年，长安海外销量突破 200 万辆，海外销量占比 50%。据IT之家此前报道，长安汽车 10 月汽车销量 23.38 万辆；其中海外销量 102,400 辆，同比增长 77.3%，环比增长 8.8%。" data-title="长安汽车预计全年海外销量突破 100 万辆，计划到 2030 年海外销量突破 200 万" data-date="11-28 22:57" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">11-28 22:57</span>
          <span class="news-item-title">长安汽车预计全年海外销量突破 100 万辆，计划到 2030 年海外销量突破 200 万</span>
          <span class="news-value-point">💡 IT之家 11 月 28 日消息，据新浪汽车，在 2026 广州车展，长安汽车品牌部总经理赵春艳透露 2026 年长安出海规模将突破 100 万…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/034/022.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 11 月 28 日消息，据央视新闻今日报道，美国航空公司两架客机 27 日在罗纳德 · 里根华盛顿国家机场发生机翼擦碰事故，其中一架客机的翼梢小翼撞断，所幸没有人员伤亡。报道提到，这两架客机机型均为波音 737，航班号分别是 638 和 2152，一架目的地为达拉斯，另一架计划飞往芝加哥。事故发生在客机滑行前往跑道期间。空管无线电通话录音显示，638 航班于 27 日 17 时许准备起飞时，机长报告说该机位置略微越过了等待线，机翼与紧随其后的一架客机发生擦碰。其中一架飞机上的一名乘客回忆说：“撞击感非常强烈。”这名乘客说：“起初飞机晃动时，好几个人发出了惊呼。随后大家纷纷向窗外张望，想看看发生了什么，机舱里议论纷纷。”两架涉事客机均返回登机口，停飞并接受检查。机上乘客改签当天晚些时" data-title="美国航空公司两架客机发生擦碰事故，其中一架客机的翼梢小翼撞断" data-date="11-28 22:55" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">11-28 22:55</span>
          <span class="news-item-title">美国航空公司两架客机发生擦碰事故，其中一架客机的翼梢小翼撞断</span>
          <span class="news-value-point">💡 IT之家 11 月 28 日消息，据央视新闻今日报道，美国航空公司两架客机 27 日在罗纳德 · 里根华盛顿国家机场发生机翼擦碰事故，其中一架客…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/watch/video/13617548/alexei-prevails-in-a-thrilling-fighting-fifth-finish" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Joe Tizzard 团队又度过了成功的一周，Alexei 在“第五战”（Fighting Fifth）中夺冠，为本周画上了圆满的句号。" data-title="Alexei prevails in a thrilling Fighting Fifth finish!" data-date="11-28 22:54" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">11-28 22:54</span>
          <span class="news-item-title">阿列克谢在激动人心的第五场比赛中胜出！</span>
          <span class="news-item-title-en">Alexei prevails in a thrilling Fighting Fifth finish!</span>
          <span class="news-value-point">💡 Joe Tizzard 团队又度过了成功的一周，Alexei 在“第五战”（Fighting Fifth）中夺冠，为本周画上了圆满的句号</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/11/28/magazine/pedro-pascal-interview.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="这位51岁的演员和《Behemoth!》的主演正在回顾他的过去，拥抱他的现在。" data-title="Pedro Pascal’s Life Began With a Rupture. He’s Still Coming to Terms With It." data-date="11-28 22:48" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">11-28 22:48</span>
          <span class="news-item-title">佩德罗·帕斯卡的人生始于一次破裂。他仍在努力接受这一事实。</span>
          <span class="news-item-title-en">Pedro Pascal’s Life Began With a Rupture. He’s Still Coming to Terms With It.</span>
          <span class="news-value-point">💡 这位51岁的演员和《Behemoth!》的主演正在回顾他的过去，拥抱他的现在</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/034/020.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 11 月 28 日消息，据韩联社 11 月 28 日报道，韩国国务总理韩成淑当日在首尔广津区出席第一届“青年未来演唱会”（就业・创业篇），要求三星电子、SK 海力士等大企业扩大招聘。IT之家从报道获悉，韩成淑走访了现场 34 家机构的招聘咨询展位。她向三星电子有关负责人询问明年计划招聘多少新员工，并表示“三星是大家都想去的公司，请多招一些人”，还希望三星在实习等环节提供更多实际工作体验的机会。对 SK 海力士，她询问明年招聘计划是否已经确定，并称“多招一些会更好”；对 NAVER，她表示“明年也请认真准备”。在与青年的对话环节，韩成淑表示，企业今后恐怕不会再花时间培训员工，让青年获得经验非常重要，这应当被设计成由政府负责的领域。她还提到，针对创业失败后的再挑战项目正在加强。按她的说" data-title="韩国总理韩成淑敦促三星、SK 海力士扩大招聘，提供更多实习与实操机会" data-date="11-28 22:32" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">11-28 22:32</span>
          <span class="news-item-title">韩国总理韩成淑敦促三星、SK 海力士扩大招聘，提供更多实习与实操机会</span>
          <span class="news-value-point">💡 IT之家 11 月 28 日消息，据韩联社 11 月 28 日报道，韩国国务总理韩成淑当日在首尔广津区出席第一届“青年未来演唱会”（就业・创业篇…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/peripherals/wearable-tech/usd120-wearable-led-pin-acts-as-a-watermark-for-humans-to-fight-deepfakes-esp32-s3-powered-protector-flashes-secret-time-synced-light-codes-every-second" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Protector 是一款由 ESP32-S3 驱动的可穿戴式针状设备，配备 LED 矩阵，旨在成为经常出现在视频录像中的“人类水印”。" data-title="$120 wearable LED pin acts as a &#39;watermark for humans&#39; to fight deepfakes" data-date="11-28 22:30" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">11-28 22:30</span>
          <span class="news-item-title">售价120美元的可穿戴LED徽章可作为“人类水印”来对抗深度伪造</span>
          <span class="news-item-title-en">$120 wearable LED pin acts as a 'watermark for humans' to fight deepfakes</span>
          <span class="news-value-point">💡 Protector 是一款由 ESP32-S3 驱动的可穿戴式针状设备，配备 LED 矩阵，旨在成为经常出现在视频录像中的“人类水印”</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/tennis/news/12040/13617448/davis-cup-tennis-great-britain-knocked-out-in-semi-finals-as-carlos-alcaraz-thrashes-arthur-fery-to-set-up-spain-italy-final" target="_blank" rel="noopener" data-cat="zonghe" data-summary="随着卡梅伦·诺里（Cameron Norrie）和亚瑟·费里（Arthur Fery）分别在单打比赛中以直落两盘不敌拉斐尔·乔达（Rafael Jodar）和卡洛斯·阿尔卡拉斯（Carlos Alcaraz），莱昂·史密斯（Leon Smith）担任英国戴维斯杯队长近17年的任期随着半决赛不敌西班牙而宣告结束。" data-title="Great Britain out of Davis Cup as Alcaraz clinches Spain&#39;s spot in the final" data-date="11-28 22:30" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">11-28 22:30</span>
          <span class="news-item-title">随着阿尔卡拉斯为西班牙锁定决赛席位，英国队无缘戴维斯杯</span>
          <span class="news-item-title-en">Great Britain out of Davis Cup as Alcaraz clinches Spain's spot in the final</span>
          <span class="news-value-point">💡 随着卡梅伦·诺里（Cameron Norrie）和亚瑟·费里（Arthur Fery）分别在单打比赛中以直落两盘不敌拉斐尔·乔达（Rafael …</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-11-29 00:18（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
