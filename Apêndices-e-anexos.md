Os apêndices e anexos são utilizados para acrescentar informações ao trabalho. A diferença entre eles é que o **apêndice** é elaborado pelo próprio autor, enquanto que o **anexo** não é elaborado pelo autor.

Os apêndices e anexos devem ser incluídos no final do trabalho, depois das referências.

## Apêndices

Para começar a incluir os apêndices, deve ser utilizado o comando `\appendix`. Com isso, todos os capítulos criados depois desse comando com `\chapter` serão considerados apêndices.

```tex
\appendix

\chapter{Título do primeiro apêndice}

Este é o conteúdo do APÊNDICE A.

\chapter{Outro apêndice}

Este será o texto do APÊNDICE B.
```


## Anexos

Para começar a incluir os anexos, deve ser utilizado o comando `\annex`. Com isso, todos os capítulos criados depois desse comando com `\chapter` serão considerados anexos.

```tex
\annex

\chapter{Título do primeiro anexo}

Este é o conteúdo do ANEXO A.

\chapter{Outro anexo}

Este será o texto do ANEXO B.
```

## Pontos de dúvida

* As [Normas para apresentação de trabalhos](http://unisc.br/images/upload/com_editora_livro/EbookNormas2017.pdf) da UNISC (HELFER; HAAS; AGNES, 2017) não especificam se os títulos dos apêndices e anexos devem ser escritos em letras maiúsculas ou minúsculas:
  * Os exemplos do livro de normas utilizam letras minúsculas tanto no sumário como nos elementos pós-textuais;
  * O abnTeX utiliza letras maiúsculas no sumário e minúsculas nos elementos pós-textuais;
  * O LaTeX UNISC utiliza letras maiúsculas tanto no sumário como nos elementos pós-textuais.
