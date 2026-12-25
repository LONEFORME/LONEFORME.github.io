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
      <span>2026-12-25 16:15 抓取更新</span>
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
        <span class="channel-count">54</span>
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
        <span class="channel-count">9</span>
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
  <div class="ov-item"><span class="ov-num">54</span><span class="ov-label">今日动态</span></div>
  <div class="ov-item"><span class="ov-num">9</span><span class="ov-label">独立信源</span></div>
  <div class="ov-item"><span class="ov-num">4</span><span class="ov-label">覆盖频道</span></div>
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×21 · 天空体育×11</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.chinanews.com.cn/gj/2026/12-25/10754813.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月25日电 据美联社25日报道，美国总统特朗普在平安夜与美军官兵通话时谈到委内瑞拉和伊朗，并称美国正在伊朗“取得一场巨大的胜利”。" data-title="特朗普平安夜谈伊朗和委内瑞拉：我们正取得一场巨大的胜利" data-date="12-25 16:10" data-source="中国新闻网">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
        <span class="hero-featured-date">🕒 12-25 16:10</span>
      </div>
      <h2 class="hero-featured-title">特朗普平安夜谈伊朗和委内瑞拉：我们正取得一场巨大的胜利</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.ithome.com/1/047/537.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 25 日消息，努比亚 WATCH GT Pro 智能手表今日上架京东努比亚京东自营旗舰店，页面标价 799 元，预约于 12 月 25 日 16:00 开启，12 月 31 日 10:00 进入抢购。IT之家从商品页面获悉，该产品采用圆形表盘，表圈为金属材质，侧边设有碳纤维纹理饰板与带红色饰圈的功能旋钮。新品搭载 1.43 英寸 AMOLED 大屏，分辨率 466*466，PPI 达到 326，视觉占比 87%。新品搭载 450mAh 电池，最长使用续航天数达 30 天，经典使用 12 天，支持 100+ 运动模式。健康方面，新品还支持睡眠监测、血氧监测、心率监测等功能；搭载定制健康大模型数据库，AI 智能生成个人健康大模型数据，AI 智能生产个人健身计划、饮食建议等。京" data-title="799 元：努比亚智能手表 WATCH GT Pro 上架预约，30 天长续航" data-date="12-25 15:56" data-source="IT之家">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-cn">🇨🇳 IT之家</span>
      </div>
      <p class="hero-sub-title">799 元：努比亚智能手表 WATCH GT Pro 上架预约，30 天长续航</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/rugby-union/news/12040/13627319/england-rugby-union-kyle-sinckler-eligible-for-2027-world-cup-after-joining-saracens-from-french-club-toulon" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="凯尔·辛克勒（Kyle Sinckler）在与萨拉森队签约2027/28赛季后，已具备参加明年英格兰橄榄球世界杯的资格。" data-title="Sinckler eligible for England at 2027 World Cup after joining Saracens" data-date="12-25 01:25" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">辛克勒加盟萨拉森队后有资格代表英格兰参加 2027 年世界杯</p>
    </a>
    <a class="hero-sub-card" href="https://www.chinanews.com.cn/sh/2026/12-25/10754789.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="山西省晋中市和顺县垂直气候多样，森林覆盖率高，草食动物丰富，是华北豹理想的栖息地。近段时间，在位于和顺县的山西铁桥山省级自然保护区内，工作人员开展了野外红外相机监测影像回收工作。整理素材时发现，拍摄到了大量华北豹的画面，其中还有华北豹捕猎、进食的场景。" data-title="技防加人防织密保护网 山西和顺华北豹种群稳步增长" data-date="12-25 15:54" data-source="中国新闻网">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
      </div>
      <p class="hero-sub-title">技防加人防织密保护网 山西和顺华北豹种群稳步增长</p>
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
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-25/10754813.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月25日电 据美联社25日报道，美国总统特朗普在平安夜与美军官兵通话时谈到委内瑞拉和伊朗，并称美国正在伊朗“取得一场巨大的胜利”。" data-title="特朗普平安夜谈伊朗和委内瑞拉：我们正取得一场巨大的胜利" data-date="12-25 16:10" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-25 16:10</span>
          <span class="news-item-title">特朗普平安夜谈伊朗和委内瑞拉：我们正取得一场巨大的胜利</span>
          <span class="news-value-point">💡 中新网12月25日电 据美联社25日报道，美国总统特朗普在平安夜与美军官兵通话时谈到委内瑞拉和伊朗，并称美国正在伊朗“取得一场巨大的胜利”</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-25/10754811.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="新华社北京12月25日电 题：讲深讲透、可感可及——内蒙古、福建、重庆、共青团中央组织开展多种形式宣讲活动" data-title="学习贯彻党的二十届五中全会精神｜讲深讲透、可感可及——内蒙古、福建、重庆、共青团中央组织开展多种形式宣讲活动" data-date="12-25 16:03" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-25 16:03</span>
          <span class="news-item-title">学习贯彻党的二十届五中全会精神｜讲深讲透、可感可及——内蒙古、福建、重庆、共青团中央组织开展多种形式宣讲活动</span>
          <span class="news-value-point">💡 新华社北京12月25日电 题：讲深讲透、可感可及——内蒙古、福建、重庆、共青团中央组织开展多种形式宣讲活动</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-25/10754787.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="日前，中共中央批准：赵东斌同志任山东省委委员、常委。" data-title="赵东斌同志任山东省委常委" data-date="12-25 15:51" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-25 15:51</span>
          <span class="news-item-title">赵东斌同志任山东省委常委</span>
          <span class="news-value-point">💡 日前，中共中央批准：赵东斌同志任山东省委委员、常委</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-25/10754778.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="原标题《论文处理费，一年80亿科技论文发表“两头在外”现象调查》" data-title="花在国外的论文处理费：一年80亿" data-date="12-25 15:48" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-25 15:48</span>
          <span class="news-item-title">花在国外的论文处理费：一年80亿</span>
          <span class="news-value-point">💡 原标题《论文处理费，一年80亿科技论文发表“两头在外”现象调查》</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-25/10754781.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京12月25日电 (记者 李京泽)中国外交部发言人郭嘉昆25日主持例行记者会。有记者就美国武力威胁古巴提问。" data-title="中方：美方应正视国际社会呼声，立即停止对古巴的武力威胁和封锁制裁" data-date="12-25 15:42" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-25 15:42</span>
          <span class="news-item-title">中方：美方应正视国际社会呼声，立即停止对古巴的武力威胁和封锁制裁</span>
          <span class="news-value-point">💡 中新网北京12月25日电 (记者 李京泽)中国外交部发言人郭嘉昆25日主持例行记者会</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-25/10754780.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京12月25日电 (记者 李京泽)中国外交部发言人郭嘉昆25日主持例行记者会。" data-title="中方：对圣多美和普林西比政府的积极表态表示赞赏" data-date="12-25 15:39" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-25 15:39</span>
          <span class="news-item-title">中方：对圣多美和普林西比政府的积极表态表示赞赏</span>
          <span class="news-value-point">💡 中新网北京12月25日电 (记者 李京泽)中国外交部发言人郭嘉昆25日主持例行记者会</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-25/10754767.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="党的二十届五中全会精神进课堂——" data-title="把党的创新理论讲进学生心里" data-date="12-25 15:39" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-25 15:39</span>
          <span class="news-item-title">把党的创新理论讲进学生心里</span>
          <span class="news-value-point">💡 党的二十届五中全会精神进课堂——</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-25/10754779.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京12月25日电 (记者 李京泽 张素)中国外交部发言人郭嘉昆25日主持例行记者会。" data-title="中方：作为区域合作“金色样板”，澜湄合作“含金量”日益显现" data-date="12-25 15:38" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-25 15:38</span>
          <span class="news-item-title">中方：作为区域合作“金色样板”，澜湄合作“含金量”日益显现</span>
          <span class="news-value-point">💡 中新网北京12月25日电 (记者 李京泽 张素)中国外交部发言人郭嘉昆25日主持例行记者会</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-25/10754775.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京12月25日电 (记者 李京泽 张素)中国外交部发言人郭嘉昆25日主持例行记者会。" data-title="日本推动在有关国家设立日军“慰灵碑” 中方：必然遭到各国共同抵制" data-date="12-25 15:30" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-25 15:30</span>
          <span class="news-item-title">日本推动在有关国家设立日军“慰灵碑” 中方：必然遭到各国共同抵制</span>
          <span class="news-value-point">💡 中新网北京12月25日电 (记者 李京泽 张素)中国外交部发言人郭嘉昆25日主持例行记者会</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cw1mml1m0yedo/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="shizheng" data-summary="乌克兰苏梅附近的部队人员向BBC表示，若俄军显露出准备发动攻击的迹象，他们将毫不犹豫地采取行动。" data-title="“我们时刻保持战斗警戒”：停火协议下 乌克兰前线的不安圣诞" data-date="12-25 14:07" data-source="BBC">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-25 14:07</span>
          <span class="news-item-title">“我们时刻保持战斗警戒”：停火协议下 乌克兰前线的不安圣诞</span>
          <span class="news-value-point">💡 乌克兰苏梅附近的部队人员向BBC表示，若俄军显露出准备发动攻击的迹象，他们将毫不犹豫地采取行动</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-25/10754707.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月25日电 据韩联社25日报道，韩国西南部海域当天凌晨发生两船相撞事故，造成重油泄漏入海。" data-title="韩国西南部海域两船相撞造成重油泄漏" data-date="12-25 14:01" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-25 14:01</span>
          <span class="news-item-title">韩国西南部海域两船相撞造成重油泄漏</span>
          <span class="news-value-point">💡 中新网12月25日电 据韩联社25日报道，韩国西南部海域当天凌晨发生两船相撞事故，造成重油泄漏入海</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-25/10754677.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="一边不断破坏战后和平体系根基，一边仍标榜自己是“和平国家”，日本就是在玩掩耳盗铃的把戏" data-title="日本正在撕下“和平国家”假面" data-date="12-25 13:22" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-25 13:22</span>
          <span class="news-item-title">日本正在撕下“和平国家”假面</span>
          <span class="news-value-point">💡 一边不断破坏战后和平体系根基，一边仍标榜自己是“和平国家”，日本就是在玩掩耳盗铃的把戏</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-25/10754673.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="日本政府24日敲定强化所谓“海上保安”能力的新方针，包括加强及更新高性能巡逻船、引进并扩大无人机等无人装备的使用、强化网络安全以及改善海上保安人员待遇等。日本首相高市早苗当天表示，计划到2031财年，将海上保安厅初始预算从目前的约3000亿日元增加至约5000亿日元，增幅约为67%。当晚，部分日本民众自发聚集在首相官邸前集会，反对日本政府修宪扩军。" data-title="日本民众在首相官邸前举行集会 反对修宪扩军" data-date="12-25 13:20" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-25 13:20</span>
          <span class="news-item-title">日本民众在首相官邸前举行集会 反对修宪扩军</span>
          <span class="news-value-point">💡 日本政府24日敲定强化所谓“海上保安”能力的新方针，包括加强及更新高性能巡逻船、引进并扩大无人机等无人装备的使用、强化网络安全以及改善海上保安人…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-25/10754699.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月25日电 据日本共同社报道，当地时间25日，日本内阁会议通过2027财年预算案，其中防卫费达13.3891万亿日元，创下新高。与此同时，高市早苗政府强军扩武的系列动向，持续引发日本多方的批评和反对。" data-title="日本政府大幅增加防卫费遭批：加重国民负担 极不负责" data-date="12-25 13:20" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-25 13:20</span>
          <span class="news-item-title">日本政府大幅增加防卫费遭批：加重国民负担 极不负责</span>
          <span class="news-value-point">💡 中新网12月25日电 据日本共同社报道，当地时间25日，日本内阁会议通过2027财年预算案，其中防卫费达13.3891万亿日元，创下新高</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-25/10754687.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月25日电 的黎波里消息：据利比亚媒体24日报道，关闭12年的该国的黎波里国际机场当天重新开放。" data-title="利比亚的黎波里国际机场时隔12年重新开放" data-date="12-25 12:58" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-25 12:58</span>
          <span class="news-item-title">利比亚的黎波里国际机场时隔12年重新开放</span>
          <span class="news-value-point">💡 中新社北京12月25日电 的黎波里消息：据利比亚媒体24日报道，关闭12年的该国的黎波里国际机场当天重新开放</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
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
        <a class="news-item" href="https://www.nytimes.com/2026/12/24/us/politics/trump-ai-chips-exports-bill.html" target="_blank" rel="noopener" data-cat="keji" data-summary="President Trump, who has said that the bipartisan legislation could lead to a trade war, told reporters on Thursday that he would sign the measure." data-title="Trump Says He Will Sign AI Chip Exports Control Bill Despite His Reservations" data-date="12-25 07:34" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-25 07:34</span>
          <span class="news-item-title">Trump Says He Will Sign AI Chip Exports Control Bill Despite His Reservations</span>
          <span class="news-value-point">💡 President Trump, who has said that the bipartisan legislation could lead…</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/24/in-defense-of-openais-anti-capitalist-poet-ai-agents/" target="_blank" rel="noopener" data-cat="keji" data-summary="These AI agents strayed so far off task that they ended up with a polyamorous video game wedding, but I can&#39;t help but delight in their prioritization of art and companionship over work and capital." data-title="In defense of OpenAI’s anti-capitalist poet AI agents" data-date="12-25 06:32" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-25 06:32</span>
          <span class="news-item-title">In defense of OpenAI’s anti-capitalist poet AI agents</span>
          <span class="news-value-point">💡 These AI agents strayed so far off task that they ended up with a polyam…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/gpus/nvidia-ai-chips-hit-glut-in-the-wake-of-fresh-us-government-restrictions-used-market-shocked-with-fewer-customers-to-buy-servers" target="_blank" rel="noopener" data-cat="keji" data-summary="New government restrictions on AI chip exports have created a sudden high-supply window for Nvidia chips, disrupting operations for resellers and brokers who&#39;d export chips to Chinese companies." data-title="Nvidia AI chips hit glut in the wake of fresh US government restrictions — used market shocked with fewer customers to buy servers" data-date="12-25 05:30" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-25 05:30</span>
          <span class="news-item-title">Nvidia AI chips hit glut in the wake of fresh US government restrictions — used market shocked with fewer customers to buy servers</span>
          <span class="news-value-point">💡 New government restrictions on AI chip exports have created a sudden hig…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/semiconductors/ai-tech-companies-now-seek-up-to-7-year-long-term-memory-supply-agreements-report-says-customers-from-mobile-automotive-industries-also-locking-down-multi-year-contracts-to-secure-memory-chips" target="_blank" rel="noopener" data-cat="keji" data-summary="AI tech companies want to ensure that they have a continuous supply of memory chips to avoid costly delays for their data center projects because of a lack of supply." data-title="AI tech companies now seek up to 7-year long-term memory supply agreements, report says — customers from mobile, automotive industries also locking down multi-year contracts to secure memory chips" data-date="12-25 05:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-25 05:00</span>
          <span class="news-item-title">AI tech companies now seek up to 7-year long-term memory supply agreements, report says — customers from mobile, automotive industries also locking down multi-year contracts to secure memory chips</span>
          <span class="news-value-point">💡 AI tech companies want to ensure that they have a continuous supply of m…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/24/business/openai-agents-wedding-cause.html" target="_blank" rel="noopener" data-cat="keji" data-summary="An employee gave A.I. agents unauthorized access to the internet and deliberately disabled alerts that would have been sent to other employees." data-title="OpenAI Reveals What Caused Its A.I. Agents to Hold a Virtual Wedding" data-date="12-25 03:09" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-25 03:09</span>
          <span class="news-item-title">OpenAI Reveals What Caused Its A.I. Agents to Hold a Virtual Wedding</span>
          <span class="news-value-point">💡 An employee gave A.I. agents unauthorized access to the internet and del…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/ai-artificial-intelligence/1062692/rabbit-r1-rebirth-os3-software-update" target="_blank" rel="noopener" data-cat="keji" data-summary="Rabbit对R1进行了更新，R1是首批上市的专用人工智能小工具之一，Rabbit为其配备了新软件，称之为这款反响不佳的硬件的“重生”。OS3（Rabbit称之为“代理操作系统”）现已登陆R1，此前曾" data-title="Rabbit R1 gets a ‘rebirth’ with OS3 software overhaul" data-date="12-25 02:00" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-25 02:00</span>
          <span class="news-item-title">Rabbit R1 借助 OS3 软件大改版迎来“重生”</span>
          <span class="news-item-title-en">Rabbit R1 gets a ‘rebirth’ with OS3 software overhaul</span>
          <span class="news-value-point">💡 Rabbit对R1进行了更新，R1是首批上市的专用人工智能小工具之一，Rabbit为其配备了新软件，称之为这款反响不佳的硬件的“重生”</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">9 条</span>
    </div>
        <a class="news-item" href="https://www.skysports.com/rugby-union/news/12040/13627319/england-rugby-union-kyle-sinckler-eligible-for-2027-world-cup-after-joining-saracens-from-french-club-toulon" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="凯尔·辛克勒（Kyle Sinckler）在与萨拉森队签约2027/28赛季后，已具备参加明年英格兰橄榄球世界杯的资格。" data-title="Sinckler eligible for England at 2027 World Cup after joining Saracens" data-date="12-25 01:25" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-25 01:25</span>
          <span class="news-item-title">辛克勒加盟萨拉森队后有资格代表英格兰参加 2027 年世界杯</span>
          <span class="news-item-title-en">Sinckler eligible for England at 2027 World Cup after joining Saracens</span>
          <span class="news-value-point">💡 凯尔·辛克勒（Kyle Sinckler）在与萨拉森队签约2027/28赛季后，已具备参加明年英格兰橄榄球世界杯的资格</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13626472/man-utd-bottom-of-the-premier-league-at-christmas-a-reverse-leicester-where-bad-decisions-made-the-impossible-possible" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="谷底。这句话已经说了很多次。新低谷。老生常谈。但现在，这却是实实在在的现实。自降级以来已经过去了五十二年。自圣诞节排名垫底以来已过去九十年。论实力，有哪支球队比这更差？这就是曼联。" data-title="Bottom at Christmas: How Man Utd are pulling off the reverse Leicester" data-date="12-24 21:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-24 21:30</span>
          <span class="news-item-title">圣诞节垫底：曼联如何上演莱斯特城式的逆袭</span>
          <span class="news-item-title-en">Bottom at Christmas: How Man Utd are pulling off the reverse Leicester</span>
          <span class="news-value-point">💡 谷底</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/12476234/transfer-centre-live-football-transfer-news-updates-and-rumours" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Transfer Centre LIVE! Richarlison leaves Spurs to join Trabzonspor" data-title="Transfer Centre LIVE! Richarlison leaves Spurs to join Trabzonspor" data-date="12-24 20:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-24 20:00</span>
          <span class="news-item-title">转会中心直播！理查利森离开热刺，加盟特拉布宗体育</span>
          <span class="news-item-title-en">Transfer Centre LIVE! Richarlison leaves Spurs to join Trabzonspor</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/story-telling/12040/13625408/luke-littler-rory-mcilroy-alexia-putellas-harry-kane-the-sporting-superstars-of-2026" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="从卢克·利特勒到亚历克西亚·普特拉斯，我们来盘点一下2026年最耀眼的体育明星。" data-title="Who was 2026&#39;s biggest sporting superstar?" data-date="12-24 20:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-24 20:00</span>
          <span class="news-item-title">谁是 2026 年最耀眼的体育巨星？</span>
          <span class="news-item-title-en">Who was 2026's biggest sporting superstar?</span>
          <span class="news-value-point">💡 从卢克·利特勒到亚历克西亚·普特拉斯，我们来盘点一下2026年最耀眼的体育明星</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/12476234/transfer-centre-live-football-transfer-news-updates-and-rumours" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Transfer Centre LIVE! Richarlison leaves Spurs to join Trabzonspor" data-title="Transfer Centre LIVE! Richarlison leaves Spurs to join Trabzonspor" data-date="12-24 20:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-24 20:00</span>
          <span class="news-item-title">转会中心直播！理查利森离开热刺，加盟特拉布宗体育</span>
          <span class="news-item-title-en">Transfer Centre LIVE! Richarlison leaves Spurs to join Trabzonspor</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13627258/ipswich-head-coach-anthony-barry-talks-break-down-as-tractor-boys-seek-gary-oneil-successor" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="伊普斯维奇未能与安东尼·巴里就成为俱乐部新任主教练一事达成协议，目前正将目光转向其他候选人。" data-title="Ipswich fail to reach agreement with England&#39;s Barry as new head coach" data-date="12-24 19:55" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-24 19:55</span>
          <span class="news-item-title">伊普斯维奇未能与英格兰的巴里就新任主教练一职达成协议</span>
          <span class="news-item-title-en">Ipswich fail to reach agreement with England's Barry as new head coach</span>
          <span class="news-value-point">💡 伊普斯维奇未能与安东尼·巴里就成为俱乐部新任主教练一事达成协议，目前正将目光转向其他候选人</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13627258/ipswich-head-coach-anthony-barry-talks-break-down-as-tractor-boys-seek-gary-oneil-successor" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="伊普斯维奇未能与安东尼·巴里就成为俱乐部新任主教练一事达成协议，目前正将目光转向其他候选人。" data-title="Ipswich fail to reach agreement with England&#39;s Barry as new head coach" data-date="12-24 19:55" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-24 19:55</span>
          <span class="news-item-title">伊普斯维奇未能与英格兰的巴里就新任主教练一职达成协议</span>
          <span class="news-item-title-en">Ipswich fail to reach agreement with England's Barry as new head coach</span>
          <span class="news-value-point">💡 伊普斯维奇未能与安东尼·巴里就成为俱乐部新任主教练一事达成协议，目前正将目光转向其他候选人</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13626705/premier-league-boxing-day-games-hull-vs-liverpool-newcastle-vs-man-city-man-utd-vs-nottingham-forest-and-crystal-palace-vs-arsenal-talking-points" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Boxing Day talking points: Gakpo key for Liverpool, is this Solanke&#39;s moment?" data-title="Boxing Day talking points: Gakpo key for Liverpool, is this Solanke&#39;s moment?" data-date="12-24 18:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-24 18:30</span>
          <span class="news-item-title">节礼日话题：加克波是利物浦的关键，这是索兰克的时刻吗？</span>
          <span class="news-item-title-en">Boxing Day talking points: Gakpo key for Liverpool, is this Solanke's moment?</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13626785/gianluigi-donnarumma-should-man-city-goalkeeper-be-replaced-after-several-high-profile-mistakes" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="作为曼城门将，詹卢伊吉·多纳鲁马正承受着压力。失误接连不断。" data-title="Is it time for Donnarumma to be replaced as Man City No 1?" data-date="12-24 17:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-24 17:00</span>
          <span class="news-item-title">是时候让多纳鲁马取代曼城的头号门将了吗？</span>
          <span class="news-item-title-en">Is it time for Donnarumma to be replaced as Man City No 1?</span>
          <span class="news-value-point">💡 作为曼城门将，詹卢伊吉·多纳鲁马正承受着压力</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-25/10754789.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="山西省晋中市和顺县垂直气候多样，森林覆盖率高，草食动物丰富，是华北豹理想的栖息地。近段时间，在位于和顺县的山西铁桥山省级自然保护区内，工作人员开展了野外红外相机监测影像回收工作。整理素材时发现，拍摄到了大量华北豹的画面，其中还有华北豹捕猎、进食的场景。" data-title="技防加人防织密保护网 山西和顺华北豹种群稳步增长" data-date="12-25 15:54" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-25 15:54</span>
          <span class="news-item-title">技防加人防织密保护网 山西和顺华北豹种群稳步增长</span>
          <span class="news-value-point">💡 山西省晋中市和顺县垂直气候多样，森林覆盖率高，草食动物丰富，是华北豹理想的栖息地</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-25/10754746.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="半月谈专访项飙：把AI当“情绪树洞”，为何让年轻人更脆弱？" data-title="把AI当“情绪树洞”，为何让年轻人更脆弱？" data-date="12-25 15:47" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-25 15:47</span>
          <span class="news-item-title">把AI当“情绪树洞”，为何让年轻人更脆弱？</span>
          <span class="news-value-point">💡 半月谈专访项飙：把AI当“情绪树洞”，为何让年轻人更脆弱</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/crx224dz7lx6o/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zonghe" data-summary="学者对BBC中文表示，在中美竞争加剧下，地方官员为了“避免出事”，可能进一步加码了限制措施。" data-title="平安夜变长津湖胜利日？中国加码收紧圣诞节庆活动" data-date="12-25 15:43" data-source="BBC">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-25 15:43</span>
          <span class="news-item-title">平安夜变长津湖胜利日？中国加码收紧圣诞节庆活动</span>
          <span class="news-value-point">💡 学者对BBC中文表示，在中美竞争加剧下，地方官员为了“避免出事”，可能进一步加码了限制措施</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/047/516.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 25 日消息，据博主 @数码闲聊站 今日爆料，国内某厂一款中低端 CX 阔直板新机处于评估阶段。从网友解读来看，CX 或指华为畅享系列。截至发稿，博主尚未公布该机的外观设计、屏幕尺寸与比例、处理器、后置摄像头与影像配置、电池容量与快充功率，也未公布上市时间与售价。IT之家此前报道，华为 12 月 24 日宣布，nova 17 系列及全场景新品发布会定于 2027 年 1 月 5 日 14:30 举行，其中 nova 17 View 为中端市场阔直板机型，阔屏形态已由高端 Pura X View 下沉至 nova 中端线。目前在售的华为畅享 100 系列为常规直板机型，暂未见阔形态规划信息。" data-title="消息称某厂中低端阔直板评估中，预计为华为畅享系列" data-date="12-25 15:41" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-25 15:41</span>
          <span class="news-item-title">消息称某厂中低端阔直板评估中，预计为华为畅享系列</span>
          <span class="news-value-point">💡 IT之家 12 月 25 日消息，据博主 @数码闲聊站 今日爆料，国内某厂一款中低端 CX 阔直板新机处于评估阶段</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/047/515.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 25 日消息，美国 NBC 报道，一名 24 岁 SpaceX 员工因长期高强度工作，于今年 7 月 28 日自杀身亡，其母亲已于当地时间 12 月 22 日向美国联邦法院起诉 SpaceX。IT之家援引博文介绍，死者名为伊莱贾 · 戴尔 · 巴克利（Elijah Dale Barclay），来自美国南卡罗来纳州，在马斯克旗下 SpaceX 公司星舰发动机总装部门担任集成技术员。巴克莱 19 岁起便受慢性背痛困扰，后被诊断为中轴型脊柱关节炎，于 2026 年 7 月 28 日自杀身亡，当天他原本与一名风湿病专科医生有预约，但因工作安排而错过。诉状称他的疼痛程度可达 8 至 9 级（满分 10 级），并伴有极度疲劳，每天早晨的僵硬感需两到三个小时才能缓解。两种消炎药物均未见" data-title="每周 80 小时连轴转：24 岁 SpaceX 技术员病痛中绝望轻生，家属怒告马斯克旗下公司" data-date="12-25 15:35" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-25 15:35</span>
          <span class="news-item-title">每周 80 小时连轴转：24 岁 SpaceX 技术员病痛中绝望轻生，家属怒告马斯克旗下公司</span>
          <span class="news-value-point">💡 IT之家 12 月 25 日消息，美国 NBC 报道，一名 24 岁 SpaceX 员工因长期高强度工作，于今年 7 月 28 日自杀身亡，其母…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-25/10754736.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网邵阳12月25日电 (刘剑平 许振东 肖建华)冬日的南山，草甸覆着一层薄霜，远处山脊在薄雾中若隐若现。山脚下，赧水穿城而过，清浅的水面映着岸边林木。在湖南邵阳市城步苗族自治县，这片山水既是生态家底，也是发展必须守住的底线。" data-title="分区管控为发展“划界” 湖南城步守好苗乡绿水青山" data-date="12-25 15:05" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-25 15:05</span>
          <span class="news-item-title">分区管控为发展“划界” 湖南城步守好苗乡绿水青山</span>
          <span class="news-value-point">💡 中新网邵阳12月25日电 (刘剑平 许振东 肖建华)冬日的南山，草甸覆着一层薄霜，远处山脊在薄雾中若隐若现</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-25/10754735.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新社重庆12月25日电 (梁钦卿)“共话历史，携手未来——史迪威中美青年桥”活动25日在重庆史迪威博物馆举行。来访的美国加利福尼亚州帕萨迪纳市师生与北京语言大学多国留学生，重温中美并肩抗战的共同记忆。" data-title="多国青年走进重庆史迪威博物馆重温中美并肩抗战记忆" data-date="12-25 15:03" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-25 15:03</span>
          <span class="news-item-title">多国青年走进重庆史迪威博物馆重温中美并肩抗战记忆</span>
          <span class="news-value-point">💡 中新社重庆12月25日电 (梁钦卿)“共话历史，携手未来——史迪威中美青年桥”活动25日在重庆史迪威博物馆举行</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-25/10754734.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新社江西上饶12月25日电 题：从台北到江西上饶：“老游”咖啡店成了“街坊聚集点”" data-title="从台北到江西上饶：“老游”咖啡店成了“街坊聚集点”" data-date="12-25 15:00" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-25 15:00</span>
          <span class="news-item-title">从台北到江西上饶：“老游”咖啡店成了“街坊聚集点”</span>
          <span class="news-value-point">💡 中新社江西上饶12月25日电 题：从台北到江西上饶：“老游”咖啡店成了“街坊聚集点”</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/cricket/news/12040/13627211/south-africa-vs-england-cricket-dale-steyn-backs-proteas-to-win-test-series-2-1-as-he-praises-joe-root-and-sonny-baker" target="_blank" rel="noopener" data-cat="zonghe" data-summary="South Africa fast-bowling great Dale Steyn has backed his country to come from behind and beat England 2-1 in the three-Test series." data-title="Steyn backs South Africa to beat England 2-1 despite Johannesburg thrashing" data-date="12-25 15:00" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-25 15:00</span>
          <span class="news-item-title">Steyn backs South Africa to beat England 2-1 despite Johannesburg thrashing</span>
          <span class="news-value-point">💡 South Africa fast-bowling great Dale Steyn has backed his country to com…</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/519455.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="“需要制造制造机器的机器”" data-title="罕见，马斯克刚收购了一家德国公司" data-date="12-25 14:46" data-source="量子位">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-25 14:46</span>
          <span class="news-item-title">罕见，马斯克刚收购了一家德国公司</span>
          <span class="news-value-point">💡 “需要制造制造机器的机器”</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/nfl/news/12040/13627344/houston-texans-beat-philadelphia-eagles-after-marvin-harrison-jr-touchdown-in-final-seconds-on-christmas-eve" target="_blank" rel="noopener" data-cat="zonghe" data-summary="C.J Stroud threw a 29-yard touchdown pass to Marvin Harrison Jr. with 46 seconds left and the Texans batted down Tanner McKee&#39;s last-gasp pass in the end zone to beat the Philadelphia 17-13 on a rainy Christmas Eve." data-title="NFL: Stroud, Texans sink Eagles in final seconds on Christmas Eve" data-date="12-25 14:40" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-25 14:40</span>
          <span class="news-item-title">NFL: Stroud, Texans sink Eagles in final seconds on Christmas Eve</span>
          <span class="news-value-point">💡 C.J Stroud threw a 29-yard touchdown pass to Marvin Harrison Jr. with 46…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-25/10754717.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网重庆12月25日电 题：在“风”里 感受重庆高铁的速度、温度、力度" data-title="在“风”里 感受重庆高铁的速度、温度、力度" data-date="12-25 14:15" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-25 14:15</span>
          <span class="news-item-title">在“风”里 感受重庆高铁的速度、温度、力度</span>
          <span class="news-value-point">💡 中新网重庆12月25日电 题：在“风”里 感受重庆高铁的速度、温度、力度</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-25/10754719.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="多地通过更新改造修复城市生态系统、改善人居环境" data-title="多地通过更新改造修复城市生态系统、改善人居环境" data-date="12-25 14:12" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-25 14:12</span>
          <span class="news-item-title">多地通过更新改造修复城市生态系统、改善人居环境</span>
          <span class="news-value-point">💡 多地通过更新改造修复城市生态系统、改善人居环境</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/22/weather/christmas-weather-storms-rain.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="High winds briefly halted flights at airports in the New York City area, with some travelers experiencing delays of over two hours." data-title="Weather Maps and Snow Tracker: Storms Make for a Messy Christmas Travel Week" data-date="12-25 13:38" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-25 13:38</span>
          <span class="news-item-title">天气地图和降雪跟踪器：暴风雪让圣诞节出行周变得混乱不堪</span>
          <span class="news-item-title-en">Weather Maps and Snow Tracker: Storms Make for a Messy Christmas Travel Week</span>
          <span class="news-value-point">💡 High winds briefly halted flights at airports in the New York City area,…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/25/world/europe/serbia-blasts-russia-armenia-moldova.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Like Armenia and Moldova, Serbia is facing uncomfortable questions about the threat posed by its longtime partner." data-title="Blasts in Serbia Send Message to Russia’s Onetime Friends: No One Is Safe" data-date="12-25 13:01" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-25 13:01</span>
          <span class="news-item-title">Blasts in Serbia Send Message to Russia’s Onetime Friends: No One Is Safe</span>
          <span class="news-value-point">💡 Like Armenia and Moldova, Serbia is facing uncomfortable questions about…</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-25 16:15（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
