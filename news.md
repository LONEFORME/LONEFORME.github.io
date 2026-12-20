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
      <span>2026-12-21 01:25 抓取更新</span>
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
        <span class="channel-count">56</span>
      </button>
      <button class="channel-btn" onclick="filterNewsChannel('shizheng', this)">
        <span>🏛️ 时政与国际</span>
        <span class="channel-count">15</span>
      </button>
      <button class="channel-btn" onclick="filterNewsChannel('keji', this)">
        <span>🤖 AI模型 & 芯片算力</span>
        <span class="channel-count">11</span>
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
  <div class="ov-item"><span class="ov-num">56</span><span class="ov-label">今日动态</span></div>
  <div class="ov-item"><span class="ov-num">8</span><span class="ov-label">独立信源</span></div>
  <div class="ov-item"><span class="ov-num">4</span><span class="ov-label">覆盖频道</span></div>
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">天空体育×13 · 中国新闻网×12</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.nytimes.com/2026/12/20/us/politics/huntington-beach-maga.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="加利福尼亚州亨廷顿海滩长期以来一直是自由派占多数的州内一个保守派飞地，忠于特朗普总统的共和党人在这里的市议会中保持了控制权。他们注意到周围民主党席卷性的胜利，因此承诺以更加和谐的方式进行治理。" data-title="The MAGA Bubble on the Beach, Where Trumpism Lives On" data-date="12-21 01:23" data-source="纽约时报">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
        <span class="hero-featured-date">🕒 12-21 01:23</span>
      </div>
      <h2 class="hero-featured-title">海滩上的“让美国再次伟大”泡沫，特朗普主义的栖身之地</h2>
      <div class="hero-featured-title-en">The MAGA Bubble on the Beach, Where Trumpism Lives On</div>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.tomshardware.com/tech-industry/policy/us-blacklists-three-nvidia-backed-japanese-ai-firms-for-chip-smuggling-adds-them-to-entity-list-move-comes-amid-scrutiny-of-nvidia-commerce-sec-lutnick-for-chip-smuggling" target="_blank" rel="noopener" data-cat="keji" data-summary="总部位于东京的Ubitus、Visual Technology和NHP Solution被列入出口管制清单，这使得它们难以（如果不是不可能的话）购买性能最强的英伟达芯片。" data-title="US blacklists three Nvidia-backed Japanese AI firms for chip smuggling, adds them to Entity List" data-date="12-21 00:31" data-source="Tom's Hardware">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
      </div>
      <p class="hero-sub-title">美国将三家由英伟达支持的日本人工智能公司列入黑名单，并将其列入实体清单，原因是这些公司涉嫌走私芯片。</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/football/live-blog/11661/13279316/nottingham-forest-transfers-latest-news-rumours-and-gossip-live-updates-goals-and-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Forest latest: Best performance of the season for an hour, says Glasner" data-title="Forest latest: Best performance of the season for an hour, says Glasner" data-date="12-21 01:21" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">诺丁汉森林最新消息：格拉斯纳表示，球队在比赛中有一段时间表现出了本赛季最佳状态</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/cricket/news/12040/13626057/joe-root-warns-england-cant-get-carried-away-after-brilliant-victory-over-south-africa-in-first-test" target="_blank" rel="noopener" data-cat="zonghe" data-summary="英格兰队队长乔·鲁特（Joe Root）在约翰内斯堡以“精彩”的表现赢得对南非的首场板球测试赛胜利后，告诫球队不要“得意忘形”。" data-title="Root: England can&#39;t get carried away after &#39;brilliant&#39; victory" data-date="12-21 01:00" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">鲁特：英格兰队在“精彩”的胜利后不能得意忘形</p>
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
        <a class="news-item" href="https://www.nytimes.com/2026/12/20/us/politics/huntington-beach-maga.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="加利福尼亚州亨廷顿海滩长期以来一直是自由派占多数的州内一个保守派飞地，忠于特朗普总统的共和党人在这里的市议会中保持了控制权。他们注意到周围民主党席卷性的胜利，因此承诺以更加和谐的方式进行治理。" data-title="The MAGA Bubble on the Beach, Where Trumpism Lives On" data-date="12-21 01:23" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-21 01:23</span>
          <span class="news-item-title">海滩上的“让美国再次伟大”泡沫，特朗普主义的栖身之地</span>
          <span class="news-item-title-en">The MAGA Bubble on the Beach, Where Trumpism Lives On</span>
          <span class="news-value-point">💡 加利福尼亚州亨廷顿海滩长期以来一直是自由派占多数的州内一个保守派飞地，忠于特朗普总统的共和党人在这里的市议会中保持了控制权</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/20/us/politics/vance-2028-turning-point-conservatives.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="副总统J·D·万斯出席年度聚会，将人们的目光聚焦于他在考虑是否竞选总统时所面临的一些障碍。" data-title="Vance 2028? At Turning Point Conference, Young Conservatives Aren’t Sold." data-date="12-21 00:57" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-21 00:57</span>
          <span class="news-item-title">万斯2028年？在转折点会议上，年轻的保守派并不买账。</span>
          <span class="news-item-title-en">Vance 2028? At Turning Point Conference, Young Conservatives Aren’t Sold.</span>
          <span class="news-value-point">💡 副总统J·D·万斯出席年度聚会，将人们的目光聚焦于他在考虑是否竞选总统时所面临的一些障碍</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/18/science/science-under-siege-takeaways-trump.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="特朗普总统动摇了美国研究引擎的根基。" data-title="10 Ways Science Is Under Siege" data-date="12-21 00:42" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-21 00:42</span>
          <span class="news-item-title">科学受到围攻的10种方式</span>
          <span class="news-item-title-en">10 Ways Science Is Under Siege</span>
          <span class="news-value-point">💡 特朗普总统动摇了美国研究引擎的根基</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/20/us/politics/senate-sexual-harassment-rule.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="参议院没有禁止其议员与工作人员建立关系的规定，在众议院发生多起骚扰丑闻后，参议院一致批准了这一变更。" data-title="Senators Ban Sexual Relationships With Their Employees" data-date="12-21 00:21" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-21 00:21</span>
          <span class="news-item-title">参议员禁止与下属发生性关系</span>
          <span class="news-item-title-en">Senators Ban Sexual Relationships With Their Employees</span>
          <span class="news-value-point">💡 参议院没有禁止其议员与工作人员建立关系的规定，在众议院发生多起骚扰丑闻后，参议院一致批准了这一变更</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/20/us/politics/college-sports-act-passes-senate.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="参议院通过了该法案，为特朗普总统的签署铺平了道路，旨在遏制立法者所说的大学体育界的混乱。" data-title="Congress Approves Landmark College Sports Bill, Sending It to Trump" data-date="12-20 23:52" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-20 23:52</span>
          <span class="news-item-title">国会批准具有里程碑意义的大学体育法案，并将其提交给特朗普</span>
          <span class="news-item-title-en">Congress Approves Landmark College Sports Bill, Sending It to Trump</span>
          <span class="news-value-point">💡 参议院通过了该法案，为特朗普总统的签署铺平了道路，旨在遏制立法者所说的大学体育界的混乱</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-20/10752135.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社泉州12月20日电 12月20日，中共中央政治局委员、外交部长王毅在福建泉州会见来华出席中国—中亚外长第七次会晤的吉尔吉斯斯坦外长库鲁巴耶夫。" data-title="王毅会见吉尔吉斯斯坦外长库鲁巴耶夫" data-date="12-20 22:59" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-20 22:59</span>
          <span class="news-item-title">王毅会见吉尔吉斯斯坦外长库鲁巴耶夫</span>
          <span class="news-value-point">💡 中新社泉州12月20日电 12月20日，中共中央政治局委员、外交部长王毅在福建泉州会见来华出席中国—中亚外长第七次会晤的吉尔吉斯斯坦外长库鲁巴耶…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-20/10752134.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社泉州12月20日电 12月20日，中共中央政治局委员、外交部长王毅在福建泉州会见来华出席中国—中亚外长第七次会晤的乌兹别克斯坦外长赛义多夫。" data-title="王毅会见乌兹别克斯坦外长赛义多夫" data-date="12-20 22:58" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-20 22:58</span>
          <span class="news-item-title">王毅会见乌兹别克斯坦外长赛义多夫</span>
          <span class="news-value-point">💡 中新社泉州12月20日电 12月20日，中共中央政治局委员、外交部长王毅在福建泉州会见来华出席中国—中亚外长第七次会晤的乌兹别克斯坦外长赛义多夫</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-20/10752136.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社泉州12月20日电 12月20日，中共中央政治局委员、外交部长王毅在福建泉州会见来华出席中国—中亚外长第七次会晤的哈萨克斯坦外长特列乌别尔季。" data-title="王毅会见哈萨克斯坦外长特列乌别尔季" data-date="12-20 22:58" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-20 22:58</span>
          <span class="news-item-title">王毅会见哈萨克斯坦外长特列乌别尔季</span>
          <span class="news-value-point">💡 中新社泉州12月20日电 12月20日，中共中央政治局委员、外交部长王毅在福建泉州会见来华出席中国—中亚外长第七次会晤的哈萨克斯坦外长特列乌别尔…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-20/10752124.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网吉隆坡12月20日电 (记者 刘育英)2026年马来西亚年度汉字20日正式揭晓，“霾”字以24%的得票率从十大候选字中脱颖而出，成为最能代表马来西亚民众过去一年共同记忆与社会关切的年度汉字。" data-title="“霾”字当选2026年马来西亚年度汉字" data-date="12-20 21:35" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-20 21:35</span>
          <span class="news-item-title">“霾”字当选2026年马来西亚年度汉字</span>
          <span class="news-value-point">💡 中新网吉隆坡12月20日电 (记者 刘育英)2026年马来西亚年度汉字20日正式揭晓，“霾”字以24%的得票率从十大候选字中脱颖而出，成为最能代…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-20/10752116.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社西宁12月20日电 (记者 孙睿)中山大学80厘米红外望远镜科研团队20日向中新社记者表示，位于青海冷湖赛什腾山的中山大学80厘米红外望远镜，12月18日收到中法天文卫星发来的伽马暴GRB261218D警报后，15秒内开始获取近红外数据；12月16日，它收到中国天关卫星EP261216a警报后约20秒开始观测。团队分别在近红外J、K波段捕捉到两次伽马暴余辉，验证了望远镜常态化快速响应能力。" data-title="中国红外望远镜半分钟内响应伽马暴 填补北天近红外快速观测空白" data-date="12-20 21:14" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-20 21:14</span>
          <span class="news-item-title">中国红外望远镜半分钟内响应伽马暴 填补北天近红外快速观测空白</span>
          <span class="news-value-point">💡 中新社西宁12月20日电 (记者 孙睿)中山大学80厘米红外望远镜科研团队20日向中新社记者表示，位于青海冷湖赛什腾山的中山大学80厘米红外望远…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/20/us/politics/cancer-research-trump.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="正值重大突破之际，美国国家癌症研究所却陷入了特朗普政府推动的科学经费大整顿的漩涡之中。" data-title="Lost Grants, Changed Rules: Cancer Research Has Been Disrupted Under Trump" data-date="12-20 20:26" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-20 20:26</span>
          <span class="news-item-title">资助金流失，规则变更：特朗普执政期间，癌症研究受到干扰</span>
          <span class="news-item-title-en">Lost Grants, Changed Rules: Cancer Research Has Been Disrupted Under Trump</span>
          <span class="news-value-point">💡 正值重大突破之际，美国国家癌症研究所却陷入了特朗普政府推动的科学经费大整顿的漩涡之中</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-20/10752080.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月20日电 据伊朗媒体当地时间20日报道，伊朗德黑兰省马拉德地区发生两辆汽车爆炸事件，爆炸造成人员伤亡。" data-title="伊朗德黑兰省发生两辆汽车爆炸事件" data-date="12-20 19:54" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-20 19:54</span>
          <span class="news-item-title">伊朗德黑兰省发生两辆汽车爆炸事件</span>
          <span class="news-value-point">💡 中新网12月20日电 据伊朗媒体当地时间20日报道，伊朗德黑兰省马拉德地区发生两辆汽车爆炸事件，爆炸造成人员伤亡</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-20/10752062.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月20日电 据美国有线电视新闻网(CNN)当地时间19日报道，多份情报显示，伊朗可能正在制定计划，考虑使用化学武器、生物武器甚至“脏弹”袭击华盛顿特区的高级官员。" data-title="美媒：美情报评估称伊朗可能策划袭击华盛顿高级官员" data-date="12-20 19:16" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-20 19:16</span>
          <span class="news-item-title">美媒：美情报评估称伊朗可能策划袭击华盛顿高级官员</span>
          <span class="news-value-point">💡 中新网12月20日电 据美国有线电视新闻网(CNN)当地时间19日报道，多份情报显示，伊朗可能正在制定计划，考虑使用化学武器、生物武器甚至“脏弹…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-20/10751927.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月20日电 综合消息：以色列中部城市特拉维夫当地时间19日晚爆发大规模反对新政府的示威活动，造成43名以色列警察受伤，另有45名抗议者被捕。" data-title="以色列特拉维夫爆发反新政府示威：43名警察受伤45人被捕" data-date="12-20 15:08" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-20 15:08</span>
          <span class="news-item-title">以色列特拉维夫爆发反新政府示威：43名警察受伤45人被捕</span>
          <span class="news-value-point">💡 中新社北京12月20日电 综合消息：以色列中部城市特拉维夫当地时间19日晚爆发大规模反对新政府的示威活动，造成43名以色列警察受伤，另有45名抗…</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/c8r4g445ypn6o/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="shizheng" data-summary="前总理内塔尼亚胡（Benjamin Netanyahu）呼吁示威后，数以千计民众走上特拉维夫（Tel Aviv）街头。" data-title="以色列反政府示威演变成暴力冲突  数十人受伤" data-date="12-20 14:01" data-source="BBC">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-20 14:01</span>
          <span class="news-item-title">以色列反政府示威演变成暴力冲突  数十人受伤</span>
          <span class="news-value-point">💡 前总理内塔尼亚胡（Benjamin Netanyahu）呼吁示威后，数以千计民众走上特拉维夫（Tel Aviv）街头</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">11 条</span>
    </div>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/policy/us-blacklists-three-nvidia-backed-japanese-ai-firms-for-chip-smuggling-adds-them-to-entity-list-move-comes-amid-scrutiny-of-nvidia-commerce-sec-lutnick-for-chip-smuggling" target="_blank" rel="noopener" data-cat="keji" data-summary="总部位于东京的Ubitus、Visual Technology和NHP Solution被列入出口管制清单，这使得它们难以（如果不是不可能的话）购买性能最强的英伟达芯片。" data-title="US blacklists three Nvidia-backed Japanese AI firms for chip smuggling, adds them to Entity List" data-date="12-21 00:31" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-21 00:31</span>
          <span class="news-item-title">美国将三家由英伟达支持的日本人工智能公司列入黑名单，并将其列入实体清单，原因是这些公司涉嫌走私芯片。</span>
          <span class="news-item-title-en">US blacklists three Nvidia-backed Japanese AI firms for chip smuggling, adds them to Entity List</span>
          <span class="news-value-point">💡 总部位于东京的Ubitus、Visual Technology和NHP Solution被列入出口管制清单，这使得它们难以（如果不是不可能的话）…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/software/get-70-percent-off-meshy-7-5-create-detailed-3d-game-models-that-go-easy-on-your-gpu" target="_blank" rel="noopener" data-cat="keji" data-summary="以七折优惠试用Meshy 7.5，这是Meshy最新的AI 3D模型生成器。使用Tom&#39;s Hardware专属优惠码，新客户首月仅需支付6美元。" data-title="Get 70% off Meshy 7.5 — create detailed 3D game models that go easy on your GPU" data-date="12-21 00:15" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-21 00:15</span>
          <span class="news-item-title">享受 Meshy 7.5 七折优惠——轻松创建对 GPU 友好的精细 3D 游戏模型</span>
          <span class="news-item-title-en">Get 70% off Meshy 7.5 — create detailed 3D game models that go easy on your GPU</span>
          <span class="news-value-point">💡 以七折优惠试用Meshy 7.5，这是Meshy最新的AI 3D模型生成器</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/20/a16zs-martin-casado-has-been-so-successful-in-ai-hes-building-his-own-westworld/" target="_blank" rel="noopener" data-cat="keji" data-summary="Martin Casado 对人工智能的投入可谓倾其所有，他正在打造一个灵感源自《西部世界》的持久性世界，并将自己的房子交给 Grokbot，让它打造一个“怪咖科学”之家。" data-title="a16z’s Martin Casado has been so successful in AI, he’s building his own Westworld" data-date="12-21 00:10" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-21 00:10</span>
          <span class="news-item-title">a16z的Martin Casado在人工智能领域取得了巨大成功，他正在打造自己的“西部世界”</span>
          <span class="news-item-title-en">a16z’s Martin Casado has been so successful in AI, he’s building his own Westworld</span>
          <span class="news-value-point">💡 Martin Casado 对人工智能的投入可谓倾其所有，他正在打造一个灵感源自《西部世界》的持久性世界，并将自己的房子交给 Grokbot，让…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/eff-blocks-google-search-ai-overviews-with-an-open-source-human-made-browser-extension-just-the-links-runs-in-all-major-browsers-and-doesnt-ruin-the-search-results" target="_blank" rel="noopener" data-cat="keji" data-summary="Just the Links现已适用于所有主流浏览器，它可以屏蔽来自Google搜索和Bing的AI概览，同时不会破坏有用的生活质量功能，也不会影响搜索结果的质量。EFF希望其浏览器扩展程序能够鼓励Go" data-title="EFF blocks Google Search AI overviews with an open-source, human-made browser extension" data-date="12-20 23:45" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-20 23:45</span>
          <span class="news-item-title">EFF 使用一款开源的人工浏览器扩展程序屏蔽了 Google 搜索 AI 概览</span>
          <span class="news-item-title-en">EFF blocks Google Search AI overviews with an open-source, human-made browser extension</span>
          <span class="news-value-point">💡 Just the Links现已适用于所有主流浏览器，它可以屏蔽来自Google搜索和Bing的AI概览，同时不会破坏有用的生活质量功能，也不会…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/service-providers/streaming/intel-backed-open-source-av2-encoder-is-now-available-for-testing-aomedia-claims-av2-is-typically-30-percent-more-efficient-than-av1" target="_blank" rel="noopener" data-cat="keji" data-summary="SVT-AV2 已发布，潜在采用者现在可以评估 AV2 编码器的可行性。" data-title="Intel-backed open-source AV2 encoder is now available for testing" data-date="12-20 23:28" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-20 23:28</span>
          <span class="news-item-title">英特尔支持的开源 AV2 编码器现已可供测试</span>
          <span class="news-item-title-en">Intel-backed open-source AV2 encoder is now available for testing</span>
          <span class="news-value-point">💡 SVT-AV2 已发布，潜在采用者现在可以评估 AV2 编码器的可行性</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/researchers-develop-energy-efficient-llm-that-cuts-energy-use-96-percent-and-uses-only-2-5-watts-to-produce-100-words-per-second-approach-ditches-matrix-multiplication-for-simpler-arithmetic-without-ai-gpus" target="_blank" rel="noopener" data-cat="keji" data-summary="该团队将矩阵乘法从 LLM 处理中移除，并用更基本的算术运算取而代之，以降低 AI 推理的功耗和内存需求。" data-title="Researchers develop an energy-efficient LLM that cuts energy use 96% and uses only2.5 watts to produce 100 words per second" data-date="12-20 23:10" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-20 23:10</span>
          <span class="news-item-title">研究人员开发出一种节能型大语言模型（LLM），可将能耗降低96%，仅需2.5瓦的功率即可每秒生成100个单词。</span>
          <span class="news-item-title-en">Researchers develop an energy-efficient LLM that cuts energy use 96% and uses only2.5 watts to produce 100 words per second</span>
          <span class="news-value-point">💡 该团队将矩阵乘法从 LLM 处理中移除，并用更基本的算术运算取而代之，以降低 AI 推理的功耗和内存需求</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/044/839.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 20 日消息，台电（Teclast）现已在海外市场推出 N35 迷你主机，该产品定位入门级，搭载 AMD 四核处理器，提供两个 M.2 插槽。IT之家注意到，这款迷你主机采用锐龙 5 3501U 处理器，采用较为老旧的 Zen+ 架构，带有 Radeon RX Vega 8 集成显卡，满足网页浏览、轻度办公等需求。并具备两个 DDR4 SO-DIMM 插槽，最多可安装 32GB 内存。同时，该迷你主机配备两个 M.2 插槽，不过第二个的规格是 M.2 2242 SATA。机器提供 USB Type-A 3.2 Gen 2、USB Type-A 2.0、HDMI、RJ45、全功能 USB Type-C 等接口，并支持 Wi-Fi 5 和蓝牙 4.2，台电暂未公布该产品的具体" data-title="台电推出 N35 迷你主机，锐龙 5 3501U 处理器" data-date="12-20 23:08" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-20 23:08</span>
          <span class="news-item-title">台电推出 N35 迷你主机，锐龙 5 3501U 处理器</span>
          <span class="news-value-point">💡 IT之家 12 月 20 日消息，台电（Teclast）现已在海外市场推出 N35 迷你主机，该产品定位入门级，搭载 AMD 四核处理器，提供两…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/044/836.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 20 日消息，英伟达官方 X 平台账号“NVIDIA AI”今日发文称：“试图限制研究让我们感到困惑”，并配上公司 CEO 黄仁勋此前的受访视频。黄仁勋在视频中表示：“我们希望 AI 能够传播到每一个行业、每一个国家，惠及每一位研究人员和学生。如果所有技术都是闭源的，那么开展研究会变得非常困难，在此基础上进行创新也同样困难。对于许多行业而言，开源是参与 AI 革命的必要条件。”特斯拉 CEO 埃隆 · 马斯克在该帖下方留言表示赞同，称“说得有道理”。据IT之家了解，这段视频是黄仁勋今年 3 月出席《Lex Fridman》视频博客的切片。黄仁勋当时还表示，一方面，业界需要将世界一流的 AI 模型作为专有产品推出；另一方面也需要将 AI 技术广泛普及。当地时间周五，Anth" data-title="Anthropic 宣布限制 AI 研究后，英伟达官号发文称“试图限制研究让我们感到困惑”" data-date="12-20 22:45" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-20 22:45</span>
          <span class="news-item-title">Anthropic 宣布限制 AI 研究后，英伟达官号发文称“试图限制研究让我们感到困惑”</span>
          <span class="news-value-point">💡 IT之家 12 月 20 日消息，英伟达官方 X 平台账号“NVIDIA AI”今日发文称：“试图限制研究让我们感到困惑”，并配上公司 CEO …</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/044/835.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 20 日消息，据新华社报道，12 月 19 日在 2026 北京人形全球生态伙伴大会上，北京人形机器人创新中心有限公司 CTO 唐剑介绍，北京人形中试验证平台已实现“机器人造机器人”。据悉，该平台在国内率先落地“机器人智造机器人”产线，完成头部轴承压装、芯片安装、航插头装配等 7 项核心工艺的自主精密作业。唐剑介绍，不同于传统工业机器人依赖固定工装的单一工序模式，该方案具备跨任务泛化与自进化能力，可灵活适配不同装配需求，保障量产本体的精度一致性，并为高端制造领域的柔性精密装配提供可复制的范式。IT之家查询获悉，北京人形机器人创新中心中试验证平台今年 1 月 29 日在北京亦庄启动，占地 9,700 平方米，配备 500 台套试制生产与测试设备，具备年产能 5,000 台套" data-title="7 项核心工艺：北京人形中试验证平台实现“机器人造机器人”" data-date="12-20 22:24" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-20 22:24</span>
          <span class="news-item-title">7 项核心工艺：北京人形中试验证平台实现“机器人造机器人”</span>
          <span class="news-value-point">💡 IT之家 12 月 20 日消息，据新华社报道，12 月 19 日在 2026 北京人形全球生态伙伴大会上，北京人形机器人创新中心有限公司 CT…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/ai-artificial-intelligence/1059950/openai-solves-another-millennium-prize-mathematics-problem" target="_blank" rel="noopener" data-cat="keji" data-summary="OpenAI表示，它已经解决了数学中最棘手的未决问题之一，克服了数十年来让世界上一些最优秀的数学家都束手无策的难题。如果得到证实，这将成为一系列不断增加的突破性人工智能成就之一。" data-title="OpenAI claims to have solved another prestigious Millennium Prize problem in mathematics" data-date="12-20 19:59" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-20 19:59</span>
          <span class="news-item-title">OpenAI声称已解决了数学领域的另一项著名千禧年大奖难题</span>
          <span class="news-item-title-en">OpenAI claims to have solved another prestigious Millennium Prize problem in mathematics</span>
          <span class="news-value-point">💡 OpenAI表示，它已经解决了数学中最棘手的未决问题之一，克服了数十年来让世界上一些最优秀的数学家都束手无策的难题</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/19/is-anthropic-restricting-ai-research-for-safety-or-to-kneecap-its-competitors/" target="_blank" rel="noopener" data-cat="keji" data-summary="Anthropic表示：“我们预计这种做法不会受欢迎。”" data-title="Is Anthropic restricting AI research for safety — or to ‘kneecap’ its competitors?" data-date="12-20 04:05" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-20 04:05</span>
          <span class="news-item-title">Anthropic 是为了安全而限制人工智能研究，还是为了“削弱”竞争对手？</span>
          <span class="news-item-title-en">Is Anthropic restricting AI research for safety — or to ‘kneecap’ its competitors?</span>
          <span class="news-value-point">💡 Anthropic表示：“我们预计这种做法不会受欢迎</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13279316/nottingham-forest-transfers-latest-news-rumours-and-gossip-live-updates-goals-and-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Forest latest: Best performance of the season for an hour, says Glasner" data-title="Forest latest: Best performance of the season for an hour, says Glasner" data-date="12-21 01:21" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-21 01:21</span>
          <span class="news-item-title">诺丁汉森林最新消息：格拉斯纳表示，球队在比赛中有一段时间表现出了本赛季最佳状态</span>
          <span class="news-item-title-en">Forest latest: Best performance of the season for an hour, says Glasner</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13279317/ipswich-transfers-latest-news-rumours-and-gossip-live-updates-goals-and-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Ipswich latest: &#39;There&#39;ll be questions around my future&#39;" data-title="Ipswich latest: &#39;There&#39;ll be questions around my future&#39;" data-date="12-21 01:11" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-21 01:11</span>
          <span class="news-item-title">伊普斯维奇最新消息：“我的未来会受到质疑”</span>
          <span class="news-item-title-en">Ipswich latest: 'There'll be questions around my future'</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/watch/video/13626180/nottingham-forest-2-1-everton-premier-league-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="免费观看：诺丁汉森林队在英超联赛中对阵埃弗顿队的精彩集锦。" data-title="Forest survive nervy finish to secure win against Everton" data-date="12-21 00:19" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-21 00:19</span>
          <span class="news-item-title">诺丁汉森林在紧张的收官阶段挺住压力，锁定对阵埃弗顿的胜利</span>
          <span class="news-item-title-en">Forest survive nervy finish to secure win against Everton</span>
          <span class="news-value-point">💡 免费观看：诺丁汉森林队在英超联赛中对阵埃弗顿队的精彩集锦</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/watch/video/13626177/sunderland-2-2-crystal-palace-premier-league-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="免费观看：桑德兰队在英超联赛中对阵水晶宫队的精彩集锦。" data-title="Late SCENES! Last-gasp equaliser earns Sunderland point vs Palace" data-date="12-21 00:16" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-21 00:16</span>
          <span class="news-item-title">戏剧性一幕！桑德兰在最后时刻扳平比分，从水晶宫队身上拿到一分</span>
          <span class="news-item-title-en">Late SCENES! Last-gasp equaliser earns Sunderland point vs Palace</span>
          <span class="news-value-point">💡 免费观看：桑德兰队在英超联赛中对阵水晶宫队的精彩集锦</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/brighton-and-hove-albion-vs-ipswich-town/report/559597" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="布莱顿在阿梅克斯球场以 4-0 的大比分获胜，加大了对伊普斯维奇主教练加里·奥尼尔的压力。" data-title="Brighton thrash Ipswich to increase pressure on O&#39;Neil" data-date="12-21 00:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-21 00:00</span>
          <span class="news-item-title">布莱顿大胜伊普斯维奇，给奥尼尔施加更大压力</span>
          <span class="news-item-title-en">Brighton thrash Ipswich to increase pressure on O'Neil</span>
          <span class="news-value-point">💡 布莱顿在阿梅克斯球场以 4-0 的大比分获胜，加大了对伊普斯维奇主教练加里·奥尼尔的压力</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/sunderland-vs-crystal-palace/report/559603" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="水晶宫再次未能守住2-0的领先优势，凯文·丹索为桑德兰队打入绝平头球。" data-title="Sunderland snatch late point as Palace sacrifice another lead" data-date="12-21 00:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-21 00:00</span>
          <span class="news-item-title">水晶宫再次痛失领先优势，桑德兰在补时阶段扳平比分</span>
          <span class="news-item-title-en">Sunderland snatch late point as Palace sacrifice another lead</span>
          <span class="news-value-point">💡 水晶宫再次未能守住2-0的领先优势，凯文·丹索为桑德兰队打入绝平头球</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/nottingham-forest-vs-everton/report/559602" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="诺丁汉森林队在城市球场以 2-1 战胜埃弗顿队，在英超积分榜上超越对手。" data-title="Forest win to leapfrog Everton despite late scares" data-date="12-21 00:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-21 00:00</span>
          <span class="news-item-title">尽管在比赛后期遭遇险情，森林队仍凭借胜利超越埃弗顿</span>
          <span class="news-item-title-en">Forest win to leapfrog Everton despite late scares</span>
          <span class="news-value-point">💡 诺丁汉森林队在城市球场以 2-1 战胜埃弗顿队，在英超积分榜上超越对手</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/arsenal-vs-manchester-united/live/559594" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Fernandes&#39; penalty gives Man Utd lifeline at Arsenal LIVE! &amp; highlights" data-title="Fernandes&#39; penalty gives Man Utd lifeline at Arsenal LIVE! &amp; highlights" data-date="12-20 22:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-20 22:30</span>
          <span class="news-item-title">费尔南德斯的点球为曼联续命，阿森纳对阵曼联直播！和精彩集锦</span>
          <span class="news-item-title-en">Fernandes' penalty gives Man Utd lifeline at Arsenal LIVE! & highlights</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13625687/xxxx-premier-league-hits-and-misses" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Gakpo shows why Spurs wanted him; Donnarumma proves a problem for Man City" data-title="Gakpo shows why Spurs wanted him; Donnarumma proves a problem for Man City" data-date="12-20 04:20" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-20 04:20</span>
          <span class="news-item-title">加克波展现出热刺看中他的原因；多纳鲁马对曼城构成威胁</span>
          <span class="news-item-title-en">Gakpo shows why Spurs wanted him; Donnarumma proves a problem for Man City</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/videos/cx8dvllr906vo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在一场激烈争夺的比赛中，科迪·加克波梅开二度，帮助利物浦以 2-1 战胜托特纳姆热刺，升至英超联赛第三名。" data-title="Gakpo nets twice as Liverpool beat Spurs to keep pressure on top two" data-date="12-20 04:17" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-20 04:17</span>
          <span class="news-item-title">加克波梅开二度，利物浦击败热刺，继续对前两名施加压力</span>
          <span class="news-item-title-en">Gakpo nets twice as Liverpool beat Spurs to keep pressure on top two</span>
          <span class="news-value-point">💡 在一场激烈争夺的比赛中，科迪·加克波梅开二度，帮助利物浦以 2-1 战胜托特纳姆热刺，升至英超联赛第三名</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/videos/cmy8611vnp78o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="替补球员坂本达裕在第 89 分钟扳平比分，帮助考文垂城在客场以 1-1 战平伯恩茅斯，而马尔科·罗斯的球队在所有赛事中已六场不胜。" data-title="Coventry earn late point to extend Bournemouth&#39;s winless run" data-date="12-20 04:00" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-20 04:00</span>
          <span class="news-item-title">考文垂在比赛尾声阶段扳平比分，使伯恩茅斯的无胜纪录延续</span>
          <span class="news-item-title-en">Coventry earn late point to extend Bournemouth's winless run</span>
          <span class="news-value-point">💡 替补球员坂本达裕在第 89 分钟扳平比分，帮助考文垂城在客场以 1-1 战平伯恩茅斯，而马尔科·罗斯的球队在所有赛事中已六场不胜</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/videos/cw7v2vjddpv5o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在英超联赛中，哈维·巴恩斯梅开二度，纽卡斯尔联队在落后情况下逆转，在Gtech社区体育场以4-1击败了10人应战的布伦特福德队。" data-title="Barnes scores twice as Newcastle come back to thrash Brentford" data-date="12-20 04:00" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-20 04:00</span>
          <span class="news-item-title">巴恩斯梅开二度，纽卡斯尔队上演逆转，大胜布伦特福德队</span>
          <span class="news-item-title-en">Barnes scores twice as Newcastle come back to thrash Brentford</span>
          <span class="news-value-point">💡 在英超联赛中，哈维·巴恩斯梅开二度，纽卡斯尔联队在落后情况下逆转，在Gtech社区体育场以4-1击败了10人应战的布伦特福德队</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/videos/cmq5v990lle9o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="多米尼克·卡尔弗特-勒温梅开二度，利兹联在埃兰路球场以3-0击败10人应战的富勒姆，升至英超积分榜第五位。" data-title="Calvert-Lewin at the double as Leeds see off 10-man Fulham" data-date="12-20 04:00" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-20 04:00</span>
          <span class="news-item-title">卡尔弗特-勒温梅开二度，利兹联击败10人富勒姆</span>
          <span class="news-item-title-en">Calvert-Lewin at the double as Leeds see off 10-man Fulham</span>
          <span class="news-value-point">💡 多米尼克·卡尔弗特-勒温梅开二度，利兹联在埃兰路球场以3-0击败10人应战的富勒姆，升至英超积分榜第五位</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/videos/ck868ee7wx5no?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="埃尔林·哈兰德在上半场和下半场各进一球，帮助曼城在伊蒂哈德球场以 2-1 战胜赫尔城，这是他们在两个月内的第二场英超胜利，使他们与榜首的卫冕冠军阿森纳的积分差距缩小到 3 分。" data-title="Haaland scores twice as Man City beat Hull to keep pressure on Arsenal" data-date="12-20 04:00" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-20 04:00</span>
          <span class="news-item-title">哈兰德梅开二度，曼城击败赫尔城，继续向阿森纳施压</span>
          <span class="news-item-title-en">Haaland scores twice as Man City beat Hull to keep pressure on Arsenal</span>
          <span class="news-value-point">💡 埃尔林·哈兰德在上半场和下半场各进一球，帮助曼城在伊蒂哈德球场以 2-1 战胜赫尔城，这是他们在两个月内的第二场英超胜利，使他们与榜首的卫冕冠军…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/liverpool-vs-tottenham-hotspur/report/559600" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="科迪·加克波梅入两球，帮助利物浦在安菲尔德球场以 2-1 战胜托特纳姆热刺，升至英超联赛第三名。" data-title="Gakpo hits double to haunt Spurs again as Liverpool go third" data-date="12-20 03:25" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-20 03:25</span>
          <span class="news-item-title">加克波梅开二度再次让热刺心有余悸，利物浦升至第三名</span>
          <span class="news-item-title-en">Gakpo hits double to haunt Spurs again as Liverpool go third</span>
          <span class="news-value-point">💡 科迪·加克波梅入两球，帮助利物浦在安菲尔德球场以 2-1 战胜托特纳姆热刺，升至英超联赛第三名</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.skysports.com/cricket/news/12040/13626057/joe-root-warns-england-cant-get-carried-away-after-brilliant-victory-over-south-africa-in-first-test" target="_blank" rel="noopener" data-cat="zonghe" data-summary="英格兰队队长乔·鲁特（Joe Root）在约翰内斯堡以“精彩”的表现赢得对南非的首场板球测试赛胜利后，告诫球队不要“得意忘形”。" data-title="Root: England can&#39;t get carried away after &#39;brilliant&#39; victory" data-date="12-21 01:00" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-21 01:00</span>
          <span class="news-item-title">鲁特：英格兰队在“精彩”的胜利后不能得意忘形</span>
          <span class="news-item-title-en">Root: England can't get carried away after 'brilliant' victory</span>
          <span class="news-value-point">💡 英格兰队队长乔·鲁特（Joe Root）在约翰内斯堡以“精彩”的表现赢得对南非的首场板球测试赛胜利后，告诫球队不要“得意忘形”</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/cricket/news/12040/13626140/england-thump-south-africa-nasser-hussain-michael-atherton-and-james-anderson-assess-one-of-best-overseas-wins" target="_blank" rel="noopener" data-cat="zonghe" data-summary="斯蒂芬·弗莱明（Stephen Fleming）担任英格兰板球队教练的开局再好不过了——以218分的优势击败了世界排名第一的南非队。" data-title="&#39;Seriously professional England earn one of best overseas wins&#39;" data-date="12-21 00:30" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-21 00:30</span>
          <span class="news-item-title">“表现极为专业的英格兰队取得了海外最佳胜利之一”</span>
          <span class="news-item-title-en">'Seriously professional England earn one of best overseas wins'</span>
          <span class="news-value-point">💡 斯蒂芬·弗莱明（Stephen Fleming）担任英格兰板球队教练的开局再好不过了——以218分的优势击败了世界排名第一的南非队</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/power-supplies/new-pc-power-supplies-include-a-built-in-battery-to-keep-your-pc-running-during-outages-and-blackouts-65w-usb-pd-port-keeps-your-display-on-during-blackouts-batteries-can-keep-a-550w-system-running-an-extra-10-minutes-after-the-lights-go-out" target="_blank" rel="noopener" data-cat="zonghe" data-summary="台湾电源专家FSP推出了一系列全新的EnerXCube PC电源，该电源采用内置LiFePO4备用电池，旨在让您的台式机在停电或断电后仍能继续运行。" data-title="New PC power supplies include a built-in battery to keep your PC running during outages and blackouts" data-date="12-21 00:25" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-21 00:25</span>
          <span class="news-item-title">新款电脑电源配备内置电池，可在停电和断电期间保持电脑运行</span>
          <span class="news-item-title-en">New PC power supplies include a built-in battery to keep your PC running during outages and blackouts</span>
          <span class="news-value-point">💡 台湾电源专家FSP推出了一系列全新的EnerXCube PC电源，该电源采用内置LiFePO4备用电池，旨在让您的台式机在停电或断电后仍能继续运…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/20/us/politics/senate-defense-bill-fisa-iran.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="《国防授权法案》的僵局有可能终结国会两党在年度立法方面长达60多年的合作。" data-title="Senate Blocks $1.15 Trillion Defense Bill, Threatening to End Six" data-date="12-21 00:23" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-21 00:23</span>
          <span class="news-item-title">参议院否决1.15万亿美元的国防法案，威胁终止六项</span>
          <span class="news-item-title-en">Senate Blocks $1.15 Trillion Defense Bill, Threatening to End Six</span>
          <span class="news-value-point">💡 《国防授权法案》的僵局有可能终结国会两党在年度立法方面长达60多年的合作</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/044/841.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 21 日消息，Epic 今日送出的游戏是《Graveyard Keeper》，限免截至 12 月 22 日 0:00。领取链接：《Graveyard Keeper》建造并经营一座中世纪墓园，直面道德困境，做出值得商榷的决定。欢迎来到《Graveyard Keeper》，一款堪称年度最不尊重史实的中世纪墓园模拟游戏。IT之家附《Graveyard Keeper》游戏简介：《Graveyard Keeper》是有史以来最不正经的中世纪墓地经营模拟游戏。建造和经营自己的墓地，并扩张到其他风险项目，同时寻找削减成本的捷径。使用你可以找到的所有资源。毕竟，这个游戏的主题是资本精神，还有竭尽全力地经营蒸蒸日上的业务。这也是个爱情故事。在道德窘境中艰难抉择。当你周围到处都散放着丰富的资" data-title="Epic 喜加一：《Graveyard Keeper》游戏免费领取" data-date="12-21 00:05" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-21 00:05</span>
          <span class="news-item-title">Epic 喜加一：《Graveyard Keeper》游戏免费领取</span>
          <span class="news-value-point">💡 IT之家 12 月 21 日消息，Epic 今日送出的游戏是《Graveyard Keeper》，限免截至 12 月 22 日 0:00</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/drones/ukraine-airdrops-explosive-ground-robots-from-aerial-drones-to-blow-up-russian-dugouts-10-month-operation-whale-recaptures-over-300-square-miles-across-a-45-mile-frontline" target="_blank" rel="noopener" data-cat="zonghe" data-summary="在这些部队的帮助下，乌克兰人成功地收复了超过300平方英里的领土。" data-title="Ukraine airdrops explosive ground robots from aerial drones to blow up Russian dugouts" data-date="12-21 00:05" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-21 00:05</span>
          <span class="news-item-title">乌克兰用无人机空投爆炸性地面机器人，以炸毁俄罗斯的掩体</span>
          <span class="news-item-title-en">Ukraine airdrops explosive ground robots from aerial drones to blow up Russian dugouts</span>
          <span class="news-value-point">💡 在这些部队的帮助下，乌克兰人成功地收复了超过300平方英里的领土</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/power-supplies/be-quiet-dark-power-pro-14-io-1600w-power-supply-review" target="_blank" rel="noopener" data-cat="zonghe" data-summary="be quiet! 的旗舰产品回归，搭载 CWT 打造的钛金平台、800W 无风扇窗口以及 IO Center 软件，将风扇和导轨控制移至 Windows。" data-title="be quiet! Dark Power Pro 14 IO 1600W power supply review: Pricey, but reasonable for its class" data-date="12-21 00:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-21 00:00</span>
          <span class="news-item-title">be quiet! Dark Power Pro 14 IO 1600W 电源评测：价格不菲，但同类产品中物有所值</span>
          <span class="news-item-title-en">be quiet! Dark Power Pro 14 IO 1600W power supply review: Pricey, but reasonable for its class</span>
          <span class="news-value-point">💡 be quiet! 的旗舰产品回归，搭载 CWT 打造的钛金平台、800W 无风扇窗口以及 IO Center 软件，将风扇和导轨控制移至 Wi…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-20/10752138.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="记者从会宁“12·14”地震抗震救灾前方指挥部了解到，截至20日18时，会宁5.8级地震震区已设置79个集中安置点，搭建完成2200套板房，入住群众2608人。所建板房可以满足紧急转移人员入住。所有安置点水电暖厕到位，管理到位，物资分发到位，干部包点到位。" data-title="甘肃会宁震区搭建完成2200套板房" data-date="12-20 23:23" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-20 23:23</span>
          <span class="news-item-title">甘肃会宁震区搭建完成2200套板房</span>
          <span class="news-value-point">💡 记者从会宁“12·14”地震抗震救灾前方指挥部了解到，截至20日18时，会宁5.8级地震震区已设置79个集中安置点，搭建完成2200套板房，入住…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/044/840.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 20 日消息，由 Alliance Arts 与 WHO YOU 共同开发的独立游戏《酒鬼女神的酒诡》全球累计销量已突破 300 万份。IT之家注意到，本作开发者 WHO YOU 曾在销量突破 200 万份时表示，这款游戏的故事已经是完整的，他没有发布付费 DLC 的计划。不过免费更新一些额外的内容，或许不会违反他的理念。作为参考，《酒鬼女神的酒诡》推出于 12 月 8 日，Steam 国区售价 15 元。本作融合了俄罗斯轮盘赌、卡牌策略及轻度 Roguelike 元素。玩家需要与一位爱自己爱到想杀死自己的恶魔少女展开生死拼酒对决。在游戏中，玩家需要从酒精度数未知的酒杯中进行选择，并决定自己喝下还是递给对手。随着醉酒程度加深，玩家还可以通过特殊技能和卡牌打破常规规则，例如" data-title="独立游戏《酒鬼女神的酒诡》销量突破 300 万，开发者称没有发布付费 DLC 的计划" data-date="12-20 23:23" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-20 23:23</span>
          <span class="news-item-title">独立游戏《酒鬼女神的酒诡》销量突破 300 万，开发者称没有发布付费 DLC 的计划</span>
          <span class="news-value-point">💡 IT之家 12 月 20 日消息，由 Alliance Arts 与 WHO YOU 共同开发的独立游戏《酒鬼女神的酒诡》全球累计销量已突破 3…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/cricket/news/12040/13626009/england-beat-south-africa-by-218-runs-in-first-test-in-johannesburg-to-take-1-0-lead-in-three-match-series" target="_blank" rel="noopener" data-cat="zonghe" data-summary="英格兰队在约翰内斯堡以218分的巨大优势战胜南非队，在三场系列赛中以1-0领先，并以一场胜利开启了斯蒂芬·弗莱明（Stephen Fleming）担任主教练的时代。" data-title="England claim thumping first Test win over South Africa" data-date="12-20 22:43" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-20 22:43</span>
          <span class="news-item-title">英格兰队大胜南非队，取得首场板球测试赛胜利</span>
          <span class="news-item-title-en">England claim thumping first Test win over South Africa</span>
          <span class="news-value-point">💡 英格兰队在约翰内斯堡以218分的巨大优势战胜南非队，在三场系列赛中以1-0领先，并以一场胜利开启了斯蒂芬·弗莱明（Stephen Fleming…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/044/834.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 20 日消息，知名键盘厂商 Keychron 近日表示，在 2026 年 12 月 5 日至 12 月 9 日期间，其官网的 Assist 和 QMK Toolbox 软件下载链接遭到篡改，如果用户在此期间下载过这两款软件，应该立刻卸载。据悉，该事件的起因是一名 Reddit 用户发现，自己在 Keychron 官网下载的软件被安全工具标记为恶意软件，随后 Keychron 官号在评论区承认了这一问题。Keychron 官方给出了两款软件的 SHA-256 哈希值，供用户比对：Keychron Assist（IT之家注：非正版）：4956BD200D5A5198A23DE20E5A1C79761E816C98EBE66C3F0F72A6545A7737B6331566C4" data-title="知名键盘制造商 Keychron 官网下载链接遭篡改，官方紧急提醒卸载" data-date="12-20 22:23" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-20 22:23</span>
          <span class="news-item-title">知名键盘制造商 Keychron 官网下载链接遭篡改，官方紧急提醒卸载</span>
          <span class="news-value-point">💡 IT之家 12 月 20 日消息，知名键盘厂商 Keychron 近日表示，在 2026 年 12 月 5 日至 12 月 9 日期间，其官网的…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/gadgets/1059387/sonos-ace-noise-canceling-headphones-holiday-2026-deal-sale" target="_blank" rel="noopener" data-cat="zonghe" data-summary="您可以买到的最好的Sonos耳机是售价449美元的Ace Ultra。这款耳机音质出色，降噪性能也有所提升，但其最突出的特点是支持 Wi-Fi 音频流媒体。它们能够通过 Wi-Fi 从大多数 Sonos 音箱中提取音频，这是它们的一大亮点。" data-title="Sonos’ original Ace headphones are a great buy at $120 off" data-date="12-20 22:00" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-20 22:00</span>
          <span class="news-item-title">Sonos原装Ace耳机现优惠120美元，非常超值</span>
          <span class="news-item-title-en">Sonos’ original Ace headphones are a great buy at $120 off</span>
          <span class="news-value-point">💡 您可以买到的最好的Sonos耳机是售价449美元的Ace Ultra</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-20/10752123.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网湘潭12月20日电 (徐志雄 向润源)由联合国教科文组织“语言文化形象大使”汪涵出资，湘潭大学教授陈山青、陈立中共同主持的“响应”计划丛书，20日在湘潭大学文学与新闻学院办学50周年高质量发展大会上首发。" data-title="语言资源保护项目“响应”计划丛书湖南湘潭首发" data-date="12-20 21:35" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-20 21:35</span>
          <span class="news-item-title">语言资源保护项目“响应”计划丛书湖南湘潭首发</span>
          <span class="news-value-point">💡 中新网湘潭12月20日电 (徐志雄 向润源)由联合国教科文组织“语言文化形象大使”汪涵出资，湘潭大学教授陈山青、陈立中共同主持的“响应”计划丛书…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-20/10752119.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网杭州12月20日电(王逸飞 丁鹏 郏丽霞)20日，雨雪和大风降温天气继续影响浙江。据浙江海事部门消息，截至当日18时，浙江有56条水上客运航线因大风停航，141个涉水工程停工。" data-title="浙江56条水上客运航线因大风停航 141个涉水工程停工" data-date="12-20 21:18" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-20 21:18</span>
          <span class="news-item-title">浙江56条水上客运航线因大风停航 141个涉水工程停工</span>
          <span class="news-value-point">💡 中新网杭州12月20日电(王逸飞 丁鹏 郏丽霞)20日，雨雪和大风降温天气继续影响浙江</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-20/10752114.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网巴黎12月20日电 由欧洲艺术家协会主办的第八届Dream The World国际儿童艺术展18日至19日在法国巴黎卢浮宫卡鲁塞尔厅举行。据主办方介绍，本届展览展出400余幅艺术作品，80余组家庭参与现场演出及艺术共创环节。" data-title="第八届Dream The World国际儿童艺术展在巴黎举行" data-date="12-20 21:12" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-20 21:12</span>
          <span class="news-item-title">第八届Dream The World国际儿童艺术展在巴黎举行</span>
          <span class="news-value-point">💡 中新网巴黎12月20日电 由欧洲艺术家协会主办的第八届Dream The World国际儿童艺术展18日至19日在法国巴黎卢浮宫卡鲁塞尔厅举行</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-21 01:25（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
