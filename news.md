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
      <span>2026-12-07 18:38 抓取更新</span>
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
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×23 · 天空体育×11</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.chinanews.com.cn/gn/2026/12-07/10744397.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月7日电 据辽宁省纪委监委消息：日前，经辽宁省委批准，辽宁省纪委监委对辽宁省人民检察院沈阳铁路运输分院原党组书记、检察长郑辉严重违纪违法问题进行了立案审查调查。" data-title="辽宁省人民检察院沈阳铁路运输分院原检察长郑辉被开除党籍" data-date="12-07 18:34" data-source="中国新闻网">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
        <span class="hero-featured-date">🕒 12-07 18:34</span>
      </div>
      <h2 class="hero-featured-title">辽宁省人民检察院沈阳铁路运输分院原检察长郑辉被开除党籍</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.tomshardware.com/pc-components/hdds/japanese-researchers-use-ai-to-discover-new-materials-for-60tb-hard-drives-in-just-14-experiments-machine-learning-sifts-480-combinations-for-over-3-tbit-in2-magnetic-media" target="_blank" rel="noopener" data-cat="keji" data-summary="人工智能如何帮助确定下一代硬盘的合适材料。" data-title="Japanese researchers use AI to discover new materials for 60TB+ hard drives in just 14 experiments" data-date="12-07 18:30" data-source="Tom's Hardware">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
      </div>
      <p class="hero-sub-title">日本研究人员利用人工智能，仅通过14次实验就发现了用于60TB+硬盘的新材料</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/football/news/12040/13621096/philippe-clement-norwich-confirm-head-coach-has-returned-to-belgium-to-begin-period-of-medical-leave" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="诺维奇已确认主教练菲利普·克莱门特已开始休病假。" data-title="Norwich boss Clement takes medical leave as health tests continue in Belgium" data-date="12-07 18:00" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">诺维奇主帅克莱门特在比利时接受进一步健康检查期间休病假</p>
    </a>
    <a class="hero-sub-card" href="https://www.chinanews.com.cn/sh/2026/12-07/10744401.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="为推进全国中小学利用购买校服谋利问题专项整治，教育部建设的全国中小学校服信息服务平台日前上线运行，以信息化手段强化智慧监管和源头治理。" data-title="全国中小学校服信息服务平台上线" data-date="12-07 18:30" data-source="中国新闻网">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
      </div>
      <p class="hero-sub-title">全国中小学校服信息服务平台上线</p>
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
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-07/10744397.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月7日电 据辽宁省纪委监委消息：日前，经辽宁省委批准，辽宁省纪委监委对辽宁省人民检察院沈阳铁路运输分院原党组书记、检察长郑辉严重违纪违法问题进行了立案审查调查。" data-title="辽宁省人民检察院沈阳铁路运输分院原检察长郑辉被开除党籍" data-date="12-07 18:34" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-07 18:34</span>
          <span class="news-item-title">辽宁省人民检察院沈阳铁路运输分院原检察长郑辉被开除党籍</span>
          <span class="news-value-point">💡 中新网12月7日电 据辽宁省纪委监委消息：日前，经辽宁省委批准，辽宁省纪委监委对辽宁省人民检察院沈阳铁路运输分院原党组书记、检察长郑辉严重违纪违…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-07/10744396.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月7日电 据辽宁省纪委监委消息：日前，经辽宁省委批准，辽宁省纪委监委对辽宁省委社会工作部原副部长蔡鸿源严重违纪违法问题进行了立案审查调查。" data-title="辽宁省委社会工作部原副部长蔡鸿源被“双开”" data-date="12-07 18:33" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-07 18:33</span>
          <span class="news-item-title">辽宁省委社会工作部原副部长蔡鸿源被“双开”</span>
          <span class="news-value-point">💡 中新网12月7日电 据辽宁省纪委监委消息：日前，经辽宁省委批准，辽宁省纪委监委对辽宁省委社会工作部原副部长蔡鸿源严重违纪违法问题进行了立案审查调…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-07/10744398.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="外交部发言人宣布：" data-title="法国外交部长巴罗将访华" data-date="12-07 18:20" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-07 18:20</span>
          <span class="news-item-title">法国外交部长巴罗将访华</span>
          <span class="news-value-point">💡 外交部发言人宣布：</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-07/10744394.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="新华社北京12月7日电#8195;日前，中共中央决定：张国清同志兼任上海市委委员、常委、书记。" data-title="上海市委主要负责同志职务调整" data-date="12-07 18:07" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-07 18:07</span>
          <span class="news-item-title">上海市委主要负责同志职务调整</span>
          <span class="news-value-point">💡 新华社北京12月7日电#8195;日前，中共中央决定：张国清同志兼任上海市委委员、常委、书记</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-07/10744391.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社广东珠海12月7日电 题：第十六届中国航展开幕 “首展”“首飞”密集亮相" data-title="第十六届中国航展开幕 “首展”“首飞”密集亮相" data-date="12-07 18:05" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-07 18:05</span>
          <span class="news-item-title">第十六届中国航展开幕 “首展”“首飞”密集亮相</span>
          <span class="news-value-point">💡 中新社广东珠海12月7日电 题：第十六届中国航展开幕 “首展”“首飞”密集亮相</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-07/10744376.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京12月7日电 (记者 张素)5日至6日，第二届全国生态系统观测研究科学大会在北京召开，会上发布长期生态定位观测与通量观测的最新成果。" data-title="第二届全国生态系统观测研究科学大会召开 会上发布系列成果" data-date="12-07 17:52" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-07 17:52</span>
          <span class="news-item-title">第二届全国生态系统观测研究科学大会召开 会上发布系列成果</span>
          <span class="news-value-point">💡 中新网北京12月7日电 (记者 张素)5日至6日，第二届全国生态系统观测研究科学大会在北京召开，会上发布长期生态定位观测与通量观测的最新成果</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-07/10744290.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="科技日报讯 (记者张佳欣)澳大利亚墨尔本大学研究团队发现，人类活动导致的全球变暖，正在让2026年至2027年厄尔尼诺事件变得更强。研究显示，气候变化使此次强厄尔尼诺事件发生的可能性提高了约6倍。如果目前的预测成为现实，它可能成为有可靠观测记录以来最强的一次。相关研究发表于最新一期《环境研究快报》杂志。" data-title="人类活动导致的气候变化让厄尔尼诺更强" data-date="12-07 16:42" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-07 16:42</span>
          <span class="news-item-title">人类活动导致的气候变化让厄尔尼诺更强</span>
          <span class="news-value-point">💡 科技日报讯 (记者张佳欣)澳大利亚墨尔本大学研究团队发现，人类活动导致的全球变暖，正在让2026年至2027年厄尔尼诺事件变得更强</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-07/10744295.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网首尔12月7日电 (记者 金旭)当地时间7日上午，韩国总统李在明执政以来首次从位于青瓦台的总统官邸出发上班。" data-title="韩国总统李在明执政以来首次从青瓦台官邸上班" data-date="12-07 16:35" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-07 16:35</span>
          <span class="news-item-title">韩国总统李在明执政以来首次从青瓦台官邸上班</span>
          <span class="news-value-point">💡 中新网首尔12月7日电 (记者 金旭)当地时间7日上午，韩国总统李在明执政以来首次从位于青瓦台的总统官邸出发上班</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/06/us/politics/trump-tiktok-settlement-dc-makeover.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="政府将被告为和解联邦诉讼而支付的款项（包括来自TikTok的3亿美元）投入到总统在首都的宠爱项目。" data-title="Trump Administration Used $300 Million TikTok Settlement to Fund D.C. Makeover" data-date="12-07 16:24" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-07 16:24</span>
          <span class="news-item-title">特朗普政府动用与TikTok和解所得的3亿美元资金用于华盛顿特区的改造项目</span>
          <span class="news-item-title-en">Trump Administration Used $300 Million TikTok Settlement to Fund D.C. Makeover</span>
          <span class="news-value-point">💡 政府将被告为和解联邦诉讼而支付的款项（包括来自TikTok的3亿美元）投入到总统在首都的宠爱项目</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-07/10744285.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月7日电 据日本媒体报道，当地时间7日，在日本爱知县扶桑町一处铁路道口，开往中部国际机场的列车与一辆汽车发生碰撞事故。" data-title="日本爱知县一列车与汽车相撞致1人死亡" data-date="12-07 16:04" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-07 16:04</span>
          <span class="news-item-title">日本爱知县一列车与汽车相撞致1人死亡</span>
          <span class="news-value-point">💡 中新网12月7日电 据日本媒体报道，当地时间7日，在日本爱知县扶桑町一处铁路道口，开往中部国际机场的列车与一辆汽车发生碰撞事故</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-07/10744236.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社纽约12月7日电 (记者 王帆)中国驻纽约总领事馆6日对记者表示，高度重视维护领区中国公民安全与合法权益，密切关注中国公民梁杰财遇袭身亡案，强烈谴责暴力行为，对梁先生表示哀悼，对其家属表示诚挚慰问。希望美方依法公正处理案件，严惩肇事者。总领馆将应家属申请依法提供必要协助。" data-title="中国驻纽约总领馆：望美方公正处理梁杰财遇袭身亡案" data-date="12-07 15:32" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-07 15:32</span>
          <span class="news-item-title">中国驻纽约总领馆：望美方公正处理梁杰财遇袭身亡案</span>
          <span class="news-value-point">💡 中新社纽约12月7日电 (记者 王帆)中国驻纽约总领事馆6日对记者表示，高度重视维护领区中国公民安全与合法权益，密切关注中国公民梁杰财遇袭身亡案…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-07/10744177.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月7日电 综合消息：沙特阿拉伯首都利雅得地标性建筑费萨利亚塔当地时间6日遭也门胡塞武装无人机袭击，造成一定财产损失，未造成人员伤亡。" data-title="沙特利雅得地标性建筑遭也门胡塞武装无人机袭击" data-date="12-07 14:02" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-07 14:02</span>
          <span class="news-item-title">沙特利雅得地标性建筑遭也门胡塞武装无人机袭击</span>
          <span class="news-value-point">💡 中新社北京12月7日电 综合消息：沙特阿拉伯首都利雅得地标性建筑费萨利亚塔当地时间6日遭也门胡塞武装无人机袭击，造成一定财产损失，未造成人员伤亡</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-07/10744147.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月7日电 喀土穆消息：当地时间12月6日，苏丹卫生部门表示，该国目前已有14家制药厂恢复运营。与此同时，苏丹政府正在制定一项为期三年的战略，旨在重振该国因国内冲突而遭受重创的本土药品生产。" data-title="苏丹政府称14家因冲突被破坏的制药厂已恢复运营" data-date="12-07 13:42" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-07 13:42</span>
          <span class="news-item-title">苏丹政府称14家因冲突被破坏的制药厂已恢复运营</span>
          <span class="news-value-point">💡 中新社北京12月7日电 喀土穆消息：当地时间12月6日，苏丹卫生部门表示，该国目前已有14家制药厂恢复运营</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-07/10744141.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社马尼拉12月7日电 菲律宾植物工业局最新数据显示，截至11月19日，菲律宾今年大米进口量达到485万吨，创历史新高，较2024年创下的481万吨纪录增长近1%，较去年全年339万吨增长约43%。" data-title="厄尔尼诺冲击菲律宾水稻生产 大米进口量创历史新高" data-date="12-07 13:41" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-07 13:41</span>
          <span class="news-item-title">厄尔尼诺冲击菲律宾水稻生产 大米进口量创历史新高</span>
          <span class="news-value-point">💡 中新社马尼拉12月7日电 菲律宾植物工业局最新数据显示，截至11月19日，菲律宾今年大米进口量达到485万吨，创历史新高，较2024年创下的48…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-07/10744127.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月7日电 拉巴特消息：据当地媒体12月6日报道，摩洛哥南部西迪伊夫尼省当天发生一起长途客车倾覆事故，造成至少10人死亡、45人受伤，其中21人伤势严重。" data-title="摩洛哥南部发生客车倾覆致10人死亡" data-date="12-07 13:38" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-07 13:38</span>
          <span class="news-item-title">摩洛哥南部发生客车倾覆致10人死亡</span>
          <span class="news-value-point">💡 中新社北京12月7日电 拉巴特消息：据当地媒体12月6日报道，摩洛哥南部西迪伊夫尼省当天发生一起长途客车倾覆事故，造成至少10人死亡、45人受伤…</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/hdds/japanese-researchers-use-ai-to-discover-new-materials-for-60tb-hard-drives-in-just-14-experiments-machine-learning-sifts-480-combinations-for-over-3-tbit-in2-magnetic-media" target="_blank" rel="noopener" data-cat="keji" data-summary="人工智能如何帮助确定下一代硬盘的合适材料。" data-title="Japanese researchers use AI to discover new materials for 60TB+ hard drives in just 14 experiments" data-date="12-07 18:30" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-07 18:30</span>
          <span class="news-item-title">日本研究人员利用人工智能，仅通过14次实验就发现了用于60TB+硬盘的新材料</span>
          <span class="news-item-title-en">Japanese researchers use AI to discover new materials for 60TB+ hard drives in just 14 experiments</span>
          <span class="news-value-point">💡 人工智能如何帮助确定下一代硬盘的合适材料</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/038/238.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 7 日消息，一加现已在海外市场推出 OnePlus Pad Go 2r 平板，配备 12.61 英寸 2.4K 90Hz 屏幕，搭载联发科 Helio G200 Ultra 处理器，计划 12 月 16 日发售。据IT之家了解，这款平板搭载一块 12.61 英寸 LCD 屏幕，分辨率为 2400 × 1600，比例 3:2，像素密度 226 PPI，峰值亮度可达 720 尼特，刷新率 90Hz。同时，该平板配备联发科 Helio G200 Ultra 处理器，拥有 6GB 内存和 128GB 存储空间，支持 microSD 卡扩容和 4G LTE 移动数据网络。随机附赠 OnePlus Pad Go 2r Stylo 手写笔，支持 4096 级压感。此外，该平板拥有 11" data-title="一加推出 OnePlus Pad Go 2r 平板：联发科 Helio G200 Ultra 处理器、支持 4G 网络" data-date="12-07 18:17" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-07 18:17</span>
          <span class="news-item-title">一加推出 OnePlus Pad Go 2r 平板：联发科 Helio G200 Ultra 处理器、支持 4G 网络</span>
          <span class="news-value-point">💡 IT之家 12 月 7 日消息，一加现已在海外市场推出 OnePlus Pad Go 2r 平板，配备 12.61 英寸 2.4K 90Hz 屏…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/038/214.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 7 日消息，据韩国《电子新闻》12 月 7 日报道，imec 与三星电子、ASML、泛林研究的研究人员将于 12 月 15 日在美国旧金山举行的 IEDM 上发表论文，公布 High-NA EUV 单次曝光下 18nm 间距钌布线的电学验证结果。报道称，论文主题为 High-NA 单次图形化下的 DTCO 微缩，聚焦 18nm 间距钌直接刻蚀布线的电学验证，imec、三星电子、泛林研究与 ASML 的研究人员共同参与。据该报道，布线间距不断缩小时，0.33NA 的传统 EUV 难以一次成像，只能拆分为多重曝光，线距易出现轻微偏移且工艺更复杂；研究团队改用数值孔径提升至 0.55 的 High-NA EUV 完成单次曝光。团队试制了 1.2mm 长的 18nm 间距布线并做" data-title="imec 联合三星、ASML 用 High-NA EUV 单次曝光实现 18nm 间距钌布线" data-date="12-07 18:07" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-07 18:07</span>
          <span class="news-item-title">imec 联合三星、ASML 用 High-NA EUV 单次曝光实现 18nm 间距钌布线</span>
          <span class="news-value-point">💡 IT之家 12 月 7 日消息，据韩国《电子新闻》12 月 7 日报道，imec 与三星电子、ASML、泛林研究的研究人员将于 12 月 15 …</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/gpus/amds-upcoming-fsr-diamond-might-compete-with-dlss-5-amd-wants-to-give-gamers-affordable-photorealism-potentially-offering-neural-rendering-to-older-gpus" target="_blank" rel="noopener" data-cat="keji" data-summary="AMD 的 FSR Diamond 有可能与采用神经渲染技术的 DLSS 5 竞争；希望它不会像 DLSS 5 的第一印象那样糟糕。" data-title="AMD’s upcoming FSR Diamond might compete with DLSS 5" data-date="12-07 18:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-07 18:00</span>
          <span class="news-item-title">AMD 即将推出的 FSR Diamond 可能与 DLSS 5 竞争</span>
          <span class="news-item-title-en">AMD’s upcoming FSR Diamond might compete with DLSS 5</span>
          <span class="news-value-point">💡 AMD 的 FSR Diamond 有可能与采用神经渲染技术的 DLSS 5 竞争</span>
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
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cj20q3nvp01xo/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="keji" data-summary="印度砸千亿及高端人才拼芯片自主，工厂动工、补贴加码，却仍难追上台积电与三星的技术领先，专家表示。" data-title="印度的芯片制造雄心正在起飞 能追上台湾或韩国吗？" data-date="12-07 15:44" data-source="BBC">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-07 15:44</span>
          <span class="news-item-title">印度的芯片制造雄心正在起飞 能追上台湾或韩国吗？</span>
          <span class="news-value-point">💡 印度砸千亿及高端人才拼芯片自主，工厂动工、补贴加码，却仍难追上台积电与三星的技术领先，专家表示</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/515731.html" target="_blank" rel="noopener" data-cat="keji" data-summary="抓紧时间，AI圈一年一度绝对不容错过的科技盛宴这周三就要来了！" data-title="就在周三！MEET2027就要来了！" data-date="12-07 15:26" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-07 15:26</span>
          <span class="news-item-title">就在周三！MEET2027就要来了！</span>
          <span class="news-value-point">💡 抓紧时间，AI圈一年一度绝对不容错过的科技盛宴这周三就要来了</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/515753.html" target="_blank" rel="noopener" data-cat="keji" data-summary="还有福利可以领取" data-title="中国电信的285B大模型正式发布！我们一口气测了7个场景" data-date="12-07 15:21" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-07 15:21</span>
          <span class="news-item-title">中国电信的285B大模型正式发布！我们一口气测了7个场景</span>
          <span class="news-value-point">💡 还有福利可以领取</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/515687.html" target="_blank" rel="noopener" data-cat="keji" data-summary="奥特曼：我根本没派活" data-title="离谱！奥特曼的个人Agent开始主动刷新数学世界纪录了…" data-date="12-07 14:21" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-07 14:21</span>
          <span class="news-item-title">离谱！奥特曼的个人Agent开始主动刷新数学世界纪录了…</span>
          <span class="news-value-point">💡 奥特曼：我根本没派活</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/515669.html" target="_blank" rel="noopener" data-cat="keji" data-summary="模型、数据、训练框架都开源了" data-title="百万美金“掀翻”大模型牌桌！这家AI初创让搞模型不再是大厂专利" data-date="12-07 12:55" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-07 12:55</span>
          <span class="news-item-title">百万美金“掀翻”大模型牌桌！这家AI初创让搞模型不再是大厂专利</span>
          <span class="news-value-point">💡 模型、数据、训练框架都开源了</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/515661.html" target="_blank" rel="noopener" data-cat="keji" data-summary="大规模回环DiT视频生成模型即将发布" data-title="从looped到回环：脸谱心智发布回环模型基准LoopBench" data-date="12-07 11:48" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-07 11:48</span>
          <span class="news-item-title">从looped到回环：脸谱心智发布回环模型基准LoopBench</span>
          <span class="news-value-point">💡 大规模回环DiT视频生成模型即将发布</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/06/attorney-general-todd-blanche-doesnt-think-nvidia-committed-any-crimes/" target="_blank" rel="noopener" data-cat="keji" data-summary="美国司法部长在多个周日新闻节目中出面为英伟达辩护。" data-title="Attorney General Todd Blanche doesn’t think Nvidia committed any crimes" data-date="12-07 04:29" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-07 04:29</span>
          <span class="news-item-title">总检察长Todd Blanche认为Nvidia没有犯下任何罪行</span>
          <span class="news-item-title-en">Attorney General Todd Blanche doesn’t think Nvidia committed any crimes</span>
          <span class="news-value-point">💡 美国司法部长在多个周日新闻节目中出面为英伟达辩护</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/06/us/politics/for-trump-bipartisan-eruption-over-huang-underscores-painful-new-reality.html" target="_blank" rel="noopener" data-cat="keji" data-summary="这位习惯于主导辩论走向的总统误判了英伟达丑闻的政治影响，正在中期选举后的华盛顿体会到自己权力的局限性。" data-title="For Trump, Bipartisan Eruption Over Huang Underscores Painful New Reality" data-date="12-07 03:53" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-07 03:53</span>
          <span class="news-item-title">对特朗普而言，两党就黄晓松一事爆发争论凸显了令人痛苦的新现实</span>
          <span class="news-item-title-en">For Trump, Bipartisan Eruption Over Huang Underscores Painful New Reality</span>
          <span class="news-value-point">💡 这位习惯于主导辩论走向的总统误判了英伟达丑闻的政治影响，正在中期选举后的华盛顿体会到自己权力的局限性</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/ai-artificial-intelligence/1051081/apple-ai-agent-app-store" target="_blank" rel="noopener" data-cat="keji" data-summary="我们知道，苹果正在争分夺秒地将Siri打造成一个具备完全自主性的AI聊天机器人，并正努力将其与第三方服务整合。此前有传言称，这些第三方扩展功能可能会在App Store中拥有自己的专区。但最新的……" data-title="Apple could build an App Store for AI agents" data-date="12-07 03:11" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-07 03:11</span>
          <span class="news-item-title">苹果公司可以为人工智能代理构建一个App Store</span>
          <span class="news-item-title-en">Apple could build an App Store for AI agents</span>
          <span class="news-value-point">💡 我们知道，苹果正在争分夺秒地将Siri打造成一个具备完全自主性的AI聊天机器人，并正努力将其与第三方服务整合</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13621096/philippe-clement-norwich-confirm-head-coach-has-returned-to-belgium-to-begin-period-of-medical-leave" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="诺维奇已确认主教练菲利普·克莱门特已开始休病假。" data-title="Norwich boss Clement takes medical leave as health tests continue in Belgium" data-date="12-07 18:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-07 18:00</span>
          <span class="news-item-title">诺维奇主帅克莱门特在比利时接受进一步健康检查期间休病假</span>
          <span class="news-item-title-en">Norwich boss Clement takes medical leave as health tests continue in Belgium</span>
          <span class="news-value-point">💡 诺维奇已确认主教练菲利普·克莱门特已开始休病假</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13612835/stoke-city-mark-robins-potters-in-championship-promotion-race-is-this-finally-the-season-they-secure-premier-league-return" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="从英超联赛降级后重返英超是一项极具挑战性的任务。但这并非不可能。" data-title="Stoke have won the most league games in top four divisions - is this their season?" data-date="12-07 18:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-07 18:00</span>
          <span class="news-item-title">斯托克城在英格兰足球联赛前四级别中赢得了最多的联赛场次——这是他们的赛季吗？</span>
          <span class="news-item-title-en">Stoke have won the most league games in top four divisions - is this their season?</span>
          <span class="news-value-point">💡 从英超联赛降级后重返英超是一项极具挑战性的任务</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13576553/ref-watch-premier-league-weekend-reaction-live-dermot-gallagher-assesses-the-big-refereeing-decisions" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Send in your questions for Ref Watch at 11am!" data-title="Send in your questions for Ref Watch at 11am!" data-date="12-07 15:35" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-07 15:35</span>
          <span class="news-item-title">请在上午 11 点前将您的问题发送给“裁判观察”！</span>
          <span class="news-item-title-en">Send in your questions for Ref Watch at 11am!</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c9n70jpnvkyvo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="《今日焦点赛》的评论员丹尼·墨菲解释了为什么托特纳姆热刺在周日与阿森纳的平局中表现如此鼓舞人心，让球员和球迷都感到振奋。" data-title="&#39;We know what they&#39;re capable of now&#39; - can Spurs push for Champions League?" data-date="12-07 07:27" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-07 07:27</span>
          <span class="news-item-title">“我们现在知道他们的实力了”——热刺能冲击欧冠吗？</span>
          <span class="news-item-title-en">'We know what they're capable of now' - can Spurs push for Champions League?</span>
          <span class="news-value-point">💡 《今日焦点赛》的评论员丹尼·墨菲解释了为什么托特纳姆热刺在周日与阿森纳的平局中表现如此鼓舞人心，让球员和球迷都感到振奋</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cwq6ej2d6qmno?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在本赛季英超联赛的每一轮比赛之后，特洛伊·迪尼（ Troy Deeney ）都给了我们本周最佳球队。你同意他的选择吗？" data-title="Who has made Troy&#39;s Premier League team of the week?" data-date="12-07 06:06" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-07 06:06</span>
          <span class="news-item-title">谁入选了特洛伊本周的英超联赛球队？</span>
          <span class="news-item-title-en">Who has made Troy's Premier League team of the week?</span>
          <span class="news-value-point">💡 在本赛季英超联赛的每一轮比赛之后，特洛伊·迪尼（ Troy Deeney ）都给了我们本周最佳球队</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/crx20epv4p14o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在一段非比寻常的娱乐时期之后，英超联赛正在恢复正常状态，但阿森纳与托特纳姆热刺的平局证明，枪手仍然是需要被击败的球队。" data-title="Extraordinary era is over - but Arsenal set pace in throwback season" data-date="12-07 05:31" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-07 05:31</span>
          <span class="news-item-title">非凡的时代已经结束，但阿森纳在复古的赛季中领跑</span>
          <span class="news-item-title-en">Extraordinary era is over - but Arsenal set pace in throwback season</span>
          <span class="news-value-point">💡 在一段非比寻常的娱乐时期之后，英超联赛正在恢复正常状态，但阿森纳与托特纳姆热刺的平局证明，枪手仍然是需要被击败的球队</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13620946/gary-neville-says-man-utd-fan-protest-will-go-down-in-history-and-must-have-had-an-impact-on-owners" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="加里·内维尔表示，曼联球迷的抗议“对俱乐部高层来说一定很重要”，并认为卡灵顿的场面将“载入史册”。" data-title="Gary Neville on Man Utd fan protest" data-date="12-07 05:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-07 05:30</span>
          <span class="news-item-title">加里·内维尔谈曼联球迷抗议活动</span>
          <span class="news-item-title-en">Gary Neville on Man Utd fan protest</span>
          <span class="news-value-point">💡 加里·内维尔表示，曼联球迷的抗议“对俱乐部高层来说一定很重要”，并认为卡灵顿的场面将“载入史册”</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13620989/arsenal-boss-mikel-arteta-defends-gunners-five-match-winless-run-amid-calls-for-signings-in-january-transfer-window" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在英超卫冕冠军阿森纳与托特纳姆热刺1-1战平后，米克尔·阿尔特塔为阿森纳五场不胜的纪录进行了辩护，他说：“请告诉我欧洲哪支球队在12月前只输过一场比赛。”" data-title="Arteta defends Arsenal&#39;s winless run amid calls for January signings" data-date="12-07 05:15" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-07 05:15</span>
          <span class="news-item-title">阿尔特塔在外界呼吁阿森纳在1月签下新援之际为球队的连败纪录辩护</span>
          <span class="news-item-title-en">Arteta defends Arsenal's winless run amid calls for January signings</span>
          <span class="news-value-point">💡 在英超卫冕冠军阿森纳与托特纳姆热刺1-1战平后，米克尔·阿尔特塔为阿森纳五场不胜的纪录进行了辩护，他说：“请告诉我欧洲哪支球队在12月前只输过一…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025489/tottenham-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Spurs latest: De Zerbi apologises to Arteta over celebrations" data-title="Spurs latest: De Zerbi apologises to Arteta over celebrations" data-date="12-07 04:20" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-07 04:20</span>
          <span class="news-item-title">热刺最新消息：德泽尔比就庆祝行为向阿尔特塔道歉</span>
          <span class="news-item-title-en">Spurs latest: De Zerbi apologises to Arteta over celebrations</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13620960/spurs-1-1-arsenal-jamie-redknapp-says-tottenham-behaving-like-a-big-club-as-roberto-de-zerbi-sees-signs-of-a-top-team" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="杰米·雷德克纳普表示，在北伦敦德比中与阿森纳1-1战平后，托特纳姆热刺“开始表现得像一支豪门俱乐部”。" data-title="Redknapp: Spurs starting to behave like a big club" data-date="12-07 03:50" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-07 03:50</span>
          <span class="news-item-title">雷德克纳普：热刺开始表现得像一支豪门球队</span>
          <span class="news-item-title-en">Redknapp: Spurs starting to behave like a big club</span>
          <span class="news-value-point">💡 杰米·雷德克纳普表示，在北伦敦德比中与阿森纳1-1战平后，托特纳姆热刺“开始表现得像一支豪门俱乐部”</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13620960/spurs-1-1-arsenal-jamie-redknapp-says-tottenham-behaving-like-a-big-club-as-roberto-de-zerbi-sees-signs-of-a-top-team" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="杰米·雷德克纳普表示，在北伦敦德比中与阿森纳1-1战平后，托特纳姆热刺“开始表现得像一支豪门俱乐部”。" data-title="Redknapp: Spurs starting to behave like a big club" data-date="12-07 03:50" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-07 03:50</span>
          <span class="news-item-title">雷德克纳普：热刺开始表现得像一支豪门球队</span>
          <span class="news-item-title-en">Redknapp: Spurs starting to behave like a big club</span>
          <span class="news-value-point">💡 杰米·雷德克纳普表示，在北伦敦德比中与阿森纳1-1战平后，托特纳姆热刺“开始表现得像一支豪门俱乐部”</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025499/man-city-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Man City latest: Mancini claims to &#39;not have problem&#39; as judgement names him 325 times" data-title="Man City latest: Mancini claims to &#39;not have problem&#39; as judgement names him 325 times" data-date="12-07 03:45" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-07 03:45</span>
          <span class="news-item-title">曼城最新消息：曼奇尼声称“没有问题”，尽管判决书提到了他325次</span>
          <span class="news-item-title-en">Man City latest: Mancini claims to 'not have problem' as judgement names him 325 times</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025486/arsenal-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Arsenal latest: Arteta says Gunners creating more chances but stats say otherwise" data-title="Arsenal latest: Arteta says Gunners creating more chances but stats say otherwise" data-date="12-07 03:42" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-07 03:42</span>
          <span class="news-item-title">阿森纳最新消息：阿尔特塔表示枪手创造了更多机会，但统计数据却显示并非如此</span>
          <span class="news-item-title-en">Arsenal latest: Arteta says Gunners creating more chances but stats say otherwise</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c94gndrd8dmzo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="纽卡斯尔后卫阿马尔·德迪奇（Amar Dedic）在替补上场后遭遇了噩梦般的第一场泰恩-威尔德比战，他在被罚下场前造成了一粒点球。" data-title="&#39;Brainless and unprofessional&#39; - Dedic sorry for 154 seconds of chaos" data-date="12-07 03:26" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-07 03:26</span>
          <span class="news-item-title">“愚蠢且不专业”——Dedic为154秒的混乱道歉</span>
          <span class="news-item-title-en">'Brainless and unprofessional' - Dedic sorry for 154 seconds of chaos</span>
          <span class="news-value-point">💡 纽卡斯尔后卫阿马尔·德迪奇（Amar Dedic）在替补上场后遭遇了噩梦般的第一场泰恩-威尔德比战，他在被罚下场前造成了一粒点球</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cxlyldv7dmj7o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="新文件显示，在收到英超联赛对其指控的初步裁定后，曼城在夏季完成了五名球员的签约，总价值达4.2亿英镑。" data-title="Man City spent £420m on players after learning of charges verdict" data-date="12-07 03:23" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-07 03:23</span>
          <span class="news-item-title">曼城在获悉指控裁决后斥资 4.2 亿英镑购入球员</span>
          <span class="news-item-title-en">Man City spent £420m on players after learning of charges verdict</span>
          <span class="news-value-point">💡 新文件显示，在收到英超联赛对其指控的初步裁定后，曼城在夏季完成了五名球员的签约，总价值达4.2亿英镑</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-07/10744401.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="为推进全国中小学利用购买校服谋利问题专项整治，教育部建设的全国中小学校服信息服务平台日前上线运行，以信息化手段强化智慧监管和源头治理。" data-title="全国中小学校服信息服务平台上线" data-date="12-07 18:30" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-07 18:30</span>
          <span class="news-item-title">全国中小学校服信息服务平台上线</span>
          <span class="news-value-point">💡 为推进全国中小学利用购买校服谋利问题专项整治，教育部建设的全国中小学校服信息服务平台日前上线运行，以信息化手段强化智慧监管和源头治理</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/038/205.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 7 日消息，东风汽车研发总院今日发文宣布，11 月 30 日，东风汽车研发总院倾转旋翼 eVTOL（IT之家注：电动垂直起降飞行器）缩比验证机在南京试飞场完成工程首飞。据介绍，本次飞行验证了项目气动布局方案和结构设计方案的可行性，初步验证了飞控方案的可靠性，标志着该验证机正式由地面试验阶段转入飞行验证阶段。官方表示，验证机完成工程首飞，标志着项目团队掌握了分布式电推进 + V 型尾翼气动布局方案的设计能力、翼面集中大载荷结构强度方案的设计能力，初步掌握了分布式电推进飞控方案的设计能力，并且打通了从概念设计、系统集成到飞行验证的全流程，为全尺寸样机研发打下技术基础。该验证机有以下特点：起降灵活。起降时采用多旋翼模式，不需要跑道，一块空地即可起降，适合短途运输，也契合“先郊后" data-title="东风汽车 eVTOL 缩比验证机完成工程首飞，转入飞行验证阶段" data-date="12-07 18:05" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-07 18:05</span>
          <span class="news-item-title">东风汽车 eVTOL 缩比验证机完成工程首飞，转入飞行验证阶段</span>
          <span class="news-value-point">💡 IT之家 12 月 7 日消息，东风汽车研发总院今日发文宣布，11 月 30 日，东风汽车研发总院倾转旋翼 eVTOL（IT之家注：电动垂直起降…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-07/10744389.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新社福州12月7日电 (郑江洛)据福州港客运站7日通报，福州马尾至马祖“小三通”客运航线8日将双向停航。" data-title="福建将迎强冷空气  “两马”航线8日双向停航" data-date="12-07 18:00" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-07 18:00</span>
          <span class="news-item-title">福建将迎强冷空气  “两马”航线8日双向停航</span>
          <span class="news-value-point">💡 中新社福州12月7日电 (郑江洛)据福州港客运站7日通报，福州马尾至马祖“小三通”客运航线8日将双向停航</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-07/10744385.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网北京12月7日电 (记者 贾天勇)记者从中国铁路北京局集团有限公司(以下简称：国铁北京局)获悉：12月5日至7日凌晨，京津冀地区出现大范围强降雪天气，其中北京、天津、石家庄、张家口等多地迎来中到大雪天气，局地出现暴雪。国铁北京局各系统各单位以雪为令、迅速响应，全力以赴除雪保畅通，加强线路设备检查和旅客运输组织，确保了本轮降雪天气期间运输秩序安全平稳。" data-title="国铁北京局全力以赴除雪保畅通" data-date="12-07 17:59" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-07 17:59</span>
          <span class="news-item-title">国铁北京局全力以赴除雪保畅通</span>
          <span class="news-value-point">💡 中新网北京12月7日电 (记者 贾天勇)记者从中国铁路北京局集团有限公司(以下简称：国铁北京局)获悉：12月5日至7日凌晨，京津冀地区出现大范围…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-07/10744392.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中国天气网讯 今天(12月7日)是大雪节气第一天，一场应景的大范围雨雪准时到货。" data-title="南方12月的“夏日”将终结，30℃跌至不足10℃只要两天！" data-date="12-07 17:58" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-07 17:58</span>
          <span class="news-item-title">南方12月的“夏日”将终结，30℃跌至不足10℃只要两天！</span>
          <span class="news-value-point">💡 中国天气网讯 今天(12月7日)是大雪节气第一天，一场应景的大范围雨雪准时到货</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/038/199.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 7 日消息，据“HarmonyOS 开发者技术”公众号今日发文，宣布开源鸿蒙转译研发工作台，将 Android 应用迁移至鸿蒙的人力投入节省约 80%，单需求还原度约 95%。据文章介绍，Android 功能迁移至鸿蒙时，接口组装逻辑、页面状态、换肤规则等信息分散在代码与文档中，前期调研梳理耗时较长；工作台把资料检索、源码解析与转译开发收拢到同一平台，同时支持驻场开发落地与专职开发复核校验。工作台提供四项能力：AI 员工：支持文字提问、截图粘贴、文件与视频上传，也可直接引用 Android 或鸿蒙类名，回答时结合当前项目、历史消息与选中资料，并回带相关来源；转译台：把需求交给 Harness 分阶段执行，依次完成需求与方案整理、编码、自测、构建和设备验收，失败或未完成项保" data-title="酷狗开源鸿蒙转译研发工作台，Android 迁移人力投入节省约 80%" data-date="12-07 17:56" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-07 17:56</span>
          <span class="news-item-title">酷狗开源鸿蒙转译研发工作台，Android 迁移人力投入节省约 80%</span>
          <span class="news-value-point">💡 IT之家 12 月 7 日消息，据“HarmonyOS 开发者技术”公众号今日发文，宣布开源鸿蒙转译研发工作台，将 Android 应用迁移至鸿…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-07/10744384.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网大兴安岭12月7日电 (白玉 孙富国)12月7日，素有“中国最冷小镇”之称的黑龙江省大兴安岭呼中区，最低气温达-39.7℃，迎来今冬首轮极寒天气，林海大地冰封雪裹，正式进入速冻模式。" data-title="最低气温达-39.7℃！“中国最冷小镇”呼中进入“速冻模式”" data-date="12-07 17:56" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-07 17:56</span>
          <span class="news-item-title">最低气温达-39.7℃！“中国最冷小镇”呼中进入“速冻模式”</span>
          <span class="news-value-point">💡 中新网大兴安岭12月7日电 (白玉 孙富国)12月7日，素有“中国最冷小镇”之称的黑龙江省大兴安岭呼中区，最低气温达-39.7℃，迎来今冬首轮极…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-07/10744381.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网丽水12月7日电(周健 贺坤 董嘉骐)山路蜿蜒、村落分散，浙江丽水景宁畲族自治县近半数建制村地处高山远山，民众下山出行曾是难题。近年来，景宁以城乡公交一体化改革为抓手，推行“固定班次+预约响应”模式，统筹公交、物流、快递运力，同步发展客货邮融合，以精细化举措打通山区民众出行与物流“最后一公里”。" data-title="（乡村行·看振兴）浙江交通观察：穿梭畲乡群山 小巴载起山间共富烟火" data-date="12-07 17:55" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-07 17:55</span>
          <span class="news-item-title">（乡村行·看振兴）浙江交通观察：穿梭畲乡群山 小巴载起山间共富烟火</span>
          <span class="news-value-point">💡 中新网丽水12月7日电(周健 贺坤 董嘉骐)山路蜿蜒、村落分散，浙江丽水景宁畲族自治县近半数建制村地处高山远山，民众下山出行曾是难题</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/038/198.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="这台手机的颜值，“转”一下才更能 Get。vivo S70 旗舰版雪地精灵开箱。 点击关注IT之家B站账号" data-title="【视频】这台手机的颜值，“转”一下才更能 Get，vivo S70 旗舰版雪地精灵开箱" data-date="12-07 17:53" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-07 17:53</span>
          <span class="news-item-title">【视频】这台手机的颜值，“转”一下才更能 Get，vivo S70 旗舰版雪地精灵开箱</span>
          <span class="news-value-point">💡 这台手机的颜值，“转”一下才更能 Get</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-07/10744363.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网12月7日电 据中央气象台网站消息，农业农村部和中国气象局2026年12月7日联合发布油菜冻害风险预警：受较强冷空气影响，预计12月9-10日、13-16日，中东部将有大范围降温雨雪过程，最低气温0°C线将南压至淮河以南至湖北中部、湖南北部、贵州东部一带，湖北、安徽中南部、江苏中部、湖南北部、贵州东部等地晚弱苗油菜冻害风险较高。" data-title="农业农村部和中国气象局联合发布油菜冻害风险预警" data-date="12-07 17:53" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-07 17:53</span>
          <span class="news-item-title">农业农村部和中国气象局联合发布油菜冻害风险预警</span>
          <span class="news-value-point">💡 中新网12月7日电 据中央气象台网站消息，农业农村部和中国气象局2026年12月7日联合发布油菜冻害风险预警：受较强冷空气影响，预计12月9-1…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-07/10744377.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网宜昌12月7日电 题：湖北兴山：水上公路飘橙香 风景变 “钱景”" data-title="（乡村行·看振兴）湖北兴山：水上公路飘橙香 风景变“钱景”" data-date="12-07 17:50" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-07 17:50</span>
          <span class="news-item-title">（乡村行·看振兴）湖北兴山：水上公路飘橙香 风景变“钱景”</span>
          <span class="news-value-point">💡 中新网宜昌12月7日电 题：湖北兴山：水上公路飘橙香 风景变 “钱景”</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/038/196.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 7 日消息，荣耀全球首席营销官关海涛公布了荣耀 Magic9 Pro Max 手机全新配色“幸运红”。关海涛表示，感受到了大家的期待，很快见。他还在评论区确认，元旦前这款手机将上架。据IT之家此前报道，荣耀 Magic9 Pro Max 手机于 9 月 28 日发布，搭载高通第六代骁龙 8 超级至尊版芯片，售价 6499 元起。▲ IT之家开箱：荣耀 Magic9 Pro Max“苔青”配色该机配备 6.8 英寸新一代至臻黑钻屏，后置 2 亿阿莱云台级主摄、2 亿阿莱超夜神长焦，内置 8800mAh 新一代青海湖刀片电池，支持 100W 有线快充、80W 无线快充、50W 无线车充。此外，该机还配备行业唯一同时拥有 3D 人脸识别 +3D 超声波指纹识别，支持 IP68/" data-title="本月亮相：荣耀 Magic9 Pro Max 手机全新配色“幸运红”公布" data-date="12-07 17:49" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-07 17:49</span>
          <span class="news-item-title">本月亮相：荣耀 Magic9 Pro Max 手机全新配色“幸运红”公布</span>
          <span class="news-value-point">💡 IT之家 12 月 7 日消息，荣耀全球首席营销官关海涛公布了荣耀 Magic9 Pro Max 手机全新配色“幸运红”</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-07/10744375.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网陕西榆林12月7日电 (梅镱泷 刘雷)记者7日从陕西交控服务管理集团获悉，榆林地区普降大雪，辖区高速路面与服务区场区内积雪快速堆积，道路通行风险陡增，部分车辆滞留在服务区。当地各高速服务区第一时间启动雨雪冰冻天气应急预案，统筹推进除雪保通、秩序管控、暖心志愿服务各项工作，在风雪中守护司乘人员的平安出行路。" data-title="陕西榆林开展高速除雪保通作业 为滞留司乘人员提供餐食等服务" data-date="12-07 17:48" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-07 17:48</span>
          <span class="news-item-title">陕西榆林开展高速除雪保通作业 为滞留司乘人员提供餐食等服务</span>
          <span class="news-value-point">💡 中新网陕西榆林12月7日电 (梅镱泷 刘雷)记者7日从陕西交控服务管理集团获悉，榆林地区普降大雪，辖区高速路面与服务区场区内积雪快速堆积，道路通…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/entertainment/1051110/beyond-the-spider-verses-first-trailer-asks-what-makes-miles-a-hero" target="_blank" rel="noopener" data-cat="zonghe" data-summary="《蜘蛛侠：超越蜘蛛宇宙》的首支预告片已经发布，但它并没有将重点放在电影中庞大的蜘蛛侠多元宇宙上，而是更关注迈尔斯·莫拉莱斯与自己相遇时会发生什么。这部预告片紧随一部预告片之后。" data-title="Beyond the Spider-Verse’s first trailer asks what makes Miles a hero" data-date="12-07 17:00" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-07 17:00</span>
          <span class="news-item-title">《蜘蛛侠：纵横宇宙》的首支预告片提出了一个问题：是什么让迈尔斯成为英雄？</span>
          <span class="news-item-title-en">Beyond the Spider-Verse’s first trailer asks what makes Miles a hero</span>
          <span class="news-value-point">💡 《蜘蛛侠：超越蜘蛛宇宙》的首支预告片已经发布，但它并没有将重点放在电影中庞大的蜘蛛侠多元宇宙上，而是更关注迈尔斯·莫拉莱斯与自己相遇时会发生什么</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/darts/news/12040/13619918/sky-sports-teams-up-with-percival-to-launch-unisex-darts-inspired-fashion-collection-fronted-by-luke-humphries-fallon-sherrock-emma-paton" target="_blank" rel="noopener" data-cat="zonghe" data-summary="在2026/27赛季世界飞镖锦标赛开幕前夕，Sky Sports与英国男装品牌Percival联手推出全新中性服装系列，为飞镖运动注入现代时尚气息。" data-title="Sky Sports teams up with Percival to launch darts-inspired fashion collection" data-date="12-07 17:00" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-07 17:00</span>
          <span class="news-item-title">Sky Sports与Percival合作推出以飞镖为灵感的时尚系列</span>
          <span class="news-item-title-en">Sky Sports teams up with Percival to launch darts-inspired fashion collection</span>
          <span class="news-value-point">💡 在2026/27赛季世界飞镖锦标赛开幕前夕，Sky Sports与英国男装品牌Percival联手推出全新中性服装系列，为飞镖运动注入现代时尚气…</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-07 18:38（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
