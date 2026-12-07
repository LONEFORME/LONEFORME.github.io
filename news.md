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
      <span>2026-12-08 04:56 抓取更新</span>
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
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×15 · 天空体育×13</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.chinanews.com.cn/gn/2026/12-08/10744586.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月7日电 中国外交部发言人7日宣布：俄罗斯联邦安全会议秘书绍伊古于12月7日晚抵京，将出席中俄有关机制性会议。中共中央政治局委员、中央外办主任王毅将同绍伊古举行中俄第二十一轮战略安全磋商。中共中央政治局委员、中央政法委书记陈文清将在北京同绍伊古举行中俄执法安全合作机制第十一次会议。(完)" data-title="中俄将举行第二十一轮战略安全磋商、执法安全合作机制第十一次会议" data-date="12-08 00:20" data-source="中国新闻网">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
        <span class="hero-featured-date">🕒 12-08 00:20</span>
      </div>
      <h2 class="hero-featured-title">中俄将举行第二十一轮战略安全磋商、执法安全合作机制第十一次会议</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://techcrunch.com/2026/12/07/suno-wants-to-redefine-what-counts-as-ai-generated-music-with-new-label/" target="_blank" rel="noopener" data-cat="keji" data-summary="新标签并不表示在创作过程中没有使用或很少使用人工智能。" data-title="Suno wants to redefine what counts as AI-generated music with new label" data-date="12-08 04:00" data-source="TechCrunch">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
      </div>
      <p class="hero-sub-title">Suno 希望通过新标签重新定义什么是 AI 生成的音乐</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/football/news/12040/13621093/fa-cup-third-round-draw-man-utd-face-chelsea-liverpool-go-to-nottingham-forest-and-non-league-barrow-get-premier-league-opponents" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Manchester United have been drawn against Chelsea in the FA Cup third round." data-title="Man Utd face trip to Chelsea in FA Cup third round" data-date="12-08 03:10" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">Man Utd face trip to Chelsea in FA Cup third round</p>
    </a>
    <a class="hero-sub-card" href="https://www.theverge.com/gadgets/1051416/amazon-echo-time-smart-alarm-clock-deal-sale" target="_blank" rel="noopener" data-cat="zonghe" data-summary="亚马逊再次推出多款 Echo 智能音箱和显示屏的黑色星期五优惠，Echo Spot 智能闹钟、最新款 Echo Show 8 和其他支持 Alexa 的设备最高可享 59% 的折扣。其中最值得关注的折扣是" data-title="Amazon’s Echo Time is back down to its Black Friday price" data-date="12-08 04:22" data-source="The Verge">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-theverge">🌐 The Verge</span>
      </div>
      <p class="hero-sub-title">亚马逊Echo Time又回到了黑色星期五的价格</p>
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
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-08/10744586.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月7日电 中国外交部发言人7日宣布：俄罗斯联邦安全会议秘书绍伊古于12月7日晚抵京，将出席中俄有关机制性会议。中共中央政治局委员、中央外办主任王毅将同绍伊古举行中俄第二十一轮战略安全磋商。中共中央政治局委员、中央政法委书记陈文清将在北京同绍伊古举行中俄执法安全合作机制第十一次会议。(完)" data-title="中俄将举行第二十一轮战略安全磋商、执法安全合作机制第十一次会议" data-date="12-08 00:20" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-08 00:20</span>
          <span class="news-item-title">中俄将举行第二十一轮战略安全磋商、执法安全合作机制第十一次会议</span>
          <span class="news-value-point">💡 中新社北京12月7日电 中国外交部发言人7日宣布：俄罗斯联邦安全会议秘书绍伊古于12月7日晚抵京，将出席中俄有关机制性会议</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-08/10744585.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月7日电 中国外交部发言人7日宣布：中共中央政治局委员、中央外办主任王毅将在北京同俄罗斯联邦安全会议秘书绍伊古、蒙古国家安全委员会秘书宾巴扎尔格勒共同举行中俄蒙三国安全事务高级代表会晤。(完)" data-title="中俄蒙将举行三国安全事务高级代表会晤" data-date="12-08 00:20" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-08 00:20</span>
          <span class="news-item-title">中俄蒙将举行三国安全事务高级代表会晤</span>
          <span class="news-value-point">💡 中新社北京12月7日电 中国外交部发言人7日宣布：中共中央政治局委员、中央外办主任王毅将在北京同俄罗斯联邦安全会议秘书绍伊古、蒙古国家安全委员会…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-07/10744577.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="外交部发言人宣布：" data-title="中俄蒙将举行三国安全事务高级代表会晤" data-date="12-07 23:02" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-07 23:02</span>
          <span class="news-item-title">中俄蒙将举行三国安全事务高级代表会晤</span>
          <span class="news-value-point">💡 外交部发言人宣布：</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-07/10744576.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="外交部发言人宣布：" data-title="中俄将举行执法安全合作机制第十一次会议" data-date="12-07 23:01" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-07 23:01</span>
          <span class="news-item-title">中俄将举行执法安全合作机制第十一次会议</span>
          <span class="news-value-point">💡 外交部发言人宣布：</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-07/10744575.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="外交部发言人宣布：" data-title="中俄将举行第二十一轮战略安全磋商" data-date="12-07 23:00" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-07 23:00</span>
          <span class="news-item-title">中俄将举行第二十一轮战略安全磋商</span>
          <span class="news-value-point">💡 外交部发言人宣布：</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-07/10744574.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月7日电 12月7日，中共中央政治局委员、外交部长王毅在北京同德国外长瓦德富尔举行第九轮中德外交与安全战略对话。" data-title="中德举行第九轮外交与安全战略对话" data-date="12-07 22:58" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-07 22:58</span>
          <span class="news-item-title">中德举行第九轮外交与安全战略对话</span>
          <span class="news-value-point">💡 中新社北京12月7日电 12月7日，中共中央政治局委员、外交部长王毅在北京同德国外长瓦德富尔举行第九轮中德外交与安全战略对话</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-07/10744573.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社曼谷12月7日电 (王茜 李映民)泰国国家水资源办公室7日发布预警称，受泰国湾及泰国南部东北季风影响，12月8日至15日，曼谷及周边7个府部分沿河低洼地区可能面临涨潮及河水上涨风险，相关部门要加强监测并做好防洪准备。" data-title="泰国曼谷及周边7府发布涨潮洪水预警" data-date="12-07 22:56" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-07 22:56</span>
          <span class="news-item-title">泰国曼谷及周边7府发布涨潮洪水预警</span>
          <span class="news-value-point">💡 中新社曼谷12月7日电 (王茜 李映民)泰国国家水资源办公室7日发布预警称，受泰国湾及泰国南部东北季风影响，12月8日至15日，曼谷及周边7个府…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-07/10744572.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社福建沙县12月7日电 (雷朝良)第四届海峡两岸美食嘉年华活动7日晚在福建省三明市沙县区启动。" data-title="第四届海峡两岸美食嘉年华活动在福建沙县启动" data-date="12-07 22:37" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-07 22:37</span>
          <span class="news-item-title">第四届海峡两岸美食嘉年华活动在福建沙县启动</span>
          <span class="news-value-point">💡 中新社福建沙县12月7日电 (雷朝良)第四届海峡两岸美食嘉年华活动7日晚在福建省三明市沙县区启动</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-07/10744560.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京12月7日电 (记者 孙自法)国际科研出版机构施普林格·自然12月7日向媒体通报说，近日发布的《2026年开放数据状况报告：将进展转化为社群实践》认为，个人选择及工作环境均影响数据共享。" data-title="2026年开放数据状况报告：个人选择及工作环境均影响数据共享" data-date="12-07 22:32" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-07 22:32</span>
          <span class="news-item-title">2026年开放数据状况报告：个人选择及工作环境均影响数据共享</span>
          <span class="news-value-point">💡 中新网北京12月7日电 (记者 孙自法)国际科研出版机构施普林格·自然12月7日向媒体通报说，近日发布的《2026年开放数据状况报告：将进展转化…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-07/10744515.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月7日电 摩加迪沙消息：索马里南部城市拜多阿(Baidoa)当地居民和部落长老7日透露，当地时间12月6日，该地区爆发激烈武装冲突，交战双方为索马里联邦政府军队与效忠于前地方领导人的民兵武装。目前，此次冲突已造成至少40人死亡。" data-title="索马里南部城市拜多阿发生战斗 至少40人死亡" data-date="12-07 21:26" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-07 21:26</span>
          <span class="news-item-title">索马里南部城市拜多阿发生战斗 至少40人死亡</span>
          <span class="news-value-point">💡 中新社北京12月7日电 摩加迪沙消息：索马里南部城市拜多阿(Baidoa)当地居民和部落长老7日透露，当地时间12月6日，该地区爆发激烈武装冲突…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-07/10744485.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网悉尼12月7日电 由澳中商业峰会主办的第十五届悉尼华商年度晚宴6日晚在澳大利亚悉尼举行。澳大利亚政界、工商界、侨界等领域代表约200人出席。" data-title="第十五届悉尼华商年度晚宴在悉尼举行" data-date="12-07 21:26" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-07 21:26</span>
          <span class="news-item-title">第十五届悉尼华商年度晚宴在悉尼举行</span>
          <span class="news-value-point">💡 中新网悉尼12月7日电 由澳中商业峰会主办的第十五届悉尼华商年度晚宴6日晚在澳大利亚悉尼举行</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-07/10744470.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网悉尼12月7日电 “声临其境：苏州评弹雅韵与生态智慧”跨文化展近日在澳大利亚悉尼举行。" data-title="“声临其境：苏州评弹雅韵与生态智慧”跨文化展在悉尼举行" data-date="12-07 21:25" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-07 21:25</span>
          <span class="news-item-title">“声临其境：苏州评弹雅韵与生态智慧”跨文化展在悉尼举行</span>
          <span class="news-value-point">💡 中新网悉尼12月7日电 “声临其境：苏州评弹雅韵与生态智慧”跨文化展近日在澳大利亚悉尼举行</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-07/10744444.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网伦敦12月7日电 (记者 欧阳开宇)英国大型抵押贷款机构劳埃德银行7日发布数据称，英国11月房价环比小幅上涨0.2%，是今年6月以来首次出现月度上涨；但同比仍下跌0.7%。" data-title="机构调查称英国房价11月环比回升" data-date="12-07 21:24" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-07 21:24</span>
          <span class="news-item-title">机构调查称英国房价11月环比回升</span>
          <span class="news-value-point">💡 中新网伦敦12月7日电 (记者 欧阳开宇)英国大型抵押贷款机构劳埃德银行7日发布数据称，英国11月房价环比小幅上涨0.2%，是今年6月以来首次出…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/07/us/politics/beshear-pritzker-clash-2028-presidential-race-democrats.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="Two potential candidates clashed at a meeting of Democratic governors, underscoring their intensifying rivalry and contrasting political views." data-title="Beshear and Pritzker Ignite a Feud, as 2028 Presidential Fights Begin" data-date="12-07 18:02" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-07 18:02</span>
          <span class="news-item-title">Beshear and Pritzker Ignite a Feud, as 2028 Presidential Fights Begin</span>
          <span class="news-value-point">💡 Two potential candidates clashed at a meeting of Democratic governors, u…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/06/us/politics/trump-tiktok-settlement-dc-makeover.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="政府将被告为和解联邦诉讼而支付的款项（包括来自TikTok的3亿美元）投入到总统在首都的宠爱项目。" data-title="Trump Administration Used $300 Million TikTok Settlement to Fund D.C. Makeover" data-date="12-07 16:24" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-07 16:24</span>
          <span class="news-item-title">特朗普政府动用与TikTok和解所得的3亿美元资金用于华盛顿特区的改造项目</span>
          <span class="news-item-title-en">Trump Administration Used $300 Million TikTok Settlement to Fund D.C. Makeover</span>
          <span class="news-value-point">💡 政府将被告为和解联邦诉讼而支付的款项（包括来自TikTok的3亿美元）投入到总统在首都的宠爱项目</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://techcrunch.com/2026/12/07/suno-wants-to-redefine-what-counts-as-ai-generated-music-with-new-label/" target="_blank" rel="noopener" data-cat="keji" data-summary="新标签并不表示在创作过程中没有使用或很少使用人工智能。" data-title="Suno wants to redefine what counts as AI-generated music with new label" data-date="12-08 04:00" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-08 04:00</span>
          <span class="news-item-title">Suno 希望通过新标签重新定义什么是 AI 生成的音乐</span>
          <span class="news-item-title-en">Suno wants to redefine what counts as AI-generated music with new label</span>
          <span class="news-value-point">💡 新标签并不表示在创作过程中没有使用或很少使用人工智能</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/ai-artificial-intelligence/1051371/nvidia-microsoft-openai-ai-agents-connect" target="_blank" rel="noopener" data-cat="keji" data-summary="正如彭博社此前报道的那样，OpenAI、英伟达、微软和Notion正在支持一项旨在跨平台连接AI代理的新举措。在周一的公告中，这些公司承诺采用新的和现有的“互操作内容”。" data-title="Nvidia, Microsoft, and OpenAI team up to connect AI agents" data-date="12-08 02:26" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-08 02:26</span>
          <span class="news-item-title">Nvidia、微软和OpenAI联手打造AI代理连接</span>
          <span class="news-item-title-en">Nvidia, Microsoft, and OpenAI team up to connect AI agents</span>
          <span class="news-value-point">💡 正如彭博社此前报道的那样，OpenAI、英伟达、微软和Notion正在支持一项旨在跨平台连接AI代理的新举措</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/05/us/politics/trump-fact-check-ai.html" target="_blank" rel="noopener" data-cat="keji" data-summary="The president has overstated the United States’ lead on artificial intelligence globally and enthusiasm for data centers at home." data-title="Fact-Checking Trump’s Statements on Nvidia’s Chips, A.I. and Data Centers" data-date="12-08 02:17" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-08 02:17</span>
          <span class="news-item-title">Fact-Checking Trump’s Statements on Nvidia’s Chips, A.I. and Data Centers</span>
          <span class="news-value-point">💡 The president has overstated the United States’ lead on artificial intel…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/07/technology/nvidia-chips-wall-street-china-southeast-asia.html" target="_blank" rel="noopener" data-cat="keji" data-summary="Dozens of data center projects in Southeast Asia have deep ties to China, including many backed by billions in American investment, a Times analysis found." data-title="How China Exploited a Loophole to Access Nvidia Chips and American Money" data-date="12-08 02:07" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-08 02:07</span>
          <span class="news-item-title">How China Exploited a Loophole to Access Nvidia Chips and American Money</span>
          <span class="news-value-point">💡 Dozens of data center projects in Southeast Asia have deep ties to China…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/038/307.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 8 日消息，MiniMax 正式开源 MiniMax M4 依赖的高性能加速基础组件 MFlashKV，可以实现加速器直接发起的远端 NVMe SSD 中 KVBlock 异步读写能力。据介绍，稀疏注意力机制是目前大模型常见的加速方式，它让 KVCache 有了冷热之分，而 MFlashKV 作为完整的生产级解决方案，在 PD 分离架构的基础上实现了 Decoding 侧基于 SSD 的动态 KV 加载，既增大了总 KV 缓存容量，也大幅减少了每个请求的平均 HBM 占用量。在高并发的 Agentic 对话场景中，通过更大的运行时请求容量上限，将 Decoding 节点的输出 Token 吞吐上限推至更高。MiniMax 开源 MFlashKV 方案中为长上下文推理开发的" data-title="MiniMax 开源 MFlashKV：用国产 SSD 将 KV Cache 成本降低约 99%，已适配华为升腾 950DT" data-date="12-08 00:28" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-08 00:28</span>
          <span class="news-item-title">MiniMax 开源 MFlashKV：用国产 SSD 将 KV Cache 成本降低约 99%，已适配华为升腾 950DT</span>
          <span class="news-value-point">💡 IT之家 12 月 8 日消息，MiniMax 正式开源 MiniMax M4 依赖的高性能加速基础组件 MFlashKV，可以实现加速器直接发…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/dram/micron-taiwan-union-leaders-launch-indefinite-hunger-strike-targeting-taoyuan-city-hall-city-hasnt-recognized-new-cross-site-union-despite-profit-share-agreement-with-workers" target="_blank" rel="noopener" data-cat="keji" data-summary="由于台湾缺乏一个全国性的统一工会，美光台湾的工会领导人定于周一开始在桃园市政府外进行绝食抗议。" data-title="Micron Taiwan union leaders launch indefinite hunger strike targeting Taoyuan City Hall" data-date="12-07 23:58" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-07 23:58</span>
          <span class="news-item-title">美光台湾工会领导人针对桃园市政府发起无限期绝食抗议</span>
          <span class="news-item-title-en">Micron Taiwan union leaders launch indefinite hunger strike targeting Taoyuan City Hall</span>
          <span class="news-value-point">💡 由于台湾缺乏一个全国性的统一工会，美光台湾的工会领导人定于周一开始在桃园市政府外进行绝食抗议</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/07/openai-moves-to-dismiss-school-shooting-lawsuits-after-judge-rejects-bid-to-seal-chatgpt-conversations/" target="_blank" rel="noopener" data-cat="keji" data-summary="OpenAI 寻求驳回坦布勒岭校园枪击案的诉讼，在联邦法官驳回其要求对 ChatGPT 对话摘录予以保密的请求数天后，否认其应承担法律责任。" data-title="OpenAI seeks to dismiss school shooting lawsuits as judge rejects bid to seal ChatGPT conversations" data-date="12-07 23:47" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-07 23:47</span>
          <span class="news-item-title">OpenAI寻求驳回校园枪击案诉讼，法官驳回了对ChatGPT对话进行封存的请求</span>
          <span class="news-item-title-en">OpenAI seeks to dismiss school shooting lawsuits as judge rejects bid to seal ChatGPT conversations</span>
          <span class="news-value-point">💡 OpenAI 寻求驳回坦布勒岭校园枪击案的诉讼，在联邦法官驳回其要求对 ChatGPT 对话摘录予以保密的请求数天后，否认其应承担法律责任</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/07/business/economy/jensen-huang-nvidia-taxes.html" target="_blank" rel="noopener" data-cat="keji" data-summary="Nvidia’s chief executive has sheltered shares worth tens of billions of dollars in vehicles designed to avoid estate taxes." data-title="How Jensen Huang Avoids Paying Taxes on Billions Worth of Nvidia Shares" data-date="12-07 23:18" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-07 23:18</span>
          <span class="news-item-title">How Jensen Huang Avoids Paying Taxes on Billions Worth of Nvidia Shares</span>
          <span class="news-value-point">💡 Nvidia’s chief executive has sheltered shares worth tens of billions of …</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/huaweis-ascend-950dt-reportedly-matches-nvidia-gb300-decode-speeds-on-minimax-m4-new-chinese-ai-model-offloads-kv-cache-to-ssds-to-overcome-hbm-limits" target="_blank" rel="noopener" data-cat="keji" data-summary="MiniMax表示，其在华为Ascend 950DT上的M4模型与英伟达GB300上的竞争对手模型相当，每颗芯片的吞吐量为每秒1,589个token。" data-title="MiniMax says its M4 model on Huawei’s Ascend 950DT matches rivals on Nvidia’s GB300 in tokens per chip" data-date="12-07 23:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-07 23:00</span>
          <span class="news-item-title">MiniMax 表示，其在华为 Ascend 950DT 上的 M4 模型在每颗芯片的 token 数上与英伟达 GB300 上的竞争对手不相上下。</span>
          <span class="news-item-title-en">MiniMax says its M4 model on Huawei’s Ascend 950DT matches rivals on Nvidia’s GB300 in tokens per chip</span>
          <span class="news-value-point">💡 MiniMax表示，其在华为Ascend 950DT上的M4模型与英伟达GB300上的竞争对手模型相当，每颗芯片的吞吐量为每秒1,589个tok…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-07/10744545.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="中新网雅加达12月7日电 (记者 李志全)12月7日，中国教育科技平台“AI Chinese”与印度尼西亚中爪哇省马格朗县穆罕默迪亚古农普林初中举行国际中文教学合作备忘录签约仪式，推动人工智能辅助中文教学试点进入新的合作阶段。" data-title="中印尼携手探索人工智能赋能国际中文教育" data-date="12-07 21:58" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-07 21:58</span>
          <span class="news-item-title">中印尼携手探索人工智能赋能国际中文教育</span>
          <span class="news-value-point">💡 中新网雅加达12月7日电 (记者 李志全)12月7日，中国教育科技平台“AI Chinese”与印度尼西亚中爪哇省马格朗县穆罕默迪亚古农普林初中…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-07/10744498.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="中新网北京12月7日电 (记者 孙自法)人工智能(AI)能否理解人类喜怒哀乐？中国科学院自动化研究所12月7日发布消息说，该所神经计算与脑机交互团队与合作者最新研究揭示，多模态大语言模型无需任何情绪标签作监督，仅凭大规模相似性判断，就能自发形成一张类人“情绪地图”。" data-title="AI能否理解喜怒哀乐？中国团队揭示大模型自发形成类人“情绪地图”" data-date="12-07 21:06" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-07 21:06</span>
          <span class="news-item-title">AI能否理解喜怒哀乐？中国团队揭示大模型自发形成类人“情绪地图”</span>
          <span class="news-value-point">💡 中新网北京12月7日电 (记者 孙自法)人工智能(AI)能否理解人类喜怒哀乐</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/semiconductors/chinas-draft-export-rule-threatens-samsung-and-sk-hynixs-reported-patent-licensing-deals-with-countrys-premier-flash-fab-exporting-3d-nand-wafer-bonding-tech-would-need-beijings-approval" target="_blank" rel="noopener" data-cat="keji" data-summary="中国的规则草案将要求获得3D NAND键合技术的出口许可证，这可能会威胁到长江存储的专利交易（据报道）。" data-title="China’s draft export rule threatens Samsung and SK hynix’s reported patent licensing deals with country&#39;s premier flash fab" data-date="12-07 21:02" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-07 21:02</span>
          <span class="news-item-title">中国出口规则草案对三星和SK海力士据报道与该国顶级闪存晶圆厂达成的专利许可协议构成威胁</span>
          <span class="news-item-title-en">China’s draft export rule threatens Samsung and SK hynix’s reported patent licensing deals with country's premier flash fab</span>
          <span class="news-value-point">💡 中国的规则草案将要求获得3D NAND键合技术的出口许可证，这可能会威胁到长江存储的专利交易（据报道）</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/515845.html" target="_blank" rel="noopener" data-cat="keji" data-summary="蚂蚁数科旗下蚂蚁链宣布开源其自主研发的零知识证明虚拟机zkDTVM" data-title="一张显卡即可实现实时证明，蚂蚁链开源零知识证明虚拟机" data-date="12-07 17:22" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-07 17:22</span>
          <span class="news-item-title">一张显卡即可实现实时证明，蚂蚁链开源零知识证明虚拟机</span>
          <span class="news-value-point">💡 蚂蚁数科旗下蚂蚁链宣布开源其自主研发的零知识证明虚拟机zkDTVM</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/515814.html" target="_blank" rel="noopener" data-cat="keji" data-summary="评测已经从研发流程末端的一道工序，变成与算力、模型并列的第三种产能" data-title="评测，正在成为端侧AI的“最后一公里”" data-date="12-07 16:03" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-07 16:03</span>
          <span class="news-item-title">评测，正在成为端侧AI的“最后一公里”</span>
          <span class="news-value-point">💡 评测已经从研发流程末端的一道工序，变成与算力、模型并列的第三种产能</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/515803.html" target="_blank" rel="noopener" data-cat="keji" data-summary="算力基础设施发展迎来基于RSI的第三次跃迁" data-title="无问芯穹亮相2026腾冲科学家论坛：算力基础设施的下一站是自进化" data-date="12-07 15:47" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-07 15:47</span>
          <span class="news-item-title">无问芯穹亮相2026腾冲科学家论坛：算力基础设施的下一站是自进化</span>
          <span class="news-value-point">💡 算力基础设施发展迎来基于RSI的第三次跃迁</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13621093/fa-cup-third-round-draw-man-utd-face-chelsea-liverpool-go-to-nottingham-forest-and-non-league-barrow-get-premier-league-opponents" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Manchester United have been drawn against Chelsea in the FA Cup third round." data-title="Man Utd face trip to Chelsea in FA Cup third round" data-date="12-08 03:10" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-08 03:10</span>
          <span class="news-item-title">Man Utd face trip to Chelsea in FA Cup third round</span>
          <span class="news-value-point">💡 Manchester United have been drawn against Chelsea in the FA Cup third ro…</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/ckvg241m46y5o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="The independent commission&#39;s report into Manchester City&#39;s financial breaches stretched over 958 pages - and hidden within it are some startling details." data-title="The unexpected and surprising details in the 958-page Man City document" data-date="12-08 02:37" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-08 02:37</span>
          <span class="news-item-title">The unexpected and surprising details in the 958-page Man City document</span>
          <span class="news-value-point">💡 The independent commission's report into Manchester City's financial bre…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13593363/man-city-charges-latest-live-updates-appeal-news-and-reaction-after-guilty-verdict-from-independent-commission" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Man City charges latest: Football regulator investigating club executives" data-title="Man City charges latest: Football regulator investigating club executives" data-date="12-08 01:42" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-08 01:42</span>
          <span class="news-item-title">Man City charges latest: Football regulator investigating club executives</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025492/man-utd-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Man Utd latest: Protocols followed after kick-off delay, document shows" data-title="Man Utd latest: Protocols followed after kick-off delay, document shows" data-date="12-08 00:48" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-08 00:48</span>
          <span class="news-item-title">Man Utd latest: Protocols followed after kick-off delay, document shows</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13279303/everton-transfers-latest-news-rumours-and-gossip-live-updates-goals-and-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Everton latest: Pickford fined £86k for driving offence" data-title="Everton latest: Pickford fined £86k for driving offence" data-date="12-08 00:16" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-08 00:16</span>
          <span class="news-item-title">Everton latest: Pickford fined £86k for driving offence</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cw5y1vjy4r52o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Manchester United believe the Premier League&#39;s refusal to allow them more time to warm-up before the delayed clash with Coventry was to blame for the muscle injury suffered by Leny Yoro." data-title="Pochettino criticises Premier League over Yoro injury" data-date="12-07 23:56" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-07 23:56</span>
          <span class="news-item-title">Pochettino criticises Premier League over Yoro injury</span>
          <span class="news-value-point">💡 Manchester United believe the Premier League's refusal to allow them mor…</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c39w9qx4ydpzo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Manchester City manager Enzo Maresca says he &quot;did not speak&quot; to the club about its financial charges when he replaced Pep Guardiola and &quot;fully trusts&quot; those in charge." data-title="Maresca &#39;did not speak&#39; about Man City charges when joining" data-date="12-07 23:07" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-07 23:07</span>
          <span class="news-item-title">Maresca 'did not speak' about Man City charges when joining</span>
          <span class="news-value-point">💡 Manchester City manager Enzo Maresca says he "did not speak" to the club…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13621218/man-city-charges-enzo-maresca-denies-knowledge-of-draft-guilty-verdict-in-july-after-premier-league-publish-written-reasons" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Enzo Maresca says he was not aware of the independent commission&#39;s draft guilty verdict sent to Manchester City on July 20 - weeks after he was named as the club&#39;s new manager." data-title="Maresca denies knowledge of Man City&#39;s draft guilty verdict in July" data-date="12-07 23:05" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-07 23:05</span>
          <span class="news-item-title">Maresca denies knowledge of Man City's draft guilty verdict in July</span>
          <span class="news-value-point">💡 Enzo Maresca says he was not aware of the independent commission's draft…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13621219/man-utd-boss-mauricio-pochettino-believes-premier-league-handling-of-coventry-delay-to-blame-for-leny-yoro-muscular-injury" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Mauricio Pochettino has accused the Premier League of treating players like &quot;robots&quot; after Manchester United defender Leny Yoro blamed a shortened warm-up for the first muscle injury of his career." data-title="Pochettino &#39;disappointed with Premier League&#39; over Yoro injury" data-date="12-07 22:15" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-07 22:15</span>
          <span class="news-item-title">Pochettino 'disappointed with Premier League' over Yoro injury</span>
          <span class="news-value-point">💡 Mauricio Pochettino has accused the Premier League of treating players l…</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c6pv9x1yzwlzo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="BBC Sport looks at the nine Manchester City officials who the independent commission found played a central role in the club&#39;s financial breaches." data-title="Who are the Man City officials in &#39;sham&#39; funding &#39;circle of trust&#39;?" data-date="12-07 21:57" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-07 21:57</span>
          <span class="news-item-title">Who are the Man City officials in 'sham' funding 'circle of trust'?</span>
          <span class="news-value-point">💡 BBC Sport looks at the nine Manchester City officials who the independen…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025499/man-city-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Man City latest: Maresca &#39;trusts&#39; ownership despite judgement" data-title="Man City latest: Maresca &#39;trusts&#39; ownership despite judgement" data-date="12-07 21:15" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-07 21:15</span>
          <span class="news-item-title">Man City latest: Maresca 'trusts' ownership despite judgement</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13576553/ref-watch-premier-league-weekend-reaction-live-dermot-gallagher-assesses-the-big-refereeing-decisions" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Ref Watch: Barcola red, Tyne-Wear incidents and Mykolenko &#39;leg-breaker&#39; analysed" data-title="Ref Watch: Barcola red, Tyne-Wear incidents and Mykolenko &#39;leg-breaker&#39; analysed" data-date="12-07 20:12" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-07 20:12</span>
          <span class="news-item-title">Ref Watch: Barcola red, Tyne-Wear incidents and Mykolenko 'leg-breaker' analysed</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cmy0e1yrx3n5o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="A consortium including Amazon founder Jeff Bezos and Facebook co-founder Eduardo Saverin wins approval from regulators to buy a stake in Liverpool." data-title="Bezos consortium wins approval to buy Liverpool stake" data-date="12-07 19:09" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-07 19:09</span>
          <span class="news-item-title">Bezos consortium wins approval to buy Liverpool stake</span>
          <span class="news-value-point">💡 A consortium including Amazon founder Jeff Bezos and Facebook co-founder…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13621118/man-utd-protests-paul-merson-says-he-cannot-believe-frank-lampard-and-coventry-played-at-old-trafford-after-delays" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="In his latest Sky Sports column, Paul Merson dissects the dramatic Saturday at Manchester United, who beat Coventry after their fans tried to stop them turning up to Old Trafford." data-title="Merson: I can&#39;t believe Coventry played the game at Man Utd" data-date="12-07 18:37" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-07 18:37</span>
          <span class="news-item-title">Merson: I can't believe Coventry played the game at Man Utd</span>
          <span class="news-value-point">💡 In his latest Sky Sports column, Paul Merson dissects the dramatic Satur…</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c9n70jpnvkyvo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="《今日焦点赛》的评论员丹尼·墨菲解释了为什么托特纳姆热刺在周日与阿森纳的平局中表现如此鼓舞人心，让球员和球迷都感到振奋。" data-title="&#39;We know what they&#39;re capable of now&#39; - can Spurs push for Champions League?" data-date="12-07 07:27" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-07 07:27</span>
          <span class="news-item-title">“我们现在知道他们的实力了”——热刺能冲击欧冠吗？</span>
          <span class="news-item-title-en">'We know what they're capable of now' - can Spurs push for Champions League?</span>
          <span class="news-value-point">💡 《今日焦点赛》的评论员丹尼·墨菲解释了为什么托特纳姆热刺在周日与阿森纳的平局中表现如此鼓舞人心，让球员和球迷都感到振奋</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.theverge.com/gadgets/1051416/amazon-echo-time-smart-alarm-clock-deal-sale" target="_blank" rel="noopener" data-cat="zonghe" data-summary="亚马逊再次推出多款 Echo 智能音箱和显示屏的黑色星期五优惠，Echo Spot 智能闹钟、最新款 Echo Show 8 和其他支持 Alexa 的设备最高可享 59% 的折扣。其中最值得关注的折扣是" data-title="Amazon’s Echo Time is back down to its Black Friday price" data-date="12-08 04:22" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-08 04:22</span>
          <span class="news-item-title">亚马逊Echo Time又回到了黑色星期五的价格</span>
          <span class="news-item-title-en">Amazon’s Echo Time is back down to its Black Friday price</span>
          <span class="news-value-point">💡 亚马逊再次推出多款 Echo 智能音箱和显示屏的黑色星期五优惠，Echo Spot 智能闹钟、最新款 Echo Show 8 和其他支持 Ale…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/tech/1051506/amazon-kindle-author-notes-commentaries" target="_blank" rel="noopener" data-cat="zonghe" data-summary="亚马逊全新推出的“作者注释”功能会在您的Kindle图书中显示作者的评论，例如他们最喜爱的名言或某个场景的灵感来源。已经包含作者注释的几本书包括科琳·胡佛的《真相》、亚历克斯·迈克尔迪斯的《沉默的病人》。" data-title="Kindle books are getting author commentaries" data-date="12-08 03:58" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-08 03:58</span>
          <span class="news-item-title">Kindle 图书将提供作者评论</span>
          <span class="news-item-title-en">Kindle books are getting author commentaries</span>
          <span class="news-value-point">💡 亚马逊全新推出的“作者注释”功能会在您的Kindle图书中显示作者的评论，例如他们最喜爱的名言或某个场景的灵感来源</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/games/1051347/analogue-dac-retro-gaming-hdmi-to-rgb-bnc-component-composite-s-video" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Analogue通常以将老式视频游戏带入现代而闻名，为您提供出色的HDMI信号，让您在4K OLED电视上畅玩任天堂64等游戏。但它还有一款鲜为人知的产品，其工作原理正好相反：Analo" data-title="Analogue’s gorgeous DAC finally puts Game Boy on your CRT" data-date="12-08 02:27" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-08 02:27</span>
          <span class="news-item-title">Analogue的靓丽DAC终于让Game Boy在CRT上运行</span>
          <span class="news-item-title-en">Analogue’s gorgeous DAC finally puts Game Boy on your CRT</span>
          <span class="news-value-point">💡 Analogue通常以将老式视频游戏带入现代而闻名，为您提供出色的HDMI信号，让您在4K OLED电视上畅玩任天堂64等游戏</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/038/312.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="【点此直达升级教程】 IT之家 12 月 8 日消息，苹果今日向 Apple Watch 用户推送了 watchOS 27.3 RC 更新（内部版本号：24S309），本次更新距离上次发布 Beta/RC 间隔 7 天。 如何升级 iOS / iPadOS / watchOS / macOS 开发版和公测版？• 公开测试版：需注册 Apple Beta 版软件计划，之后通过【设置】【通用】【软件更新】【Beta 版更新】来升级；• 开发预览版：需登录注册苹果开发者计划，之后通过【设置】【通用】【软件更新】来升级。附苹果 iOS 历史固件下载大全：《苹果 iOS / iPadOS / macOS 固件下载 / 更新日志大全》 本文由机器人发布，IT之家稍后将为大家带来具体更新内容。 附 wat" data-title="苹果 watchOS 27.3 RC 发布" data-date="12-08 02:25" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-08 02:25</span>
          <span class="news-item-title">苹果 watchOS 27.3 RC 发布</span>
          <span class="news-value-point">💡 【点此直达升级教程】 IT之家 12 月 8 日消息，苹果今日向 Apple Watch 用户推送了 watchOS 27.3 RC 更新（内部…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/038/311.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 8 日消息，苹果今日向 Vision Pro 用户推送了 visionOS 27.3 RC 更新（内部版本号：24N310），本次更新距离上次发布 Beta/RC 间隔 7 天。 需要注意的是，因苹果各区域节点服务器配置缓存问题，可能有些地方探测到升级更新的时间略有延迟，一般半小时内，不会太久。 本文由机器人发布，IT之家稍后将为大家带来具体更新内容。 附 visionOS 27 发布历史： 2026-12-01：visionOS 27.3 Beta 3 (24N5307a) 2026-11-17：visionOS 27.3 Beta 2 (24N5298d) 2026-11-10：visionOS 27.2.1 (24N124) 2026-10-27：visionOS" data-title="苹果 visionOS 27.3 RC 发布" data-date="12-08 02:25" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-08 02:25</span>
          <span class="news-item-title">苹果 visionOS 27.3 RC 发布</span>
          <span class="news-value-point">💡 IT之家 12 月 8 日消息，苹果今日向 Vision Pro 用户推送了 visionOS 27.3 RC 更新（内部版本号：24N310）…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/038/310.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 8 日消息，苹果今日向 Mac 电脑用户推送了 macOS 27.3 RC 更新（内部版本号：26C60），本次更新距离上次发布 Beta/RC 间隔 7 天。 如何升级 iOS / iPadOS / watchOS / macOS 开发版和公测版？• 公开测试版：需注册 Apple Beta 版软件计划，之后通过【设置】【通用】【软件更新】【Beta 版更新】来升级；• 开发预览版：需登录注册苹果开发者计划，之后通过【设置】【通用】【软件更新】来升级。附苹果 iOS 历史固件下载大全：《苹果 iOS / iPadOS / macOS 固件下载 / 更新日志大全》 本文由机器人发布，IT之家稍后将为大家带来具体更新内容。 附 macOS 27 发布历史： 2026-12-" data-title="苹果 macOS 27.3 RC 发布" data-date="12-08 02:25" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-08 02:25</span>
          <span class="news-item-title">苹果 macOS 27.3 RC 发布</span>
          <span class="news-value-point">💡 IT之家 12 月 8 日消息，苹果今日向 Mac 电脑用户推送了 macOS 27.3 RC 更新（内部版本号：26C60），本次更新距离上次…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/038/309.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="【点此直达升级教程】 IT之家 12 月 8 日消息，苹果今日向 iPhone 和 iPad 用户推送了 iOS/iPadOS 27.3 RC 更新（内部版本号：24C65），本次更新距离上次发布 Beta/RC 间隔 7 天。 如何升级 iOS / iPadOS / watchOS / macOS 开发版和公测版？• 公开测试版：需注册 Apple Beta 版软件计划，之后通过【设置】【通用】【软件更新】【Beta 版更新】来升级；• 开发预览版：需登录注册苹果开发者计划，之后通过【设置】【通用】【软件更新】来升级。附苹果 iOS 历史固件下载大全：《苹果 iOS / iPadOS / macOS 固件下载 / 更新日志大全》 本文由机器人发布，IT之家稍后将为大家带来具体更新内容。 附" data-title="苹果 iOS/iPadOS 27.3 RC 发布" data-date="12-08 02:25" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-08 02:25</span>
          <span class="news-item-title">苹果 iOS/iPadOS 27.3 RC 发布</span>
          <span class="news-value-point">💡 【点此直达升级教程】 IT之家 12 月 8 日消息，苹果今日向 iPhone 和 iPad 用户推送了 iOS/iPadOS 27.3 RC …</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/07/us/politics/elizabeth-warren-banking-committee-trump-huang.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="The Democrat from Massachusetts is poised to lead the powerful Senate Banking Committee and dig into the risks of A.I. and the Trump administration’s rollback of regulations." data-title="Elizabeth Warren Is Back and Ready to Take On Trump and Corporate America" data-date="12-08 02:24" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-08 02:24</span>
          <span class="news-item-title">Elizabeth Warren Is Back and Ready to Take On Trump and Corporate America</span>
          <span class="news-value-point">💡 The Democrat from Massachusetts is poised to lead the powerful Senate Ba…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/038/308.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 8 日消息，苹果今日向 iPad 用户推送了 iPadOS 26.7.4 更新，本次更新距离上次发布正式版间隔 28 天。 需要注意的是，因苹果各区域节点服务器配置缓存问题，可能有些地方探测到升级更新的时间略有延迟，一般半小时内，不会太久。 本文由机器人发布，IT之家稍后将为大家带来具体更新内容。 附 iOS/iPadOS 26 发布历史： 2026-11-10：iPadOS 26.7.3 (23H131) 2026-10-27：iPadOS 26.7.2 (23H128) 2026-09-29：iPadOS 26.7.1 (23H30) 2026-09-10：iPadOS 26.7 (23H24) 2026-09-09：iOS 26.6.2 (23G90) 2026-0" data-title="苹果 iPadOS 26.7.4 正式版发布" data-date="12-08 02:24" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-08 02:24</span>
          <span class="news-item-title">苹果 iPadOS 26.7.4 正式版发布</span>
          <span class="news-value-point">💡 IT之家 12 月 8 日消息，苹果今日向 iPad 用户推送了 iPadOS 26.7.4 更新，本次更新距离上次发布正式版间隔 28 天</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/golf/news/12040/13621233/where-will-tiger-woods-play-in-2027-how-pga-tour-return-and-pga-tour-champions-debut-could-follow-after-fresh-comeback" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Tiger Woods was left ‘pleasantly surprised’ by his competitive comeback at the Hero World Challenge, raising hopes of the former world No 1 playing more frequently in 2027." data-title="What&#39;s next for Tiger? How Woods&#39; comeback could set up big 2027" data-date="12-08 02:00" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-08 02:00</span>
          <span class="news-item-title">What's next for Tiger? How Woods' comeback could set up big 2027</span>
          <span class="news-value-point">💡 Tiger Woods was left ‘pleasantly surprised’ by his competitive comeback …</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/news/1051349/xbox-account-google-apple-support-sign-in" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Xbox is making it easier to create a profile without having to register and use a Microsoft account. Starting this week, a new option to use an existing Apple or Google account is being enabled, letting you create and sign in to an Xbox profile without having to create or use a Microsoft account. &quot;Eligible […]" data-title="Xbox now lets you sign in with a Google or Apple account" data-date="12-08 01:57" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-08 01:57</span>
          <span class="news-item-title">Xbox 现在允许您使用 Google 或 Apple 账户登录</span>
          <span class="news-item-title-en">Xbox now lets you sign in with a Google or Apple account</span>
          <span class="news-value-point">💡 Xbox is making it easier to create a profile without having to register …</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/nfl/news/12040/13621291/los-angeles-chargers-fire-offensive-coordinator-mike-mcdaniel-after-woeful-1-11-start-to-2026-season" target="_blank" rel="noopener" data-cat="zonghe" data-summary="The Los Angeles Chargers have fired offensive coordinator Mike McDaniel after their woeful 1-11 start to the 2026 season, the team announced on Monday." data-title="Chargers fire McDaniel as offensive coordinator after woeful 1" data-date="12-08 01:55" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-08 01:55</span>
          <span class="news-item-title">Chargers fire McDaniel as offensive coordinator after woeful 1</span>
          <span class="news-value-point">💡 The Los Angeles Chargers have fired offensive coordinator Mike McDaniel …</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/f1/news/12040/13516662/f1-team-mate-2026-head-to-head-qualifying-race-sprint-latest-scores-results-from-formula-1-season" target="_blank" rel="noopener" data-cat="zonghe" data-summary="The 2026 Formula 1 head-to-heads with all of the final Qualifying, Sprint and Grand Prix scores from each of the 11 teams." data-title="Final F1 2026 team-mate head-to-heads scores" data-date="12-08 01:47" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-08 01:47</span>
          <span class="news-item-title">Final F1 2026 team-mate head-to-heads scores</span>
          <span class="news-value-point">💡 The 2026 Formula 1 head-to-heads with all of the final Qualifying, Sprin…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/darts/news/12040/13621150/world-darts-championship-could-beau-greaves-shock-james-wade-in-blockbuster-opener-at-alexandra-palace" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Laura Turner is backing Beau Greaves to shock four-time semi-finalist James Wade in their blockbuster World Darts Championship opener at Alexandra Palace." data-title="&#39;She needs her A-game&#39; - Could Greaves shock Wade in Worlds opener?" data-date="12-08 01:30" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-08 01:30</span>
          <span class="news-item-title">'She needs her A-game' - Could Greaves shock Wade in Worlds opener?</span>
          <span class="news-value-point">💡 Laura Turner is backing Beau Greaves to shock four-time semi-finalist Ja…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/tech/1051315/reddit-age-prediction-teen-restrictions" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Reddit is expanding restrictions on its platform for users it estimates are between 13 and 17 years old that block access to mature content, disable public profiles and followers, disable the option to turn off Safe Search, and restrict chat capabilities, among other things. The predictions are based on signals like how old an account […]" data-title="Reddit is now using age prediction globally" data-date="12-08 01:00" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-08 01:00</span>
          <span class="news-item-title">Reddit is now using age prediction globally</span>
          <span class="news-value-point">💡 Reddit is expanding restrictions on its platform for users it estimates …</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-08 04:56（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
