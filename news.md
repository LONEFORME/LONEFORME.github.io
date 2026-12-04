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
      <span>2026-12-04 10:36 抓取更新</span>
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
  <div class="ov-item"><span class="ov-num">7</span><span class="ov-label">独立信源</span></div>
  <div class="ov-item"><span class="ov-num">4</span><span class="ov-label">覆盖频道</span></div>
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">中国新闻网×23 · 天空体育×9</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.chinanews.com.cn/gj/2026/12-04/10742477.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网伦敦12月4日电 (记者 欧阳开宇)英国政府3日宣布追加多项资金，用于安置街头露宿群体，配套成瘾治疗、住房保障，争取在圣诞节前为有需要的露宿者提供脱离街头的帮扶方案。" data-title="英国投入资金安置街头露宿者" data-date="12-04 10:30" data-source="中国新闻网">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
        <span class="hero-featured-date">🕒 12-04 10:30</span>
      </div>
      <h2 class="hero-featured-title">英国投入资金安置街头露宿者</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.bbc.com/zhongwen/articles/ckr5g7z3dmljo/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="keji" data-summary="黄仁勋历经了三小时激烈的答问。美国总统特朗普在听证会期间受访称仍然支持黄仁勋，但未来几天“很容易改变主意”。" data-title="黄仁勋在听证会承认“芯片被走私到中国”" data-date="12-04 10:35" data-source="BBC">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-bbc">🇬🇧 BBC</span>
      </div>
      <p class="hero-sub-title">黄仁勋在听证会承认“芯片被走私到中国”</p>
    </a>
    <a class="hero-sub-card" href="https://www.ithome.com/1/036/777.htm" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="IT之家 12 月 4 日消息，阿里千问大模型今天（4 日）上午宣布正式开源 Qwen4-35B-A3B。其采用 Qwen4 新一代架构，原生多模态，支持百万上下文。新模型性能增强，推理速度更快，每次推理仅激活 3B，部分能力即可媲美千亿参数的 Qwen3.8-Flash，并在大多数评测中超过了海外同等参数规模的 Inkling2 Mini 和稠密模型 Qwen3.8-27B 等热门中小尺寸模型。根据介绍，Qwen4-35B-A3B 拥有更强的智能体能力，擅长处理各类专业知识领域工作，在长文档分析、实时高并发线上服务、企业知识库、端侧部署应用等诸多实用场景，均可胜任，量化版本新模型甚至可直接跑在单张显卡上。Qwen4-35B-A3B 的模型权重已在魔搭社区和 Hugging Face 开源，" data-title="阿里开源 Qwen4-35B-A3B 模型：每次推理仅激活 3B，部分能力可媲美千亿参数 Qwen3.8-Flash" data-date="12-04 10:22" data-source="IT之家">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-cn">🇨🇳 IT之家</span>
      </div>
      <p class="hero-sub-title">阿里开源 Qwen4-35B-A3B 模型：每次推理仅激活 3B，部分能力可媲美千亿参数 Qwen3.8-Flash</p>
    </a>
    <a class="hero-sub-card" href="https://www.ithome.com/1/036/770.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 4 日消息，Backbone 今天除了推出 Backbone Neo 手游手柄外，还同时发布了全新的 PC Remote Play 游戏串流应用，可帮助用户将 Windows PC 游戏串流至手机、电视等设备，让用户无需坐在电脑前也能畅玩 PC 游戏。据介绍，PC Remote Play 的工作原理与其他远程串流工具类似，游戏仍由 Windows PC 运行并承担主要运算负载（暂不支持使用英特尔 GPU 的设备），再将画面串流至其他设备。目前，该应用已登陆 Android、iOS、Apple TV 和 Roku 平台，未来还计划支持 Android TV、三星 Tizen、Vega OS、Fire TV OS 和 LG 智能电视系统。相比英伟达 GeForce NOW 和" data-title="Backbone 推出 PC Remote Play 串流应用，无手柄也能免费跨设备畅玩桌面平台游戏" data-date="12-04 10:19" data-source="IT之家">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-cn">🇨🇳 IT之家</span>
      </div>
      <p class="hero-sub-title">Backbone 推出 PC Remote Play 串流应用，无手柄也能免费跨设备畅玩桌面平台游戏</p>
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
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-04/10742477.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网伦敦12月4日电 (记者 欧阳开宇)英国政府3日宣布追加多项资金，用于安置街头露宿群体，配套成瘾治疗、住房保障，争取在圣诞节前为有需要的露宿者提供脱离街头的帮扶方案。" data-title="英国投入资金安置街头露宿者" data-date="12-04 10:30" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-04 10:30</span>
          <span class="news-item-title">英国投入资金安置街头露宿者</span>
          <span class="news-value-point">💡 中新网伦敦12月4日电 (记者 欧阳开宇)英国政府3日宣布追加多项资金，用于安置街头露宿群体，配套成瘾治疗、住房保障，争取在圣诞节前为有需要的露…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-04/10742476.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网伦敦12月4日电 (记者 欧阳开宇)英国政府3日发布消息称，得益于近期降雨补给，英格兰西南部部分地区脱离严重干旱等级。" data-title="英格兰西南部摆脱严重干旱" data-date="12-04 10:29" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-04 10:29</span>
          <span class="news-item-title">英格兰西南部摆脱严重干旱</span>
          <span class="news-value-point">💡 中新网伦敦12月4日电 (记者 欧阳开宇)英国政府3日发布消息称，得益于近期降雨补给，英格兰西南部部分地区脱离严重干旱等级</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-04/10742458.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月4日电 渥太华消息：加拿大总理卡尼3日在一段视频讲话中承认，加拿大将无法实现前政府设定的2030年减排目标。他说：“事实是气候变化正在恶化。我们无法实现前政府设定的目标。”" data-title="加拿大总理承认该国无法实现2030年减排目标" data-date="12-04 10:27" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-04 10:27</span>
          <span class="news-item-title">加拿大总理承认该国无法实现2030年减排目标</span>
          <span class="news-value-point">💡 中新社北京12月4日电 渥太华消息：加拿大总理卡尼3日在一段视频讲话中承认，加拿大将无法实现前政府设定的2030年减排目标</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-04/10742444.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社柏林12月4日电 (记者 马秀秀)2026德国中国商会年度论坛暨优秀营商案例颁奖活动3日在柏林举办。本届论坛以“变局时代之下的中德合作：将蓝图付诸实践”为主题，汇聚中德政界、工商界、商协会及专业机构代表，共同探讨新形势下中德经贸合作的机遇与实践路径。" data-title="2026德国中国商会年度论坛在柏林举办" data-date="12-04 10:26" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-04 10:26</span>
          <span class="news-item-title">2026德国中国商会年度论坛在柏林举办</span>
          <span class="news-value-point">💡 中新社柏林12月4日电 (记者 马秀秀)2026德国中国商会年度论坛暨优秀营商案例颁奖活动3日在柏林举办</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-04/10742497.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月4日电 据最高人民法院微信公众号消息，为深入贯彻党中央决策部署，准确实施民法典，明晰涉物业纠纷裁判规则，充分发挥典型案例的示范引导效应，引导物业服务人依法履约、业主理性维权、业主自治规范运行，最高人民法院从各地法院报送的案例中选出五个案例作为第二批涉物业纠纷典型案例，现予以发布。本批案例主要体现以下特点：" data-title="最高人民法院发布第二批涉物业纠纷典型案例" data-date="12-04 10:02" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-04 10:02</span>
          <span class="news-item-title">最高人民法院发布第二批涉物业纠纷典型案例</span>
          <span class="news-value-point">💡 中新网12月4日电 据最高人民法院微信公众号消息，为深入贯彻党中央决策部署，准确实施民法典，明晰涉物业纠纷裁判规则，充分发挥典型案例的示范引导效…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-04/10742517.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月4日电 综合日媒报道，日本防卫省12月3日表示，将于11日在北海道上富良野驻屯地部署日本陆上自卫队的远程导弹“25式高速滑翔弹”，其发射装置等装备已于3日运抵该驻屯地。当天，日本民众举行抗议集会，反对政府部署远程导弹。" data-title="日本民众抗议政府部署远程导弹：“绝不允许”“反对战争”" data-date="12-04 09:59" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-04 09:59</span>
          <span class="news-item-title">日本民众抗议政府部署远程导弹：“绝不允许”“反对战争”</span>
          <span class="news-value-point">💡 中新网12月4日电 综合日媒报道，日本防卫省12月3日表示，将于11日在北海道上富良野驻屯地部署日本陆上自卫队的远程导弹“25式高速滑翔弹”，其…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-04/10742508.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网哈尔滨12月4日电(记者 刘璐)12月3日，“开局起步‘十五五’——奋力谱写中国式现代化黑龙江新篇章”系列主题新闻发布会举行第14场，聚焦以高效能司法行政工作护航高质量振兴发展。记者从会上获悉，黑龙江省司法厅在涉外法治建设方面打出服务向北开放“组合拳”，在法律服务、经贸保障等领域交出务实“成绩单”。" data-title="黑龙江：以涉外法治创新实践服务高水平对外开放" data-date="12-04 09:58" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-04 09:58</span>
          <span class="news-item-title">黑龙江：以涉外法治创新实践服务高水平对外开放</span>
          <span class="news-value-point">💡 中新网哈尔滨12月4日电(记者 刘璐)12月3日，“开局起步‘十五五’——奋力谱写中国式现代化黑龙江新篇章”系列主题新闻发布会举行第14场，聚焦…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-04/10742459.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社厦门12月4日电 (记者 张杨彬 李思源)“1974年5月31日，马中签署建交公报，马来西亚同时决定关闭在台北的领事馆。”在厦门的一场国际研讨会上，马来西亚学者、新加坡尤索夫伊萨东南亚研究院资深客座研究员张添财(Peter TC Chang)以此说明50多年前一份公报确立的法理起点。" data-title="中外学者共议捍卫一个中国原则与维护台海和平稳定" data-date="12-04 09:31" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-04 09:31</span>
          <span class="news-item-title">中外学者共议捍卫一个中国原则与维护台海和平稳定</span>
          <span class="news-value-point">💡 中新社厦门12月4日电 (记者 张杨彬 李思源)“1974年5月31日，马中签署建交公报，马来西亚同时决定关闭在台北的领事馆</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-04/10742416.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社联合国12月3日电 联合国安理会3日举行“保护受武装冲突影响的海员”高级别公开辩论会。中国常驻联合国代表傅聪在会上发言，呼吁加大对武装冲突中海员保护问题的关注，共同维护公平、正义、开放、包容的海洋秩序。" data-title="中方呼吁加大对武装冲突中海员保护问题的关注" data-date="12-04 08:59" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-04 08:59</span>
          <span class="news-item-title">中方呼吁加大对武装冲突中海员保护问题的关注</span>
          <span class="news-value-point">💡 中新社联合国12月3日电 联合国安理会3日举行“保护受武装冲突影响的海员”高级别公开辩论会</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/03/us/politics/new-hampshire-democratic-2028-primary-election.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="It’s small, cold and famously protective of its first-in-the-nation status." data-title="Democrats’ 2028 Presidential Primary Has a Wild" data-date="12-04 07:56" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-04 07:56</span>
          <span class="news-item-title">Democrats’ 2028 Presidential Primary Has a Wild</span>
          <span class="news-value-point">💡 It’s small, cold and famously protective of its first-in-the-nation stat…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-04/10742402.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="新华社北京12月3日电(记者曹嘉玥、王慧慧)外交部发言人毛宁3日在例行记者会上答问时表示，针对近期日方在海空领域的侵权挑衅行为，中方已经提出交涉，日方对此是清楚的。日方应当深刻反思纠错，立即停止一切侵权挑衅举动。" data-title="外交部：日方应立即停止一切侵权挑衅举动" data-date="12-04 00:47" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-04 00:47</span>
          <span class="news-item-title">外交部：日方应立即停止一切侵权挑衅举动</span>
          <span class="news-value-point">💡 新华社北京12月3日电(记者曹嘉玥、王慧慧)外交部发言人毛宁3日在例行记者会上答问时表示，针对近期日方在海空领域的侵权挑衅行为，中方已经提出交涉…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-03/10742391.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网义乌12月3日电(董易鑫)据浙江省义乌市政府新闻办公室信息发布平台“义乌发布”3日晚消息，浙江省委日前决定：温建飞任中共金华市委常委、义乌市委书记。12月3日，义乌市十六届人大常委会第四十二次会议决定，金华市人民政府副市长张锡锋任义乌市人民政府副市长、代理义乌市人民政府市长职务。" data-title="温建飞任浙江义乌市委书记 张锡锋任义乌市代市长" data-date="12-03 23:24" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-03 23:24</span>
          <span class="news-item-title">温建飞任浙江义乌市委书记 张锡锋任义乌市代市长</span>
          <span class="news-value-point">💡 中新网义乌12月3日电(董易鑫)据浙江省义乌市政府新闻办公室信息发布平台“义乌发布”3日晚消息，浙江省委日前决定：温建飞任中共金华市委常委、义乌…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-03/10742383.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网南宁12月3日电(黄艳梅 杨彩虹)广西壮族自治区卫生健康委员会3日举行新闻发布会介绍，广西已形成示范引领、多点拓展、梯次推进、全域提质的公立医院改革发展新格局，改革覆盖面、影响力持续扩大，更好地满足民众就近享有优质医疗服务的美好期盼。" data-title="广西公立医院改革全域提质 梧州示范项目带动就医负担稳步下降" data-date="12-03 23:03" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-03 23:03</span>
          <span class="news-item-title">广西公立医院改革全域提质 梧州示范项目带动就医负担稳步下降</span>
          <span class="news-value-point">💡 中新网南宁12月3日电(黄艳梅 杨彩虹)广西壮族自治区卫生健康委员会3日举行新闻发布会介绍，广西已形成示范引领、多点拓展、梯次推进、全域提质的公…</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cq8j43l3ge3xo/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="shizheng" data-summary="乌克兰总统泽连斯基形容，这次的无人机攻击是“绝对蓄意、肆无忌惮且卑劣的俄罗斯恐怖行径”。" data-title="俄罗斯袭乌克兰多处25人死亡，德国驻基辅大使馆受损" data-date="12-03 12:56" data-source="BBC">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-03 12:56</span>
          <span class="news-item-title">俄罗斯袭乌克兰多处25人死亡，德国驻基辅大使馆受损</span>
          <span class="news-value-point">💡 乌克兰总统泽连斯基形容，这次的无人机攻击是“绝对蓄意、肆无忌惮且卑劣的俄罗斯恐怖行径”</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/ckr5g7z3dmljo/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="keji" data-summary="黄仁勋历经了三小时激烈的答问。美国总统特朗普在听证会期间受访称仍然支持黄仁勋，但未来几天“很容易改变主意”。" data-title="黄仁勋在听证会承认“芯片被走私到中国”" data-date="12-04 10:35" data-source="BBC">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-04 10:35</span>
          <span class="news-item-title">黄仁勋在听证会承认“芯片被走私到中国”</span>
          <span class="news-value-point">💡 黄仁勋历经了三小时激烈的答问</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/036/802.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 4 日消息，微软现已发布 Intelligent Terminal 0.3.3301.0 版本更新，主要新增 OSC 7501 标准支持，改进 AI 智能体状态反馈机制，并修复窗口、标签页恢复等问题，同时优化侧边栏导航和显示效果。公开信息显示，Intelligent Terminal 是微软基于 Windows Terminal 分支开发的一款开源终端项目，整体使用体验与标准版 Windows Terminal 相似，主要区别在于将 AI Agent 直接集成到命令行工作流中，方便开发者通过终端调用和管理 AI 智能体。此次更新的一项重要改进是支持 OSC 7501。这是一项用于终端状态反馈的开放标准，允许 AI 智能体及其他工作流以统一方式报告当前运行状态，相关信息也会" data-title="微软推出智能终端 0.3.3301.0 版本：支持 OSC 7501 开放标准、改进 AI 智能体状态反馈机制" data-date="12-04 10:30" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-04 10:30</span>
          <span class="news-item-title">微软推出智能终端 0.3.3301.0 版本：支持 OSC 7501 开放标准、改进 AI 智能体状态反馈机制</span>
          <span class="news-value-point">💡 IT之家 12 月 4 日消息，微软现已发布 Intelligent Terminal 0.3.3301.0 版本更新，主要新增 OSC 750…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/036/794.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 4 日消息，特斯拉 CEO 埃隆 · 马斯克于当地时间周四表示，他预计通用型 Optimus 人形机器人将在“大约一年后”上市。马斯克在特斯拉 2026 年度股东大会上表示，从长远来看，Optimus 人形机器人预计将占特斯拉收入的 80%。“我认为这也是未来令人惊叹的一部分。谁不想拥有自己的个人 C-3PO 或 R2-D2 呢？我觉得每个人都会想要这样的东西，”他强调说。（IT之家注：C-3PO 和 R2-D2 都是《星球大战》中虚构的机器人）马斯克强调，制造 Optimus 人形机器人比开发其原型要困难得多。他补充说，特斯拉预计在明年第四季度之前能够生产出功能完备的机器人，并投入大规模生产。“实际上，Optimus 中的几乎所有部件都是全新的。这意味着我们要么自己生产" data-title="马斯克：特斯拉 Optimus 人形机器人预计 2027 年 Q4 规模化生产" data-date="12-04 10:27" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-04 10:27</span>
          <span class="news-item-title">马斯克：特斯拉 Optimus 人形机器人预计 2027 年 Q4 规模化生产</span>
          <span class="news-value-point">💡 IT之家 12 月 4 日消息，特斯拉 CEO 埃隆 · 马斯克于当地时间周四表示，他预计通用型 Optimus 人形机器人将在“大约一年后”上…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/036/793.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 4 日消息，游戏媒体 gamesradar 昨日（12 月 3 日）发布博文，报道称向 GitHub 提交的最新一轮版权下架申请中，Take-Two Interactive 首次提及“商业发行”，被解读为正在筹备官方 PC 版《侠盗猎车手 VI》（GTA6）的信号。IT之家援引博文介绍，Take-Two 已向 GitHub 提交新一轮 DMCA 申请，GitHub 于 12 月 1 日关闭了 11 个相关项目，并将删除通知适用于各项目的整个分支网络，累计下架约 7,900 个代码库。报道称本次申请目标聚焦 Marvisak 的 VIctory 代码库，目前大量民间移植的 PC 版《GTA6》均基于该项目衍生开发。本次下架的代码库包含 VIctory-NVIDIA、hyph" data-title="官方 PC 版《GTA6》游戏重要线索，Take" data-date="12-04 10:27" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-04 10:27</span>
          <span class="news-item-title">官方 PC 版《GTA6》游戏重要线索，Take</span>
          <span class="news-value-point">💡 IT之家 12 月 4 日消息，游戏媒体 gamesradar 昨日（12 月 3 日）发布博文，报道称向 GitHub 提交的最新一轮版权下架…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-04/10742532.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="中新网12月4日电 综合美媒报道，当地时间3日，美国芯片巨头英伟达公司首席执行官黄仁勋出席国会参议院银行委员会举行的公开听证会，就维护美国在人工智能领域的优势和遵守芯片出口管制等话题接受质询。" data-title="黄仁勋身着西装出席美参院听证会：谈及英伟达、特朗普、妻子家人" data-date="12-04 10:24" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-04 10:24</span>
          <span class="news-item-title">黄仁勋身着西装出席美参院听证会：谈及英伟达、特朗普、妻子家人</span>
          <span class="news-value-point">💡 中新网12月4日电 综合美媒报道，当地时间3日，美国芯片巨头英伟达公司首席执行官黄仁勋出席国会参议院银行委员会举行的公开听证会，就维护美国在人工…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/036/754.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 4 日消息，《日经亚洲》当地时间今日报道称，Renesas（瑞萨电子）拟斥资 700 亿日元（IT之家注：现汇率约合 29.06 亿元人民币）收购 Sharp（夏普）位于日本三重县的第二工厂，并将这座已停产的电视 LCD 显示面板厂改造为半导体晶圆厂。光电显示厂与半导体工厂都需要洁净室、供电供水等一系列基础设施。这意味着此类改造可大幅缩短前期建设用时。瑞萨计划在夏普三重二厂建设 12 英寸的半导体前端生产线，用于生产服务于泛 AI 关联产业的外部芯片，如电源管理芯片 (PMIC)、存储模组接口芯片。这笔交易有助于瑞萨提升半导体产能的自主性，减少对台积电外部合同制造企业的依赖。该企业可能需要在晶圆厂所需的生产设备上花费数千亿日元。参考https://asia.nikkei." data-title="消息称瑞萨电子拟斥资 700 亿日元收购夏普三重二厂，改建为半导体晶圆厂" data-date="12-04 10:12" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-04 10:12</span>
          <span class="news-item-title">消息称瑞萨电子拟斥资 700 亿日元收购夏普三重二厂，改建为半导体晶圆厂</span>
          <span class="news-value-point">💡 IT之家 12 月 4 日消息，《日经亚洲》当地时间今日报道称，Renesas（瑞萨电子）拟斥资 700 亿日元（IT之家注：现汇率约合 29.…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/03/business/jensen-huang-senate-hearing-takeaways.html" target="_blank" rel="noopener" data-cat="keji" data-summary="For about three hours, the questioning of the Nvidia chief executive was fierce. “You don’t have credibility here,” one senator told him." data-title="Takeaways From a Contentious Senate Hearing With Jensen Huang, Nvidia’s CEO" data-date="12-04 09:51" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-04 09:51</span>
          <span class="news-item-title">Takeaways From a Contentious Senate Hearing With Jensen Huang, Nvidia’s CEO</span>
          <span class="news-value-point">💡 For about three hours, the questioning of the Nvidia chief executive was…</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/03/nvidia-ceo-jensen-huangs-credibility-takes-a-beating-in-the-senate/" target="_blank" rel="noopener" data-cat="keji" data-summary="Senators from both parties challenged Nvidia CEO Jensen Huang’s credibility, pressing him on chip smuggling to China, his relationship with Trump, and his affair with a former Megaspeed executive." data-title="Nvidia CEO Jensen Huang’s credibility takes a beating in the Senate" data-date="12-04 08:35" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-04 08:35</span>
          <span class="news-item-title">Nvidia CEO Jensen Huang’s credibility takes a beating in the Senate</span>
          <span class="news-value-point">💡 Senators from both parties challenged Nvidia CEO Jensen Huang’s credibil…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-04/10742422.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="高校给学生、老师发算力正在从零星试水变成一股潮流。" data-title="高校给师生发“Token”，会改变什么" data-date="12-04 07:17" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-04 07:17</span>
          <span class="news-item-title">高校给师生发“Token”，会改变什么</span>
          <span class="news-value-point">💡 高校给学生、老师发算力正在从零星试水变成一股潮流</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/ai-artificial-intelligence/1050049/jensen-huang-disastrous-performance-congress" target="_blank" rel="noopener" data-cat="keji" data-summary="You know, I was told by a lot of AI-boosters that Jensen Huang was an indispensable genius, that Nvidia - no, the entire AI industry - couldn&#39;t possibly do without him, that he was ferociously competent and had negotiated supply chain deals no one else possibly could. And what I saw in the Senate Banking […]" data-title="Silicon Valley, is this your king?" data-date="12-04 07:15" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-04 07:15</span>
          <span class="news-item-title">Silicon Valley, is this your king?</span>
          <span class="news-value-point">💡 You know, I was told by a lot of AI-boosters that Jensen Huang was an in…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/ai-artificial-intelligence/1049852/encryption-ai-cracked-rumors" target="_blank" rel="noopener" data-cat="keji" data-summary="The warnings have become dire. &quot;Do not ignore this. Do not underestimate it,&quot; Cloudflare CEO Matthew Prince wrote on X. &quot;hearing … it&#39;s probably over for [Bitcoin],&quot; read a popular X post. More advanced encryption standards are needed &quot;as soon as possible,&quot; declared a group of some of the world&#39;s most powerful tech companies. Rumors […]" data-title="Rumors of the encryption AI apocalypse keep coming" data-date="12-04 06:59" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-04 06:59</span>
          <span class="news-item-title">Rumors of the encryption AI apocalypse keep coming</span>
          <span class="news-value-point">💡 The warnings have become dire. "Do not ignore this. Do not underestimate…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/03/technology/jensen-huang-nvidia-senate-hearing.html" target="_blank" rel="noopener" data-cat="keji" data-summary="In his first public accounting for revelations of an affair with a woman who has been linked to Chinese intelligence, Jensen Huang repeatedly stumbled under withering questioning." data-title="Senators Rebuke Nvidia CEO Jensen Huang in Combative 3" data-date="12-04 06:43" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-04 06:43</span>
          <span class="news-item-title">Senators Rebuke Nvidia CEO Jensen Huang in Combative 3</span>
          <span class="news-value-point">💡 In his first public accounting for revelations of an affair with a woman…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/03/us/politics/trump-nvidia-jensen-huang.html" target="_blank" rel="noopener" data-cat="keji" data-summary="President Trump told The New York Times that Republicans should feel free to investigate Mr. Huang and his company. His remarks come as his embrace of Nvidia’s chief executive becomes a political liability." data-title="Trump Signals That His Support for Nvidia’s Jensen Huang Has Its Limits" data-date="12-04 06:41" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-04 06:41</span>
          <span class="news-item-title">Trump Signals That His Support for Nvidia’s Jensen Huang Has Its Limits</span>
          <span class="news-value-point">💡 President Trump told The New York Times that Republicans should feel fre…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-04/10742407.shtml" target="_blank" rel="noopener" data-cat="keji" data-summary="更便宜安全的电池、更省电的数据中心、更耐用的电子产品……这些都与新材料研究息息相关，而AI正在极大提高这一领域的效率——近日，中国材料研究学会秘书长张增志在第四届世界材料大会新闻吹风会上说：“AI不仅筛选新材料的效率高，而且对各种材料的组合天马行空，人工智能将从根本上重构材料研发范式。”" data-title="AI“找”新材料，会取代科学家吗" data-date="12-04 06:40" data-source="中国新闻网">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-04 06:40</span>
          <span class="news-item-title">AI“找”新材料，会取代科学家吗</span>
          <span class="news-value-point">💡 更便宜安全的电池、更省电的数据中心、更耐用的电子产品……这些都与新材料研究息息相关，而AI正在极大提高这一领域的效率——近日，中国材料研究学会秘…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/tech/1049951/jensen-huang-congress-testimony-biggest-moments" target="_blank" rel="noopener" data-cat="keji" data-summary="Nvidia CEO Jensen Huang just spent around three hours before the Senate Banking Committee, where lawmakers grilled him on national security concerns and AI chip smuggling to China. They also questioned him about his affairs with former Megaspeed executive and alleged Chinese spy Alice Huang and Nvidia vice president of healthcare Kimberly Powell. H" data-title="9 big moments from Jensen Huang’s hearing" data-date="12-04 05:47" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-04 05:47</span>
          <span class="news-item-title">9 big moments from Jensen Huang’s hearing</span>
          <span class="news-value-point">💡 Nvidia CEO Jensen Huang just spent around three hours before the Senate …</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.ithome.com/1/036/777.htm" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="IT之家 12 月 4 日消息，阿里千问大模型今天（4 日）上午宣布正式开源 Qwen4-35B-A3B。其采用 Qwen4 新一代架构，原生多模态，支持百万上下文。新模型性能增强，推理速度更快，每次推理仅激活 3B，部分能力即可媲美千亿参数的 Qwen3.8-Flash，并在大多数评测中超过了海外同等参数规模的 Inkling2 Mini 和稠密模型 Qwen3.8-27B 等热门中小尺寸模型。根据介绍，Qwen4-35B-A3B 拥有更强的智能体能力，擅长处理各类专业知识领域工作，在长文档分析、实时高并发线上服务、企业知识库、端侧部署应用等诸多实用场景，均可胜任，量化版本新模型甚至可直接跑在单张显卡上。Qwen4-35B-A3B 的模型权重已在魔搭社区和 Hugging Face 开源，" data-title="阿里开源 Qwen4-35B-A3B 模型：每次推理仅激活 3B，部分能力可媲美千亿参数 Qwen3.8-Flash" data-date="12-04 10:22" data-source="IT之家">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-04 10:22</span>
          <span class="news-item-title">阿里开源 Qwen4-35B-A3B 模型：每次推理仅激活 3B，部分能力可媲美千亿参数 Qwen3.8-Flash</span>
          <span class="news-value-point">💡 IT之家 12 月 4 日消息，阿里千问大模型今天（4 日）上午宣布正式开源 Qwen4-35B-A3B</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cx5y125y0rr7o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="在本赛季英超联赛的每一轮比赛之后，特洛伊·迪尼（ Troy Deeney ）都给了我们本周最佳球队。你同意他的选择吗？" data-title="Who has made Troy&#39;s Premier League team of the week?" data-date="12-04 08:04" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-04 08:04</span>
          <span class="news-item-title">谁入选了特洛伊本周的英超联赛球队？</span>
          <span class="news-item-title-en">Who has made Troy's Premier League team of the week?</span>
          <span class="news-value-point">💡 在本赛季英超联赛的每一轮比赛之后，特洛伊·迪尼（ Troy Deeney ）都给了我们本周最佳球队</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13619688/manchester-united-transfer-news-trio-of-stars-heading-for-old-trafford-exit-in-january-paper-talk" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="The top stories and transfer rumours from Friday&#39;s newspapers..." data-title="Papers: Trio of Man Utd stars heading for Old Trafford exit in January" data-date="12-04 07:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-04 07:30</span>
          <span class="news-item-title">Papers: Trio of Man Utd stars heading for Old Trafford exit in January</span>
          <span class="news-value-point">💡 The top stories and transfer rumours from Friday's newspapers...</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13619688/manchester-united-transfer-news-trio-of-stars-heading-for-old-trafford-exit-in-january-paper-talk" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="The top stories and transfer rumours from Friday&#39;s newspapers..." data-title="Papers: Trio of Man Utd stars heading for Old Trafford exit in January" data-date="12-04 07:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-04 07:30</span>
          <span class="news-item-title">Papers: Trio of Man Utd stars heading for Old Trafford exit in January</span>
          <span class="news-value-point">💡 The top stories and transfer rumours from Friday's newspapers...</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cr7821ved12po?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="BBC Sport football expert Chris Sutton takes on intergalactic space warrior Count Binface, plus the BBC readers and AI, with his predictions for this weekend&#39;s Premier League fixtures." data-title="Who is talking rubbish? Sutton&#39;s predictions v Count Binface" data-date="12-04 06:53" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-04 06:53</span>
          <span class="news-item-title">Who is talking rubbish? Sutton's predictions v Count Binface</span>
          <span class="news-value-point">💡 BBC Sport football expert Chris Sutton takes on intergalactic space warr…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13279313/fulham-transfers-latest-news-rumours-and-gossip-live-updates-goals-and-highlights" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Fulham latest: Arbeloa heaps praise on in" data-title="Fulham latest: Arbeloa heaps praise on in" data-date="12-04 06:47" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-04 06:47</span>
          <span class="news-item-title">Fulham latest: Arbeloa heaps praise on in</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/c623jrn9k9gjo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Seeking a response after a poor first half against Fulham, Spurs manager Roberto de Zerbi made a triple substitution and changed his formation. Unfortunately for him, the man he really needed was in the stands." data-title="Missing the Maddison X-factor - tinkerman De Zerbi struggles for Spurs fix" data-date="12-04 06:46" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-04 06:46</span>
          <span class="news-item-title">Missing the Maddison X-factor - tinkerman De Zerbi struggles for Spurs fix</span>
          <span class="news-value-point">💡 Seeking a response after a poor first half against Fulham, Spurs manager…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025489/tottenham-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Spurs latest: De Zerbi &#39;proud&#39; of fightback vs Fulham" data-title="Spurs latest: De Zerbi &#39;proud&#39; of fightback vs Fulham" data-date="12-04 06:44" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-04 06:44</span>
          <span class="news-item-title">Spurs latest: De Zerbi 'proud' of fightback vs Fulham</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cqd01y7zvdp1o?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Sunderland say Pro Ref has admitted there was a &quot;mistake&quot; in the build-up to Liverpool&#39;s opening goal in the Black Cats&#39; 2-1 defeat at Anfield." data-title="Liverpool opener included mistake, Pro Ref tells Sunderland" data-date="12-04 06:13" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-04 06:13</span>
          <span class="news-item-title">Liverpool opener included mistake, Pro Ref tells Sunderland</span>
          <span class="news-value-point">💡 Sunderland say Pro Ref has admitted there was a "mistake" in the build-u…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/tottenham-hotspur-vs-fulham/report/559573" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Lucas Bergvall&#39;s deflected strike earned Spurs a 1-1 draw with Fulham on a night Roberto De Zerbi opted to rest key man James Maddison." data-title="Spurs miss Maddison in draw with Fulham" data-date="12-04 05:59" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-04 05:59</span>
          <span class="news-item-title">Spurs miss Maddison in draw with Fulham</span>
          <span class="news-value-point">💡 Lucas Bergvall's deflected strike earned Spurs a 1-1 draw with Fulham on…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13619635/premier-league-predictions-jones-knows-best-bets-newcastle-vs-sunderland-tottenham-vs-arsenal-and-more" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="我们的顶级投注顾问刘易斯·琼斯（又名Jones Knows）提供他对英超联赛的分析和投注见解。" data-title="PL Predictions: How will your team fare this weekend?" data-date="12-04 05:55" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-04 05:55</span>
          <span class="news-item-title">PL预测：您的团队本周末的表现如何？</span>
          <span class="news-item-title-en">PL Predictions: How will your team fare this weekend?</span>
          <span class="news-value-point">💡 我们的顶级投注顾问刘易斯·琼斯（又名Jones Knows）提供他对英超联赛的分析和投注见解</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13619635/premier-league-predictions-jones-knows-best-bets-newcastle-vs-sunderland-tottenham-vs-arsenal-and-more" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="我们的顶级投注顾问刘易斯·琼斯（又名Jones Knows）提供他对英超联赛的分析和投注见解。" data-title="PL Predictions: How will your team fare this weekend?" data-date="12-04 05:55" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-04 05:55</span>
          <span class="news-item-title">PL预测：您的团队本周末的表现如何？</span>
          <span class="news-item-title-en">PL Predictions: How will your team fare this weekend?</span>
          <span class="news-value-point">💡 我们的顶级投注顾问刘易斯·琼斯（又名Jones Knows）提供他对英超联赛的分析和投注见解</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/watch/video/13619743/goal-r-muniz-21-tottenham-hotspur-0-1-fulham" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Rodrigo Muniz gives Fulham a first-half lead at Tottenham" data-title="Clever Muniz finish gives Fulham opener at Spurs!" data-date="12-04 04:28" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-04 04:28</span>
          <span class="news-item-title">Clever Muniz finish gives Fulham opener at Spurs!</span>
          <span class="news-value-point">💡 Rodrigo Muniz gives Fulham a first-half lead at Tottenham</span>
        </a>
        <a class="news-item" href="https://www.bbc.co.uk/sport/football/articles/cklyew1d45xjo?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="It has been a month of VAR controversy in the Premier League, topped by the Viktor Gyokeres saga. Is it getting worse?" data-title="A bad month for VAR - but has it actually got worse?" data-date="12-04 03:02" data-source="BBC">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-04 03:02</span>
          <span class="news-item-title">A bad month for VAR - but has it actually got worse?</span>
          <span class="news-value-point">💡 It has been a month of VAR controversy in the Premier League, topped by …</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13619727/sunderland-say-pro-ref-chief-howard-webb-acknowledged-mistake-in-build-up-to-florian-wirtzs-opener-for-liverpool" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Referees&#39; chief Howard Webb has acknowledged a mistake by the assistant referee in the build-up to Liverpool&#39;s opener in their 2-1 win over Sunderland." data-title="Pro Ref admits mistake in Liverpool opener vs Sunderland" data-date="12-04 02:51" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-04 02:51</span>
          <span class="news-item-title">Pro Ref admits mistake in Liverpool opener vs Sunderland</span>
          <span class="news-value-point">💡 Referees' chief Howard Webb has acknowledged a mistake by the assistant …</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.ithome.com/1/036/770.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 4 日消息，Backbone 今天除了推出 Backbone Neo 手游手柄外，还同时发布了全新的 PC Remote Play 游戏串流应用，可帮助用户将 Windows PC 游戏串流至手机、电视等设备，让用户无需坐在电脑前也能畅玩 PC 游戏。据介绍，PC Remote Play 的工作原理与其他远程串流工具类似，游戏仍由 Windows PC 运行并承担主要运算负载（暂不支持使用英特尔 GPU 的设备），再将画面串流至其他设备。目前，该应用已登陆 Android、iOS、Apple TV 和 Roku 平台，未来还计划支持 Android TV、三星 Tizen、Vega OS、Fire TV OS 和 LG 智能电视系统。相比英伟达 GeForce NOW 和" data-title="Backbone 推出 PC Remote Play 串流应用，无手柄也能免费跨设备畅玩桌面平台游戏" data-date="12-04 10:19" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-04 10:19</span>
          <span class="news-item-title">Backbone 推出 PC Remote Play 串流应用，无手柄也能免费跨设备畅玩桌面平台游戏</span>
          <span class="news-value-point">💡 IT之家 12 月 4 日消息，Backbone 今天除了推出 Backbone Neo 手游手柄外，还同时发布了全新的 PC Remote P…</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/036/758.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 4 日消息，据 notateslaapp 报道，特斯拉 CEO 埃隆 · 马斯克于当地时间周四在 2026 年年度股东大会上表示，特斯拉目前拥有超过 170 万已付费使用 FSD 功能的客户。IT之家注意到，马斯克公布的数据与特斯拉在第三季度财报中所报告的数据一致：FSD 的活跃订阅用户数量达到了 174 万，这一数字包括了每月订阅用户以及直接购买该服务的人。第三季度，在北美交付的特斯拉新车中，有超过 75% 的用户都订阅了 FSD 服务。与几个月前相比，这一进步非常显著。在第二季度末，特斯拉有约 148 万活跃的 FSD 用户，而 2021 年时这一数字仅为约 40 万付费用户。由于特斯拉在大多数市场取消了一次性购买模式，现在几乎所有新的 FSD 用户都是订阅用户。“我" data-title="马斯克：特斯拉 FSD 全球付费用户达 170 万，已经接近实现“睡一觉就到目的地”" data-date="12-04 10:15" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-04 10:15</span>
          <span class="news-item-title">马斯克：特斯拉 FSD 全球付费用户达 170 万，已经接近实现“睡一觉就到目的地”</span>
          <span class="news-value-point">💡 IT之家 12 月 4 日消息，据 notateslaapp 报道，特斯拉 CEO 埃隆 · 马斯克于当地时间周四在 2026 年年度股东大会上…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/03/us/politics/democrats-260-house-seats-minnesota-jake-johnson.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Adding to the Democrats’ midterm wave, a former high school math teacher unseated a Republican incumbent in southern Minnesota." data-title="Democrats Reach 260 House Seats as Jake Johnson Wins Minnesota Recount" data-date="12-04 10:06" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-04 10:06</span>
          <span class="news-item-title">Democrats Reach 260 House Seats as Jake Johnson Wins Minnesota Recount</span>
          <span class="news-value-point">💡 Adding to the Democrats’ midterm wave, a former high school math teacher…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-04/10742437.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网12月4日电 据中央气象台网站4日消息，自今天开始，中东部大范围雨雪天气将陆续上线，其中4-5日，中东部以降雨为主，山东南部、河南南部、安徽中北部、江苏等地部分地区有大雨，局地暴雨。6日后，随着冷空气南下，西北地区东部、华北中南部、黄淮中西部等地将会出现雨转雨夹雪或雪，内蒙古中部、陕西北部、甘肃东部、山西、河北北部、河南中北部等局地有大到暴雪。同时，江西东北部、浙江西部、福建北部等部分地区有大雨，局地暴雨。" data-title="中东部大范围雨雪来袭 豫鄂苏皖有大到暴雨" data-date="12-04 09:57" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-04 09:57</span>
          <span class="news-item-title">中东部大范围雨雪来袭 豫鄂苏皖有大到暴雨</span>
          <span class="news-value-point">💡 中新网12月4日电 据中央气象台网站4日消息，自今天开始，中东部大范围雨雪天气将陆续上线，其中4-5日，中东部以降雨为主，山东南部、河南南部、安…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-04/10742505.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网兰州12月4日电 (记者 冯志军)一头是常年无有效降水的旱情考验，另一头是由旱转汛的防汛抗险。在素有“十年九旱”之称的甘肃大地，防洪安全与供水安全，被甘肃官方视为水安全的重要组成部分。" data-title="“怕旱更怕涝”的甘肃如何治水？" data-date="12-04 09:57" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-04 09:57</span>
          <span class="news-item-title">“怕旱更怕涝”的甘肃如何治水？</span>
          <span class="news-value-point">💡 中新网兰州12月4日电 (记者 冯志军)一头是常年无有效降水的旱情考验，另一头是由旱转汛的防汛抗险</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-04/10742510.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中青报·中青网记者 李思" data-title="黑土地气候悄然“转身” 东北正在变暖变湿，如何影响你我生活？" data-date="12-04 09:51" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-04 09:51</span>
          <span class="news-item-title">黑土地气候悄然“转身” 东北正在变暖变湿，如何影响你我生活？</span>
          <span class="news-value-point">💡 中青报·中青网记者 李思</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cwlylgz180ldo/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zonghe" data-summary="美国监管机构批准SpaceX推进部署多达100万颗卫星的计划，引发专家批评。" data-title="在太空建造AI数据中心：更环保的方案还是高风险的实验？" data-date="12-04 09:44" data-source="BBC">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-04 09:44</span>
          <span class="news-item-title">在太空建造AI数据中心：更环保的方案还是高风险的实验？</span>
          <span class="news-value-point">💡 美国监管机构批准SpaceX推进部署多达100万颗卫星的计划，引发专家批评</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-04/10742450.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="家里有些物件" data-title="快自查！家里这些物品，阳光下易变“点火器”" data-date="12-04 09:30" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-04 09:30</span>
          <span class="news-item-title">快自查！家里这些物品，阳光下易变“点火器”</span>
          <span class="news-value-point">💡 家里有些物件</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-04/10742430.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网12月4日电 据中央气象台网站消息，中央气象台12月4日06时继续发布大雾黄色预警：预计，12月4日早晨至上午，安徽南部、湖北东南部、江西中北部、湖南中部和东北部、重庆中西部、广西中部等地有大雾，其中，江西中部、重庆中西部、广西中部等地的部分地区有浓雾或强浓雾。" data-title="大雾黄色预警继续：江西重庆广西部分地区有浓雾或强浓雾" data-date="12-04 08:18" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-04 08:18</span>
          <span class="news-item-title">大雾黄色预警继续：江西重庆广西部分地区有浓雾或强浓雾</span>
          <span class="news-value-point">💡 中新网12月4日电 据中央气象台网站消息，中央气象台12月4日06时继续发布大雾黄色预警：预计，12月4日早晨至上午，安徽南部、湖北东南部、江西…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-04/10742433.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="中新网12月4日电 据中央气象台网站4日消息，昨日，新疆、内蒙古等地出现降雪；今晨，湖南、江西、广西等地出现大雾。预计4日起，中东部地区将有大范围雨雪过程，局地有冻雨，关注积雪、道路结冰等对交通出行、城市运行等的影响，做好设施农业、临时搭建物、大跨度建筑等加固，防范压垮风险。另外，今天江西、广西、重庆等地仍有大雾，部分地区有浓雾或强浓雾，关注对交通的影响。" data-title="中东部将有大范围雨雪天气 赣渝桂等地有大雾天气" data-date="12-04 08:18" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-04 08:18</span>
          <span class="news-item-title">中东部将有大范围雨雪天气 赣渝桂等地有大雾天气</span>
          <span class="news-value-point">💡 中新网12月4日电 据中央气象台网站4日消息，昨日，新疆、内蒙古等地出现降雪</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/03/jensen-huang-lied-to-congress-and-should-be-prosecuted-warren-says/" target="_blank" rel="noopener" data-cat="zonghe" data-summary="The Senate Banking Committee&#39;s top Democrat said she would talk with colleagues about referring Huang to the Justice Department for possible criminal prosecution." data-title="Jensen Huang lied to Congress and should be prosecuted, Warren says" data-date="12-04 08:14" data-source="TechCrunch">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-04 08:14</span>
          <span class="news-item-title">Jensen Huang lied to Congress and should be prosecuted, Warren says</span>
          <span class="news-value-point">💡 The Senate Banking Committee's top Democrat said she would talk with col…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/transportation/1049833/tesla-shareholder-meeting-spacex-merger-silence" target="_blank" rel="noopener" data-cat="zonghe" data-summary="At Tesla&#39;s annual meeting in Austin on Thursday, shareholders spent 90 minutes fawning over Elon Musk&#39;s sci-fi roadmap - robotaxis, humanoid armies, and an &quot;abundant&quot; future - while dutifully ignoring the $3.7 trillion elephant in the room: a potential merger with SpaceX. The reason they avoided the topic was clear from the get-go: Tesla said […]" data-title="Tesla shareholders lavish praise on Elon Musk and his robots — and avoid SpaceX merger talks" data-date="12-04 08:06" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-04 08:06</span>
          <span class="news-item-title">Tesla shareholders lavish praise on Elon Musk and his robots — and avoid SpaceX merger talks</span>
          <span class="news-value-point">💡 At Tesla's annual meeting in Austin on Thursday, shareholders spent 90 m…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-04/10742423.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="当骗局“混进”大学生活，高校师生如何应对" data-title="当骗局“混进”大学生活，高校师生如何应对" data-date="12-04 07:21" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-04 07:21</span>
          <span class="news-item-title">当骗局“混进”大学生活，高校师生如何应对</span>
          <span class="news-value-point">💡 当骗局“混进”大学生活，高校师生如何应对</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/sh/2026/12-04/10742420.shtml" target="_blank" rel="noopener" data-cat="zonghe" data-summary="真相来了丨长期戴美鼻夹会损伤鼻腔 未成年人风险更高" data-title="长期戴美鼻夹会损伤鼻腔 未成年人风险更高" data-date="12-04 07:11" data-source="中国新闻网">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-04 07:11</span>
          <span class="news-item-title">长期戴美鼻夹会损伤鼻腔 未成年人风险更高</span>
          <span class="news-value-point">💡 真相来了丨长期戴美鼻夹会损伤鼻腔 未成年人风险更高</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/03/vibe-coding-startups-look-to-advertising-for-growth-but-spam-risks-loom/" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Google-backed Emergent and Silicon Valley startup Replit are integrating Google Ads into their AI coding platforms to help users attract customers." data-title="Vibe-coding startups look to advertising for growth, but spam risks loom" data-date="12-04 06:22" data-source="TechCrunch">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-04 06:22</span>
          <span class="news-item-title">Vibe-coding startups look to advertising for growth, but spam risks loom</span>
          <span class="news-value-point">💡 Google-backed Emergent and Silicon Valley startup Replit are integrating…</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-04 10:36（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
