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
      <span>2026-12-15 18:11 抓取更新</span>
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
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×19 · 天空体育×16</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.chinanews.com.cn/gn/2026/12-15/10749167.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="新华社阿尔及尔12月15日电(记者冯歆然 周昊瑾)应阿尔及利亚国民议会议长布费德什邀请，全国人大常委会委员长赵乐际12日至14日对阿尔及利亚进行正式友好访问，在阿尔及尔会见阿尔及利亚总统特本，同民族院议长纳斯里、国民议会议长布费德什分别举行会谈。" data-title="赵乐际对阿尔及利亚进行正式友好访问" data-date="12-15 18:07" data-source="中国新闻网">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
        <span class="hero-featured-date">🕒 12-15 18:07</span>
      </div>
      <h2 class="hero-featured-title">赵乐际对阿尔及利亚进行正式友好访问</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.ithome.com/1/042/317.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 15 日消息，HackiOS 是由独立开发团队 OOSexGang 发起的开源实验项目，旨在将苹果开源的 XNU（Darwin）内核移植到搭载高通骁龙 SoC 的安卓手机及 QEMU 环境中运行。不过部分用户担心苹果法务可能会对该项目采取行动，对此 HackiOS 团队称，据团队成员联系苹果北京法务部门后获得的信息，苹果已知晓 HackiOS 和 uniXNU 等项目，无意对 HackiOS 团队的活动采取法律行动。团队还称，HackiOS 将于 12 月 31 日在中国正式亮相，届时团队将介绍项目进展和后续开发计划。" data-title="安卓手机运行 Darwin 内核：HackiOS 团队称“苹果无意对项目采取法律行动”" data-date="12-15 17:44" data-source="IT之家">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-cn">🇨🇳 IT之家</span>
      </div>
      <p class="hero-sub-title">安卓手机运行 Darwin 内核：HackiOS 团队称“苹果无意对项目采取法律行动”</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/football/live-blog/12040/12476234/transfer-centre-live-football-transfer-news-updates-and-rumours" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Transfer Centre LIVE! Nusa, Stones, Man Utd latest ahead of January window" data-title="Transfer Centre LIVE! Nusa, Stones, Man Utd latest ahead of January window" data-date="12-15 16:25" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">转会中心直播！努萨、斯通斯、曼联在1月转会窗口开启前的最新消息</p>
    </a>
    <a class="hero-sub-card" href="https://www.tomshardware.com/pc-components/ssds/14-year-old-ocz-vertex-3-ssd-still-reports-100-percent-health-after-33-3tb-of-data-written-25nm-mlc-flash-has-used-less-than-5-percent-of-its-rated-endurance" target="_blank" rel="noopener" data-cat="zonghe" data-summary="经过 14 年和 33TB 的写入数据后，一款老款 OCZ Vertex 3 240GB 固态硬盘在 CrystalDiskInfo 中仍显示 100% 的健康度，而 OCZ 早已破产。" data-title="14-year-old OCZ Vertex 3 SSD still reports 100% health after 33.3TB of data written" data-date="12-15 18:05" data-source="Tom's Hardware">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
      </div>
      <p class="hero-sub-title">14 年的 OCZ Vertex 3 固态硬盘在写入 33.3TB 数据后仍显示 100% 健康度</p>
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
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-15/10749167.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="新华社阿尔及尔12月15日电(记者冯歆然 周昊瑾)应阿尔及利亚国民议会议长布费德什邀请，全国人大常委会委员长赵乐际12日至14日对阿尔及利亚进行正式友好访问，在阿尔及尔会见阿尔及利亚总统特本，同民族院议长纳斯里、国民议会议长布费德什分别举行会谈。" data-title="赵乐际对阿尔及利亚进行正式友好访问" data-date="12-15 18:07" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-15 18:07</span>
          <span class="news-item-title">赵乐际对阿尔及利亚进行正式友好访问</span>
          <span class="news-value-point">💡 新华社阿尔及尔12月15日电(记者冯歆然 周昊瑾)应阿尔及利亚国民议会议长布费德什邀请，全国人大常委会委员长赵乐际12日至14日对阿尔及利亚进行…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-15/10749162.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网济南12月15日电 (吕妍)12月14日，山东省在济南召开全省职业教育领域统战工作会议，山东省委常委、统战部部长邓云锋出席会议并讲话。" data-title="山东召开全省职业教育领域统战工作会议" data-date="12-15 18:07" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-15 18:07</span>
          <span class="news-item-title">山东召开全省职业教育领域统战工作会议</span>
          <span class="news-value-point">💡 中新网济南12月15日电 (吕妍)12月14日，山东省在济南召开全省职业教育领域统战工作会议，山东省委常委、统战部部长邓云锋出席会议并讲话</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-15/10749140.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="新华社北京12月15日电 第一届民主党派、无党派人士“四新”、“三好”评选表彰大会15日在京召开。中共中央政治局常委、全国政协主席王沪宁出席并讲话。他表示，要坚持以习近平新时代中国特色社会主义思想为指导，深入学习贯彻中共二十届五中全会精神，坚持好、发展好、完善好中国新型政党制度，持续加强民主党派、无党派人士自身建设，充分发挥评选表彰的示范引领作用，激发广大民主党派成员、无党派人士以更加饱满的热情和充沛的干劲奋进“十五五”，在全面建设社会主义现代化国家新征程上团结奋斗、建功立业。" data-title="民主党派、无党派人士“四新”、“三好”评选表彰大会在京召开 王沪宁出席并讲话" data-date="12-15 17:53" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-15 17:53</span>
          <span class="news-item-title">民主党派、无党派人士“四新”、“三好”评选表彰大会在京召开 王沪宁出席并讲话</span>
          <span class="news-value-point">💡 新华社北京12月15日电 第一届民主党派、无党派人士“四新”、“三好”评选表彰大会15日在京召开</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-15/10749142.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月15日电 (记者 陈建新)15日于北京举行的“共议两岸未来”交流研讨活动上，清华大学台湾研究院院长巫永平指出，国家统一将为台湾地区和台湾同胞创造“增量”红利。" data-title="学者巫永平建议台湾民众思考国家统一所创造“增量”红利" data-date="12-15 17:52" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-15 17:52</span>
          <span class="news-item-title">学者巫永平建议台湾民众思考国家统一所创造“增量”红利</span>
          <span class="news-value-point">💡 中新社北京12月15日电 (记者 陈建新)15日于北京举行的“共议两岸未来”交流研讨活动上，清华大学台湾研究院院长巫永平指出，国家统一将为台湾地…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-15/10749152.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网贵阳12月15日电 (记者 张伟)记者15日从贵州省高级人民法院举行的新闻发布会获悉，2026年1至11月，贵州全省法院委托综治中心在前端成功化解案件10.19万件，为2025年的2.78倍；在综治中心就地“速裁快审”结案5.71万件，为2025的1.24倍。贵州全省法院立案后先行调解成功案件16.73万件，已超过2025年先行调解成功案件总量，通过依法履职，助力民众化解矛盾纠纷“最多跑一地”，取得阶段性成效。" data-title="贵州法院：助力民众化解矛盾纠纷“最多跑一地” 取得阶段性成效" data-date="12-15 17:50" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-15 17:50</span>
          <span class="news-item-title">贵州法院：助力民众化解矛盾纠纷“最多跑一地” 取得阶段性成效</span>
          <span class="news-value-point">💡 中新网贵阳12月15日电 (记者 张伟)记者15日从贵州省高级人民法院举行的新闻发布会获悉，2026年1至11月，贵州全省法院委托综治中心在前端…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-15/10749134.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网通辽12月15日电 题：画家刻刀下的诺恩吉雅：18幅版画续写草原交融往事" data-title="画家刻刀下的诺恩吉雅：18幅版画续写草原交融往事" data-date="12-15 17:49" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-15 17:49</span>
          <span class="news-item-title">画家刻刀下的诺恩吉雅：18幅版画续写草原交融往事</span>
          <span class="news-value-point">💡 中新网通辽12月15日电 题：画家刻刀下的诺恩吉雅：18幅版画续写草原交融往事</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-15/10749114.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网抚州12月15日电 (付丽玲 何泽嘉 李毅恒)冬日时节，江西省抚州市临川区罗针镇昌抚·态何源田园综合体智能温室大棚内，香蕉一串串垂下，木瓜把茎干压弯，红美人柑橘泛着橙红的光泽，不远处的水产养殖棚里，鲈鱼、翘嘴鲌等在池中游弋，水面不时泛起涟漪。" data-title="江西临川：统战牵线引乡友返乡 特色种养铺就振兴路" data-date="12-15 17:40" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-15 17:40</span>
          <span class="news-item-title">江西临川：统战牵线引乡友返乡 特色种养铺就振兴路</span>
          <span class="news-value-point">💡 中新网抚州12月15日电 (付丽玲 何泽嘉 李毅恒)冬日时节，江西省抚州市临川区罗针镇昌抚·态何源田园综合体智能温室大棚内，香蕉一串串垂下，木瓜…</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cmd913xnqpjqo/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="shizheng" data-summary="这位美国总统在迈阿密举行的二十国集团（G20）峰会上，反驳了欧洲领导人对俄罗斯总统弗拉基米尔·普京的批评。" data-title="普京在G20发表演说后  特朗普称结束乌克兰战争“一个巴掌拍不响”" data-date="12-15 17:25" data-source="BBC">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-15 17:25</span>
          <span class="news-item-title">普京在G20发表演说后  特朗普称结束乌克兰战争“一个巴掌拍不响”</span>
          <span class="news-value-point">💡 这位美国总统在迈阿密举行的二十国集团（G20）峰会上，反驳了欧洲领导人对俄罗斯总统弗拉基米尔·普京的批评</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-15/10749083.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月15日电 据应急管理部网站消息，为防范化解烟花爆竹安全风险，有效遏制事故发生，国务院安委会办公室在全国范围内部署开展烟花爆竹全链条“打非治违”专项行动，各地区、各有关部门强化责任落实和压力传导，扎实开展“五个一批”。当前已进入烟花爆竹产销旺季，为充分发挥典型案例的警示震慑作用，切实加强烟花爆竹生产、储存、经营、运输、燃放等各环节全链条安全监管，推动安全生产形势持续稳定，国务院安委会办公室、应急管理部近日公布7起烟花爆竹全链条“打非治违”典型案例。" data-title="7起烟花爆竹全链条“打非治违”典型案例公布" data-date="12-15 17:22" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-15 17:22</span>
          <span class="news-item-title">7起烟花爆竹全链条“打非治违”典型案例公布</span>
          <span class="news-value-point">💡 中新网12月15日电 据应急管理部网站消息，为防范化解烟花爆竹安全风险，有效遏制事故发生，国务院安委会办公室在全国范围内部署开展烟花爆竹全链条“…</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/crz9d8gxkdnpo/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="shizheng" data-summary="英国首相与中国领导人的首次会面似乎表明，英国已准备好与北京建立更加可预测的关系。" data-title="英中关系：从北京到苏格兰王室行宫，英国是否正开启对华关系新篇章？" data-date="12-15 17:02" data-source="BBC">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-15 17:02</span>
          <span class="news-item-title">英中关系：从北京到苏格兰王室行宫，英国是否正开启对华关系新篇章？</span>
          <span class="news-value-point">💡 英国首相与中国领导人的首次会面似乎表明，英国已准备好与北京建立更加可预测的关系</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-15/10749062.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="坐在84年前美国飞行员查尔斯·奥祖克曾坐过的竹椅上，感受他当年所看到的景象、闻到的气息，前美国空军飞行员马修·科尔曼对一段熟读多年的历史有了更身临其境的感受。" data-title="跨越84年的共鸣
美国前飞行员追寻中美友谊的历史足迹" data-date="12-15 16:56" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-15 16:56</span>
          <span class="news-item-title">跨越84年的共鸣
美国前飞行员追寻中美友谊的历史足迹</span>
          <span class="news-value-point">💡 坐在84年前美国飞行员查尔斯·奥祖克曾坐过的竹椅上，感受他当年所看到的景象、闻到的气息，前美国空军飞行员马修·科尔曼对一段熟读多年的历史有了更身…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-15/10749043.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月15日电 综合日媒报道，近日，大量日本民众在东京举行抗议集会，反对高市政府的“再军事化”动向。" data-title="日本数千民众集会抗议 反对高市政府扩军备武危险动向" data-date="12-15 16:30" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-15 16:30</span>
          <span class="news-item-title">日本数千民众集会抗议 反对高市政府扩军备武危险动向</span>
          <span class="news-value-point">💡 中新网12月15日电 综合日媒报道，近日，大量日本民众在东京举行抗议集会，反对高市政府的“再军事化”动向</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-15/10749032.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="14日，日本多个民间团体及部分民众在位于东京的参议院议员会馆，就修订“安保三文件”等与防卫省展开交涉。他们围绕防卫政策调整、防卫预算编制、核动力潜艇研究等19项内容提出质询，不少关切未能得到防卫省的明确回应，日本民众对扩军动向的担忧持续升温。" data-title="面对涉修订“安保三文件”质询 日本防卫省一问三不知" data-date="12-15 16:14" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-15 16:14</span>
          <span class="news-item-title">面对涉修订“安保三文件”质询 日本防卫省一问三不知</span>
          <span class="news-value-point">💡 14日，日本多个民间团体及部分民众在位于东京的参议院议员会馆，就修订“安保三文件”等与防卫省展开交涉</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-15/10748955.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月15日电 波哥大消息：当地时间12月14日，哥伦比亚总统德拉埃斯普列亚发表电视讲话，宣布哥伦比亚与古巴和尼加拉瓜断绝外交关系，并要求两国驻哥伦比亚外交人员在24小时内离境。" data-title="哥伦比亚宣布与古巴和尼加拉瓜断交" data-date="12-15 16:13" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-15 16:13</span>
          <span class="news-item-title">哥伦比亚宣布与古巴和尼加拉瓜断交</span>
          <span class="news-value-point">💡 中新社北京12月15日电 波哥大消息：当地时间12月14日，哥伦比亚总统德拉埃斯普列亚发表电视讲话，宣布哥伦比亚与古巴和尼加拉瓜断绝外交关系，并…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-15/10748949.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社联合国12月14日电 (记者 王帆)联合国秘书长古特雷斯14日在联大发表告别演说时表示，自己将怀着沉重的心情离开联合国。联合国虽不完美，却不可或缺。" data-title="古特雷斯发表告别演说：联合国虽不完美，却不可或缺" data-date="12-15 16:13" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-15 16:13</span>
          <span class="news-item-title">古特雷斯发表告别演说：联合国虽不完美，却不可或缺</span>
          <span class="news-value-point">💡 中新社联合国12月14日电 (记者 王帆)联合国秘书长古特雷斯14日在联大发表告别演说时表示，自己将怀着沉重的心情离开联合国</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.ithome.com/1/042/317.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 15 日消息，HackiOS 是由独立开发团队 OOSexGang 发起的开源实验项目，旨在将苹果开源的 XNU（Darwin）内核移植到搭载高通骁龙 SoC 的安卓手机及 QEMU 环境中运行。不过部分用户担心苹果法务可能会对该项目采取行动，对此 HackiOS 团队称，据团队成员联系苹果北京法务部门后获得的信息，苹果已知晓 HackiOS 和 uniXNU 等项目，无意对 HackiOS 团队的活动采取法律行动。团队还称，HackiOS 将于 12 月 31 日在中国正式亮相，届时团队将介绍项目进展和后续开发计划。" data-title="安卓手机运行 Darwin 内核：HackiOS 团队称“苹果无意对项目采取法律行动”" data-date="12-15 17:44" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-15 17:44</span>
          <span class="news-item-title">安卓手机运行 Darwin 内核：HackiOS 团队称“苹果无意对项目采取法律行动”</span>
          <span class="news-value-point">💡 IT之家 12 月 15 日消息，HackiOS 是由独立开发团队 OOSexGang 发起的开源实验项目，旨在将苹果开源的 XNU（Darwi…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/042/286.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 15 日消息，OpenAI 和 DeepSeek 两大 AI 公司均在 12 月 14 日发文，对 AI 模型的 RSI（Recursive Self-Improvement，递归式自我改进）进行了表态。OpenAI 于 12 月 14 日发文《Preserving human understanding in the age of superintelligence（在超级智能时代保持人类的理解力）》，表示打算在人类指导下维持模型的 RSI。OpenAI 表示，完全的 RSI 是一个闭环开发循环，在该循环中，AI 系统设计、训练和使用连续多代模型，而无需人类对研究进行评估并决定采用或扩展哪些成果。而 OpenAI 并未追求完全的 RSI，其目标是确保研究人员能够持续跟进" data-title="OpenAI 宣布不追求完全 RSI，同日 DeepSeek 高调宣布迈向国产 RSI" data-date="12-15 17:33" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-15 17:33</span>
          <span class="news-item-title">OpenAI 宣布不追求完全 RSI，同日 DeepSeek 高调宣布迈向国产 RSI</span>
          <span class="news-value-point">💡 IT之家 12 月 15 日消息，OpenAI 和 DeepSeek 两大 AI 公司均在 12 月 14 日发文，对 AI 模型的 RSI（R…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/042/270.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 15 日消息，阿里巴巴 ATH 今日宣布推出新一代实时视频生成世界模型 HappyOyster 1.5（“快乐生蚝 1.5”）。阿里云官方将其定位为“全球首个主动式实时交互的开放式世界模型”，1.5 版本的核心升级集中在三处：长程画质与动态表现的提升、实时文本指令控制的加入，以及 3D 增强型时空记忆的引入。画质方面，官方称 1.5 版本针对长程持续生成中出现的画面闪烁与纹理漂移做了优化，支持的分辨率提升至 720p，持续生成时长在 3 分钟以上，写实场景的光影、材质与运动表现更自然，风格化视频也能更稳定地延续首帧画风。IT之家注：世界模型是一类以多模态输入生成可交互场景、并以视频流形式实时输出的模型，与传统的文生视频“输入提示词、等待渲染、获得成片”的被动流程不同，它强" data-title="阿里发布实时视频生成世界模型快乐生蚝 HappyOyster 1.5，从指令输入到画面响应快至 1 秒" data-date="12-15 17:24" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-15 17:24</span>
          <span class="news-item-title">阿里发布实时视频生成世界模型快乐生蚝 HappyOyster 1.5，从指令输入到画面响应快至 1 秒</span>
          <span class="news-value-point">💡 IT之家 12 月 15 日消息，阿里巴巴 ATH 今日宣布推出新一代实时视频生成世界模型 HappyOyster 1.5（“快乐生蚝 1.5”…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/042/263.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 15 日消息，Solidigm 昨日向外媒 Tom&#39;s Hardware 确认，该公司正在积极研发五级单元（PLC）3D NAND 产品。据介绍，Solidigm 将在明年 2 月举行的国际固态电路会议（IT之家注：ISSCC）上公布其 PLC 3D NAND 闪存。该芯片仅用 240 层堆叠便实现 2.5Tb 容量，可应用于超大规模数据中心 SSD。同时，这款 2.5Tb 3D NAND 闪存采用浮栅式存储单元架构，实现每个存储单元存储 5 比特数据。裸片面积预计为 83 平方毫米，比特密度达到 31Gb / mm²，与其他厂商采用更多堆叠层数的最新一代 3D TLC NAND 闪存芯片相当。Solidigm 在其 ISSCC 论文标题中特别强调了 NAND 闪存与系统" data-title="Solidigm 明年 2 月公布其首款 PLC 3D NAND 闪存：240 层堆叠、单颗容量 2.5Tb" data-date="12-15 17:19" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-15 17:19</span>
          <span class="news-item-title">Solidigm 明年 2 月公布其首款 PLC 3D NAND 闪存：240 层堆叠、单颗容量 2.5Tb</span>
          <span class="news-value-point">💡 IT之家 12 月 15 日消息，Solidigm 昨日向外媒 Tom's Hardware 确认，该公司正在积极研发五级单元（PLC）3D N…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/041/957.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 15 日消息，Perplexity AI 联合创始人、首席执行官 Aravind Srinivas 当地时间昨日对企业近况进行了更新，披露公司在最新一轮融资中的估值达到 350 亿美元（IT之家注：现汇率约合 2,345.59 亿元人民币）。NVIDIA（英伟达）在融资中提供了大力支持。Perplexity AI 今年收入大增 4.5 倍，总收入中 48% 来自企业业务，为 52 家世界五百强企业提供服务。其资金消耗减少 47%、毛利率提升 19 个百分点，超 50% 营收源自按用量计费。该企业 2026 年初至今已处理超 1000T 词元，其中 74% 为 Computer 或 Teammates 的智能体任务，显示其业务正从问答引擎转型为工作智能体。Aravind S" data-title="Perplexity 企业估值达 350 亿美元，2026 年营收大增 4.5 倍" data-date="12-15 11:40" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-15 11:40</span>
          <span class="news-item-title">Perplexity 企业估值达 350 亿美元，2026 年营收大增 4.5 倍</span>
          <span class="news-value-point">💡 IT之家 12 月 15 日消息，Perplexity AI 联合创始人、首席执行官 Aravind Srinivas 当地时间昨日对企业近况进…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/041/956.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 15 日消息，随着企业越来越多地采用人工智能（AI）工具来辅助做出雇佣决策，欧洲正考虑出台禁令，禁止算法在没有负责任的人工监督的情况下解雇员工。据欧洲新闻台（Euronews）获得的一份泄露文件显示，欧盟委员会计划于当地时间 12 月 15 日提交的《高质量就业法案》（Quality Jobs Act）草案中，提议禁止在职场中不道德地使用 AI，包括禁止 AI 解雇员工，并计划允许员工对 AI 驱动的绩效评估提出异议。据报道，该法案草案明确指出：“任何终止雇佣合同的决定…… 或具有同等效力的其他决定，均不得由算法管理系统做出，而必须由人类做出。”根据欧盟委员会 7 月份发布的关于《高质量就业法案》的第二阶段磋商文件，委员会对 AI 与“算法管理”进行了区分，后者“涉及对劳" data-title="欧盟拟立法禁止 AI 解雇员工，要求重大雇佣决策必须由人类做出" data-date="12-15 11:36" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-15 11:36</span>
          <span class="news-item-title">欧盟拟立法禁止 AI 解雇员工，要求重大雇佣决策必须由人类做出</span>
          <span class="news-value-point">💡 IT之家 12 月 15 日消息，随着企业越来越多地采用人工智能（AI）工具来辅助做出雇佣决策，欧洲正考虑出台禁令，禁止算法在没有负责任的人工监…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/041/952.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 15 日消息，科技媒体 SamMobile 昨日（12 月 14 日）发布博文，报道称已确认型号为 SM-G778B 的三星手机在上市后，将命名为 Galaxy XCover 8 Pro Scan。此前今年 8 月，有消息称三星正在研发一款三防新机，当时暂定名为 Galaxy XCover FR，后来又有报道称其可能叫 Galaxy XCover Scan。不过最新消息称该三防手机将会归入 XCover 8 系列。IT之家曾于 11 月报道，三星面向工业、物流及户外作业场景，正在推进 Galaxy XCover 8 与 Galaxy XCover FR / Scan 两款三防手机。配置方面，早前爆料显示，新机可能搭载高通骁龙 Dragonwing Q-6690 芯片，配备" data-title="三星 Galaxy XCover 8 Pro Scan 三防手机曝光，内置 RFID 扫描" data-date="12-15 11:34" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-15 11:34</span>
          <span class="news-item-title">三星 Galaxy XCover 8 Pro Scan 三防手机曝光，内置 RFID 扫描</span>
          <span class="news-value-point">💡 IT之家 12 月 15 日消息，科技媒体 SamMobile 昨日（12 月 14 日）发布博文，报道称已确认型号为 SM-G778B 的三星…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/041/951.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 15 日消息，Anthropic CEO 达里奥 · 阿莫迪相信，自己正在开发的 AI 有望改变世界。对于这场技术变革可能带来的机遇与风险，他也有不少看法。在当地时间 13 日播出的《60 分钟》专访中，阿莫迪接受了长达 1 小时 20 分钟的采访。谈及 AI 将如何改变世界，阿莫迪强调，未来并非注定走向某种结果，关键在于人类如何作出选择。“真正重要的，不是事情究竟会变好还是变坏，而是作为 AI 企业和个人，我们应该在技术与社会层面作出什么选择，才能确保一切朝好的方向发展，最终造福人类、提升人类福祉，让人类社会更加文明高尚。”面对 AI 系统可能实现递归式自我改进（RSI）的前景，阿莫迪认为，必须建立一道“熔断机制”，防止技术发展速度超出人类的理解和控制能力。“我们需要为" data-title="Anthropic CEO 阿莫迪：AI 发展必须建立“熔断机制”" data-date="12-15 11:34" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-15 11:34</span>
          <span class="news-item-title">Anthropic CEO 阿莫迪：AI 发展必须建立“熔断机制”</span>
          <span class="news-value-point">💡 IT之家 12 月 15 日消息，Anthropic CEO 达里奥 · 阿莫迪相信，自己正在开发的 AI 有望改变世界</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/041/947.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 15 日消息，七彩虹 (Colorful) 今日宣布将于 12 月 17 日 14:00 与 AMD、京东合作举行 COLORFIRE 灵创 Mini Pro“超级 AI 智能体主机”的新品上市品鉴会。这款迷你主机基于 AMD 锐龙 AI Max+ PRO 495 旗舰 &quot;Gorgon Halo&quot; 处理器，最高可选 192GB LPDDR5X-8533 内存，支持 AMD PRO 企业级安全架构和可选管理套件。从图中可以看出，COLORFIRE 灵创 Mini Pro 正面提供 1 个 USB-C、2 个 USB-A、1 个音频插孔、1 个 SD 读卡器。相关阅读：《七彩虹灵创 Mini Pro 迷你主机亮相，搭载 192GB 统一内存、AMD 处理器》" data-title="七彩虹 COLORFIRE 灵创 Mini Pro 迷你主机即将上市，基于 &quot;Gorgon Halo&quot;" data-date="12-15 11:22" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-15 11:22</span>
          <span class="news-item-title">七彩虹 COLORFIRE 灵创 Mini Pro 迷你主机即将上市，基于 "Gorgon Halo"</span>
          <span class="news-value-point">💡 IT之家 12 月 15 日消息，七彩虹 (Colorful) 今日宣布将于 12 月 17 日 14:00 与 AMD、京东合作举行 COLO…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/041/942.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 15 日消息，甲骨文（Oracle）在当地时间周一的季度财报电话会议上证实，微软已终止了一份使用甲骨文云服务的大型合同。不过，这家数据库与云计算巨头表示，得益于市场对 GPU 的旺盛需求，他们最终依然实现了盈利。在电话会上，甲骨文联席首席执行官克莱 · 马古尔克（Clay Magouyrk）指出，“甲骨文与微软有着长期的合作历史。”这或许不假，但双方的关系有时也颇为紧张。毕竟，作为竞争对手，两家公司在几乎所有主要领域（包括数据库、营销和财务规划）都销售着相互竞争的企业软件和 SaaS 产品。然而，当微软选择不续签一个大型 GPU 集群的合同时，马古尔克暗示甲骨文才是最终的受益者。甲骨文迅速将这些被放弃的 GPU 的使用权转售了出去。甲骨文表示，他们在短短几个小时内就签下了" data-title="甲骨文：微软退租的 GPU 集群快速售出，还多赚了 12%" data-date="12-15 11:14" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-15 11:14</span>
          <span class="news-item-title">甲骨文：微软退租的 GPU 集群快速售出，还多赚了 12%</span>
          <span class="news-value-point">💡 IT之家 12 月 15 日消息，甲骨文（Oracle）在当地时间周一的季度财报电话会议上证实，微软已终止了一份使用甲骨文云服务的大型合同</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/14/technology/jensen-huang-nvidia-trump-jay-clayton.html" target="_blank" rel="noopener" data-cat="keji" data-summary="知情人士透露，国家情报总监杰伊·克莱顿（Jay Clayton）和J·D·万斯的国家安全顾问克利夫·西姆斯（Cliff Sims）与英伟达董事会的顾问律师进行了交谈。" data-title="2 White House Aides Played Role in Helping Trump Reassure Nvidia About Huang" data-date="12-15 10:29" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-15 10:29</span>
          <span class="news-item-title">两名白宫幕僚协助特朗普向英伟达保证黄仁勋不会被起诉</span>
          <span class="news-item-title-en">2 White House Aides Played Role in Helping Trump Reassure Nvidia About Huang</span>
          <span class="news-value-point">💡 知情人士透露，国家情报总监杰伊·克莱顿（Jay Clayton）和J·D·万斯的国家安全顾问克利夫·西姆斯（Cliff Sims）与英伟达董事会…</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/14/perplexity-raises-at-35-billion-valuation-with-participation-from-nvidia/" target="_blank" rel="noopener" data-cat="keji" data-summary="Perplexity 向企业级人工智能的转型正在奏效。" data-title="Perplexity raises at $35B valuation with participation from Nvidia" data-date="12-15 04:41" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-15 04:41</span>
          <span class="news-item-title">在Nvidia的参与下，Perplexity的估值升至350亿美元</span>
          <span class="news-item-title-en">Perplexity raises at $35B valuation with participation from Nvidia</span>
          <span class="news-value-point">💡 Perplexity 向企业级人工智能的转型正在奏效</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/cpus/intel-nova-lake-cpus-unlock-native-ddr5-8000-your-ram-could-cost-more-than-the-cpu" target="_blank" rel="noopener" data-cat="keji" data-summary="泄露的主板示意图显示，下一代英特尔 Nova Lake 台式机处理器将原生支持 DDR5-8000，这意味着内存的成本可能轻松超过旗舰 SKU。" data-title="Intel Nova Lake CPUs unlock native DDR5-8000, but 32GB kits start at $710" data-date="12-15 04:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-15 04:00</span>
          <span class="news-item-title">英特尔 Nova Lake CPU 支持原生 DDR5-8000，但 32GB 套件起售价为 710 美元</span>
          <span class="news-item-title-en">Intel Nova Lake CPUs unlock native DDR5-8000, but 32GB kits start at $710</span>
          <span class="news-value-point">💡 泄露的主板示意图显示，下一代英特尔 Nova Lake 台式机处理器将原生支持 DDR5-8000，这意味着内存的成本可能轻松超过旗舰 SKU</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/14/openais-skydive-offers-high-speed-voice-controlled-computer-use/" target="_blank" rel="noopener" data-cat="keji" data-summary="Skydive 让您能够直接与 OpenAI 的模型对话，从而控制您的计算机。" data-title="OpenAI’s Skydive offers high-speed voice-controlled computer use" data-date="12-15 03:38" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-15 03:38</span>
          <span class="news-item-title">OpenAI的Skydive提供高速语音控制的计算机使用体验</span>
          <span class="news-item-title-en">OpenAI’s Skydive offers high-speed voice-controlled computer use</span>
          <span class="news-value-point">💡 Skydive 让您能够直接与 OpenAI 的模型对话，从而控制您的计算机</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/14/apple-says-siri-recap-and-live-rewind-wont-ship-with-its-latest-software-update/" target="_blank" rel="noopener" data-cat="keji" data-summary="苹果表示，它正在继续完善其音频智能功能，同时在其应用程序和设备中推出新的Siri人工智能工具。" data-title="Apple says Siri Recap and Live Rewind won’t ship with its latest software update" data-date="12-15 03:32" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-15 03:32</span>
          <span class="news-item-title">苹果表示，Siri Recap和Live Rewind将不会随其最新软件更新一同发布</span>
          <span class="news-item-title-en">Apple says Siri Recap and Live Rewind won’t ship with its latest software update</span>
          <span class="news-value-point">💡 苹果表示，它正在继续完善其音频智能功能，同时在其应用程序和设备中推出新的Siri人工智能工具</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/12476234/transfer-centre-live-football-transfer-news-updates-and-rumours" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Transfer Centre LIVE! Nusa, Stones, Man Utd latest ahead of January window" data-title="Transfer Centre LIVE! Nusa, Stones, Man Utd latest ahead of January window" data-date="12-15 16:25" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-15 16:25</span>
          <span class="news-item-title">转会中心直播！努萨、斯通斯、曼联在1月转会窗口开启前的最新消息</span>
          <span class="news-item-title-en">Transfer Centre LIVE! Nusa, Stones, Man Utd latest ahead of January window</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025492/man-utd-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Man Utd latest: Three in in January? The latest names linked with a move to Old Trafford" data-title="Man Utd latest: Three in in January? The latest names linked with a move to Old Trafford" data-date="12-15 15:25" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-15 15:25</span>
          <span class="news-item-title">曼联最新消息：1月签下三名球员？与转会老特拉福德有关的最新球员名单</span>
          <span class="news-item-title-en">Man Utd latest: Three in in January? The latest names linked with a move to Old Trafford</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/videos/c98r7440xzgyo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="赫尔城在上半场抓住对手两次失误的机会，以2-0击败托特纳姆热刺，升至英超联赛第六位，并将不败纪录延长至五场比赛。守门员安东宁·金斯基在第 10 分钟的乌龙球之后，奥利·麦克伯尼又罚入一粒点球。" data-title="Hull punish Spurs&#39; early errors to extend unbeaten run" data-date="12-15 06:32" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-15 06:32</span>
          <span class="news-item-title">赫尔城抓住热刺开场失误，将不败纪录延续下去</span>
          <span class="news-item-title-en">Hull punish Spurs' early errors to extend unbeaten run</span>
          <span class="news-value-point">💡 赫尔城在上半场抓住对手两次失误的机会，以2-0击败托特纳姆热刺，升至英超联赛第六位，并将不败纪录延长至五场比赛</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13623943/roberto-de-zerbi-says-tottenham-gave-hull-a-big-gift-for-christmas-after-errors-from-antonin-kinsky-and-mohammed-kudus" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="罗伯托·德泽尔比表示，在安东宁·金斯基和穆罕默德·库杜斯的失误导致老虎队以 2-0 获胜的两粒进球后，托特纳姆热刺给了赫尔城一份“圣诞大礼”。" data-title="Carra says Spurs not ready to push on as De Zerbi laments Christmas &#39;gift&#39;" data-date="12-15 06:31" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-15 06:31</span>
          <span class="news-item-title">卡拉格表示热刺尚未做好前进的准备，德泽尔比则对圣诞“礼物”感到遗憾</span>
          <span class="news-item-title-en">Carra says Spurs not ready to push on as De Zerbi laments Christmas 'gift'</span>
          <span class="news-value-point">💡 罗伯托·德泽尔比表示，在安东宁·金斯基和穆罕默德·库杜斯的失误导致老虎队以 2-0 获胜的两粒进球后，托特纳姆热刺给了赫尔城一份“圣诞大礼”</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13623943/roberto-de-zerbi-says-tottenham-gave-hull-a-big-gift-for-christmas-after-errors-from-antonin-kinsky-and-mohammed-kudus" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="罗伯托·德泽尔比表示，在安东宁·金斯基和穆罕默德·库杜斯的失误导致老虎队以 2-0 获胜的两粒进球后，托特纳姆热刺给了赫尔城一份“圣诞大礼”。" data-title="Carra says Spurs not ready to push on as De Zerbi laments Christmas &#39;gift&#39;" data-date="12-15 06:31" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-15 06:31</span>
          <span class="news-item-title">卡拉格表示热刺尚未做好前进的准备，德泽尔比则对圣诞“礼物”感到遗憾</span>
          <span class="news-item-title-en">Carra says Spurs not ready to push on as De Zerbi laments Christmas 'gift'</span>
          <span class="news-value-point">💡 罗伯托·德泽尔比表示，在安东宁·金斯基和穆罕默德·库杜斯的失误导致老虎队以 2-0 获胜的两粒进球后，托特纳姆热刺给了赫尔城一份“圣诞大礼”</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/watch/video/13623935/hull-city-2-0-spurs-premier-league-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="免费观看：英超联赛中赫尔城对阵托特纳姆热刺的精彩集锦。" data-title="Hull move sixth with big win over wasteful Spurs" data-date="12-15 06:09" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-15 06:09</span>
          <span class="news-item-title">赫尔城大胜浪费机会的热刺，升至第六名</span>
          <span class="news-item-title-en">Hull move sixth with big win over wasteful Spurs</span>
          <span class="news-value-point">💡 免费观看：英超联赛中赫尔城对阵托特纳姆热刺的精彩集锦</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/hull-city-vs-tottenham-hotspur/report/559589" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="爆冷门球队赫尔城在主场以2-0击败毫无建树的热刺，后者送给“老虎”两粒进球，使赫尔城升至英超第六名。" data-title="Toothless Tottenham hand Hull win as Tigers move up to sixth" data-date="12-15 06:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-15 06:00</span>
          <span class="news-item-title">托特纳姆队毫无建树，赫尔城队获胜，老虎队升至第六名</span>
          <span class="news-item-title-en">Toothless Tottenham hand Hull win as Tigers move up to sixth</span>
          <span class="news-value-point">💡 爆冷门球队赫尔城在主场以2-0击败毫无建树的热刺，后者送给“老虎”两粒进球，使赫尔城升至英超第六名</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13548674/hull-city-transfers-latest-news-rumours-and-gossip-live-updates-goals-and-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="O&#39;Hara reacts to Hull&#39;s &#39;outrageous&#39; celebrations" data-title="O&#39;Hara reacts to Hull&#39;s &#39;outrageous&#39; celebrations" data-date="12-15 05:11" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-15 05:11</span>
          <span class="news-item-title">奥哈拉对赫尔“过分”的庆祝做出回应</span>
          <span class="news-item-title-en">O'Hara reacts to Hull's 'outrageous' celebrations</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13623900/manchester-united-have-got-to-stop-playing-like-a-top-team-away-from-home-and-need-to-play-like-a-relegation-side-says-jamie-carragher" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="杰米·卡拉格表示，如果曼联想在客场输给垫底球队水晶宫后改善状态，从而摆脱降级区，就必须停止像顶级球队那样打客场比赛。" data-title="Carra: Man Utd must stop trying to play like a top team away from home" data-date="12-15 04:04" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-15 04:04</span>
          <span class="news-item-title">卡拉格：曼联必须停止在客场试图像顶级球队那样踢球</span>
          <span class="news-item-title-en">Carra: Man Utd must stop trying to play like a top team away from home</span>
          <span class="news-value-point">💡 杰米·卡拉格表示，如果曼联想在客场输给垫底球队水晶宫后改善状态，从而摆脱降级区，就必须停止像顶级球队那样打客场比赛</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13623900/manchester-united-have-got-to-stop-playing-like-a-top-team-away-from-home-and-need-to-play-like-a-relegation-side-says-jamie-carragher" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="杰米·卡拉格表示，如果曼联想在客场输给垫底球队水晶宫后改善状态，从而摆脱降级区，就必须停止像顶级球队那样打客场比赛。" data-title="Carra: Man Utd must stop trying to play like a top team away from home" data-date="12-15 04:04" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-15 04:04</span>
          <span class="news-item-title">卡拉格：曼联必须停止在客场试图像顶级球队那样踢球</span>
          <span class="news-item-title-en">Carra: Man Utd must stop trying to play like a top team away from home</span>
          <span class="news-value-point">💡 杰米·卡拉格表示，如果曼联想在客场输给垫底球队水晶宫后改善状态，从而摆脱降级区，就必须停止像顶级球队那样打客场比赛</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025489/tottenham-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Spurs latest: De Zerbi gives Van Hecke, Tonali and Tosin injury updates" data-title="Spurs latest: De Zerbi gives Van Hecke, Tonali and Tosin injury updates" data-date="12-15 03:10" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-15 03:10</span>
          <span class="news-item-title">热刺最新消息：德泽尔比介绍了范·赫克、托纳利和托辛的伤情</span>
          <span class="news-item-title-en">Spurs latest: De Zerbi gives Van Hecke, Tonali and Tosin injury updates</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13279298/crystal-palace-transfers-latest-news-rumours-and-gossip-live-updates-goals-and-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Palace latest: Eagles open to ending Guessand’s loan from Villa" data-title="Palace latest: Eagles open to ending Guessand’s loan from Villa" data-date="12-15 03:10" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-15 03:10</span>
          <span class="news-item-title">水晶宫最新消息：水晶宫愿意终止盖桑德的维拉租借</span>
          <span class="news-item-title-en">Palace latest: Eagles open to ending Guessand’s loan from Villa</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13623742/gary-neville-man-citys-guilty-verdict-and-uncertainty-over-potential-sanctions-has-to-be-affecting-enzo-marescas-squad" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="天空体育的加里·内维尔坚持认为，曼城球员将受到俱乐部当前不确定性的影响。" data-title="Gary Neville: Man City players must be affected by guilty verdict" data-date="12-14 23:05" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-14 23:05</span>
          <span class="news-item-title">加里·内维尔：曼城球员一定受到了有罪判决的影响</span>
          <span class="news-item-title-en">Gary Neville: Man City players must be affected by guilty verdict</span>
          <span class="news-value-point">💡 天空体育的加里·内维尔坚持认为，曼城球员将受到俱乐部当前不确定性的影响</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13623742/gary-neville-man-citys-guilty-verdict-and-uncertainty-over-potential-sanctions-has-to-be-affecting-enzo-marescas-squad" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="天空体育的加里·内维尔坚持认为，曼城球员将受到俱乐部当前不确定性的影响。" data-title="Gary Neville: Man City players must be affected by guilty verdict" data-date="12-14 23:05" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-14 23:05</span>
          <span class="news-item-title">加里·内维尔：曼城球员一定受到了有罪判决的影响</span>
          <span class="news-item-title-en">Gary Neville: Man City players must be affected by guilty verdict</span>
          <span class="news-value-point">💡 天空体育的加里·内维尔坚持认为，曼城球员将受到俱乐部当前不确定性的影响</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13593363/man-city-charges-latest-live-updates-appeal-news-and-reaction-after-guilty-verdict-from-independent-commission" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="&#39;I’m always confident&#39; - Lord Pannick KC leads Man City appeal" data-title="&#39;I’m always confident&#39; - Lord Pannick KC leads Man City appeal" data-date="12-14 22:27" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-14 22:27</span>
          <span class="news-item-title">“我始终充满信心”——御用大律师潘尼克勋爵领衔曼城上诉案</span>
          <span class="news-item-title-en">'I’m always confident' - Lord Pannick KC leads Man City appeal</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.tomshardware.com/pc-components/ssds/14-year-old-ocz-vertex-3-ssd-still-reports-100-percent-health-after-33-3tb-of-data-written-25nm-mlc-flash-has-used-less-than-5-percent-of-its-rated-endurance" target="_blank" rel="noopener" data-cat="zonghe" data-summary="经过 14 年和 33TB 的写入数据后，一款老款 OCZ Vertex 3 240GB 固态硬盘在 CrystalDiskInfo 中仍显示 100% 的健康度，而 OCZ 早已破产。" data-title="14-year-old OCZ Vertex 3 SSD still reports 100% health after 33.3TB of data written" data-date="12-15 18:05" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-15 18:05</span>
          <span class="news-item-title">14 年的 OCZ Vertex 3 固态硬盘在写入 33.3TB 数据后仍显示 100% 健康度</span>
          <span class="news-item-title-en">14-year-old OCZ Vertex 3 SSD still reports 100% health after 33.3TB of data written</span>
          <span class="news-value-point">💡 经过 14 年和 33TB 的写入数据后，一款老款 OCZ Vertex 3 240GB 固态硬盘在 CrystalDiskInfo 中仍显示 …</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-15/10749145.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网大兴安岭12月15日电 题：大兴安岭塔河县：从“一顿热饭”到“一份安心” 做实老年助餐服务" data-title="大兴安岭塔河县：从“一顿热饭”到“一份安心”  做实老年助餐服务" data-date="12-15 17:52" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-15 17:52</span>
          <span class="news-item-title">大兴安岭塔河县：从“一顿热饭”到“一份安心”  做实老年助餐服务</span>
          <span class="news-value-point">💡 中新网大兴安岭12月15日电 题：大兴安岭塔河县：从“一顿热饭”到“一份安心” 做实老年助餐服务</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-15/10749147.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网宿迁12月15日电 题：江苏泗洪残障青年潘晨：从“夫妻开店”到带动残疾人稳定就业" data-title="江苏泗洪残障青年潘晨：从“夫妻开店”到带动残疾人稳定就业" data-date="12-15 17:48" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-15 17:48</span>
          <span class="news-item-title">江苏泗洪残障青年潘晨：从“夫妻开店”到带动残疾人稳定就业</span>
          <span class="news-value-point">💡 中新网宿迁12月15日电 题：江苏泗洪残障青年潘晨：从“夫妻开店”到带动残疾人稳定就业</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-15/10749127.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网武汉12月15日电 (记者 张芹)武汉市教育局15日下午再次发布通知，全市幼儿园、小学、初中12月16日停课。家长无法照料的，可将孩子送到学校，学校将妥善安排到校学生的学习生活。" data-title="暴雪天气持续 武汉通知幼儿园小学初中继续停课" data-date="12-15 17:46" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-15 17:46</span>
          <span class="news-item-title">暴雪天气持续 武汉通知幼儿园小学初中继续停课</span>
          <span class="news-value-point">💡 中新网武汉12月15日电 (记者 张芹)武汉市教育局15日下午再次发布通知，全市幼儿园、小学、初中12月16日停课</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-15/10749123.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网厦门12月15日电 (记者 闫旭 通讯员 汪桢 陈曦)据厦门边检总站15日披露，截至12月12日，厦门边检总站今年累计查验经福建口岸出入境人员909万人次，超过去年全年总量，同比增长约6%，提前19天超去年总量。" data-title="厦门边检总站今年查验出入境人员909万人次 提前19天超去年总量" data-date="12-15 17:43" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-15 17:43</span>
          <span class="news-item-title">厦门边检总站今年查验出入境人员909万人次 提前19天超去年总量</span>
          <span class="news-value-point">💡 中新网厦门12月15日电 (记者 闫旭 通讯员 汪桢 陈曦)据厦门边检总站15日披露，截至12月12日，厦门边检总站今年累计查验经福建口岸出入境…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/042/295.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 15 日消息，Thread 协议背后的组织 Thread Group（Thread 联盟）近日推出 Tweed 标准，希望解决传统 Mesh 组网在室内环境不稳定的问题。据介绍，Tweed 标准相比 Thread，将工作频段由 2.4GHz 降至 Sub-GHz（IT之家注：1GHz 以下），在欧洲使用 868MHz，在美国则使用 915MHz。同时，Tweed 使用与 Thread 相同的低功耗 IPv6 Mesh 网络架构，针对传输距离、穿墙能力进行专项优化。不过 Tweed 并非面向智能家居，而是定位为商业楼宇的解决方案。我们更有可能看到它被部署在设施自动化等工业场景，而非用于控制家中客厅的灯泡。" data-title="Thread 联盟推出新一代 Mesh 组网标准 Tweed，工作频段由 2.4GHz 转为 Sub" data-date="12-15 17:36" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-15 17:36</span>
          <span class="news-item-title">Thread 联盟推出新一代 Mesh 组网标准 Tweed，工作频段由 2.4GHz 转为 Sub</span>
          <span class="news-value-point">💡 IT之家 12 月 15 日消息，Thread 协议背后的组织 Thread Group（Thread 联盟）近日推出 Tweed 标准，希望解…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/042/282.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 15 日消息，小米 REDMI Pad 3 平板官宣将于 12 月 18 日 10:00 上市，主打大屏长续航，学习、娱乐多场景使用。IT之家注意到，REDMI 红米手机官方微博今日发布了该平板的粉色官图。根据官方最新预热，小米 REDMI Pad 3 平板采用 11″ 黄金尺寸设计，配备一块 2.5K 超清护眼屏幕（276 PPI 像素密度 + 600nits 峰值亮度），并通过德国莱茵 TÜV 三重护眼认证。新平板拥有万级续航，内置 10000mAh 超大电池，宣称“连续看视频长达 13 小时、待机长达 70 天”，1600 次循环后电池容量≥80%，号称“四年长寿命”。REDMI Pad 3 平板还搭载全新小米教育中心 5.0，提供学玩双界面，开机可直达学习桌面，同" data-title="小米 REDMI Pad 3 平板粉色官图公开：万级电池、学玩双界面，12 月 18 日发布" data-date="12-15 17:32" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-15 17:32</span>
          <span class="news-item-title">小米 REDMI Pad 3 平板粉色官图公开：万级电池、学玩双界面，12 月 18 日发布</span>
          <span class="news-value-point">💡 IT之家 12 月 15 日消息，小米 REDMI Pad 3 平板官宣将于 12 月 18 日 10:00 上市，主打大屏长续航，学习、娱乐多…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/042/276.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 15 日消息，消息源 Evan Blass 现已曝光了联想旗下摩托罗拉 Vision Buds Pro 耳机更多信息，该产品在耳机柄处配备了摄像头用于 AI 识别，有望于 2027 年 1 月 6 日举办的 CES 2027 中亮相。这款耳机采用了 Moto Buds Loop 的环绕式耳挂设计，在耳机柄上增加了摄像头，使其具备一定的视觉感知能力，预计其能够与摩托罗拉 Qira AI 助手深度结合，用户能够通过耳机拍摄周围环境，让 AI 识别眼前的物体、回答有关周边事物的问题，甚至实现类似 Meta 智能眼镜的视觉交互体验。事实上，为耳机配备摄像头并非摩托罗拉首次涉足的方向。近年来，市场上多次传出苹果计划为 AirPods Pro 加入摄像头的消息，不过相关产品的推出时间" data-title="联想旗下 Moto Vision Buds Pro 耳机曝光：自带摄像头，预计 CES 2027 亮相" data-date="12-15 17:29" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-15 17:29</span>
          <span class="news-item-title">联想旗下 Moto Vision Buds Pro 耳机曝光：自带摄像头，预计 CES 2027 亮相</span>
          <span class="news-value-point">💡 IT之家 12 月 15 日消息，消息源 Evan Blass 现已曝光了联想旗下摩托罗拉 Vision Buds Pro 耳机更多信息，该产品…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-15/10749048.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="5万现金塞进玩偶 险些进了骗子口袋" data-title="5万现金塞进玩偶 险些进了骗子口袋" data-date="12-15 17:28" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-15 17:28</span>
          <span class="news-item-title">5万现金塞进玩偶 险些进了骗子口袋</span>
          <span class="news-value-point">💡 5万现金塞进玩偶 险些进了骗子口袋</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-15/10749133.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网郑州12月15日电(记者 张楠)记者从河南省郑州市政府新闻办15日举行的新闻发布会上获悉，第十四届中国郑州国际少林武术大赛将于12月18日至22日在郑州举办，共吸引来自24个国家和地区的151支代表队、2126名武者报名参赛。" data-title="海内外逾两千武者将“论剑”少林功夫发源地郑州" data-date="12-15 17:23" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-15 17:23</span>
          <span class="news-item-title">海内外逾两千武者将“论剑”少林功夫发源地郑州</span>
          <span class="news-value-point">💡 中新网郑州12月15日电(记者 张楠)记者从河南省郑州市政府新闻办15日举行的新闻发布会上获悉，第十四届中国郑州国际少林武术大赛将于12月18日…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/042/245.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 15 日消息，苹果今日宣布，自 2026 年 12 月 15 日起，中国香港、中国澳门、中国台湾、新加坡、马来西亚等地区的 iCloud+ 订阅服务新增 Apple TV、Apple Arcade 和 Apple Music Select 服务，用户无需额外付费即可使用。这同时意味着，Apple Arcade 服务首次登陆香港地区。根据苹果官方公告，香港地区 iCloud+ 用户除了可以使用 iCloud 备份、储存和分享个人内容，还可以观看 Apple TV 原创影视作品、畅玩 Apple Arcade 游戏，以及通过 Apple Music Select 收听精选音乐电台。用户还可使用“Apple 活动邀约”等功能，并享受额外的隐私保护服务。Apple Arcade" data-title="加量不加价：苹果 iCloud+ 在港澳台追加 Apple TV 及精选音乐服务，Arcade 首次登陆香港" data-date="12-15 17:14" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-15 17:14</span>
          <span class="news-item-title">加量不加价：苹果 iCloud+ 在港澳台追加 Apple TV 及精选音乐服务，Arcade 首次登陆香港</span>
          <span class="news-value-point">💡 IT之家 12 月 15 日消息，苹果今日宣布，自 2026 年 12 月 15 日起，中国香港、中国澳门、中国台湾、新加坡、马来西亚等地区的 …</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/f1/news/12040/13623925/ferrari-should-involve-lewis-hamilton-in-decision-over-who-replaces-fred-vasseur-as-team-principal-says-karun-chandhok" target="_blank" rel="noopener" data-cat="zonghe" data-summary="据天空体育F1的卡伦·钱德霍克（Karun Chandhok）称，在弗雷德·瓦塞尔（Fred Vasseur）意外离职后，法拉利应确保路易斯·汉密尔顿（Lewis Hamilton）参与意大利车队任命新车队领队的流程。" data-title="Ferrari must involve Hamilton in decision over Vasseur replacement" data-date="12-15 17:00" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-15 17:00</span>
          <span class="news-item-title">法拉利必须让汉密尔顿参与瓦塞尔继任者的决策</span>
          <span class="news-item-title-en">Ferrari must involve Hamilton in decision over Vasseur replacement</span>
          <span class="news-value-point">💡 据天空体育F1的卡伦·钱德霍克（Karun Chandhok）称，在弗雷德·瓦塞尔（Fred Vasseur）意外离职后，法拉利应确保路易斯·汉…</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cmze745xj098o/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zonghe" data-summary="这名传奇慈善家的妻子将获得1亿美元，而他的三名子女每人将继承2,000万美元——这仅占他估计财产总额的不到 1%。" data-title="亿万富翁巴菲特遗产：长期服务员工获10万至逾百万元" data-date="12-15 15:49" data-source="BBC">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-15 15:49</span>
          <span class="news-item-title">亿万富翁巴菲特遗产：长期服务员工获10万至逾百万元</span>
          <span class="news-value-point">💡 这名传奇慈善家的妻子将获得1亿美元，而他的三名子女每人将继承2,000万美元——这仅占他估计财产总额的不到 1%</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/cricket/news/12040/13623774/england-test-series-in-south-africa-what-will-a-stephen-fleming-and-joe-root-led-team-look-like-in-post-bazball-era" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Bazball（英格兰板球队的进攻性打法）很受欢迎，但往往适得其反。" data-title="What will a Fleming and Root England team look like?" data-date="12-15 15:00" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-15 15:00</span>
          <span class="news-item-title">弗莱明和鲁特带领的英格兰队会是什么样子？</span>
          <span class="news-item-title-en">What will a Fleming and Root England team look like?</span>
          <span class="news-value-point">💡 Bazball（英格兰板球队的进攻性打法）很受欢迎，但往往适得其反</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cmqx5njlzl55o/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zonghe" data-summary="17岁的奈扎亚·加迪斯特（Naizaya Gaddist）将以成年人身份在刑事法庭受审，另外两名分别13岁和15岁的疑犯则会在家事法庭面对控罪。" data-title="梁杰财纽约遇袭致死：涉案青少年不认罪" data-date="12-15 14:17" data-source="BBC">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-15 14:17</span>
          <span class="news-item-title">梁杰财纽约遇袭致死：涉案青少年不认罪</span>
          <span class="news-value-point">💡 17岁的奈扎亚·加迪斯特（Naizaya Gaddist）将以成年人身份在刑事法庭受审，另外两名分别13岁和15岁的疑犯则会在家事法庭面对控罪</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-15 18:11（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
