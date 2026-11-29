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
      <span>2026-11-30 04:44 抓取更新</span>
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
  <div class="ov-item"><span class="ov-num">8</span><span class="ov-label">独立信源</span></div>
  <div class="ov-item"><span class="ov-num">4</span><span class="ov-label">覆盖频道</span></div>
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×12 · 天空体育×12</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.chinanews.com.cn/gn/2026/11-30/10739786.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="新华社快讯：神舟二十三号载人飞船轨道舱与返回舱分离。" data-title="神舟二十三号载人飞船轨道舱与返回舱分离" data-date="11-30 04:33" data-source="中国新闻网">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
        <span class="hero-featured-date">🕒 11-30 04:33</span>
      </div>
      <h2 class="hero-featured-title">神舟二十三号载人飞船轨道舱与返回舱分离</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.tomshardware.com/pc-components/cpus/intels-flagship-core-i9-14900k-drops-to-all-time-low-price-of-usd359-99-deal-on-raptor-lake-refresh-cpu-beats-previous-best-by-usd40" target="_blank" rel="noopener" data-cat="keji" data-summary="英特尔酷睿i9-14900K在网络星期一降至历史最低价359.99美元，比此前的历史最低价低了约40美元。" data-title="Intel&#39;s flagship Core i9-14900K drops to all-time low price of $359.99" data-date="11-30 03:00" data-source="Tom's Hardware">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
      </div>
      <p class="hero-sub-title">英特尔旗舰级酷睿 i9-14900K 降至历史最低价 359.99 美元</p>
    </a>
    <a class="hero-sub-card" href="https://www.bbc.co.uk/sport/football/articles/c9m2j7nxg8kmo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼城将就输给阿森纳的比赛中多项关键判罚提出正式申诉。他们这样做对吗？" data-title="Blatant handball? Foul? Hair pull? - Man City fury in Arsenal draw" data-date="11-30 04:44" data-source="BBC">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-bbc">🇬🇧 BBC</span>
      </div>
      <p class="hero-sub-title">明显的 рукой играл？犯规？扯头发？- 曼城在与阿森纳的平局中怒不可遏</p>
    </a>
    <a class="hero-sub-card" href="https://www.theverge.com/gadgets/1045877/why-i-bought-a-hisense-canvastv-over-a-samsung-frame-art-tv-black-friday-cyber-monday" target="_blank" rel="noopener" data-cat="zonghe" data-summary="那是黑色星期五的下午4点。我刚为我和丈夫布莱恩准备了两大盘感恩节剩菜，正准备坐到沙发上看佛罗里达大学和佛罗里达州立大学在大学橄榄球德比开场时的对决。" data-title="My Frame TV died on Black Friday, so I bought a Hisense instead" data-date="11-30 04:30" data-source="The Verge">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-theverge">🌐 The Verge</span>
      </div>
      <p class="hero-sub-title">我的The Frame电视在黑色星期五那天坏了，所以我买了一台海信电视。</p>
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
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/11-30/10739786.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="新华社快讯：神舟二十三号载人飞船轨道舱与返回舱分离。" data-title="神舟二十三号载人飞船轨道舱与返回舱分离" data-date="11-30 04:33" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-30 04:33</span>
          <span class="news-item-title">神舟二十三号载人飞船轨道舱与返回舱分离</span>
          <span class="news-value-point">💡 新华社快讯：神舟二十三号载人飞船轨道舱与返回舱分离</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/11-30/10739784.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="直播海报：神舟二十三号载人飞船返回东风着陆场" data-title="直播海报：神舟二十三号载人飞船返回东风着陆场" data-date="11-30 04:01" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-30 04:01</span>
          <span class="news-item-title">直播海报：神舟二十三号载人飞船返回东风着陆场</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/11-30/10739783.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="神舟二十三号飞船返回在即，航天员乘组朱杨柱、张志远、黎家盈，自今年5月25日进驻中国空间站以来，在轨驻留已有6个月，6个月来，乘组圆满完成出舱活动，多项空间科学实验、试验有序推进。一起回顾神舟二十三号乘组这半年的“太空出差”成绩单。" data-title="神舟二十三号飞船返回在即 一起回顾“太空出差”成绩单" data-date="11-30 02:57" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-30 02:57</span>
          <span class="news-item-title">神舟二十三号飞船返回在即 一起回顾“太空出差”成绩单</span>
          <span class="news-value-point">💡 神舟二十三号飞船返回在即，航天员乘组朱杨柱、张志远、黎家盈，自今年5月25日进驻中国空间站以来，在轨驻留已有6个月，6个月来，乘组圆满完成出舱活…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/11/29/world/middleeast/unity-government-talks-netanyahu-eisenkot.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="本雅明·内塔尼亚胡总理曾表示，他愿意与主要竞争对手加迪·艾森科特分享权力。但尚未宣布他们之间将进行进一步的会谈。" data-title="No Sign of Unity Deal in Israel as Netanyahu" data-date="11-30 02:03" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">11-30 02:03</span>
          <span class="news-item-title">以色列没有达成联合政府协议的迹象，内塔尼亚胡</span>
          <span class="news-item-title-en">No Sign of Unity Deal in Israel as Netanyahu</span>
          <span class="news-value-point">💡 本雅明·内塔尼亚胡总理曾表示，他愿意与主要竞争对手加迪·艾森科特分享权力</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/11/29/us/politics/trump-republicans-midterms-losses-maga-future.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="围绕特朗普总统发起的政治运动的方向，一场争斗正在升级。" data-title="Republicans Split Over Trump’s MAGA Movement After Midterm Wipeout" data-date="11-30 01:09" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">11-30 01:09</span>
          <span class="news-item-title">共和党在中期选举惨败后在特朗普的MAGA运动上出现分歧</span>
          <span class="news-item-title-en">Republicans Split Over Trump’s MAGA Movement After Midterm Wipeout</span>
          <span class="news-value-point">💡 围绕特朗普总统发起的政治运动的方向，一场争斗正在升级</span>
        </a>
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
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/cpus/intels-flagship-core-i9-14900k-drops-to-all-time-low-price-of-usd359-99-deal-on-raptor-lake-refresh-cpu-beats-previous-best-by-usd40" target="_blank" rel="noopener" data-cat="keji" data-summary="英特尔酷睿i9-14900K在网络星期一降至历史最低价359.99美元，比此前的历史最低价低了约40美元。" data-title="Intel&#39;s flagship Core i9-14900K drops to all-time low price of $359.99" data-date="11-30 03:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">11-30 03:00</span>
          <span class="news-item-title">英特尔旗舰级酷睿 i9-14900K 降至历史最低价 359.99 美元</span>
          <span class="news-item-title-en">Intel's flagship Core i9-14900K drops to all-time low price of $359.99</span>
          <span class="news-value-point">💡 英特尔酷睿i9-14900K在网络星期一降至历史最低价359.99美元，比此前的历史最低价低了约40美元</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/gadgets/1045627/black-friday-cyber-monday-gaming-laptop-deals-nvidia-rtx-hp-asus-acer" target="_blank" rel="noopener" data-cat="keji" data-summary="现在购买新款游戏笔记本电脑很棘手。自2025年以来，英伟达就没有推出过新的GPU，因此2026年的机型几乎都是CPU芯片升级版，但由于“内存大灾难”，价格更高。雪上加霜的是，我们甚至不知道还要等多久。" data-title="These early Cyber Monday gaming laptop deals offer the most GPU for the least money" data-date="11-30 02:33" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">11-30 02:33</span>
          <span class="news-item-title">这些网络星期一早鸟游戏笔记本电脑优惠，以最少的钱提供最强的显卡</span>
          <span class="news-item-title-en">These early Cyber Monday gaming laptop deals offer the most GPU for the least money</span>
          <span class="news-value-point">💡 现在购买新款游戏笔记本电脑很棘手</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/north-korea-shows-off-new-fountain-of-wisdom-ai-chatbot-homegrown-llm-bans-socio-political-queries-and-warns-users-they-are-fully-responsible-for-consequences" target="_blank" rel="noopener" data-cat="keji" data-summary="这个隐士王国称之为“我们风格的生成式人工智能模型的发展”。" data-title="North Korea shows off &#39;Fountain of Wisdom&#39; AI chatbot" data-date="11-30 00:22" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">11-30 00:22</span>
          <span class="news-item-title">朝鲜展示“智慧之泉”人工智能聊天机器人</span>
          <span class="news-item-title-en">North Korea shows off 'Fountain of Wisdom' AI chatbot</span>
          <span class="news-value-point">💡 这个隐士王国称之为“我们风格的生成式人工智能模型的发展”</span>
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
        <a class="news-item" href="https://www.tomshardware.com/gift-guides-seasonal-sales/the-cheapest-cyber-monday-deals-on-ram-ssds-cpus-and-gpus-the-lowest-price-on-chips-storage-and-ddr4-and-ddr5-memory-weve-found" target="_blank" rel="noopener" data-cat="keji" data-summary="如果您想在“网络星期一”购买电脑配件，以下是我们找到的固态硬盘、内存、显卡和中央处理器最便宜的优惠。" data-title="The cheapest Cyber Monday deals on RAM, SSDs, CPUs, and GPUs" data-date="11-29 21:33" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">11-29 21:33</span>
          <span class="news-item-title">内存、固态硬盘、CPU 和 GPU 的最优惠网络星期一特惠</span>
          <span class="news-item-title-en">The cheapest Cyber Monday deals on RAM, SSDs, CPUs, and GPUs</span>
          <span class="news-value-point">💡 如果您想在“网络星期一”购买电脑配件，以下是我们找到的固态硬盘、内存、显卡和中央处理器最便宜的优惠</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/gpu-drivers/bilibili-creator-proves-gigabyte-gpu-rgb-effects-cause-gaming-performance-drops-gigabyte-china-allegedly-told-investigators-it-fired-the-entire-gcc-team" target="_blank" rel="noopener" data-cat="keji" data-summary="Nvidia Game Ready 驱动程序更新导致 GCC 应用在其 RGB 显示的节奏中出现卡顿。" data-title="Bilibili creator proves Gigabyte GPU RGB effects cause gaming performance drops" data-date="11-29 21:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">11-29 21:00</span>
          <span class="news-item-title">Bilibili创作者证实技嘉显卡的RGB灯效会导致游戏性能下降</span>
          <span class="news-item-title-en">Bilibili creator proves Gigabyte GPU RGB effects cause gaming performance drops</span>
          <span class="news-value-point">💡 Nvidia Game Ready 驱动程序更新导致 GCC 应用在其 RGB 显示的节奏中出现卡顿</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/data-centers/ai-data-centers-are-moving-into-downtown-skyscrapers-developers-propose-11-to-13-story-urban-towers-despite-heavy-floor-retrofits-and-electrical-grid-strain" target="_blank" rel="noopener" data-cat="keji" data-summary="将数据中心建在高楼大厦中似乎是个好主意，但与占地广阔的场地相比，它们面临着更多的挑战和限制。" data-title="AI data centers are moving into downtown skyscrapers" data-date="11-29 20:50" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">11-29 20:50</span>
          <span class="news-item-title">人工智能数据中心正在迁入市中心的摩天大楼</span>
          <span class="news-item-title-en">AI data centers are moving into downtown skyscrapers</span>
          <span class="news-value-point">💡 将数据中心建在高楼大厦中似乎是个好主意，但与占地广阔的场地相比，它们面临着更多的挑战和限制</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/11/29/nyregion/gen-z-job-hunt-waiting-in-line.html" target="_blank" rel="noopener" data-cat="keji" data-summary="劳动力市场竞争激烈。招聘人员几乎从不回复电子邮件。人工智能虚拟形象正在进行面试。线下求职的回归。" data-title="Apply for Jobs in Person? Young New Yorkers Can’t Wait to Line Up." data-date="11-29 16:00" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">11-29 16:00</span>
          <span class="news-item-title">亲自申请工作？纽约的年轻人迫不及待地想要排队。</span>
          <span class="news-item-title-en">Apply for Jobs in Person? Young New Yorkers Can’t Wait to Line Up.</span>
          <span class="news-value-point">💡 劳动力市场竞争激烈</span>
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
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c9m2j7nxg8kmo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼城将就输给阿森纳的比赛中多项关键判罚提出正式申诉。他们这样做对吗？" data-title="Blatant handball? Foul? Hair pull? - Man City fury in Arsenal draw" data-date="11-30 04:44" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">11-30 04:44</span>
          <span class="news-item-title">明显的 рукой играл？犯规？扯头发？- 曼城在与阿森纳的平局中怒不可遏</span>
          <span class="news-item-title-en">Blatant handball? Foul? Hair pull? - Man City fury in Arsenal draw</span>
          <span class="news-value-point">💡 曼城将就输给阿森纳的比赛中多项关键判罚提出正式申诉</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025492/man-utd-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Man Utd latest: Keane questions if players are &#39;up for the fight&#39;" data-title="Man Utd latest: Keane questions if players are &#39;up for the fight&#39;" data-date="11-30 04:05" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">11-30 04:05</span>
          <span class="news-item-title">曼联最新消息：基恩质疑球员是否“有斗志”</span>
          <span class="news-item-title-en">Man Utd latest: Keane questions if players are 'up for the fight'</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/videos/cwlym43dxnj7o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在多项关键判罚涉及VAR的比赛中，尤里恩·廷伯在比赛尾声为阿森纳扳平比分，阿森纳与曼城平分秋色。" data-title="Arsenal and Man City play out controversy" data-date="11-30 04:00" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">11-30 04:00</span>
          <span class="news-item-title">阿森纳与曼城上演争议之战</span>
          <span class="news-item-title-en">Arsenal and Man City play out controversy</span>
          <span class="news-value-point">💡 在多项关键判罚涉及VAR的比赛中，尤里恩·廷伯在比赛尾声为阿森纳扳平比分，阿森纳与曼城平分秋色</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/videos/cmn0d262047zo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="托特纳姆热刺队以 2-1 击败了状态低迷的桑德兰队，詹姆斯·麦迪逊梅开二度，其中一球直接来自角球。在托马斯·默尼耶被直接红牌罚下后，桑德兰队在比赛的大部分时间里以 10 人应战。" data-title="Maddison stars in Spurs victory over 10" data-date="11-30 04:00" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">11-30 04:00</span>
          <span class="news-item-title">麦迪逊在热刺 10 球大胜中大放异彩</span>
          <span class="news-item-title-en">Maddison stars in Spurs victory over 10</span>
          <span class="news-value-point">💡 托特纳姆热刺队以 2-1 击败了状态低迷的桑德兰队，詹姆斯·麦迪逊梅开二度，其中一球直接来自角球</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13618137/martin-oneill-fuming-by-penalty-decision-in-celtics-3-1-loss-vs-hearts-but-neil-lennon-insists-hoops-not-good-enough" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="“最关键的是，他们不够好。”" data-title="Celtic &#39;not good enough&#39; as O&#39;Neill left fuming by penalty call in Hearts defeat" data-date="11-30 03:45" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">11-30 03:45</span>
          <span class="news-item-title">凯尔特人队“表现不够好”，奥尼尔因对阵哈茨队失利时的点球判罚而勃然大怒</span>
          <span class="news-item-title-en">Celtic 'not good enough' as O'Neill left fuming by penalty call in Hearts defeat</span>
          <span class="news-value-point">💡 “最关键的是，他们不够好</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025486/arsenal-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Arsenal latest: The ball hit my hip - Timber on his equaliser" data-title="Arsenal latest: The ball hit my hip - Timber on his equaliser" data-date="11-30 03:15" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">11-30 03:15</span>
          <span class="news-item-title">阿森纳最新消息：球打到了我的臀部——廷伯谈他的扳平进球</span>
          <span class="news-item-title-en">Arsenal latest: The ball hit my hip - Timber on his equaliser</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025499/man-city-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Man City latest: Club to demand &#39;full explanation&#39; over refereeing calls against Arsenal" data-title="Man City latest: Club to demand &#39;full explanation&#39; over refereeing calls against Arsenal" data-date="11-30 03:15" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">11-30 03:15</span>
          <span class="news-item-title">曼城最新消息：俱乐部将就对阵阿森纳的判罚要求“全面解释”</span>
          <span class="news-item-title-en">Man City latest: Club to demand 'full explanation' over refereeing calls against Arsenal</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13618057/liverpool-remain-in-transition-as-magic-james-maddison-keeps-spurs-moving-upwards-premier-league-hits-and-misses" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Liverpool remain in transition as Maddison&#39;s magic helping Spurs revival" data-title="Liverpool remain in transition as Maddison&#39;s magic helping Spurs revival" data-date="11-30 03:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">11-30 03:00</span>
          <span class="news-item-title">利物浦仍处于过渡期，而麦迪逊的魔法则助力热刺复兴</span>
          <span class="news-item-title-en">Liverpool remain in transition as Maddison's magic helping Spurs revival</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13618057/liverpool-remain-in-transition-as-magic-james-maddison-keeps-spurs-moving-upwards-premier-league-hits-and-misses" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Liverpool remain in transition as Maddison&#39;s magic helping Spurs revival" data-title="Liverpool remain in transition as Maddison&#39;s magic helping Spurs revival" data-date="11-30 03:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">11-30 03:00</span>
          <span class="news-item-title">利物浦仍处于过渡期，而麦迪逊的魔法则助力热刺复兴</span>
          <span class="news-item-title-en">Liverpool remain in transition as Maddison's magic helping Spurs revival</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/watch/video/13618123/pen-appeal-j-gvardiol-arsenal-2-2-manchester-city" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼城被判无效点球，因为视频助理裁判认为，在若斯科·格瓦迪奥尔的补时射门被阿森纳前锋挡出后，维克托·吉奥克雷斯的双臂处于自然位置。" data-title="Should Man City have been awarded a penalty?" data-date="11-30 02:35" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">11-30 02:35</span>
          <span class="news-item-title">曼城是否应该被判罚点球？</span>
          <span class="news-item-title-en">Should Man City have been awarded a penalty?</span>
          <span class="news-value-point">💡 曼城被判无效点球，因为视频助理裁判认为，在若斯科·格瓦迪奥尔的补时射门被阿森纳前锋挡出后，维克托·吉奥克雷斯的双臂处于自然位置</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13618120/man-city-denied-by-shocking-var-decision-over-handball-in-thrilling-draw-at-arsenal" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在与阿森纳的2-2平局中，曼城因补时阶段VAR对一次手球的“令人震惊”的判罚而饮恨。" data-title="&#39;Shocker&#39;, &#39;Disgrace&#39;, &#39;Unbelievable&#39; - Pundits analyse VAR penalty controversy" data-date="11-30 02:29" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">11-30 02:29</span>
          <span class="news-item-title">“令人震惊”、“耻辱”、“难以置信”——专家分析VAR点球争议</span>
          <span class="news-item-title-en">'Shocker', 'Disgrace', 'Unbelievable' - Pundits analyse VAR penalty controversy</span>
          <span class="news-value-point">💡 在与阿森纳的2-2平局中，曼城因补时阶段VAR对一次手球的“令人震惊”的判罚而饮恨</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13618120/man-city-denied-by-shocking-var-decision-over-handball-in-thrilling-draw-at-arsenal" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在与阿森纳的2-2平局中，曼城因补时阶段VAR对一次手球的“令人震惊”的判罚而饮恨。" data-title="&#39;Shocker&#39;, &#39;Disgrace&#39;, &#39;Unbelievable&#39; - Pundits analyse VAR penalty controversy" data-date="11-30 02:29" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">11-30 02:29</span>
          <span class="news-item-title">“令人震惊”、“耻辱”、“难以置信”——专家分析VAR点球争议</span>
          <span class="news-item-title-en">'Shocker', 'Disgrace', 'Unbelievable' - Pundits analyse VAR penalty controversy</span>
          <span class="news-value-point">💡 在与阿森纳的2-2平局中，曼城因补时阶段VAR对一次手球的“令人震惊”的判罚而饮恨</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/arsenal-vs-manchester-city/report/559554" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在酋长球场与英超领头羊阿森纳的比赛中，曼城在补时阶段被有争议地判罚点球，最终以 2-2 战平。" data-title="Man City denied late penalty by VAR in stormy draw with Arsenal" data-date="11-30 02:15" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">11-30 02:15</span>
          <span class="news-item-title">在与阿森纳的暴雨平局中，曼城被VAR拒绝了补时阶段的点球</span>
          <span class="news-item-title-en">Man City denied late penalty by VAR in stormy draw with Arsenal</span>
          <span class="news-value-point">💡 在酋长球场与英超领头羊阿森纳的比赛中，曼城在补时阶段被有争议地判罚点球，最终以 2-2 战平</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cqgm3x7yv937o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="据进球者约根·斯特兰德·拉森（Jorgen Strand Larsen）称，水晶宫在“必须取胜”的比赛中主场以 3-2 输给赫尔城是“令人尴尬的”，但他仍然认为“老鹰队”有摆脱困境的办法。" data-title="Palace &#39;embarrassing&#39; in defeat but can they turn it around?" data-date="11-30 02:08" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">11-30 02:08</span>
          <span class="news-item-title">水晶宫输球“很尴尬”，但他们能扭转局面吗？</span>
          <span class="news-item-title-en">Palace 'embarrassing' in defeat but can they turn it around?</span>
          <span class="news-value-point">💡 据进球者约根·斯特兰德·拉森（Jorgen Strand Larsen）称，水晶宫在“必须取胜”的比赛中主场以 3-2 输给赫尔城是“令人尴尬的…</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c6894d909gn3o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="对于桑德兰来说，祸不单行——这不仅仅是对英格兰东北部冬季的评论。" data-title="Wasteful, ill-disciplined Sunderland are own worst enemies" data-date="11-30 01:33" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">11-30 01:33</span>
          <span class="news-item-title">浪费机会、纪律涣散的桑德兰是自己最大的敌人</span>
          <span class="news-item-title-en">Wasteful, ill-disciplined Sunderland are own worst enemies</span>
          <span class="news-value-point">💡 对于桑德兰来说，祸不单行——这不仅仅是对英格兰东北部冬季的评论</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.theverge.com/gadgets/1045877/why-i-bought-a-hisense-canvastv-over-a-samsung-frame-art-tv-black-friday-cyber-monday" target="_blank" rel="noopener" data-cat="zonghe" data-summary="那是黑色星期五的下午4点。我刚为我和丈夫布莱恩准备了两大盘感恩节剩菜，正准备坐到沙发上看佛罗里达大学和佛罗里达州立大学在大学橄榄球德比开场时的对决。" data-title="My Frame TV died on Black Friday, so I bought a Hisense instead" data-date="11-30 04:30" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">11-30 04:30</span>
          <span class="news-item-title">我的The Frame电视在黑色星期五那天坏了，所以我买了一台海信电视。</span>
          <span class="news-item-title-en">My Frame TV died on Black Friday, so I bought a Hisense instead</span>
          <span class="news-value-point">💡 那是黑色星期五的下午4点</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/laptops/deep-sale-on-dells-xps-13-drops-the-price-even-lower-to-just-usd499-99-save-usd50-and-get-twice-as-much-storage-at-best-buy" target="_blank" rel="noopener" data-cat="zonghe" data-summary="戴尔XPS 13的价格已降至仅499.99美元，现在存储空间增加了一倍，达到512GB。" data-title="Deep sale on Dell’s XPS 13 drops the price even lower to just $499.99" data-date="11-30 04:03" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">11-30 04:03</span>
          <span class="news-item-title">戴尔XPS 13大促，价格降至仅499.99美元</span>
          <span class="news-item-title-en">Deep sale on Dell’s XPS 13 drops the price even lower to just $499.99</span>
          <span class="news-value-point">💡 戴尔XPS 13的价格已降至仅499.99美元，现在存储空间增加了一倍，达到512GB</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/tech/1045947/runescape-breach" target="_blank" rel="noopener" data-cat="zonghe" data-summary="在开发商Jagex发现其系统遭到未经授权的访问后，《RuneScape》和《Old School RuneScape》于周六下线。该公司后来确认发生了一起数据泄露事件，数百万玩家的电子邮件地址以及可能经过哈希处理的密码和身份验证器信息被泄露。" data-title="RuneScape breached, dev says change your password ASAP" data-date="11-30 04:02" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">11-30 04:02</span>
          <span class="news-item-title">《RuneScape》遭黑客入侵，开发商建议玩家尽快更改密码</span>
          <span class="news-item-title-en">RuneScape breached, dev says change your password ASAP</span>
          <span class="news-value-point">💡 在开发商Jagex发现其系统遭到未经授权的访问后，《RuneScape》和《Old School RuneScape》于周六下线</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/gadgets/1045951/qobuz-cyber-monday-2026-deal-sale" target="_blank" rel="noopener" data-cat="zonghe" data-summary="每次做音频评测时，我都会用Qobuz流媒体播放音乐。在网络星期一，流媒体礼品卡可享高达20%的优惠，精选专辑下载可享高达60%的优惠。一如既往，您还可以免费试用流媒体服务30天。" data-title="Qobuz is my streaming service of choice and it’s on sale during Cyber Monday" data-date="11-30 04:00" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">11-30 04:00</span>
          <span class="news-item-title">Qobuz是我首选的流媒体服务，它在网络星期一期间有优惠</span>
          <span class="news-item-title-en">Qobuz is my streaming service of choice and it’s on sale during Cyber Monday</span>
          <span class="news-value-point">💡 每次做音频评测时，我都会用Qobuz流媒体播放音乐</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/gadgets/1043445/black-friday-best-cheap-tech-deals-under-100-2026" target="_blank" rel="noopener" data-cat="zonghe" data-summary="在这一年中的这个时候，由于假期旅行、礼物以及几乎所有东西的价格上涨，开支会迅速增加。幸运的是，您不必动用太多积蓄，就能享受一些超值的“网络星期一”优惠。" data-title="These are some of our favorite Cyber Monday deals under $100" data-date="11-30 03:48" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">11-30 03:48</span>
          <span class="news-item-title">以下是我们最喜爱的几款100美元以下的“网络星期一”特惠商品</span>
          <span class="news-item-title-en">These are some of our favorite Cyber Monday deals under $100</span>
          <span class="news-value-point">💡 在这一年中的这个时候，由于假期旅行、礼物以及几乎所有东西的价格上涨，开支会迅速增加</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/11/28/arts/music/mike-love-dead.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="他是乐队紧密和声的重要组成部分，为经典歌曲撰写了歌词，但因多次起诉乐队成员而招致粉丝的愤怒。" data-title="Mike Love, Polarizing and Litigious Beach Boys Singer, Dies at 85" data-date="11-30 03:44" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">11-30 03:44</span>
          <span class="news-item-title">备受争议且官司缠身的“海滩男孩”乐队歌手迈克·洛夫去世，享年85岁</span>
          <span class="news-item-title-en">Mike Love, Polarizing and Litigious Beach Boys Singer, Dies at 85</span>
          <span class="news-value-point">💡 他是乐队紧密和声的重要组成部分，为经典歌曲撰写了歌词，但因多次起诉乐队成员而招致粉丝的愤怒</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/11/29/arts/music/mike-love-brian-wilson-beach-boys.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="在乐队的真实历史和神话历史中，拉夫是布莱恩·威尔逊这位受创英雄的对手。他也曾是海滩男孩乐队成功的关键因素。" data-title="Mike Love Hated (and Relished) Being the Beach Boys’ ‘Villain’" data-date="11-30 03:30" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">11-30 03:30</span>
          <span class="news-item-title">迈克·洛夫既讨厌又喜欢当海滩男孩乐队的“坏蛋”</span>
          <span class="news-item-title-en">Mike Love Hated (and Relished) Being the Beach Boys’ ‘Villain’</span>
          <span class="news-value-point">💡 在乐队的真实历史和神话历史中，拉夫是布莱恩·威尔逊这位受创英雄的对手</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/11/29/arts/music/mike-love-beach-boys-songs.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Love喜欢杜-沃普风格的演唱，也喜欢他浪漫而欢快的歌词。" data-title="Mike Love’s 6 Essential Beach Boys Songs" data-date="11-30 03:27" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">11-30 03:27</span>
          <span class="news-item-title">迈克·洛夫的6首必听海滩男孩乐队歌曲</span>
          <span class="news-item-title-en">Mike Love’s 6 Essential Beach Boys Songs</span>
          <span class="news-value-point">💡 Love喜欢杜-沃普风格的演唱，也喜欢他浪漫而欢快的歌词</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/11/29/world/asia/gold-prices-mining-disease-tuberculosis-malaria-ebola.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="为了满足对这种贵金属空前高涨的需求，非法采矿活动蓬勃发展。矿场已成为世界上一些最致命疾病的滋生场所。" data-title="Record Gold Prices Are Fueling Deadly Disease Outbreaks" data-date="11-30 03:23" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">11-30 03:23</span>
          <span class="news-item-title">创纪录的金价正在助长致命疾病的爆发</span>
          <span class="news-item-title-en">Record Gold Prices Are Fueling Deadly Disease Outbreaks</span>
          <span class="news-value-point">💡 为了满足对这种贵金属空前高涨的需求，非法采矿活动蓬勃发展</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/desktops/gaming-pcs/hp-omen-35l-gaming-desktop-with-rtx-5080-and-64gb-of-ram-is-usd3-000-off-deep-46-percent-discount-makes-this-285k-based-system-one-of-the-best-5080-prebuilt-deals-at-usd3-499-99" target="_blank" rel="noopener" data-cat="zonghe" data-summary="在黑色星期五/网络星期一以 3,000 美元的价格入手惠普 Omen 35L 游戏台式机，现在仅需 3,499 美元。您将获得酷睿Ultra i9-285K处理器、64GB DDR5内存、RTX 5080 16GB显卡和2TB存储空间。对于一款性能强大的游戏主机来说，这个价格非常划算。" data-title="HP Omen 35L gaming desktop with RTX 5080 and 64GB of RAM is $3,000 off" data-date="11-30 03:17" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">11-30 03:17</span>
          <span class="news-item-title">配备 RTX 5080 和 64GB 内存的惠普 Omen 35L 游戏台式机现优惠 3000 美元</span>
          <span class="news-item-title-en">HP Omen 35L gaming desktop with RTX 5080 and 64GB of RAM is $3,000 off</span>
          <span class="news-value-point">💡 在黑色星期五/网络星期一以 3,000 美元的价格入手惠普 Omen 35L 游戏台式机，现在仅需 3,499 美元</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/rugby-union/france-vs-south-africa/report/111705" target="_blank" rel="noopener" data-cat="zonghe" data-summary="在一场史诗般的比赛的最后一回合中，Theo Attissogbe 达阵得分，法国队以 40-34 击败南非队，在特威克纳姆的安联体育场夺得首届国家锦标赛冠军。" data-title="France beat Springboks in epic Nations Championship final" data-date="11-30 03:00" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">11-30 03:00</span>
          <span class="news-item-title">法国队在史诗般的国家锦标赛决赛中击败南非春boks队</span>
          <span class="news-item-title-en">France beat Springboks in epic Nations Championship final</span>
          <span class="news-value-point">💡 在一场史诗般的比赛的最后一回合中，Theo Attissogbe 达阵得分，法国队以 40-34 击败南非队，在特威克纳姆的安联体育场夺得首届国…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/gadgets/1042512/best-black-friday-laptop-notebook-deals-2026" target="_blank" rel="noopener" data-cat="zonghe" data-summary="由于内存大涨价，笔记本电脑价格问题全年都是一个热门话题。我们看到现有型号的价格越来越高，新型号的价格也比上一代高，有时配置还更低。总体而言，2026 年不是一个好时机。" data-title="These Cyber Monday deals help take some of the sting out of buying a laptop" data-date="11-30 01:53" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">11-30 01:53</span>
          <span class="news-item-title">这些“网络星期一”优惠让购买笔记本电脑不再那么心疼</span>
          <span class="news-item-title-en">These Cyber Monday deals help take some of the sting out of buying a laptop</span>
          <span class="news-value-point">💡 由于内存大涨价，笔记本电脑价格问题全年都是一个热门话题</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/gadgets/1042744/best-black-friday-tv-deals-2026" target="_blank" rel="noopener" data-cat="zonghe" data-summary="我们大多数人都会花很多时间在电视上，无论是看电影、看电视剧、看新闻，还是玩游戏。这是身为科技爱好者的一部分。虽然它们是大宗消费品，但可以使用很多年。但最终，我们还是需要" data-title="Some of our favorite Sony, LG, and TCL TVs are over 50 percent off for Cyber Monday" data-date="11-30 01:46" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">11-30 01:46</span>
          <span class="news-item-title">我们最喜爱的索尼、LG和TCL电视在网络星期一有超过五折的优惠。</span>
          <span class="news-item-title-en">Some of our favorite Sony, LG, and TCL TVs are over 50 percent off for Cyber Monday</span>
          <span class="news-value-point">💡 我们大多数人都会花很多时间在电视上，无论是看电影、看电视剧、看新闻，还是玩游戏</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/f1/news/12040/13617913/qatar-gp-kimi-antonelli-wins-after-george-russell-slowed-by-debris-and-damage-on-mercedes-car-in-lusail-race" target="_blank" rel="noopener" data-cat="zonghe" data-summary="在卡塔尔大奖赛上，世界冠军基米·安东内利（Kimi Antonelli）凭借运气战胜了乔治·拉塞尔（George Russell），因为碎片造成的损坏减慢了他的梅赛德斯队友的赛车速度。" data-title="Antonelli wins Qatar GP after damage scuppers Russell" data-date="11-30 01:40" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">11-30 01:40</span>
          <span class="news-item-title">安东内利在拉塞尔受损后赢得卡塔尔大奖赛</span>
          <span class="news-item-title-en">Antonelli wins Qatar GP after damage scuppers Russell</span>
          <span class="news-value-point">💡 在卡塔尔大奖赛上，世界冠军基米·安东内利（Kimi Antonelli）凭借运气战胜了乔治·拉塞尔（George Russell），因为碎片造成…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/podcast/1045768/gopro-action-camera-version-history" target="_blank" rel="noopener" data-cat="zonghe" data-summary="GoPro的早期历程是硅谷故事的典型范例。一个人——尼克·伍德曼——迷恋上了一种新技术，凭借巧妙的构思和坚定的意志，打造了一家具有划时代意义的公司。GoPro的出现正值" data-title="How GoPro built a better action camera at the exact right time" data-date="11-30 01:14" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">11-30 01:14</span>
          <span class="news-item-title">GoPro如何恰到好处地打造出更出色的运动相机</span>
          <span class="news-item-title-en">How GoPro built a better action camera at the exact right time</span>
          <span class="news-value-point">💡 GoPro的早期历程是硅谷故事的典型范例</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-11-30 04:44（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
