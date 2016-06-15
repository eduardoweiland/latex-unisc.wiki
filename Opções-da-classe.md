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
