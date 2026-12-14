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
      <span>2026-12-14 11:53 抓取更新</span>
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
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×23 · 天空体育×11</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.chinanews.com.cn/gj/2026/12-14/10748191.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网首尔12月14日电 (记者 金旭)中国驻首尔旅游办事处当地时间13日举办“中国味道”美食文化体验活动。韩国旅游美食达人、中韩媒体记者等嘉宾共40余人参加。" data-title="“中国味道”美食文化体验活动在韩国首尔举办" data-date="12-14 11:50" data-source="中国新闻网">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
        <span class="hero-featured-date">🕒 12-14 11:50</span>
      </div>
      <h2 class="hero-featured-title">“中国味道”美食文化体验活动在韩国首尔举办</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.ithome.com/1/041/397.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 14 日消息，诺贝尔奖得主杰弗里 · 辛顿（Geoffrey Hinton）警告称，先进的人工智能（AI）可能会策划出足以瘫痪大型银行的网络攻击。此前，外界对 AI 发现广泛使用的加密技术漏洞的能力产生担忧，导致加密货币市场震荡，同时推高了网络安全相关股票的股价。在当地时间上周五发布的“生命未来研究所”（Future of Life Institute）专访中，被誉为“AI 教父”的辛顿表示：“我认为大型银行遭到攻击的可能性很大。”辛顿指出，银行可以防御那些它们能理解的攻击，但更强大的 AI 系统可能会策划出安全团队难以预料的攻击手段。这位英裔加拿大计算机科学家、认知科学家和认知心理学家表示：“我只是认为银行系统并不安全。”他因在人工神经网络（当今大语言模型的基础）方面的" data-title="“AI 教父”辛顿：大型银行很有可能被 AI 攻陷" data-date="12-14 11:31" data-source="IT之家">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-cn">🇨🇳 IT之家</span>
      </div>
      <p class="hero-sub-title">“AI 教父”辛顿：大型银行很有可能被 AI 攻陷</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/football/news/12040/13623511/manchester-united-mauricio-pochettino-says-squad-good-enough-to-avoid-premier-league-relegation-despite-crystal-palace-defeat" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼联主教练毛里西奥·波切蒂诺（Mauricio Pochettino）被迫坚持认为，尽管在对阵水晶宫的比赛中以 1:2 落败，跌至英超联赛的垫底位置，但他的球队“足够出色”，能够保级。" data-title="Poch: Man Utd &#39;good enough&#39; to stay up despite dropping joint" data-date="12-14 06:36" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">波切蒂诺：尽管跌出前四，但曼联“足够出色”以保住排名</p>
    </a>
    <a class="hero-sub-card" href="https://www.chinanews.com.cn/sh/2026/12-14/10748211.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="别让流量幻象遮蔽未成年人求学本心" data-title="“读书不如当主播”？别让流量幻象遮蔽未成年人求学本心" data-date="12-14 11:47" data-source="中国新闻网">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
      </div>
      <p class="hero-sub-title">“读书不如当主播”？别让流量幻象遮蔽未成年人求学本心</p>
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
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-14/10748191.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网首尔12月14日电 (记者 金旭)中国驻首尔旅游办事处当地时间13日举办“中国味道”美食文化体验活动。韩国旅游美食达人、中韩媒体记者等嘉宾共40余人参加。" data-title="“中国味道”美食文化体验活动在韩国首尔举办" data-date="12-14 11:50" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-14 11:50</span>
          <span class="news-item-title">“中国味道”美食文化体验活动在韩国首尔举办</span>
          <span class="news-value-point">💡 中新网首尔12月14日电 (记者 金旭)中国驻首尔旅游办事处当地时间13日举办“中国味道”美食文化体验活动</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-14/10748192.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="新华社快讯：习近平同塞浦路斯总统赫里斯托祖利季斯就中塞建交55周年互致贺电。" data-title="习近平同塞浦路斯总统赫里斯托祖利季斯就中塞建交55周年互致贺电" data-date="12-14 11:41" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-14 11:41</span>
          <span class="news-item-title">习近平同塞浦路斯总统赫里斯托祖利季斯就中塞建交55周年互致贺电</span>
          <span class="news-value-point">💡 新华社快讯：习近平同塞浦路斯总统赫里斯托祖利季斯就中塞建交55周年互致贺电</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-14/10748182.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社美国迈阿密12月13日电 (记者 郭金超 黄钰钦 谢雁冰)当地时间12月13日晚，中国国家主席习近平在迈阿密出席二十国集团峰会期间会见欧洲理事会主席科斯塔和欧盟委员会主席冯德莱恩。" data-title="习近平会见欧洲理事会主席科斯塔、欧盟委员会主席冯德莱恩" data-date="12-14 11:39" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-14 11:39</span>
          <span class="news-item-title">习近平会见欧洲理事会主席科斯塔、欧盟委员会主席冯德莱恩</span>
          <span class="news-value-point">💡 中新社美国迈阿密12月13日电 (记者 郭金超 黄钰钦 谢雁冰)当地时间12月13日晚，中国国家主席习近平在迈阿密出席二十国集团峰会期间会见欧洲…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-14/10748120.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="二十国集团(G20)领导人第二十一次峰会即将在美国佛罗里达州迈阿密举行。连日来，迈阿密街头巷尾装点一新，静待峰会时刻到来。" data-title="迈阿密静待G20峰会时刻" data-date="12-14 11:30" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-14 11:30</span>
          <span class="news-item-title">迈阿密静待G20峰会时刻</span>
          <span class="news-value-point">💡 二十国集团(G20)领导人第二十一次峰会即将在美国佛罗里达州迈阿密举行</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-14/10748180.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社美国迈阿密12月13日电 (记者 郭金超 陈孟统 黄钰钦)当地时间12月13日晚，中国国家主席习近平在迈阿密出席二十国集团峰会期间会见德国总理默茨。" data-title="习近平会见德国总理默茨" data-date="12-14 11:25" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-14 11:25</span>
          <span class="news-item-title">习近平会见德国总理默茨</span>
          <span class="news-value-point">💡 中新社美国迈阿密12月13日电 (记者 郭金超 陈孟统 黄钰钦)当地时间12月13日晚，中国国家主席习近平在迈阿密出席二十国集团峰会期间会见德国…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-14/10748178.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月14日电 据俄罗斯塔斯社、《生意人报》等俄媒14日报道，俄罗斯外长拉夫罗夫已抵达美国迈阿密，准备出席G20峰会。" data-title="俄外长拉夫罗夫抵达迈阿密，专机绕飞“不友好国家”耗时21小时20分钟；普京将线上参加G20峰会" data-date="12-14 11:05" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-14 11:05</span>
          <span class="news-item-title">俄外长拉夫罗夫抵达迈阿密，专机绕飞“不友好国家”耗时21小时20分钟；普京将线上参加G20峰会</span>
          <span class="news-value-point">💡 中新网12月14日电 据俄罗斯塔斯社、《生意人报》等俄媒14日报道，俄罗斯外长拉夫罗夫已抵达美国迈阿密，准备出席G20峰会</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-14/10748171.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="特朗普计划与艾森科特会面，内塔尼亚胡号召游行示威，称“我们才刚刚开始” | 国际早察" data-title="特朗普计划与艾森科特会面，内塔尼亚胡号召游行示威，称“我们才刚刚开始”" data-date="12-14 11:02" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-14 11:02</span>
          <span class="news-item-title">特朗普计划与艾森科特会面，内塔尼亚胡号召游行示威，称“我们才刚刚开始”</span>
          <span class="news-value-point">💡 特朗普计划与艾森科特会面，内塔尼亚胡号召游行示威，称“我们才刚刚开始” | 国际早察</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-14/10748163.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月14日电 12月12日，由文化和旅游部主办的2026中国国际旅游交易会在海口海南国际会展中心开幕。" data-title="旅游列车“开”进旅交会，国铁集团集中展示铁旅融合成果" data-date="12-14 10:53" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-14 10:53</span>
          <span class="news-item-title">旅游列车“开”进旅交会，国铁集团集中展示铁旅融合成果</span>
          <span class="news-value-point">💡 中新网12月14日电 12月12日，由文化和旅游部主办的2026中国国际旅游交易会在海口海南国际会展中心开幕</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-14/10748160.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京12月14日电 13日，中国行政体制改革研究会主办的第十五届中国行政改革论坛在北京召开。本届论坛是国家社科基金学术社团资助项目。" data-title="第十五届中国行政改革论坛在北京举行" data-date="12-14 10:53" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-14 10:53</span>
          <span class="news-item-title">第十五届中国行政改革论坛在北京举行</span>
          <span class="news-value-point">💡 中新网北京12月14日电 13日，中国行政体制改革研究会主办的第十五届中国行政改革论坛在北京召开</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-14/10748118.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="闪评丨核动力潜艇 高超音速导弹：日本军事扩张野心昭然若揭" data-title="核动力潜艇 高超音速导弹：日本军事扩张野心昭然若揭" data-date="12-14 10:35" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-14 10:35</span>
          <span class="news-item-title">核动力潜艇 高超音速导弹：日本军事扩张野心昭然若揭</span>
          <span class="news-value-point">💡 闪评丨核动力潜艇 高超音速导弹：日本军事扩张野心昭然若揭</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-14/10748124.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网广东珠海12月14日电 题：一展三区，中国航展已远不止是航展" data-title="一展三区，中国航展已远不止是航展" data-date="12-14 10:33" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-14 10:33</span>
          <span class="news-item-title">一展三区，中国航展已远不止是航展</span>
          <span class="news-value-point">💡 中新网广东珠海12月14日电 题：一展三区，中国航展已远不止是航展</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-14/10748113.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="全球媒体聚焦 | 日媒：历史责任不容淡化 举债扩军不可取" data-title="日媒：历史责任不容淡化 举债扩军不可取" data-date="12-14 10:28" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-14 10:28</span>
          <span class="news-item-title">日媒：历史责任不容淡化 举债扩军不可取</span>
          <span class="news-value-point">💡 全球媒体聚焦 | 日媒：历史责任不容淡化 举债扩军不可取</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/13/us/politics/democratic-national-convention-philadelphia.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="总统候选人提名大会将于2028年8月7日至10日在关键的摇摆州宾夕法尼亚州举行。" data-title="Philadelphia to Host 2028 Democratic National Convention" data-date="12-14 10:28" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-14 10:28</span>
          <span class="news-item-title">费城将主办2028年民主党全国代表大会</span>
          <span class="news-item-title-en">Philadelphia to Host 2028 Democratic National Convention</span>
          <span class="news-value-point">💡 总统候选人提名大会将于2028年8月7日至10日在关键的摇摆州宾夕法尼亚州举行</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/13/us/politics/trump-xi-china-denuclearization.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="值此特朗普总统再次与习近平会晤，以期遏制中国核武库增长之际，有新的证据表明，中国正在加速核武器的扩充。" data-title="Trump and China at Odds Over Nuclear Arms Control Ahead of G20" data-date="12-14 08:44" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-14 08:44</span>
          <span class="news-item-title">G20峰会前夕，特朗普与中国在核武器管控问题上存在分歧</span>
          <span class="news-item-title-en">Trump and China at Odds Over Nuclear Arms Control Ahead of G20</span>
          <span class="news-value-point">💡 值此特朗普总统再次与习近平会晤，以期遏制中国核武库增长之际，有新的证据表明，中国正在加速核武器的扩充</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cvde10d11lppo/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="shizheng" data-summary="英国首相贝安德告诉记者，他不会离场抗议，而是继续与会，并谴责俄罗斯入侵乌克兰。" data-title="贝安德称若普京透过影片参加G20峰会 他将提出公开谴责" data-date="12-14 08:28" data-source="BBC">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-14 08:28</span>
          <span class="news-item-title">贝安德称若普京透过影片参加G20峰会 他将提出公开谴责</span>
          <span class="news-value-point">💡 英国首相贝安德告诉记者，他不会离场抗议，而是继续与会，并谴责俄罗斯入侵乌克兰</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.ithome.com/1/041/397.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 14 日消息，诺贝尔奖得主杰弗里 · 辛顿（Geoffrey Hinton）警告称，先进的人工智能（AI）可能会策划出足以瘫痪大型银行的网络攻击。此前，外界对 AI 发现广泛使用的加密技术漏洞的能力产生担忧，导致加密货币市场震荡，同时推高了网络安全相关股票的股价。在当地时间上周五发布的“生命未来研究所”（Future of Life Institute）专访中，被誉为“AI 教父”的辛顿表示：“我认为大型银行遭到攻击的可能性很大。”辛顿指出，银行可以防御那些它们能理解的攻击，但更强大的 AI 系统可能会策划出安全团队难以预料的攻击手段。这位英裔加拿大计算机科学家、认知科学家和认知心理学家表示：“我只是认为银行系统并不安全。”他因在人工神经网络（当今大语言模型的基础）方面的" data-title="“AI 教父”辛顿：大型银行很有可能被 AI 攻陷" data-date="12-14 11:31" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-14 11:31</span>
          <span class="news-item-title">“AI 教父”辛顿：大型银行很有可能被 AI 攻陷</span>
          <span class="news-value-point">💡 IT之家 12 月 14 日消息，诺贝尔奖得主杰弗里 · 辛顿（Geoffrey Hinton）警告称，先进的人工智能（AI）可能会策划出足以瘫…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/041/394.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 14 日消息，芯片设计企业恒一纪元 (Hengyi Era) 近日在 2026 RISC-V 产业发展大会上发布了其 CPU 内核“长风 1 号”。这一 IP 在 SPECint_base2006 整数性能基准测试中以 3GHz 的频率达成 77 分的成绩，微架构 IPC ＞ 25/GHz，优于阿里巴巴达摩院玄铁 C950，为 RISC-V 指令集内核在该测试上的迄今为止全球最好表现。而在更为现代的 SPEC CPU 2017 基准测试中，“长风 1 号”以 3GHz 在整数基频 (int_base) 项目中得到了 ＞8.4 的成绩，同样优于玄铁 C950。IT之家了解到，“长风 1 号”符合 RVA 23.1 配置文件，拥有 4 组 256bit 的 RVV 1.0 合" data-title="RISC-V 最好表现：恒一纪元发布 SPECint 2006 超 25/GHz CPU 长风 1 号" data-date="12-14 11:06" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-14 11:06</span>
          <span class="news-item-title">RISC-V 最好表现：恒一纪元发布 SPECint 2006 超 25/GHz CPU 长风 1 号</span>
          <span class="news-value-point">💡 IT之家 12 月 14 日消息，芯片设计企业恒一纪元 (Hengyi Era) 近日在 2026 RISC-V 产业发展大会上发布了其 CPU…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/13/business/china-us-rare-earths.html" target="_blank" rel="noopener" data-cat="keji" data-summary="一些金属的价格在中国飙升至其价格的100多倍，供应中断可能会威胁到Nvidia先进芯片的生产。" data-title="Rare Earth Shortages Raise the Stakes for Trump’s Meeting With Xi" data-date="12-14 11:06" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-14 11:06</span>
          <span class="news-item-title">稀土短缺加大了特朗普与习近平会晤的赌注</span>
          <span class="news-item-title-en">Rare Earth Shortages Raise the Stakes for Trump’s Meeting With Xi</span>
          <span class="news-value-point">💡 一些金属的价格在中国飙升至其价格的100多倍，供应中断可能会威胁到Nvidia先进芯片的生产</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/041/392.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 14 日消息，近期层出不穷的“硬盘杀手”软件 Bug 已经够糟了，谷歌的 Antigravity AI 编程工具似乎也成了其中一员。多位开发者报告称，该公司的这款智能体编程平台存在磁盘过度写入的问题。其中一位用户声称，在仅仅使用几个月后，他的固态硬盘（SSD）额定寿命就已经损耗了 20%。谷歌 AI 开发者论坛上的一份报告指出，问题似乎出在 Antigravity 记录后台任务输出的机制效率低下上。据称，该应用并没有简单地将新生成的信息追加到现有的日志文件中，而是只要内容发生变化，就会重写整个文件。当这些文件体积变得相当庞大时，这个问题就会变得尤为严重。在上述用户的案例中，一个运行了 46 个多小时的后台任务生成了一个 1.71 GB 的日志文件，这意味着哪怕只增加几个字" data-title="谷歌 Antigravity AI 编程工具被曝成“硬盘杀手”：10 分钟狂写 1TB" data-date="12-14 11:05" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-14 11:05</span>
          <span class="news-item-title">谷歌 Antigravity AI 编程工具被曝成“硬盘杀手”：10 分钟狂写 1TB</span>
          <span class="news-value-point">💡 IT之家 12 月 14 日消息，近期层出不穷的“硬盘杀手”软件 Bug 已经够糟了，谷歌的 Antigravity AI 编程工具似乎也成了其…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/041/391.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 14 日消息，Valve 今天（12 月 14 日）宣布将于北京时间 12 月 18 日凌晨 2 点启动 Steam 2026 冬季特卖，活动将持续至 2027 年 1 月 5 日凌晨 2 点，为期 18 天。与此同时，第 10 届 Steam 大奖（Steam Awards）也将开启最终投票阶段。值得注意的是，包括万代南梦宫、世嘉、卡普空在内的多家发行商已经提前推出促销活动，玩家可以借助 SteamDB 等平台查询游戏历史价格，提前入手处于历史最低价的作品。IT之家注意到，2026 年 Steam Awards 大奖恰逢举办 10 周年，本届共设有 14 个奖项类别，其中新增的“名人堂奖”是十周年特别奖项，将历届年度游戏奖得主重新汇集，由玩家选出过去十年间最优秀的游戏作" data-title="Steam 2026 冬季特卖 12 月 18 日开启，第十届 Steam Awards 大奖最终投票阶段同步开启" data-date="12-14 11:04" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-14 11:04</span>
          <span class="news-item-title">Steam 2026 冬季特卖 12 月 18 日开启，第十届 Steam Awards 大奖最终投票阶段同步开启</span>
          <span class="news-value-point">💡 IT之家 12 月 14 日消息，Valve 今天（12 月 14 日）宣布将于北京时间 12 月 18 日凌晨 2 点启动 Steam 202…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/041/390.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 14 日消息，荣耀官方今日宣布，Magic9 Pro Max 手机全新配色“幸运红”将于 12 月 16 日在深圳登场。据IT之家此前报道，2026 荣耀全球创作者盛典暨腰果派对定档 12 月 16 日 ~17 日，落地深圳大鹏金沙湾。盛典现场还将启动荣耀与阿莱的战略合作全面升级，共同构建系统化的移动影像合作体系。据IT之家此前报道，荣耀 Magic9 Pro Max 手机于 9 月 28 日发布，搭载高通第六代骁龙 8 超级至尊版芯片，售价 6499 元起。该机配备 6.8 英寸新一代至臻黑钻屏，后置 2 亿阿莱云台级主摄、2 亿阿莱超夜神长焦，内置 8800mAh 新一代青海湖刀片电池，支持 100W 有线快充、80W 无线快充、50W 无线车充。此外，该机还配备行业" data-title="荣耀 Magic9 Pro Max 手机全新配色“幸运红”官宣 12 月 16 日登场" data-date="12-14 11:02" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-14 11:02</span>
          <span class="news-item-title">荣耀 Magic9 Pro Max 手机全新配色“幸运红”官宣 12 月 16 日登场</span>
          <span class="news-value-point">💡 IT之家 12 月 14 日消息，荣耀官方今日宣布，Magic9 Pro Max 手机全新配色“幸运红”将于 12 月 16 日在深圳登场</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/041/389.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 14 日消息，豆包手机助手团队今天（12 月 14 日）在社区发布公告，称因功能调整，将于今晚 22 点下线系统级智能体服务，涉及努比亚 M153 和努比亚 NaviX Ultra 两款机型，相应机型的豆包 App 及语音助手等功能仍能正常使用。据官方介绍，此次下线范围包括图形界面智能体等功能，也就是让 AI 识别手机界面、代替用户点击和滑动执行任务的能力。已购用户如需咨询，可拨打努比亚官方客服电话，通过字节商城购买的用户也可联系字节商城客服。▲ 努比亚 M153参考IT之家此前报道，努比亚 M153 是豆包手机助手技术预览版首款体验机型，于 2025 年 12 月登场，其主打“AI 操作手机”功能，相应功能可根据用户指令在多款应用间自动跳转，帮助用户完成类似查票订票、商" data-title="豆包手机系统级智能体服务官宣今晚下线，努比亚 M153 及 NaviX Ultra 两款机型受影响" data-date="12-14 10:47" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-14 10:47</span>
          <span class="news-item-title">豆包手机系统级智能体服务官宣今晚下线，努比亚 M153 及 NaviX Ultra 两款机型受影响</span>
          <span class="news-value-point">💡 IT之家 12 月 14 日消息，豆包手机助手团队今天（12 月 14 日）在社区发布公告，称因功能调整，将于今晚 22 点下线系统级智能体服务…</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/13/claude-users-biggest-request-is-ai-safety/" target="_blank" rel="noopener" data-cat="keji" data-summary="Anthropic 向 490,074 名 Claude 和 Claude Code 用户询问了人工智能如何影响他们的生活，以及他们对该公司的期望。" data-title="Claude users’ biggest request is AI safety" data-date="12-14 03:33" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-14 03:33</span>
          <span class="news-item-title">Claude用户最迫切的需求是人工智能安全性</span>
          <span class="news-item-title-en">Claude users’ biggest request is AI safety</span>
          <span class="news-value-point">💡 Anthropic 向 490,074 名 Claude 和 Claude Code 用户询问了人工智能如何影响他们的生活，以及他们对该公司的期…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/041/258.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 13 日消息，发行商 2K 近日将《生化奇兵：典藏版》Steam 捆绑包升级为《生化奇兵：传承合集》，已拥有原版的玩家可以免费升级。与此同时，该捆绑包已在 Steam 开启限时特惠，国区价格降至 24.12 元，创历史新低，活动将持续至北京时间 12 月 18 日凌晨 2 点。（商店页：https://store.steampowered.com/bundle/1417/%E7%94%9F%E5%8C%96%E5%A5%87%E5%85%B5%E4%BC%A0%E6%89%BF%E5%90%88%E9%9B%86/）据 SteamDB 数据，《生化奇兵：典藏版》此前在 Steam 国区的历史最低价为 30 元。IT之家了解到，《生化奇兵：传承合集》包含《生化奇兵：传承版》" data-title="《生化奇兵：典藏版》游戏 Steam 新史低，Steam 国区 24.12 元" data-date="12-13 23:25" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-13 23:25</span>
          <span class="news-item-title">《生化奇兵：典藏版》游戏 Steam 新史低，Steam 国区 24.12 元</span>
          <span class="news-value-point">💡 IT之家 12 月 13 日消息，发行商 2K 近日将《生化奇兵：典藏版》Steam 捆绑包升级为《生化奇兵：传承合集》，已拥有原版的玩家可以免…</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/13/researchers-found-that-video-games-like-tetris-can-hinder-ai-cyberattacks/" target="_blank" rel="noopener" data-cat="keji" data-summary="研究人员发现了一种不寻常的工具，该工具可以帮助应对由人工智能驱动的网络攻击日益加剧的威胁。" data-title="Researchers found that video games like Tetris can hinder AI cyberattacks" data-date="12-13 23:00" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-13 23:00</span>
          <span class="news-item-title">研究人员发现，像俄罗斯方块这样的视频游戏可以阻碍人工智能网络攻击</span>
          <span class="news-item-title-en">Researchers found that video games like Tetris can hinder AI cyberattacks</span>
          <span class="news-value-point">💡 研究人员发现了一种不寻常的工具，该工具可以帮助应对由人工智能驱动的网络攻击日益加剧的威胁</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/516918.html" target="_blank" rel="noopener" data-cat="keji" data-summary="如何组织智能成为关键命题" data-title="2026年度AI十大趋势发布｜量子位智库" data-date="12-13 22:40" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-13 22:40</span>
          <span class="news-item-title">2026年度AI十大趋势发布｜量子位智库</span>
          <span class="news-value-point">💡 如何组织智能成为关键命题</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/516805.html" target="_blank" rel="noopener" data-cat="keji" data-summary="量子计算将以“双指数规律”增长" data-title="经典算力撞上“物理墙”，算力的下一场破局必须回到物理底层丨相干科技金贻荣@MEET2027" data-date="12-13 22:35" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-13 22:35</span>
          <span class="news-item-title">经典算力撞上“物理墙”，算力的下一场破局必须回到物理底层丨相干科技金贻荣@MEET2027</span>
          <span class="news-value-point">💡 量子计算将以“双指数规律”增长</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/video-games/pc-gaming/ukrainian-dev-builds-1-1-kyiv-air-defense-game-in-under-25-days-using-claude-code-dev-says-game-offers-an-illusion-of-control-to-cope-with-real-life-attacks-200-000-lines-of-code-would-have-taken-eight-years-to-write-manually" target="_blank" rel="noopener" data-cat="keji" data-summary="城市防御游戏《基辅2027》计划于2027年底上线。" data-title="Ukrainian dev builds 1:1 Kyiv air defense game in under 25 days using Claude Code" data-date="12-13 22:25" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-13 22:25</span>
          <span class="news-item-title">乌克兰开发者使用 Claude Code 在不到 25 天的时间内开发出 1:1 基辅防空游戏</span>
          <span class="news-item-title-en">Ukrainian dev builds 1:1 Kyiv air defense game in under 25 days using Claude Code</span>
          <span class="news-value-point">💡 城市防御游戏《基辅2027》计划于2027年底上线</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/semiconductors/co-founder-of-chinas-leading-chipmaker-says-country-is-now-five-or-six-years-behind-tsmc-collapsing-from-one-year-at-its-best-smic-blames-us-restrictions-on-chipmaking-equipment" target="_blank" rel="noopener" data-cat="keji" data-summary="中芯国际联合创始人谢志峰表示，中国在芯片制造方面落后于台积电五到六年，而最好的时候也只落后一年。" data-title="Co-founder of China&#39;s leading chipmaker says the country is now five or six years behind TSMC" data-date="12-13 21:30" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-13 21:30</span>
          <span class="news-item-title">中国领先芯片制造商的联合创始人表示，中国目前落后于台积电五到六年</span>
          <span class="news-item-title-en">Co-founder of China's leading chipmaker says the country is now five or six years behind TSMC</span>
          <span class="news-value-point">💡 中芯国际联合创始人谢志峰表示，中国在芯片制造方面落后于台积电五到六年，而最好的时候也只落后一年</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/dram/huawei-to-detail-new-64-channel-4-096-bit-custom-hbm-at-trade-show-5-layer-hybrid-bonded-design-doubles-hbm4-width-to-bypass-chinas-process-limits" target="_blank" rel="noopener" data-cat="keji" data-summary="华为计划在ISSCC 2027上详细介绍其具有4,096接口的定制高带宽内存。" data-title="Huawei to detail new 64-channel, 4,096-bit custom HBM at trade show" data-date="12-13 21:05" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-13 21:05</span>
          <span class="news-item-title">华为将在展会上详细介绍全新的64通道、4096位定制HBM</span>
          <span class="news-item-title-en">Huawei to detail new 64-channel, 4,096-bit custom HBM at trade show</span>
          <span class="news-value-point">💡 华为计划在ISSCC 2027上详细介绍其具有4,096接口的定制高带宽内存</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13623511/manchester-united-mauricio-pochettino-says-squad-good-enough-to-avoid-premier-league-relegation-despite-crystal-palace-defeat" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼联主教练毛里西奥·波切蒂诺（Mauricio Pochettino）被迫坚持认为，尽管在对阵水晶宫的比赛中以 1:2 落败，跌至英超联赛的垫底位置，但他的球队“足够出色”，能够保级。" data-title="Poch: Man Utd &#39;good enough&#39; to stay up despite dropping joint" data-date="12-14 06:36" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-14 06:36</span>
          <span class="news-item-title">波切蒂诺：尽管跌出前四，但曼联“足够出色”以保住排名</span>
          <span class="news-item-title-en">Poch: Man Utd 'good enough' to stay up despite dropping joint</span>
          <span class="news-value-point">💡 曼联主教练毛里西奥·波切蒂诺（Mauricio Pochettino）被迫坚持认为，尽管在对阵水晶宫的比赛中以 1:2 落败，跌至英超联赛的垫底…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13623511/manchester-united-mauricio-pochettino-says-squad-good-enough-to-avoid-premier-league-relegation-despite-crystal-palace-defeat" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼联主教练毛里西奥·波切蒂诺（Mauricio Pochettino）被迫坚持认为，尽管在对阵水晶宫的比赛中以 1:2 落败，跌至英超联赛的垫底位置，但他的球队“足够出色”，能够保级。" data-title="Poch: Man Utd &#39;good enough&#39; to stay up despite dropping joint" data-date="12-14 06:36" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-14 06:36</span>
          <span class="news-item-title">波切蒂诺：尽管跌出前四，但曼联“足够出色”以保住排名</span>
          <span class="news-item-title-en">Poch: Man Utd 'good enough' to stay up despite dropping joint</span>
          <span class="news-value-point">💡 曼联主教练毛里西奥·波切蒂诺（Mauricio Pochettino）被迫坚持认为，尽管在对阵水晶宫的比赛中以 1:2 落败，跌至英超联赛的垫底…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13593363/man-city-charges-latest-live-updates-appeal-news-and-reaction-after-guilty-verdict-from-independent-commission" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="&#39;Nobody puts ideas in my head&#39; - Burnham met City ahead of Premier League open letter" data-title="&#39;Nobody puts ideas in my head&#39; - Burnham met City ahead of Premier League open letter" data-date="12-14 06:03" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-14 06:03</span>
          <span class="news-item-title">“没人能左右我的想法”——伯纳姆在英超公开信发布前与曼城会面</span>
          <span class="news-item-title-en">'Nobody puts ideas in my head' - Burnham met City ahead of Premier League open letter</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/videos/cr5y199ld370o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在让-菲利普·马泰塔梅开二度为垫底球队水晶宫赢得宝贵胜利后，曼联仍处于英超联赛的降级区。" data-title="Man Utd stay in relegation zone after defeat by bottom side Palace" data-date="12-14 05:37" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-14 05:37</span>
          <span class="news-item-title">曼联在输给垫底球队水晶宫后仍处于降级区</span>
          <span class="news-item-title-en">Man Utd stay in relegation zone after defeat by bottom side Palace</span>
          <span class="news-value-point">💡 在让-菲利普·马泰塔梅开二度为垫底球队水晶宫赢得宝贵胜利后，曼联仍处于英超联赛的降级区</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/videos/c8e39dd2w1x4o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="马丁·厄德高梅开二度，阿森纳在酋长球场以一场酣畅淋漓的胜利击败伯恩茅斯，重回英超卫冕正轨。" data-title="Arsenal thrash Bournemouth to extend lead at top of table" data-date="12-14 05:29" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-14 05:29</span>
          <span class="news-item-title">阿森纳大胜伯恩茅斯，扩大榜首领先优势</span>
          <span class="news-item-title-en">Arsenal thrash Bournemouth to extend lead at top of table</span>
          <span class="news-value-point">💡 马丁·厄德高梅开二度，阿森纳在酋长球场以一场酣畅淋漓的胜利击败伯恩茅斯，重回英超卫冕正轨</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/videos/cq808mmg0k5no?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在两家俱乐部25年来首次的英超联赛中，尼古拉斯·杰克逊上演帽子戏法，阿斯顿维拉大胜考文垂城。" data-title="Jackson hits hat-trick as Aston Villa demolish Coventry" data-date="12-14 05:28" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-14 05:28</span>
          <span class="news-item-title">杰克逊上演帽子戏法，阿斯顿维拉大胜考文垂</span>
          <span class="news-item-title-en">Jackson hits hat-trick as Aston Villa demolish Coventry</span>
          <span class="news-value-point">💡 在两家俱乐部25年来首次的英超联赛中，尼古拉斯·杰克逊上演帽子戏法，阿斯顿维拉大胜考文垂城</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/videos/cmr4g11qy16go?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="帕斯卡尔·格罗斯和查拉兰波斯·科斯图拉斯均有进球，布莱顿在英超联赛中以一场实至名归的胜利击败表现平平的埃弗顿，结束了四场不胜的颓势。" data-title="Brighton end winless run with victory against Everton" data-date="12-14 05:28" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-14 05:28</span>
          <span class="news-item-title">布莱顿在对阵埃弗顿的比赛中获胜，结束了不胜的势头</span>
          <span class="news-item-title-en">Brighton end winless run with victory against Everton</span>
          <span class="news-value-point">💡 帕斯卡尔·格罗斯和查拉兰波斯·科斯图拉斯均有进球，布莱顿在英超联赛中以一场实至名归的胜利击败表现平平的埃弗顿，结束了四场不胜的颓势</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/videos/ck053dd930rpo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="中后卫卢克·奥尼恩破门得分，在与同样处于保级苦战的诺丁汉森林队精彩的四球对攻中，帮助桑德兰队扳平比分。" data-title="O&#39;Nien gets first Premier League goal as Sunderland draw with Forest" data-date="12-14 05:27" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-14 05:27</span>
          <span class="news-item-title">桑德兰与诺丁汉森林战平，奥尼恩攻入英超首球</span>
          <span class="news-item-title-en">O'Nien gets first Premier League goal as Sunderland draw with Forest</span>
          <span class="news-value-point">💡 中后卫卢克·奥尼恩破门得分，在与同样处于保级苦战的诺丁汉森林队精彩的四球对攻中，帮助桑德兰队扳平比分</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13623414/arsenal-lift-the-mood-at-the-emirates-as-aston-villa-finally-flex-their-muscles-premier-league-hits-and-misses" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="天空体育的足球撰稿人分析了周日的所有英超赛事。阿森纳在酋酋球场击败伯恩茅斯，提振了士气，而曼联则陷入了更深的降级绝望深渊。" data-title="Arsenal lift the mood at the Emirates as Villa finally flex their muscles" data-date="12-14 05:14" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-14 05:14</span>
          <span class="news-item-title">阿森纳在酋长球场振奋士气，阿斯顿维拉终于展现实力</span>
          <span class="news-item-title-en">Arsenal lift the mood at the Emirates as Villa finally flex their muscles</span>
          <span class="news-value-point">💡 天空体育的足球撰稿人分析了周日的所有英超赛事</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13623414/arsenal-lift-the-mood-at-the-emirates-as-aston-villa-finally-flex-their-muscles-premier-league-hits-and-misses" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="天空体育的足球撰稿人分析了周日的所有英超赛事。阿森纳在酋酋球场击败伯恩茅斯，提振了士气，而曼联则陷入了更深的降级绝望深渊。" data-title="Arsenal lift the mood at the Emirates as Villa finally flex their muscles" data-date="12-14 05:14" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-14 05:14</span>
          <span class="news-item-title">阿森纳在酋长球场振奋士气，阿斯顿维拉终于展现实力</span>
          <span class="news-item-title-en">Arsenal lift the mood at the Emirates as Villa finally flex their muscles</span>
          <span class="news-value-point">💡 天空体育的足球撰稿人分析了周日的所有英超赛事</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/crystal-palace-vs-manchester-united/report/559587" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼联再创新低，被垫底球队水晶宫以 2-1 击败，双方积分相同，同列英超积分榜垫底。" data-title="Man Utd sink deeper into trouble after defeat at bottom club Palace" data-date="12-14 05:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-14 05:00</span>
          <span class="news-item-title">曼联在对阵垫底球队水晶宫的比赛中失利，陷入更深的困境</span>
          <span class="news-item-title-en">Man Utd sink deeper into trouble after defeat at bottom club Palace</span>
          <span class="news-value-point">💡 曼联再创新低，被垫底球队水晶宫以 2-1 击败，双方积分相同，同列英超积分榜垫底</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13575723/european-football-news-and-transfers-barcelona-real-madrid-psg-bayern-munich-latest-and-more" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Euro latest: Bayern beaten again as Real Madrid hit five" data-title="Euro latest: Bayern beaten again as Real Madrid hit five" data-date="12-14 03:25" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-14 03:25</span>
          <span class="news-item-title">欧冠最新消息：拜仁再次落败，皇家马德里攻入五球</span>
          <span class="news-item-title-en">Euro latest: Bayern beaten again as Real Madrid hit five</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13623466/man-city-charges-appeal-to-start-on-monday-over-guilty-verdict-relating-to-breaches-of-premier-league-financial-rules" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼城俱乐部的上诉将于周一在伦敦市中心开始。" data-title="Man City appeal to start on Monday" data-date="12-14 03:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-14 03:00</span>
          <span class="news-item-title">曼城上诉将于周一开始</span>
          <span class="news-item-title-en">Man City appeal to start on Monday</span>
          <span class="news-value-point">💡 曼城俱乐部的上诉将于周一在伦敦市中心开始</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/coventry-city-vs-aston-villa/report/559586" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="上演帽子戏法的英雄尼古拉斯·杰克逊带领阿斯顿维拉在客场以 6-0 大胜考文垂城，将他们在英超联赛的不败纪录延长至 11 场。" data-title="Jackson scores hat-trick as Villa hit Coventry for six" data-date="12-14 02:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-14 02:30</span>
          <span class="news-item-title">杰克逊上演帽子戏法，阿斯顿维拉6-1大胜考文垂</span>
          <span class="news-item-title-en">Jackson scores hat-trick as Villa hit Coventry for six</span>
          <span class="news-value-point">💡 上演帽子戏法的英雄尼古拉斯·杰克逊带领阿斯顿维拉在客场以 6-0 大胜考文垂城，将他们在英超联赛的不败纪录延长至 11 场</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/arsenal-vs-bournemouth/report/559584" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="阿森纳在以 4-1 战胜伯恩茅斯的比赛中，凭借马丁·厄德高梅开二度，在英超积分榜上领先六分。" data-title="Arsenal thrash Bournemouth to go six points clear" data-date="12-14 00:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-14 00:00</span>
          <span class="news-item-title">阿森纳大胜伯恩茅斯，领先优势扩大至6分</span>
          <span class="news-item-title-en">Arsenal thrash Bournemouth to go six points clear</span>
          <span class="news-value-point">💡 阿森纳在以 4-1 战胜伯恩茅斯的比赛中，凭借马丁·厄德高梅开二度，在英超积分榜上领先六分</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-14/10748211.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="别让流量幻象遮蔽未成年人求学本心" data-title="“读书不如当主播”？别让流量幻象遮蔽未成年人求学本心" data-date="12-14 11:47" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-14 11:47</span>
          <span class="news-item-title">“读书不如当主播”？别让流量幻象遮蔽未成年人求学本心</span>
          <span class="news-value-point">💡 别让流量幻象遮蔽未成年人求学本心</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-14/10748209.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="12月14日5时13分，甘肃省白银市会宁县发生5.8级地震，震源深度10公里。据会宁县公安局消息，通往震区的道路通行条件有限，当前正值严冬，道路积雪结冰、团雾多发，极易造成道路堵塞，阻断救援力量、装备投送及伤病员转运。为保障抗震救灾生命通道安全畅通，保护人民群众生命财产安全，依据《中华人民共和国道路交通安全法》第三十九条、第四十条和《中华人民共和国突发事件应对法》相关规定，决定对通往震中区域道路实施交通管制。现通告如下：" data-title="甘肃会宁对通往震中区域道路实施交通管制" data-date="12-14 11:40" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-14 11:40</span>
          <span class="news-item-title">甘肃会宁对通往震中区域道路实施交通管制</span>
          <span class="news-value-point">💡 12月14日5时13分，甘肃省白银市会宁县发生5.8级地震，震源深度10公里</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-14/10748208.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="12月14日5时13分，甘肃省白银市会宁县发生5.8级地震，震源深度10公里。据会宁县公安局消息，通往震区的道路通行条件有限，当前正值严冬，道路积雪结冰、团雾多发，极易造成道路堵塞，阻断救援力量、装备投送及伤病员转运。为保障抗震救灾生命通道安全畅通，保护人民群众生命财产安全，依据《中华人民共和国道路交通安全法》第三十九条、第四十条和《中华人民共和国突发事件应对法》相关规定，决定对通往震中区域道路实施交通管制。现通告如下：" data-title="甘肃会宁对通往震中区域道路实施交通管制" data-date="12-14 11:39" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-14 11:39</span>
          <span class="news-item-title">甘肃会宁对通往震中区域道路实施交通管制</span>
          <span class="news-value-point">💡 12月14日5时13分，甘肃省白银市会宁县发生5.8级地震，震源深度10公里</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-14/10748205.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="记者从交通运输部路网中心了解到，截至今早7时，因降雪及路面结冰，山西、陕西、甘肃、河南、青海、河北、安徽、西藏、新疆、贵州、山东、四川等12省(区)国省干线共有203个路段采取主动封闭管控措施。" data-title="12省区国省干线的203个路段因降雪采取封闭管控措施" data-date="12-14 11:34" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-14 11:34</span>
          <span class="news-item-title">12省区国省干线的203个路段因降雪采取封闭管控措施</span>
          <span class="news-value-point">💡 记者从交通运输部路网中心了解到，截至今早7时，因降雪及路面结冰，山西、陕西、甘肃、河南、青海、河北、安徽、西藏、新疆、贵州、山东、四川等12省(…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-14/10748202.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="12月14日5时13分，甘肃白银市会宁县发生5.8级地震，震中距宁夏西吉县约37公里。宁夏西吉、隆德等县震感明显。" data-title="甘肃、宁夏各预拨2000万元应对抗震应急救灾" data-date="12-14 11:30" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-14 11:30</span>
          <span class="news-item-title">甘肃、宁夏各预拨2000万元应对抗震应急救灾</span>
          <span class="news-value-point">💡 12月14日5时13分，甘肃白银市会宁县发生5.8级地震，震中距宁夏西吉县约37公里</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/041/396.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 14 日消息，美团官方账号 @小团有话说 今日上午发布辟谣，指出网上流传的“骑手生日当天账号被暂停接单”图片为 P 图生成的虚假页面。美团正在追溯谣言源头，将追究法律责任。相关阅读：《美团：“扣总收入 0.25%”在美团并不存在，也不存在因配送超时扣减骑手收入的情况》《网传“美团上线酷跑”？美团官方发文辟谣，造谣者已被公安机关行政处罚》" data-title="美团辟谣：“骑手生日当天账号被暂停接单”为 P 图的虚假页面" data-date="12-14 11:21" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-14 11:21</span>
          <span class="news-item-title">美团辟谣：“骑手生日当天账号被暂停接单”为 P 图的虚假页面</span>
          <span class="news-value-point">💡 IT之家 12 月 14 日消息，美团官方账号 @小团有话说 今日上午发布辟谣，指出网上流传的“骑手生日当天账号被暂停接单”图片为 P 图生成的…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-14/10748189.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网惠州12月14日电 (记者 郭军)惠州市第十二届“听到的美好”公益慈善活动启动仪式暨主题文艺展演近日在惠州市文化艺术中心歌剧院举行。活动立足惠州“惠民之州”城市底色，紧扣惠州建设国家儿童友好城市、残疾人友好型城市建设目标，开启新一轮听障群体帮扶公益接力。" data-title="惠州市第十二届“听到的美好”公益慈善活动启动" data-date="12-14 11:19" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-14 11:19</span>
          <span class="news-item-title">惠州市第十二届“听到的美好”公益慈善活动启动</span>
          <span class="news-value-point">💡 中新网惠州12月14日电 (记者 郭军)惠州市第十二届“听到的美好”公益慈善活动启动仪式暨主题文艺展演近日在惠州市文化艺术中心歌剧院举行</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-14/10748186.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网银川12月14日电 (记者 杨迪)12日11时至14日8时，宁夏银川市区、灵武市、吴忠市大部、中卫市、固原市出现降雪，最大积雪深度出现在原州区和泾源县，均为8厘米；最大累计降雪量出现在泾源气象站，为8.4毫米。" data-title="宁夏多地出现降雪 最大积雪深度8厘米" data-date="12-14 11:18" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-14 11:18</span>
          <span class="news-item-title">宁夏多地出现降雪 最大积雪深度8厘米</span>
          <span class="news-value-point">💡 中新网银川12月14日电 (记者 杨迪)12日11时至14日8时，宁夏银川市区、灵武市、吴忠市大部、中卫市、固原市出现降雪，最大积雪深度出现在原…</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cmx2rzpqvzq3o/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中国西北部甘肃省发生5.8级地震，另有数十人受伤。" data-title="中国官方媒体：甘肃发生地震 39人死亡" data-date="12-14 10:49" data-source="BBC">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-14 10:49</span>
          <span class="news-item-title">中国官方媒体：甘肃发生地震 39人死亡</span>
          <span class="news-value-point">💡 中国西北部甘肃省发生5.8级地震，另有数十人受伤</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cjvg2770xrxro/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zonghe" data-summary="马航的客机于2014年失踪，12月6日重启搜寻行动。即便今天能够找到残骸，它能告诉我们当时究竟发生了什么事吗？" data-title="失踪马航MH370搜寻重启，但找到它就能解开谜团吗？" data-date="12-14 10:46" data-source="BBC">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-14 10:46</span>
          <span class="news-item-title">失踪马航MH370搜寻重启，但找到它就能解开谜团吗？</span>
          <span class="news-value-point">💡 马航的客机于2014年失踪，12月6日重启搜寻行动</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-14/10748149.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新社北京12月14日电 (记者 郭超凯)记者14日从中国应急管理部获悉，甘肃白银市会宁县发生5.8级地震后，国务院抗震救灾指挥部、应急管理部启动国家地震灾害三级应急响应，派出工作组赶赴震区指导抗震救灾工作。" data-title="甘肃会宁发生5.8级地震 两部门启动国家地震灾害三级应急响应" data-date="12-14 10:43" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-14 10:43</span>
          <span class="news-item-title">甘肃会宁发生5.8级地震 两部门启动国家地震灾害三级应急响应</span>
          <span class="news-value-point">💡 中新社北京12月14日电 (记者 郭超凯)记者14日从中国应急管理部获悉，甘肃白银市会宁县发生5.8级地震后，国务院抗震救灾指挥部、应急管理部启…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-14/10748122.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="通讯丨从百克到百公斤——法国民众与大熊猫双胞胎的五年情缘" data-title="从百克到百公斤" data-date="12-14 10:36" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-14 10:36</span>
          <span class="news-item-title">从百克到百公斤</span>
          <span class="news-value-point">💡 通讯丨从百克到百公斤——法国民众与大熊猫双胞胎的五年情缘</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-14/10748055.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中国地震台网正式测定：12月14日05时13分，在甘肃白银市会宁县(北纬35.79度，东经105.38度)发生5.8级地震，震源深度10公里。" data-title="甘肃白银市会宁县发生5.8级地震 宁夏固原集结消防救援力量" data-date="12-14 06:48" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-14 06:48</span>
          <span class="news-item-title">甘肃白银市会宁县发生5.8级地震 宁夏固原集结消防救援力量</span>
          <span class="news-value-point">💡 中国地震台网正式测定：12月14日05时13分，在甘肃白银市会宁县(北纬35.79度，东经105.38度)发生5.8级地震，震源深度10公里</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-14/10748052.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="日前，国家广播电视总局《有线广播电视运营服务管理规定》《交互式网络电视运营服务管理暂行规定》正式施行。" data-title="新规实施后开机广告并未消失，“一键看电视”还有哪些门槛？" data-date="12-14 06:41" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-14 06:41</span>
          <span class="news-item-title">新规实施后开机广告并未消失，“一键看电视”还有哪些门槛？</span>
          <span class="news-value-point">💡 日前，国家广播电视总局《有线广播电视运营服务管理规定》《交互式网络电视运营服务管理暂行规定》正式施行</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/darts/news/12040/13623473/world-darts-championship-gian-van-veen-and-gary-anderson-breeze-through-with-statement-wins-at-alexandra-palace" target="_blank" rel="noopener" data-cat="zonghe" data-summary="吉安·范·文一路过关斩将，晋级世界飞镖锦标赛第二轮，加里·安德森也在亚历山德拉宫取得了令人瞩目的胜利。" data-title="Van Veen and Anderson breeze through with dominant wins at Ally Pally" data-date="12-14 06:34" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-14 06:34</span>
          <span class="news-item-title">范·维恩和安德森在艾莉·帕莉轻松取得压倒性胜利</span>
          <span class="news-item-title-en">Van Veen and Anderson breeze through with dominant wins at Ally Pally</span>
          <span class="news-value-point">💡 吉安·范·文一路过关斩将，晋级世界飞镖锦标赛第二轮，加里·安德森也在亚历山德拉宫取得了令人瞩目的胜利</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-14 11:53（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
