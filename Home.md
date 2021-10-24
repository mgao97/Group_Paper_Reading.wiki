Group-Paper-Reading-List
记录小组文献阅读notes（具体格式不作要求，需要包括组内分享时间、文献信息和notes）

【第一周----2021.10.6 高敏】

* Chang, Serina, et al. "Mobility network models of COVID-19 explain inequities and inform reopening." Nature 589.7840 (2021): 82-87.

    这篇文献来自美国斯坦福大学和西北大学等学术机构的研究员组成的团队，主要利用手机通信数据构建了一个近亿人的人类移动网络，揭示了需要优先限流防疫的区域场所，以及怎样通过精准限流达到防疫效果与社会公平的平衡。通过这些数据，作者证实了少量“超级传播者”的威力。由于超级传播者的存在，餐厅、咖啡馆等人员长期停留的密闭性场所存在较大的疫情传播风险。限制这些场合的最大容量，比统一降低社会流动性更有效（如：把场所的容纳人数限制在最高值的20%，能减少80%的新增感染）。（二八法则普遍存在）研究模型表明，降低人群流动性的重要程度甚至不亚于是否及时开启限流措施。（限流幅度比限流时机更重要）该研究还发现，低收入群体的感染风险确实比高收入群体更高。他们光顾的餐馆、杂货店往往人员密度更大，这些都会增加其患病风险。因此这项研究也有助于我们在制定防疫措施的时候考虑到社会公平，能针对不同人群的特点给出更有针对性的防疫策略。（防疫措施与社会公平）其中，数据是由SafeGraph公司提供的一份人群从居住社区（census block groups，CBGs）到兴趣点（ points of interes，POIs，如便利店、餐馆等常去地点）的移动网络。其中也包含了人们的停留时间和空间的大小。再结合上卫生防疫系统每日报告的感染病例，研究者就可以确定不同城市的新冠病毒传播率。在构建移动网络过程中，两个需要学习的地方是：iterative proportional fitting（IPF）方法和Suspected-Exposed-Infected-Removed（SEIR）模型。其中，前者用于估计从每个CBG（居住区）到POI的访问人数，后者用于模拟在每个CBG和POI内部的传播和两者之间的传播情况。此外，这篇文献在分析部分的工作量很大，这也是文章一大优势。

【第二周----2021.10.16 李睿琛】

* Yu, Honglin, Lexing Xie, and Scott Sanner. "The lifecyle of a youtube video: Phases, content and popularity." Ninth international AAAI conference on web and social media. 2015.

    通过爬取推特并提取其中视频链接，过滤在两年内少于500播放量的视频后得到共计172841个视频。论文提出用“phase”描述视频生命周期中流行度的突发变化趋势，并提出使用幂律分布公式拟合解决“phase-finding”问题。基于找到的phase，论文根据视频的种类和流行度进行phase数量、phase类别的统计分析，得出诸如“热门视频往往有更长的增长阶段”等结论，符合预期。最后，论文根据视频phase的特征，将所有视频分为8个类别，分别用线性回归进行拟合，拟合性能优于baseline（基于所有视频的线性回归模型）。
    本文除了数据集的提取方法值得关注，“phase-finding”问题的解决方案也很关键（详见文章末尾），phase定位的质量为后续研究的准确性提供了很好支持。

【第三周----2021.10.23 崔晨昊】

* Soroush Vosoughi,Deb Roy,Sinan Aral. "The spread of true and false news online" Science 359, 1146–1151 (2018) 9 March 2018

爬取了推特中126000个cascades(独立的传播分支)，并进行Depth/Size/Max-width/Structural-Virality四个指标的比较以及针对消息新奇性在内容唯一度、回帖情感倾向统计等方面做了研究，得出如下结论：
- 虚假消息(尤其是政治相关的虚假消息)的传播更广泛更具有渗透性

- 网络结构(关注与被关注)与个人偏好并没有促进虚假消息的传播。消息的新奇性(novelty)起很大影响

- 人类的行为比机器人更多促成真假消息传递的差异。
