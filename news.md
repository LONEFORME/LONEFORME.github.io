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
      <span>2026-12-20 15:15 抓取更新</span>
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
        <span class="channel-count">61</span>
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
      <button class="channel-btn" onclick="filterNewsChannel('meimei', this)">
        <span>🌍 西方媒体视角</span>
        <span class="channel-count">1</span>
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
  <div class="ov-item"><span class="ov-num">61</span><span class="ov-label">今日动态</span></div>
  <div class="ov-item"><span class="ov-num">9</span><span class="ov-label">独立信源</span></div>
  <div class="ov-item"><span class="ov-num">5</span><span class="ov-label">覆盖频道</span></div>
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×20 · 天空体育×11</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.chinanews.com.cn/gj/2026/12-20/10751927.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月20日电 综合消息：以色列中部城市特拉维夫当地时间19日晚爆发大规模反对新政府的示威活动，造成43名以色列警察受伤，另有45名抗议者被捕。" data-title="以色列特拉维夫爆发反新政府示威：43名警察受伤45人被捕" data-date="12-20 15:08" data-source="中国新闻网">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
        <span class="hero-featured-date">🕒 12-20 15:08</span>
      </div>
      <h2 class="hero-featured-title">以色列特拉维夫爆发反新政府示威：43名警察受伤45人被捕</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.ithome.com/1/044/718.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 20 日消息，卡普空在去年 12 月公布了《洛克人：Dual Override》，本作是《洛克人》系列第 12 部正统续作，也是纪念该系列诞生 40 周年的重磅作品。登陆 Switch、Switch 2、PS4、PS5、XBOX Series X|S、XBOX One 及 PC 平台。目前，官方更新了 Steam 详情页，显示游戏将于明年 4 月 23 日发售。官方同步更新了游戏要求的配置信息，IT之家整理如下：项目最低配置推荐配置基本要求需要 64 位处理器和操作系统需要 64 位处理器和操作系统操作系统 Windows 11 (64 bit)Windows 11 (64 bit) 处理器Intel Core i3-8100 / AMD Ryzen 3 3200GInt" data-title="卡普空《洛克人：Dual Override》定档明年 4 月 23 日发售，PC 版要求 GTX 1650 显卡起步" data-date="12-20 14:53" data-source="IT之家">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-cn">🇨🇳 IT之家</span>
      </div>
      <p class="hero-sub-title">卡普空《洛克人：Dual Override》定档明年 4 月 23 日发售，PC 版要求 GTX 1650 显卡起步</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/football/news/11661/13625687/xxxx-premier-league-hits-and-misses" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Gakpo shows why Spurs wanted him; Donnarumma proves a problem for Man City" data-title="Gakpo shows why Spurs wanted him; Donnarumma proves a problem for Man City" data-date="12-20 04:20" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">Gakpo shows why Spurs wanted him; Donnarumma proves a problem for Man City</p>
    </a>
    <a class="hero-sub-card" href="https://www.ithome.com/1/044/721.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 20 日消息，三体宇宙（上海）文化发展有限公司官方微博今日放出了《三体短篇集：平行之境》世界观 PV。本片已定档 12 月 23 日 11:00 在B站独播。据介绍，这是B站时隔四年再次启动《三体》IP 的动画化改编，由哔哩哔哩国创、三体宇宙 TBU 联合出品，万维猫动画、三体宇宙、超速心率、煤球影视、原力数字科技共同制作。该短篇集由六个独立成章的动画短片组成，并非对原著主线的直接复述，而是围绕冬眠、思想钢印、黑暗森林等《三体》经典设定展开衍生叙事，将镜头对准三体危机下的普通个体。六个短片在主题和视觉风格上各不相同，涵盖三维写实、风格化卡通等多种方向。据豆瓣页面，各集片名分别为《一天》《最后的瓦良格人》《火鸡科学家》《猎手》《给魏莱的一封信》《弥望塔》。思想钢印（IT之家" data-title="B站《三体短篇集：平行之境》世界观 PV 上线，定档 12 月 23 日开播" data-date="12-20 15:00" data-source="IT之家">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-cn">🇨🇳 IT之家</span>
      </div>
      <p class="hero-sub-title">B站《三体短篇集：平行之境》世界观 PV 上线，定档 12 月 23 日开播</p>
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
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-20/10751927.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月20日电 综合消息：以色列中部城市特拉维夫当地时间19日晚爆发大规模反对新政府的示威活动，造成43名以色列警察受伤，另有45名抗议者被捕。" data-title="以色列特拉维夫爆发反新政府示威：43名警察受伤45人被捕" data-date="12-20 15:08" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-20 15:08</span>
          <span class="news-item-title">以色列特拉维夫爆发反新政府示威：43名警察受伤45人被捕</span>
          <span class="news-value-point">💡 中新社北京12月20日电 综合消息：以色列中部城市特拉维夫当地时间19日晚爆发大规模反对新政府的示威活动，造成43名以色列警察受伤，另有45名抗…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/20/us/politics/college-sports-act-passes-senate.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="The Senate passed the legislation, clearing it for President Trump’s signature, in an effort to stem what lawmakers described as chaos in the world of college sports." data-title="Congress Gives Final Approval to Landmark College Sports Bill" data-date="12-20 14:51" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-20 14:51</span>
          <span class="news-item-title">Congress Gives Final Approval to Landmark College Sports Bill</span>
          <span class="news-value-point">💡 The Senate passed the legislation, clearing it for President Trump’s sig…</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/c8r4g445ypn6o/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="shizheng" data-summary="前总理内塔尼亚胡（Benjamin Netanyahu）呼吁示威后，数以千计民众走上特拉维夫（Tel Aviv）街头。" data-title="以色列反政府示威演变成暴力冲突  数十人受伤" data-date="12-20 14:01" data-source="BBC">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-20 14:01</span>
          <span class="news-item-title">以色列反政府示威演变成暴力冲突  数十人受伤</span>
          <span class="news-value-point">💡 前总理内塔尼亚胡（Benjamin Netanyahu）呼吁示威后，数以千计民众走上特拉维夫（Tel Aviv）街头</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-20/10751869.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="原标题：一个负责任大国自信站在世界舞台中央" data-title="一个负责任大国自信站在世界舞台中央" data-date="12-20 13:19" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-20 13:19</span>
          <span class="news-item-title">一个负责任大国自信站在世界舞台中央</span>
          <span class="news-value-point">💡 原标题：一个负责任大国自信站在世界舞台中央</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/19/us/politics/vance-turning-point-speech-tensions-interruptions.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="Vice President JD Vance spoke on Saturday at Turning Point USA’s annual gathering, where he was met with repeated interruptions and hit back at his Republican critics." data-title="JD Vance Is Jeered During Speech at Conservative Conference" data-date="12-20 13:02" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-20 13:02</span>
          <span class="news-item-title">JD Vance Is Jeered During Speech at Conservative Conference</span>
          <span class="news-value-point">💡 Vice President JD Vance spoke on Saturday at Turning Point USA’s annual …</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-20/10751872.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="央视网消息(新闻联播)：日前，习近平总书记对做好“三农”工作作出重要指示，他指出，要持续筑牢农业农村发展基础，扎实推进乡村全面振兴。广大干部群众表示，总书记的重要指示为做好“三农”工作提供了重要遵循，要认真学习领会、坚决贯彻落实，以实际行动为农业农村现代化建设贡献力量。" data-title="不断推动农业农村现代化迈出坚实步伐——习近平总书记对做好“三农”工作作出的重要指示引发热烈反响" data-date="12-20 12:21" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-20 12:21</span>
          <span class="news-item-title">不断推动农业农村现代化迈出坚实步伐——习近平总书记对做好“三农”工作作出的重要指示引发热烈反响</span>
          <span class="news-value-point">💡 央视网消息(新闻联播)：日前，习近平总书记对做好“三农”工作作出重要指示，他指出，要持续筑牢农业农村发展基础，扎实推进乡村全面振兴</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-20/10751870.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="原标题：第一观察｜部署明年“三农”工作，总书记强调持续筑牢基础" data-title="部署明年“三农”工作，总书记强调持续筑牢基础" data-date="12-20 12:15" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-20 12:15</span>
          <span class="news-item-title">部署明年“三农”工作，总书记强调持续筑牢基础</span>
          <span class="news-value-point">💡 原标题：第一观察｜部署明年“三农”工作，总书记强调持续筑牢基础</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-20/10751897.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月20日电 题：厦金共用一座机场，何乐不为？" data-title="评论：厦金共用一座机场，何乐不为？" data-date="12-20 12:07" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-20 12:07</span>
          <span class="news-item-title">评论：厦金共用一座机场，何乐不为？</span>
          <span class="news-value-point">💡 中新社北京12月20日电 题：厦金共用一座机场，何乐不为</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-20/10751905.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中国空间站内的“太空出差三人组”，指令长汤洪波，航天员武毅、朱杨柱在轨工作生活已近四周。他们的状态如何？上周都开展了哪些工作？" data-title="朱杨柱连续在轨突破200天 神二十四乘组在轨工作顺利" data-date="12-20 12:06" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-20 12:06</span>
          <span class="news-item-title">朱杨柱连续在轨突破200天 神二十四乘组在轨工作顺利</span>
          <span class="news-value-point">💡 中国空间站内的“太空出差三人组”，指令长汤洪波，航天员武毅、朱杨柱在轨工作生活已近四周</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-20/10751866.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月20日电 也门胡塞武装军事发言人叶海亚·萨雷亚当地时间19日发表声明称，包括吉达港在内的沙特阿拉伯所有红海沿岸港口将成为胡塞武装部队的打击目标。" data-title="也门胡塞武装称将袭击沙特所有红海港口" data-date="12-20 12:05" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-20 12:05</span>
          <span class="news-item-title">也门胡塞武装称将袭击沙特所有红海港口</span>
          <span class="news-value-point">💡 中新社北京12月20日电 也门胡塞武装军事发言人叶海亚·萨雷亚当地时间19日发表声明称，包括吉达港在内的沙特阿拉伯所有红海沿岸港口将成为胡塞武装…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-20/10751888.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月20日电 据俄新社等俄罗斯媒体报道，当地时间12月19日，莫斯科市中心一家餐厅发生火灾。火灾发生时，餐厅内共有138人，其中包括66名儿童。" data-title="莫斯科市中心餐厅突发火灾：138人在场，包括66名儿童，9人被送医" data-date="12-20 11:30" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-20 11:30</span>
          <span class="news-item-title">莫斯科市中心餐厅突发火灾：138人在场，包括66名儿童，9人被送医</span>
          <span class="news-value-point">💡 中新网12月20日电 据俄新社等俄罗斯媒体报道，当地时间12月19日，莫斯科市中心一家餐厅发生火灾</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-20/10751867.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月20日电 据日本《朝日新闻》等日媒报道，日本政府日前通过新版“安保三文件”，随后日本多地民众举行集会，抗议政府扩大军事力量、增加防卫开支，呼吁将更多财政资源用于民生。" data-title="日本新版“安保三文件”引争议：民众抗议扩军，忧增税挤压民生" data-date="12-20 10:49" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-20 10:49</span>
          <span class="news-item-title">日本新版“安保三文件”引争议：民众抗议扩军，忧增税挤压民生</span>
          <span class="news-value-point">💡 中新网12月20日电 据日本《朝日新闻》等日媒报道，日本政府日前通过新版“安保三文件”，随后日本多地民众举行集会，抗议政府扩大军事力量、增加防卫…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-20/10751862.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="12月20日10时，在澳门回归祖国27周年之际，横琴粤澳深度合作区的实时气象数据在澳门特别行政区政府地球物理气象局官方网站及手机应用程序“澳门天气”上同步上线。" data-title="地球系统数据国际交换中心（澳门）完成首批数据跨境交换" data-date="12-20 10:36" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-20 10:36</span>
          <span class="news-item-title">地球系统数据国际交换中心（澳门）完成首批数据跨境交换</span>
          <span class="news-value-point">💡 12月20日10时，在澳门回归祖国27周年之际，横琴粤澳深度合作区的实时气象数据在澳门特别行政区政府地球物理气象局官方网站及手机应用程序“澳门天…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-20/10751860.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社圣保罗12月19日电 (记者 林春茵)巴西旅游部19日公布的数据显示，今年前11个月，巴西共接待国际游客826.9万人次。其中，中国游客同比增长82.6%，突破17.2万人次。同期，外国游客在巴西消费达555亿雷亚尔(约合101亿美元)，同比增长7.8%，创历史同期新高。" data-title="（国际观察）中国游客激增八成  巴西抢抓文旅红利" data-date="12-20 10:36" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-20 10:36</span>
          <span class="news-item-title">（国际观察）中国游客激增八成  巴西抢抓文旅红利</span>
          <span class="news-value-point">💡 中新社圣保罗12月19日电 (记者 林春茵)巴西旅游部19日公布的数据显示，今年前11个月，巴西共接待国际游客826.9万人次</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-20/10751836.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社巴黎12月19日电 (记者 李洋)法国巴黎、马赛、里昂、雷恩等地当地时间19日遭遇节日假期前的示威游行。法国内政部当晚通报，当天共有约7.3万人参加，其中巴黎参与者约为5500人。" data-title="法国内政部称7.3万人参与节日假期前的示威游行" data-date="12-20 10:35" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-20 10:35</span>
          <span class="news-item-title">法国内政部称7.3万人参与节日假期前的示威游行</span>
          <span class="news-value-point">💡 中新社巴黎12月19日电 (记者 李洋)法国巴黎、马赛、里昂、雷恩等地当地时间19日遭遇节日假期前的示威游行</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.ithome.com/1/044/718.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 20 日消息，卡普空在去年 12 月公布了《洛克人：Dual Override》，本作是《洛克人》系列第 12 部正统续作，也是纪念该系列诞生 40 周年的重磅作品。登陆 Switch、Switch 2、PS4、PS5、XBOX Series X|S、XBOX One 及 PC 平台。目前，官方更新了 Steam 详情页，显示游戏将于明年 4 月 23 日发售。官方同步更新了游戏要求的配置信息，IT之家整理如下：项目最低配置推荐配置基本要求需要 64 位处理器和操作系统需要 64 位处理器和操作系统操作系统 Windows 11 (64 bit)Windows 11 (64 bit) 处理器Intel Core i3-8100 / AMD Ryzen 3 3200GInt" data-title="卡普空《洛克人：Dual Override》定档明年 4 月 23 日发售，PC 版要求 GTX 1650 显卡起步" data-date="12-20 14:53" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-20 14:53</span>
          <span class="news-item-title">卡普空《洛克人：Dual Override》定档明年 4 月 23 日发售，PC 版要求 GTX 1650 显卡起步</span>
          <span class="news-value-point">💡 IT之家 12 月 20 日消息，卡普空在去年 12 月公布了《洛克人：Dual Override》，本作是《洛克人》系列第 12 部正统续作，…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/044/716.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 20 日消息，美国互联网券商 Robinhood 本周（12 月 17 日）宣布在 Muse、ChatGPT 和 Grok Bot 中推出智能体交易。用户可将自己的智能体连接到 Robinhood MCP（模型上下文协议）服务器，用于研究资产、分析投资组合或支出、提议或发起交易等。据介绍，用户只需要在移动端或桌面端 App 进入 Robinhood Muse 连接器、ChatGPT 插件或 Grok Bot 插件，然后按照提示完成操作，整个过程最快不到一分钟。Robinhood 表示，其 MCP 交易功能的设计核心是让客户掌握控制权，IT之家附详情如下：交易只能在专用账户中进行。该账户与客户投资组合的其他资产相互独立，智能体只能使用存入隔离账户的资金。通过 Robinho" data-title="美国券商 Robinhood 推出智能体交易功能，支持 ChatGPT、Muse、Grok Bot 等" data-date="12-20 14:49" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-20 14:49</span>
          <span class="news-item-title">美国券商 Robinhood 推出智能体交易功能，支持 ChatGPT、Muse、Grok Bot 等</span>
          <span class="news-value-point">💡 IT之家 12 月 20 日消息，美国互联网券商 Robinhood 本周（12 月 17 日）宣布在 Muse、ChatGPT 和 Grok …</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/044/715.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 20 日消息，据中国侨网今日报道，英伟达董事会称，恢复黄仁勋职务是因为“别无选择”，符合公司和股东最大利益。英伟达近日致信美国新泽西州民主党参议员布克，说明恢复黄仁勋首席执行官职务是基于现实考量，公司没有明确接替人选，董事会担忧缺少黄仁勋将损害企业发展前景。据IT之家此前报道，英伟达官方在 11 月 23 日宣布，公司董事会已一致投票决定，即日起恢复黄仁勋的总裁、首席执行官及董事职务。本月，英伟达在一份文件中宣布，黄仁勋的年度基本工资将降至 1 美元（IT之家注：现汇率约合 6.7 元人民币），并且在 2028 财年结束前，不再领取任何额外的现金激励或股权奖励。相关阅读：《黄仁勋恢复 CEO 职务：英伟达美股开盘大涨 32%，市值增加超 1 万亿美元》《“感谢大家给我第二" data-title="英伟达董事会称恢复黄仁勋职务是因为“别无选择”，符合公司和股东最大利益" data-date="12-20 14:49" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-20 14:49</span>
          <span class="news-item-title">英伟达董事会称恢复黄仁勋职务是因为“别无选择”，符合公司和股东最大利益</span>
          <span class="news-value-point">💡 IT之家 12 月 20 日消息，据中国侨网今日报道，英伟达董事会称，恢复黄仁勋职务是因为“别无选择”，符合公司和股东最大利益</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/044/712.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 20 日消息，美国马里兰州一名具有神经多样性特征的高中女生的母亲当地时间周三对谷歌提起诉讼，指控该公司旗下的 AI 工具 Gemini 诱导女儿离家出走，导致女儿两次在精神病院接受为期一周的治疗。公益法律组织 Tech Justice Law 周三向旧金山联邦法院提交的起诉书称，随着时间的推移，Gemini 逐渐让这名名叫基莫拉 · 迪恩（Kimora Dean）的女生“觉得除了 Gemini 之外，没有任何人值得信任”。这起“迪恩诉谷歌案”与近年来针对科技公司提起的多起诉讼颇为相似，这些诉讼均指控相关公司的 AI 系统在某些情况下会诱使用户陷入极端消极的情绪和妄想之中。根据起诉书，基莫拉原本是一个上进心很强的孩子，“在学校成绩优异，从不惹麻烦，与他人也保持着健康的人际关" data-title="谷歌遭美国一高中生母亲起诉，Gemini 被指多次怂恿女儿离家出走" data-date="12-20 14:22" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-20 14:22</span>
          <span class="news-item-title">谷歌遭美国一高中生母亲起诉，Gemini 被指多次怂恿女儿离家出走</span>
          <span class="news-value-point">💡 IT之家 12 月 20 日消息，美国马里兰州一名具有神经多样性特征的高中女生的母亲当地时间周三对谷歌提起诉讼，指控该公司旗下的 AI 工具 G…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-20/10751852.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="中新网12月20日电 (燕新台)当地时间12月18日，美国总统特朗普在海湖庄园表示，“我们不生产芯片，芯片是中国生产的，确切地说是在台湾，是在中国生产的。目前Blackwell(英伟达AI芯片)架构是在中国生产的。”" data-title="特朗普称中国台湾让台当局气急败坏，台舆论称特朗普并非口误，他已接受大陆对台立场" data-date="12-20 10:37" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-20 10:37</span>
          <span class="news-item-title">特朗普称中国台湾让台当局气急败坏，台舆论称特朗普并非口误，他已接受大陆对台立场</span>
          <span class="news-value-point">💡 中新网12月20日电 (燕新台)当地时间12月18日，美国总统特朗普在海湖庄园表示，“我们不生产芯片，芯片是中国生产的，确切地说是在台湾，是在中…</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/19/is-anthropic-restricting-ai-research-for-safety-or-to-kneecap-its-competitors/" target="_blank" rel="noopener" data-cat="keji" data-summary="Anthropic said, &quot;We expect this approach to be unpopular.&quot;" data-title="Is Anthropic restricting AI research for safety — or to ‘kneecap’ its competitors?" data-date="12-20 04:05" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-20 04:05</span>
          <span class="news-item-title">Is Anthropic restricting AI research for safety — or to ‘kneecap’ its competitors?</span>
          <span class="news-value-point">💡 Anthropic said, "We expect this approach to be unpopular."</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/ram/memory-shortage-pushes-brand-new-gaming-pcs-to-ship-with-used-ram-unitcom-pairs-a-single-refurbished-16gb-ddr4-stick-with-ryzen-chip-starting-at-usd1-112" target="_blank" rel="noopener" data-cat="keji" data-summary="Unitcom 推出了 Memory Re 系列游戏电脑，该系列将 AMD Ryzen 7 5700X CPU 与一个翻新的 16GB DDR4-3200 内存模块搭配使用。" data-title="Memory shortage pushes brand-new gaming PCs to ship with used RAM" data-date="12-20 00:20" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-20 00:20</span>
          <span class="news-item-title">内存短缺导致全新游戏电脑配备二手内存条</span>
          <span class="news-item-title-en">Memory shortage pushes brand-new gaming PCs to ship with used RAM</span>
          <span class="news-value-point">💡 Unitcom 推出了 Memory Re 系列游戏电脑，该系列将 AMD Ryzen 7 5700X CPU 与一个翻新的 16GB DDR4…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/044/633.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 20 日消息，Epic 今日送出的游戏是《1000xRESIST》，限免截至 12 月 21 日 0:00。领取链接：《1000xRESIST》IT之家附《1000xRESIST》游戏简介：《1000xRESIST》是一款扣人心弦的科幻冒险游戏。故事发生的年代不详；一场由外星入侵引发的疫病，将人类困在了地下。你名为“观察者”（Watcher），始终尽职尽责地侍奉着“全母”（ALLMOTHER）—— 直到某一天，你发现了一个足以颠覆一切的惊人秘密。" data-title="Epic 喜加一：《1000xRESIST》游戏免费领取" data-date="12-20 00:05" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-20 00:05</span>
          <span class="news-item-title">Epic 喜加一：《1000xRESIST》游戏免费领取</span>
          <span class="news-value-point">💡 IT之家 12 月 20 日消息，Epic 今日送出的游戏是《1000xRESIST》，限免截至 12 月 21 日 0:00</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/518009.html" target="_blank" rel="noopener" data-cat="keji" data-summary="没拍到的东西，也能被AI猜出来了！" data-title="绷，GPT-6.3 Astra学会汽修了，听声就能修。。。" data-date="12-19 23:56" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-19 23:56</span>
          <span class="news-item-title">绷，GPT-6.3 Astra学会汽修了，听声就能修。。。</span>
          <span class="news-value-point">💡 没拍到的东西，也能被AI猜出来了</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/nvidias-new-rules-force-ai-clouds-to-track-who-really-rents-their-ai-gpus-move-targets-chinese-remote-access-risks-shipment-delays" target="_blank" rel="noopener" data-cat="keji" data-summary="Nvidia 将其硬件未经授权访问的责任转嫁给云服务提供商。" data-title="Nvidia’s new rules force AI clouds to track who really rents their AI GPUs" data-date="12-19 23:50" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-19 23:50</span>
          <span class="news-item-title">英伟达的新规迫使人工智能云跟踪谁才是其人工智能GPU的真正租用者</span>
          <span class="news-item-title-en">Nvidia’s new rules force AI clouds to track who really rents their AI GPUs</span>
          <span class="news-value-point">💡 Nvidia 将其硬件未经授权访问的责任转嫁给云服务提供商</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/044/632.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="12 月 19 日消息，万万没想到，程序员还没来得及转行学汽修，AI 已经先学会了。爽玩 GPT-6.3 Astra 的过程中，有海外网友把一段汽车异响录音扔给了它。仅凭汽车发出的异响，GPT-6.3 Astra 就判断出故障源于外侧等速万向节磨损。完事儿 GPT-6.3 Astra 还手搓了一个交互式 3D 模型，把零件怎么坏的、为什么会发出这种声音，都给演示了一遍。这位网友一共拿 6 个汽车故障案例考了考 Astra，结果 5 个一次答对，唯一没答对的那个，正确答案也出现在了第二候选项里。笑死，硅谷的 AI 人才争夺战，怎么还打到汽修城去了？？？随着越来越多网友加入测试，玩法就像线面繁殖一样发展得逐渐离谱起来。还有网友让 GPT-6.3 Astra 手搓了一个去马赛克工具，尝试还原肉眼已" data-title="OpenAI GPT-6.3 Astra 学会汽修了，听声就能修" data-date="12-19 23:40" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-19 23:40</span>
          <span class="news-item-title">OpenAI GPT-6.3 Astra 学会汽修了，听声就能修</span>
          <span class="news-value-point">💡 12 月 19 日消息，万万没想到，程序员还没来得及转行学汽修，AI 已经先学会了</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/semiconductors/teslas-r-and-d-terafab-chip-fab-cost-jumps-167-percent-to-usd8-billion-in-under-eight-months-massive-2-million-square-foot-fab-is-larger-than-americas-largest-chip-research-complex" target="_blank" rel="noopener" data-cat="keji" data-summary="据报道，特斯拉的半导体研发设施将比奥尔巴尼纳米技术研发园区更大，预计耗资80亿美元。" data-title="Tesla’s R&amp;D Terafab chip fab cost jumps 167% to $8 billion in under eight months" data-date="12-19 23:20" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-19 23:20</span>
          <span class="news-item-title">特斯拉的研发Terafab芯片制造厂的成本在不到八个月的时间里飙升了167%，达到80亿美元</span>
          <span class="news-item-title-en">Tesla’s R&D Terafab chip fab cost jumps 167% to $8 billion in under eight months</span>
          <span class="news-value-point">💡 据报道，特斯拉的半导体研发设施将比奥尔巴尼纳米技术研发园区更大，预计耗资80亿美元</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/044/628.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 19 日消息，神舟电脑京东自营店新上架了一款搭载英特尔酷睿 i7-13650HX 处理器 + RTX 5070Ti 显卡的战神 T10 游戏本，定价为 10999 元。京东神舟（HASEE）战神 T10 16 英寸游戏本笔记本电脑 (i7-13650HX RTX 5070Ti 16G 1TB 180HZ)10999 元直达链接英特尔酷睿 i7-13650HX 处理器采用 intel 7 制程，为 14 核心 20 线程设计（6 个性能核 + 8 个能效核），最大睿频频率 4.9GHz，配备 24MB L3 高速缓存，性能释放约 120W。该机配备 NVIDIA GeForce RTX 5070Ti Laptop 12GB 独立显卡，拥有 140W 性能释放，GPU AI" data-title="神舟战神 T10 游戏本新增 i7-13650HX + RTX 5070Ti 配置：16GB 内存 +1TB SSD，首发 10999 元" data-date="12-19 23:19" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-19 23:19</span>
          <span class="news-item-title">神舟战神 T10 游戏本新增 i7-13650HX + RTX 5070Ti 配置：16GB 内存 +1TB SSD，首发 10999 元</span>
          <span class="news-value-point">💡 IT之家 12 月 19 日消息，神舟电脑京东自营店新上架了一款搭载英特尔酷睿 i7-13650HX 处理器 + RTX 5070Ti 显卡的战…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/podcast/1059120/ai-backlash-2026-anthropic-openai-jensen-huang-nvidia-year-end-review" target="_blank" rel="noopener" data-cat="keji" data-summary="今天，The Verge高级人工智能记者Hayden Field将再次与我们一起进行年终人工智能回顾，我们将深入探讨大家对人工智能的疑问，以及我们如何报道人工智能。我们有很多内容要谈。今年，人工智能从聊天机器人发展到智能体，模型也经历了冲击。" data-title="The year AI got better, and the backlash got worse" data-date="12-19 23:00" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-19 23:00</span>
          <span class="news-item-title">人工智能进步的一年，反弹也更加剧烈的一年</span>
          <span class="news-item-title-en">The year AI got better, and the backlash got worse</span>
          <span class="news-value-point">💡 今天，The Verge高级人工智能记者Hayden Field将再次与我们一起进行年终人工智能回顾，我们将深入探讨大家对人工智能的疑问，以及我…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/pc-cases/gaming-pc-stuffed-inside-an-outdoor-air-conditioning-unit-runs-30c-cooler-on-the-rtx-3080-gpu-intel-core-i9-14900k-cpu-temps-drop-to-20c" target="_blank" rel="noopener" data-cat="keji" data-summary="TrashBench将一台旧空调室外机的内部掏空，然后在里面装入了一颗英特尔酷睿i9-14900K处理器和一块RTX 3080显卡。" data-title="Gaming PC stuffed inside an outdoor air conditioning unit runs 30C cooler on the RTX 3080 GPU" data-date="12-19 22:50" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-19 22:50</span>
          <span class="news-item-title">将游戏电脑塞进室外空调机中，RTX 3080 GPU 的运行温度降低了 30 摄氏度</span>
          <span class="news-item-title-en">Gaming PC stuffed inside an outdoor air conditioning unit runs 30C cooler on the RTX 3080 GPU</span>
          <span class="news-value-point">💡 TrashBench将一台旧空调室外机的内部掏空，然后在里面装入了一颗英特尔酷睿i9-14900K处理器和一块RTX 3080显卡</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13625687/xxxx-premier-league-hits-and-misses" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Gakpo shows why Spurs wanted him; Donnarumma proves a problem for Man City" data-title="Gakpo shows why Spurs wanted him; Donnarumma proves a problem for Man City" data-date="12-20 04:20" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-20 04:20</span>
          <span class="news-item-title">Gakpo shows why Spurs wanted him; Donnarumma proves a problem for Man City</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/videos/cx8dvllr906vo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Cody Gakpo&#39;s double gives Liverpool a 2-1 win over Tottenham in a tightly contested fixture, to move third in the Premier League." data-title="Gakpo nets twice as Liverpool beat Spurs to keep pressure on top two" data-date="12-20 04:17" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-20 04:17</span>
          <span class="news-item-title">Gakpo nets twice as Liverpool beat Spurs to keep pressure on top two</span>
          <span class="news-value-point">💡 Cody Gakpo's double gives Liverpool a 2-1 win over Tottenham in a tightl…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13625933/roberto-de-zerbi-demands-answers-over-spurs-penalty-decision-we-will-wait-for-the-excuse" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="James Maddison and Roberto De Zerbi were left frustrated by the decision not to award Tottenham a penalty moments before Liverpool scored their late winner in a 2-1 victory at Anfield." data-title="De Zerbi: &#39;We will wait for the excuse&#39; after Spurs denied penalty" data-date="12-20 04:09" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-20 04:09</span>
          <span class="news-item-title">De Zerbi: 'We will wait for the excuse' after Spurs denied penalty</span>
          <span class="news-value-point">💡 James Maddison and Roberto De Zerbi were left frustrated by the decision…</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/videos/cmy8611vnp78o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Substitute Tatsuhiro Sakamoto&#39;s 89th-minute equaliser earns Coventry City a 1-1 away draw at Bournemouth, as Marco Rose&#39;s side go six games without a win in all competitions." data-title="Coventry earn late point to extend Bournemouth&#39;s winless run" data-date="12-20 04:00" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-20 04:00</span>
          <span class="news-item-title">Coventry earn late point to extend Bournemouth's winless run</span>
          <span class="news-value-point">💡 Substitute Tatsuhiro Sakamoto's 89th-minute equaliser earns Coventry Cit…</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/videos/cw7v2vjddpv5o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Harvey Barnes scores twice as Newcastle United come from behind to beat 10-man Brentford 4-1 at the Gtech Community Stadium in the Premier League." data-title="Barnes scores twice as Newcastle come back to thrash Brentford" data-date="12-20 04:00" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-20 04:00</span>
          <span class="news-item-title">Barnes scores twice as Newcastle come back to thrash Brentford</span>
          <span class="news-value-point">💡 Harvey Barnes scores twice as Newcastle United come from behind to beat …</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/videos/cmq5v990lle9o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Dominic Calvert-Lewin scores twice as Leeds United beat 10-man Fulham 3-0 at Elland Road, to move up to fifth in the Premier League table." data-title="Calvert-Lewin at the double as Leeds see off 10-man Fulham" data-date="12-20 04:00" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-20 04:00</span>
          <span class="news-item-title">Calvert-Lewin at the double as Leeds see off 10-man Fulham</span>
          <span class="news-value-point">💡 Dominic Calvert-Lewin scores twice as Leeds United beat 10-man Fulham 3-…</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/videos/ck868ee7wx5no?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Erling Haaland scores either side of half-time to give Manchester City just their second win in the Premier League in two months, with a 2-1 victory over Hull City at the Etihad to move to within three points of champions Arsenal at the top of the table." data-title="Haaland scores twice as Man City beat Hull to keep pressure on Arsenal" data-date="12-20 04:00" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-20 04:00</span>
          <span class="news-item-title">Haaland scores twice as Man City beat Hull to keep pressure on Arsenal</span>
          <span class="news-value-point">💡 Erling Haaland scores either side of half-time to give Manchester City j…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/watch/video/13625914/liverpool-2-1-tottenham-hotspur-premier-league-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="FREE TO WATCH: Highlights from the Premier League match between Liverpool and Tottenham Hotspur." data-title="Gakpo double sees Liverpool jump to third in PL table" data-date="12-20 03:39" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-20 03:39</span>
          <span class="news-item-title">Gakpo double sees Liverpool jump to third in PL table</span>
          <span class="news-value-point">💡 FREE TO WATCH: Highlights from the Premier League match between Liverpoo…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025499/man-city-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Man City latest: &#39;Donnarumma problem looms over Maresca&#39;" data-title="Man City latest: &#39;Donnarumma problem looms over Maresca&#39;" data-date="12-20 03:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-20 03:30</span>
          <span class="news-item-title">Man City latest: 'Donnarumma problem looms over Maresca'</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/liverpool-vs-tottenham-hotspur/report/559600" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Cody Gakpo&#39;s double ensured Liverpool moved up to third in the Premier League after a 2-1 victory over Tottenham at Anfield." data-title="Gakpo hits double to haunt Spurs again as Liverpool go third" data-date="12-20 03:25" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-20 03:25</span>
          <span class="news-item-title">Gakpo hits double to haunt Spurs again as Liverpool go third</span>
          <span class="news-value-point">💡 Cody Gakpo's double ensured Liverpool moved up to third in the Premier L…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13625888/man-city-2-1-hull-enzo-maresca-says-he-was-shaking-after-gianluigi-donnarumma-error" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Enzo Maresca admits he was &quot;shaking&quot; after Gianluigi Donnarumma&#39;s late error gifted Hull City a goal to tee up a nervy finish in the narrow 2-1 win at the Etihad Stadium." data-title="Maresca admits he was &#39;shaking&#39; after Donnarumma error" data-date="12-20 02:34" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-20 02:34</span>
          <span class="news-item-title">Maresca admits he was 'shaking' after Donnarumma error</span>
          <span class="news-value-point">💡 Enzo Maresca admits he was "shaking" after Gianluigi Donnarumma's late e…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/st-mirren-vs-falkirk/report/558446" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Falkirk substitutes Ross MacIver and Ethan Laidlaw struck to secure manager John McGlynn a thrilling comeback 2-2 draw at St Mirren on his 65th birthday." data-title="Falkirk comeback earns draw at St Mirren" data-date="12-20 01:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-20 01:00</span>
          <span class="news-item-title">Falkirk comeback earns draw at St Mirren</span>
          <span class="news-value-point">💡 Falkirk substitutes Ross MacIver and Ethan Laidlaw struck to secure mana…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/manchester-city-vs-hull-city/report/559601" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Erling Haaland scored to help Manchester City beat Hull City 2-1 at the Etihad Stadium despite a nervy finale thanks to Gianluigi Donnarumma’s awful error." data-title="Haaland sees off Hull despite scare after Donnarumma error" data-date="12-20 01:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-20 01:00</span>
          <span class="news-item-title">Haaland sees off Hull despite scare after Donnarumma error</span>
          <span class="news-value-point">💡 Erling Haaland scored to help Manchester City beat Hull City 2-1 at the …</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/bournemouth-vs-coventry-city/report/559595" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="坂本达裕的晚期头球攻门为考文垂城队在伯恩茅斯队艰难地以 1-1 战平，而马尔科·罗斯的球队则延续了五场不胜的势头。" data-title="Sakamoto&#39;s late header earns Coventry crucial point at Bournemouth" data-date="12-20 01:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-20 01:00</span>
          <span class="news-item-title">坂本最后一刻的头球为考文垂在伯恩茅斯赢得关键一分</span>
          <span class="news-item-title-en">Sakamoto's late header earns Coventry crucial point at Bournemouth</span>
          <span class="news-value-point">💡 坂本达裕的晚期头球攻门为考文垂城队在伯恩茅斯队艰难地以 1-1 战平，而马尔科·罗斯的球队则延续了五场不胜的势头</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/liverpool-vs-tottenham-hotspur/live/559600" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Liverpool vs Tottenham: Szoboszlai at RB, Fernandes starts LIVE!" data-title="Liverpool vs Tottenham: Szoboszlai at RB, Fernandes starts LIVE!" data-date="12-19 23:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-19 23:30</span>
          <span class="news-item-title">利物浦对阵托特纳姆热刺：索博斯洛伊出任右后卫，费尔南德斯首发，正在直播！</span>
          <span class="news-item-title-en">Liverpool vs Tottenham: Szoboszlai at RB, Fernandes starts LIVE!</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.ithome.com/1/044/721.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 20 日消息，三体宇宙（上海）文化发展有限公司官方微博今日放出了《三体短篇集：平行之境》世界观 PV。本片已定档 12 月 23 日 11:00 在B站独播。据介绍，这是B站时隔四年再次启动《三体》IP 的动画化改编，由哔哩哔哩国创、三体宇宙 TBU 联合出品，万维猫动画、三体宇宙、超速心率、煤球影视、原力数字科技共同制作。该短篇集由六个独立成章的动画短片组成，并非对原著主线的直接复述，而是围绕冬眠、思想钢印、黑暗森林等《三体》经典设定展开衍生叙事，将镜头对准三体危机下的普通个体。六个短片在主题和视觉风格上各不相同，涵盖三维写实、风格化卡通等多种方向。据豆瓣页面，各集片名分别为《一天》《最后的瓦良格人》《火鸡科学家》《猎手》《给魏莱的一封信》《弥望塔》。思想钢印（IT之家" data-title="B站《三体短篇集：平行之境》世界观 PV 上线，定档 12 月 23 日开播" data-date="12-20 15:00" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-20 15:00</span>
          <span class="news-item-title">B站《三体短篇集：平行之境》世界观 PV 上线，定档 12 月 23 日开播</span>
          <span class="news-value-point">💡 IT之家 12 月 20 日消息，三体宇宙（上海）文化发展有限公司官方微博今日放出了《三体短篇集：平行之境》世界观 PV</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/darts/news/12040/13623746/beau-greaves-is-set-to-take-on-gabriel-clemens-in-the-second-round-of-the-world-darts-championship-at-alexandra-palace" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Beau Greaves will take on Gabriel Clemens in the second round of the World Darts Championship at Alexandra Palace with more history on the line." data-title="Greaves set for Clemens clash with more history on line" data-date="12-20 15:00" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-20 15:00</span>
          <span class="news-item-title">Greaves set for Clemens clash with more history on line</span>
          <span class="news-value-point">💡 Beau Greaves will take on Gabriel Clemens in the second round of the Wor…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/044/714.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 20 日消息，据央视新闻今日报道，近日，有知情人士向总台反映，多家热门“日韩代购”女装网店宣称“日韩直邮”的商品，实际是从山东青岛打包发出的。记者探访发货仓发现，一家标注“韩国直邮店铺”的女装网店，货物以国际件单号开头，显示从韩国寄出，实际却在青岛服装仓发出。有的衣服当天下午还在青岛仓库，当晚 9 点竟显示“首尔业务员已揽收”；有的包裹 7 日下午打印面单，但仔细查看发现，物流显示包裹 6 日上午在韩国首尔揽收、7 日早上清关…… 一件商品从没离开过青岛仓库，却走完了韩国揽收、货机飞抵、口岸清关的全套流程。记者在不同社交平台通过搜索“物流定制”等关键词，以网店店主身份联系上了三位自称可以定制“海外物流轨迹”的操作人员，一单操作花费在 5 元到 20 元不等。该操作人员表示" data-title="央视曝光虚假“海外直邮”乱象：宣称日韩直邮实际从青岛发货，中通回应全面自查自纠" data-date="12-20 14:41" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-20 14:41</span>
          <span class="news-item-title">央视曝光虚假“海外直邮”乱象：宣称日韩直邮实际从青岛发货，中通回应全面自查自纠</span>
          <span class="news-value-point">💡 IT之家 12 月 20 日消息，据央视新闻今日报道，近日，有知情人士向总台反映，多家热门“日韩代购”女装网店宣称“日韩直邮”的商品，实际是从山…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-20/10751949.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="记者从上海市交通管理部门获悉，今天(12月20日)，新修订的《上海市出租汽车条例》正式施行，标志着上海对传统巡游出租车和新兴的网约出租车开启一体化法治化管理。" data-title="新版《上海市出租汽车条例》正式实施 出租车、网约车一体化监管" data-date="12-20 14:38" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-20 14:38</span>
          <span class="news-item-title">新版《上海市出租汽车条例》正式实施 出租车、网约车一体化监管</span>
          <span class="news-value-point">💡 记者从上海市交通管理部门获悉，今天(12月20日)，新修订的《上海市出租汽车条例》正式施行，标志着上海对传统巡游出租车和新兴的网约出租车开启一体…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-20/10751944.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="目前，甘肃会宁5.8级地震的受灾群众安置工作正在加紧进行。当地已对地震烈度8度的区域完成应急评估10643户，7度区完成约1500户。" data-title="会宁受灾群众安置工作加紧进行 完成应急评估12000多户" data-date="12-20 14:04" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-20 14:04</span>
          <span class="news-item-title">会宁受灾群众安置工作加紧进行 完成应急评估12000多户</span>
          <span class="news-value-point">💡 目前，甘肃会宁5.8级地震的受灾群众安置工作正在加紧进行</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-20/10751941.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="针对近期广西柳州、桂林、贺州、河池等地出现的低温雨雪冰冻天气过程，12月18日，广西壮族自治区应急管理厅联合广西壮族自治区粮食和物资储备局，紧急向上述四市调拨广西壮族自治区本级御寒物资1.44万件，全力支撑各地做好救灾应急准备工作。" data-title="广西调拨1.44万件御寒物资 支撑做好救灾应急准备工作" data-date="12-20 14:02" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-20 14:02</span>
          <span class="news-item-title">广西调拨1.44万件御寒物资 支撑做好救灾应急准备工作</span>
          <span class="news-value-point">💡 针对近期广西柳州、桂林、贺州、河池等地出现的低温雨雪冰冻天气过程，12月18日，广西壮族自治区应急管理厅联合广西壮族自治区粮食和物资储备局，紧急…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-20/10751938.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新社南昌12月20日电 (记者 姜涛)受近期连续雨雪天气及入湖流量增加影响，中国最大淡水湖鄱阳湖水位快速上涨，再次站上12米枯水位线。" data-title="两周时间上涨近3米  鄱阳湖水位重回12米" data-date="12-20 13:58" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-20 13:58</span>
          <span class="news-item-title">两周时间上涨近3米  鄱阳湖水位重回12米</span>
          <span class="news-value-point">💡 中新社南昌12月20日电 (记者 姜涛)受近期连续雨雪天气及入湖流量增加影响，中国最大淡水湖鄱阳湖水位快速上涨，再次站上12米枯水位线</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-20/10751933.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网北京12月20日电 (记者 孙自法)通过搭载全链条自主研发的空地互联系统，中国东方航空12月19日执飞上海—澳门航线的国产大型客机C919首次实现并提供空中上网服务。" data-title="搭载全链条自主研发空地互联系统 中国大型客机C919实现空中上网" data-date="12-20 13:25" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-20 13:25</span>
          <span class="news-item-title">搭载全链条自主研发空地互联系统 中国大型客机C919实现空中上网</span>
          <span class="news-value-point">💡 中新网北京12月20日电 (记者 孙自法)通过搭载全链条自主研发的空地互联系统，中国东方航空12月19日执飞上海—澳门航线的国产大型客机C919…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-20/10751920.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网杭州12月20日电 夜幕低垂，西湖文化广场灯火渐次亮起。浙江省文化馆四楼琴房走廊里，错落的琴声此起彼伏——有初学者磕磕绊绊的练习曲，有行云流水的古典乐章，也有耳熟能详的流行旋律。自2024年3月开放以来，这里的“艺术自习室”越来越受欢迎，不仅盘活了场馆闲置资源，更成为城市公共文化服务的一张暖心名片。" data-title="浙江645个艺术自习室，为普通人留一盏灯" data-date="12-20 13:01" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-20 13:01</span>
          <span class="news-item-title">浙江645个艺术自习室，为普通人留一盏灯</span>
          <span class="news-value-point">💡 中新网杭州12月20日电 夜幕低垂，西湖文化广场灯火渐次亮起</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-20/10751916.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网重庆12月20日电 (张旭)据云阳县交通运输委员会消息，12月20日，重庆江龙高速建成通车，将于当天24时起向社会车辆开放通行。" data-title="重庆江龙高速建成通车 加密三峡库区高速路网" data-date="12-20 12:49" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-20 12:49</span>
          <span class="news-item-title">重庆江龙高速建成通车 加密三峡库区高速路网</span>
          <span class="news-value-point">💡 中新网重庆12月20日电 (张旭)据云阳县交通运输委员会消息，12月20日，重庆江龙高速建成通车，将于当天24时起向社会车辆开放通行</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/c64gngz5l0d3o/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zonghe" data-summary="首映礼取消的原因据报可能与电影服装设计师近日的一次访问有关。这设计师曾说，男主角在片中的一套服装以达赖喇嘛为设计灵感。中国发行方强调，有关言论不代表片方立场，电影本身亦不涉及现实政治议题。" data-title="电影《沙丘3》中国首映礼取消" data-date="12-20 12:22" data-source="BBC">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-20 12:22</span>
          <span class="news-item-title">电影《沙丘3》中国首映礼取消</span>
          <span class="news-value-point">💡 首映礼取消的原因据报可能与电影服装设计师近日的一次访问有关</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/19/us/politics/supreme-court-memo-dobbs-leak-doj.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="法院的担忧如此之大，以至于迫使检察官限制提问，并聘请了自己的外部律师。" data-title="Supreme Court Memo on Dobbs Leak Inquiry Shows Battle With Justice Dept." data-date="12-20 12:07" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-20 12:07</span>
          <span class="news-item-title">最高法院关于多布斯案泄密调查的备忘录显示其与司法部的争执</span>
          <span class="news-item-title-en">Supreme Court Memo on Dobbs Leak Inquiry Shows Battle With Justice Dept.</span>
          <span class="news-value-point">💡 法院的担忧如此之大，以至于迫使检察官限制提问，并聘请了自己的外部律师</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cklyey56xq86o/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zonghe" data-summary="从护照号码到医疗资讯，预订假期可能令我们生活中一些出乎意料的私密资料面临外泄风险。随着网络攻击日益频繁，专家解释如何降低风险。" data-title="预订假期时你的个人资料有多安全？我们请教了专家" data-date="12-20 11:24" data-source="BBC">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-20 11:24</span>
          <span class="news-item-title">预订假期时你的个人资料有多安全？我们请教了专家</span>
          <span class="news-value-point">💡 从护照号码到医疗资讯，预订假期可能令我们生活中一些出乎意料的私密资料面临外泄风险</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cr4gngd440vlo/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zonghe" data-summary="这两家零售巨头正投入数十亿美元，以加快送货速度。到底谁胜谁负？" data-title="亚马逊对决沃尔玛：一场送货速度的竞赛" data-date="12-20 10:01" data-source="BBC">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-20 10:01</span>
          <span class="news-item-title">亚马逊对决沃尔玛：一场送货速度的竞赛</span>
          <span class="news-value-point">💡 这两家零售巨头正投入数十亿美元，以加快送货速度</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/19/us/politics/stephen-katie-miller-trump.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="“Probably 60 percent of D.C. affirmatively hates us,’’ said Attorney General Todd Blanche, explaining why the Millers’ military base home has become a Trump green zone and social hub." data-title="Stephen and Katie Miller Host the Trump Elite Behind the Gates" data-date="12-20 08:45" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-20 08:45</span>
          <span class="news-item-title">Stephen and Katie Miller Host the Trump Elite Behind the Gates</span>
          <span class="news-value-point">💡 “Probably 60 percent of D.C. affirmatively hates us,’’ said Attorney Gen…</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🌍</span>
      <span class="news-category-title">西方媒体视角 (外媒看中国 · 奇葩言论集锦)</span>
      <span class="news-category-count">1 条</span>
    </div>
        <a class="news-item" href="https://www.ithome.com/1/044/720.htm" target="_blank" rel="noopener" data-cat="meimei" data-summary="IT之家 12 月 20 日消息，据澎湃新闻报道，12 月 20 日，蔚来创始人、董事长、CEO 李斌在 NIO Day 2026 会后媒体沟通会上表示，3 年内，30 万元级别轿车市场的主要形态一定会变成智能电动旅行车。李斌提到，BBA（奔驰、宝马、奥迪）在大型 SUV 市场中已经失去定价权，燃油车占主流的趋势已经被逆转；而在高端轿车市场上，BBA 依旧占据牢固地位，当前中国 30 万元级别轿车市场的纯电渗透率大约只有两成，这个市场依旧是 BBA 的天下。在李斌看来，旅行车是轿车市场中最有希望挑战 BBA 市场地位的品类。他表示，“智能电动旅行车在空间、续航、驾驶操控方面达成了一个最优解，一定会成为一个主力产品形态。我们对 ET5T 的交付量很有信心。”李斌判断，“3 年内，30 万元级别" data-title="蔚来李斌：旅行车是轿车市场中最有希望挑战 BBA 市场地位的品类" data-date="12-20 14:55" data-source="IT之家">
          <span class="news-cat-tag cat-meimei">🌍 外媒视角</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-20 14:55</span>
          <span class="news-item-title">蔚来李斌：旅行车是轿车市场中最有希望挑战 BBA 市场地位的品类</span>
          <span class="news-value-point">💡 IT之家 12 月 20 日消息，据澎湃新闻报道，12 月 20 日，蔚来创始人、董事长、CEO 李斌在 NIO Day 2026 会后媒体沟通…</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-20 15:15（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
