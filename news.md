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
      <span>2026-12-06 17:34 抓取更新</span>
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
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×24 · IT之家×10</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.chinanews.com.cn/gj/2026/12-06/10743754.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月6日电 据日媒报道，当地时间6日下午2时左右，日本防卫大臣小泉进次郎的妻子泷川雅美在东京都港区一家超市的停车场，驾车撞倒其6岁的儿子及一名保安。" data-title="日媒：日本防卫大臣小泉进次郎的妻子驾车撞伤儿子及一名保安" data-date="12-06 17:19" data-source="中国新闻网">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
        <span class="hero-featured-date">🕒 12-06 17:19</span>
      </div>
      <h2 class="hero-featured-title">日媒：日本防卫大臣小泉进次郎的妻子驾车撞伤儿子及一名保安</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.ithome.com/1/037/713.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 6 日消息，12 月 5 日，小鹏 12 周年司庆家年华在广州小鹏科技园举办，活动宣布“小鹏悠游”将于本月面向社会开放运营。据介绍，活动当天，小鹏 Robotaxi 车队专程接送“十年 X”员工及家属来到司庆现场，让与企业长期同行的员工和家人共同体验小鹏自动驾驶的最新成果。依托量产辅助驾驶积累的模型、数据、端侧算力与整车工程能力，小鹏 Robotaxi 实现了快速突破：从主驾有人道路测试到主驾无人道路测试用时仅 8 个月，从业务发布到获批 L4 示范运营资质用时仅 11 个月。目前，小鹏已开启 L4 自动驾驶主驾无人载客测试，计划于 2026 年底在部分区域开启主驾无人示范运营。司庆现场，何小鹏特别感谢了“加速度”背后团队的努力，并宣布小鹏 Robotaxi 将于本月正式" data-title="小鹏悠游 Robotaxi 本月正式对公众开放，获 L4 级自动驾驶示范运营资质" data-date="12-06 17:00" data-source="IT之家">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-cn">🇨🇳 IT之家</span>
      </div>
      <p class="hero-sub-title">小鹏悠游 Robotaxi 本月正式对公众开放，获 L4 级自动驾驶示范运营资质</p>
    </a>
    <a class="hero-sub-card" href="https://www.bbc.co.uk/sport/football/articles/cv36g4g9r1pxo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在准备迎接北伦敦德比对阵阿森纳的比赛之际，托特纳姆热刺门将安托宁·金斯基（Antonin Kinsky）正满怀期待地展望未来，而非回首过去，因为他已经将职业生涯的低谷抛在了身后。" data-title="How Kinsky became Tottenham&#39;s &#39;warrior&#39; goalkeeper" data-date="12-06 15:45" data-source="BBC">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-bbc">🇬🇧 BBC</span>
      </div>
      <p class="hero-sub-title">金斯基是如何成为托特纳姆热刺的“战士”门将的</p>
    </a>
    <a class="hero-sub-card" href="https://www.chinanews.com.cn/sh/2026/12-06/10743760.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网唐山12月6日电 题：从田埂到直播间 河北唐山巾帼力量搭起“乡土销售桥”" data-title="从田埂到直播间 河北唐山巾帼力量搭起“乡土销售桥”" data-date="12-06 17:31" data-source="中国新闻网">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
      </div>
      <p class="hero-sub-title">从田埂到直播间 河北唐山巾帼力量搭起“乡土销售桥”</p>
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
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-06/10743754.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月6日电 据日媒报道，当地时间6日下午2时左右，日本防卫大臣小泉进次郎的妻子泷川雅美在东京都港区一家超市的停车场，驾车撞倒其6岁的儿子及一名保安。" data-title="日媒：日本防卫大臣小泉进次郎的妻子驾车撞伤儿子及一名保安" data-date="12-06 17:19" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-06 17:19</span>
          <span class="news-item-title">日媒：日本防卫大臣小泉进次郎的妻子驾车撞伤儿子及一名保安</span>
          <span class="news-value-point">💡 中新网12月6日电 据日媒报道，当地时间6日下午2时左右，日本防卫大臣小泉进次郎的妻子泷川雅美在东京都港区一家超市的停车场，驾车撞倒其6岁的儿子…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-06/10743745.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网上海12月6日电 (记者 陈静)首届中国计算机学会(CCF)上海计算机大会(SHCC2026)(下称：大会)5日在沪举行，以“智算时代，上海再出发”为主题。中国工程院院士邬江兴担任大会主席，知名学者周傲英教授、虞晶怡教授担任大会共同主席。" data-title="首届CCF上海计算机大会在沪举行 学者：连接即智能" data-date="12-06 17:05" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-06 17:05</span>
          <span class="news-item-title">首届CCF上海计算机大会在沪举行 学者：连接即智能</span>
          <span class="news-value-point">💡 中新网上海12月6日电 (记者 陈静)首届中国计算机学会(CCF)上海计算机大会(SHCC2026)(下称：大会)5日在沪举行，以“智算时代，上…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-06/10743747.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="新华社权威快报｜我国为重复使用火箭设立标准体系" data-title="我国为重复使用火箭设立标准体系" data-date="12-06 17:02" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-06 17:02</span>
          <span class="news-item-title">我国为重复使用火箭设立标准体系</span>
          <span class="news-value-point">💡 新华社权威快报｜我国为重复使用火箭设立标准体系</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-06/10743728.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月6日电 中国海警局新闻发言人姜略6日表示，12月5日至6日，日本“鹤丸”号渔船非法进入中国钓鱼岛领海，中国海警舰艇依法对其采取必要管控措施并警告驱离。" data-title="中国海警依法驱离日非法进入中国钓鱼岛领海船只" data-date="12-06 16:33" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-06 16:33</span>
          <span class="news-item-title">中国海警依法驱离日非法进入中国钓鱼岛领海船只</span>
          <span class="news-value-point">💡 中新社北京12月6日电 中国海警局新闻发言人姜略6日表示，12月5日至6日，日本“鹤丸”号渔船非法进入中国钓鱼岛领海，中国海警舰艇依法对其采取必…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-06/10743703.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="2026年12月1日，中华全国新闻工作者协会第十一届理事会会议暨中国新闻奖、长江韬奋奖颁奖会在京举行。中共中央总书记、国家主席、中央军委主席习近平在人民大会堂亲切接见会议代表，向他们表示诚挚问候和热烈祝贺。总书记走到代表们中间，同大家亲切交流并合影留念。" data-title="学习·故事丨怎样写出好报道？习近平强调“深入”" data-date="12-06 16:26" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-06 16:26</span>
          <span class="news-item-title">学习·故事丨怎样写出好报道？习近平强调“深入”</span>
          <span class="news-value-point">💡 2026年12月1日，中华全国新闻工作者协会第十一届理事会会议暨中国新闻奖、长江韬奋奖颁奖会在京举行</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-06/10743699.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="编者按：习近平法治思想蕴含着马克思主义哲学精华，闪耀着中华优秀传统文化的智慧光芒，是法治领域坚持“两个结合”的重大成果。在阐释“全面依法治国”等思想理念时，习近平总书记常常讲述故事、引用典故。这些故事典故背后的哲思穿越时空，至今仍发人深省。" data-title="良法善治｜从张居正“法之必行”看总书记用典考量" data-date="12-06 16:25" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-06 16:25</span>
          <span class="news-item-title">良法善治｜从张居正“法之必行”看总书记用典考量</span>
          <span class="news-value-point">💡 编者按：习近平法治思想蕴含着马克思主义哲学精华，闪耀着中华优秀传统文化的智慧光芒，是法治领域坚持“两个结合”的重大成果</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-06/10743726.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月6日电 据中央纪委国家监委网站消息，公安部原党委委员、副部长孟庆丰涉嫌严重违纪违法，目前正接受中央纪委国家监委纪律审查和监察调查。" data-title="公安部原党委委员、副部长孟庆丰接受审查调查" data-date="12-06 16:01" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-06 16:01</span>
          <span class="news-item-title">公安部原党委委员、副部长孟庆丰接受审查调查</span>
          <span class="news-value-point">💡 中新网12月6日电 据中央纪委国家监委网站消息，公安部原党委委员、副部长孟庆丰涉嫌严重违纪违法，目前正接受中央纪委国家监委纪律审查和监察调查</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-06/10743696.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网珠海12月6日电 (李纯 刘梦青)第十六届中国国际航空航天博览会海军专场新闻发布会6日在位于广东珠海高栏港的海上装备展示区举行。记者在发布会上获悉，055型导弹驱逐舰舷号183舰正式命名为 “珠海舰”。海军新闻发言人董亚杰介绍说，舰艇的舷号排列和命名需要结合装备发展规划、建造批次以及各个城市的申请等多种因素综合考虑、进行安排，并非简单按照连续数字依次排列。" data-title="新055大驱为何以珠海命名？海军发言人回应" data-date="12-06 15:10" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-06 15:10</span>
          <span class="news-item-title">新055大驱为何以珠海命名？海军发言人回应</span>
          <span class="news-value-point">💡 中新网珠海12月6日电 (李纯 刘梦青)第十六届中国国际航空航天博览会海军专场新闻发布会6日在位于广东珠海高栏港的海上装备展示区举行</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-06/10743678.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="日本民间团体5日在神奈川县横滨市举办演讲会，邀请国际学者和相关人士讲述二战期间日军的侵略行径。" data-title="日本民间团体举办演讲会 揭露日军二战罪行" data-date="12-06 14:30" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-06 14:30</span>
          <span class="news-item-title">日本民间团体举办演讲会 揭露日军二战罪行</span>
          <span class="news-value-point">💡 日本民间团体5日在神奈川县横滨市举办演讲会，邀请国际学者和相关人士讲述二战期间日军的侵略行径</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-06/10743630.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社联合国12月5日电 中国常驻联合国代表团发言人5日就美国等发表涉华人权错误言论发表谈话。发言人表示，美国伙同个别国家出于政治目的当天发表所谓联合声明，炮制散播虚假信息，无端攻击中国人权状况，中方对此强烈不满、坚决反对、严正拒绝。" data-title="中方：坚决反对美国伙同个别国家发表涉华人权错误言论" data-date="12-06 12:59" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-06 12:59</span>
          <span class="news-item-title">中方：坚决反对美国伙同个别国家发表涉华人权错误言论</span>
          <span class="news-value-point">💡 中新社联合国12月5日电 中国常驻联合国代表团发言人5日就美国等发表涉华人权错误言论发表谈话</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-06/10743607.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月6日电 综合美媒报道，近日，美国多地发生枪击事件。美国宾夕法尼亚州警方称，当地时间5日上午费城东北部一处住宅区内发生枪击案，造成一名10岁儿童被枪杀。" data-title="美国费城发生枪击致10岁儿童身亡 疑似死者15岁哥哥开枪" data-date="12-06 10:13" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-06 10:13</span>
          <span class="news-item-title">美国费城发生枪击致10岁儿童身亡 疑似死者15岁哥哥开枪</span>
          <span class="news-value-point">💡 中新网12月6日电 综合美媒报道，近日，美国多地发生枪击事件</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-06/10743591.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月6日电 综合日媒报道，当地时间12月5日，日本市民团体在北海道上富良野町举行抗议活动，反对日本将在当地部署远程导弹“25式高速滑翔弹”。" data-title="日本民众举行抗议活动 反对政府部署远程导弹" data-date="12-06 09:26" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-06 09:26</span>
          <span class="news-item-title">日本民众举行抗议活动 反对政府部署远程导弹</span>
          <span class="news-value-point">💡 中新网12月6日电 综合日媒报道，当地时间12月5日，日本市民团体在北海道上富良野町举行抗议活动，反对日本将在当地部署远程导弹“25式高速滑翔弹…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-06/10743583.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月6日电 综合美媒报道，美国得克萨斯州胡德堡军事基地枪击案凶手尼达尔·哈桑5日被执行死刑。" data-title="美国胡德堡军事基地枪击案凶手被执行死刑" data-date="12-06 09:00" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-06 09:00</span>
          <span class="news-item-title">美国胡德堡军事基地枪击案凶手被执行死刑</span>
          <span class="news-value-point">💡 中新网12月6日电 综合美媒报道，美国得克萨斯州胡德堡军事基地枪击案凶手尼达尔·哈桑5日被执行死刑</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/05/us/politics/wisconsin-republican-party-chairman-midterms.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="一位州议员在中期选举中被扫地出门，他利用因惨败而产生的挫败感，在一个关键的摇摆州赢得了州党最高职位。" data-title="Wisconsin G.O.P. Votes Out Chairman After Dismal Midterm Election" data-date="12-06 08:56" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-06 08:56</span>
          <span class="news-item-title">威斯康星州共和党在中期选举惨败后投票罢免主席</span>
          <span class="news-item-title-en">Wisconsin G.O.P. Votes Out Chairman After Dismal Midterm Election</span>
          <span class="news-value-point">💡 一位州议员在中期选举中被扫地出门，他利用因惨败而产生的挫败感，在一个关键的摇摆州赢得了州党最高职位</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-06/10743563.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社金边12月5日电 (张安琪 杨强)当地时间12月5日晚，“吴哥璀璨之夜”活动正式在柬埔寨暹粒省举行。此次活动将吴哥古迹与现代灯光艺术相结合，为国内外游客提供独特夜间游览体验。" data-title="柬埔寨推出夜游吴哥活动吸引游客" data-date="12-06 07:21" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-06 07:21</span>
          <span class="news-item-title">柬埔寨推出夜游吴哥活动吸引游客</span>
          <span class="news-value-point">💡 中新社金边12月5日电 (张安琪 杨强)当地时间12月5日晚，“吴哥璀璨之夜”活动正式在柬埔寨暹粒省举行</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.ithome.com/1/037/713.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 6 日消息，12 月 5 日，小鹏 12 周年司庆家年华在广州小鹏科技园举办，活动宣布“小鹏悠游”将于本月面向社会开放运营。据介绍，活动当天，小鹏 Robotaxi 车队专程接送“十年 X”员工及家属来到司庆现场，让与企业长期同行的员工和家人共同体验小鹏自动驾驶的最新成果。依托量产辅助驾驶积累的模型、数据、端侧算力与整车工程能力，小鹏 Robotaxi 实现了快速突破：从主驾有人道路测试到主驾无人道路测试用时仅 8 个月，从业务发布到获批 L4 示范运营资质用时仅 11 个月。目前，小鹏已开启 L4 自动驾驶主驾无人载客测试，计划于 2026 年底在部分区域开启主驾无人示范运营。司庆现场，何小鹏特别感谢了“加速度”背后团队的努力，并宣布小鹏 Robotaxi 将于本月正式" data-title="小鹏悠游 Robotaxi 本月正式对公众开放，获 L4 级自动驾驶示范运营资质" data-date="12-06 17:00" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-06 17:00</span>
          <span class="news-item-title">小鹏悠游 Robotaxi 本月正式对公众开放，获 L4 级自动驾驶示范运营资质</span>
          <span class="news-value-point">💡 IT之家 12 月 6 日消息，12 月 5 日，小鹏 12 周年司庆家年华在广州小鹏科技园举办，活动宣布“小鹏悠游”将于本月面向社会开放运营</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/037/709.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 6 日消息，当地时间 12 月 4 日，微软宣布加快 Edge 浏览器的后量子密码学（post-quantum cryptography，PQC）过渡时间表。自 2027 年 3 月 15 日起，Edge 计划停止信任证书颁发机构（CA）证书中的 ECDSA P-256 (secp256r1) 密钥。IT之家注意到，这一时间点与谷歌此前为 Chrome 浏览器设定的截止日期相同。Edge 也在积极推进，计划于 2027 年初支持用于后量子身份验证的默克尔树证书（Merkle Tree Certificates，MTC）。上述变更也适用于使用 Microsoft WebView2 的应用程序。自 2027 年 3 月 15 日起，Edge 将停止信任任何证书链中包含 ECD" data-title="微软宣布加快 Edge 浏览器向后量子密码学过渡进程，2027 年 3 月 15 日起停止信任 ECDSA P" data-date="12-06 16:39" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-06 16:39</span>
          <span class="news-item-title">微软宣布加快 Edge 浏览器向后量子密码学过渡进程，2027 年 3 月 15 日起停止信任 ECDSA P</span>
          <span class="news-value-point">💡 IT之家 12 月 6 日消息，当地时间 12 月 4 日，微软宣布加快 Edge 浏览器的后量子密码学（post-quantum crypto…</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cr5y14z96pgeo/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="keji" data-summary="这两家公司表示，他们发现了安全系统中的漏洞，并已将此情况揭露给美国国家安全局。" data-title="OpenAI与Anthropic表示，其研究发现促使美国发布加密技术警告" data-date="12-06 12:35" data-source="BBC">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-06 12:35</span>
          <span class="news-item-title">OpenAI与Anthropic表示，其研究发现促使美国发布加密技术警告</span>
          <span class="news-value-point">💡 这两家公司表示，他们发现了安全系统中的漏洞，并已将此情况揭露给美国国家安全局</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/515599.html" target="_blank" rel="noopener" data-cat="keji" data-summary="Agent框架也有苦涩的教训" data-title="MSRA全新开源Agent框架，一个bash跑赢御三家官方Harness" data-date="12-06 12:13" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-06 12:13</span>
          <span class="news-item-title">MSRA全新开源Agent框架，一个bash跑赢御三家官方Harness</span>
          <span class="news-value-point">💡 Agent框架也有苦涩的教训</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/crpdw62973w3o/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="keji" data-summary="数学家与AI合作破解了数学届中历史最悠久的难题之一——黎曼猜想，但功劳归谁呢？" data-title="AI人工智能能破解数学界最大谜团，但谁有资格获得100万美元奖金呢？" data-date="12-06 10:18" data-source="BBC">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-06 10:18</span>
          <span class="news-item-title">AI人工智能能破解数学界最大谜团，但谁有资格获得100万美元奖金呢？</span>
          <span class="news-value-point">💡 数学家与AI合作破解了数学届中历史最悠久的难题之一——黎曼猜想，但功劳归谁呢</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/ai-artificial-intelligence/1050956/brooklyn-art-space-faces-backlash-after-hosting-palantir-holiday-party" target="_blank" rel="noopener" data-cat="keji" data-summary="Pioneer Works是一家位于布鲁克林红钩区的非营利艺术场所，在主办Palantir的假日派对后，该场所正面临强烈抵制，并被迫道歉。包括DJ Haram等驻场艺术家在内的数十位艺术家公开反对Pioneer Works。" data-title="Brooklyn art space faces backlash after hosting Palantir holiday party" data-date="12-06 06:46" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-06 06:46</span>
          <span class="news-item-title">布鲁克林艺术空间在举办Palantir假日派对后遭遇强烈反弹</span>
          <span class="news-item-title-en">Brooklyn art space faces backlash after hosting Palantir holiday party</span>
          <span class="news-value-point">💡 Pioneer Works是一家位于布鲁克林红钩区的非营利艺术场所，在主办Palantir的假日派对后，该场所正面临强烈抵制，并被迫道歉</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/05/openai-and-anthropic-say-newfound-cryptography-vulnerabilities-arent-an-immediate-threat/" target="_blank" rel="noopener" data-cat="keji" data-summary="OpenAI和Anthropic发布了一份联合声明，讨论了最近的一项研究，该研究显然引起了联邦安全机构的警觉。" data-title="OpenAI and Anthropic say newfound cryptography vulnerabilities ‘aren’t an immediate threat’" data-date="12-06 04:22" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-06 04:22</span>
          <span class="news-item-title">OpenAI和Anthropic表示，新发现的加密漏洞“并非迫在眉睫的威胁”</span>
          <span class="news-item-title-en">OpenAI and Anthropic say newfound cryptography vulnerabilities ‘aren’t an immediate threat’</span>
          <span class="news-value-point">💡 OpenAI和Anthropic发布了一份联合声明，讨论了最近的一项研究，该研究显然引起了联邦安全机构的警觉</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/ai-artificial-intelligence/1050928/openai-anthropic-weaknesses-internet-cryptography" target="_blank" rel="noopener" data-cat="keji" data-summary="OpenAI和Anthropic发布了一份联合声明，表示他们分别发现了互联网安全所依赖的加密技术中的漏洞。这些缺陷根植于我们当前加密系统的数学原理之中。两家公司表示，" data-title="OpenAI and Anthropic found ‘weaknesses’ in internet cryptography" data-date="12-06 03:49" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-06 03:49</span>
          <span class="news-item-title">OpenAI和Anthropic发现了互联网加密技术的“弱点”</span>
          <span class="news-item-title-en">OpenAI and Anthropic found ‘weaknesses’ in internet cryptography</span>
          <span class="news-value-point">💡 OpenAI和Anthropic发布了一份联合声明，表示他们分别发现了互联网安全所依赖的加密技术中的漏洞</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/05/jensen-huang-does-not-recall/" target="_blank" rel="noopener" data-cat="keji" data-summary="英伟达首席执行官黄仁勋在国会闭门作证期间138次表示“我不记得”，122次表示“我不知道”。" data-title="Jensen Huang does not recall" data-date="12-06 00:45" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-06 00:45</span>
          <span class="news-item-title">Jensen Huang 不记得了</span>
          <span class="news-item-title-en">Jensen Huang does not recall</span>
          <span class="news-value-point">💡 英伟达首席执行官黄仁勋在国会闭门作证期间138次表示“我不记得”，122次表示“我不知道”</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/037/558.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 5 日消息，中国科学技术大学潘建伟、朱晓波、彭承志、陈福升等科学家，联合清华大学陈建鑫课题组等，首次在超导体系上成套演示了表面码逻辑运算。这一成果标志着超导量子纠错从“受保护的逻辑存储”迈向“主动的容错逻辑运算”，为通用容错量子计算奠定了关键技术基础。相关成果于 12 月 4 日发表于《科学》（Science）。▲ 基于“Patch”的表面码逻辑操作架构：数据 Patch 存储逻辑比特，辅助 Patch 承担路由与联合测量，魔术态工厂提供非 Clifford 资源；绿色实线框为本工作演示的容错原语层与克利福德门集据中国科学技术大学介绍，容错通用量子计算机需要先通过量子纠错，将多个物理量子比特编码为一个逻辑量子比特，从而降低量子信息存储和处理过程中的错误率。表面码是目前较成" data-title="我国科学家取得量子纠错突破：首次在超导体系成套演示表面码逻辑运算，107 比特“祖冲之 3.2 号”取得新进展" data-date="12-05 23:38" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-05 23:38</span>
          <span class="news-item-title">我国科学家取得量子纠错突破：首次在超导体系成套演示表面码逻辑运算，107 比特“祖冲之 3.2 号”取得新进展</span>
          <span class="news-value-point">💡 IT之家 12 月 5 日消息，中国科学技术大学潘建伟、朱晓波、彭承志、陈福升等科学家，联合清华大学陈建鑫课题组等，首次在超导体系上成套演示了表…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/037/556.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 5 日消息，据英国《独立报》报道，美国新泽西州多个家庭正起诉微软以及一座人工智能数据中心背后的两家公司，称该中心持续不断的噪音导致孩子无法入睡、房屋震颤，并影响居民健康。根据起诉书，居民们表示，60 多台燃气发电机发出持续的轰鸣声，堪比“喷气发动机”，在夜间尤为明显。提起诉讼的三名房主之一杰森 · 埃尔南德斯（Jason Hernandez）住在距离该设施约 1.2 公里的地方。起诉书称，尽管他已尽力对房间进行隔音处理，他和五岁的女儿仍难以入睡。这项于周三提起的联邦集体诉讼指控微软、DataOne 和 Nebius 未能控制位于瓦恩兰（Vineland）的这座 300 兆瓦数据中心的噪音。根据与微软达成的一项价值 170 亿美元（IT之家注：现汇率约合 1,135.7 亿" data-title="62 台燃气发电机昼夜轰鸣如“喷气发动机”：美国新泽西州居民起诉微软等公司，指控 AI 数据中心严重扰民" data-date="12-05 23:15" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-05 23:15</span>
          <span class="news-item-title">62 台燃气发电机昼夜轰鸣如“喷气发动机”：美国新泽西州居民起诉微软等公司，指控 AI 数据中心严重扰民</span>
          <span class="news-value-point">💡 IT之家 12 月 5 日消息，据英国《独立报》报道，美国新泽西州多个家庭正起诉微软以及一座人工智能数据中心背后的两家公司，称该中心持续不断的噪…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/podcast/1049436/odyssey-ceo-oliver-cameron-ai-world-models-robotics-self-driving-cars-automation" target="_blank" rel="noopener" data-cat="keji" data-summary="今天，我们有一期有趣的Decoder节目——我们在AWS re:Invent大会上与Oliver Cameron一起进行的现场录制。他是Odyssey的首席执行官，这是一家人工智能公司，致力于构建所谓的“世界模型”，这些模型可以控制机器人和其他机械设备，" data-title="How to train your robot, with Odyssey CEO Oliver Cameron" data-date="12-05 23:00" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-05 23:00</span>
          <span class="news-item-title">Odyssey首席执行官Oliver Cameron教您如何训练机器人</span>
          <span class="news-item-title-en">How to train your robot, with Odyssey CEO Oliver Cameron</span>
          <span class="news-value-point">💡 今天，我们有一期有趣的Decoder节目——我们在AWS re:Invent大会上与Oliver Cameron一起进行的现场录制</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/04/technology/jensen-huang-congress-testimony.html" target="_blank" rel="noopener" data-cat="keji" data-summary="在一次闭门会议上，黄仁勋还向众议院议员透露，在5月陪同特朗普总统访华后，他曾与一名与中国情报部门有联系的女性会面。" data-title="Nvidia C.E.O. Said He Met With Alice Huang After Trump’s May Visit to China" data-date="12-05 21:08" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-05 21:08</span>
          <span class="news-item-title">英伟达首席执行官表示，他在特朗普5月访华后会见了黄仁勋的母亲黄仁爱</span>
          <span class="news-item-title-en">Nvidia C.E.O. Said He Met With Alice Huang After Trump’s May Visit to China</span>
          <span class="news-value-point">💡 在一次闭门会议上，黄仁勋还向众议院议员透露，在5月陪同特朗普总统访华后，他曾与一名与中国情报部门有联系的女性会面</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-05/10743508.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="中新社上海12月5日电 (记者 许婧)2026高等教育国际论坛年会5日在同济大学开幕。来自36个国家和地区以及20余个国际组织和政府机构代表，近500位中外大学校长、专家学者齐聚一堂，围绕人工智能浪潮下高等教育变革、拔尖创新人才培养等议题展开深入研讨。" data-title="中外专家学者在上海共论新科技革命时代的大学人才培养" data-date="12-05 21:00" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-05 21:00</span>
          <span class="news-item-title">中外专家学者在上海共论新科技革命时代的大学人才培养</span>
          <span class="news-value-point">💡 中新社上海12月5日电 (记者 许婧)2026高等教育国际论坛年会5日在同济大学开幕</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-05/10743497.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="中新网广州12月5日电 (记者 蔡敏婕)自国家部署实施“人工智能+医疗卫生”行动以来，仅1年的时间，医疗AI已经从“有没有”转向“好不好用”，而且转得很快。" data-title="钟南山：医疗AI 要回到临床，还要经得住多重考验" data-date="12-05 20:50" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-05 20:50</span>
          <span class="news-item-title">钟南山：医疗AI 要回到临床，还要经得住多重考验</span>
          <span class="news-value-point">💡 中新网广州12月5日电 (记者 蔡敏婕)自国家部署实施“人工智能+医疗卫生”行动以来，仅1年的时间，医疗AI已经从“有没有”转向“好不好用”，而…</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cv36g4g9r1pxo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在准备迎接北伦敦德比对阵阿森纳的比赛之际，托特纳姆热刺门将安托宁·金斯基（Antonin Kinsky）正满怀期待地展望未来，而非回首过去，因为他已经将职业生涯的低谷抛在了身后。" data-title="How Kinsky became Tottenham&#39;s &#39;warrior&#39; goalkeeper" data-date="12-06 15:45" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-06 15:45</span>
          <span class="news-item-title">金斯基是如何成为托特纳姆热刺的“战士”门将的</span>
          <span class="news-item-title-en">How Kinsky became Tottenham's 'warrior' goalkeeper</span>
          <span class="news-value-point">💡 在准备迎接北伦敦德比对阵阿森纳的比赛之际，托特纳姆热刺门将安托宁·金斯基（Antonin Kinsky）正满怀期待地展望未来，而非回首过去，因为…</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c63rgz3wpz4ro?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="布伦特福德 1-1 曼城：英超争冠集团继续失分" data-title="The lowest-quality title race in years? Man City and Co stumble again" data-date="12-06 07:50" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-06 07:50</span>
          <span class="news-item-title">多年来最差的冠军争夺战？曼城等球队再次失利</span>
          <span class="news-item-title-en">The lowest-quality title race in years? Man City and Co stumble again</span>
          <span class="news-value-point">💡 布伦特福德 1-1 曼城：英超争冠集团继续失分</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cj62pdvd1zyeo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在球迷抗议期间，曼联球员被困在巴士上长达三个半小时，这场抗议差点导致他们与考文垂的英超联赛比赛被取消。" data-title="Chaos, confusion and a game that nearly didn&#39;t happen" data-date="12-06 06:58" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-06 06:58</span>
          <span class="news-item-title">混乱、迷茫，以及一场差点没能上演的比赛</span>
          <span class="news-item-title-en">Chaos, confusion and a game that nearly didn't happen</span>
          <span class="news-value-point">💡 在球迷抗议期间，曼联球员被困在巴士上长达三个半小时，这场抗议差点导致他们与考文垂的英超联赛比赛被取消</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13575723/european-football-news-and-transfers-barcelona-real-madrid-psg-bayern-munich-latest-and-more" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Euro latest: Gordon scores and Raphinha brings up 100th Barcelona goal in win" data-title="Euro latest: Gordon scores and Raphinha brings up 100th Barcelona goal in win" data-date="12-06 06:35" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-06 06:35</span>
          <span class="news-item-title">欧洲杯最新消息：戈登破门，拉菲尼亚在胜利中打入巴塞罗那第 100 球</span>
          <span class="news-item-title-en">Euro latest: Gordon scores and Raphinha brings up 100th Barcelona goal in win</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/watch/video/13620619/brentford-1-1-manchester-city-premier-league-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="免费观看：布伦特福德在英超联赛中与曼城比赛的精彩集锦。" data-title="Thiago taps in LATE equaliser against Man City" data-date="12-06 06:13" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-06 06:13</span>
          <span class="news-item-title">蒂亚戈在对阵曼城的比赛中补时扳平比分</span>
          <span class="news-item-title-en">Thiago taps in LATE equaliser against Man City</span>
          <span class="news-value-point">💡 免费观看：布伦特福德在英超联赛中与曼城比赛的精彩集锦</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/brentford-vs-manchester-city/report/559576" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼城错失了将英超榜首阿森纳的领先优势缩小到一分的良机，因为布伦特福德在比赛后期扳平比分，以 1-1 战平。" data-title="Brentford hit back again as Man City miss chance to cut Arsenal&#39;s lead to one point" data-date="12-06 06:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-06 06:00</span>
          <span class="news-item-title">布伦特福德再次扳平比分，曼城错失将与阿森纳的积分差距缩小到 1 分的机会</span>
          <span class="news-item-title-en">Brentford hit back again as Man City miss chance to cut Arsenal's lead to one point</span>
          <span class="news-value-point">💡 曼城错失了将英超榜首阿森纳的领先优势缩小到一分的良机，因为布伦特福德在比赛后期扳平比分，以 1-1 战平</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cm2kl89ge30eo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="布伦特福德和曼城球员在英超联赛 1-1 平局中的评分。" data-title="Anderson shines as Igor Thiago gets reward - player ratings for Brentford v Man City" data-date="12-06 05:58" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-06 05:58</span>
          <span class="news-item-title">安德森表现出色，伊戈尔·蒂亚戈收获进球——布伦特福德对曼城的球员评分</span>
          <span class="news-item-title-en">Anderson shines as Igor Thiago gets reward - player ratings for Brentford v Man City</span>
          <span class="news-value-point">💡 布伦特福德和曼城球员在英超联赛 1-1 平局中的评分</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025492/man-utd-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Man Utd latest: Glazer: I don&#39;t blame fans for being frustrated" data-title="Man Utd latest: Glazer: I don&#39;t blame fans for being frustrated" data-date="12-06 05:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-06 05:30</span>
          <span class="news-item-title">曼联最新消息：格雷泽：我不怪球迷感到沮丧</span>
          <span class="news-item-title-en">Man Utd latest: Glazer: I don't blame fans for being frustrated</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13279295/brighton-transfers-latest-news-rumours-and-gossip-live-updates-goals-and-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Brighton latest: Hurzeler: No panic over goal drought" data-title="Brighton latest: Hurzeler: No panic over goal drought" data-date="12-06 05:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-06 05:00</span>
          <span class="news-item-title">布莱顿最新消息：许策尔：对进球荒不必恐慌</span>
          <span class="news-item-title-en">Brighton latest: Hurzeler: No panic over goal drought</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c5y4jwxkmr74o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="当多米尼克·卡尔弗特-勒温于2025年8月来到埃兰路球场时，很少有人能想象到他会改变利兹联的命运，或者重返英格兰队。" data-title="&#39;People wrote me off&#39; - critics fuel Calvert-Lewin&#39;s Leeds revival" data-date="12-06 04:32" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-06 04:32</span>
          <span class="news-item-title">“人们不看好我”——批评声音助推卡尔弗特-勒温在利兹联的复苏</span>
          <span class="news-item-title-en">'People wrote me off' - critics fuel Calvert-Lewin's Leeds revival</span>
          <span class="news-value-point">💡 当多米尼克·卡尔弗特-勒温于2025年8月来到埃兰路球场时，很少有人能想象到他会改变利兹联的命运，或者重返英格兰队</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13620538/man-utd-protests-why-chaotic-scenes-represent-significant-development-for-clubs-ownership" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼联球迷抗议俱乐部老板已有21年之久，但周六在卡灵顿发生的混乱场面标志着他们迫使格雷泽家族和吉姆·拉特克利夫离开俱乐部的持续运动取得了重大进展。" data-title="Man Utd protests explained: Background, impact and what&#39;s next" data-date="12-06 04:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-06 04:30</span>
          <span class="news-item-title">曼联抗议事件解析：背景、影响及后续发展</span>
          <span class="news-item-title-en">Man Utd protests explained: Background, impact and what's next</span>
          <span class="news-value-point">💡 曼联球迷抗议俱乐部老板已有21年之久，但周六在卡灵顿发生的混乱场面标志着他们迫使格雷泽家族和吉姆·拉特克利夫离开俱乐部的持续运动取得了重大进展</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13619847/england-verdict-200-days-until-the-start-of-world-cup-2027-in-brazil-how-are-the-lionesses-shaping-up" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="英格兰队已锁定2027年世界杯参赛资格。距离世界杯在巴西开幕还有 200 多天，萨莉娜·维赫曼的球队目前状态如何？她们是否具备在赛事中走得更远的实力？" data-title="200 days until Women&#39;s World Cup 2027: What shape are England in?" data-date="12-06 04:10" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-06 04:10</span>
          <span class="news-item-title">距离 2027 年女足世界杯还有 200 天：英格兰队的状态如何？</span>
          <span class="news-item-title-en">200 days until Women's World Cup 2027: What shape are England in?</span>
          <span class="news-value-point">💡 英格兰队已锁定2027年世界杯参赛资格</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13620580/mauricio-pochettino-expresses-desire-to-build-bridges-between-man-utd-and-fans-after-training-ground-protest" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="针对因抗议活动而延迟的曼联 3-1 战胜考文垂的比赛，毛里西奥·波切蒂诺表示，在俱乐部高层与球迷之间搭建沟通桥梁是他的职责。" data-title="Poch vows to build bridges with fans after latest chapter in Man Utd chaos" data-date="12-06 04:07" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-06 04:07</span>
          <span class="news-item-title">在曼联的混乱局面迎来最新一章后，波切蒂诺誓言要与球迷建立桥梁</span>
          <span class="news-item-title-en">Poch vows to build bridges with fans after latest chapter in Man Utd chaos</span>
          <span class="news-value-point">💡 针对因抗议活动而延迟的曼联 3-1 战胜考文垂的比赛，毛里西奥·波切蒂诺表示，在俱乐部高层与球迷之间搭建沟通桥梁是他的职责</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13620577/womens-world-cup-anna-patten-and-emily-murphy-send-ireland-through" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="爱尔兰共和国连续第二次晋级女足世界杯，都柏林创纪录的观众人数见证了球队以 2-0 战胜波兰，总比分 3-0 获胜。" data-title="Ireland seal 2027 Women&#39;s World Cup spot" data-date="12-06 04:04" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-06 04:04</span>
          <span class="news-item-title">爱尔兰锁定 2027 年女足世界杯参赛资格</span>
          <span class="news-item-title-en">Ireland seal 2027 Women's World Cup spot</span>
          <span class="news-value-point">💡 爱尔兰共和国连续第二次晋级女足世界杯，都柏林创纪录的观众人数见证了球队以 2-0 战胜波兰，总比分 3-0 获胜</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/st-mirren-vs-hearts/report/558434" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="哈茨队以 5-0 大胜圣米伦队，继续保持出色的得分势头，在苏格兰超级联赛的冠军争夺战中保持领先。" data-title="Hearts stretch winning run with rampant win at St Mirren" data-date="12-06 04:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-06 04:00</span>
          <span class="news-item-title">哈茨在对阵圣米伦的比赛中大获全胜，延续连胜势头</span>
          <span class="news-item-title-en">Hearts stretch winning run with rampant win at St Mirren</span>
          <span class="news-value-point">💡 哈茨队以 5-0 大胜圣米伦队，继续保持出色的得分势头，在苏格兰超级联赛的冠军争夺战中保持领先</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-06/10743760.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网唐山12月6日电 题：从田埂到直播间 河北唐山巾帼力量搭起“乡土销售桥”" data-title="从田埂到直播间 河北唐山巾帼力量搭起“乡土销售桥”" data-date="12-06 17:31" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-06 17:31</span>
          <span class="news-item-title">从田埂到直播间 河北唐山巾帼力量搭起“乡土销售桥”</span>
          <span class="news-value-point">💡 中新网唐山12月6日电 题：从田埂到直播间 河北唐山巾帼力量搭起“乡土销售桥”</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/037/715.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 6 日消息，据央视新闻今日报道，记者从国家航天局获悉，为充分发挥标准化引领带动作用，推动重复使用运载火箭高质量发展和高水平安全，12 月 6 日，国家航天局正式发布《重复使用运载火箭标准体系（1.0 版）》。IT之家从报道获悉，《重复使用运载火箭标准体系（1.0 版）》坚持统筹发展和安全，遵循全链统筹、规范实施，继承创新、稳妥复用，需求牵引、问题导向的原则，包括 10 个一级板块、65 个二级分支。其中，一级板块以设计分析、试验验证、生产制造、发射与测控、回收、复用 6 个任务板块为主线，覆盖重复使用运载火箭研制和任务实施全过程；以安全与监管、基础共性、设备设施、数据 4 个支撑板块为保障，提供全过程安全规则、共性技术基础、条件设施和数据治理支撑。《重复使用运载火箭标准体" data-title="我国为重复使用火箭设立标准体系，国家航天局发布 1.0 版本" data-date="12-06 17:08" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-06 17:08</span>
          <span class="news-item-title">我国为重复使用火箭设立标准体系，国家航天局发布 1.0 版本</span>
          <span class="news-value-point">💡 IT之家 12 月 6 日消息，据央视新闻今日报道，记者从国家航天局获悉，为充分发挥标准化引领带动作用，推动重复使用运载火箭高质量发展和高水平安…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-06/10743743.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网沈阳12月6日电 (记者 赵桂华)冬日的大集热气腾腾，画案前，留学生们拿起画笔学习绘制农民画；剪纸桌前，大家动手制作生肖剪纸；秧歌锣鼓响起，不同肤色的青年跟着音乐跳起传统秧歌。12月5日，沈阳城市学院国际教育学院50名留学生走进沈阳市苏家屯区农民画大集，沉浸式体验非物质文化遗产、品尝特色美食、打卡特色点位，在热闹鲜活的市井烟火中感受中国乡土文化魅力，架起中外文化交流桥梁。" data-title="50名留学生逛沈阳农民画大集 学剪纸扭秧歌体验中国传统文化魅力" data-date="12-06 17:04" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-06 17:04</span>
          <span class="news-item-title">50名留学生逛沈阳农民画大集 学剪纸扭秧歌体验中国传统文化魅力</span>
          <span class="news-value-point">💡 中新网沈阳12月6日电 (记者 赵桂华)冬日的大集热气腾腾，画案前，留学生们拿起画笔学习绘制农民画</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/037/714.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 6 日消息，安钛克近日推出 NOVA 120 风扇国行版，该产品已在京东开售，该产品主打散热效能，由工业级 LCP 打造，使用 9 扇叶设计，单个装售价 179 元，三联包售价 359 元。据介绍，这款风扇的尺寸是 120 mm×120 mm×25 mm，采用工业级 LCP 液晶高分子材料，可带来出色散热性能。同时，该风扇支持 PWM 三段调速，具有静音、平衡、噪音三档工作模式，配备独立转速控制器。最高转速可达 3200±10% RPM，最大风量 95.32 CFM，最大风压 6.56 mmH₂O。该产品还带有 FDB 轴承，由三相六级马达驱动，使用金属轴心，扇叶和外框距离 0.5±0.1 mm。IT之家附该产品详细参数如下：目前该产品已在京东开售，售价 179 元起。京" data-title="179 元起：安钛克 NOVA 120 风扇国行开售，支持 PWM 三段调速" data-date="12-06 17:04" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-06 17:04</span>
          <span class="news-item-title">179 元起：安钛克 NOVA 120 风扇国行开售，支持 PWM 三段调速</span>
          <span class="news-value-point">💡 IT之家 12 月 6 日消息，安钛克近日推出 NOVA 120 风扇国行版，该产品已在京东开售，该产品主打散热效能，由工业级 LCP 打造，使…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/037/712.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="华为 Pura 80 系列手机 2025 年 6 月 11 日发布，Pro + 起售价 7999 元，支持天通卫星通信。今日京东直降至 3899 元：京东 HUAWEI Pura 80 Pro+16GB+512GB 折后 3899 元直达链接搭载 麒麟 9020 芯片（与刚刚发布的华为 Mate 90 Air 采用同一芯片，90 Air 现售 4999 元），其他亮点如下。影像5000 万 1 英寸高动态主摄，F1.6–F4.0 可变光圈 + OIS；搭配红枫原色多光谱镜头做色彩校准，明暗反差大、夜景色彩准。4800 万超聚光微距长焦（4 倍光学、支持近距微距 + OIS），再加超广角，全焦段完整；XMAGE 升级，有个性色卡、AI 辅助构图、AI 去反光等创作功能。双卫星通信天通卫星通话" data-title="16+512G 7999 → 3899 元：华为 Pura 80 Pro+ 新低，配一英寸高动态主摄" data-date="12-06 16:57" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-06 16:57</span>
          <span class="news-item-title">16+512G 7999 → 3899 元：华为 Pura 80 Pro+ 新低，配一英寸高动态主摄</span>
          <span class="news-value-point">💡 华为 Pura 80 系列手机 2025 年 6 月 11 日发布，Pro + 起售价 7999 元，支持天通卫星通信</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/037/711.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 6 日消息，据央视军事报道，今天，以“聚力向新：共促航天造福人类”为主题的 2026 珠海论坛在珠海开幕。IT之家获悉，本届论坛聚焦商业航天创新驱动、太空制造、卫星互联网、商业航天国际化等前沿热点。现场还将重磅发布首批商业航天公共试验与中试验证平台目录、《重复使用运载火箭标准体系（1.0 版）》。延伸阅读据了解，珠海论坛是中国航展期间举办的规模最大、层次最高的综合性论坛，其前身是 2002 年创办的中国国际航空航天高峰论坛，由国家航天局主办。2022 珠海论坛以“和平合作共享发展”为主题；2024 珠海论坛以“新质赋能高质发展”为主题，并在该届论坛上发起了《商业航天安全规范有序健康发展珠海倡议》。此次论坛发布的《重复使用运载火箭标准体系（1.0 版）》，是我国商业航天标准" data-title="2026 珠海论坛开幕，将发布首批商业航天公共试验与中试验证平台目录、重复使用运载火箭标准体系（1.0 版）" data-date="12-06 16:57" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-06 16:57</span>
          <span class="news-item-title">2026 珠海论坛开幕，将发布首批商业航天公共试验与中试验证平台目录、重复使用运载火箭标准体系（1.0 版）</span>
          <span class="news-value-point">💡 IT之家 12 月 6 日消息，据央视军事报道，今天，以“聚力向新：共促航天造福人类”为主题的 2026 珠海论坛在珠海开幕</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-06/10743735.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网义乌12月6日电(陈文韬 董易鑫)戴上AI眼镜，沿着村道拍摄乡村新貌；走进手工坊，体验扎染、陶泥；逛累了，再找一家咖啡馆坐下来，品尝一杯咖啡……行走在浙江义乌的乡村，侨胞们发现，这里既有原汁原味的乡土气息，亦不缺乏潮流元素。" data-title="侨胞“寻宝”浙江义乌乡村：保留“泥土味”亦有“新潮感”" data-date="12-06 16:45" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-06 16:45</span>
          <span class="news-item-title">侨胞“寻宝”浙江义乌乡村：保留“泥土味”亦有“新潮感”</span>
          <span class="news-value-point">💡 中新网义乌12月6日电(陈文韬 董易鑫)戴上AI眼镜，沿着村道拍摄乡村新貌</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/037/710.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 6 日消息，据猫眼专业版数据，《饥饿游戏：收获日出》内地总票房于 2026 年 12 月 6 日突破 8000 万元，影片上映 17 天，为《饥饿游戏》系列前传。影片改编自苏珊・柯林斯同名小说，是继《饥饿游戏：鸣鸟与蛇之歌》后的又一前传作品，聚焦第 50 届饥饿游戏（即第二届“世纪极限赛”），讲述年轻时期的黑密斯・阿伯纳西（Haymitch Abernathy）成为胜利者的过程。这场赛事因“世纪极限赛”的特殊规则而更残酷，48 名贡品进入竞技场厮杀。新片《饥饿游戏：收获日出》由弗朗西斯・劳伦斯回归执导，编剧为系列电影联合编剧比利・雷，詹妮弗 · 劳伦斯、乔什 · 哈切森将客串出演。电影设定在第一部前传《饥饿游戏：鸣鸟与蛇之歌》的 40 年后，将围绕着 16 岁的黑密斯展开" data-title="上映 17 天，大逃杀电影《饥饿游戏：收获日出》中国内地票房破 8000 万" data-date="12-06 16:40" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-06 16:40</span>
          <span class="news-item-title">上映 17 天，大逃杀电影《饥饿游戏：收获日出》中国内地票房破 8000 万</span>
          <span class="news-value-point">💡 IT之家 12 月 6 日消息，据猫眼专业版数据，《饥饿游戏：收获日出》内地总票房于 2026 年 12 月 6 日突破 8000 万元，影片上…</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/c6j9m8xl782yo/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zonghe" data-summary="日本独自用餐的文化“一人样”正流行：从一兰拉面隔间到寿司吧台，独自用餐不再尴尬反而是种享受。此外，随着单人家庭攀升，餐厅逐渐成拥抱独处的乐园。" data-title="日本独自用餐的艺术  为何值得一个人细细品味？" data-date="12-06 16:38" data-source="BBC">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-06 16:38</span>
          <span class="news-item-title">日本独自用餐的艺术  为何值得一个人细细品味？</span>
          <span class="news-value-point">💡 日本独自用餐的文化“一人样”正流行：从一兰拉面隔间到寿司吧台，独自用餐不再尴尬反而是种享受</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/037/708.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 6 日消息，绿联现已推出 Type-C 接收器 + 蓝牙双模鼠标，新品采用轻量化设计，支持双模连接，到手价 99 元。据介绍，这款鼠标采用轻量化设计，重量仅 75g，配备微型 Type-C 接收器，可直连 C 口 Win / Mac 设备，不易遮挡外接 U 盘等设备。同时，该产品配备 PC+ABS 复合壳体，肤感细腻，带来亲肤手感。搭载柔性轻音内棘滚轮、轻音按键，按键平均声音仅 39dB，支持蓝牙 5.2 与 2.4G 双模连接，可同时切换 3 台设备。此外，该产品支持调节 5 档 DPI，适配苹果主流电脑、平板和手机等设备，续航最长可达 250 小时，支持 Type-C 接口充电。IT之家附该产品详细参数如下：目前该产品已在京东开售，到手价 99 元。京东绿联无线蓝牙双" data-title="到手价 99 元：绿联推出 Type-C 接收器 + 蓝牙双模鼠标，75g 轻量化设计" data-date="12-06 16:34" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-06 16:34</span>
          <span class="news-item-title">到手价 99 元：绿联推出 Type-C 接收器 + 蓝牙双模鼠标，75g 轻量化设计</span>
          <span class="news-value-point">💡 IT之家 12 月 6 日消息，绿联现已推出 Type-C 接收器 + 蓝牙双模鼠标，新品采用轻量化设计，支持双模连接，到手价 99 元</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-06/10743729.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新社内蒙古呼伦贝尔12月6日电 (记者 张玮)“伊德喜”冬储肉大集6日在内蒙古呼伦贝尔市鄂温克族自治旗火热开集，草原美食、古老技艺、传统民俗在此汇聚，在零下30℃的冬日里，吸引数万游客前来打卡。" data-title="内蒙古“伊德喜”冬储肉大集吸引数万游客打卡" data-date="12-06 16:33" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-06 16:33</span>
          <span class="news-item-title">内蒙古“伊德喜”冬储肉大集吸引数万游客打卡</span>
          <span class="news-value-point">💡 中新社内蒙古呼伦贝尔12月6日电 (记者 张玮)“伊德喜”冬储肉大集6日在内蒙古呼伦贝尔市鄂温克族自治旗火热开集，草原美食、古老技艺、传统民俗在…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-06/10743732.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网12月6日电 据气象北京微博消息，北京市气象台2026年12月6日16时10分升级发布暴雪黄色预警信号：目前北京市已出现降雪天气，预计6日傍晚至夜间降雪持续，大部分地区降雪量可达6毫米以上，山区降雪量8-12毫米。平原地区积雪深度4-7厘米，山区积雪深度8-15厘米，请注意防范。" data-title="北京市气象台升级发布暴雪黄色预警信号" data-date="12-06 16:26" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-06 16:26</span>
          <span class="news-item-title">北京市气象台升级发布暴雪黄色预警信号</span>
          <span class="news-value-point">💡 中新网12月6日电 据气象北京微博消息，北京市气象台2026年12月6日16时10分升级发布暴雪黄色预警信号：目前北京市已出现降雪天气，预计6日…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-06/10743723.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网重庆12月6日电 (张旭)红叶、峡江、游轮……12月4日至5日，作为“陆海之约·Z世代城市传播计划”活动之一，“Z世代创客观察团走进长江三峡(巫山)国际红叶节”活动走进重庆市巫山县。" data-title="三峡红叶正当时 Z世代创客共赏红叶新韵" data-date="12-06 16:06" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-06 16:06</span>
          <span class="news-item-title">三峡红叶正当时 Z世代创客共赏红叶新韵</span>
          <span class="news-value-point">💡 中新网重庆12月6日电 (张旭)红叶、峡江、游轮……12月4日至5日，作为“陆海之约·Z世代城市传播计划”活动之一，“Z世代创客观察团走进长江三…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-06/10743716.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网扬州12月6日电 (马成 徐珊珊)12月6日，江苏省2027年度考试录用公务员笔试开考，扬州考区设11个考点，30678名考生参加。考场外，扬州市委人才办会同市人社局开展“人才服务包进考点”活动，发放1万份“人才服务包”，将岗位信息、就业政策和城市文旅服务送到考生身边，推动“考试引流”与“人才招引”有效衔接。" data-title="江苏扬州：“人才服务包”进省考考点 以城市诚意回应青年人才渴求" data-date="12-06 16:06" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-06 16:06</span>
          <span class="news-item-title">江苏扬州：“人才服务包”进省考考点 以城市诚意回应青年人才渴求</span>
          <span class="news-value-point">💡 中新网扬州12月6日电 (马成 徐珊珊)12月6日，江苏省2027年度考试录用公务员笔试开考，扬州考区设11个考点，30678名考生参加</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-06/10743709.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网上海12月6日电 (记者 许婧)联合国“2026国际志愿者年”中国主场活动5日在上海举办。中国志愿服务领域专家陆士桢带来一本珍藏许久的旧记事本，纸页泛黄，扉页简简单单三个字“搭把手”，留住了20世纪八九十年代邻里间最质朴的温情。那时还没有“志愿者”这个名字，帮扶就藏在日常守望里。" data-title="跨越山海传递善意 国际志愿者织就上海开放温情网" data-date="12-06 16:05" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-06 16:05</span>
          <span class="news-item-title">跨越山海传递善意 国际志愿者织就上海开放温情网</span>
          <span class="news-value-point">💡 中新网上海12月6日电 (记者 许婧)联合国“2026国际志愿者年”中国主场活动5日在上海举办</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-06 17:34（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
