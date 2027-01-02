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
      <span>2027-01-02 16:37 抓取更新</span>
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
  <div class="ov-item"><span class="ov-num">8</span><span class="ov-label">独立信源</span></div>
  <div class="ov-item"><span class="ov-num">4</span><span class="ov-label">覆盖频道</span></div>
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×21 · 天空体育×15</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.chinanews.com.cn/gj/2027/01-02/10758981.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网1月2日电 据美国《纽约时报》2日报道，两名匿名官员称，美国驻沙特大使馆当地时间2日遭到袭击。报道指出，目前尚不清楚此次袭击是由伊朗实施，还是由也门胡塞武装实施。" data-title="突发：美国驻沙特大使馆、美国驻伊拉克大使馆遭袭" data-date="01-02 16:24" data-source="中国新闻网">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
        <span class="hero-featured-date">🕒 01-02 16:24</span>
      </div>
      <h2 class="hero-featured-title">突发：美国驻沙特大使馆、美国驻伊拉克大使馆遭袭</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.ithome.com/1/050/968.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 1 月 2 日消息，马斯克于当地时间 1 月 1 日宣布，Grok 5 Beta 的测试规模正从 1000 人扩大至 1 万人，团队每天都会多次修复 Bug，本周晚些时候还将为大家带来更好的游戏画面和音效。与此同时，首批开发者及测试用户的体验反馈也陆续出炉。Epic Games 创始人兼 CEO 蒂姆 · 斯威尼（Tim Sweeney）今日在 X 平台上分享了自己的使用感受，马斯克随后转发了这条帖文。斯威尼表示，Grok 5 比谷歌 Gemini 4 Neon 速度略快，而可靠性则高出不少，同样擅长简明扼要地解释高层次推理过程，而非罗列大量事实和公式。就目前的体验而言，其智能水平与 Opus 5.6 和 Astra 6.3 相当，速度却约为后两者的 3 倍之高。在 3D 编程盲测" data-title="Grok 5 首批 3D 编程盲测成绩力压Opus 5.6、GPT-6.3 登顶：马斯克宣布扩大 10 倍内测规模，Epic CEO 称其比谷歌 Gemini 4 Neon 更可靠" data-date="01-02 16:27" data-source="IT之家">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-cn">🇨🇳 IT之家</span>
      </div>
      <p class="hero-sub-title">Grok 5 首批 3D 编程盲测成绩力压Opus 5.6、GPT-6.3 登顶：马斯克宣布扩大 10 倍内测规模，Epic CEO 称其比谷歌 Gemini 4 Neon 更可靠</p>
    </a>
    <a class="hero-sub-card" href="https://www.bbc.co.uk/sport/football/articles/cv1jj5w51450o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="周五不敌利兹联，让埃弗顿遭遇九连败，球迷纷纷发泄怒火——主教练大卫·莫耶斯能否扭转乾坤？" data-title="Moyes &#39;knows Everton DNA&#39; - but can he stop their slump?" data-date="01-02 07:51" data-source="BBC">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-bbc">🇬🇧 BBC</span>
      </div>
      <p class="hero-sub-title">莫耶斯“了解埃弗顿的基因”，但他能阻止球队的颓势吗？</p>
    </a>
    <a class="hero-sub-card" href="https://www.ithome.com/1/050/967.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 1 月 2 日消息，1 月 1 日 7 时 35 分，由国家广播电视总局指导，中国广电牵头建设运营的中国流媒体电视平台暨产品“新视界”，在北京、上海、江苏、浙江、广东、重庆、四川、新疆、河北 9 个省（自治区、直辖市）的有线电视网络正式上线。试点地区有线电视智能双向终端用户通过机顶盒首页“新视界”入口即可收看，无需额外付费。观看体验方面，“新视界”延续了传统电视开机即看、轻松换台的收视习惯，同时融入流媒体灵活自主的观看方式。部分频道支持看全集功能，观众可以根据自己的时间安排和观看习惯，自由掌握收视进度。IT之家附首批上线 24 路全国流媒体电视频道：北京台健康类“养生堂”频道河北台慢直播类“看燕赵”频道上海台“东方综艺”“山河文脉”“文博风华”“这就是中国”“动画天地”“美食与生活" data-title="中国广电“新视界”流媒体电视开播：京冀江浙沪等九省试点，24 路频道免费看" data-date="01-02 16:22" data-source="IT之家">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-cn">🇨🇳 IT之家</span>
      </div>
      <p class="hero-sub-title">中国广电“新视界”流媒体电视开播：京冀江浙沪等九省试点，24 路频道免费看</p>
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
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2027/01-02/10758981.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网1月2日电 据美国《纽约时报》2日报道，两名匿名官员称，美国驻沙特大使馆当地时间2日遭到袭击。报道指出，目前尚不清楚此次袭击是由伊朗实施，还是由也门胡塞武装实施。" data-title="突发：美国驻沙特大使馆、美国驻伊拉克大使馆遭袭" data-date="01-02 16:24" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-02 16:24</span>
          <span class="news-item-title">突发：美国驻沙特大使馆、美国驻伊拉克大使馆遭袭</span>
          <span class="news-value-point">💡 中新网1月2日电 据美国《纽约时报》2日报道，两名匿名官员称，美国驻沙特大使馆当地时间2日遭到袭击</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2027/01-02/10758974.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网1月2日电 综合外媒2日报道，美国总统特朗普称，此次针对伊朗的军事行动火力是“史诗怒火”的两倍。以色列国防军(IDF)还称，以色列对伊朗发动了新一轮袭击，打击了“数百个”军事目标。" data-title="特朗普：此次军事行动火力是“史诗怒火”的两倍 以军：打击“数百个”军事目标" data-date="01-02 15:59" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-02 15:59</span>
          <span class="news-item-title">特朗普：此次军事行动火力是“史诗怒火”的两倍 以军：打击“数百个”军事目标</span>
          <span class="news-value-point">💡 中新网1月2日电 综合外媒2日报道，美国总统特朗普称，此次针对伊朗的军事行动火力是“史诗怒火”的两倍</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2027/01-02/10758925.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社华盛顿1月1日电 在美国对伊朗发动新一轮军事打击后，美国国会民主党人接连发声，批评特朗普政府此举“鲁莽且代价高昂”，并表示将推进立法以结束伊朗战事。" data-title="美国会民主党人：对伊军事行动“鲁莽且代价高昂”" data-date="01-02 15:06" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-02 15:06</span>
          <span class="news-item-title">美国会民主党人：对伊军事行动“鲁莽且代价高昂”</span>
          <span class="news-value-point">💡 中新社华盛顿1月1日电 在美国对伊朗发动新一轮军事打击后，美国国会民主党人接连发声，批评特朗普政府此举“鲁莽且代价高昂”，并表示将推进立法以结束…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2027/01-02/10758916.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社华盛顿1月1日电 美军中央司令部1月1日发布消息称，在重启对伊军事打击的最初一小时内，美军向伊朗一座岛屿投下一枚有着“炸弹之母”之称的GBU-43大型空爆炸弹。" data-title="美军向伊朗一座岛屿投下一枚“炸弹之母”" data-date="01-02 15:05" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-02 15:05</span>
          <span class="news-item-title">美军向伊朗一座岛屿投下一枚“炸弹之母”</span>
          <span class="news-value-point">💡 中新社华盛顿1月1日电 美军中央司令部1月1日发布消息称，在重启对伊军事打击的最初一小时内，美军向伊朗一座岛屿投下一枚有着“炸弹之母”之称的GB…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2027/01-02/10758943.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="新华社北京1月2日电 1月2日，国家主席习近平同乌兹别克斯坦总统米尔济约耶夫互致贺电，庆祝两国建交35周年。" data-title="习近平同乌兹别克斯坦总统米尔济约耶夫就中乌建交35周年互致贺电" data-date="01-02 14:46" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-02 14:46</span>
          <span class="news-item-title">习近平同乌兹别克斯坦总统米尔济约耶夫就中乌建交35周年互致贺电</span>
          <span class="news-value-point">💡 新华社北京1月2日电 1月2日，国家主席习近平同乌兹别克斯坦总统米尔济约耶夫互致贺电，庆祝两国建交35周年</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2027/01-02/10758939.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="新华社快讯：习近平同乌兹别克斯坦总统米尔济约耶夫就中乌建交35周年互致贺电。" data-title="习近平同乌兹别克斯坦总统米尔济约耶夫就中乌建交35周年互致贺电" data-date="01-02 14:46" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-02 14:46</span>
          <span class="news-item-title">习近平同乌兹别克斯坦总统米尔济约耶夫就中乌建交35周年互致贺电</span>
          <span class="news-value-point">💡 新华社快讯：习近平同乌兹别克斯坦总统米尔济约耶夫就中乌建交35周年互致贺电</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2027/01-02/10758944.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="伊朗总统佩泽希齐扬2日就美国和以色列对伊朗发动袭击发表声明说，伊朗将对侵略者予以有力回击，伊朗人民的意志不可战胜。" data-title="伊朗总统称将对侵略者予以有力回击" data-date="01-02 14:42" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-02 14:42</span>
          <span class="news-item-title">伊朗总统称将对侵略者予以有力回击</span>
          <span class="news-value-point">💡 伊朗总统佩泽希齐扬2日就美国和以色列对伊朗发动袭击发表声明说，伊朗将对侵略者予以有力回击，伊朗人民的意志不可战胜</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2027/01-02/10758942.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="据美国有线电视新闻网2日报道，该台分析人士过去数周与美国总统特朗普进行交流后认为，特朗普视重启伊朗战事为“最后一击”，之后特朗普将宣布胜利并撤军回国。" data-title="分析人士称特朗普视重启伊朗战事为“最后一击”" data-date="01-02 14:19" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-02 14:19</span>
          <span class="news-item-title">分析人士称特朗普视重启伊朗战事为“最后一击”</span>
          <span class="news-value-point">💡 据美国有线电视新闻网2日报道，该台分析人士过去数周与美国总统特朗普进行交流后认为，特朗普视重启伊朗战事为“最后一击”，之后特朗普将宣布胜利并撤军…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2027/01-02/10758936.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="伊朗方面2日消息称，伊朗伊斯兰革命卫队海军表示，即刻起，将直接打击违规油轮及其装载点。" data-title="伊朗称将直接打击违规油轮及装载点" data-date="01-02 13:50" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-02 13:50</span>
          <span class="news-item-title">伊朗称将直接打击违规油轮及装载点</span>
          <span class="news-value-point">💡 伊朗方面2日消息称，伊朗伊斯兰革命卫队海军表示，即刻起，将直接打击违规油轮及其装载点</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2027/01-02/10758909.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网成都1月2日电 题：郭弘扬：见证台湾青年在川创业之变" data-title="郭弘扬：见证台湾青年在川创业之变" data-date="01-02 13:38" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-02 13:38</span>
          <span class="news-item-title">郭弘扬：见证台湾青年在川创业之变</span>
          <span class="news-value-point">💡 中新网成都1月2日电 题：郭弘扬：见证台湾青年在川创业之变</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2027/01/01/us/politics/trump-iran-strikes-end-game.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="特朗普总统将国家带回了与伊朗的战争，但没有解释这一轮行动将如何实现前几轮轰炸未能实现的目标。" data-title="Massive Strikes in Iran and Trump’s Unclear End Game" data-date="01-02 13:03" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">01-02 13:03</span>
          <span class="news-item-title">伊朗的大规模罢工和特朗普不明朗的最终目标</span>
          <span class="news-item-title-en">Massive Strikes in Iran and Trump’s Unclear End Game</span>
          <span class="news-value-point">💡 特朗普总统将国家带回了与伊朗的战争，但没有解释这一轮行动将如何实现前几轮轰炸未能实现的目标</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2027/01-02/10758903.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网1月2日电 题：从习近平新年贺词里，世界读懂汉字的“人”" data-title="习言道｜从习近平新年贺词里，世界读懂汉字的“人”" data-date="01-02 12:52" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-02 12:52</span>
          <span class="news-item-title">习言道｜从习近平新年贺词里，世界读懂汉字的“人”</span>
          <span class="news-value-point">💡 中新网1月2日电 题：从习近平新年贺词里，世界读懂汉字的“人”</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2027/01-02/10758891.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="过去一个多世纪，在中国共产党领导下，中国取得了举世瞩目的发展成就，为国际社会深入了解中国的发展历程及其政党制度和治理模式提供了契机。要理解中国共产党何以引领中国乘风破浪，走向现代化、国家富强和民族复兴，一个重要切入点是观察其如何加强自身建设。" data-title="中国共产党在奋斗中保持前行的活力（国际论坛）" data-date="01-02 12:36" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-02 12:36</span>
          <span class="news-item-title">中国共产党在奋斗中保持前行的活力（国际论坛）</span>
          <span class="news-value-point">💡 过去一个多世纪，在中国共产党领导下，中国取得了举世瞩目的发展成就，为国际社会深入了解中国的发展历程及其政党制度和治理模式提供了契机</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2027/01-02/10758890.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="时序流转，岁华新至。世界各地的人们迎来2027年。" data-title="国际锐评丨勇毅前行的中国 为2027年的世界注入更多确定性" data-date="01-02 12:35" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-02 12:35</span>
          <span class="news-item-title">国际锐评丨勇毅前行的中国 为2027年的世界注入更多确定性</span>
          <span class="news-value-point">💡 时序流转，岁华新至</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2027/01-02/10758885.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="制作：陈泉伊 王宇峰 岳小乔 贾雪 余秋雨" data-title="一图知政｜新年贺词里提到哪些事" data-date="01-02 12:35" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-02 12:35</span>
          <span class="news-item-title">一图知政｜新年贺词里提到哪些事</span>
          <span class="news-value-point">💡 制作：陈泉伊 王宇峰 岳小乔 贾雪 余秋雨</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">14 条</span>
    </div>
        <a class="news-item" href="https://www.ithome.com/1/050/968.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 1 月 2 日消息，马斯克于当地时间 1 月 1 日宣布，Grok 5 Beta 的测试规模正从 1000 人扩大至 1 万人，团队每天都会多次修复 Bug，本周晚些时候还将为大家带来更好的游戏画面和音效。与此同时，首批开发者及测试用户的体验反馈也陆续出炉。Epic Games 创始人兼 CEO 蒂姆 · 斯威尼（Tim Sweeney）今日在 X 平台上分享了自己的使用感受，马斯克随后转发了这条帖文。斯威尼表示，Grok 5 比谷歌 Gemini 4 Neon 速度略快，而可靠性则高出不少，同样擅长简明扼要地解释高层次推理过程，而非罗列大量事实和公式。就目前的体验而言，其智能水平与 Opus 5.6 和 Astra 6.3 相当，速度却约为后两者的 3 倍之高。在 3D 编程盲测" data-title="Grok 5 首批 3D 编程盲测成绩力压Opus 5.6、GPT-6.3 登顶：马斯克宣布扩大 10 倍内测规模，Epic CEO 称其比谷歌 Gemini 4 Neon 更可靠" data-date="01-02 16:27" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">01-02 16:27</span>
          <span class="news-item-title">Grok 5 首批 3D 编程盲测成绩力压Opus 5.6、GPT-6.3 登顶：马斯克宣布扩大 10 倍内测规模，Epic CEO 称其比谷歌 Gemini 4 Neon 更可靠</span>
          <span class="news-value-point">💡 IT之家 1 月 2 日消息，马斯克于当地时间 1 月 1 日宣布，Grok 5 Beta 的测试规模正从 1000 人扩大至 1 万人，团队每…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/050/961.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 1 月 2 日消息，据《金融时报》当地时间 2026 年 12 月 28 日报道，OpenAI 正在冲刺 2027 年上半年的 IPO 计划，但部分投资人已私下讨论更换首席执行官萨姆 · 奥尔特曼（Sam Altman）的可能性，联合创始人兼总裁格雷格 · 布罗克曼（Greg Brockman）被视为最有可能的接班人。一位风险投资人向《金融时报》表示：“萨姆不受信任。如果公司想要重建信任，就需要一张新面孔。”另一位与 OpenAI 管理层关系密切的投资人则认为，公司现阶段需要创始人亲自担当重任。与此同时，OpenAI 的亏损仍在扩大。The Information 在 2026 年 11 月曾报道，2026 年第三季度营收环比增长近 50%，达到 100 亿美元（IT之家注：现汇率" data-title="OpenAI 被曝单季亏损 135 亿美元，有投资人私下讨论换掉 CEO 奥尔特曼" data-date="01-02 15:38" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">01-02 15:38</span>
          <span class="news-item-title">OpenAI 被曝单季亏损 135 亿美元，有投资人私下讨论换掉 CEO 奥尔特曼</span>
          <span class="news-value-point">💡 IT之家 1 月 2 日消息，据《金融时报》当地时间 2026 年 12 月 28 日报道，OpenAI 正在冲刺 2027 年上半年的 IPO…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/gpus/amds-next-gen-rdna-5-gpus-could-pack-3x-the-compute-units-of-the-flagship-rx-9070-xt-latest-adrenalin-driver-reportedly-leaves-room-for-up-to-192" target="_blank" rel="noopener" data-cat="keji" data-summary="据报道，AMD 的 Adrenalin 26.12.1 驱动程序允许 RDNA 5 上有 12 个着色器引擎，这足以让下一代 GPU 理论上拥有 192 个计算单元。" data-title="AMD’s next-gen RDNA 5 GPUs could pack 3X the compute units of the flagship RX 9070 XT — latest Adrenalin driver reportedly leaves room for up to 192" data-date="01-02 03:10" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">01-02 03:10</span>
          <span class="news-item-title">AMD 的下一代 RDNA 5 GPU 的计算单元数量可能是旗舰级 RX 9070 XT 的 3 倍——据报道，最新的 Adrenalin 驱动程序留出了最多 192 个计算单元的空间</span>
          <span class="news-item-title-en">AMD’s next-gen RDNA 5 GPUs could pack 3X the compute units of the flagship RX 9070 XT — latest Adrenalin driver reportedly leaves room for up to 192</span>
          <span class="news-value-point">💡 据报道，AMD 的 Adrenalin 26.12.1 驱动程序允许 RDNA 5 上有 12 个着色器引擎，这足以让下一代 GPU 理论上拥有…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/amds-ryzen-7-7800x3d-drops-to-usd329-at-amazon-hitting-the-lowest-price-since-november-get-usd120-off-one-of-the-best-gaming-cpus-on-am5" target="_blank" rel="noopener" data-cat="keji" data-summary="锐龙7 7800X3D仍然是一款性能出众的CPU，现在您可享受120美元的优惠。" data-title="AMD&#39;s Ryzen 7 7800X3D drops to $329 at Amazon, hitting the lowest price since November" data-date="01-02 02:20" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">01-02 02:20</span>
          <span class="news-item-title">AMD的Ryzen 7 7800X3D在亚马逊降至329美元，创下自11月以来的最低价格</span>
          <span class="news-item-title-en">AMD's Ryzen 7 7800X3D drops to $329 at Amazon, hitting the lowest price since November</span>
          <span class="news-value-point">💡 锐龙7 7800X3D仍然是一款性能出众的CPU，现在您可享受120美元的优惠</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/policy/china-releases-full-ai-law-draft-enables-retaliation-against-foreign-restrictions-proposed-rules-allow-beijing-and-state-departments-to-tighten-llm-guardrails-regulate-offshore-providers" target="_blank" rel="noopener" data-cat="keji" data-summary="该人工智能法律草案包含81条，旨在成为中国关于该技术的总体法律框架。" data-title="China releases full AI law draft, enables retaliation against foreign restrictions — proposed rules allow Beijing and State departments to tighten LLM guardrails, regulate offshore providers" data-date="01-02 02:02" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">01-02 02:02</span>
          <span class="news-item-title">中国发布完整版人工智能法律草案，允许对外国限制措施采取反制措施——拟议的规则允许北京和各部委收紧对大语言模型（LLM）的监管，并对境外提供商进行监管。</span>
          <span class="news-item-title-en">China releases full AI law draft, enables retaliation against foreign restrictions — proposed rules allow Beijing and State departments to tighten LLM guardrails, regulate offshore providers</span>
          <span class="news-value-point">💡 该人工智能法律草案包含81条，旨在成为中国关于该技术的总体法律框架</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/ai-artificial-intelligence/1063985/anthropic-claude-chat-location-data-sift" target="_blank" rel="noopener" data-cat="keji" data-summary="Anthropic表示，其“无意中”将Claude聊天标题和位置数据发送给了第三方欺诈防范平台Sift，且已持续两年多。Anthropic 在周五的更新中写道：“Sift 不需要所有这些数据，我们也不应该" data-title="Anthropic says it ‘unintentionally’ sent chat and location data to a third party" data-date="01-02 00:56" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">01-02 00:56</span>
          <span class="news-item-title">Anthropic表示“无意中”将聊天和位置数据发送给了第三方</span>
          <span class="news-item-title-en">Anthropic says it ‘unintentionally’ sent chat and location data to a third party</span>
          <span class="news-value-point">💡 Anthropic表示，其“无意中”将Claude聊天标题和位置数据发送给了第三方欺诈防范平台Sift，且已持续两年多</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2027/01/01/nyregion/mamdani-campaign-promises-report-card.html" target="_blank" rel="noopener" data-cat="keji" data-summary="佐兰·马姆达尼市长曾承诺，在担任市长期间将“不断改善”纽约市民的生活。他兑现了一些竞选承诺，但放弃了其他承诺。" data-title="Mamdani Ran on Big Promises. How Has He Done So Far?" data-date="01-02 00:54" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">01-02 00:54</span>
          <span class="news-item-title">马姆达尼竞选时许下宏大承诺。到目前为止，他做得怎么样？</span>
          <span class="news-item-title-en">Mamdani Ran on Big Promises. How Has He Done So Far?</span>
          <span class="news-value-point">💡 佐兰·马姆达尼市长曾承诺，在担任市长期间将“不断改善”纽约市民的生活</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/anthropics-ongoing-privacy-firestorm-tests-the-case-for-locally-run-ai-2027-sets-the-stage-for-a-fierce-battle-between-open-weights-and-cloud-models" target="_blank" rel="noopener" data-cat="keji" data-summary="Anthropic持续不断的隐私风波引发了一个重要问题，而这个问题又陷入了监管官僚主义的泥潭。投资本地人工智能系统是否值得？" data-title="Anthropic&#39;s ongoing privacy firestorm tests the case for locally run AI" data-date="01-02 00:20" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">01-02 00:20</span>
          <span class="news-item-title">Anthropic持续不断的隐私风波正在考验本地运行人工智能的案例</span>
          <span class="news-item-title-en">Anthropic's ongoing privacy firestorm tests the case for locally run AI</span>
          <span class="news-value-point">💡 Anthropic持续不断的隐私风波引发了一个重要问题，而这个问题又陷入了监管官僚主义的泥潭</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/050/845.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 1 月 1 日消息，据日本媒体 AKIBA PC Hotline! 今日报道，AMD 高管确认 2027 年将继续延长 AM4 平台支持，并扩大入门级处理器产品阵容，同时继续布局游戏、创作和 AI 等市场。AMD 日本公司组件渠道（APJ）售前负责人佐藤美明在采访中表示，AMD 将继续提供适合游戏、创作和 AI 等不同需求的产品，并通过延长 AM4 插槽支持、扩充低端产品阵容，让用户继续升级和完善 PC。在处理器方面，他还特别推荐了面向 AM4 平台的 R5 5500F，以及面向 AM5 平台的 R5 7500F。前者采用 Zen 3 架构，兼容 DDR4 内存，可供现有 AM4 用户升级时考虑。在 AM4 产品方面，R5 5500F 是 AMD 于 2026 年 9 月最新推出的" data-title="DDR5 太贵：AMD 宣布让 AM4 再战一年，2027 继续支持并扩充入门级 CPU 产品线" data-date="01-01 23:44" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">01-01 23:44</span>
          <span class="news-item-title">DDR5 太贵：AMD 宣布让 AM4 再战一年，2027 继续支持并扩充入门级 CPU 产品线</span>
          <span class="news-value-point">💡 IT之家 1 月 1 日消息，据日本媒体 AKIBA PC Hotline! 今日报道，AMD 高管确认 2027 年将继续延长 AM4 平台支…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/050/841.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 1 月 1 日消息，自从苹果 2020 年开始逐渐用 Apple Silicon 替代英特尔 CPU 后，苹果就为 macOS 移除了其原生外接显卡的能力（最新 macOS 27 不再支持任何英特尔机型）。现在，有开发者借助第三方显卡驱动，成功让搭载 Apple Silicon 芯片的 Mac 实现外接显卡（eGPU）支持。当地时间 2026 年 12 月 31 日，美国开发者 Jeff Geerling 在个人博客发布了其 Windfall 项目，并展示了外置显卡在 Mac 上的实际运行效果。与此前只能用于部分 AI 计算任务的方案不同，该项目还支持通过外置显卡渲染 macOS 桌面、硬件视频编解码以及多显示器输出。在此之前，苹果 Mac 仅有配备雷雳 3（Thunderbolt" data-title="第三方开发者让苹果芯片 Mac 时隔多年重获外接显卡支持，M4 Mac mini + 英伟达 RTX PRO 6000 跑分逼近 M5 Ultra" data-date="01-01 23:16" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">01-01 23:16</span>
          <span class="news-item-title">第三方开发者让苹果芯片 Mac 时隔多年重获外接显卡支持，M4 Mac mini + 英伟达 RTX PRO 6000 跑分逼近 M5 Ultra</span>
          <span class="news-value-point">💡 IT之家 1 月 1 日消息，自从苹果 2020 年开始逐渐用 Apple Silicon 替代英特尔 CPU 后，苹果就为 macOS 移除了…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/googles-tpus-emerge-as-nvidias-chief-rival-in-the-ai-race-with-over-25-percent-of-compute-in-mid-2026-report-claims-the-green-team-slid-slightly-but-still-provided-over-62-percent-of-ai-compute" target="_blank" rel="noopener" data-cat="keji" data-summary="根据Epoch AI的市场份额估算，到2026年中期，谷歌的TPU将占据超过四分之一的AI计算能力，成为英伟达市场主导地位的主要竞争对手。" data-title="Google&#39;s TPUs emerge as Nvidia&#39;s chief rival in the AI race with over 25% of compute in mid" data-date="01-01 23:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">01-01 23:00</span>
          <span class="news-item-title">在人工智能竞赛中，谷歌的TPU已成为英伟达的主要竞争对手，在中端市场占有超过25%的计算份额。</span>
          <span class="news-item-title-en">Google's TPUs emerge as Nvidia's chief rival in the AI race with over 25% of compute in mid</span>
          <span class="news-value-point">💡 根据Epoch AI的市场份额估算，到2026年中期，谷歌的TPU将占据超过四分之一的AI计算能力，成为英伟达市场主导地位的主要竞争对手</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2027/01/520632.html" target="_blank" rel="noopener" data-cat="keji" data-summary="全模态大模型企业爱思科技（Agnes AI）正式发布 Agnes 3.1 系列大模型" data-title="爱思科技发布Agnes 3.1系列大模型，全面提升3D建模、许愿式编程与长程编程能力" data-date="01-01 22:33" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">01-01 22:33</span>
          <span class="news-item-title">爱思科技发布Agnes 3.1系列大模型，全面提升3D建模、许愿式编程与长程编程能力</span>
          <span class="news-value-point">💡 全模态大模型企业爱思科技（Agnes AI）正式发布 Agnes 3.1 系列大模型</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2027/01-01/10758748.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="“‘新新三样’擦亮中国名片”，在2027年新年贺词里，习近平总书记点赞以人工智能、机器人、创新药为代表的中国创新产业。" data-title="学习手记·聆听新年贺词｜“新新三样”擦亮中国名片" data-date="01-01 21:58" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-01 21:58</span>
          <span class="news-item-title">学习手记·聆听新年贺词｜“新新三样”擦亮中国名片</span>
          <span class="news-value-point">💡 “‘新新三样’擦亮中国名片”，在2027年新年贺词里，习近平总书记点赞以人工智能、机器人、创新药为代表的中国创新产业</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/policy/1062472/state-tech-ai-laws-2027" target="_blank" rel="noopener" data-cat="keji" data-summary="截至今日，许多州的人工智能和社交媒体用户正生活在新规之下，这些新规旨在限制在线心理健康危害、不断上涨的能源成本、未披露的人工智能深度伪造等。这些法律包括禁止向儿童提供基于算法的社交媒体信息流，以及……" data-title="Meet the new tech laws of 2027" data-date="01-01 21:00" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">01-01 21:00</span>
          <span class="news-item-title">了解2027年的新科技法律</span>
          <span class="news-item-title-en">Meet the new tech laws of 2027</span>
          <span class="news-value-point">💡 截至今日，许多州的人工智能和社交媒体用户正生活在新规之下，这些新规旨在限制在线心理健康危害、不断上涨的能源成本、未披露的人工智能深度伪造等</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cv1jj5w51450o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="周五不敌利兹联，让埃弗顿遭遇九连败，球迷纷纷发泄怒火——主教练大卫·莫耶斯能否扭转乾坤？" data-title="Moyes &#39;knows Everton DNA&#39; - but can he stop their slump?" data-date="01-02 07:51" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">01-02 07:51</span>
          <span class="news-item-title">莫耶斯“了解埃弗顿的基因”，但他能阻止球队的颓势吗？</span>
          <span class="news-item-title-en">Moyes 'knows Everton DNA' - but can he stop their slump?</span>
          <span class="news-value-point">💡 周五不敌利兹联，让埃弗顿遭遇九连败，球迷纷纷发泄怒火——主教练大卫·莫耶斯能否扭转乾坤</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13629103/premier-league-predictions-jones-knows-best-bets-leeds-vs-everton-live-on-friday-night-football" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="我们的顶级投注顾问刘易斯·琼斯（又名Jones Knows）提供他对英超联赛的分析和投注见解。" data-title="PL Predictions: How will your team fare this weekend?" data-date="01-02 07:20" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">01-02 07:20</span>
          <span class="news-item-title">PL预测：您的团队本周末的表现如何？</span>
          <span class="news-item-title-en">PL Predictions: How will your team fare this weekend?</span>
          <span class="news-value-point">💡 我们的顶级投注顾问刘易斯·琼斯（又名Jones Knows）提供他对英超联赛的分析和投注见解</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cm200xdy25yzo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="阿森纳主教练米克尔·阿尔特塔表示，中场球员德克兰·赖斯是球队的“温度调节器”。" data-title="Key man Rice is Arsenal&#39;s &#39;thermostat&#39;, says Arteta" data-date="01-02 07:17" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">01-02 07:17</span>
          <span class="news-item-title">阿尔特塔表示，关键球员赖斯是阿森纳的“温度调节器”</span>
          <span class="news-item-title-en">Key man Rice is Arsenal's 'thermostat', says Arteta</span>
          <span class="news-value-point">💡 阿森纳主教练米克尔·阿尔特塔表示，中场球员德克兰·赖斯是球队的“温度调节器”</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/darts/news/12040/13629252/luke-littler-reveals-doubts-over-premier-league-darts-2027-participation-after-reaching-world-championship-semi-finals" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="卢克·利特勒正在考虑效仿格温·普莱斯，退出今年的英超联赛。" data-title="Littler reveals doubts over Premier League Darts participation" data-date="01-02 07:11" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">01-02 07:11</span>
          <span class="news-item-title">利特勒对参加英超飞镖赛表示疑虑</span>
          <span class="news-item-title-en">Littler reveals doubts over Premier League Darts participation</span>
          <span class="news-value-point">💡 卢克·利特勒正在考虑效仿格温·普莱斯，退出今年的英超联赛</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/crgqq3ny2q4no?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="利兹联队前锋多米尼克·卡尔弗特-勒温表示，当他在2025年离开埃弗顿时，他的家人曾收到死亡威胁。" data-title="My family received death threats" data-date="01-02 07:00" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">01-02 07:00</span>
          <span class="news-item-title">我的家人曾收到死亡威胁</span>
          <span class="news-item-title-en">My family received death threats</span>
          <span class="news-value-point">💡 利兹联队前锋多米尼克·卡尔弗特-勒温表示，当他在2025年离开埃弗顿时，他的家人曾收到死亡威胁</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13628882/bukayo-saka-arsenal-boss-mikel-arteta-reveals-england-forward-could-return-from-injury-against-ipswich-on-saturday" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="据主教练米克尔·阿尔特塔透露，阿森纳前锋布卡约·萨卡有望在周六枪手对阵伊普斯维奇的比赛中伤愈复出。" data-title="Arteta: Saka closing in on Arsenal return against Ipswich" data-date="01-02 06:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">01-02 06:30</span>
          <span class="news-item-title">阿尔特塔：萨卡即将回归阿森纳，对阵伊普斯维奇</span>
          <span class="news-item-title-en">Arteta: Saka closing in on Arsenal return against Ipswich</span>
          <span class="news-value-point">💡 据主教练米克尔·阿尔特塔透露，阿森纳前锋布卡约·萨卡有望在周六枪手对阵伊普斯维奇的比赛中伤愈复出</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13353569/leeds-united-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Leeds latest: Champions League hopes &#39;a reality&#39; - but where will Leeds finish?" data-title="Leeds latest: Champions League hopes &#39;a reality&#39; - but where will Leeds finish?" data-date="01-02 06:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">01-02 06:30</span>
          <span class="news-item-title">利兹联最新消息：欧冠希望“成真”——但利兹联将排名第几？</span>
          <span class="news-item-title-en">Leeds latest: Champions League hopes 'a reality' - but where will Leeds finish?</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13629242/dominic-calvert-lewin-leeds-striker-says-goal-against-everton-was-about-more-than-football-after-death-threats" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="利兹联前锋多米尼克·卡尔弗特-勒温表示，他在对阵前俱乐部埃弗顿时打进的进球“不仅仅是足球”，此前他透露，在离开太妃糖后，他曾收到死亡威胁，这给他带来了沉重的心理负担。" data-title="Calvert-Lewin: Scoring against Everton was about more than football" data-date="01-02 06:17" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">01-02 06:17</span>
          <span class="news-item-title">卡尔弗特-勒温：攻破埃弗顿球门不仅仅是足球</span>
          <span class="news-item-title-en">Calvert-Lewin: Scoring against Everton was about more than football</span>
          <span class="news-value-point">💡 利兹联前锋多米尼克·卡尔弗特-勒温表示，他在对阵前俱乐部埃弗顿时打进的进球“不仅仅是足球”，此前他透露，在离开太妃糖后，他曾收到死亡威胁，这给他…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13629242/dominic-calvert-lewin-leeds-striker-says-goal-against-everton-was-about-more-than-football-after-death-threats" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="利兹联前锋多米尼克·卡尔弗特-勒温表示，他在对阵前俱乐部埃弗顿时打进的进球“不仅仅是足球”，此前他透露，在离开太妃糖后，他曾收到死亡威胁，这给他带来了沉重的心理负担。" data-title="Calvert-Lewin: Scoring against Everton was about more than football" data-date="01-02 06:17" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">01-02 06:17</span>
          <span class="news-item-title">卡尔弗特-勒温：攻破埃弗顿球门不仅仅是足球</span>
          <span class="news-item-title-en">Calvert-Lewin: Scoring against Everton was about more than football</span>
          <span class="news-value-point">💡 利兹联前锋多米尼克·卡尔弗特-勒温表示，他在对阵前俱乐部埃弗顿时打进的进球“不仅仅是足球”，此前他透露，在离开太妃糖后，他曾收到死亡威胁，这给他…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/leeds-united-vs-everton/report/559629" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="多米尼克·卡尔弗特-勒温在对阵老东家的比赛中大放异彩，利兹联以 3-1 的比分轻松击败埃弗顿。在那场比赛中，乔丹·皮克福德的表现也说明了为什么他在英格兰队门将的排名中落后于队友詹姆斯·特拉福德。" data-title="Calvert-Lewin shines as Leeds beat Everton on poor night for Pickford" data-date="01-02 06:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">01-02 06:00</span>
          <span class="news-item-title">皮克福德表现糟糕，卡尔弗特-勒温大放异彩，利兹联击败埃弗顿</span>
          <span class="news-item-title-en">Calvert-Lewin shines as Leeds beat Everton on poor night for Pickford</span>
          <span class="news-value-point">💡 多米尼克·卡尔弗特-勒温在对阵老东家的比赛中大放异彩，利兹联以 3-1 的比分轻松击败埃弗顿</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025492/man-utd-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Man Utd latest: Would you sell Amad to AC Milan? Have your say!" data-title="Man Utd latest: Would you sell Amad to AC Milan? Have your say!" data-date="01-02 04:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">01-02 04:00</span>
          <span class="news-item-title">曼联最新消息：您会把阿马德卖给AC米兰吗？发表您的看法！</span>
          <span class="news-item-title-en">Man Utd latest: Would you sell Amad to AC Milan? Have your say!</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/burnley-vs-sheffield-united/live/560788" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Championship round-up: Leaders Boro crush Preston; WBA beat Stoke to go second" data-title="Championship round-up: Leaders Boro crush Preston; WBA beat Stoke to go second" data-date="01-02 03:50" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">01-02 03:50</span>
          <span class="news-item-title">英冠联赛综述：领头羊米德尔斯堡大胜普雷斯顿；西布朗击败斯托克城，升至第二名</span>
          <span class="news-item-title-en">Championship round-up: Leaders Boro crush Preston; WBA beat Stoke to go second</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025497/chelsea-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Chelsea latest: &#39;Roma in talks to sign Garnacho&#39;" data-title="Chelsea latest: &#39;Roma in talks to sign Garnacho&#39;" data-date="01-02 03:28" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">01-02 03:28</span>
          <span class="news-item-title">切尔西最新消息：“罗马正在商谈签下加纳乔”</span>
          <span class="news-item-title-en">Chelsea latest: 'Roma in talks to sign Garnacho'</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/12476234/transfer-centre-live-football-transfer-news-updates-and-rumours" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Transfer Centre LIVE! AC Milan approach Man Utd for Amad" data-title="Transfer Centre LIVE! AC Milan approach Man Utd for Amad" data-date="01-02 02:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">01-02 02:30</span>
          <span class="news-item-title">转会中心直播！AC米兰向曼联求购阿马德</span>
          <span class="news-item-title-en">Transfer Centre LIVE! AC Milan approach Man Utd for Amad</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/leeds-united-vs-everton/live/559629" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Leeds go in front early on vs Everton LIVE!" data-title="Leeds go in front early on vs Everton LIVE!" data-date="01-02 02:28" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">01-02 02:28</span>
          <span class="news-item-title">利兹联对阵埃弗顿，早早取得领先！直播中！</span>
          <span class="news-item-title-en">Leeds go in front early on vs Everton LIVE!</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.ithome.com/1/050/967.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 1 月 2 日消息，1 月 1 日 7 时 35 分，由国家广播电视总局指导，中国广电牵头建设运营的中国流媒体电视平台暨产品“新视界”，在北京、上海、江苏、浙江、广东、重庆、四川、新疆、河北 9 个省（自治区、直辖市）的有线电视网络正式上线。试点地区有线电视智能双向终端用户通过机顶盒首页“新视界”入口即可收看，无需额外付费。观看体验方面，“新视界”延续了传统电视开机即看、轻松换台的收视习惯，同时融入流媒体灵活自主的观看方式。部分频道支持看全集功能，观众可以根据自己的时间安排和观看习惯，自由掌握收视进度。IT之家附首批上线 24 路全国流媒体电视频道：北京台健康类“养生堂”频道河北台慢直播类“看燕赵”频道上海台“东方综艺”“山河文脉”“文博风华”“这就是中国”“动画天地”“美食与生活" data-title="中国广电“新视界”流媒体电视开播：京冀江浙沪等九省试点，24 路频道免费看" data-date="01-02 16:22" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">01-02 16:22</span>
          <span class="news-item-title">中国广电“新视界”流媒体电视开播：京冀江浙沪等九省试点，24 路频道免费看</span>
          <span class="news-value-point">💡 IT之家 1 月 2 日消息，1 月 1 日 7 时 35 分，由国家广播电视总局指导，中国广电牵头建设运营的中国流媒体电视平台暨产品“新视界”…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2027/01-02/10758973.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网温州1月2日电(周健 杨昕 潘道阳)一元复始，万象更新。2027年元旦，浙江温州洞头区半屏海峡上，一场属于勇敢者的“迎新之约”火热上演——130余名来自全国各地的冬泳爱好者纵身跃入凛冽海水，劈波斩浪、跨海迎新。据悉，这已是中国·洞头横渡半屏海峡冬泳邀请赛走过的第二十个年头。" data-title="“跨海迎新”二十载 浙江洞头以“赛事热”点燃“文旅热”" data-date="01-02 16:06" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-02 16:06</span>
          <span class="news-item-title">“跨海迎新”二十载 浙江洞头以“赛事热”点燃“文旅热”</span>
          <span class="news-value-point">💡 中新网温州1月2日电(周健 杨昕 潘道阳)一元复始，万象更新</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/050/965.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 1 月 2 日消息，vivo Y700 Pro 轻享版今日在京东等平台开启预约，将于 1 月 5 日 19:00 发布，新机提供丝绒黑、飞羽金两款配色以及 8GB+256GB 一个存储版本。商品页面暂未公布新机的规格信息，不过官网宣传页透露了部分信息。vivo Y700 Pro 轻享版后置双 5000 万像素镜头，搭载天玑 7400 满血版处理器，机身正面配备 1.5K 悦目护眼屏，支持 IP68+IP69 防水。1 月 5 日与这款新机一同发布的，还有 vivo Y700 Pro Max 手机。该机采用超耐摔微晶玻璃 + 航空铝金属中框；12300mAh 抗极寒蓝海电池，采用第二代半固态技术；寰宇增强通信 5.0，行业首创信号雷达图。关于 vivo Y700 Pro 系列手机的更" data-title="vivo Y700 Pro 轻享版上架预约：天玑 7400 满血版，1 月 5 日发布" data-date="01-02 16:04" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">01-02 16:04</span>
          <span class="news-item-title">vivo Y700 Pro 轻享版上架预约：天玑 7400 满血版，1 月 5 日发布</span>
          <span class="news-value-point">💡 IT之家 1 月 2 日消息，vivo Y700 Pro 轻享版今日在京东等平台开启预约，将于 1 月 5 日 19:00 发布，新机提供丝绒黑…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/050/964.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 1 月 2 日消息，当地时间 1 月 1 日，据外媒 motor1 报道，通用汽车新近公布的一项专利申请显示，方向盘上的控制模块可以像积木一样拆装。这项专利名为《具有可互换功能的车辆方向盘》，为方向盘设计了多个接口，可供用户装入可拆卸的模块外壳、按键、操纵杆、旋钮甚至小型触摸屏。各个模块之间可以自由替换，能控制的也远不止车机。该专利申请于去年 12 月 24 日公布，现已通过审查，尚待正式授权。根据专利文件，除了调节音量、开关座椅加热外，方向盘上的模块能实现何种具体功能，取决于用户往接口里装了什么。音响、空调、巡航控制自不必说，甚至连转向、加速和刹车都能交给一个模块控制。模块与车辆之间也不一定要靠接线通信。除了通过实体针脚连接，通用还提供了 Wi-Fi、蓝牙、NFC 和红外线等多种" data-title="通用汽车新专利主打“我的方向盘我做主”：可更换模块让油门、刹车都能用手控制" data-date="01-02 16:04" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">01-02 16:04</span>
          <span class="news-item-title">通用汽车新专利主打“我的方向盘我做主”：可更换模块让油门、刹车都能用手控制</span>
          <span class="news-value-point">💡 IT之家 1 月 2 日消息，当地时间 1 月 1 日，据外媒 motor1 报道，通用汽车新近公布的一项专利申请显示，方向盘上的控制模块可以像…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2027/01-02/10758972.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网台州1月2日电(周健 张怡 缪安娜)元旦假期，位于浙江台州黄岩区高桥街道下浦郑村的喜洋洋萌宠亲子乐园正式开园，蹦床、滑梯、秋千、攀岩墙等游乐设施错落排布，孩子们的欢声笑语此起彼伏。" data-title="（乡村行·看振兴）多方联营激活沉睡资源 浙江黄岩乡村空间绽放新“钱景”" data-date="01-02 16:02" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-02 16:02</span>
          <span class="news-item-title">（乡村行·看振兴）多方联营激活沉睡资源 浙江黄岩乡村空间绽放新“钱景”</span>
          <span class="news-value-point">💡 中新网台州1月2日电(周健 张怡 缪安娜)元旦假期，位于浙江台州黄岩区高桥街道下浦郑村的喜洋洋萌宠亲子乐园正式开园，蹦床、滑梯、秋千、攀岩墙等游…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2027/01-02/10758970.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网哈尔滨1月2日电 (记者 王琳)1月2日，天池·2027年黑龙江省茶艺师职业技能竞赛在哈尔滨开幕。来自全省各地的茶协、茶院、茶馆、茶企、各支持单位的代表，大赛裁判员、总决赛参赛选手以及观众齐聚现场，共赴一场茶香雅集。" data-title="2027年黑龙江省茶艺师职业技能竞赛在哈尔滨开幕" data-date="01-02 15:58" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-02 15:58</span>
          <span class="news-item-title">2027年黑龙江省茶艺师职业技能竞赛在哈尔滨开幕</span>
          <span class="news-value-point">💡 中新网哈尔滨1月2日电 (记者 王琳)1月2日，天池·2027年黑龙江省茶艺师职业技能竞赛在哈尔滨开幕</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/050/963.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 1 月 2 日消息，飞利浦 15.6 英寸便携显示器 16B1P3300A 现已开售，售价 549 元。这款便携显示器搭载了一块 15.6 英寸 IPS 硬屏面板，分辨率 1920×1080，刷新率 60Hz，对比度 1000:1，亮度 280nits，色域覆盖 45% NTSC，色深 8bit（6bit+FRC），采用全局 DC 调光。这款新品整机重量 0.89kg，最薄处约 6mm，采用一体式联动折叠底座，支持 0° 至 90° 任意角度悬停锁定，附赠专属收纳包。这款显示器内置双 1W 扬声器，配备双 Type-C 65W 接口、mini HDMI 接口与 3.5mm 音频接口，同时背部支持 100mm VESA 壁挂。IT之家附这款产品主要参数如下：京东飞利浦 15.6 英寸" data-title="飞利浦 15.6 英寸便携显示器 16B1P3300A 开售：1080P 60Hz，549 元" data-date="01-02 15:56" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">01-02 15:56</span>
          <span class="news-item-title">飞利浦 15.6 英寸便携显示器 16B1P3300A 开售：1080P 60Hz，549 元</span>
          <span class="news-value-point">💡 IT之家 1 月 2 日消息，飞利浦 15.6 英寸便携显示器 16B1P3300A 现已开售，售价 549 元</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2027/01-02/10758969.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网1月2日电 据“交通运输部”微信公众号消息，2027年1月1日(元旦假期第1日，下同)，全社会跨区域人员流动量20508.3万人次，环比增长1.7%，比2026年同期下降1.2%(以下同比均为与2026年同期比较)。其中：" data-title="元旦假期首日我国交通出行人数超2亿人次" data-date="01-02 15:51" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-02 15:51</span>
          <span class="news-item-title">元旦假期首日我国交通出行人数超2亿人次</span>
          <span class="news-value-point">💡 中新网1月2日电 据“交通运输部”微信公众号消息，2027年1月1日(元旦假期第1日，下同)，全社会跨区域人员流动量20508.3万人次，环比增…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/watch/video/13629294/united-cup-emma-raducanus-brilliant-shot-gets-team-gb-on-their-feet" target="_blank" rel="noopener" data-cat="zonghe" data-summary="在悉尼举行的联合杯比赛中，艾玛·拉杜卡努在战胜黛安·帕里时打出了一记精彩的正手制胜分。" data-title="&#39;Shot of the tournament!&#39; - Raducanu&#39;s brilliance gets Team GB on their feet!" data-date="01-02 15:50" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">01-02 15:50</span>
          <span class="news-item-title">“本届赛事最佳一击！' - 拉杜卡努的精彩表现让英国队士气大振！</span>
          <span class="news-item-title-en">'Shot of the tournament!' - Raducanu's brilliance gets Team GB on their feet!</span>
          <span class="news-value-point">💡 在悉尼举行的联合杯比赛中，艾玛·拉杜卡努在战胜黛安·帕里时打出了一记精彩的正手制胜分</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2027/01/01/us/jetblue-plane-crash-fort-lauderdale.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="周五晚，飞行员宣布进入紧急状态，飞机以机鼻起落架收起的状态降落在劳德代尔堡-好莱坞国际机场，随后有五名乘客被送往医院。" data-title="JetBlue Plane Evacuated in Florida After Landing With Its Nose Gear Up" data-date="01-02 15:31" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">01-02 15:31</span>
          <span class="news-item-title">捷蓝航空飞机在佛罗里达州降落后前起落架未放下，乘客紧急疏散</span>
          <span class="news-item-title-en">JetBlue Plane Evacuated in Florida After Landing With Its Nose Gear Up</span>
          <span class="news-value-point">💡 周五晚，飞行员宣布进入紧急状态，飞机以机鼻起落架收起的状态降落在劳德代尔堡-好莱坞国际机场，随后有五名乘客被送往医院</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/050/958.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 1 月 2 日消息，据中央广播电视总台中国之声今日报道，强制性国家标准《数据安全技术 电子产品信息清除技术要求》（GB 46864—2025）已于 1 月 1 日正式实施，要求回收经营者清除二手电子产品中的用户数据，并在再次销售前验证清除效果。据标准起草人之一、中国电子技术标准化研究院网络安全研究中心测评实验室副主任何延哲介绍，恢复出厂设置只是删除了文件目录，数据仍保存在存储介质中，设备被不法分子拿到后可通过技术手段恢复。新国标据此提出数据覆写、块擦除等清除要求，并将通讯录、应用程序数据、账号口令、缓存数据等纳入应清除范围。对厂商与回收方的主要要求如下：厂商：须提供内置信息清除功能；无法开发的，提供外部清除工具、第三方工具信息或免费清除服务；回收经营者：按存储介质特点执行清除，销售" data-title="恢复出厂设置不等于删干净：回收平台未清除旧手机数据禁止再卖，新国标 1 月 1 日实施" data-date="01-02 15:29" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">01-02 15:29</span>
          <span class="news-item-title">恢复出厂设置不等于删干净：回收平台未清除旧手机数据禁止再卖，新国标 1 月 1 日实施</span>
          <span class="news-value-point">💡 IT之家 1 月 2 日消息，据中央广播电视总台中国之声今日报道，强制性国家标准《数据安全技术 电子产品信息清除技术要求》（GB 46864—2…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/tennis/news/12040/13629276/emma-raducanu-makes-winning-return-for-great-britain-at-united-cup-before-arthur-fery-earns-6-0-6-0-victory" target="_blank" rel="noopener" data-cat="zonghe" data-summary="艾玛·拉杜卡努（Emma Raducanu）在阔别近七个月后重返赛场，赢得了复出后的首场比赛，她表示自己“非常开心”。随后，亚瑟·费里（Arthur Fery）以6-0、6-0的比分横扫对手，为英国队在联合杯上开了一个完美的头。" data-title="Raducanu makes winning return as GB sweep France at United Cup" data-date="01-02 15:15" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">01-02 15:15</span>
          <span class="news-item-title">拉杜卡努强势回归，英国队在联合杯中横扫法国队</span>
          <span class="news-item-title-en">Raducanu makes winning return as GB sweep France at United Cup</span>
          <span class="news-value-point">💡 艾玛·拉杜卡努（Emma Raducanu）在阔别近七个月后重返赛场，赢得了复出后的首场比赛，她表示自己“非常开心”</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/darts/news/12040/13629114/luke-littler-eyes-revenge-over-luke-humphries-in-world-darts-championship-semi-final-showdown" target="_blank" rel="noopener" data-cat="zonghe" data-summary="卢克·利特勒希望在周六的世界飞镖锦标赛半决赛中与卢克·汉弗莱斯交手时“复仇”。" data-title="Littler eyes &#39;revenge&#39; over Humphries in semi" data-date="01-02 15:05" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">01-02 15:05</span>
          <span class="news-item-title">利特勒在半决赛中“复仇”汉弗莱斯</span>
          <span class="news-item-title-en">Littler eyes 'revenge' over Humphries in semi</span>
          <span class="news-value-point">💡 卢克·利特勒希望在周六的世界飞镖锦标赛半决赛中与卢克·汉弗莱斯交手时“复仇”</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2027/01-02/10758893.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新社北京1月2日电 (记者 高凯)“电影、电视、短剧里有人生百味，也有家国大义。越来越多的外国友人品中餐、穿汉服、赏京剧，喜欢上中式美学。中国气韵、现代气派、青春气质，让中华文化在守正创新中光彩熠熠。”中国国家主席习近平二〇二七年新年贺词中，一段关于精神生活的表述于寥寥数语中呈现出极具意涵的可感画面。" data-title="“中式美学”进入新年贺词，跨越山海走向世界" data-date="01-02 13:39" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-02 13:39</span>
          <span class="news-item-title">“中式美学”进入新年贺词，跨越山海走向世界</span>
          <span class="news-value-point">💡 中新社北京1月2日电 (记者 高凯)“电影、电视、短剧里有人生百味，也有家国大义</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2027/01-02/10758913.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网吉林梅河口1月2日电 题：吉林梅河口灾后重建见闻：新居暖意浓 踏实迎新年" data-title="吉林梅河口灾后重建见闻：新居暖意浓 踏实迎新年" data-date="01-02 13:39" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-02 13:39</span>
          <span class="news-item-title">吉林梅河口灾后重建见闻：新居暖意浓 踏实迎新年</span>
          <span class="news-value-point">💡 中新网吉林梅河口1月2日电 题：吉林梅河口灾后重建见闻：新居暖意浓 踏实迎新年</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2027-01-02 16:37（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
