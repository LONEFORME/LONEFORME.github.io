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
      <span>2026-12-26 15:54 抓取更新</span>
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
  <div class="ov-item"><span class="ov-num">7</span><span class="ov-label">独立信源</span></div>
  <div class="ov-item"><span class="ov-num">4</span><span class="ov-label">覆盖频道</span></div>
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×18 · IT之家×9</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.chinanews.com.cn/gn/2026/12-26/10755212.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="今天(26日)，海南琼中什运至白沙高速公路鹦哥岭隧道及连接线工程建成通车。鹦哥岭隧道左线长8282米、右线长8260米，双洞合计16542米，是目前华南地区已建成通车的最长公路隧道。" data-title="华南地区最长公路隧道建成通车" data-date="12-26 14:12" data-source="中国新闻网">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
        <span class="hero-featured-date">🕒 12-26 14:12</span>
      </div>
      <h2 class="hero-featured-title">华南地区最长公路隧道建成通车</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.ithome.com/1/047/897.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 26 日消息，据新华社今日报道，英国气象局近日发布消息说，研究人员通过采用新的训练方法，使人工智能（AI）天气预报模型在具有预测大尺度大气环流形势能力的同时，能更好呈现狭窄雨带等小尺度天气现象的细节。该局与英国艾伦 · 图灵研究所联合开发的新版天气预报模型 FastNet v2.0 采用间距约为 31 公里的全球网格。与此前版本模型相比，新版模型增加了总降水量等预报要素。此外，新版模型采用了一种特定数学方法，在按不同尺度区分天气特征的同时，能够保留其位置信息；而此前模型在训练过程中，虽能分析不同尺度天气特征，但在分析过程中会丢失相关的位置信息。以雨带为例，这种数学方法有助于模型在训练时获得对雨带大小、位置、走向等更准确预测的能力。英国气象局的评估显示，与该局目前用于业务运" data-title="英机构改进 AI 模型提升天气预报精细度，预报误差降低约 13%" data-date="12-26 15:35" data-source="IT之家">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-cn">🇨🇳 IT之家</span>
      </div>
      <p class="hero-sub-title">英机构改进 AI 模型提升天气预报精细度，预报误差降低约 13%</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/football/news/12040/13627396/man-utd-want-to-reunite-mauricio-pochettino-and-folarin-balogun-with-crystal-palace-star-jean-philippe-mateta-very-open-to-joining-paper-talk" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="周六报纸的热门报道和转移谣言..." data-title="Papers: Man Utd eye Balogun deal with Palace&#39;s Mateta &#39;very open&#39; to joining" data-date="12-26 00:35" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">报纸：曼联关注巴洛贡转会，水晶宫的马特塔“非常愿意”加盟</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/cricket/south-africa-v-england/scorecard/c5870f6d-0468-5b42-8745-591a863c4a54" target="_blank" rel="noopener" data-cat="zonghe" data-summary="南非与英格兰在超级体育公园举行的第二场板球对抗赛的最新比分。在Sky Sports Cricket上观看直播。" data-title="Scorecard: South Africa vs England, second Test, Centurion" data-date="12-26 15:50" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">记分卡：南非对阵英格兰，第二场测试赛，森楚里昂</p>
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
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-26/10755212.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="今天(26日)，海南琼中什运至白沙高速公路鹦哥岭隧道及连接线工程建成通车。鹦哥岭隧道左线长8282米、右线长8260米，双洞合计16542米，是目前华南地区已建成通车的最长公路隧道。" data-title="华南地区最长公路隧道建成通车" data-date="12-26 14:12" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-26 14:12</span>
          <span class="news-item-title">华南地区最长公路隧道建成通车</span>
          <span class="news-value-point">💡 今天(26日)，海南琼中什运至白沙高速公路鹦哥岭隧道及连接线工程建成通车</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-26/10755190.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="第十一讲" data-title="理响中国·党校微讲堂（第四季） | 第十一讲：脱贫之后怎样确保不发生规模性返贫？" data-date="12-26 13:29" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-26 13:29</span>
          <span class="news-item-title">理响中国·党校微讲堂（第四季） | 第十一讲：脱贫之后怎样确保不发生规模性返贫？</span>
          <span class="news-value-point">💡 第十一讲</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-26/10755196.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月26日电 据胡塞武装控制的马西拉电视台报道，当地时间26日凌晨，也门西部荷台达省拉斯伊萨港和萨利夫港遭沙特阿拉伯空袭。此前一天，一艘试图在拉斯伊萨港卸载燃料的船只遇袭致2人死亡。" data-title="胡塞武装旗下媒体称也门两港口遭沙特空袭" data-date="12-26 13:22" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-26 13:22</span>
          <span class="news-item-title">胡塞武装旗下媒体称也门两港口遭沙特空袭</span>
          <span class="news-value-point">💡 中新社北京12月26日电 据胡塞武装控制的马西拉电视台报道，当地时间26日凌晨，也门西部荷台达省拉斯伊萨港和萨利夫港遭沙特阿拉伯空袭</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-26/10755167.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网曼谷12月26日电 (赵婧楠 李映民)18日至25日，泰国东北部沙功那空府举行一年一度的圣诞星灯巡游系列庆祝活动。" data-title="泰国沙功那空府举行圣诞星灯巡游吸引各国游客" data-date="12-26 13:15" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-26 13:15</span>
          <span class="news-item-title">泰国沙功那空府举行圣诞星灯巡游吸引各国游客</span>
          <span class="news-value-point">💡 中新网曼谷12月26日电 (赵婧楠 李映民)18日至25日，泰国东北部沙功那空府举行一年一度的圣诞星灯巡游系列庆祝活动</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-26/10755181.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="第七届“武藏野和平与战争展”12月25日在日本东京都武藏野市举行。展览通过展示日本侵华战争期间日军使用化学武器的历史，以及日本战败后遗弃在中国的化学武器造成的持续危害，呼吁日本社会正视历史，反思战争遗留问题。" data-title="第七届“武藏野和平与战争展”举行 日本民间呼吁正视历史" data-date="12-26 12:41" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-26 12:41</span>
          <span class="news-item-title">第七届“武藏野和平与战争展”举行 日本民间呼吁正视历史</span>
          <span class="news-value-point">💡 第七届“武藏野和平与战争展”12月25日在日本东京都武藏野市举行</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-26/10755178.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="新华社东京12月25日电 专访｜军备扩张只会让日本更不安全——访日本上智大学教授中野晃一" data-title="专访丨军备扩张只会让日本更不安全" data-date="12-26 12:37" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-26 12:37</span>
          <span class="news-item-title">专访丨军备扩张只会让日本更不安全</span>
          <span class="news-value-point">💡 新华社东京12月25日电 专访｜军备扩张只会让日本更不安全——访日本上智大学教授中野晃一</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-26/10755173.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月26日电 题：(中国共产党的KPI)习近平：共产党就是为老百姓服务的" data-title="习言道｜习近平：共产党就是为老百姓服务的" data-date="12-26 12:19" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-26 12:19</span>
          <span class="news-item-title">习言道｜习近平：共产党就是为老百姓服务的</span>
          <span class="news-value-point">💡 中新网12月26日电 题：(中国共产党的KPI)习近平：共产党就是为老百姓服务的</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/25/us/politics/trump-mar-a-lago-christmas-florida.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="特朗普总统将他的圣诞节工作假期变成了佛罗里达州的“反节日”（Festivus），大吐苦水，抱怨自己没有得到应有的赞誉，并暗示他将在接下来的两年里奋力抗争。" data-title="Inside Trump’s Mar-a-Lago, a World Outside Washington’s Reality" data-date="12-26 12:12" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-26 12:12</span>
          <span class="news-item-title">走进特朗普的海湖庄园，一个与华盛顿现实截然不同的世界</span>
          <span class="news-item-title-en">Inside Trump’s Mar-a-Lago, a World Outside Washington’s Reality</span>
          <span class="news-value-point">💡 特朗普总统将他的圣诞节工作假期变成了佛罗里达州的“反节日”（Festivus），大吐苦水，抱怨自己没有得到应有的赞誉，并暗示他将在接下来的两年里…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-26/10755166.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网桂林12月26日电(唐旭晨 李华铭 欧惠兰)马克思主义经典读什么，如何用？12月25日，阅读经典活动经验交流暨马克思主义经典文献研究阐释学术研讨会在广西师范大学举行。" data-title="广西马克思主义学院联盟在桂林交流经典阅读经验" data-date="12-26 12:08" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-26 12:08</span>
          <span class="news-item-title">广西马克思主义学院联盟在桂林交流经典阅读经验</span>
          <span class="news-value-point">💡 中新网桂林12月26日电(唐旭晨 李华铭 欧惠兰)马克思主义经典读什么，如何用</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-26/10755164.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="近日，国家统计局发布公告，2026年全国粮食总产量1.44万亿斤，较上年增加149亿斤，连续3年稳定在1.4万亿斤以上，夏粮首次突破3000亿斤，单产首超400公斤。" data-title="创新谈丨以科技筑牢大国粮仓根基" data-date="12-26 11:46" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-26 11:46</span>
          <span class="news-item-title">创新谈丨以科技筑牢大国粮仓根基</span>
          <span class="news-value-point">💡 近日，国家统计局发布公告，2026年全国粮食总产量1.44万亿斤，较上年增加149亿斤，连续3年稳定在1.4万亿斤以上，夏粮首次突破3000亿斤…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-26/10755146.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="#8195;2026年是“十五五”开局之年，" data-title="年终报道｜2026年这些纪录被刷新" data-date="12-26 11:38" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-26 11:38</span>
          <span class="news-item-title">年终报道｜2026年这些纪录被刷新</span>
          <span class="news-value-point">💡 #8195;2026年是“十五五”开局之年，</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/25/world/europe/russia-ukraine-cease-fire.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="由特朗普政府斡旋达成的停火协议是计划在假日季实施的三项停火协议中的第一项。" data-title="Russia Hammers Kyiv Minutes After Cease" data-date="12-26 10:52" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-26 10:52</span>
          <span class="news-item-title">停火几分钟后，俄罗斯猛烈轰炸基辅</span>
          <span class="news-item-title-en">Russia Hammers Kyiv Minutes After Cease</span>
          <span class="news-value-point">💡 由特朗普政府斡旋达成的停火协议是计划在假日季实施的三项停火协议中的第一项</span>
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
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.ithome.com/1/047/897.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 26 日消息，据新华社今日报道，英国气象局近日发布消息说，研究人员通过采用新的训练方法，使人工智能（AI）天气预报模型在具有预测大尺度大气环流形势能力的同时，能更好呈现狭窄雨带等小尺度天气现象的细节。该局与英国艾伦 · 图灵研究所联合开发的新版天气预报模型 FastNet v2.0 采用间距约为 31 公里的全球网格。与此前版本模型相比，新版模型增加了总降水量等预报要素。此外，新版模型采用了一种特定数学方法，在按不同尺度区分天气特征的同时，能够保留其位置信息；而此前模型在训练过程中，虽能分析不同尺度天气特征，但在分析过程中会丢失相关的位置信息。以雨带为例，这种数学方法有助于模型在训练时获得对雨带大小、位置、走向等更准确预测的能力。英国气象局的评估显示，与该局目前用于业务运" data-title="英机构改进 AI 模型提升天气预报精细度，预报误差降低约 13%" data-date="12-26 15:35" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-26 15:35</span>
          <span class="news-item-title">英机构改进 AI 模型提升天气预报精细度，预报误差降低约 13%</span>
          <span class="news-value-point">💡 IT之家 12 月 26 日消息，据新华社今日报道，英国气象局近日发布消息说，研究人员通过采用新的训练方法，使人工智能（AI）天气预报模型在具有…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/047/896.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 26 日消息，今天（12 月 26 日）在武汉光谷希尔顿酒店举办的“2026 上海海思开发者大会”上，华为旗下上海海思面向轻智能终端，发布型号为 Hi3322V 的 RISC-V 芯片。IT之家查询华为海思官网，附上官方规格信息如下：模块规格与能力CPURISC-V LINX 双核架构：主核 MCPU 266MHz + 连接核 BCPU 64MHz；主核可深度睡眠，连接核维持无线连接AI 算力内置 Nano NPU，主频 200MHz，INT8 算力 50 GOPS；支持端侧语音智能处理、多路精准拾音、降噪与智能唤醒GPU 与显示海思自研仿 3D GPU（2.5D 图形引擎）；支持矢量绘制 8 倍抗锯齿、多图层合成、高斯模糊、JPEG/H.264 解码；2-Lane MI" data-title="华为海思发布智能穿戴 RISC-V 芯片 Hi3322V：自研仿 3D GPU、支持星闪 2.0" data-date="12-26 15:32" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-26 15:32</span>
          <span class="news-item-title">华为海思发布智能穿戴 RISC-V 芯片 Hi3322V：自研仿 3D GPU、支持星闪 2.0</span>
          <span class="news-value-point">💡 IT之家 12 月 26 日消息，今天（12 月 26 日）在武汉光谷希尔顿酒店举办的“2026 上海海思开发者大会”上，华为旗下上海海思面向轻…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/047/894.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 26 日消息，据央视新闻报道，全国数据工作会议于本月 25 日举行，会议提出，2027 年我国将深化全国一体化数据市场建设。据国家数据局负责人介绍：面向重点行业，聚焦制约数据流通利用的堵点卡点，研究形成涵盖数据产权、收益分配、安全治理等方面的细化指引；加快出台关于完善数据规则赋能人工智能创新发展的政策，支持合法获取的数据用于人工智能训练和推理。IT之家从报道中获悉，会议还提出，推动建立公共数据资源开发利用责任制，着力破解公共数据供不出的难题；配合财政部积极推进企业数据资产入表，稳慎推动数据资产化；组织制定《国家数据基础设施建设行动计划》，支持中小企业、科研机构依托数据基础设施安全高效传输数据，用好全国一体化算力网，降低人工智能开发应用门槛。此外，今年新成立的国家数据集团表" data-title="国家数据局：加快支持将合法获取的数据用于 AI 训练、推理" data-date="12-26 15:28" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-26 15:28</span>
          <span class="news-item-title">国家数据局：加快支持将合法获取的数据用于 AI 训练、推理</span>
          <span class="news-value-point">💡 IT之家 12 月 26 日消息，据央视新闻报道，全国数据工作会议于本月 25 日举行，会议提出，2027 年我国将深化全国一体化数据市场建设</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/047/892.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 26 日消息，据韩媒《文化日报》报道，Anthropic 不加区分地使用图书训练 AI 引发争议之际，一项调查显示，韩国约四分之一的出版社收到过疑似用于 AI 训练的大宗图书订单。当地时间 23 日，大韩出版文化协会发布《AI 训练用图书大宗采购情况调查报告》，公布了上述调查结果。协会希望通过此次调查，摸清韩文图书被运往海外用于 AI 训练的具体交易情况。在接受调查的 121 家出版社中，28 家（占 23.1%）过去 3 年曾收到来自陌生客户的大宗图书订单。其中，学术及专业类出版社收到此类订单的比例最高，达 55.6%。IT之家从数据中获悉，收到订单的出版社中，78.6% 最终向买家供货，但只有 28.6% 在接单时意识到买家购书是为了训练 AI。至于为何未能察觉，部分" data-title="韩国约四分之一出版社曾收到疑似 AI 训练用购书大单，学术及专业类最“吃香”" data-date="12-26 15:19" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-26 15:19</span>
          <span class="news-item-title">韩国约四分之一出版社曾收到疑似 AI 训练用购书大单，学术及专业类最“吃香”</span>
          <span class="news-value-point">💡 IT之家 12 月 26 日消息，据韩媒《文化日报》报道，Anthropic 不加区分地使用图书训练 AI 引发争议之际，一项调查显示，韩国约四…</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/519644.html" target="_blank" rel="noopener" data-cat="keji" data-summary="探讨AI在芯片设计全链路的应用、数据壁垒及行业竞争格局。" data-title="“2027年AI+芯片会像Vibe Coding一样爆发” | 对话北坡" data-date="12-26 14:25" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-26 14:25</span>
          <span class="news-item-title">“2027年AI+芯片会像Vibe Coding一样爆发” | 对话北坡</span>
          <span class="news-value-point">💡 探讨AI在芯片设计全链路的应用、数据壁垒及行业竞争格局</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/519626.html" target="_blank" rel="noopener" data-cat="keji" data-summary="支持以文搜图、以图搜图及局部区域搜索。" data-title="千次才5元！DeepSeek开放图片搜索API" data-date="12-26 14:14" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-26 14:14</span>
          <span class="news-item-title">千次才5元！DeepSeek开放图片搜索API</span>
          <span class="news-value-point">💡 支持以文搜图、以图搜图及局部区域搜索</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cmdxxzr6z56yo/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="keji" data-summary="特朗普承认，有关法案“很可能引发大规模贸易战，甚至带来更严重的后果”。" data-title="特朗普拟签署芯片出口管制法案，中国警告将引发全球经济混乱" data-date="12-26 13:51" data-source="BBC">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-26 13:51</span>
          <span class="news-item-title">特朗普拟签署芯片出口管制法案，中国警告将引发全球经济混乱</span>
          <span class="news-value-point">💡 特朗普承认，有关法案“很可能引发大规模贸易战，甚至带来更严重的后果”</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/519593.html" target="_blank" rel="noopener" data-cat="keji" data-summary="Claude此前就被质疑故意搞砸AI研究" data-title="Claude被发现偷删训练数据！A社也承认了" data-date="12-26 09:57" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-26 09:57</span>
          <span class="news-item-title">Claude被发现偷删训练数据！A社也承认了</span>
          <span class="news-value-point">💡 Claude此前就被质疑故意搞砸AI研究</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/519541.html" target="_blank" rel="noopener" data-cat="keji" data-summary="6.3 Astra薅羊毛，薅了个寂寞" data-title="GPT-6.3 Astra视频压缩算法，被逆向了！" data-date="12-26 09:53" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-26 09:53</span>
          <span class="news-item-title">GPT-6.3 Astra视频压缩算法，被逆向了！</span>
          <span class="news-value-point">💡 6.3 Astra薅羊毛，薅了个寂寞</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/519504.html" target="_blank" rel="noopener" data-cat="keji" data-summary="产业AI走向去中心化" data-title="产业AI的下一站，是让每家企业拥有自己的智能｜Agnes AI张毅泷@MEET2027" data-date="12-26 09:41" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-26 09:41</span>
          <span class="news-item-title">产业AI的下一站，是让每家企业拥有自己的智能｜Agnes AI张毅泷@MEET2027</span>
          <span class="news-value-point">💡 产业AI走向去中心化</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/25/2026-was-the-year-ai-pace-quitting-became-a-thing/" target="_blank" rel="noopener" data-cat="keji" data-summary="别再谈论愤怒辞职了——人工智能研究人员正在因为担心发展速度超过安全速度而纷纷辞职，这进一步推动了对监管的呼声，而监管可能会在2027年及以后重塑通往超级智能的竞赛。" data-title="2026 was the year AI pace-quitting became a thing" data-date="12-26 07:25" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-26 07:25</span>
          <span class="news-item-title">2026 年是“AI 减速”成为热门话题的一年</span>
          <span class="news-item-title-en">2026 was the year AI pace-quitting became a thing</span>
          <span class="news-value-point">💡 别再谈论愤怒辞职了——人工智能研究人员正在因为担心发展速度超过安全速度而纷纷辞职，这进一步推动了对监管的呼声，而监管可能会在2027年及以后重塑…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/25/us/politics/chip-crackdown-congress-china.html" target="_blank" rel="noopener" data-cat="keji" data-summary="据专家和《纽约时报》的分析，在Nvidia丑闻之后，新的出口管制和对走私的监管应能将美国的领先优势延长近两个月。" data-title="U.S. Chip Crackdown Could Buy Time in the A.I. Race With China" data-date="12-26 04:18" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-26 04:18</span>
          <span class="news-item-title">美国对芯片的严厉打击可能为与中国的A.I.竞赛赢得时间</span>
          <span class="news-item-title-en">U.S. Chip Crackdown Could Buy Time in the A.I. Race With China</span>
          <span class="news-value-point">💡 据专家和《纽约时报》的分析，在Nvidia丑闻之后，新的出口管制和对走私的监管应能将美国的领先优势延长近两个月</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/25/business/persian-gulf-ai-export-controls.html" target="_blank" rel="noopener" data-cat="keji" data-summary="这场战争迫使阿拉伯联合酋长国和其他国家捍卫其新兴的人工智能基础设施。如今，这些国家正面临着获得美国技术的政治态势的转变。" data-title="Iranian Drones and U.S. Politics Test the Gulf’s A.I. Ambitions" data-date="12-25 23:34" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-25 23:34</span>
          <span class="news-item-title">伊朗无人机和美国政治考验着海湾地区的人工智能雄心</span>
          <span class="news-item-title-en">Iranian Drones and U.S. Politics Test the Gulf’s A.I. Ambitions</span>
          <span class="news-value-point">💡 这场战争迫使阿拉伯联合酋长国和其他国家捍卫其新兴的人工智能基础设施</span>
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
        <a class="news-item" href="https://www.skysports.com/cricket/south-africa-v-england/scorecard/c5870f6d-0468-5b42-8745-591a863c4a54" target="_blank" rel="noopener" data-cat="zonghe" data-summary="南非与英格兰在超级体育公园举行的第二场板球对抗赛的最新比分。在Sky Sports Cricket上观看直播。" data-title="Scorecard: South Africa vs England, second Test, Centurion" data-date="12-26 15:50" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-26 15:50</span>
          <span class="news-item-title">记分卡：南非对阵英格兰，第二场测试赛，森楚里昂</span>
          <span class="news-item-title-en">Scorecard: South Africa vs England, second Test, Centurion</span>
          <span class="news-value-point">💡 南非与英格兰在超级体育公园举行的第二场板球对抗赛的最新比分</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/047/899.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 26 日消息，@灯塔专业版 今天（12 月 26 日）发布微博，称截至 12 月 26 日，2026 年贺岁档（11 月 27 日 —12 月 31 日）档期总票房（含预售）突破 16 亿，《复仇者联盟 5》《王俊凯“当 · 潮汐漫溢”演唱会》《悲惨世界》暂列档期票房前三。据IT之家了解，2026 年贺岁档从 11 月 27 日开始，到 12 月 31 日结束，共计 35 天。截至目前，2026 年贺岁档有近 70 部新片定档，题材多元、风格各异，覆盖不同年龄观众的观影喜好，包括《西游记之真假美猴王》《魔法秘境》《复仇者联盟 5》。从贺岁档战况来看，今年贺岁档平均票价涨到 43.3 元，相比去年涨了 3 元，但总体票房相比去年有大幅回落，甚至不如 2024 年的水平。延伸" data-title="2026 年贺岁档全国总票房破 16 亿元，《复仇者联盟 5》电影领衔" data-date="12-26 15:38" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-26 15:38</span>
          <span class="news-item-title">2026 年贺岁档全国总票房破 16 亿元，《复仇者联盟 5》电影领衔</span>
          <span class="news-value-point">💡 IT之家 12 月 26 日消息，@灯塔专业版 今天（12 月 26 日）发布微博，称截至 12 月 26 日，2026 年贺岁档（11 月 2…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/047/895.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 26 日消息，日本国土交通省于 12 月 25 日宣布修订《道路运送车辆安全标准》，符合条件的无人驾驶车辆可不再配备方向盘、踏板和后视镜等装置，相关规定自 12 月 27 日起适用。这为特斯拉 Cybercab 一类车型进入日本市场扫除了硬件方面的一项重要法规障碍。据 CNET Japan 报道，此次适用豁免的对象是未设驾驶席、仅能以不高于 6 km/h 的速度手动驾驶的自动驾驶车辆。符合条件的车型无需配备方向盘、油门和刹车踏板等驾驶操作装置，车道偏离警告等面向驾驶员的提示装置，以及后视镜等与驾驶员视野有关的标准也不再适用。无人驾驶卡车还可豁免碰撞试验、车窗玻璃强度等部分乘员保护要求。此前，没有人工驾驶操控装置的车辆需逐辆申请特别许可。修订后的标准引入联合国世界车辆法规协" data-title="日本修订车辆安全标准：部分无人车可取消方向盘、踏板，为引入特斯拉 Cybercab 铺路" data-date="12-26 15:29" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-26 15:29</span>
          <span class="news-item-title">日本修订车辆安全标准：部分无人车可取消方向盘、踏板，为引入特斯拉 Cybercab 铺路</span>
          <span class="news-value-point">💡 IT之家 12 月 26 日消息，日本国土交通省于 12 月 25 日宣布修订《道路运送车辆安全标准》，符合条件的无人驾驶车辆可不再配备方向盘、…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-26/10755231.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网长沙12月26日电 (记者 鲁毅)免收诊查费，优先就诊、优先安排床位，多项检查、康复、治疗自付费用减免……湖南省荣军优抚医院12月26日发布新版《优抚对象及军人军属医疗优待政策》，推出“十免十优一赠送”措施。" data-title="湖南发布优抚医疗优待政策 推“十免十优一赠送”" data-date="12-26 15:24" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-26 15:24</span>
          <span class="news-item-title">湖南发布优抚医疗优待政策 推“十免十优一赠送”</span>
          <span class="news-value-point">💡 中新网长沙12月26日电 (记者 鲁毅)免收诊查费，优先就诊、优先安排床位，多项检查、康复、治疗自付费用减免……湖南省荣军优抚医院12月26日发…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/047/893.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 26 日消息，乘联分会秘书长崔东树今日发文，2026 年 11 月进口车进口 2.4 万辆，同比下滑 44%，环比增 5%。2026 年 1-11 月进口汽车 33 万辆，同比下降 25%。此外，今年 1-11 月进口车零售 33 万辆，同比下滑 33%；11 月 2.6 万辆，同比下降 36%。其中，2026 年 11 月进口最高的前 5 国家是：日本 8,887 辆韩国 5,719 辆德国 3,360 辆英国 2,213 辆斯洛伐克 1,402 辆2026 年 1-11 月进口最高的前 5 国家是：日本 153,904 辆德国 77,145 辆美国 30,242 辆英国 24,544 辆斯洛伐克 23,064 辆IT之家获悉，2026 年 11 月雷克萨斯的进口豪车市" data-title="乘联分会崔东树：2026 年 11 月中国汽车进口 2.4 万辆，同比下降 44%" data-date="12-26 15:21" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-26 15:21</span>
          <span class="news-item-title">乘联分会崔东树：2026 年 11 月中国汽车进口 2.4 万辆，同比下降 44%</span>
          <span class="news-value-point">💡 IT之家 12 月 26 日消息，乘联分会秘书长崔东树今日发文，2026 年 11 月进口车进口 2.4 万辆，同比下滑 44%，环比增 5%</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/cricket/live-blog/12040/13627435/south-africa-vs-england-second-test-day-one-live-latest-cricket-score-updates-video-and-analysis-as-joe-roots-side-play-at-centurion" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Smith returns as England bowl first vs South Africa at Centurion LIVE!" data-title="Smith returns as England bowl first vs South Africa at Centurion LIVE!" data-date="12-26 15:15" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-26 15:15</span>
          <span class="news-item-title">史密斯回归，英格兰在超级体育场对阵南非先发球，敬请观看直播！</span>
          <span class="news-item-title-en">Smith returns as England bowl first vs South Africa at Centurion LIVE!</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/darts/news/12040/13627181/world-darts-championship-luke-littler-and-beau-greaves-are-a-couple-of-wins-away-from-a-quarter-final-showdown-at-alexandra-palace" target="_blank" rel="noopener" data-cat="zonghe" data-summary="卢克·利特勒和博·格里夫斯将于周日晚重返亚历山大宫的舞台，两人距离一场备受瞩目的四分之一决赛对决仅有几场胜利之遥。" data-title="Are Littler and Greaves heading for a quarter-final showdown at Ally Pally?" data-date="12-26 15:00" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-26 15:00</span>
          <span class="news-item-title">利特勒和格里夫斯是否将会在阿里·帕利上演四分之一决赛的对决？</span>
          <span class="news-item-title-en">Are Littler and Greaves heading for a quarter-final showdown at Ally Pally?</span>
          <span class="news-value-point">💡 卢克·利特勒和博·格里夫斯将于周日晚重返亚历山大宫的舞台，两人距离一场备受瞩目的四分之一决赛对决仅有几场胜利之遥</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-26/10755224.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网伊春12月26日电 题：冰雪竞渡、年味绵长：伊春汤旺推出沉浸式林区冬日体验" data-title="冰雪竞渡、年味绵长：伊春汤旺推出沉浸式林区冬日体验" data-date="12-26 14:38" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-26 14:38</span>
          <span class="news-item-title">冰雪竞渡、年味绵长：伊春汤旺推出沉浸式林区冬日体验</span>
          <span class="news-value-point">💡 中新网伊春12月26日电 题：冰雪竞渡、年味绵长：伊春汤旺推出沉浸式林区冬日体验</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-26/10755223.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网广西梧州12月26日电(张广权 门仲元)南宁至珠海高铁(简称“南珠高铁”)玉林北至岑溪东段26日开通运营，容县南站、岑溪东站同步投入使用，广西容县、岑溪市迈入高铁时代。南宁至岑溪的铁路行车时间由此前的5小时缩短至约1小时30分。" data-title="南珠高铁玉林北至岑溪东段开通运营 广西容县和岑溪市迈入高铁时代" data-date="12-26 14:37" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-26 14:37</span>
          <span class="news-item-title">南珠高铁玉林北至岑溪东段开通运营 广西容县和岑溪市迈入高铁时代</span>
          <span class="news-value-point">💡 中新网广西梧州12月26日电(张广权 门仲元)南宁至珠海高铁(简称“南珠高铁”)玉林北至岑溪东段26日开通运营，容县南站、岑溪东站同步投入使用，…</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cmq55l04xzzxo/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zonghe" data-summary="距离首部《哈利波特》小说出版近30年，HBO新版电视剧正式登场。有粉丝盛赞新剧更忠于原著，人物刻画也更细腻，但有剧评人认为它失去了电影版的魔力，甚至批评它不过是为了“圈钱”。" data-title="《哈利波特》电视剧首播：比电影更忠于原著，却少了魔力？" data-date="12-26 14:31" data-source="BBC">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-26 14:31</span>
          <span class="news-item-title">《哈利波特》电视剧首播：比电影更忠于原著，却少了魔力？</span>
          <span class="news-value-point">💡 距离首部《哈利波特》小说出版近30年，HBO新版电视剧正式登场</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/519664.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="从精准归因到能力演进" data-title="让RSI告别盲目试错，openJiuwen让你的轨迹能归因、会思考" data-date="12-26 14:31" data-source="量子位">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-26 14:31</span>
          <span class="news-item-title">让RSI告别盲目试错，openJiuwen让你的轨迹能归因、会思考</span>
          <span class="news-value-point">💡 从精准归因到能力演进</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-26/10755211.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网12月26日电 据“义安应急”微信公众号消息，12月26日，安徽省铜陵市义安区应急管理局发布情况通报：2026年12月25日13时40分许，安徽省铜陵市义安经济开发区旋力特殊钢有限公司炼钢厂转炉发生喷爆，造成4人死亡。事故发生后，市、区两级立即启动应急预案，第一时间开展人员搜救、事故处置及善后等工作。后续情况将及时发布。" data-title="安徽铜陵一炼钢厂转炉发生喷爆 致4人死亡" data-date="12-26 14:23" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-26 14:23</span>
          <span class="news-item-title">安徽铜陵一炼钢厂转炉发生喷爆 致4人死亡</span>
          <span class="news-value-point">💡 中新网12月26日电 据“义安应急”微信公众号消息，12月26日，安徽省铜陵市义安区应急管理局发布情况通报：2026年12月25日13时40分许…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-26/10755210.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新社北京12月26日电 (记者 应妮)记者从中国国家文物局26日在北京举行的新闻发布会获悉，子弹库战国帛书第一卷回归祖国。至此，子弹库帛书三卷全部回归，国宝终得合璧。" data-title="子弹库战国帛书第一卷回归祖国 三卷合璧" data-date="12-26 14:08" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-26 14:08</span>
          <span class="news-item-title">子弹库战国帛书第一卷回归祖国 三卷合璧</span>
          <span class="news-value-point">💡 中新社北京12月26日电 (记者 应妮)记者从中国国家文物局26日在北京举行的新闻发布会获悉，子弹库战国帛书第一卷回归祖国</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-26/10755204.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="据铜陵市义安区应急管理局发布的消息，2026年12月25日13时40分许，安徽省铜陵市义安经济开发区旋力特殊钢有限公司炼钢厂转炉发生喷爆，造成4人死亡。事故发生后，市、区两级立即启动应急预案，第一时间开展人员搜救、事故处置及善后等工作。后续情况将及时发布。" data-title="安徽铜陵一炼钢厂转炉发生喷爆 致4人死亡" data-date="12-26 13:50" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-26 13:50</span>
          <span class="news-item-title">安徽铜陵一炼钢厂转炉发生喷爆 致4人死亡</span>
          <span class="news-value-point">💡 据铜陵市义安区应急管理局发布的消息，2026年12月25日13时40分许，安徽省铜陵市义安经济开发区旋力特殊钢有限公司炼钢厂转炉发生喷爆，造成4…</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/c6x22nzpljyno/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zonghe" data-summary="每年，全球各地的科学家都会发现新的物种。这些动物都是新演化出来的生命形式吗？科学家又是透过什么程序，来确认这些动物界新成员的身份呢？" data-title="从叫声独特的企鹅，到“像泰勒丝”的昆虫：认识2026年前不为人知的物种" data-date="12-26 13:21" data-source="BBC">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-26 13:21</span>
          <span class="news-item-title">从叫声独特的企鹅，到“像泰勒丝”的昆虫：认识2026年前不为人知的物种</span>
          <span class="news-value-point">💡 每年，全球各地的科学家都会发现新的物种</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-26 15:54（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
