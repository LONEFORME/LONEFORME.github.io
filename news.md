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
      <span>2026-12-13 00:10 抓取更新</span>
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
        <span class="channel-count">44</span>
      </button>
      <button class="channel-btn" onclick="filterNewsChannel('shizheng', this)">
        <span>🏛️ 时政与国际</span>
        <span class="channel-count">15</span>
      </button>
      <button class="channel-btn" onclick="filterNewsChannel('keji', this)">
        <span>🤖 AI模型 & 芯片算力</span>
        <span class="channel-count">6</span>
      </button>
      <button class="channel-btn" onclick="filterNewsChannel('zuqiu', this)">
        <span>⚽ 英超与足球风云</span>
        <span class="channel-count">8</span>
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
  <div class="ov-item"><span class="ov-num">44</span><span class="ov-label">今日动态</span></div>
  <div class="ov-item"><span class="ov-num">7</span><span class="ov-label">独立信源</span></div>
  <div class="ov-item"><span class="ov-num">4</span><span class="ov-label">覆盖频道</span></div>
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×14 · 天空体育×9</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.nytimes.com/2026/12/12/us/politics/ice-shootings-mullin.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="国土安全部部长的备忘录是在司法部和联邦调查局对如何调查移民执法人员枪击事件感到沮丧之际发布的。" data-title="ICE Claims Authority to Investigate Its Own Shootings" data-date="12-12 23:35" data-source="纽约时报">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
        <span class="hero-featured-date">🕒 12-12 23:35</span>
      </div>
      <h2 class="hero-featured-title">移民和海关执法局声称有权调查其自身的枪击事件</h2>
      <div class="hero-featured-title-en">ICE Claims Authority to Investigate Its Own Shootings</div>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.tomshardware.com/pc-components/cpus/intels-next-gen-core-ultra-9-4970k-bfc-cpu-breaks-cover-in-early-geekbench-results-unreleased-bllc-chip-leads-9950x3d2-in-single-threaded-perf-but-trails-in-multi-threaded-work" target="_blank" rel="noopener" data-cat="keji" data-summary="随着一款未发布的酷睿Ultra 9 4970K BFC在Geekbench公开基准测试数据库中亮相，与AMD现有的锐龙9 9950X3D2正面交锋，英特尔下一代处理器的发布显得尤为引人注目。" data-title="Intel&#39;s first gaming-optimized chip with massive L3 cache breaks cover in early Geekbench results., challenges AMD&#39;s X3D" data-date="12-12 23:40" data-source="Tom's Hardware">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
      </div>
      <p class="hero-sub-title">英特尔首款针对游戏优化的芯片配备超大L3缓存，在Geekbench早期测试结果中亮相，向AMD的X3D发起挑战。</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/football/manchester-city-vs-chelsea/live/559592" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Man City vs Chelsea build" data-title="Man City vs Chelsea build" data-date="12-12 23:30" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">曼城对阵切尔西阵容</p>
    </a>
    <a class="hero-sub-card" href="https://www.tomshardware.com/pc-components/ram/read-toms-hardware-ad-free-and-dive-into-this-weeks-premium-exclusives-flash-prices-drop-testing-memory-speeds-on-zen-5-ai-memory-offloading-and-qwen4-goes-local" target="_blank" rel="noopener" data-cat="zonghe" data-summary="我们将回顾您可能错过的所有有关我们高级订阅服务的内容，包括围绕AM5 CPU最佳内存速度的大量测试、对闪存价格是否会下降的探讨，以及更多内容。" data-title="Read Tom&#39;s Hardware ad-free and dive into this week&#39;s Premium exclusives" data-date="12-13 00:05" data-source="Tom's Hardware">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
      </div>
      <p class="hero-sub-title">阅读无广告的 Tom's Hardware，深入了解本周的尊享独家内容</p>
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
        <a class="news-item" href="https://www.nytimes.com/2026/12/12/us/politics/ice-shootings-mullin.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="国土安全部部长的备忘录是在司法部和联邦调查局对如何调查移民执法人员枪击事件感到沮丧之际发布的。" data-title="ICE Claims Authority to Investigate Its Own Shootings" data-date="12-12 23:35" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-12 23:35</span>
          <span class="news-item-title">移民和海关执法局声称有权调查其自身的枪击事件</span>
          <span class="news-item-title-en">ICE Claims Authority to Investigate Its Own Shootings</span>
          <span class="news-value-point">💡 国土安全部部长的备忘录是在司法部和联邦调查局对如何调查移民执法人员枪击事件感到沮丧之际发布的</span>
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
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-12/10747526.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月12日电 据英国广播公司(BBC)报道，当地时间12月12日，塞尔维亚卫生部最新通报称，贝尔格莱德各医疗机构已接诊巴里奇军工厂爆炸事故伤者超过1000人，其中122人留院接受“治疗和观察”。" data-title="外媒：塞尔维亚爆炸事故已致超1000人受伤" data-date="12-12 19:18" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-12 19:18</span>
          <span class="news-item-title">外媒：塞尔维亚爆炸事故已致超1000人受伤</span>
          <span class="news-value-point">💡 中新网12月12日电 据英国广播公司(BBC)报道，当地时间12月12日，塞尔维亚卫生部最新通报称，贝尔格莱德各医疗机构已接诊巴里奇军工厂爆炸事…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-12/10747501.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中国新闻周刊作者：李知默" data-title="“回到废墟上的家”" data-date="12-12 18:25" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-12 18:25</span>
          <span class="news-item-title">“回到废墟上的家”</span>
          <span class="news-value-point">💡 中国新闻周刊作者：李知默</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/12/us/politics/trump-political-appointees-federal-government.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="在第二个任期内，特朗普总统在关键机构中安插了更多不需要参议院批准的盟友，随着文职队伍的缩减，这有助于推动他的议程。" data-title="Trump Expands Use of Political Appointees Across Federal Government" data-date="12-12 18:00" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-12 18:00</span>
          <span class="news-item-title">特朗普扩大在联邦政府各部门使用政治任命人员的范围</span>
          <span class="news-item-title-en">Trump Expands Use of Political Appointees Across Federal Government</span>
          <span class="news-value-point">💡 在第二个任期内，特朗普总统在关键机构中安插了更多不需要参议院批准的盟友，随着文职队伍的缩减，这有助于推动他的议程</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-12/10747479.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京12月12日电 据塞尔维亚广播电视台报道，12月12日凌晨，塞尔维亚首都贝尔格莱德西南约20公里处的巴里奇地区一家军工厂发生剧烈爆炸，已造成700多人受伤，当地居民已被疏散。" data-title="塞尔维亚一军工厂爆炸“几乎被夷为平地” 已确认一名消防员殉职、700余人受伤" data-date="12-12 17:54" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-12 17:54</span>
          <span class="news-item-title">塞尔维亚一军工厂爆炸“几乎被夷为平地” 已确认一名消防员殉职、700余人受伤</span>
          <span class="news-value-point">💡 中新网北京12月12日电 据塞尔维亚广播电视台报道，12月12日凌晨，塞尔维亚首都贝尔格莱德西南约20公里处的巴里奇地区一家军工厂发生剧烈爆炸，…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-12/10747476.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网金边12月12日电 (张堰林 杨强)柬埔寨商业博彩管理委员会秘书处当地时间11日发布公告称，截至今年11月30日，该委员会决定吊销全国22家赌场的营业执照，并暂停27家赌场的营业执照。" data-title="柬埔寨吊销或暂停全国49家赌场营业执照" data-date="12-12 17:39" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-12 17:39</span>
          <span class="news-item-title">柬埔寨吊销或暂停全国49家赌场营业执照</span>
          <span class="news-value-point">💡 中新网金边12月12日电 (张堰林 杨强)柬埔寨商业博彩管理委员会秘书处当地时间11日发布公告称，截至今年11月30日，该委员会决定吊销全国22…</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">6 条</span>
    </div>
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
        <a class="news-item" href="https://www.theverge.com/ai-artificial-intelligence/1055315/google-synthid-c2pa-ai-images-video" target="_blank" rel="noopener" data-cat="keji" data-summary="现在，Google 的 SynthID 检测器还可以识别 C2PA 内容凭证，从而标记更多由 AI 生成或 AI 编辑的媒体内容，并提供有关其制作方式的背景信息。SynthID 是 Google 开发的一种水印方法，可以指示上传内容是否……" data-title="Google’s SynthID Detector is checking for C2PA metadata now" data-date="12-12 07:13" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-12 07:13</span>
          <span class="news-item-title">Google 的 SynthID 检测器正在检查 C2PA 元数据</span>
          <span class="news-item-title-en">Google’s SynthID Detector is checking for C2PA metadata now</span>
          <span class="news-value-point">💡 现在，Google 的 SynthID 检测器还可以识别 C2PA 内容凭证，从而标记更多由 AI 生成或 AI 编辑的媒体内容，并提供有关其制…</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">8 条</span>
    </div>
        <a class="news-item" href="https://www.skysports.com/football/manchester-city-vs-chelsea/live/559592" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Man City vs Chelsea build" data-title="Man City vs Chelsea build" data-date="12-12 23:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-12 23:30</span>
          <span class="news-item-title">曼城对阵切尔西阵容</span>
          <span class="news-item-title-en">Man City vs Chelsea build</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/chelsea-women-vs-london-city-lionesses/report/575834" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在斯坦福桥球场，不败的切尔西队以 5-1 大胜伦敦城狮鹫队，展现出统治力，在英超女足联赛积分榜上领先五分。" data-title="Chelsea thrash London City to go five points clear at top of WSL" data-date="12-12 23:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-12 23:00</span>
          <span class="news-item-title">切尔西大胜伦敦城，在英超女足联赛中领先五分</span>
          <span class="news-item-title-en">Chelsea thrash London City to go five points clear at top of WSL</span>
          <span class="news-value-point">💡 在斯坦福桥球场，不败的切尔西队以 5-1 大胜伦敦城狮鹫队，展现出统治力，在英超女足联赛积分榜上领先五分</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/liverpool-vs-leeds-united/live/559591" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Isak fires over with Liverpool vs Leeds goalless LIVE!" data-title="Isak fires over with Liverpool vs Leeds goalless LIVE!" data-date="12-12 21:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-12 21:30</span>
          <span class="news-item-title">利物浦对阵利兹联的比赛中，伊萨克射门高出，目前双方仍未破门，正在直播中！</span>
          <span class="news-item-title-en">Isak fires over with Liverpool vs Leeds goalless LIVE!</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/ipswich-town-vs-newcastle-united/live/559590" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Ipswich booed off at HT with Newcastle cruising LIVE!" data-title="Ipswich booed off at HT with Newcastle cruising LIVE!" data-date="12-12 21:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-12 21:30</span>
          <span class="news-item-title">伊普斯维奇在中场休息时被嘘下场，纽卡斯尔轻松获胜，正在直播！</span>
          <span class="news-item-title-en">Ipswich booed off at HT with Newcastle cruising LIVE!</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c52e8y0gvp1ro?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼城主教练恩佐·马雷斯卡（Enzo Maresca）表示，他对在切尔西的经历“非常满意”，但如果周六他战胜了前东家，他也会庆祝。" data-title="Maresca faces Chelsea reunion after bitter separation" data-date="12-12 15:54" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-12 15:54</span>
          <span class="news-item-title">马雷斯卡在经历痛苦的分离后将与切尔西重聚</span>
          <span class="news-item-title-en">Maresca faces Chelsea reunion after bitter separation</span>
          <span class="news-value-point">💡 曼城主教练恩佐·马雷斯卡（Enzo Maresca）表示，他对在切尔西的经历“非常满意”，但如果周六他战胜了前东家，他也会庆祝</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c3ewvqjdznvyo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="过去两周凸显了利物浦阵容的薄弱之处，以及必须解决的弱点。" data-title="Busy schedule exposes Liverpool squad - will they act in January?" data-date="12-12 15:33" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-12 15:33</span>
          <span class="news-item-title">繁忙的赛程让利物浦阵容捉襟见肘——他们会在1月份采取行动吗？</span>
          <span class="news-item-title-en">Busy schedule exposes Liverpool squad - will they act in January?</span>
          <span class="news-value-point">💡 过去两周凸显了利物浦阵容的薄弱之处，以及必须解决的弱点</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c6074y703ld1o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="英超联赛提醒各俱乐部，如果球员踢倒标志筒，仍将被出示黄牌。" data-title="Clubs reminded kicking spare balls will be punished" data-date="12-12 01:42" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-12 01:42</span>
          <span class="news-item-title">俱乐部提醒称，踢备用球将被处罚</span>
          <span class="news-item-title-en">Clubs reminded kicking spare balls will be punished</span>
          <span class="news-value-point">💡 英超联赛提醒各俱乐部，如果球员踢倒标志筒，仍将被出示黄牌</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13622733/enzo-fernandez-praises-man-city-boss-enzo-maresca-ahead-of-their-reunion-with-former-club-chelsea" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="恩佐·费尔南德斯向恩佐·马雷斯卡致敬，这对曼城组合将于周六迎战他们的前俱乐部切尔西。" data-title="Fernandez pays tribute to Maresca ahead of Chelsea reunion" data-date="12-12 01:10" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-12 01:10</span>
          <span class="news-item-title">费尔南德斯在与切尔西重逢前向马雷斯卡致敬</span>
          <span class="news-item-title-en">Fernandez pays tribute to Maresca ahead of Chelsea reunion</span>
          <span class="news-value-point">💡 恩佐·费尔南德斯向恩佐·马雷斯卡致敬，这对曼城组合将于周六迎战他们的前俱乐部切尔西</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/ram/read-toms-hardware-ad-free-and-dive-into-this-weeks-premium-exclusives-flash-prices-drop-testing-memory-speeds-on-zen-5-ai-memory-offloading-and-qwen4-goes-local" target="_blank" rel="noopener" data-cat="zonghe" data-summary="我们将回顾您可能错过的所有有关我们高级订阅服务的内容，包括围绕AM5 CPU最佳内存速度的大量测试、对闪存价格是否会下降的探讨，以及更多内容。" data-title="Read Tom&#39;s Hardware ad-free and dive into this week&#39;s Premium exclusives" data-date="12-13 00:05" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-13 00:05</span>
          <span class="news-item-title">阅读无广告的 Tom's Hardware，深入了解本周的尊享独家内容</span>
          <span class="news-item-title-en">Read Tom's Hardware ad-free and dive into this week's Premium exclusives</span>
          <span class="news-value-point">💡 我们将回顾您可能错过的所有有关我们高级订阅服务的内容，包括围绕AM5 CPU最佳内存速度的大量测试、对闪存价格是否会下降的探讨，以及更多内容</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/watch/video/13623021/kimi-antonelli-lifts-2026-f1-drivers-championship-trophy-at-fia-awards" target="_blank" rel="noopener" data-cat="zonghe" data-summary="基米·安东内利在国际汽联颁奖典礼上领取了他的2026年F1车手总冠军奖杯，在向梅赛德斯车队致敬时表示“这仅仅是个开始”。" data-title="&#39;This is just the beginning&#39; - Antonelli receives his Drivers&#39; Championship trophy" data-date="12-12 23:36" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-12 23:36</span>
          <span class="news-item-title">“这仅仅是个开始”——安东内利接过车手冠军奖杯</span>
          <span class="news-item-title-en">'This is just the beginning' - Antonelli receives his Drivers' Championship trophy</span>
          <span class="news-value-point">💡 基米·安东内利在国际汽联颁奖典礼上领取了他的2026年F1车手总冠军奖杯，在向梅赛德斯车队致敬时表示“这仅仅是个开始”</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/041/054.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 12 日消息，领克 900L 旗舰大七座 SUV 今晚发布，本次发布会还预告了一款新车 —— 首款量产性能 SUV。预告视频显示了车身侧面设计，可以看到新车采用较为低趴的造型设计，车顶搭载激光雷达，预计支持高阶辅助驾驶功能。此外，该车前脸预计采用家族式设计语言。目前，官方暂未公布新车的命名以及上市时间，IT之家也会持续关注并带来跟进报道。" data-title="领克预告首款量产性能 SUV，配车顶激光雷达" data-date="12-12 23:23" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-12 23:23</span>
          <span class="news-item-title">领克预告首款量产性能 SUV，配车顶激光雷达</span>
          <span class="news-value-point">💡 IT之家 12 月 12 日消息，领克 900L 旗舰大七座 SUV 今晚发布，本次发布会还预告了一款新车 —— 首款量产性能 SUV</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/041/052.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 12 日消息，德国马克斯 · 普朗克多学科科学研究所与哥廷根大学的研究人员近日实现了一项量子物理领域的新突破：首次在实验中实现自由电子与光子之间的量子纠缠，并利用电子显微镜对这一纠缠态进行了制备和测量。相关成果已于当地时间 12 月 9 日发表于《自然 · 物理学》。▲ 一个自由电子（绿色）在量子力学叠加态下沿纳米棱镜的两条路径运动。在通过过程中，它会产生一个光子（红色），其偏振取决于电子的运动路径。曲线（从红色到绿色）表示电子与光子之间的纠缠。量子纠缠是指两个或多个粒子形成一种特殊的量子关联，使其中一个粒子的状态无法脱离其他粒子的状态单独描述。即使粒子之间相隔较远，这种关联仍然存在。量子纠缠也是量子通信、量子传感和量子信息处理等技术的重要基础。光子是光的基本粒子，电子则" data-title="科学家首次实现自由电子与光子之间的量子纠缠" data-date="12-12 23:05" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-12 23:05</span>
          <span class="news-item-title">科学家首次实现自由电子与光子之间的量子纠缠</span>
          <span class="news-value-point">💡 IT之家 12 月 12 日消息，德国马克斯 · 普朗克多学科科学研究所与哥廷根大学的研究人员近日实现了一项量子物理领域的新突破：首次在实验中实…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/041/051.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 12 日消息，AYANEO Controller FLEX 拉伸手柄今晚正式发布，提供曜石黑、冰魄白两种配色，定价 599 元，首发价 399 元。据介绍，作为 AYANEO 首款专业级拉伸手柄，Controller FLEX 采用 140mm-220mm 超大伸缩空间设计，支持约 20mm 厚度设备安装，兼容主流 6 英寸至 9 英寸手机与小平板设备。Controller FLEX 搭载双 TMR 摇杆，支持 1000Hz 回报率，摇杆外圈配备 RGB 氛围灯可自由调节；同时配备双霍尔线性扳机，支持双切扳机锁，可在微动与线性模式间自由切换；手柄内置双磁悬浮马达。Controller FLEX 配备双背键 + 双肩键，支持自由设置快捷功能、组合键以及宏操作，同时集成导航键" data-title="AYANEO Controller FLEX 拉伸手柄发布：TMR 摇杆 + 霍尔扳机、双磁悬浮马达，首发 399 元" data-date="12-12 23:02" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-12 23:02</span>
          <span class="news-item-title">AYANEO Controller FLEX 拉伸手柄发布：TMR 摇杆 + 霍尔扳机、双磁悬浮马达，首发 399 元</span>
          <span class="news-value-point">💡 IT之家 12 月 12 日消息，AYANEO Controller FLEX 拉伸手柄今晚正式发布，提供曜石黑、冰魄白两种配色，定价 599 …</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/podcast/1049445/why-the-spacex-tesla-merger-fell-apart" target="_blank" rel="noopener" data-cat="zonghe" data-summary="今天，我将与前Verge明星记者Sean O’Kane进行对话，他刚刚加入《华尔街日报》，负责特斯拉的报道。他今天来这里是想谈谈埃隆·马斯克世界中近期最大的惊喜之一：SpaceX与……拟议的合并。" data-title="Why the SpaceX-Tesla merger fell apart" data-date="12-12 23:00" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-12 23:00</span>
          <span class="news-item-title">SpaceX与特斯拉合并为何告吹？</span>
          <span class="news-item-title-en">Why the SpaceX-Tesla merger fell apart</span>
          <span class="news-value-point">💡 今天，我将与前Verge明星记者Sean O’Kane进行对话，他刚刚加入《华尔街日报》，负责特斯拉的报道</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/f1/news/12040/13622686/kimi-antonelli-collects-drivers-championship-trophy-for-2026-f1-title-win-at-fia-awards-with-mercedes-also-crowned" target="_blank" rel="noopener" data-cat="zonghe" data-summary="基米·安东内利正式加冕为2026年世界冠军，并在上海举行的年度FIA颁奖典礼上捧得了车手冠军奖杯。" data-title="Antonelli collects F1 championship trophy" data-date="12-12 23:00" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-12 23:00</span>
          <span class="news-item-title">安东内利捧得 F1 冠军奖杯</span>
          <span class="news-item-title-en">Antonelli collects F1 championship trophy</span>
          <span class="news-value-point">💡 基米·安东内利正式加冕为2026年世界冠军，并在上海举行的年度FIA颁奖典礼上捧得了车手冠军奖杯</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/athletics/news/12040/13622952/josh-kerr-dubs-fierce-rivalry-with-jakob-ingebrigtsen-a-deep-rooted-annoyance-but-wants-to-race-more-vs-norwegian" target="_blank" rel="noopener" data-cat="zonghe" data-summary="英国奥运会选手乔希·克尔（Josh Kerr）在谈到与雅各布·英格布里格森（Jakob Ingebrigtsen）的口水战时，将他们之间“激烈的”竞争称为“根深蒂固的烦恼”。" data-title="Kerr: Rivalry with Ingebrigtsen a deep" data-date="12-12 23:00" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-12 23:00</span>
          <span class="news-item-title">克尔：与英格布里格森的竞争由来已久</span>
          <span class="news-item-title-en">Kerr: Rivalry with Ingebrigtsen a deep</span>
          <span class="news-value-point">💡 英国奥运会选手乔希·克尔（Josh Kerr）在谈到与雅各布·英格布里格森（Jakob Ingebrigtsen）的口水战时，将他们之间“激烈的…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/041/049.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 12 日消息，GitHub 首席信息安全官（CISO）亚历克西斯 · 威尔士（Alexis Wales）于当地时间 12 月 10 日发布调查更新称，攻击者在 2026 年 5 月发生的一起安全事件中，窃取了约 4300 个 GitHub 内部代码仓库，而非此前公布的约 3800 个。GitHub 调查还发现，攻击者曾在 11 个内部仓库中运行未经授权的 GitHub Actions 工作流，以获取这些工作流能够访问的机密信息。GitHub 进一步取证调查后确认，攻击者于 2026 年 5 月 18 日通过一名员工的笔记本电脑获取 GitHub CLI OAuth 访问凭据。攻击者以此访问并复制了公司内部代码仓库。此次入侵与第三方 Visual Studio Code 扩" data-title="GitHub 公布 5 月安全事件调查结果：黑客通过恶意 VS Code 扩展窃取凭证，约 4300 个内部代码仓库遭窃" data-date="12-12 22:49" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-12 22:49</span>
          <span class="news-item-title">GitHub 公布 5 月安全事件调查结果：黑客通过恶意 VS Code 扩展窃取凭证，约 4300 个内部代码仓库遭窃</span>
          <span class="news-value-point">💡 IT之家 12 月 12 日消息，GitHub 首席信息安全官（CISO）亚历克西斯 · 威尔士（Alexis Wales）于当地时间 12 月…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/racing/news/12040/13622988/cheltenham-madara-makes-most-of-december-gold-cup-chance-to-triumph-for-dan-and-harry-skelton" target="_blank" rel="noopener" data-cat="zonghe" data-summary="在切尔滕纳姆举行的Ceres Estates十二月金杯让赛障碍赛中，马达拉（Madara）一路领先，为丹和哈里·斯凯尔顿（Harry Skelton）再添一场大赛胜利。" data-title="Madara makes most of December Gold Cup chance" data-date="12-12 22:43" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-12 22:43</span>
          <span class="news-item-title">马达拉充分把握了12月金杯赛的机会</span>
          <span class="news-item-title-en">Madara makes most of December Gold Cup chance</span>
          <span class="news-value-point">💡 在切尔滕纳姆举行的Ceres Estates十二月金杯让赛障碍赛中，马达拉（Madara）一路领先，为丹和哈里·斯凯尔顿（Harry Skelt…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/041/048.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 12 日消息，微软计划将部分运行 Windows 10、Windows Server 2019 和 Windows Server 2022 的设备上的 Microsoft 365 Apps 回滚至 2608 版。该版本是微软针对上述操作系统提供功能更新的最后一个版本，此后将不再获得新功能，但仍会继续接收安全更新。根据微软发布的 Microsoft 365 管理中心通知，部分设备上的 Microsoft 365 Apps 已经更新至高于 2608 的版本，可能因此出现性能和可靠性问题。为解决这一问题，微软将从 2026 年 12 月开始，将符合条件的设备回滚至包含最新安全更新的 2608 版。此次调整涉及 Microsoft 365 Apps 版本高于 2608，且通过云更" data-title="微软停止向 Win10 用户推送 Microsoft 365 新功能，并计划回滚至 2608 版" data-date="12-12 22:40" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-12 22:40</span>
          <span class="news-item-title">微软停止向 Win10 用户推送 Microsoft 365 新功能，并计划回滚至 2608 版</span>
          <span class="news-value-point">💡 IT之家 12 月 12 日消息，微软计划将部分运行 Windows 10、Windows Server 2019 和 Windows Serv…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-12/10747617.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网巴彦淖尔12月12日电 (记者 张林虎)冬日严寒挡不住乡土烟火气。12日，2026全国冬季“村晚”巴彦淖尔市示范展示活动在临河区启幕。杭锦后旗将本土百年与年猪有关的民俗搬入城区，以特色年猪宴、民俗展演、农产品展销为载体，让市民沉浸式体验河套传统年味，同时拓宽本地农特产品销售渠道，实现文旅热闹、民众增收。" data-title="巴彦淖尔百年乡土年俗进城 冬日年猪宴烹出浓浓河套年味" data-date="12-12 22:31" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-12 22:31</span>
          <span class="news-item-title">巴彦淖尔百年乡土年俗进城 冬日年猪宴烹出浓浓河套年味</span>
          <span class="news-value-point">💡 中新网巴彦淖尔12月12日电 (记者 张林虎)冬日严寒挡不住乡土烟火气</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/041/047.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 12 日消息，据博主 @数码闲聊站 今日爆料，荣耀 Power3 搭载 14000mAh 电池并非终点，2027 年 15000mAh± 已启动量产可行性评估。据其透露，春节前预计有四家推出 6 台万级大电池，其中性能最强是天玑 9500S 增强版，电池最大是 14000mAh±。IT之家注意到，此前爆料显示荣耀 Power3 手机疑似备案，新机代号 Krupp，搭载天玑 8500 系增强芯、拥有 14000mAh± 超大电池，暂定 1 月登场。博主 @数码闲聊站 还透露，荣耀正试产 13300mAh 新电池。他认为，这块电池有可能在接下来的 7 英寸大屏中端机采用。同时，2027 年还有更大的电池方案。目前，荣耀已推出多款万级容量电池手机，包括 WIN / WIN RT" data-title="消息称荣耀 2027 年 15000mAh± 电池已启动量产可行性评估" data-date="12-12 22:06" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-12 22:06</span>
          <span class="news-item-title">消息称荣耀 2027 年 15000mAh± 电池已启动量产可行性评估</span>
          <span class="news-value-point">💡 IT之家 12 月 12 日消息，据博主 @数码闲聊站 今日爆料，荣耀 Power3 搭载 14000mAh 电池并非终点，2027 年 150…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-12/10747610.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网西安12月12日电 (梅镱泷 刘星)12月12日正值西安事变90周年。当日，来自全国各地的民众走进西安事变纪念馆，瞻仰张学良、杨虎城两位爱国将军的事迹，共同缅怀这一历史“转折点”。" data-title="西安事变90周年：民众瞻仰旧址重温历史" data-date="12-12 22:05" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-12 22:05</span>
          <span class="news-item-title">西安事变90周年：民众瞻仰旧址重温历史</span>
          <span class="news-value-point">💡 中新网西安12月12日电 (梅镱泷 刘星)12月12日正值西安事变90周年</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/ram/corsair-packs-usd1-000-64gb-memory-kit-in-crumpled-paper-and-leaves-it-in-mailbox-carrier-drops-ddr5-in-mailbox-despite-absolutely-required-mandatory-in-person-signature" target="_blank" rel="noopener" data-cat="zonghe" data-summary="一位Reddit用户表示，他直接订购的Corsair Vengeance DDR5-6000 64GB内存套装被放在他的邮箱里，装在一个纸板箱中，里面用皱巴巴的纸填充。" data-title="Corsair packs $1,000 64GB memory kit in crumpled paper and leaves it in mailbox" data-date="12-12 22:05" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-12 22:05</span>
          <span class="news-item-title">海盗船将价值 1000 美元的 64GB 内存套件用皱巴巴的纸包起来，然后扔进邮箱</span>
          <span class="news-item-title-en">Corsair packs $1,000 64GB memory kit in crumpled paper and leaves it in mailbox</span>
          <span class="news-value-point">💡 一位Reddit用户表示，他直接订购的Corsair Vengeance DDR5-6000 64GB内存套装被放在他的邮箱里，装在一个纸板箱中…</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-13 00:10（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
