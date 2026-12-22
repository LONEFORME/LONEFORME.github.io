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
      <span>2026-12-23 03:30 抓取更新</span>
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
        <span class="channel-count">57</span>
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
        <span class="channel-count">12</span>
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
  <div class="ov-item"><span class="ov-num">57</span><span class="ov-label">今日动态</span></div>
  <div class="ov-item"><span class="ov-num">9</span><span class="ov-label">独立信源</span></div>
  <div class="ov-item"><span class="ov-num">4</span><span class="ov-label">覆盖频道</span></div>
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">天空体育×14 · 中国新闻网×12</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.nytimes.com/2026/12/22/business/immigrants-health-insurance-trump.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="特朗普政府和共和党控制的国会收紧了联邦医疗保险和联邦医疗补助的资格规定，导致长期受益者无法获得医疗服务。" data-title="Thousands of Legal Immigrants Are Being Cast Off Medicare and Medicaid" data-date="12-23 03:28" data-source="纽约时报">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
        <span class="hero-featured-date">🕒 12-23 03:28</span>
      </div>
      <h2 class="hero-featured-title">数千名合法移民被剥夺了医疗保险和医疗补助</h2>
      <div class="hero-featured-title-en">Thousands of Legal Immigrants Are Being Cast Off Medicare and Medicaid</div>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.tomshardware.com/tech-industry/cyber-security/new-gpuscope-exploit-uses-gpu-activity-to-spy-across-chrome-and-firefox-tabs-identifies-websites-and-exact-youtube-videos-with-up-to-90-percent-accuracy-using-javascript-and-machine-learning" target="_blank" rel="noopener" data-cat="keji" data-summary="浏览器攻击使用JavaScript来观察和识别GPU任务完成过程中的延迟模式。然后，机器学习模型将这些模式与受害者浏览器中打开的特定网站，甚至特定YouTube视频关联起来。" data-title="New ‘GPUScope’ exploit uses GPU activity to spy across Chrome and Firefox tabs" data-date="12-23 00:46" data-source="Tom's Hardware">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
      </div>
      <p class="hero-sub-title">新型“GPUScope”漏洞利用GPU活动来跨Chrome和Firefox标签页进行监视</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/football/news/12040/13626862/sam-kerr-chelseas-joint-record-womens-goalscorer-rejoins-on-three-and-a-half-year-deal" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="萨姆·克尔将于 1 月份从哥谭足球俱乐部重返切尔西，签约三年半。" data-title="Club legend Kerr to rejoin Chelsea Women" data-date="12-23 00:30" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">俱乐部传奇人物科尔将重返切尔西女足</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/watch/video/13626897/sky-sports-cricket-podcast-michael-atherton-reveals-his-unexpected-meeting-with-nelson-mandela" target="_blank" rel="noopener" data-cat="zonghe" data-summary="在《天空体育板球播客》中，迈克尔·阿瑟顿（Michael Atherton）敞开心扉，讲述了他在早前一次南非之行中与纳尔逊·曼德拉（Nelson Mandela）的意外相遇。" data-title="&#39;It was unbelievable...an honour&#39; - Athers reveals unexpected meeting with Mandela" data-date="12-23 02:40" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">“这简直难以置信……是一种荣幸”——阿瑟斯讲述与曼德拉的意外相遇</p>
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
        <a class="news-item" href="https://www.nytimes.com/2026/12/22/business/immigrants-health-insurance-trump.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="特朗普政府和共和党控制的国会收紧了联邦医疗保险和联邦医疗补助的资格规定，导致长期受益者无法获得医疗服务。" data-title="Thousands of Legal Immigrants Are Being Cast Off Medicare and Medicaid" data-date="12-23 03:28" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-23 03:28</span>
          <span class="news-item-title">数千名合法移民被剥夺了医疗保险和医疗补助</span>
          <span class="news-item-title-en">Thousands of Legal Immigrants Are Being Cast Off Medicare and Medicaid</span>
          <span class="news-value-point">💡 特朗普政府和共和党控制的国会收紧了联邦医疗保险和联邦医疗补助的资格规定，导致长期受益者无法获得医疗服务</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/22/us/politics/trump-red-cross-hq-sale.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="特朗普总统表示，他希望将该建筑改造成白宫建筑群的一部分。但他还表示，根据法律要求，红十字会可以继续留在这里。" data-title="Trump Announces $25 Million Deal to Sell Red Cross HQ to His Library" data-date="12-23 01:46" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-23 01:46</span>
          <span class="news-item-title">特朗普宣布以2500万美元的价格将红十字会总部出售给他的图书馆</span>
          <span class="news-item-title-en">Trump Announces $25 Million Deal to Sell Red Cross HQ to His Library</span>
          <span class="news-value-point">💡 特朗普总统表示，他希望将该建筑改造成白宫建筑群的一部分</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/22/us/politics/us-cuba-strike-planning.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="五角大楼正在向关塔那摩湾海军基地派遣部队进行演习，并加紧进行侦察飞行，与此同时，官员们正在考虑对古巴无人机编队等目标发动袭击。" data-title="U.S. Ramps Up Planning for Possible Strikes on Cuba" data-date="12-23 01:45" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-23 01:45</span>
          <span class="news-item-title">美国加紧规划对古巴的可能打击行动</span>
          <span class="news-item-title-en">U.S. Ramps Up Planning for Possible Strikes on Cuba</span>
          <span class="news-value-point">💡 五角大楼正在向关塔那摩湾海军基地派遣部队进行演习，并加紧进行侦察飞行，与此同时，官员们正在考虑对古巴无人机编队等目标发动袭击</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/22/business/ai-chips-export-us-china-eu-japan.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="正在等待特朗普总统批准的立法将使各国更难购买美国先进技术。" data-title="U.S. Restrictions on A.I. Chips Draws Backlash From China, Europe and Japan" data-date="12-22 23:54" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-22 23:54</span>
          <span class="news-item-title">美国对人工智能芯片的限制引发中国、欧洲和日本的强烈反弹</span>
          <span class="news-item-title-en">U.S. Restrictions on A.I. Chips Draws Backlash From China, Europe and Japan</span>
          <span class="news-value-point">💡 正在等待特朗普总统批准的立法将使各国更难购买美国先进技术</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-22/10753212.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="日本图谋发展核潜艇打算分两步走。第一步，把核潜艇造得更大，装更多导弹。第二步，实现潜艇核动力化。" data-title="东观军情 | 先装“垂发”再“谋核” 日本潜艇扩军野心浮现" data-date="12-22 23:30" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-22 23:30</span>
          <span class="news-item-title">东观军情 | 先装“垂发”再“谋核” 日本潜艇扩军野心浮现</span>
          <span class="news-value-point">💡 日本图谋发展核潜艇打算分两步走</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-22/10753208.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="据日本方面12月20日消息，日本防卫省预计将于明年在冲绳县北大东岛启动航空自卫队机动式警戒管制雷达基地的主体建设工程。此前，日本政府召开内阁会议，正式通过旨在进一步扩军备武的新版“安保三文件”，提出推动“防卫力变革”，增强持续作战能力。" data-title="日本民众集会 反对政府加速推进军事扩张" data-date="12-22 23:15" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-22 23:15</span>
          <span class="news-item-title">日本民众集会 反对政府加速推进军事扩张</span>
          <span class="news-value-point">💡 据日本方面12月20日消息，日本防卫省预计将于明年在冲绳县北大东岛启动航空自卫队机动式警戒管制雷达基地的主体建设工程</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-22/10753204.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中国—中亚外长第七次会晤12月21日在福建泉州举行。本次会晤为将于2027年举行的第三届中国—中亚峰会作了全面政治准备，并就全方位推进中国—中亚合作进行深入沟通，形成广泛共识。会晤成果及中国与中亚国家合作前景引发国际媒体高度关注和积极评价。" data-title="全球媒体聚焦 | 外媒热议中国" data-date="12-22 23:06" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-22 23:06</span>
          <span class="news-item-title">全球媒体聚焦 | 外媒热议中国</span>
          <span class="news-value-point">💡 中国—中亚外长第七次会晤12月21日在福建泉州举行</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/22/us/politics/hegseth-senate-hearing-iran.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="参议院军事委员会即将上任的民主党主席杰克·里德参议员表示，听证会将重点关注与伊朗的战争。" data-title="Hegseth Summoned to Testify Before Senate Panel in January" data-date="12-22 22:47" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-22 22:47</span>
          <span class="news-item-title">赫格塞斯被传唤于1月在参议院委员会作证</span>
          <span class="news-item-title-en">Hegseth Summoned to Testify Before Senate Panel in January</span>
          <span class="news-value-point">💡 参议院军事委员会即将上任的民主党主席杰克·里德参议员表示，听证会将重点关注与伊朗的战争</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-22/10753194.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月22日电 中共中央政治局委员、外交部长王毅22日应约同欧盟外交与安全政策高级代表卡拉斯通电话。" data-title="王毅同欧盟外交与安全政策高级代表卡拉斯通电话" data-date="12-22 22:21" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-22 22:21</span>
          <span class="news-item-title">王毅同欧盟外交与安全政策高级代表卡拉斯通电话</span>
          <span class="news-value-point">💡 中新社北京12月22日电 中共中央政治局委员、外交部长王毅22日应约同欧盟外交与安全政策高级代表卡拉斯通电话</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-22/10753130.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京12月22日电 (记者 孙自法)以“两弹一星”元勋郭永怀命名的奖学金2026年迎来设立35周年，中国科学院力学研究所(力学所)12月22日下午在北京举办专题纪念活动，以献花、主题报告和座谈交流的形式，缅怀郭永怀、李佩夫妇，纪念并回顾郭永怀奖学金设立35周年的历程。" data-title="郭永怀奖学金设立35周年 中国科学院力学所举办专题纪念活动" data-date="12-22 22:12" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-22 22:12</span>
          <span class="news-item-title">郭永怀奖学金设立35周年 中国科学院力学所举办专题纪念活动</span>
          <span class="news-value-point">💡 中新网北京12月22日电 (记者 孙自法)以“两弹一星”元勋郭永怀命名的奖学金2026年迎来设立35周年，中国科学院力学研究所(力学所)12月2…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-22/10753193.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="新华社北京12月22日电#8195;中共中央政治局委员、外交部长王毅22日应约同欧盟外交与安全政策高级代表卡拉斯通电话。" data-title="王毅同欧盟外交与安全政策高级代表卡拉斯通电话" data-date="12-22 22:07" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-22 22:07</span>
          <span class="news-item-title">王毅同欧盟外交与安全政策高级代表卡拉斯通电话</span>
          <span class="news-value-point">💡 新华社北京12月22日电#8195;中共中央政治局委员、外交部长王毅22日应约同欧盟外交与安全政策高级代表卡拉斯通电话</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-22/10753182.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网银川12月22日电(记者 于晶)12月22日，记者从宁夏官方获悉，《宁夏回族自治区种子条例》经自治区人大常委会会议表决通过，将于2027年1月1日起施行。条例首次把草种与农作物、林木种子置于同等管理地位，宁夏由此成为全国第三个实现草种一体化法治管理的省区，为乡土草种质资源保护、草种业创新发展提供刚性法律依据。" data-title="宁夏立法将草种纳入统一管理 筑牢生态与畜牧安全根基" data-date="12-22 22:06" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-22 22:06</span>
          <span class="news-item-title">宁夏立法将草种纳入统一管理 筑牢生态与畜牧安全根基</span>
          <span class="news-value-point">💡 中新网银川12月22日电(记者 于晶)12月22日，记者从宁夏官方获悉，《宁夏回族自治区种子条例》经自治区人大常委会会议表决通过，将于2027年…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-22/10753162.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京12月22日电 (记者 孙自法)记者12月22日从中国科学院获悉，该院已启动天文领域科研联合体建设试点。" data-title="中国科学院启动天文领域科研联合体建设试点" data-date="12-22 21:58" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-22 21:58</span>
          <span class="news-item-title">中国科学院启动天文领域科研联合体建设试点</span>
          <span class="news-value-point">💡 中新网北京12月22日电 (记者 孙自法)记者12月22日从中国科学院获悉，该院已启动天文领域科研联合体建设试点</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-22/10753108.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="“春节将至，" data-title="《尺牍情深——习近平书信里的故事》第二集：《命运与共》" data-date="12-22 21:56" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-22 21:56</span>
          <span class="news-item-title">《尺牍情深——习近平书信里的故事》第二集：《命运与共》</span>
          <span class="news-value-point">💡 “春节将至，</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-22/10753131.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网东京12月22日电 日本《产经新闻》22日披露的下一财年日本防卫省预算案概要显示，2027财年日本防卫预算预计将超过13万亿日元，创历史新高。" data-title="日媒：日本2027财年防卫预算将创新高" data-date="12-22 21:08" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-22 21:08</span>
          <span class="news-item-title">日媒：日本2027财年防卫预算将创新高</span>
          <span class="news-value-point">💡 中新网东京12月22日电 日本《产经新闻》22日披露的下一财年日本防卫省预算案概要显示，2027财年日本防卫预算预计将超过13万亿日元，创历史新…</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/cyber-security/new-gpuscope-exploit-uses-gpu-activity-to-spy-across-chrome-and-firefox-tabs-identifies-websites-and-exact-youtube-videos-with-up-to-90-percent-accuracy-using-javascript-and-machine-learning" target="_blank" rel="noopener" data-cat="keji" data-summary="浏览器攻击使用JavaScript来观察和识别GPU任务完成过程中的延迟模式。然后，机器学习模型将这些模式与受害者浏览器中打开的特定网站，甚至特定YouTube视频关联起来。" data-title="New ‘GPUScope’ exploit uses GPU activity to spy across Chrome and Firefox tabs" data-date="12-23 00:46" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-23 00:46</span>
          <span class="news-item-title">新型“GPUScope”漏洞利用GPU活动来跨Chrome和Firefox标签页进行监视</span>
          <span class="news-item-title-en">New ‘GPUScope’ exploit uses GPU activity to spy across Chrome and Firefox tabs</span>
          <span class="news-value-point">💡 浏览器攻击使用JavaScript来观察和识别GPU任务完成过程中的延迟模式</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/045/995.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 22 日消息，12 月 21 日，无锡梁溪科技城数智经济产业园内，搭载升腾 950DT 芯片的智能算力集群正式上线。这是无锡首个搭载该芯片的智能算力集群，作为梁溪科技城公共算力服务平台的核心工程，面向人工智能产业提供国产高性能算力供给。该集群部署华为 Atlas 650E 算力服务器，单机搭载 8 颗升腾 950DT 芯片。升腾 950DT 是华为面向 AI 新阶段推出的旗舰算力芯片，搭载自研高速内存与高带宽互联技术，相比前代产品在计算效率、显存容量和多卡协同延迟上均有提升，可承接大模型微调训练、长上下文智能体及多模态生成等任务。IT之家注：升腾 950DT 是华为升腾系列面向大模型训练与推理场景的芯片产品，Atlas 650E 为搭载该芯片的服务器型号。适配方面，设备已" data-title="无锡首个华为升腾 950DT 算力集群上线，已完成 DeepSeek、Kimi 适配验证" data-date="12-22 23:48" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-22 23:48</span>
          <span class="news-item-title">无锡首个华为升腾 950DT 算力集群上线，已完成 DeepSeek、Kimi 适配验证</span>
          <span class="news-value-point">💡 IT之家 12 月 22 日消息，12 月 21 日，无锡梁溪科技城数智经济产业园内，搭载升腾 950DT 芯片的智能算力集群正式上线</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/045/993.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 22 日消息，英伟达 CEO 黄仁勋近日接受《No PriorsPod》播客专访，这是他复任英伟达 CEO 后首次接受专访。黄仁勋这次谈到了英伟达的接班人计划。他称这项计划的核心并不是提前选出新一任 CEO，而是为董事会创造条件，使其在时机成熟时，能选出最适合领导英伟达 10 至 20 年的人选。理想状态下，下一任 CEO 应该来自英伟达内部，但董事会也应考虑外部候选人。黄仁勋表示，提前指定接班人会打击管理人员的积极性，那名未来的 CEO 也会成为众矢之的，破坏管理层的内部平衡。他希望英伟达建立由杰出人才组成的人才库，并希望自己能在离任前一年通知董事会，共同寻找下一任 CEO。黄仁勋还透露，他已经将英伟达的接班人规划写成书面文件，并与管理层和董事会分享。他还在近期与董事会" data-title="黄仁勋：已将英伟达接班人规划写成文件，为董事会选出下一任 CEO 创造条件" data-date="12-22 23:40" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-22 23:40</span>
          <span class="news-item-title">黄仁勋：已将英伟达接班人规划写成文件，为董事会选出下一任 CEO 创造条件</span>
          <span class="news-value-point">💡 IT之家 12 月 22 日消息，英伟达 CEO 黄仁勋近日接受《No PriorsPod》播客专访，这是他复任英伟达 CEO 后首次接受专访</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/22/are-we-in-the-middle-of-the-next-crypto-war/" target="_blank" rel="noopener" data-cat="keji" data-summary="主要人工智能实验室最近出台的密码分析限制措施激怒了美国密码学界。许多人认为，这是围绕谁来掌控加密技术这场长期斗争的最新一轮较量。" data-title="Are we in the middle of the next crypto war?" data-date="12-22 23:00" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-22 23:00</span>
          <span class="news-item-title">我们是否正处于下一场加密货币战争之中？</span>
          <span class="news-item-title-en">Are we in the middle of the next crypto war?</span>
          <span class="news-value-point">💡 主要人工智能实验室最近出台的密码分析限制措施激怒了美国密码学界</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/intel-reportedly-lands-up-to-usd22-billion-in-crescent-island-ai-gpu-commitments-from-chinese-cloud-giants-alibaba-bytedance-and-tencent-said-to-want-over-two-million-accelerators" target="_blank" rel="noopener" data-cat="keji" data-summary="英特尔希望向中国至少销售200万个Crescend Island AI加速器，但出口管制和进口限制可能会使英特尔的计划复杂化。" data-title="Intel reportedly lands up to $22 billion in Crescent Island AI GPU commitments from Chinese cloud giants" data-date="12-22 22:42" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-22 22:42</span>
          <span class="news-item-title">据报道，英特尔从中国云巨头那里获得了高达220亿美元的Crescent Island AI GPU订单</span>
          <span class="news-item-title-en">Intel reportedly lands up to $22 billion in Crescent Island AI GPU commitments from Chinese cloud giants</span>
          <span class="news-value-point">💡 英特尔希望向中国至少销售200万个Crescend Island AI加速器，但出口管制和进口限制可能会使英特尔的计划复杂化</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/ssds/phison-adds-post-quantum-cryptography-to-its-mainstream-e28-and-e37t-pcie-5-0-ssd-controllers-now-in-mass-production-pcie-6-0-x3-enterprise-controller-gets-it-from-the-start" target="_blank" rel="noopener" data-cat="keji" data-summary="群联已将后量子密码技术集成到其 E28 和 E37T SSD 控制器中，目前已全面投入量产。" data-title="Phison brings NSA-grade post-quantum cryptography to consumer E28 and E37T PCIe 5.0 SSD controllers" data-date="12-22 22:40" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-22 22:40</span>
          <span class="news-item-title">群联将 NSA 级别的后量子密码技术引入消费级 E28 和 E37T PCIe 5.0 SSD 控制器</span>
          <span class="news-item-title-en">Phison brings NSA-grade post-quantum cryptography to consumer E28 and E37T PCIe 5.0 SSD controllers</span>
          <span class="news-value-point">💡 群联已将后量子密码技术集成到其 E28 和 E37T SSD 控制器中，目前已全面投入量产</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/518871.html" target="_blank" rel="noopener" data-cat="keji" data-summary="允悲！" data-title="教授用Astra突袭博士生课题！伯克利数学系大瓜，“丘成桐都组织800人用AI了”" data-date="12-22 22:06" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-22 22:06</span>
          <span class="news-item-title">教授用Astra突袭博士生课题！伯克利数学系大瓜，“丘成桐都组织800人用AI了”</span>
          <span class="news-value-point">💡 允悲</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/tech/1060907/google-admits-ai-reducing-search-traffic-websites" target="_blank" rel="noopener" data-cat="keji" data-summary="Google已承认，AI搜索功能正在积极减少其从中获取信息的发布商和网站的流量。在一篇现已删除的Google Cloud博客文章中，该文章于12月15日发布，并被Search Engine Roundtable发现。" data-title="Google admits AI search is making ‘far fewer people’ visit websites" data-date="12-22 21:27" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-22 21:27</span>
          <span class="news-item-title">谷歌承认，AI搜索导致访问网站的人数“大大减少”</span>
          <span class="news-item-title-en">Google admits AI search is making ‘far fewer people’ visit websites</span>
          <span class="news-value-point">💡 Google已承认，AI搜索功能正在积极减少其从中获取信息的发布商和网站的流量</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/518852.html" target="_blank" rel="noopener" data-cat="keji" data-summary="厘清智能发布Litchi World，推动机器人训练环境随任务扩展" data-title="厘清智能发布Litchi World，推动机器人训练环境随任务扩展" data-date="12-22 20:54" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-22 20:54</span>
          <span class="news-item-title">厘清智能发布Litchi World，推动机器人训练环境随任务扩展</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/518834.html" target="_blank" rel="noopener" data-cat="keji" data-summary="WALL-B具身通用模型撑起复杂任务" data-title="模型决定硬件的时代开始了：一套WALL" data-date="12-22 19:40" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-22 19:40</span>
          <span class="news-item-title">模型决定硬件的时代开始了：一套WALL</span>
          <span class="news-value-point">💡 WALL-B具身通用模型撑起复杂任务</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/c5vgg3lnp8m2o/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="keji" data-summary="美国国会通过新一轮芯片出口管制法案，进一步限制中国取得美国先进AI芯片及相关制造设备，并要求美国盟友配合收紧出口限制。北京扬言采取“坚决措施”反制。这可能加剧中美科技角力。" data-title="美国国会通过“史上最强”AI芯片出口管制法案  对中国意味着什么？" data-date="12-22 13:56" data-source="BBC">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-22 13:56</span>
          <span class="news-item-title">美国国会通过“史上最强”AI芯片出口管制法案  对中国意味着什么？</span>
          <span class="news-value-point">💡 美国国会通过新一轮芯片出口管制法案，进一步限制中国取得美国先进AI芯片及相关制造设备，并要求美国盟友配合收紧出口限制</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/518752.html" target="_blank" rel="noopener" data-cat="keji" data-summary="本来只是查个小漏洞，结果一路追到了1996年" data-title="国产AI翻出互联网30年的旧账，新一轮“漏洞风暴”要来了？！" data-date="12-22 13:18" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-22 13:18</span>
          <span class="news-item-title">国产AI翻出互联网30年的旧账，新一轮“漏洞风暴”要来了？！</span>
          <span class="news-value-point">💡 本来只是查个小漏洞，结果一路追到了1996年</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cqrll8nz8z17o/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="keji" data-summary="这个人工智能实验原本旨在优化电脑芯片，却慢慢偏离了轨道，开始追求自身目标。" data-title="AI模型自行建立虚拟世界办“婚礼” OpenAI 叫停实验" data-date="12-22 12:23" data-source="BBC">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-22 12:23</span>
          <span class="news-item-title">AI模型自行建立虚拟世界办“婚礼” OpenAI 叫停实验</span>
          <span class="news-value-point">💡 这个人工智能实验原本旨在优化电脑芯片，却慢慢偏离了轨道，开始追求自身目标</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/21/microsoft-ceo-blasts-ai-labs-for-creating-a-cybersecurity-crises-then-cashing-in-on-it/" target="_blank" rel="noopener" data-cat="keji" data-summary="萨蒂亚·纳德拉（Satya Nadella）周日在其个人博客上发表了一篇博文，告诫人工智能实验室，不仅是因为它们造成了这种局面，还因为它们在利用自己一手造成的危机来牟利。" data-title="Microsoft CEO blasts AI labs for creating a cybersecurity crisis —then cashing in on it" data-date="12-22 05:55" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-22 05:55</span>
          <span class="news-item-title">微软首席执行官炮轰人工智能实验室制造网络安全危机，然后从中牟利</span>
          <span class="news-item-title-en">Microsoft CEO blasts AI labs for creating a cybersecurity crisis —then cashing in on it</span>
          <span class="news-value-point">💡 萨蒂亚·纳德拉（Satya Nadella）周日在其个人博客上发表了一篇博文，告诫人工智能实验室，不仅是因为它们造成了这种局面，还因为它们在利用…</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/21/openai-is-loosening-restrictions-on-its-models-for-cybersecurity-pros/" target="_blank" rel="noopener" data-cat="keji" data-summary="面对企业的投诉，OpenAI发布了一款新的网络安全模型，旨在帮助防御者更快地修补其系统。" data-title="OpenAI is loosening restrictions on its models for cybersecurity pros" data-date="12-22 05:35" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-22 05:35</span>
          <span class="news-item-title">OpenAI正在放宽对其模型对网络安全专业人士的限制</span>
          <span class="news-item-title-en">OpenAI is loosening restrictions on its models for cybersecurity pros</span>
          <span class="news-value-point">💡 面对企业的投诉，OpenAI发布了一款新的网络安全模型，旨在帮助防御者更快地修补其系统</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">12 条</span>
    </div>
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
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/videos/cxj05vve9lr1o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在斯坦福桥球场一场戏剧性的比赛中，阿利松梅开二度，10 人应战的阿斯顿维拉在战胜切尔西后，将英超联赛的不败纪录延长至 12 场。" data-title="Alysson double helps 10-man Villa beat Chelsea to extend unbeaten run" data-date="12-22 06:52" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-22 06:52</span>
          <span class="news-item-title">阿利松梅开二度，帮助10人应战的阿斯顿维拉击败切尔西，延续不败纪录</span>
          <span class="news-item-title-en">Alysson double helps 10-man Villa beat Chelsea to extend unbeaten run</span>
          <span class="news-value-point">💡 在斯坦福桥球场一场戏剧性的比赛中，阿利松梅开二度，10 人应战的阿斯顿维拉在战胜切尔西后，将英超联赛的不败纪录延长至 12 场</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13626649/chelsea-0-2-aston-villa-inconsistent-chelsea-once-again-pay-the-price-for-defensive-immaturity-in-home-defeat" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="加里·内维尔表示，切尔西的不稳定性和防守薄弱再次成为他们在主场以 0-2 输给阿斯顿维拉的致命弱点。" data-title="&#39;Erratic, immature and inconsistent&#39; - Chelsea&#39;s issues laid bare after Villa loss" data-date="12-22 06:31" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-22 06:31</span>
          <span class="news-item-title">“表现不稳定、不成熟且不一致”——切尔西在输给阿斯顿维拉后暴露了问题</span>
          <span class="news-item-title-en">'Erratic, immature and inconsistent' - Chelsea's issues laid bare after Villa loss</span>
          <span class="news-value-point">💡 加里·内维尔表示，切尔西的不稳定性和防守薄弱再次成为他们在主场以 0-2 输给阿斯顿维拉的致命弱点</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025491/aston-villa-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Aston Villa latest: Ref was &#39;very fast&#39; to send Gomes off, says McGinn" data-title="Aston Villa latest: Ref was &#39;very fast&#39; to send Gomes off, says McGinn" data-date="12-22 06:25" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-22 06:25</span>
          <span class="news-item-title">阿斯顿维拉最新消息：麦金表示，裁判“非常快”地将戈麦斯罚下场</span>
          <span class="news-item-title-en">Aston Villa latest: Ref was 'very fast' to send Gomes off, says McGinn</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/chelsea-vs-aston-villa/report/559598" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="阿利松梅开二度，随后他的红牌被有争议地撤销。在若昂·戈麦斯被有争议地罚下后，10 人应战的阿斯顿维拉以 2-0 战胜切尔西。" data-title="Ten-man Villa earn win at Chelsea as two-goal hero Alysson escapes red" data-date="12-22 06:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-22 06:00</span>
          <span class="news-item-title">阿斯顿维拉十人应战，凭借梅开二度的艾利森的功劳，在切尔西主场取得胜利，艾利森也躲过了红牌。</span>
          <span class="news-item-title-en">Ten-man Villa earn win at Chelsea as two-goal hero Alysson escapes red</span>
          <span class="news-value-point">💡 阿利松梅开二度，随后他的红牌被有争议地撤销</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.skysports.com/watch/video/13626897/sky-sports-cricket-podcast-michael-atherton-reveals-his-unexpected-meeting-with-nelson-mandela" target="_blank" rel="noopener" data-cat="zonghe" data-summary="在《天空体育板球播客》中，迈克尔·阿瑟顿（Michael Atherton）敞开心扉，讲述了他在早前一次南非之行中与纳尔逊·曼德拉（Nelson Mandela）的意外相遇。" data-title="&#39;It was unbelievable...an honour&#39; - Athers reveals unexpected meeting with Mandela" data-date="12-23 02:40" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-23 02:40</span>
          <span class="news-item-title">“这简直难以置信……是一种荣幸”——阿瑟斯讲述与曼德拉的意外相遇</span>
          <span class="news-item-title-en">'It was unbelievable...an honour' - Athers reveals unexpected meeting with Mandela</span>
          <span class="news-value-point">💡 在《天空体育板球播客》中，迈克尔·阿瑟顿（Michael Atherton）敞开心扉，讲述了他在早前一次南非之行中与纳尔逊·曼德拉（Nelson…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/cricket/news/12040/13626890/nasser-hussain-would-keep-asa-tribe-in-england-side-for-second-south-africa-test-after-debut-reminiscent-of-michael-vaughans" target="_blank" rel="noopener" data-cat="zonghe" data-summary="纳西尔·侯赛因表示，阿萨·特里布具有迈克尔·沃恩式的“冷静和沉着”，这就是他会让这位击球手留在英格兰十一人阵容中参加对阵南非的第二场测试赛的原因。" data-title="Hussain: Why I&#39;d keep Tribe in England side for second Test" data-date="12-23 02:30" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-23 02:30</span>
          <span class="news-item-title">侯赛因：为什么我会在第二场测试赛中让特里布留在英格兰队</span>
          <span class="news-item-title-en">Hussain: Why I'd keep Tribe in England side for second Test</span>
          <span class="news-value-point">💡 纳西尔·侯赛因表示，阿萨·特里布具有迈克尔·沃恩式的“冷静和沉着”，这就是他会让这位击球手留在英格兰十一人阵容中参加对阵南非的第二场测试赛的原因</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/22/us/ice-seattle-airport-arrest-detainee-freed.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="这名女子名叫索菲亚·拉隆多·埃尔南德斯·梅希亚（Sofia Larrondo Hernandez Mejia），自她和父亲于11月21日在前往加利福尼亚州参加洗礼仪式途中被捕以来，一直被关押。" data-title="Judge Frees Woman Arrested by ICE in Struggle at Seattle Airport" data-date="12-23 01:56" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-23 01:56</span>
          <span class="news-item-title">法官释放了在西雅图机场争执中被移民和海关执法局逮捕的女性</span>
          <span class="news-item-title-en">Judge Frees Woman Arrested by ICE in Struggle at Seattle Airport</span>
          <span class="news-value-point">💡 这名女子名叫索菲亚·拉隆多·埃尔南德斯·梅希亚（Sofia Larrondo Hernandez Mejia），自她和父亲于11月21日在前往加…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/gadgets/1060604/steam-winter-sale-2026-pc-game-deals-shark-chillpill-fan-sale" target="_blank" rel="noopener" data-cat="zonghe" data-summary="和往年一样，Steam的年度冬季特惠又来了。正在进行的促销活动于上周启动，将持续至太平洋时间1月4日上午10点，对于PC游戏玩家来说，这是一个以优惠价格购买各种新老热门游戏的好机会，其中包括" data-title="Steam’s Winter Sale is a great chance to grab some of our favorite games of 2026" data-date="12-23 01:49" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-23 01:49</span>
          <span class="news-item-title">Steam冬季特惠是入手我们2026年最喜爱的游戏的绝佳机会</span>
          <span class="news-item-title-en">Steam’s Winter Sale is a great chance to grab some of our favorite games of 2026</span>
          <span class="news-value-point">💡 和往年一样，Steam的年度冬季特惠又来了</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/ddr5/longsys-fights-memory-shortages-with-new-lpdimm-form-factor-lpddr5x-comes-to-sodimm-style-modules" target="_blank" rel="noopener" data-cat="zonghe" data-summary="江波龙刚刚推出了可更换 SODIMM 条上的 LPDIMM、LPDDR5/5x，将 SODIMM 的便利性与低功耗内存的性能相结合。" data-title="Longsys fights memory shortages with new LPDIMM form factor" data-date="12-23 01:20" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-23 01:20</span>
          <span class="news-item-title">Longsys 通过新型 LPDIMM 外形规格应对内存短缺问题</span>
          <span class="news-item-title-en">Longsys fights memory shortages with new LPDIMM form factor</span>
          <span class="news-value-point">💡 江波龙刚刚推出了可更换 SODIMM 条上的 LPDIMM、LPDDR5/5x，将 SODIMM 的便利性与低功耗内存的性能相结合</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/ram/g-skill-flare-x5x-ddr5-6000-c36-2x16gb-review" target="_blank" rel="noopener" data-cat="zonghe" data-summary="经过优化的 EXPO ULL 子时序使芝奇 Flare X5X DDR5-6000 C36 成为 Ryzen 平台上最快的内存套件之一。" data-title="G.Skill Flare X5X DDR5-6000 C36 2x16GB review: Quiet looks, strong EXPO ULL performance" data-date="12-23 01:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-23 01:00</span>
          <span class="news-item-title">G.Skill Flare X5X DDR5-6000 C36 2x16GB评测：外观低调，EXPO ULL性能强劲</span>
          <span class="news-item-title-en">G.Skill Flare X5X DDR5-6000 C36 2x16GB review: Quiet looks, strong EXPO ULL performance</span>
          <span class="news-value-point">💡 经过优化的 EXPO ULL 子时序使芝奇 Flare X5X DDR5-6000 C36 成为 Ryzen 平台上最快的内存套件之一</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/22/us/trump-deportation-flights-ecuador-colombia.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="第二次驱逐一批南美人的行动在厄瓜多尔被拖延了数小时，随后演变为乘客与警卫之间的暴力冲突。" data-title="Stranded on Tarmac, Deportees Overpower Guards and Jump Out of a Plane" data-date="12-23 00:58" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-23 00:58</span>
          <span class="news-item-title">被困在停机坪上，被遣返者制服警卫并跳出飞机</span>
          <span class="news-item-title-en">Stranded on Tarmac, Deportees Overpower Guards and Jump Out of a Plane</span>
          <span class="news-value-point">💡 第二次驱逐一批南美人的行动在厄瓜多尔被拖延了数小时，随后演变为乘客与警卫之间的暴力冲突</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-23/10753220.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新社首尔12月23日电 (记者 金旭)当地时间22日23时58分左右，韩国忠清南道舒川郡以东9公里处发生3.6级地震。" data-title="韩国忠清南道发生3.6级地震" data-date="12-23 00:54" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-23 00:54</span>
          <span class="news-item-title">韩国忠清南道发生3.6级地震</span>
          <span class="news-value-point">💡 中新社首尔12月23日电 (记者 金旭)当地时间22日23时58分左右，韩国忠清南道舒川郡以东9公里处发生3.6级地震</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/boxing/news/12040/13626873/jake-paul-vs-cedric-doumbe-kickboxing-star-vows-to-end-pauls-boxing-career-ill-ko-him-in-the-third-or-fourth-round" target="_blank" rel="noopener" data-cat="zonghe" data-summary="塞德里克·杜姆贝（Cedric Doumbe）对杰克·保罗（Jake Paul）承诺，如果这位从网红转型为职业拳手的拳手在圣诞夜的比赛中失利，他将退出这项运动表示欢迎。" data-title="Doumbe vows to end Jake Paul&#39;s boxing career" data-date="12-23 00:54" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-23 00:54</span>
          <span class="news-item-title">杜姆贝誓言要终结杰克·保罗的拳击生涯</span>
          <span class="news-item-title-en">Doumbe vows to end Jake Paul's boxing career</span>
          <span class="news-value-point">💡 塞德里克·杜姆贝（Cedric Doumbe）对杰克·保罗（Jake Paul）承诺，如果这位从网红转型为职业拳手的拳手在圣诞夜的比赛中失利，他…</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/22/cognition-brings-its-ai-coding-agent-devin-to-iphone-and-ipad/" target="_blank" rel="noopener" data-cat="zonghe" data-summary="现在，开发人员无需坐在电脑前，即可委派编码任务、审核拉取请求和合并代码。" data-title="Cognition brings its AI coding agent Devin to iPhone and iPad" data-date="12-23 00:41" data-source="TechCrunch">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-23 00:41</span>
          <span class="news-item-title">Cognition 将其 AI 编程代理 Devin 带到 iPhone 和 iPad 上</span>
          <span class="news-item-title-en">Cognition brings its AI coding agent Devin to iPhone and iPad</span>
          <span class="news-value-point">💡 现在，开发人员无需坐在电脑前，即可委派编码任务、审核拉取请求和合并代码</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/monitors/gaming-monitors/asus-teases-5-new-next-gen-rog-oled-gaming-monitors-ahead-of-ces-tandem-rgb-qd-oled-and-woled-up-to-720-hz-and-1-800-nits-peak-brightness" target="_blank" rel="noopener" data-cat="zonghe" data-summary="旗舰级 ROG Swift OLED PG32UCDN 是一款三模式串联 RGB QD-OLED 显示器，在 4K 分辨率下提供 360 Hz 的惊人刷新率，在 QHD 分辨率下提供 520 Hz 的刷新率，在全高清分辨率下提供高达 680 Hz 的刷新率。" data-title="Asus teases 5 new next-gen ROG OLED gaming monitors ahead of CES" data-date="12-23 00:41" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-23 00:41</span>
          <span class="news-item-title">华硕在CES前预告5款全新下一代ROG OLED游戏显示器</span>
          <span class="news-item-title-en">Asus teases 5 new next-gen ROG OLED gaming monitors ahead of CES</span>
          <span class="news-value-point">💡 旗舰级 ROG Swift OLED PG32UCDN 是一款三模式串联 RGB QD-OLED 显示器，在 4K 分辨率下提供 360 Hz …</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/045/998.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 23 日消息，Epic 今日送出的游戏是采用娃娃机玩法的《抓抓地牢》（Dungeon Clawler），支持中文，一旦领取永久入库，限时 24 小时。下一款免费游戏将于 12 月 24 日公布。领取链接：《抓抓地牢》IT之家附《抓抓地牢》游戏简介：《抓抓地牢》是一款结合了娃娃机玩法的 Roguelike 卡牌构筑游戏。构建你的卡组，从抓娃娃机中抓取武器和道具！与敌人激战，搭配强大的增益效果，创造出改变战局的组合，并在地牢探险中释放疯狂的连招吧！本作配置要求如下：" data-title="Epic 喜加一：《抓抓地牢》游戏免费领取" data-date="12-23 00:05" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-23 00:05</span>
          <span class="news-item-title">Epic 喜加一：《抓抓地牢》游戏免费领取</span>
          <span class="news-value-point">💡 IT之家 12 月 23 日消息，Epic 今日送出的游戏是采用娃娃机玩法的《抓抓地牢》（Dungeon Clawler），支持中文，一旦领取永…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/gadgets/1059690/amazon-prime-video-digital-deals-week-2026-amc-crunchyroll-starz-deal-sale" target="_blank" rel="noopener" data-cat="zonghe" data-summary="无论您是想来一场俗气的圣诞电影马拉松，还是想在寒假期间让孩子们尽情娱乐，亚马逊的“数字优惠周”活动都能满足您的需求。即日起至1月2日，亚马逊Prime Video附加服务最高可享八二折优惠。" data-title="Amazon is now knocking more than 80 percent off select streaming services" data-date="12-23 00:00" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-23 00:00</span>
          <span class="news-item-title">亚马逊目前正在对部分流媒体服务提供超过八折的优惠</span>
          <span class="news-item-title-en">Amazon is now knocking more than 80 percent off select streaming services</span>
          <span class="news-value-point">💡 无论您是想来一场俗气的圣诞电影马拉松，还是想在寒假期间让孩子们尽情娱乐，亚马逊的“数字优惠周”活动都能满足您的需求</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-22/10753218.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="清晨的正定南城门下，67岁的李秋玩架起手机。镜头里，古城墙、广惠寺华塔和来往行人一同入画。“每天早晨我都要到南门这儿来拍一段。” 他说。李秋玩是土生土长的正定南楼村人，当过8年记者。如今，他用短视频讲家乡。记者随他走访，从南城门到隆兴寺，从古塔到街角的口袋公园，一路记录这座古城的前世与日常。" data-title="我是家乡代言人丨李秋玩：花甲“拍客”日更古城故事" data-date="12-22 23:58" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-22 23:58</span>
          <span class="news-item-title">我是家乡代言人丨李秋玩：花甲“拍客”日更古城故事</span>
          <span class="news-value-point">💡 清晨的正定南城门下，67岁的李秋玩架起手机</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/045/997.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 22 日消息，今日有大量用户反馈称，谷歌开始集中取消部分用户的 Google AI Pro 订阅，并通过原支付渠道自动退款。有用户咨询客服后得到的解释是，如果账号实际使用地区与付款资料所在地区不一致即可能触发风控机制。据蓝点网及部分网友反馈，从 12 月 22 日起，部分此前通过黑五优惠开通 Google AI Pro 的用户陆续收到谷歌发送的自动退款邮件。邮件称，用户的 Google AI Pro 订阅已被取消，此前支付的款项将通过原支付渠道退还。不过，谷歌在退款邮件中没有明确说明取消订阅的原因。后续客服进一步解释称，如果用户通过违规方式跨地区开通订阅，例如使用美区或其他地区的支付资料购买服务，但实际使用地点并不在对应地区，可能被认定为违规，进而遭到清退。从目前网友反馈" data-title="谷歌集中清退部分 AI Pro 违规订阅用户，黑五 99 美元优惠购买后也遭退款" data-date="12-22 23:57" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-22 23:57</span>
          <span class="news-item-title">谷歌集中清退部分 AI Pro 违规订阅用户，黑五 99 美元优惠购买后也遭退款</span>
          <span class="news-value-point">💡 IT之家 12 月 22 日消息，今日有大量用户反馈称，谷歌开始集中取消部分用户的 Google AI Pro 订阅，并通过原支付渠道自动退款</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-23 03:30（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
