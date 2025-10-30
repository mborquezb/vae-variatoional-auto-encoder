# vae-variatoional-auto-encoder

## mbb-cc66t-1-assignment-4

### hardware

- **Model**: MacBook Pro 14" (2023)  
- **Chip**: Apple M2 Max (12-core CPU, 38-core GPU, 16-core Neural Engine)  
- **Architecture**: arm64 (Apple Silicon)  
- **Memory**: 32 GB unified RAM  
- **Graphics**: Integrated Apple GPU with full Metal 4 support  
- **OS**: macOS 26.0 (Build 25A354)  

### conda environment setup

```bash
# definición de entorno para uso de conda
conda env create -f environment.yml

# activación del environment
conda activate mbb-cc66t-1-assignment-4

# registro de kernel en jupyter
python -m ipykernel install --user --name mbb-cc66t-1-assignment-4 --display-name "Python (mbb-cc66t-1-assignment-4)"

# desactivar el entorno
conda deactivate

# comando para actualizar el entorno
conda env update --file environment.yml --prune 

conda remove -n mbb-cc66t-1-assignment-4 --all    

```


## gpu

```bash
# verificación de acceso a GPU integrada al mac
python -c "import torch; print('PyTorch:', torch.__version__); print('Torchvision:', __import__('torchvision').__version__); print('MPS available:', torch.backends.mps.is_available())"
```

## estructura proyecto jupyter notebook

<pre>
segformer-dinov3-segmentation/
├── .gitignore
├── README.md
├── environment.yml
├── mbb-cc66t-1-assignment-4.ipynb
├── mbb-cc66t-1-assignment-4.html
├── src/
│   ├── utils.py
├── models/
│   └── dinov3/
│       ├── dinov3_vit7b16_pretrain_lvd1689m-a955f4ea.pth
│       ├── dinov3_vitb16_pretrain_lvd1689m-73cec8be.pth
│       ├── dinov3_vith16plus_pretrain_lvd1689m-7c1da9a5.pth
│       ├── dinov3_vitl16_pretrain_lvd1689m-8aa4cbdd.pth
│       ├── dinov3_vits16_pretrain_lvd1689m-08c60483.pth
│       └── dinov3_vits16plus_pretrain_lvd1689m-4057cbaa.pth
├── outputs/
│   ├── interim/

│   ├── parquets/
│   │   ├── df_resumen_imagenes.parquet
│   │   ├── df_resumen_prendas.parquet
│   │   ├── df_dice_dataset.parquet
│   │   ├── back_df_features_segformer.parquet
│   │   └── back_df_features_dinov3.parquet
│   └── tables/
│       ├── mapping_etiquetas_dataset_vs_modelo.png
│       └── mapping_etiquetas_modelo_vs_dataset.png
├── data/
│   ├── preprocessed/
│   │   ├── annotations/ 
│   │   ├── images/ 
│   │   └── logs/ 
│   ├── raw/
│   │   └── modanet/
│   │       ├── annotations-seg/
│   │       └── images/
│   ├── annotations-seg.tar
│   ├── images_modanet.tar
│   └── mike-patton.jpg  
</pre>
