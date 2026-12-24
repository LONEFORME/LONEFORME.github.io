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
      <span>2026-12-24 15:58 抓取更新</span>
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
        <span class="channel-count">55</span>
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
        <span class="channel-count">10</span>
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
  <div class="ov-item"><span class="ov-num">55</span><span class="ov-label">今日动态</span></div>
  <div class="ov-item"><span class="ov-num">8</span><span class="ov-label">独立信源</span></div>
  <div class="ov-item"><span class="ov-num">4</span><span class="ov-label">覆盖频道</span></div>
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×22 · 天空体育×13</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.chinanews.com.cn/gn/2026/12-24/10754123.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京12月24日电 (记者 张素)中国外交部发言人郭嘉昆24日主持例行记者会。" data-title="中国外交部：中俄关系坚持不结盟、不对抗、不针对第三方" data-date="12-24 15:45" data-source="中国新闻网">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
        <span class="hero-featured-date">🕒 12-24 15:45</span>
      </div>
      <h2 class="hero-featured-title">中国外交部：中俄关系坚持不结盟、不对抗、不针对第三方</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.chinanews.com.cn/gn/2026/12-24/10754120.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="中新网北京12月24日电 (记者 张素)中国外交部发言人郭嘉昆24日主持例行记者会。会上，有记者就美国媒体报道在伊朗无人机中发现的芯片据称是通过中国和东南亚的中间商供应一事提问。" data-title="报道称在伊朗无人机中发现的芯片与中国有关 中方：反对没有根据的恶意关联" data-date="12-24 15:40" data-source="中国新闻网">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
      </div>
      <p class="hero-sub-title">报道称在伊朗无人机中发现的芯片与中国有关 中方：反对没有根据的恶意关联</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/football/news/12040/13626883/sky-sports-big-quiz-of-the-year-test-your-2026-knowledge-and-see-how-much-you-can-remember" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="又一年的体育赛事即将落下帷幕，是时候通过天空体育的年度大考来检验您对2026年体育盛事的记忆了！" data-title="Sky Sports&#39; big quiz of the year: How much can you remember from 2026?" data-date="12-24 15:00" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">Sky Sports年度大猜谜：您对2026年能记得多少？</p>
    </a>
    <a class="hero-sub-card" href="https://www.ithome.com/1/046/940.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 24 日消息，华为 nova 17 View 已于今日 12:08 开启预订。这也是华为旗下第三款阔直板手机。IT之家注意到，目前这款新机已现身官网，披露了部分配置信息。页面显示，其将提供红、黑、白三色。其中，白色命名为零度白（其他配色暂不可选择）。nova 17 View 还会提供 12GB+512GB 版本（其他规格暂未显示）。华为 nova 17 View 官图如下：消息称华为 nova 17 系列有“三杯”：标准版和超能版搭载麒麟 9010S 处理器，而 nova 17 View 阔直板手机疑似会首发麒麟 9015S 处理器，并有望采用三摄 + 长焦方案。关于该系列新机的具体的配置信息，华为官方暂未公布。IT之家将保持关注，并在第一时间带来新机最新情报。" data-title="华为 nova 17 View 现身官网：红黑白三色，提供 12GB+512GB 版本可选" data-date="12-24 15:35" data-source="IT之家">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-cn">🇨🇳 IT之家</span>
      </div>
      <p class="hero-sub-title">华为 nova 17 View 现身官网：红黑白三色，提供 12GB+512GB 版本可选</p>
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
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-24/10754123.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京12月24日电 (记者 张素)中国外交部发言人郭嘉昆24日主持例行记者会。" data-title="中国外交部：中俄关系坚持不结盟、不对抗、不针对第三方" data-date="12-24 15:45" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-24 15:45</span>
          <span class="news-item-title">中国外交部：中俄关系坚持不结盟、不对抗、不针对第三方</span>
          <span class="news-value-point">💡 中新网北京12月24日电 (记者 张素)中国外交部发言人郭嘉昆24日主持例行记者会</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-24/10754121.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="76年前的今天" data-title="请记住，“平安夜”是这么来的！" data-date="12-24 15:41" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-24 15:41</span>
          <span class="news-item-title">请记住，“平安夜”是这么来的！</span>
          <span class="news-value-point">💡 76年前的今天</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-24/10754118.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="全国人大常委会法制工作委员会今天举行记者会，会上介绍，十四届全国人大常委会第七十七次委员长会议决定，十四届全国人大常委会第二十六次会议于12月28日至31日在北京举行。" data-title="十四届全国人大常委会第二十六次会议于12月28日至31日在北京举行" data-date="12-24 15:39" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-24 15:39</span>
          <span class="news-item-title">十四届全国人大常委会第二十六次会议于12月28日至31日在北京举行</span>
          <span class="news-value-point">💡 全国人大常委会法制工作委员会今天举行记者会，会上介绍，十四届全国人大常委会第七十七次委员长会议决定，十四届全国人大常委会第二十六次会议于12月2…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-24/10754117.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="今天，国务院新闻办举行国务院政策例行吹风会，介绍2026年版国家医保药品目录有关情况。基本医疗和工伤保险药品目录新增107种药品，其中51个是一类创新药。新版医保药品目录总数达到3331种。" data-title="2026年版医保药品目录总数达到3331种" data-date="12-24 15:38" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-24 15:38</span>
          <span class="news-item-title">2026年版医保药品目录总数达到3331种</span>
          <span class="news-value-point">💡 今天，国务院新闻办举行国务院政策例行吹风会，介绍2026年版国家医保药品目录有关情况</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-24/10754115.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京12月24日电(记者 张素 李晓喻)中国外交部发言人郭嘉昆24日主持例行记者会。有记者提问：近年来，中国同老挝、越南等周边国家的互联互通合作接连取得重要进展，为各领域务实合作提供了新的支撑。未来中方是否将继续加大对相关领域的投入？" data-title="中国同周边国家互联互通合作接连取得重要进展 外交部回应" data-date="12-24 15:37" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-24 15:37</span>
          <span class="news-item-title">中国同周边国家互联互通合作接连取得重要进展 外交部回应</span>
          <span class="news-value-point">💡 中新网北京12月24日电(记者 张素 李晓喻)中国外交部发言人郭嘉昆24日主持例行记者会</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-24/10754114.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="新药好药纳入目录后，只有患者用得上、报得了，才能说明目录真正落地。在今天国务院新闻办举行的国务院政策例行吹风会上，国家医保局介绍，各地将医保目录药品配备情况纳入定点医疗机构协议管理。今年1—11月，协议期内共有460种谈判药品，医保基金支付金额达1321亿元，同比增长21%。" data-title="今年1—11月 协议期内谈判药报销达2.5亿人次" data-date="12-24 15:37" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-24 15:37</span>
          <span class="news-item-title">今年1—11月 协议期内谈判药报销达2.5亿人次</span>
          <span class="news-value-point">💡 新药好药纳入目录后，只有患者用得上、报得了，才能说明目录真正落地</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-24/10754082.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月24日电 综合外媒报道，塞尔维亚代总统丘皮奇23日提名塞国家银行前行长德扬·绍什基奇为总理候选人。" data-title="绍什基奇被提名为塞尔维亚总理候选人" data-date="12-24 15:07" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-24 15:07</span>
          <span class="news-item-title">绍什基奇被提名为塞尔维亚总理候选人</span>
          <span class="news-value-point">💡 中新网12月24日电 综合外媒报道，塞尔维亚代总统丘皮奇23日提名塞国家银行前行长德扬·绍什基奇为总理候选人</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-24/10754076.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月24日电 据韩联社报道，韩国前总统尹锡悦涉嫌违法接受民调服务案24日迎来终审宣判，尹锡悦被判无罪。" data-title="尹锡悦涉嫌违法接受民调服务案终审被判无罪" data-date="12-24 14:45" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-24 14:45</span>
          <span class="news-item-title">尹锡悦涉嫌违法接受民调服务案终审被判无罪</span>
          <span class="news-value-point">💡 中新网12月24日电 据韩联社报道，韩国前总统尹锡悦涉嫌违法接受民调服务案24日迎来终审宣判，尹锡悦被判无罪</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-24/10754047.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京12月24日电 题：西藏偏远又封闭？巴基斯坦记者：假消息！" data-title="西藏偏远又封闭？巴基斯坦记者：假消息！｜新闻会客厅" data-date="12-24 14:40" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-24 14:40</span>
          <span class="news-item-title">西藏偏远又封闭？巴基斯坦记者：假消息！｜新闻会客厅</span>
          <span class="news-value-point">💡 中新网北京12月24日电 题：西藏偏远又封闭</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-24/10754039.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月24日电 萨那消息：也门政府军当地时间23日通报称，在该国西南部塔伊兹省击退也门胡塞武装多轮进攻。随着本月以来当地战事升级，也门政府23日呼吁联合国安理会紧急介入，推动解除胡塞武装对该省城市的封锁。" data-title="也门政府军与胡塞武装在塔伊兹省持续激战" data-date="12-24 14:40" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-24 14:40</span>
          <span class="news-item-title">也门政府军与胡塞武装在塔伊兹省持续激战</span>
          <span class="news-value-point">💡 中新社北京12月24日电 萨那消息：也门政府军当地时间23日通报称，在该国西南部塔伊兹省击退也门胡塞武装多轮进攻</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-24/10754058.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网首尔12月24日电 (记者 金旭)近日，中国驻首尔旅游办事处委托韩国盖洛普调查研究所，就赴华旅游对韩国消费者开展调查。调查显示，在近三年曾赴华旅游的受访者中，75%对最近一次赴华旅行感到满意，超过八成愿意在未来一年再次赴华旅游。" data-title="最新调查显示：超七成韩国赴华游客对中国旅游表示满意" data-date="12-24 14:21" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-24 14:21</span>
          <span class="news-item-title">最新调查显示：超七成韩国赴华游客对中国旅游表示满意</span>
          <span class="news-value-point">💡 中新网首尔12月24日电 (记者 金旭)近日，中国驻首尔旅游办事处委托韩国盖洛普调查研究所，就赴华旅游对韩国消费者开展调查</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-24/10754062.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月24日电 综合报道，美国总统特朗普当地时间23日在社交媒体上发文称，俄罗斯与乌克兰之间的圣诞停火已生效，期待俄乌双方全面履行停火承诺。" data-title="特朗普：俄乌圣诞停火已生效 期待双方全面履行承诺" data-date="12-24 14:15" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-24 14:15</span>
          <span class="news-item-title">特朗普：俄乌圣诞停火已生效 期待双方全面履行承诺</span>
          <span class="news-value-point">💡 中新网12月24日电 综合报道，美国总统特朗普当地时间23日在社交媒体上发文称，俄罗斯与乌克兰之间的圣诞停火已生效，期待俄乌双方全面履行停火承诺</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-24/10754044.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月24日电 据朝中社24日报道，朝鲜外务省日前发布备忘录，揭露日本自战败以来借国际形势变化不断将军事安全政策向攻击型转变、逐步摆脱战败国政治军事束缚、加速转向战争国家的罪行，以及日本新军国主义的危险性。" data-title="朝鲜发布备忘录 揭批日本加速转向战争国家罪行" data-date="12-24 13:38" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-24 13:38</span>
          <span class="news-item-title">朝鲜发布备忘录 揭批日本加速转向战争国家罪行</span>
          <span class="news-value-point">💡 中新网12月24日电 据朝中社24日报道，朝鲜外务省日前发布备忘录，揭露日本自战败以来借国际形势变化不断将军事安全政策向攻击型转变、逐步摆脱战败…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-24/10754043.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月24日电 据日本共同社报道， 关于日美两国政府达成实质性协议的2027年度起5年间的驻日美军驻留经费，日方承担部分于23日曝光。在建造“驻日美军新司令部办公楼”相关费用上，列入了2250亿日元。" data-title="日媒：美军驻留经费日方负担全貌曝光 总额约1.66万亿日元" data-date="12-24 13:38" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-24 13:38</span>
          <span class="news-item-title">日媒：美军驻留经费日方负担全貌曝光 总额约1.66万亿日元</span>
          <span class="news-value-point">💡 中新网12月24日电 据日本共同社报道， 关于日美两国政府达成实质性协议的2027年度起5年间的驻日美军驻留经费，日方承担部分于23日曝光</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/23/us/clint-eastwood-carmel-california.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="伊斯特伍德先生于周二去世，享年96岁。他曾隐居于加利福尼亚州卡梅尔，在那里他曾担任市长，当地人只称他为克林特。" data-title="Clint Eastwood Found Paradise in Carmel, a Town Far From Hollywood" data-date="12-24 10:34" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-24 10:34</span>
          <span class="news-item-title">克林特·伊斯特伍德在远离好莱坞的卡梅尔小镇找到了天堂</span>
          <span class="news-item-title-en">Clint Eastwood Found Paradise in Carmel, a Town Far From Hollywood</span>
          <span class="news-value-point">💡 伊斯特伍德先生于周二去世，享年96岁</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-24/10754120.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="中新网北京12月24日电 (记者 张素)中国外交部发言人郭嘉昆24日主持例行记者会。会上，有记者就美国媒体报道在伊朗无人机中发现的芯片据称是通过中国和东南亚的中间商供应一事提问。" data-title="报道称在伊朗无人机中发现的芯片与中国有关 中方：反对没有根据的恶意关联" data-date="12-24 15:40" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-24 15:40</span>
          <span class="news-item-title">报道称在伊朗无人机中发现的芯片与中国有关 中方：反对没有根据的恶意关联</span>
          <span class="news-value-point">💡 中新网北京12月24日电 (记者 张素)中国外交部发言人郭嘉昆24日主持例行记者会</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-24/10754113.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="中新网北京12月24日电 (记者 张素)中国外交部发言人郭嘉昆24日主持例行记者会。会上，有记者就中方是否希望美国总统特朗普否决针对先进人工智能(AI)芯片及设备的新出口管制法案一事进行提问。" data-title="是否希望美国总统特朗普否决AI芯片法案？中国外交部回应" data-date="12-24 15:36" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-24 15:36</span>
          <span class="news-item-title">是否希望美国总统特朗普否决AI芯片法案？中国外交部回应</span>
          <span class="news-value-point">💡 中新网北京12月24日电 (记者 张素)中国外交部发言人郭嘉昆24日主持例行记者会</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/046/937.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 24 日消息，据《财富》杂志昨天报道，OpenAI 已在谋划其首款硬件设备的销售渠道，让消费者能够在这款产品上市后，前往最适合的场所上手体验。据 OpenAI 近期发布的招聘信息，OpenAI 除了通过第三方经销商销售设备，还计划开设自营零售体验空间，让消费者能够上手体验、购买硬件产品，并自行控制商品的陈列展示体验，清晰传达产品设计理念。零售策略是这款产品上市计划的重要部分，甚至可能决定这款新型设备的成败。该产品预计于 2027 年推出，由苹果前设计主管乔纳森 · 艾维（IT之家注：Jony Ive）领衔的团队负责设计。结合此前传闻，OpenAI 的这款设备可能是一款甜甜圈造型的无屏智能音箱。彭博社早些时候报道称，该设备将采用便携式设计，还带有能移动的机械结构。同时，Op" data-title="OpenAI 计划开设自营体验空间，展示、销售神秘硬件设备" data-date="12-24 15:28" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-24 15:28</span>
          <span class="news-item-title">OpenAI 计划开设自营体验空间，展示、销售神秘硬件设备</span>
          <span class="news-value-point">💡 IT之家 12 月 24 日消息，据《财富》杂志昨天报道，OpenAI 已在谋划其首款硬件设备的销售渠道，让消费者能够在这款产品上市后，前往最适…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/046/936.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 24 日消息，《加州邮报》于 12 月 21 日发布博文，报道称 OpenAI 首席执行官萨姆 · 奥尔特曼（Sam Altman）被曝已斥资至少 3,000 万美元（IT之家注：现汇率约合 2.01 亿元人民币），购买、翻新并加固其位于纳帕谷的庄园，其中包括疑似防辐射掩体的“末日庇护所”。该庄园位于葡萄酒之乡绿谷牧场（Green Valley Ranch），奥尔特曼于 2020 年年底以 1,570 万美元（现汇率约合 1.05 亿元人民币）购入。据房产信息，庄园原有 5 栋住宅、14 间卧室，还有葡萄园、牛牧场、湖泊和百年橡树等。纳帕县建筑许可证显示，自 2023 年 6 月以来，已申报的施工金额超过 1,400 万美元（现汇率约合 9,396 万元人民币）。其中包括" data-title="曝 OpenAI 奥尔特曼砸 3000 万美元打造“末日豪华庇护所”" data-date="12-24 15:27" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-24 15:27</span>
          <span class="news-item-title">曝 OpenAI 奥尔特曼砸 3000 万美元打造“末日豪华庇护所”</span>
          <span class="news-value-point">💡 IT之家 12 月 24 日消息，《加州邮报》于 12 月 21 日发布博文，报道称 OpenAI 首席执行官萨姆 · 奥尔特曼（Sam Alt…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/23/business/economy/us-china-trade-truce-extended.html" target="_blank" rel="noopener" data-cat="keji" data-summary="两国同意将期限延长六个月，从而缓解了人们对中国可能因美国对芯片实施新限制而采取报复措施的担忧。" data-title="U.S. and China Extend Trade Truce to July" data-date="12-24 14:37" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-24 14:37</span>
          <span class="news-item-title">中美将贸易休战期延长至7月</span>
          <span class="news-item-title-en">U.S. and China Extend Trade Truce to July</span>
          <span class="news-value-point">💡 两国同意将期限延长六个月，从而缓解了人们对中国可能因美国对芯片实施新限制而采取报复措施的担忧</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/519165.html" target="_blank" rel="noopener" data-cat="keji" data-summary="AI办公四强浮出水面。" data-title="接盘你的年终汇报！WPS的这个AI“狠角色”，替打工人扛下所有" data-date="12-24 12:46" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-24 12:46</span>
          <span class="news-item-title">接盘你的年终汇报！WPS的这个AI“狠角色”，替打工人扛下所有</span>
          <span class="news-value-point">💡 AI办公四强浮出水面</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/519077.html" target="_blank" rel="noopener" data-cat="keji" data-summary="通用AI的工业化改造" data-title="告别文档苦力！智能体接手用例编写，工程师回归实车测试" data-date="12-24 12:05" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-24 12:05</span>
          <span class="news-item-title">告别文档苦力！智能体接手用例编写，工程师回归实车测试</span>
          <span class="news-value-point">💡 通用AI的工业化改造</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cq999rnd4j7eo/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="keji" data-summary="美国与中国同意延长贸易休战半年至明年7月，暂避关税升级。白宫同时权衡国会芯片出口限制法案。中国扬言反制美国国会最新芯片禁令" data-title="美中同意贸易休战期再延六个月" data-date="12-24 11:45" data-source="BBC">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-24 11:45</span>
          <span class="news-item-title">美中同意贸易休战期再延六个月</span>
          <span class="news-value-point">💡 美国与中国同意延长贸易休战半年至明年7月，暂避关税升级</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/c6799npy208ro/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="keji" data-summary="专家警告，现有的漏洞和海关执法面临的挑战，将削弱美国限制向中国销售芯片的努力。" data-title="美国“史上最强”AI芯片出口管制法案在东南亚的三个“不可能”" data-date="12-24 08:19" data-source="BBC">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-24 08:19</span>
          <span class="news-item-title">美国“史上最强”AI芯片出口管制法案在东南亚的三个“不可能”</span>
          <span class="news-value-point">💡 专家警告，现有的漏洞和海关执法面临的挑战，将削弱美国限制向中国销售芯片的努力</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/23/inside-anthropic-ai-agents-run-the-show-and-humans-try-to-catch-up/" target="_blank" rel="noopener" data-cat="keji" data-summary="据员工以及来自嵌入Frontier实验室的独立研究人员的两份新报告称，Anthropic是首家上市的人工智能公司，由数万名代理人运营，而人类正竭力追赶。" data-title="Inside Anthropic, AI agents run the show and humans try to catch up" data-date="12-24 02:51" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-24 02:51</span>
          <span class="news-item-title">在Anthropic内部，AI代理主导一切，人类则努力跟上步伐</span>
          <span class="news-item-title-en">Inside Anthropic, AI agents run the show and humans try to catch up</span>
          <span class="news-value-point">💡 据员工以及来自嵌入Frontier实验室的独立研究人员的两份新报告称，Anthropic是首家上市的人工智能公司，由数万名代理人运营，而人类正竭…</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/23/palo-alto-networks-to-acquire-terra-security-to-tackle-ai-security-threats/" target="_blank" rel="noopener" data-cat="keji" data-summary="Palo Alto Networks表示，此次收购将帮助各组织在人工智能攻击者利用安全漏洞之前修补这些漏洞。" data-title="Palo Alto Networks to acquire Terra Security to tackle AI security threats" data-date="12-24 02:12" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-24 02:12</span>
          <span class="news-item-title">Palo Alto Networks将收购Terra Security，以应对人工智能安全威胁</span>
          <span class="news-item-title-en">Palo Alto Networks to acquire Terra Security to tackle AI security threats</span>
          <span class="news-value-point">💡 Palo Alto Networks表示，此次收购将帮助各组织在人工智能攻击者利用安全漏洞之前修补这些漏洞</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/gpu-drivers/nvidia-app-reportedly-rewrites-one-5-3mb-file-about-30-000-times-after-a-single-screenshot-windows-logged-nearly-7-terabytes-of-overlay-writes-in-seven-weeks" target="_blank" rel="noopener" data-cat="keji" data-summary="据报道，Nvidia App的叠加层存在一个漏洞，导致其在用户截取一张屏幕截图后，重新为用户的整个截屏图库编制索引。" data-title="Nvidia App reportedly rewrites one 5.3MB file about 30,000 times after a single screenshot — Windows logged nearly 7 terabytes of overlay writes in seven weeks" data-date="12-24 01:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-24 01:00</span>
          <span class="news-item-title">据报道，Nvidia App在截取一张屏幕截图后，会将一个5.3MB的文件重写约30,000次——Windows在七周内记录了近7TB的覆盖写入。</span>
          <span class="news-item-title-en">Nvidia App reportedly rewrites one 5.3MB file about 30,000 times after a single screenshot — Windows logged nearly 7 terabytes of overlay writes in seven weeks</span>
          <span class="news-value-point">💡 据报道，Nvidia App的叠加层存在一个漏洞，导致其在用户截取一张屏幕截图后，重新为用户的整个截屏图库编制索引</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/23/cloudflare-reports-3000-jump-in-cyberattack-response-calls-in-december-as-ai-hacking-takes-off/" target="_blank" rel="noopener" data-cat="keji" data-summary="由人工智能驱动的黑客工具正使攻击者（包括民族国家）能够加快其攻击行动，并利用被忽视的安全漏洞。" data-title="Cloudflare reports 3,000% jump in cyberattack response calls in December as AI hacking takes off" data-date="12-24 00:43" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-24 00:43</span>
          <span class="news-item-title">Cloudflare报告称，随着人工智能黑客攻击的兴起，12月份的网络攻击响应呼叫量激增3000%</span>
          <span class="news-item-title-en">Cloudflare reports 3,000% jump in cyberattack response calls in December as AI hacking takes off</span>
          <span class="news-value-point">💡 由人工智能驱动的黑客工具正使攻击者（包括民族国家）能够加快其攻击行动，并利用被忽视的安全漏洞</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/policy/chinese-firms-signed-deals-for-over-usd512-million-of-restricted-nvidia-chips-from-2023-to-2026-public-stock-exchange-filings-reveal-continued-demand-for-ai-chips-despite-export-controls" target="_blank" rel="noopener" data-cat="keji" data-summary="对公开文件的调查显示，2023年至2026年期间，中国公司订购了价值数百万美元的Nvidia人工智能芯片。" data-title="Chinese firms signed deals for over $512 million of restricted Nvidia chips from 2023 to 2026" data-date="12-24 00:40" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-24 00:40</span>
          <span class="news-item-title">2023年至2026年，中国企业签署了价值超过5.12亿美元的受限英伟达芯片的交易</span>
          <span class="news-item-title-en">Chinese firms signed deals for over $512 million of restricted Nvidia chips from 2023 to 2026</span>
          <span class="news-value-point">💡 对公开文件的调查显示，2023年至2026年期间，中国公司订购了价值数百万美元的Nvidia人工智能芯片</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/046/607.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 24 日消息，腾讯 QClaw 微信远程办公 AI 助手 QClaw 今日 00:00 正式停止运营。根据安排，除数据备份与迁移功能外，其他功能都会停止使用。IT之家注：QClaw 由腾讯电脑管家团队基于 OpenClaw 打造，今年 3 月开启内测；可微信远程整理文件、执行复杂任务、无需编程基础，适配办公/ 创作/ 开发等多场景。今年 7 月，有报道称腾讯发布内部组织调整通知，腾讯 QClaw 产品中心相关业务和部分团队，将调整至云产品六部，而云产品六部则是腾讯另一款 AI 办公智能体 WorkBuddy 产品所属部门。腾讯官方在 9 月 24 日发布公告，宣布自公告之日起，停止新用户注册，停止订阅服务购买与续费。停止运营前，已注册用户、已购买订阅服务的用户均仍可正常使" data-title="腾讯版“龙虾”退场，QClaw 微信远程办公 AI 助手今日停运" data-date="12-24 00:25" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-24 00:25</span>
          <span class="news-item-title">腾讯版“龙虾”退场，QClaw 微信远程办公 AI 助手今日停运</span>
          <span class="news-value-point">💡 IT之家 12 月 24 日消息，腾讯 QClaw 微信远程办公 AI 助手 QClaw 今日 00:00 正式停止运营</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">10 条</span>
    </div>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13626883/sky-sports-big-quiz-of-the-year-test-your-2026-knowledge-and-see-how-much-you-can-remember" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="又一年的体育赛事即将落下帷幕，是时候通过天空体育的年度大考来检验您对2026年体育盛事的记忆了！" data-title="Sky Sports&#39; big quiz of the year: How much can you remember from 2026?" data-date="12-24 15:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-24 15:00</span>
          <span class="news-item-title">Sky Sports年度大猜谜：您对2026年能记得多少？</span>
          <span class="news-item-title-en">Sky Sports' big quiz of the year: How much can you remember from 2026?</span>
          <span class="news-value-point">💡 又一年的体育赛事即将落下帷幕，是时候通过天空体育的年度大考来检验您对2026年体育盛事的记忆了</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13624988/sky-sports-football-christmas-quiz-test-your-knowledge-on-premier-league-transfers-world-cup-and-more-from-2026" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="节日季即将到来，但您对过去12个月的足球记忆还有多少？" data-title="Take the Sky Sports football Christmas quiz!" data-date="12-24 15:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-24 15:00</span>
          <span class="news-item-title">参加天空体育足球圣诞节有奖问答！</span>
          <span class="news-item-title-en">Take the Sky Sports football Christmas quiz!</span>
          <span class="news-value-point">💡 节日季即将到来，但您对过去12个月的足球记忆还有多少</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13624988/sky-sports-football-christmas-quiz-test-your-knowledge-on-premier-league-transfers-world-cup-and-more-from-2026" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="节日季即将到来，但您对过去12个月的足球记忆还有多少？" data-title="Take the Sky Sports football Christmas quiz!" data-date="12-24 15:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-24 15:00</span>
          <span class="news-item-title">参加天空体育足球圣诞节有奖问答！</span>
          <span class="news-item-title-en">Take the Sky Sports football Christmas quiz!</span>
          <span class="news-value-point">💡 节日季即将到来，但您对过去12个月的足球记忆还有多少</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13197324/premier-league-team-news-injury-latest-suspensions-previews-and-fantasy-football-live-updates" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="VOTE: Best Premier League goal of 2026" data-title="VOTE: Best Premier League goal of 2026" data-date="12-24 00:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-24 00:00</span>
          <span class="news-item-title">投票：2026年英超最佳进球</span>
          <span class="news-item-title-en">VOTE: Best Premier League goal of 2026</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025501/liverpool-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Liverpool latest: Iraola says Ngumoha not unsettled by Bayern interest" data-title="Liverpool latest: Iraola says Ngumoha not unsettled by Bayern interest" data-date="12-23 22:55" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-23 22:55</span>
          <span class="news-item-title">利物浦最新消息：伊拉奥拉表示恩古莫哈并未因拜仁的兴趣而心烦意乱</span>
          <span class="news-item-title-en">Liverpool latest: Iraola says Ngumoha not unsettled by Bayern interest</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13025501/liverpool-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Liverpool latest: Iraola says Ngumoha not unsettled by Bayern interest" data-title="Liverpool latest: Iraola says Ngumoha not unsettled by Bayern interest" data-date="12-23 22:55" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-23 22:55</span>
          <span class="news-item-title">利物浦最新消息：伊拉奥拉表示恩古莫哈并未因拜仁的兴趣而心烦意乱</span>
          <span class="news-item-title-en">Liverpool latest: Iraola says Ngumoha not unsettled by Bayern interest</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025486/arsenal-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Arsenal latest: Could Saka return this weekend?" data-title="Arsenal latest: Could Saka return this weekend?" data-date="12-23 20:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-23 20:00</span>
          <span class="news-item-title">阿森纳最新消息：萨卡本周末能否回归？</span>
          <span class="news-item-title-en">Arsenal latest: Could Saka return this weekend?</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13627042/man-citys-nico-oreilly-agrees-contract-extension-as-appeal-verdict-looms-in-case-against-premier-league" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="自俱乐部被认定违反英超联赛超过100条财务规则以来，尼科·奥莱利已成为首位同意续签新合同的曼城球员。" data-title="O&#39;Reilly agrees contract extension as Man City appeal verdict looms" data-date="12-23 18:44" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-23 18:44</span>
          <span class="news-item-title">随着曼城对判决提出上诉，奥莱利同意延长合同</span>
          <span class="news-item-title-en">O'Reilly agrees contract extension as Man City appeal verdict looms</span>
          <span class="news-value-point">💡 自俱乐部被认定违反英超联赛超过100条财务规则以来，尼科·奥莱利已成为首位同意续签新合同的曼城球员</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13627042/man-citys-nico-oreilly-agrees-contract-extension-as-appeal-verdict-looms-in-case-against-premier-league" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="自俱乐部被认定违反英超联赛超过100条财务规则以来，尼科·奥莱利已成为首位同意续签新合同的曼城球员。" data-title="O&#39;Reilly agrees contract extension as Man City appeal verdict looms" data-date="12-23 18:44" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-23 18:44</span>
          <span class="news-item-title">随着曼城对判决提出上诉，奥莱利同意延长合同</span>
          <span class="news-item-title-en">O'Reilly agrees contract extension as Man City appeal verdict looms</span>
          <span class="news-value-point">💡 自俱乐部被认定违反英超联赛超过100条财务规则以来，尼科·奥莱利已成为首位同意续签新合同的曼城球员</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025499/man-city-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Man City latest: Maresca defends Donnarumma again after error against Hull" data-title="Man City latest: Maresca defends Donnarumma again after error against Hull" data-date="12-23 18:15" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-23 18:15</span>
          <span class="news-item-title">曼城最新消息：马雷斯卡在多纳鲁马对阵赫尔城时犯错后再次为他辩护</span>
          <span class="news-item-title-en">Man City latest: Maresca defends Donnarumma again after error against Hull</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.ithome.com/1/046/940.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 24 日消息，华为 nova 17 View 已于今日 12:08 开启预订。这也是华为旗下第三款阔直板手机。IT之家注意到，目前这款新机已现身官网，披露了部分配置信息。页面显示，其将提供红、黑、白三色。其中，白色命名为零度白（其他配色暂不可选择）。nova 17 View 还会提供 12GB+512GB 版本（其他规格暂未显示）。华为 nova 17 View 官图如下：消息称华为 nova 17 系列有“三杯”：标准版和超能版搭载麒麟 9010S 处理器，而 nova 17 View 阔直板手机疑似会首发麒麟 9015S 处理器，并有望采用三摄 + 长焦方案。关于该系列新机的具体的配置信息，华为官方暂未公布。IT之家将保持关注，并在第一时间带来新机最新情报。" data-title="华为 nova 17 View 现身官网：红黑白三色，提供 12GB+512GB 版本可选" data-date="12-24 15:35" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-24 15:35</span>
          <span class="news-item-title">华为 nova 17 View 现身官网：红黑白三色，提供 12GB+512GB 版本可选</span>
          <span class="news-value-point">💡 IT之家 12 月 24 日消息，华为 nova 17 View 已于今日 12:08 开启预订</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/046/939.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 24 日消息，瓦尔基里 (Valkyrie) 现已在电商平台上架 VK M7 PRO 鼠标。这一款式的主按键支持环诺单刀双掷 (SPDT) 机械微动、隧道磁阻 (TMR) 传感器两种触发方式，其中后者支持 10 档行程可调。VK M7 PRO 采用复合碳纤维材质，模具两侧收腰，中部平缓饱满，面向抓握与趴握姿势；三维 125×64.5×42 (mm)，质量 60±3g。其基于 Nordic nRF54L 主控、原相 PAW3955 光学传感器，配套 TTC 金轮 2M 滚轮编码器，搭载 300mAh 可替换电池模块（办公预设下单体续航 170hr），随附信号传输 + 信息显示 + 电池充电三功能接收器。瓦尔基里 VK M7 PRO 鼠标将于 2026 年 12 月 26 日" data-title="瓦尔基里 VK M7 PRO 鼠标上架：机械微动-TMR 传感器双触发，26 日首发价 389 元" data-date="12-24 15:35" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-24 15:35</span>
          <span class="news-item-title">瓦尔基里 VK M7 PRO 鼠标上架：机械微动-TMR 传感器双触发，26 日首发价 389 元</span>
          <span class="news-value-point">💡 IT之家 12 月 24 日消息，瓦尔基里 (Valkyrie) 现已在电商平台上架 VK M7 PRO 鼠标</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/046/938.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 24 日消息，博主 @数码闲聊站 今日爆料，某厂 Turbo 新机搭载同档唯一 2K 超大屏，内置超万级大电池 + 百瓦快充，后置 2 亿大底主摄，拥有旗舰性能。该博主补充道：“新机卡在了新一波涨价潮中，成本感觉压不住，价位段大概率会上探 4K 档，冲高预警”。结合该博主此前的爆料习惯，预计新机为小米 REDMI Turbo 6 系列。此前爆料显示，某子系 7 英寸新机搭载 7 英寸 2K 超高刷大屏，搭载“天玑 9 次次旗舰芯增强版”处理器，内置百瓦万级大电池，支持 3D 超声波指纹、金属中框、满级防水，工程机提供 8GB/12GB/16GB 版本，顶配为 16+512GB 版本。外观方面，新机提供黑 / 白 / 蓝 / 红配色，采用简约风设计。当时，这款新机被认为是小" data-title="消息称某厂 Turbo 新机搭载同档唯一 2K 超大屏、价格或上探 4K 档，预计为小米 REDMI Turbo 6 系列" data-date="12-24 15:32" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-24 15:32</span>
          <span class="news-item-title">消息称某厂 Turbo 新机搭载同档唯一 2K 超大屏、价格或上探 4K 档，预计为小米 REDMI Turbo 6 系列</span>
          <span class="news-value-point">💡 IT之家 12 月 24 日消息，博主 @数码闲聊站 今日爆料，某厂 Turbo 新机搭载同档唯一 2K 超大屏，内置超万级大电池 + 百瓦快充…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/golf/news/12040/13627176/wtgl-yana-wilson-delivers-another-clutch-putt-as-new-york-win-the-inaugural-title-with-victory-over-motor-city" target="_blank" rel="noopener" data-cat="zonghe" data-summary="周三晚，雅娜·威尔逊（Yana Wilson）再次打出关键一杆，帮助纽约队以7-3的比分战胜底特律队，夺得首届WTGL冠军。" data-title="Wilson clutch again to lead New York to first WTGL title over Motor City" data-date="12-24 15:30" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-24 15:30</span>
          <span class="news-item-title">Wilson 再度上演关键表现，带领纽约队战胜汽车城队，夺得首个 WTGL 冠军头衔</span>
          <span class="news-item-title-en">Wilson clutch again to lead New York to first WTGL title over Motor City</span>
          <span class="news-value-point">💡 周三晚，雅娜·威尔逊（Yana Wilson）再次打出关键一杆，帮助纽约队以7-3的比分战胜底特律队，夺得首届WTGL冠军</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-24/10754097.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网辽宁铁岭12月24日电 (记者 韩宏)“写给故乡的时光情书里不能只有抒情，得有具体的人、事、味道。”微短剧《向北》总制片人孙涌智近日接受记者采访时说。剧集热播后，铁岭榛子、开原独头蒜、昌图豁鹅等地方特色物产从镜头走进观众视野，微短剧成为展示城市特色农业、拓宽农产品销售渠道的新载体。" data-title="微短剧带火辽宁铁岭风物 文化流量变产业增量" data-date="12-24 15:29" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-24 15:29</span>
          <span class="news-item-title">微短剧带火辽宁铁岭风物 文化流量变产业增量</span>
          <span class="news-value-point">💡 中新网辽宁铁岭12月24日电 (记者 韩宏)“写给故乡的时光情书里不能只有抒情，得有具体的人、事、味道</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-24/10754079.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网北京12月24日电(记者 邵萌)每当火灾特别是一些重特大火灾发生后，网上关于如何避险自救、疏散逃生的讨论热度都很高，不少群众也存在认知误区。" data-title="遇到火灾如何科学逃生？国家消防救援局：两大误区要警惕" data-date="12-24 15:24" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-24 15:24</span>
          <span class="news-item-title">遇到火灾如何科学逃生？国家消防救援局：两大误区要警惕</span>
          <span class="news-value-point">💡 中新网北京12月24日电(记者 邵萌)每当火灾特别是一些重特大火灾发生后，网上关于如何避险自救、疏散逃生的讨论热度都很高，不少群众也存在认知误区</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-24/10754078.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网北京12月24日电(记者 邵萌)24日，记者从国家消防救援局新闻发布会上获悉，山西太原 “11·8” 豪生国际公寓重大火灾发生在多业态混合经营的场所，存在消防设施停用瘫痪、消防通道占用堵塞等严重违法行为。" data-title="国家消防救援局披露太原“11·8”重大火灾细节：消防设施停用瘫痪、消防通道占用堵塞" data-date="12-24 15:22" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-24 15:22</span>
          <span class="news-item-title">国家消防救援局披露太原“11·8”重大火灾细节：消防设施停用瘫痪、消防通道占用堵塞</span>
          <span class="news-value-point">💡 中新网北京12月24日电(记者 邵萌)24日，记者从国家消防救援局新闻发布会上获悉，山西太原 “11·8” 豪生国际公寓重大火灾发生在多业态混合…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/046/935.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 24 日消息，据外媒 GamesRadar+ 今天（24 日）上午报道，美国东北大学进行了一项学术研究，对 Steam 平台上的 508192 条英文评测展开定性分析，并从中选取 600 条进行主题分析。结果发现，如果开发者使用 AI 生成内容是为了节省开发成本，而非满足玩家需求，大多数受调查玩家都能很快看出来，并对此心生反感。研究人员玛赫萨 · 巴扎兹和塞思 · 库珀考察了 Steam 平台上游戏采用生成式 AI 的情况，选取另一种经过数十年发展、成功融入游戏的生成技术作为参照 —— 程序化内容生成（PCG）。研究人员对比了玩家对 AI 的态度，以及对大量采用程序化生成技术的游戏的态度。研究发现，无论是对质量不佳的感受、观念和伦理层面的抵触，还是整体接受度、透明度和信任" data-title="美国东北大学研究：若游戏厂商用 AI 偷懒省钱，大多数玩家看得出也不买账" data-date="12-24 15:21" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-24 15:21</span>
          <span class="news-item-title">美国东北大学研究：若游戏厂商用 AI 偷懒省钱，大多数玩家看得出也不买账</span>
          <span class="news-value-point">💡 IT之家 12 月 24 日消息，据外媒 GamesRadar+ 今天（24 日）上午报道，美国东北大学进行了一项学术研究，对 Steam 平台…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/046/918.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 24 日消息，NASA 喷气推进实验室（JPL，位于美国加利福尼亚州帕萨迪纳）12 月 23 日公布 MoonFall 月球无人机任务最新进展。该任务面向月球南极区域，隶属 Moon Base（月球基地）一期，计划 2028 年底前向月球南极发射 3 架推进式无人机，另有 1 架留作地面备用。据官方公布信息，MoonFall 任务于 2026 年 3 月由 NASA 正式公布，JPL 约 140 名工程师与技术人员参与方案细化、原型制造与系统测试，目前正借助一架商用无人机开展飞行软件实测；首架任务无人机预计约一年后完工，随后进入环境测试阶段。IT之家附无人机主要参数如下：构型：三足式，直径约 2 米、高约 1.2 米，加注燃料后重约 250 公斤；动力：6 台小型火箭发动" data-title="NASA MoonFall 月球无人机进展：2028 年底前赴月球南极侦察，将飞越宇航员与巡视器无法抵达地形" data-date="12-24 15:16" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-24 15:16</span>
          <span class="news-item-title">NASA MoonFall 月球无人机进展：2028 年底前赴月球南极侦察，将飞越宇航员与巡视器无法抵达地形</span>
          <span class="news-value-point">💡 IT之家 12 月 24 日消息，NASA 喷气推进实验室（JPL，位于美国加利福尼亚州帕萨迪纳）12 月 23 日公布 MoonFall 月球…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/darts/news/12040/13627122/michael-van-gerwen-impresses-in-weirdest-world-championship-ever-to-continue-title-challenge-at-alexandra-palace" target="_blank" rel="noopener" data-cat="zonghe" data-summary="迈克尔·范·格文（Michael van Gerwen）表示，在克服眼疾问题后，赢得比赛是“最好的良药”，他得以晋级到他所称的“有史以来最奇怪的世界锦标赛”的第三轮。" data-title="Van Gerwen keeps pushing forward in &#39;weirdest World Championship ever&#39;" data-date="12-24 15:00" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-24 15:00</span>
          <span class="news-item-title">范·格文在“有史以来最奇怪的世界锦标赛”中继续前进</span>
          <span class="news-item-title-en">Van Gerwen keeps pushing forward in 'weirdest World Championship ever'</span>
          <span class="news-value-point">💡 迈克尔·范·格文（Michael van Gerwen）表示，在克服眼疾问题后，赢得比赛是“最好的良药”，他得以晋级到他所称的“有史以来最奇怪的…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/nba/news/12040/13627154/nba-christmas-day-blockbuster-five-game-schedule-live-on-sky-sports-previewed-by-nicolas-batum" target="_blank" rel="noopener" data-cat="zonghe" data-summary="圣诞节一直是NBA赛程中最重要的节日之一。" data-title="NBA Christmas Day: Why to watch five blockbuster match" data-date="12-24 15:00" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-24 15:00</span>
          <span class="news-item-title">NBA圣诞大战：为何要观看五场重磅对决</span>
          <span class="news-item-title-en">NBA Christmas Day: Why to watch five blockbuster match</span>
          <span class="news-value-point">💡 圣诞节一直是NBA赛程中最重要的节日之一</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-24/10754067.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网南宁12月24日电(记者 杨陈)记者24日从广西壮族自治区农业农村厅获悉，该厅日前与自治区林业局、广西海事局、北海市人民政府等单位，在北海市银海区金海湾红树林湿地公园，联合举办广西海洋“三无”船舶及禁用渔具公开拆解销毁活动，依法集中拆解销毁88艘海洋“三无”船舶和一批禁用渔具。" data-title="广西多部门联合拆解销毁海洋“三无”船舶" data-date="12-24 14:38" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-24 14:38</span>
          <span class="news-item-title">广西多部门联合拆解销毁海洋“三无”船舶</span>
          <span class="news-value-point">💡 中新网南宁12月24日电(记者 杨陈)记者24日从广西壮族自治区农业农村厅获悉，该厅日前与自治区林业局、广西海事局、北海市人民政府等单位，在北海…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-24/10754055.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网沈阳12月24日电 (记者 李𬀪)记者12月24日自辽宁省政府新闻办召开的发布会上获悉，《辽宁省未成年人保护条例》(以下简称《条例》)自2027年2月1日起正式施行。" data-title="《辽宁省未成年人保护条例》2027年2月1日起施行" data-date="12-24 14:17" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-24 14:17</span>
          <span class="news-item-title">《辽宁省未成年人保护条例》2027年2月1日起施行</span>
          <span class="news-value-point">💡 中新网沈阳12月24日电 (记者 李𬀪)记者12月24日自辽宁省政府新闻办召开的发布会上获悉，《辽宁省未成年人保护条例》(以下简称《条例》)自2…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-24/10754057.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网北京12月24日电 题：“看见”照养人 专家学者探讨完善儿童早期发展支持体系" data-title="“看见”照养人 专家学者探讨完善儿童早期发展支持体系" data-date="12-24 14:15" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-24 14:15</span>
          <span class="news-item-title">“看见”照养人 专家学者探讨完善儿童早期发展支持体系</span>
          <span class="news-value-point">💡 中新网北京12月24日电 题：“看见”照养人 专家学者探讨完善儿童早期发展支持体系</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cmwyyx38r314o/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zonghe" data-summary="新加坡警察表示，事件中有45辆车受损，21人受伤送院治疗，没有生命危险。" data-title="新加坡快速公路爆追截 警察击毙巴士司机" data-date="12-24 14:00" data-source="BBC">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-24 14:00</span>
          <span class="news-item-title">新加坡快速公路爆追截 警察击毙巴士司机</span>
          <span class="news-value-point">💡 新加坡警察表示，事件中有45辆车受损，21人受伤送院治疗，没有生命危险</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-24 15:58（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
