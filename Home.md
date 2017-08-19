# Transcriptograma

*Ferramentas para estudo e pesquisa de transcriptogramas.*

Tools for studying and researching transcriptograms.

**Note:** This project is characterized as a transcriptogram laboratory. There is no intention to launch a product.

Products derived from this project:

* [transmod](https://github.com/joseflaviojr/transmod)

**Contributors:**
* José Flávio de Souza Dias Júnior - joseflaviojr@gmail.com
* Ronnie Alves - alvesrco@gmail.com
* Thérèse Commes - therese.commes@gmail.com

## Reference

DIAS JÚNIOR, J.F.S.; ALVES, R.; COMMES, T. [A module-based approach for evaluating differential genome-wide expression profiles](https://doi.org/10.1109/BRACIS.2016.069). In the 5th Brazilian Conference on Intelligent System ([BRACIS](http://cin.ufpe.br/%7Ebracis2016/)). Recife, PE, Brazil, October 9-12, 2016.

## What are transcriptograms?

Transcriptograms are gene expression profiles projected along an optimal seriation/clustering of a protein-protein interaction (PPI) network.

Transcriptograms were introduced by [Rybarczyk-filho et al. (2011)](http://www.ncbi.nlm.nih.gov/pmc/articles/PMC3082889/). So, a new gene expression analysis and a method called Cost Function Method (CFM) was presented to build transcriptograms. CFM defines a mathematical metric that correlates the distance between two genes on the list with their mutual influence regarding the PPI network used as reference. 

Transcriptograms are independently of the profilling protocol and, this is due to the fact that seriation identifies network modules directly over the PPI to further explore gene expression profiles, by the projection of gene expression over the corresponding network modularity.

## What is the main contribution regarding classical gene expression analysis?

In classical transcriptome data analysis genes are clustered either by their co-expression, or co-variation in time, assuming that these cluster definitions are closed linked to the stage the cell is going through or on the protocol used to assessed sample(s).

**The cluster solution given by transcriptograms is independent from the specific stage the cells are at a given time, or the protocol used to produce the transcriptomes.** The gene rank, inferred through seriation, correlates the distance between any pair of genes in the cluster with the probability that they interact (based on the reference PPI).  

**Seriation is the most costly part of building transcriptograms. We provide a new method called Claritate, which explores a spatial-efficient graph partition method for clustering the reference PPI.**

## Pipeline

![Pipeline](https://raw.githubusercontent.com/joseflaviojr/transcriptograma/master/Pipeline.png)

Pipeline for transcriptograms data analysis.

**(a)** The graph that representing the PPI network is transformed into an adjacency matrix.

**(b)** The adjacency matrix is optimally adjusted by a seriation algorithm (CFM or Claritate).

**(c)** The seriation is extracted from the adjacency matrix.

**(d)** The window modularity is calculated based on network seriation and its modules are evidenced by the peaks.

**(e)** The expression data (RNA-Seq or Microarray) are adjusted along the window modularity, resulting in the transcriptogram.

**(f)** A module-based analysis for evaluating differential genome-wide expression profiles.

## Use Case

[Presentation step by step using this tools.](https://github.com/joseflaviojr/transcriptograma/raw/master/UseCase-Leukemia/Presentation.pdf)

[Click here to access all data and commands.](https://github.com/joseflaviojr/transcriptograma/tree/master/UseCase-Leukemia)

![Leukemia](https://raw.githubusercontent.com/joseflaviojr/transcriptograma/master/UseCase-Leukemia/Chart_Average_Patients.png)

## Installation

Prequisites:

* JavaSE SDK >= 6
* R >= 3.2.3
* C++ Compiler and GNU Make
* SVG interactive viewer, as the Google Chrome

Download:

```shell
cd /usr/local
git clone https://github.com/joseflaviojr/transcriptograma.git
```

Set TRANSCRIPTOGRAMA environment variable.

Mac OS:

```shell
echo "export TRANSCRIPTOGRAMA=/usr/local/transcriptograma" >> ~/.bash_profile
echo "export PATH=\$PATH:/usr/local/transcriptograma" >> ~/.bash_profile
source ~/.bash_profile
```

Linux:

```shell
echo "export TRANSCRIPTOGRAMA=/usr/local/transcriptograma" >> /etc/bash.bashrc
echo "export PATH=\$PATH:/usr/local/transcriptograma" >> /etc/bash.bashrc
source /etc/bash.bashrc
```

Compile C++:

```shell
cd $TRANSCRIPTOGRAMA
make
```

Compile Java (optional):

```shell
cd $TRANSCRIPTOGRAMA/Java
gradle clean build
```

## Available commands

Run them without arguments for details:

    ColorirModulos.sh
    ConverterGenes.sh
    ConverterNomesParaNumeros.sh
    ConverterNumerosParaNomes.sh
    DEG.sh
    Enriquecer.sh
    Estatistica.sh
    Experimento.sh
    Fronteiras.sh
    FronteirasDEG.sh
    GerarGrafico.sh
    GerarImagem.sh
    GerarImagensDeExperimento.sh
    GraficoTranscriptograma.sh
    Heatmap.sh
    HeatmapDEG.sh
    Informacao.sh
    Inverter.sh
    MatrizAdjacencias.sh
    MediaModulos.sh
    MediaPerfis.sh
    ModularidadeDensidade.sh
    ModularidadeJanela.sh
    ModularidadeJanelaRestrita.sh
    Normalizar.sh
    OrdenamentoVisual.sh
    OrganizarTabela.sh
    PosicaoMedia.sh
    Qualidade.sh
    RecolorirModulos.sh
    SelecionarLinhas.sh
    SepararModulos.sh
    SepararModulosColoridos.sh
    Silhouette.sh
    Traduzir.sh
    TraduzirColuna.sh
    Transcriptograma.sh
    Transpor.sh