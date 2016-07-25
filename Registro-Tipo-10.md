### **Registro Tipo 10**

| Nº | Denominação do Campo                                               | Conteúdo                                                           | Tamanho | Posição Inicial | Posição Final | Formato |
|----|--------------------------------------------------------------------|--------------------------------------------------------------------|---------|-----------------|---------------|---------|
| 01 | Tipo                                                               | "10"                                                               | 02      | 1               | 2             | N       |
| 02 | CGC/MF                                                             | CGC/MF do estabelecimento informante                               | 14      | 3               | 16            | N       |
| 03 | Inscrição Estadual                                                 | Inscrição estadual do estabelecimento informante                   | 14      | 17              | 30            | X       |
| 04 | Nome do Contribuinte                                               | Nome comercial (razão social / denominação) do contribuinte        | 35      | 31              | 65            | X       |
| 05 | Município                                                          | Município onde está domiciliado o estabelecimento informante       | 30      | 66              | 95            | X       |
| 06 | Unidade da Federação                                               | Unidade da Federação referente ao Município                        | 2       | 96              | 97            | X       |
| 07 | Fax                                                                | Número do fax do estabelecimento informante                        | 10      | 98              | 107           | N       |
| 08 | Data Inicial                                                       | A data do início do período referente às informações prestadas     | 8       | 108             | 115           | N       |
| 09 | Data Final                                                         | A data do fim do período referente às informações prestadas        | 8       | 116             | 123           | N       |
| 10 | Código da identificação da estrutura do arquivo magnético entregue | Código da identificação da estrutura do arquivo magnético entregue | 1       | 124             | 124           | X       |
| 11 | Código da identificação da natureza das operações informadas       | Código da identificação da natureza das operações informadas       | 1       | 125             | 125           | X       |
| 12 | Código da finalidade do arquivo magnético                          | Código da finalidade utilizada no arquivo magnético                | 1       | 126             | 126           | X       |

> Observações e dúvidas mais frequentes
* Deve ser o primeiro registro do arquivo.
* Deve existir um único registro tipo 10.
* Mesmo sem ter havido movimento até o último dia do mês, deve ser informada a data do último dia do mês, caso as informações sejam mensais.
* O CNPJ e a Inscrição Estadual constantes dos registro tipos 10 (dados do estabelecimento) e 90 (total) deverão ser iguais e pertencentes ao estabelecimento declarante. Divergências entre esses campos acarretarão a rejeição do arquivo.
* O contribuinte deve entregar o arquivo digital atualizado de acordo com a versão mais recente do Convênio 57/95. O leiaute a ser utilizado é o em vigor no momento da remessa com todas as suas alterações vigentes, mesmo quando o arquivo digital a ser enviado referir-se a períodos anteriores a vigência do mesmo.
* Ao processar movimentos anteriores a 2003, deve-se habilitar o sistema de processamento a colocar um dígito zero (0) à esquerda do CFOP (antigo) de três dígitos; informar no “campo 10 do Registro 10” o código 3.
* No caso de “Retificação corretiva de arquivo: substituição de informação relativa a documento já informado” prevista nas versões anteriores do Convênio 57/95 deve ser enviado novo arquivo completo, utilizando a “Retificação total de arquivo” (código 2).
* Os arquivos devem ser mensais e conterem informações referentes a somente um mês.