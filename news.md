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
      <span>2027-01-01 04:01 抓取更新</span>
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
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×20 · 天空体育×14</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.nytimes.com/2026/12/31/business/oil-prices-iran-war.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="有报道称，特朗普总统正在考虑恢复袭击，这令石油交易商感到震惊。" data-title="Jump in Oil Prices Serves as Reminder of Iran War’s Economic Toll" data-date="01-01 02:41" data-source="纽约时报">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
        <span class="hero-featured-date">🕒 01-01 02:41</span>
      </div>
      <h2 class="hero-featured-title">油价飙升提醒人们伊朗战争的经济代价</h2>
      <div class="hero-featured-title-en">Jump in Oil Prices Serves as Reminder of Iran War’s Economic Toll</div>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.tomshardware.com/tech-industry/cyber-security/nsa-cisa-and-nist-confirm-ai-discovered-weaknesses-in-public-key-cryptography-us-government-urges-immediate-mitigation-as-chrome-and-firefox-prepare-to-drop-p-256-certificates-by-march-2027" target="_blank" rel="noopener" data-cat="keji" data-summary="作为12月2日联合声明的后续行动，美国五个联邦机构确认，前沿人工智能实验室的发现使DSA、已弃用的Diffie-Hellman群、基于配对的加密技术以及P-384和P-521以外的素域椭圆曲线" data-title="NSA, CISA, and NIST confirm AI discovered weaknesses in public-key cryptography — US government urges immediate mitigation as Chrome and Firefox prepare to drop P-256 certificates by March 2027" data-date="01-01 03:52" data-source="Tom's Hardware">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
      </div>
      <p class="hero-sub-title">美国国家安全局、CISA 和美国国家标准与技术研究院证实，人工智能发现了公钥加密中的漏洞——美国政府敦促立即采取缓解措施，因为 Chrome 和 Firefox 计划在 2027 年 3 月前弃用 P-256 证书。</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/football/live-blog/11661/13025492/man-utd-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Man Utd latest: &#39;Excellent relations&#39; helped conclude JJ Gabriel&#39;s Real move" data-title="Man Utd latest: &#39;Excellent relations&#39; helped conclude JJ Gabriel&#39;s Real move" data-date="01-01 01:18" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">曼联最新消息：“良好关系”促成加布里埃尔·马丁内利转会皇家马德里</p>
    </a>
    <a class="hero-sub-card" href="https://www.nytimes.com/2026/12/31/climate/el-nino-atmospheric-river-extreme-weather.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="在接连不断的风暴中，研究人员看到了一个更炎热、天气更极端的地球的预兆。" data-title="El Niño’s Havoc in California Is ‘Just the Beginning,’ Scientists Say" data-date="01-01 03:46" data-source="纽约时报">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
      </div>
      <p class="hero-sub-title">科学家表示，厄尔尼诺现象在加利福尼亚州的破坏“只是一个开始”</p>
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
        <a class="news-item" href="https://www.nytimes.com/2026/12/31/business/oil-prices-iran-war.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="有报道称，特朗普总统正在考虑恢复袭击，这令石油交易商感到震惊。" data-title="Jump in Oil Prices Serves as Reminder of Iran War’s Economic Toll" data-date="01-01 02:41" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">01-01 02:41</span>
          <span class="news-item-title">油价飙升提醒人们伊朗战争的经济代价</span>
          <span class="news-item-title-en">Jump in Oil Prices Serves as Reminder of Iran War’s Economic Toll</span>
          <span class="news-value-point">💡 有报道称，特朗普总统正在考虑恢复袭击，这令石油交易商感到震惊</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2027/01-01/10758278.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京1月1日电(记者 李京统)2027年的大幕今日拉开。这一年，党的二十一大将要召开，一些特殊时间节点也值得铭记。" data-title="前瞻2027：党的二十一大召开 人民军队迎建军百年" data-date="01-01 00:24" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-01 00:24</span>
          <span class="news-item-title">前瞻2027：党的二十一大召开 人民军队迎建军百年</span>
          <span class="news-value-point">💡 中新网北京1月1日电(记者 李京统)2027年的大幕今日拉开</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2027/01-01/10758284.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网1月1日电 新年前夕，中国国家主席习近平通过中央广播电视总台和互联网，发表了二〇二七年新年贺词。多家国际媒体高度关注，报道聚焦中国2026年多领域发展成就，指出中华文化正“光彩熠熠”。" data-title="国际媒体热议习近平主席新年贺词：传递中华文化“光彩熠熠”的魅力" data-date="01-01 00:21" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-01 00:21</span>
          <span class="news-item-title">国际媒体热议习近平主席新年贺词：传递中华文化“光彩熠熠”的魅力</span>
          <span class="news-value-point">💡 中新网1月1日电 新年前夕，中国国家主席习近平通过中央广播电视总台和互联网，发表了二〇二七年新年贺词</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2027/01-01/10758277.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月31日电 题：习近平新年贺词里的中国科技创新“长跑”" data-title="（近观中国）习近平新年贺词里的中国科技创新“长跑”" data-date="01-01 00:01" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-01 00:01</span>
          <span class="news-item-title">（近观中国）习近平新年贺词里的中国科技创新“长跑”</span>
          <span class="news-value-point">💡 中新社北京12月31日电 题：习近平新年贺词里的中国科技创新“长跑”</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/c63rr81q0qqqo/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中国国家主席习近平于12月31日发表2027年新年贺词，谈过去一年中国在国际外交上的“积极作用”；对台论述不再称“统一大势不可阻挡”，而是希望台湾同胞一同参与“和平发展大业”。" data-title="习近平新年贺词  冀台湾同胞参与“两岸和平发展”学者：对台论述转趋“怀柔”" data-date="12-31 23:58" data-source="BBC">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-31 23:58</span>
          <span class="news-item-title">习近平新年贺词  冀台湾同胞参与“两岸和平发展”学者：对台论述转趋“怀柔”</span>
          <span class="news-value-point">💡 中国国家主席习近平于12月31日发表2027年新年贺词，谈过去一年中国在国际外交上的“积极作用”</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-31/10758272.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="记者今天(31日)了解到，国家知识产权局印发《知识产权代理业务互联网营销行为规范指引》(以下简称《指引》)。" data-title="国家知识产权局印发《知识产权代理业务互联网营销行为规范指引》" data-date="12-31 23:20" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-31 23:20</span>
          <span class="news-item-title">国家知识产权局印发《知识产权代理业务互联网营销行为规范指引》</span>
          <span class="news-value-point">💡 记者今天(31日)了解到，国家知识产权局印发《知识产权代理业务互联网营销行为规范指引》(以下简称《指引》)</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-31/10758271.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="新华社北京12月31日电" data-title="受权发布丨全国人民代表大会常务委员会任免名单" data-date="12-31 23:19" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-31 23:19</span>
          <span class="news-item-title">受权发布丨全国人民代表大会常务委员会任免名单</span>
          <span class="news-value-point">💡 新华社北京12月31日电</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-31/10758270.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="新华社北京12月31日电" data-title="受权发布丨全国人民代表大会常务委员会免职名单" data-date="12-31 23:18" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-31 23:18</span>
          <span class="news-item-title">受权发布丨全国人民代表大会常务委员会免职名单</span>
          <span class="news-value-point">💡 新华社北京12月31日电</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-31/10758269.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="新华社北京12月31日电" data-title="受权发布丨全国人民代表大会常务委员会决定任命的名单" data-date="12-31 23:18" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-31 23:18</span>
          <span class="news-item-title">受权发布丨全国人民代表大会常务委员会决定任命的名单</span>
          <span class="news-value-point">💡 新华社北京12月31日电</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-31/10758268.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="新华社北京12月31日电" data-title="受权发布丨全国人民代表大会常务委员会任免名单" data-date="12-31 23:17" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-31 23:17</span>
          <span class="news-item-title">受权发布丨全国人民代表大会常务委员会任免名单</span>
          <span class="news-value-point">💡 新华社北京12月31日电</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-31/10758267.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="新华社北京12月31日电" data-title="受权发布丨全国人民代表大会常务委员会任免名单" data-date="12-31 23:16" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-31 23:16</span>
          <span class="news-item-title">受权发布丨全国人民代表大会常务委员会任免名单</span>
          <span class="news-value-point">💡 新华社北京12月31日电</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/31/world/middleeast/iran-war-reaction-trump-us-strikes.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="伊朗外交部副部长阿巴斯·阿拉格齐（Abbas Araghchi）发表上述言论之前，有报道称特朗普总统正在考虑采取新的军事行动。" data-title="Iran ‘Ready for War,’ Foreign Minister Says, as Trump Considers Renewed Strikes" data-date="12-31 23:08" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-31 23:08</span>
          <span class="news-item-title">伊朗外长表示伊朗“已做好战争准备”，而特朗普正在考虑再次发动袭击</span>
          <span class="news-item-title-en">Iran ‘Ready for War,’ Foreign Minister Says, as Trump Considers Renewed Strikes</span>
          <span class="news-value-point">💡 伊朗外交部副部长阿巴斯·阿拉格齐（Abbas Araghchi）发表上述言论之前，有报道称特朗普总统正在考虑采取新的军事行动</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-31/10758263.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="36年：中国外长新年首访必到非洲。" data-title="专访 | 中非携手70载 合作底气从何来？" data-date="12-31 22:49" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-31 22:49</span>
          <span class="news-item-title">专访 | 中非携手70载 合作底气从何来？</span>
          <span class="news-value-point">💡 36年：中国外长新年首访必到非洲</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-31/10758245.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月31日电 新年前夕，国家主席习近平通过中央广播电视总台和互联网，发表了二〇二七年新年贺词。外交部发言人毛宁31日在社交媒体上发布多条帖文，转发习近平主席二〇二七年新年贺词相关内容。" data-title="毛宁发布多条帖文，转发国家主席习近平二〇二七年新年贺词" data-date="12-31 21:42" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-31 21:42</span>
          <span class="news-item-title">毛宁发布多条帖文，转发国家主席习近平二〇二七年新年贺词</span>
          <span class="news-value-point">💡 中新网12月31日电 新年前夕，国家主席习近平通过中央广播电视总台和互联网，发表了二〇二七年新年贺词</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-31/10758224.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月31日电 新年前夕，中国国家主席习近平通过中央广播电视总台和互联网，发表了二〇二七年新年贺词。" data-title="捐赠侵华日军罪行相册的美国小伙埃文·凯尔：感谢习近平主席的新年祝福" data-date="12-31 21:19" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-31 21:19</span>
          <span class="news-item-title">捐赠侵华日军罪行相册的美国小伙埃文·凯尔：感谢习近平主席的新年祝福</span>
          <span class="news-value-point">💡 中新网12月31日电 新年前夕，中国国家主席习近平通过中央广播电视总台和互联网，发表了二〇二七年新年贺词</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/cyber-security/nsa-cisa-and-nist-confirm-ai-discovered-weaknesses-in-public-key-cryptography-us-government-urges-immediate-mitigation-as-chrome-and-firefox-prepare-to-drop-p-256-certificates-by-march-2027" target="_blank" rel="noopener" data-cat="keji" data-summary="作为12月2日联合声明的后续行动，美国五个联邦机构确认，前沿人工智能实验室的发现使DSA、已弃用的Diffie-Hellman群、基于配对的加密技术以及P-384和P-521以外的素域椭圆曲线" data-title="NSA, CISA, and NIST confirm AI discovered weaknesses in public-key cryptography — US government urges immediate mitigation as Chrome and Firefox prepare to drop P-256 certificates by March 2027" data-date="01-01 03:52" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">01-01 03:52</span>
          <span class="news-item-title">美国国家安全局、CISA 和美国国家标准与技术研究院证实，人工智能发现了公钥加密中的漏洞——美国政府敦促立即采取缓解措施，因为 Chrome 和 Firefox 计划在 2027 年 3 月前弃用 P-256 证书。</span>
          <span class="news-item-title-en">NSA, CISA, and NIST confirm AI discovered weaknesses in public-key cryptography — US government urges immediate mitigation as Chrome and Firefox prepare to drop P-256 certificates by March 2027</span>
          <span class="news-value-point">💡 作为12月2日联合声明的后续行动，美国五个联邦机构确认，前沿人工智能实验室的发现使DSA、已弃用的Diffie-Hellman群、基于配对的加密…</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/31/ai-is-coming-up-with-math-that-even-experts-find-strange/" target="_blank" rel="noopener" data-cat="keji" data-summary="人工智能现在可能正在产生自己的想法，包括一种奇怪的新型数学。" data-title="AI is coming up with math that even experts find strange" data-date="01-01 03:27" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">01-01 03:27</span>
          <span class="news-item-title">人工智能正在提出连专家都觉得奇怪的数学方法</span>
          <span class="news-item-title-en">AI is coming up with math that even experts find strange</span>
          <span class="news-value-point">💡 人工智能现在可能正在产生自己的想法，包括一种奇怪的新型数学</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/metas-ai-chief-called-humans-so-stupid-and-said-ai-giants-will-hollow-out-the-economy-he-now-apologizes-after-backlash-from-leaked-audio" target="_blank" rel="noopener" data-cat="keji" data-summary="亚历山大·王（Alexandr Wang）的争议性言论出现在一段泄露的录音中，该录音来自今年夏天举行的一场活动。" data-title="Meta’s AI chief apologizes for calling humans ‘so stupid’ and saying AI giants will hollow out the economy — apology comes after backlash from leaked audio" data-date="01-01 03:07" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">01-01 03:07</span>
          <span class="news-item-title">Meta的首席人工智能官因称人类“如此愚蠢”以及人工智能巨头将掏空经济而道歉——此次道歉是在一段音频泄露后引发强烈反响之后作出的。</span>
          <span class="news-item-title-en">Meta’s AI chief apologizes for calling humans ‘so stupid’ and saying AI giants will hollow out the economy — apology comes after backlash from leaked audio</span>
          <span class="news-value-point">💡 亚历山大·王（Alexandr Wang）的争议性言论出现在一段泄露的录音中，该录音来自今年夏天举行的一场活动</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/31/the-ai-graveyard-a-running-list-of-projects-and-startups-that-didnt-make-it/" target="_blank" rel="noopener" data-cat="keji" data-summary="从苹果一再推迟Siri AI到OpenAI凌乱的“超级应用”发布，以下是关闭或未达到预期的人工智能项目。" data-title="The AI graveyard: a running list of projects and startups that didn’t make it" data-date="01-01 02:30" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">01-01 02:30</span>
          <span class="news-item-title">人工智能墓地：未成功完成的项目和初创公司的运行列表</span>
          <span class="news-item-title-en">The AI graveyard: a running list of projects and startups that didn’t make it</span>
          <span class="news-value-point">💡 从苹果一再推迟Siri AI到OpenAI凌乱的“超级应用”发布，以下是关闭或未达到预期的人工智能项目</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/claude-users-sue-anthropic-over-hidden-umber-finch-scanning-software-that-functioned-as-spyware-proposed-classes-cover-free-pro-max-and-ultra-accounts-checked-between-december-15-and-27" target="_blank" rel="noopener" data-cat="keji" data-summary="12月30日，两名Claude订阅用户在加利福尼亚州北区法院对Anthropic提起拟议的集体诉讼，指控该公司利用Claude Desktop更新秘密安装了Umber Finch，这是一个用于检查使用情况的隐藏组件。" data-title="Claude users sue Anthropic over hidden ‘Umber Finch’ scanning software that functioned as spyware — proposed classes cover Free, Pro, Max, and Ultra accounts checked between December 15 and 27" data-date="01-01 01:32" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">01-01 01:32</span>
          <span class="news-item-title">Claude用户起诉Anthropic使用具有间谍软件功能的隐藏式“Umber Finch”扫描软件——拟议的集体诉讼涵盖12月15日至27日期间被检查的免费、Pro、Max和Ultra账户。</span>
          <span class="news-item-title-en">Claude users sue Anthropic over hidden ‘Umber Finch’ scanning software that functioned as spyware — proposed classes cover Free, Pro, Max, and Ultra accounts checked between December 15 and 27</span>
          <span class="news-value-point">💡 12月30日，两名Claude订阅用户在加利福尼亚州北区法院对Anthropic提起拟议的集体诉讼，指控该公司利用Claude Desktop更…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/semiconductors/high-na-euv-unlocks-curved-chip-interconnects-that-improve-chip-frequencies-early-imec-design-study-demonstrates-2-5-percent-frequency-gain-on-1nm-class-process" target="_blank" rel="noopener" data-cat="keji" data-summary="三星、imec 和 ASML 展示了具有 18 nm 金属间距的曲线性互连，采用高数值孔径 EUV，设计规则限制更少，可将 A10 逻辑块的时钟频率提高 2.5%，并简化互连堆叠。" data-title="High-NA EUV unlocks curved chip interconnects that improve chip frequencies" data-date="01-01 01:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">01-01 01:00</span>
          <span class="news-item-title">高数值孔径 EUV 实现曲面芯片互连，从而提高芯片频率</span>
          <span class="news-item-title-en">High-NA EUV unlocks curved chip interconnects that improve chip frequencies</span>
          <span class="news-value-point">💡 三星、imec 和 ASML 展示了具有 18 nm 金属间距的曲线性互连，采用高数值孔径 EUV，设计规则限制更少，可将 A10 逻辑块的时钟…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/policy/whistleblower-claims-supermicro-ceo-knew-about-bribes-in-ai-gpu-smuggling-scheme-nvidia-inspector-allegedly-paid-off-while-middlemen-offered-colleagues-up-to-usd100-000-to-look-the-other-way-as-illicit-sales-continued-for-years" target="_blank" rel="noopener" data-cat="keji" data-summary="这些指控将超微电脑及其首席执行官置于人工智能芯片走私丑闻的漩涡之中。" data-title="Whistleblower claims Supermicro CEO knew about bribes in AI GPU smuggling scheme" data-date="01-01 00:12" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">01-01 00:12</span>
          <span class="news-item-title">举报人声称，超微首席执行官知晓人工智能（AI）图形处理器（GPU）走私计划中的贿赂行为</span>
          <span class="news-item-title-en">Whistleblower claims Supermicro CEO knew about bribes in AI GPU smuggling scheme</span>
          <span class="news-value-point">💡 这些指控将超微电脑及其首席执行官置于人工智能芯片走私丑闻的漩涡之中</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/ssds/lexar-nq780-2tb-ssd-review" target="_blank" rel="noopener" data-cat="keji" data-summary="Lexar NQ780 将无 DRAM 的 InnoGrit IG5236 与较旧的英特尔 144 层 QLC 搭配使用，性能仅属勉强及格。" data-title="Lexar NQ780 2TB SSD review: Fast enough, but steep pricing" data-date="01-01 00:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">01-01 00:00</span>
          <span class="news-item-title">Lexar NQ780 2TB SSD 评测：速度够快，但价格高昂</span>
          <span class="news-item-title-en">Lexar NQ780 2TB SSD review: Fast enough, but steep pricing</span>
          <span class="news-value-point">💡 Lexar NQ780 将无 DRAM 的 InnoGrit IG5236 与较旧的英特尔 144 层 QLC 搭配使用，性能仅属勉强及格</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/050/668.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 31 日消息，华为计算官微今日发文，宣布 Atlas 650E 深度适配 DeepInfer 算子库，完成 DeepSeek-V4.1-Flash 模型的部署与推理优化，在 128K 上下文实测中，单卡纯解码吞吐突破 5000 tokens/s，平均单字时延低至 8.1 毫秒。▲ Atlas 650E × DeepSeek-V4.1-Flash 性能表现据华为介绍，此次优化基于 vLLM-Ascend v0.35.0rc POC（概念验证）版本，测试模型包含 5520 亿主干参数和 1960 亿 Engram 参数。相比 vLLM-Ascend v0.34.0rc，128K 上下文场景下的纯解码吞吐提升 61.7%，端到端吞吐提升 44.6%。华为此次采用双机 16 卡" data-title="华为升腾 Atlas 650E 推理提速：DeepSeek-V4.1-Flash 单卡解码突破 5000 tokens/s，吞吐最高提升 81.4%" data-date="12-31 23:33" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-31 23:33</span>
          <span class="news-item-title">华为升腾 Atlas 650E 推理提速：DeepSeek-V4.1-Flash 单卡解码突破 5000 tokens/s，吞吐最高提升 81.4%</span>
          <span class="news-value-point">💡 IT之家 12 月 31 日消息，华为计算官微今日发文，宣布 Atlas 650E 深度适配 DeepInfer 算子库，完成 DeepSeek…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/050/665.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 31 日消息，借助开源工具 nv-uefi-unlocker，GitHub 用户 ZuzeTt 于当地时间 12 月 31 日提交了首个 TU106 版 GTX 1650 的解锁报告。他成功将这款原本只有 896 个 CUDA 核心的 GPU 恢复了完整的 TU106 配置，使其 CUDA 核心增至 2304 个，同时激活了“RTX”显卡才有的 RT 核心与 Tensor 核心，整体规格直接提升到 RTX 2070 级别，《赛博朋克 2077》游戏帧率达到解锁前的 3.54 倍之高。ZuzeTt 使用的是 NV UEFI Unlocker 最新 v2.3.0-rc7 实验版本，将该显卡启用的流式多处理器（SM）数量从 14 个增加至 36 个，图形处理集群（GPC）数量从" data-title="英伟达 GTX 1650 显卡上演“开核”奇迹：成功解锁 RT 与 Tensor 核心，2304 核追平 RTX 2070" data-date="12-31 23:11" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-31 23:11</span>
          <span class="news-item-title">英伟达 GTX 1650 显卡上演“开核”奇迹：成功解锁 RT 与 Tensor 核心，2304 核追平 RTX 2070</span>
          <span class="news-value-point">💡 IT之家 12 月 31 日消息，借助开源工具 nv-uefi-unlocker，GitHub 用户 ZuzeTt 于当地时间 12 月 31 …</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/050/663.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 31 日消息，SemiAnalysis 于当地时间 12 月 30 日发布年终特别播客节目，对 2027 年 AI 行业与存储芯片市场作出展望。节目中，多位分析师指出，CPU 与存储芯片的需求正在与 AI 加速器周期脱钩。分析师 Sagar Kumathe 预计，即便 AI 加速器增速在 2028 年放缓，2027 年至 2028 年的 CPU 需求也不会减弱。针对存储芯片，Sagar Kumathe 给出了各类产品的当前毛利率估算：通用 DRAM 约 92%、服务器 DRAM 约 93%、移动及 PC 端 DRAM 处于 80% 高位至 90% 出头的区间。此外，他指出 HBM 在经历多轮价格重谈后，目前毛利率在 80% 左右或以下。Sagar Kumathe 指出，即" data-title="SemiAnalysis：通用 DRAM 毛利率约 92%，价格腰斩仍能超 80%" data-date="12-31 22:53" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-31 22:53</span>
          <span class="news-item-title">SemiAnalysis：通用 DRAM 毛利率约 92%，价格腰斩仍能超 80%</span>
          <span class="news-value-point">💡 IT之家 12 月 31 日消息，SemiAnalysis 于当地时间 12 月 30 日发布年终特别播客节目，对 2027 年 AI 行业与存…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-31/10758249.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="中国日报网12月31日电 一家科技公司张口闭口谈论“人工智能(AI)安全”，转头却忙着给自己构筑技术护城河，这样的矛盾大戏正在美国AI巨头安特罗匹克(Anthropic)身上上演。近期，该公司宣布下一代Claude Opus模型将限制外部用户开展大模型预训练、前沿生物、密码学等方向研究，但这套“禁令”并不适用于其内部模型。如此明显的双标操作，在全球AI圈掀起巨大争议，也撕下了所谓“人类守护者”的虚伪面具。" data-title="打着安全旗号筑技术壁垒 美国AI巨头霸权行径遭遇开源浪潮抵制" data-date="12-31 22:04" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-31 22:04</span>
          <span class="news-item-title">打着安全旗号筑技术壁垒 美国AI巨头霸权行径遭遇开源浪潮抵制</span>
          <span class="news-value-point">💡 中国日报网12月31日电 一家科技公司张口闭口谈论“人工智能(AI)安全”，转头却忙着给自己构筑技术护城河，这样的矛盾大戏正在美国AI巨头安特罗…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-31/10758232.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="中新社吉隆坡12月31日电 (记者 刘育英)贸易保护主义升温的2026年，马来西亚前11个月出口逆势增长逾四成。凭借50多年的半导体产业积累，马来西亚在本轮人工智能(AI)投资热潮中获得大量订单。如今，马来西亚希望借此机会推动本土产业升级。" data-title="（国际观察）出口增逾四成  马来西亚抢抓AI红利推动产业升级" data-date="12-31 21:33" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-31 21:33</span>
          <span class="news-item-title">（国际观察）出口增逾四成  马来西亚抢抓AI红利推动产业升级</span>
          <span class="news-value-point">💡 中新社吉隆坡12月31日电 (记者 刘育英)贸易保护主义升温的2026年，马来西亚前11个月出口逆势增长逾四成</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/tech/1063368/art-2026-best" target="_blank" rel="noopener" data-cat="keji" data-summary="2026年是数据中心遭遇强烈反弹的一年，也是苹果公司成立50周年、变态眼镜、Mamdani市长以及每天似乎都有新的AI震荡和无稽之谈的一年。我们与The Verge合作，为……制作了一条3D打印的加德斯登响尾蛇。" data-title="2026: a year in art on The Verge" data-date="12-31 21:00" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-31 21:00</span>
          <span class="news-item-title">2026年：The Verge的艺术之年</span>
          <span class="news-item-title-en">2026: a year in art on The Verge</span>
          <span class="news-value-point">💡 2026年是数据中心遭遇强烈反弹的一年，也是苹果公司成立50周年、变态眼镜、Mamdani市长以及每天似乎都有新的AI震荡和无稽之谈的一年</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/report/1057753/ai-tech-data-center-influence-energy-electricity-grids" target="_blank" rel="noopener" data-cat="keji" data-summary="年初，Meta位于路易斯安那州乡村地区的新人工智能数据中心预计每年耗电量将是新奥尔良市用电量的三倍。当地公用事业公司Entergy打算新建三座燃气发电厂，以满足能源需求。" data-title="2026’s biggest power play" data-date="12-31 20:00" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-31 20:00</span>
          <span class="news-item-title">2026 年最大的权力角逐</span>
          <span class="news-item-title-en">2026’s biggest power play</span>
          <span class="news-value-point">💡 年初，Meta位于路易斯安那州乡村地区的新人工智能数据中心预计每年耗电量将是新奥尔良市用电量的三倍</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025492/man-utd-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Man Utd latest: &#39;Excellent relations&#39; helped conclude JJ Gabriel&#39;s Real move" data-title="Man Utd latest: &#39;Excellent relations&#39; helped conclude JJ Gabriel&#39;s Real move" data-date="01-01 01:18" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">01-01 01:18</span>
          <span class="news-item-title">曼联最新消息：“良好关系”促成加布里埃尔·马丁内利转会皇家马德里</span>
          <span class="news-item-title-en">Man Utd latest: 'Excellent relations' helped conclude JJ Gabriel's Real move</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/12507208/football-latest-news-gossip" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Gary Neville Podcast: Man Utd have turned a corner" data-title="Gary Neville Podcast: Man Utd have turned a corner" data-date="01-01 01:10" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">01-01 01:10</span>
          <span class="news-item-title">加里·内维尔播客：曼联已走出低谷</span>
          <span class="news-item-title-en">Gary Neville Podcast: Man Utd have turned a corner</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13279303/everton-transfers-latest-news-rumours-and-gossip-live-updates-goals-and-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Everton latest: Offer made for Espanyol striker" data-title="Everton latest: Offer made for Espanyol striker" data-date="01-01 01:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">01-01 01:00</span>
          <span class="news-item-title">埃弗顿最新消息：已向西班牙人前锋提出报价</span>
          <span class="news-item-title-en">Everton latest: Offer made for Espanyol striker</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/12476234/transfer-centre-live-football-transfer-news-updates-and-rumours" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Transfer Centre LIVE! English window opens on New Year&#39;s Day" data-title="Transfer Centre LIVE! English window opens on New Year&#39;s Day" data-date="01-01 01:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">01-01 01:00</span>
          <span class="news-item-title">转会中心直播！英语窗口将在元旦开启</span>
          <span class="news-item-title-en">Transfer Centre LIVE! English window opens on New Year's Day</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cjy566g6ggvro?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="皇家马德里同意与曼联备受好评的前锋JJ·加布里埃尔签约三年。" data-title="Real Madrid agree to sign Gabriel, 16, on three" data-date="01-01 00:28" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">01-01 00:28</span>
          <span class="news-item-title">皇家马德里同意与 16 岁的加布里埃尔签约三年</span>
          <span class="news-item-title-en">Real Madrid agree to sign Gabriel, 16, on three</span>
          <span class="news-value-point">💡 皇家马德里同意与曼联备受好评的前锋JJ·加布里埃尔签约三年</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13628940/jj-gabriel-transfer-news-real-madrid-agree-deal-with-manchester-united-to-sign-16-year-old-starlet" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="皇家马德里已与曼联达成协议，签下 16 岁的 JJ·加布里埃尔。" data-title="Real Madrid agree deal with Man Utd to sign 16" data-date="01-01 00:14" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">01-01 00:14</span>
          <span class="news-item-title">皇家马德里与曼联达成协议，签下 16 岁球员</span>
          <span class="news-item-title-en">Real Madrid agree deal with Man Utd to sign 16</span>
          <span class="news-value-point">💡 皇家马德里已与曼联达成协议，签下 16 岁的 JJ·加布里埃尔</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13628940/jj-gabriel-transfer-news-real-madrid-agree-deal-with-manchester-united-to-sign-16-year-old-starlet" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="皇家马德里已与曼联达成协议，签下 16 岁的 JJ·加布里埃尔。" data-title="Real Madrid agree deal with Man Utd to sign 16" data-date="01-01 00:14" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">01-01 00:14</span>
          <span class="news-item-title">皇家马德里与曼联达成协议，签下 16 岁球员</span>
          <span class="news-item-title-en">Real Madrid agree deal with Man Utd to sign 16</span>
          <span class="news-value-point">💡 皇家马德里已与曼联达成协议，签下 16 岁的 JJ·加布里埃尔</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13628918/daniel-farke-leeds-manager-signs-new-contract-until-the-summer-of-2029" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="利兹联主教练丹尼尔·法尔克与俱乐部签下新合同，直至2029年夏季。" data-title="Farke signs new Leeds contract" data-date="12-31 22:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-31 22:00</span>
          <span class="news-item-title">弗里克与利兹联签下新合同</span>
          <span class="news-item-title-en">Farke signs new Leeds contract</span>
          <span class="news-value-point">💡 利兹联主教练丹尼尔·法尔克与俱乐部签下新合同，直至2029年夏季</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13628918/daniel-farke-leeds-manager-signs-new-contract-until-the-summer-of-2029" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="利兹联主教练丹尼尔·法尔克与俱乐部签下新合同，直至2029年夏季。" data-title="Farke signs new Leeds contract" data-date="12-31 22:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-31 22:00</span>
          <span class="news-item-title">弗里克与利兹联签下新合同</span>
          <span class="news-item-title-en">Farke signs new Leeds contract</span>
          <span class="news-value-point">💡 利兹联主教练丹尼尔·法尔克与俱乐部签下新合同，直至2029年夏季</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13628663/devs-digest-team-of-the-season-race-heats-up-qprs-amar-sanghrajka-joins-five-uk-based-players-in-declaring-interest-to-represent-india" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="赛季过半，入选英超赛季最佳南亚裔球员阵容的竞争日趋激烈。" data-title="Dev&#39;s Digest: Team of the Season race heats up" data-date="12-31 20:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-31 20:30</span>
          <span class="news-item-title">开发者简讯：赛季最佳阵容争夺战愈演愈烈</span>
          <span class="news-item-title-en">Dev's Digest: Team of the Season race heats up</span>
          <span class="news-value-point">💡 赛季过半，入选英超赛季最佳南亚裔球员阵容的竞争日趋激烈</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13628835/max-dowman-arsenal-midfielder-signs-first-professional-contract-with-gunners-after-turning-17" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在年满 17 岁后，马克斯·多曼与阿森纳签下了一份长期职业合同。" data-title="Dowman signs first professional Arsenal contract after turning 17" data-date="12-31 20:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-31 20:00</span>
          <span class="news-item-title">多曼在年满17岁后与阿森纳签下第一份职业合同</span>
          <span class="news-item-title-en">Dowman signs first professional Arsenal contract after turning 17</span>
          <span class="news-value-point">💡 在年满 17 岁后，马克斯·多曼与阿森纳签下了一份长期职业合同</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13628859/how-mauricio-pochettino-has-reawakened-marcus-rashford-and-other-man-utd-difference-makers-to-ease-relegation-fears" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼联从一个极端摇摆到另一个极端，这对于多事之秋的 2026 年来说，堪称一个颇为合适的结局。圣诞节那天跌至谷底。此后两场胜利、两场零封，排名如此突然的攀升，可以说同样令人困惑。" data-title="How Pochettino has reawakened Man Utd&#39;s difference" data-date="12-31 20:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-31 20:00</span>
          <span class="news-item-title">波切蒂诺如何重振曼联的竞争力</span>
          <span class="news-item-title-en">How Pochettino has reawakened Man Utd's difference</span>
          <span class="news-value-point">💡 曼联从一个极端摇摆到另一个极端，这对于多事之秋的 2026 年来说，堪称一个颇为合适的结局</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13628835/max-dowman-arsenal-midfielder-signs-first-professional-contract-with-gunners-after-turning-17" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在年满 17 岁后，马克斯·多曼与阿森纳签下了一份长期职业合同。" data-title="Dowman signs first professional Arsenal contract after turning 17" data-date="12-31 20:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-31 20:00</span>
          <span class="news-item-title">多曼在年满17岁后与阿森纳签下第一份职业合同</span>
          <span class="news-item-title-en">Dowman signs first professional Arsenal contract after turning 17</span>
          <span class="news-value-point">💡 在年满 17 岁后，马克斯·多曼与阿森纳签下了一份长期职业合同</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13628842/liverpool-come-from-behind-to-win-at-aston-villa-but-jamie-carragher-still-concerned-about-andoni-iraolas-side" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="杰米·卡拉格表示，尽管利物浦在对阵阿斯顿维拉的比赛中以5-2上演大逆转，但他仍然对球队感到担忧。" data-title="&#39;Not acceptable&#39; - Carra critical of Liverpool despite comeback at Villa" data-date="12-31 17:10" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-31 17:10</span>
          <span class="news-item-title">“不可接受”——卡拉批评利物浦，尽管他们在客场对阵维拉的比赛中上演了绝地反击</span>
          <span class="news-item-title-en">'Not acceptable' - Carra critical of Liverpool despite comeback at Villa</span>
          <span class="news-value-point">💡 杰米·卡拉格表示，尽管利物浦在对阵阿斯顿维拉的比赛中以5-2上演大逆转，但他仍然对球队感到担忧</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/videos/cxlyldde3g24o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="利物浦在 0-2 落后的情况下上演大逆转，以 5-2 击败阿斯顿维拉，而泰隆·明斯在上半场被罚下场。" data-title="Liverpool score five as they fight back to beat 10" data-date="12-31 07:10" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-31 07:10</span>
          <span class="news-item-title">利物浦奋力反击，以 5 球战胜 10 人应战的对手</span>
          <span class="news-item-title-en">Liverpool score five as they fight back to beat 10</span>
          <span class="news-value-point">💡 利物浦在 0-2 落后的情况下上演大逆转，以 5-2 击败阿斯顿维拉，而泰隆·明斯在上半场被罚下场</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.nytimes.com/2026/12/31/climate/el-nino-atmospheric-river-extreme-weather.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="在接连不断的风暴中，研究人员看到了一个更炎热、天气更极端的地球的预兆。" data-title="El Niño’s Havoc in California Is ‘Just the Beginning,’ Scientists Say" data-date="01-01 03:46" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">01-01 03:46</span>
          <span class="news-item-title">科学家表示，厄尔尼诺现象在加利福尼亚州的破坏“只是一个开始”</span>
          <span class="news-item-title-en">El Niño’s Havoc in California Is ‘Just the Beginning,’ Scientists Say</span>
          <span class="news-value-point">💡 在接连不断的风暴中，研究人员看到了一个更炎热、天气更极端的地球的预兆</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/news/1063877/california-storms-el-nino-rose-parade-new-year" target="_blank" rel="noopener" data-cat="zonghe" data-summary="加利福尼亚州正遭受连绵不绝的降雨侵袭，一系列风暴将持续肆虐该州，直至元旦。美国国家气象局（NWS）预测，“极端降雨量可能给……带来危及生命的山洪暴发”" data-title="What made California storms bad enough to postpone the Rose Parade" data-date="01-01 03:24" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">01-01 03:24</span>
          <span class="news-item-title">是什么原因导致加利福尼亚州的暴风雨严重到需要推迟玫瑰花车游行？</span>
          <span class="news-item-title-en">What made California storms bad enough to postpone the Rose Parade</span>
          <span class="news-value-point">💡 加利福尼亚州正遭受连绵不绝的降雨侵袭，一系列风暴将持续肆虐该州，直至元旦</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/31/world/new-years-2027-celebrations-photos.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="看看世界各地的人们是如何迎接新年的。" data-title="New Year’s 2027: Celebrations Around the World" data-date="01-01 02:44" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">01-01 02:44</span>
          <span class="news-item-title">2027年新年：世界各地的庆祝活动</span>
          <span class="news-item-title-en">New Year’s 2027: Celebrations Around the World</span>
          <span class="news-value-point">💡 看看世界各地的人们是如何迎接新年的</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/31/weather/california-storm-los-angeles.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="美国国家气象局表示，最严重的降雨将发生在南加州。洛杉矶县的数百名居民被勒令撤离。" data-title="Powerful Storm Batters California, Forcing New Year’s Cancellations" data-date="01-01 02:33" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">01-01 02:33</span>
          <span class="news-item-title">强劲风暴袭击加州，迫使新年活动取消</span>
          <span class="news-item-title-en">Powerful Storm Batters California, Forcing New Year’s Cancellations</span>
          <span class="news-value-point">💡 美国国家气象局表示，最严重的降雨将发生在南加州</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/data-centers/oracles-usd43-billion-michigan-data-center-has-12-year-tax-break-halted-judge-orders-freeze-just-two-days-before-it-would-have-taken-effect" target="_blank" rel="noopener" data-cat="zonghe" data-summary="甲骨文斥资430亿美元在萨林镇建设的数据中心12年免税地位受到质疑，一位当地业主促使法官暂停该计划，等待法院进行新的审查。" data-title="Oracle’s $43 billion Michigan data center has 12-year tax break halted — Judge orders freeze just two days before it would have taken effect" data-date="01-01 02:10" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">01-01 02:10</span>
          <span class="news-item-title">甲骨文斥资430亿美元的密歇根州数据中心12年税收减免被叫停——法官在税收减免生效前仅两天下令冻结</span>
          <span class="news-item-title-en">Oracle’s $43 billion Michigan data center has 12-year tax break halted — Judge orders freeze just two days before it would have taken effect</span>
          <span class="news-value-point">💡 甲骨文斥资430亿美元在萨林镇建设的数据中心12年免税地位受到质疑，一位当地业主促使法官暂停该计划，等待法院进行新的审查</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2027/01-01/10758288.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="现在是1月1日0时，崭新的2027年如约而至。" data-title="2027年的第一篇推文，写给你" data-date="01-01 00:54" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-01 00:54</span>
          <span class="news-item-title">2027年的第一篇推文，写给你</span>
          <span class="news-value-point">💡 现在是1月1日0时，崭新的2027年如约而至</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2027/01-01/10758287.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="作者：袁汝晶 刘思伟 徐梦文" data-title="2027，幸会~" data-date="01-01 00:53" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-01 00:53</span>
          <span class="news-item-title">2027，幸会~</span>
          <span class="news-value-point">💡 作者：袁汝晶 刘思伟 徐梦文</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/video-games/retro-gaming/windows-nt-4-0-runs-natively-on-playstation-2-with-open-source-ps2nt-firmware-shareware-titles-like-doom-work-after-rebuilding-their-source-code-for-mips-emotionengine-cpu" target="_blank" rel="noopener" data-cat="zonghe" data-summary="一位开发者发布了开源固件，可在 PlayStation 2 上启动原版 Windows NT 4.0 Workstation，该固件模拟了该游戏机 MIPS R5900 CPU 所缺少的指令，并伪造了 NT 所期望的 R4000 硬件。USB 键盘和鼠标控制、联网" data-title="Windows NT 4.0 runs natively on PlayStation 2 with open-source ps2nt firmware" data-date="01-01 00:47" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">01-01 00:47</span>
          <span class="news-item-title">Windows NT 4.0 通过开源的 ps2nt 固件在 PlayStation 2 上原生运行</span>
          <span class="news-item-title-en">Windows NT 4.0 runs natively on PlayStation 2 with open-source ps2nt firmware</span>
          <span class="news-value-point">💡 一位开发者发布了开源固件，可在 PlayStation 2 上启动原版 Windows NT 4.0 Workstation，该固件模拟了该游戏…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/racing/news/12040/13628954/billy-loughnane-incredible-champion-jockey-signs-off-record-breaking-2026-with-five-timer-at-lingfield-park" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Billy Loughnane 在林菲尔德赛马场以令人惊叹的五连胜结束了非凡的 2026 年，使他在该日历年度的胜场数达到 312 场，并引发了其背后团队对他非凡成就的热烈赞誉。" data-title="Incredible Loughnane signs off 2026 with five-timer to bring final tally to 312" data-date="01-01 00:30" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">01-01 00:30</span>
          <span class="news-item-title">Loughnane 以五连胜结束 2026 年，最终得分达到 312 分，令人难以置信</span>
          <span class="news-item-title-en">Incredible Loughnane signs off 2026 with five-timer to bring final tally to 312</span>
          <span class="news-value-point">💡 Billy Loughnane 在林菲尔德赛马场以令人惊叹的五连胜结束了非凡的 2026 年，使他在该日历年度的胜场数达到 312 场，并引发了…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2027/01-01/10758283.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="2027，来签到！" data-title="2027，来签到！" data-date="01-01 00:22" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-01 00:22</span>
          <span class="news-item-title">2027，来签到！</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2027/01-01/10758281.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="央视网消息：2027年1月1日就是元旦假期，新年的氛围这几天持续升温。赶大集、观花灯、看舞狮、赏冰雪，人们在多样的活动中迎接新的一年。" data-title="赶大集、观花灯、赏冰雪……新年氛围浓 文旅“热气腾腾”尽显澎湃活力" data-date="01-01 00:09" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-01 00:09</span>
          <span class="news-item-title">赶大集、观花灯、赏冰雪……新年氛围浓 文旅“热气腾腾”尽显澎湃活力</span>
          <span class="news-value-point">💡 央视网消息：2027年1月1日就是元旦假期，新年的氛围这几天持续升温</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2027/01-01/10758280.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="“到2026年底，全国城乡社区老年助餐服务覆盖率进一步提升”，2023年10月，民政部等11部门联合印发《积极发展老年助餐服务行动方案》提出工作目标。" data-title="全国已建成覆盖城乡的老年助餐点超8万个" data-date="01-01 00:06" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-01 00:06</span>
          <span class="news-item-title">全国已建成覆盖城乡的老年助餐点超8万个</span>
          <span class="news-value-point">💡 “到2026年底，全国城乡社区老年助餐服务覆盖率进一步提升”，2023年10月，民政部等11部门联合印发《积极发展老年助餐服务行动方案》提出工作…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2027/01-01/10758279.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="原标题：新华视点·2026年度盘点｜从这些数字，看2026年健康“账本”里的民生温度" data-title="从这些数字，看2026年健康“账本”里的民生温度" data-date="01-01 00:02" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-01 00:02</span>
          <span class="news-item-title">从这些数字，看2026年健康“账本”里的民生温度</span>
          <span class="news-value-point">💡 原标题：新华视点·2026年度盘点｜从这些数字，看2026年健康“账本”里的民生温度</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/050/669.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 31 日消息，恰逢元旦佳节，Epic 游戏商城 2026 年圣诞假期“15 连送”的最后一款神秘游戏现已揭晓，为合作射击游戏《收获日 3》（PAYDAY 3）。领取窗口从北京时间 2027 年 1 月 1 日 0 时开启，持续至 1 月 8 日 0 时，入库后永久保留。作为参考，这款游戏在 Steam 国区价格为 102 元，目前五折 51 元促销中，历史最低价为三折 30.6 元。《收获日 3》是 Starbreeze Studios 开发的《收获日》系列正统续作，2023 年 9 月发售，主打四人合作的第一人称抢劫射击玩法。值得一提的是，Epic 平台也曾在 2023 年 6 月 8 日至 6 月 15 日期间免费赠送《收获日 2》。此次《收获日 3》压轴登场，形成了" data-title="Epic 新年献礼：原价 102 元《收获日 3》一周内免费领，圣诞 15 连送正式收官" data-date="12-31 23:49" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-31 23:49</span>
          <span class="news-item-title">Epic 新年献礼：原价 102 元《收获日 3》一周内免费领，圣诞 15 连送正式收官</span>
          <span class="news-value-point">💡 IT之家 12 月 31 日消息，恰逢元旦佳节，Epic 游戏商城 2026 年圣诞假期“15 连送”的最后一款神秘游戏现已揭晓，为合作射击游戏…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/050/667.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 31 日消息，今日上午，上海市交通委会同市公安局、市市场监管局约谈滴滴、享道、T3、曹操、高德等 10 家重点网约车与聚合平台。上海市交通委要求各平台以提升市民出行体验为目标，压实主体责任。会议通报了近期运行情况，并围绕元旦、春运期间的出行保障提出四项具体要求：强化枢纽场站、商业密集区域和重点时段的运力调度，优化派单匹配以压降等待和接驾时间；严格规范计价、加价、抽成与费用公示，让乘客付费清楚、驾驶员对账明白；加强叫车、接驾、乘车、送达全过程服务管理，及时处置乘客诉求；健全大客流、极端天气、交通管制等应急响应机制。上海市交通委表示，节日期间将加强监测通报与联合调度督导，推动措施落地。约谈之外，针对跨年夜和元旦假期的客流特征，上海在轨道交通、地面公交和出租汽车三个层面同步做了" data-title="上海约谈滴滴、享道、T3、曹操、高德等 10 家重点网约车及聚合平台，规范计价、加价、抽成与费用公示" data-date="12-31 23:20" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-31 23:20</span>
          <span class="news-item-title">上海约谈滴滴、享道、T3、曹操、高德等 10 家重点网约车及聚合平台，规范计价、加价、抽成与费用公示</span>
          <span class="news-value-point">💡 IT之家 12 月 31 日消息，今日上午，上海市交通委会同市公安局、市市场监管局约谈滴滴、享道、T3、曹操、高德等 10 家重点网约车与聚合平…</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2027-01-01 04:01（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
