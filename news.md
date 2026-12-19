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
      <span>2026-12-19 15:07 抓取更新</span>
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
  <div class="ov-item"><span class="ov-num">59</span><span class="ov-label">今日动态</span></div>
  <div class="ov-item"><span class="ov-num">7</span><span class="ov-label">独立信源</span></div>
  <div class="ov-item"><span class="ov-num">4</span><span class="ov-label">覆盖频道</span></div>
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×20 · 天空体育×13</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.chinanews.com.cn/gj/2026/12-19/10751573.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="日本政府12月18日召开内阁会议，正式通过旨在进一步扩军备武的新版“安保三文件”。与此前版本相比，新版“安保三文件”实现了哪些实质性突破？将给亚太地区安全格局带来什么样的破坏和影响？此次修改，暴露了哪些危险因素，值得国际社会警惕与防范？" data-title="抛弃战后和平承诺，日本新版“安保三文件”为新型军国主义招魂" data-date="12-19 14:19" data-source="中国新闻网">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
        <span class="hero-featured-date">🕒 12-19 14:19</span>
      </div>
      <h2 class="hero-featured-title">抛弃战后和平承诺，日本新版“安保三文件”为新型军国主义招魂</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.ithome.com/1/044/502.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 19 日消息，深度求索（DeepSeek）昨日（12 月 18 日）更新自研开源分布式文件系统 3FS（Fire-Flyer File System，2025 年 2 月首次开源），并将 GitHub 默认分支迁移至 vnext。此次更新面向数据清洗、训练和在线推理等环节，同时发布了一份 15 页的系统论文，披露了其大模型训练和推理背后的存储基础设施规模。根据最新披露的系统论文，DeepSeek 日均服务超过 100 万亿 Token。多套 3FS 集群合计存储约 1 EiB 数据，约合 115 万 TB，其中约 100 PiB 专用于推理缓存。在线推理方面，超过 10% 的请求上下文超过 15 万 Token。为此，团队用 300 台固态硬盘服务器搭建缓存池，单日读带宽" data-title="DeepSeek 更新自研分布式文件系统 3FS，首次公开系统论文" data-date="12-19 14:49" data-source="IT之家">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-cn">🇨🇳 IT之家</span>
      </div>
      <p class="hero-sub-title">DeepSeek 更新自研分布式文件系统 3FS，首次公开系统论文</p>
    </a>
    <a class="hero-sub-card" href="https://www.ithome.com/1/044/499.htm" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="IT之家 12 月 19 日消息，科技媒体 NeoWin 昨日（12 月 17 日）发布博文，报道称在 12 月 14 日发布 1.1.26110.10 版 Defender 引擎更新中，微软修复了 Windows 10 系统中 1.1.26110.6 旧版引擎引发的兼容性故障。多名 Windows 10 用户反馈安装 1.1.26110.6 版 Defender 引擎（预估 12 月 10 日推送）后，Windows 安全中心反复提示病毒防护已过期，威胁服务也不断崩溃重启。崩溃日志显示 STATUS_ILLEGAL_INSTRUCTION 错误，而该错误代表 Defender 引擎试图执行处理器不支持的指令。有用户推测，新 Defender 引擎需要 SSE4.2 或 POPCNT 指令集" data-title="老电脑差点“裸奔”：微软悄然修复 Win10 Defender 崩溃 Bug" data-date="12-19 14:35" data-source="IT之家">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-cn">🇨🇳 IT之家</span>
      </div>
      <p class="hero-sub-title">老电脑差点“裸奔”：微软悄然修复 Win10 Defender 崩溃 Bug</p>
    </a>
    <a class="hero-sub-card" href="https://www.ithome.com/1/044/505.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 19 日消息，博主 @数码闲聊站 今日曝光小米 REDMI Note 18 Pro Max 主要规格，主打万级大电池。据其爆料，该机正面配备一块 6.83 英寸 1.5K+120Hz OLED 直屏，搭载天玑 7550-Ultra 处理器，内置 10080mAh 大电池并支持 67W 快充，提供 IP66/IP68/IP69/IP69K 防尘防水。REDMI Note 18 系列手机将在 12 月 22 日正式发布，包含 Note 18、Note 18 Pro 和 Note 18 Pro Max 三款机型，官方号称将以“超国标品质”打造新一代国民手机，更抗摔、更防水、更长续航、更流畅体验。据此前官方预热，REDMI Note 18 Pro Max 搭载 10080mAh" data-title="小米 REDMI Note 18 Pro Max 规格曝光：天玑 7550-Ultra 处理器、10080mAh 大电池" data-date="12-19 15:01" data-source="IT之家">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-cn">🇨🇳 IT之家</span>
      </div>
      <p class="hero-sub-title">小米 REDMI Note 18 Pro Max 规格曝光：天玑 7550-Ultra 处理器、10080mAh 大电池</p>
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
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-19/10751573.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="日本政府12月18日召开内阁会议，正式通过旨在进一步扩军备武的新版“安保三文件”。与此前版本相比，新版“安保三文件”实现了哪些实质性突破？将给亚太地区安全格局带来什么样的破坏和影响？此次修改，暴露了哪些危险因素，值得国际社会警惕与防范？" data-title="抛弃战后和平承诺，日本新版“安保三文件”为新型军国主义招魂" data-date="12-19 14:19" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-19 14:19</span>
          <span class="news-item-title">抛弃战后和平承诺，日本新版“安保三文件”为新型军国主义招魂</span>
          <span class="news-value-point">💡 日本政府12月18日召开内阁会议，正式通过旨在进一步扩军备武的新版“安保三文件”</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-19/10751547.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="【学习贯彻党的二十届五中全会精神】基层宣讲形式多样 推动全会精神深入人心" data-title="基层宣讲形式多样 推动全会精神深入人心" data-date="12-19 13:58" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-19 13:58</span>
          <span class="news-item-title">基层宣讲形式多样 推动全会精神深入人心</span>
          <span class="news-value-point">💡 【学习贯彻党的二十届五中全会精神】基层宣讲形式多样 推动全会精神深入人心</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-19/10751546.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="记者12月19日从最高人民检察院获悉，2026年1月至9月，全国检察机关共批准逮捕医保骗保犯罪1300余人，起诉3200余人，推动形成“不敢骗”的高压态势。" data-title="前三季度检察机关起诉医保骗保犯罪3200余人" data-date="12-19 13:07" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-19 13:07</span>
          <span class="news-item-title">前三季度检察机关起诉医保骗保犯罪3200余人</span>
          <span class="news-value-point">💡 记者12月19日从最高人民检察院获悉，2026年1月至9月，全国检察机关共批准逮捕医保骗保犯罪1300余人，起诉3200余人，推动形成“不敢骗”…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-19/10751537.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="闪评｜日本通过新版“安保三文件” 扩军野心绑架地区和平" data-title="日本通过新版“安保三文件” 扩军野心绑架地区和平" data-date="12-19 12:18" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-19 12:18</span>
          <span class="news-item-title">日本通过新版“安保三文件” 扩军野心绑架地区和平</span>
          <span class="news-value-point">💡 闪评｜日本通过新版“安保三文件” 扩军野心绑架地区和平</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-19/10751517.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网兰州12月19日电 (刘薛梅 高莹)18日，陇深蓉台商对接座谈会在甘肃兰州举办。" data-title="陇深蓉台商母亲河畔共谋发展" data-date="12-19 11:55" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-19 11:55</span>
          <span class="news-item-title">陇深蓉台商母亲河畔共谋发展</span>
          <span class="news-value-point">💡 中新网兰州12月19日电 (刘薛梅 高莹)18日，陇深蓉台商对接座谈会在甘肃兰州举办</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-19/10751503.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="日本前首相鸠山由纪夫日前在马来西亚接受新华社记者专访时表示，军费扩张暴露日本外交不自信。" data-title="日本前首相鸠山由纪夫：军费扩张暴露日本外交不自信" data-date="12-19 11:10" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-19 11:10</span>
          <span class="news-item-title">日本前首相鸠山由纪夫：军费扩张暴露日本外交不自信</span>
          <span class="news-value-point">💡 日本前首相鸠山由纪夫日前在马来西亚接受新华社记者专访时表示，军费扩张暴露日本外交不自信</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-19/10751504.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月19日电 综合消息：据《以色列时报》当地时间18日报道，以总理艾森科特领导的政府计划给巴勒斯坦伊斯兰抵抗运动(哈马斯)四个月时间解除武装。" data-title="以政府计划给哈马斯设定四个月解除武装期限" data-date="12-19 10:59" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-19 10:59</span>
          <span class="news-item-title">以政府计划给哈马斯设定四个月解除武装期限</span>
          <span class="news-value-point">💡 中新社北京12月19日电 综合消息：据《以色列时报》当地时间18日报道，以总理艾森科特领导的政府计划给巴勒斯坦伊斯兰抵抗运动(哈马斯)四个月时间…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-19/10751491.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社圣保罗12月18日电 (记者 林春茵)当地时间12月18日，巴西圣保罗市市长里卡多·努内斯(Ricardo Nunes)签署法案，将中国农历三月廿三妈祖诞辰日定为“圣母妈祖纪念日”，纳入圣保罗市官方活动日历。" data-title="巴西圣保罗立法将“圣母妈祖纪念日”纳入官方活动日历" data-date="12-19 10:58" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-19 10:58</span>
          <span class="news-item-title">巴西圣保罗立法将“圣母妈祖纪念日”纳入官方活动日历</span>
          <span class="news-value-point">💡 中新社圣保罗12月18日电 (记者 林春茵)当地时间12月18日，巴西圣保罗市市长里卡多·努内斯(Ricardo Nunes)签署法案，将中国农…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-19/10751502.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="新华社东京12月18日电(记者梁晨#8195;陈泽安)日本政府18日正式通过旨在进一步扩军备武的新版“安保三文件”。其中新版《国家安全保障战略》提出，日本拟在2027财年内决定是否引进核动力潜艇。这一动向在日本民间引发质疑。" data-title="日政府拟2027财年决定是否引进核潜艇 民间质疑" data-date="12-19 10:45" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-19 10:45</span>
          <span class="news-item-title">日政府拟2027财年决定是否引进核潜艇 民间质疑</span>
          <span class="news-value-point">💡 新华社东京12月18日电(记者梁晨#8195;陈泽安)日本政府18日正式通过旨在进一步扩军备武的新版“安保三文件”</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/18/us/politics/trump-north-south-korea-nuclear-troops.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="在与韩国总统会晤期间，特朗普先生威胁说，如果韩国不增加国防开支，美国将撤军。" data-title="Trump Says He Plans to Meet North Korea’s Kim Jong-un ‘Sometime Next Year’" data-date="12-19 09:48" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-19 09:48</span>
          <span class="news-item-title">特朗普表示，他计划“明年某个时候”与朝鲜的金正恩会面。</span>
          <span class="news-item-title-en">Trump Says He Plans to Meet North Korea’s Kim Jong-un ‘Sometime Next Year’</span>
          <span class="news-value-point">💡 在与韩国总统会晤期间，特朗普先生威胁说，如果韩国不增加国防开支，美国将撤军</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/18/us/politics/trump-israel-arms-sale.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="尽管民主党人提出反对意见，但国务院仍在推动进攻性武器的销售，使国会在新一届会议开始前几乎没有时间进行干预。" data-title="Trump Administration Bypasses Congress to Advance Nearly $7 Billion in Arms to Israel" data-date="12-19 08:58" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-19 08:58</span>
          <span class="news-item-title">特朗普政府绕过国会，向以色列提前提供近70亿美元的武器</span>
          <span class="news-item-title-en">Trump Administration Bypasses Congress to Advance Nearly $7 Billion in Arms to Israel</span>
          <span class="news-value-point">💡 尽管民主党人提出反对意见，但国务院仍在推动进攻性武器的销售，使国会在新一届会议开始前几乎没有时间进行干预</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/live/2026/12/18/nyregion/jacky-liang-funeral" target="_blank" rel="noopener" data-cat="shizheng" data-summary="上个月，厨师梁杰才在地铁站台上遭到殴打致死，大批民众前来悼念。市议员佐兰·马姆达尼表示：“他对纽约市的奉献却以如此残忍的方式得到回报，我感到非常痛心。”" data-title="Live Updates: ‘We Are Jacky’ Family and Officials Proclaim at Liang’s Funeral" data-date="12-19 01:44" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-19 01:44</span>
          <span class="news-item-title">实时更新：“我们是杰克”——梁家和官员在梁的葬礼上宣告</span>
          <span class="news-item-title-en">Live Updates: ‘We Are Jacky’ Family and Officials Proclaim at Liang’s Funeral</span>
          <span class="news-value-point">💡 上个月，厨师梁杰才在地铁站台上遭到殴打致死，大批民众前来悼念</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/18/world/europe/uk-house-of-lords-burnham.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="英国首相计划更换立法机构，这将突然终结其前任的朋友和同事所享有的终身贵族爵位。" data-title="The UK’s House of Lords Survived Centuries. Is This How It Ends?" data-date="12-19 00:34" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-19 00:34</span>
          <span class="news-item-title">英国上议院历经数百年风雨。它会以这种方式走向终结吗？</span>
          <span class="news-item-title-en">The UK’s House of Lords Survived Centuries. Is This How It Ends?</span>
          <span class="news-value-point">💡 英国首相计划更换立法机构，这将突然终结其前任的朋友和同事所享有的终身贵族爵位</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-19/10751441.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社首尔12月19日电 (记者 金旭)韩国外交部当地时间18日强烈抗议日本通过新版“安保三文件”有关独岛(日本称“竹岛”)主权的不当主张，强调日本的防卫与安保政策应坚持和平宪法精神，朝着有助于维护地区和平与稳定的方向推进。" data-title="韩国强烈抗议日本新版安保文件有关独岛主张" data-date="12-19 00:03" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-19 00:03</span>
          <span class="news-item-title">韩国强烈抗议日本新版安保文件有关独岛主张</span>
          <span class="news-value-point">💡 中新社首尔12月19日电 (记者 金旭)韩国外交部当地时间18日强烈抗议日本通过新版“安保三文件”有关独岛(日本称“竹岛”)主权的不当主张，强调…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-18/10751440.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="当地时间12月18日，塞尔维亚看守政府内务部紧急情况管理部门负责人卢卡·乔希奇在紧急情况指挥部会议上通报称，塞尔维亚军工厂爆炸事故遇难人数上升至16人。" data-title="塞尔维亚军工厂爆炸事故遇难人数上升至16人" data-date="12-18 23:50" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-18 23:50</span>
          <span class="news-item-title">塞尔维亚军工厂爆炸事故遇难人数上升至16人</span>
          <span class="news-value-point">💡 当地时间12月18日，塞尔维亚看守政府内务部紧急情况管理部门负责人卢卡·乔希奇在紧急情况指挥部会议上通报称，塞尔维亚军工厂爆炸事故遇难人数上升至…</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.ithome.com/1/044/502.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 19 日消息，深度求索（DeepSeek）昨日（12 月 18 日）更新自研开源分布式文件系统 3FS（Fire-Flyer File System，2025 年 2 月首次开源），并将 GitHub 默认分支迁移至 vnext。此次更新面向数据清洗、训练和在线推理等环节，同时发布了一份 15 页的系统论文，披露了其大模型训练和推理背后的存储基础设施规模。根据最新披露的系统论文，DeepSeek 日均服务超过 100 万亿 Token。多套 3FS 集群合计存储约 1 EiB 数据，约合 115 万 TB，其中约 100 PiB 专用于推理缓存。在线推理方面，超过 10% 的请求上下文超过 15 万 Token。为此，团队用 300 台固态硬盘服务器搭建缓存池，单日读带宽" data-title="DeepSeek 更新自研分布式文件系统 3FS，首次公开系统论文" data-date="12-19 14:49" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-19 14:49</span>
          <span class="news-item-title">DeepSeek 更新自研分布式文件系统 3FS，首次公开系统论文</span>
          <span class="news-value-point">💡 IT之家 12 月 19 日消息，深度求索（DeepSeek）昨日（12 月 18 日）更新自研开源分布式文件系统 3FS（Fire-Flyer…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/18/business/economy/commerce-entity-list.html" target="_blank" rel="noopener" data-cat="keji" data-summary="特朗普政府因未监管人工智能出口而受到批评，于是对47个目标实施了限制。其中就包括与Megaspeed有关的公司，这家公司曾卷入英伟达丑闻。" data-title="U.S. Adds Dozens of Companies to Trade Blacklist" data-date="12-19 07:48" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-19 07:48</span>
          <span class="news-item-title">美国将数十家公司列入贸易黑名单</span>
          <span class="news-item-title-en">U.S. Adds Dozens of Companies to Trade Blacklist</span>
          <span class="news-value-point">💡 特朗普政府因未监管人工智能出口而受到批评，于是对47个目标实施了限制</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/18/us/politics/jensen-huang-trump-biden-china.html" target="_blank" rel="noopener" data-cat="keji" data-summary="有关英伟达首席执行官在拜登政府执政期间反对出口管制的最新报道表明，他在抵制对芯片海外销售的国家安全担忧方面是多么咄咄逼人。" data-title="Trump Isn’t the Only President That Jensen Huang Pushed on China" data-date="12-19 07:41" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-19 07:41</span>
          <span class="news-item-title">黄仁勋游说过的关于中国问题的总统不止特朗普一个</span>
          <span class="news-item-title-en">Trump Isn’t the Only President That Jensen Huang Pushed on China</span>
          <span class="news-value-point">💡 有关英伟达首席执行官在拜登政府执政期间反对出口管制的最新报道表明，他在抵制对芯片海外销售的国家安全担忧方面是多么咄咄逼人</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/ai-artificial-intelligence/1059712/openai-chatgpt-skydive-windows-voice-control" target="_blank" rel="noopener" data-cat="keji" data-summary="OpenAI本周早些时候刚刚推出了适用于macOS电脑的Skydive语音控制模式，但OpenAI今天宣布，该模式现已在适用于Windows的ChatGPT桌面应用程序上推出。该公司还将向更实惠的ChatGPT订阅用户开放Skydive的访问权限。" data-title="ChatGPT’s Skydive voice control is now on Windows" data-date="12-19 07:04" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-19 07:04</span>
          <span class="news-item-title">ChatGPT 的 Skydive 语音控制现已登陆 Windows</span>
          <span class="news-item-title-en">ChatGPT’s Skydive voice control is now on Windows</span>
          <span class="news-value-point">💡 OpenAI本周早些时候刚刚推出了适用于macOS电脑的Skydive语音控制模式，但OpenAI今天宣布，该模式现已在适用于Windows的C…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/policy/1059671/ftc-doj-reverse-acquihires-antitrust" target="_blank" rel="noopener" data-cat="keji" data-summary="一家公司从另一家公司收购人才和技术的交易已成为科技巨头吞并初创企业的常见做法，在人工智能时代尤其如此。现在，联邦贸易委员会（FTC）和司法部（DOJ）发布了一项政策。" data-title="FTC and DOJ say that reverse acquihires need to go through antitrust review" data-date="12-19 06:37" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-19 06:37</span>
          <span class="news-item-title">美国联邦贸易委员会（FTC）和司法部（DOJ）表示，反向收购需要经过反垄断审查</span>
          <span class="news-item-title-en">FTC and DOJ say that reverse acquihires need to go through antitrust review</span>
          <span class="news-value-point">💡 一家公司从另一家公司收购人才和技术的交易已成为科技巨头吞并初创企业的常见做法，在人工智能时代尤其如此</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/18/eff-calls-on-google-to-let-everyone-turn-off-ai-in-search-launches-an-ai-removing-extension/" target="_blank" rel="noopener" data-cat="keji" data-summary="该数字权利组织还推出了一款免费的浏览器扩展程序，可从Google和Bing中删除由人工智能生成的摘要。" data-title="EFF calls on Google to let everyone turn off AI in Search, launches an AI" data-date="12-19 06:19" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-19 06:19</span>
          <span class="news-item-title">EFF呼吁Google允许所有人关闭搜索中的AI功能，并推出AI</span>
          <span class="news-item-title-en">EFF calls on Google to let everyone turn off AI in Search, launches an AI</span>
          <span class="news-value-point">💡 该数字权利组织还推出了一款免费的浏览器扩展程序，可从Google和Bing中删除由人工智能生成的摘要</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/gpu-drivers/15-year-old-amd-gpus-get-a-vulkan-update-thanks-to-a-lone-valve-developer-select-radeon-hd-7000-and-rx-200-gpus-make-better-use-of-limited-vram-and-get-a-cache-sync-bug-fix" target="_blank" rel="noopener" data-cat="keji" data-summary="一位负责AMD驱动程序的Valve开发者发布了一项更新，使旧的低VRAM显卡能够更好地利用其有限的资源。" data-title="15-year-old AMD GPUs get a Vulkan update thanks to a lone Valve developer" data-date="12-19 05:30" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-19 05:30</span>
          <span class="news-item-title">得益于一位Valve开发者的努力，15年前的AMD显卡迎来了Vulkan更新</span>
          <span class="news-item-title-en">15-year-old AMD GPUs get a Vulkan update thanks to a lone Valve developer</span>
          <span class="news-value-point">💡 一位负责AMD驱动程序的Valve开发者发布了一项更新，使旧的低VRAM显卡能够更好地利用其有限的资源</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/dram/micron-hits-an-eye-watering-86-7-percent-gross-margin-after-a-621-percent-jump-driven-by-increased-memory-pricing-company-is-already-sold-out-for-2027-and-half-of-2028" target="_blank" rel="noopener" data-cat="keji" data-summary="美光公布了其财务业绩，营收增长了366%，但这听起来对人工智能买家来说并不是好消息。" data-title="Micron hits an eye-watering 86.7% gross margin after a 621% jump driven by increased memory pricing" data-date="12-19 05:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-19 05:00</span>
          <span class="news-item-title">在内存价格上涨的推动下，美光毛利率飙升621%，达到令人咋舌的86.7%</span>
          <span class="news-item-title-en">Micron hits an eye-watering 86.7% gross margin after a 621% jump driven by increased memory pricing</span>
          <span class="news-value-point">💡 美光公布了其财务业绩，营收增长了366%，但这听起来对人工智能买家来说并不是好消息</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/18/anthropic-wants-to-pace-ai-development-wall-street-is-betting-on-acceleration/" target="_blank" rel="noopener" data-cat="keji" data-summary="华尔街预计Anthropic的收入将达到万亿美元，即使这家人工智能公司、安全研究人员和立法者正在推动对日益强大的人工智能模型的发展速度实施限制。" data-title="Anthropic wants to pace AI development. Wall Street is betting on acceleration." data-date="12-19 04:48" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-19 04:48</span>
          <span class="news-item-title">Anthropic 希望放缓人工智能的发展步伐。华尔街则押注于加速发展。</span>
          <span class="news-item-title-en">Anthropic wants to pace AI development. Wall Street is betting on acceleration.</span>
          <span class="news-value-point">💡 华尔街预计Anthropic的收入将达到万亿美元，即使这家人工智能公司、安全研究人员和立法者正在推动对日益强大的人工智能模型的发展速度实施限制</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/video-games/nintendo/nintendo-patent-filing-details-ai-trick-for-shrinking-game-files-without-losing-quality-tech-aims-to-skirt-cartridge-storage-and-cut-loading-times" target="_blank" rel="noopener" data-cat="keji" data-summary="任天堂的专利申请US 2026/0406103描述了一种基于人工智能的无损压缩方法，该方法可用于缩小未来游戏的下载量。" data-title="Nintendo patent filing details AI trick for shrinking game files without losing quality" data-date="12-19 04:30" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-19 04:30</span>
          <span class="news-item-title">任天堂专利申请披露了在不损失画质的情况下缩小游戏文件大小的AI技巧</span>
          <span class="news-item-title-en">Nintendo patent filing details AI trick for shrinking game files without losing quality</span>
          <span class="news-value-point">💡 任天堂的专利申请US 2026/0406103描述了一种基于人工智能的无损压缩方法，该方法可用于缩小未来游戏的下载量</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/18/technology/nvidia-board-congress-letter-jensen-huang.html" target="_blank" rel="noopener" data-cat="keji" data-summary="该公司在致参议员科里·布克（Cory Booker）的信中解释了这位饱受争议的高管为何迅速复职，并详细说明了与特朗普政府官员的一些互动。" data-title="Nvidia’s Board Tells Congress It Had to Bring Jensen Huang Back" data-date="12-19 04:11" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-19 04:11</span>
          <span class="news-item-title">英伟达董事会向国会表示，他们不得不让黄仁勋回归</span>
          <span class="news-item-title-en">Nvidia’s Board Tells Congress It Had to Bring Jensen Huang Back</span>
          <span class="news-value-point">💡 该公司在致参议员科里·布克（Cory Booker）的信中解释了这位饱受争议的高管为何迅速复职，并详细说明了与特朗普政府官员的一些互动</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/big-tech/nvidia-reinstated-jensen-huang-because-it-was-worried-about-the-companys-future-a-letter-to-congress-shows-it-had-no-other-replacement" target="_blank" rel="noopener" data-cat="keji" data-summary="在黄仁勋辞去首席执行官职务且没有明确的继任人选的第二天，英伟达董事会成员开始与特朗普政府进行沟通。" data-title="Nvidia&#39;s board tells Congress it spoke with Trump admin a day after Jensen Huang resigned" data-date="12-19 04:02" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-19 04:02</span>
          <span class="news-item-title">英伟达董事会向国会表示，在黄仁勋辞职后的第二天，他们与特朗普政府进行了沟通。</span>
          <span class="news-item-title-en">Nvidia's board tells Congress it spoke with Trump admin a day after Jensen Huang resigned</span>
          <span class="news-value-point">💡 在黄仁勋辞去首席执行官职务且没有明确的继任人选的第二天，英伟达董事会成员开始与特朗普政府进行沟通</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/044/345.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 19 日消息，谷歌推出 Gemini Helium 模型，主打高并发工作流、并行子智能体、日常复杂任务提供顶级智能水平，同时兼顾速度与效率。该模型定价与上下文配置如下：输入：每百万 Tokens 1.5 美元（IT之家注：现汇率约合 10.1 元人民币）输出：每百万 Tokens 7.5 美元（现汇率约合 50.3 元人民币）Gemini Helium 拥有 100 万 Tokens 的上下文窗口。与上一代 Gemini Hydrogen 相比，Helium 性能更强、延迟更低、成本更优：在默认思考档位下，Helium 达到了 Hydrogen 的最高智能评分，同时输出 Tokens 消耗减少 40% 以上。谷歌内部实时编程测试显示，中等思考档位下，Helium 预计成本" data-title="谷歌发布 Gemini Helium 模型：比 Hydrogen 更快更省，xhigh 编程速度最快达 2 倍" data-date="12-19 00:46" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-19 00:46</span>
          <span class="news-item-title">谷歌发布 Gemini Helium 模型：比 Hydrogen 更快更省，xhigh 编程速度最快达 2 倍</span>
          <span class="news-value-point">💡 IT之家 12 月 19 日消息，谷歌推出 Gemini Helium 模型，主打高并发工作流、并行子智能体、日常复杂任务提供顶级智能水平，同时…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/cpus/amds-22-core-medusa-point-apu-surfaces-with-radeon-960m-graphics-zen-6-engineering-sample-beats-last-gen-ryzen-ai-400-by-30-percent-in-published-multi-core-geekbench-result" target="_blank" rel="noopener" data-cat="keji" data-summary="AMD 的下一代移动处理器可能会将 10 核 Zen 6 APU 与 12 核小芯片相结合，同时保留 RDNA 3.5 集成显卡。" data-title="AMD’s 22-core ‘Medusa Point’ APU surfaces with Radeon 960M graphics" data-date="12-19 00:45" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-19 00:45</span>
          <span class="news-item-title">AMD 的 22 核“Medusa Point”APU 搭载 Radeon 960M 显卡亮相</span>
          <span class="news-item-title-en">AMD’s 22-core ‘Medusa Point’ APU surfaces with Radeon 960M graphics</span>
          <span class="news-value-point">💡 AMD 的下一代移动处理器可能会将 10 核 Zen 6 APU 与 12 核小芯片相结合，同时保留 RDNA 3.5 集成显卡</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/gpus/nvidias-rtx-3070-ti-is-officially-back-from-the-dead-in-a-limited-run-and-it-costs-more-than-the-rtx-5060" target="_blank" rel="noopener" data-cat="keji" data-summary="Gainward开始在中国销售“新款”RTX 3070 Ti，证实了此前的传闻。" data-title="Nvidia&#39;s RTX 3070 Ti is officially back from the dead in a limited run" data-date="12-19 00:20" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-19 00:20</span>
          <span class="news-item-title">英伟达的RTX 3070 Ti正式“起死回生”，但限量供应</span>
          <span class="news-item-title-en">Nvidia's RTX 3070 Ti is officially back from the dead in a limited run</span>
          <span class="news-value-point">💡 Gainward开始在中国销售“新款”RTX 3070 Ti，证实了此前的传闻</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">14 条</span>
    </div>
        <a class="news-item" href="https://www.ithome.com/1/044/499.htm" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="IT之家 12 月 19 日消息，科技媒体 NeoWin 昨日（12 月 17 日）发布博文，报道称在 12 月 14 日发布 1.1.26110.10 版 Defender 引擎更新中，微软修复了 Windows 10 系统中 1.1.26110.6 旧版引擎引发的兼容性故障。多名 Windows 10 用户反馈安装 1.1.26110.6 版 Defender 引擎（预估 12 月 10 日推送）后，Windows 安全中心反复提示病毒防护已过期，威胁服务也不断崩溃重启。崩溃日志显示 STATUS_ILLEGAL_INSTRUCTION 错误，而该错误代表 Defender 引擎试图执行处理器不支持的指令。有用户推测，新 Defender 引擎需要 SSE4.2 或 POPCNT 指令集" data-title="老电脑差点“裸奔”：微软悄然修复 Win10 Defender 崩溃 Bug" data-date="12-19 14:35" data-source="IT之家">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-19 14:35</span>
          <span class="news-item-title">老电脑差点“裸奔”：微软悄然修复 Win10 Defender 崩溃 Bug</span>
          <span class="news-value-point">💡 IT之家 12 月 19 日消息，科技媒体 NeoWin 昨日（12 月 17 日）发布博文，报道称在 12 月 14 日发布 1.1.2611…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13625513/man-utd-transfer-news-united-expected-to-bank-seven-figure-transfer-fee-for-jj-gabriel-from-real-madrid" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="周六报纸的热门报道和转移谣言..." data-title="Papers: Man Utd expected to bank seven-figure transfer fee for JJ Gabriel" data-date="12-19 07:18" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-19 07:18</span>
          <span class="news-item-title">媒体报道：曼联预计将为加布里埃尔·马丁内利-席尔瓦（JJ Gabriel）获得七位数转会费</span>
          <span class="news-item-title-en">Papers: Man Utd expected to bank seven-figure transfer fee for JJ Gabriel</span>
          <span class="news-value-point">💡 周六报纸的热门报道和转移谣言...</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13575723/european-football-news-and-transfers-barcelona-real-madrid-psg-bayern-munich-latest-and-more" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Euro latest: Bayern bounce back to beat Bremen, Lazio hit Frosinone for six" data-title="Euro latest: Bayern bounce back to beat Bremen, Lazio hit Frosinone for six" data-date="12-19 06:34" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-19 06:34</span>
          <span class="news-item-title">欧洲最新消息：拜仁强势反弹，击败不来梅；拉齐奥6-1大胜弗罗西诺内</span>
          <span class="news-item-title-en">Euro latest: Bayern bounce back to beat Bremen, Lazio hit Frosinone for six</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13025489/tottenham-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Tottenham latest: De Zerbi says Richarlison &#39;decided everything&#39;" data-title="Tottenham latest: De Zerbi says Richarlison &#39;decided everything&#39;" data-date="12-19 06:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-19 06:30</span>
          <span class="news-item-title">托特纳姆热刺最新消息：德泽尔比表示理查利森“决定了一切”</span>
          <span class="news-item-title-en">Tottenham latest: De Zerbi says Richarlison 'decided everything'</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/west-bromwich-albion-vs-sheffield-united/report/560760" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="西布朗在山楂球场以 2-0 战胜表现平平的谢菲尔德联队，与英冠领头羊米德尔斯堡和狼队积分持平。" data-title="West Brom beat lacklustre Sheff Utd to go third" data-date="12-19 06:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-19 06:00</span>
          <span class="news-item-title">西布朗击败表现平平的谢菲联，升至第三名</span>
          <span class="news-item-title-en">West Brom beat lacklustre Sheff Utd to go third</span>
          <span class="news-value-point">💡 西布朗在山楂球场以 2-0 战胜表现平平的谢菲尔德联队，与英冠领头羊米德尔斯堡和狼队积分持平</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13625263/arsenal-women-appoint-nick-cushing-as-head-coach-after-paying-denver-summit-release-fee" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="阿森纳女足已任命尼克·库欣为新任主教练，合同期至 2029 年。" data-title="Arsenal Women appoint Cushing" data-date="12-19 01:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-19 01:00</span>
          <span class="news-item-title">阿森纳女足任命库欣为教练</span>
          <span class="news-item-title-en">Arsenal Women appoint Cushing</span>
          <span class="news-value-point">💡 阿森纳女足已任命尼克·库欣为新任主教练，合同期至 2029 年</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13623874/devs-digest-dilan-markanday-mal-benning-rohan-luthra-arjan-raikhy-kam-kandola-write-to-aiff-in-bid-to-play-for-india" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="欢迎来到《Dev&#39;s Digest》，这是天空体育的议程设定专栏，Dev Trehan 在此提供独家新闻，并对英国南亚裔人士在足球领域的主要发展进行回顾。" data-title="Dev’s Digest: Five British Indians pen joint letter in bid to play for India" data-date="12-19 00:35" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-19 00:35</span>
          <span class="news-item-title">德夫的摘要：五名英籍印度人联名致函，希望为印度效力</span>
          <span class="news-item-title-en">Dev’s Digest: Five British Indians pen joint letter in bid to play for India</span>
          <span class="news-value-point">💡 欢迎来到《Dev's Digest》，这是天空体育的议程设定专栏，Dev Trehan 在此提供独家新闻，并对英国南亚裔人士在足球领域的主要发展…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13279303/everton-transfers-latest-news-rumours-and-gossip-live-updates-goals-and-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Everton latest: Hackney faces late fitness test before Forest trip" data-title="Everton latest: Hackney faces late fitness test before Forest trip" data-date="12-18 22:25" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-18 22:25</span>
          <span class="news-item-title">埃弗顿最新消息：哈克尼在前往诺丁汉森林客场比赛前将接受最后体能测试</span>
          <span class="news-item-title-en">Everton latest: Hackney faces late fitness test before Forest trip</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13625325/martin-odegaard-contract-arsenal-in-talks-with-captain-over-new-deal-with-kroenkes-to-decide-on-signing-left-winger-in-january" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="米克尔·阿尔特塔证实，阿森纳正在与马丁·厄德高就新合同进行谈判，当被问及他们是否计划在 1 月签下一名左边锋时，他表示“这是斯坦和乔什 [克伦克] 的问题”。" data-title="Arteta confirms Odegaard talks and says Kroenkes will decide on new winger" data-date="12-18 22:18" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-18 22:18</span>
          <span class="news-item-title">阿尔特塔确认与厄德高进行谈判，并表示克伦克家族将决定是否引进新边锋</span>
          <span class="news-item-title-en">Arteta confirms Odegaard talks and says Kroenkes will decide on new winger</span>
          <span class="news-value-point">💡 米克尔·阿尔特塔证实，阿森纳正在与马丁·厄德高就新合同进行谈判，当被问及他们是否计划在 1 月签下一名左边锋时，他表示“这是斯坦和乔什 [克伦克…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13025486/arsenal-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Arsenal latest: Man Utd too good to go down, says Arteta" data-title="Arsenal latest: Man Utd too good to go down, says Arteta" data-date="12-18 21:55" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-18 21:55</span>
          <span class="news-item-title">阿森纳最新消息：阿尔特塔表示，曼联太强了，不会降级。</span>
          <span class="news-item-title-en">Arsenal latest: Man Utd too good to go down, says Arteta</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13625264/mauricio-pochettino-says-manchester-united-still-more-attractive-for-new-players-than-90-per-cent-of-clubs-in-the-world" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="毛里西奥·波切蒂诺认为，即使在保级战中，曼联对引援目标的吸引力仍然比“90%的俱乐部”更大。" data-title="Poch: Man Utd still more attractive than 90 per cent of clubs" data-date="12-18 19:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-18 19:30</span>
          <span class="news-item-title">波切蒂诺：曼联的吸引力仍超过 90% 的俱乐部</span>
          <span class="news-item-title-en">Poch: Man Utd still more attractive than 90 per cent of clubs</span>
          <span class="news-value-point">💡 毛里西奥·波切蒂诺认为，即使在保级战中，曼联对引援目标的吸引力仍然比“90%的俱乐部”更大</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/watch/video/13625265/mauricio-pochettino-manchester-united-are-still-an-attractive-club" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼联主教练毛里西奥·波切蒂诺表示，尽管球队目前在英超联赛中排名倒数三位，但俱乐部对球员仍有吸引力。" data-title="&#39;United is United&#39; - Pochettino says Man Utd are STILL an attractive club" data-date="12-18 18:41" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-18 18:41</span>
          <span class="news-item-title">“曼联就是曼联”——波切蒂诺表示，曼联仍然是一家有吸引力的俱乐部</span>
          <span class="news-item-title-en">'United is United' - Pochettino says Man Utd are STILL an attractive club</span>
          <span class="news-value-point">💡 曼联主教练毛里西奥·波切蒂诺表示，尽管球队目前在英超联赛中排名倒数三位，但俱乐部对球员仍有吸引力</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/watch/video/13625250/manchester-utd-latest-will-mauricio-pochettino-have-the-final-say-on-transfers" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="观看曼联主教练毛里西奥·波切蒂诺与记者深入交流，讨论他是否将在1月份的转会中拥有最终决定权。" data-title="&#39;I want to be involved&#39; - Will Pochettino have final say on Man Utd transfers?" data-date="12-18 18:12" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-18 18:12</span>
          <span class="news-item-title">“我想参与其中”——波切蒂诺会在曼联的转会事务上拥有最终决定权吗？</span>
          <span class="news-item-title-en">'I want to be involved' - Will Pochettino have final say on Man Utd transfers?</span>
          <span class="news-value-point">💡 观看曼联主教练毛里西奥·波切蒂诺与记者深入交流，讨论他是否将在1月份的转会中拥有最终决定权</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13624047/should-mauricio-pochettino-wait-to-change-man-utd-style-of-play-until-after-arsenal-trip" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼联再经历一个糟糕的周末，就将在圣诞节当天跌至英超联赛的垫底位置。要确保他们不会垫底，唯一的办法就是在客场对阵卫冕冠军时取得好成绩。" data-title="Man Utd need to play &#39;survival football&#39; but will that work against Arsenal?" data-date="12-18 17:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-18 17:00</span>
          <span class="news-item-title">曼联需要踢“保级足球”，但这招对阵阿森纳管用吗？</span>
          <span class="news-item-title-en">Man Utd need to play 'survival football' but will that work against Arsenal?</span>
          <span class="news-value-point">💡 曼联再经历一个糟糕的周末，就将在圣诞节当天跌至英超联赛的垫底位置</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.ithome.com/1/044/505.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 19 日消息，博主 @数码闲聊站 今日曝光小米 REDMI Note 18 Pro Max 主要规格，主打万级大电池。据其爆料，该机正面配备一块 6.83 英寸 1.5K+120Hz OLED 直屏，搭载天玑 7550-Ultra 处理器，内置 10080mAh 大电池并支持 67W 快充，提供 IP66/IP68/IP69/IP69K 防尘防水。REDMI Note 18 系列手机将在 12 月 22 日正式发布，包含 Note 18、Note 18 Pro 和 Note 18 Pro Max 三款机型，官方号称将以“超国标品质”打造新一代国民手机，更抗摔、更防水、更长续航、更流畅体验。据此前官方预热，REDMI Note 18 Pro Max 搭载 10080mAh" data-title="小米 REDMI Note 18 Pro Max 规格曝光：天玑 7550-Ultra 处理器、10080mAh 大电池" data-date="12-19 15:01" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-19 15:01</span>
          <span class="news-item-title">小米 REDMI Note 18 Pro Max 规格曝光：天玑 7550-Ultra 处理器、10080mAh 大电池</span>
          <span class="news-value-point">💡 IT之家 12 月 19 日消息，博主 @数码闲聊站 今日曝光小米 REDMI Note 18 Pro Max 主要规格，主打万级大电池</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/044/504.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 19 日消息，摩米士现已在京东上架 Passport 磁吸移动电源，相应产品尺寸专为苹果 iPhone Duo 设计，可以吸附在机型背面。京东摩米士 Passport 移动电源 373 元起直达链接其中，5000mAh 版本支持 20W 有线输出和 15W 无线输出，首发价 373 元；10000mAh 版本支持 45W 有线输出和 15W 无线输出，首发价 438 元。不过这两款产品为苹果设备无线充电时功率最高仅为 7.5W。两款产品均采用近方形机身设计，尺寸 86x80mm，其中 5000mAh 版本厚度 10mm，10000mAh 版本厚度 16mm。机身采用铝合金、玻璃及阻燃 PC+ABS 材质，配备有电源按键及 LED 电量指示灯。电芯方面，两款产品均搭载 Se" data-title="摩米士推出 Passport 磁吸移动电源：适配苹果 iPhone Duo 尺寸，提供 5000/10000mAh 版本，373 元起" data-date="12-19 14:54" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-19 14:54</span>
          <span class="news-item-title">摩米士推出 Passport 磁吸移动电源：适配苹果 iPhone Duo 尺寸，提供 5000/10000mAh 版本，373 元起</span>
          <span class="news-value-point">💡 IT之家 12 月 19 日消息，摩米士现已在京东上架 Passport 磁吸移动电源，相应产品尺寸专为苹果 iPhone Duo 设计，可以吸…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/044/503.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 19 日消息，王自如今天（12 月 19 日）凌晨在微博发文，称自家团队人员通过“同城急送”寄出两台云台相机、一部手机、一张车钥匙等工作物品，收件人收到的却是一根台式机电源线，后续报警，相应消息引发网友讨论。对此，顺丰集团在其博文评论区回应称“深表歉意”，要求其通过私信提供相关单号及联系方式。不过王自如直接公开回复了订单号，并询问对方“是机器人客服还是人工客服”，随后顺丰集团回复称“是人工客服，已有反馈同城跟进处理”。IT之家注意到，“顺丰同城”官方微博在今天 11:49 对此进行回应，称“经核实，当时同一地点有两位用户下单，两位骑手同时取件，导致物品由配送另一个订单的骑手误取并送往了另一个订单的收件地址；目前物品已找到，正安排送往正确的地址”。" data-title="顺丰同城回应“王自如团队同城急送订单遭掉包”：同一地点两单同时取件导致错送、物品已找回" data-date="12-19 14:50" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-19 14:50</span>
          <span class="news-item-title">顺丰同城回应“王自如团队同城急送订单遭掉包”：同一地点两单同时取件导致错送、物品已找回</span>
          <span class="news-value-point">💡 IT之家 12 月 19 日消息，王自如今天（12 月 19 日）凌晨在微博发文，称自家团队人员通过“同城急送”寄出两台云台相机、一部手机、一张…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/044/501.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 19 日消息，当地时间 16 日，据外媒 The Register 报道，空客负责数字化业务的执行副总裁凯瑟琳 · 热斯坦透露，今年前 8 个月，空客记录的最高优先级安全漏洞就有 65 个，去年全年仅有 10 个。她认为，漏洞数量激增与 AI 有关。这类漏洞的优先级为 P0，一旦发现，空客内部安全团队就得全员出动，尽量减少风险暴露，第一时间修复漏洞。攻击者下手的速度也快了不少。热斯坦预计，到 2026 年底，从漏洞公开披露到攻击者加以利用，时间将缩短至 1 小时以内。“两年前，攻击者要利用一个漏洞还需要 20 天，今年年初缩短到了大约 1 至 2 天，现在只需要几个小时。我们预计，到今年年底，最多只需 1 小时。”公开披露的漏洞数量也在猛增。据估计，今年第三季度是去年同期" data-title="去年全年的六倍多！空中客车今年前 8 个月记录 65 个最高优先级安全漏洞" data-date="12-19 14:49" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-19 14:49</span>
          <span class="news-item-title">去年全年的六倍多！空中客车今年前 8 个月记录 65 个最高优先级安全漏洞</span>
          <span class="news-value-point">💡 IT之家 12 月 19 日消息，当地时间 16 日，据外媒 The Register 报道，空客负责数字化业务的执行副总裁凯瑟琳 · 热斯坦透…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/044/500.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 19 日消息，AR 厂商 Magic Leap 宣布正式将总部迁至美国得克萨斯州普弗卢格维尔（Pflugerville），并计划在当地建设专门的光波导生产设施。公司表示，新工厂建成后每年可生产 800 万至 1,000 万片光波导，进一步扩大面向 AI 显示眼镜市场的光学组件供应能力。公开信息显示，光波导是一种极薄的光学元件，能够将显示屏发出的光线引导至用户眼睛，使数字图像叠加在现实世界视野中。与目前许多消费级 AR 眼镜采用的鸟浴式光学方案相比，光波导方案更加轻薄紧凑，但制造难度和成本也相对更高。▲ 图源 Magic Leap据 Magic Leap 透露，新工厂位于得克萨斯州首府奥斯汀附近，Magic Leap 希望通过此次搬迁，将旗下相关业务整合至一座专门设计的光波" data-title="不造头显改当元件供应商：AR 厂商 Magic Leap 总部迁往得州，拟在当地建设光波导生产设施" data-date="12-19 14:36" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-19 14:36</span>
          <span class="news-item-title">不造头显改当元件供应商：AR 厂商 Magic Leap 总部迁往得州，拟在当地建设光波导生产设施</span>
          <span class="news-value-point">💡 IT之家 12 月 19 日消息，AR 厂商 Magic Leap 宣布正式将总部迁至美国得克萨斯州普弗卢格维尔（Pflugerville），并…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/044/498.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 19 日消息，小米 REDMI 5 Pro 投影仪广色域版现已上架预约，首发到手价 2599 元起，部分地区可享 10% 国家补贴，将于 12 月 22 日 10:00 现货开售。 京东 小米投影仪 REDMI 5 Pro 广色域 到手价 2599 元 直达链接 该投影仪是小米首款搭载 2LCD 技术的投影仪，由小米联合华星光电联合研发，号称是行业首发的全新 2LCD 投影显示方案。该方案采用 RG 彩色屏 + Mono 黑白屏的双屏组合，通过双光路实时合光实现全彩输出，突破了传统单片 LCD 投影的亮度与色彩瓶颈，告别“高亮则色淡”的问题，从硬件层面解决了散斑与彩虹纹的长期困扰。这款投影仪达到了 1000 流明 CVIA 亮度，拥有 15000:1 的动态对比度，能够精" data-title="小米 REDMI 5 Pro 投影仪广色域版上架预约：首搭 2LCD 显示技术，到手 2599 元" data-date="12-19 14:32" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-19 14:32</span>
          <span class="news-item-title">小米 REDMI 5 Pro 投影仪广色域版上架预约：首搭 2LCD 显示技术，到手 2599 元</span>
          <span class="news-value-point">💡 IT之家 12 月 19 日消息，小米 REDMI 5 Pro 投影仪广色域版现已上架预约，首发到手价 2599 元起，部分地区可享 10% 国…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-19/10751571.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="临近岁末，你的游园年卡回本了吗" data-title="“晒回本账单”刷屏社交平台 临近岁末，你的游园年卡回本了吗？" data-date="12-19 14:13" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-19 14:13</span>
          <span class="news-item-title">“晒回本账单”刷屏社交平台 临近岁末，你的游园年卡回本了吗？</span>
          <span class="news-value-point">💡 临近岁末，你的游园年卡回本了吗</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-19/10751556.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网成都12月19日电 (记者 刘忠俊)记者19日从国家矿山安全监察局四川局(以下简称“四川局”)获悉，该局综合运用政策宣讲、法治手段、事故推动等方式，倒逼不具备安全生产条件、主观恶意违法违规的矿山关停退出。日前，结合暗查暗访、专项核查和事故调查结果，又一批存在重大事故隐患的“带病”矿山被依法处理并引导关闭退出。" data-title="四川一批存在重大事故隐患的“带病”矿山依法关闭退出" data-date="12-19 13:48" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-19 13:48</span>
          <span class="news-item-title">四川一批存在重大事故隐患的“带病”矿山依法关闭退出</span>
          <span class="news-value-point">💡 中新网成都12月19日电 (记者 刘忠俊)记者19日从国家矿山安全监察局四川局(以下简称“四川局”)获悉，该局综合运用政策宣讲、法治手段、事故推…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-19/10751557.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网广州12月19日电 (记者 程景伟)《榫卯丹心 光耀湾区》广东高技能人才专场宣讲报告剧18日晚在广东广播电视台1600演播厅拉开帷幕，以“榫卯”为贯穿全场的叙事意象，激励广大青年走技能成才、技能报国之路。" data-title="榫卯之间见匠心 “报告剧”展现广东技能人才风貌" data-date="12-19 13:43" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-19 13:43</span>
          <span class="news-item-title">榫卯之间见匠心 “报告剧”展现广东技能人才风貌</span>
          <span class="news-value-point">💡 中新网广州12月19日电 (记者 程景伟)《榫卯丹心 光耀湾区》广东高技能人才专场宣讲报告剧18日晚在广东广播电视台1600演播厅拉开帷幕，以“…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-19/10751552.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网郑州12月19日电 (记者 李超庆)铲雪车在前撒盐铲雪，路警车辆在后压速带道。连日来，受大范围雨雪冰冻天气影响，河南交警会同高速公路“一路多方”力量快速响应、协同联动，昼夜坚守，加密路面巡逻频次，紧盯桥梁、匝道等易结冰点段，联合开展除雪融冰、压速带道，守护民众平安出行。" data-title="不惧风雪 河南交警多部门联动战冰雪保畅通" data-date="12-19 13:39" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-19 13:39</span>
          <span class="news-item-title">不惧风雪 河南交警多部门联动战冰雪保畅通</span>
          <span class="news-value-point">💡 中新网郑州12月19日电 (记者 李超庆)铲雪车在前撒盐铲雪，路警车辆在后压速带道</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-19/10751551.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网广州12月19日电 (孙秋霞 冯建奎)广东省政府办公厅近日印发《广东省地质灾害综合防控能力提升工作方案(2026—2028年)》(下称“方案”)，根据方案，广东将实施地质灾害避险搬迁“优居”工程，对完成搬迁的县(市、区)实行奖补。" data-title="广东将实施地质灾害避险搬迁“优居”工程" data-date="12-19 13:38" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-19 13:38</span>
          <span class="news-item-title">广东将实施地质灾害避险搬迁“优居”工程</span>
          <span class="news-value-point">💡 中新网广州12月19日电 (孙秋霞 冯建奎)广东省政府办公厅近日印发《广东省地质灾害综合防控能力提升工作方案(2026—2028年)》(下称“方…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-19/10751539.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="鹅肝、鱼子酱、松露、伏特加、油橄榄、澳洲坚果......近年来，不少原本产自域外、消费也在域外的“洋货”，正大量产自中国农场车间、森林田野，被许多人称为“中国新特产”。曾经并不产鱼子酱的中国，如今生产了全球60%的鱼子酱，成为全球最大的鱼子酱生产国。" data-title="开局之年“三农”探新丨川西深山里的“黑色黄金”" data-date="12-19 12:47" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-19 12:47</span>
          <span class="news-item-title">开局之年“三农”探新丨川西深山里的“黑色黄金”</span>
          <span class="news-value-point">💡 鹅肝、鱼子酱、松露、伏特加、油橄榄、澳洲坚果......近年来，不少原本产自域外、消费也在域外的“洋货”，正大量产自中国农场车间、森林田野，被许…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-19/10751538.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="冰雪微笑曲线 | 赛场扎根日常 冰雪融入城市" data-title="赛场扎根日常 冰雪融入城市" data-date="12-19 12:23" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-19 12:23</span>
          <span class="news-item-title">赛场扎根日常 冰雪融入城市</span>
          <span class="news-value-point">💡 冰雪微笑曲线 | 赛场扎根日常 冰雪融入城市</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-19/10751535.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网重庆12月19日电 题：乌蒙山里的“生命接力”：农工党重庆市委会“地域+领域”组团式帮扶毕节纪实" data-title="乌蒙山里的“生命接力”：农工党重庆市委会“地域+领域”组团式帮扶毕节纪实" data-date="12-19 12:19" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-19 12:19</span>
          <span class="news-item-title">乌蒙山里的“生命接力”：农工党重庆市委会“地域+领域”组团式帮扶毕节纪实</span>
          <span class="news-value-point">💡 中新网重庆12月19日电 题：乌蒙山里的“生命接力”：农工党重庆市委会“地域+领域”组团式帮扶毕节纪实</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-19/10751533.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网拉萨12月19日电 (李林)19日，中国电建成都勘测设计研究院(以下简称成都院)介绍，自1956年首批技术人员进入西藏昌都市开展电站选点工作以来，该院在西藏自治区参与规划设计、建设运营的重大工程已达200余个，累计创造100余项“西藏首个”“国内最高”等工程纪录。" data-title="成都院在藏七十年建成200余个重大工程 创100余项纪录" data-date="12-19 12:15" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-19 12:15</span>
          <span class="news-item-title">成都院在藏七十年建成200余个重大工程 创100余项纪录</span>
          <span class="news-value-point">💡 中新网拉萨12月19日电 (李林)19日，中国电建成都勘测设计研究院(以下简称成都院)介绍，自1956年首批技术人员进入西藏昌都市开展电站选点工…</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-19 15:07（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
