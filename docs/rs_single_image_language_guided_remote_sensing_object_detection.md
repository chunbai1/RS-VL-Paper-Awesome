# Language-Guided Remote Sensing Object Detection Papers

> Updated on 2026-07-30.  
> All records are presented in one chronological sequence without task-based categories. Within the same year, papers are ordered alphabetically by title.  
> The list includes open-vocabulary, open-set, zero-shot, language-guided few-shot, vision-language-enhanced, domain-adaptation, dataset, benchmark, evaluation, and review works related to aerial, UAV, satellite, and remote sensing object detection.

## Record Summary

- Total unique records: **69**
- 2022: **1**
- 2023: **2**
- 2024: **7**
- 2025: **28**
- 2026: **31**
- Seven published language-guided detection works were added in this revision.
- The complete list was re-sorted and renumbered after insertion.

## Chronological List

**1. Robust Region Feature Synthesizer for Zero-Shot Object Detection,** ***CVPR 2022***
- Paper: https://openaccess.thecvf.com/content/CVPR2022/html/Huang_Robust_Region_Feature_Synthesizer_for_Zero-Shot_Object_Detection_CVPR_2022_paper.html
- Code: https://github.com/HPL123/RRFS
- Note: RRFS is a general zero-shot object detection method using class semantic vectors. It is included because it explicitly reports the first zero-shot object detection evaluation on remote sensing imagery using the DIOR dataset.
```bibtex
@inproceedings{huang2022rrfs,
  title={Robust Region Feature Synthesizer for Zero-Shot Object Detection},
  author={Huang, Peiliang and Han, Junwei and Cheng, De and Zhang, Dingwen},
  booktitle={Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition},
  pages={7622--7631},
  year={2022}
}
```

**2. Few-Shot Object Detection in Aerial Imagery Guided by Text-Modal Knowledge,** ***IEEE TGRS 2023***
- Paper: https://doi.org/10.1109/TGRS.2023.3250448
- Code: Not publicly available.
- Note: TEMO uses natural-language descriptions of object appearance and attributes as text-modal knowledge to guide few-shot aerial object detection.
```bibtex
@article{lu2023textmodal,
  title={Few-Shot Object Detection in Aerial Imagery Guided by Text-Modal Knowledge},
  author={Lu, Xiaonan and Sun, Xian and Diao, Wenhui and Mao, Yongqiang and Li, Junxi and Zhang, Yidan and Wang, Peijin and Fu, Kun},
  journal={IEEE Transactions on Geoscience and Remote Sensing},
  volume={61},
  pages={1--19},
  year={2023},
  doi={10.1109/TGRS.2023.3250448}
}
```

**3. Text Semantic Fusion Relation Graph Reasoning for Few-Shot Object Detection on Remote Sensing Images,** ***Remote Sensing 2023***
- Paper: https://doi.org/10.3390/rs15051187
- Code: Not publicly available.
- Note: The method explicitly fuses class text semantics and relation-graph reasoning with visual support features for few-shot remote sensing object detection.
```bibtex
@article{zhang2023textsemantic,
  title={Text Semantic Fusion Relation Graph Reasoning for Few-Shot Object Detection on Remote Sensing Images},
  author={Zhang, Sanxing and Song, Fei and Liu, Xianyuan and Hao, Xuying and Liu, Yujia and Lei, Tao and Jiang, Ping},
  journal={Remote Sensing},
  volume={15},
  number={5},
  pages={1187},
  year={2023},
  doi={10.3390/rs15051187}
}
```

**4. CLIP-Guided Source-Free Object Detection in Aerial Images,** ***IGARSS 2024***
- Paper: https://arxiv.org/abs/2401.05168
- Code: https://github.com/Lans1ng/SFOD-RS
- Note: Although its main setting is source-free domain adaptation rather than open-vocabulary detection, it is retained as a confirmed language-guided aerial detector because CLIP text-image knowledge directly supervises pseudo-label selection and adaptation.
```bibtex
@inproceedings{liu2024clipguided,
  title={CLIP-Guided Source-Free Object Detection in Aerial Images},
  author={Liu, Nanqing and Xu, Xun and Su, Yongyi and Liu, Chengxin and Gong, Peiliang and Li, Heng-Chao},
  booktitle={IEEE International Geoscience and Remote Sensing Symposium},
  year={2024},
  doi={10.1109/IGARSS53475.2024.10642376}
}
```

**5. Leveraging YOLO-World and GPT-4V LMMs for Zero-Shot Person Detection and Action Recognition in Drone Imagery,** ***arXiv 2024***
- Paper: https://arxiv.org/abs/2404.01571
- Code: None
- Note: This application study combines YOLO-World detection and GPT-4V reasoning for zero-shot person localization and action recognition in drone imagery.
```bibtex
@article{limberg2024leveraging,
  title={Leveraging yolo-world and gpt-4v lmms for zero-shot person detection and action recognition in drone imagery},
  author={Limberg, Christian and Gon{\c{c}}alves, Artur and Rigault, Bastien and Prendinger, Helmut},
  journal={arXiv preprint arXiv:2404.01571},
  year={2024}
}
```

**6. Multi-Modal Prototypes for Few-Shot Object Detection in Remote Sensing Images,** ***Remote Sensing 2024***
- Paper: https://doi.org/10.3390/rs16244693
- Code: None
- Note: The method learns multimodal class prototypes for remote sensing few-shot detection. Its semantic modality should be distinguished from purely natural-language prompting when comparing methods.
```bibtex
@article{liu2024multi,
  title={Multi-modal prototypes for few-shot object detection in remote sensing images},
  author={Liu, Yanxing and Pan, Zongxu and Yang, Jianwei and Zhou, Peiling and Zhang, Bingchen},
  journal={Remote Sensing},
  volume={16},
  number={24},
  pages={4693},
  year={2024},
  publisher={MDPI}
}
```

**7. RT-OVAD: Real-Time Open-Vocabulary Aerial Object Detection via Image-Text Collaboration,** ***arXiv 2024 (revised 2025)***
- Paper: https://arxiv.org/abs/2408.12246
- Code: https://github.com/GT-Wei/RT-OVAD
- Note: RT-OVAD develops real-time image-text collaboration for aerial open-vocabulary detection. The earlier OVA-DETR title corresponds to an earlier version of the same arXiv record and is therefore merged here rather than counted separately.
```bibtex
@article{wei2024rtovad,
  title={RT-OVAD: Real-Time Open-Vocabulary Aerial Object Detection via Image-Text Collaboration},
  author={Wei, Guoting and Yuan, Xia and Liu, Yu and Shang, Zhenhao and Xue, Xizhe and Wang, Peng and Yao, Kelu and Zhao, Chunxia and Zhang, Haokui and Xiao, Rong},
  journal={arXiv preprint arXiv:2408.12246},
  year={2024}
}
```

**8. Toward Open Vocabulary Aerial Object Detection with CLIP-Activated Student-Teacher Learning,** ***ECCV 2024***
- Paper: https://link.springer.com/chapter/10.1007/978-3-031-73016-0_25
- Code: https://github.com/lizzy8587/CastDet
- Note: CastDet is a dedicated open-vocabulary aerial detector. It activates a student-teacher framework with a CLIP/RemoteCLIP teacher and uses unlabeled aerial images to improve novel-category recognition.
```bibtex
@inproceedings{li2024castdet,
  title={Toward Open Vocabulary Aerial Object Detection with CLIP-Activated Student-Teacher Learning},
  author={Li, Yan and Guo, Weiwei and Yang, Xue and Liao, Ning and He, Dunyun and Zhou, Jiaqi and Yu, Wenxian},
  booktitle={European Conference on Computer Vision},
  pages={431--448},
  year={2024},
  organization={Springer},
  doi={10.1007/978-3-031-73016-0_25}
}
```

**9. WEA-DINO: An Improved DINO With Word Embedding Alignment for Remote Scene Zero-Shot Object Detection,** ***IEEE GRSL 2024***
- Paper: https://doi.org/10.1109/LGRS.2024.3408875
- Code: https://github.com/cv516Buaa/WEA-DINO
- Note: WEA-DINO aligns detector features with word embeddings and directly targets zero-shot object detection in remote sensing scenes.
```bibtex
@article{wang2024weadino,
  title={WEA-DINO: An Improved DINO With Word Embedding Alignment for Remote Scene Zero-Shot Object Detection},
  author={Wang, Guangbiao and Zhao, Hongbo and Chang, Qing and Lyu, Shuchang and Cheng, Guangliang and Chen, Huojin},
  journal={IEEE Geoscience and Remote Sensing Letters},
  volume={21},
  pages={1--5},
  year={2024},
  doi={10.1109/LGRS.2024.3408875}
}
```

**10. Zero-Shot Aerial Object Detection with Visual Description Regularization,** ***AAAI 2024***
- Paper: https://ojs.aaai.org/index.php/AAAI/article/view/28518
- Code: https://github.com/zq-zang/DescReg
- Note: DescReg explicitly converts category semantics into visual descriptions and regularizes aerial region features with language-derived knowledge for zero-shot aerial detection.
```bibtex
@inproceedings{zang2024descreg,
  title={Zero-Shot Aerial Object Detection with Visual Description Regularization},
  author={Zang, Zhengqing and Lin, Chenyu and Tang, Chenwei and Wang, Tao and Lv, Jiancheng},
  booktitle={Proceedings of the AAAI Conference on Artificial Intelligence},
  year={2024}
}
```

**11. A MLLM Prompt-Enhanced Remote Sensing Small Target Detection Model,** ***IET Conference Proceedings 2025***
- Paper: https://www.ietradar.org/page_show.asp?m_id=478
- Code: None
- Note: The method uses prompts generated or refined by a multimodal large language model to enhance remote sensing small-target detection. A unique article landing page was not confirmed.
```bibtex
@inproceedings{zou2025mllm,
  title={A MLLM prompt-enhanced remote sensing small target detection model},
  author={Zou, Yafang and Lu, Zheng and Li, Siran and Cheng, Kan and Zhang, Yinghui and Dong, Shaopeng},
  booktitle={IET Conference Proceedings CP968},
  volume={2025},
  number={52},
  pages={3763--3768},
  year={2025},
  organization={IET}
}
```

**12. A Semantic-Guided Framework for Few-Shot Remote Sensing Object Detection,** ***IEEE TGRS 2025***
- Paper: https://doi.org/10.1109/TGRS.2025.3592484
- Code: None
- Note: The framework derives text-guided category prototypes and fuses them with sparse visual support features for few-shot remote sensing detection.
```bibtex
@article{sun2025semantic,
  title={A semantic-guided framework for few-shot remote sensing object detection},
  author={Sun, Chenchen and Jia, Yuyu and Han, Han and Li, Qiang and Wang, Qi},
  journal={IEEE Transactions on Geoscience and Remote Sensing},
  year={2025},
  publisher={IEEE}
}
```

**13. Advancing Open-Set Object Detection in Remote Sensing Using Multimodal Large Language Model,** ***WACV Workshops 2025***
- Paper: https://ieeexplore.ieee.org/document/10972599/
- Code: Not publicly available.
- Note: The paper explicitly uses a multimodal large language model to support open-set object detection in remote sensing imagery and therefore satisfies both the language-guided and detection criteria.
```bibtex
@inproceedings{saini2025advancing,
  title={Advancing Open-Set Object Detection in Remote Sensing Using Multimodal Large Language Model},
  author={Saini, Nandini and Dubey, Ashudeep and Das, Debasis and Chattopadhyay, Chiranjoy},
  booktitle={Proceedings of the IEEE/CVF Winter Conference on Applications of Computer Vision Workshops},
  pages={414--421},
  year={2025}
}
```

**14. CoseDet: Open-Vocabulary Remote Sensing Object Detection With Contextual Semantic Information,** ***IEEE JSTARS 2025***
- Paper: https://doi.org/10.1109/JSTARS.2025.3622239
- Code: None
- Note: CoseDet introduces contextual semantic information into image-text alignment to improve open-vocabulary remote sensing object detection.
```bibtex
@article{gu2025cosedet,
  title={CoseDet: Open-Vocabulary Remote Sensing Object Detection With Contextual Semantic Information},
  author={Gu, Jiaze and Fan, Lulin and Zhao, Jing and Cao, Xianghai},
  journal={IEEE Journal of Selected Topics in Applied Earth Observations and Remote Sensing},
  year={2025},
  publisher={IEEE}
}
```

**15. Cross-View Open-Vocabulary Object Detection in Aerial Imagery,** ***arXiv 2025***
- Paper: https://arxiv.org/abs/2510.03858
- Code: Not publicly available.
- Note: The framework transfers open-vocabulary representations from ground-view image-text data to aerial imagery through cross-view alignment and evaluates strict zero-shot aerial detection.
```bibtex
@article{kini2025crossview,
  title={Cross-View Open-Vocabulary Object Detection in Aerial Imagery},
  author={Kini, Jyoti and Gupta, Rohit and Shah, Mubarak},
  journal={arXiv preprint arXiv:2510.03858},
  year={2025}
}
```

**16. Enhanced Grounding DINO: Efficient Cross-Modality Block for Open-Set Object Detection in Remote Sensing,** ***IEEE JSTARS 2025***
- Paper: https://doi.org/10.1109/JSTARS.2025.3575770
- Code: https://github.com/Gao-Kun-Lab/Enhance-Grounding-DINO
- Note: The method improves Grounding DINO with an efficient vision-language cross-modality block and evaluates open-set, text-guided detection in remote sensing images.
```bibtex
@article{hu2025enhanced,
  title={Enhanced Grounding DINO: Efficient Cross-Modality Block for Open-Set Object Detection in Remote Sensing},
  author={Hu, Zibo and Gao, Kun and Wang, Jingyi and Yang, Zhijia and Zhang, Zefeng and Cheng, Haobo and Li, Wei},
  journal={IEEE Journal of Selected Topics in Applied Earth Observations and Remote Sensing},
  volume={18},
  pages={15291--15303},
  year={2025},
  doi={10.1109/JSTARS.2025.3575770}
}
```

**17. FASE: Feature-Aligned Scene Encoding for Open-Vocabulary Object Detection in Remote Sensing,** ***CIKM 2025***
- Paper: https://doi.org/10.1145/3746252.3760838
- Code: Not publicly available.
- Note: FASE explicitly aligns scene-level remote sensing features with language semantics to improve open-vocabulary object detection, especially under remote sensing domain shift.
```bibtex
@inproceedings{hwang2025fase,
  title={FASE: Feature-Aligned Scene Encoding for Open-Vocabulary Object Detection in Remote Sensing},
  author={Hwang, Hyeonsu and Woo, Simon S.},
  booktitle={Proceedings of the ACM International Conference on Information and Knowledge Management},
  pages={4822--4826},
  year={2025},
  doi={10.1145/3746252.3760838}
}
```

**18. Few-Shot Object Detection in Remote Sensing Images via Dynamic Adversarial Contrastive-Driven Semantic-Visual Fusion,** ***IEEE TGRS 2025***
- Paper: https://doi.org/10.1109/TGRS.2025.3602969
- Code: None
- Note: The method uses a CLIP text encoder to construct category semantics and introduces dynamic adversarial contrastive learning together with multi-level cross-attention for semantic-visual fusion under few-shot supervision.
```bibtex
@article{xu2025dynamic,
  title={Few-Shot Object Detection in Remote Sensing Images via Dynamic Adversarial Contrastive-Driven Semantic-Visual Fusion},
  author={Xu, Yang and Qin, Jiahui and Zhan, Tianming and Wu, Huapeng and Wei, Zhihui and Wu, Zebin},
  journal={IEEE Transactions on Geoscience and Remote Sensing},
  volume={63},
  pages={1--16},
  year={2025},
  doi={10.1109/TGRS.2025.3602969}
}
```

**19. Few-Shot Object Detection in Remote Sensing Images via Hierarchical Semantic-Visual Fusion,** ***IEEE IGARSS 2025***
- Paper: https://doi.org/10.1109/IGARSS55030.2025.11243849
- Code: None
- Note: This method hierarchically fuses semantic and visual information to strengthen novel-class representations in remote sensing few-shot detection.
```bibtex
@inproceedings{qin2025few,
  title={Few-Shot Object Detection In Remote Sensing Images Via Hierarchical Semantic-Visual Fusion},
  author={Qin, Jiahui and Xu, Yang and Wu, Zebin and Wei, Zhihui},
  booktitle={IGARSS 2025-2025 IEEE International Geoscience and Remote Sensing Symposium},
  pages={7170--7174},
  year={2025},
  organization={IEEE}
}
```

**20. FocusDet: FocusConv and CLIP Guide Head for Remote Sensing Object Detection,** ***ICIC 2025***
- Paper: https://doi.org/10.1007/978-981-96-9884-4_8
- Code: None
- Note: FocusDet combines a FocusConv feature extractor with a CLIP-guided classification head for remote sensing object detection.
```bibtex
@inproceedings{wang2025focusdet,
  title={FocusDet: FocusConv and CLIP Guide Head for Remote Sensing Object Detection},
  author={Wang, Zilong and Yang, Wei and Tian, HongXian and Xu, Zishan and Chen, Wei and Liu, Jueting and Xu, Tingting and Wang, Zehua},
  booktitle={International Conference on Intelligent Computing},
  pages={88--99},
  year={2025},
  organization={Springer}
}
```

**21. From Word to Sentence: A Large-Scale Multi-Instance Dataset for Open-Set Aerial Detection,** ***arXiv 2025***
- Paper: https://arxiv.org/abs/2505.03334
- Code: None
- Note: This is a dataset and benchmark paper for language-rich multi-instance open-set aerial detection rather than a standalone detector.
```bibtex
@article{wei2025word,
  title={From Word to Sentence: A Large-Scale Multi-Instance Dataset for Open-Set Aerial Detection},
  author={Wei, Guoting and Liu, Yu and Yuan, Xia and Xue, Xizhe and Guo, Linlin and Yang, Yifan and Zhao, Chunxia and Bai, Zongwen and Zhang, Haokui and Xiao, Rong},
  journal={arXiv e-prints},
  pages={arXiv--2505},
  year={2025}
}
```

**22. From YOLO to VLMs: Advancing Zero-Shot and Few-Shot Detection of Wastewater Treatment Plants Using Satellite Imagery in the MENA Region,** ***arXiv 2025***
- Paper: https://arxiv.org/abs/2512.14312
- Code: None
- Note: This domain-specific study compares conventional detectors and vision-language models for zero-shot and few-shot wastewater-treatment-plant detection.
```bibtex
@article{premarathna2025yolo,
  title={From YOLO to VLMs: Advancing Zero-Shot and Few-Shot Detection of Wastewater Treatment Plants Using Satellite Imagery in MENA Region},
  author={Premarathna, Akila and Hewageegana, Kanishka and Mariangel, Garcia Andarcia},
  journal={arXiv preprint arXiv:2512.14312},
  year={2025}
}
```

**23. Large Vision Language Model: Enhanced-RSCLIP with Exemplar-Image Prompting for Uncommon Object Detection in Satellite Imagery,** ***Electronics 2025***
- Paper: https://doi.org/10.3390/electronics14153071
- Code: None
- Note: The method enhances RSCLIP with exemplar-image prompting to identify uncommon satellite-image objects under limited supervision.
```bibtex
@article{efunogbon2025large,
  title={Large vision language model: Enhanced-RSCLIP with exemplar-image prompting for uncommon object detection in satellite imagery},
  author={Efunogbon, Taiwo and Efunogbon, Abimbola and Liu, Enjie and Li, Dayou and Qiu, Renxi},
  journal={Electronics},
  volume={14},
  number={15},
  pages={3071},
  year={2025},
  publisher={MDPI}
}
```

**24. Light-Weight Cross-Modal Enhancement Method with Benchmark Construction for UAV-Based Open-Vocabulary Object Detection,** ***arXiv 2025***
- Paper: https://arxiv.org/abs/2509.06011
- Code: Not publicly available.
- Note: The paper builds UAVDE-2M and UAVCAP-15K and introduces a lightweight text-vision enhancement module for zero-shot UAV open-vocabulary detection.
```bibtex
@article{weng2025lightweight,
  title={Light-Weight Cross-Modal Enhancement Method with Benchmark Construction for UAV-Based Open-Vocabulary Object Detection},
  author={Weng, Zhenhai and Li, Xinjie and Wu, Can and He, Weijie and Lv, Jianfeng and Zhou, Dong and Yu, Zhongliang},
  journal={arXiv preprint arXiv:2509.06011},
  year={2025}
}
```

**25. LLaMA-Unidetector: An LLaMA-Based Universal Framework for Open-Vocabulary Object Detection in Remote Sensing Imagery,** ***IEEE TGRS 2025***
- Paper: https://doi.org/10.1109/TGRS.2025.3564332
- Code: https://github.com/ChloeeGrace/LLaMA-Unidetector
- Note: LLaMA-Unidetector introduces LLaMA-derived category knowledge into a universal remote sensing detector and evaluates open-vocabulary detection across multiple datasets.
```bibtex
@article{xie2025llamaunidetector,
  title={LLaMA-Unidetector: An LLaMA-Based Universal Framework for Open-Vocabulary Object Detection in Remote Sensing Imagery},
  author={Xie, Jianlin and Wang, Guanqun and Zhang, Tong and Sun, Yikang and Chen, He and Zhuang, Yin and Li, Jun},
  journal={IEEE Transactions on Geoscience and Remote Sensing},
  volume={63},
  pages={1--18},
  year={2025},
  doi={10.1109/TGRS.2025.3564332}
}
```

**26. Locate Anything on Earth: Advancing Open-Vocabulary Object Detection for Remote Sensing Community,** ***AAAI 2025***
- Paper: https://ojs.aaai.org/index.php/AAAI/article/view/32672
- Code: https://github.com/jaychempan/LAE-DINO
- Note: This work introduces the Locate Anything on Earth task, constructs large-scale language-enhanced remote sensing detection data, and proposes LAE-DINO for open-vocabulary localization.
```bibtex
@inproceedings{pan2025laedino,
  title={Locate Anything on Earth: Advancing Open-Vocabulary Object Detection for Remote Sensing Community},
  author={Pan, Jiancheng and Liu, Yanxing and Fu, Yuqian and Ma, Muyuan and Li, Jiahao and Paudel, Danda Pani and Van Gool, Luc and Huang, Xiaomeng},
  booktitle={Proceedings of the AAAI Conference on Artificial Intelligence},
  year={2025}
}
```

**27. Mask-Guided Teacher–Student Learning for Open-Vocabulary Object Detection in Remote Sensing Images,** ***Remote Sensing 2025***
- Paper: https://doi.org/10.3390/rs17193385
- Code: Not publicly available.
- Note: The method combines vision-language open-vocabulary supervision with mask-guided teacher-student learning to improve novel-class localization in remote sensing imagery.
```bibtex
@article{wang2025maskguided,
  title={Mask-Guided Teacher--Student Learning for Open-Vocabulary Object Detection in Remote Sensing Images},
  author={Wang, Shuojie and Song, Yu and Xiang, Jiajun and Chen, Yanyan and Zhong, Ping and Fu, Ruigang},
  journal={Remote Sensing},
  volume={17},
  number={19},
  pages={3385},
  year={2025},
  doi={10.3390/rs17193385}
}
```

**28. Object Detection with Multimodal Large Vision-Language Models: An In-Depth Review,** ***arXiv 2025***
- Paper: https://arxiv.org/abs/2508.19294
- Code: None
- Note: This is a general review of multimodal large vision-language models for object detection; it is retained as background rather than a remote sensing-specific detector.
```bibtex
@article{sapkota2025object,
  title={Object detection with multimodal large vision-language models: An in-depth review},
  author={Sapkota, Ranjan and Karkee, Manoj},
  journal={arXiv preprint arXiv:2508.19294},
  year={2025}
}
```

**29. Open-Vocabulary Object Detection in UAV Imagery: A Review and Future Perspectives,** ***Drones 2025***
- Paper: https://doi.org/10.3390/drones9080557
- Code: None
- Note: This survey reviews UAV open-vocabulary detection methods, datasets, evaluation protocols, deployment constraints, and future directions.
```bibtex
@article{zhou2025open,
  title={Open-vocabulary object detection in UAV imagery: A review and future perspectives},
  author={Zhou, Yang and Li, Junjie and Congyang, Ou and Yan, Dawei and Haokui, Zhang and Xizhe, Xue},
  journal={Drones},
  volume={9},
  number={8},
  pages={557},
  year={2025},
  publisher={MDPI AG}
}
```

**30. OpenRSD: Towards Open-Prompts for Object Detection in Remote Sensing Images,** ***ICCV 2025***
- Paper: https://openaccess.thecvf.com/content/ICCV2025/papers/Huang_OpenRSD_Towards_Open-prompts_for_Object_Detection_in_Remote_Sensing_Images_ICCV_2025_paper.pdf
- Code: https://github.com/floatingstarZ/OpenRSD
- Note: OpenRSD supports text and image prompts, horizontal and oriented detection, and open-prompt inference in remote sensing imagery.
```bibtex
@inproceedings{huang2025openrsd,
  title={OpenRSD: Towards Open-Prompts for Object Detection in Remote Sensing Images},
  author={Huang, Ziyue and Feng, Yongchao and Liu, Ziqi and Yang, Shuai and Liu, Qingjie and Wang, Yunhong},
  booktitle={Proceedings of the IEEE/CVF International Conference on Computer Vision},
  pages={8384--8394},
  year={2025}
}
```

**31. Self-Prompting Analogical Reasoning for UAV Object Detection,** ***AAAI 2025***
- Paper: https://doi.org/10.1609/aaai.v39i17.34026
- Code: https://github.com/lnxwow/Analogical-Reasoning
- Note: The method uses self-prompted analogical reasoning to adapt object knowledge to challenging UAV scenes without relying solely on conventional fixed-category training.
```bibtex
@inproceedings{li2025self,
  title={Self-prompting analogical reasoning for uav object detection},
  author={Li, Nianxin and Ye, Mao and Zhou, Lihua and Tang, Song and Gan, Yan and Liang, Zizhuo and Zhu, Xiatian},
  booktitle={Proceedings of the AAAI Conference on Artificial Intelligence},
  volume={39},
  number={17},
  pages={18412--18420},
  year={2025}
}
```

**32. Semantic Prototyping With CLIP for Few-Shot Object Detection in Remote Sensing Images,** ***IEEE TGRS 2025***
- Paper: https://doi.org/10.1109/TGRS.2025.3550372
- Code: Not publicly available.
- Note: The detector uses CLIP-derived semantic prototypes to calibrate few-shot class representations and is therefore a direct language-guided remote sensing FSOD method.
```bibtex
@article{liu2025semantic,
  title={Semantic Prototyping With CLIP for Few-Shot Object Detection in Remote Sensing Images},
  author={Liu, Tianying and Zhou, Shuigeng and Li, Wengen and Zhang, Yichao and Guan, Jihong},
  journal={IEEE Transactions on Geoscience and Remote Sensing},
  volume={63},
  pages={1--14},
  year={2025},
  doi={10.1109/TGRS.2025.3550372}
}
```

**33. Text-Guided Distribution Calibration for Few-Shot Object Detection in Remote Sensing Images,** ***IEEE JSTARS 2025***
- Paper: https://doi.org/10.1109/JSTARS.2025.3582838
- Code: None
- Note: The method transfers CLIP-derived textual knowledge to a few-shot detector and uses text-guided distribution calibration to reduce the representation bias between base and novel remote sensing categories.
```bibtex
@article{cao2025textguided,
  title={Text-Guided Distribution Calibration for Few-Shot Object Detection in Remote Sensing Images},
  author={Cao, Yu and Chen, Jingyi and Wang, Haoyu and Zhang, Lei and Ding, Chen and Wei, Wei and Cao, Shiqi and Xie, Meilin},
  journal={IEEE Journal of Selected Topics in Applied Earth Observations and Remote Sensing},
  volume={18},
  pages={17671--17686},
  year={2025},
  doi={10.1109/JSTARS.2025.3582838}
}
```

**34. Textual Knowledge Fusion Reasoning Detector for Remote Sensing Few-Shot Object Detection,** ***IEEE ISCAIT 2025***
- Paper: https://doi.org/10.1109/ISCAIT64916.2025.11010633
- Code: None
- Note: This detector explicitly fuses textual category knowledge with visual support features and applies relation reasoning to improve few-shot remote sensing object detection.
```bibtex
@inproceedings{zhu2025textual,
  title={Textual Knowledge Fusion Reasoning Detector for Remote Sensing Few-Shot Object Detection},
  author={Zhu, Jin and Liu, Wenxu and Lyu, Feifei and Chang, Xiaoyu and Wang, Feng},
  booktitle={2025 4th International Symposium on Computer Applications and Information Technology (ISCAIT)},
  pages={283--286},
  year={2025},
  organization={IEEE},
  doi={10.1109/ISCAIT64916.2025.11010633}
}
```

**35. UAV-OVD: Open-Vocabulary Object Detection in UAV Imagery via Multi-Level Text-Guided Decoding,** ***Drones 2025***
- Paper: https://doi.org/10.3390/drones9070495
- Code: Not publicly available.
- Note: UAV-OVD directly studies UAV open-vocabulary detection and uses multi-level text-guided decoding to improve cross-modal localization of unseen classes.
```bibtex
@article{tao2025uavovd,
  title={UAV-OVD: Open-Vocabulary Object Detection in UAV Imagery via Multi-Level Text-Guided Decoding},
  author={Tao, Lijie and Wei, Guoting and Wang, Zhuo and Qi, Zhaoshuai and Li, Ying and Zhang, Haokui},
  journal={Drones},
  volume={9},
  number={7},
  pages={495},
  year={2025},
  doi={10.3390/drones9070495}
}
```

**36. Vision-Language Guided Semantic Diffusion Sampling for Small Object Detection in Remote Sensing Imagery,** ***Remote Sensing 2025***
- Paper: https://doi.org/10.3390/rs17183203
- Code: None
- Note: The method uses vision-language semantics to guide diffusion-based sample generation for improving small-object detection in remote sensing imagery.
```bibtex
@article{ma2025vision,
  title={Vision-Language Guided Semantic Diffusion Sampling for Small Object Detection in Remote Sensing Imagery},
  author={Ma, Jian and Bian, Mingming and Fan, Fan and Kuang, Hui and Liu, Lei and Wang, Zhibing and Li, Ting and Zhang, Running},
  journal={Remote Sensing},
  volume={17},
  number={18},
  pages={3203},
  year={2025},
  publisher={MDPI}
}
```

**37. VLPRSDet: A Vision-Language Pretrained Model for Remote Sensing Object Detection,** ***Neurocomputing 2025***
- Paper: https://doi.org/10.1016/j.neucom.2025.131712
- Code: None
- Note: VLPRSDet pretrains visual and linguistic representations for remote sensing detection and transfers semantic knowledge to downstream detectors.
```bibtex
@article{liu2025vlprsdet,
  title={VLPRSDet: A vision--language pretrained model for remote sensing object detection},
  author={Liu, Dongyang and Liang, Xuejian and Qi, Yunxiao and Xi, Yunqiao and Jin, Jing and Zhang, Junping},
  journal={Neurocomputing},
  pages={131712},
  year={2025},
  publisher={Elsevier}
}
```

**38. VLSDA: Vision-Language Model-Supervised Domain Adaptation for Cross-Domain Object Detection in Remote Sensing,** ***IEEE TGRS 2025***
- Paper: https://doi.org/10.1109/TGRS.2025.3627226
- Code: https://github.com/JunhongLu0704/VLSDA
- Note: VLSDA uses a vision-language model to supervise source-free or cross-domain adaptation for remote sensing object detection.
```bibtex
@article{lu2025vlsda,
  title={VLSDA: Vision--Language Model-Supervised Domain Adaptation for Cross-Domain Object Detection in Remote Sensing},
  author={Lu, Junhong and Chen, Hao},
  journal={IEEE Transactions on Geoscience and Remote Sensing},
  volume={63},
  pages={1--15},
  year={2025},
  publisher={IEEE}
}
```

**39. A Comparison of CNN, Transformer, and Open-Vocabulary Architectures for Real-Time Photovoltaic Defect Detection Using UAV Thermal Imagery,** ***ISPRS Annals 2026***
- Paper: Not stably confirmed
- Code: None
- Note: This application-oriented comparative study evaluates conventional, Transformer, and open-vocabulary detectors for photovoltaic defects in UAV thermal imagery.
```bibtex
@article{salah2026comparison,
  title={A Comparison of CNN, Transformer, and Open-Vocabulary Architectures for Real-Time Photovoltaic Defect Detection Using UAV Thermal Imagery},
  author={Salah, Aissam and Jabrane, Mouad and Sebari, Imane},
  journal={ISPRS Annals of the Photogrammetry, Remote Sensing and Spatial Information Sciences},
  volume={11},
  pages={261--267},
  year={2026},
  publisher={Copernicus Publications G{\"o}ttingen, Germany}
}
```

**40. A Double-Stage Detail Enhancement Framework for Small Object Detection in High Spatial Resolution Remote Sensing Images,** ***IEEE JSTARS 2026***
- Paper: https://doi.org/10.1109/JSTARS.2026.3680572
- Code: https://github.com/wyb711/DSDEF
- Note: DSDEF first reconstructs fine target details with a diffusion-based module and then uses text-semantic perception and semantic-guided query initialization to enhance small-object detection.
```bibtex
@article{wang2026dsdef,
  title={A Double-Stage Detail Enhancement Framework for Small Object Detection in High Spatial Resolution Remote Sensing Images},
  author={Wang, Yubo and Li, Jinhui and Zhao, Wei and Yang, Yetao},
  journal={IEEE Journal of Selected Topics in Applied Earth Observations and Remote Sensing},
  volume={19},
  year={2026},
  doi={10.1109/JSTARS.2026.3680572}
}
```

**41. A Text-Guided Vision Model for Enhanced Recognition of Small Instances,** ***Applied Computer Science 2026***
- Paper: https://doi.org/10.35784/acs_7850
- Code: None
- Note: This work modifies YOLO-World into a lighter text-guided detector for small targets and evaluates natural-language-prompted detection on the VisDrone dataset.
```bibtex
@article{jung2026textguided,
  title={A Text-Guided Vision Model for Enhanced Recognition of Small Instances},
  author={Jung, Hyun-Ki},
  journal={Applied Computer Science},
  volume={22},
  number={1},
  pages={35--46},
  year={2026},
  doi={10.35784/acs_7850}
}
```

**42. A Training-Free Guess What Vision Language Model from Snippets to Open-Vocabulary Object Detection,** ***arXiv 2026***
- Paper: https://arxiv.org/abs/2601.11910
- Code: Not publicly available.
- Note: This training-free method uses a vision-language model to infer target semantics from visual snippets and transfers them to open-vocabulary object detection.
```bibtex
@article{zhu2026guesswhat,
  title={A Training-Free Guess What Vision Language Model from Snippets to Open-Vocabulary Object Detection},
  author={Zhu, Guiying and Yang, Bowen and Zhuang, Yin and Zhang, Tong and Wang, Guanqun and Che, Zhihao and Chen, He and Li, Lianlin},
  journal={arXiv preprint arXiv:2601.11910},
  year={2026}
}
```

**43. Addressing Dense Small-Object Detection in Remote Sensing: An Open-Vocabulary Object Detection Framework,** ***Remote Sensing 2026***
- Paper: https://doi.org/10.3390/rs18060851
- Code: Not publicly available.
- Note: The paper explicitly introduces text information as supplementary semantic data for open-vocabulary detection of densely distributed small targets in remote sensing images.
```bibtex
@article{ju2026dense,
  title={Addressing Dense Small-Object Detection in Remote Sensing: An Open-Vocabulary Object Detection Framework},
  author={Ju, Menghan and Feng, Yingchao and Diao, Wenhui and Liu, Chunbo},
  journal={Remote Sensing},
  volume={18},
  number={6},
  pages={851},
  year={2026},
  doi={10.3390/rs18060851}
}
```

**44. AeroPinWorld: Revisiting Stride-2 Downsampling for Zero-Shot Transferable Open-Vocabulary UAV Detection,** ***Electronics 2026***
- Paper: https://doi.org/10.3390/electronics15071364
- Code: None
- Note: AeroPinWorld revisits early stride-2 downsampling to retain tiny-object information and improve transferable zero-shot open-vocabulary UAV detection.
```bibtex
@article{li2026aeropinworld,
  title={AeroPinWorld: Revisiting Stride-2 Downsampling for Zero-Shot Transferable Open-Vocabulary UAV Detection},
  author={Li, Jie and Guan, Mingze and Xu, Jincheng and Du, Xun and Chen, Haonan and Liu, Yang},
  journal={Electronics},
  volume={15},
  number={7},
  pages={1364},
  year={2026},
  publisher={MDPI}
}
```

**45. Aircraft Detection in Satellite Imagery: A Comparative Study of Classic Vision Models and LLM,** ***Unconfirmed 2026***
- Paper: Not stably confirmed
- Code: None
- Note: This comparison studies classic visual detectors and language-model-based approaches for satellite aircraft detection, but stable venue metadata remains unavailable.
```bibtex
@article{cabral2026aircraft,
  title={Aircraft Detection in Satellite Imagery: A Comparative Study of Classic Vision Models and LLM},
  author={Cabral, Samuel Costa},
  year={2026}
}
```

**46. Beyond Open Vocabulary: Multimodal Prompting for Object Detection in Remote Sensing Images,** ***arXiv 2026***
- Paper: https://arxiv.org/abs/2602.01954
- Code: Not publicly available.
- Note: The work extends text-only open-vocabulary detection to multimodal prompts, including visual exemplars, for remote sensing object detection.
```bibtex
@article{yang2026beyond,
  title={Beyond Open Vocabulary: Multimodal Prompting for Object Detection in Remote Sensing Images},
  author={Yang, Shuai and Huang, Ziyue and Chen, Jiaxin and Liu, Qingjie and Wang, Yunhong},
  journal={arXiv preprint arXiv:2602.01954},
  year={2026}
}
```

**47. Bounding and Reducing the Performance Gap of Open-Vocabulary Object Detection in High-Uncertainty Military Aerial Imagery,** ***SSRN 2026***
- Paper: https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7027103
- Code: None
- Note: This working paper studies uncertainty-related performance degradation in military aerial open-vocabulary detection. It is not yet an archival peer-reviewed publication.
```bibtex
@article{mencias7027103bounding,
  title={Bounding and Reducing the Performance Gap of Open-Vocabulary Object Detection in High-Uncertainty Military Aerial Imagery},
  author={Menc{\'\i}as, Ana and Llerena, Juan P and Usero, Luis and Patricio, Miguel {\'A}ngel},
  journal={Available at SSRN 7027103}
}
```

**48. Causal Distillation Prompt for Few-Shot Object Detection in Remote Sensing Images,** ***IEEE JSTARS 2026***
- Paper: https://doi.org/10.1109/JSTARS.2026.3677388
- Code: None
- Note: CDP-FSDet uses causal prompt distillation and pretrained semantic knowledge to improve novel-category few-shot remote sensing detection.
```bibtex
@article{zhao2026causal,
  title={Causal Distillation Prompt for Few-Shot Object Detection in Remote Sensing Images},
  author={Zhao, Jiaqi and Zhang, Yong and Zhou, Yong and Li, Yao and Du, Wen-liang and Yao, Rui and El Saddik, Abdulmotaleb},
  journal={IEEE Journal of Selected Topics in Applied Earth Observations and Remote Sensing},
  year={2026},
  publisher={IEEE}
}
```

**49. DisDop: Distillation with Domain Priors for Open-Vocabulary Aerial Object Detection,** ***arXiv 2026***
- Paper: https://arxiv.org/abs/2605.24639
- Code: Not publicly available.
- Note: DisDop distills vision-language knowledge with aerial-domain priors and is explicitly designed for open-vocabulary aerial object detection.
```bibtex
@article{xu2026disdop,
  title={DisDop: Distillation with Domain Priors for Open-Vocabulary Aerial Object Detection},
  author={Xu, Ruihao and Liu, Yong and Tang, Yansong and Bai, Sule and Ye, Xubing and Yu, Bingyao and Guo, Yutao and Lu, Jiwen and Zhou, Jie},
  journal={arXiv preprint arXiv:2605.24639},
  year={2026}
}
```

**50. DKARNet: Prompt-Guided Knowledge-Driven Multimodal Reasoning Network for UAV Object Detection,** ***IEEE JSTARS 2026***
- Paper: https://doi.org/10.1109/JSTARS.2026.3703922
- Code: None
- Note: DKARNet combines dynamic textual prompts, spatial-semantic knowledge graphs, and multimodal reasoning to improve object localization in cluttered UAV imagery.
```bibtex
@article{zhang2026dkarnet,
  title={DKARNet: Prompt-Guided Knowledge-Driven Multimodal Reasoning Network for UAV Object Detection},
  author={Zhang, Liujue and Zhu, Lili and Zhou, Gaozhi and Shen, Peng and Xu, Linrui and Hou, Dongyang},
  journal={IEEE Journal of Selected Topics in Applied Earth Observations and Remote Sensing},
  volume={19},
  year={2026},
  doi={10.1109/JSTARS.2026.3703922}
}
```

**51. Do Open-Vocabulary Detectors Transfer to Aerial Imagery? A Comparative Evaluation,** ***arXiv 2026***
- Paper: https://arxiv.org/abs/2601.22164
- Code: None
- Note: This evaluation study tests how well general-domain open-vocabulary detectors transfer to aerial imagery under strict zero-shot protocols.
```bibtex
@article{tsourveloudis2026open,
  title={Do Open-Vocabulary Detectors Transfer to Aerial Imagery? A Comparative Evaluation},
  author={Tsourveloudis, Christos},
  journal={arXiv preprint arXiv:2601.22164},
  year={2026}
}
```

**52. Dynamic Semantic Graph-Guided Cross-Modal Attention Network for Open-Vocabulary Object Detection in Aerial Images,** ***IEEE TGRS 2026***
- Paper: https://doi.org/10.1109/TGRS.2026.3690207
- Code: Not publicly available.
- Note: The method constructs dynamic text semantic graphs and bidirectional cross-modal attention for open-vocabulary aerial detection.
```bibtex
@article{li2026dynamic,
  title={Dynamic Semantic Graph-Guided Cross-Modal Attention Network for Open-Vocabulary Object Detection in Aerial Images},
  author={Li, Lingjun and Zhang, Xinxin and Feng, Xiaoxu and Guo, Yanbu and Liu, Shigang and Peng, Yali and Yao, Xiwen},
  journal={IEEE Transactions on Geoscience and Remote Sensing},
  volume={64},
  pages={4704012},
  year={2026},
  doi={10.1109/TGRS.2026.3690207}
}
```

**53. Exploiting Unlabeled Data with Multiple Expert Teachers for Open Vocabulary Aerial Object Detection and Its Orientation Adaptation,** ***IJCV 2026***
- Paper: https://link.springer.com/article/10.1007/s11263-026-02733-2
- Code: https://github.com/lizzy8587/CastDet
- Note: This journal extension of CastDet uses multiple expert teachers, unlabeled aerial data, and orientation adaptation for horizontal and oriented open-vocabulary aerial detection.
```bibtex
@article{li2026multiple,
  title={Exploiting Unlabeled Data with Multiple Expert Teachers for Open Vocabulary Aerial Object Detection and Its Orientation Adaptation},
  author={Li, Yan and Guo, Weiwei and Yang, Xue and Liao, Ning and Zhang, Shaofeng and Yu, Yi and Yu, Wenxian and Yan, Junchi},
  journal={International Journal of Computer Vision},
  year={2026},
  doi={10.1007/s11263-026-02733-2}
}
```

**54. KGCS: Zero-Annotation Expert-Knowledge Injection for Object Detection in Aerial Images,** ***IEEE TGRS 2026***
- Paper: https://doi.org/10.1109/TGRS.2026.3670221
- Code: https://github.com/HSH55/KGCS
- Note: KGCS injects expert knowledge into aerial object detection without additional manual annotations, using language or structured semantic guidance.
```bibtex
@article{hu2026kgcs,
  title={KGCS: Zero-Annotation Expert-Knowledge Injection for Object Detection in Aerial Images},
  author={Hu, Wei and Hu, Suhang and Ma, Fei and Zhao, Qihao and Zhang, Fan},
  journal={IEEE Transactions on Geoscience and Remote Sensing},
  year={2026},
  publisher={IEEE}
}
```

**55. Learning Instance-Level Knowledge With Image-Level Supervision for Open-Vocabulary Object Detection in Remote Sensing Images,** ***IEEE TGRS 2026***
- Paper: https://doi.org/10.1109/TGRS.2026.3699883
- Code: Not publicly available.
- Note: The work learns instance-level localization knowledge from image-level vision-language supervision and targets open-vocabulary remote sensing detection.
```bibtex
@article{li2026instance,
  title={Learning Instance-Level Knowledge With Image-Level Supervision for Open-Vocabulary Object Detection in Remote Sensing Images},
  author={Li, Yan and Bai, Yunpeng and Ma, Jiaman and Temirbayev, Amirkhan and Li, Ying and Shang, Changjing and Shen, Qiang},
  journal={IEEE Transactions on Geoscience and Remote Sensing},
  volume={64},
  year={2026},
  doi={10.1109/TGRS.2026.3699883}
}
```

**56. LOGOS: Language-Guided Oriented Object Detection in Aerial Scenes,** ***arXiv 2026***
- Paper: https://arxiv.org/abs/2607.08004
- Code: None
- Note: LOGOS formulates language-guided aerial detection with oriented bounding boxes, explicitly connecting natural-language semantics and arbitrary-orientation localization.
```bibtex
@article{nguyen2026logos,
  title={LOGOS: Language-guided Oriented Object Detection in Aerial Scenes},
  author={Nguyen, Trong-Thuan and Tran, Minh-Triet},
  journal={arXiv preprint arXiv:2607.08004},
  year={2026}
}
```

**57. Open-Text Aerial Detection: A Unified Framework for Aerial Visual Grounding and Detection,** ***arXiv 2026***
- Paper: https://arxiv.org/abs/2602.07827
- Code: None
- Note: This framework unifies aerial visual grounding and open-text object detection under a shared language-conditioned localization architecture.
```bibtex
@article{wei2026open,
  title={Open-Text Aerial Detection: A Unified Framework For Aerial Visual Grounding And Detection},
  author={Wei, Guoting and Yuan, Xia and Zhou, Yang and Jing, Haizhao and Liu, Yu and Qi, Xianbiao and Zhao, Chunxia and Zhang, Haokui and Xiao, Rong},
  journal={arXiv preprint arXiv:2602.07827},
  year={2026}
}
```

**58. Open-Vocabulary Object Detection for High-Resolution Remote Sensing Images,** ***CVIU 2026***
- Paper: https://doi.org/10.1016/j.cviu.2025.104566
- Code: Not publicly available.
- Note: This work is a dedicated open-vocabulary detector for high-resolution remote sensing imagery and uses vision-language semantic transfer to recognize novel categories.
```bibtex
@article{li2026openvocabulary,
  title={Open-Vocabulary Object Detection for High-Resolution Remote Sensing Images},
  author={Li, Huadong},
  journal={Computer Vision and Image Understanding},
  volume={263},
  pages={104566},
  year={2026},
  doi={10.1016/j.cviu.2025.104566}
}
```

**59. Relation-Prior-Guided Asymmetric Focal Loss for Open-Vocabulary Remote Sensing Object Detection,** ***IEEE GRSL 2026***
- Paper: https://ieeexplore.ieee.org/search/searchresult.jsp?newsearch=true&queryText=Relation-Prior-Guided%20Asymmetric%20Focal%20Loss%20for%20Open-Vocabulary%20Remote%20Sensing%20Object%20Detection
- Code: None
- Note: The method incorporates semantic relation priors into an asymmetric focal-loss design for open-vocabulary remote sensing detection. A stable DOI was not confirmed in this revision.
```bibtex
@article{wan2026relation,
  title={Relation-Prior-Guided Asymmetric Focal Loss for Open-Vocabulary Remote Sensing Object Detection},
  author={Wan, Jiao and Yang, Mingqiang and Liu, Bin and An, Xu},
  journal={IEEE Geoscience and Remote Sensing Letters},
  year={2026},
  publisher={IEEE}
}
```

**60. Semantic Contrastive Learning via VLM for Few-Shot Remote Sensing Object Detection,** ***Pattern Recognition 2026***
- Paper: https://doi.org/10.1016/j.patcog.2026.113465
- Code: Not publicly available.
- Note: The method uses vision-language-model semantics in a contrastive learning framework for few-shot remote sensing object detection.
```bibtex
@article{yan2026semantic,
  title={Semantic Contrastive Learning via VLM for Few-Shot Remote Sensing Object Detection},
  author={Yan, Bowei and Lang, Chunbo and Cheng, Gong},
  journal={Pattern Recognition},
  volume={178},
  pages={113465},
  year={2026},
  doi={10.1016/j.patcog.2026.113465}
}
```

**61. SLGNet: Synergizing Structural Priors and Language-Guided Modulation for Multimodal Object Detection,** ***arXiv 2026***
- Paper: https://arxiv.org/abs/2601.02249
- Code: None
- Note: SLGNet combines structural priors with language-guided feature modulation for multimodal remote sensing object detection.
```bibtex
@article{xiang2026slgnet,
  title={SLGNet: Synergizing Structural Priors and Language-Guided Modulation for Multimodal Object Detection},
  author={Xiang, Xiantai and Zhou, Guangyao and Wen, Zixiao and Li, Wenshuai and Niu, Ben and Wang, Feng and Huang, Lijia and Wang, Qiantong and Liu, Yuhan and Pan, Zongxu and others},
  journal={arXiv preprint arXiv:2601.02249},
  year={2026}
}
```

**62. Small Open-Vocabulary Object Detection from Drone Images Using OWL-ViT Combined with SAHI,** ***Journal of Computer Science and Cybernetics 2026***
- Paper: https://doi.org/10.15625/1813-9663/21899
- Code: None
- Note: This application-oriented study combines OWL-ViT with SAHI slicing to improve zero-shot detection of small objects in high-resolution drone imagery.
```bibtex
@article{nguyen2026small,
  title={Small open vocabulary object detection from drone images using OWL-VIT combined with SAHI},
  author={Nguyen, Nguyet and Tran, Cong and Pham, Cuong},
  year={2026}
}
```

**63. SOAR: Semi-Supervised Open-Vocabulary Aerial Object Detection via Dual-Aware Enhanced Prior Denoising,** ***AAAI 2026***
- Paper: https://doi.org/10.1609/aaai.v40i9.37671
- Code: None
- Note: SOAR combines semi-supervised learning, open-vocabulary semantics, and dual-aware prior denoising for aerial object detection.
```bibtex
@inproceedings{liu2026soar,
  title={SOAR: Semi-Supervised Open-Vocabulary Aerial Object Detection via Dual-Aware Enhanced Prior Denoising},
  author={Liu, Xu and Huang, Yihong and Zhang, Dan and Li, Lingling and Sun, Long and Jiao, Licheng},
  booktitle={Proceedings of the AAAI Conference on Artificial Intelligence},
  volume={40},
  number={9},
  pages={7332--7340},
  year={2026}
}
```

**64. Synergistic Quality-Aware Proposal Network for Open-Vocabulary Object Detection in Aerial Images,** ***SPIE PRIA Proceedings 2026***
- Paper: https://doi.org/10.1117/12.3111355
- Code: None
- Note: SQAPN improves the quality and semantic alignment of aerial object proposals for open-vocabulary detection. The conference is titled PRIA 2025, while the proceedings record is dated 2026.
```bibtex
@inproceedings{huang2026synergistic,
  title={Synergistic quality-aware proposal network for open-vocabulary object detection in aerial images},
  author={Huang, Min and Li, Wei and Li, Lingjun and Zhang, Xinxin and Li, Pu and Zhang, Shizheng},
  booktitle={International Conference on Pattern Recognition and Image Analysis (PRIA 2025)},
  volume={14172},
  pages={18--24},
  year={2026},
  organization={SPIE}
}
```

**65. TGCADNet: Text-Guided Context-Aware Detection via CLIP for Small Objects in UAV Scenes,** ***IEEE TCSVT 2026***
- Paper: https://doi.org/10.1109/TCSVT.2026.3662475
- Code: None
- Note: TGCADNet uses CLIP-generated text features to guide scene-level context extraction and local-context filtering, improving small-object detection in UAV and aerial scenes.
```bibtex
@article{sun2026tgcadnet,
  title={TGCADNet: Text-Guided Context-Aware Detection via CLIP for Small Objects in UAV Scenes},
  author={Sun, Fengqian and Cheng, Deqiang and Zheng, Ping and Song, Tianshu and Chen, Liangliang and Kou, Qiqi},
  journal={IEEE Transactions on Circuits and Systems for Video Technology},
  volume={36},
  number={6},
  pages={7846--7859},
  year={2026},
  doi={10.1109/TCSVT.2026.3662475}
}
```

**66. Two-Stage Fine-Tuning of Large Vision-Language Models with Hierarchical Prompting for Few-Shot Object Detection in Remote Sensing Images,** ***Remote Sensing 2026***
- Paper: https://doi.org/10.3390/rs18020266
- Code: Not publicly available.
- Note: This work adapts a large vision-language model through hierarchical language prompting and two-stage fine-tuning for few-shot remote sensing object detection.
```bibtex
@article{shi2026twostage,
  title={Two-Stage Fine-Tuning of Large Vision-Language Models with Hierarchical Prompting for Few-Shot Object Detection in Remote Sensing Images},
  author={Shi, Yongqi and Yang, Ruopeng and Yin, Changsheng and Lu, Yiwei and Huang, Bo and Tao, Yu and Zhong, Yihao},
  journal={Remote Sensing},
  volume={18},
  number={2},
  pages={266},
  year={2026},
  doi={10.3390/rs18020266}
}
```

**67. Unconstrained Feature Enhancement Text-Guided Few-Shot Remote Sensing Image Object Detector,** ***IEEE TGRS 2026***
- Paper: https://doi.org/10.1109/TGRS.2025.3645347
- Code: Not publicly available.
- Note: UFEDet uses text-guided shared and specific feature enhancement to reduce category confusion in few-shot remote sensing object detection.
```bibtex
@article{shang2026ufedet,
  title={Unconstrained Feature Enhancement Text-Guided Few-Shot Remote Sensing Image Object Detector},
  author={Shang, Xiping and Zhao, Wei and Chen, Haoxiang and Fan, Xudong and Li, Nannan and Li, D. and Lv, J. and Zhang, Rufei},
  journal={IEEE Transactions on Geoscience and Remote Sensing},
  volume={64},
  year={2026},
  doi={10.1109/TGRS.2025.3645347}
}
```

**68. VK-Det: Visual Knowledge Guided Prototype Learning for Open-Vocabulary Aerial Object Detection,** ***AAAI 2026***
- Paper: https://ojs.aaai.org/index.php/AAAI/article/view/38174
- Code: Not publicly available.
- Note: VK-Det uses visual knowledge-guided prototype learning for aerial open-vocabulary detection and explicitly evaluates base-to-novel category transfer.
```bibtex
@inproceedings{yao2026vkdet,
  title={VK-Det: Visual Knowledge Guided Prototype Learning for Open-Vocabulary Aerial Object Detection},
  author={Yao, Jianhang and Zheng, Yongbin and Lu, Siqi and Xu, Wanying and Sun, Peng},
  booktitle={Proceedings of the AAAI Conference on Artificial Intelligence},
  pages={11875--11882},
  year={2026}
}
```

**69. VLM4RSDet: Collaborative Optimization with Vision-Language Model for Enhancing Remote Sensing Object Detection,** ***CVPR 2026***
- Paper: https://openaccess.thecvf.com/content/CVPR2026/html/Shi_VLM4RSDet_Collaborative_Optimization_with_Vision-Language_Model_for_Enhancing_Remote_Sensing_CVPR_2026_paper.html
- Code: https://github.com/cszzshi/VLM4RSDet
- Note: VLM4RSDet collaboratively optimizes a remote sensing detector and a vision-language model to improve category semantics and localization.
```bibtex
@inproceedings{shi2026vlm4rsdet,
  title={VLM4RSDet: Collaborative Optimization with Vision-Language Model for Enhancing Remote Sensing Object Detection},
  author={Shi, Shuohao and Fang, Qiang and Xu, Xin},
  booktitle={Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition},
  pages={18450--18460},
  year={2026}
}
```
