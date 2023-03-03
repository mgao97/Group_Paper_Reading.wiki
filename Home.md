Group-Paper-Reading-List
记录小组文献阅读notes（具体格式不作要求，需要包括组内分享时间、文献信息和notes）

【第一周----2021.10.06 高敏】

* Chang, Serina, et al. "Mobility network models of COVID-19 explain inequities and inform reopening." Nature 589.7840 (2021): 82-87.

    这篇文献来自美国斯坦福大学和西北大学等学术机构的研究员组成的团队，主要利用手机通信数据构建了一个近亿人的人类移动网络，揭示了需要优先限流防疫的区域场所，以及怎样通过精准限流达到防疫效果与社会公平的平衡。
- 通过这些数据，作者证实了少量“超级传播者”的威力。由于超级传播者的存在，餐厅、咖啡馆等人员长期停留的密闭性场所存在较大的疫情传播风险。限制这些场合的最大容量，比统一降低社会流动性更有效（如：把场所的容纳人数限制在最高值的20%，能减少80%的新增感染）。（二八法则普遍存在）

- 研究模型表明，降低人群流动性的重要程度甚至不亚于是否及时开启限流措施。（限流幅度比限流时机更重要）

- 该研究还发现，低收入群体的感染风险确实比高收入群体更高。他们光顾的餐馆、杂货店往往人员密度更大，这些都会增加其患病风险。因此这项研究也有助于我们在制定防疫措施的时候考虑到社会公平，能针对不同人群的特点给出更有针对性的防疫策略。（防疫措施与社会公平）其中，数据是由SafeGraph公司提供的一份人群从居住社区（census block groups，CBGs）到兴趣点（ points of interes，POIs，如便利店、餐馆等常去地点）的移动网络。其中也包含了人们的停留时间和空间的大小。再结合上卫生防疫系统每日报告的感染病例，研究者就可以确定不同城市的新冠病毒传播率。

- 在构建移动网络过程中，两个需要学习的地方是：iterative proportional fitting（IPF）方法和Suspected-Exposed-Infected-Removed（SEIR）模型。其中，前者用于估计从每个CBG（居住区）到POI的访问人数，后者用于模拟在每个CBG和POI内部的传播和两者之间的传播情况。此外，这篇文献在分析部分的工作量很大，这也是文章一大优势。

【第二周----2021.10.16 李睿琛】

* Yu, Honglin, Lexing Xie, and Scott Sanner. "The lifecyle of a youtube video: Phases, content and popularity." Ninth international AAAI conference on web and social media. 2015.

    通过爬取推特并提取其中视频链接，过滤在两年内少于500播放量的视频后得到共计172841个视频。论文提出用“phase”描述视频生命周期中流行度的突发变化趋势，并提出使用幂律分布公式拟合解决“phase-finding”问题。基于找到的phase，论文根据视频的种类和流行度进行phase数量、phase类别的统计分析，得出诸如“热门视频往往有更长的增长阶段”等结论，符合预期。最后，论文根据视频phase的特征，将所有视频分为8个类别，分别用线性回归进行拟合，拟合性能优于baseline（基于所有视频的线性回归模型）。
    本文除了数据集的提取方法值得关注，“phase-finding”问题的解决方案也很关键（详见文章末尾），phase定位的质量为后续研究的准确性提供了很好支持。

【第三周----2021.10.23 崔晨昊】

* Soroush Vosoughi,Deb Roy,Sinan Aral. "The spread of true and false news online" Science 359, 1146–1151 (2018) 9 March 2018.

爬取了推特中126000个cascades(独立的传播分支)，并进行Depth/Size/Max-width/Structural-Virality四个指标的比较以及针对消息新奇性在内容唯一度、回帖情感倾向统计等方面做了研究，得出如下结论：
- 虚假消息(尤其是政治相关的虚假消息)的传播更广泛更具有渗透性

- 网络结构(关注与被关注)与个人偏好并没有促进虚假消息的传播。消息的新奇性(novelty)起很大影响

- 人类的行为比机器人更多促成真假消息传递的差异。

【第四周----2021.11.1 黄妮朵】
* Antonio Lima, Luca Rossi, Mirco Musolesi. "Coding Together at Large Scale: GitHub as a Collaborative Social Network."

这篇文献关注GitHub这一以聚焦于在线合作与大规模代码托管的特殊在线社交网络，从GitHub Archive的数据出发，从不同角度分析了GitHub上的用户行为特征。据文献的内容，是第一篇对GitHub做大规模数据分析的文献。
- 绘制了用户关注关系图、用户代码仓合作关系图、关注事件关系图与拉取事件生成树。在所绘制的图中，二八定律普遍适用。
- 关注激发用户在网站上行为活跃度的隐性激励因素。关注者数量与合作代码仓数量对用户的活跃有一定的激励作用。
- 关注GH网站上活跃用户群的地理分布特征

值得注意的是，该文献的数据集来自GHArchive，其中是GH网站上所有event的完整记录，由此，计入数据集中的user与repo均是在考虑时间范围内曾有过活动记录的或对网站上其他用户的行为产生影响的，如此，可以自然而然忽略考虑时间范围内的“沉寂数据”。


【第五周----2021.11.06 高敏】
* Cunha T, Jurgens D, Tan C, et al. Are all successful communities alike? Characterizing and predicting the success of online communities[C]//The World Wide Web Conference. 2019: 318-328.

这篇文献主要针对在线社团给出了刻画和预测。现有的度量成功的指标大多依赖于该社团中的成员数目，而这个指标并不能很好刻画一个社团成功与否。基于此，作者首先针对社团成功的度量给出四个度量指标（成员数的增长、成员的保留、社团的最长生存期和社团内部的活动量，即posts和comments数量），然后作者对这几个指标做了相关性分析，发现这四者的相关性并不高，也进一步验证了这四个度量都是有效度量。为了评估一个社团的成功与否，有了度量指标后，无疑需要捕获些feature。作者分别从六个方面（社团内活动量和速度、社团内活动分布、社团内用户组成、post和comment的语言方式、社交网络和父社团树关系）提取许多特征，随后采用简单的逻辑回归分类器进行预测，取得较好的预测效果。

- 这篇文献可以学习的地方是对众多指标的刻画，这离不开对于问题的深入理解。此外，作者考虑的feature可以说比较全面

- 学习这篇文献可以联想到刻画预测个人、团体、paper等的成功，当然，具体问题需要结合具体场景给出较为细致的刻画，方可称为是一篇好的paper

【第六周----2021.11.13 李睿琛】
* Srijan Kumar, Xikun Zhang, Jure Leskovec. Predicting Dynamic Embedding Trajectory inTemporal Interaction Networks

这篇文献提出了通过用户与物品之间的交互行为来学习他们的动态嵌入的算法JODIE。算法由三个部分组成，分别是更新部分、推断部分和预测部分。
- 更新部分通过两个RNN模型分别对用户与物品的嵌入进行更新
- 推测部分使用线性层结合节点当前时间的嵌入来对未来某个时刻节点的嵌入进行推测
- 预测部分即对未来发生的交互行为进行预测

此外，还提出了新训练方法t-batch，该方法具有通用性，可以有效提高算法训练的效率。该模型JODIE在"未来交互行为预测"以及"用户状态变化预测"任务上都取得最好性能.

【第七周----2021.11.20 崔晨昊】

- Kevin Roitero, et al. "Can The Crowd Identify Misinformation Objectively? The Effects of Judgment Scale and Assessor’s Background"

该论文主要研究采用众包方式进行信息的真伪标注是否客观有效，以及对影响大众给出标注的因素做了分析。论文采用问卷进行调查，问卷包含背景调查、认知检测、信息标注、质量检测几个部分。最后得出如下结论：

- 把大众标注的结果聚类为3或者2类，能得到比较好的结果，跟专家评审的评分分布趋同。
- 大众标注的结果跟专家评审的结果一致性较好，但内部的结果一致性不高
- 大众倾向于搜索引擎返回的前几个链接，基本为可靠的信息来源
- 标注者的政治背景和年龄对其辨别信息到能力有一定的影响。

【第八周----2021.11.29 黄妮朵】

- Meeyoung Cha, Haewoon Kwak, Pablo Rodriguez, Yong-Yeol Ahn, and Sue Moon. 2007. I tube, you tube, everybody tubes: analyzing the world's largest user generated content video system.

该论文以世界上最大的UGC VoD网站Youtube入手，着眼于对比UGC模式下的VoD系统相对于传统的VoD系统的升级之处，重点展开了对于UGC模式下流行度统计特征与其演变规律的分析，同时对UGC VoD系统的发展方向做出了展望（P2P），并指出UGC模式自身的优势同时也是缺陷（用户自由度的提高必然会导致监管力度的相对不足）可能造成的对系统发展的阻力，强调UGC管理者需要重视内容二次上传与版权侵犯问题。
在对UGC模式下内容流行度的分析中，该论文就以下角度展开：
* 研究popularity分布模型的拟合，基于视频播放量关于视频popularity ranking的分布进行展开，使用不同的模型进行拟合。popularity分布模型服从一种截尾的幂律分布
* 研究popularity的时间演变，关注不同age的视频收获的request的多少、聚焦在不同的时间跨度下top20的视频age、关注短期的视频views、request和流行度的变化

【第九周----2021.12.04 李睿琛】

- Chang Zhou, Jinze Bai, Junshuai Song, Xiaofei Liu, Zhengchao Zhao, Xiusi Chen, Jun Gao. ATRank: An Attention-Based User Behavior Modeling Framework for Recommendation

这是阿里巴巴和北大联合发表的一篇论文，在电商环境中，用户会存在多种行为：浏览、购买、收藏商品，领取、使用优惠券，搜索关键词等等。由于attention具有抓取序列间的内在关系的能力，因此利用attention来对用户不同的行为进行建模，致力于更全面的融合用户的不同行为。本文针对异构的行为，提出的是一个通用框架，下游任务可以根据业务场景自行设计。文章主要贡献在于：

* 融合多种异构行为数据：project variable_x0002_length heterogenous behavior representations into multiple latent spaces, where behavior interactions can be made under common semantics.

* 自注意力机制：exploit the power of self_x0002_attention mechanism to model each user behavior after con_x0002_sidering the influences brought by other behaviors.

* 扩展性：explore the model to predict multiple types of user behaviors at the same time using only one unified model.

【第十周----2021.12.11 高敏】

- Donnat C, Zitnik M, Hallac D, et al. Learning structural node embeddings via diffusion wavelets[C]//Proceedings of the 24th ACM SIGKDD International Conference on Knowledge Discovery & Data Mining. 2018: 1320-1329.
这篇文献是来自斯坦福大学Jure团队的一个学习节点embedding的方法GRAPHWAVE。不同于常见的方法（基于局部相似性如DeepWalk或基于结构相似性如Stru2vec），这个工作是从谱图角度出发引入小波变换，利用节点向外传播能量，然后网络的中间结构得到的能量波映射为概率分布，从而得到节点的embedding。文章的实验部分选取了有代表性的（结构对称性）几种网络结构（杠铃图、环图、星图等），实验结果表明能够从结构上捕获到较优的特征，在多个指标上达到最优（RolX次之）。这个方法的优势在于能够利用小波变换能够更好捕获网络中结构上的相似性，从而生成更好的节点embedding，门槛在于对图论谱图理论有深入理解和诸多数学证明。

【第十一周----2021.12.18 崔晨昊】

- Shuangli Li, Jingbo Zhou, Tong Xu1, Hao Liu, Xinjiang Lu, Hui Xiong. Competitive Analysis for Points of Interest. In Proceedings of
the 26th ACM SIGKDD Conference on Knowledge Discovery and Data Mining

文章来自于中科大团队，使用百度地图提供的数据，有如下亮点：
- 网络中含有poi, brand, aspect三种节点，aspect由用户评论中提取而来
- 为每个poi构建heat map，同时将其周边的空间分为多个扇形，在扇形内做图卷积，之后距离信息用one-hot编码，由此一个poi可以获得结构和距离的空间信息
- poi网络被分为diffusion和affinity两个子图(根据某个时间窗口内被同时搜索的poi种类是否相同——竞争/互补)，对两子图分别做如上操作
- 通过注意力转移机制构建aa连边等

【第十二周----2022.01.22 李睿琛】

- I Know You’ll Be Back: Interpretable New User Clustering and Churn Prediction on a Mobile Social Application
KDD 2018

文章提出的ClusChurn框架具有通用性，很容易地迁移到任何有用户行为数据的在线平台，主要贡献如下：
* 通过真实世界的大规模数据分析，关注可解释的流失预测问题，提出联合建模用户类型和流失。
* 开发了一个通用的自动新用户聚类管道，它为不同的用户类型提供了有价值的见解。
* 开发了一个预测管道，以联合预测用户类型和用户流失，并通过广泛的实验证明其可解释性和最高性能。
* 与工业界紧密联系，将 ClusChurn 部署为分析管道，为 Snap Inc 内部的多个相关团队提供实时数据分析和预测。

【第13周----2022.1.29 黄妮朵】

- Yabing Liu, Chloe Kliman-Silver, and Alan Mislove. The tweets they are a-changin': Evolution of Twitter users and behavior. Proc. of AAAI ICWSM, 2014.

文章使用非常庞大的Tweets数据集，用twitter 2007-2013七年间总共37,907,845,970条tweets，涉及到388,796,600个用户的数据对推特进行了全面的统计分析，主要以推文和用户两个视角进行切入，在数据集组成与研究方法上都紧扣这两个角度。其数据由三部分组成，2007-2010.8之间的完备推文数据集，推特官方提供的GardenHose api提供的2010-2013年间的随机抽样样本，以及随机抽样的用户样本。作者注意到GardenHose数据集偏好活跃用户的特征，引入了用户样本数据集进行修正，值得借鉴。但该篇文献也存在一定的局限：数据分析的方法较为简单，同时过于局限于api中提供的label，可以对label之间的联系进行深入的研究（比如lang字段与location字段）。

【第14周----2022.02.07 高敏】

- Li A, Qin Z, Liu R, et al. Spam review detection with graph convolutional networks[C]//Proceedings of the 28th ACM International Conference on Information and Knowledge Management. 2019: 2703-2711.

这篇工作是闲鱼团队2019发表在CIKM上的一个工作，后来也被评选为CIKM'19最佳工业界论文。这个工作的目的是检测垃圾文本，应用场景不同于之前的在线电商平台（如淘宝、亚马逊等），评论是在购买商品之前就有的，为了应对两个挑战（数据可扩展性和恶意用户的伪装性），其核心思路是关注文本的上下文环境并借助于图卷积网络分别利用二分异构图（用户-评论-商品）获得局部上下文环境中每类实体的embedding和同构图（评论-评论，根据评论相似性构图）获得全局上下文环境中评论的embedding，然后将上述embedding拼接经过分类器给出预测结果。作者所提出的模型架构称为GAS。由于是工业界的文章，实验部分相对比较完整（离线训练+线上训练+系统部署）且验证了方法有效。

【第15周----2022.02.13 崔晨昊】

- Qingsong Lv, Ming Ding, Qiang Liu, Yuxiang Chen,Wenzheng Feng, Siming He, Chang Zhou, Jianguo Jiang, Yuxiao Dong, Jie Tang. 2021. Are we really
making much progress? Revisiting, benchmarking, and refining heterogeneous graph neural networks. In Proceedings of the 27th ACM SIGKDD Conference on Knowledge Discovery and Data Mining (KDD ’21), August

* 回顾讨论了回顾诸多异构图神经网络模型，这些模型存在如下缺陷
  * 耗费大、效率低
  * 实验设计有问题，低估简单模型(GAT)效果，高估新模型效果
* 给出一个benchmark用于测试异构图神经网络模型效果
* 给出一个简单但高效的异构图神经网络模型模型

【第16周----2022.02.21 李睿琛】
- Yunfei Lu, Linyun Yu, Peng Cui, Chengxi Zang, Renzhe Xu, Yihao Liu, Lei Li, and Wenwu Zhu. 2019. Uncovering the Co-driven Mechanism of Social and Content Links in User Churn Phenomena. In Proceedings of the 25th ACM SIGKDD International Conference on Knowledge Discovery & Data Mining (KDD '19).

本篇论文目标是解决以下三个问题：
1. 用户流失现象中社交和内容链接的共同驱动机制是什么？
2. 如何对这种如此驱动的机制进行建模并预测用户流失概率随时间的变化？
3. 社交链接和内容链接的最佳比例是用户留存的最佳比例？

为此，文章提出SCM模型对用户流失问题进行建模，很好地拟合了现实中的流失分布，并准确地预测了未来的流失率。
其中有关社交关系和内容关系的模型推导过程值得学习.

【第17周---- 2022.02.28 黄妮朵】
* Empirical Analysis of the Growth and Challenges of New Programming Language. 2019 IEEE 43rd Annual Computer Software and Applications Conference (COMPSAC)

这篇文章使用Stack Overflow的数据集进行Rust、Go、Swift三种在SO网站建立后新出现的编程语言的发展历程研究。得到了以下结论：
1. 使用Score与Interaction Score的一阶差分来间接定义某种编程语言在SO网站上获得了足够多的资源，以得到其发展成熟的时间。
2. 以用户为抓手，关注各语言的精华贡献者在其他语言方面的回答情况，研究相似语言或前身语言对语言发展的影响，其中Swift语言的发展受益于其前身语言Objective-C，在发展阶段中跳过了发展期直接进入成熟期。
3. 研究各语言问题的回答模式，观察到Go语言获得第一个回答的时间较长，而Rust语言获得被题主接受的回答的时间较长，得出：Go语言缺乏活跃用户集，Rust语言缺乏专家用户集

【第18周---- 2022.03.06 高敏】

* Zhang M, Chen Y. Link prediction based on graph neural networks[J]. Advances in neural information processing systems, 2018, 31.

这篇文章是在SEAL基础上做了一个图-》线图的转换，在此基础上进行链路预测。首先介绍下SEAL的核心思想：SEAL是基于子图的GNN链路预测方法的典型代表。给定一对节点，SEAL首先提取各自节点的k-hop及其以内的子图，然后利用GNN模型学习这两个子图的特征并给出连边预测。在此基础上，本文所提方法主要针对提取到的子图做了一个线图转换，从而减少了子图池化过程中的参数量，同时将该问题转换成节点分类问题。此外，值得一提的是，SEAL还给出大量理论证明其伽马启发式学习理论能够囊括一些传统方法中的节点相似性指标（如common neighbor, katz centrality等）。

paper link: https://proceedings.neurips.cc/paper/2018/file/53f0d7c537d99b3824f0f99d62ea2428-Paper.pdf
code link: https://github.com/muhanzhang/SEAL

【第19周----2022.03.13 崔晨昊】
- Arjun Singhvi et al. CliqueMap: Productionizing an RMABased Distributed Caching System. In ACM SIGCOMM 2021 Conference (SIGCOMM ’21), August 23–28, 2021

本论文提出一种RMA、RPC混杂的分布式缓存系统，缓存采用KV结构，对于不涉及数据改动的读取采用RMA，其他采用更加灵活便于迭代的RPC。需要两次fetch(第一次拿到bucket，第二次拿到内容)来获取缓存的值。通过checksum来保证数据读取的原子性——当内容被修改时，最终的checksum验证会报错。另外，缓存采用R=3.2的Quorum，一份数据有两份冗余，存储或读取只需要想三台服务器中的两台发消息即可。内存的分配以及reshape由RPC请求引发自动后台进行。


【第20周----2022.03.20 李睿琛】
- P. Zhao et al., "Where to Go Next: A Spatio-Temporal Gated Network for Next POI Recommendation," in IEEE Transactions on Knowledge and Data Engineering

本篇论文针对时间和地理因素修改LSTM的接口，一定程度提升了POI预测的准确率，贡献有以下三点:
1. 提出一种创新的门机制方法来模拟 LSTM 架构下check-in之间的时间和空间间隔。
2. 提出了一个 STGN 模型，将时间门和距离门结合起来，以捕获签到之间的间隔信息。
3. 对四个大型真实世界数据集进行了实验，以评估我们提出的模型的性能。

虽然从实验结果来看，模型性能提升不太明显，但其修改LSTM架构和实验方法或许可供参考。

【第22周----2022.04.01 黄妮朵】
- Silvery Fu,Saurabh Gupta,Radhika Mittal,Sylvia Ratnasamy'On the Use of ML for Blackbox System Performance Prediction'.Proceeding of the 18th USENIX Symposium on Networked Systems Design and Implementation.

文章讨论了使用机器学习进行黑盒系统性能预测的问题。文章给出的答案是No。首先系统性能预测很重要，好的预测可以提高系统性能,帮助我们选择正确的硬件，优化云计算支出等。性能预测简单地说就是发现系统参数和性能之间的映射关系，这些参数可以是工人数量和输入规模等，而性能可以是工作完成时间等。性能预测有下边几个挑战,首先预测需要准确，其次应该简单易用无需详细了解系统内部，最后希望预测器是通用的意味着该方法将适用于广泛的应用和用例。文章使用了7个系统框架，选择了13个应用工作负载从数据的键值存储到模型调查再到网页寄存，我们研究了三种常见的预测类型，包括不同数量的参数输入规模和不同的资源配置。使用了常用的6种机器学习预测模型：K-近邻、随机森林、线性回归、SVM，kernel SVM和神经网络。然后，我们训练每个模型来预测一个特定的参数p对一个给定的应用程序A的性能的影响。鉴于机器学习在很多领域的成功应用，所以文章提出机器学习是否可以提供一个精确通用且简单的系统性能预测器。

【第23周----2022.04.08 高敏】
- Ding K, Zhou Q, Tong H, et al. Few-shot network anomaly detection via cross-network meta-learning[C]//Proceedings of the Web Conference 2021. 2021: 2448-2456.

这篇工作通过引入跨网络元学习解决了小样本异常检测问题。具体来讲，这个工作首先设计了一个图偏差网络（Graph Deviation Networks）首先利用少量的异常样本学习正常样本和异常样本之间的显著偏差，然后结合跨网络间的元学习来迁移多个辅助网络的信息从而实现小样本异常检测。其中，图偏差网络包括网络编码器（2层GCN）、异常评估器（2 feed-forward layers）和偏差损失构成（对比高斯分布）。实验部分在三个公开数据集上进行了对比实验和消融实验和参数敏感性分析，评估指标主要有AUC-ROC、AUC-PR和Presion@K(在给出K个异常中真的异常的占比)。

【第24周----2022.04.20 李睿琛】
- Wu, Hao, et al. "PECAM: privacy-enhanced video streaming and analytics via securely-reversible transformation." Proceedings of the 27th Annual International Conference on Mobile Computing and Networking. 2021.

这篇工作介绍一种可安全恢复的视觉信息变换及隐写技术。编码器会实时地对视频进行隐私保护，被保护后的视频可以用于人工检查、智能分析和存储以备回溯分析。

* 该论文还论证了，拥有最新人脸识别工具和丰富计算资源的攻击者无法在 PECAM 保护的视频中检测到任何人脸身份。
* PECAM系统针对隐私保护视频优化了网络带宽使用，在相同传输数据质量的情况下，PECAM 的带宽效率是H.264的1.8倍。
* PECAM 同时对系统运行性能进行了优化，其运行延迟满足 VSA 前端源的实时要求，比流行的 CycleGAN 和 YoloV3 的计算速度分别快12.3倍和46.8倍。

【第25周----2022.4.24 崔晨昊】
- Mikhail Fomichev, Julia Hesse, Lars Almon, Timm Lippert, Jun Han, and Matthias Hollick. 2021. FastZIP: Faster and More Secure Zero-Interaction Pairing. In The 19th Annual International Conference on Mobile Systems, Applications, and Services (MobiSys ’21), June 24-July 2, 2021, Virtual, WI, USA. ACM, New
York, NY, USA, 14 pages. https://doi.org/10.1145/3458864.3467883

这篇文章聚焦对ZIP(零交互配对)从配对时间和安全性两个方面的改进。ZIP使用设备周边环境的context模糊匹配来验证设备处于同一时空。

* 使用fPAKE对fingerprints的每个位并行交换信息，使得短fingerprints依然有较大的熵。
* 将多个传感器的数据拼接为fingerprints，减少了采集时间，增加了安全性

【第26周----2022.4.30 黄妮朵】
- S. Ding, Z. Yue, S. Yang, F. Niu and Y. Zhang, "A Novel Trust Model Based Overlapping Community Detection Algorithm for Social Networks," in IEEE Transactions on Knowledge and Data Engineering, vol. 32, no. 11, pp. 2101-2114, 1 Nov. 2020, doi: 10.1109/TKDE.2019.2914201.

这篇工作介绍了一种基于信任模型的社交网络重叠社区检测算法，提出一种信任模型的构建方式，并基于这种信任模型给出TCLDA一种划分社交网络重叠社群的计算方法。现有检测重叠社群的工作基本上基于两个出发点：

* 基于节点链路的算法：将社区检测问题转换为图形问题
* 基于节点内容的算法 ：将社区检测问题转换为节点聚类问题


【第27周----2022.5.9 陈鑫源】
- Di Gao, Hao Lin, Zhenhua Li, Feng Qian, Qi Alfred Chen, Zhiyun Qian, Wei Liu, Liangyi Gong, and Yunhao Liu. 2021. A nationwide census on wifi security threats: prevalence, riskiness, and the economics. In <i>Proceedings of the 27th Annual International Conference on Mobile Computing and Networking</i> (<i>MobiCom '21</i>). Association for Computing Machinery, New York, NY, USA, 242–255. https://doi.org/10.1145/3447993.3448620

The researchers conducted a nationwide census on wifi security threats by collecting data from the WiSC (Wi-Fi security checker) module of the popular Chinese Wi-Fi Manager Android app. 

WiSC collects Wi-Fi information to detect ARP spoofing, DHCP spoofing and TCP / DNS hijacking.

This paper also discussed the business model of ad injection of access points and modelled the optimal attack strategy, such as ad injecting rate. It also pointed out the bottle neck of this business model, i.e. the Web Analytics Platforms, and dicussed ways to circumventing ad injection and breaking this business model.

【第28周----2022.5.11 高敏】
- Li Z, Wang H, Zhang P, et al. Live-Streaming Fraud Detection: A Heterogeneous Graph Neural Network Approach[C]//Proceedings of the 27th ACM SIGKDD Conference on Knowledge Discovery & Data Mining. 2021: 3670-3678.

* 这篇工作是面向直播平台设计的一种欺诈检测方案。在直播场景下，作者构建了用户、直播流、项目（产品）三类节点类型，并结合这三类节点embedding、两两之间的关系embedding以及产生交易行为的一些特征利用分类器实现欺诈检测的目的。

* 实验评估部分包括离线评估和线上评估以及case study。数据集分训练集、测试集两部分（各自对应时间周期均为1周）。Accuracy可达96%以上，R@90P接近90%，对比baseline相对较少（4个，2个GNN基本模型，2个异构模型），线上验证和case study都做得比较充分。此外，还有一个地理位置聚集性发现（广东和云南较密集）。

【第29周----2022.5.21 罗诗雨】
- Residential links under the weather SIGCOMM '19: Proceedings of the ACM Special Interest Group on Data Communication
- 这篇工作讲了天气对住宅链接的影响，天气是对我们重要基础设施稳定性的主要威胁之一。这项工作是首次尝试量化天气对住宅停电的影响。调查天气导致的住宅网络中断具有挑战性，因为住宅互联网是异质性的：有不同的媒体类型、不同的协议和不同的供应商，在不同的当地气候和地理环境中。在估计天气如何影响这些不同的链接时，对这些不同因素的敏感性导致了狭窄的分类。为了解决这些问题，我们进行了一项大规模的研究，研究了八年的主动中断测量，这些测量是在美国大部分地区最后一英里互联网基础设施的收集的。
- 使用ThunderPing 探测时间和地点，通过探测美国住宅IP地址收集的八年数据集，我们表明，各种天气状况都会使互联网辍学的可能性膨胀。我们量化了这种膨胀，并表明它因天气类型、链接类型和地理位置的不同而不同。我们还表明，在天气事件中，从断网中恢复的时间会增加。


【第30周----2022.5.29 李睿琛】
- Qu, Leigang, et al. "Dynamic modality interaction modeling for image-text retrieval." Proceedings of the 44th International ACM SIGIR Conference on Research and Development in Information Retrieval. 2021.

图像-文本检索是信息检索中的一个基本的分支。虽然目前在联系视觉和语言的方面已经取得了很大的进展，但由于模态内推理（intra-modal reasoning ） 和跨模态对齐（cross-modal alignment） 的难题，图像-文本检索仍然具有挑战性。现有的模态交互方法在公共数据集上取得了不错的结果。然而，这些方法严重依赖于手工设计的交互模式设计，因此缺乏灵活性。

而本文中，作者提出了一个统一的图像-文本检索模式交互建模框架，首次通过**动态路由**学习来探索交互模式。更加具体来说，作者首先设计了**四种类型的单元**来执行不同的内部交互操作和动态路由器来进行路由学习。然后引入了路径决策的语义路径一致性正则化方法。作者在两个基准数据集上进行了实验，结果证明了该方法的有效性和优越性。


【第31周----2022.6.4 黄妮朵】
- Marco Tulio Ribeiro, Sameer Singh, and Carlos Guestrin. 2016. "Why Should I Trust You?": Explaining the Predictions of Any Classifier. In Proceedings of the 22nd ACM SIGKDD International Conference on Knowledge Discovery and Data Mining (KDD '16). 

这篇工作作者关注机器的信任问题，将用户对一个模型的信任解读为两个维度：用户对模型的一次预测结果的信任与用户对模型的信任。作者分别就这两个维度提出了LIME与SP-LIME两个模型，对机器学习做出判断的过程提供解释，并使用文本分类器，图像分类器两种机器学习模型作为实例阐释了该模型的工作过程。


【第32周----2022.6.10 高敏】
- Lyu D, Yuan Y, Wang L, et al. Investigating and modeling the dynamics of long ties[J]. Communications Physics, 2022, 5(1): 1-9.

* 这篇工作是研究网络中长边的存在以及动态演化过程。作者主要从长边长期持续性、转化性以及稳定性等多个角度进行了探索和分析，发现随时间变化，长边能够持续较长时间而且还相对比较稳定（即很大比例仍然能够维持长边）。针对这一发现，作者提出三种假设（度异质性、幸存者偏差和有价值的长边）并予以验证，最后验证最后一个假设是成立的。

* 数据集来自全球通话网络，时间跨度为2年。

### [Week 33 - June 18, 2022 Teddy Xinyuan Chen]
- V. K. Adhikari et al., "Measurement Study of Netflix, Hulu, and a Tale of Three CDNs," in IEEE/ACM Transactions on Networking, vol. 23, no. 6, pp. 1984-1997, Dec. 2015, doi: 10.1109/TNET.2014.2354262.
- Overview
  - How the 3 CDNs performed & how are they selected for users when using Netflix or Hulu.
  - Some possible better strategies that improves Quality of Experience while conforming to the business constraints.
- [slides](https://github.com/tddschn/sharing/raw/master/presentations/Measurement_Study_of_Netflix_Hulu_and_a_Tale_of_Three_CDNs-slides-20220618.pdf)

【第35周----2022.7.3 崔晨昊】
- Li S, Xie R, Zhu Y, et al. User-Centric Conversational Recommendation with Multi-Aspect User Modeling[J]. arXiv preprint arXiv:2204.09263, 2022.

该工作主要针对于CRS(对话推荐系统)，与传统方法不同的是，该工作从当前会话(session)、历史会话、相似用户中，对CRS的三个要素：Entity(对话中出现的实体)、Word(对话的单词)、Item(最终推荐给用户的实体)进行嵌入并最终总和为一个表示。embedding过程基本一致，均是R-GCN方法。

【第38周----2022.7.24 高敏】
- Zhang S, Zhong H, Yuan Z, et al. Scalable Heterogeneous Graph Neural Networks for Predicting High-potential Early-stage Startups[C]//Proceedings of the 27th ACM SIGKDD Conference on Knowledge Discovery & Data Mining. 2021: 2202-2211.

本文主要提出一种面向预测早早期有潜力初创公司这一任务的可扩展性异构图模型。整体思路沿用一个前期工作图马尔可夫神经网络模型GMNN（利用统计关系学习SRL来建模对象节点标签之间的依赖性，并将这种标签之间的依赖性融入到GNN的学习过程中，整体用EM算法框架来实现优化。）针对GMNN不能解决异构图上的预测任务以及GCN模块在scalability和capacity方面的不足因此不适用于大规模网络，作者主要修改了图学习模块和scalability这两个挑战。

* 首先，对GCN模块作了一个轻量级的修改，具体而言只是用一个线性层来完成图信息聚合和传播；
* 其次，在MAP推断部分采用一个快速的convex optimization算法；
* 最后，作者在两个真实网络上验证了模型的有效性。

【第39周----2022.7.31 阮辉】
- Chuizheng Meng, Sirisha Rambhatla, Yan Liu: Cross-Node Federated Graph Neural Network for Spatio-Temporal Data Modeling. KDD 2021: 1202-1211

本文主要是提出了对时空模型进行联邦学习的方法。联邦学习包括两类实体，一个是服务端，另一类是客户节点。客户节点训练时间模型进行预测任务的训练，服务端既对各个参加联邦学习的节点进行聚合，又训练一个GNN模型，GNN的输入是节点的特征向量，但为了防止所有数据集中来训练GNN，本文采用了split learning的方法实现GNN的训练，但这会带来较大的通信开销。为了减少通信开销，本文提出了客户端和服务端交替训练模型的策略，即两个模型训练时无需保持全部向量的同步更新，这使得通信开销减半。本文的贡献在于让GNN模型在联邦学习中实现了训练，同时采用了交替的策略减少了通信开销。

【第40周----2022.8.7 叶波甸】
- Tang, Xianfeng, et al. "Knowing your fate: Friendship, action and temporal explanations for user engagement prediction on social apps." Proceedings of the 26th ACM SIGKDD international conference on knowledge discovery & data mining. 2020.

文章提出了一个端到端的神经框架：FATE，且在其中融入朋友关系、用户交互、用户行为这三个重要因素，从而对用户在社交网络中的参与度进行可解释性预测。
FATE主要有friendship module，temporal module、user engagement score generation这三个部分。friendship module完成对社交网络和user graph中的用户交互进行建模，并生成对应包含每个时间段和用户行为的表示。temporal module基于tensor-based LSTM(tLSTM)捕获每个图表示中的时序关系。user engagement score generation这部分根据tLSTM输出的结果使用混合注意力机制调节用户参与度预测结果，同时还联合重要性向量作为解释。因为从全局的角度更能理解不同特征的重要性，文章将用户参与度的全局解释作为问题，采用Expectation–Maximization（EM）的方法去学习用户行为、时序关系对用户参与度的贡献。
最后，FATE相比目前最前沿的方法，降低了大约10%的错误率，减少了20%的运行时间。同时也分别对上述三个重要因素评分与用户行为之间的关系，从而对FATE可解释性进行了说明。

### [Week 41 - Agu 14, 2022 Teddy Xinyuan Chen]
- Mengting Diao, Zhongbao Zhang, Sen Su, Shuai Gao, and Huafeng Cao. 2020. UPON: User Profile Transferring across Networks. In Proceedings of the 29th ACM International Conference on Information &amp; Knowledge Management (CIKM '20). Association for Computing Machinery, New York, NY, USA, 265–274. https://doi.org/10.1145/3340531.3411964
- Notes
  - UPON is a GAN model consisting:
    - 2 GCN generators that take user attributes and relationships and output user representations
    - A discriminator to classify the user representations generated from the 2 generators
  - The idea is to create a user representation of network A that can be used for transfer learning on network B
- Contrib
  - To the best of our knowledge, this is the frst attempt to
solve the user profiling problem from the transfer learning
perspective.
  - We propose a novel framework named User Profile transfer.
ring acrOss Networks (UPON). In this framework, there are
two novel models alternately optimized, called GCN-CDAM
and DWAL.
  - We evaluate our approach against several baselines on real
world datasets and demonstrate evident superiority of the
proposed UPON framework.

【第42周----2022.08.28 高敏】
- Benson A R, Abebe R, Schaub M T, et al. Simplicial closure and higher-order link prediction[J]. Proceedings of the National Academy of Sciences, 2018, 115(48): E11221-E11230.

这篇工作通过对高阶网络结构特征（包括边密度、平均度以及开三角形比例）进行分析，发现这些基于egonet的局部特征能够区分不同领域的数据集，在此基础上，作者近一步研究了高阶网络结构的动态演化过程，定义了单纯形闭包事件，为高阶网络结构分析和时序特性的研究奠定了基石。此外，作者进一步发现边密度以及强关联对单纯形闭包事件的积极促进作用。在此基础上，作者进一步开启了高阶链路预测问题的研究，为评估任何高阶数据集上的结构演化提供了普适性的方法论。另外，这里附上该工作中用到的数据https://www.cs.cornell.edu/~arb/data/和代码链接https://github.com/arbenson/ScHoLP-Tutorial。


【第43周----2022.9.8 阮辉】
- Jaemin Shin, Yuanchun Li, Yunxin Liu, Sung-Ju Lee: FedBalancer: data and pace control for efficient federated learning on heterogeneous clients. MobiSys 2022: 436-449

本文主要是针对联邦学习中存在的两大异构问题做出了优化，一个是数据异构，另一个是硬件异构。硬件异构导致不同的参与方完成本地数据训练的时间不同，同步更新时不得不设置一个deadline来忽略训练时间以及传输时间过慢的client。为了更好地利用每个用户的数据，本文考虑了sample selection的方法对每个client本地数据进行择优选取，在满足deadline的要求下选择出最合适的数据来进行本地训练。选取数据的策略基于数据正向传递得到的loss，loss越大说明对模型的影响越大。本文设定了两个参数ddl_R和l_R,R为通信轮次，根据两个参数进行数据选取。ddl_R是每次通信时优化的deadline时间，它是基于本文提出的deadline efficiency来进行选取的，不同于之前的方法只采用固定值。在两种优化方法下，本文的框架在cv、nlp和HAR任务中都体现了效率和accuracy最优性。

【第44周----2022.9.12 叶波甸】
- Liu, Yuxin, et al. "Vronicle: verifiable provenance for videos from mobile devices." Proceedings of the 20th Annual International Conference on Mobile Systems, Applications and Services. 2022
文章为了解决用户如何确定视频来源真实性的问题提出了Vronicle的解决方案，该方案的核心特点是使用TEE来捕获视频帧和对视频帧进行后处理，使用固定功能的后处理单元验证来源信息，用生成的来源信息帮助验证视频的正确性。该方案被验证十分适合非实时场景并发现其在服务器上运行比在本地取得了更好的效果。

* 之前有关图像/视频来源认证的工作存在的两大主要问题是来源信息的粒度太粗以及性能太差。且目前关于虚假视频的侦测主要依靠content analysis，但这种方案的正确性低且会随着deepfake技术的发展越来越低。目前主流的方法是向视频中嵌入来源信息（provenance information），这也是本文重点关注的方法。

*   Vronicle由三个部分组成：带有摄像机的移动设备、视频后处理、视频消费者。其大致工作流程是让带有摄像机的移动设备用于获取视频与初始来源信息、然后视频后处理是向视频帧应用过滤器并向来源信息添加每个过滤器的密码认证；最后视频消费者是检查视频应用的过滤器以及对应参数和应用顺序。

*   文章的核心创新是在视频获取和后处理这两个阶段中引入了TEE（Trusted Execution Environments），TEE的好处在于帮助产生细粒度的来源信息且帮助用户认证视频的来源信息；另一个核心贡献是使用固定功能后处理单元，可以将后处理任务分发给单独的TEE，在TEE中执行过滤器的相关操作，这样有利于清晰的功能划分，每个TEE有其对应的分工。且十分方便部署并在服务器上取得了更好的性能。

*    在性能评价方面，文章将饰演场景分为两个不同平台：本地机器和服务器。其中本地使用的TEE是ARM TrustZone，服务器端使用的TEE是Intel SGX。文章分别测试了每个平台下不同后处理执行时间、Vronicle中涉及到的认证开销、与YouTube的性能比较，消费者端的耗时、该方案对电量的消耗情况。最后得出Vronicle虽然因为需要对视频进行认证要消耗比一般视频多的时间，但都处于可接受的范围，且在服务器上部署该功能可以大大提升性能。


### [Week 45 - Sept 17, 2022 Teddy Xinyuan Chen]
- [Let's Wait Awhile: How Temporal Workload Shifting Can Reduce Carbon Emissions in the Cloud (Middleware '20)](https://dl.acm.org/doi/10.1145/3464298.3493399)
- Contrib
    - we identify and categorize different characteristics of timeshiftable workloads in data centers.
    - we define a methodology for estimating the regional carbon intensity of the public power grid using electricity production and inter-regional power flow data.
    - we analyze the carbon-saving potential of temporal workload shifting in four regions, namely Germany, Great Britain, France, and California.
    - we experimentally evaluate two scenarios via simulation, examining the impact of time constraints, scheduling strategies, and the accuracy of forecasts.
    - we make all data sets and code used for the analysis and experiments of this paper publicly available.



【第45周----2022.9.20 高敏】
- Yoon S, Song H, Shin K, et al. How much and when do we need higher-order information in hypergraphs? a case study on hyperedge prediction[C]//Proceedings of The Web Conference 2020.

本文主要尝试回答了两个问题：一个问题是超图中的高阶信息对性能的影响（也就是说有多少高阶信息就够了）；另一个问题是何时需要使用超图中的高阶信息。为了回答这两个问题，作者首先提供了一种称为n-projected graph(n阶投影图)的方法，该方法通过一种投影简化机制，不断生成新的高阶图并用这些新生成的高阶图表示对应阶的高阶信息。在此基础上，作者拿这些高阶信息当作input，将超边预测作为预测任务，在来自8个领域的15个数据集上进行试验。对于超边预测问题，首先需要在原始超图中溢出部分超边，然后构造要预测的候选集合（正超边集合和负超边集合，其中，正超边集合从已有的超边中进行选择，而负超边集合则由超图中的节点进行构造，而且要保证负超边集合合真实超图中的超边集合交集为空），训练测试集合对半划分。实验结果有几个发现：
1. 整体来考虑，高阶信息对超边预测有很大贡献，特别地，3阶信息可以实现很不错的结果，随着阶级数的增加，预测效果的收益在不断减少；
2. 在不同网络上有些高阶信息表现存在差异。=》有些高阶信息可能是多余的/高阶信息和2阶信息共享信息很少。作者近一步探究3阶信息的一个冗余程度，分析了边密度和由2阶到3阶增益的相关性，发现相关性很低（0.22）；针对如何度量2阶和3阶的共享信息，作者分别计算了两者之间的互信息和条件熵与由2阶到3阶增益的相关性，发现互信息为-0.33，条件熵为0.67，这也就一步说明在已知2阶信息的前提下，新增3阶信息所带来的增益还是比较可观的，从而也就说明2阶和3阶所共享的信息是比较少的。这也进一步验证了高阶信息的不可或缺性。

【第46周----2022.10.2 崔晨昊】
- Manni Wang, Shaohua Ding, Ting Cao, Yunxin Liu, and Fengyuan Xu. 2021. AsyMo: Scalable and Efficient Deep-Learning Inference on Asymmetric Mobile CPUs. In The 27th Annual International Conference on Mobile Computing and Networking (ACM MobiCom ’21), October 25–29, 2021, New Orleans, LA, USA. ACM, New York, NY, USA, 14 pages. https://doi.org/10.1145/3447993.3448625

本文主要设计了一个针对移动设备上进行神经网络模型推断的并行计算系统，一方面考虑到了移动设备上处理器计算能力不均匀的问题，另一方面通过合理的任务分割以及调度对矩阵运算进行加速。在任务分割时，需要先离线地训练一个分割模型以适硬件，在任务调度时采用work-stealing等方式来均衡地将任务分配到各个核上。

【第47周----2022.10.9 阮辉】
- Zaixi Zhang, Xiaoyu Cao, Jinyuan Jia, Neil Zhenqiang Gong: FLDetector: Defending Federated Learning Against Model Poisoning Attacks via Detecting Malicious Clients. KDD 2022: 2545-2555

联邦学习是多个用户参与的活动，很容易面临恶意用户的问题，本文关注的是恶意用户带来的模型中毒问题(model poisoning attack)。过去的工作主要有两类，一类是拜占庭式防御，一类是找出恶意用户并删去。第一类的不足就是无法直接找出恶意用户，在恶意用户规模较大时失效。第二类方面目前还需要引入一个参考数据集，这对于联邦学习很多场景是很难做到的。本文提出的方法FLDetector，基于 Cauchy mean value theorem 得到梯度和参数的转换关系，主要是利用其中的integrated hessian来估计正常的用户梯度更新值，利用预测的梯度更新值和实际梯度更新值来构造Suspicious score，再对Suspicious score进行k-mean分成两类，一类是恶意用户（Suspicious score均值大的），一类是正常用户。
实验采用了MNIST, CIFAR10, FEMNIST三个图像数据集，分为100个client，结果显示该方法在识别恶意用户上具有优越性。

【第48周----2022.10.11 叶波甸】

Kouicem, Djamel Eddine, et al. "A decentralized blockchain-based trust management protocol for the internet of things." IEEE Transactions on Dependable and Secure Computing (2020).

文章针对了一个在IoT这一分布式、动态的环境下安全问题，设计了一个基于去中心化区块链的信用管理协议用于IoT。该协议定义了移动智能对象向区块链传播关于服务提供商的信任信息，因此所有对象会对该体系里关于服务提供者全局的视野，从而加速对服务提供商可信的评估，除此之外，该协议可以应对bad-mouthing,ballot-stuffing、cooperative attacks。
文章提出系统的由fog nodes layer、private blockchain、IoT layer三层组成;IoT layer可以与系统中任何部分交流，fog nodes layer对系统中的信任度进行可靠管理。Blockchain layer存储IoT设备报告的可信度数据。
* 文章中定义了几个关键信息：loT设备本地拥有对匹配其所需服务的设备有一个trust value，同时也会得到Fog Node提供给它的对这些服务设备的recommendation value，在IoT设备和服务设备交互中对服务的满意度分数D。
* 文章架构的工作流程分为识别和服务索引；第一步，系统中每个IoT设备和fog nodes都由PKI生成一对公私钥，公钥作为每个结点的标识存储在区块链中，并且其他每个结点可以通过这个公钥识别对方身份。第二步，对于每个可提供服务的设备，都可以将自己的服务注册到离自己最近的fog nodes上，由fog nodes中的distributed hash table(DHT)存储这些提供服务设备的信息。
* 接下来，文章介绍信任散播结点，在该阶段，每个IoT设备需要向周围最近的fog nodes(防止fog nodes本身也是恶意结点，所以会多传给几个结点）周期性地汇报自己对遇到过的服务提供设备的recommendations value，并且在报告上用自己的私钥进行签名。在fog结点拿到report后，会进行对服务请求者和提供者身份进行校验，然后将所需信息加入区块中，并发送给校验结点进行进一步信息验证，待完成验证后再把该区块加入区块链中。
* 接下来，文章介绍其提出的共识机制，当验证结点收到验证请求并对收到的报告进行验证成功后，会发出一个pre-vote message给其他验证结点，一旦验证结点收到超过2/3*log(n)个pre-vote message，那么就进入pre-commit阶段，该验证结点会对区块链中每个参与者广播一个pre-commit message，同上收到一旦收到超2/3*log(n)个结点的信息，每个在区块链中的结点就会提交一个区块到区块链中。
* 最后，在实验中，文章的方法相比baselines，在时间复杂度上有明显的优势，比如在communication中，其复杂度为O(1)，而其他baselines都是O(1)。且在应对典型的攻击方式时展现出明显的优势，在侦查恶意结点过程中展示出几乎100%的成功率。

### [Week 49 - Oct 23, 2022 Teddy Xinyuan Chen]
- [Network topology design at 27,000 km/hour (CoNEXT '19)](https://dl.acm.org/doi/10.1145/3359989.3365407)
- Contrib
  - We frame the problem of inter-satellite topology design for
large LEO constellations, showing why intuitive approaches
like Integer programming, random graphs, and ant-colony
optimization are unsuitable.
  - We propose a new approach for designing such networks
using regular repetitive patterns, i.e., motifs.
  - We further show how the spatial geometry of LEO constel-
lations admits customization of motifs applied to different
parts of the topology.
  - We study the impact of allowed ISL range and setup time on
the effectiveness of our approach.
  - We evaluate our ideas on the two largest proposed constel-
lations, Starlink and Kuiper, showing network performance
improvements of as much as 54% and 45% over neighbor-grid
connectivity respectively for a natural, population-weighted
traffic model.
  - For Starlink, we find that even with pessimistic assumptions
about ISL range, network performance can be improved by
as much as 40%.
  - The code and data used to generate the key results in this
paper are publicly available 

【第50周----2022.10.29 崔晨昊】

Rui Miao⇤, Lingjun Zhu⇤, Shu Ma, Kun Qian, Shujun Zhuang, Bo Li, Shuguang Cheng, Jiaqi Gao, Yan Zhuang, Pengcheng Zhang, Rong Liu, Chao Shi, Binzhang Fu, Jiaji Zhu, Jiesheng Wu, Dennis Cai, Hongqiang Harry Liu. 2022. From Luna to Solar: The Evolutions of the Compute-to-Storage Networks in Alibaba Cloud. In ACM SIGCOMM 2022 Conference (SIGCOMM ’22), August 22–26, 2022, Amsterdam, Netherlands. ACM, New York, NY, USA, 14 pages. https: //doi.org/10.1145/3544216.3544238

- 本文由阿里云团队编写，主要介绍了过去他们在弹性数据网络设计方面的尝试和经验。
- LUNA在原本网络设计架构的基础上，借助mTPC的设计，将TPC栈从内核空间移动到用户空间，减小了TCP在CPU上的开销。SA逐渐成为性能的瓶颈。
- SOLAR将网络与硬件融合，利用FPGA等可编程硬件，将SA、TCP等功能模块卸载到硬件电路上(TCP转成UDP)，进一步减小了CPU的负载(一起构成DPU)。另外，将网络处理移交硬件的同时也减少了PCIe的访问次数。在网络设计上，SOLAR将网络包与数据块相结合，一个网络包就对应于一个block，因此也减少了buffer维护的开销(失序到达不影响)。

【第51周----2022.11.01 高敏】
Jin D, Gong Y, Wang Z, et al. Graph Neural Network for Higher-Order Dependency Networks[C]//Proceedings of the ACM Web Conference 2022. 2022: 1622-1630.

- 本文来自天津大学金弟老师团队，发表在WWW'22，是第一篇将图神经网络用于高阶依赖网络上的工作；
- 普通网络更多刻画的是节点和节点之间的关系，具有马尔可夫特性，而高阶网络刻画多个节点之间的交互关系，高阶依赖网络更侧重于做进一步回溯，因此刻画的信息会更完整；
- 本文提出两种在高阶依赖网络上开展图学习的方法： 一种是分两阶段进行（构建一阶网络和高阶网络，然后把高阶网络作为输入，节点本身和依赖节点采用平均聚合方式）；另一种是端到端方式（以一阶网络作为输入，高阶依赖关系作为邻居信息聚合的指导，也就是说在聚合邻居信息时，只聚合具有高阶依赖关系的邻居，这是A用的是基于高阶依赖关系的邻接矩阵）；
- 本文在三个时序数据集上做链路预测任务，AUC和F1-score为评估指标，实验发现第一种方法的效果最好，因为这种方法本质上实现了低阶信息和高阶依赖信息的有效融合。

【第52周----2022.11.13 阮辉】
- Zhen Wang, Weirui Kuang, Yuexiang Xie, Liuyi Yao, Yaliang Li, Bolin Ding, Jingren Zhou: FederatedScope-GNN: Towards a Unified, Comprehensive and Efficient Package for Federated Graph Learning. KDD 2022: 4110-4120

- 联邦学习是在CV和NLP领域发挥了很多作用，但在图学习任务中的研究还比较少。目前的联邦学习框架或者说库没有支持GNN的。做图联邦学习缺乏统一的库，会增加不必要的开发和研究成本。其中的GraphDataZoo可以方便研究者对图数据进行分割，GNNModelZoo可以方便的提供sota算法，便于快速搭建实验。
- FGL的特殊在于：一般的模型联邦学习只需要交换模型参数，GNN还需要交换node embedding和neighbor信息。有更大的隐私风险和计算压力。
- 本文实现了一个FGL软件包，FS-G，以促进FGL的研究和应用。利用FS-G，FGL算法可以以统一的方式表示，根据全面和统一的基准进行验证，并进一步有效地调优。同时，FS-G提供了丰富的插件攻击和防御工具，来评估感兴趣的FGL算法的隐私泄漏水平。
- 本文利用FS-G库进行了node-level, link-level和graph-level三个层面的实验，特别是在graph-level的实验中，出现了fedavg不如local训练的结果，因为noniid问题严重

【第53周----2022.11.18 叶波甸】
- Gao Y, Feng Y, Ji S, et al. HGNN $^+ $: General Hypergraph Neural Networks[J]. IEEE Transactions on Pattern Analysis and Machine Intelligence, 2022.
-背景：一方面，现实世界中的数据相关性远远超过了成对的相关性，这不能用平面图很好地建模。例如，社交网络中的用户可能有不同的属性，这些用户之间的相关性可能以组的方式存在，例如，几个用户可能共享相同的爱好或被调用在同一事件中。简单图的另一个局限性是它的多模态/多类型真实数据建模能力较弱。例如，社交网络中的微博数据可能包含时间、图像、表情符号甚至视频，这些信息它们之间有社交联系。且考虑到多模态/多类型数据表示的相关性，传统的基于GNN的方法需要在学习阶段整合多个图，并探索相关性多模态/多类型数据中的相关性成为一项具有挑战性的任务。
-文章的贡献在于：
1.介绍了四种类型的数据相关性生成方法，并提出了一种自适应的超边缘融合策略来生成整体超图，引入了空间域中的超图卷积来学习表示。
2.在9个数据集上的实验和与最先进的方法的比较证明了文章所提出的方法的有效性，结果和数学讨论表明，所提出的框架能够实现新的最先进的性能，特别是当没有明确的数据相关性。
3.提出了一个超图工具包THU-DeepHyperGraph被发布供公众使用。
- HGNN+框架，旨在为对给定的原始数据的表示学习提供一个一般的框架。
它包括两个部分：超图建模和超图卷积。
**超图建模**：可用数据被用于生成高阶相关性，而这种相关性由超图表示。文章中定义了三类超边组：pairwise edge(成对边)、特征空间中的k-Hop与邻居。在这个过程中，将生成所有这些类型的超边缘组（如果可用），并连接到一个超图中，用于数据相关建模。
**超图卷积**：这些卷积过程可以利用来自高阶相关数据和多模态数据的信息来生成更好的表示。





### [Week 54 - Nov 16, 2022 Teddy Xinyuan Chen]
**One Billion Apples’ Secret Sauce: Recipe for the Apple Wireless Direct Link Ad hoc Protocol**　<br>
_Milan Stute, David Kreitschmann, Matthias Hollick_
* 通过逆向工程找到AWDL的实现原理。
* 进行实验测试AWDL各流程的性能，包括Master election, sync performance和channel activity。
* 基于实验，分析AWDL实现的各项性能指标，指出其在安全性上的不足。
* 发布面向AWDL的Wireshark dissector。

【第55周----2022.11.30 高敏】
Zhenyu Hou, Xiao Liu, Yukuo Cen, Yuxiao Dong, Hongxia Yang, Chunjie Wang, and Jie Tang. GraphMAE: Self-Supervised Masked Graph Autoencoders. In Proceedings of the Twenty-Eighth ACM SIGKDD International Conference on Knowledge Discovery and Data Mining (KDD'22)

- 这篇工作主要是在图自编码器模型上作了改进，也验证了生成式学习对于自监督学习方式还是有一定用武之地。模型上的改进主要有三点：首先，针对编码器部分，作者采用mask技术来对输入的图做处理，然后将mask后的图输入编码器部分，此外，作者考虑直接生成的节点特征而不是连边概率；其次，针对解码器部分，作者首先采用GNN结构取代原来的MLP方式，变成和编码器类似的结构，然后采用re-mask技术对图上的节点再次mask；最后，作者修改loss为放缩余弦loss而不是通用的MSE；
- 作者在节点分类、图分类和分子性质预测上得到较好的实验效果，验证了模型的有效性，同时也做了消融实验验证了不同的模块的作用；
- 该工作的特色：在graph auto-encoders 上加mask，然后修改Decoder为GNN和loss的修改，可能会和Bert,MAE有类似的影响力；

【第56周----2022.12.07 阮辉】
Sen Cui, Jian Liang, Weishen Pan, Kun Chen, Changshui Zhang, Fei Wang: Collaboration Equilibrium in Federated Learning. KDD 2022

- 当医院直接进行联邦学习，当与具有非常不同患者群体的医院合作时，模型的性能可能会降低。这是样本分布造成的差异，联邦学习合作不是越多client越好的。
- 本文提出了collaboration equilibrium ：没有其他的联盟设置可以使任何个人客户受益更多（例如，获得更好的模型性能）。将所有的client看作一张图，将图分割成不重叠的子图，子图里的client进行联邦学习合作每个个体效益最大。基于Pareto optimization为网络中的每个客户端确定必要的协作者，以实现其最大的效用

【第57周----2022.12.12 叶波甸】
Huang, Xuanwen, et al. "How Powerful are Interest Diffusion on Purchasing Prediction: A Case Study of Taocode." Proceedings of the 44th International ACM SIGIR Conference on Research and Development in Information Retrieval. 2021.
本文从 Taocode（一种特殊的文本编码，用户可以用其进行产品有关信息分享） 出发，利用该信息理解用户之间的社会关系。

文章认为：用户购买商品的行为一般是出两种动机，一是出于自身的需要，二是被亲近的朋友推荐，在这种情况下即使没有紧急的需要也会促进其购买该商品。
因此这篇文章主要从 information diffusion 这一角度研究网购预测的问题，且文章将朋友与朋友间的传播用 ‘interest diffusion’ 来表示。
文章的贡献：
* 提出了一个对在线网购平台中的商品共享进行大规模分析，以淘宝中的Taocode为例。
* 对1亿条Taocode共享数据进行综合分析，描述了几个商品兴趣传播在淘宝社交网络上的隐含特征。
* 设计了一个端到端框架：InfNet,进行购买预测。实验表明了他们用于捕获用户对不同商品和兴趣传播动态的多层序列和图注意力机制是有效的。
文章的输入是一个 user-item pair，输出是利用在给定时间跨度内的兴趣扩散网络序列，因此文章的做法是根据购买和Taocode扩散历史来估计用户购买该产品的可能性文章从共1亿的Taocode共享记录中采样，然后从不同时间步长的Taocode记录中构建兴趣扩散网络:在每个时间跨度内都有一个唯一的扩散网络，其中每个节点代表一个用户，两个节点之间的有向边表示淘码共享关系。此外，网络结构的动态揭示了信息在边之间的扩散，这可能反映了用户对不同商品组的购买偏好。
最后，与最佳baselines方法相比，本文的方法在AUC_PR和AUC_ROC方面分别带来了4.6%和6.3%的平均相对性能增长。

【第60周----2023.01.07 阮辉】
Jiayi Chen, Aidong Zhang: FedMSplit: Correlation-Adaptive Federated Multi-Task Learning across Multimodal Split Networks. KDD 2022: 87-96

本文的研究目的是对于多模态数据进行联邦学习时，参与的设备可能缺失一些模态数据，这就会出现不同结构的模型进行联邦学习的现象。
本文的贡献在于首次考虑了模态不一致导致的联邦学习问题，采用多任务学习的联邦学习范式来解决该问题。具体的解决方式是让模型一致的client进行联合训练模型，利用client的相似性来对模型聚合时的权重进行调整。为了达到更高效的每个联邦学习轮次的client选择，作者采用了强化学习方法Multi-armed Bandit来选取一部分client进行联邦学习训练。选取策略是越久没选取的client以及loss大的client选取带来的奖励越大。

### [Week 61 - Jan 20, 2023 Teddy Xinyuan Chen]
**That Was Then, This Is Now: A Security Evaluation of Password Generation, Storage, and Autofill in Browser-Based Password Managers**　<br>
_Sean Oesch & Scott Ruoti_
- Research finds that app-based and extension-based password managers have improved security compared to five years ago, but residual vulnerabilities still exist.
- The paper is the first evaluation of password generation in password managers, and found several minor issues and a more serious problem where some generated passwords are vulnerable to online and offline attacks.
- The work is the most comprehensive evaluation of password manager security to date, studying the largest number of password managers and considering all three stages of the password manager lifecycle.
- Prior security evaluations of password managers in the literature are now five or more years old, and while many issues identified in these studies have been addressed, there are still problems such as unencrypted metadata, unsafe defaults, and vulnerabilities to clickjacking attacks.

【第63周----2023.2.3 高敏】
Lu B, Gan X, Yang L, et al. Geometer: Graph Few-Shot Class-Incremental Learning via Prototype Representation[C]//Proceedings of the 28th ACM SIGKDD Conference on Knowledge Discovery and Data Mining. 2022: 1152-1161.

这篇工作来自上海交通大学电子工程系的甘小莺教授团队2022年发表在KDD上的文章，针对图小样本类增量学习(GFSCIL)问题，提出了一种新颖方法——Geometer。模型通过寻找最近的类原型预测节点的标签，原型是度量空间(metric space)中表示类的向量。通过几何度量学习，动态调整节点类在度量空间中的原型表示，同时引入Teacher-student 知识蒸馏和有偏抽样，分别缓解增量学习中的灾难性遗忘和不平衡标注问题。在四个公共数据集上的实验表明，作者的模型性能明显优于最先进的基线。

【第64周----2023.2.12 阮辉】
Jun Li, Yumeng Shao, Kang Wei, Ming Ding, Chuan Ma, Long Shi, Zhu Han, H. Vincent Poor: Blockchain Assisted Decentralized Federated Learning (BLADE-FL): Performance Analysis and Resource Allocation. IEEE Trans. Parallel Distributed Syst. 33(10): 2401-2415 (2022)

区块链可以用于取代联邦学习中的中心聚合服务器.目前的区块链联邦学习中的区块链和参与联邦学习的用户独立,相当于服务器换成了一条区块链,也会有隐私泄漏的风险.目前的区块链联邦学习的工作缺乏对收敛性能和资源分配的考虑.本文做的工作是把挖矿任务也交给训练模型的用户,即用户即要训练模型又要进行挖矿.同时本文计算了改方法的收敛上界,并用实验结果接近上界.最优化了挖矿和训练两种行为的计算资源分配.同时考虑了lazy clients的情况,考虑了lazy client的存在对性能的影响.

【第65周----2023.2.17 叶波甸】
Xia, Xin, et al. "Self-supervised hypergraph convolutional networks for session-based recommendation." Proceedings of the AAAI conference on artificial intelligence. Vol. 35. No. 5. 2021.
会话是指在一个购物事件中购买了多个商品的交易，而session-based recommendation（SBR）侧重于通过使用实时用户来预测下一个商品。由于在这种情况下，用户个人基本信息通常是不可用的。Hypergraph提供了一种自然的方式来捕捉超越成对的关系，且它在SBR方面的潜力仍未被发掘。

文章的贡献如下：
* 提出了一种新型的双通道超图卷积网络，它可以通过超图建模来捕捉物品之间的配对关系。
* 创新性地将一个自我监督的任务整合到我们的网络训练中，以加强超图建模并改善推荐任务。
* 实验表明，文章提出的模型比最先进的基线具有压倒性的优势，并在基准数据集上取得了统计学上的重大改进。

### [Week 66 - Mar 5, 2023 Teddy Xinyuan Chen]

**GET /out: Automated Discovery of Application-Layer Censorship Evasion Strategies**

* Automated discovery of censorship evasion strategies.
* Focuses on application-layer censorship evasion.
* Applied to HTTP and DNS censorship in China, India, Kazakhstan.
* Discovered 77 unique HTTP and 9 DNS evasion strategies.
* Strategies easier to deploy than header-only counterparts.
