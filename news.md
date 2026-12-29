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
      <span>2026-12-30 04:14 抓取更新</span>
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
        <span class="channel-count">57</span>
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
        <span class="channel-count">13</span>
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
  <div class="ov-item"><span class="ov-num">57</span><span class="ov-label">今日动态</span></div>
  <div class="ov-item"><span class="ov-num">8</span><span class="ov-label">独立信源</span></div>
  <div class="ov-item"><span class="ov-num">4</span><span class="ov-label">覆盖频道</span></div>
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×13 · 天空体育×13</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.nytimes.com/2026/12/29/world/europe/finland-russia-missile-putin-apology.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="在欧洲已经人心惶惶之际，一枚坠落的导弹和俄罗斯总统弗拉基米尔·V·普京罕见的道歉让芬兰人心不安。" data-title="Putin Apologized For Missile Over Finland. Here’s What We Know" data-date="12-30 03:39" data-source="纽约时报">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
        <span class="hero-featured-date">🕒 12-30 03:39</span>
      </div>
      <h2 class="hero-featured-title">普京就导弹飞越芬兰领空一事道歉。以下是我们所了解的情况</h2>
      <div class="hero-featured-title-en">Putin Apologized For Missile Over Finland. Here’s What We Know</div>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.tomshardware.com/pc-components/gpus/moore-threads-s180-graphics-card-touts-rtx-5080-class-performance-with-96gb-of-vram-new-high-end-chinese-gpu-promises-to-do-it-all-for-gaming-and-local-ai" target="_blank" rel="noopener" data-cat="keji" data-summary="中国GPU和AI加速器公司摩尔线程发布了S180 GPU，这是一款全新高端显卡，号称具备RTX 5080级别的游戏和计算性能，并配备96GB大容量显存池，可用于本地AI模型。" data-title="Moore Threads S180 graphics card touts RTX 5080-class performance with 96GB of VRAM — new high-end Chinese GPU promises to do it all for gaming and local AI" data-date="12-30 03:59" data-source="Tom's Hardware">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
      </div>
      <p class="hero-sub-title">摩尔线程S180显卡号称具备RTX 5080级别的性能，配备96GB VRAM——这款全新高端中国GPU承诺能够满足游戏和本地AI的所有需求。</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/football/wrexham-vs-blackburn-rovers/report/560785" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="布莱克本以 1-0 战胜雷克瑟姆，结束了五场不胜的颓势，同时阻挡了红龙队冲击季后赛的步伐，安德里·古德约翰森再次成为雷克瑟姆的克星。" data-title="Gudjohnsen fires Blackburn past Wrexham" data-date="12-30 03:45" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">古德约翰森助攻布莱克本击败雷克瑟姆</p>
    </a>
    <a class="hero-sub-card" href="https://www.nytimes.com/2026/12/29/insider/trump-cuba-strikes-fact-checking.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="我们的记者和视觉调查记者正在利用消息来源、照片、卫星图像和其他信息，为美国对古巴的袭击提供新的视角。" data-title="How The New York Times Is Fact-Checking Trump on Cuba Strikes" data-date="12-30 04:01" data-source="纽约时报">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
      </div>
      <p class="hero-sub-title">《纽约时报》如何对特朗普关于古巴袭击的言论进行事实核查</p>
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
        <a class="news-item" href="https://www.nytimes.com/2026/12/29/world/europe/finland-russia-missile-putin-apology.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="在欧洲已经人心惶惶之际，一枚坠落的导弹和俄罗斯总统弗拉基米尔·V·普京罕见的道歉让芬兰人心不安。" data-title="Putin Apologized For Missile Over Finland. Here’s What We Know" data-date="12-30 03:39" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-30 03:39</span>
          <span class="news-item-title">普京就导弹飞越芬兰领空一事道歉。以下是我们所了解的情况</span>
          <span class="news-item-title-en">Putin Apologized For Missile Over Finland. Here’s What We Know</span>
          <span class="news-value-point">💡 在欧洲已经人心惶惶之际，一枚坠落的导弹和俄罗斯总统弗拉基米尔·V·普京罕见的道歉让芬兰人心不安</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/29/technology/musk-altman-zuckerberg-congress-ai-safety.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="在由民主党领导的新一届众议院举行的第一次重要听证会上，议员们将于2月对科技公司高管进行严厉质询，因为人们对其技术的担忧日益加剧。" data-title="Musk, Altman, Zuckerberg and Others to Testify in Congress on A.I. Safety" data-date="12-30 03:12" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-30 03:12</span>
          <span class="news-item-title">马斯克、奥特曼、扎克伯格等人将在国会就人工智能安全问题作证</span>
          <span class="news-item-title-en">Musk, Altman, Zuckerberg and Others to Testify in Congress on A.I. Safety</span>
          <span class="news-value-point">💡 在由民主党领导的新一届众议院举行的第一次重要听证会上，议员们将于2月对科技公司高管进行严厉质询，因为人们对其技术的担忧日益加剧</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-30/10756952.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="离天堂太远，离美国太近。" data-title="隔了150公里，斗了67年：美国古巴这对老冤家，怎么又到了悬崖边？" data-date="12-30 01:27" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-30 01:27</span>
          <span class="news-item-title">隔了150公里，斗了67年：美国古巴这对老冤家，怎么又到了悬崖边？</span>
          <span class="news-value-point">💡 离天堂太远，离美国太近</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/video/us/100000011368192/why-trump-ordered-strikes-on-cuba.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="美国政府发布了可能是在特朗普总统下令的空袭中被锁定为目标的古巴无人机的图像。独立分析人士认为，这些无人机并未对美国本土构成直接的安全威胁。我们的国家安全……" data-title="Why Trump Ordered Strikes on Cuba" data-date="12-30 01:26" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-30 01:26</span>
          <span class="news-item-title">特朗普为何下令对古巴发动袭击</span>
          <span class="news-item-title-en">Why Trump Ordered Strikes on Cuba</span>
          <span class="news-value-point">💡 美国政府发布了可能是在特朗普总统下令的空袭中被锁定为目标的古巴无人机的图像</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/29/world/asia/trump-cuba-taiwan-china.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="习近平可以利用特朗普总统对西半球主导权的宣称，来彰显中国在亚洲的实力。" data-title="Trump’s Strike on Cuba Could Embolden China on Taiwan" data-date="12-30 00:47" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-30 00:47</span>
          <span class="news-item-title">特朗普对古巴的打击可能会使中国在台湾问题上更加有恃无恐</span>
          <span class="news-item-title-en">Trump’s Strike on Cuba Could Embolden China on Taiwan</span>
          <span class="news-value-point">💡 习近平可以利用特朗普总统对西半球主导权的宣称，来彰显中国在亚洲的实力</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-29/10756944.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社莫斯科12月29日电 俄罗斯总统普京29日同古巴国家主席迪亚斯-卡内尔通电话，表达了对古巴政府和人民的坚定支持。" data-title="普京与古巴国家主席通话" data-date="12-29 23:46" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-29 23:46</span>
          <span class="news-item-title">普京与古巴国家主席通话</span>
          <span class="news-value-point">💡 中新社莫斯科12月29日电 俄罗斯总统普京29日同古巴国家主席迪亚斯-卡内尔通电话，表达了对古巴政府和人民的坚定支持</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-29/10756926.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="新华社快讯：联合国安理会29日就古巴局势举行紧急会议。" data-title="联合国安理会就古巴局势举行紧急会议" data-date="12-29 23:10" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-29 23:10</span>
          <span class="news-item-title">联合国安理会就古巴局势举行紧急会议</span>
          <span class="news-value-point">💡 新华社快讯：联合国安理会29日就古巴局势举行紧急会议</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-29/10756909.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月29日电 题：巴基斯坦航天员齐尚·阿里：从太空归来，向孩子们讲述梦想" data-title="巴基斯坦航天员齐尚·阿里：从太空归来，向孩子们讲述梦想" data-date="12-29 22:16" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-29 22:16</span>
          <span class="news-item-title">巴基斯坦航天员齐尚·阿里：从太空归来，向孩子们讲述梦想</span>
          <span class="news-value-point">💡 中新社北京12月29日电 题：巴基斯坦航天员齐尚·阿里：从太空归来，向孩子们讲述梦想</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-29/10756913.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="“吃中餐时我们围坐一桌，加深了友谊，也巩固了亲情。”" data-title="欢迎来中餐馆｜中国味道 融入各国民众烟火日常" data-date="12-29 22:07" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-29 22:07</span>
          <span class="news-item-title">欢迎来中餐馆｜中国味道 融入各国民众烟火日常</span>
          <span class="news-value-point">💡 “吃中餐时我们围坐一桌，加深了友谊，也巩固了亲情</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/c5744kdrkerpo/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="shizheng" data-summary="贝安德称，英国政府尚未看到足以证明美国采取军事行动有正当理由的证据。" data-title="跨党派施压后 贝安德称英国“不能支持”美国轰炸古巴" data-date="12-29 21:59" data-source="BBC">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-29 21:59</span>
          <span class="news-item-title">跨党派施压后 贝安德称英国“不能支持”美国轰炸古巴</span>
          <span class="news-value-point">💡 贝安德称，英国政府尚未看到足以证明美国采取军事行动有正当理由的证据</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-29/10756907.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="12月29日，外交部发言人毛宁主持例行记者会。有记者就澜沧江-湄公河合作第五次领导人会议有关情况提问。" data-title="外交部介绍澜沧江－湄公河合作第五次领导人会议相关情况" data-date="12-29 21:56" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-29 21:56</span>
          <span class="news-item-title">外交部介绍澜沧江－湄公河合作第五次领导人会议相关情况</span>
          <span class="news-value-point">💡 12月29日，外交部发言人毛宁主持例行记者会</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-29/10756900.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月29日电 (记者 郭超凯)美军28日对古巴发动精准打击。事件发生后，中国外交部28日第一时间阐明严正立场，敦促美方立即停止对古巴的军事行动、封锁制裁等任何形式的胁迫施压。" data-title="中方谴责美国对古巴发动打击 专家：中国站在公平正义一边" data-date="12-29 21:50" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-29 21:50</span>
          <span class="news-item-title">中方谴责美国对古巴发动打击 专家：中国站在公平正义一边</span>
          <span class="news-value-point">💡 中新社北京12月29日电 (记者 郭超凯)美军28日对古巴发动精准打击</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-29/10756873.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="2026年的大国关系，有诸多历史性大事件。中美两国构建“建设性战略稳定关系”，中俄元首四次会晤，中俄美元首历史上首次会晤并发表《中俄美元首和平宣言》。大国之大，既在于能力，更在于如何运用能力。中国始终从大国对世界的责任出发，为和平尽责，为合作聚力。" data-title="大国外交2026｜大国关系" data-date="12-29 21:48" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-29 21:48</span>
          <span class="news-item-title">大国外交2026｜大国关系</span>
          <span class="news-value-point">💡 2026年的大国关系，有诸多历史性大事件</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-29/10756850.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月29日电 (记者 李京泽)“要修好‘心学’强党性。”12月24日至25日，中共中央政治局召开民主生活会，中共中央总书记习近平如是强调。" data-title="（近观中国）修好“心学”，习近平在民主生活会上提的这项要求有深意" data-date="12-29 21:17" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-29 21:17</span>
          <span class="news-item-title">（近观中国）修好“心学”，习近平在民主生活会上提的这项要求有深意</span>
          <span class="news-value-point">💡 中新社北京12月29日电 (记者 李京泽)“要修好‘心学’强党性</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-29/10756881.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月29日电 据美国《华盛顿邮报》28日报道，美国国会参议院外交关系委员会候任主席、民主党籍参议员克里斯·孔斯已要求美国国务卿鲁比奥出席听证会，就伊朗战争及本周美国对古巴采取军事行动打击等问题接受质询。" data-title="涉对古巴动武，鲁比奥被美参议院传唤" data-date="12-29 21:07" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-29 21:07</span>
          <span class="news-item-title">涉对古巴动武，鲁比奥被美参议院传唤</span>
          <span class="news-value-point">💡 中新网12月29日电 据美国《华盛顿邮报》28日报道，美国国会参议院外交关系委员会候任主席、民主党籍参议员克里斯·孔斯已要求美国国务卿鲁比奥出席…</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">14 条</span>
    </div>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/gpus/moore-threads-s180-graphics-card-touts-rtx-5080-class-performance-with-96gb-of-vram-new-high-end-chinese-gpu-promises-to-do-it-all-for-gaming-and-local-ai" target="_blank" rel="noopener" data-cat="keji" data-summary="中国GPU和AI加速器公司摩尔线程发布了S180 GPU，这是一款全新高端显卡，号称具备RTX 5080级别的游戏和计算性能，并配备96GB大容量显存池，可用于本地AI模型。" data-title="Moore Threads S180 graphics card touts RTX 5080-class performance with 96GB of VRAM — new high-end Chinese GPU promises to do it all for gaming and local AI" data-date="12-30 03:59" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-30 03:59</span>
          <span class="news-item-title">摩尔线程S180显卡号称具备RTX 5080级别的性能，配备96GB VRAM——这款全新高端中国GPU承诺能够满足游戏和本地AI的所有需求。</span>
          <span class="news-item-title-en">Moore Threads S180 graphics card touts RTX 5080-class performance with 96GB of VRAM — new high-end Chinese GPU promises to do it all for gaming and local AI</span>
          <span class="news-value-point">💡 中国GPU和AI加速器公司摩尔线程发布了S180 GPU，这是一款全新高端显卡，号称具备RTX 5080级别的游戏和计算性能，并配备96GB大容…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-30/10756953.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="近期，美国人工智能公司Anthropic遭遇了一场来自全球开发者社区的抵制。据第三方统计，截至12月28日，在全球知名的一家代码托管平台上，已有超过1.7万个公开代码仓库采用MITNC许可协议。Anthropic及其研发的大模型Claude为何引发了众多开发者抵制？" data-title="美国AI公司Anthropic遭全球开发者社区抵制" data-date="12-30 01:36" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-30 01:36</span>
          <span class="news-item-title">美国AI公司Anthropic遭全球开发者社区抵制</span>
          <span class="news-value-point">💡 近期，美国人工智能公司Anthropic遭遇了一场来自全球开发者社区的抵制</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/29/technology/nvidia-jensen-huang-megaspeed-china-ai-chips.html" target="_blank" rel="noopener" data-cat="keji" data-summary="内部文件显示，Megaspeed高管Alice Huang在Huang先生和其他人的帮助下，将她名不见经传的新加坡公司转变为向中国输送美国人工智能芯片的渠道。" data-title="How Megaspeed Became a Conduit for Nvidia Chips to China" data-date="12-30 00:48" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-30 00:48</span>
          <span class="news-item-title">Megaspeed如何成为英伟达芯片进入中国的渠道</span>
          <span class="news-item-title-en">How Megaspeed Became a Conduit for Nvidia Chips to China</span>
          <span class="news-value-point">💡 内部文件显示，Megaspeed高管Alice Huang在Huang先生和其他人的帮助下，将她名不见经传的新加坡公司转变为向中国输送美国人工智…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/ram/soaring-pc-hardware-prices-fuel-workplace-gpu-ram-and-ssd-hardware-theft-in-south-korea-usd128-000-sk-hynix-ram-heist-stolen-battery-plant-ssds-and-warehouse-gpu-theft-detailed" target="_blank" rel="noopener" data-cat="keji" data-summary="韩国的小偷越来越多地将目标瞄准二手电脑零部件，甚至从工厂车间的机器上偷走固态硬盘、显卡和内存。" data-title="Soaring PC hardware prices fuel workplace GPU, RAM, and SSD hardware theft in South Korea" data-date="12-30 00:06" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-30 00:06</span>
          <span class="news-item-title">PC硬件价格飙升助长了韩国工作场所的GPU、RAM和SSD硬件盗窃行为</span>
          <span class="news-item-title-en">Soaring PC hardware prices fuel workplace GPU, RAM, and SSD hardware theft in South Korea</span>
          <span class="news-value-point">💡 韩国的小偷越来越多地将目标瞄准二手电脑零部件，甚至从工厂车间的机器上偷走固态硬盘、显卡和内存</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/29/nvidias-ai-empire-a-look-at-its-top-startup-investments/" target="_blank" rel="noopener" data-cat="keji" data-summary="在过去几年里，英伟达利用其不断膨胀的财富投资了100多家人工智能初创公司。以下是这家半导体巨头的最大投资。" data-title="Nvidia’s biggest startup bets since 2023, from AI labs to robots" data-date="12-30 00:05" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-30 00:05</span>
          <span class="news-item-title">自2023年以来，英伟达对初创企业下注最大的一笔，从人工智能实验室到机器人</span>
          <span class="news-item-title-en">Nvidia’s biggest startup bets since 2023, from AI labs to robots</span>
          <span class="news-value-point">💡 在过去几年里，英伟达利用其不断膨胀的财富投资了100多家人工智能初创公司</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/29/ai-will-get-cheaper-to-use-and-pricier-to-build-in-2027/" target="_blank" rel="noopener" data-cat="keji" data-summary="人工智能投资者和创始人预测，2027年将出现智能成本降低、基础设施整合以及对前沿实验室定价权施加压力等情况，这将重塑人工智能公司的竞争方式以及投资者下一次押注的方向。" data-title="AI will get cheaper to use, and pricier to build, in 2027" data-date="12-29 23:45" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-29 23:45</span>
          <span class="news-item-title">2027年，使用人工智能的成本将降低，而构建人工智能的成本将提高</span>
          <span class="news-item-title-en">AI will get cheaper to use, and pricier to build, in 2027</span>
          <span class="news-value-point">💡 人工智能投资者和创始人预测，2027年将出现智能成本降低、基础设施整合以及对前沿实验室定价权施加压力等情况，这将重塑人工智能公司的竞争方式以及投…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/049/430.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 29 日消息，乐享科技旗下 Zeroth 元点机器人今日在苏州举行 5,000 台人形机器人量产下线交付仪式。官方表示，这一节点标志着元点 M1 成为全球首款达成这一量产规模的消费级人形机器人。目前，乐享科技已累计完成百余项原创专利布局，其中发明专利占比超 70%。在发布会现场，元点机器人还邀请媒体和用户走进元点自建的人形机器人量产工厂，成为全球首家向媒体全链路开放自建量产工厂的消费级人形机器人企业。IT之家从元点机器人官方获悉，元点机器人自建了约 2,000 平方米的元点机器人自主量产工厂，目前日产能保持超过 100 台。作为参考，今年 1 月，元点在美国发布了人形机器人 M1。该机器人高度约 38.1cm，起售价 2,899 美元（IT之家注：现汇率约合 19,399" data-title="元点机器人官宣达成全球首个 5000 台消费级人形机器人量产交付" data-date="12-29 22:56" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-29 22:56</span>
          <span class="news-item-title">元点机器人官宣达成全球首个 5000 台消费级人形机器人量产交付</span>
          <span class="news-value-point">💡 IT之家 12 月 29 日消息，乐享科技旗下 Zeroth 元点机器人今日在苏州举行 5,000 台人形机器人量产下线交付仪式</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/games/1063188/sony-playstation-policy-update-ai-training" target="_blank" rel="noopener" data-cat="keji" data-summary="索尼可能在过去几个月里一直在使用从PlayStation账户自动收集的个人数据来训练其人工智能系统，尽管上周才告知用户这一变化。根据发送给PlayStation用户的通知（i" data-title="PlayStation has been training AI on your personal data for months" data-date="12-29 21:57" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-29 21:57</span>
          <span class="news-item-title">PlayStation 已经使用您的个人数据训练人工智能数月之久</span>
          <span class="news-item-title-en">PlayStation has been training AI on your personal data for months</span>
          <span class="news-value-point">💡 索尼可能在过去几个月里一直在使用从PlayStation账户自动收集的个人数据来训练其人工智能系统，尽管上周才告知用户这一变化</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/ai-artificial-intelligence/1058674/claude-docs-slides-office-suite-ai-slop" target="_blank" rel="noopener" data-cat="keji" data-summary="Claude版的Google Docs非常合理。如果你在工作中与Claude相处的时间很多，而我知道有这样的人，那么为什么不在聊天机器人旁边有一个方便的地方来创建可共享的文档呢？但有些难以捉摸的东西一直在困扰着我，" data-title="Claude’s office suite is a logical step toward workplace slopification" data-date="12-29 21:00" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-29 21:00</span>
          <span class="news-item-title">Claude 的办公套件是朝着工作场所简化方向迈出的合乎逻辑的一步</span>
          <span class="news-item-title-en">Claude’s office suite is a logical step toward workplace slopification</span>
          <span class="news-value-point">💡 Claude版的Google Docs非常合理</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/policy/1062287/democrats-congress-tech-policy-ai-data-centers" target="_blank" rel="noopener" data-cat="keji" data-summary="在2026年中期选举中，民主党人在大科技公司和人工智能监管问题上大放厥词。到了1月3日，他们将有机会将这些计划付诸实施。这场选举的主导信息是问责制和可负担性，其中一些" data-title="A guide to Congress’ big plans for Big Tech" data-date="12-29 21:00" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-29 21:00</span>
          <span class="news-item-title">国会对大型科技公司宏大计划的指南</span>
          <span class="news-item-title-en">A guide to Congress’ big plans for Big Tech</span>
          <span class="news-value-point">💡 在2026年中期选举中，民主党人在大科技公司和人工智能监管问题上大放厥词</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cwm22y797r2lo/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="keji" data-summary="特朗普（Donald Trump；川普）表态拒绝签署国会通过的芯片出口管制法案，却又不愿否决。他强调美中关系与农民利益优先，并把台湾芯片说成“中国（台湾！）制造”。他是否真正在意的是短期贸易成果与稀土杠杆？而台湾是否被当成美中谈判的筹码？" data-title="特朗普拒签芯片管制法案：对北京示好，还是把台湾当筹码？" data-date="12-29 13:47" data-source="BBC">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-29 13:47</span>
          <span class="news-item-title">特朗普拒签芯片管制法案：对北京示好，还是把台湾当筹码？</span>
          <span class="news-value-point">💡 特朗普（Donald Trump</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/28/ais-gift-to-workers-in-2027-could-be-more-security-holes-to-patch/" target="_blank" rel="noopener" data-cat="keji" data-summary="人工智能尚未带来就业灾难，但它正在挤压初级程序员的生存空间，同时创造了建筑工作，并可能增加对网络威胁防御人才的需求。" data-title="AI’s gift to workers in 2027 could be more security holes to patch" data-date="12-29 06:30" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-29 06:30</span>
          <span class="news-item-title">2027年，人工智能可能为员工带来的“礼物”是更多需要修补的安全漏洞</span>
          <span class="news-item-title-en">AI’s gift to workers in 2027 could be more security holes to patch</span>
          <span class="news-value-point">💡 人工智能尚未带来就业灾难，但它正在挤压初级程序员的生存空间，同时创造了建筑工作，并可能增加对网络威胁防御人才的需求</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/28/openai-thinks-perplexity-could-help-put-a-speed-limit-on-ai-researchers-see-some-blind-spots/" target="_blank" rel="noopener" data-cat="keji" data-summary="困惑度提供了一种准确衡量前沿人工智能模型能力的方法，但它并不像听起来那么简单。" data-title="Can a word-guessing game keep AI under control?" data-date="12-29 05:27" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-29 05:27</span>
          <span class="news-item-title">猜词游戏能控制人工智能吗？</span>
          <span class="news-item-title-en">Can a word-guessing game keep AI under control?</span>
          <span class="news-value-point">💡 困惑度提供了一种准确衡量前沿人工智能模型能力的方法，但它并不像听起来那么简单</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/28/when-openai-ships-your-roadmap-5-lessons-for-ai-founders-in-2027/" target="_blank" rel="noopener" data-cat="keji" data-summary="随着OpenAI和Anthropic进军新市场，一位风险投资家和两位科技公司高管分享了五条经验，供希望在2027年保持竞争力并取得成功的AI初创企业创始人借鉴。" data-title="When OpenAI ships your roadmap: 5 lessons for AI founders in 2027" data-date="12-29 04:33" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-29 04:33</span>
          <span class="news-item-title">当 OpenAI 发布其路线图时：2027 年人工智能创始人的 5 大经验教训</span>
          <span class="news-item-title-en">When OpenAI ships your roadmap: 5 lessons for AI founders in 2027</span>
          <span class="news-value-point">💡 随着OpenAI和Anthropic进军新市场，一位风险投资家和两位科技公司高管分享了五条经验，供希望在2027年保持竞争力并取得成功的AI初创…</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">13 条</span>
    </div>
        <a class="news-item" href="https://www.skysports.com/football/wrexham-vs-blackburn-rovers/report/560785" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="布莱克本以 1-0 战胜雷克瑟姆，结束了五场不胜的颓势，同时阻挡了红龙队冲击季后赛的步伐，安德里·古德约翰森再次成为雷克瑟姆的克星。" data-title="Gudjohnsen fires Blackburn past Wrexham" data-date="12-30 03:45" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-30 03:45</span>
          <span class="news-item-title">古德约翰森助攻布莱克本击败雷克瑟姆</span>
          <span class="news-item-title-en">Gudjohnsen fires Blackburn past Wrexham</span>
          <span class="news-value-point">💡 布莱克本以 1-0 战胜雷克瑟姆，结束了五场不胜的颓势，同时阻挡了红龙队冲击季后赛的步伐，安德里·古德约翰森再次成为雷克瑟姆的克星</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13025492/man-utd-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Man Utd latest: Juventus defender on January transfer shortlist" data-title="Man Utd latest: Juventus defender on January transfer shortlist" data-date="12-30 02:42" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-30 02:42</span>
          <span class="news-item-title">曼联最新消息：尤文图斯后卫入选1月转会候选名单</span>
          <span class="news-item-title-en">Man Utd latest: Juventus defender on January transfer shortlist</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025492/man-utd-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Man Utd latest: Juventus defender on January transfer shortlist" data-title="Man Utd latest: Juventus defender on January transfer shortlist" data-date="12-30 02:42" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-30 02:42</span>
          <span class="news-item-title">曼联最新消息：尤文图斯后卫入选1月转会候选名单</span>
          <span class="news-item-title-en">Man Utd latest: Juventus defender on January transfer shortlist</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/hull-city-vs-leeds-united/live/559619" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Relentless Leeds taking Hull apart LIVE!" data-title="Relentless Leeds taking Hull apart LIVE!" data-date="12-30 02:16" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-30 02:16</span>
          <span class="news-item-title">势不可挡的利兹联队正在直播中将赫尔城队打得溃不成军！</span>
          <span class="news-item-title-en">Relentless Leeds taking Hull apart LIVE!</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/tottenham-hotspur-vs-brighton-and-hove-albion/live/559623" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Kostoulas volleys in Brighton leveller at Spurs LIVE!" data-title="Kostoulas volleys in Brighton leveller at Spurs LIVE!" data-date="12-30 02:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-30 02:00</span>
          <span class="news-item-title">科斯图拉斯在热刺主场凌空抽射，帮助布莱顿扳平比分！直播中！</span>
          <span class="news-item-title-en">Kostoulas volleys in Brighton leveller at Spurs LIVE!</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/everton-vs-manchester-city/live/559617" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Everton vs Man City LIVE!" data-title="Everton vs Man City LIVE!" data-date="12-30 02:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-30 02:00</span>
          <span class="news-item-title">埃弗顿对曼城的直播！</span>
          <span class="news-item-title-en">Everton vs Man City LIVE!</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c8lyyzkwv29do?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在伊普斯维奇镇寻找加里·奥尼尔的替代者期间，索内·阿卢科很可能继续执教球队，带队参加接下来的两场英超联赛。" data-title="Aluko likely to lead Ipswich in next two games" data-date="12-30 01:20" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-30 01:20</span>
          <span class="news-item-title">阿卢科有望在接下来的两场比赛中率领伊普斯维奇出战</span>
          <span class="news-item-title-en">Aluko likely to lead Ipswich in next two games</span>
          <span class="news-value-point">💡 在伊普斯维奇镇寻找加里·奥尼尔的替代者期间，索内·阿卢科很可能继续执教球队，带队参加接下来的两场英超联赛</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/southampton-vs-west-ham-united/live/560781" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Southampton vs West Ham LIVE!" data-title="Southampton vs West Ham LIVE!" data-date="12-30 00:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-30 00:30</span>
          <span class="news-item-title">南安普敦对阵西汉姆联直播！</span>
          <span class="news-item-title-en">Southampton vs West Ham LIVE!</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c90kkgz05eg3o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="切尔西后卫韦斯利·福法纳（Wesley Fofana）向球迷道歉，称在上个月接受一位YouTuber的争议性采访后“保持沉默是一个错误”。" data-title="&#39;Mistake to stay quiet&#39; - Fofana apologises to Chelsea fans" data-date="12-29 22:17" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-29 22:17</span>
          <span class="news-item-title">“保持沉默是错误的”——福法纳向切尔西球迷道歉</span>
          <span class="news-item-title-en">'Mistake to stay quiet' - Fofana apologises to Chelsea fans</span>
          <span class="news-value-point">💡 切尔西后卫韦斯利·福法纳（Wesley Fofana）向球迷道歉，称在上个月接受一位YouTuber的争议性采访后“保持沉默是一个错误”</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c3lyyd8g4v44o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="前曼联中场球员保罗·博格巴敦促前球员在俱乐部本赛季陷入困境之际，停止在媒体上“抨击”现役球队。" data-title="Pogba urges legends to stop &#39;killing&#39; Man Utd in media" data-date="12-29 19:39" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-29 19:39</span>
          <span class="news-item-title">博格巴敦促传奇人物停止在媒体上“抹黑”曼联</span>
          <span class="news-item-title-en">Pogba urges legends to stop 'killing' Man Utd in media</span>
          <span class="news-value-point">💡 前曼联中场球员保罗·博格巴敦促前球员在俱乐部本赛季陷入困境之际，停止在媒体上“抨击”现役球队</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cq9vvm2yjp9yo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="BBC体育盘点了今年1月可能转会的几名中锋。" data-title="The potential striker signings that could save a club&#39;s season" data-date="12-29 16:21" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-29 16:21</span>
          <span class="news-item-title">可能拯救俱乐部赛季的潜在前锋签约</span>
          <span class="news-item-title-en">The potential striker signings that could save a club's season</span>
          <span class="news-value-point">💡 BBC体育盘点了今年1月可能转会的几名中锋</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cqvggey73kp7o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="BBC体育分析了可能影响阿森纳下个月以及未来转会窗口转会运作的情况。" data-title="Youth, exits and a left-side issue - Arsenal&#39;s transfer dilemmas" data-date="12-29 14:53" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-29 14:53</span>
          <span class="news-item-title">年轻球员、离队和左路问题——阿森纳的转会困境</span>
          <span class="news-item-title-en">Youth, exits and a left-side issue - Arsenal's transfer dilemmas</span>
          <span class="news-value-point">💡 BBC体育分析了可能影响阿森纳下个月以及未来转会窗口转会运作的情况</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13628206/rayan-cherki-considering-his-future-at-manchester-city-after-losing-starting-place-paper-talk" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="周二报纸的热门报道和转移谣言……" data-title="Papers: Cherki considering his Man City future" data-date="12-29 06:15" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-29 06:15</span>
          <span class="news-item-title">媒体报道：切尔基正在考虑他在曼城的未来</span>
          <span class="news-item-title-en">Papers: Cherki considering his Man City future</span>
          <span class="news-value-point">💡 周二报纸的热门报道和转移谣言……</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.nytimes.com/2026/12/29/insider/trump-cuba-strikes-fact-checking.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="我们的记者和视觉调查记者正在利用消息来源、照片、卫星图像和其他信息，为美国对古巴的袭击提供新的视角。" data-title="How The New York Times Is Fact-Checking Trump on Cuba Strikes" data-date="12-30 04:01" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-30 04:01</span>
          <span class="news-item-title">《纽约时报》如何对特朗普关于古巴袭击的言论进行事实核查</span>
          <span class="news-item-title-en">How The New York Times Is Fact-Checking Trump on Cuba Strikes</span>
          <span class="news-value-point">💡 我们的记者和视觉调查记者正在利用消息来源、照片、卫星图像和其他信息，为美国对古巴的袭击提供新的视角</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/nba/news/12040/13628399/anthony-davis-set-to-be-heading-to-golden-state-warriors-in-stunning-trade-with-draymond-green-going-to-washington-wizards" target="_blank" rel="noopener" data-cat="zonghe" data-summary="据美联社报道，安东尼·戴维斯（Anthony Davis）将加盟金州勇士队，与斯蒂芬·库里（Stephen Curry）并肩作战。这是一笔重磅交易，四次NBA总冠军得主德雷蒙德·格林（Draymond Green）将因此被送至华盛顿奇才队。" data-title="NBA All-Star Davis heading to Warriors in blockbuster trade" data-date="12-30 02:58" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-30 02:58</span>
          <span class="news-item-title">NBA 全明星戴维斯通过重磅交易加盟勇士队</span>
          <span class="news-item-title-en">NBA All-Star Davis heading to Warriors in blockbuster trade</span>
          <span class="news-value-point">💡 据美联社报道，安东尼·戴维斯（Anthony Davis）将加盟金州勇士队，与斯蒂芬·库里（Stephen Curry）并肩作战</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/darts/live-blog/12040/13627295/world-darts-championship-live-latest-scores-highlights-with-michael-van-gerwen-beau-greaves-and-luke-littler-in-action-at-alexandra-palace" target="_blank" rel="noopener" data-cat="zonghe" data-summary="World Darts Championship: MVG battling back from 3-0 down against Joyce LIVE!" data-title="World Darts Championship: MVG battling back from 3-0 down against Joyce LIVE!" data-date="12-30 02:30" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-30 02:30</span>
          <span class="news-item-title">世界飞镖锦标赛：MVG在对阵乔伊斯的比赛中从0-3落后奋起反击，正在直播！</span>
          <span class="news-item-title-en">World Darts Championship: MVG battling back from 3-0 down against Joyce LIVE!</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/f1/news/12040/13628391/christian-horner-ferrari-hold-exploratory-talks-with-former-red-bull-team-boss-amid-assessment-of-internal-external-candidates" target="_blank" rel="noopener" data-cat="zonghe" data-summary="据天空体育新闻了解，法拉利已与克里斯蒂安·霍纳（Christian Horner）进行会谈，以评估谁将接替弗雷德·瓦塞尔（Fred Vasseur）担任车队领队。" data-title="Ferrari hold talks with Horner and other candidates" data-date="12-30 01:42" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-30 01:42</span>
          <span class="news-item-title">法拉利与霍纳和其他候选人进行会谈</span>
          <span class="news-item-title-en">Ferrari hold talks with Horner and other candidates</span>
          <span class="news-value-point">💡 据天空体育新闻了解，法拉利已与克里斯蒂安·霍纳（Christian Horner）进行会谈，以评估谁将接替弗雷德·瓦塞尔（Fred Vasseu…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/samsungs-speedy-32-inch-odyssey-g7-gaming-monitor-is-an-incredible-usd400-off-an-all-time-low-upgrade-to-a-dual-mode-165-330hz-oled-display-only-usd599" target="_blank" rel="noopener" data-cat="zonghe" data-summary="使用三星 32 英寸 Odyssey OLED G7 显示器升级您的显示设备，立省超过 400 美元（45%）。在三星以仅 599 美元的价格入手一款双模式 4K 电竞显示器，其刷新率高达 165Hz，在 FHD 分辨率下可达 330Hz。" data-title="Samsung’s speedy 32-inch Odyssey G7 gaming monitor is an incredible $400 off, an all-time low" data-date="12-30 01:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-30 01:00</span>
          <span class="news-item-title">三星32英寸Odyssey G7高速电竞显示器现享400美元超值优惠，创历史新低</span>
          <span class="news-item-title-en">Samsung’s speedy 32-inch Odyssey G7 gaming monitor is an incredible $400 off, an all-time low</span>
          <span class="news-value-point">💡 使用三星 32 英寸 Odyssey OLED G7 显示器升级您的显示设备，立省超过 400 美元（45%）</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/darts/news/12040/13628301/world-darts-championship-stephen-bunting-dominates-raymond-van-barneveld-as-dave-chisnall-and-cam-crabtree-both-win" target="_blank" rel="noopener" data-cat="zonghe" data-summary="周二下午，两届半决赛选手斯蒂芬·邦廷（Stephen Bunting）战胜荷兰传奇人物雷蒙德·范·巴尼维尔德（Raymond van Barneveld），结束了后者在世界飞镖锦标赛的征程。" data-title="Bunting ends Van Barneveld&#39;s run to cruise into last 16 of Worlds" data-date="12-30 01:00" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-30 01:00</span>
          <span class="news-item-title">邦廷终结范·巴尼维尔特的征程，轻松晋级世锦赛16强</span>
          <span class="news-item-title-en">Bunting ends Van Barneveld's run to cruise into last 16 of Worlds</span>
          <span class="news-value-point">💡 周二下午，两届半决赛选手斯蒂芬·邦廷（Stephen Bunting）战胜荷兰传奇人物雷蒙德·范·巴尼维尔德（Raymond van Barne…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/video-games/retro-gaming/mysterious-ps3-disc-error-prevents-pre-2010-games-from-running-on-original-consoles-collectors-blame-a-latent-flaw-in-black-label-pressings-that-damages-discs-encryption-keys" target="_blank" rel="noopener" data-cat="zonghe" data-summary="大量关于PS3错误80010514的报告可能与早期游戏光盘的潜在制造缺陷有关。一些在2010年之前发行的游戏，即使在看似完美的状态下也无法运行。受影响的光盘在越狱的游戏机上仍然可以正常运行，" data-title="Mysterious PS3 disc error prevents pre-2010 games from running on original consoles" data-date="12-30 00:45" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-30 00:45</span>
          <span class="news-item-title">神秘的PS3光盘错误导致2010年以前的游戏无法在原版主机上运行</span>
          <span class="news-item-title-en">Mysterious PS3 disc error prevents pre-2010 games from running on original consoles</span>
          <span class="news-value-point">💡 大量关于PS3错误80010514的报告可能与早期游戏光盘的潜在制造缺陷有关</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-30/10756950.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="光明网讯中央农村工作会议明确提出“要着力保障粮食等重要农产品稳定供给，统筹保数量、保多样、保质量，做好农资保供稳价，切实抓好农业防灾减灾。”" data-title="“好好吃饭”！饭碗里的新变化：吃饱、吃好、吃放心" data-date="12-30 00:38" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-30 00:38</span>
          <span class="news-item-title">“好好吃饭”！饭碗里的新变化：吃饱、吃好、吃放心</span>
          <span class="news-value-point">💡 光明网讯中央农村工作会议明确提出“要着力保障粮食等重要农产品稳定供给，统筹保数量、保多样、保质量，做好农资保供稳价，切实抓好农业防灾减灾</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/gadgets/1063007/beats-powerbeats-pro-2-google-nest-thermostat-deal-sale" target="_blank" rel="noopener" data-cat="zonghe" data-summary="如果多锻炼是您新年计划中的一项，那么我们最喜爱的几款健身耳机之一——Beats Powerbeats Pro 2——的价格已降至历史新低。从现在起至12月31日，您可以以169.99美元（比原价优惠80美元）的价格购买黑灰色款。" data-title="The Beats Powerbeats Pro 2 are $80 off, marking a new low price" data-date="12-30 00:30" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-30 00:30</span>
          <span class="news-item-title">Beats Powerbeats Pro 2降价80美元，创历史新低</span>
          <span class="news-item-title-en">The Beats Powerbeats Pro 2 are $80 off, marking a new low price</span>
          <span class="news-value-point">💡 如果多锻炼是您新年计划中的一项，那么我们最喜爱的几款健身耳机之一——Beats Powerbeats Pro 2——的价格已降至历史新低</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-30/10756946.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="今年，国家推出一系列针对性举措，用心用情办好民生实事，让“一老一小”得到更细致、更温暖的呵护。" data-title="今年这些民生政策直达家门口 呵护“一老一小”更暖心" data-date="12-30 00:23" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-30 00:23</span>
          <span class="news-item-title">今年这些民生政策直达家门口 呵护“一老一小”更暖心</span>
          <span class="news-value-point">💡 今年，国家推出一系列针对性举措，用心用情办好民生实事，让“一老一小”得到更细致、更温暖的呵护</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/29/world/americas/cuba-strikes-blackouts-food-economy.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="在周一的军事打击之前，古巴人已经忍受了数月的停电、排队买粮和物价飞涨。这些苦难也对古巴政府的生存构成威胁。" data-title="U.S. Attack on Cuba Comes After Year of Economic Crisis and Blackouts" data-date="12-30 00:11" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-30 00:11</span>
          <span class="news-item-title">美国对古巴的袭击发生在一年的经济危机和停电之后</span>
          <span class="news-item-title-en">U.S. Attack on Cuba Comes After Year of Economic Crisis and Blackouts</span>
          <span class="news-value-point">💡 在周一的军事打击之前，古巴人已经忍受了数月的停电、排队买粮和物价飞涨</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/racing/news/12040/13628375/newbury-smokehouse-continues-dream-season-for-jamie-snowden-and-gavin-sheehan" target="_blank" rel="noopener" data-cat="zonghe" data-summary="杰米·斯诺登（Jamie Snowden）的Smokehouse在纽伯里举行的Coral Challow新秀障碍赛中表现出色，带来了一点小惊喜。" data-title="Smokehouse continues dream season for Snowden and Sheehan" data-date="12-30 00:11" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-30 00:11</span>
          <span class="news-item-title">Smokehouse继续为Snowden和Sheehan带来梦幻般的赛季</span>
          <span class="news-item-title-en">Smokehouse continues dream season for Snowden and Sheehan</span>
          <span class="news-value-point">💡 杰米·斯诺登（Jamie Snowden）的Smokehouse在纽伯里举行的Coral Challow新秀障碍赛中表现出色，带来了一点小惊喜</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/049/438.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 30 日消息，Epic 今日送出的游戏是《岛屿生存者》（The Survivalists），支持中文。一旦领取永久入库，限时 24 小时。下一款免费游戏将于 12 月 31 日公布。领取链接：《岛屿生存者》据介绍，《岛屿生存者》以《脱逃者》的世界为舞台，是一款蕴藏各种冒险的求生沙盒游戏，玩家可与多达三名朋友一起在险恶绝境中进行探索、建造、制作物品，甚或是训练猴子。IT之家附《岛屿生存者》游戏简介：充满各种可能的冒险世界这座岛屿富有生命！在你探索并揭开岛屿秘密的同时，你新发现的家园将会随着日夜循环而变换。狩猎动物来获取食物（或被动物狩猎！），并访问不见得欢迎你的众多仙魔神怪敌人。从神秘陌生客那里取得任务，或在海滩上寻找被冲刷上岸的任务。准备好在系统生成的荒郊野岭里，跋涉探索" data-title="Epic 喜加一：《岛屿生存者》游戏免费领取，限时 24 小时" data-date="12-30 00:05" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-30 00:05</span>
          <span class="news-item-title">Epic 喜加一：《岛屿生存者》游戏免费领取，限时 24 小时</span>
          <span class="news-value-point">💡 IT之家 12 月 30 日消息，Epic 今日送出的游戏是《岛屿生存者》（The Survivalists），支持中文</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/tech/1063259/wooting-100he-gaming-keyboard" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Wooting将通过100HE重返全尺寸键盘市场，这款产品是Wooting近六年前推出的Wooting Two HE的继任者。100HE计划于2027年第三季度上市，但Wooting尚未公布其售价。其预告视频包括" data-title="Wooting’s 100HE is its next full-size keyboard, coming in 2027" data-date="12-30 00:04" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-30 00:04</span>
          <span class="news-item-title">Wooting的100HE是其下一款全尺寸键盘，将于2027年推出</span>
          <span class="news-item-title-en">Wooting’s 100HE is its next full-size keyboard, coming in 2027</span>
          <span class="news-value-point">💡 Wooting将通过100HE重返全尺寸键盘市场，这款产品是Wooting近六年前推出的Wooting Two HE的继任者</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/peripherals/gaming-headsets/razer-barracuda-v2-pro-review" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Razer的Barracuda V2 Pro是一款无线耳机，具备同步音频、内置和可拆卸麦克风、ANC、70小时的电池续航时间和可折叠设计。" data-title="Razer Barracuda V2 Pro review: Even more portable" data-date="12-30 00:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-30 00:00</span>
          <span class="news-item-title">Razer（雷蛇）Barracuda V2 Pro评测：便携性更上一层楼</span>
          <span class="news-item-title-en">Razer Barracuda V2 Pro review: Even more portable</span>
          <span class="news-value-point">💡 Razer的Barracuda V2 Pro是一款无线耳机，具备同步音频、内置和可拆卸麦克风、ANC、70小时的电池续航时间和可折叠设计</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-30 04:14（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
