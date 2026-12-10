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
      <span>2026-12-10 11:24 抓取更新</span>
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
        <span class="channel-count">59</span>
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
        <span class="channel-count">14</span>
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
  <div class="ov-item"><span class="ov-num">59</span><span class="ov-label">今日动态</span></div>
  <div class="ov-item"><span class="ov-num">8</span><span class="ov-label">独立信源</span></div>
  <div class="ov-item"><span class="ov-num">4</span><span class="ov-label">覆盖频道</span></div>
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×19 · 天空体育×10</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.chinanews.com.cn/gn/2026/12-10/10745961.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="12月7日，习近平总书记主持中共中央政治局会议。会议强调：“更好统筹国内国际两个大局，更好统筹发展和安全”“推进高水平对外开放，高质量共建‘一带一路’”。" data-title="风浪再大，以“和”为舟就能靠岸" data-date="12-10 11:21" data-source="中国新闻网">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
        <span class="hero-featured-date">🕒 12-10 11:21</span>
      </div>
      <h2 class="hero-featured-title">风浪再大，以“和”为舟就能靠岸</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.bbc.com/zhongwen/articles/c63rgyl7w73eo/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="keji" data-summary="黄仁勋的行为已引发多项针对 Nvidia 业务运作的调查。" data-title="Nvidia将黄仁勋年薪降至1美元 涉中国间谍丑闻恐面临巨额罚款" data-date="12-10 11:04" data-source="BBC">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-bbc">🇬🇧 BBC</span>
      </div>
      <p class="hero-sub-title">Nvidia将黄仁勋年薪降至1美元 涉中国间谍丑闻恐面临巨额罚款</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/football/news/12040/13622142/arsenal-2-4-real-madrid-jose-mourinho-says-his-team-exploited-arsenals-dna-as-jude-bellingham-praises-manager-masterclass" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在皇家马德里队于欧冠比赛中以4-2大胜阿森纳队后，何塞·穆里尼奥透露，他的皇马球队“利用了阿森纳队的DNA”。" data-title="Mourinho says &#39;we exploited Arsenal&#39;s DNA&#39; as Jude praises Jose masterclass" data-date="12-10 07:02" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">穆里尼奥表示“我们利用了阿森纳的DNA”，朱德称赞何塞的精彩表现</p>
    </a>
    <a class="hero-sub-card" href="https://www.chinanews.com.cn/sh/2026/12-10/10746030.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="学做AI短剧包就业月入可观？" data-title="学做AI短剧包就业月入可观？" data-date="12-10 11:12" data-source="中国新闻网">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
      </div>
      <p class="hero-sub-title">学做AI短剧包就业月入可观？</p>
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
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-10/10745961.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="12月7日，习近平总书记主持中共中央政治局会议。会议强调：“更好统筹国内国际两个大局，更好统筹发展和安全”“推进高水平对外开放，高质量共建‘一带一路’”。" data-title="风浪再大，以“和”为舟就能靠岸" data-date="12-10 11:21" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-10 11:21</span>
          <span class="news-item-title">风浪再大，以“和”为舟就能靠岸</span>
          <span class="news-value-point">💡 12月7日，习近平总书记主持中共中央政治局会议</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-10/10746034.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网巴西贝洛奥里藏特12月9日电(罗素芳)米纳斯吉拉斯联邦大学(UFMG)第八届高等教育与教学方法创新大会日前在巴西东南部米纳斯吉拉斯州首府贝洛奥里藏特举行。塞阿拉联邦大学孔子学院中方院长、前南开大学高等教育研究所所长茹宁受邀参会开讲中国高等教育发展与创新。" data-title="中巴高等教育交流共话大学发展与教育创新" data-date="12-10 11:20" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-10 11:20</span>
          <span class="news-item-title">中巴高等教育交流共话大学发展与教育创新</span>
          <span class="news-value-point">💡 中新网巴西贝洛奥里藏特12月9日电(罗素芳)米纳斯吉拉斯联邦大学(UFMG)第八届高等教育与教学方法创新大会日前在巴西东南部米纳斯吉拉斯州首府贝…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-10/10745999.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月10日电 亚松森消息：当地时间9日凌晨，强风暴袭击巴拉圭首都亚松森等多个地区，造成至少11人死亡，多地电力及饮用水供应受到影响。" data-title="巴拉圭遭强风暴袭击造成至少11人死亡" data-date="12-10 11:17" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-10 11:17</span>
          <span class="news-item-title">巴拉圭遭强风暴袭击造成至少11人死亡</span>
          <span class="news-value-point">💡 中新社北京12月10日电 亚松森消息：当地时间9日凌晨，强风暴袭击巴拉圭首都亚松森等多个地区，造成至少11人死亡，多地电力及饮用水供应受到影响</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-10/10745948.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月10日电 波哥大消息：当地时间9日，哥伦比亚总统德拉埃斯普列亚在社交媒体上表示，他当天疑似遭遇一起未遂恐怖袭击，该事件造成1人死亡、1人重伤。" data-title="哥伦比亚总统称疑似遭未遂恐怖袭击 事件致1死1重伤" data-date="12-10 11:16" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-10 11:16</span>
          <span class="news-item-title">哥伦比亚总统称疑似遭未遂恐怖袭击 事件致1死1重伤</span>
          <span class="news-value-point">💡 中新社北京12月10日电 波哥大消息：当地时间9日，哥伦比亚总统德拉埃斯普列亚在社交媒体上表示，他当天疑似遭遇一起未遂恐怖袭击，该事件造成1人死…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-10/10745932.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网巴黎12月10日电(龚梦婷)据法国媒体8日报道，欧洲天然气基础设施协会最新数据显示，法国天然气储备率11月初尚为85%，上周末已跌破60%关口，最近一个月内下降25个百分点。" data-title="法国天然气储备率最近一个月明显下降" data-date="12-10 11:11" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-10 11:11</span>
          <span class="news-item-title">法国天然气储备率最近一个月明显下降</span>
          <span class="news-value-point">💡 中新网巴黎12月10日电(龚梦婷)据法国媒体8日报道，欧洲天然气基础设施协会最新数据显示，法国天然气储备率11月初尚为85%，上周末已跌破60%…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-10/10745930.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网柏林12月10日电 德国国防部长鲍里斯·皮斯托里乌斯与军方领导层9日在柏林公布国防军重组方案，计划大幅扩充德国联邦国防军。" data-title="德国联邦国防军未来三年拟增设约150个部队单位和机构" data-date="12-10 11:04" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-10 11:04</span>
          <span class="news-item-title">德国联邦国防军未来三年拟增设约150个部队单位和机构</span>
          <span class="news-value-point">💡 中新网柏林12月10日电 德国国防部长鲍里斯·皮斯托里乌斯与军方领导层9日在柏林公布国防军重组方案，计划大幅扩充德国联邦国防军</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-10/10745907.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月10日电 波哥大消息：当地时间12月9日，哥伦比亚西北部安蒂奥基亚省省长安德烈斯·胡利安通过社交媒体宣布，哥军方前一晚在该省针对非法武装组织“海湾帮”实施空袭，初步估计击毙至少20名该组织成员。" data-title="哥伦比亚军方对“海湾帮”实施空袭 约20名武装人员身亡" data-date="12-10 11:02" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-10 11:02</span>
          <span class="news-item-title">哥伦比亚军方对“海湾帮”实施空袭 约20名武装人员身亡</span>
          <span class="news-value-point">💡 中新社北京12月10日电 波哥大消息：当地时间12月9日，哥伦比亚西北部安蒂奥基亚省省长安德烈斯·胡利安通过社交媒体宣布，哥军方前一晚在该省针对…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-10/10746016.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="大江新闻讯 全媒体记者温小强报道：红色经典课文《七根火柴》里，那位在茫茫草地守护火种、牺牲时依旧心怀信仰的“无名战士”，曾打动一代又一代读者。但很多人不知道，这个深入人心的文学形象，有着鲜活的现实原型——江西石城籍红军战士郑金煜。" data-title="一场跨越19年的寻访，揭开《七根火柴》中无名战士的身世之谜" data-date="12-10 10:46" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-10 10:46</span>
          <span class="news-item-title">一场跨越19年的寻访，揭开《七根火柴》中无名战士的身世之谜</span>
          <span class="news-value-point">💡 大江新闻讯 全媒体记者温小强报道：红色经典课文《七根火柴》里，那位在茫茫草地守护火种、牺牲时依旧心怀信仰的“无名战士”，曾打动一代又一代读者</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-10/10746008.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中国新闻周刊记者：倪纷纷" data-title="政务直播，要降温吗？" data-date="12-10 10:36" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-10 10:36</span>
          <span class="news-item-title">政务直播，要降温吗？</span>
          <span class="news-value-point">💡 中国新闻周刊记者：倪纷纷</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-10/10745965.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网珠海12月10日电 题：从军迷狂欢到全民奔赴 中国航展为何“一票难求”？" data-title="从军迷狂欢到全民奔赴 中国航展为何“一票难求”？" data-date="12-10 10:14" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-10 10:14</span>
          <span class="news-item-title">从军迷狂欢到全民奔赴 中国航展为何“一票难求”？</span>
          <span class="news-value-point">💡 中新网珠海12月10日电 题：从军迷狂欢到全民奔赴 中国航展为何“一票难求”</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-10/10745956.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="12月10日，记者从雄安新区获悉，“雄安一卡通”社会保障卡今天成功加载中铁银通应用功能，在全国率先实现现行的北京西站-雄安站的京雄城际“免预约购票乘车”。" data-title="“雄安一卡通”功能上新 京雄城际6站刷卡即乘" data-date="12-10 10:02" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-10 10:02</span>
          <span class="news-item-title">“雄安一卡通”功能上新 京雄城际6站刷卡即乘</span>
          <span class="news-value-point">💡 12月10日，记者从雄安新区获悉，“雄安一卡通”社会保障卡今天成功加载中铁银通应用功能，在全国率先实现现行的北京西站-雄安站的京雄城际“免预约购…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-10/10745950.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月10日电 (记者 马帅莎)据中国航天科技集团消息，北京时间12月10日7时27分，中国在酒泉卫星发射中心使用长征四号乙运载火箭，将遥感五十六号22-27星发射升空，卫星顺利进入预定轨道，发射任务取得圆满成功。" data-title="中国成功发射遥感五十六号22" data-date="12-10 10:00" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-10 10:00</span>
          <span class="news-item-title">中国成功发射遥感五十六号22</span>
          <span class="news-value-point">💡 中新社北京12月10日电 (记者 马帅莎)据中国航天科技集团消息，北京时间12月10日7时27分，中国在酒泉卫星发射中心使用长征四号乙运载火箭，…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/09/us/american-bar-association-accreditation.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="此举对该国最大的法律组织是一次打击，也是特朗普政府努力重塑高等教育的又一例证。" data-title="Trump Administration Strips American Bar Association’s Ability to Accredit Law Schools" data-date="12-10 09:44" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-10 09:44</span>
          <span class="news-item-title">特朗普政府剥夺美国律师协会认证法学院的资格</span>
          <span class="news-item-title-en">Trump Administration Strips American Bar Association’s Ability to Accredit Law Schools</span>
          <span class="news-value-point">💡 此举对该国最大的法律组织是一次打击，也是特朗普政府努力重塑高等教育的又一例证</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-10/10745937.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="原标题：新华社权威快报｜世界最大直径高铁盾构机“领航号”贯通穿越长江隧道" data-title="世界最大直径高铁盾构机“领航号”贯通穿越长江隧道" data-date="12-10 09:41" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-10 09:41</span>
          <span class="news-item-title">世界最大直径高铁盾构机“领航号”贯通穿越长江隧道</span>
          <span class="news-value-point">💡 原标题：新华社权威快报｜世界最大直径高铁盾构机“领航号”贯通穿越长江隧道</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/09/us/politics/house-spending-bill.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="众议院批准了一项为政府提供资金的措施，资金将持续到3月，但参议院仍希望通过一项不同的措施，其中包括一项大型的年终政策一揽子计划。" data-title="House Passes Bill to Avert Government Shutdown, but a Deal Is Elusive" data-date="12-10 08:23" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-10 08:23</span>
          <span class="news-item-title">众议院通过法案以避免政府停摆，但达成协议仍遥遥无期</span>
          <span class="news-item-title-en">House Passes Bill to Avert Government Shutdown, but a Deal Is Elusive</span>
          <span class="news-value-point">💡 众议院批准了一项为政府提供资金的措施，资金将持续到3月，但参议院仍希望通过一项不同的措施，其中包括一项大型的年终政策一揽子计划</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/c63rgyl7w73eo/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="keji" data-summary="黄仁勋的行为已引发多项针对 Nvidia 业务运作的调查。" data-title="Nvidia将黄仁勋年薪降至1美元 涉中国间谍丑闻恐面临巨额罚款" data-date="12-10 11:04" data-source="BBC">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-10 11:04</span>
          <span class="news-item-title">Nvidia将黄仁勋年薪降至1美元 涉中国间谍丑闻恐面临巨额罚款</span>
          <span class="news-value-point">💡 黄仁勋的行为已引发多项针对 Nvidia 业务运作的调查</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/039/665.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 10 日消息，Anthropic 昨日（12 月 9 日）发布博文，宣布联合 OpenAI、Okta 等共同制定“工作负载授权授予”（WAG）标准。这是一项基于 OAuth 的开放标准，相当于给每个 AI 智能体颁发短期的“专属工作证”，让其在访问各类工具和系统时，实现身份可追溯、权限可控。IT之家注：WAG 全称为 Workload Authorization Grant，由 Anthropic、Okta、OpenAI、Ping、Defakto 等公司的工程师共同起草，已提交互联网工程任务组（IETF），目前进入草案（draft-carleton-workload-authz-grant）阶段。Anthropic 指出过去的授权机制默认每个请求背后都有真人操作。一旦智能" data-title="Anthropic 联手 OpenAI 编写 WAG 标准，为 AI 智能体配“专属工作证”" data-date="12-10 10:53" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-10 10:53</span>
          <span class="news-item-title">Anthropic 联手 OpenAI 编写 WAG 标准，为 AI 智能体配“专属工作证”</span>
          <span class="news-value-point">💡 IT之家 12 月 10 日消息，Anthropic 昨日（12 月 9 日）发布博文，宣布联合 OpenAI、Okta 等共同制定“工作负载授…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/039/663.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 10 日消息，比亚迪半导体今天（10 日）宣布推出二代偏航率传感器 ——BIE1T7A1，是集成三轴陀螺和三轴加速度计的通用型惯性测量单元。据介绍，该产品主要用于测量汽车行驶过程中车辆的俯仰角、翻滚角、偏航角以及汽车前进方向上纵向加速度、横向加速度、重力加速度；还可与 GNSS 系统相互配合，为汽车提供精确位置和车辆状态信息。据比亚迪介绍，近年来，智能辅助驾驶高速演进，持续向高阶化、全域覆盖方向发展。随之而来的是，隧道、地下车库等无卫星信号的复杂极端环境，对定位系统提出严峻考验。在 GNSS 系统失效、外部感知（摄像头、雷达）受限时，车规级 IMU 凭借自主感知，完全不依赖任何外部信号，持续输出车辆的姿态、航向，并通过惯性推算提供位置参考，成为辅助驾驶中可靠且不可替代的定" data-title="比亚迪半导体推出二代偏航率传感器 BIE1T7A1：辅助驾驶、无人机导航都能用" data-date="12-10 10:44" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-10 10:44</span>
          <span class="news-item-title">比亚迪半导体推出二代偏航率传感器 BIE1T7A1：辅助驾驶、无人机导航都能用</span>
          <span class="news-value-point">💡 IT之家 12 月 10 日消息，比亚迪半导体今天（10 日）宣布推出二代偏航率传感器 ——BIE1T7A1，是集成三轴陀螺和三轴加速度计的通用…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/039/661.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 10 日消息，彭博社今天（12 月 10 日）发布博文，报道称 OpenAI 正测试一项新功能，计划让 AI 智能体 dots 代表用户拨打外呼电话。IT之家援引博文介绍，负责 ChatGPT 中 dots 研发的 OpenAI 员工萨米尔 · 艾哈迈德（Samir Ahmed）周三在 X 平台表示，已经邀请小部分用户测试通话功能。他同时强调，用户的 dot 在通话中会始终主动表明自己的 AI 助手身份。报道指出 Meta 的 Muse、谷歌的 Gemini 以及 SpaceX 的 Grok Bot 等智能体工具，均已加入类似的通话能力。在实际使用中，用户已经借助外呼功能，让 AI 智能体应对复杂的客服电话菜单，或代替自己长时间等待接通。不过，接听电话的企业是否愿意接受" data-title="AI 帮你预约餐厅等：OpenAI 正测试让 ChatGPT dots 替你开口打电话" data-date="12-10 10:37" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-10 10:37</span>
          <span class="news-item-title">AI 帮你预约餐厅等：OpenAI 正测试让 ChatGPT dots 替你开口打电话</span>
          <span class="news-value-point">💡 IT之家 12 月 10 日消息，彭博社今天（12 月 10 日）发布博文，报道称 OpenAI 正测试一项新功能，计划让 AI 智能体 dot…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/039/659.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 10 日消息，网络攻击导致美国至少 17 个州的失业救济系统运营陷入瘫痪，并引发了“死者申领失业救济金”数量激增的乱象。据美联社（Associated Press）报道，此次网络攻击波及全美至少 17 个州的失业救济系统，其中 7 个州已将其相关门户网站紧急下线。该通讯社援引一名受影响州的不具名政府官员的消息称，堪萨斯州、马里兰州、密苏里州、新泽西州、宾夕法尼亚州、南卡罗来纳州、南达科他州、得克萨斯州和威斯康星州用于申领失业救济金的网站均处于离线状态。该官员透露，目前不仅出现了已故人员申领失业保险金的激增现象，还有异常数量的申请人邮箱和银行账户信息被篡改。近期接连发生的技术系统瘫痪事件，以及政府官员们对迫在眉睫的网络安全威胁发出的警告，暴露出外界日益加剧的担忧：人工智能正" data-title="网络攻击致美国 17 州失业救济系统瘫痪，引发死者申领救济金乱象" data-date="12-10 10:30" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-10 10:30</span>
          <span class="news-item-title">网络攻击致美国 17 州失业救济系统瘫痪，引发死者申领救济金乱象</span>
          <span class="news-value-point">💡 IT之家 12 月 10 日消息，网络攻击导致美国至少 17 个州的失业救济系统运营陷入瘫痪，并引发了“死者申领失业救济金”数量激增的乱象</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/039/655.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 10 日消息，OpenAI 昨日（12 月 9 日）发布论文，联合宾夕法尼亚大学、耶鲁大学的研究人员，详细介绍文本水印技术 textGrain 方法。截至 2026 年 12 月，OpenAI 已在欧盟地区对符合条件的 ChatGPT 与 Codex 文本输出应用该技术，API 客户可在受支持的模型上自愿开启。在原理方面，大模型写字是一个词元接一个词元地“抽签”，而水印的做法，是让抽签结果与一串由密钥生成的伪随机数产生关联。难点在于，关联越强，越容易识别，但文字也越单一。textGrain 的思路是给“多样性损失”设一个预算：用 β 表示每个位置允许损失的采样熵占原始熵的比例，并可连续调节。技术上，它把水印建模为熵正则化的最优传输问题，再通过词表分块（实验常用 32 块）" data-title="OpenAI 公开 AI 文本水印 textGrain 研究：改动 20% 单词，识别率降至 47.26%" data-date="12-10 10:27" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-10 10:27</span>
          <span class="news-item-title">OpenAI 公开 AI 文本水印 textGrain 研究：改动 20% 单词，识别率降至 47.26%</span>
          <span class="news-value-point">💡 IT之家 12 月 10 日消息，OpenAI 昨日（12 月 9 日）发布论文，联合宾夕法尼亚大学、耶鲁大学的研究人员，详细介绍文本水印技术 …</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/09/nothing-plans-to-be-more-than-a-challenger-in-ai-wearables-says-carl-pei/" target="_blank" rel="noopener" data-cat="keji" data-summary="裴说，Nothing在流程上还不是一家原生人工智能公司，他希望公司在这方面能更快地发展。" data-title="Nothing plans to be more than a challenger in AI wearables, says Carl Pei" data-date="12-10 10:00" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-10 10:00</span>
          <span class="news-item-title">Carl Pei表示，Nothing计划在人工智能可穿戴设备领域成为挑战者，仅此而已。</span>
          <span class="news-item-title-en">Nothing plans to be more than a challenger in AI wearables, says Carl Pei</span>
          <span class="news-value-point">💡 裴说，Nothing在流程上还不是一家原生人工智能公司，他希望公司在这方面能更快地发展</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/09/nvidia-just-issued-a-slew-of-new-warnings-about-problems-with-its-business/" target="_blank" rel="noopener" data-cat="keji" data-summary="英伟达的官方10-Q报告中充满了警告和对自身业务问题的承认，内容涉及出口合规、对华销售以及新云业务的困境等。" data-title="Nvidia just issued a slew of new warnings about problems with its business" data-date="12-10 08:38" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-10 08:38</span>
          <span class="news-item-title">英伟达刚刚发布了一系列关于其业务问题的新警告</span>
          <span class="news-item-title-en">Nvidia just issued a slew of new warnings about problems with its business</span>
          <span class="news-value-point">💡 英伟达的官方10-Q报告中充满了警告和对自身业务问题的承认，内容涉及出口合规、对华销售以及新云业务的困境等</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/ai-artificial-intelligence/1053443/openai-chatgpt-violent-conversations" target="_blank" rel="noopener" data-cat="keji" data-summary="OpenAI详细介绍了ChatGPT中的新安全措施，以干预“表现出对暴力持续且令人担忧的兴趣”的对话，包括自动聊天内警告、结束对话以及暂停用户账户访问权限。该公司声称，在测试中，" data-title="OpenAI says ChatGPT has new interventions for conversations involving a ‘risk of violence’ to others" data-date="12-10 07:19" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-10 07:19</span>
          <span class="news-item-title">OpenAI表示，ChatGPT对涉及“暴力风险”的对话采取了新的干预措施</span>
          <span class="news-item-title-en">OpenAI says ChatGPT has new interventions for conversations involving a ‘risk of violence’ to others</span>
          <span class="news-value-point">💡 OpenAI详细介绍了ChatGPT中的新安全措施，以干预“表现出对暴力持续且令人担忧的兴趣”的对话，包括自动聊天内警告、结束对话以及暂停用户账…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/ssds/global-retail-ssd-shipments-fell-19-percent-in-2025-amid-sky-high-nand-prices-seven-of-the-top-10-brands-are-now-chinese-as-smaller-firms-get-pushed-out" target="_blank" rel="noopener" data-cat="keji" data-summary="由于芯片价格高企、需求下降以及 NAND 闪存工厂持续专注于企业领域，全球零售 SSD 出货量同比下降了 19%" data-title="Global retail SSD shipments fell 19% in 2025 amid sky" data-date="12-10 06:30" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-10 06:30</span>
          <span class="news-item-title">2025年全球零售SSD出货量将下降19%</span>
          <span class="news-item-title-en">Global retail SSD shipments fell 19% in 2025 amid sky</span>
          <span class="news-value-point">💡 由于芯片价格高企、需求下降以及 NAND 闪存工厂持续专注于企业领域，全球零售 SSD 出货量同比下降了 19%</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/09/former-product-chief-at-x-launches-trust-infrastructure-startup-called-foil/" target="_blank" rel="noopener" data-cat="keji" data-summary="随着智能体日益融入数字生活，一家新成立的初创公司正致力于帮助企业区分“好机器人”和“坏机器人”。" data-title="Former product chief at X launches trust infrastructure startup called Foil" data-date="12-10 06:26" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-10 06:26</span>
          <span class="news-item-title">X的前产品总监创立了名为Foil的信任基础设施初创公司</span>
          <span class="news-item-title-en">Former product chief at X launches trust infrastructure startup called Foil</span>
          <span class="news-value-point">💡 随着智能体日益融入数字生活，一家新成立的初创公司正致力于帮助企业区分“好机器人”和“坏机器人”</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/policy/asml-warns-of-unintended-consequences-if-us-passes-tighter-export-controls-proposed-rules-threaten-16-percent-of-companys-revenue-from-china" target="_blank" rel="noopener" data-cat="keji" data-summary="《MATCH法案》让ASML担心其在中国部署的设备将失去控制。" data-title="ASML warns of ‘unintended consequences’ if US passes tighter export controls" data-date="12-10 06:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-10 06:00</span>
          <span class="news-item-title">ASML警告称，如果美国通过更严格的出口管制，将产生“意想不到的后果”</span>
          <span class="news-item-title-en">ASML warns of ‘unintended consequences’ if US passes tighter export controls</span>
          <span class="news-value-point">💡 《MATCH法案》让ASML担心其在中国部署的设备将失去控制</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/09/nvidia-has-reduced-jensen-huangs-salary-to-1/" target="_blank" rel="noopener" data-cat="keji" data-summary="该公司在周三收盘后提交的8-K通知中宣布，首席执行官黄仁勋的薪酬将降至1美元，直至本财年末。" data-title="Nvidia has reduced CEO Jensen Huang’s salary to $1" data-date="12-10 05:48" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-10 05:48</span>
          <span class="news-item-title">英伟达将首席执行官黄仁勋的薪水降至 1 美元</span>
          <span class="news-item-title-en">Nvidia has reduced CEO Jensen Huang’s salary to $1</span>
          <span class="news-value-point">💡 该公司在周三收盘后提交的8-K通知中宣布，首席执行官黄仁勋的薪酬将降至1美元，直至本财年末</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/policy/nvidia-admits-company-didnt-follow-policy-reporting-relationships-as-ajay-puri-marriage-to-supermicro-executive-scrutinized-company-has-delayed-its-quarterly-filing-over-material-weaknesses-in-its-internal-control-over-financial-reporting" target="_blank" rel="noopener" data-cat="keji" data-summary="英伟达还因“财务报告内部控制存在重大缺陷”而推迟提交12月份的季度财务报告。" data-title="Nvidia admits company didn’t follow policy reporting relationships as Ajay Puri marriage to Supermicro executive scrutinized" data-date="12-10 05:30" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-10 05:30</span>
          <span class="news-item-title">Nvidia承认公司未遵守政策规定的汇报关系，原因是Ajay Puri与Supermicro高管的婚姻受到严格审查</span>
          <span class="news-item-title-en">Nvidia admits company didn’t follow policy reporting relationships as Ajay Puri marriage to Supermicro executive scrutinized</span>
          <span class="news-value-point">💡 英伟达还因“财务报告内部控制存在重大缺陷”而推迟提交12月份的季度财务报告</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/039/576.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 10 日消息，博通今日发布 2026 财年（2025年11月3日～2026年11月1日）全年及第四财季（2026年8月3日～2026年11月1日）报告： 2026 财年全年 营业总收入：1065.31 亿美元（IT之家注：现汇率约合 7121.53 亿元人民币），同比增长 67% 毛利润：730.13 亿美元（现汇率约合 4880.87 亿元人民币），同比增长 68.64% 毛利率：68.54% 归母净利润：454.66 亿美元（现汇率约合 3039.37 亿元人民币），同比增长 97% 经营现金流：472.39 亿美元（现汇率约合 3157.9 亿元人民币），同比增长 72% 自由现金流：452.81 亿美元（现汇率约合 3027.01 亿元人民币），同比增长 68%" data-title="博通 2026 财年全年归母净利润 454.66 亿美元，同比增长 97%" data-date="12-10 05:21" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-10 05:21</span>
          <span class="news-item-title">博通 2026 财年全年归母净利润 454.66 亿美元，同比增长 97%</span>
          <span class="news-value-point">💡 IT之家 12 月 10 日消息，博通今日发布 2026 财年（2025年11月3日～2026年11月1日）全年及第四财季（2026年8月3日～…</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">14 条</span>
    </div>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13622142/arsenal-2-4-real-madrid-jose-mourinho-says-his-team-exploited-arsenals-dna-as-jude-bellingham-praises-manager-masterclass" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在皇家马德里队于欧冠比赛中以4-2大胜阿森纳队后，何塞·穆里尼奥透露，他的皇马球队“利用了阿森纳队的DNA”。" data-title="Mourinho says &#39;we exploited Arsenal&#39;s DNA&#39; as Jude praises Jose masterclass" data-date="12-10 07:02" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-10 07:02</span>
          <span class="news-item-title">穆里尼奥表示“我们利用了阿森纳的DNA”，朱德称赞何塞的精彩表现</span>
          <span class="news-item-title-en">Mourinho says 'we exploited Arsenal's DNA' as Jude praises Jose masterclass</span>
          <span class="news-value-point">💡 在皇家马德里队于欧冠比赛中以4-2大胜阿森纳队后，何塞·穆里尼奥透露，他的皇马球队“利用了阿森纳队的DNA”</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13622142/arsenal-2-4-real-madrid-jose-mourinho-says-his-team-exploited-arsenals-dna-as-jude-bellingham-praises-manager-masterclass" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在皇家马德里队于欧冠比赛中以4-2大胜阿森纳队后，何塞·穆里尼奥透露，他的皇马球队“利用了阿森纳队的DNA”。" data-title="Mourinho says &#39;we exploited Arsenal&#39;s DNA&#39; as Jude praises Jose masterclass" data-date="12-10 07:02" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-10 07:02</span>
          <span class="news-item-title">穆里尼奥表示“我们利用了阿森纳的DNA”，朱德称赞何塞的精彩表现</span>
          <span class="news-item-title-en">Mourinho says 'we exploited Arsenal's DNA' as Jude praises Jose masterclass</span>
          <span class="news-value-point">💡 在皇家马德里队于欧冠比赛中以4-2大胜阿森纳队后，何塞·穆里尼奥透露，他的皇马球队“利用了阿森纳队的DNA”</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/arsenal-vs-real-madrid/report/577696" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="阿森纳在酋酋长球场被皇家马德里以4-2的比分击败，后者在何塞·穆里尼奥的带领下在上半场表现出色，让阿森纳清醒地认识到了欧冠的现实。" data-title="Arsenal handed Champions League lesson by rampant Real Madrid" data-date="12-10 06:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-10 06:00</span>
          <span class="news-item-title">阿森纳在欧冠赛场上被势不可挡的皇家马德里狠狠教训了一番</span>
          <span class="news-item-title-en">Arsenal handed Champions League lesson by rampant Real Madrid</span>
          <span class="news-value-point">💡 阿森纳在酋酋长球场被皇家马德里以4-2的比分击败，后者在何塞·穆里尼奥的带领下在上半场表现出色，让阿森纳清醒地认识到了欧冠的现实</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/liverpool-vs-fc-porto/report/577700" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="利物浦在安菲尔德球场以 1-2 输给了波尔图，尽管他们在比赛还剩 10 分钟多一点时领先，但还是在最后时刻崩盘。" data-title="Liverpool stunned at Anfield as Porto complete late comeback win" data-date="12-10 06:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-10 06:00</span>
          <span class="news-item-title">波尔图在安菲尔德上演绝地反击，利物浦大跌眼镜</span>
          <span class="news-item-title-en">Liverpool stunned at Anfield as Porto complete late comeback win</span>
          <span class="news-value-point">💡 利物浦在安菲尔德球场以 1-2 输给了波尔图，尽管他们在比赛还剩 10 分钟多一点时领先，但还是在最后时刻崩盘</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/arsenal-vs-real-madrid/live/577696" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Arsenal suffer 4-2 defeat to Real Madrid after first-half collapse LIVE!" data-title="Arsenal suffer 4-2 defeat to Real Madrid after first-half collapse LIVE!" data-date="12-10 02:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-10 02:00</span>
          <span class="news-item-title">阿森纳在上半场崩盘后以 4-2 负于皇家马德里，直播！</span>
          <span class="news-item-title-en">Arsenal suffer 4-2 defeat to Real Madrid after first-half collapse LIVE!</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13622008/norwich-head-coach-philippe-clement-diagnosed-with-pancreatic-cancer" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="诺维奇城队主教练菲利普·克莱门特被诊断出患有胰腺癌。" data-title="Norwich head coach Clement diagnosed with pancreatic cancer" data-date="12-10 01:10" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-10 01:10</span>
          <span class="news-item-title">诺维奇主教练克莱门特被诊断出患有胰腺癌</span>
          <span class="news-item-title-en">Norwich head coach Clement diagnosed with pancreatic cancer</span>
          <span class="news-value-point">💡 诺维奇城队主教练菲利普·克莱门特被诊断出患有胰腺癌</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13593363/man-city-charges-latest-live-updates-appeal-news-and-reaction-after-guilty-verdict-from-independent-commission" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Burnham under pressure to release details of meetings with senior Man City executives" data-title="Burnham under pressure to release details of meetings with senior Man City executives" data-date="12-10 00:43" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-10 00:43</span>
          <span class="news-item-title">伯纳姆面临压力，要求其披露与曼城高管会晤的详情</span>
          <span class="news-item-title-en">Burnham under pressure to release details of meetings with senior Man City executives</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/news/articles/c5rmgpnkwr4xo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="这桩丑闻对阿布扎比在英国的声誉没有带来任何好处，但这种影响是否会更广泛地存在，还有待商榷。" data-title="Why Man City scandal has been met by wall of silence in Abu Dhabi" data-date="12-09 22:44" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-09 22:44</span>
          <span class="news-item-title">为何阿布扎比对曼城的丑闻保持沉默</span>
          <span class="news-item-title-en">Why Man City scandal has been met by wall of silence in Abu Dhabi</span>
          <span class="news-value-point">💡 这桩丑闻对阿布扎比在英国的声誉没有带来任何好处，但这种影响是否会更广泛地存在，还有待商榷</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cm9d73e63ydxo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在关于114项财务违规指控的完整报告发布后，曼城球迷如何看待他们的俱乐部。" data-title="Concern or defiance? Man City fans&#39; verdict on the club they love" data-date="12-09 21:36" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-09 21:36</span>
          <span class="news-item-title">是担忧还是蔑视？曼城球迷对他们心爱俱乐部的评判</span>
          <span class="news-item-title-en">Concern or defiance? Man City fans' verdict on the club they love</span>
          <span class="news-value-point">💡 在关于114项财务违规指控的完整报告发布后，曼城球迷如何看待他们的俱乐部</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13279280/brentford-transfers-latest-news-rumours-and-gossip-live-updates-goals-and-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Brentford latest: Bees wrongly denied pen and Yoro red vs Man Utd, says panel" data-title="Brentford latest: Bees wrongly denied pen and Yoro red vs Man Utd, says panel" data-date="12-09 19:57" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-09 19:57</span>
          <span class="news-item-title">布伦特福德最新消息：裁判小组表示，对阵曼联时，裁判错误地未判给“蜜蜂”点球，且未对约罗出示红牌</span>
          <span class="news-item-title-en">Brentford latest: Bees wrongly denied pen and Yoro red vs Man Utd, says panel</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13621840/man-city-should-have-been-awarded-penalty-vs-arsenal-after-viktor-gyokeres-handball-rules-key-match-incidents-panel" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="一个小组一致裁定，曼城本应在补时阶段因维克托·吉奥克雷斯的手球而被判对阿森纳的点球。" data-title="Panel unanimously rules Man City wrongly denied penalty after Gyokeres handball" data-date="12-09 18:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-09 18:30</span>
          <span class="news-item-title">专家组一致裁定，在吉奥克雷斯手球犯规后，曼城被错误地判罚点球。</span>
          <span class="news-item-title-en">Panel unanimously rules Man City wrongly denied penalty after Gyokeres handball</span>
          <span class="news-value-point">💡 一个小组一致裁定，曼城本应在补时阶段因维克托·吉奥克雷斯的手球而被判对阿森纳的点球</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cwx2e13n83z7o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="KMI 小组裁定，阿森纳在主场对阵曼城时扳平比分的进球本应因对詹卢伊吉·多纳鲁马的犯规而被判无效。" data-title="Arsenal equaliser v Man City among VAR errors" data-date="12-09 18:22" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-09 18:22</span>
          <span class="news-item-title">VAR 判罚失误包括阿森纳对曼城的扳平进球</span>
          <span class="news-item-title-en">Arsenal equaliser v Man City among VAR errors</span>
          <span class="news-value-point">💡 KMI 小组裁定，阿森纳在主场对阵曼城时扳平比分的进球本应因对詹卢伊吉·多纳鲁马的犯规而被判无效</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13621820/man-city-attacking-stats-have-dropped-off-and-cost-them-in-recent-premier-league-and-champions-league-run" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼城可能是英超联赛的并列最佳得分球队，但缺乏尖端实力已成为一个问题，在所有赛事中，他们最近11场比赛仅赢得了2场。" data-title="Man City&#39;s attacking drop" data-date="12-09 17:33" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-09 17:33</span>
          <span class="news-item-title">曼城的进攻下滑</span>
          <span class="news-item-title-en">Man City's attacking drop</span>
          <span class="news-value-point">💡 曼城可能是英超联赛的并列最佳得分球队，但缺乏尖端实力已成为一个问题，在所有赛事中，他们最近11场比赛仅赢得了2场</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c8wy521e9p62o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="哪些球队的实际表现出色，哪些球队面临降级风险？BBC体育分析了英超联赛的xG数据，以找出答案。" data-title="What xG tells us about how well Premier League teams are playing" data-date="12-09 16:24" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-09 16:24</span>
          <span class="news-item-title">xG能告诉我们英超球队的比赛表现如何</span>
          <span class="news-item-title-en">What xG tells us about how well Premier League teams are playing</span>
          <span class="news-value-point">💡 哪些球队的实际表现出色，哪些球队面临降级风险</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-10/10746030.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="学做AI短剧包就业月入可观？" data-title="学做AI短剧包就业月入可观？" data-date="12-10 11:12" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-10 11:12</span>
          <span class="news-item-title">学做AI短剧包就业月入可观？</span>
          <span class="news-value-point">💡 学做AI短剧包就业月入可观</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-10/10746026.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="香港警方查获今年最大宗大麻种植场案，1男1女被捕：种植近2000棵大麻，每年可生长价值5700万港元大麻成品" data-title="香港警方查获今年最大宗大麻种植场案，1男1女被捕" data-date="12-10 11:08" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-10 11:08</span>
          <span class="news-item-title">香港警方查获今年最大宗大麻种植场案，1男1女被捕</span>
          <span class="news-value-point">💡 香港警方查获今年最大宗大麻种植场案，1男1女被捕：种植近2000棵大麻，每年可生长价值5700万港元大麻成品</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/039/666.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 10 日消息，豆包工作今日宣布，面向全国教师赠送 6 个月教师专属会员套餐，每人总价值 1000 元，完成身份认证即可领取。据官方介绍，教师专属会员套餐包含两项权益：每月 68 元标准套餐等额额度，用于支撑备课、教案、出题等日常教学任务；每月价值超百元的创作额度包，包含 Seedance 视频创作与 Seedream 图片创作权益，可用于教学视频制作、课件配图素材生成等场景。领取方式分为两种：个人认证可在豆包内发送口令“教师认证”，或扫描官方公众号公布的二维码，按页面指引完成认证；团体认证则通过扫描对应二维码、按页面指引完成。同时，豆包工作教师工作台迎来升级，官方称其提供海量教学素材库，支持交互式课件、作业和作文批改、个性化出题等特色功能，并接入学科网、菁优网等教学资源。" data-title="豆包工作宣布面向全国教师赠送 6 个月会员，每人价值 1000 元" data-date="12-10 10:55" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-10 10:55</span>
          <span class="news-item-title">豆包工作宣布面向全国教师赠送 6 个月会员，每人价值 1000 元</span>
          <span class="news-value-point">💡 IT之家 12 月 10 日消息，豆包工作今日宣布，面向全国教师赠送 6 个月教师专属会员套餐，每人总价值 1000 元，完成身份认证即可领取</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-10/10746022.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="羽绒服是否保暖 不在于是鹅绒还是鸭绒" data-title="羽绒服是否保暖 不在于是鹅绒还是鸭绒" data-date="12-10 10:53" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-10 10:53</span>
          <span class="news-item-title">羽绒服是否保暖 不在于是鹅绒还是鸭绒</span>
          <span class="news-value-point">💡 羽绒服是否保暖 不在于是鹅绒还是鸭绒</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/039/664.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 10 日消息，12 月 9 日晚，拥有 62.8 万粉丝的微博博主 @文龙笔记 今日发布道歉信，就此前多次发布针对小米公司的虚假及侮辱性言论公开致歉。据道歉信内容，该账号注册人及使用者黄能文称，其曾多次通过该账号发布针对小米公司的虚假和侮辱性言论，严重侵害小米公司名誉权，对企业形象造成重大负面影响。他表示，上述行为违反《中华人民共和国民法典》，“性质恶劣”，对此深感愧疚与悔恨，向小米公司致以最诚挚的歉意。关于赔偿，道歉信提到，针对法院生效判决确定的经济损失赔偿，经协商，小米公司同意其以分期付款方式履行赔偿义务。信中未披露具体赔偿金额。黄能文同时承诺，今后将严格要求自己，谨言慎行，求真务实，不再发布任何针对小米公司的诋毁、造谣及侮辱性言论。IT之家此前报道，2026 年 5" data-title="博主“文龙笔记”多次发布虚假和侮辱性言论，小米同意其分期赔偿" data-date="12-10 10:48" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-10 10:48</span>
          <span class="news-item-title">博主“文龙笔记”多次发布虚假和侮辱性言论，小米同意其分期赔偿</span>
          <span class="news-value-point">💡 IT之家 12 月 10 日消息，12 月 9 日晚，拥有 62.8 万粉丝的微博博主 @文龙笔记 今日发布道歉信，就此前多次发布针对小米公司的…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-10/10745944.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="近日，我国申报的“中餐——中国人关于食物烹饪及享用的知识和实践”经评审通过，正式列入人类非物质文化遗产代表作名录。申报文本覆盖我国34个省级行政单位，整合了食材选择、加工、组配、烹调与享用的相关知识和实践。" data-title="中餐申遗成功 民调显示青年愈发重视“吃”的智慧" data-date="12-10 10:39" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-10 10:39</span>
          <span class="news-item-title">中餐申遗成功 民调显示青年愈发重视“吃”的智慧</span>
          <span class="news-value-point">💡 近日，我国申报的“中餐——中国人关于食物烹饪及享用的知识和实践”经评审通过，正式列入人类非物质文化遗产代表作名录</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/039/660.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 10 日消息，极氪今日宣布，焕新极氪 009 光辉正式开启预售，极氪 009 光辉与极氪 009 光辉典藏版预售价 89.9 万元起，两款车型将于 12 月 17 日上市发布。据官方公布信息，2026 年 12 月 10 日至焕新极氪 009 光辉正式上市开启定购前，支付意向金的用户可享限时预售权益，尾款减免 20000 元。同期推出的极氪 009 光辉敦煌限定版限定 99 席。官方介绍称，新车采用“大气宏正”设计理念，取意于恢宏殿宇，采用端正比例与宽大体量。配色方面，官方海报中极氪 009 光辉以黑色车身亮相，敦煌限定版采用紫银珍萃双色，灵感取自敦煌石窟宝相花岩彩。外观细节上，该车配备 20 英寸悬浮锻造轮毂，轮毂经手工打磨 20 小时，车行轮转时徽标始终伫立向上；另配" data-title="预售 89.9 万元起，焕新极氪 009 光辉 12 月 17 日上市发布" data-date="12-10 10:36" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-10 10:36</span>
          <span class="news-item-title">预售 89.9 万元起，焕新极氪 009 光辉 12 月 17 日上市发布</span>
          <span class="news-value-point">💡 IT之家 12 月 10 日消息，极氪今日宣布，焕新极氪 009 光辉正式开启预售，极氪 009 光辉与极氪 009 光辉典藏版预售价 89.9…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-10/10745974.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网12月10日电 12月9日晚，河南滑县教育局在其官方微信公众号发布情况通报称，近日，网络平台出现滑县第四高级中学教师进修学校校区学生食堂就餐被批评的相关报道，引发社会广泛关注。县教育局迅速成立调查组，进驻学校开展全面核查。现将有关情况通报如下：" data-title="“学生盛两碗饭被定性为重大违纪”？河南滑县教育局通报" data-date="12-10 10:21" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-10 10:21</span>
          <span class="news-item-title">“学生盛两碗饭被定性为重大违纪”？河南滑县教育局通报</span>
          <span class="news-value-point">💡 中新网12月10日电 12月9日晚，河南滑县教育局在其官方微信公众号发布情况通报称，近日，网络平台出现滑县第四高级中学教师进修学校校区学生食堂就…</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cw808928xgxjo/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zonghe" data-summary="BBC调查发现，中国的大学毕业生因招聘骗局损失上亿元。" data-title="花23万元能买一份国企工作？BBC调查中国“铁饭碗”背后的招聘陷阱" data-date="12-10 09:50" data-source="BBC">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-10 09:50</span>
          <span class="news-item-title">花23万元能买一份国企工作？BBC调查中国“铁饭碗”背后的招聘陷阱</span>
          <span class="news-value-point">💡 BBC调查发现，中国的大学毕业生因招聘骗局损失上亿元</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-10/10745943.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="大厂在职导师一对一、内部渠道直推、独家辅导资料、面试不过包退款……宣称陪伴一整个求职季，套餐收费从几千元到几万元不等，这样的全流程“求职陪跑”服务让不少求职者心动。然而“秋招”一过，类似的陪跑机构却迎来了密集投诉。" data-title="“求职陪跑”服务动辄收费上万元 相关服务如何规范？" data-date="12-10 09:50" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-10 09:50</span>
          <span class="news-item-title">“求职陪跑”服务动辄收费上万元 相关服务如何规范？</span>
          <span class="news-value-point">💡 大厂在职导师一对一、内部渠道直推、独家辅导资料、面试不过包退款……宣称陪伴一整个求职季，套餐收费从几千元到几万元不等，这样的全流程“求职陪跑”服…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/09/us/politics/trump-women-pregnant.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="负责执行工作场所歧视法的马修·赞迪（Matthew Zandi）拒绝承认因怀孕而解雇工人是非法的，尽管1978年的一项法律对此有明确规定。" data-title="Trump Nominee Won’t Say if Women Can Be Fired for Getting Pregnant" data-date="12-10 09:46" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-10 09:46</span>
          <span class="news-item-title">特朗普的提名人选不愿透露是否可以因怀孕而解雇女性员工</span>
          <span class="news-item-title-en">Trump Nominee Won’t Say if Women Can Be Fired for Getting Pregnant</span>
          <span class="news-value-point">💡 负责执行工作场所歧视法的马修·赞迪（Matthew Zandi）拒绝承认因怀孕而解雇工人是非法的，尽管1978年的一项法律对此有明确规定</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/c8qlqp9wv0yro/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zonghe" data-summary="萨蒂表示，当法庭允许一名30多岁的男子辩称她同意进行性接触时，法律辜负了她。而政府如今表示，相关法律即将改变。" data-title="我才14岁，被控强奸我的男人怎能成功辩称我是自愿的？" data-date="12-10 09:19" data-source="BBC">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-10 09:19</span>
          <span class="news-item-title">我才14岁，被控强奸我的男人怎能成功辩称我是自愿的？</span>
          <span class="news-value-point">💡 萨蒂表示，当法庭允许一名30多岁的男子辩称她同意进行性接触时，法律辜负了她</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/games/1053497/untitled-goose-game-house-house-xbox-store-pulled-boycott" target="_blank" rel="noopener" data-cat="zonghe" data-summary="《Untitled Goose Game》（无名鹅游戏）的开发商House House向The Verge证实，该公司已根据巴勒斯坦人发起的BDS（抵制、撤资、制裁）运动，将该游戏从Xbox商店下架。BDS运动将微软列为“优先”目标，因为" data-title="House House confirms it pulled Untitled Goose Game from Xbox" data-date="12-10 08:45" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-10 08:45</span>
          <span class="news-item-title">House House确认已将《无题大鹅模拟器》从Xbox下架</span>
          <span class="news-item-title-en">House House confirms it pulled Untitled Goose Game from Xbox</span>
          <span class="news-value-point">💡 《Untitled Goose Game》（无名鹅游戏）的开发商House House向The Verge证实，该公司已根据巴勒斯坦人发起的BD…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/09/us/politics/kash-patel-fbi-russia-visit.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="此行的目的仍不清楚，但这是自罗伯特·S·穆勒三世（Robert S. Mueller III）于2013年访问中国以来，联邦调查局局长首次进行此类访问。" data-title="FBI Director Kash Patel Stops in Russia for a Mystery Visit" data-date="12-10 07:21" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-10 07:21</span>
          <span class="news-item-title">联邦调查局局长卡什·帕特尔在俄罗斯进行神秘访问</span>
          <span class="news-item-title-en">FBI Director Kash Patel Stops in Russia for a Mystery Visit</span>
          <span class="news-value-point">💡 此行的目的仍不清楚，但这是自罗伯特·S·穆勒三世（Robert S. Mueller III）于2013年访问中国以来，联邦调查局局长首次进行此…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/09/us/politics/iran-war-memo.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="美国在中东的部队领导人阐述了在没有更明确的后续目标的情况下袭击伊朗的风险。他写道：“否则，我们就有可能陷入一种非常糟糕的境地。”" data-title="Before Iran War, Top Commander Pushed for More Planning in Secret Message" data-date="12-10 07:04" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-10 07:04</span>
          <span class="news-item-title">在伊朗战争爆发前，最高指挥官在秘密信息中敦促进行更多规划</span>
          <span class="news-item-title-en">Before Iran War, Top Commander Pushed for More Planning in Secret Message</span>
          <span class="news-value-point">💡 美国在中东的部队领导人阐述了在没有更明确的后续目标的情况下袭击伊朗的风险</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-10 11:24（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
