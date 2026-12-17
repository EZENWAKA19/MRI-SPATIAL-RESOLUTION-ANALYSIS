**Effect of MRI Spatial Resolution on Deep Learning-Based Hippocampal Segmentation and Volumetric Measurement**  


*Medical Image Analysis | Python, PyTorch, 3D U-Net, NiBabel, NumPy, SciPy*

Developing a deep learning-based investigation into how MRI spatial resolution influences automated hippocampal segmentation and derived volumetric measurements. Using the Medical Segmentation Decathlon Task04 Hippocampus dataset.
I implemented a 3D medical image preprocessing pipeline incorporating foreground-based intensity normalization,spatial standardization and image-mask alignment.
I designed and implemented a compact 3D U-Net architecture to learn volumetric anatomical representations and distinguish hippocampal segmentation classes. 
The experimental framework incorporates Cross-Entropy optimization, class-specific Dice evaluation, validation-based model selection and checkpointing.
I examined segmentation performance and volumetric measurement sensitivity under controlled reductions in MRI spatial resolution, with particular relevance to the reliability of quantitative neuroimaging in resource-constrained imaging settings.
