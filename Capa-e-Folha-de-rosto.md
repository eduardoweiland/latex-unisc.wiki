As informações apresentadas na capa e na folha de rosto do trabalho são configuradas através de comandos específicos no preâmbulo do documento (isto é, antes do `\begin{document}`).

## Informações do trabalho

### Título

O título do trabalho é informado com o comando `\title`. Exemplo:

```tex
\title{Desenvolvimento de um modelo \LaTeX\ para escrita de documentos nos padrões da UNISC}
```

### Autor

Para informar o nome do autor principal do trabalho, é utilizado o comando `\author`. Exemplo:

```tex
\author{Sobrenome}{Nome SegundoNome}
```

### Orientador(a) e Coorientador(a)

Para informar o nome do orientador, utiliza-se o comando `\advisor` ou `\advisorF` (para orientadora). Exemplos:

```tex
\advisor[Título]{Sobrenome}{Nome}
\advisor[Prof. Msc.]{da Silva}{Fulano}
\advisorF[Profa. Dra.]{da Silva}{Fulana}
```

Se houver um coorientador do trabalho, os comandos utilizados são `\coadvisor` e `\coadvisorF`. Exemplos:

```tex
\coadvisor[Título]{Sobrenome}{Nome}
\coadvisor[Prof. Msc.]{da Silva}{Fulano}
\coadvisorF[Profa. Dra.]{da Silva}{Fulana}
```

### Avaliadores(as)

Os avaliadores são informados no trabalho com os comandos `\reviewer` e `\reviewerF`. Exemplos:

```tex
\reviewer[Título]{Sobrenome}{Nome}
\reviewer[Prof. Msc.]{da Silva}{Fulano}
\reviewerF[Profa. Dra.]{da Silva}{Fulana}
```

### Curso

As informações necessárias sobre o curso são o departamento (comando `\dept`), o nome do curso (comando `\course`) e o grau que será obtido (comando `\degree`). Exemplos:

```tex
\dept{Departamento de Computação}
\course{Curso de Ciência da Computação}
\degree{Bacharel em Ciência da Computação}
```

### Cidade

Para informar a cidade e a UF é utilizado o comando `\location`. Exemplo:

```tex
\location{Santa Cruz do Sul}{RS}
```

### Data

A data de entrega do trabalho pode ser informada com o comando `\date`. Se nenhuma data for informada, será utilizada a data do dia em que o arquivo for compilado. Exemplo:

```tex
\date{23}{junho}{2016}
```

## Capa

Para trabalhos de conclusão de curso, em que a capa do trabalho deve ser impressa na capa padrão da UNISC, existe um comando específico para gerar a página no formato correto. As propostas de TCC, que não utilizam a capa padrão da UNISC, _não devem_ utilizar esse comando (devem utilizar apenas a [Folha de rosto](#folha-de-rosto)).

Para incluir a capa no TCC, depois de ter todas as informações configuradas no preâmbulo, basta utilizar o comando:

```tex
\makecapa
```

Exemplo de capa gerada pelo modelo:

> ![Exemplo de capa](https://cloud.githubusercontent.com/assets/1799015/26533251/d8e96ab4-43ec-11e7-9d77-2c1897aa8e07.png)

## Folha de rosto

A folha de rosto, que serve como capa na proposta de TCC, pode ser incluída no trabalho com o comando:

```tex
\maketitle
```

Exemplo de folha de rosto de trabalho de conclusão de curso:

> ![Exemplo de folha de rosto de TCC](https://cloud.githubusercontent.com/assets/1799015/26533253/d92adb5c-43ec-11e7-8eab-43b8123685f2.png)

Exemplo de folha de rosto de proposta de TCC:

> ![Exemplo de folha de rosto de proposta de TCC](https://cloud.githubusercontent.com/assets/1799015/26533252/d924fdd6-43ec-11e7-9c36-7f0a302972a8.png)