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
      <span>2026-12-01 10:46 抓取更新</span>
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
  <div class="ov-item"><span class="ov-num">9</span><span class="ov-label">独立信源</span></div>
  <div class="ov-item"><span class="ov-num">4</span><span class="ov-label">覆盖频道</span></div>
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×22 · 天空体育×11</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.chinanews.com.cn/gj/2026/12-01/10740424.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网巴黎12月1日电 巴黎大区公共交通管理部门当地时间11月30日表示，巴黎公交和地铁票价2027年将上调，此次票价上调将覆盖单次公交票和地铁票、地铁月票和年票等。" data-title="巴黎公交和地铁票价2027年将上调" data-date="12-01 10:18" data-source="中国新闻网">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
        <span class="hero-featured-date">🕒 12-01 10:18</span>
      </div>
      <h2 class="hero-featured-title">巴黎公交和地铁票价2027年将上调</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.ithome.com/1/034/829.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 1 日消息，科技媒体 Windows Latest 昨日（11 月 30 日）发布博文，报道称在官方支持文档中，再次发现了 Windows 11 27H2 系列踪迹，微软官方确认将于 2027 年秋季（预估为明年 10 月）发布。在题为《Windows 设备上 UEFI 安全启动的 PQC 要求》的官方支持文档中，微软首次明确提及 Windows 11 27H2，让新 PC 具备可升级、可启用“支持后量子密码学的安全启动”（PQC Secure Boot）的能力。IT之家注：PQC 全称为 Post-Quantum Cryptography，直译为后量子密码学，是为了在量子计算机未来可能破解 RSA、ECDSA 等传统公钥算法时，仍能保护数字签名和密钥交换的密码技术。根据" data-title="微软重塑 PC 底层安全，Win11 27H2 首次引入后量子安全启动支持" data-date="12-01 10:28" data-source="IT之家">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-cn">🇨🇳 IT之家</span>
      </div>
      <p class="hero-sub-title">微软重塑 PC 底层安全，Win11 27H2 首次引入后量子安全启动支持</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/football/news/12040/13618539/man-city-complain-to-pro-ref-about-five-separate-incidents-in-controversial-arsenal-draw" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="据天空体育新闻获悉，曼城在周一写给Pro Ref的一封正式信函中，就他们在与阿森纳2-2战平的比赛中发生的五起独立事件提出了投诉。" data-title="Man City complain about five incidents in draw at Arsenal" data-date="12-01 02:51" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">曼城对与阿森纳战平时的五起事件提出申诉</p>
    </a>
    <a class="hero-sub-card" href="https://www.ithome.com/1/034/833.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 1 日消息，据央视新闻报道，今天（12 月 1 日）起，铁路部门优化客运电子发票服务，新增购票人为乘车人线上开具电子发票等多项功能。购票人通过铁路 12306 为乘车人办理购票、退票、改签业务后，在行程结束或退票、改签业务办理之日起的 180 日内，可在铁路 12306“电子发票”服务专区，为乘车人线上开具电子发票。IT之家获悉，此次新增白底样式电子发票，解决蓝底样式电子发票在打印报销时辨识度不够问题，同时保留提供蓝底样式电子发票的服务。至于老年人、脱网人士等如何获取电子发票，铁路部门继续保留线下申请渠道，旅客凭购票时使用的乘车人有效身份证件，在车站售票窗口、自动售票机可申请开具电子发票并获取“扫码开票单”后，使用 12306App 扫描“扫码开票单”上的二维码，根据需求" data-title="今天起，购票人可为乘车人开具火车票电子发票" data-date="12-01 10:36" data-source="IT之家">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-cn">🇨🇳 IT之家</span>
      </div>
      <p class="hero-sub-title">今天起，购票人可为乘车人开具火车票电子发票</p>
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
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-01/10740424.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网巴黎12月1日电 巴黎大区公共交通管理部门当地时间11月30日表示，巴黎公交和地铁票价2027年将上调，此次票价上调将覆盖单次公交票和地铁票、地铁月票和年票等。" data-title="巴黎公交和地铁票价2027年将上调" data-date="12-01 10:18" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-01 10:18</span>
          <span class="news-item-title">巴黎公交和地铁票价2027年将上调</span>
          <span class="news-value-point">💡 中新网巴黎12月1日电 巴黎大区公共交通管理部门当地时间11月30日表示，巴黎公交和地铁票价2027年将上调，此次票价上调将覆盖单次公交票和地铁…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-01/10740423.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网加德满都12月1日电 (记者 崔楠)“弱光之美”摄影艺术巡回展11月30日在尼泊尔首都加德满都举行。" data-title="“弱光之美”摄影艺术巡回展在加德满都举行" data-date="12-01 10:17" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-01 10:17</span>
          <span class="news-item-title">“弱光之美”摄影艺术巡回展在加德满都举行</span>
          <span class="news-value-point">💡 中新网加德满都12月1日电 (记者 崔楠)“弱光之美”摄影艺术巡回展11月30日在尼泊尔首都加德满都举行</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-01/10740367.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社圣保罗11月30日电 (记者 林春茵)“在当前地缘冲突频发、保护主义不断抬头的国际形势下，巴西和中国应进一步深化合作，推动互利共赢。”巴西副总统阿尔克明11月30日在圣保罗发表视频讲话时如是说。" data-title="巴西副总统阿尔克明：巴中应深化合作互利共赢" data-date="12-01 10:16" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-01 10:16</span>
          <span class="news-item-title">巴西副总统阿尔克明：巴中应深化合作互利共赢</span>
          <span class="news-value-point">💡 中新社圣保罗11月30日电 (记者 林春茵)“在当前地缘冲突频发、保护主义不断抬头的国际形势下，巴西和中国应进一步深化合作，推动互利共赢</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-01/10740441.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京12月1日电 (马帅莎 李宸)北京时间12月1日9时49分，我国太原卫星发射中心在广东阳江附近海域使用力箭一号遥十七运载火箭，成功将天罡系统01组卫星发射升空，卫星顺利进入预定轨道，发射任务取得圆满成功。" data-title="我国成功发射天罡系统01组卫星" data-date="12-01 10:15" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-01 10:15</span>
          <span class="news-item-title">我国成功发射天罡系统01组卫星</span>
          <span class="news-value-point">💡 中新网北京12月1日电 (马帅莎 李宸)北京时间12月1日9时49分，我国太原卫星发射中心在广东阳江附近海域使用力箭一号遥十七运载火箭，成功将天…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-01/10740385.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="编者按" data-title="学习贯彻五中全会精神·板报微课堂⑪：幸福感藏在暖心小事里" data-date="12-01 10:14" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-01 10:14</span>
          <span class="news-item-title">学习贯彻五中全会精神·板报微课堂⑪：幸福感藏在暖心小事里</span>
          <span class="news-value-point">💡 编者按</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-01/10740439.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月1日电 据“中国铁路”微信公众号消息，12月1日起，铁路部门优化客运电子发票服务，在已有功能和服务基础上，铁路12306(网站和手机客户端，下同)新增购票人为乘车人线上开具电子发票功能，新增白底电子发票样式，进一步明确开具、交付主体，电子发票获取更加方便快捷，旅客购票出行体验进一步提升。" data-title="铁路部门今起优化客运电子发票服务" data-date="12-01 10:10" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-01 10:10</span>
          <span class="news-item-title">铁路部门今起优化客运电子发票服务</span>
          <span class="news-value-point">💡 中新网12月1日电 据“中国铁路”微信公众号消息，12月1日起，铁路部门优化客运电子发票服务，在已有功能和服务基础上，铁路12306(网站和手机…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-01/10740438.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="为进一步推动弘扬敬老爱老助老社会风尚，持续增强老年人的获得感、幸福感、安全感，充分发挥典型案例的示范引领作用，以实际行动践行“着力推进实施积极应对人口老龄化国家战略”，在宪法宣传周到来之际，最高人民法院发布第六批老年人权益保护典型案例。本次发布的案例具有以下特点：" data-title="最高法发布老年人权益保护典型案例" data-date="12-01 10:09" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-01 10:09</span>
          <span class="news-item-title">最高法发布老年人权益保护典型案例</span>
          <span class="news-value-point">💡 为进一步推动弘扬敬老爱老助老社会风尚，持续增强老年人的获得感、幸福感、安全感，充分发挥典型案例的示范引领作用，以实际行动践行“着力推进实施积极应…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-01/10740366.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社巴黎11月30日电 (记者 李洋)巴黎上诉法院当地时间11月30日宣布维持法国前总统萨科齐在涉嫌接受利比亚前领导人卡扎菲提供的竞选资金案中的有罪判决。根据该判决，萨科齐被判处5年监禁。" data-title="巴黎上诉法院维持萨科齐在卡扎菲献金案中的有罪判决" data-date="12-01 10:09" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-01 10:09</span>
          <span class="news-item-title">巴黎上诉法院维持萨科齐在卡扎菲献金案中的有罪判决</span>
          <span class="news-value-point">💡 中新社巴黎11月30日电 (记者 李洋)巴黎上诉法院当地时间11月30日宣布维持法国前总统萨科齐在涉嫌接受利比亚前领导人卡扎菲提供的竞选资金案中…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-01/10740387.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="原标题：爱沙尼亚关闭对俄罗斯陆路口岸，大批民众赶在最后时刻跨境探亲，莫斯科发出更严厉的警告 | 国际早察" data-title="爱沙尼亚关闭对俄罗斯陆路口岸，大批民众赶在最后时刻跨境探亲" data-date="12-01 09:03" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-01 09:03</span>
          <span class="news-item-title">爱沙尼亚关闭对俄罗斯陆路口岸，大批民众赶在最后时刻跨境探亲</span>
          <span class="news-value-point">💡 原标题：爱沙尼亚关闭对俄罗斯陆路口岸，大批民众赶在最后时刻跨境探亲，莫斯科发出更严厉的警告 | 国际早察</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-01/10740378.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="北京、上海、广东等8省市开展6G创新发展部省协同试点工作——" data-title="6G试点，试什么？" data-date="12-01 08:25" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-01 08:25</span>
          <span class="news-item-title">6G试点，试什么？</span>
          <span class="news-value-point">💡 北京、上海、广东等8省市开展6G创新发展部省协同试点工作——</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-01/10740377.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="牵头29项基础共性国际标准，统筹推动49项行业应用国际标准研制——" data-title="中国牵头的AI标准，海外用起来了吗？" data-date="12-01 08:21" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-01 08:21</span>
          <span class="news-item-title">中国牵头的AI标准，海外用起来了吗？</span>
          <span class="news-value-point">💡 牵头29项基础共性国际标准，统筹推动49项行业应用国际标准研制——</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/c8vg24d63zw4o/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="shizheng" data-summary="朝鲜（北韩）新开了许多高档烤肉餐厅，显示中产阶级崛起与经济改善。但资金主要来自支援俄乌战争及网络犯罪所得，但全国仍有逾四成人口营养不良。" data-title="朝鲜烤肉店热潮：战争与网络犯罪带来大量资金推波助澜" data-date="12-01 08:07" data-source="BBC">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-01 08:07</span>
          <span class="news-item-title">朝鲜烤肉店热潮：战争与网络犯罪带来大量资金推波助澜</span>
          <span class="news-value-point">💡 朝鲜（北韩）新开了许多高档烤肉餐厅，显示中产阶级崛起与经济改善</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/11/30/us/politics/trump-eric-ueland-gao.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="如果获得确认，埃里克·尤兰德将任职15年，领导一个监督机构，该机构最近揭露了白宫的一系列违规行为。" data-title="A White House Ally Could Soon Assume Watchdog Role" data-date="12-01 07:25" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-01 07:25</span>
          <span class="news-item-title">白宫盟友或将很快担起监管职责</span>
          <span class="news-item-title-en">A White House Ally Could Soon Assume Watchdog Role</span>
          <span class="news-value-point">💡 如果获得确认，埃里克·尤兰德将任职15年，领导一个监督机构，该机构最近揭露了白宫的一系列违规行为</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/11-30/10740350.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社马尼拉11月30日电 菲律宾前总统杜特尔特11月30日在荷兰海牙国际刑事法院出庭，对检方提出的3项所谓“反人类罪”指控表示“不认罪”。这标志着杜特尔特案正式进入审判阶段。审判预计将持续数月，可能延续至2027年。" data-title="杜特尔特在国际刑事法院出庭 对全部指控表示不认罪" data-date="11-30 23:21" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-30 23:21</span>
          <span class="news-item-title">杜特尔特在国际刑事法院出庭 对全部指控表示不认罪</span>
          <span class="news-value-point">💡 中新社马尼拉11月30日电 菲律宾前总统杜特尔特11月30日在荷兰海牙国际刑事法院出庭，对检方提出的3项所谓“反人类罪”指控表示“不认罪”</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/11-30/10740341.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网南昌11月30日电 (记者 吴鹏泉)《江西法治发展报告(2026)》发布会30日在南昌举行。该书以2025年江西法治建设实践为蓝本，借助实证研究手段，系统记录、全面总结、集中展示2025年度江西推进全面依法治省进程中的重要成就和特色亮点。" data-title="《江西法治发展报告（2026）》发布 展示全面依法治省成就" data-date="11-30 22:57" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-30 22:57</span>
          <span class="news-item-title">《江西法治发展报告（2026）》发布 展示全面依法治省成就</span>
          <span class="news-value-point">💡 中新网南昌11月30日电 (记者 吴鹏泉)《江西法治发展报告(2026)》发布会30日在南昌举行</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.ithome.com/1/034/829.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 1 日消息，科技媒体 Windows Latest 昨日（11 月 30 日）发布博文，报道称在官方支持文档中，再次发现了 Windows 11 27H2 系列踪迹，微软官方确认将于 2027 年秋季（预估为明年 10 月）发布。在题为《Windows 设备上 UEFI 安全启动的 PQC 要求》的官方支持文档中，微软首次明确提及 Windows 11 27H2，让新 PC 具备可升级、可启用“支持后量子密码学的安全启动”（PQC Secure Boot）的能力。IT之家注：PQC 全称为 Post-Quantum Cryptography，直译为后量子密码学，是为了在量子计算机未来可能破解 RSA、ECDSA 等传统公钥算法时，仍能保护数字签名和密钥交换的密码技术。根据" data-title="微软重塑 PC 底层安全，Win11 27H2 首次引入后量子安全启动支持" data-date="12-01 10:28" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-01 10:28</span>
          <span class="news-item-title">微软重塑 PC 底层安全，Win11 27H2 首次引入后量子安全启动支持</span>
          <span class="news-value-point">💡 IT之家 12 月 1 日消息，科技媒体 Windows Latest 昨日（11 月 30 日）发布博文，报道称在官方支持文档中，再次发现了 …</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-01/10740446.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="当人们用日文在国际主流大模型中查询二战史实，得到的答案可能已遭到人为篡改。七七事变被称作“日中军事冲突”，南京大屠杀被淡化为“南京陷落”，日本侵略东南亚被美化为“对南方资源的关心”……这类错误表述的背后，是日本右翼势力持续向大模型投喂经过歪曲的历史语料。搞数据投毒，是日本历史修正主义出现的新伎俩，其隐蔽性与传播力远超教科书删减、政客妄言等传统手段，必须引起国际社会高度警惕。" data-title="警惕日本数智化“洗白”新套路" data-date="12-01 10:20" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-01 10:20</span>
          <span class="news-item-title">警惕日本数智化“洗白”新套路</span>
          <span class="news-value-point">💡 当人们用日文在国际主流大模型中查询二战史实，得到的答案可能已遭到人为篡改</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/514038.html" target="_blank" rel="noopener" data-cat="keji" data-summary="不必从头训模型" data-title="赛场煮饺子、机器人求签卜卦，自变量这届具身黑客松有点超前…" data-date="12-01 08:40" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-01 08:40</span>
          <span class="news-item-title">赛场煮饺子、机器人求签卜卦，自变量这届具身黑客松有点超前…</span>
          <span class="news-value-point">💡 不必从头训模型</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/514008.html" target="_blank" rel="noopener" data-cat="keji" data-summary="全球AI前沿研究，又盯上了游戏" data-title="AI游戏狂飙后，我在武汉看到了游戏工业新的方向" data-date="12-01 08:33" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-01 08:33</span>
          <span class="news-item-title">AI游戏狂飙后，我在武汉看到了游戏工业新的方向</span>
          <span class="news-value-point">💡 全球AI前沿研究，又盯上了游戏</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/nab-an-acer-predator-orion-gaming-pc-loaded-with-an-rtx-5070-ti-an-intel-core-ultra-7-and-32-gb-of-ram-at-an-all-time-low-price-with-usd460-off-save-big-on-a-machine-capable-of-4k-ray-traced-graphics" target="_blank" rel="noopener" data-cat="keji" data-summary="入手一台搭载 RTX 5070 Ti、英特尔酷睿 Ultra 7 和 32 GB 内存的宏碁掠夺者 Orion 游戏电脑，仅需 2439.99 美元——这款电脑支持 4K 光线追踪图形，可节省 460 美元。" data-title="Nab an Acer Predator Orion gaming PC loaded with an RTX 5070 Ti, an Intel Core Ultra 7, and 32 GB of RAM for $460 off" data-date="12-01 07:50" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-01 07:50</span>
          <span class="news-item-title">以立减460美元的价格入手一台搭载RTX 5070 Ti、英特尔酷睿Ultra 7和32 GB内存的宏碁掠夺者Orion游戏电脑</span>
          <span class="news-item-title-en">Nab an Acer Predator Orion gaming PC loaded with an RTX 5070 Ti, an Intel Core Ultra 7, and 32 GB of RAM for $460 off</span>
          <span class="news-value-point">💡 入手一台搭载 RTX 5070 Ti、英特尔酷睿 Ultra 7 和 32 GB 内存的宏碁掠夺者 Orion 游戏电脑，仅需 2439.99 …</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/ai-artificial-intelligence/1047388/a-mystery-cybersecurity-paper-is-sowing-panic-in-the-ai-world" target="_blank" rel="noopener" data-cat="keji" data-summary="周日清晨（或周六深夜），Anthropic软件工程师Steve Weis在X上发布了一条神秘的帖子：“密码学事件审查小组”，后面附上了一个简陋网站的链接。该网站列出了来自……的“一群密码学家”" data-title="Anthropic says its AI hasn’t broken current encryption standards" data-date="12-01 07:06" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-01 07:06</span>
          <span class="news-item-title">Anthropic表示，其人工智能尚未突破当前的加密标准</span>
          <span class="news-item-title-en">Anthropic says its AI hasn’t broken current encryption standards</span>
          <span class="news-value-point">💡 周日清晨（或周六深夜），Anthropic软件工程师Steve Weis在X上发布了一条神秘的帖子：“密码学事件审查小组”，后面附上了一个简陋网…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/desktops/gaming-pcs/grab-an-all-amd-rx-9070-xt-gaming-pc-for-usd600-off-packs-a-ryzen-7-7800x3d-and-32-gb-of-ddr5-ram" target="_blank" rel="noopener" data-cat="keji" data-summary="iBuypower RDY Element 9 Pro R08V2 是一款全 AMD 配置的主机，搭载 Ryzen 7 7800X3D 处理器、RX 9070 XT 显卡和 32 GB 内存，目前使用优惠码 CYBERWEEK 仅需 2349 美元。" data-title="Grab an all-AMD RX 9070 XT gaming PC for $600 off" data-date="12-01 06:26" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-01 06:26</span>
          <span class="news-item-title">购买全AMD RX 9070 XT游戏电脑，立减600美元</span>
          <span class="news-item-title-en">Grab an all-AMD RX 9070 XT gaming PC for $600 off</span>
          <span class="news-value-point">💡 iBuypower RDY Element 9 Pro R08V2 是一款全 AMD 配置的主机，搭载 Ryzen 7 7800X3D 处理器、…</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/11/30/openai-echoes-anthropics-call-to-pace-ai-minus-the-details/" target="_blank" rel="noopener" data-cat="keji" data-summary="在Anthropic的Dario Amodei提出规范人工智能发展的法律建议几小时后，OpenAI的Sam Altman和Greg Brockman呼吁对超级智能施加限制，但未提及政府的作用或执法。" data-title="OpenAI echoes Anthropic’s call to pace AI, minus the details" data-date="12-01 05:17" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-01 05:17</span>
          <span class="news-item-title">OpenAI响应了Anthropic关于放缓人工智能发展的呼吁，但未提及具体细节</span>
          <span class="news-item-title-en">OpenAI echoes Anthropic’s call to pace AI, minus the details</span>
          <span class="news-value-point">💡 在Anthropic的Dario Amodei提出规范人工智能发展的法律建议几小时后，OpenAI的Sam Altman和Greg Brockm…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/034/757.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 1 日消息，Intel（英特尔）当地时间 11 月 30 日宣布，将在明年 1 月上旬的 CES 2027 消费电子展上举行主题演讲、技术展示、专题会议，探索从硅芯片到系统的创新如何释放从数字体验到物理世界的各种形式智能。英特尔 CES 2027 主题演讲定档当地时间 1 月 5 日 15:00；而 6~7 日的技术展示会则将展出英特尔为智能体 AI 世代准备的数据中心、边缘计算、个人电脑计算基础；另有 1 月 5~7 日的媒体休息室专题采访活动。英特尔还将在 CES 2027 上围绕智能体 AI 经济学发表 3 篇演讲，时间为 1 月 7 日 13:00~15:40。" data-title="英特尔官宣 CES 2027 主题演讲定档当地时间 1 月 5 日 15:00" data-date="12-01 04:12" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-01 04:12</span>
          <span class="news-item-title">英特尔官宣 CES 2027 主题演讲定档当地时间 1 月 5 日 15:00</span>
          <span class="news-value-point">💡 IT之家 12 月 1 日消息，Intel（英特尔）当地时间 11 月 30 日宣布，将在明年 1 月上旬的 CES 2027 消费电子展上举行…</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/11/30/openais-latest-model-cracked-a-historical-mystery-thats-a-warning-for-the-future/" target="_blank" rel="noopener" data-cat="keji" data-summary="OpenAI的最新模型找到了1808年一本匿名素描本背后鲜为人知的法国贵族。" data-title="OpenAI’s latest model cracked a  historical mystery. That’s a warning for the future." data-date="12-01 04:09" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-01 04:09</span>
          <span class="news-item-title">OpenAI的最新模型破解了一个历史谜团。这对未来来说是一个警示。</span>
          <span class="news-item-title-en">OpenAI’s latest model cracked a  historical mystery. That’s a warning for the future.</span>
          <span class="news-value-point">💡 OpenAI的最新模型找到了1808年一本匿名素描本背后鲜为人知的法国贵族</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/ai-artificial-intelligence/1046922/openai-apple-trade-secrets-countersuit" target="_blank" rel="noopener" data-cat="keji" data-summary="几个月前，苹果公司起诉OpenAI涉嫌窃取商业秘密，而现在OpenAI作出了回应，声称苹果公司通过一名OpenAI前员工窃取了机密信息。在周五于加利福尼亚州提起的反诉中，ChatGPT" data-title="OpenAI countersues Apple for allegedly stealing trade secrets" data-date="12-01 03:14" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-01 03:14</span>
          <span class="news-item-title">OpenAI以涉嫌窃取商业秘密为由对苹果公司提起反诉</span>
          <span class="news-item-title-en">OpenAI countersues Apple for allegedly stealing trade secrets</span>
          <span class="news-value-point">💡 几个月前，苹果公司起诉OpenAI涉嫌窃取商业秘密，而现在OpenAI作出了回应，声称苹果公司通过一名OpenAI前员工窃取了机密信息</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/desktops/mini-pcs/panther-lake-mini-pc-gets-usd260-discount-on-amazon-acemagic-desktop-packs-intels-arc-b390-igpu-in-x7-chip-32gb-ram-and-1tb-ssd-for-usd1-039-99" target="_blank" rel="noopener" data-cat="keji" data-summary="Prime 会员专享的亚马逊优惠将 AceMagic F2A 的价格从 1299.99 美元降至 1039.99 美元，让您在这款搭载英特尔最新 Panther Lake 芯片的紧凑型台式机上节省 260 美元。" data-title="AceMagic&#39;s Panther Lake mini PC gets $260 discount on Amazon" data-date="12-01 02:17" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-01 02:17</span>
          <span class="news-item-title">AceMagic的Panther Lake迷你电脑在亚马逊上享受260美元的折扣</span>
          <span class="news-item-title-en">AceMagic's Panther Lake mini PC gets $260 discount on Amazon</span>
          <span class="news-value-point">💡 Prime 会员专享的亚马逊优惠将 AceMagic F2A 的价格从 1299.99 美元降至 1039.99 美元，让您在这款搭载英特尔最新…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/11/30/business/dealbook/jensen-huang-washington-hearings.html" target="_blank" rel="noopener" data-cat="keji" data-summary="英伟达新近复职的首席执行官将于本周在国会山作证。立法者想知道英伟达的高端芯片是如何最终进入中国的。" data-title="Jensen Huang in the Hot Seat" data-date="12-01 01:41" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-01 01:41</span>
          <span class="news-item-title">Jensen Huang坐上“热座”</span>
          <span class="news-item-title-en">Jensen Huang in the Hot Seat</span>
          <span class="news-value-point">💡 英伟达新近复职的首席执行官将于本周在国会山作证</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/11/30/new-ai-driven-chemistry-discovery-points-the-way-to-alien-science/" target="_blank" rel="noopener" data-cat="keji" data-summary="Google和Molecule.one利用人工智能发现了一种具有商业意义的化学反应，展示了自动化实验室颠覆从药物发现到材料科学等各个领域的潜力。" data-title="New AI-driven chemistry discovery points the way to ‘alien science’" data-date="12-01 01:00" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-01 01:00</span>
          <span class="news-item-title">由人工智能驱动的新化学发现为“外星科学”指明了方向</span>
          <span class="news-item-title-en">New AI-driven chemistry discovery points the way to ‘alien science’</span>
          <span class="news-value-point">💡 Google和Molecule.one利用人工智能发现了一种具有商业意义的化学反应，展示了自动化实验室颠覆从药物发现到材料科学等各个领域的潜力</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/11/30/google-backtracks-on-controversial-ai-training-policy/" target="_blank" rel="noopener" data-cat="keji" data-summary="这一政策的撤销是在消费者权益倡导者提出批评以及一家律师事务所对谷歌人工智能训练做法进行调查之后作出的。" data-title="Google backtracks on controversial AI training policy" data-date="12-01 00:44" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-01 00:44</span>
          <span class="news-item-title">谷歌对有争议的人工智能训练政策作出让步</span>
          <span class="news-item-title-en">Google backtracks on controversial AI training policy</span>
          <span class="news-value-point">💡 这一政策的撤销是在消费者权益倡导者提出批评以及一家律师事务所对谷歌人工智能训练做法进行调查之后作出的</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13618539/man-city-complain-to-pro-ref-about-five-separate-incidents-in-controversial-arsenal-draw" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="据天空体育新闻获悉，曼城在周一写给Pro Ref的一封正式信函中，就他们在与阿森纳2-2战平的比赛中发生的五起独立事件提出了投诉。" data-title="Man City complain about five incidents in draw at Arsenal" data-date="12-01 02:51" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-01 02:51</span>
          <span class="news-item-title">曼城对与阿森纳战平时的五起事件提出申诉</span>
          <span class="news-item-title-en">Man City complain about five incidents in draw at Arsenal</span>
          <span class="news-value-point">💡 据天空体育新闻获悉，曼城在周一写给Pro Ref的一封正式信函中，就他们在与阿森纳2-2战平的比赛中发生的五起独立事件提出了投诉</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13618539/man-city-complain-to-pro-ref-about-five-separate-incidents-in-controversial-arsenal-draw" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="据天空体育新闻获悉，曼城在周一写给Pro Ref的一封正式信函中，就他们在与阿森纳2-2战平的比赛中发生的五起独立事件提出了投诉。" data-title="Man City complain about five incidents in draw at Arsenal" data-date="12-01 02:51" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-01 02:51</span>
          <span class="news-item-title">曼城对与阿森纳战平时的五起事件提出申诉</span>
          <span class="news-item-title-en">Man City complain about five incidents in draw at Arsenal</span>
          <span class="news-value-point">💡 据天空体育新闻获悉，曼城在周一写给Pro Ref的一封正式信函中，就他们在与阿森纳2-2战平的比赛中发生的五起独立事件提出了投诉</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c64gnwre1z9wo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼联目前排名英超倒数第二，自8月以来未尝胜绩。现在是时候开始考虑他们降级会发生什么了。" data-title="Tactics, January spending and financial fears as Man Utd face relegation fight" data-date="12-01 02:28" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-01 02:28</span>
          <span class="news-item-title">战术、1月引援支出和财务担忧：曼联面临保级大战</span>
          <span class="news-item-title-en">Tactics, January spending and financial fears as Man Utd face relegation fight</span>
          <span class="news-value-point">💡 曼联目前排名英超倒数第二，自8月以来未尝胜绩</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13618521/man-utd-boss-mauricio-pochettino-wants-to-rid-old-trafford-of-toxic-thinking-and-create-different-reality" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="毛里西奥·波切蒂诺呼吁曼联的每个人“不要再制造负面情绪”。" data-title="Pochettino: We need to stop being toxic at Man Utd" data-date="12-01 02:23" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-01 02:23</span>
          <span class="news-item-title">波切蒂诺：我们需要停止在曼联制造负能量</span>
          <span class="news-item-title-en">Pochettino: We need to stop being toxic at Man Utd</span>
          <span class="news-value-point">💡 毛里西奥·波切蒂诺呼吁曼联的每个人“不要再制造负面情绪”</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13618521/man-utd-boss-mauricio-pochettino-wants-to-rid-old-trafford-of-toxic-thinking-and-create-different-reality" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="毛里西奥·波切蒂诺呼吁曼联的每个人“不要再制造负面情绪”。" data-title="Pochettino: We need to stop being toxic at Man Utd" data-date="12-01 02:23" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-01 02:23</span>
          <span class="news-item-title">波切蒂诺：我们需要停止在曼联制造负能量</span>
          <span class="news-item-title-en">Pochettino: We need to stop being toxic at Man Utd</span>
          <span class="news-value-point">💡 毛里西奥·波切蒂诺呼吁曼联的每个人“不要再制造负面情绪”</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cv0l37ke4k7do?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="哈维·阿隆索在切尔西的执教生涯开端被拿来与前任利亚姆·罗森尼奥尔比较，但尽管对表现和战术存在一些担忧，俱乐部高层仍坚定地支持他们的主教练。" data-title="Why Chelsea are backing Alonso despite another difficult run" data-date="12-01 00:33" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-01 00:33</span>
          <span class="news-item-title">尽管又经历了一段艰难的时期，切尔西为何仍支持阿隆索？</span>
          <span class="news-item-title-en">Why Chelsea are backing Alonso despite another difficult run</span>
          <span class="news-value-point">💡 哈维·阿隆索在切尔西的执教生涯开端被拿来与前任利亚姆·罗森尼奥尔比较，但尽管对表现和战术存在一些担忧，俱乐部高层仍坚定地支持他们的主教练</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13618326/man-utd-are-in-a-relegation-battle-under-mauricio-pochettino-but-are-not-playing-like-a-team-who-realise-it-time-to-adapt" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼联的实力并不至于沦落到降级。但他们踢的却是自认为不会降级的球队的足球。如果他们无法调整自己的打法，这可能就会成为一个问题，因为排名靠后的其他球队都知道他们的局限性。" data-title="Man Utd are in a relegation battle but can they adjust to that reality?" data-date="11-30 23:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">11-30 23:00</span>
          <span class="news-item-title">曼联正处于保级大战中，但他们能适应这一现实吗？</span>
          <span class="news-item-title-en">Man Utd are in a relegation battle but can they adjust to that reality?</span>
          <span class="news-value-point">💡 曼联的实力并不至于沦落到降级</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025492/man-utd-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Man Utd latest: Poch warns club can&#39;t spend their way out of trouble" data-title="Man Utd latest: Poch warns club can&#39;t spend their way out of trouble" data-date="11-30 22:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">11-30 22:00</span>
          <span class="news-item-title">曼联最新消息：波切蒂诺警告俱乐部不能靠砸钱来摆脱困境</span>
          <span class="news-item-title-en">Man Utd latest: Poch warns club can't spend their way out of trouble</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c6j9mvprw0r7o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="BBC体育足球专家克里斯·萨顿（Chris Sutton）与Radio 1的DJ杰克·桑德斯（Jack Saunders）以及BBC读者和人工智能一起，对本周中英超联赛的赛事进行了预测。" data-title="Sutton&#39;s predictions v Radio 1 DJ Jack Saunders" data-date="11-30 21:47" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">11-30 21:47</span>
          <span class="news-item-title">萨顿的预测与Radio 1 DJ杰克·桑德斯的预测</span>
          <span class="news-item-title-en">Sutton's predictions v Radio 1 DJ Jack Saunders</span>
          <span class="news-value-point">💡 BBC体育足球专家克里斯·萨顿（Chris Sutton）与Radio 1的DJ杰克·桑德斯（Jack Saunders）以及BBC读者和人工智…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13618357/man-utd-transfer-news-united-to-release-funds-in-january-to-help-avoid-relegation-battle-after-disastrous-start-to-season" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼联已准备好加紧实施1月份的转会计划，并投入更多资金来增强球队阵容，以坚定地努力避免陷入英超联赛的保级大战。" data-title="Man Utd to boost transfer funds in January to avoid relegation fight" data-date="11-30 20:24" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">11-30 20:24</span>
          <span class="news-item-title">曼联将在 1 月份增加转会资金，以避免陷入保级战</span>
          <span class="news-item-title-en">Man Utd to boost transfer funds in January to avoid relegation fight</span>
          <span class="news-value-point">💡 曼联已准备好加紧实施1月份的转会计划，并投入更多资金来增强球队阵容，以坚定地努力避免陷入英超联赛的保级大战</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13618305/gary-neville-how-man-utd-can-improve-under-mauricio-pochettino-struggling-defence-and-january-transfer-window" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="加里·内维尔分享了他对曼联如何在毛里西奥·波切蒂诺的带领下取得进步的见解，并敦促俱乐部在1月份签下后卫。" data-title="Gary Neville: How Man Utd can improve and what they need in January" data-date="11-30 19:20" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">11-30 19:20</span>
          <span class="news-item-title">加里·内维尔：曼联如何提升实力，以及他们在1月份需要什么</span>
          <span class="news-item-title-en">Gary Neville: How Man Utd can improve and what they need in January</span>
          <span class="news-value-point">💡 加里·内维尔分享了他对曼联如何在毛里西奥·波切蒂诺的带领下取得进步的见解，并敦促俱乐部在1月份签下后卫</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13576553/ref-watch-premier-league-weekend-reaction-live-dermot-gallagher-assesses-the-big-refereeing-decisions" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Ref Watch: Man City denied &#39;obvious&#39; penalty for Gyokeres handball" data-title="Ref Watch: Man City denied &#39;obvious&#39; penalty for Gyokeres handball" data-date="11-30 18:40" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">11-30 18:40</span>
          <span class="news-item-title">裁判观察：曼城被判“明显”的点球，原因是吉奥克雷斯手球</span>
          <span class="news-item-title-en">Ref Watch: Man City denied 'obvious' penalty for Gyokeres handball</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13618306/xabi-alonso-is-in-trouble-if-chelsea-lose-to-crystal-palace-this-week-says-paul-merson" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在最新的《天空体育》专栏中，保罗·默森对切尔西与水晶宫之间的一场“重磅”比赛进行了前瞻，他认为这场比赛可能会对哈维·阿隆索的未来产生重大影响。" data-title="Merson: Alonso is in trouble if Chelsea lose to Palace" data-date="11-30 18:20" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">11-30 18:20</span>
          <span class="news-item-title">默森：如果切尔西输给水晶宫，阿隆索就麻烦了</span>
          <span class="news-item-title-en">Merson: Alonso is in trouble if Chelsea lose to Palace</span>
          <span class="news-value-point">💡 在最新的《天空体育》专栏中，保罗·默森对切尔西与水晶宫之间的一场“重磅”比赛进行了前瞻，他认为这场比赛可能会对哈维·阿隆索的未来产生重大影响</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13210475/west-ham-latest-news" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="West Ham latest: Bowen injury latest" data-title="West Ham latest: Bowen injury latest" data-date="11-30 18:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">11-30 18:00</span>
          <span class="news-item-title">西汉姆联最新消息：鲍恩伤情最新进展</span>
          <span class="news-item-title-en">West Ham latest: Bowen injury latest</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/ckreg5er8l0po?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="BBC体育聚焦奥利·麦克伯尼的强势回归，他在周日再次破门得分，帮助赫尔城继续在英超积分榜上上演惊艳的攀升。" data-title="In-form McBurnie leading &#39;surprise package&#39; Hull&#39;s rise" data-date="11-30 15:37" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">11-30 15:37</span>
          <span class="news-item-title">状态正佳的麦克伯尼领衔“黑马”赫尔城崛起</span>
          <span class="news-item-title-en">In-form McBurnie leading 'surprise package' Hull's rise</span>
          <span class="news-value-point">💡 BBC体育聚焦奥利·麦克伯尼的强势回归，他在周日再次破门得分，帮助赫尔城继续在英超积分榜上上演惊艳的攀升</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.ithome.com/1/034/833.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 1 日消息，据央视新闻报道，今天（12 月 1 日）起，铁路部门优化客运电子发票服务，新增购票人为乘车人线上开具电子发票等多项功能。购票人通过铁路 12306 为乘车人办理购票、退票、改签业务后，在行程结束或退票、改签业务办理之日起的 180 日内，可在铁路 12306“电子发票”服务专区，为乘车人线上开具电子发票。IT之家获悉，此次新增白底样式电子发票，解决蓝底样式电子发票在打印报销时辨识度不够问题，同时保留提供蓝底样式电子发票的服务。至于老年人、脱网人士等如何获取电子发票，铁路部门继续保留线下申请渠道，旅客凭购票时使用的乘车人有效身份证件，在车站售票窗口、自动售票机可申请开具电子发票并获取“扫码开票单”后，使用 12306App 扫描“扫码开票单”上的二维码，根据需求" data-title="今天起，购票人可为乘车人开具火车票电子发票" data-date="12-01 10:36" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-01 10:36</span>
          <span class="news-item-title">今天起，购票人可为乘车人开具火车票电子发票</span>
          <span class="news-value-point">💡 IT之家 12 月 1 日消息，据央视新闻报道，今天（12 月 1 日）起，铁路部门优化客运电子发票服务，新增购票人为乘车人线上开具电子发票等多…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-01/10740429.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网广州12月1日电(记者 孙秋霞)在广东湛江，校园餐智慧监管平台依托内置的AI预警模型，可自动识别证件过期、库存异常、操作违规等风险，并将预警信息第一时间推送至监管部门核查处置。当AI成为校园食堂守门人，它守住的，恰恰是制度执行中那一点最容易被“人情”消解的刚性。" data-title="广东校园食堂的“AI守门人”：当技术“不讲情面”，守护才最有温度" data-date="12-01 10:34" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-01 10:34</span>
          <span class="news-item-title">广东校园食堂的“AI守门人”：当技术“不讲情面”，守护才最有温度</span>
          <span class="news-value-point">💡 中新网广州12月1日电(记者 孙秋霞)在广东湛江，校园餐智慧监管平台依托内置的AI预警模型，可自动识别证件过期、库存异常、操作违规等风险，并将预…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/034/832.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 1 日消息，今日小米汽车公布了小米 YU7 车系 12 月购车权益，同时明确高性能车型 YU7 GT 的价格调整时间表。按照官方公告，12 月 1 日 0 点至 12 月 31 日 24 点下定，用户可享三项权益；YU7 GT 则将于 2027 年 1 月 1 日 0 点起把起售价从 38.99 万元上调至 40.99 万元，涨幅 2 万元。IT之家注意到，权益一是 YU7 全新配色“靛石绿”上线。该配色价值 7000 元，12 月下定限时免费，覆盖标准版、长续航版、Pro 版、Max 版以及 YU7 GT。小米汽车 CMF 设计师将这款配色描述为“不追求第一眼的夺目”：灵感取自墨绿色天然矿石，漆面在不同角度下呈深绿与蓝绿渐变。据小米方面介绍，靛石绿原为新一代 SU7 选" data-title="小米 YU7 12 月购车权益公布，YU7 GT 明年起售价上调至 40.99 万元" data-date="12-01 10:33" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-01 10:33</span>
          <span class="news-item-title">小米 YU7 12 月购车权益公布，YU7 GT 明年起售价上调至 40.99 万元</span>
          <span class="news-value-point">💡 IT之家 12 月 1 日消息，今日小米汽车公布了小米 YU7 车系 12 月购车权益，同时明确高性能车型 YU7 GT 的价格调整时间表</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/034/830.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 1 日消息，据央视频今年 11 月晒出的视频，影石创新创始人刘靖康在《面对面》节目中表示，影石创新跟大疆的竞争远远还没结束，付出的代价也不小。刘靖康用剪刀差形容了目前局面。“过去公司的毛利率还比较高，因为内存价格还在合理范围内，投完之后还有利润结余，因为内存价格上升，毛利率在下降，刚好是个剪刀差，但今天我们还是基本上 All in 去投，最开始的甜头是来自于差异化，差异化的底层是有别人没有的技术，但这个技术来自于过去的积累，并不是说今天觉得需要个技术，许个愿明天那个技术就好了。”对于创业，刘靖康表示，创业就是三者合一，就是自己喜欢做的事情，能赚大钱的事情，对社会有价值的事情。对于三者的顺序，他坦言，“今天的话可能第二和第三会交换一下”，因为“公司过了生存的阶段”。IT之家" data-title="影石创始人刘靖康：与大疆竞争远远没有结束，付出代价不小，不走内卷路线" data-date="12-01 10:32" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-01 10:32</span>
          <span class="news-item-title">影石创始人刘靖康：与大疆竞争远远没有结束，付出代价不小，不走内卷路线</span>
          <span class="news-value-point">💡 IT之家 12 月 1 日消息，据央视频今年 11 月晒出的视频，影石创新创始人刘靖康在《面对面》节目中表示，影石创新跟大疆的竞争远远还没结束，…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/034/828.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 1 日消息，据央视新闻报道，北京时间 2026 年 12 月 1 日 9 时 49 分，我国太原卫星发射中心在广东阳江附近海域使用力箭一号遥十七运载火箭，成功将天罡系统 01 组卫星发射升空，卫星顺利进入预定轨道，发射任务取得圆满成功。据IT之家了解，此次任务是力箭一号运载火箭的第 17 次飞行，也是力箭一号完成首次海上发射。力箭一号是中国科学院力学研究所抓总、中科宇航研制的四级固体运载火箭，2022 年 7 月 27 日首飞，为中国现役最大固体运载火箭。火箭全长 30 米、芯级直径 2.65 米、起飞重量 135 吨、起飞推力 200 吨，500 公里太阳同步轨道运载能力 1.5 吨，近地轨道运载能力 2 吨。" data-title="我国成功发射天罡系统 01 组卫星，力箭一号同步完成首次海上发射" data-date="12-01 10:27" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-01 10:27</span>
          <span class="news-item-title">我国成功发射天罡系统 01 组卫星，力箭一号同步完成首次海上发射</span>
          <span class="news-value-point">💡 IT之家 12 月 1 日消息，据央视新闻报道，北京时间 2026 年 12 月 1 日 9 时 49 分，我国太原卫星发射中心在广东阳江附近海…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-01/10740448.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="【环球时报驻日本特约记者 初欣 环球时报记者 赵霜】编者的话：中日邦交正常化后，日本主流媒体对华公开攻击一度有所收敛。但随着国际地缘政治格局演变、日本国内政治右倾化加速，一些日本媒体试图在中日关系上“找事”的鲁莽再度蠢蠢欲动。随着传媒技术的发展，日本的涉华负面宣传形式更趋多样、话题更趋多元，从传统报刊的选择性报道，逐步演变为电视综艺的刻意剪辑，乃至互联网众包平台与人工智能(AI)技术驱动的“语料库污染”。专家认为，日本右翼推动的一套舆论战略盯上了日本年轻人，试图煽动他们的民族主义情绪，以达成巩固右翼势力长期执政，甚至给军国主义“还魂”的目标。" data-title="从报纸、电视到AI“投毒”，日媒对华抹黑套路更隐蔽、更危险" data-date="12-01 10:22" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-01 10:22</span>
          <span class="news-item-title">从报纸、电视到AI“投毒”，日媒对华抹黑套路更隐蔽、更危险</span>
          <span class="news-value-point">💡 【环球时报驻日本特约记者 初欣 环球时报记者 赵霜】编者的话：中日邦交正常化后，日本主流媒体对华公开攻击一度有所收敛</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/034/827.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 1 日消息，据外媒 The Verge 报道，美国库克县巡回法院书记官办公室的案件管理系统遭遇网络安全事件后陷入瘫痪，办公室暂时全面改用纸质流程处理业务。法院发布的通知显示，从当地时间 11 月 30 日起，所有类型的案件都将由人工处理，直至数据库问题得到解决。此次系统故障源于感恩节当天发生的一起针对法院在线门户的网络安全事件。书记官办公室确认，用户个人信息没有遭到泄露，目前事件仍在调查。系统何时恢复尚未公布，部分业务预计会出现处理延误，但所有法庭听证仍将照常举行。书记官玛丽亚娜 ·T· 斯皮罗普洛斯说：“我们理解这次系统中断可能给公众带来不便。我们的团队正在努力恢复系统的全部功能，在此期间，我们会尽力保障必要的公共服务。感谢各位法院服务使用者的耐心与配合。”这起事件再次" data-title="网络安全事件致案件管理系统瘫痪，美国库克县巡回法院暂时全面改用纸质办公" data-date="12-01 10:15" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-01 10:15</span>
          <span class="news-item-title">网络安全事件致案件管理系统瘫痪，美国库克县巡回法院暂时全面改用纸质办公</span>
          <span class="news-value-point">💡 IT之家 12 月 1 日消息，据外媒 The Verge 报道，美国库克县巡回法院书记官办公室的案件管理系统遭遇网络安全事件后陷入瘫痪，办公室…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/034/826.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 1 日消息，Rockstar Games 表示，在设计《GTA 6》时就已经考虑到游戏的长期生命周期。IT之家注意到，Rockstar 设计副总裁斯蒂芬 · 唐金（Stephen Donkin）在接受 Kotaku 采访时透露，开发团队制作《GTA 6》地图时采用了可拓展的架构，后续如果有需要，就能对地图进行扩容。不过他也提到，这套设计并不是围绕一套非常明确的长期规划打造的，更多是为后续更新留出选择空间。“这张地图是按照长期使用来打造的，设计时考量了诸多因素，”唐金说，“地图里预留了一些区域，未来如果有玩法或者剧情上的需求，我们就可以利用这些地方。”而《GTA 5》的地图最初并没有按照这种可拓展思路开发，不过 Rockstar 后来还是想出办法对其进行了扩充。赌场就是最典" data-title="R 星确认《GTA 6》地图面向长期更新设计，预留扩展空间" data-date="12-01 10:09" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-01 10:09</span>
          <span class="news-item-title">R 星确认《GTA 6》地图面向长期更新设计，预留扩展空间</span>
          <span class="news-value-point">💡 IT之家 12 月 1 日消息，Rockstar Games 表示，在设计《GTA 6》时就已经考虑到游戏的长期生命周期</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-01/10740416.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网杭州12月1日电(张煜欢)30日，高水平推进杭州卫生健康公共服务新闻发布会在杭州举行。会上透露，当地以守护“一老一小”为核心抓手，夯实基层医疗底座，叠加数智与中医药服务优势，同时出台新版普惠托育管理办法，推动优质健康资源下沉基层，让健康杭州建设成果更加公平可及。" data-title="浙江杭州：守护“一老一小”，让健康公共服务“更有感”" data-date="12-01 10:04" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-01 10:04</span>
          <span class="news-item-title">浙江杭州：守护“一老一小”，让健康公共服务“更有感”</span>
          <span class="news-value-point">💡 中新网杭州12月1日电(张煜欢)30日，高水平推进杭州卫生健康公共服务新闻发布会在杭州举行</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/11/30/us/politics/fort-hood-nidal-hasan-execution.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="前少校尼达尔·马利克·哈桑原定于周四被枪决，罪名是2009年在胡德堡枪杀13人。法官给他到6月1日的宽限期，让他提出全面抗辩。" data-title="Judge Delays Execution of Fort Hood Shooter" data-date="12-01 09:41" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-01 09:41</span>
          <span class="news-item-title">法官推迟对胡德堡枪手的处决</span>
          <span class="news-item-title-en">Judge Delays Execution of Fort Hood Shooter</span>
          <span class="news-value-point">💡 前少校尼达尔·马利克·哈桑原定于周四被枪决，罪名是2009年在胡德堡枪杀13人</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-01/10740394.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网12月1日电 据恩施市市场监督管理局微信公众号消息，湖北省恩施市市场监督管理局11月30日晚间发布通报称，近日，恩施市市场监督管理局联合公安机关查处辖区内好囍庆老火锅(松树坪店)、张囍妹市井火锅两家火锅店使用回收油问题。" data-title="湖北恩施通报“两家火锅店共建窝点涉嫌加工回收油”：3人被刑事拘留" data-date="12-01 09:31" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-01 09:31</span>
          <span class="news-item-title">湖北恩施通报“两家火锅店共建窝点涉嫌加工回收油”：3人被刑事拘留</span>
          <span class="news-value-point">💡 中新网12月1日电 据恩施市市场监督管理局微信公众号消息，湖北省恩施市市场监督管理局11月30日晚间发布通报称，近日，恩施市市场监督管理局联合公…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-01/10740399.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="11月30日，联合国教科文组织第21届非遗大会在福建厦门开幕，这是非遗大会首次在中国召开。习近平主席专门发来贺信。" data-title="第一观察｜习近平主席贺信传递非遗保护传承利用的中国智慧" data-date="12-01 09:25" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-01 09:25</span>
          <span class="news-item-title">第一观察｜习近平主席贺信传递非遗保护传承利用的中国智慧</span>
          <span class="news-value-point">💡 11月30日，联合国教科文组织第21届非遗大会在福建厦门开幕，这是非遗大会首次在中国召开</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-01/10740395.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="进入12月，按理说天气应该越来越冷，不过这两天，全国不少地区迎来气温大回暖。比如石家庄，11月30日15时，当地最高气温超过24℃，打破了当地11月下旬历史最高气温纪录。预计未来一周，我国大江南北的气温普遍处于较常年同期偏高的状态，而南方多地也将挑战12月最暖纪录。" data-title="全国多地气温超25℃，为什么大家叫它“坏回暖”？" data-date="12-01 09:19" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-01 09:19</span>
          <span class="news-item-title">全国多地气温超25℃，为什么大家叫它“坏回暖”？</span>
          <span class="news-value-point">💡 进入12月，按理说天气应该越来越冷，不过这两天，全国不少地区迎来气温大回暖</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-01/10740386.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网12月1日电 用人单位没有存放档案资质，员工的档案哪里存放？人社部今日通过官方微信公众号作出解答。" data-title="用人单位没有存放档案资质，员工的档案哪里存放？人社部解答" data-date="12-01 09:18" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-01 09:18</span>
          <span class="news-item-title">用人单位没有存放档案资质，员工的档案哪里存放？人社部解答</span>
          <span class="news-value-point">💡 中新网12月1日电 用人单位没有存放档案资质，员工的档案哪里存放</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-01/10740382.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网12月1日电 据中央气象台网站消息，进入2026年的最后一个月，中央气象台预计，12月上旬，冷空气势弱，我国大部地区气温较常年同期异常偏高，部分地区的气温将接近或突破历史同期极大值。未来三天，雨雪主要集中在新疆北疆和东北地区，4日开始，大范围雨雪将在中东部地区上线。" data-title="中央气象台：12月上旬我国大部地区气温较常年同期偏高" data-date="12-01 09:13" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-01 09:13</span>
          <span class="news-item-title">中央气象台：12月上旬我国大部地区气温较常年同期偏高</span>
          <span class="news-value-point">💡 中新网12月1日电 据中央气象台网站消息，进入2026年的最后一个月，中央气象台预计，12月上旬，冷空气势弱，我国大部地区气温较常年同期异常偏高…</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-01 10:46（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
