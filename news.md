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
      <span>2026-12-29 16:53 抓取更新</span>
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
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×17 · BBC×12</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.chinanews.com.cn/gn/2026/12-29/10756675.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京12月29日电 (记者 马帅莎)12月29日，2027年第二届国防军工文博会新闻发布会在北京举行。记者从会上获悉，第二届国防军工文博会将以“铸百年军魂 砺大国重器”为主题实现全面升级，于2027年9月底至10月初在武汉举办。" data-title="第二届国防军工文博会将于2027年9月底至10月初在武汉举办" data-date="12-29 16:36" data-source="中国新闻网">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
        <span class="hero-featured-date">🕒 12-29 16:36</span>
      </div>
      <h2 class="hero-featured-title">第二届国防军工文博会将于2027年9月底至10月初在武汉举办</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.chinanews.com.cn/gn/2026/12-29/10756686.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="中新网12月29日电(燕新台)美国总统特朗普当地时间27日在社交媒体发文称，他不会签署《2026年出口管制现代化法案》，理由是“它没有必要，且会严重损害美中关系”。他强调，几乎所有芯片都是中国台湾制造。另据新加坡《联合早报》报道，特朗普还称，“无论你喜不喜欢，台湾都被所有人视为中国的一部分”。" data-title="特朗普接连称“中国台湾”，民进党崩溃一次又一次" data-date="12-29 16:43" data-source="中国新闻网">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
      </div>
      <p class="hero-sub-title">特朗普接连称“中国台湾”，民进党崩溃一次又一次</p>
    </a>
    <a class="hero-sub-card" href="https://www.bbc.co.uk/sport/football/articles/cq9vvm2yjp9yo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="BBC体育盘点了今年1月可能转会的几名中锋。" data-title="The potential striker signings that could save a club&#39;s season" data-date="12-29 16:21" data-source="BBC">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-bbc">🇬🇧 BBC</span>
      </div>
      <p class="hero-sub-title">可能拯救俱乐部赛季的潜在前锋签约</p>
    </a>
    <a class="hero-sub-card" href="https://www.chinanews.com.cn/sh/2026/12-29/10756677.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="这一年，那些令人感动的“重逢”(美丽中国·年终特别报道)" data-title="这一年，那些令人感动的“重逢”" data-date="12-29 16:50" data-source="中国新闻网">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
      </div>
      <p class="hero-sub-title">这一年，那些令人感动的“重逢”</p>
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
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-29/10756675.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京12月29日电 (记者 马帅莎)12月29日，2027年第二届国防军工文博会新闻发布会在北京举行。记者从会上获悉，第二届国防军工文博会将以“铸百年军魂 砺大国重器”为主题实现全面升级，于2027年9月底至10月初在武汉举办。" data-title="第二届国防军工文博会将于2027年9月底至10月初在武汉举办" data-date="12-29 16:36" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-29 16:36</span>
          <span class="news-item-title">第二届国防军工文博会将于2027年9月底至10月初在武汉举办</span>
          <span class="news-value-point">💡 中新网北京12月29日电 (记者 马帅莎)12月29日，2027年第二届国防军工文博会新闻发布会在北京举行</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-29/10756625.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="冬日的滇西，暖阳和煦。走进云南省腾冲市清水镇三家村中寨司莫拉佤族村，村民李发顺的农家餐馆里米香四溢，火炉上的大米粑粑滋滋作响，热气裹着香味飘向街边。“现在很幸福，在家就能做生意，日子越来越有奔头。”正在招呼客人的李发顺说。" data-title="【习声回响·聆听温暖中国】幸福古寨的欢声笑语" data-date="12-29 16:25" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-29 16:25</span>
          <span class="news-item-title">【习声回响·聆听温暖中国】幸福古寨的欢声笑语</span>
          <span class="news-value-point">💡 冬日的滇西，暖阳和煦</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-29/10756617.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="【本期导读】" data-title="【讲习所·2026和合共生】习近平：中国将长期成为各国可靠的合作伙伴" data-date="12-29 16:24" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-29 16:24</span>
          <span class="news-item-title">【讲习所·2026和合共生】习近平：中国将长期成为各国可靠的合作伙伴</span>
          <span class="news-value-point">💡 【本期导读】</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-29/10756613.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="世界变乱交织，人们为什么一次次走近中国？习近平主席的外交日程里，有维护和平的中国主张，有携手合作的真诚邀约，也有推动完善全球治理的务实行动。让对话延续，让机遇共享，让发展成果惠及更多人，一个开放自信的中国，正为世界注入更多稳定性和确定性。" data-title="经纬线·与中国同行，就是与未来同行" data-date="12-29 16:23" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-29 16:23</span>
          <span class="news-item-title">经纬线·与中国同行，就是与未来同行</span>
          <span class="news-value-point">💡 世界变乱交织，人们为什么一次次走近中国</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-29/10756560.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="从隔海遥望、书信寄情" data-title="海峡零距离｜台胞的回家路，今年更“短”了" data-date="12-29 16:20" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-29 16:20</span>
          <span class="news-item-title">海峡零距离｜台胞的回家路，今年更“短”了</span>
          <span class="news-value-point">💡 从隔海遥望、书信寄情</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/ck8771p0lw3yo/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="shizheng" data-summary="美国总统发动此次攻击的理由，将在未来几周内受到检验。" data-title="特朗普选择有限度空袭古巴，但下一步行动仍不明朗" data-date="12-29 16:16" data-source="BBC">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-29 16:16</span>
          <span class="news-item-title">特朗普选择有限度空袭古巴，但下一步行动仍不明朗</span>
          <span class="news-value-point">💡 美国总统发动此次攻击的理由，将在未来几周内受到检验</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-29/10756571.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="日本政府日前通过新版“安保三文件”，在扩张军备方面又迈出一步。西班牙国际法专家在接受总台记者采访时表示，日本不断扩军备武，不仅将加重日本自身的财政负担，也给地区安全局势带来更多不稳定因素。" data-title="国际法专家：应警惕日本扩军备武动向" data-date="12-29 15:34" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-29 15:34</span>
          <span class="news-item-title">国际法专家：应警惕日本扩军备武动向</span>
          <span class="news-value-point">💡 日本政府日前通过新版“安保三文件”，在扩张军备方面又迈出一步</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-29/10756594.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月29日电 当地时间12月28日，美国总统特朗普在社交媒体上发文称，在其指示下，美军已对古巴发动精确打击。" data-title="美国古巴紧张关系升级：一年来，特朗普政府如何一步步走向动武？" data-date="12-29 15:28" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-29 15:28</span>
          <span class="news-item-title">美国古巴紧张关系升级：一年来，特朗普政府如何一步步走向动武？</span>
          <span class="news-value-point">💡 中新网12月29日电 当地时间12月28日，美国总统特朗普在社交媒体上发文称，在其指示下，美军已对古巴发动精确打击</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cm622zq01ljno/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="shizheng" data-summary="一些专家质疑，古巴军方是否具备对美国本土构成威胁的技术能力。" data-title="特朗普称古巴的无人机与武器构成威胁，分析人士怎说？" data-date="12-29 13:23" data-source="BBC">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-29 13:23</span>
          <span class="news-item-title">特朗普称古巴的无人机与武器构成威胁，分析人士怎说？</span>
          <span class="news-value-point">💡 一些专家质疑，古巴军方是否具备对美国本土构成威胁的技术能力</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-29/10756402.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中国日报网12月28日电 日本正以前所未有的速度推进军事扩张，而这一进程的代价与阴影，正深深投射在那些最接近军事设施、也最清楚战争代价的普通民众身上。" data-title="【世界说】日本创纪录防卫预算背后的裂痕：广岛不安与冲绳之痛" data-date="12-29 13:13" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-29 13:13</span>
          <span class="news-item-title">【世界说】日本创纪录防卫预算背后的裂痕：广岛不安与冲绳之痛</span>
          <span class="news-value-point">💡 中国日报网12月28日电 日本正以前所未有的速度推进军事扩张，而这一进程的代价与阴影，正深深投射在那些最接近军事设施、也最清楚战争代价的普通民众…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-29/10756506.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="当地时间12月29日，美国国务院更新古巴旅行警告，将古巴的旅行警告级别从此前级别上调至3级，即“重新考虑是否前往”，并新增“社会动荡”风险提示。" data-title="美国务院更新古巴旅行警告" data-date="12-29 12:56" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-29 12:56</span>
          <span class="news-item-title">美国务院更新古巴旅行警告</span>
          <span class="news-value-point">💡 当地时间12月29日，美国国务院更新古巴旅行警告，将古巴的旅行警告级别从此前级别上调至3级，即“重新考虑是否前往”，并新增“社会动荡”风险提示</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-29/10756497.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="当地时间12月28日，美国航空公司宣布，暂停所有往返古巴的航班，暂停期限至2027年1月1日。公司表示，如果美国联邦航空管理局届时解除相关空域限制，预计将于2027年1月2日恢复航班运营。" data-title="美国航空暂停往返古巴航班至2027年1月1日" data-date="12-29 12:20" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-29 12:20</span>
          <span class="news-item-title">美国航空暂停往返古巴航班至2027年1月1日</span>
          <span class="news-value-point">💡 当地时间12月28日，美国航空公司宣布，暂停所有往返古巴的航班，暂停期限至2027年1月1日</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/28/us/politics/cuba-strike-donroe-doctrine.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="The bombing of drone and missile stores in Havana reflected President Trump’s version of the Monroe Doctrine: “The bottom line is, they will do as we say.”" data-title="Tactical Necessity or Strategic Ploy, Cuba Strike Serves Trump’s Hemispheric Vision" data-date="12-29 11:01" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-29 11:01</span>
          <span class="news-item-title">Tactical Necessity or Strategic Ploy, Cuba Strike Serves Trump’s Hemispheric Vision</span>
          <span class="news-value-point">💡 The bombing of drone and missile stores in Havana reflected President Tr…</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cr15534dyvejo/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="shizheng" data-summary="这一年，中国未公布举行大型围台军演，但持续透过灰色地带行动对台施压。台湾则持续强化防卫准备，并首次实施移动网络降速演练。BBC中文回顾2026年台湾的重要事件与发展。" data-title="2026台湾回顾：安全压力持续、AI带动经济、九合一选举" data-date="12-29 08:27" data-source="BBC">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-29 08:27</span>
          <span class="news-item-title">2026台湾回顾：安全压力持续、AI带动经济、九合一选举</span>
          <span class="news-value-point">💡 这一年，中国未公布举行大型围台军演，但持续透过灰色地带行动对台施压</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/ckz74xyy5202o/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="shizheng" data-summary="在美国总统特朗普曾连续数周预言古巴政权即将垮台之后，华府对哈瓦那一处军事基地发动了袭击。我们来听听专家们如何解读此事对古巴有何意味。" data-title="美国对古巴策动“精准打击”后 会发生什么事？" data-date="12-29 08:26" data-source="BBC">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-29 08:26</span>
          <span class="news-item-title">美国对古巴策动“精准打击”后 会发生什么事？</span>
          <span class="news-value-point">💡 在美国总统特朗普曾连续数周预言古巴政权即将垮台之后，华府对哈瓦那一处军事基地发动了袭击</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-29/10756686.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="中新网12月29日电(燕新台)美国总统特朗普当地时间27日在社交媒体发文称，他不会签署《2026年出口管制现代化法案》，理由是“它没有必要，且会严重损害美中关系”。他强调，几乎所有芯片都是中国台湾制造。另据新加坡《联合早报》报道，特朗普还称，“无论你喜不喜欢，台湾都被所有人视为中国的一部分”。" data-title="特朗普接连称“中国台湾”，民进党崩溃一次又一次" data-date="12-29 16:43" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-29 16:43</span>
          <span class="news-item-title">特朗普接连称“中国台湾”，民进党崩溃一次又一次</span>
          <span class="news-value-point">💡 中新网12月29日电(燕新台)美国总统特朗普当地时间27日在社交媒体发文称，他不会签署《2026年出口管制现代化法案》，理由是“它没有必要，且会…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/049/223.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 29 日消息，深度操作系统昨日发布 deepin 27 前瞻，提出打造面向各类 AI Agent 的操作系统安全底座 ——Agent OS。该方案围绕系统上下文、任务执行、权限管理、记忆和安全审计等能力展开，希望通过操作系统层面的统一管理，让不同 Agent 在获得系统能力的同时，受到可追踪、可撤销的权限约束。据深度 deepin 官方介绍，小 U 同学已经历多个版本迭代：1.0 主要提供 AI 问答能力，2.0 开始支持文档编写和应用调用，3.0 则进一步具备任务规划与执行能力。随着 Agent 从提供建议转向直接操作电脑，如何获取完整上下文、保证任务稳定执行、管理权限以及追踪操作记录，成为系统层面需要解决的问题。deepin 将 Agent OS 定义为操作系统内部专" data-title="深度 deepin 27 系统前瞻：锚定 Agent OS，计划向 ChatGPT、Claude、WorkBuddy 等智能体开放系统上下文与安全能力" data-date="12-29 16:20" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-29 16:20</span>
          <span class="news-item-title">深度 deepin 27 系统前瞻：锚定 Agent OS，计划向 ChatGPT、Claude、WorkBuddy 等智能体开放系统上下文与安全能力</span>
          <span class="news-value-point">💡 IT之家 12 月 29 日消息，深度操作系统昨日发布 deepin 27 前瞻，提出打造面向各类 AI Agent 的操作系统安全底座 ——A…</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cwm22y797r2lo/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="keji" data-summary="特朗普（Donald Trump；川普）表态拒绝签署国会通过的芯片出口管制法案，却又不愿否决。他强调美中关系与农民利益优先，并把台湾芯片说成“中国（台湾！）制造”。他是否真正在意的是短期贸易成果与稀土杠杆？而台湾是否被当成美中谈判的筹码？" data-title="特朗普拒签芯片管制法案：对北京示好，还是把台湾当筹码？" data-date="12-29 13:47" data-source="BBC">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-29 13:47</span>
          <span class="news-item-title">特朗普拒签芯片管制法案：对北京示好，还是把台湾当筹码？</span>
          <span class="news-value-point">💡 特朗普（Donald Trump</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/28/ais-gift-to-workers-in-2027-could-be-more-security-holes-to-patch/" target="_blank" rel="noopener" data-cat="keji" data-summary="人工智能尚未带来就业灾难，但它正在挤压初级程序员的生存空间，同时创造了建筑工作，并可能增加对网络威胁防御人才的需求。" data-title="AI’s gift to workers in 2027 could be more security holes to patch" data-date="12-29 06:30" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-29 06:30</span>
          <span class="news-item-title">2027年，人工智能可能为员工带来的“礼物”是更多需要修补的安全漏洞</span>
          <span class="news-item-title-en">AI’s gift to workers in 2027 could be more security holes to patch</span>
          <span class="news-value-point">💡 人工智能尚未带来就业灾难，但它正在挤压初级程序员的生存空间，同时创造了建筑工作，并可能增加对网络威胁防御人才的需求</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/28/openai-thinks-perplexity-could-help-put-a-speed-limit-on-ai-researchers-see-some-blind-spots/" target="_blank" rel="noopener" data-cat="keji" data-summary="困惑度提供了一种准确衡量前沿人工智能模型能力的方法，但它并不像听起来那么简单。" data-title="Can a word-guessing game keep AI under control?" data-date="12-29 05:27" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-29 05:27</span>
          <span class="news-item-title">猜词游戏能控制人工智能吗？</span>
          <span class="news-item-title-en">Can a word-guessing game keep AI under control?</span>
          <span class="news-value-point">💡 困惑度提供了一种准确衡量前沿人工智能模型能力的方法，但它并不像听起来那么简单</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/28/when-openai-ships-your-roadmap-5-lessons-for-ai-founders-in-2027/" target="_blank" rel="noopener" data-cat="keji" data-summary="随着OpenAI和Anthropic进军新市场，一位风险投资家和两位科技公司高管分享了五条经验，供希望在2027年保持竞争力并取得成功的AI初创企业创始人借鉴。" data-title="When OpenAI ships your roadmap: 5 lessons for AI founders in 2027" data-date="12-29 04:33" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-29 04:33</span>
          <span class="news-item-title">当 OpenAI 发布其路线图时：2027 年人工智能创始人的 5 大经验教训</span>
          <span class="news-item-title-en">When OpenAI ships your roadmap: 5 lessons for AI founders in 2027</span>
          <span class="news-value-point">💡 随着OpenAI和Anthropic进军新市场，一位风险投资家和两位科技公司高管分享了五条经验，供希望在2027年保持竞争力并取得成功的AI初创…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-powered-traffic-lights-cause-gridlock-in-montreal-suburb-during-holiday-shopping-rush-city-officials-claim-traffic-volume-overwhelmed-system-undergoing-pilot-program" target="_blank" rel="noopener" data-cat="keji" data-summary="在节假日高峰期，一个由人工智能驱动的交通信号灯控制系统导致蒙特利尔郊区一个繁忙的十字路口发生交通拥堵。圣热罗姆市政府官员将这一故障归咎于一个关键路口的车流量超出预期。" data-title="AI-powered traffic lights cause gridlock in Montréal suburb during holiday shopping rush — city officials claim traffic volume overwhelmed system undergoing pilot program" data-date="12-29 04:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-29 04:00</span>
          <span class="news-item-title">假期购物高峰期，蒙特利尔郊区因人工智能交通信号灯而出现交通拥堵——市政府官员称，车流量过大，导致正在试运行的系统不堪重负</span>
          <span class="news-item-title-en">AI-powered traffic lights cause gridlock in Montréal suburb during holiday shopping rush — city officials claim traffic volume overwhelmed system undergoing pilot program</span>
          <span class="news-value-point">💡 在节假日高峰期，一个由人工智能驱动的交通信号灯控制系统导致蒙特利尔郊区一个繁忙的十字路口发生交通拥堵</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/donald-trump-says-he-wont-sign-or-veto-new-ai-chip-restrictions-on-china-but-its-set-to-become-law-anyway-bundled-ai-legislation-will-pass-in-2027-with-veto-proof-majority" target="_blank" rel="noopener" data-cat="keji" data-summary="《人工智能监督法案》、《芯片安全法案》和《MATCH法案》即使没有特朗普的批准也将成为法律。" data-title="Donald Trump says he won’t sign or veto new AI chip restrictions on China, but it’s set to become law anyway" data-date="12-29 02:38" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-29 02:38</span>
          <span class="news-item-title">唐纳德·特朗普表示，他不会签署或否决针对中国的新的人工智能芯片限制，但该法案仍将成为法律。</span>
          <span class="news-item-title-en">Donald Trump says he won’t sign or veto new AI chip restrictions on China, but it’s set to become law anyway</span>
          <span class="news-value-point">💡 《人工智能监督法案》、《芯片安全法案》和《MATCH法案》即使没有特朗普的批准也将成为法律</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/china-calls-for-international-cooperation-in-new-all-encompassing-ai-bill-draft-guardrails-have-been-in-development-since-2017" target="_blank" rel="noopener" data-cat="keji" data-summary="中国最高立法机构即将审议一项全面的人工智能法律草案，该草案旨在统一现有规则，设立监督机构，并为国内外人工智能制定分级安全标准。该法律预计将于明年通过。" data-title="China calls for ‘international cooperation’ in new all-encompassing 81-article law" data-date="12-29 02:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-29 02:00</span>
          <span class="news-item-title">中国在新颁布的包含81条的全面性法律中呼吁“国际合作”</span>
          <span class="news-item-title-en">China calls for ‘international cooperation’ in new all-encompassing 81-article law</span>
          <span class="news-value-point">💡 中国最高立法机构即将审议一项全面的人工智能法律草案，该草案旨在统一现有规则，设立监督机构，并为国内外人工智能制定分级安全标准</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/big-tech/u-s-sanctioned-irish-kinahan-cartel-allegedly-bribed-senior-nvidia-employee-for-ai-chips-for-middle-eastern-supply-chain-report-cites-usd100-000-cash-payment-perks-and-fixer-photo" target="_blank" rel="noopener" data-cat="keji" data-summary="有传言称，英伟达的一名高级员工因被贿赂而泄露了该公司的AI芯片，因此英伟达的中东供应链可能已被基纳汉犯罪集团渗透。" data-title="U.S.-sanctioned Irish Kinahan cartel allegedly bribed senior Nvidia employee for AI chips for Middle Eastern supply chain" data-date="12-29 01:35" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-29 01:35</span>
          <span class="news-item-title">据称，受到美国制裁的爱尔兰基纳汉犯罪集团贿赂英伟达高级员工，以获取用于中东供应链的人工智能芯片。</span>
          <span class="news-item-title-en">U.S.-sanctioned Irish Kinahan cartel allegedly bribed senior Nvidia employee for AI chips for Middle Eastern supply chain</span>
          <span class="news-value-point">💡 有传言称，英伟达的一名高级员工因被贿赂而泄露了该公司的AI芯片，因此英伟达的中东供应链可能已被基纳汉犯罪集团渗透</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/motherboards/asrock-shows-off-new-intel-z990-motherboards-other-pc-components-ahead-of-ces-2027-next-gen-boards-520hz-triple-mode-gaming-monitor-3-000w-supply-and-more-teased-before-the-show-opens" target="_blank" rel="noopener" data-cat="keji" data-summary="映泰的“抢先看”让我们对 2027 年 CES 展会充满期待。从 PCIe 插槽上方配备 M.2 插槽的新款 Z990 主板，到超大功率的 3000W 电源、新款显示器和一体机，我们在 CES 上将忙得不可开交。" data-title="ASRock shows off new Intel Z990 motherboards, other PC components ahead of CES 2027" data-date="12-29 00:50" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-29 00:50</span>
          <span class="news-item-title">华擎在CES 2027前展示新款英特尔Z990主板及其他PC组件</span>
          <span class="news-item-title-en">ASRock shows off new Intel Z990 motherboards, other PC components ahead of CES 2027</span>
          <span class="news-value-point">💡 映泰的“抢先看”让我们对 2027 年 CES 展会充满期待</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/anthropic-engineer-says-claude-should-be-allowed-to-kill-in-some-circumstances-compares-lethal-ai-autonomy-to-police-military-and-congressionally-authorized-acts-of-war" target="_blank" rel="noopener" data-cat="keji" data-summary="在一条现已删除的X帖文中，Anthropic工程师Michael Graczyk表示，Claude“在某些情况下应被允许杀戮”，并应设置类似于警察、军队或政府所采用的防护措施。该帖子的核心内容是Anthropic的……" data-title="Anthropic engineer says Claude &#39;should be allowed to kill in some circumstances&#39;" data-date="12-29 00:27" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-29 00:27</span>
          <span class="news-item-title">Anthropic工程师表示，在某些情况下，“应允许Claude杀人”</span>
          <span class="news-item-title-en">Anthropic engineer says Claude 'should be allowed to kill in some circumstances'</span>
          <span class="news-value-point">💡 在一条现已删除的X帖文中，Anthropic工程师Michael Graczyk表示，Claude“在某些情况下应被允许杀戮”，并应设置类似于警…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/power-supplies/cooler-master-mwe-gold-1000-v4-power-supply-review" target="_blank" rel="noopener" data-cat="keji" data-summary="酷冷至尊将第四代MWE Gold的功率提升至1000W，保留了GPU Shield和紧凑型140mm机箱，同时以合理的价格获得了Cybenetics铂金认证。" data-title="Cooler Master MWE Gold 1000 V4 power supply review: Platinum certified, accurately priced" data-date="12-29 00:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-29 00:00</span>
          <span class="news-item-title">酷冷至尊MWE Gold 1000 V4电源评测：铂金认证，定价合理</span>
          <span class="news-item-title-en">Cooler Master MWE Gold 1000 V4 power supply review: Platinum certified, accurately priced</span>
          <span class="news-value-point">💡 酷冷至尊将第四代MWE Gold的功率提升至1000W，保留了GPU Shield和紧凑型140mm机箱，同时以合理的价格获得了Cybeneti…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/048/808.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 28 日消息，据美通社（PR Newswire）于美国东部时间 12 月 28 日发布的官方新闻稿，LG Innotek CEO 文赫洙（Moon Hyuksoo）当天宣布将参加 CES 2027 消费电子展，发布多款面向物理 AI（Physical AI）时代的机器人与自动驾驶创新解决方案。CES 2027 将于 2027 年 1 月 6 日至 9 日在美国拉斯维加斯举行，LG Innotek 将在拉斯维加斯会议中心（LVCC）西厅入口处设立展位，集中展出约 40 款融合传感、连接、边缘 AI 计算与控制等底层核心技术的物理 AI 产品。LG Innotek 相关负责人表示，此次展出的设计目标是展示公司在整个物理 AI 生态中的综合解决方案能力，覆盖从识别物体、处理信息" data-title="LG Innotek 将在 CES 2027 展出约 40 款物理 AI 产品，含人形机器人掌心镜头" data-date="12-28 23:15" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-28 23:15</span>
          <span class="news-item-title">LG Innotek 将在 CES 2027 展出约 40 款物理 AI 产品，含人形机器人掌心镜头</span>
          <span class="news-value-point">💡 IT之家 12 月 28 日消息，据美通社（PR Newswire）于美国东部时间 12 月 28 日发布的官方新闻稿，LG Innotek C…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/ai-artificial-intelligence/1062867/trump-export-controls-modernization-act" target="_blank" rel="noopener" data-cat="keji" data-summary="正如CNBC此前报道的那样，唐纳德·特朗普总统表示，他不会签署一项限制中国获得先进人工智能芯片的出口管制法案，但他将允许该法案成为法律。特朗普周日在Truth Social上发帖称，这项新立法“m" data-title="Trump refuses to sign tougher AI export control bill — but will let it become law" data-date="12-28 23:13" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-28 23:13</span>
          <span class="news-item-title">特朗普拒绝签署更严厉的人工智能出口管制法案，但将让其成为法律</span>
          <span class="news-item-title-en">Trump refuses to sign tougher AI export control bill — but will let it become law</span>
          <span class="news-value-point">💡 正如CNBC此前报道的那样，唐纳德·特朗普总统表示，他不会签署一项限制中国获得先进人工智能芯片的出口管制法案，但他将允许该法案成为法律</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cq9vvm2yjp9yo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="BBC体育盘点了今年1月可能转会的几名中锋。" data-title="The potential striker signings that could save a club&#39;s season" data-date="12-29 16:21" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-29 16:21</span>
          <span class="news-item-title">可能拯救俱乐部赛季的潜在前锋签约</span>
          <span class="news-item-title-en">The potential striker signings that could save a club's season</span>
          <span class="news-value-point">💡 BBC体育盘点了今年1月可能转会的几名中锋</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-29/10756564.shtml" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="当地时间12月28日，海军“吉祥方舟”号医院船结束在肯尼亚为期7天的友好访问，起航前往下一站，这是中国海军医院船继2010年“和谐使命”系列任务首次远航后，时隔16年第二次来到肯尼亚蒙巴萨港。" data-title="“Hakuna Matata！”跨越山海的祝福，续写中肯情谊" data-date="12-29 15:32" data-source="中国新闻网">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-29 15:32</span>
          <span class="news-item-title">“Hakuna Matata！”跨越山海的祝福，续写中肯情谊</span>
          <span class="news-value-point">💡 当地时间12月28日，海军“吉祥方舟”号医院船结束在肯尼亚为期7天的友好访问，起航前往下一站，这是中国海军医院船继2010年“和谐使命”系列任务…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13628095/premier-league-watch-every-game-of-midweek-matchweek-18-festive-fixtures-on-sky-sports-and-stream-with-no-contract-on-now" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="The festive football continues with a full midweek round of Premier League fixtures on December 29 and 30 – and you can watch every match on Sky Sports." data-title="How to watch every midweek PL game on Sky Sports this week" data-date="12-29 15:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-29 15:00</span>
          <span class="news-item-title">How to watch every midweek PL game on Sky Sports this week</span>
          <span class="news-value-point">💡 The festive football continues with a full midweek round of Premier Leag…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13628095/premier-league-watch-every-game-of-midweek-matchweek-18-festive-fixtures-on-sky-sports-and-stream-with-no-contract-on-now" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="The festive football continues with a full midweek round of Premier League fixtures on December 29 and 30 – and you can watch every match on Sky Sports." data-title="How to watch every midweek PL game on Sky Sports this week" data-date="12-29 15:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-29 15:00</span>
          <span class="news-item-title">How to watch every midweek PL game on Sky Sports this week</span>
          <span class="news-value-point">💡 The festive football continues with a full midweek round of Premier Leag…</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cqvggey73kp7o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="BBC Sport analyses the circumstances that might dictate Arsenal&#39;s transfer business next month and in future windows." data-title="Youth, exits and a left-side issue - Arsenal&#39;s transfer dilemmas" data-date="12-29 14:53" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-29 14:53</span>
          <span class="news-item-title">年轻球员、离队和左路问题——阿森纳的转会困境</span>
          <span class="news-item-title-en">Youth, exits and a left-side issue - Arsenal's transfer dilemmas</span>
          <span class="news-value-point">💡 BBC Sport analyses the circumstances that might dictate Arsenal's transf…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13628206/rayan-cherki-considering-his-future-at-manchester-city-after-losing-starting-place-paper-talk" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="周二报纸的热门报道和转移谣言……" data-title="Papers: Cherki considering his Man City future" data-date="12-29 06:15" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-29 06:15</span>
          <span class="news-item-title">媒体报道：切尔基正在考虑他在曼城的未来</span>
          <span class="news-item-title-en">Papers: Cherki considering his Man City future</span>
          <span class="news-value-point">💡 周二报纸的热门报道和转移谣言……</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13628206/rayan-cherki-considering-his-future-at-manchester-city-after-losing-starting-place-paper-talk" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="周二报纸的热门报道和转移谣言……" data-title="Papers: Cherki considering his Man City future" data-date="12-29 06:15" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-29 06:15</span>
          <span class="news-item-title">媒体报道：切尔基正在考虑他在曼城的未来</span>
          <span class="news-item-title-en">Papers: Cherki considering his Man City future</span>
          <span class="news-value-point">💡 周二报纸的热门报道和转移谣言……</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c6jrr8v1y9e5o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="首席足球记者菲尔·麦克纳尔蒂（Phil McNulty）表示，埃弗顿的缺席老板是俱乐部最新危机的核心，但主教练大卫·莫耶斯（David Moyes）也难辞其咎。" data-title="Everton owners at heart of crisis - but Moyes must also take blame" data-date="12-29 03:25" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-29 03:25</span>
          <span class="news-item-title">埃弗顿老板身陷危机漩涡——但莫耶斯也难辞其咎</span>
          <span class="news-item-title-en">Everton owners at heart of crisis - but Moyes must also take blame</span>
          <span class="news-value-point">💡 首席足球记者菲尔·麦克纳尔蒂（Phil McNulty）表示，埃弗顿的缺席老板是俱乐部最新危机的核心，但主教练大卫·莫耶斯（David Moye…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13628176/should-players-get-a-red-card-for-feigning-injury-after-mason-mount-and-ousmane-diomande-went-down-in-man-utd-vs-nottingham-forest" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在曼联与诺丁汉森林的激烈对决之后，是否该对假摔的球员出示红牌了？" data-title="Should players be sent off for feigning injury?" data-date="12-29 01:48" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-29 01:48</span>
          <span class="news-item-title">球员假摔是否应被罚下场？</span>
          <span class="news-item-title-en">Should players be sent off for feigning injury?</span>
          <span class="news-value-point">💡 在曼联与诺丁汉森林的激烈对决之后，是否该对假摔的球员出示红牌了</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13628176/should-players-get-a-red-card-for-feigning-injury-after-mason-mount-and-ousmane-diomande-went-down-in-man-utd-vs-nottingham-forest" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在曼联与诺丁汉森林的激烈对决之后，是否该对假摔的球员出示红牌了？" data-title="Should players be sent off for feigning injury?" data-date="12-29 01:48" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-29 01:48</span>
          <span class="news-item-title">球员假摔是否应被罚下场？</span>
          <span class="news-item-title-en">Should players be sent off for feigning injury?</span>
          <span class="news-value-point">💡 在曼联与诺丁汉森林的激烈对决之后，是否该对假摔的球员出示红牌了</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cqzrrl5lxvlgo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="如果出售阿马德·迪亚洛能为毛里西奥·波切蒂诺的球队筹集资金，曼联愿意考虑下个月出售他。" data-title="Man Utd transfer stance could open door to Amad exit" data-date="12-29 01:25" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-29 01:25</span>
          <span class="news-item-title">曼联的转会立场可能为阿马德的离队敞开大门</span>
          <span class="news-item-title-en">Man Utd transfer stance could open door to Amad exit</span>
          <span class="news-value-point">💡 如果出售阿马德·迪亚洛能为毛里西奥·波切蒂诺的球队筹集资金，曼联愿意考虑下个月出售他</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c6700jl72718o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="BBC体育足球专家克里斯·萨顿（Chris Sutton）将与超级巨星DJ保罗·奥肯福尔德（Paul Oakenfold）以及BBC读者和人工智能一较高下，预测英超联赛周中赛程的结果。" data-title="Sutton&#39;s predictions v superstar DJ Paul Oakenfold" data-date="12-29 00:21" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-29 00:21</span>
          <span class="news-item-title">萨顿的预测与超级明星DJ保罗·奥肯福尔德的对决</span>
          <span class="news-item-title-en">Sutton's predictions v superstar DJ Paul Oakenfold</span>
          <span class="news-value-point">💡 BBC体育足球专家克里斯·萨顿（Chris Sutton）将与超级巨星DJ保罗·奥肯福尔德（Paul Oakenfold）以及BBC读者和人工智…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13628032/premier-league-talking-points-as-spurs-face-brighton-test-man-utd-chase-back-to-back-wins-aston-villa-and-liverpool-prepare-for-shoot-out" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="PL talking points: Spurs attack face tough test as pressure ramps up on Moyes" data-title="PL talking points: Spurs attack face tough test as pressure ramps up on Moyes" data-date="12-28 23:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-28 23:30</span>
          <span class="news-item-title">英超联赛谈论要点：随着莫耶斯面临的压力不断加大，热刺的进攻将面临严峻考验</span>
          <span class="news-item-title-en">PL talking points: Spurs attack face tough test as pressure ramps up on Moyes</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c64gg9rz24pxo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="BBC体育首席足球撰稿人菲尔·麦克纳尔蒂（Phil McNulty）对本赛季迄今为止英超联赛的每支球队发表了自己的看法。" data-title="McNulty&#39;s Premier League half-term report: How have teams fared so far?" data-date="12-28 20:02" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-28 20:02</span>
          <span class="news-item-title">麦克纳尔蒂的英超联赛中期报告：各球队迄今表现如何？</span>
          <span class="news-item-title-en">McNulty's Premier League half-term report: How have teams fared so far?</span>
          <span class="news-value-point">💡 BBC体育首席足球撰稿人菲尔·麦克纳尔蒂（Phil McNulty）对本赛季迄今为止英超联赛的每支球队发表了自己的看法</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025492/man-utd-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Man Utd latest: Tielemans backs Rashford to play &#39;massive&#39; role after ending goal drought" data-title="Man Utd latest: Tielemans backs Rashford to play &#39;massive&#39; role after ending goal drought" data-date="12-28 20:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-28 20:00</span>
          <span class="news-item-title">曼联最新消息：蒂勒曼斯支持拉什福德在结束进球荒后发挥“巨大”作用</span>
          <span class="news-item-title-en">Man Utd latest: Tielemans backs Rashford to play 'massive' role after ending goal drought</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-29/10756677.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="这一年，那些令人感动的“重逢”(美丽中国·年终特别报道)" data-title="这一年，那些令人感动的“重逢”" data-date="12-29 16:50" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-29 16:50</span>
          <span class="news-item-title">这一年，那些令人感动的“重逢”</span>
          <span class="news-value-point">💡 这一年，那些令人感动的“重逢”(美丽中国·年终特别报道)</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/29/world/middleeast/hezbollah-rebuilding-syria.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Bashar al-Assad’s fall in Syria was seen as a blow for the Lebanese militants and their backer, Iran. A Times investigation found that Hezbollah used the wreckage of the regime to rebuild." data-title="Hezbollah Rebuilt With Aid of Ousted Assad’s Regime’s Arms in Syria" data-date="12-29 16:45" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-29 16:45</span>
          <span class="news-item-title">Hezbollah Rebuilt With Aid of Ousted Assad’s Regime’s Arms in Syria</span>
          <span class="news-value-point">💡 Bashar al-Assad’s fall in Syria was seen as a blow for the Lebanese mili…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-29/10756676.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新社上海12月29日电 (记者 李姝征)记者12月29日从上海市公安局获悉，2026年上海刑事案件发案数持续下降，已连续12年实现命案全破、连续9年实现两抢案件全破。" data-title="上海连续12年命案全破 2026年反诈挽损逾45亿元" data-date="12-29 16:36" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-29 16:36</span>
          <span class="news-item-title">上海连续12年命案全破 2026年反诈挽损逾45亿元</span>
          <span class="news-value-point">💡 中新社上海12月29日电 (记者 李姝征)记者12月29日从上海市公安局获悉，2026年上海刑事案件发案数持续下降，已连续12年实现命案全破、连…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/049/225.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 29 日消息，企查查 App 显示，近日，追觅科技（苏州）有限公司新增 642 条知产出质记录，类型均为商标，出质期限自 2026 年 12 月 16 日至 2031 年 12 月 14 日，涉及“追觅”“DREAME”“DREAMEBOT”等核心标识，覆盖机械设备、科学仪器、广告销售等多个类别。相关页面显示，本次出质人为追觅科技（苏州）有限公司，质权人为京东科技信息技术有限公司。值得关注的是，本次集中出质距 12 月 22 日京东集团宣布决定向追觅科技注资仅隔 5 天，引发外界对其是否为纾困交易提供担保安排的关注。综合IT之家此前报道，今年 12 月 22 日，京东集团发布声明称，决定向追觅科技注资，帮助其缓解阶段性资金压力、恢复经营连续性。京东表示，追觅当前困境已牵涉" data-title="追觅将 642 个商标质押给京东" data-date="12-29 16:33" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-29 16:33</span>
          <span class="news-item-title">追觅将 642 个商标质押给京东</span>
          <span class="news-value-point">💡 IT之家 12 月 29 日消息，企查查 App 显示，近日，追觅科技（苏州）有限公司新增 642 条知产出质记录，类型均为商标，出质期限自 2…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-29/10756513.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新社北京12月29日电 纸短情长暖雪域，嘱托如炬领征程。2026年岁末，在国家广播电视总局“记录新时代”纪录片精品项目支持下，由西藏自治区广播电视局选题策划、中国新闻社制作出品的5集纪录片《收信之后的日子》于12月29日起播出。" data-title="中新社推出5集纪录片《收信之后的日子》" data-date="12-29 16:20" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-29 16:20</span>
          <span class="news-item-title">中新社推出5集纪录片《收信之后的日子》</span>
          <span class="news-value-point">💡 中新社北京12月29日电 纸短情长暖雪域，嘱托如炬领征程</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/049/222.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 29 日消息，外设品牌 EPOMAKER 当地时间 28 日宣布推出 TH108 V2 PRO MAX 机械键盘。这一型号采用全配列设计，方向键上方集成 2.0&quot; 320×240 屏幕，支持三模连接。TH108 V2 PRO MAX 外壳为 ABS 塑料材质，提供 6° 倾角；内部为 Gasket 固定结构，搭配 1.2mm PCB、横向开槽 PC 定位板、5 层阻尼填充，集成下灯位背光，支持轴体热插拔；配备 10000mAh 电池。其在 USB-C 模式下回报率可达 1kHz，延迟 3ms；2.4GHz 模式回报率 1kHz，延迟 5ms；蓝牙模式回报率 125Hz，延迟 15ms。该键盘可选云玉轴或海盐静音轴；原装键帽遵循原厂 (CHERRY) 高度配置，主色调位置为" data-title="EPOMAKER 推出 TH108 V2 PRO MAX 全配列三模机械键盘，集成 2.0&quot; 屏幕" data-date="12-29 16:19" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-29 16:19</span>
          <span class="news-item-title">EPOMAKER 推出 TH108 V2 PRO MAX 全配列三模机械键盘，集成 2.0" 屏幕</span>
          <span class="news-value-point">💡 IT之家 12 月 29 日消息，外设品牌 EPOMAKER 当地时间 28 日宣布推出 TH108 V2 PRO MAX 机械键盘</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-29/10756645.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网南昌12月29日电 (朱莹)29日，江西省安全生产治本攻坚三年行动新闻发布会在南昌举行。据了解，2024年至2026年11月，江西省共发生生产安全事故1882起、死亡1604人，较前三年同期分别下降28.77%、19.4%；发生较大事故40起、死亡135人，分别下降20%、27.42%。" data-title="江西生产安全事故起数较前三年同期下降28.77%" data-date="12-29 16:14" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-29 16:14</span>
          <span class="news-item-title">江西生产安全事故起数较前三年同期下降28.77%</span>
          <span class="news-value-point">💡 中新网南昌12月29日电 (朱莹)29日，江西省安全生产治本攻坚三年行动新闻发布会在南昌举行</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-29/10756640.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新社上海12月29日电 (记者 李姝征)为“自证清白”，身处海外的中国留学生被诈骗分子诱骗回国，提取现金、购买黄金等贵重物品，再将其寄送或交给指定人员。" data-title="上海警方披露针对海外留学生新骗局：诱骗回国取现、购金" data-date="12-29 16:14" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-29 16:14</span>
          <span class="news-item-title">上海警方披露针对海外留学生新骗局：诱骗回国取现、购金</span>
          <span class="news-value-point">💡 中新社上海12月29日电 (记者 李姝征)为“自证清白”，身处海外的中国留学生被诈骗分子诱骗回国，提取现金、购买黄金等贵重物品，再将其寄送或交给…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/049/210.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 29 日消息，酷态科 CP25 电能块（单 C 线）现已在京东上架，该产品内置 20000mAh 电芯，提供 55W 功率，采用 2C+1A 设计，定价为 179 元，其中岩灰配色将于 1 月 1 日 10 点发售，月白配色后续发售。该产品延续酷态科家族式外观，整体造型圆润，尺寸为 125x72x31.9mm，重量 369g，正面配备数显屏，顶部配备了一根 13 厘米长度 USB-C 55W 自带线、USB-C 55W 接口、USB-A 33W 接口。IT之家附产品参数：" data-title="酷态科 CP25 电能块（单 C 线）上架：55W 功率，2C+1A 设计，20000mAh 售 179 元" data-date="12-29 16:14" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-29 16:14</span>
          <span class="news-item-title">酷态科 CP25 电能块（单 C 线）上架：55W 功率，2C+1A 设计，20000mAh 售 179 元</span>
          <span class="news-value-point">💡 IT之家 12 月 29 日消息，酷态科 CP25 电能块（单 C 线）现已在京东上架，该产品内置 20000mAh 电芯，提供 55W 功率，…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/049/180.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 29 日消息，制造商 AMIIBA 阿米巴现已推出一款 Ferra 机箱，该产品提供黑白双色可选，定价为 1280 元。该机箱尺寸为 458 × 215 × 327 mm，含磁流体模块时尺寸为 458 × 242 × 327 mm，前面板选用带有立体凹凸纹理的木质饰面，侧板则为大面积网格通风孔设计，前脸右上角嵌入一枚圆形透明玻璃磁流体展示模块。官方强调，该产品的磁流体模块具备磁力感应与声音响应两种交互模式，用户可通过随附磁铁靠近玻璃表面实时改变磁流体形态，也能依靠内置拾音器捕捉环境声音使磁流体随声律动。该机箱支持 Micro-ATX 与 Mini-ITX 主板，设有 4 个扩展插槽，CPU 散热器限高 182 mm，显卡最长支持 430 mm，存储位支持 1 块 3.5" data-title="阿米巴 Ferra 机箱国行上市：独特磁流体展示模块、支持 360mm 冷排，1280 元" data-date="12-29 16:05" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-29 16:05</span>
          <span class="news-item-title">阿米巴 Ferra 机箱国行上市：独特磁流体展示模块、支持 360mm 冷排，1280 元</span>
          <span class="news-value-point">💡 IT之家 12 月 29 日消息，制造商 AMIIBA 阿米巴现已推出一款 Ferra 机箱，该产品提供黑白双色可选，定价为 1280 元</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/049/179.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 29 日消息，中央广播电视总台《2027 年春节联欢晚会》分会场发布活动于今日举行，2027 年总台羊年春晚分会场官宣：山西 · 太原江西 · 南昌广东 · 广州甘肃 · 敦煌表里山河，锦绣太原！2027 年总台春晚将在山西太原设立分会场！百年风华，初心如炬！2027 年总台春晚将在江西南昌设立分会场！千年商都，花开四季！2027 年总台春晚将在广东广州设立分会场！人类敦煌，心向往之！2027 年总台春晚将在甘肃敦煌设立分会场！综合IT之家此前报道，2027 年总台羊年春晚以“绵绵吉祥 喜气洋洋”为主题，在绵绵岁月中传承中华文脉，在洋洋喜气中礼赞锦绣山河。2027 年总台春晚主标识“绵绵吉祥纹”，取羊角扶摇之姿，纹样舒展回旋，寓意乘势而上、奋发向前；三只羊角纹样环环相接，" data-title="2027 年总台羊年春晚分会场官宣：太原、南昌、广州、敦煌" data-date="12-29 16:04" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-29 16:04</span>
          <span class="news-item-title">2027 年总台羊年春晚分会场官宣：太原、南昌、广州、敦煌</span>
          <span class="news-value-point">💡 IT之家 12 月 29 日消息，中央广播电视总台《2027 年春节联欢晚会》分会场发布活动于今日举行，2027 年总台羊年春晚分会场官宣：山西…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/049/178.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 29 日消息，贺岁电影《熊出没 · 我们》今日发布定档预告及海报，正式官宣定档 2027 年 2 月 6 日（大年初一）全国上映。熊二醒来后被告知熊大已经离开十年，而自己的记忆却与现实存在矛盾。此次定档预告进一步揭示了熊大的新身份及寻找过程中的更多故事线索。在预告片中，熊二踏上寻找熊大的旅程，却发现熊大似乎已经变了模样。预告显示，熊大离开狗熊岭已有十年，如今摇身一变成为顶流歌手，登上摇滚演唱会舞台，还解锁了其他全新身份。面对舞台上陌生的熊大，熊二显得十分震惊。预告中，光头强也有了新身份，成为大老板；毛毛的性格则变得更加张狂。新角色吉拉以赫爻族族长的身份登场，并帮助熊二寻找熊大。随着吉拉介入，熊大的命运似乎发生改变，熊二能否找回记忆中熟悉的哥哥，成为影片故事的一大悬念。此外" data-title="《熊出没》系列第 13 部新春电影《我们》定档 2027 大年初一：熊大变身顶流歌手，光头强成为大老板" data-date="12-29 16:04" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-29 16:04</span>
          <span class="news-item-title">《熊出没》系列第 13 部新春电影《我们》定档 2027 大年初一：熊大变身顶流歌手，光头强成为大老板</span>
          <span class="news-value-point">💡 IT之家 12 月 29 日消息，贺岁电影《熊出没 · 我们》今日发布定档预告及海报，正式官宣定档 2027 年 2 月 6 日（大年初一）全国…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/nfl/news/12040/13623739/2026nfl-playoff-picture-afc-nfc-seedings-schedule-uk-times-and-how-to-watch-on-road-to-super-bowl-lxi-at-sofi-stadium-in-inglewood-california" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Which teams are on course to reach the 2026 NFL playoffs? We look at the standings on the road to Super Bowl LXI in Inglewood, California..." data-title="2026 NFL playoff picture: Panthers above Giants in NFC" data-date="12-29 16:00" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-29 16:00</span>
          <span class="news-item-title">2026 NFL playoff picture: Panthers above Giants in NFC</span>
          <span class="news-value-point">💡 Which teams are on course to reach the 2026 NFL playoffs? We look at the…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/cricket/live-blog/12040/13628240/south-africa-vs-england-second-test-day-four-live-latest-cricket-score-updates-video-and-analysis-as-joe-roots-side-play-at-centurion" target="_blank" rel="noopener" data-cat="zonghe" data-summary="South Africa lead over England passes 400 in second Test LIVE!" data-title="South Africa lead over England passes 400 in second Test LIVE!" data-date="12-29 15:40" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-29 15:40</span>
          <span class="news-item-title">South Africa lead over England passes 400 in second Test LIVE!</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/c3lyyde0qg17o/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zonghe" data-summary="百老汇音乐剧《汉密尔顿》原计划2027年赴中国北京、上海等地巡演，但剧组日前宣布演出未获批，香港档期亦被取消。当局未有告知原因。" data-title="音乐剧《汉密尔顿》中国巡演未获批，谈推翻专制成禁忌？" data-date="12-29 15:34" data-source="BBC">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-29 15:34</span>
          <span class="news-item-title">音乐剧《汉密尔顿》中国巡演未获批，谈推翻专制成禁忌？</span>
          <span class="news-value-point">💡 百老汇音乐剧《汉密尔顿》原计划2027年赴中国北京、上海等地巡演，但剧组日前宣布演出未获批，香港档期亦被取消</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-29 16:53（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
