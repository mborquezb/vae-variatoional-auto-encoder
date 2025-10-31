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
conda clean --all --yes 

```


## gpu

```bash
# verificación de acceso a GPU integrada al mac
python -c "import torch; print('PyTorch:', torch.__version__); print('Torchvision:', __import__('torchvision').__version__); print('MPS available:', torch.backends.mps.is_available())"
```