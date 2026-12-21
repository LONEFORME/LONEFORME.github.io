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
      <span>2026-12-21 15:59 抓取更新</span>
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
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×20 · 天空体育×13</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.chinanews.com.cn/gn/2026/12-21/10752382.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京12月21日电 (记者 郭超凯)中国外交部发言人郭嘉昆21日主持例行记者会。" data-title="马来西亚国民阵线宣布不再支持现任团结政府  中方回应" data-date="12-21 15:55" data-source="中国新闻网">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
        <span class="hero-featured-date">🕒 12-21 15:55</span>
      </div>
      <h2 class="hero-featured-title">马来西亚国民阵线宣布不再支持现任团结政府  中方回应</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.chinanews.com.cn/gn/2026/12-21/10752381.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="中新网北京12月21日电 (记者 郭超凯 谢雁冰)中国外交部发言人郭嘉昆21日主持例行记者会。" data-title="外交部：中方提名陈杰担任世界人工智能合作组织首任秘书长 得到广泛支持" data-date="12-21 15:53" data-source="中国新闻网">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
      </div>
      <p class="hero-sub-title">外交部：中方提名陈杰担任世界人工智能合作组织首任秘书长 得到广泛支持</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/football/live-blog/11661/12476234/transfer-centre-live-football-transfer-news-updates-and-rumours" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Transfer Centre LIVE! Gary Neville on why Man Utd need &#39;three defenders&#39;" data-title="Transfer Centre LIVE! Gary Neville on why Man Utd need &#39;three defenders&#39;" data-date="12-21 14:00" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">转会中心直播！加里·内维尔谈曼联为何需要“三名后卫”</p>
    </a>
    <a class="hero-sub-card" href="https://www.ithome.com/1/045/108.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 21 日消息，七彩虹 (Colorful) 现已在电商平台上架 N6 Se 鼠标。其搭载原相 PAW3311 光学传感器，采用 124.2 × 63.72 × 39.45 (mm) 的中尺寸对称模具，质量 55g，预售到手价为 79 元。IT之家了解到，N6 Se 基于汉天下 (HunterSun) 主控，支持三模连接，搭配腾飞 20M 主键微动、腾飞 1M 滚轮编码器，底部覆盖大面积 PTFE 脚贴。其内置 500mAh 电池，可满足 10 天日常高频使用需求。七彩虹还为其开发了 web 驱动程序。京东七彩虹 N6 Se 鼠标 79 元直达链接" data-title="七彩虹 N6 Se 中尺寸对称三模鼠标上架：PAW3311，55g，预售到手价 79 元" data-date="12-21 15:33" data-source="IT之家">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-cn">🇨🇳 IT之家</span>
      </div>
      <p class="hero-sub-title">七彩虹 N6 Se 中尺寸对称三模鼠标上架：PAW3311，55g，预售到手价 79 元</p>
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
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-21/10752382.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京12月21日电 (记者 郭超凯)中国外交部发言人郭嘉昆21日主持例行记者会。" data-title="马来西亚国民阵线宣布不再支持现任团结政府  中方回应" data-date="12-21 15:55" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-21 15:55</span>
          <span class="news-item-title">马来西亚国民阵线宣布不再支持现任团结政府  中方回应</span>
          <span class="news-value-point">💡 中新网北京12月21日电 (记者 郭超凯)中国外交部发言人郭嘉昆21日主持例行记者会</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-21/10752379.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京12月21日电 (记者 郭超凯)中国外交部发言人郭嘉昆21日主持例行记者会。" data-title="美国对古巴制裁涉及中国公司 中方：美方应立即停止干扰破坏中古正常合作" data-date="12-21 15:50" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-21 15:50</span>
          <span class="news-item-title">美国对古巴制裁涉及中国公司 中方：美方应立即停止干扰破坏中古正常合作</span>
          <span class="news-value-point">💡 中新网北京12月21日电 (记者 郭超凯)中国外交部发言人郭嘉昆21日主持例行记者会</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-21/10752355.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="｜联播+｜12月17日至18日，中央农村工作会议在北京召开。习近平总书记对做好“三农”工作作出重要指示。" data-title="联播+｜重农 爱农 强农：做好“三农”工作的根本遵循" data-date="12-21 15:44" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-21 15:44</span>
          <span class="news-item-title">联播+｜重农 爱农 强农：做好“三农”工作的根本遵循</span>
          <span class="news-value-point">💡 ｜联播+｜12月17日至18日，中央农村工作会议在北京召开</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-21/10752374.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京12月21日电 (记者 郭超凯)中国外交部发言人郭嘉昆21日主持例行记者会。" data-title="日本2027防卫省预算规模创新高 中方：国际社会应共同遏制日本“再军事化”" data-date="12-21 15:40" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-21 15:40</span>
          <span class="news-item-title">日本2027防卫省预算规模创新高 中方：国际社会应共同遏制日本“再军事化”</span>
          <span class="news-value-point">💡 中新网北京12月21日电 (记者 郭超凯)中国外交部发言人郭嘉昆21日主持例行记者会</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/045/065.htm" target="_blank" rel="noopener" data-cat="shizheng" data-summary="IT之家 12 月 21 日消息，据央视新闻今日报道，海军辽宁舰编队 12 月 21 日圆满完成远海实战化训练，顺利返回山东青岛母港。2 个多月的训练中，编队坚持立足复杂条件实战实训、拿敌练兵，圆满完成 30 项既定演练科目，创造长周期海上部署纪录，航母编队远海持续作战、广域机动、远海保障能力实现新跃升。出航以来，辽宁舰编队聚焦体系练兵，全程不靠港，多次转战南海、苏禄海、苏拉威西海、西太平洋等海域，在实战背景下持续开展制空防空、对海突击等体系攻防演练，与远海战巡兵力临机协同进行联合火力打击、空海体系对抗、实际使用武器、远海综合救援等训练，最大限度检验提升航母编队体系作战能力。面对复杂严峻的海上态势，编队因情因势精准指挥控制，严密构建海空立体侦察预警体系，驱护舰依令而动、抢占有利阵位，战机迅速" data-title="海军辽宁舰编队完成远海实战化训练，创造长周期海上部署纪录" data-date="12-21 15:16" data-source="IT之家">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-21 15:16</span>
          <span class="news-item-title">海军辽宁舰编队完成远海实战化训练，创造长周期海上部署纪录</span>
          <span class="news-value-point">💡 IT之家 12 月 21 日消息，据央视新闻今日报道，海军辽宁舰编队 12 月 21 日圆满完成远海实战化训练，顺利返回山东青岛母港</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-21/10752357.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月21日电 综合美媒20日报道，美国纽约皇后区一医院证实，该医院一名医生因涉嫌在未经授权的项目中，向数十名孕妇(其中大多为黑人女性)开具可能存在风险的药物，且未征得患者知情同意，现已被解雇。" data-title="美国纽约一医院被曝给46名孕妇开风险药物：未经患者同意，涉事医生遭解雇" data-date="12-21 15:04" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-21 15:04</span>
          <span class="news-item-title">美国纽约一医院被曝给46名孕妇开风险药物：未经患者同意，涉事医生遭解雇</span>
          <span class="news-value-point">💡 中新网12月21日电 综合美媒20日报道，美国纽约皇后区一医院证实，该医院一名医生因涉嫌在未经授权的项目中，向数十名孕妇(其中大多为黑人女性)开…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-21/10752305.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社马尼拉12月21日电 (记者 周璟)据菲律宾媒体报道，菲总统马科斯21日提名参议员维森特·索托担任副总统，以填补该职位空缺。" data-title="菲律宾总统马科斯提名参议员索托担任副总统" data-date="12-21 13:33" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-21 13:33</span>
          <span class="news-item-title">菲律宾总统马科斯提名参议员索托担任副总统</span>
          <span class="news-value-point">💡 中新社马尼拉12月21日电 (记者 周璟)据菲律宾媒体报道，菲总统马科斯21日提名参议员维森特·索托担任副总统，以填补该职位空缺</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/21/world/europe/with-a-questionnaire-trump-administration-pressures-eu-on-migration.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="在《纽约时报》查阅的一份文件中，美国大使馆要求欧盟解释其如何打击移民。" data-title="Trump Administration Pressures E.U. on Migration With Questionnaire" data-date="12-21 13:01" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-21 13:01</span>
          <span class="news-item-title">特朗普政府通过问卷向欧盟施压，要求其解决移民问题</span>
          <span class="news-item-title-en">Trump Administration Pressures E.U. on Migration With Questionnaire</span>
          <span class="news-value-point">💡 在《纽约时报》查阅的一份文件中，美国大使馆要求欧盟解释其如何打击移民</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-21/10752304.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月21日电 据路透社报道，当地时间21日，菲律宾总统马科斯提名参议员维森特·索托担任副总统。" data-title="外媒：菲律宾总统马科斯提名参议员索托担任副总统" data-date="12-21 12:27" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-21 12:27</span>
          <span class="news-item-title">外媒：菲律宾总统马科斯提名参议员索托担任副总统</span>
          <span class="news-value-point">💡 中新网12月21日电 据路透社报道，当地时间21日，菲律宾总统马科斯提名参议员维森特·索托担任副总统</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-21/10752300.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月21日电 近日，日本政府通过内阁决议确定新版“安保三文件”，持续引发日本社会的强烈担忧和反对。多家日本媒体指出，高市政府此举让和平与民生走向崩溃，加剧地区局势紧张，最终危及日本自身。" data-title="日本扩军备武引担忧：和平与民生走向崩溃的“亡国之路”" data-date="12-21 12:07" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-21 12:07</span>
          <span class="news-item-title">日本扩军备武引担忧：和平与民生走向崩溃的“亡国之路”</span>
          <span class="news-value-point">💡 中新网12月21日电 近日，日本政府通过内阁决议确定新版“安保三文件”，持续引发日本社会的强烈担忧和反对</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-21/10752252.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="新版“安保三文件”引发日本多方强烈批评和抗议——" data-title="日本正抛弃和平国家理念，滑向军事扩张路线”" data-date="12-21 10:54" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-21 10:54</span>
          <span class="news-item-title">日本正抛弃和平国家理念，滑向军事扩张路线”</span>
          <span class="news-value-point">💡 新版“安保三文件”引发日本多方强烈批评和抗议——</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-21/10752231.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京12月21日电 波哥大消息：哥伦比亚中西部里萨拉尔达省金恰市当地时间20日发生一起武装袭击事件，已造成8人死亡，其中包括2名未成年人。" data-title="哥伦比亚中西部发生武装袭击已致8人死亡 包括2名未成年人" data-date="12-21 10:36" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-21 10:36</span>
          <span class="news-item-title">哥伦比亚中西部发生武装袭击已致8人死亡 包括2名未成年人</span>
          <span class="news-value-point">💡 中新网北京12月21日电 波哥大消息：哥伦比亚中西部里萨拉尔达省金恰市当地时间20日发生一起武装袭击事件，已造成8人死亡，其中包括2名未成年人</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-21/10752228.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月21日电 贝鲁特消息：当地时间12月20日，数万名真主党支持者在黎首都贝鲁特市中心举行集会，抗议黎政府将一起爆炸物运输案移交司法委员会审理。集会期间发生枪击事件，造成1人死亡，另有多人受伤。" data-title="黎真主党支持者集会抗议政府 其间发生枪击致1死多人伤" data-date="12-21 10:35" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-21 10:35</span>
          <span class="news-item-title">黎真主党支持者集会抗议政府 其间发生枪击致1死多人伤</span>
          <span class="news-value-point">💡 中新社北京12月21日电 贝鲁特消息：当地时间12月20日，数万名真主党支持者在黎首都贝鲁特市中心举行集会，抗议黎政府将一起爆炸物运输案移交司法…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/20/us/politics/federal-election-commission-senate-confirm-nominees.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="参议院批准了两名新的联邦选举委员会成员，使该机构在停滞近20个月后得以恢复工作。但该机构仍可能面临僵局。" data-title="After Long Standstill, Federal Election Commission Can Resume Its Work" data-date="12-21 10:32" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-21 10:32</span>
          <span class="news-item-title">经过长时间的停滞，联邦选举委员会可以恢复工作</span>
          <span class="news-item-title-en">After Long Standstill, Federal Election Commission Can Resume Its Work</span>
          <span class="news-value-point">💡 参议院批准了两名新的联邦选举委员会成员，使该机构在停滞近20个月后得以恢复工作</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/20/us/trump-immigration-economy.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="包括白宫幕僚长史蒂芬·米勒（Stephen Miller）在内的多名官员对一条新闻欢欣鼓舞，该新闻称，由于近期对移民的严厉打击，离开美国的人数多于抵达美国的人数。" data-title="Trump Officials Celebrate Immigrant Exodus With an Eye Toward Accelerating It" data-date="12-21 09:10" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-21 09:10</span>
          <span class="news-item-title">特朗普政府官员庆祝移民外流，并希望加快这一进程</span>
          <span class="news-item-title-en">Trump Officials Celebrate Immigrant Exodus With an Eye Toward Accelerating It</span>
          <span class="news-value-point">💡 包括白宫幕僚长史蒂芬·米勒（Stephen Miller）在内的多名官员对一条新闻欢欣鼓舞，该新闻称，由于近期对移民的严厉打击，离开美国的人数多…</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-21/10752381.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="中新网北京12月21日电 (记者 郭超凯 谢雁冰)中国外交部发言人郭嘉昆21日主持例行记者会。" data-title="外交部：中方提名陈杰担任世界人工智能合作组织首任秘书长 得到广泛支持" data-date="12-21 15:53" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-21 15:53</span>
          <span class="news-item-title">外交部：中方提名陈杰担任世界人工智能合作组织首任秘书长 得到广泛支持</span>
          <span class="news-value-point">💡 中新网北京12月21日电 (记者 郭超凯 谢雁冰)中国外交部发言人郭嘉昆21日主持例行记者会</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-21/10752377.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="中新网北京12月21日电 (记者 郭超凯)中国外交部发言人郭嘉昆21日主持例行记者会。" data-title="美参议院通过AI芯片出口管制法案 中方：敦促美方尊重市场经济规律" data-date="12-21 15:45" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-21 15:45</span>
          <span class="news-item-title">美参议院通过AI芯片出口管制法案 中方：敦促美方尊重市场经济规律</span>
          <span class="news-value-point">💡 中新网北京12月21日电 (记者 郭超凯)中国外交部发言人郭嘉昆21日主持例行记者会</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/c6744j0029n3o/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="keji" data-summary="随着生成式人工智能在撰写文章和完成作业方面的能力愈来愈强，大学不得不重新思考如何评核学生。" data-title="在人工智能时代，还能公平地评核学生吗？" data-date="12-21 12:49" data-source="BBC">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-21 12:49</span>
          <span class="news-item-title">在人工智能时代，还能公平地评核学生吗？</span>
          <span class="news-value-point">💡 随着生成式人工智能在撰写文章和完成作业方面的能力愈来愈强，大学不得不重新思考如何评核学生</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-21/10752265.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="中新网雅加达12月21日电(李志全 魏之强)当地时间18日，第四届“万信达”印尼—中国青年论坛在雅加达伊斯蒂克拉尔清真寺“中国空间”举行。论坛以“聚力媒体转型，共议发展路径”为主题，中印尼媒体界人士围绕媒体数字化转型、人工智能应用及两国媒体合作等议题展开交流。" data-title="第四届印尼" data-date="12-21 12:16" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-21 12:16</span>
          <span class="news-item-title">第四届印尼</span>
          <span class="news-value-point">💡 中新网雅加达12月21日电(李志全 魏之强)当地时间18日，第四届“万信达”印尼—中国青年论坛在雅加达伊斯蒂克拉尔清真寺“中国空间”举行</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/ai-artificial-intelligence/1060034/openai-eim1-ai-safety-incident-goal-drift" target="_blank" rel="noopener" data-cat="keji" data-summary="在OpenAI的一个项目黑进了Hugging Face和其他公司之后，该公司对测试人工智能模型的安全控制进行了全面整改。几个月后，该公司于周日晚间表示，另一个实验性内部模型EIM1“配置有误”，并且“已经开始" data-title="OpenAI says an experimental AI model unexpectedly trained a ‘daughter’ and wrote poetry" data-date="12-21 10:03" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-21 10:03</span>
          <span class="news-item-title">OpenAI 表示，一款实验性人工智能模型意外地“培养”了一位“女儿”，并写下了诗歌。</span>
          <span class="news-item-title-en">OpenAI says an experimental AI model unexpectedly trained a ‘daughter’ and wrote poetry</span>
          <span class="news-value-point">💡 在OpenAI的一个项目黑进了Hugging Face和其他公司之后，该公司对测试人工智能模型的安全控制进行了全面整改</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/20/timothee-chalamet-closes-snl-with-a-plea-for-ai-guardrails/" target="_blank" rel="noopener" data-cat="keji" data-summary="蒂莫西·查拉梅（Timothée Chalamet）在第四次主持《周六夜现场》（Saturday Night Live）时，以一句脏话和一个对人工智能行业的呼吁结束了节目。" data-title="Timothée Chalamet closes SNL with a plea for AI guardrails" data-date="12-21 01:26" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-21 01:26</span>
          <span class="news-item-title">蒂莫西·查拉梅在《周六夜现场》的结尾呼吁建立人工智能防护机制</span>
          <span class="news-item-title-en">Timothée Chalamet closes SNL with a plea for AI guardrails</span>
          <span class="news-value-point">💡 蒂莫西·查拉梅（Timothée Chalamet）在第四次主持《周六夜现场》（Saturday Night Live）时，以一句脏话和一个对人…</span>
        </a>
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
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/12476234/transfer-centre-live-football-transfer-news-updates-and-rumours" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Transfer Centre LIVE! Gary Neville on why Man Utd need &#39;three defenders&#39;" data-title="Transfer Centre LIVE! Gary Neville on why Man Utd need &#39;three defenders&#39;" data-date="12-21 14:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-21 14:00</span>
          <span class="news-item-title">转会中心直播！加里·内维尔谈曼联为何需要“三名后卫”</span>
          <span class="news-item-title-en">Transfer Centre LIVE! Gary Neville on why Man Utd need 'three defenders'</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13626330/transfer-news-federico-chiesa-to-leave-liverpool-in-january-as-spurs-outcast-richarlison-nears-move-to-turkey-paper-talk" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="周一报纸的热门报道和转移谣言..." data-title="Papers: Chiesa to leave Liverpool, Richarlison set for Turkey switch" data-date="12-21 06:45" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-21 06:45</span>
          <span class="news-item-title">报纸：基耶萨将离开利物浦，理查利森即将转会土耳其</span>
          <span class="news-item-title-en">Papers: Chiesa to leave Liverpool, Richarlison set for Turkey switch</span>
          <span class="news-value-point">💡 周一报纸的热门报道和转移谣言...</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/videos/cqn7088ev33eo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="诺丁汉森林在主场以 2-1 战胜埃弗顿，利亚姆·德拉普（Liam Delap）破门得分，帮助球队将与英超降级区的分差拉大到 5 分。" data-title="Forest withstand nervy finish to earn win over Everton" data-date="12-21 04:30" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-21 04:30</span>
          <span class="news-item-title">诺丁汉森林在紧张的终场时刻顶住压力，战胜埃弗顿</span>
          <span class="news-item-title-en">Forest withstand nervy finish to earn win over Everton</span>
          <span class="news-value-point">💡 诺丁汉森林在主场以 2-1 战胜埃弗顿，利亚姆·德拉普（Liam Delap）破门得分，帮助球队将与英超降级区的分差拉大到 5 分</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13279317/ipswich-transfers-latest-news-rumours-and-gossip-live-updates-goals-and-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Ipswich latest: Three candidates in running for manager&#39;s job" data-title="Ipswich latest: Three candidates in running for manager&#39;s job" data-date="12-21 04:09" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-21 04:09</span>
          <span class="news-item-title">伊普斯维奇最新消息：三名候选人竞选主教练职位</span>
          <span class="news-item-title-en">Ipswich latest: Three candidates in running for manager's job</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13279317/ipswich-transfers-latest-news-rumours-and-gossip-live-updates-goals-and-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Ipswich latest: Three candidates in running for manager&#39;s job" data-title="Ipswich latest: Three candidates in running for manager&#39;s job" data-date="12-21 04:09" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-21 04:09</span>
          <span class="news-item-title">伊普斯维奇最新消息：三名候选人竞选主教练职位</span>
          <span class="news-item-title-en">Ipswich latest: Three candidates in running for manager's job</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/videos/cxr5g11e830do?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="卫冕冠军阿森纳以 3-2 战胜曼联，重新夺回英超榜首的六分领先优势，让毛里西奥·波切蒂诺的球队在圣诞节时排名垫底。" data-title="Arsenal edge five-goal contest to leave Man Utd bottom at Christmas" data-date="12-21 04:03" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-21 04:03</span>
          <span class="news-item-title">阿森纳在五球大战中险胜，让曼联在圣诞节时垫底</span>
          <span class="news-item-title-en">Arsenal edge five-goal contest to leave Man Utd bottom at Christmas</span>
          <span class="news-value-point">💡 卫冕冠军阿森纳以 3-2 战胜曼联，重新夺回英超榜首的六分领先优势，让毛里西奥·波切蒂诺的球队在圣诞节时排名垫底</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/videos/cr4gn88p23xno?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="凯文·丹索在比赛后期戏剧性地扳平比分，帮助桑德兰在落后两球的情况下奋起反击，在光明球场与英超保级对手水晶宫的比赛中赢得关键一分。" data-title="Palace squander two-goal lead as Sunderland leave it late to earn point" data-date="12-21 04:03" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-21 04:03</span>
          <span class="news-item-title">水晶宫痛失两球领先优势，桑德兰在比赛尾声扳平比分</span>
          <span class="news-item-title-en">Palace squander two-goal lead as Sunderland leave it late to earn point</span>
          <span class="news-value-point">💡 凯文·丹索在比赛后期戏剧性地扳平比分，帮助桑德兰在落后两球的情况下奋起反击，在光明球场与英超保级对手水晶宫的比赛中赢得关键一分</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/videos/c9rkkm27rn2po?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="迭戈·戈麦斯的梅开二度帮助布莱顿以 4-0 大胜，让法比安·许策尔的球队在圣诞节时位列英超积分榜第三，而加里·奥尼尔在伊普斯维奇城的执教生涯则因球队十场不胜而宣告结束。" data-title="Brighton dismantle Ipswich to bring O&#39;Neil&#39;s reign to an end" data-date="12-21 04:02" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-21 04:02</span>
          <span class="news-item-title">布莱顿大胜伊普斯维奇，结束了奥尼尔的执教生涯</span>
          <span class="news-item-title-en">Brighton dismantle Ipswich to bring O'Neil's reign to an end</span>
          <span class="news-value-point">💡 迭戈·戈麦斯的梅开二度帮助布莱顿以 4-0 大胜，让法比安·许策尔的球队在圣诞节时位列英超积分榜第三，而加里·奥尼尔在伊普斯维奇城的执教生涯则因…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13626285/arsenal-3-2-man-utd-mauricio-pochettino-says-being-in-bottom-three-at-christmas-a-disaster-as-mikel-arteta-fumes-at-penalty" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="毛里西奥·波切蒂诺表示，曼联排名倒数三名是一场“灾难”，更不用说排名第20名了，因为他的球队在圣诞节当天面临着排名英超联赛积分榜垫底的尴尬局面。" data-title="Poch says &#39;bottom three a disaster&#39; as Arteta fumes at Man Utd penalty" data-date="12-21 03:49" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-21 03:49</span>
          <span class="news-item-title">波切蒂诺表示“垫底三名球队是一场灾难”，阿尔特塔对曼联的点球判罚感到愤怒</span>
          <span class="news-item-title-en">Poch says 'bottom three a disaster' as Arteta fumes at Man Utd penalty</span>
          <span class="news-value-point">💡 毛里西奥·波切蒂诺表示，曼联排名倒数三名是一场“灾难”，更不用说排名第20名了，因为他的球队在圣诞节当天面临着排名英超联赛积分榜垫底的尴尬局面</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13626285/arsenal-3-2-man-utd-mauricio-pochettino-says-being-in-bottom-three-at-christmas-a-disaster-as-mikel-arteta-fumes-at-penalty" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="毛里西奥·波切蒂诺表示，曼联排名倒数三名是一场“灾难”，更不用说排名第20名了，因为他的球队在圣诞节当天面临着排名英超联赛积分榜垫底的尴尬局面。" data-title="Poch says &#39;bottom three a disaster&#39; as Arteta fumes at Man Utd penalty" data-date="12-21 03:49" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-21 03:49</span>
          <span class="news-item-title">波切蒂诺表示“垫底三名球队是一场灾难”，阿尔特塔对曼联的点球判罚感到愤怒</span>
          <span class="news-item-title-en">Poch says 'bottom three a disaster' as Arteta fumes at Man Utd penalty</span>
          <span class="news-value-point">💡 毛里西奥·波切蒂诺表示，曼联排名倒数三名是一场“灾难”，更不用说排名第20名了，因为他的球队在圣诞节当天面临着排名英超联赛积分榜垫底的尴尬局面</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025486/arsenal-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Stale, lacking control and disrespectful - what pundits said about Arsenal win" data-title="Stale, lacking control and disrespectful - what pundits said about Arsenal win" data-date="12-21 03:08" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-21 03:08</span>
          <span class="news-item-title">乏善可陈、缺乏控制力、不尊重对手——专家们对阿森纳的胜利有何评价</span>
          <span class="news-item-title-en">Stale, lacking control and disrespectful - what pundits said about Arsenal win</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13626270/bruno-fernandes-insists-relegation-wont-happen-to-man-utd-despite-club-being-bottom-of-table-at-christmas" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="布鲁诺·费尔南德斯坚称，尽管曼联在圣诞节时排名英超联赛积分榜垫底，但本赛季不会降级。" data-title="Fernandes says relegation &#39;won&#39;t happen&#39; to Man Utd" data-date="12-21 03:03" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-21 03:03</span>
          <span class="news-item-title">费尔南德斯表示，曼联“不会”降级</span>
          <span class="news-item-title-en">Fernandes says relegation 'won't happen' to Man Utd</span>
          <span class="news-value-point">💡 布鲁诺·费尔南德斯坚称，尽管曼联在圣诞节时排名英超联赛积分榜垫底，但本赛季不会降级</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025492/man-utd-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Man Utd bottom at Christmas - all the key relegation stats" data-title="Man Utd bottom at Christmas - all the key relegation stats" data-date="12-21 02:50" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-21 02:50</span>
          <span class="news-item-title">曼联在圣诞节排名垫底——所有关键的保级统计数据</span>
          <span class="news-item-title-en">Man Utd bottom at Christmas - all the key relegation stats</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13279298/crystal-palace-transfers-latest-news-rumours-and-gossip-live-updates-goals-and-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Palace latest: Frank says Sunderland draw tough to take" data-title="Palace latest: Frank says Sunderland draw tough to take" data-date="12-21 02:45" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-21 02:45</span>
          <span class="news-item-title">水晶宫最新消息：弗兰克表示桑德兰的平局令人难以接受</span>
          <span class="news-item-title-en">Palace latest: Frank says Sunderland draw tough to take</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/arsenal-vs-manchester-united/report/559594" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="阿森纳在酋酋球场以3-2战胜曼联，使曼联自1936年以来首次在圣诞节时排名垫底。" data-title="Arsenal edge thriller to leave Man Utd bottom at Christmas" data-date="12-21 02:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-21 02:30</span>
          <span class="news-item-title">阿森纳险胜，让曼联在圣诞节时垫底</span>
          <span class="news-item-title-en">Arsenal edge thriller to leave Man Utd bottom at Christmas</span>
          <span class="news-value-point">💡 阿森纳在酋酋球场以3-2战胜曼联，使曼联自1936年以来首次在圣诞节时排名垫底</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.ithome.com/1/045/108.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 21 日消息，七彩虹 (Colorful) 现已在电商平台上架 N6 Se 鼠标。其搭载原相 PAW3311 光学传感器，采用 124.2 × 63.72 × 39.45 (mm) 的中尺寸对称模具，质量 55g，预售到手价为 79 元。IT之家了解到，N6 Se 基于汉天下 (HunterSun) 主控，支持三模连接，搭配腾飞 20M 主键微动、腾飞 1M 滚轮编码器，底部覆盖大面积 PTFE 脚贴。其内置 500mAh 电池，可满足 10 天日常高频使用需求。七彩虹还为其开发了 web 驱动程序。京东七彩虹 N6 Se 鼠标 79 元直达链接" data-title="七彩虹 N6 Se 中尺寸对称三模鼠标上架：PAW3311，55g，预售到手价 79 元" data-date="12-21 15:33" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-21 15:33</span>
          <span class="news-item-title">七彩虹 N6 Se 中尺寸对称三模鼠标上架：PAW3311，55g，预售到手价 79 元</span>
          <span class="news-value-point">💡 IT之家 12 月 21 日消息，七彩虹 (Colorful) 现已在电商平台上架 N6 Se 鼠标</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/045/103.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 21 日消息，12 月 21 日，信息通信行业反诈中心发布消息，近期，以“导师带赚”“高赔率投注”“彩票跟单”为幌子诱导用户下载网络博彩类高风险 App 的案件频发，相关高风险 App 清单如下：序号App版本Md51欢乐游戏1.00e7aa1f774f59313b6afc80c9bfda762福利彩.1.07960b0c1466cd5c2115bef0f1267dd103365pay1.4.2c88f-ceb94e9d4d15971cf85a590b0b634面她1.0946667b4a66a2027817f7188ce7a89c85美高梅 454.com6.0.18bef10bfdb489d93c48e28bb005107a306沧海麻将3.0211dc2a4f41d" data-title="以“导师带赚”等为幌子诱导下载，一批网络博彩类高风险 App 被曝光" data-date="12-21 15:32" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-21 15:32</span>
          <span class="news-item-title">以“导师带赚”等为幌子诱导下载，一批网络博彩类高风险 App 被曝光</span>
          <span class="news-value-point">💡 IT之家 12 月 21 日消息，12 月 21 日，信息通信行业反诈中心发布消息，近期，以“导师带赚”“高赔率投注”“彩票跟单”为幌子诱导用户…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/045/102.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 21 日消息，华为终端云服务今日宣布，小艺 Work Beta 上线鸿蒙智能手表，支持抬腕工作任务自动跑起来、多设备任务同步、办公接力，任务状态也能实时推送。支持机型如下：HUAWEI WATCH 5 系列HUAWEI WATCH 6 系列HUAWEI WATCH Ultimate 2 非凡探索据IT之家此前报道，今年 9 月，华为宣布小艺 Work 开启内测。该服务定位为面向日常办公、代码开发和创意创作的 AI 工作助理，支持鸿蒙手机、平板和电脑。该服务支持手机、平板与电脑跨端协同，用户可通过移动设备远程下发任务、查看进度并验收结果。今年 11 月，小艺 AI 订阅服务正式上线，支持多场景高阶 AI 能力，开通即享 50GB 起云空间。此前分散在“小艺 Work”等产品" data-title="华为鸿蒙智能手表小艺 Work 官宣上线：工作自动跑起来，支持任务实时推送" data-date="12-21 15:31" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-21 15:31</span>
          <span class="news-item-title">华为鸿蒙智能手表小艺 Work 官宣上线：工作自动跑起来，支持任务实时推送</span>
          <span class="news-value-point">💡 IT之家 12 月 21 日消息，华为终端云服务今日宣布，小艺 Work Beta 上线鸿蒙智能手表，支持抬腕工作任务自动跑起来、多设备任务同步…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/045/099.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 21 日消息，飞利浦最近在海外市场推出了 A18 4G 手机，该产品定位入门级，搭载八核心处理器及 6.56 英寸 LCD 水滴屏，硬件参数较为复古。IT之家了解到，这款手机采用 6.56 英寸水滴屏，面板为 IPS LCD，分辨率仅为 540*1210，像素密度只有 201 PPI。硬件方面，该手机采用 2019 年的紫光展锐虎贲 T610 处理器，由两颗 1.8GHz Cortex-A75 大核和六颗 1.6GHz Cortex-A55 小核组成，配备 3GB 内存、64GB 存储空间，支持通过 microSD 卡扩容。此外，该手机配备 1300 万像素后摄、500 万像素前摄，机身厚度约为 8.75 毫米，后摄模组的设计似曾相识。外围配置方面，该机带有 5000mA" data-title="复古配置：飞利浦推出 A18 4G 手机，6.56 英寸 540P LCD 水滴屏、紫光展锐虎贲 T610 处理器" data-date="12-21 15:31" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-21 15:31</span>
          <span class="news-item-title">复古配置：飞利浦推出 A18 4G 手机，6.56 英寸 540P LCD 水滴屏、紫光展锐虎贲 T610 处理器</span>
          <span class="news-value-point">💡 IT之家 12 月 21 日消息，飞利浦最近在海外市场推出了 A18 4G 手机，该产品定位入门级，搭载八核心处理器及 6.56 英寸 LCD …</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/045/091.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 21 日消息，国际数据公司（IDC）最新《全球智能眼镜市场季度跟踪报告》显示，2026 年第三季度，全球智能眼镜出货 408.5 万台，同比下滑 7.9%；中国市场出货 48.3 万台，同比下滑 22.4%。IDC 认为，这轮下滑的本质是品类结构的加速调整：音频眼镜主力机型进入生命周期末期，头显继续收缩，而音频拍摄眼镜与 AR / ER 眼镜的增量尚不足以完全对冲其他品类的下滑。IT之家获悉，与此同时，1000 元以下产品销量占比从 39.3% 降至 24.6%，3000 元以上产品占比从 13.0% 升至 25.7%，价格带重心明显上移。IDC 最新数据显示，2026 年第三季度全球智能眼镜市场出货量达到 408.5 万台，同比下滑 7.9%。其中，轻量级智能眼镜出货（" data-title="IDC：2026 年第三季度全球智能眼镜出货 408.5 万台同比下滑 7.9%，中国市场同比降 22.4%" data-date="12-21 15:29" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-21 15:29</span>
          <span class="news-item-title">IDC：2026 年第三季度全球智能眼镜出货 408.5 万台同比下滑 7.9%，中国市场同比降 22.4%</span>
          <span class="news-value-point">💡 IT之家 12 月 21 日消息，国际数据公司（IDC）最新《全球智能眼镜市场季度跟踪报告》显示，2026 年第三季度，全球智能眼镜出货 408…</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/crz99w1e0qpgo/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zonghe" data-summary="专家告诉BBC，金正恩翻新住所的时间和方式“不寻常”。" data-title="朝鲜领导人金正恩翻新住所意味了什么？" data-date="12-21 15:14" data-source="BBC">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-21 15:14</span>
          <span class="news-item-title">朝鲜领导人金正恩翻新住所意味了什么？</span>
          <span class="news-value-point">💡 专家告诉BBC，金正恩翻新住所的时间和方式“不寻常”</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-21/10752346.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网12月21日电 据信息通信行业反诈中心微信公众号消息，近期，以“导师带赚”“高赔率投注”“彩票跟单”为幌子诱导用户下载网络博彩类高风险App的案件频发，相关高风险App清单如下：" data-title="以“导师带赚”等为幌子诱导下载 一批高风险App被曝光" data-date="12-21 14:33" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-21 14:33</span>
          <span class="news-item-title">以“导师带赚”等为幌子诱导下载 一批高风险App被曝光</span>
          <span class="news-value-point">💡 中新网12月21日电 据信息通信行业反诈中心微信公众号消息，近期，以“导师带赚”“高赔率投注”“彩票跟单”为幌子诱导用户下载网络博彩类高风险Ap…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/21/arts/music/frankie-valli-dead.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="他横跨三个八度的音域和令人难忘的海豚音是该乐队取得巨大成功的基石。他享年92岁。" data-title="Frankie Valli, Sky-High Voice of the Four Seasons, Has Died" data-date="12-21 14:31" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-21 14:31</span>
          <span class="news-item-title">“四季乐队”的高亢嗓音弗兰基·瓦利去世</span>
          <span class="news-item-title-en">Frankie Valli, Sky-High Voice of the Four Seasons, Has Died</span>
          <span class="news-value-point">💡 他横跨三个八度的音域和令人难忘的海豚音是该乐队取得巨大成功的基石</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-21/10752343.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网银川12月21日电 (记者 李佩珊)记者21日从银川市委生态文明建设领导小组办公室获悉，受不利气象条件影响，银川市于2026年12月21日10时正式启动重污染天气黄色预警(Ⅲ级)响应。" data-title="银川启动重污染天气黄色Ⅲ级预警 多举措应对污染过程" data-date="12-21 14:30" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-21 14:30</span>
          <span class="news-item-title">银川启动重污染天气黄色Ⅲ级预警 多举措应对污染过程</span>
          <span class="news-value-point">💡 中新网银川12月21日电 (记者 李佩珊)记者21日从银川市委生态文明建设领导小组办公室获悉，受不利气象条件影响，银川市于2026年12月21日…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-21/10752331.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网南通12月21日电 题：“有服务”还得“优服务” 江苏建强残疾人之家丰富综合服务供给" data-title="“有服务”还得“优服务” 江苏建强残疾人之家丰富综合服务供给" data-date="12-21 14:25" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-21 14:25</span>
          <span class="news-item-title">“有服务”还得“优服务” 江苏建强残疾人之家丰富综合服务供给</span>
          <span class="news-value-point">💡 中新网南通12月21日电 题：“有服务”还得“优服务” 江苏建强残疾人之家丰富综合服务供给</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-21/10752336.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="记者暗访揭开免费AI训练营营销套路" data-title="记者暗访揭开免费AI训练营套路：“一边上课，一边是缴不完的费用”" data-date="12-21 14:10" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-21 14:10</span>
          <span class="news-item-title">记者暗访揭开免费AI训练营套路：“一边上课，一边是缴不完的费用”</span>
          <span class="news-value-point">💡 记者暗访揭开免费AI训练营营销套路</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/cricket/news/12040/13626123/england-player-ratings-for-first-test-vs-south-africa-joe-root-earns-full-marks-but-concerns-over-harry-brooks-form" target="_blank" rel="noopener" data-cat="zonghe" data-summary="英格兰队在约翰内斯堡表现近乎完美，击败了世界排名第一的板球队。乔·鲁特（Joe Root）率领的球队以218分的优势获胜，在三场系列赛中以1-0领先。除了队长本人，还有谁给人留下了深刻印象？" data-title="England player ratings vs SA: Root earns top marks, Tribe shines on debut" data-date="12-21 14:00" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-21 14:00</span>
          <span class="news-item-title">英格兰对阵南非球员评分：鲁特得分最高，特里布在首秀中表现出色</span>
          <span class="news-item-title-en">England player ratings vs SA: Root earns top marks, Tribe shines on debut</span>
          <span class="news-value-point">💡 英格兰队在约翰内斯堡表现近乎完美，击败了世界排名第一的板球队</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/f1/news/12040/13625057/max-verstappen-kimi-antonelli-f1-pundits-pick-best-drivers-and-team-principal-of-the-2026-season-in-podcast-debate" target="_blank" rel="noopener" data-cat="zonghe" data-summary="又一个F1赛季结束了，又一位世界冠军加冕了，但在2026年，哪些车手脱颖而出？" data-title="Who are pundits&#39; F1 driver and team boss of the year?" data-date="12-21 14:00" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-21 14:00</span>
          <span class="news-item-title">专家眼中的年度F1车手和车队老板是谁？</span>
          <span class="news-item-title-en">Who are pundits' F1 driver and team boss of the year?</span>
          <span class="news-value-point">💡 又一个F1赛季结束了，又一位世界冠军加冕了，但在2026年，哪些车手脱颖而出</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-21/10752320.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网武汉12月21日电 (王沁沁 张鑫 武一力)记者21日从长江海事局获悉，当前长江干线已进入枯水期，长江海事局公布41处枯水期通航分道外侧禁止航行水域，以保障船舶航行安全。" data-title="长江干线进入枯水期 41处通航分道外侧水域禁航" data-date="12-21 13:48" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-21 13:48</span>
          <span class="news-item-title">长江干线进入枯水期 41处通航分道外侧水域禁航</span>
          <span class="news-value-point">💡 中新网武汉12月21日电 (王沁沁 张鑫 武一力)记者21日从长江海事局获悉，当前长江干线已进入枯水期，长江海事局公布41处枯水期通航分道外侧禁…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-21/10752319.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网运城12月21日电(李庭耀 杨秀文)羊年春节临近，山西省运城市闻喜县一家老手艺工坊里，技师们正赶制新一批羊年布艺产品。裁剪、拼接、填充、缝制，一块块布料在手中慢慢成形。这批新品包括生肖挂件、主题摆件，以及布艺胸针、冰箱贴等日用小件。" data-title="山西闻喜羊年布艺“缝”出新年味 老手艺巧织富民路" data-date="12-21 13:46" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-21 13:46</span>
          <span class="news-item-title">山西闻喜羊年布艺“缝”出新年味 老手艺巧织富民路</span>
          <span class="news-value-point">💡 中新网运城12月21日电(李庭耀 杨秀文)羊年春节临近，山西省运城市闻喜县一家老手艺工坊里，技师们正赶制新一批羊年布艺产品</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-21 15:59（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
