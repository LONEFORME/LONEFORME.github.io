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
      <span>2026-12-19 01:46 抓取更新</span>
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
        <span class="channel-count">15</span>
      </button>
      <button class="channel-btn" onclick="filterNewsChannel('zuqiu', this)">
        <span>⚽ 英超与足球风云</span>
        <span class="channel-count">9</span>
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
  <div class="ov-item"><span class="ov-num">8</span><span class="ov-label">独立信源</span></div>
  <div class="ov-item"><span class="ov-num">4</span><span class="ov-label">覆盖频道</span></div>
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">天空体育×13 · 中国新闻网×12</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.nytimes.com/2026/12/18/world/europe/uk-house-of-lords-burnham.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="The British prime minister’s plan to replace the legislative chamber would put an abrupt end to the lifelong peerages enjoyed by the friends and colleagues of his predecessors." data-title="The UK’s House of Lords Survived Centuries. Is This How It Ends?" data-date="12-19 00:34" data-source="纽约时报">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
        <span class="hero-featured-date">🕒 12-19 00:34</span>
      </div>
      <h2 class="hero-featured-title">The UK’s House of Lords Survived Centuries. Is This How It Ends?</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.nytimes.com/live/2026/12/18/nyregion/jacky-liang-funeral" target="_blank" rel="noopener" data-cat="keji" data-summary="Crowds came out to mourn Liang Jiecai, a chef who was fatally beaten in the subway platform last month. “I am so heartbroken that his devotion to New York City was repaid with such cruelty,” said Mayor Zohran Mamdani" data-title="Live Updates: ‘We Are Jacky’ Family and Officials Proclaim at Liang’s Funeral" data-date="12-19 01:44" data-source="纽约时报">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
      </div>
      <p class="hero-sub-title">Live Updates: ‘We Are Jacky’ Family and Officials Proclaim at Liang’s Funeral</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/football/news/12040/13625263/arsenal-women-appoint-nick-cushing-as-head-coach-after-paying-denver-summit-release-fee" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Arsenal Women have appointed Nick Cushing as their new head coach on a deal until 2029." data-title="Arsenal Women appoint Cushing" data-date="12-19 01:00" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">Arsenal Women appoint Cushing</p>
    </a>
    <a class="hero-sub-card" href="https://www.tomshardware.com/tech-industry/superconductors/for-the-first-time-in-7-years-research-teams-unlock-new-superconductivity-record-exotic-material-shows-onset-of-superconductivity-at-temps-exceeding-26-6-degrees-fahrenheit" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Three research groups from China and Germany achieved the onset of superconductivity at around 26.6 deg F, but required a pressure of 2 million ATM." data-title="For the first time in 7 years, research teams unlock new superconductivity record" data-date="12-19 01:45" data-source="Tom's Hardware">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
      </div>
      <p class="hero-sub-title">For the first time in 7 years, research teams unlock new superconductivity record</p>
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
        <a class="news-item" href="https://www.nytimes.com/2026/12/18/world/europe/uk-house-of-lords-burnham.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="The British prime minister’s plan to replace the legislative chamber would put an abrupt end to the lifelong peerages enjoyed by the friends and colleagues of his predecessors." data-title="The UK’s House of Lords Survived Centuries. Is This How It Ends?" data-date="12-19 00:34" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-19 00:34</span>
          <span class="news-item-title">The UK’s House of Lords Survived Centuries. Is This How It Ends?</span>
          <span class="news-value-point">💡 The British prime minister’s plan to replace the legislative chamber wou…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-19/10751441.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社首尔12月19日电 (记者 金旭)韩国外交部当地时间18日强烈抗议日本通过新版“安保三文件”有关独岛(日本称“竹岛”)主权的不当主张，强调日本的防卫与安保政策应坚持和平宪法精神，朝着有助于维护地区和平与稳定的方向推进。" data-title="韩国强烈抗议日本新版安保文件有关独岛主张" data-date="12-19 00:03" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-19 00:03</span>
          <span class="news-item-title">韩国强烈抗议日本新版安保文件有关独岛主张</span>
          <span class="news-value-point">💡 中新社首尔12月19日电 (记者 金旭)韩国外交部当地时间18日强烈抗议日本通过新版“安保三文件”有关独岛(日本称“竹岛”)主权的不当主张，强调…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-18/10751440.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="当地时间12月18日，塞尔维亚看守政府内务部紧急情况管理部门负责人卢卡·乔希奇在紧急情况指挥部会议上通报称，塞尔维亚军工厂爆炸事故遇难人数上升至16人。" data-title="塞尔维亚军工厂爆炸事故遇难人数上升至16人" data-date="12-18 23:50" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-18 23:50</span>
          <span class="news-item-title">塞尔维亚军工厂爆炸事故遇难人数上升至16人</span>
          <span class="news-value-point">💡 当地时间12月18日，塞尔维亚看守政府内务部紧急情况管理部门负责人卢卡·乔希奇在紧急情况指挥部会议上通报称，塞尔维亚军工厂爆炸事故遇难人数上升至…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-18/10751439.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月18日电 针对日本政府通过新版“安保三文件”，中国外交部发言人18日答记者问时表示，中方对此强烈不满、坚决反对，已向日方提出严正交涉。" data-title="中方回应日本通过新版“安保三文件”：坚决反对，已提出严正交涉" data-date="12-18 23:45" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-18 23:45</span>
          <span class="news-item-title">中方回应日本通过新版“安保三文件”：坚决反对，已提出严正交涉</span>
          <span class="news-value-point">💡 中新社北京12月18日电 针对日本政府通过新版“安保三文件”，中国外交部发言人18日答记者问时表示，中方对此强烈不满、坚决反对，已向日方提出严正…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-18/10751438.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社阿斯塔纳12月18日电 (记者 单璐)哈萨克斯坦外交部18日发布消息称，联合国大会于当地时间17日通过了关于该国塞米巴拉金斯克地区恢复与发展问题的决议。这是自1997年联大在哈方倡议下通过首项相关决议以来，第12次就该地区通过决议。" data-title="哈萨克斯坦应对原核试验场遗留问题获联大决议支持" data-date="12-18 23:33" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-18 23:33</span>
          <span class="news-item-title">哈萨克斯坦应对原核试验场遗留问题获联大决议支持</span>
          <span class="news-value-point">💡 中新社阿斯塔纳12月18日电 (记者 单璐)哈萨克斯坦外交部18日发布消息称，联合国大会于当地时间17日通过了关于该国塞米巴拉金斯克地区恢复与发…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-18/10751435.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="12月18日，国家防灾减灾救灾委员会办公室、应急管理部针对新一轮雨雪冰冻天气影响，在前期调拨1.5万件中央救灾物资基础上，会同国家粮食和物资储备局向安徽、湖北、湖南增加调拨防寒服、棉被等5万件中央救灾物资，支持当地妥善做好低温雨雪冰冻灾害处置工作，确保灾区群众安全温暖过冬。" data-title="多部门增加调拨5万件中央救灾物资 支持皖鄂湘低温雨雪冰冻救灾救助工作" data-date="12-18 22:43" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-18 22:43</span>
          <span class="news-item-title">多部门增加调拨5万件中央救灾物资 支持皖鄂湘低温雨雪冰冻救灾救助工作</span>
          <span class="news-value-point">💡 12月18日，国家防灾减灾救灾委员会办公室、应急管理部针对新一轮雨雪冰冻天气影响，在前期调拨1.5万件中央救灾物资基础上，会同国家粮食和物资储备…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-18/10751429.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="“振聋发聩”成了台湾网民2026年度“最不会念的词”？" data-title="小学生写个“估计”都被画红线？台湾这场“用语纠察”，查的根本不是语言" data-date="12-18 22:20" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-18 22:20</span>
          <span class="news-item-title">小学生写个“估计”都被画红线？台湾这场“用语纠察”，查的根本不是语言</span>
          <span class="news-value-point">💡 “振聋发聩”成了台湾网民2026年度“最不会念的词”</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-18/10751416.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月18日电 12月18日，中共中央政治局委员、外交部长王毅在北京同塔吉克斯坦外长穆赫里丁举行会谈。" data-title="王毅同塔吉克斯坦外长穆赫里丁会谈" data-date="12-18 22:10" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-18 22:10</span>
          <span class="news-item-title">王毅同塔吉克斯坦外长穆赫里丁会谈</span>
          <span class="news-value-point">💡 中新社北京12月18日电 12月18日，中共中央政治局委员、外交部长王毅在北京同塔吉克斯坦外长穆赫里丁举行会谈</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-18/10751407.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社吉隆坡12月18日电 (记者 刘育英)尽管遭到部分商家反对，马来西亚用户规模最大的电子钱包运营商——一触即通数码有限公司(TNG Digital)18日重申，将于2027年1月1日起征收0.5%的商家交易手续费，不会推迟实施或调低费率。" data-title="马来西亚最大电子钱包将向商家收取手续费" data-date="12-18 22:02" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-18 22:02</span>
          <span class="news-item-title">马来西亚最大电子钱包将向商家收取手续费</span>
          <span class="news-value-point">💡 中新社吉隆坡12月18日电 (记者 刘育英)尽管遭到部分商家反对，马来西亚用户规模最大的电子钱包运营商——一触即通数码有限公司(TNG Digi…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-18/10751334.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网圭亚那莱瑟姆12月18日电(洪顾麒 周树林 徐斌)连日来，第22批中国援圭亚那医疗队赴圭亚那西南部莱瑟姆(Lethem)地区，开展“百队千村行”系列义诊活动。医疗队先后在莱瑟姆地区医院及周边村落开展医疗服务，为当地居民提供疾病诊疗、健康咨询和药品发放等服务。" data-title="第22批中国援圭亚那医疗队赴莱瑟姆开展义诊活动" data-date="12-18 22:02" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-18 22:02</span>
          <span class="news-item-title">第22批中国援圭亚那医疗队赴莱瑟姆开展义诊活动</span>
          <span class="news-value-point">💡 中新网圭亚那莱瑟姆12月18日电(洪顾麒 周树林 徐斌)连日来，第22批中国援圭亚那医疗队赴圭亚那西南部莱瑟姆(Lethem)地区，开展“百队千…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-18/10751406.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京12月18日电 (记者 徐雪莹 刘超)中国宋庆龄基金会第九届理事大会17日在北京召开。多位理事受访时表示，将秉承宋庆龄先生“永远和党在一起”的坚定信念，持续深化两岸暨港澳交流、青少年培育等事业，助力各地更好融入国家发展大局。" data-title="宋基会第九届理事：传承先辈精神 搭建民心之桥" data-date="12-18 21:54" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-18 21:54</span>
          <span class="news-item-title">宋基会第九届理事：传承先辈精神 搭建民心之桥</span>
          <span class="news-value-point">💡 中新网北京12月18日电 (记者 徐雪莹 刘超)中国宋庆龄基金会第九届理事大会17日在北京召开</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-18/10751411.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网宁波12月18日电(蓝伊旎 陈芊)12月18日，4台中国自主研制的最大直径海底隧道盾构机下线，将投入世界最长海底公路盾构隧道——浙江甬舟高速复线二期金塘海底隧道的掘进施工。" data-title="硬核装备就位 国产超大直径盾构机将助力攻克海底工程难题" data-date="12-18 21:54" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-18 21:54</span>
          <span class="news-item-title">硬核装备就位 国产超大直径盾构机将助力攻克海底工程难题</span>
          <span class="news-value-point">💡 中新网宁波12月18日电(蓝伊旎 陈芊)12月18日，4台中国自主研制的最大直径海底隧道盾构机下线，将投入世界最长海底公路盾构隧道——浙江甬舟高…</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cm1wrrx3138go/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="shizheng" data-summary="美国人口普查局最新数据显示，白宫打压移民的12个月期间，美人口成长率创有纪录以来最低，出境人数首度超越入境。" data-title="美国人口成长率创有纪录以来最低 迁出移民首次超过迁入" data-date="12-18 21:06" data-source="BBC">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-18 21:06</span>
          <span class="news-item-title">美国人口成长率创有纪录以来最低 迁出移民首次超过迁入</span>
          <span class="news-value-point">💡 美国人口普查局最新数据显示，白宫打压移民的12个月期间，美人口成长率创有纪录以来最低，出境人数首度超越入境</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/ck9q8832wzpro/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="shizheng" data-summary="美国国会罕见跨党派反击，近乎一致推翻特朗普（川普）否决，强制公开更多爱泼斯坦档案。商务部长卢特尼克也遭两党严加质询，凸显总统权威受不小挑战。" data-title="美国两党罕见联手推翻爱泼斯坦案否决 对特朗普意味着什么？" data-date="12-18 16:45" data-source="BBC">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-18 16:45</span>
          <span class="news-item-title">美国两党罕见联手推翻爱泼斯坦案否决 对特朗普意味着什么？</span>
          <span class="news-value-point">💡 美国国会罕见跨党派反击，近乎一致推翻特朗普（川普）否决，强制公开更多爱泼斯坦档案</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cm2kllw0702eo/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="shizheng" data-summary="美国国会通过法案，禁止中国汽车进口与销售至2042年，以保护本土车厂。法案送交给特朗普决定是否签署生效。" data-title="美国国会通过法案禁售中国汽车至2042年" data-date="12-18 15:24" data-source="BBC">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-18 15:24</span>
          <span class="news-item-title">美国国会通过法案禁售中国汽车至2042年</span>
          <span class="news-value-point">💡 美国国会通过法案，禁止中国汽车进口与销售至2042年，以保护本土车厂</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.nytimes.com/live/2026/12/18/nyregion/jacky-liang-funeral" target="_blank" rel="noopener" data-cat="keji" data-summary="Crowds came out to mourn Liang Jiecai, a chef who was fatally beaten in the subway platform last month. “I am so heartbroken that his devotion to New York City was repaid with such cruelty,” said Mayor Zohran Mamdani" data-title="Live Updates: ‘We Are Jacky’ Family and Officials Proclaim at Liang’s Funeral" data-date="12-19 01:44" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-19 01:44</span>
          <span class="news-item-title">Live Updates: ‘We Are Jacky’ Family and Officials Proclaim at Liang’s Funeral</span>
          <span class="news-value-point">💡 Crowds came out to mourn Liang Jiecai, a chef who was fatally beaten in …</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/18/technology/nvidia-board-congress-letter-jensen-huang.html" target="_blank" rel="noopener" data-cat="keji" data-summary="In a letter to Senator Cory Booker, the company explained why the embattled executive quickly returned, while detailing some interactions with Trump administration officials." data-title="Nvidia’s Board Tells Congress It Had to Bring Jensen Huang Back" data-date="12-19 01:43" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-19 01:43</span>
          <span class="news-item-title">Nvidia’s Board Tells Congress It Had to Bring Jensen Huang Back</span>
          <span class="news-value-point">💡 In a letter to Senator Cory Booker, the company explained why the embatt…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/044/345.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 19 日消息，谷歌推出 Gemini Helium 模型，主打高并发工作流、并行子智能体、日常复杂任务提供顶级智能水平，同时兼顾速度与效率。该模型定价与上下文配置如下：输入：每百万 Tokens 1.5 美元（IT之家注：现汇率约合 10.1 元人民币）输出：每百万 Tokens 7.5 美元（现汇率约合 50.3 元人民币）Gemini Helium 拥有 100 万 Tokens 的上下文窗口。与上一代 Gemini Hydrogen 相比，Helium 性能更强、延迟更低、成本更优：在默认思考档位下，Helium 达到了 Hydrogen 的最高智能评分，同时输出 Tokens 消耗减少 40% 以上。谷歌内部实时编程测试显示，中等思考档位下，Helium 预计成本" data-title="谷歌发布 Gemini Helium 模型：比 Hydrogen 更快更省，xhigh 编程速度最快达 2 倍" data-date="12-19 00:46" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-19 00:46</span>
          <span class="news-item-title">谷歌发布 Gemini Helium 模型：比 Hydrogen 更快更省，xhigh 编程速度最快达 2 倍</span>
          <span class="news-value-point">💡 IT之家 12 月 19 日消息，谷歌推出 Gemini Helium 模型，主打高并发工作流、并行子智能体、日常复杂任务提供顶级智能水平，同时…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/cpus/amds-22-core-medusa-point-apu-surfaces-with-radeon-960m-graphics-zen-6-engineering-sample-beats-last-gen-ryzen-ai-400-by-30-percent-in-published-multi-core-geekbench-result" target="_blank" rel="noopener" data-cat="keji" data-summary="AMD&#39;s next-generation mobile processor could combine a 10-core Zen 6 APU with a 12-core chiplet, while retaining RDNA 3.5 integrated graphics." data-title="AMD’s 22-core ‘Medusa Point’ APU surfaces with Radeon 960M graphics" data-date="12-19 00:45" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-19 00:45</span>
          <span class="news-item-title">AMD’s 22-core ‘Medusa Point’ APU surfaces with Radeon 960M graphics</span>
          <span class="news-value-point">💡 AMD's next-generation mobile processor could combine a 10-core Zen 6 APU…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/gpus/nvidias-rtx-3070-ti-is-officially-back-from-the-dead-in-a-limited-run-and-it-costs-more-than-the-rtx-5060" target="_blank" rel="noopener" data-cat="keji" data-summary="Gainward started selling a &quot;new&quot; RTX 3070 Ti in China, confirming previous rumors." data-title="Nvidia&#39;s RTX 3070 Ti is officially back from the dead in a limited run" data-date="12-19 00:20" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-19 00:20</span>
          <span class="news-item-title">Nvidia's RTX 3070 Ti is officially back from the dead in a limited run</span>
          <span class="news-value-point">💡 Gainward started selling a "new" RTX 3070 Ti in China, confirming previo…</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/18/openai-adds-live-video-chat-to-chatgpt/" target="_blank" rel="noopener" data-cat="keji" data-summary="This means users can show ChatGPT what&#39;s around them through their phone camera to get answers based on what they&#39;re seeing." data-title="OpenAI adds live video chat to ChatGPT" data-date="12-19 00:00" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-19 00:00</span>
          <span class="news-item-title">OpenAI adds live video chat to ChatGPT</span>
          <span class="news-value-point">💡 This means users can show ChatGPT what's around them through their phone…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/data-centers/texas-researchers-show-closed-loop-ai-data-center-cooling-reduces-water-consumption-to-nearly-zero-with-digital-3d-model-off-site-usage-still-offsets-much-of-the-benefit-of-the-cooling-system" target="_blank" rel="noopener" data-cat="keji" data-summary="Closed-loop chip cooling could reduce on-site data center water consumption to near-zero, but it doesn&#39;t address off-site water usage, which constitutes the bulk of critics&#39; concerns. Power plants and the public grid can&#39;t be ignored when discussing how a data center impacts the environment and community." data-title="Texas researchers show closed-loop AI data center cooling reduces water consumption to nearly zero with digital 3D model" data-date="12-19 00:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-19 00:00</span>
          <span class="news-item-title">Texas researchers show closed-loop AI data center cooling reduces water consumption to nearly zero with digital 3D model</span>
          <span class="news-value-point">💡 Closed-loop chip cooling could reduce on-site data center water consumpt…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/18/us/politics/nvidia-congress-power.html" target="_blank" rel="noopener" data-cat="keji" data-summary="After two years of ceding power to President Trump, Republicans in the waning days of their power appear newly interested in aggressive oversight." data-title="Nvidia Scandal Jolts a Dormant Congress Into a Muscular Stance" data-date="12-18 23:46" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-18 23:46</span>
          <span class="news-item-title">Nvidia Scandal Jolts a Dormant Congress Into a Muscular Stance</span>
          <span class="news-value-point">💡 After two years of ceding power to President Trump, Republicans in the w…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/044/341.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 18 日消息，哔哩哔哩今日介绍了此前已发布的多语言情感语音模型 IndexTTS 2.5，该模型的训练基于华为升腾 NPU 实现。该模型在 IndexTTS 2 的基础上，通过语义 codec 压缩、S2M 骨干升级、多语言建模和 GRPO 后训练，进一步兼顾多语言覆盖、情感表达与生成效率。 围绕这一模型，B站设计了面向升腾 Atlas 800T A2 的原生训练技术方案，其自回归基座模型的训练链路覆盖前期数据预处理与后续大规模训练，各环节均基于升腾 AI 基础软硬件平台完成。在性能优化方面，据介绍，团队按 M1 至 M5 的顺序逐项开展优化治理，最终 step 时间从 4.5316 s 降至 2.7531 s，吞吐从 56.49 提升至 92.99 samples/s，" data-title="B站基于华为升腾 NPU，完成 IndexTTS 2.5 语音模型原生训练" data-date="12-18 23:16" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-18 23:16</span>
          <span class="news-item-title">B站基于华为升腾 NPU，完成 IndexTTS 2.5 语音模型原生训练</span>
          <span class="news-value-point">💡 IT之家 12 月 18 日消息，哔哩哔哩今日介绍了此前已发布的多语言情感语音模型 IndexTTS 2.5，该模型的训练基于华为升腾 NPU …</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/desktops/mini-pcs/strix-halo-and-gorgon-halo-are-still-scoring-new-design-wins-but-extra-ram-cant-fix-amds-compute-gap-nvidias-gb10-and-apple-silicon-squeeze-amds-uma-socs-on-performance-despite-early-start" target="_blank" rel="noopener" data-cat="keji" data-summary="Strix Halo’s widespread availability hasn’t translated to dominance among local AI trailblazers. The ongoing problem for AMD’s local AI ambitions isn&#39;t the adoption of its hardware. The problem runs deeper: the fundamental platform performance of Strix and Gorgon Halo just isn&#39;t up to snuff with rivals." data-title="Strix Halo and Gorgon Halo are still scoring new design wins, but extra RAM can’t fix AMD’s compute gap" data-date="12-18 23:15" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-18 23:15</span>
          <span class="news-item-title">Strix Halo and Gorgon Halo are still scoring new design wins, but extra RAM can’t fix AMD’s compute gap</span>
          <span class="news-value-point">💡 Strix Halo’s widespread availability hasn’t translated to dominance amon…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/044/339.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 18 日消息，OpenCode 母公司 Anomaly 今日宣布推出免费 PDF 阅读与编辑工具 Darkline 并开源，支持 macOS、Windows、Linux 和 Web 平台，同时提供命令行工具（CLI）和 MCP 服务，方便开发者及 AI Agent 调用。据 Darkline 官网介绍，该工具支持 PDF 文档阅读、文本选择、全文搜索、页面编辑、内容标注、表单填写、电子签名以及扫描件 OCR 等功能。软件完全免费，不设订阅收费。Darkline 支持 Apple Silicon 和英特尔处理器的 macOS 设备，Windows 提供 x64、ARM64 安装版本及便携版本，Linux 则提供 AppImage、DEB、RPM 等安装包。值得关注的是，Da" data-title="OpenCode 母公司推出开源免费 PDF 编辑器 Darkline：基于 Rust 开发，支持 Windows、macOS 多平台" data-date="12-18 23:12" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-18 23:12</span>
          <span class="news-item-title">OpenCode 母公司推出开源免费 PDF 编辑器 Darkline：基于 Rust 开发，支持 Windows、macOS 多平台</span>
          <span class="news-value-point">💡 IT之家 12 月 18 日消息，OpenCode 母公司 Anomaly 今日宣布推出免费 PDF 阅读与编辑工具 Darkline 并开源，…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/video-games/handheld-gaming/acer-predator-atlas-8-review-the-best-priced-arc-g3-extreme-handheld-yet-but-still-pricey" target="_blank" rel="noopener" data-cat="keji" data-summary="The Acer Predator Atlas 8 matches the MSI Claw 8 EX AI+ with Intel&#39;s Arc G3 Extreme at 1200p and costs $350 less at $1,449.99." data-title="Acer Predator Atlas 8 Review: The best-priced Arc G3 Extreme handheld yet, but still pricey" data-date="12-18 23:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-18 23:00</span>
          <span class="news-item-title">Acer Predator Atlas 8 Review: The best-priced Arc G3 Extreme handheld yet, but still pricey</span>
          <span class="news-value-point">💡 The Acer Predator Atlas 8 matches the MSI Claw 8 EX AI+ with Intel's Arc…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/044/335.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 18 日消息，韩国单板计算机 (SBC) 厂商 Hardkernel 当地时间 17 日宣布推出新品 ODROID-R1。这一型号长宽 90×72 (mm)，搭载了相对少见的瑞昱 RTD1501 应用处理器。IT之家了解到，RTD1501 集成 4 核 Arm Cortex-A78 CPU（默认 2GHz，超频 2.3GHz），Arm Mali-G310 V5 GPU，媒体引擎支持 AV1 / H.264 / H.265 / VP9 的 4K 解码、H.264 / H.265 的 4K 编码，支持 32bit LPDDR 内存。该单板计算机提供 2 个 USB-A 5Gbps、2 个 USB-A 480Mbps、1 个 HDMI 2.1 (TMDS)、1 个 2.5GbE" data-title="搭载 4 核 A78 瑞昱 RTD1501 处理器：Hardkernel 推出 ODROID" data-date="12-18 22:53" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-18 22:53</span>
          <span class="news-item-title">搭载 4 核 A78 瑞昱 RTD1501 处理器：Hardkernel 推出 ODROID</span>
          <span class="news-value-point">💡 IT之家 12 月 18 日消息，韩国单板计算机 (SBC) 厂商 Hardkernel 当地时间 17 日宣布推出新品 ODROID-R1</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/tech/1058099/snap-specs-review-ar-smart-glasses" target="_blank" rel="noopener" data-cat="keji" data-summary="In all my time using Snap&#39;s new augmented-reality Specs glasses, I thought I saw the future exactly once. I spent days trying to figure out why these glasses exist and why anyone would want to buy them, and got basically nowhere. Then I opened a Lens - Snap&#39;s name for apps - for playing darts. […]" data-title="The Snap Specs are a disaster" data-date="12-18 22:39" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-18 22:39</span>
          <span class="news-item-title">The Snap Specs are a disaster</span>
          <span class="news-value-point">💡 In all my time using Snap's new augmented-reality Specs glasses, I thoug…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-18/10751421.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="中新网12月18日电(冯小妍)美国企业家马斯克近日在社交平台X上转发了一则有关美国人工智能公司Anthropic的帖子。这则帖子讲述了一个颇具黑色幽默的故事：Anthropic一组内部AI智能体在协作过程中，竟然形成了一套繁琐的工作规程，出现了类似人类官僚主义体系的工作模式。" data-title="美国一AI染上“大厂病”，一天请示61435次，还招了11个智能体当“文员”走流程，马斯克吐槽：纯属添乱" data-date="12-18 21:58" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-18 21:58</span>
          <span class="news-item-title">美国一AI染上“大厂病”，一天请示61435次，还招了11个智能体当“文员”走流程，马斯克吐槽：纯属添乱</span>
          <span class="news-value-point">💡 中新网12月18日电(冯小妍)美国企业家马斯克近日在社交平台X上转发了一则有关美国人工智能公司Anthropic的帖子</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">9 条</span>
    </div>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13625263/arsenal-women-appoint-nick-cushing-as-head-coach-after-paying-denver-summit-release-fee" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Arsenal Women have appointed Nick Cushing as their new head coach on a deal until 2029." data-title="Arsenal Women appoint Cushing" data-date="12-19 01:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-19 01:00</span>
          <span class="news-item-title">Arsenal Women appoint Cushing</span>
          <span class="news-value-point">💡 Arsenal Women have appointed Nick Cushing as their new head coach on a d…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13623874/devs-digest-dilan-markanday-mal-benning-rohan-luthra-arjan-raikhy-kam-kandola-write-to-aiff-in-bid-to-play-for-india" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Welcome to Dev&#39;s Digest, the agenda-setting Sky Sports column in which Dev Trehan delivers exclusive news and reflects on the major developments for British South Asians in football." data-title="Dev’s Digest: Five British Indians pen joint letter in bid to play for India" data-date="12-19 00:35" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-19 00:35</span>
          <span class="news-item-title">Dev’s Digest: Five British Indians pen joint letter in bid to play for India</span>
          <span class="news-value-point">💡 Welcome to Dev's Digest, the agenda-setting Sky Sports column in which D…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13279303/everton-transfers-latest-news-rumours-and-gossip-live-updates-goals-and-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Everton latest: Hackney faces late fitness test before Forest trip" data-title="Everton latest: Hackney faces late fitness test before Forest trip" data-date="12-18 22:25" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-18 22:25</span>
          <span class="news-item-title">Everton latest: Hackney faces late fitness test before Forest trip</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13625325/martin-odegaard-contract-arsenal-in-talks-with-captain-over-new-deal-with-kroenkes-to-decide-on-signing-left-winger-in-january" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Mikel Arteta confirmed Arsenal are in talks with Martin Odegaard over a new contract and said &quot;that&#39;s a question for Stan and Josh [Kroenke]&quot; when asked if they plan to sign a left winger in January." data-title="Arteta confirms Odegaard talks and says Kroenkes will decide on new winger" data-date="12-18 22:18" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-18 22:18</span>
          <span class="news-item-title">Arteta confirms Odegaard talks and says Kroenkes will decide on new winger</span>
          <span class="news-value-point">💡 Mikel Arteta confirmed Arsenal are in talks with Martin Odegaard over a …</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13025486/arsenal-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Arsenal latest: Man Utd too good to go down, says Arteta" data-title="Arsenal latest: Man Utd too good to go down, says Arteta" data-date="12-18 21:55" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-18 21:55</span>
          <span class="news-item-title">Arsenal latest: Man Utd too good to go down, says Arteta</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13625264/mauricio-pochettino-says-manchester-united-still-more-attractive-for-new-players-than-90-per-cent-of-clubs-in-the-world" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Mauricio Pochettino believes Manchester United are still more attractive to transfer targets than &quot;90 per cent of clubs&quot; - even when fighting relegation." data-title="Poch: Man Utd still more attractive than 90 per cent of clubs" data-date="12-18 19:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-18 19:30</span>
          <span class="news-item-title">Poch: Man Utd still more attractive than 90 per cent of clubs</span>
          <span class="news-value-point">💡 Mauricio Pochettino believes Manchester United are still more attractive…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/watch/video/13625265/mauricio-pochettino-manchester-united-are-still-an-attractive-club" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Manchester United head coach Mauricio Pochettino says the club is still attractive to players despite being in the bottom three of the Premier League." data-title="&#39;United is United&#39; - Pochettino says Man Utd are STILL an attractive club" data-date="12-18 18:41" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-18 18:41</span>
          <span class="news-item-title">'United is United' - Pochettino says Man Utd are STILL an attractive club</span>
          <span class="news-value-point">💡 Manchester United head coach Mauricio Pochettino says the club is still …</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/watch/video/13625250/manchester-utd-latest-will-mauricio-pochettino-have-the-final-say-on-transfers" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Watch as Manchester United head coach Mauricio Pochettino shares an in-depth exchange with a reporter about whether he will have the final say on transfers in January." data-title="&#39;I want to be involved&#39; - Will Pochettino have final say on Man Utd transfers?" data-date="12-18 18:12" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-18 18:12</span>
          <span class="news-item-title">'I want to be involved' - Will Pochettino have final say on Man Utd transfers?</span>
          <span class="news-value-point">💡 Watch as Manchester United head coach Mauricio Pochettino shares an in-d…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13624047/should-mauricio-pochettino-wait-to-change-man-utd-style-of-play-until-after-arsenal-trip" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Manchester United are one bad weekend away from sitting bottom of the Premier League come Christmas Day. The only way to guarantee they aren&#39;t is to get a result away from home against the champions." data-title="Man Utd need to play &#39;survival football&#39; but will that work against Arsenal?" data-date="12-18 17:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-18 17:00</span>
          <span class="news-item-title">Man Utd need to play 'survival football' but will that work against Arsenal?</span>
          <span class="news-value-point">💡 Manchester United are one bad weekend away from sitting bottom of the Pr…</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/superconductors/for-the-first-time-in-7-years-research-teams-unlock-new-superconductivity-record-exotic-material-shows-onset-of-superconductivity-at-temps-exceeding-26-6-degrees-fahrenheit" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Three research groups from China and Germany achieved the onset of superconductivity at around 26.6 deg F, but required a pressure of 2 million ATM." data-title="For the first time in 7 years, research teams unlock new superconductivity record" data-date="12-19 01:45" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-19 01:45</span>
          <span class="news-item-title">For the first time in 7 years, research teams unlock new superconductivity record</span>
          <span class="news-value-point">💡 Three research groups from China and Germany achieved the onset of super…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/video-games/playstation/ps5-goes-through-intense-cigarette-smoking-torture-tests-playstation-portal-shaken-in-bags-of-flour-sony-shares-qa-process-in-response-to-console-overheating-concerns-but-still-doesnt-address-gta-6-overheating-complaints" target="_blank" rel="noopener" data-cat="zonghe" data-summary="After gamers complained about console overheating, Sony revealed some of its most interesting quality and reliability tests, including a cigarette smoking test, a dust test, intense vibration testing, and more." data-title="PS5 goes through intense cigarette smoking torture tests, PlayStation Portal shaken in bags of flour" data-date="12-19 01:16" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-19 01:16</span>
          <span class="news-item-title">PS5 goes through intense cigarette smoking torture tests, PlayStation Portal shaken in bags of flour</span>
          <span class="news-value-point">💡 After gamers complained about console overheating, Sony revealed some of…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/18/us/liang-jiecai-protests-chinese-americans.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Organizers hoped for 30 rallies to call for justice in the killing of Liang Jiecai. They got more than 100, all over the country." data-title="‘It Just Exploded’: Big Turnout in Liang Jiecai Protests Stuns Activists" data-date="12-19 00:35" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-19 00:35</span>
          <span class="news-item-title">‘It Just Exploded’: Big Turnout in Liang Jiecai Protests Stuns Activists</span>
          <span class="news-value-point">💡 Organizers hoped for 30 rallies to call for justice in the killing of Li…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/networking/routers/tp-link-systems-changes-name-to-arqorem-in-desperate-effort-to-skirt-us-router-ban-parent-company-cites-confusion-over-chinese-ties-for-rebrand" target="_blank" rel="noopener" data-cat="zonghe" data-summary="TP-Link Systems gets a rebrand to Arqorem in the latest effort to appease US regulators" data-title="TP-Link Systems changes name to Arqorem in desperate effort to skirt US router ban" data-date="12-19 00:30" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-19 00:30</span>
          <span class="news-item-title">TP-Link Systems changes name to Arqorem in desperate effort to skirt US router ban</span>
          <span class="news-value-point">💡 TP-Link Systems gets a rebrand to Arqorem in the latest effort to appeas…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/18/nyregion/jacky-liang-jiecai-funeral-crowd.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="The Chinese chef’s funeral drew a diverse crowd, a reflection of the anger and grief that have followed his death." data-title="Jacky Liang’s Immigrant Story Resonates for Funeral Mourners" data-date="12-19 00:26" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-19 00:26</span>
          <span class="news-item-title">Jacky Liang’s Immigrant Story Resonates for Funeral Mourners</span>
          <span class="news-value-point">💡 The Chinese chef’s funeral drew a diverse crowd, a reflection of the ang…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/darts/news/12040/13625283/world-darts-championship-henry-coates-20-knocks-out-two-time-world-champion-peter-wright-with-sensational-display" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Henry Coates put on a masterful performance to defeat two-time world champion Peter Wright 3-1 in the first round of the World Darts Championship." data-title="Coates, 20, knocks out two-time world champion Wright" data-date="12-19 00:25" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-19 00:25</span>
          <span class="news-item-title">Coates, 20, knocks out two-time world champion Wright</span>
          <span class="news-value-point">💡 Henry Coates put on a masterful performance to defeat two-time world cha…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/044/344.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 19 日消息，Epic 今日送出的游戏是《速速上菜！》，限免截至 12 月 20 日 0:00。领取链接：《速速上菜！》IT之家附《速速上菜！》游戏简介：快拉上你的“最佳损友”来《速速上菜》开餐厅啦！速速上菜！将混乱厨房和餐厅管理的元素与战略规划和发展相结合，使玩家得以烹饪出一道独一无二又有趣的 Roguelite 菜肴。最多可供四名玩家白手起家打造并经营餐厅，体验包括选择餐盘、购买并放置电器等设备 —— 其中的一些还可被连接起来，帮助您打造超棒的自动化厨房 —— 让它能更好地为客人们服务。玩家还可随意设计他们的餐厅，并能在各个班次间为餐厅拓展和开发 —— 在此过程中还能解锁额外内容和挑战。你能否在忙碌的 15 天内烹饪、服务客人、管理餐厅并解锁一家全新的连锁店呢？烹饪经" data-title="Epic 喜加一：《速速上菜！》游戏免费领取" data-date="12-19 00:05" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-19 00:05</span>
          <span class="news-item-title">Epic 喜加一：《速速上菜！》游戏免费领取</span>
          <span class="news-value-point">💡 IT之家 12 月 19 日消息，Epic 今日送出的游戏是《速速上菜</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/044/343.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 19 日消息，华为开发者官网昨日更新了存量设备 API 版本使用数量参考（数据约 15 天进行一次更新，开发者可根据占比来为应用合理定义需要兼容的 API 版本）。截至 2026 年 12 月 16 日，HarmonyOS 设备各 API 版本使用量占比如下：HarmonyOS 版本API 版本设备量占比7.0.0包含 26.0.0 及 26.0.190.19%6.1.06.1.1(24)5.61%6.1.06.1.0(23)2.88%6.0.06.0.2(22)0.90%6.0.06.0.1(21)0.24%6.0.06.0.0(20)0.01%5.1.05.1.1(19)0.04%5.1.05.1.0(18)0.02%5.1.05.0.5(17)0.10%5.0.05" data-title="华为鸿蒙 HarmonyOS 7.0.0（API 26.0.0/1）设备量占比突破 90%" data-date="12-19 00:01" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-19 00:01</span>
          <span class="news-item-title">华为鸿蒙 HarmonyOS 7.0.0（API 26.0.0/1）设备量占比突破 90%</span>
          <span class="news-value-point">💡 IT之家 12 月 19 日消息，华为开发者官网昨日更新了存量设备 API 版本使用数量参考（数据约 15 天进行一次更新，开发者可根据占比来为…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/watch/video/13625366/south-africa-vs-england-first-test-day-two-highlights" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Highlights from day two of the first test between South Africa and England." data-title="Highlights: England in control after South Africa bowled out for 150" data-date="12-18 23:53" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-18 23:53</span>
          <span class="news-item-title">Highlights: England in control after South Africa bowled out for 150</span>
          <span class="news-value-point">💡 Highlights from day two of the first test between South Africa and Engla…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/cricket/news/12040/13625317/england-build-massive-lead-over-south-africa-as-pace-attack-fires-on-day-two-of-first-test-in-johannesburg" target="_blank" rel="noopener" data-cat="zonghe" data-summary="An outstanding bowling display put England in a dominant position in the first Test against South Africa in Johannesburg, with the tourists building a huge 310-run lead by stumps on day two, with eight second-innings wickets remaining." data-title="England build huge lead after pace attack rips through South Africa" data-date="12-18 23:51" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-18 23:51</span>
          <span class="news-item-title">England build huge lead after pace attack rips through South Africa</span>
          <span class="news-value-point">💡 An outstanding bowling display put England in a dominant position in the…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/18/us/medical-arbitrators-insurance-health-care-prices.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Health care providers have won $73,610 for reading an ankle X-ray and $263 million for an emergency room visit, federal data files show." data-title="Five Stunning Prices Approved by Medical Arbitrators" data-date="12-18 23:38" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-18 23:38</span>
          <span class="news-item-title">Five Stunning Prices Approved by Medical Arbitrators</span>
          <span class="news-value-point">💡 Health care providers have won $73,610 for reading an ankle X-ray and $2…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/gadgets/1058639/amazon-fire-tv-stick-4k-plus-ozlo-sleepbuds-deal-sale" target="_blank" rel="noopener" data-cat="zonghe" data-summary="If your holiday plans include catching up on your favorite shows, you can pick up either of Amazon’s midrange streaming sticks for less than $30. Now through December 18th, Woot is selling the latest Fire TV Stick 4K Plus for $27.99 ($42 off) with promo code JINGLEBELLS, which beats its Black Friday low by $2. […]" data-title="Amazon’s latest streaming sticks are over 50 percent off right now" data-date="12-18 23:21" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-18 23:21</span>
          <span class="news-item-title">Amazon’s latest streaming sticks are over 50 percent off right now</span>
          <span class="news-value-point">💡 If your holiday plans include catching up on your favorite shows, you ca…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/entertainment/1059072/007-first-light-sequel" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Hitman developer IO Interactive crafted a big hit with its take on James Bond, and now the game is getting a sequel. There aren&#39;t many details available yet, but the studio says it&#39;s making a follow-up to 007 First Light, and that development is currently underway. While we don&#39;t know anything about the story or […]" data-title="007 First Light is getting a sequel" data-date="12-18 23:18" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-18 23:18</span>
          <span class="news-item-title">007 First Light is getting a sequel</span>
          <span class="news-value-point">💡 Hitman developer IO Interactive crafted a big hit with its take on James…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/boxing/news/12040/13625347/oleksandr-usyk-tyson-fury-didnt-box-against-anthony-joshua-like-he-did-against-me-i-dont-know-what-happened" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Oleksandr Usyk has condemned Tyson Fury’s performance against Anthony Joshua, but has “no problem” fighting his old rival once again." data-title="Usyk: Fury didn&#39;t box against AJ like he did against me. What happened?" data-date="12-18 23:15" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-18 23:15</span>
          <span class="news-item-title">Usyk: Fury didn't box against AJ like he did against me. What happened?</span>
          <span class="news-value-point">💡 Oleksandr Usyk has condemned Tyson Fury’s performance against Anthony Jo…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/044/338.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 18 日消息，12 月 18 日，第二届地平线技术生态大会 (Horizon Together 2026) 在深圳开幕。大会上，地平线创始人兼 CEO 余凯与奇瑞汽车股份有限公司副总裁胡伟龙共同宣布，全新风云 T9L 将成为全球首款量产搭载地平线星空 Starry®6P 舱驾融合芯片与咖咖虾 KKClaw®整车智能体操作系统的车型，号称将打造“中国首款整车智能体 SUV”。IT之家从官方介绍获悉，地平线星空 6P 打破了传统的分立式架构，可同时支持座舱数字 AI 与高阶辅助驾驶大模型的部署。地平线首创城堡 (Fortress) 安全物理隔离架构，实现座舱域与智驾域的物理隔离和独立运行。全新风云 T9L 不仅搭载 HSD 全场景辅助驾驶系统，更引入咖咖虾整车智能体操作系统。" data-title="地平线星空 Starry 6P 舱驾融合芯片与咖咖虾量产落地，全新风云 T9L 全球首搭" data-date="12-18 23:02" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-18 23:02</span>
          <span class="news-item-title">地平线星空 Starry 6P 舱驾融合芯片与咖咖虾量产落地，全新风云 T9L 全球首搭</span>
          <span class="news-value-point">💡 IT之家 12 月 18 日消息，12 月 18 日，第二届地平线技术生态大会 (Horizon Together 2026) 在深圳开幕</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-19 01:46（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
