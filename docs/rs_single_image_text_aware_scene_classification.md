# Remote Sensing Single-Image Text-Aware Classification Papers, 2021–Present

> Updated on 2026-07-30.  
> All records are presented in a **single chronological sequence**, without task-based grouping.  
> The document covers single-image remote sensing classification methods that explicitly use text, class semantics, semantic attributes, knowledge graphs, CLIP-style vision-language models, language prompts, or multimodal large language models.

## Scope

Included settings cover zero-shot classification, generalized zero-shot classification, open-set and open-vocabulary classification, text-aware few-shot classification, language-guided domain adaptation, domain-specific single-image classification, and unified remote-sensing vision-language models with classification evaluation.

Excluded are temporal or video classification, change detection, object detection, segmentation, retrieval-only methods, and ordinary visual-only few-shot methods. The requested visual-only prompt-tuning entry has been removed.

## Update Summary

- Total records after deduplication and update: **94**
- Added records in this revision: **12**
- Deleted records in this revision: **1**
- Year distribution: 2021: 5, 2022: 4, 2023: 12, 2024: 16, 2025: 36, 2026: 21
- `Verified` means that a stable publisher, DOI, arXiv, or official project record was confirmed.
- `Provisional` means that the item was retained from the original document but its bibliographic metadata or strict language-guided scope remains incomplete.

## Chronological Paper List

**1. A Distance-Constrained Semantic Autoencoder for Zero-Shot Remote Sensing Scene Classification,** ***JSTARS 2021***
- Paper: https://doi.org/10.1109/JSTARS.2021.3132189
- Code: None
- Status: Verified or substantially verified
- Note: Aligns visual and semantic spaces with a distance-constrained semantic autoencoder for zero-shot remote sensing scene classification.
```bibtex
@article{wang2021dcsae,
  title={A Distance-Constrained Semantic Autoencoder for Zero-Shot Remote Sensing Scene Classification},
  journal={JSTARS 2021},
  year={2021}
}
```

**2. Generalized Zero-Shot Domain Adaptation for Unsupervised Cross-Domain PolSAR Image Classification,** ***IEEE Journal of Selected Topics in Applied Earth Observations and Remote Sensing 2021***
- Paper: Not stably confirmed
- Code: None
- Status: Provisional — metadata or scope verification required
- Note: This record was present in the original document as an unnumbered BibTeX item and has been moved to the appropriate audit section.
```bibtex
@article{gui2021generalized,
  title={Generalized zero-shot domain adaptation for unsupervised cross-domain PolSAR image classification},
  author={Gui, Rong and Xu, Xin and Yang, Rui and Deng, Kailiang and Hu, Jun},
  journal={IEEE Journal of Selected Topics in Applied Earth Observations and Remote Sensing},
  volume={15},
  pages={270--283},
  year={2021},
  publisher={IEEE}
}
```

**3. Learning Deep Cross-Modal Embedding Networks for Zero-Shot Remote Sensing Image Scene Classification,** ***TGRS 2021***
- Paper: https://doi.org/10.1109/TGRS.2020.3047447
- Code: None
- Status: Verified or substantially verified
- Note: Uses semantic side information and cross-modal embedding for zero-shot remote sensing scene classification.
```bibtex
@article{li2021lpdcmen,
  title={Learning Deep Cross-Modal Embedding Networks for Zero-Shot Remote Sensing Image Scene Classification},
  journal={TGRS 2021},
  year={2021}
}
```

**4. Representation Learning of Remote Sensing Knowledge Graph for Zero-Shot Remote Sensing Image Scene Classification,** ***IGARSS 2021***
- Paper: https://igarss2021.com/view_paper.php?PaperNum=3749
- Code: None
- Status: Verified or substantially verified
- Note: Uses a remote sensing knowledge graph as textual/semantic prior for zero-shot scene classification.
```bibtex
@article{li2021rskg,
  title={Representation Learning of Remote Sensing Knowledge Graph for Zero-Shot Remote Sensing Image Scene Classification},
  journal={IGARSS 2021},
  year={2021}
}
```

**5. Robust Deep Alignment Network With Remote Sensing Knowledge Graph for Zero-Shot and Generalized Zero-Shot Remote Sensing Image Scene Classification,** ***ISPRS 2021***
- Paper: https://doi.org/10.1016/j.isprsjprs.2021.07.014
- Code: https://github.com/kdy2021/SR-RSKG
- Status: Verified or substantially verified
- Note: Introduces a remote sensing knowledge graph and robust deep alignment for zero-shot and generalized zero-shot remote sensing scene classification.
```bibtex
@article{li2021danrskg,
  title={Robust Deep Alignment Network With Remote Sensing Knowledge Graph for Zero-Shot and Generalized Zero-Shot Remote Sensing Image Scene Classification},
  journal={ISPRS 2021},
  year={2021}
}
```

**6. Generative Adversarial Networks for Zero-Shot Remote Sensing Scene Classification,** ***Applied Sciences 2022***
- Paper: https://doi.org/10.3390/app12083760
- Code: None
- Status: Verified or substantially verified
- Note: Uses semantic side information and generative adversarial learning for zero-shot remote sensing scene classification.
```bibtex
@article{li2022ganrszsl,
  title={Generative Adversarial Networks for Zero-Shot Remote Sensing Scene Classification},
  journal={Applied Sciences 2022},
  year={2022}
}
```

**7. Hyperspectral Imaging Zero-Shot Learning for Remote Marine Litter Detection and Classification,** ***Remote Sensing 2022***
- Paper: https://doi.org/10.3390/rs14215516
- Code: None
- Status: Verified
- Note: Applies zero-shot learning to airborne hyperspectral imagery for marine-litter detection and material classification, including classes hidden during training.
```bibtex
@article{freitas2022hyperspectral,
  title={Hyperspectral Imaging Zero-Shot Learning for Remote Marine Litter Detection and Classification},
  author={Freitas, Sara and Silva, Hugo and Silva, Eduardo},
  journal={Remote Sensing},
  volume={14},
  number={21},
  pages={5516},
  year={2022},
  doi={10.3390/rs14215516}
}
```

**8. Integrating Adversarial Generative Network With Variational Autoencoders Towards Cross-Modal Alignment for Zero-Shot Remote Sensing Image Scene Classification,** ***Remote Sensing 2022***
- Paper: https://doi.org/10.3390/rs14184533
- Code: None
- Status: Verified or substantially verified
- Note: Uses adversarial generation and a variational autoencoder for visual-semantic cross-modal alignment in zero-shot remote sensing scene classification.
```bibtex
@article{ma2022integrating,
  title={Integrating adversarial generative network with variational autoencoders towards cross-modal alignment for zero-shot remote sensing image scene classification},
  author={Ma, Suqiang and Liu, Chun and Li, Zheng and Yang, Wei},
  journal={Remote Sensing},
  volume={14},
  number={18},
  pages={4533},
  year={2022},
  publisher={MDPI}
}
```

**9. Self-Supervised Embedding for Generalized Zero-Shot Learning in Remote Sensing Scene Classification,** ***Journal of Applied Remote Sensing 2023***
- Paper: Not stably confirmed
- Code: - Note: Potentially relevant generalized zero-shot remote sensing scene classification method. Kept in the main candidate list because it appears in multiple RS-ZSL surveys, but metadata/code need confirmation.
- Status: Provisional — metadata or scope verification required
- Note: Potentially relevant generalized zero-shot remote sensing scene classification method. Kept in the main candidate list because it appears in multiple RS-ZSL surveys, but metadata/code need confirmation.
```bibtex
@article{damalla2023self,
  title={Self-supervised embedding for generalized zero-shot learning in remote sensing scene classification},
  author={Damalla, Rambabu and Datla, Rajeshreddy and Vishnu, Chalavadi and Mohan, Chalavadi Krishna},
  journal={Journal of Applied Remote Sensing},
  volume={17},
  number={3},
  pages={032405--032405},
  year={2023},
  publisher={Society of Photo-Optical Instrumentation Engineers}
}
```

**10. APPLeNet: Visual Attention Parameterized Prompt Learning for Few-Shot Remote Sensing Image Generalization Using CLIP,** ***CVPRW 2023***
- Paper: https://openaccess.thecvf.com/content/CVPR2023W/EarthVision/html/Jha_APPLeNet_Visual_Attention_Parameterized_Prompt_Learning_for_Few-Shot_Remote_Sensing_CVPRW_2023_paper.html
- Code: https://github.com/arjunjha23/appleNet
- Status: Verified or substantially verified
- Note: CLIP-based prompt learning for few-shot remote sensing image generalization.
```bibtex
@article{jha2023applenet,
  title={APPLeNet: Visual Attention Parameterized Prompt Learning for Few-Shot Remote Sensing Image Generalization Using CLIP},
  journal={CVPRW 2023},
  year={2023}
}
```

**11. Boosting Few-Shot Remote Sensing Image Scene Classification With Language-Guided Multimodal Prompt Tuning,** ***NTCI 2023***
- Paper: Not stably confirmed
- Code: - Note: Language-guided multimodal prompt tuning for few-shot remote sensing scene classification. Stable paper URL/code need confirmation.
- Status: Provisional — metadata or scope verification required
- Note: Language-guided multimodal prompt tuning for few-shot remote sensing scene classification. Stable paper URL/code need confirmation.
```bibtex
@INPROCEEDINGS{10403750,
  author={Bi, Haixia and Gao, Zhangwei and Liu, Kang and Song, Qian and Wang, Xiaotian},
  booktitle={2023 International Conference on New Trends in Computational Intelligence (NTCI)}, 
  title={Boosting Few-Shot Remote Sensing Image Scene Classification with Language-Guided Multimodal Prompt Tuning}, 
  year={2023},
  volume={1},
  number={},
  pages={293-297},
  keywords={Training;Scene classification;Transfer learning;Data models;Task analysis;Remote sensing;Tuning;Remote sensing image scene classification;Prompt tuning;Few-shot learning;Multi-modal pretraining},
  doi={10.1109/NTCI60157.2023.10403750}}
```

**12. C-SAW: Self-Supervised Prompt Learning for Image Generalization in Remote Sensing,** ***ICVGIP 2023***
- Paper: https://doi.org/10.1145/3627631.3627669
- Code: None
- Status: Verified
- Note: Uses a frozen CLIP backbone, domain- and content-aware textual prompt learning, and visual self-supervision for class and domain generalization in optical remote sensing.
```bibtex
@inproceedings{bhattacharya2023csaw,
  title={C-SAW: Self-Supervised Prompt Learning for Image Generalization in Remote Sensing},
  author={Bhattacharya, Avigyan and Singha, Mainak and Jha, Ankit and Banerjee, Biplab},
  booktitle={Proceedings of the Indian Conference on Computer Vision, Graphics and Image Processing},
  pages={38:1--38:10},
  year={2023},
  doi={10.1145/3627631.3627669}
}
```

**13. Deep Semantic-Visual Alignment for Zero-Shot Remote Sensing Image Scene Classification,** ***ISPRS 2023***
- Paper: https://doi.org/10.1016/j.isprsjprs.2023.01.010
- Code: None
- Status: Verified or substantially verified
- Note: Learns semantic-visual alignment for zero-shot remote sensing scene classification.
```bibtex
@article{niu2023dsva,
  title={Deep Semantic-Visual Alignment for Zero-Shot Remote Sensing Image Scene Classification},
  journal={ISPRS 2023},
  year={2023}
}
```

**14. Improving Few-Shot Remote Sensing Scene Classification With Class Name Semantics,** ***Remote Sensing 2023***
- Paper: Not stably confirmed
- Code: - Status: Verified / Provisional
- Status: Provisional — metadata or scope verification required
- Note: ```bibtex
```bibtex
@article{yuan2023few,
  title={Few-shot remote sensing image scene classification based on metric learning and local descriptors},
  author={Yuan, Zhengwu and Tang, Chan and Yang, Aixia and Huang, Wendong and Chen, Wang},
  journal={Remote Sensing},
  volume={15},
  number={3},
  pages={831},
  year={2023},
  publisher={MDPI}
}
```

**15. RemoteCLIP: A Vision Language Foundation Model for Remote Sensing,** ***ArXiv 2023 / TGRS 2024***
- Paper: https://arxiv.org/abs/2306.11029
- Code: https://github.com/ChenDelong1999/RemoteCLIP
- Status: Verified or substantially verified
- Note: Unified RS-VL foundation model evaluated on zero-shot classification and other tasks; listed separately from dedicated classification methods.
```bibtex
@article{liu2024remoteclip,
  title={RemoteCLIP: A Vision Language Foundation Model for Remote Sensing},
  journal={ArXiv 2023 / TGRS 2024},
  year={2023}
}
```

**16. RS-CLIP: Zero-Shot Remote Sensing Scene Classification via Contrastive Vision-Language Supervision,** ***IJAEOG 2023***
- Paper: https://doi.org/10.1016/j.jag.2023.103497
- Code: https://github.com/lx709/RS-CLIP
- Status: Verified or substantially verified
- Note: CLIP-style contrastive vision-language supervision for zero-shot remote sensing scene classification.
```bibtex
@article{li2023rsclip,
  title={RS-CLIP: Zero-Shot Remote Sensing Scene Classification via Contrastive Vision-Language Supervision},
  journal={IJAEOG 2023},
  year={2023}
}
```

**17. RS5M and GeoRSCLIP: A Large-Scale Vision-Language Dataset and a Large Vision-Language Model for Remote Sensing,** ***ArXiv 2023***
- Paper: https://arxiv.org/abs/2306.11300
- Code: https://github.com/om-ai-lab/RS5M
- Status: Verified or substantially verified
- Note: Large RS-VL dataset/model with zero-shot classification evaluation; counted as unified model/data resource.
```bibtex
@article{zhang2023rs5m,
  title={RS5M and GeoRSCLIP: A Large-Scale Vision-Language Dataset and a Large Vision-Language Model for Remote Sensing},
  journal={ArXiv 2023},
  year={2023}
}
```

**18. SATIN: A Multi-Task Metadataset for Classifying Satellite Imagery Using Vision-Language Models,** ***ArXiv 2023***
- Paper: https://arxiv.org/abs/2304.11619
- Code: https://satinbenchmark.github.io/
- Status: Verified or substantially verified
- Note: Benchmark/metadataset for satellite classification with VLMs; listed as benchmark rather than dedicated method.
```bibtex
@article{roberts2023satin,
  title={SATIN: A Multi-Task Metadataset for Classifying Satellite Imagery Using Vision-Language Models},
  journal={ArXiv 2023},
  year={2023}
}
```

**19. TeAw: Text-Aware Few-Shot Remote Sensing Image Scene Classification,** ***ICASSP 2023***
- Paper: https://doi.org/10.1109/ICASSP49357.2023.10096980
- Code: None
- Status: Verified or substantially verified
- Note: Introduces a text-aware framework for few-shot remote sensing scene classification by exploiting multimodal knowledge.
```bibtex
@article{cheng2023teaw,
  title={TeAw: Text-Aware Few-Shot Remote Sensing Image Scene Classification},
  journal={ICASSP 2023},
  year={2023}
}
```

**20. Vision-Language Models for Zero-Shot Classification of Remote Sensing Images,** ***Applied Sciences 2023***
- Paper: https://doi.org/10.3390/app132212412
- Code: None
- Status: Verified or substantially verified
- Note: Evaluates and adapts vision-language models for zero-shot remote sensing image classification.
```bibtex
@article{rasheed2023vlmzs,
  title={Vision-Language Models for Zero-Shot Classification of Remote Sensing Images},
  journal={Applied Sciences 2023},
  year={2023}
}
```

**21. Zero-Shot Remote Sensing Scene Classification Method Based on Local-Global Feature Fusion and Weight Mapping Loss,** ***JSTARS 2023***
- Paper: https://ieeexplore.ieee.org/document/10368306/
- Code: None
- Status: Verified or substantially verified
- Note: The original document listed 2024; the IEEE record was published online in December 2023.
```bibtex
@article{wang2023zero,
  title={Zero-shot remote sensing scene classification method based on local-global feature fusion and weight mapping loss},
  author={Wang, Chao and Li, Junyong and Tanvir, Ahmed and Yang, Jiajun and Xie, Tao and Ji, Liqiang and Zhang, Tong},
  journal={IEEE Journal of Selected Topics in Applied Earth Observations and Remote Sensing},
  volume={17},
  pages={2763--2776},
  year={2023},
  publisher={IEEE}
}
```

**22. A Hybrid Embedding for Generalized Zero-Shot Scene Classification in Remote Sensing Images,** ***AVSS 2024***
- Paper: - Code: None
- Code: None
- Status: Verified or substantially verified
- Note: Generalized zero-shot remote sensing scene classification using hybrid semantic embeddings. Stable DOI/code need confirmation.
```bibtex
@article{rambabu2024hybridembedding,
  title={A Hybrid Embedding for Generalized Zero-Shot Scene Classification in Remote Sensing Images},
  journal={AVSS 2024},
  year={2024}
}
```

**23. A Lightweight Framework With Knowledge Distillation for Zero-Shot Mars Scene Classification,** ***TGRS 2024***
- Paper: https://doi.org/10.1109/TGRS.2024.3470526
- Code: None
- Status: Verified
- Note: Proposes a lightweight knowledge-distillation framework and the ZSMars dataset for recognizing unseen Martian scene classes under deployment constraints.
```bibtex
@article{tan2024lightweight,
  title={A Lightweight Framework With Knowledge Distillation for Zero-Shot Mars Scene Classification},
  author={Tan, Xiaomeng and Xi, Bobo and Xu, Haitao and Li, Jiaojiao and Li, Yunsong and Xue, Changbin and Chanussot, Jocelyn},
  journal={IEEE Transactions on Geoscience and Remote Sensing},
  volume={62},
  pages={1--16},
  year={2024},
  doi={10.1109/TGRS.2024.3470526}
}
```

**24. Adaptive Low-Rank Adaptation Based Parameter-Efficient Tuning for Low-Resource Zero-Shot Remote Sensing Image Classification,** ***ICNC 2024***
- Paper: https://ieeexplore.ieee.org/document/10987577/
- Code: None
- Status: Verified
- Note: Introduces adaptive low-rank parameter-efficient tuning for low-resource zero-shot remote sensing image classification.
```bibtex
@inproceedings{duan2024adaptive,
  title={Adaptive Low-Rank Adaptation Based Parameter-Efficient Tuning for Low-Resource Zero-Shot Remote Sensing Image Classification},
  author={Duan, Jianxin and Yang, Peng and Chen, Yingsheng},
  booktitle={2024 3rd International Conference on Neuromorphic Computing},
  year={2024},
  organization={IEEE}
}
```

**25. Frequency-Aware Multi-Modal Fine-Tuning for Few-Shot Open-Set Remote Sensing Scene Classification,** ***TMM 2024***
- Paper: https://doi.org/10.1109/TMM.2024.3372416
- Code: - Note: Potentially relevant text/multimodal few-shot open-set remote sensing scene classification method. Stable metadata/code need confirmation.
- Status: Verified or substantially verified
- Note: FreqDiMFT is a language-aware few-shot open-set scene classification method based on a visual-text multimodal foundation model. The original document incorrectly placed it in 2026.
```bibtex
@article{zhang2024frequency,
  title={Frequency-aware multi-modal fine-tuning for few-shot open-set remote sensing scene classification},
  author={Zhang, Junjie and Rao, Yutao and Huang, Xiaoshui and Li, Guanyi and Zhou, Xin and Zeng, Dan},
  journal={IEEE Transactions on Multimedia},
  volume={26},
  pages={7823--7837},
  year={2024},
  publisher={IEEE}
}
```

**26. Graph-Based Semantic Embedding Refinement for Zero-Shot Remote Sensing Image Scene Classification,** ***TAES 2024***
- Paper: https://ieeexplore.ieee.org/document/10292921/
- Code: None
- Status: Verified or substantially verified
- Note: Published online in 2023 and assigned to IEEE TAES volume 60 in 2024. It refines class-semantic embeddings with graph modeling.
```bibtex
@article{niu2024gser,
  title={Graph-Based Semantic Embedding Refinement for Zero-Shot Remote Sensing Image Scene Classification},
  journal={TAES 2024},
  year={2024}
}
```

**27. Leveraging Visual Language Model and Generative Diffusion Model for Zero-Shot SAR Target Recognition,** ***Remote Sensing 2024***
- Paper: https://doi.org/10.3390/rs16152775
- Code: None
- Status: Verified or substantially verified
- Note: Combines VLM and generative diffusion for zero-shot SAR target recognition.
```bibtex
@article{wang2024leveraging,
  title={Leveraging visual language model and generative diffusion model for zero-shot SAR target recognition},
  author={Wang, Junyu and Sun, Hao and Tang, Tao and Sun, Yuli and He, Qishan and Lei, Lin and Ji, Kefeng},
  journal={Remote Sensing},
  volume={16},
  number={16},
  pages={2927},
  year={2024},
  publisher={MDPI}
}
```

**28. MFINet: A Novel Zero-Shot Remote Sensing Scene Classification Network Based on Multimodal Feature Interaction,** ***JSTARS 2024***
- Paper: https://ieeexplore.ieee.org/document/10557622/
- Code: - Note: Potential zero-shot remote sensing scene classification method using multimodal feature interaction. Stable metadata/code need confirmation.
- Status: Verified or substantially verified
- Note: MFINet uses visual-semantic multimodal feature interaction for zero-shot remote sensing scene classification.
```bibtex
@article{tan2024mfinet,
  title={MFINet: A novel zero-shot remote sensing scene classification network based on multimodal feature interaction},
  author={Tan, Xiaomeng and Xi, Bobo and Xu, Haitao and Li, Yunsong and Xue, Changbin and Chanussot, Jocelyn},
  journal={IEEE Journal of Selected Topics in Applied Earth Observations and Remote Sensing},
  volume={17},
  pages={11670--11684},
  year={2024},
  publisher={IEEE}
}
```

**29. Mining Contrastive Relations Between Cross-Modal Features for Zero-Shot Remote Sensing Image Scene Classification,** ***GRSL 2024***
- Paper:
- Code: 
- Status: Verified or substantially verified
- Note: Formal GRSL paper on cross-modal contrastive relation mining; the arXiv version uses the title 'Multi-level Cross-modal Feature Alignment via Contrastive Learning...'.
```bibtex
@article{liu2024mining,
  title={Mining contrastive relations between cross-modal features for zero-shot remote sensing image scene classification},
  author={Liu, Chun and Ma, Suqiang and Li, Zheng and Yang, Wei and Han, Zhigang},
  journal={IEEE Geoscience and Remote Sensing Letters},
  volume={21},
  pages={1--5},
  year={2024},
  publisher={IEEE}
}
```

**30. Multi-Level Cross-Modal Feature Alignment via Contrastive Learning Towards Zero-Shot Classification of Remote Sensing Image Scenes,** ***arXiv 2023***
- Paper: 
- Code: 
- Status: Verified or substantially verified
- Note: The arXiv version appeared in 2023; the formal journal publication is JSTARS 2024. The method performs multi-level cross-modal contrastive alignment.
```bibtex
@article{liu2023multi,
  title={Multi-level cross-modal feature alignment via contrastive learning towards zero-shot classification of remote sensing image scenes},
  author={Liu, Chun and Ma, Suqiang and Li, Zheng and Yang, Wei and Han, Zhigang},
  journal={arXiv preprint arXiv:2306.06066},
  year={2023}
}
```

**31. Multimodal Remote Sensing Scene Classification Using VLMs and Dual-Cross Attention Networks,** ***arXiv 2024***
- Paper: https://arxiv.org/abs/2412.02531
- Code: - Note: Potentially relevant VLM-based remote sensing scene classification method. Stable metadata/code need confirmation.
- Status: Verified or substantially verified
- Note: The original document listed this as an unknown 2025 item; its arXiv record is from 2024.
```bibtex
@article{cai2024multimodal,
  title={Multimodal remote sensing scene classification using VLMs and dual-cross attention networks},
  author={Cai, Jinjin and Meng, Kexin and Yang, Baijian and Shao, Gang},
  journal={arXiv preprint arXiv:2412.02531},
  year={2024}
}
```

**32. Review of zero-shot remote sensing image scene classification,** ***IEEE Journal of Selected Topics in Applied Earth Observations and Remote Sensing 2024***
- Paper: Not stably confirmed
- Code: None
- Status: Provisional — metadata or scope verification required
- Note: This record was present in the original document as an unnumbered BibTeX item and has been moved to the appropriate audit section.
```bibtex
@article{tan2024review,
  title={Review of zero-shot remote sensing image scene classification},
  author={Tan, Xiaomeng and Xi, Bobo and Li, Jiaojiao and Zheng, Tie and Li, Yunsong and Xue, Changbin and Chanussot, Jocelyn},
  journal={IEEE Journal of Selected Topics in Applied Earth Observations and Remote Sensing},
  volume={17},
  pages={11274--11289},
  year={2024},
  publisher={IEEE}
}
```

**33. RSZero-CSAT: Zero-Shot Scene Classification in Remote Sensing Imagery Using a Cross Semantic Attribute-Guided Transformer,** ***IJCNN 2024***
- Paper: Not stably confirmed
- Code: - Note: Potential zero-shot scene classification method using semantic attributes and transformer modeling. Stable metadata/code need confirmation.
- Status: Provisional — metadata or scope verification required
- Note: Potential zero-shot scene classification method using semantic attributes and transformer modeling. Stable metadata/code need confirmation.
```bibtex
@inproceedings{rambabu2024rszero,
  title={RSZero-CSAT: Zero-shot scene classification in remote sensing imagery using a cross semantic attribute-guided transformer},
  author={Rambabu, Damalla and Swetha, G and Datla, Rajeshreddy and Chalavadi, Vishnu and Mohan, C Krishna},
  booktitle={2024 International Joint Conference on Neural Networks (IJCNN)},
  pages={1--8},
  year={2024},
  organization={IEEE}
}
```

**34. Text-Guided Zero-Shot Scene Classification of High Spatial Resolution Remote Sensing Images,** ***JARS 2024***
- Paper: - Code: None
- Code: None
- Status: Verified or substantially verified
- Note: Uses text guidance for zero-shot high-spatial-resolution remote sensing scene classification.
```bibtex
@article{liu2024text,
  title={Text guided zero-shot scene classification of high spatial resolution remote sensing images},
  author={Liu, Bing and Chen, Xiaohui and Zhou, Dewei and Wang, Peng and Wang, Ruirui},
  journal={Journal of Applied Remote Sensing},
  volume={18},
  number={1},
  pages={014525--014525},
  year={2024},
  publisher={Society of Photo-Optical Instrumentation Engineers}
}
```

**35. Visual-Semantic Alignment for Few-Shot Remote Sensing Scene Classification,** ***ICML 2024***
- Paper: Not stably confirmed
- Code: - Note: Potential text/semantic-aware few-shot remote sensing scene classification method. Stable metadata/code need confirmation.
- Status: Provisional — metadata or scope verification required
- Note: Potential text/semantic-aware few-shot remote sensing scene classification method. Stable metadata/code need confirmation.
```bibtex
@inproceedings{li2024visual,
  title={Visual-Semantic Alignment for Few-shot Remote Sensing Scene Classification},
  author={Li, Haojun and Li, Linjia and Luo, Wei},
  booktitle={Proceedings of the 2024 16th International Conference on Machine Learning and Computing},
  pages={411--417},
  year={2024}
}
```

**36. Zero-Shot Remote Sensing Image Classification Algorithm Based on Improved CLIP Model,** ***MEAE 2024***
- Paper: - Code: None
- Code: None
- Status: Verified or substantially verified
- Note: Improves CLIP for zero-shot remote sensing image classification. Stable metadata needs confirmation.
```bibtex
@INPROCEEDINGS{11026506,
  author={Xu, Cheng and Ou, Zhengyu and Wang, Junjie and Han, Zandong},
  booktitle={2024 10th Asia Conference on Mechanical Engineering and Aerospace Engineering (MEAE)}, 
  title={Zero-Shot Remote Sensing Image Classification Algorithm Based on Improved CLIP Model}, 
  year={2024},
  volume={},
  number={},
  pages={1691-1694},
  keywords={Training;Semantics;Land surface;Manuals;Probability;Predictive models;Prediction algorithms;Mechanical engineering;Remote sensing;Image classification;Zero-shot;Remote Sensing Image;Classification;Pre-training;Multimodal},
  doi={10.1109/MEAE62008.2024.11026506}}

```

**37. Zero-Shot Remote Sensing Scene Classification Based on Automatic Knowledge Graph and Dual-Branch Semantic Correlation Supervision,** ***JSTAR 2024***
- Paper: https://doi.org/10.3390/rs16101847
- Code: None
- Status: Verified or substantially verified
- Note: Builds an automatic knowledge graph and dual-branch semantic supervision for zero-shot remote sensing scene classification.
```bibtex
@article{wang2024zero,
  title={Zero-Shot Remote Sensing Scene Classification Based on Automatic Knowledge Graph and Dual-Branch Semantic Correlation Supervision},
  author={Wang, Chao and Yang, Jiajun and Ahmed, Tanvir and Zhao, Yang and Zhang, Tong and Sun, Bing and Xie, Tao and Wang, Jie and Chen, Tianyu},
  journal={IEEE Journal of Selected Topics in Applied Earth Observations and Remote Sensing},
  volume={18},
  pages={3300--3314},
  year={2024},
  publisher={IEEE}
}
```

**38. A Novel Approach for Reliable Classification of Marine Low Cloud Morphologies With Vision-Language Models,** ***Atmosphere 2025***
- Paper: https://doi.org/10.3390/atmos16111252
- Code: None
- Status: Verified or substantially verified
- Note: Domain-specific VLM-based remote-sensing classification of marine low cloud morphology.
```bibtex
@article{erfani2025novel,
  title={A Novel Approach for Reliable Classification of Marine Low Cloud Morphologies with Vision--Language Models},
  author={Erfani, Ehsan and Hosseinpour, Farnaz},
  journal={Atmosphere},
  volume={16},
  number={11},
  pages={1252},
  year={2025},
  publisher={MDPI}
}
```

**39. Background-Aware Prompt Learning for Remote Sensing Scene Classification,** ***IGARSS 2025***
- Paper: https://doi.org/10.1109/IGARSS55030.2025.11314036
- Code: None
- Status: Verified or substantially verified
- Note: Prompt learning method for remote sensing scene classification that explicitly considers background information.
```bibtex
@article{shi2025backgroundprompt,
  title={Background-Aware Prompt Learning for Remote Sensing Scene Classification},
  journal={IGARSS 2025},
  year={2025}
}
```

**40. Characterizing Vision Language Model Use Towards Zero-Shot Maritime Satellite Imagery Classification,** ***2025***
- Paper: Not stably confirmed
- Code: - Note: Potentially relevant or related, but stable metadata, code, or scope details were not fully confirmed. Not counted in the main method list unless manually verified.
- Status: Provisional — metadata or scope verification required
- Note: Potentially relevant or related, but stable metadata, code, or scope details were not fully confirmed. Not counted in the main method list unless manually verified.
```bibtex
@inproceedings{warner2025characterizing,
  title={Characterizing vision language model use towards zero-shot maritime satellite imagery classification},
  author={Warner, John G and Patel, Vishal M},
  booktitle={Artificial Intelligence and Machine Learning for Multi-Domain Operations Applications VII},
  volume={13473},
  pages={308},
  year={2025},
  organization={SPIE}
}
```

**41. Collection-driven and resolution-aware prompt learning for few-shot remote sensing scene classification,** ***Knowledge-Based Systems 2025***
- Paper: Not stably confirmed
- Code: None
- Status: Provisional — metadata or scope verification required
- Note: A CLIP/prompt-learning few-shot scene classification method already present in the original file.
```bibtex
@article{zheng2025collection,
  title={Collection-driven and resolution-aware prompt learning for few-shot remote sensing scene classification},
  author={Zheng, Yufei and Wang, Shengsheng and Gao, Yansheng},
  journal={Knowledge-Based Systems},
  pages={115144},
  year={2025},
  publisher={Elsevier}
}
```

**42. DFSNet-VLM: A Hybrid Frequency-Aware and Vision-Language Framework for Remote Sensing Scene Classification and Semantic Image Explanation,** ***JSTARS 2025***
- Paper: - Code: None
- Code: None
- Status: Verified or substantially verified
- Note: Combines frequency-aware modeling with VLMs for remote sensing scene classification and semantic explanation.
```bibtex
@article{abbas2026dfsnet,
  title={DFSNet-VLM: A Hybrid Frequency-Aware and Vision-Language Framework for Remote Sensing Scene Classification and Semantic Image Explanation},
  author={Abbas, Muhammad John and Khan, Muhammad Attique and Hamza, Ameer and Alsenan, Shrooq and Alasiry, Areej and Marzougui, Mehrez and Shin, Jungpil and Nam, Yunyoung},
  journal={IEEE Journal of Selected Topics in Applied Earth Observations and Remote Sensing},
  year={2026},
  publisher={IEEE}
}
```

**43. Dual-Alignment CLIP: Task-Specific Alignment of Text and Visual Features for Few-Shot Remote Sensing Scene Classification,** ***JSTARS 2025***
- Paper: https://doi.org/10.1109/JSTARS.2025.3590590
- Code: None
- Status: Verified or substantially verified
- Note: Task-specific alignment of textual and visual CLIP features for few-shot remote sensing scene classification.
```bibtex
@article{deng2025daclip,
  title={Dual-Alignment CLIP: Task-Specific Alignment of Text and Visual Features for Few-Shot Remote Sensing Scene Classification},
  journal={JSTARS 2025},
  year={2025}
}
```

**44. EcoWikiRS: Learning Ecological Representation of Satellite Images From Weak Supervision With Species Observations and Wikipedia,** ***CVPR 2025***
- Paper: - Code: None
- Code: None
- Status: Verified or substantially verified
- Note: Uses ecological text/Wikipedia and species observations for satellite image representation and ecological classification.
```bibtex
@inproceedings{zermatten2025ecowikirs,
  title={Ecowikirs: Learning ecological representation of satellite images from weak supervision with species observations and wikipedia},
  author={Zermatten, Valerie and Castillo-Navarro, Javiera and Jain, Pallavi and Tuia, Devis and Marcos, Diego},
  booktitle={Proceedings of the Computer Vision and Pattern Recognition Conference},
  pages={2275--2285},
  year={2025}
}
```

**45. Enhancing Remote Sensing Vision-Language Models for Zero-Shot Scene Classification,** ***ICASSP 2025***
- Paper: https://arxiv.org/abs/2409.00698
- Code: https://github.com/elkhouryk/RS-TransCLIP
- Status: Verified or substantially verified
- Note: Studies enhancements for remote sensing VLMs on zero-shot scene classification.
```bibtex
@inproceedings{el2025enhancing,
  title={Enhancing remote sensing vision-language models for zero-shot scene classification},
  author={El Khoury, Karim and Zanella, Maxime and G{\'e}rin, Beno{\^\i}t and Godelaine, Tiffanie and Macq, Beno{\^\i}t and Mahmoudi, Sa{\"\i}d and De Vleeschouwer, Christophe and Ayed, Ismail Ben},
  booktitle={ICASSP 2025-2025 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP)},
  pages={1--5},
  year={2025},
  organization={IEEE}
}
```

**46. Enhancing zero-shot scene recognition through semantic autoencoders and visual relation transfer,** ***Scientific Reports 2025***
- Paper: Not stably confirmed
- Code: None
- Status: Provisional — metadata or scope verification required
- Note: This record was present in the original document as an unnumbered BibTeX item and has been moved to the appropriate audit section.
```bibtex
@article{wang2025enhancing,
  title={Enhancing zero-shot scene recognition through semantic autoencoders and visual relation transfer},
  author={Wang, Chen and Wang, Man and Peng, Guohua and De Baets, Bernard and Pan, Xiong},
  journal={Scientific Reports},
  volume={15},
  number={1},
  pages={44213},
  year={2025},
  publisher={Nature Publishing Group UK London}
}
```

**47. Experimental Evaluation of CLIP-Based Zero-Shot Classification of Imbalanced Remote Sensing Scenes: Addressing Quantity Disparities in Data,** ***INJIISCOM 2025***
- Paper: https://ojs.unikom.ac.id/index.php/injiiscom/article/view/14164
- Code: - Note: Potentially relevant or related, but stable metadata, code, or scope details were not fully confirmed. Not counted in the main method list unless manually verified.
- Status: Verified or substantially verified
- Note: Potentially relevant or related, but stable metadata, code, or scope details were not fully confirmed. Not counted in the main method list unless manually verified.
```bibtex
@article{ahmed2025experimental,
  title={Experimental Evaluation of CLIP-Based Zero-Shot Classification of Imbalanced Remote Sensing Scenes: Addressing Quantity Disparities in Data},
  author={Ahmed, Tanvir and Tanha, Asfika Jaman and Iftee, Shekh Ifteesham and Mahmud, Tanjoy and Rahman, Ekra MD Emadur and Maruf, Hossain MD},
  journal={International Journal of Informatics, Information System and Computer Engineering (INJIISCOM)},
  volume={6},
  number={1},
  pages={130--143},
  year={2025}
}
```

**48. Few-shot remote sensing image scene classification with CLIP and prompt learning,** ***Journal of Intelligent Information Systems 2025***
- Paper: https://arxiv.org/abs/2510.24321
- Code: None
- Status: Verified or substantially verified
- Note: Systematic CLIP prompt-learning study for few-shot remote sensing scene classification.
```bibtex
@article{dimitrovski2025few,
  title={Few-shot remote sensing image scene classification with CLIP and prompt learning},
  author={Dimitrovski, Ivica and Spasev, Vlatko and Kitanovski, Ivan},
  journal={Journal of Intelligent Information Systems},
  pages={1--36},
  year={2025},
  publisher={Springer}
}
```

**49. FLAVARS: A Multimodal Foundational Language and Vision Alignment Model for Remote Sensing,** ***arXiv 2025***
- Paper: https://arxiv.org/abs/2501.08490
- Code: - Note: Unified multimodal RS model with classification-related evaluation; stable metadata/code need confirmation.
- Status: Verified or substantially verified
- Note: Unified multimodal RS model with classification-related evaluation; stable metadata/code need confirmation.
```bibtex
@article{corley2025flavars,
  title={FLAVARS: A multimodal foundational language and vision alignment model for remote sensing},
  author={Corley, Isaac and Nsutezo, Simone Fobi and Ortiz, Anthony and Robinson, Caleb and Dodhia, Rahul and Ferres, Juan M Lavista and Najafirad, Peyman},
  journal={arXiv preprint arXiv:2501.08490},
  year={2025}
}
```

**50. FrogDogNet: Fourier Frequency Retained Visual Prompt Output Guidance for Domain Generalization of CLIP in Remote Sensing,** ***CVPRW 2025***
- Paper: https://openaccess.thecvf.com/content/CVPR2025W/EarthVision/html/Gunduboina_FrogDogNet_Fourier_frequency_Retained_visual_prompt_Output_Guidance_for_Domain_CVPRW_2025_paper.html
- Code: https://github.com/HariseetharamG/FrogDogNet
- Status: Verified or substantially verified
- Note: CLIP-based visual prompt framework for domain-generalized remote sensing scene classification.
```bibtex
@article{gunduboina2025frogdognet,
  title={FrogDogNet: Fourier Frequency Retained Visual Prompt Output Guidance for Domain Generalization of CLIP in Remote Sensing},
  journal={CVPRW 2025},
  year={2025}
}
```

**51. GeoPriorCLIP: A Foundational Remote Sensing Vision-Language Model Enhanced With Cascaded Geographic Information Priors,** ***2025***
- Paper: Not stably confirmed
- Code: - Note: Remote sensing VLM enhanced by geographic priors, with classification evaluation; listed separately.
- Status: Provisional — metadata or scope verification required
- Note: Remote sensing VLM enhanced by geographic priors, with classification evaluation; listed separately.
```bibtex
@article{liang2026geopriorclip,
  title={GeoPriorclip: a foundational remote sensing vision-language model enhanced with cascaded geographic information priors},
  author={Liang, Aokun and Xiao, Xi and Hu, Xiangyun and Ke, Tao and Wang, Tianyang and Xiong, Yibing and Jiang, Huiwei and Wang, Xiao},
  journal={Geo-spatial Information Science},
  pages={1--24},
  year={2026},
  publisher={Taylor \& Francis}
}
```

**52. GeoVision Labeler: Zero-Shot Geospatial Classification with Vision and Language Models,** ***arXiv 2025***
- Paper: https://arxiv.org/abs/2505.24340
- Code: https://github.com/microsoft/geo-vision-labeler
- Status: Verified
- Note: A strictly zero-shot and interpretable pipeline in which a vision LLM describes an image and an LLM maps the description to user-defined geospatial classes.
```bibtex
@article{hacheme2025geovision,
  title={GeoVision Labeler: Zero-Shot Geospatial Classification with Vision and Language Models},
  author={Hacheme, Gilles Quentin and Tadesse, Girmaw Abebe and Robinson, Caleb and Zaytar, Akram and Dodhia, Rahul and Lavista Ferres, Juan M.},
  journal={arXiv preprint arXiv:2505.24340},
  year={2025}
}
```

**53. Hierarchical Prompt Engineering for Remote Sensing Scene Understanding With Large Vision-Language Models,** ***Remote Sensing 2025***
- Paper: https://doi.org/10.3390/rs17223727
- Code: None
- Status: Verified or substantially verified
- Note: Prompt-engineering based use of LVLMs for remote sensing scene understanding and classification.
```bibtex
@article{chen2025hierarchical,
  title={Hierarchical Prompt Engineering for Remote Sensing Scene Understanding with Large Vision--Language Models},
  author={Chen, Tianyang and Ai, Jianliang},
  journal={Remote Sensing},
  volume={17},
  number={22},
  pages={3727},
  year={2025},
  publisher={MDPI}
}
```

**54. HZSCM: Hyperspectral Image Zero-Shot Classification via Vision-Language Models,** ***TGRS 2025***
- Paper: - Code: None
- Code: None
- Status: Verified or substantially verified
- Note: Vision-language model based zero-shot hyperspectral image classification.
```bibtex
@article{huang2025hzscm,
  title={HZSCM: Hyperspectral Image Zero-Shot Classification via Vision-Language Models},
  author={Huang, Lingbo and Chen, Yushi and Li, Zhaokui and Ghamisi, Pedram and Du, Qian},
  journal={IEEE Transactions on Geoscience and Remote Sensing},
  year={2025},
  publisher={IEEE}
}
```

**55. Inverse Synthetic Aperture Radar Image Multi-Modal Zero-Shot Learning Based on the Scattering Center Model and Neighbor-Adapted Locally Linear Embedding,** ***Remote Sensing 2025***
- Paper: Not stably confirmed
- Code: - Note: Potentially relevant or related, but stable metadata, code, or scope details were not fully confirmed. Not counted in the main method list unless manually verified.
- Status: Provisional — metadata or scope verification required
- Note: Potentially relevant or related, but stable metadata, code, or scope details were not fully confirmed. Not counted in the main method list unless manually verified.
```bibtex
@article{jin2025inverse,
  title={Inverse Synthetic Aperture Radar Image Multi-Modal Zero-Shot Learning Based on the Scattering Center Model and Neighbor-Adapted Locally Linear Embedding},
  author={Jin, Xinfei and Li, Hongxu and Xu, Xinbo and Xu, Zihan and Su, Fulin},
  journal={Remote Sensing},
  volume={17},
  number={4},
  pages={725},
  year={2025},
  publisher={MDPI}
}
```

**56. Large Multimodal Model for Zero-Shot Scene Classification of High Spatial Resolution Remote Sensing Images,** ***Remote Sensing Letters 2025***
- Paper: - Code: None
- Code: None
- Status: Verified or substantially verified
- Note: Uses large multimodal models for zero-shot scene classification of high-resolution remote sensing imagery.
```bibtex
@article{chen2025large,
  title={Large multimodal model for zero-shot scene classification of high spatial resolution remote sensing images},
  author={Chen, Xiaohui and Zheng, Mingqi and Liu, Bing and Zhang, Yuwei and Chen, Chang and Zhang, Pengqiang},
  journal={Remote Sensing Letters},
  volume={16},
  number={4},
  pages={449--459},
  year={2025},
  publisher={Taylor \& Francis}
}
```

**57. Learning Positive-Negative Prompts for Open-Set Remote Sensing Scene Classification,** ***TGRS 2025***
- Paper: https://doi.org/10.1109/TGRS.2025.3599188
- Code: None
- Status: Verified
- Note: Learns positive and negative textual prompts to preserve known-class discrimination while rejecting unknown remote sensing scenes.
```bibtex
@article{sun2025positive,
  title={Learning Positive-Negative Prompts for Open-Set Remote Sensing Scene Classification},
  author={Sun, Hao and Chen, Hanlizi and Chen, Wenjing and Wang, Chengji and Xie, Wei and Lu, Xiaoqiang},
  journal={IEEE Transactions on Geoscience and Remote Sensing},
  volume={63},
  pages={1--14},
  year={2025},
  doi={10.1109/TGRS.2025.3599188}
}
```

**58. LoRA-CLIP: Efficient Low-Rank Adaptation of Large CLIP Foundation Model for Scene Classification,** ***GRSL 2025***
- Paper: https://doi.org/10.1109/LGRS.2025.3589738
- Code: None
- Status: Verified
- Note: Adapts CLIP to optical remote sensing scene classification with low-rank trainable updates, reducing the cost of full-model fine-tuning.
```bibtex
@article{alrahhal2025loraclip,
  title={LoRA-CLIP: Efficient Low-Rank Adaptation of Large CLIP Foundation Model for Scene Classification},
  author={Al Rahhal, Mohamad Mahmoud and Bazi, Yakoub and Zuair, Mansour},
  journal={IEEE Geoscience and Remote Sensing Letters},
  volume={22},
  year={2025},
  doi={10.1109/LGRS.2025.3589738}
}
```

**59. Multimodal Feature Calibration Network for Few-Shot Remote Sensing Image Scene Classification,** ***2025 IEEE 6th International Seminar on Artificial Intelligence, Networking and Information Technology (AINIT) 2025***
- Paper: Not stably confirmed
- Code: None
- Status: Provisional — metadata or scope verification required
- Note: This record was present in the original document as an unnumbered BibTeX item and has been moved to the appropriate audit section.
```bibtex
@inproceedings{teng2025multimodal,
  title={Multimodal Feature Calibration Network for Few-Shot Remote Sensing Image Scene Classification},
  author={Teng, Long and Gao, Shang},
  booktitle={2025 IEEE 6th International Seminar on Artificial Intelligence, Networking and Information Technology (AINIT)},
  pages={1--6},
  year={2025},
  organization={IEEE}
}
```

**60. Optimal Transport Adapter Tuning for Bridging Modality Gaps in Few-Shot Remote Sensing Scene Classification,** ***ArXiv 2025***
- Paper: https://arxiv.org/abs/2503.14938
- Code: None
- Status: Verified or substantially verified
- Note: Uses optimal transport adapter tuning to bridge visual-textual modality gaps in few-shot remote sensing scene classification.
```bibtex
@article{ji2025otat,
  title={Optimal Transport Adapter Tuning for Bridging Modality Gaps in Few-Shot Remote Sensing Scene Classification},
  journal={ArXiv 2025},
  year={2025}
}
```

**61. OSClip: Domain-Adaptive Prompt Tuning of Vision-Language Models for Open-Set Remote Sensing Image Classification,** ***JSTARS 2025***
- Paper: https://doi.org/10.1109/JSTARS.2025.3617915
- Code: https://github.com/zxk688/OSClip
- Status: Verified
- Note: A CLIP-based open-set domain-adaptation framework with domain-adaptive prompts and unknown-aware multiview consistency.
```bibtex
@article{peng2025osclip,
  title={OSClip: Domain-Adaptive Prompt Tuning of Vision-Language Models for Open-Set Remote Sensing Image Classification},
  author={Peng, Dingkang and Zhang, Xiaokang and Wu, Wanjing and Ma, Xianping and Yu, Weikang},
  journal={IEEE Journal of Selected Topics in Applied Earth Observations and Remote Sensing},
  year={2025},
  doi={10.1109/JSTARS.2025.3617915}
}
```

**62. PDFIN: Prompt-Guided Dynamic Feature Integration Network for Few-Shot Class-Incremental Remote Sensing Scene Classification,** ***2025 IEEE International Conference on Multimedia and Expo (ICME) 2025***
- Paper: Not stably confirmed
- Code: None
- Status: Provisional — metadata or scope verification required
- Note: This record was present in the original document as an unnumbered BibTeX item and has been moved to the appropriate audit section.
```bibtex
@inproceedings{lu2025pdfin,
  title={PDFIN: Prompt-Guided Dynamic Feature Integration Network for Few-Shot Class-Incremental Remote Sensing Scene Classification},
  author={Lu, Kaili and Ji, Jian and Li, Ruoxue and Wang, Falin and Xu, Chengwei},
  booktitle={2025 IEEE International Conference on Multimedia and Expo (ICME)},
  pages={1--6},
  year={2025},
  organization={IEEE}
}
```

**63. Prompt-Guided Vision-Language Model for Hyperspectral Image Classification With Limited Labeled Samples,** ***SSRN 2025***
- Paper: Not stably confirmed
- Code: - Note: Prompt-guided VLM method for hyperspectral image classification with limited labels. Stable metadata/code need confirmation.
- Status: Provisional — metadata or scope verification required
- Note: Prompt-guided VLM method for hyperspectral image classification with limited labels. Stable metadata/code need confirmation.
```bibtex
@article{pei7065906prompt,
  title={Prompt-Guided Vision-Language Model for Hyperspectral Image Classification with Limited Labeled Samples},
  author={Pei, Hang and Liu, Bing and DONG, QI and Sun, Yongqi and Lian, Weiqi and Chen, Junming},
  journal={Available at SSRN 7065906}
}
```

**64. Robust and Discriminative Visual-Semantic Alignment for Zero-Shot Remote Sensing Image Scene Classification,** ***TGRS 2025***
- Paper: https://ieeexplore.ieee.org/document/11087645/
- Code: None
- Status: Verified or substantially verified
- Note: A dedicated attribute-guided visual-semantic zero-shot scene classification method.
```bibtex
@article{liu2025robust,
  title={Robust and Discriminative Visual-Semantic Alignment for Zero-Shot Remote Sensing Image Scene Classification},
  author={Liu, Yang and Luo, Weixing and Gao, Xinbo and Han, Jungong and Shao, Ling},
  journal={IEEE Transactions on Geoscience and Remote Sensing},
  year={2025},
  publisher={IEEE}
}
```

**65. SARCLIP: The First Vision-Language Foundation Model for SAR Image,** ***TGRS 2025***
- Paper: Not stably confirmed
- Code: - Note: SAR vision-language foundation model with downstream semantic/classification evaluation; listed separately as unified model.
- Status: Provisional — metadata or scope verification required
- Note: SAR vision-language foundation model with downstream semantic/classification evaluation; listed separately as unified model.
```bibtex
@article{wang2025sarclip,
  title={SARCLIP: The First Vision--Language Foundation Model for SAR Image},
  author={Wang, Pengfei and Lu, Zhuhao and Li, Yajun and Ding, Baogang and Zhang, Ding},
  journal={IEEE Transactions on Geoscience and Remote Sensing},
  volume={63},
  pages={1--11},
  year={2025},
  publisher={IEEE}
}
```

**66. SenCLIP: Enhancing Zero-Shot Land-Use Mapping for Sentinel-2 With Ground-Level Prompting,** ***WACV 2025***
- Paper: https://openaccess.thecvf.com/content/WACV2025/html/Li_SenCLIP_Enhancing_Zero-Shot_Land-Use_Mapping_for_Sentinel-2_with_Ground-Level_Prompting_WACV_2025_paper.html
- Code: https://github.com/HaonanLi-Solar/SenCLIP
- Status: Verified or substantially verified
- Note: Uses ground-level prompting to enhance zero-shot land-use classification/mapping for Sentinel-2.
```bibtex
@article{li2025senclip,
  title={SenCLIP: Enhancing Zero-Shot Land-Use Mapping for Sentinel-2 With Ground-Level Prompting},
  journal={WACV 2025},
  year={2025}
}
```

**67. SkyScript: A Large and Semantically Diverse Vision-Language Dataset for Remote Sensing,** ***AAAI 2025 / ArXiv 2024***
- Paper: https://arxiv.org/abs/2406.12856
- Code: https://github.com/wangzhecheng/SkyScript
- Status: Verified or substantially verified
- Note: Large semantically diverse RS image-text dataset with classification-related evaluation; listed as data/model resource.
```bibtex
@article{wang2024skyscript,
  title={SkyScript: A Large and Semantically Diverse Vision-Language Dataset for Remote Sensing},
  journal={AAAI 2025 / ArXiv 2024},
  year={2024}
}
```

**68. SOTA: Self-Adaptive Optimal Transport for Zero-Shot Classification With Multiple Foundation Models,** ***arXiv 2025***
- Paper: Not stably confirmed
- Code: - Note: Potentially relevant zero-shot classification method using multiple foundation models and optimal transport. Stable metadata/code need confirmation.
- Status: Provisional — metadata or scope verification required
- Note: Potentially relevant zero-shot classification method using multiple foundation models and optimal transport. Stable metadata/code need confirmation.
```bibtex
@article{hu2025sota,
  title={Sota: Self-adaptive optimal transport for zero-shot classification with multiple foundation models},
  author={Hu, Zhanxuan and Xu, Qiyu and Duan, Yu and Tai, Yonghang and Li, Huafeng},
  journal={arXiv e-prints},
  pages={arXiv--2506},
  year={2025}
}
```

**69. SPECIAL: Zero-Shot Hyperspectral Image Classification With CLIP,** ***TGRS 2025***
- Paper: - Code: None
- Code: None
- Status: Verified or substantially verified
- Note: CLIP-based zero-shot hyperspectral image classification. Stable metadata/code need confirmation.
```bibtex
@article{pang2026special,
  title={SPECIAL: zero-shot hyperspectral image classification with CLIP},
  author={Pang, Li and Yao, Jing and Li, Kaiyu and Zhou, Jun and Meng, Deyu and Cao, Xiangyong},
  journal={IEEE Transactions on Geoscience and Remote Sensing},
  year={2026},
  publisher={IEEE}
}
```

**70. SuperCLIP: Semantic Attribute-Guided Transformer With Super-Resolution and CLIP for Zero-Shot Remote Sensing Scene Classification,** ***GRSL 2025***
- Paper: - Code: None
- Code: None
- Status: Verified or substantially verified
- Note: Uses semantic attributes, super-resolution, and CLIP for zero-shot remote sensing scene classification.
```bibtex
@article{rambabu2025superclip,
  title={SuperCLIP: Semantic Attribute-guided Transformer with Super Resolution and CLIP for Zero-Shot Remote Sensing Scene Classification},
  author={Rambabu, Damalla and Gayathri, C and Datla, Rajeshreddy and Babu, Sobhan},
  journal={IEEE Geoscience and Remote Sensing Letters},
  year={2025},
  publisher={IEEE}
}
```

**71. TransRefine: Transformer-augmented feature refinement for zero-shot scene classification in remote sensing images,** ***Pattern Recognition 2025***
- Paper: Not stably confirmed
- Code: None
- Status: Provisional — metadata or scope verification required
- Note: A dedicated zero-shot remote sensing scene classification method based on transformer-enhanced feature refinement.
```bibtex
@article{damalla2025transrefine,
  title={TransRefine: Transformer-augmented feature refinement for zero-shot scene classification in remote sensing images},
  author={Damalla, Rambabu and Bendre, Pratik Abhijeet and Datla, Rajeshreddy and Chalavadi, Vishnu and others},
  journal={Pattern Recognition},
  volume={162},
  pages={111406},
  year={2025},
  publisher={Elsevier}
}
```

**72. Zero-Shot Adapter Framework for Cross-Modal Classification of Remote Sensing Imagery,** ***2025***
- Paper: Not stably confirmed
- Code: - Note: Potentially relevant cross-modal/vision-language zero-shot classification method. Stable metadata/code need confirmation.
- Status: Provisional — metadata or scope verification required
- Note: Potentially relevant cross-modal/vision-language zero-shot classification method. Stable metadata/code need confirmation.
```bibtex
@article{sun2025zero,
  title={Zero-shot adapter framework for cross-modal classification of remote sensing imagery},
  author={Sun, Yong and Cheng, Qianxi and Xie, Weijian and Huang, Hongxin and Gu, Chengcheng},
  year={2025}
}
```

**73. Zero-Shot Domain Adaptation for Remote Sensing Image Classification With Vision-Language Models,** ***Neurocomputing 2025***
- Paper: Not stably confirmed
- Code: - Note: Potentially relevant VLM-based zero-shot domain adaptation method for single-image remote sensing classification. Stable metadata/code need confirmation.
- Status: Provisional — metadata or scope verification required
- Note: Potentially relevant VLM-based zero-shot domain adaptation method for single-image remote sensing classification. Stable metadata/code need confirmation.
```bibtex
@article{wang2025zero,
  title={Zero-shot domain adaptation for remote sensing image classification with vision-language models},
  author={Wang, Ziyao and Pei, Chengxuan and Ma, Xianping and Pun, Man-On},
  journal={Neurocomputing},
  pages={132470},
  year={2025},
  publisher={Elsevier}
}
```

**74. AGPLS: Attribute-Guided Prompt Learning With Stability for Few-Shot Remote Sensing Image Scene Classification,** ***SSRN / 2026***
- Paper: https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6381653
- Code: None
- Status: Verified or substantially verified
- Note: Attribute-guided prompt learning framework for stable few-shot remote sensing scene classification. Stable venue information needs confirmation.
```bibtex
@article{dong2026agpls,
  title={AGPLS: Attribute-Guided Prompt Learning With Stability for Few-Shot Remote Sensing Image Scene Classification},
  journal={SSRN / 2026},
  year={2026}
}
```

**75. Beyond Templates: Revisiting Zero-Shot Remote Sensing Through Meta-Prompting,** ***ArXiv 2026***
- Paper: - Code: None
- Code: None
- Status: Verified or substantially verified
- Note: Studies meta-prompting beyond fixed templates for zero-shot remote sensing classification.
```bibtex
@article{baltzi2026beyond,
  title={Beyond Templates: Revisiting Zero-Shot Remote Sensing through Meta-Prompting},
  author={Baltzi, Eirini and Christopoulos, Dionysis and Spanos, Sotiris and Ntouskos, Valsamis and Karantzalos, Konstantinos},
  journal={arXiv preprint arXiv:2606.20702},
  year={2026}
}
```

**76. Class-Guided Visual-Language Prompt Learning Model for Remote Sensing Image Classification,** ***GRSL / 2026***
- Paper: Not stably confirmed
- Code: - Note: Potentially relevant class-guided visual-language prompt learning method for remote sensing image classification. Stable metadata/code need confirmation.
- Status: Provisional — metadata or scope verification required
- Note: Potentially relevant class-guided visual-language prompt learning method for remote sensing image classification. Stable metadata/code need confirmation.
```bibtex
@article{li2026class,
  title={Class-guided Visual-language Prompt Learning Model for Remote Sensing Image Classification},
  author={Li, Daxiang and Shan, Yue and Liu, Ying},
  journal={IEEE Geoscience and Remote Sensing Letters},
  year={2026},
  publisher={IEEE}
}
```

**77. Cloud-Type Classification Using Vision-Language Model With Cloud Multimodal Adapter,** ***TGRS / 2026***
- Paper: Not stably confirmed
- Code: - Note: Potentially relevant remote-sensing/cloud classification with a vision-language model and multimodal adapter. Stable metadata/code need confirmation.
- Status: Provisional — metadata or scope verification required
- Note: Potentially relevant remote-sensing/cloud classification with a vision-language model and multimodal adapter. Stable metadata/code need confirmation.
```bibtex
@article{liu2026cloud,
  title={Cloud-Type Classification using Vision-Language Model with Cloud Multi-Modal Adapter},
  author={Liu, Shuang and Chu, Yuzhu and Zhang, Zhong and Xiao, Baihua},
  journal={IEEE Transactions on Geoscience and Remote Sensing},
  year={2026},
  publisher={IEEE}
}
```

**78. CZSRSSC: Continual Zero-Shot Remote Sensing Scene Classification,** ***ICASSP 2026***
- Paper: https://www.cmsworkshops.com/ICASSP2026/view_paper.php?PaperNum=9556&bare=1
- Code: None
- Status: Verified or substantially verified
- Note: Extends zero-shot remote sensing scene classification to a continual-learning setting.
```bibtex
@inproceedings{xu2026czsrssc,
  title={CZSRSSC: Continual Zero-Shot Remote Sensing Scene Classification},
  author={Xu, Zhaohui and Zhou, Lei and Xia, Zhenchang and Shan, Zhe and Zhang, Wenwen and Ren, Chuanqiu and Xie, Xia},
  booktitle={ICASSP 2026-2026 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP)},
  pages={2086--2090},
  year={2026},
  organization={IEEE}
}
```

**79. Distribution-Aware CLIP-Adapter With Fine-Grained Text for Few-Shot Fine-Grained Classification,** ***Remote Sensing 2026***
- Paper: https://doi.org/10.3390/rs18111813
- Code: None
- Status: Verified or substantially verified
- Note: Uses fine-grained textual information and distribution-aware CLIP adapters for few-shot fine-grained remote sensing classification.
```bibtex
@article{chen2026distribution,
  title={Distribution-Aware CLIP-Adapter with Fine-Grained Text for Few-Shot Fine-Grained Classification},
  author={Chen, Jingming and Huang, Zhaoyang and Wang, Feng and Wen, Zixiao and Zhu, Jingxing and Zhou, Guangyao},
  journal={Remote Sensing},
  volume={18},
  number={11},
  pages={1813},
  year={2026},
  publisher={MDPI}
}
```

**80. Domain-Invariant Prompt Learning with Fine-Grained Interaction for Cross-Domain Remote Sensing Scene Classification,** ***Knowledge-Based Systems 2026 (online 2025)***
- Paper: https://doi.org/10.1016/j.knosys.2025.114946
- Code: None
- Status: Verified
- Note: DIP-FG learns domain-invariant prompts and performs fine-grained visual-text interaction for cross-domain remote sensing scene classification.
```bibtex
@article{yang2026dipfg,
  title={Domain-Invariant Prompt Learning with Fine-Grained Interaction for Cross-Domain Remote Sensing Scene Classification},
  author={Yang, Lianxu and Wang, Shengsheng and Fu, Zihao},
  journal={Knowledge-Based Systems},
  volume={332},
  pages={114946},
  year={2026},
  doi={10.1016/j.knosys.2025.114946}
}
```

**81. Few-Shot Remote Sensing Image Classification Based on Parameter-Efficient Vision Transformer and Multimodal Guidance,** ***电子与信息学报 / 2026***
- Paper: Not stably confirmed
- Code: - Note: Potentially relevant parameter-efficient/multimodal-guided few-shot remote sensing image classification method. Stable metadata/code need confirmation.
- Status: Provisional — metadata or scope verification required
- Note: Potentially relevant parameter-efficient/multimodal-guided few-shot remote sensing image classification method. Stable metadata/code need confirmation.
```bibtex
@article{wen2025few,
  title={Few-Shot Remote Sensing Image Classification Based on Parameter-Efficient Vision Transformer and Multimodal Guidance},
  author={WEN, Hongli and HU, Qinghao and HUANG, Liwei and WANG, Peisong and CHENG, Jian},
  journal={电子与信息学报},
  volume={47},
  number={12},
  pages={4689--4703},
  year={2025},
  publisher={电子与信息学报}
}
```

**82. HeatPrompt: Zero-Shot Vision-Language Modeling of Urban Heat Demand From Satellite Images,** ***GreenTech / 2026***
- Paper: Not stably confirmed
- Code: - Note: Potentially relevant zero-shot VLM-based satellite image classification/regression for urban heat demand. Stable metadata/code need confirmation.
- Status: Provisional — metadata or scope verification required
- Note: Potentially relevant zero-shot VLM-based satellite image classification/regression for urban heat demand. Stable metadata/code need confirmation.
```bibtex
@inproceedings{thota2026heatprompt,
  title={HeatPrompt: Zero-Shot Vision-Language Modeling of Urban Heat Demand from Satellite Images},
  author={Thota, Kundan and Mu, Xuanhao and Schlachter, Thorsten and Hagenmeyer, Veit},
  booktitle={2026 IEEE Green Technologies Conference (GreenTech)},
  pages={423--428},
  year={2026},
  organization={IEEE}
}
```

**83. Knowledge-Guided Vision-Language Models Prompt Learning for Open-Vocabulary Remote Sensing Image Scene Classification,** ***TGRS 2026***
- Paper: https://doi.org/10.1109/TGRS.2026.3715502
- Code: None
- Status: Verified
- Note: Uses remote-sensing knowledge to guide vision-language prompt learning for open-vocabulary scene classification beyond a fixed category set.
```bibtex
@article{ma2026knowledge,
  title={Knowledge-Guided Vision-Language Models Prompt Learning for Open-Vocabulary Remote Sensing Image Scene Classification},
  author={Ma, Ailong and Shen, Weihao and Yang, Ruiyi and Zheng, Zhuo and Wang, Junjue and Zhong, Yanfei},
  journal={IEEE Transactions on Geoscience and Remote Sensing},
  year={2026},
  doi={10.1109/TGRS.2026.3715502}
}
```

**84. Learning Domain-Invariant Prompts and Visual Representations for Cross-Domain Scene Classification,** ***Remote Sensing 2026***
- Paper: https://doi.org/10.3390/rs18081132
- Code: None
- Status: Verified
- Note: DIPVR jointly learns remote-sensing-prior-guided domain-invariant textual prompts and domain-invariant visual representations.
```bibtex
@article{hong2026dipvr,
  title={Learning Domain-Invariant Prompts and Visual Representations for Cross-Domain Scene Classification},
  author={Hong, Weijie and Wu, Chen},
  journal={Remote Sensing},
  volume={18},
  number={8},
  pages={1132},
  year={2026},
  doi={10.3390/rs18081132}
}
```

**85. Multi-Granularity Prompt Learning With Vision-Language Model for Few-Shot Remote Sensing Image Scene Classification,** ***ISPRS 2026***
- Paper: https://doi.org/10.1016/j.isprsjprs.2026.03.014
- Code: https://github.com/Trinstar/MPLNet
- Status: Verified or substantially verified
- Note: Uses multi-granularity visual and textual prompt representations for few-shot remote sensing scene classification.
```bibtex
@article{wang2026mplnet,
  title={Multi-Granularity Prompt Learning With Vision-Language Model for Few-Shot Remote Sensing Image Scene Classification},
  journal={ISPRS 2026},
  year={2026}
}
```

**86. OATS-RS: Ontology-Aware Adaptive and Selective Zero-Shot Scene Classification for Remote Sensing,** ***Remote Sensing 2026***
- Paper: - Code: None
- Code: None
- Status: Verified or substantially verified
- Note: Ontology-aware zero-shot scene classification framework for remote sensing.
```bibtex
@article{horvath2026oats,
  title={OATS-RS: Ontology-Aware Adaptive and Selective Zero-Shot Scene Classification for Remote Sensing},
  author={Horv{\'a}th, J{\'a}nos},
  journal={Remote Sensing},
  volume={18},
  number={12},
  pages={2038},
  year={2026},
  publisher={MDPI}
}
```

**87. OSM-CLIP: Enhancing Remote Sensing Image-Text Representation Learning With OpenStreetMap Data,** ***Applied Sciences 2026***
- Paper: https://www.mdpi.com/2076-3417/16/14/7002
- Code: - Note: RS image-text representation model using OSM data. Listed as unified representation model.
- Status: Verified or substantially verified
- Note: RS image-text representation model using OSM data. Listed as unified representation model.
```bibtex
@article{pierdominici2026osm,
  title={OSM-CLIP: Enhancing Remote Sensing Image--Text Representation Learning with OpenStreetMap Data},
  author={Pierdominici, Alessio and Ricci, Riccardo and Alruqimi, Mohammed and Melgani, Farid},
  journal={Applied Sciences},
  volume={16},
  number={14},
  pages={7002},
  year={2026},
  publisher={MDPI}
}
```

**88. RC-CLIP: Reliability-Calibrated Vision-Language Inference for Few-Shot Remote Sensing Scene Classification,** ***GRSL 2026***
- Paper: https://doi.org/10.1109/LGRS.2026.3689050
- Code: None
- Status: Verified or substantially verified
- Note: Training-free reliability-calibrated CLIP inference framework that balances few-shot visual evidence with zero-shot semantic priors.
```bibtex
@article{liu2026rcclip,
  title={RC-CLIP: Reliability-Calibrated Vision-Language Inference for Few-Shot Remote Sensing Scene Classification},
  journal={GRSL 2026},
  year={2026}
}
```

**89. Semantic-Guided Hierarchical Consistency Domain Adaptation for Open-Set Remote Sensing Scene Classification,** ***JSTARS 2026 (online 2025)***
- Paper: https://doi.org/10.1109/JSTARS.2025.3644442
- Code: None
- Status: Verified
- Note: Uses attribute-guided textual prompts and hierarchical consistency learning for open-set cross-domain remote sensing scene classification.
```bibtex
@article{zhao2026semantic,
  title={Semantic-Guided Hierarchical Consistency Domain Adaptation for Open-Set Remote Sensing Scene Classification},
  author={Zhao, Yang and Liang, Jiaqi and Ma, Hancheng and Huang, Pingping and Dong, Yifan and Li, Jing},
  journal={IEEE Journal of Selected Topics in Applied Earth Observations and Remote Sensing},
  volume={19},
  pages={2088--2102},
  year={2026},
  doi={10.1109/JSTARS.2025.3644442}
}
```

**90. Survey on remote sensing scene classification: from traditional methods to large generative AI models,** ***Journal of King Saud University Computer and Information Sciences 2026***
- Paper: Not stably confirmed
- Code: None
- Status: Provisional — metadata or scope verification required
- Note: This record was present in the original document as an unnumbered BibTeX item and has been moved to the appropriate audit section.
```bibtex
@article{huang2026survey,
  title={Survey on remote sensing scene classification: from traditional methods to large generative AI models},
  author={Huang, Qionghao and Hu, Can},
  journal={Journal of King Saud University Computer and Information Sciences},
  year={2026},
  publisher={Springer}
}
```

**91. T2Net: Taxonomy-Guided Tree-Structured Prompt Learning for Few-Shot Remote Sensing Scene Classification,** ***ISPRS 2026***
- Paper: - Code: None
- Code: None
- Status: Verified or substantially verified
- Note: Uses a taxonomy-guided tree-structured prompt learning strategy for few-shot remote sensing scene classification.
```bibtex
@article{zheng2026t2net,
  title={T2Net: Taxonomy-Guided Tree-Structured Prompt Learning for Few-Shot Remote Sensing Scene Classification},
  author={Zheng, Yufei and Wang, Shengsheng and Gao, Yansheng and Liu, Dong},
  journal={ISPRS Journal of Photogrammetry and Remote Sensing},
  volume={239},
  pages={510--523},
  year={2026},
  publisher={Elsevier}
}
```

**92. TFVP-MLLM: Training-Free Visual Prompting Multimodal Large Language Model for Remote Sensing Image Classification,** ***TGRS 2026***
- Paper: - Code: None
- Code: None
- Status: Verified or substantially verified
- Note: Training-free visual prompting for MLLM-based remote sensing image classification.
```bibtex
@article{xu2026tfvp,
  title={TFVP-MLLM: Training-Free Visual Prompting Multimodal Large Language Model for Remote Sensing Image Classification},
  author={Xu, Yifei and Ni, Zixiang and Wei, Pingping and Xiao, Chufan and Li, Yaochen and Qiu, Agen and Li, Dong and Rao, Yuan},
  journal={IEEE Transactions on Geoscience and Remote Sensing},
  year={2026},
  publisher={IEEE}
}
```

**93. Universal Domain Adaptation Meets Multimodality Remote Sensing Data for Scene Classification,** ***TGRS 2026***
- Paper: Not stably confirmed
- Code: - Note: Potentially relevant or related, but stable metadata, code, or scope details were not fully confirmed. Not counted in the main method list unless manually verified.
- Status: Provisional — metadata or scope verification required
- Note: Potentially relevant or related, but stable metadata, code, or scope details were not fully confirmed. Not counted in the main method list unless manually verified.
```bibtex
@article{shen2026universal,
  title={Universal Domain Adaptation Meets Multi-Modality Remote Sensing Data for Scene Classification},
  author={Shen, Yanbing and Li, Jianmeng and Wang, Zengmao and Sun, Shiying and Du, Bo},
  journal={IEEE Transactions on Geoscience and Remote Sensing},
  year={2026},
  publisher={IEEE}
}
```

**94. Zero-Shot Urban-Rural Classification of Satellite Imagery Using CLIP and Ensemble Prompt Engineering,** ***ICPRAM 2026***
- Paper: - Code: None
- Code: None
- Status: Verified or substantially verified
- Note: Application-oriented CLIP and ensemble-prompt method for zero-shot urban-rural satellite image classification.
```bibtex
@inproceedings{khmila2026zero,
  title={Zero-Shot Urban-Rural Classification of Satellite Imagery Using CLIP and Ensemble Prompt Engineering.},
  author={Khmila, Houda},
  booktitle={ICPRAM},
  pages={613--618},
  year={2026}
}
```

