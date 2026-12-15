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
      <span>2026-12-15 11:57 抓取更新</span>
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
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×20 · 天空体育×14</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.chinanews.com.cn/gn/2026/12-15/10748871.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网广州12月15日电 (记者 王坚)据水利部珠江水利委员会(下称“珠江委”)15日消息，2026年，珠江流域丰枯急转、洪旱交织，极端降雨、编号洪水多发频发，防御形势严峻复杂；受超强厄尔尼诺事件影响，2027年珠江流域面临的气候条件可能极为不利。" data-title="珠江委部署超强厄尔尼诺防范应对工作" data-date="12-15 11:46" data-source="中国新闻网">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
        <span class="hero-featured-date">🕒 12-15 11:46</span>
      </div>
      <h2 class="hero-featured-title">珠江委部署超强厄尔尼诺防范应对工作</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.ithome.com/1/041/957.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 15 日消息，Perplexity AI 联合创始人、首席执行官 Aravind Srinivas 当地时间昨日对企业近况进行了更新，披露公司在最新一轮融资中的估值达到 350 亿美元（IT之家注：现汇率约合 2,345.59 亿元人民币）。NVIDIA（英伟达）在融资中提供了大力支持。Perplexity AI 今年收入大增 4.5 倍，总收入中 48% 来自企业业务，为 52 家世界五百强企业提供服务。其资金消耗减少 47%、毛利率提升 19 个百分点，超 50% 营收源自按用量计费。该企业 2026 年初至今已处理超 1000T 词元，其中 74% 为 Computer 或 Teammates 的智能体任务，显示其业务正从问答引擎转型为工作智能体。Aravind S" data-title="Perplexity 企业估值达 350 亿美元，2026 年营收大增 4.5 倍" data-date="12-15 11:40" data-source="IT之家">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-cn">🇨🇳 IT之家</span>
      </div>
      <p class="hero-sub-title">Perplexity 企业估值达 350 亿美元，2026 年营收大增 4.5 倍</p>
    </a>
    <a class="hero-sub-card" href="https://www.bbc.co.uk/sport/football/videos/c98r7440xzgyo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="赫尔城在上半场抓住对手两次失误的机会，以2-0击败托特纳姆热刺，升至英超联赛第六位，并将不败纪录延长至五场比赛。守门员安东宁·金斯基在第 10 分钟的乌龙球之后，奥利·麦克伯尼又罚入一粒点球。" data-title="Hull punish Spurs&#39; early errors to extend unbeaten run" data-date="12-15 06:32" data-source="BBC">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-bbc">🇬🇧 BBC</span>
      </div>
      <p class="hero-sub-title">赫尔城抓住热刺开场失误，将不败纪录延续下去</p>
    </a>
    <a class="hero-sub-card" href="https://www.chinanews.com.cn/sh/2026/12-15/10748875.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网临汾12月15日电 题：山西洪洞：一个县级安委办的实体化运行观察" data-title="山西洪洞：一个县级安委办的实体化运行观察" data-date="12-15 11:52" data-source="中国新闻网">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
      </div>
      <p class="hero-sub-title">山西洪洞：一个县级安委办的实体化运行观察</p>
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
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-15/10748871.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网广州12月15日电 (记者 王坚)据水利部珠江水利委员会(下称“珠江委”)15日消息，2026年，珠江流域丰枯急转、洪旱交织，极端降雨、编号洪水多发频发，防御形势严峻复杂；受超强厄尔尼诺事件影响，2027年珠江流域面临的气候条件可能极为不利。" data-title="珠江委部署超强厄尔尼诺防范应对工作" data-date="12-15 11:46" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-15 11:46</span>
          <span class="news-item-title">珠江委部署超强厄尔尼诺防范应对工作</span>
          <span class="news-value-point">💡 中新网广州12月15日电 (记者 王坚)据水利部珠江水利委员会(下称“珠江委”)15日消息，2026年，珠江流域丰枯急转、洪旱交织，极端降雨、编…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-15/10748858.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月15日电 据河南省纪委监委消息：经中共河南省委批准，河南省纪委监委对河南省高级人民法院审判委员会原委员曲海滨严重违纪违法问题进行了立案审查调查。" data-title="河南省高级人民法院审判委员会原委员曲海滨被开除党籍" data-date="12-15 11:35" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-15 11:35</span>
          <span class="news-item-title">河南省高级人民法院审判委员会原委员曲海滨被开除党籍</span>
          <span class="news-value-point">💡 中新网12月15日电 据河南省纪委监委消息：经中共河南省委批准，河南省纪委监委对河南省高级人民法院审判委员会原委员曲海滨严重违纪违法问题进行了立…</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cr9d7w7devq4o/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="shizheng" data-summary="就在美中领导人进行今年第四次、也是最后一次会晤之际，双边关系面临着几项阻碍。" data-title="特朗普与习近平今年第四度会晤，哪些关键议题攸关双方利益？" data-date="12-15 11:15" data-source="BBC">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-15 11:15</span>
          <span class="news-item-title">特朗普与习近平今年第四度会晤，哪些关键议题攸关双方利益？</span>
          <span class="news-value-point">💡 就在美中领导人进行今年第四次、也是最后一次会晤之际，双边关系面临着几项阻碍</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-15/10748811.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="原标题：续写中美友好的青春故事——“5年10万”倡议落地观察" data-title="续写中美友好的青春故事" data-date="12-15 11:08" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-15 11:08</span>
          <span class="news-item-title">续写中美友好的青春故事</span>
          <span class="news-value-point">💡 原标题：续写中美友好的青春故事——“5年10万”倡议落地观察</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-15/10748838.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="记者从湖南科技大学获悉，在国家重点研发计划“深海和极地关键技术与装备”重点专项支持下，由湖南科技大学牵头，联合中天科技海缆股份有限公司和中国船舶集团有限公司第七〇四研究所研发的世界首套全海深海底取芯钻机系统——“海牛Ⅲ号”圆满完成海上试验任务。" data-title="“海牛Ⅲ号”刷新世界纪录 我国全海深钻探装备研制取得新突破" data-date="12-15 11:07" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-15 11:07</span>
          <span class="news-item-title">“海牛Ⅲ号”刷新世界纪录 我国全海深钻探装备研制取得新突破</span>
          <span class="news-value-point">💡 记者从湖南科技大学获悉，在国家重点研发计划“深海和极地关键技术与装备”重点专项支持下，由湖南科技大学牵头，联合中天科技海缆股份有限公司和中国船舶…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-15/10748823.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月15日电 据路透社报道，当地时间14日，哥伦比亚总统德拉埃斯普列亚发表电视讲话，宣布哥伦比亚正式与古巴和尼加拉瓜断绝外交关系，并要求两国驻哥伦比亚外交人员在24小时内离境。" data-title="哥伦比亚总统宣布与古巴和尼加拉瓜断交" data-date="12-15 10:51" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-15 10:51</span>
          <span class="news-item-title">哥伦比亚总统宣布与古巴和尼加拉瓜断交</span>
          <span class="news-value-point">💡 中新网12月15日电 据路透社报道，当地时间14日，哥伦比亚总统德拉埃斯普列亚发表电视讲话，宣布哥伦比亚正式与古巴和尼加拉瓜断绝外交关系，并要求…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-15/10748822.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="日本政府加紧推进年内，也就是拟于本月内修订“安保三文件”。日本媒体于14日披露了一些草案相关内容和新的动向。日本政府近一段时间以来，屡屡试探核政策红线，不断推动增设例外条款。此外，有消息显示，日方拟就引入核动力潜艇进行讨论，中国社会科学院日本研究所日本问题专家孟明铭认为，日方此举旨在推动日美军事一体化，借机谋求独立战力，本质上是在挑战国际秩序，并危及地区安全。" data-title="挑战国际秩序 危及地区安全 日本政府推动年内修订“安保三文件”" data-date="12-15 10:51" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-15 10:51</span>
          <span class="news-item-title">挑战国际秩序 危及地区安全 日本政府推动年内修订“安保三文件”</span>
          <span class="news-value-point">💡 日本政府加紧推进年内，也就是拟于本月内修订“安保三文件”</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-15/10748820.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="当地时间14日，有日本方面消息显示，“安保三文件”之一的《防卫力整备计划》草案中列入了约8.5万亿日元预算，用于加强长射程导弹等“防区外防卫能力”。事实上，近期，日本一直在推进部署长射程导弹，相关举动也引发多方反对。" data-title="日本近期持续推进长射程导弹部署 引发多方反对" data-date="12-15 10:49" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-15 10:49</span>
          <span class="news-item-title">日本近期持续推进长射程导弹部署 引发多方反对</span>
          <span class="news-value-point">💡 当地时间14日，有日本方面消息显示，“安保三文件”之一的《防卫力整备计划》草案中列入了约8.5万亿日元预算，用于加强长射程导弹等“防区外防卫能力…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-15/10748817.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="当地时间12月14日，中国常驻联合国副代表孙磊在联大纪念“反对一切形式和表现的殖民主义国际日”非正式全体会议上指出，摒弃殖民主义思维，必须正视侵略和殖民历史，当今歪曲和淡化侵略及殖民历史的倾向仍值得高度警惕，以防止军国主义卷土重来。" data-title="中方代表：必须正视侵略和殖民历史 防止军国主义卷土重来" data-date="12-15 10:46" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-15 10:46</span>
          <span class="news-item-title">中方代表：必须正视侵略和殖民历史 防止军国主义卷土重来</span>
          <span class="news-value-point">💡 当地时间12月14日，中国常驻联合国副代表孙磊在联大纪念“反对一切形式和表现的殖民主义国际日”非正式全体会议上指出，摒弃殖民主义思维，必须正视侵…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-15/10748815.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="全球洞察 | 美学者：中国发展经验对全球南方具有重要启示" data-title="美学者：中国发展经验对全球南方具有重要启示" data-date="12-15 10:43" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-15 10:43</span>
          <span class="news-item-title">美学者：中国发展经验对全球南方具有重要启示</span>
          <span class="news-value-point">💡 全球洞察 | 美学者：中国发展经验对全球南方具有重要启示</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-15/10748797.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月15日电 渥太华消息：加拿大国防部当地时间14日发布该国首份《国防关键矿产框架》，18种矿产被列为国防关键矿产。" data-title="加拿大发布首份《国防关键矿产框架》" data-date="12-15 10:40" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-15 10:40</span>
          <span class="news-item-title">加拿大发布首份《国防关键矿产框架》</span>
          <span class="news-value-point">💡 中新社北京12月15日电 渥太华消息：加拿大国防部当地时间14日发布该国首份《国防关键矿产框架》，18种矿产被列为国防关键矿产</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/14/us/politics/rubio-vance-trump-g20-summit.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="副总统JD·万斯向高管们发出了关于社会主义的警告，而国务卿马可·卢比奥的办公室则发布了一段似乎暗示其雄心的视频。" data-title="As G20 Opens, Rubio and Vance Offer a Preview of a Possible 2028 Rivalry" data-date="12-15 07:57" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-15 07:57</span>
          <span class="news-item-title">G20峰会开幕之际，鲁比奥和万斯预示着2028年可能出现的竞争</span>
          <span class="news-item-title-en">As G20 Opens, Rubio and Vance Offer a Preview of a Possible 2028 Rivalry</span>
          <span class="news-value-point">💡 副总统JD·万斯向高管们发出了关于社会主义的警告，而国务卿马可·卢比奥的办公室则发布了一段似乎暗示其雄心的视频</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/14/us/james-comey-leak-case-doj.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="通过驳回一份非常规的起诉书，法官挫败了该部门对詹姆斯·B·科米（James B. Comey）的起诉努力，科米是特朗普总统最受诟病的政治对手之一。" data-title="Judge Deals Blow to Justice Dept. Effort to Indict James Comey Over Classified Leaks" data-date="12-15 07:12" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-15 07:12</span>
          <span class="news-item-title">法官驳回司法部对詹姆斯·科米泄露机密信息的起诉，对司法部的工作造成打击</span>
          <span class="news-item-title-en">Judge Deals Blow to Justice Dept. Effort to Indict James Comey Over Classified Leaks</span>
          <span class="news-value-point">💡 通过驳回一份非常规的起诉书，法官挫败了该部门对詹姆斯·B·科米（James B. Comey）的起诉努力，科米是特朗普总统最受诟病的政治对手之一</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/14/us/politics/putin-g20-summit-video.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="西方联盟的分歧很少像在特朗普总统主持的二十国集团峰会上那样如此鲜明地显露出来。" data-title="Putin Joined the G20 by Video. Then His Phantom Haunted the Summit." data-date="12-15 07:06" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-15 07:06</span>
          <span class="news-item-title">普京以视频方式参加G20峰会。随后，他的幽灵萦绕在峰会上。</span>
          <span class="news-item-title-en">Putin Joined the G20 by Video. Then His Phantom Haunted the Summit.</span>
          <span class="news-value-point">💡 西方联盟的分歧很少像在特朗普总统主持的二十国集团峰会上那样如此鲜明地显露出来</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-14/10748681.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="新华社美国迈阿密12月14日电 当地时间12月14日上午，国家主席习近平在迈阿密出席二十国集团领导人第二十一次峰会。" data-title="习近平出席二十国集团领导人第二十一次峰会" data-date="12-14 23:58" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-14 23:58</span>
          <span class="news-item-title">习近平出席二十国集团领导人第二十一次峰会</span>
          <span class="news-value-point">💡 新华社美国迈阿密12月14日电 当地时间12月14日上午，国家主席习近平在迈阿密出席二十国集团领导人第二十一次峰会</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.ithome.com/1/041/957.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 15 日消息，Perplexity AI 联合创始人、首席执行官 Aravind Srinivas 当地时间昨日对企业近况进行了更新，披露公司在最新一轮融资中的估值达到 350 亿美元（IT之家注：现汇率约合 2,345.59 亿元人民币）。NVIDIA（英伟达）在融资中提供了大力支持。Perplexity AI 今年收入大增 4.5 倍，总收入中 48% 来自企业业务，为 52 家世界五百强企业提供服务。其资金消耗减少 47%、毛利率提升 19 个百分点，超 50% 营收源自按用量计费。该企业 2026 年初至今已处理超 1000T 词元，其中 74% 为 Computer 或 Teammates 的智能体任务，显示其业务正从问答引擎转型为工作智能体。Aravind S" data-title="Perplexity 企业估值达 350 亿美元，2026 年营收大增 4.5 倍" data-date="12-15 11:40" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-15 11:40</span>
          <span class="news-item-title">Perplexity 企业估值达 350 亿美元，2026 年营收大增 4.5 倍</span>
          <span class="news-value-point">💡 IT之家 12 月 15 日消息，Perplexity AI 联合创始人、首席执行官 Aravind Srinivas 当地时间昨日对企业近况进…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/041/956.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 15 日消息，随着企业越来越多地采用人工智能（AI）工具来辅助做出雇佣决策，欧洲正考虑出台禁令，禁止算法在没有负责任的人工监督的情况下解雇员工。据欧洲新闻台（Euronews）获得的一份泄露文件显示，欧盟委员会计划于当地时间 12 月 15 日提交的《高质量就业法案》（Quality Jobs Act）草案中，提议禁止在职场中不道德地使用 AI，包括禁止 AI 解雇员工，并计划允许员工对 AI 驱动的绩效评估提出异议。据报道，该法案草案明确指出：“任何终止雇佣合同的决定…… 或具有同等效力的其他决定，均不得由算法管理系统做出，而必须由人类做出。”根据欧盟委员会 7 月份发布的关于《高质量就业法案》的第二阶段磋商文件，委员会对 AI 与“算法管理”进行了区分，后者“涉及对劳" data-title="欧盟拟立法禁止 AI 解雇员工，要求重大雇佣决策必须由人类做出" data-date="12-15 11:36" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-15 11:36</span>
          <span class="news-item-title">欧盟拟立法禁止 AI 解雇员工，要求重大雇佣决策必须由人类做出</span>
          <span class="news-value-point">💡 IT之家 12 月 15 日消息，随着企业越来越多地采用人工智能（AI）工具来辅助做出雇佣决策，欧洲正考虑出台禁令，禁止算法在没有负责任的人工监…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/041/952.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 15 日消息，科技媒体 SamMobile 昨日（12 月 14 日）发布博文，报道称已确认型号为 SM-G778B 的三星手机在上市后，将命名为 Galaxy XCover 8 Pro Scan。此前今年 8 月，有消息称三星正在研发一款三防新机，当时暂定名为 Galaxy XCover FR，后来又有报道称其可能叫 Galaxy XCover Scan。不过最新消息称该三防手机将会归入 XCover 8 系列。IT之家曾于 11 月报道，三星面向工业、物流及户外作业场景，正在推进 Galaxy XCover 8 与 Galaxy XCover FR / Scan 两款三防手机。配置方面，早前爆料显示，新机可能搭载高通骁龙 Dragonwing Q-6690 芯片，配备" data-title="三星 Galaxy XCover 8 Pro Scan 三防手机曝光，内置 RFID 扫描" data-date="12-15 11:34" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-15 11:34</span>
          <span class="news-item-title">三星 Galaxy XCover 8 Pro Scan 三防手机曝光，内置 RFID 扫描</span>
          <span class="news-value-point">💡 IT之家 12 月 15 日消息，科技媒体 SamMobile 昨日（12 月 14 日）发布博文，报道称已确认型号为 SM-G778B 的三星…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/041/951.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 15 日消息，Anthropic CEO 达里奥 · 阿莫迪相信，自己正在开发的 AI 有望改变世界。对于这场技术变革可能带来的机遇与风险，他也有不少看法。在当地时间 13 日播出的《60 分钟》专访中，阿莫迪接受了长达 1 小时 20 分钟的采访。谈及 AI 将如何改变世界，阿莫迪强调，未来并非注定走向某种结果，关键在于人类如何作出选择。“真正重要的，不是事情究竟会变好还是变坏，而是作为 AI 企业和个人，我们应该在技术与社会层面作出什么选择，才能确保一切朝好的方向发展，最终造福人类、提升人类福祉，让人类社会更加文明高尚。”面对 AI 系统可能实现递归式自我改进（RSI）的前景，阿莫迪认为，必须建立一道“熔断机制”，防止技术发展速度超出人类的理解和控制能力。“我们需要为" data-title="Anthropic CEO 阿莫迪：AI 发展必须建立“熔断机制”" data-date="12-15 11:34" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-15 11:34</span>
          <span class="news-item-title">Anthropic CEO 阿莫迪：AI 发展必须建立“熔断机制”</span>
          <span class="news-value-point">💡 IT之家 12 月 15 日消息，Anthropic CEO 达里奥 · 阿莫迪相信，自己正在开发的 AI 有望改变世界</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/041/947.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 15 日消息，七彩虹 (Colorful) 今日宣布将于 12 月 17 日 14:00 与 AMD、京东合作举行 COLORFIRE 灵创 Mini Pro“超级 AI 智能体主机”的新品上市品鉴会。这款迷你主机基于 AMD 锐龙 AI Max+ PRO 495 旗舰 &quot;Gorgon Halo&quot; 处理器，最高可选 192GB LPDDR5X-8533 内存，支持 AMD PRO 企业级安全架构和可选管理套件。从图中可以看出，COLORFIRE 灵创 Mini Pro 正面提供 1 个 USB-C、2 个 USB-A、1 个音频插孔、1 个 SD 读卡器。相关阅读：《七彩虹灵创 Mini Pro 迷你主机亮相，搭载 192GB 统一内存、AMD 处理器》" data-title="七彩虹 COLORFIRE 灵创 Mini Pro 迷你主机即将上市，基于 &quot;Gorgon Halo&quot;" data-date="12-15 11:22" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-15 11:22</span>
          <span class="news-item-title">七彩虹 COLORFIRE 灵创 Mini Pro 迷你主机即将上市，基于 "Gorgon Halo"</span>
          <span class="news-value-point">💡 IT之家 12 月 15 日消息，七彩虹 (Colorful) 今日宣布将于 12 月 17 日 14:00 与 AMD、京东合作举行 COLO…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/041/942.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 15 日消息，甲骨文（Oracle）在当地时间周一的季度财报电话会议上证实，微软已终止了一份使用甲骨文云服务的大型合同。不过，这家数据库与云计算巨头表示，得益于市场对 GPU 的旺盛需求，他们最终依然实现了盈利。在电话会上，甲骨文联席首席执行官克莱 · 马古尔克（Clay Magouyrk）指出，“甲骨文与微软有着长期的合作历史。”这或许不假，但双方的关系有时也颇为紧张。毕竟，作为竞争对手，两家公司在几乎所有主要领域（包括数据库、营销和财务规划）都销售着相互竞争的企业软件和 SaaS 产品。然而，当微软选择不续签一个大型 GPU 集群的合同时，马古尔克暗示甲骨文才是最终的受益者。甲骨文迅速将这些被放弃的 GPU 的使用权转售了出去。甲骨文表示，他们在短短几个小时内就签下了" data-title="甲骨文：微软退租的 GPU 集群快速售出，还多赚了 12%" data-date="12-15 11:14" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-15 11:14</span>
          <span class="news-item-title">甲骨文：微软退租的 GPU 集群快速售出，还多赚了 12%</span>
          <span class="news-value-point">💡 IT之家 12 月 15 日消息，甲骨文（Oracle）在当地时间周一的季度财报电话会议上证实，微软已终止了一份使用甲骨文云服务的大型合同</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/14/technology/jensen-huang-nvidia-trump-jay-clayton.html" target="_blank" rel="noopener" data-cat="keji" data-summary="Jay Clayton, the director of national intelligence, and Cliff Sims, JD Vance’s national security adviser, spoke with a lawyer who was advising Nvidia’s board, people with knowledge of the conversations said." data-title="2 White House Aides Played Role in Helping Trump Reassure Nvidia About Huang" data-date="12-15 10:29" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-15 10:29</span>
          <span class="news-item-title">两名白宫幕僚协助特朗普向英伟达保证黄仁勋不会被起诉</span>
          <span class="news-item-title-en">2 White House Aides Played Role in Helping Trump Reassure Nvidia About Huang</span>
          <span class="news-value-point">💡 Jay Clayton, the director of national intelligence, and Cliff Sims, JD V…</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/14/perplexity-raises-at-35-billion-valuation-with-participation-from-nvidia/" target="_blank" rel="noopener" data-cat="keji" data-summary="Perplexity 向企业级人工智能的转型正在奏效。" data-title="Perplexity raises at $35B valuation with participation from Nvidia" data-date="12-15 04:41" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-15 04:41</span>
          <span class="news-item-title">在Nvidia的参与下，Perplexity的估值升至350亿美元</span>
          <span class="news-item-title-en">Perplexity raises at $35B valuation with participation from Nvidia</span>
          <span class="news-value-point">💡 Perplexity 向企业级人工智能的转型正在奏效</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/cpus/intel-nova-lake-cpus-unlock-native-ddr5-8000-your-ram-could-cost-more-than-the-cpu" target="_blank" rel="noopener" data-cat="keji" data-summary="泄露的主板示意图显示，下一代英特尔 Nova Lake 台式机处理器将原生支持 DDR5-8000，这意味着内存的成本可能轻松超过旗舰 SKU。" data-title="Intel Nova Lake CPUs unlock native DDR5-8000, but 32GB kits start at $710" data-date="12-15 04:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-15 04:00</span>
          <span class="news-item-title">英特尔 Nova Lake CPU 支持原生 DDR5-8000，但 32GB 套件起售价为 710 美元</span>
          <span class="news-item-title-en">Intel Nova Lake CPUs unlock native DDR5-8000, but 32GB kits start at $710</span>
          <span class="news-value-point">💡 泄露的主板示意图显示，下一代英特尔 Nova Lake 台式机处理器将原生支持 DDR5-8000，这意味着内存的成本可能轻松超过旗舰 SKU</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/14/openais-skydive-offers-high-speed-voice-controlled-computer-use/" target="_blank" rel="noopener" data-cat="keji" data-summary="Skydive 让您能够直接与 OpenAI 的模型对话，从而控制您的计算机。" data-title="OpenAI’s Skydive offers high-speed voice-controlled computer use" data-date="12-15 03:38" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-15 03:38</span>
          <span class="news-item-title">OpenAI的Skydive提供高速语音控制的计算机使用体验</span>
          <span class="news-item-title-en">OpenAI’s Skydive offers high-speed voice-controlled computer use</span>
          <span class="news-value-point">💡 Skydive 让您能够直接与 OpenAI 的模型对话，从而控制您的计算机</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/14/apple-says-siri-recap-and-live-rewind-wont-ship-with-its-latest-software-update/" target="_blank" rel="noopener" data-cat="keji" data-summary="苹果表示，它正在继续完善其音频智能功能，同时在其应用程序和设备中推出新的Siri人工智能工具。" data-title="Apple says Siri Recap and Live Rewind won’t ship with its latest software update" data-date="12-15 03:32" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-15 03:32</span>
          <span class="news-item-title">苹果表示，Siri Recap和Live Rewind将不会随其最新软件更新一同发布</span>
          <span class="news-item-title-en">Apple says Siri Recap and Live Rewind won’t ship with its latest software update</span>
          <span class="news-value-point">💡 苹果表示，它正在继续完善其音频智能功能，同时在其应用程序和设备中推出新的Siri人工智能工具</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/ai-artificial-intelligence/1055846/openai-skydive-chatgpt-computer-use" target="_blank" rel="noopener" data-cat="keji" data-summary="OpenAI 正在对 ChatGPT 的 macOS 桌面版应用进行重大升级，并表示现在该应用可以控制您的电脑，以“比人类所需时间少得多”的速度完成任务。它将这种更快的界面称为Skydive，其运行方式是使用OpenA" data-title="OpenAI claims ChatGPT will use your computer faster than you can with Skydive" data-date="12-15 03:00" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-15 03:00</span>
          <span class="news-item-title">OpenAI声称，ChatGPT使用您的计算机的速度将比您使用Skydive的速度更快</span>
          <span class="news-item-title-en">OpenAI claims ChatGPT will use your computer faster than you can with Skydive</span>
          <span class="news-value-point">💡 OpenAI 正在对 ChatGPT 的 macOS 桌面版应用进行重大升级，并表示现在该应用可以控制您的电脑，以“比人类所需时间少得多”的速度…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/bipartisan-safe-and-trace-bills-target-ai-with-strict-developer-liability-proposals-would-let-the-us-block-open-weight-downloads-and-force-bank-style-id-checks-on-huggingface" target="_blank" rel="noopener" data-cat="keji" data-summary="美国两党提出的两项法案，即《安全人工智能法案》（SAFE AI）和《人工智能透明度与问责制法案》（TRACE Act），均旨在开始对该国的人工智能模型实施更严格的监管，并附带了一些有争议的提案。" data-title="Bipartisan SAFE and TRACE bills target AI with strict developer liability" data-date="12-15 02:23" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-15 02:23</span>
          <span class="news-item-title">两党共同提出的《SAFE法案》和《TRACE法案》针对人工智能，规定了严格的开发者责任</span>
          <span class="news-item-title-en">Bipartisan SAFE and TRACE bills target AI with strict developer liability</span>
          <span class="news-value-point">💡 美国两党提出的两项法案，即《安全人工智能法案》（SAFE AI）和《人工智能透明度与问责制法案》（TRACE Act），均旨在开始对该国的人工智…</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/14/kara-raises-8-2m-to-cool-ai-chips-with-lab-grown-diamonds/" target="_blank" rel="noopener" data-cat="keji" data-summary="冷却 AI 芯片已成为业内最棘手、成本最高的瓶颈之一。" data-title="Kara raises $8.2M to cool AI chips with lab" data-date="12-15 01:00" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-15 01:00</span>
          <span class="news-item-title">Kara 与实验室合作筹集 820 万美元用于冷却 AI 芯片</span>
          <span class="news-item-title-en">Kara raises $8.2M to cool AI chips with lab</span>
          <span class="news-value-point">💡 冷却 AI 芯片已成为业内最棘手、成本最高的瓶颈之一</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/14/googles-new-gemini-agent-takes-on-muse-and-instinct/" target="_blank" rel="noopener" data-cat="keji" data-summary="Google 正在向美国、加拿大、澳大利亚和韩国的用户提供新的 Gemini 代理。" data-title="Google’s new Gemini agent takes on Muse and Instinct" data-date="12-15 01:00" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-15 01:00</span>
          <span class="news-item-title">谷歌的新Gemini代理接管了Muse和Instinct</span>
          <span class="news-item-title-en">Google’s new Gemini agent takes on Muse and Instinct</span>
          <span class="news-value-point">💡 Google 正在向美国、加拿大、澳大利亚和韩国的用户提供新的 Gemini 代理</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/videos/c98r7440xzgyo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="赫尔城在上半场抓住对手两次失误的机会，以2-0击败托特纳姆热刺，升至英超联赛第六位，并将不败纪录延长至五场比赛。守门员安东宁·金斯基在第 10 分钟的乌龙球之后，奥利·麦克伯尼又罚入一粒点球。" data-title="Hull punish Spurs&#39; early errors to extend unbeaten run" data-date="12-15 06:32" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-15 06:32</span>
          <span class="news-item-title">赫尔城抓住热刺开场失误，将不败纪录延续下去</span>
          <span class="news-item-title-en">Hull punish Spurs' early errors to extend unbeaten run</span>
          <span class="news-value-point">💡 赫尔城在上半场抓住对手两次失误的机会，以2-0击败托特纳姆热刺，升至英超联赛第六位，并将不败纪录延长至五场比赛</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13623943/roberto-de-zerbi-says-tottenham-gave-hull-a-big-gift-for-christmas-after-errors-from-antonin-kinsky-and-mohammed-kudus" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="罗伯托·德泽尔比表示，在安东宁·金斯基和穆罕默德·库杜斯的失误导致老虎队以 2-0 获胜的两粒进球后，托特纳姆热刺给了赫尔城一份“圣诞大礼”。" data-title="De Zerbi: We gave Hull a &#39;big gift for Christmas&#39;" data-date="12-15 06:31" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-15 06:31</span>
          <span class="news-item-title">德泽尔比：我们给赫尔城送了一份“圣诞大礼”</span>
          <span class="news-item-title-en">De Zerbi: We gave Hull a 'big gift for Christmas'</span>
          <span class="news-value-point">💡 罗伯托·德泽尔比表示，在安东宁·金斯基和穆罕默德·库杜斯的失误导致老虎队以 2-0 获胜的两粒进球后，托特纳姆热刺给了赫尔城一份“圣诞大礼”</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13623943/roberto-de-zerbi-says-tottenham-gave-hull-a-big-gift-for-christmas-after-errors-from-antonin-kinsky-and-mohammed-kudus" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="罗伯托·德泽尔比表示，在安东宁·金斯基和穆罕默德·库杜斯的失误导致老虎队以 2-0 获胜的两粒进球后，托特纳姆热刺给了赫尔城一份“圣诞大礼”。" data-title="De Zerbi: We gave Hull a &#39;big gift for Christmas&#39;" data-date="12-15 06:31" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-15 06:31</span>
          <span class="news-item-title">德泽尔比：我们给赫尔城送了一份“圣诞大礼”</span>
          <span class="news-item-title-en">De Zerbi: We gave Hull a 'big gift for Christmas'</span>
          <span class="news-value-point">💡 罗伯托·德泽尔比表示，在安东宁·金斯基和穆罕默德·库杜斯的失误导致老虎队以 2-0 获胜的两粒进球后，托特纳姆热刺给了赫尔城一份“圣诞大礼”</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/watch/video/13623935/hull-city-2-0-spurs-premier-league-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="免费观看：英超联赛中赫尔城对阵托特纳姆热刺的精彩集锦。" data-title="Hull move sixth with big win over wasteful Spurs" data-date="12-15 06:09" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-15 06:09</span>
          <span class="news-item-title">赫尔城大胜浪费机会的热刺，升至第六名</span>
          <span class="news-item-title-en">Hull move sixth with big win over wasteful Spurs</span>
          <span class="news-value-point">💡 免费观看：英超联赛中赫尔城对阵托特纳姆热刺的精彩集锦</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/hull-city-vs-tottenham-hotspur/report/559589" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="爆冷门球队赫尔城在主场以2-0击败毫无建树的热刺，后者送给“老虎”两粒进球，使赫尔城升至英超第六名。" data-title="Toothless Tottenham hand Hull win as Tigers move up to sixth" data-date="12-15 06:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-15 06:00</span>
          <span class="news-item-title">托特纳姆队毫无建树，赫尔城队获胜，老虎队升至第六名</span>
          <span class="news-item-title-en">Toothless Tottenham hand Hull win as Tigers move up to sixth</span>
          <span class="news-value-point">💡 爆冷门球队赫尔城在主场以2-0击败毫无建树的热刺，后者送给“老虎”两粒进球，使赫尔城升至英超第六名</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13548674/hull-city-transfers-latest-news-rumours-and-gossip-live-updates-goals-and-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Goooood mask - Hull players explain O&#39;Hara celebrations" data-title="Goooood mask - Hull players explain O&#39;Hara celebrations" data-date="12-15 05:11" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-15 05:11</span>
          <span class="news-item-title">好棒的面具——赫尔城球员解释奥哈拉的庆祝动作</span>
          <span class="news-item-title-en">Goooood mask - Hull players explain O'Hara celebrations</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13623900/manchester-united-have-got-to-stop-playing-like-a-top-team-away-from-home-and-need-to-play-like-a-relegation-side-says-jamie-carragher" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="杰米·卡拉格表示，如果曼联想在客场输给垫底球队水晶宫后改善状态，从而摆脱降级区，就必须停止像顶级球队那样打客场比赛。" data-title="Carra: Man Utd must stop trying to play like a top team away from home" data-date="12-15 04:04" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-15 04:04</span>
          <span class="news-item-title">卡拉格：曼联必须停止在客场试图像顶级球队那样踢球</span>
          <span class="news-item-title-en">Carra: Man Utd must stop trying to play like a top team away from home</span>
          <span class="news-value-point">💡 杰米·卡拉格表示，如果曼联想在客场输给垫底球队水晶宫后改善状态，从而摆脱降级区，就必须停止像顶级球队那样打客场比赛</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13623900/manchester-united-have-got-to-stop-playing-like-a-top-team-away-from-home-and-need-to-play-like-a-relegation-side-says-jamie-carragher" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="杰米·卡拉格表示，如果曼联想在客场输给垫底球队水晶宫后改善状态，从而摆脱降级区，就必须停止像顶级球队那样打客场比赛。" data-title="Carra: Man Utd must stop trying to play like a top team away from home" data-date="12-15 04:04" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-15 04:04</span>
          <span class="news-item-title">卡拉格：曼联必须停止在客场试图像顶级球队那样踢球</span>
          <span class="news-item-title-en">Carra: Man Utd must stop trying to play like a top team away from home</span>
          <span class="news-value-point">💡 杰米·卡拉格表示，如果曼联想在客场输给垫底球队水晶宫后改善状态，从而摆脱降级区，就必须停止像顶级球队那样打客场比赛</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13279298/crystal-palace-transfers-latest-news-rumours-and-gossip-live-updates-goals-and-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Palace latest: Eagles open to ending Guessand’s loan from Villa" data-title="Palace latest: Eagles open to ending Guessand’s loan from Villa" data-date="12-15 03:10" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-15 03:10</span>
          <span class="news-item-title">水晶宫最新消息：水晶宫愿意终止盖桑德的维拉租借</span>
          <span class="news-item-title-en">Palace latest: Eagles open to ending Guessand’s loan from Villa</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025489/tottenham-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Spurs latest: De Zerbi gives Van Hecke, Tonali and Tosin injury updates" data-title="Spurs latest: De Zerbi gives Van Hecke, Tonali and Tosin injury updates" data-date="12-15 03:10" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-15 03:10</span>
          <span class="news-item-title">热刺最新消息：德泽尔比介绍了范·赫克、托纳利和托辛的伤情</span>
          <span class="news-item-title-en">Spurs latest: De Zerbi gives Van Hecke, Tonali and Tosin injury updates</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13623742/gary-neville-man-citys-guilty-verdict-and-uncertainty-over-potential-sanctions-has-to-be-affecting-enzo-marescas-squad" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="天空体育的加里·内维尔坚持认为，曼城球员将受到俱乐部当前不确定性的影响。" data-title="Gary Neville: Man City players must be affected by guilty verdict" data-date="12-14 23:05" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-14 23:05</span>
          <span class="news-item-title">加里·内维尔：曼城球员一定受到了有罪判决的影响</span>
          <span class="news-item-title-en">Gary Neville: Man City players must be affected by guilty verdict</span>
          <span class="news-value-point">💡 天空体育的加里·内维尔坚持认为，曼城球员将受到俱乐部当前不确定性的影响</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13623742/gary-neville-man-citys-guilty-verdict-and-uncertainty-over-potential-sanctions-has-to-be-affecting-enzo-marescas-squad" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="天空体育的加里·内维尔坚持认为，曼城球员将受到俱乐部当前不确定性的影响。" data-title="Gary Neville: Man City players must be affected by guilty verdict" data-date="12-14 23:05" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-14 23:05</span>
          <span class="news-item-title">加里·内维尔：曼城球员一定受到了有罪判决的影响</span>
          <span class="news-item-title-en">Gary Neville: Man City players must be affected by guilty verdict</span>
          <span class="news-value-point">💡 天空体育的加里·内维尔坚持认为，曼城球员将受到俱乐部当前不确定性的影响</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13593363/man-city-charges-latest-live-updates-appeal-news-and-reaction-after-guilty-verdict-from-independent-commission" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="&#39;I’m always confident&#39; - Lord Pannick KC leads Man City appeal" data-title="&#39;I’m always confident&#39; - Lord Pannick KC leads Man City appeal" data-date="12-14 22:27" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-14 22:27</span>
          <span class="news-item-title">“我始终充满信心”——御用大律师潘尼克勋爵领衔曼城上诉案</span>
          <span class="news-item-title-en">'I’m always confident' - Lord Pannick KC leads Man City appeal</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13623781/all-108-efl-matches-from-three-festive-rounds-exclusively-live-on-sky-sports" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Sky Sports 将首次独家直播英格兰足球联赛（EFL）的所有 108 场比赛，包括英冠联赛、英甲联赛和英乙联赛，涵盖从节礼日到 2027 年 1 月 2 日（星期六）的三个完整轮次。" data-title="All 108 EFL matches over festive period on Sky" data-date="12-14 22:11" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-14 22:11</span>
          <span class="news-item-title">节日期间Sky将直播所有108场英格兰足球联赛（EFL）赛事</span>
          <span class="news-item-title-en">All 108 EFL matches over festive period on Sky</span>
          <span class="news-value-point">💡 Sky Sports 将首次独家直播英格兰足球联赛（EFL）的所有 108 场比赛，包括英冠联赛、英甲联赛和英乙联赛，涵盖从节礼日到 2027 …</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13623728/man-city-must-avoid-cupset-against-bradford-and-an-opportunity-everton-cannot-miss-carabao-cup-talking-points" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Carabao Cup talking points: Man City must be aware of Bradford cupset" data-title="Carabao Cup talking points: Man City must be aware of Bradford cupset" data-date="12-14 22:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-14 22:00</span>
          <span class="news-item-title">英格兰联赛杯热点话题：曼城必须警惕布拉德福德的爆冷</span>
          <span class="news-item-title-en">Carabao Cup talking points: Man City must be aware of Bradford cupset</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-15/10748875.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网临汾12月15日电 题：山西洪洞：一个县级安委办的实体化运行观察" data-title="山西洪洞：一个县级安委办的实体化运行观察" data-date="12-15 11:52" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-15 11:52</span>
          <span class="news-item-title">山西洪洞：一个县级安委办的实体化运行观察</span>
          <span class="news-value-point">💡 中新网临汾12月15日电 题：山西洪洞：一个县级安委办的实体化运行观察</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/14/us/newsom-death-row-california-supreme-court.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="加文·纽瑟姆州长希望阻止加利福尼亚州处决548名囚犯。该州最高法院表示，它准备驳回他提出的为其中一半以上的人减刑的请求。" data-title="California Supreme Court Poised to Block Newsom’s Death Row Commutations" data-date="12-15 11:36" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-15 11:36</span>
          <span class="news-item-title">加州最高法院准备阻止纽瑟姆对死刑犯的减刑</span>
          <span class="news-item-title-en">California Supreme Court Poised to Block Newsom’s Death Row Commutations</span>
          <span class="news-value-point">💡 加文·纽瑟姆州长希望阻止加利福尼亚州处决548名囚犯</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-15/10748857.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网12月15日电 据中央气象台网站消息，中央气象台12月15日10时继续发布暴雪黄色预警：" data-title="中央气象台继续发布暴雪黄色预警" data-date="12-15 11:32" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-15 11:32</span>
          <span class="news-item-title">中央气象台继续发布暴雪黄色预警</span>
          <span class="news-value-point">💡 中新网12月15日电 据中央气象台网站消息，中央气象台12月15日10时继续发布暴雪黄色预警：</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-15/10748781.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="“凌晨3点，楼下邻居因婚礼放炮持续了半个多小时，声音穿透力极强，紧闭窗户也挡不住。”青海省西宁市居民李女士对半月谈记者说。" data-title="娶亲“半夜放炮”，该放还是该禁" data-date="12-15 11:23" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-15 11:23</span>
          <span class="news-item-title">娶亲“半夜放炮”，该放还是该禁</span>
          <span class="news-value-point">💡 “凌晨3点，楼下邻居因婚礼放炮持续了半个多小时，声音穿透力极强，紧闭窗户也挡不住</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/041/946.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 15 日消息，科技媒体 SamMobile 昨日（12 月 14 日）发布博文，报道称三星国际版 Galaxy Z Fold9 和 Galaxy Z Fold9 Ultra 两款手机已现身数据库，分别为 SM-F981B 和 SM-F986B。IT之家援引博文介绍，Galaxy Z Fold9 系列沿用 Z Fold8 系列命名规则，后缀 B 代表国际版，主要覆盖中国、美国、加拿大、韩国以外的绝大多数地区。颜色方面，消息称 Galaxy Z Fold9 系列都将提供黑色选项，不过预估沿用 Z Fold8 系列所用的石墨色或相近的深灰色。Z Fold8 系列所用的石墨色硬件规格目前仍未确定，不过早期传闻指出，Fold 9 有望在更纤薄的机身中装入更大容量电池，三星甚至可能在" data-title="三星 Galaxy Z Fold9/Ultra 国际版折叠手机曝光，深灰色打头阵" data-date="12-15 11:21" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-15 11:21</span>
          <span class="news-item-title">三星 Galaxy Z Fold9/Ultra 国际版折叠手机曝光，深灰色打头阵</span>
          <span class="news-value-point">💡 IT之家 12 月 15 日消息，科技媒体 SamMobile 昨日（12 月 14 日）发布博文，报道称三星国际版 Galaxy Z Fold…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-15/10748751.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="12月14日5时13分，甘肃省白银市会宁县发生5.8级地震，造成重大人员伤亡。当晚，甘肃省举行新闻发布会，介绍地震人员搜救和群众安置工作。" data-title="甘肃会宁震区仍可能发生余震！冬季地震避险应对指南" data-date="12-15 11:17" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-15 11:17</span>
          <span class="news-item-title">甘肃会宁震区仍可能发生余震！冬季地震避险应对指南</span>
          <span class="news-value-point">💡 12月14日5时13分，甘肃省白银市会宁县发生5.8级地震，造成重大人员伤亡</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-15/10748855.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="韩国爱宝乐园15日为2023年7月在韩国出生的双胞胎大熊猫姐妹“睿宝”和“辉宝”举行欢送仪式，送别这对陪伴了韩国民众1258天的熊猫姐妹，祝愿它们开启新的幸福生活。" data-title="旅韩双胞胎大熊猫今日启程回国 爱宝乐园举行欢送仪式" data-date="12-15 11:15" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-15 11:15</span>
          <span class="news-item-title">旅韩双胞胎大熊猫今日启程回国 爱宝乐园举行欢送仪式</span>
          <span class="news-value-point">💡 韩国爱宝乐园15日为2023年7月在韩国出生的双胞胎大熊猫姐妹“睿宝”和“辉宝”举行欢送仪式，送别这对陪伴了韩国民众1258天的熊猫姐妹，祝愿它…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-15/10748800.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="新华社兰州12月14日电(刘言明、邵博康)12月14日5时13分许，甘肃白银市会宁县发生5.8级地震，造成重大人员伤亡。人民子弟兵第一时间投入甘肃、宁夏两省抗震救灾。" data-title="人民子弟兵投入甘肃、宁夏抗震救灾" data-date="12-15 11:03" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-15 11:03</span>
          <span class="news-item-title">人民子弟兵投入甘肃、宁夏抗震救灾</span>
          <span class="news-value-point">💡 新华社兰州12月14日电(刘言明、邵博康)12月14日5时13分许，甘肃白银市会宁县发生5.8级地震，造成重大人员伤亡</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-15/10748804.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="最近，一名《VOGUE》编辑晒出自己收到的北京外国语大学学生的实习自荐邮件截图。邮件中，学生主动介绍自己、表达对行业和岗位的兴趣，希望争取实习机会。编辑的回复方式和对这名学生的评价态度引发了巨大争议，相关话题迅速出圈。" data-title="自荐信找实习行得通吗？大学生解锁互联网求职新路径" data-date="12-15 10:59" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-15 10:59</span>
          <span class="news-item-title">自荐信找实习行得通吗？大学生解锁互联网求职新路径</span>
          <span class="news-value-point">💡 最近，一名《VOGUE》编辑晒出自己收到的北京外国语大学学生的实习自荐邮件截图</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-15/10748810.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网杭州12月15日电(林波 孙琳茹)在浙江省杭州市余杭区良渚街道后杨村村民康烈华家的抽屉里，压着一张收条。纸发黄，字也有些淡了。这张收条是浙江省博物馆给他的。" data-title="良渚遗址发现90周年：浙江一个普通人的两次“叫停”" data-date="12-15 10:39" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-15 10:39</span>
          <span class="news-item-title">良渚遗址发现90周年：浙江一个普通人的两次“叫停”</span>
          <span class="news-value-point">💡 中新网杭州12月15日电(林波 孙琳茹)在浙江省杭州市余杭区良渚街道后杨村村民康烈华家的抽屉里，压着一张收条</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-15/10748805.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网合肥12月15日电 (记者 张强 韩苏原)安徽省气象台15日6时变更发布暴雪黄色预警，预计未来24小时，该省沿淮淮河以南地区有中到大雪，江淮之间南部和沿江部分地区有暴雪到大暴雪。" data-title="安徽暴雪预警升级 合肥迎明显降雪" data-date="12-15 10:35" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-15 10:35</span>
          <span class="news-item-title">安徽暴雪预警升级 合肥迎明显降雪</span>
          <span class="news-value-point">💡 中新网合肥12月15日电 (记者 张强 韩苏原)安徽省气象台15日6时变更发布暴雪黄色预警，预计未来24小时，该省沿淮淮河以南地区有中到大雪，江…</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/14/oracle-thumbs-its-nose-at-ai-bears-says-its-fully-funded-through-2030-for-its-ai-build-out/" target="_blank" rel="noopener" data-cat="zonghe" data-summary="尽管如此，甲骨文的剩余履约义务仍表明了资本支出与收入之间的差距。" data-title="Oracle thumbs its nose at AI bears, says it’s ‘fully funded’ through 2030 for its AI build out" data-date="12-15 08:46" data-source="TechCrunch">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-15 08:46</span>
          <span class="news-item-title">甲骨文对看空人工智能的人嗤之以鼻，表示其人工智能的建设“资金充足”，直至2030年。</span>
          <span class="news-item-title-en">Oracle thumbs its nose at AI bears, says it’s ‘fully funded’ through 2030 for its AI build out</span>
          <span class="news-value-point">💡 尽管如此，甲骨文的剩余履约义务仍表明了资本支出与收入之间的差距</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cwrkg3r1ly7go/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zonghe" data-summary="女儿在校园遇害后，黄丽萍如今向涉案男生及其父母、校方人员和马来西亚政府提出民事诉讼。" data-title="少年校内杀学姐因“精神失常”判无罪，死者母亲追寻公道" data-date="12-15 08:00" data-source="BBC">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-15 08:00</span>
          <span class="news-item-title">少年校内杀学姐因“精神失常”判无罪，死者母亲追寻公道</span>
          <span class="news-value-point">💡 女儿在校园遇害后，黄丽萍如今向涉案男生及其父母、校方人员和马来西亚政府提出民事诉讼</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/14/us/bar-exam-tampering-lawyers-arkansas.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="萨曼莎·斯蒂芬森被告知，在一名法院雇员被指控篡改考试成绩后，她的律师执照将不再有效。现在，她正努力挽救自己的职业生涯。" data-title="Rigged Bar Exam Scores Mean These Lawyers May Lose Their Licenses" data-date="12-15 07:27" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-15 07:27</span>
          <span class="news-item-title">司法考试分数造假意味着这些律师可能会失去执照</span>
          <span class="news-item-title-en">Rigged Bar Exam Scores Mean These Lawyers May Lose Their Licenses</span>
          <span class="news-value-point">💡 萨曼莎·斯蒂芬森被告知，在一名法院雇员被指控篡改考试成绩后，她的律师执照将不再有效</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/14/arts/music/best-pop-songs.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Our critics picked their top 10 tracks of the year." data-title="Best Songs of 2026" data-date="12-15 07:03" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-15 07:03</span>
          <span class="news-item-title">Best Songs of 2026</span>
          <span class="news-value-point">💡 Our critics picked their top 10 tracks of the year.</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-15 11:57（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
