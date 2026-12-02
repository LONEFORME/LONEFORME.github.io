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
      <span>2026-12-02 12:50 抓取更新</span>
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
  <div class="ov-item"><span class="ov-num">9</span><span class="ov-label">独立信源</span></div>
  <div class="ov-item"><span class="ov-num">4</span><span class="ov-label">覆盖频道</span></div>
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×19 · 天空体育×11</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.chinanews.com.cn/gn/2026/12-02/10741261.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="云南省应急管理厅12月1日公布《红河元阳“4·30”较大道路交通事故调查报告》。" data-title="云南元阳“4·30”较大道路交通事故调查报告发布" data-date="12-02 12:45" data-source="中国新闻网">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
        <span class="hero-featured-date">🕒 12-02 12:45</span>
      </div>
      <h2 class="hero-featured-title">云南元阳“4·30”较大道路交通事故调查报告发布</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.chinanews.com.cn/gj/2026/12-02/10741265.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="中新网12月2日电 据美联社报道，当地时间12月1日，英伟达首席执行官黄仁勋在美国国会山结束了一场长达约12小时的闭门质询。" data-title="美媒：黄仁勋接受约12小时闭门质询 再次致歉" data-date="12-02 12:50" data-source="中国新闻网">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
      </div>
      <p class="hero-sub-title">美媒：黄仁勋接受约12小时闭门质询 再次致歉</p>
    </a>
    <a class="hero-sub-card" href="https://www.bbc.co.uk/sport/football/articles/cqe8762x3w35o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Coventry City striker Brandon Thomas-Asante scores his first Premier League goals against Ipswich to complete fairytale rise from non-league." data-title="From non-league to Premier League - Thomas-Asante relishes fairytale rise" data-date="12-02 07:44" data-source="BBC">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-bbc">🇬🇧 BBC</span>
      </div>
      <p class="hero-sub-title">From non-league to Premier League - Thomas-Asante relishes fairytale rise</p>
    </a>
    <a class="hero-sub-card" href="https://www.ithome.com/1/035/624.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 2 日消息，尽管 Valve 还没有发布官方公告，但数据挖掘的结果显示，《半衰期 3》正在开发当中。发售日期依旧遥遥无期，不过玩家已经看到了这款射击游戏一个早期版本的画面。这批截图据推测出自 2011 年，和近期代号 HLX 的新版本差别很大。泄露截图最早出现在 Valve Cut Content Wiki 的 Discord 社群。目前没有开发者出面证实这些素材的真实性，但场景风格延续了这个系列一贯的气质。工业风的下水道场景借鉴了《半衰期 2》的设计；但画面里的光照效果又让人觉得，这些图片是在更晚的时候渲染出来的。IT之家注意到，一个流行的猜想是，这些画面的特效是用《半衰期：爱莉克斯》的工具处理得到的。这款 VR 作品 2020 年首发，之后改版，成为 Steam Fr" data-title="消息称《半衰期 3》早期画面泄露，项目仍在推进" data-date="12-02 12:20" data-source="IT之家">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-cn">🇨🇳 IT之家</span>
      </div>
      <p class="hero-sub-title">消息称《半衰期 3》早期画面泄露，项目仍在推进</p>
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
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-02/10741261.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="云南省应急管理厅12月1日公布《红河元阳“4·30”较大道路交通事故调查报告》。" data-title="云南元阳“4·30”较大道路交通事故调查报告发布" data-date="12-02 12:45" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-02 12:45</span>
          <span class="news-item-title">云南元阳“4·30”较大道路交通事故调查报告发布</span>
          <span class="news-value-point">💡 云南省应急管理厅12月1日公布《红河元阳“4·30”较大道路交通事故调查报告》</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-02/10741246.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月2日电 (记者 张素)记者2日从中国最高人民法院获悉，今年前三季度，全国法院受理破产案件2.6万余件，审结1.8万余件，破产制度效能不断释放。" data-title="今年前三季度中国法院审结破产案件1.8万余件" data-date="12-02 12:20" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-02 12:20</span>
          <span class="news-item-title">今年前三季度中国法院审结破产案件1.8万余件</span>
          <span class="news-value-point">💡 中新社北京12月2日电 (记者 张素)记者2日从中国最高人民法院获悉，今年前三季度，全国法院受理破产案件2.6万余件，审结1.8万余件，破产制度…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-02/10741254.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月2日电 12月2日，国务院台办举行例行新闻发布会。国台办发言人朱凤莲回应中国国民党副主席张荣恭率金门县长当选人陈玉珍等人赴北京相关提问时表示，在坚持“九二共识”、反对“台独”的共同政治基础上，我们与中国国民党及有关县市加强交流交往，增进政治互信，保持良性互动，对维护台海和平稳定、增进同胞亲情福祉具有重要积极意义。金门各界期望参与两岸融合发展的声音，我们听到了。我们会积极研究金门乡亲代表提出的诉求。只要有利于金门发展的措施，只要是有利于增进金门乡亲利益福祉的事，我们都会记在心上、做实做好。(中新网“燕新台”工作室)" data-title="陈玉珍当选金门县长后赴京 国台办回应" data-date="12-02 12:19" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-02 12:19</span>
          <span class="news-item-title">陈玉珍当选金门县长后赴京 国台办回应</span>
          <span class="news-value-point">💡 中新网12月2日电 12月2日，国务院台办举行例行新闻发布会</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-02/10741253.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月2日电 12月2日，国务院台办举行例行新闻发布会。有记者问，台湾传出民进党当局拟在明年春节前后启动“内阁”改组，请问大陆方面如何看待民进党选后的权力重组与人事布局？" data-title="国台办回应民进党拟改组所谓“内阁”" data-date="12-02 12:17" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-02 12:17</span>
          <span class="news-item-title">国台办回应民进党拟改组所谓“内阁”</span>
          <span class="news-value-point">💡 中新网12月2日电 12月2日，国务院台办举行例行新闻发布会</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-02/10741232.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京12月2日电 (曹旭帆)12月1日，第四次全国农业普查宣传月暨北京市第四次全国农业普查宣传月启动仪式在北京举办。据悉，本次农业普查现场登记工作将于2027年1月1日全面启动。" data-title="第四次全国农业普查宣传月在北京启动 现场登记2027年1月1日全面开启" data-date="12-02 12:03" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-02 12:03</span>
          <span class="news-item-title">第四次全国农业普查宣传月在北京启动 现场登记2027年1月1日全面开启</span>
          <span class="news-value-point">💡 中新网北京12月2日电 (曹旭帆)12月1日，第四次全国农业普查宣传月暨北京市第四次全国农业普查宣传月启动仪式在北京举办</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/01/business/economy/lutnick-nvidia-testify.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="The administration said Commerce Secretary Howard Lutnick would appear before the Senate Banking Committee, after lawmakers said earlier that he had refused." data-title="White House Confirms Lutnick Will Testify, Reversing Earlier Refusal" data-date="12-02 11:51" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-02 11:51</span>
          <span class="news-item-title">White House Confirms Lutnick Will Testify, Reversing Earlier Refusal</span>
          <span class="news-value-point">💡 The administration said Commerce Secretary Howard Lutnick would appear b…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-02/10741225.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="新华社广州12月2日电(记者孙楠、马晓澄)12月1日至3日，2026年“读懂中国”国际会议在广州举办，主题是“读懂天下大势——中国发展的确定性与世界共同繁荣的新机遇”。2日，中共中央政治局委员、中宣部部长李书磊出席开幕式，宣读习近平主席给“读懂中国之友”的复信并作主旨演讲。中共中央政治局委员、广东省委书记黄坤明出席开幕式并致辞。" data-title="2026年“读懂中国”国际会议在广州举办 李书磊宣读习近平主席复信并发表主旨演讲" data-date="12-02 11:42" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-02 11:42</span>
          <span class="news-item-title">2026年“读懂中国”国际会议在广州举办 李书磊宣读习近平主席复信并发表主旨演讲</span>
          <span class="news-value-point">💡 新华社广州12月2日电(记者孙楠、马晓澄)12月1日至3日，2026年“读懂中国”国际会议在广州举办，主题是“读懂天下大势——中国发展的确定性与…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-02/10741235.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京12月2日电 (记者 孙自法)中国科学院空天信息创新研究院(空天院)12月2日发布消息说，该院近日在其所属中国遥感卫星地面站密云站成功完成国内激光通信最高速率地面无线实验验证，可为中国遥感卫星和第六代移动通信(6G)卫星网络提供太比特每秒(Tbps)级高速通信技术方案。" data-title="中国完成国内激光通信最高速率无线实验验证 助力卫星网络高速通信" data-date="12-02 11:40" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-02 11:40</span>
          <span class="news-item-title">中国完成国内激光通信最高速率无线实验验证 助力卫星网络高速通信</span>
          <span class="news-value-point">💡 中新网北京12月2日电 (记者 孙自法)中国科学院空天信息创新研究院(空天院)12月2日发布消息说，该院近日在其所属中国遥感卫星地面站密云站成功…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-02/10741193.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社圣保罗12月1日电 (记者 林春茵)巴西外交部12月1日晚宣布，将中国公民赴巴短期免签政策延长至2028年12月31日。" data-title="巴西延长中国公民赴巴短期免签政策至2028年底" data-date="12-02 11:24" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-02 11:24</span>
          <span class="news-item-title">巴西延长中国公民赴巴短期免签政策至2028年底</span>
          <span class="news-value-point">💡 中新社圣保罗12月1日电 (记者 林春茵)巴西外交部12月1日晚宣布，将中国公民赴巴短期免签政策延长至2028年12月31日</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-02/10741172.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月2日电 美国苹果公司执行董事长蒂姆·库克1日在社交媒体发文哀悼沃伦·巴菲特。" data-title="美国苹果公司执行董事长蒂姆·库克发文哀悼沃伦·巴菲特" data-date="12-02 10:57" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-02 10:57</span>
          <span class="news-item-title">美国苹果公司执行董事长蒂姆·库克发文哀悼沃伦·巴菲特</span>
          <span class="news-value-point">💡 中新网12月2日电 美国苹果公司执行董事长蒂姆·库克1日在社交媒体发文哀悼沃伦·巴菲特</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-02/10741140.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="今天(2日)，国务院新闻办公室召开发布会，发布《〈残疾人权利公约〉通过20年来中国残疾人权利保障的行动与成就》白皮书。" data-title="20年间增长7倍多 残疾人家庭收入稳步提升" data-date="12-02 10:26" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-02 10:26</span>
          <span class="news-item-title">20年间增长7倍多 残疾人家庭收入稳步提升</span>
          <span class="news-value-point">💡 今天(2日)，国务院新闻办公室召开发布会，发布《〈残疾人权利公约〉通过20年来中国残疾人权利保障的行动与成就》白皮书</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/ck4gnjx4xee0o/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="shizheng" data-summary="据中国央视报道，朝鲜（北韩）领导人金正恩与中国国家主席习近平在北京举行的双边会谈已经结束。对于这次访华，目前我们都知道什么？" data-title="金正恩国事访问中国并与习近平会谈 目前我们都知道什么" data-date="12-02 09:55" data-source="BBC">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-02 09:55</span>
          <span class="news-item-title">金正恩国事访问中国并与习近平会谈 目前我们都知道什么</span>
          <span class="news-value-point">💡 据中国央视报道，朝鲜（北韩）领导人金正恩与中国国家主席习近平在北京举行的双边会谈已经结束</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/01/climate/house-pass-baaja-permitting-energy.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="The far-reaching bill, the biggest rewrite of environmental laws in a generation, was the target of intense lobbying. President Trump is expected to sign it." data-title="House Passes BAAJA Permitting Bill, Sending to Trump to Sign" data-date="12-02 07:51" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-02 07:51</span>
          <span class="news-item-title">House Passes BAAJA Permitting Bill, Sending to Trump to Sign</span>
          <span class="news-value-point">💡 The far-reaching bill, the biggest rewrite of environmental laws in a ge…</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/01/once-worth-over-1b-bankrupt-character-ai-is-poised-to-sell-user-data-for-10m-to-an-anonymous-bidder/" target="_blank" rel="noopener" data-cat="shizheng" data-summary="42个州的司法部长正试图阻止Character.AI的数据销售交易，他们认为买方没有义务遵守该聊天机器人的隐私政策。" data-title="Once worth over $1B, bankrupt Character.AI is poised to sell user data for $10M to an anonymous bidder" data-date="12-02 05:21" data-source="TechCrunch">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-02 05:21</span>
          <span class="news-item-title">曾估值超过10亿美元的Character.AI已然破产，正准备以1000万美元的价格将用户数据出售给一位匿名竞标者。</span>
          <span class="news-item-title-en">Once worth over $1B, bankrupt Character.AI is poised to sell user data for $10M to an anonymous bidder</span>
          <span class="news-value-point">💡 42个州的司法部长正试图阻止Character.AI的数据销售交易，他们认为买方没有义务遵守该聊天机器人的隐私政策</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/01/world/middleeast/eisenkot-coalition-forming-new-government.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="加迪·艾森科特表示，他已与反对总理本雅明·内塔尼亚胡的政党达成联合协议。投票和权力交接可能在几天内进行。" data-title="Israel’s Eisenkot Poised to Form New Government Without Netanyahu" data-date="12-02 01:44" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-02 01:44</span>
          <span class="news-item-title">以色列的艾森科特准备在没有内塔尼亚胡的情况下组建新政府</span>
          <span class="news-item-title-en">Israel’s Eisenkot Poised to Form New Government Without Netanyahu</span>
          <span class="news-value-point">💡 加迪·艾森科特表示，他已与反对总理本雅明·内塔尼亚胡的政党达成联合协议</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-02/10741265.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="中新网12月2日电 据美联社报道，当地时间12月1日，英伟达首席执行官黄仁勋在美国国会山结束了一场长达约12小时的闭门质询。" data-title="美媒：黄仁勋接受约12小时闭门质询 再次致歉" data-date="12-02 12:50" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-02 12:50</span>
          <span class="news-item-title">美媒：黄仁勋接受约12小时闭门质询 再次致歉</span>
          <span class="news-value-point">💡 中新网12月2日电 据美联社报道，当地时间12月1日，英伟达首席执行官黄仁勋在美国国会山结束了一场长达约12小时的闭门质询</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cqx2xe7x66n2o/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="keji" data-summary="Nvidia黄仁勋在国会山庄接受委员质询。他不认为自己向黄乐提供过敏感资讯，并承认在个人生活方面犯下的错误。特朗普（川普）称其声明诚实。" data-title="辉达黄仁勋美国国会作证：不认为曾向黄乐泄漏感资讯" data-date="12-02 12:50" data-source="BBC">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-02 12:50</span>
          <span class="news-item-title">辉达黄仁勋美国国会作证：不认为曾向黄乐泄漏感资讯</span>
          <span class="news-value-point">💡 Nvidia黄仁勋在国会山庄接受委员质询</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/01/us/politics/congress-jensen-huang-hearings.html" target="_blank" rel="noopener" data-cat="keji" data-summary="Members of Congress emerged from a lengthy interview with the Nvidia chief saying he failed to answer key questions and was willfully blind about his conduct." data-title="Nvidia’s Jensen Huang Tells Congress He Doesn’t Think He Revealed Secrets During Affair" data-date="12-02 11:52" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-02 11:52</span>
          <span class="news-item-title">Nvidia’s Jensen Huang Tells Congress He Doesn’t Think He Revealed Secrets During Affair</span>
          <span class="news-value-point">💡 Members of Congress emerged from a lengthy interview with the Nvidia chi…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-02/10741133.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="黄仁勋接受超8小时质询，现场就婚外情道歉；特朗普：应该让他回到正事上；英伟达领涨AI股 | 国际早察" data-title="黄仁勋接受超8小时质询 特朗普：应该让他回到正事上" data-date="12-02 10:14" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-02 10:14</span>
          <span class="news-item-title">黄仁勋接受超8小时质询 特朗普：应该让他回到正事上</span>
          <span class="news-value-point">💡 黄仁勋接受超8小时质询，现场就婚外情道歉</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/01/business/nvidia-china-ai-chips.html" target="_blank" rel="noopener" data-cat="keji" data-summary="Corporate filings show that nearly 400 servers equipped with some of Nvidia’s most powerful A.I. chips ended up at companies tied to Alice Huang and her family." data-title="Restricted Nvidia Chips Found at Firms in China Linked to Alice Huang" data-date="12-02 08:50" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-02 08:50</span>
          <span class="news-item-title">Restricted Nvidia Chips Found at Firms in China Linked to Alice Huang</span>
          <span class="news-value-point">💡 Corporate filings show that nearly 400 servers equipped with some of Nvi…</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/514331.html" target="_blank" rel="noopener" data-cat="keji" data-summary="明年要把72颗Rubin送进太空" data-title="黄仁勋缺席GTC，英伟达照样放开源大招：旗舰开源模型更新，主攻Coding和Agent" data-date="12-02 08:05" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-02 08:05</span>
          <span class="news-item-title">黄仁勋缺席GTC，英伟达照样放开源大招：旗舰开源模型更新，主攻Coding和Agent</span>
          <span class="news-value-point">💡 明年要把72颗Rubin送进太空</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/01/nvidia-ceo-jensen-huangs-affair-with-alleged-chinese-spy-a-timeline/" target="_blank" rel="noopener" data-cat="keji" data-summary="这是我们对英伟达联合创始人兼首席执行官黄仁勋辞职和复职以来所发生事件的最新时间表。" data-title="The unfolding Jensen Huang scandal: a timeline" data-date="12-02 07:45" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-02 07:45</span>
          <span class="news-item-title">正在发酵的黄仁勋丑闻：时间线</span>
          <span class="news-item-title-en">The unfolding Jensen Huang scandal: a timeline</span>
          <span class="news-value-point">💡 这是我们对英伟达联合创始人兼首席执行官黄仁勋辞职和复职以来所发生事件的最新时间表</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/01/you-can-now-use-claude-by-talking-to-your-apple-watch/" target="_blank" rel="noopener" data-cat="keji" data-summary="全新的Apple Watch专用Claude应用程序意味着用户可以通过简单的语音指令与聊天机器人进行互动。" data-title="You can now use Claude by talking to your Apple Watch" data-date="12-02 07:25" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-02 07:25</span>
          <span class="news-item-title">您现在可以通过与 Apple Watch 对话来使用 Claude 了</span>
          <span class="news-item-title-en">You can now use Claude by talking to your Apple Watch</span>
          <span class="news-value-point">💡 全新的Apple Watch专用Claude应用程序意味着用户可以通过简单的语音指令与聊天机器人进行互动</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/policy/1048479/nvidia-ceo-jensen-huang-capitol-hill" target="_blank" rel="noopener" data-cat="keji" data-summary="英伟达新近复职的首席执行官黄仁勋在混乱中开启了他在国会山轰动一时的一周。当他走进雷伯恩众议院办公大楼时，迅速被在大厅里排队等候他到来的记者们团团围住，他们大声喊着各种问题。" data-title="Jensen Huang’s congressional gauntlet is just getting started" data-date="12-02 06:53" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-02 06:53</span>
          <span class="news-item-title">Jensen Huang 的国会挑战才刚刚开始</span>
          <span class="news-item-title-en">Jensen Huang’s congressional gauntlet is just getting started</span>
          <span class="news-value-point">💡 英伟达新近复职的首席执行官黄仁勋在混乱中开启了他在国会山轰动一时的一周</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/tech/1048416/google-ai-training-settings-search-history" target="_blank" rel="noopener" data-cat="keji" data-summary="正如TechCrunch此前报道的那样，Google正在推出一项新设置，让您在不关闭搜索历史记录的情况下，阻止其AI模型使用您的活动进行训练。这是对今年早些时候一项政策变更的逆转，该政策变更要求" data-title="Google will allow you to opt out of AI training without losing your search history" data-date="12-02 06:15" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-02 06:15</span>
          <span class="news-item-title">Google将允许您选择退出人工智能训练，而不会丢失您的搜索历史记录</span>
          <span class="news-item-title-en">Google will allow you to opt out of AI training without losing your search history</span>
          <span class="news-value-point">💡 正如TechCrunch此前报道的那样，Google正在推出一项新设置，让您在不关闭搜索历史记录的情况下，阻止其AI模型使用您的活动进行训练</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/01/spacex-is-planning-to-launch-19-billion-of-chips-into-space-every-year/" target="_blank" rel="noopener" data-cat="keji" data-summary="SpaceX 和英伟达公布了埃隆·马斯克未来星链星座的芯片配置。" data-title="SpaceX is planning to launch $19 billion of chips into space every year" data-date="12-02 05:31" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-02 05:31</span>
          <span class="news-item-title">SpaceX计划每年向太空发射价值190亿美元的芯片</span>
          <span class="news-item-title-en">SpaceX is planning to launch $19 billion of chips into space every year</span>
          <span class="news-value-point">💡 SpaceX 和英伟达公布了埃隆·马斯克未来星链星座的芯片配置</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/motherboards/msi-teases-new-z990-motherboard-ahead-of-intel-nova-lake-cpu-reveal-confirming-lga-1954-branding-motherboard-showcases-2l-ilm-double-cpu-retention-arm-design" target="_blank" rel="noopener" data-cat="keji" data-summary="微星预告了其MAG Z990 TOMAHAWK WIFI7，并在视频中额外预告了一款白色的TOMAHAWK TI。" data-title="MSI teases new Z990 motherboard ahead of Intel Nova Lake CPU reveal, confirming LGA 1954 branding" data-date="12-02 05:30" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-02 05:30</span>
          <span class="news-item-title">在英特尔 Nova Lake 处理器发布之前，微星预告了新款 Z990 主板，并确认了 LGA 1954 品牌</span>
          <span class="news-item-title-en">MSI teases new Z990 motherboard ahead of Intel Nova Lake CPU reveal, confirming LGA 1954 branding</span>
          <span class="news-value-point">💡 微星预告了其MAG Z990 TOMAHAWK WIFI7，并在视频中额外预告了一款白色的TOMAHAWK TI</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/ai-artificial-intelligence/1048360/anthropic-seemed-poised-to-end-privacy-then-its-research-dropped" target="_blank" rel="noopener" data-cat="keji" data-summary="几天来，人工智能界的谣言甚嚣尘上——不是关于所谓的中国间谍或大规模IPO，而是关于我们所熟知的互联网加密的终结。知名评论人士担心Anthropic的内部人工智能模型已经破解了2048位RSA加密算法。" data-title="Anthropic seemed poised to end privacy — then its research dropped" data-date="12-02 05:07" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-02 05:07</span>
          <span class="news-item-title">Anthropic似乎即将终结隐私——然后其研究就停滞了</span>
          <span class="news-item-title-en">Anthropic seemed poised to end privacy — then its research dropped</span>
          <span class="news-value-point">💡 几天来，人工智能界的谣言甚嚣尘上——不是关于所谓的中国间谍或大规模IPO，而是关于我们所熟知的互联网加密的终结</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/cpus/amd-launches-new-ryzen-8000-apus-for-the-am5-socket-ryzen-7-8695g-includes-eight-zen-4-cores-radeon-780m-igpu-and-npu" target="_blank" rel="noopener" data-cat="keji" data-summary="AMD 正在通过多款新的 APU 型号来扩展其 Ryzen 8000 系列，这些型号为插槽式台式机处理器增加了 NPU。" data-title="AMD launches new Ryzen 8000 APUs for the AM5 socket" data-date="12-02 05:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-02 05:00</span>
          <span class="news-item-title">AMD为AM5插槽推出全新Ryzen 8000 APU</span>
          <span class="news-item-title-en">AMD launches new Ryzen 8000 APUs for the AM5 socket</span>
          <span class="news-value-point">💡 AMD 正在通过多款新的 APU 型号来扩展其 Ryzen 8000 系列，这些型号为插槽式台式机处理器增加了 NPU</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/01/metas-muse-charm-is-officially-on-sale/" target="_blank" rel="noopener" data-cat="keji" data-summary="这家社交媒体巨头的新款人工智能可穿戴设备已正式上市，成为今年价格较高的圣诞袜礼物之一。" data-title="Meta’s Muse Charm is officially on sale" data-date="12-02 04:11" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-02 04:11</span>
          <span class="news-item-title">Meta的Muse Charm现已正式发售</span>
          <span class="news-item-title-en">Meta’s Muse Charm is officially on sale</span>
          <span class="news-value-point">💡 这家社交媒体巨头的新款人工智能可穿戴设备已正式上市，成为今年价格较高的圣诞袜礼物之一</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cqe8762x3w35o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Coventry City striker Brandon Thomas-Asante scores his first Premier League goals against Ipswich to complete fairytale rise from non-league." data-title="From non-league to Premier League - Thomas-Asante relishes fairytale rise" data-date="12-02 07:44" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-02 07:44</span>
          <span class="news-item-title">From non-league to Premier League - Thomas-Asante relishes fairytale rise</span>
          <span class="news-value-point">💡 Coventry City striker Brandon Thomas-Asante scores his first Premier Lea…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13618823/aston-villa-transfer-news-alejandro-garnacho-offered-way-out-of-villa-park-by-spanish-side-getafe-paper-talk" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="周三报纸的热门报道和转移谣言..." data-title="Papers: Garnacho offered Aston Villa exit by LaLiga club" data-date="12-02 07:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-02 07:00</span>
          <span class="news-item-title">Papers: Garnacho offered Aston Villa exit by LaLiga club</span>
          <span class="news-value-point">💡 周三报纸的热门报道和转移谣言...</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13618823/aston-villa-transfer-news-alejandro-garnacho-offered-way-out-of-villa-park-by-spanish-side-getafe-paper-talk" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="周三报纸的热门报道和转移谣言..." data-title="Papers: Garnacho offered Aston Villa exit by LaLiga club" data-date="12-02 07:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-02 07:00</span>
          <span class="news-item-title">Papers: Garnacho offered Aston Villa exit by LaLiga club</span>
          <span class="news-value-point">💡 周三报纸的热门报道和转移谣言...</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13618908/womens-world-cup-qualifying-play-offs-wales-and-scotland-beaten-but-republic-of-ireland-win-in-poland" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Wales were beaten 2-1 by Norway in the first leg of their Women&#39;s World Cup qualifying round two play-off first leg at the Cardiff City Stadium." data-title="Ireland win but Wales and Scotland beaten in World Cup qualifying play" data-date="12-02 06:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-02 06:00</span>
          <span class="news-item-title">Ireland win but Wales and Scotland beaten in World Cup qualifying play</span>
          <span class="news-value-point">💡 Wales were beaten 2-1 by Norway in the first leg of their Women's World …</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/coventry-city-vs-ipswich-town/report/559568" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Coventry moved six points clear of the Premier League relegation zone as Brandon Thomas-Asante&#39;s double gave them a 2-0 win over fellow newly promoted side Ipswich." data-title="Coventry move six points clear of drop zone with win over Ipswich" data-date="12-02 06:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-02 06:00</span>
          <span class="news-item-title">Coventry move six points clear of drop zone with win over Ipswich</span>
          <span class="news-value-point">💡 Coventry moved six points clear of the Premier League relegation zone as…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13279303/everton-transfers-latest-news-rumours-and-gossip-live-updates-goals-and-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Everton latest: Norgaard to see Achilles specialists" data-title="Everton latest: Norgaard to see Achilles specialists" data-date="12-02 03:50" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-02 03:50</span>
          <span class="news-item-title">Everton latest: Norgaard to see Achilles specialists</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c539gp1vjgk0o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Manchester United director of football Jason Wilcox has followed head coach Michael Carrick out of the club. What is going on at Old Trafford?" data-title="Wilcox out, anyone else? What does it mean for Pochettino and Man Utd?" data-date="12-02 03:34" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-02 03:34</span>
          <span class="news-item-title">Wilcox out, anyone else? What does it mean for Pochettino and Man Utd?</span>
          <span class="news-value-point">💡 Manchester United director of football Jason Wilcox has followed head co…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13279280/brentford-transfers-latest-news-rumours-and-gossip-live-updates-goals-and-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Brentford latest: Wilson ruled out of Arsenal game" data-title="Brentford latest: Wilson ruled out of Arsenal game" data-date="12-02 03:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-02 03:30</span>
          <span class="news-item-title">Brentford latest: Wilson ruled out of Arsenal game</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/ukraine-women-vs-england-women/report/578866" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="England took control of their Women&#39;s World Cup qualifying campaign by beating Ukraine 4-0 in the first leg of their second-round play-off tie." data-title="England take control of World Cup destiny with dominant Ukraine win" data-date="12-02 03:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-02 03:00</span>
          <span class="news-item-title">England take control of World Cup destiny with dominant Ukraine win</span>
          <span class="news-value-point">💡 England took control of their Women's World Cup qualifying campaign by b…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13163353/championship-news-transfer-latest-and-gossip-plus-efl-updates-from-league-one-and-league-two" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="EFL latest: Blackpool appoint Binnion as head coach after Man Utd exit" data-title="EFL latest: Blackpool appoint Binnion as head coach after Man Utd exit" data-date="12-02 02:20" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-02 02:20</span>
          <span class="news-item-title">EFL latest: Blackpool appoint Binnion as head coach after Man Utd exit</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c6gm3ny71ydxo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="切尔西主教练哈维·阿隆索表示，在周五输给诺丁汉森林的比赛中，球迷们对韦斯利·福法纳发出嘘声后，“他们有权做出这样的反应”。" data-title="Chelsea fans &#39;entitled&#39; to boo Fofana, says boss Alonso" data-date="12-02 01:19" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-02 01:19</span>
          <span class="news-item-title">主教练阿隆索表示，切尔西球迷“有权”对福法纳发出嘘声</span>
          <span class="news-item-title-en">Chelsea fans 'entitled' to boo Fofana, says boss Alonso</span>
          <span class="news-value-point">💡 切尔西主教练哈维·阿隆索表示，在周五输给诺丁汉森林的比赛中，球迷们对韦斯利·福法纳发出嘘声后，“他们有权做出这样的反应”</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13618826/ezri-konsa-arsenal-defender-discusses-competition-with-the-returning-william-saliba-and-importance-of-mikel-arteta" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="埃兹里·孔萨对威廉·萨利巴伤愈复出后将带来的良性竞争表示欢迎，并表示米克尔·阿尔特塔在阿森纳中后卫方面“很头疼”。" data-title="Konsa relishing Saliba competition as Arteta faces &#39;headache&#39;" data-date="12-02 01:11" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-02 01:11</span>
          <span class="news-item-title">阿尔特塔面临“头疼”问题，孔萨乐于与萨利巴竞争</span>
          <span class="news-item-title-en">Konsa relishing Saliba competition as Arteta faces 'headache'</span>
          <span class="news-value-point">💡 埃兹里·孔萨对威廉·萨利巴伤愈复出后将带来的良性竞争表示欢迎，并表示米克尔·阿尔特塔在阿森纳中后卫方面“很头疼”</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13618826/ezri-konsa-arsenal-defender-discusses-competition-with-the-returning-william-saliba-and-importance-of-mikel-arteta" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="埃兹里·孔萨对威廉·萨利巴伤愈复出后将带来的良性竞争表示欢迎，并表示米克尔·阿尔特塔在阿森纳中后卫方面“很头疼”。" data-title="Konsa relishing Saliba competition as Arteta faces &#39;headache&#39;" data-date="12-02 01:11" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-02 01:11</span>
          <span class="news-item-title">阿尔特塔面临“头疼”问题，孔萨乐于与萨利巴竞争</span>
          <span class="news-item-title-en">Konsa relishing Saliba competition as Arteta faces 'headache'</span>
          <span class="news-value-point">💡 埃兹里·孔萨对威廉·萨利巴伤愈复出后将带来的良性竞争表示欢迎，并表示米克尔·阿尔特塔在阿森纳中后卫方面“很头疼”</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c920xkmdz55no?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼联足球总监杰森·威尔科克斯（Jason Wilcox）在效力这家英超劲旅两年半后离开俱乐部。" data-title="Man Utd director of football Wilcox leaves club" data-date="12-02 00:32" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-02 00:32</span>
          <span class="news-item-title">曼联足球总监威尔科克斯离任</span>
          <span class="news-item-title-en">Man Utd director of football Wilcox leaves club</span>
          <span class="news-value-point">💡 曼联足球总监杰森·威尔科克斯（Jason Wilcox）在效力这家英超劲旅两年半后离开俱乐部</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13618720/jason-wilcox-leaves-man-utd-director-of-football-sacked-but-what-now-for-mauricio-pochettino-key-questions-answered" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼联足球总监杰森·威尔科克斯（Jason Wilcox）在主教练迈克尔·卡里克（Michael Carrick）被解雇不到三周后离开了俱乐部。" data-title="What does Wilcox&#39;s exit mean for Man Utd and Pochettino?" data-date="12-02 00:32" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-02 00:32</span>
          <span class="news-item-title">威尔科克斯的离职对曼联和波切蒂诺意味着什么？</span>
          <span class="news-item-title-en">What does Wilcox's exit mean for Man Utd and Pochettino?</span>
          <span class="news-value-point">💡 曼联足球总监杰森·威尔科克斯（Jason Wilcox）在主教练迈克尔·卡里克（Michael Carrick）被解雇不到三周后离开了俱乐部</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.ithome.com/1/035/624.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 2 日消息，尽管 Valve 还没有发布官方公告，但数据挖掘的结果显示，《半衰期 3》正在开发当中。发售日期依旧遥遥无期，不过玩家已经看到了这款射击游戏一个早期版本的画面。这批截图据推测出自 2011 年，和近期代号 HLX 的新版本差别很大。泄露截图最早出现在 Valve Cut Content Wiki 的 Discord 社群。目前没有开发者出面证实这些素材的真实性，但场景风格延续了这个系列一贯的气质。工业风的下水道场景借鉴了《半衰期 2》的设计；但画面里的光照效果又让人觉得，这些图片是在更晚的时候渲染出来的。IT之家注意到，一个流行的猜想是，这些画面的特效是用《半衰期：爱莉克斯》的工具处理得到的。这款 VR 作品 2020 年首发，之后改版，成为 Steam Fr" data-title="消息称《半衰期 3》早期画面泄露，项目仍在推进" data-date="12-02 12:20" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-02 12:20</span>
          <span class="news-item-title">消息称《半衰期 3》早期画面泄露，项目仍在推进</span>
          <span class="news-value-point">💡 IT之家 12 月 2 日消息，尽管 Valve 还没有发布官方公告，但数据挖掘的结果显示，《半衰期 3》正在开发当中</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/035/622.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 2 日消息，据外媒 Neowin 今天（2 日）上午报道，今年 9 月至 11 月期间，微软商店接连出现多款伪装成双重身份验证（2FA）工具和 AI 图像编辑器的恶意应用。发现它们的是派拓网络旗下负责威胁情报、网络安全研究和事件响应的 Unit 42 部门。这些应用被发现时，下载量达数百次。研究人员向微软举报后，涉事应用很快被下架。据 Unit 42 介绍，攻击者通过投放恶意广告和 SEO 投毒，提高涉事应用在“身份验证器”等关键词搜索结果中的排名，以此诱导用户点击和安装。Unit 42 发现的四款应用分别是：2FA Code Engine：号称提供双重身份验证功能的身份验证器应用。Ascalora：本地 AI 图像放大工具。Velora Auth：号称提供双重身份验证功" data-title="披着双重身份验证器、AI 图像编辑器的外皮，多款恶意应用一度现身微软商店" data-date="12-02 12:11" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-02 12:11</span>
          <span class="news-item-title">披着双重身份验证器、AI 图像编辑器的外皮，多款恶意应用一度现身微软商店</span>
          <span class="news-value-point">💡 IT之家 12 月 2 日消息，据外媒 Neowin 今天（2 日）上午报道，今年 9 月至 11 月期间，微软商店接连出现多款伪装成双重身份验…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-02/10741230.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网北京12月2日电 (记者 陈杭)从年度分布来看，北京市第三中级人民法院审理的涉隐私权及个人信息保护纠纷案件数量呈现明显的阶梯式增长特征。2015年仅有1件，2019年为3件，2021年、2022年均为4件，2023年增至9件，2024年达到14件，2025年为14件，2026年截至10月已达25件。" data-title="北京三中院：涉隐私权及个人信息保护纠纷案件呈阶梯式增长" data-date="12-02 12:00" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-02 12:00</span>
          <span class="news-item-title">北京三中院：涉隐私权及个人信息保护纠纷案件呈阶梯式增长</span>
          <span class="news-value-point">💡 中新网北京12月2日电 (记者 陈杭)从年度分布来看，北京市第三中级人民法院审理的涉隐私权及个人信息保护纠纷案件数量呈现明显的阶梯式增长特征</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/035/602.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 2 日消息，据 GamesRadar 报道，很多玩家在《GTA 6》里最喜欢的玩法，就是沿着莱昂尼达一路直行，惊叹地看着地图在眼前不断铺展开，仿佛没有尽头。这张地图虽然确实存在边界，但如果不是刻意去找，在正常游玩的过程里基本不会碰到。和以往任何一款开放世界游戏相比，《GTA 6》给人的感觉真正接近于无边无际。IT之家注意到，《GTA 6》真正的魅力在于把这么广阔的地图做得内容饱满、生机勃勃，处处都能交互。每一次和路人 NPC 互动的体验都不一样；那些你原本以为只是布景的普通楼房，大多可以进去好好探索；就连你开着在城里横冲直撞的载具，损坏细节也精细到离谱。R 星设计副总裁斯蒂芬 · 唐金说：“莱昂尼达有太多事情可以体验，太多秘密等待发掘。我们希望玩家不再执着于任务清单、完成" data-title="R 星设计副总裁谈《GTA 6》：地图几乎无边无际，每一次互动都精心雕琢" data-date="12-02 11:59" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-02 11:59</span>
          <span class="news-item-title">R 星设计副总裁谈《GTA 6》：地图几乎无边无际，每一次互动都精心雕琢</span>
          <span class="news-value-point">💡 IT之家 12 月 2 日消息，据 GamesRadar 报道，很多玩家在《GTA 6》里最喜欢的玩法，就是沿着莱昂尼达一路直行，惊叹地看着地图…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/035/592.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 2 日消息，科技媒体 BleepingComputer 昨日（12 月 1 日）发布博文，报道称施乐公司正在更换英国地区部分打印机上的服务标签。该标签原本指向 Arena Group 网站，但该域名已过期，目前访问会跳转展示成人内容。报道称多名英国读者反馈自从上周开始，扫描公司施乐打印机上的二维码后，会跳转到成人网站。其中一名读者所在机构运营着“几百台”施乐打印机，目前临时解决方案就是撕下这些标签。该读者反馈该问题可能影响英国全境，也包括部署在学校内的设备。该媒体虽未独立验证二维码跳转情况，但发现多份旧版 PDF 手册引用的 Arena Group 旧支持域名目前显示成人内容。WHOIS 记录显示，该域名于 2026 年 10 月 12 日注册，注册人身份被隐私服务屏蔽。" data-title="施乐紧急更换英国打印机标签，旧域名过期后被用于成人内容" data-date="12-02 11:56" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-02 11:56</span>
          <span class="news-item-title">施乐紧急更换英国打印机标签，旧域名过期后被用于成人内容</span>
          <span class="news-value-point">💡 IT之家 12 月 2 日消息，科技媒体 BleepingComputer 昨日（12 月 1 日）发布博文，报道称施乐公司正在更换英国地区部分…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-02/10741244.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="马上要年底了，你的年假休完了吗？休不完的年假能折现或顺延到明年吗？请病假、事假还能休年假吗？" data-title="个人放弃休年休假 可以要求单位补偿吗？" data-date="12-02 11:51" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-02 11:51</span>
          <span class="news-item-title">个人放弃休年休假 可以要求单位补偿吗？</span>
          <span class="news-value-point">💡 马上要年底了，你的年假休完了吗</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-02/10741237.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网北京12月2日电 (记者 高凯)12月1日，国家广播电视总局召开微短剧专项治理推进会，突出问题导向，加大整治力度，明确部署治理重点。" data-title="国家广播电视总局推进微短剧专项治理" data-date="12-02 11:38" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-02 11:38</span>
          <span class="news-item-title">国家广播电视总局推进微短剧专项治理</span>
          <span class="news-value-point">💡 中新网北京12月2日电 (记者 高凯)12月1日，国家广播电视总局召开微短剧专项治理推进会，突出问题导向，加大整治力度，明确部署治理重点</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-02/10741221.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网武汉12月2日电 (梁婷 邢祖巧)安来高速渝鄂界至建始段项目(建始北项目)12月1日通过整体交工验收。至此，安来高速湖北段168公里全面建成，预计年底与重庆段同步通车。一条纵贯秦巴山区与武陵山区、连接大西北与大东南的省际大通道全线贯通。" data-title="安来高速湖北段168公里全面建成" data-date="12-02 11:35" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-02 11:35</span>
          <span class="news-item-title">安来高速湖北段168公里全面建成</span>
          <span class="news-value-point">💡 中新网武汉12月2日电 (梁婷 邢祖巧)安来高速渝鄂界至建始段项目(建始北项目)12月1日通过整体交工验收</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-02/10741207.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="编者按： 2016年，河长制在中华大地的万千河湖间落地生根；十年间，河长制从“有名有责”走向“有能有效”，江河保护治理格局实现整体性重构，河湖面貌发生历史性改善；十年后，5522条幸福河湖的清波、91.4%的地表水Ⅰ—Ⅲ类断面比例、52600多公里的岸线功能分区……这十年，河湖究竟改变了什么？ 记者：欧阳易佳" data-title="河长制十年，幸福河湖有“数”" data-date="12-02 11:19" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-02 11:19</span>
          <span class="news-item-title">河长制十年，幸福河湖有“数”</span>
          <span class="news-value-point">💡 编者按： 2016年，河长制在中华大地的万千河湖间落地生根</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-02/10741198.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网青海祁连12月2日电 题：青海祁连：“绿色娘子军”扎根祁连山守护青绿" data-title="青海祁连：“绿色娘子军”扎根祁连山守护青绿" data-date="12-02 11:17" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-02 11:17</span>
          <span class="news-item-title">青海祁连：“绿色娘子军”扎根祁连山守护青绿</span>
          <span class="news-value-point">💡 中新网青海祁连12月2日电 题：青海祁连：“绿色娘子军”扎根祁连山守护青绿</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-02/10741169.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网天津12月2日电 (记者 周亚强)记者从天津鹏瑞利医院获悉，该院骨科团队日前与哈佛医学院附属麻省总医院专家联合连线一名巴基斯坦术后患者，完成跨国随访复诊。该病例由此走通从术前会诊、来华手术到术后随访的跨国诊疗链条，为术后返回所在国患者获得持续国际医疗支持提供了实践样本。" data-title="中美专家联合随访巴基斯坦术后患者 跨国诊疗闭环在天津完成" data-date="12-02 11:01" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-02 11:01</span>
          <span class="news-item-title">中美专家联合随访巴基斯坦术后患者 跨国诊疗闭环在天津完成</span>
          <span class="news-value-point">💡 中新网天津12月2日电 (记者 周亚强)记者从天津鹏瑞利医院获悉，该院骨科团队日前与哈佛医学院附属麻省总医院专家联合连线一名巴基斯坦术后患者，完…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/01/business/warren-buffett-death-reaction.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Warren Buffett was celebrated for providing a homespun model to generations of business leaders and investors." data-title="Warren Buffett Remembered by Bill Gates, Tim Cook and More Business Leaders" data-date="12-02 09:29" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-02 09:29</span>
          <span class="news-item-title">Warren Buffett Remembered by Bill Gates, Tim Cook and More Business Leaders</span>
          <span class="news-value-point">💡 Warren Buffett was celebrated for providing a homespun model to generati…</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cv1j69wz2ez6o/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zonghe" data-summary="那些能够达到这种高度专注状态的人，往往会拥有更强的幸福感，忧郁程度也会降低。但要达到这种难以捉摸的心境，其实并不神秘。" data-title="“心流”为何是幸福的关键？要如何进入状态？" data-date="12-02 09:21" data-source="BBC">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-02 09:21</span>
          <span class="news-item-title">“心流”为何是幸福的关键？要如何进入状态？</span>
          <span class="news-value-point">💡 那些能够达到这种高度专注状态的人，往往会拥有更强的幸福感，忧郁程度也会降低</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/01/climate/hot-november-days-2-degrees-celsius.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Average global temperatures have topped 2 degrees Celsius above preindustrial levels for nearly two weeks, a streak with no modern precedent." data-title="Global Warming Has Crossed an Ominous Line. For a Few Days, at Least." data-date="12-02 08:00" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-02 08:00</span>
          <span class="news-item-title">Global Warming Has Crossed an Ominous Line. For a Few Days, at Least.</span>
          <span class="news-value-point">💡 Average global temperatures have topped 2 degrees Celsius above preindus…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/games/1048474/itch-io-indie-game-festival-steam-next-fest" target="_blank" rel="noopener" data-cat="zonghe" data-summary="独立游戏平台Itch.io将于2月下旬举办一场未发布游戏节，这一消息是在Valve取消其2027年2月Steam Next Fest活动仅一天后发布的。Steam Next Fest活动通常是一项重要的营销活动。" data-title="Itch.io announces indie game festival after Steam cancellation" data-date="12-02 06:30" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-02 06:30</span>
          <span class="news-item-title">Itch.io宣布在Steam取消后举办独立游戏节</span>
          <span class="news-item-title-en">Itch.io announces indie game festival after Steam cancellation</span>
          <span class="news-value-point">💡 独立游戏平台Itch.io将于2月下旬举办一场未发布游戏节，这一消息是在Valve取消其2027年2月Steam Next Fest活动仅一天后…</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-02 12:50（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
