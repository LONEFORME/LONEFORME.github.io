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
      <span>2026-11-30 18:43 抓取更新</span>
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
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×17 · BBC×9</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.chinanews.com.cn/gj/2026/11-30/10740182.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网11月30日电 据韩联社报道，当地时间11月30日，韩国前国务总理韩德洙涉嫌渎职案一审宣判，韩德洙被判有期徒刑3年。" data-title="韩媒：韩国前总理韩德洙因渎职罪一审被判3年" data-date="11-30 18:15" data-source="中国新闻网">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
        <span class="hero-featured-date">🕒 11-30 18:15</span>
      </div>
      <h2 class="hero-featured-title">韩媒：韩国前总理韩德洙因渎职罪一审被判3年</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.ithome.com/1/034/651.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 11 月 30 日消息，据路透社今天报道，OpenAI 已请求印度法院裁定，印度版权法不适用于海外服务器进行的人工智能模型训练。IT之家从原报道获悉，此案将成为印度最受关注的 AI 版权纠纷之一，因为它涉及全球 AI 企业都在努力应对的问题：出版商究竟能否在聊天机器人被使用的国家提起诉讼，还是只能在 AI 模型开发和训练所在地提起诉讼？如果 OpenAI 在印度胜诉，该公司可能获得有利局面。印度是 ChatGPT 用户数量最多的市场之一，当地出版商届时可能无法通过印度法院，质疑自身内容被用于海外训练 AI 模型的方式。今年 4 月，印度本土新闻机构 ANI 曾起诉 OpenAI 未经授权，利用其新闻内容训练 ChatGPT 模型，寻求赔偿和禁令。OpenAI 于 11 月 21 日" data-title="OpenAI 在印度打官司：在海外训练 AI 模型，是否侵犯印度版权法？" data-date="11-30 18:21" data-source="IT之家">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-cn">🇨🇳 IT之家</span>
      </div>
      <p class="hero-sub-title">OpenAI 在印度打官司：在海外训练 AI 模型，是否侵犯印度版权法？</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/football/live-blog/11661/13615719/premier-league-qa-sky-sports-news-kaveh-solhekol-answers-your-questions-on-man-utd-liverpool-arsenal-and-more" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Send in YOUR questions for Kaveh to be answered live on Sky Sports News!" data-title="Send in YOUR questions for Kaveh to be answered live on Sky Sports News!" data-date="11-30 18:20" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">请将您的问题发送给Kaveh，他将在Sky Sports News上直播回答！</p>
    </a>
    <a class="hero-sub-card" href="https://www.theverge.com/tech/1046182/cyberattack-cook-county-court-paper-only-filings" target="_blank" rel="noopener" data-cat="zonghe" data-summary="在一次网络安全事件导致案件管理系统瘫痪后，库克县巡回法院书记官办公室暂时改用纯纸质办公方式。从11月……（星期一）起，将开始手动处理“所有类型的案件”。" data-title="US county court is now paper-only following cybersecurity incident" data-date="11-30 18:35" data-source="The Verge">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-theverge">🌐 The Verge</span>
      </div>
      <p class="hero-sub-title">美国县法院在网络安全事件后现仅使用纸质文件</p>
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
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/11-30/10740182.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网11月30日电 据韩联社报道，当地时间11月30日，韩国前国务总理韩德洙涉嫌渎职案一审宣判，韩德洙被判有期徒刑3年。" data-title="韩媒：韩国前总理韩德洙因渎职罪一审被判3年" data-date="11-30 18:15" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-30 18:15</span>
          <span class="news-item-title">韩媒：韩国前总理韩德洙因渎职罪一审被判3年</span>
          <span class="news-value-point">💡 中新网11月30日电 据韩联社报道，当地时间11月30日，韩国前国务总理韩德洙涉嫌渎职案一审宣判，韩德洙被判有期徒刑3年</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/c6074md4x093o/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="shizheng" data-summary="尽管中方及香港官员强调，即将通过的银色通缉令能有效针对网络诈骗等跨国犯罪，但该机制仍引来被滥用的风险和担忧。" data-title="国际刑警组织“银色通缉令”：新机制会否被中国、俄罗斯滥用？" data-date="11-30 18:10" data-source="BBC">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">11-30 18:10</span>
          <span class="news-item-title">国际刑警组织“银色通缉令”：新机制会否被中国、俄罗斯滥用？</span>
          <span class="news-value-point">💡 尽管中方及香港官员强调，即将通过的银色通缉令能有效针对网络诈骗等跨国犯罪，但该机制仍引来被滥用的风险和担忧</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/11-30/10740166.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网11月30日电 据安徽省纪委监委消息：安徽省煤田地质局原党委书记、局长章立清涉嫌严重违纪违法，主动投案，目前正接受安徽省纪委监委纪律审查和监察调查。" data-title="安徽省煤田地质局原党委书记、局长章立清接受审查调查" data-date="11-30 18:07" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-30 18:07</span>
          <span class="news-item-title">安徽省煤田地质局原党委书记、局长章立清接受审查调查</span>
          <span class="news-value-point">💡 中新网11月30日电 据安徽省纪委监委消息：安徽省煤田地质局原党委书记、局长章立清涉嫌严重违纪违法，主动投案，目前正接受安徽省纪委监委纪律审查和…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/11-30/10740175.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京11月30日电 题：台湾影视人曹先安：愿做青年创作者的“酿酒人”" data-title="台湾影视人曹先安：愿做青年创作者的“酿酒人”" data-date="11-30 17:46" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-30 17:46</span>
          <span class="news-item-title">台湾影视人曹先安：愿做青年创作者的“酿酒人”</span>
          <span class="news-value-point">💡 中新社北京11月30日电 题：台湾影视人曹先安：愿做青年创作者的“酿酒人”</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/11-30/10740176.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="原标题：习近平对法治宣传教育工作作出重要指示强调" data-title="习近平对法治宣传教育工作作出重要指示" data-date="11-30 17:46" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-30 17:46</span>
          <span class="news-item-title">习近平对法治宣传教育工作作出重要指示</span>
          <span class="news-value-point">💡 原标题：习近平对法治宣传教育工作作出重要指示强调</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cmze76l62ewpo/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="shizheng" data-summary="西班牙大选右翼政党人民党夺132席，与极右翼Vox合计184席过半，终结首相桑切斯执政八年。投票率逾78%创高。" data-title="西班牙大选变天：右翼联盟国会过半 终结桑切斯八年执政" data-date="11-30 17:29" data-source="BBC">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">11-30 17:29</span>
          <span class="news-item-title">西班牙大选变天：右翼联盟国会过半 终结桑切斯八年执政</span>
          <span class="news-value-point">💡 西班牙大选右翼政党人民党夺132席，与极右翼Vox合计184席过半，终结首相桑切斯执政八年</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/11-30/10740154.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="新华社北京11月30日电#8195;中共中央党史和文献研究院翻译的《习近平法治思想学习纲要(2025年版)》(以下简称《纲要(2025年版)》)英文版一书，近日由中央编译出版社出版，面向海内外发行。" data-title="《习近平法治思想学习纲要（2025年版）》英文版出版发行" data-date="11-30 17:27" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-30 17:27</span>
          <span class="news-item-title">《习近平法治思想学习纲要（2025年版）》英文版出版发行</span>
          <span class="news-value-point">💡 新华社北京11月30日电#8195;中共中央党史和文献研究院翻译的《习近平法治思想学习纲要(2025年版)》(以下简称《纲要(2025年版)》)…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/11/30/world/europe/spain-election-results-vox-feijoo.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="极右翼政党Vox在大选中大有斩获，既可以加入联合政府，也可以支持主流保守派候选人成为总理。" data-title="Spain’s Far Right Expected to Offer Clues About Joining New Government" data-date="11-30 17:07" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">11-30 17:07</span>
          <span class="news-item-title">西班牙极右翼预计将为加入新政府提供线索</span>
          <span class="news-item-title-en">Spain’s Far Right Expected to Offer Clues About Joining New Government</span>
          <span class="news-value-point">💡 极右翼政党Vox在大选中大有斩获，既可以加入联合政府，也可以支持主流保守派候选人成为总理</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/11-30/10740150.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="编者按" data-title="学习贯彻五中全会精神·板报微课堂⑩：阳光物业守护群众安居梦" data-date="11-30 16:58" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-30 16:58</span>
          <span class="news-item-title">学习贯彻五中全会精神·板报微课堂⑩：阳光物业守护群众安居梦</span>
          <span class="news-value-point">💡 编者按</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/11-30/10740133.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网11月30日电 据《印度时报》报道，当地时间30日，印度中央邦发生一起交通事故，一辆卡车与一辆巴士相撞，随后卡车翻车压上巴士，事故造成26人死亡、12人受伤。" data-title="印度发生交通事故 致26人死亡12人受伤" data-date="11-30 16:34" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-30 16:34</span>
          <span class="news-item-title">印度发生交通事故 致26人死亡12人受伤</span>
          <span class="news-value-point">💡 中新网11月30日电 据《印度时报》报道，当地时间30日，印度中央邦发生一起交通事故，一辆卡车与一辆巴士相撞，随后卡车翻车压上巴士，事故造成26…</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cmly741wqgnlo/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="shizheng" data-summary="国事访问是指国家元首应他国元首邀请进行的访问，接待规格最高，一般都会举行隆重的欢迎仪式，包括奏两国国歌、检阅仪仗队、鸣放21响礼炮等。" data-title="金正恩将访华，中方首次定性为“国事访问”" data-date="11-30 16:20" data-source="BBC">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">11-30 16:20</span>
          <span class="news-item-title">金正恩将访华，中方首次定性为“国事访问”</span>
          <span class="news-value-point">💡 国事访问是指国家元首应他国元首邀请进行的访问，接待规格最高，一般都会举行隆重的欢迎仪式，包括奏两国国歌、检阅仪仗队、鸣放21响礼炮等</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/11-30/10740120.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网11月30日电 据《印度快报》报道，印度总理莫迪11月29日表示，毒品成瘾已成为印度青年实现抱负、追逐梦想面临的一大挑战。" data-title="印度总理莫迪：毒品成瘾已成印度青年面临的一大挑战" data-date="11-30 16:00" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-30 16:00</span>
          <span class="news-item-title">印度总理莫迪：毒品成瘾已成印度青年面临的一大挑战</span>
          <span class="news-value-point">💡 中新网11月30日电 据《印度快报》报道，印度总理莫迪11月29日表示，毒品成瘾已成为印度青年实现抱负、追逐梦想面临的一大挑战</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/11-30/10740111.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京11月30日电 (记者 黄钰钦)中国外交部发言人郭嘉昆11月30日主持例行记者会。" data-title="中方回应西班牙大选结果：愿推动中西全面战略伙伴关系稳定发展" data-date="11-30 15:39" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-30 15:39</span>
          <span class="news-item-title">中方回应西班牙大选结果：愿推动中西全面战略伙伴关系稳定发展</span>
          <span class="news-value-point">💡 中新网北京11月30日电 (记者 黄钰钦)中国外交部发言人郭嘉昆11月30日主持例行记者会</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/11-30/10740086.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网11月30日电 据日本《东京新闻》等日媒报道，围绕日本政府试图年底修订“安保三文件”时，调整其中有关“无核三原则”的政策表述，当地时间29日，日本长崎县的核爆受害者团体等举行抗议集会，呼吁政府坚持“无核三原则”。" data-title="日本民众抗议高市扩军政策：日本正偏离和平发展轨道" data-date="11-30 15:10" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-30 15:10</span>
          <span class="news-item-title">日本民众抗议高市扩军政策：日本正偏离和平发展轨道</span>
          <span class="news-value-point">💡 中新网11月30日电 据日本《东京新闻》等日媒报道，围绕日本政府试图年底修订“安保三文件”时，调整其中有关“无核三原则”的政策表述，当地时间29…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/11-30/10740067.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社巴西彼得罗波利斯11月30日电 题：在“未来之国”巴西寻找茨威格" data-title="在“未来之国”巴西寻找茨威格" data-date="11-30 15:07" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-30 15:07</span>
          <span class="news-item-title">在“未来之国”巴西寻找茨威格</span>
          <span class="news-value-point">💡 中新社巴西彼得罗波利斯11月30日电 题：在“未来之国”巴西寻找茨威格</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.ithome.com/1/034/651.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 11 月 30 日消息，据路透社今天报道，OpenAI 已请求印度法院裁定，印度版权法不适用于海外服务器进行的人工智能模型训练。IT之家从原报道获悉，此案将成为印度最受关注的 AI 版权纠纷之一，因为它涉及全球 AI 企业都在努力应对的问题：出版商究竟能否在聊天机器人被使用的国家提起诉讼，还是只能在 AI 模型开发和训练所在地提起诉讼？如果 OpenAI 在印度胜诉，该公司可能获得有利局面。印度是 ChatGPT 用户数量最多的市场之一，当地出版商届时可能无法通过印度法院，质疑自身内容被用于海外训练 AI 模型的方式。今年 4 月，印度本土新闻机构 ANI 曾起诉 OpenAI 未经授权，利用其新闻内容训练 ChatGPT 模型，寻求赔偿和禁令。OpenAI 于 11 月 21 日" data-title="OpenAI 在印度打官司：在海外训练 AI 模型，是否侵犯印度版权法？" data-date="11-30 18:21" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">11-30 18:21</span>
          <span class="news-item-title">OpenAI 在印度打官司：在海外训练 AI 模型，是否侵犯印度版权法？</span>
          <span class="news-value-point">💡 IT之家 11 月 30 日消息，据路透社今天报道，OpenAI 已请求印度法院裁定，印度版权法不适用于海外服务器进行的人工智能模型训练</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/034/637.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 11 月 30 日消息，华为云 11 月 1 日发布公告，MaaS 模型即服务平台将于 2026 年 11 月 6 日 00:00（北京时间）停止销售 openPangu-2.0-Flash 和 openPangu-2.0-Pro 两款模型服务。根据规划，这两款模型今日正式下线。IT之家注意到，开源盘古模型 openPangu-2.1-Pro 已正式上线。该模型围绕 Agent 开发、AI 编码和推理优化三大方向进行能力升级，在深度研究、鸿蒙系统操控、鸿蒙 App 开发、升腾算子生成及推理链路优化等场景实现增强。在 Agent 能力方面，openPangu-2.1-Pro 基于 10 万余条专项数据优化 Skills 触发、工具选择与调用能力，提升复杂任务规划和执行效果，在深度研究" data-title="2.1-Pro 接棒：华为云 openPangu-2.0-Flash / Pro 两款模型正式下线" data-date="11-30 18:02" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">11-30 18:02</span>
          <span class="news-item-title">2.1-Pro 接棒：华为云 openPangu-2.0-Flash / Pro 两款模型正式下线</span>
          <span class="news-value-point">💡 IT之家 11 月 30 日消息，华为云 11 月 1 日发布公告，MaaS 模型即服务平台将于 2026 年 11 月 6 日 00:00（北…</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/11/513919.html" target="_blank" rel="noopener" data-cat="keji" data-summary="70+机器人公司投出具身第一云：优化Ego视频位姿恢复，砍掉43%GPU用时" data-title="70+机器人公司投出具身第一云：优化Ego视频位姿恢复，砍掉43%GPU用时" data-date="11-30 16:52" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">11-30 16:52</span>
          <span class="news-item-title">70+机器人公司投出具身第一云：优化Ego视频位姿恢复，砍掉43%GPU用时</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/11/513915.html" target="_blank" rel="noopener" data-cat="keji" data-summary="覆盖山东全省各级医疗卫生机构的省级医疗人工智能公共服务平台，正式迎来核心循证底座模型。" data-title="百川智能携手国家超算济南中心助力山东医疗健康数智化升级" data-date="11-30 16:37" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">11-30 16:37</span>
          <span class="news-item-title">百川智能携手国家超算济南中心助力山东医疗健康数智化升级</span>
          <span class="news-value-point">💡 覆盖山东全省各级医疗卫生机构的省级医疗人工智能公共服务平台，正式迎来核心循证底座模型</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/laptops/gaming-laptops/this-rtx-5050-alienware-gaming-laptop-is-just-usd899-an-astonishing-price-in-the-current-market-usd800-off-this-1200p-15-inch-gaming-machine-with-16gb-ddr5" target="_blank" rel="noopener" data-cat="keji" data-summary="这款售价 899 美元的 Alienware 游戏笔记本电脑是市场上搭载当前一代 Nvidia RTX 显卡的笔记本电脑中价格最便宜的之一，配备 RTX 5050 和 16GB DDR。" data-title="This RTX 5050 Alienware gaming laptop is just $899, an astonishing price in the current market" data-date="11-30 16:14" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">11-30 16:14</span>
          <span class="news-item-title">这款搭载 RTX 5050 的 Alienware 游戏笔记本电脑仅售 899 美元，在当前市场上堪称惊爆价。</span>
          <span class="news-item-title-en">This RTX 5050 Alienware gaming laptop is just $899, an astonishing price in the current market</span>
          <span class="news-value-point">💡 这款售价 899 美元的 Alienware 游戏笔记本电脑是市场上搭载当前一代 Nvidia RTX 显卡的笔记本电脑中价格最便宜的之一，配备…</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/11/513872.html" target="_blank" rel="noopener" data-cat="keji" data-summary="加速布局国产化推理服务新赛道" data-title="中国电信天翼云与无问芯穹合资公司揭牌，以国产推理引擎夯实国产AI算力底座" data-date="11-30 15:03" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">11-30 15:03</span>
          <span class="news-item-title">中国电信天翼云与无问芯穹合资公司揭牌，以国产推理引擎夯实国产AI算力底座</span>
          <span class="news-value-point">💡 加速布局国产化推理服务新赛道</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/11/513865.html" target="_blank" rel="noopener" data-cat="keji" data-summary="无须传统仿真器或真机，练好后直接部署" data-title="物理智能进入Scaling时间！物原科技发布物理世界模拟器TensorOrbit，10秒生成AI自主进化训练场" data-date="11-30 14:34" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">11-30 14:34</span>
          <span class="news-item-title">物理智能进入Scaling时间！物原科技发布物理世界模拟器TensorOrbit，10秒生成AI自主进化训练场</span>
          <span class="news-value-point">💡 无须传统仿真器或真机，练好后直接部署</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/11/513838.html" target="_blank" rel="noopener" data-cat="keji" data-summary="500万围观Claude“破RSA-2048”，结果A社又耍了把猴" data-title="马斯克围观“Claude攻破RSA”，反转了" data-date="11-30 14:06" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">11-30 14:06</span>
          <span class="news-item-title">马斯克围观“Claude攻破RSA”，反转了</span>
          <span class="news-value-point">💡 500万围观Claude“破RSA-2048”，结果A社又耍了把猴</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/11/513824.html" target="_blank" rel="noopener" data-cat="keji" data-summary="AI在数学领域开无双了……" data-title="刚刚，黎曼猜想“升级版”也被AI攻破！00后华人女生创业公司成果" data-date="11-30 11:49" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">11-30 11:49</span>
          <span class="news-item-title">刚刚，黎曼猜想“升级版”也被AI攻破！00后华人女生创业公司成果</span>
          <span class="news-value-point">💡 AI在数学领域开无双了……</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/11/513820.html" target="_blank" rel="noopener" data-cat="keji" data-summary="11 月 25 日，范式智能（前第四范式）宣布首批自研基础模型 Phai-A1、Phai-M1 正式开源" data-title="范式智能开源Phai-A1/Phai-M1：权重上线Hugging Face与ModelScope" data-date="11-30 11:41" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">11-30 11:41</span>
          <span class="news-item-title">范式智能开源Phai-A1/Phai-M1：权重上线Hugging Face与ModelScope</span>
          <span class="news-value-point">💡 11 月 25 日，范式智能（前第四范式）宣布首批自研基础模型 Phai-A1、Phai-M1 正式开源</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/11/29/nyregion/gen-z-job-hunt-waiting-in-line.html" target="_blank" rel="noopener" data-cat="keji" data-summary="劳动力市场竞争激烈。招聘人员几乎从不回复电子邮件。人工智能虚拟形象正在进行面试。线下求职的回归。" data-title="Gen Z New Yorkers Can’t Afford to Skip This Line" data-date="11-30 06:46" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">11-30 06:46</span>
          <span class="news-item-title">Z世代的纽约人不能错过这个机会</span>
          <span class="news-item-title-en">Gen Z New Yorkers Can’t Afford to Skip This Line</span>
          <span class="news-value-point">💡 劳动力市场竞争激烈</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/ai-artificial-intelligence/1046023/jensen-huang-scheduled-to-testify-before-congress-this-week" target="_blank" rel="noopener" data-cat="keji" data-summary="英伟达的“离任又复任”的首席执行官定于本周在国会参众两院作证。周三，英伟达总法律顾问蒂姆·特特（Tim Teter）还将在一次闭门会议上接受众议院部分委员会成员的质询。周二，" data-title="Jensen Huang scheduled to testify before Congress this week" data-date="11-30 05:43" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">11-30 05:43</span>
          <span class="news-item-title">黄仁勋计划本周在国会作证</span>
          <span class="news-item-title-en">Jensen Huang scheduled to testify before Congress this week</span>
          <span class="news-value-point">💡 英伟达的“离任又复任”的首席执行官定于本周在国会参众两院作证</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/cpus/intels-flagship-core-i9-14900k-drops-to-all-time-low-price-of-usd359-99-deal-on-raptor-lake-refresh-cpu-beats-previous-best-by-usd40" target="_blank" rel="noopener" data-cat="keji" data-summary="英特尔酷睿i9-14900K在网络星期一降至历史最低价359.99美元，比此前的历史最低价低了约40美元。" data-title="Intel&#39;s flagship Core i9-14900K drops to all-time low price of $359.99" data-date="11-30 03:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">11-30 03:00</span>
          <span class="news-item-title">英特尔旗舰级酷睿 i9-14900K 降至历史最低价 359.99 美元</span>
          <span class="news-item-title-en">Intel's flagship Core i9-14900K drops to all-time low price of $359.99</span>
          <span class="news-value-point">💡 英特尔酷睿i9-14900K在网络星期一降至历史最低价359.99美元，比此前的历史最低价低了约40美元</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/gadgets/1045627/black-friday-cyber-monday-gaming-laptop-deals-nvidia-rtx-hp-asus-acer" target="_blank" rel="noopener" data-cat="keji" data-summary="现在购买新款游戏笔记本电脑很棘手。自2025年以来，英伟达就没有推出过新的GPU，因此2026年的机型几乎都是CPU芯片升级版，但由于“内存大灾难”，价格更高。雪上加霜的是，我们甚至不知道还要等多久。" data-title="These early Cyber Monday gaming laptop deals offer the most GPU for the least money" data-date="11-30 02:33" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">11-30 02:33</span>
          <span class="news-item-title">这些网络星期一早鸟游戏笔记本电脑优惠，以最少的钱提供最强的显卡</span>
          <span class="news-item-title-en">These early Cyber Monday gaming laptop deals offer the most GPU for the least money</span>
          <span class="news-value-point">💡 现在购买新款游戏笔记本电脑很棘手</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/north-korea-shows-off-new-fountain-of-wisdom-ai-chatbot-homegrown-llm-bans-socio-political-queries-and-warns-users-they-are-fully-responsible-for-consequences" target="_blank" rel="noopener" data-cat="keji" data-summary="这个隐士王国称之为“我们风格的生成式人工智能模型的发展”。" data-title="North Korea shows off &#39;Fountain of Wisdom&#39; AI chatbot" data-date="11-30 00:22" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">11-30 00:22</span>
          <span class="news-item-title">朝鲜展示“智慧之泉”人工智能聊天机器人</span>
          <span class="news-item-title-en">North Korea shows off 'Fountain of Wisdom' AI chatbot</span>
          <span class="news-value-point">💡 这个隐士王国称之为“我们风格的生成式人工智能模型的发展”</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13615719/premier-league-qa-sky-sports-news-kaveh-solhekol-answers-your-questions-on-man-utd-liverpool-arsenal-and-more" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Send in YOUR questions for Kaveh to be answered live on Sky Sports News!" data-title="Send in YOUR questions for Kaveh to be answered live on Sky Sports News!" data-date="11-30 18:20" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">11-30 18:20</span>
          <span class="news-item-title">请将您的问题发送给Kaveh，他将在Sky Sports News上直播回答！</span>
          <span class="news-item-title-en">Send in YOUR questions for Kaveh to be answered live on Sky Sports News!</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/articles/cr3wj7wg35pxo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在 2026-27 赛季英超联赛中，有 17 名球员面临被禁赛一场的风险。" data-title="Which Premier League players are close to yellow" data-date="11-30 18:18" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">11-30 18:18</span>
          <span class="news-item-title">哪些英超球员接近吃到黄牌？</span>
          <span class="news-item-title-en">Which Premier League players are close to yellow</span>
          <span class="news-value-point">💡 在 2026-27 赛季英超联赛中，有 17 名球员面临被禁赛一场的风险</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/ckreg5er8l0po?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="BBC体育聚焦奥利·麦克伯尼的强势回归，他在周日再次破门得分，帮助赫尔城继续在英超积分榜上上演惊艳的攀升。" data-title="In-form McBurnie leading &#39;surprise package&#39; Hull&#39;s rise" data-date="11-30 15:37" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">11-30 15:37</span>
          <span class="news-item-title">状态正佳的麦克伯尼领衔“黑马”赫尔城崛起</span>
          <span class="news-item-title-en">In-form McBurnie leading 'surprise package' Hull's rise</span>
          <span class="news-value-point">💡 BBC体育聚焦奥利·麦克伯尼的强势回归，他在周日再次破门得分，帮助赫尔城继续在英超积分榜上上演惊艳的攀升</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13618258/manchester-city-transfer-news-premier-league-rivals-want-owners-forced-to-sell-club-over-financial-rule-breaches" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="周一报纸的热门报道和转移谣言..." data-title="Papers: Man City rivals want owners forced to sell club" data-date="11-30 15:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">11-30 15:00</span>
          <span class="news-item-title">报纸：曼城的对手希望迫使俱乐部老板出售俱乐部</span>
          <span class="news-item-title-en">Papers: Man City rivals want owners forced to sell club</span>
          <span class="news-value-point">💡 周一报纸的热门报道和转移谣言...</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025501/liverpool-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Liverpool latest: Carra on &#39;major full-back issues&#39; and poor forwards in derby" data-title="Liverpool latest: Carra on &#39;major full-back issues&#39; and poor forwards in derby" data-date="11-30 06:15" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">11-30 06:15</span>
          <span class="news-item-title">利物浦最新消息：卡拉谈“边后卫存在重大问题”以及德比战中前锋表现不佳</span>
          <span class="news-item-title-en">Liverpool latest: Carra on 'major full-back issues' and poor forwards in derby</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13576553/ref-watch-premier-league-weekend-reaction-live-dermot-gallagher-assesses-the-big-refereeing-decisions" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Ref Watch: Send your questions in for Dermot after Arsenal" data-title="Ref Watch: Send your questions in for Dermot after Arsenal" data-date="11-30 05:50" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">11-30 05:50</span>
          <span class="news-item-title">裁判观察：在阿森纳比赛后向德莫特提问</span>
          <span class="news-item-title-en">Ref Watch: Send your questions in for Dermot after Arsenal</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025492/man-utd-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Man Utd latest: Club needs better defenders, says Nev" data-title="Man Utd latest: Club needs better defenders, says Nev" data-date="11-30 05:40" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">11-30 05:40</span>
          <span class="news-item-title">曼联最新消息：内维尔表示俱乐部需要更好的后卫</span>
          <span class="news-item-title-en">Man Utd latest: Club needs better defenders, says Nev</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c9m2j7nxg8kmo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼城将就他们在与阿森纳的平局中遭遇的多项关键判罚提出正式申诉。他们是对的吗？" data-title="Blatant handball? Foul? Hair pull? - Man City fury in Arsenal draw" data-date="11-30 04:44" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">11-30 04:44</span>
          <span class="news-item-title">明显的 рукой играл？犯规？扯头发？- 曼城在与阿森纳的平局中怒不可遏</span>
          <span class="news-item-title-en">Blatant handball? Foul? Hair pull? - Man City fury in Arsenal draw</span>
          <span class="news-value-point">💡 曼城将就他们在与阿森纳的平局中遭遇的多项关键判罚提出正式申诉</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cmq8l3xvp0vdo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在阿森纳与曼城的平局之后，BBC体育将关注是否仍存在争冠的可能。" data-title="Arsenal not at their best - but do they have realistic title rivals?" data-date="11-30 04:30" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">11-30 04:30</span>
          <span class="news-item-title">阿森纳状态不佳，但他们有真正的争冠对手吗？</span>
          <span class="news-item-title-en">Arsenal not at their best - but do they have realistic title rivals?</span>
          <span class="news-value-point">💡 在阿森纳与曼城的平局之后，BBC体育将关注是否仍存在争冠的可能</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/videos/cwlym43dxnj7o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在多项关键判罚涉及VAR的比赛中，尤里恩·廷伯在比赛尾声为阿森纳扳平比分，阿森纳与曼城平分秋色。" data-title="Arsenal and Man City play out controversy" data-date="11-30 04:00" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">11-30 04:00</span>
          <span class="news-item-title">阿森纳与曼城上演争议之战</span>
          <span class="news-item-title-en">Arsenal and Man City play out controversy</span>
          <span class="news-value-point">💡 在多项关键判罚涉及VAR的比赛中，尤里恩·廷伯在比赛尾声为阿森纳扳平比分，阿森纳与曼城平分秋色</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/videos/cmn0d262047zo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="托特纳姆热刺队以 2-1 击败了状态低迷的桑德兰队，詹姆斯·麦迪逊梅开二度，其中一球直接来自角球。在托马斯·默尼耶被直接红牌罚下后，桑德兰队在比赛的大部分时间里以 10 人应战。" data-title="Maddison stars in Spurs victory over 10" data-date="11-30 04:00" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">11-30 04:00</span>
          <span class="news-item-title">麦迪逊在热刺 10 球大胜中大放异彩</span>
          <span class="news-item-title-en">Maddison stars in Spurs victory over 10</span>
          <span class="news-value-point">💡 托特纳姆热刺队以 2-1 击败了状态低迷的桑德兰队，詹姆斯·麦迪逊梅开二度，其中一球直接来自角球</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/12476234/transfer-centre-live-football-transfer-news-updates-and-rumours" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Transfer Centre LIVE! Wright wants Arsenal to make significant January signing" data-title="Transfer Centre LIVE! Wright wants Arsenal to make significant January signing" data-date="11-30 04:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">11-30 04:00</span>
          <span class="news-item-title">转会中心直播！赖特希望阿森纳在1月签下重要球员</span>
          <span class="news-item-title-en">Transfer Centre LIVE! Wright wants Arsenal to make significant January signing</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13618137/martin-oneill-fuming-by-penalty-decision-in-celtics-3-1-loss-vs-hearts-but-neil-lennon-insists-hoops-not-good-enough" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="“最关键的是，他们不够好。”" data-title="Celtic &#39;not good enough&#39; as O&#39;Neill left fuming by penalty call in Hearts defeat" data-date="11-30 03:45" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">11-30 03:45</span>
          <span class="news-item-title">凯尔特人队“表现不够好”，奥尼尔因对阵哈茨队失利时的点球判罚而勃然大怒</span>
          <span class="news-item-title-en">Celtic 'not good enough' as O'Neill left fuming by penalty call in Hearts defeat</span>
          <span class="news-value-point">💡 “最关键的是，他们不够好</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025499/man-city-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Man City latest: Club to demand &#39;full explanation&#39; over refereeing calls in Arsenal draw" data-title="Man City latest: Club to demand &#39;full explanation&#39; over refereeing calls in Arsenal draw" data-date="11-30 03:15" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">11-30 03:15</span>
          <span class="news-item-title">曼城最新消息：俱乐部将要求对阿森纳平局中的裁判判罚作出“全面解释”</span>
          <span class="news-item-title-en">Man City latest: Club to demand 'full explanation' over refereeing calls in Arsenal draw</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025486/arsenal-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Arsenal latest: &#39;The ball hit my hip,&#39; claims Timber on equaliser" data-title="Arsenal latest: &#39;The ball hit my hip,&#39; claims Timber on equaliser" data-date="11-30 03:15" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">11-30 03:15</span>
          <span class="news-item-title">阿森纳最新消息：廷伯在谈到扳平比分时声称“球打到了我的臀部”</span>
          <span class="news-item-title-en">Arsenal latest: 'The ball hit my hip,' claims Timber on equaliser</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.theverge.com/tech/1046182/cyberattack-cook-county-court-paper-only-filings" target="_blank" rel="noopener" data-cat="zonghe" data-summary="在一次网络安全事件导致案件管理系统瘫痪后，库克县巡回法院书记官办公室暂时改用纯纸质办公方式。从11月……（星期一）起，将开始手动处理“所有类型的案件”。" data-title="US county court is now paper-only following cybersecurity incident" data-date="11-30 18:35" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">11-30 18:35</span>
          <span class="news-item-title">美国县法院在网络安全事件后现仅使用纸质文件</span>
          <span class="news-item-title-en">US county court is now paper-only following cybersecurity incident</span>
          <span class="news-value-point">💡 在一次网络安全事件导致案件管理系统瘫痪后，库克县巡回法院书记官办公室暂时改用纯纸质办公方式</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/3d-printing/maker-designs-a-working-3d-printed-pocket-watch-packs-a-tunable-escapement-glow-in-the-dark-dial-and-clear-exhibition-windows" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Nerdy3D设计并打造了他的第一款3D打印怀表，其大小与苹果相当。" data-title="Maker designs a working 3D-printed pocket watch" data-date="11-30 18:30" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">11-30 18:30</span>
          <span class="news-item-title">创客设计出可正常运作的3D打印怀表</span>
          <span class="news-item-title-en">Maker designs a working 3D-printed pocket watch</span>
          <span class="news-value-point">💡 Nerdy3D设计并打造了他的第一款3D打印怀表，其大小与苹果相当</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/034/647.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 11 月 30 日消息，荣耀产品维护与升级 @荣耀小芳哥 今日公布了荣耀 MagicOS 十二月更新内容。UX 美学与交互：锁屏歌词沉浸显示，冬日主题上新，桌面 4×7 布局荣耀 AI &amp; YOYO：公交地铁实时导航上线，AI 记账支持账单一键导入安全与性能优化：新增丢失智能保护与远程锁定，系统性能持续优化据介绍，没有升级 11 月特性的第二、三批 MagicOS 11 机型，12 月版本统一推送。IT之家获悉，MagicOS 11 机型 12 月上旬开启逐步推送，MagicOS 10 机型 12 月中旬开启逐步推送。具体机型名单见下：" data-title="荣耀 MagicOS 十二月更新内容公布：新增丢失智能保护与远程锁定等功能" data-date="11-30 18:15" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">11-30 18:15</span>
          <span class="news-item-title">荣耀 MagicOS 十二月更新内容公布：新增丢失智能保护与远程锁定等功能</span>
          <span class="news-value-point">💡 IT之家 11 月 30 日消息，荣耀产品维护与升级 @荣耀小芳哥 今日公布了荣耀 MagicOS 十二月更新内容</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/11-30/10740178.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新社厦门11月30日电 (应妮 曾玥 吴冠标)联合国教科文组织第21届非遗大会11月30日在福建厦门开幕。记者从当日举行的新闻发布会上获悉，中国与联合国教科文组织合作设立的亚太地区非物质文化遗产国际培训中心(简称“亚太中心”)现已累计举办105期国际培训活动，惠及45个国家和地区。" data-title="亚太地区非遗国际培训中心活动已惠及45个国家和地区" data-date="11-30 18:09" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-30 18:09</span>
          <span class="news-item-title">亚太地区非遗国际培训中心活动已惠及45个国家和地区</span>
          <span class="news-value-point">💡 中新社厦门11月30日电 (应妮 曾玥 吴冠标)联合国教科文组织第21届非遗大会11月30日在福建厦门开幕</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/11-30/10740179.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新社厦门11月30日电 (曾玥 应妮 吴冠标)联合国教科文组织第21届非遗大会11月30日在福建厦门开幕。联合国教科文组织文化助理总干事纳伊夫·法耶兹在当日举办的新闻发布会上表示，中国在落实《保护非物质文化遗产公约》(简称：公约)等方面卓有成效。" data-title="联合国官员：中国落实《保护非物质文化遗产公约》卓有成效" data-date="11-30 18:07" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-30 18:07</span>
          <span class="news-item-title">联合国官员：中国落实《保护非物质文化遗产公约》卓有成效</span>
          <span class="news-value-point">💡 中新社厦门11月30日电 (曾玥 应妮 吴冠标)联合国教科文组织第21届非遗大会11月30日在福建厦门开幕</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/live/news/best-cyber-monday-2026-3d-printer-deals" target="_blank" rel="noopener" data-cat="zonghe" data-summary="最超值的网络星期一3D打印机优惠仍在进行中。" data-title="Best Cyber Monday 2026 3D Printer deals live" data-date="11-30 18:07" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">11-30 18:07</span>
          <span class="news-item-title">2026年网络星期一3D打印机超值优惠现已上线</span>
          <span class="news-item-title-en">Best Cyber Monday 2026 3D Printer deals live</span>
          <span class="news-value-point">💡 最超值的网络星期一3D打印机优惠仍在进行中</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/034/639.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 11 月 30 日消息，极氪今日宣布，极氪第 100 万辆量产车正式下线。IT之家注意到，2021 年 10 月，极氪首辆量产车极氪 001 下线，并于同月开启交付，距今已超 5 年。极氪汽车此前宣布，2026 年 10 月极氪品牌交付 32,483 辆，同比增长 51.6%；1-10 月共交付 320,887 辆，同比增长 94.4%。延伸阅读极氪（ZEEKR）成立于 2021 年 3 月，是吉利控股集团旗下的高端智能纯电品牌。其中“极”意为极致，代表对产品极致性能、用户极致体验的不妥协；“氪”是化学元素 Kr，为放电时发光的稀有气体，代表电驱智能时代的科技符号。2024 年 5 月 10 日，极氪正式在美国纽交所挂牌上市，股票代码为“ZK”，从公司成立到上市历时 37 个月，打" data-title="极氪第 100 万辆量产车下线，用时 5 年多" data-date="11-30 18:06" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">11-30 18:06</span>
          <span class="news-item-title">极氪第 100 万辆量产车下线，用时 5 年多</span>
          <span class="news-value-point">💡 IT之家 11 月 30 日消息，极氪今日宣布，极氪第 100 万辆量产车正式下线</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/gadgets/1046057/best-cyber-monday-deals-2026-tech-gadgets-gift-ideas" target="_blank" rel="noopener" data-cat="zonghe" data-summary="网络星期一到了，最后一轮优惠为这个充满节日特惠和折扣的周末画上圆满句号。在过去几天里，只有少数超值优惠已过期，但在大多数情况下，这只是某家零售商不再提供优惠而已。" data-title="The best Cyber Monday deals we’ve found so far" data-date="11-30 18:05" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">11-30 18:05</span>
          <span class="news-item-title">迄今为止我们发现的最佳网络星期一优惠</span>
          <span class="news-item-title-en">The best Cyber Monday deals we’ve found so far</span>
          <span class="news-value-point">💡 网络星期一到了，最后一轮优惠为这个充满节日特惠和折扣的周末画上圆满句号</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/drones/russian-firm-deploys-brain-implanted-pigeons-as-remote-controlled-biodrones-with-cameras-pigeons-offer-hours-long-aerial-photography-services-without-drone-permits" target="_blank" rel="noopener" data-cat="zonghe" data-summary="通过对鸽子大脑进行电刺激来控制生物无人机鸽子，同时绑在其胸部的摄像头负责拍照。" data-title="Russian firm deploys brain-implanted pigeons as remote-controlled biodrones with cameras" data-date="11-30 18:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">11-30 18:00</span>
          <span class="news-item-title">俄罗斯公司将植入大脑的鸽子用作带摄像头的遥控生物无人机</span>
          <span class="news-item-title-en">Russian firm deploys brain-implanted pigeons as remote-controlled biodrones with cameras</span>
          <span class="news-value-point">💡 通过对鸽子大脑进行电刺激来控制生物无人机鸽子，同时绑在其胸部的摄像头负责拍照</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/034/636.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 11 月 30 日消息，11 月 27 日晚，深圳市市场监督管理局发布《广东品胜电子股份有限公司召回部分 PISEN 牌移动电源》，称广东品胜电子股份有限公司按照《消费品召回管理暂行规定》的要求，主动向深圳市市场监督管理局报告了召回计划。目前，各大电商平台的品胜官方旗舰店，全系列移动电源产品均已下架，“移动电源”细分品类已显示“没有找到商品”。天猫平台的品胜官方旗舰店客服回复称：“目前为了确保移动电源品类全线的品质提升，产线在进行优化升级，所以暂时下架停售，后续会逐步恢复上架。”IT之家注意到，品胜本次召回了 2025 年 5 月 1 日至 2026 年 7 月 31 日期间制造的部分 PISEN 牌移动电源，六款产品共计 11,860 个。官方称：“由于部分产品设计裕度不足、生产" data-title="品胜官方旗舰店下架充电宝，此前主动召回近 1.2 万个相关产品" data-date="11-30 17:56" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">11-30 17:56</span>
          <span class="news-item-title">品胜官方旗舰店下架充电宝，此前主动召回近 1.2 万个相关产品</span>
          <span class="news-value-point">💡 IT之家 11 月 30 日消息，11 月 27 日晚，深圳市市场监督管理局发布《广东品胜电子股份有限公司召回部分 PISEN 牌移动电源》，称…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/11-30/10740173.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网云南迪庆11月30日电 (罗婕)1933年，英国人詹姆斯·希尔顿所写的《消失的地平线》一书，将理想之地的“香格里拉”带到世人面前。如今，从昆明搭乘动车，最快4小时30分可达迪庆藏族自治州香格里拉市。而走进此间河谷中的酒庄，品一杯高原酿出的美酒，则成为人们打开香格里拉的一种独特方式。" data-title="用一杯葡萄美酒，醉美在云南香格里拉" data-date="11-30 17:33" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-30 17:33</span>
          <span class="news-item-title">用一杯葡萄美酒，醉美在云南香格里拉</span>
          <span class="news-value-point">💡 中新网云南迪庆11月30日电 (罗婕)1933年，英国人詹姆斯·希尔顿所写的《消失的地平线》一书，将理想之地的“香格里拉”带到世人面前</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/11-30/10740087.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="央视网消息(新闻联播)：学习贯彻五中全会精神，辽宁本溪、新疆乌鲁木齐以民生诉求为引导，扎实办好民生实事，推动全会精神落地生根、走深走实。" data-title="【学习贯彻五中全会精神在基层】辽宁本溪：让路灯亮到百姓的心坎上 新疆乌鲁木齐：回应群众关切 办好民生实事" data-date="11-30 17:08" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-30 17:08</span>
          <span class="news-item-title">【学习贯彻五中全会精神在基层】辽宁本溪：让路灯亮到百姓的心坎上 新疆乌鲁木齐：回应群众关切 办好民生实事</span>
          <span class="news-value-point">💡 央视网消息(新闻联播)：学习贯彻五中全会精神，辽宁本溪、新疆乌鲁木齐以民生诉求为引导，扎实办好民生实事，推动全会精神落地生根、走深走实</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/live/news/best-cyber-monday-gaming-pc-deals-2026" target="_blank" rel="noopener" data-cat="zonghe" data-summary="网购星期一促销最后一天，最超值的游戏电脑优惠。" data-title="Best Cyber Monday Gaming PC Deals live" data-date="11-30 17:06" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">11-30 17:06</span>
          <span class="news-item-title">超值网络星期一游戏电脑优惠现已上线</span>
          <span class="news-item-title-en">Best Cyber Monday Gaming PC Deals live</span>
          <span class="news-value-point">💡 网购星期一促销最后一天，最超值的游戏电脑优惠</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/11-30/10740163.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="央视新闻客户端消息(新闻联播)：冬小麦是我国主要的秋播夏收粮食作物。眼下，各地精准施策，抓好冬季田间管理，确保小麦安全越冬。" data-title="各地小麦田间管理有序开展" data-date="11-30 17:06" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-30 17:06</span>
          <span class="news-item-title">各地小麦田间管理有序开展</span>
          <span class="news-value-point">💡 央视新闻客户端消息(新闻联播)：冬小麦是我国主要的秋播夏收粮食作物</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/11-30/10740152.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="联合国教科文组织保护非物质文化遗产政府间委员会第21届常会今天(30日)在厦门开幕。非遗大会首次在我国举办，大会期间将审议全球82个国家提交的64项非遗申报，其中就包括我国申报的“中餐——中国人关于食物烹饪及享用的知识和实践”项目。" data-title="非遗大会首次在我国举办 将审议64项非遗申报" data-date="11-30 17:00" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">11-30 17:00</span>
          <span class="news-item-title">非遗大会首次在我国举办 将审议64项非遗申报</span>
          <span class="news-value-point">💡 联合国教科文组织保护非物质文化遗产政府间委员会第21届常会今天(30日)在厦门开幕</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-11-30 18:43（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
