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
      <span>2026-12-11 14:00 抓取更新</span>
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
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×20 · 天空体育×12</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.chinanews.com.cn/gj/2026/12-11/10746791.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月11日电 综合外媒报道，泰国国会下议院11日就针对总理阿努廷发起的不信任动议举行投票表决，动议未获通过，阿努廷继续履职。" data-title="泰国总理阿努廷在下议院不信任投票中过关" data-date="12-11 13:07" data-source="中国新闻网">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
        <span class="hero-featured-date">🕒 12-11 13:07</span>
      </div>
      <h2 class="hero-featured-title">泰国总理阿努廷在下议院不信任投票中过关</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.ithome.com/1/040/421.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 11 日消息，科技媒体 The Information 昨日（12 月 10 日）发布博文，报道称英伟达计划调整商业模式，不再向“区域云服务商”直接出售芯片，改为出租算力，意味着从“卖铲子”转向“收租金”。IT之家援引博文介绍，本次商业模式转型的背后，是新云厂商（Neocloud，指专门出租 GPU 算力的云服务商）正面临融资压力。由英伟达支持的英国新云公司 Nscale 已宣布暂停建设位于西弗吉尼亚州的 Monarch 计算园区。该园区原本用于为 Anthropic 提供算力，Nscale 表示公司没有出售该地块，只是在敲定整体项目融资期间暂时停工。Monarch 园区计划投资超过 690 亿美元（IT之家注：现汇率约合 4,614.86 亿元人民币），是 Nscale" data-title="报道称英伟达 AI 商业模式大调整，从卖铲子转向收租金" data-date="12-11 13:50" data-source="IT之家">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-cn">🇨🇳 IT之家</span>
      </div>
      <p class="hero-sub-title">报道称英伟达 AI 商业模式大调整，从卖铲子转向收租金</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/football/live-blog/12040/13279295/brighton-transfers-latest-news-rumours-and-gossip-live-updates-goals-and-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Brighton latest: &#39;Everyone thought Monaco game was over,&#39; says Hurzeler" data-title="Brighton latest: &#39;Everyone thought Monaco game was over,&#39; says Hurzeler" data-date="12-11 07:45" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">布莱顿最新消息：赫尔策尔表示：“所有人都以为摩纳哥的比赛已经结束了。”</p>
    </a>
    <a class="hero-sub-card" href="https://www.ithome.com/1/040/422.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 11 日消息，快舟航天今日宣布，近期，快舟航天自主研制的“鸣凤”系列 80 吨级液氧甲烷发动机真空版顺利完成多轮次热试车考核，单次最长试车时长 200s，试车均取得圆满成功。官方表示，该发动机作为快舟六号可重复使用液体火箭二级发动机，采用了公司创新研发的大尺寸碳陶喷管技术，相对传统金属喷管方案可大幅提高真空型发动机推重比，提升火箭运载能力，后续将进一步开展可靠性考核，加快交付火箭飞行应用工作。延伸阅读快舟六号是快舟航天正在研制的可重复使用液体火箭，运载能力可达 20 吨级，预计 2027 年完成首飞入轨及一子级回收；到“十五五”中期，该火箭还将完成 140 吨级液体发动机换装并大规模投入市场。按照快舟航天液体发动机“三步走”战略，2027 年将完成 80 吨级液氧甲烷发动" data-title="快舟航天：全国首个大尺寸碳陶喷管真空型液氧甲烷发动机顺利完成长程试车考核" data-date="12-11 13:54" data-source="IT之家">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-cn">🇨🇳 IT之家</span>
      </div>
      <p class="hero-sub-title">快舟航天：全国首个大尺寸碳陶喷管真空型液氧甲烷发动机顺利完成长程试车考核</p>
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
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-11/10746791.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月11日电 综合外媒报道，泰国国会下议院11日就针对总理阿努廷发起的不信任动议举行投票表决，动议未获通过，阿努廷继续履职。" data-title="泰国总理阿努廷在下议院不信任投票中过关" data-date="12-11 13:07" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-11 13:07</span>
          <span class="news-item-title">泰国总理阿努廷在下议院不信任投票中过关</span>
          <span class="news-value-point">💡 中新网12月11日电 综合外媒报道，泰国国会下议院11日就针对总理阿努廷发起的不信任动议举行投票表决，动议未获通过，阿努廷继续履职</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/11/world/middleeast/israel-new-prime-minister-gadi-eisenkot.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="随着改变对巴勒斯坦人政策和修复国家形象的压力日益增大，新总理的执政联盟可能会显得脆弱。" data-title="Israel’s Eisenkot Plans a Sharp Course Change. He’ll Need to Work Fast." data-date="12-11 13:01" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-11 13:01</span>
          <span class="news-item-title">以色列的艾森科特计划大幅改变政策方向。他需要迅速行动。</span>
          <span class="news-item-title-en">Israel’s Eisenkot Plans a Sharp Course Change. He’ll Need to Work Fast.</span>
          <span class="news-value-point">💡 随着改变对巴勒斯坦人政策和修复国家形象的压力日益增大，新总理的执政联盟可能会显得脆弱</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-11/10746784.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社上海12月11日电 (记者 许婧 郑莹莹)华东理工大学费林加诺贝尔奖科学家联合研究中心科研团队研发出一种可“呼吸”二氧化碳并自发降解为小分子的动态塑料，为高分子材料绿色低碳回收提供新方案。相关成果于北京时间12月11日刊载在国际学术期刊《科学》(Science)上。" data-title="中国科研团队探索塑料“负碳”回收新路径" data-date="12-11 12:30" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-11 12:30</span>
          <span class="news-item-title">中国科研团队探索塑料“负碳”回收新路径</span>
          <span class="news-value-point">💡 中新社上海12月11日电 (记者 许婧 郑莹莹)华东理工大学费林加诺贝尔奖科学家联合研究中心科研团队研发出一种可“呼吸”二氧化碳并自发降解为小分…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-11/10746785.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="从今天起到13日，为本次航展的公众开放日，每天开放时间为9:00到17:00，普通观众可以在这几天近距离打卡航展。" data-title="第十六届中国航展迎来首个公众开放日 兵器馆内“顶流”人气旺" data-date="12-11 12:19" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-11 12:19</span>
          <span class="news-item-title">第十六届中国航展迎来首个公众开放日 兵器馆内“顶流”人气旺</span>
          <span class="news-value-point">💡 从今天起到13日，为本次航展的公众开放日，每天开放时间为9:00到17:00，普通观众可以在这几天近距离打卡航展</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-11/10746773.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="相信各位都戴过成双成对的手套吧？" data-title="“量子纠缠”到底是啥啊？用一个比喻讲明白" data-date="12-11 11:52" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-11 11:52</span>
          <span class="news-item-title">“量子纠缠”到底是啥啊？用一个比喻讲明白</span>
          <span class="news-value-point">💡 相信各位都戴过成双成对的手套吧</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-11/10746775.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="新华社东京12月11日电(记者李子越 梁晨)据日本共同社报道，日本防卫省11日起正式将“25式高速滑翔弹”部署在北海道上富良野驻屯地。当地成为日本国内第二处部署该型远程导弹的地点。" data-title="日本正式在北海道部署远程导弹" data-date="12-11 11:41" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-11 11:41</span>
          <span class="news-item-title">日本正式在北海道部署远程导弹</span>
          <span class="news-value-point">💡 新华社东京12月11日电(记者李子越 梁晨)据日本共同社报道，日本防卫省11日起正式将“25式高速滑翔弹”部署在北海道上富良野驻屯地</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-11/10746774.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京12月11日电 (马帅莎 李宸)北京时间12月11日11时11分，我国在太原卫星发射中心使用长征四号乙运载火箭，成功将高分七号02星发射升空，卫星顺利进入预定轨道，发射任务取得圆满成功。" data-title="我国成功发射高分七号02星" data-date="12-11 11:38" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-11 11:38</span>
          <span class="news-item-title">我国成功发射高分七号02星</span>
          <span class="news-value-point">💡 中新网北京12月11日电 (马帅莎 李宸)北京时间12月11日11时11分，我国在太原卫星发射中心使用长征四号乙运载火箭，成功将高分七号02星发…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/10/us/politics/netanyahu-israel-trump-congress.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="在过去30年的大部分时间里，本雅明·内塔尼亚胡一直是以色列在美国首都的形象代表，他甜言蜜语地游说官员，也对官员指手画脚。到最后，人们对他几乎不再抱有好感。" data-title="Netanyahu’s Ouster May Purge Some of the Anger at Israel in Washington" data-date="12-11 11:33" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-11 11:33</span>
          <span class="news-item-title">内塔尼亚胡下台可能会平息华盛顿对以色列的一些愤怒情绪</span>
          <span class="news-item-title-en">Netanyahu’s Ouster May Purge Some of the Anger at Israel in Washington</span>
          <span class="news-value-point">💡 在过去30年的大部分时间里，本雅明·内塔尼亚胡一直是以色列在美国首都的形象代表，他甜言蜜语地游说官员，也对官员指手画脚</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-11/10746763.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月11日电 据日本广播协会(NHK)报道，当地时间11日，日本国土交通省表示，一架当天8时许从大分机场起飞的小型飞机与地面失联，机上载有3人。" data-title="日媒：日本一小型飞机失联 机上共有3人" data-date="12-11 11:19" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-11 11:19</span>
          <span class="news-item-title">日媒：日本一小型飞机失联 机上共有3人</span>
          <span class="news-value-point">💡 中新网12月11日电 据日本广播协会(NHK)报道，当地时间11日，日本国土交通省表示，一架当天8时许从大分机场起飞的小型飞机与地面失联，机上载…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-11/10746765.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="新华社曼谷12月11日电(记者赵彩琳 常天童)泰国国会下议院11日就针对总理阿努廷发起的不信任动议举行投票表决，动议未获通过，阿努廷继续履职。" data-title="泰国总理阿努廷在下议院不信任投票中过关" data-date="12-11 11:18" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-11 11:18</span>
          <span class="news-item-title">泰国总理阿努廷在下议院不信任投票中过关</span>
          <span class="news-value-point">💡 新华社曼谷12月11日电(记者赵彩琳 常天童)泰国国会下议院11日就针对总理阿努廷发起的不信任动议举行投票表决，动议未获通过，阿努廷继续履职</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-11/10746740.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月11日电 综合消息：以色列中间派政党正直党领导人艾森科特当地时间10日宣誓就任以色列总理，接替此前任看守政府总理的利库德集团领导人内塔尼亚胡。" data-title="艾森科特就任以色列总理 接替内塔尼亚胡" data-date="12-11 10:58" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-11 10:58</span>
          <span class="news-item-title">艾森科特就任以色列总理 接替内塔尼亚胡</span>
          <span class="news-value-point">💡 中新社北京12月11日电 综合消息：以色列中间派政党正直党领导人艾森科特当地时间10日宣誓就任以色列总理，接替此前任看守政府总理的利库德集团领导…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-11/10746736.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网巴黎12月11日电 “世界遗产·中国味道”中餐申遗成功庆祝活动当地时间9日晚在位于巴黎的联合国教科文组织总部举办。" data-title="“世界遗产·中国味道”中餐申遗成功庆祝活动在巴黎举办" data-date="12-11 10:52" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-11 10:52</span>
          <span class="news-item-title">“世界遗产·中国味道”中餐申遗成功庆祝活动在巴黎举办</span>
          <span class="news-value-point">💡 中新网巴黎12月11日电 “世界遗产·中国味道”中餐申遗成功庆祝活动当地时间9日晚在位于巴黎的联合国教科文组织总部举办</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-11/10746706.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京12月11日电(记者 孙自法)马为什么具有强大的奔跑能力？在传统的生肖马年“跑”到年尾之际，一项研究揭示，马以扬长避短方式，用细胞内产生的有毒含硫化合物提升“马力”。" data-title="马为何具有强大奔跑能力？最新研究揭示以有毒硫化合物提升“马力”" data-date="12-11 10:51" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-11 10:51</span>
          <span class="news-item-title">马为何具有强大奔跑能力？最新研究揭示以有毒硫化合物提升“马力”</span>
          <span class="news-value-point">💡 中新网北京12月11日电(记者 孙自法)马为什么具有强大的奔跑能力</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/10/us/israel-eisenkot-american-jews-reaction.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="许多人表示希望，加迪·艾森科特当选总理将使以色列有机会修复其与国际社会日益紧张的关系。" data-title="For American Jews, New Israeli Government Brings Both Relief and Dismay" data-date="12-11 09:17" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-11 09:17</span>
          <span class="news-item-title">对于美国犹太人来说，新一届以色列政府既令人宽慰，又令人沮丧</span>
          <span class="news-item-title-en">For American Jews, New Israeli Government Brings Both Relief and Dismay</span>
          <span class="news-value-point">💡 许多人表示希望，加迪·艾森科特当选总理将使以色列有机会修复其与国际社会日益紧张的关系</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/10/us/politics/biden-amtrak-train.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="这位前总统一屁股坐进了Acela列车，却发现他的邻座是《纽约时报》的白宫记者。" data-title="Of All the Trains on the Northeast Corridor, Joe Biden Walked Onto Mine" data-date="12-11 08:42" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-11 08:42</span>
          <span class="news-item-title">在东北走廊的所有列车中，乔·拜登走上了我的列车</span>
          <span class="news-item-title-en">Of All the Trains on the Northeast Corridor, Joe Biden Walked Onto Mine</span>
          <span class="news-value-point">💡 这位前总统一屁股坐进了Acela列车，却发现他的邻座是《纽约时报》的白宫记者</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.ithome.com/1/040/421.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 11 日消息，科技媒体 The Information 昨日（12 月 10 日）发布博文，报道称英伟达计划调整商业模式，不再向“区域云服务商”直接出售芯片，改为出租算力，意味着从“卖铲子”转向“收租金”。IT之家援引博文介绍，本次商业模式转型的背后，是新云厂商（Neocloud，指专门出租 GPU 算力的云服务商）正面临融资压力。由英伟达支持的英国新云公司 Nscale 已宣布暂停建设位于西弗吉尼亚州的 Monarch 计算园区。该园区原本用于为 Anthropic 提供算力，Nscale 表示公司没有出售该地块，只是在敲定整体项目融资期间暂时停工。Monarch 园区计划投资超过 690 亿美元（IT之家注：现汇率约合 4,614.86 亿元人民币），是 Nscale" data-title="报道称英伟达 AI 商业模式大调整，从卖铲子转向收租金" data-date="12-11 13:50" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-11 13:50</span>
          <span class="news-item-title">报道称英伟达 AI 商业模式大调整，从卖铲子转向收租金</span>
          <span class="news-value-point">💡 IT之家 12 月 11 日消息，科技媒体 The Information 昨日（12 月 10 日）发布博文，报道称英伟达计划调整商业模式，不…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/040/418.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 11 日消息，科技媒体 TechCrunch 今天（12 月 11 日）发布博文，报道称英伟达股价周四收于 125.57 美元（现汇率约合 839.8 元人民币），单日下跌 5.5%，已吐出黄仁勋复职后的近 1 万亿美元（现汇率约合 6.69 万亿元人民币）市值涨幅。IT之家此前报道，英伟达公司股价于当地时间 11 月 23 日盘中上涨 34.3%，创下自 2003 年 5 月以来最大单日增幅，带动黄仁勋个人财富单日增加约 330 亿美元（IT之家注：现汇率约合 2,203.8 亿元人民币），并为英伟达新增近 1 万亿美元（现汇率约合 6.69 万亿元人民币）市值。11 月 23 日英伟达美股股价创 23 年最大单日涨幅截至美国东部时间 12 月 10 日 16 点（北京" data-title="英伟达股价承压：黄仁勋回归行情落幕，近 1 万亿美元市值涨幅已回吐" data-date="12-11 13:36" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-11 13:36</span>
          <span class="news-item-title">英伟达股价承压：黄仁勋回归行情落幕，近 1 万亿美元市值涨幅已回吐</span>
          <span class="news-value-point">💡 IT之家 12 月 11 日消息，科技媒体 TechCrunch 今天（12 月 11 日）发布博文，报道称英伟达股价周四收于 125.57 美…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/040/417.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 11 日消息，Kimi 官方今日宣布，Kimi Work 接入了 30+ 款办公插件，飞书、钉钉、企业微信、腾讯会议、WPS 云文档、百度网盘、夸克网盘、Notion 等都可以让 Kimi 直接帮用户操作。连接并授权相关插件后，Kimi 就可以在授权范围内调用这些办公工具，协助用户完成跨软件的工作。IT之家附操作步骤：打开 Kimi，点击侧边栏的“插件”在“效率与办公”分类中找到常用的软件安装插件，按照提示完成账号授权回到对话界面，告诉 Kimi 想完成什么任务用户也可以直接在对话中提出需求，如果任务需要使用尚未安装的插件，再根据 Kimi 的提示完成安装和授权。此外，这次更新还带来了“技能录制”（Record-to-Skill）功能（目前仅支持 macOS 版 Kimi" data-title="Kimi Work 接入超 30 款办公插件：含飞书、钉钉、企业微信、腾讯会议、WPS 云文档、百度网盘等" data-date="12-11 13:34" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-11 13:34</span>
          <span class="news-item-title">Kimi Work 接入超 30 款办公插件：含飞书、钉钉、企业微信、腾讯会议、WPS 云文档、百度网盘等</span>
          <span class="news-value-point">💡 IT之家 12 月 11 日消息，Kimi 官方今日宣布，Kimi Work 接入了 30+ 款办公插件，飞书、钉钉、企业微信、腾讯会议、WPS…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/040/414.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 11 日消息，当地时间 12 月 10 日，美国《时代》杂志（TIME）公布了 2026 年度人物，Anthropic 联合创始人兼 CEO 达里奥 · 阿莫迪（Dario Amodei）当选。据报道，阿莫迪在 2014 年申请百度旧金山人工智能实验室时因缺乏相关工作经验且简历“怪异”险些被扔进垃圾桶；随后在语音识别研究发表后，因与实验室首席科学家吴恩达（Andrew Ng）在发展方向（商业化产品 vs. 基础研究）上存在分歧而离开百度。2014 年，阿莫迪申请加入百度旧金山人工智能实验室。由于完全缺乏机器学习领域的相关工作经验，他的求职申请在最初几乎被直接扔进垃圾桶。当时负责招聘的经理格雷格 · 迪亚莫斯（Greg Diamos）回忆称：“他的申请非常怪异。”然而，迪亚" data-title="Anthropic CEO 阿莫迪百度经历曝光：简历险被筛，与吴恩达产生分歧最终离职" data-date="12-11 13:23" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-11 13:23</span>
          <span class="news-item-title">Anthropic CEO 阿莫迪百度经历曝光：简历险被筛，与吴恩达产生分歧最终离职</span>
          <span class="news-value-point">💡 IT之家 12 月 11 日消息，当地时间 12 月 10 日，美国《时代》杂志（TIME）公布了 2026 年度人物，Anthropic 联合…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-11/10746776.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="中国的发展变化，在外国人眼中是什么样子？澳大利亚国际金融市场技术分析专家戴若·顾比做客中国日报《思享者》时表示，答案就藏在日常里：近期APEC深圳会议汇聚大批外宾，科技与生活交织的新图景对深圳人而言是日常，却令外国访客深感震撼。在他看来，这正是数字技术融入生活、改变经济结构的缩影，中国的人工智能、量子计算与电动车应用全面进步，数字经济、微信分享、网红经济和快闪市集正在改变经济发展的方式和人们的生活。" data-title="是日常，还是震撼？澳洲分析师眼中的中国之变" data-date="12-11 11:41" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-11 11:41</span>
          <span class="news-item-title">是日常，还是震撼？澳洲分析师眼中的中国之变</span>
          <span class="news-value-point">💡 中国的发展变化，在外国人眼中是什么样子</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/10/nvidias-stock-gives-back-its-huang-bump-entirely/" target="_blank" rel="noopener" data-cat="keji" data-summary="11月23日，黄仁勋受到了英雄般的欢迎。不到三周后，英伟达的股价几乎回吐了当时带来的所有涨幅。" data-title="Nvidia’s stock gives back its Huang bump entirely" data-date="12-11 08:55" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-11 08:55</span>
          <span class="news-item-title">英伟达的股价完全回吐了黄仁勋效应带来的涨幅</span>
          <span class="news-item-title-en">Nvidia’s stock gives back its Huang bump entirely</span>
          <span class="news-value-point">💡 11月23日，黄仁勋受到了英雄般的欢迎</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-11/10746633.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="见微" data-title="“手搓论文”也有“AI味儿”？AIGC检测正在扰乱“原创”" data-date="12-11 08:24" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-11 08:24</span>
          <span class="news-item-title">“手搓论文”也有“AI味儿”？AIGC检测正在扰乱“原创”</span>
          <span class="news-value-point">💡 见微</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/040/222.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 11 日消息，谷歌昨日（12 月 10 日）发布博文，宣布为桌面版 Chrome 浏览器中的 Gemini 推出三项 AI skill 技能更新，即日起已逐步推送。IT之家注：AI skill 是可重复使用的指令集，用来让 Gemini 稳定完成特定任务。用户此前只能手动编写，现在只需用日常语言描述想要的功能，Gemini 便会自动生成，并在过程中追问细节，确保结果符合预期。自 AI skill 推出以来，用户已创建数百万个技能，用于比较商品、总结研究资料等重复性网页任务。第一项更新是参考文件。用户不必再在提示词里长篇说明，可以在 skill 里附加参考文件，例如团队风格指南、家庭饮食禁忌，或个人写作样本。早期测试用户已把它用在三类场景：对照团队清单检查稿件和项目文档，把" data-title="零门槛玩转自动化：谷歌 Chrome 浏览器升级 AI 体验，帮你比价、查资料等" data-date="12-11 07:55" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-11 07:55</span>
          <span class="news-item-title">零门槛玩转自动化：谷歌 Chrome 浏览器升级 AI 体验，帮你比价、查资料等</span>
          <span class="news-value-point">💡 IT之家 12 月 11 日消息，谷歌昨日（12 月 10 日）发布博文，宣布为桌面版 Chrome 浏览器中的 Gemini 推出三项 AI …</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/10/technology/nvidia-ceo-jensen-huang-hearing.html" target="_blank" rel="noopener" data-cat="keji" data-summary="在出席众议院听证会之前，深陷困境的英伟达首席执行官在一份声明中概述了新的安全措施。预计他将在闭门会议上讨论机密事项。" data-title="Jensen Huang Pledges to Remake Nvidia’s Chip Business to Prevent Smuggling" data-date="12-11 07:03" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-11 07:03</span>
          <span class="news-item-title">黄仁勋承诺重塑英伟达的芯片业务，以防止走私</span>
          <span class="news-item-title-en">Jensen Huang Pledges to Remake Nvidia’s Chip Business to Prevent Smuggling</span>
          <span class="news-value-point">💡 在出席众议院听证会之前，深陷困境的英伟达首席执行官在一份声明中概述了新的安全措施</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/tech/1054113/apple-homeview-software-version-27-3-update-ai-assistants" target="_blank" rel="noopener" data-cat="keji" data-summary="据报道，Apple 现在允许 HomeView 用户与 ChatGPT、Gemini 和 Claude 等第三方 AI 聊天机器人进行对话，这要归功于 HomeView 软件版本 27.3。该版本于今日发布，是这款近期推出的智能显示屏的首次重大软件更新。" data-title="The HomeView’s first big update lets you chat with AI assistants like ChatGPT and Claude" data-date="12-11 05:59" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-11 05:59</span>
          <span class="news-item-title">HomeView 的首次重大更新让您能够与 ChatGPT 和 Claude 等 AI 助手聊天</span>
          <span class="news-item-title-en">The HomeView’s first big update lets you chat with AI assistants like ChatGPT and Claude</span>
          <span class="news-value-point">💡 据报道，Apple 现在允许 HomeView 用户与 ChatGPT、Gemini 和 Claude 等第三方 AI 聊天机器人进行对话，这要…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/tech/1054033/jensen-huang-nvidia-house-intelligence-hearing" target="_blank" rel="noopener" data-cat="keji" data-summary="英伟达首席执行官黄仁勋表示，该公司将采取一项新的合规政策，以应对对芯片走私的担忧。黄仁勋在美国众议院情报委员会闭门听证会上准备的发言稿中表示，英伟达将“保留所有权”。" data-title="Jensen Huang says Nvidia will ‘retain ownership’ of AI cloud systems to combat chip smuggling" data-date="12-11 05:28" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-11 05:28</span>
          <span class="news-item-title">黄仁勋表示，英伟达将“保留”人工智能云系统的所有权，以打击芯片走私</span>
          <span class="news-item-title-en">Jensen Huang says Nvidia will ‘retain ownership’ of AI cloud systems to combat chip smuggling</span>
          <span class="news-value-point">💡 英伟达首席执行官黄仁勋表示，该公司将采取一项新的合规政策，以应对对芯片走私的担忧</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/10/here-is-jensen-huangs-plan-to-stop-nvidia-chip-diversion/" target="_blank" rel="noopener" data-cat="keji" data-summary="本月，深陷困境的英伟达首席执行官已第三次在国会作证。" data-title="Here is Jensen Huang’s plan to stop Nvidia chip diversion" data-date="12-11 05:20" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-11 05:20</span>
          <span class="news-item-title">这是黄仁勋阻止Nvidia芯片转售的计划</span>
          <span class="news-item-title-en">Here is Jensen Huang’s plan to stop Nvidia chip diversion</span>
          <span class="news-value-point">💡 本月，深陷困境的英伟达首席执行官已第三次在国会作证</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/10/google-engineer-resigns-over-reckless-pace-of-ai-development/" target="_blank" rel="noopener" data-cat="keji" data-summary="在谷歌工作了14年后，工程师Jeff Klingner公开辞职，原因是该公司背离了其在研发人工智能武器方面的立场，以及“人工智能发展的鲁莽步伐”。" data-title="Google engineer resigns over ‘reckless pace of AI development’" data-date="12-11 05:14" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-11 05:14</span>
          <span class="news-item-title">谷歌工程师因“人工智能发展的鲁莽步伐”而辞职</span>
          <span class="news-item-title-en">Google engineer resigns over ‘reckless pace of AI development’</span>
          <span class="news-value-point">💡 在谷歌工作了14年后，工程师Jeff Klingner公开辞职，原因是该公司背离了其在研发人工智能武器方面的立场，以及“人工智能发展的鲁莽步伐”</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/news/1053977/google-gemini-transcribe-live-1-ai-audio-model" target="_blank" rel="noopener" data-cat="keji" data-summary="谷歌表示，该公司将推出两款用于音频转录的新人工智能模型，这两款模型将在Gemini应用中提供使用。Gemini Transcribe Live 1和Gemini Transcribe 1这两个模型“提供了更高的准确性”，并允许用户添加任意数量的" data-title="Google’s new Gemini transcription models are built right into the app" data-date="12-11 03:29" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-11 03:29</span>
          <span class="news-item-title">Google 的全新 Gemini 转录模型已直接内置于应用中</span>
          <span class="news-item-title-en">Google’s new Gemini transcription models are built right into the app</span>
          <span class="news-value-point">💡 谷歌表示，该公司将推出两款用于音频转录的新人工智能模型，这两款模型将在Gemini应用中提供使用</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/10/gemini-in-chrome-can-now-automatically-apply-saved-ai-skills/" target="_blank" rel="noopener" data-cat="keji" data-summary="现在，您可以让 Chrome 自动应用技能，与 Gemini 对话以创建技能，并在您的指令旁边添加参考文件。" data-title="Gemini in Chrome can now automatically apply saved AI skills" data-date="12-11 02:49" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-11 02:49</span>
          <span class="news-item-title">Chrome 中的 Gemini 现在可以自动应用已保存的 AI 技能</span>
          <span class="news-item-title-en">Gemini in Chrome can now automatically apply saved AI skills</span>
          <span class="news-value-point">💡 现在，您可以让 Chrome 自动应用技能，与 Gemini 对话以创建技能，并在您的指令旁边添加参考文件</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13279295/brighton-transfers-latest-news-rumours-and-gossip-live-updates-goals-and-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Brighton latest: &#39;Everyone thought Monaco game was over,&#39; says Hurzeler" data-title="Brighton latest: &#39;Everyone thought Monaco game was over,&#39; says Hurzeler" data-date="12-11 07:45" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-11 07:45</span>
          <span class="news-item-title">布莱顿最新消息：赫尔策尔表示：“所有人都以为摩纳哥的比赛已经结束了。”</span>
          <span class="news-item-title-en">Brighton latest: 'Everyone thought Monaco game was over,' says Hurzeler</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13575723/european-football-news-and-transfers-barcelona-real-madrid-psg-bayern-munich-latest-and-more" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Hearts secure first European win of season" data-title="Hearts secure first European win of season" data-date="12-11 07:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-11 07:00</span>
          <span class="news-item-title">哈茨队取得本赛季首场欧洲赛事胜利</span>
          <span class="news-item-title-en">Hearts secure first European win of season</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/networking/cloudflare-set-to-remove-1-1-1-1-dns-resolver-from-belgium-following-complaints-from-soccer-streaming-firms-threat-of-daily-100-000-eur-fine-results-in-devices-suddenly-not-working-and-further-internet-balkanization" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在足球赛事流媒体公司提出投诉后，Cloudflare计划将1.1.1.1 DNS解析器从比利时移除。" data-title="Cloudflare set to remove 1.1.1.1 DNS resolver from Belgium following complaints from soccer streaming firms" data-date="12-11 05:30" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-11 05:30</span>
          <span class="news-item-title">在足球流媒体公司投诉后，Cloudflare将从比利时移除1.1.1.1 DNS解析器</span>
          <span class="news-item-title-en">Cloudflare set to remove 1.1.1.1 DNS resolver from Belgium following complaints from soccer streaming firms</span>
          <span class="news-value-point">💡 在足球赛事流媒体公司提出投诉后，Cloudflare计划将1.1.1.1 DNS解析器从比利时移除</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13621754/premier-league-predictions-jones-knows-best-bets-manchester-city-vs-chelsea-arsenal-vs-bournemouth-and-more" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="我们的顶级投注顾问刘易斯·琼斯（又名Jones Knows）提供他对英超联赛的分析和投注见解。" data-title="PL Predictions: How will your team fare this weekend?" data-date="12-11 02:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-11 02:00</span>
          <span class="news-item-title">PL预测：您的团队本周末的表现如何？</span>
          <span class="news-item-title-en">PL Predictions: How will your team fare this weekend?</span>
          <span class="news-value-point">💡 我们的顶级投注顾问刘易斯·琼斯（又名Jones Knows）提供他对英超联赛的分析和投注见解</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c6kgvyp91vwwo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="BBC体育足球专家克里斯·萨顿（Chris Sutton）与The Twang乐队主唱菲尔·埃瑟里奇（Phil Etheridge）、BBC读者以及人工智能就本周末英超联赛的赛事预测展开对决。" data-title="Sutton&#39;s predictions v The Twang frontman Phil Etheridge" data-date="12-11 01:35" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-11 01:35</span>
          <span class="news-item-title">萨顿的预测与The Twang乐队主唱菲尔·埃瑟里奇的预测对比</span>
          <span class="news-item-title-en">Sutton's predictions v The Twang frontman Phil Etheridge</span>
          <span class="news-value-point">💡 BBC体育足球专家克里斯·萨顿（Chris Sutton）与The Twang乐队主唱菲尔·埃瑟里奇（Phil Etheridge）、BBC读者…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13279303/everton-transfers-latest-news-rumours-and-gossip-live-updates-goals-and-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Everton latest: Norgaard undergoes surgery" data-title="Everton latest: Norgaard undergoes surgery" data-date="12-11 01:35" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-11 01:35</span>
          <span class="news-item-title">埃弗顿最新消息：诺尔加德接受手术</span>
          <span class="news-item-title-en">Everton latest: Norgaard undergoes surgery</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13622308/why-have-liverpool-not-kicked-on-under-andoni-iraola-after-manchester-united-thrashing-in-november" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="利物浦回来了。弗洛里安·维尔茨这块拼图的最后一块终于拼上了，主场以 4-0 大胜曼联，让人看到了希望，安多尼·伊拉奥拉已经打造出了一支与他的理念相符的球队。" data-title="Why has Liverpool&#39;s uptick stalled under Iraola?" data-date="12-10 23:50" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-10 23:50</span>
          <span class="news-item-title">为什么利物浦在伊拉奥拉的带领下势头停滞不前？</span>
          <span class="news-item-title-en">Why has Liverpool's uptick stalled under Iraola?</span>
          <span class="news-value-point">💡 利物浦回来了</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13622308/why-have-liverpool-not-kicked-on-under-andoni-iraola-after-manchester-united-thrashing-in-november" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="利物浦回来了。弗洛里安·维尔茨这块拼图的最后一块终于拼上了，主场以 4-0 大胜曼联，让人看到了希望，安多尼·伊拉奥拉已经打造出了一支与他的理念相符的球队。" data-title="Why has Liverpool&#39;s uptick stalled under Iraola?" data-date="12-10 23:50" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-10 23:50</span>
          <span class="news-item-title">为什么利物浦在伊拉奥拉的带领下势头停滞不前？</span>
          <span class="news-item-title-en">Why has Liverpool's uptick stalled under Iraola?</span>
          <span class="news-value-point">💡 利物浦回来了</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13622328/david-gray-new-kilmarnock-boss-says-time-was-right-to-return-to-dugout-after-hibernian-departure" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="大卫·格雷（David Gray）在接受天空体育新闻采访时表示，在被希伯尼安解雇仅三个月后，现在是重返教练席的“最佳时机”。" data-title="&#39;Time was right&#39; for new Kilmarnock boss Gray" data-date="12-10 23:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-10 23:00</span>
          <span class="news-item-title">对于新任基尔马诺克主帅格雷来说，“时机正好”</span>
          <span class="news-item-title-en">'Time was right' for new Kilmarnock boss Gray</span>
          <span class="news-value-point">💡 大卫·格雷（David Gray）在接受天空体育新闻采访时表示，在被希伯尼安解雇仅三个月后，现在是重返教练席的“最佳时机”</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/watch/video/13622388/why-are-english-clubs-are-struggling-in-the-champions-league" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="欧洲足球专家安迪·布拉塞尔表示，尽管英格兰俱乐部在本赛季欧冠联赛中表现不佳，但没有理由感到恐慌。" data-title="&#39;Nothing to panic about&#39; - Why are English clubs struggling in the Champions League?" data-date="12-10 22:37" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-10 22:37</span>
          <span class="news-item-title">“没什么好担心的”——为什么英格兰俱乐部在欧冠中表现不佳？</span>
          <span class="news-item-title-en">'Nothing to panic about' - Why are English clubs struggling in the Champions League?</span>
          <span class="news-value-point">💡 欧洲足球专家安迪·布拉塞尔表示，尽管英格兰俱乐部在本赛季欧冠联赛中表现不佳，但没有理由感到恐慌</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025489/tottenham-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Spurs latest: De Zerbi has &#39;good relationship&#39; with Udogie after cryptic messages" data-title="Spurs latest: De Zerbi has &#39;good relationship&#39; with Udogie after cryptic messages" data-date="12-10 22:15" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-10 22:15</span>
          <span class="news-item-title">热刺最新消息：在神秘信息之后，德泽尔比与乌多吉“关系良好”</span>
          <span class="news-item-title-en">Spurs latest: De Zerbi has 'good relationship' with Udogie after cryptic messages</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13025489/tottenham-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Spurs latest: De Zerbi has &#39;good relationship&#39; with Udogie after cryptic messages" data-title="Spurs latest: De Zerbi has &#39;good relationship&#39; with Udogie after cryptic messages" data-date="12-10 22:15" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-10 22:15</span>
          <span class="news-item-title">热刺最新消息：在神秘信息之后，德泽尔比与乌多吉“关系良好”</span>
          <span class="news-item-title-en">Spurs latest: De Zerbi has 'good relationship' with Udogie after cryptic messages</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c6g7l42881vvo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼联预计要等到 2 月 1 日转会窗口关闭后才会任命杰森·威尔科克斯的继任者担任足球总监。" data-title="Man Utd unlikely to get Wilcox replacement before transfer window shuts" data-date="12-10 21:00" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-10 21:00</span>
          <span class="news-item-title">曼联不太可能在转会窗口关闭前找到威尔科克斯的替代者</span>
          <span class="news-item-title-en">Man Utd unlikely to get Wilcox replacement before transfer window shuts</span>
          <span class="news-value-point">💡 曼联预计要等到 2 月 1 日转会窗口关闭后才会任命杰森·威尔科克斯的继任者担任足球总监</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13622342/man-utd-director-of-football-search-paul-mitchell-and-dougie-freedman-leading-contenders-to-succeed-jason-wilcox" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼联正在缩小对新足球总监的选拔范围，保罗·米切尔（Paul Mitchell）和道吉·弗里德曼（Dougie Freedman）已成为接替杰森·威尔科克斯（Jason Wilcox）的两大热门人选。" data-title="Mitchell and Freedman frontrunners in Man Utd director of football search" data-date="12-10 20:55" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-10 20:55</span>
          <span class="news-item-title">米切尔和弗里德曼是曼联足球总监人选的热门候选人</span>
          <span class="news-item-title-en">Mitchell and Freedman frontrunners in Man Utd director of football search</span>
          <span class="news-value-point">💡 曼联正在缩小对新足球总监的选拔范围，保罗·米切尔（Paul Mitchell）和道吉·弗里德曼（Dougie Freedman）已成为接替杰森·…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025491/aston-villa-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Aston Villa latest: Why Emery was one exit the club could not allow" data-title="Aston Villa latest: Why Emery was one exit the club could not allow" data-date="12-10 19:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-10 19:30</span>
          <span class="news-item-title">阿斯顿维拉最新消息：为什么埃梅里是俱乐部不能允许的离队人选</span>
          <span class="news-item-title-en">Aston Villa latest: Why Emery was one exit the club could not allow</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.ithome.com/1/040/422.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 11 日消息，快舟航天今日宣布，近期，快舟航天自主研制的“鸣凤”系列 80 吨级液氧甲烷发动机真空版顺利完成多轮次热试车考核，单次最长试车时长 200s，试车均取得圆满成功。官方表示，该发动机作为快舟六号可重复使用液体火箭二级发动机，采用了公司创新研发的大尺寸碳陶喷管技术，相对传统金属喷管方案可大幅提高真空型发动机推重比，提升火箭运载能力，后续将进一步开展可靠性考核，加快交付火箭飞行应用工作。延伸阅读快舟六号是快舟航天正在研制的可重复使用液体火箭，运载能力可达 20 吨级，预计 2027 年完成首飞入轨及一子级回收；到“十五五”中期，该火箭还将完成 140 吨级液体发动机换装并大规模投入市场。按照快舟航天液体发动机“三步走”战略，2027 年将完成 80 吨级液氧甲烷发动" data-title="快舟航天：全国首个大尺寸碳陶喷管真空型液氧甲烷发动机顺利完成长程试车考核" data-date="12-11 13:54" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-11 13:54</span>
          <span class="news-item-title">快舟航天：全国首个大尺寸碳陶喷管真空型液氧甲烷发动机顺利完成长程试车考核</span>
          <span class="news-value-point">💡 IT之家 12 月 11 日消息，快舟航天今日宣布，近期，快舟航天自主研制的“鸣凤”系列 80 吨级液氧甲烷发动机真空版顺利完成多轮次热试车考核…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/040/420.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 11 日消息，当地时间 12 月 10 日，吉利汽车加拿大子公司正式宣布，2027 款 Geely E5（吉利银河 E5）将作为品牌在加拿大推出的首款车型，标志着吉利汽车正式进入加拿大市场。目前，Geely E5 入加筹备已迈出实质性一步，计划于 2027 年上市。2026 年 11 月，吉利相关生产工厂获得加拿大交通部附录 G（Appendix G）项下车辆商业进口预核准，并完成加拿大环境与气候变化部（ECCC）相关认证要求，为车型正式上市奠定基础。吉利汽车加拿大子公司总经理吴洪伟表示，2027 年将公布加拿大经销商网络，让消费者放心选择吉利，并在日常用车中获得持续的服务支持。IT之家获悉，截至 2026 年 11 月，吉利银河 E5 全球累计销量突破 35 万辆，远销" data-title="吉利汽车将正式进入加拿大市场：首款车型 Geely E5 发布，2027 年上市" data-date="12-11 13:45" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-11 13:45</span>
          <span class="news-item-title">吉利汽车将正式进入加拿大市场：首款车型 Geely E5 发布，2027 年上市</span>
          <span class="news-value-point">💡 IT之家 12 月 11 日消息，当地时间 12 月 10 日，吉利汽车加拿大子公司正式宣布，2027 款 Geely E5（吉利银河 E5）将…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-11/10746802.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网重庆12月11日电 题：重庆北站北广场微改造纪实：打通城市门户“最后百米” 市民旅客“归途有光”" data-title="重庆北站北广场微改造纪实：打通城市门户“最后百米” 市民旅客“归途有光”" data-date="12-11 13:33" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-11 13:33</span>
          <span class="news-item-title">重庆北站北广场微改造纪实：打通城市门户“最后百米” 市民旅客“归途有光”</span>
          <span class="news-value-point">💡 中新网重庆12月11日电 题：重庆北站北广场微改造纪实：打通城市门户“最后百米” 市民旅客“归途有光”</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-11/10746797.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网伊春12月11日电(记者 刘璐)40米高的森林童话魔法雪堡矗立林间，815米雪滑道蜿蜒穿越林海……11日，记者从伊春市委宣传部获悉，今冬冰雪旅游新品“伊春·林都冰雪秘境”将于12月24日正式开园，以“冰雪+森林”的差异化特色，打造独具林区特色的冰雪文旅新地标。" data-title="伊春推出“林都冰雪秘境” 打造森林冰雪新地标" data-date="12-11 13:30" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-11 13:30</span>
          <span class="news-item-title">伊春推出“林都冰雪秘境” 打造森林冰雪新地标</span>
          <span class="news-value-point">💡 中新网伊春12月11日电(记者 刘璐)40米高的森林童话魔法雪堡矗立林间，815米雪滑道蜿蜒穿越林海……11日，记者从伊春市委宣传部获悉，今冬冰…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-11/10746790.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新社浙江台州12月11日电 题：千年橘乡丰收 台州涌泉拉长产业链致富" data-title="（走进中国乡村）千年橘乡丰收 台州涌泉拉长产业链致富" data-date="12-11 12:49" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-11 12:49</span>
          <span class="news-item-title">（走进中国乡村）千年橘乡丰收 台州涌泉拉长产业链致富</span>
          <span class="news-value-point">💡 中新社浙江台州12月11日电 题：千年橘乡丰收 台州涌泉拉长产业链致富</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-11/10746788.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新社安徽黄山12月11日电 题：“最佳旅游乡村”安徽西溪南：湿地会轮休 流量能共享" data-title="（走进中国乡村）“最佳旅游乡村”安徽西溪南：湿地会轮休 流量能共享" data-date="12-11 12:48" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-11 12:48</span>
          <span class="news-item-title">（走进中国乡村）“最佳旅游乡村”安徽西溪南：湿地会轮休 流量能共享</span>
          <span class="news-value-point">💡 中新社安徽黄山12月11日电 题：“最佳旅游乡村”安徽西溪南：湿地会轮休 流量能共享</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-11/10746789.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="12月10日14时52分，浙江宁波北仑区大碶街道宁波德业科技有限公司一车间和宁波睿诺包装材料有限公司起火。火情发生后，当地成立现场应急指挥部，全力开展人员搜救、现场排险等工作，迅速组织医疗专家开展伤员救治。火灾现场为单层大跨度钢结构厂房，堆放珍珠棉等大量易燃可燃材料，燃烧蔓延快、处置难度大。" data-title="浙江宁波一厂房火灾致3死33伤 企业涉事人员被控制" data-date="12-11 12:39" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-11 12:39</span>
          <span class="news-item-title">浙江宁波一厂房火灾致3死33伤 企业涉事人员被控制</span>
          <span class="news-value-point">💡 12月10日14时52分，浙江宁波北仑区大碶街道宁波德业科技有限公司一车间和宁波睿诺包装材料有限公司起火</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/040/374.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 11 日消息，今天（11 日）午间，比亚迪仰望汽车官微宣布：仰望 U9，确认加入《极限竞速：地平线 6》。这是该作首次亮相的中国纯电超跑。2027 年年初，全球玩家就能在游戏里开上这台中国纯电超跑。更多信息敬请期待。据IT之家了解，就在昨天，仰望 U9X 官宣正式入驻《Gran Turismo 7（GT 赛车 7 / 跑车浪漫旅 7）》游戏。官方表示，这台 503.17km/h 纪录超跑，以极致空气动力学，把地表极速力量带到 GT 赛道。而在刚刚落下帷幕的 TGA 2026 颁奖典礼中，微软 XBOX 宣布，《极限竞速：地平线 6》首个 DLC“赛车手乐园”将于 2027 年 1 月 21 日上线，玩家可通过《极限竞速：地平线 6》尊享版或尊享版升级包获得。相关阅读：《〈" data-title="中国纯电超跑“开进东京”！比亚迪仰望 U9 将加入《极限竞速：地平线 6》" data-date="12-11 12:32" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-11 12:32</span>
          <span class="news-item-title">中国纯电超跑“开进东京”！比亚迪仰望 U9 将加入《极限竞速：地平线 6》</span>
          <span class="news-value-point">💡 IT之家 12 月 11 日消息，今天（11 日）午间，比亚迪仰望汽车官微宣布：仰望 U9，确认加入《极限竞速：地平线 6》</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/040/373.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 11 日消息，在今天（11 日）午间的 TGA 2026 颁奖典礼上，微软 XBOX 宣布，《极限竞速：地平线 6》首个 DLC“赛车手乐园”将于 2027 年 1 月 21 日上线，玩家可通过《极限竞速：地平线 6》尊享版或尊享版升级包获得。《极限竞速：地平线 6》扩展包“赛车手乐园”将于 2027 年 1 月 21 日登陆所有平台。探索冲绳这片热带赛车手乐园，驾驶 10 款全新高性能赛车点燃街头！在惊心动魄的淘汰赛中证明实力，登顶四大风格各异的竞速舞台，向未尝败绩的“南部传奇”发起挑战。据IT之家此前报道，《极限竞速：地平线 6》将在今年年底前推出第 8 赛季“地平线假日”（Horizon Holidays）和第 9 赛季“传奇探险家”（Legendary Explo" data-title="《极限竞速：地平线 6》首个 DLC“赛车手乐园”明年 1 月 21 日上线" data-date="12-11 12:20" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-11 12:20</span>
          <span class="news-item-title">《极限竞速：地平线 6》首个 DLC“赛车手乐园”明年 1 月 21 日上线</span>
          <span class="news-value-point">💡 IT之家 12 月 11 日消息，在今天（11 日）午间的 TGA 2026 颁奖典礼上，微软 XBOX 宣布，《极限竞速：地平线 6》首个 D…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-11/10746769.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网沈阳12月11日电 (王艺霖 宋佳芮)“冬日雪暖阳·圆梦在沈阳”2026—2027沈阳冬季游暨冰雪梦工场主题乐园推介会10日在沈阳举行。会上正式发布今冬沈阳冰雪旅游整体布局，同时推出全新沉浸式冰雪童话项目“沈阳冰雪梦工场”，并以“圆梦”为核心筹备200余项特色活动。" data-title="沈阳开启2026—2027冬季游 200余项活动主打“圆梦”" data-date="12-11 11:24" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-11 11:24</span>
          <span class="news-item-title">沈阳开启2026—2027冬季游 200余项活动主打“圆梦”</span>
          <span class="news-value-point">💡 中新网沈阳12月11日电 (王艺霖 宋佳芮)“冬日雪暖阳·圆梦在沈阳”2026—2027沈阳冬季游暨冰雪梦工场主题乐园推介会10日在沈阳举行</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-11/10746754.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="眼下，受冷空气影响" data-title="睡觉时被窝突然起火！使用电热毯睡前一定要自查" data-date="12-11 11:05" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-11 11:05</span>
          <span class="news-item-title">睡觉时被窝突然起火！使用电热毯睡前一定要自查</span>
          <span class="news-value-point">💡 眼下，受冷空气影响</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/news/1054482/big-walk-developer-says-free-palestine-and-calls-for-xbox-boycott-at-the-game-awards" target="_blank" rel="noopener" data-cat="zonghe" data-summary="《大行进》的游戏工作室House House刚刚在“游戏大奖”上荣获“有影响力的游戏”奖，开发人员Jake Strasser向观众传达了一条信息，并赢得了25秒的掌声：“解放巴勒斯坦。” 在让观众鼓掌近半分钟后，" data-title="Big Walk developer says ‘Free Palestine’ and calls for Xbox boycott at The Game Awards" data-date="12-11 10:57" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-11 10:57</span>
          <span class="news-item-title">《大行进》（Big Walk）的开发者在“游戏大奖”（The Game Awards）上高呼“解放巴勒斯坦”，并号召抵制Xbox</span>
          <span class="news-item-title-en">Big Walk developer says ‘Free Palestine’ and calls for Xbox boycott at The Game Awards</span>
          <span class="news-value-point">💡 《大行进》的游戏工作室House House刚刚在“游戏大奖”上荣获“有影响力的游戏”奖，开发人员Jake Strasser向观众传达了一条信息…</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cmdx1dggpe92o/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中国移民梁杰财在纽约地铁遇袭身亡，让外界再次关注当地公共交通系统的治安问题。" data-title="纽约地铁有多少罪案？" data-date="12-11 10:36" data-source="BBC">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-11 10:36</span>
          <span class="news-item-title">纽约地铁有多少罪案？</span>
          <span class="news-value-point">💡 中国移民梁杰财在纽约地铁遇袭身亡，让外界再次关注当地公共交通系统的治安问题</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/entertainment/1054431/fallout-season-3-trailer-amazon-prime-video" target="_blank" rel="noopener" data-cat="zonghe" data-summary="2027年的夏天看起来像末日后的夏天。亚马逊透露，其真人版《辐射》系列的第三季将于明年夏天首播，我们还观看了一段非常简短的预告片，暗示了即将上映的内容。预告片时长不到一分钟，但" data-title="Fallout season 3 streams in the summer" data-date="12-11 09:59" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-11 09:59</span>
          <span class="news-item-title">《辐射》第3季将于夏季上线</span>
          <span class="news-item-title-en">Fallout season 3 streams in the summer</span>
          <span class="news-value-point">💡 2027年的夏天看起来像末日后的夏天</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/games/1054313/bioshock-memento-mori-remake" target="_blank" rel="noopener" data-cat="zonghe" data-summary="《生化奇兵》强势回归。在“游戏大奖”（The Game Awards）颁奖典礼上，2K公布了两款即将推出的《生化奇兵》游戏的详情：一款名为《生化奇兵：Memento Mori》的新游戏，以及该系列首款游戏的重制版。《Memento Mori》尚未确定发售窗口期" data-title="The next BioShock is a new shooter called Memento Mori" data-date="12-11 09:29" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-11 09:29</span>
          <span class="news-item-title">下一款《生化奇兵》是一款名为《Memento Mori》的新射击游戏</span>
          <span class="news-item-title-en">The next BioShock is a new shooter called Memento Mori</span>
          <span class="news-value-point">💡 《生化奇兵》强势回归</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-11 14:00（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
