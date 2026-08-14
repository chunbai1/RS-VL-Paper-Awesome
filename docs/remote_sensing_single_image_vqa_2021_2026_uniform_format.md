# Remote Sensing Single-Image Visual Question Answering Papers, 2021–Present

> Updated and uniformly formatted on **2026-07-31**.  
> Scope: papers whose primary or co-primary task answers natural-language questions about a **single remote-sensing observation**.  
> `A` denotes strict single-image VQA; `B` denotes extended single-image VQA that performs crop, zoom, segmentation, or region-level active observation within the same source image.
>
> **BibTeX note:** each block preserves the title, venue, year, DOI, and URL verified in the source list. Author fields are included only when they were already available in the supplied bibliographic records; missing author lists are intentionally not guessed and should be exported from the publisher before final submission.

## Summary

- Strict single-image VQA: **83** papers
- Extended single-image VQA: **4** papers
- Total: **87** papers

## Chronological List


### 2021

**1. Cross-Modal Visual Question Answering for Remote Sensing Data,** ***DICTA / 2021***
- Paper: https://doi.org/10.1109/DICTA52665.2021.9647287
- Code: -
- Status: Verified
- Note: A-level single-image VQA; Input: one remote-sensing image; Contribution: VQA method; Uses cross-modal attention between satellite-image and natural-language representations for remote sensing VQA.
```bibtex
@inproceedings{rsvqa202101crossmodalvisual,
  title={Cross-Modal Visual Question Answering for Remote Sensing Data},
  booktitle={International Conference on Digital Image Computing: Techniques and Applications (DICTA)},
  year={2021},
  doi={10.1109/DICTA52665.2021.9647287},
  url={https://doi.org/10.1109/DICTA52665.2021.9647287}
}
```

**2. How to Find a Good Image-Text Embedding for Remote Sensing Visual Question Answering?,** ***MACLEAN Workshop / arXiv / 2021***
- Paper: https://arxiv.org/abs/2109.11848
- Code: -
- Status: Verified
- Note: A-level single-image VQA; Input: one remote-sensing image; Contribution: diagnostic evaluation; Systematically compares visual encoders, language encoders, and fusion strategies as an early RSVQA representation study.
```bibtex
@article{chappuis2021find,
  title={How to find a good image-text embedding for remote sensing visual question answering?},
  author={Chappuis, Christel and Lobry, Sylvain and Kellenberger, Benjamin and Saux, Bertrand Le and Tuia, Devis},
  journal={arXiv preprint arXiv:2109.11848},
  year={2021}
}
```

**3. RSVQA Meets BigEarthNet: A New, Large-Scale, Visual Question Answering Dataset for Remote Sensing,** ***IGARSS / 2021***
- Paper: https://ieeexplore.ieee.org/document/9553307/
- Code: -
- Status: Verified
- Note: A-level single-image VQA; Input: one Sentinel-2 scene with multispectral bands; Contribution: dataset and benchmark; Introduces RSVQAxBEN, a large Sentinel-2 VQA dataset derived from BigEarthNet annotations.
```bibtex
@inproceedings{rsvqa202103rsvqameetsbigearthnet,
  title={RSVQA Meets BigEarthNet: A New, Large-Scale, Visual Question Answering Dataset for Remote Sensing},
  booktitle={IEEE International Geoscience and Remote Sensing Symposium (IGARSS)},
  year={2021},
  url={https://ieeexplore.ieee.org/document/9553307/}
}
```

**4. Self-Paced Curriculum Learning for Visual Question Answering on Remote Sensing Data,** ***IGARSS / 2021***
- Paper: https://doi.org/10.1109/IGARSS47720.2021.9553624
- Code: -
- Status: Verified
- Note: A-level single-image VQA; Input: one remote-sensing image; Contribution: VQA method; Introduces hard and soft self-paced curriculum strategies that train RSVQA models from easier to harder questions.
```bibtex
@inproceedings{rsvqa202104selfpacedcurriculum,
  title={Self-Paced Curriculum Learning for Visual Question Answering on Remote Sensing Data},
  booktitle={IEEE International Geoscience and Remote Sensing Symposium (IGARSS)},
  year={2021},
  doi={10.1109/IGARSS47720.2021.9553624},
  url={https://doi.org/10.1109/IGARSS47720.2021.9553624}
}
```

**5. VQA-Aid: Visual Question Answering for Post-Disaster Damage Assessment and Analysis,** ***IGARSS / 2021***
- Paper: https://ieeexplore.ieee.org/document/9553578/
- Code: -
- Status: Verified
- Note: A-level single-image VQA; Input: one disaster or UAV image; Contribution: benchmark and method; Introduces HurMic-VQA and evaluates interactive visual question answering for UAV-based post-disaster damage assessment.
```bibtex
@inproceedings{rsvqa202105vqaaidvisual,
  title={VQA-Aid: Visual Question Answering for Post-Disaster Damage Assessment and Analysis},
  booktitle={IEEE International Geoscience and Remote Sensing Symposium (IGARSS)},
  year={2021},
  url={https://ieeexplore.ieee.org/document/9553578/}
}
```


### 2022

**6. Bi-Modal Transformer-Based Approach for Visual Question Answering in Remote Sensing Imagery,** ***TGRS / 2022***
- Paper: https://doi.org/10.1109/TGRS.2022.3192460
- Code: -
- Status: Verified
- Note: A-level single-image VQA; Input: one remote-sensing image; Contribution: VQA method; Uses pretrained vision-language Transformers, including CLIP-derived representations, for remote sensing VQA.
```bibtex
@article{rsvqa202206bimodaltransformer,
  title={Bi-Modal Transformer-Based Approach for Visual Question Answering in Remote Sensing Imagery},
  journal={IEEE Transactions on Geoscience and Remote Sensing},
  year={2022},
  doi={10.1109/TGRS.2022.3192460},
  url={https://doi.org/10.1109/TGRS.2022.3192460}
}
```

**7. Capturing Global and Local Information in Remote Sensing Visual Question Answering,** ***IGARSS / 2022***
- Paper: https://ieeexplore.ieee.org/document/9884926/
- Code: -
- Status: Verified
- Note: A-level single-image VQA; Input: one remote-sensing image; Contribution: VQA method; Combines global scene features and local visual details to improve answer prediction.
```bibtex
@inproceedings{rsvqa202207capturinggloballocal,
  title={Capturing Global and Local Information in Remote Sensing Visual Question Answering},
  booktitle={IEEE International Geoscience and Remote Sensing Symposium (IGARSS)},
  year={2022},
  url={https://ieeexplore.ieee.org/document/9884926/}
}
```

**8. Embedding Spatial Relations in Visual Question Answering for Remote Sensing,** ***ICPR / 2022***
- Paper: https://ieeexplore.ieee.org/document/9956401/
- Code: -
- Status: Verified
- Note: A-level single-image VQA; Input: one remote-sensing image; Contribution: VQA method; Builds VQA questions involving directional spatial relations and represents relations with force histograms.
```bibtex
@inproceedings{faure2022embedding,
  title={Embedding spatial relations in visual question answering for remote sensing},
  author={Faure, Maxime and Lobry, Sylvain and Kurtz, Camille and Wendling, Laurent},
  booktitle={2022 26th International Conference on Pattern Recognition (ICPR)},
  pages={310--316},
  year={2022},
  organization={IEEE}
}
```

**9. From Easy to Hard: Learning Language-Guided Curriculum for Visual Question Answering on Remote Sensing Data,** ***TGRS / 2022***
- Paper: https://ieeexplore.ieee.org/document/9771224/
- Code: https://gitlab.lrz.de/ai4eo/reasoning/VQA-easy2hard
- Status: Verified
- Note: A-level single-image VQA; Input: one remote-sensing image; Contribution: VQA method; Extends curriculum learning with language-guided multilevel regional and holistic visual feature extraction.
```bibtex
@article{rsvqa202209fromeasyhard,
  title={From Easy to Hard: Learning Language-Guided Curriculum for Visual Question Answering on Remote Sensing Data},
  journal={IEEE Transactions on Geoscience and Remote Sensing},
  year={2022},
  url={https://ieeexplore.ieee.org/document/9771224/}
}
```

**10. Language Transformers for Remote Sensing Visual Question Answering,** ***IGARSS / 2022***
- Paper: https://ieeexplore.ieee.org/document/9884036/
- Code: -
- Status: Verified
- Note: A-level single-image VQA; Input: one remote-sensing image; Contribution: VQA method; Studies Transformer language encoders and image-question fusion strategies for RSVQA.
```bibtex
@inproceedings{rsvqa202210languagetransformersremote,
  title={Language Transformers for Remote Sensing Visual Question Answering},
  booktitle={IEEE International Geoscience and Remote Sensing Symposium (IGARSS)},
  year={2022},
  url={https://ieeexplore.ieee.org/document/9884036/}
}
```

**11. Multi-Modal Fusion Transformer for Visual Question Answering in Remote Sensing,** ***Remote Sensing / 2022***
- Paper: https://doi.org/10.1117/12.2636276
- Code: -
- Status: Verified
- Note: A-level single-image VQA; Input: one Sentinel-2 scene with multispectral bands; Contribution: VQA method; Introduces VisualBERT-based multimodal fusion and extends RSVQAxBEN with multispectral Sentinel-2 bands.
```bibtex
@article{rsvqa202211multimodalfusion,
  title={Multi-Modal Fusion Transformer for Visual Question Answering in Remote Sensing},
  journal={Remote Sensing},
  year={2022},
  doi={10.1117/12.2636276},
  url={https://doi.org/10.1117/12.2636276}
}
```

**12. Mutual Attention Inception Network for Remote Sensing Visual Question Answering,** ***TGRS / 2022 (online 2021)***
- Paper: https://doi.org/10.1109/TGRS.2021.3079918
- Code: https://github.com/spectralpublic/RSIVQA
- Status: Verified
- Note: A-level single-image VQA; Input: one remote-sensing image; Contribution: VQA method; Introduces the RSIVQA dataset and a mutual-attention inception architecture for cross-modal reasoning.
```bibtex
@article{rsvqa202212mutualattentioninception,
  title={Mutual Attention Inception Network for Remote Sensing Visual Question Answering},
  journal={IEEE Transactions on Geoscience and Remote Sensing},
  year={2022},
  doi={10.1109/TGRS.2021.3079918},
  url={https://doi.org/10.1109/TGRS.2021.3079918}
}
```

**13. Open-Ended Remote Sensing Visual Question Answering with Transformers,** ***IJRS / 2022***
- Paper: https://doi.org/10.1080/01431161.2022.2145583
- Code: -
- Status: Verified
- Note: A-level single-image VQA; Input: one remote-sensing image; Contribution: generative or large-model VQA; Moves beyond a fixed answer classifier and studies Transformer-based open-ended answer generation.
```bibtex
@article{rsvqa202213openendedremote,
  title={Open-Ended Remote Sensing Visual Question Answering with Transformers},
  journal={International Journal of Remote Sensing},
  year={2022},
  doi={10.1080/01431161.2022.2145583},
  url={https://doi.org/10.1080/01431161.2022.2145583}
}
```

**14. Open-Ended Visual Question Answering Model for Remote Sensing Images,** ***IGARSS / 2022***
- Paper: https://ieeexplore.ieee.org/document/9884295/
- Code: -
- Status: Verified
- Note: A-level single-image VQA; Input: one remote-sensing image; Contribution: generative or large-model VQA; An IGARSS study of generative, open-ended answer production for remote sensing imagery.
```bibtex
@inproceedings{rsvqa202214openendedvisual,
  title={Open-Ended Visual Question Answering Model for Remote Sensing Images},
  booktitle={IEEE International Geoscience and Remote Sensing Symposium (IGARSS)},
  year={2022},
  url={https://ieeexplore.ieee.org/document/9884295/}
}
```

**15. Prompt-RSVQA: Prompting Visual Context to a Language Model for Remote Sensing Visual Question Answering,** ***CVPRW / 2022***
- Paper: https://openaccess.thecvf.com/content/CVPR2022W/EarthVision/html/Chappuis_Prompt-RSVQA_Prompting_Visual_Context_to_a_Language_Model_for_Remote_CVPRW_2022_paper.html
- Code: -
- Status: Verified
- Note: A-level single-image VQA; Input: one remote-sensing image; Contribution: VQA method; Converts visual context into language prompts and delegates answering to a pretrained language model.
```bibtex
@inproceedings{rsvqa202215promptrsvqaprompting,
  title={Prompt-RSVQA: Prompting Visual Context to a Language Model for Remote Sensing Visual Question Answering},
  booktitle={IEEE/CVF Conference on Computer Vision and Pattern Recognition Workshops (CVPRW)},
  year={2022},
  url={https://openaccess.thecvf.com/content/CVPR2022W/EarthVision/html/Chappuis_Prompt-RSVQA_Prompting_Visual_Context_to_a_Language_Model_for_Remote_CVPRW_2022_paper.html}
}
```

**16. Remote Sensing Visual Question Answering with a Self-Attention Multi-Modal Encoder,** ***GeoAI / 2022***
- Paper: https://doi.org/10.1145/3557918.3565874
- Code: -
- Status: Verified
- Note: A-level single-image VQA; Input: one remote-sensing image; Contribution: VQA method; Adapts a self-attention multimodal encoder to RSVQA without requiring region proposals or massive pretraining.
```bibtex
@inproceedings{silva2022remote,
  title={Remote sensing visual question answering with a self-attention multi-modal encoder},
  author={Silva, Jo{\~a}o Daniel and Magalh{\~a}es, Jo{\~a}o and Tuia, Devis and Martins, Bruno},
  booktitle={Proceedings of the 5th ACM SIGSPATIAL International Workshop on AI for Geographic Knowledge Discovery},
  pages={40--49},
  year={2022}
}
```

**17. Visual Question Answering of Remote Sensing Image Based on Attention Mechanism,** ***ICIS / 2022***
- Paper: https://doi.org/10.1007/978-3-031-14903-0_25
- Code: -
- Status: Verified
- Note: A-level single-image VQA; Input: one remote-sensing image; Contribution: VQA method; Applies an attention mechanism to single-image remote-sensing VQA; the provisional label in the earlier list is removed.
```bibtex
@inproceedings{rsvqa202217visualquestionanswering,
  title={Visual Question Answering of Remote Sensing Image Based on Attention Mechanism},
  booktitle={International Conference on Information Systems (ICIS)},
  year={2022},
  pages={228--238},
  doi={10.1007/978-3-031-14903-0_25},
  url={https://doi.org/10.1007/978-3-031-14903-0_25}
}
```


### 2023

**18. A Spatial Hierarchical Reasoning Network for Remote Sensing Visual Question Answering,** ***TGRS / 2023***
- Paper: https://doi.org/10.1109/TGRS.2023.3237606
- Code: -
- Status: Verified
- Note: A-level single-image VQA; Input: one remote-sensing image; Contribution: VQA method; SHRNet combines multiscale spatial representations with question-guided relation reasoning.
```bibtex
@article{rsvqa202318spatialhierarchicalreasoning,
  title={A Spatial Hierarchical Reasoning Network for Remote Sensing Visual Question Answering},
  journal={IEEE Transactions on Geoscience and Remote Sensing},
  year={2023},
  doi={10.1109/TGRS.2023.3237606},
  url={https://doi.org/10.1109/TGRS.2023.3237606}
}
```

**19. Improving Visual Question Answering for Remote Sensing via Alternate-Guided Attention and Combined Loss,** ***IJAEOG / 2023***
- Paper: https://doi.org/10.1016/j.jag.2023.103427
- Code: -
- Status: Verified
- Note: A-level single-image VQA; Input: one remote-sensing image; Contribution: VQA method; Uses alternate-guided cross-modal attention and a combined optimization objective for robust VQA.
```bibtex
@article{rsvqa202319improvingvisualquestion,
  title={Improving Visual Question Answering for Remote Sensing via Alternate-Guided Attention and Combined Loss},
  journal={International Journal of Applied Earth Observation and Geoinformation},
  year={2023},
  doi={10.1016/j.jag.2023.103427},
  url={https://doi.org/10.1016/j.jag.2023.103427}
}
```

**20. LiT-4-RSVQA: Lightweight Transformer-Based Visual Question Answering in Remote Sensing,** ***IGARSS / 2023***
- Paper: https://ieeexplore.ieee.org/document/10281674/
- Code: https://git.tu-berlin.de/rsim/lit4rsvqa
- Status: Verified
- Note: A-level single-image VQA; Input: one remote-sensing image; Contribution: VQA method; A resource-efficient RSVQA architecture with lightweight image and text Transformers.
```bibtex
@inproceedings{rsvqa202320lit4rsvqa,
  title={LiT-4-RSVQA: Lightweight Transformer-Based Visual Question Answering in Remote Sensing},
  booktitle={IEEE International Geoscience and Remote Sensing Symposium (IGARSS)},
  year={2023},
  url={https://ieeexplore.ieee.org/document/10281674/}
}
```

**21. Multilingual Augmentation for Robust Visual Question Answering in Remote Sensing Images,** ***JURSE / 2023***
- Paper: https://ieeexplore.ieee.org/document/10144189/
- Code: -
- Status: Verified
- Note: A-level single-image VQA; Input: one remote-sensing image; Contribution: VQA method; Uses multilingual question augmentation to reduce linguistic sensitivity and improve robustness.
```bibtex
@inproceedings{rsvqa202321multilingualaugmentationrobust,
  title={Multilingual Augmentation for Robust Visual Question Answering in Remote Sensing Images},
  booktitle={Joint Urban Remote Sensing Event (JURSE)},
  year={2023},
  url={https://ieeexplore.ieee.org/document/10144189/}
}
```

**22. Multistep Question-Driven Visual Question Answering for Remote Sensing,** ***TGRS / 2023***
- Paper: https://doi.org/10.1109/TGRS.2023.3312479
- Code: -
- Status: Verified
- Note: A-level single-image VQA; Input: one remote-sensing image; Contribution: VQA method; Performs question-driven iterative reasoning over image features rather than single-step fusion.
```bibtex
@article{rsvqa202322multistepquestiondriven,
  title={Multistep Question-Driven Visual Question Answering for Remote Sensing},
  journal={IEEE Transactions on Geoscience and Remote Sensing},
  year={2023},
  doi={10.1109/TGRS.2023.3312479},
  url={https://doi.org/10.1109/TGRS.2023.3312479}
}
```

**23. Overcoming Language Bias in Remote Sensing Visual Question Answering via Adversarial Training,** ***IGARSS / 2023***
- Paper: https://doi.org/10.1109/IGARSS52108.2023.10282946
- Code: -
- Status: Verified
- Note: A-level single-image VQA; Input: one remote-sensing image; Contribution: VQA method; Adds an adversarial language-only branch and regularizers to reduce answer priors and question bias.
```bibtex
@inproceedings{rsvqa202323overcominglanguagebias,
  title={Overcoming Language Bias in Remote Sensing Visual Question Answering via Adversarial Training},
  booktitle={IEEE International Geoscience and Remote Sensing Symposium (IGARSS)},
  year={2023},
  doi={10.1109/IGARSS52108.2023.10282946},
  url={https://doi.org/10.1109/IGARSS52108.2023.10282946}
}
```

**24. RESCUENet-VQA: A Large-Scale Visual Question Answering Benchmark for Damage Assessment,** ***IGARSS / 2023***
- Paper: https://doi.org/10.1109/IGARSS52108.2023.10281747
- Code: https://github.com/Argho-UMBC/RescueNet-VQA
- Status: Verified
- Note: A-level single-image VQA; Input: one disaster or UAV image; Contribution: dataset and benchmark; Introduces a large UAV disaster-damage VQA benchmark with fine-grained assessment questions.
```bibtex
@inproceedings{sarkar2023rescuenet,
  title={Rescuenet-vqa: A large-scale visual question answering benchmark for damage assessment},
  author={Sarkar, Argho and Rahnemoonfar, Maryam},
  booktitle={IGARSS 2023-2023 IEEE International Geoscience and Remote Sensing Symposium},
  pages={1150--1153},
  year={2023},
  organization={IEEE}
}
```

**25. SAM-VQA: Supervised Attention-Based Visual Question Answering Model for Post-Disaster Damage Assessment on Remote Sensing Imagery,** ***TGRS / 2023***
- Paper: https://doi.org/10.1109/TGRS.2023.3276293
- Code: https://github.com/BinaLab/FloodNet-VQA
- Status: Verified
- Note: A-level single-image VQA; Input: one disaster or UAV image; Contribution: VQA method; Uses supervised visual attention to improve the interpretability and accuracy of post-disaster VQA.
```bibtex
@article{rsvqa202325samvqasupervised,
  title={SAM-VQA: Supervised Attention-Based Visual Question Answering Model for Post-Disaster Damage Assessment on Remote Sensing Imagery},
  journal={IEEE Transactions on Geoscience and Remote Sensing},
  year={2023},
  doi={10.1109/TGRS.2023.3276293},
  url={https://doi.org/10.1109/TGRS.2023.3276293}
}
```

**26. Unified Transformer with Cross-Modal Mixture Experts for Remote-Sensing Visual Question Answering,** ***Remote Sensing / 2023***
- Paper: https://doi.org/10.3390/rs15194682
- Code: -
- Status: Verified
- Note: A-level single-image VQA; Input: one remote-sensing image; Contribution: VQA method; Uses a unified Transformer and cross-modal mixture-of-experts fusion for image-question reasoning.
```bibtex
@article{rsvqa202326unifiedtransformercross,
  title={Unified Transformer with Cross-Modal Mixture Experts for Remote-Sensing Visual Question Answering},
  journal={Remote Sensing},
  year={2023},
  doi={10.3390/rs15194682},
  url={https://doi.org/10.3390/rs15194682}
}
```

**27. Unleashing the Potential of Large Language Model: Zero-shot VQA for Flood Disaster Scenario,** ***ICAICE / 2023***
- Paper: https://doi.org/10.1145/3652628.3652689
- Code: -
- Status: Verified
- Note: A-level single-image VQA; Input: one disaster or UAV image; Contribution: zero-shot method; Introduces ZFDDA and FFD-IQA and uses chain-of-thought prompting for zero-shot flood-disaster VQA.
```bibtex
@inproceedings{10.1145/3652628.3652689,
author = {Sun, Yimin and Wang, Chao and Peng, Yan},
title = {Unleashing the Potential of Large Language Model: Zero-shot VQA for Flood Disaster Scenario},
year = {2024},
isbn = {9798400708831},
publisher = {Association for Computing Machinery},
address = {New York, NY, USA},
url = {https://doi.org/10.1145/3652628.3652689},
doi = {10.1145/3652628.3652689},
booktitle = {Proceedings of the 4th International Conference on Artificial Intelligence and Computer Engineering},
pages = {368–373},
numpages = {6},
location = {Dalian, China},
series = {ICAICE '23}
}
```

**28. Visual Question Answering in Remote Sensing with Cross-Attention and Multimodal Information Bottleneck,** ***IGARSS / 2023***
- Paper: https://doi.org/10.1109/IGARSS52108.2023.10281414
- Code: -
- Status: Verified
- Note: A-level single-image VQA; Input: one remote-sensing image; Contribution: VQA method; Combines cross-attention with a multimodal information bottleneck; the earlier list incorrectly assigned it to 2024.
```bibtex
@inproceedings{rsvqa202328visualquestionanswering,
  title={Visual Question Answering in Remote Sensing with Cross-Attention and Multimodal Information Bottleneck},
  booktitle={IEEE International Geoscience and Remote Sensing Symposium (IGARSS)},
  year={2023},
  pages={6278--6281},
  doi={10.1109/IGARSS52108.2023.10281414},
  url={https://doi.org/10.1109/IGARSS52108.2023.10281414}
}
```


### 2024

**29. A Cross-Modal Semantic Mapping Enhancement Model for Remote Sensing Visual Question Answering,** ***IGARSS / 2024***
- Paper: https://ieeexplore.ieee.org/document/10642571/
- Code: -
- Status: Verified
- Note: A-level single-image VQA; Input: one remote-sensing image; Contribution: VQA method; Enhances image-question representations through cross-modal semantic mapping and is a formally published IGARSS paper.
```bibtex
@inproceedings{huang2024cross,
  title={A cross-modal semantic mapping enhancement model for remote sensing visual question answering},
  author={Huang, Dabiao and Tang, Xu and Zhang, Xiangrong and Liu, Fang and Ma, Jingjing and Zhu, Cheng and Jiao, Licheng},
  booktitle={IGARSS 2024-2024 IEEE International Geoscience and Remote Sensing Symposium},
  pages={7292--7295},
  year={2024},
  organization={IEEE}
}
```

**30. A Multi-Scale Contextual Attention Network for Remote Sensing Visual Question Answering,** ***IJAEOG / 2024***
- Paper: https://www.sciencedirect.com/science/article/pii/S156984322300465X
- Code: -
- Status: Verified
- Note: A-level single-image VQA; Input: one remote-sensing image; Contribution: VQA method; Combines multiscale visual feature extraction with contextual cross-modal attention.
```bibtex
@article{rsvqa202430multiscalecontextual,
  title={A Multi-Scale Contextual Attention Network for Remote Sensing Visual Question Answering},
  journal={International Journal of Applied Earth Observation and Geoinformation},
  year={2024},
  url={https://www.sciencedirect.com/science/article/pii/S156984322300465X}
}
```

**31. A Visual Question Answering Method for SAR Ship: Breaking the Requirement for Multimodal Dataset Construction and Model Fine-Tuning,** ***arXiv / 2024***
- Paper: https://arxiv.org/abs/2411.01445
- Code: -
- Status: Verified — stable preprint
- Note: A-level single-image VQA; Input: one SAR image; Contribution: dataset and benchmark; Studies SAR ship VQA without constructing a dedicated paired multimodal training set or fully fine-tuning the model.
```bibtex
@misc{rsvqa202431visualquestionanswering,
  title={A Visual Question Answering Method for SAR Ship: Breaking the Requirement for Multimodal Dataset Construction and Model Fine-Tuning},
  year={2024},
  eprint={2411.01445},
  archivePrefix={arXiv},
  primaryClass={cs.CV},
  url={https://arxiv.org/abs/2411.01445}
}
```

**32. Alignment and Multimodal Reasoning for Remote Sensing Visual Question Answering,** ***IGARSS / 2024***
- Paper: https://ieeexplore.ieee.org/document/10641340/
- Code: -
- Status: Verified
- Note: A-level single-image VQA; Input: one remote-sensing image; Contribution: VQA method; Jointly models cross-modal alignment and multimodal reasoning; this item was missing from the earlier list.
```bibtex
@inproceedings{tian2024alignment,
  title={Alignment and multimodal reasoning for remote sensing visual question answering},
  author={Tian, Yumin and Xu, Haojie and Wang, Di and Li, Ke and Zhao, Lin},
  booktitle={IGARSS 2024-2024 IEEE International Geoscience and Remote Sensing Symposium},
  pages={7115--7118},
  year={2024},
  organization={IEEE}
}
```

**33. EarthVQA: Towards Queryable Earth via Relational Reasoning-Based Remote Sensing Visual Question Answering,** ***AAAI / 2024***
- Paper: https://doi.org/10.1609/aaai.v38i6.28357
- Code: https://github.com/Junjue-Wang/EarthVQA
- Status: Verified
- Note: A-level single-image VQA; Input: one optical remote-sensing image; Contribution: benchmark and method; Introduces the EarthVQA benchmark and object-aware relational reasoning for judging, counting, and analysis.
```bibtex
@inproceedings{rsvqa202433earthvqatowardsqueryable,
  title={EarthVQA: Towards Queryable Earth via Relational Reasoning-Based Remote Sensing Visual Question Answering},
  booktitle={AAAI Conference on Artificial Intelligence},
  year={2024},
  doi={10.1609/aaai.v38i6.28357},
  url={https://doi.org/10.1609/aaai.v38i6.28357}
}
```

**34. EarthVQANet: Multi-Task Visual Question Answering for Remote Sensing Image Understanding,** ***ISPRS JPRS / 2024***
- Paper: https://www.sciencedirect.com/science/article/pii/S0924271624001990
- Code: -
- Status: Verified
- Note: A-level single-image VQA; Input: one optical remote-sensing image; Contribution: benchmark and method; Jointly learns semantic segmentation and VQA so object masks support question answering.
```bibtex
@article{rsvqa202434earthvqanetmultitask,
  title={EarthVQANet: Multi-Task Visual Question Answering for Remote Sensing Image Understanding},
  journal={ISPRS Journal of Photogrammetry and Remote Sensing},
  year={2024},
  url={https://www.sciencedirect.com/science/article/pii/S0924271624001990}
}
```

**35. Enhancing Remote Sensing Visual Question Answering: A Mask-Based Dual-Stream Feature Mutual Attention Network,** ***GRSL / 2024***
- Paper: https://doi.org/10.1109/LGRS.2024.3389042
- Code: -
- Status: Verified
- Note: A-level single-image VQA; Input: one optical remote-sensing image; Contribution: VQA method; Uses mask-based dual visual streams and mutual attention to capture objects at different scales.
```bibtex
@article{rsvqa202435enhancingremotesensing,
  title={Enhancing Remote Sensing Visual Question Answering: A Mask-Based Dual-Stream Feature Mutual Attention Network},
  journal={IEEE Geoscience and Remote Sensing Letters},
  year={2024},
  doi={10.1109/LGRS.2024.3389042},
  url={https://doi.org/10.1109/LGRS.2024.3389042}
}
```

**36. Hierarchical Multimodality Graph Reasoning for Remote Sensing Visual Question Answering,** ***TGRS / 2024***
- Paper: https://ieeexplore.ieee.org/document/10771709/
- Code: -
- Status: Verified
- Note: A-level single-image VQA; Input: one remote-sensing image; Contribution: VQA method; Builds a hierarchical multimodal graph for visual, linguistic, and relational reasoning.
```bibtex
@article{zhang2024hierarchical,
  title={Hierarchical multimodality graph reasoning for remote sensing visual question answering},
  author={Zhang, Han and Wang, Keming and Zhang, Laixian and Wang, Bingshu and Li, Xuelong},
  journal={IEEE Transactions on Geoscience and Remote Sensing},
  volume={62},
  pages={1--12},
  year={2024},
  publisher={IEEE}
}
```

**37. HRVQA: A Visual Question Answering Benchmark for High-Resolution Aerial Images,** ***ISPRS JPRS / 2024***
- Paper: https://doi.org/10.1016/j.isprsjprs.2024.06.002
- Code: https://github.com/lik1996/HRVQA
- Status: Verified
- Note: A-level single-image VQA; Input: one high-resolution aerial image; Contribution: dataset and benchmark; Introduces 53,512 high-resolution aerial images and over one million QA pairs, together with GFTransformer.
```bibtex
@article{rsvqa202437hrvqavisualquestion,
  title={HRVQA: A Visual Question Answering Benchmark for High-Resolution Aerial Images},
  journal={ISPRS Journal of Photogrammetry and Remote Sensing},
  year={2024},
  doi={10.1016/j.isprsjprs.2024.06.002},
  url={https://doi.org/10.1016/j.isprsjprs.2024.06.002}
}
```

**38. Large Vision-Language Models for Remote Sensing Visual Question Answering,** ***arXiv / 2024***
- Paper: https://arxiv.org/abs/2411.10857
- Code: -
- Status: Verified — stable preprint
- Note: A-level single-image VQA; Input: one remote-sensing image; Contribution: generative or large-model VQA; Uses domain-adaptive pretraining and prompt tuning to generate open-ended natural-language answers.
```bibtex
@misc{rsvqa202438largevisionlanguage,
  title={Large Vision-Language Models for Remote Sensing Visual Question Answering},
  year={2024},
  eprint={2411.10857},
  archivePrefix={arXiv},
  primaryClass={cs.CV},
  url={https://arxiv.org/abs/2411.10857}
}
```

**39. Multi-Modal Remote Sensing Visual Question Answering Algorithm Based on Large Language Model,** ***ICBASE / 2024***
- Paper: https://doi.org/10.1109/ICBASE63199.2024.10762433
- Code: -
- Status: Verified
- Note: A-level single-image VQA; Input: one remote-sensing image; Contribution: generative or large-model VQA; Here, multimodal refers to image and language modalities rather than multiple remote-sensing images.
```bibtex
@inproceedings{qiu2024multi,
  title={Multi-modal remote sensing visual question answering algorithm based on large language model},
  author={Qiu, Shengbang},
  booktitle={2024 5th International Conference on Big Data \& Artificial Intelligence \& Software Engineering (ICBASE)},
  pages={20--23},
  year={2024},
  organization={IEEE}
}
```

**40. PECR: Parameter-Efficient Transfer Learning with Cross-Modal Representation Learning for Remote Sensing Visual Question Answering,** ***ICASSP / 2024***
- Paper: https://doi.org/10.1109/ICASSP48485.2024.10446146
- Code: -
- Status: Verified
- Note: A-level single-image VQA; Input: one remote-sensing image; Contribution: VQA method; A parameter-efficient cross-modal transfer method; the previously vague venue is resolved as ICASSP 2024.
```bibtex
@inproceedings{rsvqa202440pecrparameterefficient,
  title={PECR: Parameter-Efficient Transfer Learning with Cross-Modal Representation Learning for Remote Sensing Visual Question Answering},
  booktitle={IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP)},
  year={2024},
  pages={6740--6744},
  doi={10.1109/ICASSP48485.2024.10446146},
  url={https://doi.org/10.1109/ICASSP48485.2024.10446146}
}
```

**41. PERS: Parameter-Efficient Multimodal Transfer Learning for Remote Sensing Visual Question Answering,** ***JSTARS / 2024***
- Paper: https://doi.org/10.1109/JSTARS.2024.3447086
- Code: -
- Status: Verified
- Note: A-level single-image VQA; Input: one remote-sensing image; Contribution: VQA method; Uses lightweight adapters, remote-sensing pretraining, and cross-attention for parameter-efficient RSVQA.
```bibtex
@article{rsvqa202441persparameterefficient,
  title={PERS: Parameter-Efficient Multimodal Transfer Learning for Remote Sensing Visual Question Answering},
  journal={IEEE Journal of Selected Topics in Applied Earth Observations and Remote Sensing},
  year={2024},
  doi={10.1109/JSTARS.2024.3447086},
  url={https://doi.org/10.1109/JSTARS.2024.3447086}
}
```

**42. Reducing Hallucinations: Enhancing VQA for Flood Disaster Damage Assessment with Visual Contexts,** ***ASENS / 2024***
- Paper: https://doi.org/10.1145/3677182.3677287
- Code: -
- Status: Verified
- Note: A-level single-image VQA; Input: one disaster or UAV image; Contribution: VQA method; VQA-TSP reintroduces visual context in its second stage to mitigate chain-of-thought hallucination.
```bibtex
@inproceedings{rsvqa202442reducinghallucinatioenhancing,
  title={Reducing Hallucinations: Enhancing VQA for Flood Disaster Damage Assessment with Visual Contexts},
  booktitle={International Conference on Artificial Intelligence, Systems and Sensors (ASENS)},
  year={2024},
  pages={587--590},
  doi={10.1145/3677182.3677287},
  url={https://doi.org/10.1145/3677182.3677287}
}
```

**43. RSAdapter: Adapting Multimodal Models for Remote Sensing Visual Question Answering,** ***TGRS / 2024***
- Paper: https://ieeexplore.ieee.org/document/10555327/
- Code: https://github.com/AI4RS/RSAdapter
- Status: Verified
- Note: A-level single-image VQA; Input: one remote-sensing image; Contribution: VQA method; Introduces mergeable parallel adapters for efficient adaptation of pretrained multimodal models.
```bibtex
@article{rsvqa202443rsadapteradaptingmultimodal,
  title={RSAdapter: Adapting Multimodal Models for Remote Sensing Visual Question Answering},
  journal={IEEE Transactions on Geoscience and Remote Sensing},
  year={2024},
  url={https://ieeexplore.ieee.org/document/10555327/}
}
```

**44. RSMoDM: Multimodal Momentum Distillation Model for Remote Sensing Visual Question Answering,** ***JSTARS / 2024***
- Paper: https://ieeexplore.ieee.org/document/10571375/
- Code: -
- Status: Verified
- Note: A-level single-image VQA; Input: one remote-sensing image; Contribution: VQA method; Uses momentum distillation to learn from uncertain or algorithmically generated benchmark labels.
```bibtex
@article{rsvqa202444rsmodmmultimodalmomentum,
  title={RSMoDM: Multimodal Momentum Distillation Model for Remote Sensing Visual Question Answering},
  journal={IEEE Journal of Selected Topics in Applied Earth Observations and Remote Sensing},
  year={2024},
  url={https://ieeexplore.ieee.org/document/10571375/}
}
```

**45. Segmentation-Guided Attention for Visual Question Answering from Remote Sensing Images,** ***IGARSS / 2024***
- Paper: https://ieeexplore.ieee.org/document/10642082/
- Code: -
- Status: Verified
- Note: A-level single-image VQA; Input: one optical remote-sensing image; Contribution: VQA method; Uses semantic segmentation signals to guide visual attention toward question-relevant regions.
```bibtex
@inproceedings{rsvqa202445segmentationguidedattention,
  title={Segmentation-Guided Attention for Visual Question Answering from Remote Sensing Images},
  booktitle={IEEE International Geoscience and Remote Sensing Symposium (IGARSS)},
  year={2024},
  url={https://ieeexplore.ieee.org/document/10642082/}
}
```

**46. Visual Question Answering for Wishart H-Alpha Classification of Polarimetric SAR Images,** ***IGARSS / 2024***
- Paper: https://ieeexplore.ieee.org/document/10641895/
- Code: -
- Status: Verified
- Note: A-level single-image VQA; Input: one PolSAR observation; Contribution: VQA method; Formulates natural-language QA for Wishart H/alpha polarimetric classification using a single PolSAR observation.
```bibtex
@inproceedings{rsvqa202446visualquestionanswering,
  title={Visual Question Answering for Wishart H-Alpha Classification of Polarimetric SAR Images},
  booktitle={IEEE International Geoscience and Remote Sensing Symposium (IGARSS)},
  year={2024},
  pages={11231--11234},
  url={https://ieeexplore.ieee.org/document/10641895/}
}
```


### 2025

**47. A Question-Type Guided and Progressive Self-Attention Network for Remote Sensing Visual Question Answering,** ***Earth Science Informatics / 2025***
- Paper: https://doi.org/10.1007/s12145-025-01917-7
- Code: -
- Status: Verified
- Note: A-level single-image VQA; Input: one remote-sensing image; Contribution: VQA method; QTPSNet predicts question types and uses progressive self-attention to reduce image-question misunderstandings.
```bibtex
@article{rsvqa202547questiontypeguided,
  title={A Question-Type Guided and Progressive Self-Attention Network for Remote Sensing Visual Question Answering},
  journal={Earth Science Informatics},
  year={2025},
  doi={10.1007/s12145-025-01917-7},
  url={https://doi.org/10.1007/s12145-025-01917-7}
}
```

**48. Adaptive Conditional Reasoning for Remote Sensing Visual Question Answering,** ***Remote Sensing / 2025***
- Paper: https://doi.org/10.3390/rs17081338
- Code: -
- Status: Verified
- Note: A-level single-image VQA; Input: one remote-sensing image; Contribution: VQA method; Uses conditional reasoning paths to adapt multimodal interaction to question complexity.
```bibtex
@article{rsvqa202548adaptiveconditionalreasoning,
  title={Adaptive Conditional Reasoning for Remote Sensing Visual Question Answering},
  journal={Remote Sensing},
  year={2025},
  doi={10.3390/rs17081338},
  url={https://doi.org/10.3390/rs17081338}
}
```

**49. Co-LLaVA: Efficient Remote Sensing Visual Question Answering via Model Collaboration,** ***Remote Sensing / 2025***
- Paper: https://doi.org/10.3390/rs17030466
- Code: -
- Status: Verified
- Note: A-level single-image VQA; Input: one remote-sensing image; Contribution: generative or large-model VQA; A VQA-specific collaborative large-model method designed to reduce hallucination and computational cost.
```bibtex
@article{rsvqa202549collavaefficient,
  title={Co-LLaVA: Efficient Remote Sensing Visual Question Answering via Model Collaboration},
  journal={Remote Sensing},
  year={2025},
  doi={10.3390/rs17030466},
  url={https://doi.org/10.3390/rs17030466}
}
```

**50. Contextual Visual Question Answering on Remote Sensing Images,** ***SmartCom / 2025***
- Paper: https://doi.org/10.1007/978-981-96-7517-3_33
- Code: -
- Status: Verified
- Note: A-level single-image VQA; Input: one remote-sensing image; Contribution: VQA method; Combines a remote-sensing segmentation expert, Mistral-7B, and QLoRA for context-enhanced VQA; the chapter first appeared online in 2025.
```bibtex
@inproceedings{dharmala2025contextual,
  title={Contextual Visual Question Answering on Remote Sensing Images},
  author={Dharmala, Hrudai Aditya and Thallada, Ajay Kumar and Mohan Rao, Kovvur Ram},
  booktitle={International Conference on Smart Trends for Information Technology and Computer Communications},
  pages={387--398},
  year={2025},
  organization={Springer}
}
```

**51. Discriminative Representation Learning for Remote Sensing Visual Question Answering,** ***TOMM / 2026 (online 2025)***
- Paper: https://doi.org/10.1145/3777473
- Code: -
- Status: Verified
- Note: A-level single-image VQA; Input: one remote-sensing image; Contribution: VQA method; Published online in 2025 and assigned to a 2026 volume; it is placed on the 2025 timeline by first stable release.
```bibtex
@article{lyu2026discriminative,
  title={Discriminative Representation Learning for Remote Sensing Visual Question Answering},
  author={Lyu, Yingda and Yan, Han and Liu, Yu and Chen, Haipeng},
  journal={ACM Transactions on Multimedia Computing, Communications and Applications},
  volume={22},
  number={7},
  pages={1--21},
  year={2026},
  publisher={ACM New York, NY}
}
```

**52. Enhanced RSVQA Insight Through Synergistic Visual-Linguistic Attention Models,** ***GRSL / 2025***
- Paper: https://doi.org/10.1109/LGRS.2025.3592253
- Code: -
- Status: Verified
- Note: A-level single-image VQA; Input: one remote-sensing image; Contribution: VQA method; Uses dual-level visual attention with self- and mutual-attention fusion; formally published in IEEE GRSL, volume 22, pages 1--5.
```bibtex
@article{saha2025enhanced,
  title={Enhanced RSVQA Insight Through Synergistic Visual-Linguistic Attention Models},
  author={Saha, Anirban and Maji, Suman Kumar},
  journal={IEEE Geoscience and Remote Sensing Letters},
  year={2025},
  publisher={IEEE}
}
```

**53. Evaluating Language Biases in Remote Sensing Visual Question Answering: The Role of Spatial Attributes, Language Diversity, and the Need for Clearer Evaluation,** ***GRSM / 2025***
- Paper: https://ieeexplore.ieee.org/document/11029252/
- Code: -
- Status: Verified
- Note: A-level single-image VQA; Input: one remote-sensing image; Contribution: diagnostic evaluation; A VQA-focused diagnostic study of language priors, spatial attributes, multilingual variation, and evaluation design.
```bibtex
@article{rsvqa202553evaluatinglanguagebiases,
  title={Evaluating Language Biases in Remote Sensing Visual Question Answering: The Role of Spatial Attributes, Language Diversity, and the Need for Clearer Evaluation},
  journal={IEEE Geoscience and Remote Sensing Magazine},
  year={2025},
  url={https://ieeexplore.ieee.org/document/11029252/}
}
```

**54. Frequency Domain Transfer Learning for Remote Sensing Visual Question Answering,** ***ESWA / 2025***
- Paper: https://www.sciencedirect.com/science/article/abs/pii/S0957417425020147
- Code: -
- Status: Verified
- Note: A-level single-image VQA; Input: one remote-sensing image; Contribution: VQA method; Transfers frequency-domain knowledge to improve multimodal representations and domain robustness.
```bibtex
@article{rsvqa202554frequencydomaintransfer,
  title={Frequency Domain Transfer Learning for Remote Sensing Visual Question Answering},
  journal={Expert Systems with Applications},
  year={2025},
  url={https://www.sciencedirect.com/science/article/abs/pii/S0957417425020147}
}
```

**55. Hierarchical Feature Integration and Fusion for Remote Sensing Visual Question Answering,** ***Displays / 2025***
- Paper: https://www.sciencedirect.com/science/article/abs/pii/S0141938225001362
- Code: -
- Status: Verified
- Note: A-level single-image VQA; Input: one remote-sensing image; Contribution: VQA method; HFIF integrates hierarchical image features and performs question-conditioned multimodal fusion.
```bibtex
@article{rsvqa202555hierarchicalfeatureintegration,
  title={Hierarchical Feature Integration and Fusion for Remote Sensing Visual Question Answering},
  journal={Displays},
  year={2025},
  url={https://www.sciencedirect.com/science/article/abs/pii/S0141938225001362}
}
```

**56. LLM-Driven Data Augmentation for Visual Question Answering,** ***JURSE / 2025***
- Paper: https://doi.org/10.1109/JURSE60372.2025.11076083
- Code: -
- Status: Verified
- Note: A-level single-image VQA; Input: one remote-sensing image; Contribution: data augmentation and supervision; Uses an LLM to augment RSVQA question expressions and improve linguistic diversity and robustness.
```bibtex
@inproceedings{rsvqa202556llmdrivendata,
  title={LLM-Driven Data Augmentation for Visual Question Answering},
  booktitle={Joint Urban Remote Sensing Event (JURSE)},
  year={2025},
  pages={1--4},
  doi={10.1109/JURSE60372.2025.11076083},
  url={https://doi.org/10.1109/JURSE60372.2025.11076083}
}
```

**57. Look Where It Matters: Training-Free Ultra-HR Remote Sensing VQA via Adaptive Zoom Search,** ***arXiv / 2025***
- Paper: https://arxiv.org/abs/2511.20460
- Code: -
- Status: Verified — stable preprint
- Note: A-level single-image VQA; Input: one ultra-high-resolution image with internal crops; Contribution: active perception and VQA; ZoomSearch actively retrieves and recomposes relevant tiles from the same ultra-high-resolution image, so it remains a single-image method.
```bibtex
@article{zhou2025look,
  title={Look Where It Matters: Training-Free Ultra-HR Remote Sensing VQA via Adaptive Zoom Search},
  author={Zhou, Yunqi and Jiang, Chengjie and Yuan, Chun and Li, Jing},
  journal={arXiv preprint arXiv:2511.20460},
  year={2025}
}
```

**58. Mamba Based Adaptation for Remote Sensing Visual Question Answering,** ***InGARSS / 2025***
- Paper: https://doi.org/10.1109/InGARSS67683.2025.11583846
- Code: -
- Status: Verified
- Note: A-level single-image VQA; Input: one remote-sensing image; Contribution: VQA method; Uses a Mamba-style adaptation module for efficient RSVQA domain adaptation.
```bibtex
@inproceedings{chouhan2025mamba,
  title={Mamba Based Adaptation for Remote Sensing Visual Question Answering},
  author={Chouhan, Avinash and Chutia, Dibyajyoti and Deb, Biswarup and Sumer, Chlangdiam and Aggarwal, Shiv Prasad},
  booktitle={2025 IEEE India Geoscience and Remote Sensing Symposium (InGARSS)},
  pages={1039--1043},
  year={2025},
  organization={IEEE}
}
```

**59. Multi-level Dynamic Gated Interaction Fusion Network for Remote Sensing Visual Question Answering,** ***ICIC / 2025***
- Paper: https://doi.org/10.1007/978-981-96-9849-3_24
- Code: -
- Status: Verified
- Note: A-level single-image VQA; Input: one remote-sensing image; Contribution: VQA method; Introduces a multilevel dynamic gated interaction fusion network.
```bibtex
@inproceedings{rsvqa202559multileveldynamic,
  title={Multi-level Dynamic Gated Interaction Fusion Network for Remote Sensing Visual Question Answering},
  booktitle={International Conference on Intelligent Computing (ICIC)},
  year={2025},
  pages={282--293},
  doi={10.1007/978-981-96-9849-3_24},
  url={https://doi.org/10.1007/978-981-96-9849-3_24}
}
```

**60. Multimodal Collaborative Attention Fusion Network for Remote Sensing Visual Question Answering,** ***ICIC / 2025***
- Paper: https://doi.org/10.1007/978-981-96-9946-9_27
- Code: -
- Status: Verified
- Note: A-level single-image VQA; Input: one remote-sensing image; Contribution: VQA method; Multimodal collaborative attention here denotes vision-language fusion and still belongs to single-image VQA.
```bibtex
@inproceedings{rsvqa202560multimodalcollaborativattention,
  title={Multimodal Collaborative Attention Fusion Network for Remote Sensing Visual Question Answering},
  booktitle={International Conference on Intelligent Computing (ICIC)},
  year={2025},
  pages={310--322},
  doi={10.1007/978-981-96-9946-9_27},
  url={https://doi.org/10.1007/978-981-96-9946-9_27}
}
```

**61. NS-RSVQA: Neuro-Symbolic Method for Explainable Remote Sensing Visual Question Answer,** ***IGARSS / 2025***
- Paper: https://doi.org/10.1109/IGARSS55030.2025.11243610
- Code: -
- Status: Verified
- Note: A-level single-image VQA; Input: one remote-sensing image; Contribution: explainable VQA; Combines neural perception and symbolic reasoning to improve explainability in RSVQA.
```bibtex
@inproceedings{rsvqa202561nsrsvqaneuro,
  title={NS-RSVQA: Neuro-Symbolic Method for Explainable Remote Sensing Visual Question Answer},
  booktitle={IEEE International Geoscience and Remote Sensing Symposium (IGARSS)},
  year={2025},
  doi={10.1109/IGARSS55030.2025.11243610},
  url={https://doi.org/10.1109/IGARSS55030.2025.11243610}
}
```

**62. PAN-RSVQA: Vision Foundation Models as Pseudo-Annotators for Remote Sensing Visual Question Answering,** ***CVPRW / 2025***
- Paper: https://openaccess.thecvf.com/content/CVPR2025W/MORSE/html/Chappuis_PAN-RSVQA_Vision_Foundation_Models_as_Pseudo-ANnotators_for_Remote_Sensing_Visual_CVPRW_2025_paper.html
- Code: -
- Status: Verified
- Note: A-level single-image VQA; Input: one remote-sensing image; Contribution: data augmentation and supervision; Uses vision foundation models as pseudo-annotators to enrich RSVQA supervision.
```bibtex
@inproceedings{rsvqa202562panrsvqavision,
  title={PAN-RSVQA: Vision Foundation Models as Pseudo-Annotators for Remote Sensing Visual Question Answering},
  booktitle={IEEE/CVF Conference on Computer Vision and Pattern Recognition Workshops (CVPRW)},
  year={2025},
  url={https://openaccess.thecvf.com/content/CVPR2025W/MORSE/html/Chappuis_PAN-RSVQA_Vision_Foundation_Models_as_Pseudo-ANnotators_for_Remote_Sensing_Visual_CVPRW_2025_paper.html}
}
```

**63. RSVLM-QA: A Benchmark Dataset for Remote Sensing Vision Language Model-Based Question Answering,** ***ACM MM / 2025***
- Paper: https://doi.org/10.1145/3746027.3758235
- Code: -
- Status: Verified
- Note: A-level single-image VQA; Input: one remote-sensing image; Contribution: dataset and benchmark; Introduces a large VQA-focused benchmark with recognition, spatial relation, semantic, and counting questions.
```bibtex
@inproceedings{rsvqa202563rsvlmqabenchmark,
  title={RSVLM-QA: A Benchmark Dataset for Remote Sensing Vision Language Model-Based Question Answering},
  booktitle={ACM International Conference on Multimedia},
  year={2025},
  doi={10.1145/3746027.3758235},
  url={https://doi.org/10.1145/3746027.3758235}
}
```

**64. Visual Question Answering on Remote Sensing Data,** ***CIACON / 2025***
- Paper: https://doi.org/10.1109/CIACON65473.2025.11189410
- Code: -
- Status: Verified
- Note: A-level single-image VQA; Input: one remote-sensing image; Contribution: VQA method; A conference paper directly focused on RSVQA that was absent from the earlier list.
```bibtex
@inproceedings{rsvqa202564visualquestionanswering,
  title={Visual Question Answering on Remote Sensing Data},
  booktitle={IEEE Conference on Intelligent Applications and Communication Networks (CIACON)},
  year={2025},
  pages={1--6},
  doi={10.1109/CIACON65473.2025.11189410},
  url={https://doi.org/10.1109/CIACON65473.2025.11189410}
}
```

**65. Visual-Grounded Hierarchical Perception for Remote Sensing Visual Question Answering,** ***TGRS / 2025***
- Paper: https://doi.org/10.1109/TGRS.2025.3601143
- Code: -
- Status: Verified
- Note: A-level single-image VQA; Input: one remote-sensing image; Contribution: VQA method; VGHP activates a pretrained language model through visually grounded hierarchical perception; the earlier list incorrectly placed it in 2026.
```bibtex
@article{zhang2025visual,
  title={Visual-Grounded Hierarchical Perception for Remote Sensing Visual Question Answering},
  author={Zhang, Zixiao and Li, Lingling and Liu, Xu and Jiao, Licheng and Liu, Fang},
  journal={IEEE Transactions on Geoscience and Remote Sensing},
  year={2025},
  publisher={IEEE}
}
```

**66. ZeShot-VQA: Zero-Shot Visual Question Answering Framework with Answer Mapping for Natural Disaster Damage Assessment,** ***arXiv / 2025***
- Paper: https://arxiv.org/abs/2506.00238
- Code: -
- Status: Verified — stable preprint
- Note: A-level single-image VQA; Input: one disaster or UAV image; Contribution: zero-shot method; Uses a pretrained VLM and answer mapping for zero-shot disaster VQA without task-specific fine-tuning.
```bibtex
@misc{rsvqa202566zeshotvqazero,
  title={ZeShot-VQA: Zero-Shot Visual Question Answering Framework with Answer Mapping for Natural Disaster Damage Assessment},
  year={2025},
  eprint={2506.00238},
  archivePrefix={arXiv},
  primaryClass={cs.CV},
  url={https://arxiv.org/abs/2506.00238}
}
```


### 2026

**67. A Unified Framework for Efficient Remote Sensing Visual Question Answering: Adapting Dual, Hybrid, and Encoder-Decoder Architectures,** ***arXiv / 2026***
- Paper: https://arxiv.org/abs/2606.19277
- Code: -
- Status: Verified — stable preprint
- Note: A-level single-image VQA; Input: one remote-sensing image; Contribution: VQA method; Compares parameter-efficient adapter insertion across CLIP, FLAVA, and BLIP architectures for RSVQA.
```bibtex
@misc{rsvqa202667unifiedframeworkefficient,
  title={A Unified Framework for Efficient Remote Sensing Visual Question Answering: Adapting Dual, Hybrid, and Encoder-Decoder Architectures},
  year={2026},
  eprint={2606.19277},
  archivePrefix={arXiv},
  primaryClass={cs.CV},
  url={https://arxiv.org/abs/2606.19277}
}
```

**68. A Visual-Textual Mutual Guidance Fusion Network for Remote Sensing Visual Question Answering,** ***Pattern Recognition / 2026***
- Paper: https://www.sciencedirect.com/science/article/abs/pii/S0031320326002232
- Code: -
- Status: Verified
- Note: A-level single-image VQA; Input: one remote-sensing image; Contribution: VQA method; Uses bidirectional visual-textual guidance to handle small objects and wide remote sensing backgrounds.
```bibtex
@article{rsvqa202668visualtextualmutual,
  title={A Visual-Textual Mutual Guidance Fusion Network for Remote Sensing Visual Question Answering},
  journal={Pattern Recognition},
  year={2026},
  url={https://www.sciencedirect.com/science/article/abs/pii/S0031320326002232}
}
```

**69. Beyond Zooming: Learning Multi-Tool Visual Reasoning for Ultra-High-Resolution Remote Sensing,** ***arXiv / 2026***
- Paper: https://arxiv.org/abs/2607.25993
- Code: -
- Status: Verified — stable preprint
- Note: B-level single-image VQA; Input: one ultra-high-resolution image with internal visual-tool calls; Contribution: active perception and VQA; Introduces GeoMTVR and GeoLens, extending single-image VQA with zooming, regional inspection, object grounding, and multi-tool evidence fusion.
```bibtex
@misc{rsvqa202669beyondzoominglearning,
  title={Beyond Zooming: Learning Multi-Tool Visual Reasoning for Ultra-High-Resolution Remote Sensing},
  year={2026},
  eprint={2607.25993},
  archivePrefix={arXiv},
  primaryClass={cs.CV},
  url={https://arxiv.org/abs/2607.25993}
}
```

**70. Boosting Large Vision-Language Models with Hierarchical Semantic Fusion for Remote Sensing Visual Question Answering,** ***GRSL / 2026***
- Paper: https://ieeexplore.ieee.org/document/11511752/
- Code: -
- Status: Verified
- Note: A-level single-image VQA; Input: one remote-sensing image; Contribution: generative or large-model VQA; Uses hierarchical semantic fusion to improve fine-grained RSVQA understanding in large vision-language models.
```bibtex
@article{liu2026boosting,
  title={Boosting Large Vision-Language Models with Hierarchical Semantic Fusion for Remote Sensing Visual Question Answering},
  author={Liu, Fan and Huo, Jian and Wang, Dongmei and Wang, Yihong and Xu, Yi and Dai, Wenwen and An, Yuexuan},
  journal={IEEE Geoscience and Remote Sensing Letters},
  year={2026},
  publisher={IEEE}
}
```

**71. Causal-Aware Feature Refinement with Dual Encoders for Remote Sensing Visual Question Answering,** ***TMM / 2026***
- Paper: https://doi.org/10.1109/TMM.2026.3714932
- Code: -
- Status: Verified
- Note: A-level single-image VQA; Input: one remote-sensing image; Contribution: VQA method; Uses causal-aware feature refinement and dual encoders to suppress bias and strengthen cross-modal reasoning.
```bibtex
@article{yang2026causal,
  title={Causal-Aware Feature Refinement with Dual Encoders for Remote Sensing Visual Question Answering},
  author={Yang, Zhigang and Yao, Huiguang and Tian, Linmao and Liu, Shanji and Ni, Weiping and Wu, Junzheng and Li, Qiang and Wang, Qi},
  journal={IEEE Transactions on Multimedia},
  year={2026},
  publisher={IEEE}
}
```

**72. Crop-Tool-Augmented Active Perception with Reinforcement Learning for High-Resolution Remote Sensing Visual Question Answering,** ***Remote Sensing / 2026***
- Paper: https://www.mdpi.com/2072-4292/18/14/2288
- Code: -
- Status: Verified
- Note: A-level single-image VQA; Input: one ultra-high-resolution image with internal observations; Contribution: active perception and VQA; A VQA-specific active-perception framework that learns when and where to crop high-resolution imagery.
```bibtex
@article{rsvqa202672croptoolaugmented,
  title={Crop-Tool-Augmented Active Perception with Reinforcement Learning for High-Resolution Remote Sensing Visual Question Answering},
  journal={Remote Sensing},
  year={2026},
  url={https://www.mdpi.com/2072-4292/18/14/2288}
}
```

**73. GeoEyes: On-Demand Visual Focusing for Evidence-Grounded Understanding of Ultra-High-Resolution Remote Sensing Imagery,** ***arXiv / 2026***
- Paper: https://arxiv.org/abs/2602.14201
- Code: https://github.com/nanocm/GeoEyes
- Status: Verified — stable preprint
- Note: B-level single-image VQA; Input: one ultra-high-resolution image with iterative internal zooming; Contribution: active perception and VQA; Targets ultra-high-resolution remote-sensing VQA and learns when to zoom and when to stop.
```bibtex
@misc{rsvqa202673geoeyesdemandvisual,
  title={GeoEyes: On-Demand Visual Focusing for Evidence-Grounded Understanding of Ultra-High-Resolution Remote Sensing Imagery},
  year={2026},
  eprint={2602.14201},
  archivePrefix={arXiv},
  primaryClass={cs.CV},
  url={https://arxiv.org/abs/2602.14201}
}
```

**74. GeoVista: Visually Grounded Active Perception for Ultra-High-Resolution Remote Sensing Understanding,** ***arXiv / 2026***
- Paper: https://arxiv.org/abs/2605.14475
- Code: https://github.com/ryan6073/GeoVista
- Status: Verified — stable preprint
- Note: B-level single-image VQA; Input: one ultra-high-resolution image with internal regional observations; Contribution: active perception and VQA; Uses planning-driven multi-branch active perception and is evaluated on RSHR-Bench, XLRS-Bench, and LRS-VQA.
```bibtex
@misc{rsvqa202674geovistavisuallygrounded,
  title={GeoVista: Visually Grounded Active Perception for Ultra-High-Resolution Remote Sensing Understanding},
  year={2026},
  eprint={2605.14475},
  archivePrefix={arXiv},
  primaryClass={cs.CV},
  url={https://arxiv.org/abs/2605.14475}
}
```

**75. HCICN: A Hierarchical Cross-Modal Inference Calibration Network for Remote Sensing Visual Question Answering,** ***CSCWD / 2026***
- Paper: https://doi.org/10.1109/CSCWD68734.2026.11582195
- Code: -
- Status: Verified
- Note: A-level single-image VQA; Input: one remote-sensing image; Contribution: VQA method; Introduces a hierarchical cross-modal inference calibration network; its venue and publication link are now formally confirmed.
```bibtex
@inproceedings{rsvqa202675hcicnhierarchicalcross,
  title={HCICN: A Hierarchical Cross-Modal Inference Calibration Network for Remote Sensing Visual Question Answering},
  booktitle={IEEE International Conference on Computer Supported Cooperative Work in Design (CSCWD)},
  year={2026},
  doi={10.1109/CSCWD68734.2026.11582195},
  url={https://doi.org/10.1109/CSCWD68734.2026.11582195}
}
```

**76. Improving Counting Accuracy of Post-Disaster Visual Question Answering for Remote Sensing,** ***JSTARS / 2026***
- Paper: https://ieeexplore.ieee.org/document/11420987/
- Code: -
- Status: Verified
- Note: A-level single-image VQA; Input: one disaster or UAV image; Contribution: VQA method; DeVANet targets counting failures in disaster VQA using DeBERTa-based language encoding and visual attention.
```bibtex
@article{rsvqa202676improvingcountingaccuracy,
  title={Improving Counting Accuracy of Post-Disaster Visual Question Answering for Remote Sensing},
  journal={IEEE Journal of Selected Topics in Applied Earth Observations and Remote Sensing},
  year={2026},
  url={https://ieeexplore.ieee.org/document/11420987/}
}
```

**77. MLaVQA: A Multi-Level Attention Method for Remote Sensing Visual Question Answering with Large Language Model,** ***Information Sciences / 2026***
- Paper: https://www.sciencedirect.com/science/article/abs/pii/S002002552600229X
- Code: -
- Status: Verified
- Note: A-level single-image VQA; Input: one remote-sensing image; Contribution: generative or large-model VQA; A VQA-specific LLM-assisted model with multilevel attention rather than a general remote sensing MLLM.
```bibtex
@article{rsvqa202677mlavqamultilevel,
  title={MLaVQA: A Multi-Level Attention Method for Remote Sensing Visual Question Answering with Large Language Model},
  journal={Information Sciences},
  year={2026},
  url={https://www.sciencedirect.com/science/article/abs/pii/S002002552600229X}
}
```

**78. PMA-VQA: Progressive Multi-Scale Feature Fusion with Spatially Adaptive Attention for Remote Sensing Visual Question Answering,** ***Sensors / 2026***
- Paper: https://www.mdpi.com/1424-8220/26/8/2351
- Code: -
- Status: Verified
- Note: A-level single-image VQA; Input: one remote-sensing image; Contribution: VQA method; Uses progressive multiscale fusion and spatially adaptive attention for remote sensing questions.
```bibtex
@article{he2026pma,
  title={PMA-VQA: Progressive Multi-Scale Feature Fusion with Spatially Adaptive Attention for Remote Sensing Visual Question Answering},
  author={He, Yifei and Qiu, Chen and Gu, Jinguang},
  journal={Sensors},
  volume={26},
  number={8},
  pages={2351},
  year={2026},
  publisher={MDPI}
}
```

**79. QGMNet: Question-Type Guided Multiview Network for Remote Sensing Image Question Answering,** ***TGRS / 2026***
- Paper: https://doi.org/10.1109/TGRS.2026.3674451
- Code: -
- Status: Verified
- Note: A-level single-image VQA; Input: one remote-sensing image; Contribution: VQA method; Uses question-type guidance, global-local visual branches, and stage-wise training for fine-grained interaction.
```bibtex
@article{rsvqa202679qgmnetquestiontype,
  title={QGMNet: Question-Type Guided Multiview Network for Remote Sensing Image Question Answering},
  journal={IEEE Transactions on Geoscience and Remote Sensing},
  year={2026},
  doi={10.1109/TGRS.2026.3674451},
  url={https://doi.org/10.1109/TGRS.2026.3674451}
}
```

**80. Reasoning with Pixel-level Precision: QVLM Architecture and SQuID Dataset for Quantitative Geospatial Analytics,** ***arXiv / 2026***
- Paper: https://arxiv.org/abs/2601.13401
- Code: https://github.com/PeterAMassih/qvlm-squid
- Status: Verified — stable preprint
- Note: B-level single-image VQA; Input: one satellite image; Contribution: dataset and benchmark; Introduces SQuID with 2,000 single-satellite-image QA examples and a code-generating QVLM for counting, area, distance, and compositional spatial constraints.
```bibtex
@misc{rsvqa202680reasoningpixellevel,
  title={Reasoning with Pixel-level Precision: QVLM Architecture and SQuID Dataset for Quantitative Geospatial Analytics},
  year={2026},
  eprint={2601.13401},
  archivePrefix={arXiv},
  primaryClass={cs.CV},
  url={https://arxiv.org/abs/2601.13401}
}
```

**81. RSCoT: A Rich Semantic Chain-of-Thought for Remote Sensing VQA Based on Module Analysis and Model Collaboration,** ***ICASSP / 2026***
- Paper: https://ieeexplore.ieee.org/document/11461670/
- Code: -
- Status: Verified
- Note: A-level single-image VQA; Input: one remote-sensing image; Contribution: VQA method; Develops a rich-semantic chain-of-thought framework for remote-sensing VQA through module analysis and model collaboration.
```bibtex
@inproceedings{ji2026rscot,
  title={RSCoT: A Rich Semantic Chain-of-Thought for Remote Sensing VQA Based on Module Analysis and Model Collaboration},
  author={Ji, Hongyuan and Wang, Rui},
  booktitle={ICASSP 2026-2026 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP)},
  pages={5976--5980},
  year={2026},
  organization={IEEE}
}
```

**82. RSHR+: Progressive Question-Conditioned Visual Calibration and Structured State-Space Reasoning for Remote Sensing Visual Question Answering,** ***ESWA / 2026***
- Paper: https://www.sciencedirect.com/science/article/pii/S0957417426018658
- Code: -
- Status: Verified
- Note: A-level single-image VQA; Input: one remote-sensing image; Contribution: VQA method; Extends RSHR with progressive question-conditioned visual calibration and structured state-space reasoning.
```bibtex
@article{rsvqa202682rshrprogressivequestion,
  title={RSHR+: Progressive Question-Conditioned Visual Calibration and Structured State-Space Reasoning for Remote Sensing Visual Question Answering},
  journal={Expert Systems with Applications},
  year={2026},
  url={https://www.sciencedirect.com/science/article/pii/S0957417426018658}
}
```

**83. RSHR: Hierarchical Visual Representation and State-Space Reasoning for Remote Sensing Visual Question Answering,** ***ICASSP / 2026***
- Paper: https://www.cmsworkshops.com/ICASSP2026/view_paper.php?PaperNum=4016
- Code: https://github.com/xupengfei-dr/RSHR
- Status: Verified
- Note: A-level single-image VQA; Input: one remote-sensing image; Contribution: VQA method; A lightweight VQA model combining hierarchical remote sensing features with efficient state-space reasoning.
```bibtex
@inproceedings{rsvqa202683rshrhierarchicalvisual,
  title={RSHR: Hierarchical Visual Representation and State-Space Reasoning for Remote Sensing Visual Question Answering},
  booktitle={IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP)},
  year={2026},
  url={https://www.cmsworkshops.com/ICASSP2026/view_paper.php?PaperNum=4016}
}
```

**84. RSSR: Efficient Knowledge Transfer and Deep Spatial Modeling for Remote Sensing Visual Question Answering,** ***CVIU / 2026***
- Paper: https://doi.org/10.1016/j.cviu.2026.104753
- Code: -
- Status: Verified
- Note: A-level single-image VQA; Input: one remote-sensing image; Contribution: VQA method; Transfers pretrained knowledge while using deeper spatial modeling for efficient RSVQA.
```bibtex
@article{rsvqa202684rssrefficientknowledge,
  title={RSSR: Efficient Knowledge Transfer and Deep Spatial Modeling for Remote Sensing Visual Question Answering},
  journal={Computer Vision and Image Understanding},
  year={2026},
  doi={10.1016/j.cviu.2026.104753},
  url={https://doi.org/10.1016/j.cviu.2026.104753}
}
```

**85. Semantic-Aware Remote Sensing Visual Question Answering via Segmentation-Guided Learning,** ***TGRS / 2026***
- Paper: https://doi.org/10.1109/TGRS.2026.3663435
- Code: -
- Status: Verified
- Note: A-level single-image VQA; Input: one optical remote-sensing image; Contribution: VQA method; Uses semantic segmentation results to guide visual feature extraction and image-text alignment.
```bibtex
@article{wen2026semantic,
  title={Semantic-Aware Remote Sensing Visual Question Answering via Segmentation-Guided Learning},
  author={Wen, Shuyi and Mao, Aihua and Yi, Ran and Liu, Yong-Jin},
  journal={IEEE Transactions on Geoscience and Remote Sensing},
  year={2026},
  publisher={IEEE}
}
```

**86. Towards Robust Remote Sensing Visual Question Answering with Spectral Expert Adaptation and Group-Relative Optimization,** ***Neural Networks / 2027 (online 2026)***
- Paper: https://doi.org/10.1016/j.neunet.2026.109308
- Code: -
- Status: Verified
- Note: A-level single-image VQA; Input: one remote-sensing image; Contribution: VQA method; SpectralLoRA-R1 combines spectral expert adaptation with group-relative optimization; it appeared online in 2026 and was assigned to the 2027 volume.
```bibtex
@article{YUAN2027109308,
title = {Towards robust remote sensing visual question answering with spectral expert adaptation and group-relative optimization},
journal = {Neural Networks},
volume = {205},
pages = {109308},
year = {2027},
issn = {0893-6080},
doi = {https://doi.org/10.1016/j.neunet.2026.109308},
url = {https://www.sciencedirect.com/science/article/pii/S0893608026007689},
author = {Junjiang Yuan and Zhe Li and Tingbin Zhang},
keywords = {Remote sensing visual question answering, Vision–language models, Parameter-efficient fine-tuning, Mixture-of-experts, Reinforcement learning with verifiable rewards},
}
```

**87. ViLT and Customized Classification Block for Remote Sensing Visual Question Answering,** ***IATMSI / 2026***
- Paper: https://doi.org/10.1109/IATMSI68868.2026.11465253
- Code: -
- Status: Verified
- Note: A-level single-image VQA; Input: one remote-sensing image; Contribution: VQA method; A lightweight single-image RSVQA method built on ViLT with a customized classification head.
```bibtex
@inproceedings{rsvqa202687viltcustomizedclassificati,
  title={ViLT and Customized Classification Block for Remote Sensing Visual Question Answering},
  booktitle={IEEE International Conference on Artificial Intelligence, Technology, Management and Society Innovation (IATMSI)},
  year={2026},
  doi={10.1109/IATMSI68868.2026.11465253},
  url={https://doi.org/10.1109/IATMSI68868.2026.11465253}
}
```

## Scope Exclusions and Adjacent Work

The following are not counted in the 87-paper single-image total:

- **Optical–SAR or aligned multi-source VQA:** *Can SAR Improve RSVQA Performance?*, *Text-Guided Coarse-to-Fine Fusion Network for Robust Remote Sensing Visual Question Answering*, and *Visual Question Answering on Multiple Remote Sensing Image Modalities*.
- **Bi-temporal/change understanding:** works whose central input is an image pair or temporal sequence.
- **General-purpose remote-sensing MLLMs:** excluded when VQA is only one of many downstream benchmarks rather than a primary contribution.
- **Image-forensics QA:** copy-move forgery question answering is treated as an adjacent specialist direction rather than conventional remote-sensing scene-understanding VQA.
