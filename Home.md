#Ferramentas para Transcriptograma / Tools for Transcriptogram

Ferramentas para construção e estudo de transcriptogramas.

Tools for building and study of transcriptograms.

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
    echo "export PATH=$PATH:$TRANSCRIPTOGRAMA" >> /etc/bash.bashrc
    source /etc/bash.bashrc

Compilar C++ / Compile C++:

    cd $TRANSCRIPTOGRAMA
    make

Compilar Java (opcional) / Compile Java (optional):

    cd $TRANSCRIPTOGRAMA/Java
    gradle jar

##Comandos disponíveis / Available commands

Execute-os sem argumentos para obter detalhes.

Run them without arguments for details.

    ConverterNomesParaNumeros.sh
    ConverterNumerosParaNomes.sh
    Estatistica.sh
    Experimento.sh
    GerarGrafico.sh
    GerarImagem.sh
    GerarImagensDeExperimento.sh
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
    
    _rede.txt.matriz.csv_
    _rede.txt.nomes.txt_

Para ordenar por 10h cada matriz do diretório corrente:

To order by 10 hours each matrix of the current directory:

    sudo Experimento.sh "*.csv" 1200 30 1 Cla
    
    _rede.txt.matriz.csv.CLA[1].txt_
    _rede.txt.matriz.csv.CLA[1].estat.txt_

Para gerar imagens (.png) de cada ordenamento (diretório corrente):

To generate images (.png) of each ordering (current directory):

    GerarImagensDeExperimento.sh .
    
    _rede.txt.matriz.csv_IMAGENS/CLA/0001/*.png_
    _rede.txt.matriz.csv.CLA[1].ordem.txt_
    _rede.txt.matriz.csv.CLA[1].disp.txt_
