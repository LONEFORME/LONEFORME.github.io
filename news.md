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
      <span>2026-12-31 23:36 抓取更新</span>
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
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×24 · 天空体育×14</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.chinanews.com.cn/gn/2026/12-31/10758272.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="记者今天(31日)了解到，国家知识产权局印发《知识产权代理业务互联网营销行为规范指引》(以下简称《指引》)。" data-title="国家知识产权局印发《知识产权代理业务互联网营销行为规范指引》" data-date="12-31 23:20" data-source="中国新闻网">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
        <span class="hero-featured-date">🕒 12-31 23:20</span>
      </div>
      <h2 class="hero-featured-title">国家知识产权局印发《知识产权代理业务互联网营销行为规范指引》</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.ithome.com/1/050/665.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 31 日消息，借助开源工具 nv-uefi-unlocker，GitHub 用户 ZuzeTt 于当地时间 12 月 31 日提交了首个 TU106 版 GTX 1650 的解锁报告。他成功将这款原本只有 896 个 CUDA 核心的 GPU 恢复了完整的 TU106 配置，使其 CUDA 核心增至 2304 个，同时激活了“RTX”显卡才有的 RT 核心与 Tensor 核心，整体规格直接提升到 RTX 2070 级别，《赛博朋克 2077》游戏帧率达到解锁前的 3.54 倍之高。ZuzeTt 使用的是 NV UEFI Unlocker 最新 v2.3.0-rc7 实验版本，将该显卡启用的流式多处理器（SM）数量从 14 个增加至 36 个，图形处理集群（GPC）数量从" data-title="英伟达 GTX 1650 显卡上演“开核”奇迹：成功解锁 RT 与 Tensor 核心，2304 核追平 RTX 2070" data-date="12-31 23:11" data-source="IT之家">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-cn">🇨🇳 IT之家</span>
      </div>
      <p class="hero-sub-title">英伟达 GTX 1650 显卡上演“开核”奇迹：成功解锁 RT 与 Tensor 核心，2304 核追平 RTX 2070</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/football/live-blog/12040/13279303/everton-transfers-latest-news-rumours-and-gossip-live-updates-goals-and-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Everton latest: Moyes keen to get January business done early" data-title="Everton latest: Moyes keen to get January business done early" data-date="12-31 22:10" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">Everton latest: Moyes keen to get January business done early</p>
    </a>
    <a class="hero-sub-card" href="https://www.ithome.com/1/050/667.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 31 日消息，今日上午，上海市交通委会同市公安局、市市场监管局约谈滴滴、享道、T3、曹操、高德等 10 家重点网约车与聚合平台。上海市交通委要求各平台以提升市民出行体验为目标，压实主体责任。会议通报了近期运行情况，并围绕元旦、春运期间的出行保障提出四项具体要求：强化枢纽场站、商业密集区域和重点时段的运力调度，优化派单匹配以压降等待和接驾时间；严格规范计价、加价、抽成与费用公示，让乘客付费清楚、驾驶员对账明白；加强叫车、接驾、乘车、送达全过程服务管理，及时处置乘客诉求；健全大客流、极端天气、交通管制等应急响应机制。上海市交通委表示，节日期间将加强监测通报与联合调度督导，推动措施落地。约谈之外，针对跨年夜和元旦假期的客流特征，上海在轨道交通、地面公交和出租汽车三个层面同步做了" data-title="上海约谈滴滴、享道、T3、曹操、高德等 10 家重点网约车及聚合平台，规范计价、加价、抽成与费用公示" data-date="12-31 23:20" data-source="IT之家">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-cn">🇨🇳 IT之家</span>
      </div>
      <p class="hero-sub-title">上海约谈滴滴、享道、T3、曹操、高德等 10 家重点网约车及聚合平台，规范计价、加价、抽成与费用公示</p>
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
        <a class="news-item" href="https://www.nytimes.com/2026/12/31/world/middleeast/iran-war-reaction-trump-us-strikes.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="The comments by the Iranian minister, Abbas Araghchi, came after reports that President Trump was thinking about new military action." data-title="Iran ‘Ready for War,’ Foreign Minister Says, as Trump Considers Renewed Strikes" data-date="12-31 23:08" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-31 23:08</span>
          <span class="news-item-title">Iran ‘Ready for War,’ Foreign Minister Says, as Trump Considers Renewed Strikes</span>
          <span class="news-value-point">💡 The comments by the Iranian minister, Abbas Araghchi, came after reports…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-31/10758251.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京12月31日电(记者 李京泽)2027年全国民政工作会议于12月30日至31日在北京召开。" data-title="2027年全国民政工作会议召开" data-date="12-31 22:53" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-31 22:53</span>
          <span class="news-item-title">2027年全国民政工作会议召开</span>
          <span class="news-value-point">💡 中新网北京12月31日电(记者 李京泽)2027年全国民政工作会议于12月30日至31日在北京召开</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-31/10758263.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="36年：中国外长新年首访必到非洲。" data-title="专访 | 中非携手70载 合作底气从何来？" data-date="12-31 22:49" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-31 22:49</span>
          <span class="news-item-title">专访 | 中非携手70载 合作底气从何来？</span>
          <span class="news-value-point">💡 36年：中国外长新年首访必到非洲</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-31/10758218.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="新年前夕，国家主席习近平通过中央广播电视总台和互联网，发表了二〇二七年新年贺词。他指出——" data-title="习近平：让我们带着热爱和期许，一起奔赴2027" data-date="12-31 22:31" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-31 22:31</span>
          <span class="news-item-title">习近平：让我们带着热爱和期许，一起奔赴2027</span>
          <span class="news-value-point">💡 新年前夕，国家主席习近平通过中央广播电视总台和互联网，发表了二〇二七年新年贺词</span>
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
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-31/10758182.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社约翰内斯堡12月31日电 南非广播公司12月31日报道，经实验室检测确诊，南非报告一例寨卡病毒感染病例，患者近期曾前往越南旅行。南非卫生部门提醒国际旅行人员注意防范。" data-title="南非报告寨卡病毒感染病例  患者曾赴越南旅行" data-date="12-31 20:33" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-31 20:33</span>
          <span class="news-item-title">南非报告寨卡病毒感染病例  患者曾赴越南旅行</span>
          <span class="news-value-point">💡 中新社约翰内斯堡12月31日电 南非广播公司12月31日报道，经实验室检测确诊，南非报告一例寨卡病毒感染病例，患者近期曾前往越南旅行</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cq8eep1234jzo/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="shizheng" data-summary="尽管俄罗斯在乌克兰各地的推进速度有所放缓，但随着这场战争即将届满五周年，针对经济和交通基础设施的袭击已日益成为战争的显著特征，对平民造成严重影响。" data-title="俄乌战争形势在2026年有多出乎预料，未来又将如何发展？" data-date="12-31 19:45" data-source="BBC">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-31 19:45</span>
          <span class="news-item-title">俄乌战争形势在2026年有多出乎预料，未来又将如何发展？</span>
          <span class="news-value-point">💡 尽管俄罗斯在乌克兰各地的推进速度有所放缓，但随着这场战争即将届满五周年，针对经济和交通基础设施的袭击已日益成为战争的显著特征，对平民造成严重影响</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-31/10757996.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月31日电 综合消息：也门胡塞武装31日称，继续对沙特阿拉伯发动打击，对红海沿岸港口发出威胁警告。沙特主导的多国联军当天通报称，拦截并摧毁一枚胡塞武装向利雅得发射的弹道导弹。" data-title="沙特拦截一枚弹道导弹  也门政府军对胡塞武装发动48次空袭" data-date="12-31 16:37" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-31 16:37</span>
          <span class="news-item-title">沙特拦截一枚弹道导弹  也门政府军对胡塞武装发动48次空袭</span>
          <span class="news-value-point">💡 中新社北京12月31日电 综合消息：也门胡塞武装31日称，继续对沙特阿拉伯发动打击，对红海沿岸港口发出威胁警告</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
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
        <a class="news-item" href="https://www.tomshardware.com/software/linux/open-source-nouveau-linux-driver-reaches-60-percent-of-nvidias-binary-performance-year-on-year-10-percent-speed-bump-is-welcome-news-for-open-source-gamers" target="_blank" rel="noopener" data-cat="keji" data-summary="Nouveau Linux graphics driver bumps performance to 60% of Nvidia&#39;s 620.73 binaries — year-on-year 10% speed bump is welcome news for open-source gamers." data-title="Open-source Nouveau Linux driver reaches 60% of Nvidia&#39;s binary performance" data-date="12-31 21:20" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-31 21:20</span>
          <span class="news-item-title">Open-source Nouveau Linux driver reaches 60% of Nvidia's binary performance</span>
          <span class="news-value-point">💡 Nouveau Linux graphics driver bumps performance to 60% of Nvidia's 620.7…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/gpus/gtx-1650-owner-unlocks-full-rtx-2070-core-count-from-salvaged-tu106-silicon-on-budget-card-software-tool-takes-card-from-896-to-2-304-cuda-cores-and-wakes-up-dormant-tensor-cores" target="_blank" rel="noopener" data-cat="keji" data-summary="A GeForce GTX 1650 owner has used the free nv-uefi-unlocker tool to enable 2,304 CUDA cores and dormant Tensor Cores on their card&#39;s salvaged Nvidia TU106 GPU, matching the core count of the RTX 2070 using the same chip." data-title="Budget GTX 1650 unlocked to full RTX 2070 core count via USB tool" data-date="12-31 21:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-31 21:00</span>
          <span class="news-item-title">Budget GTX 1650 unlocked to full RTX 2070 core count via USB tool</span>
          <span class="news-value-point">💡 A GeForce GTX 1650 owner has used the free nv-uefi-unlocker tool to enab…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/tech/1063368/art-2026-best" target="_blank" rel="noopener" data-cat="keji" data-summary="2026 has been the year of the great data center backlash, the 50th anniversary of Apple, pervert glasses, Mayor Mamdani, and seemingly new AI shake-ups and nonsense every day. We collaborated across The Verge to create a 3D-printed Gadsden snake for a story about 3D-printed guns, and we ate and enjoyed a delicious Trump phone […]" data-title="2026: a year in art on The Verge" data-date="12-31 21:00" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-31 21:00</span>
          <span class="news-item-title">2026: a year in art on The Verge</span>
          <span class="news-value-point">💡 2026 has been the year of the great data center backlash, the 50th anniv…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/data-centers/smuggling-operation-sets-fire-to-data-center-as-part-of-ploy-to-move-nvidia-ai-chips-into-china-chips-allegedly-sold-at-a-50-percent-markup-fire-erases-paper-trail" target="_blank" rel="noopener" data-cat="keji" data-summary="How far would smugglers go now that the U.S. Congress passed a much tighter export control law?" data-title="Smuggling operation sets fire to data center as part of ploy to move Nvidia AI chips into China" data-date="12-31 20:44" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-31 20:44</span>
          <span class="news-item-title">Smuggling operation sets fire to data center as part of ploy to move Nvidia AI chips into China</span>
          <span class="news-value-point">💡 How far would smugglers go now that the U.S. Congress passed a much tigh…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/video-games/nintendo/software-engineer-cracks-nintendo-switch-2-dock-check-with-gpt-6-3-astra-and-gemini-neon-1-907-byte-patch-turns-baseus-usb-c-hub-into-a-4k-60hz-hdr-dock" target="_blank" rel="noopener" data-cat="keji" data-summary="A software engineer used AI tools to patch a Baseus USB-C hub’s firmware so it works as a Nintendo Switch 2 dock with 4K HDR." data-title="Software engineer cracks Nintendo Switch 2 dock check with GPT-6.3 Astra and Gemini Neon" data-date="12-31 20:20" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-31 20:20</span>
          <span class="news-item-title">Software engineer cracks Nintendo Switch 2 dock check with GPT-6.3 Astra and Gemini Neon</span>
          <span class="news-value-point">💡 A software engineer used AI tools to patch a Baseus USB-C hub’s firmware…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/storage/micron-swaps-eight-year-old-2tb-sata-ssd-for-a-4tb-pcie-5-0-crucial-t710-worth-usd794-customer-endures-57-day-rma-ordeal-and-contacts-regulators-to-get-warranty-honored" target="_blank" rel="noopener" data-cat="keji" data-summary="A Tom&#39;s Hardware reader recently sent off his Crucial MX500 SATA SSD for a warranty replacement. But after the company extended him a generous replacement offer with a newer drive, he had to embark on a monthslong adventure to actually receive a replacement." data-title="Micron swaps eight-year-old 2TB SATA SSD for a 4TB PCIe 5.0 Crucial T710 worth $794" data-date="12-31 20:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-31 20:00</span>
          <span class="news-item-title">Micron swaps eight-year-old 2TB SATA SSD for a 4TB PCIe 5.0 Crucial T710 worth $794</span>
          <span class="news-value-point">💡 A Tom's Hardware reader recently sent off his Crucial MX500 SATA SSD for…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/report/1057753/ai-tech-data-center-influence-energy-electricity-grids" target="_blank" rel="noopener" data-cat="keji" data-summary="At the start of the year, Meta&#39;s new AI data center in rural Louisiana was expected to consume triple the amount of electricity annually that the City of New Orleans uses. Local utility Entergy intended to build three new gas plants to meet the energy demands of the $27 billion project. These plans were more […]" data-title="2026’s biggest power play" data-date="12-31 20:00" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-31 20:00</span>
          <span class="news-item-title">2026’s biggest power play</span>
          <span class="news-value-point">💡 At the start of the year, Meta's new AI data center in rural Louisiana w…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/050/405.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 31 日消息，英国《金融时报》今日发文称，2027 年全球市场将迎来一大批搭载 AI 技术的新设备，各大厂商希望借此让虚拟助手走出智能手机，融入人们日常生活的更多场景。AI 硬件有望成为明年 1 月在美国拉斯维加斯举行的 CES 国际消费电子展的一大看点。备受期待的苹果智能眼镜和 OpenAI 首款消费电子设备预计也将在明年陆续亮相。过去 20 年里，智能手机不断整合相机、音乐播放器、GPS 导航仪、游戏机乃至电视等独立设备的功能。如今，随着 iPhone 即将迈入第三个十年，智能手机市场趋于饱和，这一趋势正在发生逆转。AI 技术为有意挑战苹果和谷歌移动市场主导地位的企业提供了新的机会。Nothing 创始人兼 CEO 裴宇（Carl Pei）认为，硬件行业正在迎来复兴。" data-title="《金融时报》：2027 年将成 AI 硬件之年，苹果、OpenAI 等竞逐智能手机替代赛道" data-date="12-31 16:38" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-31 16:38</span>
          <span class="news-item-title">《金融时报》：2027 年将成 AI 硬件之年，苹果、OpenAI 等竞逐智能手机替代赛道</span>
          <span class="news-value-point">💡 IT之家 12 月 31 日消息，英国《金融时报》今日发文称，2027 年全球市场将迎来一大批搭载 AI 技术的新设备，各大厂商希望借此让虚拟助…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/050/401.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 31 日消息，Anthropic 联合创始人兼 CEO 达里奥・阿莫迪（Dario Amodei）于美国东部时间 12 月 30 日 18:32（北京时间 12 月 31 日 7:32）在 X 平台发文，宣布将安全列为公司新一年的首要任务，即使这意味着放缓 AI 模型的研发进度。阿莫迪透露，过去几个月里，Anthropic 已将部分最优秀的模型能力研发人员调往安全部门，并已取得显著进展。公司计划于明年 1 月进一步加大对安全工作的投入。他还证实，Anthropic 成功抵御了本周发生的网络攻击，但他坦言，其中也存在相当大的运气成分。此次表态源于阿莫迪对美国作家凯尔西・派珀（Kelsey Piper）一则帖文的回应。后者认为，以目前 AI 企业的安全防护水平，开发更强大的" data-title="Anthropic CEO 阿莫迪：2027 年将把安全放在首位，哪怕牺牲 AI 模型研发速度" data-date="12-31 16:23" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-31 16:23</span>
          <span class="news-item-title">Anthropic CEO 阿莫迪：2027 年将把安全放在首位，哪怕牺牲 AI 模型研发速度</span>
          <span class="news-value-point">💡 IT之家 12 月 31 日消息，Anthropic 联合创始人兼 CEO 达里奥・阿莫迪（Dario Amodei）于美国东部时间 12 月 …</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-31/10757913.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="美国东部时间12月21日，美国国会审议通过《2026年出口管制现代化法案》。这项法案，整合了《硬件技术控制多边协同法案》《人工智能监管法案》《芯片安全法案》《阻止美国人工智能被窃取法案》以及《2018年出口管制改革法》修订法案等内容。" data-title="美出口管制法案损人害己" data-date="12-31 14:35" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-31 14:35</span>
          <span class="news-item-title">美出口管制法案损人害己</span>
          <span class="news-value-point">💡 美国东部时间12月21日，美国国会审议通过《2026年出口管制现代化法案》</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/520260.html" target="_blank" rel="noopener" data-cat="keji" data-summary="让前沿模型真正服务于生产" data-title="威云创达Day 0支持Sand.ai新一代模型MAGI" data-date="12-31 11:16" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-31 11:16</span>
          <span class="news-item-title">威云创达Day 0支持Sand.ai新一代模型MAGI</span>
          <span class="news-value-point">💡 让前沿模型真正服务于生产</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13279303/everton-transfers-latest-news-rumours-and-gossip-live-updates-goals-and-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Everton latest: Moyes keen to get January business done early" data-title="Everton latest: Moyes keen to get January business done early" data-date="12-31 22:10" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-31 22:10</span>
          <span class="news-item-title">Everton latest: Moyes keen to get January business done early</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13628918/daniel-farke-leeds-manager-signs-new-contract-until-the-summer-of-2029" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Leeds manager Daniel Farke has signed a new deal with the club until the summer of 2029." data-title="Farke signs new Leeds contract" data-date="12-31 22:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-31 22:00</span>
          <span class="news-item-title">Farke signs new Leeds contract</span>
          <span class="news-value-point">💡 Leeds manager Daniel Farke has signed a new deal with the club until the…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13628918/daniel-farke-leeds-manager-signs-new-contract-until-the-summer-of-2029" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Leeds manager Daniel Farke has signed a new deal with the club until the summer of 2029." data-title="Farke signs new Leeds contract" data-date="12-31 22:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-31 22:00</span>
          <span class="news-item-title">Farke signs new Leeds contract</span>
          <span class="news-value-point">💡 Leeds manager Daniel Farke has signed a new deal with the club until the…</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cw244qg6n9d2o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Leeds United manager Daniel Farke signs a new deal with the club to extend his stay until 2029." data-title="Farke signs new Leeds deal until 2029" data-date="12-31 21:59" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-31 21:59</span>
          <span class="news-item-title">Farke signs new Leeds deal until 2029</span>
          <span class="news-value-point">💡 Leeds United manager Daniel Farke signs a new deal with the club to exte…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025486/arsenal-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Arsenal latest: Should Dowman start more for Gunners?" data-title="Arsenal latest: Should Dowman start more for Gunners?" data-date="12-31 20:38" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-31 20:38</span>
          <span class="news-item-title">Arsenal latest: Should Dowman start more for Gunners?</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13628663/devs-digest-team-of-the-season-race-heats-up-qprs-amar-sanghrajka-joins-five-uk-based-players-in-declaring-interest-to-represent-india" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="The race to feature in the British South Asians in Football Team of the Season is heating up at the halfway stage of the campaign." data-title="Dev&#39;s Digest: Team of the Season race heats up" data-date="12-31 20:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-31 20:30</span>
          <span class="news-item-title">Dev's Digest: Team of the Season race heats up</span>
          <span class="news-value-point">💡 The race to feature in the British South Asians in Football Team of the …</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/12476234/transfer-centre-live-football-transfer-news-updates-and-rumours" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Transfer Centre LIVE! &#39;Arsenal to rival Chelsea for Bournemouth&#39;s Scott&#39;" data-title="Transfer Centre LIVE! &#39;Arsenal to rival Chelsea for Bournemouth&#39;s Scott&#39;" data-date="12-31 20:14" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-31 20:14</span>
          <span class="news-item-title">Transfer Centre LIVE! 'Arsenal to rival Chelsea for Bournemouth's Scott'</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13628835/max-dowman-arsenal-midfielder-signs-first-professional-contract-with-gunners-after-turning-17" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Max Dowman has signed a long-term professional contract with Arsenal after turning 17." data-title="Dowman signs first professional Arsenal contract after turning 17" data-date="12-31 20:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-31 20:00</span>
          <span class="news-item-title">Dowman signs first professional Arsenal contract after turning 17</span>
          <span class="news-value-point">💡 Max Dowman has signed a long-term professional contract with Arsenal aft…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13628835/max-dowman-arsenal-midfielder-signs-first-professional-contract-with-gunners-after-turning-17" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Max Dowman has signed a long-term professional contract with Arsenal after turning 17." data-title="Dowman signs first professional Arsenal contract after turning 17" data-date="12-31 20:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-31 20:00</span>
          <span class="news-item-title">Dowman signs first professional Arsenal contract after turning 17</span>
          <span class="news-value-point">💡 Max Dowman has signed a long-term professional contract with Arsenal aft…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13628859/how-mauricio-pochettino-has-reawakened-marcus-rashford-and-other-man-utd-difference-makers-to-ease-relegation-fears" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Manchester United lurching from one extreme to the other was a rather fitting end to a troubled 2026. Rock bottom on Christmas Day. Two wins and two clean sheets later, such a sudden rise up the standings is arguably just as confounding." data-title="How Pochettino has reawakened Man Utd&#39;s difference" data-date="12-31 20:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-31 20:00</span>
          <span class="news-item-title">How Pochettino has reawakened Man Utd's difference</span>
          <span class="news-value-point">💡 Manchester United lurching from one extreme to the other was a rather fi…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13576553/ref-watch-premier-league-weekend-reaction-live-dermot-gallagher-assesses-the-big-refereeing-decisions" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Ref Watch: &#39;Maguire incident a penalty - he&#39;s pulled him around the neck&#39;" data-title="Ref Watch: &#39;Maguire incident a penalty - he&#39;s pulled him around the neck&#39;" data-date="12-31 18:45" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-31 18:45</span>
          <span class="news-item-title">Ref Watch: 'Maguire incident a penalty - he's pulled him around the neck'</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13628842/liverpool-come-from-behind-to-win-at-aston-villa-but-jamie-carragher-still-concerned-about-andoni-iraolas-side" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Jamie Carragher says he is still worried about Liverpool despite their 5-2 comeback win at Aston Villa." data-title="&#39;Not acceptable&#39; - Carra critical of Liverpool despite comeback at Villa" data-date="12-31 17:10" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-31 17:10</span>
          <span class="news-item-title">'Not acceptable' - Carra critical of Liverpool despite comeback at Villa</span>
          <span class="news-value-point">💡 Jamie Carragher says he is still worried about Liverpool despite their 5…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13628842/liverpool-come-from-behind-to-win-at-aston-villa-but-jamie-carragher-still-concerned-about-andoni-iraolas-side" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Jamie Carragher says he is still worried about Liverpool despite their 5-2 comeback win at Aston Villa." data-title="&#39;Not acceptable&#39; - Carra critical of Liverpool despite comeback at Villa" data-date="12-31 17:10" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-31 17:10</span>
          <span class="news-item-title">'Not acceptable' - Carra critical of Liverpool despite comeback at Villa</span>
          <span class="news-value-point">💡 Jamie Carragher says he is still worried about Liverpool despite their 5…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/darts/news/12040/13628140/premier-league-darts-2027-who-will-join-luke-littler-and-luke-humphries-for-the-10-player-tournament" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="世界排名第一的卫冕冠军卢克·利特勒（Luke Littler）将与卢克·汉弗莱斯（Luke Humphries）一起成为今年飞镖超级联赛的头号种子选手，但还有谁会加入他们的行列呢？" data-title="Who has qualified for Premier League Darts and who&#39;s in contention?" data-date="12-31 16:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-31 16:00</span>
          <span class="news-item-title">谁已经获得了英超飞镖赛的参赛资格，谁还在争夺中？</span>
          <span class="news-item-title-en">Who has qualified for Premier League Darts and who's in contention?</span>
          <span class="news-value-point">💡 世界排名第一的卫冕冠军卢克·利特勒（Luke Littler）将与卢克·汉弗莱斯（Luke Humphries）一起成为今年飞镖超级联赛的头号种…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13627820/sport-in-2027-premier-league-f1-ryder-cup-rugby-world-cup-the-ashes-pdc-darts-super-league-and-more" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="2027年有望成为迄今为止最盛大的体育赛事年之一！欧洲队能否卫冕莱德杯？阿森纳能否蝉联英超冠军？谁将加冕F1世界冠军？以下是值得关注的热门看点……" data-title="What unmissable sporting moments are coming up in 2027?" data-date="12-31 15:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-31 15:00</span>
          <span class="news-item-title">2027年有哪些不容错过的体育盛事？</span>
          <span class="news-item-title-en">What unmissable sporting moments are coming up in 2027?</span>
          <span class="news-value-point">💡 2027年有望成为迄今为止最盛大的体育赛事年之一</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.ithome.com/1/050/667.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 31 日消息，今日上午，上海市交通委会同市公安局、市市场监管局约谈滴滴、享道、T3、曹操、高德等 10 家重点网约车与聚合平台。上海市交通委要求各平台以提升市民出行体验为目标，压实主体责任。会议通报了近期运行情况，并围绕元旦、春运期间的出行保障提出四项具体要求：强化枢纽场站、商业密集区域和重点时段的运力调度，优化派单匹配以压降等待和接驾时间；严格规范计价、加价、抽成与费用公示，让乘客付费清楚、驾驶员对账明白；加强叫车、接驾、乘车、送达全过程服务管理，及时处置乘客诉求；健全大客流、极端天气、交通管制等应急响应机制。上海市交通委表示，节日期间将加强监测通报与联合调度督导，推动措施落地。约谈之外，针对跨年夜和元旦假期的客流特征，上海在轨道交通、地面公交和出租汽车三个层面同步做了" data-title="上海约谈滴滴、享道、T3、曹操、高德等 10 家重点网约车及聚合平台，规范计价、加价、抽成与费用公示" data-date="12-31 23:20" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-31 23:20</span>
          <span class="news-item-title">上海约谈滴滴、享道、T3、曹操、高德等 10 家重点网约车及聚合平台，规范计价、加价、抽成与费用公示</span>
          <span class="news-value-point">💡 IT之家 12 月 31 日消息，今日上午，上海市交通委会同市公安局、市市场监管局约谈滴滴、享道、T3、曹操、高德等 10 家重点网约车与聚合平…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-31/10758266.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="元旦临近，大江南北装扮一新喜迎新年。" data-title="元旦临近 大江南北装扮一新喜迎新年" data-date="12-31 23:01" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-31 23:01</span>
          <span class="news-item-title">元旦临近 大江南北装扮一新喜迎新年</span>
          <span class="news-value-point">💡 元旦临近，大江南北装扮一新喜迎新年</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/3d-printing/get-44-percent-off-an-anycubic-kobra-4-3d-printer-with-a-four-color-filament-unit-now-usd279-snap-up-this-entry-level-printer-deal-in-a-limited-time-new-year-sale" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Get yourself a 44% saving on an entry-level Anycubic Kobra 4 Combo, making it a fantastic entry-level 3D printer offer to turn all of those PLA dreams into reality." data-title="Get 44% off an Anycubic Kobra 4 3D printer with a four-color filament unit, now $279" data-date="12-31 22:43" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-31 22:43</span>
          <span class="news-item-title">Get 44% off an Anycubic Kobra 4 3D printer with a four-color filament unit, now $279</span>
          <span class="news-value-point">💡 Get yourself a 44% saving on an entry-level Anycubic Kobra 4 Combo, maki…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-31/10758250.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网柬埔寨茶胶12月31日电 题：中柬合作共赢 湄公河流域茶胶省“借水而兴”" data-title="中柬合作共赢 湄公河流域茶胶省“借水而兴”" data-date="12-31 22:31" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-31 22:31</span>
          <span class="news-item-title">中柬合作共赢 湄公河流域茶胶省“借水而兴”</span>
          <span class="news-value-point">💡 中新网柬埔寨茶胶12月31日电 题：中柬合作共赢 湄公河流域茶胶省“借水而兴”</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/050/661.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 31 日消息，随着《沙丘 3》在中国大陆正式上映，豆瓣也已开启评分，目前约 2.76 万人评价，评分为 7.4 分。在同期跨年档已开分的新片中，这一分数略低于《林冲：风雪山神庙》的 7.5 分，高于《愤怒的小鸟 3》的 5.9 分。放在系列内部看，7.4 分也是三部中的最低分：2021 年《沙丘》豆瓣开分 7.7，2024 年《沙丘 2》为 8.1，《沙丘 3》与前作之间存在明显落差。海外口碑与豆瓣的分化形成了对照。《沙丘 3》在 IMDb 开分 8.0，与第一部持平，低于第二部的 8.4，但目前已经跌至 7.7 分。Metascore 方面，49 位影评人给出的均分为 68，同样低于前作的口碑峰值。北美市场对这部终章的接受度高于中国观众。票房层面，《沙丘 3》的内地表现" data-title="科幻电影《沙丘 3》豆瓣开分 7.4 为系列最低：IMDb 当前 7.7 分，全球票房超 3.5 亿美元" data-date="12-31 22:26" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-31 22:26</span>
          <span class="news-item-title">科幻电影《沙丘 3》豆瓣开分 7.4 为系列最低：IMDb 当前 7.7 分，全球票房超 3.5 亿美元</span>
          <span class="news-value-point">💡 IT之家 12 月 31 日消息，随着《沙丘 3》在中国大陆正式上映，豆瓣也已开启评分，目前约 2.76 万人评价，评分为 7.4 分</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/050/660.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 31 日消息，近日有网友发帖称，吉利银河 App 的充电页面右下角出现了“豆包 AI 生成”字样，引发网友对该应用使用 AI 生成设计素材的讨论。IT之家注意到，相关截图至少在 12 月 29 日就已在社交平台流传。从IT之家读者提供的截图来看，该页面为家用充电桩控制界面，中央是一辆采用半透明设计、可透视底部电池组的白色汽车示意图。在车辆示意图右下角、“开始充电”“结束充电”按钮上方，可以隐约看到一行颜色极浅的“豆包 AI 生成”字样，由于与白色背景较为接近，不仔细观察很难发现。有网友据此质疑，吉利银河 App 中的车辆示意图可能直接采用了豆包生成的图片。另有网友表示，将 App 更新至最新版本后，相关水印已经消失。苹果 App Store 显示，吉利银河 App 目前最" data-title="眼尖才能发现：吉利银河 App 里藏着“豆包 AI 生成”水印" data-date="12-31 22:22" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-31 22:22</span>
          <span class="news-item-title">眼尖才能发现：吉利银河 App 里藏着“豆包 AI 生成”水印</span>
          <span class="news-value-point">💡 IT之家 12 月 31 日消息，近日有网友发帖称，吉利银河 App 的充电页面右下角出现了“豆包 AI 生成”字样，引发网友对该应用使用 AI…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-31/10758256.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网沈阳12月31日电 (王涵 韩浩天)“暖冰热雪 嗨游辽宁——相约十五冬”2026—2027冬游辽宁消费季主场活动暨沈阳冰雪梦工场开幕仪式，2026年12月31日晚在沈阳棋盘山举行。" data-title="“暖冰热雪 嗨游辽宁——相约十五冬”2026—2027冬游辽宁消费季在沈阳启幕" data-date="12-31 22:21" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-31 22:21</span>
          <span class="news-item-title">“暖冰热雪 嗨游辽宁——相约十五冬”2026—2027冬游辽宁消费季在沈阳启幕</span>
          <span class="news-value-point">💡 中新网沈阳12月31日电 (王涵 韩浩天)“暖冰热雪 嗨游辽宁——相约十五冬”2026—2027冬游辽宁消费季主场活动暨沈阳冰雪梦工场开幕仪式，…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-31/10758255.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网云南红河12月31日电 (刘昊亮)12月31日，云南省红河哈尼族彝族自治州河口北站站前广场人流如织。1440名刚从河口口岸入境的越南旅客集结进站，搭乘D9882次定制旅游专列奔赴昆明，开启一场跨越国界的跨年之旅，这是中越边境口岸开出的首趟跨年旅行定制化专列。" data-title="1440名越南旅客乘动车赴云南跨年迎新" data-date="12-31 22:20" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-31 22:20</span>
          <span class="news-item-title">1440名越南旅客乘动车赴云南跨年迎新</span>
          <span class="news-value-point">💡 中新网云南红河12月31日电 (刘昊亮)12月31日，云南省红河哈尼族彝族自治州河口北站站前广场人流如织</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-31/10758248.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网杭州12月31日电 题：当学位开始“潮汐” 浙江探路均衡教育动态解法" data-title="当学位开始“潮汐” 浙江探路均衡教育动态解法" data-date="12-31 22:12" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-31 22:12</span>
          <span class="news-item-title">当学位开始“潮汐” 浙江探路均衡教育动态解法</span>
          <span class="news-value-point">💡 中新网杭州12月31日电 题：当学位开始“潮汐” 浙江探路均衡教育动态解法</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-31/10758242.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="2026年，越来越多外国人把目的地选在中国：有人来验证网上那些中国城市是不是真的，有人列“成为中国人”清单，还有人把家安在了中国。" data-title="年轮2026丨这一年，外国人眼中的我们什么样？" data-date="12-31 22:06" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-31 22:06</span>
          <span class="news-item-title">年轮2026丨这一年，外国人眼中的我们什么样？</span>
          <span class="news-value-point">💡 2026年，越来越多外国人把目的地选在中国：有人来验证网上那些中国城市是不是真的，有人列“成为中国人”清单，还有人把家安在了中国</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-31/10758243.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网岳阳12月31日电 (胡语桐)屏幕这端，湖南岳阳职业技术学院(以下简称“岳阳职院”)医学院中医药教研室主任、教授胡还甫面前的桌上摆着几罐药材。他捏起一片药材，对着镜头讲解断面、纹路，并描述药材的气味特征。屏幕另一端，老挝首都万象的赛色塔综合开发区的一间会议室里，15名员工围坐，正对着屏幕同步听课。" data-title="一块屏幕，两地课堂：湖南高职把中药鉴别课送进老挝药厂" data-date="12-31 21:57" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-31 21:57</span>
          <span class="news-item-title">一块屏幕，两地课堂：湖南高职把中药鉴别课送进老挝药厂</span>
          <span class="news-value-point">💡 中新网岳阳12月31日电 (胡语桐)屏幕这端，湖南岳阳职业技术学院(以下简称“岳阳职院”)医学院中医药教研室主任、教授胡还甫面前的桌上摆着几罐药…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-31/10758239.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网哈尔滨12月31日电 (记者 史轶夫)12月31日，黑龙江多地以冰雪活动迎接新岁。绥芬河的中俄歌舞、鹤岗的篝火美食、海林的踏雪登高，在寒冷冬夜里汇成一幅鲜活的冬日图景。" data-title="黑龙江多地迎新年：冰雪里的烟火与远方" data-date="12-31 21:56" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-31 21:56</span>
          <span class="news-item-title">黑龙江多地迎新年：冰雪里的烟火与远方</span>
          <span class="news-value-point">💡 中新网哈尔滨12月31日电 (记者 史轶夫)12月31日，黑龙江多地以冰雪活动迎接新岁</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/semiconductors/silver-smuggling-seizures-surge-7x-in-hong-kong-semiconductor-and-electronics-industries-drive-demand-for-precious-metal" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Hong Kong customers seize more smuggled silver than ever, but final customers for this metail are unclear." data-title="Silver smuggling seizures surge 7X in Hong Kong" data-date="12-31 20:40" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-31 20:40</span>
          <span class="news-item-title">Silver smuggling seizures surge 7X in Hong Kong</span>
          <span class="news-value-point">💡 Hong Kong customers seize more smuggled silver than ever, but final cust…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/transportation/1062000/mercedes-amg-gt-55-sounds-like-a-v8-shifts-like-a-supercar-and-burns-zero-gas" target="_blank" rel="noopener" data-cat="zonghe" data-summary="At Formula 1&#39;s Circuit of the Americas track in Austin, Texas, the 2027 Mercedes-AMG GT 55 4-Door Coupe throbs with the unmistakable menace of AMG&#39;s famous 4.0-liter V8. Dialed into its rear-wheel-drive Drift Mode, the Mercedes launches from a start line, laying down stripes of spent rubber like it&#39;s auditioning for a role in Grand […]" data-title="Mercedes-AMG GT 55 sounds like a V8, shifts like a supercar, and burns zero gas" data-date="12-31 20:00" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-31 20:00</span>
          <span class="news-item-title">Mercedes-AMG GT 55 sounds like a V8, shifts like a supercar, and burns zero gas</span>
          <span class="news-value-point">💡 At Formula 1's Circuit of the Americas track in Austin, Texas, the 2027 …</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/31/world/middleeast/iran-planning-israel-us-strikes-khamenei.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="以色列和美国的早期攻击一举歼灭了阿亚图拉·阿里·哈梅内伊和多名高级军官。该政权转而实施110号计划。" data-title="How Tehran’s Secret Plans, and a Critical Mistake, Reshaped the Iran War" data-date="12-31 19:01" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-31 19:01</span>
          <span class="news-item-title">德黑兰的秘密计划和一个关键性错误如何重塑了伊朗战争</span>
          <span class="news-item-title-en">How Tehran’s Secret Plans, and a Critical Mistake, Reshaped the Iran War</span>
          <span class="news-value-point">💡 以色列和美国的早期攻击一举歼灭了阿亚图拉·阿里·哈梅内伊和多名高级军官</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-31 23:36（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
