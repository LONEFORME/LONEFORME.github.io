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
      <span>2026-12-11 00:04 抓取更新</span>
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
        <span class="channel-count">53</span>
      </button>
      <button class="channel-btn" onclick="filterNewsChannel('shizheng', this)">
        <span>🏛️ 时政与国际</span>
        <span class="channel-count">10</span>
      </button>
      <button class="channel-btn" onclick="filterNewsChannel('keji', this)">
        <span>🤖 AI模型 & 芯片算力</span>
        <span class="channel-count">15</span>
      </button>
      <button class="channel-btn" onclick="filterNewsChannel('zuqiu', this)">
        <span>⚽ 英超与足球风云</span>
        <span class="channel-count">13</span>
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
  <div class="ov-item"><span class="ov-num">53</span><span class="ov-label">今日动态</span></div>
  <div class="ov-item"><span class="ov-num">8</span><span class="ov-label">独立信源</span></div>
  <div class="ov-item"><span class="ov-num">4</span><span class="ov-label">覆盖频道</span></div>
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×15 · 天空体育×12</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.chinanews.com.cn/gj/2026/12-10/10746602.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社伦敦12月10日电 (记者 欧阳开宇)英国内政部10日宣布，暂停向厄立特里亚公民签发访客签证，以此施压厄方配合接收遣返移民。这是英国首次针对单一国家实施全覆盖访客签证暂停措施。" data-title="英国暂停向厄立特里亚公民发放访客签证" data-date="12-10 23:55" data-source="中国新闻网">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
        <span class="hero-featured-date">🕒 12-10 23:55</span>
      </div>
      <h2 class="hero-featured-title">英国暂停向厄立特里亚公民发放访客签证</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.ithome.com/1/040/189.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 10 日消息，Siri 联合创始人汤姆 · 格鲁伯（Tom Gruber）正与 AI 企业家本 · 维戈达（Ben Vigoda）合作成立非营利组织 Agentic Ecommerce Commons，计划制定一套面向 AI 购物智能体的开放通信协议，希望让 AI 智能体在网购过程中更好地维护消费者利益，帮助用户识别虚假商品信息、筛选可靠商家并争取更合适的交易条件。据《连线》（WIRED）当地时间 12 月 9 日报道，随着 AI 智能体逐渐具备自主搜索商品、比较价格乃至完成购买的能力，格鲁伯认为，消费者需要关注一个问题：这些 AI 智能体究竟代表谁的利益？他指出，现有 AI 服务背后的商业模式可能影响商品推荐结果。例如，Meta 和 OpenAI 均拥有广告业务，理论上" data-title="AI 购物也能货比三家：苹果 Siri 联合创始人拟制定 AI 购物智能体开放协议，希望能帮消费者争取到最优惠的价格" data-date="12-10 23:26" data-source="IT之家">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-cn">🇨🇳 IT之家</span>
      </div>
      <p class="hero-sub-title">AI 购物也能货比三家：苹果 Siri 联合创始人拟制定 AI 购物智能体开放协议，希望能帮消费者争取到最优惠的价格</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/football/news/12040/13622308/why-have-liverpool-not-kicked-on-under-andoni-iraola-after-manchester-united-thrashing-in-november" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="利物浦回来了。弗洛里安·维尔茨这块拼图的最后一块终于拼上了，主场以 4-0 大胜曼联，让人看到了希望，安多尼·伊拉奥拉已经打造出了一支与他的理念相符的球队。" data-title="Why has Liverpool&#39;s uptick stalled under Iraola?" data-date="12-10 23:50" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">为什么利物浦在伊拉奥拉的带领下势头停滞不前？</p>
    </a>
    <a class="hero-sub-card" href="https://techcrunch.com/2026/12/10/muse-now-integrates-with-adobe-hubspot-and-more-business-platforms/" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Muse 已经与 Shopify 和 Slack 等数十款热门商务应用程序实现了互通，现在还将与 Adobe、Airtable、Gusto、Hootsuite、HubSpot、Xero 和 Zendesk 实现互通。" data-title="Muse now integrates with Adobe, HubSpot, and more business platforms" data-date="12-11 00:00" data-source="TechCrunch">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
      </div>
      <p class="hero-sub-title">Muse 现在已与 Adobe、HubSpot 和更多业务平台集成</p>
    </a>
  </div>
</div>
<div class="news-grid">
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🏛️</span>
      <span class="news-category-title">时政要闻 & 国际动态</span>
      <span class="news-category-count">10 条</span>
    </div>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-10/10746602.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社伦敦12月10日电 (记者 欧阳开宇)英国内政部10日宣布，暂停向厄立特里亚公民签发访客签证，以此施压厄方配合接收遣返移民。这是英国首次针对单一国家实施全覆盖访客签证暂停措施。" data-title="英国暂停向厄立特里亚公民发放访客签证" data-date="12-10 23:55" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-10 23:55</span>
          <span class="news-item-title">英国暂停向厄立特里亚公民发放访客签证</span>
          <span class="news-value-point">💡 中新社伦敦12月10日电 (记者 欧阳开宇)英国内政部10日宣布，暂停向厄立特里亚公民签发访客签证，以此施压厄方配合接收遣返移民</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-10/10746567.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社广州12月10日电 (王华 王新凯)2026年全球市长论坛暨第七届广州国际城市创新奖系列活动10日正式开幕。来自摩洛哥拉巴特、土耳其比莱吉克、巴西圣保罗、中国天津、肯尼亚塔拉卡尼西郡的五个项目获得第七届广州国际城市创新奖(广州奖)。" data-title="2026年全球市长论坛开幕 五个项目获“广州奖”" data-date="12-10 23:48" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-10 23:48</span>
          <span class="news-item-title">2026年全球市长论坛开幕 五个项目获“广州奖”</span>
          <span class="news-value-point">💡 中新社广州12月10日电 (王华 王新凯)2026年全球市长论坛暨第七届广州国际城市创新奖系列活动10日正式开幕</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-10/10746565.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月10日电 (记者 李京泽)中国公共外交协会10日在北京举办“持之以恒推进全面从严治党的时代价值和世界意义”主题“临甲7号沙龙”。专家在沙龙上表示，中共推进全面从严治党，以党建保障中国式现代化建设，让建设成果惠及民众，这一实践为全球政党治理提供有益借鉴。" data-title="专家谈中共推进全面从严治党：为全球政党治理提供有益借鉴" data-date="12-10 23:47" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-10 23:47</span>
          <span class="news-item-title">专家谈中共推进全面从严治党：为全球政党治理提供有益借鉴</span>
          <span class="news-value-point">💡 中新社北京12月10日电 (记者 李京泽)中国公共外交协会10日在北京举办“持之以恒推进全面从严治党的时代价值和世界意义”主题“临甲7号沙龙”</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-10/10746582.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网哈尔滨12月10日电 (记者 史轶夫)以“约会哈尔滨冰雪暖世界”为主题的2026黑龙江省入境旅游推介会于10日在哈尔滨举行，立足“拓市场、塑品牌、促合作”，通过沉浸式推介、一对一对接，推动境外客源需求与黑龙江文旅资源的供给精准衔接。" data-title="黑龙江入境旅游推介会在哈举行 境外旅行商共拓冰雪海外市场" data-date="12-10 23:45" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-10 23:45</span>
          <span class="news-item-title">黑龙江入境旅游推介会在哈举行 境外旅行商共拓冰雪海外市场</span>
          <span class="news-value-point">💡 中新网哈尔滨12月10日电 (记者 史轶夫)以“约会哈尔滨冰雪暖世界”为主题的2026黑龙江省入境旅游推介会于10日在哈尔滨举行，立足“拓市场、…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-10/10746576.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网天津12月10日电 (薛淳月)天津市民政局局长朱峰9日表示，天津正探索建立老年人意定监护实施机制，明确“确认条件、选定监护人”“签订书面《意定监护协议》”“选择公证或见证路径”三步办理路径，以应对失能失智老人面临的现实难题。" data-title="天津推进老年人意定监护制度落地 明确三步办理路径" data-date="12-10 23:41" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-10 23:41</span>
          <span class="news-item-title">天津推进老年人意定监护制度落地 明确三步办理路径</span>
          <span class="news-value-point">💡 中新网天津12月10日电 (薛淳月)天津市民政局局长朱峰9日表示，天津正探索建立老年人意定监护实施机制，明确“确认条件、选定监护人”“签订书面《…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-10/10746536.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网圣保罗12月10日电 (记者 林春茵)当地时间12月9日，巴西圣保罗市议会以46票赞成、1票反对、1票弃权的表决结果二读通过第1474/2025号法案，拟将农历三月廿三妈祖诞辰日定为“圣母妈祖纪念日”，纳入圣保罗市官方活动日历。" data-title="“圣母妈祖纪念日”法案获巴西圣保罗市议会表决通过" data-date="12-10 22:45" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-10 22:45</span>
          <span class="news-item-title">“圣母妈祖纪念日”法案获巴西圣保罗市议会表决通过</span>
          <span class="news-value-point">💡 中新网圣保罗12月10日电 (记者 林春茵)当地时间12月9日，巴西圣保罗市议会以46票赞成、1票反对、1票弃权的表决结果二读通过第1474/2…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-10/10746549.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月10日电 综合俄媒报道，当地时间10日，俄罗斯总统普京“年度盘点”活动在莫斯科举行，持续了大约四个小时。活动期间，普京谈及俄美关系、俄乌局势、俄罗斯同北约关系等议题，对2026年俄国内重要事务和重大国际问题进行了总结。" data-title="最新涉华表态、回应“邀请美国第一夫人赴俄工作”、喊话泽连斯基来莫斯科、自曝没有失眠困扰……普京四小时“年度盘点”活动一文速览" data-date="12-10 22:39" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-10 22:39</span>
          <span class="news-item-title">最新涉华表态、回应“邀请美国第一夫人赴俄工作”、喊话泽连斯基来莫斯科、自曝没有失眠困扰……普京四小时“年度盘点”活动一文速览</span>
          <span class="news-value-point">💡 中新网12月10日电 综合俄媒报道，当地时间10日，俄罗斯总统普京“年度盘点”活动在莫斯科举行，持续了大约四个小时</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-10/10746445.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="以色列看守政府总理内塔尼亚胡可能要离开他在议会的办公室了。而他在总理职位上的日子，或许也已进入倒计时。" data-title="内塔尼亚胡被要求腾出议会办公室！艾森科特新政府即将接受信任投票，以色列政坛或迎来变局" data-date="12-10 20:41" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-10 20:41</span>
          <span class="news-item-title">内塔尼亚胡被要求腾出议会办公室！艾森科特新政府即将接受信任投票，以色列政坛或迎来变局</span>
          <span class="news-value-point">💡 以色列看守政府总理内塔尼亚胡可能要离开他在议会的办公室了</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-10/10746441.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="俄罗斯总统普京10日表示，如果乌克兰总统泽连斯基希望举行会晤，可以前往莫斯科，俄方将确保其安全。" data-title="普京：若泽连斯基希望举行会晤 可前往莫斯科" data-date="12-10 20:36" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-10 20:36</span>
          <span class="news-item-title">普京：若泽连斯基希望举行会晤 可前往莫斯科</span>
          <span class="news-value-point">💡 俄罗斯总统普京10日表示，如果乌克兰总统泽连斯基希望举行会晤，可以前往莫斯科，俄方将确保其安全</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-10/10746402.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月10日电 据俄罗斯卫星通讯社报道，俄罗斯总统普京10日表示，发展对华关系是俄罗斯外交优先方向。" data-title="普京：发展对华关系是俄罗斯外交优先方向" data-date="12-10 19:47" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-10 19:47</span>
          <span class="news-item-title">普京：发展对华关系是俄罗斯外交优先方向</span>
          <span class="news-value-point">💡 中新网12月10日电 据俄罗斯卫星通讯社报道，俄罗斯总统普京10日表示，发展对华关系是俄罗斯外交优先方向</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.ithome.com/1/040/189.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 10 日消息，Siri 联合创始人汤姆 · 格鲁伯（Tom Gruber）正与 AI 企业家本 · 维戈达（Ben Vigoda）合作成立非营利组织 Agentic Ecommerce Commons，计划制定一套面向 AI 购物智能体的开放通信协议，希望让 AI 智能体在网购过程中更好地维护消费者利益，帮助用户识别虚假商品信息、筛选可靠商家并争取更合适的交易条件。据《连线》（WIRED）当地时间 12 月 9 日报道，随着 AI 智能体逐渐具备自主搜索商品、比较价格乃至完成购买的能力，格鲁伯认为，消费者需要关注一个问题：这些 AI 智能体究竟代表谁的利益？他指出，现有 AI 服务背后的商业模式可能影响商品推荐结果。例如，Meta 和 OpenAI 均拥有广告业务，理论上" data-title="AI 购物也能货比三家：苹果 Siri 联合创始人拟制定 AI 购物智能体开放协议，希望能帮消费者争取到最优惠的价格" data-date="12-10 23:26" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-10 23:26</span>
          <span class="news-item-title">AI 购物也能货比三家：苹果 Siri 联合创始人拟制定 AI 购物智能体开放协议，希望能帮消费者争取到最优惠的价格</span>
          <span class="news-value-point">💡 IT之家 12 月 10 日消息，Siri 联合创始人汤姆 · 格鲁伯（Tom Gruber）正与 AI 企业家本 · 维戈达（Ben Vigo…</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/10/sunflowers-ai-email-app-is-designed-to-make-your-inbox-a-calmer-place/" target="_blank" rel="noopener" data-cat="keji" data-summary="Sunflower 获得了 420 万美元的种子轮融资，利用人工智能来个性化您的收件箱，减少杂乱无章的邮件，并帮助您以自己的语气回复电子邮件。" data-title="Sunflower’s AI email app is designed to make your inbox a calmer place" data-date="12-10 23:20" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-10 23:20</span>
          <span class="news-item-title">Sunflower的AI电子邮件应用旨在让您的收件箱变得更清爽</span>
          <span class="news-item-title-en">Sunflower’s AI email app is designed to make your inbox a calmer place</span>
          <span class="news-value-point">💡 Sunflower 获得了 420 万美元的种子轮融资，利用人工智能来个性化您的收件箱，减少杂乱无章的邮件，并帮助您以自己的语气回复电子邮件</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/040/187.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 10 日消息，技嘉董事长叶培城今日出席技嘉旗下技钢科技 GAIFA 算力中心启用暨技算力正式营运记者会时，谈到了有关英伟达受管制 AI 芯片疑似经第三地流入中国的争议。他表示，技嘉将进一步加强客户审核机制，未来必须完成事先送审、事先审核，确认通过后才会安排服务器生产和发货。他强调，公司与客户签订的合约明确禁止产品转运，若发现客户违规，公司将依法依约追究责任。他还表示，技嘉一直按照法规执行出货，确保相关业务合法合规，但部分媒体报道存在偏颇和穿凿附会，对一家负责任的企业并不公平。对于客户擅自将产品转运至其他国家或地区的情况，叶培城表示，技嘉在出货合约中已经明确约定禁止转运，货物交付至哪个国家，就应当留在该国。如果客户私下违规转运，公司将依法依约处理，不允许类似情况反复发生。此" data-title="技嘉董事长叶培城回应英伟达 Blackwell 服务器不小心流入上海：合约明确禁止转运，违规将依法追责" data-date="12-10 23:19" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-10 23:19</span>
          <span class="news-item-title">技嘉董事长叶培城回应英伟达 Blackwell 服务器不小心流入上海：合约明确禁止转运，违规将依法追责</span>
          <span class="news-value-point">💡 IT之家 12 月 10 日消息，技嘉董事长叶培城今日出席技嘉旗下技钢科技 GAIFA 算力中心启用暨技算力正式营运记者会时，谈到了有关英伟达受…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/cpus/hp-confirms-next-gen-amd-zen-6-mobile-processors-will-arrive-by-summer-next-year-elitebook-x-g3-launches-with-amd-and-intel-nova-lake-in-2027" target="_blank" rel="noopener" data-cat="keji" data-summary="惠普确认，其EliteBook G3a将于夏季搭载新一代AMD处理器上市，这终于为备受期待的AMD Zen 6的发布确定了时间表。" data-title="HP confirms next-gen AMD Zen 6 mobile processors will arrive by summer next year" data-date="12-10 23:02" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-10 23:02</span>
          <span class="news-item-title">惠普确认下一代AMD Zen 6移动处理器将于明年夏季面世</span>
          <span class="news-item-title-en">HP confirms next-gen AMD Zen 6 mobile processors will arrive by summer next year</span>
          <span class="news-value-point">💡 惠普确认，其EliteBook G3a将于夏季搭载新一代AMD处理器上市，这终于为备受期待的AMD Zen 6的发布确定了时间表</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/podcast/1049441/anthropic-ai-structure-noah-feldman-corporate-governance-ipo-control-dario-amodei" target="_blank" rel="noopener" data-cat="keji" data-summary="今天，我将与哈佛法学院教授诺亚·费尔德曼（Noah Feldman）进行对话。他曾协助设计了Anthropic极为独特的公司结构，该结构的一个特点是设立了一个长期利益信托（LTBT），该信托有权聘任和解聘董事会的大多数成员，并持有公司单一的S股。" data-title="Meet the man who designed Anthropic’s wild corporate structure" data-date="12-10 23:00" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-10 23:00</span>
          <span class="news-item-title">认识一下这位设计了Anthropic大胆公司架构的人</span>
          <span class="news-item-title-en">Meet the man who designed Anthropic’s wild corporate structure</span>
          <span class="news-value-point">💡 今天，我将与哈佛法学院教授诺亚·费尔德曼（Noah Feldman）进行对话</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/10/nscales-anthropic-data-center-on-hold-as-nvidias-austerity-bites/" target="_blank" rel="noopener" data-cat="keji" data-summary="Nvidia的紧缩时代似乎正在影响Nscale，该公司表示，其正在为Anthropic建造的数据中心已暂停施工。" data-title="Nscale’s Anthropic data center on hold as Nvidia’s austerity bites" data-date="12-10 22:58" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-10 22:58</span>
          <span class="news-item-title">受Nvidia紧缩政策影响，Nscale的Anthropic数据中心暂停建设</span>
          <span class="news-item-title-en">Nscale’s Anthropic data center on hold as Nvidia’s austerity bites</span>
          <span class="news-value-point">💡 Nvidia的紧缩时代似乎正在影响Nscale，该公司表示，其正在为Anthropic建造的数据中心已暂停施工</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/tech/1053563/google-gemini-for-home-assistant-remember-saved-info" target="_blank" rel="noopener" data-cat="keji" data-summary="昨天，Google宣布了Google Home和Gemini for Home的下一次双周更新。除了本月晚些时候 Google 将 Gemini for Home 的抢先体验扩展到更多国家/地区（包括巴西、印度和韩国）之外，Google Home Premium 还将……" data-title="You can now ask Gemini for Home to remember things you might forget" data-date="12-10 22:33" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-10 22:33</span>
          <span class="news-item-title">您现在可以要求 Gemini for Home 记住您可能会忘记的事情</span>
          <span class="news-item-title-en">You can now ask Gemini for Home to remember things you might forget</span>
          <span class="news-value-point">💡 昨天，Google宣布了Google Home和Gemini for Home的下一次双周更新</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/lawsuit-claims-anthropic-ceo-dario-amodei-admitted-to-authorizing-torrented-music-for-use-training-ai-being-sued-for-usd107-million-over-700-works-identified-as-torrented-with-a-further-20-000-allegedly-illegally-used-for-ai-training" target="_blank" rel="noopener" data-cat="keji" data-summary="音乐出版商在发现他们的音乐作品在Anthropic从LibGen和PiLiMi下载的数百万本书籍中被盗版后，对Anthropic提起诉讼。" data-title="$107 million lawsuit claims Anthropic CEO Dario Amodei admitted to authorizing torrented music for use training AI" data-date="12-10 22:20" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-10 22:20</span>
          <span class="news-item-title">一项1.07亿美元的诉讼指控Anthropic首席执行官Dario Amodei承认授权使用通过BT下载的音乐来训练人工智能</span>
          <span class="news-item-title-en">$107 million lawsuit claims Anthropic CEO Dario Amodei admitted to authorizing torrented music for use training AI</span>
          <span class="news-value-point">💡 音乐出版商在发现他们的音乐作品在Anthropic从LibGen和PiLiMi下载的数百万本书籍中被盗版后，对Anthropic提起诉讼</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/10/business/nvidia-europe-asml-us.html" target="_blank" rel="noopener" data-cat="keji" data-summary="欧洲长期以来一直处于超级大国争夺科技霸权的漩涡之中。如今，在有证据表明美国监管不力而加剧了人们的疑虑之际，欧洲正在权衡自身的利益。" data-title="Nvidia Saga Is a ‘Game Changer’ for Europe’s Ties to the U.S. and China" data-date="12-10 22:11" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-10 22:11</span>
          <span class="news-item-title">英伟达事件是欧洲与美国和中国关系的“转折点”</span>
          <span class="news-item-title-en">Nvidia Saga Is a ‘Game Changer’ for Europe’s Ties to the U.S. and China</span>
          <span class="news-value-point">💡 欧洲长期以来一直处于超级大国争夺科技霸权的漩涡之中</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/tech/1053553/warby-parker-gentle-monster-google-android-xr-smart-glasses-hands-on" target="_blank" rel="noopener" data-cat="keji" data-summary="本周早些时候，我站在纽约公共图书馆外面，在出租车的喧嚣声中大声喊叫，与Gemini聊天。我戴着一副 Android XR 眼镜，通过它听取 AI 助手的建议，它向我推荐了几家附近的咖啡馆，这些咖啡馆供应" data-title="I wore Google’s trendy new AI glasses for a week" data-date="12-10 22:00" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-10 22:00</span>
          <span class="news-item-title">我戴了一周谷歌的时尚新款AI眼镜</span>
          <span class="news-item-title-en">I wore Google’s trendy new AI glasses for a week</span>
          <span class="news-value-point">💡 本周早些时候，我站在纽约公共图书馆外面，在出租车的喧嚣声中大声喊叫，与Gemini聊天</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/policy/nvidia-smuggling-whistleblower-claims-they-were-fired-by-supermicro-a-month-after-raising-export-control-concerns-former-sales-director-was-fired-because-of-subpar-performance-company-claims" target="_blank" rel="noopener" data-cat="keji" data-summary="约书亚·布朗声称，在公司庆祝与中国科学技术大学达成一项交易后，他曾向公司高管发送电子邮件，指出可能存在违反出口管制规定的行为。" data-title="Nvidia smuggling whistleblower claims they were fired by Supermicro a month after raising export control concerns" data-date="12-10 21:22" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-10 21:22</span>
          <span class="news-item-title">Nvidia走私举报人声称，在提出出口管制问题一个月后，他们被Supermicro解雇。</span>
          <span class="news-item-title-en">Nvidia smuggling whistleblower claims they were fired by Supermicro a month after raising export control concerns</span>
          <span class="news-value-point">💡 约书亚·布朗声称，在公司庆祝与中国科学技术大学达成一项交易后，他曾向公司高管发送电子邮件，指出可能存在违反出口管制规定的行为</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/data-centers/spacex-wins-vote-for-controversial-usd50-billion-6-gigawatt-colossus-3-ai-data-center-in-arizona-despite-huge-public-opposition-residents-boo-approval-after-nearly-10-hour-hearing-which-saw-concerns-raised-over-water-power-and-wildlife" target="_blank" rel="noopener" data-cat="keji" data-summary="尽管在近10个小时的公开会议上公众强烈反对，但亚利桑那州的一个分区委员会仍批准SpaceX使用该地块建造一座新的6吉瓦人工智能数据中心。" data-title="SpaceX wins 7-2 zoning vote for $50 billion, 6-gigawatt Colossus 3 AI data center in Arizona despite huge public opposition" data-date="12-10 20:35" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-10 20:35</span>
          <span class="news-item-title">尽管公众强烈反对，SpaceX仍以7票赞成、2票反对的投票结果，赢得了在亚利桑那州建设耗资500亿美元、装机容量6吉瓦的Colossus 3人工智能数据中心的用地规划许可。</span>
          <span class="news-item-title-en">SpaceX wins 7-2 zoning vote for $50 billion, 6-gigawatt Colossus 3 AI data center in Arizona despite huge public opposition</span>
          <span class="news-value-point">💡 尽管在近10个小时的公开会议上公众强烈反对，但亚利桑那州的一个分区委员会仍批准SpaceX使用该地块建造一座新的6吉瓦人工智能数据中心</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/10/technology/jensen-huang-house-intelligence-committee-hearing.html" target="_blank" rel="noopener" data-cat="keji" data-summary="深陷困境的英伟达首席执行官将在两周内第三次出席国会听证会。预计他将在闭门会议上讨论机密事项。" data-title="Nvidia CEO Jensen Huang to Testify Before House Intelligence Panel in Closed" data-date="12-10 18:04" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-10 18:04</span>
          <span class="news-item-title">英伟达首席执行官黄仁勋将在众议院情报委员会闭门听证会上作证</span>
          <span class="news-item-title-en">Nvidia CEO Jensen Huang to Testify Before House Intelligence Panel in Closed</span>
          <span class="news-value-point">💡 深陷困境的英伟达首席执行官将在两周内第三次出席国会听证会</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/10/us/politics/democrats-artificial-intelligence-bailout.html" target="_blank" rel="noopener" data-cat="keji" data-summary="参议员亚当·B·希夫（Adam B. Schiff）和众议员亚历山德里亚·奥卡西奥-科尔特斯（Alexandria Ocasio-Cortez）正在提出一项不具约束力的决议，该决议将使联邦政府对与人工智能相关的经济衰退所作出的任何应对措施都侧重于工人阶级和社区。" data-title="Democrats Propose Bill Putting Congress on Record Against an A.I. Bailout" data-date="12-10 18:04" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-10 18:04</span>
          <span class="news-item-title">民主党人提出议案，要求国会正式反对人工智能纾困</span>
          <span class="news-item-title-en">Democrats Propose Bill Putting Congress on Record Against an A.I. Bailout</span>
          <span class="news-value-point">💡 参议员亚当·B·希夫（Adam B. Schiff）和众议员亚历山德里亚·奥卡西奥-科尔特斯（Alexandria Ocasio-Cortez）…</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/c63rgyl7w73eo/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="keji" data-summary="黄仁勋的行为已引发多项针对 Nvidia 业务运作的调查。" data-title="Nvidia将黄仁勋年薪降至1美元 涉中国间谍丑闻恐面临巨额罚款" data-date="12-10 11:04" data-source="BBC">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-10 11:04</span>
          <span class="news-item-title">Nvidia将黄仁勋年薪降至1美元 涉中国间谍丑闻恐面临巨额罚款</span>
          <span class="news-value-point">💡 黄仁勋的行为已引发多项针对 Nvidia 业务运作的调查</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">13 条</span>
    </div>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13622308/why-have-liverpool-not-kicked-on-under-andoni-iraola-after-manchester-united-thrashing-in-november" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="利物浦回来了。弗洛里安·维尔茨这块拼图的最后一块终于拼上了，主场以 4-0 大胜曼联，让人看到了希望，安多尼·伊拉奥拉已经打造出了一支与他的理念相符的球队。" data-title="Why has Liverpool&#39;s uptick stalled under Iraola?" data-date="12-10 23:50" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-10 23:50</span>
          <span class="news-item-title">为什么利物浦在伊拉奥拉的带领下势头停滞不前？</span>
          <span class="news-item-title-en">Why has Liverpool's uptick stalled under Iraola?</span>
          <span class="news-value-point">💡 利物浦回来了</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13622308/why-have-liverpool-not-kicked-on-under-andoni-iraola-after-manchester-united-thrashing-in-november" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="利物浦回来了。弗洛里安·维尔茨这块拼图的最后一块终于拼上了，主场以 4-0 大胜曼联，让人看到了希望，安多尼·伊拉奥拉已经打造出了一支与他的理念相符的球队。" data-title="Why has Liverpool&#39;s uptick stalled under Iraola?" data-date="12-10 23:50" data-source="天空体育">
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
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13025489/tottenham-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Spurs latest: De Zerbi has &#39;good relationship&#39; with Udogie after cryptic messages" data-title="Spurs latest: De Zerbi has &#39;good relationship&#39; with Udogie after cryptic messages" data-date="12-10 22:15" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-10 22:15</span>
          <span class="news-item-title">热刺最新消息：在神秘信息之后，德泽尔比与乌多吉“关系良好”</span>
          <span class="news-item-title-en">Spurs latest: De Zerbi has 'good relationship' with Udogie after cryptic messages</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025489/tottenham-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Spurs latest: De Zerbi has &#39;good relationship&#39; with Udogie after cryptic messages" data-title="Spurs latest: De Zerbi has &#39;good relationship&#39; with Udogie after cryptic messages" data-date="12-10 22:15" data-source="天空体育">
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
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c6z0v0r9n5vko?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="阿斯顿维拉主教练乌奈·埃梅里签下新合同，合同期至 2031 年。" data-title="Emery signs new Villa deal until 2031" data-date="12-10 19:03" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-10 19:03</span>
          <span class="news-item-title">埃梅里与阿斯顿维拉签下新合同，直至 2031 年</span>
          <span class="news-item-title-en">Emery signs new Villa deal until 2031</span>
          <span class="news-value-point">💡 阿斯顿维拉主教练乌奈·埃梅里签下新合同，合同期至 2031 年</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13622232/arsenal-were-opened-up-by-real-madrid-but-champions-league-loss-also-highlighted-need-for-attacking-investment" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="周三，阿森纳在欧冠主场以 2-4 惨败于皇家马德里，被狠狠泼了一盆冷水。" data-title="Errors at the back, short in attack - Arsenal&#39;s issues exposed" data-date="12-10 18:45" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-10 18:45</span>
          <span class="news-item-title">后防失误，进攻乏力——阿森纳的问题暴露无遗</span>
          <span class="news-item-title-en">Errors at the back, short in attack - Arsenal's issues exposed</span>
          <span class="news-value-point">💡 周三，阿森纳在欧冠主场以 2-4 惨败于皇家马德里，被狠狠泼了一盆冷水</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13608449/aston-villa-manager-unai-emery-commits-long-term-future-to-club-by-signing-new-contract-until-2031" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="乌奈·埃梅里与阿斯顿维拉俱乐部签下了一份新的五年合同，将自己的未来托付给了这家俱乐部。" data-title="Emery signs new long-term Aston Villa deal" data-date="12-10 18:41" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-10 18:41</span>
          <span class="news-item-title">埃梅里与阿斯顿维拉签下新长期合同</span>
          <span class="news-item-title-en">Emery signs new long-term Aston Villa deal</span>
          <span class="news-value-point">💡 乌奈·埃梅里与阿斯顿维拉俱乐部签下了一份新的五年合同，将自己的未来托付给了这家俱乐部</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025486/arsenal-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Arsenal latest: How short-corner tactics against Real Madrid confused fans" data-title="Arsenal latest: How short-corner tactics against Real Madrid confused fans" data-date="12-10 18:22" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-10 18:22</span>
          <span class="news-item-title">阿森纳最新消息：对阵皇家马德里的短角球战术让球迷感到困惑</span>
          <span class="news-item-title-en">Arsenal latest: How short-corner tactics against Real Madrid confused fans</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://techcrunch.com/2026/12/10/muse-now-integrates-with-adobe-hubspot-and-more-business-platforms/" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Muse 已经与 Shopify 和 Slack 等数十款热门商务应用程序实现了互通，现在还将与 Adobe、Airtable、Gusto、Hootsuite、HubSpot、Xero 和 Zendesk 实现互通。" data-title="Muse now integrates with Adobe, HubSpot, and more business platforms" data-date="12-11 00:00" data-source="TechCrunch">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-11 00:00</span>
          <span class="news-item-title">Muse 现在已与 Adobe、HubSpot 和更多业务平台集成</span>
          <span class="news-item-title-en">Muse now integrates with Adobe, HubSpot, and more business platforms</span>
          <span class="news-value-point">💡 Muse 已经与 Shopify 和 Slack 等数十款热门商务应用程序实现了互通，现在还将与 Adobe、Airtable、Gusto、Ho…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/external-ssds/samsung-portable-ssd-p7-1tb-review" target="_blank" rel="noopener" data-cat="zonghe" data-summary="三星的便携式固态硬盘 P7 在突发测试和任务中表现出色，速度接近 4,000 MB/s，价格低于同系列的 P9。但是，专业用户或只想获得持续速度的用户可能需要另寻他处。" data-title="Samsung Portable SSD P7 1TB review: A bursty, good first impression" data-date="12-11 00:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-11 00:00</span>
          <span class="news-item-title">三星便携式固态硬盘P7 1TB评测：速度迅猛，第一印象良好</span>
          <span class="news-item-title-en">Samsung Portable SSD P7 1TB review: A bursty, good first impression</span>
          <span class="news-value-point">💡 三星的便携式固态硬盘 P7 在突发测试和任务中表现出色，速度接近 4,000 MB/s，价格低于同系列的 P9</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/streaming/1053585/youtube-books-section-launch" target="_blank" rel="noopener" data-cat="zonghe" data-summary="YouTube 正在推出一个专门用于书籍相关视频和有声读物的全新空间。全新的 youtube.com/books 版块按类型对有声读物进行归类，让您更轻松地找到创作者主持的书友会、跟读、书评、内容回顾等。" data-title="YouTube is launching a new hub that’s all about books" data-date="12-11 00:00" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-11 00:00</span>
          <span class="news-item-title">YouTube即将推出一个全新的图书中心</span>
          <span class="news-item-title-en">YouTube is launching a new hub that’s all about books</span>
          <span class="news-value-point">💡 YouTube 正在推出一个专门用于书籍相关视频和有声读物的全新空间</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/darts/news/12040/13622269/world-darts-championship-cameron-menzies-wants-better-memories-at-alexandra-palace-and-to-move-on-from-table-punch" target="_blank" rel="noopener" data-cat="zonghe" data-summary="卡梅伦·门齐斯希望在今年的世界飞镖锦标赛上收获“更美好的回忆”，一年前，他在亚历山德拉宫早早出局，登上了不愿看到的头条新闻。" data-title="Menzies wants &#39;better memories&#39; at Worlds and to move past table punch" data-date="12-11 00:00" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-11 00:00</span>
          <span class="news-item-title">Menzies 希望在世锦赛上留下“更美好的回忆”，并忘掉捶桌事件</span>
          <span class="news-item-title-en">Menzies wants 'better memories' at Worlds and to move past table punch</span>
          <span class="news-value-point">💡 卡梅伦·门齐斯希望在今年的世界飞镖锦标赛上收获“更美好的回忆”，一年前，他在亚历山德拉宫早早出局，登上了不愿看到的头条新闻</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/gadgets/1053642/logitech-superstrike-mouse-pebblebee-hoto-deal-sale" target="_blank" rel="noopener" data-cat="zonghe" data-summary="罗技的G Pro X2 Superstrike是市面上最酷的游戏鼠标之一，但其低调的设计并没有真正透露出它的特别之处。在其主鼠标按钮下方是触觉致动器，可模拟机械式点击的感觉。" data-title="Logitech’s Pro X2 Superstrike is a great PC gaming gift that’s $50 off" data-date="12-10 23:58" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-10 23:58</span>
          <span class="news-item-title">罗技 Pro X2 Superstrike 是一款出色的 PC 游戏礼品，现优惠 50 美元</span>
          <span class="news-item-title-en">Logitech’s Pro X2 Superstrike is a great PC gaming gift that’s $50 off</span>
          <span class="news-value-point">💡 罗技的G Pro X2 Superstrike是市面上最酷的游戏鼠标之一，但其低调的设计并没有真正透露出它的特别之处</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/10/nyregion/luigi-mangione-state-trial.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="负责审理州级案件的法官表示，在曼吉奥内先生于联邦法院认罪后，他并不“认为起诉受到禁止”。" data-title="Luigi Mangione to Face State Murder Trial for Healthcare Executive’s Death" data-date="12-10 23:57" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-10 23:57</span>
          <span class="news-item-title">路易吉·曼焦内将因医疗保健高管死亡一案接受州级谋杀审判</span>
          <span class="news-item-title-en">Luigi Mangione to Face State Murder Trial for Healthcare Executive’s Death</span>
          <span class="news-value-point">💡 负责审理州级案件的法官表示，在曼吉奥内先生于联邦法院认罪后，他并不“认为起诉受到禁止”</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-10/10746562.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新社武汉12月10日电 (记者 张芹)记者10日从2026年长江流域水旱灾害防御暨水工程联合调度工作座谈会上获悉，长江流域今年成功应对支流19次编号洪水和多轮台风暴雨洪水，汛末控制性水库群蓄水量超过1000亿立方米。" data-title="2026年长江流域防洪利用与生态调度取得成效" data-date="12-10 23:46" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-10 23:46</span>
          <span class="news-item-title">2026年长江流域防洪利用与生态调度取得成效</span>
          <span class="news-value-point">💡 中新社武汉12月10日电 (记者 张芹)记者10日从2026年长江流域水旱灾害防御暨水工程联合调度工作座谈会上获悉，长江流域今年成功应对支流19…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-10/10746574.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网眉山12月10日电 (记者 刘忠俊)12月10日，2026眉山“东坡文化月”暨“眉州冬韵”文旅消费季在四川省眉山市启动，整个活动将持续至2027年1月下旬。" data-title="四川眉山：“东坡文化月”暨“眉州冬韵”文旅消费季启动" data-date="12-10 23:40" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-10 23:40</span>
          <span class="news-item-title">四川眉山：“东坡文化月”暨“眉州冬韵”文旅消费季启动</span>
          <span class="news-value-point">💡 中新网眉山12月10日电 (记者 刘忠俊)12月10日，2026眉山“东坡文化月”暨“眉州冬韵”文旅消费季在四川省眉山市启动，整个活动将持续至2…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-10/10746573.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网杭州12月10日电 (钱晨菲)一张竹匾、一把棕刷摆在台前。洒水、撒粉、旋匾起模，针尖大的药丸在掌心渐渐滚成圆球。" data-title="城市古井，为何有了自己的“节日”" data-date="12-10 23:39" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-10 23:39</span>
          <span class="news-item-title">城市古井，为何有了自己的“节日”</span>
          <span class="news-value-point">💡 中新网杭州12月10日电 (钱晨菲)一张竹匾、一把棕刷摆在台前</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-10/10746572.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网永州12月10日电(记者 唐小晴)工业旧厂房变身潮流文旅空间，焕新登场！12月10日，湖南省第一届新文创市集潮玩游园会在永州零陵犁头咀工业遗址公园正式开市。" data-title="文创潮玩融合非遗科技 湖南新文创市集激活文旅消费新场景" data-date="12-10 23:38" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-10 23:38</span>
          <span class="news-item-title">文创潮玩融合非遗科技 湖南新文创市集激活文旅消费新场景</span>
          <span class="news-value-point">💡 中新网永州12月10日电(记者 唐小晴)工业旧厂房变身潮流文旅空间，焕新登场</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-10/10746568.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网陕西富平12月10日电 题：轮椅上的助农主播：直播间里带火家乡货" data-title="轮椅上的助农主播：直播间里带火家乡货" data-date="12-10 23:33" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-10 23:33</span>
          <span class="news-item-title">轮椅上的助农主播：直播间里带火家乡货</span>
          <span class="news-value-point">💡 中新网陕西富平12月10日电 题：轮椅上的助农主播：直播间里带火家乡货</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/040/190.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 10 日消息，《控制：共振》游戏今日迎来 1.5 版本更新。本次更新加入了拍照模式，以及为希望减少战斗压力、专注体验剧情的玩家准备的剧情模式。PS5 版新增 QSSR 超分辨率选项，游戏也加入了新服装、外观道具和多项玩法改进。IT之家注意到，本次更新还修复了涉及任务与进度、战斗、性能、音频、画面和用户界面的一系列问题，新增了个性化设置功能，更新了教程，并为所有平台带来了多项修复。" data-title="《控制：共振》游戏更新 1.5 版本：新增拍照模式、剧情模型，PS5 版支持 QSSR" data-date="12-10 23:32" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-10 23:32</span>
          <span class="news-item-title">《控制：共振》游戏更新 1.5 版本：新增拍照模式、剧情模型，PS5 版支持 QSSR</span>
          <span class="news-value-point">💡 IT之家 12 月 10 日消息，《控制：共振》游戏今日迎来 1.5 版本更新</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/monitors/gaming-monitors/asrock-adds-34-inch-400hz-dual-mode-and-two-27-inch-240hz-qhd-monitors-to-phantom-gaming-lineup-1440p-offerings-promise-esports-performance" target="_blank" rel="noopener" data-cat="zonghe" data-summary="华擎的旗舰显示器是 400Hz 双模式 Phantom Gaming PG34QSR" data-title="ASRock adds 34-inch 400Hz dual-mode and two 27-inch 240Hz QHD monitors to Phantom Gaming lineup" data-date="12-10 23:30" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-10 23:30</span>
          <span class="news-item-title">华擎将 34 英寸 400Hz 双模显示器和两款 27 英寸 240Hz QHD 显示器纳入 Phantom Gaming 系列</span>
          <span class="news-item-title-en">ASRock adds 34-inch 400Hz dual-mode and two 27-inch 240Hz QHD monitors to Phantom Gaming lineup</span>
          <span class="news-value-point">💡 华擎的旗舰显示器是 400Hz 双模式 Phantom Gaming PG34QSR</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/10/science/parkinsons-disease-nightmares-clinical-trial.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="最早出现的症状并不是那些能确定疾病的症状，而是像生动的噩梦这样的奇怪迹象。医生们目前正在研究，在该阶段对患者进行治疗是否能产生效果。" data-title="Can Parkinson’s Be Stopped When It First Starts?" data-date="12-10 23:27" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-10 23:27</span>
          <span class="news-item-title">帕金森病在初期发作时能否得到遏制？</span>
          <span class="news-item-title-en">Can Parkinson’s Be Stopped When It First Starts?</span>
          <span class="news-value-point">💡 最早出现的症状并不是那些能确定疾病的症状，而是像生动的噩梦这样的奇怪迹象</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/040/188.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 10 日消息，据用户反馈，微信鸿蒙电脑版 App 今日发布了 4.1.13.7 正式版更新。IT之家附微信鸿蒙电脑版 App 主要新功能如下：支持语音输入文字；可发送语音消息；图片视频发送后可合并展示；支持群接龙；表情可以预览动态效果；在单聊中邀请人时可分享聊天记录；在发消息时，支持边写边译为指定的语言；消息可连续翻译；一次发出的多条消息可以同时撤回；删除联系人时可保留聊天记录；在视频或语音通话中，可以接听新的通话；朋友圈评论可使用表情和图片；自己的朋友圈相册可以跳转到指定日期；可滚动截图等。大家在IT之家微信号回复“微信”两字，即可获取当前最新官方内部版微信下载。" data-title="微信鸿蒙电脑版 App 发布 4.1.13.7 版本更新，支持语音输入文字、群接龙等功能" data-date="12-10 23:19" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-10 23:19</span>
          <span class="news-item-title">微信鸿蒙电脑版 App 发布 4.1.13.7 版本更新，支持语音输入文字、群接龙等功能</span>
          <span class="news-value-point">💡 IT之家 12 月 10 日消息，据用户反馈，微信鸿蒙电脑版 App 今日发布了 4.1.13.7 正式版更新</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-11 00:04（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
