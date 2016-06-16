# Modelo LaTeX UNISC

## Instalação

A forma mais fácil de começar a utilizar o modelo LaTeX UNISC para escrever um documento é copiar todos os arquivos da pasta src do repositório para a mesma pasta em que o arquivo **.tex** principal está. Os arquivos que precisam ser copiados são:

* **unisc.cls**: classe principal que define todos os estilos
* **namedefs.babel**: arquivo com a configuração de nomes padrão para capítulos (e.g. Lista de Tabelas, Sumário, etc.)
* **propostatc.def**: configurações específicas da classe para escrever uma Proposta de TCC
* **tc.def**: configurações específicas da classe para escrever um TCC

## Usando o modelo

Para utilizar o template em um documento LaTeX, deve ser utilizada a classe **unisc**. Uma opção obrigatória que deve ser informada é o tipo de documento que está sendo escrito. As opções de documentos disponíveis são **tc** e **propostatc**. Exemplos:

```latex
\documentclass[propostatc]{unisc}   % Para escrever um proposta de trabalho de conclusão
\documentclass[tc]{unisc}           % Para escrever um trabalho de conclusão (I ou II)
```

Outras opções disponíveis para a classe `unisc` são listadas em [[Opções da classe]].

Uma descrição mais completa de como utilizar o modelo pode ser encontrada em [[Escrevendo um documento]].

## Contribuindo para o modelo

Contribuições são sempre bem-vindas! Você pode ajudar:

* Escrevendo documentação de como utilizar o LaTeX UNISC (falta bastante coisa!)
* Utilizando nos seus trabalhos e [reportando problemas](https://github.com/eduardoweiland/latex-unisc/issues/new) encontrados
* Corrigindo, atualizando e melhorando o modelo (ver a página [[Hacking]])

## Escrevendo uma Proposta de TCC

## Escrevendo um TCC

