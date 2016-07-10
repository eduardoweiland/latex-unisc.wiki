# Escrevendo um documento

Como todos os documentos LaTeX, trabalhos escritos com o modelo LaTeX UNISC podem ser divididos em duas partes importantes: o preâmbulo e o conteúdo. O preâmbulo é onde são definidas as informações do trabalho, como título, autores, orientadores, nome do curso, entre outros. O conteúdo é onde o trabalho é escrito, e deve seguir uma sequência correta para estar de acordo com o padrão de formatação.

## Preâmbulo

O preâmbulo de um documento LaTeX compreende tudo o que está acima do comando `\begin{document}` no arquivo principal. Um exemplo completo de preâmbulo utilizando o modelo LaTeX UNISC é exibido abaixo.

```tex
\documentclass[tc]{unisc}

\usepackage[T1]{fontenc}        % Suporte a acentuação no arquivo de saída
\usepackage[utf8]{inputenc}     % Codificação dos arquivos de entrada em UTF-8
\usepackage[english,brazilian]{babel}

\usepackage{graphicx}           % Para adicionar figuras
\usepackage{float}              % Maior controle de objetos "float" (tabelas, figuras, etc.)

\title{Título do trabalho}

\author{Sobrenome}{Nome}
\advisor[Prof. Msc.]{Sobrenome}{Nome}
\advisorF[Profa. Dra.]{Sobrenome}{Nome}
\reviewer[Prof. Msc.]{Sobrenome}{Nome}
\reviewerF[Prof. Dr.]{Sobrenome}{Nome}

\dept{Departamento de Computação}
\course{Curso de Ciência da Computação}
\degree{Bacharel em Ciência da Computação}
\location{Santa Cruz do Sul}{RS}
\date{23}{junho}{2016}

\makeindex
```

No começo, é utilizado o comando `\documentclass[tc]{unisc}` para iniciar o documento e especificar que deve ser utilizado o padrão de formatação da UNISC. As opções que podem ser utilizadas aqui são descritas em [[Opções da classe]].

Em seguida, são incluídos alguns pacotes que configuram a codificação de caracteres utilizada para ler os arquivos fonte e gerar os arquivos de saída. Na maioria dos casos, incluir esses comandos exatamente como apresentados nesse exemplo deve funcionar.

```tex
\usepackage[T1]{fontenc}        % Suporte a acentuação no arquivo de saída
\usepackage[utf8]{inputenc}     % Codificação dos arquivos de entrada em UTF-8
```

O comando seguinte também é utilizado para incluir um pacote, nesse caso, o `babel`. O pacote `babel` contém as definições de hifenização para diferentes idiomas. As opções de inclusão do pacote devem listar os idiomas que serão mais utilizados no documento. Em geral, devem ser listados o idioma utilizado no resumo em língua estrangeira e o idioma principal do documento. **IMPORTANTE**: o último idioma listado é o que será utilizado como padrão no documento.

```tex
\usepackage[english,brazilian]{babel}
```

Outros pacotes que são utilizados no documento podem ser incluídos logo depois. Por exemplo, pode ser adicionado o pacote **graphicx** para adicionar figuras e o pacote **float** para controlar o posicionamento dos elementos.

```tex
\usepackage{graphicx}           % Para adicionar figuras
\usepackage{float}              % Maior controle de objetos "float" (tabelas, figuras, etc.)
```

### Informações sobre o trabalho

Ainda no preâmbulo, são definidas as informações do documento que está sendo escrito. A primeira informação necessária é o título do trabalho, por exemplo:

```tex
\title{Desenvolvimento de um modelo \LaTeX\ para escrita de documentos nos padrões da UNISC}
```

Na sequência, devem ser informados o autor principal do trabalho, o(s) orientador(es), coorientador(es) e avaliador(es). Para isso, existem alguns comandos específicos disponíveis:

* `\author{Sobrenome}{Nome}`: especifica um autor principal do trabalho
* `\advisor[Título]{Sobrenome}{Nome}`: especifica um orientador
* `\advisorF[Título]{Sobrenome}{Nome}`: especifica uma orientadora
* `\coadvisor[Título]{Sobrenome}{Nome}`: especifica um coorientador
* `\coadvisorF[Título]{Sobrenome}{Nome}`: especifica uma coorientadora
* `\reviewer[Título]{Sobrenome}{Nome}`: especifica um revisor
* `\reviewerF[Título]{Sobrenome}{Nome}`: especifica uma revisora

Nesses comandos, _Título_ deve ser a títulação do professor, por exemplo, Prof. Msc., Profa. Dra., etc. Os comandos terminados em **F** são utilizados para alterar o gênero dos rótulos para feminino. Por exemplo, `\advisor` irá exibir **Orientador**, enquanto que `\advisorF` irá exibir **Orientadora**.

Após a definição dos autores, orientadores e avaliadores, devem ser informadas as informações do curso e do departamento, utilizando os comandos exibidos abaixo:

```tex
\dept{Departamento de Computação}
\course{Curso de Ciência da Computação}
\degree{Bacharel em Ciência da Computação}
```

Em seguida, são informadas algumas informações básicas, como a cidade e a data de entrega do trabalho:

```tex
\location{Santa Cruz do Sul}{RS}
\date{23}{junho}{2016}
```
