Para manter o código LaTeX organizado e fácil de entender, é importante definir algum critério para organização do trabalho. Habitualmente, isso é feito utilizando-se arquivos separados para cada seção do documento. Abaixo, é apresentada uma sugestão de organização que pode ser utilizada. Trata-se apenas de uma sugestão, sendo possível modificá-la para melhor adequação ao seu trabalho.

As únicas restrições para o correto funcionamento do modelo são:

* **Os arquivos do modelo (unisc.cls e outros) devem ficar na raiz do projeto** (pasta principal)
* **O arquivo .tex principal do trabalho também deve ficar na raiz do projeto** (outros arquivos .tex incluídos podem ficar em subdiretórios)

## Organização geral

Recomenda-se que seja utilizado um diretório separado para cada trabalho desenvolvido. Por exemplo, para a escrita da proposta, do TCC I e do TCC II, utilizando o mesmo projeto, pode ser criado um diretório para cada um deles, como mostrado na figura. O arquivo **.tex** principal para cada trabalho deve ter o mesmo nome da pasta, para facilitar a identificação.

![Organização no nível principal](https://cloud.githubusercontent.com/assets/1799015/16715530/09246012-46b9-11e6-8cb3-0e1a0b5f76ed.png)

É interessante também ter um diretório para todas as imagens utilizadas. Como uma mesma imagem pode utilizada em mais de um dos trabalhos (e.g. no TCC I e no TCC II), é conveniente ter essas imagens fora das pastas específicas de cada trabalho, utilizando um diretório na raiz do projeto, por exemplo, **images**. Para facilitar ainda mais, o caminho para esse diretório pode ser especificado no preâmbulo do arquivo **.tex** principal, utilizando o comando

```tex
\graphicspath{ {images/} }
```

Assim, ao incluir uma imagem em qualquer arquivo do trabalho, pode ser utilizado simplesmente o nome do arquivo dentro dessa pasta, sem a necessidade de especificar um caminho relativo fixo.

Da mesma forma, as referências em geral são utilizadas em mais de um dos trabalhos. Assim, é interessante ter todas elas centralizadas em um único arquivo na raiz do projeto, por exemplo, **referencias.bib**.