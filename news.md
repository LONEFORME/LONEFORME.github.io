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
      <span>2026-12-30 16:45 抓取更新</span>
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
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×23 · 天空体育×12</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.chinanews.com.cn/gn/2026/12-30/10757267.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="开放的中国永远充满机遇(大国小家这一年)" data-title="开放的中国永远充满机遇" data-date="12-30 16:39" data-source="中国新闻网">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
        <span class="hero-featured-date">🕒 12-30 16:39</span>
      </div>
      <h2 class="hero-featured-title">开放的中国永远充满机遇</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.ithome.com/1/049/823.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 30 日消息，面壁智能官方今日宣布，MiniCPM-o 5.5 正式开源。据介绍，这也是全球首个原生全双工全模态智能体模型（35B-A3B MoE），支持“边听边看边说，边思考边行动”。支持实时语音回应、静默操作与智能 UI 呈现。边聊边在后台推进任务，随时打断、随时调整。根据看到的实时画面，触发 IoT 设备与机器人。据IT之家此前报道，面壁智能 12 月 23 日在 TechDay 发布 MiniCPM-o 5.5 模型，官方将其定义为原生全双工全模态智能体。该模型采用混合专家架构（IT之家注：MoE），总参数量为 350 亿，推理时激活约 30 亿参数。官方公布数据显示，MiniCPM-o 5.5 在实时交互评测 Omni-StreamingEval 中获得 75." data-title="全球首个原生全双工全模态智能体模型，面壁智能 MiniCPM" data-date="12-30 16:19" data-source="IT之家">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-cn">🇨🇳 IT之家</span>
      </div>
      <p class="hero-sub-title">全球首个原生全双工全模态智能体模型，面壁智能 MiniCPM</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/football/news/12040/13628549/man-utd-and-everton-interested-in-bringing-john-stones-back-to-england-as-doubts-grow-over-lisandro-martinezs-united-future-paper-talk" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="周三报纸的热门报道和转移谣言..." data-title="Papers: Everton and Man Utd keen on Stones" data-date="12-30 07:39" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">报纸：埃弗顿和曼联都对斯通斯很感兴趣</p>
    </a>
    <a class="hero-sub-card" href="https://www.chinanews.com.cn/sh/2026/12-30/10757367.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网杭州12月30日电(鲍梦妮)“远亲不如近邻近，过年我要给她包个红包表达感谢。”说起这一年邻里互助员任小萍给予自己的帮助，家住杭州市西湖区北山街道的张燮烽就停不下来。" data-title="浙江：互助性养老探索照见共同富裕“温度”" data-date="12-30 16:40" data-source="中国新闻网">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
      </div>
      <p class="hero-sub-title">浙江：互助性养老探索照见共同富裕“温度”</p>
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
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-30/10757267.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="开放的中国永远充满机遇(大国小家这一年)" data-title="开放的中国永远充满机遇" data-date="12-30 16:39" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-30 16:39</span>
          <span class="news-item-title">开放的中国永远充满机遇</span>
          <span class="news-value-point">💡 开放的中国永远充满机遇(大国小家这一年)</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cqx22g63dpl4o/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="shizheng" data-summary="美国向古巴开火，引发委内瑞拉似曾相识感。但古巴缺乏合适替代领导人、体制高度凝聚且反对派难以整合等，白宫因此难以复制对委内瑞拉的行动。" data-title="美国突袭委内瑞拉经验为何难以沿用到古巴？" data-date="12-30 16:37" data-source="BBC">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-30 16:37</span>
          <span class="news-item-title">美国突袭委内瑞拉经验为何难以沿用到古巴？</span>
          <span class="news-value-point">💡 美国向古巴开火，引发委内瑞拉似曾相识感</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-30/10757366.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月30日电 据路透社报道，土耳其国防部当地时间30日表示，该国的俄制S-400防空系统已被运出境。土耳其国防部长已就此次转移事宜致信美国国防部长赫格塞思。" data-title="土防长告知美防长：俄制S" data-date="12-30 16:35" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-30 16:35</span>
          <span class="news-item-title">土防长告知美防长：俄制S</span>
          <span class="news-value-point">💡 中新网12月30日电 据路透社报道，土耳其国防部当地时间30日表示，该国的俄制S-400防空系统已被运出境</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-30/10757314.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月30日电 (记者 张晓曦 陈建新)一艘台湾宜兰渔船近日在海上突发火情，船上6名船员被大陆渔民救起。国务院台办发言人朱凤莲12月30日在北京应询表示，这展现了两岸同胞守望相助、两岸一家的手足情谊。" data-title="大陆渔民救起6名遇险台湾船员  国台办：展现两岸手足情谊" data-date="12-30 16:16" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-30 16:16</span>
          <span class="news-item-title">大陆渔民救起6名遇险台湾船员  国台办：展现两岸手足情谊</span>
          <span class="news-value-point">💡 中新社北京12月30日电 (记者 张晓曦 陈建新)一艘台湾宜兰渔船近日在海上突发火情，船上6名船员被大陆渔民救起</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-30/10757335.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月30日电 据中央纪委国家监委网站消息，福建省委原常委、省纪委原书记魏晓奎涉嫌严重违纪违法，目前正接受中央纪委国家监委纪律审查和监察调查。" data-title="福建省委原常委、省纪委原书记魏晓奎被查" data-date="12-30 16:00" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-30 16:00</span>
          <span class="news-item-title">福建省委原常委、省纪委原书记魏晓奎被查</span>
          <span class="news-value-point">💡 中新网12月30日电 据中央纪委国家监委网站消息，福建省委原常委、省纪委原书记魏晓奎涉嫌严重违纪违法，目前正接受中央纪委国家监委纪律审查和监察调…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-30/10757305.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月30日电 (记者 陈建新 张晓曦)武汉至台南航线在停飞10年后于2026年12月30日复航。国务院台办发言人朱凤莲当天在北京表示，从台湾南部到武汉及周边地区更加方便快捷，欢迎台湾南部乡亲多到荆楚大地走走看看。" data-title="武汉至台南航线复航  国台办：欢迎台湾南部乡亲多来走走看看" data-date="12-30 16:00" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-30 16:00</span>
          <span class="news-item-title">武汉至台南航线复航  国台办：欢迎台湾南部乡亲多来走走看看</span>
          <span class="news-value-point">💡 中新社北京12月30日电 (记者 陈建新 张晓曦)武汉至台南航线在停飞10年后于2026年12月30日复航</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-30/10757304.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月30日电 (记者 张晓曦 朱贺)就台陆委会称金门县新任卫生局局长张阳扬在大陆获得的学历“依法不予采认”一事，国务院台办发言人朱凤莲12月30日在北京表示，民进党当局应当顺应民意，破除政策壁垒，为专业人才成长发展创造条件。" data-title="金门新任局长大陆学历不获采认  国台办指应破除政策壁垒" data-date="12-30 15:57" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-30 15:57</span>
          <span class="news-item-title">金门新任局长大陆学历不获采认  国台办指应破除政策壁垒</span>
          <span class="news-value-point">💡 中新社北京12月30日电 (记者 张晓曦 朱贺)就台陆委会称金门县新任卫生局局长张阳扬在大陆获得的学历“依法不予采认”一事，国务院台办发言人朱凤…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-30/10757302.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月30日电 (记者 陈建新 张晓曦)就民进党当局近日指责美国总统特朗普发表“错误言论”，宣称所谓“两岸互不隶属”，国务院台办发言人朱凤莲12月30日在北京表示，一个中国原则是中美关系的政治基础。民进党当局完全是蚍蜉撼树。" data-title="民进党当局称特朗普发表“错误言论”  国台办回应" data-date="12-30 15:56" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-30 15:56</span>
          <span class="news-item-title">民进党当局称特朗普发表“错误言论”  国台办回应</span>
          <span class="news-value-point">💡 中新社北京12月30日电 (记者 陈建新 张晓曦)就民进党当局近日指责美国总统特朗普发表“错误言论”，宣称所谓“两岸互不隶属”，国务院台办发言人…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-30/10757309.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月30日电 (记者 陈溯)中国气象局12月30日发布的《中国温室气体公报(2025年)》显示，2025年瓦里关站二氧化碳年平均近地面浓度上升至427.3ppm(气体浓度单位，表示每百万个干洁空气分子中所含的该气体的分子数量)，比2024年升高2.4ppm，年增量较上年的3.5ppm明显回落。" data-title="《中国温室气体公报（2025年）》发布" data-date="12-30 15:53" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-30 15:53</span>
          <span class="news-item-title">《中国温室气体公报（2025年）》发布</span>
          <span class="news-value-point">💡 中新社北京12月30日电 (记者 陈溯)中国气象局12月30日发布的《中国温室气体公报(2025年)》显示，2025年瓦里关站二氧化碳年平均近地…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-30/10757215.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京12月30日电 (记者 孙自法)国际知名科研出版机构施普林格·自然(Springer Nature)12月30日向媒体通报，确认其在最近的网络安全事件之后，旗下平台nature.com和Springer Nature Link现已恢复上线。目前，施普林格·自然所有已出版的科研内容均恢复访问，可进行阅读和下载。" data-title="施普林格·自然在网络安全事件后恢复科研内容访问" data-date="12-30 15:32" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-30 15:32</span>
          <span class="news-item-title">施普林格·自然在网络安全事件后恢复科研内容访问</span>
          <span class="news-value-point">💡 中新网北京12月30日电 (记者 孙自法)国际知名科研出版机构施普林格·自然(Springer Nature)12月30日向媒体通报，确认其在最…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-30/10757271.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月30日电 综合外媒报道，一艘悬挂安提瓜和巴布达国旗的商船28日在霍尔木兹海峡遭无人机袭击。印度外交部29日发表声明称，船上1名印度籍船员死亡，其余16名印度籍船员均安全。" data-title="印度外交部：霍尔木兹海峡一商船遇袭致一名印度船员死亡" data-date="12-30 15:15" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-30 15:15</span>
          <span class="news-item-title">印度外交部：霍尔木兹海峡一商船遇袭致一名印度船员死亡</span>
          <span class="news-value-point">💡 中新网12月30日电 综合外媒报道，一艘悬挂安提瓜和巴布达国旗的商船28日在霍尔木兹海峡遭无人机袭击</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-30/10757256.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月30日电(魏晨曦)“不要对古巴动武！”“帝国主义不会得逞！”自美国12月28日对古巴发动军事打击以来，国际社会反对声浪持续发酵。" data-title="“不要对古巴动武！”多国民众走上街头，抗议美国军事行动" data-date="12-30 15:02" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-30 15:02</span>
          <span class="news-item-title">“不要对古巴动武！”多国民众走上街头，抗议美国军事行动</span>
          <span class="news-value-point">💡 中新网12月30日电(魏晨曦)“不要对古巴动武</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-30/10757228.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月30日电 据路透社报道，美国太空探索技术公司(SpaceX)当地时间28日向美国联邦通信委员会提交申请，计划部署605颗卫星，为月球表面及往返地球和月球的航天器提供通信服务。" data-title="SpaceX拟部署605颗卫星打造“月链”地月通信网络，马斯克发声" data-date="12-30 14:27" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-30 14:27</span>
          <span class="news-item-title">SpaceX拟部署605颗卫星打造“月链”地月通信网络，马斯克发声</span>
          <span class="news-value-point">💡 中新网12月30日电 据路透社报道，美国太空探索技术公司(SpaceX)当地时间28日向美国联邦通信委员会提交申请，计划部署605颗卫星，为月球…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-30/10757206.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="由中国社科院生态文明研究所和中国气象局国家气候中心联合编写的《应对气候变化报告(2026)》29日在北京发布。《报告》 指出，受全球气候变暖叠加超强厄尔尼诺影响，当前极端气候事件频发，全球气候治理面临系统性挑战。" data-title="全球持续变暖 超强厄尔尼诺加剧气候风险" data-date="12-30 13:51" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-30 13:51</span>
          <span class="news-item-title">全球持续变暖 超强厄尔尼诺加剧气候风险</span>
          <span class="news-value-point">💡 由中国社科院生态文明研究所和中国气象局国家气候中心联合编写的《应对气候变化报告(2026)》29日在北京发布</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cmvggezz7wn5o/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="shizheng" data-summary="俄罗斯和中国代表均谴责美国对古巴的袭击；联合国秘书长古特雷斯（António Guterres）指美国违反国际法。" data-title="中俄在联合国谴责美国空袭古巴，美方为行动辩护" data-date="12-30 12:14" data-source="BBC">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-30 12:14</span>
          <span class="news-item-title">中俄在联合国谴责美国空袭古巴，美方为行动辩护</span>
          <span class="news-value-point">💡 俄罗斯和中国代表均谴责美国对古巴的袭击</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.ithome.com/1/049/823.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 30 日消息，面壁智能官方今日宣布，MiniCPM-o 5.5 正式开源。据介绍，这也是全球首个原生全双工全模态智能体模型（35B-A3B MoE），支持“边听边看边说，边思考边行动”。支持实时语音回应、静默操作与智能 UI 呈现。边聊边在后台推进任务，随时打断、随时调整。根据看到的实时画面，触发 IoT 设备与机器人。据IT之家此前报道，面壁智能 12 月 23 日在 TechDay 发布 MiniCPM-o 5.5 模型，官方将其定义为原生全双工全模态智能体。该模型采用混合专家架构（IT之家注：MoE），总参数量为 350 亿，推理时激活约 30 亿参数。官方公布数据显示，MiniCPM-o 5.5 在实时交互评测 Omni-StreamingEval 中获得 75." data-title="全球首个原生全双工全模态智能体模型，面壁智能 MiniCPM" data-date="12-30 16:19" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-30 16:19</span>
          <span class="news-item-title">全球首个原生全双工全模态智能体模型，面壁智能 MiniCPM</span>
          <span class="news-value-point">💡 IT之家 12 月 30 日消息，面壁智能官方今日宣布，MiniCPM-o 5.5 正式开源</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/049/822.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 30 日消息，SK 海力士在最新提交的监管文件中披露，计划于 2028 年 12 月 31 日前向荷兰半导体设备制造商阿斯麦（ASML）采购价值 65.3 亿欧元（IT之家注：现汇率约合 464.56 亿元人民币）的深紫外（DUV）光刻设备。按照 SK 海力士披露的数据，65.3 亿欧元（约 9.3135 万亿韩元）的采购金额相当于公司截至 2025 年末合并资产总额的 5.3%。此次披露的采购金额不仅包括 DUV 光刻设备本身，还涵盖设备导入和投入运行所需的新机械设备、安装及改造费用。SK 海力士计划在未来两年内分批采购，并在每台设备交付时分期支付相应款项。在此之前，2026 年 3 月 24 日，SK 海力士曾通过监管文件披露，计划向阿斯麦采购价值约 69.134 亿" data-title="SK 海力士拟斥资 65.3 亿欧元向 ASML 采购 DUV 光刻机" data-date="12-30 16:15" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-30 16:15</span>
          <span class="news-item-title">SK 海力士拟斥资 65.3 亿欧元向 ASML 采购 DUV 光刻机</span>
          <span class="news-value-point">💡 IT之家 12 月 30 日消息，SK 海力士在最新提交的监管文件中披露，计划于 2028 年 12 月 31 日前向荷兰半导体设备制造商阿斯麦…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/049/817.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 30 日消息，科技媒体 Android Authority 今日发文，报道称其在拆解安卓版 Google App 17.88 版本后，发现谷歌可能在给 Gemini Live 谋划新功能，让 AI 能够直接操控安卓应用，听起来似乎有些像 OpenAI 的 Skydive。据报道，谷歌在聊天输入栏的 Gemini Live 快捷入口旁新增了鼠标指针形状的按钮，长按后会显示“Start Real Time Computer Use”，代码中还出现了多处屏幕控制相关内容。IT之家注意到，Gemini 目前已经支持屏幕自动化操作功能，它可以在独立的虚拟手机中操作应用，帮助用户完成打车比价、购买商品、订购咖啡等任务，用户仍可在此期间正常使用手机。今年 12 月谷歌进一步升级 Gem" data-title="安卓版 Skydive？谷歌 Gemini Live 新功能曝光：让 AI 直接操控安卓应用" data-date="12-30 16:13" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-30 16:13</span>
          <span class="news-item-title">安卓版 Skydive？谷歌 Gemini Live 新功能曝光：让 AI 直接操控安卓应用</span>
          <span class="news-value-point">💡 IT之家 12 月 30 日消息，科技媒体 Android Authority 今日发文，报道称其在拆解安卓版 Google App 17.88…</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/29/we-dug-we-pestered-we-published-our-favorite-scoops-of-2026/" target="_blank" rel="noopener" data-cat="keji" data-summary="以下是我们最喜爱的一些文章，涉及网络安全与防御、人工智能、电动汽车和自动驾驶汽车、风险投资以及气候科技。" data-title="We dug, we pestered, we published: our favorite scoops of 2026" data-date="12-30 07:23" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-30 07:23</span>
          <span class="news-item-title">我们挖掘、我们追问、我们发布：我们最喜爱的2026年独家新闻</span>
          <span class="news-item-title-en">We dug, we pestered, we published: our favorite scoops of 2026</span>
          <span class="news-value-point">💡 以下是我们最喜爱的一些文章，涉及网络安全与防御、人工智能、电动汽车和自动驾驶汽车、风险投资以及气候科技</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/ai-artificial-intelligence/1063402/meta-ai-alexandr-wang-recording" target="_blank" rel="noopener" data-cat="keji" data-summary="据《纽约时报》报道，Meta 29岁的人工智能主管Alexandr Wang今年在一次私人活动上对一群初创企业创始人表示，他的公司和其他公司正在开发的人工智能在某个时候“显然”会超越他们的能力。" data-title="Meta’s AI chief called humans ‘stupid’ and predicted a post-AI society where humans don’t work" data-date="12-30 06:44" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-30 06:44</span>
          <span class="news-item-title">Meta 的人工智能主管称人类“愚蠢”，并预测了一个人类不再工作的人工智能后社会</span>
          <span class="news-item-title-en">Meta’s AI chief called humans ‘stupid’ and predicted a post-AI society where humans don’t work</span>
          <span class="news-value-point">💡 据《纽约时报》报道，Meta 29岁的人工智能主管Alexandr Wang今年在一次私人活动上对一群初创企业创始人表示，他的公司和其他公司正在…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/29/science/alexandr-wang-meta-leaked-audio.html" target="_blank" rel="noopener" data-cat="keji" data-summary="这位29岁的管理人员在一次初创企业创始人的聚会上，用毫不留情、有时甚至带有攻击性的言辞表示，人工智能将取代他们所有人。" data-title="At Private Retreat, Meta A.I. Chief Called Humans ‘Retards’ Whom A.I. Will Supplant" data-date="12-30 06:24" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-30 06:24</span>
          <span class="news-item-title">在一次私人聚会上，Meta的人工智能主管称人类为“弱智”，并表示人工智能将取代人类。</span>
          <span class="news-item-title-en">At Private Retreat, Meta A.I. Chief Called Humans ‘Retards’ Whom A.I. Will Supplant</span>
          <span class="news-value-point">💡 这位29岁的管理人员在一次初创企业创始人的聚会上，用毫不留情、有时甚至带有攻击性的言辞表示，人工智能将取代他们所有人</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/29/technology/nvidia-jensen-huang-megaspeed-china-ai-chips.html" target="_blank" rel="noopener" data-cat="keji" data-summary="内部文件显示，Megaspeed高管Alice Huang在Huang先生和其他人的帮助下，将她名不见经传的新加坡公司转变为向中国输送美国人工智能芯片的渠道。" data-title="How Megaspeed Became a Conduit for Nvidia Chips to China" data-date="12-30 05:30" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-30 05:30</span>
          <span class="news-item-title">Megaspeed如何成为英伟达芯片进入中国的渠道</span>
          <span class="news-item-title-en">How Megaspeed Became a Conduit for Nvidia Chips to China</span>
          <span class="news-value-point">💡 内部文件显示，Megaspeed高管Alice Huang在Huang先生和其他人的帮助下，将她名不见经传的新加坡公司转变为向中国输送美国人工智…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/data-centers/elon-musk-denies-that-spacexsi-gets-discounts-from-nvidia-on-ai-hardware-were-paying-the-same-price-as-everyone-else-says-ceo-but-doesnt-address-other-possible-perks" target="_blank" rel="noopener" data-cat="keji" data-summary="SpaceXSI首席执行官埃隆·马斯克否认他的公司从英伟达获得该公司人工智能GPU的折扣，但他没有说明该公司是否正在获得其他形式的优惠待遇。" data-title="Elon Musk denies that SpaceXSI gets discounts from Nvidia on AI hardware — ‘We’re paying the same price as everyone else’, says CEO, but doesn&#39;t address other possible perks" data-date="12-30 04:49" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-30 04:49</span>
          <span class="news-item-title">埃隆·马斯克否认SpaceXSI从英伟达获得人工智能硬件的折扣——这位首席执行官表示：“我们支付的价格与其他人一样”，但并未提及其他可能的优惠。</span>
          <span class="news-item-title-en">Elon Musk denies that SpaceXSI gets discounts from Nvidia on AI hardware — ‘We’re paying the same price as everyone else’, says CEO, but doesn't address other possible perks</span>
          <span class="news-value-point">💡 SpaceXSI首席执行官埃隆·马斯克否认他的公司从英伟达获得该公司人工智能GPU的折扣，但他没有说明该公司是否正在获得其他形式的优惠待遇</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/29/xpeng-ceo-says-humanoid-robots-could-become-more-profitable-than-its-cars/" target="_blank" rel="noopener" data-cat="keji" data-summary="小鹏汽车创始人兼首席执行官何小鹏在接受TechCrunch采访时表示，他预计该公司的人形机器人业务将在三到四年内创造比汽车业务更高的利润。" data-title="XPeng CEO says humanoid robots could become more profitable than its cars" data-date="12-30 04:15" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-30 04:15</span>
          <span class="news-item-title">小鹏汽车首席执行官表示，人形机器人可能会比其汽车更具盈利能力</span>
          <span class="news-item-title-en">XPeng CEO says humanoid robots could become more profitable than its cars</span>
          <span class="news-value-point">💡 小鹏汽车创始人兼首席执行官何小鹏在接受TechCrunch采访时表示，他预计该公司的人形机器人业务将在三到四年内创造比汽车业务更高的利润</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/gpus/moore-threads-s180-graphics-card-touts-rtx-5080-class-performance-with-96gb-of-vram-new-high-end-chinese-gpu-promises-to-do-it-all-for-gaming-and-local-ai" target="_blank" rel="noopener" data-cat="keji" data-summary="中国GPU和AI加速器公司摩尔线程发布了S180 GPU，这是一款全新高端显卡，号称具备RTX 5080级别的游戏和计算性能，并配备96GB大容量显存池，可用于本地AI模型。" data-title="Moore Threads S180 graphics card touts RTX 5080-class performance with 96GB of VRAM — new high-end Chinese GPU promises to do it all for gaming and local AI" data-date="12-30 03:59" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-30 03:59</span>
          <span class="news-item-title">摩尔线程S180显卡号称具备RTX 5080级别的性能，配备96GB VRAM——这款全新高端中国GPU承诺能够满足游戏和本地AI的所有需求。</span>
          <span class="news-item-title-en">Moore Threads S180 graphics card touts RTX 5080-class performance with 96GB of VRAM — new high-end Chinese GPU promises to do it all for gaming and local AI</span>
          <span class="news-value-point">💡 中国GPU和AI加速器公司摩尔线程发布了S180 GPU，这是一款全新高端显卡，号称具备RTX 5080级别的游戏和计算性能，并配备96GB大容…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-30/10756953.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="近期，美国人工智能公司Anthropic遭遇了一场来自全球开发者社区的抵制。据第三方统计，截至12月28日，在全球知名的一家代码托管平台上，已有超过1.7万个公开代码仓库采用MITNC许可协议。Anthropic及其研发的大模型Claude为何引发了众多开发者抵制？" data-title="美国AI公司Anthropic遭全球开发者社区抵制" data-date="12-30 01:36" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-30 01:36</span>
          <span class="news-item-title">美国AI公司Anthropic遭全球开发者社区抵制</span>
          <span class="news-value-point">💡 近期，美国人工智能公司Anthropic遭遇了一场来自全球开发者社区的抵制</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/ram/soaring-pc-hardware-prices-fuel-workplace-gpu-ram-and-ssd-hardware-theft-in-south-korea-usd128-000-sk-hynix-ram-heist-stolen-battery-plant-ssds-and-warehouse-gpu-theft-detailed" target="_blank" rel="noopener" data-cat="keji" data-summary="韩国的小偷越来越多地将目标瞄准二手电脑零部件，甚至从工厂车间的机器上偷走固态硬盘、显卡和内存。" data-title="Soaring PC hardware prices fuel workplace GPU, RAM, and SSD hardware theft in South Korea" data-date="12-30 00:06" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-30 00:06</span>
          <span class="news-item-title">PC硬件价格飙升助长了韩国工作场所的GPU、RAM和SSD硬件盗窃行为</span>
          <span class="news-item-title-en">Soaring PC hardware prices fuel workplace GPU, RAM, and SSD hardware theft in South Korea</span>
          <span class="news-value-point">💡 韩国的小偷越来越多地将目标瞄准二手电脑零部件，甚至从工厂车间的机器上偷走固态硬盘、显卡和内存</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/29/nvidias-ai-empire-a-look-at-its-top-startup-investments/" target="_blank" rel="noopener" data-cat="keji" data-summary="在过去几年里，英伟达利用其不断膨胀的财富投资了100多家人工智能初创公司。以下是这家半导体巨头的最大投资。" data-title="Nvidia’s biggest startup bets since 2023, from AI labs to robots" data-date="12-30 00:05" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-30 00:05</span>
          <span class="news-item-title">自2023年以来，英伟达对初创企业下注最大的一笔，从人工智能实验室到机器人</span>
          <span class="news-item-title-en">Nvidia’s biggest startup bets since 2023, from AI labs to robots</span>
          <span class="news-value-point">💡 在过去几年里，英伟达利用其不断膨胀的财富投资了100多家人工智能初创公司</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/29/ai-will-get-cheaper-to-use-and-pricier-to-build-in-2027/" target="_blank" rel="noopener" data-cat="keji" data-summary="人工智能投资者和创始人预测，2027年将出现智能成本降低、基础设施整合以及对前沿实验室定价权施加压力等情况，这将重塑人工智能公司的竞争方式以及投资者下一次押注的方向。" data-title="AI will get cheaper to use, and pricier to build, in 2027" data-date="12-29 23:45" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-29 23:45</span>
          <span class="news-item-title">2027年，使用人工智能的成本将降低，而构建人工智能的成本将提高</span>
          <span class="news-item-title-en">AI will get cheaper to use, and pricier to build, in 2027</span>
          <span class="news-value-point">💡 人工智能投资者和创始人预测，2027年将出现智能成本降低、基础设施整合以及对前沿实验室定价权施加压力等情况，这将重塑人工智能公司的竞争方式以及投…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/049/430.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 29 日消息，乐享科技旗下 Zeroth 元点机器人今日在苏州举行 5,000 台人形机器人量产下线交付仪式。官方表示，这一节点标志着元点 M1 成为全球首款达成这一量产规模的消费级人形机器人。目前，乐享科技已累计完成百余项原创专利布局，其中发明专利占比超 70%。在发布会现场，元点机器人还邀请媒体和用户走进元点自建的人形机器人量产工厂，成为全球首家向媒体全链路开放自建量产工厂的消费级人形机器人企业。IT之家从元点机器人官方获悉，元点机器人自建了约 2,000 平方米的元点机器人自主量产工厂，目前日产能保持超过 100 台。作为参考，今年 1 月，元点在美国发布了人形机器人 M1。该机器人高度约 38.1cm，起售价 2,899 美元（IT之家注：现汇率约合 19,399" data-title="元点机器人官宣达成全球首个 5000 台消费级人形机器人量产交付" data-date="12-29 22:56" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-29 22:56</span>
          <span class="news-item-title">元点机器人官宣达成全球首个 5000 台消费级人形机器人量产交付</span>
          <span class="news-value-point">💡 IT之家 12 月 29 日消息，乐享科技旗下 Zeroth 元点机器人今日在苏州举行 5,000 台人形机器人量产下线交付仪式</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13628549/man-utd-and-everton-interested-in-bringing-john-stones-back-to-england-as-doubts-grow-over-lisandro-martinezs-united-future-paper-talk" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="周三报纸的热门报道和转移谣言..." data-title="Papers: Everton and Man Utd keen on Stones" data-date="12-30 07:39" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-30 07:39</span>
          <span class="news-item-title">报纸：埃弗顿和曼联都对斯通斯很感兴趣</span>
          <span class="news-item-title-en">Papers: Everton and Man Utd keen on Stones</span>
          <span class="news-value-point">💡 周三报纸的热门报道和转移谣言...</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cm3vvw70lek6o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="首席足球撰稿人菲尔·麦克纳尔蒂表示，除非托特纳姆热刺在 1 月份签下一名有实力的前锋，否则在罗伯托·德泽尔比的带领下，球队的明显进步就有可能停滞不前。" data-title="Spurs on the up but De Zerbi must fix obvious striker flaw" data-date="12-30 07:23" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-30 07:23</span>
          <span class="news-item-title">热刺势头正盛，但德泽尔比必须解决前锋的明显缺陷</span>
          <span class="news-item-title-en">Spurs on the up but De Zerbi must fix obvious striker flaw</span>
          <span class="news-value-point">💡 首席足球撰稿人菲尔·麦克纳尔蒂表示，除非托特纳姆热刺在 1 月份签下一名有实力的前锋，否则在罗伯托·德泽尔比的带领下，球队的明显进步就有可能停滞…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025499/man-city-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Man City latest: Maresca stays coy on goalkeeper choice" data-title="Man City latest: Maresca stays coy on goalkeeper choice" data-date="12-30 07:16" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-30 07:16</span>
          <span class="news-item-title">曼城最新消息：马雷斯卡对门将人选守口如瓶</span>
          <span class="news-item-title-en">Man City latest: Maresca stays coy on goalkeeper choice</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cqrkkn8jzlgpo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="利兹联队目前在英超联赛中排名第四，这是他们自 2002 年以来在这个赛季阶段取得的最佳排名。" data-title="Leeds fans dreaming of Europe after hammering Hull to reach top four" data-date="12-30 07:12" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-30 07:12</span>
          <span class="news-item-title">利兹联队大胜赫尔城队，跻身前四，球迷憧憬征战欧洲赛场</span>
          <span class="news-item-title-en">Leeds fans dreaming of Europe after hammering Hull to reach top four</span>
          <span class="news-value-point">💡 利兹联队目前在英超联赛中排名第四，这是他们自 2002 年以来在这个赛季阶段取得的最佳排名</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13279303/everton-transfers-latest-news-rumours-and-gossip-live-updates-goals-and-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Everton latest: &#39;Proud&#39; players determined to turn form, says Moyes" data-title="Everton latest: &#39;Proud&#39; players determined to turn form, says Moyes" data-date="12-30 07:09" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-30 07:09</span>
          <span class="news-item-title">埃弗顿最新消息：莫耶斯表示，“自豪”的球员决心扭转颓势</span>
          <span class="news-item-title-en">Everton latest: 'Proud' players determined to turn form, says Moyes</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cm3vvwn7z75wo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="阿森纳主教练米克尔·阿尔特塔表示，小将马克斯·多曼是一位“特殊的天才”，阿森纳“需要利用”他来争取卫冕英超冠军。" data-title="Arsenal must use &#39;special talent&#39; Dowman" data-date="12-30 06:31" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-30 06:31</span>
          <span class="news-item-title">阿森纳必须启用“特殊天才”多曼</span>
          <span class="news-item-title-en">Arsenal must use 'special talent' Dowman</span>
          <span class="news-value-point">💡 阿森纳主教练米克尔·阿尔特塔表示，小将马克斯·多曼是一位“特殊的天才”，阿森纳“需要利用”他来争取卫冕英超冠军</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/watch/video/13628520/everton-0-0-man-city-premier-league-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="免费观看：埃弗顿在英超联赛中对阵曼城的精彩集锦。" data-title="Everton earn deserved point as Rulli saves Man City" data-date="12-30 06:23" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-30 06:23</span>
          <span class="news-item-title">鲁利力挽狂澜，埃弗顿理应获得一分</span>
          <span class="news-item-title-en">Everton earn deserved point as Rulli saves Man City</span>
          <span class="news-value-point">💡 免费观看：埃弗顿在英超联赛中对阵曼城的精彩集锦</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13279295/brighton-transfers-latest-news-rumours-and-gossip-live-updates-goals-and-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Brighton latest: Hurzeler praises &#39;resilience&#39; of squad after Spurs draw" data-title="Brighton latest: Hurzeler praises &#39;resilience&#39; of squad after Spurs draw" data-date="12-30 06:18" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-30 06:18</span>
          <span class="news-item-title">布莱顿最新消息：在与热刺战平后，赫尔策尔赞扬球队的“韧性”</span>
          <span class="news-item-title-en">Brighton latest: Hurzeler praises 'resilience' of squad after Spurs draw</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13353569/leeds-united-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Leeds latest: Farke not willing to talk Europe until his side hit 40 points" data-title="Leeds latest: Farke not willing to talk Europe until his side hit 40 points" data-date="12-30 06:17" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-30 06:17</span>
          <span class="news-item-title">利兹联最新消息：在球队达到 40 分之前，法尔克不愿谈论欧战资格</span>
          <span class="news-item-title-en">Leeds latest: Farke not willing to talk Europe until his side hit 40 points</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/everton-vs-manchester-city/report/559617" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="埃弗顿是表现更好的球队，他们与表现平平的曼城队踢成 0-0 平局，曼城队要感谢替补吉安路易吉·多纳鲁马上场的杰罗尼莫·鲁利，才得以保住一分。" data-title="Rulli earns Man City draw with Everton after replacing Donnarumma" data-date="12-30 06:15" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-30 06:15</span>
          <span class="news-item-title">鲁利替补唐纳鲁马上场，帮助曼城逼平埃弗顿</span>
          <span class="news-item-title-en">Rulli earns Man City draw with Everton after replacing Donnarumma</span>
          <span class="news-value-point">💡 埃弗顿是表现更好的球队，他们与表现平平的曼城队踢成 0-0 平局，曼城队要感谢替补吉安路易吉·多纳鲁马上场的杰罗尼莫·鲁利，才得以保住一分</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/crq55zy47x8do?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="埃弗顿和曼城球员在英超联赛中的评分。" data-title="&#39;Class act&#39; Garner, Cherki struggles - player ratings for Everton v Man City" data-date="12-30 06:12" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-30 06:12</span>
          <span class="news-item-title">“高水准表现”加纳，切尔基表现挣扎——埃弗顿对阵曼城的球员评分</span>
          <span class="news-item-title-en">'Class act' Garner, Cherki struggles - player ratings for Everton v Man City</span>
          <span class="news-value-point">💡 埃弗顿和曼城球员在英超联赛中的评分</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/southampton-vs-west-ham-united/report/560781" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="托马什·索切克在西汉姆联队对阵同样有望升级的南安普敦队的比赛中梅开二度，帮助球队以 3-0 获胜，以精彩的表现庆祝了自己的第 300 次出场。" data-title="Soucek fires West Ham to win at Southampton" data-date="12-30 06:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-30 06:00</span>
          <span class="news-item-title">绍切克助攻西汉姆联客场战胜南安普敦</span>
          <span class="news-item-title-en">Soucek fires West Ham to win at Southampton</span>
          <span class="news-value-point">💡 托马什·索切克在西汉姆联队对阵同样有望升级的南安普敦队的比赛中梅开二度，帮助球队以 3-0 获胜，以精彩的表现庆祝了自己的第 300 次出场</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025489/tottenham-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Spurs latest: &#39;Never seen a ref involved in a set-piece routine!&#39; - Robertson" data-title="Spurs latest: &#39;Never seen a ref involved in a set-piece routine!&#39; - Robertson" data-date="12-30 06:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-30 06:00</span>
          <span class="news-item-title">热刺最新消息：“我从未见过裁判参与定位球战术！”——罗伯逊</span>
          <span class="news-item-title-en">Spurs latest: 'Never seen a ref involved in a set-piece routine!' - Robertson</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/tottenham-hotspur-vs-brighton-and-hove-albion/report/559623" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="奥马尔·马尔穆什在回归热刺后取得进球，但在与势头正盛的布莱顿队在北伦敦的精彩1-1平局中错失了一次必进球机会。此外，佩德罗·波罗在最后几分钟单刀突入禁区时也击中了门柱。" data-title="Marmoush scores but wasteful Spurs draw with Brighton" data-date="12-30 05:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-30 05:30</span>
          <span class="news-item-title">马穆什破门，但浪费机会的热刺与布莱顿战平</span>
          <span class="news-item-title-en">Marmoush scores but wasteful Spurs draw with Brighton</span>
          <span class="news-value-point">💡 奥马尔·马尔穆什在回归热刺后取得进球，但在与势头正盛的布莱顿队在北伦敦的精彩1-1平局中错失了一次必进球机会</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/hull-city-vs-leeds-united/report/559619" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在约克郡德比中，利兹联队以5-0大胜对手赫尔城，终结了后者在英超联赛主场不败的纪录，并升至积分榜第四位。" data-title="Leeds score five at Hull in derby demolition to go fourth" data-date="12-30 05:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-30 05:30</span>
          <span class="news-item-title">利兹联在德比大战中以五球大胜赫尔城，升至第四名</span>
          <span class="news-item-title-en">Leeds score five at Hull in derby demolition to go fourth</span>
          <span class="news-value-point">💡 在约克郡德比中，利兹联队以5-0大胜对手赫尔城，终结了后者在英超联赛主场不败的纪录，并升至积分榜第四位</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-30/10757367.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网杭州12月30日电(鲍梦妮)“远亲不如近邻近，过年我要给她包个红包表达感谢。”说起这一年邻里互助员任小萍给予自己的帮助，家住杭州市西湖区北山街道的张燮烽就停不下来。" data-title="浙江：互助性养老探索照见共同富裕“温度”" data-date="12-30 16:40" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-30 16:40</span>
          <span class="news-item-title">浙江：互助性养老探索照见共同富裕“温度”</span>
          <span class="news-value-point">💡 中新网杭州12月30日电(鲍梦妮)“远亲不如近邻近，过年我要给她包个红包表达感谢</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-30/10757369.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网广州12月30日电 (方伟彬 陈虹伶 钟锦华)广东省高级人民法院30日发布一批民事案件诉权保护典型案例。" data-title="2026年以来广东民事一审网上立案177.49万件" data-date="12-30 16:40" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-30 16:40</span>
          <span class="news-item-title">2026年以来广东民事一审网上立案177.49万件</span>
          <span class="news-value-point">💡 中新网广州12月30日电 (方伟彬 陈虹伶 钟锦华)广东省高级人民法院30日发布一批民事案件诉权保护典型案例</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-30/10757371.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中国气象局今天表示，元旦假期三天，我国大部地区天气以晴为主，降水稀少，但受寒潮影响，中东部地区有大风降温，公众外出需防寒保暖。" data-title="元旦假期全国大部以晴为主 中东部有大风降温" data-date="12-30 16:38" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-30 16:38</span>
          <span class="news-item-title">元旦假期全国大部以晴为主 中东部有大风降温</span>
          <span class="news-value-point">💡 中国气象局今天表示，元旦假期三天，我国大部地区天气以晴为主，降水稀少，但受寒潮影响，中东部地区有大风降温，公众外出需防寒保暖</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-30/10757342.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新社北京12月30日电 (记者 陈溯)记者12月30日从中国气象局获悉，受超强厄尔尼诺影响，今冬明春中国多地阶段性强降温、强降雪过程偏多。" data-title="受厄尔尼诺影响 今冬明春中国多地阶段性强降温、强降雪偏多" data-date="12-30 16:25" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-30 16:25</span>
          <span class="news-item-title">受厄尔尼诺影响 今冬明春中国多地阶段性强降温、强降雪偏多</span>
          <span class="news-value-point">💡 中新社北京12月30日电 (记者 陈溯)记者12月30日从中国气象局获悉，受超强厄尔尼诺影响，今冬明春中国多地阶段性强降温、强降雪过程偏多</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-30/10757339.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新社北京12月30日电 (刘梦青 周昕)“音乐是世界通用的语言。”美国费城男童合唱团艺术总监兼指挥杰弗里·史密斯12月29日在北京表示，希望美中青少年以歌声为媒促进两国民间友谊。" data-title="美国费城男童合唱团艺术总监：冀以音乐为媒促美中友谊" data-date="12-30 16:24" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-30 16:24</span>
          <span class="news-item-title">美国费城男童合唱团艺术总监：冀以音乐为媒促美中友谊</span>
          <span class="news-value-point">💡 中新社北京12月30日电 (刘梦青 周昕)“音乐是世界通用的语言</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-30/10757349.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网雄安12月30日电 (李玉素 韩冰)12月30日，河北雄安新区重要城市级公共文化设施——雄安城市文化广场正式启幕。" data-title="雄安城市文化广场正式启幕" data-date="12-30 16:22" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-30 16:22</span>
          <span class="news-item-title">雄安城市文化广场正式启幕</span>
          <span class="news-value-point">💡 中新网雄安12月30日电 (李玉素 韩冰)12月30日，河北雄安新区重要城市级公共文化设施——雄安城市文化广场正式启幕</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/049/825.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 30 日消息，据外媒 Decrypt 于当地时间 12 月 29 日报道，区块链分析机构 BitOK 估算，圣诞节当天袭击加密货币交易所 Coinbase 的黑客盗走了 8,756 万美元（IT之家注：现汇率约合 5.85 亿元人民币），并指出其筹备工作早在 2025 年 5 月便已开始。BitOK 在当地时间周一（12 月 28 日）发布的调查报告中，追踪到涉及 164 个钱包地址的 340 次前期测试操作，并将至少 57 个 Coinbase 账户与该攻击者关联起来。此前，Coinbase 在 Decrypt 发稿时尚未确认上述损失金额或自行披露具体数字。在 Decrypt 报道发表后，Coinbase 已于 12 月 29 日的复盘公告中正式确认此次事件损失约为 8" data-title="加密货币交易所 Coinbase 圣诞节被盗走约 8750 万美元，消息称黑客筹备长达 19 个月" data-date="12-30 16:20" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-30 16:20</span>
          <span class="news-item-title">加密货币交易所 Coinbase 圣诞节被盗走约 8750 万美元，消息称黑客筹备长达 19 个月</span>
          <span class="news-value-point">💡 IT之家 12 月 30 日消息，据外媒 Decrypt 于当地时间 12 月 29 日报道，区块链分析机构 BitOK 估算，圣诞节当天袭击加…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/049/824.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 30 日消息，据上海市市场监督管理局，为进一步推动外卖平台以案促治，维护外卖商家自主经营权，2026 年 12 月 29 日，北京市市场监督管理局、上海市市场监督管理局联合约谈美团外卖、淘宝闪购、京东外卖等三家全国主要外卖平台，通报案件基本情况，提出明确整改要求：针对案件查实的违法行为，立即深入整改；抵制“内卷式”竞争，梳理外卖业务相关协议、规则和技术手段，在经营授权、商品定价、促销参与、收费结算、数据保护等方面明确具体保障举措，完善合规管理体系，加强内部员工行为管理，充分尊重平台内经营者自主经营权。IT之家获悉，三家外卖平台负责人均表示，将严格落实本次约谈提出的合规要求，共同承诺《外卖平台保障平台内经营者自主经营权益 12 项措施》：不要求商家“一揽子”授权。未经商家明" data-title="维护商家自主经营权，京沪市场监管部门联合约谈美团外卖、淘宝闪购、京东外卖" data-date="12-30 16:19" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-30 16:19</span>
          <span class="news-item-title">维护商家自主经营权，京沪市场监管部门联合约谈美团外卖、淘宝闪购、京东外卖</span>
          <span class="news-value-point">💡 IT之家 12 月 30 日消息，据上海市市场监督管理局，为进一步推动外卖平台以案促治，维护外卖商家自主经营权，2026 年 12 月 29 日…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/049/820.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 30 日消息，小鹏汽车官方微博今日发布消息称，2026 年，小鹏海外年销量首次突破 10 万辆，同比增长 122%，创历史新高。IT之家查询发现，2025 年小鹏汽车海外市场共交付新车 45008 辆，同比增长 96%，业务覆盖全球 60 个国家和地区。以此计算，小鹏今年海外销量较去年增加约 5.5 万辆。今年以来，小鹏汽车海外市场交付速度持续加快。仅 10 月份，小鹏海外市场交付量便达到 13326 辆，同比增长 166%，创下当时的单月交付纪录，占当月全球交付量的约 26.5%。除了整车销售，小鹏还在推进智能辅助驾驶技术出海。今年 11 月，小鹏 NGP 在法国巴黎门店开放试乘，计划于 2027 年上半年开始向海外用户推送高阶智能辅助驾驶功能。按照小鹏汽车公布的规划，" data-title="2026 年小鹏海外年销量首次突破 10 万辆，同比增长 122% 创历史新高" data-date="12-30 16:14" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-30 16:14</span>
          <span class="news-item-title">2026 年小鹏海外年销量首次突破 10 万辆，同比增长 122% 创历史新高</span>
          <span class="news-value-point">💡 IT之家 12 月 30 日消息，小鹏汽车官方微博今日发布消息称，2026 年，小鹏海外年销量首次突破 10 万辆，同比增长 122%，创历史新…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/049/819.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 30 日消息，网剧凡人修仙传官方微博今日宣布，《凡人修仙传》第二季原班人马回归，档期待定。根据官方预告内容，本季将讲述主人公韩立前往乱星海的故事。本剧由杨阳导演、杨洋领衔主演，王裕仁担任总制片人 / 总编辑。IT之家查询获悉，网剧版《凡人修仙传》第一季上映于 2025 年，目前豆瓣评分 7.5，讲述了普通的山村穷小子韩立（杨洋饰）在偶然之下，跨入到一个江湖小门派，虽然资质平庸，但依靠自身努力和合理算计最后修炼成仙的故事。除真人网剧外，《凡人修仙传》还有动画剧，第 1 季于 2020 年 7 月 25 日开播。去年 8 月，动画剧第 156 集开播，讲述了韩立成功凝结元婴的节点，超 50 万观众集体在线“搞崩”B站。原版《凡人修仙传》是作者忘语在起点连载的一部仙侠修真小说，" data-title="网剧版《凡人修仙传》第二季官宣原班人马回归，档期待定" data-date="12-30 16:14" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-30 16:14</span>
          <span class="news-item-title">网剧版《凡人修仙传》第二季官宣原班人马回归，档期待定</span>
          <span class="news-value-point">💡 IT之家 12 月 30 日消息，网剧凡人修仙传官方微博今日宣布，《凡人修仙传》第二季原班人马回归，档期待定</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/049/818.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 30 日消息，据财联社报道，12 月 29 日，零跑汽车创始人、董事长朱江明现身国轩高科南京生产基地，与国轩高科董事长李缜共同出席“第一亿支电芯”交付仪式，双方还同步签署了三年 100GWh 电池战略合作协议。国轩高科执行总裁王启岁在交付仪式上称，6 年来，国轩电芯已配套零跑 70 万辆整车，累计交付电量超 50GWh，2026 年单年交付电量首次突破 20GWh。据IT之家此前报道，零跑汽车创始人、董事长兼首席执行官朱江明 12 月 28 日宣布零跑今年完成了百万销量目标，争取 2027 年实现 140 万辆的销量目标。延伸阅读此次协议的 100GWh 为未来三年目标量，而双方此前六年累计交付电量刚突破 50GWh，意味着后续合作规模将较此前明显扩大。国轩高科供应零跑的" data-title="国轩高科与零跑汽车签署 3 年 100GWh 电池战略合作协议，此前 6 年累计交付超 50GWh" data-date="12-30 16:14" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-30 16:14</span>
          <span class="news-item-title">国轩高科与零跑汽车签署 3 年 100GWh 电池战略合作协议，此前 6 年累计交付超 50GWh</span>
          <span class="news-value-point">💡 IT之家 12 月 30 日消息，据财联社报道，12 月 29 日，零跑汽车创始人、董事长朱江明现身国轩高科南京生产基地，与国轩高科董事长李缜共…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-30/10757328.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网深圳12月30日电 (索有为 岳千琳 麦静雯)深圳铁路部门30日发布消息称，元旦假期(1月1日至3日)，深圳铁路预计发送旅客114.8万人次，其中深圳北站预计发送旅客77.5万人次，深圳站预计发送旅客15万人次，深圳东站预计发送旅客7.4万人次，福田站预计发送旅客7.4万人次。" data-title="元旦假期深圳铁路预计发送旅客近115万人次" data-date="12-30 16:06" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-30 16:06</span>
          <span class="news-item-title">元旦假期深圳铁路预计发送旅客近115万人次</span>
          <span class="news-value-point">💡 中新网深圳12月30日电 (索有为 岳千琳 麦静雯)深圳铁路部门30日发布消息称，元旦假期(1月1日至3日)，深圳铁路预计发送旅客114.8万人…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-30/10757345.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="国家卫生健康委今天举行新闻发布会，介绍2026年为民服务实事进展成效。国家卫生健康委基层司副司长陈凯介绍，目前，基层机构提供周末接种疫苗的针(剂)次数占疫苗接种总针(剂)次数的四分之一，有效解决了“上班族”和学生群体工作日接种疫苗不方便的问题，受到群众的欢迎。为做好周末疫苗接种服务，主要开展了三方面工作：" data-title="国家卫生健康委：基层医疗卫生机构普遍提供周末疫苗接种服务" data-date="12-30 16:03" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-30 16:03</span>
          <span class="news-item-title">国家卫生健康委：基层医疗卫生机构普遍提供周末疫苗接种服务</span>
          <span class="news-value-point">💡 国家卫生健康委今天举行新闻发布会，介绍2026年为民服务实事进展成效</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-30/10757315.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网大兴安岭12月30日电 (邵天李 田德雨)12月30日，以“千年渔猎·生态渔业”为主题的冬捕季系列活动在漠河市举办，活动立足漠河冰雪资源优势，以传统大拉网冬捕为核心，融合民俗展演、捕鱼体验、美食品鉴、冰雪娱乐等内容，给居民和游客带来一场“可观赏、可参与、可品鉴、可传播”的冬捕盛宴。" data-title="黑龙江漠河：冷水鱼冬捕季启幕 冰湖欢腾乐享渔猎风情" data-date="12-30 15:54" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-30 15:54</span>
          <span class="news-item-title">黑龙江漠河：冷水鱼冬捕季启幕 冰湖欢腾乐享渔猎风情</span>
          <span class="news-value-point">💡 中新网大兴安岭12月30日电 (邵天李 田德雨)12月30日，以“千年渔猎·生态渔业”为主题的冬捕季系列活动在漠河市举办，活动立足漠河冰雪资源优…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/tennis/news/12040/13628584/emma-raducanu-says-she-is-managing-her-expectations-ahead-of-latest-return-from-injury-at-united-cup-in-sydney" target="_blank" rel="noopener" data-cat="zonghe" data-summary="艾玛·拉杜卡努（Emma Raducanu）表示，在经历最近一次长时间的伤病休战后，她正准备重返赛场，但对自己的期望“并不太高”。" data-title="Raducanu: I don&#39;t have too many expectations of myself on return" data-date="12-30 15:50" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-30 15:50</span>
          <span class="news-item-title">拉杜卡努：我对自己的复出没有太多的期望</span>
          <span class="news-item-title-en">Raducanu: I don't have too many expectations of myself on return</span>
          <span class="news-value-point">💡 艾玛·拉杜卡努（Emma Raducanu）表示，在经历最近一次长时间的伤病休战后，她正准备重返赛场，但对自己的期望“并不太高”</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-30 16:45（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
