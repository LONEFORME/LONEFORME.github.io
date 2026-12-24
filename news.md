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
      <span>2026-12-25 03:01 抓取更新</span>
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
        <span class="channel-count">51</span>
      </button>
      <button class="channel-btn" onclick="filterNewsChannel('shizheng', this)">
        <span>🏛️ 时政与国际</span>
        <span class="channel-count">11</span>
      </button>
      <button class="channel-btn" onclick="filterNewsChannel('keji', this)">
        <span>🤖 AI模型 & 芯片算力</span>
        <span class="channel-count">15</span>
      </button>
      <button class="channel-btn" onclick="filterNewsChannel('zuqiu', this)">
        <span>⚽ 英超与足球风云</span>
        <span class="channel-count">10</span>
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
  <div class="ov-item"><span class="ov-num">51</span><span class="ov-label">今日动态</span></div>
  <div class="ov-item"><span class="ov-num">7</span><span class="ov-label">独立信源</span></div>
  <div class="ov-item"><span class="ov-num">4</span><span class="ov-label">覆盖频道</span></div>
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×15 · 天空体育×12</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.nytimes.com/2026/12/24/us/politics/trump-somali-immigrants-nationalities.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="特朗普总统试图驱逐数千名索马里难民，这反映出他如何试图将整个族群挡在美国境外，作为其激进移民政策改革的一部分。" data-title="Trump Push to Expel Somali Immigrants Shows How He Targets Nationalities" data-date="12-25 02:49" data-source="纽约时报">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
        <span class="hero-featured-date">🕒 12-25 02:49</span>
      </div>
      <h2 class="hero-featured-title">特朗普推动驱逐索马里移民，显示出他针对特定国籍的做法</h2>
      <div class="hero-featured-title-en">Trump Push to Expel Somali Immigrants Shows How He Targets Nationalities</div>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.theverge.com/ai-artificial-intelligence/1062692/rabbit-r1-rebirth-os3-software-update" target="_blank" rel="noopener" data-cat="keji" data-summary="Rabbit对R1进行了更新，R1是首批上市的专用人工智能小工具之一，Rabbit为其配备了新软件，称之为这款反响不佳的硬件的“重生”。OS3（Rabbit称之为“代理操作系统”）现已登陆R1，此前曾" data-title="Rabbit R1 gets a ‘rebirth’ with OS3 software overhaul" data-date="12-25 02:00" data-source="The Verge">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-theverge">🌐 The Verge</span>
      </div>
      <p class="hero-sub-title">Rabbit R1 借助 OS3 软件大改版迎来“重生”</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/rugby-union/news/12040/13627319/england-rugby-union-kyle-sinckler-eligible-for-2027-world-cup-after-joining-saracens-from-french-club-toulon" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="凯尔·辛克勒（Kyle Sinckler）在与萨拉森队签约2027/28赛季后，已具备参加明年英格兰橄榄球世界杯的资格。" data-title="Sinckler eligible for England at 2027 World Cup after joining Saracens" data-date="12-25 01:25" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">辛克勒加盟萨拉森队后有资格代表英格兰参加 2027 年世界杯</p>
    </a>
    <a class="hero-sub-card" href="https://www.nytimes.com/2026/12/24/weather/snow-storm-forecast-christmas-weather.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="同时发生的超级大潮可能导致沿海洪涝。" data-title="More Storms Set to Bring Rain and Snow to Washington, Oregon and California" data-date="12-25 02:57" data-source="纽约时报">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
      </div>
      <p class="hero-sub-title">更多风暴将给华盛顿州、俄勒冈州和加利福尼亚州带来雨雪</p>
    </a>
  </div>
</div>
<div class="news-grid">
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🏛️</span>
      <span class="news-category-title">时政要闻 & 国际动态</span>
      <span class="news-category-count">11 条</span>
    </div>
        <a class="news-item" href="https://www.nytimes.com/2026/12/24/us/politics/trump-somali-immigrants-nationalities.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="特朗普总统试图驱逐数千名索马里难民，这反映出他如何试图将整个族群挡在美国境外，作为其激进移民政策改革的一部分。" data-title="Trump Push to Expel Somali Immigrants Shows How He Targets Nationalities" data-date="12-25 02:49" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-25 02:49</span>
          <span class="news-item-title">特朗普推动驱逐索马里移民，显示出他针对特定国籍的做法</span>
          <span class="news-item-title-en">Trump Push to Expel Somali Immigrants Shows How He Targets Nationalities</span>
          <span class="news-value-point">💡 特朗普总统试图驱逐数千名索马里难民，这反映出他如何试图将整个族群挡在美国境外，作为其激进移民政策改革的一部分</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-25/10754471.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月24日电 (记者 马帅莎)据中国航天科技集团消息，北京时间12月24日22时27分，中国在西昌卫星发射中心使用长征二号丙运载火箭，成功将遥感五十一号01-03星发射升空，卫星顺利进入预定轨道，发射任务取得圆满成功。" data-title="中国成功发射遥感五十一号01" data-date="12-25 00:03" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-25 00:03</span>
          <span class="news-item-title">中国成功发射遥感五十一号01</span>
          <span class="news-value-point">💡 中新社北京12月24日电 (记者 马帅莎)据中国航天科技集团消息，北京时间12月24日22时27分，中国在西昌卫星发射中心使用长征二号丙运载火箭…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-24/10754469.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="导读" data-title="全球“吸引力版图”正在改写：Z世代眼中的中国，变了" data-date="12-24 23:37" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-24 23:37</span>
          <span class="news-item-title">全球“吸引力版图”正在改写：Z世代眼中的中国，变了</span>
          <span class="news-value-point">💡 导读</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/3d-printing/pentagon-bans-us-military-from-buying-bambu-lab-creality-and-elegoo-3d-printers-bars-military-purchases-of-popular-chinese-brands-with-no-expiration-date-no-general-waiver" target="_blank" rel="noopener" data-cat="shizheng" data-summary="五角大楼刚刚发布了一份备忘录，详细说明了如何实施2026年《国防授权法案》（NDAA）第849条，该条禁止某些3D打印机用于军事用途。" data-title="Pentagon bans US military from buying Bambu Lab, Creality, and Elegoo 3D printers" data-date="12-24 23:20" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-24 23:20</span>
          <span class="news-item-title">五角大楼禁止美国军方购买Bambu Lab、Creality和Elegoo的3D打印机</span>
          <span class="news-item-title-en">Pentagon bans US military from buying Bambu Lab, Creality, and Elegoo 3D printers</span>
          <span class="news-value-point">💡 五角大楼刚刚发布了一份备忘录，详细说明了如何实施2026年《国防授权法案》（NDAA）第849条，该条禁止某些3D打印机用于军事用途</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-24/10754461.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京12月24日电(马帅莎 崔婉莹)北京时间12月24日22时27分，我国在西昌卫星发射中心使用长征二号丙运载火箭，成功将遥感五十一号01-03星发射升空，卫星顺利进入预定轨道，发射任务取得圆满成功。该卫星主要用于科学试验、电磁环境探测等领域。" data-title="我国成功发射遥感五十一号01" data-date="12-24 23:07" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-24 23:07</span>
          <span class="news-item-title">我国成功发射遥感五十一号01</span>
          <span class="news-value-point">💡 中新网北京12月24日电(马帅莎 崔婉莹)北京时间12月24日22时27分，我国在西昌卫星发射中心使用长征二号丙运载火箭，成功将遥感五十一号01…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-24/10754421.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网成都12月24日电 (王利文)顺应群众从“有学上”向“上好学”的期盼，四川未来五年要让好学校越来越多、好教育更多更公平地服务群众。四川省人民政府新闻办公室24日在成都举行“万千气象看四川·起步奋进‘十五五’”系列主题新闻发布会，解读《四川省教育发展“十五五”规划》(下称《规划》)。四川省委教育工委副书记、省教育厅一级巡视员张澜涛从三个方面概括《规划》：锚定一个目标、突出五个聚焦、着力五个方向。" data-title="四川教育发展“十五五”规划：从“有学上”迈向“上好学”" data-date="12-24 22:19" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-24 22:19</span>
          <span class="news-item-title">四川教育发展“十五五”规划：从“有学上”迈向“上好学”</span>
          <span class="news-value-point">💡 中新网成都12月24日电 (王利文)顺应群众从“有学上”向“上好学”的期盼，四川未来五年要让好学校越来越多、好教育更多更公平地服务群众</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-24/10754436.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社吉隆坡12月24日电 (记者 刘育英)马来西亚最高元首易卜拉欣24日要求所有部长和副部长继续留任，以确保联邦政府稳定运行。马来民族统一机构(巫统)随后重申退出团结政府的立场，党内领导人就是否留任出现分歧。" data-title="马来西亚最高元首要求正副部长留任 巫统重申退出团结政府立场" data-date="12-24 21:59" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-24 21:59</span>
          <span class="news-item-title">马来西亚最高元首要求正副部长留任 巫统重申退出团结政府立场</span>
          <span class="news-value-point">💡 中新社吉隆坡12月24日电 (记者 刘育英)马来西亚最高元首易卜拉欣24日要求所有部长和副部长继续留任，以确保联邦政府稳定运行</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-24/10754400.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网阿斯塔纳12月24日电 2027年元旦、春节将至，针对近期安全形势，中国驻乌兹别克斯坦使馆24日提醒假期在乌和来乌中国公民加强安全防范。" data-title="中国驻乌兹别克斯坦使馆提醒中国公民新年期间加强安全防范" data-date="12-24 21:59" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-24 21:59</span>
          <span class="news-item-title">中国驻乌兹别克斯坦使馆提醒中国公民新年期间加强安全防范</span>
          <span class="news-value-point">💡 中新网阿斯塔纳12月24日电 2027年元旦、春节将至，针对近期安全形势，中国驻乌兹别克斯坦使馆24日提醒假期在乌和来乌中国公民加强安全防范</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-24/10754373.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网郑州12月24日电 (记者 张楠)河长制已实行十年，河南的河湖如今变成了什么模样？" data-title="河长制十年，河南河湖何以蝶变？" data-date="12-24 21:58" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-24 21:58</span>
          <span class="news-item-title">河长制十年，河南河湖何以蝶变？</span>
          <span class="news-value-point">💡 中新网郑州12月24日电 (记者 张楠)河长制已实行十年，河南的河湖如今变成了什么模样</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-24/10754362.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月24日电 巴西利亚消息：巴西高等军事法院和司法与公共安全部当地时间22日在巴西首都巴西利亚就9名中国公民于1964年遭军政府逮捕、监禁并于次年被驱逐一事，向9名受害者及其家人正式道歉，并向中国驻巴西大使祝青桥递交道歉文书。" data-title="巴西就1964年军政府时期迫害9名中国公民正式道歉" data-date="12-24 20:53" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-24 20:53</span>
          <span class="news-item-title">巴西就1964年军政府时期迫害9名中国公民正式道歉</span>
          <span class="news-value-point">💡 中新社北京12月24日电 巴西利亚消息：巴西高等军事法院和司法与公共安全部当地时间22日在巴西首都巴西利亚就9名中国公民于1964年遭军政府逮捕…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-24/10754355.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月24日电 综合消息：伊朗伊斯兰革命卫队24日通报称，当天在霍尔木兹海峡摧毁一艘美军无人艇，在该海峡已摧毁、缴获4艘美军无人艇，共击落60架美军MQ-9型“死神”无人机。" data-title="伊朗称已摧毁、缴获美军4艘无人艇 击落60架MQ" data-date="12-24 20:53" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-24 20:53</span>
          <span class="news-item-title">伊朗称已摧毁、缴获美军4艘无人艇 击落60架MQ</span>
          <span class="news-value-point">💡 中新社北京12月24日电 综合消息：伊朗伊斯兰革命卫队24日通报称，当天在霍尔木兹海峡摧毁一艘美军无人艇，在该海峡已摧毁、缴获4艘美军无人艇，共…</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.theverge.com/ai-artificial-intelligence/1062692/rabbit-r1-rebirth-os3-software-update" target="_blank" rel="noopener" data-cat="keji" data-summary="Rabbit对R1进行了更新，R1是首批上市的专用人工智能小工具之一，Rabbit为其配备了新软件，称之为这款反响不佳的硬件的“重生”。OS3（Rabbit称之为“代理操作系统”）现已登陆R1，此前曾" data-title="Rabbit R1 gets a ‘rebirth’ with OS3 software overhaul" data-date="12-25 02:00" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-25 02:00</span>
          <span class="news-item-title">Rabbit R1 借助 OS3 软件大改版迎来“重生”</span>
          <span class="news-item-title-en">Rabbit R1 gets a ‘rebirth’ with OS3 software overhaul</span>
          <span class="news-value-point">💡 Rabbit对R1进行了更新，R1是首批上市的专用人工智能小工具之一，Rabbit为其配备了新软件，称之为这款反响不佳的硬件的“重生”</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/24/business/singapore-megaspeed-nvidia.html" target="_blank" rel="noopener" data-cat="keji" data-summary="这家身陷涉及英伟达丑闻漩涡的数据中心公司，也正因涉嫌走私芯片而受到美国当局的调查。" data-title="Singapore to Bring Criminal Charges Against Megaspeed" data-date="12-25 00:45" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-25 00:45</span>
          <span class="news-item-title">新加坡将对Megaspeed提起刑事诉讼</span>
          <span class="news-item-title-en">Singapore to Bring Criminal Charges Against Megaspeed</span>
          <span class="news-value-point">💡 这家身陷涉及英伟达丑闻漩涡的数据中心公司，也正因涉嫌走私芯片而受到美国当局的调查</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/047/239.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 25 日消息，据央视新闻报道，近日，江苏淮安交警接到线索，一段“车辆在江苏淮安高架快速路上飙车”的视频，正在网络平台传播。接到举报后，民警立即对该视频开展研判核查。经查，这段内容是视频发布者鲁某为博取网络流量，使用 AI 软件合成伪造的，其虚构了在淮安高架快速路飙车、车速一度高达每小时 189 公里的情节。警方介绍，鉴于视频发布者鲁某立即删除了该视频，并未造成大面积传播影响，警方对其进行了严肃批评教育。IT之家提醒，根据《互联网信息服务深度合成管理规定》《人工智能生成合成内容标识办法》，AI 生成内容严禁伪造事实误导公众，必须标注显著 AI 标识。任何组织和个人不得恶意删除、篡改、伪造、隐匿本办法规定的生成合成内容标识，不得为他人实施上述恶意行为提供工具或者服务，不得通过" data-title="高架飙车 189km/h？一男子为博流量使用 AI 合成视频被查" data-date="12-25 00:17" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-25 00:17</span>
          <span class="news-item-title">高架飙车 189km/h？一男子为博流量使用 AI 合成视频被查</span>
          <span class="news-value-point">💡 IT之家 12 月 25 日消息，据央视新闻报道，近日，江苏淮安交警接到线索，一段“车辆在江苏淮安高架快速路上飙车”的视频，正在网络平台传播</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/24/why-tech-made-us-feel-insane-this-year/" target="_blank" rel="noopener" data-cat="keji" data-summary="科技行业的怪诞之处每年都在变得不那么有趣，尤其是随着人工智能在线下变得越来越普遍。" data-title="Why tech made us feel insane this year" data-date="12-25 00:01" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-25 00:01</span>
          <span class="news-item-title">为什么今年科技让我们感到抓狂</span>
          <span class="news-item-title-en">Why tech made us feel insane this year</span>
          <span class="news-value-point">💡 科技行业的怪诞之处每年都在变得不那么有趣，尤其是随着人工智能在线下变得越来越普遍</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/047/237.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 24 日消息，据华为计算官方公众号消息，潞晨科技联合升腾发布基于 Colossal-AI 的物理 AI 高效训练解决方案，实现了国内算力平台上从世界模型适配、分布式训练、算子优化、精度验证到闭环仿真评测的全链路打通。据介绍，该方案已支持 Cosmos3-Edge、CloudRobo-WM 1.2 等世界模型，在保障训练精度的同时，实现端到端训练算效达到海外主流算力平台官方框架的 1.48 倍，单样本算力租赁成本降低约 65%，可为具身智能及物理 AI 领域提供高效、稳定、低成本、可复用的国内算力训练方案。另外，潞晨团队以 Cosmos3-Edge 为例，在升腾集群上验证了 Colossal-AI 的分布式训练效率、稳定性和数值精度：分布式协同方面，本次世界模型训练在 6" data-title="华为计算：潞晨科技 Colossal-AI 基于升腾打通世界模型训练到评测全链路" data-date="12-24 23:55" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-24 23:55</span>
          <span class="news-item-title">华为计算：潞晨科技 Colossal-AI 基于升腾打通世界模型训练到评测全链路</span>
          <span class="news-value-point">💡 IT之家 12 月 24 日消息，据华为计算官方公众号消息，潞晨科技联合升腾发布基于 Colossal-AI 的物理 AI 高效训练解决方案，实…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/047/236.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 24 日消息，“AI 负责卷，人负责睡。”最近，这套被称作“大睡理论”的说法走红网络。关于“大模型几个月就换代，今天学会的操作下次更新可能作废，不如养好身体等更强的模型。个人如此，企业能否也躺平观望？”据第一财经报道，联想集团副总裁、联想中国首席战略官阿不力克木（阿木）今日给出了一个干脆的回答：“肯定睡不了大觉。”阿木直言：“终身学习可能是我们最后的一个技能。你睡过去，醒过来可能就没你什么事了。”“通过 AI 来降低费用，这不是本事，用 AI 能创造收入、创造利润才是本事。”阿木表示，如果裁员成了最后手段，说明战略没有想清楚。在阿木看来，过去两年，不少企业反复陷入类似的误区：强大的大模型来了，主要用来做问答；智能体来了，又主要用来提升办公效率，但都没有充分转化为企业的收入" data-title="联想高管反驳 AI 时代“大睡理论”：终身学习可能是我们最后的一个技能" data-date="12-24 23:42" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-24 23:42</span>
          <span class="news-item-title">联想高管反驳 AI 时代“大睡理论”：终身学习可能是我们最后的一个技能</span>
          <span class="news-value-point">💡 IT之家 12 月 24 日消息，“AI 负责卷，人负责睡</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-24/10754468.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="中国互联网络信息中心近日发布的第58次《中国互联网络发展状况统计报告》显示，截至2026年9月，我国生成式人工智能用户规模达7.11亿人，普及率达50.6%。" data-title="全球媒体聚焦 | 外媒关注中国人工智能加速普及 创新成果惠及更多民众" data-date="12-24 23:34" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-24 23:34</span>
          <span class="news-item-title">全球媒体聚焦 | 外媒关注中国人工智能加速普及 创新成果惠及更多民众</span>
          <span class="news-value-point">💡 中国互联网络信息中心近日发布的第58次《中国互联网络发展状况统计报告》显示，截至2026年9月，我国生成式人工智能用户规模达7.11亿人，普及率…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/047/233.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 24 日消息，消息人士 Evan Blass 昨日在 X 平台发文，曝光摩托罗拉即将推出的 Moto G88 手机。IT之家注意到，这款手机预计将提供深橄榄色、北极冰色两种配色，正面配备 6.8 英寸 AMOLED 屏幕，分辨率为 2800 × 1260，支持 144Hz 高刷。该机将搭载高通骁龙 6 Gen 5 处理器，采用 4nm 制程工艺。同时，该手机预计将配备 6GB 内存和 256GB 存储空间，具备 5000 万像素 OIS 主摄索尼 LYT-710、800 万像素超广角，以及 5000 万像素前置摄像头。这款手机或搭载 6500mAh 电池，支持 45W 有线充电，支持 IP66、IP68 和 IP69 级防尘防水，配备康宁大猩猩玻璃 7i 玻璃，预装 An" data-title="摩托罗拉 Moto G88 手机曝光：骁龙 6 Gen 5 芯片、6.8 寸 144Hz 屏幕" data-date="12-24 23:27" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-24 23:27</span>
          <span class="news-item-title">摩托罗拉 Moto G88 手机曝光：骁龙 6 Gen 5 芯片、6.8 寸 144Hz 屏幕</span>
          <span class="news-value-point">💡 IT之家 12 月 24 日消息，消息人士 Evan Blass 昨日在 X 平台发文，曝光摩托罗拉即将推出的 Moto G88 手机</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/24/popular-to-do-app-things-now-works-with-chatgpt-and-claude/" target="_blank" rel="noopener" data-cat="keji" data-summary="用户现在可以要求自己喜爱的 AI 助手在 Things 中创建待办事项、组织项目和管理日程安排。" data-title="Popular to-do app Things now works with ChatGPT and Claude" data-date="12-24 23:00" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-24 23:00</span>
          <span class="news-item-title">热门待办事项应用Things现已与ChatGPT和Claude兼容</span>
          <span class="news-item-title-en">Popular to-do app Things now works with ChatGPT and Claude</span>
          <span class="news-value-point">💡 用户现在可以要求自己喜爱的 AI 助手在 Things 中创建待办事项、组织项目和管理日程安排</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/motherboards/asrock-z890m-riptide-motherboard-review" target="_blank" rel="noopener" data-cat="keji" data-summary="映泰的Z890M Riptide WiFi几乎具备您对Z890主板的所有期望，但采用了更小的封装。它是基于Arrow Lake的新款电脑的坚实基础，而且价格比竞争对手更低。" data-title="ASRock Z890M Riptide motherboard review: Budget Micro ATX board offers a lot for the money" data-date="12-24 23:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-24 23:00</span>
          <span class="news-item-title">华擎Z890M Riptide主板评测：这款经济型Micro ATX主板物超所值</span>
          <span class="news-item-title-en">ASRock Z890M Riptide motherboard review: Budget Micro ATX board offers a lot for the money</span>
          <span class="news-value-point">💡 映泰的Z890M Riptide WiFi几乎具备您对Z890主板的所有期望，但采用了更小的封装</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/semiconductors/chinas-chipmaking-equipment-imports-hit-a-record-usd31-5-billion-us-suppliers-pivot-to-southeast-asia-as-tight-asml-supply-limits-lithography-buys" target="_blank" rel="noopener" data-cat="keji" data-summary="尽管出口管制日益严格，但中国仍是晶圆制造设备的主要市场之一。" data-title="China&#39;s chipmaking equipment imports hit a record $31.5 billion" data-date="12-24 22:30" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-24 22:30</span>
          <span class="news-item-title">中国芯片制造设备进口额创下315亿美元的历史新高</span>
          <span class="news-item-title-en">China's chipmaking equipment imports hit a record $31.5 billion</span>
          <span class="news-value-point">💡 尽管出口管制日益严格，但中国仍是晶圆制造设备的主要市场之一</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/dram/samsung-and-sk-hynix-show-two-routes-beyond-todays-dram-limitations-at-iedm-2026-16-stacked-cells-from-one-a-capacitor-less-cell-from-the-other" target="_blank" rel="noopener" data-cat="keji" data-summary="三星将 DRAM 单元堆叠 16 层，而 SK 海力士则采用两种方法来降低电容器，以实现当今内存之后的下一代内存。" data-title="Samsung and SK hynix show two routes beyond today’s DRAM limitations" data-date="12-24 22:20" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-24 22:20</span>
          <span class="news-item-title">三星和 SK 海力士展示了超越当今 DRAM 局限性的两条路线</span>
          <span class="news-item-title-en">Samsung and SK hynix show two routes beyond today’s DRAM limitations</span>
          <span class="news-value-point">💡 三星将 DRAM 单元堆叠 16 层，而 SK 海力士则采用两种方法来降低电容器，以实现当今内存之后的下一代内存</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/24/science/ai-2026-puzzle-games.html" target="_blank" rel="noopener" data-cat="keji" data-summary="这些方块拼图游戏看起来纯粹是娱乐，但它们展示了人工智能今年所获得的新认知技能的非凡组合。" data-title="To Understand A.I.’s Leap Forward in 2026, Watch It Play These Games" data-date="12-24 22:02" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-24 22:02</span>
          <span class="news-item-title">要了解人工智能在2026年的飞跃，请观看它玩这些游戏</span>
          <span class="news-item-title-en">To Understand A.I.’s Leap Forward in 2026, Watch It Play These Games</span>
          <span class="news-value-point">💡 这些方块拼图游戏看起来纯粹是娱乐，但它们展示了人工智能今年所获得的新认知技能的非凡组合</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/ai-artificial-intelligence/1062683/meta-entrepreneur-lawsuit-unredacted-quotes" target="_blank" rel="noopener" data-cat="keji" data-summary="在《创业家》杂志与Meta之间的版权诉讼中，一份未予 redacted 的文件直接引用了Meta员工的言论，他们讨论了其AI模型对用于训练这些模型的网站所构成的风险。其中一人承认：“我们正在从他们的" data-title="Meta employees knew AI answers might ‘drive traffic away from publishers’" data-date="12-24 21:08" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-24 21:08</span>
          <span class="news-item-title">Meta员工知道人工智能的答案可能会“使流量远离发布商”</span>
          <span class="news-item-title-en">Meta employees knew AI answers might ‘drive traffic away from publishers’</span>
          <span class="news-value-point">💡 在《创业家》杂志与Meta之间的版权诉讼中，一份未予 redacted 的文件直接引用了Meta员工的言论，他们讨论了其AI模型对用于训练这些模…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/24/technology/nvidia-supermicro-chip-smuggling.html" target="_blank" rel="noopener" data-cat="keji" data-summary="Super Micro已成为英伟达的负担，使其更深地卷入对向中国买家销售价值25亿美元的服务器和受限芯片的调查。" data-title="How Super Micro, Nvidia’s Oldest Ally, Became a Back Door For Chinese Chip Smuggling" data-date="12-24 20:27" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-24 20:27</span>
          <span class="news-item-title">Nvidia最老牌的盟友Super Micro是如何成为中国芯片走私的后门的</span>
          <span class="news-item-title-en">How Super Micro, Nvidia’s Oldest Ally, Became a Back Door For Chinese Chip Smuggling</span>
          <span class="news-value-point">💡 Super Micro已成为英伟达的负担，使其更深地卷入对向中国买家销售价值25亿美元的服务器和受限芯片的调查</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">10 条</span>
    </div>
        <a class="news-item" href="https://www.skysports.com/rugby-union/news/12040/13627319/england-rugby-union-kyle-sinckler-eligible-for-2027-world-cup-after-joining-saracens-from-french-club-toulon" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="凯尔·辛克勒（Kyle Sinckler）在与萨拉森队签约2027/28赛季后，已具备参加明年英格兰橄榄球世界杯的资格。" data-title="Sinckler eligible for England at 2027 World Cup after joining Saracens" data-date="12-25 01:25" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-25 01:25</span>
          <span class="news-item-title">辛克勒加盟萨拉森队后有资格代表英格兰参加 2027 年世界杯</span>
          <span class="news-item-title-en">Sinckler eligible for England at 2027 World Cup after joining Saracens</span>
          <span class="news-value-point">💡 凯尔·辛克勒（Kyle Sinckler）在与萨拉森队签约2027/28赛季后，已具备参加明年英格兰橄榄球世界杯的资格</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13626472/man-utd-bottom-of-the-premier-league-at-christmas-a-reverse-leicester-where-bad-decisions-made-the-impossible-possible" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="谷底。这句话已经说了很多次。新低谷。老生常谈。但现在，这却是实实在在的现实。自降级以来已经过去了五十二年。自圣诞节排名垫底以来已过去九十年。论实力，有哪支球队比这更差？这就是曼联。" data-title="Bottom at Christmas: How Man Utd are pulling off the reverse Leicester" data-date="12-24 21:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-24 21:30</span>
          <span class="news-item-title">圣诞节垫底：曼联如何上演莱斯特城式的逆袭</span>
          <span class="news-item-title-en">Bottom at Christmas: How Man Utd are pulling off the reverse Leicester</span>
          <span class="news-value-point">💡 谷底</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/story-telling/12040/13625408/luke-littler-rory-mcilroy-alexia-putellas-harry-kane-the-sporting-superstars-of-2026" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="从卢克·利特勒到亚历克西亚·普特拉斯，我们来盘点一下2026年最耀眼的体育明星。" data-title="Who was 2026&#39;s biggest sporting superstar?" data-date="12-24 20:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-24 20:00</span>
          <span class="news-item-title">谁是 2026 年最耀眼的体育巨星？</span>
          <span class="news-item-title-en">Who was 2026's biggest sporting superstar?</span>
          <span class="news-value-point">💡 从卢克·利特勒到亚历克西亚·普特拉斯，我们来盘点一下2026年最耀眼的体育明星</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/12476234/transfer-centre-live-football-transfer-news-updates-and-rumours" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Transfer Centre LIVE! Richarlison leaves Spurs to join Trabzonspor" data-title="Transfer Centre LIVE! Richarlison leaves Spurs to join Trabzonspor" data-date="12-24 20:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-24 20:00</span>
          <span class="news-item-title">转会中心直播！理查利森离开热刺，加盟特拉布宗体育</span>
          <span class="news-item-title-en">Transfer Centre LIVE! Richarlison leaves Spurs to join Trabzonspor</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/12476234/transfer-centre-live-football-transfer-news-updates-and-rumours" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Transfer Centre LIVE! Richarlison leaves Spurs to join Trabzonspor" data-title="Transfer Centre LIVE! Richarlison leaves Spurs to join Trabzonspor" data-date="12-24 20:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-24 20:00</span>
          <span class="news-item-title">转会中心直播！理查利森离开热刺，加盟特拉布宗体育</span>
          <span class="news-item-title-en">Transfer Centre LIVE! Richarlison leaves Spurs to join Trabzonspor</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13627258/ipswich-head-coach-anthony-barry-talks-break-down-as-tractor-boys-seek-gary-oneil-successor" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="伊普斯维奇未能与安东尼·巴里就成为俱乐部新任主教练一事达成协议，目前正将目光转向其他候选人。" data-title="Ipswich fail to reach agreement with England&#39;s Barry as new head coach" data-date="12-24 19:55" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-24 19:55</span>
          <span class="news-item-title">伊普斯维奇未能与英格兰的巴里就新任主教练一职达成协议</span>
          <span class="news-item-title-en">Ipswich fail to reach agreement with England's Barry as new head coach</span>
          <span class="news-value-point">💡 伊普斯维奇未能与安东尼·巴里就成为俱乐部新任主教练一事达成协议，目前正将目光转向其他候选人</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13627258/ipswich-head-coach-anthony-barry-talks-break-down-as-tractor-boys-seek-gary-oneil-successor" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="伊普斯维奇未能与安东尼·巴里就成为俱乐部新任主教练一事达成协议，目前正将目光转向其他候选人。" data-title="Ipswich fail to reach agreement with England&#39;s Barry as new head coach" data-date="12-24 19:55" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-24 19:55</span>
          <span class="news-item-title">伊普斯维奇未能与英格兰的巴里就新任主教练一职达成协议</span>
          <span class="news-item-title-en">Ipswich fail to reach agreement with England's Barry as new head coach</span>
          <span class="news-value-point">💡 伊普斯维奇未能与安东尼·巴里就成为俱乐部新任主教练一事达成协议，目前正将目光转向其他候选人</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13626705/premier-league-boxing-day-games-hull-vs-liverpool-newcastle-vs-man-city-man-utd-vs-nottingham-forest-and-crystal-palace-vs-arsenal-talking-points" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Boxing Day talking points: Gakpo key for Liverpool, is this Solanke&#39;s moment?" data-title="Boxing Day talking points: Gakpo key for Liverpool, is this Solanke&#39;s moment?" data-date="12-24 18:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-24 18:30</span>
          <span class="news-item-title">节礼日话题：加克波是利物浦的关键，这是索兰克的时刻吗？</span>
          <span class="news-item-title-en">Boxing Day talking points: Gakpo key for Liverpool, is this Solanke's moment?</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13626785/gianluigi-donnarumma-should-man-city-goalkeeper-be-replaced-after-several-high-profile-mistakes" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="作为曼城门将，詹卢伊吉·多纳鲁马正承受着压力。失误接连不断。" data-title="Is it time for Donnarumma to be replaced as Man City No 1?" data-date="12-24 17:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-24 17:00</span>
          <span class="news-item-title">是时候让多纳鲁马取代曼城的头号门将了吗？</span>
          <span class="news-item-title-en">Is it time for Donnarumma to be replaced as Man City No 1?</span>
          <span class="news-value-point">💡 作为曼城门将，詹卢伊吉·多纳鲁马正承受着压力</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13624988/sky-sports-football-christmas-quiz-test-your-knowledge-on-premier-league-transfers-world-cup-and-more-from-2026" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="节日季即将到来，但您对过去12个月的足球记忆还有多少？" data-title="Take the Sky Sports football Christmas quiz!" data-date="12-24 15:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-24 15:00</span>
          <span class="news-item-title">参加天空体育足球圣诞节有奖问答！</span>
          <span class="news-item-title-en">Take the Sky Sports football Christmas quiz!</span>
          <span class="news-value-point">💡 节日季即将到来，但您对过去12个月的足球记忆还有多少</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.nytimes.com/2026/12/24/weather/snow-storm-forecast-christmas-weather.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="同时发生的超级大潮可能导致沿海洪涝。" data-title="More Storms Set to Bring Rain and Snow to Washington, Oregon and California" data-date="12-25 02:57" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-25 02:57</span>
          <span class="news-item-title">更多风暴将给华盛顿州、俄勒冈州和加利福尼亚州带来雨雪</span>
          <span class="news-item-title-en">More Storms Set to Bring Rain and Snow to Washington, Oregon and California</span>
          <span class="news-value-point">💡 同时发生的超级大潮可能导致沿海洪涝</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/22/weather/christmas-weather-storms-rain.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="周四，强风短暂扰乱了纽约市地区的机场航班。" data-title="Weather Maps and Snow Tracker: Storms Make for a Messy Christmas Travel Week" data-date="12-25 02:53" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-25 02:53</span>
          <span class="news-item-title">天气地图和降雪跟踪器：暴风雪让圣诞节出行周变得混乱不堪</span>
          <span class="news-item-title-en">Weather Maps and Snow Tracker: Storms Make for a Messy Christmas Travel Week</span>
          <span class="news-value-point">💡 周四，强风短暂扰乱了纽约市地区的机场航班</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/tennis/news/12040/13627322/jack-draper-british-tennis-player-to-miss-australian-open-as-comeback-from-arm-injury-delayed" target="_blank" rel="noopener" data-cat="zonghe" data-summary="杰克·德雷珀（Jack Draper）将缺席 1 月的澳网公开赛，因为他仍在从左臂伤势中恢复，该伤势迫使他错过了 2026 年的所有四大满贯赛事。" data-title="Draper to miss Australian Open as comeback delayed" data-date="12-25 02:38" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-25 02:38</span>
          <span class="news-item-title">德雷珀将缺席澳网公开赛，复出时间推迟</span>
          <span class="news-item-title-en">Draper to miss Australian Open as comeback delayed</span>
          <span class="news-value-point">💡 杰克·德雷珀（Jack Draper）将缺席 1 月的澳网公开赛，因为他仍在从左臂伤势中恢复，该伤势迫使他错过了 2026 年的所有四大满贯赛事</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/cricket/news/12040/13626927/england-enter-boxing-day-test-match-against-south-africa-eyeing-series-victory-after-year-of-complete-convulsion" target="_blank" rel="noopener" data-cat="zonghe" data-summary="一年时间就能带来这么大的变化，是吧？" data-title="Disciplined England target statement series win to end year of chaos" data-date="12-25 01:00" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-25 01:00</span>
          <span class="news-item-title">纪律严明的英格兰队力争连胜，以结束动荡的一年</span>
          <span class="news-item-title-en">Disciplined England target statement series win to end year of chaos</span>
          <span class="news-value-point">💡 一年时间就能带来这么大的变化，是吧</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/ssds/microsoft-to-bring-native-nvme-driver-to-windows-11-dramatically-improving-ssd-performance-and-reducing-cpu-usage-new-driver-ships-alongside-improvements-for-slc-drives-to-windows-insiders" target="_blank" rel="noopener" data-cat="zonghe" data-summary="在去年将原生 NVMe 驱动程序引入 Windows Server 之后，微软确认正在努力将该驱动程序引入 Windows 11。在早期测试中，该驱动程序显示出 SSD 性能的显著提升和 CPU 使用率的降低。" data-title="Microsoft to bring native NVMe driver to Windows 11, dramatically improving SSD performance and reducing CPU usage — new driver ships alongside improvements for psuedo-SLC drives to Windows Insiders" data-date="12-25 00:43" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-25 00:43</span>
          <span class="news-item-title">微软将为 Windows 11 带来原生 NVMe 驱动程序，显著提升 SSD 性能并降低 CPU 使用率——新驱动程序将与针对伪 SLC 驱动器的改进一同面向 Windows 预览体验成员发布</span>
          <span class="news-item-title-en">Microsoft to bring native NVMe driver to Windows 11, dramatically improving SSD performance and reducing CPU usage — new driver ships alongside improvements for psuedo-SLC drives to Windows Insiders</span>
          <span class="news-value-point">💡 在去年将原生 NVMe 驱动程序引入 Windows Server 之后，微软确认正在努力将该驱动程序引入 Windows 11</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/047/240.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 25 日消息，砺算科技于 12 月 24 日发布了最新的 v30.0.2260.1155 显卡驱动，适用于 Windows 系统。此次更新，控制面板新增风扇静音模式，并为 Win+G 录屏及远程桌面增加硬件编码支持。同时修复 OBS 特定 FPS 下花屏、PotPlayer 窗口缩放、腾讯视频切换码流分辨率等问题。系统层面，该版本驱动修复了 Windows 10 息屏后低概率无法唤醒、屏幕夜间模式强度调整、特定显示模式下 HDR 无法打开，以及特定 src / dst 分辨率组合下部分 App 显示错误。游戏方面，此次驱动更新修复了多款作品启动异常，包括《从军》《死神魂魄觉醒》《星球大战：银河赛车手》《白银之城》《车祸模拟器》DX12 等，并修复《守望先锋 2》DX12" data-title="砺算发布 30.0.2260.1155 显卡驱动：修复《白银之城》《影之刃零》《QQ 炫舞》《卡拉彼丘》等游戏问题" data-date="12-25 00:37" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-25 00:37</span>
          <span class="news-item-title">砺算发布 30.0.2260.1155 显卡驱动：修复《白银之城》《影之刃零》《QQ 炫舞》《卡拉彼丘》等游戏问题</span>
          <span class="news-value-point">💡 IT之家 12 月 25 日消息，砺算科技于 12 月 24 日发布了最新的 v30.0.2260.1155 显卡驱动，适用于 Windows …</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/047/238.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 25 日消息，Epic 官方宣布，2026 年圣诞夜神秘免费游戏为《星之海：日落版》（Sea of Stars: Sunset Edition）。玩家可在 12 月 26 日 00:00 前领取。这也是 Epic 圣诞假期 16 连送的第九款游戏。该作于 2026 年 6 月发售，Steam 原价 165 元，目前处于史低 82.5 元促销中，是《星海》的最终版本。相较 2023 年原版，日落版新增电影化开场、扩展剧情和玩法调整。游戏采用手绘像素美术，环境带动态光照。战斗为回合制，需把握按键时机并执行连招；地图移动不采用固定网格，可跳跃、游泳和翻越地形，遇敌非随机并在场景中直接进入战斗。Steam 页面显示，日落版已有超过 6800 条评测，88% 为好评；原版在 Met" data-title="Epic 圣诞喜加一：原价 165 元《星之海：日落版》游戏免费领" data-date="12-25 00:05" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-25 00:05</span>
          <span class="news-item-title">Epic 圣诞喜加一：原价 165 元《星之海：日落版》游戏免费领</span>
          <span class="news-value-point">💡 IT之家 12 月 25 日消息，Epic 官方宣布，2026 年圣诞夜神秘免费游戏为《星之海：日落版》（Sea of Stars: Sunse…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-24/10754470.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="石榴云/新疆日报记者 甘兴华" data-title="热雪新疆e起来·冰雪丝路向未来丨冰天雪地里的这座博物馆，藏有700多种高寒药材展品" data-date="12-24 23:40" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-24 23:40</span>
          <span class="news-item-title">热雪新疆e起来·冰雪丝路向未来丨冰天雪地里的这座博物馆，藏有700多种高寒药材展品</span>
          <span class="news-value-point">💡 石榴云/新疆日报记者 甘兴华</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/047/235.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 24 日消息，据韩媒 ZDNet Korea 昨天报道，京东方（BOE）近期已获得苹果批准，开始为下一代 iPad Air（11 英寸）平板电脑量产 OLED 面板。IT之家从原报道获悉，苹果计划明年上半年推出 OLED 版 iPad Air，提供 11 英寸和 13 英寸机型。其中 13 英寸面板由三星显示供应，11 英寸此前只有三星显示一家供应商，如今京东方成为第二家。多位业内人士透露，京东方已在第六代 B12 产线上启动 11 英寸 iPad Air OLED 面板的量产工作。为了赶上苹果明年上半年推出 OLED 版 iPad Air 的时间表，京东方最迟必须在明年 1 月启动 OLED 面板量产，目前已如期达成目标。作为参考，苹果 iPad Pro 的 OLED" data-title="苹果 OLED 版 iPad Air 被曝明年上半年推出，京东方据称拿下 11 英寸订单" data-date="12-24 23:35" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-24 23:35</span>
          <span class="news-item-title">苹果 OLED 版 iPad Air 被曝明年上半年推出，京东方据称拿下 11 英寸订单</span>
          <span class="news-value-point">💡 IT之家 12 月 24 日消息，据韩媒 ZDNet Korea 昨天报道，京东方（BOE）近期已获得苹果批准，开始为下一代 iPad Air（…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-24/10754467.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新社金边12月24日电 题：中柬考古团队首次携手探寻史前文明" data-title="中柬考古团队首次携手探寻史前文明" data-date="12-24 23:30" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-24 23:30</span>
          <span class="news-item-title">中柬考古团队首次携手探寻史前文明</span>
          <span class="news-value-point">💡 中新社金边12月24日电 题：中柬考古团队首次携手探寻史前文明</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/047/234.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 24 日消息，麻省理工学院（MIT）科研人员开发出一种利用塑料废弃物生产营养物质的新方法。他们通过基因工程改造土壤细菌，使其将塑料废物衍生化合物转化为核黄素、β-胡萝卜素和牛源蛋白，并以此制作出蛋白棒原型。相关研究于当地时间 12 月 24 日发表于《Nature Chemical Engineering》。第一作者丹尼尔 · 尤（Daniel Yoo）为 MIT 前博士后、现德州理工大学化学工程助理教授。据 MIT 官方介绍，美国每年产生超过 4000 万吨塑料废弃物。由于聚乙烯等塑料具有稳定的化学结构，微生物难以直接分解。研究团队因此采用化学与生物相结合的两阶段处理方式，将塑料废弃物转化为细菌能够利用的原料。在第一阶段，研究人员利用酸性条件处理塑料，将其分解为不同碳链" data-title="用废塑料制作蛋白棒？MIT 用细菌将塑料废弃物转化为维生素和牛肉蛋白" data-date="12-24 23:29" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-24 23:29</span>
          <span class="news-item-title">用废塑料制作蛋白棒？MIT 用细菌将塑料废弃物转化为维生素和牛肉蛋白</span>
          <span class="news-value-point">💡 IT之家 12 月 24 日消息，麻省理工学院（MIT）科研人员开发出一种利用塑料废弃物生产营养物质的新方法</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-24/10754464.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="当雄关入海，当山海相拥，秦皇岛便在这一幅画卷中徐徐展开。这里有“天下第一关”的巍峨雄浑，也有巨龙入海的壮阔波澜；有秦始皇东临碣石的千古遗风，也有现代建筑的时尚律动。祥云缭绕间，飞鹤与瑞龙共舞；碧波荡漾处，昌黎的葡萄美酒正飘香。来秦皇岛，赴一场跨越千年的山海之约。" data-title="我是家乡代言人丨一城藏山海 一眼越千年" data-date="12-24 23:24" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-24 23:24</span>
          <span class="news-item-title">我是家乡代言人丨一城藏山海 一眼越千年</span>
          <span class="news-value-point">💡 当雄关入海，当山海相拥，秦皇岛便在这一幅画卷中徐徐展开</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-24/10754459.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="冬天的浪漫" data-title="人这一辈子，一定要在冬天看一场“吉林雾凇”！" data-date="12-24 22:53" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-24 22:53</span>
          <span class="news-item-title">人这一辈子，一定要在冬天看一场“吉林雾凇”！</span>
          <span class="news-value-point">💡 冬天的浪漫</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/laptops/macbooks/grab-apples-macbook-air-with-m5-at-usd300-off-best-buy-discounts-every-13-inch-and-15-inch-configuration-for-christmas" target="_blank" rel="noopener" data-cat="zonghe" data-summary="苹果搭载M5芯片的MacBook Air系列迎来圣诞优惠，13英寸入门款降至999美元，15英寸大屏版起售价为1199美元。" data-title="Grab Apple&#39;s MacBook Air with M5 at $300 off" data-date="12-24 22:49" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-24 22:49</span>
          <span class="news-item-title">以立减300美元的价格入手搭载M5芯片的苹果MacBook Air</span>
          <span class="news-item-title-en">Grab Apple's MacBook Air with M5 at $300 off</span>
          <span class="news-value-point">💡 苹果搭载M5芯片的MacBook Air系列迎来圣诞优惠，13英寸入门款降至999美元，15英寸大屏版起售价为1199美元</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-24/10754396.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网成都12月24日电 (王利文)“安全不是成本，是保命的本钱。”12月24日，四川省人民政府新闻办公室在四川新闻发布厅举行“万千气象看四川·起步奋进‘十五五’”系列主题新闻发布会，解读《四川省应急管理“十五五”规划》(下称《规划》)。四川省应急管理厅厅长刘襄渝表示，“十五五”期间，四川将着眼“防”字做文章，推动应急管理从“治已病”向“治未病”转变，把重大风险隐患当成事故来对待，让群众在灾害面前多一分安心、少一分损失。" data-title="四川应急管理“十五五”期间将着眼“防”字做文章" data-date="12-24 22:21" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-24 22:21</span>
          <span class="news-item-title">四川应急管理“十五五”期间将着眼“防”字做文章</span>
          <span class="news-value-point">💡 中新网成都12月24日电 (王利文)“安全不是成本，是保命的本钱</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-25 03:01（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
