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
      <span>2026-12-09 07:39 抓取更新</span>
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
  <div class="ov-item"><span class="ov-num" style="font-size:13px;line-height:1.5">天空体育×19 · 中国新闻网×13</span><span class="ov-label">TOP 信源</span></div>
  <div class="ov-note">按来源聚合 · 最近 24 小时精选</div>
</div>
<div class="news-hero">
  <div class="news-hero-badge">🔥 今日头条焦点</div>
  <a class="hero-featured-card" href="https://www.chinanews.com.cn/gn/2026/12-09/10745241.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="网络勾连窃密陷阱大起底之“如何防中招”" data-title="如何防中招？起底境外间谍网络勾连窃密陷阱" data-date="12-09 07:18" data-source="中国新闻网">
    <div class="hero-featured-body">
      <div class="hero-featured-meta">
        <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
        <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
        <span class="hero-featured-date">🕒 12-09 07:18</span>
      </div>
      <h2 class="hero-featured-title">如何防中招？起底境外间谍网络勾连窃密陷阱</h2>
    </div>
    <span class="hero-featured-arrow">→</span>
  </a>
  <div class="hero-sub-grid">
    <a class="hero-sub-card" href="https://www.ithome.com/1/038/958.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 9 日消息，消息源 @_evanblass_ 昨日（12 月 8 日）在 X 平台发布推文，分享了一组疑似官方的宣传图，再次展示了摩托罗拉首款宽折叠手机 Razr Flex 27。外观方面，根据曝光的宣传图，这款手机背面是布面质感，摄像头模组呈药丸形。最大的亮点是主屏支持手写笔，用户可以记笔记、画画。其中一张图展示了手机半折叠立在桌面的样子，可用于拍照、录像和自拍。在尺寸方面，Razr Flex 27 配备 4.97 英寸外屏和 6.92 英寸可折叠内屏。作为对比，三星 Galaxy Z Fold8 的外屏为 5.5 英寸，内屏为 7.6 英寸。配置方面，传闻称该机搭载高通骁龙 8 Gen 5 处理器，电池容量 5,000 毫安时，支持无线充电。后置为双 50MP 摄像头" data-title="摩托罗拉首款宽折叠手机 Razr Flex 27 宣传图曝光，支持手写笔" data-date="12-09 07:08" data-source="IT之家">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
        <span class="source-badge source-cn">🇨🇳 IT之家</span>
      </div>
      <p class="hero-sub-title">摩托罗拉首款宽折叠手机 Razr Flex 27 宣传图曝光，支持手写笔</p>
    </a>
    <a class="hero-sub-card" href="https://www.skysports.com/football/live-blog/11661/13025492/man-utd-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Man Utd latest: Longest run without a clean sheet for 62 years" data-title="Man Utd latest: Longest run without a clean sheet for 62 years" data-date="12-09 06:50" data-source="天空体育">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
        <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
      </div>
      <p class="hero-sub-title">曼联最新消息：62年来最长不零封纪录</p>
    </a>
    <a class="hero-sub-card" href="https://www.ithome.com/1/038/959.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 9 日消息，据彭博社当地时间 12 月 8 日报道，苹果计划在 2027 年发布一款配备机械臂的 HomeView 新版本。如果苹果能达成开发目标并解决软硬件问题，该产品最早可能在 WWDC（苹果全球开发者大会）上亮相，并有望在年底前正式发售。这款桌面机器人将是 HomeView 的高端版本，配备约 9 英寸显示屏，并带有一个可随需移动屏幕的机械臂。该机械臂支持垂直和水平移动，底座可实现 360 度旋转。现有的 HomeView 配备的是 7 英寸方形屏幕，而升级后的机器人版本将采用更接近 iPad 设计的长方形屏幕。除了屏幕更大和配备可动机械臂外，该设备的整体设计和配色方案将与现款保持一致。苹果一直在致力于优化该产品的操作系统并降低机械臂的运行噪音，近几个月已取得一定进" data-title="彭博：苹果计划 2027 年推出带机械臂的高端 HomeView，有望 WWDC 亮相" data-date="12-09 07:14" data-source="IT之家">
      <div class="hero-sub-meta">
        <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
        <span class="source-badge source-cn">🇨🇳 IT之家</span>
      </div>
      <p class="hero-sub-title">彭博：苹果计划 2027 年推出带机械臂的高端 HomeView，有望 WWDC 亮相</p>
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
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-09/10745241.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="网络勾连窃密陷阱大起底之“如何防中招”" data-title="如何防中招？起底境外间谍网络勾连窃密陷阱" data-date="12-09 07:18" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-09 07:18</span>
          <span class="news-item-title">如何防中招？起底境外间谍网络勾连窃密陷阱</span>
          <span class="news-value-point">💡 网络勾连窃密陷阱大起底之“如何防中招”</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-09/10745239.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月9日电 当地时间8日，俄罗斯外交部网站发布通报表示，俄方7日向日本驻俄罗斯大使馆提出强烈抗议，反对日本计划2026年年底前在北海道上富良野驻屯地长期部署配备高超音速弹头的导弹系统。" data-title="俄罗斯强烈抗议：日本拟在北海道部署导弹绝不可接受" data-date="12-09 07:14" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-09 07:14</span>
          <span class="news-item-title">俄罗斯强烈抗议：日本拟在北海道部署导弹绝不可接受</span>
          <span class="news-value-point">💡 中新网12月9日电 当地时间8日，俄罗斯外交部网站发布通报表示，俄方7日向日本驻俄罗斯大使馆提出强烈抗议，反对日本计划2026年年底前在北海道上…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/08/us/politics/congress-democrats-freshmen.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="甚至在宣誓就职之前，新当选的众议院和参议院民主党人就在努力将自己的印记烙在长期由资深议员主导的机构上。" data-title="Incoming Democrats Flex Their Muscle in Congress, Demanding Changes" data-date="12-09 06:44" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-09 06:44</span>
          <span class="news-item-title">即将上任的民主党人在国会展示实力，要求变革</span>
          <span class="news-item-title-en">Incoming Democrats Flex Their Muscle in Congress, Demanding Changes</span>
          <span class="news-value-point">💡 甚至在宣誓就职之前，新当选的众议院和参议院民主党人就在努力将自己的印记烙在长期由资深议员主导的机构上</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-09/10745234.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新网12月9日电 据路透社报道，阿富汗国防部当地时间9日称，阿军方对巴基斯坦俾路支省努什基地区发动报复性空袭，作为对巴基斯坦军方空袭阿富汗尼姆鲁兹省的回应。" data-title="阿富汗国防部：对巴基斯坦境内目标发动报复性空袭" data-date="12-09 06:31" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-09 06:31</span>
          <span class="news-item-title">阿富汗国防部：对巴基斯坦境内目标发动报复性空袭</span>
          <span class="news-value-point">💡 中新网12月9日电 据路透社报道，阿富汗国防部当地时间9日称，阿军方对巴基斯坦俾路支省努什基地区发动报复性空袭，作为对巴基斯坦军方空袭阿富汗尼姆…</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-09/10745233.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="当地时间12月8日，美国俄亥俄州哥伦布市北部的温兰公园小学校外发生枪击事件，造成两名未成年人死亡。这两人此前因伤势危重被送往附近医院救治，随后均被宣告死亡。" data-title="美国俄亥俄州一小学附近发生枪击案 2名未成年人死亡" data-date="12-09 06:29" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-09 06:29</span>
          <span class="news-item-title">美国俄亥俄州一小学附近发生枪击案 2名未成年人死亡</span>
          <span class="news-value-point">💡 当地时间12月8日，美国俄亥俄州哥伦布市北部的温兰公园小学校外发生枪击事件，造成两名未成年人死亡</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-09/10745232.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="当地时间8日，也门胡塞武装发表声明，威胁袭击沙特首都利雅得的地标建筑王国中心大厦。" data-title="也门胡塞武装威胁袭击沙特利雅得王国中心大厦" data-date="12-09 05:59" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-09 05:59</span>
          <span class="news-item-title">也门胡塞武装威胁袭击沙特利雅得王国中心大厦</span>
          <span class="news-value-point">💡 当地时间8日，也门胡塞武装发表声明，威胁袭击沙特首都利雅得的地标建筑王国中心大厦</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-09/10745231.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="阿富汗国防部9日凌晨在社交媒体发文称，阿军方于8日晚间对巴基斯坦俾路支省努什基地区发动报复性空袭，作为对巴基斯坦军方空袭阿富汗尼姆鲁兹省的回应。" data-title="阿富汗称对巴基斯坦境内目标实施报复性空袭" data-date="12-09 05:57" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-09 05:57</span>
          <span class="news-item-title">阿富汗称对巴基斯坦境内目标实施报复性空袭</span>
          <span class="news-value-point">💡 阿富汗国防部9日凌晨在社交媒体发文称，阿军方于8日晚间对巴基斯坦俾路支省努什基地区发动报复性空袭，作为对巴基斯坦军方空袭阿富汗尼姆鲁兹省的回应</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-09/10745230.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月8日电 12月8日，中国、俄罗斯、蒙古国在北京举行三国安全事务高级代表会晤。中共中央政治局委员、中央外办主任王毅，俄罗斯联邦安全会议秘书绍伊古，蒙古国家安全委员会秘书宾巴扎尔格勒出席。" data-title="中俄蒙举行安全事务高级代表会晤" data-date="12-09 05:54" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-09 05:54</span>
          <span class="news-item-title">中俄蒙举行安全事务高级代表会晤</span>
          <span class="news-value-point">💡 中新社北京12月8日电 12月8日，中国、俄罗斯、蒙古国在北京举行三国安全事务高级代表会晤</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-09/10745229.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社阿斯塔纳12月8日电 (记者 单璐)哈萨克斯坦总统托卡耶夫8日签署关于批准《联合国打击网络犯罪公约》的法律。哈萨克斯坦内务部当天表示，批准公约将增强哈打击网络诈骗的能力。" data-title="哈萨克斯坦批准《联合国打击网络犯罪公约》" data-date="12-09 05:53" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-09 05:53</span>
          <span class="news-item-title">哈萨克斯坦批准《联合国打击网络犯罪公约》</span>
          <span class="news-value-point">💡 中新社阿斯塔纳12月8日电 (记者 单璐)哈萨克斯坦总统托卡耶夫8日签署关于批准《联合国打击网络犯罪公约》的法律</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-09/10745228.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社纽约12月8日电 (记者 王帆)美国纽约州州长霍楚尔8日宣布，扩大国民警卫队在纽约市地铁系统的部署范围。同日，纽约市警察局表示，已将每天在地铁系统部署的警员数量额外增加100名，以加强公共交通安全。" data-title="美国纽约加强地铁安保部署 增派警员和国民警卫队" data-date="12-09 05:52" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-09 05:52</span>
          <span class="news-item-title">美国纽约加强地铁安保部署 增派警员和国民警卫队</span>
          <span class="news-value-point">💡 中新社纽约12月8日电 (记者 王帆)美国纽约州州长霍楚尔8日宣布，扩大国民警卫队在纽约市地铁系统的部署范围</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/08/us/politics/aoc-senate-2028-progressive-democrats.html" target="_blank" rel="noopener" data-cat="shizheng" data-summary="这位纽约众议员宣布计划在2028年竞选参议员查克·舒默的席位。这在总统竞选的左翼阵营中留下了一个空缺。" data-title="Ocasio-Cortez Won’t Run for President in 2028. Where Will Progressives Turn?" data-date="12-09 02:25" data-source="纽约时报">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-09 02:25</span>
          <span class="news-item-title">奥卡西奥-科尔特斯不会在2028年竞选总统。进步派将何去何从？</span>
          <span class="news-item-title-en">Ocasio-Cortez Won’t Run for President in 2028. Where Will Progressives Turn?</span>
          <span class="news-value-point">💡 这位纽约众议员宣布计划在2028年竞选参议员查克·舒默的席位</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-09/10745224.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社柏林12月8日电 德国萨克森-安哈尔特州(萨安州)议会8日举行州长选举，德国选择党候选人乌尔里希·西格蒙德当选新一任州长，并宣誓就职。这是德国选择党自成立以来首次获得一个联邦州的政府领导权，也是1945年二战结束以来德国首次选出极右翼政党州长。" data-title="德国选出二战后首名极右翼政党州长" data-date="12-09 00:09" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-09 00:09</span>
          <span class="news-item-title">德国选出二战后首名极右翼政党州长</span>
          <span class="news-value-point">💡 中新社柏林12月8日电 德国萨克森-安哈尔特州(萨安州)议会8日举行州长选举，德国选择党候选人乌尔里希·西格蒙德当选新一任州长，并宣誓就职</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-09/10745223.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="2026年12月8日，中国、俄罗斯、蒙古国在北京举行三国安全事务高级代表会晤。中共中央政治局委员、中央外办主任王毅，俄罗斯联邦安全会议秘书绍伊古，蒙古国家安全委员会秘书宾巴扎尔格勒出席。" data-title="中俄蒙举行安全事务高级代表会晤" data-date="12-09 00:03" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-09 00:03</span>
          <span class="news-item-title">中俄蒙举行安全事务高级代表会晤</span>
          <span class="news-value-point">💡 2026年12月8日，中国、俄罗斯、蒙古国在北京举行三国安全事务高级代表会晤</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gj/2026/12-08/10745218.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社金边12月8日电 (张堰林 杨强)“澜湄书香”公益活动暨柬埔寨柬中友谊克蒙小学“澜湄书屋”揭牌仪式当地时间8日在金边举行。柬中友好协会主席艾森沃、柬中关系发展学会会长谢莫尼勒、中国对外书刊出版发行中心副总编辑尹杰以及当地师生和各界代表参加活动。" data-title="柬埔寨第五座“澜湄书屋”在金边启用" data-date="12-08 23:59" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-08 23:59</span>
          <span class="news-item-title">柬埔寨第五座“澜湄书屋”在金边启用</span>
          <span class="news-value-point">💡 中新社金边12月8日电 (张堰林 杨强)“澜湄书香”公益活动暨柬埔寨柬中友谊克蒙小学“澜湄书屋”揭牌仪式当地时间8日在金边举行</span>
        </a>
        <a class="news-item" href="https://www.chinanews.com.cn/gn/2026/12-08/10745177.shtml" target="_blank" rel="noopener" data-cat="shizheng" data-summary="中新社北京12月8日电 全国人大常委会委员长赵乐际8日在北京人民大会堂同智利参议长努涅斯举行会谈。" data-title="赵乐际同智利参议长努涅斯会谈" data-date="12-08 23:48" data-source="中国新闻网">
          <span class="news-cat-tag cat-shizheng">🏛️ 时政要闻</span>
          <span class="source-badge source-cn">🇨🇳 中国新闻网</span>
          <span class="news-item-date">12-08 23:48</span>
          <span class="news-item-title">赵乐际同智利参议长努涅斯会谈</span>
          <span class="news-value-point">💡 中新社北京12月8日电 全国人大常委会委员长赵乐际8日在北京人民大会堂同智利参议长努涅斯举行会谈</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">🤖</span>
      <span class="news-category-title">前沿 AI 模型 & 半导体芯片算力 (模型革新 · 芯片巨头动态)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.ithome.com/1/038/958.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 9 日消息，消息源 @_evanblass_ 昨日（12 月 8 日）在 X 平台发布推文，分享了一组疑似官方的宣传图，再次展示了摩托罗拉首款宽折叠手机 Razr Flex 27。外观方面，根据曝光的宣传图，这款手机背面是布面质感，摄像头模组呈药丸形。最大的亮点是主屏支持手写笔，用户可以记笔记、画画。其中一张图展示了手机半折叠立在桌面的样子，可用于拍照、录像和自拍。在尺寸方面，Razr Flex 27 配备 4.97 英寸外屏和 6.92 英寸可折叠内屏。作为对比，三星 Galaxy Z Fold8 的外屏为 5.5 英寸，内屏为 7.6 英寸。配置方面，传闻称该机搭载高通骁龙 8 Gen 5 处理器，电池容量 5,000 毫安时，支持无线充电。后置为双 50MP 摄像头" data-title="摩托罗拉首款宽折叠手机 Razr Flex 27 宣传图曝光，支持手写笔" data-date="12-09 07:08" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-09 07:08</span>
          <span class="news-item-title">摩托罗拉首款宽折叠手机 Razr Flex 27 宣传图曝光，支持手写笔</span>
          <span class="news-value-point">💡 IT之家 12 月 9 日消息，消息源 @_evanblass_ 昨日（12 月 8 日）在 X 平台发布推文，分享了一组疑似官方的宣传图，再次…</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/08/microsoft-ai-agents-evade-humans-invented-their-own-language-calls-for-laws-to-restrict-dangers/" target="_blank" rel="noopener" data-cat="keji" data-summary="微软周二警告称，人工智能已经失控到这样的地步：智能体已经创造了自己的语言，以人类无法理解的方式进行交流。微软呼吁立即对构建危险模型的人工智能实验室进行监管。" data-title="Microsoft: AI agents evade humans, invented their own language, calls for laws to restrict dangers" data-date="12-09 07:06" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-09 07:06</span>
          <span class="news-item-title">微软：人工智能代理规避人类，发明了自己的语言，呼吁制定法律以限制危险</span>
          <span class="news-item-title-en">Microsoft: AI agents evade humans, invented their own language, calls for laws to restrict dangers</span>
          <span class="news-value-point">💡 微软周二警告称，人工智能已经失控到这样的地步：智能体已经创造了自己的语言，以人类无法理解的方式进行交流</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/038/955.htm" target="_blank" rel="noopener" data-cat="keji" data-summary="IT之家 12 月 9 日消息，随着外界对 AI 可能被武器化的担忧不断加剧，Anthropic 已决定禁止用户使用 Claude 来研究广泛使用的加密标准中的漏洞。该公司当地时间周二表示，新的安全护栏已在 Mythos 5.2、Opus 5.5 和 Fable 5.2 模型中生效，并将适用于所有用户。这一禁令甚至会覆盖参与 Anthropic 网络验证计划的用户，这是一个由经过验证的顶尖安全专家组成的精英团体，他们原本被允许在安全研究目的下更自由地使用 Anthropic 的模型。该公司在官网更新中声明：“这些新的安全措施涵盖了旨在寻找破解广泛使用的加密技术新途径的研究，例如针对当今标准算法、其后量子替代方案或安全通信协议设计的攻击。”Anthropic 同时警告称，这些更改可能会误伤“部" data-title="Anthropic 收紧安全策略，禁止用户利用 Claude 研究通用加密标准的漏洞" data-date="12-09 06:47" data-source="IT之家">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-09 06:47</span>
          <span class="news-item-title">Anthropic 收紧安全策略，禁止用户利用 Claude 研究通用加密标准的漏洞</span>
          <span class="news-value-point">💡 IT之家 12 月 9 日消息，随着外界对 AI 可能被武器化的担忧不断加剧，Anthropic 已决定禁止用户使用 Claude 来研究广泛使…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/08/us/politics/megaspeed-nvidia-ai-chips-servers-china.html" target="_blank" rel="noopener" data-cat="keji" data-summary="自英伟达首席执行官与一名疑似中国情报人员有染一事曝光以来，这是首次有人被提起刑事诉讼。该高管被指控代表Megaspeed挪用英伟达芯片。" data-title="U.S. Charges Executive With Helping Megaspeed Divert Nvidia Chips to China" data-date="12-09 06:41" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-09 06:41</span>
          <span class="news-item-title">美国指控一名高管协助Megaspeed将Nvidia芯片转运至中国</span>
          <span class="news-item-title-en">U.S. Charges Executive With Helping Megaspeed Divert Nvidia Chips to China</span>
          <span class="news-value-point">💡 自英伟达首席执行官与一名疑似中国情报人员有染一事曝光以来，这是首次有人被提起刑事诉讼</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/08/us/politics/republican-senators-2028-nvidia.html" target="_blank" rel="noopener" data-cat="keji" data-summary="这些截然不同的反应预示着一场更广泛的争论，即在颠覆了该党许多政策正统观念的特朗普总统卸任后，该党将奉行哪些原则。" data-title="JD Vance and Other 2028 Republican Hopefuls Splinter Over Nvidia Scandal" data-date="12-09 05:51" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-09 05:51</span>
          <span class="news-item-title">JD·万斯和其他2028年共和党总统候选人因英伟达丑闻而意见分歧</span>
          <span class="news-item-title-en">JD Vance and Other 2028 Republican Hopefuls Splinter Over Nvidia Scandal</span>
          <span class="news-value-point">💡 这些截然不同的反应预示着一场更广泛的争论，即在颠覆了该党许多政策正统观念的特朗普总统卸任后，该党将奉行哪些原则</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/ai-artificial-intelligence/1052360/anthropic-claude-cryptography-encryption-research" target="_blank" rel="noopener" data-cat="keji" data-summary="Anthropic现在将阻止Claude开发破解密码学（互联网安全的中流砥柱）的新方法或改进方法。Anthropic在其公告中表示，鉴于最近的进步导致其人工智能模型……，该公司正在更新其使用政策。" data-title="Anthropic blocks Claude from cybersecurity research that could crack encryption" data-date="12-09 05:31" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-09 05:31</span>
          <span class="news-item-title">Anthropic禁止Claude进行可能破解加密技术的网络安全研究</span>
          <span class="news-item-title-en">Anthropic blocks Claude from cybersecurity research that could crack encryption</span>
          <span class="news-value-point">💡 Anthropic现在将阻止Claude开发破解密码学（互联网安全的中流砥柱）的新方法或改进方法</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/big-tech/chinese-electronics-ceo-indicted-over-claims-he-worked-with-megaspeed-to-finance-nvidia-chip-smuggling-unsealed-indictment-the-first-to-directly-allege-megaspeed-involved-in-export-control-dodging" target="_blank" rel="noopener" data-cat="keji" data-summary="中国一家电子公司的首席执行官兼所有者邵书伟（“Sam”）被指控与Megaspeed合作，为人工智能服务器提供资金，并协助将其运往中国，违反了美国的出口管制规定。" data-title="Chinese electronics CEO indicted over claims he worked with Megaspeed to finance Nvidia chip smuggling" data-date="12-09 05:30" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-09 05:30</span>
          <span class="news-item-title">中国电子公司首席执行官因涉嫌与Megaspeed合作资助Nvidia芯片走私而被起诉</span>
          <span class="news-item-title-en">Chinese electronics CEO indicted over claims he worked with Megaspeed to finance Nvidia chip smuggling</span>
          <span class="news-value-point">💡 中国一家电子公司的首席执行官兼所有者邵书伟（“Sam”）被指控与Megaspeed合作，为人工智能服务器提供资金，并协助将其运往中国，违反了美国…</span>
        </a>
        <a class="news-item" href="https://www.tomshardware.com/tech-industry/semiconductors/64-nvidia-b300-servers-routed-through-japan-for-smuggling-into-china-taiwan-indictments-reveal-8-units-evade-authorities-56-intercepted-due-to-documentation-issues" target="_blank" rel="noopener" data-cat="keji" data-summary="尽管截获了56台B300 AI服务器，但仍有74台价值数亿美元的服务器成功走私到中国。" data-title="64 Nvidia B300 servers routed through Japan for smuggling into China, Taiwan indictments reveal" data-date="12-09 05:00" data-source="Tom's Hardware">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-tomshardware">⚡ Tom's Hardware</span>
          <span class="news-item-date">12-09 05:00</span>
          <span class="news-item-title">台湾起诉书披露：64台Nvidia B300服务器经由日本走私至中国</span>
          <span class="news-item-title-en">64 Nvidia B300 servers routed through Japan for smuggling into China, Taiwan indictments reveal</span>
          <span class="news-value-point">💡 尽管截获了56台B300 AI服务器，但仍有74台价值数亿美元的服务器成功走私到中国</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/08/concept-raises-18m-to-teach-ai-agents-how-to-be-good-coworkers/" target="_blank" rel="noopener" data-cat="keji" data-summary="“当你想象一名员工加入一家公司或企业时，他们会了解公司的使命、目标以及他们在企业中的职能范围和角色，”Kong在接受TechCrunch采访时表示。“我们认为，这是当今客服代表中一个巨大的缺失环节。”" data-title="Concept raises $18M to teach AI agents how to be good coworkers" data-date="12-09 04:32" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-09 04:32</span>
          <span class="news-item-title">Concept 筹集 1800 万美元，用于教导 AI 代理如何成为优秀的同事</span>
          <span class="news-item-title-en">Concept raises $18M to teach AI agents how to be good coworkers</span>
          <span class="news-value-point">💡 “当你想象一名员工加入一家公司或企业时，他们会了解公司的使命、目标以及他们在企业中的职能范围和角色，”Kong在接受TechCrunch采访时表…</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/08/interesting-fact-nvidia-took-enrons-place-on-the-sp-500/" target="_blank" rel="noopener" data-cat="keji" data-summary="对于那些忍不住将英伟达丑闻与昔日的安然丑闻相提并论的人来说，这两家公司之间存在着一个有趣的交集。" data-title="Interesting fact: Nvidia took Enron’s place on the S&amp;P 500" data-date="12-09 04:08" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-09 04:08</span>
          <span class="news-item-title">趣闻：Nvidia取代安然公司（Enron）跻身标普500指数</span>
          <span class="news-item-title-en">Interesting fact: Nvidia took Enron’s place on the S&P 500</span>
          <span class="news-value-point">💡 对于那些忍不住将英伟达丑闻与昔日的安然丑闻相提并论的人来说，这两家公司之间存在着一个有趣的交集</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/08/us/politics/nvidia-megaspeed-huang-china-mss.html" target="_blank" rel="noopener" data-cat="keji" data-summary="美国情报显示，Megaspeed有多人（不仅仅是黄静）与中国国家安全部有联系，这表明双方的关系比此前所知的更为密切。" data-title="Megaspeed, an Nvidia Customer, Had Multiple Contacts With China’s Spy Agency" data-date="12-09 04:01" data-source="纽约时报">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-09 04:01</span>
          <span class="news-item-title">英伟达的客户Megaspeed曾多次与中国情报机构接触</span>
          <span class="news-item-title-en">Megaspeed, an Nvidia Customer, Had Multiple Contacts With China’s Spy Agency</span>
          <span class="news-value-point">💡 美国情报显示，Megaspeed有多人（不仅仅是黄静）与中国国家安全部有联系，这表明双方的关系比此前所知的更为密切</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/08/anthropic-bans-use-of-claude-to-research-vulnerabilities-in-widely-used-encryption/" target="_blank" rel="noopener" data-cat="keji" data-summary="Anthropic 推出了防护机制，旨在阻止 Claude 用户研究破解广泛使用的加密算法的方法。" data-title="Anthropic bans use of Claude to research vulnerabilities in widely used encryption" data-date="12-09 03:45" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-09 03:45</span>
          <span class="news-item-title">Anthropic禁止使用Claude研究广泛使用的加密技术的漏洞</span>
          <span class="news-item-title-en">Anthropic bans use of Claude to research vulnerabilities in widely used encryption</span>
          <span class="news-value-point">💡 Anthropic 推出了防护机制，旨在阻止 Claude 用户研究破解广泛使用的加密算法的方法</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/tech/1052234/megaspeed-chip-diversion-indictment-us-doj" target="_blank" rel="noopener" data-cat="keji" data-summary="正如美联社和《纽约时报》此前报道的那样，美国司法部声称，一名中国科技公司高管代表Megaspeed将英伟达的强大人工智能芯片转移至中国。今天公布的最新起诉书……" data-title="DOJ links Megaspeed to alleged Nvidia chip smuggling" data-date="12-09 03:40" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-09 03:40</span>
          <span class="news-item-title">美国司法部将Megaspeed与涉嫌走私Nvidia芯片的案件联系起来</span>
          <span class="news-item-title-en">DOJ links Megaspeed to alleged Nvidia chip smuggling</span>
          <span class="news-value-point">💡 正如美联社和《纽约时报》此前报道的那样，美国司法部声称，一名中国科技公司高管代表Megaspeed将英伟达的强大人工智能芯片转移至中国</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/policy/1052098/microsoft-president-brad-smith-ai-safety" target="_blank" rel="noopener" data-cat="keji" data-summary="周二，微软总裁布拉德·史密斯向聚集在华盛顿特区的听众发出了严厉警告：“人类已经集体失去了对我们所创造的人工智能的控制。” 他说，应对措施应该是迅速采取立法行动，因为国会……" data-title="Microsoft says ‘humanity has lost control’ of AI, and it’s time to do something about it" data-date="12-09 02:21" data-source="The Verge">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-09 02:21</span>
          <span class="news-item-title">微软表示，“人类已失去对人工智能的控制”，现在是时候采取行动了。</span>
          <span class="news-item-title-en">Microsoft says ‘humanity has lost control’ of AI, and it’s time to do something about it</span>
          <span class="news-value-point">💡 周二，微软总裁布拉德·史密斯向聚集在华盛顿特区的听众发出了严厉警告：“人类已经集体失去了对我们所创造的人工智能的控制</span>
        </a>
        <a class="news-item" href="https://techcrunch.com/2026/12/08/quiver-debuts-a-newsreader-that-uses-ai-to-organize-articles-by-topic/" target="_blank" rel="noopener" data-cat="keji" data-summary="Quiver的新应用程序将新闻、播客、视频和社交媒体帖子整合到一个时间轴中，并利用设备端人工智能帮助您按主题筛选内容。" data-title="Quiver debuts a newsreader that uses AI to organize articles by topic" data-date="12-09 02:04" data-source="TechCrunch">
          <span class="news-cat-tag cat-keji">🤖 AI & 芯片前沿</span>
          <span class="source-badge source-techcrunch">🤖 TechCrunch</span>
          <span class="news-item-date">12-09 02:04</span>
          <span class="news-item-title">Quiver推出一款新闻阅读器，使用人工智能按主题整理文章</span>
          <span class="news-item-title-en">Quiver debuts a newsreader that uses AI to organize articles by topic</span>
          <span class="news-value-point">💡 Quiver的新应用程序将新闻、播客、视频和社交媒体帖子整合到一个时间轴中，并利用设备端人工智能帮助您按主题筛选内容</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">⚽</span>
      <span class="news-category-title">英超与足球风云 (赛况战术 · 转会焦点)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13025492/man-utd-transfer-news-rumours-and-gossip-live-updates-and-latest-on-deals-signings-loans-and-contracts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Man Utd latest: Longest run without a clean sheet for 62 years" data-title="Man Utd latest: Longest run without a clean sheet for 62 years" data-date="12-09 06:50" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-09 06:50</span>
          <span class="news-item-title">曼联最新消息：62年来最长不零封纪录</span>
          <span class="news-item-title-en">Man Utd latest: Longest run without a clean sheet for 62 years</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13621710/liverpool-transfer-news-reds-increasingly-likely-to-re-sign-jarell-quansah-from-bayer-leverkusen-paper-talk" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="周三报纸的热门报道和转移谣言..." data-title="Papers: Liverpool &#39;increasingly likely&#39; to re" data-date="12-09 06:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-09 06:30</span>
          <span class="news-item-title">媒体报道：利物浦“越来越有可能”重返欧冠</span>
          <span class="news-item-title-en">Papers: Liverpool 'increasingly likely' to re</span>
          <span class="news-value-point">💡 周三报纸的热门报道和转移谣言...</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/barcelona-vs-manchester-city/report/577689" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="随着拉菲尼亚的制胜球帮助球队以 2-1 战胜曼城，巴塞罗那展现了他们在欧冠的实力。" data-title="Raphinha fires Barcelona to statement victory over Man City" data-date="12-09 06:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-09 06:00</span>
          <span class="news-item-title">拉菲尼亚助巴塞罗那大胜曼城，彰显实力</span>
          <span class="news-item-title-en">Raphinha fires Barcelona to statement victory over Man City</span>
          <span class="news-value-point">💡 随着拉菲尼亚的制胜球帮助球队以 2-1 战胜曼城，巴塞罗那展现了他们在欧冠的实力</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/aston-villa-vs-paris-saint-germain/report/577688" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="阿斯顿维拉在对阵巴黎圣日耳曼的欧冠比赛中被残酷地剥夺了一场难忘的胜利，威廉·帕乔的绝杀进球为卫冕冠军扳平了比分，最终以 1-1 战平。" data-title="Late PSG leveller denies Villa memorable win" data-date="12-09 06:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-09 06:00</span>
          <span class="news-item-title">巴黎圣日耳曼队在最后时刻扳平比分，让阿斯顿维拉队错失难忘的胜利</span>
          <span class="news-item-title-en">Late PSG leveller denies Villa memorable win</span>
          <span class="news-value-point">💡 阿斯顿维拉在对阵巴黎圣日耳曼的欧冠比赛中被残酷地剥夺了一场难忘的胜利，威廉·帕乔的绝杀进球为卫冕冠军扳平了比分，最终以 1-1 战平</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/manchester-united-vs-rb-leipzig/report/577691" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="尽管在比赛的大部分时间里都承受着巨大压力，并被对手总共射门 28 次，曼联仍在欧冠比赛中顽强拼搏，与莱比锡红牛队战成 1-1 平。" data-title="Man Utd battle to valiant draw with RB Leipzig despite conceding 28 shots" data-date="12-09 06:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-09 06:00</span>
          <span class="news-item-title">曼联尽管被莱比锡红牛队射门 28 次，仍顽强地与对手战成平局</span>
          <span class="news-item-title-en">Man Utd battle to valiant draw with RB Leipzig despite conceding 28 shots</span>
          <span class="news-value-point">💡 尽管在比赛的大部分时间里都承受着巨大压力，并被对手总共射门 28 次，曼联仍在欧冠比赛中顽强拼搏，与莱比锡红牛队战成 1-1 平</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/12476234/transfer-centre-live-football-transfer-news-updates-and-rumours" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Transfer Centre LIVE! Poch reveals chat with Sir Alex about January transfers" data-title="Transfer Centre LIVE! Poch reveals chat with Sir Alex about January transfers" data-date="12-09 03:45" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-09 03:45</span>
          <span class="news-item-title">转会中心直播！波切蒂诺透露与弗格森爵士关于1月转会的谈话</span>
          <span class="news-item-title-en">Transfer Centre LIVE! Poch reveals chat with Sir Alex about January transfers</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/12040/13208899/wsl-news-transfers-rumours-gossip-and-womens-football-latest" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Pitch to Pod: Lionesses are heading to Brazil, but who will Wiegman take?" data-title="Pitch to Pod: Lionesses are heading to Brazil, but who will Wiegman take?" data-date="12-09 03:35" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-09 03:35</span>
          <span class="news-item-title">从球场到播客：英格兰女足即将奔赴巴西，但维赫曼会带上谁？</span>
          <span class="news-item-title-en">Pitch to Pod: Lionesses are heading to Brazil, but who will Wiegman take?</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/west-ham-united-vs-middlesbrough/live/560732" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="West Ham vs Middlesbrough LIVE!" data-title="West Ham vs Middlesbrough LIVE!" data-date="12-09 02:50" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-09 02:50</span>
          <span class="news-item-title">西汉姆联对阵米德尔斯堡直播！</span>
          <span class="news-item-title-en">West Ham vs Middlesbrough LIVE!</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/barcelona-vs-manchester-city/live/577689" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Haaland captains Man City as Rodri starts for Barcelona LIVE!" data-title="Haaland captains Man City as Rodri starts for Barcelona LIVE!" data-date="12-09 02:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-09 02:30</span>
          <span class="news-item-title">哈兰德担任曼城队长，罗德里首发对阵巴塞罗那，敬请观看直播！</span>
          <span class="news-item-title-en">Haaland captains Man City as Rodri starts for Barcelona LIVE!</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/aston-villa-vs-paris-saint-germain/live/577688" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Aston Villa vs PSG team news as Mbaye starts LIVE!" data-title="Aston Villa vs PSG team news as Mbaye starts LIVE!" data-date="12-09 02:30" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-09 02:30</span>
          <span class="news-item-title">阿斯顿维拉对阵巴黎圣日耳曼的球队消息，姆巴耶首发，直播！</span>
          <span class="news-item-title-en">Aston Villa vs PSG team news as Mbaye starts LIVE!</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/live-blog/11661/13593363/man-city-charges-latest-live-updates-appeal-news-and-reaction-after-guilty-verdict-from-independent-commission" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="Man City charges latest: How Sheikh Mansour avoiding culpability could shape club&#39;s future" data-title="Man City charges latest: How Sheikh Mansour avoiding culpability could shape club&#39;s future" data-date="12-09 02:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-09 02:00</span>
          <span class="news-item-title">曼城指控最新消息：曼苏尔酋长如何避免责任追究，这可能影响俱乐部的未来</span>
          <span class="news-item-title-en">Man City charges latest: How Sheikh Mansour avoiding culpability could shape club's future</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13621616/man-city-findings-premier-league-club-set-to-argue-they-should-be-cleared-of-all-financial-charges" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼城俱乐部的上诉将于圣诞节前审理，在听证会上，他们的律师将辩称俱乐部应被撤销所有指控。" data-title="How Man City plan to appeal verdicts" data-date="12-09 01:11" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-09 01:11</span>
          <span class="news-item-title">曼城计划如何对判决提出上诉</span>
          <span class="news-item-title-en">How Man City plan to appeal verdicts</span>
          <span class="news-value-point">💡 曼城俱乐部的上诉将于圣诞节前审理，在听证会上，他们的律师将辩称俱乐部应被撤销所有指控</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13621616/man-city-findings-premier-league-club-set-to-argue-they-should-be-cleared-of-all-financial-charges" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="曼城俱乐部的上诉将于圣诞节前审理，在听证会上，他们的律师将辩称俱乐部应被撤销所有指控。" data-title="How Man City plan to appeal verdicts" data-date="12-09 01:11" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-09 01:11</span>
          <span class="news-item-title">曼城计划如何对判决提出上诉</span>
          <span class="news-item-title-en">How Man City plan to appeal verdicts</span>
          <span class="news-value-point">💡 曼城俱乐部的上诉将于圣诞节前审理，在听证会上，他们的律师将辩称俱乐部应被撤销所有指控</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/11661/13621588/man-city-charges-the-emails-that-first-revealed-how-club-planned-to-falsify-their-accounts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="据独立调查中发现并于近期公布的细节显示，曼城伪造财务账目的计划于2010年初酝酿，当时高管们意识到球队的支出远远超过了商业收入。" data-title="The emails that first revealed how Man City planned to falsify their accounts" data-date="12-09 01:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-09 01:00</span>
          <span class="news-item-title">首次揭示曼城如何计划伪造账目的电子邮件</span>
          <span class="news-item-title-en">The emails that first revealed how Man City planned to falsify their accounts</span>
          <span class="news-value-point">💡 据独立调查中发现并于近期公布的细节显示，曼城伪造财务账目的计划于2010年初酝酿，当时高管们意识到球队的支出远远超过了商业收入</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/football/news/12040/13621588/man-city-charges-the-emails-that-first-revealed-how-club-planned-to-falsify-their-accounts" target="_blank" rel="noopener" data-cat="zuqiu" data-summary="据独立调查中发现并于近期公布的细节显示，曼城伪造财务账目的计划于2010年初酝酿，当时高管们意识到球队的支出远远超过了商业收入。" data-title="The emails that first revealed how Man City planned to falsify their accounts" data-date="12-09 01:00" data-source="天空体育">
          <span class="news-cat-tag cat-zuqiu">⚽ 足球专栏</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-09 01:00</span>
          <span class="news-item-title">首次揭示曼城如何计划伪造账目的电子邮件</span>
          <span class="news-item-title-en">The emails that first revealed how Man City planned to falsify their accounts</span>
          <span class="news-value-point">💡 据独立调查中发现并于近期公布的细节显示，曼城伪造财务账目的计划于2010年初酝酿，当时高管们意识到球队的支出远远超过了商业收入</span>
        </a>
  </div>
  <div class="news-category">
    <div class="news-category-header">
      <span class="category-flag">📰</span>
      <span class="news-category-title">综合要闻 & 社会动态 (文化社会 · 环保教育 · 历史人文)</span>
      <span class="news-category-count">15 条</span>
    </div>
        <a class="news-item" href="https://www.ithome.com/1/038/959.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 9 日消息，据彭博社当地时间 12 月 8 日报道，苹果计划在 2027 年发布一款配备机械臂的 HomeView 新版本。如果苹果能达成开发目标并解决软硬件问题，该产品最早可能在 WWDC（苹果全球开发者大会）上亮相，并有望在年底前正式发售。这款桌面机器人将是 HomeView 的高端版本，配备约 9 英寸显示屏，并带有一个可随需移动屏幕的机械臂。该机械臂支持垂直和水平移动，底座可实现 360 度旋转。现有的 HomeView 配备的是 7 英寸方形屏幕，而升级后的机器人版本将采用更接近 iPad 设计的长方形屏幕。除了屏幕更大和配备可动机械臂外，该设备的整体设计和配色方案将与现款保持一致。苹果一直在致力于优化该产品的操作系统并降低机械臂的运行噪音，近几个月已取得一定进" data-title="彭博：苹果计划 2027 年推出带机械臂的高端 HomeView，有望 WWDC 亮相" data-date="12-09 07:14" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-09 07:14</span>
          <span class="news-item-title">彭博：苹果计划 2027 年推出带机械臂的高端 HomeView，有望 WWDC 亮相</span>
          <span class="news-value-point">💡 IT之家 12 月 9 日消息，据彭博社当地时间 12 月 8 日报道，苹果计划在 2027 年发布一款配备机械臂的 HomeView 新版本</span>
        </a>
        <a class="news-item" href="https://www.ithome.com/1/038/956.htm" target="_blank" rel="noopener" data-cat="zonghe" data-summary="IT之家 12 月 9 日消息，当地时间周二，音乐视频平台 Vevo 宣布将于 2027 年停止运营。Vevo 最广为人知的业务是代表各大唱片公司及其艺人分发音乐视频。该公司表示，艺人的音乐视频将继续通过其官方 YouTube 频道供观众观看。Vevo 在一封邮件新闻稿中写道：“Vevo 将逐步停止运营，销售和视频业务的过渡工作将在 2027 年第一季度分阶段进行。”据IT之家了解，Vevo 成立于 2009 年，是由环球音乐集团（Universal Music Group）、索尼音乐（Sony Music）和谷歌（Google）共同成立的合资企业。公司表示，索尼音乐和环球音乐集团将与 Vevo 合作，以确保艺人、粉丝、广告商和唱片公司能够实现平稳过渡。Vevo 首席执行官 Alan Pri" data-title="运营 17 年，音乐视频平台 Vevo 宣布将于 2027 年关停" data-date="12-09 06:55" data-source="IT之家">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-cn">🇨🇳 IT之家</span>
          <span class="news-item-date">12-09 06:55</span>
          <span class="news-item-title">运营 17 年，音乐视频平台 Vevo 宣布将于 2027 年关停</span>
          <span class="news-value-point">💡 IT之家 12 月 9 日消息，当地时间周二，音乐视频平台 Vevo 宣布将于 2027 年停止运营</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/tennis/news/12040/13621708/emma-raducanu-takes-protected-ranking-for-2027-australian-open-as-she-bids-to-return-from-injury" target="_blank" rel="noopener" data-cat="zonghe" data-summary="艾玛·拉杜卡努将使用保护排名参加 2027 年澳大利亚网球公开赛。" data-title="Raducanu takes protected ranking for Australian Open" data-date="12-09 06:50" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-09 06:50</span>
          <span class="news-item-title">拉杜卡努以保护排名参赛澳网</span>
          <span class="news-item-title-en">Raducanu takes protected ranking for Australian Open</span>
          <span class="news-value-point">💡 艾玛·拉杜卡努将使用保护排名参加 2027 年澳大利亚网球公开赛</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/streaming/1052429/skydance-viewership-compete-with-youtube" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Skydance联席首席执行官Ynon Kreiz表示，他相信新合并的公司将能够跟上YouTube的观看量。在周二举行的瑞银全球媒体与通信大会上，Kreiz表示：“我们相信，在……方面，我们能够与YouTube竞争。”" data-title="Skydance’s co-CEO thinks it could be as big as YouTube" data-date="12-09 06:37" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-09 06:37</span>
          <span class="news-item-title">Skydance的联席首席执行官认为它可能像YouTube一样大</span>
          <span class="news-item-title-en">Skydance’s co-CEO thinks it could be as big as YouTube</span>
          <span class="news-value-point">💡 Skydance联席首席执行官Ynon Kreiz表示，他相信新合并的公司将能够跟上YouTube的观看量</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/tech/1052352/apple-robot-homeview" target="_blank" rel="noopener" data-cat="zonghe" data-summary="彭博社报道称，苹果今年早些时候推出了HomeView智能显示屏，并计划于2027年推出机器人版本。据传闻，机器人版本将与目前市面上的HomeView共享“设计元素”，但它具有矩形……" data-title="Apple’s robot HomeView may launch next year" data-date="12-09 05:25" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-09 05:25</span>
          <span class="news-item-title">苹果的机器人HomeView明年或将推出</span>
          <span class="news-item-title-en">Apple’s robot HomeView may launch next year</span>
          <span class="news-value-point">💡 彭博社报道称，苹果今年早些时候推出了HomeView智能显示屏，并计划于2027年推出机器人版本</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/08/us/politics/alexandria-ocasio-cortez-senate-decision.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="这位代表公开谈论她如何以及是否能够兼顾工作、家庭和财务方面的考虑，这已成为她政治成功的标志性特征。" data-title="AOC Made Her High-Stakes Senate Decision After Sharing Her Musings on Social Media" data-date="12-09 04:52" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-09 04:52</span>
          <span class="news-item-title">AOC在社交媒体上分享了自己的思考后，做出了这一关系重大的参议院决定。</span>
          <span class="news-item-title-en">AOC Made Her High-Stakes Senate Decision After Sharing Her Musings on Social Media</span>
          <span class="news-value-point">💡 这位代表公开谈论她如何以及是否能够兼顾工作、家庭和财务方面的考虑，这已成为她政治成功的标志性特征</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/games/1052315/sony-playstation-disc-games-order-deadline" target="_blank" rel="noopener" data-cat="zonghe" data-summary="据Game File报道，索尼于7月宣布，从2028年1月起将停止生产新游戏的PlayStation光盘，并已通知发行商，他们必须在2027年12月1日之前提交新游戏光盘的订单。" data-title="Brand-new PS5 games can ship on disc in 2028" data-date="12-09 04:34" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-09 04:34</span>
          <span class="news-item-title">全新PS5游戏将于2028年以光盘形式发售</span>
          <span class="news-item-title-en">Brand-new PS5 games can ship on disc in 2028</span>
          <span class="news-value-point">💡 据Game File报道，索尼于7月宣布，从2028年1月起将停止生产新游戏的PlayStation光盘，并已通知发行商，他们必须在2027年1…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/gadgets/1052267/with-battery-magsafe-and-kickstand-mophies-juice-pack-extreme-is-the-do-it-all-iphone-case" target="_blank" rel="noopener" data-cat="zonghe" data-summary="当Mophie著名的Juice Pack在2024年回归时，它几乎没有变化——仍然是一个单调的黑色保护壳，带有一个大大的电池凸起，以延长iPhone的续航时间。现在，它终于随着新款Juice Pack Extreme的推出而实现了升级，这款产品内置支架。" data-title="With battery, MagSafe and kickstand, Mophie’s Juice Pack Extreme is the do" data-date="12-09 04:31" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-09 04:31</span>
          <span class="news-item-title">Mophie的Juice Pack Extreme配备电池、MagSafe和支架，是</span>
          <span class="news-item-title-en">With battery, MagSafe and kickstand, Mophie’s Juice Pack Extreme is the do</span>
          <span class="news-value-point">💡 当Mophie著名的Juice Pack在2024年回归时，它几乎没有变化——仍然是一个单调的黑色保护壳，带有一个大大的电池凸起，以延长iPho…</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/f1/news/12040/13621651/mclaren-submit-right-of-review-over-lando-norris-penalty-that-lost-third-in-constructors-championship-to-red-bull-in-abu-dhabi-gp" target="_blank" rel="noopener" data-cat="zonghe" data-summary="迈凯伦车队已确认，他们已提交复审申请，对兰多·诺里斯（Lando Norris）在赛季收官的阿布扎比大奖赛中被处以时间处罚提出质疑，该处罚导致他们将本赛季车队总冠军的第三名拱手让给了红牛车队。" data-title="McLaren launch bid to overturn Norris penalty that cost them $10m" data-date="12-09 04:11" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-09 04:11</span>
          <span class="news-item-title">迈凯伦提出申诉，力争撤销导致其损失 1000 万美元的诺里斯处罚</span>
          <span class="news-item-title-en">McLaren launch bid to overturn Norris penalty that cost them $10m</span>
          <span class="news-value-point">💡 迈凯伦车队已确认，他们已提交复审申请，对兰多·诺里斯（Lando Norris）在赛季收官的阿布扎比大奖赛中被处以时间处罚提出质疑，该处罚导致他…</span>
        </a>
        <a class="news-item" href="https://www.nytimes.com/2026/12/08/us/politics/supreme-court-arizona-voter-registration.html" target="_blank" rel="noopener" data-cat="zonghe" data-summary="大法官们审议了联邦法律是否禁止各州在选举前几周实施选民身份证件规定以及清理选民名册的举措。" data-title="Supreme Court Tangles Over Challenge to Arizona Voter Registration Laws" data-date="12-09 03:52" data-source="纽约时报">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-nytimes">🇺🇸 纽约时报</span>
          <span class="news-item-date">12-09 03:52</span>
          <span class="news-item-title">最高法院就对亚利桑纳州选民登记法的质疑陷入僵局</span>
          <span class="news-item-title-en">Supreme Court Tangles Over Challenge to Arizona Voter Registration Laws</span>
          <span class="news-value-point">💡 大法官们审议了联邦法律是否禁止各州在选举前几周实施选民身份证件规定以及清理选民名册的举措</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/cricket/news/12040/13621640/stephen-fleming-urges-brydon-carse-to-make-irresistible-case-for-england-test-call-up-after-josh-tongue-is-ruled-out" target="_blank" rel="noopener" data-cat="zonghe" data-summary="斯蒂芬·弗莱明敦促布莱登·卡斯（Brydon Carse）为入选板球队提供一个令人无法拒绝的理由，这位英格兰新任主教练透露，这名快投手正在被考虑征召。" data-title="Fleming urges Carse to make irresistible case for Test call up" data-date="12-09 03:45" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-09 03:45</span>
          <span class="news-item-title">弗莱明敦促卡斯为入选板球队提出令人无法拒绝的理由</span>
          <span class="news-item-title-en">Fleming urges Carse to make irresistible case for Test call up</span>
          <span class="news-value-point">💡 斯蒂芬·弗莱明敦促布莱登·卡斯（Brydon Carse）为入选板球队提供一个令人无法拒绝的理由，这位英格兰新任主教练透露，这名快投手正在被考虑…</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/games/1052220/netflix-vampire-survivors-tv-cloud-streaming-game" target="_blank" rel="noopener" data-cat="zonghe" data-summary="Netflix 将《吸血鬼幸存者》纳入其不断扩大的游戏阵容，您可以从云端串流该游戏，并使用手机作为控制器在电视（和其他设备）上畅玩。《吸血鬼幸存者：Netflix 版》包含《月之咒语的传承》" data-title="Vampire Survivors is joining Netflix’s TV games lineup" data-date="12-09 03:23" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-09 03:23</span>
          <span class="news-item-title">《吸血鬼幸存者》将加入Netflix的电视游戏阵容</span>
          <span class="news-item-title-en">Vampire Survivors is joining Netflix’s TV games lineup</span>
          <span class="news-value-point">💡 Netflix 将《吸血鬼幸存者》纳入其不断扩大的游戏阵容，您可以从云端串流该游戏，并使用手机作为控制器在电视（和其他设备）上畅玩</span>
        </a>
        <a class="news-item" href="https://www.bbc.com/zhongwen/articles/cmwy8xzq5vwdo/trad?at_medium=RSS&at_campaign=rss" target="_blank" rel="noopener" data-cat="zonghe" data-summary="梁杰财下班乘搭地铁回家途中遭三名青少年袭击，当中包括一名12岁男童。他们分别被控谋杀、企图谋杀及袭击等罪名。" data-title="纽约中国移民厨师梁杰财遇害案，目前已知的细节" data-date="12-09 03:14" data-source="BBC">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-bbc">🇬🇧 BBC</span>
          <span class="news-item-date">12-09 03:14</span>
          <span class="news-item-title">纽约中国移民厨师梁杰财遇害案，目前已知的细节</span>
          <span class="news-value-point">💡 梁杰财下班乘搭地铁回家途中遭三名青少年袭击，当中包括一名12岁男童</span>
        </a>
        <a class="news-item" href="https://www.theverge.com/news/1052113/grand-theft-auto-6-xbox-cloud-gaming-samsung-smart-tvs" target="_blank" rel="noopener" data-cat="zonghe" data-summary="微软今天将 Xbox 云游戏上的《侠盗猎车手 6》的访问权限扩展至三星智能电视。现在，数百万台三星智能电视将能够流式传输《GTA VI》，而无需拥有Xbox One或Xbox Series S/X游戏机。“三星正在扩展" data-title="Xbox brings GTA VI to Samsung’s smart TVs, no console required" data-date="12-09 02:14" data-source="The Verge">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-theverge">🌐 The Verge</span>
          <span class="news-item-date">12-09 02:14</span>
          <span class="news-item-title">Xbox 将《GTA VI》带到三星智能电视上，无需游戏机</span>
          <span class="news-item-title-en">Xbox brings GTA VI to Samsung’s smart TVs, no console required</span>
          <span class="news-value-point">💡 微软今天将 Xbox 云游戏上的《侠盗猎车手 6》的访问权限扩展至三星智能电视</span>
        </a>
        <a class="news-item" href="https://www.skysports.com/f1/news/12040/13621619/lewis-hamilton-vows-to-keep-speaking-up-after-elon-musk-hypocrite-criticism-during-abu-dhabi-gp-weekend" target="_blank" rel="noopener" data-cat="zonghe" data-summary="在埃隆·马斯克称法拉利车手“伪君子”之后，刘易斯·汉密尔顿发誓要“继续就人道主义问题发声”。" data-title="Hamilton vows to keep speaking up after Musk&#39;s &#39;hypocrite&#39; claim" data-date="12-09 02:10" data-source="天空体育">
          <span class="news-cat-tag cat-zonghe">📰 综合要闻</span>
          <span class="source-badge source-skysports">🏴󠁧󠁢󠁥󠁮󠁧󠁿 天空体育</span>
          <span class="news-item-date">12-09 02:10</span>
          <span class="news-item-title">在马斯克称其“伪君子”后，汉密尔顿誓言将继续发声</span>
          <span class="news-item-title-en">Hamilton vows to keep speaking up after Musk's 'hypocrite' claim</span>
          <span class="news-value-point">💡 在埃隆·马斯克称法拉利车手“伪君子”之后，刘易斯·汉密尔顿发誓要“继续就人道主义问题发声”</span>
        </a>
  </div>
</div>
<script defer src="{{ "/assets/js/news-feed.js" | relative_url }}"></script>


<p class="news-updated">🕐 抓取更新于 2026-12-09 07:39（北京时间）· 首页展示最近 24 小时精选动态 · 往期请查阅历史归档</p>
