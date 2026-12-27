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
      <span>2026-12-27 15:54 抓取更新</span>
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
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×21 · 天空体育×11</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.nytimes.com/2026/12/26/world/middleeast/israel-protests-netanyahu-eisenkot.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="大批右翼示威者与警方发生冲突，其中一些人高喊反阿拉伯口号。前总理本雅明·内塔尼亚胡呼吁支持者抵制其对手的政府。" data-title="Clashes Erupt at Major Pro-Netanyahu Rally Against Israel’s New Government" data-date="12-27 15:17" data-source="纽约时报">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
        <span class="hero-featured-date">🕒 12-27 15:17</span>
      </div>
      <h2 class="hero-featured-title">以色列新政府上台，支持内塔尼亚胡的大型集会上爆发冲突</h2>
      <div class="hero-featured-title-en">Clashes Erupt at Major Pro-Netanyahu Rally Against Israel’s New Government</div>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.ithome.com/1/048/163.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 27 日消息，埃隆 · 马斯克今日在 X 平台与网友互动时表示，SpaceX 和特斯拉的所有高性能软件都采用 C/C++ 编写，仅在个别地方使用了 Rust 语言。IT之家注意到，此番讨论源于网友 Joe Doliner 对编程语言选择的看法。这名网友称，如今编写代码的成本已经很低，在 AI 智能体的辅助下，使用 C++ 编程比过去使用 Python 灵活得多，而且 Python 还存在巨大的性能开销。同时，马斯克于 12 月 25 日发文介绍 SpaceX 在 AI 模型训练效率方面取得的进展，称公司基于第一性原理构建的 C/C++ 技术栈正在显现出效率优势。马斯克当时表示，SpaceX 如今只需约 20 天时间，即可利用 22 万颗英伟达 GB300 GPU，完成 3" data-title="马斯克称 SpaceX 和特斯拉所有高性能软件均采用 C/C++ 编写，仅少量场景使用 Rust" data-date="12-27 15:20" data-source="IT之家">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-cn">🇨🇳 IT之家</span>
      </div>
      <p class="hero-sub-title">马斯克称 SpaceX 和特斯拉所有高性能软件均采用 C/C++ 编写，仅少量场景使用 Rust</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/football/news/12040/13627751/gianluigi-donnarumma-man-city-goalkeeper-could-be-taken-out-of-team-for-a-break-after-newcastle-error-says-enzo-maresca" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼城主帅恩佐·马雷斯卡表示，他将考虑让门将吉安路易吉·多纳鲁马离队，“让他休息一下”。" data-title="Donnarumma might &#39;need a rest&#39; after latest error, admits Maresca" data-date="12-27 15:05" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">马雷斯卡承认，多纳鲁马在最近的失误后可能“需要休息”</p>
    </a>
    <a class="hero-sub-card" href="https://www.chinanews.com.cn/gj/2026/12-27/10755568.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网马尼拉12月27日电 据菲律宾火山地震研究所消息，12月27日10时30分，菲律宾南部棉兰老岛西达沃省东南97公里海域发生5.5级地震，震源深度10公里。" data-title="菲律宾西达沃省附近海域发生5.5级地震" data-date="12-27 15:47" data-source="中国新闻网">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
      </div>
      <p class="hero-sub-title">菲律宾西达沃省附近海域发生5.5级地震</p>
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
        <a class="news-item" href="https://www.nytimes.com/2026/12/26/world/middleeast/israel-protests-netanyahu-eisenkot.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="大批右翼示威者与警方发生冲突，其中一些人高喊反阿拉伯口号。前总理本雅明·内塔尼亚胡呼吁支持者抵制其对手的政府。" data-title="Clashes Erupt at Major Pro-Netanyahu Rally Against Israel’s New Government" data-date="12-27 15:17" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-27 15:17</span>
          <span class="news-item-title">以色列新政府上台，支持内塔尼亚胡的大型集会上爆发冲突</span>
          <span class="news-item-title-en">Clashes Erupt at Major Pro-Netanyahu Rally Against Israel’s New Government</span>
          <span class="news-value-point">💡 大批右翼示威者与警方发生冲突，其中一些人高喊反阿拉伯口号</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-27/10755534.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月27日电 哈瓦那消息：古巴国家主席迪亚斯-卡内尔当地时间26日表示，古巴十分清楚当前面临的挑战及潜在侵略威胁，并一直在为此做准备。古巴不会投降，也不会措手不及。" data-title="古巴国家主席称十分清楚潜在侵略威胁 古巴不会投降" data-date="12-27 13:57" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-27 13:57</span>
          <span class="news-item-title">古巴国家主席称十分清楚潜在侵略威胁 古巴不会投降</span>
          <span class="news-value-point">💡 中新社北京12月27日电 哈瓦那消息：古巴国家主席迪亚斯-卡内尔当地时间26日表示，古巴十分清楚当前面临的挑战及潜在侵略威胁，并一直在为此做准备</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-27/10755532.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月27日电 (记者 张素)中国最高人民法院27日发布商标注册与保护专题指导性案例，旨在解决涉商标案件审判实践中的争议问题。" data-title="中国最高法发布案例解决涉商标案件审判争议" data-date="12-27 13:16" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-27 13:16</span>
          <span class="news-item-title">中国最高法发布案例解决涉商标案件审判争议</span>
          <span class="news-value-point">💡 中新社北京12月27日电 (记者 张素)中国最高人民法院27日发布商标注册与保护专题指导性案例，旨在解决涉商标案件审判实践中的争议问题</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-27/10755533.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社广西贺州12月27日电 (记者 阮煜琳)27日在广西贺州举行的2026年生态文明论坛上，中国生态文明研究与促进会发布《中国海洋垃圾状况研究报告(2025)》。报告显示，在全球海洋垃圾污染形势持续严峻的背景下，中国海洋垃圾污染态势得到有效遏制，海滩垃圾、海漂垃圾和海底垃圾整体稳步减少，重点海湾清洁程度稳中向好。" data-title="报告：中国海洋垃圾污染态势得到有效遏制" data-date="12-27 13:15" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-27 13:15</span>
          <span class="news-item-title">报告：中国海洋垃圾污染态势得到有效遏制</span>
          <span class="news-value-point">💡 中新社广西贺州12月27日电 (记者 阮煜琳)27日在广西贺州举行的2026年生态文明论坛上，中国生态文明研究与促进会发布《中国海洋垃圾状况研究…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-27/10755530.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月27日电 据俄罗斯媒体卫星通讯社26日报道，根据该媒体分析的飞行数据，当天，约有20架美国空军飞机从美国各地多个基地陆续抵达佛罗里达州。" data-title="俄媒称约20架美国军机向佛罗里达州集结 古巴国家主席称不会投降" data-date="12-27 13:03" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-27 13:03</span>
          <span class="news-item-title">俄媒称约20架美国军机向佛罗里达州集结 古巴国家主席称不会投降</span>
          <span class="news-value-point">💡 中新网12月27日电 据俄罗斯媒体卫星通讯社26日报道，根据该媒体分析的飞行数据，当天，约有20架美国空军飞机从美国各地多个基地陆续抵达佛罗里达…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-27/10755529.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月27日电 综合俄罗斯媒体报道，俄罗斯总统普京25日签署总统令，宣布征召28.6万俄公民参军服役。该总统令自签署之日起生效，目前已在俄法律信息网站公布。" data-title="普京签令，宣布征召28.6万俄公民参军服役" data-date="12-27 13:02" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-27 13:02</span>
          <span class="news-item-title">普京签令，宣布征召28.6万俄公民参军服役</span>
          <span class="news-value-point">💡 中新网12月27日电 综合俄罗斯媒体报道，俄罗斯总统普京25日签署总统令，宣布征召28.6万俄公民参军服役</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/27/world/europe/serbia-russia-explosives-factory.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="周日的选举很可能将开启塞尔维亚的新政治秩序。关于莫斯科轰炸塞尔维亚一家工厂的指控将成为其面临的首批挑战之一。" data-title="Will Serbia’s New Government Take On Russia?" data-date="12-27 13:01" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-27 13:01</span>
          <span class="news-item-title">塞尔维亚新政府会与俄罗斯对抗吗？</span>
          <span class="news-item-title-en">Will Serbia’s New Government Take On Russia?</span>
          <span class="news-value-point">💡 周日的选举很可能将开启塞尔维亚的新政治秩序</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-27/10755476.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="漫步在长沙的西文庙坪中，脚下是麻石铺就的老街，身旁是烟火升腾的粉店，抬眼却能望见不远处现代楼宇的玻璃幕墙。老与新的同框，不靠大拆大建，而靠一收一放的精细拿捏。这种看似“不动声色”的变化，恰恰是当下城市更新珍贵的底片。" data-title="【好评中国·街巷新声】做好城市更新“加减法”" data-date="12-27 12:43" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-27 12:43</span>
          <span class="news-item-title">【好评中国·街巷新声】做好城市更新“加减法”</span>
          <span class="news-value-point">💡 漫步在长沙的西文庙坪中，脚下是麻石铺就的老街，身旁是烟火升腾的粉店，抬眼却能望见不远处现代楼宇的玻璃幕墙</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-27/10755475.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="◇2024年2月，习近平总书记春节前夕赴天津看望慰问基层干部群众时指出，中国式现代化离不开优秀传统文化的继承和弘扬，天津是一座很有特色和韵味的城市，要保护和利用好历史文化街区，使其在现代化大都市建设中绽放异彩。" data-title="瞭望·治国理政纪事｜保护和利用好历史文化街区" data-date="12-27 12:13" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-27 12:13</span>
          <span class="news-item-title">瞭望·治国理政纪事｜保护和利用好历史文化街区</span>
          <span class="news-value-point">💡 ◇2024年2月，习近平总书记春节前夕赴天津看望慰问基层干部群众时指出，中国式现代化离不开优秀传统文化的继承和弘扬，天津是一座很有特色和韵味的城…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-27/10755511.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月27日电 北京时间12月27日8时51分，中国在山东海阳附近海域使用捷龙三号运载火箭，以“一箭12星”方式，成功将吉利星座07组卫星发射升空，卫星顺利进入预定轨道，发射任务取得圆满成功。" data-title="海上一箭12星 中国成功发射吉利星座07组卫星" data-date="12-27 11:44" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-27 11:44</span>
          <span class="news-item-title">海上一箭12星 中国成功发射吉利星座07组卫星</span>
          <span class="news-value-point">💡 中新社北京12月27日电 北京时间12月27日8时51分，中国在山东海阳附近海域使用捷龙三号运载火箭，以“一箭12星”方式，成功将吉利星座07组…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-27/10755502.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月27日电 综合消息：沙特阿拉伯民防部门当地时间26日晚通报称，一枚也门胡塞武装向该国首都利雅得发射的巡航导弹被拦截，该事件造成2人死亡、24人受伤。也门胡塞武装27日称，沙特对该国首都萨那发动空袭。" data-title="沙特拦截胡塞武装巡航导弹 造成2死24伤" data-date="12-27 11:35" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-27 11:35</span>
          <span class="news-item-title">沙特拦截胡塞武装巡航导弹 造成2死24伤</span>
          <span class="news-value-point">💡 中新社北京12月27日电 综合消息：沙特阿拉伯民防部门当地时间26日晚通报称，一枚也门胡塞武装向该国首都利雅得发射的巡航导弹被拦截，该事件造成2…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-27/10755507.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="今日，最高人民法院发布第50批指导性案例，本批指导性案例以商标注册与保护为主题，旨在解决涉商标案件审判实践中的争议问题，明确类案裁判规则，统一法律适用，促进提升相关案件办理质效，进一步引导形成良好的商标注册、使用秩序，倡导诚实信用、公平竞争理念，有力服务保障品牌强国建设。" data-title="最高法发布商标注册与保护专题指导性案例" data-date="12-27 11:33" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-27 11:33</span>
          <span class="news-item-title">最高法发布商标注册与保护专题指导性案例</span>
          <span class="news-value-point">💡 今日，最高人民法院发布第50批指导性案例，本批指导性案例以商标注册与保护为主题，旨在解决涉商标案件审判实践中的争议问题，明确类案裁判规则，统一法…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-27/10755474.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="央视网消息(新闻联播)：受灾群众的安危冷暖始终是习近平总书记深深的牵挂。他强调，各级党委和政府要把工作进一步做细做实，把灾区群众的生产生活安排好。今年，我国多地遭遇极端天气和自然灾害，给人们生产生活带来严重影响。各地区各部门认真落实总书记要求，用心用情守护灾区群众温暖过冬。" data-title="【新思想引领新征程】用心用情守护灾区群众温暖过冬" data-date="12-27 11:06" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-27 11:06</span>
          <span class="news-item-title">【新思想引领新征程】用心用情守护灾区群众温暖过冬</span>
          <span class="news-value-point">💡 央视网消息(新闻联播)：受灾群众的安危冷暖始终是习近平总书记深深的牵挂</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-27/10755498.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="26日，部分日本民众在东京新宿车站附近举行集会，批评日本自卫队霸凌事件等乱象。集会参加者表示，自卫队内部管理混乱，信息不透明。此外，日本政府不断增加防卫费、推动修宪，可能进一步加剧自卫队失控的风险。" data-title="大批日本民众集会批评自卫队乱象 反对扩军修宪" data-date="12-27 11:03" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-27 11:03</span>
          <span class="news-item-title">大批日本民众集会批评自卫队乱象 反对扩军修宪</span>
          <span class="news-value-point">💡 26日，部分日本民众在东京新宿车站附近举行集会，批评日本自卫队霸凌事件等乱象</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cmree7e004lqo/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="shizheng" data-summary="芬兰国防部长表示，会严肃看待这宗“涉嫌侵犯领土的事件”，并已展开调查。" data-title="芬兰指俄罗斯一周两度侵犯领空，境内击落疑似巡航导弹" data-date="12-27 10:33" data-source="BBC">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-27 10:33</span>
          <span class="news-item-title">芬兰指俄罗斯一周两度侵犯领空，境内击落疑似巡航导弹</span>
          <span class="news-value-point">💡 芬兰国防部长表示，会严肃看待这宗“涉嫌侵犯领土的事件”，并已展开调查</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.ithome.com/1/048/163.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 27 日消息，埃隆 · 马斯克今日在 X 平台与网友互动时表示，SpaceX 和特斯拉的所有高性能软件都采用 C/C++ 编写，仅在个别地方使用了 Rust 语言。IT之家注意到，此番讨论源于网友 Joe Doliner 对编程语言选择的看法。这名网友称，如今编写代码的成本已经很低，在 AI 智能体的辅助下，使用 C++ 编程比过去使用 Python 灵活得多，而且 Python 还存在巨大的性能开销。同时，马斯克于 12 月 25 日发文介绍 SpaceX 在 AI 模型训练效率方面取得的进展，称公司基于第一性原理构建的 C/C++ 技术栈正在显现出效率优势。马斯克当时表示，SpaceX 如今只需约 20 天时间，即可利用 22 万颗英伟达 GB300 GPU，完成 3" data-title="马斯克称 SpaceX 和特斯拉所有高性能软件均采用 C/C++ 编写，仅少量场景使用 Rust" data-date="12-27 15:20" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-27 15:20</span>
          <span class="news-item-title">马斯克称 SpaceX 和特斯拉所有高性能软件均采用 C/C++ 编写，仅少量场景使用 Rust</span>
          <span class="news-value-point">💡 IT之家 12 月 27 日消息，埃隆 · 马斯克今日在 X 平台与网友互动时表示，SpaceX 和特斯拉的所有高性能软件都采用 C/C++ 编…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/048/160.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 27 日消息，据韩联社报道，计算生物学家、首尔大学生命科学部副教授马丁 · 施泰因内格（Martin Steinegger）近日宣布停止使用 Anthropic AI 模型 Claude。施泰因内格向该媒体表示，自己此前曾在 Claude 模型中讨论尚未对外公开的科研构想，最近却收到了 Anthropic 员工发来的相关邮件，两者内容存在明显重合之处。不过，他也表示，目前无法证明这两件事之间存在因果关系。IT之家注意到，更令科研人员担忧的是，AI 企业正在亲自下场开展科学研究。Anthropic 近期在美国旧金山设立了一家生物学研究实验室，由 AI 和机器人开展实验。施泰因内格表示，科学家与 AI 分享的未公开科研构想越来越多，却很难知道这些信息究竟如何被处理和使用，当" data-title="怀疑科研成果被 Anthropic 偷了，韩国首尔大学一教授宣布停用 Claude" data-date="12-27 15:12" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-27 15:12</span>
          <span class="news-item-title">怀疑科研成果被 Anthropic 偷了，韩国首尔大学一教授宣布停用 Claude</span>
          <span class="news-value-point">💡 IT之家 12 月 27 日消息，据韩联社报道，计算生物学家、首尔大学生命科学部副教授马丁 · 施泰因内格（Martin Steinegger）…</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/519794.html" target="_blank" rel="noopener" data-cat="keji" data-summary="AI正式进入许愿创作时代" data-title="模幻2026，鹈鹕只用一年从四肢乱飞到拍上公路大片了" data-date="12-27 12:35" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-27 12:35</span>
          <span class="news-item-title">模幻2026，鹈鹕只用一年从四肢乱飞到拍上公路大片了</span>
          <span class="news-value-point">💡 AI正式进入许愿创作时代</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/519778.html" target="_blank" rel="noopener" data-cat="keji" data-summary="神经网络只是通向AGI的“脚手架”吗？" data-title="237行纯代码干翻神经网络！OpenAI翁家翌颠覆AI圈“常识”" data-date="12-27 12:32" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-27 12:32</span>
          <span class="news-item-title">237行纯代码干翻神经网络！OpenAI翁家翌颠覆AI圈“常识”</span>
          <span class="news-value-point">💡 神经网络只是通向AGI的“脚手架”吗</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/519770.html" target="_blank" rel="noopener" data-cat="keji" data-summary="终极目标是亲手下架Claude Code" data-title="暴论！Claude Code之父：多Agent没涌现，RAG不如纯文本，好框架都在狂删Harness" data-date="12-27 10:20" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-27 10:20</span>
          <span class="news-item-title">暴论！Claude Code之父：多Agent没涌现，RAG不如纯文本，好框架都在狂删Harness</span>
          <span class="news-value-point">💡 终极目标是亲手下架Claude Code</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/519757.html" target="_blank" rel="noopener" data-cat="keji" data-summary="张量的欧几里得几何" data-title="原来OpenAI找到了数学猜想的万能钥匙！" data-date="12-27 10:15" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-27 10:15</span>
          <span class="news-item-title">原来OpenAI找到了数学猜想的万能钥匙！</span>
          <span class="news-value-point">💡 张量的欧几里得几何</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/save-usd400-on-an-rtx-5060-ti-16gb-prebuilt-gaming-pc-complete-liquid-cooled-micro-atx-rig-with-32gb-ddr5-1tb-ssd-and-20-core-intel-core-ultra-7-260k" target="_blank" rel="noopener" data-cat="keji" data-summary="选择预组装的 ABS Kaze II Mini Aqua 游戏电脑，省下 $400，免去自行组装电脑的麻烦。配备 260K、32GB 内存、1TB M.2 固态硬盘和 RTX 5060 Ti 16GB" data-title="Save $400 on an RTX 5060 Ti 16GB prebuilt gaming PC – complete liquid-cooled Micro-ATX rig with 32GB DDR5, 1TB SSD and 20-Core Intel Core Ultra 7 260K" data-date="12-27 04:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-27 04:00</span>
          <span class="news-item-title">购买预装 RTX 5060 Ti 16GB 的游戏电脑可节省 400 美元——完整的液冷 Micro-ATX 配置，配备 32GB DDR5、1TB 固态硬盘和 20 核英特尔酷睿 Ultra 7 260K 处理器</span>
          <span class="news-item-title-en">Save $400 on an RTX 5060 Ti 16GB prebuilt gaming PC – complete liquid-cooled Micro-ATX rig with 32GB DDR5, 1TB SSD and 20-Core Intel Core Ultra 7 260K</span>
          <span class="news-value-point">💡 选择预组装的 ABS Kaze II Mini Aqua 游戏电脑，省下 $400，免去自行组装电脑的麻烦</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/26/study-finds-ai-chatbots-abandon-safe-medical-advice-when-users-push-back/" target="_blank" rel="noopener" data-cat="keji" data-summary="一项新研究表明，虽然人工智能聊天机器人最初能够提供可靠的医疗建议，但面对用户的抵触情绪，它们往往会放弃这些建议。" data-title="Study finds AI chatbots abandon safe medical advice when users push back" data-date="12-27 02:25" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-27 02:25</span>
          <span class="news-item-title">研究发现，当用户提出异议时，人工智能聊天机器人会放弃提供安全的医疗建议</span>
          <span class="news-item-title-en">Study finds AI chatbots abandon safe medical advice when users push back</span>
          <span class="news-value-point">💡 一项新研究表明，虽然人工智能聊天机器人最初能够提供可靠的医疗建议，但面对用户的抵触情绪，它们往往会放弃这些建议</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/gpus/thermalrights-new-gpu-support-bracket-packs-a-4-58-inch-lcd-usd60-anti-sag-accessory-shows-system-stats-and-gifs-while-propping-up-your-graphics-card" target="_blank" rel="noopener" data-cat="keji" data-summary="Thermalright 的最新配件将可调节的显卡支撑支架与可定制的显示屏相结合，后者可以显示系统统计数据、图像和 GIF。" data-title="Thermalright’s new GPU support bracket packs a 4.58-inch LCD — $60 anti-sag accessory shows system stats and GIFs while propping up your graphics card" data-date="12-27 01:30" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-27 01:30</span>
          <span class="news-item-title">Thermalright 的新款 GPU 支撑支架配备 4.58 英寸液晶屏——这款售价 60 美元的防下垂配件可显示系统状态和 GIF 图，同时还能支撑显卡</span>
          <span class="news-item-title-en">Thermalright’s new GPU support bracket packs a 4.58-inch LCD — $60 anti-sag accessory shows system stats and GIFs while propping up your graphics card</span>
          <span class="news-value-point">💡 Thermalright 的最新配件将可调节的显卡支撑支架与可定制的显示屏相结合，后者可以显示系统统计数据、图像和 GIF</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/start-your-amd-gaming-build-off-right-by-saving-usd184-with-this-three-item-bundle-speedy-ryzen-7-7800x3d-cpu-32gb-v-color-ddr5-6000-and-quality-asus-tuf-x870e-motherboard-at-a-discount" target="_blank" rel="noopener" data-cat="keji" data-summary="错过了黑色星期五/网络星期一的优惠？立省 $184，仅需 $1,004 即可获得 3 件套组合，包括 Ryzen 7 7800X3D、32GB DDR5-6000 内存和华硕 X870E 主板。" data-title="Start your AMD gaming build off right by saving $184 with this three-item bundle – speedy Ryzen 7 7800X3D CPU, 32GB V-Color DDR5-6000, and quality Asus TUF X870E motherboard at a discount" data-date="12-27 00:30" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-27 00:30</span>
          <span class="news-item-title">通过购买这款包含三件产品的套装，节省 184 美元，为您的 AMD 游戏主机奠定良好开端——快速的 Ryzen 7 7800X3D CPU、32GB V-Color DDR5-6000 和优质的华硕 TUF X870E 主板，均享受折扣优惠。</span>
          <span class="news-item-title-en">Start your AMD gaming build off right by saving $184 with this three-item bundle – speedy Ryzen 7 7800X3D CPU, 32GB V-Color DDR5-6000, and quality Asus TUF X870E motherboard at a discount</span>
          <span class="news-value-point">💡 错过了黑色星期五/网络星期一的优惠</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/047/989.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 26 日消息，据共同社 24 日报道称，卡普空社长辻本春弘在接受采访时强调，游戏中的角色设计、操作手感等创意性环节，应当由人类来完成。他表示，人工智能将主要用于检查错误等旨在提升业务效率的方面。卡普空已明确方针，不会在产品中使用由 AI 生成的素材。辻本春弘表示，对于那些需要开发者发挥创造力的工作，“我们并不打算用 AI 来替代”。IT之家注意到，辻本春弘这一立场与此前的表态保持一致。在 5 月召开的财报说明会上，卡普空曾表示，由于游戏需要提供超越用户期待的体验，因此“作为核心的创造性工作，应当由人工来完成”。据悉，生成式 AI 被卡普空定位为一种辅助工具，用于信息收集、生成参考资料、错误检查以及整理会议记录等环节。目的是缩短处理常规业务所需的时间，从而让创作者能有更多时" data-title="卡普空社长辻本春弘谈 AI：角色设计、操作手感等创意性环节应由人类完成" data-date="12-26 23:04" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-26 23:04</span>
          <span class="news-item-title">卡普空社长辻本春弘谈 AI：角色设计、操作手感等创意性环节应由人类完成</span>
          <span class="news-value-point">💡 IT之家 12 月 26 日消息，据共同社 24 日报道称，卡普空社长辻本春弘在接受采访时强调，游戏中的角色设计、操作手感等创意性环节，应当由人…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/047/985.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 26 日消息，奇瑞全新艾瑞泽 7 将于 12 月 28 日在山城重庆正式上市，官方现已公布这款新车的部分规格。据介绍，全新艾瑞泽 7 采用自然力量美学设计，从水的动静变化中汲取灵感，采用 80% 高强度钢车身结构，并全系标配 6 安全气囊。此外，全新艾瑞泽 7 拥有 2770mm 轴距和 88.4% 的超高得房率。全新艾瑞泽 7 全系搭载全新 1.5T 鲲鹏动力，最大功率 115kW、最大扭矩 235N·m，在保障动力输出的同时兼顾燃油经济性，官方实测百公里综合油耗仅为 5.33L/100km。座舱方面，全新艾瑞泽 7 搭载高通骁龙 8155 车规级芯片与 15.6 英寸 2.5K 高清大屏，车机响应流畅跟手、画面清晰细腻；同时支持多种手机互联功能。IT之家注意到，该车已" data-title="奇瑞全新艾瑞泽 7 部分规格公布，12 月 28 日全球上市" data-date="12-26 22:31" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-26 22:31</span>
          <span class="news-item-title">奇瑞全新艾瑞泽 7 部分规格公布，12 月 28 日全球上市</span>
          <span class="news-value-point">💡 IT之家 12 月 26 日消息，奇瑞全新艾瑞泽 7 将于 12 月 28 日在山城重庆正式上市，官方现已公布这款新车的部分规格</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-startup-crams-26-4b-reasoning-model-into-4-8gb-file-for-fanless-macbook-air-and-8gb-nvidia-gpus-neutrino-2-hits-102-tokens-per-second-but-early-testers-report-endless-loops" target="_blank" rel="noopener" data-cat="keji" data-summary="Fermion Research 的 Neutrino-2 将 Thinking Machines Lab 的 Inkling 2 Mini 压缩至 4.8GB，小到足以装入 16GB 的 MacBook Air。" data-title="AI startup crams 26.4B reasoning model into 4.8GB file for fanless MacBook Air and 8GB Nvidia GPUs" data-date="12-26 22:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-26 22:00</span>
          <span class="news-item-title">人工智能初创公司将264亿参数的推理模型压缩至4.8GB文件，适用于无风扇的MacBook Air和8GB显存的Nvidia显卡</span>
          <span class="news-item-title-en">AI startup crams 26.4B reasoning model into 4.8GB file for fanless MacBook Air and 8GB Nvidia GPUs</span>
          <span class="news-value-point">💡 Fermion Research 的 Neutrino-2 将 Thinking Machines Lab 的 Inkling 2 Mini 压…</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/519737.html" target="_blank" rel="noopener" data-cat="keji" data-summary="一场AI之外的创业潮，已悄然展开" data-title="旧时代密码告危，量子计算创业投资已经抢起来了" data-date="12-26 21:50" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-26 21:50</span>
          <span class="news-item-title">旧时代密码告危，量子计算创业投资已经抢起来了</span>
          <span class="news-value-point">💡 一场AI之外的创业潮，已悄然展开</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-26/10755399.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="中新网北京12月26日电 (记者 陈杭)以“智领新质 共创未来”为主题的第二届北京市大学生“人工智能+”创新大赛总决赛26日在北京举行。本届大赛按照“高校预选推荐—企业分赛场实战选拔—北京市线下决赛”三段式赛制。决赛设置特等奖、最受欢迎奖、最佳解决方案奖等特色奖项，并将评选优秀组织奖和优秀指导教师奖。" data-title="67所高校学生在京竞技“人工智能+”创新大赛 促校企协同创新" data-date="12-26 21:07" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-26 21:07</span>
          <span class="news-item-title">67所高校学生在京竞技“人工智能+”创新大赛 促校企协同创新</span>
          <span class="news-value-point">💡 中新网北京12月26日电 (记者 陈杭)以“智领新质 共创未来”为主题的第二届北京市大学生“人工智能+”创新大赛总决赛26日在北京举行</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13627751/gianluigi-donnarumma-man-city-goalkeeper-could-be-taken-out-of-team-for-a-break-after-newcastle-error-says-enzo-maresca" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼城主帅恩佐·马雷斯卡表示，他将考虑让门将吉安路易吉·多纳鲁马离队，“让他休息一下”。" data-title="Donnarumma might &#39;need a rest&#39; after latest error, admits Maresca" data-date="12-27 15:05" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-27 15:05</span>
          <span class="news-item-title">马雷斯卡承认，多纳鲁马在最近的失误后可能“需要休息”</span>
          <span class="news-item-title-en">Donnarumma might 'need a rest' after latest error, admits Maresca</span>
          <span class="news-value-point">💡 曼城主帅恩佐·马雷斯卡表示，他将考虑让门将吉安路易吉·多纳鲁马离队，“让他休息一下”</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13627751/gianluigi-donnarumma-man-city-goalkeeper-could-be-taken-out-of-team-for-a-break-after-newcastle-error-says-enzo-maresca" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼城主帅恩佐·马雷斯卡表示，他将考虑让门将吉安路易吉·多纳鲁马离队，“让他休息一下”。" data-title="Donnarumma might &#39;need a rest&#39; after latest error, admits Maresca" data-date="12-27 15:05" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-27 15:05</span>
          <span class="news-item-title">马雷斯卡承认，多纳鲁马在最近的失误后可能“需要休息”</span>
          <span class="news-item-title-en">Donnarumma might 'need a rest' after latest error, admits Maresca</span>
          <span class="news-value-point">💡 曼城主帅恩佐·马雷斯卡表示，他将考虑让门将吉安路易吉·多纳鲁马离队，“让他休息一下”</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13627721/hull-1-1-liverpool-joe-gomez-and-andoni-iraola-frustrated-at-injury-incident-that-cost-reds-win" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="利物浦主帅安多尼·伊拉奥拉表示，在乔·戈麦斯被迫离场、赫尔城随后打入有争议的扳平球的事件中，裁判达伦·英格兰“连续犯了很多错误”。" data-title="&#39;A lot of mistakes in a row&#39; - Iraola on costly ref call in Liverpool draw" data-date="12-27 15:05" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-27 15:05</span>
          <span class="news-item-title">“连续犯了很多错误”——伊拉奥拉谈到利物浦平局中代价高昂的裁判判罚</span>
          <span class="news-item-title-en">'A lot of mistakes in a row' - Iraola on costly ref call in Liverpool draw</span>
          <span class="news-value-point">💡 利物浦主帅安多尼·伊拉奥拉表示，在乔·戈麦斯被迫离场、赫尔城随后打入有争议的扳平球的事件中，裁判达伦·英格兰“连续犯了很多错误”</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13627669/alvaro-arbeloa-insists-thats-not-my-team-after-fulham-thrashed-4-0-by-brighton-as-fans-call-for-his-sacking" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在富勒姆以 0-4 惨败给布莱顿的比赛中，球迷们高呼要求主教练下课。对此，阿尔瓦罗·阿尔比奥拉（Alvaro Arbeloa）态度强硬地表示，他没有看到自己的球员或球队。" data-title="&#39;That&#39;s not my team, that&#39;s not my players&#39; says Arbeloa as fans call for sack" data-date="12-27 15:03" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-27 15:03</span>
          <span class="news-item-title">阿尔贝罗亚表示：“这不是我的球队，这不是我的球员”，而球迷则要求解雇他。</span>
          <span class="news-item-title-en">'That's not my team, that's not my players' says Arbeloa as fans call for sack</span>
          <span class="news-value-point">💡 在富勒姆以 0-4 惨败给布莱顿的比赛中，球迷们高呼要求主教练下课</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/articles/cv366e94dpn1o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼城主帅恩佐·马雷斯卡承认，在对阵纽卡斯尔联队时再次出现失误后，门将吉安路易吉·多纳鲁马可能需要休息。" data-title="Another &#39;huge mistake&#39; - even Maresca says Donnarumma may need rest" data-date="12-27 07:41" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-27 07:41</span>
          <span class="news-item-title">又一个“大错”——就连马雷斯卡也说多纳鲁马可能需要休息</span>
          <span class="news-item-title-en">Another 'huge mistake' - even Maresca says Donnarumma may need rest</span>
          <span class="news-value-point">💡 曼城主帅恩佐·马雷斯卡承认，在对阵纽卡斯尔联队时再次出现失误后，门将吉安路易吉·多纳鲁马可能需要休息</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025499/man-city-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Man City latest: Donnarumma deserves more respect, says Redknapp" data-title="Man City latest: Donnarumma deserves more respect, says Redknapp" data-date="12-27 06:42" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-27 06:42</span>
          <span class="news-item-title">曼城最新消息：雷德克纳普表示，多纳鲁马理应得到更多尊重</span>
          <span class="news-item-title-en">Man City latest: Donnarumma deserves more respect, says Redknapp</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/watch/video/13627748/newcastle-1-2-manchester-city-premier-league-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="纽卡斯尔联队与曼城英超联赛精彩集锦。" data-title="Doku brilliance helps Man City overcome Donnarumma error to beat Newcastle" data-date="12-27 06:15" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-27 06:15</span>
          <span class="news-item-title">多库的精彩表现帮助曼城克服多纳鲁马的失误，击败纽卡斯尔</span>
          <span class="news-item-title-en">Doku brilliance helps Man City overcome Donnarumma error to beat Newcastle</span>
          <span class="news-value-point">💡 纽卡斯尔联队与曼城英超联赛精彩集锦</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cmzxxd5jvzkxo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="纽卡斯尔联队和曼城队球员在英超联赛比赛后的评分。" data-title="Cool Haaland, hapless Donnarumma - Newcastle v Man City player ratings" data-date="12-27 06:00" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-27 06:00</span>
          <span class="news-item-title">出色的哈兰德，倒霉的多纳鲁马——纽卡斯尔联队对曼城球员评分</span>
          <span class="news-item-title-en">Cool Haaland, hapless Donnarumma - Newcastle v Man City player ratings</span>
          <span class="news-value-point">💡 纽卡斯尔联队和曼城队球员在英超联赛比赛后的评分</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cxj00r620qvjo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="安多尼·伊拉奥拉表示，在赫尔城对阵利物浦的比赛中，裁判达伦·英格兰在赫尔城扳平比分前“连续犯了很多错误”。" data-title="Referee made &#39;lot of mistakes in a row&#39; - Liverpool angry at Hull goal" data-date="12-27 05:16" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-27 05:16</span>
          <span class="news-item-title">裁判“连续犯了很多错误”——利物浦对赫尔城进球感到不满</span>
          <span class="news-item-title-en">Referee made 'lot of mistakes in a row' - Liverpool angry at Hull goal</span>
          <span class="news-value-point">💡 安多尼·伊拉奥拉表示，在赫尔城对阵利物浦的比赛中，裁判达伦·英格兰在赫尔城扳平比分前“连续犯了很多错误”</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13548674/hull-city-transfers-latest-news-rumours-and-gossip-live-updates-goals-and-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Hull latest: Jakirovic skips press conference due to illness" data-title="Hull latest: Jakirovic skips press conference due to illness" data-date="12-27 05:08" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-27 05:08</span>
          <span class="news-item-title">赫尔城最新消息：雅基罗维奇因病缺席新闻发布会</span>
          <span class="news-item-title-en">Hull latest: Jakirovic skips press conference due to illness</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13025501/liverpool-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Liverpool latest: Carragher fumes at &#39;ridiculous&#39; Hull equaliser" data-title="Liverpool latest: Carragher fumes at &#39;ridiculous&#39; Hull equaliser" data-date="12-27 05:04" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-27 05:04</span>
          <span class="news-item-title">利物浦最新消息：卡拉格对赫尔城“荒谬”的扳平进球感到愤怒</span>
          <span class="news-item-title-en">Liverpool latest: Carragher fumes at 'ridiculous' Hull equaliser</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cm7886yxy2qpo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="英超联赛中，赫尔城与利物浦以 1-1 战平，赛后球员评分如下。" data-title="Ngumoha shines but Isak poor - player ratings for Hull v Liverpool" data-date="12-27 03:34" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-27 03:34</span>
          <span class="news-item-title">恩贡戈闪耀，伊萨克表现不佳——赫尔城对阵利物浦的球员评分</span>
          <span class="news-item-title-en">Ngumoha shines but Isak poor - player ratings for Hull v Liverpool</span>
          <span class="news-value-point">💡 英超联赛中，赫尔城与利物浦以 1-1 战平，赛后球员评分如下</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cw8rrj268mdpo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="埃弗顿在主场输给桑德兰，终场哨响时迎来了嘘声，球队的不胜纪录也延长至七场。大卫·莫耶斯能否扭转乾坤？" data-title="Rooney says Moyes criticism is unfair, but can he survive latest slump?" data-date="12-27 03:22" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-27 03:22</span>
          <span class="news-item-title">鲁尼表示，对莫耶斯的批评不公平，但他能否挺过最近的低谷？</span>
          <span class="news-item-title-en">Rooney says Moyes criticism is unfair, but can he survive latest slump?</span>
          <span class="news-value-point">💡 埃弗顿在主场输给桑德兰，终场哨响时迎来了嘘声，球队的不胜纪录也延长至七场</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c6800v9kz447o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼联主教练毛里西奥·波切蒂诺（Mauricio Pochettino）叮嘱球队不要听信转会传闻，并表示如果球员担心自己的未来，他的“办公室24小时全天候开放”。" data-title="Pochettino wants Man Utd players to ignore transfer rumours" data-date="12-27 02:55" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-27 02:55</span>
          <span class="news-item-title">波切蒂诺希望曼联球员无视转会传闻</span>
          <span class="news-item-title-en">Pochettino wants Man Utd players to ignore transfer rumours</span>
          <span class="news-value-point">💡 曼联主教练毛里西奥·波切蒂诺（Mauricio Pochettino）叮嘱球队不要听信转会传闻，并表示如果球员担心自己的未来，他的“办公室24小…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13279286/bournemouth-transfers-latest-news-rumours-and-gossip-live-updates-goals-and-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Bournemouth latest: Rose ready to move on from Evanilson incident" data-title="Bournemouth latest: Rose ready to move on from Evanilson incident" data-date="12-27 01:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-27 01:30</span>
          <span class="news-item-title">伯恩茅斯最新消息：罗斯已准备好从埃瓦尼尔森事件中走出来</span>
          <span class="news-item-title-en">Bournemouth latest: Rose ready to move on from Evanilson incident</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-27/10755568.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网马尼拉12月27日电 据菲律宾火山地震研究所消息，12月27日10时30分，菲律宾南部棉兰老岛西达沃省东南97公里海域发生5.5级地震，震源深度10公里。" data-title="菲律宾西达沃省附近海域发生5.5级地震" data-date="12-27 15:47" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-27 15:47</span>
          <span class="news-item-title">菲律宾西达沃省附近海域发生5.5级地震</span>
          <span class="news-value-point">💡 中新网马尼拉12月27日电 据菲律宾火山地震研究所消息，12月27日10时30分，菲律宾南部棉兰老岛西达沃省东南97公里海域发生5.5级地震，震…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-27/10755567.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新社北京12月27日电 综合消息：黎巴嫩真主党支持者26日在该国首都贝鲁特举行抗议活动，封锁通往哈里里国际机场的道路，导致机场宣布27日6时至12时暂停所有进出港航班。" data-title="黎巴嫩真主党支持者封路示威致贝鲁特机场暂时停航" data-date="12-27 15:47" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-27 15:47</span>
          <span class="news-item-title">黎巴嫩真主党支持者封路示威致贝鲁特机场暂时停航</span>
          <span class="news-value-point">💡 中新社北京12月27日电 综合消息：黎巴嫩真主党支持者26日在该国首都贝鲁特举行抗议活动，封锁通往哈里里国际机场的道路，导致机场宣布27日6时至…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/cricket/live-blog/12040/13627769/south-africa-vs-england-second-test-day-two-live-latest-cricket-score-updates-video-and-analysis-as-joe-roots-side-play-at-centurion" target="_blank" rel="noopener" data-cat="zonghe" data-summary="England to resume second innings trailing South Africa by 239 LIVE!" data-title="England to resume second innings trailing South Africa by 239 LIVE!" data-date="12-27 15:35" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-27 15:35</span>
          <span class="news-item-title">英格兰将开始第二局，落后南非 239 分，正在直播！</span>
          <span class="news-item-title-en">England to resume second innings trailing South Africa by 239 LIVE!</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/048/168.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 27 日消息，各地区《NIKKE》（胜利女神）运营团队今日发布公告，确认游戏 PC 启动器所使用的域名中，有一个不在官方管理之下。运营团队表示，根据初步调查结果，目前尚未发现因该域名导致的篡改或安全威胁。团队正展开进一步调查，并着手切断 PC 启动器对该域名的访问，力争今天内完成相关处置工作。官方称 PC 玩家仍可正常使用启动器，但在调查结束前不要擅自修改启动器配置文件。IT之家注意到，此次事件并非《NIKKE》PC 启动器首次出现安全问题。本作发行商 Level Infinite 曾在今年早些时候发布公告，证实第三方篡改 PC 启动器使用的部分文件，导致部分玩家的电脑面临恶意程序植入风险。官方随后切断了攻击者篡改文件的访问路径，并停止了恶意程序分发。" data-title="《胜利女神》外服 PC 启动器再现安全隐患：一域名不在官方管理之下" data-date="12-27 15:32" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-27 15:32</span>
          <span class="news-item-title">《胜利女神》外服 PC 启动器再现安全隐患：一域名不在官方管理之下</span>
          <span class="news-value-point">💡 IT之家 12 月 27 日消息，各地区《NIKKE》（胜利女神）运营团队今日发布公告，确认游戏 PC 启动器所使用的域名中，有一个不在官方管理…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/048/166.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 27 日消息，中国载人航天工程办公室今日发布新一期太空 Vlog，分享了上周工作内容。神舟二十四号载人飞行任务已满一个月，航天员汤洪波、武毅、朱杨柱密切配合，各项工作有序推进。视频显示航天员正在进行运动骨肌受力研究工作，通过采集不同负荷状态下跑步的足底压力、关节运动学数据和运动图像，获取不同运动状态参数与足底压力的映射关系，为研究长期失重环境对下肢生物力学特征的影响、优化在轨锻炼方案提供数据支撑。IT之家从视频获悉，三名航天员利用超声诊断仪互相协助完成多部位超声检查，采集相关数据，支撑泛血管血流谱学、血流时空演变图谱等实验研究；同步开展敏感肌群重塑项目握力测试，为研究失重环境下敏感肌群重塑规律提供支撑。在人与机器人协作实验中，航天员与舱内智能飞行机器人“小航”开展触碰交互" data-title="神舟二十四号乘组在轨满月，太空工作日记上新" data-date="12-27 15:29" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-27 15:29</span>
          <span class="news-item-title">神舟二十四号乘组在轨满月，太空工作日记上新</span>
          <span class="news-value-point">💡 IT之家 12 月 27 日消息，中国载人航天工程办公室今日发布新一期太空 Vlog，分享了上周工作内容</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/048/165.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 27 日消息，美国国家航空航天局（NASA）官方国际空间站博客于美国东部时间 12 月 26 日 18 时 25 分（北京时间 12 月 27 日 07 时 25 分）发布公告，经过过去两天的评估会议，任务管理团队和工程师已投票“放行”美国第 103 次太空行走（U.S. Spacewalk 103），计划于美国东部时间 12 月 27 日 07 时 30 分（北京时间 12 月 27 日 20 时 30 分）正式开始。此次出舱将继续修复国际空间站两条外部冷却回路之一的功能，该回路负责调节空间站舱内温度，此前于美国东部时间 12 月 21 日意外关闭。目前空间站乘组安全，另一条冷却回路（Loop A）运行正常，空间站仍处于稳定运行状态，但恢复双回路运行可为安全保障提供关键" data-title="NASA 批准执行美国第 103 次太空行走，今日出舱更换国际空间站故障冷却泵" data-date="12-27 15:27" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-27 15:27</span>
          <span class="news-item-title">NASA 批准执行美国第 103 次太空行走，今日出舱更换国际空间站故障冷却泵</span>
          <span class="news-value-point">💡 IT之家 12 月 27 日消息，美国国家航空航天局（NASA）官方国际空间站博客于美国东部时间 12 月 26 日 18 时 25 分（北京时…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-27/10755570.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网呼和浩特12月27日电 题：特写：“越冷越激情”的内蒙古西部城市" data-title="特写：“越冷越激情”的内蒙古西部城市" data-date="12-27 15:17" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-27 15:17</span>
          <span class="news-item-title">特写：“越冷越激情”的内蒙古西部城市</span>
          <span class="news-value-point">💡 中新网呼和浩特12月27日电 题：特写：“越冷越激情”的内蒙古西部城市</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/048/161.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 27 日消息，据特斯拉软件追踪平台 Teslascope 以及科技媒体 Not a Tesla App 报道，特斯拉已于美国当地时间 12 月 25 日开始向早期体验用户推送版本号为 2026.44.25.15 的软件更新，其中包含最新的 FSD (Supervised) v15.2。此前，特斯拉官方 X 账号已于美国当地时间 12 月 24 日提前预览了新版本的点选泊车特性，员工车辆则在平安夜率先收到测试版本。从目前公开的更新日志来看，FSD v15.2 带来了两项备受关注的新交互方式：Tap to Go（点选即行 / 点选停车位）和 Start Self-Driving with Grok（通过 Grok 语音启动辅助驾驶）。在 Tap to Go 功能下，用户只需在" data-title="特斯拉 FSD v15.2 北美推送，支持点选停车位及通过 Grok 语音启动辅助驾驶" data-date="12-27 15:12" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-27 15:12</span>
          <span class="news-item-title">特斯拉 FSD v15.2 北美推送，支持点选停车位及通过 Grok 语音启动辅助驾驶</span>
          <span class="news-value-point">💡 IT之家 12 月 27 日消息，据特斯拉软件追踪平台 Teslascope 以及科技媒体 Not a Tesla App 报道，特斯拉已于美国…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/darts/news/12040/13627534/beau-greaves-reveals-she-didnt-want-to-play-again-before-world-darts-championship-as-she-chases-history" target="_blank" rel="noopener" data-cat="zonghe" data-summary="博·格里夫斯（Beau Greaves）在世界飞镖锦标赛前夕透露，她“不想再参赛了”。" data-title="History-chasing Greaves reveals she &#39;didn&#39;t want to play again&#39; before Worlds" data-date="12-27 15:00" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-27 15:00</span>
          <span class="news-item-title">追逐历史的格里夫斯透露，在世锦赛之前，她“不想再参赛了”</span>
          <span class="news-item-title-en">History-chasing Greaves reveals she 'didn't want to play again' before Worlds</span>
          <span class="news-value-point">💡 博·格里夫斯（Beau Greaves）在世界飞镖锦标赛前夕透露，她“不想再参赛了”</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-27/10755558.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网宁夏泾源12月27日电 (记者 李佩珊)12月27日，“冬游宁夏·享受阳光”宁夏固原·泾源第五届冰雪嘉年华暨农文旅体商促消费系列活动在泾源县雅豪滑雪场启幕。皑皑白雪铺满雪场，各地游客、当地民众齐聚于此，滑雪嬉雪、赏演艺、品美食，热闹非凡的冰雪盛宴拉开帷幕。" data-title="宁夏泾源：以雪为媒聚人气 冰雪嘉年华点燃冬日狂欢" data-date="12-27 14:18" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-27 14:18</span>
          <span class="news-item-title">宁夏泾源：以雪为媒聚人气 冰雪嘉年华点燃冬日狂欢</span>
          <span class="news-value-point">💡 中新网宁夏泾源12月27日电 (记者 李佩珊)12月27日，“冬游宁夏·享受阳光”宁夏固原·泾源第五届冰雪嘉年华暨农文旅体商促消费系列活动在泾源…</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cv6224y7dg21o/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zonghe" data-summary="在日本别府市的铁轮地区，过去的旅客会在当地住上数星期，浸泡温泉，并利用地热蒸气烹煮食物。如今，当地旅馆经营者正尝试调整这项传统，让它融入现代生活。" data-title="日本温泉：走进“地狱”，体验延续数百年的养生传统" data-date="12-27 14:15" data-source="BBC">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-27 14:15</span>
          <span class="news-item-title">日本温泉：走进“地狱”，体验延续数百年的养生传统</span>
          <span class="news-value-point">💡 在日本别府市的铁轮地区，过去的旅客会在当地住上数星期，浸泡温泉，并利用地热蒸气烹煮食物</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-27/10755556.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网云南怒江12月27日电 题：一个傈僳族家庭，一部怒江大峡谷减贫史" data-title="一个傈僳族家庭，一部怒江大峡谷减贫史" data-date="12-27 14:08" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-27 14:08</span>
          <span class="news-item-title">一个傈僳族家庭，一部怒江大峡谷减贫史</span>
          <span class="news-value-point">💡 中新网云南怒江12月27日电 题：一个傈僳族家庭，一部怒江大峡谷减贫史</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-27/10755545.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网拉萨12月27日电(刘步阳)12月24日至26日，西藏自治区那曲市巴青县玛如乡小学、岗切乡小学在拉萨异地复课的小学生放寒假集中返乡，交通运输部门提前养护保通沿线公路，调集充足运力和优秀驾驶员投入运输任务，分两批安全顺利将巴青县700多名小学生平安送回家乡。" data-title="西藏交通部门护航巴青异地复课学子平安回家" data-date="12-27 14:05" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-27 14:05</span>
          <span class="news-item-title">西藏交通部门护航巴青异地复课学子平安回家</span>
          <span class="news-value-point">💡 中新网拉萨12月27日电(刘步阳)12月24日至26日，西藏自治区那曲市巴青县玛如乡小学、岗切乡小学在拉萨异地复课的小学生放寒假集中返乡，交通运…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-27/10755544.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网咸宁12月27日电 题：湖北赤壁打造生态警务 护航“候鸟食堂”" data-title="湖北赤壁打造生态警务 护航“候鸟食堂”" data-date="12-27 14:04" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-27 14:04</span>
          <span class="news-item-title">湖北赤壁打造生态警务 护航“候鸟食堂”</span>
          <span class="news-value-point">💡 中新网咸宁12月27日电 题：湖北赤壁打造生态警务 护航“候鸟食堂”</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-27/10755553.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网北京12月27日电 (记者 应妮)“阅行千里·益路同心”纪念红军长征胜利90周年主题阅读公益活动成果分享会26日在京举行。2026年4月以来，北京十所学校与甘南十所学校结对共读，十组公益家庭一路同行。八个月里，一本书从一所学校寄往另一所学校，一个故事从一双手传到另一双手。" data-title="“阅行千里·益路同心”成果分享 京甘少年在共读中接力长征路" data-date="12-27 14:02" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-27 14:02</span>
          <span class="news-item-title">“阅行千里·益路同心”成果分享 京甘少年在共读中接力长征路</span>
          <span class="news-value-point">💡 中新网北京12月27日电 (记者 应妮)“阅行千里·益路同心”纪念红军长征胜利90周年主题阅读公益活动成果分享会26日在京举行</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-27 15:54（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
