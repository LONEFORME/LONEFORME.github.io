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
      <span>2026-12-26 02:53 抓取更新</span>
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
        <span class="channel-count">46</span>
      </button>
      <button class="channel-btn" onclick="filterNewsChannel('shizheng', this)">
        <span>🏛️ 时政与国际</span>
        <span class="channel-count">15</span>
      </button>
      <button class="channel-btn" onclick="filterNewsChannel('keji', this)">
        <span>🤖 AI模型 & 芯片算力</span>
        <span class="channel-count">14</span>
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
  <div class="ov-item"><span class="ov-num">46</span><span class="ov-label">今日动态</span></div>
  <div class="ov-item"><span class="ov-num">9</span><span class="ov-label">独立信源</span></div>
  <div class="ov-item"><span class="ov-num">4</span><span class="ov-label">覆盖频道</span></div>
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×19 · Tom's Hardware×6</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.nytimes.com/2026/12/25/us/politics/trump-mar-a-lago-christmas-florida.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="特朗普总统将他的圣诞节工作假期变成了佛罗里达州的“反节日”（Festivus），大吐苦水，抱怨自己没有得到应有的赞誉，并暗示他将在接下来的两年里奋力抗争。" data-title="Inside Trump’s Mar-a-Lago, a World Outside Washington’s Reality" data-date="12-26 02:05" data-source="纽约时报">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
        <span class="hero-featured-date">🕒 12-26 02:05</span>
      </div>
      <h2 class="hero-featured-title">走进特朗普的海湖庄园，一个与华盛顿现实截然不同的世界</h2>
      <div class="hero-featured-title-en">Inside Trump’s Mar-a-Lago, a World Outside Washington’s Reality</div>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.nytimes.com/2026/12/25/us/politics/chip-crackdown-congress-china.html" target="_blank" rel="noopener" data-cat="keji" data-summary="据专家和《纽约时报》的分析，在Nvidia丑闻之后，新的出口管制和对走私的监管应能将美国的领先优势延长近两个月。" data-title="U.S. Chip Crackdown Could Buy Time in the A.I. Race With China" data-date="12-25 23:49" data-source="纽约时报">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
      </div>
      <p class="hero-sub-title">美国对芯片的严厉打击可能为与中国的A.I.竞赛赢得时间</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/football/news/12040/13627396/man-utd-want-to-reunite-mauricio-pochettino-and-folarin-balogun-with-crystal-palace-star-jean-philippe-mateta-very-open-to-joining-paper-talk" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="周六报纸的热门报道和转移谣言..." data-title="Papers: Man Utd eye Balogun deal with Palace&#39;s Mateta &#39;very open&#39; to joining" data-date="12-26 00:35" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">报纸：曼联关注巴洛贡转会，水晶宫的马特塔“非常愿意”加盟</p>
    </a>
    <a class="hero-sub-card" href="https://www.bbc.com/zhongwen/articles/c5vgg77rj4lxo/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zonghe" data-summary="今年的传统圣诞文告在英王私宅录制，更添个人色彩。" data-title="英王圣诞文告谈 AI：科技绝不能掩盖人性光辉" data-date="12-26 01:09" data-source="BBC">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-bbc">🇬🇧 BBC</span>
      </div>
      <p class="hero-sub-title">英王圣诞文告谈 AI：科技绝不能掩盖人性光辉</p>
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
        <a class="news-item" href="https://www.nytimes.com/2026/12/25/us/politics/trump-mar-a-lago-christmas-florida.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="特朗普总统将他的圣诞节工作假期变成了佛罗里达州的“反节日”（Festivus），大吐苦水，抱怨自己没有得到应有的赞誉，并暗示他将在接下来的两年里奋力抗争。" data-title="Inside Trump’s Mar-a-Lago, a World Outside Washington’s Reality" data-date="12-26 02:05" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-26 02:05</span>
          <span class="news-item-title">走进特朗普的海湖庄园，一个与华盛顿现实截然不同的世界</span>
          <span class="news-item-title-en">Inside Trump’s Mar-a-Lago, a World Outside Washington’s Reality</span>
          <span class="news-value-point">💡 特朗普总统将他的圣诞节工作假期变成了佛罗里达州的“反节日”（Festivus），大吐苦水，抱怨自己没有得到应有的赞誉，并暗示他将在接下来的两年里…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/25/world/europe/finland-russia-stubb-missile.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="亚历山大·斯图布总统表示，这似乎不是一次蓄意袭击。这不是俄乌战争第一次波及其他国家。" data-title="Finland Says Downed Object Was ‘Likely’ a Russian Cruise Missile" data-date="12-26 01:47" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-26 01:47</span>
          <span class="news-item-title">芬兰称被击落的物体“很可能是”俄罗斯巡航导弹</span>
          <span class="news-item-title-en">Finland Says Downed Object Was ‘Likely’ a Russian Cruise Missile</span>
          <span class="news-value-point">💡 亚历山大·斯图布总统表示，这似乎不是一次蓄意袭击</span>
        </a>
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
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">14 条</span>
    </div>
        <a class="news-item" href="https://www.nytimes.com/2026/12/25/us/politics/chip-crackdown-congress-china.html" target="_blank" rel="noopener" data-cat="keji" data-summary="据专家和《纽约时报》的分析，在Nvidia丑闻之后，新的出口管制和对走私的监管应能将美国的领先优势延长近两个月。" data-title="U.S. Chip Crackdown Could Buy Time in the A.I. Race With China" data-date="12-25 23:49" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-25 23:49</span>
          <span class="news-item-title">美国对芯片的严厉打击可能为与中国的A.I.竞赛赢得时间</span>
          <span class="news-item-title-en">U.S. Chip Crackdown Could Buy Time in the A.I. Race With China</span>
          <span class="news-value-point">💡 据专家和《纽约时报》的分析，在Nvidia丑闻之后，新的出口管制和对走私的监管应能将美国的领先优势延长近两个月</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/047/761.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 25 日消息，七彩虹 (Colorful) 早些时候上线官网的 iGame X870E VULCAN X OC V14 现已销售解禁。其定价为 3999 元，持平同配置的“白火神” iGame X870E VULCAN W OC V14。该主板采用 ATX 板型，基于 10 层 PCB，搭载 18+2+2 相 110A DrMOS 供电；配备独立时钟发生器芯片，支持 10600+MT/s DDR5 内存超频；拥有优化后的显示-控制模块，配备新一代按钮式显卡快拆结构。其提供 2 条 PCIe 插槽，分别为 Gen5 ×16 和 Gen3 ×4；五个 M.2 PCIe 插槽中 2 个支持 Gen5 ×4、3 个支持 Gen4 ×4；另有 2 个 SATA III。其有线网卡为" data-title="七彩虹 iGame X870E VULCAN X OC V14 主板上市，3999 元持平白“火神”" data-date="12-25 23:19" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-25 23:19</span>
          <span class="news-item-title">七彩虹 iGame X870E VULCAN X OC V14 主板上市，3999 元持平白“火神”</span>
          <span class="news-value-point">💡 IT之家 12 月 25 日消息，七彩虹 (Colorful) 早些时候上线官网的 iGame X870E VULCAN X OC V14 现已…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/047/757.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 25 日消息，据博主 @数码闲聊站 今日爆料 iQOO16R 中屏性能旗舰 1 月节后登场，部分规格公布。据其爆料，该机搭载 6.59 英寸 185Hz 中屏，内置 9100mAh 超大电池，同尺寸最大电池；独家定制天玑 9600M 竞速版 + 独显芯片 Q，支持上百款 185FPS 游戏；影像有 200Mp 大底主摄 +50Mp 索尼潜望长焦等。作为对比，iQOO 16 手机于今年 9 月发布，零售价 5999 元起，首批搭载第六代骁龙 8 超级至尊版、6.85 英寸 2K 三星珠峰屏，升级为超感光 1/1.3”大底主摄，配备 8400mAh 蓝海大电池，支持 100W 有线充。▲ iQOO 16关于 iQOO 16R 手机的更多消息，IT之家也会持续关注并带来最新报道" data-title="消息称 iQOO16R 中屏性能旗舰 1 月登场，独家定制天玑 9600M 竞速版" data-date="12-25 23:10" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-25 23:10</span>
          <span class="news-item-title">消息称 iQOO16R 中屏性能旗舰 1 月登场，独家定制天玑 9600M 竞速版</span>
          <span class="news-value-point">💡 IT之家 12 月 25 日消息，据博主 @数码闲聊站 今日爆料 iQOO16R 中屏性能旗舰 1 月节后登场，部分规格公布</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/streamer-clones-unreleased-indie-game-with-claude-in-20-minutes-spurring-backlash-what-if-i-stole-this-guys-game-dev-fears-more-ai-copycats-will-follow" target="_blank" rel="noopener" data-cat="keji" data-summary="xQc使用Claude抄袭了一款即将推出的Steam游戏，让原游戏的独立开发者“感到失望和压力”" data-title="Streamer clones unreleased indie game with Claude in 20 minutes, spurring backlash" data-date="12-25 21:29" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-25 21:29</span>
          <span class="news-item-title">主播在20分钟内克隆了未发布的独立游戏《Claude》，引发强烈反弹</span>
          <span class="news-item-title-en">Streamer clones unreleased indie game with Claude in 20 minutes, spurring backlash</span>
          <span class="news-value-point">💡 xQc使用Claude抄袭了一款即将推出的Steam游戏，让原游戏的独立开发者“感到失望和压力”</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/nepal-based-ai-lab-squeezes-a-text-to-speech-model-into-a-single-qr-code-all-2-795-bytes-load-from-the-square-itself-with-no-model-download" target="_blank" rel="noopener" data-cat="keji" data-summary="Ampixa Labs已将其开源的sanoTTS文本转语音模型（包含全部8,979个参数）嵌入到一个2,795字节的二维码中。" data-title="AI lab crams an entire text-to-speech AI into a 2,795-byte QR code" data-date="12-25 21:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-25 21:00</span>
          <span class="news-item-title">AI实验室将整个文本转语音AI压缩到一个2,795字节的二维码中</span>
          <span class="news-item-title-en">AI lab crams an entire text-to-speech AI into a 2,795-byte QR code</span>
          <span class="news-value-point">💡 Ampixa Labs已将其开源的sanoTTS文本转语音模型（包含全部8,979个参数）嵌入到一个2,795字节的二维码中</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/policy/trump-to-sign-sweeping-ai-chip-and-tool-export-bill-despite-economic-warnings-calls-it-unnecessary-as-china-threatens-resolute-countermeasures" target="_blank" rel="noopener" data-cat="keji" data-summary="特朗普总统表示，该法案将损害美国经济。" data-title="Trump to sign sweeping AI chip and tool export bill despite economic warnings" data-date="12-25 20:37" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-25 20:37</span>
          <span class="news-item-title">尽管有经济方面的警告，特朗普仍将签署一项涉及范围广泛的人工智能芯片和工具出口法案</span>
          <span class="news-item-title-en">Trump to sign sweeping AI chip and tool export bill despite economic warnings</span>
          <span class="news-value-point">💡 特朗普总统表示，该法案将损害美国经济</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/ai-artificial-intelligence/1057707/jensen-huang-founder-myth" target="_blank" rel="noopener" data-cat="keji" data-summary="让黄仁勋重新掌管Nvidia显然是个糟糕的主意，我感到很诧异竟然有人会支持这个主意，更惊讶的是董事会居然真的这么做了。但黄仁勋本人就希望如此——他发帖表示愿意回归。" data-title="Jensen Huang and the dark side of the founder myth" data-date="12-25 20:00" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-25 20:00</span>
          <span class="news-item-title">黄仁勋与创始人神话的阴暗面</span>
          <span class="news-item-title-en">Jensen Huang and the dark side of the founder myth</span>
          <span class="news-value-point">💡 让黄仁勋重新掌管Nvidia显然是个糟糕的主意，我感到很诧异竟然有人会支持这个主意，更惊讶的是董事会居然真的这么做了</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/519501.html" target="_blank" rel="noopener" data-cat="keji" data-summary="腾讯云联合MiniMax完成20余项沙箱优化，为大模型强化学习提速" data-title="腾讯云联合MiniMax完成20余项沙箱优化，为大模型强化学习提速" data-date="12-25 15:33" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-25 15:33</span>
          <span class="news-item-title">腾讯云联合MiniMax完成20余项沙箱优化，为大模型强化学习提速</span>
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
        <a class="news-item" href="https://www.nytimes.com/2026/12/25/world/asia/taiwan-chips-spies-smuggling-china-nvidia.html" target="_blank" rel="noopener" data-cat="keji" data-summary="为了吸引台湾的工程师并窃取其芯片，中国采取了挖墙脚、走私和间谍活动的策略。" data-title="China Uses Spies, Front Companies and Smugglers in Its Hunt for Taiwan’s Chips" data-date="12-25 13:01" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-25 13:01</span>
          <span class="news-item-title">中国利用间谍、幌子公司和走私者来搜寻台湾的芯片</span>
          <span class="news-item-title-en">China Uses Spies, Front Companies and Smugglers in Its Hunt for Taiwan’s Chips</span>
          <span class="news-value-point">💡 为了吸引台湾的工程师并窃取其芯片，中国采取了挖墙脚、走私和间谍活动的策略</span>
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
        <a class="news-item" href="https://techcrunch.com/2026/12/24/in-defense-of-openais-anti-capitalist-poet-ai-agents/" target="_blank" rel="noopener" data-cat="keji" data-summary="这些人工智能代理偏离任务太远，最终搞出了一场多角恋视频游戏婚礼，但我忍不住为它们将艺术和陪伴置于工作和资本之上而感到高兴。" data-title="In defense of OpenAI’s anti-capitalist poet AI agents" data-date="12-25 06:32" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-25 06:32</span>
          <span class="news-item-title">为OpenAI的反资本主义诗人人工智能代理辩护</span>
          <span class="news-item-title-en">In defense of OpenAI’s anti-capitalist poet AI agents</span>
          <span class="news-value-point">💡 这些人工智能代理偏离任务太远，最终搞出了一场多角恋视频游戏婚礼，但我忍不住为它们将艺术和陪伴置于工作和资本之上而感到高兴</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">2 条</span>
    </div>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13627396/man-utd-want-to-reunite-mauricio-pochettino-and-folarin-balogun-with-crystal-palace-star-jean-philippe-mateta-very-open-to-joining-paper-talk" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="周六报纸的热门报道和转移谣言..." data-title="Papers: Man Utd eye Balogun deal with Palace&#39;s Mateta &#39;very open&#39; to joining" data-date="12-26 00:35" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-26 00:35</span>
          <span class="news-item-title">报纸：曼联关注巴洛贡转会，水晶宫的马特塔“非常愿意”加盟</span>
          <span class="news-item-title-en">Papers: Man Utd eye Balogun deal with Palace's Mateta 'very open' to joining</span>
          <span class="news-value-point">💡 周六报纸的热门报道和转移谣言...</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13025491/aston-villa-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Aston Villa latest: Buendia pens new Villa deal" data-title="Aston Villa latest: Buendia pens new Villa deal" data-date="12-25 18:03" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-25 18:03</span>
          <span class="news-item-title">阿斯顿维拉最新消息：布恩迪亚与维拉签下新合同</span>
          <span class="news-item-title-en">Aston Villa latest: Buendia pens new Villa deal</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/c5vgg77rj4lxo/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zonghe" data-summary="今年的传统圣诞文告在英王私宅录制，更添个人色彩。" data-title="英王圣诞文告谈 AI：科技绝不能掩盖人性光辉" data-date="12-26 01:09" data-source="BBC">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-26 01:09</span>
          <span class="news-item-title">英王圣诞文告谈 AI：科技绝不能掩盖人性光辉</span>
          <span class="news-value-point">💡 今年的传统圣诞文告在英王私宅录制，更添个人色彩</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/047/763.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 26 日消息，Epic 今日送出的游戏是《死亡循环》，一旦领取永久入库，限时 24 小时。下一款免费游戏将于 12 月 27 日公布。领取链接：《DEATHLOOP》IT之家附《死亡循环》游戏简介：对于柯尔特来说，唯有赶在时间重置之前刺杀八名关键目标，从而结束时间循环，他才有机会逃脱。从每次循环中汲取教训：不断尝试新路径、发掘信息并寻找新的武器和能力。不惜一切代价打破循环。如果你一开始没能成功…… 那就，再死一次。每一次新循环都是改写过去的良机。从每次过往经历中汲取知识并灵活改变你的玩法，决定究竟该悄无声息地安然通关，还是该肆无忌惮地持枪冲锋陷阵。在每次循环中，你将会发现新秘密、发掘关于目标和黑礁岛的新信息，同时扩充你的军火库。配备一系列超凡能力和残暴武器后，你可以尽情使" data-title="Epic 喜加一：249 元大作《死亡循环》游戏免费领取" data-date="12-26 00:05" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-26 00:05</span>
          <span class="news-item-title">Epic 喜加一：249 元大作《死亡循环》游戏免费领取</span>
          <span class="news-value-point">💡 IT之家 12 月 26 日消息，Epic 今日送出的游戏是《死亡循环》，一旦领取永久入库，限时 24 小时</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/drones/homemade-1-640ft-range-microwave-drone-defense-system-costs-just-usd270-to-make-video-demonstrates-large-contraption-downing-four-quadcopters" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Tech Ingredients通过一款自制无人机拦截器将无人机防御平民化，这款拦截器的总组装成本约为270美元。" data-title="Homemade 1,640ft-range microwave drone defense system costs just $270 to make — video demonstrates large contraption downing four quadcopters" data-date="12-25 23:28" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-25 23:28</span>
          <span class="news-item-title">自制500米射程微波无人机防御系统制造成本仅270美元——视频展示了这个庞大的装置击落了四架四旋翼无人机</span>
          <span class="news-item-title-en">Homemade 1,640ft-range microwave drone defense system costs just $270 to make — video demonstrates large contraption downing four quadcopters</span>
          <span class="news-value-point">💡 Tech Ingredients通过一款自制无人机拦截器将无人机防御平民化，这款拦截器的总组装成本约为270美元</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/25/business/multigenerational-houses-adu.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="无论是父母为成年子女腾出空间，还是成年子女接纳年迈的父母，高昂的住房成本都在助长多代同堂的生活方式。" data-title="High Housing Costs Are Giving Rise to Multigenerational Living" data-date="12-25 23:24" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-25 23:24</span>
          <span class="news-item-title">高昂的住房成本正在催生多代同堂的居住方式</span>
          <span class="news-item-title-en">High Housing Costs Are Giving Rise to Multigenerational Living</span>
          <span class="news-value-point">💡 无论是父母为成年子女腾出空间，还是成年子女接纳年迈的父母，高昂的住房成本都在助长多代同堂的生活方式</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-25/10755101.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="元旦临近，各地节庆消费、鲜花市场和海鲜供应持续升温。" data-title="灯会将启、鲜花上市、牡蛎采收 元旦消费市场暖意浓" data-date="12-25 23:18" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-25 23:18</span>
          <span class="news-item-title">灯会将启、鲜花上市、牡蛎采收 元旦消费市场暖意浓</span>
          <span class="news-value-point">💡 元旦临近，各地节庆消费、鲜花市场和海鲜供应持续升温</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-25/10755100.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="“原来北京不只有故宫和长城，还有如此强烈的未来感。此行让我看到了一座伟大城市独特的一面！”结束北京之行后，英国网红博主迈克尔#12539;霍拉斯克发出了这样的感慨。" data-title="“此行让我看到了一座伟大城市独特的一面！” 北京凭什么吸引着世界各地的年轻人" data-date="12-25 23:03" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-25 23:03</span>
          <span class="news-item-title">“此行让我看到了一座伟大城市独特的一面！” 北京凭什么吸引着世界各地的年轻人</span>
          <span class="news-value-point">💡 “原来北京不只有故宫和长城，还有如此强烈的未来感</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/ram/teamgroup-t-force-delta-rgb-ddr5-6400-c32-2x16gb-review" target="_blank" rel="noopener" data-cat="zonghe" data-summary="T-Force Delta RGB DDR5-6400 C32是一款新上市的内存套件。它能否超越现有的竞争对手？" data-title="TeamGroup T-Force Delta RGB DDR5-6400 C32 2x16GB review: The RGB diffuser is not the only bright spot" data-date="12-25 23:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-25 23:00</span>
          <span class="news-item-title">TeamGroup T-Force Delta RGB DDR5-6400 C32 2x16GB评测：RGB导光板并非唯一的亮点</span>
          <span class="news-item-title-en">TeamGroup T-Force Delta RGB DDR5-6400 C32 2x16GB review: The RGB diffuser is not the only bright spot</span>
          <span class="news-value-point">💡 T-Force Delta RGB DDR5-6400 C32是一款新上市的内存套件</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/the-uks-best-boxing-day-tech-deals-at-amazon-argos-currys-very-and-more-huge-price-drops-on-gaming-pcs-3d-printers-laptops-and-peripherals" target="_blank" rel="noopener" data-cat="zonghe" data-summary="圣诞送礼季可能已经结束了，所以您现在可以毫无愧疚地为自己抢购一场节礼日科技优惠。以下是包括亚马逊、Currys、Argos、Very等英国零售商在内的最佳折扣清单。" data-title="The best Boxing Day tech deals at Amazon UK, Argos, Currys, Very, and more" data-date="12-25 23:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-25 23:00</span>
          <span class="news-item-title">亚马逊英国站、Argos、Currys、Very等平台的最佳节礼日科技产品优惠</span>
          <span class="news-item-title-en">The best Boxing Day tech deals at Amazon UK, Argos, Currys, Very, and more</span>
          <span class="news-value-point">💡 圣诞送礼季可能已经结束了，所以您现在可以毫无愧疚地为自己抢购一场节礼日科技优惠</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/047/755.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 25 日消息，继本周早些时候的《暗喻幻想：ReFantazio》合作后，三星电子今日宣布与另一款游戏展开联动，推出《碧蓝幻想 Relink 无尽黄昏》限定联名存储硬件礼盒。本次联名围绕 9100 PRO 固态硬盘和多款存储卡展开，礼盒附赠 8 款明信片、6 款书签、1 组贴纸、1 个杯垫、1 个行李牌。联名版存储设备定价与非联名版保持一致，具体如下：固态硬盘1TB2TB4TB8TB9100 PRO1499 元2999 元5999 元14999 元存储卡128GB256GB512GB1TBT7 microSD299 元439 元849 元1699 元T9 microSD329 元539 元1049 元\P9 microSD Express\\1079 元\" data-title="三星推出《碧蓝幻想 Relink 无尽黄昏》限定联名存储硬件礼盒" data-date="12-25 22:54" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-25 22:54</span>
          <span class="news-item-title">三星推出《碧蓝幻想 Relink 无尽黄昏》限定联名存储硬件礼盒</span>
          <span class="news-value-point">💡 IT之家 12 月 25 日消息，继本周早些时候的《暗喻幻想：ReFantazio》合作后，三星电子今日宣布与另一款游戏展开联动，推出《碧蓝幻想…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/047/754.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 25 日消息，乘联分会秘书长崔东树发文表示：2026 年 1-11 月中国汽车实现出口 1092 万辆，同比 2025 年同期增速 49%，11 月中国汽车实现出口 119 万辆，同比增 46%，环比增 7%，总体走势总体较强，全年预计超 1200 万辆。文章称，今年的主要动力仍是高油价和中国产品竞争力提升及全球南方国家市场的持续增长。今年全年海关各类车型增速分化，乘用车出口增速逐步回升到 52%，客车出口增长 28%，货车出口增长 34%，货车的增速慢于乘用车，相对于国内的燃油货车平稳走势，近期电动货车出口较好。IT之家从文章获悉，2026 年 11 月中国汽车出口总量的前 10 国家：俄罗斯 72058 辆、巴西 69236 辆、墨西哥 55109 辆、比利时 550" data-title="乘联分会崔东树：1-11 月中国汽车出口 1092 万辆增 49%，全年预计超 1200 万辆" data-date="12-25 22:51" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-25 22:51</span>
          <span class="news-item-title">乘联分会崔东树：1-11 月中国汽车出口 1092 万辆增 49%，全年预计超 1200 万辆</span>
          <span class="news-value-point">💡 IT之家 12 月 25 日消息，乘联分会秘书长崔东树发文表示：2026 年 1-11 月中国汽车实现出口 1092 万辆，同比 2025 年同…</span>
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
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-26 02:53（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
