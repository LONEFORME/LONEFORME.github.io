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
      <span>2026-12-19 21:28 抓取更新</span>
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
  <div class="ov-item"><span class="ov-num">7</span><span class="ov-label">独立信源</span></div>
  <div class="ov-item"><span class="ov-num">4</span><span class="ov-label">覆盖频道</span></div>
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×22 · 天空体育×15</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.chinanews.com.cn/gn/2026/12-19/10751774.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网南宁12月19日电(陈秋霞 肖晴 韦丽莉)从基层卫生立法到生态环保监督，今年以来，广西人大通过网络话题宣传，把履职现场变为传播现场，让人大立法、监督工作与公众的距离更近。两项活动累计推出报道397篇(条)，全网阅读量超3.3亿次。" data-title="广西人大网络宣传 “破圈” 立法监督更接地气" data-date="12-19 21:24" data-source="中国新闻网">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
        <span class="hero-featured-date">🕒 12-19 21:24</span>
      </div>
      <h2 class="hero-featured-title">广西人大网络宣传 “破圈” 立法监督更接地气</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.chinanews.com.cn/sh/2026/12-19/10751791.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="中新网肇庆12月19日电 (记者 蔡敏婕)广东省肇庆市启动中小学人工智能教育全覆盖项目，计划2027年起，该市中小学全面开设人工智能通识课，构建“小学感知体验、初中理解应用、高中设计创造”的梯度培养体系，用两到三年时间推进中小学人工智能教育全覆盖。" data-title="破解县域资源短板 广东肇庆铺开中小学AI教育" data-date="12-19 21:17" data-source="中国新闻网">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
      </div>
      <p class="hero-sub-title">破解县域资源短板 广东肇庆铺开中小学AI教育</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/football/leeds-united-vs-fulham/live/559599" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Leeds vs Fulham LIVE!" data-title="Leeds vs Fulham LIVE!" data-date="12-19 21:00" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">利兹联对富勒姆直播！</p>
    </a>
    <a class="hero-sub-card" href="https://www.nytimes.com/2026/12/19/us/politics/supreme-court-memo-dobbs-leak-doj.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="法院的担忧如此之大，以至于迫使检察官限制提问，并聘请了自己的外部律师。" data-title="Supreme Court Memo on Dobbs Leak Inquiry Shows Battle With Justice Dept." data-date="12-19 21:27" data-source="纽约时报">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
      </div>
      <p class="hero-sub-title">最高法院关于多布斯案泄密调查的备忘录显示其与司法部的争执</p>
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
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-19/10751774.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网南宁12月19日电(陈秋霞 肖晴 韦丽莉)从基层卫生立法到生态环保监督，今年以来，广西人大通过网络话题宣传，把履职现场变为传播现场，让人大立法、监督工作与公众的距离更近。两项活动累计推出报道397篇(条)，全网阅读量超3.3亿次。" data-title="广西人大网络宣传 “破圈” 立法监督更接地气" data-date="12-19 21:24" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-19 21:24</span>
          <span class="news-item-title">广西人大网络宣传 “破圈” 立法监督更接地气</span>
          <span class="news-value-point">💡 中新网南宁12月19日电(陈秋霞 肖晴 韦丽莉)从基层卫生立法到生态环保监督，今年以来，广西人大通过网络话题宣传，把履职现场变为传播现场，让人大…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-19/10751792.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网福州12月19日电 (叶秋云)《两岸冠籍同宗同名聚落》书籍揭幕发布仪式19日在福建福州举行。作为大陆首部全面系统研究两岸冠籍同宗同名聚落地名历史渊源的学术著作，该书为闽台历史渊源、家族迁徙和地名文化研究提供资料基础。" data-title="学术著作《两岸冠籍同宗同名聚落》在福州发布" data-date="12-19 21:17" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-19 21:17</span>
          <span class="news-item-title">学术著作《两岸冠籍同宗同名聚落》在福州发布</span>
          <span class="news-value-point">💡 中新网福州12月19日电 (叶秋云)《两岸冠籍同宗同名聚落》书籍揭幕发布仪式19日在福建福州举行</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-19/10751787.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="东观军情 | 一边喊缺钱 一边扩舰队：日本打的什么算盘？" data-title="一边喊缺钱 一边扩舰队：日本打的什么算盘？" data-date="12-19 20:59" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-19 20:59</span>
          <span class="news-item-title">一边喊缺钱 一边扩舰队：日本打的什么算盘？</span>
          <span class="news-value-point">💡 东观军情 | 一边喊缺钱 一边扩舰队：日本打的什么算盘</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-19/10751785.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="当地时间12月18日下午，日本政府通过内阁决议确定新版“安保三文件”，日本民众自发在首相官邸前举行多场集会。" data-title="大量日本民众举行集会反对通过新版“安保三文件”" data-date="12-19 20:56" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-19 20:56</span>
          <span class="news-item-title">大量日本民众举行集会反对通过新版“安保三文件”</span>
          <span class="news-value-point">💡 当地时间12月18日下午，日本政府通过内阁决议确定新版“安保三文件”，日本民众自发在首相官邸前举行多场集会</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-19/10751779.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="历史上，日本军国主义曾给中国、亚洲乃至世界带来深重灾难，80多年过去了，日本执政当局仍在竭力否认和美化侵略历史，妄图为军国主义招魂，妄图摆脱所谓“战后束缚”。" data-title="日本推动在菲律宾建“神风特攻队”纪念设施 以“和平”之名美化侵略" data-date="12-19 20:55" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-19 20:55</span>
          <span class="news-item-title">日本推动在菲律宾建“神风特攻队”纪念设施 以“和平”之名美化侵略</span>
          <span class="news-value-point">💡 历史上，日本军国主义曾给中国、亚洲乃至世界带来深重灾难，80多年过去了，日本执政当局仍在竭力否认和美化侵略历史，妄图为军国主义招魂，妄图摆脱所谓…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-19/10751763.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="全球媒体聚焦丨西班牙媒体从海外“中国热”看中国软实力提升" data-title="西班牙媒体从海外“中国热”看中国软实力提升" data-date="12-19 20:36" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-19 20:36</span>
          <span class="news-item-title">西班牙媒体从海外“中国热”看中国软实力提升</span>
          <span class="news-value-point">💡 全球媒体聚焦丨西班牙媒体从海外“中国热”看中国软实力提升</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-19/10751748.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网福州12月19日电 (郑江洛)由福州市台湾同胞联谊会主办的“青春聚榕城 同心促融合”在榕高校台生座谈交流活动19日在福州举行，来自福建师范大学、福建医科大学等高校的40名台湾学子与在榕就业创业台青代表等50余人参加。" data-title="在榕高校台生座谈交流活动在福州举行" data-date="12-19 20:31" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-19 20:31</span>
          <span class="news-item-title">在榕高校台生座谈交流活动在福州举行</span>
          <span class="news-value-point">💡 中新网福州12月19日电 (郑江洛)由福州市台湾同胞联谊会主办的“青春聚榕城 同心促融合”在榕高校台生座谈交流活动19日在福州举行，来自福建师范…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-19/10751745.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网西安12月19日电 (记者 阿琳娜)由西北大学主办的地球与行星科学前沿及学科发展战略论坛19日在西安举行。来自全国各地的地学领域两院院士、顶尖专家共180余位，围绕地球与行星科学前沿重大科学问题、地球科学发展战略、地学高等教育改革与拔尖创新人才培养等开展深入研讨，共谋中国地球与行星科学高质量发展大计。论坛开幕式上，西北大学地球与行星科学学院正式揭牌成立。" data-title="地球与行星科学前沿及学科发展战略论坛在西安举行" data-date="12-19 20:27" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-19 20:27</span>
          <span class="news-item-title">地球与行星科学前沿及学科发展战略论坛在西安举行</span>
          <span class="news-value-point">💡 中新网西安12月19日电 (记者 阿琳娜)由西北大学主办的地球与行星科学前沿及学科发展战略论坛19日在西安举行</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-19/10751683.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="2026年12月13日至16日，国家主席习近平应邀赴美国出席二十国集团(G20)领导人第二十一次峰会，并发表重要讲话。" data-title="全球洞察丨瑞典学者：中国践行大国担当 推动与各国互利共赢" data-date="12-19 20:22" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-19 20:22</span>
          <span class="news-item-title">全球洞察丨瑞典学者：中国践行大国担当 推动与各国互利共赢</span>
          <span class="news-value-point">💡 2026年12月13日至16日，国家主席习近平应邀赴美国出席二十国集团(G20)领导人第二十一次峰会，并发表重要讲话</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-19/10751720.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网广州12月19日电 (记者 王坚)第八届国际科技创新学术交流大会(IAECST2026)19日在广州举行。会上，《中国国际学术会议发展蓝皮书2026》(简称《蓝皮书2026》)正式发布。" data-title="中国国际学术会议发展蓝皮书2026发布 解码学术会议影响力" data-date="12-19 19:49" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-19 19:49</span>
          <span class="news-item-title">中国国际学术会议发展蓝皮书2026发布 解码学术会议影响力</span>
          <span class="news-value-point">💡 中新网广州12月19日电 (记者 王坚)第八届国际科技创新学术交流大会(IAECST2026)19日在广州举行</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-19/10751714.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月19日电 二十国集团领导人第二十一次峰会期间以及结束后，多位与会领导人纷纷在社交账号发布与习近平主席的互动细节。美国总统特朗普、欧洲理事会主席科斯塔、欧盟委员会主席冯德莱恩、法国总统马克龙、巴西总统卢拉、墨西哥总统辛鲍姆、韩国总统李在明、印度总理莫迪、土耳其总统埃尔多安、肯尼亚总统鲁托、荷兰首相耶滕等纷纷发帖介绍相关情况。有海外网友评论称：“看到本国领导人和习主席的合影，我也跟着高兴了起来。”" data-title="G20多位领导人发帖晒与习近平互动细节，海外网友称“跟着高兴”" data-date="12-19 19:10" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-19 19:10</span>
          <span class="news-item-title">G20多位领导人发帖晒与习近平互动细节，海外网友称“跟着高兴”</span>
          <span class="news-value-point">💡 中新网12月19日电 二十国集团领导人第二十一次峰会期间以及结束后，多位与会领导人纷纷在社交账号发布与习近平主席的互动细节</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/19/us/politics/justice-department-trump-blanche.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="没有什么比特朗普总统决心击败对其日益增多的宠爱建设项目所面临的法律挑战更能鲜明地体现他的亲力亲为的作风了。" data-title="At the Justice Dept., the Client Is Always Right. The Client Is Still Donald Trump." data-date="12-19 18:01" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-19 18:01</span>
          <span class="news-item-title">在司法部，客户永远是对的。客户仍然是唐纳德·特朗普。</span>
          <span class="news-item-title-en">At the Justice Dept., the Client Is Always Right. The Client Is Still Donald Trump.</span>
          <span class="news-value-point">💡 没有什么比特朗普总统决心击败对其日益增多的宠爱建设项目所面临的法律挑战更能鲜明地体现他的亲力亲为的作风了</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/19/nyregion/tisch-mamdani-liang-crime.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="局长杰西卡·蒂施（Jessica Tisch）对联邦政府介入两起地铁犯罪案件的支持似乎与佐兰·马姆达尼（Zohran Mamdani）市长的意愿背道而驰，但他有理由支持她。" data-title="As Tisch Steps Up Anti-Crime Rhetoric, Mamdani Gives Tacit Backing" data-date="12-19 16:00" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-19 16:00</span>
          <span class="news-item-title">随着蒂施加强反犯罪言论，马姆达尼给予默许支持</span>
          <span class="news-item-title-en">As Tisch Steps Up Anti-Crime Rhetoric, Mamdani Gives Tacit Backing</span>
          <span class="news-value-point">💡 局长杰西卡·蒂施（Jessica Tisch）对联邦政府介入两起地铁犯罪案件的支持似乎与佐兰·马姆达尼（Zohran Mamdani）市长的意愿…</span>
        </a>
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
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-19/10751791.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="中新网肇庆12月19日电 (记者 蔡敏婕)广东省肇庆市启动中小学人工智能教育全覆盖项目，计划2027年起，该市中小学全面开设人工智能通识课，构建“小学感知体验、初中理解应用、高中设计创造”的梯度培养体系，用两到三年时间推进中小学人工智能教育全覆盖。" data-title="破解县域资源短板 广东肇庆铺开中小学AI教育" data-date="12-19 21:17" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-19 21:17</span>
          <span class="news-item-title">破解县域资源短板 广东肇庆铺开中小学AI教育</span>
          <span class="news-value-point">💡 中新网肇庆12月19日电 (记者 蔡敏婕)广东省肇庆市启动中小学人工智能教育全覆盖项目，计划2027年起，该市中小学全面开设人工智能通识课，构建…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-19/10751762.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="中新网上海12月19日电 (杨硕 李姝征)2026浦东国际人才港论坛19日在上海张江科学会堂举行。论坛围绕青年创新创业、人工智能、集成电路等话题展开交流，多位创业者结合企业实践，分享浦东在产业协同、人才服务和创业空间等方面的探索。" data-title="上海浦东持续构建人才创新生态 助力青年创新创业" data-date="12-19 20:35" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-19 20:35</span>
          <span class="news-item-title">上海浦东持续构建人才创新生态 助力青年创新创业</span>
          <span class="news-value-point">💡 中新网上海12月19日电 (杨硕 李姝征)2026浦东国际人才港论坛19日在上海张江科学会堂举行</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-19/10751753.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="中新社上海12月19日电 12月19日，中共中央政治局委员、外交部长王毅在上海会见来华出席世界人工智能合作组织理事会全体会议的肯尼亚内阁首席部长兼外长穆达瓦迪。" data-title="王毅会见肯尼亚内阁首席部长兼外长穆达瓦迪" data-date="12-19 20:21" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-19 20:21</span>
          <span class="news-item-title">王毅会见肯尼亚内阁首席部长兼外长穆达瓦迪</span>
          <span class="news-value-point">💡 中新社上海12月19日电 12月19日，中共中央政治局委员、外交部长王毅在上海会见来华出席世界人工智能合作组织理事会全体会议的肯尼亚内阁首席部长…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-19/10751743.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="中新社上海12月19日电 12月19日，中共中央政治局委员、外交部长王毅在上海出席世界人工智能合作组织理事会全体会议并致辞。" data-title="王毅出席世界人工智能合作组织理事会全体会议" data-date="12-19 20:20" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-19 20:20</span>
          <span class="news-item-title">王毅出席世界人工智能合作组织理事会全体会议</span>
          <span class="news-value-point">💡 中新社上海12月19日电 12月19日，中共中央政治局委员、外交部长王毅在上海出席世界人工智能合作组织理事会全体会议并致辞</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/data-centers/firm-plans-to-turn-self-storage-sites-into-tiny-ai-data-centers-with-microsoft-partnership-residents-protest-proposed-sites-as-developer-says-projects-are-solely-for-that-local-community" target="_blank" rel="noopener" data-cat="keji" data-summary="美国最大的自助仓储运营商与微软合作，将其 347 个网点改造成微型数据中心。" data-title="Firm plans to turn 347 self-storage sites into tiny AI data centers with Microsoft partnership" data-date="12-19 20:20" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-19 20:20</span>
          <span class="news-item-title">该公司计划与微软合作，将347个自助仓储点改造成小型人工智能数据中心</span>
          <span class="news-item-title-en">Firm plans to turn 347 self-storage sites into tiny AI data centers with Microsoft partnership</span>
          <span class="news-value-point">💡 美国最大的自助仓储运营商与微软合作，将其 347 个网点改造成微型数据中心</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/044/595.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 19 日消息，12 月 19 日，以 “万物生” 为主题的北京人形全球生态伙伴大会暨品牌焕新发布在北京北人亦创国际会展中心开幕，最新款轮式人形机器人天轶 3.0 发布。产品定位上，天轶 3.0 面向工业制造、物流仓储、电力运检、科研实验等真实产业场景，主打高可靠性、强操作能力、低部署门槛与规模化交付能力，被定位为支撑具身智能从演示验证走向常态化产业作业的核心本体产品。IT之家查询获悉，该机单臂最高负载 11kg，全空间作业覆盖 2 米，平均无故障工作时间达千小时级。同时搭配开箱即用的开物工具链与自主标定方案，大幅降低产业场景部署门槛。同期技术发布方面，北京人形 CTO 唐剑在会上发布 Pelican-VL 3.0、TG-WGI、Pelican-Unify 2.0 三项技术" data-title="北京人形发布最新款轮式人形机器人天轶 3.0，平均无故障工作时间达千小时级" data-date="12-19 20:04" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-19 20:04</span>
          <span class="news-item-title">北京人形发布最新款轮式人形机器人天轶 3.0，平均无故障工作时间达千小时级</span>
          <span class="news-value-point">💡 IT之家 12 月 19 日消息，12 月 19 日，以 “万物生” 为主题的北京人形全球生态伙伴大会暨品牌焕新发布在北京北人亦创国际会展中心开…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/video-games/pc-gaming/open-source-tool-brings-multi-threaded-physx-effects-to-amd-and-intel-gaming-pcs-boosts-metro-last-light-to-245-fps-and-beats-gpu-acceleration" target="_blank" rel="noopener" data-cat="keji" data-summary="名为UnhobbleX的新开源工具为经典PhysX PC游戏解锁了多线程CPU支持。它让使用AMD和英特尔系统的玩家有机会以原汁原味的方式畅玩《蝙蝠侠：阿卡姆疯人院》等游戏，并且还能提升" data-title="Open-source tool brings multi-threaded PhysX effects to AMD and Intel gaming PCs" data-date="12-19 19:55" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-19 19:55</span>
          <span class="news-item-title">开源工具为AMD和英特尔游戏电脑带来多线程PhysX效果</span>
          <span class="news-item-title-en">Open-source tool brings multi-threaded PhysX effects to AMD and Intel gaming PCs</span>
          <span class="news-value-point">💡 名为UnhobbleX的新开源工具为经典PhysX PC游戏解锁了多线程CPU支持</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/gpus/free-open-source-tool-revives-nvidia-gaming-laptops-stuck-at-210-mhz-with-impossible-752w-power-readings-workaround-needs-no-gpu-flashing-one-owners-game-went-from-15-27-fps-to-69-115-fps" target="_blank" rel="noopener" data-cat="keji" data-summary="一款免费的 GitHub 工具通过规避错误的功耗读数，使英伟达 GeForce 笔记本电脑 GPU 的频率再次停留在 210 MHz。" data-title="Free open-source tool revives Nvidia gaming laptops stuck at 210 MHz with impossible 752W power readings" data-date="12-19 19:05" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-19 19:05</span>
          <span class="news-item-title">一款免费的开源工具让卡在 210 MHz 的英伟达游戏笔记本电脑起死回生，并显示出不可能的 752W 功耗读数</span>
          <span class="news-item-title-en">Free open-source tool revives Nvidia gaming laptops stuck at 210 MHz with impossible 752W power readings</span>
          <span class="news-value-point">💡 一款免费的 GitHub 工具通过规避错误的功耗读数，使英伟达 GeForce 笔记本电脑 GPU 的频率再次停留在 210 MHz</span>
        </a>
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
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.skysports.com/football/leeds-united-vs-fulham/live/559599" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Leeds vs Fulham LIVE!" data-title="Leeds vs Fulham LIVE!" data-date="12-19 21:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-19 21:00</span>
          <span class="news-item-title">利兹联对富勒姆直播！</span>
          <span class="news-item-title-en">Leeds vs Fulham LIVE!</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/bournemouth-vs-coventry-city/live/559595" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Bournemouth vs Coventry team news LIVE!" data-title="Bournemouth vs Coventry team news LIVE!" data-date="12-19 21:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-19 21:00</span>
          <span class="news-item-title">伯恩茅斯对阵考文垂球队资讯直播！</span>
          <span class="news-item-title-en">Bournemouth vs Coventry team news LIVE!</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/manchester-city-vs-hull-city/live/559601" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Man City vs Hull City LIVE!" data-title="Man City vs Hull City LIVE!" data-date="12-19 21:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-19 21:00</span>
          <span class="news-item-title">曼城对阵赫尔城直播！</span>
          <span class="news-item-title-en">Man City vs Hull City LIVE!</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/watch/video/13625591/brentford-vs-newcastle-why-dango-outtara-goal-was-allowed-to-stand-after-var-check" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="《足球周六》的嘉宾们讨论了布伦特福德对阵纽卡斯尔的开场进球，前英超裁判迈克·迪恩解释了为什么该进球被判有效。" data-title="&#39;It&#39;s mutual holding&#39; - Why Brentford opener vs Newcastle was allowed to stand" data-date="12-19 20:42" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-19 20:42</span>
          <span class="news-item-title">“这是相互抱持”——为什么布伦特福德对纽卡斯尔的开场球被允许有效</span>
          <span class="news-item-title-en">'It's mutual holding' - Why Brentford opener vs Newcastle was allowed to stand</span>
          <span class="news-value-point">💡 《足球周六》的嘉宾们讨论了布伦特福德对阵纽卡斯尔的开场进球，前英超裁判迈克·迪恩解释了为什么该进球被判有效</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/birmingham-city-vs-west-ham-united/live/560750" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Mavropanos again! West Ham lead at Birmingham LIVE!" data-title="Mavropanos again! West Ham lead at Birmingham LIVE!" data-date="12-19 19:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-19 19:30</span>
          <span class="news-item-title">又是马夫罗帕诺斯！西汉姆联在伯明翰客场直播中领先！</span>
          <span class="news-item-title-en">Mavropanos again! West Ham lead at Birmingham LIVE!</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/brentford-vs-newcastle-united/live/559596" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Ten-man Brentford hit post after Barnes leveller for Newcastle LIVE!" data-title="Ten-man Brentford hit post after Barnes leveller for Newcastle LIVE!" data-date="12-19 19:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-19 19:00</span>
          <span class="news-item-title">布伦特福德十人应战，巴恩斯为纽卡斯尔扳平比分后，布伦特福德射中门柱！直播中！</span>
          <span class="news-item-title-en">Ten-man Brentford hit post after Barnes leveller for Newcastle LIVE!</span>
        </a>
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
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.nytimes.com/2026/12/19/us/politics/supreme-court-memo-dobbs-leak-doj.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="法院的担忧如此之大，以至于迫使检察官限制提问，并聘请了自己的外部律师。" data-title="Supreme Court Memo on Dobbs Leak Inquiry Shows Battle With Justice Dept." data-date="12-19 21:27" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-19 21:27</span>
          <span class="news-item-title">最高法院关于多布斯案泄密调查的备忘录显示其与司法部的争执</span>
          <span class="news-item-title-en">Supreme Court Memo on Dobbs Leak Inquiry Shows Battle With Justice Dept.</span>
          <span class="news-value-point">💡 法院的担忧如此之大，以至于迫使检察官限制提问，并聘请了自己的外部律师</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-19/10751771.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网天津12月19日电 (记者 周亚强)2026天津市冬季文旅活动发布会19日在天津举行。活动以“冬日暖阳 津味绵长”为主题，推出“冬之韵、冬之趣、冬之雪、冬之味”四大系列500余项重点活动，并发布“津夜有约”跨年系列活动。" data-title="天津发布2026冬季文旅活动 四大系列500余项点亮冬日" data-date="12-19 21:24" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-19 21:24</span>
          <span class="news-item-title">天津发布2026冬季文旅活动 四大系列500余项点亮冬日</span>
          <span class="news-value-point">💡 中新网天津12月19日电 (记者 周亚强)2026天津市冬季文旅活动发布会19日在天津举行</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/desktops/mini-pcs/upgrade-to-a-mini-pc-and-save-on-space-and-power-choose-from-acemagic-beelink-geekom-gmktec-and-minisforum" target="_blank" rel="noopener" data-cat="zonghe" data-summary="趁着节日，选购一款超值迷你电脑，升级您的配置。" data-title="Upgrade to a Mini PC and save on space and power" data-date="12-19 21:20" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-19 21:20</span>
          <span class="news-item-title">升级至迷你电脑，节省空间和电力</span>
          <span class="news-item-title-en">Upgrade to a Mini PC and save on space and power</span>
          <span class="news-value-point">💡 趁着节日，选购一款超值迷你电脑，升级您的配置</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-19/10751793.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网银川12月19日电 (记者 李佩珊)12月19日晚，“中国减贫地标”宁夏银川市永宁县闽宁镇内的“看见闽宁·戏剧村落”闽宁灯会正式亮灯。作为西北地区唯一闽南风情主题灯会，本次活动以“灯火映闽宁·入戏山海情”为主题，打造出“白天看戏、夜晚观灯”的宁夏冬季特色文旅新场景。" data-title="西北唯一闽南风情灯会亮灯宁夏闽宁镇 冬日文旅持续升温" data-date="12-19 21:17" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-19 21:17</span>
          <span class="news-item-title">西北唯一闽南风情灯会亮灯宁夏闽宁镇 冬日文旅持续升温</span>
          <span class="news-value-point">💡 中新网银川12月19日电 (记者 李佩珊)12月19日晚，“中国减贫地标”宁夏银川市永宁县闽宁镇内的“看见闽宁·戏剧村落”闽宁灯会正式亮灯</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-19/10751790.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="【全球南方Z世代看北京】宠物也能一起飞！外国网红博主在北京解锁出行新体验" data-title="宠物也能一起飞！外国网红博主在北京解锁出行新体验" data-date="12-19 21:16" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-19 21:16</span>
          <span class="news-item-title">宠物也能一起飞！外国网红博主在北京解锁出行新体验</span>
          <span class="news-value-point">💡 【全球南方Z世代看北京】宠物也能一起飞</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-19/10751789.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="石榴云/新疆日报讯(记者 马伊宁报道)12月18日，乌鲁木齐天山国际机场年旅客吞吐量成功突破3000万人次。至此，乌鲁木齐天山国际机场正式跻身全国3000万级大型枢纽机场行列，成为继西安咸阳国际机场之后，西北区域又一座3000万级国际航空枢纽，标志着新疆亚欧门户复合型国际航空枢纽建设取得关键性突破。" data-title="乌鲁木齐天山国际机场年旅客吞吐量突破3000万人次" data-date="12-19 21:02" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-19 21:02</span>
          <span class="news-item-title">乌鲁木齐天山国际机场年旅客吞吐量突破3000万人次</span>
          <span class="news-value-point">💡 石榴云/新疆日报讯(记者 马伊宁报道)12月18日，乌鲁木齐天山国际机场年旅客吞吐量成功突破3000万人次</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/gift-guides-seasonal-sales/give-yourself-the-gift-of-an-ad-free-toms-hardware-this-holiday-season-unlock-access-to-bench-deeper-stories-and-much-more-with-a-premium-subscription" target="_blank" rel="noopener" data-cat="zonghe" data-summary="在假期里，您可以放松身心，阅读我们一些最深入的文章，享受不被打扰的阅读体验；此外，我们还将回顾一些亮点以及本周发布的所有报道。" data-title="Give yourself the gift of an ad-free Tom&#39;s Hardware this holiday season" data-date="12-19 21:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-19 21:00</span>
          <span class="news-item-title">在这个节日季，给自己一份礼物：无广告的 Tom's Hardware</span>
          <span class="news-item-title-en">Give yourself the gift of an ad-free Tom's Hardware this holiday season</span>
          <span class="news-value-point">💡 在假期里，您可以放松身心，阅读我们一些最深入的文章，享受不被打扰的阅读体验</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/tech/1059462/best-things-installer-2026" target="_blank" rel="noopener" data-cat="zonghe" data-summary="大家好！欢迎来到Installer第156期，这里是您了解全球最棒、最“The Verge”好物的指南。（如果您是新来的，欢迎您，请保暖，您还可以在Installer主页上阅读所有旧版。）本周，我一直在阅读有关小米的内容。" data-title="Our favorite Installer things of 2026" data-date="12-19 21:00" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-19 21:00</span>
          <span class="news-item-title">我们最喜爱的 2026 年安装程序功能</span>
          <span class="news-item-title-en">Our favorite Installer things of 2026</span>
          <span class="news-value-point">💡 大家好</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/044/604.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 19 日消息，泰坦军团 C34A1Q Plus 电竞显示器现已开售，标价 1110 元，到手价 999 元。这款显示器搭载了一块 34 英寸 21:9 曲面 VA 面板，曲率为 1500R，分辨率为 3440×1440；原生刷新率为 144Hz，可超频至 150Hz；亮度 320nits，色域覆盖 95% DCI-P3、99% sRGB，逐台校色 sRGB 下 ΔE这款显示器接口为 2 × HDMI2.0 + 2 × DP1.4 + 1 × Audio Out，其中 DP 接口支持 3440×1440 150Hz 输出。IT之家附这款显示器主要参数：京东泰坦军团 34 英寸准 4K 150Hz 曲面带鱼屏 999 元直达链接" data-title="泰坦军团 34 英寸 21:9 1440P 150Hz 显示器 C34A1Q Plus 开售，到手 999 元" data-date="12-19 20:56" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-19 20:56</span>
          <span class="news-item-title">泰坦军团 34 英寸 21:9 1440P 150Hz 显示器 C34A1Q Plus 开售，到手 999 元</span>
          <span class="news-value-point">💡 IT之家 12 月 19 日消息，泰坦军团 C34A1Q Plus 电竞显示器现已开售，标价 1110 元，到手价 999 元</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-19/10751770.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网长沙12月19日电 (唐小晴 汤俏)湖南张家界市2026年进校揽才活动(长沙站)19日在中南大学举行。" data-title="湖南张家界赴中南大学揽才   吸引青年人才扎根发展" data-date="12-19 20:56" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-19 20:56</span>
          <span class="news-item-title">湖南张家界赴中南大学揽才   吸引青年人才扎根发展</span>
          <span class="news-value-point">💡 中新网长沙12月19日电 (唐小晴 汤俏)湖南张家界市2026年进校揽才活动(长沙站)19日在中南大学举行</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/044/602.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 19 日现场消息，全新蔚来 ET5T 今日在武汉举办的 NIO Day 2026 上正式发布，现已开启预订。IT之家汇总价格如下：蔚来 ET5T 长续航豪华版（CLTC 续航 805km）：电池租用 17.08 万元起，整车购买 27.88 万元起蔚来 ET5T 高性能签名版（CLTC 续航 755km）：电池租用 19.08 万元起，整车购买 29.88 万元起蔚来 ET5T 等高线特别版（CLTC 续航 700km）：电池租用 21.08 万元起，整车购买 31.88 万元起全新蔚来 ET5T 将于 2027 年 3 月开启品鉴和试驾、2027 年 4 月上旬开启交付。三款车型均标配 102kWh 长续航电池包，整车风阻系数 0.23，并采用全域 900V 高压架构。" data-title="全新蔚来 ET5T 正式发布：租电 17.08 万元、整车购买 27.88 万元起，2027 年 4 月交付" data-date="12-19 20:55" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-19 20:55</span>
          <span class="news-item-title">全新蔚来 ET5T 正式发布：租电 17.08 万元、整车购买 27.88 万元起，2027 年 4 月交付</span>
          <span class="news-value-point">💡 IT之家 12 月 19 日现场消息，全新蔚来 ET5T 今日在武汉举办的 NIO Day 2026 上正式发布，现已开启预订</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/044/601.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 19 日消息，网易《逆水寒》手游今日官宣，4.2.3 版本将上线双人动作的文字定制功能。打下几个字，玩家就能为自己和搭子量身定制动作。打开【动作】→【自定义】→【双人动作】，输入动作描述，智能生成后预览、保存，就能邀请身边的玩家一起演绎。比如单膝跪地求婚、两人碰头、跳舞，都可以由玩家的创意实现。此外，完成双人互动和学习任务，还能解锁【道具】【声音】能力，搜到自带道具、音效的趣味双人动作。还有些双人动作，玩家需要打开声音，才能听出其中的妙处。比如勾选【搜索包含声音】，搜一搜“打雷”。雷声响起的瞬间，两人十分默契地同时一跃而起，落地时双双伸出手，紧紧抱住各自的脑袋。玩家自己编的双人动作，也可以分享给好友。看中了亲友的得意之作，只需请 TA 将动作卡片分享给你，点击【学动作】，" data-title="网易《逆水寒》手游官宣双人动作支持打字定制，和搭子一起自创舞蹈" data-date="12-19 20:47" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-19 20:47</span>
          <span class="news-item-title">网易《逆水寒》手游官宣双人动作支持打字定制，和搭子一起自创舞蹈</span>
          <span class="news-value-point">💡 IT之家 12 月 19 日消息，网易《逆水寒》手游今日官宣，4.2.3 版本将上线双人动作的文字定制功能</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/watch/video/13625592/south-africa-vs-england-first-test-day-three-highlights" target="_blank" rel="noopener" data-cat="zonghe" data-summary="南非与英格兰首场板球对抗赛第三天上午和下午场次的精彩看点。" data-title="Root&#39;s magnificent hundred puts England in command" data-date="12-19 20:45" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-19 20:45</span>
          <span class="news-item-title">鲁特的精彩百球让英格兰占据上风</span>
          <span class="news-item-title-en">Root's magnificent hundred puts England in command</span>
          <span class="news-value-point">💡 南非与英格兰首场板球对抗赛第三天上午和下午场次的精彩看点</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/044/600.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 19 日消息，集英社今日在千叶幕张展览馆举行的 Jump Festa 2027 活动上公布了《火影忍者》新作《NARUTO-ナルト- SHADOW RISING》最新预告片。据介绍，该作品由原作者岸本齐史亲自执笔，预计 2027 年在《周刊少年 Jump》开启短期周更连载，预计连载时间约半年。据《火影忍者》官方介绍，新作故事发生在原作正篇与《博人传》之间的空白时期，主要讲述漩涡鸣人成为第七代火影之前的经历。此时，鸣人已经与日向雏田结婚，博人出生，卡卡西仍担任第六代火影，木叶村也开始建造第七座火影岩。在预告片中，卡卡西对鸣人说：“你成为火影的时候，要么是打倒这个敌人的时候，要么就是我死的时候。”与此同时，一个名为“影合身之术”的新术也在预告中出现，鸣人、宇智波佐助和春野樱重" data-title="岸本齐史亲自执笔《火影忍者》新作公开：聚焦鸣人在《博人传》前的故事，预计 2027 年连载" data-date="12-19 20:44" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-19 20:44</span>
          <span class="news-item-title">岸本齐史亲自执笔《火影忍者》新作公开：聚焦鸣人在《博人传》前的故事，预计 2027 年连载</span>
          <span class="news-value-point">💡 IT之家 12 月 19 日消息，集英社今日在千叶幕张展览馆举行的 Jump Festa 2027 活动上公布了《火影忍者》新作《NARUTO-…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/044/599.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 19 日消息，据博主 @体验more 今日曝光荣耀平板 X10 Note 规格，新品预计 12 月 25 日开售。7.5 英寸 1080p 120Hz LCD 屏，16:9 比例骁龙 4 Gen4，45W 快充 +9000mAh 电池前 5MP，后 50MP，177*101*7.9mm，278g，侧边指纹，双扬，5G 双卡，NFC，满级防尘防水，支持一键关弹窗荣耀 X10 Note“阔直板”此前已经上架京东，新机配备 7.5 英寸屏幕、9000mAh 超大电池、反诈守护远程协助、抗跌耐摔防水，提供曜石黑、月影白和鸿福红三款配色。关于这款新品的具体上市时间、价格，IT之家也会持续关注并带来跟进报道。" data-title="荣耀平板 X10 Note 规格曝光：7.5 英寸 LCD 屏、骁龙 4 Gen4，12 月 25 日开售" data-date="12-19 20:41" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-19 20:41</span>
          <span class="news-item-title">荣耀平板 X10 Note 规格曝光：7.5 英寸 LCD 屏、骁龙 4 Gen4，12 月 25 日开售</span>
          <span class="news-value-point">💡 IT之家 12 月 19 日消息，据博主 @体验more 今日曝光荣耀平板 X10 Note 规格，新品预计 12 月 25 日开售</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-19 21:28（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
