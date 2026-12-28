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
      <span>2026-12-28 16:56 抓取更新</span>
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
        <span class="channel-count">61</span>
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
      <button class="channel-btn" onclick="filterNewsChannel('meimei', this)">
        <span>🌍 西方媒体视角</span>
        <span class="channel-count">1</span>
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
  <div class="ov-item"><span class="ov-num">61</span><span class="ov-label">今日动态</span></div>
  <div class="ov-item"><span class="ov-num">8</span><span class="ov-label">独立信源</span></div>
  <div class="ov-item"><span class="ov-num">5</span><span class="ov-label">覆盖频道</span></div>
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×19 · BBC×13</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.chinanews.com.cn/gn/2026/12-28/10756032.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月28日电 据湖南省纪委监委消息：经湖南省委批准，湖南省纪委监委对湖南省应急管理厅原党委书记、厅长李大剑严重违纪违法问题进行了立案审查调查。" data-title="湖南省应急管理厅原党委书记、厅长李大剑被“双开”" data-date="12-28 16:55" data-source="中国新闻网">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
        <span class="hero-featured-date">🕒 12-28 16:55</span>
      </div>
      <h2 class="hero-featured-title">湖南省应急管理厅原党委书记、厅长李大剑被“双开”</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.ithome.com/1/048/549.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 28 日消息，据韩联社于韩国时间 12 月 28 日发布的报道，韩国显示产业协会于 12 月 28 日发布《以 2026 年十大关键词展望 2027 年显示产业》报告，预计 2027 年全球显示市场规模仅为 1,296 亿美元（IT之家注：现汇率约合 8,664.67 亿元人民币），同比微增 0.1%，几乎与今年持平。报告指出，尽管以折叠屏手机为代表的高端产品需求有所增长，但中低端产品出货量下滑，叠加半导体价格上涨促使电子产品制造商持续严控成本，导致整体显示市场增长乏力。协会将今年显示行业面临的双重困境概括为“半导体繁荣的悖论”：一方面，驱动芯片等半导体零部件涨价推高了面板厂自身成本；另一方面，因采购半导体成本飙升，智能手机与 PC 制造商反过来要求面板供应商下调交货价格" data-title="芯片涨价与客户压价双重夹击，韩国显示产业协会预计 2027 年全球显示市场恐原地踏步" data-date="12-28 16:38" data-source="IT之家">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-cn">🇨🇳 IT之家</span>
      </div>
      <p class="hero-sub-title">芯片涨价与客户压价双重夹击，韩国显示产业协会预计 2027 年全球显示市场恐原地踏步</p>
    </a>
    <a class="hero-sub-card" href="https://www.bbc.co.uk/sport/football/articles/c9kggrzydz8ko?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在本赛季英超联赛的每一轮比赛之后，特洛伊·迪尼（ Troy Deeney ）都给了我们本周最佳球队。你同意他的选择吗？" data-title="Who has made Troy&#39;s Premier League team of the week?" data-date="12-28 07:56" data-source="BBC">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-bbc">🇬🇧 BBC</span>
      </div>
      <p class="hero-sub-title">谁入选了特洛伊本周的英超联赛球队？</p>
    </a>
    <a class="hero-sub-card" href="https://www.chinanews.com.cn/sh/2026/12-28/10756050.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="央广网天津12月27日消息 津城的日子里，演艺总在不经意间撞进生活。广场上锣鼓一响，街巷里曲声渐起，老建筑前有人入戏，水岸夜色里也有大戏开唱。不设门槛、不必专程，文化就这样融进寻常烟火，攒成这座城市独有的韵味。" data-title="大战略牵引新开局｜从“被观看”走向“被体验” 锣鼓弦歌漫入寻常烟火" data-date="12-28 16:47" data-source="中国新闻网">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
      </div>
      <p class="hero-sub-title">大战略牵引新开局｜从“被观看”走向“被体验” 锣鼓弦歌漫入寻常烟火</p>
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
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-28/10756032.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月28日电 据湖南省纪委监委消息：经湖南省委批准，湖南省纪委监委对湖南省应急管理厅原党委书记、厅长李大剑严重违纪违法问题进行了立案审查调查。" data-title="湖南省应急管理厅原党委书记、厅长李大剑被“双开”" data-date="12-28 16:55" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-28 16:55</span>
          <span class="news-item-title">湖南省应急管理厅原党委书记、厅长李大剑被“双开”</span>
          <span class="news-value-point">💡 中新网12月28日电 据湖南省纪委监委消息：经湖南省委批准，湖南省纪委监委对湖南省应急管理厅原党委书记、厅长李大剑严重违纪违法问题进行了立案审查…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-28/10756036.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月28日电 据最高检网站消息，日前，山东省政府原参事徐景颜(正厅级)涉嫌受贿罪、滥用职权罪一案，由山东省监察委员会调查终结，移送检察机关审查起诉。经山东省人民检察院指定管辖，由烟台市人民检察院依法向烟台市中级人民法院提起公诉。案件正在进一步办理中。" data-title="山东检察机关依法对徐景颜涉嫌受贿、滥用职权案提起公诉" data-date="12-28 16:55" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-28 16:55</span>
          <span class="news-item-title">山东检察机关依法对徐景颜涉嫌受贿、滥用职权案提起公诉</span>
          <span class="news-value-point">💡 中新网12月28日电 据最高检网站消息，日前，山东省政府原参事徐景颜(正厅级)涉嫌受贿罪、滥用职权罪一案，由山东省监察委员会调查终结，移送检察机…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-28/10756045.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="记者近日从生态环境部获悉，我国已累计建成美丽河湖700多个，清水绿岸正加快走进百姓生活。" data-title="我国建成700多个美丽河湖 清水绿岸加快走进百姓生活" data-date="12-28 16:54" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-28 16:54</span>
          <span class="news-item-title">我国建成700多个美丽河湖 清水绿岸加快走进百姓生活</span>
          <span class="news-value-point">💡 记者近日从生态环境部获悉，我国已累计建成美丽河湖700多个，清水绿岸正加快走进百姓生活</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-28/10756063.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="视频：我国黑土地质量有效提升来源：央视新闻" data-title="我国黑土地质量有效提升" data-date="12-28 16:52" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-28 16:52</span>
          <span class="news-item-title">我国黑土地质量有效提升</span>
          <span class="news-value-point">💡 视频：我国黑土地质量有效提升来源：央视新闻</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cq622ekp6e36o/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="shizheng" data-summary="特朗普（川普）称，美军部队在其指示下对古巴发动“精确打击”，摧毁对方“数量相当庞大”的武器。" data-title="特朗普：美国对古巴发动攻击" data-date="12-28 16:51" data-source="BBC">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-28 16:51</span>
          <span class="news-item-title">特朗普：美国对古巴发动攻击</span>
          <span class="news-value-point">💡 特朗普（川普）称，美军部队在其指示下对古巴发动“精确打击”，摧毁对方“数量相当庞大”的武器</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-28/10756065.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月28日电 据美媒报道，美国总统特朗普28日对福克斯新闻频道说，在美国对古巴发动“精确打击”后，美国国务卿鲁比奥“正与古巴对话”。" data-title="特朗普称美对古巴发动打击后，鲁比奥正与古巴对话" data-date="12-28 16:51" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-28 16:51</span>
          <span class="news-item-title">特朗普称美对古巴发动打击后，鲁比奥正与古巴对话</span>
          <span class="news-value-point">💡 中新网12月28日电 据美媒报道，美国总统特朗普28日对福克斯新闻频道说，在美国对古巴发动“精确打击”后，美国国务卿鲁比奥“正与古巴对话”</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/28/world/americas/trump-cuba-pressure-oil.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="Over the last year, President Trump and his aides have made no secret of their desire to see a change of government in Cuba." data-title="Key Moments in Trump’s Pressure Campaign Against Cuba" data-date="12-28 16:47" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-28 16:47</span>
          <span class="news-item-title">Key Moments in Trump’s Pressure Campaign Against Cuba</span>
          <span class="news-value-point">💡 Over the last year, President Trump and his aides have made no secret of…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-28/10756052.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="新华社哈瓦那12月28日电#8195;古巴外交部副部长德科西奥28日在社交媒体上说：“为了祖国，不惜牺牲；我们终将胜利！”" data-title="古巴副外长：为了祖国，不惜牺牲" data-date="12-28 16:44" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-28 16:44</span>
          <span class="news-item-title">古巴副外长：为了祖国，不惜牺牲</span>
          <span class="news-value-point">💡 新华社哈瓦那12月28日电#8195;古巴外交部副部长德科西奥28日在社交媒体上说：“为了祖国，不惜牺牲</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-28/10756035.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="新华社华盛顿12月28日电#8195;美国官员28日对福克斯新闻频道说，美方“正在与古巴官员对话”，并强调美军“并未进入古巴领空”。" data-title="美媒：美官员称“正在与古巴官员对话”" data-date="12-28 16:28" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-28 16:28</span>
          <span class="news-item-title">美媒：美官员称“正在与古巴官员对话”</span>
          <span class="news-value-point">💡 新华社华盛顿12月28日电#8195;美国官员28日对福克斯新闻频道说，美方“正在与古巴官员对话”，并强调美军“并未进入古巴领空”</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-28/10756031.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="据美国方面消息，美国总统特朗普当地时间12月28日凌晨在佛罗里达州海湖庄园下令对古巴发动“有限打击”，协同特朗普的美方人员包括国务卿鲁比奥、国防部长赫格塞思以及参谋长联席会议主席凯恩。" data-title="特朗普在海湖庄园下令打击古巴" data-date="12-28 16:20" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-28 16:20</span>
          <span class="news-item-title">特朗普在海湖庄园下令打击古巴</span>
          <span class="news-value-point">💡 据美国方面消息，美国总统特朗普当地时间12月28日凌晨在佛罗里达州海湖庄园下令对古巴发动“有限打击”，协同特朗普的美方人员包括国务卿鲁比奥、国防…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-28/10755993.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月28日电 (记者 周昕 谢雁冰)招标投标法修订草案28日提请十四届全国人大常委会第二十六次会议进行二次审议。草案二审稿进一步完善和强化监督和管理制度，明确国家完善全链条全领域监管。" data-title="招标投标法修订草案二审 明确国家完善全链条全领域监管" data-date="12-28 16:07" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-28 16:07</span>
          <span class="news-item-title">招标投标法修订草案二审 明确国家完善全链条全领域监管</span>
          <span class="news-value-point">💡 中新社北京12月28日电 (记者 周昕 谢雁冰)招标投标法修订草案28日提请十四届全国人大常委会第二十六次会议进行二次审议</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-28/10756010.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月28日电 据卡塔尔半岛电视台报道，美国国务卿鲁比奥表示，美国针对古巴发起的系列打击行动中，古巴的无人机武器库是主要打击目标之一。" data-title="美国务卿鲁比奥就美国对古巴发动打击发声" data-date="12-28 16:03" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-28 16:03</span>
          <span class="news-item-title">美国务卿鲁比奥就美国对古巴发动打击发声</span>
          <span class="news-value-point">💡 中新网12月28日电 据卡塔尔半岛电视台报道，美国国务卿鲁比奥表示，美国针对古巴发起的系列打击行动中，古巴的无人机武器库是主要打击目标之一</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-28/10756007.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月28日电 综合外媒报道，当地时间28日，伊朗外交部发言人伊斯梅尔·巴盖伊谴责美国对古巴发动军事打击，称这一行动公然违反《联合国宪章》和国际法基本原则。" data-title="伊朗谴责美国袭击古巴：公然违反《联合国宪章》" data-date="12-28 15:58" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-28 15:58</span>
          <span class="news-item-title">伊朗谴责美国袭击古巴：公然违反《联合国宪章》</span>
          <span class="news-value-point">💡 中新网12月28日电 综合外媒报道，当地时间28日，伊朗外交部发言人伊斯梅尔·巴盖伊谴责美国对古巴发动军事打击，称这一行动公然违反《联合国宪章》…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-28/10756004.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月28日电 据英国广播公司(BBC)报道，美国防长赫格塞思在社交媒体上表示，美军对古巴哈瓦那港的海军造船厂实施精准打击，摧毁了具有威胁美国能力的进攻性武器。" data-title="美国防长警告：古巴若报复，将面临压倒性打击" data-date="12-28 15:57" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-28 15:57</span>
          <span class="news-item-title">美国防长警告：古巴若报复，将面临压倒性打击</span>
          <span class="news-value-point">💡 中新网12月28日电 据英国广播公司(BBC)报道，美国防长赫格塞思在社交媒体上表示，美军对古巴哈瓦那港的海军造船厂实施精准打击，摧毁了具有威胁…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-28/10756003.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月28日电 据英国广播公司(BBC)报道，两名美国官员对美国哥伦比亚广播公司(CBS)表示，目前没有进一步打击古巴的计划。" data-title="外媒：美官员称暂无进一步打击古巴计划" data-date="12-28 15:56" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-28 15:56</span>
          <span class="news-item-title">外媒：美官员称暂无进一步打击古巴计划</span>
          <span class="news-value-point">💡 中新网12月28日电 据英国广播公司(BBC)报道，两名美国官员对美国哥伦比亚广播公司(CBS)表示，目前没有进一步打击古巴的计划</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.ithome.com/1/048/549.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 28 日消息，据韩联社于韩国时间 12 月 28 日发布的报道，韩国显示产业协会于 12 月 28 日发布《以 2026 年十大关键词展望 2027 年显示产业》报告，预计 2027 年全球显示市场规模仅为 1,296 亿美元（IT之家注：现汇率约合 8,664.67 亿元人民币），同比微增 0.1%，几乎与今年持平。报告指出，尽管以折叠屏手机为代表的高端产品需求有所增长，但中低端产品出货量下滑，叠加半导体价格上涨促使电子产品制造商持续严控成本，导致整体显示市场增长乏力。协会将今年显示行业面临的双重困境概括为“半导体繁荣的悖论”：一方面，驱动芯片等半导体零部件涨价推高了面板厂自身成本；另一方面，因采购半导体成本飙升，智能手机与 PC 制造商反过来要求面板供应商下调交货价格" data-title="芯片涨价与客户压价双重夹击，韩国显示产业协会预计 2027 年全球显示市场恐原地踏步" data-date="12-28 16:38" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-28 16:38</span>
          <span class="news-item-title">芯片涨价与客户压价双重夹击，韩国显示产业协会预计 2027 年全球显示市场恐原地踏步</span>
          <span class="news-value-point">💡 IT之家 12 月 28 日消息，据韩联社于韩国时间 12 月 28 日发布的报道，韩国显示产业协会于 12 月 28 日发布《以 2026 年…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/048/542.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 28 日消息，七彩虹 (Colorful) 近日宣布将与《凡人修仙传》动画展开 PC 硬件领域的联名合作。IT之家注意到，此次联名由七彩虹高端子品牌 iGame 承担，将推出联名主机方案、NVIDIA（英伟达）GeForce RTX 50 系列显卡等系列产品。相关阅读：《一加 16〈凡人修仙传〉动画联名礼盒 12 月 30 日正式限量开售：269 元，加赠周边礼包》《致态 | 〈凡人〉动画联名 PSSD 礼盒发售：基于灵 · 潮流版》《迈从 God 60 磁轴键盘开售：16K 回报率、可选〈凡人〉动画联名款，999 元-1299 元》《黑鲨冰封制冷背夹 6 Pro/6 Max〈凡人修仙传〉动画联名版开售：首销 299~329 元》" data-title="七彩虹预热《凡人修仙传》动画联名 iGame 硬件，包含整机、显卡" data-date="12-28 16:35" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-28 16:35</span>
          <span class="news-item-title">七彩虹预热《凡人修仙传》动画联名 iGame 硬件，包含整机、显卡</span>
          <span class="news-value-point">💡 IT之家 12 月 28 日消息，七彩虹 (Colorful) 近日宣布将与《凡人修仙传》动画展开 PC 硬件领域的联名合作</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/519945.html" target="_blank" rel="noopener" data-cat="keji" data-summary="巨头集体拉闸" data-title="突发！谷歌给Gemini数学能力上锁，碰这三条红线直接拒答" data-date="12-28 15:32" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-28 15:32</span>
          <span class="news-item-title">突发！谷歌给Gemini数学能力上锁，碰这三条红线直接拒答</span>
          <span class="news-value-point">💡 巨头集体拉闸</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/519915.html" target="_blank" rel="noopener" data-cat="keji" data-summary="成本节省率最高达66.5%" data-title="openJiuwen JiuwenRouter拿下模型路由双榜第一：在质量不降的前提下实现显著降本" data-date="12-28 15:02" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-28 15:02</span>
          <span class="news-item-title">openJiuwen JiuwenRouter拿下模型路由双榜第一：在质量不降的前提下实现显著降本</span>
          <span class="news-value-point">💡 成本节省率最高达66.5%</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/28/business/singapore-megaspeed-charges.html" target="_blank" rel="noopener" data-cat="keji" data-summary="The city-state is under mounting pressure to demonstrate that it is not a conduit for advanced American technology that Washington is trying to keep out of China’s hands." data-title="Singapore Charges Megaspeed in Nvidia Chip Diversion Case" data-date="12-28 14:10" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-28 14:10</span>
          <span class="news-item-title">Singapore Charges Megaspeed in Nvidia Chip Diversion Case</span>
          <span class="news-value-point">💡 The city-state is under mounting pressure to demonstrate that it is not …</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/519897.html" target="_blank" rel="noopener" data-cat="keji" data-summary="通过一条可以持续数月的主对话，最多同时推进20项独立任务。" data-title="MiniMax公开AI管家Bunny底层架构，一个窗口统筹20项并行任务" data-date="12-28 13:51" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-28 13:51</span>
          <span class="news-item-title">MiniMax公开AI管家Bunny底层架构，一个窗口统筹20项并行任务</span>
          <span class="news-value-point">💡 通过一条可以持续数月的主对话，最多同时推进20项独立任务</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cmy00p53r1nko/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="keji" data-summary="这家公司因涉嫌走私芯片，以及一名前高层与黄仁勋的婚外情而受到审查。" data-title="Nvidia 芯片丑闻：新加坡率先起诉 Megaspeed" data-date="12-28 12:43" data-source="BBC">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-28 12:43</span>
          <span class="news-item-title">Nvidia 芯片丑闻：新加坡率先起诉 Megaspeed</span>
          <span class="news-value-point">💡 这家公司因涉嫌走私芯片，以及一名前高层与黄仁勋的婚外情而受到审查</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/519893.html" target="_blank" rel="noopener" data-cat="keji" data-summary="企业发现攻击、判断影响和启动应急处置的时间窗口被大幅压缩。" data-title="360首次起底“打金”攻击，发布金融行业专项AI安全防护方案" data-date="12-28 11:59" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-28 11:59</span>
          <span class="news-item-title">360首次起底“打金”攻击，发布金融行业专项AI安全防护方案</span>
          <span class="news-value-point">💡 企业发现攻击、判断影响和启动应急处置的时间窗口被大幅压缩</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/519889.html" target="_blank" rel="noopener" data-cat="keji" data-summary="Token用量暴涨不等于业务增长。腾讯云《企业级Token治理实践指南》拆解企业AI消耗来源，探讨如何按任务算账、兼顾成本与业务效果。" data-title="20%任务吃掉80%Token预算！大模型算账指南来了" data-date="12-28 10:58" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-28 10:58</span>
          <span class="news-item-title">20%任务吃掉80%Token预算！大模型算账指南来了</span>
          <span class="news-value-point">💡 Token用量暴涨不等于业务增长</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cvj665w798g7o/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="keji" data-summary="唐纳德·特朗普表示，这项法案将损害美国与中国的关系，但他仍会允许法案在没有他签署的情况下继续推进。" data-title="特朗普称不会签署芯片出口管制法案“免损中美关系”" data-date="12-28 10:55" data-source="BBC">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-28 10:55</span>
          <span class="news-item-title">特朗普称不会签署芯片出口管制法案“免损中美关系”</span>
          <span class="news-value-point">💡 唐纳德·特朗普表示，这项法案将损害美国与中国的关系，但他仍会允许法案在没有他签署的情况下继续推进</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/519877.html" target="_blank" rel="noopener" data-cat="keji" data-summary="6天时间，从弱BSD干到强BSD" data-title="OpenAI连发8篇论文，又一千禧年难题被拿下！宣称完整证明BSD猜想，解题范围超原版要求" data-date="12-28 08:37" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-28 08:37</span>
          <span class="news-item-title">OpenAI连发8篇论文，又一千禧年难题被拿下！宣称完整证明BSD猜想，解题范围超原版要求</span>
          <span class="news-value-point">💡 6天时间，从弱BSD干到强BSD</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/semiconductors/trump-warns-new-chip-export-restrictions-could-spur-china-to-invade-taiwan-trigger-world-war-iii-says-taiwan-is-china-demands-emergency-meeting-with-congress" target="_blank" rel="noopener" data-cat="keji" data-summary="Trump believes that export restrictions on advanced processors not only stimulates China to gain semiconductor independence, but could spark World War III." data-title="Trump warns new chip export bands could spur China to invade Taiwan, trigger World War III" data-date="12-28 07:20" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-28 07:20</span>
          <span class="news-item-title">Trump warns new chip export bands could spur China to invade Taiwan, trigger World War III</span>
          <span class="news-value-point">💡 Trump believes that export restrictions on advanced processors not only …</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/27/google-says-its-adding-guardrails-to-prevent-gemini-from-weakening-cryptography/" target="_blank" rel="noopener" data-cat="keji" data-summary="It can be a fraught decision for tech companies to restrict AI model capabilities in the name of safety." data-title="Google says it’s adding guardrails to prevent Gemini from weakening cryptography" data-date="12-28 03:32" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-28 03:32</span>
          <span class="news-item-title">Google says it’s adding guardrails to prevent Gemini from weakening cryptography</span>
          <span class="news-value-point">💡 It can be a fraught decision for tech companies to restrict AI model cap…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/msis-rtx-5070-gaming-laptop-gets-massive-usd900-price-cut-at-best-buy-grab-the-thin-and-light-cyborg-a15-ai-for-just-usd1-199" target="_blank" rel="noopener" data-cat="keji" data-summary="MSI&#39;s budget-friendly gaming laptop combines a 144 Hz Full HD display, Ryzen 7 processor, and Nvidia RTX 5070 graphics." data-title="MSI&#39;s RTX 5070 gaming laptop gets massive $900 price cut at Best Buy" data-date="12-28 02:25" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-28 02:25</span>
          <span class="news-item-title">MSI's RTX 5070 gaming laptop gets massive $900 price cut at Best Buy</span>
          <span class="news-value-point">💡 MSI's budget-friendly gaming laptop combines a 144 Hz Full HD display, R…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/japans-word-of-the-year-is-slang-for-someone-who-lost-their-job-because-of-ai-gyurareru-recognized-by-countrys-largest-dictionary-we-hope-no-readers-get-gyurarerud-in-2027" target="_blank" rel="noopener" data-cat="keji" data-summary="Japan’s word of the year 2026 is &#39;gyurareru,&#39; internet slang that describes a person who has been made redundant by AI." data-title="Japan’s word of the year is slang for someone who lost their job because of AI" data-date="12-28 00:05" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-28 00:05</span>
          <span class="news-item-title">Japan’s word of the year is slang for someone who lost their job because of AI</span>
          <span class="news-value-point">💡 Japan’s word of the year 2026 is 'gyurareru,' internet slang that descri…</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c9kggrzydz8ko?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在本赛季英超联赛的每一轮比赛之后，特洛伊·迪尼（ Troy Deeney ）都给了我们本周最佳球队。你同意他的选择吗？" data-title="Who has made Troy&#39;s Premier League team of the week?" data-date="12-28 07:56" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-28 07:56</span>
          <span class="news-item-title">谁入选了特洛伊本周的英超联赛球队？</span>
          <span class="news-item-title-en">Who has made Troy's Premier League team of the week?</span>
          <span class="news-value-point">💡 在本赛季英超联赛的每一轮比赛之后，特洛伊·迪尼（ Troy Deeney ）都给了我们本周最佳球队</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/ck86634eg437o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Arsenal are top of the Premier League, but nine games without a clean sheet has given their title rivals hope." data-title="Two wins and no clean sheets in nine - Arsenal keep giving other clubs hope" data-date="12-28 07:21" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-28 07:21</span>
          <span class="news-item-title">Two wins and no clean sheets in nine - Arsenal keep giving other clubs hope</span>
          <span class="news-value-point">💡 Arsenal are top of the Premier League, but nine games without a clean sh…</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cqrkkej1kjmro?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Crystal Palace boss Thomas Frank praises his side&#39;s performance against Arsenal, but feels the Premier League leaders&#39; goal should have been ruled out for handball." data-title="&#39;VAR needs more cameras&#39; - Frank unhappy but was Havertz goal handball?" data-date="12-28 07:01" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-28 07:01</span>
          <span class="news-item-title">'VAR needs more cameras' - Frank unhappy but was Havertz goal handball?</span>
          <span class="news-value-point">💡 Crystal Palace boss Thomas Frank praises his side's performance against …</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13627908/arsenal-accused-of-complacency-after-crystal-palace-draw-as-premier-league-lead-cut-to-four-points" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Roy Keane accused Arsenal off &quot;slacking off&quot; and &quot;giving teams hope&quot; after throwing away their lead in a 1-1 draw at Crystal Palace." data-title="Keane: &#39;Complacent&#39; Arsenal slacking and giving teams hope" data-date="12-28 06:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-28 06:00</span>
          <span class="news-item-title">Keane: 'Complacent' Arsenal slacking and giving teams hope</span>
          <span class="news-value-point">💡 Roy Keane accused Arsenal off "slacking off" and "giving teams hope" aft…</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cwm221j3nvvjo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Joao Pedro marked his Chelsea return after two months out with a goal - did Morgan Rogers give him a Fantasy Premier League boost beforehand?" data-title="&#39;Lethal&#39; Joao Pedro returns in style - did Rogers predict it with FPL reveal?" data-date="12-28 05:32" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-28 05:32</span>
          <span class="news-item-title">'Lethal' Joao Pedro returns in style - did Rogers predict it with FPL reveal?</span>
          <span class="news-value-point">💡 Joao Pedro marked his Chelsea return after two months out with a goal - …</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cwx225xx1xljo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Nottingham Forest boss Oliver Glasner says he is to blame for Manchester United&#39;s goals in Sunday&#39;s 2-0 defeat at Old Trafford." data-title="&#39;I hate myself today&#39; - Glasner &#39;upset&#39; at Man Utd goals" data-date="12-28 05:30" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-28 05:30</span>
          <span class="news-item-title">'I hate myself today' - Glasner 'upset' at Man Utd goals</span>
          <span class="news-value-point">💡 Nottingham Forest boss Oliver Glasner says he is to blame for Manchester…</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cwyvv44ddpyqo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Youri Tielemans and Marcus Rashford scored in Manchester United&#39;s win against Nottingham Forest - here&#39;s how the players rated at Old Trafford." data-title="A rare win - but who rated highest for Man Utd against Nottm Forest?" data-date="12-28 05:30" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-28 05:30</span>
          <span class="news-item-title">A rare win - but who rated highest for Man Utd against Nottm Forest?</span>
          <span class="news-value-point">💡 Youri Tielemans and Marcus Rashford scored in Manchester United's win ag…</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cqn44m149vjro?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Marcus Rashford ends his 756-day wait for a Manchester United goal - but no corners have been turned just yet, writes Simon Stone." data-title="Rashford ends two-year wait for Man Utd goal - but no corner turned yet" data-date="12-28 05:11" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-28 05:11</span>
          <span class="news-item-title">Rashford ends two-year wait for Man Utd goal - but no corner turned yet</span>
          <span class="news-value-point">💡 Marcus Rashford ends his 756-day wait for a Manchester United goal - but…</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cr744enppxeeo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="How Crystal Palace and Arsenal&#39;s players rated following their Premier League draw at Selhurst Park." data-title="Disasi defiant, Tzolis struggles - Palace v Arsenal ratings" data-date="12-28 05:09" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-28 05:09</span>
          <span class="news-item-title">Disasi defiant, Tzolis struggles - Palace v Arsenal ratings</span>
          <span class="news-value-point">💡 How Crystal Palace and Arsenal's players rated following their Premier L…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/crystal-palace-vs-arsenal/report/559606" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Crystal Palace fought back from a goal down to claim a 1-1 draw against leaders Arsenal at Selhurst Park." data-title="Crystal Palace fight back to frustrate Arsenal in draw" data-date="12-28 05:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-28 05:00</span>
          <span class="news-item-title">Crystal Palace fight back to frustrate Arsenal in draw</span>
          <span class="news-value-point">💡 Crystal Palace fought back from a goal down to claim a 1-1 draw against …</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/manchester-united-vs-nottingham-forest/report/559611" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Marcus Rashford came to his boyhood club&#39;s aid to score in a precious 2-0 win over Nottingham Forest as Manchester United rose from the foot of the table to escape the clutches of the relegation zone." data-title="Rashford to the rescue as Man Utd win to move out of drop zone" data-date="12-28 02:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-28 02:30</span>
          <span class="news-item-title">Rashford to the rescue as Man Utd win to move out of drop zone</span>
          <span class="news-value-point">💡 Marcus Rashford came to his boyhood club's aid to score in a precious 2-…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/crystal-palace-vs-arsenal/live/559606" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Dowman starts for Arsenal against Crystal Palace LIVE!" data-title="Dowman starts for Arsenal against Crystal Palace LIVE!" data-date="12-28 01:15" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-28 01:15</span>
          <span class="news-item-title">Dowman starts for Arsenal against Crystal Palace LIVE!</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13627898/xabi-alonso-special-joao-pedro-among-worlds-best-strikers-but-felt-knock-on-knee-before-substitution" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Chelsea manager Xabi Alonso labelled Joao Pedro one of the world&#39;s best strikers as he marked his first start after two months out with a hat-trick in their 3-1 win at Coventry - but issued a word of caution over a potential knock." data-title="Joao Pedro among world&#39;s best, says Alonso... but is striker injured again?" data-date="12-28 01:13" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-28 01:13</span>
          <span class="news-item-title">Joao Pedro among world's best, says Alonso... but is striker injured again?</span>
          <span class="news-value-point">💡 Chelsea manager Xabi Alonso labelled Joao Pedro one of the world's best …</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13627898/xabi-alonso-special-joao-pedro-among-worlds-best-strikers-but-felt-knock-on-knee-before-substitution" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Chelsea manager Xabi Alonso labelled Joao Pedro one of the world&#39;s best strikers as he marked his first start after two months out with a hat-trick in their 3-1 win at Coventry - but issued a word of caution over a potential knock." data-title="Alonso says Joao Pedro among world&#39;s best strikers and gives injury update" data-date="12-28 01:13" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-28 01:13</span>
          <span class="news-item-title">Alonso says Joao Pedro among world's best strikers and gives injury update</span>
          <span class="news-value-point">💡 Chelsea manager Xabi Alonso labelled Joao Pedro one of the world's best …</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/coventry-city-vs-chelsea/report/559605" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Joao Pedro scored a hat-trick to guide Chelsea to a 3-1 win over Coventry City at the CBS Arena." data-title="Joao Pedro hat-trick guides Chelsea to win at Coventry" data-date="12-28 00:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-28 00:00</span>
          <span class="news-item-title">Joao Pedro hat-trick guides Chelsea to win at Coventry</span>
          <span class="news-value-point">💡 Joao Pedro scored a hat-trick to guide Chelsea to a 3-1 win over Coventr…</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-28/10756050.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="央广网天津12月27日消息 津城的日子里，演艺总在不经意间撞进生活。广场上锣鼓一响，街巷里曲声渐起，老建筑前有人入戏，水岸夜色里也有大戏开唱。不设门槛、不必专程，文化就这样融进寻常烟火，攒成这座城市独有的韵味。" data-title="大战略牵引新开局｜从“被观看”走向“被体验” 锣鼓弦歌漫入寻常烟火" data-date="12-28 16:47" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-28 16:47</span>
          <span class="news-item-title">大战略牵引新开局｜从“被观看”走向“被体验” 锣鼓弦歌漫入寻常烟火</span>
          <span class="news-value-point">💡 央广网天津12月27日消息 津城的日子里，演艺总在不经意间撞进生活</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/048/561.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 28 日消息，联想 (Lenovo) 拯救者即将于今日 18:00 发售多个系列的三模电竞鼠标。这些鼠标均支持“双”8kHz 回报率，采用原相 PAW3395 或 PAW3950 光学传感器，售价 229~549 元。Y5 Pro其采用面向中小手的对称模具，带有 Y 型凹槽，三维 118×62×39 (mm)，内置 450mAh 电池，质量 53±5g。该型号基于瑞昱 RTL8762 主控，采用原相 PAW3950 光学传感器，配套环诺主键机械微动、滚轮编码器，售价 249 元。京东联想 拯救者 Y5 轻量化电竞鼠 Pro12 月 28 日 18:00 开售 249 元直达链接Y7 FLX (Pro)其采用面向中大手的全能模具，三维 125×63×40 (mm)，内置 5" data-title="联想拯救者多系三模电竞鼠标发售：采用 PAW3395/3950，229~549 元" data-date="12-28 16:45" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-28 16:45</span>
          <span class="news-item-title">联想拯救者多系三模电竞鼠标发售：采用 PAW3395/3950，229~549 元</span>
          <span class="news-value-point">💡 IT之家 12 月 28 日消息，联想 (Lenovo) 拯救者即将于今日 18:00 发售多个系列的三模电竞鼠标</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-28/10756040.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="连日来，记者在甘肃会宁震区采访中，总会见到志愿者们忙碌的身影。他们跨越山海奔赴震区，用具体而细微的帮助，让受灾群众在寒冬里感受到守望相助的温暖。" data-title="微光汇聚 情暖会宁" data-date="12-28 16:41" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-28 16:41</span>
          <span class="news-item-title">微光汇聚 情暖会宁</span>
          <span class="news-value-point">💡 连日来，记者在甘肃会宁震区采访中，总会见到志愿者们忙碌的身影</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/048/551.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 28 日消息，上汽通用五菱昨日宣布，星光家族全新车型 —— 星光 M 成为澜沧江 — 湄公河合作第五次领导人会议指定用车，并公开了星光 M 实车图。星光 M 保持了 MPV 传统的经典造型，采用封闭式前脸，搭载分体式大灯，上部为贯穿设计的灯带，下部灯组则为“飞镖”形状。官方表示，星光 M 由国际化设计师团队打造，整车长度达 5150mm，轴距为 3000mm，采用大七座布局；搭载上汽通用五菱自研成熟三电技术，新车将于 2027 年 1 月正式全球亮相。IT之家获悉，截至目前，星光家族全年销量 12.4 万辆，同比增长 73%。其中，大六座插混 SUV 星光 L 全年销量超 3 万台，大七座星光 730 连续 13 个月位居国内 15 万元以内 MPV 销量榜首。" data-title="五菱星光 M 实车图公布：大七座布局，2027 年 1 月亮相" data-date="12-28 16:40" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-28 16:40</span>
          <span class="news-item-title">五菱星光 M 实车图公布：大七座布局，2027 年 1 月亮相</span>
          <span class="news-value-point">💡 IT之家 12 月 28 日消息，上汽通用五菱昨日宣布，星光家族全新车型 —— 星光 M 成为澜沧江 — 湄公河合作第五次领导人会议指定用车，并…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/048/550.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 28 日消息，近日，一则关于 Booking.com 缤客将调整中国业务的消息在社交平台发酵。流传截图显示，落款为“Booking.com 团队”的通知称，自 2026 年 12 月 31 日起，平台上住宿不再对本地旅客显示；自 2027 年 1 月 1 日起，相关住宿仅对国际旅客显示，变更将影响平台在中国的所有合作伙伴。除此之外，其他内容均保持不变，并强调平台仍在中国运营。IT之家注意到，12 月 25 日，Booking.com 缤客回应观察者网表示：“在持续专注于为我们在中国内地的合作伙伴带来更多境外游客的同时，我们将相应调整境内旅游预订服务的业务重点。自 2027 年 1 月 1 日起，我们将不再通过 Booking.cn 网站和 Booking.com 缤客 A" data-title="明年起 Booking 缤客不再接受内地用户新订内地酒店，房源保留给国际旅客" data-date="12-28 16:39" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-28 16:39</span>
          <span class="news-item-title">明年起 Booking 缤客不再接受内地用户新订内地酒店，房源保留给国际旅客</span>
          <span class="news-value-point">💡 IT之家 12 月 28 日消息，近日，一则关于 Booking.com 缤客将调整中国业务的消息在社交平台发酵</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cqzjj31p1ylgo/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zonghe" data-summary="“捏捏乐”软胶玩具成为今年最热门的玩具潮流之一，热潮最初由儿童带起，如今连成年人也纷纷加入。" data-title="可捏可挤又抢手：软胶玩具为何成为2026年热潮？" data-date="12-28 16:28" data-source="BBC">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-28 16:28</span>
          <span class="news-item-title">可捏可挤又抢手：软胶玩具为何成为2026年热潮？</span>
          <span class="news-value-point">💡 “捏捏乐”软胶玩具成为今年最热门的玩具潮流之一，热潮最初由儿童带起，如今连成年人也纷纷加入</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-28/10756005.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="今天，杭州市公安局通报一起交通事故。事故造成多人受伤，其中两人伤势较重。肇事车辆司机高某某(男，25岁)已被公安机关控制，排除酒驾嫌疑。" data-title="杭州交警通报一起交通事故 两人伤势较重 司机排除酒驾嫌疑" data-date="12-28 15:58" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-28 15:58</span>
          <span class="news-item-title">杭州交警通报一起交通事故 两人伤势较重 司机排除酒驾嫌疑</span>
          <span class="news-value-point">💡 今天，杭州市公安局通报一起交通事故</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-28/10755989.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新社拉萨12月28日电 (记者 江飞波)记者28日从西藏自治区农业农村厅获悉，2026年西藏粮食产量达116.1万吨，其中青稞产量92万吨，占粮食总产量近八成。在2025年粮食产量首次达到115万吨的基础上，西藏粮食产量继续稳中有增，再创历史新高，连续3年稳定在110万吨以上。" data-title="西藏粮食年产量再创新高 青稞占比近八成" data-date="12-28 15:55" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-28 15:55</span>
          <span class="news-item-title">西藏粮食年产量再创新高 青稞占比近八成</span>
          <span class="news-value-point">💡 中新社拉萨12月28日电 (记者 江飞波)记者28日从西藏自治区农业农村厅获悉，2026年西藏粮食产量达116.1万吨，其中青稞产量92万吨，占…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/watch/video/13628013/ryder-cup-2027-what-can-we-expect-from-adare-manor" target="_blank" rel="noopener" data-cat="zonghe" data-summary="The Ryder Cup heads to Adare Manor in the Republic of Ireland next year as Europe and Luke Donald aim for three-consecutive victories. Sky Sports&#39; Jamie Weir has been to the venue to look ahead to one of the great sporting occasions." data-title="What can we expect from Adare Manor and the Ryder Cup in 2027?" data-date="12-28 15:52" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-28 15:52</span>
          <span class="news-item-title">What can we expect from Adare Manor and the Ryder Cup in 2027?</span>
          <span class="news-value-point">💡 The Ryder Cup heads to Adare Manor in the Republic of Ireland next year …</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/cricket/live-blog/12040/13627989/south-africa-vs-england-second-test-day-three-live-latest-cricket-score-updates-video-and-analysis-as-joe-roots-side-play-at-centurion" target="_blank" rel="noopener" data-cat="zonghe" data-summary="South Africa&#39;s lead over England building in absorbing second Test LIVE!" data-title="South Africa&#39;s lead over England building in absorbing second Test LIVE!" data-date="12-28 15:40" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-28 15:40</span>
          <span class="news-item-title">South Africa's lead over England building in absorbing second Test LIVE!</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/f1/news/12040/13621248/mclaren-chief-zak-brown-all-in-on-keeping-mercedes-as-engine-supplier-if-f1-rules-reduce-power-unit-customers-in-2030" target="_blank" rel="noopener" data-cat="zonghe" data-summary="McLaren chief Zak Brown says his team will be &quot;all in&quot; with their attempts to remain a Mercedes engine customer in the event the Silver Arrows are forced to reduce the number of teams they supply in 2030." data-title="McLaren &#39;all in&#39; on keeping Mercedes as engine supplier in 2030" data-date="12-28 15:00" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-28 15:00</span>
          <span class="news-item-title">McLaren 'all in' on keeping Mercedes as engine supplier in 2030</span>
          <span class="news-value-point">💡 McLaren chief Zak Brown says his team will be "all in" with their attemp…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/darts/news/12040/13627848/luke-littler-hoping-to-meet-beau-greaves-in-world-darts-championship-quarter-finals-for-match-of-the-ages" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Luke Littler says he is hoping to face Beau Greaves in the quarter-finals of the World Darts Championship as it would be a match &quot;for the ages&quot;." data-title="&#39;One for the ages&#39; - Littler hoping to meet Greaves in quarter-finals" data-date="12-28 15:00" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-28 15:00</span>
          <span class="news-item-title">'One for the ages' - Littler hoping to meet Greaves in quarter-finals</span>
          <span class="news-value-point">💡 Luke Littler says he is hoping to face Beau Greaves in the quarter-final…</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cmzxxk3yw3r4o/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zonghe" data-summary="过去 48 小时内，该地区至少有 12 人丧生；专家将降雨量增加归因于厄尔尼诺现象。" data-title="喜马拉雅山区降雪及降雨量创新高 雪崩、山体滑坡风险增加" data-date="12-28 14:19" data-source="BBC">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-28 14:19</span>
          <span class="news-item-title">喜马拉雅山区降雪及降雨量创新高 雪崩、山体滑坡风险增加</span>
          <span class="news-value-point">💡 过去 48 小时内，该地区至少有 12 人丧生</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-28/10755936.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网合肥12月28日电 (刘鸿鹤)非遗巡游、“超级皖”美食争霸赛、“年轮”演唱会、新春惠民礼包……12月26日至27日，“皖美如画·迎客天下”文旅消费季暨“在安徽过大年”主场活动在合肥骆岗公园举行，拉开了该省新春文旅系列活动的序幕。" data-title="安徽新春文旅系列活动启动 邀八方游客体验中式美学生活" data-date="12-28 13:50" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-28 13:50</span>
          <span class="news-item-title">安徽新春文旅系列活动启动 邀八方游客体验中式美学生活</span>
          <span class="news-value-point">💡 中新网合肥12月28日电 (刘鸿鹤)非遗巡游、“超级皖”美食争霸赛、“年轮”演唱会、新春惠民礼包……12月26日至27日，“皖美如画·迎客天下”…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-28/10755933.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网西宁12月28日电 题：李军乔：近三十年专研蕨麻破“碱”而生 荒滩变新田" data-title="李军乔：近三十年专研蕨麻破“碱”而生 荒滩变新田" data-date="12-28 13:47" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-28 13:47</span>
          <span class="news-item-title">李军乔：近三十年专研蕨麻破“碱”而生 荒滩变新田</span>
          <span class="news-value-point">💡 中新网西宁12月28日电 题：李军乔：近三十年专研蕨麻破“碱”而生 荒滩变新田</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🌍</span>
      <span class="news-category-title">西方媒体视角 (外媒看中国 · 奇葩言论集锦)</span>
      <span class="news-category-count">1 条</span>
    </div>
        <a class="news-item" href="https://www.ithome.com/1/048/574.htm" target="_blank" rel="noopener" data-cat="meimei" data-summary="IT之家 12 月 28 日消息，全球顶尖学术出版集团施普林格 · 自然（Springer Nature）于德国时间 12 月 27 日 21 时 20 分（北京时间 12 月 28 日 04 时 20 分）发布官方公告确认，公司已于 12 月 24 日发现网络安全事件迹象，为保护数据安全已主动关停多个系统与平台，预计将于本周起分阶段恢复访问。公告指出，自事件发现以来，施普林格 · 自然网络安全团队已在外部专家协助下展开紧急调查。目前集团旗下网站及出版系统仍处于暂停状态，但公司明确表示“目前没有证据表明研究记录受到影响”。此前在 12 月 25 日，该公司也曾在领英声明中表示暂无证据显示客户数据受损。IT之家注意到，此次受影响并显示“Service Unavailable（服务不可用）”错误" data-title="Nature 官网都挂了：施普林格 · 自然遭网络攻击，旗下多个平台停摆" data-date="12-28 16:49" data-source="IT之家">
          <span class="news-cat-tag cat-meimei">🌍 外媒视角</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-28 16:49</span>
          <span class="news-item-title">Nature 官网都挂了：施普林格 · 自然遭网络攻击，旗下多个平台停摆</span>
          <span class="news-value-point">💡 IT之家 12 月 28 日消息，全球顶尖学术出版集团施普林格 · 自然（Springer Nature）于德国时间 12 月 27 日 21 …</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-28 16:56（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
