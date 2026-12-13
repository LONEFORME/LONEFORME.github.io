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
      <span>2026-12-13 23:08 抓取更新</span>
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
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×17 · 天空体育×11</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.chinanews.com.cn/gj/2026/12-13/10748024.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网马尼拉12月13日电 菲律宾媒体13日报道，一架直升机当天在菲律宾首都地区蒙廷卢帕市起飞后不久坠毁，机上5人受伤并被送医治疗。" data-title="菲律宾马尼拉一直升机坠毁 5人受伤" data-date="12-13 22:40" data-source="中国新闻网">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
        <span class="hero-featured-date">🕒 12-13 22:40</span>
      </div>
      <h2 class="hero-featured-title">菲律宾马尼拉一直升机坠毁 5人受伤</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.ithome.com/1/041/254.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 13 日消息，据四川广安市司法局官方公众号“法治广安”，近日，广安市前锋区人民法院审结一起信息网络买卖合同纠纷案。商家用“i9 级”“促销升级”等模糊表述诱导消费者下单，买家收货后才发现，宣传中的“高配”变成了十年前的服务器芯片和另一品牌的显卡。2025 年 5 月，高中生小付（化名）在某电商平台一家店铺下单购买了一台组装台式电脑。商品标题写得很诱人：“i9 级处理器”“RTX 4050 显卡”“畅玩 3A 大作”。小付遂支付货款 3286 元，购买了此商品。因学业繁忙，收到电脑后小付只是开机测试能否正常启动。直到 2026 年 2 月春节期间正式使用时，才发现电脑卡顿严重，连打开网页都异常缓慢，与“畅玩 3A 大作”的宣传相去甚远。一查配置，小付傻了眼，宣传中的“i9" data-title="货不对板：高中生花 3286 元买“i9 级处理器”电脑、使用卡顿严重，法院判决商家全额退款并赔偿" data-date="12-13 22:43" data-source="IT之家">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-cn">🇨🇳 IT之家</span>
      </div>
      <p class="hero-sub-title">货不对板：高中生花 3286 元买“i9 级处理器”电脑、使用卡顿严重，法院判决商家全额退款并赔偿</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/football/coventry-city-vs-aston-villa/live/559586" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Coventry vs Aston Villa team news LIVE!" data-title="Coventry vs Aston Villa team news LIVE!" data-date="12-13 23:00" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">Coventry vs Aston Villa team news LIVE!</p>
    </a>
    <a class="hero-sub-card" href="https://www.theverge.com/tech/1051683/boox-picco-e-ink-reader-crosspoint-reader-epub-ebook-hands-on" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Boox’s phone-sized Palma was one of the first pocketable e-readers, and Xteink’s devices quickly became a popular alternative over the past year for being smaller and cheaper. The Picco is Boox’s attempt to compete with Xteink’s e-readers by trading Android for simplified software that focuses on reading instead of trying to replicate everything a" data-title="Boox’s Picco takes the tiny e" data-date="12-13 23:00" data-source="The Verge">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-theverge">🌐 The Verge</span>
      </div>
      <p class="hero-sub-title">Boox’s Picco takes the tiny e</p>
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
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-13/10748024.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网马尼拉12月13日电 菲律宾媒体13日报道，一架直升机当天在菲律宾首都地区蒙廷卢帕市起飞后不久坠毁，机上5人受伤并被送医治疗。" data-title="菲律宾马尼拉一直升机坠毁 5人受伤" data-date="12-13 22:40" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-13 22:40</span>
          <span class="news-item-title">菲律宾马尼拉一直升机坠毁 5人受伤</span>
          <span class="news-value-point">💡 中新网马尼拉12月13日电 菲律宾媒体13日报道，一架直升机当天在菲律宾首都地区蒙廷卢帕市起飞后不久坠毁，机上5人受伤并被送医治疗</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-13/10748014.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月13日电 题：第十六届中国航展参展装备透露出三重信号" data-title="第十六届中国航展参展装备透露出三重信号" data-date="12-13 21:56" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-13 21:56</span>
          <span class="news-item-title">第十六届中国航展参展装备透露出三重信号</span>
          <span class="news-value-point">💡 中新社北京12月13日电 题：第十六届中国航展参展装备透露出三重信号</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-13/10748015.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社福州12月13日电 (叶艺琳)“你那边的歌我这边的腔，唱到最后都是家乡……”13日，福州三坊七巷沈葆桢故居院落内弦歌阵阵，“海峡和鸣·同歌共咏——中华民族音乐分享交流会”在此举行。" data-title="两岸音乐人聚首沈葆桢故居共谱“海峡和鸣”" data-date="12-13 21:55" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-13 21:55</span>
          <span class="news-item-title">两岸音乐人聚首沈葆桢故居共谱“海峡和鸣”</span>
          <span class="news-value-point">💡 中新社福州12月13日电 (叶艺琳)“你那边的歌我这边的腔，唱到最后都是家乡……”13日，福州三坊七巷沈葆桢故居院落内弦歌阵阵，“海峡和鸣·同歌…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-13/10748016.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社南京12月13日电 (记者 徐珊珊)12月13日晚，“烛光祭·国际和平集会”在侵华日军南京大屠杀遇难同胞纪念馆举行。来自不同国家和地区的200余名和平人士及各界代表手捧烛火，祭奠南京大屠杀死难者，传递和平心声。" data-title="南京大屠杀死难者“烛光祭”：荧荧微光汇聚和平力量" data-date="12-13 21:54" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-13 21:54</span>
          <span class="news-item-title">南京大屠杀死难者“烛光祭”：荧荧微光汇聚和平力量</span>
          <span class="news-value-point">💡 中新社南京12月13日电 (记者 徐珊珊)12月13日晚，“烛光祭·国际和平集会”在侵华日军南京大屠杀遇难同胞纪念馆举行</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-13/10748011.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="二十国集团(G20)领导人第二十一次峰会即将在美国佛罗里达州迈阿密举行。" data-title="非洲智库：期待中国在G20发挥引领作用 推动全球公平发展" data-date="12-13 21:16" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-13 21:16</span>
          <span class="news-item-title">非洲智库：期待中国在G20发挥引领作用 推动全球公平发展</span>
          <span class="news-value-point">💡 二十国集团(G20)领导人第二十一次峰会即将在美国佛罗里达州迈阿密举行</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-13/10748010.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="13日是第十三个南京大屠杀死难者国家公祭日。铭记历史，是为了守护和平。然而，近年来，日本社会对侵略历史的认知逐渐淡化，历史教育中对侵略罪行的记述也不够充分。日本“抚顺奇迹继承会”成员、神田外语大学兼任讲师远藤美幸指出，日本社会必须正视侵略历史，警惕历史记忆被淡化、历史真相遭掩盖。" data-title="日本学者：不反省历史就无法汲取教训" data-date="12-13 21:13" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-13 21:13</span>
          <span class="news-item-title">日本学者：不反省历史就无法汲取教训</span>
          <span class="news-value-point">💡 13日是第十三个南京大屠杀死难者国家公祭日</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-13/10747988.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月13日电 综合报道，据美联社预测，当地时间12日，共和党在路易斯安那州两场联邦众议院决选中获胜。这是本轮中期选举最后两场待决出的众议院席位争夺，也由此确定了新一届众议院的最终党派席位格局。" data-title="美媒：美国中期选举基本尘埃落定，众议院最终党派席位格局确定" data-date="12-13 21:08" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-13 21:08</span>
          <span class="news-item-title">美媒：美国中期选举基本尘埃落定，众议院最终党派席位格局确定</span>
          <span class="news-value-point">💡 中新网12月13日电 综合报道，据美联社预测，当地时间12日，共和党在路易斯安那州两场联邦众议院决选中获胜</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-13/10747971.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="“开放是中国式现代化的鲜明标识。”" data-title="以中国式现代化新成就为世界发展提供新机遇" data-date="12-13 21:06" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-13 21:06</span>
          <span class="news-item-title">以中国式现代化新成就为世界发展提供新机遇</span>
          <span class="news-value-point">💡 “开放是中国式现代化的鲜明标识</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-13/10747932.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社马尼拉12月13日电(记者 周璟)据菲律宾媒体13日报道，该国甲米地省日前发生一起运钞车劫案，7名武装人员劫持运钞车并抢走大约2亿菲律宾比索(约合312万美元)的现金。警方正调查这起案件是否涉及内部人员串通。" data-title="菲律宾发生2亿比索运钞车劫案 警方调查是否涉内部串通" data-date="12-13 20:00" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-13 20:00</span>
          <span class="news-item-title">菲律宾发生2亿比索运钞车劫案 警方调查是否涉内部串通</span>
          <span class="news-value-point">💡 中新社马尼拉12月13日电(记者 周璟)据菲律宾媒体13日报道，该国甲米地省日前发生一起运钞车劫案，7名武装人员劫持运钞车并抢走大约2亿菲律宾比…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-13/10747908.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月13日电 综合俄罗斯卫星通讯社13日报道，俄罗斯总统普京表示，俄罗斯武装力量和国防工业企业完成任务，已将最新“萨尔马特”导弹投入战斗值班。" data-title="普京宣布：最新“萨尔马特”导弹已投入战斗值班" data-date="12-13 18:17" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-13 18:17</span>
          <span class="news-item-title">普京宣布：最新“萨尔马特”导弹已投入战斗值班</span>
          <span class="news-value-point">💡 中新网12月13日电 综合俄罗斯卫星通讯社13日报道，俄罗斯总统普京表示，俄罗斯武装力量和国防工业企业完成任务，已将最新“萨尔马特”导弹投入战斗…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-13/10747882.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月13日电 综合消息：以色列中部城市特拉维夫12日晚同时举行支持新政府和反对新政府的示威活动。以色列警方13日通报称，5名警察在示威活动引发的骚乱中受伤，30名示威者被逮捕。" data-title="以色列特拉维夫同时爆发支持和反对新政府示威" data-date="12-13 17:36" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-13 17:36</span>
          <span class="news-item-title">以色列特拉维夫同时爆发支持和反对新政府示威</span>
          <span class="news-value-point">💡 中新社北京12月13日电 综合消息：以色列中部城市特拉维夫12日晚同时举行支持新政府和反对新政府的示威活动</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-13/10747868.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="12月13日是南京大屠杀死难者国家公祭日。13日上午10时，公祭仪式将在位于南京的侵华日军南京大屠杀遇难同胞纪念馆集会广场举行。与此同时，日本国内有识之士也在反思历史。" data-title="日作家：日本应正视侵略历史 承担责任" data-date="12-13 16:24" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-13 16:24</span>
          <span class="news-item-title">日作家：日本应正视侵略历史 承担责任</span>
          <span class="news-value-point">💡 12月13日是南京大屠杀死难者国家公祭日</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/13/us/politics/judge-reyes-trump-east-potomac-golf.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="The decision was part of a larger confrontation over the future of East Potomac Park, where President Trump wants to build a championship-level course." data-title="Judge Indefinitely Blocks Trump Administration From Closing D.C. Golf Course" data-date="12-13 14:02" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-13 14:02</span>
          <span class="news-item-title">Judge Indefinitely Blocks Trump Administration From Closing D.C. Golf Course</span>
          <span class="news-value-point">💡 The decision was part of a larger confrontation over the future of East …</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cvn0d7n64djwo/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中国车的全球化，看似在重复四十多年前日本车的剧本，但面对的已是另一个时代。12月9日，美国众议院通过法案，拟禁止中国汽车在美国进口、销售甚至生产，禁令至少持续至2042年。一边是市场份额的历史性易位，一边是愈加密集的政策壁垒。中国车企会复制日本的成功路径吗？" data-title="中国汽车正在全球取代日本车吗？相似的剧本，迥异的时代" data-date="12-13 13:02" data-source="BBC">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-13 13:02</span>
          <span class="news-item-title">中国汽车正在全球取代日本车吗？相似的剧本，迥异的时代</span>
          <span class="news-value-point">💡 中国车的全球化，看似在重复四十多年前日本车的剧本，但面对的已是另一个时代</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/12/us/politics/12pol-louisiana-5th-district-runoff.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="两位州议员Gabe Firment和Blake Miguez在共和党占多数的选区击败了民主党的挑战者。" data-title="Midterms End With Republican Victories in Louisiana House Runoffs" data-date="12-13 12:43" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-13 12:43</span>
          <span class="news-item-title">中期选举以共和党在路易斯安那州众议院决胜轮的胜利告终</span>
          <span class="news-item-title-en">Midterms End With Republican Victories in Louisiana House Runoffs</span>
          <span class="news-value-point">💡 两位州议员Gabe Firment和Blake Miguez在共和党占多数的选区击败了民主党的挑战者</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.ithome.com/1/041/254.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 13 日消息，据四川广安市司法局官方公众号“法治广安”，近日，广安市前锋区人民法院审结一起信息网络买卖合同纠纷案。商家用“i9 级”“促销升级”等模糊表述诱导消费者下单，买家收货后才发现，宣传中的“高配”变成了十年前的服务器芯片和另一品牌的显卡。2025 年 5 月，高中生小付（化名）在某电商平台一家店铺下单购买了一台组装台式电脑。商品标题写得很诱人：“i9 级处理器”“RTX 4050 显卡”“畅玩 3A 大作”。小付遂支付货款 3286 元，购买了此商品。因学业繁忙，收到电脑后小付只是开机测试能否正常启动。直到 2026 年 2 月春节期间正式使用时，才发现电脑卡顿严重，连打开网页都异常缓慢，与“畅玩 3A 大作”的宣传相去甚远。一查配置，小付傻了眼，宣传中的“i9" data-title="货不对板：高中生花 3286 元买“i9 级处理器”电脑、使用卡顿严重，法院判决商家全额退款并赔偿" data-date="12-13 22:43" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-13 22:43</span>
          <span class="news-item-title">货不对板：高中生花 3286 元买“i9 级处理器”电脑、使用卡顿严重，法院判决商家全额退款并赔偿</span>
          <span class="news-value-point">💡 IT之家 12 月 13 日消息，据四川广安市司法局官方公众号“法治广安”，近日，广安市前锋区人民法院审结一起信息网络买卖合同纠纷案</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/video-games/pc-gaming/ukrainian-dev-builds-1-1-kyiv-air-defense-game-in-under-25-days-using-claude-code-dev-says-game-offers-an-illusion-of-control-to-cope-with-real-life-attacks-200-000-lines-of-code-would-have-taken-eight-years-to-write-manually" target="_blank" rel="noopener" data-cat="keji" data-summary="City defense game Kyiv 2027 is scheduled for launch at the end of 2027." data-title="Ukrainian dev builds 1:1 Kyiv air defense game in under 25 days using Claude Code" data-date="12-13 22:25" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-13 22:25</span>
          <span class="news-item-title">Ukrainian dev builds 1:1 Kyiv air defense game in under 25 days using Claude Code</span>
          <span class="news-value-point">💡 City defense game Kyiv 2027 is scheduled for launch at the end of 2027.</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/041/251.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 13 日消息，海贝 HiBy R6 III Ultimate Edition 音乐播放器现已发售，新品采用黄铜机身设计，全球限量 800 台，售价 3298 元。据介绍，这款播放器配备四颗 CS43198 组成的 DAC 阵列，大幅提升声音密度。A 类耳放输出由 2 颗 OPA1652 运放驱动 +16 颗人工匹配的晶体管组成，搭配 4 颗 ELNA 音频电容。同时，该播放器支持 A/AB 类耳放输出，配备 4500mAh 大电池，单端播放时间可达 11 小时。搭载高通骁龙 665 芯片，拥有 8GB 内存和 128GB 存储空间，拥有 Android 12 开放式系统，可自由安装 App。支持全局 DRA 技术，绕过安卓 SRC 采样。此外，该播放器支持 MQA 16X" data-title="海贝 R6 III Ultimate Edition 音乐播放器上市，3298 元" data-date="12-13 22:24" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-13 22:24</span>
          <span class="news-item-title">海贝 R6 III Ultimate Edition 音乐播放器上市，3298 元</span>
          <span class="news-value-point">💡 IT之家 12 月 13 日消息，海贝 HiBy R6 III Ultimate Edition 音乐播放器现已发售，新品采用黄铜机身设计，全球…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/semiconductors/co-founder-of-chinas-leading-chipmaker-says-country-is-now-five-or-six-years-behind-tsmc-collapsing-from-one-year-at-its-best-smic-blames-us-restrictions-on-chipmaking-equipment" target="_blank" rel="noopener" data-cat="keji" data-summary="SMIC co-founder Xie Zhifeng says China has fallen five or six years behind TSMC in chipmaking, up from one year at its best." data-title="Co-founder of China&#39;s leading chipmaker says the country is now five or six years behind TSMC" data-date="12-13 21:30" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-13 21:30</span>
          <span class="news-item-title">Co-founder of China's leading chipmaker says the country is now five or six years behind TSMC</span>
          <span class="news-value-point">💡 SMIC co-founder Xie Zhifeng says China has fallen five or six years behi…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/dram/huawei-to-detail-new-64-channel-4-096-bit-custom-hbm-at-trade-show-5-layer-hybrid-bonded-design-doubles-hbm4-width-to-bypass-chinas-process-limits" target="_blank" rel="noopener" data-cat="keji" data-summary="Huawei set to detail its custom high-bandwidth memory with a 4,096 interface at the ISSCC 2027." data-title="Huawei to detail new 64-channel, 4,096-bit custom HBM at trade show" data-date="12-13 21:05" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-13 21:05</span>
          <span class="news-item-title">Huawei to detail new 64-channel, 4,096-bit custom HBM at trade show</span>
          <span class="news-value-point">💡 Huawei set to detail its custom high-bandwidth memory with a 4,096 inter…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/semiconductors/tsmcs-employee-only-shop-lists-five-chip-fab-and-hq-lego-sets-until-christmas-eve-resellers-already-ask-a-steep-premium-despite-no-profiteering-warnings-desirable-brick-building-kits-join-recent-additions-like-rice-cookers-sneakers-handbags-and-more" target="_blank" rel="noopener" data-cat="keji" data-summary="Five TSMC Lego sets are up for pre-order on the official employee store." data-title="TSMC&#39;s employee-only shop lists five chip fab and HQ Lego sets until Christmas Eve" data-date="12-13 20:35" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-13 20:35</span>
          <span class="news-item-title">TSMC's employee-only shop lists five chip fab and HQ Lego sets until Christmas Eve</span>
          <span class="news-value-point">💡 Five TSMC Lego sets are up for pre-order on the official employee store.</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/deleted-github-bug-report-posts-suggest-baidu-trained-ai-models-on-6-144-banned-nvidia-b300-gpus-disguised-b30z-cluster-packs-3x-the-chips-deepseek-used-for-v3" target="_blank" rel="noopener" data-cat="keji" data-summary="Deleted lines in GitHub posts say Baidu trained ERNIE-5.5-Omni-Flash on 768 nodes of Nvidia B300-class B30Z GPUs." data-title="Deleted GitHub bug report posts suggest Baidu trained AI models on 6,144 banned Nvidia B300 GPUs" data-date="12-13 20:05" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-13 20:05</span>
          <span class="news-item-title">Deleted GitHub bug report posts suggest Baidu trained AI models on 6,144 banned Nvidia B300 GPUs</span>
          <span class="news-value-point">💡 Deleted lines in GitHub posts say Baidu trained ERNIE-5.5-Omni-Flash on …</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/software/microsoft-office/intrepid-developer-releases-version-of-microsoft-word-1-0-running-entirely-on-a-gpu-shader-late-1980s-word-processor-for-windows-runs-in-any-webgpu-capable-browser" target="_blank" rel="noopener" data-cat="keji" data-summary="An intrepid developer has released a version of Microsoft Word for Windows 1.0 that runs &#39;entirely inside WebGPU WGSL shaders.&#39;" data-title="Intrepid developer releases version of Microsoft Word 1.0 running entirely on a GPU shader" data-date="12-13 19:35" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-13 19:35</span>
          <span class="news-item-title">Intrepid developer releases version of Microsoft Word 1.0 running entirely on a GPU shader</span>
          <span class="news-value-point">💡 An intrepid developer has released a version of Microsoft Word for Windo…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/041/121.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 13 日消息，七彩虹 (Colorful) 今年 11 月推出了 AMD Socket AM5 平台超频旗舰主板 iGame X870E VULCAN X OC V14。这一型号是原版“火神”iGame X870E VULCAN OC V14 的改款，采用了与 iGame X870E VULCAN W OC V14“白火神”相同的新版 ID 设计。iGame X870E VULCAN X OC V14 的整体规格也与 iGame X870E VULCAN W OC V14 一致：支持双通道 DDR5-10600+MT/s(OC) 内存，5 个 M.2 SSD 插槽中 2 个支持 PCIe Gen5。这款主板具备 2 条 PCIe 插槽，分别支持 Gen5 ×16 和 Ge" data-title="七彩虹推出 iGame X870E VULCAN X OC V14 主板：黑火神改款，强化内存超频" data-date="12-13 12:03" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-13 12:03</span>
          <span class="news-item-title">七彩虹推出 iGame X870E VULCAN X OC V14 主板：黑火神改款，强化内存超频</span>
          <span class="news-value-point">💡 IT之家 12 月 13 日消息，七彩虹 (Colorful) 今年 11 月推出了 AMD Socket AM5 平台超频旗舰主板 iGame…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/041/063.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 13 日消息，当地时间周六，OpenAI 公布了对十多个长期悬而未决的数学问题的解决方案，进一步扩充了这家 AI 巨头宣称已攻克的重大数学谜题名单。OpenAI 表示，其模型在本次发布中解决的问题包括广义黎曼猜想（extended Riemann Hypothesis）和数论方程。尽管 Anthropic 公司的数学家莱文特 · 阿尔珀格（Levent Alpöge）曾在 11 月解决过黎曼猜想，但 OpenAI 称，他们现在用另一种方法解决了该问题。IT之家注意到，OpenAI 首席执行官萨姆 · 奥尔特曼（Sam Altman）在社交平台 X 上转发了研究负责人丹 · 罗伯茨（Dan Roberts）关于新解决方案的声明，并配文：“享受吧！”（enjoy!）OpenA" data-title="OpenAI 称用内部模型解决了多个数学难题，含广义黎曼猜想新证明" data-date="12-13 07:08" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-13 07:08</span>
          <span class="news-item-title">OpenAI 称用内部模型解决了多个数学难题，含广义黎曼猜想新证明</span>
          <span class="news-value-point">💡 IT之家 12 月 13 日消息，当地时间周六，OpenAI 公布了对十多个长期悬而未决的数学问题的解决方案，进一步扩充了这家 AI 巨头宣称已…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/data-centers/two-thirds-of-planned-texas-data-centers-dont-have-customers-yet-as-phantom-ai-projects-increase-power-requests-risk-driving-homeowners-utility-prices-much-higher" target="_blank" rel="noopener" data-cat="keji" data-summary="ERCOT的审计显示，在429家大负荷申请方中，只有143家有实际客户排队使用其设施。" data-title="Two-thirds of planned Texas data centers don’t have customers yet as &#39;phantom&#39; AI projects increase" data-date="12-13 04:05" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-13 04:05</span>
          <span class="news-item-title">随着“幽灵”人工智能项目的增加，三分之二的德州计划数据中心尚无客户</span>
          <span class="news-item-title-en">Two-thirds of planned Texas data centers don’t have customers yet as 'phantom' AI projects increase</span>
          <span class="news-value-point">💡 ERCOT的审计显示，在429家大负荷申请方中，只有143家有实际客户排队使用其设施</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/ai-artificial-intelligence/1055420/researchers-derailed-ai-cyberattacks-with-video-games" target="_blank" rel="noopener" data-cat="keji" data-summary="安全公司Tracebit展示了，在某些情况下，视频游戏可能会分散负责实施网络攻击的AI代理的注意力。在实验环境中，研究人员要求几个智能体对一个存在漏洞的AWS环境进行安全评估。" data-title="Researchers derailed AI cyberattacks with video games" data-date="12-13 03:13" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-13 03:13</span>
          <span class="news-item-title">研究人员通过视频游戏挫败了人工智能网络攻击</span>
          <span class="news-item-title-en">Researchers derailed AI cyberattacks with video games</span>
          <span class="news-value-point">💡 安全公司Tracebit展示了，在某些情况下，视频游戏可能会分散负责实施网络攻击的AI代理的注意力</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/12/ex-openai-and-anthropic-safety-insiders-turn-to-lawmakers-to-rein-in-former-employers/" target="_blank" rel="noopener" data-cat="keji" data-summary="OpenAI和Anthropic的前安全员工正在推动立法，以放缓尖端人工智能的发展，他们表示担心实验室内部的竞争压力会削弱确保人工智能安全的努力。" data-title="Ex-OpenAI and Anthropic safety insiders turn to lawmakers to rein in former employers" data-date="12-13 02:00" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-13 02:00</span>
          <span class="news-item-title">OpenAI和Anthropic的前安全内部人士向立法者求助，以期约束其前雇主</span>
          <span class="news-item-title-en">Ex-OpenAI and Anthropic safety insiders turn to lawmakers to rein in former employers</span>
          <span class="news-value-point">💡 OpenAI和Anthropic的前安全员工正在推动立法，以放缓尖端人工智能的发展，他们表示担心实验室内部的竞争压力会削弱确保人工智能安全的努力</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/12/openai-reportedly-sees-major-revenue-slowdown/" target="_blank" rel="noopener" data-cat="keji" data-summary="据报道，OpenAI 在 11 月未能实现大部分收入目标。" data-title="OpenAI reportedly sees major revenue slowdown" data-date="12-13 01:27" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-13 01:27</span>
          <span class="news-item-title">据报道，OpenAI的收入大幅放缓</span>
          <span class="news-item-title-en">OpenAI reportedly sees major revenue slowdown</span>
          <span class="news-value-point">💡 据报道，OpenAI 在 11 月未能实现大部分收入目标</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/report/1055225/openai-chatgpt-water-electricity-disclosures" target="_blank" rel="noopener" data-cat="keji" data-summary="OpenAI 用芝麻粒和观看电视的秒数来衡量其环境影响，而不是用数据中心对社区的实际影响来衡量。在最近一周发布的一份新技术报告和博客文章中，OpenAI透露，一次ChatGPT查询u" data-title="OpenAI’s new water and power numbers are missing the big picture" data-date="12-13 01:24" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-13 01:24</span>
          <span class="news-item-title">OpenAI 的新用水量和用电量数据没有反映出整体情况</span>
          <span class="news-item-title-en">OpenAI’s new water and power numbers are missing the big picture</span>
          <span class="news-value-point">💡 OpenAI 用芝麻粒和观看电视的秒数来衡量其环境影响，而不是用数据中心对社区的实际影响来衡量</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.skysports.com/football/coventry-city-vs-aston-villa/live/559586" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Coventry vs Aston Villa team news LIVE!" data-title="Coventry vs Aston Villa team news LIVE!" data-date="12-13 23:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-13 23:00</span>
          <span class="news-item-title">Coventry vs Aston Villa team news LIVE!</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/lincoln-city-vs-norwich-city/live/560742" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Lincoln hit back to lead Norwich LIVE!" data-title="Lincoln hit back to lead Norwich LIVE!" data-date="12-13 21:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-13 21:30</span>
          <span class="news-item-title">Lincoln hit back to lead Norwich LIVE!</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/sunderland-vs-nottingham-forest/live/559593" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Sunderland pegged back by Forest as Ndoye levels LIVE!" data-title="Sunderland pegged back by Forest as Ndoye levels LIVE!" data-date="12-13 20:32" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-13 20:32</span>
          <span class="news-item-title">Sunderland pegged back by Forest as Ndoye levels LIVE!</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/brighton-and-hove-albion-vs-everton/live/559585" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Pickford denies Brighton a second goal vs Everton LIVE!" data-title="Pickford denies Brighton a second goal vs Everton LIVE!" data-date="12-13 20:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-13 20:30</span>
          <span class="news-item-title">Pickford denies Brighton a second goal vs Everton LIVE!</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/arsenal-vs-bournemouth/live/559584" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Hill equalises for Bournemouth against Arsenal LIVE!" data-title="Hill equalises for Bournemouth against Arsenal LIVE!" data-date="12-13 20:01" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-13 20:01</span>
          <span class="news-item-title">Hill equalises for Bournemouth against Arsenal LIVE!</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/crgqxpdp77pgo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Tony Pulis explains why Mauricio Pochettino&#39;s situation at Manchester United shows managers are not just tacticians and psychologists - they have to be politicians and peacemakers too." data-title="How fans versus owners battle gives Pochettino opportunity at Man Utd" data-date="12-13 15:39" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-13 15:39</span>
          <span class="news-item-title">How fans versus owners battle gives Pochettino opportunity at Man Utd</span>
          <span class="news-value-point">💡 Tony Pulis explains why Mauricio Pochettino's situation at Manchester Un…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13623224/arsenal-transfer-news-real-madrid-star-vinicius-jr-off-the-table-as-club-draw-up-eight-man-january-shortlist-of-forward-targets-paper-talk" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="周日报纸上的头条新闻和转会传闻……" data-title="Papers: Arsenal put eight forwards on shortlist but Vini Jr off the table" data-date="12-13 06:10" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-13 06:10</span>
          <span class="news-item-title">媒体报道：阿森纳将八名前锋列入候选名单，但维尼修斯不在其中</span>
          <span class="news-item-title-en">Papers: Arsenal put eight forwards on shortlist but Vini Jr off the table</span>
          <span class="news-value-point">💡 周日报纸上的头条新闻和转会传闻……</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025499/man-city-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Man City latest: Things haven&#39;t gone our way, says Anderson" data-title="Man City latest: Things haven&#39;t gone our way, says Anderson" data-date="12-13 05:55" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-13 05:55</span>
          <span class="news-item-title">曼城最新消息：安德森表示，事情没有按我们的预期发展</span>
          <span class="news-item-title-en">Man City latest: Things haven't gone our way, says Anderson</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/articles/cm782gl93d3yo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼城与切尔西的比赛以戏剧性的3-3平局收场，这总结了恩佐·马雷斯卡执教的球队本赛季的混乱表现，而101分钟的比赛过程则概括了他们在场上场下都缺乏掌控力的情况。" data-title="Drama, chaos and uncertainty - a game to sum up Man City&#39;s season" data-date="12-13 05:19" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-13 05:19</span>
          <span class="news-item-title">戏剧性、混乱和不确定性——一场总结曼城本赛季的游戏</span>
          <span class="news-item-title-en">Drama, chaos and uncertainty - a game to sum up Man City's season</span>
          <span class="news-value-point">💡 曼城与切尔西的比赛以戏剧性的3-3平局收场，这总结了恩佐·马雷斯卡执教的球队本赛季的混乱表现，而101分钟的比赛过程则概括了他们在场上场下都缺乏…</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/videos/ck1ewq93n71zo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在伊蒂哈德球场一场跌宕起伏、争议不断的英超联赛中，利维·科尔威尔在比赛结束前六分钟的乌龙球帮助曼城以 3-3 战平切尔西。" data-title="Man City draw with Chelsea in six-goal thriller after late own goal" data-date="12-13 05:01" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-13 05:01</span>
          <span class="news-item-title">曼城在最后时刻的乌龙球后，与切尔西上演六球大战，最终握手言和</span>
          <span class="news-item-title-en">Man City draw with Chelsea in six-goal thriller after late own goal</span>
          <span class="news-value-point">💡 在伊蒂哈德球场一场跌宕起伏、争议不断的英超联赛中，利维·科尔威尔在比赛结束前六分钟的乌龙球帮助曼城以 3-3 战平切尔西</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025497/chelsea-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Chelsea latest: Rogers explains his and Palmer&#39;s goal celebration" data-title="Chelsea latest: Rogers explains his and Palmer&#39;s goal celebration" data-date="12-13 04:35" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-13 04:35</span>
          <span class="news-item-title">切尔西最新消息：罗杰斯解释他和帕尔默的进球庆祝动作</span>
          <span class="news-item-title-en">Chelsea latest: Rogers explains his and Palmer's goal celebration</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/watch/video/13623209/kilmarnock-3-1-dundee-scottish-premiership-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="观看基尔马诺克与邓迪之间苏格兰足球超级联赛的精彩集锦。" data-title="Kilmarnock 3" data-date="12-13 04:34" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-13 04:34</span>
          <span class="news-item-title">基尔马诺克 3</span>
          <span class="news-item-title-en">Kilmarnock 3</span>
          <span class="news-value-point">💡 观看基尔马诺克与邓迪之间苏格兰足球超级联赛的精彩集锦</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/manchester-city-vs-chelsea/report/559592" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼城与切尔西在伊蒂哈德球场以 3-3 的惊人比分握手言和，恩佐·马雷斯卡未能战胜他不到一年前离开的球队。" data-title="Man City and Chelsea share dramatic draw as VAR takes centre stage again" data-date="12-13 04:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-13 04:00</span>
          <span class="news-item-title">曼城与切尔西战成平局，VAR再次成为焦点</span>
          <span class="news-item-title-en">Man City and Chelsea share dramatic draw as VAR takes centre stage again</span>
          <span class="news-value-point">💡 曼城与切尔西在伊蒂哈德球场以 3-3 的惊人比分握手言和，恩佐·马雷斯卡未能战胜他不到一年前离开的球队</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/videos/cvx2x6drwgd4o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="马蒂亚斯·费尔南德斯-帕尔多为纽卡斯尔打入了他在英超的首粒进球，客队在波特曼路球场以 3-0 大胜伊普斯维奇镇。这场失利让伊普斯维奇跌入英超降级区。" data-title="Ipswich drop into relegation zone as Newcastle cruise to victory" data-date="12-13 03:59" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-13 03:59</span>
          <span class="news-item-title">纽卡斯尔轻松取胜，伊普斯维奇跌入降级区</span>
          <span class="news-item-title-en">Ipswich drop into relegation zone as Newcastle cruise to victory</span>
          <span class="news-value-point">💡 马蒂亚斯·费尔南德斯-帕尔多为纽卡斯尔打入了他在英超的首粒进球，客队在波特曼路球场以 3-0 大胜伊普斯维奇镇</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/videos/c3n0lwzrze90o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Jaidon Anthony和Keane Lewis-Potter早早破门，帮助布伦特福德在与同城对手富勒姆的比赛中以2-0轻松取胜。这场胜利使客队跻身英超前四。" data-title="Brentford move into top four with comfortable win at Fulham" data-date="12-13 03:59" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-13 03:59</span>
          <span class="news-item-title">布伦特福德轻松战胜富勒姆，跻身前四</span>
          <span class="news-item-title-en">Brentford move into top four with comfortable win at Fulham</span>
          <span class="news-value-point">💡 Jaidon Anthony和Keane Lewis-Potter早早破门，帮助布伦特福德在与同城对手富勒姆的比赛中以2-0轻松取胜</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.theverge.com/tech/1051683/boox-picco-e-ink-reader-crosspoint-reader-epub-ebook-hands-on" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Boox’s phone-sized Palma was one of the first pocketable e-readers, and Xteink’s devices quickly became a popular alternative over the past year for being smaller and cheaper. The Picco is Boox’s attempt to compete with Xteink’s e-readers by trading Android for simplified software that focuses on reading instead of trying to replicate everything a" data-title="Boox’s Picco takes the tiny e" data-date="12-13 23:00" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-13 23:00</span>
          <span class="news-item-title">Boox’s Picco takes the tiny e</span>
          <span class="news-value-point">💡 Boox’s phone-sized Palma was one of the first pocketable e-readers, and …</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/ssds/electronics-whiz-stranded-by-proprietary-sony-ssd-built-their-own-open-source-replacement-drive-design-shared-on-github-sony-vaio-p-series-umpc-lives-again" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Electronics wizard Dosdude1 gave a retrolicious Sony Vaio P-Series UMPC a new lease of life after its SSD failed and has shared the custom replacement drive design on GitHub." data-title="Electronics whiz stranded by proprietary Sony SSD, so they built their own" data-date="12-13 22:55" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-13 22:55</span>
          <span class="news-item-title">Electronics whiz stranded by proprietary Sony SSD, so they built their own</span>
          <span class="news-value-point">💡 Electronics wizard Dosdude1 gave a retrolicious Sony Vaio P-Series UMPC …</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/watch/video/13623357/lazio-2-1-roma-serie-a-highlights" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Highlights of the Serie A match between Lazio and Roma." data-title="Late Zaccagni penalty sees Lazio edge Roma in dramatic derby!" data-date="12-13 22:54" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-13 22:54</span>
          <span class="news-item-title">Late Zaccagni penalty sees Lazio edge Roma in dramatic derby!</span>
          <span class="news-value-point">💡 Highlights of the Serie A match between Lazio and Roma.</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/041/253.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 13 日消息，荣耀平板与 IOT 产品领域总经理 @荣耀全场景利用哥 昨天在微博发文，晒出荣耀 X10 Note“阔直板”平板的保护套。从他发布的照片我们可以看到，这款保护套背部右侧带有手写笔收纳槽，左侧配备支架，方便用户横屏或竖屏使用。后续这名经理在评论区表示，这台平板的手写笔不需要充电，号称是“业界真正的魔法笔”。据IT之家此前报道，荣耀 X10 Note“阔直板”平板已在京东上架，新机配备 7.5 英寸屏幕，提供曜石黑、月影白和鸿福红三款配色。博主 @体验more 透露，称荣耀 X10 Note 搭载了 7.45± 英寸 1080P LCD 屏，摄像头 50MP，可插卡，将于 12 月中下旬发布，属于“能当手机用的入门级平板”。" data-title="荣耀 X10 Note 保护套亮相：自带支架、手写笔槽" data-date="12-13 22:39" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-13 22:39</span>
          <span class="news-item-title">荣耀 X10 Note 保护套亮相：自带支架、手写笔槽</span>
          <span class="news-value-point">💡 IT之家 12 月 13 日消息，荣耀平板与 IOT 产品领域总经理 @荣耀全场景利用哥 昨天在微博发文，晒出荣耀 X10 Note“阔直板”平…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/041/249.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 13 日消息，12 月 9 日，现代汽车正式发布 The new SANTA FE（中期改款胜达）内外饰设计官图，新车为第五代胜达的部分变更车型。官方介绍称，新车延续胜达标志性的方盒子轮廓，前脸采用受城市建筑照明启发的垂直 H-Edge Lighting，配合水平贯穿中央灯带与纤细大灯，黑色高光格栅与立体保险杠、护板共同强化 SUV 形象。车身侧面保留直线比例与水平腰线，换装全新设计轮圈；尾部沿用同款 H 形灯组，垂直水平组合尾灯搭配中央灯带，尾门与保险杠按客户反馈做立体修整，保留宽大开口。配色方面，普通版新增 Agave Green Metallic（龙舌兰绿金属漆），搭配黑 / 龙舌兰绿内饰双色；户外向 XRT 版本提供专属 Baja Sand 沙色车漆。座舱采用水平" data-title="现代胜达中期改款官图公布：全新外观设计，现款 19.58 万元起" data-date="12-13 22:03" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-13 22:03</span>
          <span class="news-item-title">现代胜达中期改款官图公布：全新外观设计，现款 19.58 万元起</span>
          <span class="news-value-point">💡 IT之家 12 月 13 日消息，12 月 9 日，现代汽车正式发布 The new SANTA FE（中期改款胜达）内外饰设计官图，新车为第五…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/drones/china-showcases-1-010-drone-swarm-warfare-drill-at-airshow-china-2026-610-ai-driven-interceptors-use-nets-blasts-and-collisions-to-finish-off-400-uav-assault-with-triple-layer-defense" target="_blank" rel="noopener" data-cat="zonghe" data-summary="A video from Airshow China 2026 captures a simulated assault on a strategic Chinese facility by a 400-strong drone swarm being countered by a throng of 610 interceptor drones." data-title="China showcases 1,010-drone swarm warfare drill at Airshow China 2026" data-date="12-13 22:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-13 22:00</span>
          <span class="news-item-title">China showcases 1,010-drone swarm warfare drill at Airshow China 2026</span>
          <span class="news-value-point">💡 A video from Airshow China 2026 captures a simulated assault on a strate…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/tech/1055366/dji-osmo-pocket-4p-vs-insta360-luna-ultra-neither-wins" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Last weekend, I put 2026&#39;s hottest new cameras to the ultimate test - a kids&#39; ballet recital. Can you really call yourself a techy parent until you&#39;ve fought for grainy footage of tutu-wearing 6-year-olds in a poorly lit auditorium? I&#39;d never gotten any decent video in this room with my DJI Osmo Pocket 3, since […]" data-title="Why I’m returning the hottest cameras of the year" data-date="12-13 22:00" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-13 22:00</span>
          <span class="news-item-title">Why I’m returning the hottest cameras of the year</span>
          <span class="news-value-point">💡 Last weekend, I put 2026's hottest new cameras to the ultimate test - a …</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-13/10748013.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新社北京12月13日电 (记者 陈杭)今年是上海合作组织成立25周年。12月13日，上海合作组织青少年“走近机器人”活动在北京举办，邀请多国青少年开启机器人探索之旅。" data-title="上海合作组织青少年在北京“走近”机器人" data-date="12-13 21:55" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-13 21:55</span>
          <span class="news-item-title">上海合作组织青少年在北京“走近”机器人</span>
          <span class="news-value-point">💡 中新社北京12月13日电 (记者 陈杭)今年是上海合作组织成立25周年</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/041/247.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 13 日消息，据中国科学院官网，阻塞性睡眠呼吸暂停综合征是一种常见的睡眠呼吸障碍，若长期未得到有效识别和干预，可能增加心脑血管疾病等健康风险。目前，临床诊断主要依靠多导睡眠监测，该技术设备复杂、检测成本较高，且需要专业机构和人员支撑。因此，开发低成本、无创、便携的呼吸监测技术，是推进家庭长期监测与早期风险筛查的重要方向。近日，中国科学院大连化学物理研究所开发了一种兼具高拉伸性与超低应变检测限的生物杂化导电水凝胶，并将其与医用口罩、蓝牙无线传输模块集成，构建了柔性呼吸监测平台。该平台能够捕获呼吸引起的细微形变及鼾声相关振动，有望为资源有限场景下的家庭呼吸健康监测和睡眠呼吸异常初步风险筛查提供新的技术路径。▲ 可用于睡眠呼吸暂停预筛查的柔性呼吸监测平台据介绍，针对导电水凝胶难" data-title="可用于睡眠呼吸暂停预筛查，中国科学院开发出柔性呼吸监测平台" data-date="12-13 21:17" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-13 21:17</span>
          <span class="news-item-title">可用于睡眠呼吸暂停预筛查，中国科学院开发出柔性呼吸监测平台</span>
          <span class="news-value-point">💡 IT之家 12 月 13 日消息，据中国科学院官网，阻塞性睡眠呼吸暂停综合征是一种常见的睡眠呼吸障碍，若长期未得到有效识别和干预，可能增加心脑血…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/041/246.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 13 日消息，焕新极氪 009 光辉将于 12 月 17 日上市发布，预售价 89.9 万元起。官方现已公布敦煌限定版内饰细节，限定 99 席。据介绍，极氪 009 光辉敦煌限定版二排座椅中央扶手的精切璀璨旋钮，辅以黄铜为基底，采用手工玑镂工艺雕琢，拥有 20 微米雕刻公差标准。此外，敦煌限定版另提供鸣沙白内饰与细木镶嵌饰板，还配有九色宝石丝路苏绣饰板；和田玉饰件则含 1 枚和田玉旋钮与若干枚和田玉按键，皆源自同一块四公斤原石，苏州玉雕细琢近 400 小时。IT之家注意到，极氪 009 光辉于 2024 年 4 月 19 日发布，现款长宽高分别为 5217/2024/1812mm，轴距 3205mm，采用全栈 800 伏高压系统，CLTC 综合工况续航里程 702 公里，" data-title="极氪 009 光辉敦煌限定版内饰细节公布：手工玑镂工艺旋钮、鸣沙白内饰等" data-date="12-13 21:17" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-13 21:17</span>
          <span class="news-item-title">极氪 009 光辉敦煌限定版内饰细节公布：手工玑镂工艺旋钮、鸣沙白内饰等</span>
          <span class="news-value-point">💡 IT之家 12 月 13 日消息，焕新极氪 009 光辉将于 12 月 17 日上市发布，预售价 89.9 万元起</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/column/1054706/dune-iii-avengers-doomsday-blockbuster-opening-weekend" target="_blank" rel="noopener" data-cat="zonghe" data-summary="This is The Stepback, a weekly newsletter breaking down one essential story from the tech world. For more on the constantly changing world of entertainment, follow Andrew Webster. The Stepback arrives in our subscribers&#39; inboxes on Sunday at 8AM ET. Opt in for The Stepback here. How it started Barbenheimer was a special moment for […]" data-title="Dune vs. Avengers is a fight for the soul of blockbuster movies" data-date="12-13 21:00" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-13 21:00</span>
          <span class="news-item-title">Dune vs. Avengers is a fight for the soul of blockbuster movies</span>
          <span class="news-value-point">💡 This is The Stepback, a weekly newsletter breaking down one essential st…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-13/10747987.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网福州12月13日电 (叶艺琳)“你那边的歌我这边的腔，唱到最后都是家乡……”13日，初冬的福州细雨绵绵，三坊七巷沈葆桢故居的院落内却暖意融融、弦歌阵阵。" data-title="两岸音乐人聚首福州百年古厝共谱“海峡和鸣”" data-date="12-13 20:54" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-13 20:54</span>
          <span class="news-item-title">两岸音乐人聚首福州百年古厝共谱“海峡和鸣”</span>
          <span class="news-value-point">💡 中新网福州12月13日电 (叶艺琳)“你那边的歌我这边的腔，唱到最后都是家乡……”13日，初冬的福州细雨绵绵，三坊七巷沈葆桢故居的院落内却暖意融…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-13/10747985.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网益阳12月13日电 (付敬懿 陈浩军 罗中华)人心很暖，善意终有回响。在湖南益阳市桃江县浮邱山乡禁牌村，83岁的吴梅香时常会接到她牵挂着、帮扶过的学子打来的电话。他们在工作、学习之余，总不忘给这位“爱心奶奶”分享一下如今的幸福生活，有人恋爱了，有人找到了理想的工作，有人和她一样，用一份小小的善意去温暖他人......" data-title="湖南桃江“爱心奶奶”助学传暖 寒门学子有希望" data-date="12-13 20:53" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-13 20:53</span>
          <span class="news-item-title">湖南桃江“爱心奶奶”助学传暖 寒门学子有希望</span>
          <span class="news-value-point">💡 中新网益阳12月13日电 (付敬懿 陈浩军 罗中华)人心很暖，善意终有回响</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-13/10747979.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网珠海12月13日电 题：抬头看飞机，低头淘文创成第十六届中国航展“标准动作”" data-title="抬头看飞机，低头淘文创成第十六届中国航展“标准动作”" data-date="12-13 20:40" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-13 20:40</span>
          <span class="news-item-title">抬头看飞机，低头淘文创成第十六届中国航展“标准动作”</span>
          <span class="news-value-point">💡 中新网珠海12月13日电 题：抬头看飞机，低头淘文创成第十六届中国航展“标准动作”</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-13/10747982.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网韶关12月13日电 (记者 王坚)来自全国各地高校、科研机构、大中小学师生及自然保护地等近500名植物爱好者12日齐聚广东丹霞山，在丹霞山2026年野生植物辨认大赛上一较高下，探索植物宝藏，趣享丹山碧水。" data-title="全国近500名植物爱好者齐聚广东丹霞山比拼野生植物辨认" data-date="12-13 20:38" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-13 20:38</span>
          <span class="news-item-title">全国近500名植物爱好者齐聚广东丹霞山比拼野生植物辨认</span>
          <span class="news-value-point">💡 中新网韶关12月13日电 (记者 王坚)来自全国各地高校、科研机构、大中小学师生及自然保护地等近500名植物爱好者12日齐聚广东丹霞山，在丹霞山…</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-13 23:08（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
