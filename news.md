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
      <span>2026-12-05 17:54 抓取更新</span>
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
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×20 · 天空体育×16</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.chinanews.com.cn/gn/2026/12-05/10743371.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网杭州12月5日电(记者 王逸飞)5日，长三角地区气温继续冲高。据江浙沪皖气象部门消息，当日三省一市有多地刷新12月上旬乃至12月的最高气温纪录。" data-title="长三角多地创下12月最高气温纪录" data-date="12-05 17:34" data-source="中国新闻网">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
        <span class="hero-featured-date">🕒 12-05 17:34</span>
      </div>
      <h2 class="hero-featured-title">长三角多地创下12月最高气温纪录</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.ithome.com/1/037/503.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 5 日消息，千问 AI 眼镜官方微博 12 月 5 日宣布，千问 AI 眼镜 N1 系列开始推送 OTA 1.8.0 版本，官方称本次升级带来四大核心体验进阶，千问 AI 穿戴 App 同步更新至 1.15.0。IT之家注意到，影像能力是本次升级的重点之一，具体变化如下：视频超级夜景：联合高通定制超级夜景算法，视频录制时智能抑制夜景噪点，画面更干净、细节更清晰。官方注：AI 画质支持 1080p@30fps、16:9 和 9:16 两个画幅，其他模式组合暂不支持；瞬间抓拍：拍摄响应速度提升 28%，快门按下即完成记录。个性体验方面，AI 灵感画集升级为可随时生成，美好时光即刻生成；N1 新增 AI 疗愈，疗愈前后自动记录健康数据，身体状态随时掌握。办公场景新增两项能力：一" data-title="阿里千问 AI 眼镜 N1 系列 OTA 1.8.0 版本推送，新增通话 / 媒体录音等" data-date="12-05 17:51" data-source="IT之家">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-cn">🇨🇳 IT之家</span>
      </div>
      <p class="hero-sub-title">阿里千问 AI 眼镜 N1 系列 OTA 1.8.0 版本推送，新增通话 / 媒体录音等</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/football/news/12040/13620079/man-city-goalkeepers-interview-gianluigi-donnarumma-geronimo-rulli-and-marcus-bettinelli-discuss-how-they-drive-each-other-on" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="每个俱乐部都有一个守门员联盟——这是一个由负责阻止皮球入网的球员组成的团结团体。即使在像曼城这样竞争激烈、争夺上场机会的俱乐部，守门员之间也关系紧密。" data-title="Goalkeepers Union! How Donnarumma uses his Man City mates to defy doubters" data-date="12-05 15:00" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">守门员联盟！多纳鲁马如何利用曼城队友回击质疑者</p>
    </a>
    <a class="hero-sub-card" href="https://www.ithome.com/1/037/502.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 5 日消息，今日，在合肥举办的“寻仙之夜”仙剑嘉年华活动上，方块游戏宣布《仙剑奇侠传四：重制版》定档 2027 年 5 月 28 日发售，将登陆 PC、PS5、Xbox Series X|S 以及 Switch 平台。方块游戏此次为玩家推出三种版本，标准数字版售价 198 元，精装收藏版 198 元，豪华收藏版 560 元，两种实体收藏版均附赠主题纪念品。本作基于虚幻引擎 5 对原作进行完全重制，玩家将随主角云天河等人再度踏上寻仙之旅。重制版由原《仙剑奇侠传四》制作人张孝全操刀，对画面表现与仙术特效进行了升级，战斗系统则在传统回合制基础上引入了敌方韧性条与处决机制。" data-title="十九年之约如期而至：198 元《仙剑奇侠传四：重制版》定档 2027 年 5 月 28 日发售，虚幻引擎 5 完全重制" data-date="12-05 17:42" data-source="IT之家">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-cn">🇨🇳 IT之家</span>
      </div>
      <p class="hero-sub-title">十九年之约如期而至：198 元《仙剑奇侠传四：重制版》定档 2027 年 5 月 28 日发售，虚幻引擎 5 完全重制</p>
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
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-05/10743371.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网杭州12月5日电(记者 王逸飞)5日，长三角地区气温继续冲高。据江浙沪皖气象部门消息，当日三省一市有多地刷新12月上旬乃至12月的最高气温纪录。" data-title="长三角多地创下12月最高气温纪录" data-date="12-05 17:34" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-05 17:34</span>
          <span class="news-item-title">长三角多地创下12月最高气温纪录</span>
          <span class="news-value-point">💡 中新网杭州12月5日电(记者 王逸飞)5日，长三角地区气温继续冲高</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-05/10743370.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网长沙12月5日电 (张雪盈)第十四届全球视频媒体论坛5日在长沙开幕，9个国际组织代表、28家境外媒体机构负责人和42位境外嘉宾齐聚长沙，围绕全球视频媒体数智化发展、国际传播能力建设等开展交流研讨，深化全球视频媒体交流合作。" data-title="第十四届全球视频媒体论坛开幕 全球媒体“湘”约长沙" data-date="12-05 17:30" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-05 17:30</span>
          <span class="news-item-title">第十四届全球视频媒体论坛开幕 全球媒体“湘”约长沙</span>
          <span class="news-value-point">💡 中新网长沙12月5日电 (张雪盈)第十四届全球视频媒体论坛5日在长沙开幕，9个国际组织代表、28家境外媒体机构负责人和42位境外嘉宾齐聚长沙，围…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-05/10743367.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社杭州12月5日电 (郭其钰)筑台引凤·两岸青年文创大赛交流活动5日在浙江杭州富春江畔举办，两岸青年以《富春山居图》为纽带，以富春山水为灵感，创作出一批兼具审美意趣与实用价值的文创作品，诠释了青年创作者对传统山水文化的多元表达。" data-title="富春山水滋养两岸青年文创佳作迭出" data-date="12-05 17:27" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-05 17:27</span>
          <span class="news-item-title">富春山水滋养两岸青年文创佳作迭出</span>
          <span class="news-value-point">💡 中新社杭州12月5日电 (郭其钰)筑台引凤·两岸青年文创大赛交流活动5日在浙江杭州富春江畔举办，两岸青年以《富春山居图》为纽带，以富春山水为灵感…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-05/10743363.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京12月5日电 (记者 张素)3日至4日，“统筹推进国内法治与涉外法治——‘一国两制’的成功实践”学术研讨会在北京举行。" data-title="“一国两制”的成功实践学术研讨会举行 学者建言高水平法治护航" data-date="12-05 17:24" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-05 17:24</span>
          <span class="news-item-title">“一国两制”的成功实践学术研讨会举行 学者建言高水平法治护航</span>
          <span class="news-value-point">💡 中新网北京12月5日电 (记者 张素)3日至4日，“统筹推进国内法治与涉外法治——‘一国两制’的成功实践”学术研讨会在北京举行</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-05/10743369.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社珠海12月5日电 (记者 邓媛雯)075型两栖攻击舰、055型导弹驱逐舰等3艘海军舰艇5日顺利驻泊珠海高栏港，第十六届中国国际航空航天博览会(即中国航展)海上装备展示区顺利投用，展示活动即将拉开序幕。" data-title="海军舰艇驻泊高栏港  第十六届中国航展海上装备展示区投用" data-date="12-05 17:23" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-05 17:23</span>
          <span class="news-item-title">海军舰艇驻泊高栏港  第十六届中国航展海上装备展示区投用</span>
          <span class="news-value-point">💡 中新社珠海12月5日电 (记者 邓媛雯)075型两栖攻击舰、055型导弹驱逐舰等3艘海军舰艇5日顺利驻泊珠海高栏港，第十六届中国国际航空航天博览…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-05/10743288.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="“像你们这样的家庭，家里有人得了重病，是可以申请低保救助的……”近日，已从福建省闽清县残联退休的黄道亮在医院就诊时，遇到残疾人家庭，热心讲起助残政策。“碰到了，就多讲两句。”他说。" data-title="学习·故事丨习近平签发的这张毕业证，见证“格外关心、格外关注”" data-date="12-05 17:20" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-05 17:20</span>
          <span class="news-item-title">学习·故事丨习近平签发的这张毕业证，见证“格外关心、格外关注”</span>
          <span class="news-value-point">💡 “像你们这样的家庭，家里有人得了重病，是可以申请低保救助的……”近日，已从福建省闽清县残联退休的黄道亮在医院就诊时，遇到残疾人家庭，热心讲起助残…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-05/10743285.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="“作风问题本质上是党性问题。”在中央八项规定出台14周年之际，重温习近平总书记的重要论断，更能体悟其中直击要害的深刻洞见、管党治党的深远考量。" data-title="学习手记｜从党性入手 抓住作风问题本质" data-date="12-05 17:17" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-05 17:17</span>
          <span class="news-item-title">学习手记｜从党性入手 抓住作风问题本质</span>
          <span class="news-value-point">💡 “作风问题本质上是党性问题</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-05/10743344.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月5日电 (记者 郭超凯 陈溯)12月5日，中国国务院安委会办公室召开全国安全防范工作视频会议。会议通报了福建宁德福鼎段吉坑隧道车辆着火事故，要求全力救治伤员，做好善后处置工作，尽快查明事故原因，严肃追究事故责任。国务院安委会决定对该起事故查处挂牌督办。" data-title="中国国务院安委会挂牌督办宁德福鼎段吉坑隧道车辆着火事故查处" data-date="12-05 17:13" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-05 17:13</span>
          <span class="news-item-title">中国国务院安委会挂牌督办宁德福鼎段吉坑隧道车辆着火事故查处</span>
          <span class="news-value-point">💡 中新社北京12月5日电 (记者 郭超凯 陈溯)12月5日，中国国务院安委会办公室召开全国安全防范工作视频会议</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-05/10743312.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月5日电 据伊朗媒体5日援引消息人士说法称，伊朗军方击落一架美军F-16战机。" data-title="外媒：伊朗击落一架美军F" data-date="12-05 16:07" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-05 16:07</span>
          <span class="news-item-title">外媒：伊朗击落一架美军F</span>
          <span class="news-value-point">💡 中新网12月5日电 据伊朗媒体5日援引消息人士说法称，伊朗军方击落一架美军F-16战机</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-05/10743334.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社伦敦12月5日电 题：触动英伦味蕾的中餐叙事" data-title="触动英伦味蕾的中餐叙事" data-date="12-05 16:07" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-05 16:07</span>
          <span class="news-item-title">触动英伦味蕾的中餐叙事</span>
          <span class="news-value-point">💡 中新社伦敦12月5日电 题：触动英伦味蕾的中餐叙事</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-05/10743282.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="据伊朗方面5日消息，伊朗军方称击落一架美军F-16战机。" data-title="伊朗称击落美军F" data-date="12-05 14:32" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-05 14:32</span>
          <span class="news-item-title">伊朗称击落美军F</span>
          <span class="news-value-point">💡 据伊朗方面5日消息，伊朗军方称击落一架美军F-16战机</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/04/us/politics/trump-michael-waltz-white-house-press-secretary.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="沃尔兹先生是美国驻联合国大使，此前曾担任特朗普总统的国家安全顾问。" data-title="Trump Chooses Michael Waltz to Be White House Press Secretary" data-date="12-05 14:05" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-05 14:05</span>
          <span class="news-item-title">特朗普选择迈克尔·沃尔兹担任白宫新闻秘书</span>
          <span class="news-item-title-en">Trump Chooses Michael Waltz to Be White House Press Secretary</span>
          <span class="news-value-point">💡 沃尔兹先生是美国驻联合国大使，此前曾担任特朗普总统的国家安全顾问</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-05/10743273.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月5日电 据美联社、《华盛顿邮报》等美媒报道，美国总统特朗普4日宣布，美国常驻联合国代表迈克尔·华尔兹将出任白宫新闻秘书。" data-title="特朗普宣布：美国常驻联合国代表将出任白宫新闻秘书" data-date="12-05 13:28" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-05 13:28</span>
          <span class="news-item-title">特朗普宣布：美国常驻联合国代表将出任白宫新闻秘书</span>
          <span class="news-value-point">💡 中新网12月5日电 据美联社、《华盛顿邮报》等美媒报道，美国总统特朗普4日宣布，美国常驻联合国代表迈克尔·华尔兹将出任白宫新闻秘书</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-05/10743229.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网伦敦12月5日电 (记者 欧阳开宇)英国就业与养老金部(DWP)此前遭遇网络攻击，部分线上系统被迫下线。时隔一周后，该国国家养老金、子女抚养费线上服务于4日恢复运行，养老金抵免线上申请通道同步重启。此前两日，通用福利金线上平台已先行恢复。" data-title="英国多项社保线上服务逐步恢复 网络攻击事件仍在排查" data-date="12-05 13:25" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-05 13:25</span>
          <span class="news-item-title">英国多项社保线上服务逐步恢复 网络攻击事件仍在排查</span>
          <span class="news-value-point">💡 中新网伦敦12月5日电 (记者 欧阳开宇)英国就业与养老金部(DWP)此前遭遇网络攻击，部分线上系统被迫下线</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/04/us/politics/uss-cole-bombing-fort-hood-shooter.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="一名海军军官在关塔那摩湾被免除陪审员职务，此前他表示，五角大楼取消了直播处决的计划，这加深了他对死刑的反对态度。" data-title="Looming Execution of Fort Hood Shooter Reverberates in U.S.S. Cole Terror Trial" data-date="12-05 07:40" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-05 07:40</span>
          <span class="news-item-title">即将对福特胡德枪手执行死刑，在“科尔号”驱逐舰恐怖袭击案的审判中引起反响</span>
          <span class="news-item-title-en">Looming Execution of Fort Hood Shooter Reverberates in U.S.S. Cole Terror Trial</span>
          <span class="news-value-point">💡 一名海军军官在关塔那摩湾被免除陪审员职务，此前他表示，五角大楼取消了直播处决的计划，这加深了他对死刑的反对态度</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.ithome.com/1/037/503.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 5 日消息，千问 AI 眼镜官方微博 12 月 5 日宣布，千问 AI 眼镜 N1 系列开始推送 OTA 1.8.0 版本，官方称本次升级带来四大核心体验进阶，千问 AI 穿戴 App 同步更新至 1.15.0。IT之家注意到，影像能力是本次升级的重点之一，具体变化如下：视频超级夜景：联合高通定制超级夜景算法，视频录制时智能抑制夜景噪点，画面更干净、细节更清晰。官方注：AI 画质支持 1080p@30fps、16:9 和 9:16 两个画幅，其他模式组合暂不支持；瞬间抓拍：拍摄响应速度提升 28%，快门按下即完成记录。个性体验方面，AI 灵感画集升级为可随时生成，美好时光即刻生成；N1 新增 AI 疗愈，疗愈前后自动记录健康数据，身体状态随时掌握。办公场景新增两项能力：一" data-title="阿里千问 AI 眼镜 N1 系列 OTA 1.8.0 版本推送，新增通话 / 媒体录音等" data-date="12-05 17:51" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-05 17:51</span>
          <span class="news-item-title">阿里千问 AI 眼镜 N1 系列 OTA 1.8.0 版本推送，新增通话 / 媒体录音等</span>
          <span class="news-value-point">💡 IT之家 12 月 5 日消息，千问 AI 眼镜官方微博 12 月 5 日宣布，千问 AI 眼镜 N1 系列开始推送 OTA 1.8.0 版本，…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/037/501.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 5 日消息，OpenAI 在其公开数学研究仓库中发布了一组关于四维光滑庞加莱猜想的预印本论文，声称利用内部 AI 模型构造出了该猜想的反例。其中，论文《利用霍瓦诺夫同调检测奇异四维球面》（Exotic four-spheres detected by Khovanov homology）提出了一系列光滑同伦四维球面，并试图证明它们虽然与标准四维球面具有相同的拓扑结构，却无法通过光滑变换相互转换。四维光滑庞加莱猜想是拓扑学领域长期悬而未决的问题之一。该猜想认为，任何与标准四维球面具有相同同伦类型的闭光滑四维流形，都应当与标准四维球面光滑同胚。OpenAI 此次论文则试图证明这一命题不成立，即存在所谓的“奇异四维球面”（Exotic 4-spheres）。简单来说，拓扑学允许" data-title="OpenAI 声称攻克四维光滑庞加莱猜想，六篇论文 465 页数学证明仍待独立验证" data-date="12-05 17:41" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-05 17:41</span>
          <span class="news-item-title">OpenAI 声称攻克四维光滑庞加莱猜想，六篇论文 465 页数学证明仍待独立验证</span>
          <span class="news-value-point">💡 IT之家 12 月 5 日消息，OpenAI 在其公开数学研究仓库中发布了一组关于四维光滑庞加莱猜想的预印本论文，声称利用内部 AI 模型构造出…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/037/499.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 5 日消息，特斯拉今日发文称，超大规模 AI 芯片制造项目 Terafab 迎来更多建设进展。据其透露，特斯拉奥斯汀芯片超级工厂将于 2027 年上半年进行设备调试，预计同年 6 月产出首颗测试芯片，目标 2028 年底实现规模化生产。Terafab 芯片超级工厂全面建成后，面积将达约 929 万平方米，有望成为地球上最大的建筑。2032 年后，目标月产 100 万片晶圆，为人工智能的发展提供更多算力。IT之家注意到，今年 10 月，埃隆 · 马斯克（Elon Musk）在 SpaceX 电话会议上表示，SpaceX 与特斯拉合资成立的芯片制造企业 Terafab 计划在 2028 年第三季度实现量产。该项目计划每年产出 1 太瓦算力，供给人工智能与机器人业务使用，这份时" data-title="特斯拉：Terafab 芯片超级工厂有望成为地球上最大的建筑" data-date="12-05 17:32" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-05 17:32</span>
          <span class="news-item-title">特斯拉：Terafab 芯片超级工厂有望成为地球上最大的建筑</span>
          <span class="news-value-point">💡 IT之家 12 月 5 日消息，特斯拉今日发文称，超大规模 AI 芯片制造项目 Terafab 迎来更多建设进展</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/037/498.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 5 日消息，12 月 4 日晚间，豪威集团披露拟以现金 84.29 亿元收购南京镭芯光电股份有限公司 99.1671% 股份，交易完成后镭芯光电将纳入合并报表范围。公告发布约 3 小时后，上交所即向豪威集团下发监管问询函，要求就交易必要性、估值合理性、资金安排及商誉风险等事项补充披露。公开资料显示，镭芯光电主营 CW-DFB 激光器芯片及光源模组，是 AI 数据中心硅光模块的核心光源器件，具备 IDM 全链条制造能力。75mW 和 100mW 产品已实现量产，分别对应 800G 和 1.6T 光模块需求，并通过全球头部云厂商及光模块厂商认证；更先进的 200mW 产品仍处于试产和最终认证阶段。IT之家注：DFB 即分布式反馈激光器，是硅光模块中将电信号转换为光信号的核心光" data-title="豪威集团拟 84.29 亿元收购镭芯光电，上交所火速问询估值与资金安排" data-date="12-05 17:31" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-05 17:31</span>
          <span class="news-item-title">豪威集团拟 84.29 亿元收购镭芯光电，上交所火速问询估值与资金安排</span>
          <span class="news-value-point">💡 IT之家 12 月 5 日消息，12 月 4 日晚间，豪威集团披露拟以现金 84.29 亿元收购南京镭芯光电股份有限公司 99.1671% 股份…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/05/us/jensen-huang-house-transcript-takeaways.html" target="_blank" rel="noopener" data-cat="keji" data-summary="众议院公布了英伟达备受争议的首席执行官黄仁勋先生周二近11个小时的证词记录。" data-title="Five Takeaways From Jensen Huang’s Closed-Door Congressional Testimony" data-date="12-05 16:22" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-05 16:22</span>
          <span class="news-item-title">黄仁勋闭门国会听证会的五大要点</span>
          <span class="news-item-title-en">Five Takeaways From Jensen Huang’s Closed-Door Congressional Testimony</span>
          <span class="news-value-point">💡 众议院公布了英伟达备受争议的首席执行官黄仁勋先生周二近11个小时的证词记录</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/515458.html" target="_blank" rel="noopener" data-cat="keji" data-summary="MiniCPM5-15B-A2.5B，了解一下~" data-title="刚刚，奥数金牌正式进入15B模型时代！国产开源，手机就能跑" data-date="12-05 15:43" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-05 15:43</span>
          <span class="news-item-title">刚刚，奥数金牌正式进入15B模型时代！国产开源，手机就能跑</span>
          <span class="news-value-point">💡 MiniCPM5-15B-A2.5B，了解一下~</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/05/world/asia/sympathy-china-huang-congress.html" target="_blank" rel="noopener" data-cat="keji" data-summary="一些中国评论员在听证会上看到了种族因素，而分析人士则认为，两党对加强对先进芯片出口管制的共识正在变得更加强硬。" data-title="Sympathy and Indignation in China After Huang’s Grilling in Congress" data-date="12-05 13:24" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-05 13:24</span>
          <span class="news-item-title">黄在美国国会接受质询后，中国民众表现出同情和愤慨</span>
          <span class="news-item-title-en">Sympathy and Indignation in China After Huang’s Grilling in Congress</span>
          <span class="news-value-point">💡 一些中国评论员在听证会上看到了种族因素，而分析人士则认为，两党对加强对先进芯片出口管制的共识正在变得更加强硬</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/515393.html" target="_blank" rel="noopener" data-cat="keji" data-summary="CEO顶着面包来开会，员工在Slack上跟他吵架，这就是Anthropic。" data-title="Claude之父：黄仁勋是个贪婪的人" data-date="12-05 13:16" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-05 13:16</span>
          <span class="news-item-title">Claude之父：黄仁勋是个贪婪的人</span>
          <span class="news-value-point">💡 CEO顶着面包来开会，员工在Slack上跟他吵架，这就是Anthropic</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/515122.html" target="_blank" rel="noopener" data-cat="keji" data-summary="机器的身体可以被丢进火炉，但本事得留下来。" data-title="给机器人算时薪、给skill建工厂，逐际动力又爆非共识了" data-date="12-05 13:13" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-05 13:13</span>
          <span class="news-item-title">给机器人算时薪、给skill建工厂，逐际动力又爆非共识了</span>
          <span class="news-value-point">💡 机器的身体可以被丢进火炉，但本事得留下来</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/04/technology/jensen-huang-congress-testimony.html" target="_blank" rel="noopener" data-cat="keji" data-summary="在一次闭门会议上，黄仁勋还向众议院议员透露，在5月陪同特朗普总统访华后，他曾与一名与中国情报部门有联系的女性会面。" data-title="Nvidia C.E.O. Said He Met With Alice Huang After Trump’s May Visit to China" data-date="12-05 11:37" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-05 11:37</span>
          <span class="news-item-title">英伟达首席执行官表示，他在特朗普5月访华后会见了黄仁勋的母亲黄仁爱</span>
          <span class="news-item-title-en">Nvidia C.E.O. Said He Met With Alice Huang After Trump’s May Visit to China</span>
          <span class="news-value-point">💡 在一次闭门会议上，黄仁勋还向众议院议员透露，在5月陪同特朗普总统访华后，他曾与一名与中国情报部门有联系的女性会面</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/515109.html" target="_blank" rel="noopener" data-cat="keji" data-summary="AI解题就像直接抄答案" data-title="克雷数学研究所：糟了，当初也妹说这100万难题大奖必须发给人啊" data-date="12-05 10:55" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-05 10:55</span>
          <span class="news-item-title">克雷数学研究所：糟了，当初也妹说这100万难题大奖必须发给人啊</span>
          <span class="news-value-point">💡 AI解题就像直接抄答案</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/04/in-new-sec-filing-nvidia-faults-its-own-bosses-as-huang-probe-continues/" target="_blank" rel="noopener" data-cat="keji" data-summary="该公司在解释季度报告为何延迟发布时，提到了“高层基调”方面的问题。" data-title="In new SEC filing, Nvidia faults its own bosses as Huang probe continues" data-date="12-05 09:29" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-05 09:29</span>
          <span class="news-item-title">在新的SEC备案文件中，随着对黄仁勋的调查仍在继续，Nvidia将矛头指向了自己的高管。</span>
          <span class="news-item-title-en">In new SEC filing, Nvidia faults its own bosses as Huang probe continues</span>
          <span class="news-value-point">💡 该公司在解释季度报告为何延迟发布时，提到了“高层基调”方面的问题</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/04/openais-annualized-revenue-reportedly-hovers-at-50b/" target="_blank" rel="noopener" data-cat="keji" data-summary="据报道，本季度的收入停滞不前，但该公司表示，其两款全新Frontier车型也存在计费问题，广告收入可能会有所改善。" data-title="OpenAI’s annualized revenue reportedly hovers at $50B" data-date="12-05 08:14" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-05 08:14</span>
          <span class="news-item-title">据报道，OpenAI的年化收入徘徊在500亿美元左右</span>
          <span class="news-item-title-en">OpenAI’s annualized revenue reportedly hovers at $50B</span>
          <span class="news-value-point">💡 据报道，本季度的收入停滞不前，但该公司表示，其两款全新Frontier车型也存在计费问题，广告收入可能会有所改善</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/04/technology/nvidia-quarterly-deadline.html" target="_blank" rel="noopener" data-cat="keji" data-summary="在这家芯片制造商提交的一份公司文件中，该公司表示将错过提交季度报告的截止日期，因为它在公司内部发现了一系列“重大缺陷”。" data-title="Nvidia Lays Out Internal Failures in Communications and Controls" data-date="12-05 07:56" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-05 07:56</span>
          <span class="news-item-title">英伟达披露内部沟通和管控失误</span>
          <span class="news-item-title-en">Nvidia Lays Out Internal Failures in Communications and Controls</span>
          <span class="news-value-point">💡 在这家芯片制造商提交的一份公司文件中，该公司表示将错过提交季度报告的截止日期，因为它在公司内部发现了一系列“重大缺陷”</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/gadgets/1050784/tsmc-us-chipmaking-groundbreaking-3nm" target="_blank" rel="noopener" data-cat="keji" data-summary="据CNBC和美联社报道，台湾积体电路制造股份有限公司（TSMC）于周五在亚利桑那州为其第五家芯片制造厂举行了奠基仪式。唐纳德·特朗普总统与包括苹果公司前首席执行官蒂姆·库克、AMD首席执行官在内的主要科技领袖一同出席了活动。" data-title="TSMC breaks ground on fifth Arizona chipmaking plant" data-date="12-05 06:57" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-05 06:57</span>
          <span class="news-item-title">台积电在亚利桑那州动工兴建第五座芯片制造厂</span>
          <span class="news-item-title-en">TSMC breaks ground on fifth Arizona chipmaking plant</span>
          <span class="news-value-point">💡 据CNBC和美联社报道，台湾积体电路制造股份有限公司（TSMC）于周五在亚利桑那州为其第五家芯片制造厂举行了奠基仪式</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13620079/man-city-goalkeepers-interview-gianluigi-donnarumma-geronimo-rulli-and-marcus-bettinelli-discuss-how-they-drive-each-other-on" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="每个俱乐部都有一个守门员联盟——这是一个由负责阻止皮球入网的球员组成的团结团体。即使在像曼城这样竞争激烈、争夺上场机会的俱乐部，守门员之间也关系紧密。" data-title="Goalkeepers Union! How Donnarumma uses his Man City mates to defy doubters" data-date="12-05 15:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-05 15:00</span>
          <span class="news-item-title">守门员联盟！多纳鲁马如何利用曼城队友回击质疑者</span>
          <span class="news-item-title-en">Goalkeepers Union! How Donnarumma uses his Man City mates to defy doubters</span>
          <span class="news-value-point">💡 每个俱乐部都有一个守门员联盟——这是一个由负责阻止皮球入网的球员组成的团结团体</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13620070/bruno-fernandes-mauricio-pochettino-tells-man-utd-captain-to-improve-his-manners-with-referees" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在周三曼联客场不敌纽卡斯尔联的比赛中，队长布鲁诺·费尔南德斯因对裁判表示不满而被出示黄牌。赛后，毛里西奥·波切蒂诺告诫他，在与裁判打交道时需要改善“态度”。" data-title="Pochettino warns Fernandes to improve his &#39;manners&#39; with referees" data-date="12-05 03:02" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-05 03:02</span>
          <span class="news-item-title">波切蒂诺警告费尔南德斯要改善他对裁判的“态度”</span>
          <span class="news-item-title-en">Pochettino warns Fernandes to improve his 'manners' with referees</span>
          <span class="news-value-point">💡 在周三曼联客场不敌纽卡斯尔联的比赛中，队长布鲁诺·费尔南德斯因对裁判表示不满而被出示黄牌</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/sheffield-united-vs-west-ham-united/live/560722" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Sheffield United 1-1 West Ham highlights" data-title="Sheffield United 1-1 West Ham highlights" data-date="12-05 02:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-05 02:30</span>
          <span class="news-item-title">谢菲尔德联队 1-1 西汉姆联队精彩集锦</span>
          <span class="news-item-title-en">Sheffield United 1-1 West Ham highlights</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c6pw4ng7kg15o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="当被问及英超冠军球队是否计划在1月转会窗口外借年轻中场球员马克斯·多曼（Max Dowman）时，阿森纳主教练米克尔·阿尔特塔（Mikel Arteta）表示“没有这样的计划”。" data-title="&#39;No plans&#39; to loan out teenager Dowman" data-date="12-05 00:00" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-05 00:00</span>
          <span class="news-item-title">“没有计划”将年轻球员多曼外租</span>
          <span class="news-item-title-en">'No plans' to loan out teenager Dowman</span>
          <span class="news-value-point">💡 当被问及英超冠军球队是否计划在1月转会窗口外借年轻中场球员马克斯·多曼（Max Dowman）时，阿森纳主教练米克尔·阿尔特塔（Mikel Ar…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025492/man-utd-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Man Utd latest: Tielemans defends Lammens and says he is being left &#39;exposed&#39;" data-title="Man Utd latest: Tielemans defends Lammens and says he is being left &#39;exposed&#39;" data-date="12-05 00:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-05 00:00</span>
          <span class="news-item-title">曼联最新消息：蒂勒曼斯为拉门斯辩护，称他正被“晾在一边”</span>
          <span class="news-item-title-en">Man Utd latest: Tielemans defends Lammens and says he is being left 'exposed'</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13197324/premier-league-team-news-injury-latest-suspensions-previews-and-fantasy-football-live-updates" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="VOTE: What is the biggest Premier League derby?" data-title="VOTE: What is the biggest Premier League derby?" data-date="12-04 23:40" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-04 23:40</span>
          <span class="news-item-title">投票：英超联赛中哪场德比战最精彩？</span>
          <span class="news-item-title-en">VOTE: What is the biggest Premier League derby?</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c6jd7jvv0k31o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼联主教练毛里西奥·波切蒂诺呼吁队长布鲁诺·费尔南德斯改善态度，并对裁判多些同理心。" data-title="Fernandes needs to show calmness and manners" data-date="12-04 23:14" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-04 23:14</span>
          <span class="news-item-title">费尔南德斯需要表现出冷静和礼貌</span>
          <span class="news-item-title-en">Fernandes needs to show calmness and manners</span>
          <span class="news-value-point">💡 曼联主教练毛里西奥·波切蒂诺呼吁队长布鲁诺·费尔南德斯改善态度，并对裁判多些同理心</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13279303/everton-transfers-latest-news-rumours-and-gossip-live-updates-goals-and-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Everton latest: No fresh injury concerns as Tarkowski serves final game of ban" data-title="Everton latest: No fresh injury concerns as Tarkowski serves final game of ban" data-date="12-04 22:56" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-04 22:56</span>
          <span class="news-item-title">埃弗顿最新消息：塔尔科夫斯基将服完禁赛的最后一场比赛，没有新的伤病问题</span>
          <span class="news-item-title-en">Everton latest: No fresh injury concerns as Tarkowski serves final game of ban</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13279280/brentford-transfers-latest-news-rumours-and-gossip-live-updates-goals-and-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Brentford latest: Thiago  in &#39;really good place&#39; to return for Man City visit" data-title="Brentford latest: Thiago  in &#39;really good place&#39; to return for Man City visit" data-date="12-04 22:49" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-04 22:49</span>
          <span class="news-item-title">布伦特福德最新消息：蒂亚戈“状态非常好”，有望在对阵曼城的比赛中复出</span>
          <span class="news-item-title-en">Brentford latest: Thiago  in 'really good place' to return for Man City visit</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13279317/ipswich-transfers-latest-news-rumours-and-gossip-live-updates-goals-and-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Ipswich latest: Palacios out &#39;for a few weeks&#39; with Furlong doubtful for Leeds" data-title="Ipswich latest: Palacios out &#39;for a few weeks&#39; with Furlong doubtful for Leeds" data-date="12-04 22:45" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-04 22:45</span>
          <span class="news-item-title">伊普斯维奇最新消息：帕拉西奥斯将缺席“几周”，弗隆出战利兹联成疑</span>
          <span class="news-item-title-en">Ipswich latest: Palacios out 'for a few weeks' with Furlong doubtful for Leeds</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13279316/nottingham-forest-transfers-latest-news-rumours-and-gossip-live-updates-goals-and-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Forest latest: Milenkovic set to return but McAtee likely to miss rest of year" data-title="Forest latest: Milenkovic set to return but McAtee likely to miss rest of year" data-date="12-04 22:21" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-04 22:21</span>
          <span class="news-item-title">诺丁汉森林最新消息：米伦科维奇即将回归，但麦卡蒂可能将缺席本年度剩余比赛</span>
          <span class="news-item-title-en">Forest latest: Milenkovic set to return but McAtee likely to miss rest of year</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025501/liverpool-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Liverpool latest: Nyoni signs new long" data-title="Liverpool latest: Nyoni signs new long" data-date="12-04 22:05" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-04 22:05</span>
          <span class="news-item-title">利物浦最新消息：尼奥尼签下新长约</span>
          <span class="news-item-title-en">Liverpool latest: Nyoni signs new long</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13025501/liverpool-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Liverpool latest: Nyoni signs new long" data-title="Liverpool latest: Nyoni signs new long" data-date="12-04 22:05" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-04 22:05</span>
          <span class="news-item-title">利物浦最新消息：尼奥尼签下新长约</span>
          <span class="news-item-title-en">Liverpool latest: Nyoni signs new long</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13619573/manchester-united-in-the-spotlight-again-and-two-massive-derbies-on-sunday-premier-league-talking-points" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="12月可能会给一些人带来节日喜悦……但对于其他人来说，赛程密集却像一个残酷的情人。在即将到来的本周末英超联赛的密集赛程之前，天空体育的撰稿人分析了热门话题……" data-title="PL talking points: Man Utd in spotlight with two huge derbies on Sunday" data-date="12-04 21:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-04 21:00</span>
          <span class="news-item-title">英超联赛热点：曼联周日将迎来两场焦点德比大战</span>
          <span class="news-item-title-en">PL talking points: Man Utd in spotlight with two huge derbies on Sunday</span>
          <span class="news-value-point">💡 12月可能会给一些人带来节日喜悦……但对于其他人来说，赛程密集却像一个残酷的情人</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13619573/manchester-united-in-the-spotlight-again-and-two-massive-derbies-across-the-north-south-divide-premier-league-talking-points" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="12月可能会给一些人带来节日喜悦……但对于其他人来说，赛程密集却像一个残酷的情人。在即将到来的本周末英超联赛的密集赛程之前，天空体育的撰稿人分析了热门话题……" data-title="PL talking points: What to look out for this weekend" data-date="12-04 21:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-04 21:00</span>
          <span class="news-item-title">英超联赛谈论要点：本周末的看点</span>
          <span class="news-item-title-en">PL talking points: What to look out for this weekend</span>
          <span class="news-value-point">💡 12月可能会给一些人带来节日喜悦……但对于其他人来说，赛程密集却像一个残酷的情人</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.ithome.com/1/037/502.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 5 日消息，今日，在合肥举办的“寻仙之夜”仙剑嘉年华活动上，方块游戏宣布《仙剑奇侠传四：重制版》定档 2027 年 5 月 28 日发售，将登陆 PC、PS5、Xbox Series X|S 以及 Switch 平台。方块游戏此次为玩家推出三种版本，标准数字版售价 198 元，精装收藏版 198 元，豪华收藏版 560 元，两种实体收藏版均附赠主题纪念品。本作基于虚幻引擎 5 对原作进行完全重制，玩家将随主角云天河等人再度踏上寻仙之旅。重制版由原《仙剑奇侠传四》制作人张孝全操刀，对画面表现与仙术特效进行了升级，战斗系统则在传统回合制基础上引入了敌方韧性条与处决机制。" data-title="十九年之约如期而至：198 元《仙剑奇侠传四：重制版》定档 2027 年 5 月 28 日发售，虚幻引擎 5 完全重制" data-date="12-05 17:42" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-05 17:42</span>
          <span class="news-item-title">十九年之约如期而至：198 元《仙剑奇侠传四：重制版》定档 2027 年 5 月 28 日发售，虚幻引擎 5 完全重制</span>
          <span class="news-value-point">💡 IT之家 12 月 5 日消息，今日，在合肥举办的“寻仙之夜”仙剑嘉年华活动上，方块游戏宣布《仙剑奇侠传四：重制版》定档 2027 年 5 月 …</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/037/496.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 5 日消息，博主 @数码闲聊站 今日爆料，欧加系（OPPO、一加）明年新机尺寸丰富，尺寸跨度从 6.32 英寸小屏一直到 7 英寸超大屏，不仅有阔直板，还有 2K 超高刷新屏。具体如下：6.35&quot;16:9 阔直板6.89&quot;2K 超高刷新屏7&quot;1.5K 超大屏6.32&quot;1.5K 小屏6.59&quot;1.5K 中屏6.78&quot;1.5K 大屏IT之家注意到，该博主此前透露京东方 / 华星 / 天马 / 维信诺等面板厂商都在积极送测阔直板，安卓阵营的阔直板会在明年迎来集中爆发。爆料显示，安卓阵营的阔直板手机中，OPPO 有望率先登场，荣耀紧随其后，剩下几家进度较缓慢，目前立项阶段有影像阔直板手机、中端阔直板手机、性能阔直板手机等。2027 年国产 TOP5 厂商都会上阔直板新机，目前全都" data-title="消息称欧加系明年新机尺寸丰富，阔直板、2K 超高刷新屏、7 英寸超大屏通通安排" data-date="12-05 17:13" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-05 17:13</span>
          <span class="news-item-title">消息称欧加系明年新机尺寸丰富，阔直板、2K 超高刷新屏、7 英寸超大屏通通安排</span>
          <span class="news-value-point">💡 IT之家 12 月 5 日消息，博主 @数码闲聊站 今日爆料，欧加系（OPPO、一加）明年新机尺寸丰富，尺寸跨度从 6.32 英寸小屏一直到 7…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/037/495.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 5 日消息，今日，在合肥举办的“寻仙之夜”仙剑嘉年华活动上，UP software 研发、方块游戏发行的回合制单机 RPG《仙剑奇侠传四：重制版》公开了全新宣传片。本作基于虚幻引擎 5 对原作进行完全重制，玩家将随主角云天河等人再度踏上寻仙之旅。本作将登陆 PC、PS5、Xbox Series X|S 以及 Switch 平台，具体发售日期与定价信息暂未公布。新 PV 延续了原作的叙事基调。画面中青鸾峰、昆仑雪等场景在虚幻引擎 5 下得到重现，配以“星移月走，光阴百转，青鸾石上添旧痕，昆仑雪落十九年”的文案，呼应了《仙剑奇侠传四》问世十九周年的时间节点。重制版对画面表现与仙术特效进行了升级，战斗系统则在传统回合制基础上引入了敌方韧性条与处决机制。IT之家注：本作由原《仙剑" data-title="《仙剑奇侠传四：重制版》全新 PV 公开：虚幻引擎 5 完全重制" data-date="12-05 17:10" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-05 17:10</span>
          <span class="news-item-title">《仙剑奇侠传四：重制版》全新 PV 公开：虚幻引擎 5 完全重制</span>
          <span class="news-value-point">💡 IT之家 12 月 5 日消息，今日，在合肥举办的“寻仙之夜”仙剑嘉年华活动上，UP software 研发、方块游戏发行的回合制单机 RPG《…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-05/10743359.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="12月5日0时许，沈海高速宁德福鼎段吉坑隧道内发生重型半挂货车起火事故，已造成26人遇难。事故发生后，多个部门的救援人员赶到现场展开救援和伤员救治工作。" data-title="沈海高速福鼎隧道着火事故：大巴司机被警方控制" data-date="12-05 16:59" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-05 16:59</span>
          <span class="news-item-title">沈海高速福鼎隧道着火事故：大巴司机被警方控制</span>
          <span class="news-value-point">💡 12月5日0时许，沈海高速宁德福鼎段吉坑隧道内发生重型半挂货车起火事故，已造成26人遇难</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-05/10743356.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="12月5日0时许，沈海高速宁德福鼎段吉坑隧道内发生重型半挂货车起火事故，已造成26人遇难。" data-title="沈海高速吉坑隧道口滞留车辆已疏散完毕" data-date="12-05 16:53" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-05 16:53</span>
          <span class="news-item-title">沈海高速吉坑隧道口滞留车辆已疏散完毕</span>
          <span class="news-value-point">💡 12月5日0时许，沈海高速宁德福鼎段吉坑隧道内发生重型半挂货车起火事故，已造成26人遇难</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-05/10743351.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网南宁12月5日电 (张广权 门仲元)12月5日，“公约笃行二十载 八桂助残向未来”第35个国际残疾人日广西主题活动在南宁举行。" data-title="第35个国际残疾人日广西主题活动在南宁举办" data-date="12-05 16:43" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-05 16:43</span>
          <span class="news-item-title">第35个国际残疾人日广西主题活动在南宁举办</span>
          <span class="news-value-point">💡 中新网南宁12月5日电 (张广权 门仲元)12月5日，“公约笃行二十载 八桂助残向未来”第35个国际残疾人日广西主题活动在南宁举行</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-05/10743345.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新社合肥12月5日电 (记者 储玮玮)大雪节气将至，本该日渐寒冷的长三角地区，暖意却持续升级。沪苏浙皖多地5日最高气温攀升至25℃以上，不少民众短袖“返场”，街头恍若初夏。" data-title="长三角多地暖意“爆棚” 民众短袖“返场”" data-date="12-05 16:39" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-05 16:39</span>
          <span class="news-item-title">长三角多地暖意“爆棚” 民众短袖“返场”</span>
          <span class="news-value-point">💡 中新社合肥12月5日电 (记者 储玮玮)大雪节气将至，本该日渐寒冷的长三角地区，暖意却持续升级</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-05/10743327.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网合肥12月5日电(记者 赵强)针对网民反映“鲍集镇西楼村一名智力障碍人员居住桥洞”一事，安徽省蚌埠市怀远县鲍集镇人民政府5日发布情况通报称，经核查，涉事人员系该镇64岁村民绿某，目前已将其妥善安置。" data-title="安徽怀远回应“智力障碍女子居住桥洞”：已将其妥善安置" data-date="12-05 16:15" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-05 16:15</span>
          <span class="news-item-title">安徽怀远回应“智力障碍女子居住桥洞”：已将其妥善安置</span>
          <span class="news-value-point">💡 中新网合肥12月5日电(记者 赵强)针对网民反映“鲍集镇西楼村一名智力障碍人员居住桥洞”一事，安徽省蚌埠市怀远县鲍集镇人民政府5日发布情况通报称…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-05/10743335.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网泉州12月5日电 (记者 孙虹)以“宋元泉州 海丝盛宴”为主题，“中华美食荟·非遗有滋味”2026中国(泉州)丝路国际美食周暨第三届中国(泉州)丝路小吃嘉年华活动开幕式4日晚在福建泉州举行，中国7个“世界美食之都”于此间首次集结亮相，带来一城一味的佳肴，携手传承美食非遗文脉，推动中餐文化持续传播。" data-title="2026中国（泉州）丝路国际美食周启幕" data-date="12-05 16:07" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-05 16:07</span>
          <span class="news-item-title">2026中国（泉州）丝路国际美食周启幕</span>
          <span class="news-value-point">💡 中新网泉州12月5日电 (记者 孙虹)以“宋元泉州 海丝盛宴”为主题，“中华美食荟·非遗有滋味”2026中国(泉州)丝路国际美食周暨第三届中国(…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/golf/news/12040/13620156/rory-mcilroy-shoots-round-of-69-at-australian-open-but-falls-further-behind-leader-joaquin-niemann" target="_blank" rel="noopener" data-cat="zonghe" data-summary="前LIV高尔夫明星华金·涅曼（Joaquin Niemann）周六以低于标准杆5杆的66杆成绩扩大了他在澳大利亚公开赛上的领先优势，而罗里·麦克罗伊（Rory McIlroy）则打出69杆，在排行榜上进一步落后。" data-title="McIlroy falls further behind leader at Australian Open" data-date="12-05 15:40" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-05 15:40</span>
          <span class="news-item-title">麦克罗伊在澳大利亚公开赛上与领先者差距进一步拉大</span>
          <span class="news-item-title-en">McIlroy falls further behind leader at Australian Open</span>
          <span class="news-value-point">💡 前LIV高尔夫明星华金·涅曼（Joaquin Niemann）周六以低于标准杆5杆的66杆成绩扩大了他在澳大利亚公开赛上的领先优势，而罗里·麦克…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-05/10743305.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新社东京12月5日电 (记者 朱晨曦)日本农林水产省5日说，南部九州地区宫崎县都城市一个禽类养殖场出现高致病性禽流感。这是本禽流感流行季九州地区首起疫情，也是日本全国第7起禽流感疫情。" data-title="日本九州地区确认本季首起禽流感疫情" data-date="12-05 15:27" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-05 15:27</span>
          <span class="news-item-title">日本九州地区确认本季首起禽流感疫情</span>
          <span class="news-value-point">💡 中新社东京12月5日电 (记者 朱晨曦)日本农林水产省5日说，南部九州地区宫崎县都城市一个禽类养殖场出现高致病性禽流感</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/darts/news/12040/13618804/luke-littler-no-one-handles-stress-better-than-world-no-1-says-wayne-mardle-with-the-nuke-chasing-a-third-consecutive-title" target="_blank" rel="noopener" data-cat="zonghe" data-summary="自7月以来，他未曾夺得过任何大赛冠军，但韦恩·马德尔（Wayne Mardle）和马克·韦伯斯特（Mark Webster）看好世界排名第一的卢克·利特勒（Luke Littler）能够承受住压力，并在世界飞镖锦标赛上“重振雄风”。" data-title="&#39;The Worlds is where he comes alive&#39; - Littler will handle pressure cooker of Ally Pally" data-date="12-05 15:00" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-05 15:00</span>
          <span class="news-item-title">“世锦赛是他大放异彩的舞台”——利特勒将应对阿里·帕利的高压氛围</span>
          <span class="news-item-title-en">'The Worlds is where he comes alive' - Littler will handle pressure cooker of Ally Pally</span>
          <span class="news-value-point">💡 自7月以来，他未曾夺得过任何大赛冠军，但韦恩·马德尔（Wayne Mardle）和马克·韦伯斯特（Mark Webster）看好世界排名第一的卢…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/racing/news/12040/13619908/today-on-sky-sports-racing-chepstow-and-newcastle" target="_blank" rel="noopener" data-cat="zonghe" data-summary="周六是繁忙的赛马日，切普斯托和纽卡斯尔的赛事将在Sky Sports Racing上直播……" data-title="Sixmilebridge headlines the Welsh Grand National Trial" data-date="12-05 15:00" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-05 15:00</span>
          <span class="news-item-title">Sixmilebridge成为威尔士大国民越野赛的焦点</span>
          <span class="news-item-title-en">Sixmilebridge headlines the Welsh Grand National Trial</span>
          <span class="news-value-point">💡 周六是繁忙的赛马日，切普斯托和纽卡斯尔的赛事将在Sky Sports Racing上直播……</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/515422.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="想睡个好觉，原来咱还得关心下维D补的够不够。" data-title="最新研究：失眠怕不是缺维D了" data-date="12-05 13:18" data-source="量子位">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-05 13:18</span>
          <span class="news-item-title">最新研究：失眠怕不是缺维D了</span>
          <span class="news-value-point">💡 想睡个好觉，原来咱还得关心下维D补的够不够</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/04/us/fort-hood-hasan-survivors-families.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="前少校尼达尔·马利克·哈桑因2009年的大规模枪击案，定于周六被行刑队处决。一些幸存者和遇难者家属计划观看处决，而另一些人则只想向前看。" data-title="Fort Hood Execution Resurfaces Pain for Survivors and Victims’ Families" data-date="12-05 11:29" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-05 11:29</span>
          <span class="news-item-title">胡德堡枪击案行刑令的执行让幸存者和受害者家属的伤痛再次浮现</span>
          <span class="news-item-title-en">Fort Hood Execution Resurfaces Pain for Survivors and Victims’ Families</span>
          <span class="news-value-point">💡 前少校尼达尔·马利克·哈桑因2009年的大规模枪击案，定于周六被行刑队处决</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-05 17:54（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
