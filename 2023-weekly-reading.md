New passage in 2023!


### 【Week 1----2023.01.07 阮辉】
Jiayi Chen, Aidong Zhang: FedMSplit: Correlation-Adaptive Federated Multi-Task Learning across Multimodal Split Networks. KDD 2022: 87-96

本文的研究目的是对于多模态数据进行联邦学习时，参与的设备可能缺失一些模态数据，这就会出现不同结构的模型进行联邦学习的现象。
本文的贡献在于首次考虑了模态不一致导致的联邦学习问题，采用多任务学习的联邦学习范式来解决该问题。具体的解决方式是让模型一致的client进行联合训练模型，利用client的相似性来对模型聚合时的权重进行调整。为了达到更高效的每个联邦学习轮次的client选择，作者采用了强化学习方法Multi-armed Bandit来选取一部分client进行联邦学习训练。选取策略是越久没选取的client以及loss大的client选取带来的奖励越大。

### [Week 2 - Jan 20, 2023 Teddy Xinyuan Chen]
**That Was Then, This Is Now: A Security Evaluation of Password Generation, Storage, and Autofill in Browser-Based Password Managers**　<br>
_Sean Oesch & Scott Ruoti_
- Research finds that app-based and extension-based password managers have improved security compared to five years ago, but residual vulnerabilities still exist.
- The paper is the first evaluation of password generation in password managers, and found several minor issues and a more serious problem where some generated passwords are vulnerable to online and offline attacks.
- The work is the most comprehensive evaluation of password manager security to date, studying the largest number of password managers and considering all three stages of the password manager lifecycle.
- Prior security evaluations of password managers in the literature are now five or more years old, and while many issues identified in these studies have been addressed, there are still problems such as unencrypted metadata, unsafe defaults, and vulnerabilities to clickjacking attacks.

### 【Week 3----2023.2.3 高敏】
Lu B, Gan X, Yang L, et al. Geometer: Graph Few-Shot Class-Incremental Learning via Prototype Representation[C]//Proceedings of the 28th ACM SIGKDD Conference on Knowledge Discovery and Data Mining. 2022: 1152-1161.

这篇工作来自上海交通大学电子工程系的甘小莺教授团队2022年发表在KDD上的文章，针对图小样本类增量学习(GFSCIL)问题，提出了一种新颖方法——Geometer。模型通过寻找最近的类原型预测节点的标签，原型是度量空间(metric space)中表示类的向量。通过几何度量学习，动态调整节点类在度量空间中的原型表示，同时引入Teacher-student 知识蒸馏和有偏抽样，分别缓解增量学习中的灾难性遗忘和不平衡标注问题。在四个公共数据集上的实验表明，作者的模型性能明显优于最先进的基线。

### 【Week 4----2023.2.12 阮辉】
Jun Li, Yumeng Shao, Kang Wei, Ming Ding, Chuan Ma, Long Shi, Zhu Han, H. Vincent Poor: Blockchain Assisted Decentralized Federated Learning (BLADE-FL): Performance Analysis and Resource Allocation. IEEE Trans. Parallel Distributed Syst. 33(10): 2401-2415 (2022)

区块链可以用于取代联邦学习中的中心聚合服务器.目前的区块链联邦学习中的区块链和参与联邦学习的用户独立,相当于服务器换成了一条区块链,也会有隐私泄漏的风险.目前的区块链联邦学习的工作缺乏对收敛性能和资源分配的考虑.本文做的工作是把挖矿任务也交给训练模型的用户,即用户即要训练模型又要进行挖矿.同时本文计算了改方法的收敛上界,并用实验结果接近上界.最优化了挖矿和训练两种行为的计算资源分配.同时考虑了lazy clients的情况,考虑了lazy client的存在对性能的影响.

### 【Week 5----2023.2.17 叶波甸】
Xia, Xin, et al. "Self-supervised hypergraph convolutional networks for session-based recommendation." Proceedings of the AAAI conference on artificial intelligence. Vol. 35. No. 5. 2021.
会话是指在一个购物事件中购买了多个商品的交易，而session-based recommendation（SBR）侧重于通过使用实时用户来预测下一个商品。由于在这种情况下，用户个人基本信息通常是不可用的。Hypergraph提供了一种自然的方式来捕捉超越成对的关系，且它在SBR方面的潜力仍未被发掘。

文章的贡献如下：
* 提出了一种新型的双通道超图卷积网络，它可以通过超图建模来捕捉物品之间的配对关系。
* 创新性地将一个自我监督的任务整合到我们的网络训练中，以加强超图建模并改善推荐任务。
* 实验表明，文章提出的模型比最先进的基线具有压倒性的优势，并在基准数据集上取得了统计学上的重大改进。

### [Week 6 - Mar 5, 2023 Teddy Xinyuan Chen]

**GET /out: Automated Discovery of Application-Layer Censorship Evasion Strategies**

* Automated discovery of censorship evasion strategies.
* Focuses on application-layer censorship evasion.
* Applied to HTTP and DNS censorship in China, India, Kazakhstan.
* Discovered 77 unique HTTP and 9 DNS evasion strategies.
* Strategies easier to deploy than header-only counterparts.


### [Week 7, 2023/03/11  Min]

Yin N, Feng F, Luo Z, et al. Dynamic hypergraph convolutional network[C]//2022 IEEE 38th International Conference on Data Engineering (ICDE). IEEE, 2022: 1621-1634. 
- Introducing a novel **hypergraph-based architecture** for graph-structured data that can effectively capture dynamic changes in the graph structure over time.
- Proposing a **dynamic adaptation mechanism** that adjusts node and hyperedge weights in response to changes in the graph structure, thus allowing the model to adapt to changes without retraining.
- Demonstrating the effectiveness of the proposed model on several benchmark datasets, achieving state-of-the-art performance.

The proposed DHCN is a promising approach for learning from graph-structured data that can effectively model the dynamics and complexities of such data without the need for retraining.


### 【Week 10----2023.3.26 阮辉】
Zachary Garrett, Zhouyuan Huo, Sergei Shmulyian, Virginia Smith: On Large-Cohort Training for Federated Learning. NeurIPS 2021: 20461-20475

每次联邦学习的用户构成的队伍大小，并非越大越好。 本文讨论是这个队伍大小对联邦学习总的效果的影响。 本文发现:1.队伍太大会影响模型的泛化性。2. 队伍太大太大，并不会带来更好的公平性的提高。3. 队伍太大时带来的效果提升不明显. 4.队伍太大会使出现模型崩溃的可能性提高. 根据这些问题,本文给出了解决方案,比如选取变化的学习率和变化的队伍大小.

### [Week 11 - 4/8 Teddy Xinyuan Chen]
**Parameter-efficient fine-tuning of large-scale pre-trained language models**　<br>

https://www.nature.com/articles/s42256-023-00626-4

Key findings and innovations of this study:

- Proposed optimization and optimal control frameworks for parameter-efficient fine-tuning of large-scale pre-trained language models
- Conducted experiments to study efficiency of delta-tuning from memory and computation perspectives
- Studied zero-shot transferring performance of four delta-tuning methods using T5BASE
- Examined results of combining different delta-tuning methods

### 【Week ----2023.4.15 叶波甸】
Trautwein, Dennis, et al. "Design and evaluation of IPFS: a storage layer for the decentralized web." Proceedings of the ACM SIGCOMM 2022 Conference. 2022.
文章贡献:
1. 介绍了IPFS的设计和实现，详细说明了它如何大规模地发布和检索。
2. 提出了三种互补的测量方法，为IPFS网络的部署、使用和性能提供有利条件。由于没有单个实体操作整个IPFS，文章使用这些技术跨多个维度量化IPFS。并且文章公开了数据集和工具
3. 我们利用上述方法来评估IPFS的部署成功程度。文章发现，IPFS基础设施已经部署在超过2700个自治系统中，跨越464 k个IP地址。这覆盖了152个国家，其中大多数托管在美国和中国。文章进一步观察到客户的广泛使用，仅在一天内就从一个优势位置检索了710万个内容。
4. 最后，提出了一个对IPFS的性能评价，表明尽管IPFS中的内容检索比直接HTTP访问要慢，但对于许多用例，延迟仍然是合理的。例如，3/4的从欧洲检索到的时间不到2秒。这包括查找内容主机和获取一个0.5 MB的文件。为了提高性能，文章展示了如何引入网关caching可以大大减少检索延迟，76 %的请求在250 ms以下被服务。

### 【Week ----2023.5.04 阮辉】
Zachary Garrett, Zhouyuan Huo, Sergei Shmulyian, Virginia Smith: On Large-Cohort Training for Federated Learning. NeurIPS 2021: 20461-20475

大模型不断取得耀眼的成绩并飞速发展，Chat-GPT的出现更是证明了这一点.训练大模型的开销非常大：训练GPT3-175B需要3.6K Petaflops-days，在AWS云服务中消耗这么多算力需要400万美元.目前SOTA的训练大模型的方法局限于高速和同质化（fast, homogeneous）的数据中心网络.目前有一些分布式训练模型的方法，分布式训练可以大大减少成本（能耗成本，HVAC指空调调节系统）开销.但是目前的分布式训练研究只是局限于数据并行（data parallelism），但大模型还需要模型并行，因为参数超出了单个机器的能力上限.本文研究的是在异质化的网络环境中（低带宽，高延迟）有效地进行大模型分布式训练。提出一种先进的排序算法，将大模型计算任务最优化排序进行处理，最小化成本.
详细可见https://blog.csdn.net/weixin_42649288/article/details/130490481?spm=1001.2014.3001.5502


### 【Week ----2023.5.13 叶波甸】
Xu, Yang, et al. "Adaptive control of local updating and model compression for efficient federated learning." IEEE Transactions on Mobile Computing (2022)
在网络边缘产生的数据可以通过利用边缘计算（EC）的范式进行本地处理。在边缘计算的帮助下，联邦学习（FL）已经成为在本地分布式数据上进行分布式机器学习的一种实用和流行的方法。然而，联邦学习面临着三个关键的挑战，即资源约束、系统异质性和边缘计算的上下文动态，为了解决这些挑战，文章提出了一种训练效率高的FL方法，称为FedLamp，通过在资源受限的EC系统中通过优化资源中的局部更新频率和模型压缩率来实现。
文章贡献:
1. 文章设计了一个高效的FL方法:FedLamp，整合了对本地更新和模型压缩的自适应控制，从而更好的克服资源受限的边缘系统中的系统异构性和上下文动态。
2. 文章理论上分析了模型收敛率并获得了本地更新频率和模型压缩率的收敛上界。在此基础上，我们提出了一种控制算法，该算法自适应地确定不同边缘节点的不同和适当的局部更新频率和模型压缩比，从而降低等待时间，提高训练效率。
3. 通过广泛的仿真和实验实验，对FedLamp的性能进行了评价。评价结果表明，与基线相比，FedLamp在达到测试精度约为52%的时候，可降低63%的流量开销和完成时间。


### 【Week ---- 2023.5.27 高敏】
Cai, L., Chen, Z., Luo, C., Gui, J., Ni, J., Li, D., & Chen, H. (2021, October). Structural temporal graph neural networks for anomaly detection in dynamic graphs. In Proceedings of the 30th ACM international conference on Information & Knowledge Management (pp. 3747-3756).
提出一种动态图上异常连边检测的方法StrGNN，该方法重点关注目标节点的子图变化，因此首先对每张时序图提取k-hop子图结构，然后采用图池化操作学习到对应子图的embedding，然后利用GRU来融入时序信息，最后对连边异常与否进行二分类预测。
文章贡献：
1. 提出一种动态图上异常连边检测的方法StrGNN;
2. StrGNN是一种端到端学习的方法，该方法重点捕获子图结构的变化；
3. 所提方法在6个benchmark数据集上进行了试验验证并优于SOTA。

### 【Week ---- 2023.6.11 阮辉】
Shohreh Deldari, Daniel V. Smith, Hao Xue, Flora D. Salim: Time Series Change Point Detection with Self-Supervised Contrastive Predictive Coding. WWW 2021: 3124-3135

首次利用对比学习解决时间序列突变点检测问题，motivation在于目前的CPD问题的方法需要专门的特征设计，缺少通用性。本文利用对比学习对时间序列进行encoding，利用embedding feature之间的相似性来量化突变概率。当相似性差异超出临界值将视为chang point。突变点问题的特殊之处在于label可以取决于和真正突变点的时间间隔，当时间间隔较小时，这样的时间点也可以被认为突变点。本文值得学习之处在于将调参作为一个contribution，并采用了大量的case study。

### 【Week ----2023.6.17 叶波甸】
Chen, Tianwen, and Raymond Chi-Wing Wong. "Handling information loss of graph neural networks for session-based recommendation." Proceedings of the 26th ACM SIGKDD International Conference on Knowledge Discovery & Data Mining. 2020.
会话(session)推荐：预测用户在一段相对较短的时间（会话）会接触哪些商品。因为用户的会话记录是按时间排列的，所以过去很多方法是基于序列推荐方法来进行预测。
随着图神经网络的兴起，最近有一些工作是将会话记录构建成图来建模商品之间的跳转关系，本文主要是针对过去的方法进行优化，去解决之前使用图神经网络时的存在的信息损失问题。
文章的贡献：
1. 首先确定了基于GNN的基于会话的推荐方法中的两个信息丢失问题，包括有损会话编码问题和无效的远程依赖问题快进捕获问题。
2. 提出了一种无损编码方案，将会话转换为有向多图，以及一个使用GRU聚合传播信息的EOPA层。
3. 为了解决无效的长期依赖捕获问题，提出了一个SGAT层，它利用注意机制有效地沿着快捷连接传播信息。
4. 通过结合这两种解决方案，建立了一个不存在信息丢失问题的GNN模型，并且在三个公共数据集上的性能都优于现有的方法。

### 【Week ---- 2023.7.2 高敏】
You J, Du T, Leskovec J. ROLAND: graph learning framework for dynamic graphs[C]//Proceedings of the 28th ACM SIGKDD Conference on Knowledge Discovery and Data Mining. 2022: 2358-2366.

1. GNNs have been successfully applied to many real-world static graphs. However, the success of static graphs has not fully translated to dynamic graphs due to the limitations in model design, evaluarion setttings, and training strategies. 
2. This paper proposed ROLAND, an effectively graph representation learning framework for real-world dynamic graphs. The core idea is to view the node embeddings at different GNN layers as hierarchical node states and then recurrently update them over time. The authors also introduce a live-update evaluation setting for dynamic graphs that mimics real-world use ceses. Finally, they propose a scalable and efficient training approach for dynamic GNNs via incremental training and meta-learning.
3. Experiments over 8 different graph datasets on future link prediction tasks. Models built using the ROLAND framework achieve on average 62.7% relative mean reciprocal rank (MRR) improvement over SOTA baselines. Meanwhile, ROLAND can easily scale to dynamic graphs with 56 million edges.


### 【Week ---- 2023.7.16 叶波甸】
Wang, Weixu, et al. "Location Privacy-aware Service Migration against Inference Attacks in Multi-user MEC Systems." IEEE Internet of Things Journal (2023).

本文提出了一种针对多用户MEC系统的多用户位置隐私感知服务迁移算法，该算法旨在在保护用户位置隐私的同时最小化服务响应延迟攻击来自对手的位置推理攻击。

 - 提出了一种新的基于熵的位置隐私度量方法，它基于敌手对用户位置的不确定性，准确地测量了位置隐私泄露的风险。
 - 提出了一种针对多用户MEC系统的位置隐私感知服务迁移策略，其中考虑了服务响应延迟和用户位置隐私泄漏的风险。将问题转换为一个部分可观察的马尔可夫决策过程（POMDP），以找到每个用户的最优服务迁移决策。
 - 提出了一种多智能体Soft Actor-Critic（MASAC）算法，考虑了用户间资源竞争，以学习每个用户的分散位置隐私感知服务迁移决策。
 - 基于北京中真实用户移动轨迹（GeoLife dataset) 的实验表明，提出的算法相对于基线算法，服务响应延迟和位置隐私泄露风险方面具有优越的性能。

### 【Week ---- 2023.08.06 Min】
Jahani, E., Fraiberger, S. P., Bailey, M., & Eckles, D. Long ties, disruptive life events, and economic prosperity. Proceedings of the National Academy of Sciences, 2023, 120(28), e2211062120.

Main Findings of this paper: (Facebook comment datasets->graph & random forest model and binscatter regression model)
=> A long tie is potentially a source of information not as directly available through any other contact, therefore individuals with structurally diverse networks ought to have an informational advantage;
=> Our measure of tie strength allows us to clarify that it is long ties and stronger long ties (rather than weak ties per se) that are particularly associated with prosperity;
=> Our results suggest that tie strength and length should be treated as conceptually distinct dimensions, each with its own links to economic prosperity;
=> The experiences from these major disruptions are similar in the sense that they expose individuals to diverse communities, require them to form new ties with others who are different than their old network;
=> The tendency to form long ties is not only a matter of innate personality but also life experiences.

### 【Week ---- 2023.8.13 阮辉】
Kunchang Li, Yali Wang, Yizhuo Li, Yi Wang, Yinan He, Limin Wang, Yu Qiao: Unmasked Teacher: Towards Training-Efficient Video Foundation Models. ICCV 2023.


### 【Week ---- 2023.08.20 Min】
Tian S, Dong J, Li J, et al. SAD: Semi-Supervised Anomaly Detection on Dynamic Graphs. IJCAI, 2023.

=> This paper presents a method for anomaly detection in dynamic networks. The basic model framework is composed of two part: a graph-based model for node embeddings, and a anomaly score predictor to get the anomaly score values. 

=> This work focuses on how to learn time information and utilize unlabelled nodes better. To this end, the authors propose a memory bank to store the updated anomaly score and design a deviation loss for the similarity of node representations distribution and their predicted anomaly score distribution. What's more, the authors map the predicted acomaly scores as presudo node labels, and then utilize them with the labelled nodes together to train the basic model again iteratively.

=> Experiment results show the superiority of their model and they also have an ablation study to validate each module of this work. According to the results provided, the contribution of the memory bank is the most.

### 【Week ---- 2023.09.03 Bodian】
Wu, Jinze, et al. "Hierarchical personalized federated learning for user modeling." Proceedings of the Web Conference 2021.

这篇文章从用户建模这个场景出发，提出了当前用户数据受到General Data Protection Regulation (GDPR)的约束，无法聚合到一起进行用户建模。因此很自然的联想到使用联邦学习去解决这个问题，但是当前传统的联邦学习在该场景下面临以下挑战：
数据异构性：非独立同分布
隐私异构性：即不同类型的数据对隐私保护的要求不一样
模型异构性：用户浏览的物品数量的不同会导致物品空间的大小有所不同，因此从本地数据生成的用户模型在结构上自然会有所不同。
为了解决以上问题，文章提出了Hierarchical Personalized Federated Learning (HPFL) 框架用于联邦场景下用户建模。
与传统的FL流程相比，在客户端阶段存在一个两阶段的任务。在第一阶段，HPFL的客户端通过隐私异质性来定义数据中的层次信息，即公共信息和私人信息。还相应的设计了公有组件和私有组件。在第二阶段，文章提出了一种细粒度的个性化更新策略，根据局部用户模型和全局模型，将相应的组件加权融合到新的局部模型中。即服务器对从客户端接收到的组件执行差异化的组件聚合策略，公有组件直接聚合，将私有组件的draft生成全局的private component而无需对齐表征。

### 【Week ---- 2023.09.16 Bodian】
Sun, Mingchen, et al. "Gppt: Graph pre-training and prompt tuning to generalize graph neural networks." Proceedings of the 28th ACM SIGKDD Conference on Knowledge Discovery and Data Mining. 2022.
1. 为了解决图神经网络在监督训练中的训练目标差距问题，作者引入了GPPT ( Graph Pre-training and Prompt Tuning) 范式，提高了图神经网络的性能和效率。
2. 作者提出了一种 prompting function，将独立的节点转化为令牌对，通过任务令牌和结构令牌的组合重新将下游节点分类转化成了链接预测问题。这个设计有助于缩小预训练和下游任务之间的训练目标差距。
3. 通过在八个基准数据集和两个下游应用上进行广泛的实验，文章得出了结论，表明GPPT在各种训练策略中表现最佳，包括监督学习、联合训练和传统的迁移学习。在少样本图分析问题中，GPPT平均提高了4.29%的性能，并将微调时间成本节省了4.32倍。

### 【Week ---- 2023.09.27 Min】
Zhao T, Liu Y, Neves L, et al. Data augmentation for graph neural networks. In the Proceedings of the AAAI Conference on Artificial Intelligence. 2021, 35(12): 11015-11023.
1. 这篇论文提出一种针对图结构的图增强方法。所关注的视角是：类内连边和类间连边对最终下游任务的效果影响；
2. 这篇论文所提方法的核心是：通过链路预测方法尽可能增加类内边减少类间边，然后在修改图基础上进行下游节点分类任务。作者提出两种方式：GAug-M和GAug-O以满足两种不同场景：其中前者不支持inference，也就是说，当图发生变化时，我们需要重新计算连边概率然后修改图结构，再进行下游任务；而后者是一种端到端的学习方式，因此支持inference。后者的核心思路和前者是一样的，不过在具体实现过程中将修改图结构这里采用Gumbel-Softmax进行了采样，以支持梯度计算和反向传播；
3. 这篇论文在常见数据集Cora,CiteSeer, PPi, BlogCatalog, Flicker以及Air-USA上进行了验证，证明了研究思路“增加类内边减少类间边”确实有助于节点分类任务；
4. 唯一的不足是：需要先知道，至少一部分label才能做，也就是说，需要先知道类别，才能进行决策（增删边）。

### 【Week ---- 2023.10.24 Yufei】
Wenger, Emily, et al. "Finding Naturally Occurring Physical Backdoors in Image Datasets." Advances in Neural Information Processing Systems 35 (2022): 22103-22116.

Background
- Deep learning models for computer vision (CV) are known to be vulnerable to a variety of attacks. 
- One powerful class of attacks is backdoor attacks, where models trained on corrupted (poisoned) data produce specific, attacker-chosen mis-classifications on images containing special “trigger” patterns.

Contribution
- Development of techniques to identify natural backdoor triggers and their poisonable class subsets (e.g. natural backdoor datasets) in open-source, multi-label object datasets 
- Extensive evaluation of identified natural backdoors, validating that they are effective and exhibit the behaviors expected in physical backdoor attacks 

Goal + basic insight
- This paper describes our efforts to create a tool to address this challenge and make the study of physical backdoors more accessible to the research community. 
- Our insight is that of the many public CV datasets widely available today, some are likely to contain numerous images containing two or more co-located objects. If we can efficiently identify these multi-object images, they could potentially be qualitatively similar to physical triggers explored by prior work. 

Find + relabel
- They could be relabeled to mark one object as a poison trigger for misclassification of another, e.g. relabeling all images of a table with a pencil on it from “table” to “chair” is equivalent to training a physical backdoor with “pencil” as a trigger. If successful, this methodology could extract ready-made poison training datasets for physical backdoors from existing images in widely used datasets, with minimal effort.

### 【Week ---- 2023.10.28 Min】
Huang, Y., Wang, L., Zhang, F., & Lin, X. (2023, April). Unsupervised graph outlier detection: Problem revisit, new insight, and superior method. In Proceedings of the 39th International Conference on Data Engineering (ICDE), 2023, 2565-2578.
1.近年来，无监督异常检测在图数据领域成为了一个备受关注的研究方向。这种方法的核心目标是在图中发现两种主要类型的异常值：结构异常和背景（上下文环境）异常。然而，许多现有研究工作通常依赖注入异常数据集进行实验。然而，我们的研究发现，目前广泛使用的异常数据注入方法存在严重的数据泄漏问题。正是基于这种数据泄漏现象，一个相对简单的方法才能够在异常值检测方面实现卓越性能。

2.此外，我们还注意到，在不同的异常数据注入设置下，大多数算法的性能会出现下降。另一个主要问题是均衡地检测这两种异常值类型，然而，现有研究并未充分考虑这一点。

3.为了解决这些问题，我们深入分析了异常数据注入方法导致数据泄漏问题的根本原因，这也是推动无监督图异常检测领域的重要一环。我们提出了一个平衡模型，用于检测结构异常，从而解决了现有算法在不同异常数据注入设置下性能下降的问题。此外，我们还引入了一种基于方差和属性重构的异常检测框架，以进一步提高异常检测的效果。

### 【Week ---- 2023.11.04 Ruan】
Gruver N, Finzi M, Qiu S, et al. Large Language Models Are Zero-Shot Time Series Forecasters.NeurIPS, 2023.
时间序列预测与其他序列建模问题（如文本、音频或视频）类似，但有两个特别的挑战。不同于视频或音频通常具有一致的输入规模和采样率，聚合的时间序列数据集通常包含来自截然不同来源的序列，有时还包含缺失值。时间序列预测的常见应用，如天气或金融数据，需要从只含有一小部分可能信息的观察结果中进行外推，这使得精确的点预测几乎不可能，并使得不确定性估计尤为重要。尽管大规模预训练已成为训练大型视觉和文本神经网络的关键元素，使得性能可以直接随数据可用性扩展，但预训练通常不用于时间序列建模，在这一领域中，没有共识的无监督学习目标，且大型、统一的预训练数据集并不容易获得。与其他利用LLM骨干结构的方法不同，作者的方法完全是零样本（zero-shot）的，不需要微调。与PromptCast不同，作者展示了LLMs可以直接用作预测器，而无需添加任何文本或提示工程，只要我们仔细地预处理数值本身。作者的方法仅依赖于LLM推断一般序列中模式的能力，并不特定于英语或任何其他语言

### 【Week ---- 2023.11.11 Ye】
Bi, Wendong, et al. "Predicting the silent majority on graphs: Knowledge transferable graph neural network." Proceedings of the ACM Web Conference 2023. 2023.
现实中图的结构通常存在节点特征不完整、标签难获取、知识不完整、分布转移的问题.
根据data-hungry程度的不同，节点可以分为两类：
**vocal node:** 特征与标签丰富
**silent node**：特征与标签很少
具体例子：
社交网络预测政治立场的时候，政客/名人-vocal node，普通群众-silent node； 
预测公司财务风险；公开财务信息的公司-vocal node， 不公开财务信息的公司-silent node
**具有以上两种状态的节点的图被称为 VS-Graph.**
传统的GNN无法直接解决在VS-Graph上的预测问题:
1. data distribution shift 问题在vocal node和silent node之间存在，使得直接在两类节点上进行训练的效果会比较差；
2. 特征缺失缺失的问题无法由传统的特征补全策略解决；
因此文章提出：Knowledge Transferable Graph Neural Network (KTGNN)，一个用于学习 silent node 表征的方法，主要自适应地从vocal node中迁移知识.
文章主要考虑 特征补全（DAFC)、信息传递(DAMP)、最终分类器(DTC) 这三方面.
与现有工作的区别：现有工作主要是学习领域不变的特性；而这篇工作想把分类器的参数从vocal domain传递到silent domain，而不是专注于捕获领域不变表示

### 【Week ---- 2023.11.18 Yufei】
"Particle Video Revisited: Tracking Through Occlusions Using Point Trajectories" Adam W. Harley, Zhaoyuan Fang, and Katerina Fragkiadaki Carnegie Mellon University

**Version 1**

8 frames at a time

This gives the model some robustness to occlusions, since it can use frames before and after occlusions to estimate the missing parts of the trajectory

**Version 2**

(1) the temporal field of view is only 8 frames, meaning that the method cannot survive occlusions which are longer than this timespan
- PIPs is locked to the temporal field of view that it is trained with, due to the use of the MLP-Mixer in the iterative stage
- a fixed-width temporal field of view, set to 8 in PIPs. We propose to replace the MLP-Mixer with an 8-block 1D Resnet, doing convolutions across time
- Each residual block consists of two convolution layers with kernel size 3, with instance normalization and ReLU. At the final block, the receptive field is 35 timesteps.

(2) the model relies entirely on the first-frame appearance of the target, making correspondence difficult across appearance changes
-  when computing local correlations for frame t, we use the estimated trajectory to extract new features at fixed temporal offsets from this timestep, such as {t − 2, t − 4}

### 【Week ---- 2023.11.22 Min】
Liu S, Ying R, Dong H, et al. Local augmentation for graph neural networks[C]//International Conference on Machine Learning. PMLR, 2022: 14054-14072.
- This paper proposed a local augmentation method for GNNs. The motivation is designed for nodes with lower degree values.
- This paper utilize the CVAE model to generate the enhanced node features conditioned on the central node and the local structures within a graph.
- The proposed method has evaluated its' performance on several baseline datasets and their performance is more better.


### 【Week ---- 2023.12.8 Bodian】
Chen, Gaode, et al. "Win-win: a privacy-preserving federated framework for dual-target cross-domain recommendation." Proceedings of the AAAI Conference on Artificial Intelligence. Vol. 37. No. 4. 2023.
文章出了P2FCDR，一个用于双目标跨域推荐的隐私保护联邦框架；
目标是在不共享原始交互数据的同时，提高这两个领域的推荐性能。不区分源域或目标域，每个域的状态任务都在一个统一的框架中执行。
1. 采用联邦学习机制,使原始数据保存在本地,只同步更新后的模型参数。设计点对点的网络拓扑结构,避免第三方的参与。
2. 利用正交映射矩阵学习跨域之间的嵌入转换,并在传输前利用局部差分隐私技术扰动用户嵌入,进一步保护隐私。
3. 提出基于门控选择向量的嵌入融合方法,根据域内和跨域用户嵌入的相似性,提取对目标域高度相关的特征级信号,避免负迁移。
4. 在每个域内根据推荐损失更新参数,并同步对应的正交映射矩阵。

### 【Week ---- 2023.12.13 Min】
Wei, T., You, Y., Chen, T., Shen, Y., He, J., & Wang, Z. (2022). Augmentations in hypergraph contrastive learning: Fabricated and generative. Advances in Neural Information Processing Systems, 35, 1909-1922.
1) This paper proposed 7 domain knowledge-based augmentation strategies for hypergraphs;
2) This paper combined the generation learning and contrastive learning together for hypergraphs;
3) Extensive experiments on 13 datasets show the performances of different augmentations on node classification task. The generation augmentation performs better.