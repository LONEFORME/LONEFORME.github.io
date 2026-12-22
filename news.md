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
      <span>2026-12-22 23:13 抓取更新</span>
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
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×21 · 天空体育×14</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.chinanews.com.cn/gn/2026/12-22/10753194.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月22日电 中共中央政治局委员、外交部长王毅22日应约同欧盟外交与安全政策高级代表卡拉斯通电话。" data-title="王毅同欧盟外交与安全政策高级代表卡拉斯通电话" data-date="12-22 22:21" data-source="中国新闻网">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
        <span class="hero-featured-date">🕒 12-22 22:21</span>
      </div>
      <h2 class="hero-featured-title">王毅同欧盟外交与安全政策高级代表卡拉斯通电话</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.ithome.com/1/045/961.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 22 日消息，OpenAI 今天宣布，公司将在加拿大多伦多成立办公室。这家公司此前已在伦敦、新加坡等地设立办事处，拓展全球业务布局。OpenAI 称其将大幅扩充多伦多研究团队，创造新的就业岗位，让更多加拿大人有机会在本国发展 AI 职业履历。IT之家注意到，OpenAI 表示，加拿大目前已成为其全球 API 开发者数量排名前十的市场。业务合作方面，加拿大零售商 Loblaw 利用 OpenAI 的模型开发 Robin 助手，帮助门店经理管理库存。毕马威加拿大已向超过 3000 名员工部署 ChatGPT 企业版。此外，OpenAI 还将与加拿大本地新闻网络 Village Media 合作，让人们获取可信赖的本地信息。" data-title="OpenAI 将在加拿大多伦多开设办公室，大幅扩充当地团队" data-date="12-22 22:49" data-source="IT之家">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-cn">🇨🇳 IT之家</span>
      </div>
      <p class="hero-sub-title">OpenAI 将在加拿大多伦多开设办公室，大幅扩充当地团队</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/football/live-blog/12040/13279316/nottingham-forest-transfers-latest-news-rumours-and-gossip-live-updates-goals-and-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Forest latest: Norwich loan offer for goalkeeper turned down" data-title="Forest latest: Norwich loan offer for goalkeeper turned down" data-date="12-22 22:45" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">Forest latest: Norwich loan offer for goalkeeper turned down</p>
    </a>
    <a class="hero-sub-card" href="https://www.chinanews.com.cn/sh/2026/12-22/10753207.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="想给产品做个样机，去深圳；想见供应商，周末坐高铁去宁波。" data-title="美国“数字游民”为何把中国排第一？" data-date="12-22 23:12" data-source="中国新闻网">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
      </div>
      <p class="hero-sub-title">美国“数字游民”为何把中国排第一？</p>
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
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-22/10753194.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月22日电 中共中央政治局委员、外交部长王毅22日应约同欧盟外交与安全政策高级代表卡拉斯通电话。" data-title="王毅同欧盟外交与安全政策高级代表卡拉斯通电话" data-date="12-22 22:21" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-22 22:21</span>
          <span class="news-item-title">王毅同欧盟外交与安全政策高级代表卡拉斯通电话</span>
          <span class="news-value-point">💡 中新社北京12月22日电 中共中央政治局委员、外交部长王毅22日应约同欧盟外交与安全政策高级代表卡拉斯通电话</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-22/10753130.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京12月22日电 (记者 孙自法)以“两弹一星”元勋郭永怀命名的奖学金2026年迎来设立35周年，中国科学院力学研究所(力学所)12月22日下午在北京举办专题纪念活动，以献花、主题报告和座谈交流的形式，缅怀郭永怀、李佩夫妇，纪念并回顾郭永怀奖学金设立35周年的历程。" data-title="郭永怀奖学金设立35周年 中国科学院力学所举办专题纪念活动" data-date="12-22 22:12" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-22 22:12</span>
          <span class="news-item-title">郭永怀奖学金设立35周年 中国科学院力学所举办专题纪念活动</span>
          <span class="news-value-point">💡 中新网北京12月22日电 (记者 孙自法)以“两弹一星”元勋郭永怀命名的奖学金2026年迎来设立35周年，中国科学院力学研究所(力学所)12月2…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-22/10753193.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="新华社北京12月22日电#8195;中共中央政治局委员、外交部长王毅22日应约同欧盟外交与安全政策高级代表卡拉斯通电话。" data-title="王毅同欧盟外交与安全政策高级代表卡拉斯通电话" data-date="12-22 22:07" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-22 22:07</span>
          <span class="news-item-title">王毅同欧盟外交与安全政策高级代表卡拉斯通电话</span>
          <span class="news-value-point">💡 新华社北京12月22日电#8195;中共中央政治局委员、外交部长王毅22日应约同欧盟外交与安全政策高级代表卡拉斯通电话</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-22/10753182.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网银川12月22日电(记者 于晶)12月22日，记者从宁夏官方获悉，《宁夏回族自治区种子条例》经自治区人大常委会会议表决通过，将于2027年1月1日起施行。条例首次把草种与农作物、林木种子置于同等管理地位，宁夏由此成为全国第三个实现草种一体化法治管理的省区，为乡土草种质资源保护、草种业创新发展提供刚性法律依据。" data-title="宁夏立法将草种纳入统一管理 筑牢生态与畜牧安全根基" data-date="12-22 22:06" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-22 22:06</span>
          <span class="news-item-title">宁夏立法将草种纳入统一管理 筑牢生态与畜牧安全根基</span>
          <span class="news-value-point">💡 中新网银川12月22日电(记者 于晶)12月22日，记者从宁夏官方获悉，《宁夏回族自治区种子条例》经自治区人大常委会会议表决通过，将于2027年…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-22/10753162.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京12月22日电 (记者 孙自法)记者12月22日从中国科学院获悉，该院已启动天文领域科研联合体建设试点。" data-title="中国科学院启动天文领域科研联合体建设试点" data-date="12-22 21:58" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-22 21:58</span>
          <span class="news-item-title">中国科学院启动天文领域科研联合体建设试点</span>
          <span class="news-value-point">💡 中新网北京12月22日电 (记者 孙自法)记者12月22日从中国科学院获悉，该院已启动天文领域科研联合体建设试点</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-22/10753108.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="“春节将至，" data-title="《尺牍情深——习近平书信里的故事》第二集：《命运与共》" data-date="12-22 21:56" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-22 21:56</span>
          <span class="news-item-title">《尺牍情深——习近平书信里的故事》第二集：《命运与共》</span>
          <span class="news-value-point">💡 “春节将至，</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-22/10753131.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网东京12月22日电 日本《产经新闻》22日披露的下一财年日本防卫省预算案概要显示，2027财年日本防卫预算预计将超过13万亿日元，创历史新高。" data-title="日媒：日本2027财年防卫预算将创新高" data-date="12-22 21:08" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-22 21:08</span>
          <span class="news-item-title">日媒：日本2027财年防卫预算将创新高</span>
          <span class="news-value-point">💡 中新网东京12月22日电 日本《产经新闻》22日披露的下一财年日本防卫省预算案概要显示，2027财年日本防卫预算预计将超过13万亿日元，创历史新…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-22/10753126.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月22日电(燕新台)据台媒报道，台湾台南市山上区广济宫近日为已故的日本前首相安倍晋三设立铜像，多位民进党籍官员到场，宣称该铜像象征所谓“台日友谊”，遭到岛内舆论痛批。" data-title="台湾立起第二座安倍晋三铜像 民进党政客现身宣扬“台日友好”遭岛内痛批" data-date="12-22 21:01" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-22 21:01</span>
          <span class="news-item-title">台湾立起第二座安倍晋三铜像 民进党政客现身宣扬“台日友好”遭岛内痛批</span>
          <span class="news-value-point">💡 中新网12月22日电(燕新台)据台媒报道，台湾台南市山上区广济宫近日为已故的日本前首相安倍晋三设立铜像，多位民进党籍官员到场，宣称该铜像象征所谓…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-22/10753100.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网阿斯塔纳12月22日电 (记者 单璐)据阿斯塔纳首都新闻网22日报道，今年前三季度，在哈萨克斯坦首都阿斯塔纳接待的外国游客中，来自中国的游客数量增幅最为显著，同比增长32%。" data-title="哈媒：前三季度赴哈萨克斯坦首都的中国游客同比增长32%" data-date="12-22 19:57" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-22 19:57</span>
          <span class="news-item-title">哈媒：前三季度赴哈萨克斯坦首都的中国游客同比增长32%</span>
          <span class="news-value-point">💡 中新网阿斯塔纳12月22日电 (记者 单璐)据阿斯塔纳首都新闻网22日报道，今年前三季度，在哈萨克斯坦首都阿斯塔纳接待的外国游客中，来自中国的游…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/22/business/ai-chips-export-us-china-eu-japan.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="Legislation awaiting President Trump’s approval would make it harder for countries to buy advanced American technology." data-title="U.S. Restrictions on A.I. Chips Draws Backlash From China, Europe and Japan" data-date="12-22 19:34" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-22 19:34</span>
          <span class="news-item-title">U.S. Restrictions on A.I. Chips Draws Backlash From China, Europe and Japan</span>
          <span class="news-value-point">💡 Legislation awaiting President Trump’s approval would make it harder for…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-22/10753025.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月22日电 综合消息：西班牙政府当地时间21日说，在今年7月大规模非法移民涌入该国北非“飞地”休达后，当地至今仍有近4000名无人陪伴的未成年非法移民滞留，情况令人担忧。西班牙其他地区不愿接收，而摩洛哥则未回应遣返请求。" data-title="近四千无人陪伴的未成年非法移民滞留西班牙“飞地”休达" data-date="12-22 19:33" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-22 19:33</span>
          <span class="news-item-title">近四千无人陪伴的未成年非法移民滞留西班牙“飞地”休达</span>
          <span class="news-value-point">💡 中新社北京12月22日电 综合消息：西班牙政府当地时间21日说，在今年7月大规模非法移民涌入该国北非“飞地”休达后，当地至今仍有近4000名无人…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-22/10753048.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="当地时间12月22日，塞尔维亚看守政府内务部长达契奇表示，该国军工厂爆炸事故已造成20人死亡。" data-title="塞尔维亚军工厂爆炸事故遇难人数升至20人" data-date="12-22 19:23" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-22 19:23</span>
          <span class="news-item-title">塞尔维亚军工厂爆炸事故遇难人数升至20人</span>
          <span class="news-value-point">💡 当地时间12月22日，塞尔维亚看守政府内务部长达契奇表示，该国军工厂爆炸事故已造成20人死亡</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-22/10753040.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="新华社平壤12月22日电(记者王天僚)据朝中社22日报道，朝鲜劳动党第九届中央委员会第三次扩大全会18日至21日在劳动党中央委员会本部举行。会议讨论了组织问题，推荐朱昌日为最高人民会议常任委员会委员长。" data-title="朱昌日被推荐为朝鲜最高人民会议常任委员会委员长" data-date="12-22 19:22" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-22 19:22</span>
          <span class="news-item-title">朱昌日被推荐为朝鲜最高人民会议常任委员会委员长</span>
          <span class="news-value-point">💡 新华社平壤12月22日电(记者王天僚)据朝中社22日报道，朝鲜劳动党第九届中央委员会第三次扩大全会18日至21日在劳动党中央委员会本部举行</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/22/us/politics/trump-pardons-black-inmates.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="The president’s criminal justice policies have helped many inmates. But his clemency decisions have favored the wealthy and well-connected." data-title="Amid Pardons for Trump Allies, Rejections for Long-Serving Black Inmates" data-date="12-22 18:00" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-22 18:00</span>
          <span class="news-item-title">Amid Pardons for Trump Allies, Rejections for Long-Serving Black Inmates</span>
          <span class="news-value-point">💡 The president’s criminal justice policies have helped many inmates. But …</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/22/us/politics/trump-red-cross-headquarters-sale.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="The group’s chief executive said the Red Cross had not been consulted before a report that its building would be sold to the Trump library foundation for $25 million." data-title="Red Cross Wants White House Meeting Over Sale of D.C. Headquarters" data-date="12-22 16:50" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-22 16:50</span>
          <span class="news-item-title">Red Cross Wants White House Meeting Over Sale of D.C. Headquarters</span>
          <span class="news-value-point">💡 The group’s chief executive said the Red Cross had not been consulted be…</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.ithome.com/1/045/961.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 22 日消息，OpenAI 今天宣布，公司将在加拿大多伦多成立办公室。这家公司此前已在伦敦、新加坡等地设立办事处，拓展全球业务布局。OpenAI 称其将大幅扩充多伦多研究团队，创造新的就业岗位，让更多加拿大人有机会在本国发展 AI 职业履历。IT之家注意到，OpenAI 表示，加拿大目前已成为其全球 API 开发者数量排名前十的市场。业务合作方面，加拿大零售商 Loblaw 利用 OpenAI 的模型开发 Robin 助手，帮助门店经理管理库存。毕马威加拿大已向超过 3000 名员工部署 ChatGPT 企业版。此外，OpenAI 还将与加拿大本地新闻网络 Village Media 合作，让人们获取可信赖的本地信息。" data-title="OpenAI 将在加拿大多伦多开设办公室，大幅扩充当地团队" data-date="12-22 22:49" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-22 22:49</span>
          <span class="news-item-title">OpenAI 将在加拿大多伦多开设办公室，大幅扩充当地团队</span>
          <span class="news-value-point">💡 IT之家 12 月 22 日消息，OpenAI 今天宣布，公司将在加拿大多伦多成立办公室</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/intel-reportedly-lands-up-to-usd22-billion-in-crescent-island-ai-gpu-commitments-from-chinese-cloud-giants-alibaba-bytedance-and-tencent-said-to-want-over-two-million-accelerators" target="_blank" rel="noopener" data-cat="keji" data-summary="Intel hopes to sell at least two million Crescend Island AI accelerators to China, but export controls and import restrictions could complicate Intel&#39;s plans." data-title="Intel reportedly lands up to $22 billion in Crescent Island AI GPU commitments from Chinese cloud giants" data-date="12-22 22:42" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-22 22:42</span>
          <span class="news-item-title">Intel reportedly lands up to $22 billion in Crescent Island AI GPU commitments from Chinese cloud giants</span>
          <span class="news-value-point">💡 Intel hopes to sell at least two million Crescend Island AI accelerators…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/ssds/phison-adds-post-quantum-cryptography-to-its-mainstream-e28-and-e37t-pcie-5-0-ssd-controllers-now-in-mass-production-pcie-6-0-x3-enterprise-controller-gets-it-from-the-start" target="_blank" rel="noopener" data-cat="keji" data-summary="Phison has built post-quantum cryptography into its E28 and E37T SSD controllers, now in full mass production." data-title="Phison brings NSA-grade post-quantum cryptography to consumer E28 and E37T PCIe 5.0 SSD controllers — PCIe 6.0 X3 enterprise chip gets it out of the gate" data-date="12-22 22:40" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-22 22:40</span>
          <span class="news-item-title">Phison brings NSA-grade post-quantum cryptography to consumer E28 and E37T PCIe 5.0 SSD controllers — PCIe 6.0 X3 enterprise chip gets it out of the gate</span>
          <span class="news-value-point">💡 Phison has built post-quantum cryptography into its E28 and E37T SSD con…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/045/957.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 22 日消息，中国半导体行业协会今日就美国《出口管制现代化法案》发表声明，称它不仅给中国半导体产业带来压力，也必将对全球半导体产业链带来巨大的冲击。协会也呼吁业界同仁不要再抱有任何幻想。IT之家附声明原文如下：中国半导体行业协会声明今日冬至，北半球迎来一年中黑夜最长的一天。美国也即将出台《出口管制现代化法案》（S.6088）。它不仅给中国半导体产业带来压力，也必将对全球半导体产业链带来巨大的冲击。协会全力支持政府采取一切必要措施，维护我国半导体产业合法权益。同时，我们代表行业恳请政府：一、在相关极端法案严重损害我国企业合法权益时，采取必要、有力的反制措施；二、对推动单边限制、胁迫合作的境外机构和企业，采取精准制裁措施；三、重新审定来自美国半导体产品的进口关税，维护公平竞争" data-title="中国半导体行业协会就美国《出口管制现代化法案》发表声明，呼吁业界同仁不要再抱有任何幻想" data-date="12-22 22:19" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-22 22:19</span>
          <span class="news-item-title">中国半导体行业协会就美国《出口管制现代化法案》发表声明，呼吁业界同仁不要再抱有任何幻想</span>
          <span class="news-value-point">💡 IT之家 12 月 22 日消息，中国半导体行业协会今日就美国《出口管制现代化法案》发表声明，称它不仅给中国半导体产业带来压力，也必将对全球半导…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/laptops/gaming-laptops/save-usd750-on-the-asus-v16-at-best-buy-this-affordable-entry-level-gaming-laptop-comes-with-a-large-144hz-16-inch-display-and-rtx-5050-graphics" target="_blank" rel="noopener" data-cat="keji" data-summary="Asus&#39; entry-level V16 gaming laptop with an Nvidia RTX 5050 GPU is now under $900" data-title="Save $750 on the Asus V16 at Best Buy — this affordable entry-level gaming laptop comes with a large 144Hz 16-inch display and RTX 5050 graphics" data-date="12-22 22:15" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-22 22:15</span>
          <span class="news-item-title">Save $750 on the Asus V16 at Best Buy — this affordable entry-level gaming laptop comes with a large 144Hz 16-inch display and RTX 5050 graphics</span>
          <span class="news-value-point">💡 Asus' entry-level V16 gaming laptop with an Nvidia RTX 5050 GPU is now u…</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/518871.html" target="_blank" rel="noopener" data-cat="keji" data-summary="允悲！" data-title="教授用Astra突袭博士生课题！伯克利数学系大瓜，“丘成桐都组织800人用AI了”" data-date="12-22 22:06" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-22 22:06</span>
          <span class="news-item-title">教授用Astra突袭博士生课题！伯克利数学系大瓜，“丘成桐都组织800人用AI了”</span>
          <span class="news-value-point">💡 允悲</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/google-tpus-will-close-in-on-nvidias-hbm-share-for-ai-accelerators-next-year-report-claims-the-two-companies-will-consume-71-9-percent-of-global-hbm-supply-in-2027" target="_blank" rel="noopener" data-cat="keji" data-summary="Shipments of custom AI accelerators from hyperscalers set to surpass shipments of AI GPUs from AMD and Nvidia in 2027, according to DigiTimes Research." data-title="Custom AI chips projected to outsell AI GPUs for the first time in 2027, report claims — Nvidia and Google to consume 71.9% of global HBM memory demand" data-date="12-22 21:40" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-22 21:40</span>
          <span class="news-item-title">Custom AI chips projected to outsell AI GPUs for the first time in 2027, report claims — Nvidia and Google to consume 71.9% of global HBM memory demand</span>
          <span class="news-value-point">💡 Shipments of custom AI accelerators from hyperscalers set to surpass shi…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/semiconductors/asml-and-eu-condemn-new-us-bans-on-chipmaking-equipment-for-china-warn-servicing-curbs-could-worsen-chip-shortages-and-put-ip-at-risk" target="_blank" rel="noopener" data-cat="keji" data-summary="ASML and EU criticize U.S. MATCH Act, warn that it could accelerate development of Chinese immersion DUV lithography and harm economic security." data-title="ASML and EU condemn new US bans on chipmaking equipment for China — warn servicing curbs could worsen chip shortages and put IP at risk" data-date="12-22 21:20" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-22 21:20</span>
          <span class="news-item-title">ASML and EU condemn new US bans on chipmaking equipment for China — warn servicing curbs could worsen chip shortages and put IP at risk</span>
          <span class="news-value-point">💡 ASML and EU criticize U.S. MATCH Act, warn that it could accelerate deve…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/data-centers/amazon-goes-nuclear-with-deal-for-12-small-modular-reactors-for-ai-data-centers-up-to-960-mw-project-is-amazons-third-nuclear-deal-toward-its-5-gw-goal" target="_blank" rel="noopener" data-cat="keji" data-summary="The deal looks at the feasibility of deploying SMRs to add up to 960 megawatts of capacity to Beaver Valley Nuclear Power Plant in Shippingport, Pennsylvania." data-title="Amazon goes nuclear with deal for 12 small modular reactors for AI data centers — up to 960 MW project is Amazon&#39;s third nuclear deal toward its 5 GW goal" data-date="12-22 20:55" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-22 20:55</span>
          <span class="news-item-title">Amazon goes nuclear with deal for 12 small modular reactors for AI data centers — up to 960 MW project is Amazon's third nuclear deal toward its 5 GW goal</span>
          <span class="news-value-point">💡 The deal looks at the feasibility of deploying SMRs to add up to 960 meg…</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/518852.html" target="_blank" rel="noopener" data-cat="keji" data-summary="厘清智能发布Litchi World，推动机器人训练环境随任务扩展" data-title="厘清智能发布Litchi World，推动机器人训练环境随任务扩展" data-date="12-22 20:54" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-22 20:54</span>
          <span class="news-item-title">厘清智能发布Litchi World，推动机器人训练环境随任务扩展</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/artificial-intelligence/anthropics-ai-agents-bury-themselves-in-bureaucracy-asking-for-permission-61-435-times-in-one-day-and-adding-11-agents-just-for-paperwork-internal-rulebooks-surged-1-200-percent-in-three-weeks" target="_blank" rel="noopener" data-cat="keji" data-summary="Anthropic says one of its internal AI agent teams asked another agent for permission 61,435 times in a single day." data-title="Anthropic’s AI agents bury themselves in bureaucracy, asking for permission 61,435 times in one day and adding 11 agents just for paperwork — internal rulebooks surged 1,200% in three weeks" data-date="12-22 20:50" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-22 20:50</span>
          <span class="news-item-title">Anthropic’s AI agents bury themselves in bureaucracy, asking for permission 61,435 times in one day and adding 11 agents just for paperwork — internal rulebooks surged 1,200% in three weeks</span>
          <span class="news-value-point">💡 Anthropic says one of its internal AI agent teams asked another agent fo…</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/518834.html" target="_blank" rel="noopener" data-cat="keji" data-summary="WALL-B具身通用模型撑起复杂任务" data-title="模型决定硬件的时代开始了：一套WALL" data-date="12-22 19:40" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-22 19:40</span>
          <span class="news-item-title">模型决定硬件的时代开始了：一套WALL</span>
          <span class="news-value-point">💡 WALL-B具身通用模型撑起复杂任务</span>
        </a>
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
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13279316/nottingham-forest-transfers-latest-news-rumours-and-gossip-live-updates-goals-and-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Forest latest: Norwich loan offer for goalkeeper turned down" data-title="Forest latest: Norwich loan offer for goalkeeper turned down" data-date="12-22 22:45" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-22 22:45</span>
          <span class="news-item-title">Forest latest: Norwich loan offer for goalkeeper turned down</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13616075/johan-manzambi-brings-more-than-assists-to-aston-villa-8211-he-is-one-of-the-most-fun-players-to-watch-in-the-premier-league" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="If the opening assist was merely a case of lofting the ball into a dangerous area, the second was already trademark Johan Manzambi. He swatted Estevao away and skipped into the box before setting up Alysson to double Aston Villa&#39;s lead at Chelsea." data-title="Why Manzambi is such a fun addition to the Premier League" data-date="12-22 22:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-22 22:00</span>
          <span class="news-item-title">Why Manzambi is such a fun addition to the Premier League</span>
          <span class="news-value-point">💡 If the opening assist was merely a case of lofting the ball into a dange…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13626605/premier-league-transfer-news-what-every-club-plans-to-do-in-2027-january-window" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Every Premier League club&#39;s January transfer plans revealed" data-title="Every Premier League club&#39;s January transfer plans revealed" data-date="12-22 21:51" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-22 21:51</span>
          <span class="news-item-title">Every Premier League club's January transfer plans revealed</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13626509/mauricio-pochettinos-switch-to-a-back-three-could-tactical-tweak-keep-man-utd-in-premier-league" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="There were marked differences in Manchester United&#39;s performance at Arsenal at the weekend. The first half was horribly erratic and open - and essentially cost them the game. But the second period at least hinted at a way out of this mess." data-title="The tactical tweak that could save Man Utd from relegation" data-date="12-22 19:34" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-22 19:34</span>
          <span class="news-item-title">The tactical tweak that could save Man Utd from relegation</span>
          <span class="news-value-point">💡 There were marked differences in Manchester United's performance at Arse…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/12476234/transfer-centre-live-football-transfer-news-updates-and-rumours" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Transfer Centre LIVE! Send us your January transfer window questions" data-title="Transfer Centre LIVE! Send us your January transfer window questions" data-date="12-22 19:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-22 19:30</span>
          <span class="news-item-title">Transfer Centre LIVE! Send us your January transfer window questions</span>
        </a>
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
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13626611/man-city-charges-appeal-hearing-concludes-as-club-awaits-decision-over-premier-league-rule-breaches" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Manchester City&#39;s appeal hearing against a ruling that they breached 114 Premier League financial rules has concluded, with a decision expected in January." data-title="Man City appeal hearing concludes" data-date="12-22 03:57" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-22 03:57</span>
          <span class="news-item-title">Man City appeal hearing concludes</span>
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
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-22/10753207.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="想给产品做个样机，去深圳；想见供应商，周末坐高铁去宁波。" data-title="美国“数字游民”为何把中国排第一？" data-date="12-22 23:12" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-22 23:12</span>
          <span class="news-item-title">美国“数字游民”为何把中国排第一？</span>
          <span class="news-value-point">💡 想给产品做个样机，去深圳</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/045/985.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 22 日消息，苹果已按照韩国政府要求在其官网发布声明，详细说明 App Store 的行为违反了韩国法律。当用户在苹果韩国官网访问 App Store 页面时，就能在导航栏下方看到这则公告。该公告的位置，恰好位于主栏宣传语“你喜爱的 App，来自值得信赖的地方”的正上方。IT之家附该公告译文如下：Apple Inc.及 Apple Distribution International Limited 因违反《电信事业法》被责令整改Apple Inc.及 Apple Distribution International Limited 因不当利用交易优势地位，强制使用特定支付方式、不合理拖延应用审核，以及在收取佣金时区别对待韩国境内外开发商，违反《电信事业法》第 50 条第" data-title="苹果被迫在韩国官网发布公告，承认 App Store 存在违法行为" data-date="12-22 23:07" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-22 23:07</span>
          <span class="news-item-title">苹果被迫在韩国官网发布公告，承认 App Store 存在违法行为</span>
          <span class="news-value-point">💡 IT之家 12 月 22 日消息，苹果已按照韩国政府要求在其官网发布声明，详细说明 App Store 的行为违反了韩国法律</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/22/are-we-in-the-middle-of-the-next-crypto-war/" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Restrictions on cryptanalysis recently introduced by major AI labs have riled the American cryptography community. Many see it as the latest iteration in a longstanding fight over who controls encryption." data-title="Are we in the middle of the next crypto war?" data-date="12-22 23:00" data-source="TechCrunch">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-22 23:00</span>
          <span class="news-item-title">Are we in the middle of the next crypto war?</span>
          <span class="news-value-point">💡 Restrictions on cryptanalysis recently introduced by major AI labs have …</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/045/968.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 22 日消息，微信官网今日发布公告，宣布推出微信 4.2.2 for Windows、微信 4.2.2 for Mac 更新发布。虽然官方更新日志依然为“修复了一些已知问题”，但有IT之家用户发现，微信 4.2.2 for Mac 的聊天界面已经发生变化。IT之家附官网下载地址：微信 4.2.2 for Windows：https://dldir1v6.qq.com/weixin/Universal/Windows/WeChatWin_4.2.2.exe微信 4.2.2 for Mac：https://dldir1v6.qq.com/weixin/Universal/Mac/WeChatMac_4.2.2.dmg大家在IT之家微信号回复“微信”两字，即可获取当前最新官方内" data-title="微信 Windows / macOS PC 版 4.2.2 更新发布" data-date="12-22 22:54" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-22 22:54</span>
          <span class="news-item-title">微信 Windows / macOS PC 版 4.2.2 更新发布</span>
          <span class="news-value-point">💡 IT之家 12 月 22 日消息，微信官网今日发布公告，宣布推出微信 4.2.2 for Windows、微信 4.2.2 for Mac 更新…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-22/10753202.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="央广网天津12月22日消息 步入庄王府“叙宴”，仿佛一秒“穿越”古代。工作人员身着古装各司其职，游戏点位间不时有NPC上前互动；转进化妆间，各式汉服琳琅满目，化妆镜前，游客正在体验不一样的装扮。换上古装，一场沉浸式“叙宴”就此上演。“忙碌工作之余，这样的体验让人心情特别愉悦。”游客刘芳说。" data-title="大战略牵引新开局丨从单点突破到全域联动 文商旅“融”出城市新活力" data-date="12-22 22:49" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-22 22:49</span>
          <span class="news-item-title">大战略牵引新开局丨从单点突破到全域联动 文商旅“融”出城市新活力</span>
          <span class="news-value-point">💡 央广网天津12月22日消息 步入庄王府“叙宴”，仿佛一秒“穿越”古代</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/gadgets/1059105/cheap-gadgets-tech-under-50-controllers-chargers-bluetooth-trackers" target="_blank" rel="noopener" data-cat="zonghe" data-summary="We live in a world where there’s no shortage of inexpensive goods. Much of it is bad, but some of it isn’t. In fact, some of it is just fantastic. While we don’t deliberately seek out cheap stuff here at The Verge, it often finds us because of our various needs and hobbies. Enough time […]" data-title="Cheap stuff that doesn’t suck, take 4" data-date="12-22 22:44" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-22 22:44</span>
          <span class="news-item-title">Cheap stuff that doesn’t suck, take 4</span>
          <span class="news-value-point">💡 We live in a world where there’s no shortage of inexpensive goods. Much …</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/045/960.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 22 日消息，据多名用户反馈，微软 XBOX 服务处于中断状态，导致玩家无法登录账户及游玩游戏。XBOX 官方在 X 平台表示：“我们已注意到部分玩家在登录 Xbox Live 时可能遇到困难。团队正展开调查，努力恢复服务，感谢大家的耐心等待。”IT之家查询 XBOX 官网仪表板获悉，XBOX 服务的登录服务出现重大中断，影响 XBOX Series X|S、XBOX One、云游戏、逆向兼容、安卓设备、苹果设备、XBOX on Windows、Xbox 360 和网页服务，官方于北京时间 10:29 称即将解决该问题。此外，本次故障导致用户可能无法登录 XBOX 服务，即使成功登录也可能断开连接，或遇到其他相关问题。需要登录的功能（如大多数游戏、应用和社交活动）将不可用" data-title="微软 XBOX 登录服务故障，官方正全力修复" data-date="12-22 22:34" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-22 22:34</span>
          <span class="news-item-title">微软 XBOX 登录服务故障，官方正全力修复</span>
          <span class="news-value-point">💡 IT之家 12 月 22 日消息，据多名用户反馈，微软 XBOX 服务处于中断状态，导致玩家无法登录账户及游玩游戏</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/045/959.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 22 日消息，Steam 平台现公布了最新一周游戏销量排行榜（IT之家注：2026 年 12 月 15 日 - 2026 年 12 月 22 日，剔除免费游戏），《流放之路 2》登顶全球榜。同期首发的即时战略游戏《Defilade》直接冲入全球前三，国区方面《星露谷物语》凭借 40% 折扣飙升 67 位登顶。全球榜单：流放之路 2艾尔登法环DefiladeEA SPORTS FC 27博德之门 3使命召唤：现代战争 4赛博朋克 2077绝地潜兵 2荒野大镖客：救赎 2酒鬼女神的酒诡国区榜单：星露谷物语双人成行GTA5 增强版黑神话：悟空艾尔登法环博德之门 3胡闹厨房 2双影奇境赛博朋克 2077天国：拯救 2" data-title="Steam 周销榜：《流放之路 2》领跑全球，《星露谷物语》登顶国区、《黑神话：悟空》再上榜" data-date="12-22 22:33" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-22 22:33</span>
          <span class="news-item-title">Steam 周销榜：《流放之路 2》领跑全球，《星露谷物语》登顶国区、《黑神话：悟空》再上榜</span>
          <span class="news-value-point">💡 IT之家 12 月 22 日消息，Steam 平台现公布了最新一周游戏销量排行榜（IT之家注：2026 年 12 月 15 日 - 2026 年…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-22/10753197.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网北京12月22日电(王诗尧)要说今年有什么爆火的新鲜玩意儿，脆皮捏捏绝对算一个。“一捏即碎、咔嚓脆响”，看似简单的彩泥玩具，已经让义乌工厂的海外订单排到一个月后。" data-title="中新网评：脆皮捏捏变解压神器，情绪消费还需理性“捏一捏”" data-date="12-22 22:32" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-22 22:32</span>
          <span class="news-item-title">中新网评：脆皮捏捏变解压神器，情绪消费还需理性“捏一捏”</span>
          <span class="news-value-point">💡 中新网北京12月22日电(王诗尧)要说今年有什么爆火的新鲜玩意儿，脆皮捏捏绝对算一个</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-22/10753195.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="央视网消息：甘肃会宁地震发生后，当地迅速组织人员设置安置点，搭建活动板房。截至20日下午6时，甘肃会宁地震灾区已设置79个集中安置点，搭建完成2200套活动板房，基本可以满足灾区紧急转移人员的入住需求。在这次地震中，老君坡镇、平头川镇等受灾较重的乡镇大多数都分布在县道333线沿线。因此，这条路也是各类救灾物资运输的关键所在。为了保障这条道路畅通，甘肃省公安部门调集了上千警力，日夜坚守一线。" data-title="直击震后一线 | 风雪之中上千警力日夜坚守 为抗震救灾保驾护航" data-date="12-22 22:25" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-22 22:25</span>
          <span class="news-item-title">直击震后一线 | 风雪之中上千警力日夜坚守 为抗震救灾保驾护航</span>
          <span class="news-value-point">💡 央视网消息：甘肃会宁地震发生后，当地迅速组织人员设置安置点，搭建活动板房</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/045/956.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 22 日消息，索尼影业、任天堂今晚通过一场专门的直面会，首次公开了《塞尔达传说》真人电影的首支预告片，首次展示了海拉鲁王国的真人影像，以及林克、塞尔达等角色的电影形象。任天堂宣布，该影片已定档 2027 年 4 月 30 日全球上映，但日本地区将提前至 4 月 29 日上映，中国内地暂未定档。宫本茂在直面会上确认，电影目前已经进入最后剪辑阶段。预告片展现了海拉鲁王国的广阔场景、战斗画面以及系列游戏中的经典元素，包括三角力量、鼓隆族等。系列标志性的背景音乐也出现在预告片中。预告片确认了此前公布的演员阵容与角色对应关系：本杰明 · 埃文 · 安斯沃思（Benjamin Evan Ainsworth，《睡魔》）饰演林克，博 · 布拉加森（Bo Bragason，《斯特林角》）饰" data-title="索尼 &amp; 任天堂《塞尔达传说》真人电影首支预告片公开，2027 年 4 月 30 日上映" data-date="12-22 22:18" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-22 22:18</span>
          <span class="news-item-title">索尼 & 任天堂《塞尔达传说》真人电影首支预告片公开，2027 年 4 月 30 日上映</span>
          <span class="news-value-point">💡 IT之家 12 月 22 日消息，索尼影业、任天堂今晚通过一场专门的直面会，首次公开了《塞尔达传说》真人电影的首支预告片，首次展示了海拉鲁王国的…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-22/10753152.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网南宁12月22日电(张广权)广西公安机关推动高效能治理护航高质量发展新闻发布会22日在南宁举行。广西壮族自治区公安厅党委副书记、常务副厅长罗贤瑞介绍，2026年全区公安机关聚焦平安广西建设“十个一”重点任务，刑事、治安案件立案数均处于较低水平。" data-title="广西公安机关多维度护航高质量发展 电诈发案与损失同比双降" data-date="12-22 22:15" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-22 22:15</span>
          <span class="news-item-title">广西公安机关多维度护航高质量发展 电诈发案与损失同比双降</span>
          <span class="news-value-point">💡 中新网南宁12月22日电(张广权)广西公安机关推动高效能治理护航高质量发展新闻发布会22日在南宁举行</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-22/10753132.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网西宁12月22日电 (孙睿 赵海梅 陶世银)青海省气象局22日消息，该省12月以来气温起伏剧烈、降水异常偏多。气象部门预计，后冬(2027年1—2月，下同)中东部出现积雪及阶段性低温灾害风险较高。" data-title="青海12月降雪异常偏多" data-date="12-22 22:11" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-22 22:11</span>
          <span class="news-item-title">青海12月降雪异常偏多</span>
          <span class="news-value-point">💡 中新网西宁12月22日电 (孙睿 赵海梅 陶世银)青海省气象局22日消息，该省12月以来气温起伏剧烈、降水异常偏多</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-22/10753140.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网青海黄南12月22日电 (祁绣娟)12月22日，青海省黄南藏族自治州河南蒙古族自治县宁木特黄河大峡谷，河道渐次冰封，化作银白玉带。" data-title="青海河南县宁木特黄河大峡谷进入封河期" data-date="12-22 22:09" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-22 22:09</span>
          <span class="news-item-title">青海河南县宁木特黄河大峡谷进入封河期</span>
          <span class="news-value-point">💡 中新网青海黄南12月22日电 (祁绣娟)12月22日，青海省黄南藏族自治州河南蒙古族自治县宁木特黄河大峡谷，河道渐次冰封，化作银白玉带</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-22/10753165.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新社北京12月22日电 据中国国家航天局22日消息，金砖国家航天机构合作会议12月21日以视频方式召开。会上，印度、巴西、中国和俄罗斯展示了利用空间应用技术应对洪水、山火等自然灾害的管理能力，并举行了航天领域主席机构交接仪式。2027年，中国国家航天局将担任轮值主席机构。" data-title="中国国家航天局将担任2027年金砖国家航天领域主席机构" data-date="12-22 22:02" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-22 22:02</span>
          <span class="news-item-title">中国国家航天局将担任2027年金砖国家航天领域主席机构</span>
          <span class="news-value-point">💡 中新社北京12月22日电 据中国国家航天局22日消息，金砖国家航天机构合作会议12月21日以视频方式召开</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-22 23:13（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
