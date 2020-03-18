A metodologia AddressForAll **é caixa-preta e independente**, usuários possuem acesso apenas às APIs e metodologias abertas de ingestão. Estas últimas são baseadas nas diretivas do projeto [OSM-Stable Brasil](https://github.com/OSMBrasil/stable), que adota as seguintes convenções:

* Ecossistema PostgreSQL/PostGIS/PostgREST
* **Dados espaciais abertos** e padrões OSM e OSM-Stable.
* Ferramentas externas de gestão e preservação de **dados abertos**, https://FrictionLessData.io/software/

## Requisitos do processo de ingestão
1. alta confiabilidade (sem adulteração ou perda de dados);
2. baixo consumo de [_staging area_](https://en.wikipedia.org/wiki/Staging_(data)), memória RAM e CPU;
3. alta interoperabilidade (no caso compatibilidade com padrões SQL e PostgreSQL);
4. preservação de metadados;
5. disponibilidade de [operações ETL](https://en.wikipedia.org/wiki/Extract,_transform,_load) e/ou SQL típicas para gerar tabela SQL final.

O requisito 2 de baixo consumo requer tipicamente que as ferramentas todas trabalhem com  [_standard streams_](https://en.wikipedia.org/wiki/Standard_streams), propiciando o uso de [_algorítmos online_ clássicos](https://en.wikipedia.org/wiki/Online_algorithm) para o trabalho em [pipe](https://en.wikipedia.org/wiki/Pipeline_(Unix)), ou o uso de [_algorítmos streaming_](https://en.wikipedia.org/wiki/Streaming_algorithm) mais sofisticados, trabalhando em [partições isoladas](https://en.wikipedia.org/wiki/Partition_(database)).

O requisito 4 vem do uso do padrão JSON datapackage do FrictionLessData, armazenado no SQL.

## Exemplo de dados oficiais
As prefeituras da maior parte das capitais e grandes cidades brasileiras já oferecem dados abertos com componente espacial. A exemplo da Prefeitura de Belo Horizonte (MG), alguns dados encontram-se em CSV, alguns em Shape file, outros em [XML tipo WFS](https://en.wikipedia.org/wiki/Web_Feature_Service). São padrões interoperáveis e cumprem com requisitos mínimos de qualidade (ex. precisão dos pontos) e interoperabilidade (ex. CSV codificado em UTF8).

* Ruas e demais vias fornecidas shape file no download do site do mapa de BH.
* Arquivo `ENDERECOS.CSV` fornecido em separado.
* [XML WFS dos polígonos de bairro](http://bhmap.pbh.gov.br/v2/api/wfs?SERVICE=WFS&VERSION=1.0.0&REQUEST=GetFeature&TYPENAME=ide_bhgeo:BAIRRO&SRSNAME=EPSG:31983).

## Ingestão de CSV oficial

Arquivos CSV grandes são melhor manipulados em formato comprimido, podendo ser solicitados desde a origem, por exemplo `ENDERECOS.csv.zip`.

### Detecção do formato e estratégia de ingestão
O software recomendado [_tableschema_](https://github.com/frictionlessdata/tableschema-py) gera também um *client* para terminal, e no UBUNTU resulta no comando `tableschema infer`, que faz a detecção do formato do CSV, quando este não for previamente conhecido.

Conforme veremos abaixo, todo o tratamento do arquivo nas operações 

### Ingestão As-Is
Do inglês _as is_ é "tal como ele é", ou seja, não fazemos nenhuma adaptação ou filtragem sobre o arquivo original. Esta estratégia, apesar de ligeiramente segura e mais simples no planejamento, precisa ser justificada:

> Raramente será necessária a cópia integral do arquivo... Mesmo o IBGE gera redudância em seus arquivos, e precisamos eliminar a redundância para consumir menos espaço em disco e **não poluir a análise** (consome mais horas de recurso humano mais caro).

No pior caso o arquivo é muito grande para ser mantido "em aberto" na _staging area_ e,
devido ao requisio 2 acima, como o formato `.zip` não permite _streaming_, depois do FTP ou já no descktop do operador, convém converter para `.gz` (gzip).

```sh
cd /tmp/pg_io
unzip ENDERECO.csv.zip
gzip ENDERECO.csv # produz ENDERECO.csv.gz
```
Em formato `.gz` está pronto para ser ingerido _as-is_. 
