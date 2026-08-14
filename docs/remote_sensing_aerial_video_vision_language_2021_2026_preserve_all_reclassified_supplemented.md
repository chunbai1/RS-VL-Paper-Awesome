# Remote Sensing and Aerial Video Vision–Language Papers, 2021–Present

> Reclassified, preservation-checked, and supplemented on 2026-07-31.
>
> **Preservation rule:** all **23** records in the original main list and all **6** records in the original boundary/neighboring section are retained. Uncertain or boundary records are listed rather than deleted.
>
> **Supplement rule:** an item is marked as supplemented only when its normalized full title does not occur among the original **29** records.
>
> **GitHub audit:** the repository `ZhanYang-nwpu/Awesome-Multimodal-Large-Language-Models-for-UAV-Vision-Language-Perception` was checked title by title. Relevant video omissions were added to the main categories; single-image, pure control/action, and survey entries are documented in the audit appendix rather than being mixed into the strict video corpus.

## Statistics

- Original main-list records retained: **23**
- Original boundary/neighboring records retained: **6**
- Genuinely supplemented video records: **6**
- Total full-format literature records: **35**

## Task Definitions

1. **航拍视频分类、动作识别与异常检测**：使用类别文本、语言提示、CLIP/VLM 表征或 MLLM 语义知识完成视频级类别、动作或异常判别。
2. **航拍视频字幕与语言生成**：输入 UAV、航拍或卫星视频并生成事件描述或视频字幕。
3. **视频问答、语义理解与幻觉诊断**：针对视频回答自然语言问题，或评估与诊断视频模型的时空理解错误。
4. **文本—视频检索**：根据文本检索航拍视频或在视频与语言之间进行双向匹配。
5. **语言引导时空定位与视频 Grounding**：根据语言输出目标框、时空管道或连续帧定位结果。
6. **语言引导跟踪、指代多目标跟踪与视频 ReID**：使用自然语言、视觉—语言语义或文本属性进行目标跟踪、指代跟踪或跨平台视频身份匹配。
7. **语言条件视频分割与开放词汇视频实例分割**：输出时序一致的像素掩码和实例身份。
8. **统一视频 MLLM、多任务模型、综合基准与智能体**：在共享模型或基准中联合评估两项及以上视频语言任务。
9. **边界、邻近与待核验工作**：原文件已经列出但不完全满足严格视频语言范围的工作，全部保留。


## 1. 航拍视频分类、动作识别与异常检测

**1. SCP: Soft Conditional Prompt Learning for Aerial Video Action Recognition,** ***IROS 2024***
- Paper: https://arxiv.org/abs/2305.12437
- Code: -
```bibtex
@inproceedings{wang2024scp,
  title={SCP: Soft Conditional Prompt Learning for Aerial Video Action Recognition},
  author={Wang, Xijun and Xian, Ruiqi and Guan, Tianrui and Liu, Fuxiao and Manocha, Dinesh},
  booktitle={2024 IEEE/RSJ International Conference on Intelligent Robots and Systems},
  pages={10967--10974},
  year={2024}
}
```

**2. Improving Vision-Language Models with Attention Mechanisms for Aerial Video Classification,** ***IEEE GRSL 2025***
- Paper: https://doi.org/10.1109/LGRS.2025.3532987
- Code: -
```bibtex
@article{improvingvisionlanguagemodels2025,
  title={Improving Vision-Language Models with Attention Mechanisms for Aerial Video Classification},
  journal={IEEE GRSL},
  year={2025},
  url={https://doi.org/10.1109/LGRS.2025.3532987},
  note={Zero-shot and supervised aerial-video classification | Verified | CLIP-AVC combines CLIP visual-textual representations, temporal attention, 3-D features, and context-enriched cross-modal refinement for aerial-video recognition.},
  annotation={Author metadata was not supplied in the source list; verify before final citation}
}
```

**3. Aerial Video Action Recognition with Pretrained Vision-Language Model,** ***ICASSP 2026***
- Paper: https://doi.org/10.1109/ICASSP55912.2026.11462828
- Code: -
```bibtex
@inproceedings{zhang2026aerial,
  title={Aerial Video Action Recognition with Pretrained Vision-Language Model},
  author={Zhang, Yungeng and Chang, Yuan and Cao, Zijian and Shi, Xiaohou and Song, Yaqi and Wang, Feng and Yang, Mingchuan},
  booktitle={ICASSP 2026},
  year={2026},
  doi={10.1109/ICASSP55912.2026.11462828}
}
```

**4. MVPC-CLIP: Multi-Granularity Visual Prompt Co-Operative for Aerial Video Recognition,** ***IEEE Transactions on Multimedia 2026***
- Paper: https://doi.org/10.1109/TMM.2026.3668495
- Code: https://github.com/ZhanYang-nwpu/MVPC-CLIP
```bibtex
@article{mvpcclipmultigranularity2026,
  title={MVPC-CLIP: Multi-Granularity Visual Prompt Co-Operative for Aerial Video Recognition},
  journal={IEEE Transactions on Multimedia},
  year={2026},
  url={https://doi.org/10.1109/TMM.2026.3668495},
  note={Zero-shot, few-shot, and supervised aerial-video recognition | Verified | Adapts CLIP through multi-granularity visual prompting and cooperative video-text information flow for ERA, MOD20, and Drone-Action.},
  annotation={Author metadata was not supplied in the source list; verify before final citation}
}
```

**5. Perception Encoders: Strong Zero-Shot Learners for Aerial Video Classification,** ***International Journal of Remote Sensing 2026***
- Paper: https://doi.org/10.1080/01431161.2026.2639145
- Code: -
```bibtex
@article{perceptionencodersstrongzero2026,
  title={Perception Encoders: Strong Zero-Shot Learners for Aerial Video Classification},
  journal={International Journal of Remote Sensing},
  year={2026},
  url={https://doi.org/10.1080/01431161.2026.2639145},
  note={Zero-shot aerial-video classification | Verified | Evaluates perception encoders as strong zero-shot learners for aerial-event and action recognition without conventional category-specific training.},
  annotation={Author metadata was not supplied in the source list; verify before final citation}
}
```

**6. Towards Semantic-Aware Aerial Video Anomaly Detection by Exploiting Multimodal Large Language Model,** ***TCSVT 2026***
- Paper: https://doi.org/10.1109/TCSVT.2026.3686230
- Code: -
```bibtex
@article{li2026semaero,
  title={Towards Semantic-Aware Aerial Video Anomaly Detection by Exploiting Multimodal Large Language Model},
  author={Li, Ruoheng and Liu, Xuhui and Hu, Yutao and Zhu, Xi and Cao, Xianbin},
  journal={IEEE Transactions on Circuits and Systems for Video Technology},
  year={2026},
  doi={10.1109/TCSVT.2026.3686230}
}
```

## 2. 航拍视频字幕与语言生成

**1. CapERA: Captioning Events in Aerial Videos,** ***Remote Sensing 2023***
- Paper: https://doi.org/10.3390/rs15082139
- Code: https://github.com/yakoubbazi/CapEra
```bibtex
@article{caperacaptioningeventsaerial2023,
  title={CapERA: Captioning Events in Aerial Videos},
  journal={Remote Sensing},
  year={2023},
  url={https://doi.org/10.3390/rs15082139},
  note={Aerial video captioning and dataset | Verified | Introduces CapERA by extending the ERA aerial-event dataset to 2,864 UAV videos with human-written event descriptions covering actions, objects, locations, counts, and temporal cues.},
  annotation={Author metadata was not supplied in the source list; verify before final citation}
}
```

**2. Learning to Enhance Aerial Video Captioning with Visual Question Answering,** ***International Journal of Remote Sensing 2024***
- Paper: https://doi.org/10.1080/01431161.2024.2388875
- Code: -
```bibtex
@article{learningenhanceaerialvideo2024,
  title={Learning to Enhance Aerial Video Captioning with Visual Question Answering},
  journal={International Journal of Remote Sensing},
  year={2024},
  url={https://doi.org/10.1080/01431161.2024.2388875},
  note={Aerial video captioning with auxiliary VQA | Verified | Uses visual dialogue and VQA as auxiliary supervision to strengthen temporal event understanding and improve aerial-video captions.},
  annotation={Author metadata was not supplied in the source list; verify before final citation}
}
```

**3. Federated Aerial Video Captioning with Effective Temporal Adaptation,** ***IEEE GRSL 2026***
- Paper: https://doi.org/10.1109/LGRS.2025.3636165
- Code: -
```bibtex
@article{federatedaerialvideocaptioning2026,
  title={Federated Aerial Video Captioning with Effective Temporal Adaptation},
  journal={IEEE GRSL},
  year={2026},
  url={https://doi.org/10.1109/LGRS.2025.3636165},
  note={Federated aerial-video captioning | Verified | Combines an image-language encoder, local/global temporal adaptation, and federated learning for privacy-preserving aerial-video caption generation.},
  annotation={Author metadata was not supplied in the source list; verify before final citation}
}
```

## 3. 航拍或卫星视频问答、语义理解与幻觉诊断

**1. DroneGPT: Zero-Shot Video Question Answering for Drones,** ***ACM CVDL 2024***
- Paper: https://doi.org/10.1145/3653804.3654608
- Code: -
```bibtex
@inproceedings{dronegptzeroshotvideo2024,
  title={DroneGPT: Zero-Shot Video Question Answering for Drones},
  booktitle={ACM CVDL},
  year={2024},
  url={https://doi.org/10.1145/3653804.3654608},
  note={Drone video question answering | Verified | Builds a modular zero-shot system that analyzes drone videos and answers natural-language questions without task-specific video-QA training.},
  annotation={Author metadata was not supplied in the source list; verify before final citation}
}
```

**2. Discriminative Representation Learning for Remote Sensing Visual Question Answering,** ***ACM TOMM 2026***
- Paper: https://doi.org/10.1145/3777473
- Code: -
```bibtex
@inproceedings{discriminativerepresentationlearning2026,
  title={Discriminative Representation Learning for Remote Sensing Visual Question Answering},
  booktitle={ACM TOMM},
  year={2026},
  url={https://doi.org/10.1145/3777473},
  note={Satellite-video question answering | Verified | Introduces RSVideoQA, containing 118 satellite videos and 889 question-answer pairs, and learns domain-informed discriminative visual and textual representations.},
  annotation={Author metadata was not supplied in the source list; verify before final citation}
}
```

**3. Dr.V: A Hierarchical Perception-Temporal-Cognition Framework to Diagnose Video Hallucination by Fine-Grained Spatial-Temporal Grounding,** ***ICLR 2026***
- Paper: https://arxiv.org/abs/2509.11866
- Code: https://github.com/Eurekaleo/Dr.V
```bibtex
@article{drvhierarchicalperception2026,
  title={Dr.V: A Hierarchical Perception-Temporal-Cognition Framework to Diagnose Video Hallucination by Fine-Grained Spatial-Temporal Grounding},
  journal={ICLR},
  year={2026},
  url={https://arxiv.org/abs/2509.11866},
  note={Satellite-video QA, grounding, and hallucination diagnosis | Verified | Dr.V-Bench contains 10,000 instances from 4,974 satellite videos. Dr.V-Agent diagnoses video-model hallucinations through perceptual, temporal, grounding, and cognitive reasoning.},
  annotation={Author metadata was not supplied in the source list; verify before final citation}
}
```

## 4. 文本—视频检索

**1. Text-to-Event Retrieval in Aerial Videos,** ***IEEE GRSL 2023***
- Paper: https://ieeexplore.ieee.org/document/10309204/
- Code: -
```bibtex
@article{texteventretrievalaerial2023,
  title={Text-to-Event Retrieval in Aerial Videos},
  journal={IEEE GRSL},
  year={2023},
  url={https://ieeexplore.ieee.org/document/10309204/},
  note={Text-to-aerial-video event retrieval | Verified | An early dedicated text-to-video retrieval method for querying aerial-video repositories with natural-language event descriptions.},
  annotation={Author metadata was not supplied in the source list; verify before final citation}
}
```

**2. TCMA: Text-Conditioned Multi-Granularity Alignment for Drone Cross-Modal Text-Video Retrieval,** ***arXiv 2025***
- Paper: https://arxiv.org/abs/2510.10180
- Code: -
```bibtex
@article{tcmatextconditionedmulti2025,
  title={TCMA: Text-Conditioned Multi-Granularity Alignment for Drone Cross-Modal Text-Video Retrieval},
  journal={arXiv},
  year={2025},
  url={https://arxiv.org/abs/2510.10180},
  note={Bidirectional drone video-text retrieval | Stable preprint | Introduces DVTMD with 2,864 videos and 14,320 fine-grained captions, and aligns video-sentence, sentence-frame, and word-patch representations.},
  annotation={Author metadata was not supplied in the source list; verify before final citation}
}
```

**3. MSAM: Multi-Semantic Adaptive Mining for Cross-Modal Drone Video-Text Retrieval,** ***IEEE TCSVT 2026***
- Paper: https://doi.org/10.1109/TCSVT.2026.3701979
- Code: -
```bibtex
@article{msammultisemanticadaptive2026,
  title={MSAM: Multi-Semantic Adaptive Mining for Cross-Modal Drone Video-Text Retrieval},
  journal={IEEE TCSVT},
  year={2026},
  url={https://doi.org/10.1109/TCSVT.2026.3701979},
  note={Drone video-text retrieval | Verified | Models dynamic frame changes, target-region semantics, and fine-grained word-frame interactions for cross-modal retrieval.},
  annotation={Author metadata was not supplied in the source list; verify before final citation}
}
```

## 5. 语言引导时空定位与视频 Grounding（Box/Tube）

**1. Click&Describe: Multimodal Aerial Grounding and Tracking,** ***WACV 2025***
- Paper: https://openaccess.thecvf.com/content/WACV2025/html/Kukal_ClickDescribe_Multimodal_Grounding_and_Tracking_for_Aerial_Objects_WACV_2025_paper.html
- Code: https://github.com/RupanjaliKukal/Click-Describe-Multimodal-Grounding-and-Tracking-for-Aerial-Objects
```bibtex
@inproceedings{kukal2025clickdescribe,
  title={Click\&Describe: Multimodal Aerial Grounding and Tracking},
  author={Kukal, Rupanjali and others},
  booktitle={Proceedings of the IEEE/CVF Winter Conference on Applications of Computer Vision},
  year={2025}
}
```

**2. Where Does It Exist from the Low-Altitude: Spatial Aerial Video Grounding,** ***NeurIPS 2025***
- Paper: https://proceedings.neurips.cc/paper_files/paper/2025/hash/76c5401551bbe8337dc38a2bd5eb394e-Abstract-Conference.html
- Code: https://github.com/ZhanYang-nwpu/SAVG
```bibtex
@inproceedings{wheredoesitexist2025,
  title={Where Does It Exist from the Low-Altitude: Spatial Aerial Video Grounding},
  booktitle={NeurIPS},
  year={2025},
  url={https://proceedings.neurips.cc/paper_files/paper/2025/hash/76c5401551bbe8337dc38a2bd5eb394e-Abstract-Conference.html},
  note={Language-conditioned spatial tube grounding | Verified | Defines Spatial Aerial Video Grounding, releases UAV-SVG with more than two million frames and 216 target categories, and proposes SAVG-DETR.},
  annotation={Author metadata was not supplied in the source list; verify before final citation}
}
```

**3. HTTrack: Learning to Perceive Targets via Historical Trajectories in Satellite Video Tracking,** ***AAAI 2026***
- Paper:
- Code:
```bibtex
@inproceedings{wang2026httrack,
  title={HTTrack: Learning to Perceive Targets via Historical Trajectories in Satellite Video Tracking},
  author={Wang, Jiahao and Liu, Fang and Jiao, Licheng and Wang, Hao and Li, Shuo and Wang, Xinyi and Li, Lingling and Chen, Puhua and Liu, Xu},
  booktitle={Proceedings of the AAAI Conference on Artificial Intelligence},
  volume={40},
  number={12},
  pages={9856--9866},
  year={2026}
}
```


## 6. 语言引导跟踪、指代多目标跟踪与视频 ReID

**1. A Benchmark for UAV-View Natural Language-Guided Tracking,** ***Electronics 2024***
- Paper: https://doi.org/10.3390/electronics13091706
- Code: https://github.com/Lich-King000/UAVNLT
```bibtex
@article{benchmarkuavviewnatural2024,
  title={A Benchmark for UAV-View Natural Language-Guided Tracking},
  journal={Electronics},
  year={2024},
  url={https://doi.org/10.3390/electronics13091706},
  note={Natural-language-guided single-object tracking | Verified | Introduces UAVNLT with UAV videos from four cities, target trajectories, bounding boxes, and descriptions of category, color, location, and motion.},
  annotation={Author metadata was not supplied in the source list; verify before final citation}
}
```

**2. Cross-Platform Video Person ReID: A New Benchmark Dataset and Adaptation Approach,** ***ECCV 2024***
- Paper: https://arxiv.org/abs/2408.07500
- Code: https://github.com/shizhouzhang01/G2A-VReID
```bibtex
@inproceedings{zhang2024crossplatform,
  title={Cross-Platform Video Person ReID: A New Benchmark Dataset and Adaptation Approach},
  author={Zhang, Shizhou and Luo, Wenlong and Cheng, De and Yang, Qingchun and Ran, Lingyan and Xing, Yinghui and Zhang, Yanning},
  booktitle={European Conference on Computer Vision},
  pages={270--287},
  year={2024}
}
```

**3. Text-Guided Multi-Class Multi-Object Tracking for Fine-Grained Maritime Rescue,** ***Remote Sensing 2024***
- Paper: https://doi.org/10.3390/rs16193684
- Code: -
```bibtex
@article{textguidedmulticlass2024,
  title={Text-Guided Multi-Class Multi-Object Tracking for Fine-Grained Maritime Rescue},
  journal={Remote Sensing},
  year={2024},
  url={https://doi.org/10.3390/rs16193684},
  note={Text-guided multi-class multi-object tracking | Verified | Aligns textual class and attribute information with drone-video features to track fine-grained survivor and maritime-object categories.},
  annotation={Author metadata was not supplied in the source list; verify before final citation}
}
```

**4. Referring Multi-Object Tracking in Satellite Videos: A New Benchmark and Baseline,** ***ACM Multimedia 2025***
- Paper: https://doi.org/10.1145/3746027.3758254
- Code: https://github.com/Zhang-Peirong/RefSat
```bibtex
@inproceedings{referringmultiobjecttracking2025,
  title={Referring Multi-Object Tracking in Satellite Videos: A New Benchmark and Baseline},
  booktitle={ACM Multimedia},
  year={2025},
  url={https://doi.org/10.1145/3746027.3758254},
  note={Language-referred satellite-video multi-object tracking | Verified | Introduces RMOT-SV/RefSat and tracks one or multiple satellite-video objects selected by natural-language expressions.},
  annotation={Author metadata was not supplied in the source list; verify before final citation}
}
```

**5. AerialMind: Towards Referring Multi-Object Tracking in UAV Scenarios,** ***AAAI 2026***
- Paper: https://doi.org/10.1609/aaai.v40i4.37270
- Code: https://github.com/shawnliang420/AerialMind
```bibtex
@inproceedings{chen2026aerialmind,
  title={AerialMind: Towards Referring Multi-Object Tracking in UAV Scenarios},
  author={Chen, Chenglizhao and Liang, Shaofeng and Guan, Runwei and Sun, Xiaolou and Zhao, Haocheng and Jiang, Haiyun and Huang, Tao and Ding, Henghui and Han, Qing-Long},
  booktitle={Proceedings of the AAAI Conference on Artificial Intelligence},
  volume={40},
  number={4},
  pages={2805--2813},
  year={2026},
  doi={10.1609/aaai.v40i4.37270}
}
```

**6. ATA: A Benchmark for Vision-Language Tracking in Air-to-Air Counter-UAV of Tiny Drones,** ***Drones 2026***
- Paper: https://doi.org/10.3390/drones10060429
- Code: https://github.com/kkbushi/ATA
```bibtex
@article{atabenchmarkvisionlanguage2026,
  title={ATA: A Benchmark for Vision-Language Tracking in Air-to-Air Counter-UAV of Tiny Drones},
  journal={Drones},
  year={2026},
  url={https://doi.org/10.3390/drones10060429},
  note={Vision-language tracking of tiny drones | Verified | Contains 50 real-flight sequences and 38,094 frames, supporting both bounding-box-only and language-assisted tiny-drone tracking.},
  annotation={Author metadata was not supplied in the source list; verify before final citation}
}
```

## 7. 语言条件视频分割与开放词汇视频实例分割（Mask）

**1. Memory-Augmented Multimodal Large Language Models for Small Object Understanding in Streaming Aerial Videos,** ***arXiv 2026***
- Paper: https://arxiv.org/abs/2607.19857
- Code: -
```bibtex
@article{memoryaugmentedmultimodallarge2026,
  title={Memory-Augmented Multimodal Large Language Models for Small Object Understanding in Streaming Aerial Videos},
  journal={arXiv},
  year={2026},
  url={https://arxiv.org/abs/2607.19857},
  note={Online referring video object segmentation | Stable preprint | Introduces DroneEyes with 2,140 aerial videos and 176,623 language-mask pairs, and SkyAnchor for tiny-target segmentation under online streaming constraints.},
  annotation={Author metadata was not supplied in the source list; verify before final citation}
}
```

**2. Training-Free Open-Vocabulary Visual Grounding for Remote Sensing Images and Videos,** ***arXiv 2026***
- Paper: https://arxiv.org/abs/2606.16124
- Code: -
```bibtex
@article{trainingfreeopenvocabulary2026,
  title={Training-Free Open-Vocabulary Visual Grounding for Remote Sensing Images and Videos},
  journal={arXiv},
  year={2026},
  url={https://arxiv.org/abs/2606.16124},
  note={Training-free open-vocabulary video grounding | Stable preprint | Video RSVG-ZeroOV selects query-relevant key frames and propagates language-grounded masks temporally without video annotations or fine-tuning.},
  annotation={Author metadata was not supplied in the source list; verify before final citation}
}
```

**3. UAV-OVVIS: Unmanned Aerial Vehicles Also Need Open-Vocabulary Video Instance Segmentation,** ***arXiv 2026***
- Paper: https://arxiv.org/abs/2607.08075
- Code: -
```bibtex
@article{uavovvisunmannedaerial2026,
  title={UAV-OVVIS: Unmanned Aerial Vehicles Also Need Open-Vocabulary Video Instance Segmentation},
  journal={arXiv},
  year={2026},
  url={https://arxiv.org/abs/2607.08075},
  note={Open-vocabulary UAV video instance segmentation | Stable preprint | Introduces AeroTrack and AeroVIS with nine UAV categories and 8,279 instance trajectories; outputs temporally consistent masks and identities for open-vocabulary queries.},
  annotation={Author metadata was not supplied in the source list; verify before final citation}
}
```

CroBIM-V: Memory-Quality Controlled Remote Sensing Referring Video Object Segmentation
@article{jiang2026crobim,
  title={CroBIM-V: Memory-Quality Controlled Remote Sensing Referring Video Object Segmentation},
  author={Jiang, Haochen and Sun, Yuzhe and Dong, Zhe and Liu, Tianzhu and Gu, Yanfeng},
  journal={IEEE Transactions on Geoscience and Remote Sensing},
  volume={64},
  pages={1--16},
  year={2026},
  publisher={IEEE}
}

## 8. 统一视频 MLLM、多任务模型、综合基准与智能体

**1. UniRS: Unifying Multi-Temporal Remote Sensing Tasks through Vision-Language Models,** ***arXiv 2024***
- Paper: https://arxiv.org/abs/2412.20742
- Code: -
```bibtex
@article{unirsunifyingmultitemporal2024,
  title={UniRS: Unifying Multi-Temporal Remote Sensing Tasks through Vision-Language Models},
  journal={arXiv},
  year={2024},
  url={https://arxiv.org/abs/2412.20742},
  note={Unified remote sensing VLM with aerial-video classification | Boundary—retained | Retained because aerial-video classification is an explicit core task in its unified formulation, although the model also handles single-image and bi-temporal remote-sensing tasks.},
  annotation={Author metadata was not supplied in the source list; verify before final citation}
}
```

**2. Are VLMs Lost Between Sky and Space? LinkS2Bench for UAV-Satellite Dynamic Cross-View Spatial Intelligence,** ***arXiv 2026***
- Paper: https://arxiv.org/abs/2604.02020
- Code: -
```bibtex
@article{arevlmslostbetween2026,
  title={Are VLMs Lost Between Sky and Space? LinkS2Bench for UAV-Satellite Dynamic Cross-View Spatial Intelligence},
  journal={arXiv},
  year={2026},
  url={https://arxiv.org/abs/2604.02020},
  note={Dynamic UAV-satellite QA, localization, and spatial reasoning | Boundary—retained | Links 1,022 minutes of UAV footage with satellite imagery and 17,900 QA pairs across perception, localization, relation, and reasoning tasks.},
  annotation={Author metadata was not supplied in the source list; verify before final citation}
}
```

**3. SkyVLaM: Multimodal Large Language Model for UAV Video Understanding in Remote Sensing,** ***arXiv 2026***
- Paper: https://arxiv.org/abs/2607.17386
- Code: -
```bibtex
@article{skyvlammultimodallargelanguage2026,
  title={SkyVLaM: Multimodal Large Language Model for UAV Video Understanding in Remote Sensing},
  journal={arXiv},
  year={2026},
  url={https://arxiv.org/abs/2607.17386},
  note={Grounded conversation and referring video object segmentation | Stable preprint | Introduces SkyVid with 101 videos, 33,600 frames, 1.53 million masks, and grounded conversations; SkyVLaM allocates sparse and dense video tokens for query-conditioned segmentation.},
  annotation={Author metadata was not supplied in the source list; verify before final citation}
}
```
**2. LLVM-drone: A Synergistic Framework Integrating Large Language Models and Vision Models for Visual Tasks in Unmanned Aerial Vehicles,** ***Knowledge-Based Systems 2025***
- Paper: https://doi.org/10.1016/j.knosys.2025.114190
- Code: -
```bibtex
@article{hu2025llvmdrone,
  title={LLVM-drone: A Synergistic Framework Integrating Large Language Models and Vision Models for Visual Tasks in Unmanned Aerial Vehicles},
  author={Hu, Yibiao and Zhou, You and Zhu, Zhengqiang and Yang, Xi and Zhang, Han and Bian, Kun and Han, Hong},
  journal={Knowledge-Based Systems},
  volume={327},
  pages={114190},
  year={2025},
  doi={10.1016/j.knosys.2025.114190}
}
```

**5. T-STAR: A Large-Scale Benchmark for Spatio-Temporal Panoptic Scene Graph Generation in Satellite Video,** ***arXiv 2026***
- Paper: https://arxiv.org/abs/2607.21228
- Code: -
```bibtex
@article{wang2026tstar,
  title={T-STAR: A Large-Scale Benchmark for Spatio-Temporal Panoptic Scene Graph Generation in Satellite Video},
  author={Wang, Linlin and Yang, Xue and Zhou, Zhihuang and Zhong, Zhenyu and Zhang, Ruiyuan and Li, Yansheng},
  journal={arXiv preprint arXiv:2607.21228},
  year={2026}
}
```

## 核心数据集与基准

| Dataset | Primary task | Scale | Introduced or used by |
|---|---|---:|---|
| CapERA | Aerial video captioning | 2,864 UAV videos | CapERA |
| DVTMD | Drone video-text retrieval | 2,864 videos; 14,320 captions | TCMA |
| UAV-SVG | Spatial aerial video grounding | >2 million frames; 216 categories | SAVG |
| RSVideoQA | Satellite-video VQA | 118 videos; 889 QA pairs | Discriminative Representation Learning |
| Dr.V-Bench | Satellite-video QA/grounding and hallucination analysis | 4,974 videos; 10,000 instances | Dr.V |
| LinkS2Bench | Dynamic UAV-satellite cross-view reasoning | 1,022 min video; 17,900 QA pairs | LinkS2Bench |
| UAVNLT | Natural-language UAV tracking | UAV road videos from four cities | UAVNLT benchmark |
| RefSat / RMOT-SV | Referring multi-object tracking in satellite video | Satellite videos with language and trajectories | RMOT-SV |
| ATA | Air-to-air vision-language tracking | 50 videos; 38,094 frames | ATA |
| AeroVIS | Open-vocabulary UAV video instance segmentation | 9 categories; 8,279 trajectories | UAV-OVVIS |
| SkyVid | Grounded conversation and referring video segmentation | 101 videos; 33.6K frames; 1.53M masks | SkyVLaM |
| DroneEyes | Streaming tiny-target referring segmentation | 2,140 videos; 176,623 language-mask pairs | SkyAnchor |
| AerTrack-460 | Multimodal aerial grounding and tracking | 460 aerial tracking sequences | Click&Describe |
| G2A-VReID | Ground-to-aerial video person ReID | 185,907 images; 5,576 tracklets; 2,788 identities | Cross-Platform Video Person ReID |
| AerialMind | UAV referring multi-object tracking | Large-scale UAV RMOT benchmark | AerialMind |

## 更新来源

- UAV vision-language inventory: https://github.com/ZhanYang-nwpu/Awesome-Multimodal-Large-Language-Models-for-UAV-Vision-Language-Perception
- Remote-sensing multimodal inventory: https://github.com/lzw-lzw/awesome-remote-sensing-multimodal-large-language-model
- Search venues: NeurIPS, CVPR/WACV, AAAI, IROS/ICRA, ICASSP, IEEE TMM, IEEE TCSVT, IEEE GRSL, ACM Multimedia, Remote Sensing, Drones, and arXiv.