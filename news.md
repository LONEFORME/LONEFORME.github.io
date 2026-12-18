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
      <span>2026-12-18 15:26 抓取更新</span>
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
        <span class="channel-count">55</span>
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
        <span class="channel-count">10</span>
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
  <div class="ov-item"><span class="ov-num">55</span><span class="ov-label">今日动态</span></div>
  <div class="ov-item"><span class="ov-num">8</span><span class="ov-label">独立信源</span></div>
  <div class="ov-item"><span class="ov-num">4</span><span class="ov-label">覆盖频道</span></div>
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×21 · 天空体育×13</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.bbc.com/zhongwen/articles/cm2kllw0702eo/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="shizheng" data-summary="美国国会通过法案，禁止中国汽车进口与销售至2042年，以保护本土车厂。法案送交给特朗普决定是否签署生效。" data-title="美国国会通过法案禁售中国汽车至2042年" data-date="12-18 15:24" data-source="BBC">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-bbc">🇬🇧 BBC</span>
        <span class="hero-featured-date">🕒 12-18 15:24</span>
      </div>
      <h2 class="hero-featured-title">美国国会通过法案禁售中国汽车至2042年</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.ithome.com/1/044/049.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 18 日消息，思特威昨日宣布，截至 2026 年第四季度，思特威车载 CIS（IT之家注：CMOS 图像传感器）累计出货量正式突破 1 亿颗。思特威（上海）电子科技股份有限公司 SmartSens Technology 是一家从事 CMOS 图像传感器芯片产品研发、设计和销售的企业，总部设立于上海。官方表示，思特威车载（AT）系列已形成 1MP 至 8.3MP 分辨率的完整车规 CIS 矩阵，符合 AEC-Q100、ISO 26262 ASIL-B 功能安全、ISO 21434 网络安全等车规级标准，适用于 ADAS 前视、360° 环视、侧视、后视、电子后视镜 E-Mirror 及舱内 DMS / OMS 等多种车载视觉应用场景，部分产品实现全流程国产化。据介绍，目前，" data-title="思特威车载 CMOS 图像传感器累计出货量突破 1 亿颗，部分产品实现全流程国产化" data-date="12-18 15:21" data-source="IT之家">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-cn">🇨🇳 IT之家</span>
      </div>
      <p class="hero-sub-title">思特威车载 CMOS 图像传感器累计出货量突破 1 亿颗，部分产品实现全流程国产化</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/football/news/12040/13625170/man-utd-transfer-news-former-inter-milan-chief-piero-ausilio-among-names-considered-for-sporting-director-role-paper-talk" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="The top stories and transfer rumours from Friday&#39;s newspapers..." data-title="Papers: Man Utd consider ex-Inter chief Ausilio for sporting director role" data-date="12-18 07:52" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">Papers: Man Utd consider ex-Inter chief Ausilio for sporting director role</p>
    </a>
    <a class="hero-sub-card" href="https://www.ithome.com/1/044/050.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 18 日消息，国家邮政局今日公布 2026 年 1-11 月邮政行业运行情况，IT之家整理如下：1—11 月，邮政行业业务收入（不包括邮政储蓄银行直接营业收入）累计完成 17155.3 亿元，同比增长 5.1%。其中，快递业务收入累计完成 14406.4 亿元，同比增长 6.3%。1—11 月，邮政行业寄递业务量累计完成 2026.3 亿件，同比增长 3.0%。其中, 快递业务量累计完成 1869.9 亿件，同比增长 3.5%。11 月份，邮政行业业务收入完成 1669.6 亿元，同比增长 2.6%。其中，快递业务收入完成 1424.9 亿元，同比增长 3.5%。11 月份，邮政行业寄递业务量完成 196.0 亿件，同比增长 0.5%。其中, 快递业务量完成 181.7" data-title="我国已建成世界上规模最大的寄递物流网络：前 11 个月业务量突破 2000 亿件，同比增长 3.0%" data-date="12-18 15:22" data-source="IT之家">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-cn">🇨🇳 IT之家</span>
      </div>
      <p class="hero-sub-title">我国已建成世界上规模最大的寄递物流网络：前 11 个月业务量突破 2000 亿件，同比增长 3.0%</p>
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
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-18/10750994.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网重庆12月18日电 (景诗雁)“科技之星 光耀巴渝——重庆历史名人之院士科技报国展”18日在重庆大学开幕。" data-title="重庆历史名人之院士科技报国展在重庆开幕" data-date="12-18 15:04" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-18 15:04</span>
          <span class="news-item-title">重庆历史名人之院士科技报国展在重庆开幕</span>
          <span class="news-value-point">💡 中新网重庆12月18日电 (景诗雁)“科技之星 光耀巴渝——重庆历史名人之院士科技报国展”18日在重庆大学开幕</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-18/10750987.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月18日电 (记者 张素)记者从中国最高人民法院获悉，18日，江苏省常熟市人民法院、安徽省濉溪县人民法院、福建省晋江市人民法院、广东省信宜市人民法院、广西壮族自治区平乐县人民法院对5件黑恶犯罪案件一审公开宣判，对5个黑恶犯罪组织、65名被告人依法判处有期徒刑二十四年至六个月不等的刑罚。" data-title="中国法院宣判5件涉黑恶案件 65名被告人获刑" data-date="12-18 15:00" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-18 15:00</span>
          <span class="news-item-title">中国法院宣判5件涉黑恶案件 65名被告人获刑</span>
          <span class="news-value-point">💡 中新社北京12月18日电 (记者 张素)记者从中国最高人民法院获悉，18日，江苏省常熟市人民法院、安徽省濉溪县人民法院、福建省晋江市人民法院、广…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-18/10750980.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="今天(12月18日)11时03分，智神星一号火箭垂直起降回收技术验证箭“火鸟六号”圆满完成垂直起降回收飞行试验，为智神星一号后续开展入轨回收、复用奠定了坚实基础。" data-title="我国又一型重复使用火箭完成垂直起降技术验证" data-date="12-18 14:48" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-18 14:48</span>
          <span class="news-item-title">我国又一型重复使用火箭完成垂直起降技术验证</span>
          <span class="news-value-point">💡 今天(12月18日)11时03分，智神星一号火箭垂直起降回收技术验证箭“火鸟六号”圆满完成垂直起降回收飞行试验，为智神星一号后续开展入轨回收、复…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-18/10750954.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网莆田12月18日电 题：湄洲妈祖巡安泰国，巡的是什么？" data-title="湄洲妈祖巡安泰国，巡的是什么？" data-date="12-18 14:47" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-18 14:47</span>
          <span class="news-item-title">湄洲妈祖巡安泰国，巡的是什么？</span>
          <span class="news-value-point">💡 中新网莆田12月18日电 题：湄洲妈祖巡安泰国，巡的是什么</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-18/10750968.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月18日电 (记者 曾玥)记者18日从清华大学获悉，北京时间12月17日晚，英国物理学会《物理世界》公布2026年度突破奖评选结果。清华大学物理系副教授丁世谦领衔的中国团队与德国联邦物理技术研究院埃克哈德·佩克(Ekkehard Peik)、奥地利维也纳工业大学托尔斯滕·舒姆(Thorsten Schumm)领衔的欧洲团队，因各自独立研制出核光钟，共同获得该奖项。" data-title="中国团队获英国物理学会《物理世界》2026年度突破奖" data-date="12-18 14:40" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-18 14:40</span>
          <span class="news-item-title">中国团队获英国物理学会《物理世界》2026年度突破奖</span>
          <span class="news-value-point">💡 中新社北京12月18日电 (记者 曾玥)记者18日从清华大学获悉，北京时间12月17日晚，英国物理学会《物理世界》公布2026年度突破奖评选结果</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-18/10750961.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月18日电 综合报道，当地时间18日中午，部分日本民众在东京首相官邸前举行抗议集会，反对修订“安保三文件”。" data-title="日本民众在首相官邸前举行抗议集会 反对修订“安保三文件”" data-date="12-18 14:21" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-18 14:21</span>
          <span class="news-item-title">日本民众在首相官邸前举行抗议集会 反对修订“安保三文件”</span>
          <span class="news-value-point">💡 中新网12月18日电 综合报道，当地时间18日中午，部分日本民众在东京首相官邸前举行抗议集会，反对修订“安保三文件”</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-18/10750917.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月18日电 贝尔格莱德消息：塞尔维亚前总统亚历山大·武契奇当地时间17日重新当选塞尔维亚前进党主席。武契奇在当选后感谢党内支持，并表示将推动党内改革。" data-title="武契奇重新当选塞尔维亚前进党主席" data-date="12-18 13:41" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-18 13:41</span>
          <span class="news-item-title">武契奇重新当选塞尔维亚前进党主席</span>
          <span class="news-value-point">💡 中新社北京12月18日电 贝尔格莱德消息：塞尔维亚前总统亚历山大·武契奇当地时间17日重新当选塞尔维亚前进党主席</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-18/10750929.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月18日电 综合外媒报道，当地时间17日，遭美国强行控制的委内瑞拉总统马杜罗及其妻子弗洛雷斯在美国纽约曼哈顿联邦法院出庭。" data-title="马杜罗夫妇在美国再出庭：身穿囚服，通过西班牙语翻译跟进庭审" data-date="12-18 13:14" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-18 13:14</span>
          <span class="news-item-title">马杜罗夫妇在美国再出庭：身穿囚服，通过西班牙语翻译跟进庭审</span>
          <span class="news-value-point">💡 中新网12月18日电 综合外媒报道，当地时间17日，遭美国强行控制的委内瑞拉总统马杜罗及其妻子弗洛雷斯在美国纽约曼哈顿联邦法院出庭</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-18/10750840.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="意大利国际社会科学自由大学国际与战略研究中心成员伊万·卡尔迪洛在接受新华社专访时表示，中国的重要贡献在于不仅将科创人才交流和培养纳入国际议程，还通过设立新项目助力发展中国家提升自主科创能力。" data-title="意大利学者：中国助力发展中国家提升自主科创能力" data-date="12-18 13:13" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-18 13:13</span>
          <span class="news-item-title">意大利学者：中国助力发展中国家提升自主科创能力</span>
          <span class="news-value-point">💡 意大利国际社会科学自由大学国际与战略研究中心成员伊万·卡尔迪洛在接受新华社专访时表示，中国的重要贡献在于不仅将科创人才交流和培养纳入国际议程，还…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/17/us/politics/trump-turning-point-epstein.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="The first day of the annual convention was supposed to focus on uniting Republicans, but it unfolded as President Trump fought with his own party over the Epstein files." data-title="Conservatives at Turning Point Gathering Say They are Disappointed with Trump" data-date="12-18 12:44" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-18 12:44</span>
          <span class="news-item-title">Conservatives at Turning Point Gathering Say They are Disappointed with Trump</span>
          <span class="news-value-point">💡 The first day of the annual convention was supposed to focus on uniting …</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-18/10750867.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="新华社东京12月17日电(记者李子越#8195;杨智翔)17日晚，由日本学者、和平运动人士及媒体人士等组成的民间团体“和平构想建言会议”在东京举行记者会，发布和平构想建议，反对日本政府通过修订“安保三文件”进一步推动军备扩张。" data-title="日本民间团体反对政府修订“安保三文件”扩张军备" data-date="12-18 11:41" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-18 11:41</span>
          <span class="news-item-title">日本民间团体反对政府修订“安保三文件”扩张军备</span>
          <span class="news-value-point">💡 新华社东京12月17日电(记者李子越#8195;杨智翔)17日晚，由日本学者、和平运动人士及媒体人士等组成的民间团体“和平构想建言会议”在东京举…</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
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
        <a class="news-item" href="https://www.theverge.com/ai-artificial-intelligence/1058774/meta-ai-data-center-baaja-permitting-law" target="_blank" rel="noopener" data-cat="keji" data-summary="To power Meta&#39;s planned data center in rural Louisiana, local utility Entergy wants to build seven new gas-fired power plants. It&#39;s an egregious example of how energy-hungry AI could saddle nearby residents with higher electricity bills when utilities try to recoup the costs of building new infrastructure. The Louisiana Public Service Commission (L" data-title="Meta’s massive AI data center is putting Congress’ new permitting law to the test" data-date="12-18 10:01" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-18 10:01</span>
          <span class="news-item-title">Meta’s massive AI data center is putting Congress’ new permitting law to the test</span>
          <span class="news-value-point">💡 To power Meta's planned data center in rural Louisiana, local utility En…</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/17/thinking-machines-launches-its-real-time-ai-model-in-limited-preview-about-seven-months-after-first-showing-it/" target="_blank" rel="noopener" data-cat="keji" data-summary="After a bumpy year, Murati&#39;s Thinking Machines delivered a small but real win -- the real-time AI model it said was coming." data-title="Thinking Machines launches its real-time AI model in limited preview, about seven months after first showing it" data-date="12-18 09:32" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-18 09:32</span>
          <span class="news-item-title">Thinking Machines launches its real-time AI model in limited preview, about seven months after first showing it</span>
          <span class="news-value-point">💡 After a bumpy year, Murati's Thinking Machines delivered a small but rea…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/17/business/economy/lutnick-nvidia-testimony-congress.html" target="_blank" rel="noopener" data-cat="keji" data-summary="Commerce Secretary Howard Lutnick faced a grilling from the Senate on Thursday over his treatment of Nvidia and technology sales his department oversees." data-title="Senators Skewer Howard Lutnick on Nvidia, Chips and China" data-date="12-18 07:09" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-18 07:09</span>
          <span class="news-item-title">Senators Skewer Howard Lutnick on Nvidia, Chips and China</span>
          <span class="news-value-point">💡 Commerce Secretary Howard Lutnick faced a grilling from the Senate on Th…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/policy/1058656/commerce-secretary-howard-lutnick-senate-hearing" target="_blank" rel="noopener" data-cat="keji" data-summary="Commerce Secretary Howard Lutnick confronted a skeptical - and often openly contemptuous - bipartisan panel of senators with &quot;LFG&quot; energy. But over three hours, his attempt to redirect blame for the suspected smuggling of advanced Nvidia chips into China mostly fell flat. Senators on both sides of the aisle questioned his fitness for the job, […]" data-title="Congress found a guy they’re madder at than Jensen Huang" data-date="12-18 05:56" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-18 05:56</span>
          <span class="news-item-title">Congress found a guy they’re madder at than Jensen Huang</span>
          <span class="news-value-point">💡 Commerce Secretary Howard Lutnick confronted a skeptical - and often ope…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/17/technology/howard-lutnick-megaspeed-nvidia-testimony-takeaways.html" target="_blank" rel="noopener" data-cat="keji" data-summary="The commerce secretary sought to deflect blame during bipartisan questioning and said he believed Alice Huang, the former Megaspeed executive who had an affair with Nvidia’s chief executive, would soon be indicted." data-title="Takeaways From Lutnick’s Senate Testimony on Nvidia and Megaspeed" data-date="12-18 05:24" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-18 05:24</span>
          <span class="news-item-title">Takeaways From Lutnick’s Senate Testimony on Nvidia and Megaspeed</span>
          <span class="news-value-point">💡 The commerce secretary sought to deflect blame during bipartisan questio…</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/17/lutnick-stands-by-embattled-nvidia-ceo-jensen-huang/" target="_blank" rel="noopener" data-cat="keji" data-summary="&quot;You realize how crazy this is,&quot; one Senator told Commerce Secretary Howard Lutnick, after Lutnick said that he knows of no way in which Nvidia Jensen Huang put national security at risk." data-title="Lutnick stands by embattled Nvidia CEO Jensen Huang" data-date="12-18 04:52" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-18 04:52</span>
          <span class="news-item-title">Lutnick stands by embattled Nvidia CEO Jensen Huang</span>
          <span class="news-value-point">💡 "You realize how crazy this is," one Senator told Commerce Secretary How…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/policy/lutnick-says-smuggled-nvidia-chips-went-from-dell-and-supermicro-to-china-commerce-secretary-tells-senators-that-chips-likely-did-not-go-directly-from-nvidia-to-megaspeed" target="_blank" rel="noopener" data-cat="keji" data-summary="He also partially put the blame of export control failures to other members of the Trump administration." data-title="Lutnick says smuggled Nvidia chips went from Dell and Supermicro to China" data-date="12-18 04:30" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-18 04:30</span>
          <span class="news-item-title">Lutnick says smuggled Nvidia chips went from Dell and Supermicro to China</span>
          <span class="news-value-point">💡 He also partially put the blame of export control failures to other memb…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/semiconductors/micron-announces-usd25-billion-hbm-packaging-facility-in-new-york-state-site-expected-to-begin-production-in-2031-create-18-000-jobs" target="_blank" rel="noopener" data-cat="keji" data-summary="This site is located less than 50 miles from the $100 billion &#39;megafab&#39; Micron is building in Clay, New York." data-title="Micron announces $25 billion HBM packaging facility in New York state" data-date="12-18 04:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-18 04:00</span>
          <span class="news-item-title">Micron announces $25 billion HBM packaging facility in New York state</span>
          <span class="news-value-point">💡 This site is located less than 50 miles from the $100 billion 'megafab' …</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/17/lutnick-says-he-will-require-tech-to-brick-chips-and-gpus-smuggled-into-china/" target="_blank" rel="noopener" data-cat="keji" data-summary="Lutnick wants to require chip makers to add software to export-controlled chips that would make the chips unusable if they wound up in banned locations." data-title="Lutnick says he will require tech to ‘brick’ chips and GPUs smuggled into China" data-date="12-18 03:55" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-18 03:55</span>
          <span class="news-item-title">Lutnick says he will require tech to ‘brick’ chips and GPUs smuggled into China</span>
          <span class="news-value-point">💡 Lutnick wants to require chip makers to add software to export-controlle…</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/17/mistral-takes-aim-at-chinas-open-ai-dominance-with-two-new-models/" target="_blank" rel="noopener" data-cat="keji" data-summary="French AI startup Mistral has released two smaller, highly capable open-weight models that rival Chinese competitors on performance and efficiency, as it sets its sights on leading the AI frontier." data-title="Mistral takes aim at China’s open AI dominance with two new models" data-date="12-18 02:29" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-18 02:29</span>
          <span class="news-item-title">Mistral takes aim at China’s open AI dominance with two new models</span>
          <span class="news-value-point">💡 French AI startup Mistral has released two smaller, highly capable open-…</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/17/nvidias-board-told-to-testify-publicly-about-chip-smuggling-next-year/" target="_blank" rel="noopener" data-cat="keji" data-summary="Exasperated lawmakers want more answers about Nvidia&#39;s role in alleged AI chip smuggling to China." data-title="Nvidia’s board told to testify publicly about chip smuggling next year" data-date="12-18 01:42" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-18 01:42</span>
          <span class="news-item-title">Nvidia’s board told to testify publicly about chip smuggling next year</span>
          <span class="news-value-point">💡 Exasperated lawmakers want more answers about Nvidia's role in alleged A…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/17/technology/alice-huang-kang-wei-indictments-nvidia-lutnick.html" target="_blank" rel="noopener" data-cat="keji" data-summary="During a Senate hearing, the commerce department secretary said that the Justice Department would soon indict the woman at the center of a scandal embroiling Nvidia as well as her associate." data-title="Lutnick Says Indictment Coming for Alice Huang Over Nvidia Scandal" data-date="12-18 01:20" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-18 01:20</span>
          <span class="news-item-title">Lutnick Says Indictment Coming for Alice Huang Over Nvidia Scandal</span>
          <span class="news-value-point">💡 During a Senate hearing, the commerce department secretary said that the…</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">10 条</span>
    </div>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13625170/man-utd-transfer-news-former-inter-milan-chief-piero-ausilio-among-names-considered-for-sporting-director-role-paper-talk" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="The top stories and transfer rumours from Friday&#39;s newspapers..." data-title="Papers: Man Utd consider ex-Inter chief Ausilio for sporting director role" data-date="12-18 07:52" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-18 07:52</span>
          <span class="news-item-title">Papers: Man Utd consider ex-Inter chief Ausilio for sporting director role</span>
          <span class="news-value-point">💡 The top stories and transfer rumours from Friday's newspapers...</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13624995/carabao-cup-semi-final-draw-everton-play-man-city-liverpool-draw-crystal-palace-in-last-four" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="An all-Merseyside Carabao Cup final is possible after Everton and Liverpool were kept apart in the semi-final draw." data-title="Carabao Cup semis confirmed with a possible Merseyside derby final!" data-date="12-18 06:21" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-18 06:21</span>
          <span class="news-item-title">Carabao Cup semis confirmed with a possible Merseyside derby final!</span>
          <span class="news-value-point">💡 An all-Merseyside Carabao Cup final is possible after Everton and Liverp…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13624811/bruno-fernandes-sums-up-man-utds-shooting-problem-as-ben-whites-overlaps-unlock-arsenals-attack-the-radar" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Fernandes sums up Man Utd&#39;s shot problem as White unlocks Arsenal" data-title="Fernandes sums up Man Utd&#39;s shot problem as White unlocks Arsenal" data-date="12-18 01:25" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-18 01:25</span>
          <span class="news-item-title">Fernandes sums up Man Utd's shot problem as White unlocks Arsenal</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13624811/bruno-fernandes-sums-up-man-utds-shooting-problem-as-ben-whites-overlaps-unlock-arsenals-attack-the-radar" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Fernandes sums up Man Utd&#39;s shot problem as White unlocks Arsenal" data-title="Fernandes sums up Man Utd&#39;s shot problem as White unlocks Arsenal" data-date="12-18 01:25" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-18 01:25</span>
          <span class="news-item-title">Fernandes sums up Man Utd's shot problem as White unlocks Arsenal</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13025491/aston-villa-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Aston Villa latest: &#39;PL financial rules not fit for purpose,&#39; says Prince of Wales" data-title="Aston Villa latest: &#39;PL financial rules not fit for purpose,&#39; says Prince of Wales" data-date="12-18 01:22" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-18 01:22</span>
          <span class="news-item-title">Aston Villa latest: 'PL financial rules not fit for purpose,' says Prince of Wales</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13625004/destiny-udogie-two-men-charged-after-tottenham-and-italy-star-threatened-with-gun-by-football-agent" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Two men have been charged after Tottenham Hotspur defender Destiny Udogie was allegedly threatened with a gun by a football agent." data-title="Two charged after Spurs&#39; Udogie &#39;threatened with gun by football agent&#39;" data-date="12-18 01:12" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-18 01:12</span>
          <span class="news-item-title">Two charged after Spurs' Udogie 'threatened with gun by football agent'</span>
          <span class="news-value-point">💡 Two men have been charged after Tottenham Hotspur defender Destiny Udogi…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13625004/destiny-udogie-two-men-charged-after-tottenham-and-italy-star-threatened-with-gun-by-football-agent" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Two men have been charged after Tottenham Hotspur defender Destiny Udogie was allegedly threatened with a gun by a football agent." data-title="Two charged after Spurs&#39; Udogie threatened with gun by football agent" data-date="12-18 01:12" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-18 01:12</span>
          <span class="news-item-title">Two charged after Spurs' Udogie threatened with gun by football agent</span>
          <span class="news-value-point">💡 Two men have been charged after Tottenham Hotspur defender Destiny Udogi…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13624917/chelsea-transfer-news-xabi-alonso-insists-the-blues-do-not-need-a-new-striker-in-january-and-he-does-not-regret-letting-nicolas-jackson-leave" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Chelsea manager Xabi Alonso has said he does not regret selling Nicolas Jackson to Aston Villa last summer - and is adamant that he does not need to sign a striker in January despite injury issues up front." data-title="Alonso: Chelsea don&#39;t need a new striker - and I don&#39;t regret selling Jackson" data-date="12-17 22:14" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-17 22:14</span>
          <span class="news-item-title">Alonso: Chelsea don't need a new striker - and I don't regret selling Jackson</span>
          <span class="news-value-point">💡 Chelsea manager Xabi Alonso has said he does not regret selling Nicolas …</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13624095/premier-league-predictions-jones-knows-best-bets-liverpool-vs-tottenham-arsenal-vs-manchester-united-and-more" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="我们的顶级投注顾问刘易斯·琼斯（又名Jones Knows）提供他对英超联赛的分析和投注见解。" data-title="PL Predictions: How will your team fare this weekend?" data-date="12-17 22:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-17 22:00</span>
          <span class="news-item-title">PL预测：您的团队本周末的表现如何？</span>
          <span class="news-item-title-en">PL Predictions: How will your team fare this weekend?</span>
          <span class="news-value-point">💡 我们的顶级投注顾问刘易斯·琼斯（又名Jones Knows）提供他对英超联赛的分析和投注见解</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13624095/premier-league-predictions-jones-knows-best-bets-liverpool-vs-tottenham-arsenal-vs-manchester-united-and-more" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="我们的顶级投注顾问刘易斯·琼斯（又名Jones Knows）提供他对英超联赛的分析和投注见解。" data-title="PL Predictions: How will your team fare this weekend?" data-date="12-17 22:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-17 22:00</span>
          <span class="news-item-title">PL预测：您的团队本周末的表现如何？</span>
          <span class="news-item-title-en">PL Predictions: How will your team fare this weekend?</span>
          <span class="news-value-point">💡 我们的顶级投注顾问刘易斯·琼斯（又名Jones Knows）提供他对英超联赛的分析和投注见解</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.ithome.com/1/044/050.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 18 日消息，国家邮政局今日公布 2026 年 1-11 月邮政行业运行情况，IT之家整理如下：1—11 月，邮政行业业务收入（不包括邮政储蓄银行直接营业收入）累计完成 17155.3 亿元，同比增长 5.1%。其中，快递业务收入累计完成 14406.4 亿元，同比增长 6.3%。1—11 月，邮政行业寄递业务量累计完成 2026.3 亿件，同比增长 3.0%。其中, 快递业务量累计完成 1869.9 亿件，同比增长 3.5%。11 月份，邮政行业业务收入完成 1669.6 亿元，同比增长 2.6%。其中，快递业务收入完成 1424.9 亿元，同比增长 3.5%。11 月份，邮政行业寄递业务量完成 196.0 亿件，同比增长 0.5%。其中, 快递业务量完成 181.7" data-title="我国已建成世界上规模最大的寄递物流网络：前 11 个月业务量突破 2000 亿件，同比增长 3.0%" data-date="12-18 15:22" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-18 15:22</span>
          <span class="news-item-title">我国已建成世界上规模最大的寄递物流网络：前 11 个月业务量突破 2000 亿件，同比增长 3.0%</span>
          <span class="news-value-point">💡 IT之家 12 月 18 日消息，国家邮政局今日公布 2026 年 1-11 月邮政行业运行情况，IT之家整理如下：1—11 月，邮政行业业务收…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/044/046.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 18 日消息，@数码闲聊站 分享了截至 12 月 18 日华为“阔家族”的 sell in 出货量：Pura X View 阔直板上市 100 天，出货量突破 200 万台；Pura X Max 大阔折、Pura X 小阔折两款手机，累计出货量约为 360 万台。华为 Pura X View 于 9 月 9 日开启首销，搭载麒麟 9030S 处理器，售价 5999 元起。其核心亮点就是这块比例为 16:9.5 的 6.39 英寸 2232 × 1320 分辨率屏幕，四等边黑边宽度均为 1.05mm，屏占比达 96.1%。华为 Pura X Max 于 4 月 25 日开售，全系搭载麒麟 9030 Pro 旗舰处理器、预装 HarmonyOS 系统，定价 10,999 元起" data-title="华为“阔家族”出货量曝光：Pura X View 阔直板上市百天破 200 万台，大小阔折叠累计约 360 万台" data-date="12-18 15:21" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-18 15:21</span>
          <span class="news-item-title">华为“阔家族”出货量曝光：Pura X View 阔直板上市百天破 200 万台，大小阔折叠累计约 360 万台</span>
          <span class="news-value-point">💡 IT之家 12 月 18 日消息，@数码闲聊站 分享了截至 12 月 18 日华为“阔家族”的 sell in 出货量：Pura X View …</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-18/10750999.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="职工医保个账资金，能买啥(政策问答·回应关切)" data-title="职工医保个账资金，能买啥" data-date="12-18 15:08" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-18 15:08</span>
          <span class="news-item-title">职工医保个账资金，能买啥</span>
          <span class="news-value-point">💡 职工医保个账资金，能买啥(政策问答·回应关切)</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/044/021.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 18 日消息，真我 realme 京东自营旗舰店发布《写给真我老朋友的一封信》，宣布真我 realme 京东自营旗舰店将于 2027 年 1 月 15 日 10:00 起闭店，届时停止商品销售、下单、活动报名、新增商品评价及视频直播等服务。为保障用户查询商品信息与办理售后的需要，店铺商品详情页与历史订单信息将保留至 2027 年 12 月 31 日。据IT之家此前报道，今年 7 月，OPPO 宣布子品牌全球产品策略变化，realme 新品将聚焦海外市场，在中国市场暂停产品更新。真我现有机型的后续销售、售后质保由 OPPO 官方团队全面接手。IT之家附相关内容如下：一、关于售后：三包责任不变，服务由 OPPO 承接您手中的真我手机，保修服务将由 OPPO 授权服务网点承接，" data-title="告别国内市场：真我 realme 京东自营旗舰店明年 1 月 15 日闭店，保修由 OPPO 承接" data-date="12-18 15:07" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-18 15:07</span>
          <span class="news-item-title">告别国内市场：真我 realme 京东自营旗舰店明年 1 月 15 日闭店，保修由 OPPO 承接</span>
          <span class="news-value-point">💡 IT之家 12 月 18 日消息，真我 realme 京东自营旗舰店发布《写给真我老朋友的一封信》，宣布真我 realme 京东自营旗舰店将于 …</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-18/10750982.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网成都12月18日电 (记者 安源)记者18日从成都大熊猫繁育研究基地获悉，北京时间12月18日7时4分，旅居法国博瓦勒动物园的大熊猫“欢黎黎”“圆嘟嘟”乘包机平安抵达成都双流国际机场。经随行兽医查验，两只大熊猫健康状况良好。完成海关相关手续后，它们已在兽医和饲养专家陪护下，转运至成都大熊猫繁育研究基地，开展为期至少1个月的隔离检疫。" data-title="旅法大熊猫“欢黎黎”“圆嘟嘟”平安回国" data-date="12-18 14:53" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-18 14:53</span>
          <span class="news-item-title">旅法大熊猫“欢黎黎”“圆嘟嘟”平安回国</span>
          <span class="news-value-point">💡 中新网成都12月18日电 (记者 安源)记者18日从成都大熊猫繁育研究基地获悉，北京时间12月18日7时4分，旅居法国博瓦勒动物园的大熊猫“欢黎…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-18/10750981.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网三门峡12月18日电 题：通往豫西塬上的农村公路：山货出，客留住" data-title="（乡村行·看振兴）通往豫西塬上的农村公路：山货出，客留住" data-date="12-18 14:52" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-18 14:52</span>
          <span class="news-item-title">（乡村行·看振兴）通往豫西塬上的农村公路：山货出，客留住</span>
          <span class="news-value-point">💡 中新网三门峡12月18日电 题：通往豫西塬上的农村公路：山货出，客留住</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-18/10750951.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网兰州12月18日电 (记者 冯志军)为有效防范震后动物疫情风险，减少二次灾害影响，连日来，甘肃省市县三级农业农村部门在会宁震区，开展预计持续十天的死亡畜禽无害化处理工作，从而为震区受灾民众集中精力开展灾后重建打下坚实基础。" data-title="甘肃会宁震区开展防返贫致贫监测和动物防疫" data-date="12-18 14:50" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-18 14:50</span>
          <span class="news-item-title">甘肃会宁震区开展防返贫致贫监测和动物防疫</span>
          <span class="news-value-point">💡 中新网兰州12月18日电 (记者 冯志军)为有效防范震后动物疫情风险，减少二次灾害影响，连日来，甘肃省市县三级农业农村部门在会宁震区，开展预计持…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-18/10750955.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网晋中12月18日电 题：太行山间 一座老矿区的“生态复绿”" data-title="太行山间 一座老矿区的“生态复绿”" data-date="12-18 14:49" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-18 14:49</span>
          <span class="news-item-title">太行山间 一座老矿区的“生态复绿”</span>
          <span class="news-value-point">💡 中新网晋中12月18日电 题：太行山间 一座老矿区的“生态复绿”</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-18/10750962.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网漳州12月18日电 (彭莉芳 张金川 陈悦)三个月前，许璟灵把两岁的孩子送进了离家不远的悦芽托育中心。自那之后，工作间隙点开手机，查看孩子在园动态、刷新专属家校群消息，成了她的日常。" data-title="福建漳州：托育进社区 “一老一小”皆有所依" data-date="12-18 14:44" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-18 14:44</span>
          <span class="news-item-title">福建漳州：托育进社区 “一老一小”皆有所依</span>
          <span class="news-value-point">💡 中新网漳州12月18日电 (彭莉芳 张金川 陈悦)三个月前，许璟灵把两岁的孩子送进了离家不远的悦芽托育中心</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-18/10750953.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网温州12月18日电(周健 杨昕 潘道阳)入冬后，东海海区气温持续走低，大黄鱼进入越冬管护关键窗口期。有着“中国生态大黄鱼之乡”美誉的浙江温州洞头区鹿西乡，在抓实防寒护渔、保障鱼群安稳越冬的同时，抢抓元旦、春节消费旺季，源源不断向市场输送高品质生态大黄鱼。" data-title="越冬管护正当时 浙江洞头大黄鱼蓄力“游向”旺季餐桌" data-date="12-18 14:44" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-18 14:44</span>
          <span class="news-item-title">越冬管护正当时 浙江洞头大黄鱼蓄力“游向”旺季餐桌</span>
          <span class="news-value-point">💡 中新网温州12月18日电(周健 杨昕 潘道阳)入冬后，东海海区气温持续走低，大黄鱼进入越冬管护关键窗口期</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/watch/video/13625180/san-francisco-49ers-los-angeles-chargers-week-15-nfl-highlights" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Highlights of the San Francisco 49ers against the Los Angeles Chargers from Week 15 of the NFL season." data-title="49ers @ Chargers" data-date="12-18 14:06" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-18 14:06</span>
          <span class="news-item-title">49ers @ Chargers</span>
          <span class="news-value-point">💡 Highlights of the San Francisco 49ers against the Los Angeles Chargers f…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/golf/news/12040/13625002/golfs-2026-awards-have-you-say-as-ryan-fox-joins-sky-sports-golf-podcast-team-to-debate-biggest-moments-of-the-year" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Golf has seen historic displays, comeback victories and some memorable storylines over the past 12 months, but what have the been the best moments of the year?" data-title="Fitzpatrick over Scheffler?! Have your say on golf&#39;s 2026 highlights" data-date="12-18 14:00" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-18 14:00</span>
          <span class="news-item-title">Fitzpatrick over Scheffler?! Have your say on golf's 2026 highlights</span>
          <span class="news-value-point">💡 Golf has seen historic displays, comeback victories and some memorable s…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/darts/news/12040/13625039/gerwyn-price-will-be-livid-after-shock-defeat-to-raymond-smith-at-the-world-darts-championship" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Sky Sports Darts&#39; Wayne Mardle says Gerwyn Price will be &quot;livid&quot; after his shock defeat to Raymond Smith in the first round of the World Championship." data-title="Mardle: Price will be &#39;livid&#39; after shock defeat to Smith" data-date="12-18 14:00" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-18 14:00</span>
          <span class="news-item-title">Mardle: Price will be 'livid' after shock defeat to Smith</span>
          <span class="news-value-point">💡 Sky Sports Darts' Wayne Mardle says Gerwyn Price will be "livid" after h…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/17/nyregion/jacky-liang-subway-attack-encounter.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Videos taken from multiple angles show the moments that led from adolescent horsing around to the murder of Liang Jiecai." data-title="The Moments Leading Up to Jacky Liang’s Fatal Encounter on the NYC Subway" data-date="12-18 11:03" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-18 11:03</span>
          <span class="news-item-title">The Moments Leading Up to Jacky Liang’s Fatal Encounter on the NYC Subway</span>
          <span class="news-value-point">💡 Videos taken from multiple angles show the moments that led from adolesc…</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cvn0ddp7wpx4o/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zonghe" data-summary="该名女孩是梁杰财在纽约市地铁被殴打致死案件中被起诉的三名青少年之一。" data-title="梁杰财出殡前夕 纽约法官下令释放15岁女孩" data-date="12-18 10:31" data-source="BBC">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-18 10:31</span>
          <span class="news-item-title">梁杰财出殡前夕 纽约法官下令释放15岁女孩</span>
          <span class="news-value-point">💡 该名女孩是梁杰财在纽约市地铁被殴打致死案件中被起诉的三名青少年之一</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-18 15:26（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
