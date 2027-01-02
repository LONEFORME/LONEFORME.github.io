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
      <span>2027-01-02 22:43 抓取更新</span>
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
  <div class="ov-item"><span class="ov-num">7</span><span class="ov-label">独立信源</span></div>
  <div class="ov-item"><span class="ov-num">4</span><span class="ov-label">覆盖频道</span></div>
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×22 · Tom's Hardware×12</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.chinanews.com.cn/gj/2027/01-02/10759117.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="新华社快讯：美国总统特朗普2日在新闻发布会上称，此次对伊朗的军事打击行动规模远远超过“史诗怒火”军事行动初期，已对伊朗构成极其严重且永久性的破坏。" data-title="特朗普称此次对伊打击规模远超“史诗怒火”行动初期" data-date="01-02 22:39" data-source="中国新闻网">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
        <span class="hero-featured-date">🕒 01-02 22:39</span>
      </div>
      <h2 class="hero-featured-title">特朗普称此次对伊打击规模远超“史诗怒火”行动初期</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.tomshardware.com/3d-printing/classic-gta-trilogy-runs-on-a-3d-printers-built-in-screen-with-no-pc-streaming-involved-vice-city-hits-44-75-fps-on-the-snapmaker-u1s-arm-gpu" target="_blank" rel="noopener" data-cat="keji" data-summary="改装者使用 Snapmaker U1 3D 打印机的 Arm Mali-G52 GPU 和 FluidU1 固件运行了《侠盗猎车手 III》、《侠盗猎车手：罪恶都市》和《侠盗猎车手：圣安地列斯》。" data-title="Classic GTA trilogy runs on a 3D printer’s built-in screen with no PC streaming involved" data-date="01-02 22:00" data-source="Tom's Hardware">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
      </div>
      <p class="hero-sub-title">经典《GTA》三部曲在3D打印机的内置屏幕上运行，无需PC流媒体传输</p>
    </a>
    <a class="hero-sub-card" href="https://www.bbc.co.uk/sport/football/articles/c84ggr56pq2do?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="布莱顿在阿梅克斯球场以曼联为代价保持了争夺欧冠资格的势头——以下是他们的评分。" data-title="Who shone on 100th appearance and who was rusty? Brighton v Man Utd player ratings" data-date="01-02 22:28" data-source="BBC">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-bbc">🇬🇧 BBC</span>
      </div>
      <p class="hero-sub-title">谁在第 100 次出场时大放异彩，谁又表现生疏？布莱顿对曼联球员评分</p>
    </a>
    <a class="hero-sub-card" href="https://www.tomshardware.com/gift-guides-seasonal-sales/go-ad-free-on-toms-hardware-in-2027-with-a-premium-subscription-get-bonus-content-long-form-deep-dives-and-access-to-our-benchmarking-database" target="_blank" rel="noopener" data-cat="zonghe" data-summary="随着2027年的到来，还有什么比通过高级订阅让整个Tom&#39;s Hardware网站免广告更好地开启新的一年呢？" data-title="Go ad-free on Tom&#39;s Hardware in 2027 with a Premium subscription" data-date="01-02 22:20" data-source="Tom's Hardware">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
      </div>
      <p class="hero-sub-title">订阅高级会员，2027年在Tom's Hardware上无广告浏览</p>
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
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2027/01-02/10759117.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="新华社快讯：美国总统特朗普2日在新闻发布会上称，此次对伊朗的军事打击行动规模远远超过“史诗怒火”军事行动初期，已对伊朗构成极其严重且永久性的破坏。" data-title="特朗普称此次对伊打击规模远超“史诗怒火”行动初期" data-date="01-02 22:39" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-02 22:39</span>
          <span class="news-item-title">特朗普称此次对伊打击规模远超“史诗怒火”行动初期</span>
          <span class="news-value-point">💡 新华社快讯：美国总统特朗普2日在新闻发布会上称，此次对伊朗的军事打击行动规模远远超过“史诗怒火”军事行动初期，已对伊朗构成极其严重且永久性的破坏</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2027/01-02/10759110.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社阿斯塔纳1月2日电 (记者 单璐)受美国和以色列对伊朗再次发动军事打击影响，中亚多国1月2日往返中东地区的部分航班被取消或延误，一架客机中途备降。" data-title="中东局势升级波及中亚多国航空运输" data-date="01-02 22:36" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-02 22:36</span>
          <span class="news-item-title">中东局势升级波及中亚多国航空运输</span>
          <span class="news-value-point">💡 中新社阿斯塔纳1月2日电 (记者 单璐)受美国和以色列对伊朗再次发动军事打击影响，中亚多国1月2日往返中东地区的部分航班被取消或延误，一架客机中…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2027/01-02/10759109.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社莫斯科1月2日电 俄罗斯外交部2日发表声明，强烈谴责美国和以色列对伊朗实施新一轮军事打击，表示当前军事升级将导致中东地区局势急剧恶化。" data-title="俄外交部发表声明强烈谴责美以对伊朗军事打击" data-date="01-02 22:21" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-02 22:21</span>
          <span class="news-item-title">俄外交部发表声明强烈谴责美以对伊朗军事打击</span>
          <span class="news-value-point">💡 中新社莫斯科1月2日电 俄罗斯外交部2日发表声明，强烈谴责美国和以色列对伊朗实施新一轮军事打击，表示当前军事升级将导致中东地区局势急剧恶化</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2027/01-02/10759113.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="新华社快讯：伊朗媒体2日报道说，美国和以色列当天对伊朗多地发动空袭，造成至少161人死亡。" data-title="美以袭击造成伊朗161人死亡" data-date="01-02 22:20" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-02 22:20</span>
          <span class="news-item-title">美以袭击造成伊朗161人死亡</span>
          <span class="news-value-point">💡 新华社快讯：伊朗媒体2日报道说，美国和以色列当天对伊朗多地发动空袭，造成至少161人死亡</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2027/01-02/10759108.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="美国与以色列于伊朗当地时间2日凌晨对伊发动新一轮大规模军事打击后，各方十几小时内在战场和舆论场上进行了多轮交锋。以色列媒体称伊朗最高领袖已经死亡，但以色列政府发言人表示，此事目前无法确定。" data-title="美以伊战火重燃第一天 以色列评估伊最高领袖是否死亡 伊朗列出更多打击目标" data-date="01-02 21:49" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-02 21:49</span>
          <span class="news-item-title">美以伊战火重燃第一天 以色列评估伊最高领袖是否死亡 伊朗列出更多打击目标</span>
          <span class="news-value-point">💡 美国与以色列于伊朗当地时间2日凌晨对伊发动新一轮大规模军事打击后，各方十几小时内在战场和舆论场上进行了多轮交锋</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2027/01-02/10759092.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="“幸福是每个人心中的美好向往，是点亮千家万户的那盏灯，需要大家一起创造和守护。”二〇二七年新年贺词中，习近平主席殷殷寄语。温暖的话语，如春风雨露，滋润着无数奋斗者的心田。" data-title="让我们带着热爱和期许，一起奔赴2027（望海楼·共读新年贺词 汲取奋进力量）" data-date="01-02 21:22" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-02 21:22</span>
          <span class="news-item-title">让我们带着热爱和期许，一起奔赴2027（望海楼·共读新年贺词 汲取奋进力量）</span>
          <span class="news-value-point">💡 “幸福是每个人心中的美好向往，是点亮千家万户的那盏灯，需要大家一起创造和守护</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2027/01-02/10759082.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="2026年，中国国家主席习近平先后多次复信外国友人。其中，既有相隔万里的“老朋友”，也有热爱中国文化的“年轻一代”，还有“读懂中国之友”的国际前政要和专家学者……一封封书信跨越山海，为国与国交往夯实民意根基，传递出中国愿与世界双向奔赴、相知相亲、共建美好世界的期许。" data-title="【讲习所·2026和合共生】从习主席复信中感悟“以心相交者，成其久远”" data-date="01-02 21:20" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-02 21:20</span>
          <span class="news-item-title">【讲习所·2026和合共生】从习主席复信中感悟“以心相交者，成其久远”</span>
          <span class="news-value-point">💡 2026年，中国国家主席习近平先后多次复信外国友人</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2027/01-02/10759063.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="“2027年将召开党的二十一大”“人民军队还将迎来百年华诞”，聆听习近平主席新年贺词，展望2027，这两件大事引人瞩目。" data-title="此行间·展望2027，新年贺词提到了这两件大事" data-date="01-02 21:19" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-02 21:19</span>
          <span class="news-item-title">此行间·展望2027，新年贺词提到了这两件大事</span>
          <span class="news-value-point">💡 “2027年将召开党的二十一大”“人民军队还将迎来百年华诞”，聆听习近平主席新年贺词，展望2027，这两件大事引人瞩目</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2027/01-02/10759062.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="当今世界变乱交织，各国如何穿越惊涛骇浪、驶向光明未来？2015年在美国西雅图，习近平主席曾以“人”字为喻作答。二〇二七年新年贺词中，习主席再提“人”字是一个相互支撑的形状，表示中国愿同各国一起，立己达人、美美与共、同行大道，推动构建人类命运共同体。" data-title="拾光纪·时隔11年，习主席再提“人”字之喻" data-date="01-02 21:19" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-02 21:19</span>
          <span class="news-item-title">拾光纪·时隔11年，习主席再提“人”字之喻</span>
          <span class="news-value-point">💡 当今世界变乱交织，各国如何穿越惊涛骇浪、驶向光明未来</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2027/01-02/10759061.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="“就业就学怎么样、看病就医难不难、养老托育好不好，我一直惦念着。”新年前夕，习近平总书记发表二〇二七年新年贺词。一句句惦念牵挂，映照着总书记一次次的考察足迹，也落在我们每个“小家”的“热乎日子”里。" data-title="近镜头｜深情的牵挂" data-date="01-02 21:19" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-02 21:19</span>
          <span class="news-item-title">近镜头｜深情的牵挂</span>
          <span class="news-value-point">💡 “就业就学怎么样、看病就医难不难、养老托育好不好，我一直惦念着</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2027/01-02/10759076.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="新年前夕，国家主席习近平通过中央广播电视总台和互联网，发表了二〇二七年新年贺词。" data-title="独家看点丨聆听习近平主席新年贺词 回眸我们共同走过的这一年" data-date="01-02 21:18" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-02 21:18</span>
          <span class="news-item-title">独家看点丨聆听习近平主席新年贺词 回眸我们共同走过的这一年</span>
          <span class="news-value-point">💡 新年前夕，国家主席习近平通过中央广播电视总台和互联网，发表了二〇二七年新年贺词</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2027/01-02/10759070.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="“时序流转，岁华新至。我在北京向大家致以美好的祝福！”" data-title="时政微观察丨聆听新年贺词，凝聚奋发向上的力量" data-date="01-02 21:18" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-02 21:18</span>
          <span class="news-item-title">时政微观察丨聆听新年贺词，凝聚奋发向上的力量</span>
          <span class="news-value-point">💡 “时序流转，岁华新至</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2027/01-02/10759099.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="多家外媒2026年12月31日刊文指出，美国禁止中国汽车进入美国市场，最终损害的是美国消费者。" data-title="全球媒体聚焦 | 外媒：这项禁令最终损害的是美国消费者" data-date="01-02 21:14" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-02 21:14</span>
          <span class="news-item-title">全球媒体聚焦 | 外媒：这项禁令最终损害的是美国消费者</span>
          <span class="news-value-point">💡 多家外媒2026年12月31日刊文指出，美国禁止中国汽车进入美国市场，最终损害的是美国消费者</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2027/01-02/10759097.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网记者 王宗汉" data-title="东西问｜美以再袭已成废墟的米纳卜小学，“播种风的人，收获的将是风暴”" data-date="01-02 21:08" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-02 21:08</span>
          <span class="news-item-title">东西问｜美以再袭已成废墟的米纳卜小学，“播种风的人，收获的将是风暴”</span>
          <span class="news-value-point">💡 中新网记者 王宗汉</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2027/01-02/10759064.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京1月2日电 伊斯兰堡消息：当地时间1月2日，巴基斯坦军方表示，在该国开伯尔-普什图省(Khyber Pakhtunkhwa)开展的系列反恐行动中，共计30名恐怖分子被先后击毙。" data-title="巴基斯坦军方在开伯尔" data-date="01-02 21:00" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-02 21:00</span>
          <span class="news-item-title">巴基斯坦军方在开伯尔</span>
          <span class="news-value-point">💡 中新社北京1月2日电 伊斯兰堡消息：当地时间1月2日，巴基斯坦军方表示，在该国开伯尔-普什图省(Khyber Pakhtunkhwa)开展的系列…</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.tomshardware.com/3d-printing/classic-gta-trilogy-runs-on-a-3d-printers-built-in-screen-with-no-pc-streaming-involved-vice-city-hits-44-75-fps-on-the-snapmaker-u1s-arm-gpu" target="_blank" rel="noopener" data-cat="keji" data-summary="改装者使用 Snapmaker U1 3D 打印机的 Arm Mali-G52 GPU 和 FluidU1 固件运行了《侠盗猎车手 III》、《侠盗猎车手：罪恶都市》和《侠盗猎车手：圣安地列斯》。" data-title="Classic GTA trilogy runs on a 3D printer’s built-in screen with no PC streaming involved" data-date="01-02 22:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">01-02 22:00</span>
          <span class="news-item-title">经典《GTA》三部曲在3D打印机的内置屏幕上运行，无需PC流媒体传输</span>
          <span class="news-item-title-en">Classic GTA trilogy runs on a 3D printer’s built-in screen with no PC streaming involved</span>
          <span class="news-value-point">💡 改装者使用 Snapmaker U1 3D 打印机的 Arm Mali-G52 GPU 和 FluidU1 固件运行了《侠盗猎车手 III》、《…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/limewire-offshoot-builds-a-bittorrent-client-for-ai-agents-defaults-to-searching-10-torrent-sites-including-the-pirate-bay-and-yts-leaving-copyright-checks-to-users" target="_blank" rel="noopener" data-cat="keji" data-summary="FrostWire 的 BitTorrent 客户端默认情况下会搜索 The Pirate Bay 和 YTS，并将权利检查留给用户。" data-title="LimeWire offshoot builds a BitTorrent client for AI agents" data-date="01-02 21:30" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">01-02 21:30</span>
          <span class="news-item-title">LimeWire衍生公司为AI代理打造BitTorrent客户端</span>
          <span class="news-item-title-en">LimeWire offshoot builds a BitTorrent client for AI agents</span>
          <span class="news-value-point">💡 FrostWire 的 BitTorrent 客户端默认情况下会搜索 The Pirate Bay 和 YTS，并将权利检查留给用户</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/050/996.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 1 月 2 日消息，根据韩国产业通商部 1 月 1 日公布的 2026 年全年进出口数据显示，韩国全年出口额同比大涨 68.2%，达 1.1931 万亿美元（IT之家注：现汇率约合 7.97 万亿元人民币），首次突破万亿美元大关，创历史新高。其中，半导体出口额同比猛增 208%，占出口总额的比重已逼近五成。据韩国《首尔经济日报》报道，韩国 2025 年出口额为 7,093 亿美元（现汇率约合 4.74 万亿元人民币），仅用一年时间便在这一历史纪录的基础上增加了 4,838 亿美元（现汇率约合 3.23 万亿元人民币），其中约四分之三的增量来自半导体。2026 年，韩国半导体出口额从上年的 1734 亿美元增至 5,342 亿美元（现汇率约合 3.57 万亿元人民币），占全国出口总额" data-title="中国为最大出口市场：韩国 2026 年出口额首次突破万亿美元，半导体芯片同比猛增 208%" data-date="01-02 21:05" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">01-02 21:05</span>
          <span class="news-item-title">中国为最大出口市场：韩国 2026 年出口额首次突破万亿美元，半导体芯片同比猛增 208%</span>
          <span class="news-value-point">💡 IT之家 1 月 2 日消息，根据韩国产业通商部 1 月 1 日公布的 2026 年全年进出口数据显示，韩国全年出口额同比大涨 68.2%，达 …</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/050/995.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 1 月 2 日消息，据 Tom&#39;s Hardware 昨日报道，YouTube 硬件改装博主 TrashBench 将一台 7.5 升的空气炸锅改造成了游戏电脑，利用英伟达 RTX 5050 显卡运行时产生的余热给炸鸡保温。这一改装的灵感来自肯德基。IT之家曾报道，早在 2020 年 12 月 22 日，肯德基就曾联合酷冷至尊公布一款名为 KFConsole 的游戏主机，采用全家桶造型，内置专门的炸鸡保温舱，通过定制散热系统将硬件产生的热量用于炸鸡保温。然而，六年过去了，这款主机迟迟未能上市，TrashBench 索性决定自己动手实现这一创意。他首先拆除了空气炸锅原有的加热组件，在有限的机身空间内塞入 Mini-ITX 主板、英特尔酷睿 i9-12900K 处理器、英伟达 RTX" data-title="用电脑“烤鸡”：极客玩家改造 RTX 5050“空气炸锅”主机，边玩游戏边给炸鸡保温" data-date="01-02 20:45" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">01-02 20:45</span>
          <span class="news-item-title">用电脑“烤鸡”：极客玩家改造 RTX 5050“空气炸锅”主机，边玩游戏边给炸鸡保温</span>
          <span class="news-value-point">💡 IT之家 1 月 2 日消息，据 Tom's Hardware 昨日报道，YouTube 硬件改装博主 TrashBench 将一台 7.5 升…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/data-centers/ai-data-center-firms-dangle-usd10-000-per-household-payouts-and-10-year-rebates-to-quell-public-backlash-openai-anthropic-and-meta-also-paying-up-to-usd295-000-for-community-outreach" target="_blank" rel="noopener" data-cat="keji" data-summary="数据中心公司正在尝试不同的策略，以使他们的项目和站点重回正轨。" data-title="AI data center firms dangle $10,000-per-household payouts and 10-year rebates to quell public backlash" data-date="01-02 20:20" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">01-02 20:20</span>
          <span class="news-item-title">人工智能数据中心公司开出每户1万美元的补偿金和10年返款，以平息公众的强烈不满</span>
          <span class="news-item-title-en">AI data center firms dangle $10,000-per-household payouts and 10-year rebates to quell public backlash</span>
          <span class="news-value-point">💡 数据中心公司正在尝试不同的策略，以使他们的项目和站点重回正轨</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/pewdiepie-releases-uncensored-ai-model-he-trained-at-home-free-to-run-on-your-own-pc-youtuber-says-openai-banned-him-at-least-a-dozen-more-times" target="_blank" rel="noopener" data-cat="keji" data-summary="PewDiePie发布了Ajax，这是一款面向家用电脑的免费“无审查”AI模型，是他在家中基于阿里巴巴的Qwen3.5-9B训练而成。" data-title="PewDiePie releases ‘uncensored’ AI model he trained at home, free to run on your own PC" data-date="01-02 19:30" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">01-02 19:30</span>
          <span class="news-item-title">PewDiePie发布了他在家中训练的“无审查”AI模型，可在您的个人电脑上免费运行</span>
          <span class="news-item-title-en">PewDiePie releases ‘uncensored’ AI model he trained at home, free to run on your own PC</span>
          <span class="news-value-point">💡 PewDiePie发布了Ajax，这是一款面向家用电脑的免费“无审查”AI模型，是他在家中基于阿里巴巴的Qwen3.5-9B训练而成</span>
        </a>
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
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c84ggr56pq2do?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="布莱顿在阿梅克斯球场以曼联为代价保持了争夺欧冠资格的势头——以下是他们的评分。" data-title="Who shone on 100th appearance and who was rusty? Brighton v Man Utd player ratings" data-date="01-02 22:28" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">01-02 22:28</span>
          <span class="news-item-title">谁在第 100 次出场时大放异彩，谁又表现生疏？布莱顿对曼联球员评分</span>
          <span class="news-item-title-en">Who shone on 100th appearance and who was rusty? Brighton v Man Utd player ratings</span>
          <span class="news-value-point">💡 布莱顿在阿梅克斯球场以曼联为代价保持了争夺欧冠资格的势头——以下是他们的评分</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/brighton-and-hove-albion-vs-manchester-united/report/559627" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="布莱顿以 4-2 的惊险比分战胜曼联，升至英超积分榜第二位，并遏制了客队在毛里西奥·波切蒂诺的带领下近期出现的复苏势头。" data-title="Brighton win thriller with Man Utd to go second" data-date="01-02 22:15" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">01-02 22:15</span>
          <span class="news-item-title">布莱顿在与曼联的精彩对决中获胜，升至积分榜第二位</span>
          <span class="news-item-title-en">Brighton win thriller with Man Utd to go second</span>
          <span class="news-value-point">💡 布莱顿以 4-2 的惊险比分战胜曼联，升至英超积分榜第二位，并遏制了客队在毛里西奥·波切蒂诺的带领下近期出现的复苏势头</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13629344/rafael-benitez-ipswichs-appointment-of-spaniard-leaves-paul-merson-flabbergasted-in-real-shock" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="伊普斯维奇出人意料地任命拉法·贝尼特斯为新任主教练，保罗·默森对此感到“目瞪口呆”。" data-title="&#39;It&#39;s a real shock&#39; - Merse &#39;flabbergasted&#39; by Benitez&#39;s Ipswich appointment" data-date="01-02 21:45" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">01-02 21:45</span>
          <span class="news-item-title">“这真是个晴天霹雳”——本尼特斯执教伊普斯维奇让默森“大为震惊”</span>
          <span class="news-item-title-en">'It's a real shock' - Merse 'flabbergasted' by Benitez's Ipswich appointment</span>
          <span class="news-value-point">💡 伊普斯维奇出人意料地任命拉法·贝尼特斯为新任主教练，保罗·默森对此感到“目瞪口呆”</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/brentford-vs-crystal-palace/live/559626" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Outtara comes in for Brentford as Palace change four LIVE!" data-title="Outtara comes in for Brentford as Palace change four LIVE!" data-date="01-02 21:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">01-02 21:30</span>
          <span class="news-item-title">奥塔拉替补上场，代表布伦特福德出战，水晶宫则换下四名球员，比赛正在直播中！</span>
          <span class="news-item-title-en">Outtara comes in for Brentford as Palace change four LIVE!</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/nottingham-forest-vs-fulham/live/559632" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Nottingham Forest vs Fulham team news LIVE!" data-title="Nottingham Forest vs Fulham team news LIVE!" data-date="01-02 21:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">01-02 21:30</span>
          <span class="news-item-title">诺丁汉森林对富勒姆球队最新消息直播！</span>
          <span class="news-item-title-en">Nottingham Forest vs Fulham team news LIVE!</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c9m22yp3gm28o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="拉法埃尔·贝尼特斯被任命为伊普斯维奇队的新任主教练，合同期至2029年夏季。" data-title="Benitez appointed as Ipswich boss" data-date="01-02 20:48" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">01-02 20:48</span>
          <span class="news-item-title">贝尼特斯被任命为伊普斯维奇主帅</span>
          <span class="news-item-title-en">Benitez appointed as Ipswich boss</span>
          <span class="news-value-point">💡 拉法埃尔·贝尼特斯被任命为伊普斯维奇队的新任主教练，合同期至2029年夏季</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13629324/rangers-vs-celtic-chris-sutton-and-kris-boyd-preview-sundays-old-firm-clash-at-ibrox-live-on-sky-sports" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="天空体育的克里斯·萨顿承认，这是近年来他第一次认为流浪者队将击败凯尔特人队，并认为前锋卡米洛·杜兰将是唯一入选最佳阵容的凯尔特人队球员。" data-title="Sutton: First time in recent memory I feel Rangers will beat Celtic" data-date="01-02 20:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">01-02 20:00</span>
          <span class="news-item-title">萨顿：这是我最近记忆中第一次觉得流浪者队会击败凯尔特人队</span>
          <span class="news-item-title-en">Sutton: First time in recent memory I feel Rangers will beat Celtic</span>
          <span class="news-value-point">💡 天空体育的克里斯·萨顿承认，这是近年来他第一次认为流浪者队将击败凯尔特人队，并认为前锋卡米洛·杜兰将是唯一入选最佳阵容的凯尔特人队球员</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13025492/man-utd-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Man Utd latest: Pochettino without 10 first-team players for Brighton game" data-title="Man Utd latest: Pochettino without 10 first-team players for Brighton game" data-date="01-02 19:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">01-02 19:30</span>
          <span class="news-item-title">曼联最新消息：波切蒂诺在对阵布莱顿的比赛中将缺少 10 名一线队球员</span>
          <span class="news-item-title-en">Man Utd latest: Pochettino without 10 first-team players for Brighton game</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c52ee3v8wdxgo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="伊普斯维奇拒绝了诺丁汉森林对后卫利夫·戴维斯超过 2000 万英镑的报价。" data-title="Ipswich reject Forest&#39;s bid for defender Davis" data-date="01-02 19:11" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">01-02 19:11</span>
          <span class="news-item-title">伊普斯维奇拒绝诺丁汉森林对后卫戴维斯的报价</span>
          <span class="news-item-title-en">Ipswich reject Forest's bid for defender Davis</span>
          <span class="news-value-point">💡 伊普斯维奇拒绝了诺丁汉森林对后卫利夫·戴维斯超过 2000 万英镑的报价</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13626924/rafa-benitez-appointed-ipswich-head-coach-on-contract-until-2029-following-gary-oneil-sacking" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="伊普斯维奇已任命拉法·贝尼特斯为新任主教练。" data-title="Ipswich appoint Benitez as manager" data-date="01-02 19:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">01-02 19:00</span>
          <span class="news-item-title">伊普斯维奇任命贝尼特斯为主教练</span>
          <span class="news-item-title-en">Ipswich appoint Benitez as manager</span>
          <span class="news-value-point">💡 伊普斯维奇已任命拉法·贝尼特斯为新任主教练</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/brighton-and-hove-albion-vs-manchester-united/live/559627" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Reaction as Brighton beat Man Utd in six" data-title="Reaction as Brighton beat Man Utd in six" data-date="01-02 19:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">01-02 19:00</span>
          <span class="news-item-title">布莱顿以 6-0 大胜曼联的赛后反应</span>
          <span class="news-item-title-en">Reaction as Brighton beat Man Utd in six</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13626924/rafa-benitez-appointed-ipswich-head-coach-on-contract-until-2029-following-gary-oneil-sacking" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="伊普斯维奇已任命拉法·贝尼特斯为新任主教练。" data-title="Ipswich appoint Benitez as manager" data-date="01-02 19:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">01-02 19:00</span>
          <span class="news-item-title">伊普斯维奇任命贝尼特斯为主教练</span>
          <span class="news-item-title-en">Ipswich appoint Benitez as manager</span>
          <span class="news-value-point">💡 伊普斯维奇已任命拉法·贝尼特斯为新任主教练</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/liverpool-vs-coventry-city/live/559630" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Nyoni rested for Liverpool vs Coventry LIVE!" data-title="Nyoni rested for Liverpool vs Coventry LIVE!" data-date="01-02 18:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">01-02 18:00</span>
          <span class="news-item-title">尼奥尼在利物浦对阵考文垂的直播中休息！</span>
          <span class="news-item-title-en">Nyoni rested for Liverpool vs Coventry LIVE!</span>
        </a>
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
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.tomshardware.com/gift-guides-seasonal-sales/go-ad-free-on-toms-hardware-in-2027-with-a-premium-subscription-get-bonus-content-long-form-deep-dives-and-access-to-our-benchmarking-database" target="_blank" rel="noopener" data-cat="zonghe" data-summary="随着2027年的到来，还有什么比通过高级订阅让整个Tom&#39;s Hardware网站免广告更好地开启新的一年呢？" data-title="Go ad-free on Tom&#39;s Hardware in 2027 with a Premium subscription" data-date="01-02 22:20" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">01-02 22:20</span>
          <span class="news-item-title">订阅高级会员，2027年在Tom's Hardware上无广告浏览</span>
          <span class="news-item-title-en">Go ad-free on Tom's Hardware in 2027 with a Premium subscription</span>
          <span class="news-value-point">💡 随着2027年的到来，还有什么比通过高级订阅让整个Tom's Hardware网站免广告更好地开启新的一年呢</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/051/000.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 1 月 2 日消息，Reddit 用户 magnanimous 于 2026 年 12 月 31 日在 Windows11 板块发帖称，他在自己的笔记本电脑中发现了一个加密货币挖矿程序，最早痕迹可追溯至 2024 年 10 月 5 日，至发现时已持续约 817 天。值得一提的是，该用户曾在 2024 年 12 月重装过系统，但因保留了原有用户配置文件，导致 AppData 路径下的恶意程序得以存活。据介绍，该挖矿程序的藏身路径为 % LocalAppData%\Updates（IT之家提醒：Windows 本身不会自动创建这一目录），启动文件名为 WindowsService.exe，并关联了一项名为“Windows Service Task”的计划任务，每次用户登录时以最高权限自" data-title="用户反馈 Win11“挖矿”木马潜伏 817 天、重装系统也没能清掉，微软社区早有同类报告" data-date="01-02 21:49" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">01-02 21:49</span>
          <span class="news-item-title">用户反馈 Win11“挖矿”木马潜伏 817 天、重装系统也没能清掉，微软社区早有同类报告</span>
          <span class="news-value-point">💡 IT之家 1 月 2 日消息，Reddit 用户 magnanimous 于 2026 年 12 月 31 日在 Windows11 板块发帖称…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/cricket/news/12040/13629314/england-captain-joe-root-quiet-on-potential-move-to-no-3-for-test-series-decider-vs-south-africa-says-harry-brook-not-scared-of-pace-bowling" target="_blank" rel="noopener" data-cat="zonghe" data-summary="乔·鲁特（Joe Root）拒绝透露他是否将在开普敦对阵南非的系列赛决胜第三场测试赛中为英格兰队担任三号击球手，而在这场比赛中，旋转球手利亚姆·帕特森-怀特（Liam Patterson-White）将迎来首秀。" data-title="Root quiet on move to No 3 - and says Brook not &#39;scared&#39; of high pace" data-date="01-02 21:30" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">01-02 21:30</span>
          <span class="news-item-title">鲁特在移至第3号位时保持冷静，并表示布鲁克并不“害怕”高速度</span>
          <span class="news-item-title-en">Root quiet on move to No 3 - and says Brook not 'scared' of high pace</span>
          <span class="news-value-point">💡 乔·鲁特（Joe Root）拒绝透露他是否将在开普敦对阵南非的系列赛决胜第三场测试赛中为英格兰队担任三号击球手，而在这场比赛中，旋转球手利亚姆·…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2027/01-02/10759106.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新社杭州1月2日电 (郭其钰)杭台两岸年礼市集1月2日在浙江杭州开市。台湾高山茶、凤梨酥、柚子参、高粱酒等宝岛好物与浙江特色年礼、羊年文创同台亮相，民众可“一站式”购齐两岸年礼。" data-title="两岸年礼市集杭州开市 宝岛好物“增色”大陆年味" data-date="01-02 21:25" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-02 21:25</span>
          <span class="news-item-title">两岸年礼市集杭州开市 宝岛好物“增色”大陆年味</span>
          <span class="news-value-point">💡 中新社杭州1月2日电 (郭其钰)杭台两岸年礼市集1月2日在浙江杭州开市</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2027/01-02/10759104.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="元旦假期，全国各地庆祝新年的活动丰富多彩，处处人气满满，充满浓浓的节日氛围。" data-title="多彩活动庆新年 各地新年仪式感“溢出屏幕”" data-date="01-02 21:22" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-02 21:22</span>
          <span class="news-item-title">多彩活动庆新年 各地新年仪式感“溢出屏幕”</span>
          <span class="news-value-point">💡 元旦假期，全国各地庆祝新年的活动丰富多彩，处处人气满满，充满浓浓的节日氛围</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/050/999.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 1 月 2 日消息，据 Notebookcheck 今日报道，第三方统计平台 Gacha Revenue 最新公布的 2026 年 12 月全球抽卡类手游收入榜出炉，米哈游旗下《原神》《绝区零》包揽前两名，叠纸游戏旗下《恋与深空》位居第三。其中，《原神》移动端预估收入从 11 月的 3809 万美元猛增至 9,407 万美元（IT之家注：现汇率约合 6.28 亿元人民币），环比大涨约 147%，一举杀回榜首。《绝区零》的增长势头更为迅猛，移动端预估收入从 843 万美元增至 4,634 万美元（现汇率约合 3.1 亿元人民币），环比大涨约 450%，排名一口气上升 18 位，从第 20 名跃居第二。《恋与深空》则以 2,882 万美元（现汇率约合 1.93 亿元人民币）的预估收入上" data-title="米哈游重回全球抽卡手游收入榜首：《原神》《绝区零》包揽 12 月冠亚军，环比大涨 147% 和 450%" data-date="01-02 21:20" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">01-02 21:20</span>
          <span class="news-item-title">米哈游重回全球抽卡手游收入榜首：《原神》《绝区零》包揽 12 月冠亚军，环比大涨 147% 和 450%</span>
          <span class="news-value-point">💡 IT之家 1 月 2 日消息，据 Notebookcheck 今日报道，第三方统计平台 Gacha Revenue 最新公布的 2026 年 1…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/050/998.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 1 月 2 日消息，据第三方统计数据库 SteamDB 的数据，2026 年 Steam 共发行新游 36,144 款，同比增长约 71%，首次突破 3 万款并跨过 3.6 万款。SteamDB 页面显示，2025 年该平台发行新游 21,132 款，2024 年为 18,392 款，2023 年为 13,989 款，2018 年为 8858 款。截至发稿，Steam 全球游戏库累计 158,457 款。按 36,144 款计算，2026 年平均每天约有 99 款新游上架。月度数据显示，2026 年 1 月至 9 月，Steam 每月新游多在 1600 至 3000 款之间；10 月升至 4236 款，11 月达到 6057 款。AI 方面，SteamDB 统计显示，截至 2026" data-title="Steam 平台 2026 年上架 3.6 万款新游创新高：同比增长 71%，使用生成式 AI 占比 44.4%" data-date="01-02 21:10" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">01-02 21:10</span>
          <span class="news-item-title">Steam 平台 2026 年上架 3.6 万款新游创新高：同比增长 71%，使用生成式 AI 占比 44.4%</span>
          <span class="news-value-point">💡 IT之家 1 月 2 日消息，据第三方统计数据库 SteamDB 的数据，2026 年 Steam 共发行新游 36,144 款，同比增长约 7…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2027/01-02/10759098.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网西双版纳1月2日电 题：在雨林深处，赶摆跨年" data-title="在雨林深处，赶摆跨年" data-date="01-02 21:09" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-02 21:09</span>
          <span class="news-item-title">在雨林深处，赶摆跨年</span>
          <span class="news-value-point">💡 中新网西双版纳1月2日电 题：在雨林深处，赶摆跨年</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2027/01-02/10759095.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网杭州1月2日电(张煜欢 褚晨希)2027年1月1日凌晨四点，上千名农工党党员和亲子志愿者在夜色中集结，其组成的十支志愿者小队从杭州萧山、上城、滨江、钱塘等多个城区点位同时出发，把装有帽子、手套、围巾、护手霜和一份热早餐的“旦愿暖心包”，递到环卫工人、外卖骑手、公交司机、急诊医护人员、交警和加油站工作人员手里，送上新年的第一声问候。" data-title="元旦凌晨四点的杭州，他们为城市守护者送早餐" data-date="01-02 21:00" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-02 21:00</span>
          <span class="news-item-title">元旦凌晨四点的杭州，他们为城市守护者送早餐</span>
          <span class="news-value-point">💡 中新网杭州1月2日电(张煜欢 褚晨希)2027年1月1日凌晨四点，上千名农工党党员和亲子志愿者在夜色中集结，其组成的十支志愿者小队从杭州萧山、上…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/cyber-security/source-code-for-first-malware-that-broke-the-internet-finally-uncovered-1988-morris-bug-archive-reveals-six-versions-a-23-minute-self-destruct-bug-and-no-internet-mapping-code" target="_blank" rel="noopener" data-cat="zonghe" data-summary="一位安全研究人员发现了莫里斯蠕虫的原始源代码。莫里斯蠕虫是一种软件，据估计曾传播到1988年互联网的10%，导致军事、政府和大学系统普遍出现中断。" data-title="Source code for first malware that broke the internet finally uncovered" data-date="01-02 21:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">01-02 21:00</span>
          <span class="news-item-title">首个破坏互联网的恶意软件的源代码终于被揭露</span>
          <span class="news-item-title-en">Source code for first malware that broke the internet finally uncovered</span>
          <span class="news-value-point">💡 一位安全研究人员发现了莫里斯蠕虫的原始源代码</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2027/01-02/10759090.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网温州1月2日电(蓝伊旎 胡柳岚岚)元旦假期，不少游客自驾奔赴浙江温州泰顺，在冬日山林间寻幽览胜，在畲乡古寨里感受民俗烟火，在田园乡野间体验采摘乐趣。" data-title="浙南山乡迎冬游热潮 文泰高速铺就生态富民通途" data-date="01-02 20:57" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-02 20:57</span>
          <span class="news-item-title">浙南山乡迎冬游热潮 文泰高速铺就生态富民通途</span>
          <span class="news-value-point">💡 中新网温州1月2日电(蓝伊旎 胡柳岚岚)元旦假期，不少游客自驾奔赴浙江温州泰顺，在冬日山林间寻幽览胜，在畲乡古寨里感受民俗烟火，在田园乡野间体验…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/software/maps/scientists-played-a-driving-game-in-an-fmri-to-fully-map-the-brains-navigation-functions-volunteers-drove-through-a-virtual-city-for-up-to-seven-hours-gpu-accelerated-math-crunched-50gb-of-brain-data-every-10-minutes" target="_blank" rel="noopener" data-cat="zonghe" data-summary="加州大学伯克利分校的科学家声称，他们已经“绘制出了与人类导航有关的整个大脑网络”，而这一切都要归功于研究人员在fMRI（功能性磁共振成像）机器中玩驾驶游戏。" data-title="Scientists played a driving game in an fMRI to fully map the brain’s navigation functions" data-date="01-02 20:40" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">01-02 20:40</span>
          <span class="news-item-title">科学家们在fMRI中玩了一款驾驶游戏，以全面绘制大脑的导航功能</span>
          <span class="news-item-title-en">Scientists played a driving game in an fMRI to fully map the brain’s navigation functions</span>
          <span class="news-value-point">💡 加州大学伯克利分校的科学家声称，他们已经“绘制出了与人类导航有关的整个大脑网络”，而这一切都要归功于研究人员在fMRI（功能性磁共振成像）机器中…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2027/01-02/10759067.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网哈尔滨1月2日电(记者 王妮娜)第38届中国·哈尔滨国际冰雪雕比赛冰雕项目2日在哈尔滨冰雪大世界开赛。比赛将持续至1月4日，来自13个国家的30支代表队、60位艺术家同台竞技。" data-title="第38届中国·哈尔滨国际冰雪雕比赛冰雕项目开赛" data-date="01-02 20:15" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-02 20:15</span>
          <span class="news-item-title">第38届中国·哈尔滨国际冰雪雕比赛冰雕项目开赛</span>
          <span class="news-value-point">💡 中新网哈尔滨1月2日电(记者 王妮娜)第38届中国·哈尔滨国际冰雪雕比赛冰雕项目2日在哈尔滨冰雪大世界开赛</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/laptops/intel-patents-new-way-to-reduce-coil-whine-in-laptops-and-it-works-like-anc-in-headphones-adds-up-to-30-minutes-of-battery-life-and-cuts-noise-by-4db" target="_blank" rel="noopener" data-cat="zonghe" data-summary="英特尔刚刚获得了一项闭环反馈技术的专利，该技术可消除笔记本电脑的线圈啸叫，其工作原理与 ANC 耳机完全相同。麦克风拾取可听到的嗡嗡声，并调整供电功率，使噪声降至可听范围以下，而不会造成显著影响。" data-title="Intel patents new way to reduce coil whine in laptops, and it works like ANC in headphones" data-date="01-02 20:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">01-02 20:00</span>
          <span class="news-item-title">英特尔获得一项新专利，旨在减少笔记本电脑中的线圈啸叫，其工作原理类似于耳机中的 ANC（主动降噪）技术。</span>
          <span class="news-item-title-en">Intel patents new way to reduce coil whine in laptops, and it works like ANC in headphones</span>
          <span class="news-value-point">💡 英特尔刚刚获得了一项闭环反馈技术的专利，该技术可消除笔记本电脑的线圈啸叫，其工作原理与 ANC 耳机完全相同</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2027/01-02/10759053.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网杭州1月2日电(郭其钰)火苗跃动，畲族长者点燃新年福火，畲家姑娘手捧火把依次引燃暖炉……新年伊始，在浙江杭州桐庐莪山畲族乡，一场庄重的“请年猪·山哈迎新”开席仪式拉开帷幕。" data-title="年猪宴里品畲味 浙江畲乡特色民俗激活假日消费" data-date="01-02 19:58" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">01-02 19:58</span>
          <span class="news-item-title">年猪宴里品畲味 浙江畲乡特色民俗激活假日消费</span>
          <span class="news-value-point">💡 中新网杭州1月2日电(郭其钰)火苗跃动，畲族长者点燃新年福火，畲家姑娘手捧火把依次引燃暖炉……新年伊始，在浙江杭州桐庐莪山畲族乡，一场庄重的“请…</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2027-01-02 22:43（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
