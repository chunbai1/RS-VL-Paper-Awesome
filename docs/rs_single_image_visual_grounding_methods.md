# Remote Sensing Single-image Visual Grounding / Referring Localization Methods

Scope: This list focuses on **single-image remote sensing visual grounding / referring localization** methods and benchmarks. The target output is mainly a bounding box or coordinate-based localization result. Temporal/video grounding, referring segmentation, semantic segmentation, general object detection, and general-purpose multi-task RS-VLMs are not counted in the main list. Uncertain or out-of-scope candidates are kept at the end for audit.

**1. Visual Grounding in Remote Sensing Images,** ***ACM MM 2022***
- Paper: https://doi.org/10.1145/3503161.3548316
- Code: None
- Note: The pioneering RSVG work that introduces a remote sensing visual grounding dataset and the GeoVG method for localizing referred objects in remote sensing images.
```bibtex
@inproceedings{sun2022visual,
  title={Visual Grounding in Remote Sensing Images},
  author={Sun, Yuxi and Feng, Lixin and Li, Yanhua and Huang, Zhitong and Han, Junwei},
  booktitle={Proceedings of the 30th ACM International Conference on Multimedia},
  pages={404--412},
  year={2022},
  doi={10.1145/3503161.3548316}
}
```

**2. RSVG: Exploring Data and Models for Visual Grounding on Remote Sensing Data,** ***TGRS 2023***
- Paper: https://arxiv.org/abs/2210.12634
- Code: https://github.com/ZhanYang-nwpu/RSVG-pytorch
- Note: Introduces DIOR-RSVG and systematically benchmarks visual grounding models on remote sensing data.
```bibtex
@article{zhan2023rsvg,
  title={RSVG: Exploring Data and Models for Visual Grounding on Remote Sensing Data},
  author={Zhan, Yang and Xiong, Zhitong and Yuan, Yuan},
  journal={IEEE Transactions on Geoscience and Remote Sensing},
  volume={61},
  pages={1--13},
  year={2023},
  doi={10.1109/TGRS.2023.3250471}
}
```

**3. LaLGA: Multi-Scale Language-Aware Visual Grounding on Remote Sensing Data,** ***TechRxiv 2023***
- Paper: https://doi.org/10.36227/techrxiv.23916522
- Code: None
- Note: A preprint on language-aware visual grounding for remote sensing data. It is closely related to the later OPT-RSVG / LPVA line, but is kept as an independent preprint record because the title is different.
```bibtex
@article{li2023lalga,
  title={LaLGA: Multi-Scale Language-Aware Visual Grounding on Remote Sensing Data},
  author={Li, Ke and Wang, Di and Xu, Haojie and Wang, Quan and Liu, Gang and Ni, Weiping and Gao, Xiao},
  journal={TechRxiv preprint},
  year={2023},
  doi={10.36227/techrxiv.23916522}
}
```

**4. Language Query-Based Transformer With Multiscale Cross-Modal Alignment for Visual Grounding on Remote Sensing Images,** ***TGRS 2024***
- Paper: https://doi.org/10.1109/TGRS.2024.3407598
- Code: https://github.com/LANMNG/LQVG
- Note: LQVG uses language queries and multiscale cross-modal alignment for RSVG.
```bibtex
@article{lan2024lqvg,
  title={Language Query-Based Transformer With Multiscale Cross-Modal Alignment for Visual Grounding on Remote Sensing Images},
  author={Lan, Meng and Rong, Fu and Jiao, Hongzan and Gao, Zhi and Zhang, Lefei},
  journal={IEEE Transactions on Geoscience and Remote Sensing},
  volume={62},
  pages={1--14},
  year={2024},
  doi={10.1109/TGRS.2024.3407598}
}
```

**5. Language-Guided Progressive Attention for Visual Grounding in Remote Sensing Images,** ***TGRS 2024***
- Paper: https://doi.org/10.1109/TGRS.2024.3423663
- Code: https://github.com/like413/OPT-RSVG
- Note: LPVA constructs OPT-RSVG and uses progressive attention with multilevel feature enhancement for remote sensing visual grounding.
```bibtex
@article{li2024lpva,
  title={Language-Guided Progressive Attention for Visual Grounding in Remote Sensing Images},
  author={Li, Ke and Wang, Di and Xu, Haojie and Zhong, Haodi and Wang, Cong},
  journal={IEEE Transactions on Geoscience and Remote Sensing},
  volume={62},
  pages={1--13},
  year={2024},
  doi={10.1109/TGRS.2024.3423663}
}
```

**6. Multistage Synergistic Aggregation Network for Remote Sensing Visual Grounding,** ***GRSL 2024***
- Paper: https://doi.org/10.1109/LGRS.2024.3360473
- Code: https://github.com/waynamigo/MSAM
- Note: MSAM introduces multistage synergistic aggregation and an autoregressive coordinate-generation paradigm for RSVG.
```bibtex
@article{wang2024msam,
  title={Multistage Synergistic Aggregation Network for Remote Sensing Visual Grounding},
  author={Wang, Fuyan and Wu, Chunlei and Wu, Jie and Wang, Leiquan and Li, Canwei},
  journal={IEEE Geoscience and Remote Sensing Letters},
  volume={21},
  pages={1--5},
  year={2024},
  doi={10.1109/LGRS.2024.3360473}
}
```

**7. Visual Selection and Multistage Reasoning for RSVG,** ***GRSL 2024***
- Paper: https://doi.org/10.1109/LGRS.2024.3386311
- Code: None
- Note: VSMR performs adaptive feature selection and multistage cross-modal reasoning for remote sensing visual grounding.
```bibtex
@article{ding2024vsmr,
  title={Visual Selection and Multistage Reasoning for RSVG},
  author={Ding, Yueli and Xu, Haojie and Wang, Di and Li, Ke and Tian, Yumin},
  journal={IEEE Geoscience and Remote Sensing Letters},
  volume={21},
  pages={1--5},
  year={2024},
  doi={10.1109/LGRS.2024.3386311}
}
```

**8. Attribute-Prompting Multi-Modal Object Reasoning Transformer for Remote Sensing Visual Grounding,** ***IGARSS 2024***
- Paper: https://doi.org/10.1109/IGARSS53475.2024.10642669
- Code: None
- Note: Introduces attribute-prompting and object reasoning for remote sensing visual grounding.
```bibtex
@inproceedings{qiu2024attribute,
  title={Attribute-Prompting Multi-Modal Object Reasoning Transformer for Remote Sensing Visual Grounding},
  author={Qiu, Heqian and Wang, Lanxiao and Zhang, Minjian and Zhao, Taijin and Li, Hongliang},
  booktitle={IEEE International Geoscience and Remote Sensing Symposium},
  pages={9029--9032},
  year={2024},
  doi={10.1109/IGARSS53475.2024.10642669}
}
```

**9. CrossVG: Visual Grounding in Remote Sensing with Modality-Guided Interactions,** ***IGARSS 2024***
- Paper: https://ieeexplore.ieee.org/document/10642183
- Code: None
- Note: IGARSS work on modality-guided interactions for remote sensing visual grounding.
```bibtex
@inproceedings{choudhury2024crossvg,
  title={CrossVG: Visual Grounding in Remote Sensing with Modality-Guided Interactions},
  author={Choudhury, Shabnam and Kurkure, Pratham and Talwar, Priyanka and Banerjee, Biplab},
  booktitle={IEEE International Geoscience and Remote Sensing Symposium},
  year={2024}
}
```

**10. Injecting Linguistic Into Visual Backbone: Query-Aware Multimodal Fusion Network for Remote Sensing Visual Grounding,** ***TGRS 2024***
- Paper: https://doi.org/10.1109/TGRS.2024.3450303
- Code: None
- Note: QAMFN injects textual information into the visual backbone through query-guided visual attention for early cross-modal fusion.
```bibtex
@article{li2024qamfn,
  title={Injecting Linguistic Into Visual Backbone: Query-Aware Multimodal Fusion Network for Remote Sensing Visual Grounding},
  author={Li, Chongyang and Zhang, Wenkai and Bi, Hanbo and Li, Jihao and Li, Shuoke and Yu, Haichen and Sun, Xian and Wang, Hongqi},
  journal={IEEE Transactions on Geoscience and Remote Sensing},
  volume={62},
  pages={1--14},
  year={2024},
  doi={10.1109/TGRS.2024.3450303}
}
```

**11. A Regionally Indicated Visual Grounding Network for Remote Sensing Images,** ***TGRS 2024***
- Paper: https://doi.org/10.1109/TGRS.2024.3490847
- Code: https://github.com/KevinDaldry/RINet
- Note: RINet generates regional indication maps and refines them with alignment and correction modules for RSVG.
```bibtex
@article{hang2024rinet,
  title={A Regionally Indicated Visual Grounding Network for Remote Sensing Images},
  author={Hang, Renlong and Xu, Siqi and Liu, Qingshan},
  journal={IEEE Transactions on Geoscience and Remote Sensing},
  volume={62},
  pages={1--15},
  year={2024},
  doi={10.1109/TGRS.2024.3490847}
}
```

**12. Remote Sensing Visual Grounding Through Diffusion Model,** ***ICSIDP 2024***
- Paper: https://doi.org/10.1109/ICSIDP62679.2024.10868817
- Code: None
- Note: This work introduces a diffusion-based framework for remote sensing visual grounding. It formulates grounding as a progressive denoising process and refines the predicted target box according to the language query.
```bibtex
@inproceedings{shen2024rsdvg,
  title={Remote Sensing Visual Grounding Through Diffusion Model},
  author={Shen, Ruitao and Tang, Xu},
  booktitle={2024 IEEE International Conference on Signal, Information and Data Processing (ICSIDP)},
  year={2024},
  doi={10.1109/ICSIDP62679.2024.10868817}
}
```

**13. Efficient Adaptation of Foundation Models for Visual Grounding Remote Sensing Task,** ***EGU 2024***
- Paper: [https://doi.org/10.5194/egusphere-egu24-10914](https://doi.org/10.5194/egusphere-egu24-10914)
- Code: None
- Note: This is an early EGU abstract on adapting foundation models to remote sensing visual grounding. It should not be double-counted if the later IGARSS 2025 version is included.
```bibtex
@misc{ghandour2024efficient,
  title={Efficient Adaptation of Foundation Models for Visual Grounding Remote Sensing Task},
  author={Ghandour, Ali J. and Moughnieh, Hasan and Zahweh, Mohammad Hasan and Nasrallah, Hasan and Shukor, Mustafa and Nattero, Cristiano and Campanella, Paolo},
  howpublished={EGU General Assembly 2024, EGU24-10914},
  year={2024},
  doi={10.5194/egusphere-egu24-10914}
}
```

**14. Improving Visual Grounding in Remote Sensing Images with Adaptive Modality Guidance,** ***ISPRS 2025***
- Paper: https://www.sciencedirect.com/science/article/pii/S0924271625000899
- Code: https://github.com/Shabnamchoudhury/AMVG.git
- Note: AMVG studies adaptive modality guidance for improving phrase/prompt grounding in remote sensing imagery.
```bibtex
@article{choudhury2025amvg,
  title={Improving Visual Grounding in Remote Sensing Images with Adaptive Modality Guidance},
  author={Choudhury, Shabnam and Kurkure, Pratham and Talwar, Priyanka and Banerjee, Biplab},
  journal={ISPRS Journal of Photogrammetry and Remote Sensing},
  year={2025}
}
```

**15. Visual Grounding of Remote Sensing Images with Multi-Dimensional Semantic-Guidance,** ***Pattern Recognition Letters 2025***
- Paper: https://www.sciencedirect.com/science/article/pii/S0167865525000145
- Code: None
- Note: MSVG enhances RSVG through multi-dimensional semantic guidance and visual enhancement fusion.
```bibtex
@article{ding2025msvg,
  title={Visual Grounding of Remote Sensing Images with Multi-Dimensional Semantic-Guidance},
  author={Ding, Yueli and Wang, Di and Li, Ke and others},
  journal={Pattern Recognition Letters},
  volume={189},
  pages={85--91},
  year={2025}
}
```

**16. TACMT: Text-Aware Cross-Modal Transformer for Visual Grounding on High-Resolution SAR Images,** ***ISPRS 2025***
- Paper: https://doi.org/10.1016/j.isprsjprs.2025.02.022
- Code: https://github.com/CAESAR-Radi/TACMT
- Note: Introduces SARVG and TACMT for language-guided localization in high-resolution SAR imagery.
```bibtex
@article{zhang2025tacmt,
  title={TACMT: Text-Aware Cross-Modal Transformer for Visual Grounding on High-Resolution SAR Images},
  author={Zhang, Bo and others},
  journal={ISPRS Journal of Photogrammetry and Remote Sensing},
  volume={222},
  pages={152--166},
  year={2025},
  doi={10.1016/j.isprsjprs.2025.02.022}
}
```

**17. Efficient Grounding DINO: Efficient Cross-Modality Fusion and Efficient Label Assignment for Visual Grounding in Remote Sensing,** ***TGRS 2025***
- Paper: https://doi.org/10.1109/TGRS.2025.3536015
- Code: None
- Note: Adapts Grounding DINO to RSVG with efficient cross-modality fusion and label assignment.
```bibtex
@article{hu2025efficientdino,
  title={Efficient Grounding DINO: Efficient Cross-Modality Fusion and Efficient Label Assignment for Visual Grounding in Remote Sensing},
  author={Hu, Zibo and Gao, Kun and Zhang, Xiaodian and Yang, Zhijia and Cai, Mingfeng and Zhu, Zhenyu and Li, Wei},
  journal={IEEE Transactions on Geoscience and Remote Sensing},
  volume={63},
  year={2025},
  doi={10.1109/TGRS.2025.3536015}
}
```

**18. Transferring CLIP for Visual Grounding in Remote Sensing Images,** ***Geo-spatial Information Science 2025***
- Paper: https://doi.org/10.1080/17538947.2025.2512059
- Code: None
- Note: RSCLIPVG transfers CLIP to remote sensing visual grounding through visual adaptation and cross-modal enhancement.
```bibtex
@article{liang2025rsclipvg,
  title={Transferring CLIP for Visual Grounding in Remote Sensing Images},
  author={Liang, L. and others},
  journal={Geo-spatial Information Science},
  year={2025},
  doi={10.1080/17538947.2025.2512059}
}
```

**19. Directional-Semantic-Enhanced Visual Grounding for Remote Sensing Images,** ***TGRS 2025***
- Paper: https://doi.org/10.1109/TGRS.2025.3587426
- Code: None
- Note: DSEVG explicitly models directional semantics in language expressions for remote sensing visual grounding.
```bibtex
@article{guo2025dsevg,
  title={Directional-Semantic-Enhanced Visual Grounding for Remote Sensing Images},
  author={Guo, Hu and Sun, Bin and Li, Shutao and Lei, Chenglong and others},
  journal={IEEE Transactions on Geoscience and Remote Sensing},
  volume={63},
  pages={1--14},
  year={2025},
  doi={10.1109/TGRS.2025.3587426}
}
```

**20. Global Vision-Language Feature Interaction Enhanced by Object-Context Association for Remote Sensing Visual Grounding,** ***TGRS 2025***
- Paper: https://doi.org/10.1109/TGRS.2025.3605208
- Code: None
- Note: Uses object-context association to enhance global vision-language feature interaction for RSVG.
```bibtex
@article{xie2025objectcontext,
  title={Global Vision-Language Feature Interaction Enhanced by Object-Context Association for Remote Sensing Visual Grounding},
  author={Xie, Jun and Zhang, Bing and Chen, Zhengchao and Yang, Xuan and Bai, Yongqing and Wu, Zhaoming and Xu, Yue},
  journal={IEEE Transactions on Geoscience and Remote Sensing},
  volume={63},
  year={2025},
  doi={10.1109/TGRS.2025.3605208}
}
```

**21. Language-Guided Hybrid Representation Learning for Visual Grounding on Remote Sensing Images,** ***IJCAI 2025***
- Paper: https://www.ijcai.org/proceedings/2025/174
- Code: None
- Note: LGFormer introduces hybrid visual-textual queries and multiscale cross-modal feature enhancement for RSVG.
```bibtex
@inproceedings{liu2025lgformer,
  title={Language-Guided Hybrid Representation Learning for Visual Grounding on Remote Sensing Images},
  author={Liu, Biao and Liu, Xu and Li, Lingling and Jiao, Licheng and Liu, Fang and Sun, Xinyu and Huang, Youlin},
  booktitle={Proceedings of the Thirty-Fourth International Joint Conference on Artificial Intelligence},
  pages={1557--1566},
  year={2025},
  doi={10.24963/ijcai.2025/174}
}
```

**22. Cascaded Hierarchical Attention with Adaptive Fusion for Visual Grounding in Remote Sensing,** ***Remote Sensing 2025***
- Paper: https://doi.org/10.3390/rs17172930
- Code: None
- Note: Proposes cascaded hierarchical attention and adaptive fusion for visual grounding in remote sensing scenes.
```bibtex
@article{zhu2025cascaded,
  title={Cascaded Hierarchical Attention with Adaptive Fusion for Visual Grounding in Remote Sensing},
  author={Zhu, Huming and Gao, Tianqi and Li, Zhixian and Chen, Zhipeng and Li, Qiuming and Miao, Kongmiao and Hou, Biao and Jiao, Licheng},
  journal={Remote Sensing},
  volume={17},
  number={17},
  pages={2930},
  year={2025},
  publisher={MDPI}
}
```

**23. TVI-MFAN: A Text-Visual Interaction Multilevel Feature Alignment Network for Visual Grounding in Remote Sensing,** ***Remote Sensing 2025***
- Paper: https://doi.org/10.3390/rs17172993
- Code: None
- Note: TVI-MFAN uses text-visual interaction attention and multilevel feature alignment for RSVG.
```bibtex
@article{chi2025tvimfan,
  title={TVI-MFAN: A Text-Visual Interaction Multilevel Feature Alignment Network for Visual Grounding in Remote Sensing},
  author={Chi, Hao and Qin, Weiwei and Chen, Xingyu and Guo, Wenxin and An, Baiwei},
  journal={Remote Sensing},
  volume={17},
  number={17},
  pages={2993},
  year={2025},
  doi={10.3390/rs17172993}
}
```

**24. Adaptive Scale Fusion via Uncertainty Estimation for Visual Grounding in Remote Sensing Images,** ***TGRS 2025***
- Paper: https://ieeexplore.ieee.org/document/11300923
- Code: None
- Note: Uses uncertainty estimation and adaptive scale fusion for remote sensing visual grounding.
```bibtex
@article{zhang2025asfue,
  title={Adaptive Scale Fusion via Uncertainty Estimation for Visual Grounding in Remote Sensing Images},
  author={Zhang, Zixiao and others},
  journal={IEEE Transactions on Geoscience and Remote Sensing},
  volume={63},
  year={2025}
}
```

**25. RSVG-ZeroOV: Exploring a Training-Free Framework for Zero-Shot Open-Vocabulary Visual Grounding in Remote Sensing Images,** ***ArXiv 2025 / AAAI 2026***
- Paper: https://arxiv.org/abs/2509.18711
- Code: None
- Note: Training-free zero-shot open-vocabulary RSVG with frozen VLM and diffusion model priors. It is counted because the task output is visual grounding rather than semantic detection.
```bibtex
@article{li2025rsvgzeroov,
  title={RSVG-ZeroOV: Exploring a Training-Free Framework for Zero-Shot Open-Vocabulary Visual Grounding in Remote Sensing Images},
  author={Li, Ke and Wang, Di and Wang, Ting and Dong, Fuyu and Zhang, Yiming and Zhang, Luyao and Wang, Xiangyu and Li, Shaofeng and Wang, Quan},
  journal={arXiv preprint arXiv:2509.18711},
  year={2025}
}
```

**26. AerialVG: A Challenging Benchmark for Aerial Visual Grounding by Exploring Positional Relations,** ***ArXiv 2025 / ICCV 2025***
- Paper: https://arxiv.org/abs/2504.07836
- Code: None
- Note: AerialVG focuses on aerial-view single-image visual grounding with positional relations. It is included because it is visually and semantically aligned with remote sensing visual grounding, although the title uses “aerial” rather than “remote sensing”.
```bibtex
@article{liu2025aerialvg,
  title={AerialVG: A Challenging Benchmark for Aerial Visual Grounding by Exploring Positional Relations},
  author={Liu, Junli and Chen, Qizhi and Wang, Zhigang and Tang, Yiwen and Zhang, Yiting and Yan, Chi and Wang, Dong and Li, Xuelong and Zhao, Bin},
  journal={arXiv preprint arXiv:2504.07836},
  year={2025}
}
```

**27. MB-ORES: A Multi-Branch Object Reasoner for Visual Grounding in Remote Sensing,** ***ArXiv 2025***
- Paper: https://arxiv.org/abs/2503.24219
- Code: https://github.com/rd20karim/MB-ORES
- Note: A two-stage object-reasoning framework for remote sensing visual grounding. It integrates object detection as an intermediate proposal generator but the final task is visual grounding.
```bibtex
@article{radouane2025mbores,
  title={MB-ORES: A Multi-Branch Object Reasoner for Visual Grounding in Remote Sensing},
  author={Radouane, Karim and Azzag, Hanane and Lebbah, Mustapha},
  journal={arXiv preprint arXiv:2503.24219},
  year={2025}
}
```

**28. MAGRET: A Dataset for Multitarget Visual Grounding in Remote Sensing Images With Cross-Modal Annotations,** ***GRSL 2025 / 2026 volume***
- Paper: https://ieeexplore.ieee.org/document/11305165
- Code: https://github.com/jiehaoxue/MAGRET
- Note: MAGRET extends RSVG from single-target to multitarget grounding with cross-modal annotations.
```bibtex
@article{xue2025magret,
  title={MAGRET: A Dataset for Multitarget Visual Grounding in Remote Sensing Images With Cross-Modal Annotations},
  author={Xue, Jiehao and others},
  journal={IEEE Geoscience and Remote Sensing Letters},
  volume={23},
  pages={1--5},
  year={2025},
  doi={10.1109/LGRS.2025.3646482}
}
```

**29. GeoGround: A Unified Large Vision-Language Model for Remote Sensing Visual Grounding,** ***ArXiv 2025 / ISPRS 2026***
- Paper: https://arxiv.org/abs/2411.11904
- Code: https://github.com/VisionXLab/GeoGround
- Note: Although it is an LVLM-style model, it is specialized for remote sensing visual grounding and is therefore counted in the main list.
```bibtex
@article{zhou2025geoground,
  title={GeoGround: A Unified Large Vision-Language Model for Remote Sensing Visual Grounding},
  author={Zhou, Yue and Lan, Mengcheng and Li, Xiang and Feng, Litong and Ke, Yiping and Jiang, Xue and Li, Qingyun and Yang, Xue and Zhang, Wayne},
  journal={arXiv preprint arXiv:2411.11904},
  year={2025}
}
```

**30. Efficient Adaptation for Remote Sensing Visual Grounding,** ***IGARSS 2025***
- Paper: https://geogroup.ai/publication/2025igarss_efficientadaptation/
- Code: None
- Note: Explores efficient adaptation for remote sensing visual grounding.
```bibtex
@inproceedings{chalhoub2025efficient,
  title={Efficient Adaptation for Remote Sensing Visual Grounding},
  author={},
  booktitle={IEEE International Geoscience and Remote Sensing Symposium},
  pages={8792--8797},
  year={2025}
}
```

**31. Flexible Context and Adaptive Attention for Visual Grounding,** ***IGARSS 2025***
- Paper: https://www.2025.ieeeigarss.org/view_paper.php?PaperNum=1426
- Code: None
- Note: IGARSS work on flexible context and adaptive attention for visual grounding; kept because it appears under remote sensing / IGARSS visual grounding tracks.
```bibtex
@inproceedings{chen2025flexible,
  title={Flexible Context and Adaptive Attention for Visual Grounding},
  author={Chen, Yaxiong and Liu, Shenya and Zhao, Yichen and Xiong, Shengwu},
  booktitle={IEEE International Geoscience and Remote Sensing Symposium},
  pages={8792--8797},
  year={2025}
}
```

**32. Language-Guided Object Localization via Refined Spotting Enhancement in Remote Sensing Imagery,** ***TGRS 2025***
- Paper: [https://doi.org/10.1109/TGRS.2025.3562439](https://doi.org/10.1109/TGRS.2025.3562439)
- Code: [https://github.com/Zhang-Peirong/LM-RSE](https://github.com/Zhang-Peirong/LM-RSE)
- Note: This work proposes LM-RSE for language-guided object localization in remote sensing imagery. It supports expression-guided and class-guided localization and belongs to single-image remote sensing visual grounding.
```bibtex
@article{zhang2025lmrse,
  title={Language-Guided Object Localization via Refined Spotting Enhancement in Remote Sensing Imagery},
  author={Zhang, Peirong and Zhang, Yidan and Wu, Hui and Liu, Xiaoxuan and Hou, Yingyan and Wang, Lei},
  journal={IEEE Transactions on Geoscience and Remote Sensing},
  volume={63},
  pages={1--15},
  year={2025},
  doi={10.1109/TGRS.2025.3562439}
}
```

**33. From Object to Context: Scene Knowledge Enhanced Visual Grounding for Geospatial Understanding,** ***IJAEOG 2025***
- Paper: [https://doi.org/10.1016/j.jag.2025.104706](https://doi.org/10.1016/j.jag.2025.104706)
- Code: [https://github.com/WHULuoJiaTeam/KEVG](https://github.com/WHULuoJiaTeam/KEVG)
- Note: This work proposes KEVG and introduces scene knowledge into remote sensing visual grounding through deep knowledge fusion and query-region alignment. It is a dedicated single-image geospatial visual grounding method.
```bibtex
@article{she2025kevg,
  title={From Object to Context: Scene Knowledge Enhanced Visual Grounding for Geospatial Understanding},
  author={She, Ke and Zhang, Mi and Zhao, Yuanxin and Yang, Bingnan and Liu, Qingyu},
  journal={International Journal of Applied Earth Observation and Geoinformation},
  volume={142},
  pages={104706},
  year={2025},
  doi={10.1016/j.jag.2025.104706}
}
```

**34. Context-Driven and Sparse Decoding for Remote Sensing Visual Grounding,** ***Information Fusion 2025***
- Paper: [https://doi.org/10.1016/j.inffus.2025.103296](https://doi.org/10.1016/j.inffus.2025.103296)
- Code: [https://github.com/WUTCM-Lab/CSDNet](https://github.com/WUTCM-Lab/CSDNet)
- Note: This work proposes CSDNet for remote sensing visual grounding, using context-driven feature extraction and text-guided sparse decoding to improve localization accuracy and efficiency.
```bibtex
@article{zhao2025csdnet,
  title={Context-Driven and Sparse Decoding for Remote Sensing Visual Grounding},
  author={Zhao, Yichen and Chen, Yaxiong and Yao, Ruilin and Xiong, Shengwu and Lu, Xiaoqiang},
  journal={Information Fusion},
  volume={123},
  pages={103296},
  year={2025},
  doi={10.1016/j.inffus.2025.103296}
}
```

**35. Efficient Adaptation for Remote Sensing Visual Grounding,** ***IGARSS 2025***
- Paper: [https://doi.org/10.1109/IGARSS55030.2025.11243354](https://doi.org/10.1109/IGARSS55030.2025.11243354)
- Code: None
- Note: This work studies parameter-efficient adaptation of foundation models for remote sensing visual grounding, including PEFT strategies such as LoRA, BitFit, and adapters.
```bibtex
@inproceedings{moughnieh2025efficient,
  title={Efficient Adaptation for Remote Sensing Visual Grounding},
  author={Moughnieh, Hasan and Chalhoub, Mohamad and Nasrallah, Hasan and Nattero, Cristiano and Campanella, Paolo and Ghandour, Ali J.},
  booktitle={IEEE International Geoscience and Remote Sensing Symposium (IGARSS)},
  pages={1079--1083},
  year={2025},
  doi={10.1109/IGARSS55030.2025.11243354}
}
```

**36. VGRSS: Datasets and Models for Visual Grounding in Remote Sensing Ship Images,** ***TGRS 2025***
- Paper: [https://doi.org/10.1109/TGRS.2025.3562717](https://doi.org/10.1109/TGRS.2025.3562717)
- Code: [https://github.com/LwZhan-WUT/VGRSS](https://github.com/LwZhan-WUT/VGRSS)
- Note: This work introduces the VGRSS task for remote sensing ship images and provides RSSVG and SARVG datasets. It is domain-specific but still belongs to single-image remote sensing visual grounding.
```bibtex
@article{chen2025vgrss,
  title={VGRSS: Datasets and Models for Visual Grounding in Remote Sensing Ship Images},
  author={Chen, Yaxiong and Zhan, Liwen and Zhao, Yichen and Xiong, Shengwu and Lu, Xiaoqiang},
  journal={IEEE Transactions on Geoscience and Remote Sensing},
  volume={63},
  pages={1--11},
  year={2025},
  doi={10.1109/TGRS.2025.3562717}
}
```

**37. PC2F: Language-Guided Progressive Calibration and Cascade Filtering for Remote Sensing Visual Grounding,** ***Pattern Recognition 2026***
- Paper: https://www.sciencedirect.com/science/article/abs/pii/S0031320326014147
- Code: None
- Note: Uses progressive calibration and cascade filtering to improve RSVG in high-resolution aerial imagery.
```bibtex
@article{sun2026pc2f,
  title={PC2F: Language-guided Progressive Calibration and Cascade Filtering for Remote Sensing Visual Grounding},
  author={Sun, Long and Wang, Zhengyang and Jiao, Licheng and Liu, Xu and Li, Lingling and Lu, Xiaoqiang and Liu, Fang and Li, Shuo and Zhang, Dan and Tian, Xiaolin and others},
  journal={Pattern Recognition},
  pages={114449},
  year={2026},
  publisher={Elsevier}
}
```

**38. RSGround-R1: Rethinking Remote Sensing Visual Grounding through Spatial Reasoning,** ***ArXiv 2026***
- Paper: https://arxiv.org/abs/2601.21634
- Code: None
- Note: Reformulates RSVG through spatial reasoning and reward-based optimization.
```bibtex
@article{huang2026rsgroundr1,
  title={RSGround-R1: Rethinking Remote Sensing Visual Grounding through Spatial Reasoning},
  author={Huang, Shuyuan and He, Shuo and Qin, Hao and Wen, Bo},
  journal={arXiv preprint arXiv:2601.21634},
  year={2026}
}
```

**39. DVGBench: Implicit-to-Explicit Visual Grounding Benchmark in UAV Imagery with Large Vision-Language Models,** ***ISPRS 2026***
- Paper: https://doi.org/10.1016/j.isprsjprs.2026.01.005
- Code: https://github.com/zytx121/DVGBench
- Note: Introduces implicit-to-explicit visual grounding in UAV imagery and proposes DroneVG-R1. It is counted because it is single-image UAV visual grounding, not video grounding.
```bibtex
@article{zhou2026dvgbench,
  title={DVGBench: Implicit-to-Explicit Visual Grounding Benchmark in UAV Imagery with Large Vision-Language Models},
  author={Zhou, Yue and Chen, Jue and Zhang, Zilun and Huang, Penghui and Ding, Ran and Zou, Zhentao and Gao, PengFei and Wei, Yuchen and Li, Ke and Yang, Xue and Jiang, Xue and Yang, Hongxin and Li, Jonathan},
  journal={ISPRS Journal of Photogrammetry and Remote Sensing},
  volume={232},
  pages={831--847},
  year={2026},
  doi={10.1016/j.isprsjprs.2026.01.005}
}
```

**40. DeepGrounder: Generalized Reasoning for MLLM-Based Remote Sensing Visual Grounding,** ***TGRS 2026***
- Paper: https://ieeexplore.ieee.org/document/11538158
- Code: None
- Note: MLLM-based remote sensing visual grounding with generalized reasoning.
```bibtex
@article{zhang2026deepgrounder,
  title={DeepGrounder: Generalized Reasoning for MLLM-Based Remote Sensing Visual Grounding},
  author={Zhang, Jiafan and Chen, Keyan and Liu, Chenyang and Lin, Baihong and Zou, Zhengxia and Shi, Zhenwei},
  journal={IEEE Transactions on Geoscience and Remote Sensing},
  volume={64},
  pages={1--17},
  year={2026}
}
```

**41. GeoViS: Geospatially Rewarded Visual Search for Remote Sensing Visual Grounding,** ***CVPR 2026***
- Paper: https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_GeoViS_Geospatially_Rewarded_Visual_Search_for_Remote_Sensing_Visual_Grounding_CVPR_2026_paper.html
- Code: None
- Note: Reformulates RSVG as a progressive search-and-reasoning process over high-resolution remote sensing imagery.
```bibtex
@inproceedings{zhang2026geovis,
  title={GeoViS: Geospatially Rewarded Visual Search for Remote Sensing Visual Grounding},
  author={Zhang, Peirong and others},
  booktitle={Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition},
  year={2026}
}
```

**42. OptiSAR-Net++: A Large-Scale Benchmark and Transformer-Free Framework for Cross-Domain Remote Sensing Visual Grounding,** ***ArXiv 2026***
- Paper: https://arxiv.org/abs/2603.24876
- Code: None
- Note: Introduces cross-domain RSVG for optical and SAR imagery and proposes OptiSAR-Net++.
```bibtex
@article{tang2026optisarnet,
  title={OptiSAR-Net++: A Large-Scale Benchmark and Transformer-Free Framework for Cross-Domain Remote Sensing Visual Grounding},
  author={Tang, Xiaoyu and Dong, Jun and Cheng, Jintao and Fan, Rui},
  journal={arXiv preprint arXiv:2603.24876},
  year={2026}
}
```

**43. Text-Conditioned Spatial Guidance for Remote Sensing Visual Grounding,** ***Information Fusion 2026***
- Paper: https://www.sciencedirect.com/science/article/pii/S1566253526004495
- Code: None
- Note: TCSG couples referential semantic modeling with sparse decoding for RSVG.
```bibtex
@article{zhao2026tcsg,
  title={Text-Conditioned Spatial Guidance for Remote Sensing Visual Grounding},
  author={Zhao, Yichen and Chen, Yaxiong and Xiong, Shengwu and others},
  journal={Information Fusion},
  year={2026}
}
```

**44. Causal Prior-Driven Visual Grounding for Remote Sensing,** ***TGRS 2026***
- Paper: https://doi.org/10.1109/TGRS.2026.3703028
- Code: None
- Note: CPVG explicitly models structural causal priors for remote sensing visual grounding.
```bibtex
@article{wang2026cpvg,
  title={Causal Prior-Driven Visual Grounding for Remote Sensing},
  author={Wang, Z. and Li, X. and others},
  journal={IEEE Transactions on Geoscience and Remote Sensing},
  volume={64},
  year={2026},
  doi={10.1109/TGRS.2026.3703028}
}
```

**45. Text-Injected Discriminative Model for Remote Sensing Visual Grounding,** ***Remote Sensing 2026***
- Paper: https://doi.org/10.3390/rs18010161
- Code: None
- Note: Proposes a discriminative visual grounding model with text injection for remote sensing images.
```bibtex
@article{hu2026tidm,
  title={Text-Injected Discriminative Model for Remote Sensing Visual Grounding},
  author={Hu, M. and others},
  journal={Remote Sensing},
  volume={18},
  number={1},
  pages={161},
  year={2026},
  doi={10.3390/rs18010161}
}
```

**46. ProVG: Progressive Visual Grounding via Language Decoupling for Remote Sensing Imagery,** ***ArXiv 2026***
- Paper: https://arxiv.org/abs/2604.01893
- Code: None
- Note: Uses language decoupling into global context, spatial relations, and object attributes for progressive RSVG. It also reports segmentation-related capability, but the main title and task remain visual grounding.
```bibtex
@article{li2026provg,
  title={ProVG: Progressive Visual Grounding via Language Decoupling for Remote Sensing Imagery},
  author={Li, Ke and Wang, Ting and Wang, Di and Zhu, Yongshan and Zhang, Yiming and Lei, Tao and Wang, Quan},
  journal={arXiv preprint arXiv:2604.01893},
  year={2026}
}
```

**47. DiffuSAM: Diffusion Guided Zero-Shot Object Grounding for Remote Sensing Images,** ***ArXiv 2026***
- Paper: https://arxiv.org/abs/2604.18201
- Code: None
- Note: Zero-shot object grounding in remote sensing images with diffusion guidance. Kept because it is visual/object grounding rather than standard semantic detection.
```bibtex
@article{sethi2026diffusam,
  title={DiffuSAM: Diffusion Guided Zero-Shot Object Grounding for Remote Sensing Images},
  author={Sethi, G. and others},
  journal={arXiv preprint arXiv:2604.18201},
  year={2026}
}
```

**48. GeoSearcher: Anchor-Guided Progressive Reasoning for Remote Sensing Visual Grounding with Process Supervision,** ***ArXiv 2026***
- Paper: https://arxiv.org/abs/2607.01050
- Code: https://github.com/wangdianyu954-xixi/GeoSearcher
- Note: Anchor-guided progressive reasoning with process supervision for RSVG.
```bibtex
@article{wang2026geosearcher,
  title={GeoSearcher: Anchor-Guided Progressive Reasoning for Remote Sensing Visual Grounding with Process Supervision},
  author={Wang, Dianyu and Zhang, Yidan and Zhang, Peirong and Li, Xuyang and Liu, Xiaoxuan and Wang, Lei},
  journal={arXiv preprint arXiv:2607.01050},
  year={2026}
}
```

**49. A Remote Sensing Image Visual Grounding Method Based on Multi-Subspace Feature Fusion,** ***LNEE 2026***
- Paper: [https://doi.org/10.1007/978-981-95-4897-2_20](https://doi.org/10.1007/978-981-95-4897-2_20)
- Code: None
- Note: This work proposes a remote sensing image visual grounding method based on multi-subspace feature fusion. It is a single-image visual grounding method, but the venue is a Springer conference proceeding rather than a major remote sensing journal.
```bibtex
@inproceedings{ding2026multisubspace,
  title={A Remote Sensing Image Visual Grounding Method Based on Multi-Subspace Feature Fusion},
  author={Ding, Yueli and Wang, Yifeng and Zhao, Xiaohong and Zhang, Mingming and Nie, Xiaokai and Shao, Yingzhao and Li, X. and Liu, Y. and Hou, S.},
  booktitle={Proceedings of the 4th International Conference on Machine Learning, Cloud Computing and Intelligent Mining (MLCCIM2025)},
  series={Lecture Notes in Electrical Engineering},
  volume={1515},
  pages={279--296},
  year={2026},
  doi={10.1007/978-981-95-4897-2_20}
}
```

**50. Enhancing Visual Grounding in Remote Sensing with Scene-Level Guidance,** ***CAIT 2026***
- Paper: [https://doi.org/10.1109/CAIT70489.2026.11553676](https://doi.org/10.1109/CAIT70489.2026.11553676)
- Code: None
- Note: This work introduces scene-level guidance for remote sensing visual grounding. The venue should be corrected to CAIT 2026 rather than TGRS 2026.
```bibtex
@inproceedings{chen2026scenelevel,
  title={Enhancing Visual Grounding in Remote Sensing with Scene-Level Guidance},
  author={Chen, Jingming and Huang, Zhaoyang and Wang, Feng and Zhu, Jingxing and Li, J. and Ren, T.},
  booktitle={2026 China Aerospace Information Technology Conference (CAIT)},
  year={2026},
  doi={10.1109/CAIT70489.2026.11553676}
}
```

**51. Accurate and Robust: Dynamic Image Refinement for Remote Sensing Visual Grounding,** ***TMM 2026***
- Paper: [https://doi.org/10.1109/TMM.2026.3700769](https://doi.org/10.1109/TMM.2026.3700769)
- Code: None
- Note: This work proposes a dynamic image refinement framework for accurate and robust remote sensing visual grounding, aiming to reduce localization drift through coarse-to-fine visual refinement.
```bibtex
@article{zhang2026refinevg,
  title={Accurate and Robust: Dynamic Image Refinement for Remote Sensing Visual Grounding},
  author={Zhang, Xiaowen and Li, Lingling and Sun, Long and Jiao, Licheng and Liu, Xu and Liu, Fang and Ma, Wenping and Yang, Shuyuan},
  journal={IEEE Transactions on Multimedia},
  year={2026},
  doi={10.1109/TMM.2026.3700769}
}
```

**52. VisproVG: Confidence-Aware Visual Prompting for Remote Sensing Visual Grounding,** ***TGRS 2026***
- Paper: [https://doi.org/10.1109/TGRS.2026.3698863](https://doi.org/10.1109/TGRS.2026.3698863)
- Code: None
- Note: This work proposes confidence-aware visual prompting for remote sensing visual grounding. It uses sample-level visual prompts and adaptive prompting strategies to improve grounding performance.
```bibtex
@article{zhang2026visprovg,
  title={VisproVG: Confidence-Aware Visual Prompting for Remote Sensing Visual Grounding},
  author={Zhang, Xiaowen and Jiao, Licheng and Li, Lingling and Sun, Long and Liu, Xu and Liu, Fang and Wang, M. and Ma, Wenping and Wu, Y.},
  journal={IEEE Transactions on Geoscience and Remote Sensing},
  volume={64},
  year={2026},
  doi={10.1109/TGRS.2026.3698863}
}
```

**53. Hierarchical Feature-Modulated Transformer With Introspective Interactions for Visual Grounding in Remote Sensing Images,** ***TGRS 2026***
- Paper: [https://doi.org/10.1109/TGRS.2026.3670171](https://doi.org/10.1109/TGRS.2026.3670171)
- Code: None
- Note: This work proposes HMIT for remote sensing visual grounding. It focuses on hierarchical vision-language alignment, textual semantic modulation, and introspective cross-modal interaction.
```bibtex
@article{li2026hmit,
  title={Hierarchical Feature-Modulated Transformer With Introspective Interactions for Visual Grounding in Remote Sensing Images},
  author={Li, Yongfeng and Wei, Ying and Zhang, Jiapeng and Liu, Jiaming},
  journal={IEEE Transactions on Geoscience and Remote Sensing},
  volume={64},
  year={2026},
  doi={10.1109/TGRS.2026.3670171}
}
```

**54. ReMLVG: A RemoteCLIP-Based Framework for Remote Sensing Visual Grounding,** ***SSRN 2026***
- Paper: [https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6728544](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6728544)
- Code: None
- Note: This work proposes a RemoteCLIP-based framework for remote sensing visual grounding. It is relevant to RSVG, but currently appears as an SSRN preprint and stable publication venue information was not confirmed.
```bibtex
@article{qu2026remlvg,
  title={ReMLVG: A RemoteCLIP-Based Framework for Remote Sensing Visual Grounding},
  author={Qu, Zhong and Hu, Ling-wei and Xia, Shu-fang},
  journal={SSRN preprint},
  year={2026}
}
```

**55. ExACT: Exemplar-Driven Calibrated Refinement for Training-Free Visual Grounding in Remote Sensing Images,** ***ArXiv 2026***
- Paper: [https://arxiv.org/abs/2606.28920](https://arxiv.org/abs/2606.28920)
- Code: None
- Note: This work is relevant to training-free remote sensing visual grounding. It uses exemplar-driven calibration and SAM-guided refinement, so it is kept as uncertain if the table strictly counts box-level visual grounding only.
```bibtex
@article{zhang2026exact,
  title={ExACT: Exemplar-Driven Calibrated Refinement for Training-Free Visual Grounding in Remote Sensing Images},
  author={Zhang, Zixiao and Li, Lingling and He, Pei and Liu, Xu and Jiao, Licheng},
  journal={arXiv preprint arXiv:2606.28920},
  year={2026}
}
```

**56. Open-Text Aerial Detection: A Unified Framework for Aerial Visual Grounding and Detection,** ***ArXiv 2026***
- Paper: [https://arxiv.org/abs/2602.07827](https://arxiv.org/abs/2602.07827)
- Code: None
- Note: This work proposes OTA-Det and jointly addresses aerial visual grounding and open-text aerial detection. It is kept as uncertain because its scope overlaps with detection and should not be counted as a pure visual grounding method without clarification.
```bibtex
@article{wei2026otadet,
  title={Open-Text Aerial Detection: A Unified Framework for Aerial Visual Grounding and Detection},
  author={Wei, Guoting and Yuan, Xia and Zhou, Yang and Jing, Haizhao and Liu, Yu and Qi, Xianbiao and Zhao, Chunxia and Zhang, Haokui and Xiao, Rong},
  journal={arXiv preprint arXiv:2602.07827},
  year={2026}
}
```

**57. Beyond Vision: How Language Affects Visual Grounding in UAV Imagery,** ***ISPRS Archives 2026***
- Paper: [https://doi.org/10.5194/isprs-archives-XLIX-B2-2026-651-2026](https://doi.org/10.5194/isprs-archives-XLIX-B2-2026-651-2026)
- Code: None
- Note: This work analyzes how language affects UAV visual grounding, including cross-lingual effects and LVLM behavior. It is an analysis/evaluation study rather than a dedicated grounding method, so it should not be counted in the main method list.
```bibtex
@article{chen2026beyondvision,
  title={Beyond Vision: How Language Affects Visual Grounding in UAV Imagery},
  author={Chen, Jue and Huang, Penghui and Ding, Ran and Zou, Zhentao and Yang, Xue and Jiang, Xue and Zhou, Yue and Yang, Hongxin and Li, Jonathan},
  journal={The International Archives of the Photogrammetry, Remote Sensing and Spatial Information Sciences},
  volume={XLIX-B2-2026},
  pages={651--656},
  year={2026},
  doi={10.5194/isprs-archives-XLIX-B2-2026-651-2026}
}
```

**58. Composed Visual Grounding in Remote Sensing Images,** ***ICASSP 2026***
- Paper: [https://cmsworkshops.com/ICASSP2026/view_paper.php?PaperNum=13329](https://cmsworkshops.com/ICASSP2026/view_paper.php?PaperNum=13329)
- Code: None
- Note: This title appears in the ICASSP 2026 accepted-paper/program list. A stable DOI, IEEE Xplore page, or full paper page was not confirmed, so it is kept as uncertain until official metadata becomes available.
```bibtex
@inproceedings{sun2026composedvg,
  title={Composed Visual Grounding in Remote Sensing Images},
  author={Sun, Yuxi and Jia, Sen and Xu, Meng and Zhang, Baoquan and Kang, Jian},
  booktitle={ICASSP 2026 - IEEE International Conference on Acoustics, Speech and Signal Processing},
  year={2026}
}
```

**59. A Review of Visual Grounding on Remote Sensing Images,** ***Electronics 2025***

* Paper: https://doi.org/10.3390/electronics14142815
* Code: None
* Note: This paper provides a comprehensive review dedicated to remote sensing visual grounding. It systematically summarizes task definitions, datasets, evaluation metrics, Transformer-based methods, multimodal large language model-based methods, cross-modal fusion strategies, open-set extensions, and remaining research challenges.

```bibtex
@article{wang2025reviewrsvg,
  title={A Review of Visual Grounding on Remote Sensing Images},
  author={Wang, Ziyan and Liu, Lei and Wan, Gang and Zhang, Wei and Zhong, Binjian and Chang, Haiyang and Li, Xinyi and Liu, Xiaoxuan and Sun, Guangde},
  journal={Electronics},
  volume={14},
  number={14},
  pages={2815},
  year={2025},
  doi={10.3390/electronics14142815}
}
```

**60. GeoVista: Web-Augmented Agentic Visual Reasoning for Geolocalization,** ***ArXiv 2025***

* Paper: https://arxiv.org/abs/2511.15705
* Code: https://github.com/ekonwang/GeoVista
* Note: GeoVista is an agentic visual reasoning framework for geolocalization rather than a conventional remote sensing visual grounding method. It integrates iterative image zooming and web search into the reasoning loop and introduces GeoBench, which contains global photographs, panoramas, and a satellite-image subset for evaluating fine-grained geolocalization.

```bibtex
@article{wang2025geovista,
  title={GeoVista: Web-Augmented Agentic Visual Reasoning for Geolocalization},
  author={Wang, Yikun and Liu, Zuyan and Wang, Ziyi and Hu, Han and Liu, Pengfei and Rao, Yongming},
  journal={arXiv preprint arXiv:2511.15705},
  year={2025}
}
```

**61. RRSECS: Referring Remote Sensing Expression Comprehension and Segmentation,** ***IEEE GRSM 2025***

* Paper: https://doi.org/10.1109/MGRS.2025.3574685
* Code: https://github.com/IPIU-XDU/RSFM
* Note: RRSECS establishes a unified remote sensing task for jointly localizing and segmenting objects referred to by free-form expressions. It introduces the RefDIOR benchmark containing image–expression–bounding-box–mask annotations and provides systematic baselines for referring expression comprehension and segmentation.

```bibtex
@article{lu2025rrsecs,
  title={RRSECS: Referring Remote Sensing Expression Comprehension and Segmentation},
  author={Lu, Xiaoqiang and Sun, Long and Li, Lingling and Jiao, Licheng and Yang, Yuting and Huang, Zhongjian and Chai, Jinming and Liu, Xu and Liu, Fang and Ma, Wenping and Yang, Shuyuan},
  journal={IEEE Geoscience and Remote Sensing Magazine},
  volume={13},
  number={3},
  pages={440--467},
  year={2025},
  doi={10.1109/MGRS.2025.3574685}
}
```

**62. Think and Answer ME: Benchmarking and Exploring Multi-Entity Reasoning Grounding in Remote Sensing,** ***ArXiv 2026***

* Paper: https://arxiv.org/abs/2603.12788
* Code: https://github.com/CV-ShuchangLyu/ME-RSRG
* Note: This work extends remote sensing visual grounding from single-entity perception to multi-entity reasoning. It introduces the ME-RSRG benchmark and an Entity-Aware Reasoning framework trained through supervised fine-tuning and entity-aware reward-driven GRPO. The project repository provides the dataset and model resources, while the complete inference and evaluation code remains marked for release.

```bibtex
@article{lyu2026thinkanswerme,
  title={Think and Answer ME: Benchmarking and Exploring Multi-Entity Reasoning Grounding in Remote Sensing},
  author={Lyu, Shuchang and Wen, Haiquan and Cheng, Guangliang and Li, Meng and Zhou, Zheng and Zhou, You and Yao, Dingding and Shi, Zhenwei},
  journal={arXiv preprint arXiv:2603.12788},
  year={2026}
}
```

**63. A Spatial-Frequency Fusion Strategy Based on Linguistic Query Refinement for RSVG,** ***IEEE TGRS 2024***

* Paper: https://doi.org/10.1109/TGRS.2024.3471082
* Code: None
* Note: This method, also referred to as FQRNet, introduces Fourier-domain structural information into remote sensing visual grounding. It progressively integrates spatial, frequency, and linguistic features through a frequency-guided spatial module and a query-aware attention mechanism to improve object localization under scale and structural variations.

```bibtex
@article{zhao2024fqrnet,
  title={A Spatial-Frequency Fusion Strategy Based on Linguistic Query Refinement for RSVG},
  author={Zhao, Enyuan and Wan, Ziyi and Zhang, Ze and Nie, Jie and Liang, Xinyue and Huang, Lei},
  journal={IEEE Transactions on Geoscience and Remote Sensing},
  volume={62},
  pages={1--13},
  year={2024},
  doi={10.1109/TGRS.2024.3471082}
}
```
