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

##Ordenamento de Redes de Proteínas / Protein Network Ordering

Formato do arquivo de rede / Network file format (rede.txt):

    gene1    gene2
    genex    geney
    ...

Matriz de adjacências / Adjacency matrix:

    MatrizAdjacencias.sh rede.txt nao tab