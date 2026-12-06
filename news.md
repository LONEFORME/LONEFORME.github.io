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
      <span>2026-12-07 04:45 抓取更新</span>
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
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">天空体育×15 · 中国新闻网×13</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.nytimes.com/2026/12/06/us/politics/schumers-decision-democrats-criticism.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="参议员查克·舒默宣布退休后，人们对他领导能力表示赞扬，但进步派人士一直批评他支持以色列以及在医疗保健政策上的立场。" data-title="Chuck Schumer Announces Retirement After Recent Criticisms From Democrats" data-date="12-07 03:58" data-source="纽约时报">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
        <span class="hero-featured-date">🕒 12-07 03:58</span>
      </div>
      <h2 class="hero-featured-title">查克·舒默在最近受到民主党批评后宣布退休</h2>
      <div class="hero-featured-title-en">Chuck Schumer Announces Retirement After Recent Criticisms From Democrats</div>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://techcrunch.com/2026/12/06/attorney-general-todd-blanche-doesnt-think-nvidia-committed-any-crimes/" target="_blank" rel="noopener" data-cat="keji" data-summary="美国司法部长在多个周日新闻节目中出面为英伟达辩护。" data-title="Attorney General Todd Blanche doesn’t think Nvidia committed any crimes" data-date="12-07 04:29" data-source="TechCrunch">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
      </div>
      <p class="hero-sub-title">总检察长Todd Blanche认为Nvidia没有犯下任何罪行</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/football/live-blog/11661/13025489/tottenham-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Spurs latest: De Zerbi apologises to Arteta over celebrations" data-title="Spurs latest: De Zerbi apologises to Arteta over celebrations" data-date="12-07 04:20" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">热刺最新消息：德泽尔比就庆祝行为向阿尔特塔道歉</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/darts/news/12040/13620964/mitchell-lawrie-16-retains-wdf-world-darts-youth-title-as-franko-giuliani-claims-mens-championship" target="_blank" rel="noopener" data-cat="zonghe" data-summary="米切尔·劳里（Mitchell Lawrie）卫冕了WDF世界飞镖青年组冠军，而弗兰科·朱利亚尼（Franko Giuliani）——他在男子组冠军赛半决赛中将这位16岁小将淘汰出局——则在周日的Lakeside决赛中夺冠。" data-title="Lawrie retains Lakeside youth title as Giuliani wins WDF Darts final" data-date="12-07 03:21" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">朱利亚尼赢得WDF飞镖决赛，劳里仍保持Lakeside青年组冠军头衔</p>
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
        <a class="news-item" href="https://www.nytimes.com/2026/12/06/us/politics/schumers-decision-democrats-criticism.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="参议员查克·舒默宣布退休后，人们对他领导能力表示赞扬，但进步派人士一直批评他支持以色列以及在医疗保健政策上的立场。" data-title="Chuck Schumer Announces Retirement After Recent Criticisms From Democrats" data-date="12-07 03:58" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-07 03:58</span>
          <span class="news-item-title">查克·舒默在最近受到民主党批评后宣布退休</span>
          <span class="news-item-title-en">Chuck Schumer Announces Retirement After Recent Criticisms From Democrats</span>
          <span class="news-value-point">💡 参议员查克·舒默宣布退休后，人们对他领导能力表示赞扬，但进步派人士一直批评他支持以色列以及在医疗保健政策上的立场</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-06/10743944.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="新华社北京12月5日电 最新民意调查结果显示，美国民众对美军的信心跌至新低，越来越多人怀疑美军是否有能力打赢战争。" data-title="民调：美国人对美军信心跌至新低" data-date="12-06 23:20" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-06 23:20</span>
          <span class="news-item-title">民调：美国人对美军信心跌至新低</span>
          <span class="news-value-point">💡 新华社北京12月5日电 最新民意调查结果显示，美国民众对美军的信心跌至新低，越来越多人怀疑美军是否有能力打赢战争</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-06/10743943.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="2021年起，日本防卫省把日本防卫白皮书等日本防卫政策编写成“简单易懂”的手册，寄送到全国各地的小学，要求小学生阅读，此举引发日本教育界的困惑与争议。据日本《朝日新闻》近日调查发现，在日本全国各地教育委员会及学校中，响应日本防卫省要求的寥寥无几。" data-title="日本政府推防卫手册进校园 反响寥寥" data-date="12-06 23:18" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-06 23:18</span>
          <span class="news-item-title">日本政府推防卫手册进校园 反响寥寥</span>
          <span class="news-value-point">💡 2021年起，日本防卫省把日本防卫白皮书等日本防卫政策编写成“简单易懂”的手册，寄送到全国各地的小学，要求小学生阅读，此举引发日本教育界的困惑与…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-06/10743942.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="全球媒体聚焦︱中国航展开幕在即 外媒关注中国航空航天技术进步" data-title="中国航展开幕在即 外媒关注中国航空航天技术进步" data-date="12-06 23:16" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-06 23:16</span>
          <span class="news-item-title">中国航展开幕在即 外媒关注中国航空航天技术进步</span>
          <span class="news-value-point">💡 全球媒体聚焦︱中国航展开幕在即 外媒关注中国航空航天技术进步</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-06/10743941.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="日本执政党与在野党高层6日在日媒一档节目中，就日本政府计划于年内修订“安保三文件”一事展开讨论。在野党方面强调，应坚持“无核三原则”，设置例外情形“绝对不能允许”。" data-title="日本在野党高层强调应坚持“无核三原则”" data-date="12-06 23:12" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-06 23:12</span>
          <span class="news-item-title">日本在野党高层强调应坚持“无核三原则”</span>
          <span class="news-value-point">💡 日本执政党与在野党高层6日在日媒一档节目中，就日本政府计划于年内修订“安保三文件”一事展开讨论</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-06/10743940.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="不久前，中企承建的刚果(金)卡米纳水厂正式启用，清水顺着管网流向卡米纳市各个取水点，长期困扰当地民众的饮水难问题得到缓解。" data-title="中企承建的刚果（金）卡米纳水厂缓解当地用水难题" data-date="12-06 23:09" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-06 23:09</span>
          <span class="news-item-title">中企承建的刚果（金）卡米纳水厂缓解当地用水难题</span>
          <span class="news-value-point">💡 不久前，中企承建的刚果(金)卡米纳水厂正式启用，清水顺着管网流向卡米纳市各个取水点，长期困扰当地民众的饮水难问题得到缓解</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/06/world/middleeast/israel-eisenkot-netanyahu-government.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="本雅明·内塔尼亚胡的主要竞争对手加迪·艾森科特有到午夜的时间来宣布新政府的组建。不过，他可能会向总统申请延长时间。" data-title="Israel’s Eisenkot Pushes to Form a Government as Deadline Looms" data-date="12-06 23:05" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-06 23:05</span>
          <span class="news-item-title">随着最后期限临近，以色列的艾森科特正推动组建政府</span>
          <span class="news-item-title-en">Israel’s Eisenkot Pushes to Form a Government as Deadline Looms</span>
          <span class="news-value-point">💡 本雅明·内塔尼亚胡的主要竞争对手加迪·艾森科特有到午夜的时间来宣布新政府的组建</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/drones/u-s-nuclear-missile-base-orders-seven-dji-drones-despite-pentagon-ban-procurement-officer-wanted-specific-chinese-brand-to-make-up-red-force-for-counter-uas-training" target="_blank" rel="noopener" data-cat="shizheng" data-summary="美国空军将使用大疆无人机，让其安保部队熟悉这些无人机的射频特征和飞行特性。" data-title="U.S. nuclear missile base orders seven DJI drones despite Pentagon ban" data-date="12-06 23:05" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-06 23:05</span>
          <span class="news-item-title">尽管五角大楼下达禁令，美国核导弹基地仍订购了七架大疆无人机</span>
          <span class="news-item-title-en">U.S. nuclear missile base orders seven DJI drones despite Pentagon ban</span>
          <span class="news-value-point">💡 美国空军将使用大疆无人机，让其安保部队熟悉这些无人机的射频特征和飞行特性</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-06/10743930.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月6日电 (记者 马帅莎)据中国国家航天局12月6日消息，首批商业航天公共试验与中试验证平台目录当天发布。" data-title="中国官方发布首批商业航天公共试验与中试验证平台目录" data-date="12-06 22:49" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-06 22:49</span>
          <span class="news-item-title">中国官方发布首批商业航天公共试验与中试验证平台目录</span>
          <span class="news-value-point">💡 中新社北京12月6日电 (记者 马帅莎)据中国国家航天局12月6日消息，首批商业航天公共试验与中试验证平台目录当天发布</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-06/10743928.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社珠海12月6日电 (记者 孙自法)记者6日从中国航空发动机集团(中国航发)获悉，标志着中国大推力军用涡扇发动机整体达到国际先进水平的“天山”发动机，将在第十六届中国国际航空航天博览会(中国航展)上首次公开亮相。" data-title="中国新一代大推力军用涡扇发动机“天山”将首次亮相" data-date="12-06 22:48" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-06 22:48</span>
          <span class="news-item-title">中国新一代大推力军用涡扇发动机“天山”将首次亮相</span>
          <span class="news-value-point">💡 中新社珠海12月6日电 (记者 孙自法)记者6日从中国航空发动机集团(中国航发)获悉，标志着中国大推力军用涡扇发动机整体达到国际先进水平的“天山…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-06/10743927.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社曼谷12月6日电 (王茜 李映民)泰国政府新闻信息平台6日发布消息称，泰国政府已制定2027年水果季管理计划，推出6项措施和24项工作安排，以应对2027年4月至8月水果集中上市期。" data-title="泰国公布2027年水果季产销管理计划  力争出口增长5%" data-date="12-06 22:48" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-06 22:48</span>
          <span class="news-item-title">泰国公布2027年水果季产销管理计划  力争出口增长5%</span>
          <span class="news-value-point">💡 中新社曼谷12月6日电 (王茜 李映民)泰国政府新闻信息平台6日发布消息称，泰国政府已制定2027年水果季管理计划，推出6项措施和24项工作安排…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-06/10743925.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社雅加达12月6日电 (记者 李志全)印度尼西亚警方6日表示，巴布亚地区骚乱后的安全局势已逐步得到控制，道路交通和机场运行恢复正常，部分避难民众已陆续返回住所。" data-title="印尼警方称巴布亚局势趋稳  5人因传播虚假信息被捕" data-date="12-06 22:47" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-06 22:47</span>
          <span class="news-item-title">印尼警方称巴布亚局势趋稳  5人因传播虚假信息被捕</span>
          <span class="news-value-point">💡 中新社雅加达12月6日电 (记者 李志全)印度尼西亚警方6日表示，巴布亚地区骚乱后的安全局势已逐步得到控制，道路交通和机场运行恢复正常，部分避难…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-06/10743923.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月6日电 综合消息：巴勒斯坦伊斯兰抵抗运动(哈马斯)高级官员巴塞姆·纳伊姆当地时间6日在社交媒体证实，该组织军事负责人纳菲兹·萨比赫身亡。以色列当日早些时候称，萨比赫在以方对加沙地带北部加沙城发动的空袭中被打死。" data-title="哈马斯证实该组织军事负责人纳菲兹·萨比赫身亡" data-date="12-06 22:46" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-06 22:46</span>
          <span class="news-item-title">哈马斯证实该组织军事负责人纳菲兹·萨比赫身亡</span>
          <span class="news-value-point">💡 中新社北京12月6日电 综合消息：巴勒斯坦伊斯兰抵抗运动(哈马斯)高级官员巴塞姆·纳伊姆当地时间6日在社交媒体证实，该组织军事负责人纳菲兹·萨比…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-06/10743805.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="“今天，我想对大家说，看五十年的中国就来深圳。”11月18日晚，亚太经合组织(APEC)第三十三次领导人非正式会议欢迎晚宴上，习近平主席指出：“深圳是一个有大故事的地方。”" data-title="“人民城市人民建、人民城市为人民”——APEC会议背后的深圳城市文明建设故事" data-date="12-06 21:19" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-06 21:19</span>
          <span class="news-item-title">“人民城市人民建、人民城市为人民”——APEC会议背后的深圳城市文明建设故事</span>
          <span class="news-value-point">💡 “今天，我想对大家说，看五十年的中国就来深圳</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-06/10743904.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网珠海12月6日电 (记者 孙自法)记者12月6日从中国航空发动机集团有限公司(中国航发)获悉，标志着中国大推力军用涡扇发动机整体达到国际先进水平的“天山”发动机，将在第十六届中国国际航空航天博览会(中国航展)上首次公开亮相。" data-title="中国新一代大推力军用涡扇发动机“天山”将在中国航展首次亮相" data-date="12-06 21:05" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-06 21:05</span>
          <span class="news-item-title">中国新一代大推力军用涡扇发动机“天山”将在中国航展首次亮相</span>
          <span class="news-value-point">💡 中新网珠海12月6日电 (记者 孙自法)记者12月6日从中国航空发动机集团有限公司(中国航发)获悉，标志着中国大推力军用涡扇发动机整体达到国际先…</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://techcrunch.com/2026/12/06/attorney-general-todd-blanche-doesnt-think-nvidia-committed-any-crimes/" target="_blank" rel="noopener" data-cat="keji" data-summary="美国司法部长在多个周日新闻节目中出面为英伟达辩护。" data-title="Attorney General Todd Blanche doesn’t think Nvidia committed any crimes" data-date="12-07 04:29" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-07 04:29</span>
          <span class="news-item-title">总检察长Todd Blanche认为Nvidia没有犯下任何罪行</span>
          <span class="news-item-title-en">Attorney General Todd Blanche doesn’t think Nvidia committed any crimes</span>
          <span class="news-value-point">💡 美国司法部长在多个周日新闻节目中出面为英伟达辩护</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/06/us/politics/for-trump-bipartisan-eruption-over-huang-underscores-painful-new-reality.html" target="_blank" rel="noopener" data-cat="keji" data-summary="这位习惯于主导辩论走向的总统误判了英伟达丑闻的政治影响，正在中期选举后的华盛顿体会到自己权力的局限性。" data-title="For Trump, Bipartisan Eruption Over Huang Underscores Painful New Reality" data-date="12-07 03:53" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-07 03:53</span>
          <span class="news-item-title">对特朗普而言，两党就黄晓松一事爆发争论凸显了令人痛苦的新现实</span>
          <span class="news-item-title-en">For Trump, Bipartisan Eruption Over Huang Underscores Painful New Reality</span>
          <span class="news-value-point">💡 这位习惯于主导辩论走向的总统误判了英伟达丑闻的政治影响，正在中期选举后的华盛顿体会到自己权力的局限性</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/ai-artificial-intelligence/1051081/apple-ai-agent-app-store" target="_blank" rel="noopener" data-cat="keji" data-summary="我们知道，苹果正在争分夺秒地将Siri打造成一个具备完全自主性的AI聊天机器人，并正努力将其与第三方服务整合。此前有传言称，这些第三方扩展功能可能会在App Store中拥有自己的专区。但最新的……" data-title="Apple could build an App Store for AI agents" data-date="12-07 03:11" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-07 03:11</span>
          <span class="news-item-title">苹果公司可以为人工智能代理构建一个App Store</span>
          <span class="news-item-title-en">Apple could build an App Store for AI agents</span>
          <span class="news-value-point">💡 我们知道，苹果正在争分夺秒地将Siri打造成一个具备完全自主性的AI聊天机器人，并正努力将其与第三方服务整合</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/06/us/politics/jensen-huang-attorney-general.html" target="_blank" rel="noopener" data-cat="keji" data-summary="“我甚至都不知道她是一名间谍。”总检察长周日说道，他指的是英伟达（Nvidia）的掌门人黄仁勋（Jensen Huang）承认与其有染的女子。" data-title="Todd Blanche Says There Is No Evidence Jensen Huang, Nvidia CEO, Was National Security Risk" data-date="12-07 02:07" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-07 02:07</span>
          <span class="news-item-title">Todd Blanche 表示，没有证据表明英伟达首席执行官黄仁勋构成国家安全风险</span>
          <span class="news-item-title-en">Todd Blanche Says There Is No Evidence Jensen Huang, Nvidia CEO, Was National Security Risk</span>
          <span class="news-value-point">💡 “我甚至都不知道她是一名间谍</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/06/us/politics/howard-lutnick-republicans.html" target="_blank" rel="noopener" data-cat="keji" data-summary="随着批评声音的日益高涨，北卡罗来纳州参议员汤姆·蒂利斯（Thom Tillis）周日表示，商务部长霍华德·卢特尼克（Howard Lutnick）“需要下台”。" data-title="GOP Lawmakers Turn Up Pressure on Lutnick to Answer on Nvidia Chip Exports to China" data-date="12-07 00:41" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-07 00:41</span>
          <span class="news-item-title">共和党议员加大对卢特尼克的施压，要求其就英伟达芯片出口至中国一事作出回应</span>
          <span class="news-item-title-en">GOP Lawmakers Turn Up Pressure on Lutnick to Answer on Nvidia Chip Exports to China</span>
          <span class="news-value-point">💡 随着批评声音的日益高涨，北卡罗来纳州参议员汤姆·蒂利斯（Thom Tillis）周日表示，商务部长霍华德·卢特尼克（Howard Lutnick…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/ai-artificial-intelligence/1051064/youtube-demonetizing-ai-music" target="_blank" rel="noopener" data-cat="keji" data-summary="YouTube正在取消其平台上由人工智能生成的音乐的变现功能。在此之前，Tidal和Deezer等其他流媒体平台已采取措施，将大多数完全由人工智能生成的音乐从其版权费池中移除。它还将推出一项新的……" data-title="YouTube is demonetizing AI music" data-date="12-07 00:21" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-07 00:21</span>
          <span class="news-item-title">YouTube正在取消AI音乐的变现功能</span>
          <span class="news-item-title-en">YouTube is demonetizing AI music</span>
          <span class="news-value-point">💡 YouTube正在取消其平台上由人工智能生成的音乐的变现功能</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/policy/at-least-300-companies-routed-usd108-million-in-nvidia-gpus-to-russia-despite-sanctions-chips-later-found-in-ai-drones-and-cruise-missiles-jetson-chips-discovered-in-wreckage" target="_blank" rel="noopener" data-cat="keji" data-summary="已有300多家公司向俄罗斯运送了Nvidia芯片，但其中大多数公司仅出口过一次该产品。" data-title="At least 300 companies routed $108 million in Nvidia GPUs to Russia despite sanctions" data-date="12-07 00:06" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-07 00:06</span>
          <span class="news-item-title">尽管受到制裁，仍有至少300家公司向俄罗斯输送了价值1.08亿美元的Nvidia GPU。</span>
          <span class="news-item-title-en">At least 300 companies routed $108 million in Nvidia GPUs to Russia despite sanctions</span>
          <span class="news-value-point">💡 已有300多家公司向俄罗斯运送了Nvidia芯片，但其中大多数公司仅出口过一次该产品</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/037/788.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 6 日消息，据彭博社报道，美国司法部长托德・布兰奇当地时间 12 月 6 日在 ABC 新闻《This Week》节目中表示，司法部没有证据表明英伟达或其 CEO 黄仁勋实施了任何犯罪行为。▲ 托德・布兰奇布兰奇称，司法部正对“可能违反美国出口法律的各类公司”展开多项调查，英伟达一直在这些调查中协助司法部。被问及司法部是否掌握黄仁勋或英伟达犯罪的证据时，他表示，正如总统所说，这个答案绝对是否定的。IT之家注意到，英伟达董事会 11 月 23 日宣布，即日起恢复黄仁勋总裁、首席执行官及董事会成员职务。此前，黄仁勋因涉及婚外情的事项而于 11 月 12 日辞职，引发公司市值大幅波动及多方关注。在黄仁勋复任后，分别于美国当地时间 12 月 1 日、12 月 3 日参加听证会，接" data-title="美司法部长布兰奇：没有证据显示黄仁勋和英伟达有犯罪行为" data-date="12-06 22:58" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-06 22:58</span>
          <span class="news-item-title">美司法部长布兰奇：没有证据显示黄仁勋和英伟达有犯罪行为</span>
          <span class="news-value-point">💡 IT之家 12 月 6 日消息，据彭博社报道，美国司法部长托德・布兰奇当地时间 12 月 6 日在 ABC 新闻《This Week》节目中表示…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/video-games/pc-gaming/steam-game-lets-you-build-your-own-gpu-from-scratch-title-turns-engineering-problems-into-a-factory-simulation-while-teaching-you-about-logic" target="_blank" rel="noopener" data-cat="keji" data-summary="这是一款集工程游戏、益智游戏、逻辑游戏、系统优化游戏和工厂模拟游戏于一体的游戏。" data-title="Steam game lets you build your own GPU from scratch" data-date="12-06 22:20" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-06 22:20</span>
          <span class="news-item-title">Steam游戏让您从零开始打造自己的GPU</span>
          <span class="news-item-title-en">Steam game lets you build your own GPU from scratch</span>
          <span class="news-value-point">💡 这是一款集工程游戏、益智游戏、逻辑游戏、系统优化游戏和工厂模拟游戏于一体的游戏</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/video-games/retro-gaming/homemade-pentium-pro-class-pc-released-for-xilinx-fpga-users-z86-pc-platform-demonstrated-running-windows-95-nt-4-and-quake" target="_blank" rel="noopener" data-cat="keji" data-summary="为 Xilinx UltraScale+ FPGA 板卡的用户打造了一台完整的 90 年代末 Pentium Pro 级 PC。" data-title="Homemade Pentium Pro-class PC released for Xilinx FPGA users" data-date="12-06 21:05" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-06 21:05</span>
          <span class="news-item-title">面向赛灵思 FPGA 用户发布的自制奔腾 Pro 级 PC</span>
          <span class="news-item-title-en">Homemade Pentium Pro-class PC released for Xilinx FPGA users</span>
          <span class="news-value-point">💡 为 Xilinx UltraScale+ FPGA 板卡的用户打造了一台完整的 90 年代末 Pentium Pro 级 PC</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/gpu-drivers/windows-is-getting-the-open-source-nvidia-gpu-driver-that-unlocks-huge-performance-gains-and-locked-features-in-linux-targets-desktop-and-gaming-use-while-unlocking-software-limitations" target="_blank" rel="noopener" data-cat="keji" data-summary="Linux 上的开源 Nvidia GPU 驱动程序获得了一个专注于桌面和游戏用途的 Windows 分支。" data-title="Windows is getting the open-source Nvidia GPU driver that unlocks huge performance gains and locked features in Linux" data-date="12-06 20:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-06 20:00</span>
          <span class="news-item-title">Windows 将获得开源的 Nvidia GPU 驱动程序，从而在 Linux 中实现巨大的性能提升并解锁被锁定的功能</span>
          <span class="news-item-title-en">Windows is getting the open-source Nvidia GPU driver that unlocks huge performance gains and locked features in Linux</span>
          <span class="news-value-point">💡 Linux 上的开源 Nvidia GPU 驱动程序获得了一个专注于桌面和游戏用途的 Windows 分支</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/06/world/asia/nvidia-congress-communist-party-china.html" target="_blank" rel="noopener" data-cat="keji" data-summary="英伟达首席执行官黄仁勋在国会接受质询，被问及他是否了解中国法律要求像黄仁勋的女儿黄乐妍（Alice Huang）这样的中国公民配合国家情报工作。" data-title="Do Chinese Citizens Have to Tell All to the Communist Party?" data-date="12-06 16:05" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-06 16:05</span>
          <span class="news-item-title">中国公民是否必须向共产党坦白一切？</span>
          <span class="news-item-title-en">Do Chinese Citizens Have to Tell All to the Communist Party?</span>
          <span class="news-value-point">💡 英伟达首席执行官黄仁勋在国会接受质询，被问及他是否了解中国法律要求像黄仁勋的女儿黄乐妍（Alice Huang）这样的中国公民配合国家情报工作</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cr5y14z96pgeo/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="keji" data-summary="这两家公司表示，他们发现了安全系统中的漏洞，并已将此情况揭露给美国国家安全局。" data-title="OpenAI与Anthropic表示，其研究发现促使美国发布加密技术警告" data-date="12-06 12:35" data-source="BBC">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-06 12:35</span>
          <span class="news-item-title">OpenAI与Anthropic表示，其研究发现促使美国发布加密技术警告</span>
          <span class="news-value-point">💡 这两家公司表示，他们发现了安全系统中的漏洞，并已将此情况揭露给美国国家安全局</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/515599.html" target="_blank" rel="noopener" data-cat="keji" data-summary="Agent框架也有苦涩的教训" data-title="MSRA全新开源Agent框架，一个bash跑赢御三家官方Harness" data-date="12-06 12:13" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-06 12:13</span>
          <span class="news-item-title">MSRA全新开源Agent框架，一个bash跑赢御三家官方Harness</span>
          <span class="news-value-point">💡 Agent框架也有苦涩的教训</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/crpdw62973w3o/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="keji" data-summary="数学家与AI合作破解了数学届中历史最悠久的难题之一——黎曼猜想，但功劳归谁呢？" data-title="AI人工智能能破解数学界最大谜团，但谁有资格获得100万美元奖金呢？" data-date="12-06 10:18" data-source="BBC">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-06 10:18</span>
          <span class="news-item-title">AI人工智能能破解数学界最大谜团，但谁有资格获得100万美元奖金呢？</span>
          <span class="news-value-point">💡 数学家与AI合作破解了数学届中历史最悠久的难题之一——黎曼猜想，但功劳归谁呢</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025489/tottenham-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Spurs latest: De Zerbi apologises to Arteta over celebrations" data-title="Spurs latest: De Zerbi apologises to Arteta over celebrations" data-date="12-07 04:20" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-07 04:20</span>
          <span class="news-item-title">热刺最新消息：德泽尔比就庆祝行为向阿尔特塔道歉</span>
          <span class="news-item-title-en">Spurs latest: De Zerbi apologises to Arteta over celebrations</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13620960/spurs-1-1-arsenal-jamie-redknapp-says-tottenham-behaving-like-a-big-club-as-roberto-de-zerbi-sees-signs-of-a-top-team" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="杰米·雷德克纳普表示，在北伦敦德比中与阿森纳1-1战平后，托特纳姆热刺“开始表现得像一支豪门俱乐部”。" data-title="Redknapp: Spurs starting to behave like a big club" data-date="12-07 03:50" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-07 03:50</span>
          <span class="news-item-title">雷德克纳普：热刺开始表现得像一支豪门球队</span>
          <span class="news-item-title-en">Redknapp: Spurs starting to behave like a big club</span>
          <span class="news-value-point">💡 杰米·雷德克纳普表示，在北伦敦德比中与阿森纳1-1战平后，托特纳姆热刺“开始表现得像一支豪门俱乐部”</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13620960/spurs-1-1-arsenal-jamie-redknapp-says-tottenham-behaving-like-a-big-club-as-roberto-de-zerbi-sees-signs-of-a-top-team" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="杰米·雷德克纳普表示，在北伦敦德比中与阿森纳1-1战平后，托特纳姆热刺“开始表现得像一支豪门俱乐部”。" data-title="Redknapp: Spurs starting to behave like a big club" data-date="12-07 03:50" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-07 03:50</span>
          <span class="news-item-title">雷德克纳普：热刺开始表现得像一支豪门球队</span>
          <span class="news-item-title-en">Redknapp: Spurs starting to behave like a big club</span>
          <span class="news-value-point">💡 杰米·雷德克纳普表示，在北伦敦德比中与阿森纳1-1战平后，托特纳姆热刺“开始表现得像一支豪门俱乐部”</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025499/man-city-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Man City latest: Mancini claims to &#39;not have problem&#39; as judgement names him 325 times" data-title="Man City latest: Mancini claims to &#39;not have problem&#39; as judgement names him 325 times" data-date="12-07 03:45" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-07 03:45</span>
          <span class="news-item-title">曼城最新消息：曼奇尼声称“没有问题”，尽管判决书提到了他325次</span>
          <span class="news-item-title-en">Man City latest: Mancini claims to 'not have problem' as judgement names him 325 times</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025486/arsenal-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Arsenal latest: Arteta says Gunners creating more chances but stats say otherwise" data-title="Arsenal latest: Arteta says Gunners creating more chances but stats say otherwise" data-date="12-07 03:42" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-07 03:42</span>
          <span class="news-item-title">阿森纳最新消息：阿尔特塔表示枪手创造了更多机会，但统计数据却显示并非如此</span>
          <span class="news-item-title-en">Arsenal latest: Arteta says Gunners creating more chances but stats say otherwise</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c94gndrd8dmzo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="纽卡斯尔后卫阿马尔·德迪奇（Amar Dedic）在替补上场后遭遇了噩梦般的第一场泰恩-威尔德比战，他在被罚下场前造成了一粒点球。" data-title="&#39;Brainless and unprofessional&#39; - Dedic sorry for 154 seconds of chaos" data-date="12-07 03:26" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-07 03:26</span>
          <span class="news-item-title">“愚蠢且不专业”——Dedic为154秒的混乱道歉</span>
          <span class="news-item-title-en">'Brainless and unprofessional' - Dedic sorry for 154 seconds of chaos</span>
          <span class="news-value-point">💡 纽卡斯尔后卫阿马尔·德迪奇（Amar Dedic）在替补上场后遭遇了噩梦般的第一场泰恩-威尔德比战，他在被罚下场前造成了一粒点球</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cxlyldv7dmj7o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="新文件显示，在收到英超联赛对其指控的初步裁定后，曼城在夏季完成了五名球员的签约，总价值达4.2亿英镑。" data-title="Man City spent £420m on players after learning of charges verdict" data-date="12-07 03:23" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-07 03:23</span>
          <span class="news-item-title">曼城在获悉指控裁决后斥资 4.2 亿英镑购入球员</span>
          <span class="news-item-title-en">Man City spent £420m on players after learning of charges verdict</span>
          <span class="news-value-point">💡 新文件显示，在收到英超联赛对其指控的初步裁定后，曼城在夏季完成了五名球员的签约，总价值达4.2亿英镑</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c60rkx81qxg7o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="BBC体育频道梳理了独立委员会针对曼城财务违规行为所作出的958页判决书中的要点。" data-title="The powerful figures and detail behind Man City deception" data-date="12-07 02:46" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-07 02:46</span>
          <span class="news-item-title">曼城欺诈背后的强权人物和细节</span>
          <span class="news-item-title-en">The powerful figures and detail behind Man City deception</span>
          <span class="news-value-point">💡 BBC体育频道梳理了独立委员会针对曼城财务违规行为所作出的958页判决书中的要点</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/watch/video/13620940/spurs-1-1-arsenal-premier-league-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="免费观看：热刺在英超联赛中对阵阿森纳的比赛精彩集锦。" data-title="Gabriel cancels out Kudus wonder strike in dramatic derby draw" data-date="12-07 02:37" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-07 02:37</span>
          <span class="news-item-title">加布里埃尔扳平库杜斯的精彩进球，德比战以戏剧性平局收场</span>
          <span class="news-item-title-en">Gabriel cancels out Kudus wonder strike in dramatic derby draw</span>
          <span class="news-value-point">💡 免费观看：热刺在英超联赛中对阵阿森纳的比赛精彩集锦</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/tottenham-hotspur-vs-arsenal/report/559583" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在托特纳姆热刺体育场进行的比赛中，加布里埃尔化解了穆罕默德·库杜斯的一记精彩倒钩射门，以 1-1 的平局结束了比赛，使托特纳姆热刺未能取得四年来的首场北伦敦德比胜利。" data-title="Gabriel header denies Spurs north London derby win" data-date="12-07 02:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-07 02:30</span>
          <span class="news-item-title">加布里埃尔的头球攻门让热刺无缘北伦敦德比胜利</span>
          <span class="news-item-title-en">Gabriel header denies Spurs north London derby win</span>
          <span class="news-value-point">💡 在托特纳姆热刺体育场进行的比赛中，加布里埃尔化解了穆罕默德·库杜斯的一记精彩倒钩射门，以 1-1 的平局结束了比赛，使托特纳姆热刺未能取得四年来…</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c893reykwez5o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="托特纳姆热刺和阿森纳球员在英超联赛 1-1 平局中的评分。" data-title="Tonali&#39;s all-action display but no Havertz threat - Tottenham v Arsenal ratings" data-date="12-07 02:29" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-07 02:29</span>
          <span class="news-item-title">托纳利表现全面，但哈弗茨未构成威胁——热刺对阵阿森纳球员评分</span>
          <span class="news-item-title-en">Tonali's all-action display but no Havertz threat - Tottenham v Arsenal ratings</span>
          <span class="news-value-point">💡 托特纳姆热刺和阿森纳球员在英超联赛 1-1 平局中的评分</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/watch/video/13620920/goal-gabriel-74-tottenham-hotspur-1-1-arsenal" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="热刺对阵阿森纳：加布里埃尔头球攻入赖斯的任意球，扳平比分！" data-title="Gabriel heads home Rice free" data-date="12-07 02:06" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-07 02:06</span>
          <span class="news-item-title">加布里埃尔无缘出场，将回家休整</span>
          <span class="news-item-title-en">Gabriel heads home Rice free</span>
          <span class="news-value-point">💡 热刺对阵阿森纳：加布里埃尔头球攻入赖斯的任意球，扳平比分</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13375102/sunderland-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Sunderland latest: Le Bris praises patched-up side after another Magpies win" data-title="Sunderland latest: Le Bris praises patched-up side after another Magpies win" data-date="12-07 02:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-07 02:00</span>
          <span class="news-item-title">桑德兰最新消息：勒布里斯在喜鹊队再次获胜后称赞了临时拼凑的阵容</span>
          <span class="news-item-title-en">Sunderland latest: Le Bris praises patched-up side after another Magpies win</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cj62pd236rk9o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="摩根·罗杰斯表示，批评他的切尔西队友科尔·帕尔默的人“根本不知道自己在说什么”。" data-title="Palmer criticism &#39;ridiculous&#39; says team" data-date="12-07 01:00" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-07 01:00</span>
          <span class="news-item-title">车队称对帕尔默的批评“荒谬”</span>
          <span class="news-item-title-en">Palmer criticism 'ridiculous' says team</span>
          <span class="news-value-point">💡 摩根·罗杰斯表示，批评他的切尔西队友科尔·帕尔默的人“根本不知道自己在说什么”</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/rugby-union/news/12040/13620871/gallagher-prem-rugby-sale-draw-with-exeter-after-second-half-fightback" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在周日的精彩对决中，索尔队在下半场从21-7落后的局面中上演了激动人心的反击，最终与埃克塞特队战成平局，这两支赛季初在加拉格尔英超联赛中苦苦挣扎的球队平分秋色。" data-title="Sale stage second-half fightback to draw with Exeter" data-date="12-07 00:32" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-07 00:32</span>
          <span class="news-item-title">塞浦路斯队在下半场奋力反击，与埃克塞特队战成平局</span>
          <span class="news-item-title-en">Sale stage second-half fightback to draw with Exeter</span>
          <span class="news-value-point">💡 在周日的精彩对决中，索尔队在下半场从21-7落后的局面中上演了激动人心的反击，最终与埃克塞特队战成平局，这两支赛季初在加拉格尔英超联赛中苦苦挣扎…</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.skysports.com/darts/news/12040/13620964/mitchell-lawrie-16-retains-wdf-world-darts-youth-title-as-franko-giuliani-claims-mens-championship" target="_blank" rel="noopener" data-cat="zonghe" data-summary="米切尔·劳里（Mitchell Lawrie）卫冕了WDF世界飞镖青年组冠军，而弗兰科·朱利亚尼（Franko Giuliani）——他在男子组冠军赛半决赛中将这位16岁小将淘汰出局——则在周日的Lakeside决赛中夺冠。" data-title="Lawrie retains Lakeside youth title as Giuliani wins WDF Darts final" data-date="12-07 03:21" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-07 03:21</span>
          <span class="news-item-title">朱利亚尼赢得WDF飞镖决赛，劳里仍保持Lakeside青年组冠军头衔</span>
          <span class="news-item-title-en">Lawrie retains Lakeside youth title as Giuliani wins WDF Darts final</span>
          <span class="news-value-point">💡 米切尔·劳里（Mitchell Lawrie）卫冕了WDF世界飞镖青年组冠军，而弗兰科·朱利亚尼（Franko Giuliani）——他在男子组…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/tech/1051076/the-uncredited-father-of-the-cd-has-died" target="_blank" rel="noopener" data-cat="zonghe" data-summary="早在1964年，詹姆斯·T·拉塞尔（James T. Russell）就提出了用光束取代留声机唱针并以数字方式存储音乐的想法。他甚至还开发了一种纠错过程，可以回溯数字编码的音乐并消除杂音。" data-title="The uncredited father of the CD has died" data-date="12-07 02:25" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-07 02:25</span>
          <span class="news-item-title">CD的幕后功臣去世了</span>
          <span class="news-item-title-en">The uncredited father of the CD has died</span>
          <span class="news-value-point">💡 早在1964年，詹姆斯·T·拉塞尔（James T. Russell）就提出了用光束取代留声机唱针并以数字方式存储音乐的想法</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/06/nyregion/ny-rape-law-voluntary-intoxication.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="支持修改法律的人士表示，一项被搁置了七年的法案本可以帮助检察官在康奈尔大学强奸案调查中提出指控。" data-title="How Democrats Have Blocked Efforts to Strengthen New York’s Rape Law" data-date="12-07 02:22" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-07 02:22</span>
          <span class="news-item-title">民主党人如何阻挠加强纽约州强奸法的努力</span>
          <span class="news-item-title-en">How Democrats Have Blocked Efforts to Strengthen New York’s Rape Law</span>
          <span class="news-value-point">💡 支持修改法律的人士表示，一项被搁置了七年的法案本可以帮助检察官在康奈尔大学强奸案调查中提出指控</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/watch/video/13620917/gareth-southgate-former-england-boss-explains-trip-to-seattle-seahawks-training" target="_blank" rel="noopener" data-cat="zonghe" data-summary="前英格兰队主教练加雷斯·索斯盖特（Gareth Southgate）透露了他为何前往观看卫冕超级碗冠军西雅图海鹰队训练的原因。" data-title="&#39;A great insight for me&#39; - Southgate explains visit to Seattle Seahawks" data-date="12-07 02:02" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-07 02:02</span>
          <span class="news-item-title">“对我来说是一次很好的启发”——索斯盖特解释了他对西雅图海鹰队的访问</span>
          <span class="news-item-title-en">'A great insight for me' - Southgate explains visit to Seattle Seahawks</span>
          <span class="news-value-point">💡 前英格兰队主教练加雷斯·索斯盖特（Gareth Southgate）透露了他为何前往观看卫冕超级碗冠军西雅图海鹰队训练的原因</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/cricket/news/12040/13620869/ben-mayes-hits-175-for-england-lions-vs-south-africa-a-as-tourists-clinch-50-over-series-win" target="_blank" rel="noopener" data-cat="zonghe" data-summary="19岁的本·梅耶斯（Ben Mayes）为英格兰狮队打出了精彩的175分，帮助球队在与南非A队的最后一场50回合比赛中以最后一球惊险获胜，从而以2-1的比分赢得系列赛。" data-title="Mayes hits 175 as England Lions clinch series win over South Africa A" data-date="12-07 01:44" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-07 01:44</span>
          <span class="news-item-title">梅耶斯攻下175分，英格兰狮队赢得与南非A队的系列赛胜利</span>
          <span class="news-item-title-en">Mayes hits 175 as England Lions clinch series win over South Africa A</span>
          <span class="news-value-point">💡 19岁的本·梅耶斯（Ben Mayes）为英格兰狮队打出了精彩的175分，帮助球队在与南非A队的最后一场50回合比赛中以最后一球惊险获胜，从而以…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/06/climate/el-nino-drought-fires.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="与太平洋气候模式相关的干旱、高温和野火已使森林和土壤对二氧化碳的吸收量急剧减少。" data-title="El Niño Is Weakening a Key Natural Defense Against Warming" data-date="12-07 00:46" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-07 00:46</span>
          <span class="news-item-title">厄尔尼诺现象正在削弱抵御变暖的关键自然防御机制</span>
          <span class="news-item-title-en">El Niño Is Weakening a Key Natural Defense Against Warming</span>
          <span class="news-value-point">💡 与太平洋气候模式相关的干旱、高温和野火已使森林和土壤对二氧化碳的吸收量急剧减少</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/06/pangram-ceo-says-we-should-not-pretend-its-ai-detector-is-infallible/" target="_blank" rel="noopener" data-cat="zonghe" data-summary="就连 Pangram 的首席执行官 Max Spero 也认为，将该初创公司的 AI 检测工具视为“万无一失”是错误的。" data-title="Pangram CEO says we should ‘not pretend’ its AI detector is ‘infallible’" data-date="12-07 00:32" data-source="TechCrunch">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-07 00:32</span>
          <span class="news-item-title">Pangram首席执行官表示，我们不应“假装”其AI检测器“万无一失”</span>
          <span class="news-item-title-en">Pangram CEO says we should ‘not pretend’ its AI detector is ‘infallible’</span>
          <span class="news-value-point">💡 就连 Pangram 的首席执行官 Max Spero 也认为，将该初创公司的 AI 检测工具视为“万无一失”是错误的</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/06/us/politics/chuck-schumer-retiring-2028.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="这位来自纽约的民主党人拒绝承诺离任，直到他确保自己能在下一届国会中担任多数党领袖的职位，并表示他希望按照自己的意愿退休。" data-title="Chuck Schumer, Senate Democratic Leader, Will Retire in 2028, Ending a Nearly Half" data-date="12-07 00:17" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-07 00:17</span>
          <span class="news-item-title">参议院民主党领袖查克·舒默将于2028年退休，结束近半个世纪的政治生涯</span>
          <span class="news-item-title-en">Chuck Schumer, Senate Democratic Leader, Will Retire in 2028, Ending a Nearly Half</span>
          <span class="news-value-point">💡 这位来自纽约的民主党人拒绝承诺离任，直到他确保自己能在下一届国会中担任多数党领袖的职位，并表示他希望按照自己的意愿退休</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/watch/video/13620860/nedbank-golf-challenge-day-four-highlights" target="_blank" rel="noopener" data-cat="zonghe" data-summary="加里·普莱尔乡村俱乐部举行的第四届Nedbank高尔夫挑战赛精彩瞬间。" data-title="Puig edges Rose to win Nedbank Golf Challenge" data-date="12-07 00:10" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-07 00:10</span>
          <span class="news-item-title">普伊格险胜罗斯，赢得南非高尔夫挑战赛冠军</span>
          <span class="news-item-title-en">Puig edges Rose to win Nedbank Golf Challenge</span>
          <span class="news-value-point">💡 加里·普莱尔乡村俱乐部举行的第四届Nedbank高尔夫挑战赛精彩瞬间</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/037/794.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 7 日消息，今天是二十四节气中的第 21 个节气大雪，也是冬季的第 3 个节气，标志着仲冬（即农历十一月）时节的正式开始，气温将更低，白昼也将更短。①今日迎来“大雪”节气，标志着仲冬时节正式开始。②此时节，天气会比“小雪”节气时更冷，下雪的可能性也比“小雪”时更大。③气温越来越低，水面凝冰，北风卷地，瑞雪将临，万物冬藏。④冬日景象丛生，雾凇挂满枝，片片雪花飘。大雪至，新年也不远了，你期待吗？大雪的意思是天气更冷，降雪的可能性比小雪时更大了，并不指降雪量一定很大。天文角度来看，大雪节气，太阳黄经达 255 度。大雪，顾名思义，雪量大。古人云：“大者，盛也，至此而雪盛也”。到了这个时段，雪往往下得大、范围也广。大雪起源大雪节气的由来每年公历 12 月 7 日左右，太阳到达黄经" data-title="今日大雪：雪纷飞，仲冬始" data-date="12-07 00:02" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-07 00:02</span>
          <span class="news-item-title">今日大雪：雪纷飞，仲冬始</span>
          <span class="news-value-point">💡 IT之家 12 月 7 日消息，今天是二十四节气中的第 21 个节气大雪，也是冬季的第 3 个节气，标志着仲冬（即农历十一月）时节的正式开始，气…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/peripherals/gaming-headsets/edifier-hecate-g5-max-review" target="_blank" rel="noopener" data-cat="zonghe" data-summary="漫步者Hecate G5 Max以合理的价格提供优质音质和大容量电池。" data-title="Edifier Hecate G5 Max review: Battery for weeks" data-date="12-07 00:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-07 00:00</span>
          <span class="news-item-title">漫步者Hecate G5 Max评测：电池续航数周</span>
          <span class="news-item-title-en">Edifier Hecate G5 Max review: Battery for weeks</span>
          <span class="news-value-point">💡 漫步者Hecate G5 Max以合理的价格提供优质音质和大容量电池</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/037/792.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 6 日消息，彭博社记者马克 · 古尔曼今天在最新一期《Power On》通讯中透露，苹果预计将在 2027 年第一季度优先更新平价产品线，为广大消费者带来 iPhone 18、MacBook Air、MacBook Neo 等新品。古尔曼表示，苹果 2027 年将优先推出多款平价产品，率先登场的产品包括 iPhone 18、iPhone 18e、数字款 iPad、MacBook Air 和 MacBook Neo。WWDC 2027 临近时，部分定位更高端的产品才会发布。同时古尔曼透露，iPhone Air 2 可能不会和其他 iPhone 新机同步推出，而是稍晚亮相。换句话说，苹果可能不会再春季集中发布 iPhone 新品，而是根据不同产品的目标消费群体，进一步分散发布" data-title="古尔曼：苹果 2027 年初将优先更新平价产品线，iPhone 18、MacBook Air、MacBook Neo 等在列" data-date="12-06 23:39" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-06 23:39</span>
          <span class="news-item-title">古尔曼：苹果 2027 年初将优先更新平价产品线，iPhone 18、MacBook Air、MacBook Neo 等在列</span>
          <span class="news-value-point">💡 IT之家 12 月 6 日消息，彭博社记者马克 · 古尔曼今天在最新一期《Power On》通讯中透露，苹果预计将在 2027 年第一季度优先更…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/golf/live-blog/12040/13620808/hero-world-challenge-final-round-live-tiger-woods-in-action-as-scottie-scheffler-targets-third-title-in-four-years" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Woods in action on final day of Hero World Challenge LIVE!" data-title="Woods in action on final day of Hero World Challenge LIVE!" data-date="12-06 23:30" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-06 23:30</span>
          <span class="news-item-title">伍兹在英雄世界挑战赛最后一天比赛中的精彩表现直播！</span>
          <span class="news-item-title-en">Woods in action on final day of Hero World Challenge LIVE!</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/037/791.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 6 日消息，彭博社记者马克 · 古尔曼今日在新一期《Power On》通讯中透露，苹果在推出精织斜纹、科技织物后，仍在持续为 iPhone 配件探索皮革替代材料。IT之家注：精织斜纹（FineWoven）是苹果 2023 年推出的一种合成材料，旨在取代皮革材质保护壳，但最终市场反响不佳。这款产品后来的继任者是科技织物（TechWoven），但实际表现仍然没有达到预期。古尔曼表示，苹果位于美国科罗拉多州博尔德市的研究团队，正在研发一种以菌丝为基础的新材料。菌丝体是蘑菇等真菌的纤维结构，这种材料目前正在实验室中培育，苹果希望未来能够实现大规模量产。" data-title="古尔曼：苹果用蘑菇纤维开发新材料，计划取代 TechWoven 科技织物" data-date="12-06 23:28" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-06 23:28</span>
          <span class="news-item-title">古尔曼：苹果用蘑菇纤维开发新材料，计划取代 TechWoven 科技织物</span>
          <span class="news-value-point">💡 IT之家 12 月 6 日消息，彭博社记者马克 · 古尔曼今日在新一期《Power On》通讯中透露，苹果在推出精织斜纹、科技织物后，仍在持续为…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-06/10743945.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="石榴云/新疆日报记者 银璐" data-title="新疆有“面”！它们是中餐申遗的一员" data-date="12-06 23:23" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-06 23:23</span>
          <span class="news-item-title">新疆有“面”！它们是中餐申遗的一员</span>
          <span class="news-value-point">💡 石榴云/新疆日报记者 银璐</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-07 04:45（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
