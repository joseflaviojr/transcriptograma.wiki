#Ferramentas para Transcriptograma / Tools for Transcriptogram

Ferramentas para construção e estudo de transcriptogramas.

Tools for building and study of transcriptograms.

**Reference:** _Rybarczyk-Filho, J. L. L., Castro, M. A., Dalmolin, R. J., Moreira, J. C., Brunnet, L. G., and de Almeida, R. M. (2011). Towards a genome-wide transcriptogram: the Saccharomyces cerevisiae case. Nucleic acids research, 39(8):3005–3016._

##Exemplo / Example

![Exemplo](https://raw.githubusercontent.com/joseflaviojr/transcriptograma/master/Exemplo.png)

##Instalação / Installation

Download das ferramentas:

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
    gradle jarDist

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
    GerarGrafico.sh
    GerarImagem.sh
    GerarImagensDeExperimento.sh
    GraficoTranscriptograma.sh
    Heatmap.sh
    Informacao.sh
    Inverter.sh
    MatrizAdjacencias.sh
    ModularidadeDensidade.sh
    ModularidadeJanela.sh
    Normalizar.sh
    OrdenamentoVisual.sh
    OrganizarTabela.sh
    PosicaoMedia.sh
    SelecionarLinhas.sh
    SepararModulosColoridos.sh
    Traduzir.sh
    Transcriptograma.sh
    Transpor.sh

##Ordenamento de Redes de Proteínas / Protein Network Ordering

Formato do arquivo de rede / Network file format (rede.txt):

    gene1    gene2
    genex    geney
    ...

Gerar matriz de adjacências da rede:

Generate adjacency matrix of the network:

    MatrizAdjacencias.sh rede.txt nao tab
    
    rede.txt.matriz.csv
    rede.txt.nomes.txt

Para ordenar por 10h cada matriz do diretório corrente:

To order by 10 hours each matrix of the current directory:

    sudo Experimento.sh "*.csv" 3600 10 1 Cla
    
    rede.txt.matriz.csv.CLA[1].txt
    rede.txt.matriz.csv.CLA[1].estat.txt

Para gerar imagens (.png) de cada ordenamento (diretório corrente):

To generate images (.png) of each ordering (current directory):

    GerarImagensDeExperimento.sh .
    
    rede.txt.matriz.csv_IMAGENS/CLA/0001/*.png
    rede.txt.matriz.csv.CLA[1].ordem.txt
    rede.txt.matriz.csv.CLA[1].disp.txt

Ordenamento final / Final ordering:

    ConverterNumerosParaNomes.sh "rede.txt.matriz.csv.CLA[1].ordem.txt" "rede.txt.nomes.txt" > rede.txt.ordenamento.txt
    
    rede.txt.ordenamento.txt

##Transcriptograma / Transcriptogram

Primeiro, calcula-se as modularidades do ordenamento escolhido:

First, the modularities are calculated by the chosen ordering:

    ModularidadeJanela.sh "rede.txt.matriz.csv" "rede.txt.matriz.csv.CLA[1].ordem.txt" 251 > modjanela.txt
    ModularidadeDensidade.sh "rede.txt.matriz.csv" "rede.txt.matriz.csv.CLA[1].ordem.txt" 60 > moddensidade.txt
    
    modjanela.txt
    moddensidade.txt

Segundo, formata-se a expressão gênica temporal obtida com microarray ou outra tecnologia:

Second, format the temporal gene expression obtained from microarray or other technology:

    10157_at    41.3    33.8    28.5
    10158_at    1496    544.7   429.5
    10159_at    63.9    133     140.5
    ...

Terceiro, traduzir, se necessário, os nomes dos genes para o padrão utilizado na construção da rede (comando `Traduzir.sh`).

Third, translate, if necessary, the names of the genes to the standard used in the network building (`Traduzir.sh` command).

    YLR177W    41.3    33.8    28.5
    YLR178C    1496    544.7   429.5
    YLR179C    63.9    133     140.5
    ...

Ordenar as linhas do arquivo de expressão gênica conforme ordenamento obtido:

Sort the rows of the gene expression file according to ordering:

    OrganizarTabela.sh rede.txt.ordenamento.txt expressao.genes.txt tab > expressao.genes.ord.txt
    
    expressao.genes.ord.txt

Finalmente, o transcriptograma:

Finally, the transcriptogram:

    Transcriptograma.sh expressao.genes.ord.txt 251 > transcriptograma.txt
    
    transcriptograma.txt

##Análise / Analysis

O comando `GraficoTranscriptograma.sh` pode ser utilizado para gerar uma representação visual do transcriptograma. Abra o SVG no Google Chrome e clique na imagem para obter a posição do gene correspondente.

The `GraficoTranscriptograma.sh` command can be used to generate a visual representation of the transcriptogram. Open the SVG in Google Chrome and click in the image to get the position of the corresponding gene.

    GraficoTranscriptograma.sh modjanela.txt moddensidade.txt transcriptograma.txt "0" transcriptograma.svg
    
    transcriptograma.svg

Gerar imagem da modularidade por janela.

Generate image of the window modularity.

    GerarGrafico.sh modjanela.txt area 600 000000 modjanela.png
    
    modjanela.png

Colorir a modularidade por janela.

Coloring the window modularity.

    Fronteiras.sh modjanela.txt 50 6 | ColorirModulos.sh modjanela.png modjanela_cor.png
    
    modjanela_cor.png

Separar genes por módulos.

Separate genes by modules.

    SepararModulosColoridos.sh rede.txt.ordenamento.txt modjanela_cor.png
    
    modjanela_cor_001.txt
    modjanela_cor_002.txt
    modjanela_cor_003.txt
    modjanela_cor_NNN.txt

Enriquecimento funcional dos módulos através de teste hipergeométrico - Gene Ontology/Term Enrichment Service. Preferencialmente, `rede.txt.ordenamento.txt` deve estar no formato "Entrez Gene".

Functional enrichment of the modules through hypergeometric test - Gene Ontology/Term Enrichment Service. Preferably, `rede.txt.ordenamento.txt` must be in the "Entrez Gene" format.

    Enriquecer.sh Hs BP GO_BP.txt modjanela_cor_001.txt modjanela_cor_NNN.txt
    Enriquecer.sh Hs MF GO_MF.txt modjanela_cor_001.txt modjanela_cor_NNN.txt
    Enriquecer.sh Hs CC GO_CC.txt modjanela_cor_001.txt modjanela_cor_NNN.txt
    
    GO_BP.txt
    GO_MF.txt
    GO_CC.txt
    modjanela_cor_001.txt.GO-BP.txt
    modjanela_cor_001.txt.GO-MF.txt
    modjanela_cor_001.txt.GO-CC.txt
    modjanela_cor_NNN.txt.GO-BP.txt
    modjanela_cor_NNN.txt.GO-MF.txt
    modjanela_cor_NNN.txt.GO-CC.txt

Gerar heat map dos arquivos `GO_*.txt`.

Generate heat map of the `GO_*.txt` files.

    Heatmap.sh GO_BP.txt M 50
    Heatmap.sh GO_MF.txt M 50
    Heatmap.sh GO_CC.txt M 50
    
    GO_BP.png
    GO_MF.png
    GO_CC.png