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
      <span>2026-12-18 22:13 抓取更新</span>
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
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×25 · 天空体育×14</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.chinanews.com.cn/gn/2026/12-18/10751416.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月18日电 12月18日，中共中央政治局委员、外交部长王毅在北京同塔吉克斯坦外长穆赫里丁举行会谈。" data-title="王毅同塔吉克斯坦外长穆赫里丁会谈" data-date="12-18 22:10" data-source="中国新闻网">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
        <span class="hero-featured-date">🕒 12-18 22:10</span>
      </div>
      <h2 class="hero-featured-title">王毅同塔吉克斯坦外长穆赫里丁会谈</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.nytimes.com/live/2026/12/18/nyregion/jacky-liang-funeral" target="_blank" rel="noopener" data-cat="keji" data-summary="Crowds are turning out in Brooklyn to mourn the 42-year-old chef, who died after being fatally beaten on a subway platform last month." data-title="Live Updates: Mamdani and Hochul to Speak at Liang Jiecai’s Funeral" data-date="12-18 22:14" data-source="纽约时报">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
      </div>
      <p class="hero-sub-title">Live Updates: Mamdani and Hochul to Speak at Liang Jiecai’s Funeral</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/football/live-blog/12040/13025486/arsenal-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Arsenal latest: Arteta confirms Odegaard contract talks" data-title="Arsenal latest: Arteta confirms Odegaard contract talks" data-date="12-18 21:55" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">Arsenal latest: Arteta confirms Odegaard contract talks</p>
    </a>
    <a class="hero-sub-card" href="https://www.bbc.com/zhongwen/articles/cvn0ddp7wpx4o/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zonghe" data-summary="该名女孩是梁杰财在纽约市地铁被殴打致死案件中被起诉的三名青少年之一。" data-title="梁杰财出殡前夕 纽约法官下令释放15岁女孩" data-date="12-18 22:11" data-source="BBC">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-bbc">🇬🇧 BBC</span>
      </div>
      <p class="hero-sub-title">梁杰财出殡前夕 纽约法官下令释放15岁女孩</p>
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
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-18/10751326.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="【理响中国·铿锵有理|蓝图里的新机遇】“超常规”突围：关键核心技术攻坚战怎么打" data-title="“超常规”突围：关键核心技术攻坚战怎么打" data-date="12-18 21:44" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-18 21:44</span>
          <span class="news-item-title">“超常规”突围：关键核心技术攻坚战怎么打</span>
          <span class="news-value-point">💡 【理响中国·铿锵有理|蓝图里的新机遇】“超常规”突围：关键核心技术攻坚战怎么打</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-18/10751390.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="新华社雅加达12月18日电(记者曹凯 冯歆然)应印度尼西亚国会议长布安邀请，全国人大常委会委员长赵乐际16日至18日对印度尼西亚进行正式友好访问，在雅加达分别会见印度尼西亚副总统阿姆兰、人民协商会议主席穆扎尼、地方代表理事会主席纳加穆丁，同国会议长布安举行会谈。" data-title="赵乐际对印度尼西亚进行正式友好访问" data-date="12-18 21:43" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-18 21:43</span>
          <span class="news-item-title">赵乐际对印度尼西亚进行正式友好访问</span>
          <span class="news-value-point">💡 新华社雅加达12月18日电(记者曹凯 冯歆然)应印度尼西亚国会议长布安邀请，全国人大常委会委员长赵乐际16日至18日对印度尼西亚进行正式友好访问…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-18/10751358.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="当地时间18日，日本政府召开内阁会议，正式通过旨在进一步扩军备武的新版“安保三文件”，提出推动“防卫力变革”，增强持续作战能力。日本的“安保三文件”指的是《国家安全保障战略》《国家防卫战略》和《防卫力量整备计划》这三份文件。“安保三文件”在2022年审议通过时，就被认为是标志着二战结束以来日本安保政策“由守转攻”的重大转向。" data-title="总台记者观察丨新版“安保三文件”暴露日本政府摆脱战后军事束缚企图" data-date="12-18 21:12" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-18 21:12</span>
          <span class="news-item-title">总台记者观察丨新版“安保三文件”暴露日本政府摆脱战后军事束缚企图</span>
          <span class="news-value-point">💡 当地时间18日，日本政府召开内阁会议，正式通过旨在进一步扩军备武的新版“安保三文件”，提出推动“防卫力变革”，增强持续作战能力</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-18/10751356.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="当地时间18日，日本政府召开内阁会议，正式通过旨在进一步扩军备武的新版“安保三文件”，提出推动“防卫力变革”，增强持续作战能力。" data-title="日本通过新版“安保三文件” 民众在首相官邸前集会抗议" data-date="12-18 21:11" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-18 21:11</span>
          <span class="news-item-title">日本通过新版“安保三文件” 民众在首相官邸前集会抗议</span>
          <span class="news-value-point">💡 当地时间18日，日本政府召开内阁会议，正式通过旨在进一步扩军备武的新版“安保三文件”，提出推动“防卫力变革”，增强持续作战能力</span>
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
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-18/10750983.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月18日电 据路透社报道，当地时间12月18日，菲律宾前副总统莎拉·杜特尔特在达沃市接受媒体采访时表示，她对弹劾裁决结果并不意外，已接受裁决。这是她在弹劾裁决公布后首次公开回应。" data-title="莎拉·杜特尔特回应遭弹劾：已接受裁决，未游说参议员寻求支持、未屈从政客意志" data-date="12-18 15:18" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-18 15:18</span>
          <span class="news-item-title">莎拉·杜特尔特回应遭弹劾：已接受裁决，未游说参议员寻求支持、未屈从政客意志</span>
          <span class="news-value-point">💡 中新网12月18日电 据路透社报道，当地时间12月18日，菲律宾前副总统莎拉·杜特尔特在达沃市接受媒体采访时表示，她对弹劾裁决结果并不意外，已接…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-18/10750935.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月18日电 据最高人民法院微信公众号消息，12月18日上午，江苏省常熟市人民法院、安徽省濉溪县人民法院、福建省晋江市人民法院、广东省信宜市人民法院、广西壮族自治区平乐县人民法院对5件黑恶犯罪案件一审公开宣判，对5个黑恶犯罪组织、65名被告人依法判处有期徒刑二十四年至六个月不等的刑罚。此次公开宣判的案件，既有利用网络平台和“软暴力”手段有组织实施的非法放贷、非法催收、劳务碰瓷等新型黑恶犯罪案件，又有隐藏蛰伏的“村霸”“街霸”等传统黑恶犯罪案件，彰显了人民法院依法严厉打击传统和新型黑恶犯罪，依法严惩“保护伞”“关系网”，强力推进“打财断血”的坚定决心。" data-title="依法严惩“保护伞”“关系网” 全国部分法院宣判5件涉黑恶案件" data-date="12-18 15:17" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-18 15:17</span>
          <span class="news-item-title">依法严惩“保护伞”“关系网” 全国部分法院宣判5件涉黑恶案件</span>
          <span class="news-value-point">💡 中新网12月18日电 据最高人民法院微信公众号消息，12月18日上午，江苏省常熟市人民法院、安徽省濉溪县人民法院、福建省晋江市人民法院、广东省信…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-18/10750930.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="“推进农业农村现代化，建设农业强国，必须把乡村振兴抓好。”习近平总书记高度重视“三农”工作，一次次深入田间地头、走访乡村农户，察看粮食生产、倾听农民心声，始终心系乡村全面振兴。" data-title="学习新语｜习近平总书记心系乡村全面振兴" data-date="12-18 15:15" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-18 15:15</span>
          <span class="news-item-title">学习新语｜习近平总书记心系乡村全面振兴</span>
          <span class="news-value-point">💡 “推进农业农村现代化，建设农业强国，必须把乡村振兴抓好</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.nytimes.com/live/2026/12/18/nyregion/jacky-liang-funeral" target="_blank" rel="noopener" data-cat="keji" data-summary="Crowds are turning out in Brooklyn to mourn the 42-year-old chef, who died after being fatally beaten on a subway platform last month." data-title="Live Updates: Mamdani and Hochul to Speak at Liang Jiecai’s Funeral" data-date="12-18 22:14" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-18 22:14</span>
          <span class="news-item-title">Live Updates: Mamdani and Hochul to Speak at Liang Jiecai’s Funeral</span>
          <span class="news-value-point">💡 Crowds are turning out in Brooklyn to mourn the 42-year-old chef, who di…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-18/10751421.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="中新网12月18日电(冯小妍)美国企业家马斯克近日在社交平台X上转发了一则有关美国人工智能公司Anthropic的帖子。这则帖子讲述了一个颇具黑色幽默的故事：Anthropic一组内部AI智能体在协作过程中，竟然形成了一套繁琐的工作规程，出现了类似人类官僚主义体系的工作模式。" data-title="美国一AI染上“大厂病”，一天请示61435次，还招了11个智能体当“文员”走流程，马斯克吐槽：纯属添乱" data-date="12-18 21:58" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-18 21:58</span>
          <span class="news-item-title">美国一AI染上“大厂病”，一天请示61435次，还招了11个智能体当“文员”走流程，马斯克吐槽：纯属添乱</span>
          <span class="news-value-point">💡 中新网12月18日电(冯小妍)美国企业家马斯克近日在社交平台X上转发了一则有关美国人工智能公司Anthropic的帖子</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/nvidia-will-charge-usd5-per-gpu-hour-to-rent-ai-servers-to-its-customers-instead-of-selling-them-to-curb-smuggling-to-china-cloud-providers-will-get-a-cut-of-usd3-per-hour-and-profit-sharing-above-usd8-but-nvidia-reportedly-retains-hardware-ownership" target="_blank" rel="noopener" data-cat="keji" data-summary="Nvidia is seeking to lend servers to data center providers instead of selling them to adopt a new business model and lower the risk of hardware smuggling to China." data-title="Nvidia will charge $5 per GPU-hour to rent AI servers to its customers instead of selling them to curb smuggling to China" data-date="12-18 21:52" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-18 21:52</span>
          <span class="news-item-title">Nvidia will charge $5 per GPU-hour to rent AI servers to its customers instead of selling them to curb smuggling to China</span>
          <span class="news-value-point">💡 Nvidia is seeking to lend servers to data center providers instead of se…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/044/322.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 18 日消息，2026 TCL 全球技术创新大会（TIC2026）今日在广州举办。TCL 披露，目前已上线超 1 万个 AI Agent，实现全流程 AI 渗透率超 30%，培养约 2000 名 AI 人才，2026 年 Token 消耗量超过 14 万亿。2023 年至 2025 年，TCL 通过 AI 应用累计创造综合效益超过 25 亿元，预计 2026 年全年将达到 20 亿元。据介绍，基于星智 X-Intelligence 大模型，TCL 华星推出全球首款显示研发设计全流程硅基员工，实现从需求分析、方案解码、自动设计到仿真验证的全流程自动化。由该硅基员工设计的首款显示器面板 32UD，已于今年 TCL 华星全球显示生态大会上正式发布。▲ 星智 X-Intellig" data-title="TCL：2026 年 Token 消耗量超 14 万亿，AI 设计的首款显示器面板已发布" data-date="12-18 21:36" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-18 21:36</span>
          <span class="news-item-title">TCL：2026 年 Token 消耗量超 14 万亿，AI 设计的首款显示器面板已发布</span>
          <span class="news-value-point">💡 IT之家 12 月 18 日消息，2026 TCL 全球技术创新大会（TIC2026）今日在广州举办</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/semiconductors/chinas-huawei-asks-customers-to-bring-their-own-hbm-memory-as-nvidia-pauses-shipments-targets-2-million-ai-chip-deliveries-but-chinas-homegrown-hbm3e-production-only-enough-for-800-000" target="_blank" rel="noopener" data-cat="keji" data-summary="The Chinese tech giant is asking some of its customers to bring their own HBM chips for the Huawei AI chips they&#39;re buying, but domestic supply remains constrained." data-title="China&#39;s Huawei asks customers to bring their own HBM memory as Nvidia pauses shipments" data-date="12-18 21:20" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-18 21:20</span>
          <span class="news-item-title">China's Huawei asks customers to bring their own HBM memory as Nvidia pauses shipments</span>
          <span class="news-value-point">💡 The Chinese tech giant is asking some of its customers to bring their ow…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/044/317.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 18 日消息，PowerColor（撼讯）今日发布 Red Devil 红魔遗物典藏版 AMD Radeon RX 9070 XT 16GB GDDR6 显卡。在常规红魔设计之外，该显卡的背板装饰以象形文字为灵感的精细刻文。一般光线下，刻文与深色石纹设计融为一体；一旦以紫外光照射，隐藏的符号便会绽放出鲜明的红光。撼讯表示，这款特别版显卡设计灵感源自古老传说与失落文明的神秘色彩：曾刻以“暴怒”“嫉妒”“贪婪”罪孽的恶魔之石碎裂成三块。每一块对应一种背板刻文设计，也承载着一则隐藏的讯息。玩家利用紫外光让刻文显形后再运用随附的书吏密钥进行解码，即可破解手中遗物石的含义。除特殊的背板设计外，该显卡整体与常规的 Red Devil RX 9070 XT 保持一致。其三维 352×1" data-title="撼讯推出恶魔遗物典藏版 RX 9070 XT 显卡，背板隐藏 UV 感应纹样" data-date="12-18 21:09" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-18 21:09</span>
          <span class="news-item-title">撼讯推出恶魔遗物典藏版 RX 9070 XT 显卡，背板隐藏 UV 感应纹样</span>
          <span class="news-value-point">💡 IT之家 12 月 18 日消息，PowerColor（撼讯）今日发布 Red Devil 红魔遗物典藏版 AMD Radeon RX 9070…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/ai-artificial-intelligence/1059029/anthropic-claude-conjectures-biology-hypotheses" target="_blank" rel="noopener" data-cat="keji" data-summary="Anthropic says its Claude AI agents have generated &quot;tens of thousands&quot; of potential discoveries in biology. Now, the company needs human scientists to help test Claude&#39;s &quot;conjectures&quot; out in the real world, and is offering up to $100 million in grants to encourage them to do so. In a blog post published Thursday, the AI […]" data-title="Anthropic wants scientists to test Claude’s thousands of biology ‘discoveries’" data-date="12-18 21:00" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-18 21:00</span>
          <span class="news-item-title">Anthropic wants scientists to test Claude’s thousands of biology ‘discoveries’</span>
          <span class="news-value-point">💡 Anthropic says its Claude AI agents have generated "tens of thousands" o…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/researchers-use-ai-to-piece-together-a-millennia-old-babylonian-text-120-recovered-lines-suggest-the-epic-may-be-propaganda" target="_blank" rel="noopener" data-cat="keji" data-summary="Professors have used AI models to dig deeper into history, uncovering an additional 20 percent of an epic about the destruction of Babylonia." data-title="Researchers use AI to piece together a millennia" data-date="12-18 20:30" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-18 20:30</span>
          <span class="news-item-title">Researchers use AI to piece together a millennia</span>
          <span class="news-value-point">💡 Professors have used AI models to dig deeper into history, uncovering an…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/mistral-5-flash-vies-for-the-crown-as-top-open-ai-model-outside-china-with-nvidias-help-smaller-95b-nano-fits-on-a-single-h100-and-beats-mistrals-own-1t-flagship" target="_blank" rel="noopener" data-cat="keji" data-summary="Mistral 5 Flash and Nano, pretrained with Nvidia, score 40.4 and 35.6 on Artificial Analysis’ index, and Nano runs on one H100." data-title="Mistral 5 Flash vies for the crown as top open AI model outside China with Nvidia’s help" data-date="12-18 20:10" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-18 20:10</span>
          <span class="news-item-title">Mistral 5 Flash vies for the crown as top open AI model outside China with Nvidia’s help</span>
          <span class="news-value-point">💡 Mistral 5 Flash and Nano, pretrained with Nvidia, score 40.4 and 35.6 on…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/policy/senate-summons-nvidia-board-members-and-general-counsel-in-chip-smuggling-probe-bis-boss-jeffrey-kessler-also-called-to-give-testimony" target="_blank" rel="noopener" data-cat="keji" data-summary="Multiple members of the Nvidia board and its general counsel, Tim Teter, have been invited to the U.S. Senate Banking Committee to give public testimony on AI chip smuggling." data-title="Senate calls on Nvidia board members and general counsel to testify in China AI chip smuggling probe" data-date="12-18 20:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-18 20:00</span>
          <span class="news-item-title">Senate calls on Nvidia board members and general counsel to testify in China AI chip smuggling probe</span>
          <span class="news-value-point">💡 Multiple members of the Nvidia board and its general counsel, Tim Teter,…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/044/049.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 18 日消息，思特威昨日宣布，截至 2026 年第四季度，思特威车载 CIS（IT之家注：CMOS 图像传感器）累计出货量正式突破 1 亿颗。思特威（上海）电子科技股份有限公司 SmartSens Technology 是一家从事 CMOS 图像传感器芯片产品研发、设计和销售的企业，总部设立于上海。官方表示，思特威车载（AT）系列已形成 1MP 至 8.3MP 分辨率的完整车规 CIS 矩阵，符合 AEC-Q100、ISO 26262 ASIL-B 功能安全、ISO 21434 网络安全等车规级标准，适用于 ADAS 前视、360° 环视、侧视、后视、电子后视镜 E-Mirror 及舱内 DMS / OMS 等多种车载视觉应用场景，部分产品实现全流程国产化。据介绍，目前，" data-title="思特威车载 CMOS 图像传感器累计出货量突破 1 亿颗，部分产品实现全流程国产化" data-date="12-18 15:21" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-18 15:21</span>
          <span class="news-item-title">思特威车载 CMOS 图像传感器累计出货量突破 1 亿颗，部分产品实现全流程国产化</span>
          <span class="news-value-point">💡 IT之家 12 月 18 日消息，思特威昨日宣布，截至 2026 年第四季度，思特威车载 CIS（IT之家注：CMOS 图像传感器）累计出货量正…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/044/027.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 18 日消息，蔚来今日宣布将在 12 月 19 日举办的 NIO Day 2026 上，发布蔚来全新 ET5T 各版型配置、最终上市售价并开启预订。全新 ET5T 将于 2027 年 3 月到店，根据计划开启品鉴、试驾、选配和锁单；4 月上旬大体按照预订金支付顺序进行交付。据官方透露，全新 ET5T 升格为中大型旅行轿车，将推出长续航豪华版、高性能签名版、等高线特别版三个版本。据IT之家了解，蔚来全新 ET5T 车长 5,060mm，轴距达到 3,050mm。蔚来副总裁 @蔚来马麟 此前介绍，新车相比上一代车型轴距增加 162 mm，转弯半径却实现了进一步缩小，方向盘单侧打满所需转动角度减少 50 度。这套转向系统是全国首个汽车品牌做到双芯片组、双电路、双路传感器、双绕组" data-title="蔚来全新 ET5T 将于明日发布正式售价，2027 年 3 月到店" data-date="12-18 15:11" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-18 15:11</span>
          <span class="news-item-title">蔚来全新 ET5T 将于明日发布正式售价，2027 年 3 月到店</span>
          <span class="news-value-point">💡 IT之家 12 月 18 日消息，蔚来今日宣布将在 12 月 19 日举办的 NIO Day 2026 上，发布蔚来全新 ET5T 各版型配置、…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-18/10750926.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="中新网北京12月18日电 (记者 孙自法)国际学术期刊《科学》(Science)评出的2026年度十大科学突破，北京时间12月18日凌晨上线发布，其中，“数学领域的人工智能(AI)革命”排名第一位。" data-title="《科学》评出2026年度十大科学突破 “数学领域的人工智能革命”居首" data-date="12-18 13:11" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-18 13:11</span>
          <span class="news-item-title">《科学》评出2026年度十大科学突破 “数学领域的人工智能革命”居首</span>
          <span class="news-value-point">💡 中新网北京12月18日电 (记者 孙自法)国际学术期刊《科学》(Science)评出的2026年度十大科学突破，北京时间12月18日凌晨上线发布…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/ai-artificial-intelligence/1058774/meta-ai-data-center-baaja-permitting-law" target="_blank" rel="noopener" data-cat="keji" data-summary="为了为Meta计划在路易斯安那州乡村地区建设的数据中心供电，当地公用事业公司Entergy希望新建七座燃气发电厂。这是一个骇人听闻的例子，说明了当公用事业公司……时，耗能巨大的人工智能是如何让附近居民背上更高的电费账单的。" data-title="Meta’s massive AI data center is putting Congress’ new permitting law to the test" data-date="12-18 10:01" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-18 10:01</span>
          <span class="news-item-title">Meta的大型人工智能数据中心正在对国会的新许可法进行考验</span>
          <span class="news-item-title-en">Meta’s massive AI data center is putting Congress’ new permitting law to the test</span>
          <span class="news-value-point">💡 为了为Meta计划在路易斯安那州乡村地区建设的数据中心供电，当地公用事业公司Entergy希望新建七座燃气发电厂</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/17/thinking-machines-launches-its-real-time-ai-model-in-limited-preview-about-seven-months-after-first-showing-it/" target="_blank" rel="noopener" data-cat="keji" data-summary="经过坎坷的一年，Murati的Thinking Machines取得了一小步但实实在在的胜利——该公司所说的实时人工智能模型即将问世。" data-title="Thinking Machines launches its real-time AI model in limited preview, about seven months after first showing it" data-date="12-18 09:32" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-18 09:32</span>
          <span class="news-item-title">Thinking Machines在首次展示约七个月后，推出了其实时人工智能模型的限量预览版</span>
          <span class="news-item-title-en">Thinking Machines launches its real-time AI model in limited preview, about seven months after first showing it</span>
          <span class="news-value-point">💡 经过坎坷的一年，Murati的Thinking Machines取得了一小步但实实在在的胜利——该公司所说的实时人工智能模型即将问世</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13025486/arsenal-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Arsenal latest: Arteta confirms Odegaard contract talks" data-title="Arsenal latest: Arteta confirms Odegaard contract talks" data-date="12-18 21:55" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-18 21:55</span>
          <span class="news-item-title">Arsenal latest: Arteta confirms Odegaard contract talks</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13625225/arsenal-chelsea-and-man-city-discover-womens-champions-league-knockout-round-opponents" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Arsenal will play PSG and Manchester City will face Benfica in the Women&#39;s Champions League knockout play-offs - with Andree Jeglertz&#39;s side potentially meeting Barcelona in the quarter-finals." data-title="Arsenal, Chelsea and Man City discover WCL knockout opponents" data-date="12-18 20:35" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-18 20:35</span>
          <span class="news-item-title">Arsenal, Chelsea and Man City discover WCL knockout opponents</span>
          <span class="news-value-point">💡 Arsenal will play PSG and Manchester City will face Benfica in the Women…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13025489/tottenham-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Tottenham latest: Spurs have right to match future Lankshear offers" data-title="Tottenham latest: Spurs have right to match future Lankshear offers" data-date="12-18 20:20" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-18 20:20</span>
          <span class="news-item-title">Tottenham latest: Spurs have right to match future Lankshear offers</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13279298/crystal-palace-transfers-latest-news-rumours-and-gossip-live-updates-goals-and-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Palace latest: &#39;Impossible&#39; to let Mateta leave, says Merson" data-title="Palace latest: &#39;Impossible&#39; to let Mateta leave, says Merson" data-date="12-18 20:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-18 20:00</span>
          <span class="news-item-title">Palace latest: 'Impossible' to let Mateta leave, says Merson</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13625006/liverpool-vs-spurs-two-clubs-in-transition-meet-as-andoni-iraola-and-roberto-de-zerbi-try-to-make-their-mark" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Liverpool face Spurs, live on Sky Sports at Anfield on Saturday, in a meeting between two sides in transition." data-title="How are Iraola and De Zerbi&#39;s Liverpool and Spurs projects progressing?" data-date="12-18 19:47" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-18 19:47</span>
          <span class="news-item-title">How are Iraola and De Zerbi's Liverpool and Spurs projects progressing?</span>
          <span class="news-value-point">💡 Liverpool face Spurs, live on Sky Sports at Anfield on Saturday, in a me…</span>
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
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13625170/man-utd-transfer-news-former-inter-milan-chief-piero-ausilio-among-names-considered-for-sporting-director-role-paper-talk" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="周五报纸上的头条新闻和转会传闻……" data-title="Papers: Man Utd consider ex-Inter chief Ausilio for sporting director role" data-date="12-18 07:52" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-18 07:52</span>
          <span class="news-item-title">报纸：曼联考虑让前国际米兰主管奥西利奥担任体育总监</span>
          <span class="news-item-title-en">Papers: Man Utd consider ex-Inter chief Ausilio for sporting director role</span>
          <span class="news-value-point">💡 周五报纸上的头条新闻和转会传闻……</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/streaming/1058778/netflix-world-cup-broadcast-rights-2030-2034" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Netflix将成为接下来两届世界杯的官方播放平台。该公司今日宣布，已获得2030年和2034年男子世界杯赛事在美国的独家英语和西班牙语转播权。根据该协议，所有 104 场比赛的" data-title="Netflix will stream the World Cup in 2030 and 2034" data-date="12-18 07:04" data-source="The Verge">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-18 07:04</span>
          <span class="news-item-title">Netflix 将于 2030 年和 2034 年直播世界杯</span>
          <span class="news-item-title-en">Netflix will stream the World Cup in 2030 and 2034</span>
          <span class="news-value-point">💡 Netflix将成为接下来两届世界杯的官方播放平台</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13624995/carabao-cup-semi-final-draw-everton-play-man-city-liverpool-draw-crystal-palace-in-last-four" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在半决赛抽签中，埃弗顿和利物浦被分在不同半区，因此默西塞德德比的卡拉宝杯决赛有可能上演。" data-title="Carabao Cup semis confirmed with a possible Merseyside derby final!" data-date="12-18 06:21" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-18 06:21</span>
          <span class="news-item-title">联赛杯半决赛对阵确定，默西塞德德比决赛有望上演！</span>
          <span class="news-item-title-en">Carabao Cup semis confirmed with a possible Merseyside derby final!</span>
          <span class="news-value-point">💡 在半决赛抽签中，埃弗顿和利物浦被分在不同半区，因此默西塞德德比的卡拉宝杯决赛有可能上演</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13624811/bruno-fernandes-sums-up-man-utds-shooting-problem-as-ben-whites-overlaps-unlock-arsenals-attack-the-radar" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Fernandes sums up Man Utd&#39;s shot problem as White unlocks Arsenal" data-title="Fernandes sums up Man Utd&#39;s shot problem as White unlocks Arsenal" data-date="12-18 01:25" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-18 01:25</span>
          <span class="news-item-title">费尔南德斯总结了曼联的射门问题，而怀特则为阿森纳打开了局面</span>
          <span class="news-item-title-en">Fernandes sums up Man Utd's shot problem as White unlocks Arsenal</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13624811/bruno-fernandes-sums-up-man-utds-shooting-problem-as-ben-whites-overlaps-unlock-arsenals-attack-the-radar" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Fernandes sums up Man Utd&#39;s shot problem as White unlocks Arsenal" data-title="Fernandes sums up Man Utd&#39;s shot problem as White unlocks Arsenal" data-date="12-18 01:25" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-18 01:25</span>
          <span class="news-item-title">费尔南德斯总结了曼联的射门问题，而怀特则为阿森纳打开了局面</span>
          <span class="news-item-title-en">Fernandes sums up Man Utd's shot problem as White unlocks Arsenal</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13025491/aston-villa-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Aston Villa latest: &#39;PL financial rules not fit for purpose,&#39; says Prince of Wales" data-title="Aston Villa latest: &#39;PL financial rules not fit for purpose,&#39; says Prince of Wales" data-date="12-18 01:22" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-18 01:22</span>
          <span class="news-item-title">阿斯顿维拉最新消息：威尔士亲王表示“英超联赛的财务规则不符合其目的”</span>
          <span class="news-item-title-en">Aston Villa latest: 'PL financial rules not fit for purpose,' says Prince of Wales</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cvn0ddp7wpx4o/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zonghe" data-summary="该名女孩是梁杰财在纽约市地铁被殴打致死案件中被起诉的三名青少年之一。" data-title="梁杰财出殡前夕 纽约法官下令释放15岁女孩" data-date="12-18 22:11" data-source="BBC">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-18 22:11</span>
          <span class="news-item-title">梁杰财出殡前夕 纽约法官下令释放15岁女孩</span>
          <span class="news-value-point">💡 该名女孩是梁杰财在纽约市地铁被殴打致死案件中被起诉的三名青少年之一</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-18/10751419.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网武汉12月18日电 (武一力 汤倩玲 刘庆峰)记者从长江海事局获悉，受新一轮寒潮影响，截至18日19时，长江干线安庆、芜湖段因江面能见度不良实施临时交通管制，长江黄石、九江段协助实施临时交通组织。当前，客(汽)渡线停航共15条。" data-title="寒潮来袭 长江干线部分航段实施临时交通管制" data-date="12-18 22:02" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-18 22:02</span>
          <span class="news-item-title">寒潮来袭 长江干线部分航段实施临时交通管制</span>
          <span class="news-value-point">💡 中新网武汉12月18日电 (武一力 汤倩玲 刘庆峰)记者从长江海事局获悉，受新一轮寒潮影响，截至18日19时，长江干线安庆、芜湖段因江面能见度不…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-18/10751418.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网珠海12月18日电 (记者 蔡敏婕)广东珠海万山海洋开发试验区担杆镇外伶仃岛小石嘴沙滩修复工程近日通过验收并交付使用，退化岸线重新铺展为连片金色沙滩。" data-title="碧海银滩焕新 外伶仃岛小石嘴沙滩修复工程通过验收" data-date="12-18 22:02" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-18 22:02</span>
          <span class="news-item-title">碧海银滩焕新 外伶仃岛小石嘴沙滩修复工程通过验收</span>
          <span class="news-value-point">💡 中新网珠海12月18日电 (记者 蔡敏婕)广东珠海万山海洋开发试验区担杆镇外伶仃岛小石嘴沙滩修复工程近日通过验收并交付使用，退化岸线重新铺展为连…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/games/1058487/hollow-knight-silksong-sea-of-sorrow-review" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Hollow Knight: Silksong was already a vast game before its new, free Sea of Sorrow expansion was released last week. With Silksong, developer Team Cherry constructed an intricately crafted world using color, sound, platforming, and combat. Each area felt distinct from the rest, whether it was a town covered in bells or a gross green […]" data-title="Silksong’s first expansion feels like a grand pirate adventure" data-date="12-18 22:00" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-18 22:00</span>
          <span class="news-item-title">Silksong’s first expansion feels like a grand pirate adventure</span>
          <span class="news-value-point">💡 Hollow Knight: Silksong was already a vast game before its new, free Sea…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-18/10751412.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网杭州12月18日电 (钱晨菲)18日，杭州市公安局召开新闻发布会，该局临安区分局成功打掉一个涉案6人的非法持枪团伙，在现场及后续搜查中，共起获气枪5支、铅弹200余发。" data-title="杭州临安警方打掉一非法持枪团伙 共起获气枪5支" data-date="12-18 21:56" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-18 21:56</span>
          <span class="news-item-title">杭州临安警方打掉一非法持枪团伙 共起获气枪5支</span>
          <span class="news-value-point">💡 中新网杭州12月18日电 (钱晨菲)18日，杭州市公安局召开新闻发布会，该局临安区分局成功打掉一个涉案6人的非法持枪团伙，在现场及后续搜查中，共…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-18/10751398.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网上海12月18日电(记者 陈静)记者18日在“媒体走基层——创新数智化应用，提升生态环境现代化治理水平”主题宣传活动中了解到，上海构建了“生态大脑”，包括一库、一屏、一中心，即：统一监管对象库、美丽上海数字生态智慧屏和统一任务调度运行中心。" data-title="探访上海 “生态大脑” ：生态环境质量“实时可视、趋势可判、问题可找”" data-date="12-18 21:50" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-18 21:50</span>
          <span class="news-item-title">探访上海 “生态大脑” ：生态环境质量“实时可视、趋势可判、问题可找”</span>
          <span class="news-value-point">💡 中新网上海12月18日电(记者 陈静)记者18日在“媒体走基层——创新数智化应用，提升生态环境现代化治理水平”主题宣传活动中了解到，上海构建了“…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-18/10751399.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网12月18日电 据@国家海洋预报台 微博消息，据中国地震台网正式测定，2026年12月18日20时54分(北京时间)，千岛群岛海域(43.70°N,147.75°E)发生7.0级地震，震源深度为80千米。自然资源部海啸预警中心根据初步地震参数判断，地震可能会在震源周围引发局地海啸，但不会对我国沿岸造成影响。自然资源部海啸预警中心将继续跟踪分析地震和海啸监测数据，并及时发布信息。" data-title="千岛群岛发生7.0级地震 国家海洋预报台：不会对我国沿岸造成影响" data-date="12-18 21:48" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-18 21:48</span>
          <span class="news-item-title">千岛群岛发生7.0级地震 国家海洋预报台：不会对我国沿岸造成影响</span>
          <span class="news-value-point">💡 中新网12月18日电 据@国家海洋预报台 微博消息，据中国地震台网正式测定，2026年12月18日20时54分(北京时间)，千岛群岛海域(43.…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-18/10751393.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网海口12月18日电 (曹旭帆)海南全岛封关运作满一周年之际，海南交通运输高质量发展媒体采访活动近日举行，采访团沿水、陆、空三线调研，直观感受海南综合立体交通建设成效。" data-title="封关运作一周年 海南织密立体交通网畅通开放通道" data-date="12-18 21:48" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-18 21:48</span>
          <span class="news-item-title">封关运作一周年 海南织密立体交通网畅通开放通道</span>
          <span class="news-value-point">💡 中新网海口12月18日电 (曹旭帆)海南全岛封关运作满一周年之际，海南交通运输高质量发展媒体采访活动近日举行，采访团沿水、陆、空三线调研，直观感…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-18/10751389.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网北京12月18日电 (记者 陈杭)北京市东城区将科学应对学龄人口变动，将学位保障作为重大民生举措狠抓推进落实，计划2027年实现新增中学学位5100个。加快推进五中东师校区、171中学革新里校区等重点改扩建项目，优化教育空间资源配置。" data-title="北京东城拟2027年新增中学学位5100个 优化教育空间资源配置" data-date="12-18 21:46" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-18 21:46</span>
          <span class="news-item-title">北京东城拟2027年新增中学学位5100个 优化教育空间资源配置</span>
          <span class="news-value-point">💡 中新网北京12月18日电 (记者 陈杭)北京市东城区将科学应对学龄人口变动，将学位保障作为重大民生举措狠抓推进落实，计划2027年实现新增中学学…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-18/10751330.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="人民论坛网评 | “丰收账”里话振兴" data-title="“丰收账”里话振兴" data-date="12-18 21:46" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-18 21:46</span>
          <span class="news-item-title">“丰收账”里话振兴</span>
          <span class="news-value-point">💡 人民论坛网评 | “丰收账”里话振兴</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-18/10751323.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="甘肃会宁地震发生后，一碗热气腾腾的新疆抓饭，在安置点里传递着跨越山海的民族温情。来自新疆的爱心人士阿里木江·哈力克，跨越两千多公里奔赴灾区，召集伙伴，带着食材，为受灾群众送上一口热乎饭菜。" data-title="陶冶Vlog：一锅新疆抓饭 盛满四面八方的爱" data-date="12-18 21:44" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-18 21:44</span>
          <span class="news-item-title">陶冶Vlog：一锅新疆抓饭 盛满四面八方的爱</span>
          <span class="news-value-point">💡 甘肃会宁地震发生后，一碗热气腾腾的新疆抓饭，在安置点里传递着跨越山海的民族温情</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-18/10751363.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网西安12月18日电 (记者 党田野)“跨越山河·遇见陕西”——“同心杯”征文及短视频大赛颁奖会18日在西安举办。来自港澳台海外社团负责人、评审专家、境外获奖代表等各界代表共400余人参加颁奖会。" data-title="“跨越山河·遇见陕西”——“同心杯”征文及短视频大赛颁奖会在西安举办" data-date="12-18 21:38" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-18 21:38</span>
          <span class="news-item-title">“跨越山河·遇见陕西”——“同心杯”征文及短视频大赛颁奖会在西安举办</span>
          <span class="news-value-point">💡 中新网西安12月18日电 (记者 党田野)“跨越山河·遇见陕西”——“同心杯”征文及短视频大赛颁奖会18日在西安举办</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-18/10751382.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="新华社快讯：中国地震台网正式测定：12月18日20时54分，在千岛群岛(北纬43.70度，东经147.75度)发生7.0级地震，震源深度80公里。" data-title="千岛群岛发生7.0级地震" data-date="12-18 21:33" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-18 21:33</span>
          <span class="news-item-title">千岛群岛发生7.0级地震</span>
          <span class="news-value-point">💡 新华社快讯：中国地震台网正式测定：12月18日20时54分，在千岛群岛(北纬43.70度，东经147.75度)发生7.0级地震，震源深度80公里</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/044/321.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 18 日消息，张雪机车创始人张雪 12 月 17 日晚更新社媒，他透露欧洲好几个赛车强国的优秀车队都选择了张雪机车作为明年的赛车。张雪在视频中表示，现在欧洲好几个赛车强国的优秀车队，都选择张雪机车作为明年的赛车，曼岛 TT 赛事也有车队选用张雪机车。我们赢了以后，欧美人原本确实很高傲，现在他们也会服。张雪还强调，只要证明了自己的实力，欧美也会认可我们、选择我们。IT之家注意到，2026 世界超级摩托车锦标赛（WSBK） 10 月 18 日在西班牙站迎来赛季收官日，中国摩托车制造商“张雪机车”车手瓦伦丁 · 德比斯以该组别年度车手亚军的成绩结束本赛季征程，“张雪机车”锁定制造商积分榜年度季军。国际摩托车运动联合会（FIM）和世界超级摩托车锦标赛（WorldSBK）于 10" data-title="张雪：明年欧洲多个赛车强国的优秀车队，都选择张雪机车作为赛车" data-date="12-18 21:28" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-18 21:28</span>
          <span class="news-item-title">张雪：明年欧洲多个赛车强国的优秀车队，都选择张雪机车作为赛车</span>
          <span class="news-value-point">💡 IT之家 12 月 18 日消息，张雪机车创始人张雪 12 月 17 日晚更新社媒，他透露欧洲好几个赛车强国的优秀车队都选择了张雪机车作为明年的…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/044/320.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 18 日消息，2026 和平精英刺激杯总决赛暨年度荣誉颁发盛典于今日 14 时正式开票。开票后，部分用户在购票过程中遇到异常提示，页面显示需要满足游戏等级及活跃度要求才能购票。对此，PEL 和平精英职业联赛联盟发布说明称，经核查，上述提示是由于同一时间购票人数较多、游戏接口繁忙所致。票务平台在接口请求失败后，返回了错误的提示文本。PEL 表示，本次购票不设任何游戏等级、活跃度等限制，所有用户完成游戏账号绑定后，均可按照票务平台流程正常购票。对于此次异常提示给用户带来的困扰，PEL 和平精英职业联赛联盟表示歉意，并感谢用户的支持与理解。IT之家注：PEL 即和平精英职业联赛（Peacekeeper Elite League）。" data-title="PEL 回应《和平精英》刺激杯开票异常：系游戏接口繁忙所致，完成游戏账号绑定即可正常购票" data-date="12-18 21:27" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-18 21:27</span>
          <span class="news-item-title">PEL 回应《和平精英》刺激杯开票异常：系游戏接口繁忙所致，完成游戏账号绑定即可正常购票</span>
          <span class="news-value-point">💡 IT之家 12 月 18 日消息，2026 和平精英刺激杯总决赛暨年度荣誉颁发盛典于今日 14 时正式开票</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-18 22:13（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
