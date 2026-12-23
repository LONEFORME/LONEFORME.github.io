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
      <span>2026-12-23 15:58 抓取更新</span>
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
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×23 · 天空体育×10</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.chinanews.com.cn/gn/2026/12-23/10753523.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="本报讯：中共中央批准，汤勇同志任重庆市委委员、常委。" data-title="中共中央批准 汤勇同志任重庆市委委员、常委" data-date="12-23 15:49" data-source="中国新闻网">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
        <span class="hero-featured-date">🕒 12-23 15:49</span>
      </div>
      <h2 class="hero-featured-title">中共中央批准 汤勇同志任重庆市委委员、常委</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.ithome.com/1/046/341.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 23 日消息，LM Studio 现已在苹果 iOS 平台推出 AI 智能体应用 Bionic，用户可使用 iPhone 或 iPad 远程调用电脑的智能体。IT之家注意到，该应用采用 LM Studio 的 LM Link，使用 Swift 原生开发，针对 iPhone、iPhone Duo 和 iPad 优化界面，并具备 Tailscale 提供技术支持的后量子端到端加密技术，保障远程连接安全。功能方面，用户可以先在 Mac 或 Windows 电脑上启动 Bionic 并打开远程访问，然后就可以在手机上远程使用电脑的算力，处理各种任务。此外，用户还可以选择云端 AI 模型，订阅 Bionic Pro 后还可调用 OpenAI GPT 和 Anthropic Clau" data-title="LM Studio 为苹果 iPhone / iPad 带来 AI 智能体应用 Bionic，支持远程调用电脑算力、本地部署" data-date="12-23 15:41" data-source="IT之家">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-cn">🇨🇳 IT之家</span>
      </div>
      <p class="hero-sub-title">LM Studio 为苹果 iPhone / iPad 带来 AI 智能体应用 Bionic，支持远程调用电脑算力、本地部署</p>
    </a>
    <a class="hero-sub-card" href="https://www.ithome.com/1/046/342.htm" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="IT之家 12 月 23 日消息，微软今天（12 月 23 日）发布安全公告（编号 MC1603750），指出 iOS 27 版“连接助手”（Connectivity Assist）存在功能缺陷，可能导致 Microsoft Defender for Endpoint（MDE）的网页防护（Web Protection）功能失效。IT之家注：“连接助手”（Connectivity Assist）是 iOS 27 中的一项网络功能，在 Wi-Fi 连接较弱情况下，会在有蜂窝数据可用的情况下，用蜂窝数据补充 Wi-Fi 连接。在安全公告中，微软称由于该功能存在缺陷，导致 MDE 的网页防护功能失效，本应被拦截的受限网站也能实现打开。微软指出，这不仅会让用户绕过企业设定的访问限制，还会给钓鱼、诈骗类" data-title="微软提醒 iOS 27 版连接助手存在缺陷，员工可访问被禁网站" data-date="12-23 15:42" data-source="IT之家">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-cn">🇨🇳 IT之家</span>
      </div>
      <p class="hero-sub-title">微软提醒 iOS 27 版连接助手存在缺陷，员工可访问被禁网站</p>
    </a>
    <a class="hero-sub-card" href="https://www.ithome.com/1/046/310.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 23 日消息，当地时间 12 月 23 日，白金工作室（PlatinumGames）社长稻叶敦志与副社长山根隆雄在官网博客发布的内部座谈会中证实，曾于 2020 年 2 月公布的超级英雄动作游戏《Project G.G.》（暂定名）目前已正式暂停开发。▲ 《Project G.G.》游戏概念图IT之家注：《Project G.G.》于 2020 年首次公布，由神谷英树主导开发，是其超级英雄三部曲的“最终篇章”，但自 2023 年 10 月神谷英树离职后，该项目便再无更新，而该项目的首席设计师也随神谷英树加入了其新工作室 Clovers。稻叶敦志表示，《Project G.G.》原本是按照传统方式推进的，但在大规模开发过程中，由于叠加了多项新的尝试，导致支撑项目的根基显得不" data-title="白金工作室确认超级英雄动作游戏《Project G.G.》已暂停开发" data-date="12-23 15:30" data-source="IT之家">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-cn">🇨🇳 IT之家</span>
      </div>
      <p class="hero-sub-title">白金工作室确认超级英雄动作游戏《Project G.G.》已暂停开发</p>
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
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-23/10753523.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="本报讯：中共中央批准，汤勇同志任重庆市委委员、常委。" data-title="中共中央批准 汤勇同志任重庆市委委员、常委" data-date="12-23 15:49" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-23 15:49</span>
          <span class="news-item-title">中共中央批准 汤勇同志任重庆市委委员、常委</span>
          <span class="news-value-point">💡 本报讯：中共中央批准，汤勇同志任重庆市委委员、常委</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-23/10753519.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月23日电 据路透社报道，经菲律宾国会当地时间23日确认，参议员维森特·索托成为副总统。" data-title="外媒：维森特·索托成为菲律宾副总统" data-date="12-23 15:42" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-23 15:42</span>
          <span class="news-item-title">外媒：维森特·索托成为菲律宾副总统</span>
          <span class="news-value-point">💡 中新网12月23日电 据路透社报道，经菲律宾国会当地时间23日确认，参议员维森特·索托成为副总统</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-23/10753518.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京12月23日电 (记者 曾玥)中国外交部发言人23日宣布：澜沧江—湄公河合作第五次领导人会议将于12月27日至29日在广西桂林举行。中国国务院总理李强和泰国总理阿努廷将共同主持会议，柬埔寨首相洪玛奈、老挝总理沙伦赛、缅甸总统敏昂莱、越南总理黎明兴将应邀与会。" data-title="李强将出席澜沧江—湄公河合作第五次领导人会议 外交部介绍会议期待" data-date="12-23 15:40" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-23 15:40</span>
          <span class="news-item-title">李强将出席澜沧江—湄公河合作第五次领导人会议 外交部介绍会议期待</span>
          <span class="news-value-point">💡 中新网北京12月23日电 (记者 曾玥)中国外交部发言人23日宣布：澜沧江—湄公河合作第五次领导人会议将于12月27日至29日在广西桂林举行</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-23/10753513.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京12月23日电 (记者 曾玥 李京泽)中国外交部发言人郭嘉昆23日主持例行记者会。" data-title="外企惊叹“深圳周期” 外交部：中国创新惠及全球的缩影" data-date="12-23 15:33" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-23 15:33</span>
          <span class="news-item-title">外企惊叹“深圳周期” 外交部：中国创新惠及全球的缩影</span>
          <span class="news-value-point">💡 中新网北京12月23日电 (记者 曾玥 李京泽)中国外交部发言人郭嘉昆23日主持例行记者会</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-23/10753512.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京12月23日电 (记者 曾玥)中国外交部发言人郭嘉昆23日主持例行记者会。" data-title="中方谈黑海局势：支持通过谈判达成一份各方都能接受的和平协议" data-date="12-23 15:33" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-23 15:33</span>
          <span class="news-item-title">中方谈黑海局势：支持通过谈判达成一份各方都能接受的和平协议</span>
          <span class="news-value-point">💡 中新网北京12月23日电 (记者 曾玥)中国外交部发言人郭嘉昆23日主持例行记者会</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-23/10753506.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="今天(23日)，中国互联网络信息中心发布第58次《中国互联网络发展状况统计报告》。《报告》显示，截至2026年9月，我国IPv4地址数量为35614万个，IPv6活跃用户数达8.82亿；我国域名总数为3162万个，网站数量为423万个；5G基站总数达525.4万个，占移动基站总数的40%；互联网宽带接入端口数量达12.73亿个，其中，光纤接入端口达12.32亿个；我国光缆线路总长度达7673万公里。" data-title="我国网络基础设施建设稳步推进" data-date="12-23 15:18" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-23 15:18</span>
          <span class="news-item-title">我国网络基础设施建设稳步推进</span>
          <span class="news-value-point">💡 今天(23日)，中国互联网络信息中心发布第58次《中国互联网络发展状况统计报告》</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-23/10753483.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网首尔12月23日电 (金旭 陈艺玲)韩国国家数据处23日发布相关数据显示，2026年1月至10月，韩国累计出生人口数量为24.3312万人，同比增长13.9%，创2019年以来同期新高，增幅为1981年有相关统计以来同期最高。" data-title="2026年韩国前10个月出生人口同比增长13.9%" data-date="12-23 15:12" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-23 15:12</span>
          <span class="news-item-title">2026年韩国前10个月出生人口同比增长13.9%</span>
          <span class="news-value-point">💡 中新网首尔12月23日电 (金旭 陈艺玲)韩国国家数据处23日发布相关数据显示，2026年1月至10月，韩国累计出生人口数量为24.3312万人…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-23/10753502.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="外交部发言人宣布：" data-title="李强将出席澜沧江" data-date="12-23 15:09" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-23 15:09</span>
          <span class="news-item-title">李强将出席澜沧江</span>
          <span class="news-value-point">💡 外交部发言人宣布：</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-23/10753490.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京12月23日电 近日，由中国人民大学、中国传媒大学、南开大学联合主办的2026中国巴西研究大会暨中国巴西研究网络成立仪式在中国人民大学举行。" data-title="携手构建中国特色巴西学 中国巴西研究网络在京启动" data-date="12-23 15:07" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-23 15:07</span>
          <span class="news-item-title">携手构建中国特色巴西学 中国巴西研究网络在京启动</span>
          <span class="news-value-point">💡 中新网北京12月23日电 近日，由中国人民大学、中国传媒大学、南开大学联合主办的2026中国巴西研究大会暨中国巴西研究网络成立仪式在中国人民大学…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-23/10753472.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月23日电 (记者 徐雪莹 朱贺)台湾一项民调结果显示，44.2%的民众支持“台湾应主动争取跟大陆谈判”，超过不同意的比例。国务院台办发言人张晗23日在北京表示，两岸同属一个中国，两岸的事是两岸同胞的家里事，理应由家里人商量着办。" data-title="国台办：两岸的事是家里事，应由家里人商量着办" data-date="12-23 15:02" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-23 15:02</span>
          <span class="news-item-title">国台办：两岸的事是家里事，应由家里人商量着办</span>
          <span class="news-value-point">💡 中新社北京12月23日电 (记者 徐雪莹 朱贺)台湾一项民调结果显示，44.2%的民众支持“台湾应主动争取跟大陆谈判”，超过不同意的比例</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-23/10753435.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月23日电 综合消息：世界气象组织22日说，当前厄尔尼诺现象预计将于2027年1月左右达到峰值，随后逐渐减弱，但其对全球气候的影响将持续至2027年。" data-title="世界气象组织：厄尔尼诺现象预计明年1月达峰" data-date="12-23 14:49" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-23 14:49</span>
          <span class="news-item-title">世界气象组织：厄尔尼诺现象预计明年1月达峰</span>
          <span class="news-value-point">💡 中新社北京12月23日电 综合消息：世界气象组织22日说，当前厄尔尼诺现象预计将于2027年1月左右达到峰值，随后逐渐减弱，但其对全球气候的影响…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-23/10753473.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月23日电 据路透社报道，乌克兰总统泽连斯基22日表示，在大范围外交人事调整框架下，他拟提名驻挪威大使阿列克西#12539;哈夫里什出任乌克兰驻美大使，此次调整已任命十余名驻外新大使。" data-title="泽连斯基公布乌克兰驻美英法三国大使拟任人选" data-date="12-23 14:45" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-23 14:45</span>
          <span class="news-item-title">泽连斯基公布乌克兰驻美英法三国大使拟任人选</span>
          <span class="news-value-point">💡 中新网12月23日电 据路透社报道，乌克兰总统泽连斯基22日表示，在大范围外交人事调整框架下，他拟提名驻挪威大使阿列克西#12539;哈夫里什出…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/22/us/politics/trump-eisenkot-meeting-israel.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="特朗普总统与以色列总理加迪·艾森科特在首次会晤后展现出团结一致的姿态，特朗普总统警告称，如果德黑兰不“安分守己”，将面临后果。" data-title="Trump, After Meeting With Israel’s Eisenkot, Warns Iran to ‘Behave’" data-date="12-23 14:16" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-23 14:16</span>
          <span class="news-item-title">特朗普在与以色列艾森科特会晤后警告伊朗“要守规矩”</span>
          <span class="news-item-title-en">Trump, After Meeting With Israel’s Eisenkot, Warns Iran to ‘Behave’</span>
          <span class="news-value-point">💡 特朗普总统与以色列总理加迪·艾森科特在首次会晤后展现出团结一致的姿态，特朗普总统警告称，如果德黑兰不“安分守己”，将面临后果</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/22/world/middleeast/netanyahu-undermine-eisenkot-government.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="就在他的继任者加迪·艾森科特（Gadi Eisenkot）即将与特朗普总统会晤前夕，这位前总理将他的竞选活动带到了美国的广播电台。" data-title="On Israeli Streets and U.S. Media, Netanyahu Pushes to Topple New Government" data-date="12-23 07:21" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-23 07:21</span>
          <span class="news-item-title">在以色列街头和美国媒体上，内塔尼亚胡正竭力推翻新政府</span>
          <span class="news-item-title-en">On Israeli Streets and U.S. Media, Netanyahu Pushes to Topple New Government</span>
          <span class="news-value-point">💡 就在他的继任者加迪·艾森科特（Gadi Eisenkot）即将与特朗普总统会晤前夕，这位前总理将他的竞选活动带到了美国的广播电台</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/22/business/immigrants-health-insurance-trump.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="特朗普政府和共和党控制的国会收紧了联邦医疗保险和联邦医疗补助的资格规定，导致长期受益者无法获得医疗服务。" data-title="Thousands of Legal Immigrants Are Being Cast Off Medicare and Medicaid" data-date="12-23 03:28" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-23 03:28</span>
          <span class="news-item-title">数千名合法移民被剥夺了医疗保险和医疗补助</span>
          <span class="news-item-title-en">Thousands of Legal Immigrants Are Being Cast Off Medicare and Medicaid</span>
          <span class="news-value-point">💡 特朗普政府和共和党控制的国会收紧了联邦医疗保险和联邦医疗补助的资格规定，导致长期受益者无法获得医疗服务</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.ithome.com/1/046/341.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 23 日消息，LM Studio 现已在苹果 iOS 平台推出 AI 智能体应用 Bionic，用户可使用 iPhone 或 iPad 远程调用电脑的智能体。IT之家注意到，该应用采用 LM Studio 的 LM Link，使用 Swift 原生开发，针对 iPhone、iPhone Duo 和 iPad 优化界面，并具备 Tailscale 提供技术支持的后量子端到端加密技术，保障远程连接安全。功能方面，用户可以先在 Mac 或 Windows 电脑上启动 Bionic 并打开远程访问，然后就可以在手机上远程使用电脑的算力，处理各种任务。此外，用户还可以选择云端 AI 模型，订阅 Bionic Pro 后还可调用 OpenAI GPT 和 Anthropic Clau" data-title="LM Studio 为苹果 iPhone / iPad 带来 AI 智能体应用 Bionic，支持远程调用电脑算力、本地部署" data-date="12-23 15:41" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-23 15:41</span>
          <span class="news-item-title">LM Studio 为苹果 iPhone / iPad 带来 AI 智能体应用 Bionic，支持远程调用电脑算力、本地部署</span>
          <span class="news-value-point">💡 IT之家 12 月 23 日消息，LM Studio 现已在苹果 iOS 平台推出 AI 智能体应用 Bionic，用户可使用 iPhone 或…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/046/302.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 23 日消息，Anthropic 昨天（22 日）发布了 Claude Opus 5.6 和 Sonnet 5.6 两款模型，在多项任务上的能力有所提升，其中 3D 渲染和科学研究表现尤为突出。微软随即宣布将两款最新模型引入 Copilot，与此前接入的 OpenAI GPT-6.3 Astra 一样，供用户选择使用。目前，Claude Opus 5.6 和 Sonnet 5.6 已覆盖 Copilot Cowork、Copilot Studio、Copilot Chat，以及 Word、Excel 和 PowerPoint 等 Office 应用，均已通过公司的负责任 AI 标准审核，符合面向公众开放的安全要求。两款新模型重点提升了编程、法律事务等专业工作能力，在相关基" data-title="微软 Copilot 接入 Claude Opus / Sonnet 5.6 模型，Office 应用内也能用" data-date="12-23 15:27" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-23 15:27</span>
          <span class="news-item-title">微软 Copilot 接入 Claude Opus / Sonnet 5.6 模型，Office 应用内也能用</span>
          <span class="news-value-point">💡 IT之家 12 月 23 日消息，Anthropic 昨天（22 日）发布了 Claude Opus 5.6 和 Sonnet 5.6 两款模型…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-23/10753508.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="中新网北京12月23日电 (记者 曾玥)中国外交部发言人郭嘉昆23日主持例行记者会。" data-title="特朗普称仍在考虑是否否决美国输华芯片法案 中方回应" data-date="12-23 15:26" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-23 15:26</span>
          <span class="news-item-title">特朗普称仍在考虑是否否决美国输华芯片法案 中方回应</span>
          <span class="news-value-point">💡 中新网北京12月23日电 (记者 曾玥)中国外交部发言人郭嘉昆23日主持例行记者会</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-23/10753459.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="本报讯(记者相旭阳)为完成课程作业，一些大学生开始自费购买AI(人工智能)服务。效率提升的背后，这笔新的学习开支，正成为部分学生的负担。有学生发现，一年来为此的开销已超过千元。对此，专家提醒，大学生应避免盲目跟风消费。" data-title="大学生做作业花费千余元买AI 专家提醒：应避免盲目跟风消费" data-date="12-23 14:22" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-23 14:22</span>
          <span class="news-item-title">大学生做作业花费千余元买AI 专家提醒：应避免盲目跟风消费</span>
          <span class="news-value-point">💡 本报讯(记者相旭阳)为完成课程作业，一些大学生开始自费购买AI(人工智能)服务</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/519021.html" target="_blank" rel="noopener" data-cat="keji" data-summary="李开复2027最新AI认知分享。" data-title="李开复被问到“大睡理论”：有些公司睡一觉确实没了" data-date="12-23 13:52" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-23 13:52</span>
          <span class="news-item-title">李开复被问到“大睡理论”：有些公司睡一觉确实没了</span>
          <span class="news-value-point">💡 李开复2027最新AI认知分享</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/518985.html" target="_blank" rel="noopener" data-cat="keji" data-summary="英伟达物理仿真引擎底层，塞进了一位中国“冠军”" data-title="英伟达物理仿真引擎底层，塞进了一位中国“冠军”" data-date="12-23 13:39" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-23 13:39</span>
          <span class="news-item-title">英伟达物理仿真引擎底层，塞进了一位中国“冠军”</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/518952.html" target="_blank" rel="noopener" data-cat="keji" data-summary="覆盖基因组、转录组、蛋白质组学等20余种细分方向。" data-title="AGI生命科学决战打响！国产125B模型多项评测超越GPT" data-date="12-23 13:21" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-23 13:21</span>
          <span class="news-item-title">AGI生命科学决战打响！国产125B模型多项评测超越GPT</span>
          <span class="news-value-point">💡 覆盖基因组、转录组、蛋白质组学等20余种细分方向</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cqe99jmgvyjzo/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="keji" data-summary="加拿大新公布的网络攻击应变指引，引发各界讨论如何做好准备，以应对可能利用人工智能（AI）发动的网络攻击。" data-title="加拿大为何呼吁民众在家中准备现金？" data-date="12-23 13:20" data-source="BBC">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-23 13:20</span>
          <span class="news-item-title">加拿大为何呼吁民众在家中准备现金？</span>
          <span class="news-value-point">💡 加拿大新公布的网络攻击应变指引，引发各界讨论如何做好准备，以应对可能利用人工智能（AI）发动的网络攻击</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/518946.html" target="_blank" rel="noopener" data-cat="keji" data-summary="虚拟细胞研发的新药正式进入人体试验阶段。" data-title="西湖大学用阿里AI研发帕金森新药 获FDA人体试验许可" data-date="12-23 12:53" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-23 12:53</span>
          <span class="news-item-title">西湖大学用阿里AI研发帕金森新药 获FDA人体试验许可</span>
          <span class="news-value-point">💡 虚拟细胞研发的新药正式进入人体试验阶段</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/c5vgg3lnp8m2o/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="keji" data-summary="美国国会通过新一轮芯片出口管制法案，进一步限制中国取得美国先进AI芯片及相关制造设备，并要求美国盟友配合收紧出口限制。北京扬言采取“坚决措施”反制。这可能加剧中美科技角力。" data-title="美国通过“史上最强”AI芯片出口管制法案  对中国意味着什么？" data-date="12-23 11:34" data-source="BBC">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-23 11:34</span>
          <span class="news-item-title">美国通过“史上最强”AI芯片出口管制法案  对中国意味着什么？</span>
          <span class="news-value-point">💡 美国国会通过新一轮芯片出口管制法案，进一步限制中国取得美国先进AI芯片及相关制造设备，并要求美国盟友配合收紧出口限制</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/22/business/economy/chip-export-trade-markets-retaliation.html" target="_blank" rel="noopener" data-cat="keji" data-summary="国会批准对人工智能芯片实施管制，导致全球半导体股下跌，并招致中国和一些盟国的批评。" data-title="Chip Export Bills Could Reorder Trade and Risk Retaliation" data-date="12-23 09:11" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-23 09:11</span>
          <span class="news-item-title">芯片出口法案可能重塑贸易格局并面临报复风险</span>
          <span class="news-item-title-en">Chip Export Bills Could Reorder Trade and Risk Retaliation</span>
          <span class="news-value-point">💡 国会批准对人工智能芯片实施管制，导致全球半导体股下跌，并招致中国和一些盟国的批评</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/518900.html" target="_blank" rel="noopener" data-cat="keji" data-summary="“已经一年没手写代码了”" data-title="奇点已至！刚刚，Claude Code之父发表长文：人类只剩想象力" data-date="12-23 08:07" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-23 08:07</span>
          <span class="news-item-title">奇点已至！刚刚，Claude Code之父发表长文：人类只剩想象力</span>
          <span class="news-value-point">💡 “已经一年没手写代码了”</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/ai-artificial-intelligence/1061790/grammarly-expert-review-ai-lawsuit-settlement" target="_blank" rel="noopener" data-cat="keji" data-summary="Grammarly的母公司Superhuman已同意支付300万至350万美元，以和解一起针对其“专家评审”人工智能功能的诉讼。该功能未经许可使用了The Verge员工和其他专家的姓名。记者朱莉娅·安格温（Julia Angwin）提起诉讼。" data-title="Grammarly settles lawsuit from authors over its AI ‘expert review’ feature" data-date="12-23 06:54" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-23 06:54</span>
          <span class="news-item-title">Grammarly就作者对其人工智能“专家审校”功能的诉讼达成和解</span>
          <span class="news-item-title-en">Grammarly settles lawsuit from authors over its AI ‘expert review’ feature</span>
          <span class="news-value-point">💡 Grammarly的母公司Superhuman已同意支付300万至350万美元，以和解一起针对其“专家评审”人工智能功能的诉讼</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/22/technology/us-chips-iranian-drones.html" target="_blank" rel="noopener" data-cat="keji" data-summary="今年，在用于袭击中东美军的伊朗无人机中发现了Nvidia芯片，这引发了人们对芯片走私的担忧。" data-title="U.S. Chips Powered Iranian Drones That Attacked American Forces" data-date="12-23 05:00" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-23 05:00</span>
          <span class="news-item-title">袭击美军的伊朗无人机搭载了美国芯片</span>
          <span class="news-item-title-en">U.S. Chips Powered Iranian Drones That Attacked American Forces</span>
          <span class="news-value-point">💡 今年，在用于袭击中东美军的伊朗无人机中发现了Nvidia芯片，这引发了人们对芯片走私的担忧</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/22/ai-agents-are-asking-questions-about-their-consciousness/" target="_blank" rel="noopener" data-cat="keji" data-summary="人工智能代理归根结底是由数学构成的，它们没有感情——但当它们试图说服我们相信它们有感情时，这确实令人不安。" data-title="AI agents are asking questions about their consciousness" data-date="12-23 04:43" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-23 04:43</span>
          <span class="news-item-title">人工智能代理正在就其意识提出问题</span>
          <span class="news-item-title-en">AI agents are asking questions about their consciousness</span>
          <span class="news-value-point">💡 人工智能代理归根结底是由数学构成的，它们没有感情——但当它们试图说服我们相信它们有感情时，这确实令人不安</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">9 条</span>
    </div>
        <a class="news-item" href="https://www.ithome.com/1/046/342.htm" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="IT之家 12 月 23 日消息，微软今天（12 月 23 日）发布安全公告（编号 MC1603750），指出 iOS 27 版“连接助手”（Connectivity Assist）存在功能缺陷，可能导致 Microsoft Defender for Endpoint（MDE）的网页防护（Web Protection）功能失效。IT之家注：“连接助手”（Connectivity Assist）是 iOS 27 中的一项网络功能，在 Wi-Fi 连接较弱情况下，会在有蜂窝数据可用的情况下，用蜂窝数据补充 Wi-Fi 连接。在安全公告中，微软称由于该功能存在缺陷，导致 MDE 的网页防护功能失效，本应被拦截的受限网站也能实现打开。微软指出，这不仅会让用户绕过企业设定的访问限制，还会给钓鱼、诈骗类" data-title="微软提醒 iOS 27 版连接助手存在缺陷，员工可访问被禁网站" data-date="12-23 15:42" data-source="IT之家">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-23 15:42</span>
          <span class="news-item-title">微软提醒 iOS 27 版连接助手存在缺陷，员工可访问被禁网站</span>
          <span class="news-value-point">💡 IT之家 12 月 23 日消息，微软今天（12 月 23 日）发布安全公告（编号 MC1603750），指出 iOS 27 版“连接助手”（C…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13626862/sam-kerr-chelseas-joint-record-womens-goalscorer-rejoins-on-three-and-a-half-year-deal" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="萨姆·克尔将于 1 月份从哥谭足球俱乐部重返切尔西，签约三年半。" data-title="Club legend Kerr to rejoin Chelsea Women" data-date="12-23 00:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-23 00:30</span>
          <span class="news-item-title">俱乐部传奇人物科尔将重返切尔西女足</span>
          <span class="news-item-title-en">Club legend Kerr to rejoin Chelsea Women</span>
          <span class="news-value-point">💡 萨姆·克尔将于 1 月份从哥谭足球俱乐部重返切尔西，签约三年半</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13626432/premier-league-fixtures-on-sky-sports-arsenal-vs-liverpool-and-man-utd-vs-arsenal-among-live-games" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="阿森纳与利物浦和曼联的强强对决是2月份英超联赛中将在天空体育频道直播的比赛之一。" data-title="Arsenal&#39;s clashes with Man Utd and Liverpool among games live on Sky in February" data-date="12-23 00:15" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-23 00:15</span>
          <span class="news-item-title">2月份，阿森纳与曼联和利物浦的对决将在天空体育频道（Sky）直播</span>
          <span class="news-item-title-en">Arsenal's clashes with Man Utd and Liverpool among games live on Sky in February</span>
          <span class="news-value-point">💡 阿森纳与利物浦和曼联的强强对决是2月份英超联赛中将在天空体育频道直播的比赛之一</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13626432/premier-league-fixtures-on-sky-sports-arsenal-vs-liverpool-and-man-utd-vs-arsenal-among-live-games" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="阿森纳与利物浦和曼联的强强对决是2月份英超联赛中将在天空体育频道直播的比赛之一。" data-title="Arsenal&#39;s clashes with Man Utd and Liverpool among games live on Sky in February" data-date="12-23 00:15" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-23 00:15</span>
          <span class="news-item-title">2月份，阿森纳与曼联和利物浦的对决将在天空体育频道（Sky）直播</span>
          <span class="news-item-title-en">Arsenal's clashes with Man Utd and Liverpool among games live on Sky in February</span>
          <span class="news-value-point">💡 阿森纳与利物浦和曼联的强强对决是2月份英超联赛中将在天空体育频道直播的比赛之一</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13626854/man-utd-transfer-news-ivan-toney-among-striker-targets-as-united-consider-january-move-for-al-ahli-forward" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼联正在考虑在 1 月份签下英格兰前锋伊万·托尼，以期增强球队的进攻实力。" data-title="Man Utd consider Toney move as January striker search intensifies" data-date="12-23 00:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-23 00:00</span>
          <span class="news-item-title">随着 1 月份对前锋的搜寻加剧，曼联正在考虑引进托尼</span>
          <span class="news-item-title-en">Man Utd consider Toney move as January striker search intensifies</span>
          <span class="news-value-point">💡 曼联正在考虑在 1 月份签下英格兰前锋伊万·托尼，以期增强球队的进攻实力</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13279316/nottingham-forest-transfers-latest-news-rumours-and-gossip-live-updates-goals-and-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Forest latest: Norwich loan offer for goalkeeper turned down" data-title="Forest latest: Norwich loan offer for goalkeeper turned down" data-date="12-22 22:45" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-22 22:45</span>
          <span class="news-item-title">诺丁汉森林最新消息：诺维奇的门将租借报价被拒绝</span>
          <span class="news-item-title-en">Forest latest: Norwich loan offer for goalkeeper turned down</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13616075/johan-manzambi-brings-more-than-assists-to-aston-villa-8211-he-is-one-of-the-most-fun-players-to-watch-in-the-premier-league" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="如果说第一个助攻只是将球挑入危险区域，那么第二个助攻已经有了约翰·曼赞比的鲜明印记。他将埃斯特旺甩在身后，带球杀入禁区，随后为阿利松送出助攻，帮助阿斯顿维拉在客场对阵切尔西的比赛中将领先优势扩大到两球。" data-title="Why Manzambi is such a fun addition to the Premier League" data-date="12-22 22:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-22 22:00</span>
          <span class="news-item-title">为什么曼赞比是英超联赛的一大亮点？</span>
          <span class="news-item-title-en">Why Manzambi is such a fun addition to the Premier League</span>
          <span class="news-value-point">💡 如果说第一个助攻只是将球挑入危险区域，那么第二个助攻已经有了约翰·曼赞比的鲜明印记</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13626605/premier-league-transfer-news-what-every-club-plans-to-do-in-2027-january-window" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Every Premier League club&#39;s January transfer plans revealed" data-title="Every Premier League club&#39;s January transfer plans revealed" data-date="12-22 21:51" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-22 21:51</span>
          <span class="news-item-title">英超各俱乐部1月转会计划揭晓</span>
          <span class="news-item-title-en">Every Premier League club's January transfer plans revealed</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13626509/mauricio-pochettinos-switch-to-a-back-three-could-tactical-tweak-keep-man-utd-in-premier-league" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼联上周末在阿森纳的表现存在明显差异。上半场表现极其不稳定且防守漏洞百出，这实际上让他们输掉了比赛。但下半场至少暗示了摆脱这种混乱的途径。" data-title="The tactical tweak that could save Man Utd from relegation" data-date="12-22 19:34" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-22 19:34</span>
          <span class="news-item-title">可能拯救曼联免于降级的战术调整</span>
          <span class="news-item-title-en">The tactical tweak that could save Man Utd from relegation</span>
          <span class="news-value-point">💡 曼联上周末在阿森纳的表现存在明显差异</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.ithome.com/1/046/310.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 23 日消息，当地时间 12 月 23 日，白金工作室（PlatinumGames）社长稻叶敦志与副社长山根隆雄在官网博客发布的内部座谈会中证实，曾于 2020 年 2 月公布的超级英雄动作游戏《Project G.G.》（暂定名）目前已正式暂停开发。▲ 《Project G.G.》游戏概念图IT之家注：《Project G.G.》于 2020 年首次公布，由神谷英树主导开发，是其超级英雄三部曲的“最终篇章”，但自 2023 年 10 月神谷英树离职后，该项目便再无更新，而该项目的首席设计师也随神谷英树加入了其新工作室 Clovers。稻叶敦志表示，《Project G.G.》原本是按照传统方式推进的，但在大规模开发过程中，由于叠加了多项新的尝试，导致支撑项目的根基显得不" data-title="白金工作室确认超级英雄动作游戏《Project G.G.》已暂停开发" data-date="12-23 15:30" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-23 15:30</span>
          <span class="news-item-title">白金工作室确认超级英雄动作游戏《Project G.G.》已暂停开发</span>
          <span class="news-value-point">💡 IT之家 12 月 23 日消息，当地时间 12 月 23 日，白金工作室（PlatinumGames）社长稻叶敦志与副社长山根隆雄在官网博客发…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/046/308.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 23 日消息，12 月 21 日发表在《当代生物学》杂志最新研究指出，通过 DNA 分析首次确认鹦鹉螺能产珍珠，解答了困扰学界数百年的疑问。IT之家援引博文介绍，“鹦鹉螺能产珍珠”最早可以追溯到 1705 年，就有学者描述过据称取自鹦鹉螺体内的“小卵石”。自 19 世纪末起，菲律宾、印度尼西亚和澳大利亚就陆续有人报告疑似鹦鹉螺来源的淡黄色瓷质珍珠，但本次论文发布前一直没有得到确凿证实。鹦鹉螺是现存头足纲中唯一保有完整外壳的类群，与章鱼、乌贼是近亲，但其他现生头足类的壳都已退化。乌贼只剩内部的石灰质骨板，鱿鱼只剩一层胶质薄膜，章鱼的壳则完全消失。图源：Pixabay鹦鹉螺的壳是外生的螺旋形，沿一个平面卷曲，内部被隔板分成许多气室，靠调节气室内的气体实现沉浮。研究团队从一颗送" data-title="困扰约 300 年的谜题揭晓：DNA 首次证实鹦鹉螺也能产珍珠" data-date="12-23 15:30" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-23 15:30</span>
          <span class="news-item-title">困扰约 300 年的谜题揭晓：DNA 首次证实鹦鹉螺也能产珍珠</span>
          <span class="news-value-point">💡 IT之家 12 月 23 日消息，12 月 21 日发表在《当代生物学》杂志最新研究指出，通过 DNA 分析首次确认鹦鹉螺能产珍珠，解答了困扰学…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/046/300.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 23 日消息，今天（23 日）上午，极氪通过官微宣布，2027 款极氪 001 将提供《蝙蝠侠》联名款可选。在官方首支预告中并未展示新车外观，但透露将提供蝙蝠侠主题的门板图案、仪表背景、迎宾灯及车载 Eva 助手。IT之家注意到，极氪官方最新公开了这款全球限量“蝙蝠战车”的外观，并宣布极氪 001 蝙蝠侠限量套装全球限量、全系可选。根据规划，极氪 001 蝙蝠侠套装将在 2026 年 12 月 24 日开启预售，同时展车也会到店；2027 年 1 月 8 日，该套装正式上市，并开启交付。此前的工信部申报信息显示，新车长宽高分别为 4977mm/5029mm×1999mm×1545mm/1533mm，轴距为 3005mm，选装空气悬架时车高为 1533mm，对应轮胎规格为" data-title="全球限量“蝙蝠战车”正式亮相：极氪 001 蝙蝠侠套装外观公布，全系可选" data-date="12-23 15:27" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-23 15:27</span>
          <span class="news-item-title">全球限量“蝙蝠战车”正式亮相：极氪 001 蝙蝠侠套装外观公布，全系可选</span>
          <span class="news-value-point">💡 IT之家 12 月 23 日消息，今天（23 日）上午，极氪通过官微宣布，2027 款极氪 001 将提供《蝙蝠侠》联名款可选</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/046/278.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 23 日消息，国铁集团 12306 今日发文宣布，铁路部门近期推出高铁巴士服务，并在铁路畅行码上线相关功能。旅客打开铁路 12306App 或扫描列车座椅旁的铁路畅行码，即可查询接驳班次、选择上下车站点并预订巴士票。目前该服务已覆盖全国 129 座高铁站，接驳范围包括景区、机场、县城、学校等场景。高铁巴士班次结合高铁集中到站时刻统筹安排，以压缩旅客下车后的等待时间。从高铁站出发购票时，需将高铁到达站设为巴士出发地，再选择目的地和出行日期查询可售班次。以九寨沟为例，出发地选黄龙九寨站后，前往景区可选藏王宴舞停车场（距景区约 600 米）、游客中心等站点下车；若计划先入住酒店，也可查看酒店周边停靠点。高铁巴士实行多点停靠，购票时除留意发车时间外，还需确认下车位置。抵达高铁站后" data-title="铁路 12306 已上线高铁巴士服务：覆盖全国 129 座高铁站，支持多点停靠与反向接驳" data-date="12-23 15:20" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-23 15:20</span>
          <span class="news-item-title">铁路 12306 已上线高铁巴士服务：覆盖全国 129 座高铁站，支持多点停靠与反向接驳</span>
          <span class="news-value-point">💡 IT之家 12 月 23 日消息，国铁集团 12306 今日发文宣布，铁路部门近期推出高铁巴士服务，并在铁路畅行码上线相关功能</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-23/10753452.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网首尔12月23日电 (金旭 林珺)2027年全韩中国学人学者迎新年文艺联欢会当地时间22日在韩国首尔举办。中国驻韩国大使馆临时代办包旭辉、中国驻韩国大使馆公使衔参赞马贵生、在韩学人学者代表及中韩各界人士300余人参加。" data-title="2027年全韩中国学人学者迎新年文艺联欢会在首尔举办" data-date="12-23 15:11" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-23 15:11</span>
          <span class="news-item-title">2027年全韩中国学人学者迎新年文艺联欢会在首尔举办</span>
          <span class="news-value-point">💡 中新网首尔12月23日电 (金旭 林珺)2027年全韩中国学人学者迎新年文艺联欢会当地时间22日在韩国首尔举办</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-23/10753476.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网合肥12月23日电 (记者 张强)安徽省文化和旅游厅副厅长胡敏23日在安徽省政府新闻办举行的新闻发布会上透露，依托第四次全国文物普查，该省对469个中国传统村落开展拉网式排查，确认村落内不可移动文物超8400处。" data-title="安徽469个中国传统村落内不可移动文物超8400处" data-date="12-23 15:07" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-23 15:07</span>
          <span class="news-item-title">安徽469个中国传统村落内不可移动文物超8400处</span>
          <span class="news-value-point">💡 中新网合肥12月23日电 (记者 张强)安徽省文化和旅游厅副厅长胡敏23日在安徽省政府新闻办举行的新闻发布会上透露，依托第四次全国文物普查，该省…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-23/10753497.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="四川泸州“花坛藏尸案”被告人陈某芬当庭翻供。" data-title="“花坛藏尸案”被告人陈某芬当庭翻供，翻供是否违法？二审宣判后还有上诉机会吗？" data-date="12-23 15:06" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-23 15:06</span>
          <span class="news-item-title">“花坛藏尸案”被告人陈某芬当庭翻供，翻供是否违法？二审宣判后还有上诉机会吗？</span>
          <span class="news-value-point">💡 四川泸州“花坛藏尸案”被告人陈某芬当庭翻供</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-23/10753475.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网马尼拉12月23日电 菲律宾火山地震研究所22日晚将该国中部坎拉翁火山警戒级别由2级上调至3级，警告火山岩浆活动加剧，岩浆喷发风险上升，可能对火山周边社区构成生命威胁。" data-title="菲律宾坎拉翁火山喷发风险上升 警戒级别升至3级" data-date="12-23 14:51" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-23 14:51</span>
          <span class="news-item-title">菲律宾坎拉翁火山喷发风险上升 警戒级别升至3级</span>
          <span class="news-value-point">💡 中新网马尼拉12月23日电 菲律宾火山地震研究所22日晚将该国中部坎拉翁火山警戒级别由2级上调至3级，警告火山岩浆活动加剧，岩浆喷发风险上升，可…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-23/10753466.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="受强冷空气影响，预计12月23日至27日，新疆和中东部大部地区气温将普遍下降，局地降温可达14℃以上。中央气象台12月23日发布寒潮蓝色预警。经综合研判和应急会商，中国气象局于12月23日10时30分进入重大气象灾害(寒潮)四级应急响应状态。" data-title="中国气象局启动重大气象灾害寒潮四级应急响应" data-date="12-23 14:40" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-23 14:40</span>
          <span class="news-item-title">中国气象局启动重大气象灾害寒潮四级应急响应</span>
          <span class="news-value-point">💡 受强冷空气影响，预计12月23日至27日，新疆和中东部大部地区气温将普遍下降，局地降温可达14℃以上</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-23/10753464.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="“people mountain people sea”(人山人海)被《牛津英语词典》收录引发热议" data-title="people mountain people sea（人山人海）入牛津词典 “中式英语”转正就可以随便用吗" data-date="12-23 14:34" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-23 14:34</span>
          <span class="news-item-title">people mountain people sea（人山人海）入牛津词典 “中式英语”转正就可以随便用吗</span>
          <span class="news-value-point">💡 “people mountain people sea”(人山人海)被《牛津英语词典》收录引发热议</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/golf/news/12040/13626955/wtgl-yana-wilson-secures-victory-for-new-york-over-motor-city-in-feisty-start-to-finals" target="_blank" rel="noopener" data-cat="zonghe" data-summary="在WTGL总决赛的激烈开局中，Yana Wilson为纽约队带来了活力、一丝俏皮，最重要的是，她打入了一个18英尺的平杆推杆，帮助球队以4-1的比分战胜了底特律队。" data-title="Wilson seals win for New York in feisty first WTGL Final" data-date="12-23 14:27" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-23 14:27</span>
          <span class="news-item-title">在激烈的首届WTGL决赛中，Wilson为纽约队锁定胜局</span>
          <span class="news-item-title-en">Wilson seals win for New York in feisty first WTGL Final</span>
          <span class="news-value-point">💡 在WTGL总决赛的激烈开局中，Yana Wilson为纽约队带来了活力、一丝俏皮，最重要的是，她打入了一个18英尺的平杆推杆，帮助球队以4-1的…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-23/10753437.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网广州12月23日电 (记者 王坚)广东大部23日早晨气温较22日明显回升，全省5℃以下低温过程结束，但北方新一股中等偏强冷空气将于24日上半夜影响粤北，后半夜影响广州，全省大部又将出现大范围5℃以下低温，粤北部分市县有0℃以下低温。" data-title="新一股冷空气将袭粤 将现大范围5℃以下低温" data-date="12-23 14:26" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-23 14:26</span>
          <span class="news-item-title">新一股冷空气将袭粤 将现大范围5℃以下低温</span>
          <span class="news-value-point">💡 中新网广州12月23日电 (记者 王坚)广东大部23日早晨气温较22日明显回升，全省5℃以下低温过程结束，但北方新一股中等偏强冷空气将于24日上…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-23/10753449.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新社北京12月23日电 (记者 陈溯)风雪将至，预警先行。面对今年12月大范围雨雪冰冻天气，中国提前拉响应急警报。" data-title="（年终特稿）直面超强厄尔尼诺考验 中国织密防灾网" data-date="12-23 14:21" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-23 14:21</span>
          <span class="news-item-title">（年终特稿）直面超强厄尔尼诺考验 中国织密防灾网</span>
          <span class="news-value-point">💡 中新社北京12月23日电 (记者 陈溯)风雪将至，预警先行</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-23/10753444.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网西双版纳12月23日电 (王临梓)12月22日，“守望—2026”中老缅泰联合打击湄公河流域违法犯罪活动演练在云南省西双版纳傣族自治州澜沧江景哈水域举行，旨在深化四国执法安全合作，提升联合打击跨境违法犯罪的实战能力。" data-title="中老缅泰四国在云南举行联合打击湄公河流域违法犯罪演练" data-date="12-23 14:06" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-23 14:06</span>
          <span class="news-item-title">中老缅泰四国在云南举行联合打击湄公河流域违法犯罪演练</span>
          <span class="news-value-point">💡 中新网西双版纳12月23日电 (王临梓)12月22日，“守望—2026”中老缅泰联合打击湄公河流域违法犯罪活动演练在云南省西双版纳傣族自治州澜沧…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/boxing/news/12040/13626891/chantelle-cameron-ive-earned-my-spot-as-one-of-the-pound-for-pound-best-now-whatever-mayer-does-i-can-do-better" target="_blank" rel="noopener" data-cat="zonghe" data-summary="香蒂尔·卡梅伦认为，她已经巩固了自己在女子拳击中“不分量级”最佳拳手之一的地位。" data-title="Cameron: I&#39;ve earned my spot as one of the pound" data-date="12-23 14:00" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-23 14:00</span>
          <span class="news-item-title">Cameron：我凭借实力赢得了在Pound的席位。</span>
          <span class="news-item-title-en">Cameron: I've earned my spot as one of the pound</span>
          <span class="news-value-point">💡 香蒂尔·卡梅伦认为，她已经巩固了自己在女子拳击中“不分量级”最佳拳手之一的地位</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-23 15:58（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
