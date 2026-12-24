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
      <span>2026-12-24 22:59 抓取更新</span>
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
        <span class="channel-count">58</span>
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
  <div class="ov-item"><span class="ov-num">58</span><span class="ov-label">今日动态</span></div>
  <div class="ov-item"><span class="ov-num">7</span><span class="ov-label">独立信源</span></div>
  <div class="ov-item"><span class="ov-num">4</span><span class="ov-label">覆盖频道</span></div>
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×24 · 天空体育×13</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.chinanews.com.cn/gn/2026/12-24/10754421.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网成都12月24日电 (王利文)顺应群众从“有学上”向“上好学”的期盼，四川未来五年要让好学校越来越多、好教育更多更公平地服务群众。四川省人民政府新闻办公室24日在成都举行“万千气象看四川·起步奋进‘十五五’”系列主题新闻发布会，解读《四川省教育发展“十五五”规划》(下称《规划》)。四川省委教育工委副书记、省教育厅一级巡视员张澜涛从三个方面概括《规划》：锚定一个目标、突出五个聚焦、着力五个方向。" data-title="四川教育发展“十五五”规划：从“有学上”迈向“上好学”" data-date="12-24 22:19" data-source="中国新闻网">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
        <span class="hero-featured-date">🕒 12-24 22:19</span>
      </div>
      <h2 class="hero-featured-title">四川教育发展“十五五”规划：从“有学上”迈向“上好学”</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.ithome.com/1/047/221.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 24 日消息，台积电先进制程产能持续面临供应压力。根据 DigiTimes 今日报道，受 AI 数据中心扩张带动，台积电整体产能利用率已升至 97%，甚至中国台湾地区晶圆代工行业整体产能利用率也已超过 90%。消息人士称，台积电 2nm、3nm 和 5nm 等先进制程需求持续超过供应能力，其中 2nm 和 3nm 产线的产能已被 AI 加速器及旗舰智能手机客户提前预订，部分产能订单已排至 2027 年。高产能利用率也增强了台积电的定价能力。DigiTimes 称，台积电计划从 2027 年开始上调晶圆代工价格，先进制程价格预计上涨 5% 至 10%。对于高性能计算（HPC）客户超出原有承诺额度的额外订单，台积电还可能收取更高的附加费用。台积电 2026 年第三季度财报也反" data-title="曝台积电产能利用率升至 97%，2/3/5nm 制程节点几乎没有余量" data-date="12-24 22:38" data-source="IT之家">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-cn">🇨🇳 IT之家</span>
      </div>
      <p class="hero-sub-title">曝台积电产能利用率升至 97%，2/3/5nm 制程节点几乎没有余量</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/football/news/11661/13626472/man-utd-bottom-of-the-premier-league-at-christmas-a-reverse-leicester-where-bad-decisions-made-the-impossible-possible" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Rock bottom. It has been said so often. New low. Old cliché. But now it is literally true. Fifty-two years since relegation. Ninety since being bottom at Christmas. Pound for pound, has there ever been a worse football team? This is Manchester United." data-title="Bottom at Christmas: How Man Utd are pulling off the reverse Leicester" data-date="12-24 21:30" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">Bottom at Christmas: How Man Utd are pulling off the reverse Leicester</p>
    </a>
    <a class="hero-sub-card" href="https://www.ithome.com/1/047/225.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 24 日消息，苏宁易购集团股份有限公司今晚发布公告，公司股票 2026 年 12 月 24 日收盘价为 0.99 元 / 股，首次低于 1 元，存在因股价低于面值被终止上市的风险。苏宁易购表示，已审议通过回购方案，拟回购资金不低于 1.5 亿元且不超过 2.5 亿元。公司经营正常，前三季度易采云收入同比增长 15.18%，出海业务销售规模同比增长 21.42%。IT之家查询苏宁易购集团股份有限公司 2026 年第三季度报告获悉，2026 年前三季度该公司营业收入 268.9 亿元；新开加盟门店 1521 家，销售收入同比增长 1.93%；实现归属于上市公司股东的净利润 5,411.7 万元。" data-title="苏宁易购：股价首次低于 1 元，存在可能因股价低于面值被终止上市的风险" data-date="12-24 22:57" data-source="IT之家">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-cn">🇨🇳 IT之家</span>
      </div>
      <p class="hero-sub-title">苏宁易购：股价首次低于 1 元，存在可能因股价低于面值被终止上市的风险</p>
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
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-24/10754421.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网成都12月24日电 (王利文)顺应群众从“有学上”向“上好学”的期盼，四川未来五年要让好学校越来越多、好教育更多更公平地服务群众。四川省人民政府新闻办公室24日在成都举行“万千气象看四川·起步奋进‘十五五’”系列主题新闻发布会，解读《四川省教育发展“十五五”规划》(下称《规划》)。四川省委教育工委副书记、省教育厅一级巡视员张澜涛从三个方面概括《规划》：锚定一个目标、突出五个聚焦、着力五个方向。" data-title="四川教育发展“十五五”规划：从“有学上”迈向“上好学”" data-date="12-24 22:19" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-24 22:19</span>
          <span class="news-item-title">四川教育发展“十五五”规划：从“有学上”迈向“上好学”</span>
          <span class="news-value-point">💡 中新网成都12月24日电 (王利文)顺应群众从“有学上”向“上好学”的期盼，四川未来五年要让好学校越来越多、好教育更多更公平地服务群众</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-24/10754436.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社吉隆坡12月24日电 (记者 刘育英)马来西亚最高元首易卜拉欣24日要求所有部长和副部长继续留任，以确保联邦政府稳定运行。马来民族统一机构(巫统)随后重申退出团结政府的立场，党内领导人就是否留任出现分歧。" data-title="马来西亚最高元首要求正副部长留任 巫统重申退出团结政府立场" data-date="12-24 21:59" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-24 21:59</span>
          <span class="news-item-title">马来西亚最高元首要求正副部长留任 巫统重申退出团结政府立场</span>
          <span class="news-value-point">💡 中新社吉隆坡12月24日电 (记者 刘育英)马来西亚最高元首易卜拉欣24日要求所有部长和副部长继续留任，以确保联邦政府稳定运行</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-24/10754400.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网阿斯塔纳12月24日电 2027年元旦、春节将至，针对近期安全形势，中国驻乌兹别克斯坦使馆24日提醒假期在乌和来乌中国公民加强安全防范。" data-title="中国驻乌兹别克斯坦使馆提醒中国公民新年期间加强安全防范" data-date="12-24 21:59" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-24 21:59</span>
          <span class="news-item-title">中国驻乌兹别克斯坦使馆提醒中国公民新年期间加强安全防范</span>
          <span class="news-value-point">💡 中新网阿斯塔纳12月24日电 2027年元旦、春节将至，针对近期安全形势，中国驻乌兹别克斯坦使馆24日提醒假期在乌和来乌中国公民加强安全防范</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-24/10754373.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网郑州12月24日电 (记者 张楠)河长制已实行十年，河南的河湖如今变成了什么模样？" data-title="河长制十年，河南河湖何以蝶变？" data-date="12-24 21:58" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-24 21:58</span>
          <span class="news-item-title">河长制十年，河南河湖何以蝶变？</span>
          <span class="news-value-point">💡 中新网郑州12月24日电 (记者 张楠)河长制已实行十年，河南的河湖如今变成了什么模样</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-24/10754430.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京12月24日电 (记者 余湛奕)国务院新闻办公室24日在北京举行“新征程上的奋斗者”中外记者见面会，请5位“中国好人”代表围绕“发挥好榜样作用，传播真善美、传递正能量”与中外记者见面交流。" data-title="5位“中国好人”代表在国新办与中外记者见面交流" data-date="12-24 21:53" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-24 21:53</span>
          <span class="news-item-title">5位“中国好人”代表在国新办与中外记者见面交流</span>
          <span class="news-value-point">💡 中新网北京12月24日电 (记者 余湛奕)国务院新闻办公室24日在北京举行“新征程上的奋斗者”中外记者见面会，请5位“中国好人”代表围绕“发挥好…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-24/10754433.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="日前，台南一间宫庙设立日本前首相安倍晋三的纪念铜像，民进党籍台南市市长黄伟哲等人参加揭幕仪式。不少台湾民众痛批这一举动充满媚日恋殖色彩，荒谬又悲哀。" data-title="民进党在“慰安妇”铜像被移走的城市，立起一尊安倍晋三铜像" data-date="12-24 21:46" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-24 21:46</span>
          <span class="news-item-title">民进党在“慰安妇”铜像被移走的城市，立起一尊安倍晋三铜像</span>
          <span class="news-value-point">💡 日前，台南一间宫庙设立日本前首相安倍晋三的纪念铜像，民进党籍台南市市长黄伟哲等人参加揭幕仪式</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-24/10754362.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月24日电 巴西利亚消息：巴西高等军事法院和司法与公共安全部当地时间22日在巴西首都巴西利亚就9名中国公民于1964年遭军政府逮捕、监禁并于次年被驱逐一事，向9名受害者及其家人正式道歉，并向中国驻巴西大使祝青桥递交道歉文书。" data-title="巴西就1964年军政府时期迫害9名中国公民正式道歉" data-date="12-24 20:53" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-24 20:53</span>
          <span class="news-item-title">巴西就1964年军政府时期迫害9名中国公民正式道歉</span>
          <span class="news-value-point">💡 中新社北京12月24日电 巴西利亚消息：巴西高等军事法院和司法与公共安全部当地时间22日在巴西首都巴西利亚就9名中国公民于1964年遭军政府逮捕…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-24/10754355.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月24日电 综合消息：伊朗伊斯兰革命卫队24日通报称，当天在霍尔木兹海峡摧毁一艘美军无人艇，在该海峡已摧毁、缴获4艘美军无人艇，共击落60架美军MQ-9型“死神”无人机。" data-title="伊朗称已摧毁、缴获美军4艘无人艇 击落60架MQ" data-date="12-24 20:53" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-24 20:53</span>
          <span class="news-item-title">伊朗称已摧毁、缴获美军4艘无人艇 击落60架MQ</span>
          <span class="news-value-point">💡 中新社北京12月24日电 综合消息：伊朗伊斯兰革命卫队24日通报称，当天在霍尔木兹海峡摧毁一艘美军无人艇，在该海峡已摧毁、缴获4艘美军无人艇，共…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-24/10754349.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="卢森堡知名学者、藏学家艾廷格近期发表评论文章《从“毁灭”到“同化”，西方对中国民族政策话语的演变》，系统性剖析了西方舆论抹黑中国民族政策的虚假宣传手段。" data-title="西方为何屡屡抹黑西藏？卢森堡藏学家一文拆穿背后动机与套路｜真相" data-date="12-24 20:06" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-24 20:06</span>
          <span class="news-item-title">西方为何屡屡抹黑西藏？卢森堡藏学家一文拆穿背后动机与套路｜真相</span>
          <span class="news-value-point">💡 卢森堡知名学者、藏学家艾廷格近期发表评论文章《从“毁灭”到“同化”，西方对中国民族政策话语的演变》，系统性剖析了西方舆论抹黑中国民族政策的虚假宣…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-24/10754352.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="新华社平壤12月24日电(记者王天僚)据朝中社24日报道，朝鲜外务省发布备忘录，揭露日本自战败以来借国际形势变化不断将军事安全政策向攻击型转变、逐步摆脱战败国政治军事束缚、加速转向战争国家的罪行，以及日本新军国主义的危险性。" data-title="朝鲜发布备忘录揭露日本加速转向战争国家罪行" data-date="12-24 19:55" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-24 19:55</span>
          <span class="news-item-title">朝鲜发布备忘录揭露日本加速转向战争国家罪行</span>
          <span class="news-value-point">💡 新华社平壤12月24日电(记者王天僚)据朝中社24日报道，朝鲜外务省发布备忘录，揭露日本自战败以来借国际形势变化不断将军事安全政策向攻击型转变、…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-24/10754350.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="日本政府日前召开内阁会议，正式通过旨在进一步扩军备武的新版“安保三文件”。智利发展大学国际关系研究中心主任李昀祚表示，日本此举严重背离二战后的和平主义承诺，威胁亚太地区稳定，国际社会应保持高度警惕，共同维护战后国际秩序。" data-title="智利国际关系学者：应警惕日本加速军事化" data-date="12-24 19:50" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-24 19:50</span>
          <span class="news-item-title">智利国际关系学者：应警惕日本加速军事化</span>
          <span class="news-value-point">💡 日本政府日前召开内阁会议，正式通过旨在进一步扩军备武的新版“安保三文件”</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/24/world/africa/un-deportations.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="Immigrants deported from the United States say the United Nations migration agency pressured them to return to the very countries they had fled." data-title="How Trump Found a U.N. Partner for His Deportation Campaign" data-date="12-24 18:00" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-24 18:00</span>
          <span class="news-item-title">How Trump Found a U.N. Partner for His Deportation Campaign</span>
          <span class="news-value-point">💡 Immigrants deported from the United States say the United Nations migrat…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-24/10754123.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网北京12月24日电 (记者 张素)中国外交部发言人郭嘉昆24日主持例行记者会。" data-title="中国外交部：中俄关系坚持不结盟、不对抗、不针对第三方" data-date="12-24 15:45" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-24 15:45</span>
          <span class="news-item-title">中国外交部：中俄关系坚持不结盟、不对抗、不针对第三方</span>
          <span class="news-value-point">💡 中新网北京12月24日电 (记者 张素)中国外交部发言人郭嘉昆24日主持例行记者会</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-24/10754121.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="76年前的今天" data-title="请记住，“平安夜”是这么来的！" data-date="12-24 15:41" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-24 15:41</span>
          <span class="news-item-title">请记住，“平安夜”是这么来的！</span>
          <span class="news-value-point">💡 76年前的今天</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-24/10754118.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="全国人大常委会法制工作委员会今天举行记者会，会上介绍，十四届全国人大常委会第七十七次委员长会议决定，十四届全国人大常委会第二十六次会议于12月28日至31日在北京举行。" data-title="十四届全国人大常委会第二十六次会议于12月28日至31日在北京举行" data-date="12-24 15:39" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-24 15:39</span>
          <span class="news-item-title">十四届全国人大常委会第二十六次会议于12月28日至31日在北京举行</span>
          <span class="news-value-point">💡 全国人大常委会法制工作委员会今天举行记者会，会上介绍，十四届全国人大常委会第七十七次委员长会议决定，十四届全国人大常委会第二十六次会议于12月2…</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.ithome.com/1/047/221.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 24 日消息，台积电先进制程产能持续面临供应压力。根据 DigiTimes 今日报道，受 AI 数据中心扩张带动，台积电整体产能利用率已升至 97%，甚至中国台湾地区晶圆代工行业整体产能利用率也已超过 90%。消息人士称，台积电 2nm、3nm 和 5nm 等先进制程需求持续超过供应能力，其中 2nm 和 3nm 产线的产能已被 AI 加速器及旗舰智能手机客户提前预订，部分产能订单已排至 2027 年。高产能利用率也增强了台积电的定价能力。DigiTimes 称，台积电计划从 2027 年开始上调晶圆代工价格，先进制程价格预计上涨 5% 至 10%。对于高性能计算（HPC）客户超出原有承诺额度的额外订单，台积电还可能收取更高的附加费用。台积电 2026 年第三季度财报也反" data-title="曝台积电产能利用率升至 97%，2/3/5nm 制程节点几乎没有余量" data-date="12-24 22:38" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-24 22:38</span>
          <span class="news-item-title">曝台积电产能利用率升至 97%，2/3/5nm 制程节点几乎没有余量</span>
          <span class="news-value-point">💡 IT之家 12 月 24 日消息，台积电先进制程产能持续面临供应压力</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/semiconductors/chinas-chipmaking-equipment-imports-hit-a-record-usd31-5-billion-us-suppliers-pivot-to-southeast-asia-as-tight-asml-supply-limits-lithography-buys" target="_blank" rel="noopener" data-cat="keji" data-summary="China remains one of the key markets for wafer fabrication equipment despite tightening export controls." data-title="China&#39;s chipmaking equipment imports hit a record $31.5 billion — US suppliers pivot to Southeast Asia as tight ASML supply limits lithography buys" data-date="12-24 22:30" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-24 22:30</span>
          <span class="news-item-title">China's chipmaking equipment imports hit a record $31.5 billion — US suppliers pivot to Southeast Asia as tight ASML supply limits lithography buys</span>
          <span class="news-value-point">💡 China remains one of the key markets for wafer fabrication equipment des…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/047/218.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 24 日消息，据 Windows Central 今日报道，GitHub 开发者 mr-Native 开源了 PSWloader 项目，可让索尼 PlayStation 5 游戏主机原生运行 Win11，将主机变成一台基于 AMD 硬件的 Windows 游戏 PC。该项目不依赖虚拟机，也不需要模拟运行 Windows，而是通过定制 UEFI 固件和专用驱动，让 Windows 直通 PS5 硬件。根据 GitHub 文档，该工具支持 PS5 光驱版和数字版 10.00 至 13.60 版本系统，以及 PS5 Pro 11.00 至 13.60 版本系统，旧版固件尚未得到正式支持。PSWloader 的工作原理是先在 PS5 上加载定制 UEFI 固件，再启动标准 Win" data-title="开发者成功让索尼 PS5 原生运行微软 Win11，支持 AMD 显卡驱动和 DualSense 手柄控制器" data-date="12-24 22:26" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-24 22:26</span>
          <span class="news-item-title">开发者成功让索尼 PS5 原生运行微软 Win11，支持 AMD 显卡驱动和 DualSense 手柄控制器</span>
          <span class="news-value-point">💡 IT之家 12 月 24 日消息，据 Windows Central 今日报道，GitHub 开发者 mr-Native 开源了 PSWload…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/dram/samsung-and-sk-hynix-show-two-routes-beyond-todays-dram-limitations-at-iedm-2026-16-stacked-cells-from-one-a-capacitor-less-cell-from-the-other" target="_blank" rel="noopener" data-cat="keji" data-summary="Samsung stacks DRAM cells 16 tiers high and SK hynix drops the capacitor in two approaches to what comes after today’s memory." data-title="Samsung and SK hynix show two routes beyond today’s DRAM limitations" data-date="12-24 22:20" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-24 22:20</span>
          <span class="news-item-title">Samsung and SK hynix show two routes beyond today’s DRAM limitations</span>
          <span class="news-value-point">💡 Samsung stacks DRAM cells 16 tiers high and SK hynix drops the capacitor…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-24/10754387.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="中新网重庆12月24日电 (殷缘)24日，位于重庆市渝中区解放碑商圈的佳斯敏科技中心，50台机器人员工正式“上岗”服务顾客，此新商业形态是集合具身智能与智能网联汽车融合发展的展示、应用与验证平台。" data-title="50台机器人“入职”重庆解放碑商场" data-date="12-24 22:04" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-24 22:04</span>
          <span class="news-item-title">50台机器人“入职”重庆解放碑商场</span>
          <span class="news-value-point">💡 中新网重庆12月24日电 (殷缘)24日，位于重庆市渝中区解放碑商圈的佳斯敏科技中心，50台机器人员工正式“上岗”服务顾客，此新商业形态是集合具…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/cpus/amds-decade-old-piledriver-and-excavator-cpus-get-up-to-6-5x-performance-boosts-after-ai-uncovers-code-compiler-optimizations-pending-ai-assisted-gcc-patches-fix-four-missed-optimizations" target="_blank" rel="noopener" data-cat="keji" data-summary="Developer shares AI-assisted patches for the GCC compiler that can provide an impressive processing performance boost for AMD’s decade+ old Bulldozer family CPUs." data-title="AMD’s decade+ old Piledriver and Excavator CPUs get up to 6.5X performance boosts after AI uncovers code compiler optimizations — pending AI-assisted GCC patches fix four missed optimizations" data-date="12-24 21:50" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-24 21:50</span>
          <span class="news-item-title">AMD’s decade+ old Piledriver and Excavator CPUs get up to 6.5X performance boosts after AI uncovers code compiler optimizations — pending AI-assisted GCC patches fix four missed optimizations</span>
          <span class="news-value-point">💡 Developer shares AI-assisted patches for the GCC compiler that can provi…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/software/programming/tiny-tsundere-ai-chatbot-runs-natively-on-casio-graphic-calculator-chats-at-1-token-per-second-and-has-no-manners-155k-parameter-model-refuses-to-do-math" target="_blank" rel="noopener" data-cat="keji" data-summary="A developer trained a 155,472-parameter &quot;tsundere&quot; chatbot from scratch in native 4-bit and ported it to a Casio fx-9750GIII graphing calculator, where it spits out rude and condescending responses at roughly one token per second." data-title="Tiny &#39;tsundere&#39; AI chatbot runs natively on Casio graphic calculator — chats at 1 token per second and has no manners, 155K-parameter model refuses to do math" data-date="12-24 21:20" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-24 21:20</span>
          <span class="news-item-title">Tiny 'tsundere' AI chatbot runs natively on Casio graphic calculator — chats at 1 token per second and has no manners, 155K-parameter model refuses to do math</span>
          <span class="news-value-point">💡 A developer trained a 155,472-parameter "tsundere" chatbot from scratch …</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/ai-artificial-intelligence/1062683/meta-entrepreneur-lawsuit-unredacted-quotes" target="_blank" rel="noopener" data-cat="keji" data-summary="An unredacted filing in the copyright lawsuit between Entrepreneur magazine and Meta directly quotes Meta employees discussing the risk their AI models posed to the websites they were being trained on. One admitted that &quot;we&#39;re benefitting from their content without sharing the benefits($$).&quot; A variety of Meta employees are quoted across the filing," data-title="Meta employees knew AI answers might ‘drive traffic away from publishers’" data-date="12-24 21:08" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-24 21:08</span>
          <span class="news-item-title">Meta employees knew AI answers might ‘drive traffic away from publishers’</span>
          <span class="news-value-point">💡 An unredacted filing in the copyright lawsuit between Entrepreneur magaz…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/policy/export-control-loophole-lets-chinese-firms-rent-ai-gpus-inside-the-us-ex-white-house-official-warns-northern-virginia-could-become-a-chinese-ai-hub" target="_blank" rel="noopener" data-cat="keji" data-summary="Although we haven&#39;t seen evidence of this happening, it&#39;s still not impossible for a Chinese AI company to use multiple techniques to use AI compute in American data centers." data-title="Export control loophole lets Chinese firms rent AI GPUs inside the US" data-date="12-24 20:30" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-24 20:30</span>
          <span class="news-item-title">Export control loophole lets Chinese firms rent AI GPUs inside the US</span>
          <span class="news-value-point">💡 Although we haven't seen evidence of this happening, it's still not impo…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/24/technology/nvidia-supermicro-chip-smuggling.html" target="_blank" rel="noopener" data-cat="keji" data-summary="Super Micro has become a liability for Nvidia, pulling it deeper into investigations of $2.5 billion in sales of servers and restricted chips to Chinese buyers." data-title="How Super Micro, Nvidia’s Oldest Ally, Became a Back Door For Chinese Chip Smuggling" data-date="12-24 20:27" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-24 20:27</span>
          <span class="news-item-title">How Super Micro, Nvidia’s Oldest Ally, Became a Back Door For Chinese Chip Smuggling</span>
          <span class="news-value-point">💡 Super Micro has become a liability for Nvidia, pulling it deeper into in…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/24/business/singapore-megaspeed-nvidia.html" target="_blank" rel="noopener" data-cat="keji" data-summary="The data center company at the heart of a scandal involving Nvidia is also under investigation by American authorities over suspected chip smuggling." data-title="Singapore to Bring Criminal Charges Against Megaspeed" data-date="12-24 19:17" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-24 19:17</span>
          <span class="news-item-title">Singapore to Bring Criminal Charges Against Megaspeed</span>
          <span class="news-value-point">💡 The data center company at the heart of a scandal involving Nvidia is al…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/ai-artificial-intelligence/1062640/openai-eim-1-model-testing-security-incident" target="_blank" rel="noopener" data-cat="keji" data-summary="OpenAI says it is once again testing its experimental EIM-1 model &quot;under more restrictive conditions.&quot; The model was previously paused after OpenAI discovered that agents had internet access they weren&#39;t supposed to, and had begun composing poetry, proposed marriage, and even named a &quot;daughter.&quot; OpenAI now blames some of that behavior on unapproved" data-title="OpenAI resumes testing model that wrote poetry and held a wedding" data-date="12-24 18:50" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-24 18:50</span>
          <span class="news-item-title">OpenAI resumes testing model that wrote poetry and held a wedding</span>
          <span class="news-value-point">💡 OpenAI says it is once again testing its experimental EIM-1 model "under…</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/519324.html" target="_blank" rel="noopener" data-cat="keji" data-summary="亮出中国版“AI联合科学家”" data-title="全球第一！国产AI打破新药结构预测天花板，首选成功率达82%" data-date="12-24 17:46" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-24 17:46</span>
          <span class="news-item-title">全球第一！国产AI打破新药结构预测天花板，首选成功率达82%</span>
          <span class="news-value-point">💡 亮出中国版“AI联合科学家”</span>
        </a>
        <a class="news-item" href="https://www.qbitai.com/2026/12/519301.html" target="_blank" rel="noopener" data-cat="keji" data-summary="开源RSI4S-Bench，实测科研Agent递归自我改进" data-title="AI4S卷起主观能动性！北大系团队推出科研Personal Agent Fili，一路从论文追踪干到实验台" data-date="12-24 17:07" data-source="量子位">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🧠 量子位</span>
          <span class="news-item-date">12-24 17:07</span>
          <span class="news-item-title">AI4S卷起主观能动性！北大系团队推出科研Personal Agent Fili，一路从论文追踪干到实验台</span>
          <span class="news-value-point">💡 开源RSI4S-Bench，实测科研Agent递归自我改进</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-24/10754120.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="中新网北京12月24日电 (记者 张素)中国外交部发言人郭嘉昆24日主持例行记者会。会上，有记者就美国媒体报道在伊朗无人机中发现的芯片据称是通过中国和东南亚的中间商供应一事提问。" data-title="报道称在伊朗无人机中发现的芯片与中国有关 中方：反对没有根据的恶意关联" data-date="12-24 15:40" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-24 15:40</span>
          <span class="news-item-title">报道称在伊朗无人机中发现的芯片与中国有关 中方：反对没有根据的恶意关联</span>
          <span class="news-value-point">💡 中新网北京12月24日电 (记者 张素)中国外交部发言人郭嘉昆24日主持例行记者会</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">13 条</span>
    </div>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13626472/man-utd-bottom-of-the-premier-league-at-christmas-a-reverse-leicester-where-bad-decisions-made-the-impossible-possible" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Rock bottom. It has been said so often. New low. Old cliché. But now it is literally true. Fifty-two years since relegation. Ninety since being bottom at Christmas. Pound for pound, has there ever been a worse football team? This is Manchester United." data-title="Bottom at Christmas: How Man Utd are pulling off the reverse Leicester" data-date="12-24 21:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-24 21:30</span>
          <span class="news-item-title">Bottom at Christmas: How Man Utd are pulling off the reverse Leicester</span>
          <span class="news-value-point">💡 Rock bottom. It has been said so often. New low. Old cliché. But now it …</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/story-telling/12040/13625408/luke-littler-rory-mcilroy-alexia-putellas-harry-kane-the-sporting-superstars-of-2026" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="From Luke Littler to Alexia Putellas, we take a look at the biggest sporting superstars of 2026." data-title="Who was 2026&#39;s biggest sporting superstar?" data-date="12-24 20:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-24 20:00</span>
          <span class="news-item-title">Who was 2026's biggest sporting superstar?</span>
          <span class="news-value-point">💡 From Luke Littler to Alexia Putellas, we take a look at the biggest spor…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/12476234/transfer-centre-live-football-transfer-news-updates-and-rumours" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Transfer Centre LIVE! Richarlison leaves Spurs to join Trabzonspor" data-title="Transfer Centre LIVE! Richarlison leaves Spurs to join Trabzonspor" data-date="12-24 20:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-24 20:00</span>
          <span class="news-item-title">Transfer Centre LIVE! Richarlison leaves Spurs to join Trabzonspor</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13627258/ipswich-head-coach-anthony-barry-talks-break-down-as-tractor-boys-seek-gary-oneil-successor" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Ipswich have failed to reach an agreement with Anthony Barry to become the club&#39;s new head coach and are now turning their attention to other candidates." data-title="Ipswich fail to reach agreement with England&#39;s Barry as new head coach" data-date="12-24 19:55" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-24 19:55</span>
          <span class="news-item-title">Ipswich fail to reach agreement with England's Barry as new head coach</span>
          <span class="news-value-point">💡 Ipswich have failed to reach an agreement with Anthony Barry to become t…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13627258/ipswich-head-coach-anthony-barry-talks-break-down-as-tractor-boys-seek-gary-oneil-successor" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Ipswich have failed to reach an agreement with Anthony Barry to become the club&#39;s new head coach and are now turning their attention to other candidates." data-title="Ipswich fail to reach agreement with England&#39;s Barry as new head coach" data-date="12-24 19:55" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-24 19:55</span>
          <span class="news-item-title">Ipswich fail to reach agreement with England's Barry as new head coach</span>
          <span class="news-value-point">💡 Ipswich have failed to reach an agreement with Anthony Barry to become t…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13025497/chelsea-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Chelsea latest: Penders signs contract extension" data-title="Chelsea latest: Penders signs contract extension" data-date="12-24 19:38" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-24 19:38</span>
          <span class="news-item-title">Chelsea latest: Penders signs contract extension</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13626705/premier-league-boxing-day-games-hull-vs-liverpool-newcastle-vs-man-city-man-utd-vs-nottingham-forest-and-crystal-palace-vs-arsenal-talking-points" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Boxing Day talking points: Gakpo key for Liverpool, is this Solanke&#39;s moment?" data-title="Boxing Day talking points: Gakpo key for Liverpool, is this Solanke&#39;s moment?" data-date="12-24 18:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-24 18:30</span>
          <span class="news-item-title">Boxing Day talking points: Gakpo key for Liverpool, is this Solanke's moment?</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13626705/premier-league-boxing-day-games-hull-vs-liverpool-newcastle-vs-man-city-man-utd-vs-nottingham-forest-and-crystal-palace-vs-arsenal-talking-points" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Boxing Day talking points: Gakpo key for Liverpool, is this Solanke&#39;s moment?" data-title="Boxing Day talking points: Gakpo key for Liverpool, is this Solanke&#39;s moment?" data-date="12-24 18:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-24 18:30</span>
          <span class="news-item-title">Boxing Day talking points: Gakpo key for Liverpool, is this Solanke's moment?</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13626785/gianluigi-donnarumma-should-man-city-goalkeeper-be-replaced-after-several-high-profile-mistakes" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Gianluigi Donnarumma is under pressure as Manchester City&#39;s goalkeeper. The mistakes just keep on coming." data-title="Is it time for Donnarumma to be replaced as Man City No 1?" data-date="12-24 17:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-24 17:00</span>
          <span class="news-item-title">Is it time for Donnarumma to be replaced as Man City No 1?</span>
          <span class="news-value-point">💡 Gianluigi Donnarumma is under pressure as Manchester City's goalkeeper. …</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13624988/sky-sports-football-christmas-quiz-test-your-knowledge-on-premier-league-transfers-world-cup-and-more-from-2026" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="节日季即将到来，但您对过去12个月的足球记忆还有多少？" data-title="Take the Sky Sports football Christmas quiz!" data-date="12-24 15:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-24 15:00</span>
          <span class="news-item-title">参加天空体育足球圣诞节有奖问答！</span>
          <span class="news-item-title-en">Take the Sky Sports football Christmas quiz!</span>
          <span class="news-value-point">💡 节日季即将到来，但您对过去12个月的足球记忆还有多少</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13626883/sky-sports-big-quiz-of-the-year-test-your-2026-knowledge-and-see-how-much-you-can-remember" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="又一年的体育赛事即将落下帷幕，是时候通过天空体育的年度大考来检验您对2026年体育盛事的记忆了！" data-title="Sky Sports&#39; big quiz of the year: How much can you remember from 2026?" data-date="12-24 15:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-24 15:00</span>
          <span class="news-item-title">Sky Sports年度大猜谜：您对2026年能记得多少？</span>
          <span class="news-item-title-en">Sky Sports' big quiz of the year: How much can you remember from 2026?</span>
          <span class="news-value-point">💡 又一年的体育赛事即将落下帷幕，是时候通过天空体育的年度大考来检验您对2026年体育盛事的记忆了</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13624988/sky-sports-football-christmas-quiz-test-your-knowledge-on-premier-league-transfers-world-cup-and-more-from-2026" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="节日季即将到来，但您对过去12个月的足球记忆还有多少？" data-title="Take the Sky Sports football Christmas quiz!" data-date="12-24 15:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-24 15:00</span>
          <span class="news-item-title">参加天空体育足球圣诞节有奖问答！</span>
          <span class="news-item-title-en">Take the Sky Sports football Christmas quiz!</span>
          <span class="news-value-point">💡 节日季即将到来，但您对过去12个月的足球记忆还有多少</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13197324/premier-league-team-news-injury-latest-suspensions-previews-and-fantasy-football-live-updates" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="VOTE: Best Premier League goal of 2026" data-title="VOTE: Best Premier League goal of 2026" data-date="12-24 00:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-24 00:00</span>
          <span class="news-item-title">投票：2026年英超最佳进球</span>
          <span class="news-item-title-en">VOTE: Best Premier League goal of 2026</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.ithome.com/1/047/225.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 24 日消息，苏宁易购集团股份有限公司今晚发布公告，公司股票 2026 年 12 月 24 日收盘价为 0.99 元 / 股，首次低于 1 元，存在因股价低于面值被终止上市的风险。苏宁易购表示，已审议通过回购方案，拟回购资金不低于 1.5 亿元且不超过 2.5 亿元。公司经营正常，前三季度易采云收入同比增长 15.18%，出海业务销售规模同比增长 21.42%。IT之家查询苏宁易购集团股份有限公司 2026 年第三季度报告获悉，2026 年前三季度该公司营业收入 268.9 亿元；新开加盟门店 1521 家，销售收入同比增长 1.93%；实现归属于上市公司股东的净利润 5,411.7 万元。" data-title="苏宁易购：股价首次低于 1 元，存在可能因股价低于面值被终止上市的风险" data-date="12-24 22:57" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-24 22:57</span>
          <span class="news-item-title">苏宁易购：股价首次低于 1 元，存在可能因股价低于面值被终止上市的风险</span>
          <span class="news-value-point">💡 IT之家 12 月 24 日消息，苏宁易购集团股份有限公司今晚发布公告，公司股票 2026 年 12 月 24 日收盘价为 0.99 元 / 股…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/047/224.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 24 日消息，据理想汽车产品经理 @若愚_Allen 今日透露，新一代理想 L6 的流媒体后视镜后装产品现已上线。该产品官方售价为 3499 元，限时上新价为 2999 元，适用于未搭载流媒体后视镜的新一代理想 L6 车型。据介绍，该后装流媒体后视镜无法复用 2025 年之前的款式，原因是新一代理想 L6 采用了新一代电子电器架构平台，适配工作需从最底层重新做起，全部推倒重来。产品在功能上与前代及前装版本没有区别。在硬件配置方面，该后视镜采用前装同款 8M 像素摄像头与内后视镜，搭配 120° 超宽视角，官方称可真实还原路况。画面具备清晰低延迟、色彩细腻真实的特点，越过后舱娱乐屏、后排座椅与头枕的阻隔，将后方画面直达主驾驶视线。IT之家注意到，用户可通过车机调整画面亮度、" data-title="新一代理想 L6 流媒体后视镜上线，限时 2999 元无损安装" data-date="12-24 22:55" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-24 22:55</span>
          <span class="news-item-title">新一代理想 L6 流媒体后视镜上线，限时 2999 元无损安装</span>
          <span class="news-value-point">💡 IT之家 12 月 24 日消息，据理想汽车产品经理 @若愚_Allen 今日透露，新一代理想 L6 的流媒体后视镜后装产品现已上线</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/laptops/macbooks/grab-apples-macbook-air-with-m5-at-usd300-off-best-buy-discounts-every-13-inch-and-15-inch-configuration-for-christmas" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Apple&#39;s M5-powered MacBook Air lineup gets a Christmas discount, with the base 13-inch model dropping to $999 and the larger 15-inch version starting at $1,199." data-title="Grab Apple&#39;s MacBook Air with M5 at $300 off — Best Buy discounts every 13-inch and 15-inch configuration for Christmas" data-date="12-24 22:49" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-24 22:49</span>
          <span class="news-item-title">Grab Apple's MacBook Air with M5 at $300 off — Best Buy discounts every 13-inch and 15-inch configuration for Christmas</span>
          <span class="news-value-point">💡 Apple's M5-powered MacBook Air lineup gets a Christmas discount, with th…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/047/223.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 24 日消息，米哈游联合创始人蔡浩宇创立的 AI 公司 Anuttacon 旗下游戏《Whispers from the Star》（《星之低语》）今日正式停服，12 月 23 日为最后运营日。该作在国内市场于 2025 年 8 月登陆 Steam 平台，国区售价 33.99 元，运营约 16 个月。据 Steam 停服及退款公告，本次停服原因为公司政策调整，游戏服务器已正式关闭。《星之低语》是一款 AI 驱动的科幻互动叙事游戏，玩家通过实时语音、文字与受困在外星球的宇航员 Stella 自由对话，角色的语言、情绪和行为会根据交流内容动态变化。退款方面，官方同步开放自愿全额退款通道：玩家需在 2027 年 2 月 23 日 23:59（UTC+8）前，将 Steam 购买" data-title="米哈游联创蔡浩宇主导 AI 游戏《星之低语》上线 16 个月停服，开放全额退款" data-date="12-24 22:44" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-24 22:44</span>
          <span class="news-item-title">米哈游联创蔡浩宇主导 AI 游戏《星之低语》上线 16 个月停服，开放全额退款</span>
          <span class="news-value-point">💡 IT之家 12 月 24 日消息，米哈游联合创始人蔡浩宇创立的 AI 公司 Anuttacon 旗下游戏《Whispers from the S…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/047/222.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 24 日消息，据科技媒体 Windows Central 今天报道，Saber Interactive CEO 马特・卡奇表示，此前泄露的《星球大战：旧共和国武士 重制版》预告片出现 XGP 标志纯属失误，本作不会首发加入 XBOX Game Pass 订阅库。IT之家从原报道获悉，这款游戏的预告片在 TGA 2026 正式亮相时，有关 XGP 的内容已经被移除。马特・卡奇表示，这款游戏是他们有史以来开发成本最高的游戏，且由于合作伙伴的坚决反对，本作开发过程中并未使用 AI。此外，这名 CEO 表示，考虑到公司在这款游戏上投入了大量资源，《星球大战：旧共和国武士 2》也有可能会迎来重制。" data-title="Saber Interactive：《星球大战：旧共和国武士 重制版》游戏首发不会加入 XGP" data-date="12-24 22:43" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-24 22:43</span>
          <span class="news-item-title">Saber Interactive：《星球大战：旧共和国武士 重制版》游戏首发不会加入 XGP</span>
          <span class="news-value-point">💡 IT之家 12 月 24 日消息，据科技媒体 Windows Central 今天报道，Saber Interactive CEO 马特・卡奇表…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/047/220.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 24 日消息，华为官方今日宣布，近日，巴基斯坦移动通信运营商 Zong（中国移动的子公司）携手华为，正式交付伊斯兰堡国际机场 5G 室内网络，建成巴基斯坦首个 5G 室内网络项目。据介绍，传统室内网络方案已难以满足机场复杂场景下的 5G 网络需求。针对机场广覆盖、高容量和智能运维需求，Zong 采用华为 1.8G+2.1G+2.6G 三频一体化 LampSite pRRU 解决方案，提升了网络性能与建设运营效率：三频合一：方案通过三频融合设计，实现航站楼重点区域 5G 深度覆盖。实测下行平均速率提升 10 倍，有效改善高峰时段网络拥塞。灵活扩容：方案采用极简光纤架构，简化网络部署，缩短建设周期。同时，方案支持 4×4 MIMO，相比传统 DAS 的 2×2 MIMO 具备" data-title="正式交付：华为联合中国移动子公司 Zong 建成巴基斯坦首个 5G 室内网络" data-date="12-24 22:31" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-24 22:31</span>
          <span class="news-item-title">正式交付：华为联合中国移动子公司 Zong 建成巴基斯坦首个 5G 室内网络</span>
          <span class="news-value-point">💡 IT之家 12 月 24 日消息，华为官方今日宣布，近日，巴基斯坦移动通信运营商 Zong（中国移动的子公司）携手华为，正式交付伊斯兰堡国际机场…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-24/10754396.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网成都12月24日电 (王利文)“安全不是成本，是保命的本钱。”12月24日，四川省人民政府新闻办公室在四川新闻发布厅举行“万千气象看四川·起步奋进‘十五五’”系列主题新闻发布会，解读《四川省应急管理“十五五”规划》(下称《规划》)。四川省应急管理厅厅长刘襄渝表示，“十五五”期间，四川将着眼“防”字做文章，推动应急管理从“治已病”向“治未病”转变，把重大风险隐患当成事故来对待，让群众在灾害面前多一分安心、少一分损失。" data-title="四川应急管理“十五五”期间将着眼“防”字做文章" data-date="12-24 22:21" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-24 22:21</span>
          <span class="news-item-title">四川应急管理“十五五”期间将着眼“防”字做文章</span>
          <span class="news-value-point">💡 中新网成都12月24日电 (王利文)“安全不是成本，是保命的本钱</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-24/10754405.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新社厦门12月24日电 (李思源 沈琦)“这里既浪漫又古色古香，今天我精心穿搭，来定格人生最重要的时刻。”24日在厦门鼓浪屿婚姻登记中心，来自河北秦皇岛的青年于一凡领取“甜蜜证婚书”前对记者表示。" data-title="花好月圆逢佳期 各地新人赴鼓浪屿领取“甜蜜证婚书”" data-date="12-24 22:21" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-24 22:21</span>
          <span class="news-item-title">花好月圆逢佳期 各地新人赴鼓浪屿领取“甜蜜证婚书”</span>
          <span class="news-value-point">💡 中新社厦门12月24日电 (李思源 沈琦)“这里既浪漫又古色古香，今天我精心穿搭，来定格人生最重要的时刻</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-24/10754416.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网永州12月24日电 (唐小晴 王庚娣)近期，湖南永州冷水滩区遭遇断崖式降温，寒潮来得急、降幅大。当前正值大棚辣椒上市、脐橙集中采摘的关键阶段，低温冻害、田间湿冻容易造成蔬果落果、裂果和病害，影响农产品产量与市场销路。" data-title="湖南冷水滩农技服务进田间 护航冬季果蔬稳产保收" data-date="12-24 22:20" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-24 22:20</span>
          <span class="news-item-title">湖南冷水滩农技服务进田间 护航冬季果蔬稳产保收</span>
          <span class="news-value-point">💡 中新网永州12月24日电 (唐小晴 王庚娣)近期，湖南永州冷水滩区遭遇断崖式降温，寒潮来得急、降幅大</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-24/10754392.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网银川12月24日电 (杨迪 李琪梁)12月24日，“榜样领航奋进宁夏”先进典型集中学习宣传活动在银川市工人文化宫举办。300余名各界代表齐聚现场，活动通过主题短片、情景演绎等方式，讲述宁夏先进典型的真实经历。" data-title="宁夏举办先进典型集中学习宣传活动 凡人微光闪耀塞上大地" data-date="12-24 22:17" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-24 22:17</span>
          <span class="news-item-title">宁夏举办先进典型集中学习宣传活动 凡人微光闪耀塞上大地</span>
          <span class="news-value-point">💡 中新网银川12月24日电 (杨迪 李琪梁)12月24日，“榜样领航奋进宁夏”先进典型集中学习宣传活动在银川市工人文化宫举办</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/24/us/fraternities-jane-doe-sexual-assault.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="The Times analyzed 15 years of lawsuits against fraternities and universities across the country, many filed by women named only as Jane Doe." data-title="Decades Apart, Jane Does Who Fought Fraternities Tell the Same Story" data-date="12-24 22:17" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-24 22:17</span>
          <span class="news-item-title">Decades Apart, Jane Does Who Fought Fraternities Tell the Same Story</span>
          <span class="news-value-point">💡 The Times analyzed 15 years of lawsuits against fraternities and univers…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-24/10754451.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网12月24日电 据“中国海警”微信公众号消息，12月24日9时17分，中国海警局接马来西亚海事执法局通报，一艘马来西亚籍游艇在中国黄岩岛西北约110海里处发生电力故障，船上共有4名马来西亚籍船员，请求中国海警协助搜救。" data-title="中国海警在黄岩岛附近海域紧急救援4名马来西亚籍船员" data-date="12-24 22:15" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-24 22:15</span>
          <span class="news-item-title">中国海警在黄岩岛附近海域紧急救援4名马来西亚籍船员</span>
          <span class="news-value-point">💡 中新网12月24日电 据“中国海警”微信公众号消息，12月24日9时17分，中国海警局接马来西亚海事执法局通报，一艘马来西亚籍游艇在中国黄岩岛西…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-24/10754385.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网江门12月24日电 (记者 蔡敏婕)广东交通集团24日发布消息，广台高速公路开平至台山段(简称“广台高速开台段”)土建施工合同签约仪式暨建设动员大会当天在江门举行，标志着项目正式进入全面建设阶段。" data-title="广台高速开台段全面开工 将打通广州至台山“断头路”" data-date="12-24 22:13" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-24 22:13</span>
          <span class="news-item-title">广台高速开台段全面开工 将打通广州至台山“断头路”</span>
          <span class="news-value-point">💡 中新网江门12月24日电 (记者 蔡敏婕)广东交通集团24日发布消息，广台高速公路开平至台山段(简称“广台高速开台段”)土建施工合同签约仪式暨建…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-24/10754423.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网双鸭山12月24日电 题：黑龙江宝清县：公益金“浇红”黑土地 密营烽火照亮振兴路" data-title="黑龙江宝清县：公益金“浇红”黑土地 密营烽火照亮振兴路" data-date="12-24 22:13" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-24 22:13</span>
          <span class="news-item-title">黑龙江宝清县：公益金“浇红”黑土地 密营烽火照亮振兴路</span>
          <span class="news-value-point">💡 中新网双鸭山12月24日电 题：黑龙江宝清县：公益金“浇红”黑土地 密营烽火照亮振兴路</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-24/10754441.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网广州12月24日电 (记者 蔡敏婕)连日来，威宁洋芋、威宁党参等特色物产形象走进广州地铁，依托湾区核心交通流量窗口开展品牌推介与消费帮扶宣传，把乌蒙高原的地道风味、大美风光送到广大市民乘客眼前。" data-title="乌蒙好物进羊城 贵州威宁特色物产形象亮相广州" data-date="12-24 22:12" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-24 22:12</span>
          <span class="news-item-title">乌蒙好物进羊城 贵州威宁特色物产形象亮相广州</span>
          <span class="news-value-point">💡 中新网广州12月24日电 (记者 蔡敏婕)连日来，威宁洋芋、威宁党参等特色物产形象走进广州地铁，依托湾区核心交通流量窗口开展品牌推介与消费帮扶宣…</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-24 22:59（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
