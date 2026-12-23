# AI 面试模拟：数据采集与建模案例全集

Dec 23, 2026 · @Amanda

## 怎么用这份文档 + 五步答题框架

每个案例都用同一个五步框架回答。面试官真正考的是思路是否严谨，不是你背了多少模型。先读框架，再逐个案例朗读练习，最好对着手机录音计时，每个案例主答案控制在 3 到 5 分钟。

1. **Frame the problem（定义问题）：** Translate the business goal into an ML task (classification, regression, ranking, generation) and name the success metric before anything else.
2. **Collect the data（采集数据）：** Sources, label definition, key features, volume, then proactively raise data quality, leakage, class imbalance, privacy and bias.
3. **Model（建模）：** Start with a defensible baseline, then explain when and why you would escalate to something more complex.
4. **Justify the choice（为何选它）：** Argue from constraints: data volume, interpretability, latency, cost, regulatory exposure.
5. **Evaluate and deploy（评估上线）：** Offline metrics, A/B test, monitoring for drift, a feedback loop and a retraining cadence.

**开场一句话模板：** “Before I jump into models, let me make sure I understand the business objective and how we’d measure success.” 这句话会让面试官立刻觉得你成熟、有架构师思维。

**你的三张王牌：** 统计硕士（validation 设计、bias-variance、leakage）、25 年 IT 经验（数据管道、SQL、生产系统）、LLM Engineering 证书（RAG、QLoRA、Agents）。每个答案至少打出其中一张。

## 开场：Tell me about yourself

面试第一题几乎一定是自我介绍。目标是 60 到 90 秒，把"数据背景"直接接到"AI 岗位"上，让后面的案例题顺理成章。

**Interviewer:** Let’s start with a brief introduction. Tell me about your background and why you’re interested in this AI role.

**Candidate (model answer):** “I’ve spent roughly twenty-five years in information technology, first as a software developer and later as a solutions architect, most recently at Boeing. Throughout that career the common thread has been data: designing pipelines, writing a great deal of SQL, building analytical reporting in Power BI, and making sure that downstream decisions rested on trustworthy information. Academically, I hold a B.S. in Computer Science, an M.S. in Statistics, and an MIT certificate in Big Data Analytics, so the statistical foundations of machine learning, things like experimental design, inference and validation, are second nature to me. More recently I completed an intensive LLM engineering program covering retrieval-augmented generation, QLoRA fine-tuning and agentic systems, and I’ve been building hands-on projects with those techniques. What draws me to this role is the opportunity to combine rigorous statistical thinking with modern AI tooling and put models into production where they deliver measurable value.”

**Interviewer (follow-up):** You were an architect. Why move toward hands-on modeling now?

**Candidate:** “Candidly, the part of my work I’ve always found most rewarding is building and debugging real systems. Architecture gave me a valuable perspective on scalability, integration and governance, and I bring that with me. But the current wave of AI rewards people who can both reason about a model statistically and ship it reliably, and that intersection is exactly where I want to contribute.”

**小贴士：** 不要主动提年龄或"退休"。用 “I bring a production-minded perspective” 来把资历变成优势。被问到为什么离开 Boeing，可以说 “I took time to retool deliberately for the AI era.”

## Case 1：客户流失预测（Customer Churn）

这是最经典的题，几乎每家公司都会问某种变体。它考的是你会不会定义 label、防 leakage、以及把预测变成业务行动。

**Interviewer:** We’re a subscription streaming company. Leadership wants to reduce churn. What data would you collect, how would you model it, and why?

**Candidate:** “Before choosing a model, I’d like to pin down two definitions. First, what counts as churn: an explicit cancellation, or thirty days of inactivity? Second, what action will the business take with a prediction, for example a retention offer? That determines whether we optimize for recall or precision.

Assuming churn means cancellation within the next thirty days, and the action is a targeted discount, I’d frame this as binary classification with a fixed prediction window.

For data, I’d assemble four families of features from a snapshot date:

- **Engagement:** viewing hours over the last 7, 30 and 90 days, trend of those hours, days since last login, number of distinct titles watched.
- **Account and billing:** plan tier, tenure, payment failures, recent price changes, promotional history.
- **Customer experience:** support tickets, buffering or playback errors, device mix.
- **Content affinity:** whether favorite genres have recently lost titles.

The label is whether the customer cancels in the thirty days after the snapshot. Critically, every feature must be computed strictly from data available before the snapshot date. Otherwise we introduce leakage, for instance a ‘cancellation survey opened’ field that only exists because the customer is already leaving.

For modeling, I’d start with regularized logistic regression as an interpretable baseline, then move to gradient-boosted trees such as XGBoost or LightGBM, which usually win on tabular data because they capture nonlinear interactions, handle missing values natively and train quickly.

I’d evaluate with PR-AUC and recall at a fixed budget, say the top 10 percent riskiest customers we can afford to contact, because churn is typically imbalanced and plain accuracy would be misleading.”

**Interviewer (probe):** Churn is maybe 3 percent of customers. How do you handle the imbalance?

**Candidate:** “First, I’d choose metrics that are robust to imbalance, PR-AUC rather than accuracy. Second, I’d use class weights or `scale_pos_weight` in XGBoost rather than aggressive oversampling, which can distort probabilities. If the business needs calibrated probabilities, for expected-value calculations, I’d apply isotonic or Platt calibration afterward. And I’d tune the decision threshold to the retention budget rather than defaulting to 0.5.”

**Interviewer (probe):** How would you validate it?

**Candidate:** “With a time-based split, never a random one. I’d train on, say, January through June snapshots and validate on July and August. Random splits leak future behavior into training and produce optimistic numbers that collapse in production.”

**Interviewer (probe):** The model says a customer will churn. Does that mean we should give them a discount?

**Candidate:** “Not necessarily, and this is an important distinction. A churn model predicts risk; it doesn’t tell us who will respond to the offer. Some high-risk customers will leave regardless, and some would have stayed anyway, so a discount is wasted on them. The more rigorous approach is uplift modeling, estimating the causal effect of the treatment, ideally trained on data from a randomized experiment. A pragmatic first step is to run an A/B test on the risk-ranked population and measure incremental retention.”

**Interviewer (probe):** How do you know it’s working after launch?

**Candidate:** “I’d monitor three layers: model metrics on newly matured labels, input drift using population stability index on key features, and the business KPI, incremental retention versus a holdout group. I’d schedule monthly retraining and trigger an earlier retrain if drift crosses a threshold.”

**中文要点：**

- **Prediction window / snapshot date（预测窗口 / 快照日）：** 一定要讲，这是区分高手的地方。
- **Leakage（数据泄露）：** 举一个具体例子，比如取消问卷字段。
- **Uplift modeling（增量建模）：** 讲出"风险 ≠ 可挽回"，面试官会眼前一亮。
- **Time-based split（按时间切分）：** 你的统计背景在这里最有说服力。

## Case 2：信用卡欺诈检测（Fraud Detection）

这题考极度不平衡、实时延迟、label 延迟，以及"抓错人"的成本。

**Interviewer:** You’re at a bank. Design a system to flag fraudulent card transactions in real time.

**Candidate:** “I’d start by clarifying the operating constraints, because they dominate the design. What’s the latency budget, perhaps under 100 milliseconds per authorization? And what happens on a flag: an outright decline, a step-up verification via text message, or a queue for analyst review? Each has a very different cost of a false positive.

Fraud is usually well below 1 percent of transactions, so this is a severely imbalanced binary classification problem, and the business metric is essentially expected dollar loss: fraud dollars missed plus the cost of friction on legitimate customers.

For data, I’d collect:

- **Transaction attributes:** amount, merchant category, channel (card-present or online), country, time of day.
- **Behavioral velocity features:** number of transactions in the last 1 minute, 1 hour and 24 hours; amount relative to the cardholder’s typical spend; distance from the previous transaction location divided by elapsed time.
- **Device and network signals:** device fingerprint, IP reputation, whether this device has been seen on the account before.
- **Entity relationships:** merchants or devices shared across many flagged accounts, which hints at organized rings.

Labels come from chargebacks and confirmed fraud reports, which arrive weeks later. That label delay matters both for training and for monitoring.

For the model, I’d use gradient-boosted trees as the primary scorer because they’re accurate on tabular data, fast at inference, and explainable with SHAP values, which compliance teams and adverse-action requirements often demand. I’d keep a rules layer in front of it for known patterns and regulatory blocks, and I’d add an unsupervised anomaly detector, such as an isolation forest, to surface novel attack patterns the supervised model has never seen labeled.”

**Interviewer (probe):** Why not a deep learning model?

**Candidate:** “Deep sequence models can add value when you model a cardholder’s full transaction history, and large issuers do use them. But for a first production system, boosted trees give most of the lift with far lower latency, simpler infrastructure and much better explainability. I’d only escalate if a well-tuned boosted model plateaued and an offline experiment showed a material gain in dollars saved, not just in AUC.”

**Interviewer (probe):** How do you choose the threshold?

**Candidate:** “I’d make it cost-sensitive. If a missed fraud costs on average $250 and a false decline costs, say, $15 in lost interchange and customer goodwill, the optimal threshold is where the marginal expected costs balance. In practice I’d use tiers: very high scores decline, a middle band triggers step-up authentication, and the rest pass. That middle band dramatically reduces friction.”

**Interviewer (probe):** Fraudsters adapt. How does the model keep up?

**Candidate:** “Fraud is adversarial, so concept drift is expected, not exceptional. I’d retrain frequently, weekly if the label pipeline supports it, monitor score distributions and feature drift daily, and feed analyst decisions back as fast, if noisy, labels. I’d also keep a small random holdout of unflagged traffic for review, so we can estimate the fraud we’re missing rather than only the fraud we catch.”

**中文要点：**

- **Label delay（标签延迟）：** chargeback 要几周才回来，主动提出来很加分。
- **Velocity features（频率特征）：** 欺诈题的灵魂，一定要举例。
- **Cost-sensitive threshold（按成本定阈值）：** 用金额算，展示你的统计和商业头脑。
- **Explainability（可解释性）：** 银行有合规要求，SHAP 是标准答案。

## Case 3：零售需求预测（Demand Forecasting）

时间序列题。考的是层级结构、季节性、外部变量、以及怎么用误差指标说服业务方。

**Interviewer:** A grocery chain with 400 stores wants to forecast daily demand for each product at each store, so they can reduce waste and stockouts. Walk me through your approach.

**Candidate:** “Let me clarify the decision this forecast feeds. If it drives replenishment orders, the forecast horizon matches the supplier lead time, perhaps 3 to 14 days, and the cost of error is asymmetric: perishables wasted on one side, lost sales on the other. That asymmetry will shape both the loss function and the metric.

The task is regression over a large hierarchy, potentially millions of store-item series, many of them sparse with lots of zero-sale days.

For data, I’d gather:

- **Historical sales:** daily units by store and item, ideally two or more years to capture yearly seasonality.
- **Inventory and stockout flags:** essential, because a day with zero sales due to an empty shelf is censored demand, not true zero demand.
- **Price and promotions:** current price, discount depth, flyer or display placement.
- **Calendar:** day of week, holidays, paydays, school schedules, local events.
- **External signals:** weather, which matters enormously for categories like ice cream and soup.
- **Store and product attributes:** store size, region, category, shelf life.

For modeling, I’d establish simple baselines first: seasonal naive, meaning same day last week, and exponential smoothing. Any sophisticated model must beat these convincingly.

My primary model would be a single global gradient-boosted model, LightGBM, trained across all series with lag features, rolling means, calendar and price features. A global model shares statistical strength across items, so sparse products benefit from patterns learned on popular ones, and it’s operationally far simpler than maintaining millions of individual ARIMA models.

For the cost asymmetry, I’d forecast quantiles rather than just the mean, for example the 80th percentile for high-margin, long-shelf-life items and closer to the median for perishables, so the replenishment system can set order quantities to a target service level.”

**Interviewer (probe):** What metric would you report?

**Candidate:** “I’d avoid plain MAPE because it explodes on low-volume and zero-sale days. I’d use WAPE, the weighted absolute percentage error, at the aggregate level for business communication, pinball loss for the quantile forecasts, and ultimately the downstream metrics: waste percentage and stockout rate in a pilot.”

**Interviewer (probe):** How would you validate a forecasting model?

**Candidate:** “With rolling-origin backtesting: train up to week t, forecast the next horizon, roll forward, and repeat across many cutoffs, including holiday periods. That gives a realistic estimate of error and its variance, and it guards against tuning to one lucky period.”

**Interviewer (probe):** When would you consider a deep learning model?

**Candidate:** “Models such as Temporal Fusion Transformers or DeepAR can help with very long histories, rich covariates or probabilistic forecasts at scale. Recently there are also pretrained time-series foundation models worth benchmarking. But in published forecasting competitions, well-engineered gradient-boosted models have been extremely hard to beat, so I’d only switch if a backtest showed a clear improvement in the business metric.”

**中文要点：**

- **Censored demand（被截断的需求）：** 缺货时卖出 0 不代表没人要，这一点非常加分。
- **Global model（全局模型）：** 一个模型学所有商品，比几百万个 ARIMA 好维护。
- **Quantile forecast（分位数预测）：** 把不对称成本讲清楚。
- **Rolling-origin backtest（滚动回测）：** 时间序列的标准验证方法。

## Case 4：推荐系统（Recommendation System）

推荐题考的是两阶段架构（召回 + 排序）、隐式反馈、冷启动和线上实验。你的架构师背景在这题特别好用。

**Interviewer:** We run an e-commerce site with 5 million products. Design a system that recommends products on the home page.

**Candidate:** “First I’d clarify the objective. Are we optimizing for click-through, purchases, revenue, or longer-term engagement? Optimizing purely for clicks tends to surface clickbait, so I’d propose purchases or revenue per session as the north-star metric, with click-through and diversity as guardrails.

With 5 million items, we can’t score everything per request within a reasonable latency, so I’d use the standard two-stage architecture: candidate generation, which narrows millions of items to a few hundred, followed by a ranking model that orders those few hundred precisely.

For data, I’d collect:

- **Implicit feedback:** impressions, clicks, add-to-cart, purchases, dwell time. Impressions matter because an item shown but not clicked is a useful negative signal.
- **User features:** recent browsing and purchase history, category affinities, location, device, recency and frequency of visits.
- **Item features:** category, price, brand, text description, images, popularity, inventory status.
- **Context:** time of day, season, current session behavior.

For candidate generation, I’d combine several sources: collaborative filtering such as matrix factorization or a two-tower embedding model, item-to-item similarity based on co-purchase, and a popularity or trending source. Embeddings let us retrieve candidates quickly with approximate nearest-neighbor search.

For ranking, I’d begin with gradient-boosted trees using rich user-item cross features, a strong and interpretable baseline. As the system matures, a deep ranking model such as a wide-and-deep or DLRM-style network can learn feature interactions at scale.”

**Interviewer (probe):** How do you handle new users and new products?

**Candidate:** “That’s the cold-start problem. For new users, I’d lean on contextual and popularity-based recommendations, possibly a short onboarding preference prompt, and update quickly from session clicks. For new items, content-based features, text and image embeddings, let the two-tower model place them in embedding space before any interactions exist. I’d also reserve a small share of slots for exploration, a bandit approach, so new items get enough exposure to gather feedback.”

**Interviewer (probe):** Offline metrics look great but the A/B test is flat. Why might that be?

**Candidate:** “Several plausible reasons. Offline evaluation is biased by the old system’s exposure, since we only observe feedback on items it chose to show. The offline metric, say recall at 10, may not correlate with revenue. There may be novelty or position effects, or the test lacked statistical power. I’d check the power calculation, segment the results, and consider counterfactual evaluation techniques like inverse propensity scoring to reduce exposure bias.”

**Interviewer (probe):** What about fairness or filter bubbles?

**Candidate:** “I’d monitor catalog coverage and diversity, and add re-ranking rules that cap repetition of the same brand or category. Popularity bias can starve smaller sellers, which may matter to the business strategically.”

**中文要点：**

- **Two-stage: retrieval + ranking（召回 + 排序）：** 一定要画出这个结构，面试官最想听。
- **Implicit feedback（隐式反馈）：** 点击、加购、停留时间，没有用户评分。
- **Cold start（冷启动）：** 新用户用热门和上下文，新商品用内容 embedding。
- **Exposure bias（曝光偏差）：** 解释为什么离线好、线上不好，非常体现统计功底。

## Case 5：LLM 客服助手（RAG Customer Support Assistant）

这是现在 AI 岗位最常见的题，也正好是你 Udemy 证书的主场。重点讲 RAG vs fine-tuning 的取舍、怎么评估、怎么防幻觉。

**Interviewer:** Our support team answers thousands of tickets a day about our software product. We’d like an AI assistant that drafts answers. What data do you need, how would you build it, and why that approach?

**Candidate:** “I’d start by scoping the risk. Will the assistant reply to customers directly, or draft answers for human agents to approve? I’d strongly recommend the draft-for-agent mode initially. It delivers value immediately, keeps a human accountable, and every agent edit becomes training and evaluation data.

The success metrics would be agent handle time, the percentage of drafts accepted with minimal edits, customer satisfaction, and, critically, a factual accuracy rate measured on a labeled evaluation set.

For data, I’d collect:

- **Knowledge sources:** product documentation, help-center articles, release notes, known-issue lists, internal runbooks.
- **Historical tickets:** questions paired with the final resolved answers, plus resolution codes and satisfaction scores, which show what good answers look like.
- **Metadata:** product version, customer plan tier, language, so retrieval can filter to what applies to this customer.
- **Governance inputs:** personally identifiable information must be redacted before anything is indexed or used for tuning, and access controls must ensure the assistant only retrieves documents the requesting agent is entitled to see.

For the architecture, I’d choose retrieval-augmented generation as the core. Documents are split into chunks, embedded, and stored in a vector index. At query time we retrieve the most relevant chunks, ideally with hybrid search, combining keyword matching (BM25) with semantic embeddings, then rerank them with a cross-encoder, and pass the top passages to the LLM with instructions to answer only from the provided context and to cite its sources.”

**Interviewer (probe):** Why RAG rather than fine-tuning the model on our documentation?

**Candidate:** “Because they solve different problems. RAG supplies knowledge; fine-tuning shapes behavior. Our documentation changes with every release, and with RAG an update is simply re-indexing a document, with no retraining. RAG also gives citations, so agents can verify claims, and it confines answers to approved sources, which reduces hallucination. Fine-tuning bakes knowledge into weights, where it goes stale and can’t be traced.

That said, fine-tuning has a place. If we need the model to adopt our tone, follow a strict answer template, or handle domain jargon more reliably, a parameter-efficient method such as QLoRA lets us adapt an open-weight model cheaply on a single GPU, using historical high-quality answers. So my plan would be RAG first, and add a light QLoRA fine-tune only if evaluation shows style or format problems that prompting can’t fix.”

**Interviewer (probe):** How do you evaluate an LLM system? There’s no single accuracy number.

**Candidate:** “I’d evaluate the retriever and the generator separately, because failures have different causes.

- **Retrieval:** on a labeled set of questions with known relevant documents, measure recall at k and mean reciprocal rank. If the right passage isn’t retrieved, no model can answer correctly.
- **Generation:** groundedness or faithfulness (is every claim supported by the retrieved context?), answer correctness against a reference, and completeness.
- **Method:** a golden set of a few hundred real tickets reviewed by senior agents, supplemented by LLM-as-a-judge scoring calibrated against those human ratings.
- **Online:** draft acceptance rate, edit distance between the draft and the sent answer, and handle time in an A/B test.

I’d also run this evaluation suite as a regression test whenever we change the prompt, the chunking strategy or the model.”

**Interviewer (probe):** What if a customer asks something the documentation doesn’t cover?

**Candidate:** “The assistant should say so rather than improvise. I’d set a retrieval-confidence threshold: if the top passages score below it, the system responds that it couldn’t find an answer and routes the ticket to a human. Those gaps are valuable too; I’d log them as a backlog of missing documentation.”

**Interviewer (probe):** How would you make it an agent rather than only a question-answering tool?

**Candidate:** “I’d give the model a small set of well-defined tools, for example looking up a customer’s subscription status or checking an outage dashboard, with read-only permissions first. Any action with consequences, such as issuing a refund, would require human confirmation. I’d log every tool call for auditability and evaluate agent trajectories, not just final answers.”

**中文要点：**

- **RAG 提供知识，fine-tuning 塑造行为：** 这句话背下来，是整题的核心。
- **Hybrid search + reranking（混合检索 + 重排）：** 体现你懂 RAG 的工程细节。
- **分开评估检索和生成：** recall@k、groundedness、LLM-as-a-judge。
- **QLoRA：** 主动提，说明你知道什么时候需要它、什么时候不需要。
- **PII redaction（隐私脱敏）+ access control（权限）：** 企业面试官很在意。

## Case 6：预测性维护（Predictive Maintenance）

这题最能用上你的 Boeing 背景。考的是传感器时间序列、稀有故障、生存分析，以及误报和漏报的代价。

**Interviewer:** An airline wants to predict component failures, say hydraulic pumps, before they happen, so maintenance can be scheduled rather than reactive. How would you approach it?

**Candidate:** “Having worked in the aerospace environment at Boeing, I’d begin by respecting the safety and regulatory context: the model supports maintenance planning, it never overrides mandated inspections. The practical decision is whether to replace or inspect a component at the next scheduled maintenance window. So I’d frame the question as: what’s the probability this component fails within the next N flight hours or N cycles, where N covers the interval to the next opportunity?

For data, I’d assemble:

- **Sensor telemetry:** pressure, temperature, vibration, flow rate, sampled at high frequency during flight phases.
- **Operational context:** flight hours, cycles, routes, ambient conditions, takeoff weight.
- **Maintenance records:** past removals, repairs, part serial numbers, technician notes, which may need text mining.
- **Failure labels:** confirmed failures and unscheduled removals, carefully distinguished from removals where the part turned out to be fine.

Raw telemetry is too granular, so I’d engineer features per flight: rolling means, variance, trends, peak values, and deviations from fleet baselines for comparable aircraft and routes. Degradation usually appears as a slow drift or rising variance before failure.

For the model, I see two complementary framings. A classification model, gradient-boosted trees again, predicting failure within the next window, is simple and works well with the planning decision. Alternatively, survival analysis, using a Cox proportional hazards model or a survival forest, estimates remaining useful life and naturally handles censoring, meaning components that were removed or are still flying without ever failing. I’d start with the classification model for its directness and explore survival models to give planners a full risk curve.”

**Interviewer (probe):** Failures are extremely rare. What then?

**Candidate:** “Several strategies. Pool data across the fleet and across similar part numbers to increase positive examples. Use anomaly detection, such as an autoencoder trained on healthy behavior, to flag unusual sensor patterns even without many failure labels. Lean on physics-informed features from engineers, because domain knowledge compensates for scarce labels. And evaluate with metrics focused on the positive class, like precision at the alert volume maintenance can actually handle.”

**Interviewer (probe):** What’s the cost of a false positive versus a false negative here?

**Candidate:** “A false negative, missing a failure, can cause an aircraft-on-ground event costing tens of thousands of dollars per day, plus cascading delays. A false positive means replacing a healthy part early, wasting part life and labor. The negative is usually far costlier, so I’d tune toward high recall, but I’d present the trade-off curve to maintenance leadership and let them choose the operating point, since alert fatigue erodes trust if engineers are flooded with false alarms.”

**Interviewer (probe):** How do you get engineers to trust the model?

**Candidate:** “Explain each alert, showing which sensors and trends drove the score, validate it on historical failures they remember, and start in shadow mode, where the model makes predictions without influencing decisions, so we can compare its warnings to what actually happened.”

**中文要点：**

- **Censoring（删失数据）：** 生存分析的关键词，你是统计硕士，一定要讲。
- **Remaining useful life（剩余寿命）：** 维护题的标准术语。
- **Shadow mode（影子模式）：** 先只预测不干预，建立信任。
- **Domain context：** 主动提 Boeing 和安全法规，这是别人没有的优势。

## Case 7：视觉缺陷检测（Computer Vision Defect Detection）

图像题考的是标注成本、迁移学习、数据增强，以及部署在工厂边缘设备上的限制。

**Interviewer:** A manufacturer inspects circuit boards visually by hand. They’d like a model that flags defective boards from camera images on the production line. How would you design it?

**Candidate:** “I’d start with the operating requirements. What’s the line speed, which determines the inference latency? Is the model replacing inspectors or routing suspicious boards to them? And which defect types matter most: missing components, solder bridges, scratches? A missed critical defect that ships to a customer is far costlier than re-inspecting a good board, so recall on critical defects is the primary metric.

For data, I’d collect:

- **Images:** from the actual production cameras, under the real lighting and angles, because models trained on clean lab photos often fail on the line.
- **Labels:** defect present or absent, defect type, and ideally bounding boxes or segmentation masks for localization, produced by experienced inspectors with a clear labeling guide.
- **Metadata:** production line, shift, supplier batch, camera ID, so we can diagnose failures and detect drift by source.

Labeling is the expensive part, so I’d measure inter-annotator agreement on a sample to make sure the labels are consistent, and use active learning, sending the images the model is least sure about to inspectors first, to get the most value per labeled image.

For modeling, I wouldn’t train from scratch. I’d use transfer learning, starting from a convolutional network or vision transformer pretrained on a large image dataset and fine-tuning it on our boards. If we only need pass or fail, an image classifier suffices; if inspectors need to see where the defect is, an object detection model such as a YOLO-family detector gives bounding boxes and runs fast enough for real-time use.”

**Interviewer (probe):** Defective boards are maybe 1 in 500. How do you get enough examples?

**Candidate:** “Data augmentation, such as rotations, brightness and contrast changes and slight blur, makes the most of the defects we do have. I’d also consider an anomaly detection approach trained only on good boards, which flags anything that deviates, useful for rare or novel defect types. Synthetic defects can supplement real ones, but I’d always validate on real defective images.”

**Interviewer (probe):** Why this model rather than a large multimodal foundation model?

**Candidate:** “A general multimodal model is impressive for open-ended questions, but here we need consistent, millisecond-level decisions on a narrow task, often on an edge device next to the line, with no network dependency. A compact fine-tuned detector is faster, cheaper per image, and easier to validate rigorously. A foundation model could still help offline, for example to pre-label images and speed up annotation.”

**Interviewer (probe):** After deployment, accuracy drops on one line. What happened?

**Candidate:** “Most likely a data shift: a new camera, changed lighting, a new board revision or a different supplier. That’s why I’d log metadata with every prediction. I’d compare image statistics and confidence distributions by line, have inspectors label a sample of recent images, and fine-tune on the new conditions.”

**中文要点：**

- **Transfer learning（迁移学习）：** 图像题的标准开头，绝不从头训练。
- **Inter-annotator agreement（标注一致性）：** 统计人一定会想到，可以提 Cohen’s kappa。
- **Active learning（主动学习）：** 省标注成本。
- **Edge deployment（边缘部署）：** 解释为什么不用大模型。

## 快问快答：Why this model + 行为题

案例题讲完，面试官常常追问几个短问题。每个答案 30 秒以内。

### 模型选择速查表

| 场景 | 首选模型 | 一句话理由 |
| --- | --- | --- |
| 表格数据分类/回归 | XGBoost / LightGBM | Accurate, fast, handles missing values, explainable with SHAP |
| 需要强可解释性或合规 | Logistic regression | Coefficients are directly interpretable and auditable |
| 时间序列预测 | Seasonal baseline → global LightGBM | Shares strength across series; simple to operate |
| 剩余寿命 / 流失时间 | Survival model (Cox) | Handles censored observations correctly |
| 推荐 | Two-tower retrieval + ranker | Scales to millions of items within latency limits |
| 图像 | Fine-tuned pretrained CNN / ViT | Transfer learning needs far fewer labels |
| 知识问答 | RAG | Fresh knowledge, citations, less hallucination |
| 语气/格式定制 | QLoRA fine-tune | Cheap adaptation of behavior on one GPU |
| 无标签异常 | Isolation forest / autoencoder | Learns normal behavior, flags deviations |

### 技术追问

**Interviewer:** Why XGBoost over a random forest?

**Candidate:** “Both are tree ensembles, but boosting builds trees sequentially, each correcting the previous errors, so it typically reaches higher accuracy on tabular data. Random forests are more robust out of the box and harder to overfit, so they’re a fine baseline. With proper early stopping and regularization, boosting usually wins.”

**Interviewer:** When would you choose a neural network for tabular data?

**Candidate:** “When there are unstructured inputs alongside the table, such as text or images, when the dataset is very large, or when I need learned embeddings for high-cardinality features like user IDs. Otherwise boosted trees remain the stronger, cheaper default.”

**Interviewer:** How do you detect overfitting?

**Candidate:** “A widening gap between training and validation performance, learning curves, and, most importantly, performance on a truly held-out, time-forward test set that was never used for tuning. From a bias-variance perspective, I’d respond with regularization, simpler models, more data or early stopping.”

**Interviewer:** What is data leakage, and how have you prevented it?

**Candidate:** “Leakage is when information that wouldn’t be available at prediction time sneaks into training, producing unrealistically good results. I prevent it by building features as of a point in time, splitting by time or by entity, and fitting every preprocessing step, scaling and imputation included, only on the training fold inside a pipeline.”

**Interviewer:** How do you explain a model to non-technical stakeholders?

**Candidate:** “I translate it into decisions and dollars. Rather than ‘AUC of 0.87’, I’d say ‘if we contact the 10 percent of customers the model ranks highest, we reach 60 percent of the people who would have cancelled’. Then I show a few SHAP-based examples of why specific customers were flagged.”

**Interviewer:** How do you approach bias and fairness?

**Candidate:** “I’d check whether error rates differ across relevant groups, examine whether any feature acts as a proxy for a protected attribute, and involve legal or compliance early in regulated domains like lending or hiring. Fairness is a design requirement, not an afterthought.”

### 行为题（Behavioral）

**Interviewer:** Tell me about a time a data project didn’t go as planned.

**Candidate (STAR structure):** “*Situation:* describe the project and its stakes. *Task:* what you were responsible for. *Action:* the specific steps you took, such as discovering a data quality issue, raising it early and redesigning the pipeline. *Result:* the measurable outcome and what you learned.” 用你在 Boeing 或做房地产时的真实经历填进去，提前准备好两个故事。

**Interviewer:** How do you keep up with such a fast-moving field?

**Candidate:** “Structured learning, such as my recent LLM engineering program covering RAG, QLoRA and agents, combined with hands-on building. I learn most by implementing a technique on a small real project, and I also participate in a weekly AI study group where we review new papers and tools.”

**Interviewer:** Have you led or taught others?

**Candidate:** “Yes. I founded two nonprofits, Generations AI and STEM for Kids, where I organize seminars and camps that introduce AI and STEM to the public, with hundreds of participants. Explaining technical ideas clearly to non-specialists is something I genuinely enjoy, and it’s a skill that matters when a model has to win the trust of business stakeholders.”

## 收尾技巧、反问面试官、关键词汇

### 答案永远做到的五件事

1. **先问澄清问题：** 业务目标、成功指标、预测结果拿来做什么决定。
2. **先讲 baseline：** 简单模型先走，再说什么条件下升级，显得务实。
3. **主动提风险：** leakage、imbalance、bias、drift，不要等面试官问。
4. **用成本说话：** 把指标翻译成金额或业务结果。
5. **讲完上线：** A/B test、监控、retrain，这是很多人漏掉的一步。

### 常见失分点

- 一上来就说 “I’d use a deep neural network”，没讲数据和指标。
- 用 accuracy 评估不平衡数据。
- 时间相关的数据用 random split。
- 只讲模型，不讲模型输出怎么变成业务行动。
- 不确定时硬编。可以说 “I haven’t used that specific tool in production, but here’s how I would approach evaluating it.”

### 反问面试官的好问题

- “What does the path from a prototype to production look like on this team?”
- “How do you currently evaluate and monitor models once they’re deployed?”
- “What’s the most valuable problem you’d want this role to tackle in the first six months?”
- “How does the team balance classical machine learning with LLM-based solutions?”

### 关键词汇表

| English | 中文 | 一句话用法 |
| --- | --- | --- |
| Data leakage | 数据泄露 | Features must be computed as of the prediction time. |
| Class imbalance | 类别不平衡 | I’d use PR-AUC and class weights. |
| Concept drift | 概念漂移 | The relationship between inputs and outcome changes over time. |
| Calibration | 概率校准 | Predicted 20% should mean 20% actually happen. |
| Censoring | 删失 | Units that haven’t failed yet still carry information. |
| Uplift modeling | 增量建模 | Who will change behavior because of the action. |
| Cold start | 冷启动 | New users or items with no history. |
| Groundedness | 事实依据性 | Every claim is supported by retrieved context. |
| Hybrid search | 混合检索 | Keyword plus semantic retrieval. |
| Shadow mode | 影子模式 | The model predicts without affecting decisions. |
| Feature store | 特征库 | One consistent feature definition for training and serving. |
| Inter-annotator agreement | 标注一致性 | Measured with Cohen’s kappa. |

### 练习建议

每天挑一个案例，先不看答案，对着手机自己讲 4 分钟并录音，再对照文档找漏掉的点。一周后，把案例换成新行业（医疗再入院、保险理赔、房价估算）套同一个五步框架，就能应付任何变体。房价估算题特别适合你，可以顺便带出你做 realtor 的行业知识。
