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
      <span>2026-12-03 07:28 抓取更新</span>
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
        <span class="channel-count">14</span>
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
  <div class="ov-item"><span class="ov-num">59</span><span class="ov-label">今日动态</span></div>
  <div class="ov-item"><span class="ov-num">8</span><span class="ov-label">独立信源</span></div>
  <div class="ov-item"><span class="ov-num">4</span><span class="ov-label">覆盖频道</span></div>
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×14 · 天空体育×9</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.chinanews.com.cn/gj/2026/12-03/10741742.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月3日电 综合美媒报道，当地时间2日，美国参议院一致通过了一项法案，旨在要求公开更多已故富商爱泼斯坦相关档案。" data-title="美参议院通过法案 旨在要求公开更多爱泼斯坦相关档案" data-date="12-03 06:58" data-source="中国新闻网">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
        <span class="hero-featured-date">🕒 12-03 06:58</span>
      </div>
      <h2 class="hero-featured-title">美参议院通过法案 旨在要求公开更多爱泼斯坦相关档案</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.ithome.com/1/036/063.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 3 日消息，消息源 zhangzhonghao 昨日（12 月 2 日）在 chiphell 论坛发帖，爆料称 AMD 下一代基于 Zen 6 架构的 Olympic Ridge 桌面处理器有望突破 6.0GHz 主频，有望刷新主流 Ryzen 桌面芯片的频率纪录。IT之家查询公开资料，目前基于 Zen 5 架构、采用台积电 4 纳米工艺的 Ryzen 9000 系列，最高睿频为 5.7GHz。即将推出的 Zen 6 桌面处理器据称将采用台积电 N2X 先进工艺。相比普通 N2 工艺，N2X 在提升时钟频率方面更具优势，因此外界预计高端 Zen 6 芯片有望轻松跨越 6.0GHz 门槛。此次传闻中的 Zen 6 桌面处理器代号“Olympic Ridge”。消息还称，该系" data-title="破 6.0GHz 主频：AMD Olympic Ridge 将刷新主流 Ryzen 桌面处理器主频纪录" data-date="12-03 07:09" data-source="IT之家">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-cn">🇨🇳 IT之家</span>
      </div>
      <p class="hero-sub-title">破 6.0GHz 主频：AMD Olympic Ridge 将刷新主流 Ryzen 桌面处理器主频纪录</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/football/live-blog/11661/13025486/arsenal-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Arsenal latest: Arteta &#39;p***** off&#39; at late Brentford equaliser" data-title="Arsenal latest: Arteta &#39;p***** off&#39; at late Brentford equaliser" data-date="12-03 07:20" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">阿森纳最新消息：阿尔特塔对布伦特福德的绝平进球“气疯了”</p>
    </a>
    <a class="hero-sub-card" href="https://www.chinanews.com.cn/sh/2026/12-03/10741743.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="《2026青年国潮品牌年度观察报告》出炉" data-title="84.5%受访者：年轻人正从“看”国潮走向“造”国潮" data-date="12-03 07:18" data-source="中国新闻网">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
      </div>
      <p class="hero-sub-title">84.5%受访者：年轻人正从“看”国潮走向“造”国潮</p>
    </a>
  </div>
</div>
<div class="news-grid">
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🏛️</span>
      <span class="news-category-title">时政要闻 & 国际动态</span>
      <span class="news-category-count">14 条</span>
    </div>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-03/10741742.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月3日电 综合美媒报道，当地时间2日，美国参议院一致通过了一项法案，旨在要求公开更多已故富商爱泼斯坦相关档案。" data-title="美参议院通过法案 旨在要求公开更多爱泼斯坦相关档案" data-date="12-03 06:58" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-03 06:58</span>
          <span class="news-item-title">美参议院通过法案 旨在要求公开更多爱泼斯坦相关档案</span>
          <span class="news-value-point">💡 中新网12月3日电 综合美媒报道，当地时间2日，美国参议院一致通过了一项法案，旨在要求公开更多已故富商爱泼斯坦相关档案</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-03/10741740.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月3日电 据美媒2日报道，美国新泽西州发生枪击事件，造成1名警员和2名儿童死亡，枪手已被警方击毙。" data-title="美国新泽西州发生枪击致多人死亡 枪手已被击毙" data-date="12-03 06:41" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-03 06:41</span>
          <span class="news-item-title">美国新泽西州发生枪击致多人死亡 枪手已被击毙</span>
          <span class="news-value-point">💡 中新网12月3日电 据美媒2日报道，美国新泽西州发生枪击事件，造成1名警员和2名儿童死亡，枪手已被警方击毙</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-03/10741738.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社莫斯科12月2日电 俄罗斯外交部2日发表声明说，俄外交部日前召见阿尔巴尼亚和利比亚两国驻俄大使，就乌克兰方面利用两国领土于11月22日对中转停靠在利比亚东部班加西港的俄方船只发动袭击提出强烈抗议。" data-title="俄召见阿利两国大使就俄方船只遭袭提出抗议" data-date="12-03 06:20" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-03 06:20</span>
          <span class="news-item-title">俄召见阿利两国大使就俄方船只遭袭提出抗议</span>
          <span class="news-value-point">💡 中新社莫斯科12月2日电 俄罗斯外交部2日发表声明说，俄外交部日前召见阿尔巴尼亚和利比亚两国驻俄大使，就乌克兰方面利用两国领土于11月22日对中…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-03/10741737.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社布鲁塞尔12月2日电 (记者 德永健)在也门军事冲突持续升级之际，欧盟2日宣布，2027年将向也门提供9300万欧元人道主义援助，用于应对当地日益增加的人道主义需求。" data-title="欧盟称2027年将向也门提供9300万欧元人道主义援助" data-date="12-03 06:18" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-03 06:18</span>
          <span class="news-item-title">欧盟称2027年将向也门提供9300万欧元人道主义援助</span>
          <span class="news-value-point">💡 中新社布鲁塞尔12月2日电 (记者 德永健)在也门军事冲突持续升级之际，欧盟2日宣布，2027年将向也门提供9300万欧元人道主义援助，用于应对…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/02/us/politics/democrats-shutdown-fight-iran-war.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="虽然该党在结束冲突的问题上团结一致，但许多民主党参议员似乎不愿意因一项削减战争资金的提案而迫使政府关门。" data-title="Democrats Cool to Shutdown Fight Over Defunding the Iran War" data-date="12-03 05:27" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-03 05:27</span>
          <span class="news-item-title">民主党对因削减伊朗战争经费而引发的停摆斗争态度冷淡</span>
          <span class="news-item-title-en">Democrats Cool to Shutdown Fight Over Defunding the Iran War</span>
          <span class="news-value-point">💡 虽然该党在结束冲突的问题上团结一致，但许多民主党参议员似乎不愿意因一项削减战争资金的提案而迫使政府关门</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-02/10741736.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社金边12月2日电 (张安琪 杨强)当地时间12月2日，柬埔寨申报的“高棉传统婚礼”正式列入联合国教科文组织人类非物质文化遗产代表作名录。柬埔寨首相洪玛奈在贺信中表示，这是柬埔寨全民族的骄傲，也是柬文化遗产保护工作取得的又一项成就。" data-title="柬埔寨“高棉传统婚礼”申遗成功" data-date="12-02 23:57" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-02 23:57</span>
          <span class="news-item-title">柬埔寨“高棉传统婚礼”申遗成功</span>
          <span class="news-value-point">💡 中新社金边12月2日电 (张安琪 杨强)当地时间12月2日，柬埔寨申报的“高棉传统婚礼”正式列入联合国教科文组织人类非物质文化遗产代表作名录</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-02/10741713.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网约翰内斯堡12月2日电 南非西开普省警方2日公布今年7月至9月犯罪统计数据时披露，警方正在调查一起涉及开普敦多家殡葬服务机构的涉嫌欺诈案件，调查涉及122具遗体。" data-title="南非警方调查殡葬行业欺诈案 涉及120余具遗体" data-date="12-02 22:34" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-02 22:34</span>
          <span class="news-item-title">南非警方调查殡葬行业欺诈案 涉及120余具遗体</span>
          <span class="news-value-point">💡 中新网约翰内斯堡12月2日电 南非西开普省警方2日公布今年7月至9月犯罪统计数据时披露，警方正在调查一起涉及开普敦多家殡葬服务机构的涉嫌欺诈案件…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-02/10741702.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社华盛顿12月2日电 中国驻美大使谢锋12月1日在美国媒体发表署名文章称，中美元首“深圳之约”为两国关系提供新的战略指引。" data-title="中国驻美大使：中美元首“深圳之约”为两国关系提供新的战略指引" data-date="12-02 22:29" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-02 22:29</span>
          <span class="news-item-title">中国驻美大使：中美元首“深圳之约”为两国关系提供新的战略指引</span>
          <span class="news-value-point">💡 中新社华盛顿12月2日电 中国驻美大使谢锋12月1日在美国媒体发表署名文章称，中美元首“深圳之约”为两国关系提供新的战略指引</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-02/10741705.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京12月2日电 (记者 孙自法)记者12月2日从中国科学院地质与地球物理研究所获悉，该所底青云院士、薛国强研究员团队自2024年至今，将自主研发的2000米精准找矿勘查技术装备系列成果应用于刚果(金)深部找矿。" data-title="中国团队自主研发系列成果助力刚果（金）铜钴矿床深部找矿突破" data-date="12-02 22:18" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-02 22:18</span>
          <span class="news-item-title">中国团队自主研发系列成果助力刚果（金）铜钴矿床深部找矿突破</span>
          <span class="news-value-point">💡 中新网北京12月2日电 (记者 孙自法)记者12月2日从中国科学院地质与地球物理研究所获悉，该所底青云院士、薛国强研究员团队自2024年至今，将…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-02/10741703.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="新华社北京12月2日电 12月1日，“中餐——中国人关于食物烹饪及享用的知识和实践”在福建厦门举行的联合国教科文组织保护非物质文化遗产政府间委员会第21届常会期间通过评审，正式列入联合国教科文组织人类非物质文化遗产代表作名录。" data-title="一箸起，五洲香：世界共品烟火中国" data-date="12-02 22:09" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-02 22:09</span>
          <span class="news-item-title">一箸起，五洲香：世界共品烟火中国</span>
          <span class="news-value-point">💡 新华社北京12月2日电 12月1日，“中餐——中国人关于食物烹饪及享用的知识和实践”在福建厦门举行的联合国教科文组织保护非物质文化遗产政府间委员…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-02/10741695.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社吉隆坡12月2日电(记者 刘育英)马来西亚总理安瓦尔2日宣布，最高元首易卜拉欣已指示民主行动党秘书长陆兆福恢复履行交通部长职务，一场因前总理纳吉布获准居家服刑而引发、持续两个多月的辞职风波就此落幕。" data-title="马来西亚交通部长人事风波落幕  陆兆福继续担任部长" data-date="12-02 21:58" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-02 21:58</span>
          <span class="news-item-title">马来西亚交通部长人事风波落幕  陆兆福继续担任部长</span>
          <span class="news-value-point">💡 中新社吉隆坡12月2日电(记者 刘育英)马来西亚总理安瓦尔2日宣布，最高元首易卜拉欣已指示民主行动党秘书长陆兆福恢复履行交通部长职务，一场因前总…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-02/10741680.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月2日电 (记者 马帅莎)记者从中国商业航天公司紫微科技获悉，北京时间12月2日19时56分，中国在酒泉卫星发射中心使用快舟十一号遥十运载火箭，成功将迪迩六号、迪迩十一号空间试验器组合体发射升空，组合体顺利进入预定轨道，发射任务取得圆满成功。" data-title="迪迩六号、迪迩十一号空间试验器组合体成功发射" data-date="12-02 21:44" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-02 21:44</span>
          <span class="news-item-title">迪迩六号、迪迩十一号空间试验器组合体成功发射</span>
          <span class="news-value-point">💡 中新社北京12月2日电 (记者 马帅莎)记者从中国商业航天公司紫微科技获悉，北京时间12月2日19时56分，中国在酒泉卫星发射中心使用快舟十一号…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-02/10741685.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="新华社北京12月2日电#8195;题：顺势而为加强交通安全治理" data-title="新华时评｜顺势而为加强交通安全治理" data-date="12-02 21:40" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-02 21:40</span>
          <span class="news-item-title">新华时评｜顺势而为加强交通安全治理</span>
          <span class="news-value-point">💡 新华社北京12月2日电#8195;题：顺势而为加强交通安全治理</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/ck4gnjx4xee0o/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="shizheng" data-summary="据中国央视报道，朝鲜（北韩）领导人金正恩与中国国家主席习近平在北京举行的双边会谈已经结束。对于这次访华，目前我们都知道什么？" data-title="金正恩国事访问中国并与习近平会谈 目前我们都知道什么" data-date="12-02 09:55" data-source="BBC">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-02 09:55</span>
          <span class="news-item-title">金正恩国事访问中国并与习近平会谈 目前我们都知道什么</span>
          <span class="news-value-point">💡 据中国央视报道，朝鲜（北韩）领导人金正恩与中国国家主席习近平在北京举行的双边会谈已经结束</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.ithome.com/1/036/063.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 3 日消息，消息源 zhangzhonghao 昨日（12 月 2 日）在 chiphell 论坛发帖，爆料称 AMD 下一代基于 Zen 6 架构的 Olympic Ridge 桌面处理器有望突破 6.0GHz 主频，有望刷新主流 Ryzen 桌面芯片的频率纪录。IT之家查询公开资料，目前基于 Zen 5 架构、采用台积电 4 纳米工艺的 Ryzen 9000 系列，最高睿频为 5.7GHz。即将推出的 Zen 6 桌面处理器据称将采用台积电 N2X 先进工艺。相比普通 N2 工艺，N2X 在提升时钟频率方面更具优势，因此外界预计高端 Zen 6 芯片有望轻松跨越 6.0GHz 门槛。此次传闻中的 Zen 6 桌面处理器代号“Olympic Ridge”。消息还称，该系" data-title="破 6.0GHz 主频：AMD Olympic Ridge 将刷新主流 Ryzen 桌面处理器主频纪录" data-date="12-03 07:09" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-03 07:09</span>
          <span class="news-item-title">破 6.0GHz 主频：AMD Olympic Ridge 将刷新主流 Ryzen 桌面处理器主频纪录</span>
          <span class="news-value-point">💡 IT之家 12 月 3 日消息，消息源 zhangzhonghao 昨日（12 月 2 日）在 chiphell 论坛发帖，爆料称 AMD 下一…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/036/062.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 3 日消息，Alphabet 旗下的谷歌于当地时间周三宣布，计划投资 170 亿美元（IT之家注：现汇率约合 1,135.16 亿元人民币），在佐治亚州哥伦比亚县打造一处全新的数据中心园区。这家科技巨头正在扩充基础设施，以此应对持续上涨的算力需求。谷歌表示，该数据中心项目将创造数千个建筑岗位，还会带来大约 450 个长期运维岗位。当下 AI 热潮带动市场对高能耗数据中心的需求，科技企业因此加快基础设施投入，不过它们的用电情况以及对当地社区造成的影响，也受到越来越多的政治层面审视。11 月美国中期选举中民主党拿下多个席位，其中就包括得克萨斯州、佐治亚州这类传统共和党票仓，同时也是数据中心集中区域。这一局面可能会带来分裂的政府格局，数据中心建设项目也会迎来更严格的审查。谷歌在" data-title="谷歌拟斥资 170 亿美元在佐治亚州新建数据中心园区，加码 AI 算力基建" data-date="12-03 07:08" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-03 07:08</span>
          <span class="news-item-title">谷歌拟斥资 170 亿美元在佐治亚州新建数据中心园区，加码 AI 算力基建</span>
          <span class="news-value-point">💡 IT之家 12 月 3 日消息，Alphabet 旗下的谷歌于当地时间周三宣布，计划投资 170 亿美元（IT之家注：现汇率约合 1,135.1…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/036/057.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 3 日消息，CNBC 最新报道，在美国当地时间 12 月 2 日在华盛顿召开的 GTC 开发者大会上，英伟达首席执行官黄仁勋意外登台亮相。这是他近期首次公开露面并发表讲话，现场约 600 名开发者、员工及合作伙伴以掌声和欢呼迎接他的出现。在与业内人士围绕人工智能安全、网络安全及相关技术展开讨论时，黄仁勋以轻松口吻谈及自己短暂离开公司的经历。他表示：“我大概有两周没见到英伟达了，我离开了几个星期，很抱歉。”英伟达此前曾表示黄仁勋不会参加本次大会，因此他的突然现身引发现场关注。IT之家附上相关视频如下：黄仁勋在台上感谢员工在其离开期间所完成的工作，并称赞团队取得的进展。随后，他与嘉宾就人工智能安全、机器人技术及公司新产品等议题进行交流。约 20 分钟后，黄仁勋离开舞台，原定的" data-title="黄仁勋“突袭”现身英伟达 GTC 大会：身着 Dior 夹克，调侃“两周没见到英伟达了”" data-date="12-03 06:45" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-03 06:45</span>
          <span class="news-item-title">黄仁勋“突袭”现身英伟达 GTC 大会：身着 Dior 夹克，调侃“两周没见到英伟达了”</span>
          <span class="news-value-point">💡 IT之家 12 月 3 日消息，CNBC 最新报道，在美国当地时间 12 月 2 日在华盛顿召开的 GTC 开发者大会上，英伟达首席执行官黄仁勋…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/02/us/politics/nvidia-rubio-china.html" target="_blank" rel="noopener" data-cat="keji" data-summary="国务卿马可·卢比奥一直公开批评中国政府。但他大多避而不谈有关这家芯片制造商丑闻的问题。" data-title="On Trump and Nvidia, Rubio Walks a Delicate Line" data-date="12-03 06:44" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-03 06:44</span>
          <span class="news-item-title">在特朗普和英伟达之间，鲁比奥走钢丝</span>
          <span class="news-item-title-en">On Trump and Nvidia, Rubio Walks a Delicate Line</span>
          <span class="news-value-point">💡 国务卿马可·卢比奥一直公开批评中国政府</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-03/10741739.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="人工智能对算力的需求呈爆发式增长，算力需要用电，这给传统电力供应带来巨大挑战。国际能源署预计，到2030年，人工智能数据中心的年耗电量可能超过945太瓦时，相当于近10座三峡水电站的年发电总量。可以说，如今制约人工智能发展的已不只是芯片，还有电力——芯片好比“大脑”，电力则是“口粮”，口粮供给跟不上，再聪明的大脑也难以运转。" data-title="太空电站，是科幻还是“刚需”？" data-date="12-03 06:28" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-03 06:28</span>
          <span class="news-item-title">太空电站，是科幻还是“刚需”？</span>
          <span class="news-value-point">💡 人工智能对算力的需求呈爆发式增长，算力需要用电，这给传统电力供应带来巨大挑战</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/cpus/leaked-amd-zen-6-olympic-ridge-overclocking-features-reveal-per-chiplet-control-and-individual-core-clock-floors-potentially-significant-features-for-stability-and-higher-overclocking-limits" target="_blank" rel="noopener" data-cat="keji" data-summary="一位开发者发现了AMD即将推出的Zen 6桌面级CPU的各种新超频功能，包括单芯片控制。" data-title="Leaked AMD Zen 6 &#39;Olympic Ridge&#39; overclocking features reveal per-chiplet control and individual core clock floors — potentially significant features for stability and higher overclocking limits" data-date="12-03 05:30" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-03 05:30</span>
          <span class="news-item-title">AMD Zen 6“Olympic Ridge”超频功能的泄露信息显示，该处理器具备单芯片控制和单核心时钟下限功能——这些功能对于稳定性和更高的超频极限来说可能具有重要意义。</span>
          <span class="news-item-title-en">Leaked AMD Zen 6 'Olympic Ridge' overclocking features reveal per-chiplet control and individual core clock floors — potentially significant features for stability and higher overclocking limits</span>
          <span class="news-value-point">💡 一位开发者发现了AMD即将推出的Zen 6桌面级CPU的各种新超频功能，包括单芯片控制</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/cpus/amd-cto-says-high-ram-prices-will-free-up-for-memory-for-servers-as-desktop-pc-market-declines-warns-of-decline-across-its-entire-set-of-skus-due-to-memory-shortage" target="_blank" rel="noopener" data-cat="keji" data-summary="AMD 的首席技术官 Mark Papermaster 表示，AMD 的客户端收入将在明年下降，但乐观地看，这将为服务器腾出更多内存。" data-title="AMD CTO says high RAM prices ‘will free up more memory for servers’ as desktop PC market declines" data-date="12-03 05:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-03 05:00</span>
          <span class="news-item-title">AMD首席技术官表示，随着台式机市场萎缩，高内存价格“将为服务器腾出更多内存”</span>
          <span class="news-item-title-en">AMD CTO says high RAM prices ‘will free up more memory for servers’ as desktop PC market declines</span>
          <span class="news-value-point">💡 AMD 的首席技术官 Mark Papermaster 表示，AMD 的客户端收入将在明年下降，但乐观地看，这将为服务器腾出更多内存</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/02/bernie-sanders-declares-ai-a-national-emergency-and-calls-upon-congress-to-prevent-a-catastrophe-for-humanity/" target="_blank" rel="noopener" data-cat="keji" data-summary="参议员的警告正值人工智能成为国会山关注焦点之际，Nvidia首席执行官黄仁勋正在多位议员面前作证。" data-title="Bernie Sanders declares AI a ‘national emergency’ and calls upon Congress to ‘prevent a catastrophe for humanity’" data-date="12-03 04:46" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-03 04:46</span>
          <span class="news-item-title">伯尼·桑德斯宣布人工智能为“国家紧急状态”，并呼吁国会“防止人类灾难”</span>
          <span class="news-item-title-en">Bernie Sanders declares AI a ‘national emergency’ and calls upon Congress to ‘prevent a catastrophe for humanity’</span>
          <span class="news-value-point">💡 参议员的警告正值人工智能成为国会山关注焦点之际，Nvidia首席执行官黄仁勋正在多位议员面前作证</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/02/business/economy/jensen-huang-testimony-contradiction.html" target="_blank" rel="noopener" data-cat="keji" data-summary="周二，立法者分享了英伟达首席执行官采访中的披露内容。最值得注意的是，他声称对被指控走私其芯片的关键客户缺乏了解。" data-title="The Most Glaring Contradiction in Jensen Huang’s Interview With Congress" data-date="12-03 03:55" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-03 03:55</span>
          <span class="news-item-title">黄仁勋接受国会质询时最明显的矛盾之处</span>
          <span class="news-item-title-en">The Most Glaring Contradiction in Jensen Huang’s Interview With Congress</span>
          <span class="news-value-point">💡 周二，立法者分享了英伟达首席执行官采访中的披露内容</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/tech/1048977/google-gemini-4-live-launch" target="_blank" rel="noopener" data-cat="keji" data-summary="Google 即将推出 Gemini 4 Live，这是其语音人工智能模型的最新版本，该公司表示，该版本的响应速度比上一代快三倍。作为此次更新的一部分，Google 正向开发者推出“主动式视频”选项，该选项……" data-title="Google says its new Gemini 4 voice model is faster — and can speak before you do" data-date="12-03 03:01" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-03 03:01</span>
          <span class="news-item-title">谷歌表示，其全新的Gemini 4语音模型速度更快，并且可以在您说话之前先开口。</span>
          <span class="news-item-title-en">Google says its new Gemini 4 voice model is faster — and can speak before you do</span>
          <span class="news-value-point">💡 Google 即将推出 Gemini 4 Live，这是其语音人工智能模型的最新版本，该公司表示，该版本的响应速度比上一代快三倍</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/02/technology/jensen-huang-nvidia-gtc-conference.html" target="_blank" rel="noopener" data-cat="keji" data-summary="在国会山的一次次会晤和作证之间，黄先生像往常一样谈论着自己公司的产品。" data-title="Jensen Huang Surprises Audience With Appearance at Nvidia’s GTC Conference" data-date="12-03 02:55" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-03 02:55</span>
          <span class="news-item-title">黄仁勋惊喜亮相英伟达GTC大会，令观众大感意外</span>
          <span class="news-item-title-en">Jensen Huang Surprises Audience With Appearance at Nvidia’s GTC Conference</span>
          <span class="news-value-point">💡 在国会山的一次次会晤和作证之间，黄先生像往常一样谈论着自己公司的产品</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/policy/1048879/jensen-huang-tim-teter-nvidia-congress" target="_blank" rel="noopener" data-cat="keji" data-summary="根据特朗普总统自己的说法，黄仁勋此前曾成功地让这位曾经持怀疑态度的总统刮目相看。但在国会山的一间会议室里度过了11个小时后，四位最尖锐的批评者对英伟达的合规性调查得出的结果并不令人满意。" data-title="Jensen Huang’s 11-hour crash course on how to lose friends and alienate Congress" data-date="12-03 02:23" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-03 02:23</span>
          <span class="news-item-title">黄仁勋的11小时速成课程：如何失去朋友并疏远国会</span>
          <span class="news-item-title-en">Jensen Huang’s 11-hour crash course on how to lose friends and alienate Congress</span>
          <span class="news-value-point">💡 根据特朗普总统自己的说法，黄仁勋此前曾成功地让这位曾经持怀疑态度的总统刮目相看</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/data-centers/iran-threatens-to-attack-ai-data-centers-disgruntled-us-residents-send-addresses-to-facilities-to-target-users-pitch-sites-in-texas-arizona-ohio-and-louisiana" target="_blank" rel="noopener" data-cat="keji" data-summary="伊朗安全事务负责人警告称，如果与美国的战争重燃，伊朗将打击人工智能数据中心。一些居民很乐意接受他的提议。" data-title="Iran threatens to attack AI data centers; disgruntled US residents send addresses of facilities to target" data-date="12-03 01:38" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-03 01:38</span>
          <span class="news-item-title">伊朗威胁要袭击人工智能数据中心；不满的美国居民将设施地址发给伊朗作为袭击目标</span>
          <span class="news-item-title-en">Iran threatens to attack AI data centers; disgruntled US residents send addresses of facilities to target</span>
          <span class="news-value-point">💡 伊朗安全事务负责人警告称，如果与美国的战争重燃，伊朗将打击人工智能数据中心</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/02/nvidia-ceo-jensen-huangs-hearing-in-a-word-yikes/" target="_blank" rel="noopener" data-cat="keji" data-summary="在长达12小时的闭门作证中，黄仁勋承认将芯片转运至中国。他还作证称，JD·万斯曾向英伟达董事会施压，要求恢复他的职位。" data-title="Nvidia CEO Jensen Huang’s hearing in a word: Yikes" data-date="12-03 00:55" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-03 00:55</span>
          <span class="news-item-title">用一个词来形容英伟达首席执行官黄仁勋的听证会：糟糕</span>
          <span class="news-item-title-en">Nvidia CEO Jensen Huang’s hearing in a word: Yikes</span>
          <span class="news-value-point">💡 在长达12小时的闭门作证中，黄仁勋承认将芯片转运至中国</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/nvidia-vp-who-had-affair-with-jensen-huang-on-leave-report-claims-kimberly-powell-not-seen-since-revelation-of-relationship-with-ceo" target="_blank" rel="noopener" data-cat="keji" data-summary="目前尚不清楚Powell女士是否仍与该公司有联系。" data-title="Nvidia VP who had affair with Jensen Huang on leave, report claims" data-date="12-03 00:30" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-03 00:30</span>
          <span class="news-item-title">据报道，与黄仁勋有染的Nvidia副总裁已休假</span>
          <span class="news-item-title-en">Nvidia VP who had affair with Jensen Huang on leave, report claims</span>
          <span class="news-value-point">💡 目前尚不清楚Powell女士是否仍与该公司有联系</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025486/arsenal-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Arsenal latest: Arteta &#39;p***** off&#39; at late Brentford equaliser" data-title="Arsenal latest: Arteta &#39;p***** off&#39; at late Brentford equaliser" data-date="12-03 07:20" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-03 07:20</span>
          <span class="news-item-title">阿森纳最新消息：阿尔特塔对布伦特福德的绝平进球“气疯了”</span>
          <span class="news-item-title-en">Arsenal latest: Arteta 'p***** off' at late Brentford equaliser</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13279316/nottingham-forest-transfers-latest-news-rumours-and-gossip-live-updates-goals-and-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Forest latest: We need to respect point at Hull, says Glasner" data-title="Forest latest: We need to respect point at Hull, says Glasner" data-date="12-03 07:17" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-03 07:17</span>
          <span class="news-item-title">森林队最新消息：格拉斯纳表示，我们需要尊重与赫尔城的平局</span>
          <span class="news-item-title-en">Forest latest: We need to respect point at Hull, says Glasner</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cknv4201ry9no?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="切尔西主教练哈维·阿隆索凭借在对阵水晶宫的比赛中于临近终场时取得的胜利，从危机边缘得以喘息——但首席足球撰稿人菲尔·麦克纳尔蒂表示，他仍需做出改进。" data-title="Estevao&#39;s escape act drags Chelsea manager Alonso back from crisis point" data-date="12-03 07:13" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-03 07:13</span>
          <span class="news-item-title">埃斯特旺的过人表演让切尔西主帅阿隆索从危机边缘扳回一城</span>
          <span class="news-item-title-en">Estevao's escape act drags Chelsea manager Alonso back from crisis point</span>
          <span class="news-value-point">💡 切尔西主教练哈维·阿隆索凭借在对阵水晶宫的比赛中于临近终场时取得的胜利，从危机边缘得以喘息——但首席足球撰稿人菲尔·麦克纳尔蒂表示，他仍需做出改…</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c5n4el4kj237o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="恩佐·马雷斯卡决定将情绪多变的中场球员拉扬·谢尔基排除在周日与卫冕冠军阿森纳的英超联赛平局（这场比赛存在争议）的首发阵容之外，这感觉像是他在曼城执教生涯中的一个重大时刻，因为恩佐·费尔南德斯的" data-title="Fernandez &#39;sacrifice&#39; unlocks qualities for Maresca &amp; Man City" data-date="12-03 07:05" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-03 07:05</span>
          <span class="news-item-title">费尔南德斯的“牺牲”为马雷斯卡和曼城解锁了品质</span>
          <span class="news-item-title-en">Fernandez 'sacrifice' unlocks qualities for Maresca & Man City</span>
          <span class="news-value-point">💡 恩佐·马雷斯卡决定将情绪多变的中场球员拉扬·谢尔基排除在周日与卫冕冠军阿森纳的英超联赛平局（这场比赛存在争议）的首发阵容之外，这感觉像是他在曼城…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13619340/chelsea-2-1-crystal-palace-could-dramatic-late-victory-be-turning-point-for-xabi-alonso-at-stamford-bridge" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="通常在场边非常沉着的哈维·阿隆索，在埃斯特瓦奥为切尔西攻入制胜球，在补时阶段上演惊天逆转击败水晶宫时，也无法保持冷静。" data-title="Could late win over Palace be turning point for Chelsea and Alonso?" data-date="12-03 07:04" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-03 07:04</span>
          <span class="news-item-title">对水晶宫的绝杀胜利会成为切尔西和阿隆索的转折点吗？</span>
          <span class="news-item-title-en">Could late win over Palace be turning point for Chelsea and Alonso?</span>
          <span class="news-value-point">💡 通常在场边非常沉着的哈维·阿隆索，在埃斯特瓦奥为切尔西攻入制胜球，在补时阶段上演惊天逆转击败水晶宫时，也无法保持冷静</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13619340/chelsea-2-1-crystal-palace-could-dramatic-late-victory-be-turning-point-for-xabi-alonso-at-stamford-bridge" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="通常在场边非常沉着的哈维·阿隆索，在埃斯特瓦奥为切尔西攻入制胜球，在补时阶段上演惊天逆转击败水晶宫时，也无法保持冷静。" data-title="Could late win over Palace be turning point for Chelsea and Alonso?" data-date="12-03 07:04" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-03 07:04</span>
          <span class="news-item-title">对水晶宫的绝杀胜利会成为切尔西和阿隆索的转折点吗？</span>
          <span class="news-item-title-en">Could late win over Palace be turning point for Chelsea and Alonso?</span>
          <span class="news-value-point">💡 通常在场边非常沉着的哈维·阿隆索，在埃斯特瓦奥为切尔西攻入制胜球，在补时阶段上演惊天逆转击败水晶宫时，也无法保持冷静</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13025489/tottenham-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Spurs latest: De Zerbi keen to stay at Tottenham for ‘a long time’" data-title="Spurs latest: De Zerbi keen to stay at Tottenham for ‘a long time’" data-date="12-03 06:47" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-03 06:47</span>
          <span class="news-item-title">热刺最新消息：德泽尔比渴望在热刺“长期执教”</span>
          <span class="news-item-title-en">Spurs latest: De Zerbi keen to stay at Tottenham for ‘a long time’</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/videos/ckn801y02leyo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼联本赛季的糟糕开局仍在持续，他们在纽卡斯尔失利，导致新帅毛里西奥·波切蒂诺仍未尝胜绩，球队也落后安全区三分。" data-title="Man Utd woes continue with defeat at Newcastle" data-date="12-03 06:43" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-03 06:43</span>
          <span class="news-item-title">曼联在纽卡斯尔失利，颓势仍在延续</span>
          <span class="news-item-title-en">Man Utd woes continue with defeat at Newcastle</span>
          <span class="news-value-point">💡 曼联本赛季的糟糕开局仍在持续，他们在纽卡斯尔失利，导致新帅毛里西奥·波切蒂诺仍未尝胜绩，球队也落后安全区三分</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/watch/video/13619377/newcastle-2-1-manchester-united-premier-league-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼联与纽卡斯尔联英超联赛精彩集锦。" data-title="Man Utd lose again as Barnes scores twice to seal Newcastle win" data-date="12-03 06:41" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-03 06:41</span>
          <span class="news-item-title">曼联再次失利，巴恩斯梅开二度，纽卡斯尔锁定胜局</span>
          <span class="news-item-title-en">Man Utd lose again as Barnes scores twice to seal Newcastle win</span>
          <span class="news-value-point">💡 曼联与纽卡斯尔联英超联赛精彩集锦</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/liverpool-vs-sunderland/report/559570" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="布拉德利·巴尔科拉的英超首粒进球成为利物浦在第 95 分钟的制胜球，使他们在安菲尔德以 2-1 险胜顽强的桑德兰队。" data-title="Barcola bags 95th-minute winner for Liverpool to sink Sunderland" data-date="12-03 06:39" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-03 06:39</span>
          <span class="news-item-title">巴尔科拉在第 95 分钟攻入制胜球，利物浦击败桑德兰</span>
          <span class="news-item-title-en">Barcola bags 95th-minute winner for Liverpool to sink Sunderland</span>
          <span class="news-value-point">💡 布拉德利·巴尔科拉的英超首粒进球成为利物浦在第 95 分钟的制胜球，使他们在安菲尔德以 2-1 险胜顽强的桑德兰队</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/videos/cwzd9g4017n7o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="阿森纳在英超联赛中连续三场失分，丹戈·瓦塔拉在第 88 分钟扳平比分，为布伦特福德挽回了一分。" data-title="Arsenal drop points at Brentford after late Ouattara strike" data-date="12-03 06:38" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-03 06:38</span>
          <span class="news-item-title">阿森纳在布伦特福德因瓦塔拉的晚期进球而失分</span>
          <span class="news-item-title-en">Arsenal drop points at Brentford after late Ouattara strike</span>
          <span class="news-value-point">💡 阿森纳在英超联赛中连续三场失分，丹戈·瓦塔拉在第 88 分钟扳平比分，为布伦特福德挽回了一分</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/videos/c6wy0pdq9y4wo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="布拉德利·巴尔科拉攻入他在英超的首粒进球，为利物浦戏剧性地在补时阶段拿下胜利，让苦苦挣扎的桑德兰雪上加霜。" data-title="Barcola&#39;s stoppage-time winner sinks spirited Sunderland" data-date="12-03 06:31" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-03 06:31</span>
          <span class="news-item-title">巴尔科拉在补时阶段的绝杀进球让士气高昂的桑德兰饮恨</span>
          <span class="news-item-title-en">Barcola's stoppage-time winner sinks spirited Sunderland</span>
          <span class="news-value-point">💡 布拉德利·巴尔科拉攻入他在英超的首粒进球，为利物浦戏剧性地在补时阶段拿下胜利，让苦苦挣扎的桑德兰雪上加霜</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/videos/cr8948xy92y9o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="切尔西在补时阶段连入两球，戏剧性地锁定胜局，而水晶宫则在新任主教练托马斯·弗兰克的带领下，眼看就要取得英超首胜。" data-title="Heartbreak for Palace as Chelsea end losing streak in dramatic fashion" data-date="12-03 06:31" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-03 06:31</span>
          <span class="news-item-title">切尔西以戏剧性方式终结连败，水晶宫心碎不已</span>
          <span class="news-item-title-en">Heartbreak for Palace as Chelsea end losing streak in dramatic fashion</span>
          <span class="news-value-point">💡 切尔西在补时阶段连入两球，戏剧性地锁定胜局，而水晶宫则在新任主教练托马斯·弗兰克的带领下，眼看就要取得英超首胜</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/newcastle-united-vs-manchester-united/report/559572" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼联的“噩梦般”防守让他们在纽卡斯尔以 1-2 落败，他们等待英超胜利的漫长煎熬已持续了 11 场比赛。" data-title="&#39;Horror show&#39; defending costs Man Utd at Newcastle" data-date="12-03 06:22" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-03 06:22</span>
          <span class="news-item-title">曼联在纽卡斯尔的比赛中因“糟糕的防守”付出代价</span>
          <span class="news-item-title-en">'Horror show' defending costs Man Utd at Newcastle</span>
          <span class="news-value-point">💡 曼联的“噩梦般”防守让他们在纽卡斯尔以 1-2 落败，他们等待英超胜利的漫长煎熬已持续了 11 场比赛</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/chelsea-vs-crystal-palace/report/559567" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="切尔西在第 94 分钟和第 97 分钟进球，在斯坦福桥上演惊天逆转，战胜水晶宫。" data-title="Chelsea stage stunning stoppage-time comeback to beat Crystal Palace" data-date="12-03 05:56" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-03 05:56</span>
          <span class="news-item-title">切尔西在补时阶段上演惊艳逆转，击败水晶宫</span>
          <span class="news-item-title-en">Chelsea stage stunning stoppage-time comeback to beat Crystal Palace</span>
          <span class="news-value-point">💡 切尔西在第 94 分钟和第 97 分钟进球，在斯坦福桥上演惊天逆转，战胜水晶宫</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-03/10741743.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="《2026青年国潮品牌年度观察报告》出炉" data-title="84.5%受访者：年轻人正从“看”国潮走向“造”国潮" data-date="12-03 07:18" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-03 07:18</span>
          <span class="news-item-title">84.5%受访者：年轻人正从“看”国潮走向“造”国潮</span>
          <span class="news-value-point">💡 《2026青年国潮品牌年度观察报告》出炉</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/036/061.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 3 日消息，据《商业内幕》报道，如果让埃隆 · 马斯克的弟弟金巴尔 · 马斯克来当红娘，他最想撮合的就是 SpaceX 和特斯拉。当地时间 11 月 30 日，在多哈举行的“WSJ Tech: Qatar”大会上，金巴尔谈到了 AI 领域日益激烈的竞争，并认为两家公司应该合并。“AI 领域最终只会有少数赢家。特斯拉和 SpaceX 如果合为一体，我们就有机会成为其中的赢家，不过这也只是一个机会。如果两家公司各自独立，那么其中一家或许还能胜出，但胜算会小得多。”▲ 图源金巴尔 · 马斯克 X 账号身为特斯拉董事会成员，金巴尔还特别说明，自己并不属于任何合并程序中的投票成员。金巴尔发表上述言论之际，SpaceX 与特斯拉合并的传闻正不断升温。埃隆 · 马斯克在 10 月的一次" data-title="金巴尔 · 马斯克称 AI 领域赢家寥寥：如果哥哥埃隆的 SpaceX 与特斯拉合并，就有机会跻身其中" data-date="12-03 07:07" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-03 07:07</span>
          <span class="news-item-title">金巴尔 · 马斯克称 AI 领域赢家寥寥：如果哥哥埃隆的 SpaceX 与特斯拉合并，就有机会跻身其中</span>
          <span class="news-value-point">💡 IT之家 12 月 3 日消息，据《商业内幕》报道，如果让埃隆 · 马斯克的弟弟金巴尔 · 马斯克来当红娘，他最想撮合的就是 SpaceX 和特…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/tech/1049165/iphone-duo-hinge-issues-repairs" target="_blank" rel="noopener" data-cat="zonghe" data-summary="一些较早购买iPhone Duo的用户报告称，内屏出现裂纹，这似乎是由于铰链问题造成的。苹果公司承认存在影响内屏的“问题”，并建议受影响的用户联系苹果公司更换其" data-title="The iPhone Duo might have more hinge issues" data-date="12-03 07:04" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-03 07:04</span>
          <span class="news-item-title">iPhone Duo 可能存在更多铰链问题</span>
          <span class="news-item-title-en">The iPhone Duo might have more hinge issues</span>
          <span class="news-value-point">💡 一些较早购买iPhone Duo的用户报告称，内屏出现裂纹，这似乎是由于铰链问题造成的</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/036/060.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 3 日消息，Twitch 首席执行官丹 · 克兰西（Dan Clancy）在当地时间周三的一篇博客中宣布，他将辞去这一职务。在公司找到继任人选之前，克兰西会继续担任首席执行官。据IT之家了解，克兰西于 2019 年加入该平台，并于 2023 年接替 Twitch 联合创始人埃米特 · 希尔（Emmett Shear），成为首席执行官。在升任首席执行官之前，他曾任公司总裁。“大家或许会好奇我为何选择离开，以及我接下来的安排，”克兰西写道，“我刚接手首席执行官一职时，还有大量工作要做，要让 Twitch 走上健康发展的轨道，保证它能长期稳定经营。对于过去四年我们取得的进展，我感到十分欣慰。如今的 Twitch 已经和当初大不一样，直播对文化产生的影响也达到了前所未有的高度。我" data-title="Twitch CEO 丹 · 克兰西宣布卸任，计划当主播" data-date="12-03 06:59" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-03 06:59</span>
          <span class="news-item-title">Twitch CEO 丹 · 克兰西宣布卸任，计划当主播</span>
          <span class="news-value-point">💡 IT之家 12 月 3 日消息，Twitch 首席执行官丹 · 克兰西（Dan Clancy）在当地时间周三的一篇博客中宣布，他将辞去这一职务</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/036/059.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 3 日消息，彭博社今天（12 月 3 日）发布博文，报道称苹果公司首款折叠屏手机 iPhone Duo 上市后持续面临质量与售后压力。报道称苹果零售门店目前出现替换屏幕及其他维修零部件短缺，影响部分屏幕开裂用户的维修进度。彭博社援引内部知情人士消息，苹果已于本周通过内部备忘录向零售员工通报相关供应限制，并表示问题将“很快”得到解决；与此同时，可供销售的新机库存已有所改善。IT之家附上相关截图如下：零售店员称，仍有顾客持续送来屏幕出现裂纹的 iPhone Duo。除屏幕中央出现裂纹外，部分用户还反映屏幕下方铰链处疑似出现气泡或凸起，担心屏幕可能进一步受损；也有用户遇到机身外壳松动或错位等情况。苹果此前表示，屏幕裂纹问题仅在上市首周影响了少量机型，但公司发言人拒绝对此次零件短" data-title="彭博社：苹果首款折叠 iPhone Duo 面临屏幕与零件供应双重考验" data-date="12-03 06:59" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-03 06:59</span>
          <span class="news-item-title">彭博社：苹果首款折叠 iPhone Duo 面临屏幕与零件供应双重考验</span>
          <span class="news-value-point">💡 IT之家 12 月 3 日消息，彭博社今天（12 月 3 日）发布博文，报道称苹果公司首款折叠屏手机 iPhone Duo 上市后持续面临质量与…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/036/058.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 3 日消息，随着 Android 17 最新版本推送，谷歌扩大了对 Auracast 的支持。这是一项低功耗蓝牙技术，能够让一台设备同时向多个接收设备传输音频。谷歌表示，在 Android 17 系统上，用户现在可以通过手机麦克风，或是外接有线耳机的麦克风来广播自己的声音。广播开启之后，所有兼容 Auracast 的耳机、助听器以及其他适配的安卓手机都能接收这份音频。谷歌认为，这类语音广播功能搭配 AI 技术，非常适合身处嘈杂环境的人群。该公司举例，人们可以在喧闹的火车站或者机场接入现场广播，听清重要通知。除此之外，在体育酒吧里，电视通常会静音播放赛事，Auracast 也可以用来接收电视里的比赛音频。当然，想要这些场景广泛普及，还需要更多设备厂商支持 Auracast，" data-title="Android 17 扩展 Auracast 支持，新增实时语音广播功能" data-date="12-03 06:54" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-03 06:54</span>
          <span class="news-item-title">Android 17 扩展 Auracast 支持，新增实时语音广播功能</span>
          <span class="news-value-point">💡 IT之家 12 月 3 日消息，随着 Android 17 最新版本推送，谷歌扩大了对 Auracast 的支持</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/ssds/highpoint-rocket-7602l-gen5-ssd-aic-review" target="_blank" rel="noopener" data-cat="zonghe" data-summary="HighPoint 的 Rocket 7602L 配备两个 Gen5 M.2 NVMe 固态硬盘，支持可引导 RAID、主动冷却和 USB-C 监控，售价 299 美元。" data-title="HighPoint Rocket 7602L Review: Motherboard speed for two Gen5 SSDs, plus bootable RAID" data-date="12-03 06:27" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-03 06:27</span>
          <span class="news-item-title">HighPoint Rocket 7602L 评测：两块 Gen5 SSD 的主板速度，外加可引导 RAID</span>
          <span class="news-item-title-en">HighPoint Rocket 7602L Review: Motherboard speed for two Gen5 SSDs, plus bootable RAID</span>
          <span class="news-value-point">💡 HighPoint 的 Rocket 7602L 配备两个 Gen5 M.2 NVMe 固态硬盘，支持可引导 RAID、主动冷却和 USB-C …</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/tech/1049126/google-meet-capturing-badge-call-recorded-transcribed" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Google 将在 Meet 通话中添加一个醒目的新“正在录制”徽章，以指示何时正在使用录制或转录等功能。正如一篇博客文章中所述：为了更清楚地表明会议正在被录制，网页版 Google Meet 将推出一个" data-title="Google Meet’s new ‘Capturing’ badge shows a call is being recorded" data-date="12-03 06:02" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-03 06:02</span>
          <span class="news-item-title">Google Meet 的新“正在录制”徽章显示正在录制通话</span>
          <span class="news-item-title-en">Google Meet’s new ‘Capturing’ badge shows a call is being recorded</span>
          <span class="news-value-point">💡 Google 将在 Meet 通话中添加一个醒目的新“正在录制”徽章，以指示何时正在使用录制或转录等功能</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/02/us/politics/takeaways-supreme-court-ar-15-gun-control.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="大法官们难以找到合适的法律标准来确定州和地方的武器禁令是否违反第二修正案。" data-title="7 Takeaways From the Supreme Court Arguments Over AR" data-date="12-03 05:52" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-03 05:52</span>
          <span class="news-item-title">关于增强现实（AR）的最高法院辩论的7大要点</span>
          <span class="news-item-title-en">7 Takeaways From the Supreme Court Arguments Over AR</span>
          <span class="news-value-point">💡 大法官们难以找到合适的法律标准来确定州和地方的武器禁令是否违反第二修正案</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/02/us/politics/iran-trump-iran-war-hormuz.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="美国官员将霍尔木兹海峡的局势描述为“已得到控制”，并且很少提及无人机损失的情况。" data-title="Iran Strikes Ships and U.S. Drones in Hormuz as Trump Weighs Next Move" data-date="12-03 05:42" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-03 05:42</span>
          <span class="news-item-title">特朗普权衡下一步行动之际，伊朗在霍尔木兹海峡袭击船只和美国无人机</span>
          <span class="news-item-title-en">Iran Strikes Ships and U.S. Drones in Hormuz as Trump Weighs Next Move</span>
          <span class="news-value-point">💡 美国官员将霍尔木兹海峡的局势描述为“已得到控制”，并且很少提及无人机损失的情况</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/02/us/politics/supreme-court-semiautomatic-rifles.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="两起与第二修正案相关的重大案件正在检验州法律和地方法律的合宪性，其中包括康涅狄格州在桑迪胡克小学大规模枪击事件后通过的一项法律。" data-title="Supreme Court Seems Skeptical of Bans on AR" data-date="12-03 05:26" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-03 05:26</span>
          <span class="news-item-title">最高法院似乎对增强现实（AR）禁令持怀疑态度</span>
          <span class="news-item-title-en">Supreme Court Seems Skeptical of Bans on AR</span>
          <span class="news-value-point">💡 两起与第二修正案相关的重大案件正在检验州法律和地方法律的合宪性，其中包括康涅狄格州在桑迪胡克小学大规模枪击事件后通过的一项法律</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/gadgets/1048894/cricut-joy-2-bundle-cyber-monday-2026-deal-sale" target="_blank" rel="noopener" data-cat="zonghe" data-summary="一些最贴心的节日礼物是让您自己动手制作的礼物。Cricut Joy 2 是一款小型切割机，让您轻松制作个性化的手提包、贴纸、水瓶、书签、卡片和其他礼物，" data-title="Cricut’s Joy 2 is $60 off and comes with enough supplies for 150 projects" data-date="12-03 05:00" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-03 05:00</span>
          <span class="news-item-title">Cricut Joy 2 现优惠 60 美元，并附带足够完成 150 个项目的材料</span>
          <span class="news-item-title-en">Cricut’s Joy 2 is $60 off and comes with enough supplies for 150 projects</span>
          <span class="news-value-point">💡 一些最贴心的节日礼物是让您自己动手制作的礼物</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/02/perplexity-caught-an-autonomous-ai-hacker-trying-to-steal-tokens/" target="_blank" rel="noopener" data-cat="zonghe" data-summary="针对Perplexity的网络攻击是使用名为Cairn的开源工具进行的，该工具类似于广泛使用的Artex黑客工具。" data-title="Perplexity caught an autonomous AI hacker trying to steal tokens" data-date="12-03 03:29" data-source="TechCrunch">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-03 03:29</span>
          <span class="news-item-title">Perplexity 抓获一名试图窃取代币的自主人工智能黑客</span>
          <span class="news-item-title-en">Perplexity caught an autonomous AI hacker trying to steal tokens</span>
          <span class="news-value-point">💡 针对Perplexity的网络攻击是使用名为Cairn的开源工具进行的，该工具类似于广泛使用的Artex黑客工具</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/games/1048934/xbox-achievement-stacking-playtest-review" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Xbox今天宣布了几项主要面向开发者的变更，其中一项更新旨在杜绝玩家通过同一款游戏的不同版本获得重复成就的途径。“成就记录了……" data-title="Xbox is cracking down on achievement stacking" data-date="12-03 03:00" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-03 03:00</span>
          <span class="news-item-title">Xbox正在严厉打击成就叠加行为</span>
          <span class="news-item-title-en">Xbox is cracking down on achievement stacking</span>
          <span class="news-value-point">💡 Xbox今天宣布了几项主要面向开发者的变更，其中一项更新旨在杜绝玩家通过同一款游戏的不同版本获得重复成就的途径</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/02/world/europe/iceland-ship-sinking-rescue.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="上周，一艘渔船在汹涌的北大西洋海浪中沉没，造成三人死亡，这是该国近15年来最严重的海上灾难。" data-title="How Iceland Raced to Save Sailors From a Disaster in Icy Waters" data-date="12-03 02:56" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-03 02:56</span>
          <span class="news-item-title">冰岛如何争分夺秒地从冰冷的海水中拯救水手免于灾难</span>
          <span class="news-item-title-en">How Iceland Raced to Save Sailors From a Disaster in Icy Waters</span>
          <span class="news-value-point">💡 上周，一艘渔船在汹涌的北大西洋海浪中沉没，造成三人死亡，这是该国近15年来最严重的海上灾难</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-03 07:28（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
