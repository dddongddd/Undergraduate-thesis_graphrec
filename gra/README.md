# Undergraduate Thesis: Graph Neural Networks for Social Recommendation

基于图神经网络的社交网络智能推荐方法设计 —— 本科毕业设计

## Project Structure

`
gra/
├── graphrec/                   # Main project code
│   ├── data/                    # Datasets (download manually, see links below)
│   ├── notebook/                # Jupyter Notebook experiments
│   └── src/                     # Source code
├── graph network周报+文献/       # Weekly reports and literature
├── OKR周报/                      # OKR reports
└── tex/                         # LaTeX thesis source
`

## Datasets

Three social recommendation datasets are used. Please download and place them in the corresponding directories:

### 1. CiaoDVD
- **Source**: [LibRec - CiaoDVD](https://guoguibing.github.io/librec/datasets/ciaodvd.zip)
- **Path**: gra/graphrec/data/ciaodvd/
- **Files**: movie-ratings.txt, eview-ratings.txt, 	rusts.txt, eadme.txt

### 2. Epinions
- **Source**: [LibRec - Epinions](https://guoguibing.github.io/librec/datasets/epinions.zip)
- **Path**: gra/graphrec/data/epinions/
- **Files**: ating.txt, mc.txt, user_rating.txt, NOTE.txt

### 3. FilmTrust
- **Source**: [LibRec - FilmTrust](https://guoguibing.github.io/librec/datasets/filmtrust.zip)
- **Path**: gra/graphrec/data/filmtrust/
- **Files**: atings.txt, 	rust.txt, eadme.txt

### Backup Download
- [LibRec Datasets Homepage](https://guoguibing.github.io/librec/datasets/)
- [CiaoDVD](https://guoguibing.github.io/librec/datasets/ciaodvd.zip)
- [Epinions](https://guoguibing.github.io/librec/datasets/epinions.zip)
- [FilmTrust](https://guoguibing.github.io/librec/datasets/filmtrust.zip)

## Quick Start

1. Download datasets and place in corresponding directories
2. Configure Python environment (conda recommended)
3. Run notebooks in graphrec/notebook/

## License

For academic research only.
