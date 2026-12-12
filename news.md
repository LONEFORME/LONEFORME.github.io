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
      <span>2026-12-13 07:17 抓取更新</span>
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
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×11 · Tom's Hardware×10</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.chinanews.com.cn/gj/2026/12-13/10747650.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="当地时间12月12日，美国总统特朗普签署短期拨款法案，避免联邦政府停摆，并为大部分联邦政府机构提供资金至2027年3月19日。" data-title="特朗普签署短期拨款法案 避免美国政府停摆" data-date="12-13 06:07" data-source="中国新闻网">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
        <span class="hero-featured-date">🕒 12-13 06:07</span>
      </div>
      <h2 class="hero-featured-title">特朗普签署短期拨款法案 避免美国政府停摆</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.ithome.com/1/041/063.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 13 日消息，当地时间周六，OpenAI 公布了对十多个长期悬而未决的数学问题的解决方案，进一步扩充了这家 AI 巨头宣称已攻克的重大数学谜题名单。OpenAI 表示，其模型在本次发布中解决的问题包括广义黎曼猜想（extended Riemann Hypothesis）和数论方程。尽管 Anthropic 公司的数学家莱文特 · 阿尔珀格（Levent Alpöge）曾在 11 月解决过黎曼猜想，但 OpenAI 称，他们现在用另一种方法解决了该问题。IT之家注意到，OpenAI 首席执行官萨姆 · 奥尔特曼（Sam Altman）在社交平台 X 上转发了研究负责人丹 · 罗伯茨（Dan Roberts）关于新解决方案的声明，并配文：“享受吧！”（enjoy!）OpenA" data-title="OpenAI 称用内部模型解决了多个数学难题，含广义黎曼猜想新证明" data-date="12-13 07:08" data-source="IT之家">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-cn">🇨🇳 IT之家</span>
      </div>
      <p class="hero-sub-title">OpenAI 称用内部模型解决了多个数学难题，含广义黎曼猜想新证明</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/football/news/12040/13623224/arsenal-transfer-news-real-madrid-star-vinicius-jr-off-the-table-as-club-draw-up-eight-man-january-shortlist-of-forward-targets-paper-talk" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="周日报纸上的头条新闻和转会传闻……" data-title="Papers: Arsenal put eight forwards on shortlist but Vini Jr off the table" data-date="12-13 06:10" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">媒体报道：阿森纳将八名前锋列入候选名单，但维尼修斯不在其中</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/golf/news/12040/13623053/grant-thornton-invitational-lottie-woad-and-alex-fitzpatrick-tie-foursomes-record-to-take-three-shot-lead-in-mixed-team-event" target="_blank" rel="noopener" data-cat="zonghe" data-summary="英国组合亚历克斯·菲茨帕特里克（Alex Fitzpatrick）和洛蒂·沃德（Lottie Woad）在最后七个洞打出低于标准杆七杆的成绩，以低于标准杆八杆的64杆追平四人赛纪录，并在格兰特·桑顿邀请赛（Grant Thornton Invitational）上取得三杆领先。" data-title="Woad and Fitzpatrick tie foursomes record for three-shot lead in mixed team event" data-date="12-13 07:14" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">沃德和菲茨帕特里克在混合团体赛中以三杆领先的优势平了四人组的纪录</p>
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
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-13/10747650.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="当地时间12月12日，美国总统特朗普签署短期拨款法案，避免联邦政府停摆，并为大部分联邦政府机构提供资金至2027年3月19日。" data-title="特朗普签署短期拨款法案 避免美国政府停摆" data-date="12-13 06:07" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-13 06:07</span>
          <span class="news-item-title">特朗普签署短期拨款法案 避免美国政府停摆</span>
          <span class="news-value-point">💡 当地时间12月12日，美国总统特朗普签署短期拨款法案，避免联邦政府停摆，并为大部分联邦政府机构提供资金至2027年3月19日</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-13/10747649.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="当地时间12月12日，据美国方面消息，以色列总理埃森科特当天任命现任以色列驻德国大使罗恩·普罗索尔为新任驻美国大使。以色列官员表示，这项任命由埃森科特和新任外交部长拉皮德共同决定。" data-title="以色列总理任命新任驻美大使" data-date="12-13 05:59" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-13 05:59</span>
          <span class="news-item-title">以色列总理任命新任驻美大使</span>
          <span class="news-value-point">💡 当地时间12月12日，据美国方面消息，以色列总理埃森科特当天任命现任以色列驻德国大使罗恩·普罗索尔为新任驻美国大使</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-13/10747648.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社伦敦12月12日电 (记者 欧阳开宇)世界长寿纪录研究机构朗维奎斯特12日发布消息称，此前被认定为全球有记录在世最长寿者的英国女性埃塞尔·卡特哈姆，已于当地时间10日去世，享年117岁零111天。" data-title="全球有记录在世最长寿老人卡特哈姆离世 享年117岁" data-date="12-13 05:58" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-13 05:58</span>
          <span class="news-item-title">全球有记录在世最长寿老人卡特哈姆离世 享年117岁</span>
          <span class="news-value-point">💡 中新社伦敦12月12日电 (记者 欧阳开宇)世界长寿纪录研究机构朗维奎斯特12日发布消息称，此前被认定为全球有记录在世最长寿者的英国女性埃塞尔·…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/12/us/politics/the-final-midterms-what-to-know-about-louisianas-house-runoffs-on-saturday.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="2024 年，特朗普总统在这两个选区均以超过 30 个百分点的优势获胜。如果民主党获胜，该党将在国会中赢得第 261 和 262 个席位。" data-title="The Final Midterms: What to Know About Louisiana’s House Runoffs on Saturday." data-date="12-13 05:23" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-13 05:23</span>
          <span class="news-item-title">最后的中期选举：关于周六路易斯安那州众议院决胜选举的须知事项。</span>
          <span class="news-item-title-en">The Final Midterms: What to Know About Louisiana’s House Runoffs on Saturday.</span>
          <span class="news-value-point">💡 2024 年，特朗普总统在这两个选区均以超过 30 个百分点的优势获胜</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/12/us/politics/ice-shootings-mullin.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="国土安全部部长的备忘录是在司法部和联邦调查局对如何调查移民执法人员枪击事件感到沮丧之际发布的。" data-title="ICE Claims Authority to Investigate Its Own Shootings" data-date="12-13 02:21" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-13 02:21</span>
          <span class="news-item-title">移民和海关执法局声称有权调查其自身的枪击事件</span>
          <span class="news-item-title-en">ICE Claims Authority to Investigate Its Own Shootings</span>
          <span class="news-value-point">💡 国土安全部部长的备忘录是在司法部和联邦调查局对如何调查移民执法人员枪击事件感到沮丧之际发布的</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/12/us/politics/who-will-be-next-race-for-president-is-the-most-wide-open-in-generations.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="随着两党开始为后特朗普时代重新定位，华盛顿正进入一个以不确定性和代际更替为标志的两年过渡期。" data-title="‘Who Will Be Next?’ Race for President Is the Most Wide Open in Generations" data-date="12-13 01:59" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-13 01:59</span>
          <span class="news-item-title">“谁将成为下一任总统？” 总统竞选是几代人以来最开放的一次</span>
          <span class="news-item-title-en">‘Who Will Be Next?’ Race for President Is the Most Wide Open in Generations</span>
          <span class="news-value-point">💡 随着两党开始为后特朗普时代重新定位，华盛顿正进入一个以不确定性和代际更替为标志的两年过渡期</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/12/world/europe/serbia-explosion-belgrade-cause.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="塞尔维亚官员尚未缩小这起致命爆炸的可能原因范围。国防部长表示：“必须确定每个人的责任，无一例外。”" data-title="Serbian Authorities Are Not Ruling Out Sabotage as Possible Cause of Explosion" data-date="12-12 23:32" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-12 23:32</span>
          <span class="news-item-title">塞尔维亚当局不排除爆炸可能是人为破坏所致</span>
          <span class="news-item-title-en">Serbian Authorities Are Not Ruling Out Sabotage as Possible Cause of Explosion</span>
          <span class="news-value-point">💡 塞尔维亚官员尚未缩小这起致命爆炸的可能原因范围</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-12/10747633.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社台北12月12日电 (记者 路梅)2026年“50年代白色恐怖政治受难者追思慰灵大会”(简称“秋祭”)12日在台北马场町纪念公园举行，近五百名受难人家属及各界代表共同缅怀20世纪50年代牺牲的进步人士。" data-title="台北秋祭白色恐怖受难者 冀国家统一、民族团结" data-date="12-12 23:25" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-12 23:25</span>
          <span class="news-item-title">台北秋祭白色恐怖受难者 冀国家统一、民族团结</span>
          <span class="news-value-point">💡 中新社台北12月12日电 (记者 路梅)2026年“50年代白色恐怖政治受难者追思慰灵大会”(简称“秋祭”)12日在台北马场町纪念公园举行，近五…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-12/10747629.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="军事科学院国防科技创新研究院研究员常超—— 矢志国防科研，向“无人区”挺进（最美新时代革命军人）" data-title="军事科学院国防科技创新研究院研究员常超" data-date="12-12 23:05" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-12 23:05</span>
          <span class="news-item-title">军事科学院国防科技创新研究院研究员常超</span>
          <span class="news-value-point">💡 军事科学院国防科技创新研究院研究员常超—— 矢志国防科研，向“无人区”挺进（最美新时代革命军人）</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-12/10747587.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="“习近平主席是一个坚定、冷静、务实和可靠的伙伴，只要我们达成一致意见，我们就能确保双方都遵守协议。”在普京、特朗普等外国元首的眼中，习近平主席不仅是一位大国领导人，更是一位值得信任、能够共同合作的朋友。" data-title="我眼中的习主席｜一位可靠的伙伴" data-date="12-12 21:47" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-12 21:47</span>
          <span class="news-item-title">我眼中的习主席｜一位可靠的伙伴</span>
          <span class="news-value-point">💡 “习近平主席是一个坚定、冷静、务实和可靠的伙伴，只要我们达成一致意见，我们就能确保双方都遵守协议</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-12/10747583.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="“二十国集团就宛若一座桥，让大家从四面八方走到了一起。”国家主席习近平曾在G20峰会上以桥为喻，话友谊、谈合作、谋未来。" data-title="大道行丨以桥为喻 读懂G20" data-date="12-12 21:40" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-12 21:40</span>
          <span class="news-item-title">大道行丨以桥为喻 读懂G20</span>
          <span class="news-value-point">💡 “二十国集团就宛若一座桥，让大家从四面八方走到了一起</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-12/10747597.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网拉萨12月12日电 (记者 赵朗)西藏自治区人大工作与理论研究会2026年度研讨会12日在拉萨举行。" data-title="西藏区内外专家学者聚拉萨 共话人大工作与理论研究" data-date="12-12 21:38" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-12 21:38</span>
          <span class="news-item-title">西藏区内外专家学者聚拉萨 共话人大工作与理论研究</span>
          <span class="news-value-point">💡 中新网拉萨12月12日电 (记者 赵朗)西藏自治区人大工作与理论研究会2026年度研讨会12日在拉萨举行</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-12/10747596.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京12月12日电 (记者 孙自法)史前时期，有眼骨针及其缝纫技术如何在亚欧大陆传播扩散？" data-title="有眼骨针技术如何由亚传欧？研究首次揭示或由冰期人群迁徙推动" data-date="12-12 21:36" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-12 21:36</span>
          <span class="news-item-title">有眼骨针技术如何由亚传欧？研究首次揭示或由冰期人群迁徙推动</span>
          <span class="news-value-point">💡 中新网北京12月12日电 (记者 孙自法)史前时期，有眼骨针及其缝纫技术如何在亚欧大陆传播扩散</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-12/10747568.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月12日电 据中国国防部网站消息，12月7日至12日，第17期中德高级军官安全政策研讨班在德国举行，双方就国家安全与国防政策、军队建设发展、地区形势与热点问题、双边军事关系等研讨交流，表示将持续加强军事互信，推进防务领域务实合作。(完)" data-title="第17期中德高级军官安全政策研讨班在德国举行" data-date="12-12 21:03" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-12 21:03</span>
          <span class="news-item-title">第17期中德高级军官安全政策研讨班在德国举行</span>
          <span class="news-value-point">💡 中新社北京12月12日电 据中国国防部网站消息，12月7日至12日，第17期中德高级军官安全政策研讨班在德国举行，双方就国家安全与国防政策、军队…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-12/10747567.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月12日电 据法新社报道，据最新初步统计，当地时间12日凌晨在塞尔维亚首都贝尔格莱德郊区发生的军工厂爆炸事故已造成7人死亡，另有1300人受伤。" data-title="外媒：塞尔维亚爆炸事故已致7人死亡 1300人受伤" data-date="12-12 20:44" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-12 20:44</span>
          <span class="news-item-title">外媒：塞尔维亚爆炸事故已致7人死亡 1300人受伤</span>
          <span class="news-value-point">💡 中新网12月12日电 据法新社报道，据最新初步统计，当地时间12日凌晨在塞尔维亚首都贝尔格莱德郊区发生的军工厂爆炸事故已造成7人死亡，另有130…</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">14 条</span>
    </div>
        <a class="news-item" href="https://www.ithome.com/1/041/063.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 13 日消息，当地时间周六，OpenAI 公布了对十多个长期悬而未决的数学问题的解决方案，进一步扩充了这家 AI 巨头宣称已攻克的重大数学谜题名单。OpenAI 表示，其模型在本次发布中解决的问题包括广义黎曼猜想（extended Riemann Hypothesis）和数论方程。尽管 Anthropic 公司的数学家莱文特 · 阿尔珀格（Levent Alpöge）曾在 11 月解决过黎曼猜想，但 OpenAI 称，他们现在用另一种方法解决了该问题。IT之家注意到，OpenAI 首席执行官萨姆 · 奥尔特曼（Sam Altman）在社交平台 X 上转发了研究负责人丹 · 罗伯茨（Dan Roberts）关于新解决方案的声明，并配文：“享受吧！”（enjoy!）OpenA" data-title="OpenAI 称用内部模型解决了多个数学难题，含广义黎曼猜想新证明" data-date="12-13 07:08" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-13 07:08</span>
          <span class="news-item-title">OpenAI 称用内部模型解决了多个数学难题，含广义黎曼猜想新证明</span>
          <span class="news-value-point">💡 IT之家 12 月 13 日消息，当地时间周六，OpenAI 公布了对十多个长期悬而未决的数学问题的解决方案，进一步扩充了这家 AI 巨头宣称已…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/data-centers/two-thirds-of-planned-texas-data-centers-dont-have-customers-yet-as-phantom-ai-projects-increase-power-requests-risk-driving-homeowners-utility-prices-much-higher" target="_blank" rel="noopener" data-cat="keji" data-summary="ERCOT的审计显示，在429家大负荷申请方中，只有143家有实际客户排队使用其设施。" data-title="Two-thirds of planned Texas data centers don’t have customers yet as &#39;phantom&#39; AI projects increase" data-date="12-13 04:05" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-13 04:05</span>
          <span class="news-item-title">随着“幽灵”人工智能项目的增加，三分之二的德州计划数据中心尚无客户</span>
          <span class="news-item-title-en">Two-thirds of planned Texas data centers don’t have customers yet as 'phantom' AI projects increase</span>
          <span class="news-value-point">💡 ERCOT的审计显示，在429家大负荷申请方中，只有143家有实际客户排队使用其设施</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/ai-artificial-intelligence/1055420/researchers-derailed-ai-cyberattacks-with-video-games" target="_blank" rel="noopener" data-cat="keji" data-summary="安全公司Tracebit展示了，在某些情况下，视频游戏可能会分散负责实施网络攻击的AI代理的注意力。在实验环境中，研究人员要求几个智能体对一个存在漏洞的AWS环境进行安全评估。" data-title="Researchers derailed AI cyberattacks with video games" data-date="12-13 03:13" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-13 03:13</span>
          <span class="news-item-title">研究人员通过视频游戏挫败了人工智能网络攻击</span>
          <span class="news-item-title-en">Researchers derailed AI cyberattacks with video games</span>
          <span class="news-value-point">💡 安全公司Tracebit展示了，在某些情况下，视频游戏可能会分散负责实施网络攻击的AI代理的注意力</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/12/ex-openai-and-anthropic-safety-insiders-turn-to-lawmakers-to-rein-in-former-employers/" target="_blank" rel="noopener" data-cat="keji" data-summary="OpenAI和Anthropic的前安全员工正在推动立法，以放缓尖端人工智能的发展，他们表示担心实验室内部的竞争压力会削弱确保人工智能安全的努力。" data-title="Ex-OpenAI and Anthropic safety insiders turn to lawmakers to rein in former employers" data-date="12-13 02:00" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-13 02:00</span>
          <span class="news-item-title">OpenAI和Anthropic的前安全内部人士向立法者求助，以期约束其前雇主</span>
          <span class="news-item-title-en">Ex-OpenAI and Anthropic safety insiders turn to lawmakers to rein in former employers</span>
          <span class="news-value-point">💡 OpenAI和Anthropic的前安全员工正在推动立法，以放缓尖端人工智能的发展，他们表示担心实验室内部的竞争压力会削弱确保人工智能安全的努力</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/12/openai-reportedly-sees-major-revenue-slowdown/" target="_blank" rel="noopener" data-cat="keji" data-summary="据报道，OpenAI 在 11 月未能实现大部分收入目标。" data-title="OpenAI reportedly sees major revenue slowdown" data-date="12-13 01:27" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-13 01:27</span>
          <span class="news-item-title">据报道，OpenAI的收入大幅放缓</span>
          <span class="news-item-title-en">OpenAI reportedly sees major revenue slowdown</span>
          <span class="news-value-point">💡 据报道，OpenAI 在 11 月未能实现大部分收入目标</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/report/1055225/openai-chatgpt-water-electricity-disclosures" target="_blank" rel="noopener" data-cat="keji" data-summary="OpenAI 用芝麻粒和观看电视的秒数来衡量其环境影响，而不是用数据中心对社区的实际影响来衡量。在最近一周发布的一份新技术报告和博客文章中，OpenAI透露，一次ChatGPT查询u" data-title="OpenAI’s new water and power numbers are missing the big picture" data-date="12-13 01:24" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-13 01:24</span>
          <span class="news-item-title">OpenAI 的新用水量和用电量数据没有反映出整体情况</span>
          <span class="news-item-title-en">OpenAI’s new water and power numbers are missing the big picture</span>
          <span class="news-value-point">💡 OpenAI 用芝麻粒和观看电视的秒数来衡量其环境影响，而不是用数据中心对社区的实际影响来衡量</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/cpus/intels-next-gen-core-ultra-9-4970k-bfc-cpu-breaks-cover-in-early-geekbench-results-unreleased-bllc-chip-leads-9950x3d2-in-single-threaded-perf-but-trails-in-multi-threaded-work" target="_blank" rel="noopener" data-cat="keji" data-summary="随着一款未发布的酷睿Ultra 9 4970K BFC在Geekbench公开基准测试数据库中亮相，与AMD现有的锐龙9 9950X3D2正面交锋，英特尔下一代处理器的发布显得尤为引人注目。" data-title="Intel&#39;s first gaming-optimized chip with massive L3 cache breaks cover in early Geekbench results., challenges AMD&#39;s X3D" data-date="12-12 23:40" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-12 23:40</span>
          <span class="news-item-title">英特尔首款针对游戏优化的芯片配备超大L3缓存，在Geekbench早期测试结果中亮相，向AMD的X3D发起挑战。</span>
          <span class="news-item-title-en">Intel's first gaming-optimized chip with massive L3 cache breaks cover in early Geekbench results., challenges AMD's X3D</span>
          <span class="news-value-point">💡 随着一款未发布的酷睿Ultra 9 4970K BFC在Geekbench公开基准测试数据库中亮相，与AMD现有的锐龙9 9950X3D2正面交…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/data-centers/data-centers-consume-50-percent-of-dublins-power-as-ireland-hits-europes-highest-household-electricity-rates-thousands-march-to-protest-being-held-to-ransom-as-rates-are-28-percent-higher-than-european-median-un-calls-grid-strain-a-cautionary-example" target="_blank" rel="noopener" data-cat="keji" data-summary="由于人工智能数据中心的需求不断增加，爱尔兰的家庭和住户正承受着电费上涨的冲击。一份新报告指出，都柏林一半的能源和爱尔兰23%的能源供应都用于数据中心。" data-title="Data centers consume 50% of Dublin&#39;s power as Ireland hits Europe&#39;s highest household electricity rates" data-date="12-12 22:35" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-12 22:35</span>
          <span class="news-item-title">爱尔兰的居民用电价格创欧洲最高，而数据中心消耗了都柏林50%的电力。</span>
          <span class="news-item-title-en">Data centers consume 50% of Dublin's power as Ireland hits Europe's highest household electricity rates</span>
          <span class="news-value-point">💡 由于人工智能数据中心的需求不断增加，爱尔兰的家庭和住户正承受着电费上涨的冲击</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/billionaire-ai-mogul-dario-amodei-says-he-talks-to-his-horse-when-making-big-decisions-you-can-just-ask-them-what-they-think-and-read-the-expression-on-their-face" target="_blank" rel="noopener" data-cat="keji" data-summary="亿万富翁人工智能巨头Dario Amodei非常喜欢动物，当他在意大利的度假屋时，他会向自己的马“咨询”重大决定。" data-title="Billionaire AI mogul Dario Amodei says he talks to his horse when making big decisions" data-date="12-12 22:19" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-12 22:19</span>
          <span class="news-item-title">亿万富翁人工智能巨头Dario Amodei表示，他在做出重大决定时会与他的马交谈。</span>
          <span class="news-item-title-en">Billionaire AI mogul Dario Amodei says he talks to his horse when making big decisions</span>
          <span class="news-value-point">💡 亿万富翁人工智能巨头Dario Amodei非常喜欢动物，当他在意大利的度假屋时，他会向自己的马“咨询”重大决定</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/desktops/gaming-pcs/grab-a-new-pre-built-gaming-pc-before-the-holidays-starting-from-usd1-099-save-up-to-usd1-800-on-new-rigs-with-nvidia-and-amd-gpus-while-you-can-from-rtx-5060s-to-rtx-5090s" target="_blank" rel="noopener" data-cat="keji" data-summary="以下是一些预装式游戏电脑的最佳优惠，配备当前一代的AMD和Nvidia显卡，您现在就可以在节日前购买。" data-title="Grab a new pre-built gaming PC before the holidays, starting from $1,099" data-date="12-12 21:35" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-12 21:35</span>
          <span class="news-item-title">在节日前购买一台全新的预组装游戏电脑，起售价为 1,099 美元</span>
          <span class="news-item-title-en">Grab a new pre-built gaming PC before the holidays, starting from $1,099</span>
          <span class="news-value-point">💡 以下是一些预装式游戏电脑的最佳优惠，配备当前一代的AMD和Nvidia显卡，您现在就可以在节日前购买</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/cyber-security/ai-agent-cracks-hdmi-video-encryption-with-private-keys-pulled-from-monitor-firmwares-intercepts-and-records-4k-netflix-video-keys-decrypt-hdcp-2-x-protected-hdmi-video-revoking-them-could-cut-off-owners-of-up-to-303-models" target="_blank" rel="noopener" data-cat="keji" data-summary="Xusheng Li 破解了 HDCP 2.x 拷贝保护，在 303 台显示器的公用固件中留下了 12 个私钥，其中包括三星和 LG 的显示器。" data-title="AI agent cracks HDMI video encryption with private keys pulled from monitor firmwares, intercepts and records 4K Netflix video" data-date="12-12 20:35" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-12 20:35</span>
          <span class="news-item-title">AI 代理使用从显示器固件中提取的私钥破解 HDMI 视频加密，截获并录制 4K Netflix 视频</span>
          <span class="news-item-title-en">AI agent cracks HDMI video encryption with private keys pulled from monitor firmwares, intercepts and records 4K Netflix video</span>
          <span class="news-value-point">💡 Xusheng Li 破解了 HDCP 2.x 拷贝保护，在 303 台显示器的公用固件中留下了 12 个私钥，其中包括三星和 LG 的显示器</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/516713.html" target="_blank" rel="noopener" data-cat="keji" data-summary="机器人必须及时应对变化" data-title="通用大模型之外，机器人还需“养成”物理直觉丨酷哇科技MEET2027" data-date="12-12 12:21" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-12 12:21</span>
          <span class="news-item-title">通用大模型之外，机器人还需“养成”物理直觉丨酷哇科技MEET2027</span>
          <span class="news-value-point">💡 机器人必须及时应对变化</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/516705.html" target="_blank" rel="noopener" data-cat="keji" data-summary="从Token生产到Token应用，家庭AI的价值分水岭在“最后一米”" data-title="听懂，正在成为端侧智能的“第一瓶颈”" data-date="12-12 10:52" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-12 10:52</span>
          <span class="news-item-title">听懂，正在成为端侧智能的“第一瓶颈”</span>
          <span class="news-value-point">💡 从Token生产到Token应用，家庭AI的价值分水岭在“最后一米”</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/516677.html" target="_blank" rel="noopener" data-cat="keji" data-summary="把自家生态整闭环了…" data-title="京东这个Personal Agent，已经进化到替我尽孝了" data-date="12-12 10:40" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-12 10:40</span>
          <span class="news-item-title">京东这个Personal Agent，已经进化到替我尽孝了</span>
          <span class="news-value-point">💡 把自家生态整闭环了…</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13623224/arsenal-transfer-news-real-madrid-star-vinicius-jr-off-the-table-as-club-draw-up-eight-man-january-shortlist-of-forward-targets-paper-talk" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="周日报纸上的头条新闻和转会传闻……" data-title="Papers: Arsenal put eight forwards on shortlist but Vini Jr off the table" data-date="12-13 06:10" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-13 06:10</span>
          <span class="news-item-title">媒体报道：阿森纳将八名前锋列入候选名单，但维尼修斯不在其中</span>
          <span class="news-item-title-en">Papers: Arsenal put eight forwards on shortlist but Vini Jr off the table</span>
          <span class="news-value-point">💡 周日报纸上的头条新闻和转会传闻……</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025499/man-city-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Man City latest: Things haven&#39;t gone our way, says Anderson" data-title="Man City latest: Things haven&#39;t gone our way, says Anderson" data-date="12-13 05:55" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-13 05:55</span>
          <span class="news-item-title">曼城最新消息：安德森表示，事情没有按我们的预期发展</span>
          <span class="news-item-title-en">Man City latest: Things haven't gone our way, says Anderson</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/articles/cm782gl93d3yo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼城与切尔西的比赛以戏剧性的3-3平局收场，这总结了恩佐·马雷斯卡执教的球队本赛季的混乱表现，而101分钟的比赛过程则概括了他们在场上场下都缺乏掌控力的情况。" data-title="Drama, chaos and uncertainty - a game to sum up Man City&#39;s season" data-date="12-13 05:19" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-13 05:19</span>
          <span class="news-item-title">戏剧性、混乱和不确定性——一场总结曼城本赛季的游戏</span>
          <span class="news-item-title-en">Drama, chaos and uncertainty - a game to sum up Man City's season</span>
          <span class="news-value-point">💡 曼城与切尔西的比赛以戏剧性的3-3平局收场，这总结了恩佐·马雷斯卡执教的球队本赛季的混乱表现，而101分钟的比赛过程则概括了他们在场上场下都缺乏…</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/videos/ck1ewq93n71zo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在伊蒂哈德球场一场跌宕起伏、争议不断的英超联赛中，利维·科尔威尔在比赛结束前六分钟的乌龙球帮助曼城以 3-3 战平切尔西。" data-title="Man City draw with Chelsea in six-goal thriller after late own goal" data-date="12-13 05:01" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-13 05:01</span>
          <span class="news-item-title">曼城在最后时刻的乌龙球后，与切尔西上演六球大战，最终握手言和</span>
          <span class="news-item-title-en">Man City draw with Chelsea in six-goal thriller after late own goal</span>
          <span class="news-value-point">💡 在伊蒂哈德球场一场跌宕起伏、争议不断的英超联赛中，利维·科尔威尔在比赛结束前六分钟的乌龙球帮助曼城以 3-3 战平切尔西</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025497/chelsea-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Chelsea latest: Rogers explains his and Palmer&#39;s goal celebration" data-title="Chelsea latest: Rogers explains his and Palmer&#39;s goal celebration" data-date="12-13 04:35" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-13 04:35</span>
          <span class="news-item-title">切尔西最新消息：罗杰斯解释他和帕尔默的进球庆祝动作</span>
          <span class="news-item-title-en">Chelsea latest: Rogers explains his and Palmer's goal celebration</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/watch/video/13623209/kilmarnock-3-1-dundee-scottish-premiership-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="观看基尔马诺克与邓迪之间苏格兰足球超级联赛的精彩集锦。" data-title="Kilmarnock 3" data-date="12-13 04:34" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-13 04:34</span>
          <span class="news-item-title">基尔马诺克 3</span>
          <span class="news-item-title-en">Kilmarnock 3</span>
          <span class="news-value-point">💡 观看基尔马诺克与邓迪之间苏格兰足球超级联赛的精彩集锦</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/manchester-city-vs-chelsea/report/559592" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼城与切尔西在伊蒂哈德球场以 3-3 的惊人比分握手言和，恩佐·马雷斯卡未能战胜他不到一年前离开的球队。" data-title="Man City and Chelsea share dramatic draw as VAR takes centre stage again" data-date="12-13 04:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-13 04:00</span>
          <span class="news-item-title">曼城与切尔西战成平局，VAR再次成为焦点</span>
          <span class="news-item-title-en">Man City and Chelsea share dramatic draw as VAR takes centre stage again</span>
          <span class="news-value-point">💡 曼城与切尔西在伊蒂哈德球场以 3-3 的惊人比分握手言和，恩佐·马雷斯卡未能战胜他不到一年前离开的球队</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/videos/cvx2x6drwgd4o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="马蒂亚斯·费尔南德斯-帕尔多为纽卡斯尔打入了他在英超的首粒进球，客队在波特曼路球场以 3-0 大胜伊普斯维奇镇。这场失利让伊普斯维奇跌入英超降级区。" data-title="Ipswich drop into relegation zone as Newcastle cruise to victory" data-date="12-13 03:59" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-13 03:59</span>
          <span class="news-item-title">纽卡斯尔轻松取胜，伊普斯维奇跌入降级区</span>
          <span class="news-item-title-en">Ipswich drop into relegation zone as Newcastle cruise to victory</span>
          <span class="news-value-point">💡 马蒂亚斯·费尔南德斯-帕尔多为纽卡斯尔打入了他在英超的首粒进球，客队在波特曼路球场以 3-0 大胜伊普斯维奇镇</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/videos/c3n0lwzrze90o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Jaidon Anthony和Keane Lewis-Potter早早破门，帮助布伦特福德在与同城对手富勒姆的比赛中以2-0轻松取胜。这场胜利使客队跻身英超前四。" data-title="Brentford move into top four with comfortable win at Fulham" data-date="12-13 03:59" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-13 03:59</span>
          <span class="news-item-title">布伦特福德轻松战胜富勒姆，跻身前四</span>
          <span class="news-item-title-en">Brentford move into top four with comfortable win at Fulham</span>
          <span class="news-value-point">💡 Jaidon Anthony和Keane Lewis-Potter早早破门，帮助布伦特福德在与同城对手富勒姆的比赛中以2-0轻松取胜</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/videos/c9gkl02n066zo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="利物浦的状态持续低迷，在英超联赛中，他们在安菲尔德球场与利兹联队以 0-0 战平。" data-title="Liverpool frustrated by Leeds in goalless draw at Anfield" data-date="12-13 03:59" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-13 03:59</span>
          <span class="news-item-title">利物浦在安菲尔德球场与利兹联队以 0:0 握手言和，感到沮丧</span>
          <span class="news-item-title-en">Liverpool frustrated by Leeds in goalless draw at Anfield</span>
          <span class="news-value-point">💡 利物浦的状态持续低迷，在英超联赛中，他们在安菲尔德球场与利兹联队以 0-0 战平</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c3qj5x9r1w2yo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="布伦特福德后卫基恩·刘易斯-波特在英格兰主帅托马斯·图赫尔的注视下攻入一球，在对阵富勒姆的比赛中表现抢眼。" data-title="Lewis-Potter catches the eye in front of Tuchel" data-date="12-13 03:54" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-13 03:54</span>
          <span class="news-item-title">刘易斯-波特在图赫尔面前大放异彩</span>
          <span class="news-item-title-en">Lewis-Potter catches the eye in front of Tuchel</span>
          <span class="news-value-point">💡 布伦特福德后卫基恩·刘易斯-波特在英格兰主帅托马斯·图赫尔的注视下攻入一球，在对阵富勒姆的比赛中表现抢眼</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/falkirk-vs-aberdeen/report/558437" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在与阿伯丁队以 0-0 战平后，法尔柯克队在苏格兰超级联赛中连续四场不胜。" data-title="Falkirk fail to win again in Aberdeen stalemate" data-date="12-13 03:46" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-13 03:46</span>
          <span class="news-item-title">法尔柯克在阿伯丁的僵局中再次未能取胜</span>
          <span class="news-item-title-en">Falkirk fail to win again in Aberdeen stalemate</span>
          <span class="news-value-point">💡 在与阿伯丁队以 0-0 战平后，法尔柯克队在苏格兰超级联赛中连续四场不胜</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/dundee-united-vs-st-mirren/report/558436" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="邓迪联队在主场联赛中的糟糕表现仍在持续，他们在坦纳迪斯球场以 0-2 的比分轻松不敌苦苦挣扎的圣米伦队。" data-title="Dundee United&#39;s home woes continue with defeat to St Mirren" data-date="12-13 03:43" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-13 03:43</span>
          <span class="news-item-title">邓迪联队主场苦战再败，不敌圣米伦队</span>
          <span class="news-item-title-en">Dundee United's home woes continue with defeat to St Mirren</span>
          <span class="news-value-point">💡 邓迪联队在主场联赛中的糟糕表现仍在持续，他们在坦纳迪斯球场以 0-2 的比分轻松不敌苦苦挣扎的圣米伦队</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cme394w56vr9o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼城和切尔西球员在激动人心的英超联赛3-3平局中的评分。" data-title="Rogers and Palmer shine against former club - Man City v Chelsea player ratings" data-date="12-13 03:34" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-13 03:34</span>
          <span class="news-item-title">罗杰斯和帕尔默在对阵前东家时大放异彩——曼城对阵切尔西球员评分</span>
          <span class="news-item-title-en">Rogers and Palmer shine against former club - Man City v Chelsea player ratings</span>
          <span class="news-value-point">💡 曼城和切尔西球员在激动人心的英超联赛3-3平局中的评分</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/kilmarnock-vs-dundee/report/558439" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="格雷格·基尔蒂在下半场梅开二度，为新任基尔马诺克主帅大卫·格雷带来了当之无愧的3-1胜利，这是他在橄榄球公园的首秀。" data-title="Gray victorious in first game as Killie come from behind to beat Dundee" data-date="12-13 03:28" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-13 03:28</span>
          <span class="news-item-title">格雷在第一场比赛中获胜，基尔马诺克队后来居上，击败邓迪队</span>
          <span class="news-item-title-en">Gray victorious in first game as Killie come from behind to beat Dundee</span>
          <span class="news-value-point">💡 格雷格·基尔蒂在下半场梅开二度，为新任基尔马诺克主帅大卫·格雷带来了当之无愧的3-1胜利，这是他在橄榄球公园的首秀</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.skysports.com/golf/news/12040/13623053/grant-thornton-invitational-lottie-woad-and-alex-fitzpatrick-tie-foursomes-record-to-take-three-shot-lead-in-mixed-team-event" target="_blank" rel="noopener" data-cat="zonghe" data-summary="英国组合亚历克斯·菲茨帕特里克（Alex Fitzpatrick）和洛蒂·沃德（Lottie Woad）在最后七个洞打出低于标准杆七杆的成绩，以低于标准杆八杆的64杆追平四人赛纪录，并在格兰特·桑顿邀请赛（Grant Thornton Invitational）上取得三杆领先。" data-title="Woad and Fitzpatrick tie foursomes record for three-shot lead in mixed team event" data-date="12-13 07:14" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-13 07:14</span>
          <span class="news-item-title">沃德和菲茨帕特里克在混合团体赛中以三杆领先的优势平了四人组的纪录</span>
          <span class="news-item-title-en">Woad and Fitzpatrick tie foursomes record for three-shot lead in mixed team event</span>
          <span class="news-value-point">💡 英国组合亚历克斯·菲茨帕特里克（Alex Fitzpatrick）和洛蒂·沃德（Lottie Woad）在最后七个洞打出低于标准杆七杆的成绩，以…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/041/061.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 13 日消息，亚马逊（Amazon）、Wing、Zipline 等公司在 2026 年将配送无人机业务扩展至全美各地，与此同时，美国联邦航空管理局（FAA）收到的噪音投诉量比去年增加了近 300 起。由社区主导的无人机追踪服务 DroneAware 的创始人丹尼尔 · 泰勒（Daniel Taylor）在接受 Ars Technica 采访时表示，正是配送无人机的出现，促使一些社区主动搭建接收器并将其加入 DroneAware 网络。泰勒还透露了该网络探测到的各大运营商无人机数量等内部信息。随着无人机配送业务的扩张，FAA 在 2026 年前九个月共收到 449 起无人机噪音投诉，而 2025 年全年仅为 165 起。尽管 FAA 并未区分无人机的具体类型，但从 FAA" data-title="美国配送无人机大规模扩张，居民噪音投诉量激增" data-date="12-13 07:01" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-13 07:01</span>
          <span class="news-item-title">美国配送无人机大规模扩张，居民噪音投诉量激增</span>
          <span class="news-value-point">💡 IT之家 12 月 13 日消息，亚马逊（Amazon）、Wing、Zipline 等公司在 2026 年将配送无人机业务扩展至全美各地，与此同…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/041/060.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 13 日消息，据外媒 carbuzz 报道，电动汽车制造商极星（Polestar）现已正式结束旗下首款纯电动车型极星 2 的生产，官方计划于 2027 年正式发布新一代极星 2。极星 CEO 迈克尔 · 洛舍勒表示“极星 2 一直是我们业务的基石，帮助极星成长为今天的品牌”。不过他并未透露新车的具体信息，仅确认其计划于 2027 年推出。值得注意的是，新一代极星 2 尚未正式亮相，其车型规划此前就经历过一番调整。2024 年，极星曾宣布将由极星 7 接替极星 2。与采用五门掀背车设计的极星 2 不同，极星 7 定位为传统跨界 SUV，原计划在沃尔沃位于斯洛伐克的新工厂投产。直到 2025 年底，极星才确认这款继任车型最终仍将沿用极星 2 的名称。洛舍勒没有透露新车将采用何" data-title="极星旗下首款纯电动车型 Polestar 2 停产，CEO 预热新一代车型将于 2027 年推出" data-date="12-13 07:00" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-13 07:00</span>
          <span class="news-item-title">极星旗下首款纯电动车型 Polestar 2 停产，CEO 预热新一代车型将于 2027 年推出</span>
          <span class="news-value-point">💡 IT之家 12 月 13 日消息，据外媒 carbuzz 报道，电动汽车制造商极星（Polestar）现已正式结束旗下首款纯电动车型极星 2 的…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/12/us/milwaukee-shooting-islamic-dawah-center-grief.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="周六，伊斯兰宣教中心的成员聚集在一起祈祷，穆斯林领袖呼吁采取紧急行动来应对仇视伊斯兰教的行为。" data-title="Milwaukee Muslims Mourn After Shooting at Mosque" data-date="12-13 06:59" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-13 06:59</span>
          <span class="news-item-title">密尔沃基穆斯林为清真寺枪击事件哀悼</span>
          <span class="news-item-title-en">Milwaukee Muslims Mourn After Shooting at Mosque</span>
          <span class="news-value-point">💡 周六，伊斯兰宣教中心的成员聚集在一起祈祷，穆斯林领袖呼吁采取紧急行动来应对仇视伊斯兰教的行为</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/041/059.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 13 日消息，天马微电子官方宣布，截至 2026 年 11 月底，天马天工屏的旗舰用户已突破 1500 万，OPPO、荣耀、vivo、小米等多款旗舰相继搭载。据介绍，2025 年 9 月，天马高端 OLED 技术品牌正式发布，核心落地真 1nit 极暗显示，兼顾暗光舒适与画面通透。2026 年 3 月，天工屏迭代推出 U9 Pro 护眼基材：高频 PWM 调光、千分级 Gamma 校准、AI Demura 像素补偿，优化暗光、低亮度场景的视觉舒适度。2026 年 6 月，天马联合中国标准化研究院启动《健康显示人因研究》；2026 年 8 月，天工屏 2.0 正式发布，首发 N1 原色光谱发光材料，硬件原生实现 95% BT.2020 广色域。IT之家注意到，OPPO Fi" data-title="天马天工屏用户突破 1500 万，覆盖 OPPO、荣耀、vivo、小米等旗舰机型" data-date="12-13 06:57" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-13 06:57</span>
          <span class="news-item-title">天马天工屏用户突破 1500 万，覆盖 OPPO、荣耀、vivo、小米等旗舰机型</span>
          <span class="news-value-point">💡 IT之家 12 月 13 日消息，天马微电子官方宣布，截至 2026 年 11 月底，天马天工屏的旗舰用户已突破 1500 万，OPPO、荣耀、…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/041/058.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 13 日消息，Rockstar 可能要到 2027 年夏季甚至更晚才会推出新一代《GTA Online》。这一消息令部分玩家感到失望，但也有不少玩家更希望 Rockstar 为《GTA 6》推出单人剧情 DLC。对此，在《GTA 6》中饰演毒品交易角色 Raymond 的 Jaime Lincoln Smith 在接受内容创作者 andersonburak 采访时，对此进行了讨论。Smith 透露，自己在大约 3 年时间里参与了 7 次配音录制。相比之下，饰演主角 Jason 和 Lucia 的演员在游戏正式推出前，参与项目的时间长达约 7 年。考虑到 Raymond 在游戏主线剧情中的戏份相对有限，这样的录制工作量仍有些出人意料。采访中，Smith 还被问及 San4S" data-title="《GTA6》演员：如果 Rockstar 延后新版《GTAOL》上线时间，开发团队有望获得更多精力投入单人 DLC" data-date="12-13 06:53" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-13 06:53</span>
          <span class="news-item-title">《GTA6》演员：如果 Rockstar 延后新版《GTAOL》上线时间，开发团队有望获得更多精力投入单人 DLC</span>
          <span class="news-value-point">💡 IT之家 12 月 13 日消息，Rockstar 可能要到 2027 年夏季甚至更晚才会推出新一代《GTA Online》</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/041/056.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 13 日消息，尽管微软 XBOX 近年来经历了多轮裁员和管理层调整，但直到今年 2 月，Asha Sharma 才正式接任 XBOX CEO，Matt Booty 则出任首席内容官（CCO）。上任后，两人迅速推出一系列重大举措，试图扭转 XBOX 主机业务及旗下庞大游戏工作室体系面临的困境。不过，根据外媒 Vertical Slice 透露，近期一份泄露的内部调查结果显示，XBOX 员工对品牌未来仍保持一定信心，但对管理层的信任度似乎正在持续下降。据报道，相应内部调查问卷提供了一系列问题，员工需要按照从“非常不同意”到“非常同意”的等级进行回答。微软会对这些回答进行量化处理，将最负面的评价设为 0 分，最积极的评价设为 100 分，以此衡量员工对公司的整体看法。从此次泄露" data-title="微软 XBOX 部门内部调查问卷泄露：员工对管理层信任度持续下降" data-date="12-13 06:45" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-13 06:45</span>
          <span class="news-item-title">微软 XBOX 部门内部调查问卷泄露：员工对管理层信任度持续下降</span>
          <span class="news-value-point">💡 IT之家 12 月 13 日消息，尽管微软 XBOX 近年来经历了多轮裁员和管理层调整，但直到今年 2 月，Asha Sharma 才正式接任 …</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/drones/faa-drone-noise-complaints-triple-as-residents-build-devices-to-track-obnoxious-flying-leaf-blower-delivery-drones-347-droneaware-nodes-log-63-000-detections-posted-to-publicly-available-live-maps" target="_blank" rel="noopener" data-cat="zonghe" data-summary="随着越来越多的派送无人机投入使用，噪音投诉也越来越多，人们正在制作自己的无人机追踪器，以显示无人机飞过他们家上空的频率。" data-title="FAA drone noise complaints triple as residents build devices to track obnoxious &#39;flying leaf blower&#39; delivery drones" data-date="12-13 05:05" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-13 05:05</span>
          <span class="news-item-title">随着居民制造设备来追踪令人厌恶的“飞行吹叶机”派送无人机，美国联邦航空管理局（FAA）收到的无人机噪音投诉增加了两倍。</span>
          <span class="news-item-title-en">FAA drone noise complaints triple as residents build devices to track obnoxious 'flying leaf blower' delivery drones</span>
          <span class="news-value-point">💡 随着越来越多的派送无人机投入使用，噪音投诉也越来越多，人们正在制作自己的无人机追踪器，以显示无人机飞过他们家上空的频率</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/12/google-may-have-paused-its-work-with-data-labeling-startup-mercor/" target="_blank" rel="noopener" data-cat="zonghe" data-summary="该新闻表面上与对Mercor在中国业务的指控无关。" data-title="Google may have paused its work with data labeling startup Mercor" data-date="12-13 04:50" data-source="TechCrunch">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-13 04:50</span>
          <span class="news-item-title">谷歌可能已暂停与数据标注初创公司Mercor的合作</span>
          <span class="news-item-title-en">Google may have paused its work with data labeling startup Mercor</span>
          <span class="news-value-point">💡 该新闻表面上与对Mercor在中国业务的指控无关</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/12/us/muslims-reaction-violence-milwaukee-shooting.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="恐吓和袭击的鼓点与美国穆斯林生活的新时代不谋而合。" data-title="Fears Loom Among American Muslims After Mosque Shooting in Milwaukee" data-date="12-13 04:33" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-13 04:33</span>
          <span class="news-item-title">密尔沃基清真寺枪击案后，美国穆斯林人心惶惶</span>
          <span class="news-item-title-en">Fears Loom Among American Muslims After Mosque Shooting in Milwaukee</span>
          <span class="news-value-point">💡 恐吓和袭击的鼓点与美国穆斯林生活的新时代不谋而合</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/monitors/gaming-monitors/grab-a-27-inch-280-hz-tandem-oled-gaming-monitor-for-usd250-off-asus-rog-strix-xg27aqwmg-gets-a-huge-discount" target="_blank" rel="noopener" data-cat="zonghe" data-summary="这款适用于华硕的 27 英寸 QHD OLED 显示器具有 280Hz 的刷新率、0.03 毫秒的响应时间和令人印象深刻的 HDR 性能。" data-title="Grab a 27-inch 280 Hz Tandem OLED gaming monitor for $250 off" data-date="12-13 03:40" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-13 03:40</span>
          <span class="news-item-title">27英寸280Hz双OLED电竞显示器立减250美元</span>
          <span class="news-item-title-en">Grab a 27-inch 280 Hz Tandem OLED gaming monitor for $250 off</span>
          <span class="news-value-point">💡 这款适用于华硕的 27 英寸 QHD OLED 显示器具有 280Hz 的刷新率、0.03 毫秒的响应时间和令人印象深刻的 HDR 性能</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/hdds/seagate-has-sold-out-all-of-next-years-hdd-supply-keeps-raising-prices-to-test-demand-and-still-hasnt-hit-a-price-ceiling-margins-surge-from-20-percent-to-60-percent-amid-14-quarter-shortage" target="_blank" rel="noopener" data-cat="zonghe" data-summary="希捷已经承诺了其预计在未来四个季度将生产的硬盘容量，但它仍将以更高的价格提供额外的产量，以衡量客户需求。" data-title="Seagate has sold out all of next year&#39;s HDD supply, keeps raising prices to test demand and still hasn&#39;t hit a price ceiling" data-date="12-13 03:05" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-13 03:05</span>
          <span class="news-item-title">希捷已售罄明年的所有硬盘供应，不断提价以测试需求，且仍未达到价格上限</span>
          <span class="news-item-title-en">Seagate has sold out all of next year's HDD supply, keeps raising prices to test demand and still hasn't hit a price ceiling</span>
          <span class="news-value-point">💡 希捷已经承诺了其预计在未来四个季度将生产的硬盘容量，但它仍将以更高的价格提供额外的产量，以衡量客户需求</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/reviews/694948/best-switch-2-glass-screen-protector-glossy-matte" target="_blank" rel="noopener" data-cat="zonghe" data-summary="钢化玻璃屏幕保护膜是我强烈推荐给每位任天堂Switch 2机主为数不多的必备品之一。事实上，应优先考虑尽快在游戏机的屏幕上贴上一块，以避免意外划伤。为了测试……" data-title="I tested a bunch of Switch 2 screen protectors, and these are the best" data-date="12-13 02:00" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-13 02:00</span>
          <span class="news-item-title">我测试了一大堆 Switch 2 屏幕保护膜，这些是最好的</span>
          <span class="news-item-title-en">I tested a bunch of Switch 2 screen protectors, and these are the best</span>
          <span class="news-value-point">💡 钢化玻璃屏幕保护膜是我强烈推荐给每位任天堂Switch 2机主为数不多的必备品之一</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/tech/1055404/ledger-tells-taproot-users-to-move-funds" target="_blank" rel="noopener" data-cat="zonghe" data-summary="加密钱包制造商Ledger已确认，其比特币应用旧版本存在一个漏洞，导致使用Taproot地址的用户面临安全风险。该公司在X上发帖称：如果您使用比特币Taproot（bc1p），并且曾使用" data-title="Ledger tells Taproot users to move funds" data-date="12-13 01:20" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-13 01:20</span>
          <span class="news-item-title">Ledger建议Taproot用户转移资金</span>
          <span class="news-item-title-en">Ledger tells Taproot users to move funds</span>
          <span class="news-value-point">💡 加密钱包制造商Ledger已确认，其比特币应用旧版本存在一个漏洞，导致使用Taproot地址的用户面临安全风险</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/video-games/pc-gaming/free-game-claimer-browser-extension-claims-free-games-automatically-on-steam-epic-gog-and-more-runs-in-chrome-and-firefox-without-asking-for-credentials" target="_blank" rel="noopener" data-cat="zonghe" data-summary="GitHub用户spin311开发了这款工具，用于自动领取免费的Epic Games游戏，并决定与全世界分享。" data-title="Free Game Claimer browser extension claims free games automatically on Steam, Epic, GOG, and more" data-date="12-13 00:40" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-13 00:40</span>
          <span class="news-item-title">Free Game Claimer 浏览器扩展程序可自动在 Steam、Epic、GOG 等平台上领取免费游戏</span>
          <span class="news-item-title-en">Free Game Claimer browser extension claims free games automatically on Steam, Epic, GOG, and more</span>
          <span class="news-value-point">💡 GitHub用户spin311开发了这款工具，用于自动领取免费的Epic Games游戏，并决定与全世界分享</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-13 07:17（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
