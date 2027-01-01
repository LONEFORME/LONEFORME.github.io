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
      <span>2027-01-01 16:58 抓取更新</span>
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
  <div class="ov-item"><span class="ov-num">7</span><span class="ov-label">独立信源</span></div>
  <div class="ov-item"><span class="ov-num">4</span><span class="ov-label">覆盖频道</span></div>
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×24 · 天空体育×11</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.chinanews.com.cn/gn/2027/01-01/10758477.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="贵州遵义，连续十次获评全国双拥模范城。九十多年前，遵义，写下中国革命的伟大转折。九十多年后，这片红色热土见证了无数退役军人的人生转折。" data-title="这里有个“八一”班：当过兵的人，就不怕苦累！" data-date="01-01 16:25" data-source="中国新闻网">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
        <span class="hero-featured-date">🕒 01-01 16:25</span>
      </div>
      <h2 class="hero-featured-title">这里有个“八一”班：当过兵的人，就不怕苦累！</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.chinanews.com.cn/gn/2027/01-01/10758471.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="一条线如何“丈量”2026？从AI算力爆发，到光伏装机历史性超越煤电；从C919国产大飞机加速商业化，到2000亿件快递串起万家灯火，每一组带着中国刻度的数据背后，都是我们奋勇向前的坚实脚步。" data-title="一条线，“丈量”2026" data-date="01-01 16:25" data-source="中国新闻网">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
      </div>
      <p class="hero-sub-title">一条线，“丈量”2026</p>
    </a>
    <a class="hero-sub-card" href="https://www.bbc.co.uk/sport/football/articles/cknvv58z779mo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="BBC Sport FPL expert Holly Shand looks at some of the biggest dilemmas facing Fantasy Premier League managers heading into gameweek 19." data-title="Which striker is top priority? FPL gameweek 19 dilemmas" data-date="01-01 16:50" data-source="BBC">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-bbc">🇬🇧 BBC</span>
      </div>
      <p class="hero-sub-title">Which striker is top priority? FPL gameweek 19 dilemmas</p>
    </a>
    <a class="hero-sub-card" href="https://www.nytimes.com/2026/12/31/world/new-years-2027-celebrations-photos.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="看看世界各地的人们是如何迎接新年的。" data-title="New Year’s 2027: Celebrations Around the World" data-date="01-01 16:55" data-source="纽约时报">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
      </div>
      <p class="hero-sub-title">2027年新年：世界各地的庆祝活动</p>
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
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2027/01-01/10758477.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="贵州遵义，连续十次获评全国双拥模范城。九十多年前，遵义，写下中国革命的伟大转折。九十多年后，这片红色热土见证了无数退役军人的人生转折。" data-title="这里有个“八一”班：当过兵的人，就不怕苦累！" data-date="01-01 16:25" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-01 16:25</span>
          <span class="news-item-title">这里有个“八一”班：当过兵的人，就不怕苦累！</span>
          <span class="news-value-point">💡 贵州遵义，连续十次获评全国双拥模范城</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2027/01-01/10758319.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="学习笔记丨新年贺词里的这些金句，温暖又有力！" data-title="学习笔记丨新年贺词里的这些金句，温暖又有力！" data-date="01-01 16:09" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-01 16:09</span>
          <span class="news-item-title">学习笔记丨新年贺词里的这些金句，温暖又有力！</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2027/01-01/10758333.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="“当今世界变乱交织。中俄美三国元首实现历史性会晤，发表和平宣言，为推动全球稳定、安全、发展发挥积极作用。我们在上合、金砖、G20等国际场合阐发中国主张，四大全球倡议汇聚广泛共识。国际上的新朋老友纷至沓来，亚太经合组织深圳会议发出共促繁荣的时代强音。”二〇二七年新年贺词中，习近平主席回望2026年中国外交成就，表示中国愿同各国一起，立己达人、美美与共、同行大道，推动构建人类命运共同体。" data-title="做动荡世界的稳定力量" data-date="01-01 16:08" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-01 16:08</span>
          <span class="news-item-title">做动荡世界的稳定力量</span>
          <span class="news-value-point">💡 “当今世界变乱交织</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2027/01-01/10758330.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="用新的奋斗书写新的华章(社论)" data-title="用新的奋斗书写新的华章（社论）" data-date="01-01 16:08" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-01 16:08</span>
          <span class="news-item-title">用新的奋斗书写新的华章（社论）</span>
          <span class="news-value-point">💡 用新的奋斗书写新的华章(社论)</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2027/01-01/10758326.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="新年前夕，国家主席习近平发表二〇二七年新年贺词，表示“希望更多台湾同胞参与到两岸和平发展和祖国统一大业中来”。这句殷切期望，彰显包括台湾同胞在内全体中华儿女的共同心愿，为新一年两岸关系发展指明了方向。" data-title="总台海峡时评丨希望更多台湾同胞参与到两岸和平发展和祖国统一大业中来" data-date="01-01 16:07" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-01 16:07</span>
          <span class="news-item-title">总台海峡时评丨希望更多台湾同胞参与到两岸和平发展和祖国统一大业中来</span>
          <span class="news-value-point">💡 新年前夕，国家主席习近平发表二〇二七年新年贺词，表示“希望更多台湾同胞参与到两岸和平发展和祖国统一大业中来”</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2027/01-01/10758508.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网宜昌1月1日电 (郭晓莹 蒋艳玲)记者1月1日从长江三峡通航管理获悉，2026年三峡枢纽通过量达1.64亿吨，保障4000余万吨民生物资顺利过坝；三峡升船机全年客运量达65.7万人次，创历史新高。" data-title="三峡枢纽2026年通过量达1.64亿吨" data-date="01-01 15:59" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-01 15:59</span>
          <span class="news-item-title">三峡枢纽2026年通过量达1.64亿吨</span>
          <span class="news-value-point">💡 中新网宜昌1月1日电 (郭晓莹 蒋艳玲)记者1月1日从长江三峡通航管理获悉，2026年三峡枢纽通过量达1.64亿吨，保障4000余万吨民生物资顺…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2027/01-01/10758400.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网1月1日电 据美国全国广播公司(NBC)报道，当地时间2026年12月31日，美国总统特朗普对该媒体表示，其政府正努力帮助滞留在古巴的美国公民离开该国。" data-title="特朗普：正努力帮助滞留在古巴的美国公民离开" data-date="01-01 12:17" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-01 12:17</span>
          <span class="news-item-title">特朗普：正努力帮助滞留在古巴的美国公民离开</span>
          <span class="news-value-point">💡 中新网1月1日电 据美国全国广播公司(NBC)报道，当地时间2026年12月31日，美国总统特朗普对该媒体表示，其政府正努力帮助滞留在古巴的美国…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2027/01-01/10758361.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社华盛顿12月31日电 美国总统特朗普2026年12月31日宣布，美国环境保护署署长李·泽尔丁(Lee Zeldin)即日起将兼任美国常驻联合国代理代表，以填补迈克尔·华尔兹留下的空缺。" data-title="特朗普任命李·泽尔丁为美国常驻联合国代理代表" data-date="01-01 11:08" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-01 11:08</span>
          <span class="news-item-title">特朗普任命李·泽尔丁为美国常驻联合国代理代表</span>
          <span class="news-value-point">💡 中新社华盛顿12月31日电 美国总统特朗普2026年12月31日宣布，美国环境保护署署长李·泽尔丁(Lee Zeldin)即日起将兼任美国常驻联…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2027/01-01/10758363.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网1月1日电 当地时间2026年12月31日，古巴国家主席迪亚斯-卡内尔在社交媒体平台上发文表示，古巴坚信可以通过相互尊重、严肃且负责任的对话处理同美国的矛盾。" data-title="谈及古美对话，古巴国家主席最新发声" data-date="01-01 10:38" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-01 10:38</span>
          <span class="news-item-title">谈及古美对话，古巴国家主席最新发声</span>
          <span class="news-value-point">💡 中新网1月1日电 当地时间2026年12月31日，古巴国家主席迪亚斯-卡内尔在社交媒体平台上发文表示，古巴坚信可以通过相互尊重、严肃且负责任的对…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2027/01-01/10758320.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网1月1日电 综合报道，当地时间2026年12月31日，美国总统特朗普在社交媒体上宣布，任命李·泽尔丁为美国常驻联合国代理代表。" data-title="特朗普宣布：任命李·泽尔丁为美国常驻联合国代理代表" data-date="01-01 09:35" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-01 09:35</span>
          <span class="news-item-title">特朗普宣布：任命李·泽尔丁为美国常驻联合国代理代表</span>
          <span class="news-value-point">💡 中新网1月1日电 综合报道，当地时间2026年12月31日，美国总统特朗普在社交媒体上宣布，任命李·泽尔丁为美国常驻联合国代理代表</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2027/01-01/10758304.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网1月1日电 2027年已在世界各地次第启幕，有人在漫天烟花中迎来零点的钟声，有人在诚挚的期许中告别旧年……" data-title="70万个气球、33声钟响、1360公斤心愿彩纸……全球相继迎接2027年" data-date="01-01 08:40" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-01 08:40</span>
          <span class="news-item-title">70万个气球、33声钟响、1360公斤心愿彩纸……全球相继迎接2027年</span>
          <span class="news-value-point">💡 中新网1月1日电 2027年已在世界各地次第启幕，有人在漫天烟花中迎来零点的钟声，有人在诚挚的期许中告别旧年……</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2027/01-01/10758301.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网1月1日电(管娜 甘甜)过去一年，世界多地硝烟四起，动荡不断。美国总统特朗普下令对伊朗、古巴等8个国家实施军事行动；全球超1亿人仍处于离开家园、流离失所的状态；日本政府通过2027财年预算，防卫费案再创新高引民众抗议……" data-title="2027年度前瞻：聚焦国际时事“五大看点”，世界将向何处去？" data-date="01-01 08:29" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-01 08:29</span>
          <span class="news-item-title">2027年度前瞻：聚焦国际时事“五大看点”，世界将向何处去？</span>
          <span class="news-value-point">💡 中新网1月1日电(管娜 甘甜)过去一年，世界多地硝烟四起，动荡不断</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2027/01-01/10758295.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社伦敦12月31日电 (记者 欧阳开宇)英国政府12月31日发布数据显示，2026年经英吉利海峡搭乘小型船只偷渡抵达英国的非法移民共计25636人，全年人数有望创下六年来新低。" data-title="2026年小船偷渡抵英人数降至六年新低" data-date="01-01 07:55" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-01 07:55</span>
          <span class="news-item-title">2026年小船偷渡抵英人数降至六年新低</span>
          <span class="news-value-point">💡 中新社伦敦12月31日电 (记者 欧阳开宇)英国政府12月31日发布数据显示，2026年经英吉利海峡搭乘小型船只偷渡抵达英国的非法移民共计256…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/31/business/oil-prices-iran-war.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="有报道称，特朗普总统正在考虑恢复袭击，这令石油交易商感到震惊。" data-title="Jump in Oil Prices Serves as Reminder of Iran War’s Economic Toll" data-date="01-01 02:41" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">01-01 02:41</span>
          <span class="news-item-title">油价飙升提醒人们伊朗战争的经济代价</span>
          <span class="news-item-title-en">Jump in Oil Prices Serves as Reminder of Iran War’s Economic Toll</span>
          <span class="news-value-point">💡 有报道称，特朗普总统正在考虑恢复袭击，这令石油交易商感到震惊</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2027/01-01/10758278.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京1月1日电(记者 李京统)2027年的大幕今日拉开。这一年，党的二十一大将要召开，一些特殊时间节点也值得铭记。" data-title="前瞻2027：党的二十一大召开 人民军队迎建军百年" data-date="01-01 00:24" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-01 00:24</span>
          <span class="news-item-title">前瞻2027：党的二十一大召开 人民军队迎建军百年</span>
          <span class="news-value-point">💡 中新网北京1月1日电(记者 李京统)2027年的大幕今日拉开</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2027/01-01/10758471.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="一条线如何“丈量”2026？从AI算力爆发，到光伏装机历史性超越煤电；从C919国产大飞机加速商业化，到2000亿件快递串起万家灯火，每一组带着中国刻度的数据背后，都是我们奋勇向前的坚实脚步。" data-title="一条线，“丈量”2026" data-date="01-01 16:25" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-01 16:25</span>
          <span class="news-item-title">一条线，“丈量”2026</span>
          <span class="news-value-point">💡 一条线如何“丈量”2026</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/050/784.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 1 月 1 日消息，安全公司 StepSecurity 今天（1 月 1 日）发布博文，披露开源安全工具厂商 ProjectDiscovery 的多个 GitHub 仓库出现 CI 密钥泄露事件。IT之家注：CI 是“持续集成”（Continuous Integration）的简称，指开发者每次提交代码后，系统自动完成构建、测试等检查的做法。它的目的是尽早发现问题，减少人工重复操作。本次事件涉及访问 Token、GitHub Actions 改动，以及带有效签名的探测模板被发布。ProjectDiscovery 事后回应称，这是其使用自有 AI 智能体开展的大规模红队演练，但智能体“超出了预定范围”。据 StepSecurity 分析，问题出在 nuclei-templates 仓" data-title="大水冲了龙王庙：安全厂商内部 AI 攻防演练失控，真把自家开源代码库给“黑”了" data-date="01-01 16:24" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">01-01 16:24</span>
          <span class="news-item-title">大水冲了龙王庙：安全厂商内部 AI 攻防演练失控，真把自家开源代码库给“黑”了</span>
          <span class="news-value-point">💡 IT之家 1 月 1 日消息，安全公司 StepSecurity 今天（1 月 1 日）发布博文，披露开源安全工具厂商 ProjectDisco…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/050/780.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 1 月 1 日消息，据 Semafor 当地时间周四援引美国国家情报总监 Jay Clayton（杰伊 · 克莱顿）的消息报道，OpenAI、Anthropic、Meta 及其他美国主要科技公司已聘请独立机构，对其 AI 安全性进行监测，这是今年早些时候科技公司与白宫签署的非约束性协议的一部分。作为白宫超级智能（Super Intelligence）协议签署方，这些公司还指定了内部审核团队，并成立了独立的董事会级委员会以监督内部控制。图源：PixabayIT之家从报道获悉，来自谷歌、SpaceX、英伟达、亚马逊和微软等公司代表也签署了该协议。报道认为，任命这些监督员将有助于强化行政部门的立场：即 AI 企业能够实现自我监管，而无需采用立法者所提议的那种监管规定。杰伊 · 克莱顿表示" data-title="美国白宫出手，OpenAI、Anthropic 等头部科技公司已聘请独立机构监管 AI" data-date="01-01 16:18" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">01-01 16:18</span>
          <span class="news-item-title">美国白宫出手，OpenAI、Anthropic 等头部科技公司已聘请独立机构监管 AI</span>
          <span class="news-value-point">💡 IT之家 1 月 1 日消息，据 Semafor 当地时间周四援引美国国家情报总监 Jay Clayton（杰伊 · 克莱顿）的消息报道，Ope…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2027/01-01/10758480.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="中新网海口1月1日电 (记者 王晓斌)1月1日，海南省算力券政策正式施行。根据《海南省算力券管理办法(试行)》，企业购买智能算力服务用于大模型训练推理、AI行业应用、数据标注等场景，可按合同实际结算金额的20%获得财政奖励，单家企业年度累计兑现不超过200万元，每次兑现最低不少于1万元。" data-title="海南算力券政策今起施行：买智能算力补20%" data-date="01-01 15:59" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-01 15:59</span>
          <span class="news-item-title">海南算力券政策今起施行：买智能算力补20%</span>
          <span class="news-value-point">💡 中新网海口1月1日电 (记者 王晓斌)1月1日，海南省算力券政策正式施行</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/cyber-security/nsa-cisa-and-nist-confirm-ai-discovered-weaknesses-in-public-key-cryptography-us-government-urges-immediate-mitigation-as-chrome-and-firefox-prepare-to-drop-p-256-certificates-by-march-2027" target="_blank" rel="noopener" data-cat="keji" data-summary="作为12月2日联合声明的后续行动，美国五个联邦机构确认，前沿人工智能实验室的发现使DSA、已弃用的Diffie-Hellman群、基于配对的加密技术以及P-384和P-521以外的素域椭圆曲线" data-title="NSA, CISA, and NIST confirm AI discovered weaknesses in public-key cryptography — US government urges immediate mitigation as Chrome and Firefox prepare to drop P-256 certificates by March 2027" data-date="01-01 03:52" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">01-01 03:52</span>
          <span class="news-item-title">美国国家安全局、CISA 和美国国家标准与技术研究院证实，人工智能发现了公钥加密中的漏洞——美国政府敦促立即采取缓解措施，因为 Chrome 和 Firefox 计划在 2027 年 3 月前弃用 P-256 证书。</span>
          <span class="news-item-title-en">NSA, CISA, and NIST confirm AI discovered weaknesses in public-key cryptography — US government urges immediate mitigation as Chrome and Firefox prepare to drop P-256 certificates by March 2027</span>
          <span class="news-value-point">💡 作为12月2日联合声明的后续行动，美国五个联邦机构确认，前沿人工智能实验室的发现使DSA、已弃用的Diffie-Hellman群、基于配对的加密…</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/31/ai-is-coming-up-with-math-that-even-experts-find-strange/" target="_blank" rel="noopener" data-cat="keji" data-summary="人工智能现在可能正在产生自己的想法，包括一种奇怪的新型数学。" data-title="AI is coming up with math that even experts find strange" data-date="01-01 03:27" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">01-01 03:27</span>
          <span class="news-item-title">人工智能正在提出连专家都觉得奇怪的数学方法</span>
          <span class="news-item-title-en">AI is coming up with math that even experts find strange</span>
          <span class="news-value-point">💡 人工智能现在可能正在产生自己的想法，包括一种奇怪的新型数学</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/metas-ai-chief-called-humans-so-stupid-and-said-ai-giants-will-hollow-out-the-economy-he-now-apologizes-after-backlash-from-leaked-audio" target="_blank" rel="noopener" data-cat="keji" data-summary="亚历山大·王（Alexandr Wang）的争议性言论出现在一段泄露的录音中，该录音来自今年夏天举行的一场活动。" data-title="Meta’s AI chief apologizes for calling humans ‘so stupid’ and saying AI giants will hollow out the economy — apology comes after backlash from leaked audio" data-date="01-01 03:07" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">01-01 03:07</span>
          <span class="news-item-title">Meta的首席人工智能官因称人类“如此愚蠢”以及人工智能巨头将掏空经济而道歉——此次道歉是在一段音频泄露后引发强烈反响之后作出的。</span>
          <span class="news-item-title-en">Meta’s AI chief apologizes for calling humans ‘so stupid’ and saying AI giants will hollow out the economy — apology comes after backlash from leaked audio</span>
          <span class="news-value-point">💡 亚历山大·王（Alexandr Wang）的争议性言论出现在一段泄露的录音中，该录音来自今年夏天举行的一场活动</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/31/the-ai-graveyard-a-running-list-of-projects-and-startups-that-didnt-make-it/" target="_blank" rel="noopener" data-cat="keji" data-summary="从苹果一再推迟Siri AI到OpenAI凌乱的“超级应用”发布，以下是关闭或未达到预期的人工智能项目。" data-title="The AI graveyard: a running list of projects and startups that didn’t make it" data-date="01-01 02:30" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">01-01 02:30</span>
          <span class="news-item-title">人工智能墓地：未成功完成的项目和初创公司的运行列表</span>
          <span class="news-item-title-en">The AI graveyard: a running list of projects and startups that didn’t make it</span>
          <span class="news-value-point">💡 从苹果一再推迟Siri AI到OpenAI凌乱的“超级应用”发布，以下是关闭或未达到预期的人工智能项目</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/claude-users-sue-anthropic-over-hidden-umber-finch-scanning-software-that-functioned-as-spyware-proposed-classes-cover-free-pro-max-and-ultra-accounts-checked-between-december-15-and-27" target="_blank" rel="noopener" data-cat="keji" data-summary="12月30日，两名Claude订阅用户在加利福尼亚州北区法院对Anthropic提起拟议的集体诉讼，指控该公司利用Claude Desktop更新秘密安装了Umber Finch，这是一个用于检查使用情况的隐藏组件。" data-title="Claude users sue Anthropic over hidden ‘Umber Finch’ scanning software that functioned as spyware — proposed classes cover Free, Pro, Max, and Ultra accounts checked between December 15 and 27" data-date="01-01 01:32" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">01-01 01:32</span>
          <span class="news-item-title">Claude用户起诉Anthropic使用具有间谍软件功能的隐藏式“Umber Finch”扫描软件——拟议的集体诉讼涵盖12月15日至27日期间被检查的免费、Pro、Max和Ultra账户。</span>
          <span class="news-item-title-en">Claude users sue Anthropic over hidden ‘Umber Finch’ scanning software that functioned as spyware — proposed classes cover Free, Pro, Max, and Ultra accounts checked between December 15 and 27</span>
          <span class="news-value-point">💡 12月30日，两名Claude订阅用户在加利福尼亚州北区法院对Anthropic提起拟议的集体诉讼，指控该公司利用Claude Desktop更…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/semiconductors/high-na-euv-unlocks-curved-chip-interconnects-that-improve-chip-frequencies-early-imec-design-study-demonstrates-2-5-percent-frequency-gain-on-1nm-class-process" target="_blank" rel="noopener" data-cat="keji" data-summary="三星、imec 和 ASML 展示了具有 18 nm 金属间距的曲线性互连，采用高数值孔径 EUV，设计规则限制更少，可将 A10 逻辑块的时钟频率提高 2.5%，并简化互连堆叠。" data-title="High-NA EUV unlocks curved chip interconnects that improve chip frequencies" data-date="01-01 01:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">01-01 01:00</span>
          <span class="news-item-title">高数值孔径 EUV 实现曲面芯片互连，从而提高芯片频率</span>
          <span class="news-item-title-en">High-NA EUV unlocks curved chip interconnects that improve chip frequencies</span>
          <span class="news-value-point">💡 三星、imec 和 ASML 展示了具有 18 nm 金属间距的曲线性互连，采用高数值孔径 EUV，设计规则限制更少，可将 A10 逻辑块的时钟…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/policy/whistleblower-claims-supermicro-ceo-knew-about-bribes-in-ai-gpu-smuggling-scheme-nvidia-inspector-allegedly-paid-off-while-middlemen-offered-colleagues-up-to-usd100-000-to-look-the-other-way-as-illicit-sales-continued-for-years" target="_blank" rel="noopener" data-cat="keji" data-summary="这些指控将超微电脑及其首席执行官置于人工智能芯片走私丑闻的漩涡之中。" data-title="Whistleblower claims Supermicro CEO knew about bribes in AI GPU smuggling scheme" data-date="01-01 00:12" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">01-01 00:12</span>
          <span class="news-item-title">举报人声称，超微首席执行官知晓人工智能（AI）图形处理器（GPU）走私计划中的贿赂行为</span>
          <span class="news-item-title-en">Whistleblower claims Supermicro CEO knew about bribes in AI GPU smuggling scheme</span>
          <span class="news-value-point">💡 这些指控将超微电脑及其首席执行官置于人工智能芯片走私丑闻的漩涡之中</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/ssds/lexar-nq780-2tb-ssd-review" target="_blank" rel="noopener" data-cat="keji" data-summary="Lexar NQ780 将无 DRAM 的 InnoGrit IG5236 与较旧的英特尔 144 层 QLC 搭配使用，性能仅属勉强及格。" data-title="Lexar NQ780 2TB SSD review: Fast enough, but steep pricing" data-date="01-01 00:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">01-01 00:00</span>
          <span class="news-item-title">Lexar NQ780 2TB SSD 评测：速度够快，但价格高昂</span>
          <span class="news-item-title-en">Lexar NQ780 2TB SSD review: Fast enough, but steep pricing</span>
          <span class="news-value-point">💡 Lexar NQ780 将无 DRAM 的 InnoGrit IG5236 与较旧的英特尔 144 层 QLC 搭配使用，性能仅属勉强及格</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/050/668.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 31 日消息，华为计算官微今日发文，宣布 Atlas 650E 深度适配 DeepInfer 算子库，完成 DeepSeek-V4.1-Flash 模型的部署与推理优化，在 128K 上下文实测中，单卡纯解码吞吐突破 5000 tokens/s，平均单字时延低至 8.1 毫秒。▲ Atlas 650E × DeepSeek-V4.1-Flash 性能表现据华为介绍，此次优化基于 vLLM-Ascend v0.35.0rc POC（概念验证）版本，测试模型包含 5520 亿主干参数和 1960 亿 Engram 参数。相比 vLLM-Ascend v0.34.0rc，128K 上下文场景下的纯解码吞吐提升 61.7%，端到端吞吐提升 44.6%。华为此次采用双机 16 卡" data-title="华为升腾 Atlas 650E 推理提速：DeepSeek-V4.1-Flash 单卡解码突破 5000 tokens/s，吞吐最高提升 81.4%" data-date="12-31 23:33" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-31 23:33</span>
          <span class="news-item-title">华为升腾 Atlas 650E 推理提速：DeepSeek-V4.1-Flash 单卡解码突破 5000 tokens/s，吞吐最高提升 81.4%</span>
          <span class="news-value-point">💡 IT之家 12 月 31 日消息，华为计算官微今日发文，宣布 Atlas 650E 深度适配 DeepInfer 算子库，完成 DeepSeek…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/050/665.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 31 日消息，借助开源工具 nv-uefi-unlocker，GitHub 用户 ZuzeTt 于当地时间 12 月 31 日提交了首个 TU106 版 GTX 1650 的解锁报告。他成功将这款原本只有 896 个 CUDA 核心的 GPU 恢复了完整的 TU106 配置，使其 CUDA 核心增至 2304 个，同时激活了“RTX”显卡才有的 RT 核心与 Tensor 核心，整体规格直接提升到 RTX 2070 级别，《赛博朋克 2077》游戏帧率达到解锁前的 3.54 倍之高。ZuzeTt 使用的是 NV UEFI Unlocker 最新 v2.3.0-rc7 实验版本，将该显卡启用的流式多处理器（SM）数量从 14 个增加至 36 个，图形处理集群（GPC）数量从" data-title="英伟达 GTX 1650 显卡上演“开核”奇迹：成功解锁 RT 与 Tensor 核心，2304 核追平 RTX 2070" data-date="12-31 23:11" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-31 23:11</span>
          <span class="news-item-title">英伟达 GTX 1650 显卡上演“开核”奇迹：成功解锁 RT 与 Tensor 核心，2304 核追平 RTX 2070</span>
          <span class="news-value-point">💡 IT之家 12 月 31 日消息，借助开源工具 nv-uefi-unlocker，GitHub 用户 ZuzeTt 于当地时间 12 月 31 …</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/050/663.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 31 日消息，SemiAnalysis 于当地时间 12 月 30 日发布年终特别播客节目，对 2027 年 AI 行业与存储芯片市场作出展望。节目中，多位分析师指出，CPU 与存储芯片的需求正在与 AI 加速器周期脱钩。分析师 Sagar Kumathe 预计，即便 AI 加速器增速在 2028 年放缓，2027 年至 2028 年的 CPU 需求也不会减弱。针对存储芯片，Sagar Kumathe 给出了各类产品的当前毛利率估算：通用 DRAM 约 92%、服务器 DRAM 约 93%、移动及 PC 端 DRAM 处于 80% 高位至 90% 出头的区间。此外，他指出 HBM 在经历多轮价格重谈后，目前毛利率在 80% 左右或以下。Sagar Kumathe 指出，即" data-title="SemiAnalysis：通用 DRAM 毛利率约 92%，价格腰斩仍能超 80%" data-date="12-31 22:53" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-31 22:53</span>
          <span class="news-item-title">SemiAnalysis：通用 DRAM 毛利率约 92%，价格腰斩仍能超 80%</span>
          <span class="news-value-point">💡 IT之家 12 月 31 日消息，SemiAnalysis 于当地时间 12 月 30 日发布年终特别播客节目，对 2027 年 AI 行业与存…</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cknvv58z779mo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="BBC Sport FPL expert Holly Shand looks at some of the biggest dilemmas facing Fantasy Premier League managers heading into gameweek 19." data-title="Which striker is top priority? FPL gameweek 19 dilemmas" data-date="01-01 16:50" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">01-01 16:50</span>
          <span class="news-item-title">Which striker is top priority? FPL gameweek 19 dilemmas</span>
          <span class="news-value-point">💡 BBC Sport FPL expert Holly Shand looks at some of the biggest dilemmas f…</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/ckm225d7mn31o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Espanyol have granted Everton permission to speak with striker Roberto Fernandez about a transfer in January." data-title="Everton to open talks with Espanyol striker Fernandez" data-date="01-01 04:03" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">01-01 04:03</span>
          <span class="news-item-title">Everton to open talks with Espanyol striker Fernandez</span>
          <span class="news-value-point">💡 Espanyol have granted Everton permission to speak with striker Roberto F…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025492/man-utd-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Man Utd latest: &#39;Excellent relations&#39; helped conclude JJ Gabriel&#39;s Real move" data-title="Man Utd latest: &#39;Excellent relations&#39; helped conclude JJ Gabriel&#39;s Real move" data-date="01-01 01:18" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">01-01 01:18</span>
          <span class="news-item-title">曼联最新消息：“良好关系”促成加布里埃尔·马丁内利转会皇家马德里</span>
          <span class="news-item-title-en">Man Utd latest: 'Excellent relations' helped conclude JJ Gabriel's Real move</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/12507208/football-latest-news-gossip" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Gary Neville Podcast: Man Utd have turned a corner" data-title="Gary Neville Podcast: Man Utd have turned a corner" data-date="01-01 01:10" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">01-01 01:10</span>
          <span class="news-item-title">加里·内维尔播客：曼联已走出低谷</span>
          <span class="news-item-title-en">Gary Neville Podcast: Man Utd have turned a corner</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c6pwwzjvd2ddo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Everton are optimistic they will have new owners by summer 2027 as talks over a sale progress." data-title="Everton aiming to have new owners by summer 2027" data-date="01-01 01:01" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">01-01 01:01</span>
          <span class="news-item-title">Everton aiming to have new owners by summer 2027</span>
          <span class="news-value-point">💡 Everton are optimistic they will have new owners by summer 2027 as talks…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13279303/everton-transfers-latest-news-rumours-and-gossip-live-updates-goals-and-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Everton latest: Offer made for Espanyol striker" data-title="Everton latest: Offer made for Espanyol striker" data-date="01-01 01:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">01-01 01:00</span>
          <span class="news-item-title">埃弗顿最新消息：已向西班牙人前锋提出报价</span>
          <span class="news-item-title-en">Everton latest: Offer made for Espanyol striker</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/12476234/transfer-centre-live-football-transfer-news-updates-and-rumours" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Transfer Centre LIVE! English window opens on New Year&#39;s Day" data-title="Transfer Centre LIVE! English window opens on New Year&#39;s Day" data-date="01-01 01:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">01-01 01:00</span>
          <span class="news-item-title">转会中心直播！英语窗口将在元旦开启</span>
          <span class="news-item-title-en">Transfer Centre LIVE! English window opens on New Year's Day</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13279303/everton-transfers-latest-news-rumours-and-gossip-live-updates-goals-and-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Everton latest: Offer made for Espanyol striker" data-title="Everton latest: Offer made for Espanyol striker" data-date="01-01 01:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">01-01 01:00</span>
          <span class="news-item-title">埃弗顿最新消息：已向西班牙人前锋提出报价</span>
          <span class="news-item-title-en">Everton latest: Offer made for Espanyol striker</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cjy566g6ggvro?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="皇家马德里同意与曼联备受好评的前锋JJ·加布里埃尔签约三年。" data-title="Real Madrid agree to sign Gabriel, 16, on three" data-date="01-01 00:28" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">01-01 00:28</span>
          <span class="news-item-title">皇家马德里同意与 16 岁的加布里埃尔签约三年</span>
          <span class="news-item-title-en">Real Madrid agree to sign Gabriel, 16, on three</span>
          <span class="news-value-point">💡 皇家马德里同意与曼联备受好评的前锋JJ·加布里埃尔签约三年</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13628940/jj-gabriel-transfer-news-real-madrid-agree-deal-with-manchester-united-to-sign-16-year-old-starlet" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="皇家马德里已与曼联达成协议，签下 16 岁的 JJ·加布里埃尔。" data-title="Real Madrid agree deal with Man Utd to sign 16" data-date="01-01 00:14" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">01-01 00:14</span>
          <span class="news-item-title">皇家马德里与曼联达成协议，签下 16 岁球员</span>
          <span class="news-item-title-en">Real Madrid agree deal with Man Utd to sign 16</span>
          <span class="news-value-point">💡 皇家马德里已与曼联达成协议，签下 16 岁的 JJ·加布里埃尔</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13628940/jj-gabriel-transfer-news-real-madrid-agree-deal-with-manchester-united-to-sign-16-year-old-starlet" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="皇家马德里已与曼联达成协议，签下 16 岁的 JJ·加布里埃尔。" data-title="Real Madrid agree deal with Man Utd to sign 16" data-date="01-01 00:14" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">01-01 00:14</span>
          <span class="news-item-title">皇家马德里与曼联达成协议，签下 16 岁球员</span>
          <span class="news-item-title-en">Real Madrid agree deal with Man Utd to sign 16</span>
          <span class="news-value-point">💡 皇家马德里已与曼联达成协议，签下 16 岁的 JJ·加布里埃尔</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cmx22eqvyr2do?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="BBC Sport football expert Chris Sutton takes on singer-songwriter and Spurs fan Nippa, plus the BBC readers and AI, with his predictions for the midweek Premier League fixtures." data-title="Sutton&#39;s predictions v singer-songwriter &amp; Spurs fan Nippa" data-date="12-31 23:32" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-31 23:32</span>
          <span class="news-item-title">Sutton's predictions v singer-songwriter & Spurs fan Nippa</span>
          <span class="news-value-point">💡 BBC Sport football expert Chris Sutton takes on singer-songwriter and Sp…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13628918/daniel-farke-leeds-manager-signs-new-contract-until-the-summer-of-2029" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="利兹联主教练丹尼尔·法尔克与俱乐部签下新合同，直至2029年夏季。" data-title="Farke signs new Leeds contract" data-date="12-31 22:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-31 22:00</span>
          <span class="news-item-title">弗里克与利兹联签下新合同</span>
          <span class="news-item-title-en">Farke signs new Leeds contract</span>
          <span class="news-value-point">💡 利兹联主教练丹尼尔·法尔克与俱乐部签下新合同，直至2029年夏季</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13628918/daniel-farke-leeds-manager-signs-new-contract-until-the-summer-of-2029" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="利兹联主教练丹尼尔·法尔克与俱乐部签下新合同，直至2029年夏季。" data-title="Farke signs new Leeds contract" data-date="12-31 22:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-31 22:00</span>
          <span class="news-item-title">弗里克与利兹联签下新合同</span>
          <span class="news-item-title-en">Farke signs new Leeds contract</span>
          <span class="news-value-point">💡 利兹联主教练丹尼尔·法尔克与俱乐部签下新合同，直至2029年夏季</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cw244qg6n9d2o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Leeds United manager Daniel Farke signs a new deal with the club to extend his stay until 2029." data-title="Farke signs new Leeds deal until 2029" data-date="12-31 21:59" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-31 21:59</span>
          <span class="news-item-title">Farke signs new Leeds deal until 2029</span>
          <span class="news-value-point">💡 Leeds United manager Daniel Farke signs a new deal with the club to exte…</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.nytimes.com/2026/12/31/world/new-years-2027-celebrations-photos.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="看看世界各地的人们是如何迎接新年的。" data-title="New Year’s 2027: Celebrations Around the World" data-date="01-01 16:55" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">01-01 16:55</span>
          <span class="news-item-title">2027年新年：世界各地的庆祝活动</span>
          <span class="news-item-title-en">New Year’s 2027: Celebrations Around the World</span>
          <span class="news-value-point">💡 看看世界各地的人们是如何迎接新年的</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2027/01-01/10758552.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网上海1月1日电 (陈静 曹乃文)上海边检总站方面2027年1月1日披露，2026年，上海边检机关累计查验出入境人数超4395.7万人次，同比增长2.4%；查验出入境(港)交通运输工具29.8万架(艘)次。" data-title="2026年上海口岸人员和货物跨境流动更加活跃" data-date="01-01 16:48" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-01 16:48</span>
          <span class="news-item-title">2026年上海口岸人员和货物跨境流动更加活跃</span>
          <span class="news-value-point">💡 中新网上海1月1日电 (陈静 曹乃文)上海边检总站方面2027年1月1日披露，2026年，上海边检机关累计查验出入境人数超4395.7万人次，同…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2027/01-01/10758549.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网漳州1月1日电 (杜彩玉 谢水龙)2026 年12月31日，坦桑尼亚籍“康诺帕斯11(CANOPUS CARGO11)”轮满载1150吨工程设备顺利离泊，驶向桑给巴尔岛，至此福建漳州顺利打通坦桑尼亚航线。" data-title="福建漳州口岸开辟至坦桑尼亚新航线" data-date="01-01 16:48" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-01 16:48</span>
          <span class="news-item-title">福建漳州口岸开辟至坦桑尼亚新航线</span>
          <span class="news-value-point">💡 中新网漳州1月1日电 (杜彩玉 谢水龙)2026 年12月31日，坦桑尼亚籍“康诺帕斯11(CANOPUS CARGO11)”轮满载1150吨工…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2027/01-01/10758535.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网大兴安岭1月1日电 (王力 田德雨)2027年1月1日早晨7时55分，据漠河阿木尔国家气象站监测显示，地处北纬53度的阿木尔林业局气温骤降至-44.2℃，极寒之下，“神州北极”广袤的林海雪原呈现云海奇观。" data-title="黑龙江漠河：" data-date="01-01 16:43" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-01 16:43</span>
          <span class="news-item-title">黑龙江漠河：</span>
          <span class="news-value-point">💡 中新网大兴安岭1月1日电 (王力 田德雨)2027年1月1日早晨7时55分，据漠河阿木尔国家气象站监测显示，地处北纬53度的阿木尔林业局气温骤降…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2027/01-01/10758544.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网嘉兴1月1日电(傅飞扬 杨思慧)朝光启岁，万事向新。1月1日，在浙江省嘉兴市海盐县鱼鳞石塘，近万名市民游客相聚一堂，迎接新的一年。" data-title="“最美日出”带火小城 浙江海盐近万人“追光”迎新年" data-date="01-01 16:43" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-01 16:43</span>
          <span class="news-item-title">“最美日出”带火小城 浙江海盐近万人“追光”迎新年</span>
          <span class="news-value-point">💡 中新网嘉兴1月1日电(傅飞扬 杨思慧)朝光启岁，万事向新</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2027/01-01/10758547.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网伊春1月1日电 题：伊春林海深处 “年味”正浓" data-title="伊春林海深处 “年味”正浓" data-date="01-01 16:42" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-01 16:42</span>
          <span class="news-item-title">伊春林海深处 “年味”正浓</span>
          <span class="news-value-point">💡 中新网伊春1月1日电 题：伊春林海深处 “年味”正浓</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2027/01-01/10758531.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网柳州1月1日电(明学德 吴向正 赵波)辞旧迎新之际，2026年12月31日22时22分，载有180名游客的Y8201次“桂行天下”旅游列车从广西柳州站驶出，驶向广东茂名西站，开启为期3天的粤西滨海之旅。" data-title="广西柳州开出新年首趟旅游专列 180名游客赴粤迎新" data-date="01-01 16:41" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-01 16:41</span>
          <span class="news-item-title">广西柳州开出新年首趟旅游专列 180名游客赴粤迎新</span>
          <span class="news-value-point">💡 中新网柳州1月1日电(明学德 吴向正 赵波)辞旧迎新之际，2026年12月31日22时22分，载有180名游客的Y8201次“桂行天下”旅游列车…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2027/01-01/10758546.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网北京1月1日电 (记者 孙自法)青藏高原北部何时、为何以“阶梯式”隆升并向北扩展？这是理解板块碰撞如何塑造亚洲地貌的关键，也是地学界长期争论的焦点。" data-title="青藏高原北部为何“阶梯式”隆升？玉树杂多盆地综合研究发现新证据" data-date="01-01 16:40" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-01 16:40</span>
          <span class="news-item-title">青藏高原北部为何“阶梯式”隆升？玉树杂多盆地综合研究发现新证据</span>
          <span class="news-value-point">💡 中新网北京1月1日电 (记者 孙自法)青藏高原北部何时、为何以“阶梯式”隆升并向北扩展</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2027/01-01/10758538.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网上海1月1日电(记者 许婧)2027年1月1日，新年的第一缕晨光洒在上海兴业路上，中共一大纪念馆在肃穆与暖意交织中迎来新岁。从升旗仪式到快闪音乐党课，从研学小课堂、专题展讲解到寻迹答题、纪念票兑换，一场场活动让元旦这一天充实而庄重，也让市民观众共赴了一场有仪式感、有温度、有思想分量的文化之约。" data-title="上海：新年首日，在党的诞生地开启别开生面的“新年第一课”" data-date="01-01 16:38" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-01 16:38</span>
          <span class="news-item-title">上海：新年首日，在党的诞生地开启别开生面的“新年第一课”</span>
          <span class="news-value-point">💡 中新网上海1月1日电(记者 许婧)2027年1月1日，新年的第一缕晨光洒在上海兴业路上，中共一大纪念馆在肃穆与暖意交织中迎来新岁</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/050/785.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 1 月 1 日消息，广汽旗下昊铂埃安 BU 今日宣布 2026 年全年终端销量 410407 辆，同比上升 24.75%；12 月终端销量 45132 辆，创年内新高，连续 10 个月同比正增长。官方将这份成绩概括为“逆势十连增，重回 40 万 +”需要注意的是，410407 辆为终端销量口径。广汽集团 11 月产销快报显示，广汽埃安 1-11 月批发销量 369706 辆，同比增长 49.11%，12 月批发数据尚待集团产销快报披露。从产品结构看，埃安 i60 仍是主力，11 月终端销量 1.51 万辆，2026 年累计达 12 万辆，2027 款上市以来订单连续两个月突破 2 万辆。埃安 Ray7 于 11 月 12 日上市，2 小时订单超 7256 辆。官方数据显示，昊铂埃安" data-title="重回 40 万辆：广汽昊铂埃安 2026 年终端销量同比增 24.75%，连续十个月正增长" data-date="01-01 16:30" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">01-01 16:30</span>
          <span class="news-item-title">重回 40 万辆：广汽昊铂埃安 2026 年终端销量同比增 24.75%，连续十个月正增长</span>
          <span class="news-value-point">💡 IT之家 1 月 1 日消息，广汽旗下昊铂埃安 BU 今日宣布 2026 年全年终端销量 410407 辆，同比上升 24.75%</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/050/782.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 1 月 1 日消息，岚图汽车今日官宣，2026 年全年累计交付 145,377 辆，30 万以上车型占比 64%。2026 年 12 月 19 日，岚图汽车发布全球发展战略，宣布其已进入全球 60 多个国家和地区，并建成 300 多个海外销售及服务网点。根据规划，到 2030 年，岚图汽车将布局六大洲，进入 100 多个国家和地区，建立 500 个海外销售及服务网点，面向全球推出 10 余款新车型。同时，面向 2030 年，岚图将推出 6 款原生右舵车型。" data-title="岚图汽车 2026 年累计交付 14.5 万辆，30 万以上车型占比 64%" data-date="01-01 16:23" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">01-01 16:23</span>
          <span class="news-item-title">岚图汽车 2026 年累计交付 14.5 万辆，30 万以上车型占比 64%</span>
          <span class="news-value-point">💡 IT之家 1 月 1 日消息，岚图汽车今日官宣，2026 年全年累计交付 145,377 辆，30 万以上车型占比 64%</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/050/781.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 1 月 1 日消息，2027 年第一天，蔚来创始人、董事长兼 CEO 李斌在哈尔滨开启新年东北市场考察行程，并宣布“神州北极换电路线”将在今年全线贯通，全程超 2200 公里。李斌宣布，蔚来计划在 2027 年内将换电站一路建到漠河，神州北极换电路线届时全线贯通。该路线全长超过 2200 公里，沿途将布局 20 座蔚来换电站；贯通后，用户可从辽宁大连出发，全程通过换电补能抵达位于黑龙江的漠河。李斌表示，两年前他曾从大连经换电抵达哈尔滨，但从哈尔滨到漠河一段依赖充电。他提到黑河目前已有一座换电站，今年的目标是把神州北极线全线打通。同时，蔚来在东北地区的基建节奏也将显著加快：2027 年东北三省新建换电站数量，将超过此前八年累计建站总数的一半，他还强调“是保底 50%”而不是上限 50" data-title="直达“中国北极”漠河：李斌宣布蔚来 2027 年要新建 1000 座换电站，东北一年新建站超过去八年一半" data-date="01-01 16:21" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">01-01 16:21</span>
          <span class="news-item-title">直达“中国北极”漠河：李斌宣布蔚来 2027 年要新建 1000 座换电站，东北一年新建站超过去八年一半</span>
          <span class="news-value-point">💡 IT之家 1 月 1 日消息，2027 年第一天，蔚来创始人、董事长兼 CEO 李斌在哈尔滨开启新年东北市场考察行程，并宣布“神州北极换电路线”…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/050/778.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 1 月 1 日消息，科技媒体 Windows Latest 今天（1 月 1 日）发布博文，报道称尽管微软确认新版 Bliss 壁纸全程没有使用 AI，但在社交媒体上用户并不买账，相关讨论的热度至今不减，且负面评论居多。IT之家注：Bliss 是 Windows XP 的默认壁纸，是无数人开机时的共同记忆：蓝天白云下，一座宁静的绿色草坡。微软在最新重制版中保留原图的配色，再融入 Windows 11 蓝色花朵壁纸 Bloom 的褶皱造型。最终画面是一片光滑、泛着光泽的绿色波浪。该媒体表示在 X 等社交媒体平台上，关于重制版 Bliss 壁纸的话题热度依然很高，但大部分都是网友的吐糟。有人留言：“兄弟，这草坡怎么了？”获赞最高的回复只有一句“气场全崩，太掉价了”，IT之家发稿前共有" data-title="微软重制版 Bliss 壁纸被吐槽，网友毒舌“好好的草坡变成了绿色牙膏广告拍摄地”" data-date="01-01 16:03" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">01-01 16:03</span>
          <span class="news-item-title">微软重制版 Bliss 壁纸被吐槽，网友毒舌“好好的草坡变成了绿色牙膏广告拍摄地”</span>
          <span class="news-value-point">💡 IT之家 1 月 1 日消息，科技媒体 Windows Latest 今天（1 月 1 日）发布博文，报道称尽管微软确认新版 Bliss 壁纸全…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/nfl/news/12040/13629032/nfl-cincinnati-bengals-win-afc-north-as-jamarr-chase-and-joe-burrow-star-in-overtime-win-over-baltimore-ravens" target="_blank" rel="noopener" data-cat="zonghe" data-summary="The Cincinnati Bengals clinched the AFC North title on New Year&#39;s Eve with a thrilling 37-30 overtime victory over the Baltimore Ravens, in which Ja&#39;Marr Chase claimed three of Joe Burrow&#39;s four touchdown passes." data-title="Bengals clinch AFC North title as Chase dominates the Ravens" data-date="01-01 15:12" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">01-01 15:12</span>
          <span class="news-item-title">Bengals clinch AFC North title as Chase dominates the Ravens</span>
          <span class="news-value-point">💡 The Cincinnati Bengals clinched the AFC North title on New Year's Eve wi…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/f1/news/12040/13625328/f1-2027-car-and-livery-launch-dates-and-schedule-for-new-formula-1-season-including-f1-the-show-in-milan" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Keep up with all the latest confirmed dates for Formula 1 pre-season when teams will reveal their new cars and liveries for the 2027 campaign." data-title="When are F1 teams launching 2027 cars and liveries?" data-date="01-01 15:00" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">01-01 15:00</span>
          <span class="news-item-title">When are F1 teams launching 2027 cars and liveries?</span>
          <span class="news-value-point">💡 Keep up with all the latest confirmed dates for Formula 1 pre-season whe…</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2027-01-01 16:58（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
