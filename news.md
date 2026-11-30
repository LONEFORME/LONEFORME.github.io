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
      <span>2026-12-01 04:26 抓取更新</span>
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
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×14 · 天空体育×12</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.chinanews.com.cn/gj/2026/11-30/10740350.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社马尼拉11月30日电 菲律宾前总统杜特尔特11月30日在荷兰海牙国际刑事法院出庭，对检方提出的3项所谓“反人类罪”指控表示“不认罪”。这标志着杜特尔特案正式进入审判阶段。审判预计将持续数月，可能延续至2027年。" data-title="杜特尔特在国际刑事法院出庭 对全部指控表示不认罪" data-date="11-30 23:21" data-source="中国新闻网">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
        <span class="hero-featured-date">🕒 11-30 23:21</span>
      </div>
      <h2 class="hero-featured-title">杜特尔特在国际刑事法院出庭 对全部指控表示不认罪</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://techcrunch.com/2026/11/30/openais-latest-model-cracked-a-historical-mystery-thats-a-warning-for-the-future/" target="_blank" rel="noopener" data-cat="keji" data-summary="OpenAI的最新模型找到了1808年一本匿名素描本背后鲜为人知的法国贵族。" data-title="OpenAI’s latest model cracked a  historical mystery. That’s a warning for the future." data-date="12-01 04:09" data-source="TechCrunch">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
      </div>
      <p class="hero-sub-title">OpenAI的最新模型破解了一个历史谜团。这对未来来说是一个警示。</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/football/news/12040/13618539/man-city-complain-to-pro-ref-about-five-separate-incidents-in-controversial-arsenal-draw" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="据天空体育新闻获悉，曼城在周一写给Pro Ref的一封正式信函中，就他们在与阿森纳2-2战平的比赛中发生的五起独立事件提出了投诉。" data-title="Man City complain about five incidents in draw at Arsenal" data-date="12-01 02:51" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">曼城对与阿森纳战平时的五起事件提出申诉</p>
    </a>
    <a class="hero-sub-card" href="https://www.nytimes.com/2026/11/30/weather/la-rain-storm-forecast.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="气象预报员已针对周二发布了最严峻的降雨预警之一。" data-title="Southern California Storm Threatens Flooding, Prompting L.A. Evacuation Warnings" data-date="12-01 04:04" data-source="纽约时报">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
      </div>
      <p class="hero-sub-title">南加州风暴引发洪灾威胁，洛杉矶发布疏散警告</p>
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
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/c6074md4x093o/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="shizheng" data-summary="尽管中方及香港官员强调，即将通过的银色通缉令能有效针对网络诈骗等跨国犯罪，但该机制仍引来被滥用的风险和担忧。" data-title="国际刑警组织“银色通缉令”：新机制会否被中国、俄罗斯滥用？" data-date="11-30 22:55" data-source="BBC">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">11-30 22:55</span>
          <span class="news-item-title">国际刑警组织“银色通缉令”：新机制会否被中国、俄罗斯滥用？</span>
          <span class="news-value-point">💡 尽管中方及香港官员强调，即将通过的银色通缉令能有效针对网络诈骗等跨国犯罪，但该机制仍引来被滥用的风险和担忧</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/11-30/10740337.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网成都11月30日电 (单鹏)四川省人大常委会30日在成都举行新闻发布会，发布新制定的《四川省蜀道保护条例》。这是四川首次以省级地方性法规形式对蜀道进行系统性保护，形成线性文化遗产法治保护新范式。该条例将于2027年3月1日起施行。" data-title="四川首部蜀道保护省级法规出台 开创线性文化遗产法治保护新范式" data-date="11-30 22:49" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-30 22:49</span>
          <span class="news-item-title">四川首部蜀道保护省级法规出台 开创线性文化遗产法治保护新范式</span>
          <span class="news-value-point">💡 中新网成都11月30日电 (单鹏)四川省人大常委会30日在成都举行新闻发布会，发布新制定的《四川省蜀道保护条例》</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/11-30/10740333.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网成都11月30日电(单鹏)四川省人大常委会30日在成都举行新闻发布会，发布新制定的《四川省三星堆—金沙遗址保护条例》。此前，该条例于四川省第十四届人大常委会第三十次会议审议通过，并将于12月1日起施行。" data-title="四川立法保护三星堆" data-date="11-30 22:41" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-30 22:41</span>
          <span class="news-item-title">四川立法保护三星堆</span>
          <span class="news-value-point">💡 中新网成都11月30日电(单鹏)四川省人大常委会30日在成都举行新闻发布会，发布新制定的《四川省三星堆—金沙遗址保护条例》</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/11-30/10740329.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网马尼拉11月30日电 第60届菲律宾国际义卖会29日在马尼拉大都会塔吉格市举行，来自42个国家和地区的驻菲使节参加活动。菲律宾外长、国际义卖基金会(IBF)主席拉扎罗等出席。中国驻菲律宾大使井泉及夫人、使馆女外交官代表参加活动。" data-title="第60届菲律宾国际义卖会在马尼拉举行" data-date="11-30 22:32" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-30 22:32</span>
          <span class="news-item-title">第60届菲律宾国际义卖会在马尼拉举行</span>
          <span class="news-value-point">💡 中新网马尼拉11月30日电 第60届菲律宾国际义卖会29日在马尼拉大都会塔吉格市举行，来自42个国家和地区的驻菲使节参加活动</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/11-30/10740319.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京11月30日电 (记者 孙自法)记者11月30日从中国科学院高能物理研究所(高能所)获悉，欧洲核子研究中心(CERN)代表团一行近日到访中国科学院高能所，并在该所举行CERN和中国与CERN合作机构联盟(CCICC)合作备忘录续签仪式暨CERN—CCICC学术交流会。" data-title="欧洲核子研究中心与中国合作机构签约 双方机制性对话重启" data-date="11-30 22:22" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-30 22:22</span>
          <span class="news-item-title">欧洲核子研究中心与中国合作机构签约 双方机制性对话重启</span>
          <span class="news-value-point">💡 中新社北京11月30日电 (记者 孙自法)记者11月30日从中国科学院高能物理研究所(高能所)获悉，欧洲核子研究中心(CERN)代表团一行近日到…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/11-30/10740313.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京11月30日电 中共中央台办、国务院台办主任宋涛11月30日在北京会见来访的中国国民党副主席张荣恭一行。" data-title="宋涛会见中国国民党副主席张荣恭一行" data-date="11-30 22:07" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-30 22:07</span>
          <span class="news-item-title">宋涛会见中国国民党副主席张荣恭一行</span>
          <span class="news-value-point">💡 中新社北京11月30日电 中共中央台办、国务院台办主任宋涛11月30日在北京会见来访的中国国民党副主席张荣恭一行</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/11-30/10740305.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网11月30日电 据韩联社报道，当地时间30日，韩国科学技术信息通信部邮政事业本部表示，邮局网站遭受黑客攻击，导致73万余名用户的个人信息被泄露。" data-title="韩媒：韩国邮局网站遭黑客攻击 超73万用户信息被泄露" data-date="11-30 21:37" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-30 21:37</span>
          <span class="news-item-title">韩媒：韩国邮局网站遭黑客攻击 超73万用户信息被泄露</span>
          <span class="news-value-point">💡 中新网11月30日电 据韩联社报道，当地时间30日，韩国科学技术信息通信部邮政事业本部表示，邮局网站遭受黑客攻击，导致73万余名用户的个人信息被…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/11-30/10740285.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网重庆11月30日电 (记者 钟旖)30日，中国—匈牙利食品科学“一带一路”联合实验室(筹)第一届学术委员会第二次会议暨标志性成果发布会在重庆举行。" data-title="中匈联合开展食品科学研究 三项成果在渝发布" data-date="11-30 21:18" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-30 21:18</span>
          <span class="news-item-title">中匈联合开展食品科学研究 三项成果在渝发布</span>
          <span class="news-value-point">💡 中新网重庆11月30日电 (记者 钟旖)30日，中国—匈牙利食品科学“一带一路”联合实验室(筹)第一届学术委员会第二次会议暨标志性成果发布会在重…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/11-30/10740275.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京11月30日电 (记者 孙自法)记者11月30日从中国科学院高能物理研究所(高能所)获悉，欧洲核子研究中心(CERN)代表团一行近日到访中国科学院高能所，并在该所举行CERN和中国与CERN合作机构联盟(CCICC)合作备忘录续签仪式暨CERN—CCICC学术交流会。" data-title="欧洲核子研究中心与中国合作机构签约 双方机制性对话重新启动" data-date="11-30 21:12" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-30 21:12</span>
          <span class="news-item-title">欧洲核子研究中心与中国合作机构签约 双方机制性对话重新启动</span>
          <span class="news-value-point">💡 中新网北京11月30日电 (记者 孙自法)记者11月30日从中国科学院高能物理研究所(高能所)获悉，欧洲核子研究中心(CERN)代表团一行近日到…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/11-30/10740274.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社东京11月30日电 (记者 朱晨曦)日本帝国数据库公司11月30日发布的最新调查结果显示，日本2026年涨价的食品超2万种，涨价食品数量连续两年超过2万种。" data-title="调查显示日本2026年超2万种食品涨价" data-date="11-30 21:06" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-30 21:06</span>
          <span class="news-item-title">调查显示日本2026年超2万种食品涨价</span>
          <span class="news-value-point">💡 中新社东京11月30日电 (记者 朱晨曦)日本帝国数据库公司11月30日发布的最新调查结果显示，日本2026年涨价的食品超2万种，涨价食品数量连…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/11-30/10740207.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网11月30日电 据法新社最新报道，西班牙首相桑切斯在大选失利后辞去工人社会党总书记职务。" data-title="外媒：西班牙首相桑切斯辞去工人社会党总书记职务" data-date="11-30 18:56" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-30 18:56</span>
          <span class="news-item-title">外媒：西班牙首相桑切斯辞去工人社会党总书记职务</span>
          <span class="news-value-point">💡 中新网11月30日电 据法新社最新报道，西班牙首相桑切斯在大选失利后辞去工人社会党总书记职务</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/11-30/10740192.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网柏林11月30日电 柏林中国文化中心2026年结业典礼当地时间29日举行。中心教师、学员及家属欢聚一堂，通过文艺汇报演出、交流分享和互动活动，展示年度教学成果，共叙师生情谊。" data-title="柏林中国文化中心举办2026年结业典礼" data-date="11-30 18:41" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-30 18:41</span>
          <span class="news-item-title">柏林中国文化中心举办2026年结业典礼</span>
          <span class="news-value-point">💡 中新网柏林11月30日电 柏林中国文化中心2026年结业典礼当地时间29日举行</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/11-30/10740182.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网11月30日电 据韩联社报道，当地时间11月30日，韩国前国务总理韩德洙涉嫌渎职案一审宣判，韩德洙被判有期徒刑3年。" data-title="韩媒：韩国前总理韩德洙因渎职罪一审被判3年" data-date="11-30 18:15" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-30 18:15</span>
          <span class="news-item-title">韩媒：韩国前总理韩德洙因渎职罪一审被判3年</span>
          <span class="news-value-point">💡 中新网11月30日电 据韩联社报道，当地时间11月30日，韩国前国务总理韩德洙涉嫌渎职案一审宣判，韩德洙被判有期徒刑3年</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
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
        <a class="news-item" href="https://techcrunch.com/2026/11/30/nvidia-tightens-chip-controls-with-new-hires-and-tracking-requirements/" target="_blank" rel="noopener" data-cat="keji" data-summary="该公司表示：“我们期待与国会和政府合作，打击走私和转用行为。”" data-title="Nvidia tightens chip controls with new hires and tracking requirements" data-date="12-01 00:15" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-01 00:15</span>
          <span class="news-item-title">英伟达通过新招聘和跟踪要求加强芯片管控</span>
          <span class="news-item-title-en">Nvidia tightens chip controls with new hires and tracking requirements</span>
          <span class="news-value-point">💡 该公司表示：“我们期待与国会和政府合作，打击走私和转用行为</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/11/30/us/politics/trump-family-nvidia-investments-ai-crypto.html" target="_blank" rel="noopener" data-cat="keji" data-summary="特朗普家族投资了与英伟达有合作关系的数据中心和人工智能公司，引发了人们对利益冲突的新担忧。" data-title="Trump Family’s Ties to Nvidia Draw Questions and Criticism" data-date="12-01 00:00" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-01 00:00</span>
          <span class="news-item-title">特朗普家族与英伟达的关联引发质疑和批评</span>
          <span class="news-item-title-en">Trump Family’s Ties to Nvidia Draw Questions and Criticism</span>
          <span class="news-value-point">💡 特朗普家族投资了与英伟达有合作关系的数据中心和人工智能公司，引发了人们对利益冲突的新担忧</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/11/30/anthropic-delays-its-next-ai-model-as-amodei-calls-for-laws-to-slow-the-frontier/" target="_blank" rel="noopener" data-cat="keji" data-summary="Anthropic将下一代模型的预训练推迟了六周，但批评人士表示，该公司的游说活动和泄露的法案草案却讲述了另一个故事。" data-title="Anthropic delays its next AI model as Amodei calls for laws to slow the frontier" data-date="11-30 23:59" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">11-30 23:59</span>
          <span class="news-item-title">Anthropic推迟推出下一代人工智能模型，Amodei呼吁立法放缓前沿技术发展</span>
          <span class="news-item-title-en">Anthropic delays its next AI model as Amodei calls for laws to slow the frontier</span>
          <span class="news-value-point">💡 Anthropic将下一代模型的预训练推迟了六周，但批评人士表示，该公司的游说活动和泄露的法案草案却讲述了另一个故事</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/11/30/taiwans-gigabyte-says-nvidia-server-reportedly-in-china-was-shipped-to-malaysia/" target="_blank" rel="noopener" data-cat="keji" data-summary="技嘉表示，据报道在中国发现的Nvidia AI服务器最初是运往马来西亚的一家客户的。" data-title="Taiwan’s Gigabyte says Nvidia servers reportedly in China were shipped to Malaysia" data-date="11-30 23:45" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">11-30 23:45</span>
          <span class="news-item-title">台湾技嘉表示，据报道在中国境内的Nvidia服务器已运往马来西亚</span>
          <span class="news-item-title-en">Taiwan’s Gigabyte says Nvidia servers reportedly in China were shipped to Malaysia</span>
          <span class="news-value-point">💡 技嘉表示，据报道在中国发现的Nvidia AI服务器最初是运往马来西亚的一家客户的</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/034/733.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 11 月 30 日消息，新一代 CPU 初创公司 Nuvacore 近日在新一轮融资中筹集超 2 亿美元（IT之家注：现汇率约合 13.33 亿元人民币）资金，估值来到 22 亿美元（现汇率约合 146.61 亿元人民币）。Nuvacore 表示，此次融资得到的资金将用于招聘员工、组建团队，负责芯片知识产权和设计工作，未来将开发面向 AI 数据中心的新型 CPU。该公司首席执行官 Gerard Williams 在接受路透社采访时表示，他们将在两年内完成芯片设计并实现制造。Nuvacore 计划首先开发一款基于 Arm 架构的芯片，采用最先进的半导体制造工艺，目前考虑的代工厂包括英特尔、三星和台积电。延伸阅读Nuvacore 首席执行官 Gerard Williams 是芯片设计领" data-title="新一代 CPU 初创公司 Nuvacore 完成超 2 亿美元融资，估值达 22 亿美元" data-date="11-30 23:20" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">11-30 23:20</span>
          <span class="news-item-title">新一代 CPU 初创公司 Nuvacore 完成超 2 亿美元融资，估值达 22 亿美元</span>
          <span class="news-value-point">💡 IT之家 11 月 30 日消息，新一代 CPU 初创公司 Nuvacore 近日在新一轮融资中筹集超 2 亿美元（IT之家注：现汇率约合 13…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/034/731.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 11 月 30 日消息，爆料人士@94G8LA 今日在 X 平台发文，曝光一款尚未公布的联想拯救者游戏台式机，其主板上标有“IZ990AL”字样，支持 Nova Lake 处理器。这可能预示着联想已经准备好推出 Nova Lake 平台的台式整机。IT之家注意到，这款台式整机搭载 ATX 主板，CPU 插槽为 LGA1954，可兼容为 LGA1851 和 LGA1700 设计的散热器。内存插槽上安装着一条 DDR5 内存，以及一张联想定制的 NVIDIA GeForce RTX 5070 Ti 显卡。结合科技媒体 TechPower Up 报道，英特尔和 AMD 预计将在新一期 CES 展示下一代桌面处理器。英特尔预计将发布 Core Ultra Series 4“Nova Lak" data-title="联想拯救者游戏台式机现身，搭载 Z990“Nova Lake”主板" data-date="11-30 23:13" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">11-30 23:13</span>
          <span class="news-item-title">联想拯救者游戏台式机现身，搭载 Z990“Nova Lake”主板</span>
          <span class="news-value-point">💡 IT之家 11 月 30 日消息，爆料人士@94G8LA 今日在 X 平台发文，曝光一款尚未公布的联想拯救者游戏台式机，其主板上标有“IZ990…</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/11/30/apple-strikes-deals-with-news-publishers-to-make-siri-ai-more-useful/" target="_blank" rel="noopener" data-cat="keji" data-summary="随着其他人工智能公司因使用新闻内容而面临诉讼，苹果正与主要媒体品牌和地方媒体建立合作伙伴关系。" data-title="Apple strikes deals with news publishers to make Siri AI more useful" data-date="11-30 23:05" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">11-30 23:05</span>
          <span class="news-item-title">苹果与新闻出版商达成协议，以使Siri人工智能更加实用</span>
          <span class="news-item-title-en">Apple strikes deals with news publishers to make Siri AI more useful</span>
          <span class="news-value-point">💡 随着其他人工智能公司因使用新闻内容而面临诉讼，苹果正与主要媒体品牌和地方媒体建立合作伙伴关系</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/034/730.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 11 月 30 日消息，据腾讯科技报道，逐际动力今日在深圳举办 LIMX DAY 2026 发布会，逐际动力创始人张巍发表主题演讲。张巍认为，机器人不能简单类比为智能汽车。机器人面对的是更加复杂的物理世界，需要服务千行百业，适应各种不同场景。它天然不可能由一家企业通吃。如果一定要寻找参照，他认为今天的具身智能更像 2000 年前后的互联网产业。当时互联网刚刚进入门户网站时代，行业存在泡沫和过热现象，但也孕育了 BAT 等优秀企业，以及大量不同领域的创新公司。具身智能目前也处于类似阶段。随着技术不断成熟，行业会逐步解决操作泛化问题。当机器人能够在不同场景中稳定完成任务，产业就有机会迎来新的发展阶段。因此张巍认为，今天讨论未来谁能留在具身智能的牌桌上，就像在 2000 年讨论谁能成为互" data-title="逐际动力创始人张巍：具身智能像 2000 年门户网站时代的互联网" data-date="11-30 23:04" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">11-30 23:04</span>
          <span class="news-item-title">逐际动力创始人张巍：具身智能像 2000 年门户网站时代的互联网</span>
          <span class="news-value-point">💡 IT之家 11 月 30 日消息，据腾讯科技报道，逐际动力今日在深圳举办 LIMX DAY 2026 发布会，逐际动力创始人张巍发表主题演讲</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/034/729.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 11 月 30 日消息，日前，在 2026 广州车展期间，蔚来创始人、董事长兼 CEO 李斌接受《每日经济新闻》记者采访时表示，智能电动汽车时代出现“反规模效应”，存储芯片要得越多可能越贵，碳酸锂、铜价上涨进一步挤压利润空间。在此背景下，“反内卷”很重要，蔚来将坚持技术创新与经营效率提升，而非简单以价换量。李斌表示，今年 11 月，我国新能源车渗透率将超过 70%，其中 70% 左右是纯电动汽车。这意味着，纯电动汽车在新车销量中的占比已经达到 50%。“预计 12 月的纯电动汽车占比会进一步突破 50%，一旦突破临界点，这个趋势就是不可逆的。”在李斌看来，纯电动汽车占比越来越高的背后推手是“巨大的剪刀差”—— 用户从纯电获得的体验收益越来越大，而充换电网络日益发达令使用代价越来越低" data-title="蔚来李斌：纯电动车渗透率突破临界点后不可逆，预计 12 月进一步突破 50%" data-date="11-30 22:59" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">11-30 22:59</span>
          <span class="news-item-title">蔚来李斌：纯电动车渗透率突破临界点后不可逆，预计 12 月进一步突破 50%</span>
          <span class="news-value-point">💡 IT之家 11 月 30 日消息，日前，在 2026 广州车展期间，蔚来创始人、董事长兼 CEO 李斌接受《每日经济新闻》记者采访时表示，智能电…</span>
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
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13618521/man-utd-boss-mauricio-pochettino-wants-to-rid-old-trafford-of-toxic-thinking-and-create-different-reality" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="毛里西奥·波切蒂诺呼吁曼联的每个人“不要再制造负面情绪”。" data-title="Pochettino: We need to stop being toxic at Man Utd" data-date="12-01 02:23" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-01 02:23</span>
          <span class="news-item-title">波切蒂诺：我们需要停止在曼联制造负能量</span>
          <span class="news-item-title-en">Pochettino: We need to stop being toxic at Man Utd</span>
          <span class="news-value-point">💡 毛里西奥·波切蒂诺呼吁曼联的每个人“不要再制造负面情绪”</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13618521/man-utd-boss-mauricio-pochettino-wants-to-rid-old-trafford-of-toxic-thinking-and-create-different-reality" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="毛里西奥·波切蒂诺呼吁曼联的每个人“不要再制造负面情绪”。" data-title="Pochettino: We need to stop being toxic at Man Utd" data-date="12-01 02:23" data-source="天空体育">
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
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/ckreg5er8l0po?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="BBC体育聚焦奥利·麦克伯尼的强势回归，他在周日再次破门得分，帮助赫尔城继续在英超积分榜上上演惊艳的攀升。" data-title="In-form McBurnie leading &#39;surprise package&#39; Hull&#39;s rise" data-date="11-30 15:37" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">11-30 15:37</span>
          <span class="news-item-title">状态正佳的麦克伯尼领衔“黑马”赫尔城崛起</span>
          <span class="news-item-title-en">In-form McBurnie leading 'surprise package' Hull's rise</span>
          <span class="news-value-point">💡 BBC体育聚焦奥利·麦克伯尼的强势回归，他在周日再次破门得分，帮助赫尔城继续在英超积分榜上上演惊艳的攀升</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c9m2j7nxg8kmo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼城将就他们在与阿森纳的平局中遭遇的多项关键判罚提出正式申诉。他们是对的吗？" data-title="Blatant handball? Foul? Hair pull? - Man City fury in Arsenal draw" data-date="11-30 04:44" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">11-30 04:44</span>
          <span class="news-item-title">明显的 рукой играл？犯规？扯头发？- 曼城在与阿森纳的平局中怒不可遏</span>
          <span class="news-item-title-en">Blatant handball? Foul? Hair pull? - Man City fury in Arsenal draw</span>
          <span class="news-value-point">💡 曼城将就他们在与阿森纳的平局中遭遇的多项关键判罚提出正式申诉</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.nytimes.com/2026/11/30/weather/la-rain-storm-forecast.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="气象预报员已针对周二发布了最严峻的降雨预警之一。" data-title="Southern California Storm Threatens Flooding, Prompting L.A. Evacuation Warnings" data-date="12-01 04:04" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-01 04:04</span>
          <span class="news-item-title">南加州风暴引发洪灾威胁，洛杉矶发布疏散警告</span>
          <span class="news-item-title-en">Southern California Storm Threatens Flooding, Prompting L.A. Evacuation Warnings</span>
          <span class="news-value-point">💡 气象预报员已针对周二发布了最严峻的降雨预警之一</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/nfl/live-blog/12040/13572639/nfl-news-trades-injuries-and-rumours-latest-updates-and-highlights-from-2026-pre-season-regular-season-playoffs-and-super-bowl" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Browns quarterback Watson to undergo season" data-title="Browns quarterback Watson to undergo season" data-date="12-01 03:45" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-01 03:45</span>
          <span class="news-item-title">布朗队四分卫沃森将缺席本赛季</span>
          <span class="news-item-title-en">Browns quarterback Watson to undergo season</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/11/30/us/ice-deportation-iowa-family.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="法图·特拉奥雷被突然驱逐至她从未去过的塞拉利昂，这不仅使一个爱荷华州家庭支离破碎，也让这位19岁美国公民的大学梦想搁置。" data-title="Deported to an Unfamiliar Country, a Mother Leaves 4 American Children Behind" data-date="12-01 03:39" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-01 03:39</span>
          <span class="news-item-title">被驱逐到一个陌生的国家，一位母亲留下了4个美国孩子</span>
          <span class="news-item-title-en">Deported to an Unfamiliar Country, a Mother Leaves 4 American Children Behind</span>
          <span class="news-value-point">💡 法图·特拉奥雷被突然驱逐至她从未去过的塞拉利昂，这不仅使一个爱荷华州家庭支离破碎，也让这位19岁美国公民的大学梦想搁置</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/darts/news/12040/13618528/luke-littler-wanted-someone-different-after-being-drawn-against-christian-kist-at-world-darts-championship" target="_blank" rel="noopener" data-cat="zonghe" data-summary="在世界飞镖锦标赛上被抽中与 2012 年 BDO 世界冠军克里斯蒂安·基斯特（Christian Kist）对阵后，卢克·利特勒（Luke Littler）承认他“希望抽到别的对手”。" data-title="Littler wanted different draw for World Darts Championship" data-date="12-01 03:35" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-01 03:35</span>
          <span class="news-item-title">利特勒希望在世界飞镖锦标赛中获得不同的抽签结果</span>
          <span class="news-item-title-en">Littler wanted different draw for World Darts Championship</span>
          <span class="news-value-point">💡 在世界飞镖锦标赛上被抽中与 2012 年 BDO 世界冠军克里斯蒂安·基斯特（Christian Kist）对阵后，卢克·利特勒（Luke Li…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/laptops/save-usd400-on-apple-macbook-air-13-with-m5-chip-high-end-config-offers-24-gb-of-unified-memory-and-1-tb-of-storage-for-usd1-399-99" target="_blank" rel="noopener" data-cat="zonghe" data-summary="以立减400美元的价格入手搭载M5芯片、24GB统一内存和1TB存储的高端配置MacBook Air 13。" data-title="Save $400 on Apple Macbook Air 13 with M5 chip and 1TB of storage" data-date="12-01 03:25" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-01 03:25</span>
          <span class="news-item-title">购买搭载M5芯片和1TB存储空间的Apple Macbook Air 13，立省$400</span>
          <span class="news-item-title-en">Save $400 on Apple Macbook Air 13 with M5 chip and 1TB of storage</span>
          <span class="news-value-point">💡 以立减400美元的价格入手搭载M5芯片、24GB统一内存和1TB存储的高端配置MacBook Air 13</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/gadgets/1046688/govee-table-lamp-2-cyber-monday-2026-deal-sale" target="_blank" rel="noopener" data-cat="zonghe" data-summary="如果您正在寻找节日礼物或打折的智能照明产品，Govee 的 Table Lamp 2 是我最喜爱的选择之一，我自己也曾收到过这款产品作为礼物。目前，亚马逊、Target 和 Govee 都在以 $53.99（立减 $26）的价格出售这款产品，以迎接网络星期一。" data-title="My favorite Govee lamps are more than 30 percent off today" data-date="12-01 03:15" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-01 03:15</span>
          <span class="news-item-title">我最喜欢的Govee灯具今天有超过30%的折扣</span>
          <span class="news-item-title-en">My favorite Govee lamps are more than 30 percent off today</span>
          <span class="news-value-point">💡 如果您正在寻找节日礼物或打折的智能照明产品，Govee 的 Table Lamp 2 是我最喜爱的选择之一，我自己也曾收到过这款产品作为礼物</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/11/30/world/europe/ranulph-fiennes-explorer-missing-found-uk.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="由于近两年无法联系到82岁的兰道夫·费恩斯（Ranulph Fiennes），他的一些老朋友决定发声。" data-title="The Strange Story of How Britain’s Greatest Living Explorer Disappeared" data-date="12-01 03:11" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-01 03:11</span>
          <span class="news-item-title">英国在世最伟大探险家失踪的离奇故事</span>
          <span class="news-item-title-en">The Strange Story of How Britain’s Greatest Living Explorer Disappeared</span>
          <span class="news-value-point">💡 由于近两年无法联系到82岁的兰道夫·费恩斯（Ranulph Fiennes），他的一些老朋友决定发声</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/gadgets/1038181/nintendo-switch-2-black-friday-deal-mario-kart-world-bundle-2026-sale" target="_blank" rel="noopener" data-cat="zonghe" data-summary="如果您希望在购买Nintendo Switch 2时节省一些费用，您仍可在12月5日（星期六）之前享受优惠，这意味着您还有几天时间可以利用这次超值的节日促销活动。在限时优惠期间，任天堂对其两款产品之一降价50美元。" data-title="Nintendo’s Switch 2 console is $50 off for Cyber Monday" data-date="12-01 03:00" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-01 03:00</span>
          <span class="news-item-title">任天堂Switch 2游戏机在“网络星期一”优惠50美元</span>
          <span class="news-item-title-en">Nintendo’s Switch 2 console is $50 off for Cyber Monday</span>
          <span class="news-value-point">💡 如果您希望在购买Nintendo Switch 2时节省一些费用，您仍可在12月5日（星期六）之前享受优惠，这意味着您还有几天时间可以利用这次超…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/gadgets/1042744/best-black-friday-tv-deals-2026" target="_blank" rel="noopener" data-cat="zonghe" data-summary="我们大多数人都会花很多时间在电视上，无论是看电影、看电视剧、看新闻，还是玩游戏。这是身为科技爱好者的一部分。虽然它们是大宗消费品，但可以使用很多年。但最终，我们还是需要" data-title="Some of our favorite Sony, LG, and TCL TVs are over 50 percent off for Cyber Monday" data-date="12-01 02:50" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-01 02:50</span>
          <span class="news-item-title">我们最喜爱的索尼、LG和TCL电视在网络星期一有超过五折的优惠。</span>
          <span class="news-item-title-en">Some of our favorite Sony, LG, and TCL TVs are over 50 percent off for Cyber Monday</span>
          <span class="news-value-point">💡 我们大多数人都会花很多时间在电视上，无论是看电影、看电视剧、看新闻，还是玩游戏</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/gadgets/1046057/best-cyber-monday-deals-2026-tech-gadgets-gift-ideas" target="_blank" rel="noopener" data-cat="zonghe" data-summary="网络星期一到了，最后一轮优惠为这个充满节日特惠和折扣的周末画上圆满句号。在过去几天里，只有少数超值优惠已过期，但在大多数情况下，这只是某家零售商不再提供优惠而已。" data-title="The best Cyber Monday deals we’ve found so far" data-date="12-01 02:32" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-01 02:32</span>
          <span class="news-item-title">迄今为止我们发现的最佳网络星期一优惠</span>
          <span class="news-item-title-en">The best Cyber Monday deals we’ve found so far</span>
          <span class="news-value-point">💡 网络星期一到了，最后一轮优惠为这个充满节日特惠和折扣的周末画上圆满句号</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/gadgets/1046473/apple-cyber-monday-deals-2026" target="_blank" rel="noopener" data-cat="zonghe" data-summary="如果您错过了黑色星期五期间的一大波苹果优惠，那么网络星期一又为您提供了一次以优惠价格购买最新款AirPods Max或升级Apple Watch的机会。许多优惠可以帮助抵消一些令人遗憾的价格。" data-title="The best Cyber Monday Apple deals on watches, iPads, and other gear" data-date="12-01 01:21" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-01 01:21</span>
          <span class="news-item-title">网络星期一Apple手表、iPad和其他设备的超值优惠</span>
          <span class="news-item-title-en">The best Cyber Monday Apple deals on watches, iPads, and other gear</span>
          <span class="news-value-point">💡 如果您错过了黑色星期五期间的一大波苹果优惠，那么网络星期一又为您提供了一次以优惠价格购买最新款AirPods Max或升级Apple Watch…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/entertainment/1046815/star-wars-starfighter-trailer-ryan-gosling" target="_blank" rel="noopener" data-cat="zonghe" data-summary="下一个重磅《星球大战》项目刚刚发布了首支预告片，看起来它将在遥远的银河系中开启一条新的时间线。卢卡斯影业发布了由瑞恩·高斯林执导的剧情片《星际战士》的首支预告片，其中充满了……" data-title="Star Wars: Starfighter’s first trailer kicks off ‘an entirely new era’" data-date="12-01 01:19" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-01 01:19</span>
          <span class="news-item-title">《星球大战：星际战斗机》首支预告片拉开“全新时代”的帷幕</span>
          <span class="news-item-title-en">Star Wars: Starfighter’s first trailer kicks off ‘an entirely new era’</span>
          <span class="news-value-point">💡 下一个重磅《星球大战》项目刚刚发布了首支预告片，看起来它将在遥远的银河系中开启一条新的时间线</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/nab-a-fast-roomy-crucial-p510-pcie-5-0-with-2-tb-of-storage-for-usd45-off-just-what-you-need-for-a-collection-of-ever-larger-games" target="_blank" rel="noopener" data-cat="zonghe" data-summary="以 294.99 美元（立减 45 美元）的价格入手一款快速、大容量的 Crucial P510 PCIe 5.0 固态硬盘，配备 2TB 存储空间——正是您存储日益庞大的游戏库所需。" data-title="Nab a fast, roomy Crucial P510 PCIe 5.0 with 2 TB of storage for $45 off" data-date="12-01 01:06" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-01 01:06</span>
          <span class="news-item-title">以立减45美元的价格入手一款快速、大容量的Crucial P510 PCIe 5.0，配备2TB存储空间</span>
          <span class="news-item-title-en">Nab a fast, roomy Crucial P510 PCIe 5.0 with 2 TB of storage for $45 off</span>
          <span class="news-value-point">💡 以 294.99 美元（立减 45 美元）的价格入手一款快速、大容量的 Crucial P510 PCIe 5.0 固态硬盘，配备 2TB 存储…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/gadgets/1039645/black-friday-best-cheap-tech-deals-under-30-2026" target="_blank" rel="noopener" data-cat="zonghe" data-summary="如今，30美元能买到什么？说到科技产品，您可能会感到惊讶。即使小家电的价格越来越高，30美元仍然可以买到很多东西，尤其是在“网络星期一”。例如，只需 8 美元，TP-Link 的 Tapo 智能插座就能让您掌控一切。" data-title="We found 50-ish Cyber Monday deals you can snag for $30 or less" data-date="12-01 01:01" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-01 01:01</span>
          <span class="news-item-title">我们找到了大约50个30美元或以下的网络星期一优惠</span>
          <span class="news-item-title-en">We found 50-ish Cyber Monday deals you can snag for $30 or less</span>
          <span class="news-value-point">💡 如今，30美元能买到什么</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/laptops/gaming-laptops/msi-crosshair-a16-hx-gaming-laptop-with-an-rtx-5070-gpu-and-a-ryzen-9-cpu-gets-usd400-off-at-amazon-comes-with-a-free-game" target="_blank" rel="noopener" data-cat="zonghe" data-summary="在MSI的黑色星期五提前优惠活动中，购买这款搭载AMD Ryzen 9的电竞笔记本电脑可节省400多美元，还附赠《鬼武者：剑之道》的免费游戏。" data-title="MSI Crosshair A16 HX gaming laptop with an RTX 5070 GPU and a Ryzen 9 CPU is $400 off" data-date="12-01 00:45" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-01 00:45</span>
          <span class="news-item-title">搭载RTX 5070显卡和Ryzen 9处理器的微星Crosshair A16 HX游戏笔记本电脑现优惠400美元</span>
          <span class="news-item-title-en">MSI Crosshair A16 HX gaming laptop with an RTX 5070 GPU and a Ryzen 9 CPU is $400 off</span>
          <span class="news-value-point">💡 在MSI的黑色星期五提前优惠活动中，购买这款搭载AMD Ryzen 9的电竞笔记本电脑可节省400多美元，还附赠《鬼武者：剑之道》的免费游戏</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-01 04:26（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
