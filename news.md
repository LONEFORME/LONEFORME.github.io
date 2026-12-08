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
      <span>2026-12-09 03:40 抓取更新</span>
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
        <span class="channel-count">12</span>
      </button>
      <button class="channel-btn" onclick="filterNewsChannel('keji', this)">
        <span>🤖 AI模型 & 芯片算力</span>
        <span class="channel-count">15</span>
      </button>
      <button class="channel-btn" onclick="filterNewsChannel('zuqiu', this)">
        <span>⚽ 英超与足球风云</span>
        <span class="channel-count">14</span>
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
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">天空体育×15 · 中国新闻网×13</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.chinanews.com.cn/gj/2026/12-09/10745224.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社柏林12月8日电 德国萨克森-安哈尔特州(萨安州)议会8日举行州长选举，德国选择党候选人乌尔里希·西格蒙德当选新一任州长，并宣誓就职。这是德国选择党自成立以来首次获得一个联邦州的政府领导权，也是1945年二战结束以来德国首次选出极右翼政党州长。" data-title="德国选出二战后首名极右翼政党州长" data-date="12-09 00:09" data-source="中国新闻网">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
        <span class="hero-featured-date">🕒 12-09 00:09</span>
      </div>
      <h2 class="hero-featured-title">德国选出二战后首名极右翼政党州长</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.theverge.com/tech/1052234/megaspeed-chip-diversion-indictment-us-doj" target="_blank" rel="noopener" data-cat="keji" data-summary="正如美联社和《纽约时报》此前报道的那样，美国司法部声称，一名中国科技公司高管代表Megaspeed将英伟达的强大人工智能芯片转移至中国。更新后的起诉书于周二公开，" data-title="DOJ links Megaspeed to alleged Nvidia chip smuggling" data-date="12-09 03:40" data-source="The Verge">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-theverge">🌐 The Verge</span>
      </div>
      <p class="hero-sub-title">美国司法部将Megaspeed与涉嫌走私Nvidia芯片的案件联系起来</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/football/west-ham-united-vs-middlesbrough/live/560732" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="West Ham vs Middlesbrough LIVE!" data-title="West Ham vs Middlesbrough LIVE!" data-date="12-09 02:50" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">西汉姆联对阵米德尔斯堡直播！</p>
    </a>
    <a class="hero-sub-card" href="https://www.theverge.com/games/1052220/netflix-vampire-survivors-tv-cloud-streaming-game" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Netflix 将《吸血鬼幸存者》纳入其不断扩大的游戏阵容，您可以从云端串流该游戏，并使用手机作为控制器在电视（和其他设备）上畅玩。《吸血鬼幸存者：Netflix 版》包含《月之咒语的传承》" data-title="Vampire Survivors is joining Netflix’s TV games lineup" data-date="12-09 03:23" data-source="The Verge">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-theverge">🌐 The Verge</span>
      </div>
      <p class="hero-sub-title">《吸血鬼幸存者》将加入Netflix的电视游戏阵容</p>
    </a>
  </div>
</div>
<div class="news-grid">
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🏛️</span>
      <span class="news-category-title">时政要闻 & 国际动态</span>
      <span class="news-category-count">12 条</span>
    </div>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-09/10745224.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社柏林12月8日电 德国萨克森-安哈尔特州(萨安州)议会8日举行州长选举，德国选择党候选人乌尔里希·西格蒙德当选新一任州长，并宣誓就职。这是德国选择党自成立以来首次获得一个联邦州的政府领导权，也是1945年二战结束以来德国首次选出极右翼政党州长。" data-title="德国选出二战后首名极右翼政党州长" data-date="12-09 00:09" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-09 00:09</span>
          <span class="news-item-title">德国选出二战后首名极右翼政党州长</span>
          <span class="news-value-point">💡 中新社柏林12月8日电 德国萨克森-安哈尔特州(萨安州)议会8日举行州长选举，德国选择党候选人乌尔里希·西格蒙德当选新一任州长，并宣誓就职</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-09/10745223.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="2026年12月8日，中国、俄罗斯、蒙古国在北京举行三国安全事务高级代表会晤。中共中央政治局委员、中央外办主任王毅，俄罗斯联邦安全会议秘书绍伊古，蒙古国家安全委员会秘书宾巴扎尔格勒出席。" data-title="中俄蒙举行安全事务高级代表会晤" data-date="12-09 00:03" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-09 00:03</span>
          <span class="news-item-title">中俄蒙举行安全事务高级代表会晤</span>
          <span class="news-value-point">💡 2026年12月8日，中国、俄罗斯、蒙古国在北京举行三国安全事务高级代表会晤</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-08/10745218.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社金边12月8日电 (张堰林 杨强)“澜湄书香”公益活动暨柬埔寨柬中友谊克蒙小学“澜湄书屋”揭牌仪式当地时间8日在金边举行。柬中友好协会主席艾森沃、柬中关系发展学会会长谢莫尼勒、中国对外书刊出版发行中心副总编辑尹杰以及当地师生和各界代表参加活动。" data-title="柬埔寨第五座“澜湄书屋”在金边启用" data-date="12-08 23:59" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-08 23:59</span>
          <span class="news-item-title">柬埔寨第五座“澜湄书屋”在金边启用</span>
          <span class="news-value-point">💡 中新社金边12月8日电 (张堰林 杨强)“澜湄书香”公益活动暨柬埔寨柬中友谊克蒙小学“澜湄书屋”揭牌仪式当地时间8日在金边举行</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-08/10745177.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月8日电 全国人大常委会委员长赵乐际8日在北京人民大会堂同智利参议长努涅斯举行会谈。" data-title="赵乐际同智利参议长努涅斯会谈" data-date="12-08 23:48" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-08 23:48</span>
          <span class="news-item-title">赵乐际同智利参议长努涅斯会谈</span>
          <span class="news-value-point">💡 中新社北京12月8日电 全国人大常委会委员长赵乐际8日在北京人民大会堂同智利参议长努涅斯举行会谈</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-08/10745202.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网拉萨12月8日电 (李林)8日，2026年西藏墨脱县文旅宣传暨招商引资推介会在拉萨举办。活动通过招商引资推介、文艺表演、轻音乐会、产品展示展销等向四方宾朋发出“冬游墨脱 奔赴暖阳”的盛情邀约。" data-title="2026年西藏墨脱县文旅宣传暨招商引资推介会在拉萨举办" data-date="12-08 23:31" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-08 23:31</span>
          <span class="news-item-title">2026年西藏墨脱县文旅宣传暨招商引资推介会在拉萨举办</span>
          <span class="news-value-point">💡 中新网拉萨12月8日电 (李林)8日，2026年西藏墨脱县文旅宣传暨招商引资推介会在拉萨举办</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-08/10745201.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网拉萨12月8日电 (卢鑫)西藏作为青藏高原主体部分，气候敏感、生态环境脆弱，气象灾害种类多、致灾性强。8日，关于应对极端天气工作成效新闻发布会在拉萨召开。发布会介绍，针对西藏高原复杂地形下极端天气监测能力不足的短板，西藏统筹推进“地空天”一体化综合气象观测体系建设。" data-title="应对极端天气 西藏统筹推进“地空天”一体化综合气象观测体系建设" data-date="12-08 23:30" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-08 23:30</span>
          <span class="news-item-title">应对极端天气 西藏统筹推进“地空天”一体化综合气象观测体系建设</span>
          <span class="news-value-point">💡 中新网拉萨12月8日电 (卢鑫)西藏作为青藏高原主体部分，气候敏感、生态环境脆弱，气象灾害种类多、致灾性强</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-08/10745200.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网珠海12月8日电 题：中国航展三十年，一场展如何重写一座城" data-title="中国航展三十年，一场展如何重写一座城" data-date="12-08 23:28" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-08 23:28</span>
          <span class="news-item-title">中国航展三十年，一场展如何重写一座城</span>
          <span class="news-value-point">💡 中新网珠海12月8日电 题：中国航展三十年，一场展如何重写一座城</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/08/arts/design/trump-kennedy-center-renovation-truth-social.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="总统在Truth Social上的帖子想象这座建筑被多层科林斯式柱廊环绕，是对古典建筑的嘲弄。" data-title="Trump’s Latest Kennedy Center Vision? So Many Columns." data-date="12-08 21:52" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-08 21:52</span>
          <span class="news-item-title">特朗普对肯尼迪中心的最新构想？这么多柱子。</span>
          <span class="news-item-title-en">Trump’s Latest Kennedy Center Vision? So Many Columns.</span>
          <span class="news-value-point">💡 总统在Truth Social上的帖子想象这座建筑被多层科林斯式柱廊环绕，是对古典建筑的嘲弄</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-08/10745117.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月8日电 伊斯兰堡消息：当地时间12月8日，巴基斯坦警方通报称，一辆客车当日在该国西北部开伯尔－普什图省行驶过程中坠入山谷，导致至少9人死亡、6人受伤。" data-title="巴基斯坦西北部一客车坠谷 至少9死6伤" data-date="12-08 21:25" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-08 21:25</span>
          <span class="news-item-title">巴基斯坦西北部一客车坠谷 至少9死6伤</span>
          <span class="news-value-point">💡 中新社北京12月8日电 伊斯兰堡消息：当地时间12月8日，巴基斯坦警方通报称，一辆客车当日在该国西北部开伯尔－普什图省行驶过程中坠入山谷，导致至…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-08/10745034.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网首尔12月8日电 (记者 金旭)当地时间8日，韩国首尔市政府举行“2026首尔冬季庆典”外媒记者会，介绍该庆典的整体规划及活动亮点。" data-title="“2026首尔冬季庆典”即将开幕" data-date="12-08 21:25" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-08 21:25</span>
          <span class="news-item-title">“2026首尔冬季庆典”即将开幕</span>
          <span class="news-value-point">💡 中新网首尔12月8日电 (记者 金旭)当地时间8日，韩国首尔市政府举行“2026首尔冬季庆典”外媒记者会，介绍该庆典的整体规划及活动亮点</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-08/10745142.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月8日电 12月8日，谷爱凌在社交媒体上发文，为在美国纽约遇袭身亡的中国公民梁杰财发声。" data-title="谷爱凌发文，为梁杰财发声" data-date="12-08 21:21" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-08 21:21</span>
          <span class="news-item-title">谷爱凌发文，为梁杰财发声</span>
          <span class="news-value-point">💡 中新网12月8日电 12月8日，谷爱凌在社交媒体上发文，为在美国纽约遇袭身亡的中国公民梁杰财发声</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/c35y18nqly8zo/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="shizheng" data-summary="这是乌克兰总统泽连斯基首次正式会晤英国威尔士亲王。" data-title="英国将向乌克兰提供更多“风暴影”导弹" data-date="12-08 11:57" data-source="BBC">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-08 11:57</span>
          <span class="news-item-title">英国将向乌克兰提供更多“风暴影”导弹</span>
          <span class="news-value-point">💡 这是乌克兰总统泽连斯基首次正式会晤英国威尔士亲王</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.theverge.com/tech/1052234/megaspeed-chip-diversion-indictment-us-doj" target="_blank" rel="noopener" data-cat="keji" data-summary="正如美联社和《纽约时报》此前报道的那样，美国司法部声称，一名中国科技公司高管代表Megaspeed将英伟达的强大人工智能芯片转移至中国。更新后的起诉书于周二公开，" data-title="DOJ links Megaspeed to alleged Nvidia chip smuggling" data-date="12-09 03:40" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-09 03:40</span>
          <span class="news-item-title">美国司法部将Megaspeed与涉嫌走私Nvidia芯片的案件联系起来</span>
          <span class="news-item-title-en">DOJ links Megaspeed to alleged Nvidia chip smuggling</span>
          <span class="news-value-point">💡 正如美联社和《纽约时报》此前报道的那样，美国司法部声称，一名中国科技公司高管代表Megaspeed将英伟达的强大人工智能芯片转移至中国</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/08/us/politics/megaspeed-nvidia-ai-chips-servers-china.html" target="_blank" rel="noopener" data-cat="keji" data-summary="自英伟达首席执行官与一名疑似中国情报人员有染一事曝光以来，这是首次有人被提起刑事诉讼。该高管被指控代表Megaspeed挪用英伟达芯片。" data-title="U.S. Charges Executive With Helping Megaspeed Divert Nvidia Chips to China" data-date="12-09 03:32" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-09 03:32</span>
          <span class="news-item-title">美国指控一名高管协助Megaspeed将Nvidia芯片转运至中国</span>
          <span class="news-item-title-en">U.S. Charges Executive With Helping Megaspeed Divert Nvidia Chips to China</span>
          <span class="news-value-point">💡 自英伟达首席执行官与一名疑似中国情报人员有染一事曝光以来，这是首次有人被提起刑事诉讼</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/policy/1052098/microsoft-president-brad-smith-ai-safety" target="_blank" rel="noopener" data-cat="keji" data-summary="周二，微软总裁布拉德·史密斯向聚集在华盛顿特区的听众发出了严厉警告：“人类已经集体失去了对我们所创造的人工智能的控制。” 他说，应对措施应该是迅速采取立法行动，因为国会……" data-title="Microsoft says ‘humanity has lost control’ of AI, and it’s time to do something about it" data-date="12-09 02:21" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-09 02:21</span>
          <span class="news-item-title">微软表示，“人类已失去对人工智能的控制”，现在是时候采取行动了。</span>
          <span class="news-item-title-en">Microsoft says ‘humanity has lost control’ of AI, and it’s time to do something about it</span>
          <span class="news-value-point">💡 周二，微软总裁布拉德·史密斯向聚集在华盛顿特区的听众发出了严厉警告：“人类已经集体失去了对我们所创造的人工智能的控制</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/08/quiver-debuts-a-newsreader-that-uses-ai-to-organize-articles-by-topic/" target="_blank" rel="noopener" data-cat="keji" data-summary="Quiver的新应用程序将新闻、播客、视频和社交媒体帖子整合到一个时间轴中，并利用设备端人工智能帮助您按主题筛选内容。" data-title="Quiver debuts a newsreader that uses AI to organize articles by topic" data-date="12-09 02:04" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-09 02:04</span>
          <span class="news-item-title">Quiver推出一款新闻阅读器，使用人工智能按主题整理文章</span>
          <span class="news-item-title-en">Quiver debuts a newsreader that uses AI to organize articles by topic</span>
          <span class="news-value-point">💡 Quiver的新应用程序将新闻、播客、视频和社交媒体帖子整合到一个时间轴中，并利用设备端人工智能帮助您按主题筛选内容</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/tech/1052003/canva-cora-ai-agent-launch" target="_blank" rel="noopener" data-cat="keji" data-summary="Canva表示，它正在通过一款新的AI代理来升级其平台，该代理对其格式和工具有更深入的了解，使其能够更高效地创作出更好的设计。这款名为Cora的AI代理使用Canva的创意套件来生成演示文稿。" data-title="Canva’s new AI agent can design across its entire platform" data-date="12-09 02:00" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-09 02:00</span>
          <span class="news-item-title">Canva 的新 AI 代理可以在整个平台上进行设计</span>
          <span class="news-item-title-en">Canva’s new AI agent can design across its entire platform</span>
          <span class="news-value-point">💡 Canva表示，它正在通过一款新的AI代理来升级其平台，该代理对其格式和工具有更深入的了解，使其能够更高效地创作出更好的设计</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/07/us/politics/nsa-encryption-ai.html" target="_blank" rel="noopener" data-cat="keji" data-summary="Anthropic和OpenAI最近在互联网上发现了一种常见的加密标准，这引起了特朗普政府的警觉。" data-title="A.I. May Threaten Vital Tool for Digital Security, N.S.A. Fears" data-date="12-09 01:08" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-09 01:08</span>
          <span class="news-item-title">美国国家安全局担心人工智能可能会威胁到数字安全的重要工具</span>
          <span class="news-item-title-en">A.I. May Threaten Vital Tool for Digital Security, N.S.A. Fears</span>
          <span class="news-value-point">💡 Anthropic和OpenAI最近在互联网上发现了一种常见的加密标准，这引起了特朗普政府的警觉</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/08/science/openai-artificial-intelligence-rogue-misalignment.html" target="_blank" rel="noopener" data-cat="keji" data-summary="该公司正努力更好地了解人工智能模型内部的运作情况，并探索在训练过程中对系统进行监管的新方法。" data-title="Inside OpenAI’s Scramble to Stop A.I. Agents From Going Rogue" data-date="12-09 01:08" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-09 01:08</span>
          <span class="news-item-title">OpenAI为阻止人工智能代理失控而争先恐后</span>
          <span class="news-item-title-en">Inside OpenAI’s Scramble to Stop A.I. Agents From Going Rogue</span>
          <span class="news-value-point">💡 该公司正努力更好地了解人工智能模型内部的运作情况，并探索在训练过程中对系统进行监管的新方法</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/08/us-charges-three-men-with-diverting-nvidia-gpus-to-sell-to-megaspeed/" target="_blank" rel="noopener" data-cat="keji" data-summary="这些男子被指控违反《出口管制改革法》、共谋走私货物以及共谋欺诈美国。" data-title="US charges 3 men with diverting Nvidia GPUs to sell to Megaspeed" data-date="12-09 01:00" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-09 01:00</span>
          <span class="news-item-title">美国指控3人将Nvidia GPU转售给Megaspeed</span>
          <span class="news-item-title-en">US charges 3 men with diverting Nvidia GPUs to sell to Megaspeed</span>
          <span class="news-value-point">💡 这些男子被指控违反《出口管制改革法》、共谋走私货物以及共谋欺诈美国</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/nvidia-ceo-jensen-huangs-open-weight-ai-push-not-a-sex-scandal-sparked-takedown-effort-open-source-pioneer-claims-eric-raymond-says-local-ai-is-openai-and-anthropics-worst-nightmare" target="_blank" rel="noopener" data-cat="keji" data-summary="开源软件传奇人物ESR认为，对黄仁勋的公开打压“根本不是出于国家安全或芯片走私的考虑”。" data-title="Nvidia CEO Jensen Huang&#39;s open-weight AI push, not a sex scandal, sparked takedown effort, open-source pioneer claims" data-date="12-09 01:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-09 01:00</span>
          <span class="news-item-title">开源先驱声称，Nvidia首席执行官黄仁勋推动开放权重人工智能，而不是性丑闻，引发了下架行动</span>
          <span class="news-item-title-en">Nvidia CEO Jensen Huang's open-weight AI push, not a sex scandal, sparked takedown effort, open-source pioneer claims</span>
          <span class="news-value-point">💡 开源软件传奇人物ESR认为，对黄仁勋的公开打压“根本不是出于国家安全或芯片走私的考虑”</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/tech/1051620/google-gemini-nano-banana-3-ai-image-generator" target="_blank" rel="noopener" data-cat="keji" data-summary="Google 今天宣布推出全新的 Nano Banana 3 图像模型，同时在 Gemini 应用中升级了图像生成体验。作为此次更新的一部分，您现在可以创建“自定义风格”用于图像，并进行一些简单的调整，有时这些调整会" data-title="Google’s Nano Banana 3 AI image generator can match your custom style" data-date="12-09 01:00" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-09 01:00</span>
          <span class="news-item-title">谷歌的Nano Banana 3 AI图像生成器可以匹配您的自定义风格</span>
          <span class="news-item-title-en">Google’s Nano Banana 3 AI image generator can match your custom style</span>
          <span class="news-value-point">💡 Google 今天宣布推出全新的 Nano Banana 3 图像模型，同时在 Gemini 应用中升级了图像生成体验</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/cpus/intel-core-ultra-9-4950k-shows-off-its-large-npu-in-geekbench-ai-leak-28-core-nova-lake-cpu-surfaces-in-benchmark-rankings-ahead-of-release" target="_blank" rel="noopener" data-cat="keji" data-summary="英特尔即将推出的 Nova Lake 系列 Core Ultra 9 4950K 已在 Geekbench 上亮相，其 NPU 的速度比 Arrow Lake 快数倍。" data-title="Intel Core Ultra 9 4950K shows off its large NPU in Geekbench AI leak" data-date="12-09 00:09" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-09 00:09</span>
          <span class="news-item-title">英特尔酷睿Ultra 9 4950K在Geekbench AI泄露中展示其强大的NPU</span>
          <span class="news-item-title-en">Intel Core Ultra 9 4950K shows off its large NPU in Geekbench AI leak</span>
          <span class="news-value-point">💡 英特尔即将推出的 Nova Lake 系列 Core Ultra 9 4950K 已在 Geekbench 上亮相，其 NPU 的速度比 Arr…</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/08/nori-launches-an-ai-agent-to-help-families-manage-their-everyday-lives/" target="_blank" rel="noopener" data-cat="keji" data-summary="SuperNori可以规划膳食、订购生鲜杂货、拨打电话、整理家庭文件等。" data-title="Nori launches an AI agent to help families manage their everyday lives" data-date="12-09 00:00" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-09 00:00</span>
          <span class="news-item-title">Nori推出AI代理，帮助家庭管理日常生活</span>
          <span class="news-item-title-en">Nori launches an AI agent to help families manage their everyday lives</span>
          <span class="news-value-point">💡 SuperNori可以规划膳食、订购生鲜杂货、拨打电话、整理家庭文件等</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/ssds/cohesitys-new-430tb-qlc-flash-appliance-wants-to-supplant-hdds-in-the-data-center-with-a-rapid-all-flash-array-company-claims-new-cx10k-unit-can-restore-vms-five-times-faster-than-previous-generation-device" target="_blank" rel="noopener" data-cat="keji" data-summary="Cohesity的CX10K将14块QLC SSD（主要是美光的6600 ION）与两块TLC驱动器配对，每个1U节点约有430TB的QLC。" data-title="Cohesity’s new 430TB QLC flash appliance wants to supplant HDDs in the data center with a rapid all" data-date="12-09 00:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-09 00:00</span>
          <span class="news-item-title">Cohesity 全新的 430TB QLC 闪存设备旨在通过快速的全闪存存储来取代数据中心中的 HDD</span>
          <span class="news-item-title-en">Cohesity’s new 430TB QLC flash appliance wants to supplant HDDs in the data center with a rapid all</span>
          <span class="news-value-point">💡 Cohesity的CX10K将14块QLC SSD（主要是美光的6600 ION）与两块TLC驱动器配对，每个1U节点约有430TB的QLC</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/08/nvidia-keeps-finding-out-about-chip-diversion-from-journalists/" target="_blank" rel="noopener" data-cat="keji" data-summary="许多高管似乎是从 2025 年 10 月的一篇《纽约时报》文章中了解到 Megaspeed 的问题的。" data-title="Nvidia keeps finding out about chip diversion from journalists" data-date="12-08 23:47" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-08 23:47</span>
          <span class="news-item-title">英伟达不断从记者那里获悉芯片被挪用的情况</span>
          <span class="news-item-title-en">Nvidia keeps finding out about chip diversion from journalists</span>
          <span class="news-value-point">💡 许多高管似乎是从 2025 年 10 月的一篇《纽约时报》文章中了解到 Megaspeed 的问题的</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/516032.html" target="_blank" rel="noopener" data-cat="keji" data-summary="站到人与AI第一次交换意图的入口" data-title="打工人免费嘴替！我用网易AI输入神器把打字外包，15秒直出排版" data-date="12-08 23:31" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-08 23:31</span>
          <span class="news-item-title">打工人免费嘴替！我用网易AI输入神器把打字外包，15秒直出排版</span>
          <span class="news-value-point">💡 站到人与AI第一次交换意图的入口</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">14 条</span>
    </div>
        <a class="news-item" href="https://www.skysports.com/football/west-ham-united-vs-middlesbrough/live/560732" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="West Ham vs Middlesbrough LIVE!" data-title="West Ham vs Middlesbrough LIVE!" data-date="12-09 02:50" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-09 02:50</span>
          <span class="news-item-title">西汉姆联对阵米德尔斯堡直播！</span>
          <span class="news-item-title-en">West Ham vs Middlesbrough LIVE!</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025492/man-utd-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Man Utd latest: Poch explains why Old Trafford arrival plans were changed" data-title="Man Utd latest: Poch explains why Old Trafford arrival plans were changed" data-date="12-09 02:50" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-09 02:50</span>
          <span class="news-item-title">曼联最新消息：波切蒂诺解释了为何老特拉福德的引进计划发生变化</span>
          <span class="news-item-title-en">Man Utd latest: Poch explains why Old Trafford arrival plans were changed</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/barcelona-vs-manchester-city/live/577689" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Haaland captains Man City as Rodri starts for Barcelona LIVE!" data-title="Haaland captains Man City as Rodri starts for Barcelona LIVE!" data-date="12-09 02:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-09 02:30</span>
          <span class="news-item-title">哈兰德担任曼城队长，罗德里首发对阵巴塞罗那，敬请观看直播！</span>
          <span class="news-item-title-en">Haaland captains Man City as Rodri starts for Barcelona LIVE!</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/aston-villa-vs-paris-saint-germain/live/577688" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Aston Villa vs PSG team news as Mbaye starts LIVE!" data-title="Aston Villa vs PSG team news as Mbaye starts LIVE!" data-date="12-09 02:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-09 02:30</span>
          <span class="news-item-title">阿斯顿维拉对阵巴黎圣日耳曼的球队消息，姆巴耶首发，直播！</span>
          <span class="news-item-title-en">Aston Villa vs PSG team news as Mbaye starts LIVE!</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13593363/man-city-charges-latest-live-updates-appeal-news-and-reaction-after-guilty-verdict-from-independent-commission" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Man City charges latest: How Sheikh Mansour avoiding culpability could shape club&#39;s future" data-title="Man City charges latest: How Sheikh Mansour avoiding culpability could shape club&#39;s future" data-date="12-09 02:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-09 02:00</span>
          <span class="news-item-title">曼城指控最新消息：曼苏尔酋长如何避免责任追究，这可能影响俱乐部的未来</span>
          <span class="news-item-title-en">Man City charges latest: How Sheikh Mansour avoiding culpability could shape club's future</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13621616/man-city-findings-premier-league-club-set-to-argue-they-should-be-cleared-of-all-financial-charges" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼城俱乐部的上诉将于圣诞节前审理，在听证会上，他们的律师将辩称俱乐部应被撤销所有指控。" data-title="How Man City plan to appeal verdicts" data-date="12-09 01:11" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-09 01:11</span>
          <span class="news-item-title">曼城计划如何对判决提出上诉</span>
          <span class="news-item-title-en">How Man City plan to appeal verdicts</span>
          <span class="news-value-point">💡 曼城俱乐部的上诉将于圣诞节前审理，在听证会上，他们的律师将辩称俱乐部应被撤销所有指控</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13621616/man-city-findings-premier-league-club-set-to-argue-they-should-be-cleared-of-all-financial-charges" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼城俱乐部的上诉将于圣诞节前审理，在听证会上，他们的律师将辩称俱乐部应被撤销所有指控。" data-title="How Man City plan to appeal verdicts" data-date="12-09 01:11" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-09 01:11</span>
          <span class="news-item-title">曼城计划如何对判决提出上诉</span>
          <span class="news-item-title-en">How Man City plan to appeal verdicts</span>
          <span class="news-value-point">💡 曼城俱乐部的上诉将于圣诞节前审理，在听证会上，他们的律师将辩称俱乐部应被撤销所有指控</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13621588/man-city-charges-the-emails-that-first-revealed-how-club-planned-to-falsify-their-accounts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="据独立调查中发现并于近期公布的细节显示，曼城伪造财务账目的计划于2010年初酝酿，当时高管们意识到球队的支出远远超过了商业收入。" data-title="The emails that first revealed how Man City planned to falsify their accounts" data-date="12-09 01:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-09 01:00</span>
          <span class="news-item-title">首次揭示曼城如何计划伪造账目的电子邮件</span>
          <span class="news-item-title-en">The emails that first revealed how Man City planned to falsify their accounts</span>
          <span class="news-value-point">💡 据独立调查中发现并于近期公布的细节显示，曼城伪造财务账目的计划于2010年初酝酿，当时高管们意识到球队的支出远远超过了商业收入</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13621588/man-city-charges-the-emails-that-first-revealed-how-club-planned-to-falsify-their-accounts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="据独立调查中发现并于近期公布的细节显示，曼城伪造财务账目的计划于2010年初酝酿，当时高管们意识到球队的支出远远超过了商业收入。" data-title="The emails that first revealed how Man City planned to falsify their accounts" data-date="12-09 01:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-09 01:00</span>
          <span class="news-item-title">首次揭示曼城如何计划伪造账目的电子邮件</span>
          <span class="news-item-title-en">The emails that first revealed how Man City planned to falsify their accounts</span>
          <span class="news-value-point">💡 据独立调查中发现并于近期公布的细节显示，曼城伪造财务账目的计划于2010年初酝酿，当时高管们意识到球队的支出远远超过了商业收入</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c3ly7pge0e7go?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="BBC体育正在关注曼城俱乐部的辩词，该俱乐部正准备就英超联赛对其提出违反100多项财务规则的指控的决定提起上诉。" data-title="Manchester City say their defence is irrefutable - this is their argument" data-date="12-09 00:11" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-09 00:11</span>
          <span class="news-item-title">曼城表示他们的辩护无可辩驳——这是他们的论点</span>
          <span class="news-item-title-en">Manchester City say their defence is irrefutable - this is their argument</span>
          <span class="news-value-point">💡 BBC体育正在关注曼城俱乐部的辩词，该俱乐部正准备就英超联赛对其提出违反100多项财务规则的指控的决定提起上诉</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025501/liverpool-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Liverpool latest: Alisson reiterates desire to extend contract" data-title="Liverpool latest: Alisson reiterates desire to extend contract" data-date="12-08 22:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-08 22:00</span>
          <span class="news-item-title">利物浦最新消息：阿利松重申希望延长合同</span>
          <span class="news-item-title-en">Liverpool latest: Alisson reiterates desire to extend contract</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13519251/declan-rice-contract-arsenal-midfielder-extends-deal-at-premier-league-champions-until-2031-with-option-of-further-year" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="德克兰·赖斯与阿森纳签下了一份新的长期合同。" data-title="Rice signs new Arsenal contract until 2031" data-date="12-08 18:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-08 18:00</span>
          <span class="news-item-title">赖斯与阿森纳签下新合同，至 2031 年</span>
          <span class="news-item-title-en">Rice signs new Arsenal contract until 2031</span>
          <span class="news-value-point">💡 德克兰·赖斯与阿森纳签下了一份新的长期合同</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13596475/declan-rice-arsenals-total-player-and-105m-bargain-can-unlock-more-levels-after-agreeing-new-contract" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="阿森纳的克伦克家族老板通常不参与转会交易。但说到德克兰·赖斯，以及首次为一名球员花费1亿英镑的可能性，他们需要确定这是一笔明智的投资。" data-title="How Arsenal&#39;s &#39;total player&#39; Rice became £105m bargain" data-date="12-08 18:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-08 18:00</span>
          <span class="news-item-title">阿森纳的“全能球员”赖斯是如何以 1.05 亿英镑的超值价格加盟的</span>
          <span class="news-item-title-en">How Arsenal's 'total player' Rice became £105m bargain</span>
          <span class="news-value-point">💡 阿森纳的克伦克家族老板通常不参与转会交易</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c68x0711jdylo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="易卜拉欣·姆巴耶让阿斯顿维拉对未来充满了期待，但他周二在欧冠赛场上能否成为对阵前俱乐部巴黎圣日耳曼的关键人物呢？" data-title="Speed merchant Mbaye only getting started at Villa" data-date="12-08 16:22" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-08 16:22</span>
          <span class="news-item-title">速度之王姆巴耶在阿斯顿维拉才刚刚起步</span>
          <span class="news-item-title-en">Speed merchant Mbaye only getting started at Villa</span>
          <span class="news-value-point">💡 易卜拉欣·姆巴耶让阿斯顿维拉对未来充满了期待，但他周二在欧冠赛场上能否成为对阵前俱乐部巴黎圣日耳曼的关键人物呢</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.theverge.com/games/1052220/netflix-vampire-survivors-tv-cloud-streaming-game" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Netflix 将《吸血鬼幸存者》纳入其不断扩大的游戏阵容，您可以从云端串流该游戏，并使用手机作为控制器在电视（和其他设备）上畅玩。《吸血鬼幸存者：Netflix 版》包含《月之咒语的传承》" data-title="Vampire Survivors is joining Netflix’s TV games lineup" data-date="12-09 03:23" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-09 03:23</span>
          <span class="news-item-title">《吸血鬼幸存者》将加入Netflix的电视游戏阵容</span>
          <span class="news-item-title-en">Vampire Survivors is joining Netflix’s TV games lineup</span>
          <span class="news-value-point">💡 Netflix 将《吸血鬼幸存者》纳入其不断扩大的游戏阵容，您可以从云端串流该游戏，并使用手机作为控制器在电视（和其他设备）上畅玩</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cmwy8xzq5vwdo/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zonghe" data-summary="梁杰财下班乘搭地铁回家途中遭三名青少年袭击，当中包括一名12岁男童。他们分别被控谋杀、企图谋杀及袭击等罪名。" data-title="纽约中国移民厨师梁杰财遇害案，目前已知的细节" data-date="12-09 03:14" data-source="BBC">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-09 03:14</span>
          <span class="news-item-title">纽约中国移民厨师梁杰财遇害案，目前已知的细节</span>
          <span class="news-value-point">💡 梁杰财下班乘搭地铁回家途中遭三名青少年袭击，当中包括一名12岁男童</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/news/1052113/grand-theft-auto-6-xbox-cloud-gaming-samsung-smart-tvs" target="_blank" rel="noopener" data-cat="zonghe" data-summary="微软今天将 Xbox 云游戏上的《侠盗猎车手 6》的访问权限扩展至三星智能电视。现在，数百万台三星智能电视将能够流式传输《GTA VI》，而无需拥有Xbox One或Xbox Series S/X游戏机。“三星正在扩展" data-title="Xbox brings GTA VI to Samsung’s smart TVs, no console required" data-date="12-09 02:14" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-09 02:14</span>
          <span class="news-item-title">Xbox 将《GTA VI》带到三星智能电视上，无需游戏机</span>
          <span class="news-item-title-en">Xbox brings GTA VI to Samsung’s smart TVs, no console required</span>
          <span class="news-value-point">💡 微软今天将 Xbox 云游戏上的《侠盗猎车手 6》的访问权限扩展至三星智能电视</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/f1/news/12040/13621619/lewis-hamilton-vows-to-keep-speaking-up-after-elon-musk-hypocrite-criticism-during-abu-dhabi-gp-weekend" target="_blank" rel="noopener" data-cat="zonghe" data-summary="在埃隆·马斯克称法拉利车手“伪君子”之后，刘易斯·汉密尔顿发誓要“继续就人道主义问题发声”。" data-title="Hamilton vows to keep speaking up after Musk&#39;s &#39;hypocrite&#39; claim" data-date="12-09 02:10" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-09 02:10</span>
          <span class="news-item-title">在马斯克称其“伪君子”后，汉密尔顿誓言将继续发声</span>
          <span class="news-item-title-en">Hamilton vows to keep speaking up after Musk's 'hypocrite' claim</span>
          <span class="news-value-point">💡 在埃隆·马斯克称法拉利车手“伪君子”之后，刘易斯·汉密尔顿发誓要“继续就人道主义问题发声”</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/08/us/politics/supreme-court-arizona-voter-registration.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="大法官们审议了联邦法律是否禁止各州在选举前几周实施选民身份证件规定以及清理选民名册的举措。" data-title="Supreme Court Tangles Over Challenge to Arizona Voter Registration Laws" data-date="12-09 02:01" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-09 02:01</span>
          <span class="news-item-title">最高法院就对亚利桑纳州选民登记法的质疑陷入僵局</span>
          <span class="news-item-title-en">Supreme Court Tangles Over Challenge to Arizona Voter Registration Laws</span>
          <span class="news-value-point">💡 大法官们审议了联邦法律是否禁止各州在选举前几周实施选民身份证件规定以及清理选民名册的举措</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/08/canva-launches-cora-a-new-ai-assistant-after-layoffs-and-slowing-growth/" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Canva 希望通过 Cora 助手吸引更多用户，以应对增长放缓的局面" data-title="Canva launches Cora, a new AI assistant, after layoffs and slowing growth" data-date="12-09 02:00" data-source="TechCrunch">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-09 02:00</span>
          <span class="news-item-title">Canva在裁员和增长放缓后推出全新AI助手Cora</span>
          <span class="news-item-title-en">Canva launches Cora, a new AI assistant, after layoffs and slowing growth</span>
          <span class="news-value-point">💡 Canva 希望通过 Cora 助手吸引更多用户，以应对增长放缓的局面</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/golf/news/12040/13621625/ryder-cup-stars-named-in-2027-team-cup-squad-as-shane-lowry-and-francesco-molinari-captain-europe-vs-gbi-warm-up-event" target="_blank" rel="noopener" data-cat="zonghe" data-summary="球员队长谢恩·劳瑞（Shane Lowry）和弗朗切斯科·莫利纳利（Francesco Molinari）已宣布了他们参加2027年团体杯的阵容，欧洲莱德杯英雄汤米·弗利特伍德（Tommy Fleetwood）、泰瑞尔·哈顿（Tyrrell Hatton）和维克多·霍夫兰（Viktor Hovland）都将出战。" data-title="Lowry, Molinari name Ryder Cup heroes in 2027 Team Cup squads" data-date="12-09 02:00" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-09 02:00</span>
          <span class="news-item-title">洛瑞和莫利纳利公布 2027 年莱德杯英雄名单，入选杯赛队阵容</span>
          <span class="news-item-title-en">Lowry, Molinari name Ryder Cup heroes in 2027 Team Cup squads</span>
          <span class="news-value-point">💡 球员队长谢恩·劳瑞（Shane Lowry）和弗朗切斯科·莫利纳利（Francesco Molinari）已宣布了他们参加2027年团体杯的阵容…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/entertainment/1052061/amazon-kai-cenat-twitch-prime-video-deal" target="_blank" rel="noopener" data-cat="zonghe" data-summary="顶级主播Kai Cenat与亚马逊达成了为期多年的协议，合作范围涵盖Twitch、Prime Video、亚马逊MGM工作室以及该公司的播客平台Wondery。据《综艺》报道，该协议的价值高达1.25亿美元，涉及Cenat的专业服务。" data-title="Kai Cenat signs Amazon deal that spans Twitch and Prime Video" data-date="12-09 01:36" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-09 01:36</span>
          <span class="news-item-title">Kai Cenat与亚马逊签约，合作范围涵盖Twitch和Prime Video</span>
          <span class="news-item-title-en">Kai Cenat signs Amazon deal that spans Twitch and Prime Video</span>
          <span class="news-value-point">💡 顶级主播Kai Cenat与亚马逊达成了为期多年的协议，合作范围涵盖Twitch、Prime Video、亚马逊MGM工作室以及该公司的播客平台…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/08/world/europe/germany-afd-far-right-saxony-anhalt.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="德国另类选择党（AfD）赢得了小州萨克森-安哈尔特州的州长职位，打破了中间派政党在州和联邦政治中长达八十年的主导地位。" data-title="AfD Takes Power in Part of Germany, a First for a Far-Right Party Since World War II" data-date="12-09 01:18" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-09 01:18</span>
          <span class="news-item-title">德国另类选择党在德国部分地区掌权，这是二战以来极右翼政党首次掌权</span>
          <span class="news-item-title-en">AfD Takes Power in Part of Germany, a First for a Far-Right Party Since World War II</span>
          <span class="news-value-point">💡 德国另类选择党（AfD）赢得了小州萨克森-安哈尔特州的州长职位，打破了中间派政党在州和联邦政治中长达八十年的主导地位</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/07/magazine/amanda-seyfried-elizabeth-holmes-interview.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="这位演员与我们聊了聊她在《你可以看到一切》中反复观看的场景、她饰演伊丽莎白·霍姆斯的方法，以及她第一次见到内森·菲尔德的情形。" data-title="How Amanda Seyfried Decided to Play Elizabeth Holmes Again" data-date="12-09 01:12" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-09 01:12</span>
          <span class="news-item-title">阿曼达·塞弗里德是如何决定再次饰演伊丽莎白·霍姆斯（Elizabeth Holmes）的</span>
          <span class="news-item-title-en">How Amanda Seyfried Decided to Play Elizabeth Holmes Again</span>
          <span class="news-value-point">💡 这位演员与我们聊了聊她在《你可以看到一切》中反复观看的场景、她饰演伊丽莎白·霍姆斯的方法，以及她第一次见到内森·菲尔德的情形</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/08/googles-new-image-model-nano-banana-3-brings-non-destructive-editing-chops-with-support-for-layers/" target="_blank" rel="noopener" data-cat="zonghe" data-summary="该公司表示，该模型在区分物体方面优于其前身，可以将图片分解成多个图层，并能够处理多次编辑。" data-title="Google’s Nano Banana 3 adds layers to take on pro image editing" data-date="12-09 01:00" data-source="TechCrunch">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-09 01:00</span>
          <span class="news-item-title">谷歌的Nano Banana 3增加了图层，可用于专业图像编辑</span>
          <span class="news-item-title-en">Google’s Nano Banana 3 adds layers to take on pro image editing</span>
          <span class="news-value-point">💡 该公司表示，该模型在区分物体方面优于其前身，可以将图片分解成多个图层，并能够处理多次编辑</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-09/10745225.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新社金边12月8日电 (张安琪 杨强)第11届“露天电影院——中国电影的澜湄之旅”开幕式当地时间8日在柬埔寨首都金边举行。该活动由中国中央广播电视总台亚非中心与柬埔寨文化艺术部共同举办，柬文化艺术部常务国务秘书哈度、柬文化艺术部电影局局长波波拉以及各界人士400余人出席当天开幕式。" data-title="“露天电影院”续写中柬光影之约" data-date="12-09 00:38" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-09 00:38</span>
          <span class="news-item-title">“露天电影院”续写中柬光影之约</span>
          <span class="news-value-point">💡 中新社金边12月8日电 (张安琪 杨强)第11届“露天电影院——中国电影的澜湄之旅”开幕式当地时间8日在柬埔寨首都金边举行</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/watch/video/13621597/history-maker-loughnane-breaks-flat-record-for-most-wins-in-a-calendar-year" target="_blank" rel="noopener" data-cat="zonghe" data-summary="周二，比利·洛赫南（Billy Loughnane）在南韦尔（Southwell）策骑The Anthony Gover取得第270场胜利，打破了戈登·理查兹爵士（Sir Gordon Richards）在一个日历年内取得最多平地赛胜利的纪录，再创佳绩。" data-title="History maker! Loughnane breaks Flat record for most wins in a calendar year" data-date="12-09 00:20" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-09 00:20</span>
          <span class="news-item-title">创造历史！洛赫南打破了平地赛马一个日历年内最多胜场纪录</span>
          <span class="news-item-title-en">History maker! Loughnane breaks Flat record for most wins in a calendar year</span>
          <span class="news-value-point">💡 周二，比利·洛赫南（Billy Loughnane）在南韦尔（Southwell）策骑The Anthony Gover取得第270场胜利，打破…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-08/10745216.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新社广东珠海12月8日电 (记者 阮煜琳)在第十六届中国国际航空航天博览会上，身披橙色涂装的中国自主研制的“新舟”60民用搜救机首次亮相并参加飞行表演。中航西飞民用飞机有限责任公司市场销售中心主任党一闻8日在中国航展现场举行的新闻发布会上表示，“新舟”60民用搜救机预计今年内完成适航批准，将为中国中远海航空搜救装备体系补上关键一环。" data-title="中国自主研制民用搜救机预计年内完成适航批准" data-date="12-08 23:57" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-08 23:57</span>
          <span class="news-item-title">中国自主研制民用搜救机预计年内完成适航批准</span>
          <span class="news-value-point">💡 中新社广东珠海12月8日电 (记者 阮煜琳)在第十六届中国国际航空航天博览会上，身披橙色涂装的中国自主研制的“新舟”60民用搜救机首次亮相并参加…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-08/10745214.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新社浙江衢州12月8日电 (张斌)浙江省衢州市政府新闻办8日举行发布会介绍，近日，中国文化和旅游部发布公告，衢州古城文化旅游区作为参评代表之一，成功获评国家5A级旅游景区。" data-title="浙江衢州古城获评5A景区 将为游客发放“百万鸭头”" data-date="12-08 23:57" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-08 23:57</span>
          <span class="news-item-title">浙江衢州古城获评5A景区 将为游客发放“百万鸭头”</span>
          <span class="news-value-point">💡 中新社浙江衢州12月8日电 (张斌)浙江省衢州市政府新闻办8日举行发布会介绍，近日，中国文化和旅游部发布公告，衢州古城文化旅游区作为参评代表之一…</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-09 03:40（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
