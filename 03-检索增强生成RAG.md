# CS329Z Lecture 3：检索增强生成（RAG）、检索算法与 Agentic RAG

> 本讲涵盖课程项目的评测先行原则、原始 RAG 的潜变量概率框架、文本表示与切块组织、经典索引与检索算法（ANN / HNSW / BM25 / DPR / RRF），以及 Agentic RAG 架构与三层故障诊断方法。

---

## 1. 项目与检索动机

### 项目要从可评测问题开始

无论是探索 Agent 在成本、延迟与安全性上的权衡、研究提示注入与工具报错下的鲁棒性、设计面向特定代码库的编程助手，还是构建自动解析课程大纲并写入日历的个人助理，单次跑通的演示（Demo）都不足以作为工程依据。在搭建复杂架构前，应尽早明确四件事：

1. **任务定义**：系统要解决什么具体问题；
2. **测试数据**：评测样本从何而来；
3. **成功标准**：满足哪些条件才算通过；
4. **量化手段**：选用代码评分器（Code Graders）、LLM 裁判（LLM-as-Judge）还是人工评估来度量基线（Baselines）与失败模式。

### 检索为什么帮助生成

与其依赖模型把所有知识硬记在权重参数里，不如在回答问题时按需（Just-in-time）提供最相关的参考资料。外部检索为生成模型带来两项核心收益：

1. **动态可更新性**（Dynamic）：当公司政策调整、代码库变更或新邮件到达时，只需更新外部索引，不必重新训练或微调模型权重。
2. **可解释与可核查性**（Interpretable & Verifiable）：模型可以附带指向检索原文的引用（Citations），方便用户或下游校验程序核对事实，从而降低幻觉风险。

### DrQA、REALM 与 DPR 的脉络

现代 RAG 源于开放域问答（Open-Domain QA）经典的「检索器—阅读器（Retriever-Reader）」框架：

- **DrQA**（Chen et al., 2017）：面对“1933 年华沙有多少居民讲波兰语？”这类问题，先用基于稀疏词频的 TF-IDF 检索器从维基百科全集中召回前 $K$ 篇候选文档（$f(D, Q) \to P_1, \dots, P_K$），再用在 SQuAD 上训练的双向 RNN 阅读器抽取答案片段（833,500）。
- **REALM**（Guu et al., 2020）与 **DPR**（Karpukhin et al., 2020）：将检索器从固定词频统计升级为基于 BERT 的可学习稠密向量检索（Dense Passage Retrieval），实现语义层面的匹配。
- **RAG**（Lewis et al., 2020）：将稠密检索器 DPR 与序列到序列生成模型 BART 端到端结合，确立了「检索增强生成」范式。

---

## 2. 原始 RAG 模型

### 把文档当作潜变量

在 Lewis et al.（2020）的原始 RAG 概率框架中，给定用户输入 $x$，检索到的相关文档段落 $z$ 被建模为**潜变量**（Latent Variable）。系统由两个概率组件构成：

1. **检索器**（Retriever）$p_\eta(z \mid x)$：给定查询 $x$，返回最相关的前 $K$ 个文档段落及其概率分布；
2. **生成器**（Generator）$p_\theta(y_i \mid x, z, y_{1:i-1})$：以查询 $x$、检索段落 $z$ 及已生成前缀为条件，逐 Token 预测输出答案 $y$。

生成完整答案 $y$ 时，模型在 Top-$K$ 检索候选集上对潜变量 $z$ 做边际化求和（Marginalization）——按每篇文档的相关概率，对其生成答案的概率加权汇总。

### RAG-Sequence 与 RAG-Token

按边际化发生的粒度不同，原始 RAG 分为两种变体：

- **RAG-Sequence（序列级边际化）**：假设整段回答 $y$ 由同一篇文档支撑。先对每篇候选文档 $z$ 独立计算完整序列的生成概率，再在序列层面加权求和：

  $$p_{\text{RAG-Sequence}}(y \mid x) \approx \sum_{z \in \text{top-}k(p(\cdot \mid x))} p_\eta(z \mid x) \prod_{i=1}^{N} p_\theta(y_i \mid x, z, y_{1:i-1})$$

- **RAG-Token（词元级边际化）**：允许模型在生成同一回答的不同 Token 时动态参考不同文档。预测每个 Token $y_i$ 时都对所有候选文档边际化求和，再将各步概率连乘：

  $$p_{\text{RAG-Token}}(y \mid x) \approx \prod_{i=1}^{N} \sum_{z \in \text{top-}k(p(\cdot \mid x))} p_\eta(z \mid x) \, p_\theta(y_i \mid x, z, y_{1:i-1})$$

两种变体对应不同的多文档综合场景：当答案完整落在单篇文档中时，序列级一致性更好；当一句话的前半部分来自文档 A、后半部分需要结合文档 B 时，Token 级混合则具备跨文档拼接的灵活性。

### DPR 与 BART 的组合

具体实现上，检索器采用双编码器架构：

$$p_\eta(z \mid x) \propto \exp\!\left(\mathbf{d}(z)^\top \mathbf{q}(x)\right)$$

其中文档编码器 $\mathbf{d}(z) = \text{BERT}_d(z)$ 离线编码全部知识库文档，查询编码器 $\mathbf{q}(x) = \text{BERT}_q(x)$ 实时编码用户问题，再经**最大内积搜索**（Maximum Inner Product Search, MIPS）找出得分最高的 $K$ 个段落。生成器将 $x$ 与 $z$ 拼接后送入编码器—解码器模型 **BART**。

训练时直接最小化目标答案的负边际对数似然 $\sum_j -\log p(y_j \mid x_j)$，无需人工标注“应该检索哪篇文档”，即可端到端微调查询编码器与生成器。

![Lewis et al. (2020) 原始 RAG 端到端架构：基于 DPR 与 MIPS 检索文档潜变量并经 BART 边际化生成](images/lecture-03/p14.webp)

---

## 3. 表示、切块与组织

### Embedding 的不同粒度

高质量向量检索的前提是选择合适的**稠密向量表征**（Embeddings）。不同编码器覆盖的语义粒度如下：

| 向量类型 | 代表模型 | 单个向量表征的对象 | 适用场景 |
| :--- | :--- | :--- | :--- |
| **静态词向量**（Static Word） | word2vec, GloVe | 词表中的独立词型（不区分上下文） | 早期词汇相似度匹配 |
| **上下文化词元向量**（Contextual Token） | BERT, RoBERTa | 特定句中语境下的单个 Token | 命名实体识别、序列标注、ColBERT 晚期交互 |
| **段落/文本块向量**（Passage / Chunk） | Sentence-BERT, DPR, E5, BGE | 整段文本或文档切块（Chunk） | 主流 RAG 稠密向量检索 |
| **多模态共享空间向量**（Multimodal） | CLIP, SigLIP | 文本或图像（映射至同一向量空间） | 跨模态图文检索 |
| **图结构向量**（Graph） | node2vec, GNN Encoders | 图中的节点或关系边 | 知识图谱与社交网络检索 |

在段落检索中，每个文档切块会被映射为固定维度向量，并通过**余弦相似度**（Cosine Similarity）或**向量内积**（Inner Product）度量查询与切块的匹配程度。

### Chunking 的边界与元信息

无法把一本几百页的手册压成单个向量，因此**文档切块**（Chunking）是索引构建的第一步：

- **固定大小切块**（Fixed-size Chunking）：通常取 100–500 Tokens 为一块，并保留 **10%–20% 的滑动窗口重叠**（Overlap）。块过小会丢失上下文背景，块过大则会把多个无关主题混入同一向量、稀释关键信号；重叠窗口用于避免关键句子恰好在边界处被截断（例如前一块止于 `"The project milestone is due Week 6, Thursday"`，后一块起于 `"11:59pm. Late days may not be applied..."`）。
- **语义与结构切块**（Semantic / Structure Chunking）：按 Markdown 标题、章节、自然段落或语义断点切分，保证逻辑单元完整，同时附带所属章节标题、文档 ID 与更新时间等元数据。

### Contextual Retrieval（上下文增强检索）

即使按自然段落切分，脱离全文的孤立段落仍常出现指代不明的问题。课件中的典型反例如下：

> **用户查询**：“ACME 公司在 2023 年第二季度的营收增长率是多少？”
>
> **原始切块**：“该公司营收较上一季度增长了 3%。”

若只对原始切块建索引，文本中既没有“ACME 公司”，也没有“2023 年 Q2”，向量检索和关键词检索都很难召回它。

Anthropic 提出的**上下文增强检索**（Contextual Retrieval）的做法很直接：建索引时将整篇文档与当前切块一并交给语言模型，生成一句简短的背景前缀（例如：“摘自 ACME 公司 2023 年 Q2 SEC 财报；2023 年 Q1 营收为 3.14 亿美元。”），拼接到切块开头后再做向量化与 BM25 索引。实验表明，结合 Contextual Embeddings 与 Contextual BM25 能大幅降低检索失败率。

![Contextual Retrieval 预处理流水线：利用 LLM 为每个切块生成全文背景前缀并同步构建向量与词法索引](images/lecture-03/p28.webp)

### Late Chunking（晚期切块）

Contextual Retrieval 需要为每个切块额外调用一次生成模型，并增加索引 Token 数。**晚期切块**（Late Chunking, Günther et al., 2024）提供了免生成前缀的替代方案——先全文编码，再按区间池化：

1. 用支持长上下文的双向编码器（如长上下文 Embedding 模型）一次性编码**整篇完整文档**，依靠全局自注意力让每个 Token 向量自然吸收全文语境（包括前文出现的公司名与财报季度）；
2. 再按切块的起止 Token 边界，对对应区间内的 Token 向量做均值池化（Mean Pooling），得到各切块的最终向量。

两者目标一致而路径不同：Late Chunking 在长上下文编码器的表征内部注入全文语境，无额外生成开销；Contextual Retrieval 则显式生成文本前缀，可同时增强向量检索与词法检索。

![传统切块（Naive Chunking）与晚期切块（Late Chunking）对比：先全文编码再区间池化以保留跨块语境](images/lecture-03/p30.webp)

### RAPTOR

当用户提出跨整篇长文档的全局问题时（例如针对《灰姑娘》全书提问“这个故事的核心主题是什么？”或“她是如何迎来美好结局的？”），单靠底层零散切块很难拼出全局脉络。**RAPTOR**（Sarthi et al., 2024）通过自底向上构建层次化摘要树来应对这类查询：

1. 将原始文档切块作为叶子节点并计算向量；
2. 对节点向量聚类（Clustering），用 LLM 为每个簇生成高层摘要；
3. 对摘要再次编码、聚类并生成更高层摘要，递归构建至根节点；
4. 检索时同时在所有层级中搜索——局部细节问题命中底层叶子切块，宏观主题问题命中高层聚类摘要节点。

![RAPTOR 层次化树状索引架构：对底层切块递归执行向量聚类与 LLM 摘要以同时支持细粒度与全局检索](images/lecture-03/p32.webp)

### GraphRAG

面向跨多篇文档梳理实体关联与全局结构的查询，微软提出的 **GraphRAG**（Edge et al., 2024）用 LLM 从语料库中抽取实体（Entities）与关系（Relationships）构建知识图谱，再借由图社区发现算法（如 Leiden 算法）将紧密关联的实体划分为多层级社区（Communities），并预先生成社区摘要报告，从而支持跨实体多跳推理与全局总结。

---

## 4. 索引与检索算法

### Exact Search 与 ANN

当文档库包含 $N$ 个 $d$ 维切块向量时，最直接的**精确最近邻搜索**（Exact Search / Brute-force Scan）需逐一计算查询与全部 $N$ 个向量的内积，单次查询时间复杂度为 $O(N \cdot d)$。当 $N$ 达到数百万乃至上亿规模时，暴力扫描无法满足实时交互要求。

工业界普遍采用**近似最近邻搜索**（Approximate Nearest Neighbor, ANN），以极小的召回损失换取数量级的加速，主流路线分为三类：

- **倒排文件索引**（IVF, Inverted File Index）：先用 K-Means 将向量空间划分为多个聚类中心（Centroids），查询时仅扫描距离最近的少数几个簇；
- **乘积量化**（PQ, Product Quantization）：将高维浮点向量拆分为多个子向量并量化为短编码，大幅压缩内存占用并加快距离估算；
- **分层可导航小世界图**（HNSW, Hierarchical Navigable Small World）：目前最主流的高性能内存图索引。

### HNSW 的插入与搜索

**HNSW** 的导航机制类似“高铁—城际—地铁”的分层交通网：

- **多层图结构**：第 $0$ 层（最底层）包含全部 $N$ 个向量节点，连接密集；往上各层按指数衰减概率随机抽样保留少量节点，越靠顶层节点越稀疏、连边跨越的距离越远。
- **贪心搜索**：查询从顶层入口节点出发，在当前层贪心地跳向距查询更近的邻居；抵达当前层局部最近点后下降一层继续精调，直至在第 $0$ 层找到 Top-$k$ 最近邻。平均仅需约 $O(\log N)$ 次跳转。
- **构图防陷机制**：插入新节点时随机决定其最高可达层级，在每一层不仅连接最近的 $M$ 个邻居，还按启发式规则保留跨簇长距离连边，避免贪心搜索陷入局部孤岛。

![HNSW 分层可导航小世界图的多层贪心搜索示意：从稀疏顶层粗粒度跃迁逐层下降至底层精调](images/lecture-03/p37.webp)

### BM25 的组成

即便稠密向量检索已经很成熟，基于倒排索引（Inverted Index）的词法检索算法 **BM25**（Best Matching 25）在工程实践中依然是核心基线。

给定包含词元 $q_1, \dots, q_n$ 的查询 $Q$ 与文档 $D$，BM25 的相关性打分由三部分组成：

$$\text{score}(D, Q) = \sum_{i=1}^{n} \text{IDF}(q_i) \cdot \frac{f(q_i, D) \cdot (k_1 + 1)}{f(q_i, D) + k_1 \cdot \left(1 - b + b \cdot \frac{|D|}{\text{avgdl}}\right)}$$

1. **逆文档频率 $\text{IDF}(q_i)$**：衡量词元 $q_i$ 在语料库中的稀有度。`"the"`、`"email"` 等高频常见词权重极低，而特定项目代号、人名或错误码等稀有词权重很高。
2. **词频饱和**（Term Frequency Saturation，由 $k_1$ 控制，通常取 $1.2 \sim 2.0$）：传统 TF-IDF 中词频 $f(q_i, D)$ 呈线性增长，把关键词堆砌 50 次的文档得分会是出现 5 次文档的 10 倍。在 BM25 的分式 $\frac{f \cdot (k_1 + 1)}{f + k_1 \cdot (\dots)}$ 中，当 $f \to \infty$ 时该项渐近收敛于上界 $k_1 + 1$，防止单个词的堆砌主导总分。
3. **文档长度归一化**（Length Normalization，由 $b \in [0, 1]$ 控制，通常取 $0.75$）：长文档词数多，更容易偶然命中查询词。比值 $\frac{|D|}{\text{avgdl}}$ 将当前文档长度 $|D|$ 与语料库平均长度 $\text{avgdl}$ 对比：文档长于均值时分母惩罚项增大，从而拉平长短文档的评分基准。

### BM25 公式与版本差异

![BM25 核心特性可视化：经典与 Lucene 变体 IDF 曲线对比（左）及不同 k1 下的词频饱和效应（右）](images/lecture-03/p42.webp)

代码实现 BM25（如 HW1 第 3 题）时，需要留意 $\text{IDF}(q_i)$ 的两种常见变体：

- **经典 Robertson–Spärck Jones 原始形式**（课件展示形式）：

  $$\text{IDF}_{\text{classic}}(q_i) = \ln \frac{N - n(q_i) + 0.5}{n(q_i) + 0.5}$$

  其中 $N$ 为文档总数，$n(q_i)$（即 $\text{df}$）为包含词元 $q_i$ 的文档数。当一个词出现在超过半数文档中（$n(q_i) > N / 2$）时，真数小于 $1$，计算出的 IDF 为**负数**。

- **Lucene / 现代工程非负形式**（HW1 采用的标准形式）：

  $$\text{IDF}_{\text{Lucene}}(q_i) = \ln\!\left(1 + \frac{N - n(q_i) + 0.5}{n(q_i) + 0.5}\right)$$

  真数加 $1$ 后，任意词元的 IDF 均严格非负。工程实现与单元测试中，需严格对齐规范指定的 IDF 公式与分词器。

### DPR 的训练

BM25 完全依赖字面词元重叠（Word-overlap）：若用户搜索 `"Who is the bad guy in Lord of the Rings?"`，而原文写的是 `"Sauron is the main antagonist..."`，因 `"bad guy"` 与 `"antagonist"` 无字面交集，BM25 得分为零。

**DPR**（Dense Passage Retrieval, Karpukhin et al., 2020）使用两个独立的 BERT 编码器分别将问题与段落映射到低维稠密空间，并以对比学习（Contrastive Loss）训练：拉近问题 $q$ 与正样本段落 $p^+$ 的内积，推远其与负样本 $p^-$ 的距离。

DPR 效果的关键在于**负样本构造**：除复用同批次内其他问题的正样本作为免费负样本（**In-batch Negatives**）外，还额外引入 **BM25 难负样本**（BM25 Hard Negatives）——即字面与问题高度重合（BM25 分数高）、但实际不含正确答案的段落。这迫使编码器超越浅层关键词匹配，学习深层语义判别。

### 命中与排序指标

评估检索器时，需按场景区分两类核心指标。设测试查询集为 $Q$，查询 $q$ 的真实相关文档集为 $R_q$，检索器返回的前 $k$ 篇文档为 $\text{Top}_k(q)$：

1. **命中与召回指标**（不敏感于前 $k$ 名内部顺序）：
   - **$\text{Hit}@k$（命中率）**：前 $k$ 个结果中**至少包含一篇**相关文档的查询占比：

     $$\text{Hit}@k = \frac{1}{|Q|} \sum_{q \in Q} \mathbb{I}\!\left[R_q \cap \text{Top}_k(q) \neq \emptyset\right], \qquad \text{Failed}@k = 1 - \text{Hit}@k$$

   - **$\text{Recall}@k$（召回率）**：前 $k$ 个结果找回的相关文档占该查询**全部相关文档**的平均比例：

     $$\text{Recall}@k = \frac{1}{|Q|} \sum_{q \in Q} \frac{|R_q \cap \text{Top}_k(q)|}{|R_q|}$$

2. **顺序敏感指标**（排位越靠前权重越高）：
   - **$\text{MRR}@k$（平均倒数排名，Mean Reciprocal Rank）**：关注**第一篇**相关文档出现的排位 $\text{rank}_q$（若前 $k$ 名中无相关文档，该项倒数记为 $0$）：

     $$\text{MRR}@k = \frac{1}{|Q|} \sum_{q \in Q} \frac{1}{\text{rank}_q}$$

   - **$\text{nDCG}@k$（归一化折损累计增益）**：当文档具有多级相关度得分 $\text{rel}_{q,i}$ 时，按位置对数折损累加 $\text{DCG}_q@k$，再除以理想最优排序下的 $\text{IDCG}_q@k$ 归一化：

     $$\text{DCG}_q@k = \sum_{i=1}^{k} \frac{\text{rel}_{q,i}}{\log_2(i + 1)}, \qquad \text{nDCG}_q@k = \frac{\text{DCG}_q@k}{\text{IDCG}_q@k}$$

### DPR 实验的适用边界

Karpukhin et al.（2020）的实验显示，仅需约 1,000 对问答训练样本，微调后的 DPR 即可在开放域问答的 Top-$k$ 准确率上超越 BM25，并在 Natural Questions、TriviaQA 等 5 个数据集中的 4 个上显著领先。不过在训练样本极少且高度依赖专有名词精确匹配的数据集（如 SQuAD）上，BM25 依然具备很强竞争力。

![DPR 随训练样本规模增长的 Top-k 检索准确率曲线：仅约 1,000 对问答即可超越 BM25 基线](images/lecture-03/p48.webp)

### Hybrid Search 与 RRF

BM25 擅长精确匹配专有名词、产品编号、错误码与罕见字面词，稠密向量检索擅长捕捉同义替换与语义改写，因此最稳健的工程方案是将两者结合做**混合检索**（Hybrid Search）。

但 BM25 的得分无固定上界（可从 $0$ 到 30 以上），而向量余弦相似度落在 $[-1, 1]$，两者量纲不同，直接加权求和往往需要针对数据集反复调参。工程上广泛采用免调参的**倒数排名融合**（Reciprocal Rank Fusion, RRF）：忽略原始分数，仅按文档 $d$ 在各检索器 $r \in R$ 返回列表中的位次 $\text{rank}_r(d)$ 融合：

$$\text{RRF}(d) = \sum_{r \in R} \frac{1}{k + \text{rank}_r(d)} \qquad (\text{通常取常数 } k = 60)$$

常数 $k = 60$ 平滑了头部排名的极端差异，使在多个检索器中均排在前列的文档稳居榜首，同时保留单边检索器排在第一名的强匹配结果。

---

## 5. Agentic RAG 与失败分析

### 谁决定查什么和何时停止

传统 RAG 流水线只执行单次检索：无论问题难易，固定查一次 Top-$k$、塞进上下文生成答案即结束。但在多跳任务中（例如 HW1 第 4 题的邮件问答：“负责 Foxglove 项目的那位经理，他的备用审批人是谁？”），第一轮检索只能查出“负责 Foxglove 项目的经理是 Alice”，必须基于第一轮结果再发起第二轮查询“Alice 的备用审批人”才能得出答案。

**Agentic RAG** 将检索器封装为 Agent 循环中的可调用动作（Action），把三项决策权交给模型：

1. **是否需要检索**（When to retrieve）：常识问题直接作答，缺少事实证据时才触发检索；
2. **如何构造与改写查询**（What query to issue）：将复杂问题拆解为精准子查询，首轮未命中时换用同义词或根据新实体追查；
3. **何时停止检索**（When to stop）：判断已收集证据是否足够作答，或在达到预算上限（如最多 3 次检索）时终止循环。

### Self-RAG

**Self-RAG**（Asai et al., 2024）在词表中引入特殊的控制与自省词元（Reflection Tokens），训练单个语言模型在生成过程中自主完成“按需检索—自我评估—生成回答”的闭环：模型先生成 `Retrieve` 决定是否触发检索；读入候选段落后，依次生成 `IsRel`（段落是否相关）、`IsSup`（生成内容是否有证据支撑）与 `IsUse`（整体回答是否有用）等自省评分，在解码阶段自动过滤无关噪声并保证事实可溯源。

![Self-RAG 工作流：模型通过自省词元自主决策是否检索，并并行评估片段相关性、证据支撑度与有用性](images/lecture-03/p57.webp)

### CRAG 与 Search-R1

针对多步检索的鲁棒性问题，主要有两条代表性路线：

- **纠错式 RAG**（CRAG, Yan et al., 2024）：引入轻量级检索评估器（Retrieval Evaluator）为召回文档的相关性置信度打分，按置信区间触发三类动作——高分（Correct）则精炼提取关键句；低分（Incorrect）则舍弃原结果并转向外部网页搜索；居中（Ambiguous）则结合两者。

  ![CRAG 纠错式检索架构：依据轻量检索评估器的置信度分级触发知识精炼、外部网页搜索或混合策略](images/lecture-03/p58.webp)

- **强化学习训练搜索策略**（Search-R1, Jin et al., 2025）：不依赖手工编写启发式重搜规则，而是直接在多轮搜索交互环境中，以最终答案是否正确的可验证奖励（RLVR），通过强化学习端到端优化模型的 `<think> ... <search> query </search> <information> ... </information> ... <answer>` 推理与搜索轨迹。

### 三层故障诊断

当 RAG 或 Agentic RAG 给出错误答案时，不要急于盲目修改提示词，而应按**检索端**、**阅读端**与**循环端**三层逐级排查：

| 故障层级 | 典型失败模式 | 现象与机理 | 工程排查与修复策略 |
| :--- | :--- | :--- | :--- |
| **检索端**（Retrieval-side） | 1. 召回上限（Recall Ceiling）<br>2. 索引过期（Stale Index）<br>3. 权限越界（Permission Leak） | 关键证据不在返回的 Top-$k$ 中；文档已更新但旧向量未刷新；检索出当前用户无权查看的机密文档。 | 单独评测检索器的 $\text{Recall}@k$；采用 BM25 + 稠密向量的 RRF 混合检索；在索引层强制绑定文档 ACL 权限过滤与版本时间戳。 |
| **阅读端**（Reader-side） | 1. 中间迷失（Lost in the Middle）<br>2. 相似干扰（Distraction）<br>3. 证据冲突（Evidence Conflict） | 正确文档虽在 Top-$k$ 中，但位于长上下文中部被忽略；被字面相似但对象不同的干扰文档误导；新旧政策同时进入上下文引发混淆。 | 引入 Reranker 缩减送入 LLM 的文档数并将高置信文档置于首尾；切块中显式保留文档发布日期与生效状态（Contextual Retrieval）。 |
| **循环端**（Loop-side） | 1. 误差累积（Compounding Error）<br>2. 缺乏终止规则（No Stopping Rule）<br>3. 提示注入（Prompt Injection） | 第一跳抽错实体导致后续检索全偏；反复用相同关键词死循环耗尽预算；被检索文档夹带的恶意指令劫持。 | 强制设定最大搜索步数（如 `max_searches=3`）与重复查询拦截；对检索出的外部文本做严格的上下文边界隔离，仅将其视为不可信证据。 |

---

## 原课程阅读清单与导读

- [Lewis et al. "Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks." NeurIPS (2020).](https://arxiv.org/abs/2005.11401)
  导读：理解原始 RAG 将检索文档视作潜变量的概率生成框架（RAG-Sequence 与 RAG-Token），厘清参数化记忆与非参数化外部知识库协同工作的基本范式。
- [Karpukhin et al. "Dense Passage Retrieval for Open-Domain Question Answering." EMNLP (2020).](https://arxiv.org/abs/2004.04906)
  导读：掌握双编码器（Bi-Encoder）稠密检索与批内负采样（In-batch Negatives）的对比学习训练方法，理解语义向量检索如何弥补 BM25 词面精确匹配的语义鸿沟。
- [Khattab & Zaharia. "ColBERT: Efficient and Effective Passage Search via Contextualized Late Interaction over BERT." SIGIR (2020).](https://arxiv.org/abs/2004.12832)
  导读：学习词元级多向量表示与延迟交互（Late Interaction / MaxSim）机制，理解 ColBERT 如何在保留交叉编码器细粒度匹配精度的同时，实现可离线索引的高速检索。
