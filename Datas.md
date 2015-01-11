O "Datas" foi criado devido a uma necessidade de um job. A classe criada no projeto está sendo distribuída para ser usada em outros projetos que necessite manipular datas.

## Instanciando

`$data = new Data();`

O construtor aceita uma data nos formatos '9999-99-99' ou '99/99/9999'. Se nenhum parâmetro for passado ou for passado um valor inválido, será carregado a data do sistema.

`$data = new Data("2015-01-11");`
 ou
`$data = new Data("11/01/2015");`