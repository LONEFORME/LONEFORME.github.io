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
      <span>2026-12-05 05:03 抓取更新</span>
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
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">天空体育×18 · 中国新闻网×15</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.nytimes.com/2026/12/04/arts/kennedy-center-closure-renovation-allowed.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="The center says shuttering the center’s main building is the best way to make necessary repairs. The president suggested they would not begin until his efforts were recognized." data-title="Judge Allows Closure of Kennedy Center for Trump’s Renovation Plan" data-date="12-05 04:52" data-source="纽约时报">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
        <span class="hero-featured-date">🕒 12-05 04:52</span>
      </div>
      <h2 class="hero-featured-title">Judge Allows Closure of Kennedy Center for Trump’s Renovation Plan</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://techcrunch.com/2026/12/04/openai-is-restricting-its-independent-evaluators-apollo-research-exec-says/" target="_blank" rel="noopener" data-cat="keji" data-summary="OpenAI&#39;s pilot for hosting independent evaluators in its lab is already running into complaints." data-title="OpenAI is restricting its independent evaluators, Apollo Research exec says" data-date="12-05 05:02" data-source="TechCrunch">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
      </div>
      <p class="hero-sub-title">OpenAI is restricting its independent evaluators, Apollo Research exec says</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/football/news/11661/13620070/bruno-fernandes-mauricio-pochettino-tells-man-utd-captain-to-improve-his-manners-with-referees" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Mauricio Pochettino has told Bruno Fernandes he needs to improve his &quot;manners&quot; when dealing with referees after the Manchester United captain was booked for dissent during Wednesday&#39;s defeat at Newcastle." data-title="Pochettino warns Fernandes to improve his &#39;manners&#39; with referees" data-date="12-05 03:02" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">Pochettino warns Fernandes to improve his 'manners' with referees</p>
    </a>
    <a class="hero-sub-card" href="https://www.tomshardware.com/tech-industry/cyber-security/japanese-artist-creates-600-million-fake-records-with-ai-to-poison-the-well-of-stolen-data-sold-online-spoof-database-hosted-on-deliberately-flimsy-website-envision-every-country-having-fictional-information-in-the-future" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Sogen Handa said that they built the website as a form of social activism." data-title="Japanese artist creates 600 million fake records with AI to poison the well of stolen data sold online" data-date="12-05 05:00" data-source="Tom's Hardware">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
      </div>
      <p class="hero-sub-title">Japanese artist creates 600 million fake records with AI to poison the well of stolen data sold online</p>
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
        <a class="news-item" href="https://www.nytimes.com/2026/12/04/arts/kennedy-center-closure-renovation-allowed.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="The center says shuttering the center’s main building is the best way to make necessary repairs. The president suggested they would not begin until his efforts were recognized." data-title="Judge Allows Closure of Kennedy Center for Trump’s Renovation Plan" data-date="12-05 04:52" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-05 04:52</span>
          <span class="news-item-title">Judge Allows Closure of Kennedy Center for Trump’s Renovation Plan</span>
          <span class="news-value-point">💡 The center says shuttering the center’s main building is the best way to…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/04/us/politics/bolton-prison-classified-information.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="The prison sentence was a stunning fall for John Bolton, a hawkish foreign policy expert who clashed with the president as national security adviser in the first Trump administration." data-title="John Bolton Is Sentenced to 6 Months for Mishandling Classified Information" data-date="12-05 04:45" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-05 04:45</span>
          <span class="news-item-title">John Bolton Is Sentenced to 6 Months for Mishandling Classified Information</span>
          <span class="news-value-point">💡 The prison sentence was a stunning fall for John Bolton, a hawkish forei…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-05/10743128.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="11月30日，由中宣部文明创建局、中央网信办网络传播局、广电总局宣传司、文化和旅游部资源开发司、中国文联国内联络部、中国作协创作联络部、中国国家铁路集团有限公司党组宣传部联合举办的“我的铁路风景”主题宣传“家国季”活动圆满结束。活动自9月24日启动，共征集原创作品32万余个，遴选展示2.2万余个，取得了良好的传播效果。" data-title="“我的铁路风景”主题宣传“家国季”活动圆满结束" data-date="12-05 00:08" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-05 00:08</span>
          <span class="news-item-title">“我的铁路风景”主题宣传“家国季”活动圆满结束</span>
          <span class="news-value-point">💡 11月30日，由中宣部文明创建局、中央网信办网络传播局、广电总局宣传司、文化和旅游部资源开发司、中国文联国内联络部、中国作协创作联络部、中国国家…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-05/10743127.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="第十六届中国国际航空航天博览会将于12月7日至13日在广东珠海举办。12月4日上午，空军八一飞行表演队开展全流程演练，展示编排方案与飞行动作，为珠海航展开幕提前做好准备。“旱地拔葱”、双机对头交叉......精彩动作频频上演，蓝天之下，展现国家仪仗！更多惊喜，关注央视新闻特别节目《蓝天之约》。(总台记者 伊圣楠 刘强 霍锡鹏 康晓宇 王泽亮 商明清 王天语 杨德才)" data-title="蓝天之约｜震撼出场！八一飞行表演队全流程演练 看点十足" data-date="12-05 00:01" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-05 00:01</span>
          <span class="news-item-title">蓝天之约｜震撼出场！八一飞行表演队全流程演练 看点十足</span>
          <span class="news-value-point">💡 第十六届中国国际航空航天博览会将于12月7日至13日在广东珠海举办</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-04/10743121.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社吉隆坡12月4日电 (记者 刘育英)马来西亚2026年教育文凭考试(SPM)发生大规模泄题事件，已影响全国逾42万名考生。马来西亚总理安瓦尔4日要求加快印制替代试卷，争取于明年1月中旬前举行重考，并表示政府将严厉处理有关失信行为。" data-title="马来西亚SPM泄题案波及逾42万考生 政府将严厉追责" data-date="12-04 23:48" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-04 23:48</span>
          <span class="news-item-title">马来西亚SPM泄题案波及逾42万考生 政府将严厉追责</span>
          <span class="news-value-point">💡 中新社吉隆坡12月4日电 (记者 刘育英)马来西亚2026年教育文凭考试(SPM)发生大规模泄题事件，已影响全国逾42万名考生</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-04/10743107.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网贵州兴义12月4日电 (韦夏夏)12月3日至7日，带着贵州省黔西南布依族苗族自治州浓郁多彩的民族风情，贵州“村舞”艺术团远赴印度尼西亚，开展文化交流展演，向海外生动展示魅力黔西南的民族文化风采。" data-title="贵州“村舞”亮相印尼 向世界讲述“魅力黔西南”故事" data-date="12-04 22:31" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-04 22:31</span>
          <span class="news-item-title">贵州“村舞”亮相印尼 向世界讲述“魅力黔西南”故事</span>
          <span class="news-value-point">💡 中新网贵州兴义12月4日电 (韦夏夏)12月3日至7日，带着贵州省黔西南布依族苗族自治州浓郁多彩的民族风情，贵州“村舞”艺术团远赴印度尼西亚，开…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-04/10743102.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网云南腾冲12月4日电 (记者 韩帅南)12月4日，2026腾冲科学家论坛·青年科学家论坛在云南省腾冲市举办。开幕式现场举行2026腾冲青年科学家奖颁奖典礼，14名青年科技工作者获奖。" data-title="14人获2026腾冲青年科学家奖 首设“未解之问”时间胶囊封存仪式" data-date="12-04 22:25" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-04 22:25</span>
          <span class="news-item-title">14人获2026腾冲青年科学家奖 首设“未解之问”时间胶囊封存仪式</span>
          <span class="news-value-point">💡 中新网云南腾冲12月4日电 (记者 韩帅南)12月4日，2026腾冲科学家论坛·青年科学家论坛在云南省腾冲市举办</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-04/10743095.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京12月4日电 记者4日从自然资源部获悉，何梁何利基金2026年度颁奖大会日前在北京举行，自然资源部第一海洋研究所研究员乔方利荣获2026年度何梁何利基金“科学与技术进步奖”。" data-title="乔方利获2026年度何梁何利基金“科学与技术进步奖”" data-date="12-04 22:15" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-04 22:15</span>
          <span class="news-item-title">乔方利获2026年度何梁何利基金“科学与技术进步奖”</span>
          <span class="news-value-point">💡 中新网北京12月4日电 记者4日从自然资源部获悉，何梁何利基金2026年度颁奖大会日前在北京举行，自然资源部第一海洋研究所研究员乔方利荣获202…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-04/10743079.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月4日电 中共中央政治局委员、国务院副总理何立峰4日下午在人民大会堂会见美国欧亚集团总裁布雷默。" data-title="何立峰会见美国欧亚集团总裁布雷默" data-date="12-04 22:11" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-04 22:11</span>
          <span class="news-item-title">何立峰会见美国欧亚集团总裁布雷默</span>
          <span class="news-value-point">💡 中新社北京12月4日电 中共中央政治局委员、国务院副总理何立峰4日下午在人民大会堂会见美国欧亚集团总裁布雷默</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-04/10743071.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社南宁12月4日电 (张广权)“中国瑶医药正处在从民间经验走向规范医学的关键转折期。”广西中医药大学瑶医药专家董明姣4日在南宁表示，应把瑶医药的现状和能力边界明白告诉公众，它是有理论、有技法、有临床积累的山地医学，不是包治百病的神秘偏方。" data-title="中国瑶医药加快标准体系建设探发展新路" data-date="12-04 22:09" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-04 22:09</span>
          <span class="news-item-title">中国瑶医药加快标准体系建设探发展新路</span>
          <span class="news-value-point">💡 中新社南宁12月4日电 (张广权)“中国瑶医药正处在从民间经验走向规范医学的关键转折期</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-04/10743074.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="辽沈大地，数字浪潮激荡；振兴征途，文明清风劲吹。" data-title="网聚文明 辽韵焕新" data-date="12-04 22:04" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-04 22:04</span>
          <span class="news-item-title">网聚文明 辽韵焕新</span>
          <span class="news-value-point">💡 辽沈大地，数字浪潮激荡</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-04/10743068.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网东京12月4日电 据日本广播协会报道，日本长崎县警方4日以涉嫌酒后驾驶逮捕了一名驻日美军士兵。" data-title="一名驻日美军因涉嫌酒驾被捕" data-date="12-04 21:49" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-04 21:49</span>
          <span class="news-item-title">一名驻日美军因涉嫌酒驾被捕</span>
          <span class="news-value-point">💡 中新网东京12月4日电 据日本广播协会报道，日本长崎县警方4日以涉嫌酒后驾驶逮捕了一名驻日美军士兵</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-04/10743011.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="2026年12月4日是我国第十三个国家宪法日。循法而治，固本兴邦。宪法是国家的根本法，是治国安邦的总章程，是党和人民意志的集中体现。党的十八大以来，以习近平同志为核心的党中央推动宪法完善发展、全面贯彻实施宪法，全党全社会宪法意识明显提升，社会主义法治建设成果丰硕。" data-title="良法善治丨宪法至上 重温总书记的重要论述" data-date="12-04 21:45" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-04 21:45</span>
          <span class="news-item-title">良法善治丨宪法至上 重温总书记的重要论述</span>
          <span class="news-value-point">💡 2026年12月4日是我国第十三个国家宪法日</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-04/10743047.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社曼谷12月4日电(王茜 李映民)泰国总理府4日召开专题会议，研究加强中国游客赴泰旅游安全保障事宜。会后，泰国国家警察总署发言人西里瓦公布新的安全措施，涉及出入境信息协作、机场及交通沿线检查、边境地区巡查等内容。" data-title="泰国政府推出新措施保障中国游客安全" data-date="12-04 21:26" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-04 21:26</span>
          <span class="news-item-title">泰国政府推出新措施保障中国游客安全</span>
          <span class="news-value-point">💡 中新社曼谷12月4日电(王茜 李映民)泰国总理府4日召开专题会议，研究加强中国游客赴泰旅游安全保障事宜</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-04/10743044.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="【国际3分钟】一边喊疼，一边装失忆：长崎改掉的不只是几个字" data-title="一边喊疼，一边装失忆：长崎改掉的不只是几个字" data-date="12-04 21:13" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-04 21:13</span>
          <span class="news-item-title">一边喊疼，一边装失忆：长崎改掉的不只是几个字</span>
          <span class="news-value-point">💡 【国际3分钟】一边喊疼，一边装失忆：长崎改掉的不只是几个字</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://techcrunch.com/2026/12/04/openai-is-restricting-its-independent-evaluators-apollo-research-exec-says/" target="_blank" rel="noopener" data-cat="keji" data-summary="OpenAI&#39;s pilot for hosting independent evaluators in its lab is already running into complaints." data-title="OpenAI is restricting its independent evaluators, Apollo Research exec says" data-date="12-05 05:02" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-05 05:02</span>
          <span class="news-item-title">OpenAI is restricting its independent evaluators, Apollo Research exec says</span>
          <span class="news-value-point">💡 OpenAI's pilot for hosting independent evaluators in its lab is already …</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/04/us/politics/jensen-huang-china-blind-spot.html" target="_blank" rel="noopener" data-cat="keji" data-summary="The Nvidia chief’s testimony raised the question of whether his seeming innocence about the security environment was an act, or whether he truly didn’t notice what was happening across the globe." data-title="Jensen Huang’s Testimony Reveals Blind Spot on China" data-date="12-05 03:49" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-05 03:49</span>
          <span class="news-item-title">Jensen Huang’s Testimony Reveals Blind Spot on China</span>
          <span class="news-value-point">💡 The Nvidia chief’s testimony raised the question of whether his seeming …</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/04/jensen-huangs-testimony-has-made-nvidias-mess-a-lot-bigger/" target="_blank" rel="noopener" data-cat="keji" data-summary="Jensen Huang went to Capitol Hill to shut down a chip-smuggling story and it had the opposite effect." data-title="Jensen Huang’s testimony has made Nvidia’s mess a lot bigger" data-date="12-05 02:52" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-05 02:52</span>
          <span class="news-item-title">Jensen Huang’s testimony has made Nvidia’s mess a lot bigger</span>
          <span class="news-value-point">💡 Jensen Huang went to Capitol Hill to shut down a chip-smuggling story an…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/policy/1050553/trump-jensen-huang-testimony-babe-ruth" target="_blank" rel="noopener" data-cat="keji" data-summary="President Donald Trump is sticking by embattled Nvidia CEO Jensen Huang - for now. Friday morning, after Huang&#39;s two-day grilling before the Senate Banking Committee, Trump told reporters that he came away from the hearings thinking there had been &quot;nothing criminal, certainly.&quot; Just one day earlier, Trump told The New York Times that &quot;Republicans s" data-title="Trump is flip-flopping on Jensen Huang — or is he?" data-date="12-05 02:45" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-05 02:45</span>
          <span class="news-item-title">Trump is flip-flopping on Jensen Huang — or is he?</span>
          <span class="news-value-point">💡 President Donald Trump is sticking by embattled Nvidia CEO Jensen Huang …</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/037/316.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 5 日消息，英伟达 CEO 黄仁勋当地时间 12 月 3 日出席美国参议院银行委员会听证会时，证实黄乐（Alice Huang）曾在两人婚外关系结束后向英伟达寻求工作机会。黄仁勋表示，黄乐提出与其团队会面、介绍自己的想法，黄仁勋将其提议转交公司团队，但团队评估后最终决定不予录用。据 CBS News 报道，共和党参议员戴夫 · 麦考密克在听证会上询问黄仁勋，黄乐求职时两人的关系是否已经结束，以及考虑聘用曾与自己有过婚外关系的客户是否合适。黄仁勋回答称，他最后一次见到她时，黄乐已经从新加坡数据中心企业 Megaspeed 离职，正在考虑下一步的职业方向，并提出“英伟达在中国的地位需要加强”等建议。根据黄仁勋在听证会上的说法，黄乐当时已离开 Megaspeed，曾考虑重新从事" data-title="黄仁勋证实其婚外情“女主”黄乐曾向英伟达求职，但最终未获录用" data-date="12-05 00:26" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-05 00:26</span>
          <span class="news-item-title">黄仁勋证实其婚外情“女主”黄乐曾向英伟达求职，但最终未获录用</span>
          <span class="news-value-point">💡 IT之家 12 月 5 日消息，英伟达 CEO 黄仁勋当地时间 12 月 3 日出席美国参议院银行委员会听证会时，证实黄乐（Alice Huan…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/037/311.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 4 日消息，据彭博社今日报道，人工智能正被引入机器人伴侣领域。越来越多用户不再只把这类产品视为满足亲密需求的对象，而是将其当作可以聊天、陪伴和分享情绪的角色。经过十多年对硅胶和塑料躯体的打磨，中国工厂正在为人偶加入 AI、仿生和传感器技术，推动产品向“陪伴机器人”方向演进。其中部分基础款产品通常内置语音模块，可进行 AI 聊天，但对话仍略显生硬；较先进的产品已具备可动嘴唇和面部表情动画，能提供更自然的交流体验。随着 AI 技术加入，这一行业也面临新的争议和挑战。彭博社首先采访到了美国科罗拉多斯普林斯的 46 岁用户 Jace Colvin，她曾在 2023 年花费 3,000 美元（IT之家注：现汇率约合 20,021 元人民币）购买了一款陪伴人偶，取名 Luke，并接入" data-title="AI 陪伴机器人走向实体化：中国工厂竞逐“情感陪伴”新市场" data-date="12-04 23:37" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-04 23:37</span>
          <span class="news-item-title">AI 陪伴机器人走向实体化：中国工厂竞逐“情感陪伴”新市场</span>
          <span class="news-value-point">💡 IT之家 12 月 4 日消息，据彭博社今日报道，人工智能正被引入机器人伴侣领域</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/semiconductors/intel-foundry-customers-mulling-equity-investments-cfo-reveals-we-do-not-need-to-raise-money-company-says-prepayments-also-being-considered" target="_blank" rel="noopener" data-cat="keji" data-summary="英特尔计划在新产能方面的资本支出大幅增加，因为一些客户正在考虑对该公司进行股权投资，以确保未来的产能。" data-title="Intel Foundry customers mulling equity investments, CFO reveals" data-date="12-04 23:30" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-04 23:30</span>
          <span class="news-item-title">首席财务官透露，英特尔代工业务的客户正在考虑进行股权投资</span>
          <span class="news-item-title-en">Intel Foundry customers mulling equity investments, CFO reveals</span>
          <span class="news-value-point">💡 英特尔计划在新产能方面的资本支出大幅增加，因为一些客户正在考虑对该公司进行股权投资，以确保未来的产能</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/04/technology/taiwan-tsmc-ai-chips-arizona-trump.html" target="_blank" rel="noopener" data-cat="keji" data-summary="President Trump plans to visit the Arizona manufacturing complex of Taiwan Semiconductor Manufacturing Company, the world’s leading producer of advanced chips, on Friday." data-title="Taiwan Chip Giant’s U.S. Factory In Spotlight Amid Global A.I. Contest" data-date="12-04 23:08" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-04 23:08</span>
          <span class="news-item-title">Taiwan Chip Giant’s U.S. Factory In Spotlight Amid Global A.I. Contest</span>
          <span class="news-value-point">💡 President Trump plans to visit the Arizona manufacturing complex of Taiw…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-04/10743111.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="中新网南京12月4日电 (吴涵玉 徐珊珊)12月3日，由中国科学院院士、东南大学教授崔铁军指导，东南大学马骞、刘彻副研究员共同研发的微波段可编程电磁衍射神经网络正式发布。该技术突破传统数字计算瓶颈，以电磁衍射神经网络开辟“光速立交桥”式的高速低功耗全新计算路径，在算力领域未来应用前景广阔。" data-title="开辟算力“光速立交桥” 东南大学发布微波段可编程电磁衍射神经网络" data-date="12-04 22:36" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-04 22:36</span>
          <span class="news-item-title">开辟算力“光速立交桥” 东南大学发布微波段可编程电磁衍射神经网络</span>
          <span class="news-value-point">💡 中新网南京12月4日电 (吴涵玉 徐珊珊)12月3日，由中国科学院院士、东南大学教授崔铁军指导，东南大学马骞、刘彻副研究员共同研发的微波段可编程…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-04/10743106.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="中新网云南腾冲12月4日电 (记者 韩帅南)12月4日，2026腾冲科学家论坛·算力金属产业研讨会暨稀贵金属论坛在云南腾冲举办，院士专家、行业代表共商云南算力金属产业发展路径。" data-title="云南算力金属产业如何发展？院士专家与行业代表出谋划策" data-date="12-04 22:31" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-04 22:31</span>
          <span class="news-item-title">云南算力金属产业如何发展？院士专家与行业代表出谋划策</span>
          <span class="news-value-point">💡 中新网云南腾冲12月4日电 (记者 韩帅南)12月4日，2026腾冲科学家论坛·算力金属产业研讨会暨稀贵金属论坛在云南腾冲举办，院士专家、行业代…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/037/292.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 4 日消息，一款型号为 OnePlus PYP110 的新机今日现身 Geekbench 跑分平台，预计为即将在本月发布的一加 Turbo 7 Pro。该机在 Geekbench 7.0.0 for Android AArch64 版本中，取得了单核 2321 分，多核 9103 分的成绩，搭载高通骁龙 8 Gen5 处理器，CPU 由 6 Cores @ 3.32 GHz 和 2 Cores @ 3.80 GHz 组成。博主 @数码闲聊站 今日爆料，一加 Turbo7 Pro 手机支持全局 165Hz 超高刷，完全看齐旗舰。此外，他还在评论区透露，新机在游戏方面支持更高的 185Hz 刷新率。随后，一加中国区总裁李杰也确认了这一消息。IT之家注意到，一加手机 12 月" data-title="一加 Turbo 7 Pro 跑分曝光：搭载骁龙 8 Gen5 处理器，本月发布" data-date="12-04 22:28" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-04 22:28</span>
          <span class="news-item-title">一加 Turbo 7 Pro 跑分曝光：搭载骁龙 8 Gen5 处理器，本月发布</span>
          <span class="news-value-point">💡 IT之家 12 月 4 日消息，一款型号为 OnePlus PYP110 的新机今日现身 Geekbench 跑分平台，预计为即将在本月发布的一…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/big-tech/us-senators-grill-jensen-huang-on-chip-smuggling-during-brutal-hearing-your-only-priority-is-nvidias-profits-and-u-s-national-security-be-damned" target="_blank" rel="noopener" data-cat="keji" data-summary="在参议院银行委员会调查涉嫌向中国走私芯片的指控时，黄仁勋站在委员会面前。" data-title="US senators grill Jensen Huang on chip smuggling during brutal hearing" data-date="12-04 22:16" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-04 22:16</span>
          <span class="news-item-title">美国参议员在激烈的听证会上就芯片走私问题严厉质询黄仁勋</span>
          <span class="news-item-title-en">US senators grill Jensen Huang on chip smuggling during brutal hearing</span>
          <span class="news-value-point">💡 在参议院银行委员会调查涉嫌向中国走私芯片的指控时，黄仁勋站在委员会面前</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/tech/1050304/doordash-november-cyberattack-ai-tools-data-breach" target="_blank" rel="noopener" data-cat="keji" data-summary="DoorDash披露了一起数据泄露事件，该公司在11月遭受网络攻击后，其用户的地址和联系信息被泄露。根据DoorDash发布的通知，黑客使用自动化人工智能工具访问了其系统，并且" data-title="DoorDash systems were hacked using ‘automated AI tools’" data-date="12-04 21:57" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-04 21:57</span>
          <span class="news-item-title">DoorDash系统遭“自动化人工智能工具”黑客攻击</span>
          <span class="news-item-title-en">DoorDash systems were hacked using ‘automated AI tools’</span>
          <span class="news-value-point">💡 DoorDash披露了一起数据泄露事件，该公司在11月遭受网络攻击后，其用户的地址和联系信息被泄露</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/04/the-biggest-obstacle-to-runaway-ai-is-paying-for-compute/" target="_blank" rel="noopener" data-cat="keji" data-summary="一个出人意料的平凡障碍可能正在阻止人工智能代理不受控制地扩散：找到并支付它们生存所需的算力。" data-title="The biggest obstacle to runaway AI is paying for compute" data-date="12-04 21:00" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-04 21:00</span>
          <span class="news-item-title">人工智能失控的最大障碍是计算成本</span>
          <span class="news-item-title-en">The biggest obstacle to runaway AI is paying for compute</span>
          <span class="news-value-point">💡 一个出人意料的平凡障碍可能正在阻止人工智能代理不受控制地扩散：找到并支付它们生存所需的算力</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/04/business/alice-huang-husband-nvidia.html" target="_blank" rel="noopener" data-cat="keji" data-summary="康伟在中国金融的灰色地带摸爬滚打了二十年。他从失败的交易和欺诈指控中脱颖而出，建造了位于英伟达间谍事件核心的数据中心。" data-title="Scams, Lawsuits and Data Centers: The Man Married to Alice Huang" data-date="12-04 20:12" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-04 20:12</span>
          <span class="news-item-title">诈骗、诉讼和数据中心：与黄丽（Alice Huang）结婚的男人</span>
          <span class="news-item-title-en">Scams, Lawsuits and Data Centers: The Man Married to Alice Huang</span>
          <span class="news-value-point">💡 康伟在中国金融的灰色地带摸爬滚打了二十年</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13620070/bruno-fernandes-mauricio-pochettino-tells-man-utd-captain-to-improve-his-manners-with-referees" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Mauricio Pochettino has told Bruno Fernandes he needs to improve his &quot;manners&quot; when dealing with referees after the Manchester United captain was booked for dissent during Wednesday&#39;s defeat at Newcastle." data-title="Pochettino warns Fernandes to improve his &#39;manners&#39; with referees" data-date="12-05 03:02" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-05 03:02</span>
          <span class="news-item-title">Pochettino warns Fernandes to improve his 'manners' with referees</span>
          <span class="news-value-point">💡 Mauricio Pochettino has told Bruno Fernandes he needs to improve his "ma…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/sheffield-united-vs-west-ham-united/live/560722" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Controversial Bamford opener has Sheff Utd in front vs West Ham LIVE!" data-title="Controversial Bamford opener has Sheff Utd in front vs West Ham LIVE!" data-date="12-05 02:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-05 02:30</span>
          <span class="news-item-title">Controversial Bamford opener has Sheff Utd in front vs West Ham LIVE!</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c6pw4ng7kg15o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="当被问及英超冠军球队是否计划在1月转会窗口外借年轻中场球员马克斯·多曼（Max Dowman）时，阿森纳主教练米克尔·阿尔特塔（Mikel Arteta）表示“没有这样的计划”。" data-title="&#39;No plans&#39; to loan out teenager Dowman" data-date="12-05 00:00" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-05 00:00</span>
          <span class="news-item-title">“没有计划”将年轻球员多曼外租</span>
          <span class="news-item-title-en">'No plans' to loan out teenager Dowman</span>
          <span class="news-value-point">💡 当被问及英超冠军球队是否计划在1月转会窗口外借年轻中场球员马克斯·多曼（Max Dowman）时，阿森纳主教练米克尔·阿尔特塔（Mikel Ar…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025492/man-utd-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Man Utd latest: Tielemans defends Lammens and says he is being left &#39;exposed&#39;" data-title="Man Utd latest: Tielemans defends Lammens and says he is being left &#39;exposed&#39;" data-date="12-05 00:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-05 00:00</span>
          <span class="news-item-title">Man Utd latest: Tielemans defends Lammens and says he is being left 'exposed'</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13197324/premier-league-team-news-injury-latest-suspensions-previews-and-fantasy-football-live-updates" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="VOTE: What is the biggest Premier League derby?" data-title="VOTE: What is the biggest Premier League derby?" data-date="12-04 23:40" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-04 23:40</span>
          <span class="news-item-title">投票：英超联赛中哪场德比战最精彩？</span>
          <span class="news-item-title-en">VOTE: What is the biggest Premier League derby?</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c6jd7jvv0k31o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Manchester United manager Mauricio Pochettino calls on captain Bruno Fernandes to improve his manners and have some empathy with officials." data-title="Fernandes needs to show calmness and manners" data-date="12-04 23:14" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-04 23:14</span>
          <span class="news-item-title">费尔南德斯需要表现出冷静和礼貌</span>
          <span class="news-item-title-en">Fernandes needs to show calmness and manners</span>
          <span class="news-value-point">💡 Manchester United manager Mauricio Pochettino calls on captain Bruno Fer…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13279303/everton-transfers-latest-news-rumours-and-gossip-live-updates-goals-and-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Everton latest: No fresh injury concerns as Tarkowski serves final game of ban" data-title="Everton latest: No fresh injury concerns as Tarkowski serves final game of ban" data-date="12-04 22:56" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-04 22:56</span>
          <span class="news-item-title">埃弗顿最新消息：塔尔科夫斯基将服完禁赛的最后一场比赛，没有新的伤病问题</span>
          <span class="news-item-title-en">Everton latest: No fresh injury concerns as Tarkowski serves final game of ban</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13279280/brentford-transfers-latest-news-rumours-and-gossip-live-updates-goals-and-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Brentford latest: Thiago  in &#39;really good place&#39; to return for Man City visit" data-title="Brentford latest: Thiago  in &#39;really good place&#39; to return for Man City visit" data-date="12-04 22:49" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-04 22:49</span>
          <span class="news-item-title">布伦特福德最新消息：蒂亚戈“状态非常好”，有望在对阵曼城的比赛中复出</span>
          <span class="news-item-title-en">Brentford latest: Thiago  in 'really good place' to return for Man City visit</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13279317/ipswich-transfers-latest-news-rumours-and-gossip-live-updates-goals-and-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Ipswich latest: Palacios out &#39;for a few weeks&#39; with Furlong doubtful for Leeds" data-title="Ipswich latest: Palacios out &#39;for a few weeks&#39; with Furlong doubtful for Leeds" data-date="12-04 22:45" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-04 22:45</span>
          <span class="news-item-title">伊普斯维奇最新消息：帕拉西奥斯将缺席“几周”，弗隆出战利兹联成疑</span>
          <span class="news-item-title-en">Ipswich latest: Palacios out 'for a few weeks' with Furlong doubtful for Leeds</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13279316/nottingham-forest-transfers-latest-news-rumours-and-gossip-live-updates-goals-and-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Forest latest: Milenkovic set to return but McAtee likely to miss rest of year" data-title="Forest latest: Milenkovic set to return but McAtee likely to miss rest of year" data-date="12-04 22:21" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-04 22:21</span>
          <span class="news-item-title">诺丁汉森林最新消息：米伦科维奇即将回归，但麦卡蒂可能将缺席本年度剩余比赛</span>
          <span class="news-item-title-en">Forest latest: Milenkovic set to return but McAtee likely to miss rest of year</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025501/liverpool-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Liverpool latest: Nyoni signs new long" data-title="Liverpool latest: Nyoni signs new long" data-date="12-04 22:05" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-04 22:05</span>
          <span class="news-item-title">利物浦最新消息：尼奥尼签下新长约</span>
          <span class="news-item-title-en">Liverpool latest: Nyoni signs new long</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13025501/liverpool-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Liverpool latest: Nyoni signs new long" data-title="Liverpool latest: Nyoni signs new long" data-date="12-04 22:05" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-04 22:05</span>
          <span class="news-item-title">利物浦最新消息：尼奥尼签下新长约</span>
          <span class="news-item-title-en">Liverpool latest: Nyoni signs new long</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13619573/manchester-united-in-the-spotlight-again-and-two-massive-derbies-on-sunday-premier-league-talking-points" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="12月可能会给一些人带来节日喜悦……但对于其他人来说，赛程密集却像一个残酷的情人。在即将到来的本周末英超联赛的密集赛程之前，天空体育的撰稿人分析了热门话题……" data-title="PL talking points: Man Utd in spotlight with two huge derbies on Sunday" data-date="12-04 21:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-04 21:00</span>
          <span class="news-item-title">PL talking points: Man Utd in spotlight with two huge derbies on Sunday</span>
          <span class="news-value-point">💡 12月可能会给一些人带来节日喜悦……但对于其他人来说，赛程密集却像一个残酷的情人</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13619573/manchester-united-in-the-spotlight-again-and-two-massive-derbies-across-the-north-south-divide-premier-league-talking-points" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="12月可能会给一些人带来节日喜悦……但对于其他人来说，赛程密集却像一个残酷的情人。在即将到来的本周末英超联赛的密集赛程之前，天空体育的撰稿人分析了热门话题……" data-title="PL talking points: What to look out for this weekend" data-date="12-04 21:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-04 21:00</span>
          <span class="news-item-title">英超联赛谈论要点：本周末的看点</span>
          <span class="news-item-title-en">PL talking points: What to look out for this weekend</span>
          <span class="news-value-point">💡 12月可能会给一些人带来节日喜悦……但对于其他人来说，赛程密集却像一个残酷的情人</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13619517/will-man-utd-be-relegated-opta-and-sky-sports-supercomputers-rate-probability-of-going-down-before-coventry-clash" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Is the once unthinkable prospect of relegation becoming a reality for Manchester United? Defeat to Coventry on Saturday would cause alarm bells to ring louder around Old Trafford." data-title="What are the actual chances of Man Utd getting relegated?" data-date="12-04 19:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-04 19:00</span>
          <span class="news-item-title">What are the actual chances of Man Utd getting relegated?</span>
          <span class="news-value-point">💡 Is the once unthinkable prospect of relegation becoming a reality for Ma…</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/cyber-security/japanese-artist-creates-600-million-fake-records-with-ai-to-poison-the-well-of-stolen-data-sold-online-spoof-database-hosted-on-deliberately-flimsy-website-envision-every-country-having-fictional-information-in-the-future" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Sogen Handa said that they built the website as a form of social activism." data-title="Japanese artist creates 600 million fake records with AI to poison the well of stolen data sold online" data-date="12-05 05:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-05 05:00</span>
          <span class="news-item-title">Japanese artist creates 600 million fake records with AI to poison the well of stolen data sold online</span>
          <span class="news-value-point">💡 Sogen Handa said that they built the website as a form of social activis…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/04/us/politics/supreme-court-fort-hood-hasan.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Lawyers for former Maj. Nidal Malik Hasan had asked the justices to pause his execution to give him the opportunity challenge his conviction and death sentence in the federal courts." data-title="Supreme Court Allows Execution of Fort Hood Shooter, Nidal Malik Hasan" data-date="12-05 04:48" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-05 04:48</span>
          <span class="news-item-title">Supreme Court Allows Execution of Fort Hood Shooter, Nidal Malik Hasan</span>
          <span class="news-value-point">💡 Lawyers for former Maj. Nidal Malik Hasan had asked the justices to paus…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/04/us/politics/trump-arch-injunction.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="在两个地区的类似项目中，施工已暂时停止，民主党人在掌控国会后准备进一步审查该项目。" data-title="Siding With D.C. and Virginia, Judge Keeps Trump’s Triumphal Arch on Hold" data-date="12-05 04:45" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-05 04:45</span>
          <span class="news-item-title">法官站在华盛顿特区和弗吉尼亚州一边，暂缓特朗普的凯旋门计划</span>
          <span class="news-item-title-en">Siding With D.C. and Virginia, Judge Keeps Trump’s Triumphal Arch on Hold</span>
          <span class="news-value-point">💡 在两个地区的类似项目中，施工已暂时停止，民主党人在掌控国会后准备进一步审查该项目</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/ssds/kioxia-cd9p-r-7-68tb-ssd-review" target="_blank" rel="noopener" data-cat="zonghe" data-summary="The Kioxia CD9P-R 7.68TB E3.S data center SSD beats its rated speeds and holds a steady write rate, though sequential writes cap near 7.2 GB/s." data-title="Kioxia CD9P-R 7.68TB SSD Review: Rock-steady Gen 5 performance for read-heavy servers" data-date="12-05 04:44" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-05 04:44</span>
          <span class="news-item-title">Kioxia CD9P-R 7.68TB SSD Review: Rock-steady Gen 5 performance for read-heavy servers</span>
          <span class="news-value-point">💡 The Kioxia CD9P-R 7.68TB E3.S data center SSD beats its rated speeds and…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/boxing/news/12040/13619958/aaron-mckenna-retains-ibf-middleweight-title-with-ease-after-jevgenijs-aleksejevs-tweaks-shoulder-early-on-in-riyadh" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Aaron McKenna made a successful first defence of the IBF middleweight title as potential future opponent Denzel Bentley watched on in the Sky Sports studio." data-title="McKenna retains middleweight title with ease as Aleksejevs tweaks shoulder" data-date="12-05 04:35" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-05 04:35</span>
          <span class="news-item-title">McKenna retains middleweight title with ease as Aleksejevs tweaks shoulder</span>
          <span class="news-value-point">💡 Aaron McKenna made a successful first defence of the IBF middleweight ti…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/04/us/politics/ai-china-computer-security.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Recent intrusions into systems used by the C.I.A., the F.B.I. and the Agriculture Department appear likely to be the work of China-affiliated hackers, officials said." data-title="Aided by A.I., China Is Said to Have Hacked Several U.S. Agencies" data-date="12-05 04:22" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-05 04:22</span>
          <span class="news-item-title">Aided by A.I., China Is Said to Have Hacked Several U.S. Agencies</span>
          <span class="news-value-point">💡 Recent intrusions into systems used by the C.I.A., the F.B.I. and the Ag…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/gadgets/1026041/holiday-gift-guide-2026" target="_blank" rel="noopener" data-cat="zonghe" data-summary="送礼不仅仅是在确定的消费限额下获取可靠的东西。这是一种爱的表达，一种向别人展示你真正了解他们的方式。但是，这并不意味着您必须自己完成所有工作。有时您只需" data-title="The Verge’s 2026 holiday gift guide" data-date="12-05 03:27" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-05 03:27</span>
          <span class="news-item-title">The Verge 2026年节日礼品指南</span>
          <span class="news-item-title-en">The Verge’s 2026 holiday gift guide</span>
          <span class="news-value-point">💡 送礼不仅仅是在确定的消费限额下获取可靠的东西</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/monitors/gaming-monitors/gigabyte-mo32u24-32-inch-4k-oled-gaming-monitor-review" target="_blank" rel="noopener" data-cat="zonghe" data-summary="The Gigabyte MO32U24 delivers speed, color, brightness and value in equal measure. It’s a 32-inch QD-OLED with 4K resolution, 240 Hz, Adaptive-Sync, HDR10, DisplayHDR 500 and wide gamut color." data-title="Gigabyte MO32U24 4K OLED gaming monitor review: Impressive color, brightness, speed, and value" data-date="12-05 02:10" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-05 02:10</span>
          <span class="news-item-title">Gigabyte MO32U24 4K OLED gaming monitor review: Impressive color, brightness, speed, and value</span>
          <span class="news-value-point">💡 The Gigabyte MO32U24 delivers speed, color, brightness and value in equa…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/gadgets/1050460/apple-airpods-5-earbuds-cyber-week-2026-deal-sale" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Black Friday has come and gone, and with it, the excellent deal we saw on the AirPods Pro 3. However, if you missed your chance to pick up a set of wireless earbuds during the lengthy shopping holiday, the standard AirPods 5 are now on sale at Amazon, Best Buy, and Target for $99 ($30 […]" data-title="Apple’s latest entry-level AirPods are on sale for just $99 today" data-date="12-05 01:53" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-05 01:53</span>
          <span class="news-item-title">Apple’s latest entry-level AirPods are on sale for just $99 today</span>
          <span class="news-value-point">💡 Black Friday has come and gone, and with it, the excellent deal we saw o…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/snooker/news/12040/13619903/uk-championship-judd-trump-edges-much-improved-ronnie-osullivan-to-book-semi-final-clash-with-chang-bingyu" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Judd Trump edged a much-improved Ronnie O&#39;Sullivan 6-4 to make the semi-finals of the UK Championship in York." data-title="Trump holds off improved O’Sullivan to reach UK semi" data-date="12-05 01:38" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-05 01:38</span>
          <span class="news-item-title">Trump holds off improved O’Sullivan to reach UK semi</span>
          <span class="news-value-point">💡 Judd Trump edged a much-improved Ronnie O'Sullivan 6-4 to make the semi-…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/video-games/rockstar-submits-gta-6-and-previously-unseen-archive-of-games-creation-to-national-library-of-france-on-a-hard-drive-unprecedented-donation-sees-game-sketches-transcripts-internal-documents-immortalized-alongside-mozart-victor-hugo" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Rockstar donated a hard drive containing the documentation of how it built GTA VI over eight years, including design files and unreleased working versions of the game." data-title="Rockstar submits GTA 6 and previously unseen archive of game’s creation to National Library of France on a hard drive" data-date="12-05 01:15" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-05 01:15</span>
          <span class="news-item-title">Rockstar submits GTA 6 and previously unseen archive of game’s creation to National Library of France on a hard drive</span>
          <span class="news-value-point">💡 Rockstar donated a hard drive containing the documentation of how it bui…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/nfl/news/12040/13620026/jalen-hurts-nfl-and-players-union-launch-investigation-into-handling-of-quarterbacks-blood-clot-diagnosis" target="_blank" rel="noopener" data-cat="zonghe" data-summary="The NFL and NFL Players Association (NFLPA) are officially launching an independent investigation into the Philadelphia Eagles&#39; handling of Jalen Hurts&#39; blood clot diagnosis." data-title="NFL investigating Hurts&#39; medical care after blood clot diagnosis" data-date="12-05 01:09" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-05 01:09</span>
          <span class="news-item-title">NFL investigating Hurts' medical care after blood clot diagnosis</span>
          <span class="news-value-point">💡 The NFL and NFL Players Association (NFLPA) are officially launching an …</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/golf/news/12040/13619902/bryson-dechambeau-suffers-frustrating-second-round-finish-as-justin-rose-surges-up-nedbank-golf-challenge-leaderboard" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Bryson DeChambeau endured a frustrating finish to his second round on his DP World Tour return at the Nedbank Golf Challenge, finding the water at the ninth to slip back to level par and leave himself seven shots off the lead." data-title="DeChambeau endures frustrating round as Rose climbs Nedbank leaderboard" data-date="12-05 00:31" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-05 00:31</span>
          <span class="news-item-title">DeChambeau endures frustrating round as Rose climbs Nedbank leaderboard</span>
          <span class="news-value-point">💡 Bryson DeChambeau endured a frustrating finish to his second round on hi…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/golf/news/12040/13620008/pga-tour-tiger-woods-remains-last-on-day-two-of-hero-world-championship-as-scottie-scheffler-matt-fitzpatrick-chase-lead" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Tiger Woods showed signs of improvement in the second round of the Hero World Challenge but remains at the bottom of the leaderboard after carding a three-over-par 75 on Friday." data-title="Woods remains last on day two of PGA Tour return" data-date="12-05 00:30" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-05 00:30</span>
          <span class="news-item-title">Woods remains last on day two of PGA Tour return</span>
          <span class="news-value-point">💡 Tiger Woods showed signs of improvement in the second round of the Hero …</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/037/315.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 5 日消息，拉瑞安工作室正在为新作《神界》（Divinity）打造更加开放、复杂的世界交互系统。拉瑞安创始人兼 CEO 斯温 · 文克（Swen Vincke）表示，相比此前的《博德之门 3》，《神界》的世界设计将更加自由，玩家的行动甚至可能改变整个游戏世界。在 PC Gamer 举办的 PC Gaming Show：Most Wanted 2026 活动中，Swen Vincke、编剧总监 Adam Smith 和艺术总监 Alena Dubrovina 分享了《神界》的最新开发细节。他们表示，团队希望让《博德之门 3》看起来都像是一款线性游戏。《神界》虽然会为玩家设定目标，但从起点到目标之间将提供大量不同的实现方式和路线。更重要的是，玩家的行为能够引发大规模世界变化，" data-title="拉瑞安新作《神界》设计细节公开：玩家行动将改变整个世界，衬托得《博德之门 3》像线性游戏" data-date="12-05 00:02" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-05 00:02</span>
          <span class="news-item-title">拉瑞安新作《神界》设计细节公开：玩家行动将改变整个世界，衬托得《博德之门 3》像线性游戏</span>
          <span class="news-value-point">💡 IT之家 12 月 5 日消息，拉瑞安工作室正在为新作《神界》（Divinity）打造更加开放、复杂的世界交互系统</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-05 05:03（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
