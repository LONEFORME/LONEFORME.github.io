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
      <span>2026-12-03 17:18 抓取更新</span>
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
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×24 · IT之家×10</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.chinanews.com.cn/gn/2026/12-03/10742096.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社南宁12月3日电 (记者 蒋雪林)“回顾三年咖啡节与两岸咖啡交流，最大收获不是办了多少场活动，而是透过一杯咖啡创造很多桂台两地原本不曾有过的连结与可能。”在邕(南宁的简称)创业的台青赵培渊说。" data-title="一杯咖啡串起桂台两地情" data-date="12-03 17:01" data-source="中国新闻网">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
        <span class="hero-featured-date">🕒 12-03 17:01</span>
      </div>
      <h2 class="hero-featured-title">一杯咖啡串起桂台两地情</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.ithome.com/1/036/430.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 3 日消息，《日经亚洲》今日报道称，联发科技 (MediaTek) 与电装 (DENSO) 共同开发的定制舱驾一体车用 SoC 商业化前途未卜，最大潜在客户丰田的态度是该芯片未来的关键。此合作项目于 2025 年末宣布。消息人士表示，这款台积电 3nm 芯片已经顺利完成研发，没有出现任何工程或性能问题。该芯片支持多传感器融合、车载通信以及 OTA 更新，开发耗资数亿美元。然而，丰田汽车表示可能不会采用这一芯片。知情人士透露，丰田倾向于由两颗芯片分别负责先进辅助驾驶系统与智能座舱系统，这能赋予其更大灵活度；丰田也一直通过与电装的合资企业 MIRISE 开发自己的 ADAS 芯片。参考https://asia.nikkei.com/business/automobiles/m" data-title="消息称联发科技 - 电装合作舱驾一体车用芯片商业化前途未卜，丰田态度成关键" data-date="12-03 17:06" data-source="IT之家">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-cn">🇨🇳 IT之家</span>
      </div>
      <p class="hero-sub-title">消息称联发科技 - 电装合作舱驾一体车用芯片商业化前途未卜，丰田态度成关键</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/football/live-blog/12040/13576553/ref-watch-premier-league-weekend-reaction-live-dermot-gallagher-assesses-the-big-refereeing-decisions" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Ref Watch: Send us your questions for Dermot ahead of today&#39;s show at 11am on SSN" data-title="Ref Watch: Send us your questions for Dermot ahead of today&#39;s show at 11am on SSN" data-date="12-03 15:35" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">Ref Watch: Send us your questions for Dermot ahead of today's show at 11am on SSN</p>
    </a>
    <a class="hero-sub-card" href="https://www.ithome.com/1/036/439.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 3 日消息，社交媒体 Instagram 近日宣布，未标注的逼真 AI 生成内容将不再获得平台推荐。Instagram 表示，未对 AI 生成内容进行标注的创作者将收到通知，告知其内容的传播范围已受到限制。若想重新获得平台推荐，需要主动声明内容由 AI 生成。如果认为平台判定有误，用户可以申请复审。对于反复发布未标注 AI 内容的创作者，Instagram 还可能取消其个人主页的推荐资格。同时，用户如今在 Instagram 发布帖子或 Reels 短视频之前，系统会检测文件中的 AI 标识信息弹出通知，推荐用户加上 AI 生成标识。IT之家注意到，Instagram 从 2024 年开始引入 AI 生成内容标识。但此前，这套系统主要依赖创作者主动声明，或通过 C2PA" data-title="Instagram 出手整治逼真 AI 内容：未标注将被限流" data-date="12-03 17:12" data-source="IT之家">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-cn">🇨🇳 IT之家</span>
      </div>
      <p class="hero-sub-title">Instagram 出手整治逼真 AI 内容：未标注将被限流</p>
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
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-03/10742096.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社南宁12月3日电 (记者 蒋雪林)“回顾三年咖啡节与两岸咖啡交流，最大收获不是办了多少场活动，而是透过一杯咖啡创造很多桂台两地原本不曾有过的连结与可能。”在邕(南宁的简称)创业的台青赵培渊说。" data-title="一杯咖啡串起桂台两地情" data-date="12-03 17:01" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-03 17:01</span>
          <span class="news-item-title">一杯咖啡串起桂台两地情</span>
          <span class="news-value-point">💡 中新社南宁12月3日电 (记者 蒋雪林)“回顾三年咖啡节与两岸咖啡交流，最大收获不是办了多少场活动，而是透过一杯咖啡创造很多桂台两地原本不曾有过…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-03/10742105.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="认知工作室 | 漫评：“一拖再拖”" data-title="漫评：“一拖再拖”" data-date="12-03 16:55" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-03 16:55</span>
          <span class="news-item-title">漫评：“一拖再拖”</span>
          <span class="news-value-point">💡 认知工作室 | 漫评：“一拖再拖”</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-03/10742074.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月3日电 据青海省纪委监委消息：青海省文化和旅游厅原二级巡视员方明涉嫌严重违纪违法，目前正接受青海省纪委监委纪律审查和监察调查。" data-title="青海省文化和旅游厅原二级巡视员方明接受审查调查" data-date="12-03 16:40" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-03 16:40</span>
          <span class="news-item-title">青海省文化和旅游厅原二级巡视员方明接受审查调查</span>
          <span class="news-value-point">💡 中新网12月3日电 据青海省纪委监委消息：青海省文化和旅游厅原二级巡视员方明涉嫌严重违纪违法，目前正接受青海省纪委监委纪律审查和监察调查</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-03/10742057.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社天津12月3日电 (记者 周亚强)记者3日从南开大学获悉，中国团队领衔的一项研究首次系统量化全球医学证据不均衡成因。研究显示，临床试验资源高度集中于全球北方国家，加剧全球医学知识资源不平等，建议推动全球南方国家广泛参与临床试验。" data-title="中国团队领衔首次量化全球医学证据不均衡成因" data-date="12-03 16:34" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-03 16:34</span>
          <span class="news-item-title">中国团队领衔首次量化全球医学证据不均衡成因</span>
          <span class="news-value-point">💡 中新社天津12月3日电 (记者 周亚强)记者3日从南开大学获悉，中国团队领衔的一项研究首次系统量化全球医学证据不均衡成因</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-03/10742041.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月3日电 据黑龙江省纪委监委消息：日前，经黑龙江省委批准，黑龙江省纪委监委对哈尔滨医科大学原党委书记张斌严重违纪违法问题进行了立案审查调查。" data-title="哈尔滨医科大学原党委书记张斌被“双开”" data-date="12-03 16:23" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-03 16:23</span>
          <span class="news-item-title">哈尔滨医科大学原党委书记张斌被“双开”</span>
          <span class="news-value-point">💡 中新网12月3日电 据黑龙江省纪委监委消息：日前，经黑龙江省委批准，黑龙江省纪委监委对哈尔滨医科大学原党委书记张斌严重违纪违法问题进行了立案审查…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-03/10742039.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月3日电 据中央纪委国家监委驻国家税务总局纪检监察组、河南省纪委监委消息：国家税务总局郑州市税务局原督办杨立平涉嫌严重违纪违法，目前正接受中央纪委国家监委驻国家税务总局纪检监察组纪律审查和河南省商丘市监察委员会监察调查。" data-title="国家税务总局郑州市税务局原督办杨立平接受审查调查" data-date="12-03 16:22" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-03 16:22</span>
          <span class="news-item-title">国家税务总局郑州市税务局原督办杨立平接受审查调查</span>
          <span class="news-value-point">💡 中新网12月3日电 据中央纪委国家监委驻国家税务总局纪检监察组、河南省纪委监委消息：国家税务总局郑州市税务局原督办杨立平涉嫌严重违纪违法，目前正…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-03/10742037.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社广州12月3日电 (记者 蔡敏婕)“国际科技创新合作不会呈现理想化的无摩擦全球化。”中国可持续发展研究会理事长李萌3日在广州表示，世界各国有足够的合作空间，在基础科学中共同探索物质世界和生命世界的起源和规律；在民生普惠领域，把更实用的技术留给需要的国家、需要的人群，造福全球。" data-title="跨越科技合作“高墙”：海内外专家共探“修桥”之道" data-date="12-03 16:19" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-03 16:19</span>
          <span class="news-item-title">跨越科技合作“高墙”：海内外专家共探“修桥”之道</span>
          <span class="news-value-point">💡 中新社广州12月3日电 (记者 蔡敏婕)“国际科技创新合作不会呈现理想化的无摩擦全球化</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-03/10742042.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="12月2日，部分日本民众在东京有乐町车站前举行集会，反对日本政府推动修改“无核三原则”、持续增加防卫费等动向。集会参加者表示，日本政府忽视国内民生问题，应切实保障民众生活，恪守和平宪法。" data-title="日本民众集会 反对政府增加防卫费等动向" data-date="12-03 16:18" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-03 16:18</span>
          <span class="news-item-title">日本民众集会 反对政府增加防卫费等动向</span>
          <span class="news-value-point">💡 12月2日，部分日本民众在东京有乐町车站前举行集会，反对日本政府推动修改“无核三原则”、持续增加防卫费等动向</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-03/10742047.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="随着冬季来临，西班牙部分地区近期出现降温和霜冻天气，马德里周边山区也出现降雪。在刚刚结束的“黑色星期五”促销季，中国制造的保暖和取暖用品受到西班牙消费者的青睐。" data-title="“暖”出圈！又一国产“神器”海外爆单" data-date="12-03 16:16" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-03 16:16</span>
          <span class="news-item-title">“暖”出圈！又一国产“神器”海外爆单</span>
          <span class="news-value-point">💡 随着冬季来临，西班牙部分地区近期出现降温和霜冻天气，马德里周边山区也出现降雪</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-03/10742033.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月3日电 12月3日，中共中央政治局委员、外交部长王毅在北京同卢森堡副首相兼外交大臣贝泰尔会谈。" data-title="王毅同卢森堡副首相兼外交大臣贝泰尔会谈" data-date="12-03 16:12" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-03 16:12</span>
          <span class="news-item-title">王毅同卢森堡副首相兼外交大臣贝泰尔会谈</span>
          <span class="news-value-point">💡 中新社北京12月3日电 12月3日，中共中央政治局委员、外交部长王毅在北京同卢森堡副首相兼外交大臣贝泰尔会谈</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-03/10742023.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京12月3日电 综合消息：海地公共卫生和人口部当地时间2日在社交媒体发布公告称，海地国立大学医院启动第一阶段恢复运营。该医院此前因武装团伙袭击关闭近三年。" data-title="海地最大公立医院重新开放 此前两次重启均遭暴力袭击" data-date="12-03 15:51" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-03 15:51</span>
          <span class="news-item-title">海地最大公立医院重新开放 此前两次重启均遭暴力袭击</span>
          <span class="news-value-point">💡 中新网北京12月3日电 综合消息：海地公共卫生和人口部当地时间2日在社交媒体发布公告称，海地国立大学医院启动第一阶段恢复运营</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-03/10742008.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="当地时间12月3日，世界气象组织发布最新厄尔尼诺与拉尼娜现象预测报告指出，本轮厄尔尼诺现象是自1950年有现代观测记录以来最强的一次，预计于今年12月至明年1月达到峰值，并将至少持续至2027年3月。即使其强度减弱，对全球气温、降水及海洋生态系统的影响仍将持续较长时间。" data-title="世界气象组织：有记录以来最强厄尔尼诺预计持续至2027年3月" data-date="12-03 15:37" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-03 15:37</span>
          <span class="news-item-title">世界气象组织：有记录以来最强厄尔尼诺预计持续至2027年3月</span>
          <span class="news-value-point">💡 当地时间12月3日，世界气象组织发布最新厄尔尼诺与拉尼娜现象预测报告指出，本轮厄尔尼诺现象是自1950年有现代观测记录以来最强的一次，预计于今年…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-03/10741975.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网金边12月3日电(张堰林 杨强)亚洲开发银行当地时间2日发布消息称，亚行已批准一笔5220万美元的优惠贷款，资金用于柬埔寨“韧性卫生基础设施项目”，支持该国在六个省份扩大包容、可靠且优质的医院服务。" data-title="亚洲开发银行批准5220万美元贷款支持柬埔寨医疗服务" data-date="12-03 15:01" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-03 15:01</span>
          <span class="news-item-title">亚洲开发银行批准5220万美元贷款支持柬埔寨医疗服务</span>
          <span class="news-value-point">💡 中新网金边12月3日电(张堰林 杨强)亚洲开发银行当地时间2日发布消息称，亚行已批准一笔5220万美元的优惠贷款，资金用于柬埔寨“韧性卫生基础设…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-03/10741938.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社首尔12月3日电(记者 金旭)韩国大法院(最高法院)3日就韩国前总统尹锡悦妻子金建希涉嫌“卖官鬻爵”案作出终审判决，金建希被判处有期徒刑5年。" data-title="韩国前第一夫人金建希涉嫌“卖官鬻爵”案被判有期徒刑5年" data-date="12-03 14:59" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-03 14:59</span>
          <span class="news-item-title">韩国前第一夫人金建希涉嫌“卖官鬻爵”案被判有期徒刑5年</span>
          <span class="news-value-point">💡 中新社首尔12月3日电(记者 金旭)韩国大法院(最高法院)3日就韩国前总统尹锡悦妻子金建希涉嫌“卖官鬻爵”案作出终审判决，金建希被判处有期徒刑5…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-03/10741933.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网马尼拉12月3日电 菲律宾首都马尼拉唐人街所在的岷伦洛区3日凌晨发生火灾，数百栋房屋被烧毁，数百户家庭流离失所。" data-title="菲律宾马尼拉唐人街发生火灾 数百户家庭流离失所" data-date="12-03 14:58" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-03 14:58</span>
          <span class="news-item-title">菲律宾马尼拉唐人街发生火灾 数百户家庭流离失所</span>
          <span class="news-value-point">💡 中新网马尼拉12月3日电 菲律宾首都马尼拉唐人街所在的岷伦洛区3日凌晨发生火灾，数百栋房屋被烧毁，数百户家庭流离失所</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.ithome.com/1/036/430.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 3 日消息，《日经亚洲》今日报道称，联发科技 (MediaTek) 与电装 (DENSO) 共同开发的定制舱驾一体车用 SoC 商业化前途未卜，最大潜在客户丰田的态度是该芯片未来的关键。此合作项目于 2025 年末宣布。消息人士表示，这款台积电 3nm 芯片已经顺利完成研发，没有出现任何工程或性能问题。该芯片支持多传感器融合、车载通信以及 OTA 更新，开发耗资数亿美元。然而，丰田汽车表示可能不会采用这一芯片。知情人士透露，丰田倾向于由两颗芯片分别负责先进辅助驾驶系统与智能座舱系统，这能赋予其更大灵活度；丰田也一直通过与电装的合资企业 MIRISE 开发自己的 ADAS 芯片。参考https://asia.nikkei.com/business/automobiles/m" data-title="消息称联发科技 - 电装合作舱驾一体车用芯片商业化前途未卜，丰田态度成关键" data-date="12-03 17:06" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-03 17:06</span>
          <span class="news-item-title">消息称联发科技 - 电装合作舱驾一体车用芯片商业化前途未卜，丰田态度成关键</span>
          <span class="news-value-point">💡 IT之家 12 月 3 日消息，《日经亚洲》今日报道称，联发科技 (MediaTek) 与电装 (DENSO) 共同开发的定制舱驾一体车用 So…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/036/428.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="华为 Sound X 5 今年 5 月上市，定价 2199~2499 元。今日京东国补后低至 1525 元，悦彰震撼听感 + 鸿蒙 AI 随时响应：京东华为 Sound X5 智能音箱玄黑 云白 上市价 2199 元国补后 1525 元领 8.6 折券京东华为 Sound X5 智能音箱 鎏金 上市价 2499 元国补后 1745 元直达链接购买音箱的小伙伴赠华为音乐 3 个月超级音乐 VIP，晒单后加赠 3 个月（共 6 个月，晒单详询客服）。华为 Sound X5 一共有三款配色，包括鎏金、玄黑和云白。这款音箱升级全新悦彰音质，采用八单元三分频设计，支持 36Hz 饱满低音、悦彰音效等。华为 Sound X5 还全新升级 AI 大模型，支持鸿蒙 AI，提供模糊语义理解、拟人连续对话功能。" data-title="2199 → 1525 元：华为 Sound X5 智能音箱国补直降，全新悦彰音质 + 鸿蒙 AI 随时响应" data-date="12-03 17:03" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-03 17:03</span>
          <span class="news-item-title">2199 → 1525 元：华为 Sound X5 智能音箱国补直降，全新悦彰音质 + 鸿蒙 AI 随时响应</span>
          <span class="news-value-point">💡 华为 Sound X 5 今年 5 月上市，定价 2199~2499 元</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-03/10742069.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="中新网呼和浩特12月3日电 (记者 刘文华)“铸牢共同体·青春石榴红”青年研学活动3日在呼和浩特启动。内蒙古大学、呼和浩特民族学院等5所高校的30名师生，将与10家中央和自治区媒体的记者一道，在9天内途经乌兰察布、鄂尔多斯前往北京，开展研学活动。" data-title="从算力机房到蒙藏学校旧址 内蒙古30名高校师生启程研学" data-date="12-03 16:44" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-03 16:44</span>
          <span class="news-item-title">从算力机房到蒙藏学校旧址 内蒙古30名高校师生启程研学</span>
          <span class="news-value-point">💡 中新网呼和浩特12月3日电 (记者 刘文华)“铸牢共同体·青春石榴红”青年研学活动3日在呼和浩特启动</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-03/10742065.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="中新网南京12月3日电 (记者 徐珊珊)12月2日，第十三届中国—中亚合作论坛人工智能论坛在南京举行。论坛以“数智赋能 携手合作发展”为主题，中国与中亚国家政府机构、科研院所及企业代表齐聚一堂，围绕人工智能创新发展、产学研协同与产业项目落地开展交流对接。" data-title="中国—中亚合作论坛人工智能论坛在南京举行 多项合作成果发布" data-date="12-03 16:41" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-03 16:41</span>
          <span class="news-item-title">中国—中亚合作论坛人工智能论坛在南京举行 多项合作成果发布</span>
          <span class="news-value-point">💡 中新网南京12月3日电 (记者 徐珊珊)12月2日，第十三届中国—中亚合作论坛人工智能论坛在南京举行</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/514545.html" target="_blank" rel="noopener" data-cat="keji" data-summary="AI数据行业的游戏规则变了" data-title="对标200亿美元独角兽Mercor，高阶数据被中国玩家做成了“10倍增长”" data-date="12-03 14:41" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-03 14:41</span>
          <span class="news-item-title">对标200亿美元独角兽Mercor，高阶数据被中国玩家做成了“10倍增长”</span>
          <span class="news-value-point">💡 AI数据行业的游戏规则变了</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/514531.html" target="_blank" rel="noopener" data-cat="keji" data-summary="跻身300B量级第一梯队" data-title="上海创智学院：一群学生，从零训出千亿级开源基模" data-date="12-03 12:59" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-03 12:59</span>
          <span class="news-item-title">上海创智学院：一群学生，从零训出千亿级开源基模</span>
          <span class="news-value-point">💡 跻身300B量级第一梯队</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/c83vg1v73ergo/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="keji" data-summary="黄仁勋预计周四再接受美国国会议员质询，而这次将是一场向公众开放并进行网络直播的听证会。" data-title="黄仁勋将公开作证　美国议员称其证词与英伟达首席律师不一致" data-date="12-03 12:13" data-source="BBC">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-03 12:13</span>
          <span class="news-item-title">黄仁勋将公开作证　美国议员称其证词与英伟达首席律师不一致</span>
          <span class="news-value-point">💡 黄仁勋预计周四再接受美国国会议员质询，而这次将是一场向公众开放并进行网络直播的听证会</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/02/technology/nvidia-tim-teter-congress.html" target="_blank" rel="noopener" data-cat="keji" data-summary="Mr. Huang, the company’s chief executive, and Tim Teter, its general counsel, were grilled by two House committees for hours this week." data-title="Jensen Huang and Nvidia Lawyer Tim Teter Gave Contradicting Information, Lawmakers Say" data-date="12-03 10:36" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-03 10:36</span>
          <span class="news-item-title">Jensen Huang and Nvidia Lawyer Tim Teter Gave Contradicting Information, Lawmakers Say</span>
          <span class="news-value-point">💡 Mr. Huang, the company’s chief executive, and Tim Teter, its general cou…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/policy/1049204/tim-teter-jensen-huang-congress-interview" target="_blank" rel="noopener" data-cat="keji" data-summary="Compared to Nvidia CEO Jensen Huang&#39;s frustrating 11-hour interview, House committee leaders seemed to get far more answers from general counsel Tim Teter on Wednesday. But the answers they got only seemed to raise more questions about Nvidia&#39;s impact on US national security - including about Huang&#39;s relationship with a customer whose executive was" data-title="Nvidia’s head lawyer just made Jensen Huang look even worse" data-date="12-03 10:27" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-03 10:27</span>
          <span class="news-item-title">Nvidia’s head lawyer just made Jensen Huang look even worse</span>
          <span class="news-value-point">💡 Compared to Nvidia CEO Jensen Huang's frustrating 11-hour interview, Hou…</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/02/openai-reverses-cursor-cutoff-after-new-deal-with-spacex/" target="_blank" rel="noopener" data-cat="keji" data-summary="Despite the long and rocky history of the leaders of these two companies, OpenAI has decided not to ditch Cursor after all." data-title="OpenAI reverses Cursor cutoff after new deal with SpaceX" data-date="12-03 10:10" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-03 10:10</span>
          <span class="news-item-title">OpenAI reverses Cursor cutoff after new deal with SpaceX</span>
          <span class="news-value-point">💡 Despite the long and rocky history of the leaders of these two companies…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/036/063.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 3 日消息，消息源 zhangzhonghao 昨日（12 月 2 日）在 chiphell 论坛发帖，爆料称 AMD 下一代基于 Zen 6 架构的 Olympic Ridge 桌面处理器有望突破 6.0GHz 主频，有望刷新主流 Ryzen 桌面芯片的频率纪录。IT之家查询公开资料，目前基于 Zen 5 架构、采用台积电 4 纳米工艺的 Ryzen 9000 系列，最高睿频为 5.7GHz。即将推出的 Zen 6 桌面处理器据称将采用台积电 N2X 先进工艺。相比普通 N2 工艺，N2X 在提升时钟频率方面更具优势，因此外界预计高端 Zen 6 芯片有望轻松跨越 6.0GHz 门槛。此次传闻中的 Zen 6 桌面处理器代号“Olympic Ridge”。消息还称，该系" data-title="破 6.0GHz 主频：AMD Olympic Ridge 将刷新主流 Ryzen 桌面处理器主频纪录" data-date="12-03 07:09" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-03 07:09</span>
          <span class="news-item-title">破 6.0GHz 主频：AMD Olympic Ridge 将刷新主流 Ryzen 桌面处理器主频纪录</span>
          <span class="news-value-point">💡 IT之家 12 月 3 日消息，消息源 zhangzhonghao 昨日（12 月 2 日）在 chiphell 论坛发帖，爆料称 AMD 下一…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/036/062.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 3 日消息，Alphabet 旗下的谷歌于当地时间周三宣布，计划投资 170 亿美元（IT之家注：现汇率约合 1,135.16 亿元人民币），在佐治亚州哥伦比亚县打造一处全新的数据中心园区。这家科技巨头正在扩充基础设施，以此应对持续上涨的算力需求。谷歌表示，该数据中心项目将创造数千个建筑岗位，还会带来大约 450 个长期运维岗位。当下 AI 热潮带动市场对高能耗数据中心的需求，科技企业因此加快基础设施投入，不过它们的用电情况以及对当地社区造成的影响，也受到越来越多的政治层面审视。11 月美国中期选举中民主党拿下多个席位，其中就包括得克萨斯州、佐治亚州这类传统共和党票仓，同时也是数据中心集中区域。这一局面可能会带来分裂的政府格局，数据中心建设项目也会迎来更严格的审查。谷歌在" data-title="谷歌拟斥资 170 亿美元在佐治亚州新建数据中心园区，加码 AI 算力基建" data-date="12-03 07:08" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-03 07:08</span>
          <span class="news-item-title">谷歌拟斥资 170 亿美元在佐治亚州新建数据中心园区，加码 AI 算力基建</span>
          <span class="news-value-point">💡 IT之家 12 月 3 日消息，Alphabet 旗下的谷歌于当地时间周三宣布，计划投资 170 亿美元（IT之家注：现汇率约合 1,135.1…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/036/057.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 3 日消息，CNBC 最新报道，在美国当地时间 12 月 2 日在华盛顿召开的 GTC 开发者大会上，英伟达首席执行官黄仁勋意外登台亮相。这是他近期首次公开露面并发表讲话，现场约 600 名开发者、员工及合作伙伴以掌声和欢呼迎接他的出现。在与业内人士围绕人工智能安全、网络安全及相关技术展开讨论时，黄仁勋以轻松口吻谈及自己短暂离开公司的经历。他表示：“我大概有两周没见到英伟达了，我离开了几个星期，很抱歉。”英伟达此前曾表示黄仁勋不会参加本次大会，因此他的突然现身引发现场关注。IT之家附上相关视频如下：黄仁勋在台上感谢员工在其离开期间所完成的工作，并称赞团队取得的进展。随后，他与嘉宾就人工智能安全、机器人技术及公司新产品等议题进行交流。约 20 分钟后，黄仁勋离开舞台，原定的" data-title="黄仁勋“突袭”现身英伟达 GTC 大会：身着 Dior 夹克，调侃“两周没见到英伟达了”" data-date="12-03 06:45" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-03 06:45</span>
          <span class="news-item-title">黄仁勋“突袭”现身英伟达 GTC 大会：身着 Dior 夹克，调侃“两周没见到英伟达了”</span>
          <span class="news-value-point">💡 IT之家 12 月 3 日消息，CNBC 最新报道，在美国当地时间 12 月 2 日在华盛顿召开的 GTC 开发者大会上，英伟达首席执行官黄仁勋…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/02/us/politics/nvidia-rubio-china.html" target="_blank" rel="noopener" data-cat="keji" data-summary="国务卿马可·卢比奥一直公开批评中国政府。但他大多避而不谈有关这家芯片制造商丑闻的问题。" data-title="On Trump and Nvidia, Rubio Walks a Delicate Line" data-date="12-03 06:44" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-03 06:44</span>
          <span class="news-item-title">在特朗普和英伟达之间，鲁比奥走钢丝</span>
          <span class="news-item-title-en">On Trump and Nvidia, Rubio Walks a Delicate Line</span>
          <span class="news-value-point">💡 国务卿马可·卢比奥一直公开批评中国政府</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-03/10741739.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="人工智能对算力的需求呈爆发式增长，算力需要用电，这给传统电力供应带来巨大挑战。国际能源署预计，到2030年，人工智能数据中心的年耗电量可能超过945太瓦时，相当于近10座三峡水电站的年发电总量。可以说，如今制约人工智能发展的已不只是芯片，还有电力——芯片好比“大脑”，电力则是“口粮”，口粮供给跟不上，再聪明的大脑也难以运转。" data-title="太空电站，是科幻还是“刚需”？" data-date="12-03 06:28" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-03 06:28</span>
          <span class="news-item-title">太空电站，是科幻还是“刚需”？</span>
          <span class="news-value-point">💡 人工智能对算力的需求呈爆发式增长，算力需要用电，这给传统电力供应带来巨大挑战</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13576553/ref-watch-premier-league-weekend-reaction-live-dermot-gallagher-assesses-the-big-refereeing-decisions" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Ref Watch: Send us your questions for Dermot ahead of today&#39;s show at 11am on SSN" data-title="Ref Watch: Send us your questions for Dermot ahead of today&#39;s show at 11am on SSN" data-date="12-03 15:35" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-03 15:35</span>
          <span class="news-item-title">Ref Watch: Send us your questions for Dermot ahead of today's show at 11am on SSN</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/ck24e60gdq1zo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Arsenal draw for their fourth successive match as a failure to take chances continues to hurt them." data-title="Change of striker but same story as lack of killer instinct hurts Arsenal" data-date="12-03 08:36" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-03 08:36</span>
          <span class="news-item-title">Change of striker but same story as lack of killer instinct hurts Arsenal</span>
          <span class="news-value-point">💡 Arsenal draw for their fourth successive match as a failure to take chan…</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cwvg2r0jyx1po?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Mauricio Pochettino has made the worst start of any new Man Utd boss for 105 years - and they have a &quot;massive&quot; match next." data-title="Pochettino makes worst Man Utd start for 105 years - next, a &#39;must-win&#39; game" data-date="12-03 08:16" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-03 08:16</span>
          <span class="news-item-title">Pochettino makes worst Man Utd start for 105 years - next, a 'must-win' game</span>
          <span class="news-value-point">💡 Mauricio Pochettino has made the worst start of any new Man Utd boss for…</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cm36gzl6g5p1o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Bradley Barcola is Liverpool&#39;s hero with last-gasp winner against Sunderland - but are the Black Cats right to be upset with the Reds&#39; opening goal?" data-title="Barcola finally &#39;arrives&#39; for Liverpool - but Sunderland fury at opener" data-date="12-03 07:58" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-03 07:58</span>
          <span class="news-item-title">Barcola finally 'arrives' for Liverpool - but Sunderland fury at opener</span>
          <span class="news-value-point">💡 Bradley Barcola is Liverpool's hero with last-gasp winner against Sunder…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025486/arsenal-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Arsenal latest: Arteta &#39;p***** off&#39; at late Brentford equaliser" data-title="Arsenal latest: Arteta &#39;p***** off&#39; at late Brentford equaliser" data-date="12-03 07:20" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-03 07:20</span>
          <span class="news-item-title">阿森纳最新消息：阿尔特塔对布伦特福德的绝平进球“气疯了”</span>
          <span class="news-item-title-en">Arsenal latest: Arteta 'p***** off' at late Brentford equaliser</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13279316/nottingham-forest-transfers-latest-news-rumours-and-gossip-live-updates-goals-and-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Forest latest: We need to respect point at Hull, says Glasner" data-title="Forest latest: We need to respect point at Hull, says Glasner" data-date="12-03 07:17" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-03 07:17</span>
          <span class="news-item-title">森林队最新消息：格拉斯纳表示，我们需要尊重与赫尔城的平局</span>
          <span class="news-item-title-en">Forest latest: We need to respect point at Hull, says Glasner</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cknv4201ry9no?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="切尔西主教练哈维·阿隆索凭借在对阵水晶宫的比赛中于临近终场时取得的胜利，从危机边缘得以喘息——但首席足球撰稿人菲尔·麦克纳尔蒂表示，他仍需做出改进。" data-title="Estevao&#39;s escape act drags Chelsea manager Alonso back from crisis point" data-date="12-03 07:13" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-03 07:13</span>
          <span class="news-item-title">埃斯特旺的过人表演让切尔西主帅阿隆索从危机边缘扳回一城</span>
          <span class="news-item-title-en">Estevao's escape act drags Chelsea manager Alonso back from crisis point</span>
          <span class="news-value-point">💡 切尔西主教练哈维·阿隆索凭借在对阵水晶宫的比赛中于临近终场时取得的胜利，从危机边缘得以喘息——但首席足球撰稿人菲尔·麦克纳尔蒂表示，他仍需做出改…</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c5n4el4kj237o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="恩佐·马雷斯卡决定将情绪多变的中场球员拉扬·谢尔基排除在周日与卫冕冠军阿森纳的英超联赛平局（这场比赛存在争议）的首发阵容之外，这感觉像是他在曼城执教生涯中的一个重大时刻，因为恩佐·费尔南德斯的" data-title="Fernandez &#39;sacrifice&#39; unlocks qualities for Maresca &amp; Man City" data-date="12-03 07:05" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-03 07:05</span>
          <span class="news-item-title">费尔南德斯的“牺牲”为马雷斯卡和曼城解锁了品质</span>
          <span class="news-item-title-en">Fernandez 'sacrifice' unlocks qualities for Maresca & Man City</span>
          <span class="news-value-point">💡 恩佐·马雷斯卡决定将情绪多变的中场球员拉扬·谢尔基排除在周日与卫冕冠军阿森纳的英超联赛平局（这场比赛存在争议）的首发阵容之外，这感觉像是他在曼城…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13619340/chelsea-2-1-crystal-palace-could-dramatic-late-victory-be-turning-point-for-xabi-alonso-at-stamford-bridge" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="通常在场边非常沉着的哈维·阿隆索，在埃斯特瓦奥为切尔西攻入制胜球，在补时阶段上演惊天逆转击败水晶宫时，也无法保持冷静。" data-title="Could late win over Palace be turning point for Chelsea and Alonso?" data-date="12-03 07:04" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-03 07:04</span>
          <span class="news-item-title">对水晶宫的绝杀胜利会成为切尔西和阿隆索的转折点吗？</span>
          <span class="news-item-title-en">Could late win over Palace be turning point for Chelsea and Alonso?</span>
          <span class="news-value-point">💡 通常在场边非常沉着的哈维·阿隆索，在埃斯特瓦奥为切尔西攻入制胜球，在补时阶段上演惊天逆转击败水晶宫时，也无法保持冷静</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13619340/chelsea-2-1-crystal-palace-could-dramatic-late-victory-be-turning-point-for-xabi-alonso-at-stamford-bridge" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="通常在场边非常沉着的哈维·阿隆索，在埃斯特瓦奥为切尔西攻入制胜球，在补时阶段上演惊天逆转击败水晶宫时，也无法保持冷静。" data-title="Could late win over Palace be turning point for Chelsea and Alonso?" data-date="12-03 07:04" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-03 07:04</span>
          <span class="news-item-title">对水晶宫的绝杀胜利会成为切尔西和阿隆索的转折点吗？</span>
          <span class="news-item-title-en">Could late win over Palace be turning point for Chelsea and Alonso?</span>
          <span class="news-value-point">💡 通常在场边非常沉着的哈维·阿隆索，在埃斯特瓦奥为切尔西攻入制胜球，在补时阶段上演惊天逆转击败水晶宫时，也无法保持冷静</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13619386/man-utd-jamie-carragher-says-mauricio-pochettino-doesnt-know-his-squad-as-relegation-fears-grow-following-newcastle-loss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Jamie Carragher says Mauricio Pochettino &quot;doesn&#39;t know the squad&quot; after his team selection came under fire during Manchester United&#39;s 2-1 defeat at Newcastle, extending their winless run to 11 games." data-title="Carragher: Poch doesn&#39;t know Man Utd squad and it&#39;s costing them" data-date="12-03 06:50" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-03 06:50</span>
          <span class="news-item-title">Carragher: Poch doesn't know Man Utd squad and it's costing them</span>
          <span class="news-value-point">💡 Jamie Carragher says Mauricio Pochettino "doesn't know the squad" after …</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13025489/tottenham-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Spurs latest: De Zerbi keen to stay at Tottenham for ‘a long time’" data-title="Spurs latest: De Zerbi keen to stay at Tottenham for ‘a long time’" data-date="12-03 06:47" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-03 06:47</span>
          <span class="news-item-title">热刺最新消息：德泽尔比渴望在热刺“长期执教”</span>
          <span class="news-item-title-en">Spurs latest: De Zerbi keen to stay at Tottenham for ‘a long time’</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/videos/ckn801y02leyo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼联本赛季的糟糕开局仍在持续，他们在纽卡斯尔失利，导致新帅毛里西奥·波切蒂诺仍未尝胜绩，球队也落后安全区三分。" data-title="Man Utd woes continue with defeat at Newcastle" data-date="12-03 06:43" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-03 06:43</span>
          <span class="news-item-title">曼联在纽卡斯尔失利，颓势仍在延续</span>
          <span class="news-item-title-en">Man Utd woes continue with defeat at Newcastle</span>
          <span class="news-value-point">💡 曼联本赛季的糟糕开局仍在持续，他们在纽卡斯尔失利，导致新帅毛里西奥·波切蒂诺仍未尝胜绩，球队也落后安全区三分</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/watch/video/13619377/newcastle-2-1-manchester-united-premier-league-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼联与纽卡斯尔联英超联赛精彩集锦。" data-title="Man Utd lose again as Barnes scores twice to seal Newcastle win" data-date="12-03 06:41" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-03 06:41</span>
          <span class="news-item-title">曼联再次失利，巴恩斯梅开二度，纽卡斯尔锁定胜局</span>
          <span class="news-item-title-en">Man Utd lose again as Barnes scores twice to seal Newcastle win</span>
          <span class="news-value-point">💡 曼联与纽卡斯尔联英超联赛精彩集锦</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/liverpool-vs-sunderland/report/559570" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="布拉德利·巴尔科拉的英超首粒进球成为利物浦在第 95 分钟的制胜球，使他们在安菲尔德以 2-1 险胜顽强的桑德兰队。" data-title="Barcola bags 95th-minute winner for Liverpool to sink Sunderland" data-date="12-03 06:39" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-03 06:39</span>
          <span class="news-item-title">巴尔科拉在第 95 分钟攻入制胜球，利物浦击败桑德兰</span>
          <span class="news-item-title-en">Barcola bags 95th-minute winner for Liverpool to sink Sunderland</span>
          <span class="news-value-point">💡 布拉德利·巴尔科拉的英超首粒进球成为利物浦在第 95 分钟的制胜球，使他们在安菲尔德以 2-1 险胜顽强的桑德兰队</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.ithome.com/1/036/439.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 3 日消息，社交媒体 Instagram 近日宣布，未标注的逼真 AI 生成内容将不再获得平台推荐。Instagram 表示，未对 AI 生成内容进行标注的创作者将收到通知，告知其内容的传播范围已受到限制。若想重新获得平台推荐，需要主动声明内容由 AI 生成。如果认为平台判定有误，用户可以申请复审。对于反复发布未标注 AI 内容的创作者，Instagram 还可能取消其个人主页的推荐资格。同时，用户如今在 Instagram 发布帖子或 Reels 短视频之前，系统会检测文件中的 AI 标识信息弹出通知，推荐用户加上 AI 生成标识。IT之家注意到，Instagram 从 2024 年开始引入 AI 生成内容标识。但此前，这套系统主要依赖创作者主动声明，或通过 C2PA" data-title="Instagram 出手整治逼真 AI 内容：未标注将被限流" data-date="12-03 17:12" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-03 17:12</span>
          <span class="news-item-title">Instagram 出手整治逼真 AI 内容：未标注将被限流</span>
          <span class="news-value-point">💡 IT之家 12 月 3 日消息，社交媒体 Instagram 近日宣布，未标注的逼真 AI 生成内容将不再获得平台推荐</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/036/436.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 3 日消息，均胜电子旗下均胜灵犀 12 月 2 日发布新一代掌内混合驱动工业灵巧手 —— TeleHand Pro P21。新产品在结构、驱动与感知能力上全面升级，带来更紧凑的设计、更轻量化的机身和更灵活的操作能力。TeleHand Pro P21 整手长度缩短 6mm，微型执行器长度缩短 15%。优化结构与内部布局，让整手尺寸更接近人手比例，更好适配工业作业空间与操作需求。整手重量减轻 30g，降至约 590g；进一步降低机械臂末端负载占用，为机器人执行更多作业任务预留空间。TeleHand Pro P21 采用 16 主动 +5 被动自由度配置，新增拇指一个被动自由度，进一步拓展活动范围，改善拇指与其他四指的对指配合，让多指协同更加灵活，适配更多形状与尺寸的工件。不止" data-title="均胜电子发布新一代工业灵巧手 TeleHand Pro P21：三维力触觉感知，21 自由度" data-date="12-03 17:11" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-03 17:11</span>
          <span class="news-item-title">均胜电子发布新一代工业灵巧手 TeleHand Pro P21：三维力触觉感知，21 自由度</span>
          <span class="news-value-point">💡 IT之家 12 月 3 日消息，均胜电子旗下均胜灵犀 12 月 2 日发布新一代掌内混合驱动工业灵巧手 —— TeleHand Pro P21</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-03/10742098.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新社江西会昌12月3日电 (记者 姜涛)拿着戏剧演出票根，不仅能看一场好戏，还能在剧场外免费换取一颗金黄饱满的赣南脐橙。记者3日走进江西会昌戏剧小镇，扑面而来的不仅是浓厚的艺术气息，还有一场热闹的“脐橙季游戏游园会”。" data-title="戏剧跨界“融”果香 助力赣南脐橙出海" data-date="12-03 17:01" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-03 17:01</span>
          <span class="news-item-title">戏剧跨界“融”果香 助力赣南脐橙出海</span>
          <span class="news-value-point">💡 中新社江西会昌12月3日电 (记者 姜涛)拿着戏剧演出票根，不仅能看一场好戏，还能在剧场外免费换取一颗金黄饱满的赣南脐橙</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-03/10742113.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="12月3日是第35个国际残疾人日。最新统计数据显示，全国城乡持证残疾人就业达891.5万人，其中灵活就业275.4万人，约占三成。从AIGC内容创作、短视频剪辑，到非遗手作、订单式培训，这些新业态正在为残疾人打开新的就业空间，越来越多的残疾人从“受助者”走上“建设者”的工位。这些新岗位、新路径，能否托起残疾人就业的新希望，把“新空间”变成增收的“新奔头”？" data-title="全国891.5万持证残疾人就业 AIGC、短视频拓宽残疾人就业路" data-date="12-03 17:00" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-03 17:00</span>
          <span class="news-item-title">全国891.5万持证残疾人就业 AIGC、短视频拓宽残疾人就业路</span>
          <span class="news-value-point">💡 12月3日是第35个国际残疾人日</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/02/us/politics/takeaways-supreme-court-ar-15-gun-control.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="大法官们难以找到合适的法律标准来确定州和地方的武器禁令是否违反第二修正案。" data-title="7 Takeaways From the Supreme Court Arguments Over AR" data-date="12-03 17:00" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-03 17:00</span>
          <span class="news-item-title">关于增强现实（AR）的最高法院辩论的7大要点</span>
          <span class="news-item-title-en">7 Takeaways From the Supreme Court Arguments Over AR</span>
          <span class="news-value-point">💡 大法官们难以找到合适的法律标准来确定州和地方的武器禁令是否违反第二修正案</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/036/417.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 3 日消息，江西五十铃全新皮卡 M7 今日开启预售，3.0T 柴油版本预售价 13.28 万元起。新车定位硬派皮卡，搭载 3.0T 柴油发动机与 8AT 变速箱，并提供差速锁与四驱系统。官方尚未公布最终上市时间，但预售活动将持续至 2026 年 12 月 31 日。这款车搭载 4JJ3 型 3.0T 柴油发动机，最大功率 155kW，峰值扭矩 560N·m，参数与现款 D-MAX 3.0T 保持一致；传动系统匹配 8AT 变速箱，百公里油耗在 8.58 升至 8.91 升之间。其底盘采用非承载式车身，后悬架提供钢板弹簧与螺旋弹簧多连杆两种形式，接近角 28 度，高配车型具备 2950kg 的准拖挂资质。车身尺寸提供标轴与长轴两种选择。标轴版轴距 3125mm、车长 526" data-title="江西五十铃 M7 皮卡预售：3.0T 柴油 +8AT，13.28 万元起" data-date="12-03 16:59" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-03 16:59</span>
          <span class="news-item-title">江西五十铃 M7 皮卡预售：3.0T 柴油 +8AT，13.28 万元起</span>
          <span class="news-value-point">💡 IT之家 12 月 3 日消息，江西五十铃全新皮卡 M7 今日开启预售，3.0T 柴油版本预售价 13.28 万元起</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-03/10742104.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网杭州12月3日电(张煜欢)在浙江特殊教育职业学院中西面点实训楼里，数台咖啡机并排立着，机身贴着彩色标签，纸杯内壁用马克笔描了一道浅浅的刻度线。中西面点工艺专业教研室负责人罗珍颖轻轻将学生的手按在奶缸上。蒸汽的嘶嘶声对他们来说十分微弱，只能凭掌心的温度和眼前的漩涡，判断奶泡打到了哪一步。" data-title="走进特殊教育课堂：浙江，为“星孩”打开大学之门" data-date="12-03 16:57" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-03 16:57</span>
          <span class="news-item-title">走进特殊教育课堂：浙江，为“星孩”打开大学之门</span>
          <span class="news-value-point">💡 中新网杭州12月3日电(张煜欢)在浙江特殊教育职业学院中西面点实训楼里，数台咖啡机并排立着，机身贴着彩色标签，纸杯内壁用马克笔描了一道浅浅的刻度…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/036/411.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 3 日消息，库洛游戏今日公布旗下新作《不完全燃烧》的首曝 PV，这是库洛首款多人动作游戏。IT之家注意到，库洛正在进行《不完全燃烧》的技术性测试招募，截止时间为 12 月 20 日。本次测试性质为小规模、不计费、删档保密测试，需填写保密协议，仅支持 Windows 端。同时，本次测试将于 2026 年 12 月 25 日正式开启，获得测试资格的玩家将在 12 月 23 日前收到确认短信 / 邮件。由于游戏仍处于研发打磨阶段，本次“技术性测试”测试所呈现的内容不代表最终游戏品质。参考：《不完全燃烧》技术性测试招募现已正式开启！ - 库街区" data-title="库洛首款多人动作游戏《不完全燃烧》首曝 PV 公布，技术性测试招募中" data-date="12-03 16:54" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-03 16:54</span>
          <span class="news-item-title">库洛首款多人动作游戏《不完全燃烧》首曝 PV 公布，技术性测试招募中</span>
          <span class="news-value-point">💡 IT之家 12 月 3 日消息，库洛游戏今日公布旗下新作《不完全燃烧》的首曝 PV，这是库洛首款多人动作游戏</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-03/10742082.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网牡丹江12月3日电 (查佳欣 庄佳美)冬雪飘落林海，在位于牡丹江市海林市的百年小镇横道河子迎来冰雪旅游旺季。这座因铁路兴起的小镇，依托山林雪景与俄式老建筑资源，持续打磨文旅供给，创意饮品、特色文创、实景旅拍、精品民宿等本土新业态竞相涌现，让这座“火车拉来的小镇”暖意融融、生机盎然。" data-title="横道河子：百年小镇迎新意 文旅业态焕生机" data-date="12-03 16:49" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-03 16:49</span>
          <span class="news-item-title">横道河子：百年小镇迎新意 文旅业态焕生机</span>
          <span class="news-value-point">💡 中新网牡丹江12月3日电 (查佳欣 庄佳美)冬雪飘落林海，在位于牡丹江市海林市的百年小镇横道河子迎来冰雪旅游旺季</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/036/410.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="18 点开始爱奇艺黄金会员年卡 + 京东 PLUS 年卡日常售价 258 元，12.12 大促价 168 元：京东爱奇艺黄金 VIP 会员年卡 + 京东 PLUS 会员年卡 168 元直达链接如果需要爱奇艺白金卡，京东联合会员到手价为 268 元：京东爱奇艺白金 VIP 会员年卡 + 京东 PLUS 会员年卡 268 元直达链接活动时间：12 月 3 日 16:00~12 月 17 日 23:59。白金年卡会员权益：京东爱奇艺黄金 VIP 会员年卡 + 京东 PLUS 会员年卡 168 元直达链接京东爱奇艺白金 VIP 会员年卡 + 京东 PLUS 会员年卡 268 元直达链接" data-title="买一得二：爱奇艺 x 京东 PLUS 联合会员年卡白金 268 元、黄金 168 元大促" data-date="12-03 16:49" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-03 16:49</span>
          <span class="news-item-title">买一得二：爱奇艺 x 京东 PLUS 联合会员年卡白金 268 元、黄金 168 元大促</span>
          <span class="news-value-point">💡 18 点开始爱奇艺黄金会员年卡 + 京东 PLUS 年卡日常售价 258 元，12.12 大促价 168 元：京东爱奇艺黄金 VIP 会员年卡 …</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-03/10742080.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="菲尔兹奖获得者拉福格：" data-title="菲尔兹奖获得者拉福格：数学也可以算是文学" data-date="12-03 16:48" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-03 16:48</span>
          <span class="news-item-title">菲尔兹奖获得者拉福格：数学也可以算是文学</span>
          <span class="news-value-point">💡 菲尔兹奖获得者拉福格：</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-03/10742083.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="高速公路、城市环路等封闭道路上设置的应急车道，专供应急救援车辆使用，正常情况下严禁驶入。但在早晚高峰时段，一些电动自行车骑车人，却盯上了主路上的应急车道，把它当成躲避拥堵的捷径。北京警方近日对这类违法行为进行整治。" data-title="别拿应急车道当捷径！北京整治电动自行车违法上路" data-date="12-03 16:44" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-03 16:44</span>
          <span class="news-item-title">别拿应急车道当捷径！北京整治电动自行车违法上路</span>
          <span class="news-value-point">💡 高速公路、城市环路等封闭道路上设置的应急车道，专供应急救援车辆使用，正常情况下严禁驶入</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/f1/live-blog/12040/13619456/f1-abu-dhabi-gp-live-friday-practice-updates-results-stream-highlights-from-final-2026-formula-1-race-weekend-at-yas-marina-circuit" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Abu Dhabi GP: Aston Martin&#39;s Alonso and Stroll to both miss first practice" data-title="Abu Dhabi GP: Aston Martin&#39;s Alonso and Stroll to both miss first practice" data-date="12-03 16:00" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-03 16:00</span>
          <span class="news-item-title">Abu Dhabi GP: Aston Martin's Alonso and Stroll to both miss first practice</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/02/us/politics/nidal-hasan-execution-death-sentence.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="An appeals court overturned a lower court’s ruling to delay the execution of former Maj. Nidal Malik Hasan. His lawyers appealed the latest decision to the Supreme Court." data-title="Court Overturns Decision to Delay Execution of Nidal Hasan, Fort Hood Shooter" data-date="12-03 14:11" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-03 14:11</span>
          <span class="news-item-title">Court Overturns Decision to Delay Execution of Nidal Hasan, Fort Hood Shooter</span>
          <span class="news-value-point">💡 An appeals court overturned a lower court’s ruling to delay the executio…</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/514540.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="魏牌迈向全动力布局" data-title="魏牌三车齐发！首款纯电旗舰开启预订，混合固液电池5分钟补能260km" data-date="12-03 14:05" data-source="量子位">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-03 14:05</span>
          <span class="news-item-title">魏牌三车齐发！首款纯电旗舰开启预订，混合固液电池5分钟补能260km</span>
          <span class="news-value-point">💡 魏牌迈向全动力布局</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-03 17:18（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
