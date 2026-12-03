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
      <span>2026-12-03 23:10 抓取更新</span>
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
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×24 · 天空体育×11</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.chinanews.com.cn/gn/2026/12-03/10742383.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网南宁12月3日电(黄艳梅 杨彩虹)广西壮族自治区卫生健康委员会3日举行新闻发布会介绍，广西已形成示范引领、多点拓展、梯次推进、全域提质的公立医院改革发展新格局，改革覆盖面、影响力持续扩大，更好地满足民众就近享有优质医疗服务的美好期盼。" data-title="广西公立医院改革全域提质 梧州示范项目带动就医负担稳步下降" data-date="12-03 23:03" data-source="中国新闻网">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
        <span class="hero-featured-date">🕒 12-03 23:03</span>
      </div>
      <h2 class="hero-featured-title">广西公立医院改革全域提质 梧州示范项目带动就医负担稳步下降</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.nytimes.com/2026/12/03/us/politics/nvidia-china-ai-huang.html" target="_blank" rel="noopener" data-cat="keji" data-summary="随着美国试图捍卫其在人工智能领域对中国的微弱领先优势，关于如何平衡国家安全、创新和商业机会的争论变得更加紧迫。" data-title="How the Nvidia Spy Scandal Revealed the A.I. Arms Race of Our Time" data-date="12-03 22:53" data-source="纽约时报">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
      </div>
      <p class="hero-sub-title">Nvidia间谍丑闻如何揭示了我们这个时代的人工智能军备竞赛</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/football/live-blog/12040/13375102/sunderland-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Sunderland latest: Xhaka to miss derby as Le Bris says Wirtz goal &#39;hard to take&#39;" data-title="Sunderland latest: Xhaka to miss derby as Le Bris says Wirtz goal &#39;hard to take&#39;" data-date="12-03 22:36" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">桑德兰最新消息：勒布里斯表示维尔茨的进球“令人难以接受”，扎卡将缺席德比战</p>
    </a>
    <a class="hero-sub-card" href="https://www.chinanews.com.cn/sh/2026/12-03/10742389.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网哈尔滨12月3日电 (记者 刘锡菊)3日晚，清唱剧《我家就在岸上住》在哈尔滨音乐厅上演，为观众奉上一场兼具思想深度与艺术感染力的视听盛宴。" data-title="清唱剧《我家就在岸上住》唱响冰城" data-date="12-03 23:08" data-source="中国新闻网">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
      </div>
      <p class="hero-sub-title">清唱剧《我家就在岸上住》唱响冰城</p>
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
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-03/10742383.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网南宁12月3日电(黄艳梅 杨彩虹)广西壮族自治区卫生健康委员会3日举行新闻发布会介绍，广西已形成示范引领、多点拓展、梯次推进、全域提质的公立医院改革发展新格局，改革覆盖面、影响力持续扩大，更好地满足民众就近享有优质医疗服务的美好期盼。" data-title="广西公立医院改革全域提质 梧州示范项目带动就医负担稳步下降" data-date="12-03 23:03" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-03 23:03</span>
          <span class="news-item-title">广西公立医院改革全域提质 梧州示范项目带动就医负担稳步下降</span>
          <span class="news-value-point">💡 中新网南宁12月3日电(黄艳梅 杨彩虹)广西壮族自治区卫生健康委员会3日举行新闻发布会介绍，广西已形成示范引领、多点拓展、梯次推进、全域提质的公…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-03/10742377.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京12月3日电 (邸子瀛)国务院新闻办公室3日举行“新征程上的奋斗者”中外记者见面会，五位农业农村领域代表从不同岗位讲述在科技兴农强农一线的奋斗故事。" data-title="五位农业农村领域代表共话科技兴农强农" data-date="12-03 22:53" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-03 22:53</span>
          <span class="news-item-title">五位农业农村领域代表共话科技兴农强农</span>
          <span class="news-value-point">💡 中新网北京12月3日电 (邸子瀛)国务院新闻办公室3日举行“新征程上的奋斗者”中外记者见面会，五位农业农村领域代表从不同岗位讲述在科技兴农强农一…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-03/10742376.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京12月3日电 题：从后端维权到前端布局 知产联盟为原创设计筑起“护城河”" data-title="从后端维权到前端布局 知产联盟为原创设计筑起“护城河”" data-date="12-03 22:44" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-03 22:44</span>
          <span class="news-item-title">从后端维权到前端布局 知产联盟为原创设计筑起“护城河”</span>
          <span class="news-value-point">💡 中新网北京12月3日电 题：从后端维权到前端布局 知产联盟为原创设计筑起“护城河”</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-03/10742359.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="12月3日，日本多个民间团体在位于东京的众议院第二议员会馆前举行集会，反对日本政府持续扩大军事开支、推动修订“安保三文件”等“再军事化”动向。集会参加者表示，日本政府扩大军事开支损害民众切实利益，应停止相关政策。" data-title="日本民众集会反对政府“再军事化”动向" data-date="12-03 22:16" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-03 22:16</span>
          <span class="news-item-title">日本民众集会反对政府“再军事化”动向</span>
          <span class="news-value-point">💡 12月3日，日本多个民间团体在位于东京的众议院第二议员会馆前举行集会，反对日本政府持续扩大军事开支、推动修订“安保三文件”等“再军事化”动向</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-03/10742354.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="新华社万象12月3日电 通讯｜中老铁路5周年：回家路短了，看世界的路通了" data-title="通讯丨中老铁路5周年：回家路短了，看世界的路通了" data-date="12-03 22:14" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-03 22:14</span>
          <span class="news-item-title">通讯丨中老铁路5周年：回家路短了，看世界的路通了</span>
          <span class="news-value-point">💡 新华社万象12月3日电 通讯｜中老铁路5周年：回家路短了，看世界的路通了</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-03/10742343.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社东京12月3日电 (记者 朱晨曦)据日本共同社报道，日本防卫省3日表示，将于本月11日在北海道上富良野驻屯地部署日本陆上自卫队的远程导弹“25式高速滑翔弹”，其发射装置等装备已于3日运抵该驻屯地。" data-title="日媒：日本即将在北海道部署远程导弹" data-date="12-03 22:14" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-03 22:14</span>
          <span class="news-item-title">日媒：日本即将在北海道部署远程导弹</span>
          <span class="news-value-point">💡 中新社东京12月3日电 (记者 朱晨曦)据日本共同社报道，日本防卫省3日表示，将于本月11日在北海道上富良野驻屯地部署日本陆上自卫队的远程导弹“…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-03/10742335.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社雅加达12月3日电 (记者 李志全)印度尼西亚总统普拉博沃3日表示，希望将西爪哇省的苏邦、瓦利尼以及中爪哇省的巴唐打造成为“印尼的深圳”。" data-title="印尼总统普拉博沃再提打造“印尼的深圳”" data-date="12-03 22:13" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-03 22:13</span>
          <span class="news-item-title">印尼总统普拉博沃再提打造“印尼的深圳”</span>
          <span class="news-value-point">💡 中新社雅加达12月3日电 (记者 李志全)印度尼西亚总统普拉博沃3日表示，希望将西爪哇省的苏邦、瓦利尼以及中爪哇省的巴唐打造成为“印尼的深圳”</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-03/10742332.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月3日电 据叙利亚过渡政府国防部3日通报，沙特阿拉伯一处海军营地当天上午举行军事演习期间发生意外事故，造成多名叙利亚军官丧生。叙方未公布具体伤亡人数。" data-title="沙特一海军营地发生意外事故 多名叙利亚军官身亡" data-date="12-03 22:11" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-03 22:11</span>
          <span class="news-item-title">沙特一海军营地发生意外事故 多名叙利亚军官身亡</span>
          <span class="news-value-point">💡 中新社北京12月3日电 据叙利亚过渡政府国防部3日通报，沙特阿拉伯一处海军营地当天上午举行军事演习期间发生意外事故，造成多名叙利亚军官丧生</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-03/10742340.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="12月1日，中国菜被列入联合国教科文组织人类非物质文化遗产代表作名录。" data-title="中餐申遗成功，欧洲记者用“胃”写菜：这是对美食背后知识、创造力和人与人情感联系的颂扬" data-date="12-03 22:05" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-03 22:05</span>
          <span class="news-item-title">中餐申遗成功，欧洲记者用“胃”写菜：这是对美食背后知识、创造力和人与人情感联系的颂扬</span>
          <span class="news-value-point">💡 12月1日，中国菜被列入联合国教科文组织人类非物质文化遗产代表作名录</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-03/10742309.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社金边12月3日电(张安琪 张堰林 杨强)第十一届世界潮商大会3日在柬埔寨金边举行。柬埔寨副首相兼内阁办公厅大臣翁赛维索、中国驻柬埔寨大使汪文斌、第十一届世界潮商大会主席兼柬华理事总会会长方侨生等出席开幕式并致辞。" data-title="第十一届世界潮商大会在柬埔寨举行" data-date="12-03 21:49" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-03 21:49</span>
          <span class="news-item-title">第十一届世界潮商大会在柬埔寨举行</span>
          <span class="news-value-point">💡 中新社金边12月3日电(张安琪 张堰林 杨强)第十一届世界潮商大会3日在柬埔寨金边举行</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-03/10742274.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月3日电 基辅消息：当地时间12月3日，俄军对乌克兰首都基辅市发动新一轮空袭，导致该市奥博隆区一处购物中心起火，截至目前已经造成5人死亡、29人受伤。" data-title="俄军空袭乌克兰首都基辅致5死29伤" data-date="12-03 21:48" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-03 21:48</span>
          <span class="news-item-title">俄军空袭乌克兰首都基辅致5死29伤</span>
          <span class="news-value-point">💡 中新社北京12月3日电 基辅消息：当地时间12月3日，俄军对乌克兰首都基辅市发动新一轮空袭，导致该市奥博隆区一处购物中心起火，截至目前已经造成5…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-03/10742096.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社南宁12月3日电 (记者 蒋雪林)“回顾三年咖啡节与两岸咖啡交流，最大收获不是办了多少场活动，而是透过一杯咖啡创造很多桂台两地原本不曾有过的连结与可能。”在邕(南宁的简称)创业的台青赵培渊说。" data-title="一杯咖啡串起桂台两地情" data-date="12-03 17:01" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-03 17:01</span>
          <span class="news-item-title">一杯咖啡串起桂台两地情</span>
          <span class="news-value-point">💡 中新社南宁12月3日电 (记者 蒋雪林)“回顾三年咖啡节与两岸咖啡交流，最大收获不是办了多少场活动，而是透过一杯咖啡创造很多桂台两地原本不曾有过…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-03/10742105.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="认知工作室 | 漫评：“一拖再拖”" data-title="漫评：“一拖再拖”" data-date="12-03 16:55" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-03 16:55</span>
          <span class="news-item-title">漫评：“一拖再拖”</span>
          <span class="news-value-point">💡 认知工作室 | 漫评：“一拖再拖”</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-03/10742074.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月3日电 据青海省纪委监委消息：青海省文化和旅游厅原二级巡视员方明涉嫌严重违纪违法，目前正接受青海省纪委监委纪律审查和监察调查。" data-title="青海省文化和旅游厅原二级巡视员方明接受审查调查" data-date="12-03 16:40" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-03 16:40</span>
          <span class="news-item-title">青海省文化和旅游厅原二级巡视员方明接受审查调查</span>
          <span class="news-value-point">💡 中新网12月3日电 据青海省纪委监委消息：青海省文化和旅游厅原二级巡视员方明涉嫌严重违纪违法，目前正接受青海省纪委监委纪律审查和监察调查</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-03/10742057.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社天津12月3日电 (记者 周亚强)记者3日从南开大学获悉，中国团队领衔的一项研究首次系统量化全球医学证据不均衡成因。研究显示，临床试验资源高度集中于全球北方国家，加剧全球医学知识资源不平等，建议推动全球南方国家广泛参与临床试验。" data-title="中国团队领衔首次量化全球医学证据不均衡成因" data-date="12-03 16:34" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-03 16:34</span>
          <span class="news-item-title">中国团队领衔首次量化全球医学证据不均衡成因</span>
          <span class="news-value-point">💡 中新社天津12月3日电 (记者 周亚强)记者3日从南开大学获悉，中国团队领衔的一项研究首次系统量化全球医学证据不均衡成因</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.nytimes.com/2026/12/03/us/politics/nvidia-china-ai-huang.html" target="_blank" rel="noopener" data-cat="keji" data-summary="随着美国试图捍卫其在人工智能领域对中国的微弱领先优势，关于如何平衡国家安全、创新和商业机会的争论变得更加紧迫。" data-title="How the Nvidia Spy Scandal Revealed the A.I. Arms Race of Our Time" data-date="12-03 22:53" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-03 22:53</span>
          <span class="news-item-title">Nvidia间谍丑闻如何揭示了我们这个时代的人工智能军备竞赛</span>
          <span class="news-item-title-en">How the Nvidia Spy Scandal Revealed the A.I. Arms Race of Our Time</span>
          <span class="news-value-point">💡 随着美国试图捍卫其在人工智能领域对中国的微弱领先优势，关于如何平衡国家安全、创新和商业机会的争论变得更加紧迫</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/036/635.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 3 日消息，Meta 今日正式推出 Muse Charm，售价 299 美元（IT之家注：现汇率约合 1,996 元人民币），仅在美国发售。这款产品定位为 AI 随身设备，可以让你的 AI 智能体随时在身边待命。据介绍，这款设备由 Meta 打造，用户可以自定义 Muse 的名字、外观和声音。它可以让用户使用语音与 AI 智能体互动、下指令，具备普通 Agent 的功能，例如整理会议笔记、提醒日程、关注商品降价信息等。同时，这款产品外形十分小巧，可以放入口袋、挂在钥匙扣上。它具备 Verizon 提供的 5G 移动数据网络，与 Muse 账户连接后即可脱离手机使用。该产品还支持 Wi-Fi、蓝牙功能，续航最长可达 24 小时。安全性方面，该产品顶部右侧带有指纹识别器，可用" data-title="299 美元：Meta 正式推出 Muse Charm AI 随身设备" data-date="12-03 22:49" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-03 22:49</span>
          <span class="news-item-title">299 美元：Meta 正式推出 Muse Charm AI 随身设备</span>
          <span class="news-value-point">💡 IT之家 12 月 3 日消息，Meta 今日正式推出 Muse Charm，售价 299 美元（IT之家注：现汇率约合 1,996 元人民币）…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/03/business/cybersecurity-encryption-ai-nsa.html" target="_blank" rel="noopener" data-cat="keji" data-summary="领先的人工智能公司呼应了政府对加密系统的警告。由于人们担心支撑加密货币的安全存在漏洞，比特币价格暴跌。" data-title="Amazon, Anthropic, Google and Others Urge Encryption Updates Over AI Concerns" data-date="12-03 22:47" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-03 22:47</span>
          <span class="news-item-title">亚马逊、Anthropic、谷歌等公司敦促进行加密更新，以应对人工智能方面的担忧</span>
          <span class="news-item-title-en">Amazon, Anthropic, Google and Others Urge Encryption Updates Over AI Concerns</span>
          <span class="news-value-point">💡 领先的人工智能公司呼应了政府对加密系统的警告</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/policy/nvidia-made-a-secret-agreement-with-the-chinese-communist-party-house-select-claims-jensen-huang-showed-alarming-lack-of-knowledge-regarding-ccp-espionage-in-taiwan-more" target="_blank" rel="noopener" data-cat="keji" data-summary="众议院中国问题特别委员会指控英伟达系统性地忽视美国的国家安全关切。" data-title="Nvidia made a secret agreement with the Chinese Communist Party, House Select claims" data-date="12-03 22:30" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-03 22:30</span>
          <span class="news-item-title">众议院特别委员会声称，英伟达与中国共产党达成了秘密协议</span>
          <span class="news-item-title-en">Nvidia made a secret agreement with the Chinese Communist Party, House Select claims</span>
          <span class="news-value-point">💡 众议院中国问题特别委员会指控英伟达系统性地忽视美国的国家安全关切</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/03/business/bitcoin-price-crypto-stocks-crash.html" target="_blank" rel="noopener" data-cat="keji" data-summary="比特币跌至两年多以来的最低水平，此前联邦机构警告称，人工智能可能会威胁到加密货币所依赖的系统。" data-title="Crypto Prices Plunge on Fears of A.I. Attacking Encryption Systems" data-date="12-03 22:16" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-03 22:16</span>
          <span class="news-item-title">A.I.攻击加密系统的担忧导致加密货币价格暴跌</span>
          <span class="news-item-title-en">Crypto Prices Plunge on Fears of A.I. Attacking Encryption Systems</span>
          <span class="news-value-point">💡 比特币跌至两年多以来的最低水平，此前联邦机构警告称，人工智能可能会威胁到加密货币所依赖的系统</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-03/10742342.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="央视网消息：记者12月2日从住房城乡建设部了解到，为推动人工智能与城市治理广泛深入融合，住房城乡建设部、国家发展改革委等9部门近日联合印发《关于实施“人工智能+城市治理”行动的意见》(以下简称《意见》)，明确提出到2030年，打造一批高水平、自主可控的“城市治理智能体”。" data-title="9部门联合部署“人工智能+城市治理”行动 “城市治理智能体”要来了" data-date="12-03 22:06" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-03 22:06</span>
          <span class="news-item-title">9部门联合部署“人工智能+城市治理”行动 “城市治理智能体”要来了</span>
          <span class="news-value-point">💡 央视网消息：记者12月2日从住房城乡建设部了解到，为推动人工智能与城市治理广泛深入融合，住房城乡建设部、国家发展改革委等9部门近日联合印发《关于…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/cyber-security/anthropic-paper-leaves-rsa-encryption-intact-as-global-cybersecurity-panic-intensifies-november-30-study-addresses-theoretical-attacks-on-post-quantum-algorithms" target="_blank" rel="noopener" data-cat="keji" data-summary="号称能破解加密算法的 AI “狼”其实是“羊”——回顾一篇传闻能破解 RSA 的 Anthropic 论文" data-title="Anthropic paper leaves RSA encryption intact as global cybersecurity panic intensifies — November 30 study addresses theoretical attacks on post-quantum algorithms" data-date="12-03 21:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-03 21:00</span>
          <span class="news-item-title">随着全球网络安全恐慌加剧，Anthropic 的论文指出 RSA 加密仍完好无损——11 月 30 日的研究探讨了对后量子算法的理论攻击</span>
          <span class="news-item-title-en">Anthropic paper leaves RSA encryption intact as global cybersecurity panic intensifies — November 30 study addresses theoretical attacks on post-quantum algorithms</span>
          <span class="news-value-point">💡 号称能破解加密算法的 AI “狼”其实是“羊”——回顾一篇传闻能破解 RSA 的 Anthropic 论文</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/nvidia-debuts-new-ai-models-at-gtc-washington-including-nemotron-4-super-and-jev-like-decision-model-own-your-own-intelligence-company-says-in-the-wake-of-heightened-export-controls" target="_blank" rel="noopener" data-cat="keji" data-summary="英伟达在GTC华盛顿大会上发布了一系列开源模型，包括推出自家的高端Nemotron 4和全新的Nemotron 3.5决策模型。在此之前，美国关闭了向中国走私GPU的渠道，随后……" data-title="Nvidia debuts new AI models at GTC Washington, including Nemotron 4 Super and Jev" data-date="12-03 20:30" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-03 20:30</span>
          <span class="news-item-title">Nvidia在GTC华盛顿发布全新AI模型，包括Nemotron 4 Super和Jev</span>
          <span class="news-item-title-en">Nvidia debuts new AI models at GTC Washington, including Nemotron 4 Super and Jev</span>
          <span class="news-value-point">💡 英伟达在GTC华盛顿大会上发布了一系列开源模型，包括推出自家的高端Nemotron 4和全新的Nemotron 3.5决策模型</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/ai-artificial-intelligence/1049263/cisa-anthropic-openai-cryptographic-security-statement" target="_blank" rel="noopener" data-cat="keji" data-summary="美国主要科技巨头组成的联盟正呼吁各组织在其系统中迅速采用高级加密标准，支持美国政府针对人工智能不断演变的威胁加强保护的指导意见。" data-title="Anthropic, OpenAI, and others push for urgent upgrade to advanced encryption" data-date="12-03 18:28" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-03 18:28</span>
          <span class="news-item-title">Anthropic、OpenAI 等公司正推动紧急升级至高级加密技术</span>
          <span class="news-item-title-en">Anthropic, OpenAI, and others push for urgent upgrade to advanced encryption</span>
          <span class="news-value-point">💡 美国主要科技巨头组成的联盟正呼吁各组织在其系统中迅速采用高级加密标准，支持美国政府针对人工智能不断演变的威胁加强保护的指导意见</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/03/technology/jensen-huang-nvidia.html" target="_blank" rel="noopener" data-cat="keji" data-summary="黄先生预计将于周四在参议院听证会上作证，他已成为科技行业人工智能热潮的关键人物。" data-title="How Jensen Huang Operates as Silicon Valley’s Most Powerful Deal Maker" data-date="12-03 18:04" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-03 18:04</span>
          <span class="news-item-title">Jensen Huang是如何成为硅谷最有权势的交易撮合者的</span>
          <span class="news-item-title-en">How Jensen Huang Operates as Silicon Valley’s Most Powerful Deal Maker</span>
          <span class="news-value-point">💡 黄先生预计将于周四在参议院听证会上作证，他已成为科技行业人工智能热潮的关键人物</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/036/430.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 3 日消息，《日经亚洲》今日报道称，联发科技 (MediaTek) 与电装 (DENSO) 共同开发的定制舱驾一体车用 SoC 商业化前途未卜，最大潜在客户丰田的态度是该芯片未来的关键。此合作项目于 2025 年末宣布。消息人士表示，这款台积电 3nm 芯片已经顺利完成研发，没有出现任何工程或性能问题。该芯片支持多传感器融合、车载通信以及 OTA 更新，开发耗资数亿美元。然而，丰田汽车表示可能不会采用这一芯片。知情人士透露，丰田倾向于由两颗芯片分别负责先进辅助驾驶系统与智能座舱系统，这能赋予其更大灵活度；丰田也一直通过与电装的合资企业 MIRISE 开发自己的 ADAS 芯片。参考https://asia.nikkei.com/business/automobiles/m" data-title="消息称联发科技 - 电装合作舱驾一体车用芯片商业化前途未卜，丰田态度成关键" data-date="12-03 17:06" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-03 17:06</span>
          <span class="news-item-title">消息称联发科技 - 电装合作舱驾一体车用芯片商业化前途未卜，丰田态度成关键</span>
          <span class="news-value-point">💡 IT之家 12 月 3 日消息，《日经亚洲》今日报道称，联发科技 (MediaTek) 与电装 (DENSO) 共同开发的定制舱驾一体车用 So…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/036/428.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="华为 Sound X 5 今年 5 月上市，定价 2199~2499 元。今日京东国补后低至 1525 元，悦彰震撼听感 + 鸿蒙 AI 随时响应：京东华为 Sound X5 智能音箱玄黑 云白 上市价 2199 元国补后 1525 元领 8.6 折券京东华为 Sound X5 智能音箱 鎏金 上市价 2499 元国补后 1745 元直达链接购买音箱的小伙伴赠华为音乐 3 个月超级音乐 VIP，晒单后加赠 3 个月（共 6 个月，晒单详询客服）。华为 Sound X5 一共有三款配色，包括鎏金、玄黑和云白。这款音箱升级全新悦彰音质，采用八单元三分频设计，支持 36Hz 饱满低音、悦彰音效等。华为 Sound X5 还全新升级 AI 大模型，支持鸿蒙 AI，提供模糊语义理解、拟人连续对话功能。" data-title="2199 → 1525 元：华为 Sound X5 智能音箱国补直降，全新悦彰音质 + 鸿蒙 AI 随时响应" data-date="12-03 17:03" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-03 17:03</span>
          <span class="news-item-title">2199 → 1525 元：华为 Sound X5 智能音箱国补直降，全新悦彰音质 + 鸿蒙 AI 随时响应</span>
          <span class="news-value-point">💡 华为 Sound X 5 今年 5 月上市，定价 2199~2499 元</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-03/10742069.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="中新网呼和浩特12月3日电 (记者 刘文华)“铸牢共同体·青春石榴红”青年研学活动3日在呼和浩特启动。内蒙古大学、呼和浩特民族学院等5所高校的30名师生，将与10家中央和自治区媒体的记者一道，在9天内途经乌兰察布、鄂尔多斯前往北京，开展研学活动。" data-title="从算力机房到蒙藏学校旧址 内蒙古30名高校师生启程研学" data-date="12-03 16:44" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-03 16:44</span>
          <span class="news-item-title">从算力机房到蒙藏学校旧址 内蒙古30名高校师生启程研学</span>
          <span class="news-value-point">💡 中新网呼和浩特12月3日电 (记者 刘文华)“铸牢共同体·青春石榴红”青年研学活动3日在呼和浩特启动</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-03/10742065.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="中新网南京12月3日电 (记者 徐珊珊)12月2日，第十三届中国—中亚合作论坛人工智能论坛在南京举行。论坛以“数智赋能 携手合作发展”为主题，中国与中亚国家政府机构、科研院所及企业代表齐聚一堂，围绕人工智能创新发展、产学研协同与产业项目落地开展交流对接。" data-title="中国—中亚合作论坛人工智能论坛在南京举行 多项合作成果发布" data-date="12-03 16:41" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-03 16:41</span>
          <span class="news-item-title">中国—中亚合作论坛人工智能论坛在南京举行 多项合作成果发布</span>
          <span class="news-value-point">💡 中新网南京12月3日电 (记者 徐珊珊)12月2日，第十三届中国—中亚合作论坛人工智能论坛在南京举行</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/514545.html" target="_blank" rel="noopener" data-cat="keji" data-summary="AI数据行业的游戏规则变了" data-title="对标200亿美元独角兽Mercor，高阶数据被中国玩家做成了“10倍增长”" data-date="12-03 14:41" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-03 14:41</span>
          <span class="news-item-title">对标200亿美元独角兽Mercor，高阶数据被中国玩家做成了“10倍增长”</span>
          <span class="news-value-point">💡 AI数据行业的游戏规则变了</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13375102/sunderland-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Sunderland latest: Xhaka to miss derby as Le Bris says Wirtz goal &#39;hard to take&#39;" data-title="Sunderland latest: Xhaka to miss derby as Le Bris says Wirtz goal &#39;hard to take&#39;" data-date="12-03 22:36" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-03 22:36</span>
          <span class="news-item-title">桑德兰最新消息：勒布里斯表示维尔茨的进球“令人难以接受”，扎卡将缺席德比战</span>
          <span class="news-item-title-en">Sunderland latest: Xhaka to miss derby as Le Bris says Wirtz goal 'hard to take'</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13619611/arsenals-recent-issues-are-not-just-in-attack-mikel-artetas-side-are-too-sloppy-and-chaotic-at-the-other-end-too" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="你早就能预料到。当它发生时，并不令人意外。丹戈·瓦塔拉突破得分，为布伦特福德进球，阿森纳又丢掉了两分，士气低落。这已经成为近期的常态。" data-title="Arsenal are too sloppy and chaotic - it&#39;s not just their attack" data-date="12-03 22:25" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-03 22:25</span>
          <span class="news-item-title">阿森纳太松散、太混乱了——不仅仅是他们的进攻</span>
          <span class="news-item-title-en">Arsenal are too sloppy and chaotic - it's not just their attack</span>
          <span class="news-value-point">💡 你早就能预料到</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13619611/arsenals-recent-issues-are-not-just-in-attack-mikel-artetas-side-are-too-sloppy-and-chaotic-at-the-other-end-too" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="你早就能预料到。当它发生时，并不令人意外。丹戈·瓦塔拉突破得分，为布伦特福德进球，阿森纳又丢掉了两分，士气低落。这已经成为近期的常态。" data-title="Arsenal are too sloppy and chaotic - it&#39;s not just their attack" data-date="12-03 22:25" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-03 22:25</span>
          <span class="news-item-title">阿森纳太松散、太混乱了——不仅仅是他们的进攻</span>
          <span class="news-item-title-en">Arsenal are too sloppy and chaotic - it's not just their attack</span>
          <span class="news-value-point">💡 你早就能预料到</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13615651/neil-mccann-kilmarnock-sack-manager-with-club-bottom-of-scottish-premiership-after-dismal-start-to-season" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="尼尔·麦坎恩（Neil McCann）被解雇，不再担任苏格兰足球超级联赛垫底球队基尔马诺克的教练。" data-title="Kilmarnock sack McCann with club bottom of Scottish Premiership" data-date="12-03 22:20" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-03 22:20</span>
          <span class="news-item-title">基尔马诺克解雇麦卡恩，球队目前排名苏超垫底</span>
          <span class="news-item-title-en">Kilmarnock sack McCann with club bottom of Scottish Premiership</span>
          <span class="news-value-point">💡 尼尔·麦坎恩（Neil McCann）被解雇，不再担任苏格兰足球超级联赛垫底球队基尔马诺克的教练</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13575723/european-football-news-and-transfers-barcelona-real-madrid-psg-bayern-munich-latest-and-more" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Euro latest: Barcelona winger Yamal out until new year with hamstring injury" data-title="Euro latest: Barcelona winger Yamal out until new year with hamstring injury" data-date="12-03 21:54" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-03 21:54</span>
          <span class="news-item-title">欧洲最新消息：巴塞罗那边锋亚马尔因腿筋受伤将休战至新年</span>
          <span class="news-item-title-en">Euro latest: Barcelona winger Yamal out until new year with hamstring injury</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025492/man-utd-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Man Utd latest: Club ridiculed on X by a National League South side" data-title="Man Utd latest: Club ridiculed on X by a National League South side" data-date="12-03 20:45" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-03 20:45</span>
          <span class="news-item-title">曼联最新消息：俱乐部在 X 上被一支英格兰足球南部联赛球队嘲笑</span>
          <span class="news-item-title-en">Man Utd latest: Club ridiculed on X by a National League South side</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-03/10742204.shtml" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="中新网12月3日电 综合外媒报道，普拉达集团12月1日宣布更名为“1913集团”，即日生效。1913年对该集团具有特殊意义，是品牌创始人马里奥·普拉达在意大利米兰开设第一家门店的年份。" data-title="普拉达集团宣布更名为1913集团" data-date="12-03 19:35" data-source="中国新闻网">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-03 19:35</span>
          <span class="news-item-title">普拉达集团宣布更名为1913集团</span>
          <span class="news-value-point">💡 中新网12月3日电 综合外媒报道，普拉达集团12月1日宣布更名为“1913集团”，即日生效</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cwq6ev29m383o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="裁判机构Pro Ref告知曼城，周日阿森纳的维克托·吉奥克雷斯（Viktor Gyokeres）手球本应在场上进行VAR点球判罚审核。" data-title="Pro Ref admits VAR error over Gyokeres handball" data-date="12-03 19:08" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-03 19:08</span>
          <span class="news-item-title">职业裁判承认在吉奥克雷斯手球事件上 VAR 判断有误</span>
          <span class="news-item-title-en">Pro Ref admits VAR error over Gyokeres handball</span>
          <span class="news-value-point">💡 裁判机构Pro Ref告知曼城，周日阿森纳的维克托·吉奥克雷斯（Viktor Gyokeres）手球本应在场上进行VAR点球判罚审核</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cwm2mylmn5m6o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="切尔西戏剧性地战胜水晶宫，上演了英超历史上最晚的绝地反击之一。" data-title="What are the latest comeback wins in Premier League history?" data-date="12-03 18:38" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-03 18:38</span>
          <span class="news-item-title">英超联赛历史上最近的逆转胜利有哪些？</span>
          <span class="news-item-title-en">What are the latest comeback wins in Premier League history?</span>
          <span class="news-value-point">💡 切尔西戏剧性地战胜水晶宫，上演了英超历史上最晚的绝地反击之一</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13619472/gary-neville-on-mauricio-pochettinos-team-selections-and-man-utds-relegation-fears" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="随着周六对阵考文垂的必胜之战临近，人们对毛里西奥·波切蒂诺的选人越来越关注。天空体育的加里·内维尔承认，在看到曼联的出场名单后，他认为曼联会在纽卡斯尔失利。" data-title="Gary Neville on Man Utd&#39;s team selections and relegation fears" data-date="12-03 18:15" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-03 18:15</span>
          <span class="news-item-title">加里·内维尔谈曼联的阵容选择和保级担忧</span>
          <span class="news-item-title-en">Gary Neville on Man Utd's team selections and relegation fears</span>
          <span class="news-value-point">💡 随着周六对阵考文垂的必胜之战临近，人们对毛里西奥·波切蒂诺的选人越来越关注</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13619500/pro-ref-admit-on-field-review-on-viktor-gyokeres-handball-should-have-been-recommended" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="职业裁判组织（Pro Ref）已承认，在阿森纳与曼城比赛的伤停补时阶段，视频助理裁判（VAR）本应建议对疑似手球犯规进行场上回放审查，但裁判组织尚未回应曼城提出的道歉要求。" data-title="Pro Ref admit VAR should&#39;ve recommended on-field review for Gyokeres handball" data-date="12-03 17:49" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-03 17:49</span>
          <span class="news-item-title">职业裁判承认 VAR 本应建议对吉奥克雷斯的手球进行场上回放</span>
          <span class="news-item-title-en">Pro Ref admit VAR should've recommended on-field review for Gyokeres handball</span>
          <span class="news-value-point">💡 职业裁判组织（Pro Ref）已承认，在阿森纳与曼城比赛的伤停补时阶段，视频助理裁判（VAR）本应建议对疑似手球犯规进行场上回放审查，但裁判组织…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13576553/ref-watch-premier-league-weekend-reaction-live-dermot-gallagher-assesses-the-big-refereeing-decisions" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Ref Watch: Should Wirtz&#39;s Liverpool opener have counted vs Sunderland?" data-title="Ref Watch: Should Wirtz&#39;s Liverpool opener have counted vs Sunderland?" data-date="12-03 15:35" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-03 15:35</span>
          <span class="news-item-title">裁判观察：维尔茨在对阵桑德兰的比赛中打入的利物浦首球是否有效？</span>
          <span class="news-item-title-en">Ref Watch: Should Wirtz's Liverpool opener have counted vs Sunderland?</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13576553/ref-watch-premier-league-weekend-reaction-live-dermot-gallagher-assesses-the-big-refereeing-decisions" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Ref Watch: Send us your questions for Dermot ahead of today&#39;s show at 11am on SSN" data-title="Ref Watch: Send us your questions for Dermot ahead of today&#39;s show at 11am on SSN" data-date="12-03 15:35" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-03 15:35</span>
          <span class="news-item-title">裁判观察：在今天上午11点天空体育新闻频道的节目开始前，请向我们发送您对德莫特的问题。</span>
          <span class="news-item-title-en">Ref Watch: Send us your questions for Dermot ahead of today's show at 11am on SSN</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/ck24e60gdq1zo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="阿森纳连续第四场比赛战平，未能把握机会的问题仍在困扰着他们。" data-title="Change of striker but same story as lack of killer instinct hurts Arsenal" data-date="12-03 08:36" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-03 08:36</span>
          <span class="news-item-title">换了前锋，但故事依旧：缺乏杀手本能让阿森纳吃了大亏</span>
          <span class="news-item-title-en">Change of striker but same story as lack of killer instinct hurts Arsenal</span>
          <span class="news-value-point">💡 阿森纳连续第四场比赛战平，未能把握机会的问题仍在困扰着他们</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cwvg2r0jyx1po?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="毛里西奥·波切蒂诺创下了 105 年来曼联新帅的最差开局，而他们下一场比赛将是一场“重磅”对决。" data-title="Pochettino makes worst Man Utd start for 105 years - next, a &#39;must-win&#39; game" data-date="12-03 08:16" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-03 08:16</span>
          <span class="news-item-title">波切蒂诺执教曼联开局创105年来最差纪录，下一场比赛“必须取胜”</span>
          <span class="news-item-title-en">Pochettino makes worst Man Utd start for 105 years - next, a 'must-win' game</span>
          <span class="news-value-point">💡 毛里西奥·波切蒂诺创下了 105 年来曼联新帅的最差开局，而他们下一场比赛将是一场“重磅”对决</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-03/10742389.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网哈尔滨12月3日电 (记者 刘锡菊)3日晚，清唱剧《我家就在岸上住》在哈尔滨音乐厅上演，为观众奉上一场兼具思想深度与艺术感染力的视听盛宴。" data-title="清唱剧《我家就在岸上住》唱响冰城" data-date="12-03 23:08" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-03 23:08</span>
          <span class="news-item-title">清唱剧《我家就在岸上住》唱响冰城</span>
          <span class="news-value-point">💡 中新网哈尔滨12月3日电 (记者 刘锡菊)3日晚，清唱剧《我家就在岸上住》在哈尔滨音乐厅上演，为观众奉上一场兼具思想深度与艺术感染力的视听盛宴</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/video-games/gamestops-14-000-item-ebay-auction-of-gaming-memorabilia-reaches-usd100-million-game-informer-vault-collection-built-over-three-decades-by-former-magazine-staff-sparking-anger-from-ex-editors-who-wanted-it-donated-instead" target="_blank" rel="noopener" data-cat="zonghe" data-summary="GameStop正在拍卖Game Informer Vault，这是由该杂志（GameStop曾拥有）的前员工建立的视频游戏历史和文化档案，其中包含14,000件藏品。" data-title="GameStop’s 14,000-item eBay auction of gaming memorabilia reaches $100 million" data-date="12-03 23:06" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-03 23:06</span>
          <span class="news-item-title">GameStop 在 eBay 上拍卖 14000 件游戏纪念品，成交额达 1 亿美元</span>
          <span class="news-item-title-en">GameStop’s 14,000-item eBay auction of gaming memorabilia reaches $100 million</span>
          <span class="news-value-point">💡 GameStop正在拍卖Game Informer Vault，这是由该杂志（GameStop曾拥有）的前员工建立的视频游戏历史和文化档案，其中…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-03/10742382.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网唐山12月3日电 (王夏菲 徐文云)12月3日是“国际残疾人日”。走进河北省唐山市开平区博玉职业技能培训学校，一件件骨质瓷放置在长桌上，听障青年小宁在瓷盘上勾勒出花叶纹样。" data-title="河北唐山多点搭建平台助残障人士就业" data-date="12-03 23:06" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-03 23:06</span>
          <span class="news-item-title">河北唐山多点搭建平台助残障人士就业</span>
          <span class="news-value-point">💡 中新网唐山12月3日电 (王夏菲 徐文云)12月3日是“国际残疾人日”</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-03/10742386.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网鸡西12月3日电 (张方洲 骆子洋)3日，在国家宪法日到来前夕，黑龙江出入境边防检查总站鸡西边境管理支队联动属地党委、司法所、综治中心、人民法庭等多方机构，同步开展多场宪法宣传活动，向边境沿线群众普及法律知识。" data-title="国家宪法日到来前夕 鸡西多部门联动开展边境普法宣传" data-date="12-03 23:03" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-03 23:03</span>
          <span class="news-item-title">国家宪法日到来前夕 鸡西多部门联动开展边境普法宣传</span>
          <span class="news-value-point">💡 中新网鸡西12月3日电 (张方洲 骆子洋)3日，在国家宪法日到来前夕，黑龙江出入境边防检查总站鸡西边境管理支队联动属地党委、司法所、综治中心、人…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-03/10742385.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网杭州12月3日电(曹丹)两场主题对话、三项重磅发布，“察往·知来——2026浙产好剧年度观察”活动12月3日在浙江杭州举办，深度解锁“浙产好剧”的出圈之道。" data-title="“浙产好剧”何以持续出圈？" data-date="12-03 23:00" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-03 23:00</span>
          <span class="news-item-title">“浙产好剧”何以持续出圈？</span>
          <span class="news-value-point">💡 中新网杭州12月3日电(曹丹)两场主题对话、三项重磅发布，“察往·知来——2026浙产好剧年度观察”活动12月3日在浙江杭州举办，深度解锁“浙产…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/software/windows/windows-11-lockouts-being-caused-by-legacy-optical-disc-driver-says-microsoft-recent-updates-clash-with-a-driver-used-by-old-adobe-roxio-corel-and-sonic-software" target="_blank" rel="noopener" data-cat="zonghe" data-summary="微软已更新其“发布状态”页面，告知用户自10月以来推送的Windows 11更新可能会与使用Sonic Solutions的CD/DVD刻录驱动程序的旧版软件发生冲突。" data-title="Windows 11 lockouts being caused by legacy optical disc driver, says Microsoft" data-date="12-03 23:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-03 23:00</span>
          <span class="news-item-title">微软表示，Windows 11 锁定是由旧版光盘驱动程序引起的</span>
          <span class="news-item-title-en">Windows 11 lockouts being caused by legacy optical disc driver, says Microsoft</span>
          <span class="news-value-point">💡 微软已更新其“发布状态”页面，告知用户自10月以来推送的Windows 11更新可能会与使用Sonic Solutions的CD/DVD刻录驱动…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/podcast/1047236/zocdoc-ceo-oliver-kharraz-healthcare-ai-agents-doctors-medical-web-apps" target="_blank" rel="noopener" data-cat="zonghe" data-summary="今天，我将与Zocdoc的首席执行官Oliver Kharraz博士进行对话。Zocdoc是一款让您能够预约医疗服务的应用程序。我上次与Oliver交谈是一年多前，他当时告诉我，他不担心AI代理通过预约……来扰乱Zocdoc。" data-title="The head of Zocdoc is preparing for a world without websites" data-date="12-03 23:00" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-03 23:00</span>
          <span class="news-item-title">Zocdoc的负责人正在为没有网站的世界做准备</span>
          <span class="news-item-title-en">The head of Zocdoc is preparing for a world without websites</span>
          <span class="news-value-point">💡 今天，我将与Zocdoc的首席执行官Oliver Kharraz博士进行对话</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/f1/news/12040/13619454/f1-drivers-dinner-kimi-antonelli-vows-to-pick-up-2026-meal-tab-as-max-verstappen-jokingly-demands-whole-menu-is-ordered" target="_blank" rel="noopener" data-cat="zonghe" data-summary="F1世界冠军基米·安东内利（Kimi Antonelli）承诺，在F1车手们于本周末阿布扎比大奖赛前聚会参加年度赛季结束晚宴时，他将承担所有费用。" data-title="Antonelli vows to pay for F1 drivers&#39; dinner as Verstappen demands whole menu" data-date="12-03 23:00" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-03 23:00</span>
          <span class="news-item-title">安东尼利发誓要为F1车手支付晚餐费用，因为维斯塔潘要求点全菜单</span>
          <span class="news-item-title-en">Antonelli vows to pay for F1 drivers' dinner as Verstappen demands whole menu</span>
          <span class="news-value-point">💡 F1世界冠军基米·安东内利（Kimi Antonelli）承诺，在F1车手们于本周末阿布扎比大奖赛前聚会参加年度赛季结束晚宴时，他将承担所有费用</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/036/636.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 3 日消息，华为智能汽车解决方案 BU 官方微博今日宣布，第二届华为干昆智驾公开赛圆满落幕。华为官方还公布数据：本届赛事有近 19 万用户参与，集结了 10464 支队伍同行，累计行驶里程突破 8808 万公里，足迹踏遍全国 367 座城市。参考IT之家此前报道，本届赛事设置八大赛道，涵盖通勤领航、乡道漫游、城区微循环、高速领航、车位到车位泊车、安全挑战、UGC 内容创作以及组队同行，覆盖了从城市通勤到长途出行、从道路行驶到停车泊车的多种真实用车场景。赛事期间，系统会自动记录辅助驾驶里程、辅助泊车次数、游历城市数量以及打卡天数等数据。其中，打卡达人赛道要求用户当日辅助驾驶里程达到 30 公里，即可计为一次有效打卡，累计完成 3 次、7 次、14 次打卡，还可获得对应积分奖" data-title="第二届华为干昆智驾公开赛官宣落幕，累计行驶里程突破 8808 万公里" data-date="12-03 22:51" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-03 22:51</span>
          <span class="news-item-title">第二届华为干昆智驾公开赛官宣落幕，累计行驶里程突破 8808 万公里</span>
          <span class="news-value-point">💡 IT之家 12 月 3 日消息，华为智能汽车解决方案 BU 官方微博今日宣布，第二届华为干昆智驾公开赛圆满落幕</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/02/us/politics/nidal-hasan-execution-death-sentence.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="上诉法院推翻了下级法院关于推迟处决前少校尼达尔·马利克·哈桑的裁决。他的律师已就最新裁决向最高法院提起上诉。" data-title="Fort Hood Shooter Nidal Hasan Set to Be Executed Saturday by Firing Squad" data-date="12-03 22:43" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-03 22:43</span>
          <span class="news-item-title">福特胡德枪击案凶手尼达尔·哈桑将于周六被行刑队处决</span>
          <span class="news-item-title-en">Fort Hood Shooter Nidal Hasan Set to Be Executed Saturday by Firing Squad</span>
          <span class="news-value-point">💡 上诉法院推翻了下级法院关于推迟处决前少校尼达尔·马利克·哈桑的裁决</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/036/634.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 3 日消息，日本宇宙航空研究开发机构（JAXA）已将艾普斯龙 7 号机（Epsilon F7，Epsilon-S 运载火箭验证机）的首飞窗口期定于北京时间 2027 年 2 月 1 日 11:30 至 16:00，备用窗口期为 2 月 2 日至 3 月 31 日。根据 JAXA 公告，此次任务将在日本鹿儿岛县内之浦宇宙空间观测所实施，主要用于验证 Epsilon-S Block 1 构型的飞行性能，并搭载验证载荷开展相关测试。此次任务将搭载一枚验证载荷，JAXA 计划借此确认 Epsilon-S 将卫星送入太阳同步轨道的能力。根据该机构公布的发射计划，验证载荷为球形结构，直径约 2 米，重量约 400 千克；卫星入轨后，还将利用卫星激光测距（SLR）技术检查轨道精度。JA" data-title="日本 Epsilon-S 固体运载火箭定档 2027 年 2 月 1 日首飞：两次试验异常后，改用成熟二级发动机" data-date="12-03 22:33" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-03 22:33</span>
          <span class="news-item-title">日本 Epsilon-S 固体运载火箭定档 2027 年 2 月 1 日首飞：两次试验异常后，改用成熟二级发动机</span>
          <span class="news-value-point">💡 IT之家 12 月 3 日消息，日本宇宙航空研究开发机构（JAXA）已将艾普斯龙 7 号机（Epsilon F7，Epsilon-S 运载火箭验…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/036/633.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 3 日消息，华为鸿蒙 HarmonyOS 7.0.0.130 版本已于昨日开启陆续推送，首批适配机型覆盖 Mate 80 系列、Pura X Max、MatePad Mini 等。▲ IT之家开箱：华为 Mate 80 Pro Max 风驰版图赏IT之家在实测过程中发现，新版本悄悄给相册加了一把锁 —— 新增使用生物识别或密码查看“最近删除”相册功能。其中，生物识别包括人脸或指纹。从多名用户反馈来看，在更新“130”版本后，设备会自动开启该功能。如需关闭，可以在相册设置中找到“使用生物识别或密码”功能开关。关闭功能后，再点击“最近删除”便可直接进入（关闭该功能会进行一次生物识别，开启该功能则无需该操作）。关于鸿蒙 HarmonyOS 7.0.0.130 版本的更多“隐藏”" data-title="华为鸿蒙 HarmonyOS 7 悄悄给相册加了把锁，新增使用生物识别或密码查看“最近删除”功能" data-date="12-03 22:32" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-03 22:32</span>
          <span class="news-item-title">华为鸿蒙 HarmonyOS 7 悄悄给相册加了把锁，新增使用生物识别或密码查看“最近删除”功能</span>
          <span class="news-value-point">💡 IT之家 12 月 3 日消息，华为鸿蒙 HarmonyOS 7.0.0.130 版本已于昨日开启陆续推送，首批适配机型覆盖 Mate 80 系…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-03/10742368.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网银川12月3日电 (记者 李佩珊)12月3日，以“听见黄河·诗韵兴庆”为主题的2026年兴庆区黄河诗会收官专场演出在宁夏银川市实验中学举办。活动将浓郁的黄河文化氛围搬进校园，以沉浸式文艺演绎打造“行走的思政课”，为系列诗会活动画上圆满句号。" data-title="银川兴庆黄河诗会收官 诗歌进校园上活思政课" data-date="12-03 22:32" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-03 22:32</span>
          <span class="news-item-title">银川兴庆黄河诗会收官 诗歌进校园上活思政课</span>
          <span class="news-value-point">💡 中新网银川12月3日电 (记者 李佩珊)12月3日，以“听见黄河·诗韵兴庆”为主题的2026年兴庆区黄河诗会收官专场演出在宁夏银川市实验中学举办</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/tech/1048236/backbone-pc-remote-play-streaming-apple-tv-roku-hands-on" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Backbone 的手机夹式控制器非常出色，其移动应用程序长期以来一直是随时随地畅玩主机游戏的便捷方式。现在，Backbone正在将PC游戏串流添加到菜单中——即使您没有该公司的控制器，也可以免费使用。" data-title="Backbone made a free PC game streaming app for phones and TVs, and it rules" data-date="12-03 22:30" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-03 22:30</span>
          <span class="news-item-title">Backbone推出了一款适用于手机和电视的免费PC游戏流媒体应用程序，非常棒</span>
          <span class="news-item-title-en">Backbone made a free PC game streaming app for phones and TVs, and it rules</span>
          <span class="news-value-point">💡 Backbone 的手机夹式控制器非常出色，其移动应用程序长期以来一直是随时随地畅玩主机游戏的便捷方式</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/tech/1048953/backbone-neo-playstation-mobile-controller-ios-android-pc-streaming" target="_blank" rel="noopener" data-cat="zonghe" data-summary="四年前，Backbone首次推出其夹式智能手机手柄的PlayStation版本时，该公司决定采用通常在Xbox和Switch手柄上常见的不对称摇杆布局，这让一些索尼粉丝感到困惑。" data-title="Backbone’s PlayStation-friendly mobile controller now looks more like a DualShock" data-date="12-03 22:30" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-03 22:30</span>
          <span class="news-item-title">Backbone的PlayStation兼容型移动游戏手柄现在看起来更像DualShock</span>
          <span class="news-item-title-en">Backbone’s PlayStation-friendly mobile controller now looks more like a DualShock</span>
          <span class="news-value-point">💡 四年前，Backbone首次推出其夹式智能手机手柄的PlayStation版本时，该公司决定采用通常在Xbox和Switch手柄上常见的不对称摇…</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-03 23:10（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
