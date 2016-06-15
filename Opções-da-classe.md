# Opções da classe

Ao criar um documento utilizando a classe `unisc`, podem ser especificadas algumas opções de configuração, por exemplo:

```tex
\documentclass[tc]{unisc}       % Passando a opção "tc" para a classe
```

As opções disponíveis são descritas abaixo.

## tc

Configura que o documento que está sendo escrito é um Trabalho de Conclusão de Curso. Será utilizado o padrão estabelecido pela UNISC para formatação de trabalhos acadêmicos.

**AVISO:** esta opção NÃO DEVE ser utilizada ao mesmo tempo que `propostatc`.

## propostatc

Configura que o documento que está sendo escrito é uma Proposta de Trabalho de Conclusão de Curso. Será utilizado o estilo pré-definido para propostas de TCC.

**AVISO:** esta opção NÃO DEVE ser utilizada ao mesmo tempo que `tc`.

## showlinks

Configura que os links devem ficar destacados com cor azul no PDF gerado. Se essa opção não for especificada, os links ainda são gerados, porém ficam com a mesma cor do texto (modo utilizado para impressão).

Exemplo utilizando a opção `showlinks`:

```tex
\documentclass[tc,showlinks]{unisc}
```

> ![com opção showlinks](https://cloud.githubusercontent.com/assets/1799015/16100131/ad589882-3332-11e6-9225-b6f74639d8a4.png)

Exemplo sem utilizar a opção `showlinks`:

```tex
\documentclass[tc]{unisc}
```

> ![sem opção showlinks](https://cloud.githubusercontent.com/assets/1799015/16100130/ad588612-3332-11e6-8532-654969a79270.png)

## Opções herdadas

A classe `unisc` estende a classe padrão `report` adicionando as opções acima descritas. Todas as opções não reconhecidas pela classe `unisc` são passadas para a classe `report`, então, embora não seja recomendado, caso seja necessário alterar as opções da classe `report` isso pode ser feito sem problemas.

Algumas das opções disponíveis na classe `report` são:

| Opção  | Descrição |
| ------ | --------- |
| 10pt, 11pt, 12pt | Tamanho da fonte. A classe `unisc` utiliza por padrão o tamanho `12pt`. |
| a4paper, letterpaper, a5paper, b5paper, executivepaper, legalpaper | Tamanho da folha de papel. A classe `unisc` utiliza por padrão `a4paper` |
| twoside, oneside | Formato o documento para impressão em frente e verso (`twoside`) ou em apenas um lado da folha (`oneside`). O padrão é `oneside`. |
| twocolumn | Formata o texto em duas colunas. |
| landscape | Altera a orientação da folha para paisagem (o padrão é retrato). |
| draft | Gera o documento no modo de rascunho (com anotações nas margens e sem imagens). |

Fonte e mais informações: https://en.wikibooks.org/wiki/LaTeX/Document_Structure