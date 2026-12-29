# arXiv cs.CV 人体中心视觉周报（2026-12-21—2026-12-27）

来源：[arXiv cs.CV](https://arxiv.org/list/cs.CV/recent)。首投时间按北京时间统计。范围涵盖动作、手语、人体与手部姿态、交互、数字人及光照估计与重光照。

★ 表示核验到公开实现。☆ 表示论文声明或提供代码链接，但尚未核验到公开实现。

## 论文总览

| 首投日期 | 方向 | 中文题目 | arXiv | 代码 |
|---|---|---|---|:---:|
| 2026-12-25 | 手语识别 | 每个手语都重要：人工参与挖掘新闻视频中的手语 | [摘要页](https://arxiv.org/abs/2612.41394) |  |
| 2026-12-25 | 运动理解 | Allo3DLM：结合环境的无视频运动描述 | [摘要页](https://arxiv.org/abs/2612.41351) |  |
| 2026-12-24 | 四维手—物交互 | HOI-World：联合生成手—物交互视频与四维几何 | [摘要页](https://arxiv.org/abs/2612.40471) |  |
| 2026-12-24 | 多人运动编辑 | DynaPreserve：文本引导多人运动编辑中的时间对齐动态保留 | [摘要页](https://arxiv.org/abs/2612.39810) | ☆ |
| 2026-12-24 | 人体姿态 | TriCycleJEPA：将骨架 token 融入循环三模态人体状态 | [摘要页](https://arxiv.org/abs/2612.39669) |  |
| 2026-12-24 | 光照估计与重光照 | S³C-GS：利用阴影编码对多时相无人机场景进行太阳自标定与可重光照高斯建模 | [摘要页](https://arxiv.org/abs/2612.39461) |  |
| 2026-12-23 | 动作定位 | EvQuorum：利用检测器分歧增强事件时间动作检测 | [摘要页](https://arxiv.org/abs/2612.38857) | ☆ |
| 2026-12-23 | 全身姿态 | FlexIK：快速灵活且可微的全身逆运动学求解器 | [摘要页](https://arxiv.org/abs/2612.38818) |  |
| 2026-12-23 | 少样本手语识别 | KiMamba-FS：运动学关键帧选择与文本引导 Mamba 用于少样本手语识别 | [摘要页](https://arxiv.org/abs/2612.38650) | ☆ |
| 2026-12-23 | 手语识别 | 通过动态文本与序列标签配对实现少样本手语识别 | [摘要页](https://arxiv.org/abs/2612.38530) | ☆ |
| 2026-12-23 | 人—人交互 | AnticipSteer：在真实人群中闭环预判引导运动扩散 | [摘要页](https://arxiv.org/abs/2612.38400) |  |
| 2026-12-23 | 动作差异理解 | 结构化运动学路由用于统一动作差异推理 | [摘要页](https://arxiv.org/abs/2612.38162) | ☆ |
| 2026-12-23 | 人类交互理解 | BEYOND：超越动作识别的七层人类交互理解数据集 | [摘要页](https://arxiv.org/abs/2612.38095) |  |
| 2026-12-23 | 第一人称人体建模 | EgoUniVerse：统一第一人称世界建模 | [摘要页](https://arxiv.org/abs/2612.37754) |  |
| 2026-12-22 | 触觉与手部交互 | Touch-AoE：联合触觉与几何建模第一人称手部操作 | [摘要页](https://arxiv.org/abs/2612.37032) |  |
| 2026-12-22 | 动作质量评估 | 从教练学习：无需任务标注和训练的指令引导太极动作质量评估 | [摘要页](https://arxiv.org/abs/2612.36555) |  |
| 2026-12-22 | 人体运动数据集 | SLoHa：场景约束下搬运大型物体的四维人体行走数据集 | [摘要页](https://arxiv.org/abs/2612.36192) |  |
| 2026-12-22 | 手—物重建 | 基于物理的手—物交互重建 | [摘要页](https://arxiv.org/abs/2612.35608) |  |
| 2026-12-22 | 数字人 | GenDynA：从静态化身生成四维表面动态 | [摘要页](https://arxiv.org/abs/2612.35497) |  |
| 2026-12-21 | 重光照 | 3DIS：通过三维重要性采样实现 3DGS 场景实时混合重光照 | [摘要页](https://arxiv.org/abs/2612.34372) | ☆ |

## 论文详情

### 1.  每个手语都重要：人工参与挖掘新闻视频中的手语

- 英文题目：Every Sign Counts: Human-in-the-Loop Mining for Sign Spotting in News Videos
- 作者：Sumit Chaturvedi , Suvrat Chaturvedi , Julie Dorsey
- 方向：手语识别
- 首投日期：2026-12-25
- arXiv：[https://arxiv.org/abs/2612.41394](https://arxiv.org/abs/2612.41394)

**摘要（中文全译）：** 大规模连续手语字幕语料推动了手语翻译的发展，其中英国手语最为突出。手语定位进一步将字幕转化为词级标注。训练大词汇量识别所需、且已证明能改善翻译的连贯手语标注，在印度手语中尚不存在。本文通过对带字幕新闻频道进行多轮挖掘，建立首个此类资源。每轮中，最初在英国手语上预训练的骨干模型根据字幕线索，通过与词典片段的相似度，为词库中每个手语提出候选样本。标注者验证后，合格样本加入该词的参考集，并用于微调骨干以开展下一轮。英国手语骨干无需印度手语训练即可启动流程，而域内样本能改善候选质量。作者收集 ISL-5K，包含 5,500 个手语的 33,500 个已验证样本，并发布两个基准。ISL-Spot 提供首个印度手语密集词级标注，支持手语定位、连贯语境中的孤立识别、连续识别和词序列到英语翻译。ISL-Live 是真实环境录制的孤立手语集。在 ISL-Spot 上，加入所收集的参考样本使定位提高 9.4 个百分点。作者提供基线并发布数据以促进研究。

### 2.  Allo3DLM：结合环境的无视频运动描述

- 英文题目：Allo3DLM: Video-Free Motion Captioning in the Context of Environment
- 作者：Dominik Hollidt , Christian Holz
- 方向：运动理解
- 首投日期：2026-12-25
- arXiv：[https://arxiv.org/abs/2612.41351](https://arxiv.org/abs/2612.41351)

**摘要（中文全译）：** 理解环境中的用户运动对引导任务或发现错误的可穿戴助手至关重要。例如，必须结合环境区分抬起手臂与打开柜门。本文提出环境感知运动描述任务，使用位于预扫描静态三维环境中的运动数据，推理时无需第一人称视频。Allo3DLM 输入运动和静态环境点云，回答有关用户动作及交互的问题。运动—环境编码器建模用户运动与周围环境的空间和语义耦合。作者提出基于评判的直接偏好优化，按声明支持情况选择样本对，偏好那些其声明得到其他采样描述支持的描述，以提高正确性并减少幻觉。尽管不使用第一人称视频，方法表现相当或更好，相比视频基线在 BERT-F1 和 CIDEr 上分别最多提高 5.9% 和 5.3%，并获得最高的语言模型评判分数。人工评估中，标注者评分比竞争基线提高 4.8%。

### 3.  HOI-World：联合生成手—物交互视频与四维几何

- 英文题目：HOI-World: Joint Video and 4D Geometry Generation for Hand-Object Interaction
- 作者：Shaocong Dong , Lihe Ding , Feiyu Yao , Chenxiao Yang , Li Yi , Dan Xu
- 方向：四维手—物交互
- 首投日期：2026-12-24
- arXiv：[https://arxiv.org/abs/2612.40471](https://arxiv.org/abs/2612.40471)

**摘要（中文全译）：** 由于严重遮挡和有限的手—物交互标注，学习广泛交互先验并预测四维未来仍很困难。大规模视频生成模型虽包含丰富的语义与运动规律，但二维视频潜变量与显式三维交互状态之间的表示差距妨碍几何推理。本文提出 HOI-World，在预训练潜空间视频扩散模型中加入点云潜变量分支，在统一潜空间联合去噪视频与几何。几何表示为规范化四维点云，每点携带当前坐标、首帧坐标及手或物体身份标记，因此可联合预测未来 RGB 视频和具有内建时间对应的几何状态。轻量后处理进一步恢复刚体运动和 MANO 手部参数。大量实验表明，相比已有交互运动生成器，接触一致性提高、穿透减少。从同一首帧出发，不同提示可在视频和三维中产生不同未来。

### 4. ☆ DynaPreserve：文本引导多人运动编辑中的时间对齐动态保留

- 英文题目：DynaPreserve: Temporally Aligned Dynamic Preservation for Text-Guided Multi-Human Motion Editing
- 作者：Yebin Yang , Di Wen , Ruiping Liu , Yufan Chen , Junwei Zheng , Chengzhi Wu , Weitong Kong , Wenhao Guo , Kailun Yang , Yuxia Wang , Danda Pani Paudel , Luc Van Gool , Kunyu Peng
- 方向：多人运动编辑
- 首投日期：2026-12-24
- arXiv：[https://arxiv.org/abs/2612.39810](https://arxiv.org/abs/2612.39810)

**摘要（中文全译）：** 文本引导的多人运动编辑既要遵循语言指令，又要保留与修改无关的源内容。保留程度随时间、身体部位和交互参与者变化，源运动与编辑运动还可能时间错位。本文提出动态时间规整（DTW）引导框架 DynaPreserve，以连续单元级计划指定保留什么、保留多强以及取自源运动的哪个时刻。通过轨迹、身体部位和交互单元的 DTW 监督，训练源运动与文本预测器估计保留强度及时间对齐。预测计划将源运动变形到输出时间轴，并通过特征级保留场、含噪空间软覆盖和文本条件保留引导扩散。作者还提出 DualEdit，在 InterEdit3D 上增加 10,410 个细粒度双人编辑三元组，总计 15,571 个。两个数据集上的实验表明，源内容保留、目标对齐与运动质量均有改善。作者将公开数据和代码。

### 5.  TriCycleJEPA：将骨架 token 融入循环三模态人体状态

- 英文题目：TriCycleJEPA: Committing Skeleton Tokens to a Recurrent Tri-Modal Human State
- 作者：Xinshun Wang , Yangting Lin , Jincheng Li , Zhichao Deng , Jingcai Guo , Bin Ren , Radu Timofte , Mengyuan Liu
- 方向：人体姿态
- 首投日期：2026-12-24
- arXiv：[https://arxiv.org/abs/2612.39669](https://arxiv.org/abs/2612.39669)

**摘要（中文全译）：** 自回归骨架模型通过离散编码生成统一处理三维姿态估计、预测和中间动作补全。本文提出 TriCycleJEPA，将编码选择与通过三模态联合嵌入预测训练的循环人体状态结合。逐帧转移推进状态，关节级校正融入选定编码。训练时，运动、按姿态索引的外观和语言之间的两个循环预测冻结的目标表示。推理时，状态读出及候选条件单步预测对联合视频—运动码本中的候选进行评分。每个选定编码同时更新自回归前缀和用于评估后续候选的状态。五次训练种子下，在 Human3.6M 上的 MPJPE 为 49.728±0.184 毫米，比匹配的 Superman Qwen3 基线改善 1.674 毫米。受控比较表明，相比能量引导选择，编码反馈带来 0.563 毫米收益；在相同循环监督下，循环状态比基于前缀的重排序器改善 0.675 毫米。析因分析显示，组合跨模态预测增强循环的收益。完整模型还改善 Human3.6M 上的预测与补全，以及向 3DPW 的零样本迁移。

### 6.  S³C-GS：利用阴影编码对多时相无人机场景进行太阳自标定与可重光照高斯建模

- 英文题目：S$^3$C-GS: Shadow-Coded Solar Self-Calibration for Relightable Gaussian Splatting of Multi-Time UAV Scenes
- 作者：Kang Du , Teng Yan , Chaozheng Guo , Junpeng Xia , Yihan Liu , Zhe Xin , Bingzhuo Zhong , Zeyu Wang
- 方向：光照估计与重光照
- 首投日期：2026-12-24
- arXiv：[https://arxiv.org/abs/2612.39461](https://arxiv.org/abs/2612.39461)

**摘要（中文全译）：** 无人机常在一天不同时间重复测绘同一区域。本文希望只重建一次场景，就能在采集时段内任意时刻重新渲染，让投射阴影随太阳移动。这要求反照率尽量不含投影阴影，太阳方向由时间决定。将变化光照吸收到灵活天空模型或逐图外观编码的方法虽能复现输入，却可能得到不符合物理的太阳位置，使新时间的重光照失败。核心思想是利用变化本身：同一表面跨航次保持相同反照率，去除时间不变成分后，阴影轨迹便揭示太阳随时间的运动。将轨迹与几何预测阴影匹配，可在无 GPS 或给定太阳方向元数据的情况下恢复按时间索引的太阳轨迹，并通过拟合质量诊断标记不可靠标定。S³C-GS 随后固定太阳，利用二维高斯泼溅联合恢复几何、材质及各采集时段光照。在作者构建的具有真实材质和光照标注的合成多时相基准及真实无人机场景上，方法准确恢复太阳方向，并对完全未见时刻重光照。时间戳决定物理太阳方向，非太阳光照由时间邻近观测插值，分解和时间条件重光照均优于评估的基线。

### 7. ☆ EvQuorum：利用检测器分歧增强事件时间动作检测

- 英文题目：EvQuorum: Turning Detector Disagreement into Evidence for Event-Based Temporal Action Detection
- 作者：Pablo Seijo García , Lorenzo Vaquero , Berkant Aksoy , Xosé M. Pardo , Antonio Rodríguez-Sánchez
- 方向：动作定位
- 首投日期：2026-12-23
- arXiv：[https://arxiv.org/abs/2612.38857](https://arxiv.org/abs/2612.38857)

**摘要（中文全译）：** 事件相机以微秒级分辨率和宽动态范围记录亮度变化，适合动作检测。但事件时间动作检测的发展落后于 RGB 视频，部分原因是缺少真实事件相机采集的基准。不同编码器和时间架构的检测器往往找到相同动作，却对边界和置信度有分歧。本文提出校准共识融合 CQF，将时间分歧转化为更好的时间置信度。CQF 将各检测器分数校准到共同尺度，合并同类重叠检测，并按支持该区间的检测器数量评分。基于 CQF 的 EvQuorum 分两阶段融合多个检测器输出。为评估真实事件，作者将 THUMOS14 视频在屏幕上回放，用 DVXplorer 事件相机录制，构建 THUMOS14-DVS，并采用 THUMOS14 和更密集的 MultiTHUMOS 标签标注。为动作预训练编码器，作者构建与物理相机匹配的事件版 Kinetics-400 和 700。在六个基准上，使用相同骨干时，EvQuorum 在 THUMOS14-DVS 上比最佳单检测器的平均 mAP 高 7.6 分。作者将在接收后公开代码和数据。

### 8.  FlexIK：快速灵活且可微的全身逆运动学求解器

- 英文题目：FlexIK: a fast, flexible, and differentiable solver for whole-body inverse kinematics
- 作者：Sibo Wang-Chen , Pavan Ramdya
- 方向：全身姿态
- 首投日期：2026-12-23
- arXiv：[https://arxiv.org/abs/2612.38818](https://arxiv.org/abs/2612.38818)

**摘要（中文全译）：** 本文提出逆运动学库 FlexIK，求解全身关节状态以最佳匹配观测关键点位置。它支持偏好自然姿态与平滑运动、为不同关键点设置权重、容忍部分观测，并在缺少三维关键点时接受投影二维位置。FlexIK 延迟低、吞吐量高，适合实时应用和事后数据分析。它在解附近可微，因此可在姿态估计流程中引入损失项，鼓励符合生物力学的预测。FlexIK 使用 Rust 实现，提供 Python 和 C++ 绑定，Python 绑定还提供用于可微逆运动学的 PyTorch 模块。

### 9. ☆ KiMamba-FS：运动学关键帧选择与文本引导 Mamba 用于少样本手语识别

- 英文题目：KiMamba-FS: Kinematic Keyframe Selection and Text-Guided Mamba for Few-Shot Sign Language Recognition
- 作者：Trong Tran , Duc Cuong Pham , Dat Tran-Anh , Van Thuong Vu , Nam Vu
- 方向：少样本手语识别
- 首投日期：2026-12-23
- arXiv：[https://arxiv.org/abs/2612.38650](https://arxiv.org/abs/2612.38650)

**摘要（中文全译）：** 少样本手语识别旨在仅用少量标注样本识别未见手语类别，减少对大规模标注语料的依赖。手语视频包含细粒度时空动态，而监督极少，因而仍具挑战。Transformer 能捕获长程依赖，但对序列长度的二次复杂度限制了视频建模效率。Mamba 具有线性时间序列建模能力，适合高效时间表示学习。本文提出文本引导的 Mamba 框架 KiMamba-FS。首先，运动学关键帧选择利用手、嘴和面部运动选出信息丰富的帧，减少冗余或区分性弱的内容。其次，片段时间 Mamba 分支在多尺度时间片段中建模局部手语运动，并在重构序列上聚合长程依赖。第三，文本—视频对比目标将视频表示与手语词嵌入对齐，形成有利于少样本识别的语义结构。在 WLASL、ASL Citizen 和 VSL 上，方法在多种 N 类单样本设置下对代表性基线表现良好，同时保持较高时间建模效率。论文提供源代码链接。

### 10. ☆ 通过动态文本与序列标签配对实现少样本手语识别

- 英文题目：Few-Shot Sign Language Recognition via Dynamic Text and Sequential Label Pairing
- 作者：Trong Tran Van , Hoai Nam Vu , Duc Cuong Pham , Manh Dung Nguyen , Dat Tran-Anh , Cuong Pham
- 方向：手语识别
- 首投日期：2026-12-23
- arXiv：[https://arxiv.org/abs/2612.38530](https://arxiv.org/abs/2612.38530)

**摘要（中文全译）：** 现有多模态对比手语识别框架常面临视频运动学复杂、语义不平衡且维度高，而监督仅为稀疏静态词标注的问题。这限制细粒度物理动作学习，降低低资源场景的表示质量。本文提出少样本框架 DPSign-FL，结合密集语义定位与序列上下文建模。预训练时，以物理动作详细文本描述替代传统孤立词标注，为多模态潜空间提供细粒度监督。少样本微调时，将标签配对策略与基于余弦的原型网络结合，由孤立手语合成伪连续上下文，强化序列边界感知并区分视觉运动相似的同形手语。作者还提出 Text-Based Vietnamese Sign Language 数据集 TB-VSL，为低资源语言提供首个带明确物理动作描述的手语识别基准。实验在多个基准上取得先进结果，在 WLASL 的五类五样本设置达到 88.11%，比领先基线高 14.85 个百分点，在 LSA64 和 TB-VSL 上也有竞争力。作者计划在接收后公开代码和数据。

### 11.  AnticipSteer：在真实人群中闭环预判引导运动扩散

- 英文题目：AnticipSteer: Closed-Loop Anticipatory Steering of Motion Diffusion in Real Crowds
- 作者：Lu Dong , Deep Patel , Iain Melvin , Ruiqi Xian , Xiao Wang , Martin Renqiang Min , Ifeoma Nwogu
- 方向：人—人交互
- 首投日期：2026-12-23
- arXiv：[https://arxiv.org/abs/2612.38400](https://arxiv.org/abs/2612.38400)

**摘要（中文全译）：** 在人群中生成有目标的全身运动，对虚拟环境和人形机器人训练数据很重要，但预训练生成器不感知他人，避碰需要预测他人位置，而预测不可避免地有误差。已有方法或在无人静态场景生成全身运动，或仅将点或圆盘引导穿过人群，不检查四肢。本文提出闭环框架 AnticipSteer，无需重训即可引导冻结的运动扩散模型穿过真实人群。先用学习式预测器为每个人预测多个未来，再以时间对齐的全身碰撞风险引导每次去噪。滚动时域规划器每秒重新观察、预测和规划，只使用最可靠的预测部分。作者在 Humans in Kitchens 上提出留一回放协议，移除一名真实行走者并在记录人群中重新生成其运动，所有指标均以真实行走者校准。在 277 个真实任务上，身体接触帧比例从无引导生成器的 10.85% 降至 0.81%，低于真人的 1.94%，且仍能到达目标并优于反应式导航基线。闭环使系统在三秒预测上可容忍的误差从约 0.4 米增至 1.10 米，使不完美预测变得有益。

### 12. ☆ 结构化运动学路由用于统一动作差异推理

- 英文题目：Structured Kinematic Routing for Unified Action Difference Reasoning
- 作者：Xirui Teng , Ziqing Chang , Tianyu Luan , Kang Dang , Hongxing Wang , Jingjing Meng , Junsong Yuan , Nan Xi
- 方向：动作差异理解
- 首投日期：2026-12-23
- arXiv：[https://arxiv.org/abs/2612.38162](https://arxiv.org/abs/2612.38162)

**摘要（中文全译）：** 分析体育等技能活动中的细微执行差异，需要精确的领域视觉推理。以往工作虽能评估个人表现，却难以比较不同人完成的两个相似动作，例如足球点球，并解释差异。本文提出统一动作差异推理任务 UADR，将量化表现评分与定性的参与者差异解释结合，提供可执行的改进反馈。为此，作者基于 Ego-Exo4D 构建 ADR 数据集，包含成对视频以及表现分数和自然语言差异描述。结构化运动学路由 SKR 是可微运动学路由框架，通过细粒度运动学线索建模视觉推理过程。SKR 在层级运动学本体中寻找最优视觉轨迹，用专家评述先验进行跨模态语义定位以正则化路径，并通过运动学差异推理捕捉拓扑偏差。综合实验表明，SKR 在 UADR 上显著优于先进视觉语言模型和基线，并可泛化到传统动作质量评估，在 T3SeT 和 FitnessAQA 等基准上超过先进方法。论文提供项目链接。

### 13.  BEYOND：超越动作识别的七层人类交互理解数据集

- 英文题目：BEYOND: A Dataset for Seven Layers of Human Interaction Understanding beyond Action Recognition
- 作者：Bishoy Galoaa , Oliver Fritsche , Shahid Kamal , Shayda Moezzi , Angshuman Basu , Dhairya Bhatia , Jack Gladowsky , Darshan Kedari , Avika Khemuka , Aidan Syrgak Uulu , Jacob Berman , Jackson Connolly , Ayeisha Mae Gener , Noah Goodman , Rishil Patel , Kurosh Kavoosi , Nyasa Luharuka , Arin Shinde , Shuangjun Liu , Ameya Patil , Shuai Zhang , Sarah Ostadabbas
- 方向：人类交互理解
- 首投日期：2026-12-23
- arXiv：[https://arxiv.org/abs/2612.38095](https://arxiv.org/abs/2612.38095)

**摘要（中文全译）：** 识别人类动作不一定能揭示意图、后果或人们如何应对错误。本文提出多模态数据集 BEYOND，将超越动作识别的七层理解关联起来，包括意图证据、运动活动、物理交互、物体状态变化、程序结果、反馈和纠正。数据包含 86 场双人活动（13.84 小时交互、67.2 视角小时），具有同步第一及第三人称视频、音频、视线、运动和腕部神经肌肉信号，以及八种标签类型的 31,126 条审计标注。BEYOND-MISTAKE 用于评估错误预判、早期检测、首次反应识别及纠正完成。在历史匹配问题中，人类在标注起点附近达到 78.2% 的平衡准确率，12 个模型虽有一定置信排序信号，检测准确率仍有限，预判接近随机水平。加入逐人语音活动使留出场次的首次反应识别平衡准确率提高 17.8 分。

### 14.  EgoUniVerse：统一第一人称世界建模

- 英文题目：EgoUniVerse: Unified Egocentric World Modeling via Video-Like Embodied Representations
- 作者：Kyungwon Cho , Byungjun Kim , Shengze Wang , Taeksoo Kim , Hyunsoo Cha , Alex Trevithick , Shalini De Mello , Hanbyul Joo
- 方向：第一人称人体建模
- 首投日期：2026-12-23
- arXiv：[https://arxiv.org/abs/2612.37754](https://arxiv.org/abs/2612.37754)

**摘要（中文全译）：** 第一人称视频中，佩戴者运动同时塑造相机轨迹和视觉观察，视频、相机与全身运动天然耦合。本文提出统一模型 EgoUniVerse，联合建模视频、真实尺度头部相机轨迹和重力对齐全身运动。单一模型处理三项任务：仅凭首帧和文本生成三种信号，从视频恢复相机和身体运动，以及按给定相机和身体运动合成视频。核心是将相机及身体姿态表示为类似视频的二维图。作者提出规范身体图，存储包括视野外部分的全身信息，并以与预训练视频 Transformer 耦合的具身分支处理这些图，以利用视频先验。方法还在相机和身体姿态流形上使用流匹配，通过这些图紧密耦合三种信号。在 NymeriaPlus 和 Ego-Exo4D 上，EgoUniVerse 在重建和仿真中优于专用估计器和视频生成器，并生成一致的视频、相机及身体运动。

### 15.  Touch-AoE：联合触觉与几何建模第一人称手部操作

- 英文题目：Touch-AoE: Joint Tactile and Geometric Modeling of Egocentric Hand Manipulation
- 作者：Yifan Yang , Yanlin Jin , Bowen Yang , Yunliang Wang , Zishuo Li , Zhaowen Zhou , Changtao Miao , Zhao Zhang , Qun Zhang , Yingtian Xu , Bo Zhang , Zhe Li , Kai Zhu
- 方向：触觉与手部交互
- 首投日期：2026-12-22
- arXiv：[https://arxiv.org/abs/2612.37032](https://arxiv.org/abs/2612.37032)

**摘要（中文全译）：** 第一人称人体视频大规模记录灵巧操作。机器人从中学习需要手—物接近、接触开始和接触中触觉响应变化的监督。Touch-AoE 使用测量的几何与触觉统一这些监督。作者定义第一人称手部接口 EHI，在共享手网格上表示姿态、表面交互场、接触和相对触觉响应，并提出 FeelFormer，从连续四帧 RGB 和相机内参联合预测双手这些场。训练使用与第一人称视频同步的手部姿态、物体运动捕捉和触觉手套测量。公开评估覆盖 14 个数据集。双向外观配对和区域对比学习在真实戴手套视频上将对齐关节误差降低 2.0 毫米，在编辑的裸手视频上将响应 cIoU 提高 9.0 个百分点。FeelFormer 的响应 vIoU 优于触觉专用模型。两个高精度系统为 Touch-AoE GT 提供几何和触觉。真实环境第一人称视频的定性示例显示其可泛化到新场景中的新物体。作者在实体灵巧手上验证 FeelFormer Annotations 对触觉预测的迁移与规模效应，并公开模型、真值数据和标注。

### 16.  从教练学习：无需任务标注和训练的指令引导太极动作质量评估

- 英文题目：Learning from Instructors: Instruction-Guided Tai Chi Action Quality Assessment without Task-Specific Annotations and Training
- 作者：Qingwei Shen , Yuchuan Deng , Hongyang Li , Zijie Xin , Jingyu Liu , Ruihong Yin , Juan Zhong , Fugui Gao , Xirong Li
- 方向：动作质量评估
- 首投日期：2026-12-22
- arXiv：[https://arxiv.org/abs/2612.36555](https://arxiv.org/abs/2612.36555)

**摘要（中文全译）：** 太极动作质量评估具有挑战，因为技术指令要求在特定时刻完成特定动作，导致标注难以获取，限制了依赖标注的方法。预训练多模态大语言模型可缓解这一问题，但视觉感知不准确。本文提出 TaiChiCoach，利用技术指令与教练演示，在无需任务专用标注或额外训练的情况下生成指导反馈。流程分四步。首先从视频重建三维人体姿态。其次将技术指令转化为可由姿态计算的检查点。第三，利用检查点定位评估时刻。第四，提示多模态大语言模型比较练习者与教练的检查点数值，诊断执行错误并生成指导反馈，从而减少对直接视觉感知的依赖。据作者所知，这是首个提供太极指导反馈的工作。人工评估认为 88.5% 的生成反馈合理。

### 17.  SLoHa：场景约束下搬运大型物体的四维人体行走数据集

- 英文题目：SLoHa: A 4D Human Locomotion Dataset of Scene-constrained Large-object Handling via a Democratic Data Acquisition Solution
- 作者：Anran Lin , Chenghong Li , Yiwei Zuo , Yanxi Du , Mutian Xu , Yebin Liu , Xiaoguang Han
- 方向：人体运动数据集
- 首投日期：2026-12-22
- arXiv：[https://arxiv.org/abs/2612.36192](https://arxiv.org/abs/2612.36192)

**摘要（中文全译）：** 在杂乱环境中搬运大型物体需要全身协调、物体控制和避障，是机器人日常辅助、物流与工作场所的重要能力。适合的训练数据稀缺使其学习研究不足。已有数据集主要采集无约束环境的小物体交互，且常依赖昂贵、难以扩展的运动捕捉系统，限制了场景感知大型物体演示。本文提出 SLoHa 数据集及更易采集演示的方案。使用四台外部相机、现代重建先验和稀疏人工辅助对齐，流程在共享坐标系中恢复人体运动、物体几何及六自由度姿态轨迹和场景约束，无需专用动作捕捉服或物体标记。SLoHa 包含 21.4 小时演示，涉及 152 个大型物体和 435 种障碍布局。作者提出场景条件大型物体搬运基准。实验显示，数据集改善满足约束的运动生成，验证其研究场景感知交互的价值和具身应用潜力。

### 18.  基于物理的手—物交互重建

- 英文题目：Physics-based Reconstruction of Hand-Object Interaction
- 作者：Jiaheng Han , Wei-Cheng Huang , Shaoxiong Yao , Kris Hauser
- 方向：手—物重建
- 首投日期：2026-12-22
- arXiv：[https://arxiv.org/abs/2612.35608](https://arxiv.org/abs/2612.35608)

**摘要（中文全译）：** 从视频高保真重建手—物交互有助于机器人策略学习、任务理解和数据标注。现有视觉重建会产生穿透、接触滑动和虚假力等非物理伪影。本文提出 PB-HOI，以物理优化正则化视觉交互重建，联合估计三维手部姿态、物体几何与接触力。关键在于外观、几何和力相互约束：几何决定接触可能发生的位置，物理约束解释观测运动和形变的力。方法联合优化渲染损失、穿透、形变能、力平衡和力有效性项。实验表明，从 RGB-D 视频跟踪刚性和可变形物体时，本方法比先进视觉方法更准确，也减少了广泛使用的 DexYCB 数据集真实标注中存在的伪影。

### 19.  GenDynA：从静态化身生成四维表面动态

- 英文题目：GenDynA: Generating 4D Surface Dynamics for Static Avatars from Video Diffusion Priors
- 作者：Heming Zhu , Jianchun Chen , Daoye Wang , Xu Chen , Alexandros Lattas , Paulo Gotardo , Thabo Beeler , Christian Theobalt , Marc Habermann
- 方向：数字人
- 首投日期：2026-12-22
- arXiv：[https://arxiv.org/abs/2612.35497](https://arxiv.org/abs/2612.35497)

**摘要（中文全译）：** 创建逼真且服装自然运动的可动画化身，通常需要受试者完成多种动作的标定多视角摄影棚采集，限制了规模。通用化身生成和单目采集降低了成本，但细致的运动相关服装形变，尤其宽松衣物和大幅动作，仍难恢复。本文提出 GenDynA，从静止姿态图像重建的静态纹理模板学习动态可动画化身，无需额外采集该人物表演。核心思想是完全利用视频生成模型，获得目标人物多样动作下时空一致的四维表演。给定静止模板，结合运动驱动视频扩散与视角插值视频扩散，在同步姿态下生成多视角保身份视频。由于生成视频并非完全三维一致，方法通过对应引导的粗对齐和法线表面精炼，将模板网格配准到生成表演，恢复时空一致表面。跟踪得到的四维人体序列监督神经可动画化身，学习细致的运动相关几何。最后使用神经延迟渲染器生成逼真图像。实验表明，该方法能捕捉包括连衣裙在内的高度动态衣物，并优于现有单次采集化身生成基线。

### 20. ☆ 3DIS：通过三维重要性采样实现 3DGS 场景实时混合重光照

- 英文题目：3DIS: Real-Time Hybrid Relighting via 3D Importance Sampling from 3DGS Scenes
- 作者：Jingjiao You , Yuanyang Zhang , Yilong Liu , Li Yao , Cunjian Chen , Tien-Tsin Wong
- 方向：重光照
- 首投日期：2026-12-21
- arXiv：[https://arxiv.org/abs/2612.34372](https://arxiv.org/abs/2612.34372)

**摘要（中文全译）：** 高斯泼溅可逼真重建场景并高效渲染，但其基于外观的表示使物体级交互困难。插入网格物体可丰富可编辑交互内容，但高斯外观没有显式描述场景光照，一致打光仍具挑战。单张环境图无法完整捕捉空间光照变化，独立估计的 HDR 图又可能亮度和颜色不一致。本文使用虚拟点光源从多个 HDR 探针重建共享空间光照场。语义光源约束引导直接光，附加点光源近似间接照明。先优化光能量，再精炼光色并鼓励空间一致性。所得光照场支持网格放置与移动，以材质感知着色和基于阴影图的可见性渲染外观及阴影。在 ComGS 和自建 Blender 网格插入基准上，实验表明方法可实现光照一致的物体插入，并在交互移动时实时重光照。论文提供项目仓库。

## 筛选与代码核验说明

按首次提交时间排除跨周记录。光照方向收录太阳自标定与场景重光照。

- ☆ 2612.39810、2612.38857、2612.38530：作者计划公开代码。
- ☆ 2612.38650：[代码链接](https://github.com/trantrongnb/KiMamba-FS) 本次返回 404。
- ☆ 2612.38162：[代码链接](https://github.com/XiruiTeng/SKR_ICLR2027) 本次返回 404。
- ☆ 2612.34372：[仓库](https://github.com/YouJ-SEU/3DIS) 可访问，本次未核验到实现文件。
