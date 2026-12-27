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
      <span>2026-12-27 22:44 抓取更新</span>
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
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×20 · IT之家×10</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.chinanews.com.cn/gj/2026/12-27/10755705.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月27日电 据《以色列时报》26日报道，以色列军方26日在黎巴嫩首都贝鲁特以南发动空袭，打死了黎巴嫩真主党武装总参谋长比拉尔·阿布·伊萨。该媒体报道指出，这是本月早些时候以色列新任总理艾森科特领导的政府上台以来“一项重大的军事行动“。" data-title="以军宣布：打死黎巴嫩真主党武装总参谋长阿布·伊萨" data-date="12-27 21:58" data-source="中国新闻网">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
        <span class="hero-featured-date">🕒 12-27 21:58</span>
      </div>
      <h2 class="hero-featured-title">以军宣布：打死黎巴嫩真主党武装总参谋长阿布·伊萨</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.ithome.com/1/048/256.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 27 日消息，影驰 (GALAX) 现已在电商平台上架 GeForce RTX 3070 Ti FIRE 显卡，到手价 3,599 元。IT之家注意到，这也是 GeForce RTX 30 系列显卡中的第二款 FIRE 家族产品（首款是同样属于复产的 GeForce RTX 3060 FIRE Lite）。该显卡 GPU 加速频率遵循 1770MHz 标准设定，TGP 为 320W，需求 2 组 PCIe 8-Pin 供电，提供 3 个 DisplayPort 1.4a、1 个 HDMI 2.1。其基于 12 层 PCB，搭载 10+4+3 相供电，配备 3 颗 90mm 风扇，不含挡板三维 302 × 119.5 × 50 (mm)。京东影驰 RTX 3070 Ti F" data-title="影驰 GeForce RTX 3070 Ti FIRE 显卡在售，3599 元" data-date="12-27 22:20" data-source="IT之家">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-cn">🇨🇳 IT之家</span>
      </div>
      <p class="hero-sub-title">影驰 GeForce RTX 3070 Ti FIRE 显卡在售，3599 元</p>
    </a>
    <a class="hero-sub-card" href="https://www.ithome.com/1/048/258.htm" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="IT之家 12 月 27 日消息，九号 N5 系列今晚发布，定位城市品质通勤踏板电摩，此前已在意大利米兰国际摩托车展亮相。IT之家从官方介绍获悉，N5 系列搭载 CRS 复合刚性车架，配备 31 芯前减震、五级预载可调后减震，以及双通道阀式 ABS、TCS 牵引力控制系统。动力方面，N5 125 远征版搭载 12 寸高性能电机，峰值功率 5.3kW，最高车速 80km/h，配备 74V 50Ah 大容量锂电池，工况续航 119 公里。同时拥有 31L 座桶、645mm 长坐垫及大平踏设计，结合 RideyFUN™PRO 智驾系统，为城市用户带来兼顾操控、舒适与智能化的品质出行体验。此外还有 N5 90 版本，搭载 72V 24Ah 碳晶电池，10 寸定制电机，额定功率 2.2kW，峰值功率" data-title="九号 N5 系列踏板电摩发布：最高车速 80km/h、续航 119 公里" data-date="12-27 22:24" data-source="IT之家">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-cn">🇨🇳 IT之家</span>
      </div>
      <p class="hero-sub-title">九号 N5 系列踏板电摩发布：最高车速 80km/h、续航 119 公里</p>
    </a>
    <a class="hero-sub-card" href="https://www.tomshardware.com/software/windows/34-year-old-windows-3-1-source-code-leaks-includes-jokes-about-donald-trumps-old-sex-scandals-bill-gates-and-gabe-newell-at-least-two-coders-have-already-shared-os-build-and-booting-guides" target="_blank" rel="noopener" data-cat="zonghe" data-summary="泄露的 Windows 3.1 源代码中包含有关唐纳德·特朗普、比尔·盖茨、Gaben 和猫王的笑话和八卦。" data-title="34-year-old Windows 3.1 source code leaks, includes jokes about Donald Trump&#39;s old sex scandals, Bill Gates, and Gabe Newell — at least two coders have already shared OS build and booting guides" data-date="12-27 22:35" data-source="Tom's Hardware">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
      </div>
      <p class="hero-sub-title">34年前的Windows 3.1源代码泄露，其中包含有关唐纳德·特朗普（Donald Trump）旧性丑闻、比尔·盖茨（Bill Gates）和加布·纽维尔（Gabe Newell）的笑话——至少有两名程序员已经分享了操作系统版本和启动指南</p>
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
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-27/10755705.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月27日电 据《以色列时报》26日报道，以色列军方26日在黎巴嫩首都贝鲁特以南发动空袭，打死了黎巴嫩真主党武装总参谋长比拉尔·阿布·伊萨。该媒体报道指出，这是本月早些时候以色列新任总理艾森科特领导的政府上台以来“一项重大的军事行动“。" data-title="以军宣布：打死黎巴嫩真主党武装总参谋长阿布·伊萨" data-date="12-27 21:58" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-27 21:58</span>
          <span class="news-item-title">以军宣布：打死黎巴嫩真主党武装总参谋长阿布·伊萨</span>
          <span class="news-value-point">💡 中新网12月27日电 据《以色列时报》26日报道，以色列军方26日在黎巴嫩首都贝鲁特以南发动空袭，打死了黎巴嫩真主党武装总参谋长比拉尔·阿布·伊…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-27/10755689.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网广西贺州12月27日电 (记者 阮煜琳)12月26日至27日，2026年生态文明论坛在广西壮族自治区贺州市举行。本次论坛以“锚定‘十五五’发展目标 精准科学依法推进美丽中国建设”为主题，旨在交流研讨生态文明建设理论成果和实践经验，凝聚美丽中国建设合力。" data-title="2026年生态文明论坛在广西贺州举行" data-date="12-27 20:59" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-27 20:59</span>
          <span class="news-item-title">2026年生态文明论坛在广西贺州举行</span>
          <span class="news-value-point">💡 中新网广西贺州12月27日电 (记者 阮煜琳)12月26日至27日，2026年生态文明论坛在广西壮族自治区贺州市举行</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-27/10755668.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="12月24日至25日，中共中央政治局召开民主生活会强调，持之以恒推进全面从严治党，以实际行动迎接党的二十一大胜利召开。中共中央总书记习近平主持会议并发表重要讲话。" data-title="修好“心学”强党性、注重增强战略思维……习近平总书记这样要求" data-date="12-27 20:39" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-27 20:39</span>
          <span class="news-item-title">修好“心学”强党性、注重增强战略思维……习近平总书记这样要求</span>
          <span class="news-value-point">💡 12月24日至25日，中共中央政治局召开民主生活会强调，持之以恒推进全面从严治党，以实际行动迎接党的二十一大胜利召开</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-27/10755664.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月27日电 据中央纪委国家监委网站消息，江西省委原常委任珠峰涉嫌严重违纪违法，目前正接受中央纪委国家监委纪律审查和监察调查。" data-title="江西省委原常委任珠峰接受审查调查" data-date="12-27 20:03" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-27 20:03</span>
          <span class="news-item-title">江西省委原常委任珠峰接受审查调查</span>
          <span class="news-value-point">💡 中新网12月27日电 据中央纪委国家监委网站消息，江西省委原常委任珠峰涉嫌严重违纪违法，目前正接受中央纪委国家监委纪律审查和监察调查</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-27/10755620.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社加德满都12月27日电(崔楠 郑怡雯)尼泊尔警方27日证实，一架直升机当天上午在该国中部多拉卡县坠毁，机上4人全部遇难。" data-title="尼泊尔一直升机坠毁 机上4人全部遇难" data-date="12-27 19:02" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-27 19:02</span>
          <span class="news-item-title">尼泊尔一直升机坠毁 机上4人全部遇难</span>
          <span class="news-value-point">💡 中新社加德满都12月27日电(崔楠 郑怡雯)尼泊尔警方27日证实，一架直升机当天上午在该国中部多拉卡县坠毁，机上4人全部遇难</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-27/10755628.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京12月27日电 12月26日，第三届首都安全治理论坛在北京召开。会上，中国人民公安大学与社会科学文献出版社联合发布了《平安中国蓝皮书：平安北京建设发展报告(2026)》。" data-title="第三届首都安全治理论坛在北京召开" data-date="12-27 18:34" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-27 18:34</span>
          <span class="news-item-title">第三届首都安全治理论坛在北京召开</span>
          <span class="news-value-point">💡 中新网北京12月27日电 12月26日，第三届首都安全治理论坛在北京召开</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/27/world/europe/ukraine-russia-war-world.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="乌克兰派遣特种部队、无人机部队和技术，在从非洲到中东的多个战线上对俄罗斯发起攻势。" data-title="How Ukraine Is Fighting Russia Around the World" data-date="12-27 18:01" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-27 18:01</span>
          <span class="news-item-title">乌克兰如何在世界各地与俄罗斯抗争</span>
          <span class="news-item-title-en">How Ukraine Is Fighting Russia Around the World</span>
          <span class="news-value-point">💡 乌克兰派遣特种部队、无人机部队和技术，在从非洲到中东的多个战线上对俄罗斯发起攻势</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-27/10755607.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="新华社北京12月27日电 中央军委日前印发《关于表彰全军装备保障先进单位和先进个人的通报》，对10个先进单位、20名先进个人予以表彰。" data-title="中央军委表彰全军装备保障先进单位和先进个人" data-date="12-27 17:14" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-27 17:14</span>
          <span class="news-item-title">中央军委表彰全军装备保障先进单位和先进个人</span>
          <span class="news-value-point">💡 新华社北京12月27日电 中央军委日前印发《关于表彰全军装备保障先进单位和先进个人的通报》，对10个先进单位、20名先进个人予以表彰</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-27/10755587.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月27日电 题：(中国共产党的KPI)习近平：“病树”该拔就拔、该伐就伐" data-title="习言道｜习近平：“病树”该拔就拔、该伐就伐" data-date="12-27 17:08" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-27 17:08</span>
          <span class="news-item-title">习言道｜习近平：“病树”该拔就拔、该伐就伐</span>
          <span class="news-value-point">💡 中新网12月27日电 题：(中国共产党的KPI)习近平：“病树”该拔就拔、该伐就伐</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-27/10755586.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="一颗卫星点亮少年梦想，一封回信照亮少年追“星”之路。2016年，北京市八一学校的同学们观看了自己研制的中国首颗中学生科普卫星被送上太空，也把习近平总书记“保持对知识的渴望，保持对探索的兴趣”的嘱托落实在行动中。十年过去，当年那颗卫星已离轨，但少年的追“星”之旅从未停止。星光所向，是建设科技强国的梦想，更是青少年在民族复兴新征程上挺膺担当的使命。" data-title="少年志｜追“星”少年" data-date="12-27 17:06" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-27 17:06</span>
          <span class="news-item-title">少年志｜追“星”少年</span>
          <span class="news-value-point">💡 一颗卫星点亮少年梦想，一封回信照亮少年追“星”之路</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-27/10755585.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="一段跨越四十余载的情谊，映照中美两国人民相知相亲的双向奔赴；一句“一马当先”的期许，唤起法国学生学好中文、走进中国的热切期望；一场围绕古老文明的对话，鼓舞埃及青年继续投身文明互鉴、民心相通的美好事业……" data-title="习近平主席促进中外人民友好事业谱新篇" data-date="12-27 16:37" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-27 16:37</span>
          <span class="news-item-title">习近平主席促进中外人民友好事业谱新篇</span>
          <span class="news-value-point">💡 一段跨越四十余载的情谊，映照中美两国人民相知相亲的双向奔赴</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/26/world/middleeast/israel-protests-netanyahu-eisenkot.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="大批右翼示威者与警方发生冲突，其中一些人高喊反阿拉伯口号。前总理本雅明·内塔尼亚胡呼吁支持者抵制其对手的政府。" data-title="Clashes Erupt at Major Pro-Netanyahu Rally Against Israel’s New Government" data-date="12-27 15:17" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-27 15:17</span>
          <span class="news-item-title">以色列新政府上台，支持内塔尼亚胡的大型集会上爆发冲突</span>
          <span class="news-item-title-en">Clashes Erupt at Major Pro-Netanyahu Rally Against Israel’s New Government</span>
          <span class="news-value-point">💡 大批右翼示威者与警方发生冲突，其中一些人高喊反阿拉伯口号</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-27/10755534.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月27日电 哈瓦那消息：古巴国家主席迪亚斯-卡内尔当地时间26日表示，古巴十分清楚当前面临的挑战及潜在侵略威胁，并一直在为此做准备。古巴不会投降，也不会措手不及。" data-title="古巴国家主席称十分清楚潜在侵略威胁 古巴不会投降" data-date="12-27 13:57" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-27 13:57</span>
          <span class="news-item-title">古巴国家主席称十分清楚潜在侵略威胁 古巴不会投降</span>
          <span class="news-value-point">💡 中新社北京12月27日电 哈瓦那消息：古巴国家主席迪亚斯-卡内尔当地时间26日表示，古巴十分清楚当前面临的挑战及潜在侵略威胁，并一直在为此做准备</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-27/10755532.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月27日电 (记者 张素)中国最高人民法院27日发布商标注册与保护专题指导性案例，旨在解决涉商标案件审判实践中的争议问题。" data-title="中国最高法发布案例解决涉商标案件审判争议" data-date="12-27 13:16" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-27 13:16</span>
          <span class="news-item-title">中国最高法发布案例解决涉商标案件审判争议</span>
          <span class="news-value-point">💡 中新社北京12月27日电 (记者 张素)中国最高人民法院27日发布商标注册与保护专题指导性案例，旨在解决涉商标案件审判实践中的争议问题</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-27/10755533.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社广西贺州12月27日电 (记者 阮煜琳)27日在广西贺州举行的2026年生态文明论坛上，中国生态文明研究与促进会发布《中国海洋垃圾状况研究报告(2025)》。报告显示，在全球海洋垃圾污染形势持续严峻的背景下，中国海洋垃圾污染态势得到有效遏制，海滩垃圾、海漂垃圾和海底垃圾整体稳步减少，重点海湾清洁程度稳中向好。" data-title="报告：中国海洋垃圾污染态势得到有效遏制" data-date="12-27 13:15" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-27 13:15</span>
          <span class="news-item-title">报告：中国海洋垃圾污染态势得到有效遏制</span>
          <span class="news-value-point">💡 中新社广西贺州12月27日电 (记者 阮煜琳)27日在广西贺州举行的2026年生态文明论坛上，中国生态文明研究与促进会发布《中国海洋垃圾状况研究…</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.ithome.com/1/048/256.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 27 日消息，影驰 (GALAX) 现已在电商平台上架 GeForce RTX 3070 Ti FIRE 显卡，到手价 3,599 元。IT之家注意到，这也是 GeForce RTX 30 系列显卡中的第二款 FIRE 家族产品（首款是同样属于复产的 GeForce RTX 3060 FIRE Lite）。该显卡 GPU 加速频率遵循 1770MHz 标准设定，TGP 为 320W，需求 2 组 PCIe 8-Pin 供电，提供 3 个 DisplayPort 1.4a、1 个 HDMI 2.1。其基于 12 层 PCB，搭载 10+4+3 相供电，配备 3 颗 90mm 风扇，不含挡板三维 302 × 119.5 × 50 (mm)。京东影驰 RTX 3070 Ti F" data-title="影驰 GeForce RTX 3070 Ti FIRE 显卡在售，3599 元" data-date="12-27 22:20" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-27 22:20</span>
          <span class="news-item-title">影驰 GeForce RTX 3070 Ti FIRE 显卡在售，3599 元</span>
          <span class="news-value-point">💡 IT之家 12 月 27 日消息，影驰 (GALAX) 现已在电商平台上架 GeForce RTX 3070 Ti FIRE 显卡，到手价 3,…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/video-games/playstation/jailbroken-ps5-and-ps5-pro-run-windows-11-natively-in-geekbench-7-vulkan-score-of-101-048-rivals-desktop-rtx-4060" target="_blank" rel="noopener" data-cat="keji" data-summary="Geekbench 7 的测试结果显示，索尼的游戏机运行的是 Windows 11 系统，其 AMD 显卡在 Vulkan 测试中的得分略低于 RTX 4060 的平均水平。" data-title="Jailbroken PS5 and PS5 Pro run Windows 11 natively in Geekbench 7 — Vulkan score of 101,048 rivals desktop RTX 4060" data-date="12-27 22:20" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-27 22:20</span>
          <span class="news-item-title">越狱的 PS5 和 PS5 Pro 在 Geekbench 7 中原生运行 Windows 11——Vulkan 得分为 101,048 分，可与台式机 RTX 4060 相媲美</span>
          <span class="news-item-title-en">Jailbroken PS5 and PS5 Pro run Windows 11 natively in Geekbench 7 — Vulkan score of 101,048 rivals desktop RTX 4060</span>
          <span class="news-value-point">💡 Geekbench 7 的测试结果显示，索尼的游戏机运行的是 Windows 11 系统，其 AMD 显卡在 Vulkan 测试中的得分略低于 …</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/048/255.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 27 日消息，海目星于 12 月 25 日宣布，Micro LED 晶圆无接触 EL 巨量检测设备正式发布，系国内首台。据介绍，目前 Micro LED 晶圆来料（Micro LED 芯片）的良率普遍低于 99.9%。以单片 6 英寸晶圆可产出 600 万颗芯片计，仅来料环节就带来约 6000 颗缺陷芯片。而一块 8K 全彩屏约需十余片 6 英寸晶圆，即便巨量转移良率达到 100%，这块屏上仍会残留数万颗（每片约 6000 颗，十余片累计）量级的缺陷芯片。任一缺陷芯片流入转移工序，都会直接变成屏幕坏点，导致高昂的修复或报废成本。因此在转移前完成坏点识别与筛除，成为控制总成本、提升整体良率的关键。目前，单纯依赖后段修复已难以支撑量产的经济性；同时，晶圆上的芯片数量已达百万级" data-title="国内首台：海目星 Micro LED 晶圆无接触 EL 巨量检测设备发布，约 11 分钟全检单片 4 英寸晶圆" data-date="12-27 22:08" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-27 22:08</span>
          <span class="news-item-title">国内首台：海目星 Micro LED 晶圆无接触 EL 巨量检测设备发布，约 11 分钟全检单片 4 英寸晶圆</span>
          <span class="news-value-point">💡 IT之家 12 月 27 日消息，海目星于 12 月 25 日宣布，Micro LED 晶圆无接触 EL 巨量检测设备正式发布，系国内首台</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/048/254.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 27 日消息，据每日经济新闻今日报道，12 月 26 日，在 2026 首届未来太空产业大会上，百度智能云太空智能业务负责人张健男透露，百度方面正基于昆仑芯，与多家太空算力创业公司联合开展芯片抗辐射改造等探索，预计 2027 年下半年与几家太空算力公司启动联合验证。据现场信息，百度智能云以全栈 AI 参与商业航天全产业链，业务聚焦太空算力场景。张健男表示，目前相关改造进展“比较快”。IT之家注意到，本次大会在北京中关村展示中心举行，围绕天地一体化通信网络、太空计算、在轨服务、太空制造等商业航天赛道展开交流。截至发稿，昆仑芯方面尚未公布本次抗辐射改造涉及的具体芯片型号、验证方式、搭载卫星及合作方名单，相关技术细节官方暂未披露。" data-title="百度昆仑芯联合多家太空算力公司探索抗辐射改造，预计 2027 年下半年启动联合验证" data-date="12-27 22:07" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-27 22:07</span>
          <span class="news-item-title">百度昆仑芯联合多家太空算力公司探索抗辐射改造，预计 2027 年下半年启动联合验证</span>
          <span class="news-value-point">💡 IT之家 12 月 27 日消息，据每日经济新闻今日报道，12 月 26 日，在 2026 首届未来太空产业大会上，百度智能云太空智能业务负责人…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/048/253.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 27 日消息，九号 M5 100 Mk2 电摩今晚发布，围绕动力、底盘、智能及配置进行全面升级。新车采用全新铜扁线电机工艺，额定功率提升至 4kW，最高车速达到 75km/h。制动升级，前 240mm 制动盘 + 对置四活塞辐射卡钳，后 220mm 制动盘 + 对置双活塞辐射卡钳，并标配前后双通道阀式 ABS。智能方面，仪表升级为 7 英寸 TFT 全彩大屏，搭载 RideyFUN™PRO 智驾系统，并下放双向转把、内置胎压监测及蓝牙音响等配置，进一步提升城际巡航的动力、安全与智能体验。新车搭载 NimbleEEA™ 架构，支持整车稳定性、导航定位、亏电状态充电宝反向供电。骑行辅助方面，新车支持 TCS 牵引力控制、HHC 坡道驻车、OTD 单转把模式、陡坡缓降、一键倒车" data-title="九号 M5 100 Mk2 电摩发布：极速 75km/h、7 英寸 TFT 彩屏" data-date="12-27 22:00" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-27 22:00</span>
          <span class="news-item-title">九号 M5 100 Mk2 电摩发布：极速 75km/h、7 英寸 TFT 彩屏</span>
          <span class="news-value-point">💡 IT之家 12 月 27 日消息，九号 M5 100 Mk2 电摩今晚发布，围绕动力、底盘、智能及配置进行全面升级</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/nvidia-plans-to-become-a-frontier-model-company-will-rent-out-ai-hardware-and-monitor-chips-for-decades-jensen-huang-eyes-massive-recurring-revenue-while-rivaling-top-customers" target="_blank" rel="noopener" data-cat="keji" data-summary="英伟达将成为一家前沿人工智能模型公司，并出租其人工智能芯片，从而与AWS、OpenAI等公司竞争。" data-title="Nvidia plans to become a frontier model company, will rent out AI hardware and monitor chips for decades — Jensen Huang eyes massive recurring revenue while rivaling top customers" data-date="12-27 22:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-27 22:00</span>
          <span class="news-item-title">英伟达计划成为一家前沿模型公司，将租赁人工智能硬件和监控芯片长达数十年——黄仁勋看中了巨额的经常性收入，同时与顶级客户竞争</span>
          <span class="news-item-title-en">Nvidia plans to become a frontier model company, will rent out AI hardware and monitor chips for decades — Jensen Huang eyes massive recurring revenue while rivaling top customers</span>
          <span class="news-value-point">💡 英伟达将成为一家前沿人工智能模型公司，并出租其人工智能芯片，从而与AWS、OpenAI等公司竞争</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/048/252.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 27 日消息，在脱不花主持的《长谈》最新一期节目中，华为董事、终端 BG CEO 何刚谈及了麒麟芯片的回归。▲ IT之家开箱：华为 Mate 60 Pro+“宣白”图赏据何刚回忆，2024 年，当时说启动鸿蒙应用适配时，华为选了十个头部的 App，一家一家跟他们去谈，一家一家去沟通。主要是谈鸿蒙的愿景，同时还谈了一件很重要的事情 —— 华为走上的这条路是不得不去走的一条路。华为是 2023 年 Mate 60 上市的那个点上，有了自主可控的半导体芯片，才又有了 Mate 60 的上市。何刚称，“我们用我们自己的半导体器件，做出了新的手机。所以，2023 年 8 月 29 日，我们是有先锋计划上市了 Mate 60，那是芯片的回归。”何刚表示，芯片回归了以后，华为也意识到有" data-title="华为何刚谈麒麟芯片回归，透露在 2023 年 Mate 60 上市的时间点才有了自主可控的半导体芯片" data-date="12-27 21:40" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-27 21:40</span>
          <span class="news-item-title">华为何刚谈麒麟芯片回归，透露在 2023 年 Mate 60 上市的时间点才有了自主可控的半导体芯片</span>
          <span class="news-value-point">💡 IT之家 12 月 27 日消息，在脱不花主持的《长谈》最新一期节目中，华为董事、终端 BG CEO 何刚谈及了麒麟芯片的回归</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/laptops/gaming-laptops/save-up-to-usd1-000-on-rtx-50-series-gaming-laptops-over-the-holidays-intel-and-amd-deals-start-at-usd899-99" target="_blank" rel="noopener" data-cat="keji" data-summary="假日季期间最超值的游戏笔记本电脑优惠。Nvidia显卡解决方案，以及AMD或英特尔处理器的选择。" data-title="Save up to $1,000 on RTX 50-series gaming laptops over the holidays" data-date="12-27 21:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-27 21:00</span>
          <span class="news-item-title">假日期间购买RTX 50系列游戏笔记本电脑，最高可节省1,000美元</span>
          <span class="news-item-title-en">Save up to $1,000 on RTX 50-series gaming laptops over the holidays</span>
          <span class="news-value-point">💡 假日季期间最超值的游戏笔记本电脑优惠</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/semiconductors/chinese-minimax-ai-model-designed-a-55nm-ai-accelerator-with-china-made-chip-software-claims-up-to-7-86-times-the-energy-efficiency-of-nvidias-rtx-pro-6000-though-it-has-only-run-on-fpgas" target="_blank" rel="noopener" data-cat="keji" data-summary="MiniMax表示，其M4模型使用了七种中国EDA工具来布局一款55纳米AI加速器，该加速器已在FPGA上进行了测试。" data-title="Chinese MiniMax AI model designed a 55nm AI accelerator with China" data-date="12-27 20:40" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-27 20:40</span>
          <span class="news-item-title">中国 MiniMax AI 模型与中国合作设计了一款 55 纳米 AI 加速器</span>
          <span class="news-item-title-en">Chinese MiniMax AI model designed a 55nm AI accelerator with China</span>
          <span class="news-value-point">💡 MiniMax表示，其M4模型使用了七种中国EDA工具来布局一款55纳米AI加速器，该加速器已在FPGA上进行了测试</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/software/windows/modders-break-windows-11s-unbreakable-cpu-requirement-now-boots-on-core-2-duo-athlon-64-and-64-bit-pentium-4-cpus" target="_blank" rel="noopener" data-cat="keji" data-summary="WinPOPBit 1.1 通过模拟 AMD 的 Athlon 64 和英特尔的酷睿 2 双核所缺少的 CPU 指令，为 Windows 11 打补丁，使其能够在这些处理器上启动。" data-title="Modders break Windows 11’s ‘unbreakable’ CPU requirement" data-date="12-27 20:20" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-27 20:20</span>
          <span class="news-item-title">改装者破解了Windows 11“不可破解”的CPU要求</span>
          <span class="news-item-title-en">Modders break Windows 11’s ‘unbreakable’ CPU requirement</span>
          <span class="news-value-point">💡 WinPOPBit 1.1 通过模拟 AMD 的 Athlon 64 和英特尔的酷睿 2 双核所缺少的 CPU 指令，为 Windows 11 …</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-27/10755638.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="中新网12月27日电 近日，韩国出版行业一项调查再次引发外界对人工智能企业大规模采购图书、“吸血“实体书用于模型训练的关注。据韩媒报道，在有消息称一家韩国公司曾向美国人工智能企业Anthropic运送约166吨图书后，韩国出版协会于11月6日至15日紧急开展调查，并于12月23日公布结果。" data-title="美国AI企业“吸血”实体书引争议：为训练模型大量购书、扫描后丢弃" data-date="12-27 19:04" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-27 19:04</span>
          <span class="news-item-title">美国AI企业“吸血”实体书引争议：为训练模型大量购书、扫描后丢弃</span>
          <span class="news-value-point">💡 中新网12月27日电 近日，韩国出版行业一项调查再次引发外界对人工智能企业大规模采购图书、“吸血“实体书用于模型训练的关注</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/27/us/sam-altman-prepper-house-artificial-intelligence.html" target="_blank" rel="noopener" data-cat="keji" data-summary="OpenAI首席执行官此前曾警告称，如果不加管制，人工智能可能会威胁到人类。他的公司表示，关于他建造房屋的猜测纯属臆测。" data-title="Sam Altman Is Adding Prepper Amenities to His House. Should We Be Worried?" data-date="12-27 18:01" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-27 18:01</span>
          <span class="news-item-title">萨姆·阿尔特曼正在为他的房子添置末日生存主义者的设施。我们应该担心吗？</span>
          <span class="news-item-title-en">Sam Altman Is Adding Prepper Amenities to His House. Should We Be Worried?</span>
          <span class="news-value-point">💡 OpenAI首席执行官此前曾警告称，如果不加管制，人工智能可能会威胁到人类</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/048/163.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 27 日消息，埃隆 · 马斯克今日在 X 平台与网友互动时表示，SpaceX 和特斯拉的所有高性能软件都采用 C/C++ 编写，仅在个别地方使用了 Rust 语言。IT之家注意到，此番讨论源于网友 Joe Doliner 对编程语言选择的看法。这名网友称，如今编写代码的成本已经很低，在 AI 智能体的辅助下，使用 C++ 编程比过去使用 Python 灵活得多，而且 Python 还存在巨大的性能开销。同时，马斯克于 12 月 25 日发文介绍 SpaceX 在 AI 模型训练效率方面取得的进展，称公司基于第一性原理构建的 C/C++ 技术栈正在显现出效率优势。马斯克当时表示，SpaceX 如今只需约 20 天时间，即可利用 22 万颗英伟达 GB300 GPU，完成 3" data-title="马斯克称 SpaceX 和特斯拉所有高性能软件均采用 C/C++ 编写，仅少量场景使用 Rust" data-date="12-27 15:20" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-27 15:20</span>
          <span class="news-item-title">马斯克称 SpaceX 和特斯拉所有高性能软件均采用 C/C++ 编写，仅少量场景使用 Rust</span>
          <span class="news-value-point">💡 IT之家 12 月 27 日消息，埃隆 · 马斯克今日在 X 平台与网友互动时表示，SpaceX 和特斯拉的所有高性能软件都采用 C/C++ 编…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/048/160.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 27 日消息，据韩联社报道，计算生物学家、首尔大学生命科学部副教授马丁 · 施泰因内格（Martin Steinegger）近日宣布停止使用 Anthropic AI 模型 Claude。施泰因内格向该媒体表示，自己此前曾在 Claude 模型中讨论尚未对外公开的科研构想，最近却收到了 Anthropic 员工发来的相关邮件，两者内容存在明显重合之处。不过，他也表示，目前无法证明这两件事之间存在因果关系。IT之家注意到，更令科研人员担忧的是，AI 企业正在亲自下场开展科学研究。Anthropic 近期在美国旧金山设立了一家生物学研究实验室，由 AI 和机器人开展实验。施泰因内格表示，科学家与 AI 分享的未公开科研构想越来越多，却很难知道这些信息究竟如何被处理和使用，当" data-title="怀疑科研成果被 Anthropic 偷了，韩国首尔大学一教授宣布停用 Claude" data-date="12-27 15:12" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-27 15:12</span>
          <span class="news-item-title">怀疑科研成果被 Anthropic 偷了，韩国首尔大学一教授宣布停用 Claude</span>
          <span class="news-value-point">💡 IT之家 12 月 27 日消息，据韩联社报道，计算生物学家、首尔大学生命科学部副教授马丁 · 施泰因内格（Martin Steinegger）…</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/519794.html" target="_blank" rel="noopener" data-cat="keji" data-summary="AI正式进入许愿创作时代" data-title="模幻2026，鹈鹕只用一年从四肢乱飞到拍上公路大片了" data-date="12-27 12:35" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-27 12:35</span>
          <span class="news-item-title">模幻2026，鹈鹕只用一年从四肢乱飞到拍上公路大片了</span>
          <span class="news-value-point">💡 AI正式进入许愿创作时代</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.ithome.com/1/048/258.htm" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="IT之家 12 月 27 日消息，九号 N5 系列今晚发布，定位城市品质通勤踏板电摩，此前已在意大利米兰国际摩托车展亮相。IT之家从官方介绍获悉，N5 系列搭载 CRS 复合刚性车架，配备 31 芯前减震、五级预载可调后减震，以及双通道阀式 ABS、TCS 牵引力控制系统。动力方面，N5 125 远征版搭载 12 寸高性能电机，峰值功率 5.3kW，最高车速 80km/h，配备 74V 50Ah 大容量锂电池，工况续航 119 公里。同时拥有 31L 座桶、645mm 长坐垫及大平踏设计，结合 RideyFUN™PRO 智驾系统，为城市用户带来兼顾操控、舒适与智能化的品质出行体验。此外还有 N5 90 版本，搭载 72V 24Ah 碳晶电池，10 寸定制电机，额定功率 2.2kW，峰值功率" data-title="九号 N5 系列踏板电摩发布：最高车速 80km/h、续航 119 公里" data-date="12-27 22:24" data-source="IT之家">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-27 22:24</span>
          <span class="news-item-title">九号 N5 系列踏板电摩发布：最高车速 80km/h、续航 119 公里</span>
          <span class="news-value-point">💡 IT之家 12 月 27 日消息，九号 N5 系列今晚发布，定位城市品质通勤踏板电摩，此前已在意大利米兰国际摩托车展亮相</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/coventry-city-vs-chelsea/live/559605" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Joao Pedro scores early for Chelsea at Coventry LIVE!" data-title="Joao Pedro scores early for Chelsea at Coventry LIVE!" data-date="12-27 20:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-27 20:00</span>
          <span class="news-item-title">若昂·佩德罗在考文垂主场为切尔西早早破门！直播中！</span>
          <span class="news-item-title-en">Joao Pedro scores early for Chelsea at Coventry LIVE!</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13627751/gianluigi-donnarumma-man-city-goalkeeper-could-be-taken-out-of-team-for-a-break-after-newcastle-error-says-enzo-maresca" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼城主帅恩佐·马雷斯卡表示，他将考虑让门将吉安路易吉·多纳鲁马离队，“让他休息一下”。" data-title="Donnarumma might &#39;need a rest&#39; after latest error, admits Maresca" data-date="12-27 15:05" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-27 15:05</span>
          <span class="news-item-title">马雷斯卡承认，多纳鲁马在最近的失误后可能“需要休息”</span>
          <span class="news-item-title-en">Donnarumma might 'need a rest' after latest error, admits Maresca</span>
          <span class="news-value-point">💡 曼城主帅恩佐·马雷斯卡表示，他将考虑让门将吉安路易吉·多纳鲁马离队，“让他休息一下”</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13627721/hull-1-1-liverpool-joe-gomez-and-andoni-iraola-frustrated-at-injury-incident-that-cost-reds-win" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="利物浦主帅安多尼·伊拉奥拉表示，在乔·戈麦斯被迫离场、赫尔城随后打入有争议的扳平球的事件中，裁判达伦·英格兰“连续犯了很多错误”。" data-title="&#39;A lot of mistakes in a row&#39; - Iraola on costly ref call in Liverpool draw" data-date="12-27 15:05" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-27 15:05</span>
          <span class="news-item-title">“连续犯了很多错误”——伊拉奥拉谈到利物浦平局中代价高昂的裁判判罚</span>
          <span class="news-item-title-en">'A lot of mistakes in a row' - Iraola on costly ref call in Liverpool draw</span>
          <span class="news-value-point">💡 利物浦主帅安多尼·伊拉奥拉表示，在乔·戈麦斯被迫离场、赫尔城随后打入有争议的扳平球的事件中，裁判达伦·英格兰“连续犯了很多错误”</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13627751/gianluigi-donnarumma-man-city-goalkeeper-could-be-taken-out-of-team-for-a-break-after-newcastle-error-says-enzo-maresca" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼城主帅恩佐·马雷斯卡表示，他将考虑让门将吉安路易吉·多纳鲁马离队，“让他休息一下”。" data-title="Donnarumma might &#39;need a rest&#39; after latest error, admits Maresca" data-date="12-27 15:05" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-27 15:05</span>
          <span class="news-item-title">马雷斯卡承认，多纳鲁马在最近的失误后可能“需要休息”</span>
          <span class="news-item-title-en">Donnarumma might 'need a rest' after latest error, admits Maresca</span>
          <span class="news-value-point">💡 曼城主帅恩佐·马雷斯卡表示，他将考虑让门将吉安路易吉·多纳鲁马离队，“让他休息一下”</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13627669/alvaro-arbeloa-insists-thats-not-my-team-after-fulham-thrashed-4-0-by-brighton-as-fans-call-for-his-sacking" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在富勒姆以 0-4 惨败给布莱顿的比赛中，球迷们高呼要求主教练下课。对此，阿尔瓦罗·阿尔比奥拉（Alvaro Arbeloa）态度强硬地表示，他没有看到自己的球员或球队。" data-title="&#39;That&#39;s not my team, that&#39;s not my players&#39; says Arbeloa as fans call for sack" data-date="12-27 15:03" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-27 15:03</span>
          <span class="news-item-title">阿尔贝罗亚表示：“这不是我的球队，这不是我的球员”，而球迷则要求解雇他。</span>
          <span class="news-item-title-en">'That's not my team, that's not my players' says Arbeloa as fans call for sack</span>
          <span class="news-value-point">💡 在富勒姆以 0-4 惨败给布莱顿的比赛中，球迷们高呼要求主教练下课</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/articles/cv366e94dpn1o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼城主帅恩佐·马雷斯卡承认，在对阵纽卡斯尔联队时再次出现失误后，门将吉安路易吉·多纳鲁马可能需要休息。" data-title="Another &#39;huge mistake&#39; - even Maresca says Donnarumma may need rest" data-date="12-27 07:41" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-27 07:41</span>
          <span class="news-item-title">又一个“大错”——就连马雷斯卡也说多纳鲁马可能需要休息</span>
          <span class="news-item-title-en">Another 'huge mistake' - even Maresca says Donnarumma may need rest</span>
          <span class="news-value-point">💡 曼城主帅恩佐·马雷斯卡承认，在对阵纽卡斯尔联队时再次出现失误后，门将吉安路易吉·多纳鲁马可能需要休息</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025499/man-city-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Man City latest: Donnarumma deserves more respect, says Redknapp" data-title="Man City latest: Donnarumma deserves more respect, says Redknapp" data-date="12-27 06:42" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-27 06:42</span>
          <span class="news-item-title">曼城最新消息：雷德克纳普表示，多纳鲁马理应得到更多尊重</span>
          <span class="news-item-title-en">Man City latest: Donnarumma deserves more respect, says Redknapp</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/watch/video/13627748/newcastle-1-2-manchester-city-premier-league-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="纽卡斯尔联队与曼城英超联赛精彩集锦。" data-title="Doku brilliance helps Man City overcome Donnarumma error to beat Newcastle" data-date="12-27 06:15" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-27 06:15</span>
          <span class="news-item-title">多库的精彩表现帮助曼城克服多纳鲁马的失误，击败纽卡斯尔</span>
          <span class="news-item-title-en">Doku brilliance helps Man City overcome Donnarumma error to beat Newcastle</span>
          <span class="news-value-point">💡 纽卡斯尔联队与曼城英超联赛精彩集锦</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cmzxxd5jvzkxo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="纽卡斯尔联队和曼城队球员在英超联赛比赛后的评分。" data-title="Cool Haaland, hapless Donnarumma - Newcastle v Man City player ratings" data-date="12-27 06:00" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-27 06:00</span>
          <span class="news-item-title">出色的哈兰德，倒霉的多纳鲁马——纽卡斯尔联队对曼城球员评分</span>
          <span class="news-item-title-en">Cool Haaland, hapless Donnarumma - Newcastle v Man City player ratings</span>
          <span class="news-value-point">💡 纽卡斯尔联队和曼城队球员在英超联赛比赛后的评分</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cxj00r620qvjo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="安多尼·伊拉奥拉表示，在赫尔城对阵利物浦的比赛中，裁判达伦·英格兰在赫尔城扳平比分前“连续犯了很多错误”。" data-title="Referee made &#39;lot of mistakes in a row&#39; - Liverpool angry at Hull goal" data-date="12-27 05:16" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-27 05:16</span>
          <span class="news-item-title">裁判“连续犯了很多错误”——利物浦对赫尔城进球感到不满</span>
          <span class="news-item-title-en">Referee made 'lot of mistakes in a row' - Liverpool angry at Hull goal</span>
          <span class="news-value-point">💡 安多尼·伊拉奥拉表示，在赫尔城对阵利物浦的比赛中，裁判达伦·英格兰在赫尔城扳平比分前“连续犯了很多错误”</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13548674/hull-city-transfers-latest-news-rumours-and-gossip-live-updates-goals-and-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Hull latest: Jakirovic skips press conference due to illness" data-title="Hull latest: Jakirovic skips press conference due to illness" data-date="12-27 05:08" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-27 05:08</span>
          <span class="news-item-title">赫尔城最新消息：雅基罗维奇因病缺席新闻发布会</span>
          <span class="news-item-title-en">Hull latest: Jakirovic skips press conference due to illness</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13025501/liverpool-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Liverpool latest: Carragher fumes at &#39;ridiculous&#39; Hull equaliser" data-title="Liverpool latest: Carragher fumes at &#39;ridiculous&#39; Hull equaliser" data-date="12-27 05:04" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-27 05:04</span>
          <span class="news-item-title">利物浦最新消息：卡拉格对赫尔城“荒谬”的扳平进球感到愤怒</span>
          <span class="news-item-title-en">Liverpool latest: Carragher fumes at 'ridiculous' Hull equaliser</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cm7886yxy2qpo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="英超联赛中，赫尔城与利物浦以 1-1 战平，赛后球员评分如下。" data-title="Ngumoha shines but Isak poor - player ratings for Hull v Liverpool" data-date="12-27 03:34" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-27 03:34</span>
          <span class="news-item-title">恩贡戈闪耀，伊萨克表现不佳——赫尔城对阵利物浦的球员评分</span>
          <span class="news-item-title-en">Ngumoha shines but Isak poor - player ratings for Hull v Liverpool</span>
          <span class="news-value-point">💡 英超联赛中，赫尔城与利物浦以 1-1 战平，赛后球员评分如下</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cw8rrj268mdpo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="埃弗顿在主场输给桑德兰，终场哨响时迎来了嘘声，球队的不胜纪录也延长至七场。大卫·莫耶斯能否扭转乾坤？" data-title="Rooney says Moyes criticism is unfair, but can he survive latest slump?" data-date="12-27 03:22" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-27 03:22</span>
          <span class="news-item-title">鲁尼表示，对莫耶斯的批评不公平，但他能否挺过最近的低谷？</span>
          <span class="news-item-title-en">Rooney says Moyes criticism is unfair, but can he survive latest slump?</span>
          <span class="news-value-point">💡 埃弗顿在主场输给桑德兰，终场哨响时迎来了嘘声，球队的不胜纪录也延长至七场</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.tomshardware.com/software/windows/34-year-old-windows-3-1-source-code-leaks-includes-jokes-about-donald-trumps-old-sex-scandals-bill-gates-and-gabe-newell-at-least-two-coders-have-already-shared-os-build-and-booting-guides" target="_blank" rel="noopener" data-cat="zonghe" data-summary="泄露的 Windows 3.1 源代码中包含有关唐纳德·特朗普、比尔·盖茨、Gaben 和猫王的笑话和八卦。" data-title="34-year-old Windows 3.1 source code leaks, includes jokes about Donald Trump&#39;s old sex scandals, Bill Gates, and Gabe Newell — at least two coders have already shared OS build and booting guides" data-date="12-27 22:35" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-27 22:35</span>
          <span class="news-item-title">34年前的Windows 3.1源代码泄露，其中包含有关唐纳德·特朗普（Donald Trump）旧性丑闻、比尔·盖茨（Bill Gates）和加布·纽维尔（Gabe Newell）的笑话——至少有两名程序员已经分享了操作系统版本和启动指南</span>
          <span class="news-item-title-en">34-year-old Windows 3.1 source code leaks, includes jokes about Donald Trump's old sex scandals, Bill Gates, and Gabe Newell — at least two coders have already shared OS build and booting guides</span>
          <span class="news-value-point">💡 泄露的 Windows 3.1 源代码中包含有关唐纳德·特朗普、比尔·盖茨、Gaben 和猫王的笑话和八卦</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/048/259.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 27 日消息，华为董事、终端 BG CEO 何刚在脱不花主持的《长谈》节目中，谈及了自己心目中华为终端的下一个里程碑。他提到，现有业务里最重要的度量的标准就是手机发货。这两年其实手机由于内存涨价，大家整个市场都在下滑。自己过去的定的目标，就是手机重返一亿台到两亿台（发货）。何刚表示，如果以当时的市场规模来说，两亿可能还是可以的，但是现在由于大家换机周期拉长，加上最近一年的内存涨价，整个空间都在下降，因此这两亿可能是一个虚值，但至少是一亿到二亿之间的一个数。但自己心中还是想挑战两亿这一目标。他还提到，华为之前最高的发货量是在 2019 年，印象里是 2.4 亿台。由于被制裁，发货量又降下来了，但是自己心目中一直有个目标 —— 手机重返两亿台的发货量。何刚认为，这是一个阶段点" data-title="何刚称华为手机目标重返 2 亿台发货量，历史峰值 2019 年曾超 2.4 亿台" data-date="12-27 22:30" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-27 22:30</span>
          <span class="news-item-title">何刚称华为手机目标重返 2 亿台发货量，历史峰值 2019 年曾超 2.4 亿台</span>
          <span class="news-value-point">💡 IT之家 12 月 27 日消息，华为董事、终端 BG CEO 何刚在脱不花主持的《长谈》节目中，谈及了自己心目中华为终端的下一个里程碑</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/048/257.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 27 日消息，据外媒 Tom&#39;s Hardware 报道，一名开发者推出了名为 Dope OS 的项目，将可启动的轻量级 Linux 系统以及经典游戏《毁灭战士》（Doom）打包进了一张普通的图片文件中：平时打开只是一张图片，但只要把扩展名改为 .html 并用浏览器打开，就能直接启动 Linux。该项目目前提供两个版本，分别是 4.1MB 的 PNG 文件和 6.4MB 的动态 GIF 文件，同时还附带一个单独加载《毁灭战士》的 2.9MB 页面。从原理上看，它相当于把一台无需安装的虚拟机装进了浏览器标签页中，与基于现有模拟器 TinyEMU 改造的 LinuxPDF 等项目不同，开发者表示这套虚拟机是由其自行编写的。在浏览器中启动后，Dope OS 会报告自己运行的是" data-title="开发者将可启动 Linux 与《毁灭战士》塞进 4.1MB PNG 图片，改后缀为 .html 即可浏览器运行" data-date="12-27 22:20" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-27 22:20</span>
          <span class="news-item-title">开发者将可启动 Linux 与《毁灭战士》塞进 4.1MB PNG 图片，改后缀为 .html 即可浏览器运行</span>
          <span class="news-value-point">💡 IT之家 12 月 27 日消息，据外媒 Tom's Hardware 报道，一名开发者推出了名为 Dope OS 的项目，将可启动的轻量级 L…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/tech/1059074/yoto-mini-4th-gen-kids-music-player-hands-on" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Yoto Mini是我在生孩子之前就想找个借口试用的设备之一。我的意思是，看看它就知道了。现在，我有一个快三岁的孩子，他非常喜欢音乐。我的儿子一直在使用最新一代的Yoto。" data-title="The latest Yoto Mini is my kid’s favorite (and only) gadget" data-date="12-27 22:00" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-27 22:00</span>
          <span class="news-item-title">最新的Yoto Mini是我孩子的最爱（也是唯一）的小玩意</span>
          <span class="news-item-title-en">The latest Yoto Mini is my kid’s favorite (and only) gadget</span>
          <span class="news-value-point">💡 Yoto Mini是我在生孩子之前就想找个借口试用的设备之一</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-27/10755704.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="总台报道有反馈丨海南省严查海口市南北通物流园违规生产弄虚作假问题" data-title="海南省严查海口市南北通物流园违规生产弄虚作假问题" data-date="12-27 21:51" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-27 21:51</span>
          <span class="news-item-title">海南省严查海口市南北通物流园违规生产弄虚作假问题</span>
          <span class="news-value-point">💡 总台报道有反馈丨海南省严查海口市南北通物流园违规生产弄虚作假问题</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-27/10755702.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="正值供暖季，暖气不够热，找谁？温度不够不交费，行不行？暖气漏水家被泡了，应该谁来赔？一旦遇到这些烦心事，到底应该怎么处理？近日，北京市延庆区人民法院披露了相关案件的审理情况，法官回应了审理这类纠纷主要考量的因素。" data-title="暖气不够热 能少交供暖费吗？法官详解用暖纠纷" data-date="12-27 21:45" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-27 21:45</span>
          <span class="news-item-title">暖气不够热 能少交供暖费吗？法官详解用暖纠纷</span>
          <span class="news-value-point">💡 正值供暖季，暖气不够热，找谁</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/26/science/xlabs-nsf-science-funding.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="X-Labs为极具雄心的想法向研究人员提供大奖。尽管该机构的过往表现不佳，但一些科学家仍对这种打破现状的替代方案表示欢迎。" data-title="The Obscure Federal Program That May Shape the Future of U.S. Science" data-date="12-27 21:25" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-27 21:25</span>
          <span class="news-item-title">可能塑造美国科学未来的鲜为人知的联邦计划</span>
          <span class="news-item-title-en">The Obscure Federal Program That May Shape the Future of U.S. Science</span>
          <span class="news-value-point">💡 X-Labs为极具雄心的想法向研究人员提供大奖</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/drones/ukraine-used-ground-drones-to-save-four-civilians-from-the-front-line-kill-zone-on-christmas-eve-shaky-truce-period-was-used-to-get-people-to-safety" target="_blank" rel="noopener" data-cat="zonghe" data-summary="圣诞夜，乌克兰派出两架地面无人机，从与俄军对峙的前线附近的危险“杀戮区”营救四名平民。" data-title="Ukraine used ground drones to save four civilians from the front-line &#39;kill zone&#39; on Christmas Eve — shaky truce period was used to get people to safety" data-date="12-27 21:12" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-27 21:12</span>
          <span class="news-item-title">乌克兰在平安夜使用地面无人机从前线的“杀戮区”救出了四名平民——利用脆弱的停火期将人们带到安全地带</span>
          <span class="news-item-title-en">Ukraine used ground drones to save four civilians from the front-line 'kill zone' on Christmas Eve — shaky truce period was used to get people to safety</span>
          <span class="news-value-point">💡 圣诞夜，乌克兰派出两架地面无人机，从与俄军对峙的前线附近的危险“杀戮区”营救四名平民</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-27/10755695.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网昆明12月27日电 (时文枝)2026“七彩云南·滇韵流传”中美青年文化交流活动27日在昆明启动。7天时间，来自中美两国的50名青年将走进昆明市、玉溪市及楚雄彝族自治州等地参访，触摸滇韵文化鲜活脉络，感受“七彩云南”的魅力。" data-title="50名中美青年相聚春城 以文化为桥感知“七彩云南”" data-date="12-27 21:05" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-27 21:05</span>
          <span class="news-item-title">50名中美青年相聚春城 以文化为桥感知“七彩云南”</span>
          <span class="news-value-point">💡 中新网昆明12月27日电 (时文枝)2026“七彩云南·滇韵流传”中美青年文化交流活动27日在昆明启动</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-27/10755693.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网舟山12月27日电 (张斌 陈逸麟 刘韶宇)全国首次亚成体中华鲟海洋放归活动27日在浙江舟山朱家尖北岙码头举行，30尾人工繁育亚成体中华鲟被放归海洋。科研团队将开展长期跟踪监测，填补中华鲟海洋生活史研究空白。" data-title="全国首次亚成体中华鲟海洋放归活动在浙江舟山举行" data-date="12-27 21:01" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-27 21:01</span>
          <span class="news-item-title">全国首次亚成体中华鲟海洋放归活动在浙江舟山举行</span>
          <span class="news-value-point">💡 中新网舟山12月27日电 (张斌 陈逸麟 刘韶宇)全国首次亚成体中华鲟海洋放归活动27日在浙江舟山朱家尖北岙码头举行，30尾人工繁育亚成体中华鲟…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/27/us/nancy-guthrie-kidnapped.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="在第一次采访中，安妮·格思里和丈夫谈到了他们对缺乏答案的沮丧，以及对网络暴民对他们的攻击的恐惧。" data-title="‘No End in Sight.’ Nancy Guthrie’s Family Grieves Under a Withering Spotlight." data-date="12-27 21:01" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-27 21:01</span>
          <span class="news-item-title">“看不到尽头。” 南希·格思里的家人在无情的聚光灯下悲痛不已。</span>
          <span class="news-item-title-en">‘No End in Sight.’ Nancy Guthrie’s Family Grieves Under a Withering Spotlight.</span>
          <span class="news-value-point">💡 在第一次采访中，安妮·格思里和丈夫谈到了他们对缺乏答案的沮丧，以及对网络暴民对他们的攻击的恐惧</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-27/10755684.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网昆明12月27日电 (记者 韩帅南)记者12月27日从昆明出入境边防检查站获悉，截至当日17时36分，昆明长水国际机场口岸今年出入境人员突破400万人次，为2020年以来首次突破，同比增长约9.86%。" data-title="云南昆明机场口岸今年出入境人员突破400万人次" data-date="12-27 20:55" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-27 20:55</span>
          <span class="news-item-title">云南昆明机场口岸今年出入境人员突破400万人次</span>
          <span class="news-value-point">💡 中新网昆明12月27日电 (记者 韩帅南)记者12月27日从昆明出入境边防检查站获悉，截至当日17时36分，昆明长水国际机场口岸今年出入境人员突…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-27/10755676.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网福州12月27日电 (叶秋云)2026年福州南平山海协作过福年主题文旅活动27日在福州举行。福州、南平立足闽东北协同发展布局，深化资源共享、线路互联、客源互送，探索“铁路＋文旅”融合创新路径。" data-title="福州南平携手探索“铁路+文旅”新模式" data-date="12-27 20:41" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-27 20:41</span>
          <span class="news-item-title">福州南平携手探索“铁路+文旅”新模式</span>
          <span class="news-value-point">💡 中新网福州12月27日电 (叶秋云)2026年福州南平山海协作过福年主题文旅活动27日在福州举行</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/boxing/news/12040/13627812/oleksandr-usyk-i-just-work-because-i-must-do-it-im-a-ukrainian-guy-i-must-help-my-country-every-time" target="_blank" rel="noopener" data-cat="zonghe" data-summary="体育之神也会变得平凡。自2012年在伦敦奥运会上夺得金牌以来，奥莱克桑德·乌西克在两个重量级中一直独占鳌头。" data-title="Usyk: &#39;I&#39;m a Ukrainian guy. I must help my country, every time&#39;" data-date="12-27 20:10" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-27 20:10</span>
          <span class="news-item-title">乌西克：“我是一名乌克兰人。我必须每次都帮助我的国家。”</span>
          <span class="news-item-title-en">Usyk: 'I'm a Ukrainian guy. I must help my country, every time'</span>
          <span class="news-value-point">💡 体育之神也会变得平凡</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/networking/whistleblower-warns-of-russian-shadow-tanker-plot-to-sabotage-undersea-cables-finland-nato-allies-monitored-ship-until-it-entered-the-atlantic-without-incident" target="_blank" rel="noopener" data-cat="zonghe" data-summary="该海员声称对据称计划发动袭击的俄罗斯影子船只“非常了解”。" data-title="‘Whistleblower’ warns of Russian shadow tanker plot to sabotage undersea cables" data-date="12-27 20:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-27 20:00</span>
          <span class="news-item-title">“举报人”警告俄罗斯影子油轮阴谋破坏海底电缆</span>
          <span class="news-item-title-en">‘Whistleblower’ warns of Russian shadow tanker plot to sabotage undersea cables</span>
          <span class="news-value-point">💡 该海员声称对据称计划发动袭击的俄罗斯影子船只“非常了解”</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-27 22:44（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
