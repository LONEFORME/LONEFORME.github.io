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
      <span>2026-11-29 04:24 抓取更新</span>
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
        <span class="channel-count">15</span>
      </button>
      <button class="channel-btn" onclick="filterNewsChannel('keji', this)">
        <span>🤖 AI模型 & 芯片算力</span>
        <span class="channel-count">9</span>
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
  <div class="ov-item"><span class="ov-num">54</span><span class="ov-label">今日动态</span></div>
  <div class="ov-item"><span class="ov-num">9</span><span class="ov-label">独立信源</span></div>
  <div class="ov-item"><span class="ov-num">4</span><span class="ov-label">覆盖频道</span></div>
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×14 · 天空体育×14</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.chinanews.com.cn/gn/2026/11-29/10739467.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京11月29日电(记者 李京统)中央机关及其直属机构2027年度考试录用公务员公共科目笔试今日举行。" data-title="2027国考今日开考：345万人报名过审，报录比97：1" data-date="11-29 00:29" data-source="中国新闻网">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
        <span class="hero-featured-date">🕒 11-29 00:29</span>
      </div>
      <h2 class="hero-featured-title">2027国考今日开考：345万人报名过审，报录比97：1</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://techcrunch.com/2026/11/28/openais-new-countersuit-accuses-apple-of-unlawfully-pressuring-vendors/" target="_blank" rel="noopener" data-cat="keji" data-summary="在苹果今年夏天起诉OpenAI之后，OpenAI也以牙还牙，提起了反诉。" data-title="OpenAI’s new countersuit accuses Apple of ‘unlawfully pressuring vendors’" data-date="11-29 01:46" data-source="TechCrunch">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
      </div>
      <p class="hero-sub-title">OpenAI 的新反诉指控苹果“非法向供应商施压”</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/football/motherwell-vs-hibernian/report/558420" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="马瑟韦尔在菲尔公园球场以 3-0 的出色比分战胜了来自爱丁堡的希伯尼安，从而超越了对手，摆脱了苏格兰足球超级联赛的保级附加赛席位。" data-title="Motherwell seal comfortable win over Hibernian to climb out of bottom two" data-date="11-29 04:00" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">莫瑟威尔轻松战胜希伯尼安，摆脱垫底两名的位置</p>
    </a>
    <a class="hero-sub-card" href="https://www.theverge.com/gadgets/1045324/tech-girlies-press-on-nail-sets-accessories-black-friday" target="_blank" rel="noopener" data-cat="zonghe" data-summary="过去几年里，您可能在The Verge的产品照片中注意到过一些时尚的贴片指甲。我之所以这么说，是因为你们中有些人曾在帖子中留言，询问我在哪里买到这些美甲。答案是：我在各种购物节期间批量购买。" data-title="A tech girlie’s Black Friday guide to fabulous nails" data-date="11-29 04:15" data-source="The Verge">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-theverge">🌐 The Verge</span>
      </div>
      <p class="hero-sub-title">科技女孩的黑色星期五美甲指南</p>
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
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/11-29/10739467.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京11月29日电(记者 李京统)中央机关及其直属机构2027年度考试录用公务员公共科目笔试今日举行。" data-title="2027国考今日开考：345万人报名过审，报录比97：1" data-date="11-29 00:29" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-29 00:29</span>
          <span class="news-item-title">2027国考今日开考：345万人报名过审，报录比97：1</span>
          <span class="news-value-point">💡 中新网北京11月29日电(记者 李京统)中央机关及其直属机构2027年度考试录用公务员公共科目笔试今日举行</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/11-29/10739466.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="据以色列方面28日消息，由美国主导的所谓“和平委员会”加沙高级代表尼古拉·姆拉德诺夫向以色列看守政府总理内塔尼亚胡施压，督促其落实加沙停火协议。" data-title="美方被曝正施压以色列落实加沙停火协议" data-date="11-29 00:28" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-29 00:28</span>
          <span class="news-item-title">美方被曝正施压以色列落实加沙停火协议</span>
          <span class="news-value-point">💡 据以色列方面28日消息，由美国主导的所谓“和平委员会”加沙高级代表尼古拉·姆拉德诺夫向以色列看守政府总理内塔尼亚胡施压，督促其落实加沙停火协议</span>
        </a>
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
      <span class="news-category-count">9 条</span>
    </div>
        <a class="news-item" href="https://techcrunch.com/2026/11/28/openais-new-countersuit-accuses-apple-of-unlawfully-pressuring-vendors/" target="_blank" rel="noopener" data-cat="keji" data-summary="在苹果今年夏天起诉OpenAI之后，OpenAI也以牙还牙，提起了反诉。" data-title="OpenAI’s new countersuit accuses Apple of ‘unlawfully pressuring vendors’" data-date="11-29 01:46" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">11-29 01:46</span>
          <span class="news-item-title">OpenAI 的新反诉指控苹果“非法向供应商施压”</span>
          <span class="news-item-title-en">OpenAI’s new countersuit accuses Apple of ‘unlawfully pressuring vendors’</span>
          <span class="news-value-point">💡 在苹果今年夏天起诉OpenAI之后，OpenAI也以牙还牙，提起了反诉</span>
        </a>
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
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.skysports.com/football/motherwell-vs-hibernian/report/558420" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="马瑟韦尔在菲尔公园球场以 3-0 的出色比分战胜了来自爱丁堡的希伯尼安，从而超越了对手，摆脱了苏格兰足球超级联赛的保级附加赛席位。" data-title="Motherwell seal comfortable win over Hibernian to climb out of bottom two" data-date="11-29 04:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">11-29 04:00</span>
          <span class="news-item-title">莫瑟威尔轻松战胜希伯尼安，摆脱垫底两名的位置</span>
          <span class="news-item-title-en">Motherwell seal comfortable win over Hibernian to climb out of bottom two</span>
          <span class="news-value-point">💡 马瑟韦尔在菲尔公园球场以 3-0 的出色比分战胜了来自爱丁堡的希伯尼安，从而超越了对手，摆脱了苏格兰足球超级联赛的保级附加赛席位</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cm782446d9n6o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="布伦特福德在结束了对曼联 89 年的客场胜利等待后，将目光投向了欧洲赛场。" data-title="Brentford aim for &#39;special things&#39; after ending 89-year Old Trafford wait" data-date="11-29 03:39" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">11-29 03:39</span>
          <span class="news-item-title">布伦特福德在结束了89年的老特拉福德等待后，瞄准了“特别的成就”</span>
          <span class="news-item-title-en">Brentford aim for 'special things' after ending 89-year Old Trafford wait</span>
          <span class="news-value-point">💡 布伦特福德在结束了对曼联 89 年的客场胜利等待后，将目光投向了欧洲赛场</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cq62pz0ew2kno?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="毛里西奥·波切蒂诺在担任曼联主教练后遭遇了噩梦般的开局，三场比赛失球 10 个。俱乐部有办法摆脱这种困境吗？" data-title="A defence fit for relegation - no Man Utd honeymoon for Pochettino" data-date="11-29 03:36" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">11-29 03:36</span>
          <span class="news-item-title">防守水平堪称降级球队——波切蒂诺在曼联没有蜜月期</span>
          <span class="news-item-title-en">A defence fit for relegation - no Man Utd honeymoon for Pochettino</span>
          <span class="news-value-point">💡 毛里西奥·波切蒂诺在担任曼联主教练后遭遇了噩梦般的开局，三场比赛失球 10 个</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/ipswich-town-vs-aston-villa/report/559559" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="伊普斯维奇两度落后，最终与阿斯顿维拉战成 2-2 平局，后者将英超联赛不败场次纪录延长至八场。" data-title="Ipswich twice fight back in exciting draw with Villa" data-date="11-29 03:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">11-29 03:30</span>
          <span class="news-item-title">伊普斯维奇在与阿斯顿维拉的精彩平局中两度扳平比分</span>
          <span class="news-item-title-en">Ipswich twice fight back in exciting draw with Villa</span>
          <span class="news-value-point">💡 伊普斯维奇两度落后，最终与阿斯顿维拉战成 2-2 平局，后者将英超联赛不败场次纪录延长至八场</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13575723/european-football-news-and-transfers-barcelona-real-madrid-psg-bayern-munich-latest-and-more" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Bayern struggle without Kane as Kimmich sent off in Hamburg draw" data-title="Bayern struggle without Kane as Kimmich sent off in Hamburg draw" data-date="11-29 03:01" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">11-29 03:01</span>
          <span class="news-item-title">基米希在汉堡平局中被罚下，拜仁在没有凯恩的情况下苦苦挣扎</span>
          <span class="news-item-title-en">Bayern struggle without Kane as Kimmich sent off in Hamburg draw</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13617771/mauricio-pochettino-admits-manchester-united-job-tougher-than-expected-after-second-successive-4-0-premier-league-thrashing" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼联主帅毛里西奥·波切蒂诺承认，在老特拉福德的工作“比预期的要艰难”，此前球队以 0-4 的耻辱性比分不敌布伦特福德，导致球队又将面临一个艰难的星期。" data-title="Pochettino admits Man Utd job is tougher than he expected" data-date="11-29 03:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">11-29 03:00</span>
          <span class="news-item-title">波切蒂诺承认，执教曼联比他想象的要难</span>
          <span class="news-item-title-en">Pochettino admits Man Utd job is tougher than he expected</span>
          <span class="news-value-point">💡 曼联主帅毛里西奥·波切蒂诺承认，在老特拉福德的工作“比预期的要艰难”，此前球队以 0-4 的耻辱性比分不敌布伦特福德，导致球队又将面临一个艰难的…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13617771/mauricio-pochettino-admits-manchester-united-job-tougher-than-expected-after-second-successive-4-0-premier-league-thrashing" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼联主帅毛里西奥·波切蒂诺承认，在老特拉福德的工作“比预期的要艰难”，此前球队以 0-4 的耻辱性比分不敌布伦特福德，导致球队又将面临一个艰难的星期。" data-title="Pochettino admits Man Utd job is tougher than he expected" data-date="11-29 03:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">11-29 03:00</span>
          <span class="news-item-title">波切蒂诺承认，执教曼联比他想象的要难</span>
          <span class="news-item-title-en">Pochettino admits Man Utd job is tougher than he expected</span>
          <span class="news-value-point">💡 曼联主帅毛里西奥·波切蒂诺承认，在老特拉福德的工作“比预期的要艰难”，此前球队以 0-4 的耻辱性比分不敌布伦特福德，导致球队又将面临一个艰难的…</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c60rk07wp22vo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在升至英超联赛第六名后，利兹联的球迷们开始憧憬欧洲赛场——但在主教练丹尼尔·法尔克的带领下，这支白衣军团的崛起背后有着怎样的故事？" data-title="From jeers to European dreams - how Farke transformed Leeds" data-date="11-29 02:51" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">11-29 02:51</span>
          <span class="news-item-title">从嘲笑到欧洲梦想——法尔克是如何改变利兹联的</span>
          <span class="news-item-title-en">From jeers to European dreams - how Farke transformed Leeds</span>
          <span class="news-value-point">💡 在升至英超联赛第六名后，利兹联的球迷们开始憧憬欧洲赛场——但在主教练丹尼尔·法尔克的带领下，这支白衣军团的崛起背后有着怎样的故事</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13541482/coventry-transfers-latest-news-rumours-and-gossip-live-updates-goals-and-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Coventry latest: Lampard defends switch to back three in Leeds defeat" data-title="Coventry latest: Lampard defends switch to back three in Leeds defeat" data-date="11-29 02:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">11-29 02:00</span>
          <span class="news-item-title">考文垂最新消息：兰帕德为在对阵利兹联的失利中改用三后卫阵容辩护</span>
          <span class="news-item-title-en">Coventry latest: Lampard defends switch to back three in Leeds defeat</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025492/man-utd-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Man Utd latest: Pochettino says club must &#39;accept reality&#39; over relegation" data-title="Man Utd latest: Pochettino says club must &#39;accept reality&#39; over relegation" data-date="11-29 01:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">11-29 01:30</span>
          <span class="news-item-title">曼联最新消息：波切蒂诺表示，俱乐部必须“接受降级的现实”</span>
          <span class="news-item-title-en">Man Utd latest: Pochettino says club must 'accept reality' over relegation</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13279280/brentford-transfers-latest-news-rumours-and-gossip-live-updates-goals-and-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Brentford latest: Andrews hails Wilson in Thiago absence after Old Trafford double" data-title="Brentford latest: Andrews hails Wilson in Thiago absence after Old Trafford double" data-date="11-29 01:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">11-29 01:30</span>
          <span class="news-item-title">布伦特福德最新消息：安德鲁斯在老特拉福德双杀后，在蒂亚戈缺阵的情况下赞扬威尔逊</span>
          <span class="news-item-title-en">Brentford latest: Andrews hails Wilson in Thiago absence after Old Trafford double</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13353569/leeds-united-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Leeds latest: Farke&#39;s incredible record one year on from back three switch" data-title="Leeds latest: Farke&#39;s incredible record one year on from back three switch" data-date="11-29 01:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">11-29 01:30</span>
          <span class="news-item-title">利兹联最新消息：法尔克在改用三中卫一年后创造了令人难以置信的纪录</span>
          <span class="news-item-title-en">Leeds latest: Farke's incredible record one year on from back three switch</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c6x2wjegj9nko?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="卡勒姆·威尔逊梅开二度，布伦特福德自1937年以来首次在老特拉福德球场取胜，让曼联陷入保级困境——以下是球员评分。" data-title="Whose Man Utd days look numbered? Player ratings" data-date="11-29 01:04" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">11-29 01:04</span>
          <span class="news-item-title">谁在曼联的日子屈指可数？球员评分</span>
          <span class="news-item-title-en">Whose Man Utd days look numbered? Player ratings</span>
          <span class="news-value-point">💡 卡勒姆·威尔逊梅开二度，布伦特福德自1937年以来首次在老特拉福德球场取胜，让曼联陷入保级困境——以下是球员评分</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/manchester-united-vs-brentford/report/559561" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在毛里西奥·波切蒂诺执教的首场主场比赛中，曼联又一次跌入令人沮丧的低谷，在老特拉福德球场以 0-4 被争夺欧冠资格的布伦特福德队痛宰。" data-title="Poch suffers nightmare Old Trafford debut as brilliant Brentford pile on misery" data-date="11-29 01:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">11-29 01:00</span>
          <span class="news-item-title">布伦特福德大胜，波切蒂诺在老特拉福德的首秀沦为噩梦</span>
          <span class="news-item-title-en">Poch suffers nightmare Old Trafford debut as brilliant Brentford pile on misery</span>
          <span class="news-value-point">💡 在毛里西奥·波切蒂诺执教的首场主场比赛中，曼联又一次跌入令人沮丧的低谷，在老特拉福德球场以 0-4 被争夺欧冠资格的布伦特福德队痛宰</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/st-mirren-vs-kilmarnock/report/558422" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="基尔马诺克在佩斯利以 4-1 的大比分战胜同样处于保级苦战的圣米伦，从而缓解了降级的担忧。" data-title="Kilmarnock ease fears with thumping win at fellow strugglers St Mirren" data-date="11-29 00:50" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">11-29 00:50</span>
          <span class="news-item-title">基尔马诺克在与同样苦苦挣扎的圣米伦的比赛中大胜，一扫阴霾</span>
          <span class="news-item-title-en">Kilmarnock ease fears with thumping win at fellow strugglers St Mirren</span>
          <span class="news-value-point">💡 基尔马诺克在佩斯利以 4-1 的大比分战胜同样处于保级苦战的圣米伦，从而缓解了降级的担忧</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.theverge.com/gadgets/1045324/tech-girlies-press-on-nail-sets-accessories-black-friday" target="_blank" rel="noopener" data-cat="zonghe" data-summary="过去几年里，您可能在The Verge的产品照片中注意到过一些时尚的贴片指甲。我之所以这么说，是因为你们中有些人曾在帖子中留言，询问我在哪里买到这些美甲。答案是：我在各种购物节期间批量购买。" data-title="A tech girlie’s Black Friday guide to fabulous nails" data-date="11-29 04:15" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">11-29 04:15</span>
          <span class="news-item-title">科技女孩的黑色星期五美甲指南</span>
          <span class="news-item-title-en">A tech girlie’s Black Friday guide to fabulous nails</span>
          <span class="news-value-point">💡 过去几年里，您可能在The Verge的产品照片中注意到过一些时尚的贴片指甲</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/entertainment/1045450/people-are-pissed-about-shrek-5s-new-look" target="_blank" rel="noopener" data-cat="zonghe" data-summary="今天上午，《怪物史莱克5》的新预告片发布在X上，许多粉丝对角色经典形象的改动并不满意。6月份预告片发布时，人们就已经对更加现代化的动画风格颇有微词。但今天的帖子" data-title="People are pissed about Shrek 5’s new look" data-date="11-29 04:04" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">11-29 04:04</span>
          <span class="news-item-title">人们对《怪物史莱克5》的新造型感到不满</span>
          <span class="news-item-title-en">People are pissed about Shrek 5’s new look</span>
          <span class="news-value-point">💡 今天上午，《怪物史莱克5》的新预告片发布在X上，许多粉丝对角色经典形象的改动并不满意</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/gadgets/1042303/birdbuddy-nook-home-smart-bird-feeders-black-friday-2026-deal-sale" target="_blank" rel="noopener" data-cat="zonghe" data-summary="如果您一直在想知道哪些有翅膀的访客经常光顾您的后院，现在不用再想了，因为Birdbuddy的全系列智能喂食器在黑色星期五都有折扣，包括最近推出的Nook和Home型号。您有几个选择" data-title="Birdbuddy’s latest smart feeders are still at their low Black Friday prices" data-date="11-29 03:15" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">11-29 03:15</span>
          <span class="news-item-title">Birdbuddy的最新款智能喂食器仍以黑色星期五的低价出售</span>
          <span class="news-item-title-en">Birdbuddy’s latest smart feeders are still at their low Black Friday prices</span>
          <span class="news-value-point">💡 如果您一直在想知道哪些有翅膀的访客经常光顾您的后院，现在不用再想了，因为Birdbuddy的全系列智能喂食器在黑色星期五都有折扣，包括最近推出的…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/rugby-union/england-vs-new-zealand/report/111703" target="_blank" rel="noopener" data-cat="zonghe" data-summary="新西兰从创纪录的25分惨败给英格兰的阴影中强势反弹，一周后在特威克纳姆的安联体育场以26-8的比分战胜史蒂夫·博思维克（Steve Borthwick）的球队，赢得了六国锦标赛的胜利。" data-title="All Blacks dismantle England in Nations Championship" data-date="11-29 03:15" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">11-29 03:15</span>
          <span class="news-item-title">全黑队在国际橄榄球联盟锦标赛中大胜英格兰队</span>
          <span class="news-item-title-en">All Blacks dismantle England in Nations Championship</span>
          <span class="news-value-point">💡 新西兰从创纪录的25分惨败给英格兰的阴影中强势反弹，一周后在特威克纳姆的安联体育场以26-8的比分战胜史蒂夫·博思维克（Steve Borthw…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/watch/video/13617781/qatar-grand-prix-qualifying-highlights" target="_blank" rel="noopener" data-cat="zonghe" data-summary="2026 年卡塔尔大奖赛排位赛精彩瞬间。" data-title="Qatar Grand Prix - Qualifying Highlights" data-date="11-29 03:13" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">11-29 03:13</span>
          <span class="news-item-title">卡塔尔大奖赛 - 排位赛精彩集锦</span>
          <span class="news-item-title-en">Qatar Grand Prix - Qualifying Highlights</span>
          <span class="news-value-point">💡 2026 年卡塔尔大奖赛排位赛精彩瞬间</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/this-2tb-msi-spatium-m560-is-only-7-cents-per-gb-in-cyber-monday-deal-the-budget-friendly-pcie-5-0-nvme-ssd-deal-youve-been-waiting-for" target="_blank" rel="noopener" data-cat="zonghe" data-summary="2TB MSI Spatium M560 NVMe 固态硬盘现价 279.99 美元，可能是目前 PCIe 5.0 存储产品中最超值的选择，而且降价 160 美元，这样的优惠不太可能持续太久。" data-title="This 2TB MSI Spatium SSD is only 7 cents per GB in terrific Cyber Monday deal" data-date="11-29 03:03" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">11-29 03:03</span>
          <span class="news-item-title">这款2TB的MSI Spatium固态硬盘在网络星期一特惠中仅售每GB 7美分</span>
          <span class="news-item-title-en">This 2TB MSI Spatium SSD is only 7 cents per GB in terrific Cyber Monday deal</span>
          <span class="news-value-point">💡 2TB MSI Spatium M560 NVMe 固态硬盘现价 279.99 美元，可能是目前 PCIe 5.0 存储产品中最超值的选择，而且…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/gadgets/1045110/best-black-friday-still-happening-2026-deals-tech-gadgets-gift-ideas" target="_blank" rel="noopener" data-cat="zonghe" data-summary="黑色星期五已经过去了，但这并不意味着您错过了机会。绝非如此。几乎所有昨天的优惠都仍然有效，但一些零售商计划在周日凌晨结束优惠。没错，您错过的已过期优惠" data-title="Almost every great Black Friday deal is still happening this weekend" data-date="11-29 03:02" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">11-29 03:02</span>
          <span class="news-item-title">几乎所有超值黑色星期五优惠本周末仍在进行中</span>
          <span class="news-item-title-en">Almost every great Black Friday deal is still happening this weekend</span>
          <span class="news-value-point">💡 黑色星期五已经过去了，但这并不意味着您错过了机会</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/f1/news/12040/13617466/qatar-gp-qualifying-george-russell-bounces-back-with-superb-performance-to-beat-mercedes-team-mate-kimi-antonelli-to-pole-position" target="_blank" rel="noopener" data-cat="zonghe" data-summary="乔治·拉塞尔在卡塔尔大奖赛排位赛中表现出色，击败梅赛德斯队友基米·安东内利，夺得杆位。" data-title="Russell bounces back by beating Antonelli to Qatar GP pole" data-date="11-29 03:00" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">11-29 03:00</span>
          <span class="news-item-title">拉塞尔击败安东内利，夺得卡塔尔大奖赛杆位，强势回归</span>
          <span class="news-item-title-en">Russell bounces back by beating Antonelli to Qatar GP pole</span>
          <span class="news-value-point">💡 乔治·拉塞尔在卡塔尔大奖赛排位赛中表现出色，击败梅赛德斯队友基米·安东内利，夺得杆位</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/tech/1045337/samsung-recompose-ai-camera" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Android Authority在One UI 9.5的测试版中发现了代码，其中提到一项名为“Recompose”（重构）的功能，该功能可能允许您在拍摄照片后更改照片的角度。该代码是三星照片编辑器应用的一部分，基于现有的“移动”工具构建。" data-title="Samsung is testing a feature that changes the angle of photos you’ve already taken" data-date="11-29 02:54" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">11-29 02:54</span>
          <span class="news-item-title">三星正在测试一项功能，该功能可以改变您已经拍摄的照片的角度</span>
          <span class="news-item-title-en">Samsung is testing a feature that changes the angle of photos you’ve already taken</span>
          <span class="news-value-point">💡 Android Authority在One UI 9.5的测试版中发现了代码，其中提到一项名为“Recompose”（重构）的功能，该功能可能允…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/gadgets/1044906/nimble-sharepower-portable-charger-black-friday-2026-deal-sale" target="_blank" rel="noopener" data-cat="zonghe" data-summary="得益于持续的黑色星期五促销活动，Nimble的10000mAh SharePower便携式充电宝在Nimble和亚马逊（Prime会员）的售价为59.96美元（立减20美元），这是我们见过的这款智能充电设备的最低价格。折扣" data-title="You can save $20 on Nimble’s splittable 10,000mAh power bank right now" data-date="11-29 02:15" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">11-29 02:15</span>
          <span class="news-item-title">您现在可以节省20美元购买Nimble的可拆分10000mAh移动电源</span>
          <span class="news-item-title-en">You can save $20 on Nimble’s splittable 10,000mAh power bank right now</span>
          <span class="news-value-point">💡 得益于持续的黑色星期五促销活动，Nimble的10000mAh SharePower便携式充电宝在Nimble和亚马逊（Prime会员）的售价为…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/dram/memory-shortage-could-ease-years-earlier-than-ram-makers-claim-trendforce-says-ram-pricing-will-stabilize-in-2027-and-drop-in-2028" target="_blank" rel="noopener" data-cat="zonghe" data-summary="这家总部位于台湾的市场调研公司为游戏玩家、爱好者和电脑组装者带来了好消息，但我们可能还需要再等一段时间才能松一口气。" data-title="Memory shortage could ease years earlier than RAM makers claim — TrendForce says RAM pricing will stabilize in 2027 and drop in 2028" data-date="11-29 01:20" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">11-29 01:20</span>
          <span class="news-item-title">内存短缺可能比内存制造商所说的提前几年缓解——TrendForce表示，内存价格将在2027年企稳，并在2028年下降</span>
          <span class="news-item-title-en">Memory shortage could ease years earlier than RAM makers claim — TrendForce says RAM pricing will stabilize in 2027 and drop in 2028</span>
          <span class="news-value-point">💡 这家总部位于台湾的市场调研公司为游戏玩家、爱好者和电脑组装者带来了好消息，但我们可能还需要再等一段时间才能松一口气</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/gadgets/1042667/google-pixel-11-pro-xl-10a-black-friday-2026-deal-sale" target="_blank" rel="noopener" data-cat="zonghe" data-summary="在内存危机之前，您可以用不到 1000 美元的价格买到一款全新的高端手机。那些日子一去不复返了，现在旗舰手机的起售价为 1000 美元或更高。更不用说，您很容易就能在折叠手机上花上两倍的钱。但让我们转向" data-title="You can get a Pixel 11 Pro for what flagship phones used to cost" data-date="11-29 01:15" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">11-29 01:15</span>
          <span class="news-item-title">您可以以旗舰手机过去的价格买到Pixel 11 Pro。</span>
          <span class="news-item-title-en">You can get a Pixel 11 Pro for what flagship phones used to cost</span>
          <span class="news-value-point">💡 在内存危机之前，您可以用不到 1000 美元的价格买到一款全新的高端手机</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/monitors/gaming-monitors/get-a-34-inch-180hz-samsung-ultrawide-gaming-monitor-at-an-all-time-low-usd179-for-cyber-monday-odyssey-g5-hits-a-historic-low" target="_blank" rel="noopener" data-cat="zonghe" data-summary="抛弃那款老旧乏味的显示器，享受大屏体验，以六四折优惠将三星Odyssey G55H纳入您的配置。Jason和Lucia会感谢您的。" data-title="Get a 34-inch 180Hz Samsung ultrawide gaming monitor at an all-time low $179 for Cyber Monday — Odyssey G5 hits a historic low" data-date="11-29 01:02" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">11-29 01:02</span>
          <span class="news-item-title">在“网络星期一”以历史最低价179美元购入34英寸180Hz三星超宽游戏显示器——Odyssey G5创历史新低</span>
          <span class="news-item-title-en">Get a 34-inch 180Hz Samsung ultrawide gaming monitor at an all-time low $179 for Cyber Monday — Odyssey G5 hits a historic low</span>
          <span class="news-value-point">💡 抛弃那款老旧乏味的显示器，享受大屏体验，以六四折优惠将三星Odyssey G55H纳入您的配置</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/gadgets/1045251/what-verge-readers-bought-black-friday" target="_blank" rel="noopener" data-cat="zonghe" data-summary="到目前为止，我们已经介绍了许多我们认为在黑色星期五期间非常棒的优惠，但读者对其中一些优惠的关注度更高。不出所料，价格是一个主要因素，但对于节日来说，有些人最看重的是新奇感。" data-title="Here’s what other Verge readers bought during Black Friday" data-date="11-29 00:17" data-source="The Verge">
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
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-11-29 04:24（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
