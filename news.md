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
      <span>2026-12-14 06:59 抓取更新</span>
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
        <span class="channel-count">59</span>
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
  <div class="ov-item"><span class="ov-num">59</span><span class="ov-label">今日动态</span></div>
  <div class="ov-item"><span class="ov-num">9</span><span class="ov-label">独立信源</span></div>
  <div class="ov-item"><span class="ov-num">4</span><span class="ov-label">覆盖频道</span></div>
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×14 · 天空体育×11</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.chinanews.com.cn/gj/2026/12-14/10748058.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月14日电 当地时间12月13日，联合国秘书长古特雷斯通过发言人就塞尔维亚军工厂爆炸事件发表声明。" data-title="塞军工厂爆炸事故遇难人数升至14人 古特雷斯发声" data-date="12-14 06:51" data-source="中国新闻网">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
        <span class="hero-featured-date">🕒 12-14 06:51</span>
      </div>
      <h2 class="hero-featured-title">塞军工厂爆炸事故遇难人数升至14人 古特雷斯发声</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.nytimes.com/2026/12/13/business/china-us-rare-earths.html" target="_blank" rel="noopener" data-cat="keji" data-summary="一些金属的价格在中国飙升至其价格的100多倍，供应中断可能会威胁到Nvidia先进芯片的生产。" data-title="Rare Earth Shortages Raise the Stakes for Trump’s Meeting With Xi" data-date="12-14 06:44" data-source="纽约时报">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
      </div>
      <p class="hero-sub-title">稀土短缺加大了特朗普与习近平会晤的赌注</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/football/news/12040/13623511/manchester-united-mauricio-pochettino-says-squad-good-enough-to-avoid-premier-league-relegation-despite-crystal-palace-defeat" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼联主教练毛里西奥·波切蒂诺（Mauricio Pochettino）被迫坚持认为，尽管在对阵水晶宫的比赛中以 1:2 落败，跌至英超联赛的垫底位置，但他的球队“足够出色”，能够保级。" data-title="Poch: Man Utd &#39;good enough&#39; to stay up despite dropping joint" data-date="12-14 06:36" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">波切蒂诺：尽管跌出前四，但曼联“足够出色”以保住排名</p>
    </a>
    <a class="hero-sub-card" href="https://www.chinanews.com.cn/sh/2026/12-14/10748055.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中国地震台网正式测定：12月14日05时13分，在甘肃白银市会宁县(北纬35.79度，东经105.38度)发生5.8级地震，震源深度10公里。" data-title="甘肃白银市会宁县发生5.8级地震 宁夏固原集结消防救援力量" data-date="12-14 06:48" data-source="中国新闻网">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
      </div>
      <p class="hero-sub-title">甘肃白银市会宁县发生5.8级地震 宁夏固原集结消防救援力量</p>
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
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-14/10748058.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月14日电 当地时间12月13日，联合国秘书长古特雷斯通过发言人就塞尔维亚军工厂爆炸事件发表声明。" data-title="塞军工厂爆炸事故遇难人数升至14人 古特雷斯发声" data-date="12-14 06:51" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-14 06:51</span>
          <span class="news-item-title">塞军工厂爆炸事故遇难人数升至14人 古特雷斯发声</span>
          <span class="news-value-point">💡 中新网12月14日电 当地时间12月13日，联合国秘书长古特雷斯通过发言人就塞尔维亚军工厂爆炸事件发表声明</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-14/10748049.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="当地时间13日晚，据巴勒斯坦方面消息，以军战机当晚向加沙地带南部汗尤尼斯以北发射两枚导弹，造成1名巴勒斯坦人死亡、另有数人受伤。" data-title="以军空袭加沙地带多地造成3死多伤" data-date="12-14 06:07" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-14 06:07</span>
          <span class="news-item-title">以军空袭加沙地带多地造成3死多伤</span>
          <span class="news-value-point">💡 当地时间13日晚，据巴勒斯坦方面消息，以军战机当晚向加沙地带南部汗尤尼斯以北发射两枚导弹，造成1名巴勒斯坦人死亡、另有数人受伤</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/13/us/politics/mike-johnson-congress.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="自2023年以来一直担任众议院议长的路易斯安那州共和党人迈克·约翰逊（Mike Johnson）周日对是否将第六个任期任满一事仍未表态。" data-title="Johnson, Set to Leave Leadership, Suggests He Could Also Depart Congress" data-date="12-14 06:02" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-14 06:02</span>
          <span class="news-item-title">约翰逊即将卸任领导职务，暗示他也可能离开国会</span>
          <span class="news-item-title-en">Johnson, Set to Leave Leadership, Suggests He Could Also Depart Congress</span>
          <span class="news-value-point">💡 自2023年以来一直担任众议院议长的路易斯安那州共和党人迈克·约翰逊（Mike Johnson）周日对是否将第六个任期任满一事仍未表态</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/13/us/politics/democratic-national-convention-philadelphia.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="总统候选人提名大会将于2028年8月7日至10日在关键的摇摆州宾夕法尼亚州举行。" data-title="Philadelphia to Host 2028 Democratic National Convention" data-date="12-14 05:59" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-14 05:59</span>
          <span class="news-item-title">费城将主办2028年民主党全国代表大会</span>
          <span class="news-item-title-en">Philadelphia to Host 2028 Democratic National Convention</span>
          <span class="news-value-point">💡 总统候选人提名大会将于2028年8月7日至10日在关键的摇摆州宾夕法尼亚州举行</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/13/us/raman-mayor-los-angeles.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="Nithya Raman将于周日宣誓就任洛杉矶下一任市长，为该国第二大城市开启新一代领导层。" data-title="A New Mayor and New Promises for L.A., With the Same Thorny Challenges" data-date="12-14 05:58" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-14 05:58</span>
          <span class="news-item-title">洛杉矶迎来新市长和新承诺，棘手挑战依然存在</span>
          <span class="news-item-title-en">A New Mayor and New Promises for L.A., With the Same Thorny Challenges</span>
          <span class="news-value-point">💡 Nithya Raman将于周日宣誓就任洛杉矶下一任市长，为该国第二大城市开启新一代领导层</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-14/10748046.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月14日电 当地时间12月13日，中国国家主席习近平抵达美国迈阿密，将出席二十国集团领导人第二十一次峰会。" data-title="习近平抵达迈阿密，特朗普第一时间发文称“很荣幸有他到场”，随后更新帖文补充专机抵达画面" data-date="12-14 05:55" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-14 05:55</span>
          <span class="news-item-title">习近平抵达迈阿密，特朗普第一时间发文称“很荣幸有他到场”，随后更新帖文补充专机抵达画面</span>
          <span class="news-value-point">💡 中新网12月14日电 当地时间12月13日，中国国家主席习近平抵达美国迈阿密，将出席二十国集团领导人第二十一次峰会</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-14/10748044.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社巴黎12月13日电 (记者 李洋)法国戛纳市长戴维·利斯纳尔当地时间13日在里昂正式启动总统竞选活动，全面投入2027年总统选举。" data-title="法国戛纳市长利斯纳尔正式启动总统竞选活动" data-date="12-14 05:33" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-14 05:33</span>
          <span class="news-item-title">法国戛纳市长利斯纳尔正式启动总统竞选活动</span>
          <span class="news-value-point">💡 中新社巴黎12月13日电 (记者 李洋)法国戛纳市长戴维·利斯纳尔当地时间13日在里昂正式启动总统竞选活动，全面投入2027年总统选举</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-14/10748039.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="当地时间12月13日上午，国家主席习近平乘专机抵达迈阿密，应美国总统特朗普邀请，出席二十国集团领导人第二十一次峰会。" data-title="新华图讯｜习近平抵达迈阿密出席二十国集团领导人第二十一次峰会" data-date="12-14 03:22" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-14 03:22</span>
          <span class="news-item-title">新华图讯｜习近平抵达迈阿密出席二十国集团领导人第二十一次峰会</span>
          <span class="news-value-point">💡 当地时间12月13日上午，国家主席习近平乘专机抵达迈阿密，应美国总统特朗普邀请，出席二十国集团领导人第二十一次峰会</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-14/10748033.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社美国迈阿密12月13日电 当地时间12月13日上午，中国国家主席习近平乘专机抵达迈阿密，应美国总统特朗普邀请，出席二十国集团领导人第二十一次峰会。" data-title="习近平抵达迈阿密出席二十国集团领导人第二十一次峰会" data-date="12-14 01:41" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-14 01:41</span>
          <span class="news-item-title">习近平抵达迈阿密出席二十国集团领导人第二十一次峰会</span>
          <span class="news-value-point">💡 中新社美国迈阿密12月13日电 当地时间12月13日上午，中国国家主席习近平乘专机抵达迈阿密，应美国总统特朗普邀请，出席二十国集团领导人第二十一…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-14/10748030.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="当地时间12月13日，国家主席习近平抵达美国迈阿密，将出席二十国集团领导人第二十一次峰会。" data-title="新华图讯｜习近平抵达迈阿密" data-date="12-14 01:16" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-14 01:16</span>
          <span class="news-item-title">新华图讯｜习近平抵达迈阿密</span>
          <span class="news-value-point">💡 当地时间12月13日，国家主席习近平抵达美国迈阿密，将出席二十国集团领导人第二十一次峰会</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-14/10748029.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="新华社美国迈阿密12月13日电#8195;当地时间12月13日上午，国家主席习近平乘专机抵达迈阿密，应美国总统特朗普邀请，出席二十国集团领导人第二十一次峰会。" data-title="习近平抵达迈阿密出席二十国集团领导人第二十一次峰会" data-date="12-14 00:51" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-14 00:51</span>
          <span class="news-item-title">习近平抵达迈阿密出席二十国集团领导人第二十一次峰会</span>
          <span class="news-value-point">💡 新华社美国迈阿密12月13日电#8195;当地时间12月13日上午，国家主席习近平乘专机抵达迈阿密，应美国总统特朗普邀请，出席二十国集团领导人第…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/13/us/politics/trump-xi-china-denuclearization.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="值此特朗普总统再次与习近平会晤，以期遏制中国核武库增长之际，有新的证据表明，中国正在加速核武器的扩充。" data-title="Trump and China at Odds Over Nuclear Arms Control Ahead of G20" data-date="12-14 00:23" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-14 00:23</span>
          <span class="news-item-title">G20峰会前夕，特朗普与中国在核武器管控问题上存在分歧</span>
          <span class="news-item-title-en">Trump and China at Odds Over Nuclear Arms Control Ahead of G20</span>
          <span class="news-value-point">💡 值此特朗普总统再次与习近平会晤，以期遏制中国核武库增长之际，有新的证据表明，中国正在加速核武器的扩充</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-14/10748028.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="新华社快讯：当地时间13日，国家主席习近平抵达美国迈阿密，将出席二十国集团领导人第二十一次峰会。" data-title="习近平抵达迈阿密，将出席二十国集团领导人第二十一次峰会" data-date="12-14 00:18" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-14 00:18</span>
          <span class="news-item-title">习近平抵达迈阿密，将出席二十国集团领导人第二十一次峰会</span>
          <span class="news-value-point">💡 新华社快讯：当地时间13日，国家主席习近平抵达美国迈阿密，将出席二十国集团领导人第二十一次峰会</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-13/10748024.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网马尼拉12月13日电 菲律宾媒体13日报道，一架直升机当天在菲律宾首都地区蒙廷卢帕市起飞后不久坠毁，机上5人受伤并被送医治疗。" data-title="菲律宾马尼拉一直升机坠毁 5人受伤" data-date="12-13 22:40" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-13 22:40</span>
          <span class="news-item-title">菲律宾马尼拉一直升机坠毁 5人受伤</span>
          <span class="news-value-point">💡 中新网马尼拉12月13日电 菲律宾媒体13日报道，一架直升机当天在菲律宾首都地区蒙廷卢帕市起飞后不久坠毁，机上5人受伤并被送医治疗</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-13/10748014.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月13日电 题：第十六届中国航展参展装备透露出三重信号" data-title="第十六届中国航展参展装备透露出三重信号" data-date="12-13 21:56" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-13 21:56</span>
          <span class="news-item-title">第十六届中国航展参展装备透露出三重信号</span>
          <span class="news-value-point">💡 中新社北京12月13日电 题：第十六届中国航展参展装备透露出三重信号</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">14 条</span>
    </div>
        <a class="news-item" href="https://www.nytimes.com/2026/12/13/business/china-us-rare-earths.html" target="_blank" rel="noopener" data-cat="keji" data-summary="一些金属的价格在中国飙升至其价格的100多倍，供应中断可能会威胁到Nvidia先进芯片的生产。" data-title="Rare Earth Shortages Raise the Stakes for Trump’s Meeting With Xi" data-date="12-14 06:44" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-14 06:44</span>
          <span class="news-item-title">稀土短缺加大了特朗普与习近平会晤的赌注</span>
          <span class="news-item-title-en">Rare Earth Shortages Raise the Stakes for Trump’s Meeting With Xi</span>
          <span class="news-value-point">💡 一些金属的价格在中国飙升至其价格的100多倍，供应中断可能会威胁到Nvidia先进芯片的生产</span>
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
        <a class="news-item" href="https://www.qbitai.com/2026/12/516849.html" target="_blank" rel="noopener" data-cat="keji" data-summary="大模型竞争的主战场上，算力供给的底层逻辑正在发生偏移。" data-title="采用异构混推方案，性价比最高能达到海外主流算力方案的3倍｜商汤大装置宣善明@MEET2027" data-date="12-13 14:52" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-13 14:52</span>
          <span class="news-item-title">采用异构混推方案，性价比最高能达到海外主流算力方案的3倍｜商汤大装置宣善明@MEET2027</span>
          <span class="news-value-point">💡 大模型竞争的主战场上，算力供给的底层逻辑正在发生偏移</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/516837.html" target="_blank" rel="noopener" data-cat="keji" data-summary="人类数学史上悬置百年的“世纪之问”，刚刚被OpenAI内部模型一锤定音。" data-title="OpenAI证明π与e代数独立，只用21页" data-date="12-13 14:30" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-13 14:30</span>
          <span class="news-item-title">OpenAI证明π与e代数独立，只用21页</span>
          <span class="news-value-point">💡 人类数学史上悬置百年的“世纪之问”，刚刚被OpenAI内部模型一锤定音</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/516815.html" target="_blank" rel="noopener" data-cat="keji" data-summary="“AI时代的奈飞正在冉冉升起”" data-title="昆仑万维方汉：中国短剧正在成为全球第四大视听形态 | MEET2027" data-date="12-13 12:00" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-13 12:00</span>
          <span class="news-item-title">昆仑万维方汉：中国短剧正在成为全球第四大视听形态 | MEET2027</span>
          <span class="news-value-point">💡 “AI时代的奈飞正在冉冉升起”</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/516751.html" target="_blank" rel="noopener" data-cat="keji" data-summary="数学家已验证" data-title="仅145页论文！黎曼猜想被OpenAI用全新方法证明" data-date="12-13 11:54" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-13 11:54</span>
          <span class="news-item-title">仅145页论文！黎曼猜想被OpenAI用全新方法证明</span>
          <span class="news-value-point">💡 数学家已验证</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/516739.html" target="_blank" rel="noopener" data-cat="keji" data-summary="奥特曼：OpenAI彻底回来了" data-title="GPT-6.3 Astra发布！打通原生音视频，24小时持续思考，成本碾压Fable 5.2" data-date="12-13 11:52" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-13 11:52</span>
          <span class="news-item-title">GPT-6.3 Astra发布！打通原生音视频，24小时持续思考，成本碾压Fable 5.2</span>
          <span class="news-value-point">💡 奥特曼：OpenAI彻底回来了</span>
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
        <a class="news-item" href="https://techcrunch.com/2026/12/13/next-year-apple-could-launch-smart-glasses-and-so-many-iphones/" target="_blank" rel="noopener" data-cat="zonghe" data-summary="苹果将以一系列新产品来庆祝iPhone问世20周年。" data-title="In 2027, Apple could launch smart glasses and so many iPhones" data-date="12-14 05:51" data-source="TechCrunch">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-14 05:51</span>
          <span class="news-item-title">2027年，苹果可能会推出智能眼镜和多款iPhone</span>
          <span class="news-item-title-en">In 2027, Apple could launch smart glasses and so many iPhones</span>
          <span class="news-value-point">💡 苹果将以一系列新产品来庆祝iPhone问世20周年</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-14/10748045.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网12月14日电 据中国地震台网微博消息，中国地震台网正式测定：12月14日5时13分在甘肃白银市会宁县(北纬35.79度，东经105.38度)发生5.8级地震，震源深度10千米。" data-title="甘肃白银市会宁县发生5.8级地震 震源深度10千米" data-date="12-14 05:36" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-14 05:36</span>
          <span class="news-item-title">甘肃白银市会宁县发生5.8级地震 震源深度10千米</span>
          <span class="news-value-point">💡 中新网12月14日电 据中国地震台网微博消息，中国地震台网正式测定：12月14日5时13分在甘肃白银市会宁县(北纬35.79度，东经105.38…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/entertainment/1055558/justice-gta-vi-bbc-interview" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Justice已经拥有了传奇般的职业生涯，但现在，这对法国电子音乐二人组可以在他们的简历中加上为有史以来最成功的视频游戏作曲的经历。Xavier de Rosnay和Gaspard Augé为《侠盗猎车手6》创作了配乐，这是他们职业生涯中最大的成功。" data-title="Justice made more music for GTA VI than the rest of their albums combined" data-date="12-14 03:43" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-14 03:43</span>
          <span class="news-item-title">Justice为《GTA VI》创作的音乐比他们所有其他专辑加起来的还要多</span>
          <span class="news-item-title-en">Justice made more music for GTA VI than the rest of their albums combined</span>
          <span class="news-value-point">💡 Justice已经拥有了传奇般的职业生涯，但现在，这对法国电子音乐二人组可以在他们的简历中加上为有史以来最成功的视频游戏作曲的经历</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/f1-racing-ends-its-cpu-only-era-with-the-introduction-of-gpus-and-machine-learning-in-2028-new-125-kw-tdp-limit-for-cfd-makes-cpu-gpu-optimization-a-new-competition" target="_blank" rel="noopener" data-cat="zonghe" data-summary="2028 年，F1 车队终于可以使用 GPU 和机器学习来加速空气动力学模拟。" data-title="F1 racing ends its CPU-only era with the introduction of GPUs and machine learning in 2028" data-date="12-14 03:22" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-14 03:22</span>
          <span class="news-item-title">随着2028年引入GPU和机器学习，F1赛车将结束其仅使用CPU的时代</span>
          <span class="news-item-title-en">F1 racing ends its CPU-only era with the introduction of GPUs and machine learning in 2028</span>
          <span class="news-value-point">💡 2028 年，F1 车队终于可以使用 GPU 和机器学习来加速空气动力学模拟</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/13/nyregion/schumer-gillibrand-children-jobs-nepotism.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="民主党人查克·舒默（Chuck Schumer）和柯尔斯滕·吉利布兰德（Kirsten Gillibrand）在他们的子女进入与政府有业务往来的行业工作后，遭到了本党一些人士的批评。" data-title="Schumer and Gillibrand Face Scrutiny Over Family Ties to Tech and A.I." data-date="12-14 02:15" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-14 02:15</span>
          <span class="news-item-title">舒默和吉利布兰德因与科技和人工智能领域的家族关系而受到严密审查</span>
          <span class="news-item-title-en">Schumer and Gillibrand Face Scrutiny Over Family Ties to Tech and A.I.</span>
          <span class="news-value-point">💡 民主党人查克·舒默（Chuck Schumer）和柯尔斯滕·吉利布兰德（Kirsten Gillibrand）在他们的子女进入与政府有业务往来的…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/3d-printing/uniformation-s10-resin-3d-printer-review-less-mess-with-automated-washing-and-drying" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Uniformation的S10是一款树脂3D打印机，配备内置清洗站和加热干燥功能。但是，您仍需自行去除支撑结构并对打印件进行固化。S10还配备了加热槽、空气过滤系统和摄像头。" data-title="Uniformation S10 resin 3D printer review: Less mess with automated washing and drying" data-date="12-14 00:30" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-14 00:30</span>
          <span class="news-item-title">Uniformation S10树脂3D打印机评测：自动化清洗和干燥功能减少了繁琐工作</span>
          <span class="news-item-title-en">Uniformation S10 resin 3D printer review: Less mess with automated washing and drying</span>
          <span class="news-value-point">💡 Uniformation的S10是一款树脂3D打印机，配备内置清洗站和加热干燥功能</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/13/theres-more-to-the-ai-viking-slop-thats-circulating-the-internet/" target="_blank" rel="noopener" data-cat="zonghe" data-summary="这些视频呼应了极右翼政治运动中常见的维京主题意象。" data-title="There’s more to the AI viking slop that’s circulating the internet" data-date="12-14 00:00" data-source="TechCrunch">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-14 00:00</span>
          <span class="news-item-title">在互联网上流传的AI维京人滑雪视频还有更多内容</span>
          <span class="news-item-title-en">There’s more to the AI viking slop that’s circulating the internet</span>
          <span class="news-value-point">💡 这些视频呼应了极右翼政治运动中常见的维京主题意象</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/041/263.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 14 日消息，乐元素旗下基于虚幻引擎 5 打造的二次元大世界动作 RPG《白银之城》今日正式开启全球公测，登陆 PC、PlayStation 5、安卓和 iOS 平台。配置需求方面，iOS 版推荐使用 iPhone 15 Pro 或搭载 A17 同等级芯片及以上的 iPad，内存要求 8GB 及以上；最低要求为 iOS 16，设备为 iPhone 13 Pro 或搭载 A15 同等级芯片及以上的 iPad，内存要求 6GB 及以上。安卓方面，推荐使用 Android 15 系统，搭载骁龙 8 Gen 3、天玑 9300 同等级及以上处理器，内存 8GB 及以上；最低要求为 Android 12 系统，搭载骁龙 8 Gen 1、天玑 9000 同等级及以上处理器，内存 8G" data-title="乐元素 UE5 侦探开放世界《白银之城》今日公测，登陆 PC、PS5 与移动平台" data-date="12-14 00:00" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-14 00:00</span>
          <span class="news-item-title">乐元素 UE5 侦探开放世界《白银之城》今日公测，登陆 PC、PS5 与移动平台</span>
          <span class="news-value-point">💡 IT之家 12 月 14 日消息，乐元素旗下基于虚幻引擎 5 打造的二次元大世界动作 RPG《白银之城》今日正式开启全球公测，登陆 PC、Pla…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/041/262.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 13 日消息，彭博社记者马克 · 古尔曼今日发布新一期《Power On》，再次提到了苹果 2027 年 AI 产品阵容。他表示，今年，这场推广始于 HomeView 中枢，这是即将成为一系列 AI 设备中的第一个。明年将带来一些更具雄心的产品：苹果首款智能眼镜将与 Meta、谷歌等品牌的设备竞争。HomeView 的机器人版本，可以旋转屏幕漂浮在太空中，作为全天的家庭和工作伴侣。带摄像头传感器的 AirPods—— 就像眼镜一样，能让 Siri 对周围世界拥有双眼。一款用于与 HomeView 及全新 Apple Home Collection 紧密配合的家庭安防和传感器中继器。他认为这些是苹果近年来最令人兴奋的产品之一，也代表着其发布进度的快速加快。在一年内推出四款全" data-title="苹果 2027 年 AI 新品阵容曝光：首款智能眼镜、HomeView 机器人版本等" data-date="12-13 23:54" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-13 23:54</span>
          <span class="news-item-title">苹果 2027 年 AI 新品阵容曝光：首款智能眼镜、HomeView 机器人版本等</span>
          <span class="news-value-point">💡 IT之家 12 月 13 日消息，彭博社记者马克 · 古尔曼今日发布新一期《Power On》，再次提到了苹果 2027 年 AI 产品阵容</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/robotics/tesla-cybercab-rider-held-hostage-by-a-cat-during-usd5-per-ride-miami-launch-elon-musk-promises-improvements-are-coming-after-two-minute-standoff" target="_blank" rel="noopener" data-cat="zonghe" data-summary="一段视频片段中，一位被困在自动驾驶出租车里的乘客喊道：“天哪，我被一只猫劫持了！”这段视频戳中了埃隆·马斯克的笑点。" data-title="Tesla Cybercab rider ‘held hostage by a cat’ during $5-per-ride Miami launch" data-date="12-13 23:53" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-13 23:53</span>
          <span class="news-item-title">在迈阿密5美元一次的试乘活动中，特斯拉Cybercab乘客“被一只猫劫持”</span>
          <span class="news-item-title-en">Tesla Cybercab rider ‘held hostage by a cat’ during $5-per-ride Miami launch</span>
          <span class="news-value-point">💡 一段视频片段中，一位被困在自动驾驶出租车里的乘客喊道：“天哪，我被一只猫劫持了</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/041/261.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 13 日消息，彭博社记者马克 · 古尔曼在新一期《Power On》通讯中透露，苹果正着力改善 iPhone 的多任务处理功能。古尔曼透露，苹果正在重新构思 iOS 28 及其他系统的多任务处理机制。苹果内部针对明年新系统的研发工作正逐步升温。多任务处理和多应用切换功能，预计将成为明年 WWDC 27 的几大重头戏之一。IT之家注意到，该篇报道并未提到 iOS 28 在多任务层面的具体调整方向。古尔曼指出，iPhone Duo 和下一代 iPhone Pro 机型都将在更强大的多任务体验中受益。" data-title="古尔曼：苹果将在 iOS 28 系统重塑 iPhone 多任务体验" data-date="12-13 23:43" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-13 23:43</span>
          <span class="news-item-title">古尔曼：苹果将在 iOS 28 系统重塑 iPhone 多任务体验</span>
          <span class="news-value-point">💡 IT之家 12 月 13 日消息，彭博社记者马克 · 古尔曼在新一期《Power On》通讯中透露，苹果正着力改善 iPhone 的多任务处理功…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/041/260.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 13 日消息，彭博社记者马克 · 古尔曼今日发布新一期《Power On》，称苹果计划在 iPhone 诞生 20 周年之际掀起有史以来最大规模的产品热潮。报道首先提到，预计苹果将在明年 3 月推出以下产品，开启新年：标准版 iPhone 18。iPhone 18e。两年来的首次入门级 iPad 更新一款升级版 MacBook Neo，配备更快的芯片和全新的颜色选项。13 英寸和 15 英寸 MacBook Air 采用当前设计进行升级。明年苹果芯片的最大变化将是 M7 系列，这一代将包括基础级、Pro、Max 和 Ultra 配置。M7 系列将重点启用新的设备端 AI 功能，并提升现有功能的性能。不过，他预计 Ultra 版本要到 2028 年才会作为更新版 Mac S" data-title="史上最大规模阵容：古尔曼曝光苹果 iPhone 20 周年新品" data-date="12-13 23:41" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-13 23:41</span>
          <span class="news-item-title">史上最大规模阵容：古尔曼曝光苹果 iPhone 20 周年新品</span>
          <span class="news-value-point">💡 IT之家 12 月 13 日消息，彭博社记者马克 · 古尔曼今日发布新一期《Power On》，称苹果计划在 iPhone 诞生 20 周年之际…</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-14 06:59（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
