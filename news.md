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
      <span>2026-11-29 17:33 抓取更新</span>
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
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×19 · 天空体育×10</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.chinanews.com.cn/gn/2026/11-29/10739657.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="11月29日，中国海警位中国黄岩岛领海及周边区域开展执法巡查。11月份以来，中国海警持续加强黄岩岛领海及周边区域执法巡查，依法依规处置非法侵权船只，进一步强化有关海域管控，坚决维护国家领土主权和海洋权益。" data-title="中国海警位中国黄岩岛领海及周边区域执法巡查" data-date="11-29 17:19" data-source="中国新闻网">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
        <span class="hero-featured-date">🕒 11-29 17:19</span>
      </div>
      <h2 class="hero-featured-title">中国海警位中国黄岩岛领海及周边区域执法巡查</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.chinanews.com.cn/gn/2026/11-29/10739647.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="中新网南宁11月29日电(记者 蒋雪林)11月26日至29日，广西壮族自治区第十三次党代会在南宁举行。大会报告谋划未来五年发展，既有“向海图强”的开放雄心，也有“人工智能赋能”的产业布局，还有生态屏障、从严治党、文化出海等部署。“向海”“向新”“向绿”“向严”“向融”五个关键词，勾勒出这个中国南疆省区未来五年的发展轮廓。" data-title="广西谋划五年新局：五个关键词勾勒八桂未来" data-date="11-29 17:24" data-source="中国新闻网">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
      </div>
      <p class="hero-sub-title">广西谋划五年新局：五个关键词勾勒八桂未来</p>
    </a>
    <a class="hero-sub-card" href="https://www.bbc.co.uk/sport/football/articles/c60md827w38mo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="BBC体育专栏作家托尼·普利斯（Tony Pulis）解释了阿森纳和曼城在无球状态下的表现如何决定周日这两大英超豪门的对决。" data-title="Why counter-attacks will be crucial for Man City against Arsenal - Pulis" data-date="11-29 14:51" data-source="BBC">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-bbc">🇬🇧 BBC</span>
      </div>
      <p class="hero-sub-title">为什么反击对曼城对阵阿森纳的比赛至关重要——普利斯</p>
    </a>
    <a class="hero-sub-card" href="https://www.chinanews.com.cn/sh/2026/11-29/10739658.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="总台报道有反馈丨湖北成立联合调查组 对公安县丹水河受污染情况展开调查" data-title="湖北成立联合调查组 对公安县丹水河受污染情况展开调查" data-date="11-29 17:26" data-source="中国新闻网">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
      </div>
      <p class="hero-sub-title">湖北成立联合调查组 对公安县丹水河受污染情况展开调查</p>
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
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/11-29/10739657.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="11月29日，中国海警位中国黄岩岛领海及周边区域开展执法巡查。11月份以来，中国海警持续加强黄岩岛领海及周边区域执法巡查，依法依规处置非法侵权船只，进一步强化有关海域管控，坚决维护国家领土主权和海洋权益。" data-title="中国海警位中国黄岩岛领海及周边区域执法巡查" data-date="11-29 17:19" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-29 17:19</span>
          <span class="news-item-title">中国海警位中国黄岩岛领海及周边区域执法巡查</span>
          <span class="news-value-point">💡 11月29日，中国海警位中国黄岩岛领海及周边区域开展执法巡查</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/11-29/10739654.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网11月29日电 据“南部战区”微信公众号消息，11月29日，中国人民解放军南部战区组织海空兵力位中国黄岩岛领海领空及周边海空域开展战备警巡。黄岩岛是中国固有领土。11月份以来，战区部队组织海空兵力持续加强黄岩岛领海周边海空域巡逻警戒，进一步强化有关海空域管控力度，有力有效应对各类侵权挑衅行径，坚决捍卫国家主权安全，坚定维护南海地区和平稳定。" data-title="中国人民解放军南部战区位中国黄岩岛领海领空及周边区域组织战备警巡" data-date="11-29 17:15" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-29 17:15</span>
          <span class="news-item-title">中国人民解放军南部战区位中国黄岩岛领海领空及周边区域组织战备警巡</span>
          <span class="news-value-point">💡 中新网11月29日电 据“南部战区”微信公众号消息，11月29日，中国人民解放军南部战区组织海空兵力位中国黄岩岛领海领空及周边海空域开展战备警巡</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/11-29/10739644.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网马尼拉11月29日电 一架菲律宾航空公司客机29日在位于菲律宾首都马尼拉附近的尼诺伊·阿基诺国际机场紧急降落。受此影响，机场一条跑道临时关闭，部分入境航班备降克拉克国际机场。" data-title="菲律宾航空一架客机因故障紧急降落 马尼拉机场跑道临时关闭" data-date="11-29 17:00" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-29 17:00</span>
          <span class="news-item-title">菲律宾航空一架客机因故障紧急降落 马尼拉机场跑道临时关闭</span>
          <span class="news-value-point">💡 中新网马尼拉11月29日电 一架菲律宾航空公司客机29日在位于菲律宾首都马尼拉附近的尼诺伊·阿基诺国际机场紧急降落</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/11-29/10739641.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="新华社权威快报丨12月新规，一起来看" data-title="12月新规，一起来看" data-date="11-29 16:28" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-29 16:28</span>
          <span class="news-item-title">12月新规，一起来看</span>
          <span class="news-value-point">💡 新华社权威快报丨12月新规，一起来看</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/11-29/10739595.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网上海11月29日电 (记者 许婧)2014年底，李政道先生致信建议在上海交通大学建设一个对标丹麦玻尔研究所的前沿基础研究机构。2016年11月，李政道研究所正式成立。2026年11月28日，上海交通大学李政道研究所十周年高质量发展大会在李所天问厅举行。" data-title="开启基础科研新征程 李政道研究所迎来建所十周年" data-date="11-29 15:17" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-29 15:17</span>
          <span class="news-item-title">开启基础科研新征程 李政道研究所迎来建所十周年</span>
          <span class="news-value-point">💡 中新网上海11月29日电 (记者 许婧)2014年底，李政道先生致信建议在上海交通大学建设一个对标丹麦玻尔研究所的前沿基础研究机构</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/11-29/10739587.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社金边11月29日电 题：千年吴哥里的青春来信" data-title="千年吴哥里的青春来信" data-date="11-29 15:10" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-29 15:10</span>
          <span class="news-item-title">千年吴哥里的青春来信</span>
          <span class="news-value-point">💡 中新社金边11月29日电 题：千年吴哥里的青春来信</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/11-29/10739583.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京11月29日电 北京时间11月29日11时53分，长征六号丙遥三运载火箭在太原卫星发射中心发射升空，将天基云技术验证01星、02星，中科卫星12星、13星共4颗卫星送入预定轨道，飞行试验任务取得圆满成功。" data-title="一箭四星 长征六号丙遥三运载火箭发射成功" data-date="11-29 14:25" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-29 14:25</span>
          <span class="news-item-title">一箭四星 长征六号丙遥三运载火箭发射成功</span>
          <span class="news-value-point">💡 中新社北京11月29日电 北京时间11月29日11时53分，长征六号丙遥三运载火箭在太原卫星发射中心发射升空，将天基云技术验证01星、02星，中…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/11-29/10739564.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京11月29日电 (记者 孙自法)中国科学院空天信息创新研究院(空天院)11月29日向媒体发布消息说，作为天基云系列卫星的首组星，天基云技术验证01、02卫星当天在太原卫星发射中心由长征六号丙遥三运载火箭成功发射，卫星顺利进入预定轨道，标志着中国天基信息服务体系建设正式进入在轨验证阶段。" data-title="中国天基云技术验证双星成功发射 在轨验证天基信息服务体系建设" data-date="11-29 13:44" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-29 13:44</span>
          <span class="news-item-title">中国天基云技术验证双星成功发射 在轨验证天基信息服务体系建设</span>
          <span class="news-value-point">💡 中新网北京11月29日电 (记者 孙自法)中国科学院空天信息创新研究院(空天院)11月29日向媒体发布消息说，作为天基云系列卫星的首组星，天基云…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/11/29/world/europe/spain-election-what-to-know.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="在执政八年后，西班牙左翼总理佩德罗·桑切斯（Pedro Sánchez）正面临着来自保守派和极右翼阵营的强有力挑战。" data-title="Spain’s Far Right Could Break Through in Elections on Sunday: What to Know" data-date="11-29 13:01" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">11-29 13:01</span>
          <span class="news-item-title">西班牙极右翼政党可能在周日的选举中取得突破：你需要了解的要点</span>
          <span class="news-item-title-en">Spain’s Far Right Could Break Through in Elections on Sunday: What to Know</span>
          <span class="news-value-point">💡 在执政八年后，西班牙左翼总理佩德罗·桑切斯（Pedro Sánchez）正面临着来自保守派和极右翼阵营的强有力挑战</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/11-29/10739544.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网11月29日电 综合外媒报道，法国、澳大利亚、加拿大、比利时、卢森堡、挪威、波兰和英国八国外交部长28日发表联合声明，呼吁巴勒斯坦民族权力机构在2027年第一季度举行立法委员会选举和总统选举。此前，阿巴斯10月10日发布总统令，宣布将两场选举推迟至2027年9月11日同时举行。" data-title="八国外长发联合声明 呼吁巴勒斯坦于2027年第一季度举行选举" data-date="11-29 12:26" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-29 12:26</span>
          <span class="news-item-title">八国外长发联合声明 呼吁巴勒斯坦于2027年第一季度举行选举</span>
          <span class="news-value-point">💡 中新网11月29日电 综合外媒报道，法国、澳大利亚、加拿大、比利时、卢森堡、挪威、波兰和英国八国外交部长28日发表联合声明，呼吁巴勒斯坦民族权力…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/11-29/10739533.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网约翰内斯堡11月29日电 南非鲜食葡萄行业协会本周下调了截至2027年3月的出口季预测，目前预计葡萄产量将比上一季减少10%。协会表示，此次下调预期主要是因为天气条件导致葡萄提前采收，同时早熟葡萄品种的产量下降。" data-title="受厄尔尼诺与洪灾双重冲击 南非水果出口承压" data-date="11-29 12:10" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-29 12:10</span>
          <span class="news-item-title">受厄尔尼诺与洪灾双重冲击 南非水果出口承压</span>
          <span class="news-value-point">💡 中新网约翰内斯堡11月29日电 南非鲜食葡萄行业协会本周下调了截至2027年3月的出口季预测，目前预计葡萄产量将比上一季减少10%</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/11-29/10739530.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社圣保罗11月28日电 当地时间11月28日晚，2026年南美解放者杯决赛在乌拉圭首都蒙得维的亚举行。巴西帕尔梅拉斯队以1比0击败阿根廷拉普拉塔大学生队夺冠。" data-title="巴西帕尔梅拉斯队第四次夺得南美解放者杯冠军" data-date="11-29 12:10" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-29 12:10</span>
          <span class="news-item-title">巴西帕尔梅拉斯队第四次夺得南美解放者杯冠军</span>
          <span class="news-value-point">💡 中新社圣保罗11月28日电 当地时间11月28日晚，2026年南美解放者杯决赛在乌拉圭首都蒙得维的亚举行</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/11/28/world/middleeast/israel-netanyahu-eisenkot-unity-government.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="以色列总理本雅明·内塔尼亚胡表示，如果他们共同组建政府，他将让试图罢免他的加迪·艾森科特（Gadi Eisenkot）先担任总理。" data-title="Netanyahu, Under Pressure, Offers Rival Lead in Unity Government" data-date="11-29 07:27" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">11-29 07:27</span>
          <span class="news-item-title">内塔尼亚胡在压力之下，提议让对手在联合政府中担任领导职务</span>
          <span class="news-item-title-en">Netanyahu, Under Pressure, Offers Rival Lead in Unity Government</span>
          <span class="news-value-point">💡 以色列总理本雅明·内塔尼亚胡表示，如果他们共同组建政府，他将让试图罢免他的加迪·艾森科特（Gadi Eisenkot）先担任总理</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/11/28/world/middleeast/israeli-strike-kills-two-workers-at-gaza-clinic.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="该援助组织谴责对医疗设施的袭击，以色列则称这是一次定点打击，杀死了其称为哈马斯武装人员的保安人员。" data-title="Israeli Strike Kills 2 Workers at Gaza Clinic, Doctors Without Borders Says" data-date="11-29 01:58" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">11-29 01:58</span>
          <span class="news-item-title">无国界医生组织称，以色列空袭造成加沙诊所2名工作人员死亡</span>
          <span class="news-item-title-en">Israeli Strike Kills 2 Workers at Gaza Clinic, Doctors Without Borders Says</span>
          <span class="news-value-point">💡 该援助组织谴责对医疗设施的袭击，以色列则称这是一次定点打击，杀死了其称为哈马斯武装人员的保安人员</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/11-29/10739467.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京11月29日电(记者 李京统)中央机关及其直属机构2027年度考试录用公务员公共科目笔试今日举行。" data-title="2027国考今日开考：345万人报名过审，报录比97：1" data-date="11-29 00:29" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-29 00:29</span>
          <span class="news-item-title">2027国考今日开考：345万人报名过审，报录比97：1</span>
          <span class="news-value-point">💡 中新网北京11月29日电(记者 李京统)中央机关及其直属机构2027年度考试录用公务员公共科目笔试今日举行</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/11-29/10739647.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="中新网南宁11月29日电(记者 蒋雪林)11月26日至29日，广西壮族自治区第十三次党代会在南宁举行。大会报告谋划未来五年发展，既有“向海图强”的开放雄心，也有“人工智能赋能”的产业布局，还有生态屏障、从严治党、文化出海等部署。“向海”“向新”“向绿”“向严”“向融”五个关键词，勾勒出这个中国南疆省区未来五年的发展轮廓。" data-title="广西谋划五年新局：五个关键词勾勒八桂未来" data-date="11-29 17:24" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-29 17:24</span>
          <span class="news-item-title">广西谋划五年新局：五个关键词勾勒八桂未来</span>
          <span class="news-value-point">💡 中新网南宁11月29日电(记者 蒋雪林)11月26日至29日，广西壮族自治区第十三次党代会在南宁举行</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/034/169.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 11 月 29 日消息，11 月 27 日，星途 EX6 在 2026 第二十四届广州国际汽车展览会完成全球首秀，新车定位运动智混 SUV。据官方公布信息，星途 EX6 的长宽高分别为 4830/1920/1680mm，轴距为 2800mm，属中型 SUV。官方称其采用长轴距、短前后悬的宽体布局，配溜背轮廓。外观上，该车以“X”为统一视觉原点，配备星际之门 X 型日行灯、星河之光璀璨矩阵大灯与星际巡航双层扰流板。官方称设计灵感取自海洋冰川。座舱方面，星途 EX6 搭载 5nm 高通 8295P 芯片与 Carmind Pro 大模型，支持模糊语义理解、多轮自然对话与一键规划行程。音响为哈曼卡顿 23 扬声器方案，峰值功率 2620W；中控为 30 英寸 6K 低蓝光智慧屏，官方称已" data-title="奇瑞星途 EX6 广州车展全球首秀：搭载 1.5T 混动，支持城市 NOA" data-date="11-29 17:06" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">11-29 17:06</span>
          <span class="news-item-title">奇瑞星途 EX6 广州车展全球首秀：搭载 1.5T 混动，支持城市 NOA</span>
          <span class="news-value-point">💡 IT之家 11 月 29 日消息，11 月 27 日，星途 EX6 在 2026 第二十四届广州国际汽车展览会完成全球首秀，新车定位运动智混 S…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/034/158.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 11 月 29 日消息，MiniMax 昨日在公众号平台发文称，公司近期对内部最智能的模型进行逆向工程能力评估，发现它已具备规模化逆向工程的实力。不仅能自主编排多个智能体，对复杂闭源软件进行端到端的功能复刻（其工程规模与自动化程度远超单点人工分析）。面对代码混淆、虚拟化保护（IT之家注：VMP）等深度防护手段，它的分析能力也已超越人类专家水平。在测试中，MiniMax 选择了一款具有极高工程复杂度的知名二进制分析软件，进行克隆实验。在评估过程中，模型共编写了 200 万行 Rust 代码，完成了对该软件大部分功能的等价重构。实验生成的重写代码不仅实现了目标闭源软件的主要能力，其重编译生成的核心共享库，甚至能与原版程序实现二进制级别的接口兼容。MiniMax 向模型提供 Ghidra" data-title="MiniMax 披露内部模型逆向评估结果：用 Rust 重写复杂闭源软件主要功能" data-date="11-29 16:47" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">11-29 16:47</span>
          <span class="news-item-title">MiniMax 披露内部模型逆向评估结果：用 Rust 重写复杂闭源软件主要功能</span>
          <span class="news-value-point">💡 IT之家 11 月 29 日消息，MiniMax 昨日在公众号平台发文称，公司近期对内部最智能的模型进行逆向工程能力评估，发现它已具备规模化逆向…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/11-29/10739632.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="中新网郑州11月29日电 (记者 张楠)11月28日下午，2026年强网论坛“量超智融合计算及应用”分论坛在位于河南郑州的国家超算互联网核心节点举行。论坛上，中原首个“量超智融合计算系统”正式上线国家超算互联网平台并提供开放服务。该系统在全国范围内率先将量子真机与国产超算、智算整合为统一调度的混合算力底座。" data-title="中原首个“量超智融合计算系统”上线" data-date="11-29 16:33" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-29 16:33</span>
          <span class="news-item-title">中原首个“量超智融合计算系统”上线</span>
          <span class="news-value-point">💡 中新网郑州11月29日电 (记者 张楠)11月28日下午，2026年强网论坛“量超智融合计算及应用”分论坛在位于河南郑州的国家超算互联网核心节点…</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/11/513721.html" target="_blank" rel="noopener" data-cat="keji" data-summary="腾讯AI赛马：WorkBuddy已立" data-title="腾讯AI赛马：WorkBuddy已立" data-date="11-29 14:48" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">11-29 14:48</span>
          <span class="news-item-title">腾讯AI赛马：WorkBuddy已立</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/11/513695.html" target="_blank" rel="noopener" data-cat="keji" data-summary="“AI股神”167页内部信曝光：A社之外，皆为输家" data-title="“AI股神”167页内部信曝光：A社之外，皆为输家" data-date="11-29 14:37" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">11-29 14:37</span>
          <span class="news-item-title">“AI股神”167页内部信曝光：A社之外，皆为输家</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/11/513654.html" target="_blank" rel="noopener" data-cat="keji" data-summary="机器人也有“三折叠”了！明年量产进家庭" data-title="机器人也有“三折叠”了！明年量产进家庭" data-date="11-29 12:53" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">11-29 12:53</span>
          <span class="news-item-title">机器人也有“三折叠”了！明年量产进家庭</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/11/513627.html" target="_blank" rel="noopener" data-cat="keji" data-summary="怕是要被Claude给搅黄了" data-title="审稿人匿名的时代结束了！Claude一句话就能找出谁是谁" data-date="11-29 12:20" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">11-29 12:20</span>
          <span class="news-item-title">审稿人匿名的时代结束了！Claude一句话就能找出谁是谁</span>
          <span class="news-value-point">💡 怕是要被Claude给搅黄了</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/11/513611.html" target="_blank" rel="noopener" data-cat="keji" data-summary="马斯克：亟需反内鬼机制" data-title="刚刚，A社否认“投毒AI研究”：恩…Claude有时会犯错" data-date="11-29 11:30" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">11-29 11:30</span>
          <span class="news-item-title">刚刚，A社否认“投毒AI研究”：恩…Claude有时会犯错</span>
          <span class="news-value-point">💡 马斯克：亟需反内鬼机制</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/11/28/anthropic-denies-that-claude-is-trained-to-sabotage-work/" target="_blank" rel="noopener" data-cat="keji" data-summary="Anthropic 一直在努力应对有关该公司聊天机器人 Claude 正在破坏某些类型工作的指控。" data-title="Anthropic denies that Claude is ‘trained to sabotage work’" data-date="11-29 04:45" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">11-29 04:45</span>
          <span class="news-item-title">Anthropic否认Claude被“训练来破坏工作”</span>
          <span class="news-item-title-en">Anthropic denies that Claude is ‘trained to sabotage work’</span>
          <span class="news-value-point">💡 Anthropic 一直在努力应对有关该公司聊天机器人 Claude 正在破坏某些类型工作的指控</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/11/28/openais-new-countersuit-accuses-apple-of-unlawfully-pressuring-vendors/" target="_blank" rel="noopener" data-cat="keji" data-summary="在苹果今年夏天起诉OpenAI之后，OpenAI也以牙还牙，提起了反诉。" data-title="OpenAI’s new countersuit accuses Apple of ‘unlawfully pressuring vendors’" data-date="11-29 01:46" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">11-29 01:46</span>
          <span class="news-item-title">OpenAI 的新反诉指控苹果“非法向供应商施压”</span>
          <span class="news-item-title-en">OpenAI’s new countersuit accuses Apple of ‘unlawfully pressuring vendors’</span>
          <span class="news-value-point">💡 在苹果今年夏天起诉OpenAI之后，OpenAI也以牙还牙，提起了反诉</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/banned-nvidia-blackwell-ai-racks-surface-in-china-data-center-tied-to-usd14m-loan-and-alleged-spy-alice-huang" target="_blank" rel="noopener" data-cat="keji" data-summary="英伟达的Blackwell人工智能芯片被安装在一家与疑似间谍Alice Huang有关联的中国数据中心。尽管高性能AI服务器芯片受到出口管制，但情况仍是如此。" data-title="Banned Nvidia Blackwell AI racks surface in China — data center tied to $14M loan and alleged spy Alice Huang" data-date="11-28 23:22" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">11-28 23:22</span>
          <span class="news-item-title">被禁的Nvidia Blackwell AI机架在中国现身——数据中心与1400万美元贷款和涉嫌间谍活动的Alice Huang有关</span>
          <span class="news-item-title-en">Banned Nvidia Blackwell AI racks surface in China — data center tied to $14M loan and alleged spy Alice Huang</span>
          <span class="news-value-point">💡 英伟达的Blackwell人工智能芯片被安装在一家与疑似间谍Alice Huang有关联的中国数据中心</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/11/513577.html" target="_blank" rel="noopener" data-cat="keji" data-summary="这可能是有史以来，ROI（投资回报率）最高的个人博客。" data-title="200亿美元…史上最贵AI自媒体" data-date="11-28 22:38" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">11-28 22:38</span>
          <span class="news-item-title">200亿美元…史上最贵AI自媒体</span>
          <span class="news-value-point">💡 这可能是有史以来，ROI（投资回报率）最高的个人博客</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/11/513555.html" target="_blank" rel="noopener" data-cat="keji" data-summary="这两天转投Gemini的有福了！" data-title="谷歌Tibo亲授Gemini 4 Neon内部打开方式！第一步：删光旧规则" data-date="11-28 22:29" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">11-28 22:29</span>
          <span class="news-item-title">谷歌Tibo亲授Gemini 4 Neon内部打开方式！第一步：删光旧规则</span>
          <span class="news-value-point">💡 这两天转投Gemini的有福了</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/11/513535.html" target="_blank" rel="noopener" data-cat="keji" data-summary="国产芯片训千亿大模型，终于有人把施工图纸摊开了" data-title="刚刚，8192张升腾训出285B大模型！权重开源，32页训练手册全公开" data-date="11-28 22:12" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">11-28 22:12</span>
          <span class="news-item-title">刚刚，8192张升腾训出285B大模型！权重开源，32页训练手册全公开</span>
          <span class="news-value-point">💡 国产芯片训千亿大模型，终于有人把施工图纸摊开了</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c60md827w38mo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="BBC体育专栏作家托尼·普利斯（Tony Pulis）解释了阿森纳和曼城在无球状态下的表现如何决定周日这两大英超豪门的对决。" data-title="Why counter-attacks will be crucial for Man City against Arsenal - Pulis" data-date="11-29 14:51" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">11-29 14:51</span>
          <span class="news-item-title">为什么反击对曼城对阵阿森纳的比赛至关重要——普利斯</span>
          <span class="news-item-title-en">Why counter-attacks will be crucial for Man City against Arsenal - Pulis</span>
          <span class="news-value-point">💡 BBC体育专栏作家托尼·普利斯（Tony Pulis）解释了阿森纳和曼城在无球状态下的表现如何决定周日这两大英超豪门的对决</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/ck9q8yj9893do?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="阿森纳和曼城将在争冠大战中狭路相逢，但这场比赛最终可能毫无意义。" data-title="Arsenal v Man City: The title showdown that probably doesn&#39;t matter" data-date="11-29 14:25" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">11-29 14:25</span>
          <span class="news-item-title">阿森纳对曼城：可能无关紧要的冠军争夺战</span>
          <span class="news-item-title-en">Arsenal v Man City: The title showdown that probably doesn't matter</span>
          <span class="news-value-point">💡 阿森纳和曼城将在争冠大战中狭路相逢，但这场比赛最终可能毫无意义</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cmn4k7vdqx4vo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="随着进攻终于火力全开，利物浦的后防也显得更加稳固，安多尼·伊拉奥拉让球迷们重拾信心。正好赶上德比日。" data-title="Derby day arrives as Liverpool find belief again with Iraola" data-date="11-29 14:08" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">11-29 14:08</span>
          <span class="news-item-title">德比日即将到来，利物浦在伊拉奥拉的带领下重拾信心</span>
          <span class="news-item-title-en">Derby day arrives as Liverpool find belief again with Iraola</span>
          <span class="news-value-point">💡 随着进攻终于火力全开，利物浦的后防也显得更加稳固，安多尼·伊拉奥拉让球迷们重拾信心</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/rugby-union/news/12040/13617804/england-8-26-new-zealand-wasteful-ill-disciplined-did-steve-borthwicks-side-get-ahead-of-themselves" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="一周前，英格兰队以25分的优势全面、近乎完美地战胜全黑队，被誉为2027年橄榄球世界杯的夺冠热门。七天后，史蒂夫·博斯维克的球队以 18 分之差输给了同一个对手。" data-title="Wasteful, ill-disciplined - did England get ahead of themselves?" data-date="11-29 07:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">11-29 07:00</span>
          <span class="news-item-title">浪费、纪律涣散——英格兰是否过于自大？</span>
          <span class="news-item-title-en">Wasteful, ill-disciplined - did England get ahead of themselves?</span>
          <span class="news-value-point">💡 一周前，英格兰队以25分的优势全面、近乎完美地战胜全黑队，被誉为2027年橄榄球世界杯的夺冠热门</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13617797/manchester-united-get-worse-by-the-week-is-this-rock-bottom-or-can-new-levels-of-low-be-found-in-the-perils-of-the-premier-league-relegation-scrap" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="毛里西奥·波切蒂诺对这一切还很陌生。这不是他的错。但有人可能会说，从5月初到上周六，约书亚·齐尔克泽一直没有在英超联赛中首发，是有原因的。他不太行。" data-title="How much worse can it possibly get for Man Utd?" data-date="11-29 06:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">11-29 06:30</span>
          <span class="news-item-title">曼联的情况还能糟糕到什么地步？</span>
          <span class="news-item-title-en">How much worse can it possibly get for Man Utd?</span>
          <span class="news-value-point">💡 毛里西奥·波切蒂诺对这一切还很陌生</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13617797/manchester-united-get-worse-by-the-week-is-this-rock-bottom-or-can-new-levels-of-low-be-found-in-the-perils-of-the-premier-league-relegation-scrap" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="毛里西奥·波切蒂诺对这一切还很陌生。这不是他的错。但有人可能会说，从5月初到上周六，约书亚·齐尔克泽一直没有在英超联赛中首发，是有原因的。他不太行。" data-title="How much worse can it possibly get for Man Utd?" data-date="11-29 06:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">11-29 06:30</span>
          <span class="news-item-title">曼联的情况还能糟糕到什么地步？</span>
          <span class="news-item-title-en">How much worse can it possibly get for Man Utd?</span>
          <span class="news-value-point">💡 毛里西奥·波切蒂诺对这一切还很陌生</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/motherwell-vs-hibernian/report/558420" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="马瑟韦尔在菲尔公园球场以 3-0 的出色比分战胜了来自爱丁堡的希伯尼安，从而超越了对手，摆脱了苏格兰足球超级联赛的保级附加赛席位。" data-title="Motherwell seal comfortable win over Hibernian to climb out of bottom two" data-date="11-29 04:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">11-29 04:00</span>
          <span class="news-item-title">莫瑟威尔轻松战胜希伯尼安，摆脱垫底两名的位置</span>
          <span class="news-item-title-en">Motherwell seal comfortable win over Hibernian to climb out of bottom two</span>
          <span class="news-value-point">💡 马瑟韦尔在菲尔公园球场以 3-0 的出色比分战胜了来自爱丁堡的希伯尼安，从而超越了对手，摆脱了苏格兰足球超级联赛的保级附加赛席位</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cm782446d9n6o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="布伦特福德在结束了对曼联 89 年的客场胜利等待后，将目光投向了欧洲赛场。" data-title="Brentford aim for &#39;special things&#39; after ending 89-year Old Trafford wait" data-date="11-29 03:39" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">11-29 03:39</span>
          <span class="news-item-title">布伦特福德在结束了89年的老特拉福德等待后，瞄准了“特别的成就”</span>
          <span class="news-item-title-en">Brentford aim for 'special things' after ending 89-year Old Trafford wait</span>
          <span class="news-value-point">💡 布伦特福德在结束了对曼联 89 年的客场胜利等待后，将目光投向了欧洲赛场</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cq62pz0ew2kno?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="毛里西奥·波切蒂诺在担任曼联主教练后遭遇了噩梦般的开局，三场比赛失球 10 个。俱乐部有办法摆脱这种困境吗？" data-title="A defence fit for relegation - no Man Utd honeymoon for Pochettino" data-date="11-29 03:36" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">11-29 03:36</span>
          <span class="news-item-title">防守水平堪称降级球队——波切蒂诺在曼联没有蜜月期</span>
          <span class="news-item-title-en">A defence fit for relegation - no Man Utd honeymoon for Pochettino</span>
          <span class="news-value-point">💡 毛里西奥·波切蒂诺在担任曼联主教练后遭遇了噩梦般的开局，三场比赛失球 10 个</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/ipswich-town-vs-aston-villa/report/559559" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="伊普斯维奇两度落后，最终与阿斯顿维拉战成 2-2 平局，后者将英超联赛不败场次纪录延长至八场。" data-title="Ipswich twice fight back in exciting draw with Villa" data-date="11-29 03:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">11-29 03:30</span>
          <span class="news-item-title">伊普斯维奇在与阿斯顿维拉的精彩平局中两度扳平比分</span>
          <span class="news-item-title-en">Ipswich twice fight back in exciting draw with Villa</span>
          <span class="news-value-point">💡 伊普斯维奇两度落后，最终与阿斯顿维拉战成 2-2 平局，后者将英超联赛不败场次纪录延长至八场</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13575723/european-football-news-and-transfers-barcelona-real-madrid-psg-bayern-munich-latest-and-more" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Bayern struggle without Kane as Kimmich sent off in Hamburg draw" data-title="Bayern struggle without Kane as Kimmich sent off in Hamburg draw" data-date="11-29 03:01" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">11-29 03:01</span>
          <span class="news-item-title">基米希在汉堡平局中被罚下，拜仁在没有凯恩的情况下苦苦挣扎</span>
          <span class="news-item-title-en">Bayern struggle without Kane as Kimmich sent off in Hamburg draw</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13617771/mauricio-pochettino-admits-manchester-united-job-tougher-than-expected-after-second-successive-4-0-premier-league-thrashing" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼联主帅毛里西奥·波切蒂诺承认，在老特拉福德的工作“比预期的要艰难”，此前球队以 0-4 的耻辱性比分不敌布伦特福德，导致球队又将面临一个艰难的星期。" data-title="Pochettino admits Man Utd job is tougher than he expected" data-date="11-29 03:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">11-29 03:00</span>
          <span class="news-item-title">波切蒂诺承认，执教曼联比他想象的要难</span>
          <span class="news-item-title-en">Pochettino admits Man Utd job is tougher than he expected</span>
          <span class="news-value-point">💡 曼联主帅毛里西奥·波切蒂诺承认，在老特拉福德的工作“比预期的要艰难”，此前球队以 0-4 的耻辱性比分不敌布伦特福德，导致球队又将面临一个艰难的…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13617771/mauricio-pochettino-admits-manchester-united-job-tougher-than-expected-after-second-successive-4-0-premier-league-thrashing" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼联主帅毛里西奥·波切蒂诺承认，在老特拉福德的工作“比预期的要艰难”，此前球队以 0-4 的耻辱性比分不敌布伦特福德，导致球队又将面临一个艰难的星期。" data-title="Pochettino admits Man Utd job is tougher than he expected" data-date="11-29 03:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">11-29 03:00</span>
          <span class="news-item-title">波切蒂诺承认，执教曼联比他想象的要难</span>
          <span class="news-item-title-en">Pochettino admits Man Utd job is tougher than he expected</span>
          <span class="news-value-point">💡 曼联主帅毛里西奥·波切蒂诺承认，在老特拉福德的工作“比预期的要艰难”，此前球队以 0-4 的耻辱性比分不敌布伦特福德，导致球队又将面临一个艰难的…</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c60rk07wp22vo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在升至英超联赛第六名后，利兹联的球迷们开始憧憬欧洲赛场——但在主教练丹尼尔·法尔克的带领下，这支白衣军团的崛起背后有着怎样的故事？" data-title="From jeers to European dreams - how Farke transformed Leeds" data-date="11-29 02:51" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">11-29 02:51</span>
          <span class="news-item-title">从嘲笑到欧洲梦想——法尔克是如何改变利兹联的</span>
          <span class="news-item-title-en">From jeers to European dreams - how Farke transformed Leeds</span>
          <span class="news-value-point">💡 在升至英超联赛第六名后，利兹联的球迷们开始憧憬欧洲赛场——但在主教练丹尼尔·法尔克的带领下，这支白衣军团的崛起背后有着怎样的故事</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13541482/coventry-transfers-latest-news-rumours-and-gossip-live-updates-goals-and-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Coventry latest: Lampard defends switch to back three in Leeds defeat" data-title="Coventry latest: Lampard defends switch to back three in Leeds defeat" data-date="11-29 02:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">11-29 02:00</span>
          <span class="news-item-title">考文垂最新消息：兰帕德为在对阵利兹联的失利中改用三后卫阵容辩护</span>
          <span class="news-item-title-en">Coventry latest: Lampard defends switch to back three in Leeds defeat</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/11-29/10739658.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="总台报道有反馈丨湖北成立联合调查组 对公安县丹水河受污染情况展开调查" data-title="湖北成立联合调查组 对公安县丹水河受污染情况展开调查" data-date="11-29 17:26" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-29 17:26</span>
          <span class="news-item-title">湖北成立联合调查组 对公安县丹水河受污染情况展开调查</span>
          <span class="news-value-point">💡 总台报道有反馈丨湖北成立联合调查组 对公安县丹水河受污染情况展开调查</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/034/173.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 11 月 29 日消息，11 月 27 日，奇瑞星途 ES7 GT 跨界猎装轿跑亮相广州车展，与星途 ES7 组成性能豪华双子星。据介绍，星途 ES7 GT 定位跨界猎装轿跑，聚焦生活场景的拓展，以 Crossover 猎装姿态平衡运动操控与空间实用性，“荧光秘境”主题座舱可适配通勤、露营、长途旅行等多元场景，让用户不用在性能与生活之间做取舍。星途 ES7 定位性能轿跑，搭载高阶底盘与高性能动力，集中展现星途轿车的技术高度。两款车型共享家族设计基因，又通过差异化定位覆盖不同圈层用户，让性能豪华跳出小众标签，覆盖更广泛的出行需求。官方披露，星途 ES7 GT 拥有 1700km 综合续航、1000V 平台，充电 5 分钟续航 450km。此外，该车进行了欧洲顶级运动底盘调校，零百加速" data-title="奇瑞星途 ES7 GT 跨界猎装轿跑亮相广州车展，搭载 1000V 平台" data-date="11-29 17:26" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">11-29 17:26</span>
          <span class="news-item-title">奇瑞星途 ES7 GT 跨界猎装轿跑亮相广州车展，搭载 1000V 平台</span>
          <span class="news-value-point">💡 IT之家 11 月 29 日消息，11 月 27 日，奇瑞星途 ES7 GT 跨界猎装轿跑亮相广州车展，与星途 ES7 组成性能豪华双子星</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/11-29/10739633.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新社重庆11月29日电 题：三峡菊花香飘四海" data-title="（走进中国乡村）三峡菊花香飘四海" data-date="11-29 17:23" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-29 17:23</span>
          <span class="news-item-title">（走进中国乡村）三峡菊花香飘四海</span>
          <span class="news-value-point">💡 中新社重庆11月29日电 题：三峡菊花香飘四海</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/034/170.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 11 月 29 日消息，灵游坊昨日为《影之刃零》游戏推送 1.0304629 补丁更新。本次更新在设置中新增了“战斗辅助”分组及“自动强视角辅助”选项。并为 PC 版新增“鼠标切换锁定目标灵敏度”选项，可用于调整使用鼠标切换锁定目标时的灵敏度。官方表示，本次更新可能导致部分第三方 Mod 不兼容，建议已安装 Mod 的玩家在更新前先将其移除。若 Steam 显示的下载量明显高于预期，或更新后遇到游戏异常，请检查是否仍有残留的第三方 Mod；移除后可重试更新或重启游戏。此外如果更新后出现闪退或卡顿，可尝试清除着色器缓存。在 Steam 库中右键点击《影之刃零》，依次选择“管理”→“浏览本地文件”，进入 PBZ\ProjectPBZ\Saved\Cache 文件夹并删除其中的文件。重启" data-title="《影之刃零》游戏更新：降低内存占用、优化战斗自动锁定逻辑，修复大量错误" data-date="11-29 17:20" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">11-29 17:20</span>
          <span class="news-item-title">《影之刃零》游戏更新：降低内存占用、优化战斗自动锁定逻辑，修复大量错误</span>
          <span class="news-value-point">💡 IT之家 11 月 29 日消息，灵游坊昨日为《影之刃零》游戏推送 1.0304629 补丁更新</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/ssds/lexars-fast-4tb-gen-5-ssd-is-now-35-percent-off-this-cyber-monday-usd350-discount-makes-this-high-performance-drive-just-16-cents-per-gb" target="_blank" rel="noopener" data-cat="zonghe" data-summary="在“网络星期一”促销期间，这款Lexar 4TB NM1090 Pro固态硬盘可享350美元优惠，每GB价格仅为16美分。" data-title="Lexar&#39;s fast 4TB Gen 5 SSD is $350 off this Cyber Monday" data-date="11-29 17:14" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">11-29 17:14</span>
          <span class="news-item-title">Lexar的快速4TB Gen 5固态硬盘在今年网络星期一有350美元的优惠</span>
          <span class="news-item-title-en">Lexar's fast 4TB Gen 5 SSD is $350 off this Cyber Monday</span>
          <span class="news-value-point">💡 在“网络星期一”促销期间，这款Lexar 4TB NM1090 Pro固态硬盘可享350美元优惠，每GB价格仅为16美分</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/034/162.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 11 月 29 日消息，VAIO 最近在日本市场更新 S13 和 Pro PG 系列笔记本电脑。新品均采用英特尔 Wildcat Lake 平台，配备 13.3 英寸屏幕，重量不到 1kg。IT之家了解到，VAIO S13 提供酷睿 3 304、酷睿 5 320 和酷睿 7 350 处理器，最高可选配 32GB 板载 LPDDR5X 内存和 1TB SSD。面向商务市场的 Pro PG 采用酷睿 5 320 处理器、16GB 内存和 512GB SSD。同时，这两款笔记本均搭载 13.3 英寸防眩光屏幕，分辨率为 1920*1200，最低重量仅 976g。据 JEITA 3.0 测试标准，该系列笔记本的视频播放续航最长可达 14.5 小时，待机时间最长可达 27 小时。黑色版 S1" data-title="VAIO 更新 S13 和 Pro PG 笔记本：英特尔 Wildcat Lake 平台、重量不到 1kg" data-date="11-29 17:03" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">11-29 17:03</span>
          <span class="news-item-title">VAIO 更新 S13 和 Pro PG 笔记本：英特尔 Wildcat Lake 平台、重量不到 1kg</span>
          <span class="news-value-point">💡 IT之家 11 月 29 日消息，VAIO 最近在日本市场更新 S13 和 Pro PG 系列笔记本电脑</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/11-29/10739646.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="2025年1月，江苏新沂。一场车祸，让周其兵的大脑陷入混沌。" data-title="退役18年，他依然没下哨！" data-date="11-29 16:50" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-29 16:50</span>
          <span class="news-item-title">退役18年，他依然没下哨！</span>
          <span class="news-value-point">💡 2025年1月，江苏新沂</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/11/29/world/europe/alberto-nunez-feijoo-spain.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="民意调查显示，西班牙的右翼反对派很可能在周日的全国大选中获胜。这使主流保守派人士费约恩先生成为领导下一届政府的热门人选。" data-title="Who Is Alberto Núñez Feijóo, Spain’s Conservative Opposition Leader?" data-date="11-29 16:49" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">11-29 16:49</span>
          <span class="news-item-title">西班牙保守派反对党领袖阿尔韦托·努涅斯·费霍是谁？</span>
          <span class="news-item-title-en">Who Is Alberto Núñez Feijóo, Spain’s Conservative Opposition Leader?</span>
          <span class="news-value-point">💡 民意调查显示，西班牙的右翼反对派很可能在周日的全国大选中获胜</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/11-29/10739611.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新社南京11月29日电 题：南京大屠杀幸存者缺席的家祭：记忆传承永不停止" data-title="南京大屠杀幸存者缺席的家祭：记忆传承永不停止" data-date="11-29 16:07" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-29 16:07</span>
          <span class="news-item-title">南京大屠杀幸存者缺席的家祭：记忆传承永不停止</span>
          <span class="news-value-point">💡 中新社南京11月29日电 题：南京大屠杀幸存者缺席的家祭：记忆传承永不停止</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/live/news/cyber-monday-gaming-pc-deals-2026" target="_blank" rel="noopener" data-cat="zonghe" data-summary="最超值的网络星期一游戏电脑优惠现已上线。" data-title="Best Cyber Monday Gaming PC Deals live — the best RTX 5090, 5070, and 5060 gaming PCs, and more" data-date="11-29 16:03" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">11-29 16:03</span>
          <span class="news-item-title">超值“网购星期一”游戏电脑优惠现已上线——超值RTX 5090、5070和5060游戏电脑等</span>
          <span class="news-item-title-en">Best Cyber Monday Gaming PC Deals live — the best RTX 5090, 5070, and 5060 gaming PCs, and more</span>
          <span class="news-value-point">💡 最超值的网络星期一游戏电脑优惠现已上线</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/cricket/live-blog/12040/13617441/australia-vs-england-fourth-t20-live-latest-cricket-score-and-updates-from-the-sydney-cricket-ground-as-harry-brooks-side-target-series-win" target="_blank" rel="noopener" data-cat="zonghe" data-summary="England up scoring rate vs Australia on tricky Sydney pitch LIVE!" data-title="England up scoring rate vs Australia on tricky Sydney pitch LIVE!" data-date="11-29 15:55" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">11-29 15:55</span>
          <span class="news-item-title">英格兰在悉尼棘手的球场上对阵澳大利亚，得分率上升，正在直播！</span>
          <span class="news-item-title-en">England up scoring rate vs Australia on tricky Sydney pitch LIVE!</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/live/news/best-cyber-monday-3d-printer-deals" target="_blank" rel="noopener" data-cat="zonghe" data-summary="您已经可以购买的最佳网络星期一3D打印机优惠。" data-title="Best Cyber Monday 2026 3D Printer deals live" data-date="11-29 15:40" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">11-29 15:40</span>
          <span class="news-item-title">2026年网络星期一3D打印机超值优惠现已上线</span>
          <span class="news-item-title-en">Best Cyber Monday 2026 3D Printer deals live</span>
          <span class="news-value-point">💡 您已经可以购买的最佳网络星期一3D打印机优惠</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/live/news/best-cyber-monday-gaming-laptop-deals" target="_blank" rel="noopener" data-cat="zonghe" data-summary="在周一促销之前，您已经可以购买到的最超值的“网络星期一”游戏笔记本电脑。" data-title="Best Cyber Monday Gaming laptop deals live" data-date="11-29 15:28" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">11-29 15:28</span>
          <span class="news-item-title">最超值的网络星期一游戏笔记本电脑优惠现已上线</span>
          <span class="news-item-title-en">Best Cyber Monday Gaming laptop deals live</span>
          <span class="news-value-point">💡 在周一促销之前，您已经可以购买到的最超值的“网络星期一”游戏笔记本电脑</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/11-29/10739597.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网银川11月29日电 (记者 李佩珊 谢宇)冬日清晨的银川阅海湖，湖面泛着清亮的光，几只水鸟掠过水面，划开细碎的波纹，远处贺兰山积雪覆顶，轮廓清晰可辨。全长21.0975公里的阅海绿道近日实现全线闭环，这条串起湖岸的滨水慢行道成了银川市民冬日骑行的新去处，入冬以来的环湖骑行持续升温。" data-title="宁夏银川冬日骑行渐“热” 环湖绿道串起一城湖色" data-date="11-29 15:22" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-29 15:22</span>
          <span class="news-item-title">宁夏银川冬日骑行渐“热” 环湖绿道串起一城湖色</span>
          <span class="news-value-point">💡 中新网银川11月29日电 (记者 李佩珊 谢宇)冬日清晨的银川阅海湖，湖面泛着清亮的光，几只水鸟掠过水面，划开细碎的波纹，远处贺兰山积雪覆顶，轮…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/live/news/cyber-monday-deals-2026" target="_blank" rel="noopener" data-cat="zonghe" data-summary="科技产品和PC游戏硬件的最佳网络星期一优惠。" data-title="Best Cyber Monday 2026 tech and PC hardware deals live" data-date="11-29 15:18" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">11-29 15:18</span>
          <span class="news-item-title">2026年网络星期一科技产品和电脑硬件超值优惠正在进行中</span>
          <span class="news-item-title-en">Best Cyber Monday 2026 tech and PC hardware deals live</span>
          <span class="news-value-point">💡 科技产品和PC游戏硬件的最佳网络星期一优惠</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-11-29 17:33（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
