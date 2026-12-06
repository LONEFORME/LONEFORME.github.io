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
      <span>2026-12-07 00:30 抓取更新</span>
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
        <span class="channel-count">58</span>
      </button>
      <button class="channel-btn" onclick="filterNewsChannel('shizheng', this)">
        <span>🏛️ 时政与国际</span>
        <span class="channel-count">15</span>
      </button>
      <button class="channel-btn" onclick="filterNewsChannel('keji', this)">
        <span>🤖 AI模型 & 芯片算力</span>
        <span class="channel-count">13</span>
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
  <div class="ov-item"><span class="ov-num">58</span><span class="ov-label">今日动态</span></div>
  <div class="ov-item"><span class="ov-num">9</span><span class="ov-label">独立信源</span></div>
  <div class="ov-item"><span class="ov-num">4</span><span class="ov-label">覆盖频道</span></div>
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×17 · 天空体育×12</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.chinanews.com.cn/gj/2026/12-06/10743944.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="新华社北京12月5日电 最新民意调查结果显示，美国民众对美军的信心跌至新低，越来越多人怀疑美军是否有能力打赢战争。" data-title="民调：美国人对美军信心跌至新低" data-date="12-06 23:20" data-source="中国新闻网">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
        <span class="hero-featured-date">🕒 12-06 23:20</span>
      </div>
      <h2 class="hero-featured-title">民调：美国人对美军信心跌至新低</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.theverge.com/ai-artificial-intelligence/1051064/youtube-demonetizing-ai-music" target="_blank" rel="noopener" data-cat="keji" data-summary="YouTube正在取消其平台上由人工智能生成的音乐的变现功能。在此之前，Tidal和Deezer等其他流媒体平台已采取措施，将大多数完全由人工智能生成的音乐从其版权费池中移除。它还将推出一项新的……" data-title="YouTube is demonetizing AI music" data-date="12-07 00:21" data-source="The Verge">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-theverge">🌐 The Verge</span>
      </div>
      <p class="hero-sub-title">YouTube正在取消AI音乐的变现功能</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/football/live-blog/12040/13620815/euro-2028-qualifying-draw-live-england-scotland-wales-northern-ireland-and-republic-of-ireland-to-find-out-opponents" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Euro 2028 qualfying draw LIVE!" data-title="Euro 2028 qualfying draw LIVE!" data-date="12-07 00:15" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">2028年欧洲杯预选赛抽签直播！</p>
    </a>
    <a class="hero-sub-card" href="https://www.nytimes.com/2026/12/06/us/politics/chuck-schumer-retiring-2028.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="这位来自纽约的民主党人拒绝承诺离任，直到他确保自己能在下一届国会中担任多数党领袖的职位，并表示他希望按照自己的意愿退休。" data-title="Chuck Schumer, Senate Democratic Leader, Will Retire in 2028, Ending a Nearly Half" data-date="12-07 00:17" data-source="纽约时报">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
      </div>
      <p class="hero-sub-title">参议院民主党领袖查克·舒默将于2028年退休，结束近半个世纪的政治生涯</p>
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
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-06/10743880.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月6日电 (记者 马帅莎)据中国国家航天局消息，为充分发挥标准化引领带动作用，推动重复使用运载火箭高质量发展和高水平安全，国家航天局12月6日正式发布《重复使用运载火箭标准体系(1.0版)》。" data-title="中国为重复使用火箭设立标准体系" data-date="12-06 20:55" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-06 20:55</span>
          <span class="news-item-title">中国为重复使用火箭设立标准体系</span>
          <span class="news-value-point">💡 中新社北京12月6日电 (记者 马帅莎)据中国国家航天局消息，为充分发挥标准化引领带动作用，推动重复使用运载火箭高质量发展和高水平安全，国家航天…</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">13 条</span>
    </div>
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
        <a class="news-item" href="https://www.theverge.com/ai-artificial-intelligence/1050956/brooklyn-art-space-faces-backlash-after-hosting-palantir-holiday-party" target="_blank" rel="noopener" data-cat="keji" data-summary="Pioneer Works是一家位于布鲁克林红钩区的非营利艺术场所，在主办Palantir的假日派对后，该场所正面临强烈抵制，并被迫道歉。包括DJ Haram等驻场艺术家在内的数十位艺术家公开反对Pioneer Works。" data-title="Brooklyn art space faces backlash after hosting Palantir holiday party" data-date="12-06 06:46" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-06 06:46</span>
          <span class="news-item-title">布鲁克林艺术空间在举办Palantir假日派对后遭遇强烈反弹</span>
          <span class="news-item-title-en">Brooklyn art space faces backlash after hosting Palantir holiday party</span>
          <span class="news-value-point">💡 Pioneer Works是一家位于布鲁克林红钩区的非营利艺术场所，在主办Palantir的假日派对后，该场所正面临强烈抵制，并被迫道歉</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/05/openai-and-anthropic-say-newfound-cryptography-vulnerabilities-arent-an-immediate-threat/" target="_blank" rel="noopener" data-cat="keji" data-summary="OpenAI和Anthropic发布了一份联合声明，讨论了最近的一项研究，该研究显然引起了联邦安全机构的警觉。" data-title="OpenAI and Anthropic say newfound cryptography vulnerabilities ‘aren’t an immediate threat’" data-date="12-06 04:22" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-06 04:22</span>
          <span class="news-item-title">OpenAI和Anthropic表示，新发现的加密漏洞“并非迫在眉睫的威胁”</span>
          <span class="news-item-title-en">OpenAI and Anthropic say newfound cryptography vulnerabilities ‘aren’t an immediate threat’</span>
          <span class="news-value-point">💡 OpenAI和Anthropic发布了一份联合声明，讨论了最近的一项研究，该研究显然引起了联邦安全机构的警觉</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/ai-artificial-intelligence/1050928/openai-anthropic-weaknesses-internet-cryptography" target="_blank" rel="noopener" data-cat="keji" data-summary="OpenAI和Anthropic发布了一份联合声明，表示他们分别发现了互联网安全所依赖的加密技术中的漏洞。这些缺陷根植于我们当前加密系统的数学原理之中。两家公司表示，" data-title="OpenAI and Anthropic found ‘weaknesses’ in internet cryptography" data-date="12-06 03:49" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-06 03:49</span>
          <span class="news-item-title">OpenAI和Anthropic发现了互联网加密技术的“弱点”</span>
          <span class="news-item-title-en">OpenAI and Anthropic found ‘weaknesses’ in internet cryptography</span>
          <span class="news-value-point">💡 OpenAI和Anthropic发布了一份联合声明，表示他们分别发现了互联网安全所依赖的加密技术中的漏洞</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/05/jensen-huang-does-not-recall/" target="_blank" rel="noopener" data-cat="keji" data-summary="英伟达首席执行官黄仁勋在国会闭门作证期间138次表示“我不记得”，122次表示“我不知道”。" data-title="Jensen Huang does not recall" data-date="12-06 00:45" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-06 00:45</span>
          <span class="news-item-title">Jensen Huang 不记得了</span>
          <span class="news-item-title-en">Jensen Huang does not recall</span>
          <span class="news-value-point">💡 英伟达首席执行官黄仁勋在国会闭门作证期间138次表示“我不记得”，122次表示“我不知道”</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13620815/euro-2028-qualifying-draw-live-england-scotland-wales-northern-ireland-and-republic-of-ireland-to-find-out-opponents" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Euro 2028 qualfying draw LIVE!" data-title="Euro 2028 qualfying draw LIVE!" data-date="12-07 00:15" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-07 00:15</span>
          <span class="news-item-title">2028年欧洲杯预选赛抽签直播！</span>
          <span class="news-item-title-en">Euro 2028 qualfying draw LIVE!</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/everton-vs-fulham/report/559578" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="肯尼·特特的晚期头球攻门帮助富勒姆在古迪逊公园球场以 2-2 战平埃弗顿，让主场球迷感到不满。" data-title="Boos at Everton as Fulham level late through Tete" data-date="12-07 00:05" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-07 00:05</span>
          <span class="news-item-title">富勒姆凭借特特的进球在比赛后期扳平比分，埃弗顿球迷发出嘘声</span>
          <span class="news-item-title-en">Boos at Everton as Fulham level late through Tete</span>
          <span class="news-value-point">💡 肯尼·特特的晚期头球攻门帮助富勒姆在古迪逊公园球场以 2-2 战平埃弗顿，让主场球迷感到不满</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/tottenham-hotspur-vs-arsenal/live/559583" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Maddison and Rice back as Spurs face Arsenal LIVE!" data-title="Maddison and Rice back as Spurs face Arsenal LIVE!" data-date="12-06 23:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-06 23:00</span>
          <span class="news-item-title">热刺迎战阿森纳，麦迪逊和赖斯回归！敬请观看直播！</span>
          <span class="news-item-title-en">Maddison and Rice back as Spurs face Arsenal LIVE!</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/newcastle-united-vs-sunderland/live/559581" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Sunderland hold on to beat 10" data-title="Sunderland hold on to beat 10" data-date="12-06 22:09" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-06 22:09</span>
          <span class="news-item-title">桑德兰坚持不懈，取得 10 连胜</span>
          <span class="news-item-title-en">Sunderland hold on to beat 10</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13620767/premier-league-releases-full-written-reasons-of-man-city-charges-guilty-verdict-judgement" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="根据最新未编辑的调查结果，曼城高管“一再撒谎”并“试图误导”一个独立委员会，使其相信存在违反英超联赛规则的财务违规行为。" data-title="Premier League releases full judgement behind Man City guilty verdict" data-date="12-06 21:50" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-06 21:50</span>
          <span class="news-item-title">英超联赛公布了对曼城定罪判决的完整判决书</span>
          <span class="news-item-title-en">Premier League releases full judgement behind Man City guilty verdict</span>
          <span class="news-value-point">💡 根据最新未编辑的调查结果，曼城高管“一再撒谎”并“试图误导”一个独立委员会，使其相信存在违反英超联赛规则的财务违规行为</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13620767/premier-league-releases-full-written-reasons-of-man-city-charges-guilty-verdict-judgement" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="根据最新未编辑的调查结果，曼城高管“一再撒谎”并“试图误导”一个独立委员会，使其相信存在违反英超联赛规则的财务违规行为。" data-title="Premier League releases full judgement behind Man City guilty verdict" data-date="12-06 21:50" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-06 21:50</span>
          <span class="news-item-title">英超联赛公布了对曼城定罪判决的完整判决书</span>
          <span class="news-item-title-en">Premier League releases full judgement behind Man City guilty verdict</span>
          <span class="news-value-point">💡 根据最新未编辑的调查结果，曼城高管“一再撒谎”并“试图误导”一个独立委员会，使其相信存在违反英超联赛规则的财务违规行为</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cky86l6qynnno?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼联联席主席阿维·格雷泽（Avi Glazer）谈到了导致周六英超联赛与考文垂的比赛推迟95分钟的抗议活动。" data-title="Glazer &#39;doesn&#39;t blame&#39; fans for frustration, but what next for Man Utd?" data-date="12-06 19:59" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-06 19:59</span>
          <span class="news-item-title">格雷泽家族“不怪”球迷感到沮丧，但曼联接下来该怎么办？</span>
          <span class="news-item-title-en">Glazer 'doesn't blame' fans for frustration, but what next for Man Utd?</span>
          <span class="news-value-point">💡 曼联联席主席阿维·格雷泽（Avi Glazer）谈到了导致周六英超联赛与考文垂的比赛推迟95分钟的抗议活动</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cv36g4g9r1pxo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在准备迎接北伦敦德比对阵阿森纳的比赛之际，托特纳姆热刺门将安托宁·金斯基（Antonin Kinsky）正满怀期待地展望未来，而非回首过去，因为他已经将职业生涯的低谷抛在了身后。" data-title="How Kinsky became Tottenham&#39;s &#39;warrior&#39; goalkeeper" data-date="12-06 15:45" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-06 15:45</span>
          <span class="news-item-title">金斯基是如何成为托特纳姆热刺的“战士”门将的</span>
          <span class="news-item-title-en">How Kinsky became Tottenham's 'warrior' goalkeeper</span>
          <span class="news-value-point">💡 在准备迎接北伦敦德比对阵阿森纳的比赛之际，托特纳姆热刺门将安托宁·金斯基（Antonin Kinsky）正满怀期待地展望未来，而非回首过去，因为…</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c63rgz3wpz4ro?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="布伦特福德 1-1 曼城：英超争冠集团继续失分" data-title="The lowest-quality title race in years? Man City and Co stumble again" data-date="12-06 07:50" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-06 07:50</span>
          <span class="news-item-title">多年来最差的冠军争夺战？曼城等球队再次失利</span>
          <span class="news-item-title-en">The lowest-quality title race in years? Man City and Co stumble again</span>
          <span class="news-value-point">💡 布伦特福德 1-1 曼城：英超争冠集团继续失分</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/videos/c9kgmkj574rxo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="布伦特福德前锋伊戈尔·蒂亚戈在第 88 分钟扳平比分，让曼城未能将与英超领头羊阿森纳的积分差距缩小到 1 分。" data-title="Brentford&#39;s Igor Thiago snatches late equaliser against Man City" data-date="12-06 06:39" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-06 06:39</span>
          <span class="news-item-title">布伦特福德的伊戈尔·蒂亚戈在对阵曼城的比赛中上演绝平</span>
          <span class="news-item-title-en">Brentford's Igor Thiago snatches late equaliser against Man City</span>
          <span class="news-value-point">💡 布伦特福德前锋伊戈尔·蒂亚戈在第 88 分钟扳平比分，让曼城未能将与英超领头羊阿森纳的积分差距缩小到 1 分</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/videos/c933g8x5jxmzo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼联以 3-1 的绝对优势战胜考文垂，自 8 月以来首次在英超联赛中取胜。由于早些时候球迷的抗议活动，开球时间推迟了95分钟。" data-title="Man Utd claim first win under Pochettino against Coventry" data-date="12-06 06:31" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-06 06:31</span>
          <span class="news-item-title">曼联在波切蒂诺的带领下首次战胜考文垂</span>
          <span class="news-item-title-en">Man Utd claim first win under Pochettino against Coventry</span>
          <span class="news-value-point">💡 曼联以 3-1 的绝对优势战胜考文垂，自 8 月以来首次在英超联赛中取胜</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cm2kl89ge30eo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="布伦特福德和曼城球员在英超联赛 1-1 平局中的评分。" data-title="Anderson shines as Igor Thiago gets reward - player ratings for Brentford v Man City" data-date="12-06 05:58" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-06 05:58</span>
          <span class="news-item-title">安德森表现出色，伊戈尔·蒂亚戈收获进球——布伦特福德对曼城的球员评分</span>
          <span class="news-item-title-en">Anderson shines as Igor Thiago gets reward - player ratings for Brentford v Man City</span>
          <span class="news-value-point">💡 布伦特福德和曼城球员在英超联赛 1-1 平局中的评分</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cm5y1gl3n5e4o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="排名垫底的水晶宫在过去几天里曾两次在补时阶段领先，但最终都未能取得胜利。" data-title="Frank stunned as Palace suffer late heartbreak twice in four days" data-date="12-06 02:48" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-06 02:48</span>
          <span class="news-item-title">水晶宫四天内两次在临近终场时被绝杀，弗兰克感到震惊</span>
          <span class="news-item-title-en">Frank stunned as Palace suffer late heartbreak twice in four days</span>
          <span class="news-value-point">💡 排名垫底的水晶宫在过去几天里曾两次在补时阶段领先，但最终都未能取得胜利</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/manchester-united-vs-coventry-city/report/559580" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="尽管球迷抗议导致开球时间延迟，曼联仍在老特拉福德以 3-1 战胜考文垂，结束了 11 场不胜的颓势。" data-title="Man Utd earn first win under Pochettino after protests delay game vs Coventry" data-date="12-06 02:35" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-06 02:35</span>
          <span class="news-item-title">在对阵考文垂的比赛因抗议而延迟后，曼联在波切蒂诺的带领下取得首场胜利</span>
          <span class="news-item-title-en">Man Utd earn first win under Pochettino after protests delay game vs Coventry</span>
          <span class="news-value-point">💡 尽管球迷抗议导致开球时间延迟，曼联仍在老特拉福德以 3-1 战胜考文垂，结束了 11 场不胜的颓势</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13620207/moises-caicedo-energises-chelsea-as-andoni-iraolas-liverpool-stall-amid-squad-depth-issues-premier-league-hits-and-misses" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Hits and misses: Caicedo energises Chelsea while Liverpool&#39;s progress stalls" data-title="Hits and misses: Caicedo energises Chelsea while Liverpool&#39;s progress stalls" data-date="12-06 02:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-06 02:00</span>
          <span class="news-item-title">喜与忧：凯塞多为切尔西注入活力，利物浦的进步停滞不前</span>
          <span class="news-item-title-en">Hits and misses: Caicedo energises Chelsea while Liverpool's progress stalls</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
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
        <a class="news-item" href="https://www.skysports.com/racing/news/12040/13620823/lulamba-nicky-hendersons-back-in-business-with-peterborough-chase-win-at-huntingdon" target="_blank" rel="noopener" data-cat="zonghe" data-summary="在亨廷登举行的Sky Bet彼得伯勒大奖赛中，Lulamba克服了一两次不稳定的跳跃，在本赛季成功回归，并在此过程中稳稳地将自己置于国王乔治大奖赛的视野中。" data-title="Lulamba back in business with Peterborough win" data-date="12-06 23:19" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-06 23:19</span>
          <span class="news-item-title">卢兰巴凭借战胜彼得伯勒重回胜利轨道</span>
          <span class="news-item-title-en">Lulamba back in business with Peterborough win</span>
          <span class="news-value-point">💡 在亨廷登举行的Sky Bet彼得伯勒大奖赛中，Lulamba克服了一两次不稳定的跳跃，在本赛季成功回归，并在此过程中稳稳地将自己置于国王乔治大奖…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/f1/news/12040/13620685/abu-dhabi-gp-max-verstappen-wins-thrilling-2026-formula-1-season-finale-from-oscar-piastri-and-kimi-antonelli" target="_blank" rel="noopener" data-cat="zonghe" data-summary="在倒数第二圈超越奥斯卡·皮亚斯特里后，马克斯·维斯塔潘赢得了激动人心的赛季收官之战阿布扎比大奖赛。" data-title="Verstappen wins thrilling F1 season" data-date="12-06 23:00" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-06 23:00</span>
          <span class="news-item-title">维斯塔潘赢得激动人心的F1赛季冠军</span>
          <span class="news-item-title-en">Verstappen wins thrilling F1 season</span>
          <span class="news-value-point">💡 在倒数第二圈超越奥斯卡·皮亚斯特里后，马克斯·维斯塔潘赢得了激动人心的赛季收官之战阿布扎比大奖赛</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/037/787.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 6 日消息，当地时间 12 月 2 日，2026 微软 Excel 世界锦标赛（MEWC）决赛在美国拉斯维加斯举办，中国选手张云翼（Zhang Yunyi）成功击败澳大利亚选手 Andrew Ngai，成为新一届 Excel 世界冠军，获得 2 万美元（IT之家注：现汇率约合 13.4 万元人民币）奖金及冠军腰带。IT之家了解到，本次总决赛一共有 12 名选手晋级，比赛考题为 Stubborn Snails（顽固蜗牛），时长 40 分钟。赛事采用淘汰制，每隔 5 分钟淘汰积分榜排名最后的选手，直到剩余 6 人，随后进入最后 10 分钟的冠军争夺战。这套考题包含 140 道题目和 5 道加分题，题目背景是玩家发现了老式游戏机 Bloom 8，其处理器已经损坏，玩家需要用 E" data-title="中国选手张云翼夺得 2026 微软 Excel 世界锦标赛冠军，斩获 2 万美元奖金" data-date="12-06 22:55" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-06 22:55</span>
          <span class="news-item-title">中国选手张云翼夺得 2026 微软 Excel 世界锦标赛冠军，斩获 2 万美元奖金</span>
          <span class="news-value-point">💡 IT之家 12 月 6 日消息，当地时间 12 月 2 日，2026 微软 Excel 世界锦标赛（MEWC）决赛在美国拉斯维加斯举办，中国选手…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-06/10743932.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新社哈尔滨12月6日电 (记者 王妮娜)2026—2027冰雪旅游产品推介会6日在哈尔滨启幕，立足国际视野展示哈尔滨冰雪大世界、太阳岛雪博会等景区的全新亮点，一批新场景、新玩法今冬集中亮相，向全球游客发出冬日邀约。" data-title="哈尔滨冰雪季推介会启幕  新玩法新场景邀约全球客" data-date="12-06 22:50" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-06 22:50</span>
          <span class="news-item-title">哈尔滨冰雪季推介会启幕  新玩法新场景邀约全球客</span>
          <span class="news-value-point">💡 中新社哈尔滨12月6日电 (记者 王妮娜)2026—2027冰雪旅游产品推介会6日在哈尔滨启幕，立足国际视野展示哈尔滨冰雪大世界、太阳岛雪博会等…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-06/10743929.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新社广西柳州12月6日电 题：千年侗寨过侗年 鼓楼笙歌引客来" data-title="（走进中国乡村）千年侗寨过侗年 鼓楼笙歌引客来" data-date="12-06 22:49" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-06 22:49</span>
          <span class="news-item-title">（走进中国乡村）千年侗寨过侗年 鼓楼笙歌引客来</span>
          <span class="news-value-point">💡 中新社广西柳州12月6日电 题：千年侗寨过侗年 鼓楼笙歌引客来</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-06/10743924.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新社重庆12月6日电 (记者 肖江川)随着最后一片T梁架设完成，世界跨径最大钢拱桥——重庆武隆至两江新区高速公路凤来大溪河特大桥主体工程6日宣告完工。" data-title="世界跨径最大钢拱桥凤来大溪河特大桥主体工程完工" data-date="12-06 22:47" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-06 22:47</span>
          <span class="news-item-title">世界跨径最大钢拱桥凤来大溪河特大桥主体工程完工</span>
          <span class="news-value-point">💡 中新社重庆12月6日电 (记者 肖江川)随着最后一片T梁架设完成，世界跨径最大钢拱桥——重庆武隆至两江新区高速公路凤来大溪河特大桥主体工程6日宣…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/peripherals/wearable-tech/wrist-mounted-radar-turns-your-forearm-into-a-multi-finger-force-sensitive-trackpad-millimeter-wave-radar-fits-in-a-4-to-5mm-watch-bezel-achieves-over-92-percent-gesture-accuracy-after-a-4-minute-ai-calibration" target="_blank" rel="noopener" data-cat="zonghe" data-summary="一种名为EpiPad的新型设备让用户能够通过前臂与设备进行交互，从而实现对设备的控制。" data-title="Wrist-mounted radar turns your forearm into a multi-finger, force-sensitive trackpad" data-date="12-06 22:40" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-06 22:40</span>
          <span class="news-item-title">腕部雷达将您的前臂变成一个多指、力敏的触控板</span>
          <span class="news-item-title-en">Wrist-mounted radar turns your forearm into a multi-finger, force-sensitive trackpad</span>
          <span class="news-value-point">💡 一种名为EpiPad的新型设备让用户能够通过前臂与设备进行交互，从而实现对设备的控制</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-07 00:30（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
