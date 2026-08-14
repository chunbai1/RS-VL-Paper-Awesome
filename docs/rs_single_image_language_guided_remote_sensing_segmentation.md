# Language-Guided Remote Sensing Image Segmentation Papers

> Updated on 2026-07-30.  
> The papers are arranged in one chronological sequence without task-based categories. Within the same publication year, records are ordered alphabetically by title.  
> The list includes open-vocabulary, zero-shot, training-free, vision-language-enhanced, instance, panoptic, instruction-oriented, reasoning, and pixel-level remote sensing segmentation works.

## Record Summary

- Total unique records: **71**
- 2023: **1**
- 2024: **7**
- 2025: **27**
- 2026: **36**
- Four new unique papers were added in this revision.
- The 2024 arXiv title “Open-Vocabulary Remote Sensing Image Semantic Segmentation” was merged with its final TGRS publication instead of being counted twice.

## Chronological List

**1. Toward Open-World Semantic Segmentation of Remote Sensing Images,** ***IEEE IGARSS 2023***
- Paper: https://doi.org/10.1109/IGARSS52108.2023.10281814
- Code: None
- Note: This early remote-sensing open-world segmentation work aligns textual descriptions with visual features at pixel and image levels to support segmentation beyond a fixed closed class set. It predates the recent CLIP-centered OVSS wave.
```bibtex
@inproceedings{chen2023toward,
  title={Toward Open-World Semantic Segmentation of Remote Sensing Images},
  author={Chen, Yuxing and Bruzzone, Lorenzo},
  booktitle={IGARSS 2023--2023 IEEE International Geoscience and Remote Sensing Symposium},
  pages={5045--5048},
  year={2023},
  organization={IEEE},
  doi={10.1109/IGARSS52108.2023.10281814}
}
```

**2. CPSeg: Finer-Grained Image Semantic Segmentation via Chain-of-Thought Language Prompting,** ***WACV 2024***
- Paper: https://openaccess.thecvf.com/content/WACV2024/html/Li_CPSeg_Finer-Grained_Image_Semantic_Segmentation_via_Chain-of-Thought_Language_Prompting_WACV_2024_paper.html
- Code: None
- Note: Uses chain-of-thought language prompting to obtain finer-grained semantic concepts. It is a general segmentation method with remote sensing/flood imagery evaluation rather than a dedicated remote sensing-only method.
```bibtex
@inproceedings{li2024cpseg,
  title={Cpseg: Finer-grained image semantic segmentation via chain-of-thought language prompting},
  author={Li, Lei},
  booktitle={Proceedings of the IEEE/CVF Winter Conference on Applications of Computer Vision},
  pages={513--522},
  year={2024}
}
```

**3. MetaSegNet: Metadata-Collaborative Vision-Language Representation Learning for Semantic Segmentation of Remote Sensing Images,** ***IEEE TGRS 2024***
- Paper: https://doi.org/10.1109/TGRS.2024.3477548
- Code: Not publicly available.
- Note: MetaSegNet converts geographic metadata into text prompts and performs cross-modal fusion. It is language-guided and reports zero-shot generalization, but its primary formulation is not a standard open-vocabulary class-discovery benchmark.
```bibtex
@article{wang2024metasegnet,
  title={MetaSegNet: Metadata-Collaborative Vision-Language Representation Learning for Semantic Segmentation of Remote Sensing Images},
  author={Wang, Libo and Dong, Sijun and Chen, Ying and Meng, Xiaoliang and Fang, Shenghui and Fei, Songlin},
  journal={IEEE Transactions on Geoscience and Remote Sensing},
  volume={62},
  pages={1--11},
  year={2024},
  doi={10.1109/TGRS.2024.3477548}
}
```

**4. Open-Vocabulary Segmentation for Remote Sensing,** ***IEEE MIT URTC 2024***
- Paper: https://doi.org/10.1109/URTC65039.2024.10937569
- Code: None
- Note: This conference paper studies zero-shot segmentation of satellite imagery using natural-language descriptions of unseen classes and combines remote-sensing vision-language representations with dense segmentation architectures.
```bibtex
@inproceedings{gunda2024openvocabulary,
  title={Open-Vocabulary Segmentation for Remote Sensing},
  author={Gunda, Vipin and Klenke, JT and Mehta, Arjun},
  booktitle={2024 IEEE MIT Undergraduate Research Technology Conference (URTC)},
  pages={109--113},
  year={2024},
  organization={IEEE},
  doi={10.1109/URTC65039.2024.10937569}
}
```

**5. Practical Techniques for Vision-Language Segmentation Model in Remote Sensing,** ***ISPRS Archives 2024***
- Paper: https://isprs-archives.copernicus.org/articles/XLVIII-2-2024/203/2024/
- Code: Not publicly available.
- Note: The method studies vision-language segmentation for remote-sensing imagery and therefore satisfies the strict language-participation requirement, although it is not a large open-vocabulary benchmark paper.
```bibtex
@article{lin2024practical,
  title={Practical Techniques for Vision-Language Segmentation Model in Remote Sensing},
  author={Lin, Yuting and Suzuki, Kumiko and Sogo, Shinichiro},
  journal={The International Archives of the Photogrammetry, Remote Sensing and Spatial Information Sciences},
  volume={XLVIII-2-2024},
  pages={203--210},
  year={2024},
  doi={10.5194/isprs-archives-XLVIII-2-2024-203-2024}
}
```

**6. SegCLIP: Multimodal Visual-Language and Prompt Learning for High-Resolution Remote Sensing Semantic Segmentation,** ***IEEE TGRS 2024***
- Paper: https://doi.org/10.1109/TGRS.2024.3487576
- Code: Not publicly available.
- Note: This remote-sensing SegCLIP uses linguistic descriptions to guide a closed-set high-resolution semantic segmentation model. It must not be confused with the general-domain ICLR 2023 method with the same acronym.
```bibtex
@article{zhang2024segcliprs,
  title={SegCLIP: Multimodal Visual-Language and Prompt Learning for High-Resolution Remote Sensing Semantic Segmentation},
  author={Zhang, Shijie and Zhang, Bin and Wu, Yuntao and Zhou, Huabing and Jiang, Junjun and Ma, Jiayi},
  journal={IEEE Transactions on Geoscience and Remote Sensing},
  volume={62},
  year={2024},
  doi={10.1109/TGRS.2024.3487576}
}
```

**7. Text2Seg: Zero-Shot Remote Sensing Image Semantic Segmentation via Text-Guided Visual Foundation Models,** ***GeoAI 2024***
- Paper: https://arxiv.org/abs/2304.10597
- Code: https://github.com/Douglas2Code/Text2Seg
- Note: Text2Seg explicitly converts class text into pixel-level remote-sensing masks and evaluates zero-shot semantic segmentation. The earlier arXiv title without “Zero-shot” refers to the same work and is merged here.
```bibtex
@inproceedings{zhang2024text2seg,
  title={Text2Seg: Zero-Shot Remote Sensing Image Semantic Segmentation via Text-Guided Visual Foundation Models},
  author={Zhang, Jielu and Zhou, Zhongliang and Mai, Gengchen and Hu, Mengxuan and Guan, Zihan and Li, Sheng and Mu, Lan},
  booktitle={Proceedings of the ACM SIGSPATIAL International Workshop on GeoAI},
  year={2024}
}
```

**8. Training-Free Open-Vocabulary Segmentation of Aerial Drone Images Using Foundation Models,** ***IEEE ICCP 2024***
- Paper: https://doi.org/10.1109/ICCP63557.2024.10793014
- Code: None
- Note: This work combines Grounding DINO, SAM, CLIP, and depth foundation models to produce training-free semantic and panoptic annotations for high-resolution UAV imagery.
```bibtex
@inproceedings{morar2024trainingfree,
  title={Training-Free Open-Vocabulary Segmentation of Aerial Drone Images Using Foundation Models},
  author={Morar, Oana and Petrovai, Andra},
  booktitle={2024 IEEE 20th International Conference on Intelligent Computer Communication and Processing (ICCP)},
  pages={1--9},
  year={2024},
  organization={IEEE},
  doi={10.1109/ICCP63557.2024.10793014}
}
```

**9. BlabberSeg: Real-Time Embedded Open-Vocabulary Aerial Segmentation,** ***arxiv 2024***
- Paper:
- Code:
```bibtex
@article{bong2024blabberseg,
  title={BlabberSeg: Real-Time Embedded Open-Vocabulary Aerial Segmentation},
  author={Bong, Haechan Mark and de Azambuja, Ricardo and Beltrame, Giovanni},
  journal={arXiv preprint arXiv:2410.12979},
  year={2024}
}
```

**10. AeriaICLIP: Lightweight Open-Vocabulary Segmentation for UAV-Based Aerial Images,** ***CCC 2025***
- Paper: https://doi.org/10.23919/CCC64809.2025.11179646
- Code: None
- Note: A lightweight UAV-oriented open-vocabulary segmentation method that transfers CLIP-aligned semantics to aerial imagery and targets efficient deployment.
```bibtex
@inproceedings{jia2025aeriaiclip,
  title={AeriaICLIP: Lightweight Open-Vocabulary Segmentation for UAV-Based Aerial Images},
  author={Jia, Puyang and Gao, Yan and Li, Weixing and Gao, Qi and Pan, Feng},
  booktitle={2025 44th Chinese Control Conference (CCC)},
  pages={8193--8198},
  year={2025},
  organization={IEEE}
}
```

**11. AerOSeg: Harnessing SAM for Open-Vocabulary Segmentation in Remote Sensing Images,** ***CVPR Workshops 2025***
- Paper: https://openaccess.thecvf.com/content/CVPR2025W/EarthVision/html/Dutta_AerOSeg_Harnessing_SAM_for_Open-Vocabulary_Segmentation_in_Remote_Sensing_Images_CVPRW_2025_paper.html
- Code: Not publicly available.
- Note: AerOSeg combines language-aligned semantic knowledge with SAM masks for remote-sensing open-vocabulary segmentation. It is distinct from SAM-only prompt segmentation.
```bibtex
@inproceedings{dutta2025aeroseg,
  title={AerOSeg: Harnessing SAM for Open-Vocabulary Segmentation in Remote Sensing Images},
  author={Dutta, Saikat and Vasim, Akhil and Gole, Siddhant and Rezatofighi, Hamid and Banerjee, Biplab},
  booktitle={Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition Workshops},
  year={2025}
}
```

**12. Annotation-Free Open-Vocabulary Segmentation for Remote-Sensing Images,** ***arXiv 2025***
- Paper: https://arxiv.org/abs/2508.18067
- Code: https://github.com/earth-insights/SegEarth-OV-2
- Note: This work removes dense semantic annotation from open-vocabulary remote-sensing segmentation and remains explicitly language aligned.
```bibtex
@article{li2025segearthov2,
  title={Annotation-Free Open-Vocabulary Segmentation for Remote-Sensing Images},
  author={Li, Kaiyu and Cao, Xiangyong and Liu, Ruixun and Wang, Shihong and Jiang, Zixuan and Wang, Zhi and Meng, Deyu},
  journal={arXiv preprint arXiv:2508.18067},
  year={2025}
}
```

**13. Bridging Vision Foundation and Vision-Language Models for Open-Vocabulary Semantic Segmentation of UAV Imagery,** ***Remote Sensing 2025***
- Paper: https://doi.org/10.3390/rs17223704
- Code: None
- Note: HOSU transfers DINOv2's fine-grained spatial priors into CLIP through distribution-aware fine-tuning, text-guided multi-level regularization, and masked feature consistency, improving open-vocabulary segmentation of small and spatially complex objects in UAV imagery.
```bibtex
@article{li2025bridging,
  title={Bridging Vision Foundation and Vision--Language Models for Open-Vocabulary Semantic Segmentation of UAV Imagery},
  author={Li, Fan and Zhang, Zhaoxiang and Wang, Xuanbin and Wang, Xuan and Xu, Yuelei},
  journal={Remote Sensing},
  volume={17},
  number={22},
  pages={3704},
  year={2025},
  doi={10.3390/rs17223704}
}
```

**14. Direct Segment Anything Model-Remote Sensing: A Vision-Language Foundation Model for Semantic Edge Detection in Remote Sensing Imagery,** ***Web Intelligence 2025***
- Paper: https://doi.org/10.1177/24056456251356195
- Code: None
- Note: A vision-language foundation model for semantic edge detection rather than conventional region segmentation; it is retained as a closely related language-guided dense-prediction work.
```bibtex
@inproceedings{miao2025direct,
  title={Direct Segment Anything Model-Remote Sensing: A Vision-language Foundation Model for Semantic Edge Detection in Remote Sensing Imagery},
  author={Miao, Shiyu},
  booktitle={Web Intelligence},
  volume={23},
  number={4},
  pages={529--542},
  year={2025},
  organization={SAGE Publications Sage UK: London, England}
}
```

**15. Expanding Open-Vocabulary Understanding for UAV Aerial Imagery: A Vision-Language Framework to Semantic Segmentation,** ***Drones 2025***
- Paper: https://doi.org/10.3390/drones9020155
- Code: None
- Note: Develops a vision-language semantic segmentation framework tailored to UAV aerial imagery and unseen categories.
```bibtex
@article{huang2025expanding,
  title={Expanding open-vocabulary understanding for uav aerial imagery: A vision--language framework to semantic segmentation},
  author={Huang, Bangju and Li, Junhui and Luan, Wuyang and Tan, Jintao and Li, Chenglong and Huang, Longyang},
  journal={Drones},
  volume={9},
  number={2},
  pages={155},
  year={2025},
  publisher={MDPI}
}
```

**16. FarmSeg_VLM: A Farmland Remote Sensing Image Segmentation Method Considering Vision-Language Alignment,** ***ISPRS JPRS 2025***
- Paper: https://doi.org/10.1016/j.isprsjprs.2025.05.010
- Code: Not publicly available.
- Note: FarmSeg_VLM explicitly aligns farmland imagery and textual knowledge for semantic segmentation. It is retained as a language-guided domain-specific method.
```bibtex
@article{wu2025farmsegvlm,
  title={FarmSeg_VLM: A Farmland Remote Sensing Image Segmentation Method Considering Vision-Language Alignment},
  author={Wu, Haiyang and Mu, Weiliang and Zhong, Dandan and Du, Zhuofei and Li, Haifeng and Tao, Chao},
  journal={ISPRS Journal of Photogrammetry and Remote Sensing},
  volume={225},
  pages={423--439},
  year={2025},
  doi={10.1016/j.isprsjprs.2025.05.010}
}
```

**17. FreeMix: Open-Vocabulary Domain Generalization of Remote-Sensing Images for Semantic Segmentation,** ***Remote Sensing 2025***
- Paper: https://www.mdpi.com/2072-4292/17/8/1357
- Code: https://github.com/GoldfishFive/FreeMix
- Note: FreeMix studies open-vocabulary semantic segmentation under domain shift. It is retained because category text and vision-language representations are central to generalization.
```bibtex
@article{wu2025freemix,
  title={FreeMix: Open-Vocabulary Domain Generalization of Remote-Sensing Images for Semantic Segmentation},
  author={Wu, J. and Shi, J. and Zhao, Z. and Liu, Z. and Zhi, R.},
  journal={Remote Sensing},
  volume={17},
  number={8},
  pages={1357},
  year={2025},
  doi={10.3390/rs17081357}
}
```

**18. FSVLM: A Vision-Language Model for Remote Sensing Farmland Segmentation,** ***IEEE TGRS 2025***
- Paper: https://doi.org/10.1109/TGRS.2025.3532960
- Code: https://github.com/WithoutOcean/FSVLM-A-Vision-Language-Model-for-Remote-Sensing-Farmland-Segmentation
- Note: FSVLM uses textual farmland descriptions to improve pixel-level farmland extraction. It is language-guided but application-specific and primarily closed-set.
```bibtex
@article{wu2025fsvlm,
  title={FSVLM: A Vision-Language Model for Remote Sensing Farmland Segmentation},
  author={Wu, Haiyang and Du, Zhuofei and Zhong, Dandan and Wang, Yuze and Tao, Chao},
  journal={IEEE Transactions on Geoscience and Remote Sensing},
  volume={63},
  pages={1--13},
  year={2025},
  doi={10.1109/TGRS.2025.3532960}
}
```

**19. GeoMag: A Vision-Language Model for Pixel-Level Fine-Grained Remote Sensing Image Parsing,** ***ACM Multimedia 2025***
- Paper: https://doi.org/10.1145/3746027.3754559
- Code: None
- Note: GeoMag performs fine-grained pixel-level remote sensing parsing with language-conditioned category understanding.
```bibtex
@inproceedings{ma2025geomag,
  title={Geomag: A vision-language model for pixel-level fine-grained remote sensing image parsing},
  author={Ma, Xianzhi and Li, Jianhui and Pei, Changhua and Liu, Hao},
  booktitle={Proceedings of the 33rd ACM International Conference on Multimedia},
  pages={5441--5450},
  year={2025}
}
```

**20. GeoPix: A Multimodal Large Language Model for Pixel-Level Image Understanding in Remote Sensing,** ***IEEE GRSM 2025***
- Paper: https://doi.org/10.1109/MGRS.2025.3560293
- Code: https://github.com/Norman-Ou/GeoPix
- Note: GeoPix supports pixel-level grounded dialogue and segmentation in remote sensing through a multimodal large language model.
```bibtex
@article{ou2025geopix,
  title={GeoPix: A multimodal large language model for pixel-level image understanding in remote sensing},
  author={Ou, Ruizhe and Hu, Yuan and Zhang, Fan and Chen, Jiaxin and Liu, Yu},
  journal={IEEE Geoscience and Remote Sensing Magazine},
  year={2025},
  publisher={IEEE}
}
```

**21. GeoPixel: Pixel Grounding Large Multimodal Model in Remote Sensing,** ***ICML 2025***
- Paper: https://proceedings.mlr.press/v267/shabbir25a.html
- Code: https://github.com/mbzuai-oryx/GeoPixel
- Note: GeoPixel is a high-resolution remote-sensing large multimodal model that accepts natural-language queries and produces interleaved pixel masks, supporting both single-target and multi-target grounding.
```bibtex
@inproceedings{shabbir2025geopixel,
  title={GeoPixel: Pixel Grounding Large Multimodal Model in Remote Sensing},
  author={Shabbir, Akashah and Zumri, Mohammed and Bennamoun, Mohammed and Khan, Fahad Shahbaz and Khan, Salman},
  booktitle={Proceedings of the 42nd International Conference on Machine Learning},
  series={Proceedings of Machine Learning Research},
  volume={267},
  pages={54095--54111},
  year={2025},
  publisher={PMLR}
}
```

**22. InstructSAM: A Training-Free Framework for Instruction-Oriented Remote Sensing Object Recognition,** ***arXiv 2025***
- Paper: https://arxiv.org/abs/2505.15818
- Code: Not publicly available.
- Note: InstructSAM includes instruction-oriented segmentation in the InstructCDS suite and handles implicit, open-ended, and open-subclass instructions. It is broader than ordinary semantic segmentation.
```bibtex
@article{zheng2025instructsam,
  title={InstructSAM: A Training-Free Framework for Instruction-Oriented Remote Sensing Object Recognition},
  author={Zheng, Yijie and Wu, Weijie and Li, Qingyun and Wang, Xuehui and Zhou, Xu and Ren, Aiai and Shen, Jun and Zhao, Long and Li, Guoqing and Yang, Xue},
  journal={arXiv preprint arXiv:2505.15818},
  year={2025}
}
```

**23. Large Multimodal Model for Open Vocabulary Semantic Segmentation of Remote Sensing Images,** ***European Journal of Remote Sensing 2025***
- Paper: https://www.tandfonline.com/doi/full/10.1080/22797254.2024.2447344
- Code: Not publicly available.
- Note: This work uses a large multimodal model for language-conditioned open-vocabulary masks. Its implicit-instruction experiments are cross-referenced in the reasoning-segmentation section rather than mixed with ordinary class-prompt evaluation.
```bibtex
@article{liu2025large,
  title={Large Multimodal Model for Open Vocabulary Semantic Segmentation of Remote Sensing Images},
  author={Liu, Bing and Chen, X. and Yu, A. and Feng, F. and Yue, J. and Yu, X.},
  journal={European Journal of Remote Sensing},
  year={2025},
  doi={10.1080/22797254.2024.2447344}
}
```

**24. Learning Transferable Land Cover Semantics for Open Vocabulary Interactions with Remote Sensing Images,** ***ISPRS JPRS 2025***
- Paper: https://doi.org/10.1016/j.isprsjprs.2025.01.006
- Code: https://github.com/eceo-epfl/RS-OVSS
- Note: The TACOSS framework learns transferable language-aligned land-cover semantics for open-vocabulary interaction and pixel-level segmentation.
```bibtex
@article{zermatten2025learning,
  title={Learning Transferable Land Cover Semantics for Open Vocabulary Interactions with Remote Sensing Images},
  author={Zermatten, Val{\'e}rie and Castillo-Navarro, Javiera and Marcos, Diego and Tuia, Devis},
  journal={ISPRS Journal of Photogrammetry and Remote Sensing},
  volume={220},
  pages={621--636},
  year={2025},
  doi={10.1016/j.isprsjprs.2025.01.006}
}
```

**25. Open-Vocabulary High-Resolution Remote Sensing Image Semantic Segmentation,** ***IEEE TGRS 2025***
- Paper: https://doi.org/10.1109/TGRS.2025.3612893
- Code: https://github.com/caoql98/OVRS
- Note: This work develops a remote-sensing-specific open-vocabulary segmentation framework with rotation-aggregative similarity computation and multi-scale refinement. The earlier arXiv version is titled “Open-Vocabulary Remote Sensing Image Semantic Segmentation” (arXiv:2409.07683); both titles refer to the same Cao et al. work and are therefore retained as one record.
```bibtex
@article{cao2025open,
  title={Open-Vocabulary High-Resolution Remote Sensing Image Semantic Segmentation},
  author={Cao, Qinglong and Chen, Yuntian and Ma, Chao and Yang, Xiaokang},
  journal={IEEE Transactions on Geoscience and Remote Sensing},
  volume={63},
  year={2025},
  doi={10.1109/TGRS.2025.3612893}
}
```

**26. Open-Vocabulary Semantic Segmentation for Remote Sensing Imagery via Dual-Stream Feature Extraction and Category-Adaptive Refinement,** ***Preprints 2025***
- Paper: https://doi.org/10.20944/preprints202511.0513.v1
- Code: None
- Note: A preprint using dual-stream visual-semantic feature extraction and category-adaptive refinement for remote sensing open-vocabulary segmentation.
```bibtex
@article{yuan2025open,
  title={Open-Vocabulary Semantic Segmentation for Remote Sensing Imagery via Dual-Stream Feature Extraction and Category-Adaptive Refinement},
  author={Yuan, Shulin and He, Bowen},
  year={2025},
  publisher={Preprints}
}
```

**27. Open-Vocabulary Semantic Segmentation in Remote Sensing via Hierarchical Attention Masking and Model Composition,** ***BMVC Workshop 2025 / arXiv 2026***
- Paper: https://arxiv.org/abs/2602.23869
- Code: Not publicly available.
- Note: ReSeg-CLIP is training-free and explicitly composes language-aligned models for remote-sensing open-vocabulary masks.
```bibtex
@article{heidarianbaei2026resegclip,
  title={Open-Vocabulary Semantic Segmentation in Remote Sensing via Hierarchical Attention Masking and Model Composition},
  author={Heidarianbaei, Mohammadreza and Dorozynski, Mareike and Kanyamahanga, Hubert and Mehltretter, Max and Rottensteiner, Franz},
  journal={arXiv preprint arXiv:2602.23869},
  year={2026}
}
```

**28. SCORE: Scene Context Matters in Open-Vocabulary Remote Sensing Instance Segmentation,** ***ICCV 2025***
- Paper: https://openaccess.thecvf.com/content/ICCV2025/html/Huang_SCORE_Scene_Context_Matters_in_Open-Vocabulary_Remote_Sensing_Instance_Segmentation_ICCV_2025_paper.html
- Code: https://github.com/HuangShiqi128/SCORE
- Note: SCORE is kept in a separate instance-segmentation subsection because it predicts individual object masks using language-aligned open-vocabulary semantics.
```bibtex
@inproceedings{huang2025score,
  title={SCORE: Scene Context Matters in Open-Vocabulary Remote Sensing Instance Segmentation},
  author={Huang, Shiqi and He, Shuting and Qin, Huaiyuan and Wen, Bihan},
  booktitle={Proceedings of the IEEE/CVF International Conference on Computer Vision},
  pages={12559--12569},
  year={2025}
}
```

**29. SegEarth-OV3: Exploring SAM 3 for Open-Vocabulary Semantic Segmentation in Remote Sensing Images,** ***arXiv 2025, revised 2026***
- Paper: https://arxiv.org/abs/2512.08730
- Code: https://github.com/earth-insights/SegEarth-OV-3
- Note: SegEarth-OV3 studies SAM 3 concept prompting and remote-sensing-specific refinement for open-vocabulary semantic segmentation.
```bibtex
@article{li2025segearthov3,
  title={SegEarth-OV3: Exploring SAM 3 for Open-Vocabulary Semantic Segmentation in Remote Sensing Images},
  author={Li, Kaiyu and Zhang, Shengqi and Wang, Yujie and Deng, Yupeng and Wang, Zhi and Meng, Deyu and Cao, Xiangyong},
  journal={arXiv preprint arXiv:2512.08730},
  year={2025}
}
```

**30. SegEarth-OV: Towards Training-Free Open-Vocabulary Segmentation for Remote Sensing Images,** ***CVPR 2025***
- Paper: https://openaccess.thecvf.com/content/CVPR2025/html/Li_SegEarth-OV_Towards_Training-Free_Open-Vocabulary_Segmentation_for_Remote_Sensing_Images_CVPR_2025_paper.html
- Code: https://github.com/likyoo/SegEarth-OV
- Note: SegEarth-OV is a training-free open-vocabulary semantic segmentation framework based on vision-language features and remote-sensing-specific spatial refinement.
```bibtex
@inproceedings{li2025segearthov,
  title={SegEarth-OV: Towards Training-Free Open-Vocabulary Segmentation for Remote Sensing Images},
  author={Li, Kaiyu and Liu, Ruixun and Cao, Xiangyong and Bai, Xueru and Zhou, Feng and Meng, Deyu and Wang, Zhi},
  booktitle={Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition},
  pages={10545--10556},
  year={2025}
}
```

**31. Soft-Guided Open-Vocabulary Semantic Segmentation of Remote Sensing Images,** ***IEEE TGRS 2025***
- Paper: https://doi.org/10.1109/TGRS.2025.3628336
- Code: Not publicly available.
- Note: The method explicitly uses soft language guidance to improve open-vocabulary pixel classification and boundary refinement in remote-sensing imagery.
```bibtex
@article{an2025softguided,
  title={Soft-Guided Open-Vocabulary Semantic Segmentation of Remote Sensing Images},
  author={An, Ke and Wang, Yupei and Chen, Liang},
  journal={IEEE Transactions on Geoscience and Remote Sensing},
  volume={63},
  pages={1--16},
  year={2025},
  doi={10.1109/TGRS.2025.3628336}
}
```

**32. Text-to-Image Activation for Open-Vocabulary Semantic Segmentation in Remote Sensing,** ***IEEE TGRS 2025***
- Paper: https://doi.org/10.1109/TGRS.2025.3619504
- Code: None
- Note: Activates image features from textual category representations to improve open-vocabulary pixel classification in remote sensing imagery.
```bibtex
@article{wang2025text,
  title={Text-to-Image Activation for Open-Vocabulary Semantic Segmentation in Remote Sensing},
  author={Wang, Wenzhen and Xiao, Aoran and He, Wei and Zhu, Hongyuan and Xiao, Liang},
  journal={IEEE Transactions on Geoscience and Remote Sensing},
  year={2025},
  publisher={IEEE}
}
```

**33. Toward High-Resolution UAV Imagery Open-Vocabulary Semantic Segmentation,** ***Drones 2025***
- Paper: https://www.mdpi.com/2504-446X/9/7/470
- Code: Not publicly available.
- Note: This paper targets high-resolution UAV imagery and uses language-aligned open-vocabulary representations for dense semantic prediction.
```bibtex
@article{chen2025toward,
  title={Toward High-Resolution UAV Imagery Open-Vocabulary Semantic Segmentation},
  author={Chen, Zimo and Xie, Yuxiang and Wei, Yingmei},
  journal={Drones},
  volume={9},
  number={7},
  pages={470},
  year={2025},
  doi={10.3390/drones9070470}
}
```

**34. Towards Open-Vocabulary Remote Sensing Image Semantic Segmentation,** ***AAAI 2025***
- Paper: https://ojs.aaai.org/index.php/AAAI/article/view/33022
- Code: https://github.com/yecy749/GSNet
- Note: GSNet is a dedicated open-vocabulary remote-sensing semantic segmentation method. Class-language embeddings are used to recognize categories beyond the supervised label set.
```bibtex
@inproceedings{ye2025gsnet,
  title={Towards Open-Vocabulary Remote Sensing Image Semantic Segmentation},
  author={Ye, Chengyang and Zhuge, Yunzhi and Zhang, Pingping},
  booktitle={Proceedings of the AAAI Conference on Artificial Intelligence},
  year={2025}
}
```

**35. TPOV-Seg: Textually Enhanced Prompt Tuning of Vision-Language Models for Open-Vocabulary Remote Sensing Semantic Segmentation,** ***IEEE TGRS 2025***
- Paper: https://doi.org/10.1109/TGRS.2025.3624767
- Code: Not publicly available.
- Note: TPOV-Seg explicitly tunes textual prompts of a vision-language model for open-vocabulary remote-sensing semantic segmentation.
```bibtex
@article{zhang2025tpovseg,
  title={TPOV-Seg: Textually Enhanced Prompt Tuning of Vision-Language Models for Open-Vocabulary Remote Sensing Semantic Segmentation},
  author={Zhang, Xiaokang and Zhou, Chufeng and Huang, Jianzhong and Zhang, Lefei},
  journal={IEEE Transactions on Geoscience and Remote Sensing},
  volume={63},
  year={2025},
  doi={10.1109/TGRS.2025.3624767}
}
```

**36. ZoRI: Towards Discriminative Zero-Shot Remote Sensing Instance Segmentation,** ***AAAI 2025***
- Paper: https://ojs.aaai.org/index.php/AAAI/article/view/33023
- Code: https://github.com/HuangShiqi128/ZoRI
- Note: ZoRI is zero-shot instance segmentation rather than semantic segmentation. It uses class-language representations and predicts instance-level masks.
```bibtex
@inproceedings{huang2025zori,
  title={ZoRI: Towards Discriminative Zero-Shot Remote Sensing Instance Segmentation},
  author={Huang, Shiqi and He, Shuting and Wen, Bihan},
  booktitle={Proceedings of the AAAI Conference on Artificial Intelligence},
  year={2025}
}
```

**37. A Two-Stage Unified Refinement Framework with RS-Specific Priors for Remote Sensing Open-Vocabulary Segmentation,** ***IEEE TGRS 2026***
- Paper: https://doi.org/10.1109/TGRS.2026.3710833
- Code: None
- Note: Uses a two-stage refinement process with remote-sensing-specific spatial and structural priors to improve open-vocabulary segmentation.
```bibtex
@article{li2026two,
  title={A Two-Stage Unified Refinement Framework with RS-Specific Priors for Remote Sensing Open-Vocabulary Segmentation},
  author={Li, Jiayuan and Wang, Zhen and Sun, Xiao and Li, Yue-Chao and Huang, Yu-An and Zhang, Zhe and You, Zhu-Hong},
  journal={IEEE Transactions on Geoscience and Remote Sensing},
  year={2026},
  publisher={IEEE}
}
```

**38. AerOSeg++: Scale-Aware and Texture-Guided Open-Vocabulary Segmentation with SAM Features for Remote Sensing Images,** ***ACM TOMM 2026***
- Paper: https://doi.org/10.1145/3787522
- Code: None
- Note: Extends AerOSeg with scale-aware and texture-guided refinement over SAM features to improve open-vocabulary masks for remote sensing imagery.
```bibtex
@article{dutta2026aeroseg++,
  title={AerOSeg++: Scale-Aware and Texture-Guided Open-Vocabulary Segmentation with SAM Features for Remote Sensing Images},
  author={Dutta, Saikat and Vasim, Akhil and Rezatofighi, Hamid and Banerjee, Biplab},
  journal={ACM Transactions on Multimedia Computing, Communications and Applications},
  year={2026},
  publisher={ACM New York, NY}
}
```

**39. CLIP2RS: Leveraging Pretrained Vision-Language Model for Semantic Segmentation of Remote Sensing Images,** ***IEEE TGRS 2026***
- Paper: https://doi.org/10.1109/TGRS.2025.3647015
- Code: Not publicly available.
- Note: CLIP2RS transfers semantic priors from a pretrained vision-language model into a remote-sensing segmentation network. It is language guided but not necessarily an open-vocabulary benchmark.
```bibtex
@article{xing2026clip2rs,
  title={CLIP2RS: Leveraging Pretrained Vision-Language Model for Semantic Segmentation of Remote Sensing Images},
  author={Xing, Yinghui and Kong, Dexuan and Zhang, Shizhou and Li, Ziyi and Li, Qingyi and Zhang, Yanning},
  journal={IEEE Transactions on Geoscience and Remote Sensing},
  volume={64},
  year={2026},
  doi={10.1109/TGRS.2025.3647015}
}
```

**40. ConInfer: Context-Aware Inference for Training-Free Open-Vocabulary Remote Sensing Segmentation,** ***CVPR Findings 2026***
- Paper: https://openaccess.thecvf.com/content/CVPR2026F/html/Chen_ConInfer_Context-Aware_Inference_for_Training-Free_Open-Vocabulary_Remote_Sensing_Segmentation_CVPRF_2026_paper.html
- Code: https://github.com/Dog-Yang/ConInfer
- Note: ConInfer is a training-free context-aware inference method for open-vocabulary remote-sensing semantic segmentation.
```bibtex
@inproceedings{chen2026coninfer,
  title={ConInfer: Context-Aware Inference for Training-Free Open-Vocabulary Remote Sensing Segmentation},
  author={Chen, Wenyang and Hu, Zhanxuan and Zhang, Yaping and Ning, Hailong and Tai, Yonghang},
  booktitle={Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition Findings},
  pages={7408--7418},
  year={2026}
}
```

**41. Decouple and Rectify: Semantics-Preserving Structural Enhancement for Open-Vocabulary Remote Sensing Segmentation,** ***arXiv 2026***
- Paper: https://arxiv.org/abs/2604.02010
- Code: None
- Note: DR-Seg decouples semantic recognition from structural refinement and rectifies boundaries while preserving language-aligned category semantics.
```bibtex
@article{feng2026decouple,
  title={Decouple and Rectify: Semantics-Preserving Structural Enhancement for Open-Vocabulary Remote Sensing Segmentation},
  author={Feng, Jie and Li, Fengze and Zhang, Junpeng and Chen, Siyu and Liang, Yuping and Chen, Junying and Shang, Ronghua},
  journal={arXiv preprint arXiv:2604.02010},
  year={2026}
}
```

**42. DGL-RSIS: Decoupling Global Spatial Context and Local Class Semantics for Training-Free Remote Sensing Image Segmentation,** ***JAG 2026 (arXiv 2025)***
- Paper: https://www.sciencedirect.com/science/article/pii/S1569843226000294
- Code: Not publicly available.
- Note: DGL-RSIS decouples global spatial context and local language-aligned class semantics for training-free remote sensing segmentation. The work first appeared on arXiv in 2025 and was formally published in JAG in 2026.
```bibtex
@article{li2025dglrsis,
  title={DGL-RSIS: Decoupling Global Spatial Context and Local Class Semantics for Training-Free Remote Sensing Image Segmentation},
  author={Li, Boyi and Zhang, Ce and Timmerman, Richard M. and Bao, Wenxuan},
  journal={arXiv preprint arXiv:2509.00598},
  year={2025}
}
```

**43. DGSeg: Dual Guidance with Textual Priors and Structural Awareness for Open-Vocabulary Remote Sensing Segmentation,** ***Computers & Geosciences 2026***
- Paper: https://doi.org/10.1016/j.cageo.2026.106182
- Code: None
- Note: Combines textual semantic priors with structure-aware visual guidance for open-vocabulary remote sensing segmentation.
```bibtex
@article{zhu2026dgseg,
  title={DGSeg: Dual guidance with textual priors and structural awareness for open-vocabulary remote sensing segmentation},
  author={Zhu, Hongming and Chen, Huaji and Du, Bowen and Liu, Sicong and Liu, Qin},
  journal={Computers \& Geosciences},
  pages={106182},
  year={2026},
  publisher={Elsevier}
}
```

**44. DINO Soars: DINOv3 for Open-Vocabulary Semantic Segmentation of Remote Sensing Imagery,** ***CVPR Workshops 2026***
- Paper: https://openaccess.thecvf.com/content/CVPR2026W/MORSE/html/Faulkenberry_DINO_Soars_DINOv3_for_Open-Vocabulary_Semantic_Segmentation_of_Remote_Sensing_CVPRW_2026_paper.html
- Code: Not publicly available.
- Note: The method combines DINOv3 visual features with language-aligned category semantics for open-vocabulary remote-sensing segmentation.
```bibtex
@inproceedings{faulkenberry2026dinosoars,
  title={DINO Soars: DINOv3 for Open-Vocabulary Semantic Segmentation of Remote Sensing Imagery},
  author={Faulkenberry, Ryan and Prasad, Saurabh},
  booktitle={Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition Workshops},
  pages={7781--7791},
  year={2026}
}
```

**45. Dual Context-Conditioned Open-Vocabulary Semantic Segmentation in Remote Sensing,** ***IEEE Access 2026***
- Paper: https://doi.org/10.1109/ACCESS.2026.3674757
- Code: None
- Note: Conditions open-vocabulary predictions on both global scene context and neighboring spatial context to improve remote sensing semantic segmentation.
```bibtex
@article{lim2026dual,
  title={Dual Context-Conditioned Open-Vocabulary Semantic Segmentation in Remote Sensing},
  author={Lim, Sungjin and Kang, Dong Un and Cho, Yeongmok and Chun, Se Young},
  journal={IEEE Access},
  year={2026},
  publisher={IEEE}
}
```

**46. Enabling Training-Free Text-Based Remote Sensing Segmentation,** ***CVPR Workshops 2026***
- Paper: https://openaccess.thecvf.com/content/CVPR2026W/EarthVision/html/Sosa_Enabling_Training-Free_Text-Based_Remote_Sensing_Segmentation_CVPRW_2026_paper.html
- Code: https://github.com/josesosajs/trainfree-rs-segmentation
- Note: The contrastive branch performs training-free open-vocabulary semantic segmentation. The same paper also evaluates referring and reasoning segmentation, which are cross-listed in their dedicated sections.
```bibtex
@inproceedings{sosa2026trainingfree,
  title={Enabling Training-Free Text-Based Remote Sensing Segmentation},
  author={Sosa, Jose and Rukhovich, Danila and Kacem, Anis and Aouada, Djamila},
  booktitle={Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition Workshops},
  pages={8041--8052},
  year={2026}
}
```

**47. Exploiting Foundation Models for Costless Open-Vocabulary Semantic Segmentation of Optical Remote Sensing Images,** ***IEEE TGRS 2026***
- Paper: https://doi.org/10.1109/TGRS.2026.3677380
- Code: None
- Note: LD-Seg combines pretrained vision-language and segmentation foundation models to perform open-vocabulary optical remote sensing segmentation without task-specific annotation.
```bibtex
@article{ye2026exploiting,
  title={Exploiting Foundation Models for Costless Open-Vocabulary Semantic Segmentation of Optical Remote Sensing Images},
  author={Ye, Bowei and Shao, Tao and Su, Fei and Zhao, Zhicheng},
  journal={IEEE Transactions on Geoscience and Remote Sensing},
  volume={64},
  pages={1--14},
  year={2026},
  publisher={IEEE}
}
```

**48. Exploring Efficient Open-Vocabulary Segmentation in Remote Sensing,** ***AAAI 2026***
- Paper: https://arxiv.org/abs/2509.12040
- Code: https://github.com/LiBingyu01/RSKT-Seg
- Note: RSKT-Seg studies an efficient knowledge-transfer design for language-aligned open-vocabulary remote-sensing segmentation.
```bibtex
@inproceedings{li2026rsktseg,
  title={Exploring Efficient Open-Vocabulary Segmentation in Remote Sensing},
  author={Li, Bingyu and Dong, Hao and Zhang, Da and Zhao, Z. and Gao, J. and Li, X.},
  booktitle={Proceedings of the AAAI Conference on Artificial Intelligence},
  year={2026}
}
```

**49. FCLIP: CLIP-Driven Multi-Level Fusion for Training-Free Zero-Shot Semantic Segmentation in Remote Sensing Images,** ***ICASSP 2026***
- Paper: https://www.cmsworkshops.com/ICASSP2026/view_paper.php?PaperNum=17899&bare=1
- Code: None
- Note: A training-free zero-shot method that fuses multi-level CLIP features to recover category semantics and spatial details in remote sensing images.
```bibtex
@inproceedings{zhang2026fclip,
  title={FCLIP: Clip-Driven Multi-Level Fusion for Training-Free Zero-Shot Semantic Segmentation in Remote Sensing Images},
  author={Zhang, Dengji and Li, Lulin and Wang, Shijie and Li, Yue and Tao, Pin and Wang, Shiying},
  booktitle={ICASSP 2026-2026 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP)},
  pages={9582--9586},
  year={2026},
  organization={IEEE}
}
```

**50. Geospatial-Reasoning-Driven Vocabulary-Agnostic Remote Sensing Semantic Segmentation,** ***arXiv 2026***
- Paper: https://arxiv.org/abs/2602.08206
- Code: None
- Note: Uses geospatial reasoning to generate or refine vocabulary-agnostic pixel predictions, bridging open-vocabulary and reasoning-driven segmentation.
```bibtex
@article{zhou2026geospatial,
  title={Geospatial-Reasoning-Driven Vocabulary-Agnostic Remote Sensing Semantic Segmentation},
  author={Zhou, Chufeng and Wang, Jian and Liu, Xinyuan and Zhang, Xiaokang},
  journal={arXiv preprint arXiv:2602.08206},
  year={2026}
}
```

**51. GLoP-SAM3: A Dual Postprocessing Framework With Global-Local Prior Fusion and Reliability Gating for Open-Vocabulary Remote Sensing Segmentation,** ***IEEE TGRS 2026***
- Paper: https://doi.org/10.1109/TGRS.2026.3713962
- Code: None
- Note: Fuses global and local priors from SAM 3 and applies reliability gating during postprocessing for open-vocabulary remote sensing segmentation.
```bibtex
@article{liu2026glop,
  title={GLoP-SAM3: A Dual Post-Processing Framework with Global-Local Prior Fusion and Reliability Gating for Open-Vocabulary Remote Sensing Segmentation},
  author={Liu, Chang and Han, Yuzhuo and Kong, Xiangzhe and Li, Mingjie and Li, Yonghua},
  journal={IEEE Transactions on Geoscience and Remote Sensing},
  year={2026},
  publisher={IEEE}
}
```

**52. HG-RSOVSSeg: Hierarchical Guidance Open-Vocabulary Semantic Segmentation Framework of High-Resolution Remote Sensing Images,** ***Remote Sensing 2026***
- Paper: https://www.mdpi.com/2072-4292/18/2/213
- Code: Not publicly available.
- Note: HG-RSOVSSeg hierarchically injects text-derived category guidance into high-resolution remote-sensing semantic segmentation.
```bibtex
@article{huang2026hgrsovsseg,
  title={HG-RSOVSSeg: Hierarchical Guidance Open-Vocabulary Semantic Segmentation Framework of High-Resolution Remote Sensing Images},
  author={Huang, Wubiao and Deng, Fei and Li, Huchen and Yang, Jing},
  journal={Remote Sensing},
  volume={18},
  number={2},
  pages={213},
  year={2026}
}
```

**53. Iterative Refinement for Remote Sensing Image Segmentation via Instruction-Guided Closed-Loop Reasoning,** ***IEEE GRSL 2026***
- Paper: https://doi.org/10.1109/LGRS.2025.3634831
- Code: None
- Note: IRIS performs instruction-guided propose-segment-evaluate-optimize cycles, progressively correcting spatial predictions rather than generating a mask in a single pass.
```bibtex
@article{zhao2026iris,
  title={Iterative Refinement for Remote Sensing Image Segmentation via Instruction-Guided Closed-Loop Reasoning},
  author={Zhao, Yangang and Li, Jun and Wu, Bo and Zhao, Yehe and Mao, Zhihui},
  journal={IEEE Geoscience and Remote Sensing Letters},
  volume={23},
  pages={1--5},
  year={2026},
  doi={10.1109/LGRS.2025.3634831}
}
```

**54. MM-OVSeg: Multimodal Optical-SAR Fusion for Open-Vocabulary Segmentation in Remote Sensing,** ***CVPR 2026***
- Paper: https://openaccess.thecvf.com/content/CVPR2026/html/Wei_MM-OVSeg_Multimodal_Optical-SAR_Fusion_for_Open-Vocabulary_Segmentation_in_Remote_Sensing_CVPR_2026_paper.html
- Code: https://github.com/Jimmyxichen/MM-OVSeg
- Note: MM-OVSeg extends language-aligned open-vocabulary segmentation to multimodal optical-SAR fusion and is therefore a core multimodal entry.
```bibtex
@inproceedings{wei2026mmovseg,
  title={MM-OVSeg: Multimodal Optical-SAR Fusion for Open-Vocabulary Segmentation in Remote Sensing},
  author={Wei, Yimin and Xiao, Aoran and Chen, Hongruixuan and Xia, Junshi and Yokoya, Naoto},
  booktitle={Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition},
  year={2026}
}
```

**55. MovSeg: Efficient Adaptation of Vision-Language Models for Multispectral Open-Vocabulary Segmentation,** ***IEEE JSTARS 2026***
- Paper: https://doi.org/10.1109/JSTARS.2026.3658442
- Code: None
- Note: Adapts vision-language representations to multispectral remote sensing and performs open-vocabulary segmentation beyond RGB imagery. The paper states that resources will be released, but no stable public repository was confirmed.
```bibtex
@article{ji2026movseg,
  title={MovSeg: Efficient Adaptation of Vision-Language Models for Multispectral Open-Vocabulary Segmentation},
  author={Ji, Yingrui and Wang, Chenhao and Chen, Jiansheng and Chen, Jingbo and Yue, Anzhi and Meng, Yu and Sui, Chenhong},
  journal={IEEE Journal of Selected Topics in Applied Earth Observations and Remote Sensing},
  year={2026},
  publisher={IEEE}
}
```

**56. Multi-Modal Semantic Segmentation for Open Vocabulary Interactions with Remote Sensing Images,** ***ISPRS Annals 2026***
- Paper: https://doi.org/10.5194/isprs-annals-XI-3-2026-51-2026
- Code: https://github.com/yeyuanxin110/TSMNet
- Note: TSMNet performs open-vocabulary interaction through multimodal semantic alignment. The paper announces the repository; code availability should be rechecked if the repository is incomplete.
```bibtex
@article{article,
author = {Dai, Jinkun and Peng, Tao and Xue, Yuhang and Ma, Xianping and Ye, Yuanxin},
year = {2026},
month = {07},
pages = {51-60},
title = {Multi-modal semantic segmentation for open vocabulary interactions with remote sensing images},
volume = {XI-3-2026},
journal = {ISPRS Annals of the Photogrammetry, Remote Sensing and Spatial Information Sciences},
doi = {10.5194/isprs-annals-XI-3-2026-51-2026}
}
```

**57. Open-Vocabulary Semantic Segmentation Network Integrating Object-Level Label and Scene-Level Semantic Features for Multimodal Remote Sensing Images,** ***arXiv 2026***
- Paper: https://arxiv.org/abs/2604.24125
- Code: https://github.com/yeyuanxin110/TSMNet
- Note: TSMNet is a text-supervised multimodal open-vocabulary segmentation framework. Its dual-branch text encoder models object-level labels and scene-level descriptions, which are dynamically fused with multimodal visual representations.
```bibtex
@article{dai2026tsmnet,
  title={Open-Vocabulary Semantic Segmentation Network Integrating Object-Level Label and Scene-Level Semantic Features for Multimodal Remote Sensing Images},
  author={Dai, Jinkun and Ye, Yuanxin and Tang, Peng and Tang, Tengfeng and Ma, Xianping and Xiao, Jing and Wang, Mi},
  journal={arXiv preprint arXiv:2604.24125},
  year={2026}
}
```

**58. PanoEarth: Scaling Open-Vocabulary Panoptic Segmentation in Remote Sensing Images,** ***IEEE TGRS 2026***
- Paper: https://doi.org/10.1109/TGRS.2026.3672643
- Code: https://github.com/xypu98/PanoEarth
- Note: PanoEarth unifies stuff and thing classes in an open-vocabulary panoptic formulation and therefore should not be mixed with ordinary semantic segmentation.
```bibtex
@article{pu2026panoearth,
  title={PanoEarth: Scaling Open-Vocabulary Panoptic Segmentation in Remote Sensing Images},
  author={Pu, Xinyang and Liu, Jing and Chen, Qiyu and Shen, Hui and Xu, Feng},
  journal={IEEE Transactions on Geoscience and Remote Sensing},
  volume={64},
  pages={1--14},
  year={2026},
  doi={10.1109/TGRS.2026.3672643}
}
```

**59. PixDLM: A Dual-Path Multimodal Language Model for UAV Image Segmentation,** ***CVPR 2026***
- Paper: https://openaccess.thecvf.com/content/CVPR2026/html/Ke_PixDLM_A_Dual-Path_Multimodal_Language_Model_for_UAV_Reasoning_Segmentation_CVPR_2026_paper.html
- Code: https://github.com/XIEFOX/PixDLM
- Note: PixDLM is a dual-path multimodal language model for UAV reasoning segmentation, producing masks from explicit and implicit natural-language instructions.
```bibtex
@article{ke2026pixdlm,
  title={PixDLM: A Dual-Path Multimodal Language Model for UAV Reasoning Segmentation},
  author={Ke, Shuyan and Mei, Yifan and Wu, Changli and Zheng, Yonghan and Ji, Jiayi and Cao, Liujuan and Ji, Rongrong},
  journal={arXiv preprint arXiv:2604.15670},
  year={2026}
}
```

**60. Prompt-Calibrated SAM 3 for Open-Vocabulary Remote-Sensing Semantic Segmentation,** ***IEEE GRSL 2026***
- Paper: https://doi.org/10.1109/LGRS.2026.3713378
- Code: https://github.com/YanghuiSong/ProC-SAM3
- Note: ProC-SAM3 calibrates semantic prompts and SAM 3 outputs for open-vocabulary remote sensing semantic segmentation.
```bibtex
@article{song2026prompt,
  title={Prompt-Calibrated SAM 3 for Open-Vocabulary Remote Sensing Semantic Segmentation},
  author={Song, Yanghui and Liu, Nanqing and Yin, Haonan and Gao, Yingjie and Yang, Chengfu and Ming, Qi},
  journal={IEEE Geoscience and Remote Sensing Letters},
  year={2026},
  publisher={IEEE}
}
```

**61. ReAttnCLIP: Training-Free Open-Vocabulary Remote Sensing Image Segmentation via Re-Defined Attention in CLIP,** ***CVPR 2026***
- Paper: https://openaccess.thecvf.com/content/CVPR2026/html/Niu_ReAttnCLIP_Training-Free_Open-Vocabulary_Remote_Sensing_Image_Segmentation_via_Re-defined_Attention_CVPR_2026_paper.html
- Code: None
- Note: ReAttnCLIP redefines the internal attention computation of CLIP to improve dense spatial localization for training-free open-vocabulary remote-sensing image segmentation.
```bibtex
@inproceedings{niu2026reattnclip,
  title={ReAttnCLIP: Training-Free Open-Vocabulary Remote Sensing Image Segmentation via Re-Defined Attention in CLIP},
  author={Niu, Xin and Zhao, Manqi and Jiang, Dongsheng and Wu, Yingying and Su, Bing},
  booktitle={Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition},
  pages={24980--24989},
  year={2026}
}
```

**62. Reducing Semantic Ambiguity in Open-Vocabulary Remote Sensing Image Segmentation via Knowledge Graph-Enhanced Class Representations,** ***ISPRS JPRS 2026***
- Paper: https://www.sciencedirect.com/science/article/pii/S0924271625004666
- Code: https://github.com/HuangWBill/KG-OVRSeg
- Note: The method enriches textual class representations with a knowledge graph to reduce semantic ambiguity in open-vocabulary remote-sensing segmentation.
```bibtex
@article{huang2026kgovrseg,
  title={Reducing Semantic Ambiguity in Open-Vocabulary Remote Sensing Image Segmentation via Knowledge Graph-Enhanced Class Representations},
  author={Huang, Wubiao and Li, Huchen and Zhang, Shuai and Deng, Fei},
  journal={ISPRS Journal of Photogrammetry and Remote Sensing},
  year={2026}
}
```

**63. RSCLIP for Training-Free Open-Vocabulary Remote Sensing Image Semantic Segmentation,** ***IEEE JSTARS 2026***
- Paper: https://doi.org/10.1109/JSTARS.2026.3688939
- Code: Not publicly available.
- Note: RSCLIP adapts CLIP spatial representations for training-free open-vocabulary remote-sensing semantic segmentation.
```bibtex
@article{wang2026rsclip,
  title={RSCLIP for Training-Free Open-Vocabulary Remote Sensing Image Semantic Segmentation},
  author={Wang, Shanwen and Sun, Xin and Han, Jungong and Zhu, Xiao Xiang},
  journal={IEEE Journal of Selected Topics in Applied Earth Observations and Remote Sensing},
  volume={19},
  pages={15626--15639},
  year={2026},
  doi={10.1109/JSTARS.2026.3688939}
}
```

**64. ScaleMamba: Multi-Scale Context Fusion for Training-Free Open-Vocabulary Remote Sensing Segmentation,** ***ICASSP 2026***
- Paper: https://www.cmsworkshops.com/ICASSP2026/view_paper.php?PaperNum=17959&bare=1
- Code: None
- Note: Uses multi-scale contextual modeling with a Mamba-style architecture to refine training-free open-vocabulary remote sensing masks.
```bibtex
@inproceedings{huang2026scalemamba,
  title={ScaleMamba: Multi-Scale Context Fusion for Training-Free Open-Vocabulary Remote Sensing Segmentation},
  author={Huang, Zhicai and Chen, Mingming and Huang, Mingqiang},
  booktitle={ICASSP 2026-2026 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP)},
  pages={12697--12701},
  year={2026},
  organization={IEEE}
}
```

**65. Seeking Consensus: Geometric-Semantic On-the-Fly Recalibration for Open-Vocabulary Remote Sensing Semantic Segmentation,** ***arXiv 2026***
- Paper: https://arxiv.org/abs/2604.26221
- Code: None
- Note: SeeCo performs test-time geometric-semantic consensus recalibration to reduce disagreement between localization and language-aligned semantic predictions.
```bibtex
@article{wang2026seeking,
  title={Seeking Consensus: Geometric-Semantic On-the-Fly Recalibration for Open-Vocabulary Remote Sensing Semantic Segmentation},
  author={Wang, Guanchun and Wu, Chenxiao and Zhang, Xiangrong and Peng, Zelin and Lai, Jianxun and Zhang, Tianyang and Tang, Xu},
  journal={arXiv preprint arXiv:2604.26221},
  year={2026}
}
```

**66. Spatial-Regularization-Aware Dual-Branch Collaborative Inference for Training-Free OVSS in Remote Sensing Imagery,** ***arXiv 2026***
- Paper: https://arxiv.org/abs/2601.21159
- Code: https://github.com/yu-ni1989/SDCI
- Note: SDCI performs bidirectional collaboration between CLIP and visual foundation model branches and uses superpixel-based spatial regularization. Earlier indexes used the alternate title “Bidirectional Cross-Perception for Open-Vocabulary Semantic Segmentation in Remote Sensing Imagery.”
```bibtex
@article{wang2026sdci,
  title={Spatial-Regularization-Aware Dual-Branch Collaborative Inference for Training-Free OVSS in Remote Sensing Imagery},
  author={Wang, Jianzheng and Ni, Huan},
  journal={arXiv preprint arXiv:2601.21159},
  year={2026}
}
```

**67. Test-Time Multi-Prompt Adaptation for Open-Vocabulary Remote Sensing Image Segmentation,** ***CVPR 2026***
- Paper: https://openaccess.thecvf.com/content/CVPR2026/html/Yang_Test-Time_Multi-Prompt_Adaptation_for_Open-Vocabulary_Remote_Sensing_Image_Segmentation_CVPR_2026_paper.html
- Code: https://github.com/TiY68/TMPA
- Note: TMPA addresses text ambiguity through context-aware multi-prompt generation and visual-guided test-time adaptation. It is a central open-vocabulary semantic segmentation paper, not referring segmentation.
```bibtex
@inproceedings{yang2026tmpa,
  title={Test-Time Multi-Prompt Adaptation for Open-Vocabulary Remote Sensing Image Segmentation},
  author={Yang, Ting and Wang, Qilong and Hou, Qibin and Hu, Qinghua},
  booktitle={Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition},
  year={2026}
}
```

**68. Towards Realistic Open-Vocabulary Remote Sensing Segmentation: Benchmark and Baseline,** ***arXiv 2026***
- Paper: https://arxiv.org/abs/2604.15652
- Code: https://github.com/LiBingyu01/RSKT-Seg/tree/Pi-Seg
- Note: This work introduces OVRSISBenchV2 and OVRSIS95K for more realistic cross-dataset and downstream evaluation, together with the Pi-Seg baseline based on semantically guided positive-incentive perturbations.
```bibtex
@article{li2026towards,
  title={Towards Realistic Open-Vocabulary Remote Sensing Segmentation: Benchmark and Baseline},
  author={Li, Bingyu and Huo, Tao and Dong, Haocheng and Zhang, Da and Zhao, Zhiyuan and Gao, Junyu and Li, Xuelong},
  journal={arXiv preprint arXiv:2604.15652},
  year={2026}
}
```

**69. UGDMoE: An Uncertainty-Guided Mixture-of-Experts Decoder for Open-Vocabulary Remote Sensing Segmentation,** ***Remote Sensing 2026***
- Paper: https://doi.org/10.3390/rs18091349
- Code: None
- Note: Uses uncertainty-guided expert routing to adaptively decode language-aligned features for remote sensing open-vocabulary segmentation.
```bibtex
@article{qu2026ugdmoe,
  title={UGDMoE: An Uncertainty-Guided Mixture-of-Experts Decoder for Open-Vocabulary Remote Sensing Segmentation},
  author={Qu, Wenqiu and Jing, Guifei and Yuan, Qiang and Guo, Zhushenyu and Zhang, Jianfeng},
  journal={Remote Sensing},
  volume={18},
  number={9},
  pages={1349},
  year={2026},
  publisher={MDPI}
}
```

**70. UGFF-VLM: Uncertainty-Guided and Frequency-Fused Vision-Language Model for Remote Sensing Farmland Segmentation,** ***Remote Sensing 2026***
- Paper: https://www.mdpi.com/2072-4292/18/2/282
- Code: Not publicly available.
- Note: UGFF-VLM uses textual semantic priors from a vision-language model for farmland masks. It belongs to application-specific language-guided segmentation rather than generic open-vocabulary segmentation.
```bibtex
@article{tan2026ugffvlm,
  title={UGFF-VLM: Uncertainty-Guided and Frequency-Fused Vision-Language Model for Remote Sensing Farmland Segmentation},
  author={Tan, Kai and Wu, Yanlan and Yang, Hui and Ma, Xiaoshuang},
  journal={Remote Sensing},
  volume={18},
  number={2},
  pages={282},
  year={2026}
}
```

**71. Unified UAV Open-Vocabulary Semantic Segmentation: Benchmark Construction and LLM-Guided Text-Visual Enhancement,** ***Remote Sensing 2026***
- Paper: https://doi.org/10.3390/rs18142408
- Code: None
- Note: Introduces a unified UAV open-vocabulary segmentation benchmark and uses LLM-enhanced category text for stronger text-visual alignment.
```bibtex
@article{wang2026unified,
  title={Unified UAV Open-Vocabulary Semantic Segmentation: Benchmark Construction and LLM-Guided Text--Visual Enhancement},
  author={Wang, Kun and Li, Wei and Liu, Xiaopeng and Huang, Duping and Yang, Jiale},
  journal={Remote Sensing},
  volume={18},
  number={14},
  pages={2408},
  year={2026},
  publisher={MDPI}
}
```

**72. Vision-Language Model Purified Semi-Supervised Semantic Segmentation for Remote Sensing Images,** ***IEEE TGRS 2026***
- Paper: https://doi.org/10.1109/TGRS.2026.3714367
- Code: https://github.com/wangshanwen001/SemiEarth
- Note: SemiEarth introduces a vision-language pseudo-label purification module to correct low-confidence teacher predictions and improve semi-supervised remote-sensing semantic segmentation.
```bibtex
@article{wang2026semiearth,
  title={Vision-Language Model Purified Semi-Supervised Semantic Segmentation for Remote Sensing Images},
  author={Wang, Shanwen and Sun, Xin and Hong, Danfeng and Zhou, Fei},
  journal={IEEE Transactions on Geoscience and Remote Sensing},
  year={2026},
  pages={1--1},
  doi={10.1109/TGRS.2026.3714367}
}
```
