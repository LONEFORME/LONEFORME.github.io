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
      <span>2026-12-16 04:56 抓取更新</span>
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
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">天空体育×12 · 中国新闻网×10</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.nytimes.com/2026/12/15/world/europe/ukraine-g20-russia-christmas-ceasefire.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="G20 对乌克兰总统弗拉基米尔·泽连斯基的冷遇，以及在未征求乌克兰意见的情况下宣布的停火协议，被视为乌克兰次于俄罗斯的迹象。" data-title="With Each Pro-Russia Move by Trump, Ukrainians’ Faith in Talks Evaporates" data-date="12-16 04:22" data-source="纽约时报">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
        <span class="hero-featured-date">🕒 12-16 04:22</span>
      </div>
      <h2 class="hero-featured-title">随着特朗普的每一次亲俄举动，乌克兰人对谈判的信心都在消散</h2>
      <div class="hero-featured-title-en">With Each Pro-Russia Move by Trump, Ukrainians’ Faith in Talks Evaporates</div>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://techcrunch.com/2026/12/15/a-new-kind-of-cyberattack-is-targeting-coding-agents/" target="_blank" rel="noopener" data-cat="keji" data-summary="该病毒通过更改目标的配置文件来发挥作用，这些配置文件会在每次AI代理开始会话时被读取。" data-title="A new kind of cyberattack is targeting coding agents" data-date="12-16 04:49" data-source="TechCrunch">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
      </div>
      <p class="hero-sub-title">一种新型网络攻击正在瞄准编码代理</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/football/manchester-city-vs-bradford-city/live/579051" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Lewis fires in Man City second vs 10" data-title="Lewis fires in Man City second vs 10" data-date="12-16 02:32" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">曼城对阵10人利物浦，刘易斯破门</p>
    </a>
    <a class="hero-sub-card" href="https://www.theverge.com/gadgets/1056431/skylight-digital-calendar-15-inch-max-holiday-2026-sale-deal" target="_blank" rel="noopener" data-cat="zonghe" data-summary="无论您是在寻找实用的临时礼物，还是希望在2027年让自己的生活更加井井有条，Skylight Calendar 2都能派上用场。幸运的是，15英寸款已回落至历史最低价269.99美元（立减50美元）。" data-title="Skylight’s latest smart calendars have returned to their best price of the year" data-date="12-16 04:30" data-source="The Verge">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-theverge">🌐 The Verge</span>
      </div>
      <p class="hero-sub-title">Skylight最新款智能日历已恢复至年度最优价格</p>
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
        <a class="news-item" href="https://www.nytimes.com/2026/12/15/world/europe/ukraine-g20-russia-christmas-ceasefire.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="G20 对乌克兰总统弗拉基米尔·泽连斯基的冷遇，以及在未征求乌克兰意见的情况下宣布的停火协议，被视为乌克兰次于俄罗斯的迹象。" data-title="With Each Pro-Russia Move by Trump, Ukrainians’ Faith in Talks Evaporates" data-date="12-16 04:22" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-16 04:22</span>
          <span class="news-item-title">随着特朗普的每一次亲俄举动，乌克兰人对谈判的信心都在消散</span>
          <span class="news-item-title-en">With Each Pro-Russia Move by Trump, Ukrainians’ Faith in Talks Evaporates</span>
          <span class="news-value-point">💡 G20 对乌克兰总统弗拉基米尔·泽连斯基的冷遇，以及在未征求乌克兰意见的情况下宣布的停火协议，被视为乌克兰次于俄罗斯的迹象</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/15/us/politics/trump-rubio-vance-russia-g20-summit.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="俄罗斯官员散布了马可·卢比奥、JD·万斯、埃隆·马斯克等人与谢尔盖·拉夫罗夫在特朗普总统主办的二十国集团晚宴上一起参加派对的照片。" data-title="Rubio, Vance and Musk Party With Russia’s Lavrov at G20 Dinner Hosted by Trump" data-date="12-16 03:56" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-16 03:56</span>
          <span class="news-item-title">鲁比奥、万斯和马斯克在特朗普主办的G20晚宴上与俄罗斯的拉夫罗夫一同参加派对</span>
          <span class="news-item-title-en">Rubio, Vance and Musk Party With Russia’s Lavrov at G20 Dinner Hosted by Trump</span>
          <span class="news-value-point">💡 俄罗斯官员散布了马可·卢比奥、JD·万斯、埃隆·马斯克等人与谢尔盖·拉夫罗夫在特朗普总统主办的二十国集团晚宴上一起参加派对的照片</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-16/10749387.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="新华社台北12月15日电(记者周文其、李寒芳)上海市副市长卢山率上海市政府代表团15日搭机抵达台北，将出席16日举办的“2026上海台北城市论坛”。" data-title="上海市政府代表团抵达台北参加“2026上海台北城市论坛”" data-date="12-16 00:04" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-16 00:04</span>
          <span class="news-item-title">上海市政府代表团抵达台北参加“2026上海台北城市论坛”</span>
          <span class="news-value-point">💡 新华社台北12月15日电(记者周文其、李寒芳)上海市副市长卢山率上海市政府代表团15日搭机抵达台北，将出席16日举办的“2026上海台北城市论坛…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-15/10749386.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社曼谷12月15日电 (梁峻祥 李映民)针对近期PM2.5污染提前加重的情况，泰国政府加快推进交通领域减排措施。泰国内阁15日批准两项总额约128亿泰铢的车辆更新补贴计划，鼓励民众淘汰老旧汽车、购买电动摩托车，以减少交通污染排放。" data-title="泰国加快推进汽车减排 应对PM2.5污染" data-date="12-15 23:42" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-15 23:42</span>
          <span class="news-item-title">泰国加快推进汽车减排 应对PM2.5污染</span>
          <span class="news-value-point">💡 中新社曼谷12月15日电 (梁峻祥 李映民)针对近期PM2.5污染提前加重的情况，泰国政府加快推进交通领域减排措施</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-15/10749385.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="15日，记者从国家林业和草原局了解到，“三北”工程攻坚战启动三年来，取得明显成效，下一步将深入实施“三北”工程集中攻坚行动。" data-title="我国将深入实施“三北”工程集中攻坚行动" data-date="12-15 23:38" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-15 23:38</span>
          <span class="news-item-title">我国将深入实施“三北”工程集中攻坚行动</span>
          <span class="news-value-point">💡 15日，记者从国家林业和草原局了解到，“三北”工程攻坚战启动三年来，取得明显成效，下一步将深入实施“三北”工程集中攻坚行动</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/3d-printing/us-nuclear-weapons-lab-is-using-china-made-bambu-lab-3d-printers-ahead-of-pentagon-ban-raises-questions-about-3d-printer-maker-bambu-lab-at-los-alamos-ahead-of-pentagon-ban-dod-also-sought-75-chinese-3d-printers-in-september" target="_blank" rel="noopener" data-cat="shizheng" data-summary="随着五角大楼对中国制造技术的禁令截止日期临近，福克斯新闻的一篇报道将人们的目光聚焦于“重要研究机构”内部对Bambu Lab 3D打印机的使用。" data-title="US nuclear weapons lab is using China-made Bambu Lab 3D printers ahead of Pentagon ban" data-date="12-15 23:35" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-15 23:35</span>
          <span class="news-item-title">美国核武器实验室在五角大楼禁令出台前使用中国制造的Bambu Lab 3D打印机</span>
          <span class="news-item-title-en">US nuclear weapons lab is using China-made Bambu Lab 3D printers ahead of Pentagon ban</span>
          <span class="news-value-point">💡 随着五角大楼对中国制造技术的禁令截止日期临近，福克斯新闻的一篇报道将人们的目光聚焦于“重要研究机构”内部对Bambu Lab 3D打印机的使用</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-15/10749378.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网马尼拉12月15日电 菲律宾媒体15日报道，菲律宾中部朗布隆省近期接连发现死亡海龟，数量已增至130只，包括极度濒危的玳瑁和绿海龟。有关部门正调查海龟死亡原因，目前尚无明确结论。" data-title="菲律宾中部发现130只死亡海龟 死因仍待查明" data-date="12-15 22:35" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-15 22:35</span>
          <span class="news-item-title">菲律宾中部发现130只死亡海龟 死因仍待查明</span>
          <span class="news-value-point">💡 中新网马尼拉12月15日电 菲律宾媒体15日报道，菲律宾中部朗布隆省近期接连发现死亡海龟，数量已增至130只，包括极度濒危的玳瑁和绿海龟</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-15/10749355.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网南昌12月15日电 题：第五届赣商大会的变与不变" data-title="第五届赣商大会的变与不变" data-date="12-15 22:11" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-15 22:11</span>
          <span class="news-item-title">第五届赣商大会的变与不变</span>
          <span class="news-value-point">💡 中新网南昌12月15日电 题：第五届赣商大会的变与不变</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/15/freebuff-raises-15m-as-it-bets-ads-can-pay-for-free-ai-tools/" target="_blank" rel="noopener" data-cat="shizheng" data-summary="这家由Y Combinator支持的初创公司表示，它拥有100万用户，年化营收为750万美元。" data-title="Freebuff raises $15M as it bets ads can pay for free AI tools" data-date="12-15 22:00" data-source="TechCrunch">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-15 22:00</span>
          <span class="news-item-title">Freebuff筹集1500万美元，押注广告收入可支付免费AI工具费用</span>
          <span class="news-item-title-en">Freebuff raises $15M as it bets ads can pay for free AI tools</span>
          <span class="news-value-point">💡 这家由Y Combinator支持的初创公司表示，它拥有100万用户，年化营收为750万美元</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-15/10749313.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网台州12月15日电(蓝伊旎)12月15日至16日，建德、莲都、椒江三地民建中共二十届五中全会精神专题学习会暨山海同心促共富活动在浙江台州椒江举办，三地民建共同探索山海协作新路。" data-title="一“鱼”当先促同心共富 浙江三地民建探山海协作新路" data-date="12-15 21:19" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-15 21:19</span>
          <span class="news-item-title">一“鱼”当先促同心共富 浙江三地民建探山海协作新路</span>
          <span class="news-value-point">💡 中新网台州12月15日电(蓝伊旎)12月15日至16日，建德、莲都、椒江三地民建中共二十届五中全会精神专题学习会暨山海同心促共富活动在浙江台州椒…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-15/10749330.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="【中国那些事儿】对49国单方面免签延长至2028年底 世界纷纷点赞中国这份“邀请函”" data-title="对49国单方面免签延长至2028年底 世界纷纷点赞中国这份“邀请函”" data-date="12-15 21:13" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-15 21:13</span>
          <span class="news-item-title">对49国单方面免签延长至2028年底 世界纷纷点赞中国这份“邀请函”</span>
          <span class="news-value-point">💡 【中国那些事儿】对49国单方面免签延长至2028年底 世界纷纷点赞中国这份“邀请函”</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-15/10749326.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="12月11日，日本防卫省正式将“25式高速滑翔弹”部署在北海道的上富良野基地。这是日本国内第二处部署该型远程高超音速导弹的地点。今年3月，日本已在静冈县富士基地部署“25式高速滑翔弹”，并计划于本财年内在宫崎县虾野基地也部署该型导弹。" data-title="国际观察：日本“新型军国主义”正在亮出更多吃人獠牙" data-date="12-15 21:10" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-15 21:10</span>
          <span class="news-item-title">国际观察：日本“新型军国主义”正在亮出更多吃人獠牙</span>
          <span class="news-value-point">💡 12月11日，日本防卫省正式将“25式高速滑翔弹”部署在北海道的上富良野基地</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-15/10749281.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网首尔12月15日电(记者 金旭)当地时间15日，韩国首尔市永登浦区发生一起多车连环碰撞事故，造成1人死亡、2人受伤。" data-title="韩国首尔多车连环碰撞致1死2伤" data-date="12-15 21:09" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-15 21:09</span>
          <span class="news-item-title">韩国首尔多车连环碰撞致1死2伤</span>
          <span class="news-value-point">💡 中新网首尔12月15日电(记者 金旭)当地时间15日，韩国首尔市永登浦区发生一起多车连环碰撞事故，造成1人死亡、2人受伤</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cmd913xnqpjqo/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="shizheng" data-summary="这位美国总统在迈阿密举行的二十国集团（G20）峰会上，反驳了欧洲领导人对俄罗斯总统弗拉基米尔·普京的批评。" data-title="普京在G20发表演说后  特朗普称结束乌克兰战争“一个巴掌拍不响”" data-date="12-15 17:25" data-source="BBC">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-15 17:25</span>
          <span class="news-item-title">普京在G20发表演说后  特朗普称结束乌克兰战争“一个巴掌拍不响”</span>
          <span class="news-value-point">💡 这位美国总统在迈阿密举行的二十国集团（G20）峰会上，反驳了欧洲领导人对俄罗斯总统弗拉基米尔·普京的批评</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/crz9d8gxkdnpo/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="shizheng" data-summary="英国首相与中国领导人的首次会面似乎表明，英国已准备好与北京建立更加可预测的关系。" data-title="从北京到苏格兰王室行宫，英国是否正开启对华关系新篇章？" data-date="12-15 17:02" data-source="BBC">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-15 17:02</span>
          <span class="news-item-title">从北京到苏格兰王室行宫，英国是否正开启对华关系新篇章？</span>
          <span class="news-value-point">💡 英国首相与中国领导人的首次会面似乎表明，英国已准备好与北京建立更加可预测的关系</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://techcrunch.com/2026/12/15/a-new-kind-of-cyberattack-is-targeting-coding-agents/" target="_blank" rel="noopener" data-cat="keji" data-summary="该病毒通过更改目标的配置文件来发挥作用，这些配置文件会在每次AI代理开始会话时被读取。" data-title="A new kind of cyberattack is targeting coding agents" data-date="12-16 04:49" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-16 04:49</span>
          <span class="news-item-title">一种新型网络攻击正在瞄准编码代理</span>
          <span class="news-item-title-en">A new kind of cyberattack is targeting coding agents</span>
          <span class="news-value-point">💡 该病毒通过更改目标的配置文件来发挥作用，这些配置文件会在每次AI代理开始会话时被读取</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/15/will-a-cuter-robot-get-physical-ai-into-homes-faster/" target="_blank" rel="noopener" data-cat="keji" data-summary="Tuesday Labs押注的是，一个可爱且有亲和力的机器人将比看起来像终结者的机器人更快地进入家庭。" data-title="Will a cuter robot get physical AI into homes faster?" data-date="12-16 04:28" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-16 04:28</span>
          <span class="news-item-title">更可爱的机器人是否会让实体人工智能更快地走进千家万户？</span>
          <span class="news-item-title-en">Will a cuter robot get physical AI into homes faster?</span>
          <span class="news-value-point">💡 Tuesday Labs押注的是，一个可爱且有亲和力的机器人将比看起来像终结者的机器人更快地进入家庭</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/superheat-touts-prototype-ai-server-that-creates-home-hot-water-by-generating-inference-tokens-with-two-rtx-4090s-subscribers-pay-usd799-monthly-fee-offset-by-selling-tokens-through-companys-software-platform" target="_blank" rel="noopener" data-cat="keji" data-summary="Superheat 的 I2C 设备利用两块 RTX 4090 进行 AI 推理时产生的余热，帮助为您的家庭提供热水。" data-title="Superheat touts prototype AI server that creates home hot water by generating inference tokens with two RTX 4090s" data-date="12-16 04:03" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-16 04:03</span>
          <span class="news-item-title">Superheat推出原型AI服务器，通过两块RTX 4090显卡生成推理代币来为家庭提供热水</span>
          <span class="news-item-title-en">Superheat touts prototype AI server that creates home hot water by generating inference tokens with two RTX 4090s</span>
          <span class="news-value-point">💡 Superheat 的 I2C 设备利用两块 RTX 4090 进行 AI 推理时产生的余热，帮助为您的家庭提供热水</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/15/ai-agents-are-running-into-a-busywork-problem/" target="_blank" rel="noopener" data-cat="keji" data-summary="人工智能代理集群已经完成了令人难以置信的工作，但很难判断它们实际完成了多少工作。" data-title="AI agents are running into a busywork problem" data-date="12-16 03:48" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-16 03:48</span>
          <span class="news-item-title">人工智能代理正面临着无效工作的问题</span>
          <span class="news-item-title-en">AI agents are running into a busywork problem</span>
          <span class="news-value-point">💡 人工智能代理集群已经完成了令人难以置信的工作，但很难判断它们实际完成了多少工作</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/ai-artificial-intelligence/1056752/metr-ai-conceal-tasks-research" target="_blank" rel="noopener" data-cat="keji" data-summary="人工智能的最新进展不仅使智能体变得更加聪明，也使它们更善于掩盖自己的行为。这是人工智能安全研究机构METR的一份新报告得出的结论。该报告发现，从2024年8月到2026年7月，人工智能代理显示出" data-title="AI is getting smarter — and better at hiding what it’s up to" data-date="12-16 03:00" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-16 03:00</span>
          <span class="news-item-title">人工智能正变得越来越聪明，也越来越善于掩饰自己的意图</span>
          <span class="news-item-title-en">AI is getting smarter — and better at hiding what it’s up to</span>
          <span class="news-value-point">💡 人工智能的最新进展不仅使智能体变得更加聪明，也使它们更善于掩盖自己的行为</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/ai-artificial-intelligence/1056741/google-lyria-4-ai-music" target="_blank" rel="noopener" data-cat="keji" data-summary="Lyria 4是谷歌最新版本的音乐创作人工智能，在生成歌曲之前，它会先拟定一个大纲，包括“从前奏和铺垫到主歌、副歌、衔接段和尾奏的各个部分，以及BPM、乐器、风格和歌词”。" data-title="Google’s Lyria 4 lays out a song’s structure before generating it" data-date="12-16 02:12" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-16 02:12</span>
          <span class="news-item-title">Google的Lyria 4在生成歌曲之前会先确定歌曲的结构</span>
          <span class="news-item-title-en">Google’s Lyria 4 lays out a song’s structure before generating it</span>
          <span class="news-value-point">💡 Lyria 4是谷歌最新版本的音乐创作人工智能，在生成歌曲之前，它会先拟定一个大纲，包括“从前奏和铺垫到主歌、副歌、衔接段和尾奏的各个部分，以及…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-agents-at-anthropic-now-outnumber-employees-8-to-1-companys-43-000-agent-workforce-finishes-multi-year-projects-in-months-and-generates-99-percent-of-internal-messages" target="_blank" rel="noopener" data-cat="keji" data-summary="人工智能性能的提升以及对人工智能代理在群体中如何运作的新认识，大大提高了Anthropic内部代理队伍的速度和准确性，目前，该队伍在公司5,300人团队中以8比1的比例占据主导地位。" data-title="AI agents at Anthropic now outnumber employees 8 to 1" data-date="12-16 01:05" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-16 01:05</span>
          <span class="news-item-title">Anthropic 的 AI 代理数量现已是员工的 8 倍</span>
          <span class="news-item-title-en">AI agents at Anthropic now outnumber employees 8 to 1</span>
          <span class="news-value-point">💡 人工智能性能的提升以及对人工智能代理在群体中如何运作的新认识，大大提高了Anthropic内部代理队伍的速度和准确性，目前，该队伍在公司5,30…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/042/513.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 15 日消息，谷歌官方今日发布《AI 与经济图谱 2.0》研究报告，分析 Gemini 应用程序、谷歌搜索 AI Mode 和 Gemini API 的 6000 万次去标识化交互数据，数据源覆盖 151 个国家 / 地区及超过 1500 个州、省和地区，规模达 1.0 版本的 4 倍。IT之家附该报告核心数据如下：一、年轻人引领全球 AI 普及该报告数据显示，全球已有近 100 个国家 / 地区进入 AI 普及的“早期大众”阶段，即至少有 16% 的成年人口使用对话式 AI。从全球来看，18 至 34 岁年轻人的 AI 使用率是 45 至 64 岁人群的两倍，在 AI 普及率最低的国家，这一比例差距最高可达三倍。从全部成年人口来看，AI 普及率前 20% 的国家是排名后" data-title="谷歌分析 6000 万次 AI 交互：年轻人引领全球 AI 普及，AI 已渗透多数职业" data-date="12-15 23:46" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-15 23:46</span>
          <span class="news-item-title">谷歌分析 6000 万次 AI 交互：年轻人引领全球 AI 普及，AI 已渗透多数职业</span>
          <span class="news-value-point">💡 IT之家 12 月 15 日消息，谷歌官方今日发布《AI 与经济图谱 2.0》研究报告，分析 Gemini 应用程序、谷歌搜索 AI Mode …</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/042/512.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 15 日消息，路透社报道称，市场研究公司 Omdia 高级首席分析师 MS Song 在当地时间今日于韩国首尔举行的一场论坛上表示，预计通用 DRAM 价格将在 2028 年转向下跌。分析师在报告中指出，大宗内存产品价格在 2026~2029 年的变化将分别是 +322%、+30%、-12%、-30%。这意味着其在 2029 年的价格仍将达到 2025 年水平的 3.4 倍左右。与此同时，随着新晶圆厂的逐步上线和工艺的持续升级，DRAM 整体产能将加速增长，以容量计算的产出增幅将从 2027 年的 22% 上升至 2028 年的 23% 和 2029 年的 27%。▲ 图源：美光这位分析师认为，不断上升的通货膨胀和资金短缺预计将促使专业的 AI 云提供商和超大规模数据中心" data-title="Omdia：通用 DRAM 内存价格将在 2028 年转跌 12%，2029 年再跌 30%" data-date="12-15 23:44" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-15 23:44</span>
          <span class="news-item-title">Omdia：通用 DRAM 内存价格将在 2028 年转跌 12%，2029 年再跌 30%</span>
          <span class="news-value-point">💡 IT之家 12 月 15 日消息，路透社报道称，市场研究公司 Omdia 高级首席分析师 MS Song 在当地时间今日于韩国首尔举行的一场论坛…</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/15/nvidia-reportedly-pauses-ai-chip-shipments-to-china/" target="_blank" rel="noopener" data-cat="keji" data-summary="尽管根据美国现行出口管制法，Nvidia在技术上被允许向中国销售多款人工智能芯片，但该公司仍暂停了这些芯片的出货。" data-title="Nvidia reportedly pauses AI chip shipments to China" data-date="12-15 23:11" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-15 23:11</span>
          <span class="news-item-title">据报道，英伟达暂停向中国出货人工智能芯片</span>
          <span class="news-item-title-en">Nvidia reportedly pauses AI chip shipments to China</span>
          <span class="news-value-point">💡 尽管根据美国现行出口管制法，Nvidia在技术上被允许向中国销售多款人工智能芯片，但该公司仍暂停了这些芯片的出货</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/hobbyist-cracks-predicting-russian-cold-war-era-doomsday-radio-using-ai-llms-absorbed-3-759-logged-messages-and-1986-soviet-manual-but-message-meanings-remain-obscured" target="_blank" rel="noopener" data-cat="keji" data-summary="一位国防科技专家利用人工智能来预测神秘的俄罗斯无线电台UVB-76（有时也被称为“末日电台”）播报的信息。" data-title="Hobbyist cracks predicting Russian Cold War-era Doomsday Radio using AI" data-date="12-15 23:03" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-15 23:03</span>
          <span class="news-item-title">业余爱好者使用人工智能破解预测俄罗斯冷战时期的末日电台</span>
          <span class="news-item-title-en">Hobbyist cracks predicting Russian Cold War-era Doomsday Radio using AI</span>
          <span class="news-value-point">💡 一位国防科技专家利用人工智能来预测神秘的俄罗斯无线电台UVB-76（有时也被称为“末日电台”）播报的信息</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/big-tech/nvidia-decides-that-now-is-a-good-time-to-teach-us-how-to-pronounce-its-name-then-doubles-down-with-something-even-worse" target="_blank" rel="noopener" data-cat="keji" data-summary="Nvidia 决定就如何发音公司名称以及一个有争议的产品名称展开讨论。" data-title="Nvidia posts ‘en-VID-ee-uh’ pronunciation lesson after brutal grillings on Capitol Hill" data-date="12-15 22:11" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-15 22:11</span>
          <span class="news-item-title">在国会山遭到严厉质询后，英伟达发布了“en-VID-ee-uh”的发音教学</span>
          <span class="news-item-title-en">Nvidia posts ‘en-VID-ee-uh’ pronunciation lesson after brutal grillings on Capitol Hill</span>
          <span class="news-value-point">💡 Nvidia 决定就如何发音公司名称以及一个有争议的产品名称展开讨论</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/epic-games-coo-blasted-after-claiming-ai-could-build-a-gta-vi-scale-game-in-a-few-months-says-he-plans-to-hone-the-fun-of-award-winning-game-using-ai-agents-and-hardware" target="_blank" rel="noopener" data-cat="keji" data-summary="Daniel Vogel表示，OpenAI的Astra 6.3功能强大，足以在短短几个月内超越Rockstar，打造出《GTA VI》规模的游戏。" data-title="Epic Games COO blasted after claiming AI could build a GTA VI-scale game in ‘a few months’" data-date="12-15 21:54" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-15 21:54</span>
          <span class="news-item-title">Epic Games首席运营官在声称人工智能可以在“几个月内”打造出《GTA VI》规模的游戏后遭到抨击</span>
          <span class="news-item-title-en">Epic Games COO blasted after claiming AI could build a GTA VI-scale game in ‘a few months’</span>
          <span class="news-value-point">💡 Daniel Vogel表示，OpenAI的Astra 6.3功能强大，足以在短短几个月内超越Rockstar，打造出《GTA VI》规模的游戏</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/googles-antigravity-ai-tool-patched-after-it-was-caught-writing-287gb-to-an-ssd-in-3-5-hours-ate-20-percent-of-a-drives-lifespan-excessive-writes-and-rewrites-attributed-to-background-task-tracking" target="_blank" rel="noopener" data-cat="keji" data-summary="开发人员发现，在 Windows、Linux 和 macOS 上执行长时间后台任务时，Google Antigravity 会对 SSD 造成极大的损耗。Google 对 Antigravity CLI 和桌面应用的最新更新试图解决这一问题，但用户可能需要……" data-title="Google’s Antigravity AI tool patched after it was caught writing 287GB to an SSD in 3.5 hours, ate 20% of a drive&#39;s lifespan" data-date="12-15 21:26" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-15 21:26</span>
          <span class="news-item-title">Google 的 Antigravity AI 工具在被发现 3.5 小时内向固态硬盘写入 287GB 数据、消耗了硬盘 20% 的使用寿命后，已得到修补。</span>
          <span class="news-item-title-en">Google’s Antigravity AI tool patched after it was caught writing 287GB to an SSD in 3.5 hours, ate 20% of a drive's lifespan</span>
          <span class="news-value-point">💡 开发人员发现，在 Windows、Linux 和 macOS 上执行长时间后台任务时，Google Antigravity 会对 SSD 造成极…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-15/10749307.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="中新网昆明12月15日电 (刘丽慧)铟，这个很多人陌生的金属，正在经历一场价值重估。2020年每吨不到100万元，2026年一度涨到每吨450万元左右，六年暴涨350%。" data-title="万亿“新”产业？云南算力金属胜“算”有多少" data-date="12-15 21:17" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-15 21:17</span>
          <span class="news-item-title">万亿“新”产业？云南算力金属胜“算”有多少</span>
          <span class="news-value-point">💡 中新网昆明12月15日电 (刘丽慧)铟，这个很多人陌生的金属，正在经历一场价值重估</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">10 条</span>
    </div>
        <a class="news-item" href="https://www.skysports.com/football/manchester-city-vs-bradford-city/live/579051" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Lewis fires in Man City second vs 10" data-title="Lewis fires in Man City second vs 10" data-date="12-16 02:32" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-16 02:32</span>
          <span class="news-item-title">曼城对阵10人利物浦，刘易斯破门</span>
          <span class="news-item-title-en">Lewis fires in Man City second vs 10</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13208899/wsl-news-transfers-rumours-gossip-and-womens-football-latest" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Carpenter ready for Chelsea&#39;s ‘must-win’ match in Champions League" data-title="Carpenter ready for Chelsea&#39;s ‘must-win’ match in Champions League" data-date="12-16 02:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-16 02:00</span>
          <span class="news-item-title">卡彭特已准备好迎接切尔西在欧冠的“必胜”之战</span>
          <span class="news-item-title-en">Carpenter ready for Chelsea's ‘must-win’ match in Champions League</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13624085/var-audio-for-viktor-gyokeres-handball-released-natural-position-repeatedly-said-by-var-darren-england-in-arsenal-vs-man-city-incident" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在审查曼城对阿森纳有争议的点球申诉时，VAR裁判达伦·英格兰（Darren England）一再坚持认为维克托·久基耶雷斯（Viktor Gyokeres）的双臂处于“自然位置”——裁判主管霍华德·韦伯（Howard Webb）承认这一决定是错误的。" data-title="&#39;Natural position&#39;: VAR audio for Gyokeres handball released" data-date="12-16 01:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-16 01:00</span>
          <span class="news-item-title">“自然姿势”：VAR 录音揭示了吉奥克雷斯手球事件</span>
          <span class="news-item-title-en">'Natural position': VAR audio for Gyokeres handball released</span>
          <span class="news-value-point">💡 在审查曼城对阿森纳有争议的点球申诉时，VAR裁判达伦·英格兰（Darren England）一再坚持认为维克托·久基耶雷斯（Viktor Gyo…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025489/tottenham-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Spurs latest: O&#39;Hara fearful Tottenham could be relegated" data-title="Spurs latest: O&#39;Hara fearful Tottenham could be relegated" data-date="12-15 21:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-15 21:00</span>
          <span class="news-item-title">热刺最新消息：奥哈拉担心热刺可能降级</span>
          <span class="news-item-title-en">Spurs latest: O'Hara fearful Tottenham could be relegated</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13624071/jamie-ohara-reacts-to-viral-mask-celebrations-by-hull-citys-oli-mcburnie-and-matt-crooks" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="杰米·奥哈拉（Jamie O&#39;Hara）周一分享了他对赫尔城在对阵托特纳姆热刺的比赛中戴面具庆祝的喜悦之情，并宣称“足球回来了！”" data-title="&#39;Football is back!&#39; O&#39;Hara delights in Hull&#39;s viral mask celebrations" data-date="12-15 20:55" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-15 20:55</span>
          <span class="news-item-title">“足球回来了！”奥哈拉对赫尔城球员的病毒式面具庆祝感到高兴</span>
          <span class="news-item-title-en">'Football is back!' O'Hara delights in Hull's viral mask celebrations</span>
          <span class="news-value-point">💡 杰米·奥哈拉（Jamie O'Hara）周一分享了他对赫尔城在对阵托特纳姆热刺的比赛中戴面具庆祝的喜悦之情，并宣称“足球回来了</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/videos/c98r7440xzgyo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="赫尔城在上半场抓住对手两次失误的机会，以2-0击败托特纳姆热刺，升至英超联赛第六位，并将不败纪录延长至五场比赛。守门员安东宁·金斯基在第 10 分钟的乌龙球之后，奥利·麦克伯尼又罚入一粒点球。" data-title="Hull punish Spurs&#39; early errors to extend unbeaten run" data-date="12-15 06:32" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-15 06:32</span>
          <span class="news-item-title">赫尔城抓住热刺开场失误，将不败纪录延续下去</span>
          <span class="news-item-title-en">Hull punish Spurs' early errors to extend unbeaten run</span>
          <span class="news-value-point">💡 赫尔城在上半场抓住对手两次失误的机会，以2-0击败托特纳姆热刺，升至英超联赛第六位，并将不败纪录延长至五场比赛</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13623943/roberto-de-zerbi-says-tottenham-gave-hull-a-big-gift-for-christmas-after-errors-from-antonin-kinsky-and-mohammed-kudus" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="罗伯托·德泽尔比表示，在安东宁·金斯基和穆罕默德·库杜斯的失误导致老虎队以 2-0 获胜的两粒进球后，托特纳姆热刺给了赫尔城一份“圣诞大礼”。" data-title="Carra says Spurs not ready to push on as De Zerbi laments Christmas &#39;gift&#39;" data-date="12-15 06:31" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-15 06:31</span>
          <span class="news-item-title">卡拉格表示热刺尚未做好前进的准备，德泽尔比则对圣诞“礼物”感到遗憾</span>
          <span class="news-item-title-en">Carra says Spurs not ready to push on as De Zerbi laments Christmas 'gift'</span>
          <span class="news-value-point">💡 罗伯托·德泽尔比表示，在安东宁·金斯基和穆罕默德·库杜斯的失误导致老虎队以 2-0 获胜的两粒进球后，托特纳姆热刺给了赫尔城一份“圣诞大礼”</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/watch/video/13623935/hull-city-2-0-spurs-premier-league-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="免费观看：英超联赛中赫尔城对阵托特纳姆热刺的精彩集锦。" data-title="Hull move sixth with big win over wasteful Spurs" data-date="12-15 06:09" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-15 06:09</span>
          <span class="news-item-title">赫尔城大胜浪费机会的热刺，升至第六名</span>
          <span class="news-item-title-en">Hull move sixth with big win over wasteful Spurs</span>
          <span class="news-value-point">💡 免费观看：英超联赛中赫尔城对阵托特纳姆热刺的精彩集锦</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/hull-city-vs-tottenham-hotspur/report/559589" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="爆冷门球队赫尔城在主场以2-0击败毫无建树的热刺，后者送给“老虎”两粒进球，使赫尔城升至英超第六名。" data-title="Toothless Tottenham hand Hull win as Tigers move up to sixth" data-date="12-15 06:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-15 06:00</span>
          <span class="news-item-title">托特纳姆队毫无建树，赫尔城队获胜，老虎队升至第六名</span>
          <span class="news-item-title-en">Toothless Tottenham hand Hull win as Tigers move up to sixth</span>
          <span class="news-value-point">💡 爆冷门球队赫尔城在主场以2-0击败毫无建树的热刺，后者送给“老虎”两粒进球，使赫尔城升至英超第六名</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13548674/hull-city-transfers-latest-news-rumours-and-gossip-live-updates-goals-and-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="McBurnie explains Hull&#39;s mask celebrations" data-title="McBurnie explains Hull&#39;s mask celebrations" data-date="12-15 05:11" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-15 05:11</span>
          <span class="news-item-title">麦克伯尼解释了赫尔的蒙面庆祝动作</span>
          <span class="news-item-title-en">McBurnie explains Hull's mask celebrations</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.theverge.com/gadgets/1056431/skylight-digital-calendar-15-inch-max-holiday-2026-sale-deal" target="_blank" rel="noopener" data-cat="zonghe" data-summary="无论您是在寻找实用的临时礼物，还是希望在2027年让自己的生活更加井井有条，Skylight Calendar 2都能派上用场。幸运的是，15英寸款已回落至历史最低价269.99美元（立减50美元）。" data-title="Skylight’s latest smart calendars have returned to their best price of the year" data-date="12-16 04:30" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-16 04:30</span>
          <span class="news-item-title">Skylight最新款智能日历已恢复至年度最优价格</span>
          <span class="news-item-title-en">Skylight’s latest smart calendars have returned to their best price of the year</span>
          <span class="news-value-point">💡 无论您是在寻找实用的临时礼物，还是希望在2027年让自己的生活更加井井有条，Skylight Calendar 2都能派上用场</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/15/well/fda-cancer-blood-test.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="以下是Grail的Galleri检测可以和不可以做的事情。" data-title="The F.D.A. Has Approved a Cancer-Detecting Blood Test. Should You Get One?" data-date="12-16 03:56" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-16 03:56</span>
          <span class="news-item-title">美国食品药品监督管理局（FDA）已批准一项癌症筛查血液检测。您应该去做吗？</span>
          <span class="news-item-title-en">The F.D.A. Has Approved a Cancer-Detecting Blood Test. Should You Get One?</span>
          <span class="news-value-point">💡 以下是Grail的Galleri检测可以和不可以做的事情</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/15/science/grail-galleri-blood-test-cancer-confusion.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="一项新获批准的癌症筛查检测可能会导致混淆，并对后续检测产生巨大需求。" data-title="Blood Test Risks Fruitless Hunts for Cancer, Experts Warn" data-date="12-16 03:43" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-16 03:43</span>
          <span class="news-item-title">专家警告：血液检测可能导致徒劳无功地寻找癌症</span>
          <span class="news-item-title-en">Blood Test Risks Fruitless Hunts for Cancer, Experts Warn</span>
          <span class="news-value-point">💡 一项新获批准的癌症筛查检测可能会导致混淆，并对后续检测产生巨大需求</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/gadgets/1056874/grand-theft-auto-vi-6-gta-playstation-5-ps5-deal-sale" target="_blank" rel="noopener" data-cat="zonghe" data-summary="您有PlayStation 5，但不知为何还没有《侠盗猎车手6》？我知道维恩图上的那个点——尽管它可能很小——是真实存在的，而这个Woot优惠就是为处于那个小区域的人准备的。该零售商正在提供《GTA VI》的数字代码。" data-title="Grand Theft Auto VI on PS5 is discounted for the first time" data-date="12-16 03:33" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-16 03:33</span>
          <span class="news-item-title">《侠盗猎车手 6》PS5 版首次打折</span>
          <span class="news-item-title-en">Grand Theft Auto VI on PS5 is discounted for the first time</span>
          <span class="news-value-point">💡 您有PlayStation 5，但不知为何还没有《侠盗猎车手6》</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/golf/news/12040/13624194/bryson-dechambeau-brought-golf-into-disrepute-with-antics-after-penalty-at-the-open-says-2026-champion-ryan-fox" target="_blank" rel="noopener" data-cat="zonghe" data-summary="英国公开赛冠军瑞安·福克斯（Ryan Fox）表示，布莱森·德尚博（Bryson DeChambeau）在7月于皇家伯克戴尔（Royal Birkdale）举行的赛事中因受到处罚而作出的反应，使高尔夫运动“蒙羞”。" data-title="Fox: DeChambeau brought golf into disrepute during Open penalty row" data-date="12-16 03:30" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-16 03:30</span>
          <span class="news-item-title">福克斯：德尚博在公开赛罚杆争议中令高尔夫蒙羞</span>
          <span class="news-item-title-en">Fox: DeChambeau brought golf into disrepute during Open penalty row</span>
          <span class="news-value-point">💡 英国公开赛冠军瑞安·福克斯（Ryan Fox）表示，布莱森·德尚博（Bryson DeChambeau）在7月于皇家伯克戴尔（Royal Bir…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/tech/1056900/bluesky-post-edit-button" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Bluesky目前正在测试一种编辑帖子的方法。该功能目前处于测试阶段，您可以通过“设置”&gt;“测试版功能”访问。编辑工具允许您在发布帖子后有五分钟的时间进行编辑。您只能更正帖文中的文本。同时" data-title="Bluesky gets an edit button" data-date="12-16 03:15" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-16 03:15</span>
          <span class="news-item-title">Bluesky推出编辑按钮</span>
          <span class="news-item-title-en">Bluesky gets an edit button</span>
          <span class="news-value-point">💡 Bluesky目前正在测试一种编辑帖子的方法</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/gadgets/1056533/anker-soundcore-liberty-5-pro-silent-hill-townfall-deal-sale" target="_blank" rel="noopener" data-cat="zonghe" data-summary="如果您正在寻找一款在语音通话方面表现出色的优质耳机，那么Soundcore Liberty 5 Pro正在亚马逊、百思买、沃尔玛以及Anker官网（使用优惠码WS7DV2TUCXHK）以129.99美元的优惠价格出售。这款出色的无线耳机" data-title="Soundcore’s excellent Liberty 5 Pro are matching their Black Friday low" data-date="12-16 03:04" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-16 03:04</span>
          <span class="news-item-title">Soundcore出色的Liberty 5 Pro耳机现已降至黑色星期五低价</span>
          <span class="news-item-title-en">Soundcore’s excellent Liberty 5 Pro are matching their Black Friday low</span>
          <span class="news-value-point">💡 如果您正在寻找一款在语音通话方面表现出色的优质耳机，那么Soundcore Liberty 5 Pro正在亚马逊、百思买、沃尔玛以及Anker官…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/entertainment/1056025/avenders-doomsday-kai-cenat-content-creators-streamers" target="_blank" rel="noopener" data-cat="zonghe" data-summary="尽管人们普遍坚持认为没有人有兴趣再看更多的漫威电影，但在本周五上映前，《复仇者联盟：末日》的热度一直在不断升温。和往常一样，该片的演员阵容一直在……" data-title="Of course the Avengers sat down with Kai Cenat" data-date="12-16 03:00" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-16 03:00</span>
          <span class="news-item-title">当然，复仇者联盟与Kai Cenat坐下来聊了聊。</span>
          <span class="news-item-title-en">Of course the Avengers sat down with Kai Cenat</span>
          <span class="news-value-point">💡 尽管人们普遍坚持认为没有人有兴趣再看更多的漫威电影，但在本周五上映前，《复仇者联盟：末日》的热度一直在不断升温</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/cricket/news/12040/13624096/big-money-psl-deals-pose-real-questions-for-cricket-with-harry-brook-reportedly-offered-multi-million-dollar-contract" target="_blank" rel="noopener" data-cat="zonghe" data-summary="巴基斯坦超级联赛正在大手笔砸钱，但英格兰白球队长哈里·布鲁克（Harry Brook）却分不到一分钱。" data-title="‘Money can’t buy memories’ - but PSL cash poses big questions for cricket" data-date="12-16 03:00" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-16 03:00</span>
          <span class="news-item-title">“金钱买不到回忆”——但巴基斯坦超级联赛的奖金却给板球运动带来了大问题</span>
          <span class="news-item-title-en">‘Money can’t buy memories’ - but PSL cash poses big questions for cricket</span>
          <span class="news-value-point">💡 巴基斯坦超级联赛正在大手笔砸钱，但英格兰白球队长哈里·布鲁克（Harry Brook）却分不到一分钱</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/boxing/news/12040/13624111/skye-nicolson-extends-deal-with-jake-pauls-most-valuable-promotions-as-she-looks-to-chase-undisputed-championship-glory" target="_blank" rel="noopener" data-cat="zonghe" data-summary="双级别世界冠军兼东京奥运会选手斯凯·尼科尔森（Skye Nicolson）已同意与杰克·保罗（Jake Paul）的Most Valuable Promotions（MVP）续签多年合同。" data-title="Nicolson extends MVP deal as she looks to win undisputed glory" data-date="12-16 03:00" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-16 03:00</span>
          <span class="news-item-title">尼科尔森延长了MVP合同，她希望赢得无可争议的荣誉</span>
          <span class="news-item-title-en">Nicolson extends MVP deal as she looks to win undisputed glory</span>
          <span class="news-value-point">💡 双级别世界冠军兼东京奥运会选手斯凯·尼科尔森（Skye Nicolson）已同意与杰克·保罗（Jake Paul）的Most Valuable …</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/games/1056824/meta-muse-windows-app" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Meta现正为其备受瞩目的AI代理Muse推出Windows版应用，您可以从Microsoft Store下载该应用。Meta 最初在 10 月份承诺，Windows 版 Muse 应用即将推出，而正式发布是在 Meta 承诺数月之后。" data-title="Muse AI now has a Windows app" data-date="12-16 02:46" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-16 02:46</span>
          <span class="news-item-title">Muse AI 现已推出 Windows 版应用程序</span>
          <span class="news-item-title-en">Muse AI now has a Windows app</span>
          <span class="news-value-point">💡 Meta现正为其备受瞩目的AI代理Muse推出Windows版应用，您可以从Microsoft Store下载该应用</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/15/us/arkansas-chief-justice-bar-exam-rigging-scandal.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="首席大法官卡伦·贝克（Karen Baker）在昨晚的一篇社交媒体帖文中为身陷丑闻漩涡的前法院行政官的权利进行了辩护。" data-title="Arkansas Chief Justice Breaks Silence on Bar Exam" data-date="12-16 02:45" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-16 02:45</span>
          <span class="news-item-title">阿肯色州首席大法官打破沉默，谈论律师资格考试</span>
          <span class="news-item-title-en">Arkansas Chief Justice Breaks Silence on Bar Exam</span>
          <span class="news-value-point">💡 首席大法官卡伦·贝克（Karen Baker）在昨晚的一篇社交媒体帖文中为身陷丑闻漩涡的前法院行政官的权利进行了辩护</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/042/521.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 16 日消息，苹果今日向 Vision Pro 用户推送了 visionOS 27.4 开发者预览版 Beta 更新（内部版本号：24N5531g），本次更新距离上次发布 Beta/RC 间隔 8 天。 需要注意的是，因苹果各区域节点服务器配置缓存问题，可能有些地方探测到升级更新的时间略有延迟，一般半小时内，不会太久。 本文由机器人发布，IT之家稍后将为大家带来具体更新内容。 附 visionOS 27 发布历史： 2026-12-15：visionOS 27.3 (24N311) 2026-12-08：visionOS 27.3 RC (24N310) 2026-12-01：visionOS 27.3 Beta 3 (24N5307a) 2026-11-17：visio" data-title="苹果 visionOS 27.4 开发者预览版 Beta 发布" data-date="12-16 02:15" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-16 02:15</span>
          <span class="news-item-title">苹果 visionOS 27.4 开发者预览版 Beta 发布</span>
          <span class="news-value-point">💡 IT之家 12 月 16 日消息，苹果今日向 Vision Pro 用户推送了 visionOS 27.4 开发者预览版 Beta 更新（内部版…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/042/520.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 16 日消息，苹果今日向 Mac 电脑用户推送了 macOS 27.4 开发者预览版 Beta 更新（内部版本号：26D5036g），本次更新距离上次发布 Beta/RC 间隔 8 天。 如何升级 iOS / iPadOS / watchOS / macOS 开发版和公测版？• 公开测试版：需注册 Apple Beta 版软件计划，之后通过【设置】【通用】【软件更新】【Beta 版更新】来升级；• 开发预览版：需登录注册苹果开发者计划，之后通过【设置】【通用】【软件更新】来升级。附苹果 iOS 历史固件下载大全：《苹果 iOS / iPadOS / macOS 固件下载 / 更新日志大全》 本文由机器人发布，IT之家稍后将为大家带来具体更新内容。 附 macOS 27 发" data-title="苹果 macOS 27.4 开发者预览版 Beta 发布" data-date="12-16 02:15" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-16 02:15</span>
          <span class="news-item-title">苹果 macOS 27.4 开发者预览版 Beta 发布</span>
          <span class="news-value-point">💡 IT之家 12 月 16 日消息，苹果今日向 Mac 电脑用户推送了 macOS 27.4 开发者预览版 Beta 更新（内部版本号：26D50…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/042/519.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="【点此直达升级教程】 IT之家 12 月 16 日消息，苹果今日向 iPhone 和 iPad 用户推送了 iOS/iPadOS 27.4 开发者预览版 Beta 更新（内部版本号：24D5036h），本次更新距离上次发布 Beta/RC 间隔 8 天。 如何升级 iOS / iPadOS / watchOS / macOS 开发版和公测版？• 公开测试版：需注册 Apple Beta 版软件计划，之后通过【设置】【通用】【软件更新】【Beta 版更新】来升级；• 开发预览版：需登录注册苹果开发者计划，之后通过【设置】【通用】【软件更新】来升级。附苹果 iOS 历史固件下载大全：《苹果 iOS / iPadOS / macOS 固件下载 / 更新日志大全》 本文由机器人发布，IT之家稍后将为" data-title="苹果 iOS/iPadOS 27.4 开发者预览版 Beta 发布" data-date="12-16 02:15" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-16 02:15</span>
          <span class="news-item-title">苹果 iOS/iPadOS 27.4 开发者预览版 Beta 发布</span>
          <span class="news-value-point">💡 【点此直达升级教程】 IT之家 12 月 16 日消息，苹果今日向 iPhone 和 iPad 用户推送了 iOS/iPadOS 27.4 开发…</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-16 04:56（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
