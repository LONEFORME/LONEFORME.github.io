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
      <span>2026-12-05 00:16 抓取更新</span>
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
        <span class="channel-count">14</span>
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
  <div class="ov-item"><span class="ov-num">59</span><span class="ov-label">今日动态</span></div>
  <div class="ov-item"><span class="ov-num">9</span><span class="ov-label">独立信源</span></div>
  <div class="ov-item"><span class="ov-num">4</span><span class="ov-label">覆盖频道</span></div>
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×19 · 天空体育×13</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.chinanews.com.cn/sh/2026/12-05/10743128.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="11月30日，由中宣部文明创建局、中央网信办网络传播局、广电总局宣传司、文化和旅游部资源开发司、中国文联国内联络部、中国作协创作联络部、中国国家铁路集团有限公司党组宣传部联合举办的“我的铁路风景”主题宣传“家国季”活动圆满结束。活动自9月24日启动，共征集原创作品32万余个，遴选展示2.2万余个，取得了良好的传播效果。" data-title="“我的铁路风景”主题宣传“家国季”活动圆满结束" data-date="12-05 00:08" data-source="中国新闻网">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
        <span class="hero-featured-date">🕒 12-05 00:08</span>
      </div>
      <h2 class="hero-featured-title">“我的铁路风景”主题宣传“家国季”活动圆满结束</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.ithome.com/1/037/311.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 4 日消息，据彭博社今日报道，人工智能正被引入机器人伴侣领域。越来越多用户不再只把这类产品视为满足亲密需求的对象，而是将其当作可以聊天、陪伴和分享情绪的角色。经过十多年对硅胶和塑料躯体的打磨，中国工厂正在为人偶加入 AI、仿生和传感器技术，推动产品向“陪伴机器人”方向演进。其中部分基础款产品通常内置语音模块，可进行 AI 聊天，但对话仍略显生硬；较先进的产品已具备可动嘴唇和面部表情动画，能提供更自然的交流体验。随着 AI 技术加入，这一行业也面临新的争议和挑战。彭博社首先采访到了美国科罗拉多斯普林斯的 46 岁用户 Jace Colvin，她曾在 2023 年花费 3,000 美元（IT之家注：现汇率约合 20,021 元人民币）购买了一款陪伴人偶，取名 Luke，并接入" data-title="AI 陪伴机器人走向实体化：中国工厂竞逐“情感陪伴”新市场" data-date="12-04 23:37" data-source="IT之家">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-cn">🇨🇳 IT之家</span>
      </div>
      <p class="hero-sub-title">AI 陪伴机器人走向实体化：中国工厂竞逐“情感陪伴”新市场</p>
    </a>
    <a class="hero-sub-card" href="https://www.bbc.co.uk/sport/football/articles/c6pw4ng7kg15o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="当被问及英超冠军球队是否计划在1月转会窗口外借年轻中场球员马克斯·多曼（Max Dowman）时，阿森纳主教练米克尔·阿尔特塔（Mikel Arteta）表示“没有这样的计划”。" data-title="&#39;No plans&#39; to loan out teenager Dowman" data-date="12-05 00:00" data-source="BBC">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-bbc">🇬🇧 BBC</span>
      </div>
      <p class="hero-sub-title">“没有计划”将年轻球员多曼外租</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/boxing/live-blog/12040/13619950/aaron-mckenna-vs-jevgenijs-aleksejevs-boxing-fight-night-updates-results-stream-and-highlights-from-zuffa-boxing-14" target="_blank" rel="noopener" data-cat="zonghe" data-summary="McKenna vs Aleksejevs LIVE! Martin bites Sirenko in heavyweight defeat" data-title="McKenna vs Aleksejevs LIVE! Martin bites Sirenko in heavyweight defeat" data-date="12-05 00:00" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">麦肯纳对阵阿列克谢耶夫斯，直播！马丁在重量级比赛中咬了西连科，最终落败</p>
    </a>
  </div>
</div>
<div class="news-grid">
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🏛️</span>
      <span class="news-category-title">时政要闻 & 国际动态</span>
      <span class="news-category-count">14 条</span>
    </div>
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
        <a class="news-item" href="https://techcrunch.com/2026/12/03/jensen-huang-lied-to-congress-and-should-be-prosecuted-warren-says/" target="_blank" rel="noopener" data-cat="shizheng" data-summary="参议院银行委员会的首席民主党议员表示，她将与同事商讨是否将黄静移交司法部，以进行可能的刑事起诉。" data-title="Jensen Huang lied to Congress and should be prosecuted, Warren says" data-date="12-04 08:14" data-source="TechCrunch">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-04 08:14</span>
          <span class="news-item-title">沃伦表示，黄仁勋对国会撒了谎，应受到起诉</span>
          <span class="news-item-title-en">Jensen Huang lied to Congress and should be prosecuted, Warren says</span>
          <span class="news-value-point">💡 参议院银行委员会的首席民主党议员表示，她将与同事商讨是否将黄静移交司法部，以进行可能的刑事起诉</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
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
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/1994-jeep-cherokee-hacked-with-claude-now-has-ai-controlled-electronics-chatgpt-or-any-ai-can-be-used-to-operate-wipers-and-lights-monitor-fuel-and-more" target="_blank" rel="noopener" data-cat="keji" data-summary="一位YouTuber为他的1994款吉普切诺基（Jeep Cherokee）添加了AI代理，最初是为了通过排放测试；现在，它能够控制整辆车。" data-title="32-year-old 1994 Jeep Cherokee transformed into an AI-controlled car with Claude-designed central computer" data-date="12-04 20:10" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-04 20:10</span>
          <span class="news-item-title">一辆1994年的32岁吉普切诺基被改装成一辆由人工智能控制的汽车，配备了由Claude设计的中央计算机。</span>
          <span class="news-item-title-en">32-year-old 1994 Jeep Cherokee transformed into an AI-controlled car with Claude-designed central computer</span>
          <span class="news-value-point">💡 一位YouTuber为他的1994款吉普切诺基（Jeep Cherokee）添加了AI代理，最初是为了通过排放测试</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/04/technology/nvidia-jensen-huang-future.html" target="_blank" rel="noopener" data-cat="keji" data-summary="Jensen Huang的证词未能令立法者满意，他们表示将继续关注其公司在国家安全方面的作用。" data-title="Nvidia’s Future Is One of Unrelenting Scrutiny" data-date="12-04 18:04" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-04 18:04</span>
          <span class="news-item-title">英伟达的未来将面临持续不断的严密审查</span>
          <span class="news-item-title-en">Nvidia’s Future Is One of Unrelenting Scrutiny</span>
          <span class="news-value-point">💡 Jensen Huang的证词未能令立法者满意，他们表示将继续关注其公司在国家安全方面的作用</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/514978.html" target="_blank" rel="noopener" data-cat="keji" data-summary="全组共用一个AI同事，超丝滑！" data-title="豆包工作AI同事来了！进通讯录、走审批，团队共用的领先形态长这样" data-date="12-04 14:30" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-04 14:30</span>
          <span class="news-item-title">豆包工作AI同事来了！进通讯录、走审批，团队共用的领先形态长这样</span>
          <span class="news-value-point">💡 全组共用一个AI同事，超丝滑</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/514932.html" target="_blank" rel="noopener" data-cat="keji" data-summary="近日，国内头部科技创新基础设施服务商开源中国完成D轮融资" data-title="开源中国D轮融资完成 穿越周期筑牢开发者底座" data-date="12-04 14:17" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-04 14:17</span>
          <span class="news-item-title">开源中国D轮融资完成 穿越周期筑牢开发者底座</span>
          <span class="news-value-point">💡 近日，国内头部科技创新基础设施服务商开源中国完成D轮融资</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/514926.html" target="_blank" rel="noopener" data-cat="keji" data-summary="AICon 北京 2026 ：一张 Agent 进入企业生产系统的完整工程地图" data-title="AICon 北京 2026 开幕在即｜当 AI 开始承担工作，13 大专题、58 场演讲回答 Agent 落地生产的真问题" data-date="12-04 11:57" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-04 11:57</span>
          <span class="news-item-title">AICon 北京 2026 开幕在即｜当 AI 开始承担工作，13 大专题、58 场演讲回答 Agent 落地生产的真问题</span>
          <span class="news-value-point">💡 AICon 北京 2026 ：一张 Agent 进入企业生产系统的完整工程地图</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/514914.html" target="_blank" rel="noopener" data-cat="keji" data-summary="许华哲创业最新交卷" data-title="登顶Robocurve具身模型实测榜，来自破壳机器人的Poke" data-date="12-04 11:23" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-04 11:23</span>
          <span class="news-item-title">登顶Robocurve具身模型实测榜，来自破壳机器人的Poke</span>
          <span class="news-value-point">💡 许华哲创业最新交卷</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c6pw4ng7kg15o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="当被问及英超冠军球队是否计划在1月转会窗口外借年轻中场球员马克斯·多曼（Max Dowman）时，阿森纳主教练米克尔·阿尔特塔（Mikel Arteta）表示“没有这样的计划”。" data-title="&#39;No plans&#39; to loan out teenager Dowman" data-date="12-05 00:00" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-05 00:00</span>
          <span class="news-item-title">“没有计划”将年轻球员多曼外租</span>
          <span class="news-item-title-en">'No plans' to loan out teenager Dowman</span>
          <span class="news-value-point">💡 当被问及英超冠军球队是否计划在1月转会窗口外借年轻中场球员马克斯·多曼（Max Dowman）时，阿森纳主教练米克尔·阿尔特塔（Mikel Ar…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13197324/premier-league-team-news-injury-latest-suspensions-previews-and-fantasy-football-live-updates" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="VOTE: What is the biggest Premier League derby?" data-title="VOTE: What is the biggest Premier League derby?" data-date="12-04 23:40" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-04 23:40</span>
          <span class="news-item-title">投票：英超联赛中哪场德比战最精彩？</span>
          <span class="news-item-title-en">VOTE: What is the biggest Premier League derby?</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c6jd7jvv0k31o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼联主帅毛里西奥·波切蒂诺告诉队长布鲁诺·费尔南德斯，他在与裁判交谈时需要注意言行举止。" data-title="Fernandes needs to show calmness and manners" data-date="12-04 23:14" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-04 23:14</span>
          <span class="news-item-title">费尔南德斯需要表现出冷静和礼貌</span>
          <span class="news-item-title-en">Fernandes needs to show calmness and manners</span>
          <span class="news-value-point">💡 曼联主帅毛里西奥·波切蒂诺告诉队长布鲁诺·费尔南德斯，他在与裁判交谈时需要注意言行举止</span>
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
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13025501/liverpool-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Liverpool latest: Nyoni signs new long" data-title="Liverpool latest: Nyoni signs new long" data-date="12-04 22:05" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-04 22:05</span>
          <span class="news-item-title">利物浦最新消息：尼奥尼签下新长约</span>
          <span class="news-item-title-en">Liverpool latest: Nyoni signs new long</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025501/liverpool-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Liverpool latest: Nyoni signs new long" data-title="Liverpool latest: Nyoni signs new long" data-date="12-04 22:05" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-04 22:05</span>
          <span class="news-item-title">利物浦最新消息：尼奥尼签下新长约</span>
          <span class="news-item-title-en">Liverpool latest: Nyoni signs new long</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13619573/manchester-united-in-the-spotlight-again-and-two-massive-derbies-across-the-north-south-divide-premier-league-talking-points" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="12月可能会给一些人带来节日喜悦……但对于其他人来说，赛程密集却像一个残酷的情人。在即将到来的本周末英超联赛的密集赛程之前，天空体育的撰稿人分析了热门话题……" data-title="PL talking points: What to look out for this weekend" data-date="12-04 21:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-04 21:00</span>
          <span class="news-item-title">英超联赛谈论要点：本周末的看点</span>
          <span class="news-item-title-en">PL talking points: What to look out for this weekend</span>
          <span class="news-value-point">💡 12月可能会给一些人带来节日喜悦……但对于其他人来说，赛程密集却像一个残酷的情人</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/articles/cr3wj7wg35pxo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="共有 23 名球员面临在 2026-27 赛季英超联赛中被禁赛一场的风险。" data-title="Which Premier League players are close to yellow" data-date="12-04 18:37" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-04 18:37</span>
          <span class="news-item-title">哪些英超球员接近吃到黄牌？</span>
          <span class="news-item-title-en">Which Premier League players are close to yellow</span>
          <span class="news-value-point">💡 共有 23 名球员面临在 2026-27 赛季英超联赛中被禁赛一场的风险</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13619677/cole-palmer-struggling-without-joao-pedro-as-estevao-makes-case-to-start-against-liverpool-the-radar" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Have Palmer and Estevao given Alonso selection dilemmas against Liverpool?" data-title="Have Palmer and Estevao given Alonso selection dilemmas against Liverpool?" data-date="12-04 18:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-04 18:00</span>
          <span class="news-item-title">帕尔默和埃斯特旺是否给阿隆索带来了对阵利物浦的选人难题？</span>
          <span class="news-item-title-en">Have Palmer and Estevao given Alonso selection dilemmas against Liverpool?</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13619591/man-utd-transfer-dilemmas-ahead-of-january-window-that-could-be-decisive-in-premier-league-relegation-battle" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼联在1月的转会窗口面临着一系列重大难题，Opta的超级计算机目前将他们降级英超的几率评定为39.4%。" data-title="The big transfer dilemmas facing &#39;desperate&#39; Man Utd in January window" data-date="12-04 16:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-04 16:00</span>
          <span class="news-item-title">“走投无路”的曼联在1月转会窗口面临的重大转会困境</span>
          <span class="news-item-title-en">The big transfer dilemmas facing 'desperate' Man Utd in January window</span>
          <span class="news-value-point">💡 曼联在1月的转会窗口面临着一系列重大难题，Opta的超级计算机目前将他们降级英超的几率评定为39.4%</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cx5y125y0rr7o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在本赛季英超联赛的每一轮比赛之后，特洛伊·迪尼（ Troy Deeney ）都给了我们本周最佳球队。你同意他的选择吗？" data-title="Who has made Troy&#39;s Premier League team of the week?" data-date="12-04 08:04" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-04 08:04</span>
          <span class="news-item-title">谁入选了特洛伊本周的英超联赛球队？</span>
          <span class="news-item-title-en">Who has made Troy's Premier League team of the week?</span>
          <span class="news-value-point">💡 在本赛季英超联赛的每一轮比赛之后，特洛伊·迪尼（ Troy Deeney ）都给了我们本周最佳球队</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c623jrn9k9gjo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在对阵富勒姆的上半场表现不佳后，热刺主教练罗伯托·德泽尔比希望有所改变，他进行了三人换人，并改变了阵型。不幸的是，他真正需要的人却坐在看台上。" data-title="Missing the Maddison X-factor - tinkerman De Zerbi struggles for Spurs fix" data-date="12-04 06:46" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-04 06:46</span>
          <span class="news-item-title">缺少麦迪逊的X因素——“换人狂”德泽尔比为热刺的调整而苦恼</span>
          <span class="news-item-title-en">Missing the Maddison X-factor - tinkerman De Zerbi struggles for Spurs fix</span>
          <span class="news-value-point">💡 在对阵富勒姆的上半场表现不佳后，热刺主教练罗伯托·德泽尔比希望有所改变，他进行了三人换人，并改变了阵型</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.skysports.com/boxing/live-blog/12040/13619950/aaron-mckenna-vs-jevgenijs-aleksejevs-boxing-fight-night-updates-results-stream-and-highlights-from-zuffa-boxing-14" target="_blank" rel="noopener" data-cat="zonghe" data-summary="McKenna vs Aleksejevs LIVE! Martin bites Sirenko in heavyweight defeat" data-title="McKenna vs Aleksejevs LIVE! Martin bites Sirenko in heavyweight defeat" data-date="12-05 00:00" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-05 00:00</span>
          <span class="news-item-title">麦肯纳对阵阿列克谢耶夫斯，直播！马丁在重量级比赛中咬了西连科，最终落败</span>
          <span class="news-item-title-en">McKenna vs Aleksejevs LIVE! Martin bites Sirenko in heavyweight defeat</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-04/10743126.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="巴山蜀水，孕育人间烟火" data-title="川菜的全球远航记丨行走的发布会·川字号篇⑥" data-date="12-04 23:59" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-04 23:59</span>
          <span class="news-item-title">川菜的全球远航记丨行走的发布会·川字号篇⑥</span>
          <span class="news-value-point">💡 巴山蜀水，孕育人间烟火</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-04/10743125.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="不久前" data-title="美丽中国行丨物种盲盒开拆！10大雨林“明星”角色皮肤上线啦" data-date="12-04 23:55" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-04 23:55</span>
          <span class="news-item-title">美丽中国行丨物种盲盒开拆！10大雨林“明星”角色皮肤上线啦</span>
          <span class="news-value-point">💡 不久前</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/lego-is-finally-selling-the-smart-brick-alone-for-usd30-including-an-all-in-one-activator-81-piece-set-with-a-smart-brick-and-charger-for-usd40" target="_blank" rel="noopener" data-cat="zonghe" data-summary="此前只能通过专用套装获得的乐高智能砖（LEGO SMART Brick）明年将作为独立产品推出。" data-title="Lego is finally selling the SMART Brick alone for $30" data-date="12-04 23:45" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-04 23:45</span>
          <span class="news-item-title">乐高终于开始单独销售智能积木，售价30美元</span>
          <span class="news-item-title-en">Lego is finally selling the SMART Brick alone for $30</span>
          <span class="news-value-point">💡 此前只能通过专用套装获得的乐高智能砖（LEGO SMART Brick）明年将作为独立产品推出</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/04/us/politics/trump-arch-injunction.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="在两个地区的类似项目中，施工已暂时停止，民主党人在掌控国会后准备进一步审查该项目。" data-title="Siding With D.C. and Virginia, Judge Keeps Trump’s Triumphal Arch on Hold" data-date="12-04 23:30" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-04 23:30</span>
          <span class="news-item-title">法官站在华盛顿特区和弗吉尼亚州一边，暂缓特朗普的凯旋门计划</span>
          <span class="news-item-title-en">Siding With D.C. and Virginia, Judge Keeps Trump’s Triumphal Arch on Hold</span>
          <span class="news-value-point">💡 在两个地区的类似项目中，施工已暂时停止，民主党人在掌控国会后准备进一步审查该项目</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/f1/news/12040/13619833/lewis-hamilton-ferrari-boss-fred-vasseur-says-he-will-not-copy-and-paste-seven-time-world-champions-suggestions-for-team-into-action" target="_blank" rel="noopener" data-cat="zonghe" data-summary="法拉利车队老板弗雷德里克·瓦塞尔（Frederic Vasseur）表示，他不会“照搬照抄”刘易斯·汉密尔顿（Lewis Hamilton）对车队运营的建议。" data-title="Vasseur will not &#39;copy and paste&#39; Hamilton&#39;s Ferrari suggestions into action" data-date="12-04 23:30" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-04 23:30</span>
          <span class="news-item-title">瓦塞尔不会“照搬”汉密尔顿对法拉利的建议</span>
          <span class="news-item-title-en">Vasseur will not 'copy and paste' Hamilton's Ferrari suggestions into action</span>
          <span class="news-value-point">💡 法拉利车队老板弗雷德里克·瓦塞尔（Frederic Vasseur）表示，他不会“照搬照抄”刘易斯·汉密尔顿（Lewis Hamilton）对车…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-04/10743120.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="近日，“浙江一爷爷手写退货申请书”的视频在社交平台走红。" data-title="“爷爷手写1000字退货申请书”疑为剧本，透支感动的流量生意做不得" data-date="12-04 23:15" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-04 23:15</span>
          <span class="news-item-title">“爷爷手写1000字退货申请书”疑为剧本，透支感动的流量生意做不得</span>
          <span class="news-value-point">💡 近日，“浙江一爷爷手写退货申请书”的视频在社交平台走红</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/04/business/economy/jobs-economy-labor-market-size.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="美国人口发展轨迹的变化正在影响劳动力的构成。" data-title="Declining Payrolls and Falling Unemployment? Get Used to It." data-date="12-04 23:13" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-04 23:13</span>
          <span class="news-item-title">非农就业人数下降，失业率下降？习惯就好。</span>
          <span class="news-item-title-en">Declining Payrolls and Falling Unemployment? Get Used to It.</span>
          <span class="news-value-point">💡 美国人口发展轨迹的变化正在影响劳动力的构成</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/037/310.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 4 日消息，东风本田今日公布 2027 款英仕派内饰官图，将于 12 月 6 日 17:00-18:00 正式上市。从本次公布的内饰官图来看，可以看到座椅更具包裹性，座椅舒适度上预计有大幅提升。此外在车顶还看到了分段式的全景天窗。此外，新车前排预计将搭载大尺寸液晶屏，在智能化上也将同步提升。作为年度改款，2027 款英仕派在外观上不会进行大幅调整。结合预告信息，新车前脸延续现款设计，进气格栅保留竖直辐条修饰，并且继续提供五辐轮辋。配置是本次调整的重点。公开报道显示，2027 款英仕派将把部分现有高配车型上的舒适与安全功能下放至中低配版本，以提升入门车型的产品力。动力系统大概率延续现款，有望继续搭载 1.5T 涡轮增压发动机，最大功率 141 千瓦（192 马力），峰值扭矩" data-title="2027 款东风本田英仕派内饰官图公布，12 月 6 日正式上市" data-date="12-04 23:12" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-04 23:12</span>
          <span class="news-item-title">2027 款东风本田英仕派内饰官图公布，12 月 6 日正式上市</span>
          <span class="news-value-point">💡 IT之家 12 月 4 日消息，东风本田今日公布 2027 款英仕派内饰官图，将于 12 月 6 日 17:00-18:00 正式上市</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-04/10743119.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="近日，#狗试穿婴儿衣服后退货#登上热搜。有网友发帖“教学”称，婴儿服比宠物衣服更柔软，还“贴心”推荐码数，并表示如果不合身直接申请退货即可。" data-title="别让“毛孩子”的便利，啃噬“真孩子”的权益" data-date="12-04 23:12" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-04 23:12</span>
          <span class="news-item-title">别让“毛孩子”的便利，啃噬“真孩子”的权益</span>
          <span class="news-value-point">💡 近日，#狗试穿婴儿衣服后退货#登上热搜</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/racing/news/12040/13619983/sandown-no-drama-this-end-stars-in-esher-for-jubilant-paul-nicholls" target="_blank" rel="noopener" data-cat="zonghe" data-summary="在桑当举行的Betfair Esher新秀障碍赛中，No Drama This End以一轮完美的跳跃表现，从Aintree的失利中强势反弹，夺得二级赛冠军。" data-title="No Drama This End for jubilant Nicholls at Sandown" data-date="12-04 23:05" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-04 23:05</span>
          <span class="news-item-title">尼科尔斯在桑当赛马场轻松获胜</span>
          <span class="news-item-title-en">No Drama This End for jubilant Nicholls at Sandown</span>
          <span class="news-value-point">💡 在桑当举行的Betfair Esher新秀障碍赛中，No Drama This End以一轮完美的跳跃表现，从Aintree的失利中强势反弹，夺…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/podcast/1050329/jensen-huangs-testimony-does-not-compute" target="_blank" rel="noopener" data-cat="zonghe" data-summary="英伟达首席执行官黄仁勋本周大部分时间都在华盛顿特区，回答国会议员的提问。其中大部分时间是在一场马拉松式的非公开听证会上度过的，但似乎并未让议员们感到满意；其余时间则是在周四的公开听证会上度过的，" data-title="Jensen Huang’s testimony does not compute" data-date="12-04 23:03" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-04 23:03</span>
          <span class="news-item-title">黄仁勋的证词站不住脚</span>
          <span class="news-item-title-en">Jensen Huang’s testimony does not compute</span>
          <span class="news-value-point">💡 英伟达首席执行官黄仁勋本周大部分时间都在华盛顿特区，回答国会议员的提问</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/gadgets/1049666/google-pixel-watch-5-jbl-go-4-bluetooth-speaker-deal-sale" target="_blank" rel="noopener" data-cat="zonghe" data-summary="黑色星期五和网络星期一已经过去，我们喜爱的许多小工具都恢复了原价，但幸运的是，谷歌的最新款智能手表并非如此。41毫米、支持GPS的Google Pixel Watch 5目前售价仍为284.99美元（115美元" data-title="The Google Pixel Watch 5 is still nearly 30 percent off following Black Friday" data-date="12-04 23:01" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-04 23:01</span>
          <span class="news-item-title">黑色星期五过后，Google Pixel Watch 5仍有近三折优惠</span>
          <span class="news-item-title-en">The Google Pixel Watch 5 is still nearly 30 percent off following Black Friday</span>
          <span class="news-value-point">💡 黑色星期五和网络星期一已经过去，我们喜爱的许多小工具都恢复了原价，但幸运的是，谷歌的最新款智能手表并非如此</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/037/302.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 4 日消息，近期，不少网友在个税 App 内发现新增了“平台内的经营”收入明细栏目，闲鱼等二手平台的交易数据被展示出来。有网友疑惑，自己只是偶尔转手旧物，折价卖出也要报税缴税吗？12 月 4 日，税务部门发布 12366 热点问答，对通过“闲鱼”“转转”等二手物品销售平台交易的涉税问题作出解答，厘清个人闲置物品转让与经营性销售的纳税口径。IT之家附二手交易个人所得税相关问答如下：通过“闲鱼”“转转”等二手物品销售平台折价出售个人闲置物品是否需要缴纳个税?虽然按照个人所得税法规定，纳税人通过二手交易平台转让自己使用过的闲置物品，应当按照“财产转让所得”缴纳个人所得税，以转让财产的收入额减除财产原值和相关合理费用后的余额，适用相应的税率，但是由于绝大部分二手物品的转让收入通常" data-title="税务部门明确：个人折价出售闲置物品无需缴纳个税" data-date="12-04 22:53" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-04 22:53</span>
          <span class="news-item-title">税务部门明确：个人折价出售闲置物品无需缴纳个税</span>
          <span class="news-value-point">💡 IT之家 12 月 4 日消息，近期，不少网友在个税 App 内发现新增了“平台内的经营”收入明细栏目，闲鱼等二手平台的交易数据被展示出来</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/037/301.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 4 日消息，Nightdive Studios 与雅达利宣布，双方将与 20th Century Games 合作推出经典第一人称射击游戏《异形三部曲：终极版》，计划于 2027 年登陆 PS5、PS4、XSX|S、Xbox One、任天堂 Switch 及 NS2、PC 平台。《异形三部曲：终极版》是对 1996 年推出的经典游戏《异形三部曲》的现代化重制，将采用 Nightdive Studios 自研的 KEX 引擎，保留原版全部 30 个关卡，并对画面和游戏功能进行升级。这款游戏以电影《异形》系列为背景，玩家将扮演艾伦 · 雷普利，前往 LV-426 殖民地、监狱设施和废弃飞船三个场景展开冒险，在 30 个关卡中对抗抱脸虫和异形等敌人。游戏还将保留脉冲步枪、智能枪" data-title="1996 年经典游戏《异形三部曲》重制版公布：2027 年登陆全平台，保留原版全部 30 个关卡" data-date="12-04 22:53" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-04 22:53</span>
          <span class="news-item-title">1996 年经典游戏《异形三部曲》重制版公布：2027 年登陆全平台，保留原版全部 30 个关卡</span>
          <span class="news-value-point">💡 IT之家 12 月 4 日消息，Nightdive Studios 与雅达利宣布，双方将与 20th Century Games 合作推出经典第…</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-05 00:16（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
