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
      <span>2026-12-25 23:00 抓取更新</span>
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
        <span class="channel-count">47</span>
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
        <span class="channel-count">2</span>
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
  <div class="ov-item"><span class="ov-num">47</span><span class="ov-label">今日动态</span></div>
  <div class="ov-item"><span class="ov-num">8</span><span class="ov-label">独立信源</span></div>
  <div class="ov-item"><span class="ov-num">4</span><span class="ov-label">覆盖频道</span></div>
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×21 · IT之家×10</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.chinanews.com.cn/gj/2026/12-25/10755095.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="近期，日本政府召开内阁会议，正式通过旨在进一步扩军备武的新版“安保三文件”。新版“安保三文件”名为“安保”实为扩军，扯下日本自我标榜的“和平国家”、“被动防卫”、“安全红利”三层遮羞布，暴露出高市内阁突破“专守防卫”、加速再军事化、冲击地区稳定的危险行径。" data-title="【国际3分钟】名为“安保”，实为扩军：日本新版“安保三文件”扯下了谁的遮羞布？" data-date="12-25 22:53" data-source="中国新闻网">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
        <span class="hero-featured-date">🕒 12-25 22:53</span>
      </div>
      <h2 class="hero-featured-title">【国际3分钟】名为“安保”，实为扩军：日本新版“安保三文件”扯下了谁的遮羞布？</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/streamer-clones-unreleased-indie-game-with-claude-in-20-minutes-spurring-backlash-what-if-i-stole-this-guys-game-dev-fears-more-ai-copycats-will-follow" target="_blank" rel="noopener" data-cat="keji" data-summary="xQc rips off an upcoming Steam game using Claude and has the original game&#39;s indie developer &quot;disappointed and stressed out&quot;" data-title="Streamer clones unreleased indie game with Claude in 20 minutes, spurring backlash — ‘What if I stole this guy’s game?’, dev fears more AI copycats will follow" data-date="12-25 21:29" data-source="Tom's Hardware">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
      </div>
      <p class="hero-sub-title">Streamer clones unreleased indie game with Claude in 20 minutes, spurring backlash — ‘What if I stole this guy’s game?’, dev fears more AI copycats will follow</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/football/live-blog/12040/13025491/aston-villa-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Aston Villa latest: Buendia pens new Villa deal" data-title="Aston Villa latest: Buendia pens new Villa deal" data-date="12-25 18:03" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">Aston Villa latest: Buendia pens new Villa deal</p>
    </a>
    <a class="hero-sub-card" href="https://www.tomshardware.com/pc-components/the-uks-best-boxing-day-tech-deals-at-amazon-argos-currys-very-and-more-huge-price-drops-on-gaming-pcs-3d-printers-laptops-and-peripherals" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Christmas gifting may be over with, so you can now guilt-free secure yourself a Boxing Day tech deal. Here&#39;s a list of the best discounts from retailers including UK outlets such as Amazon, Currys, Argos, Very, and more." data-title="The best Boxing Day tech deals at Amazon UK, Argos, Currys, Very, and more" data-date="12-25 23:00" data-source="Tom's Hardware">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
      </div>
      <p class="hero-sub-title">The best Boxing Day tech deals at Amazon UK, Argos, Currys, Very, and more</p>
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
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-25/10755095.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="近期，日本政府召开内阁会议，正式通过旨在进一步扩军备武的新版“安保三文件”。新版“安保三文件”名为“安保”实为扩军，扯下日本自我标榜的“和平国家”、“被动防卫”、“安全红利”三层遮羞布，暴露出高市内阁突破“专守防卫”、加速再军事化、冲击地区稳定的危险行径。" data-title="【国际3分钟】名为“安保”，实为扩军：日本新版“安保三文件”扯下了谁的遮羞布？" data-date="12-25 22:53" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-25 22:53</span>
          <span class="news-item-title">【国际3分钟】名为“安保”，实为扩军：日本新版“安保三文件”扯下了谁的遮羞布？</span>
          <span class="news-value-point">💡 近期，日本政府召开内阁会议，正式通过旨在进一步扩军备武的新版“安保三文件”</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-25/10754999.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网拉萨12月25日(西培多杰 周驿盟 张君)近日，西藏军区总医院抽组骨科、普通外科、心血管科、中医科、心理科、眼科、医学影像科等科室15名专家，其中包含多名解放军总医院代职专家，组成多学科医疗队，奔赴那曲市高原基层点位，开展为期5天巡回诊疗，把优质医疗服务送到一线战位。" data-title="西藏军区总医院：聚焦使命任务 真情服务官兵" data-date="12-25 22:27" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-25 22:27</span>
          <span class="news-item-title">西藏军区总医院：聚焦使命任务 真情服务官兵</span>
          <span class="news-value-point">💡 中新网拉萨12月25日(西培多杰 周驿盟 张君)近日，西藏军区总医院抽组骨科、普通外科、心血管科、中医科、心理科、眼科、医学影像科等科室15名专…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-25/10754990.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京12月25日电 (记者 孙自法)在12月上中旬举办的第十六届中国国际航空航天博览会(中国航展)上，中国自主研制的新一代大推力军用涡扇发动机“天山”首次公开亮相，备受瞩目。" data-title="探访“天山”发动机研制团队：多专业多学科多地域人才集结攻坚" data-date="12-25 22:24" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-25 22:24</span>
          <span class="news-item-title">探访“天山”发动机研制团队：多专业多学科多地域人才集结攻坚</span>
          <span class="news-value-point">💡 中新网北京12月25日电 (记者 孙自法)在12月上中旬举办的第十六届中国国际航空航天博览会(中国航展)上，中国自主研制的新一代大推力军用涡扇发…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-25/10754988.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网长沙12月25日电(付敬懿)中国国际友好城市联合会第六届理事会第二次会议25日在湖南长沙召开，会议总结了中国国际友好城市联合会2026年工作，对2027年重点工作作出安排部署。" data-title="中国国际友好城市联合会第六届理事会第二次会议在长沙召开" data-date="12-25 22:23" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-25 22:23</span>
          <span class="news-item-title">中国国际友好城市联合会第六届理事会第二次会议在长沙召开</span>
          <span class="news-value-point">💡 中新网长沙12月25日电(付敬懿)中国国际友好城市联合会第六届理事会第二次会议25日在湖南长沙召开，会议总结了中国国际友好城市联合会2026年工…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-25/10754975.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网银川12月25日电 (杨迪 李琪梁)记者25日从宁夏第四次全国农业普查现场登记新闻发布会上获悉，目前宁夏普查区划分、建筑物标绘、清查摸底、人员培训等各项前期准备全部完成，宁夏第四次全国农业普查现场登记将于2027年1月1日正式开启。" data-title="宁夏第四次全国农业普查现场登记将于2027年1月1日启动" data-date="12-25 22:17" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-25 22:17</span>
          <span class="news-item-title">宁夏第四次全国农业普查现场登记将于2027年1月1日启动</span>
          <span class="news-value-point">💡 中新网银川12月25日电 (杨迪 李琪梁)记者25日从宁夏第四次全国农业普查现场登记新闻发布会上获悉，目前宁夏普查区划分、建筑物标绘、清查摸底、…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-25/10754994.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网拉萨12月25日电 (卢鑫)拉萨市两级法院家事审判工作新闻发布会25日在拉萨召开。" data-title="拉萨市两级法院家事审判工作新闻发布会召开" data-date="12-25 22:15" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-25 22:15</span>
          <span class="news-item-title">拉萨市两级法院家事审判工作新闻发布会召开</span>
          <span class="news-value-point">💡 中新网拉萨12月25日电 (卢鑫)拉萨市两级法院家事审判工作新闻发布会25日在拉萨召开</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-25/10754965.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月25日电 据中国自然资源部消息，“深海一号”船携“蛟龙”号载人潜水器25日从深圳起航执行中国大洋101航次科学考察任务，赴中印度洋开展深海典型生境和生态环境综合调查。" data-title="探索印度洋“十字路口” 中国大洋101航次起航" data-date="12-25 22:09" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-25 22:09</span>
          <span class="news-item-title">探索印度洋“十字路口” 中国大洋101航次起航</span>
          <span class="news-value-point">💡 中新社北京12月25日电 据中国自然资源部消息，“深海一号”船携“蛟龙”号载人潜水器25日从深圳起航执行中国大洋101航次科学考察任务，赴中印度…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-25/10755039.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网广州12月25日电 (记者 程景伟)元旦、春节将至，为加强警示教育，广东省纪委监委25日对6起违反中央八项规定精神典型问题进行公开通报。具体如下：" data-title="广东省纪委监委通报六起违反中央八项规定精神典型问题" data-date="12-25 22:02" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-25 22:02</span>
          <span class="news-item-title">广东省纪委监委通报六起违反中央八项规定精神典型问题</span>
          <span class="news-value-point">💡 中新网广州12月25日电 (记者 程景伟)元旦、春节将至，为加强警示教育，广东省纪委监委25日对6起违反中央八项规定精神典型问题进行公开通报</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-25/10755048.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="一根直径0.2毫米的光纤，如何长成一座“世界光谷”？" data-title="追光五十年｜一根光纤，如何织就一座“世界光谷”" data-date="12-25 21:50" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-25 21:50</span>
          <span class="news-item-title">追光五十年｜一根光纤，如何织就一座“世界光谷”</span>
          <span class="news-value-point">💡 一根直径0.2毫米的光纤，如何长成一座“世界光谷”</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-25/10755056.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网杭州12月25日电 (钱晨菲)“在安全生产方面，‘十四五’期间，浙江全省生产安全事故起数、死亡人数较‘十三五’期间大幅下降，较大事故起数于2024年首次降至个位数，2025年保持个位数，创历史最低水平。”25日，浙江省“十五五”应急管理体系和能力建设规划新闻发布会在杭州举行，浙江省应急管理厅党委书记、厅长杨胜杰发布上述数据。" data-title="从“事后救”到“事前防”：浙江筑牢“十五五”安全防线" data-date="12-25 21:48" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-25 21:48</span>
          <span class="news-item-title">从“事后救”到“事前防”：浙江筑牢“十五五”安全防线</span>
          <span class="news-value-point">💡 中新网杭州12月25日电 (钱晨菲)“在安全生产方面，‘十四五’期间，浙江全省生产安全事故起数、死亡人数较‘十三五’期间大幅下降，较大事故起数于…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-25/10755025.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社金边12月25日电 (张堰林 杨强)“从今天起，ABA银行手机银行跨行转账单笔金额上限为500美元，本行账户之间的转账不受此限额影响。”柬埔寨ABA银行金边一处营业网点工作人员梅特·索菲娅25日接受记者采访时说。" data-title="多家银行系统遭入侵 柬埔寨国家银行实施临时转账限额" data-date="12-25 21:24" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-25 21:24</span>
          <span class="news-item-title">多家银行系统遭入侵 柬埔寨国家银行实施临时转账限额</span>
          <span class="news-value-point">💡 中新社金边12月25日电 (张堰林 杨强)“从今天起，ABA银行手机银行跨行转账单笔金额上限为500美元，本行账户之间的转账不受此限额影响</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-25/10755029.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社加德满都12月25日电 (记者 崔楠)“生命·自然·传承”西藏和平解放75周年图片国际巡展尼泊尔站25日在位于加德满都的尼泊尔中国文化中心开幕。" data-title="【科教文卫】西藏和平解放75周年图片国际巡展尼泊尔站开幕" data-date="12-25 21:23" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-25 21:23</span>
          <span class="news-item-title">【科教文卫】西藏和平解放75周年图片国际巡展尼泊尔站开幕</span>
          <span class="news-value-point">💡 中新社加德满都12月25日电 (记者 崔楠)“生命·自然·传承”西藏和平解放75周年图片国际巡展尼泊尔站25日在位于加德满都的尼泊尔中国文化中心…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-25/10755042.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网吉隆坡12月25日电 (记者 刘育英)马来西亚航空业扩张势头明显，预计2026年全年将有17家新航空公司在马来西亚投入运营，进一步强化马来西亚同全球各地的航空网络联通。" data-title="马来西亚2026年预计迎来17家新航空公司 着力打造亚太航空枢纽" data-date="12-25 21:22" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-25 21:22</span>
          <span class="news-item-title">马来西亚2026年预计迎来17家新航空公司 着力打造亚太航空枢纽</span>
          <span class="news-value-point">💡 中新网吉隆坡12月25日电 (记者 刘育英)马来西亚航空业扩张势头明显，预计2026年全年将有17家新航空公司在马来西亚投入运营，进一步强化马来…</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cw1mml1m0yedo/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="shizheng" data-summary="乌克兰苏梅附近的部队人员向BBC表示，若俄军显露出准备发动攻击的迹象，他们将毫不犹豫地采取行动。" data-title="“我们时刻保持战斗警戒”：停火协议下 乌克兰前线的不安圣诞" data-date="12-25 20:39" data-source="BBC">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-25 20:39</span>
          <span class="news-item-title">“我们时刻保持战斗警戒”：停火协议下 乌克兰前线的不安圣诞</span>
          <span class="news-value-point">💡 乌克兰苏梅附近的部队人员向BBC表示，若俄军显露出准备发动攻击的迹象，他们将毫不犹豫地采取行动</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-25/10754813.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月25日电 据美联社25日报道，美国总统特朗普在平安夜与美军官兵通话时谈到委内瑞拉和伊朗，并称美国正在伊朗“取得一场巨大的胜利”。" data-title="特朗普平安夜谈伊朗和委内瑞拉：我们正取得一场巨大的胜利" data-date="12-25 16:10" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-25 16:10</span>
          <span class="news-item-title">特朗普平安夜谈伊朗和委内瑞拉：我们正取得一场巨大的胜利</span>
          <span class="news-value-point">💡 中新网12月25日电 据美联社25日报道，美国总统特朗普在平安夜与美军官兵通话时谈到委内瑞拉和伊朗，并称美国正在伊朗“取得一场巨大的胜利”</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/streamer-clones-unreleased-indie-game-with-claude-in-20-minutes-spurring-backlash-what-if-i-stole-this-guys-game-dev-fears-more-ai-copycats-will-follow" target="_blank" rel="noopener" data-cat="keji" data-summary="xQc rips off an upcoming Steam game using Claude and has the original game&#39;s indie developer &quot;disappointed and stressed out&quot;" data-title="Streamer clones unreleased indie game with Claude in 20 minutes, spurring backlash — ‘What if I stole this guy’s game?’, dev fears more AI copycats will follow" data-date="12-25 21:29" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-25 21:29</span>
          <span class="news-item-title">Streamer clones unreleased indie game with Claude in 20 minutes, spurring backlash — ‘What if I stole this guy’s game?’, dev fears more AI copycats will follow</span>
          <span class="news-value-point">💡 xQc rips off an upcoming Steam game using Claude and has the original ga…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/nepal-based-ai-lab-squeezes-a-text-to-speech-model-into-a-single-qr-code-all-2-795-bytes-load-from-the-square-itself-with-no-model-download" target="_blank" rel="noopener" data-cat="keji" data-summary="Ampixa Labs has fit its open-source sanoTTS text-to-speech model, all 8,979 parameters of it, into one 2,795-byte QR code." data-title="AI lab crams an entire text-to-speech AI into a 2,795-byte QR code — 2.5-bit compression shrinks the 8,979-parameter model, no download required" data-date="12-25 21:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-25 21:00</span>
          <span class="news-item-title">AI lab crams an entire text-to-speech AI into a 2,795-byte QR code — 2.5-bit compression shrinks the 8,979-parameter model, no download required</span>
          <span class="news-value-point">💡 Ampixa Labs has fit its open-source sanoTTS text-to-speech model, all 8,…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/policy/trump-to-sign-sweeping-ai-chip-and-tool-export-bill-despite-economic-warnings-calls-it-unnecessary-as-china-threatens-resolute-countermeasures" target="_blank" rel="noopener" data-cat="keji" data-summary="President Trump said that the bill would hurt the U.S. economy." data-title="Trump to sign sweeping AI chip and tool export bill despite economic warnings" data-date="12-25 20:37" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-25 20:37</span>
          <span class="news-item-title">Trump to sign sweeping AI chip and tool export bill despite economic warnings</span>
          <span class="news-value-point">💡 President Trump said that the bill would hurt the U.S. economy.</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/worlds-largest-chip-is-wearing-out-far-faster-than-cerebras-told-investors-lawsuit-alleges-short-seller-pegs-real-lifespan-at-1-5-to-2-5-years-wafer-scale-system-measured-idling-at-80-percent-of-its-rated-power-versus-20-percent-for-nvidia-gpus" target="_blank" rel="noopener" data-cat="keji" data-summary="A lawsuit alleges that Cerebras’ wafer-scale AI chips wear out far faster than its IPO filings represented." data-title="World’s largest AI chip is wearing out far faster than Cerebras told investors, lawsuit alleges" data-date="12-25 20:30" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-25 20:30</span>
          <span class="news-item-title">World’s largest AI chip is wearing out far faster than Cerebras told investors, lawsuit alleges</span>
          <span class="news-value-point">💡 A lawsuit alleges that Cerebras’ wafer-scale AI chips wear out far faste…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/ai-artificial-intelligence/1057707/jensen-huang-founder-myth" target="_blank" rel="noopener" data-cat="keji" data-summary="It was such a transparently bad idea to put Jensen Huang back in charge of Nvidia that I was amused that anyone would advocate for it, and surprised the board actually did it. But Huang himself wanted it - his post about being willing to come back signaled his regret at resigning, and he got […]" data-title="Jensen Huang and the dark side of the founder myth" data-date="12-25 20:00" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-25 20:00</span>
          <span class="news-item-title">Jensen Huang and the dark side of the founder myth</span>
          <span class="news-value-point">💡 It was such a transparently bad idea to put Jensen Huang back in charge …</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/25/world/europe/pope-leo-christmas-speech.html" target="_blank" rel="noopener" data-cat="keji" data-summary="During and after the Vatican’s Christmas Day Mass, Leo XIV highlighted the plight of children in war zones and warned about artificial intelligence." data-title="Pope Leo, at Christmas, Tells Humanity to ‘Rediscover the Meaning of Life’" data-date="12-25 19:54" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-25 19:54</span>
          <span class="news-item-title">Pope Leo, at Christmas, Tells Humanity to ‘Rediscover the Meaning of Life’</span>
          <span class="news-value-point">💡 During and after the Vatican’s Christmas Day Mass, Leo XIV highlighted t…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/047/537.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 25 日消息，努比亚 WATCH GT Pro 智能手表今日上架京东努比亚京东自营旗舰店，页面标价 799 元，预约于 12 月 25 日 16:00 开启，12 月 31 日 10:00 进入抢购。IT之家从商品页面获悉，该产品采用圆形表盘，表圈为金属材质，侧边设有碳纤维纹理饰板与带红色饰圈的功能旋钮。新品搭载 1.43 英寸 AMOLED 大屏，分辨率 466*466，PPI 达到 326，视觉占比 87%。新品搭载 450mAh 电池，最长使用续航天数达 30 天，经典使用 12 天，支持 100+ 运动模式。健康方面，新品还支持睡眠监测、血氧监测、心率监测等功能；搭载定制健康大模型数据库，AI 智能生成个人健康大模型数据，AI 智能生产个人健身计划、饮食建议等。京" data-title="799 元：努比亚智能手表 WATCH GT Pro 上架预约，30 天长续航" data-date="12-25 15:56" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-25 15:56</span>
          <span class="news-item-title">799 元：努比亚智能手表 WATCH GT Pro 上架预约，30 天长续航</span>
          <span class="news-value-point">💡 IT之家 12 月 25 日消息，努比亚 WATCH GT Pro 智能手表今日上架京东努比亚京东自营旗舰店，页面标价 799 元，预约于 12…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/047/520.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 25 日消息，腾讯云今日发文，介绍与 MiniMax 在大模型研发领域的最新合作进展。腾讯云表示，今年随着 MiniMax 从 M2.5 一路迭代至 M4，在这几代大模型的后训练过程中，MiniMax 在腾讯云上累计创建的沙箱规模超过十亿级。最多的一天，创建了超过上千万个。每个沙箱就是一台独立的虚拟计算机，大模型在里面编写代码、运行程序、操作浏览器、调用工具，在一次次尝试与反馈中提升解决复杂任务的能力。据介绍，围绕多代大模型的研发需求，腾讯云重构了沙箱底层的调度、网络和存储架构，将多个资源交付环节的耗时从秒级缩短至毫秒级。IT之家获悉，目前腾讯云 AgentRuntime 已实现 60 毫秒启动，异构镜像场景下每分钟可创建 16 万个沙箱，同构镜像场景下每分钟可创建 60" data-title="MiniMax 在腾讯云上累计创建沙箱规模超十亿级，单日峰值超千万个" data-date="12-25 15:48" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-25 15:48</span>
          <span class="news-item-title">MiniMax 在腾讯云上累计创建沙箱规模超十亿级，单日峰值超千万个</span>
          <span class="news-value-point">💡 IT之家 12 月 25 日消息，腾讯云今日发文，介绍与 MiniMax 在大模型研发领域的最新合作进展</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/047/517.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 25 日消息，海康存储 (HIKSEMI) 昨日在 2026 年度客户答谢会上发布了旗下子品牌翊动 (YUIDOM)。该子品牌同时面向行业客户及终端消费者，旨在为下游提供可靠稳定、高性价比的存储产品。与此同时，海康存储主品牌则负责高端旗舰等级。翊动与海康存储主品牌共享供应链资源、研发制造经验和销售服务体系，主打品质稳定、供货可靠、服务到位、成本优势。其首批产品包括固态硬盘 (2.5&quot; &amp; M.2)、microSD 存储卡、eMMC 嵌入式闪存等。IT之家注意到，海康存储还开发了整合计算、存储、模型的本地 AI 模组，计划基于这一设计推出算力模组、Pocket AI、AI Box 和 AI 服务器四种产品形态。" data-title="海康存储发布子品牌翊动，瞄准性价比存储器市场" data-date="12-25 15:44" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-25 15:44</span>
          <span class="news-item-title">海康存储发布子品牌翊动，瞄准性价比存储器市场</span>
          <span class="news-value-point">💡 IT之家 12 月 25 日消息，海康存储 (HIKSEMI) 昨日在 2026 年度客户答谢会上发布了旗下子品牌翊动 (YUIDOM)</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/519501.html" target="_blank" rel="noopener" data-cat="keji" data-summary="腾讯云联合MiniMax完成20余项沙箱优化，为大模型强化学习提速" data-title="腾讯云联合MiniMax完成20余项沙箱优化，为大模型强化学习提速" data-date="12-25 15:33" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-25 15:33</span>
          <span class="news-item-title">腾讯云联合MiniMax完成20余项沙箱优化，为大模型强化学习提速</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/047/514.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 25 日消息，日本游戏媒体《Fami 通》今日发布对 SNK 副总裁兼开发负责人小田泰之，以及首席发行官（CPO）奥赞 · 科乔卢的专访。IT之家从报道获悉，为实现“第二个黄金期”，SNK 正在全公司范围内开展约 200 人规模的人才招聘，范围涵盖游戏开发、全球发行及 IP 跨媒体拓展等领域。开发业务方面，小田泰之表示，公司未来仍以格斗游戏和《合金弹头》系列为核心，同时也在推进将休眠老 IP 以现代形式重新推出的项目，目前有多个面向未来数年的中大型项目正在同步开发。此次开发部门招聘覆盖游戏设计、程序、美术、音效四大类全部开发职种，以及质量保证（QA）、本地化和平台送审等支持岗位，并计划将东京与大阪工作室联动协同运作，其中负责休眠 IP 重启的团队目前设在东京。小田泰之提到" data-title="SNK 计划招聘约 200 人，主攻格斗游戏和《合金弹头》、并拟重启老 IP" data-date="12-25 15:32" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-25 15:32</span>
          <span class="news-item-title">SNK 计划招聘约 200 人，主攻格斗游戏和《合金弹头》、并拟重启老 IP</span>
          <span class="news-value-point">💡 IT之家 12 月 25 日消息，日本游戏媒体《Fami 通》今日发布对 SNK 副总裁兼开发负责人小田泰之，以及首席发行官（CPO）奥赞 · …</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/519486.html" target="_blank" rel="noopener" data-cat="keji" data-summary="Adam之父也差点丢饭碗" data-title="卡帕西遭Hermes主创怒怼！Anthropic被曝限制员工参与开放AI研究" data-date="12-25 15:27" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-25 15:27</span>
          <span class="news-item-title">卡帕西遭Hermes主创怒怼！Anthropic被曝限制员工参与开放AI研究</span>
          <span class="news-value-point">💡 Adam之父也差点丢饭碗</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/519436.html" target="_blank" rel="noopener" data-cat="keji" data-summary="模型、MCP、Agent三大网关合一" data-title="腾讯云AI网关新版本发布，云原生服务治理能力延伸至Agent时代" data-date="12-25 14:04" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-25 14:04</span>
          <span class="news-item-title">腾讯云AI网关新版本发布，云原生服务治理能力延伸至Agent时代</span>
          <span class="news-value-point">💡 模型、MCP、Agent三大网关合一</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/519396.html" target="_blank" rel="noopener" data-cat="keji" data-summary="范式智能团队发布并开源端侧机器人规划模型 Phai-E1" data-title="范式智能PhanthyMotus接入4B端侧Planner Phai-E1，官方称无网环境可逼近GPT-6.3 Astra级机器人规划" data-date="12-25 11:44" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-25 11:44</span>
          <span class="news-item-title">范式智能PhanthyMotus接入4B端侧Planner Phai-E1，官方称无网环境可逼近GPT-6.3 Astra级机器人规划</span>
          <span class="news-value-point">💡 范式智能团队发布并开源端侧机器人规划模型 Phai-E1</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/519354.html" target="_blank" rel="noopener" data-cat="keji" data-summary="17个Agent，自己把婚结了、娃养了" data-title="OpenAI曝光AI婚礼内幕！写中文情书，办仙侠婚礼，首席科学家也去搂席了" data-date="12-25 09:13" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-25 09:13</span>
          <span class="news-item-title">OpenAI曝光AI婚礼内幕！写中文情书，办仙侠婚礼，首席科学家也去搂席了</span>
          <span class="news-value-point">💡 17个Agent，自己把婚结了、娃养了</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">2 条</span>
    </div>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13025491/aston-villa-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Aston Villa latest: Buendia pens new Villa deal" data-title="Aston Villa latest: Buendia pens new Villa deal" data-date="12-25 18:03" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-25 18:03</span>
          <span class="news-item-title">Aston Villa latest: Buendia pens new Villa deal</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/rugby-union/news/12040/13627319/england-rugby-union-kyle-sinckler-eligible-for-2027-world-cup-after-joining-saracens-from-french-club-toulon" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="凯尔·辛克勒（Kyle Sinckler）在与萨拉森队签约2027/28赛季后，已具备参加明年英格兰橄榄球世界杯的资格。" data-title="Sinckler eligible for England at 2027 World Cup after joining Saracens" data-date="12-25 01:25" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-25 01:25</span>
          <span class="news-item-title">辛克勒加盟萨拉森队后有资格代表英格兰参加 2027 年世界杯</span>
          <span class="news-item-title-en">Sinckler eligible for England at 2027 World Cup after joining Saracens</span>
          <span class="news-value-point">💡 凯尔·辛克勒（Kyle Sinckler）在与萨拉森队签约2027/28赛季后，已具备参加明年英格兰橄榄球世界杯的资格</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/the-uks-best-boxing-day-tech-deals-at-amazon-argos-currys-very-and-more-huge-price-drops-on-gaming-pcs-3d-printers-laptops-and-peripherals" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Christmas gifting may be over with, so you can now guilt-free secure yourself a Boxing Day tech deal. Here&#39;s a list of the best discounts from retailers including UK outlets such as Amazon, Currys, Argos, Very, and more." data-title="The best Boxing Day tech deals at Amazon UK, Argos, Currys, Very, and more" data-date="12-25 23:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-25 23:00</span>
          <span class="news-item-title">The best Boxing Day tech deals at Amazon UK, Argos, Currys, Very, and more</span>
          <span class="news-value-point">💡 Christmas gifting may be over with, so you can now guilt-free secure you…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-25/10754992.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网哈尔滨12月25日电 (韩雪)25日，黑龙江省召开新闻发布会，介绍2026—2030年新一轮妇女、儿童发展规划相关情况。规划对接国家妇女儿童发展纲要，立足省情增设本土指标，聚焦托育、教育公平、女性权益、基层参与等民生重点。" data-title="黑龙江发布新一轮妇女儿童发展规划 多项指标设置优于国家纲要目标" data-date="12-25 22:28" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-25 22:28</span>
          <span class="news-item-title">黑龙江发布新一轮妇女儿童发展规划 多项指标设置优于国家纲要目标</span>
          <span class="news-value-point">💡 中新网哈尔滨12月25日电 (韩雪)25日，黑龙江省召开新闻发布会，介绍2026—2030年新一轮妇女、儿童发展规划相关情况</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-25/10755084.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网云南玉溪12月25日电 (记者 韩帅南)25日，云南省玉溪市江川区望海码头人声喧腾，一声鸣枪，40艘渔船划破星云湖碧波，第十九届开渔系列活动暨高原湖泊水产品交易会正式启幕。生态捕捞、鲜鱼交易、铜器展览、文艺展演等活动接连登场，湖鲜与铜韵交融。" data-title="铜韵伴渔歌 云南江川第十九届开渔系列活动启幕" data-date="12-25 22:25" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-25 22:25</span>
          <span class="news-item-title">铜韵伴渔歌 云南江川第十九届开渔系列活动启幕</span>
          <span class="news-value-point">💡 中新网云南玉溪12月25日电 (记者 韩帅南)25日，云南省玉溪市江川区望海码头人声喧腾，一声鸣枪，40艘渔船划破星云湖碧波，第十九届开渔系列活…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-25/10754989.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网北京12月25日电 (记者 张素)记者从中国乡村发展基金会获悉，截至目前，“童伴妈妈”项目已覆盖四川、贵州、云南等14省(市)156县(市、区)1987村，惠及95万余名乡村儿童。" data-title="“童伴妈妈”惠及95万余名乡村儿童 专家建言推动多方共创共建" data-date="12-25 22:25" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-25 22:25</span>
          <span class="news-item-title">“童伴妈妈”惠及95万余名乡村儿童 专家建言推动多方共创共建</span>
          <span class="news-value-point">💡 中新网北京12月25日电 (记者 张素)记者从中国乡村发展基金会获悉，截至目前，“童伴妈妈”项目已覆盖四川、贵州、云南等14省(市)156县(市…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/047/750.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 25 日消息，博主 @SugarDesign 今日分享了两张蔚来乐道 L70 新谍照，有望采用全新设计语言。IT之家注意到，这款新车依旧为 SUV 序列，车顶配备激光雷达，预计将支持高阶辅助驾驶。目前蔚来旗下乐道品牌已经推出 L60、L80、L90 等车型，乐道 L70 将填补车型空白，为消费者带来更多选择。作为参考，目前在售的新乐道 L60 于今年 6 月上市，该车提供 Pro、Max+、Ultra+ 三款配置，整车购买方案 19.28 万-22.28 万元，租电方案 13.58 万-16.58 万元。该车长宽高分别为 4828/1930/1616mm，轴距 2950mm，定位中型 SUV。▲ 乐道 L60新乐道 L60 搭载 17.3 英寸 3K 后排吸顶式折叠屏，增" data-title="蔚来乐道 L70 新谍照曝光，有望采用全新设计语言" data-date="12-25 22:21" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-25 22:21</span>
          <span class="news-item-title">蔚来乐道 L70 新谍照曝光，有望采用全新设计语言</span>
          <span class="news-value-point">💡 IT之家 12 月 25 日消息，博主 @SugarDesign 今日分享了两张蔚来乐道 L70 新谍照，有望采用全新设计语言</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-25/10754983.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网上海12月25日电 (杨硕)12月25日至26日，上海洋山港海域受寒潮大风影响，最大风力可达9至10级。截至发稿，辖区7条客运航线暂停运营，200余艘涉水工程船舶前往安全水域避风。" data-title="受寒潮大风影响 上海洋山港海域7条客运航线暂停运营" data-date="12-25 22:20" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-25 22:20</span>
          <span class="news-item-title">受寒潮大风影响 上海洋山港海域7条客运航线暂停运营</span>
          <span class="news-value-point">💡 中新网上海12月25日电 (杨硕)12月25日至26日，上海洋山港海域受寒潮大风影响，最大风力可达9至10级</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-25/10754981.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网广州12月25日电 (记者 王坚)冷空气正在影响华南沿海，广东大部25日气温出现明显下降，当日早晨全省最低气温仅4.9℃。广东省气象部门表示，预计在冷空气影响下，25日至27日，全省日平均气温将下降6℃至8℃，中北部将出现霜(冰)冻，粤北气温将降到0℃以下。" data-title="冷空气袭粤 广东迎大范围5℃以下低温天气" data-date="12-25 22:19" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-25 22:19</span>
          <span class="news-item-title">冷空气袭粤 广东迎大范围5℃以下低温天气</span>
          <span class="news-value-point">💡 中新网广州12月25日电 (记者 王坚)冷空气正在影响华南沿海，广东大部25日气温出现明显下降，当日早晨全省最低气温仅4.9℃</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/047/749.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 25 日消息，Rust 基金会于当地时间 12 月 24 日发布了 Rust 1.101.0 稳定版，为这款编程语言带来函数级可配置优化功能，并对 Cargo 的默认编译配置、路径清理和 Git 依赖拉取方式等作出更新。本次更新最受关注的变化是稳定了 #[optimize] 属性，允许开发者针对单个函数指定不同的编译优化策略，而不必统一采用整个程序的优化配置。该属性目前支持三种形式：#[optimize(size)] 优先减少代码体积，#[optimize(speed)] 优先提升运行速度，#[optimize(none)] 则用于减少编译器优化，方便调试特定函数。Rust 官方介绍称，这些属性目前仅对启用了优化的构建生效。如果使用 -C opt-level=0 禁用了优" data-title="Rust 1.101.0 发布：支持按函数配置优化策略，Cargo 新增路径清理功能" data-date="12-25 22:19" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-25 22:19</span>
          <span class="news-item-title">Rust 1.101.0 发布：支持按函数配置优化策略，Cargo 新增路径清理功能</span>
          <span class="news-value-point">💡 IT之家 12 月 25 日消息，Rust 基金会于当地时间 12 月 24 日发布了 Rust 1.101.0 稳定版，为这款编程语言带来函数…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-25/10755072.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新社哈尔滨12月25日电 (记者 王琳)第九届哈尔滨松花江冰雪嘉年华25日迎客，以“快乐冰雪·冰城交响”为主题，在松花江畔打造总面积约140万平方米的江上冰雪乐园，首次推出“雪梦冰河”NPC(非玩家角色)沉浸式情景互动体验。" data-title="哈尔滨松花江冰雪嘉年华迎客 首次推出NPC互动体验" data-date="12-25 22:18" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-25 22:18</span>
          <span class="news-item-title">哈尔滨松花江冰雪嘉年华迎客 首次推出NPC互动体验</span>
          <span class="news-value-point">💡 中新社哈尔滨12月25日电 (记者 王琳)第九届哈尔滨松花江冰雪嘉年华25日迎客，以“快乐冰雪·冰城交响”为主题，在松花江畔打造总面积约140万…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-25/10754977.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网太原12月25日电 题：从雁门关到黄河边 外国青年的山西非遗课" data-title="从雁门关到黄河边  外国青年的山西非遗课" data-date="12-25 22:16" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-25 22:16</span>
          <span class="news-item-title">从雁门关到黄河边  外国青年的山西非遗课</span>
          <span class="news-value-point">💡 中新网太原12月25日电 题：从雁门关到黄河边 外国青年的山西非遗课</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/047/748.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 25 日消息，完美世界旗下“88 完美邮箱”今日发布关于 88 完美邮箱停运后续安排的通知，针对用户主要关注的退款及邮箱数据导出问题进行了回应。IT之家附原文如下：尊敬的 88 完美邮箱用户：自 88 完美邮箱发布停止运营公告以来，我们陆续收到了用户的诉求。针对用户主要关注的退款及邮箱数据导出问题，现公告如下：一、关于 88 邮箱靓号用户退款我们将为 88 邮箱靓号用户办理全额退款。具体退款渠道、退款时间等安排，我们将另行发布详细公告，请您留意后续通知。二、关于 88 邮箱数据导出88 完美邮箱停止运营前：您可自行登录 88.com 邮箱导出数据。具体导出方式如下:88 完美邮箱邮件导出操作指南（附文末）88 完美邮箱停止运营后至 2027 年 3 月 18 日 24:0" data-title="完美世界旗下“88 完美邮箱”停运后续安排：靓号用户全额退款，自行导出数据" data-date="12-25 22:08" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-25 22:08</span>
          <span class="news-item-title">完美世界旗下“88 完美邮箱”停运后续安排：靓号用户全额退款，自行导出数据</span>
          <span class="news-value-point">💡 IT之家 12 月 25 日消息，完美世界旗下“88 完美邮箱”今日发布关于 88 完美邮箱停运后续安排的通知，针对用户主要关注的退款及邮箱数据…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/047/747.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 25 日消息，科技媒体 newatlas 今天（12 月 25 日）发布博文，报道称国际科研团队用 39 个碳原子，构建出全球最小的圣诞树，将其命名为 Christmascene，从底部到顶端只有 1.3 纳米。IT之家援引博文介绍，Christmascene 由四家机构联合完成，横跨葡萄牙、瑞士和德国：国际伊比利亚纳米技术实验室（INL，葡萄牙）瑞士联邦材料科学与技术研究所（Empa，瑞士）德累斯顿工业大学（TU Dresden，德国）马克斯 · 普朗克微结构物理研究所（德国哈雷）这项工作的出发点是研究碳基材料的磁性。人们通常认为磁性来自铁、镍、钴等金属，但碳原子在特定排列下也能产生磁场。电子具有自旋这一量子属性，同一轨道上的两个电子自旋方向相反，磁性相互抵消。碳原子若" data-title="全球最小圣诞树问世：39 个原子大小，人类头发直径的五万分之一" data-date="12-25 22:06" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-25 22:06</span>
          <span class="news-item-title">全球最小圣诞树问世：39 个原子大小，人类头发直径的五万分之一</span>
          <span class="news-value-point">💡 IT之家 12 月 25 日消息，科技媒体 newatlas 今天（12 月 25 日）发布博文，报道称国际科研团队用 39 个碳原子，构建出全…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/047/745.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 25 日消息，Android Authority 昨日对 Spotify 安卓版 9.2.14.1973 应用解包发现，Spotify 正在开发一项名为 Library Doctor（曲库医生）的新功能。该功能能够扫描用户的播放列表，帮助用户清理音乐库中的闲置、空白及重复的播放列表，并允许用户选择删除或将其移动至指定文件夹。目前，用户需要手动启用该功能。进入页面后，系统会介绍相关功能，用户点击“Scan your playlists”（扫描播放列表）即可启动扫描。扫描完成后，系统会将结果分为 Forgotten（已遗忘）和 Ghost towns（空）两个类别。前者主要是收录用户已收藏、但过去三年内没有播放过的播放列表，同时显示每个列表的累计播放次数。Ghost town" data-title="Spotify 正开发曲库清理工具：一键找出多年没听的歌，支持识别空白、重复及闲置歌单" data-date="12-25 22:02" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-25 22:02</span>
          <span class="news-item-title">Spotify 正开发曲库清理工具：一键找出多年没听的歌，支持识别空白、重复及闲置歌单</span>
          <span class="news-value-point">💡 IT之家 12 月 25 日消息，Android Authority 昨日对 Spotify 安卓版 9.2.14.1973 应用解包发现，Sp…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/storage/media-maker-maxell-cheers-47-percent-boom-in-cd-and-dvd-sales-iconic-blank-media-maker-is-also-on-the-lookout-for-good-news-about-cassettes-blu-rays-and-flash-drives" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Iconic blank media mogul Maxell has taken to social media to cheer a reported boom in the sales of CDs and DVDs, which are as much as 47% up according to a large UK charity." data-title="Media maker Maxell cheers 47% boom in CD and DVD sales — iconic blank media maker is also on the lookout for good news about cassettes, Blu-rays, and flash drives" data-date="12-25 22:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-25 22:00</span>
          <span class="news-item-title">Media maker Maxell cheers 47% boom in CD and DVD sales — iconic blank media maker is also on the lookout for good news about cassettes, Blu-rays, and flash drives</span>
          <span class="news-value-point">💡 Iconic blank media mogul Maxell has taken to social media to cheer a rep…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/047/744.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 25 日消息，北京移动、北京联通发布公告称，为防范境外电信诈骗风险，自 2026 年 12 月 24 日起，将陆续为用户关闭境外来电和短信接收功能。用户如有相关通信需求，可以通过短信、中国移动 App、10086 客服热线或营业厅重新开通。北京移动称，此次调整旨在降低境外电信诈骗风险，保护用户财产安全。北京移动表示，在关闭相关功能前，将通过短信或 10086 客服征求用户意见，用户需要留意相关通知，并根据自身需求作出选择。IT之家提醒，对于仍需接收境外来电或短信的用户，北京移动提供了重新开通渠道。其中，用户发送短信“KTGJLH”至 10086，可以重新开通境外来电接收功能；发送“KTGJDX”至 10086，则可以重新开通境外短信接收功能。此外，用户还可以通过中国移动" data-title="北京移动宣布陆续关闭境外来电和短信接收功能，北京联通可手动关闭" data-date="12-25 21:54" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-25 21:54</span>
          <span class="news-item-title">北京移动宣布陆续关闭境外来电和短信接收功能，北京联通可手动关闭</span>
          <span class="news-value-point">💡 IT之家 12 月 25 日消息，北京移动、北京联通发布公告称，为防范境外电信诈骗风险，自 2026 年 12 月 24 日起，将陆续为用户关闭…</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-25 23:00（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
