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
      <span>2026-12-31 16:42 抓取更新</span>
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
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×22 · 天空体育×10</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.chinanews.com.cn/gj/2026/12-31/10757996.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月31日电 综合消息：也门胡塞武装31日称，继续对沙特阿拉伯发动打击，对红海沿岸港口发出威胁警告。沙特主导的多国联军当天通报称，拦截并摧毁一枚胡塞武装向利雅得发射的弹道导弹。" data-title="沙特拦截一枚弹道导弹  也门政府军对胡塞武装发动48次空袭" data-date="12-31 16:37" data-source="中国新闻网">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
        <span class="hero-featured-date">🕒 12-31 16:37</span>
      </div>
      <h2 class="hero-featured-title">沙特拦截一枚弹道导弹  也门政府军对胡塞武装发动48次空袭</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.ithome.com/1/050/405.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 31 日消息，英国《金融时报》今日发文称，2027 年全球市场将迎来一大批搭载 AI 技术的新设备，各大厂商希望借此让虚拟助手走出智能手机，融入人们日常生活的更多场景。AI 硬件有望成为明年 1 月在美国拉斯维加斯举行的 CES 国际消费电子展的一大看点。备受期待的苹果智能眼镜和 OpenAI 首款消费电子设备预计也将在明年陆续亮相。过去 20 年里，智能手机不断整合相机、音乐播放器、GPS 导航仪、游戏机乃至电视等独立设备的功能。如今，随着 iPhone 即将迈入第三个十年，智能手机市场趋于饱和，这一趋势正在发生逆转。AI 技术为有意挑战苹果和谷歌移动市场主导地位的企业提供了新的机会。Nothing 创始人兼 CEO 裴宇（Carl Pei）认为，硬件行业正在迎来复兴。" data-title="《金融时报》：2027 年将成 AI 硬件之年，苹果、OpenAI 等竞逐智能手机替代赛道" data-date="12-31 16:38" data-source="IT之家">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-cn">🇨🇳 IT之家</span>
      </div>
      <p class="hero-sub-title">《金融时报》：2027 年将成 AI 硬件之年，苹果、OpenAI 等竞逐智能手机替代赛道</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/darts/news/12040/13628140/premier-league-darts-2027-who-will-join-luke-littler-and-luke-humphries-for-the-10-player-tournament" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="世界排名第一的卫冕冠军卢克·利特勒（Luke Littler）将与卢克·汉弗莱斯（Luke Humphries）一起成为今年飞镖超级联赛的头号种子选手，但还有谁会加入他们的行列呢？" data-title="Who has qualified for Premier League Darts and who&#39;s in contention?" data-date="12-31 16:00" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">谁已经获得了英超飞镖赛的参赛资格，谁还在争夺中？</p>
    </a>
    <a class="hero-sub-card" href="https://www.ithome.com/1/050/412.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 31 日消息，广州日报本月报道，AI 短剧正越来越多地占据部分老年人的日常生活。有人每天观看四五个小时，有人刷到凌晨一两点。还有人把剧中的婆媳矛盾、家产争夺和“逆袭”情节带入现实，与家人产生隔阂。案例一：68 岁阿姨每天花四五个小时刷短剧68 岁的徐姨几年前从北方来到南方，帮忙照看孙辈。随着孙辈长大，电视被占用，她转向手机，看短剧的时间从每天一两个小时增至四五个小时。她曾向儿子展示一条 AI 短剧的宣传视频，暗示“婆婆被儿媳欺负”。儿子解释这是 AI 生成的，她却半信半疑。案例二：父亲把女儿当成剧中的“心机女”，女婿是图谋房车的“假想敌”博主张静（化名）的父亲退休后开始看短剧，至今约一年。前半年看的是真人短剧，后半年转向 AI 短剧。渐渐地，他分不清剧情和生活。在他眼里，" data-title="“我爸刷 AI 短剧刷魔怔了”：父亲把亲女儿当“心机女”、把女婿当“抢房贼”" data-date="12-31 16:40" data-source="IT之家">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-cn">🇨🇳 IT之家</span>
      </div>
      <p class="hero-sub-title">“我爸刷 AI 短剧刷魔怔了”：父亲把亲女儿当“心机女”、把女婿当“抢房贼”</p>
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
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-31/10757996.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月31日电 综合消息：也门胡塞武装31日称，继续对沙特阿拉伯发动打击，对红海沿岸港口发出威胁警告。沙特主导的多国联军当天通报称，拦截并摧毁一枚胡塞武装向利雅得发射的弹道导弹。" data-title="沙特拦截一枚弹道导弹  也门政府军对胡塞武装发动48次空袭" data-date="12-31 16:37" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-31 16:37</span>
          <span class="news-item-title">沙特拦截一枚弹道导弹  也门政府军对胡塞武装发动48次空袭</span>
          <span class="news-value-point">💡 中新社北京12月31日电 综合消息：也门胡塞武装31日称，继续对沙特阿拉伯发动打击，对红海沿岸港口发出威胁警告</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-31/10758012.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京12月31日电 (刘梦青 李纯)12月31日，中国国防部举行例行记者会，国防部新闻发言人张晓刚答记者问。" data-title="国防部：“台独”是绝路，外人靠不住，统一挡不住" data-date="12-31 16:33" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-31 16:33</span>
          <span class="news-item-title">国防部：“台独”是绝路，外人靠不住，统一挡不住</span>
          <span class="news-value-point">💡 中新网北京12月31日电 (刘梦青 李纯)12月31日，中国国防部举行例行记者会，国防部新闻发言人张晓刚答记者问</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-31/10758009.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月31日电 据中央纪委国家监委驻交通银行纪检监察组、云南省纪委监委消息：交通银行云南省分行原高级专家古勇坚涉嫌严重违纪违法，目前正接受中央纪委国家监委驻交通银行纪检监察组纪律审查和云南省玉溪市监察委员会监察调查。" data-title="交通银行云南省分行原高级专家古勇坚接受审查调查" data-date="12-31 16:33" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-31 16:33</span>
          <span class="news-item-title">交通银行云南省分行原高级专家古勇坚接受审查调查</span>
          <span class="news-value-point">💡 中新网12月31日电 据中央纪委国家监委驻交通银行纪检监察组、云南省纪委监委消息：交通银行云南省分行原高级专家古勇坚涉嫌严重违纪违法，目前正接受…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-31/10758010.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京12月31日电 (刘梦青 李纯)12月31日，中国国防部举行例行记者会，国防部新闻发言人张晓刚答记者问。" data-title="中国国防部回应孟加拉国宣布采购歼" data-date="12-31 16:32" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-31 16:32</span>
          <span class="news-item-title">中国国防部回应孟加拉国宣布采购歼</span>
          <span class="news-value-point">💡 中新网北京12月31日电 (刘梦青 李纯)12月31日，中国国防部举行例行记者会，国防部新闻发言人张晓刚答记者问</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-31/10757999.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月31日电 十四届全国人大常委会第二十六次会议2026年12月31日表决通过了关于召开十四届全国人大五次会议的决定。根据决定，十四届全国人大五次会议将于2027年3月5日在北京召开。" data-title="十四届全国人大五次会议将于2027年3月5日在北京召开" data-date="12-31 16:18" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-31 16:18</span>
          <span class="news-item-title">十四届全国人大五次会议将于2027年3月5日在北京召开</span>
          <span class="news-value-point">💡 中新社北京12月31日电 十四届全国人大常委会第二十六次会议2026年12月31日表决通过了关于召开十四届全国人大五次会议的决定</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-31/10757998.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="“我们就是这么一步一步干出来的。”" data-title="锚定目标 阔步前行——回望习近平总书记二〇二六年国内考察足迹" data-date="12-31 16:15" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-31 16:15</span>
          <span class="news-item-title">锚定目标 阔步前行——回望习近平总书记二〇二六年国内考察足迹</span>
          <span class="news-value-point">💡 “我们就是这么一步一步干出来的</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-31/10757982.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京12月31日电 (刘梦青 李纯)12月31日，中国国防部举行例行记者会，国防部新闻发言人张晓刚答记者问。" data-title="国防部：积极开展国防教育 让居安思危的清醒根植心底" data-date="12-31 16:12" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-31 16:12</span>
          <span class="news-item-title">国防部：积极开展国防教育 让居安思危的清醒根植心底</span>
          <span class="news-value-point">💡 中新网北京12月31日电 (刘梦青 李纯)12月31日，中国国防部举行例行记者会，国防部新闻发言人张晓刚答记者问</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-31/10757976.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京12月31日电 (刘梦青 李纯)12月31日，中国国防部举行例行记者会，国防部新闻发言人张晓刚答记者问。" data-title="国防部：人民子弟兵会宁抗震救灾 “鱼水深情”双向奔赴" data-date="12-31 16:12" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-31 16:12</span>
          <span class="news-item-title">国防部：人民子弟兵会宁抗震救灾 “鱼水深情”双向奔赴</span>
          <span class="news-value-point">💡 中新网北京12月31日电 (刘梦青 李纯)12月31日，中国国防部举行例行记者会，国防部新闻发言人张晓刚答记者问</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-31/10757971.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京12月31日电 (记者 郭超凯 李京泽)中国外交部发言人毛宁12月31日主持例行记者会。" data-title="外交部介绍2026年中国外交工作进展：七大亮点举世瞩目" data-date="12-31 16:12" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-31 16:12</span>
          <span class="news-item-title">外交部介绍2026年中国外交工作进展：七大亮点举世瞩目</span>
          <span class="news-value-point">💡 中新网北京12月31日电 (记者 郭超凯 李京泽)中国外交部发言人毛宁12月31日主持例行记者会</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-31/10757954.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网约翰内斯堡12月31日电 第40届非盟峰会将于2027年1月末在非盟总部所在地、埃塞俄比亚首都亚的斯亚贝巴举行。据埃塞俄比亚通讯社30日消息，埃塞俄比亚与非洲联盟委员会(非盟委员会)正加紧推进峰会各项筹备工作。" data-title="第40届非盟峰会定档2027年1月末在亚的斯亚贝巴举行" data-date="12-31 15:37" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-31 15:37</span>
          <span class="news-item-title">第40届非盟峰会定档2027年1月末在亚的斯亚贝巴举行</span>
          <span class="news-value-point">💡 中新网约翰内斯堡12月31日电 第40届非盟峰会将于2027年1月末在非盟总部所在地、埃塞俄比亚首都亚的斯亚贝巴举行</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-31/10757920.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网金边12月31日电 (张安琪 杨强)当地时间12月30日，“友谊之桥·岁和中柬”2027新年联欢晚会在柬埔寨国立理工学院举行。来自中柬两国文化教育界、民间机构代表，以及青年志愿者和当地学校师生等欢聚一堂，用丰富多彩的文艺节目共同迎接新年。" data-title="“友谊之桥·岁和中柬”2027新年联欢晚会在金边举行" data-date="12-31 15:20" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-31 15:20</span>
          <span class="news-item-title">“友谊之桥·岁和中柬”2027新年联欢晚会在金边举行</span>
          <span class="news-value-point">💡 中新网金边12月31日电 (张安琪 杨强)当地时间12月30日，“友谊之桥·岁和中柬”2027新年联欢晚会在柬埔寨国立理工学院举行</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-31/10757904.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网雅加达12月31日电 (记者 李志全)印尼中国高速铁路有限公司(KCIC)数据显示，2026年圣诞节及2027年新年假期运输期间，乘坐雅万高铁的外籍旅客数量显著增长。2026年12月17日至28日，雅万高铁累计发送外籍旅客15645人次，较去年同期增长20%。" data-title="雅万高铁在圣诞新年假期期间发送外籍旅客逾1.5万人次" data-date="12-31 15:19" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-31 15:19</span>
          <span class="news-item-title">雅万高铁在圣诞新年假期期间发送外籍旅客逾1.5万人次</span>
          <span class="news-value-point">💡 中新网雅加达12月31日电 (记者 李志全)印尼中国高速铁路有限公司(KCIC)数据显示，2026年圣诞节及2027年新年假期运输期间，乘坐雅万…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-31/10757886.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="12月30日，美国纽约举行示威抗议活动，反对美国政府对古巴发动军事行动。多名抗议者在接受总台央视记者采访时谴责美国政府滥用武力，质疑美方动武理由。" data-title="纽约举行抗议活动 反对美政府对古巴滥用武力" data-date="12-31 14:05" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-31 14:05</span>
          <span class="news-item-title">纽约举行抗议活动 反对美政府对古巴滥用武力</span>
          <span class="news-value-point">💡 12月30日，美国纽约举行示威抗议活动，反对美国政府对古巴发动军事行动</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/ckreeq9wlpe4o/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="shizheng" data-summary="在外界连日猜测美国将会采取军事行动后，特朗普表示，美军已袭击古巴首都哈瓦那的一处海军设施。" data-title="美国领导层如何解释对古巴的空袭？" data-date="12-31 14:02" data-source="BBC">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-31 14:02</span>
          <span class="news-item-title">美国领导层如何解释对古巴的空袭？</span>
          <span class="news-value-point">💡 在外界连日猜测美国将会采取军事行动后，特朗普表示，美军已袭击古巴首都哈瓦那的一处海军设施</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/31/world/americas/cuban-officials-say-they-are-digging-in-for-a-fight.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="特朗普政府希望古巴领导人放弃权力。这些官员表示，除非他们死，否则绝不让步。" data-title="Cuban Officials Say They Are Digging In for a Fight" data-date="12-31 13:01" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-31 13:01</span>
          <span class="news-item-title">古巴官员表示他们正准备迎战</span>
          <span class="news-item-title-en">Cuban Officials Say They Are Digging In for a Fight</span>
          <span class="news-value-point">💡 特朗普政府希望古巴领导人放弃权力</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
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
        <a class="news-item" href="https://www.nytimes.com/2026/12/30/us/politics/china-spying-wilmerhale-lawyer.html" target="_blank" rel="noopener" data-cat="keji" data-summary="这名女子能够进入美国驻北京大使馆，这让她得以发展美国人脉并试图收集机密，直到当局发现为止。2024年，她所在的律师事务所威尔默·黑利律师事务所（WilmerHale）将她解雇。" data-title="Chinese Intelligence Used WilmerHale Lawyer to Target U.S. Diplomats With Sex" data-date="12-31 04:58" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-31 04:58</span>
          <span class="news-item-title">中国情报部门利用威尔默律师事务所的律师通过性关系来针对美国外交官</span>
          <span class="news-item-title-en">Chinese Intelligence Used WilmerHale Lawyer to Target U.S. Diplomats With Sex</span>
          <span class="news-value-point">💡 这名女子能够进入美国驻北京大使馆，这让她得以发展美国人脉并试图收集机密，直到当局发现为止</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-is-destroying-the-job-market-in-the-uk-a-recruitment-firm-reports-a-near-80-drop-in-jobs-for-graduates-and-programming-roles-are-among-the-most-impacted" target="_blank" rel="noopener" data-cat="keji" data-summary="英国最大的招聘公司Reed表示，在其网站上发布的毕业生职位数量大幅下降。" data-title="AI is destroying the UK job market — recruitment firm reports a near 80% drop in jobs for graduates, and programming roles are among the most impacted" data-date="12-31 02:59" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-31 02:59</span>
          <span class="news-item-title">人工智能正在摧毁英国的就业市场——一家招聘公司报告称，面向毕业生的职位数量下降了近80%，其中受影响最大的是编程岗位。</span>
          <span class="news-item-title-en">AI is destroying the UK job market — recruitment firm reports a near 80% drop in jobs for graduates, and programming roles are among the most impacted</span>
          <span class="news-value-point">💡 英国最大的招聘公司Reed表示，在其网站上发布的毕业生职位数量大幅下降</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/30/technology/ai-elon-musk-spacex-anthropic-openai.html" target="_blank" rel="noopener" data-cat="keji" data-summary="马斯克先生的SpaceX公司的工程师秘密使用Anthropic的人工智能模型来训练其Grok聊天机器人。Anthropic发现了这一点，并切断了访问权限。" data-title="How Elon Musk Copied Anthropic’s A.I. and Got Caught" data-date="12-31 02:35" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-31 02:35</span>
          <span class="news-item-title">埃隆·马斯克是如何抄袭Anthropic的人工智能并被抓包的</span>
          <span class="news-item-title-en">How Elon Musk Copied Anthropic’s A.I. and Got Caught</span>
          <span class="news-value-point">💡 马斯克先生的SpaceX公司的工程师秘密使用Anthropic的人工智能模型来训练其Grok聊天机器人</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/gpus/early-moore-threads-s180-rt-performance-falls-short-of-its-paper-potential-new-chinese-flagship-card-trades-blows-with-the-rtx-5060-in-ray-traced-3dmark-speed-way-test" target="_blank" rel="noopener" data-cat="keji" data-summary="摩尔线程全新的 S180 GPU 在纸面上与 RTX 5080 旗鼓相当，但来自光线追踪 3DMark Speed Way 基准测试的早期性能结果表明，其 RT 性能更接近入门级 RTX 5060。" data-title="Early Moore Threads S180 RT performance falls short of its paper potential — new Chinese flagship card trades blows with the RTX 5060 in ray-traced 3DMark Speed Way test" data-date="12-31 02:15" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-31 02:15</span>
          <span class="news-item-title">早期摩尔线程S180 RT的性能未达到其理论潜力——这款中国新旗舰显卡在3DMark Speed Way光线追踪测试中与RTX 5060不相上下</span>
          <span class="news-item-title-en">Early Moore Threads S180 RT performance falls short of its paper potential — new Chinese flagship card trades blows with the RTX 5060 in ray-traced 3DMark Speed Way test</span>
          <span class="news-value-point">💡 摩尔线程全新的 S180 GPU 在纸面上与 RTX 5080 旗鼓相当，但来自光线追踪 3DMark Speed Way 基准测试的早期性能结…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/policy/chinese-chip-smuggler-builds-legitimate-data-center-business-while-selling-usd400-million-worth-of-banned-b200-chips-increasingly-common-scheme-gives-front-companies-financing-and-political-backing-to-buy-substantial-quantity-of-ai-chips" target="_blank" rel="noopener" data-cat="keji" data-summary="芯片走私与合法业务的交织凸显了美国出口管制所面临的复杂性。" data-title="Chinese chip smuggler builds legitimate data center business while selling $400 million worth of banned Nvidia chips" data-date="12-31 01:45" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-31 01:45</span>
          <span class="news-item-title">中国芯片走私者在经营合法的数据中心业务的同时，出售价值4亿美元的被禁Nvidia芯片</span>
          <span class="news-item-title-en">Chinese chip smuggler builds legitimate data center business while selling $400 million worth of banned Nvidia chips</span>
          <span class="news-value-point">💡 芯片走私与合法业务的交织凸显了美国出口管制所面临的复杂性</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/050/061.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 30 日消息，据《纽约时报》报道，马斯克旗下 SpaceX 工程师秘密利用 Anthropic 的人工智能模型训练自家 Grok 聊天机器人，被 Anthropic 发现后，相关访问权限遭到切断，涉及数百名参与数据标注和模型训练的员工。Anthropic 发现后向 SpaceX 管理层提出交涉，SpaceX 随后关闭相关员工的模型访问权限，并叫停利用 Anthropic 模型训练 Grok 的项目。十余名 SpaceX 现任、前员工受访时称，一年多以来，SpaceX 一直借助 Anthropic 的模型优化 Grok，每次被 Anthropic 封禁后都会寻找新的规避办法。IT之家从报道获悉，SpaceX 曾计划收集 100 万个 Anthropic 模型完成编程任务的逐" data-title="马斯克被曝利用 Anthropic 模型训练 Grok 遭封禁，SpaceX 相关员工被永久切断访问权限" data-date="12-30 23:58" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-30 23:58</span>
          <span class="news-item-title">马斯克被曝利用 Anthropic 模型训练 Grok 遭封禁，SpaceX 相关员工被永久切断访问权限</span>
          <span class="news-value-point">💡 IT之家 12 月 30 日消息，据《纽约时报》报道，马斯克旗下 SpaceX 工程师秘密利用 Anthropic 的人工智能模型训练自家 Gr…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/050/060.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 30 日消息，Wccftech 今日报道，索尼 PlayStation 6（PS6）芯片研发可能已经进入较为成熟的阶段。AnandTech 论坛用户 SixPie 今日在 AMD 即将推出的 Alpha Trion（RDNA 5）Windows 驱动中，发现了疑似与索尼下一代游戏主机有关的芯片代号，其中 ATLite1 已标记为 B0 修订版本。驱动中出现的相关条目包括 ATLite1 B0 和 ATLite3。由于 AMD 此前曾使用 Lite 后缀命名游戏主机 GPU，例如 PS5 的 GPU 代号为 Navi10Lite，因此他推测这两款芯片将与索尼下一代游戏硬件有关。其中，两种不同配置可能分别对应传闻中的 PS6 家用主机 Orion，以及 PS6 掌机 Cani" data-title="索尼 PS6 芯片疑遭曝光，AMD RDNA 5 驱动显示“ATLite1”已达 B0 修订" data-date="12-30 23:57" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-30 23:57</span>
          <span class="news-item-title">索尼 PS6 芯片疑遭曝光，AMD RDNA 5 驱动显示“ATLite1”已达 B0 修订</span>
          <span class="news-value-point">💡 IT之家 12 月 30 日消息，Wccftech 今日报道，索尼 PlayStation 6（PS6）芯片研发可能已经进入较为成熟的阶段</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/video-games/handheld-gaming/handheld-enthusiast-taps-the-npu-for-frame-generation-on-the-rog-xbox-ally-x-ally-framegen-reduces-fps-losses-and-input-lag-compared-to-gpu-based-frame-generation-on-ryzen-ai-z2-extreme" target="_blank" rel="noopener" data-cat="keji" data-summary="一位发烧友希望在不提高 ROG Xbox Ally X 功耗的情况下获得更高的帧率，因此他让未充分利用的 NPU 来处理帧生成。" data-title="Handheld enthusiast taps the NPU for frame generation on the ROG Xbox Ally X — Ally FrameGen reduces FPS losses and input lag compared to GPU-based frame generation on Ryzen AI Z2 Extreme" data-date="12-30 23:45" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-30 23:45</span>
          <span class="news-item-title">手持设备爱好者在 ROG Xbox Ally X 上使用 NPU 进行帧生成——与基于 Ryzen AI Z2 Extreme 的 GPU 帧生成相比，Ally FrameGen 可减少帧率损失和输入延迟</span>
          <span class="news-item-title-en">Handheld enthusiast taps the NPU for frame generation on the ROG Xbox Ally X — Ally FrameGen reduces FPS losses and input lag compared to GPU-based frame generation on Ryzen AI Z2 Extreme</span>
          <span class="news-value-point">💡 一位发烧友希望在不提高 ROG Xbox Ally X 功耗的情况下获得更高的帧率，因此他让未充分利用的 NPU 来处理帧生成</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/050/058.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 30 日消息，X 用户 @ayro0x 昨日发帖称，OpenAI 最新 GPT-6.3 Astra 模型仅用 3 分钟 51 秒就找到了 MH370。相比之下，人类耗时 12 年，花费约 2 亿美元（IT之家注：现汇率约合 13.36 亿元人民币），扫描超过 12 万平方公里海域，仍未找到飞机主体残骸。这一消息很快在各大平台传播开来，仅 X 平台原文目前浏览量就已经超过 56 万次。但实际上，目前没有任何证据证明 AI 找到了飞机残骸。或者说，目前能找到的 GPT-6.3 Astra 关于 MH370 的唯一公开成果，是六天前发布的一次明确标注为“模拟”的声呐扫描。此次传播的内容属于是混合了真实的 AI 模型、真实的深海搜寻行动和模拟声呐演示结果的一条假新闻，但模拟结果与" data-title="AI 用 4 分钟破解马航 MH370 坠毁之谜？真相令人失望，模拟扫描被包装成真实发现" data-date="12-30 23:39" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-30 23:39</span>
          <span class="news-item-title">AI 用 4 分钟破解马航 MH370 坠毁之谜？真相令人失望，模拟扫描被包装成真实发现</span>
          <span class="news-value-point">💡 IT之家 12 月 30 日消息，X 用户 @ayro0x 昨日发帖称，OpenAI 最新 GPT-6.3 Astra 模型仅用 3 分钟 51…</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/30/how-to-turn-off-ai-in-your-google-docs/" target="_blank" rel="noopener" data-cat="keji" data-summary="以下是让那些烦人的“使用Gemini撰写”弹出窗口消失的方法。" data-title="How to get the AI pop-ups in your Google Docs to go away" data-date="12-30 23:27" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-30 23:27</span>
          <span class="news-item-title">如何让 Google 文档中的 AI 弹出窗口消失</span>
          <span class="news-item-title-en">How to get the AI pop-ups in your Google Docs to go away</span>
          <span class="news-value-point">💡 以下是让那些烦人的“使用Gemini撰写”弹出窗口消失的方法</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-researcher-claims-to-have-completely-solved-the-kv-cache-problem-with-10x-savings-lastkvs-memory-cut-is-conditionally-valid-but-the-post-follows-a-trend-of-hype" target="_blank" rel="noopener" data-cat="keji" data-summary="LastKV 通过让各层共享一个副本，将测试模型的 KV 缓存从 36 GiB 降至 3.75 GiB（12.8 万个 token）。" data-title="AI researcher claims to have ‘completely solved’ the KV cache problem with 10x savings" data-date="12-30 23:08" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-30 23:08</span>
          <span class="news-item-title">人工智能研究人员声称已“彻底解决”KV缓存问题，并实现了10倍的节省</span>
          <span class="news-item-title-en">AI researcher claims to have ‘completely solved’ the KV cache problem with 10x savings</span>
          <span class="news-value-point">💡 LastKV 通过让各层共享一个副本，将测试模型的 KV 缓存从 36 GiB 降至 3.75 GiB（12.8 万个 token）</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">15 条</span>
    </div>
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
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cmp331yd7r5lo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="泰隆·明斯的红牌帮助利物浦在客场以5-2的比分不可思议地逆转阿斯顿维拉，但人们仍对球队持续存在的缺陷感到担忧。" data-title="A sliding doors moment - so will the real Liverpool now stand up?" data-date="12-31 08:58" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-31 08:58</span>
          <span class="news-item-title">一个转折时刻——真正的利物浦现在会站出来吗？</span>
          <span class="news-item-title-en">A sliding doors moment - so will the real Liverpool now stand up?</span>
          <span class="news-value-point">💡 泰隆·明斯的红牌帮助利物浦在客场以5-2的比分不可思议地逆转阿斯顿维拉，但人们仍对球队持续存在的缺陷感到担忧</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/videos/cxlyldde3g24o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="利物浦在 0-2 落后的情况下上演大逆转，以 5-2 击败阿斯顿维拉，而泰隆·明斯在上半场被罚下场。" data-title="Liverpool score five as they fight back to beat 10" data-date="12-31 07:10" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-31 07:10</span>
          <span class="news-item-title">利物浦奋力反击，以 5 球战胜 10 人应战的对手</span>
          <span class="news-item-title-en">Liverpool score five as they fight back to beat 10</span>
          <span class="news-value-point">💡 利物浦在 0-2 落后的情况下上演大逆转，以 5-2 击败阿斯顿维拉，而泰隆·明斯在上半场被罚下场</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13626519/premier-league-hits-and-misses-marcus-rashford-emerges-as-mauricio-pochettinos-main-man" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Hits and misses: Rashford emerges as Poch&#39;s main man" data-title="Hits and misses: Rashford emerges as Poch&#39;s main man" data-date="12-31 07:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-31 07:00</span>
          <span class="news-item-title">成功与失败：拉什福德成为波切蒂诺的头号得分手</span>
          <span class="news-item-title-en">Hits and misses: Rashford emerges as Poch's main man</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/videos/cqdj1770xlyeo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="诺丁汉森林在圣詹姆斯公园球场以 2-0 落后的情况下扳平比分，与纽卡斯尔联队上演了一场四球大战。" data-title="Nottingham Forest fight back to snatch draw against Newcastle" data-date="12-31 06:42" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-31 06:42</span>
          <span class="news-item-title">诺丁汉森林奋力反击，与纽卡斯尔战成平局</span>
          <span class="news-item-title-en">Nottingham Forest fight back to snatch draw against Newcastle</span>
          <span class="news-value-point">💡 诺丁汉森林在圣詹姆斯公园球场以 2-0 落后的情况下扳平比分，与纽卡斯尔联队上演了一场四球大战</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/videos/cm0rkxx0l85no?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="切尔西在波特曼路球场以 4-0 击败伊普斯维奇镇，摩根·罗杰斯以一记精彩的弧线射门攻入全场最佳进球，让主队继续垫底英超联赛。" data-title="Rogers scores stunner as Chelsea add to Ipswich&#39;s woes" data-date="12-31 06:36" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-31 06:36</span>
          <span class="news-item-title">罗杰斯攻入精彩进球，切尔西雪上加霜伊普斯维奇的困境</span>
          <span class="news-item-title-en">Rogers scores stunner as Chelsea add to Ipswich's woes</span>
          <span class="news-value-point">💡 切尔西在波特曼路球场以 4-0 击败伊普斯维奇镇，摩根·罗杰斯以一记精彩的弧线射门攻入全场最佳进球，让主队继续垫底英超联赛</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/videos/cq8j4kkkkrpzo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="大卫·布鲁克斯在12个月内打入了他在英超联赛的首粒进球，帮助伯恩茅斯在塞尔赫斯特公园球场以2-0的比分击败水晶宫，结束了各赛事七场不胜的颓势。" data-title="Brooks helps Bournemouth beat Crystal Palace to end winless run" data-date="12-31 06:33" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-31 06:33</span>
          <span class="news-item-title">布鲁克斯助伯恩茅斯击败水晶宫，终结不胜纪录</span>
          <span class="news-item-title-en">Brooks helps Bournemouth beat Crystal Palace to end winless run</span>
          <span class="news-value-point">💡 大卫·布鲁克斯在12个月内打入了他在英超联赛的首粒进球，帮助伯恩茅斯在塞尔赫斯特公园球场以2-0的比分击败水晶宫，结束了各赛事七场不胜的颓势</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/videos/c5gm3eeepypro?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="阿森纳在克拉文小屋球场上演逆转，以 2-1 击败富勒姆，在英超积分榜上领先 6 分，而富勒姆则遭遇四连败。" data-title="Arsenal extend lead at the top after fighting back to beat Fulham" data-date="12-31 06:28" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-31 06:28</span>
          <span class="news-item-title">阿森纳在逆转击败富勒姆后扩大了榜首领先优势</span>
          <span class="news-item-title-en">Arsenal extend lead at the top after fighting back to beat Fulham</span>
          <span class="news-value-point">💡 阿森纳在克拉文小屋球场上演逆转，以 2-1 击败富勒姆，在英超积分榜上领先 6 分，而富勒姆则遭遇四连败</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/videos/ckreg111019po?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="布伦特福德在英超联赛中以 3-1 的轻松比分战胜考文垂城，重燃了晋级欧洲赛场的希望。" data-title="Brentford get back to winning ways after beating Coventry" data-date="12-31 06:28" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-31 06:28</span>
          <span class="news-item-title">布伦特福德在击败考文垂后重返胜利轨道</span>
          <span class="news-item-title-en">Brentford get back to winning ways after beating Coventry</span>
          <span class="news-value-point">💡 布伦特福德在英超联赛中以 3-1 的轻松比分战胜考文垂城，重燃了晋级欧洲赛场的希望</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/videos/crkgv00eq2z2o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="马库斯·拉什福德打进了曼联本赛季最快的进球，帮助毛里西奥·波切蒂诺的球队在老特拉福德以 2-0 击败桑德兰，并自 5 月以来首次取得连胜。" data-title="Man Utd beat Sunderland to earn consecutive wins" data-date="12-31 06:28" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-31 06:28</span>
          <span class="news-item-title">曼联击败桑德兰，取得连胜</span>
          <span class="news-item-title-en">Man Utd beat Sunderland to earn consecutive wins</span>
          <span class="news-value-point">💡 马库斯·拉什福德打进了曼联本赛季最快的进球，帮助毛里西奥·波切蒂诺的球队在老特拉福德以 2-0 击败桑德兰，并自 5 月以来首次取得连胜</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/aston-villa-vs-liverpool/report/559614" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="利物浦在维拉公园球场上演惊天大逆转，以5-2的比分击败了10人应战的阿斯顿维拉，终结了对手13场不败的纪录。" data-title="Liverpool put five past 10-man Villa in astonishing turnaround" data-date="12-31 06:15" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-31 06:15</span>
          <span class="news-item-title">利物浦在令人惊叹的大逆转中以 5-0 击败 10 人应战的阿斯顿维拉</span>
          <span class="news-item-title-en">Liverpool put five past 10-man Villa in astonishing turnaround</span>
          <span class="news-value-point">💡 利物浦在维拉公园球场上演惊天大逆转，以5-2的比分击败了10人应战的阿斯顿维拉，终结了对手13场不败的纪录</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/ipswich-town-vs-chelsea/report/559620" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="切尔西以 4-0 大胜伊普斯维奇，圆满结束了表现有所提升的 12 月。" data-title="Chelsea rampage past managerless Ipswich" data-date="12-31 06:15" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-31 06:15</span>
          <span class="news-item-title">切尔西横扫无帅领军的伊普斯维奇</span>
          <span class="news-item-title-en">Chelsea rampage past managerless Ipswich</span>
          <span class="news-value-point">💡 切尔西以 4-0 大胜伊普斯维奇，圆满结束了表现有所提升的 12 月</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/aberdeen-vs-motherwell/report/558453" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在皮托德里球场进行的苏格兰足球超级联赛中，阿伯丁未能利用多一人优势，最终以 1-1 战平马瑟韦尔，后者顽强地拼得一分。" data-title="Motherwell hold off Aberdeen after Fadinger red card to earn a point" data-date="12-31 05:35" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-31 05:35</span>
          <span class="news-item-title">法丁格被罚下场后，马瑟韦尔顶住阿伯丁的攻势，艰难拿到一分</span>
          <span class="news-item-title-en">Motherwell hold off Aberdeen after Fadinger red card to earn a point</span>
          <span class="news-value-point">💡 在皮托德里球场进行的苏格兰足球超级联赛中，阿伯丁未能利用多一人优势，最终以 1-1 战平马瑟韦尔，后者顽强地拼得一分</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/manchester-united-vs-sunderland/report/559621" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼联以本赛季首次连续两场胜利结束了 2026 年，布鲁诺·费尔南德斯在 2-0 战胜桑德兰的比赛中破门得分，为自己此前罚失的点球“赎罪”。" data-title="Man Utd beat Sunderland to ease relegation fears" data-date="12-31 05:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-31 05:30</span>
          <span class="news-item-title">曼联击败桑德兰，缓解了降级担忧</span>
          <span class="news-item-title-en">Man Utd beat Sunderland to ease relegation fears</span>
          <span class="news-value-point">💡 曼联以本赛季首次连续两场胜利结束了 2026 年，布鲁诺·费尔南德斯在 2-0 战胜桑德兰的比赛中破门得分，为自己此前罚失的点球“赎罪”</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.ithome.com/1/050/412.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 31 日消息，广州日报本月报道，AI 短剧正越来越多地占据部分老年人的日常生活。有人每天观看四五个小时，有人刷到凌晨一两点。还有人把剧中的婆媳矛盾、家产争夺和“逆袭”情节带入现实，与家人产生隔阂。案例一：68 岁阿姨每天花四五个小时刷短剧68 岁的徐姨几年前从北方来到南方，帮忙照看孙辈。随着孙辈长大，电视被占用，她转向手机，看短剧的时间从每天一两个小时增至四五个小时。她曾向儿子展示一条 AI 短剧的宣传视频，暗示“婆婆被儿媳欺负”。儿子解释这是 AI 生成的，她却半信半疑。案例二：父亲把女儿当成剧中的“心机女”，女婿是图谋房车的“假想敌”博主张静（化名）的父亲退休后开始看短剧，至今约一年。前半年看的是真人短剧，后半年转向 AI 短剧。渐渐地，他分不清剧情和生活。在他眼里，" data-title="“我爸刷 AI 短剧刷魔怔了”：父亲把亲女儿当“心机女”、把女婿当“抢房贼”" data-date="12-31 16:40" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-31 16:40</span>
          <span class="news-item-title">“我爸刷 AI 短剧刷魔怔了”：父亲把亲女儿当“心机女”、把女婿当“抢房贼”</span>
          <span class="news-value-point">💡 IT之家 12 月 31 日消息，广州日报本月报道，AI 短剧正越来越多地占据部分老年人的日常生活</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/050/404.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 31 日消息，网络安全机构 iVerify 于当地时间 12 月 29 日发布报告，披露了一种名为 P7 的 iPhone 窃密软件。该软件利用图像隐写技术，将命令与控制（C2）服务器地址藏在耐克、Facebook、Telegram 等品牌 Logo 的图片像素中，以逃避安全检测。iVerify 根据 12 月下旬监测到的网络流量估算，相关攻击活动已波及全球 90 多个国家和地区的数千台 iPhone，涉及越南、墨西哥、菲律宾、埃及、法国、德国等地。与将服务器地址直接写入代码的早期版本不同，新版 P7 可从公共云存储下载图片并读取其中隐藏的信息，攻击者无需更新恶意软件本身即可更换服务器，增加了安全封堵的难度。研究人员发现，这些图片存放在亚马逊 AWS、阿里云、腾讯云的 2" data-title="品牌 Logo 暗藏玄机：苹果 iPhone 窃密软件 P7 新变种曝光，可窃取密码与微信消息" data-date="12-31 16:36" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-31 16:36</span>
          <span class="news-item-title">品牌 Logo 暗藏玄机：苹果 iPhone 窃密软件 P7 新变种曝光，可窃取密码与微信消息</span>
          <span class="news-value-point">💡 IT之家 12 月 31 日消息，网络安全机构 iVerify 于当地时间 12 月 29 日发布报告，披露了一种名为 P7 的 iPhone …</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/050/403.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 31 日消息，日前有多名网友 / 博主爆料称，等了 N 年的微信聊天记录云端备份终于来了，微信 iOS 版现已开始灰度测试全新的聊天记录云端备份功能。腾讯 2026 年第三季度财报显示，微信及 WeChat 合并月活跃账户数已达 14.49 亿。随着微信用户量越来越庞大，如果云备份功能付费，你愿意花钱使用吗？值得一提的是，腾讯客服今日表示，微信暂无聊天记录付费云存储功能，iOS 版正小范围测试同步到本人 iCloud。但IT之家发现，腾讯客服提到的功能路径为“我 &gt; 设置＞聊天记录管理＞同步到 iCloud”，和灰测的“云备份”路径“我 &gt; 设置＞云备份”并不相同。一时间，关于微信是否由自己提供云备份服务显得有些扑朔迷离，IT之家将关注后续进展。大家在IT之家微信号回复“" data-title="投票：微信被曝灰测聊天记录云备份，如果付费你愿意吗？" data-date="12-31 16:27" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-31 16:27</span>
          <span class="news-item-title">投票：微信被曝灰测聊天记录云备份，如果付费你愿意吗？</span>
          <span class="news-value-point">💡 IT之家 12 月 31 日消息，日前有多名网友 / 博主爆料称，等了 N 年的微信聊天记录云端备份终于来了，微信 iOS 版现已开始灰度测试全…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-31/10757995.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新社重庆12月31日电 (张旭)重庆市、湖南省、中国国家铁路集团有限公司2026年12月31日共同举行新建黔江至吉首高速铁路(黔吉高铁)开工活动，标志着这条高铁正式迈入施工建设阶段。建成后，重庆至长沙铁路运行时间有望普遍缩短至4小时以内。" data-title="黔吉高铁开工 重庆至长沙有望4小时内通达" data-date="12-31 16:19" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-31 16:19</span>
          <span class="news-item-title">黔吉高铁开工 重庆至长沙有望4小时内通达</span>
          <span class="news-value-point">💡 中新社重庆12月31日电 (张旭)重庆市、湖南省、中国国家铁路集团有限公司2026年12月31日共同举行新建黔江至吉首高速铁路(黔吉高铁)开工活…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/050/399.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 31 日消息，长光辰芯今日宣布，推出首款面向专业影像应用的低功耗高动态范围 5200 万像素 M43 画幅 CMOS 图像传感器 GCINE2252。GCINE2252 光学尺寸为 4/3 英寸，像素分辨率为 52MP (8368x6276)，在 8K 模式（16:9）下，可获得 8K 30fps 的视频输出；在 4K 模式（16:9）下，可以获得 4K 120fps 的高速视频输出。同时，在片门全开的情况，可以获得 5200 万像素的高分辨率图像和 1200 万像素 80fps 的视频图像输出。GCINE2252 采用双增益（Dual conversion gain, DCG）2.15um 像素设计，通过一次曝光得到的两帧图像并进行片上合成，获得一帧高动态范围的图像，以" data-title="长光辰芯发布首款面向专业影像 5200 万像素 M43 画幅 CMOS，支持 8K 30fps、4K 120fps 视频输出" data-date="12-31 16:17" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-31 16:17</span>
          <span class="news-item-title">长光辰芯发布首款面向专业影像 5200 万像素 M43 画幅 CMOS，支持 8K 30fps、4K 120fps 视频输出</span>
          <span class="news-value-point">💡 IT之家 12 月 31 日消息，长光辰芯今日宣布，推出首款面向专业影像应用的低功耗高动态范围 5200 万像素 M43 画幅 CMOS 图像传…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-31/10758003.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="元旦假期临近，到黑龙江赏冰玩雪的游客明显增多，铁路、民航、公路都将迎来大客流。运力够不够、路上顺不顺畅，是大家最关心的。" data-title="赏冰玩雪、多城打卡 元旦假期多地升级出行保障" data-date="12-31 16:17" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-31 16:17</span>
          <span class="news-item-title">赏冰玩雪、多城打卡 元旦假期多地升级出行保障</span>
          <span class="news-value-point">💡 元旦假期临近，到黑龙江赏冰玩雪的游客明显增多，铁路、民航、公路都将迎来大客流</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/darts/news/12040/13628631/world-darts-championship-gary-anderson-ross-smith-alan-soutar-and-ryan-joyce-vying-for-place-in-the-final" target="_blank" rel="noopener" data-cat="zonghe" data-summary="虽然卢克·利特勒（Luke Littler）和卢克·汉弗莱斯（Luke Humphries）仍有望在世界飞镖锦标赛半决赛中相遇，但抽签的另一半却发生了戏剧性的变化。" data-title="Why wide-open draw will create surprise World Championship finalist" data-date="12-31 16:10" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-31 16:10</span>
          <span class="news-item-title">为什么抽签结果如此开放，会产生令人惊喜的世界锦标赛决赛选手</span>
          <span class="news-item-title-en">Why wide-open draw will create surprise World Championship finalist</span>
          <span class="news-value-point">💡 虽然卢克·利特勒（Luke Littler）和卢克·汉弗莱斯（Luke Humphries）仍有望在世界飞镖锦标赛半决赛中相遇，但抽签的另一半却…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/cricket/news/12040/13628837/asa-tribe-england-batter-reveals-he-was-at-risk-of-losing-some-sight-before-emergency-surgery-on-christmas-eve-during-tour-of-south-africa" target="_blank" rel="noopener" data-cat="zonghe" data-summary="英格兰击球手阿萨·特里布（Asa Tribe）透露，在南非巡回赛期间，他在平安夜接受紧急手术之前，曾面临视力部分丧失的风险。" data-title="Tribe reveals he was at risk of losing some sight before emergency surgery" data-date="12-31 16:00" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-31 16:00</span>
          <span class="news-item-title">特里布透露，在接受紧急手术之前，他面临着视力部分丧失的风险。</span>
          <span class="news-item-title-en">Tribe reveals he was at risk of losing some sight before emergency surgery</span>
          <span class="news-value-point">💡 英格兰击球手阿萨·特里布（Asa Tribe）透露，在南非巡回赛期间，他在平安夜接受紧急手术之前，曾面临视力部分丧失的风险</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-31/10757969.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网恩施12月31日电(税浪 黄丽娟 付林)隆冬时节，从巴东县城驱车约25公里，海拔攀升至1200米，信陵镇土店子村便掩映在山间薄雾之中。错落民居保留着青瓦泥墙的土家风貌，缕缕炊烟缓缓升起，冬日山村宁静而祥和。" data-title="湖北巴东土店子：青瓦泥墙焕新颜 烟火气里见和美" data-date="12-31 15:40" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-31 15:40</span>
          <span class="news-item-title">湖北巴东土店子：青瓦泥墙焕新颜 烟火气里见和美</span>
          <span class="news-value-point">💡 中新网恩施12月31日电(税浪 黄丽娟 付林)隆冬时节，从巴东县城驱车约25公里，海拔攀升至1200米，信陵镇土店子村便掩映在山间薄雾之中</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-31/10757970.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网成都12月31日电(记者刘忠俊 王鹏)记者12月31日从中国铁路成都局集团有限公司成都车站获悉，2027年元旦假期铁路运输期限为2026年12月31日至2027年1月4日，共5天，全站预计发送旅客209.2万人次。假期里，成都东站将于12月31日和2027年1月3日开启通宵运营模式，接驳的市政交通地铁等同步延长运营时间、加密班次。" data-title="四川：铁路成都车站元旦假期预计发送旅客209.2万人次" data-date="12-31 15:40" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-31 15:40</span>
          <span class="news-item-title">四川：铁路成都车站元旦假期预计发送旅客209.2万人次</span>
          <span class="news-value-point">💡 中新网成都12月31日电(记者刘忠俊 王鹏)记者12月31日从中国铁路成都局集团有限公司成都车站获悉，2027年元旦假期铁路运输期限为2026年…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-31/10757947.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网广州12月31日电 (记者 程景伟)据爱达邮轮消息，第二艘国产大型邮轮、“岭南之船”爱达·花城号2026年12月30日从广州南沙国际邮轮母港起航，搭载近4800名宾客，开启为期4天3晚的香港跨年过夜航次。该邮轮已于2026年12月31日抵达香港启德邮轮码头，将于2027年1月1日启程返回广州，预计次日抵达南沙国际邮轮母港。" data-title="第二艘国产大型邮轮搭载近4800名宾客赴香港跨年" data-date="12-31 15:30" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-31 15:30</span>
          <span class="news-item-title">第二艘国产大型邮轮搭载近4800名宾客赴香港跨年</span>
          <span class="news-value-point">💡 中新网广州12月31日电 (记者 程景伟)据爱达邮轮消息，第二艘国产大型邮轮、“岭南之船”爱达·花城号2026年12月30日从广州南沙国际邮轮母…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-31/10757939.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网吉林12月31日电 题：吉林“乌拉满族过大年”启幕 百年老街上演热闹年俗" data-title="吉林“乌拉满族过大年”启幕 百年老街上演热闹年俗" data-date="12-31 15:28" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-31 15:28</span>
          <span class="news-item-title">吉林“乌拉满族过大年”启幕 百年老街上演热闹年俗</span>
          <span class="news-value-point">💡 中新网吉林12月31日电 题：吉林“乌拉满族过大年”启幕 百年老街上演热闹年俗</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-31/10757938.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网银川12月31日电 (记者 于晶)12月31日，记者从“开局起步‘十五五’建设美丽新宁夏”自治区级专项规划解读系列新闻发布会第十场获悉，“十五五”期间，宁夏将对标高于全国“15分钟健身圈”的标准，打造城市“10分钟健身圈”，让居民步行十分钟内即可抵达公共健身场地。" data-title="宁夏“十五五”打造城市“10分钟健身圈”" data-date="12-31 15:27" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-31 15:27</span>
          <span class="news-item-title">宁夏“十五五”打造城市“10分钟健身圈”</span>
          <span class="news-value-point">💡 中新网银川12月31日电 (记者 于晶)12月31日，记者从“开局起步‘十五五’建设美丽新宁夏”自治区级专项规划解读系列新闻发布会第十场获悉，“…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/cricket/news/12040/13628819/australia-coach-urges-steve-smith-to-play-on-amid-retirement-rumours-says-nathan-lyon-in-plans-for-india-test-tour" target="_blank" rel="noopener" data-cat="zonghe" data-summary="在传出这位伟大击球手正在考虑退役的传闻后，澳大利亚主教练安德鲁·麦克唐纳（Andrew McDonald）敦促史蒂夫·史密斯（Steve Smith）继续参赛。" data-title="Australia coach urges Smith to play on - and says Lyon &#39;in plans&#39; for India" data-date="12-31 15:20" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-31 15:20</span>
          <span class="news-item-title">澳大利亚主教练敦促史密斯继续参赛，并表示里昂“在对阵印度的计划中”</span>
          <span class="news-item-title-en">Australia coach urges Smith to play on - and says Lyon 'in plans' for India</span>
          <span class="news-value-point">💡 在传出这位伟大击球手正在考虑退役的传闻后，澳大利亚主教练安德鲁·麦克唐纳（Andrew McDonald）敦促史蒂夫·史密斯（Steve Smi…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-31/10757881.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新社雅加达12月31日电 (记者 李志全)印度尼西亚东爪哇省附近海域2026年12月31日上午发生6.8级地震，震感波及东爪哇省、中爪哇省、日惹特区及巴厘岛等地。目前，地震已造成多处建筑受损，15趟列车临时停运，暂无人员伤亡报告。" data-title="印尼东爪哇附近海域发生6.8级地震" data-date="12-31 15:19" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-31 15:19</span>
          <span class="news-item-title">印尼东爪哇附近海域发生6.8级地震</span>
          <span class="news-value-point">💡 中新社雅加达12月31日电 (记者 李志全)印度尼西亚东爪哇省附近海域2026年12月31日上午发生6.8级地震，震感波及东爪哇省、中爪哇省、日…</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-31 16:42（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
