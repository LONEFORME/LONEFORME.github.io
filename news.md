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
      <span>2026-12-16 14:01 抓取更新</span>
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
  <div class="ov-item"><span class="ov-num">7</span><span class="ov-label">独立信源</span></div>
  <div class="ov-item"><span class="ov-num">4</span><span class="ov-label">覆盖频道</span></div>
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×22 · 天空体育×14</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.chinanews.com.cn/gn/2026/12-16/10749634.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月16日电 (记者 马帅莎)据中科宇航消息，北京时间12月16日11时21分，力箭一号遥十六运载火箭在山东日照附近海域点火升空，采用“一箭双星”方式，将中国移动03星、泰景六号卫星送入预定轨道。至此，力箭一号运载火箭2026年度7次发射任务，全部取得圆满成功。" data-title="海上一箭双星 力箭一号运载火箭首次实施低倾角轨道发射" data-date="12-16 13:53" data-source="中国新闻网">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
        <span class="hero-featured-date">🕒 12-16 13:53</span>
      </div>
      <h2 class="hero-featured-title">海上一箭双星 力箭一号运载火箭首次实施低倾角轨道发射</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.ithome.com/1/042/681.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 16 日消息，科技媒体 The Information 今天（12 月 16 日）发布博文，报道称上周在美国国会众议院情报委员会的闭门听证会（10 天内第三场）上，英伟达首席执行官黄仁勋承认与多名外国女性有染。IT之家此前报道，他于 11 月 8 日向员工致信，承认曾对结婚 40 多年的妻子不忠。在黄仁勋被免职前一天，有媒体报道称，其与英伟达医疗保健业务副总裁、直接下属金伯利 · 鲍威尔存在婚外情。其辞职后，又有报道称其与另一名未具名员工存在亲密关系。报道称在本次闭门听证会上，黄仁勋作证承认与外国女性发生性关系的人数，多于此前公开承认的范围。根据 CNBC 报道，其中一名是斯洛文尼亚籍女性，此前并未被报道。消息称在本次闭门听证会上，黄仁勋没有说出相关女性的身份，也没有提供" data-title="10 天内第三场：英伟达黄仁勋承认更多婚外情对象，涉及多名外国女性" data-date="12-16 13:35" data-source="IT之家">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-cn">🇨🇳 IT之家</span>
      </div>
      <p class="hero-sub-title">10 天内第三场：英伟达黄仁勋承认更多婚外情对象，涉及多名外国女性</p>
    </a>
    <a class="hero-sub-card" href="https://www.ithome.com/1/042/682.htm" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="IT之家 12 月 16 日消息，比亚迪已就方程豹钛 7（英国市场名称为 Ti 7）的外观设计纠纷向英国高等法院提起诉讼，依法应对海外设计权争议。案件目前已提交至该院专利法院，比亚迪请求宣告捷豹路虎卫士（Defender）SUV 的相关外观设计权无效。比亚迪英国方面表示，钛 7 车型由公司自主、独立设计，公司否认该车型侵犯捷豹路虎的知识产权，并将通过一切可用的法律途径维护自身立场。此前，荷兰海牙地区法院于 11 月 20 日发布临时禁令，限制涉案比亚迪企业在欧盟境内生产和销售 Ti 7。比亚迪表示将提起上诉。据IT之家此前报道，当地时间 11 月 11 日，荷兰海牙法院正式驳回捷豹路虎提出的证据保全申请，不同意其对比亚迪相关办公资料开展突击搜查、调取内部研发文件的诉求。捷豹路虎曾以外观争议为" data-title="比亚迪在英国起诉捷豹路虎，请求宣告卫士相关外观设计权无效" data-date="12-16 13:45" data-source="IT之家">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-cn">🇨🇳 IT之家</span>
      </div>
      <p class="hero-sub-title">比亚迪在英国起诉捷豹路虎，请求宣告卫士相关外观设计权无效</p>
    </a>
    <a class="hero-sub-card" href="https://www.ithome.com/1/042/685.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 16 日消息，塔防游戏《植物大战僵尸 2》今日官宣正式登陆华为鸿蒙 HarmonyOS 平台。游戏官方表示：“种植物，打僵尸，还是原来的味道。”IT之家查询获悉，《植物大战僵尸 2》是经典塔防游戏《植物大战僵尸》的全新正版续作，于 2013 年 8 月 1 日正式登陆中国大陆市场，至今已有 10 余年历史，在国内由拓维信息代理，实行“免费下载、道具内购”模式。据介绍，本作沿袭了经典的“收集阳光，种植物，打僵尸”玩法。现今，《植物大战僵尸 2》已有 18 个时空世界，和超 300 株各具特色的植物。每一个时空世界和秘境都有着新奇有趣的玩法机制、富有时代特色植物和僵尸。游戏简介如下：《植物大战僵尸 2》是经典塔防游戏《植物大战僵尸》的续作，故事围绕着由一个玉米卷引起的时空穿越" data-title="童年经典塔防游戏《植物大战僵尸 2》今日登陆华为鸿蒙 HarmonyOS 平台" data-date="12-16 13:54" data-source="IT之家">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-cn">🇨🇳 IT之家</span>
      </div>
      <p class="hero-sub-title">童年经典塔防游戏《植物大战僵尸 2》今日登陆华为鸿蒙 HarmonyOS 平台</p>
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
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-16/10749634.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月16日电 (记者 马帅莎)据中科宇航消息，北京时间12月16日11时21分，力箭一号遥十六运载火箭在山东日照附近海域点火升空，采用“一箭双星”方式，将中国移动03星、泰景六号卫星送入预定轨道。至此，力箭一号运载火箭2026年度7次发射任务，全部取得圆满成功。" data-title="海上一箭双星 力箭一号运载火箭首次实施低倾角轨道发射" data-date="12-16 13:53" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-16 13:53</span>
          <span class="news-item-title">海上一箭双星 力箭一号运载火箭首次实施低倾角轨道发射</span>
          <span class="news-value-point">💡 中新社北京12月16日电 (记者 马帅莎)据中科宇航消息，北京时间12月16日11时21分，力箭一号遥十六运载火箭在山东日照附近海域点火升空，采…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-16/10749617.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网海口12月16日电 (记者 张茜翼)从一张养老床位、一顿长者饭堂的热饭，到一条乡村道路的命名、一笔慈善捐赠的落地——民政工作正以更细密的针脚，织进海南百姓的日常。" data-title="海南“十五五”民政规划：兜底保障网更密 养老服务更优" data-date="12-16 13:38" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-16 13:38</span>
          <span class="news-item-title">海南“十五五”民政规划：兜底保障网更密 养老服务更优</span>
          <span class="news-value-point">💡 中新网海口12月16日电 (记者 张茜翼)从一张养老床位、一顿长者饭堂的热饭，到一条乡村道路的命名、一笔慈善捐赠的落地——民政工作正以更细密的针…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-16/10749619.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月16日电 12月16日，国务院台办举行例行新闻发布会，在会上，有记者问，上海台北城市论坛今天在台北举行，台北市长蒋万安致辞表示，“对话才能促进共好，和平才能追求美好。在当下，两岸飞机船舰的呼啸与对峙越少，双城和平对话的共好和美好就会越多”。请问对蒋万安的讲话有何评论？" data-title="国台办：支持包括两岸城市交流在内各领域交流合作" data-date="12-16 13:32" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-16 13:32</span>
          <span class="news-item-title">国台办：支持包括两岸城市交流在内各领域交流合作</span>
          <span class="news-value-point">💡 中新网12月16日电 12月16日，国务院台办举行例行新闻发布会，在会上，有记者问，上海台北城市论坛今天在台北举行，台北市长蒋万安致辞表示，“对…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-16/10749614.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月16日电 12月16日，国务院台办举行例行新闻发布会。在会上，有记者就“民进党当局大搞用语审查与双重标准，刻意在日常生活中制造分化对立”相关问题提问。" data-title="国台办：民进党当局妄图强行抹去台湾同胞的中华文化印记注定徒劳" data-date="12-16 13:29" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-16 13:29</span>
          <span class="news-item-title">国台办：民进党当局妄图强行抹去台湾同胞的中华文化印记注定徒劳</span>
          <span class="news-value-point">💡 中新网12月16日电 12月16日，国务院台办举行例行新闻发布会</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-16/10749611.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月16日电 12月16日，国务院台办举行例行新闻发布会。有记者问，大陆各地陆续进入冰雪旅游旺季，非常多台湾年轻人、台湾学生来大陆第一次看到初雪非常激动，请问近期大陆有哪些面向台湾青年的冰雪体验及冬季交流活动？能否为台湾年轻人进行推荐？" data-title="国台办推荐台胞来大陆体验冰雪活动" data-date="12-16 13:17" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-16 13:17</span>
          <span class="news-item-title">国台办推荐台胞来大陆体验冰雪活动</span>
          <span class="news-value-point">💡 中新网12月16日电 12月16日，国务院台办举行例行新闻发布会</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-16/10749610.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月16日电 12月16日，国务院台办举行例行新闻发布会。对于中国国民党主席郑丽文在台湾地区“九合一”选举落幕后发表的相关谈话，国台办发言人陈斌华在回应台媒提问时表示，两岸同胞对于加强两岸交流合作、维护台海和平稳定有共同的期盼。国共两党在坚持“九二共识”、反对“台独”的共同政治基础上，开展机制化交流交往，保持良性互动，增进政治互信，推动两岸关系和平发展、融合发展，共促民族复兴伟业，有利于增进两岸同胞福祉，符合人民愿望，顺应历史大势。" data-title="国台办回应郑丽文涉“九合一”选举谈话" data-date="12-16 13:16" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-16 13:16</span>
          <span class="news-item-title">国台办回应郑丽文涉“九合一”选举谈话</span>
          <span class="news-value-point">💡 中新网12月16日电 12月16日，国务院台办举行例行新闻发布会</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-16/10749602.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月16日电 12月16日，国务院台办举行例行新闻发布会。有记者问，据报道，台湾安全人士称，今年大陆对台“认知作战”与“介选”规模创高。请问对此有何回应？" data-title="国台办驳斥岛内所谓“介选”指控：完全是无中生有、造谣抹黑" data-date="12-16 13:12" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-16 13:12</span>
          <span class="news-item-title">国台办驳斥岛内所谓“介选”指控：完全是无中生有、造谣抹黑</span>
          <span class="news-value-point">💡 中新网12月16日电 12月16日，国务院台办举行例行新闻发布会</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-16/10749583.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月16日电 中国官方16日通报，吉林省委常委、统战部部长邱江涉嫌严重违纪违法，目前正接受中央纪委国家监委纪律审查和监察调查。" data-title="吉林省委常委、统战部部长邱江任上被查" data-date="12-16 13:01" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-16 13:01</span>
          <span class="news-item-title">吉林省委常委、统战部部长邱江任上被查</span>
          <span class="news-value-point">💡 中新社北京12月16日电 中国官方16日通报，吉林省委常委、统战部部长邱江涉嫌严重违纪违法，目前正接受中央纪委国家监委纪律审查和监察调查</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cqlym31n3n1ko/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="shizheng" data-summary="《泰晤士报》详细披露了披露了英国驻美大使向首相贝安德提交的一份备忘录。" data-title="唐宁街调查英国大使特朗普简报如何外泄" data-date="12-16 11:50" data-source="BBC">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-16 11:50</span>
          <span class="news-item-title">唐宁街调查英国大使特朗普简报如何外泄</span>
          <span class="news-value-point">💡 《泰晤士报》详细披露了披露了英国驻美大使向首相贝安德提交的一份备忘录</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-16/10749557.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="日本政府计划于年内修订《国家安全保障战略》《国家防卫战略》《防卫力量整备计划》(简称“安保三文件”)。近日，媒体披露了草案修订新动向，包括提出所谓“四大支柱”、推动发展多款先进武器，筹谋军民两用领域布局等。" data-title="拼凑作战体系 发展先进武器 日本安保政策转向释放危险信号" data-date="12-16 11:30" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-16 11:30</span>
          <span class="news-item-title">拼凑作战体系 发展先进武器 日本安保政策转向释放危险信号</span>
          <span class="news-value-point">💡 日本政府计划于年内修订《国家安全保障战略》《国家防卫战略》《防卫力量整备计划》(简称“安保三文件”)</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-16/10749552.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="当地时间15日，日本长崎包括核爆受害者团体在内的71个民间组织发表联合声明，反对日本政府为“无核三原则”设置例外规定，同时反对日本拥有核动力潜艇。这一联合声明已被邮寄给首相官邸和防卫省等单位。" data-title="日本民间组织发表联合声明 反对为“无核三原则”设置例外规定" data-date="12-16 11:24" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-16 11:24</span>
          <span class="news-item-title">日本民间组织发表联合声明 反对为“无核三原则”设置例外规定</span>
          <span class="news-value-point">💡 当地时间15日，日本长崎包括核爆受害者团体在内的71个民间组织发表联合声明，反对日本政府为“无核三原则”设置例外规定，同时反对日本拥有核动力潜艇</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-16/10749549.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="“他们该有多么痛恨毒气、痛恨战争。”12月13日，南京大屠杀死难者国家公祭日，78岁的日本老人山内静代步入位于哈尔滨的侵华日军第七三一部队(简称731部队)罪证陈列馆，站在复原人体毒气实验的展厅里，她哽咽落泪。" data-title="走进731部队旧址，日本老人泪洒展厅" data-date="12-16 11:22" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-16 11:22</span>
          <span class="news-item-title">走进731部队旧址，日本老人泪洒展厅</span>
          <span class="news-value-point">💡 “他们该有多么痛恨毒气、痛恨战争</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-16/10749542.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="近日，四名来自日本的和平人士走进哈尔滨侵华日军第七三一部队罪证陈列馆，参加第十三个南京大屠杀死难者国家公祭日悼念活动，并参观罪证陈列馆和七三一部队遗址。他们表示，日本政府要正视和承认侵华历史，不能让错误重演。" data-title="“错误不能重演” 日本和平人士走进七三一部队遗址" data-date="12-16 11:16" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-16 11:16</span>
          <span class="news-item-title">“错误不能重演” 日本和平人士走进七三一部队遗址</span>
          <span class="news-value-point">💡 近日，四名来自日本的和平人士走进哈尔滨侵华日军第七三一部队罪证陈列馆，参加第十三个南京大屠杀死难者国家公祭日悼念活动，并参观罪证陈列馆和七三一部…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-16/10749533.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月16日电 据印度亚洲国际新闻社16日报道，印度东部西孟加拉邦一座煤矿13日晚发生爆炸，已造成7名矿工死亡。地方官员表示，遇难者家属已接到通知。" data-title="印度东部煤矿爆炸已致7人死亡" data-date="12-16 11:03" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-16 11:03</span>
          <span class="news-item-title">印度东部煤矿爆炸已致7人死亡</span>
          <span class="news-value-point">💡 中新网12月16日电 据印度亚洲国际新闻社16日报道，印度东部西孟加拉邦一座煤矿13日晚发生爆炸，已造成7名矿工死亡</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-16/10749525.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="哥伦比亚走读大学教授塔蒂亚娜·赫尔韦斯近日在接受新华社记者采访时表示，中国提出的倡议有助于凝聚国际共识。" data-title="哥伦比亚学者：中国提出的倡议有助于凝聚国际共识" data-date="12-16 11:01" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-16 11:01</span>
          <span class="news-item-title">哥伦比亚学者：中国提出的倡议有助于凝聚国际共识</span>
          <span class="news-value-point">💡 哥伦比亚走读大学教授塔蒂亚娜·赫尔韦斯近日在接受新华社记者采访时表示，中国提出的倡议有助于凝聚国际共识</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.ithome.com/1/042/681.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 16 日消息，科技媒体 The Information 今天（12 月 16 日）发布博文，报道称上周在美国国会众议院情报委员会的闭门听证会（10 天内第三场）上，英伟达首席执行官黄仁勋承认与多名外国女性有染。IT之家此前报道，他于 11 月 8 日向员工致信，承认曾对结婚 40 多年的妻子不忠。在黄仁勋被免职前一天，有媒体报道称，其与英伟达医疗保健业务副总裁、直接下属金伯利 · 鲍威尔存在婚外情。其辞职后，又有报道称其与另一名未具名员工存在亲密关系。报道称在本次闭门听证会上，黄仁勋作证承认与外国女性发生性关系的人数，多于此前公开承认的范围。根据 CNBC 报道，其中一名是斯洛文尼亚籍女性，此前并未被报道。消息称在本次闭门听证会上，黄仁勋没有说出相关女性的身份，也没有提供" data-title="10 天内第三场：英伟达黄仁勋承认更多婚外情对象，涉及多名外国女性" data-date="12-16 13:35" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-16 13:35</span>
          <span class="news-item-title">10 天内第三场：英伟达黄仁勋承认更多婚外情对象，涉及多名外国女性</span>
          <span class="news-value-point">💡 IT之家 12 月 16 日消息，科技媒体 The Information 今天（12 月 16 日）发布博文，报道称上周在美国国会众议院情报委…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/042/676.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 16 日消息，在今天的 2026 火山引擎原动力大会上，字节跳动火山引擎正式推出 Seedance 2.6 模型。根据介绍，新版本在多模态任务、基础稳定性、专业视频质量、创意发挥四大方向都迎来了升级：强化参考、编辑、延长任务能力，改善运动稳定性、指令遵循、内容一致性，提升剪辑、调度、特效成片效果。火山引擎总裁谭待介绍，Seedance 2.6 将提供旗舰版和 Flash 版两个版本，API 将于近期上线。该模型是目前能力覆盖最全面、表现最均衡的新一代 SOTA 视频生成模型。目前，Seedance 已落地广告、制造、影视，用户破 4000 万，同步合作 Adobe、Canva 等，还牵手吕克 · 贝松、李连杰等参与 IP 创作。火山引擎最后透露，Seedance 3.0" data-title="AI“再现”李连杰武打场面：字节跳动发布 Seedance 2.6，号称能力覆盖最全面、表现最均衡新一代 SOTA 视频生成模型" data-date="12-16 13:15" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-16 13:15</span>
          <span class="news-item-title">AI“再现”李连杰武打场面：字节跳动发布 Seedance 2.6，号称能力覆盖最全面、表现最均衡新一代 SOTA 视频生成模型</span>
          <span class="news-value-point">💡 IT之家 12 月 16 日消息，在今天的 2026 火山引擎原动力大会上，字节跳动火山引擎正式推出 Seedance 2.6 模型</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cm930zv221dyo/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="keji" data-summary="Anthropic共同创办人克拉克表示，人工智能界多名领军人物长期预言的所谓“奇点”，如今已开始出现。" data-title="Anthropic：人类无法再跟上AI发展的时代已经来临" data-date="12-16 12:48" data-source="BBC">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-16 12:48</span>
          <span class="news-item-title">Anthropic：人类无法再跟上AI发展的时代已经来临</span>
          <span class="news-value-point">💡 Anthropic共同创办人克拉克表示，人工智能界多名领军人物长期预言的所谓“奇点”，如今已开始出现</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/042/608.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 16 日消息，据《科创板日报》，在今天（16 日）上午的 OPPO INNO DAY 未来科技大会上，OPPO 首席产品官刘作虎宣布智能影像产品线正式成立，旗下首款云台相机即将亮相。本月起，刘作虎就曾密集预热一款“新相机”：双摄、1 英寸、超大光圈、17 档动态范围样样都有。他强调：“对这台相机来说，参数是最不重要的。”早在今年 6 月，博主 @数码闲聊站 便爆料称 OPPO 和 vivo 的手持 Pocket 云台相机将采用 200Mp 1/1.12&quot; 超级大底主摄，有望与哈苏 / 蔡司联名，内置“旗舰级”芯片，支持生态互联，无缝存图修图发图。据悉，OPPO 此前已成立 AI 新硬件实验室，并推出全天候主动式 AI 硬件 ——AI 心力球。据IT之家了解，这是一款可穿戴" data-title="OPPO 成立智能影像产品线，旗下首款云台相机即将亮相" data-date="12-16 10:33" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-16 10:33</span>
          <span class="news-item-title">OPPO 成立智能影像产品线，旗下首款云台相机即将亮相</span>
          <span class="news-value-point">💡 IT之家 12 月 16 日消息，据《科创板日报》，在今天（16 日）上午的 OPPO INNO DAY 未来科技大会上，OPPO 首席产品官刘…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/042/607.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 16 日消息，半导体研究机构 @SemiAnalysis_ 今天（12 月 16 日）在 X 平台发布推文，称 OpenAI 已提交其首款自研 AI 推理芯片 Jalapeño 的 AgentX 基准测试成绩，每瓦性能是英伟达 Vera Rubin NVL72 的 17 倍。IT之家查询公开资料，AgentX 是 SemiAnalysis 旗下 InferenceX 平台里的 AI 智能体推理基准场景，主要用于测试推理系统处理完整的长上下文、多轮编码智能体会话的能力。而每瓦性能（Performance per Watt）主要衡量系统每消耗 1 瓦电力，能完成多少计算工作是衡量能效的核心指标。OpenAI 在本轮提交的测试中，为证明 Jalapeño 是通用芯片，选择在 M" data-title="17 倍能效：OpenAI 首款自研芯片 Jalapeño 交出 AI 推理答卷，硬刚英伟达 Vera Rubin NVL72" data-date="12-16 10:31" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-16 10:31</span>
          <span class="news-item-title">17 倍能效：OpenAI 首款自研芯片 Jalapeño 交出 AI 推理答卷，硬刚英伟达 Vera Rubin NVL72</span>
          <span class="news-value-point">💡 IT之家 12 月 16 日消息，半导体研究机构 @SemiAnalysis_ 今天（12 月 16 日）在 X 平台发布推文，称 OpenAI…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/042/575.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 16 日消息，消息源 Lanzuk（yeux1122）于 12 月 14 日在 Naver 博客发帖，称高通第六代骁龙 8 超级至尊版（Snapdragon 8 Elite Extreme Gen 6，型号 SM8975）芯片采购价约为 320 至 350 美元（IT之家注：现汇率约合 2,146 至 2,348 元人民币）。消息源还透露高通第六代骁龙 8 至尊版（Snapdragon 8 Elite Gen 6，型号 SM8950）芯片的采购价格约为 280 至 320 美元（现汇率约合 1,878 至 2,146 元人民币）。作为对比，2025 年的高通第五代骁龙 8 至尊版采购成本费用约为 240~280 美元（现汇率约合 1,610 ~ 1,878 元人民币），而" data-title="比前代贵约 25%：曝高通第六代骁龙 8 超级至尊版芯片采购价最高 350 美元" data-date="12-16 10:12" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-16 10:12</span>
          <span class="news-item-title">比前代贵约 25%：曝高通第六代骁龙 8 超级至尊版芯片采购价最高 350 美元</span>
          <span class="news-value-point">💡 IT之家 12 月 16 日消息，消息源 Lanzuk（yeux1122）于 12 月 14 日在 Naver 博客发帖，称高通第六代骁龙 8 …</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/042/574.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 16 日消息，在 OpenAI 于当地时间周一晚间发布的长文中，隐藏着一则关于组织架构调整的重要消息。在这篇文章底部的脚注中，OpenAI 及其“对齐”（alignment）负责人 Kai Chen 宣布，该人工智能实验室将旗下的“RSI”团队（即“递归自我改进”——Recursive Self-Improvement 的缩写）更名为了“研究智能”（Research Intelligence）团队。脚注中写道，原先的名称“容易让人产生误解，让人以为我们打算让 AI 系统在没有人类指导或监督的情况下，自行构建它们的‘继任者’”。“递归自我改进”（RSI）是指人工智能模型自行构建出更优模型的过程；随着一代又一代的不断“蜕变”，该模型还能持续进化。尽管一些实验室将其视为加速人工" data-title="改名避嫌？OpenAI 悄悄把 RSI 团队更名为研究智能团队" data-date="12-16 10:11" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-16 10:11</span>
          <span class="news-item-title">改名避嫌？OpenAI 悄悄把 RSI 团队更名为研究智能团队</span>
          <span class="news-value-point">💡 IT之家 12 月 16 日消息，在 OpenAI 于当地时间周一晚间发布的长文中，隐藏着一则关于组织架构调整的重要消息</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cm0ev0gz9vvdo/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="keji" data-summary="Nvidia（辉达／英伟达）首席执行官卷入丑闻，竞争对手芯片制造商能否趁机蚕食其市场份额？" data-title="Nvidia丑闻会否让竞争对手得利？" data-date="12-16 08:16" data-source="BBC">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-16 08:16</span>
          <span class="news-item-title">Nvidia丑闻会否让竞争对手得利？</span>
          <span class="news-value-point">💡 Nvidia（辉达／英伟达）首席执行官卷入丑闻，竞争对手芯片制造商能否趁机蚕食其市场份额</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/15/us/politics/nvidia-chief-affairs-testimony.html" target="_blank" rel="noopener" data-cat="keji" data-summary="英伟达首席执行官上周披露了更多情况，引发了人们对他在国会委员会宣誓作证时明显存在前后不一的疑问。" data-title="Jensen Huang, Nvidia CEO, Admitted Sex With More Foreign Women, Prompting Concerns" data-date="12-16 08:12" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-16 08:12</span>
          <span class="news-item-title">Nvidia首席执行官黄仁勋承认与多名外籍女性发生性关系，引发担忧</span>
          <span class="news-item-title-en">Jensen Huang, Nvidia CEO, Admitted Sex With More Foreign Women, Prompting Concerns</span>
          <span class="news-value-point">💡 英伟达首席执行官上周披露了更多情况，引发了人们对他在国会委员会宣誓作证时明显存在前后不一的疑问</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/15/goodfire-one-of-openais-safety-auditors-raises-200m-at-2-1b-valuation/" target="_blank" rel="noopener" data-cat="keji" data-summary="Goodfire成立于2024年，是OpenAI最近聘请的少数几家公司之一，旨在帮助OpenAI更好地了解（和控制）其所创建的强大模型。" data-title="Goodfire, one of OpenAI’s safety auditors, raises $200M at $2.1B valuation" data-date="12-16 07:35" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-16 07:35</span>
          <span class="news-item-title">OpenAI的安全审计机构之一Goodfire以21亿美元的估值筹集了2亿美元资金</span>
          <span class="news-item-title-en">Goodfire, one of OpenAI’s safety auditors, raises $200M at $2.1B valuation</span>
          <span class="news-value-point">💡 Goodfire成立于2024年，是OpenAI最近聘请的少数几家公司之一，旨在帮助OpenAI更好地了解（和控制）其所创建的强大模型</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/ai-artificial-intelligence/1057060/google-gemini-mac-computer-use-free" target="_blank" rel="noopener" data-cat="keji" data-summary="Google 表示，现在 macOS 版 Gemini 应用中已免费提供“电脑使用”功能，您可以让 Gemini 在桌面上处理繁琐或重复的任务。它在后台窗口中运行，您可以在聊天中观看实时预览，适用于以下操作：" data-title="Gemini’s computer use is now free on Mac" data-date="12-16 05:45" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-16 05:45</span>
          <span class="news-item-title">Gemini 的电脑版现已在 Mac 上免费提供</span>
          <span class="news-item-title-en">Gemini’s computer use is now free on Mac</span>
          <span class="news-value-point">💡 Google 表示，现在 macOS 版 Gemini 应用中已免费提供“电脑使用”功能，您可以让 Gemini 在桌面上处理繁琐或重复的任务</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/15/nvidia-is-latest-to-challenge-jev-with-its-first-open-weight-decision-model/" target="_blank" rel="noopener" data-cat="keji" data-summary="虽然世界上有很多人仍在思考英伟达首席执行官的失宠，但其员工仍在努力工作，发运产品，包括其首个决策模型。" data-title="Nvidia is latest to challenge Jev with its first open weight decision model" data-date="12-16 05:34" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-16 05:34</span>
          <span class="news-item-title">英伟达是最新一家用其首个开放权重决策模型挑战 Jev 的公司</span>
          <span class="news-item-title-en">Nvidia is latest to challenge Jev with its first open weight decision model</span>
          <span class="news-value-point">💡 虽然世界上有很多人仍在思考英伟达首席执行官的失宠，但其员工仍在努力工作，发运产品，包括其首个决策模型</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/tech/1056950/nyt-google-ai-licensing-deal" target="_blank" rel="noopener" data-cat="keji" data-summary="《纽约时报》周二宣布，该报已与谷歌达成人工智能内容许可协议。根据这份多年期协议，谷歌可以使用《纽约时报》的文章来训练其人工智能模型，并可以在其各种产品中纳入这些文章的摘要和节选。" data-title="The New York Times reaches AI licensing deal with Google" data-date="12-16 05:09" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-16 05:09</span>
          <span class="news-item-title">《纽约时报》与谷歌达成人工智能许可协议</span>
          <span class="news-item-title-en">The New York Times reaches AI licensing deal with Google</span>
          <span class="news-value-point">💡 《纽约时报》周二宣布，该报已与谷歌达成人工智能内容许可协议</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/15/a-new-kind-of-cyberattack-is-targeting-coding-agents/" target="_blank" rel="noopener" data-cat="keji" data-summary="该病毒通过更改目标的配置文件来发挥作用，这些配置文件会在每次AI代理开始会话时被读取。" data-title="A new kind of cyberattack is targeting coding agents" data-date="12-16 04:49" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-16 04:49</span>
          <span class="news-item-title">一种新型网络攻击正在瞄准编码代理</span>
          <span class="news-item-title-en">A new kind of cyberattack is targeting coding agents</span>
          <span class="news-value-point">💡 该病毒通过更改目标的配置文件来发挥作用，这些配置文件会在每次AI代理开始会话时被读取</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/15/will-a-cuter-robot-get-physical-ai-into-homes-faster/" target="_blank" rel="noopener" data-cat="keji" data-summary="Tuesday Labs押注的是，一个可爱且有亲和力的机器人将比看起来像终结者的机器人更快地进入家庭。" data-title="Will a cuter robot get physical AI into homes faster?" data-date="12-16 04:28" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-16 04:28</span>
          <span class="news-item-title">更可爱的机器人是否会让实体人工智能更快地走进千家万户？</span>
          <span class="news-item-title-en">Will a cuter robot get physical AI into homes faster?</span>
          <span class="news-value-point">💡 Tuesday Labs押注的是，一个可爱且有亲和力的机器人将比看起来像终结者的机器人更快地进入家庭</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.ithome.com/1/042/682.htm" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="IT之家 12 月 16 日消息，比亚迪已就方程豹钛 7（英国市场名称为 Ti 7）的外观设计纠纷向英国高等法院提起诉讼，依法应对海外设计权争议。案件目前已提交至该院专利法院，比亚迪请求宣告捷豹路虎卫士（Defender）SUV 的相关外观设计权无效。比亚迪英国方面表示，钛 7 车型由公司自主、独立设计，公司否认该车型侵犯捷豹路虎的知识产权，并将通过一切可用的法律途径维护自身立场。此前，荷兰海牙地区法院于 11 月 20 日发布临时禁令，限制涉案比亚迪企业在欧盟境内生产和销售 Ti 7。比亚迪表示将提起上诉。据IT之家此前报道，当地时间 11 月 11 日，荷兰海牙法院正式驳回捷豹路虎提出的证据保全申请，不同意其对比亚迪相关办公资料开展突击搜查、调取内部研发文件的诉求。捷豹路虎曾以外观争议为" data-title="比亚迪在英国起诉捷豹路虎，请求宣告卫士相关外观设计权无效" data-date="12-16 13:45" data-source="IT之家">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-16 13:45</span>
          <span class="news-item-title">比亚迪在英国起诉捷豹路虎，请求宣告卫士相关外观设计权无效</span>
          <span class="news-value-point">💡 IT之家 12 月 16 日消息，比亚迪已就方程豹钛 7（英国市场名称为 Ti 7）的外观设计纠纷向英国高等法院提起诉讼，依法应对海外设计权争议</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13375102/sunderland-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Sunderland latest: Le Bris missing Le Fee and Xhaka for quarter" data-title="Sunderland latest: Le Bris missing Le Fee and Xhaka for quarter" data-date="12-16 06:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-16 06:00</span>
          <span class="news-item-title">桑德兰最新消息：勒·布里斯将缺席四分之一决赛，勒·费和扎卡也将缺席</span>
          <span class="news-item-title-en">Sunderland latest: Le Bris missing Le Fee and Xhaka for quarter</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/manchester-city-vs-bradford-city/report/579051" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼城以 5-0 大胜 10 人应战的布拉德福德城，轻松晋级卡拉宝杯半决赛。" data-title="Man City hammer 10-man Bradford to reach Carabao Cup semis" data-date="12-16 05:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-16 05:30</span>
          <span class="news-item-title">曼城大胜10人布拉德福德，晋级卡拉宝杯半决赛</span>
          <span class="news-item-title-en">Man City hammer 10-man Bradford to reach Carabao Cup semis</span>
          <span class="news-value-point">💡 曼城以 5-0 大胜 10 人应战的布拉德福德城，轻松晋级卡拉宝杯半决赛</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13624231/jarell-quansah-chelsea-and-man-utd-monitor-bayer-leverkusen-centreback" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="切尔西和曼联是有意将贾雷尔·夸萨带回英超的几家俱乐部之一。" data-title="Chelsea and Man Utd monitor Quansah" data-date="12-16 05:16" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-16 05:16</span>
          <span class="news-item-title">切尔西和曼联关注夸萨</span>
          <span class="news-item-title-en">Chelsea and Man Utd monitor Quansah</span>
          <span class="news-value-point">💡 切尔西和曼联是有意将贾雷尔·夸萨带回英超的几家俱乐部之一</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13025497/chelsea-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Chelsea latest: Blues unlikely to sign midfielder in January" data-title="Chelsea latest: Blues unlikely to sign midfielder in January" data-date="12-16 05:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-16 05:00</span>
          <span class="news-item-title">切尔西最新消息：蓝军不太可能在 1 月签下中场球员</span>
          <span class="news-item-title-en">Chelsea latest: Blues unlikely to sign midfielder in January</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025497/chelsea-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Chelsea latest: Blues unlikely to sign midfielder in January" data-title="Chelsea latest: Blues unlikely to sign midfielder in January" data-date="12-16 05:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-16 05:00</span>
          <span class="news-item-title">切尔西最新消息：蓝军不太可能在 1 月签下中场球员</span>
          <span class="news-item-title-en">Chelsea latest: Blues unlikely to sign midfielder in January</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/12507208/football-latest-news-gossip" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Football latest: Toney breaks Ronaldo&#39;s SPL season" data-title="Football latest: Toney breaks Ronaldo&#39;s SPL season" data-date="12-16 04:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-16 04:00</span>
          <span class="news-item-title">足球最新消息：托尼打破C罗的英超赛季纪录</span>
          <span class="news-item-title-en">Football latest: Toney breaks Ronaldo's SPL season</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/manchester-city-vs-bradford-city/live/579051" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Lewis fires in Man City second vs 10" data-title="Lewis fires in Man City second vs 10" data-date="12-16 02:32" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-16 02:32</span>
          <span class="news-item-title">曼城对阵10人利物浦，刘易斯破门</span>
          <span class="news-item-title-en">Lewis fires in Man City second vs 10</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13208899/wsl-news-transfers-rumours-gossip-and-womens-football-latest" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Carpenter ready for Chelsea&#39;s ‘must-win’ match in Champions League" data-title="Carpenter ready for Chelsea&#39;s ‘must-win’ match in Champions League" data-date="12-16 02:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-16 02:00</span>
          <span class="news-item-title">卡彭特已准备好迎接切尔西在欧冠的“必胜”之战</span>
          <span class="news-item-title-en">Carpenter ready for Chelsea's ‘must-win’ match in Champions League</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025491/aston-villa-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Aston Villa latest: Emery&#39;s new deal discussed - Transfer Talk Podcast" data-title="Aston Villa latest: Emery&#39;s new deal discussed - Transfer Talk Podcast" data-date="12-16 01:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-16 01:30</span>
          <span class="news-item-title">阿斯顿维拉最新消息：讨论埃梅里新合同——转会谈话播客</span>
          <span class="news-item-title-en">Aston Villa latest: Emery's new deal discussed - Transfer Talk Podcast</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13624085/var-audio-for-viktor-gyokeres-handball-released-natural-position-repeatedly-said-by-var-darren-england-in-arsenal-vs-man-city-incident" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在审查曼城对阿森纳有争议的点球申诉时，VAR裁判达伦·英格兰（Darren England）一再坚持认为维克托·久基耶雷斯（Viktor Gyokeres）的双臂处于“自然位置”——裁判主管霍华德·韦伯（Howard Webb）承认这一决定是错误的。" data-title="&#39;Natural position&#39;: VAR audio for Gyokeres handball released" data-date="12-16 01:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-16 01:00</span>
          <span class="news-item-title">“自然姿势”：VAR 录音揭示了吉奥克雷斯手球事件</span>
          <span class="news-item-title-en">'Natural position': VAR audio for Gyokeres handball released</span>
          <span class="news-value-point">💡 在审查曼城对阿森纳有争议的点球申诉时，VAR裁判达伦·英格兰（Darren England）一再坚持认为维克托·久基耶雷斯（Viktor Gyo…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025492/man-utd-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Man Utd latest: Transfer Talk Podcast - Who will lead Jan recruitment?" data-title="Man Utd latest: Transfer Talk Podcast - Who will lead Jan recruitment?" data-date="12-16 01:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-16 01:00</span>
          <span class="news-item-title">曼联最新消息：转会传闻播客——谁将负责1月的引援工作？</span>
          <span class="news-item-title-en">Man Utd latest: Transfer Talk Podcast - Who will lead Jan recruitment?</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025486/arsenal-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Arsenal latest: Gunners intensifying Nusa interest - Transfer Talk Podcast" data-title="Arsenal latest: Gunners intensifying Nusa interest - Transfer Talk Podcast" data-date="12-16 01:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-16 01:00</span>
          <span class="news-item-title">阿森纳最新消息：枪手对努萨的兴趣愈发浓厚——转会传闻播客</span>
          <span class="news-item-title-en">Arsenal latest: Gunners intensifying Nusa interest - Transfer Talk Podcast</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025489/tottenham-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Spurs latest: O&#39;Hara fearful Tottenham could be relegated" data-title="Spurs latest: O&#39;Hara fearful Tottenham could be relegated" data-date="12-15 21:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-15 21:00</span>
          <span class="news-item-title">热刺最新消息：奥哈拉担心热刺可能降级</span>
          <span class="news-item-title-en">Spurs latest: O'Hara fearful Tottenham could be relegated</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13624071/jamie-ohara-reacts-to-viral-mask-celebrations-by-hull-citys-oli-mcburnie-and-matt-crooks" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="杰米·奥哈拉（Jamie O&#39;Hara）周一分享了他对赫尔城在对阵托特纳姆热刺的比赛中戴面具庆祝的喜悦之情，并宣称“足球回来了！”" data-title="&#39;Football is back!&#39; O&#39;Hara delights in Hull&#39;s viral mask celebrations" data-date="12-15 20:55" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-15 20:55</span>
          <span class="news-item-title">“足球回来了！”奥哈拉对赫尔城球员的病毒式面具庆祝感到高兴</span>
          <span class="news-item-title-en">'Football is back!' O'Hara delights in Hull's viral mask celebrations</span>
          <span class="news-value-point">💡 杰米·奥哈拉（Jamie O'Hara）周一分享了他对赫尔城在对阵托特纳姆热刺的比赛中戴面具庆祝的喜悦之情，并宣称“足球回来了</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.ithome.com/1/042/685.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 16 日消息，塔防游戏《植物大战僵尸 2》今日官宣正式登陆华为鸿蒙 HarmonyOS 平台。游戏官方表示：“种植物，打僵尸，还是原来的味道。”IT之家查询获悉，《植物大战僵尸 2》是经典塔防游戏《植物大战僵尸》的全新正版续作，于 2013 年 8 月 1 日正式登陆中国大陆市场，至今已有 10 余年历史，在国内由拓维信息代理，实行“免费下载、道具内购”模式。据介绍，本作沿袭了经典的“收集阳光，种植物，打僵尸”玩法。现今，《植物大战僵尸 2》已有 18 个时空世界，和超 300 株各具特色的植物。每一个时空世界和秘境都有着新奇有趣的玩法机制、富有时代特色植物和僵尸。游戏简介如下：《植物大战僵尸 2》是经典塔防游戏《植物大战僵尸》的续作，故事围绕着由一个玉米卷引起的时空穿越" data-title="童年经典塔防游戏《植物大战僵尸 2》今日登陆华为鸿蒙 HarmonyOS 平台" data-date="12-16 13:54" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-16 13:54</span>
          <span class="news-item-title">童年经典塔防游戏《植物大战僵尸 2》今日登陆华为鸿蒙 HarmonyOS 平台</span>
          <span class="news-value-point">💡 IT之家 12 月 16 日消息，塔防游戏《植物大战僵尸 2》今日官宣正式登陆华为鸿蒙 HarmonyOS 平台</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-16/10749630.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网宿迁12月16日电 题：无声世界面点飘香 江苏宿迁以技能帮扶促听障群体高质量就业" data-title="无声世界面点飘香 江苏宿迁以技能帮扶促听障群体高质量就业" data-date="12-16 13:51" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-16 13:51</span>
          <span class="news-item-title">无声世界面点飘香 江苏宿迁以技能帮扶促听障群体高质量就业</span>
          <span class="news-value-point">💡 中新网宿迁12月16日电 题：无声世界面点飘香 江苏宿迁以技能帮扶促听障群体高质量就业</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-16/10749623.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网上海12月16日电 (记者 李姝征)以“肠道腹泻、食物中毒”为理由，多家餐饮店被同一男子要求索赔。记者16日从上海闵行警方获悉，近日，闵行警方侦破一起利用网络差评、扬言举报实施敲诈勒索的案件，为9家餐饮商户挽回损失。" data-title="男子谎称“吃坏肚子”敲诈9家餐饮店被上海警方抓获" data-date="12-16 13:44" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-16 13:44</span>
          <span class="news-item-title">男子谎称“吃坏肚子”敲诈9家餐饮店被上海警方抓获</span>
          <span class="news-value-point">💡 中新网上海12月16日电 (记者 李姝征)以“肠道腹泻、食物中毒”为理由，多家餐饮店被同一男子要求索赔</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-16/10749618.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网吕梁12月16日电 题：应急消防一体化的吕梁实践：把安全送到“最后一公里”" data-title="应急消防一体化的吕梁实践：把安全送到“最后一公里”" data-date="12-16 13:41" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-16 13:41</span>
          <span class="news-item-title">应急消防一体化的吕梁实践：把安全送到“最后一公里”</span>
          <span class="news-value-point">💡 中新网吕梁12月16日电 题：应急消防一体化的吕梁实践：把安全送到“最后一公里”</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-16/10749612.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网武汉12月16日电 (记者 马芙蓉)据湖北省气象局16日消息，17日晚，该省又将迎来新一轮低温雨雪冰冻过程。17日、21日至22日早晨最低气温-9℃～-2℃、山区-13℃～-9℃，低温可能具有极端性。" data-title="湖北将迎新一轮低温雨雪冰冻过程" data-date="12-16 13:36" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-16 13:36</span>
          <span class="news-item-title">湖北将迎新一轮低温雨雪冰冻过程</span>
          <span class="news-value-point">💡 中新网武汉12月16日电 (记者 马芙蓉)据湖北省气象局16日消息，17日晚，该省又将迎来新一轮低温雨雪冰冻过程</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/042/680.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 16 日消息，长期关注国内手机市场份额的博主 @RD观测 今日爆料了小米 18 的首销情况：以首销当日（约 20:00 开售）+ 后三天为标准小米 18 的 SO 同期约为小米 17 的 90%PS：第三方数据源，仅供参考京东小米 18 标准版第六代骁龙 8 至尊版国补价 4999 元起直达链接据IT之家此前报道，小米 2026 年度收官之作 —— Xiaomi 18 标准版手机已于 12 月 10 日正式发布。该机搭载第六代骁龙 8 至尊版处理器、徕卡“双 2 亿”影像系统，定价 5,499 元起、国补到手价 4,999 元起。12GB+256GB：定价 5,499 元、国补到手价 4,999 元12GB+512GB：定价 5,999 元、首销优惠价 5,799 元、首" data-title="小米 18 标准版手机首销数据曝光，首销当日 + 后三天约前代同期 90%" data-date="12-16 13:35" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-16 13:35</span>
          <span class="news-item-title">小米 18 标准版手机首销数据曝光，首销当日 + 后三天约前代同期 90%</span>
          <span class="news-value-point">💡 IT之家 12 月 16 日消息，长期关注国内手机市场份额的博主 @RD观测 今日爆料了小米 18 的首销情况：以首销当日（约 20:00 开售…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-16/10749624.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="法治在线丨恶意维权“碰瓷”茶企 警方斩断灰色链条" data-title="恶意维权“碰瓷”茶企 警方斩断灰色链条" data-date="12-16 13:33" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-16 13:33</span>
          <span class="news-item-title">恶意维权“碰瓷”茶企 警方斩断灰色链条</span>
          <span class="news-value-point">💡 法治在线丨恶意维权“碰瓷”茶企 警方斩断灰色链条</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/042/679.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 16 日消息，据美国 CNBC 报道，当地时间 14 日，甲骨文交出了一份亮眼财报，分析师对公司能否抓住 AI 基础设施需求带来的商机更有信心。当地时间 15 日，甲骨文股价大涨 9.9%。甲骨文高管透露，位于美国得克萨斯州阿比林的一座数据中心提前建成，推动公司截至 11 月底的季度资本支出和云业务收入双双增长。在得克萨斯州沙克尔福德的数据中心拿到最后一项必要许可后，公司将在接下来两个季度逐步扩大该中心的运营规模。密歇根州萨林的数据中心预计于 2027 年夏季开始交付，新墨西哥州和威斯康星州的项目仍在等待审批。德里克 · 伍德领衔的 TD Cowen 分析师团队在最新研报中指出，“随着数据中心建设情况进一步明朗，我们认为笼罩在甲骨文头上的阴云开始散去。”今年以来，甲骨文股" data-title="交出亮眼财报后，甲骨文股价大涨近 10%" data-date="12-16 13:27" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-16 13:27</span>
          <span class="news-item-title">交出亮眼财报后，甲骨文股价大涨近 10%</span>
          <span class="news-value-point">💡 IT之家 12 月 16 日消息，据美国 CNBC 报道，当地时间 14 日，甲骨文交出了一份亮眼财报，分析师对公司能否抓住 AI 基础设施需求…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/042/677.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 16 日消息，当地时间 12 月 15 日，2027 年第 99 届奥斯卡奖公布了入围最佳国际影片的短名单，中国内地送选的《欢迎来龙餐馆》榜上有名，也是 15 部入选影片中唯一的华语片。IT之家查询获悉，第 99 届奥斯卡奖所有奖项的提名将于 2027 年 1 月 21 日揭晓，最后的颁奖礼定于 2027 年 3 月 14 日举办。值得一提的是，奥斯卡最佳国际影片短名单是从所有报送影片里初选 15 部，后续再从 15 部中投票产生 5 部提名影片。除了《欢迎来龙餐馆》外，其余入围影片名单如下：《孤岛家长会》(瑞典)《突如其来》(日本)《神之子》(卢旺达)《懦夫》(比利时)《向往的冒险》(保加利亚)《故土》(波兰)《菲律宾女孩》(菲律宾)《峡湾》(罗马尼亚)《黑球》(西班牙" data-title="唯一华语片：国产电影《欢迎来龙餐馆》入围奥斯卡国际影片短名单" data-date="12-16 13:24" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-16 13:24</span>
          <span class="news-item-title">唯一华语片：国产电影《欢迎来龙餐馆》入围奥斯卡国际影片短名单</span>
          <span class="news-value-point">💡 IT之家 12 月 16 日消息，当地时间 12 月 15 日，2027 年第 99 届奥斯卡奖公布了入围最佳国际影片的短名单，中国内地送选的《…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-16/10749594.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="国家卫生健康委今天发布关于设置国家高原病医学中心的通知，指出为进一步完善国家高原病防治体系，提高高原病领域医疗卫生服务能力，国家卫生健康委按程序开展了国家高原病医学中心设置工作。结合地方申报、国家复核和综合评估情况，决定将四川大学华西医院、西藏自治区人民医院、青海省人民医院设置为国家高原病医学中心。" data-title="我国设置国家高原病医学中心" data-date="12-16 13:05" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-16 13:05</span>
          <span class="news-item-title">我国设置国家高原病医学中心</span>
          <span class="news-value-point">💡 国家卫生健康委今天发布关于设置国家高原病医学中心的通知，指出为进一步完善国家高原病防治体系，提高高原病领域医疗卫生服务能力，国家卫生健康委按程序…</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cmlyd0999e01o/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zonghe" data-summary="特斯拉表示，这项批准是有关技术朝着向英国推出迈出了“积极一步”，但倡议人士对其安全性提出疑虑。" data-title="特斯拉自动驾驶系统获准在欧盟全境使用" data-date="12-16 12:32" data-source="BBC">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-16 12:32</span>
          <span class="news-item-title">特斯拉自动驾驶系统获准在欧盟全境使用</span>
          <span class="news-value-point">💡 特斯拉表示，这项批准是有关技术朝着向英国推出迈出了“积极一步”，但倡议人士对其安全性提出疑虑</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-16/10749569.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="12月16日，甘肃会宁县5.8级地震应急指挥部发布公告，暂缓接收捐赠物资工作。" data-title="甘肃会宁5.8级地震应急指挥部：暂缓接收捐赠物资工作" data-date="12-16 12:11" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-16 12:11</span>
          <span class="news-item-title">甘肃会宁5.8级地震应急指挥部：暂缓接收捐赠物资工作</span>
          <span class="news-value-point">💡 12月16日，甘肃会宁县5.8级地震应急指挥部发布公告，暂缓接收捐赠物资工作</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-16/10749564.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="据江西抚州南城县公安局消息，2026年12月15日18时12分许，206国道南城县里塔镇都军村路段发生一起交通事故。经调查核实，吴某某(男，44岁)驾驶一辆面包车在事发路段变道超车时，与对向肖某某(男，46岁)驾驶的重型半挂牵引车发生碰撞，造成面包车上6人死亡。" data-title="江西抚州交通事故致6死 警方通报：排除酒驾毒驾嫌疑" data-date="12-16 12:02" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-16 12:02</span>
          <span class="news-item-title">江西抚州交通事故致6死 警方通报：排除酒驾毒驾嫌疑</span>
          <span class="news-value-point">💡 据江西抚州南城县公安局消息，2026年12月15日18时12分许，206国道南城县里塔镇都军村路段发生一起交通事故</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/15/meta-brings-muse-to-india-after-forcing-instinct-off-whatsapp/" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Muse应用程序在印度上线时仅适用于iOS系统" data-title="Meta brings Muse to India after forcing Instinct off WhatsApp" data-date="12-16 11:42" data-source="TechCrunch">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-16 11:42</span>
          <span class="news-item-title">Meta 在迫使 Instinct 退出 WhatsApp 后将 Muse 带入印度市场</span>
          <span class="news-item-title-en">Meta brings Muse to India after forcing Instinct off WhatsApp</span>
          <span class="news-value-point">💡 Muse应用程序在印度上线时仅适用于iOS系统</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/15/us/pretti-shooting-minnesota-jesus-ochoa-charges.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="明尼苏达州检察官指控一名边境巡逻队探员犯有二级谋杀罪，罪名是他于1月枪杀了一名护士兼美国公民普雷蒂先生。" data-title="5 Takeaways on the Charges in Alex Pretti’s Death" data-date="12-16 11:30" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-16 11:30</span>
          <span class="news-item-title">关于Alex Pretti死亡案指控的5大要点</span>
          <span class="news-item-title-en">5 Takeaways on the Charges in Alex Pretti’s Death</span>
          <span class="news-value-point">💡 明尼苏达州检察官指控一名边境巡逻队探员犯有二级谋杀罪，罪名是他于1月枪杀了一名护士兼美国公民普雷蒂先生</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-16 14:01（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
