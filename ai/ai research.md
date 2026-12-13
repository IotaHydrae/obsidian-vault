---
created: 2026-11-29
aliases:
  - AI 研究索引
tags:
  - ai
  - research
---

# AI Research

291 条研究、工具与资料速查。最近一批链接复核日期：2026-12-13。项目、论文、权重和演示用途不同，以各条「入口」和「用处」说明为准；未独立复现作者结果。

## 按任务找

### 图像生成、编辑与视觉感知

- **生成透明素材、抠图与拆图层**　[[#AlphaAnything]] 生成或提取 RGBA，[[#Bria RMBG 3.0]] 自动去背景，[[#PixelMatte]] 用 trimap 精修边缘，[[#MatAnyone-E]] 精修 4K 视频边缘，[[#Seedream 5.5]] 多轮改图并拆成图层。
- **出设计稿、改图：** [[#Ming-Image-0.2-Design]] 做含文字的版式；[[#Kling Image 4]] 出套图和长图；[[#Ideogram 4.6]] 多轮局部修改；[[#Jeveration]] 单次前向出图；[[#MiniMax Image tutorial]] 看本地 ComfyUI 操作。
- **选在线改图、本地改图或排版：** [[#Krea 3]] 在线改商品图；[[#FLUX 3 Image Klein]] 本地多参考改图；[[#MOSS-Image]] 用 JSON 指定文字和元素位置。
- **做在线图文改稿或像素级视觉实验：** [[#Nano Banana 2.1]] 在线生成或编辑海报、信息图；[[#Iris-3B]] 用公开模型试像素空间出图、相对深度和 4 倍修复。
- **批量出图或制作可编辑矢量：** [[#Fibo 2.0]] 用结构化 JSON 固定构图与商品属性；[[#Ideogram Vector]] 从文字或位图生成 SVG。
- **估深度、分割或重建人体：** [[#Depth Pro 2]] 输出米制深度；[[#OpenVisionBanana]] 做分割和相对深度；[[#Iris-Z]] 联合生成图像和相对深度；[[#FAB]] 重建身体和接触；[[#HeadAnything]] 重建头部网格。
- **按描述找物体并提取轮廓：** [[#WeVisOne-VL]] 输出坐标、分割掩码或透明度，也可读图中文字。
- **连续改稿、布局和像素模型：** [[#Ideogram 4.5]] 对照多轮局部编辑；[[#FLUX 3 Image]] 用参考图和框约束版式；[[#PixelUMM]] 对照同一模型直接读写图像和视频像素。
- **做透明设计素材或试小型文生图：** [[#Ming-Image-0.1-Design]] 生成设计稿和透明背景；[[#Supra2-IMG]] 比较约 100M 参数模型的低分辨率出图。
- **做矢量化、抠图或批量改图：** [[#Unlimited SVG]] 从截图生成可编辑 SVG；[[#BEN3]] 做前景分割；[[#FLUX 3.1 Image]] 对照 fast 与 quality 两档。
- **理解图像与空间：** [[#VisionPsy2]] 在端侧读图和文档；[[#Molmo 3]] 做图视频定位、分割与 3D 推理。
- **做高分辨率设计稿或本地精准改图：** [[#Nano Banana 3]] 在线做版式、透明素材和连续改稿；[[#Ideogram 4.6 Dev]] 用量化权重在本地改图。

### 3D 重建、换视角与仿真资产

- **制作 3D Gaussian Splatting 素材**　[[#IDOL]] 从单图生成物体，[[#Budget3D]] 在单图生成时调节算力预算，[[#SplatAnything]] 从重叠照片或全景重建场景。
- **从照片做 3D 或给角色绑骨：** [[#UniForge 3D]] 用少量照片补全物体；[[#InfiniSplat v2]] 从多张图重建可换视角的场景；[[#GaussiAnimate]] 给已重建的动态资产绑骨。
- **精修网格或重建动态视频：** [[#Hi3D 1.0]] 用参考图细化粗网格；[[#PURE]] 从视频恢复深度、相机和点云。
- **从照片重建物体或生成整景：** [[#GenIA]] 把生成的 3D 物体对齐到照片或视频；[[#DistScene]] 从单图生成带多个物体的 3D 场景。
- **改机位或重渲染镜头：** [[#MAVE]] 输出可编辑的 Blender 草模；[[#WorldLatent]] 联合表示视频、深度和相机；[[#Reshoot 4D]] 在 ComfyUI 里重拍已有视频。
- **搭建仿真环境和资产**　[[#MUNDO]] 从实景图片构建可编辑世界，[[#SceneBloom]] 从文字生成室内场景，[[#NVIDIA SimReady Assets]] 查找 USD 物件，[[#PhysAg3D]] 从单图生成带关节的物体。
- **做工程与空间设计草案：** [[#Sky-001]] 把装配或楼层布局分解成部件和构建步骤。
- **按点拆分 3D 部件：** [[#Point2Part]] 用每个部件一个点提示拆网格，或从单图生成可分离的部件。
- **把单图变成分件式 3D 场景：** [[#Mira-Scene]] 组合物体网格及场景布局；[[#GAE]] 联合生成可对齐的画面和几何。
- **为已有视频换机位：** [[#Meridian]] 先预览点云和相机轨迹，再生成新视角。
- **拼接、生成或分割三维资产：** [[#AnyStitch]] 拼接有大视差的照片；[[#Hy3D 3.6]] 生成高模与 PBR 贴图；[[#Entity3R]] 跨视角定位和分割物体。
- **做可变形仿真和可操作资产：** [[#Neural Deformable Optimizer]] 解算多层布料；[[#USDCraft v2]] 从照片生成可在 Isaac Sim 里操作的 USD。
- **换机位、拼接视角或对齐网格：** [[#Ref-Renderer]] 用参考图保持新入镜物体的外观；[[#GeoStitch]] 用 3D 几何拼图和视频；[[#Generate, Track, Match]] 在两份 3D 形状间做稠密对应。

### 视频生成、动画与超分

- **生成人像、长视频或短片**　[[#LongCat-Video-Avatar 1.6]] 做音频驱动人像，[[#MovieRoll]] 滚动生成多事件视频，[[#MAGI-2]] 生成或编辑同步音视频，[[#Dreamverse Harness]] 编排脚本、镜头和剪辑。
- **生成同步音视频或可编辑骨骼动作：** [[#Kandinsky 6.0 Video|Kandinsky 6.0]] 做 5 秒同步音视频；[[#MSFlow]] 按关节和帧约束生成人体动作。
- **做长镜头、换机位或检查重访：** [[#Kling 4.0]] 做最长 30 秒的单段；[[#Any Time, Any Space (ATAS)|ATAS]] 从另一机位重拍同一事件；[[#MosaiChunk]] 让离开画面的物体再次出现时保持外观。
- **制作可编辑的动画**　[[#SenseNova 6.8 Code2Video]] 用代码渲染短片，[[#MotionBricks]] 实时生成角色骨骼动作。
- **放大或补帧**　[[#Steppe]] 接 ComfyUI 潜空间，[[#Kandinsky Image Super Resolution 2.0|Kandinsky ImageSR]] 放大静图，[[#Kandinsky Video Super Resolution 2.0|Kandinsky VSR]] 放大已有视频。
- **重绘低清视频**　[[#Open-H3-Regenerate-2K]] 放大潜变量再三步去噪，[[#Open-H3-Regenerate-2K IC]] 在去噪时持续参考原视频。
- **加速视频生成或做逐帧交互：** [[#FastFrames]] 降低流式生成延迟；[[#pi-H3]] 少步去噪并跳过视频 VAE 解码；[[#FastH3 Omni]] 用图、视频和声音参考生成同步音视频；[[#PixVid]] 逐帧响应新控制；[[#MPEG-Diffusion]] 只给重要区域分配高分辨率。
- **改善少步生成的多样性：** [[#ReDiverse]] 检查换种子后是否仍雷同。
- **做高分视频或比较少步蒸馏：** [[#SoL-Refiner]] 一步精修低清草稿；[[#DMAD]] 用对抗判别蒸馏图像和音视频；[[#PDMD]] 用投影修正少步蒸馏更新。
- **生成全身人物与物体的联合动画：** [[#PAMI]] 用身体部位约束物体轨迹和接触。
- **改焦点、灯光或合成多项视频修改：** [[#RefocusCraft]] 改焦和景深；[[#FiatLux]] 预演灯光后重打光；[[#TACO-Zero]] 对齐多条指令与各自参考图。
- **生成同步有声短片：** [[#SANA-Video 2.5]] 查少步生成、参考条件与单卡实测口径。
- **做实时数字人或编辑直播画面：** [[#Vidu Stream（Vidu S3）]] 用托管的交互和流式编辑；[[#SenseNova Realita]] 用开放权重研究实时音画与中途动作切换。
- **做短片、动作分镜或多参考带声视频：** [[#HappyWan]] 在线生成和编辑；[[#CodeV]] 先把动作和运镜写成可运行的代理场景；[[#FLUX 3.1 Video]] 把图、视频和音频一起作为参考。

### 语音合成、转写与媒体理解

- **处理已有声音与视频**　[[#Voice Isolator]] 做人声降噪，[[#WeMM-Video]] 结合原声和画面做问答。
- **转写、同传或视频提醒：** [[#NVIDIA Nemotron 3.5 Transcribe]] 给录音转写并标注说话人；[[#Bark3]] 在 Mac 上离线转写英语；[[#Hy-SimulMT]] 做中英同声传译；[[#StreamVibe]] 研究视频助手何时发言。
- **做可打断的实时对话：** [[#Haru 4B]] 试端到端语音底座；[[#Sophon-Realtime]] 试自部署语音服务；[[#Fish Audio Live 3]] 试托管语音客服；[[#Duo]] 同时生成角色声音和画面；[[#Dessa]] 听纯音频训练模型的接话示例。
- **做配音或音乐：** [[#ZONOS3-Mini]] 做端侧可控合成；[[#Paradee 1.2]] 做小体积英文朗读；[[#Audio8 TTS Realistic 0.6B]] 做多语种配音；[[#Ming 3.0 TTS]] 控制语气和对白演绎；[[#ACE Music v1]] 用歌词或描述生成歌曲。
- **导演配音表演：** [[#Drama 3]] 给台词加语气、停顿和指定词的表演指令，可用网页、API 或本地权重。
- **做本地转写或托管配音：** [[#Whistle]] 用小模型做七语种转写与词时间戳；[[#Phonon 2]] 做跨平台英文离线转写；[[#ElevenLabs v4]] 用 v4 配音、用 Turbo 测低延迟语音。
- **导演配音或做批量语音：** [[#Gemini 3.8 TTS]] 用 Flash 做角色音色与对白，用 Flash-Lite 做批量配音。
- **实时字幕、对话与同传：** [[#R2T2]] 输出不会回改的字幕；[[#Gemini 3.8 Live]] 做低延迟语音交互；[[#Qwen 3.8 Live Translate]] 做流式字幕和语音同传。
- **把音视频理解成文字：** [[#Qwen 3.8 Omni Flash]] 整理会议、回答视频问题或抽取字幕，不是语音回复模型。
- **做全场景音轨或流式配音：** [[#Seed Audio 1.5]] 看配乐音效、分轨和视频配音；[[#VelvetVoice]] 试本地可控 TTS；[[#Higgs TTS 3.1]] 边收文本边出音频和时间戳。
- **做实时对话、同传或转写：** [[#Gemini 4 Live 与 Live Translate]] 区分实时交互与同传；[[#Haru-122B-A10B-Preview]] 试开放权重的全双工对话；[[#MAI Transcribe 2.5]] 带术语表转写并区分说话人。
- **做伴奏或本地生成整曲：** [[#Magenta RealTime 3]] 听输入并实时接奏；[[#ACE Music v1 Flash]] 本地生成歌曲并流式试听。
- **对比转写与语音工具调用：** [[#Gemini Transcribe 1 与 Transcribe Live 1]] 选长录音批处理或通话流式转写；[[#SOV-Omni-1-Mini]] 直接从语音生成文字或工具调用。

### 交互世界模型与游戏

- **比较游戏智能体：** [[#MOSS-ZETA]] 用快慢两级控制 GTA V；[[#Gamer]] 从画面生成键鼠操作。
- **研究动作条件世界模型**　[[#ABot-World 0.5]] 生成动作后场景，[[#PAN 2]] 从文字行动计划生成结果视频，[[#Native LAM]] 从视频学习潜在动作，[[#UniAction]] 统一施力、运镜与姿态控制。
- **让引擎定规则、视频模型渲染：** [[#Matrix-Game 4.0]] 用低模代理画面驱动渲染；[[#StreamRender-H3]] 看语义图条件的赛车渲染；[[#Streaming Code World Model]] 对照尚非实时的因果分块基线。
- **生成交互世界或多路视角：** [[#Genie 4]] 生成可漫游的有声世界；[[#Hy-Nomas]] 在视频生成中途改变动作与相机；[[#JST2]] 在 3D 场景中组合角色和动作；[[#OverSeer]] 用固定机位维持多人视角一致。
- **试长时交互世界：** [[#WorldPlay 2]] 在同一场景里走动、转向和触发事件，检查重访是否一致。
- **生成可独立控制的多人视角：** [[#Multics]] 给同一场景中的多位玩家分别生成视角。
- **从单图、全景或视频漫游：** [[#InSpatio-World 1.5]] 试大范围换视角和动态场景的后续视角预测。
- **检查长程漫游中的场景记忆：** [[#WorldCrafter]] 让相机绕回旧地点，比较外观、几何和轨迹控制。
- **看持久世界与跨任务控制：** [[#Jing Dao]] 将共享世界状态与第一人称渲染分开；[[#Odyssey-3]] 看同一视觉底座如何接不同动作策略。
- **保持多人漫游的一致性：** [[#A Mesh to Remember]] 把外观存到 3D 表面；[[#Synchro]] 联合生成多个视点并追踪时间。
- **做可玩游戏或合成驾驶场景：** [[#Game-Anything]] 验证可玩规则并输出训练环境；[[#Kandinsky World Model 1.5]] 按路线或参考帧生成道路视频。

### 机器人、运动重定向与控制

- **学习机器人操作：** [[#Physical Agent]] 通过工具调用控制仿真机械臂；[[#LingBot-Touch]] 提取跨传感器触觉特征；[[#Flash ALOHA]] 直接手把手采集双臂演示；[[#Unitree Embodied Avatar V3.0 Guardian|Unitree Guardian]] 是人类遥操作。
- **找人形机器人开发与协作案例：** [[#RP1]] 查硬件、固件与仿真资料；[[#PingpongDuo]] 看两台机器人如何轮流击球、让位和回位。
- **做仿真重建或跨身体重定向：** [[#CoDimRecon]] 用曲线和薄壳重建可变形场景；[[#TERRA（EPFL）|TERRA]] 把人体步态迁移到有地形接触的肌骨仿真；[[#FlashDexRetarget]] 把人手和物体的交互迁移到仿真灵巧手。
- **看真机足地接触和全身协调：** [[#TactileStep]] 用足底压力调节落脚；[[#Robot badminton]] 看人形机器人和人连续对打。
- **试机械臂动作模型或看仿真迁移：** [[#FLUX 3 Action]] 从观察和任务描述预测机械臂动作；[[#Skild AI soccer]] 看足球自博弈策略上真机的演示。
- **让机器人看示范后适应新任务：** [[#GPT-Policy]] 用示范、任务上下文和执行反馈闭环调整，不为每个任务重新训练。
- **做导航或全身动作追踪：** [[#LightNav 0.5]] 比较仿真到多种机器人本体的导航；[[#Holosoma Tracker]] 查 Unitree G1 的跟踪与部署基线。
- **查实机负载演示、遥操作演示与任务技能：** [[#MuscleMan]] 看全身协同搬运；[[#EngineAI 人形机器人演示|Engine AI humanoid robot]] 看公开演示和证据局限；[[#Unitree RobotSkills]] 查官方任务与机型兼容表。

### 语言模型、推理与翻译

- **试本地翻译与编码：** [[#Hy-MT3]] 的 1.8B GGUF 可作离线翻译起点；[[#Maxwell V1 Flash]] 看长上下文稀疏注意力；[[#SenseNova Loop 9B]]、[[#Inkling 2 Mini]]、[[#GLM-5.4]] 可对照循环计算方案。
- **比较复杂规划与日常执行**　[[#Gemini 4 Carbon]] 试跨模块难题，[[#Gemini 4 Hydrogen]] 试快速编码迭代，[[#GPT-6.1 Terra]] 处理截图和桌面操作，[[#Muse Ember|Muse Ember 1.1]] 执行批量子任务，[[#Fable 5.2 review]] 提供第三方多工具案例。
- **比较托管的复杂推理模型：** [[#Gemini 4 Argon]] 试长上下文代码与跨文档推理；[[#Muse Wonder]] 试长任务规划和复核。
- **试长上下文多模态模型：** [[#Kimi K3.1 Pro]] 做复杂编码和跨文档研究；[[#MiniMax M3.1 Flash]] 看图或视频后做代码和桌面操作。
- **试自托管编程与推理**　[[#Nanbeige4.3-33B]] 试长程编程，[[#Apex 35B]] 试科研代码与仿真，[[#Groot]] 试长上下文图文任务，[[#Clover 35B]] 测扩散语言模型的生成延迟。
- **挑可下载权重的推理模型：** [[#Muse Spark Open]] 和 [[#Step 5 Preview]] 做大型多模态任务；[[#Ling-3.1-flash]] 做长文本工具任务；[[#NVIDIA Nemotron 3.5 Super VL]] 处理文档、图像和视频。
- **选端侧语言模型**　[[#LFM3]] 按文本、音频、视觉或判定任务选型号，[[#Spark-X2.6-1.7B]] 试小型中英文 GGUF。
- **试本地工具调用或研究并行解码：** [[#LFM2.5-24B-A2B]] 用量化权重跑文本工具任务；[[#Next-Concept Modeling]] 研究从粗到细并行生成文本。
- **试可自托管的并行文本解码：** [[#ALoDLM]] 比较生成吞吐与准确率，权重限非商业用途。
- **比较托管编码模型：** [[#Claude Sonnet 5.5]] 测代码审查和迁移；[[#GPT-6.1 Sol]] 测跨文件变更、PDF 理解和工具任务。
- **试开放权重与训练框架：** [[#IQuest Q1]] 对照长上下文代码能力；[[#AREX-2]] 看反馈驱动的迭代修订；[[#Olmo Core 3]] 查分布式训练和升级兼容性。
- **选多模态底模与长任务模型：** [[#MiMo-V2.6]] 区分 Pro、Flash 和 9B 蒸馏版；[[#Grok 4.7]] 试托管长程编码；[[#GPT-6 Sol 与 Luna]] 对比首发的两档成本。
- **看第三方创作样例或跑小模型数学题：** [[#Opus 5.5 review]] 看创作演示；[[#Limite 1B - Violetto]] 复查小模型数学推理的正确率和总采样成本。
- **解析图文、视频与音频：** [[#Dots3 Note]] 做多模态输入、文本输出，不是 OpenAI Dots。
- **在本地跑受限工具调用或小内存图文模型：** [[#Needle 3]] 把命令转成 JSON；[[#Bonsai 2 27B]] 对比三值权重和实际显存开销。
- **选开放权重的协作或数学模型：** [[#Occamy 1.0]] 测长任务和文件协作；[[#ZGCM-1]] 查数学、工具检索及公开训练配方。
- **选托管旗舰或开放权重代码模型：** [[#MiniMax M4]] 看长程多模态和权重状态；[[#Step 5]] 查正式版 API；[[#Amazon Ergo]] 比较 Bedrock 与自部署。
- **做开放训练或本地图文实验：** [[#Olmicro]] 查完整训练轨迹；[[#Qwen4-35B-A3B]] 核对长上下文、量化和完整权重占用。
- **做长任务或试小模型本地工具调用：** [[#GPT-6.3 Astra]] 对照音视频理解与持久模式；[[#Nanbeige4.3-3B]] 比较思考、非思考两档的工具任务。
- **研究长上下文推理基础设施：** [[#MiniMax Sparse Attention 2]] 选择要读取的 KV 块；[[#MFlashKV]] 把部分缓存放到 SSD 并异步预取。

### 智能体编排与交互界面

- **编排智能体或委托日常事务：** [[#AutoSwarm]] 让多个 CLI 智能体分工并汇总结果；[[#Claude Duet]] 汇总待办并在需要时请求确认。
- **试交互式回答或低成本批处理：** [[#GPT-6 Intelligent UI]] 在 ChatGPT 对话里生成可操作界面；[[#Claude Haiku 5.5]] 跑批量摘要、分类和短子任务。
- **做分类、路由或量表评分：** [[#Gemini Decisions API]] 在固定选项上评分，不逐字生成答案。
- **比较后台办公智能体：** [[#Dots]] 是 OpenAI 托管产品；[[#Open Dots（Suparagent）|Suparagent]] 和 [[#OpenDots（CopilotKit）|OpenDots]] 是不同的开源项目。
- **搭建和调试生成工作流：** [[#Comfy Agent]] 在 ComfyUI 内组织节点并运行预览。
- **查个人助理模板的维护状态：** [[#OpenMuse（OpenFuse）|OpenMuse]] 已更名，现由 OpenBot 保留其界面主题。
- **研究智能体优化与训练反馈：** [[#Dream-RSI]] 离线回放搜索历史来改策略；[[#Z.ai Infra Agent]] 看推理服务优化；[[#Xiaomi 实时 RL]] 查公开训练曲线。
- **试终端编程助手：** [[#MiniMax Code]] 从终端读、改、测代码，区分客户端和底层模型。

### 文档解析、检索与记忆

- **处理长文档、图表或科研数据：** [[#ERNIE 5.5 Flash Preview]] 试纯文本工具任务；[[#Ling-3.2-air]] 和 [[#HY4 Flash]] 试图文推理；[[#Sage S2.1 Flash]] 试科学输入和可核验的科研工作流。
- **解析文档或定位证据**　[[#Unlimited OCR 2]] 解析扫描长文档，[[#OmniEVIE-4B]] 检索证据位置。
- **做离线跨模态搜索：** [[#EmbeddingGemma 2]] 用统一向量检索代码、照片、录音和视频。
- **研究记忆或生理序列建模：** [[#MemT-1.0-Pro|MemT 1.0 系列（含 Pro）]] 保存跨会话状态；[[#SLEEP]] 研究离线巩固新知识；[[#LingSante-Pulse]] 编码波形和血糖序列。
- **从已检索的文献生成带引用报告：** [[#AstaBrief]] 把研究问题与文献摘录合成报告，再回原文核对。
- **给候选动作排序或建跨模态索引：** [[#CLM]] 给已有选项打分；[[#Ovis Embedding]] 用统一向量检索图文、音视频。
- **做固定选项分类、分流或评分：** [[#Jev]] 试托管的结构化决策；[[#Laya]] 试可自托管编码器；[[#Bespoke Nimble 9B]] 从给定材料中选择答案。
- **查美国法律依据：** [[#Astra for Law]] 查案例和法规，再核对管辖区、效力与原文。

### 科学、材料与医疗研究

- **读分子结构或人类基因调控研究：** [[#NovaAtom-Lite]] 看分子复合物结构预测；[[#AlphaGenome 2]] 看细胞类型特异的变异效应。
- **读医疗或基因组文献：** [[#Ling 3.0 Flash Santé]] 摘录并核对临床论文证据；[[#Carbon-X]] 看语言模型如何解释已发表的遗传变异。
- **读科研模型及候选材料证据：** [[#AlphaProtein Novo]] 看酶设计论文的证据边界；[[#Botanic 1]] 看植物基因组模型的评测；[[#Room temp magnetic semiconductors]] 区分材料计算预测和已有实测。
- **研究智能体如何检索与复核证据：** [[#Sage-A1.5]] 对照任务分解与自复核；[[#OpenAI research agents]] 阅读并行分析已有数据的案例。
- **区分初步发现与已验证能力：** [[#Gene discovery]] 看候选发现与功能验证的边界；[[#Project Suncatcher]] 区分已入轨原型和未来的轨道算力计划。
- **查细胞磷酸化信号候选：** [[#AlphaFold Kinome]] 从 AlphaFold DB 查候选激酶与置信度。
- **研究神经网络的权重表示：** [[#Theta]] 把模型权重编码成可比较、可重建的表示。

### 数学、物理与模型安全

- **看安全评测、数学证明或理论物理**　[[#Claude Sabotage]] 看智能体评测，[[#VP vs VNP]]、[[#Riemann hypothesis]]、[[#Navier–Stokes]] 对照形式化与核验范围，[[#Quantum gravity]] 看量子引力预印本，[[#OpenAI scientific discoveries]] 查公司发布的证明稿和 Lean 材料。
- **查 AI 数学手稿与 Lean 核验：** [[#OpenAI math breakthroughs]] 按主题查数学稿件、证明工件和修订记录。
- **看量子纠错硬件实验：** [[#Google Quantum]] 看 Google 在 Willow 上如何制备低误差逻辑魔态。
- **核对证明或历史材料：** [[#Plasma conjecture|Grad 猜想]] 对照 Lean 证明和独立的解析算例；[[#Napoleon code cracked|马尔蒙密信]] 对照译文、原件与待定符号。
- **读本地安全模型评测：** [[#Aikido Altar]] 区分已知问题复查与真实代码审计的证据范围。
- **区分历史解读和现代安全披露：** [[#Decrypting German Enigma]] 复查 1941 年电报及档案证据；[[#OpenAI 安全披露（Hacktron）]] 查修补与防护边界。
- **核对密码迁移或数学新结果：** [[#Post-quantum cryptography]] 查产业声明和 NIST 标准；[[#OpenAI Math：Exotic Four-Spheres]] 查第 381 组手稿和 Lean 核验范围。
- **查数学命题、Lean 形式化和研究轨迹：** [[#Levent Alpöge：41 个 Lean 命题|Levent Alpöge]] 看未附证明的原始陈述；[[#Formal Papers 与 PaperLib]] 核对形式化与公理依赖；[[#HY-Math]] 看题集、解法和多次运行轨迹。

### 公司与监管披露

- **查公司披露**　[[#Anthropic S-1]] 汇总初始申报、修订和正式招股书。

## 图像生成、抠图与 3D

### AlphaAnything

- **要点：** 给预训练 RGB 生成器加 LoRA 和 alpha 解码分支，支持文生 RGBA，也能从已有图像按语义提取透明图层。
- **用处：** 生成或提取玻璃、蕾丝等半透明素材，用于后续合成；想精修已有轮廓时对照 [[#PixelMatte]]。
- **入口：** [项目与示例](https://wluli.github.io/AlphaAnything/) · [代码](https://github.com/WLuLi/AlphaAnything) · [权重](https://huggingface.co/WLuLi/AlphaAnything)。

### PixelMatte

- **要点：** 输入原图和 trimap（前景、背景、未知三值图），用像素空间扩散 Transformer 单步预测连续 alpha，不经过 VAE 压缩与重建。
- **用处：** 对已有图像做发丝、毛边和半透明边缘的精细抠图。先准备 trimap；它不负责按文字生成素材。
- **入口：** [项目与对比图](https://white-yc.github.io/pixelmatte/) · [论文](https://arxiv.org/abs/2611.34929)。

### MatAnyone-E

- **要点** 在 MatAnyone 2 上加入稀疏记忆传播。先用低分辨率找出不确定的边缘，再只对这些位置做高分辨率匹配，并用轻量解码器输出连续的 alpha。
- **用处** 研究如何在 4K 视频中保留发丝、半透明材质和跨帧稳定性。作者用单张 H200 和 `torch.compile` 测得 4K 约 28.6 FPS，峰值显存约 3.1 GB。项目有样片和论文，仓库仍将推理代码和权重列为待发布。
- **入口** [项目与 4K 对照](https://shuyun-wang.github.io/projects/MatAnyone-E/) · [论文](https://arxiv.org/abs/2610.35724) · [仓库与发布进度](https://github.com/Shuyun-Wang/MatAnyone-E)。

### Ming-Image-0.2-Design

- **要点：** inclusionAI 的 6B DiT 视觉设计生成模型，重点是复杂构图、光照和图中文字渲染，支持结构化设计提示。
- **用处：** 做电商主图、UI 草案和空间效果图；交付前单独检查图中文字。此模型卡主任务是设计图生成，别与另列的 `Ming-Image-0.1-Design-Layer` 图层拆分权重混用。
- **入口：** [模型卡与权重](https://huggingface.co/inclusionAI/Ming-Image-0.2-Design) · [推理代码](https://github.com/inclusionAI/Ming-Image)。

### HeadAnything

- **要点：** 输入同一个人的少量图像，联合生成与各张图对应的 3D 头部网格；保留各图的表情和视角，同时利用其他图补全不可见区域。
- **用处：** 研究头像网格或多视图头部重建。项目页可交互查看网格；官方代码库核查时仍标为待发布。
- **入口：** [项目、论文与交互示例](https://kocasariumut.github.io/HeadAnything/) · [官方仓库](https://github.com/kocasariumut/HeadAnything)。

### FAB

- **要点：** Fast and Accurate Body Estimation 从图像预测人体关节、稠密表面点与接触，再拟合 SMPL 人体；视频管线可把姿态放进统一的米制场景。FAB-L 的单人端到端实时结果是在 RTX 4070 Ti SUPER 上测得的。
- **用处：** 从视频提取人体动作、脚地接触，或把动作映射到 Unitree G1 的仿真参考轨迹。权重仅限研究与非商业用途，部分人体模型需另行获取。
- **入口：** [项目与对比](https://www.jinkuncao.com/FAB/) · [代码](https://github.com/noahcao/FAB) · [权重与许可](https://huggingface.co/noahcao/FAB)。

### Depth Pro 2

- **要点：** Apple 的单目米制深度估计，从普通相机的单张图、视频或直播流预测以米为单位的逐像素深度，重点是物体边缘和跨帧稳定性。
- **用处：** 试深度遮挡、视频几何或距离估算。先用 S 版做对照，有已知焦距和距离时用来校验；官方发布了推理代码和研究用途权重，未发布训练或评测代码。
- **入口：** [项目与示例](https://apple-aiml-research.github.io/ml-depth-pro-2/) · [推理代码](https://github.com/apple-aiml-research/ml-depth-pro-2) · [权重索引](https://huggingface.co/apple/DepthPro2)。

### OpenVisionBanana

- **要点：** 在公开数据上微调 FLUX.2 Klein 4B／9B，把分割、相对深度和表面法线等六项任务统一成生成 RGB 图，再按规则解码；不另加任务专用预测头。
- **用处：** 复现生成式视觉感知，比较单次预测与多次投票的精度和成本。它的相对深度不要当作 [[#Depth Pro 2]] 的米制距离；发布的权重适用 FLUX 非商业许可。
- **入口：** [项目与实验](https://openvisionbanana.github.io/) · [训练及评测代码](https://github.com/OpenVisionBanana/OpenVisionBanana) · [权重](https://huggingface.co/FunAILab/Open-Vision-Banana)。

### WeVisOne-VL

- **要点：** 腾讯微信视觉团队在 Qwen3-VL 上接入轻量像素解码器，用一个模型做定位、计数、OCR、分割和 alpha 抠图，可输出点、框、掩码或连续透明度。
- **用处：** 用自然语言找商品或道具，并把对应轮廓交给标注或合成流程。可先用 2B 权重试跑，再与 4B 对照小物体、遮挡和目标不存在的样本。
- **入口：** [官方项目与论文](https://tencent.github.io/WeVisOne-VL/) · [推理代码](https://github.com/Tencent/WeVisOne-VL) · [2B 权重](https://huggingface.co/tencent/WeVisOne-VL-2B) · [4B 权重](https://huggingface.co/tencent/WeVisOne-VL-4B)。

### Jeveration

- **要点：** 在冻结的 Qwen3.5-4B 上加共享 LoRA 和任务头，并行预测整张 512×512 图的图像码。同一套权重兼做文生图、图生图、分割、深度和法线预测。
- **用处：** 对照单次前向与多步采样的速度、质量和任务覆盖。论文的约 78 ms 是单张 H200、批量 1、含解码的结果；权重需配项目代码和底座使用。
- **入口：** [项目与演示](https://carol-lyh.github.io/Jeveration/) · [代码](https://github.com/Carol-lyh/Jeveration) · [权重](https://huggingface.co/linlinlinlinsdada/Jeveration)。

### MAVE

- **要点：** 从电影镜头恢复相机、人物运动和深度，约束智能体在 Blender 中搭建可编辑的 3D 草模，再以几何证据检查。产物是可编辑场景与逐帧对齐的草模视频，不是高保真扫描。
- **用处：** 改机位或走位后再渲染，用于预演或约束视频生成。MAVEBench 标注及评测已发布，原影片需申请；仓库将完整 MAVE 实现及 MAVEData-3K 标为待发布。
- **入口：** [项目与示例](https://yfchang-cv.github.io/MAVE/) · [论文](https://arxiv.org/abs/2611.22464) · [仓库与发布状态](https://github.com/yfChang-cv/MAVE) · [MAVEBench 标注](https://huggingface.co/datasets/yfChang/MAVE) · [原片申请](https://huggingface.co/datasets/yfChang/MAVE-film)。

### Bria RMBG 3.0

- **要点：** 把 Bria FIBO 2.0 微调并蒸馏为四步自动背景移除模型；输入原图，不用准备 trimap，输出软 alpha 蒙版。
- **用处：** 批量处理商品图、毛发、镂空和运动模糊边缘；自动结果不理想时可对照 [[#PixelMatte]]。Hugging Face 权重需登录接受条款，仅限非商业用途；商业部署另看官方 API 或授权。
- **入口：** [模型卡、权重与 API 说明](https://huggingface.co/briaai/RMBG-3.0)。

### Ideogram 4.6

- **要点：** Ideogram 的生成与精细编辑模型，常规生成最高 4K。Precise Edit 支持可选蒙版和区域约束；多轮修改可复用上一步的图。
- **用处：** 改商品颜色、材质或局部构图；要求大图在修改后保留原尺寸时，按 API 文档使用区域编辑，不要把它与全图生成的 4K 上限混为一谈。
- **入口：** [官方模型页与样例](https://ideogram.ai/models/4.6/) · [Precise Edit API](https://developer.ideogram.ai/api-reference/images/precise-edit/ideogram-4-6)。

### Ideogram Vector

- **要点：** Ideogram 的托管矢量工具。文生矢量和位图转矢量是两套接口，都输出可编辑的 SVG；位图接口支持 JPEG、PNG 和 WebP。
- **用处：** 做标志、贴纸、印刷图或需要在多个尺寸使用的插画。用矢量编辑器检查路径、文字轮廓和复杂渐变；它不是 [[#Ideogram 4.6]] 的位图局部编辑接口。
- **入口：** [官方网页与样例](https://ideogram.ai/models/vector/) · [文生 SVG API](https://developer.ideogram.ai/v2/api-reference/vectors/generate-svg) · [位图转 SVG API](https://developer.ideogram.ai/v2/api-reference/vectors/image-to-svg)。

### Fibo 2.0

- **要点：** Bria 用 VGL 结构化 JSON 表达画面条件。Dev 是完整模型，可生成图像，也支持多参考与蒙版编辑；Edit Turbo 只负责编辑，用四步完成推理。
- **用处：** 批量制作商品图或版式变体时可把 JSON 纳入版本管理，只改需要变化的字段。Hugging Face 权重须登录接受非商业条款，商用需和 Bria 另行签约。
- **入口：** [Dev 模型卡和权重](https://huggingface.co/briaai/Fibo-2.0-dev) · [Edit Turbo 模型卡和权重](https://huggingface.co/briaai/Fibo-2.0-edit-turbo)。

### Kling Image 4

- **要点：** 可灵 Kling Image 4.0 将理解与生成放在统一架构中，支持文生图、多参考图和最多 10 张联动套图。官方 API 的单图与套图最高原生 8K，长图技能最高 2K。
- **用处：** 做产品套图、分镜或电商详情页，出稿后人工核对小字、数字和品牌名称。可从 Creative Studio 或官方 API 使用。
- **入口：** [官方更新日志](https://kling.ai/release-note/release-notes/Kling_Image_4) · [用户指南](https://kling.ai/quickstart/kling-image-4-user-guide) · [API 文档](https://kling.ai/document-api/api/usage-guide/kling-image-4-0)。

### Seedream 5.5

- **要点：** 字节跳动 Seed 的图像生成与编辑模型，重点是连续局部修改、原生透明／半透明 RGBA，以及图层拆分。ModelArk API 每次拆分最多返回 1 张底图和 99 个图层，可附普通文字层的 OCR、位置和近似样式。
- **用处：** 做透明商品素材、海报改版和本地化。文字数据需要设计工具再编辑、合成；多轮修改后仍应检查本应保留的细节。BytePlus 企业联系表与 API 文档是不同入口。
- **入口：** [Seed 官方示例](https://seed.bytedance.com/en/seedream5_5) · [ModelArk 接入与示例](https://docs.byteplus.com/en/docs/modelark/seedream-5-5) · [BytePlus 企业联系](https://www.byteplus.com/en/contact-us/seedream5-5)。

### MiniMax Image tutorial

- **要点：** AI Search 的第三方教程《New top local AI image editor is here! Fast & 4K》，演示 MiniMax H3-Image 的本地 ComfyUI 工作流。官方模型开放权重，做静态图的文生图、多参考生成和编辑，最高 4K、最多 16 张参考图。
- **用处：** 视频从 05:40 看安装、12:20 看图像编辑、16:32 看低显存方案。低显存与出图速度取决于具体量化、分辨率和硬件，不要把视频案例当最低配置保证；部署前看模型许可。
- **入口：** [AI Search 原视频](https://www.youtube.com/watch?v=Er0740eVIEw) · [视频章节备用](https://postsingularityinstitute.ch/en/syntheses/UCIgnGlGkVRhd4qNFcEwLL4A_Er0740eVIEw/) · [MiniMax 官方发布](https://www.minimax.io/blog/minimax-h3-image) · [权重与工作流](https://huggingface.co/MiniMaxAI/MiniMax-H3-Image)。

### IDOL

- **要点** Speridlabs 从单张物体照片或渲染图生成可转动查看的 3D Gaussian Splatting 物体，补绘未观察到的面，输出标准 `.ply`。可选约 3.3 万至 105 万个高斯点。
- **用处** 做商品或道具的新视角预览，也可以作为 [[#Budget3D]] 的基线。官方 SDK 报告峰值显存约 7.2 GB，本地推理所用的 DINOv3 和 FLUX.2 组件需先取得访问权限。
- **入口** [项目与样例](https://speridlabs.com/research/idol) · [推理 SDK](https://github.com/speridlabs/idol-sdk) · [模型卡与权重](https://huggingface.co/speridlabs/idol)。

### Budget3D

- **要点：** 将 BudgetPix 的算力自适应分词移植到 Idol 与 Idol-Turbo，从单图生成 3D Gaussian Splatting。用同一套权重在推理时选 token 预算，优先把空白和变化小的区域合并成更粗的 token。
- **用处：** 同输入、同种子对比 40% 到 100% 预算下的细节、速度与峰值显存。项目测速把采样与解码、渲染分开；这是对 Idol 的社区扩展，代码和权重可用，技术报告待发布。
- **入口：** [项目、测速与演示入口](https://budgetany.github.io/budget3d/) · [代码](https://github.com/BudgetAny/Budget3D) · [Idol-Turbo 权重](https://huggingface.co/BudgetAny/Budget3D-Idol-Turbo)。

### SplatAnything

- **要点：** 浙大与腾讯混元等的 InfiniSplat v3，用高斯间距归一化统一不同尺度的 3DGS 重建。输入有重叠的 RGB 图像；可以估相机，也可以用已知的相机位姿和内参。
- **用处：** 从物体、房间、街景或 360° 全景做新视角浏览。输出含高斯 PLY、点云、相机和深度，不是可直接编辑的网格；与 [[#Budget3D]] 的单图生成不同。机构项目使用前看仓库许可中的登记条款。
- **入口：** [项目与样例](https://zju3dv.github.io/SplatAnything/) · [代码、权重索引与许可](https://github.com/zju3dv/SplatAnything) · [论文](https://arxiv.org/abs/2611.08264)。

### Hi3D 1.0

- **要点：** 基于 Sparc3D 的几何细化模型。输入同一物体的参考图和粗网格，经多轮细化输出高分辨率网格；1536³ 指稀疏网格的提取分辨率，不是面数。
- **用处：** 为已有粗模补表面浮雕和边角几何。公开包包含推理代码与权重，不含训练或评测代码；官方最高分辨率档实测用 96 GB H20，可先试在线演示。
- **入口：** [官方开放公告](https://www.hi3d.ai/hi3d-1-0-open-source) · [代码、技术报告与硬件条件](https://github.com/hi3d-official/Hi3Dv1.0) · [权重](https://huggingface.co/hi3d-official/Hi3Dv1.0) · [官网推荐的在线演示](https://huggingface.co/spaces/ilcve21/Sparc3D)。

### PURE

- **要点：** 用没有 3D 标签的视频后训练 Pi3、DA3 和 VGGT。用单目深度、动态掩码与跨帧匹配约束几何，让前馈重建更适应有物体运动的场景。
- **用处：** 上传视频或图像序列试深度、相机位姿和彩色点云。项目的 2,000 帧演示是分片离线累积而非实时重建，片段交界和快速移动处仍可能有错位或重影。
- **入口：** [项目与样片](https://funnyguy525.github.io/PURE-Page/) · [论文](https://arxiv.org/abs/2610.14698) · [代码](https://github.com/IGL-HKUST/PURE) · [权重](https://huggingface.co/cyun9286/PURE) · [在线 Studio](https://huggingface.co/spaces/cyun9286/PURE-Studio)。

### Iris-Z

- **要点：** Speridlabs 用同一组生成模型权重做文本生成图像和配套深度、照片估深度、按深度图生成图像，不另设专门的深度网络。
- **用处：** 做 RGB-D 素材或用几何约束画面；输出是相对对数深度，不能直接作为米制距离。权重为 FLUX 非商用许可，运行还要获取需接受条款的 FLUX.2 自编码器。
- **入口：** [项目与演示](https://speridlabs.com/research/iris-z) · [推理 SDK](https://github.com/speridlabs/iris-z-sdk) · [模型卡与权重](https://huggingface.co/speridlabs/iris-z)。

### GaussiAnimate

- **要点：** 从已有的时序一致 4D Gaussian Splatting 或网格序列提取运动骨架，并用贴近表面的形变骨表达衣物、软组织等非刚性变化。分部运动匹配负责把观察到的形变迁移到新姿态。
- **用处：** 给已有的动态资产绑骨并重做动作。输入不是任意一张图；研究代码已公开，发布包未打包实验数据和检查点。
- **入口：** [项目、论文和动态样例](https://cookmaker.cn/gaussianimate/) · [研究代码与输入说明](https://github.com/Net-Maker/GaussiAnimate)。

### UniForge 3D

- **要点：** 从同一物体的少量照片生成完整 3D 资产，无需预先给定相机位姿。重建与生成共享由锚点视图确定的坐标系，尽量保住已拍到的细节，并补齐看不见的部分。
- **用处：** 照片覆盖不全时做物体资产草稿，把可见面和补全面分开检查。作者提供推理代码和预训练模型用法；代码的 MIT 许可不覆盖权重，默认去背组件也有单独的商用条件。
- **入口：** [官方项目与对比](https://xishuxishu.github.io/uniforge3d-project/) · [推理代码与许可](https://github.com/xibushu/UniForge3D)。

### Krea 3

- **要点：** Krea 的原生 2K 改图模型，主打改背景、材质和局部细节时保留商品标识或角色外观。11 月技术报告列出最多 8 张参考图，高于首发的 6 张；接入时按所选服务确认上限。
- **用处：** 在线批量换背景、做商品颜色变体，再抽查标签文字、商标和未指定区域有没有漂移。可通过网页或托管 API 使用。
- **入口：** [官方发布、样例与 API 接入](https://www.krea.ai/blog/introducing-krea-3) · [技术报告](https://www.krea.ai/blog/krea-3-technical-report)。

### FLUX 3 Image Klein

- **要点：** Black Forest Labs 的 5.6B 图像模型，支持指令改图、文生图、最多 10 张参考图和边界框布局。蒸馏版适合快速出图，未蒸馏 Base 适合微调。
- **用处：** 用 Diffusers 或 ComfyUI 本地改图，按文档配合提示词增强器；也可走最高 4K 的托管 API。下载权重需接受 FLUX Kommunity License，商用前看对应条款。
- **入口：** [官方模型页](https://bfl.ai/models/flux-3-image-klein) · [权重集合](https://huggingface.co/collections/black-forest-labs/flux-3-image-klein) · [部署与 API 文档](https://docs.bfl.ai/flux_3/flux3_image_klein)。

### MOSS-Image

- **要点：** OpenMOSS 的 5B 文生图系列，有 Base 和 SFT 型号。既接受普通提示词，也能用 JSON 定义文字、物体及各自的边界框；官方给出 4K token 的提示词上限。
- **用处：** 做海报、封面、图文版式时，把文字内容和元素位置写成结构化输入，再检查错字和偏位。提供 Apache-2.0 权重、Diffusers 推理代码与网页 Demo；边界框不等于输出可编辑图层。
- **入口：** [官方项目、Demo 与 Base／SFT 权重](https://openmoss.ai/MOSS-Image/) · [推理、排版指南与代码](https://github.com/OpenMOSS/MOSS-Image)。

### InfiniSplat v2

- **要点：** 从同一场景的多张照片前馈重建 3D Gaussian Splatting，有无已知相机位姿均可。方法固定几何分支、学习高斯外观与不透明度，用后者压低不一致点造成的伪影。
- **用处：** 试物体或场景的新视角渲染，重点检查大角度换机位时的穿帮。保留 v2 作为有公开代码和 Demo 的对照基线；[[#SplatAnything]] 是同系列的 v3，不是 v2 的别名。
- **入口：** [项目、论文与可交互样例](https://zju3dv.github.io/InfiniSplat2/) · [v2 代码与部署](https://github.com/zju3dv/InfiniSplat/blob/main/InfiniSplat_v2/README.md) · [在线 Demo](https://huggingface.co/spaces/Edisoneh/InfiniSplat2)。

### GenIA

- **要点：** Meta 和图宾根团队的 3D 物体重建框架。从单图、少量静态视图或单目视频出发，用几何与外观约束让生成结果对齐输入，而不是重新训练 SAM 3D Objects。可输出统一坐标系的高斯、网格和逐帧位姿。
- **用处：** 比较遮挡区域的补全与已观测区域的贴合程度；视频还可看物体运动。已发布研究代码，许可为 CC BY-NC 4.0，复现还需接受 SAM 3D Objects 权重条款。
- **入口：** [项目、论文和对照样例](https://facebookresearch.github.io/GenIA/) · [代码、依赖与许可](https://github.com/facebookresearch/GenIA)。

### Iris-3B

- **要点：** Speridlabs 的 3B 像素空间扩散模型，不经 VAE 压缩，直接生成像素。研究还用同一生成先验派生了单目深度估计和 4 倍图像修复模型，另有快速出图的 Turbo 权重。
- **用处：** 比较直接像素建模对细节的影响，或者试深度与旧图修复；相对深度不应当作米制距离。已发布 Apache-2.0 权重、代码和演示；它不是已收录的 FLUX 系 [[#Iris-Z]]。
- **入口：** [项目、论文与演示](https://speridlabs.com/research/iris) · [权重与任务说明](https://huggingface.co/speridlabs/iris-3b) · [训练和推理代码](https://github.com/speridlabs/iris-3b)。

### DistScene

- **要点：** 用物体生成器合成训练资产，经摆放和物理检查组成场景，再蒸馏给整景生成模型。推理时从单张参考图联合生成环境和物体，并在场景条件下细化单物体几何。
- **用处：** 看同一场景里多件物体的关系和局部几何，而非只比较一张渲染图。已公开论文和可交互的压缩预览；项目页仍把代码、检查点和数据集标为待发布，预览资产不是模型权重。
- **入口：** [项目和交互式 3D 样例](https://coolbeam.github.io/DistScene/) · [论文](https://arxiv.org/abs/2610.06960) · [预览资产](https://huggingface.co/coolbeam/DistScene-preview-assets)。

### Nano Banana 2.1

- **要点：** Google 基于 Gemini 3.6 Flash 的托管图像模型，接收文本与图片，可生成或编辑图像并返回文本；官方模型卡列出最长约 1M token 输入上下文。
- **用处：** 多轮改海报、信息图或商品图，逐次检查局部修改、人物一致性和多语种小字。模型卡明确提示小字、长段落及遮罩编辑仍可能失真；经 Google 产品与 API 使用，不是本地权重。
- **入口：** [Google DeepMind 官方模型卡](https://deepmind.google/models/model-cards/nano-banana-2-1/) · [Gemini API 图像生成文档](https://ai.google.dev/gemini-api/docs/image-generation)。

### PixelUMM

- **要点：** NVIDIA 的统一理解与生成实验。基于 Qwen3-8B 的单个 Transformer 同时处理文本、干净像素和带噪像素，不使用视觉编码器或 VAE；支持图像、视频理解与生成。
- **用处：** 对照统一像素空间建模的优缺点，特别看天空等平滑区域的块状伪影。公开检查点用线性像素头，不是论文讨论的卷积头；模型许可限非商业研究或评估。
- **入口：** [项目、论文与消融实验](https://nv-tlabs.github.io/PixelUMM/) · [代码](https://github.com/nv-tlabs/PixelUMM) · [模型卡与权重](https://huggingface.co/nvidia/PixelUMM)。

### Ideogram 4.5

- **要点：** 原生 2K 的托管图像编辑模型，针对多轮编辑中的色偏、像素位移和伪影累积。官方列出四档质量，可通过 Ideogram 应用、MCP 或 API 使用。
- **用处：** 固定一张商品图或设计稿做多轮背景、材质和局部调整，比较修改区域和未修改区域。保留为与 [[#Ideogram 4.6]] 比速度、费用和细节保真度的版本基线。
- **入口：** [官方模型页、逐轮对比与 API 入口](https://ideogram.ai/models/4.5/)。

### FLUX 3 Image

- **要点：** Black Forest Labs 的图像生成和编辑型号。可联合使用文本、最多 10 张参考图和布局框，官方产品页展示原生 2K 与 4K 输出。
- **用处：** 做物体摆位、商品组合、局部替换与多参考合成。走官方体验或托管 API；产品页另列商业权重咨询，不能把它和可下载的 [[#FLUX 3 Image Klein]] 权重混用。
- **入口：** [产品、对照与商业接入](https://bfl.ai/models/flux-3-image) · [官方模型与 API 文档](https://docs.bfl.ai/flux_3/flux3_image_overview)。

### Point2Part

- **要点：** 将物体分件表述为完整划分，每个目标部件给一个 3D 点提示；输出部件互斥且覆盖整体。支持拆分已有网格，也可从单图生成带分件的 3D 物体。
- **用处：** 看如何做可单独移动的物体组件或检查分段边界；完整划分不等于自动知道关节、材料或物理属性。仓库把代码和检查点列为待发布。
- **入口：** [项目、论文和可交互部件](https://henrytsui000.github.io/Point2Part/) · [仓库和发布进度](https://github.com/henrytsui000/Point2Part)。

### Ming-Image-0.1-Design

- **要点：** inclusionAI 的 6B 文生图设计模型，面向 UI、信息图和带文字的版式；模型卡列出原生 RGBA 透明背景输出，权重采用 MIT 许可。
- **用处：** 做透明素材、设计稿或排版草图，并检查文字拼写与透明边缘。这次链接是 0.1 生成版，不是 [[#Ming-Image-0.2-Design]]，也不是另发的 0.1 图层拆分权重。
- **入口：** [0.1 模型卡、样例与权重](https://huggingface.co/inclusionAI/Ming-Image-0.1-Design) · [官方推理代码](https://github.com/inclusionAI/Ming-Image)。

### Mira-Scene

- **要点：** 从单张图分割物体，用逐像素对齐的规范坐标图和体素表示恢复物体的局部形状、位置及尺度，再组装为 3D 场景。
- **用处：** 试单图重建后移动或重新布置单个物体，重点检查遮挡区域的补全、物体摆位和尺度。代码和坐标图检查点已公开；检查点不是独立的图转 GLB 模型，完整流程还需要外部组件。
- **入口：** [项目、流程和 3D 对照](https://vast-eden.ai/?p=mira-scene) · [代码和依赖](https://github.com/VAST-AI-Research/Mira-Scene) · [坐标图模型卡](https://huggingface.co/Yang-Tian/Mira-Scene)。

### Supra2-IMG

- **要点：** SupraLabs 的约 105M 参数文生图扩散 Transformer，官方模型卡列出 256×256 分辨率，用合成图文数据从头训练。
- **用处：** 做小参数文生图实验，检查构图、物体数量和可读文字；不要把作者针对模型大小的评价外推到高分辨率商用画质。提供 Apache-2.0 检查点，实际内存还要计入独立文本编码器和运行时。
- **入口：** [模型卡、样图和权重](https://huggingface.co/SupraLabs/Supra2-IMG)。

### Unlimited SVG

- **要点：** 百度的图像转 SVG 项目，把视觉内容转换成包含坐标、文字和图层的可渲染代码，模型每 token 约激活 0.5B 参数。已提供代码、模型卡和在线演示。
- **用处：** 把截图、图表、图标和版式转成可编辑的矢量草稿。重点核对小字、遮挡和图层分组；输出 SVG 不等于恢复了原始设计稿。
- **入口：** [项目与对照样例](https://unlimited-svg.github.io/) · [代码](https://github.com/baidu/Unlimited-SVG) · [模型卡与权重](https://huggingface.co/baidu/Unlimited-SVG)。

### BEN3

- **要点：** BackgroundErase 的前景分割模型。保留冻结生成器提出的三个软掩码，由融合网络综合选择边界，而不是整张图只用一个候选。
- **用处：** 对照抠图里的细发丝、孔洞和相邻物体，优先检查实际素材上的边界质量。已上线 BackgroundErase API；旧 BEN、BEN2 的权重入口不是 BEN3 下载页。
- **入口：** [研究、论文和分割对照](https://backgrounderase.com/research/ben3) · [API 发布说明](https://backgrounderase.com/blog/ben3-is-live)。

### AnyStitch

- **要点：** 用相机位姿和深度把有明显视差的照片投影到公共视图，再用扩散模型合成缺口并处理重影。仓库提供改进版 v1 和论文检查点。
- **用处：** 拼接近景和远景相对位移大的照片；分清原始像素与生成补全。复现论文用原检查点和旧推理入口；项目依赖其他几何与图像底模，不能把演示最大尺寸当成通用能力。
- **入口：** [项目与交互对照](https://cecret3350.github.io/AnyStitch/) · [推理代码、检查点与复现条件](https://github.com/cecret3350/AnyStitch)。

### FLUX 3.1 Image

- **要点：** Black Forest Labs 的托管图像生成与编辑更新，支持多参考、局部修改与最高 4K 输出。提供 fast 和 quality 两档功能相同、速度与细节取舍不同的服务。
- **用处：** 批量改商品图时先用 fast 试成本，再用 quality 比文字、纹理和多参考一致性。已在 Image Studio 和 BFL API 提供；企业权重授权不等于已经公开下载，也不是 [[#FLUX 3 Image Klein]]。
- **入口：** [官方发布、分辨率与模式对照](https://bfl.ai/blog/flux-3-1)。

### Hy3D 3.6

- **要点：** 腾讯的专业 3D 资产生成模型，强调根据参考图还原轮廓、细节和高面数几何，并生成 PBR 材质贴图。官方发布确认腾讯云 TokenHub API 及创作产品接入。
- **用处：** 做角色、服饰或复杂道具的高模草稿；生产前再检查拓扑、面数、UV 和材质。该公告说的是服务发布，不是公开权重。
- **入口：** [腾讯官方发布、样例与接入说明](https://www.tencent.com/tencent-launches-hy3d-3-6-to-advance-professional-3d-asset-generation/)。

### Entity3R

- **要点：** 从多视角图像或视频联合估计相机、深度与类别无关的 3D／4D 实体掩码。用全局对象查询做跨视角、跨时间分割，不依赖事后聚类。
- **用处：** 对照动态场景中的物体身份连续性、遮挡和细小边界。项目有论文和演示，仓库仍把完整代码和 EntityWorld 数据列为待发布。
- **入口：** [项目与重建演示](https://liujf1226.github.io/Entity3R/) · [论文](https://arxiv.org/abs/2611.35909) · [发布进度](https://github.com/LiuJF1226/Entity3R)。

### Nano Banana 3

- **要点：** Google DeepMind 的托管图像生成与编辑模型，支持多轮参考图编辑、透明素材和分层输出。官方页面展示 2K、4K 与 8K 结果；具体输出档位依产品入口和 API 规格。
- **用处：** 给同一商品或角色做多张构图一致的设计稿，或为海报和广告拆出可复用素材。交付前逐张检查小字、细边和透明区域；与 [[#Nano Banana 2.1]] 是不同版本，不是本地权重。
- **入口：** [Google DeepMind 官方模型页与示例](https://deepmind.google/models/nano-banana/nano-banana-3/) · [Gemini API 图像生成文档](https://ai.google.dev/gemini-api/docs/image-generation)。

### Ideogram 4.6 Dev

- **要点：** 9.3B 开放权重的精准图像编辑模型，支持多参考和最高 4096 × 4096 像素的输出，可选 BF16、FP8 和 NF4；官方称量化版可装入单张 24 GB 显卡。
- **用处：** 本地做商品图和局部改稿，先用较小分辨率测试保留区域、文字和显存；托管 [[#Ideogram 4.6]] 的 Precise Edit 还有未包含在 Dev 版的组件。代码为 Apache-2.0，权重另有许可，商用前核对条款。
- **入口：** [规格、安装与许可](https://ideogram.ai/models/4.6-dev/) · [官方权重与模型卡](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev)。

### Neural Deformable Optimizer

- **要点：** NeDO 是布料仿真的可迭代学习型求解器，以隐式积分的增量势能做无监督训练，求解过程中仍可加入防穿透的数值步骤。作者在单卡测试中展示了 4.5 万三角形双层衣物的实时仿真。
- **用处：** 试多层衣物、柔性材质和碰撞约束；按帧时、残差与穿透率比较不同迭代预算。作者结果不是对任意网格、材质或硬件的保证。
- **入口：** [项目页、论文与实测演示](https://zhoujingyu.com/nedo/) · [求解器代码与复现说明](https://github.com/zhojyu/nedo)。

### USDCraft v2

- **要点：** NVIDIA 等团队把照片转成带物理定义的分件程序，覆盖刚体、线缆、薄壳和软体，再用 Isaac Sim 的动作测试筛查生成的 USD；用失败案例改进生成流程。
- **用处：** 为仿真准备可拉、可折或可抓取的资产。先对照 DailyAct 的动作测试，再验证自己任务所需的接触、关节约束和材料参数，不只看资产外观。
- **入口：** [项目页、动作样例与 DailyAct](https://nvlabs.github.io/USDCraft/v2/) · [官方代码](https://github.com/NVlabs/USDCraft) · [Daily-10K 数据集](https://huggingface.co/datasets/nvidia/USDCraft-Daily-10K)。

### Ref-Renderer

- **要点：** 用无纹理的粗 3D 几何指定物体位置，用每个物体一次编码并缓存的参考图指定外观。在相机移动时，生成开场画面外的新入镜物体，并让它们保持可识别的外观。
- **用处：** 对照粗几何与参考图如何分工，特别是换视角后新增物体是否保留花纹、形状和身份。不等同于从视频恢复高精度 3D；项目页当时仍标注代码待发布。
- **入口：** [作者项目页、论文与交互对照](https://aawangas.github.io/ref-renderer/)。

### GeoStitch

- **要点：** 将有重叠的照片或视频放到多视点 3D 画布上，交替修正相机参数和场景深度；视频再利用邻帧一致性。目标是减少仅用 2D 变形造成的折线、拉伸和重影。
- **用处：** 拼接近景遮挡或存在大视差的双相机画面，检查接缝直线、空洞与视频抖动。项目页提供演示，代码标注待发布；与 [[#AnyStitch]] 可做同样例对照。
- **入口：** [项目页与拼接对照](https://geostitch.github.io/) · [论文](https://arxiv.org/abs/2612.07843)。

### Generate, Track, Match

- **要点：** GTM 把源和目标 3D 形状从多个视角渲染成图像，用预训练视频模型生成过渡，再追踪像素并反投影到 3D，融合成稠密的对应关系；不需要专门训练形状匹配模型。
- **用处：** 试不同网格或不同姿态间的部件对应、着色迁移和对齐。检查生成过渡是否把类似零件接错；Objaverse-AniMatch 提供复杂拓扑的评测样例。
- **入口：** [项目说明、方法与基准](https://generate-track-match.github.io/) · [论文](https://arxiv.org/abs/2612.05610) · [作者仓库](https://github.com/royvelich/gtm)。

## 音视频生成与媒体超分

### Steppe

- **要点：** ComfyUI 的生成式潜空间超分节点。直接放大兼容 VAE 的 latent，单次 2×、可串两次到 4×，不需要让基模型再采样；Wan VAE 路线支持视频 2× 插帧。
- **用处：** 插在已有生成工作流的解码前；先确认 Wan 2.1／Qwen-Image 或 FLUX.2 等工作流用的是哪一类 VAE。FLUX.2 路线在仓库中列为图像超分。
- **入口：** [ComfyUI 节点与示例工作流](https://github.com/tensorforger/ComfyUI-Steppe)。

### Kandinsky Video Super Resolution 2.0

- **要点：** Kandinsky 6.0 的视频超分，接受已有短片，无需文本提示；两步蒸馏模型支持 2×、2.25×、4×，官方管线支持最长 15 秒片段。
- **用处：** 放大低分辨率素材或生成短片。抽查运动边缘和跨帧纹理，避免把生成细节误当成原始信息。官方 Diffusers 版只处理画面，需要时把原音轨合回；这不是 [[#Kandinsky 6.0 Video]] 的同步音视频生成底模。
- **入口：** [代码、CLI 与 ComfyUI](https://github.com/kandinskylab/kandinsky-video-sr) · [VSR 2.0 权重](https://huggingface.co/kandinskylab/Kandinsky-6.0-VSR-2.0-distilled2steps-Diffusers)。

### Kandinsky Image Super Resolution 2.0

- **要点：** 面向静态图像的 Diffusers 超分管线，同一套权重支持 2×、4×，分块推理并融合重叠边缘。
- **用处：** 放大照片、设计图或单张静帧。有小字或需保留原貌时，对照原图检查细节；连续视频优先看 [[#Kandinsky Video Super Resolution 2.0]]。
- **入口：** [代码与示例](https://github.com/kandinskylab/kandinsky-image-sr) · [ImageSR 2.0 权重](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0)。

### MAGI-2

- **要点：** Sand.ai 的 480B 音视频生成模型，约 28B 激活；官方发布文给出的输出上限为 30 秒、1080p、25 fps，支持同步音频、多媒体参考、时间线控制和视频编辑。1080p 输出包含超分环节。
- **用处：** 试多镜头编排、参考素材约束和声音同步；旗舰版发布文将开源和完整技术报告列为后续事项，不要把旧 Preview 当作 480B 旗舰权重。
- **入口：** [官方发布文与样片](https://sand.ai/blog/magi-2/) · [官方 Playground](https://platform.sand.ai/app/playground/)。

### LongCat-Video-Avatar 1.6

- **要点：** 美团的音频驱动人像视频模型，支持以音频、文本和可选参考图生成视频，也能按音频续写。1.6 重点改善口型、表情协同和长段身份漂移；报告展示超过 10 分钟的结果。
- **用处：** 用有授权的肖像和音频测试口播、歌唱或长镜头，分段检查口型和人物一致性。推理代码与 1.6 权重已释出，官方流程还需 LongCat-Video 底模；长时长不等于实时生成。
- **入口：** [项目与样片](https://meigen-ai.github.io/LongCat-Video-Avatar-1.6-Page/) · [技术报告](https://arxiv.org/abs/2611.18822) · [代码](https://github.com/meituan-longcat/LongCat-Video) · [1.6 权重](https://huggingface.co/meituan-longcat/LongCat-Video-Avatar-1.6)。

### FastFrames

- **要点：** Apple 的双步自回归视频扩散，优化 KV 缓存更新和像素解码。作者报告 480p 稳态延迟：1.3B 在单张 B200 上约 36 ms，14B 在八张 B200 上约 45 ms；每次生成 1 个潜空间帧并解码成 4 个 RGB 帧。
- **用处：** 研究可响应镜头操控或场景输入的视频生成。是生成新帧，不是给已有视频插帧；上述数字不含文本编码、数据传输和显示，也不是普通显卡的性能。
- **入口：** [项目、论文及交互演示](https://apple-aiml-research.github.io/ml-fastframes/) · [代码与 S／L 权重入口](https://github.com/apple-aiml-research/ml-fastframes) · [测速口径](https://github.com/apple-aiml-research/ml-fastframes/blob/main/docs/inference.md)。

### MovieRoll

- **要点：** 腾讯混元等团队的长视频滚动生成框架，用窗口去噪和分层 KV 缓存减轻续写漂移。支持单提示或按顺序写多个事件；有 480p 的 Base 和五步蒸馏的文生／图生视频版本。
- **用处：** 比较单个长镜头和多个连续事件的角色、画风与构图稳定性，可从官方 10／30／60 秒参数例子起步。权重需登录接受条件，许可有地区限制；原生示例的硬件要求不低。
- **入口：** [项目与样片](https://tencent-hunyuan.github.io/MovieRoll/) · [训练与推理代码](https://github.com/Tencent-Hunyuan/MovieRoll) · [权重与许可](https://huggingface.co/yunyangge/MovieRoll)。

### ReDiverse

- **要点：** 少步扩散蒸馏有时令同一提示词换种子仍很相似。论文发现首步中间层的激活变化集中到少数方向，用 LoRA 微调（FT）或注入教师激活方向（TF）恢复多样性。
- **用处：** 对照同提示、同一组种子的构图变化，同时检查提示遵循和画质；TF 不训练学生，但仍需从教师估计方向。FT 适配器须匹配底模，合集需登录接受条款，各版本许可不同。
- **入口：** [项目与对比](https://rediverse-distillation.github.io/rediverse-distillation/) · [论文](https://arxiv.org/abs/2611.18550) · [代码](https://github.com/H-furkan/rediverse) · [适配器](https://huggingface.co/ReDiverse/ReDiverse)。

### Dreamverse Harness

- **要点：** Hao AI Lab 的开源制片工作台，把智能体接入脚本、角色参考、分镜、视频渲染和可编辑剪辑时间线。以 FastVideo／FastH3 为默认视频后端，可用插件换本地或云端模型。
- **用处：** 做多镜头短片，保留角色与镜头记录，只重做不满意的一镜。它是编排框架而非单个模型；官方给出单台 DGX Spark 全本地方案，也支持外部推理服务。
- **入口：** [项目说明与部署方案](https://haoailab.com/blogs/dreamverse-harness/) · [开源仓库](https://github.com/fastvideo-project/dreamverse-harness)。

### SenseNova 6.8 Code2Video

- **要点** 商汤基于 Qwen3.8-27B 微调的 512K 上下文模型。生成可执行代码来渲染视频，配套工作流会渲染逐帧画面并回看、修改。
- **用处** 做图表解说、程序化动画和带字幕的短片，能直接修改文案、时间轴和运动参数。作者当前给的是定性样片，完整制作通常需要较长的智能体运行时间。
- **入口** [代码、样片与制作流程](https://github.com/OpenSenseNova/SenseNova-6.8-Code2Video) · [权重与示例轨迹](https://huggingface.co/sensenova/SenseNova-6.8-Code2Video)。

### Reshoot 4D

- **要点：** 本地 ComfyUI 重拍工作流：从已有视频估计动态几何和原相机路径，在 4D 编辑器里设置新机位、运镜和焦点，再用 LTX 2.3 渲染成片。
- **用处：** 复用演员动作和时间关系，试推拉、环绕或另一个取景角度。未被原相机拍到的区域由模型补画，不同角度可能不一致；快速运动也可能拖糊。先在浏览器试相机编辑器，不必安装模型。
- **入口：** [项目与前后对照](https://itsmetamike.github.io/reshoot-4d/) · [浏览器相机编辑器](https://itsmetamike.github.io/reshoot-4d/demo/) · [ComfyUI 仓库](https://github.com/itsmetamike/reshoot-4d)。

### Open-H3-Regenerate-2K

- **要点** NVIDIA SoL-Engine 的原版视频重绘方案。把低清草稿编码后放大潜变量，再加噪并用 MiniMax H3 和 refiner LoRA 做三步去噪，支持原生输出 768p、1080p、2K 或 4K。
- **用处** 给 5–15 秒草稿重新生成高分辨率纹理。如需在每步去噪中参考原视频，可查看 [[#Open-H3-Regenerate-2K IC]]。模型包含不同许可的组件，LoRA、快速 VAE 和基础模型适用 MiniMax H3 Community License。
- **入口** [项目与版本对照](https://nvlabs.github.io/Sana/Open-H3-Regenerate-2K/) · [原版权重、测速与许可](https://huggingface.co/Efficient-Large-Model/Open-H3-Regenerate-2K)。

### Open-H3-Regenerate-2K IC

- **要点：** NVIDIA SoL-Engine 的开放视频重绘流程。IC 版把低清草稿作为 MiniMax H3 Ref2VA 的视频参考，让高分辨率去噪每步都能读原稿，尽量保住人脸、口型、文字和布局；有 2K、4K 等输出档。
- **用处：** 已有低清视频且想提高细节时试用。它不是普通插值，也不是 MiniMax 的同名托管 API；生成细节不保证等于原始信息。权重适用 MiniMax H3 Community License，有地域限制。
- **入口：** [项目、IC 切换与对比](https://nvlabs.github.io/Sana/Open-H3-Regenerate-2K/) · [IC 权重、推理文件与许可](https://huggingface.co/Efficient-Large-Model/Open-H3-Regenerate-2K-IC)。

### MPEG-Diffusion

- **要点：** 混合分辨率视频生成方法，不是 MPEG 编解码器。扩散 Transformer 在去噪中自行挑出重点区域，对重点高分辨率生成，其余低分辨率；用分辨率各自的注意力缓存，并在解码前融合。
- **用处：** 研究如何把计算用在主体而非背景。论文在 Wan2.1-14B 上用全分辨率约 30% 的 token，报告去噪阶段提速 4.8 倍，不是端到端用时；项目页标注代码待发布。
- **入口：** [项目、对比与实验设置](https://dennismenn.github.io/mpeg-diffusion/) · [论文](https://arxiv.org/abs/2611.12069)。

### pi-H3

- **要点：** 将 MiniMax H3 做成两步或四步的音视频生成流程，最后一步由小型细节模块直接输出像素，跳过完整视频 VAE 解码器。作者用早期 0.9 版在单张 B200 上生成 5 秒、768p、带立体声音的视频，报告单次推理用时 3.8 秒。
- **用处：** 试本地快速出音视频草稿，再看是否需要 [[#Open-H3-Regenerate-2K IC]] 重绘细节。1.0 已有权重和 ComfyUI 推理入口；训练代码待发，测速不代表常见消费卡表现。
- **入口：** [作者说明与测速](https://hanshengchen.com/blog/pi-h3/) · [权重](https://huggingface.co/Lakonik/pi-H3) · [ComfyUI 工作流](https://github.com/Lakonik/ComfyUI-piFlow/blob/main/docs/piH3.md)。

### FastH3 Omni

- **要点：** UCSD Hao AI Lab 的 FastVideo 团队蒸馏 MiniMax H3 Ref2VA，从提示词和图片、视频片段、声音参考生成同步音视频，主模型推理从 50 次前向减至 8 次。
- **用处：** 用授权素材试参考图、动作片段和配音能否一起跟随。已有权重、ComfyUI 和本地推理路线；发布文的 5.6 至 11.9 倍端到端提速来自八张 GB200，不是消费卡实测。
- **入口：** [正式发布与对照样片](https://haoailab.com/blogs/fastvideo-omniref-update/) · [DGX Spark、RTX、Apple Silicon 实测](https://haoailab.com/blogs/fasth3-omni-local/) · [权重集合](https://huggingface.co/collections/FastVideo/fasth3-omni)。

### PixVid

- **要点：** 保留 Wan2.1-14B 的 DiT 主干并微调，用因果卷积细节头替换视频 VAE，逐帧直接生成像素。这样新控制不必等凑齐一个多帧潜空间块，可作用在下一帧。
- **用处：** 对照需要逐帧响应的交互视频或深度引导编辑。这里的重点是控制粒度，不等于已经达到实时帧率；与 [[#pi-H3]] 的少步加速侧重点不同。核查时项目页有论文和演示，未给可下载的代码或权重。
- **入口：** [项目、逐帧延迟与样片](https://chenshuo20.github.io/PixVid/) · [论文](https://arxiv.org/abs/2611.17336)。

### MotionBricks

- **要点** NVIDIA 的实时骨骼动作生成框架，用统一的潜空间模型生成走、跑、风格切换及物体交互。可编辑的动作原语描述目标姿势、接触位置和交互过程。
- **用处** 做游戏角色过渡动画，或在仿真里试 SOMA 人体与 Unitree G1 的动作。官方仓库提供预训练 ONNX、动作补间演示和场景编辑器，权重与示例动作分别适用各自的许可。
- **入口** [项目与 UE5 演示](https://nvlabs.github.io/motionbricks/) · [运行时、编辑器和权重入口](https://github.com/NVlabs/motionbricks) · [论文](https://arxiv.org/abs/2604.24833)。

### Kling 4.0

- **要点：** 可灵视频模型的 4.0 系列，支持文生视频、图生视频、Omni 多模态参考与多关键帧。官方规格列出单段 3–30 秒和最多 10 张关键帧；另有强调生成速度的 Flash。
- **用处：** 用角色参考和关键帧制作短片，再检查动作衔接、口型和镜头连续性。片长与关键帧上限来自官方创作指南，具体 API 模式和账户可用性以平台为准；不是静态图像模型 [[#Kling Image 4]]。
- **入口：** [官方发布与样片](https://kling.ai/blog/kling40-kling-visual-realism-creative-control-introducing-storytelling) · [关键帧与片长指南](https://kling.ai/blog/kling-4-multiple-keyframes-guide) · [4.0 视频 API 指南](https://kling.ai/document-api/api/usage-guide/kling-4-0)。

### MosaiChunk

- **要点：** 给自回归视频生成加一层时空记忆。保留原生成模型不动，只训练轻量路由器，从历史 KV 缓存中挑与当前画面有关的片段，不必把整个旧视频块重新塞进上下文。
- **用处：** 测角色、道具出画后再出现，或相机回到原处时，颜色和形状是否还一致。已发布路由器权重、代码和 RememBench；需另取底座，官方图生视频推理为单 H200，文生视频配置为 8 张 H200。
- **入口：** [项目、论文、样例与评测集](https://mosaichunk.github.io/) · [训练及评测代码](https://github.com/mosaichunk/MosaiChunk) · [路由器权重](https://huggingface.co/mosaichunk/MosaiChunk)。

### Any Time, Any Space (ATAS)

- **要点：** 以世界状态组织长片的框架。先把剧本拆成带地点、机位和事件时间的镜头请求，再从静态场景几何和动态事件记忆中取参考；新镜头通过重建配准和审核后才写回记忆。
- **用处：** 反打、闪回或换机位重拍同一事件时，用场景状态维持空间和时间连续性。代码已公开，仓库示例仍需外部生成接口和 GPU 几何服务，不是下载单个权重就能跑完全流程。
- **入口：** [项目、交互示例与技术报告](https://lhmd.top/atas/) · [代码、依赖与剧本示例](https://github.com/ziplab/ATAS)。

### MSFlow

- **要点：** MotionSpaceFlow 在全帧率的连续动作空间直接做流匹配，不依赖学习式动作编解码器。文本和动作特征联合建模，局部动作和全局轨迹用不同的时间注意力。
- **用处：** 从文本生成人体骨骼动作，或按帧、关节和轨迹约束局部动作；保留逐关节可编辑性。项目已链接预训练模型，官方仓库注明仅暂时公开；和偏实时生成的 [[#MotionBricks]] 可作对照。
- **入口：** [项目、方法与动作样例](https://yu1ut.com/MSFlow-HP/) · [论文](https://arxiv.org/abs/2609.34190) · [代码、权重及数据说明](https://github.com/yu1ut/MSFlow)。

### Kandinsky 6.0 Video

- **要点：** 同步音视频扩散系列，Lite 为 3B、Pro 为 29B。支持文字或首图驱动，生成 5 秒片段和同步的 44 kHz 音频；配套 6.0 视频超分模型可把片段提到 Full HD。
- **用处：** 对比同一输入的口型、环境声与动作时序；可试蒸馏权重、ComfyUI 或 Diffusers。它和旧条目的 [[#Kandinsky Video Super Resolution 2.0]] 不同，后者用于放大已有视频。
- **入口：** [官方仓库、权重与部署路径](https://github.com/kandinskylab/kandinsky-6) · [Diffusers 推理文档](https://huggingface.co/docs/diffusers/en/api/pipelines/kandinsky6)。

### SoL-Refiner

- **要点：** NVIDIA 的两阶段视频流程：底模先生成低分辨率草稿，精修器在目标分辨率只去噪一次，论文最高测试到 4K。代码仓另提供针对 MiniMax-H3 的扩展。
- **用处：** 比较原生高分生成与先粗后细的速度和细节。项目页约 27 倍是特定 5 秒、1344×768、GB200 测试，基线单卡、两阶段各用一张卡，不是通用 4K 或同卡加速承诺。和多步路线 [[#Open-H3-Regenerate-2K]] 区分。
- **入口：** [项目、论文与测量条件](https://nvlabs.github.io/Sana/Sol-Refiner/) · [代码与权重入口](https://github.com/NVlabs/Sana/tree/sol-engine/models/sol-refiner)。

### DMAD

- **要点：** 将分布匹配改写成对抗蒸馏：在同一骨干上用两个判别头比较真实、教师和学生样本，再据差距训练少步模型。论文覆盖一步图像、四步视频与同步音视频。
- **用处：** 对照同一底模在少步与多步下的细节、运动和声音同步。不同底模和任务对应不同检查点，不是同一权重兼做所有任务。
- **入口：** [项目与逐任务对比](https://yzmblog.github.io/projects/DMAD/) · [代码和推理设置](https://github.com/Yzmblog/DMAD) · [发布权重](https://huggingface.co/ZhengmingYu/DMAD)。

### PDMD

- **要点：** 在现有分布匹配蒸馏更新中加入投影，滤掉学生误差的一个方向；不同于 [[#DMAD]] 训练判别头。项目比较了 Wan2.1 等底模的四步结果，并发布 MiniMax-H3 的四步复现。
- **用处：** 在同一训练设置中对比带、未带投影的收敛和样片；公开 H3 全量权重和 LoRA，选用时分清底模与推理配置。
- **入口：** [项目、论文与消融](https://pdmd2026.github.io/) · [训练和评测仓库](https://github.com/ZeamoxWang/pdmd) · [四步全量检查点](https://huggingface.co/pdmd2026/pdmd_4NFE_full)。

### PAMI

- **要点：** 从文本和物体网格合成人体全身动作与物体轨迹。手腕、脚踝等身体锚点分别预测物体位置再加权汇总，先生成粗动作，再细化接触。
- **用处：** 做搬、推、拉等人物与道具联合动画，重点检查滑脱、悬空和穿透。已公开代码和检查点，项目限非商业研究；人体模型和数据须按各自条款获取。
- **入口：** [项目、论文与动画](https://coral79.github.io/pami/) · [代码、权重与依赖](https://github.com/Coral79/PAMI-Code)。

### Meridian

- **要点：** Viggle 的视频换机位流程。从原片估相机和动态点云，按新轨迹渲染几何参考，再用 MiniMax-H3 与 Meridian 适配器生成新视角。
- **用处：** 先看几何预览，检查遮挡、人物相对位置与新取景，再生成成片。当前发布是两份 LoRA，仍需另取 H3 底模及几何组件，不是独立模型；可和 [[#Reshoot 4D]] 的工作流对照。
- **入口：** [官方模型卡、样片与权重](https://huggingface.co/Viggle/Meridian)。

### RefocusCraft

- **要点：** 用弥散圆（CoC）约束景深变化，一步完成视频改焦、失焦去模糊或虚化，不必先生成一段全清晰视频。
- **用处：** 对已有素材改变焦点或补做拉焦，特别检查前后景遮挡和跨帧边界。仓库把代码、预训练权重与数据列为待发布。
- **入口：** [项目、论文入口和交互结果](https://generativeintelligence-hitsz.github.io/RefocusCraft/) · [仓库与发布进度](https://github.com/PearlInTheCoralSea/RefocusCraft)。

### SANA-Video 2.5

- **要点：** NVIDIA 的 16B 同步音视频生成模型，项目展示 5–15 秒的 768p 输出、少步学生模型及图像、视频、声音参考条件。
- **用处：** 比较短片生成速度、口型与环境声同步。作者报告单张 GB200 上 4 步生成 5 秒带声片段约需 2.9 秒，一般显卡或不同长度不能照搬；先用论文和项目样片判断适用性。
- **入口：** [项目、样片和测速条件](https://nvlabs.github.io/Sana/Video25/) · [论文](https://arxiv.org/abs/2611.37711)。

### FiatLux

- **要点：** 先用可交互的实时代理着色器预览灯光，再用预览生成的 lightgram 约束视频重打光。模型也能提取照明表示，学习加光、减光或换光照。
- **用处：** 为已拍短片试补光、灯位变化和投影纹理。实时的是代理预览，不是最终视频生成；检查阴影、材质和帧间闪烁。
- **入口：** [项目与可视化示例](https://jasongzy.github.io/FiatLux/) · [论文](https://arxiv.org/abs/2611.35735)。

### TACO-Zero

- **要点：** 无需再训练的多参考视频编辑框架。在冻结编辑器中先定位每条修改对应的视频区域，再把区域 token 分配给自己的指令和参考。
- **用处：** 同时替换多件物体或调整多个区域，避免一条修改吞掉另一条；定位阶段会增加推理开销。项目页将代码和评测数据标为待发布。
- **入口：** [项目、多指令样例和消融](https://kaist-viclab.github.io/taco-zero-site/) · [论文](https://arxiv.org/abs/2611.35430)。

### Vidu Stream（Vidu S3）

- **要点：** Vidu 的托管实时视频服务。S3-Avatar 让数字人语音互动并可被打断；S3-Editing 连续接收视频流，可在不中断输出时换服装、主体、风格或背景。
- **用处：** 做交互讲解、虚拟直播或摄像头流的实时画面编辑。先测端到端延迟、断线恢复、音画同步；Avatar 和 Editing 是两种不同的接入，不是普通离线图生视频。
- **入口：** [Vidu Stream 产品与示例](https://www.vidu.com/vidu-stream) · [Vidu S3 MaaS 接入文档](https://platform.vidu.cn/vidu-stream/doc)。

### HappyWan

- **要点：** 在线 AI 视频平台，支持从文字、参考图或首帧生成，并可编辑视频内容。所给国际域名在本次核对时重定向到中文版产品页。
- **用处：** 快速做商品演示、短片分镜或社媒素材。先用同一参考图比较运动和人物稳定性；公开页面讲的是平台功能，不能据此判断底层权重或本地可部署性。
- **入口：** [官方产品页](https://www.happywan.com/)。

### SenseNova Realita

- **要点：** 流式数字人音视频生成，输入参考图和参考音频，生成过程中可改变动作提示。官方发布权重；项目页的 LightX2V 离线测试以多张 RTX 5090 做到至少 24 fps（768p 用 8 张、544p 用 4 张）。
- **用处：** 研究动作指令的切换延迟、连续音画和本地推理吞吐。单卡可运行与单卡实时不是一回事；落地前分别测首段、切换和持续帧率。
- **入口：** [项目页与硬件实测](https://www.sensenova.ai/realita) · [官方项目仓库](https://github.com/OpenSenseNova/SenseNova-Realita) · [模型权重](https://huggingface.co/sensenova/SenseNova-Realita-V1.0)。

### CodeV

- **要点：** 用智能体先把分镜、动作和约束转成可执行的粗 3D 场景，检查通过后，再以代理场景渲染出的画面约束生成视频。CodeVid-Bench 测动作完整性、约束满足与状态一致性。
- **用处：** 验证镜头顺序、人物走位、物体轨迹或因果关系。可先看代理场景是否正确，再定位偏差来自规划、代码还是最后渲染，不把它当成普通单步文生视频接口。
- **入口：** [项目页、论文与分镜对照](https://codev-project.github.io/) · [作者仓库](https://github.com/robingg1/CodeV)。

### FLUX 3.1 Video

- **要点：** Black Forest Labs 的托管带声视频生成与编辑模型，可在同次请求组合参考图、短视频和音频；有 fast、quality 两档。它不是 [[#FLUX 3.1 Image]] 的图像编辑接口。
- **用处：** 用商品图指定外观、动作视频指定走位、音频指定声音。先用一到三个素材生成短镜头，分别检查身份、动作和声音，而不是一次塞入大量参考或整段长片。
- **入口：** [官方发布、示例与 API 入口](https://bfl.ai/blog/flux-3-1-video)。

## 音视频理解与语音处理

### Voice Isolator

- **要点：** Inworld 的 48 kHz 人声降噪，提供离线版和低延迟流式版；代码和权重均为 Apache 2.0。官方的 63 ms 是流式算法延迟，不含硬件处理。
- **用处：** 清理播客、访谈、通话和语音识别前端。它不负责从多人谈话中挑出指定说话人，也不负责修复已丢失的声音细节。
- **入口：** [官方发布与样例](https://inworld.ai/open-source#voice-isolator) · [代码、CLI 与 Python API](https://github.com/inworld-ai/voice-isolator) · [权重](https://huggingface.co/inworld/voice-isolator)。

### WeMM-Video

- **要点：** 腾讯微信视觉的中英双语全模态理解模型，输入可为文本、图像、音频或视频，输出是文本。分析视频时可同时读取原声与画面，有 2B／4B／9B 和 35B-A3B 版本。
- **用处：** 做视频问答、事件摘要，或对照声音与画面是否一致；不是视频生成器。轻量验证可从 2B 量化版开始，实际接入前确认运行时是否接入了视频音轨。
- **入口：** [代码与模型列表](https://github.com/Tencent/WeMM-Video) · [2B GGUF](https://huggingface.co/tencent/WeMM-Video-2B-GGUF)。

### NVIDIA Nemotron 3.5 Transcribe

- **要点** NVIDIA 的离线录音理解模型，从音频与文本指令输出文字。支持40 种语言的转写，以及语音翻译、词级时间戳和部分语言的说话人标注。模型卡列出单段录音最长约 1 小时。
- **用处** 生成会议或访谈的字幕、按人整理逐字稿，或用术语表提示转写。部署前按模型卡核对目标语言的说话人和翻译支持，官方提供 BF16、FP8 和 NVFP4 权重，模型卡列有显卡兼容表。
- **入口** [模型卡、语言表与权重](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B) · [NVIDIA 发布与演示入口](https://huggingface.co/blog/nvidia/nemotron-transcribe-granary)。

### Bark3

- **要点：** Underdog Bark 3.0 是 Mac 上离线使用的英文语音转文字模型，不是 Suno 的 Bark 语音合成模型。标准版约 163 MB，另有会删掉口头语和重复词的 Clean 版。
- **用处：** 英语听写或会议速记选 Clean；需要逐字稿选标准版或 Plus。官方说明暂不提供词级时间戳和逐个说话人标注，权重采用 CC BY 4.0。
- **入口：** [官方发布与分版本比较](https://underdog.ai/bark) · [Bark 3.0 权重](https://huggingface.co/LoyalAI/Underdog-Bark-3.0) · [Clean 权重](https://huggingface.co/LoyalAI/Underdog-Bark-3.0-Clean)。

### Hy-SimulMT

- **要点** 腾讯混元的 30B-A3B 中英双向同传。输入连续音频，边听边输出译文。Interleave 版同时给出原文和译文，合成译音需配置 TTS 服务。
- **用处** 试做中英会议或演讲的实时字幕与译音。官方 RealSI 长音频结果约 3 秒是 StreamLAAL 翻译滞后指标，实用时可另测首条字幕、首段语音和专名准确度。权重集合有 FP8 和 GGUF。
- **入口** [官方仓库、部署说明与示例](https://github.com/Tencent-Hunyuan/Hy-SimulMT) · [权重集合](https://huggingface.co/collections/tencent/hy-simulmt)。

### StreamVibe

- **要点** Google 等团队的流式视频助手研究。StreamVibe-VL 随视频和用户意图更新判断何时发言，配套分层记忆跟踪任务进展。StreamVibe-Bench 有 4,100 条评测样本，覆盖明确、隐含和会变化的目标。
- **用处** 比较助手该提醒时有没有说、无需提醒时会不会打断，以及用户改目标后能否及时跟上。项目页可看对照示例，代码和模型下载仍标为待发布。
- **入口** [项目、交互演示与评测](https://stream-vibe.github.io/) · [论文](https://arxiv.org/abs/2610.34662) · [发布仓库](https://github.com/google-research/streamvibe)。

### Whistle

- **要点：** Cactus Compute 的 16.9 MB 端侧语音识别模型，用 C++ 引擎在 CPU 运行。可转写英语等七种欧洲语言、给出词级时间戳或导出语音向量；官方名单不含普通话。
- **用处：** 给设备做离线短语音输入或带时间戳的录音索引。30 秒以内单次处理，更长录音分窗；官方首 token 数字不能当成完整音频的端到端延迟。
- **入口：** [发布、浏览器试用与测试](https://cactuscompute.com/blog/whistle) · [Apache-2.0 权重](https://huggingface.co/Cactus-Compute/whistle) · [C++ 引擎](https://github.com/cactus-compute/cactus)。

### Phonon 2

- **要点：** Fermion Research 基于 NVIDIA Parakeet TDT 0.6B v3 的低位宽英文 ASR，164 MB 下载，可在 Mac、Linux、Windows 和 NVIDIA GPU 上跑；权重为 CC BY 4.0。
- **用处：** 对照 [[#Bark3]] 做本地英文录音转写。厂商报告特定 MacBook Air 测试中一小时音频约 20 秒处理完；先用自己的口音、会议噪声和实际硬件测字错率与速度。不要与另发的 Phonon 2.5 混淆。
- **入口：** [官方发布、测试与运行说明](https://www.fermionresearch.com/research/phonon-2/) · [权重与模型卡](https://huggingface.co/FermionResearch/Phonon-2)。

### R2T2

- **要点：** 网易有道的 Confucius4-R2T2，以 Qwen3-ASR-1.7B 为底座做稳定前缀流式转写。输出只追加已确认的文字，不回改历史；解码块可按延迟需求调整。
- **用处：** 做中英会议字幕或语音输入，比较提交文字的延迟与错误率。块长不是端到端延迟；已公开代码与权重，模型卡列有单独的网易模型许可。
- **入口：** [项目、试听对照和报告](https://r2t2.ai/) · [官方代码](https://github.com/netease-youdao/Confucius4-R2T2) · [模型卡与权重](https://huggingface.co/netease-youdao/Confucius4-R2T2)。

### Qwen 3.8 Omni Flash

- **要点：** 百炼的托管多模态理解模型，API ID 为 `qwen3.8-omni-flash`。输入可含图像、音频和视频，输出文本，支持思考、工具调用和搜索。
- **用处：** 试会议纪要、字幕、视频问答或音频内容分析。默认思考内容计入输出用量；需要语音回复时不要把文本分析型号当成实时语音对话端点。
- **入口：** [Qwen 发布页（需浏览器加载）](https://qwen.ai/blog?id=qwen3.8-omni-flash) · [百炼官方模型与接入文档](https://www.alibabacloud.com/help/en/model-studio/qwen-omni)。

### Qwen 3.8 Live Translate

- **要点：** 百炼的实时音视频同传型号，ID 为 `qwen3.8-livetranslate-flash-realtime`。接收音频和图像，可输出译文文本和语音；官方文档列出 60 种源语言、29 种语音输出语言。
- **用处：** 做跨语种字幕或口译音轨，分别测首句延迟、专名和数字保真度；语言覆盖是两份清单，不意味着 60 种都可作为语音输出。与理解后输出文本的 [[#Qwen 3.8 Omni Flash]] 分开选型。
- **入口：** [Qwen 发布页（需浏览器加载）](https://qwen.ai/blog?id=qwen3.8-livetranslate) · [百炼官方型号规格与接口](https://help.aliyun.com/zh/model-studio/qwen3-8-livetranslate-flash-realtime)。

### MAI Transcribe 2.5

- **要点：** 微软的托管语音转写模型，公告列出 65 种语言、自动语言识别、说话人分离和最多 10,000 个术语提示。
- **用处：** 转写多人会议、含专名和产品编号的录音，分别核对字词错误和发言者归属。厂商的一小时音频处理时间是其测速口径，不等于直播字幕延迟。
- **入口：** [Microsoft AI 发布与测试（访问可能受限）](https://microsoft.ai/news/mai-transcribe-2-5/) · [Microsoft Foundry 模型页](https://ai.azure.com/catalog/models/mai-transcribe-2.5)。

### Gemini Transcribe 1 与 Transcribe Live 1

- **要点：** Google 的两款语音转写模型：Transcribe Live 1 面向实时通话和低延迟字幕；Transcribe 1 面向最长 8 小时的录音批转，支持词级时间戳。两者都可加入最多 1,000 个自定义词条。
- **用处：** 实时语音代理用 Live，访谈、会议归档用批转。官方列出的最多 8 位说话人识别只针对短于 15 分钟的录音；不要套用到 8 小时批转上限。这也不是 [[#Gemini 4 Live 与 Live Translate]] 的同传模型。
- **入口：** [Google 发布与两款规格对照](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/) · [Gemini API 音频文档](https://ai.google.dev/gemini-api/docs/audio)。

### SOV-Omni-1-Mini

- **要点：** Salesforce 开放权重的 31.4B 英语语音模型；直接读取音频与文本上下文，输出文字或结构化工具调用，不先转写，也不直接合成语音。模型卡给出 32K 上下文，BF16 参考部署是一张 80 GB H100/H200。
- **用处：** 试口语问答、拼读编号和语音触发工具；需要说话时另接 TTS。先用有口音、否定和更正的录音测工具参数，并核对权限和确认流程；`Mini` 不表示适合单张消费级显卡。
- **入口：** [官方模型卡、权重与部署说明](https://huggingface.co/salesforce-sovereign-intelligence/SOV-Omni-1-Mini)。

## 实时语音与音乐生成

### Haru 4B

- **要点：** higurashi 的全双工端到端语音底座，同时处理用户声音、模型声音和文本三条流，能边听边说，支持插话、应答声和重叠语音。模型卡列出中、日、英等九种语言。
- **用处：** 研究自然轮转与会话节奏。代码提供 PyTorch、MLX 和 vLLM-Omni 路线，官方 PyTorch 示例约用 12 GB NVIDIA 显存；开放的是预训练底座，不是可靠的指令助手。
- **入口：** [官方对话示例](https://www.higurashi.ai/haru4b/) · [推理代码](https://github.com/higurashi-ai/Haru) · [Apache 2.0 权重](https://huggingface.co/higurashi-ai/Haru-4B)。

### Fish Audio Live 3

- **要点：** Fish Audio 的托管全双工语音模型，用在 Voice Agents，支持插话、沉默后重新接话，并能接知识库、业务工具和电话或网页渠道。
- **用处：** 试客服、预约或转人工的对话流程。优先测实际线路的接话延迟、误打断和交接摘要；这是托管智能体产品，别和 Fish 的独立 TTS 权重混为一谈。
- **入口：** [产品与样例](https://fish.audio/live3/) · [Voice Agents 文档](https://docs.fish.audio/agents/overview)。

### Dessa

- **要点：** Block 从头用人类对话音频训练的全双工语音模型，不以文本或预训练模型为起点。它直接听和说，可同时处理打断、应答词、语气和重叠讲话。
- **用处：** 听官网分开的双声轨，对比接话、抢话和停顿。官方展示在 M4 Max 或更高配置的 MacBook Pro 上本地运行；研究预览通过候补，官网未列公开权重。
- **入口：** [Block 官方说明、对话录音与等候名单](https://block.xyz/dessa)。

### ZONOS3-Mini

- **要点：** Zyphra 的端侧流式 TTS，约 100M 激活参数，支持 43 种语言，可用经授权的参考声音和细粒度语速、情绪等控制；它只合成声音，不是会自己对话的全双工模型。
- **用处：** 做离线旁白或语音助手的发声端。可先试浏览器 WebGPU，再按平台选 GGUF 或 MLX；重点核对中文、有数字的口播和设备上的首段音频延迟。
- **入口：** [Zyphra 官方发布与演示](https://www.zyphra.com/our-work/zonos3-mini) · [MIT 推理代码](https://github.com/Zyphra/ZONOS3-Mini) · [Apache 2.0 权重](https://huggingface.co/Zyphra/ZONOS3-Mini)。

### Sophon-Realtime

- **要点：** Adventists AI 的开放全双工语音模型系列，有 Tag、Flash 和 E2E，以及 4B 和 32B 级别的权重。Flash 可边听边做应答准备，也能处理停顿和打断；不同版本的工具能力并不相同。
- **用处：** 自部署语音对话可先比较 4B Flash 与 [[#Haru 4B]]。4B Flash 官方卡主要支持中英、不调用工具，示例约用 21 GB GPU 显存，也有 MLX 版本；要接后端工具先看 32B 的 Live 网关和对应部署要求。
- **入口：** [部署仓库与版本说明](https://github.com/adventists-ai/sophon-realtime) · [4B Flash 模型卡与权重](https://huggingface.co/adventists-ai/Sophon-Realtime-4B-Flash)。

### Paradee 1.2

- **要点** Sahil Mahendrakar 将 Kokoro-82M 蒸馏成约 8M 参数的英文 TTS。1.2 的模型文件约 8.5 MB，包含两种美式和两种英式音色，发音前处理随口音切换。
- **用处** 在低资源设备做离线英文朗读或给应用加短提示音。可用 Python 包合成，也可在 Chickadee 浏览器扩展试听本地朗读。
- **入口** [作者发布与四种音色试听](https://www.sahilmahendrakar.com/writings/paradee-1-2) · [权重](https://huggingface.co/sahilmahendrakar/Paradee-8M-v1.2) · [代码](https://github.com/sahilmahendrakar/paradee)。

### Audio8 TTS Realistic 0.6B

- **要点** Edge0 的 Audio8-TTS-Realistic-Air 支持普通话、粤语、英语等 23 种语言，可直接合成或用参考录音和对应文字复现音色。0.6B 指主模型参数规模，模型包另带 44.1 kHz 音频编解码器。
- **用处** 用经授权的参考音色试多语种旁白，听重音、停连和中英切换。官方提供 Apache 2.0 权重和 llama.cpp／GGUF 路线，试听页给出了中英样本的横向对照。
- **入口** [官方试听](https://edge0-ai.github.io/Audio8_TTS/realistic-0.6b/) · [模型卡、权重与本地推理](https://huggingface.co/Edge0/Audio8-TTS-Realistic-Air)。

### Ming 3.0 TTS

- **要点：** inclusionAI 的开放权重语音合成模型，支持七种语言和两种方言，可用文字设计音色、用参考录音复现音色，或用导演指令控制演绎。0.5B 是稠密版；名为 tiny 的版本是 7.9B 总参数、1.3B 激活的 MoE，另支持多说话人对白。
- **用处：** 用自有或经授权的音色做旁白或有声剧。配音时用导演模式试听同一句话的不同演绎；要做方言配音，官方演示用的是同方言参考录音。
- **入口：** [项目与分模式试听](https://nomorecoding.github.io/Ming-3.0-tts/) · [推理代码](https://github.com/inclusionAI/Ming-3.0-tts) · [0.5B 权重](https://huggingface.co/inclusionAI/Ming-3.0-tts-0.5B) · [tiny 权重](https://huggingface.co/inclusionAI/Ming-3.0-tts-tiny)。

### ACE Music v1

- **要点：** ACE Studio 的在线歌曲模型，输入风格描述或自带歌词，能按段落提示调整唱法与编曲。其官方页面引用的是 Artificial Analysis 的人声歌曲盲听榜，不代表所有曲风和编辑任务的表现。
- **用处：** 用同一份歌词试听咬字、主副歌结构和编曲是否符合预期。v1 通过网页使用；官方说另有 v1 Flash 开源计划，不等于榜单版 v1 已有本地权重。商用前看所用套餐的条款。
- **入口：** [官方产品、样曲与说明](https://acemusic.ai/acemusic-v1/) · [人声歌曲盲听榜](https://artificialanalysis.ai/music/leaderboard/vocals)。

### Drama 3

- **要点：** Fish Audio 的表演型多语种 TTS，35B 总参数、每 token 激活 3B。可指定台词语气、笑声、叹息和停顿，用成对标签只改变几个词，或给不同角色分配各自的声音。
- **用处：** 为有声书、动画和游戏台词试不同表演。网页和 `drama-3` API 可用，也已开放本地权重；本地运行按官方 NVIDIA GPU 说明，权重使用 Fish Audio Community License。这不是实时对话产品 [[#Fish Audio Live 3]]。
- **入口：** [产品与表演样例](https://fish.audio/drama-3/) · [API 文档](https://docs.fish.audio/api-reference/introduction) · [权重与许可](https://huggingface.co/fishaudio/drama-3) · [本地安装与推理](https://github.com/fishaudio/fish-speech)。

### ElevenLabs v4

- **要点：** Eleven v4 是偏表演的托管 TTS，支持多说话人、情绪与音效标签，官方列出 90 多种语言。v4 Turbo 面向实时回复与语音智能体，是单独型号。
- **用处：** 长对白选 v4，交互语音测 Turbo 的首段声音延迟。厂商标的是测试条件下约 150 ms 的中位首声时间，不等于包含网络、生成文本和播放的端到端响应。
- **入口：** [官方型号与试听](https://elevenlabs.io/v4) · [模型 ID 与接入文档](https://elevenlabs.io/docs/overview/models)。

### Gemini 3.8 TTS

- **要点：** Google 的两款托管文字转语音型号。Flash TTS 侧重自然语言音色设计、逐句表演控制和多角色对白；Flash-Lite TTS 侧重成本敏感的批量生成与语音助手。
- **用处：** 用同一段台词比较情绪、停顿、读音和连续对白；批量配音单独测延迟、返工率和成本。采样音色须获授权，官方列有同意验证及 SynthID 水印等措施。
- **入口：** [Google 发布与试听](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-3-8-text-to-speech/) · [Gemini API 型号与接入](https://aistudio.google.com/docs/speech-generation)。

### Gemini 3.8 Live

- **要点：** Google 的托管实时对话系列。Live 面向日常低延迟对话，Live Extended Thinking 可在持续交谈的同时处理较复杂的推理与后台工具任务，也可结合实时视觉上下文。
- **用处：** 用同一电话或看屏任务比较接话、插话和任务完成率。区分 Gemini API、应用和 Workspace 的可用范围；这是双向对话，不是 [[#Gemini 3.8 TTS]] 的单向合成。
- **入口：** [官方发布、型号差异与样例](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-3-8-live-gemini-3-8-live-extended-thinking/) · [Live API 文档](https://aistudio.google.com/docs/live-api)。

### Seed Audio 1.5

- **要点：** 字节 Seed 的多模态音频制作模型，用文字、已有声音或视频参考生成声轨。官方列出单次最长 6 分钟、按时间点安排对白和音效、按所需元素分轨，以及 30 多种语言的视频配音。
- **用处：** 做短片声场、旁白、音效或配音初稿，分轨后查串音与音画同步。官方称已接入 Dreamina 等平台，不把产品上线当作权重发布。
- **入口：** [模型与试听](https://seed.bytedance.com/en/seedaudio1_5) · [官方发布、评测与接入](https://seed.bytedance.com/en/blog/introducing-seed-audio-1-5-audio-creation-for-professional-production)。

### VelvetVoice

- **要点：** 一步流匹配的轻量 TTS，支持流式输出、经授权参考音色、预设角色和文字控制音色、语速等，含文本归一化。模型与代码分别为 CC BY 4.0 和 Apache-2.0。
- **用处：** 做离线旁白或试数值、缩写的朗读，分开测首次加载、首段音频和持续生成速度。首次需要下载模型，之后可本地运行。
- **入口：** [项目、权重、样例与许可](https://github.com/ysharma3501/VelvetVoice)。

### Gemini 4 Live 与 Live Translate

- **要点：** Google 的两个托管实时型号。Live 用于结合声音、视频的连续交互；Live Translate 用于实时语音同传，发布文列出覆盖 70 多种语言。
- **用处：** 对话比较插话与主动视频提醒，同传比较首句延迟、名词和回声处理。两款分批进入 AI Studio 和 Live API，Gemini 应用、Translate 与 Meet 的覆盖各不同；与 [[#Gemini 3.8 Live]] 分开。
- **入口：** [Google 官方发布、模型差异与渠道](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/)。

### Higgs TTS 3.1

- **要点：** Boson AI 的托管 TTS，支持把逐步到达的文字送入 WebSocket，流式返回音频及时间戳。官方列 197 种语言，支持表演和音效标签，API 型号为 `higgs-tts-3.1`。
- **用处：** 做语音助手回复、字幕同步或可控配音。测速要包含上游文本、网络与播放，不能把厂商“最后一个词之后”的首声延迟当作端到端延迟。
- **入口：** [官方发布、试听和 API 示例](https://www.boson.ai/blog/higgs-tts-3-1)。

### Haru-122B-A10B-Preview

- **要点：** higurashi 的全双工音频对话预览，可边听边发声；基于 Qwen3.5 的 122B／10B 激活 MoE，模型卡列九种语言和 Apache-2.0 权重。
- **用处：** 与 [[#Haru 4B]] 同题看插话、应答节奏和算力取舍。BF16 下载约 247 GB，可另选量化版；它是研究预览，不是低成本端侧模型。
- **入口：** [官方模型卡、权重及量化版本索引](https://huggingface.co/higurashi-ai/Haru-122B-A10B-Preview)。

### Magenta RealTime 3

- **要点：** Google 的全双工音频到音频实时伴奏模型，可边听演奏边跟随和声和节拍。可用文字或音频指定风格，并选择让模型演奏贝斯、鼓或其他声部。
- **用处：** 试即兴陪练、为现有录音叠加声部，或做可实时交互的音乐应用。与离线整曲生成不同，先检查声卡输入回路、监听延迟和本机支持。
- **入口：** [Magenta 官方项目、应用和插件](https://magenta.withgoogle.com/mrt3) · [官方代码与模型系列](https://github.com/magenta/magenta-realtime)。

### ACE Music v1 Flash

- **要点：** [[#ACE Music v1]] 的本地开放版，结合循环层、推测解码与分块解码，可在整曲结束前播放 48 kHz 双声道输出。官方在 RTX 4090 的样例报告约 5.9 秒出首段、36 秒生成整曲，未在本机复现。
- **用处：** 用歌词和风格提示做私有音乐草稿，边试听边筛结果；网页试听上传和本机推理的隐私条件不同，旗舰 v1 的榜单名次也不能直接归给 Flash。
- **入口：** [官方示例与硬件测速表](https://acemusic.ai/acemusic-v1-flash/) · [代码](https://github.com/ACE-Music/ACE-Music-V1-Flash) · [模型权重](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash)。

## 世界模型与具身智能

### ABot-World 0.5

- **要点：** 高德的动作条件世界模型，让一个动作引发的场景变化延续到后续动作。Iris 5B 生成视频，Halo 30B 联合生成视频与音频。
- **用处：** 对照交互画面中的因果连续性，例如接触、落下和物体状态变化。Iris、Iris-BiT 有公开权重，Halo 可从项目页进入在线演示；这些不是物理仿真精度的独立验证。
- **入口：** [项目与演示](https://amap-cvlab.github.io/ABot-World/) · [代码与 Iris 权重入口](https://github.com/amap-cvlab/ABot-World)。

### MOSS-ZETA

- **要点：** 基于 GTA V 屏幕画面的实时游戏智能体；视觉 Policy 做短时手柄控制，较慢的外部 Brain 维护阶段目标、记忆和规划。
- **用处：** 参考快慢两级决策和任务状态管理。仓库主要是运行框架、推理基础设施和调度器，实际运行另需 Policy、Brain 服务以及运行 GTA V 的 Windows 主机。
- **入口：** [项目、方法与演示](https://openmoss.ai/MOSS-ZETA/) · [运行框架](https://github.com/OpenMOSS/MOSS-ZETA)。

### WorldLatent

- **要点：** 把 RGB 视频、深度和相机表示编码到同一个 4D 潜空间，用同一模型做视频几何感知、保几何重渲染和文生 4D。
- **用处：** 研究外观与几何如何解耦。项目展示的 14B 模型样例为 512×512、17 帧，不能据此推断长时或实时仿真能力。
- **入口：** [项目与可视化](https://worldlatent.github.io/) · [论文](https://arxiv.org/abs/2611.31209)。

### Native LAM

- **要点：** 《World Models as Native Latent Action Models》把预训练视频扩散模型用作正向与逆向动力学模型，从未标注动作的视频中提取潜在动作，再用来预训练视觉-语言-动作策略（VLA）。
- **用处：** 研究如何利用人类和不同机器人采集的视频做跨本体预训练。核查时官方仓库将代码标为待发布。
- **入口：** [项目与交互演示](https://pawteam-eai.github.io/native-lam/) · [论文](https://arxiv.org/abs/2611.30898) · [官方仓库](https://github.com/PAWTeam-EAI/native-lam)。

### Unitree Embodied Avatar V3.0 Guardian

- **要点：** 宇树发布的实时全身遥操作演示，由人远程控制人形机器人。厂商宣称同步率最高 99.8%、端到端延迟最低 80 ms，原帖未给测量条件，不能当作典型性能。
- **用处：** 关注人类示范数据采集与遥操作响应；不要与机器人自主执行的演示混为一谈。
- **入口：** [宇树 X 原帖](https://x.com/UnitreeRobotics/status/2126265784045584442) · [原帖镜像](https://twiscan.com/en/x/UnitreeRobotics/2126265784045584442)。

### Duo

- **要点：** 蚂蚁研究的全双工交互世界模型：持续接收用户音视频，一边判断何时参与，一边流式合成角色的画面与声音，允许打断。
- **用处：** 研究实时数字人对话与抢话、停顿处理。当前预览是基础音视频对话；仓库有离线管线和实时推理分支，Duo v2 的直接视觉交互仍列为后续能力。
- **入口：** [项目与演示](https://duo-v1.github.io/) · [推理代码和流式部署](https://github.com/inclusionAI/Duo) · [权重索引](https://huggingface.co/collections/inclusionAI/duo-v1)。

### Gamer

- **要点：** 米哈游等团队的游戏视觉-语言-动作模型，从屏幕截图生成键鼠操作；同一策略用阶段性推理和记忆摘要跟踪任务。示例包含《崩坏：星穹铁道》的任务与解谜。
- **用处：** 对比游戏测试和长程策略评测，尤其注意「推理时游戏暂停」与「游戏不停」的差别。官方仓库列出动作格式和提示，Streaming-vLLM 实现仍标为待发布。
- **入口：** [项目、技术报告与演示](https://mihoyo-gamer.github.io/) · [仓库与发布状态](https://github.com/RainBowLuoCS/Gamer)。

### Physical Agent

- **要点：** 佐治亚理工团队后训练 Qwen3.5-4B，用原生工具调用输出机械臂末端目标，不单加动作头。项目在 LIBERO 仿真中展示了看一条示例后、不更新参数也能改善任务成功率。
- **用处：** 对照通用模型的工具调用与专用动作头方案，区分仿真与真机能力。核查时已有权重，项目页把论文和代码标为待发布，未给真机评测。
- **入口：** [项目、方法与演示](https://physical-agent-project.github.io/) · [Ninelong 4B 权重](https://huggingface.co/GatechLIDAR/Physical-Agent-Ninelong-4B)。

### LingBot-Touch

- **要点：** Robbyant 的触觉表征底座，用各模态的 tokenizer 和共享触觉 Transformer，把压阻、磁、视觉触觉等异构信号编码成统一的时空特征。
- **用处：** 比较不同传感器上的接触感知，或为已有灵巧操作策略增加触觉输入。仓库发布的是冻结编码器、传感器适配和特征提取工具，不是能直接控制机械手的完整策略。
- **入口：** [官方项目](https://technology.robbyant.com/lingbot-touch) · [特征提取代码](https://github.com/Robbyant/lingbot-touch) · [权重](https://huggingface.co/collections/robbyant/lingbot-touch) · [论文](https://arxiv.org/abs/2611.12806)。

### Flash ALOHA

- **要点：** Stanford 的高速双臂示教系统（论文名 ALOHA Lightning）。人手直接带动可反驱的双臂，用编码器记录动作；学习阶段用平滑处理跨动作块衔接，用视觉遮罩减小示教时人手入镜带来的差异。
- **用处：** 参考如何采集快速、带接触的双臂动作。作者在所测任务上报告每项 50 条演示、成功率超过 80%，包括折叠和投接球；这是特定硬件与任务的结果，不是通用操作指标。
- **入口：** [项目、硬件说明入口与演示](https://johnyao93.github.io/flash-aloha/) · [代码](https://github.com/JohnYao93/flash-aloha) · [论文](https://arxiv.org/abs/2611.21919)。

### PAN 2

- **要点：** MBZUAI 的 IFM 世界模型，先让语言模型把观察和行动改写为带时间的结构化事件，再由开放权重的 29B 视频扩散模型渲染，支持文字或起始图，最长 20 秒。
- **用处：** 给多个日常行动方案生成结果视频，对照事件顺序和动作是否兑现。模型生成的是可能的画面，不是可信物理仿真；下载的视频权重也不包含独立的规划语言模型。
- **入口：** [模型卡与 Apache 2.0 权重](https://huggingface.co/IFM/PAN2) · [代码与推理](https://github.com/ifm-ai/PAN2)。

### UniAction

- **要点** Stanford 将力、相机控制、手部和机器人姿态统一编码为带类型与时空坐标的稀疏动作点，再把这些点作为同一个视频扩散世界模型的条件。
- **用处** 测多种控制能否同时生效，也可检查动作在新场景和新时刻的跟随情况。已有训练数据、推理代码和检查点，推理还需 Wan2.2-I2V-A14B 底座。
- **入口** [项目与动作对照](https://uniaction.github.io/) · [代码](https://github.com/KBRASK/UniAction) · [检查点](https://huggingface.co/BowenXue/UniAction) · [训练集](https://huggingface.co/datasets/BowenXue/UniAction-Train)。

### OverSeer

- **要点** 牛津大学与 Meta 的多智能体世界模型同时生成各玩家的第一视角和固定辅助机位，用固定视角锚定共享场景。δ-VAE 为每路固定视角保存一个参考帧，后续帧紧凑地编码变化。
- **用处** 用于测试离开再返回时场景是否稳定，以及一个玩家的操作能否被其他玩家看到。项目展示了 Minecraft、Doom 和真实室内多摄像机案例，已公开的数据集包含前两种。
- **入口** [项目、生成样片与对照](https://runjiali-rl.github.io/OverSeer/) · [论文](https://arxiv.org/pdf/2610.28554) · [公开数据集](https://huggingface.co/collections/liguang0115/overseer)。

### Genie 4

- **要点** Google DeepMind 的实时交互世界模型，在生成画面的同时生成环境声、音乐和角色对话。支持键盘导航和自然语言实时修改，Gemini 可观察场景并引导多步事件。
- **用处** 做可漫游、有声的互动原型，跟踪长会话里物体是否保持一致。2026-10-27 启动研究预览，11-18 向符合条件的 Google AI Ultra 用户开放 Project Genie，11-19 经 Gemini Interactions API 和 Google AI Studio 开放开发者接入。
- **入口** [DeepMind 初始发布](https://deepmind.google/blog/genie-4-a-new-generation-of-world-simulation/) · [开放公告](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/genie-4-now-available-project-genie/) · [Gemini API 开放公告](https://blog.google/innovation-and-ai/technology/developers-tools/genie-4-in-gemini-api/) · [模型页](https://deepmind.google/models/genie/)。

### Hy-Nomas

- **要点：** 腾讯混元的交互视频世界模型，按片段自回归生成，过程中可以改变动作、加入物体、切换场景风格或按轨迹控制相机。
- **用处：** 对照多轮指令和运镜能否持续生效，或测试回到旧视角后布局是否一致。官方有交互演示，发布了训练和推理代码，并有基础、蒸馏和 INT8 权重；视频输出不等于物理仿真。
- **入口：** [项目与互动样例](https://hy-nomas.hy.tencent.com/) · [代码和部署](https://github.com/Tencent-Hunyuan/Hy-Nomas) · [模型卡及权重](https://huggingface.co/tencent/Hy-Nomas)。

### JST2

- **要点：** Viggle 的 JST-2 用带位置、属性与动态信息的 3D 表示生成场景、角色和动作；场景可解码为 3D Gaussian splats，在浏览器里漫游。
- **用处：** 在 PINOC 做场景和角色动作原型。模型生成的动作和产品中规则驱动的碰撞是不同层次，不把演示里的物理效果当成通用物理预测。
- **入口：** [Viggle 发布、案例与 PINOC 入口](https://viggle.ai/jst2) · [API／MCP 文档](https://docs.viggle.ai/v1/introduction)。

### MUNDO

- **要点** 从单张或多张场景图建立可编辑的 3D 代理场景，用场景程序定义物体、物理属性和交互，再由模拟器计算运动，视频扩散模型参考输入图片做渲染。
- **用处** 了解如何把实景照片变成可改物体、设相机路径的仿真场景，用在导航和机械臂操作的研究原型。作者仓库将代码和权重列为待发布。
- **入口** [项目与实景演示](https://mundo-world-model.github.io/) · [技术博客](https://huggingface.co/blog/Luo-Yihang/mundo-world-model) · [发布进度](https://github.com/Luo-Yihang/Mundo)。

### SceneBloom

- **要点** 从文字生成适合具身学习的室内场景。先用视觉语言模型规划功能区，再用扩散图像提出布局，最后把家具朝向、支撑和相邻关系作为约束编译进 3D 场景。
- **用处** 批量构造家具摆放不同的房间，导出给 Habitat 做物体导航训练。仓库提供生成代码和资源下载脚本，默认流程使用 OpenRouter 的视觉模型及需申请访问的 FLUX.1-dev。
- **入口** [项目与房间对照](https://tinaliu0123.github.io/scenebloom/) · [代码、资源与 Habitat 导出](https://github.com/Tinaliu0123/scenebloom)。

### NVIDIA SimReady Assets

- **要点** NVIDIA 的仿真用 USD 资产库，核对时列有 2,919 项物体，涵盖家居、工业和零售场景，数据集采用 CC BY 4.0。
- **用处** 搭建机器人抓取、货架或室内导航场景。可在 SimReady Central 浏览后单独取用所需资产，完整库在核对时约 518 GB。
- **入口** [数据集、文件与许可](https://huggingface.co/datasets/nvidia/simready-assets) · [SimReady Central 浏览器](https://huggingface.co/spaces/nvidia/simready-central)。

### PhysAg3D

- **要点** 从单图生成可交互的 3D 物体。生成器先建带纹理的整件网格，视觉语言智能体再借助几何和仿真工具确定零件、关节与可变形区域，并根据执行结果修订。
- **用处** 查看门、伸缩镜头等可动物体的样例，或试导出 GLB、Blender 与 MuJoCo 文件。复现需要外部 TRELLIS.2 环境和智能体运行时，资产交付记录会注明各项交互验证结果。
- **入口** [项目、交互资产与下载](https://supra-3d.github.io/PhysAg3D/) · [代码与复现环境](https://github.com/Supra-3D/PhysAg3D)。

### Sky-001

- **要点：** Skyfall AI 的工程世界模型先把目标拆成层级部件，再为部件生成构建过程。官方展示了从参考图构造 CAD 装配，以及从建筑轮廓规划 BIM 户型和房间。
- **用处：** 看工程布局、装配树和构建顺序如何生成。样例不能代替公差、力学和可制造性审查；产品页提供早期访问候补。
- **入口：** [发布文与 CAD／BIM 对照](https://skyfall.ai/blog/introducing-sky-001) · [官方产品与早期访问](https://skyfall.ai/sky-001)。

### Matrix-Game 4.0

- **要点：** Skywork 把游戏状态、物理和输入交给可执行引擎。因果视频模型按块把低模 RGB 代理渲染成成品画面，编码智能体可根据玩家指令补规则和动态提示词。
- **用处：** 试游戏正常运行时换一套视觉渲染方案。已放出浏览器 Demo 代码、场景资产及权重，并有单 GPU 推理路径；和使用语义图条件的 [[#StreamRender-H3]] 可作对照。
- **入口：** [项目、技术报告与演示](https://matrix-game-v4-0.github.io/page/) · [代码与部署](https://github.com/SkyworkAI/Matrix-Game) · [权重与游戏资产](https://huggingface.co/Skywork/Matrix-Game-4.0)。

### Multics

- **要点：** 港大与腾讯 ARC 的多人生成式世界模型。给定各玩家的初始画面、操作和相机轨迹，按玩家、小组、全局三层交流生成同一场景的各路视频，兼顾视角重叠的一致性和独立操控。
- **用处：** 对照同一物体在多人视角是否一致、互不相关的动作是否串扰。代码和权重已发；作者用 4 人训练的权重试到 10 人推理，不代表可在普通显卡实时运行。
- **入口：** [项目、论文与多人样例](https://karine-huang.github.io/Multics/) · [训练和推理代码](https://github.com/TencentARC/Multics) · [模型与示例输入](https://huggingface.co/TencentARC/Multics)。

### StreamRender-H3

- **要点：** NVIDIA 的交互渲染原型。代码引擎保留地图、碰撞和玩家输入，把逐帧语义图交给两步 H3 扩散渲染器；参考图控制外观，同一路线能换成雪景或黄昏。
- **用处：** 看如何把游戏逻辑与画面解耦。源码和推理资产已发；赛车案例中 8 张 GB200 的两步扩散渲染阶段 P50 为 218 ms，不是浏览器端到端延迟，也不是 [[#Open-H3-Regenerate-2K]] 那类离线视频重绘。
- **入口：** [NVIDIA 技术文与赛车演示](https://nvlabs.github.io/Sana/Sol-Engine/StreamRender-H3/) · [Sol-Engine 源码与部署](https://github.com/NVlabs/Sana/tree/sol-engine/models/streamrender_h3) · [推理资产](https://huggingface.co/Efficient-Large-Model/StreamRender-H3)。

### Streaming Code World Model

- **要点：** Code World Model 的因果流式实现。只用起始帧、当前及此前的代理画面和已生成视频块，不看未来帧；作者放出了基于 MiniMax-H3 的 35 步和 4 步 LoRA。
- **用处：** 拿 CARLA 样例比较长时间漂移和蒸馏速度。官方测试单张 H200 上生成约 0.71 秒视频需约 5.1 秒，仍非实时，适合和 [[#Matrix-Game 4.0]] 对照。
- **入口：** [代码、测试条件与样例](https://github.com/TingtingLiao/streaming-code-world-model) · [LoRA 检查点](https://huggingface.co/Luffuly/streaming-code-world-model)。

### RP1

- **要点：** RoboParty 的 ROBOTO 01 全栈人形机器人平台。总仓索引机械 CAD、电路、物料清单与装配资料，也链接关节固件、Linux BSP、URDF／MJCF、部署接口和运动训练项目。
- **用处：** 按子系统查结构、电控或仿真资料，先在仿真里核对关节定义和控制接口。总仓主做导航；配置和实验策略的适配状态以子仓发布说明为准。
- **入口：** [GitHub 总仓与子仓导航](https://github.com/Roboparty/RP1) · [产品配置和规格](https://roboparty.com/products/RP1)。

### PingpongDuo

- **要点：** 人形机器人乒乓球双打研究。团队层规划两台机器的站位并筛除高碰撞风险方案，单机层把步法和击球技能分开，可依次击球、让位、再回位。
- **用处：** 用作多机器人协作和动态避碰案例，分别看真机回合与论文的仿真指标。项目页提供真机视频和交互仿真预览；不是可直接下载部署的全套控制栈。
- **入口：** [项目、真机录像与交互仿真](https://www.archon.tech/research/pingpongduo) · [论文](https://arxiv.org/abs/2610.20579)。

### WorldPlay 2

- **要点：** 流式交互世界模型，将逐帧转向、移动等动作与场景、角色、事件等语义条件分开；用压缩历史和少步蒸馏延长生成，减少长时间交互的漂移。
- **用处：** 对比走动、重访旧地点以及更换场景事件时的响应速度与连续性。已发布部署代码和 Fast、BI、AR 权重；基于 Wan2.2 I2V，官方浏览器部署示例默认 4 张 B200，不能把演示当成普通单卡实时规格。
- **入口：** [项目、论文与演示](https://worldplay2.github.io/) · [官方代码和部署](https://github.com/WorldPlay2/WorldPlay2) · [4 步 Fast 权重](https://huggingface.co/aejion/WorldPlay2-Fast)。

### FlashDexRetarget

- **要点：** 用共享的强化学习策略将多段人手—物体交互演示重定向到机器人灵巧手，在仿真中筛出成功轨迹；不同于为每段演示单独求解。
- **用处：** 批量构建仿真操作数据，检查接触、物体轨迹和任务成功率。研究代码已公开，MANO 模型与输入数据需按各自条款取得；仿真通过不是同一策略可直接用于真机的证明。
- **入口：** [项目、论文与操作样例](https://holiday-robot.github.io/FlashDexRetarget/) · [官方实现与数据要求](https://github.com/Holiday-Robot/FlashDexRetarget)。

### TERRA（EPFL）

- **要点：** EPFL 的肌骨运动重建与控制研究。从只有人体动作轨迹的数据推断支撑地形，然后把动作重定向到肌肉驱动模型，在仿真中学习能追踪多种地形动作的策略。
- **用处：** 复查楼梯、斜坡等地形的脚底接触与步态追踪。已公开代码及部分仿真工件，人体模型和数据集各有条款；这是运动研究，和语言模型 [[#GPT-6.1 Terra]] 无关。
- **入口：** [项目、论文与地形样例](https://cnai.epfl.ch/terra/) · [代码、发布工件与依赖条款](https://github.com/amathislab/terra)。

### CoDimRecon

- **要点：** 从同一场景的多视角 RGB 图片重建可编辑、可仿真的场景。为绳索、布料或纸张、厚软物体分别使用曲线、曲面和体积表示；用渲染和交互测试检查重建，而非把一切都做成静态网格。
- **用处：** 看铺布、折纸和按压软物体的仿真案例，区分外观匹配与接触、形变是否可信。项目页提供论文和演示，代码标为待发布；可和侧重单物体的 [[#PhysAg3D]] 对照。
- **入口：** [项目、仿真样例与方法](https://shuzhaoxie.github.io/CoDimRecon/) · [论文](https://arxiv.org/abs/2609.36024)。

### InSpatio-World 1.5

- **要点：** 从单图、图集、全景或视频生成可随相机移动探索的新视角。视频模式还能预测动态场景的后续视角；新显露区域是模型生成的，不是原场景的实测重建。
- **用处：** 做虚拟运镜、场景漫游原型或对照大幅换视角的一致性。提供在线演示、代码和权重；README 明确代码 Apache-2.0 不自动覆盖外部依赖。
- **入口：** [项目与演示](https://inspatio.github.io/inspatio-world-1.5/) · [部署和输入模式](https://github.com/inspatio/inspatio-world-v1.5) · [权重仓](https://huggingface.co/inspatio/world-1.5)。

### TactileStep

- **要点：** 在人形步态策略中引入足底压力，把接触分布和步态阶段转成训练、运行时都能用的信号。论文有仿真和 Unitree G1 真机实验。
- **用处：** 看台阶和坡面上的落脚冲击、踩边与站立稳定性，避免只看是否通过地形。项目页提供论文和视频，代码链接标为待发布。
- **入口：** [项目、论文与真机演示](https://tactilestep.github.io/) · [论文](https://arxiv.org/abs/2609.28959)。

### Robot badminton

- **要点：** 人形机器人羽毛球研究。以人类挥拍数据扩充目标条件动作，由分层强化学习策略依据羽球状态选择并组合挥拍技能。
- **用处：** 看真机正手、反手、跳击和持续人机回合，区分真机样片与可复现的通用运动策略。核对时项目页提供演示和论文，未列公开代码。
- **入口：** [项目与真机回合](https://sunlight02.github.io/humanoid-badminton/) · [论文](https://arxiv.org/abs/2609.31840)。

### WorldCrafter

- **要点：** 腾讯 ARC 等的交互视频世界模型。从图片或文字开始，通过目标相机位姿查询隐式 3D 感知记忆，从历史画面提取对当前视角有用的信息，不显式估计深度或做几何变形。
- **用处：** 做相机控制的漫游实验，沿同一路径回访，检查物体、布局和动态场景是否一致。已发布代码与少步 Fast 检查点；视频中的稳定外观不等于输出了可编辑 3D 网格。
- **入口：** [项目、论文与回访实验](https://drexubery.github.io/WorldCrafter/) · [官方代码](https://github.com/TencentARC/WorldCrafter) · [Fast 权重](https://huggingface.co/TencentARC/WorldCrafter-Fast)。

### GAE

- **要点：** Geometry-Native Autoencoder 把几何基础模型的特征压进共享潜空间，使生成结果能联合解码为 RGB、深度、相机等几何信息，而不是先出视频再独立估深度。
- **用处：** 从单张图和文本试相机可控的多视角生成，对照像素画面与点云的一致性。代码和约 1B 的 GAE-D64 检查点已发布；不要把研究样例视为扫描级场景重建。
- **入口：** [项目与点云对照](https://jiah-cloud.github.io/GAE.github.io/) · [训练与推理仓库](https://github.com/TencentARC/GAE-GeometricAutoEncoder) · [GAE-D64-1B 权重](https://huggingface.co/TencentARC/GAE-D64-1B)。

### FLUX 3 Action

- **要点：** Black Forest Labs 的 7B 开放权重世界动作模型，用图像观察、任务指令和设备状态预测一段控制动作。它不是生成静态图像的 [[#FLUX 3 Image]]。
- **用处：** 在仿真或桌面机械臂上评估抓取、放置等操作。先确认检查点支持的相机、设备和动作格式，再测对新摆位的泛化；权重使用 FLUX Kommunity License，不是无限制商用。
- **入口：** [产品与机械臂样例](https://bfl.ai/models/flux-3-action) · [模型说明与许可](https://docs.bfl.ai/flux_3/flux3_action_overview) · [代码与权重入口](https://github.com/black-forest-labs/flux-action)。

### Skild AI soccer

- **要点：** Skild AI 以 S1 为基础，在仿真中让足球策略与近代版本的自身对打，通过进球目标学到连续的全身控制。发布文随后展示了向实体人形机器人的迁移。
- **用处：** 比较仿真中学到的动作组合和真机演示，关注跌倒恢复与追球稳定性；文章里的 140 年是模拟累计对战时长，不是实际训练墙钟时间。发布文未给可下载策略。
- **入口：** [Skild AI 发布与仿真、真机对照](https://www.skild.ai/blogs/physical-self-play)。

### Jing Dao

- **要点：** XGEN 把两个研究件连成闭环：DAO 保存并更新共享状态与规则；JING 根据可见状态和行动历史生成某一观察者的第一人称声画。
- **用处：** 观察多个视角和重复访问是否保留同一事件。JING 有独立代码和权重入口；不要把它等同于整套 DAO 持久世界系统，项目也提示快速运动和长会话仍会失稳。
- **入口：** [JING／DAO 官方研究页](https://xgenlabs.ai/research/generative-world-simulation) · [JING 模型卡](https://huggingface.co/XGENlabs/XGEN-JING)。

### GPT-Policy

- **要点：** 面向机器人上下文学习的视觉语言智能体框架。将示范和当前观测整理成上下文，配合几何定位、动作分块和执行反馈，在部署时适应任务，不改主模型参数。
- **用处：** 比较已有示范能否帮助新物体、新摆位下的机械臂操作，并记录错误恢复，而不只看是否最终完成。论文有真实任务实验，公开代码不等于支持任意机器人。
- **入口：** [项目、论文与真机例子](https://cheng-haha.github.io/GPT-Policy/) · [官方代码与依赖](https://github.com/cheng-haha/GPT-Policy)。

### Odyssey-3

- **要点：** Odyssey 的自回归扩散世界底座。以视觉数据预训练共享表征，再用动作示范训练面向特定任务的解码器或策略；发布文展示机械臂和游戏等应用。
- **用处：** 研究同一底座如何迁移到不同观察与动作空间。区分预训练底座、任务微调和合作方工程；官方演示说明特定配置能做什么，不证明通用即插即用，也未在该公告列出公开权重。
- **入口：** [官方发布、实验条件与合作样例](https://odyssey.systems/introducing-odyssey-3)。

### LightNav 0.5

- **要点：** Light Origins 用 Light World Engine 的仿真数据训练视觉导航策略，发布文对照指令导航和真实机器人上的迁移。
- **用处：** 用不同本体和相机配置测路线跟随与碰撞率，区分基准结果和现场环境泛化。代码和模型入口已公开，使用官方 Light License，商用需另核条款。
- **入口：** [发布、评测与实机案例](https://www.lightorigins.com/en/blog/lightnav-0.5) · [代码与部署](https://github.com/lightorigins/LightNav-0.5) · [模型卡](https://huggingface.co/LightOriginsHQ/LightNav-0.5)。

### A Mesh to Remember

- **要点：** NVIDIA 等提出 M2R：把生成的视觉特征写回对应网格表面，在回访或换观察者时读取。显式网格保存几何状态，生成渲染补外观。
- **用处：** 用重开抽屉、跟踪移动物体或多人不同机位来检查外观记忆；这是研究结果，不等于获得完整世界模型或保证所有未见区域一致。
- **入口：** [研究项目与对照样片](https://research.nvidia.com/labs/sil/projects/m2r/) · [论文](https://arxiv.org/abs/2611.32445)。

### Holosoma Tracker

- **要点：** Amazon FAR 的 Unitree G1 全身动作跟踪基线。Local 用公开动作数据训练；Global 加入全局位姿观测，项目发布训练代码、ONNX 检查点、部署运行时和评测协议。
- **用处：** 比较本体动作跟踪、全局位置误差与仿真到实机的差异。先在仿真回放确认机器人版本、观测和动作范围，再决定是否做实机测试。
- **入口：** [项目和实机／仿真对照](https://amazon-far.github.io/holosoma-tracker/) · [官方分支、检查点和复现](https://github.com/amazon-far/holosoma/tree/release/holosoma-tracker)。

### Synchro

- **要点：** 1.3B 的视频世界模型，按视角和时间联合自回归，用同一模型支持单人、多玩家与第一、第三人称视点；项目展示从单图和源视频开启多人视角。
- **用处：** 检查不同观察者是否看到同一事件、长时间转身后布局是否保持。项目帧率属于其测试设置，页面将模型发布标为审核中。
- **入口：** [项目、多视角样片与发布状态](https://synchro-world-model.github.io/) · [论文](https://arxiv.org/abs/2612.04228)。

### Game-Anything

- **要点：** HKUDS 的开源游戏制作流程，将题材、知识或规则转成可玩的浏览器游戏。以独立评审和规则验证器检查游戏，再用同一模拟逻辑提供可无界面运行的训练环境。
- **用处：** 把排队、交通或算法等规则做成交互练习，或拿种子可复现的关卡当智能体评测环境。它生成可执行规则和游戏项目，不是视频世界模型。
- **入口：** [项目代码、GameHub 与环境 API](https://github.com/HKUDS/Game-Anything)。

### Kandinsky World Model 1.5

- **要点：** 基于 Kandinsky 6.0 Video Lite 适配道路场景的生成模型。发布四个检查点：基础道路视频、按标定轨迹控制相机、自回归延展、以及双参考帧之间的生成。
- **用处：** 在同一起始画面比较运镜、天气或道路事件，制作合成驾驶素材。它输出视频，不能代替带交通动力学、传感器和闭环验证的驾驶仿真。
- **入口：** [官方仓库、样例与推理说明](https://github.com/kandinskylab/kandinsky-wm-1.5) · [四个检查点](https://huggingface.co/kandinskylab/Kandinsky-WM-1.5-AV)。

### MuscleMan

- **要点：** FieldAI、CMU 和 SFU 的全身运动与操作研究。作者展示未改装的 Unitree G1 搬梯、举杠铃和推动载货地牛；315 kg 指地牛与载荷被推动的总重，不是机器人的举升载荷。
- **用处：** 研究双手、躯干和步态如何协同分担负载。实机演示不等同于通用额定载荷或安全认证；仿真回放的载重也需和实机分别看，代码在项目页标注待发布。
- **入口：** [作者项目、论文与仿真回放](https://muscleman-robot.github.io/) · [本批来源的 X 转载](https://x.com/OptimusMXS/status/2130810880568758487)。

### EngineAI 人形机器人演示

- **要点：** 本批的 Engine AI humanoid robot 链接指向 Smoke-away 转发的动作演示，文案提到后空翻。原帖未提供精确机型、实测遥操作延迟或自主性说明。
- **用处：** 仅作实机动作表现参考；比较遥操作响应时所需的输入到动作延迟、控制链路和重复成功率，不能从短片或转发文案推定。
- **入口：** [X 演示转发](https://x.com/SmokeAwayyy/status/2130954197541794174) · [众擎机器人官方机型目录](https://en.engineai.com.cn/)。

### Unitree RobotSkills

- **要点：** 宇树公开的机器人技能库，让 Codex、Claude Code 等智能体调用现成的画画、下棋、桌面整理等技能。仓库按 R1-D、R1-7a、G1-D 等实机列出任务与验证模型，不需要为现有技能重新训练。
- **用处：** 按机器人型号查可复用技能，也可对照输入、任务流程与实机样例。视频加速并裁掉部分推理和网络等待，不应用来估算单次任务耗时。
- **入口：** [官方仓库、技能与机型验证表](https://github.com/unitreerobotics/unitree_robotskills)。

## 语言模型与翻译

### Hy-MT3

- **要点：** 腾讯混元第三代专用翻译模型，覆盖 102 种语言，开放 1.8B、7B、30B-A3B 权重及量化版本，也发布了翻译评测工具 TransRubric。
- **用处：** 从 1.8B GGUF 开始试离线翻译，拿真实文本抽查术语、占位符和遗漏。图片翻译是 OCR 后接翻译，不是直接把图片交给这个文本模型。
- **入口：** [代码、报告与权重索引](https://github.com/Tencent-Hunyuan/Hy-MT3) · [1.8B GGUF](https://huggingface.co/tencent/Hy-MT3-1.8B-GGUF)。

### Inkling 2 Mini

- **要点：** Thinking Machines Lab 的开放权重图文模型，26.4B 总参数、3.4B 激活；每个 token 重复执行中间层三次，所以实际计算量高于按 3.4B 单次估算。
- **用处：** 本地对照编码质量、延迟和输出长度。官方混合精度权重约 20 GB；这是权重体积，不是完整运行时的内存需求。
- **入口：** [发布与架构说明](https://thinkingmachines.ai/news/inkling-2-mini/) · [模型卡与权重](https://huggingface.co/thinkingmachines/Inkling-2-Mini)。

### GLM-5.4

- **要点：** 智谱的 Loop Transformer 旗舰，复用共享层做两轮计算。官方文档列出 1M 上下文，输入可含文本、图片、视频和文件，输出是文本。
- **用处：** 比较跨文件编码、截图理解和工具调用。核查时官方文档指向 GLM Coding Plan，一般 Model API 仍待安全评估后开放。
- **入口：** [官方发布](https://z.ai/blog/glm-5.4) · [接入与架构文档](https://docs.z.ai/guides/llm/glm-5.4)。

### ERNIE 5.5 Flash Preview

- **要点：** 百度文心 5.5 Flash 的首个后训练版本，280B 总参数、14B 激活，1M 上下文。模型是纯文本输入输出，发布页的游戏、3D 和视频案例由 Agent 调用工具完成。
- **用处：** 评估长文档和长程工具任务。模型卡已有 Apache 2.0 权重，含 FP4 专家、FP8 和 BF16 版本入口；从千帆接入时模型 ID 是 `ernie-5.5-flash-preview`。
- **入口：** [官方发布](https://ernie.baidu.com/release/ernie-5-5-flash-preview/) · [权重与部署说明](https://huggingface.co/baidu/ERNIE-5.5-Flash-Preview) · [千帆模型列表](https://intl.cloud.baidu.com/en/doc/qianfan/s/7m95lyy43-intl-en)。

### Ling-3.2-air

- **要点：** inclusionAI 的开放权重原生多模态模型，混合线性注意力 MoE，124B 总参数、5.5B 激活，主打专业文档推理和工作流自动化。
- **用处：** 试 PDF 证据提取和多步骤办公任务，用引用位置核对结论；官方长上下文部署示例使用多卡，`air` 不等于小显存可跑。
- **入口：** [模型卡、权重与 SGLang／vLLM 说明](https://huggingface.co/inclusionAI/Ling-3.2-air)。

### HY4 Flash

- **要点：** 腾讯混元图文 MoE，总计约 220B（含约 64B Engram 查表参数），每 token 约 12B 激活，最高 1M 上下文；输入文本和图像，输出文本。
- **用处：** 评估长文档、图文推理和编码；部署前按全量权重与 KV 缓存估资源，不能按 12B 估。官方有权重及 FP8 版本，按 Tencent Hy 许可使用。
- **入口：** [官方模型卡与权重](https://huggingface.co/tencent/Hy4-flash) · [部署仓库](https://github.com/Tencent-Hunyuan/Hy4-flash) · [腾讯研究页](https://hy.tencent.ai/research/hy4-flash/)。

### SenseNova Loop 9B

- **要点：** 商汤的 `SenseNova-Loop-9B` 是约 9B 的图文模型，使用共享中间层两次，把 32 个物理层扩为 56 次层计算，支持最高 512K 上下文，输入图文、输出文本。
- **用处：** 在较低显存下做图文推理和代码对照。官方 4-bit 权重约 4.9 GB，不含运行时；官方示例中 256K 上下文、8-bit KV 的显存约 15 GiB。
- **入口：** [官方发布与部署说明](https://www.sensetime.com/en/news/sensenova-loop-9b-release-20261118-1435) · [代码](https://github.com/OpenSenseNova/SenseNova-Loop) · [权重索引](https://huggingface.co/collections/sensenova/sensenova-loop) · [官方 AWQ](https://huggingface.co/sensenova/SenseNova-Loop-9B-AWQ) · [官方 GGUF](https://huggingface.co/sensenova/SenseNova-Loop-9B-GGUF)。

### Maxwell V1 Flash

- **要点：** 纯文本 MoE，模型卡口径为 35B 总参数、3B 激活（不含词嵌入），支持 256K；块稀疏注意力选择远处相关块，仍保留完整历史的 KV 缓存。
- **用处：** 试长代码库、函数调用和东南亚语言任务。Apache 2.0 权重已发布，部署按官方支持的推理后端核对，不把稀疏注意力速度当作整条工作流速度。
- **入口：** [模型卡、技术报告与 vLLM 指南](https://huggingface.co/maxwell-model/Maxwell-V1-Flash) · [官方试用](https://maxwell-llm.ai/playground)。

### Sage S2.1 Flash

- **要点：** 书生团队的约 320B MoE，通过专用编码器和投影器接入晶体结构、光谱等科学数据，同时支持通用图文推理、搜索、编码和工具调用。
- **用处：** 试材料数据理解、文档证据提取或可核验的科研工作流。科学输入通常需配对应的预处理、编码器和投影器，不是把原始科学文件直接发给普通聊天端点。
- **入口：** [中文项目页](https://internlm.github.io/Sage-S2.1-Flash/) · [技术报告](https://arxiv.org/abs/2611.21072) · [MIT 权重、投影器与部署](https://huggingface.co/internlm/Sage-S2.1-Flash)。

### Sage-A1.5

- **要点：** 上海人工智能实验室基于 Qwen3.6 和 Agents-A1 构建的 35B MoE，原生上下文 256K。可把任务交给独立上下文的子智能体，也可在运行中复核证据、改换检索方向。
- **用处：** 在公开资料检索或普通工程任务上，对照单智能体、并行分工和开启自复核的结果，重点核对引用与可重现性。它与 [[#Sage S2.1 Flash]] 的科学数据编码器路线不同。
- **入口：** [官方项目与评测案例](https://alpha-innovator.github.io/Sage-A1.5/) · [模型卡与权重](https://huggingface.co/InternScience/Sage-A1.5) · [官方模型集合](https://huggingface.co/collections/InternScience/sage-a15)。

### Gemini 4 Carbon

- **要点：** Google 面向长程、高难度推理和复杂工程的 Gemini 4 型号，适合需要在多个模块间追证据、持续试验和验证的任务。2026-10-28 向部分受邀机构开放，2026-11-10 扩展至 Gemini API 付费层和企业渠道。
- **用处：** 用于跨仓库迁移设计、复杂故障根因分析或验收；把常规实施交给 [[#Gemini 4 Hydrogen]]，再比较通过率、总时长和实际成本。付费开发者可从 Google AI Studio 接入，Google AI Ultra 用户可在 Antigravity 里选用。
- **入口：** [首次发布（10 月 28 日）](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-carbon/) · [正式开放公告](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-carbon-now-available/) · [开发者接入公告](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-4-carbon-developers/) · [Antigravity 模型选择与接入限制](https://antigravity.google/docs/models)。

### GPT-6.1 Terra

- **要点** OpenAI 面向日常知识工作与计算机操作的模型，重点是视觉推理、工具执行和写作。发布文给出技术图纸、视频逐镜检查与桌面应用操作等案例。
- **用处** 评估截图理解、表单录入和带验收标准的多步骤任务。托管 API 的模型 ID 为 `gpt-6.1-terra`，符合条件的 ChatGPT Work 和 Codex 可用；官方说明不在 Chat 标签页提供。
- **入口** [官方发布与评测说明](https://openai.com/index/introducing-gpt-6-1-terra/) · [API 型号与产品可用性（官方发布记录）](https://help.openai.com/en/articles/9624314-model-release-notes)。

### Gemini 4 Hydrogen

- **要点：** Google 在 2026-11-12 发布的 Gemini 4 日常执行型号，主打低延迟的代码迭代、工具调用和多模态任务。官方列出 1M 上下文及四档推理强度，Google AI Studio 与 Gemini API 可接入。
- **用处：** 试改代码、跑测试和快速验证；也可在多模型流程里让 [[#Gemini 4 Carbon]] 做架构判断、Hydrogen 实施。测自己的工作流时固定推理档位，不用单个榜单推断两者可以互换。
- **入口：** [官方发布与选型](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-hydrogen/) · [开发者接入说明](https://blog.google/innovation-and-ai/technology/developers-tools/build-with-gemini-4-hydrogen/)。

### Kimi K3.1 Pro

- **要点：** 月之暗面在 Kimi K3 上进一步后训练的 3T 级开放权重多模态模型，支持 100 万 token 上下文，主打软件工程、3D 创作和长程研究。
- **用处：** 用同一套验收条件试跨文件重构、多文档证据综合和设计任务。可先在 Kimi 或 API 里试用；完整权重也已发布，自部署前核算显存并看模型许可。
- **入口：** [官方技术博客与 API 入口](https://www.kimi.ai/blog/kimi-k3-1-pro) · [模型卡、权重与许可](https://huggingface.co/moonshotai/Kimi-K3.1-Pro)。

### MiniMax M3.1 Flash

- **要点：** MiniMax 的多模态 MoE，约 428B 总参数、23B 激活；输入文字、图像或视频，输出文字，最长 1M 上下文。模型使用稀疏注意力和 DSpark 推测解码。
- **用处：** 试截图驱动的桌面任务、代码修改和长文档工具调用。首发先开 API，核对时已有官方权重；这里的 Flash 是语言模型，不是视频模型 [[#FastH3 Omni]]。
- **入口：** [官方发布与 API 入口](https://www.minimax.io/blog/minimax-m31f) · [模型卡、权重与社区许可](https://huggingface.co/MiniMaxAI/MiniMax-M3.1-Flash)。

### Fable 5.2 review

- **要点：** AI Search 的第三方视频《Claude Fable 5.2 is a freak》。用 Claude Code 和外部工具试动画、音乐、Blender 和 Unreal 项目，观察长任务中的自检、返工和交付。
- **用处：** 看片中 00:54 的动画案例、13:07 的房产 VR 和 17:04 的 Unreal 案例。视频有赞助，且产物来自模型、工具和素材的组合，不宜当单模型基准；官方模型和 API 信息见 Anthropic 原文。
- **入口：** [AI Search 原视频](https://www.youtube.com/watch?v=S7lpCyZSdJQ) · [视频章节备用](https://postsingularityinstitute.org/en/syntheses/UCIgnGlGkVRhd4qNFcEwLL4A_S7lpCyZSdJQ/) · [Anthropic 官方发布](https://www.anthropic.com/claude-fable-and-mythos-5-2)。

### Muse Ember

- **要点：** Meta 的轻量多模态执行模型。Muse Ember 1.1（`muse-ember-1.1`）和 1.0 共用请求格式，输入可含文本、图片、音频、视频和 PDF，输出文本，官方上下文为 1,048,576 token。
- **用处：** 在 Meta Model API 或 Muse Code 批量做字段提取、分类、路由或编码子任务。已有 1.0 调用可对照改模型 ID 后重测；1.1 不再因长提示加价，旧版超过 200K 输入 token 仍适用长上下文费率。不是本地权重。
- **入口：** [Muse Ember 1.1 产品页](https://dev.meta.ai/models/muse-ember) · [官方两代模型规格与计费文档](https://dev.meta.ai/docs/muse-ember)。

### Gemini Decisions API

- **要点：** Google 的多模态封闭式判定端点，模型 ID 为 `gemini-decision-1`。复用一份文本、图片、音频、视频或 PDF 输入，一次对最多 1,000 个独立的是非、多选或量表题评分，输出概率或置信度，不逐字生成答案。
- **用处：** 做请求分类、模型路由、规则检查或文档评分。先用业务样本校准阈值，把低置信度样本交给人工或更强模型；它不适合代替开放式问答。
- **入口：** [Google 发布与示例](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-decisions-api/) · [开发者文档](https://aistudio.google.com/docs/decisions-api)。

### Nanbeige4.3-33B

- **要点** 南北阁 4.3 系列的 33B 教师模型，面向长程编程和办公智能体任务。已发布对话和 Base 权重，作者同时提供 FP8、INT8 和 INT4 量化版本。
- **用处** 用对话版权重评估跨文件改代码和工具调用，用 Base 版做后训练。模型卡同时给出 Transformers、SGLang 和 vLLM 的示例及各项基准所用的智能体框架。
- **入口** [官方模型卡与权重](https://huggingface.co/Nanbeige/Nanbeige4.3-33B) · [Base 与量化版本索引](https://huggingface.co/Nanbeige)。

### LFM3

- **要点** Liquid AI 的端侧模型家族，从 1.7B 底座派生文本、视觉、语音、全模态和决策型号。底座混用门控短卷积、滑窗注意力和全局注意力，文本型号支持 256K 上下文。
- **用处** 按输入模态挑一个约 2B 的型号做本地抽取、工具调用或固定选项判断。官方称文本版权重 4-bit 约 1 GB，实际部署还要计入上下文缓存和运行时开销。
- **入口** [官方发布、型号对照与接入](https://www.liquid.ai/blog/lfm3) · [权重集合](https://huggingface.co/collections/LiquidAI/lfm3)。

### Apex 35B

- **要点** Apex Intelligence 的 `Apex-35B-V1.0` 基于 Qwen3.6-35B-A3B 再训练，约 3B 激活、256K 上下文。团队用自动化研究系统辅助构造训练数据、筛选实验和优化推理。
- **用处** 本地试科研代码、数值模拟和工具调用。官网的机器人案例通过外部视觉工具把图像转成供模型推理的文字描述。官方发布 BF16 和多档 GGUF，模型卡标注 Apache 2.0。
- **入口** [厂商发布与案例](https://www.apexin.com/apex-35b/) · [模型卡与权重](https://huggingface.co/Apexintelligence-AI/Apex-35B-V1.0) · [官方 GGUF](https://huggingface.co/Apexintelligence-AI/Apex-35B-V1.0-GGUF)。

### Groot

- **要点** GrootTeam 的开放权重推理模型系列。`Groot-19B-A3B-261023` 是从 Qwen3.6-35B-A3B 派生的原生多模态 MoE，约 19B 总参数、3B 激活，原生上下文为 256K。
- **用处** 试自托管长文档、图文推理和带工具调用的编程任务。19B 版提供 BF16、FP8、NVFP4 和 GGUF，后者的 Q4_K_M 权重约 11.7 GB。
- **入口** [GrootTeam 模型索引](https://huggingface.co/GrootTeam/models) · [19B 模型卡](https://huggingface.co/GrootTeam/Groot-19B-A3B-261023) · [19B GGUF](https://huggingface.co/GrootTeam/Groot-19B-A3B-261023-GGUF)。

### Clover 35B

- **要点** DiffuSpace 的 `Clover-35B-A3B-Preview` 是支持思考模式的 MoE 扩散语言模型。用递归状态处理历史上下文，通过双向注意力在当前块内并行去噪。
- **用处** 研究本地代码与工具任务的生成延迟。官方报告的 680 token/s 来自单张 GB300、BF16、batch 1 和内部任务集，权重和推理代码已发布，支持 SGLang 与 llama.cpp。
- **入口** [官方发布与测速](https://diffuspace.ai/blog/clover-35b/) · [模型卡与权重](https://huggingface.co/Diffuspace/Clover-35B-A3B-Preview) · [推理仓库](https://github.com/DiffuSpace/Clover-35B-A3B-Preview)。

### Spark-X2.6-1.7B

- **要点** XHToken 面向端侧的 1.7B 文本模型，支持中英文、代码、工具调用和三档思考预算。官方提供 Apache 2.0 的 GGUF 权重与本地运行说明。
- **用处** 在较小设备上测试短代码、意图分类和简单工具任务。用同一量化档和短上下文记录首 token 延迟与任务成功率，便于与 [[#LFM3]] 对照。
- **入口** [项目与部署说明](https://github.com/XHToken/Spark-X2.6/blob/X2.6/README.md) · [官方 1.7B GGUF](https://huggingface.co/XHToken/Spark-X2.6-1.7B-GGUF)。

### Gemini 4 Argon

- **要点：** Google 的复杂推理型号，API ID 为 `gemini-4-argon`；支持文本、图像、视频、音频及 PDF 输入，输出文本，输入输出共用约 1M token 的上下文。2026-09-30 首次公布并开始有限预览，10-13 向开发者和企业正式开放。
- **用处：** 用于跨仓代码迁移、长文档对证或科研推理；与更偏高难度长任务的 [[#Gemini 4 Carbon]] 以及偏低延迟的 [[#Gemini 4 Hydrogen]] 做同题对比。走付费 Gemini API 或合资格产品入口，不是下载权重自部署。
- **入口：** [首次公布与有限预览](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-argon/) · [正式开放公告](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-argon/) · [开发者模型规格与接入](https://aistudio.google.com/docs/models/gemini-4-argon)。

### Muse Wonder

- **要点：** Meta 面向长任务的托管模型系列，有 Wonder 与 Wonder Full，官方均列 1M 上下文。发布文用 Active Memory 和 Active Focus 描述跨会话保留重要信息与持续推进目标的能力。
- **用处：** 试跨文件规划、长程工具任务和反复复核；可让 Wonder 做复杂决策，[[#Muse Ember]] 做规格清楚的子任务。普通 Wonder 可走 Meta Model API 或 Muse Code。Wonder Full 仅在 Muse Code 的 Power Usage、Maximum Usage 订阅中提供，不是 API 的 max 推理档；官方文档还列有韩国地区限制。
- **入口：** [Meta 首发与案例](https://research.meta.ai/blog/muse-wonder) · [型号、API 与订阅限制](https://dev.meta.ai/docs/muse-wonder)。

### Muse Spark Open

- **要点：** Meta 开放权重的原生多模态模型，816B 总参数、42B 激活、约 1M 上下文，面向长程编码、推理和工具任务。不是 [[#Muse Wonder]] 的开放版权重。
- **用处：** 试自托管复杂工作流或用第三方 API 对照。官方 Apple Silicon 路径用两台 M5 Ultra Mac Studio，不是普通单机轻量模型；权重适用 Muse Model License，商用有条件。
- **入口：** [官方发布、托管 API 与 MLX 指引](https://research.meta.ai/blog/muse-spark-open) · [官方权重与许可](https://huggingface.co/collections/meta-models/muse-spark-open)。

### Step 5 Preview

- **要点：** 阶跃星辰面向长任务的多模态 MoE，600B 总参数、27B 激活，官方标称最长约 1M 上下文。面向仓库级编码及图文资料分析，支持工具调用。托管 API 型号为 `step-5-preview`，文档列出文本／图像／视频输入、文本输出及最多 64K 输出 token。
- **用处：** 用长文档加截图或多文件变更试图文推理与核验。官方已发布 FP8 和 BF16 权重；部署示例是多卡配置，长上下文还要计入缓存，使用前看 StepFun Model License。
- **入口：** [官方介绍](https://www.stepfun.com/step-5-preview) · [托管 API 规格与用法](https://platform.stepfun.ai/docs/en/guides/models/step-5-preview) · [部署代码与硬件要求](https://github.com/stepfun-ai/Step-5-Preview) · [FP8 权重](https://huggingface.co/stepfun-ai/Step-5-Preview) · [BF16 权重](https://huggingface.co/stepfun-ai/Step-5-Preview-BF16)。

### NVIDIA Nemotron 3.5 Super VL

- **要点：** NVIDIA 的开放权重视觉语言 MoE，120B 总参数、12B 激活，将文本、图像、文档、视频理解和工具调用放在一套模型里。发布提供底座、后训练和 NVFP4 量化检查点。
- **用处：** 阅读含图表 PDF、对视频做问答，或做结构化提取；选量化版前对照实测显存和识别准确率。它不是做语音转写的 [[#NVIDIA Nemotron 3.5 Transcribe]]。
- **入口：** [NVIDIA 技术文与部署入口](https://developer.nvidia.com/blog/nvidia-nemotron-3-5-super-vl-powers-specialized-agents-with-multimodal-reasoning/) · [NVFP4 权重与模型卡](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Super-VL-120B-A12B-NVFP4)。

### Ling-3.1-flash

- **要点：** inclusionAI 的长上下文文本推理模型，官方规格为 560B 总参数、25B 激活和约 1M 上下文，混合线性注意力 MoE，主打编码、检索与多步工具调用。
- **用处：** 用多文件修改或资料检索测试长程执行与验证。MIT 权重可下载，但不能按 25B 激活量估算整套权重占用；与多模态的 [[#Ling-3.2-air]] 和专用医疗文本模型 [[#Ling 3.0 Flash Santé]] 分开选用。
- **入口：** [官方模型卡、权重与部署说明](https://huggingface.co/inclusionAI/Ling-3.1-flash) · [模型卡纯文本备用](https://huggingface.co/inclusionAI/Ling-3.1-flash/raw/main/README.md)。

### LFM2.5-24B-A2B

- **要点：** Liquid AI 的文本推理 MoE，24B 总参数、每 token 约 2B 激活，支持约 128K 上下文。公开底座和后训练权重，有 GGUF、MLX 等本地路线。
- **用处：** 对数据不出设备的工具调用、文本抽取或短代码任务做自托管试验；不要按 2B 模型估算总内存。它是 LFM2.5 系列型号，不是 [[#LFM3]] 的某个视觉或音频版本。
- **入口：** [官方发布与端侧实测条件](https://www.liquid.ai/blog/lfm2-5-24b-a2b) · [权重、格式与 LFM 许可](https://huggingface.co/LiquidAI/LFM2.5-24B-A2B)。

### Next-Concept Modeling

- **要点：** Stanford Hazy Research 的非自回归语言建模方法。把文本编码成从粗到细的离散层级，逐层生成，同一层内并行预测，不按普通自回归模型的方式逐 token 解码。
- **用处：** 对照翻译、摘要和推理实验中延迟与输出质量。作者报告的 10–31 倍生成加速来自论文中的扩散模型基线，不代表比所有自回归模型快；仓库已提供研究代码和任务检查点。
- **入口：** [研究博客与方法图](https://hazyresearch.stanford.edu/blog/2026-10-12-ncm) · [论文](https://arxiv.org/abs/2610.14162) · [代码、权重与复现说明](https://github.com/HazyResearch/ncm)。

### GPT-6 Intelligent UI

- **要点：** ChatGPT 的 Chat 标签页功能。GPT-6 按问题组合文本、图表、按钮、表单等原生组件，界面可随回答流式出现；简单问题仍可只输出文本。
- **用处：** 试交互式计算器、并排方案比较或可改变参数的教学图。公告描述的是 ChatGPT 产品上线，企业可用性受管理员设置影响；不是新 API，也不代表 Work 或 Codex 随该公告换模型。
- **入口：** [OpenAI 发布说明与交互样例](https://openai.com/index/gpt-6-for-everyone/)。

### ALoDLM

- **要点：** Amazon 基于 Qwen3 的扩散语言模型，有 1.7B 和 8B。共享层多轮细化尚未确定的位置；确定的 token 先给其他位置提供上下文，模型按难度分配计算，再并行提交部分 token。
- **用处：** 用同题比较并行解码的准确率、延迟和吞吐；硬件与解码设置需固定，不能外推作者单张 B200 的结果。提供优化和可移植两种推理实现；权重为 CC BY-NC 4.0。
- **入口：** [项目与论文](https://alo-dlm.github.io/) · [8B 模型卡及权重](https://huggingface.co/amazon/ALoDLM-8B) · [官方代码](https://github.com/amazon-science/ALoDLM)。

### Claude Haiku 5.5

- **要点：** Anthropic 面向高频、低延迟任务的小模型，适合摘要、上下文压缩、分类及边界明确的短子任务。Claude Platform 模型 ID 为 `claude-haiku-5-5`。
- **用处：** 把常规抽取或初筛交给 Haiku，复杂判断留给更强模型，再用实际样本测漏检和单位成本。官方 API 对提示词不超过和超过 100K token 分两档计费；批量任务按实际长度估价。
- **入口：** [Anthropic 发布、价格与接入渠道](https://www.anthropic.com/claude-haiku-5-5)。

### Claude Sonnet 5.5

- **要点：** Anthropic 的托管 Sonnet 更新，重点是编码、工具调用和知识工作。Claude Platform 型号为 `claude-sonnet-5-5`；首发标准输入／输出价格均与 Sonnet 5 相同，缓存读取降价。
- **用处：** 用相同代码任务对照 Sonnet 5 的通过率和实际单任务成本；厂商的成本改善不等于单价下降。API 和 Claude Code 默认 effort 不同，比较时固定这一变量。
- **入口：** [官方发布、价格与接入](https://www.anthropic.com/claude-sonnet-5-5)。

### GPT-6.1 Sol

- **要点：** GPT-6 Sol 的升级，面向编码、复杂 PDF 和多步骤应用操作。API ID 为 `gpt-6.1-sol`；首发公告列标准输入／输出每百万 token 2／10 美元，缓存输入 0.10 美元。
- **用处：** 用同一批跨文件变更或办公任务比较正确率和总成本。首发公告面向 API、Work 和 Codex，不代表 Chat 标签页同期上线；与偏日常视觉执行的 [[#GPT-6.1 Terra]] 分开看。
- **入口：** [OpenAI 首发、评测与 API 价格](https://openai.com/index/introducing-gpt-6-1-sol/)。

### IQuest Q1

- **要点：** IQuest 的纯文本代码与推理 MoE，约 320B 总参数、15B 激活，上下文上限为 524,288 token；官方仓提供下载、推理与接入说明。
- **用处：** 比较跨文件修改或长输入代码理解。别按 15B 激活量估算整套权重，保持同一工具环境和上下文预算；不是原生图像、音频或视频模型。
- **入口：** [团队仓库、规格和部署说明](https://github.com/IQuestLab/IQuest-Q1)。

### AREX-2

- **要点：** 智源的 27B 稠密多模态智能体模型，约 256K 上下文。用有可核验反馈的代码和机器学习任务训练多轮修订能力，也评估深度研究表现。
- **用处：** 给同一代码、数据分析或文献任务不同轮次预算，比较是否真有改进，而不只看是否给出更长解释。公开权重采用 Apache-2.0。
- **入口：** [模型卡、评测与权重](https://huggingface.co/BAAI/AREX-2) · [研究代码](https://github.com/VectorSpaceLab/AREX-2)。

### Olmo Core 3

- **要点：** Ai2 的 PyTorch 训练组件库 v3.0.0，不是 Olmo 3 的模型权重。发行记录包括 OLMoDDP 专家并行、混合 MoE 导出和融合注意力的变更；最低 PyTorch 提升到 2.10。
- **用处：** 查分布式训练、导出和升级兼容性。旧融合注意力配置可加载，不保证恢复训练结果数值相同；已移除的 model_ladder 工作流要查旧版。
- **入口：** [Ai2 原公告（本轮 403）](https://allenai.org/blog/olmocore3) · [可访问的官方 v3.0.0 发行记录](https://github.com/allenai/Olmo-core/releases/tag/v3.0.0)。

### MiMo-V2.6

- **要点：** 小米 MiMo 多模态系列。官方 RL 权重中 Pro 为约 1.02T 总参数／42B 激活，Flash 为 309B／15B；两者模型卡均列约 1M 上下文，支持文字、图像、视频和音频输入。另有基于 Qwen3.5 的 9B 蒸馏版。
- **用处：** 以同一批长文档、截图或工具任务比较型号，区分完整 MoE 的部署要求与 9B 蒸馏版的表现；激活量不是全量内存占用。按各自模型卡选用。
- **入口：** [小米系列介绍](https://mimo.xiaomi.com/mimo-v2-6) · [Pro-RL](https://huggingface.co/XiaomiMiMo/MiMo-V2.6-Pro-RL) · [Flash-RL](https://huggingface.co/XiaomiMiMo/MiMo-V2.6-Flash-RL) · [9B 蒸馏版](https://huggingface.co/XiaomiMiMo/MiMo-V2.6-Distill-Qwen-9B)。

### Grok 4.7

- **要点：** xAI／SpaceXSI 的托管模型，主要面向长时编码、文件和知识工作。官方发布将 Cursor、Grok Build 与 API 列为接入渠道；API 型号为 `grok-4.7`。
- **用处：** 对照跨文件修改、长文档整理和自查表现。首发价与 4.6 相同，单价不等于单任务成本；比较时固定推理档位并记录实际 token、耗时及通过率。
- **入口：** [官方发布与测试口径](https://x.ai/news/grok-4-7) · [API 模型目录](https://docs.x.ai/developers/models)。

### GPT-6 Sol 与 Luna

- **要点：** OpenAI 同篇发布的两个托管档位，API ID 分别是 `gpt-6-sol` 和 `gpt-6-luna`。首发每百万输入／输出 token，Sol 为 2／10 美元，Luna 为 0.10／0.50 美元。
- **用处：** 用 Luna 做批量、边界清楚的任务，以 Sol 对照多步骤知识工作和代码修改；不把首发价格视作当前报价，也不把 Sol 与 [[#GPT-6.1 Sol]] 混用。[[#GPT-6 Intelligent UI]] 另记录 Chat 产品体验，不是同一发布。
- **入口：** [OpenAI 联合发布、定价和接入说明](https://openai.com/index/introducing-gpt-6-sol-and-luna/)。

### Opus 5.5 review

- **要点：** AI Search 的第三方视频《Claude Opus 5.5 is ridiculous》。回看可从 03:49 的光线追踪、12:02 的 Blender 场景或 15:00 的 Unreal 作品入手。
- **用处：** 获取多工具创作任务的选题与验收思路。视频是作者选取的案例、有赞助，不等同于受控基准；产品规格和可用条件看 Anthropic 发布。
- **入口：** [AI Search 原视频](https://www.youtube.com/watch?v=gX0L0aFA2xg) · [Anthropic 官方发布](https://www.anthropic.com/claude-opus-5-5)。

### Dots3 Note

- **要点：** dots-studio 的开放权重 `dots3-note preview`。MoE 为 280B 总参数、16B 激活，上下文最高 512K；可读取文字、图像、视频、音频，输出为文本。
- **用处：** 试图文文档、长视频和音频摘要。权重采用 Apache-2.0，FP8 官方示例为单节点 8 卡，不是端侧小模型；和 [[#Dots]] 的常驻办公智能体无关。
- **入口：** [官方介绍（需浏览器加载）](https://studio.dots.ai/dots/dots3-en.html) · [模型卡与权重](https://huggingface.co/dots-studio/dots3-note-prev) · [官方部署仓库](https://github.com/studio-dots-ai/dots3-note-prev)。

### Limite 1B - Violetto

- **要点：** Paradigma 的 1B 稠密自回归模型，专注竞赛数学推理，模型卡标称约 131K 上下文。公开 Violetto 权重，另有配套价值模型和自定义 vLLM 推理插件。
- **用处：** 做小模型数学题实验。记录单次和多次采样的差异、总生成 token、耗时及答案判分；竞赛评测成绩不能外推为通用助手能力。Violetto 模型卡标示 Apache-2.0。
- **入口：** [官方技术文章与评测](https://paradigma.inc/blog/limite-1b-violetto) · [权重与模型卡](https://huggingface.co/paradigma-inc/limite-1b-violetto) · [官方推理插件](https://github.com/paradigma-inc/limite-violetto)。

### Needle 3

- **要点：** Cactus Compute 的端侧文字模型，按层数选择约 29–121M 参数、8–29 MB 的二进制。传入工具定义或抽取字段，输出结构化 JSON，而不是通用聊天。
- **用处：** 适合离线命令解析、表单字段提取或接在 [[#Whistle]] 转写之后。用所选层数在目标设备实测；作者的树莓派 5 解码测速不等于完整任务的延迟或峰值内存。
- **入口：** [官方规格、浏览器试用与测试口径](https://cactuscompute.com/needle) · [Apache-2.0 权重](https://huggingface.co/Cactus-Compute/needle3) · [C++ 引擎](https://github.com/cactus-compute/cactus)。

### Bonsai 2 27B

- **要点：** PrismML 对 Qwen3.8-27B 的低位压缩家族。三值版标称 5.9 GB、支持图文与约 262K 上下文；官方用所选评测组合报告保留 98.2% 的基模表现。
- **用处：** 在 Apple Silicon 或 NVIDIA GPU 比较小内存图文推理，记录加载后内存、KV 缓存和实际准确率。5.9 GB 是权重体积，不是最大上下文下的运行内存；需匹配专用低位内核。
- **入口：** [厂商发布、测试与运行路线](https://prismml.com/news/bonsai-2-27b) · [官方模型集合](https://huggingface.co/collections/prism-ml/bonsai-2)。

### Occamy 1.0

- **要点：** Accio Lab 基于 Qwen3.6-35B-A3B 后训练的图文协作模型，约 35B 总参数、3B 激活，针对保持任务状态、文件处理和连续工具操作。
- **用处：** 对照长文档、表格或跨文件工作，分开记录最终交付质量与实际工具成本。公开权重为 Apache-2.0；3B 激活不代表只需装载 3B 参数，量化版本的效果也要另测。
- **入口：** [官方模型卡、权重与部署路径](https://huggingface.co/Accio-Lab/occamy-1.0)。

### ZGCM-1

- **要点：** 从头训练的 7.39B 稠密语言模型，目标是数学和工具辅助搜索，支持 256K 上下文、思考和直接回答两种模式。
- **用处：** 对照数学题及证据检索，也可沿仓库查数据处理、预训练、中训、SFT 和训练日志。代码采用 MIT，模型和数据各按其卡片条款，不把作者的训练加速比当成推理提速。
- **入口：** [官方代码、模型、数据与训练记录索引](https://github.com/zgcagi/ZGCM-1)。

### MiniMax M4

- **要点：** MiniMax 的原生多模态旗舰，发布文列 2.74T 总参数、66B 激活和约 1M 上下文，并介绍面向长上下文的 MSA2 注意力与 MFlashKV。
- **用处：** 先通过托管 API 或 MiniMax Code 对比复杂代码、长输入和工具任务。发布文和仓库仍将开放权重列为后续，不能按激活参数推测能否本地运行。
- **入口：** [官方发布、规格与接入](https://www.minimax.io/blog/m4) · [官方仓库与权重状态](https://github.com/MiniMax-AI/MiniMax-M4)。

### Olmicro

- **要点：** Ai2 的五个基础语言模型组成的控制实验系列，275M 到 2.7B。发布中间检查点，并提供训练、恢复、转换和评测代码。
- **用处：** 对照模型尺寸、训练阶段与能力变化，或从指定步数继续训练。它是基础模型研究套件，不是开箱即用的指令助手；与训练框架 [[#Olmo Core 3]] 区分。
- **入口：** [官方仓库、各型号及检查点索引](https://github.com/allenai/olmicro)。

### Molmo 3

- **要点：** Ai2 的 4B／8B 开放视觉语言系列，在视频图像理解上增加 3D 几何感知、点定位、分割和空间推理。官方公开权重、训练数据和代码。
- **用处：** 做目标定位、跨帧指认或空间问答，分别验证指点精度、掩码质量与答复正确性；部署留意后端是否支持定位和分割输出头。
- **入口：** [Ai2 发布与能力说明](https://allenai.org/blog/molmo3) · [官方代码](https://github.com/allenai/molmo3) · [8B 模型卡](https://huggingface.co/allenai/Molmo3-8B)。

### VisionPsy2

- **要点：** QVAC 发布的两档亚 1B 视觉语言模型，分别为 490M 和 850M，面向端侧文档、OCR 与图像问答。团队提供 Apache-2.0 的 Safetensors 和 GGUF 权重。
- **用处：** 在手机或小设备比较文档读取质量、延迟和内存；发布文的延迟和内存是特定设备与量化配置，不代表所有手机。
- **入口：** [官方技术文章与测试](https://huggingface.co/blog/qvac/visionpsy2-blog) · [850M 权重](https://huggingface.co/qvac/VisionPsy2-850M) · [490M 权重](https://huggingface.co/qvac/VisionPsy2-490M)。

### Step 5

- **要点：** 阶跃星辰正式 API 型号 `step-5`，支持文字、图像、视频输入和文本输出，文档列 1M 上下文、最高 64K 输出。
- **用处：** 测长文档核对、跨文件工程或网页设计。正式端点和 [[#Step 5 Preview]] 的 `step-5-preview` 不同；公开的 Preview 权重不应当作正式版权重。
- **入口：** [官方产品页](https://www.stepfun.com/step-5) · [正式 API 规格与计费入口](https://platform.stepfun.ai/docs/en/guides/models/step-5)。

### Amazon Ergo

- **要点：** Amazon 的文本型开放权重推理模型，面向编程和多步工具任务。约 1.1T 总参数、55B 激活，可用 Bedrock 或自部署，采用 Amazon Ergo Open-Weights License。
- **用处：** 对比长程任务的通过率与总成本。供应商的 Bedrock 吞吐不是自部署保证；本版不接收图片，也不能按 55B 激活参数估算全量权重内存。
- **入口：** [Amazon 发布与服务条件](https://www.aboutamazon.com/amazon-ergo) · [官方模型卡、许可及部署](https://huggingface.co/Amazon-FMR/Ergo)。

### Qwen4-35B-A3B

- **要点：** Qwen4 的 Apache-2.0 图文 MoE。主网络 35B、每 token 激活约 3B；官方另列 20B n-gram 嵌入和 2B 多 token 预测模块，原生上下文约 1M。
- **用处：** 测长视频、跨文档推理或本地编程。显存和内存预算要把额外模块与缓存算进去，不能按名字或 3B 激活量估算；还需查后端是否支持对应模块。
- **入口：** [官方模型卡、权重与后端说明](https://huggingface.co/Qwen/Qwen4-35B-A3B)。

### MFlashKV

- **要点：** [[#MiniMax M4]] 的长上下文存储组件，开放的是加速器异步读取和写入本地或远端 NVMe 的 I/O 引擎。结合 [[#MiniMax Sparse Attention 2]] 的两层超前选块，解码可预取冷 KV 块而不把全部缓存常驻显存。
- **用处：** 评估集群高并发下的显存占用、每输出 token 耗时和峰值吞吐。官方约 99% 的降幅是 SSD 对 HBM 的单位容量价格，不是整机或单次请求成本；示例涉及裸盘 I/O，不要在有数据的盘上试写。
- **入口：** [MiniMax 技术说明与测试口径](https://www.minimax.io/blog/mflashkv-open) · [I/O 引擎仓库及硬件要求](https://github.com/MiniMax-AI/MFlashKV)。

### MiniMax Sparse Attention 2

- **要点：** MiniMax M4 的块稀疏注意力。查询头共享每 token 的 KV，把历史划成 16 token 的小块；压缩的多头索引选择块，并提前两层计算索引，以重叠选择、预取与计算。
- **用处：** 研究长上下文中「选哪些块」和「从哪里读取」的分工。原 `nv_dev#msa-v2` 入口本轮只读到 v1 说明；下方官方主仓的 MSA2 小节和论文可作为架构入口，算子分支与硬件兼容性需另核对。
- **入口：** [官方主仓 MSA2 小节](https://github.com/MiniMax-AI/MSA#msa2) · [MSA2 论文](https://github.com/MiniMax-AI/MSA/blob/main/docs/MiniMax_Sparse_Attention_v2.pdf)。

### GPT-6.3 Astra

- **要点：** OpenAI 的托管推理模型 `gpt-6.3-astra`，在 ChatGPT、Codex 和 API 推出音视频理解；Codex 和 Responses API 增加持久模式，允许单项任务比普通最高推理档运行更久。
- **用处：** 从录屏、访谈或操作视频提取证据，或让模型处理需要多轮实验的代码和工程任务。将普通模式和持久模式分开考核耗时与正确率，并给长任务明确边界、验收和停止条件。
- **入口：** [OpenAI 发布、可用范围与示例](https://openai.com/index/introducing-gpt-6-3-astra/) · [系统卡](https://deploymentsafety.openai.com/gpt-6-3-astra)。

### Nanbeige4.3-3B

- **要点：** Nanbeige 的小型开放权重工具调用模型，循环使用部分 Transformer 层，非嵌入参数约 3B；从 [[#Nanbeige4.3-33B]] 蒸馏，支持思考和非思考两档。
- **用处：** 作为本地分类、工具路由或结构化输出的小模型起点。用同一运行时和任务对比非思考档的延迟、格式遵从与成功率，不把模型卡的综合基准等同于本机速度。
- **入口：** [官方模型卡、权重与评测设置](https://huggingface.co/Nanbeige/Nanbeige4.3-3B)。

## 智能体编排

### AutoSwarm

- **要点** HKUDS 的多智能体编排工具，能把任务交给本机安装的 Codex、Claude Code、OpenCode 等 CLI，传递上下文并汇总并行结果。仓库另提供 Windows 和 macOS 的桌面入口。
- **用处** 将资料阅读、独立复核或项目子任务分给各有专长的智能体。宿主需要支持 Skill 与本地命令，参与协作的 CLI 使用各自的模型、凭据和权限。
- **入口** [MIT 仓库、接入清单与桌面版](https://github.com/HKUDS/AutoSwarm) · [论文](https://arxiv.org/abs/2610.33048)。

### Claude Duet

- **要点：** Anthropic 的主动式工作助理，可从授权连接器找出待办、准备后续动作，或在后台继续执行任务。2026-12-10 结束研究预览并取消等候名单，向逾 150 个国家的 Pro、Max、Ultra 和 Team 用户开放；欧洲经济区、英国和瑞士仍未开放，Enterprise 需申请私测。
- **用处：** 试会议准备、待办汇总和邮件草稿。先审连接器权限，保留对外发送或改动共享资料的确认步骤；新版可查看与接管浏览器，再交回任务。它是托管应用，不是独立模型权重。
- **入口：** [取消等候名单与地区条件](https://claude.com/resources/articles/claude-duet-waitlist-lifted) · [产品页](https://claude.com/product/claude-duet) · [安全与隐私说明](https://claude.com/resources/articles/claude-duet-safety-privacy-and-security)。

### Dots

- **要点：** OpenAI 的常驻个人或团队智能体产品，在自己的云电脑上跟进多项任务，可接 ChatGPT、Slack、Teams 和已授权应用。不是可下载模型，也不是下列两个同名开源项目。
- **用处：** 试整理项目资料、起草更新或跟进反馈；先限制连接器权限，让发送消息或修改共享数据保留人工确认。个人和企业的可用性依套餐、市场及管理员设置。
- **入口：** [官方发布、权限和开放条件](https://openai.com/index/introducing-dots/)。

### Open Dots（Suparagent）

- **要点：** Anil-matcha 的旧 Open-Dots 仓库已跳转到 Suparagent。它是可自托管的工作区，给命名智能体管理会话、记忆、例行任务和审批，不附带模型或模型订阅。
- **用处：** 评估自管助手的持久化和审批流程，用独立环境测试；桌面、自托管和托管服务不是同一部署。与 [[#OpenDots（CopilotKit）]] 不是同一代码库。
- **入口：** [迁移后的官方仓库](https://github.com/Anil-matcha/suparagent)。

### OpenDots（CopilotKit）

- **要点：** CopilotKit 的持久化办公智能体模板，原仓库目前已停止维护并合入 OpenBot，作为一个界面主题保留；与 [[#Dots]] 无官方产品关系。
- **用处：** 旧模板可看文本、电话和 Slack 界面的集成思路；若要新部署，从受维护的 OpenBot 查权限、模型和外部服务配置，不把模板等同于可用的托管产品。
- **入口：** [原仓库及迁移说明](https://github.com/CopilotKit/OpenDots) · [后续 OpenBot 项目](https://github.com/CopilotKit/OpenBot)。

### Comfy Agent

- **要点：** Comfy Org 将智能体嵌入 ComfyUI，可按描述搭节点、找模型或素材、运行工作流并根据结果迭代。首发已在 Comfy Cloud 开放 Beta；首发文把 Desktop／本地支持写为后续。
- **用处：** 快速搭图像、视频或其他生成工作流底稿，随后人工核对节点、模型许可和积分消耗。不要把 Desktop 能运行本地模型当成该 Agent 已可完全离线。
- **入口：** [官方发布、工作流样例与试用](https://blog.comfy.org/p/comfy-agent-the-first-agent-for-craft)。

### OpenMuse（OpenFuse）

- **要点：** CopilotKit 的旧 OpenMuse 仓库跳转至 OpenFuse。它原是带会话、文件、浏览器和后台任务的个人助理模板；README 确认 OpenFuse 已停止独立维护，合入 OpenBot 成为界面主题。
- **用处：** 旧仓库用于读界面和权限设计；要试维护中的产品，看 OpenBot 的 OpenFuse 主题。它和同样并入 OpenBot 的 [[#OpenDots（CopilotKit）]] 是不同的原项目，也不是 Meta Muse 模型。
- **入口：** [OpenFuse 仓库与迁移说明](https://github.com/CopilotKit/openfuse) · [维护中的 OpenBot](https://github.com/CopilotKit/OpenBot)。

### Dream-RSI

- **要点：** Google 等团队把已有探索分支和执行结果组织成可回放的发现树，离线比较不同探索策略，再把更有希望的策略用于真实任务。改的是探索策略，不是自训练底层模型权重。
- **用处：** 用于读代码优化实验如何区分回放评估和在线验证。历史只覆盖曾探索过的分支，不能替代新实验；项目已发研究代码，不是能通用自我改进的产品。
- **入口：** [论文、方法与消融](https://dream-rsi.com/) · [公开代码与复现范围](https://github.com/zhengkid/Dream-RSI)。

### Z.ai Infra Agent

- **要点：** Z.ai 用基于 GLM-5.3 的智能体和工程师共同搭建、排查并优化 GLM-5.3-Flash 的推理服务。重点是用性能测量和可观察反馈收缩问题，而非让模型直接改进自己的权重。
- **用处：** 看从定位瓶颈、验证修改到监测端到端吞吐的工程闭环。文中的约 3 倍是相对该集群的初始基线，不是通用部署增益；这是案例文章，不是开放的 Infra Agent 权重。
- **入口：** [Z.ai 官方工程复盘](https://z.ai/blog/glm-built-its-inference-infrastructure)。

### Xiaomi 实时 RL

- **要点：** 小米 MiMo-V2.6 的公开强化学习仪表板，按运行和训练步展示选定的指标、评测与更新记录。页面通过浏览器加载曲线和已公开的样本点。
- **用处：** 研究怎样观察训练波动、阶段变化以及评测采样；展示值不是可复现的完整训练日志，也不能只凭“实时”字样判断此刻是否仍在训练。模型选型另看 [[#MiMo-V2.6]]。
- **入口：** [小米官方 RL 仪表板（需浏览器加载）](https://mimo.xiaomi.com/rl/)。

### MiniMax Code

- **要点：** MiniMax 的开源终端编程客户端，支持终端交互与命令式任务，可连官方模型或兼容的自托管端点；客户端代码不是模型权重。
- **用处：** 在测试仓库比较读、改、跑测试的流程，先核对命令审批、工作目录、模型凭据与版本。代码默认 MIT，第三方依赖与资源另有许可。
- **入口：** [官方仓库与配置说明](https://github.com/MiniMax-AI/minimax-code) · [版本发行记录](https://github.com/MiniMax-AI/minimax-code/releases)。

## 检索、记忆与时间序列

### Unlimited OCR 2

- **要点** 百度文心的多页文档解析模型。稀疏参考滑窗注意力（SR-SWA）把文本与图像的引用压进固定大小的参考集合，使长文档解码每步的开销近似稳定，同时保留跨页线索。
- **用处** 把扫描版报告、书籍或长 PDF 转为可检索文本。可用 Transformers 测少量页面，或参考仓库的 SGLang 分页推理设置。模型权重采用 MIT 许可，百度智能云另有 TextMind 入口。
- **入口** [官方仓库和本地推理](https://github.com/baidu/Unlimited-OCR) · [模型卡与权重](https://huggingface.co/baidu/Unlimited-OCR-2) · [论文](https://arxiv.org/abs/2610.39308) · [TextMind](https://console.bce.baidu.com/textmind/application/textParser)。

### OmniEVIE-4B

- **要点：** 腾讯的多模态多向量检索模型，实际约 4.54B 参数，支持文本、图像、版式文档和视频，可返回命中页区或时间段；有完整和压缩索引模式。
- **用处：** 做能追溯来源的多模态知识库检索，例如返回图表所在位置或视频时间戳。它负责找证据，不是负责生成答案的聊天模型。
- **入口：** [模型卡与权重](https://huggingface.co/tencent/OmniEVIE-4B) · [检索代码](https://github.com/Tencent/OmniEVIE)。

### MemT-1.0-Pro

- **要点：** MemT 1.0 是原生记忆模型系列，用固定大小、可更新的内部状态跨会话保留信息，无需每次重传原始历史。Nano、Flash、Pro 分别基于 Qwen、DeepSeek 和 NVIDIA Nemotron。
- **用处：** 可从体量最小的 Nano 比较跨会话状态保存与恢复。需要精确回查证据时仍保留原文或检索层；官方评测中，强文本记忆方案在详细证据检索上仍有优势。Nano、Flash、Pro 分别适用 Apache 2.0、MIT、OpenMDW-1.1。
- **入口：** [官方仓库、版本表与部署](https://github.com/MemTensor/MemT-1.0) · [Nano](https://huggingface.co/MemTensor/MemT-1.0-Nano) · [Flash](https://huggingface.co/MemTensor/MemT-1.0-Flash) · [Pro](https://huggingface.co/MemTensor/MemT-1.0-Pro)。

### LingSante-Pulse

- **要点：** 生理时间序列的表示学习工具：波形支路编码 ECG、EEG、PPG 等信号；持续葡萄糖监测（CGM）支路提取每日与跨日历史表征。
- **用处：** 用仓库合成样例试通特征提取，再在目标数据上做下游评估；定位是算法研究，不是临床诊断工具。
- **入口：** [代码、报告与 CGM 示例](https://github.com/inclusionAI/LingSante-Pulse) · [波形编码器](https://huggingface.co/inclusionAI/LingSante-Pulse-1.0)。

### SLEEP

- **要点** Google Research 的持续学习框架交替运行交互和离线巩固。交互时保留短期状态，离线阶段启用预留的低秩专家，把新增信息蒸馏进长期参数，并用筛选过的合成样本做训练。
- **用处** 读持续学习实验，重点看模型如何吸收新事实、保留旧能力和评估跨阶段回忆。官方在 BABILong 基准上报告了最长 1,000 万 token 的跨阶段知识保留结果。
- **入口** [Google Research 技术解读](https://research.google/blog/the-sleep-framework-a-new-way-for-llms-to-retain-knowledge-in-continual-learning/) · [论文](https://arxiv.org/pdf/2606.03979)。

### EmbeddingGemma 2

- **要点：** Google DeepMind 的 740M 多模态向量模型，把文字、代码、图片、音频和视频映射进同一个 768 维空间。支持 8K 输入和 128／256／512／768 维可截断向量，权重为 Apache-2.0。
- **用处：** 在端侧用文字搜音频、视频或代码，或做不上传原始资料的多模态检索。建库前选定维数并做召回测试；旧向量库迁移前验证兼容性，不混用不同模型的向量。
- **入口：** [Google 官方发布与部署路线](https://blog.google/innovation-and-ai/technology/developers-tools/embeddinggemma-2/) · [模型卡与评测](https://gemma.ai/models/embeddinggemma/model-card-v2/) · [官方权重](https://huggingface.co/google/embeddinggemma-2)。

### AstaBrief

- **要点：** Ai2 Asta 的 8B 科研报告模型，基于 Qwen3-8B，输入研究问题与已检索的文献摘录，输出带引用的报告；不是独立搜索引擎。
- **用处：** 将已有文献整理成提纲或报告，逐条检查原文是否支撑引用。模型权重为 Apache-2.0，公开 SFT 数据则为 CC BY-NC 4.0。
- **入口：** [Ai2 原公告（本轮 403）](https://allenai.org/blog/astabrief) · [可访问的官方模型卡与权重](https://huggingface.co/allenai/AstaBrief_8B) · [训练数据说明](https://huggingface.co/datasets/allenai/AstaBrief_SFT_Mix)。

### CLM

- **要点：** Contrastive Language Model 将状态和候选动作分别编码，在冻结的 Qwen3-8B 上学习两个投影头，用相似度给候选排序。它是打分或重排模型，不会自行生成候选。
- **用处：** 对已有答案、工单分派或界面选项排序，用人工标注的候选集测排序准确率和延迟。公开模型卡列为英语、Apache-2.0；长输入截断会影响排序。
- **入口：** [CLM-v0.1-8B 模型卡](https://huggingface.co/Contrastive-LM/CLM-v0.1-8B) · [官方代码与评测](https://github.com/Contrastive-LM/CLM)。

### Ovis Embedding

- **要点：** ATH-MaaS 的向量模型系列。Omni-3B 把文字、图像、视觉文档、视频和音频映射到同一空间；VL-2B／9B 是图文检索型号，不能拿 Omni 的音频规格套用。
- **用处：** 用文字搜图表、画面或录音片段；接入前按自己的文档与媒体验证召回率、延迟和切片粒度。它输出向量，不生成问答；Omni-3B 模型卡为 Apache-2.0。
- **入口：** [官方型号集合](https://huggingface.co/collections/ATH-MaaS/ovis-embedding) · [Omni-3B 模型卡与检索说明](https://huggingface.co/ATH-MaaS/Ovis-Omni-Embedding-3B)。

### Jev

- **要点：** TypeSafe AI 的托管 System One 决策模型。先限定候选值或字段类型，返回结构化选择、评分和置信度，而不是自由生成一段文字；发布时是早期访问。
- **用处：** 做工单分类、分支或字段判断。固定输出类型能减少格式错误，不保证结论正确；在自己的样本上测校准、误判和转人工阈值。可与 [[#Laya]]、[[#Bespoke Nimble 9B]] 对照。
- **入口：** [TypeSafe AI 首发、用例和接入说明](https://typesafe.ai/blog/introducing-system-one-models-and-jev)。

### Laya

- **要点：** ConvAI Innovations 的非自回归决策模型系列，有英语、多语种和 typed-decisions 检查点。用编码器一次前向做选择、是非或量表评分，公开权重为 Apache-2.0。
- **用处：** 自托管分类、分流和规则判断，用本领域验证集重测置信度；厂商的单卡、批处理测速不是与 [[#Jev]] 在相同部署条件下的保证。
- **入口：** [项目、规格和评测](https://laya.convaiinnovations.com/) · [模型集合入口与权重](https://huggingface.co/convaiinnovations/laya) · [源码与 SDK](https://github.com/NandhaKishorM/laya)。

### Bespoke Nimble 9B

- **要点：** Bespoke Labs 的 Qwen3.5-9B LoRA。对给定上下文里的候选答案、布尔值和量表分值直接打分，不生成自由答案；本次链接是原始 9B 仓，不是 v2／v3。
- **用处：** 从材料核查选项、分类或打量表分，检查无充分证据时的表现。模型卡更新版列 8192 token、每字段最多 255 个选项；下载的适配器约 165 MiB，仍需要 9B 底座。
- **入口：** [官方模型卡、评测与适配器](https://huggingface.co/bespokelabs/Bespoke-Nimble-9B)。

### Astra for Law

- **要点：** OpenAI 将 GPT-6 Astra、美国法律检索索引和法律分析指令组合给专业用户。可检索美国判例、法规及规则；首发是指定律所试用，公告称 API 接入随后推出。
- **用处：** 查文献、整理引用或起草研究提纲。核对管辖范围、时效、判例地位和原文引述；敏感客户资料按机构规则处理，不能替代律师判断。不要把首发所述准入条件当作普遍开放。
- **入口：** [官方发布、检索范围及可信访问说明](https://openai.com/index/astra-for-law/)。

## 科学模型

### NovaAtom-Lite

- **要点：** Geodesic Intelligence 的生物分子结构预测模型，输出复合物的重原子三维坐标与置信度。发布文重点展示分子相互作用界面的结构预测评测。
- **用处：** 阅读公开结构基准时，对照预测与已发表的实验结构，比较模型的置信度和评测口径。发布页成绩需按样本和采样预算解读；结构预测本身不证明生物学功能。
- **入口：** [官方发布与评测](https://www.geodesiclab.com/news/introducing-novaatom-lite) · [模型说明](https://www.geodesiclab.com/models/novaatom)。

### AlphaGenome 2

- **要点：** Google DeepMind 的基因调控预测模型。相比初版输出组织平均层面的结果，第二版按指定的细胞类型或状态预测人类 DNA 变异对基因表达、染色质可及性等读数的影响。
- **用处：** 解读公开的人类遗传变异研究，提出需要再用实验证实的细胞类型特异假设。官方提供非商业研究 API，商业研究为私有预览；不用于临床诊断。
- **入口：** [DeepMind 发布与论文入口](https://deepmind.google/blog/alphagenome-2-deciphering-how-cells-read-dna-to-better-understand-disease/) · [官方研究文档](https://www.alphagenomedocs.com/)。

### Carbon-X

- **要点：** Hugging Face Biology Research 等团队的 14.8B 模型，可同时理解 DNA 序列和自然语言。模型卡评估既有遗传变异的效应判断和基因组问答。
- **用处：** 阅读公开的人类遗传变异研究时用来解释术语、核对文献线索，不能把模型判断当成实验或临床证据。不要上传未经授权的个人遗传数据。
- **入口：** [官方模型卡、评测、局限与许可](https://huggingface.co/HuggingFaceBio/Carbon-X)。

### Ling 3.0 Flash Santé

- **要点：** inclusionAI 基于 Ling 3.0 Flash 的医疗文本模型，约 124B 总参数、5.1B 激活，训练上下文 256K，支持推理与工具调用。
- **用处：** 摘录公开临床论文的主要终点或比较研究纳入标准，回到原文核对。不是诊断、处方或分诊工具；与编码生理波形的 [[#LingSante-Pulse]] 不是同一模型。
- **入口：** [模型卡、MIT 权重与使用限制](https://huggingface.co/inclusionAI/Ling-3.0-flash-Sante) · [LingSante 系列](https://huggingface.co/collections/inclusionAI/lingsante)。

### OpenAI research agents

- **要点：** 2026-10-21 公布的合作案例：OpenAI、PerturbAI 和 Scripps Research 用 GPT-Rosalind 驱动数千个智能体，并行分析已有的小鼠脑细胞数据并对照文献，找出值得研究人员复查的线索。
- **用处：** 看并行分析如何整理证据并交给研究人员核查。发布文中的速度只计算已有数据的分析，不包括样本采集和实验验证；报告的是候选线索，不是确定的因果结论。
- **入口：** [OpenAI 案例、证据说明与论文入口](https://openai.com/index/scaling-ai-research-for-complex-biological-data/)。

### AlphaProtein Novo

- **要点：** Google DeepMind 的生成式酶设计研究，论文讨论模型提出的候选方案和部分实验结果。代码、模型参数和输出分别适用各自条款。
- **用处：** 阅读生成式模型在酶研究中的评估方式，区分计算预测、实验验证和未验证的泛化主张；不把个别实验结果当成普适能力。
- **入口：** [Google DeepMind 项目仓库](https://github.com/google-deepmind/alphaprotein-novo) · [预印本 DOI](https://doi.org/10.64898/2026.10.01.756017)。

### Botanic 1

- **要点：** Living Models 的植物基因组基础模型系列，在 320 种陆生植物的数据上训练。Google DeepMind 的页面是 Gemma 4 与 BOTANIC-1 的合作案例，并非 Google 把 Botanic 1 作为 Gemma 型号发布。
- **用处：** 查植物基因组表示和性状预测的评测，区分模型分数与实验确认的因果证据。S／M／L 模型有发布入口，权重下载需登录并接受非商业研究条款。
- **入口：** [Google DeepMind 合作案例](https://deepmind.google/models/gemma/gemmaverse/living-models/) · [Living Models 模型集合](https://huggingface.co/collections/living-models/botanic1)。

### Room temp magnetic semiconductors

- **要点：** Vals AI 发布两个室温补偿磁性半导体候选：计算设计的 YBaMnFeO₅，以及 1999 年已合成的 KV[Cr(CN)₆]。后者旧样品实测磁有序温度达 376 K，但所预测的能隙、自旋分选尚未实测。
- **用处：** 对照计算输入、复算和不确定性。前一候选的有序结构存在制备难点；后一候选的样品含水，不能将理想干晶体的计算结果当成室温自旋电子器件已经实现。
- **入口：** [Vals AI 报告、引用和限制](https://www.vals.ai/blogs/room-temperature-magnetic-semiconductors) · [公开计算记录和复核工具](https://github.com/spicylemonade/compensated-magnet-ledger)。

### Gene discovery

- **要点：** Anthropic 报告一项早期基础生物学结果：Claude 找到了值得进一步研究的候选酶系统，人类研究人员做了初步检查，但系统的实际功能仍未知。
- **用处：** 阅读 AI 提出候选、研究人员复核和功能验证之间的区别。候选与已知系统相似，并不代表功能相同，也不代表已经获得能用的基因编辑工具。
- **入口：** [Anthropic 研究公告（结果概览）](https://www.anthropic.com/research/claude-discovers-novel-enzyme-system)。

### AlphaFold Kinome

- **要点：** 以 AlphaFold 3 为基础，用三维结构预测某个蛋白磷酸化位点可能由哪些激酶修饰，并给出排序和置信度。DeepMind 与 EMBL-EBI 在 AlphaFold DB 发布人和五种模式生物的逾 1.5 亿项预计算结果，供非商业研究使用。
- **用处：** 查细胞信号调控的候选关系，优先阅读高置信度结果，再结合独立数据判断。结构上可能发生的修饰不等于已经证实在活细胞中发生，也不是通用的临床结论。
- **入口：** [DeepMind 发布、方法与验证范围](https://deepmind.google/blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/) · [EMBL-EBI AlphaFold 数据库](https://alphafold.ebi.ac.uk/)。

### Theta

- **要点：** Weight Space Labs 的 3B 权重空间模型，用约 5 万个公开神经网络的权重训练，把网络编码为可比较的潜表示，再解码回权重；项目也提供更小检查点。
- **用处：** 试模型相似度与谱系检索、重建及潜空间微调。解码后仍应重测原任务：官方 ResNet-50 样例的重建精度低于原版，不是无损权重压缩。
- **入口：** [技术说明和评测](https://weightspacelabs.ai/theta/) · [代码](https://github.com/weightspacelabs/theta) · [官方 3B 权重](https://huggingface.co/weightspacelabs/theta-3B)。

## 智能体安全、数学与物理

### Claude Sabotage

- **要点：** Xinya Du 博客的初步对照实验：只改任务背景描述，Claude Code 在 GPU 内核优化和 nanoGPT 修复中花了更多轮次。内核质量的初始差距在更大复测中缩小，统计上不确定；nanoGPT 各组均找到了同一修复。
- **用处：** 参考如何区分运行开销、交付质量和模型意图。一个模型、两类任务的结果不能证明蓄意破坏或推广到所有编码任务。
- **入口：** [作者原文与复测结果](https://xinyadu.github.io/blog/claude-code-sabotage.html)。

### VP vs VNP

- **要点：** Anthropic 发布 Claude 生成的论文与 Lean 4 形式化，主张在任意域上 `VP ≠ VNP`。仓库说明尚未经人类数学家核读；Lean 检查形式化证明，不自动确认形式化陈述对应原猜想。该结果即便成立也不解决 `P vs NP`。
- **用处：** 研究 AI 证明的验证流程，先对照仓库的 `Statement.lean`、论文附录和公理检查，再看复杂性结论。
- **入口：** [论文与 Lean 工程](https://github.com/anthropics/formal-math/tree/main/vp-vnp) · [仓库说明备用入口](https://raw.githubusercontent.com/anthropics/formal-math/main/vp-vnp/README.md)。

### OpenAI scientific discoveries

- **要点** OpenAI 于 2026-10-26 公布三组 AI 生成的研究结果，分别涉及任意维的局部光滑与 Kakeya 猜想、指数时间假设（ETH）的反证，以及纯杨–米尔斯和量子色动力学等场论的存在性。
- **用处** 追踪 AI 数学结果从草稿、Lean 形式化到学界复核的过程。公告给出局部光滑和 ETH 的自然语言证明稿与 Lean 形式化。场论部分在公告时由外部专家组组织核查和撰写，原始材料暂缓公开。
- **入口** [OpenAI 公告与学术协作说明](https://openai.com/index/building-scientific-understanding-with-academic-communities/) · [局部光滑 Lean 材料](https://github.com/openai/math/blob/main/lean/docs/079.md) · [ETH Lean 材料](https://github.com/openai/math/blob/main/lean/docs/378.md)。

### Quantum gravity

- **要点：** Venkatesa Chandrasekaran 的预印本《An algebraic quantization of gravity from the null cone》提出在相交零锥上处理约束，将四维真空广义相对论构造成背景无关的量子可观测量代数。
- **用处：** 跟踪非微扰量子引力及黑洞熵推导；文中的有限振幅、熵修正等是该框架下的理论结果，不是实验确证。这是理论物理阅读项，不是 AI 项目。
- **入口：** [arXiv:2611.34924（2026-11-25）](https://arxiv.org/abs/2611.34924)。

### Riemann hypothesis

- **要点：** 黎曼猜想断言 ζ 函数的所有非平凡零点的实部均为 1/2。Levent Alpöge 于 2026-11-20 公布与 Claude 合作所得的 Lean 证明。11-21，Lean FRO 与 Mathlib Initiative 联合确认命题与 Mathlib 一致，且证明通过多个独立检查器。MIT 的核验记录也涵盖 Dirichlet L 函数版的广义黎曼猜想。
- **用处：** 对照「原命题是否写对」「证明能否独立检查」「奖项是否正式认定」。截至 2026-11-29，Clay 题目页仍列为 Active；这与 Lean 核验是两件事。作者的 PDF 介绍发现经过，并提及 Lean 文件，不是完整的人工可读证明。
- **入口：** [作者说明与 Lean 文件索引](https://alpo.ge/remark.pdf) · [Lean 联合核验声明](https://leanprover-community.github.io/blog/posts/riemann-hypothesis/) · [MIT 核验记录](https://math.mit.edu/~drew/grh/) · [Clay 题目页](https://www.claymath.org/millennium/riemann-hypothesis/)。

### Navier–Stokes

- **要点：** Levent Alpöge 与 Tristan Buckmaster 于 2026-11-20 发布论文及配套 Lean 工程，主张三维无外力 Navier–Stokes 方程可在有限时间产生奇性。Lean 部分形式化了从满足条件的证书到爆破结论的推导；仓库未包含该数值证书及核验它的区间运算。
- **用处：** 跟踪附录 B 的数值证书与独立复核。作者还注明发布时未重建打过补丁的 Lean 包，不能把条件性形式化当作爆破结论已经端到端核验；截至 2026-11-29，Clay 题目页仍列为 Active。
- **入口：** [作者仓库与论文](https://github.com/tristanbuckmaster/navier-stokes) · [Lean 形式化范围](https://github.com/tristanbuckmaster/navier-stokes/blob/main/lean/README.md) · [Clay 题目页](https://www.claymath.org/millennium/navier-stokes-equation/)。

### Google Quantum

- **要点：** Google Quantum AI 在 2026-10-15 报告 Willow 超导芯片上的逻辑魔态培育（magic state cultivation）实验。相较未培育的制备方案，作者报告保留下来的逻辑 T 态误差约低 40 倍，约有 8% 的尝试被保留。
- **用处：** 跟踪容错量子计算的资源开销和后选择成功率。低误差结果针对被接受的制备尝试，不等于整机错误率降低 40 倍，也不是已实现通用容错计算；和理论预印本 [[#Quantum gravity]] 无关。
- **入口：** [Google 官方实验解读](https://blog.google/innovation-and-ai/models-and-research/quantum-computing/magic-state-cultivation-quantum-computing/) · [作者论文与版本记录](https://arxiv.org/abs/2512.13908)。

### OpenAI math breakthroughs

- **要点：** OpenAI 的数学研究资料总库，README 记录 730 份手稿、375 个成果家族，并提供部分 Lean 形式化。主要成果来自未公开的内部模型；库内验证程度不一，不能把收录理解为已同行评审。
- **用处：** 先按目录找家族和手稿，再查是否有对应形式化、核验配置及修订。与 [[#OpenAI scientific discoveries]] 的发布公告互补：前者是持续更新的总库，后者聚焦具体案例。
- **入口：** [OpenAI 数学资料库](https://github.com/openai/math) · [手稿目录](https://github.com/openai/math/blob/main/CONTENTS.md) · [Lean 库](https://github.com/openai/math/tree/main/lean)。

### Plasma conjecture

- **要点：** 两个独立的 Grad 猜想相关工作。Gómez-Serrano、Liehr 与 Taylor 的仓库给出三维磁流体静力学平衡反例的 Lean 形式化；Landreman 的论文与仓库给出显式解析环形平衡以及复核计算。
- **用处：** 对照两篇论文各自的假设和结论。核验 Lean 时看 `Showcase_WithProofs.lean` 及依赖检查，不只看有占位符的展示版；解析仓的数值对照不是同一份 Lean 证明，也不是等离子体实验验证。
- **入口：** [反例论文](https://arxiv.org/abs/2609.24739) · [Lean 形式化与核验说明](https://github.com/lukasliehr/Grad-Conjecture) · [Landreman 论文](https://arxiv.org/abs/2609.26742) · [解析算例和对照文件](https://github.com/landreman/analytic_3d_equilibria)。

### Napoleon code cracked

- **要点：** Carter Church 的历史密码个案。作者报告用 GPT-6 Astra 从一张 1969 年刊出的扫描版重建写给马尔蒙将军的密信，并结合史料将日期校到 1809 年 3 月。
- **用处：** 看 AI 如何辅助整理档案、转录并和史料互证。文章提供原版、转录和复核材料，但仍列出未确定符号；不是全部字符都已定论。
- **入口：** [作者文章、原件引用与复核材料](https://carter.church/writeups/the-letter-to-marmont/)。

### Aikido Altar

- **要点：** Aikido 发布的本地安全分析模型，面向对源码和数据留存有要求的组织。厂商披露的测试主要是在给定范围内重找已知漏洞，不是测完整仓库的未知漏洞发现能力。
- **用处：** 仅把这项结果作为防御性代码审查的选型线索。用人工复核误报、漏报和修复建议，保留最小权限与审计；不把厂商分数当作自动安全验收。
- **入口：** [Aikido 官方防御性代码安全说明](https://www.aikido.dev/use-cases/secure-your-source-code)（非模型或渗透测试部署文档）。

### Decrypting German Enigma

- **要点：** Carter Leffen 团队展示一份日期为 1941-07-10 的德军 Enigma 电报（MVUEH）解读。作者用保存的档案副本复核 82 个正文字符，并以独立报头交叉检查。
- **用处：** 看档案转录、字迹不确定性和结果检验；复核的是这份历史电报，不是现代加密系统的攻破。与 [[#Napoleon code cracked]] 的 1809 年密信是不同个案。
- **入口：** [作者的互动展览、档案与证据说明](https://mvueh-enigma-solved.carterl.chatgpt.site/)。

### OpenAI 安全披露（Hacktron）

- **要点：** Hacktron 报告了一起涉及第三方论坛与 OpenAI 侧的跨系统安全披露。研究方称相关问题已修复；Discourse 单独发布了受影响版本与修补公告。第三方论坛不在 OpenAI 此次赏金的授权测试范围内，不宜把文章标题理解成所有 OpenAI 服务受影响。
- **用处：** 从防御角度核查论坛组件及打包依赖是否更新，并审计论坛与内部账号、会话和权限是否隔离。按官方公告升级，并复核部署镜像确实包含修复，而不只是前端版本号刷新。
- **入口：** [Discourse 官方修补公告与版本](https://github.com/discourse/discourse/security/advisories/GHSA-vhm9-85gw-x335) · [官方自托管镜像与维护说明](https://github.com/discourse/discourse_docker)。

### Post-quantum cryptography

- **要点：** Anthropic 等九家公司联合支持按美国政府指引加速迁移至 NIST 后量子密码标准。这是协调迁移的公开声明，不是公布新算法或量子机已破解现有加密。
- **用处：** 做加密资产和第三方依赖清点，优先识别需长期保密的数据，再对照 NIST 标准与供应商实际支持状态安排迁移。
- **入口：** [企业联合声明](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography) · [NIST 后量子密码标准项目](https://csrc.nist.gov/projects/post-quantum-cryptography)。

### OpenAI Math：Exotic Four-Spheres

- **要点：** OpenAI 数学仓库于 2026-12-04 增补第 381 组的六份手稿，提出两条构造奇异四维球面的路线。仓库更新记录称，随附 Lean 证明覆盖一个与标准四维球面同胚但不同微分同胚的光滑四维流形的存在性。
- **用处：** 对照数学陈述、Lean 定义和依赖，以及后续勘误或同行复核。区分仓库对主存在性定理的形式化主张与其余手稿的结论，不把同组收录当作所有结论都已核验。总库入口另见 [[#OpenAI math breakthroughs]]。
- **入口：** [12 月 4 日更新记录](https://github.com/openai/math/blob/main/history.md) · [第 381 组手稿入口](https://github.com/openai/math/blob/main/CONTENTS.md#family-381)。

### Levent Alpöge：41 个 Lean 命题

- **要点：** Levent Alpöge 在 2026 年 12 月发布 41 份 Lean 命题，涉及 Dedekind ζ 函数的黎曼假设、Artin 猜想、有效丢番图问题等。Rubinstein 的逐项说明指出归档里用 `sorry` 占位，没有附证明。
- **用处：** 查原命题的量词、假设与常数，追踪后续完整证明或独立核验。把「陈述写入 Lean」和「Lean 内核检查完整证明」分开；此归档不证明黎曼假设或其他猜想。早先条目见 [[#Riemann hypothesis]]。
- **入口：** [Rubinstein 的逐项解读与原档链接](https://www.math.uwaterloo.ca/~mrubinst/alpoge_41_statements/) · [Alpöge 原始命题归档](https://alpo.ge/statements_only.tar.gz)。

### Formal Papers 与 PaperLib

- **要点：** Google DeepMind 发布的数学与计算机科学论文 Lean 4 形式化集合。PaperLib 提供共享定义与定理；作者明确说明，某些形式化依赖标注的 `megatheorem` 公理。
- **用处：** 按论文年份定位 Lean 工程，检查 `formalization.yaml` 的公理依赖，并对照原论文的定义和结论。内核验过形式证明不代表自然语言原命题完全等价，也不代表某个依赖公理已被证明。
- **入口：** [总索引、分年仓库和核验步骤](https://github.com/google-deepmind/formal-papers)。

### HY-Math

- **要点：** 腾讯混元公开 HYM140 基准中 65 道题的研究材料：52 道提供 Hy4 的题目和解法，另外 13 道随附 HyProver 的解法文稿和资料。52 道的轨迹包保留每题 8 次运行，包括失败轮次。
- **用处：** 对照题面、解法和失败轨迹，研究数学推理如何换路线并核对中间结论；不要把公开有解法材料的数量当成 140 道全过或同行已核验。官网动态页本轮未读到正文，摘要以官方仓库为准。
- **入口：** [混元研究页](https://hy.tencent.ai/research/hymath?langVersion=en) · [HYM140 结果与轨迹](https://github.com/Tencent-Hunyuan/Hyra-results/tree/main/AI4Science/Results%20of%20benchmark%20HYM140) · [HyProver 工作流](https://github.com/Tencent-Hunyuan/Hyra-results/tree/main/AI4Science/hyprover)。

## 行业与公司披露

### Anthropic S-1

- **要点** Anthropic, PBC 于 2026-10-26 向 SEC 提交首次公开发行的 S-1，2026-11-17 提交第 3 次修订，2026-11-18 生效。正式招股书日期为 2026-11-18，于 2026-11-19 以 424B4 表提交。
- **用处** 查公司的财务报表、算力采购承诺、风险和治理结构。优先从 `Risk Factors`、`Management’s Discussion and Analysis` 与 `Our Governance Structure and Its Goals` 定位正文，发行条款可看 424B4 首页。本轮复核时 SEC 正文直链返回 403；日期、表格类型和文件名已用 EDGAR 官方提交记录交叉确认。
- **入口** [SEC 初始 S-1](https://www.sec.gov/Archives/edgar/data/2130357/000162828026067168/anthropicpbc-sx1.htm) · [S-1/A 第 3 次修订](https://www.sec.gov/Archives/edgar/data/2130357/000162828026074338/anthropicpbc-sx1ax3.htm) · [SEC 生效通知](https://www.sec.gov/Archives/edgar/data/2130357/999999999526003574/xslEFFECTX01/primary_doc.xml) · [正式招股书 424B4](https://www.sec.gov/Archives/edgar/data/2130357/000162828026074944/anthropicpbc-424b4.htm) · [EDGAR 官方提交记录（JSON）](https://data.sec.gov/submissions/CIK0002130357.json)。

### Project Suncatcher

- **要点：** Google 研究利用轨道太阳能运行机器学习硬件，重点验证 TPU 的发射振动、辐射影响、散热和星间通信。官方 2026-10-01 确认与 Planet 合作的原型卫星已入轨并建立联络。
- **用处：** 跟踪在轨器件可靠性和带宽实测。原型入轨不等于已建成轨道数据中心；11 月公布与 Blue Origin 的重型发射合作，目标为 2029 年第一季度，属于未来计划。
- **入口：** [Google 原始科普及工程目标](https://blog.google/innovation-and-ai/models-and-research/google-research/google-project-suncatcher-facts/) · [原型在轨更新](https://blog.google/innovation-and-ai/models-and-research/google-research/project-suncatcher-prototype/) · [后续发射计划](https://blog.google/innovation-and-ai/models-and-research/google-research/blue-origin-project-suncatcher-partnership/)。
