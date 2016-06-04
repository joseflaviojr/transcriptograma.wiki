#Ferramentas para Transcriptograma / Tools for Transcriptogram

Ferramentas para construção e estudo de transcriptogramas.

Tools for building and study of transcriptograms.

**Reference:** _Rybarczyk-Filho, J. L. L., Castro, M. A., Dalmolin, R. J., Moreira, J. C., Brunnet, L. G., and de Almeida, R. M. (2011). Towards a genome-wide transcriptogram: the Saccharomyces cerevisiae case. Nucleic acids research, 39(8):3005–3016._

##Caso de Uso / Use Case

[Presentation](https://github.com/joseflaviojr/transcriptograma/raw/master/UseCase-Leukemia/Presentation.pdf)

![Leukemia](https://raw.githubusercontent.com/joseflaviojr/transcriptograma/master/UseCase-Leukemia/Chart_Average_Patients.png)

##Instalação / Installation

Download:

    cd /usr/local
    git clone https://github.com/joseflaviojr/transcriptograma.git

Definir variável de ambiente TRANSCRIPTOGRAMA.

Set TRANSCRIPTOGRAMA environment variable.

Mac OS:

    echo "export TRANSCRIPTOGRAMA=/usr/local/transcriptograma" >> /etc/bashrc
    source /etc/bashrc
    echo "$TRANSCRIPTOGRAMA" >> /etc/paths

Linux:

    echo "export TRANSCRIPTOGRAMA=/usr/local/transcriptograma" >> /etc/bash.bashrc
    echo "export PATH=\$PATH:/usr/local/transcriptograma" >> /etc/bash.bashrc
    source /etc/bash.bashrc

Compilar C++ / Compile C++:

    cd $TRANSCRIPTOGRAMA
    make

Compilar Java (opcional) / Compile Java (optional):

    cd $TRANSCRIPTOGRAMA/Java
    gradle clean build

##Comandos disponíveis / Available commands

Execute-os sem argumentos para obter detalhes.

Run them without arguments for details.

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
