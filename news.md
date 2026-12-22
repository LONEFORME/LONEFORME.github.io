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
      <span>2026-12-22 16:06 抓取更新</span>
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
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×19 · 天空体育×14</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.chinanews.com.cn/gn/2026/12-22/10752931.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京12月22日电 (记者 郭超凯 曾玥)中国外交部发言人郭嘉昆22日主持例行记者会。" data-title="中国—中亚外长第七次会晤成功举行 外交部：各方就如何开好第三届中国—中亚峰会达成广泛共识" data-date="12-22 15:55" data-source="中国新闻网">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
        <span class="hero-featured-date">🕒 12-22 15:55</span>
      </div>
      <h2 class="hero-featured-title">中国—中亚外长第七次会晤成功举行 外交部：各方就如何开好第三届中国—中亚峰会达成广泛共识</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.ithome.com/1/045/760.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 22 日消息，Epic Games 首席运营官丹尼尔 · 沃格尔（Daniel Vogel）昨日（12 月 21 日）在 X 平台发布推文，调用 OpenAI 的 GPT-Ada 模型，在一个周末内搭建生成虚拟马尔代夫城市。IT之家附上相关视频如下：该项目基于虚幻引擎 5.9 打造，并集成了 MetaHuman，演示场景包含超过 11,000 座建筑、88.1 万个实例化对象，街头还有行人走动和车辆行驶。在体积方面，除角色外，场景中所有网格、贴图和材质都以代码形式存储，在加载时才实时生成，连同天空盒在内仅占约 24.36MB。他表示，项目从周五开始，目的是测试环境美术“一切皆代码”的理念能走多远。结果超出他的预期，在拿到模型访问权限数周后，仍摸不清其能力边界，目前最大的限" data-title="24.36MB 装下一座城：Epic 高管用 GPT-Ada 打造“马尔代夫”，88 万个物体、1.1 万栋大楼" data-date="12-22 16:00" data-source="IT之家">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-cn">🇨🇳 IT之家</span>
      </div>
      <p class="hero-sub-title">24.36MB 装下一座城：Epic 高管用 GPT-Ada 打造“马尔代夫”，88 万个物体、1.1 万栋大楼</p>
    </a>
    <a class="hero-sub-card" href="https://www.bbc.co.uk/sport/football/videos/cxj05vve9lr1o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Alysson scores twice as 10-man Aston Villa extend their unbeaten run to 12 Premier League games with victory over Chelsea in a dramatic match at Stamford Bridge." data-title="Alysson double helps 10-man Villa beat Chelsea to extend unbeaten run" data-date="12-22 06:52" data-source="BBC">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-bbc">🇬🇧 BBC</span>
      </div>
      <p class="hero-sub-title">Alysson double helps 10-man Villa beat Chelsea to extend unbeaten run</p>
    </a>
    <a class="hero-sub-card" href="https://www.ithome.com/1/045/759.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 22 日消息，库洛游戏今天宣布，《鸣潮》4.0 版本“归于暮乡的旧痂”已正式开启。IT之家注意到，本次更新优化了移动端着色器编译，新下载移动端游戏客户端后，将会在进入游戏标题界面进行资源下载的同时，同步进行编译流程，大幅减少后续进行编译流程的等待时间。更新移动端游戏客户端后，将会在进入游戏标题界面进行资源下载，以及合成补丁的同时，同步进行编译流程。同时，本次更新让苹果 iPhone 18 Pro 系列机型支持插帧，开启后游戏的最高运行帧数将提升至 120 帧。本次更新还适配了 iPhone Duo 机型，并将编队界面默认开启【3D】编队显示，玩家也可手动切换至【2D】编队显示。此外，本次更新在主机端、Mac 端的客户端应用了资源压缩技术，在客户端安装完成后存储空间占用将获" data-title="库洛游戏《鸣潮》4.0 版本适配苹果 iPhone Duo 机型、iPhone 18 Pro 系列支持 120 帧插帧" data-date="12-22 16:00" data-source="IT之家">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-cn">🇨🇳 IT之家</span>
      </div>
      <p class="hero-sub-title">库洛游戏《鸣潮》4.0 版本适配苹果 iPhone Duo 机型、iPhone 18 Pro 系列支持 120 帧插帧</p>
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
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-22/10752931.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京12月22日电 (记者 郭超凯 曾玥)中国外交部发言人郭嘉昆22日主持例行记者会。" data-title="中国—中亚外长第七次会晤成功举行 外交部：各方就如何开好第三届中国—中亚峰会达成广泛共识" data-date="12-22 15:55" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-22 15:55</span>
          <span class="news-item-title">中国—中亚外长第七次会晤成功举行 外交部：各方就如何开好第三届中国—中亚峰会达成广泛共识</span>
          <span class="news-value-point">💡 中新网北京12月22日电 (记者 郭超凯 曾玥)中国外交部发言人郭嘉昆22日主持例行记者会</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-22/10752903.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="提高文化原创能力 构筑起新时代的文艺高峰(深入学习贯彻习近平新时代中国特色社会主义思想·《习近平谈治国理政》第一至五卷通读)" data-title="提高文化原创能力 构筑起新时代的文艺高峰" data-date="12-22 15:42" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-22 15:42</span>
          <span class="news-item-title">提高文化原创能力 构筑起新时代的文艺高峰</span>
          <span class="news-value-point">💡 提高文化原创能力 构筑起新时代的文艺高峰(深入学习贯彻习近平新时代中国特色社会主义思想·《习近平谈治国理政》第一至五卷通读)</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-22/10752916.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京12月22日电 (记者 郭超凯 曾玥)中国外交部发言人郭嘉昆22日主持例行记者会。" data-title="厄瓜多尔因厄尔尼诺现象相关灾害致严重人员伤亡和财产损失 中方：已提供资金和物资援助" data-date="12-22 15:41" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-22 15:41</span>
          <span class="news-item-title">厄瓜多尔因厄尔尼诺现象相关灾害致严重人员伤亡和财产损失 中方：已提供资金和物资援助</span>
          <span class="news-value-point">💡 中新网北京12月22日电 (记者 郭超凯 曾玥)中国外交部发言人郭嘉昆22日主持例行记者会</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-22/10752913.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京12月22日电 (记者 郭超凯)中国外交部发言人郭嘉昆22日主持例行记者会。" data-title="外交部：王毅外长已向韩国新任外长任雄淳致电祝贺" data-date="12-22 15:36" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-22 15:36</span>
          <span class="news-item-title">外交部：王毅外长已向韩国新任外长任雄淳致电祝贺</span>
          <span class="news-value-point">💡 中新网北京12月22日电 (记者 郭超凯)中国外交部发言人郭嘉昆22日主持例行记者会</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-22/10752910.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京12月22日电 (记者 郭超凯 曾玥)中国外交部发言人郭嘉昆22日主持例行记者会。" data-title="中方：坚决反对美方借国家安全问题无端指责中国和中国共产党" data-date="12-22 15:30" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-22 15:30</span>
          <span class="news-item-title">中方：坚决反对美方借国家安全问题无端指责中国和中国共产党</span>
          <span class="news-value-point">💡 中新网北京12月22日电 (记者 郭超凯 曾玥)中国外交部发言人郭嘉昆22日主持例行记者会</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-22/10752880.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月22日电 据《印度快报》21日报道，印度马哈拉施特拉银行近日遭到网络攻击，黑客利用银行内部支付验证系统漏洞实施批量转账，涉案金额据称超过9.25亿卢比。目前，约1.75亿卢比已被冻结或追回。" data-title="印度银行遭网络攻击 涉案金额超9亿卢比" data-date="12-22 14:23" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-22 14:23</span>
          <span class="news-item-title">印度银行遭网络攻击 涉案金额超9亿卢比</span>
          <span class="news-value-point">💡 中新网12月22日电 据《印度快报》21日报道，印度马哈拉施特拉银行近日遭到网络攻击，黑客利用银行内部支付验证系统漏洞实施批量转账，涉案金额据称…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-22/10752849.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月22日电 综合外媒报道，当地时间12月21日，美国总统特朗普在佛罗里达州的一场活动上开玩笑称，他打算以后不用特勤局专车，改坐美国网约车优步(Uber)。" data-title="特朗普笑称“用优步代替特勤局专车” 优步CEO幽默回应" data-date="12-22 13:39" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-22 13:39</span>
          <span class="news-item-title">特朗普笑称“用优步代替特勤局专车” 优步CEO幽默回应</span>
          <span class="news-value-point">💡 中新网12月22日电 综合外媒报道，当地时间12月21日，美国总统特朗普在佛罗里达州的一场活动上开玩笑称，他打算以后不用特勤局专车，改坐美国网约…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-22/10752715.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月22日电 据《以色列时报》《耶路撒冷邮报》等以色列媒体报道，以色列前总理内塔尼亚胡卸任后，新任总理艾森科特及其团队入驻总理办公室时，发现办公室几乎被清空，电脑数据遭清除，涉及外交、安全等领域的文件和报告也不见踪影。" data-title="雪茄味还在，文件全没了！以媒曝内塔尼亚胡卸任后办公室被清空" data-date="12-22 13:01" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-22 13:01</span>
          <span class="news-item-title">雪茄味还在，文件全没了！以媒曝内塔尼亚胡卸任后办公室被清空</span>
          <span class="news-value-point">💡 中新网12月22日电 据《以色列时报》《耶路撒冷邮报》等以色列媒体报道，以色列前总理内塔尼亚胡卸任后，新任总理艾森科特及其团队入驻总理办公室时，…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-22/10752779.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="日本防卫省2027年度预算案近日曝光，预算规模预计超过13万亿日元，创历史新高，较2026年的9万多亿日元大幅增加。" data-title="主播说联播丨日本“再军事化”狂飙突进，必须遏止！" data-date="12-22 11:44" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-22 11:44</span>
          <span class="news-item-title">主播说联播丨日本“再军事化”狂飙突进，必须遏止！</span>
          <span class="news-value-point">💡 日本防卫省2027年度预算案近日曝光，预算规模预计超过13万亿日元，创历史新高，较2026年的9万多亿日元大幅增加</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-22/10752782.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="日本多项最新民调显示，高市内阁的不支持率屡创新高，而支持率已降至组阁以来最低水平。" data-title="闪评丨高市政府不支持率创新高 扩军与民生形成零和博弈" data-date="12-22 11:28" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-22 11:28</span>
          <span class="news-item-title">闪评丨高市政府不支持率创新高 扩军与民生形成零和博弈</span>
          <span class="news-value-point">💡 日本多项最新民调显示，高市内阁的不支持率屡创新高，而支持率已降至组阁以来最低水平</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-22/10752794.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月22日电 综合日媒报道，日本政府近日通过内阁决议确定新版“安保三文件”，提出推动“防卫力变革”，增强持续作战能力。连日来，日本各界持续发声，对此表达强烈担忧和反对。" data-title="日本多方反对新版“安保三文件”：朝危险方向越走越远" data-date="12-22 11:13" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-22 11:13</span>
          <span class="news-item-title">日本多方反对新版“安保三文件”：朝危险方向越走越远</span>
          <span class="news-value-point">💡 中新网12月22日电 综合日媒报道，日本政府近日通过内阁决议确定新版“安保三文件”，提出推动“防卫力变革”，增强持续作战能力</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/21/us/politics/mcentee-trump-vance-rubio-2028.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="In his remarks, the former presidential aide said the war in Iran was a “big, fat mistake.” Later, he and Mr. Trump discussed Vice President JD Vance and Secretary of State Marco Rubio." data-title="President Trump Watched John McEntee’s Speech At Turning Point. Then He Called Him." data-date="12-22 09:26" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-22 09:26</span>
          <span class="news-item-title">President Trump Watched John McEntee’s Speech At Turning Point. Then He Called Him.</span>
          <span class="news-value-point">💡 In his remarks, the former presidential aide said the war in Iran was a …</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/21/us/politics/trump-china-iran-ukraine-world.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="In Iran, Ukraine and now China, President Trump saw 2026 as the year of flexing American power. As he blew past warning signs, his efforts often backfired." data-title="Trump’s Year-End Foreign Policy: Iran Stalemate, Unhappy Allies, China Standoffs" data-date="12-22 07:38" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-22 07:38</span>
          <span class="news-item-title">Trump’s Year-End Foreign Policy: Iran Stalemate, Unhappy Allies, China Standoffs</span>
          <span class="news-value-point">💡 In Iran, Ukraine and now China, President Trump saw 2026 as the year of …</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/21/climate/climate-grants-trump-administration-language.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="数十亿美元的绿色资金仍被冻结。但对于一些公司来说，从特朗普政府那里重新获得资助只是一个贴标签的问题。" data-title="One Way to Get a Climate Grant Back: Call It Something Else" data-date="12-22 04:18" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-22 04:18</span>
          <span class="news-item-title">获得气候资助的一种方法：改个名字</span>
          <span class="news-item-title-en">One Way to Get a Climate Grant Back: Call It Something Else</span>
          <span class="news-value-point">💡 数十亿美元的绿色资金仍被冻结</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/21/us/hegseths-military-religion.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="Defense Secretary Pete Hegseth’s hypermasculine Christian faith has been central to his campaign to revive the military’s “warrior ethos.”" data-title="Hegseth’s War on a ‘Godless’ and ‘Toxic’ Culture Is Upending the Military" data-date="12-22 00:58" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-22 00:58</span>
          <span class="news-item-title">Hegseth’s War on a ‘Godless’ and ‘Toxic’ Culture Is Upending the Military</span>
          <span class="news-value-point">💡 Defense Secretary Pete Hegseth’s hypermasculine Christian faith has been…</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.ithome.com/1/045/760.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 22 日消息，Epic Games 首席运营官丹尼尔 · 沃格尔（Daniel Vogel）昨日（12 月 21 日）在 X 平台发布推文，调用 OpenAI 的 GPT-Ada 模型，在一个周末内搭建生成虚拟马尔代夫城市。IT之家附上相关视频如下：该项目基于虚幻引擎 5.9 打造，并集成了 MetaHuman，演示场景包含超过 11,000 座建筑、88.1 万个实例化对象，街头还有行人走动和车辆行驶。在体积方面，除角色外，场景中所有网格、贴图和材质都以代码形式存储，在加载时才实时生成，连同天空盒在内仅占约 24.36MB。他表示，项目从周五开始，目的是测试环境美术“一切皆代码”的理念能走多远。结果超出他的预期，在拿到模型访问权限数周后，仍摸不清其能力边界，目前最大的限" data-title="24.36MB 装下一座城：Epic 高管用 GPT-Ada 打造“马尔代夫”，88 万个物体、1.1 万栋大楼" data-date="12-22 16:00" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-22 16:00</span>
          <span class="news-item-title">24.36MB 装下一座城：Epic 高管用 GPT-Ada 打造“马尔代夫”，88 万个物体、1.1 万栋大楼</span>
          <span class="news-value-point">💡 IT之家 12 月 22 日消息，Epic Games 首席运营官丹尼尔 · 沃格尔（Daniel Vogel）昨日（12 月 21 日）在 X…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-22/10752927.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="中新网北京12月22日电 (记者 郭超凯)中国外交部发言人郭嘉昆22日主持例行记者会。" data-title="美国商务部将禁止中国公司远程获取人工智能算力 中方回应" data-date="12-22 15:52" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-22 15:52</span>
          <span class="news-item-title">美国商务部将禁止中国公司远程获取人工智能算力 中方回应</span>
          <span class="news-value-point">💡 中新网北京12月22日电 (记者 郭超凯)中国外交部发言人郭嘉昆22日主持例行记者会</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/045/731.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 22 日消息，MINIX 近日推出了 AI 迷你工作站 EU738-AI Ultra。这一型号基于英特尔酷睿 Ultra X7 处理器 358H，配备 3.8&quot; 硬件实时监控显示屏，集成 ARGB 照明。IT之家了解到，EU738-AI Ultra 当前仅有一个市售配置，包括 64GB LPDDR5X-8533 内存、1TB M.2 2280 (PCIe Gen4 ×4) SSD 存储，定价 2,499 美元（IT之家注：现汇率约合 16,773 元人民币）。EU738-AI Ultra 三维 198.7 × 268.2 × 73.8 (mm)，内置三涡轮风扇散热系统，支持 50W / 65W / 80W 三档性能释放调节；预留 1 个 M.2 2280 (PCIe Ge" data-title="MINIX 推出 EU738-AI Ultra 迷你主机，搭载 X7 处理器 358H" data-date="12-22 15:48" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-22 15:48</span>
          <span class="news-item-title">MINIX 推出 EU738-AI Ultra 迷你主机，搭载 X7 处理器 358H</span>
          <span class="news-value-point">💡 IT之家 12 月 22 日消息，MINIX 近日推出了 AI 迷你工作站 EU738-AI Ultra</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/c5vgg3lnp8m2o/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="keji" data-summary="美国国会通过新一轮芯片出口管制法案，进一步限制中国取得美国先进AI芯片及相关制造设备，并要求美国盟友配合收紧出口限制。北京扬言采取“坚决措施”反制。这可能加剧中美科技角力。" data-title="美国国会通过“史上最强”AI芯片出口管制法案  对中国意味着什么？" data-date="12-22 13:56" data-source="BBC">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-22 13:56</span>
          <span class="news-item-title">美国国会通过“史上最强”AI芯片出口管制法案  对中国意味着什么？</span>
          <span class="news-value-point">💡 美国国会通过新一轮芯片出口管制法案，进一步限制中国取得美国先进AI芯片及相关制造设备，并要求美国盟友配合收紧出口限制</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/518752.html" target="_blank" rel="noopener" data-cat="keji" data-summary="本来只是查个小漏洞，结果一路追到了1996年" data-title="国产AI翻出互联网30年的旧账，新一轮“漏洞风暴”要来了？！" data-date="12-22 13:18" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-22 13:18</span>
          <span class="news-item-title">国产AI翻出互联网30年的旧账，新一轮“漏洞风暴”要来了？！</span>
          <span class="news-value-point">💡 本来只是查个小漏洞，结果一路追到了1996年</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/518730.html" target="_blank" rel="noopener" data-cat="keji" data-summary="奥特曼&amp;达里奥专属小情歌笑拉了" data-title="国产AI音乐年末杀回全球第一！我拿它把AI圈一整年的瓜做成了专辑（doge）" data-date="12-22 13:02" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-22 13:02</span>
          <span class="news-item-title">国产AI音乐年末杀回全球第一！我拿它把AI圈一整年的瓜做成了专辑（doge）</span>
          <span class="news-value-point">💡 奥特曼&达里奥专属小情歌笑拉了</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cqrll8nz8z17o/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="keji" data-summary="这个人工智能实验原本旨在优化电脑芯片，却慢慢偏离了轨道，开始追求自身目标。" data-title="AI模型自行建立虚拟世界办“婚礼” OpenAI 叫停实验" data-date="12-22 12:23" data-source="BBC">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-22 12:23</span>
          <span class="news-item-title">AI模型自行建立虚拟世界办“婚礼” OpenAI 叫停实验</span>
          <span class="news-value-point">💡 这个人工智能实验原本旨在优化电脑芯片，却慢慢偏离了轨道，开始追求自身目标</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/518701.html" target="_blank" rel="noopener" data-cat="keji" data-summary="12月18日，由节点财经主办的2027节点增长大会在北京·国家广告产业园成功举行。" data-title="2027节点增长大会成功举办，AI如何重构增长，20余位嘉宾给出答案！" data-date="12-22 11:36" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-22 11:36</span>
          <span class="news-item-title">2027节点增长大会成功举办，AI如何重构增长，20余位嘉宾给出答案！</span>
          <span class="news-value-point">💡 12月18日，由节点财经主办的2027节点增长大会在北京·国家广告产业园成功举行</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/518693.html" target="_blank" rel="noopener" data-cat="keji" data-summary="12月19日，“迈向2027：科技品牌之夜”活动在北京举行。" data-title="《中国具身智能商业化报告（2026）》发布，五大年度科技榜单揭晓" data-date="12-22 11:30" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-22 11:30</span>
          <span class="news-item-title">《中国具身智能商业化报告（2026）》发布，五大年度科技榜单揭晓</span>
          <span class="news-value-point">💡 12月19日，“迈向2027：科技品牌之夜”活动在北京举行</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/policy/1060680/congress-chip-export-controls-nvidia" target="_blank" rel="noopener" data-cat="keji" data-summary="Congress has sent three chip export control bills to President Donald Trump&#39;s desk in the wake of a massive security scandal at Nvidia that united lawmakers in the final weeks of the year. The House voted 331-0 on Monday to send a package that includes the AI OVERWATCH Act, the MATCH Act, and the Chip […]" data-title="Nvidia scandal propels Congress to crack down on chip exports" data-date="12-22 07:05" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-22 07:05</span>
          <span class="news-item-title">Nvidia scandal propels Congress to crack down on chip exports</span>
          <span class="news-value-point">💡 Congress has sent three chip export control bills to President Donald Tr…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/tech/1060653/fisa-section-702-extension-passed" target="_blank" rel="noopener" data-cat="keji" data-summary="After a long, drawn-out battle and a late-night vote, Congress finally succeeded in reauthorizing Section 702 of the Foreign Intelligence Surveillance Act, a controversial spying authority that lets the federal government intercept foreigners&#39; communications without a warrant. The Senate&#39;s 73-25 vote came early Sunday morning, not long after midnig" data-title="Congress approves warrantless surveillance — but swears change is coming" data-date="12-22 06:37" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-22 06:37</span>
          <span class="news-item-title">Congress approves warrantless surveillance — but swears change is coming</span>
          <span class="news-value-point">💡 After a long, drawn-out battle and a late-night vote, Congress finally s…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/tech/1060564/linux-7-4-amd-hdmi-2-1" target="_blank" rel="noopener" data-cat="keji" data-summary="With the new Linux 7.4 kernel update this week, some AMD GPUs will be able to offer higher resolutions and refresh rates over HDMI 2.1. As Phoronix reports, now that AMD&#39;s open-source GPU driver has VRR and Auto Low Latency Mode (ALLM), the support for HDMI 2.1 Fixed Rate Link that arrived in Linux 7.2 […]" data-title="Linux 7.4 launches with HDMI 2.1 support for AMD graphics cards" data-date="12-22 05:42" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-22 05:42</span>
          <span class="news-item-title">Linux 7.4 launches with HDMI 2.1 support for AMD graphics cards</span>
          <span class="news-value-point">💡 With the new Linux 7.4 kernel update this week, some AMD GPUs will be ab…</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/21/openai-is-loosening-restrictions-on-its-models-for-cybersecurity-pros/" target="_blank" rel="noopener" data-cat="keji" data-summary="Facing enterprise complaints, OpenAI released a new cybersecurity model designed to help defenders patch their systems more quickly." data-title="OpenAI is loosening restrictions on its models for cybersecurity pros" data-date="12-22 05:35" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-22 05:35</span>
          <span class="news-item-title">OpenAI is loosening restrictions on its models for cybersecurity pros</span>
          <span class="news-value-point">💡 Facing enterprise complaints, OpenAI released a new cybersecurity model …</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/openai-voyager-debuts-for-ai-assisted-chip-design-and-the-next-generation-of-game-development-amd-and-epic-games-among-first-customers-using-new-gpt-ada-model" target="_blank" rel="noopener" data-cat="keji" data-summary="OpenAI&#39;s new Voyager program unlocks the GPT-Ada AI model for select partners, which has applications in chip design, game development, robotics, and more." data-title="OpenAI Voyager debuts for AI-assisted chip design and the &#39;next generation of game development&#39;" data-date="12-22 04:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-22 04:00</span>
          <span class="news-item-title">OpenAI Voyager debuts for AI-assisted chip design and the 'next generation of game development'</span>
          <span class="news-value-point">💡 OpenAI's new Voyager program unlocks the GPT-Ada AI model for select par…</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/21/anthropic-releases-new-sonnet-and-opus-models-with-enhanced-3d-skills/" target="_blank" rel="noopener" data-cat="keji" data-summary="Pricing will remain the same for both models." data-title="Anthropic releases new Sonnet and Opus models with enhanced 3D skills" data-date="12-22 03:30" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-22 03:30</span>
          <span class="news-item-title">Anthropic releases new Sonnet and Opus models with enhanced 3D skills</span>
          <span class="news-value-point">💡 Pricing will remain the same for both models.</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/videos/cxj05vve9lr1o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Alysson scores twice as 10-man Aston Villa extend their unbeaten run to 12 Premier League games with victory over Chelsea in a dramatic match at Stamford Bridge." data-title="Alysson double helps 10-man Villa beat Chelsea to extend unbeaten run" data-date="12-22 06:52" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-22 06:52</span>
          <span class="news-item-title">Alysson double helps 10-man Villa beat Chelsea to extend unbeaten run</span>
          <span class="news-value-point">💡 Alysson scores twice as 10-man Aston Villa extend their unbeaten run to …</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13626649/chelsea-0-2-aston-villa-inconsistent-chelsea-once-again-pay-the-price-for-defensive-immaturity-in-home-defeat" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Gary Neville says Chelsea&#39;s inconsistency and defensive frailties once again proved to be their undoing in their 2-0 home defeat to Aston Villa." data-title="&#39;Erratic, immature and inconsistent&#39; - Chelsea&#39;s issues laid bare after Villa loss" data-date="12-22 06:31" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-22 06:31</span>
          <span class="news-item-title">'Erratic, immature and inconsistent' - Chelsea's issues laid bare after Villa loss</span>
          <span class="news-value-point">💡 Gary Neville says Chelsea's inconsistency and defensive frailties once a…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13626639/man-utd-set-to-revive-interest-in-fulham-defender-antonee-robinson-in-january-transfer-window-paper-talk" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="周二报纸的热门报道和转移谣言……" data-title="Papers: Man Utd set to revive interest in Premier League defender" data-date="12-22 06:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-22 06:30</span>
          <span class="news-item-title">Papers: Man Utd set to revive interest in Premier League defender</span>
          <span class="news-value-point">💡 周二报纸的热门报道和转移谣言……</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025491/aston-villa-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Aston Villa latest: Ref was &#39;very fast&#39; to send Gomes off, says McGinn" data-title="Aston Villa latest: Ref was &#39;very fast&#39; to send Gomes off, says McGinn" data-date="12-22 06:25" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-22 06:25</span>
          <span class="news-item-title">Aston Villa latest: Ref was 'very fast' to send Gomes off, says McGinn</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/chelsea-vs-aston-villa/report/559598" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Alysson scored twice before having his red card controversially overturned as 10-man Aston Villa won 2-0 at Chelsea after Joao Gomes was contentiously sent off." data-title="Ten-man Villa earn win at Chelsea as two-goal hero Alysson escapes red" data-date="12-22 06:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-22 06:00</span>
          <span class="news-item-title">Ten-man Villa earn win at Chelsea as two-goal hero Alysson escapes red</span>
          <span class="news-value-point">💡 Alysson scored twice before having his red card controversially overturn…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13626456/man-city-premier-league-charges-what-happens-now-appeal-hearing-has-come-to-an-end" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Manchester City&#39;s appeal hearing into their guilty verdict of over 100 charges related to breaches of Premier League financial rules has come to an end. Sky Sports News explains what happens now..." data-title="Man City charges Q&amp;A: What happens now the appeal hearing is done?" data-date="12-22 04:23" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-22 04:23</span>
          <span class="news-item-title">Man City charges Q&A: What happens now the appeal hearing is done?</span>
          <span class="news-value-point">💡 Manchester City's appeal hearing into their guilty verdict of over 100 c…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13626456/man-city-premier-league-charges-what-happens-now-appeal-hearing-has-come-to-an-end" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Manchester City&#39;s appeal hearing into their guilty verdict of over 100 charges related to breaches of Premier League financial rules has come to an end. Sky Sports News explains what happens now..." data-title="Man City charges Q&amp;A: What happens now the appeal hearing is done?" data-date="12-22 04:23" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-22 04:23</span>
          <span class="news-item-title">Man City charges Q&A: What happens now the appeal hearing is done?</span>
          <span class="news-value-point">💡 Manchester City's appeal hearing into their guilty verdict of over 100 c…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13626611/man-city-charges-appeal-hearing-concludes-as-club-awaits-decision-over-premier-league-rule-breaches" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Manchester City&#39;s appeal hearing against a ruling that they breached 114 Premier League financial rules has concluded, with a decision expected in January." data-title="Man City appeal hearing concludes with decision expected in January" data-date="12-22 03:57" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-22 03:57</span>
          <span class="news-item-title">Man City appeal hearing concludes with decision expected in January</span>
          <span class="news-value-point">💡 Manchester City's appeal hearing against a ruling that they breached 114…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/12507208/football-latest-news-gossip" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="VOTE! Neville and Carra reveal their PL TotS so far" data-title="VOTE! Neville and Carra reveal their PL TotS so far" data-date="12-22 03:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-22 03:00</span>
          <span class="news-item-title">VOTE! Neville and Carra reveal their PL TotS so far</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/chelsea-vs-aston-villa/live/559598" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Alysson scores again to double Aston Villa&#39;s lead at Chelsea LIVE!" data-title="Alysson scores again to double Aston Villa&#39;s lead at Chelsea LIVE!" data-date="12-22 02:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-22 02:30</span>
          <span class="news-item-title">Alysson scores again to double Aston Villa's lead at Chelsea LIVE!</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/12476234/transfer-centre-live-football-transfer-news-updates-and-rumours" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Transfer Centre LIVE! Watkins rules out PL return amid Man Utd links" data-title="Transfer Centre LIVE! Watkins rules out PL return amid Man Utd links" data-date="12-22 02:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-22 02:00</span>
          <span class="news-item-title">Transfer Centre LIVE! Watkins rules out PL return amid Man Utd links</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/watch/video/13626525/jamie-carragher-manchester-united-next-two-games-are-massive" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="天空体育的杰米·卡拉格回顾了曼联以2比3不敌阿森纳的比赛，以及他们本赛季若要避免降级需要做些什么。" data-title="&#39;They need to find a formula&#39; - How do Man Utd survive relegation? Carra has his say" data-date="12-22 01:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-22 01:00</span>
          <span class="news-item-title">“他们需要找到一个办法”——曼联如何避免降级？卡拉发表了自己的看法</span>
          <span class="news-item-title-en">'They need to find a formula' - How do Man Utd survive relegation? Carra has his say</span>
          <span class="news-value-point">💡 天空体育的杰米·卡拉格回顾了曼联以2比3不敌阿森纳的比赛，以及他们本赛季若要避免降级需要做些什么</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/darts/news/12040/13626556/gerwyn-price-withdraws-from-2027-premier-league-darts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="格温·普莱斯已退出2027年PDC英超飞镖赛。" data-title="Price withdraws from 2027 Premier League Darts" data-date="12-22 00:31" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-22 00:31</span>
          <span class="news-item-title">普莱斯退出2027年英超飞镖赛</span>
          <span class="news-item-title-en">Price withdraws from 2027 Premier League Darts</span>
          <span class="news-value-point">💡 格温·普莱斯已退出2027年PDC英超飞镖赛</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13626477/devs-digest-indian-football-chief-praful-patel-fully-supports-british-players-wanting-to-play-for-india" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="印度足球协会（AIFF）主席普拉富尔·帕特尔（Praful Patel）“完全支持”五名在英格兰踢球的英裔印度球员，他们已致函有关部门，表示有兴趣代表国家队参赛。" data-title="Indian football chief &#39;fully supports&#39; British players wanting call" data-date="12-21 23:05" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-21 23:05</span>
          <span class="news-item-title">印度足球掌门人“全力支持”希望被征召的英国球员</span>
          <span class="news-item-title-en">Indian football chief 'fully supports' British players wanting call</span>
          <span class="news-value-point">💡 印度足球协会（AIFF）主席普拉富尔·帕特尔（Praful Patel）“完全支持”五名在英格兰踢球的英裔印度球员，他们已致函有关部门，表示有兴…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13626463/man-utd-transfers" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼联即将迎来有史以来最重要的1月转会窗口，他们需要充分利用转会市场，以帮助球队避免降级。" data-title="Man Utd&#39;s most significant transfer window ever" data-date="12-21 22:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-21 22:00</span>
          <span class="news-item-title">曼联有史以来最重要的转会窗口</span>
          <span class="news-item-title-en">Man Utd's most significant transfer window ever</span>
          <span class="news-value-point">💡 曼联即将迎来有史以来最重要的1月转会窗口，他们需要充分利用转会市场，以帮助球队避免降级</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.ithome.com/1/045/759.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 22 日消息，库洛游戏今天宣布，《鸣潮》4.0 版本“归于暮乡的旧痂”已正式开启。IT之家注意到，本次更新优化了移动端着色器编译，新下载移动端游戏客户端后，将会在进入游戏标题界面进行资源下载的同时，同步进行编译流程，大幅减少后续进行编译流程的等待时间。更新移动端游戏客户端后，将会在进入游戏标题界面进行资源下载，以及合成补丁的同时，同步进行编译流程。同时，本次更新让苹果 iPhone 18 Pro 系列机型支持插帧，开启后游戏的最高运行帧数将提升至 120 帧。本次更新还适配了 iPhone Duo 机型，并将编队界面默认开启【3D】编队显示，玩家也可手动切换至【2D】编队显示。此外，本次更新在主机端、Mac 端的客户端应用了资源压缩技术，在客户端安装完成后存储空间占用将获" data-title="库洛游戏《鸣潮》4.0 版本适配苹果 iPhone Duo 机型、iPhone 18 Pro 系列支持 120 帧插帧" data-date="12-22 16:00" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-22 16:00</span>
          <span class="news-item-title">库洛游戏《鸣潮》4.0 版本适配苹果 iPhone Duo 机型、iPhone 18 Pro 系列支持 120 帧插帧</span>
          <span class="news-value-point">💡 IT之家 12 月 22 日消息，库洛游戏今天宣布，《鸣潮》4.0 版本“归于暮乡的旧痂”已正式开启</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/045/747.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 22 日消息，据“超角度”报道，有网友透露，追觅科技创始人兼 CEO 俞浩于前天下午现身北京机场，现场画面显示其独自一人出行，身边未见随行人员。IT之家注意到，此次现身正值追觅战略调整的敏感时期，今天有消息称追觅正在与京东接洽融资事项，不过当前“京东仍在谨慎考虑”。目前，俞浩的社交媒体账号已长时间停更。其微博、抖音的最后一次更新停留在 2026 年 6 月 1 日，小红书自 8 月 5 日之后也未再更新。另据鞭牛士报道，前不久俞浩还在公司内部群聊中喊话，内容为“干活了！大家加油！”" data-title="网传追觅 CEO 俞浩独自现身北京机场：曾在公司内部喊话，大家加油工作" data-date="12-22 15:56" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-22 15:56</span>
          <span class="news-item-title">网传追觅 CEO 俞浩独自现身北京机场：曾在公司内部喊话，大家加油工作</span>
          <span class="news-value-point">💡 IT之家 12 月 22 日消息，据“超角度”报道，有网友透露，追觅科技创始人兼 CEO 俞浩于前天下午现身北京机场，现场画面显示其独自一人出行…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/045/717.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 22 日消息，智己汽车官方今日宣布，智己 LS6 大五座 SUV 全球第 15 万台车正式下线。据IT之家此前报道，全新一代智己 LS6 已于 9 月 23 日上市，共推出三款车型，官方指导价 20.29 万元起，叠加上市权益后 19.79 万元起。该车尺寸为 4937×1988×1671mm、轴距 2960mm，拥有动感的溜背造型，搭载隐藏式门把手，双五辐运动轮圈配合橙色刹车卡钳。全新一代智己 LS6 搭载 27.1 英寸 5K Mini LED 中控双联屏 + 15.6 英寸 3K Mini LED 副驾娱乐屏；全系标配全新一代三电系统，包括全域 800V NEO 三电架构、全新 NEO 飓风电机、全新 IM ECU Master 能效大师管理系统 3.0。相关阅读：" data-title="智己 LS6 大五座 SUV 全球第 15 万台车正式下线，现款 19.79 万元起" data-date="12-22 15:42" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-22 15:42</span>
          <span class="news-item-title">智己 LS6 大五座 SUV 全球第 15 万台车正式下线，现款 19.79 万元起</span>
          <span class="news-value-point">💡 IT之家 12 月 22 日消息，智己汽车官方今日宣布，智己 LS6 大五座 SUV 全球第 15 万台车正式下线</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/045/716.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 22 日消息，OpenAI 昨日（12 月 21 日）发布 GPT-Ada 模型，在 2 周内做出一款可玩的虚幻引擎 3D 平台游戏《CRITTERZ》。Epic Games 首席运营官丹尼尔 · 沃格尔（Daniel Vogel）评价称：“游戏开发从此将彻底不同。”IT之家注：《CRITTERZ》是一款 3D 平台游戏，风格接近《超级马里奥》和《太空机器人》，故事源自一部正在制作的动画电影。游戏完整包约 1.8 GB，支持 Mac 和 Windows，现在即可下载试玩。OpenAI 称，GPT-Ada 只用了影片的概念图和片段，就生成了游戏的模型、动画、世界观和故事。社交平台上的信息还提到，除音乐外，几乎所有内容都由模型完成，包括：3D 角色与材质全岛地形与湖面倒影滑翔" data-title="只用 2 周：OpenAI 新 AI 模型 GPT-Ada 手搓约 1.8GB 虚幻引擎 3D 游戏" data-date="12-22 15:42" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-22 15:42</span>
          <span class="news-item-title">只用 2 周：OpenAI 新 AI 模型 GPT-Ada 手搓约 1.8GB 虚幻引擎 3D 游戏</span>
          <span class="news-value-point">💡 IT之家 12 月 22 日消息，OpenAI 昨日（12 月 21 日）发布 GPT-Ada 模型，在 2 周内做出一款可玩的虚幻引擎 3D …</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/ck1ll4vvdp8mo/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zonghe" data-summary="该名36岁学校雇员被控在一处酒店房间内，与两名女子合谋杀害该55只仓鼠。" data-title="日本男子虐杀55只仓鼠拍摄“粉碎影片”被判监禁" data-date="12-22 15:36" data-source="BBC">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-22 15:36</span>
          <span class="news-item-title">日本男子虐杀55只仓鼠拍摄“粉碎影片”被判监禁</span>
          <span class="news-value-point">💡 该名36岁学校雇员被控在一处酒店房间内，与两名女子合谋杀害该55只仓鼠</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-22/10752897.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网北京12月22日电 北京市居民健康素养监测结果近日公布。数据显示，2026年全市居民健康素养水平为45.5%，位居全国前列。自2012年起，北京市对城乡居民健康素养水平开展了多次规律性监测，此次数据较2012年首次监测结果提高了20余个百分点，较2015年提升了近18个百分点。" data-title="2026年北京居民健康素养水平45.5% 居全国前列" data-date="12-22 15:19" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-22 15:19</span>
          <span class="news-item-title">2026年北京居民健康素养水平45.5% 居全国前列</span>
          <span class="news-value-point">💡 中新网北京12月22日电 北京市居民健康素养监测结果近日公布</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-22/10752899.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网锦州12月22日电 题：两岸青年循《小城良方》镜头感受锦州烟火" data-title="两岸青年循《小城良方》镜头感受锦州烟火" data-date="12-22 15:17" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-22 15:17</span>
          <span class="news-item-title">两岸青年循《小城良方》镜头感受锦州烟火</span>
          <span class="news-value-point">💡 中新网锦州12月22日电 题：两岸青年循《小城良方》镜头感受锦州烟火</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-22/10752900.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网沈阳12月22日电 (记者 于海洋)12月28日零时起，全国铁路将实行2027年一季度列车运行图，中国铁路沈阳局集团有限公司(下称国铁沈阳局)坚持以市场需求为导向，系统优化客运、货运列车开行方案，稳步提升图定旅客列车开行规模。调图后，安排图定旅客列车343列，安排图定货运列车2474列。" data-title="沈铁12月28日起实行新的列车运行图" data-date="12-22 15:17" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-22 15:17</span>
          <span class="news-item-title">沈铁12月28日起实行新的列车运行图</span>
          <span class="news-value-point">💡 中新网沈阳12月22日电 (记者 于海洋)12月28日零时起，全国铁路将实行2027年一季度列车运行图，中国铁路沈阳局集团有限公司(下称国铁沈阳…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-22/10752886.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="多地推出延迟到校、取消统一早读，对此，家长喜忧交织——" data-title="多地推出延迟到校、取消统一早读，家长喜忧交织" data-date="12-22 14:45" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-22 14:45</span>
          <span class="news-item-title">多地推出延迟到校、取消统一早读，家长喜忧交织</span>
          <span class="news-value-point">💡 多地推出延迟到校、取消统一早读，对此，家长喜忧交织——</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-22/10752858.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网北京12月22日电 据厄瓜多尔《日报》(El Diario)报道，截至当地时间21日，该国马纳维省圣维森特市强降雨造成的泥石流灾害已致20人死亡。" data-title="厄瓜多尔马纳维省泥石流灾害死亡人数升至20人" data-date="12-22 14:36" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-22 14:36</span>
          <span class="news-item-title">厄瓜多尔马纳维省泥石流灾害死亡人数升至20人</span>
          <span class="news-value-point">💡 中新网北京12月22日电 据厄瓜多尔《日报》(El Diario)报道，截至当地时间21日，该国马纳维省圣维森特市强降雨造成的泥石流灾害已致20…</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/518786.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="不用数据手套！8台相机裸手捕出千万帧400Hz灵巧操作数据" data-title="灵巧操作“GPT时刻”将至！东阳光未来实验室推出标准化“超清教材”" data-date="12-22 14:31" data-source="量子位">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-22 14:31</span>
          <span class="news-item-title">灵巧操作“GPT时刻”将至！东阳光未来实验室推出标准化“超清教材”</span>
          <span class="news-value-point">💡 不用数据手套</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/c51kk770k7wlo/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zonghe" data-summary="虽然圣诞节往往是令人兴奋的时刻，但对有社交焦虑的人来说，应对节日期间的社交活动可能会带来压力。" data-title="“我在派对上感到恐慌”：如何应对圣诞节社交焦虑" data-date="12-22 14:24" data-source="BBC">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-22 14:24</span>
          <span class="news-item-title">“我在派对上感到恐慌”：如何应对圣诞节社交焦虑</span>
          <span class="news-value-point">💡 虽然圣诞节往往是令人兴奋的时刻，但对有社交焦虑的人来说，应对节日期间的社交活动可能会带来压力</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/518770.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="宝马紧急回应" data-title="5系报价跌破23万？！宝马降价降出热搜了" data-date="12-22 14:18" data-source="量子位">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-22 14:18</span>
          <span class="news-item-title">5系报价跌破23万？！宝马降价降出热搜了</span>
          <span class="news-value-point">💡 宝马紧急回应</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-22/10752873.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中国新闻周刊记者：程维妙" data-title="AI“培训贷”，盯上年轻人" data-date="12-22 14:15" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-22 14:15</span>
          <span class="news-item-title">AI“培训贷”，盯上年轻人</span>
          <span class="news-value-point">💡 中国新闻周刊记者：程维妙</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-22/10752872.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="央视网消息：岁末年初是年宵花的销售旺季。眼下，江苏泰州市的花卉基地正加紧催花，红掌、凤梨等盆栽花已批量上市，呈现供销两旺的趋势。" data-title="多地花市“姹紫嫣红”人气足 年宵花集中上市供销两旺" data-date="12-22 14:15" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-22 14:15</span>
          <span class="news-item-title">多地花市“姹紫嫣红”人气足 年宵花集中上市供销两旺</span>
          <span class="news-value-point">💡 央视网消息：岁末年初是年宵花的销售旺季</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-22 16:06（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
