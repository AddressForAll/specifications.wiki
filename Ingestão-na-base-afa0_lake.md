A metodologia AddressForAll **é caixa-preta e independente**, usuários possuem acesso apenas às APIs e metodologias abertas de ingestão. Estas últimas são baseadas nas diretivas do projeto [OSM-Stable Brasil](https://github.com/OSMBrasil/stable), que adota as seguintes convenções:

* Ecossistema PostgreSQL/PostGIS/PostgREST. PS: [shp2pgsql](https://postgis.net/docs/using_postgis_dbmanagement.html#shp2pgsql_usage) faz parte do PostGIS.
* Metodologias e padrões básicos do OSM e do projeto OSM-Stable.
* Ferramentas externas de gestão e preservação de **dados abertos**, https://FrictionLessData.io/software/

PS: os nomes de base de dados AddressForAll seguem padrão similar (numeração 0, 1, 2) aos [nomes de base no OSM-Stable](http://addressforall.org/osms/Conventions/#nomes-de-banco-de-dados). A base `afa0_lake`  é o [_Data Lake_](https://en.wikipedia.org/wiki/Data_lake) da  tecnologia AddressForAll.

------

## Requisitos do processo de ingestão
1. alta confiabilidade (sem adulteração ou perda de dados);
2. baixo consumo de [_staging area_](https://en.wikipedia.org/wiki/Staging_(data)), memória RAM e CPU do servidor;
3. alta interoperabilidade (no caso compatibilidade com padrões SQL e PostgreSQL);
4. preservação de metadados (padrão ou adaptação de FrictionLessData);
5. \[caso filtragem permitida\] disponibilidade de [operações ETL](https://en.wikipedia.org/wiki/Extract,_transform,_load) e/ou SQL (`FOREIGN TABLE`) típicas, para gerar tabela SQL final.

O requisito 2 de baixo consumo requer tipicamente que as ferramentas todas trabalhem com  [_standard streams_](https://en.wikipedia.org/wiki/Standard_streams), propiciando o uso de [_algorítmos online_ clássicos](https://en.wikipedia.org/wiki/Online_algorithm) para o trabalho em [pipe](https://en.wikipedia.org/wiki/Pipeline_(Unix)), ou o uso de [_algorítmos streaming_](https://en.wikipedia.org/wiki/Streaming_algorithm) mais sofisticados, trabalhando em [partições isoladas](https://en.wikipedia.org/wiki/Partition_(database)).

O requisito 4 vem do uso do padrão JSON datapackage do FrictionLessData, armazenado na base SQL como JSONb na tabela de metadados do SQL-schema (_ingest_, _testing_ ou _stable_) correspondente.

Algumas opções de ferramentas recomendadas para o processo ETL com arquivos CSV: [tableschema-py](https://github.com/frictionlessdata/tableschema-py), [gawk-csv](http://gawkextlib.sourceforge.net/csv/gawk-csv.html#CSV-Extension-Tutorial) (ou [miller](http://johnkerl.org/miller/doc/)). Apesar de válidas, ferramentas complexas como o [Pandas](https://en.wikipedia.org/wiki/Pandas_(software)) exigem conhecimento mais profundo e tentam fazer o papel do PostgreSQL, que sempre será o mais eficiente. Ferramentas baseadas em Apache Spark seriam exagero, superdimensionadas para a maior parte dos casos de uso.

## Exemplo de dados oficiais
As prefeituras da maior parte das capitais e grandes cidades brasileiras já oferecem dados abertos com componente espacial. A exemplo da Prefeitura de Belo Horizonte (MG), alguns dados encontram-se em CSV, alguns em Shape file, outros em [XML tipo WFS](https://en.wikipedia.org/wiki/Web_Feature_Service). São padrões interoperáveis e cumprem com requisitos mínimos de qualidade (ex. precisão dos pontos) e interoperabilidade (ex. CSV codificado em UTF8). Exemplos ilustrativos obtidos [da aba de *downloads* deste site](http://bhmap.pbh.gov.br/v2/mapa/idebhgeo):

* Ruas e demais vias fornecidas como  *Shape file*.
* Arquivo `ENDERECOS.CSV` indicado na lista como "endereçamentos".
* [XML WFS dos polígonos de bairro](http://bhmap.pbh.gov.br/v2/api/wfs?SERVICE=WFS&VERSION=1.0.0&REQUEST=GetFeature&TYPENAME=ide_bhgeo:BAIRRO&SRSNAME=EPSG:31983).

O último é o único que tem a dica de [SRID](https://postgis.net/docs/ST_SRID.html) para as demaias geometrias, SRID=[EPSG:31983](https://epsg.io/31983). Como não há 100% de garantia de correspondência, confirma-se por `SELECT * from SPATIAL_REF_SYS where srid=31983`.

## Ingestão de CSV oficial

Arquivos CSV grandes são melhor manipulados em formato comprimido, podendo ser solicitados desde a origem, por exemplo `ENDERECO.csv.zip`, mas de preferência `.gz`.

Estando em formato não-comprimido ou em `.csv.gz`, pode-se  conferir previamente o tamanho para depois (**controle de qualidade**) confirmar se "bateu",  `gunzip -c ENDERECO.csv.gz | wc -l`. <br/>No exemplo ilustrado resultou em 735894 linhas de arquivo (descontando a linha de cabeçalho são 735893 linhas de tabela).

### Detecção da estrutura e estratégia de ingestão
O software recomendado [_tableschema_](https://github.com/frictionlessdata/tableschema-py) gera também um *client* para terminal, e no UBUNTU resulta no comando `tableschema infer`, que faz a detecção do formato do CSV, quando este não for previamente conhecido.

O _tableschema infer_ gera um objeto JSON que pode ser agregado num template de script Javascript, resultando em algo como:
```js
var j= {'fields': [
  {'type': 'string', 'name': 'FID', 'format': 'default'}, 
  {'type': 'integer', 'name': 'IDEND', 'format': 'default'}, 
   ...
  {'type': 'string', 'name': 'NORTE', 'format': 'default'}
 ],
 'missingValues': ['']
};
var sql_strut = [];
var tname = "endereco_bh";
var fname = `/tmp/pg_io/${tname}.csv`;
j.fields.forEach(e => sql_strut.push(
  ' "'+e.name+'" '+(e.type=='string'? 'text': (e.type=='integer'? 'bigint': e.type))
));
sql_strut = sql_strut.join(",\n");
```
Conforme veremos abaixo, todo o tratamento do arquivo nas operações ETL requerem decisão prévia da estratégia: ingestao "as is" ou ingestão filtrada. Portanto saída `sql_strut` será utilizada como tabela conforme a estartégia adotada:

```js
if (estrategy=='as_is')
  console.log(`\nCREATE TABLE asis_${tname} (\n${sql_strut}\n);`);
else {
  console.log(`\nCREATE FOREIGN TABLE ingest.${tname} (\n${sql_strut}\n) SERVER csv_files OPTIONS (`);
  console.log(`  filename '${fname}', format 'csv', header 'true'\n);`);
}
```

O arquivo gerado é que determina o formato da tabela de ingestão. Ele pode ser gerado por `node` e gravado digamos como `/tmp/pg_io/endereco_bh.sql`.

### Ingestão As-Is
Do inglês _as is_ é "tal como ele é", ou seja, não fazemos nenhuma adaptação ou filtragem sobre o arquivo original. Esta estratégia, apesar de ligeiramente mais segura e mais simples no planejamento, precisa ser justificada:

> Raramente será necessária a cópia integral do arquivo... Mesmo o IBGE gera redudância em seus arquivos, e precisamos eliminar a redundância para consumir menos espaço em disco e **não poluir a análise** (consome mais horas do recurso humano mais caro).

No pior caso o arquivo é muito grande para ser mantido "em aberto" na _staging area_ e,
devido ao requisio 2 acima, como o formato `.zip` não permite _streaming_, depois do FTP ou já no descktop do operador, convém converter para `.gz` (gzip).

```sh
cd /tmp/pg_io
psql "postgres://postgres@localhost/afa0_lake"  < endereco_bh.sql # gera a tabela
unzip ENDERECO.csv.zip
gzip ENDERECO.csv # produz ENDERECO.csv.gz
psql "postgres://postgres@localhost/afa0_lake" -c "\
  COPY asis_endereco_bh \
  FROM PROGRAM 'gunzip -c /tmp/pg_io/ENDERECO.csv.gz' \
  HEADER CSV DELIMITER ',' \
"
# caso online, preferir `PROGRAM 'wget -q -O - "$@" "https://etc.etc/etc/ENDERECO.csv"'
# SE nenhum erro, rm ENDERECO.csv.zip; SENAO nano endereco_bh.sql
```

No exemplo ilustrado houve erro com o campo `IDEND` que não é inteiro mas hexadecimal, portanto foi editado para `text`. 

### Ingestão filtrada
Mesmo arquivos CSV grandes ainda cabem com  folga no disco do servidor, de modo que podemos descomprimir o arquivo e aproveitar o fato de que a tabela final ocupará menos espaço que o CSV original. Na prática pode-se conferir com o comando `df -h`  se o CSV não acrescenou mais do que 1% a 5%, e se pelo "Use%" não passou dos 80%.

NOTA. Para arquivos *gigantes*, precisamos recorrer (muito raramente) ao comando `gawk-csv` para filtar em pipe com o `gzip`. Até 2020 o PostreSQL [**não** oferecia execussão em pipe para `FOREIGN TABLE`](https://stackoverflow.com/a/51803481/287948): deve-se editar o CREATE TABLE do COPY e gerar com mesmo métodologia que "Ingestão As-Is" descrita na seção anterior.

No exemplo ilustrado o arquivo `endereco_bh.sql`  gerado para esta estratégia iniciaria pela cláusula SQL `CREATE FOREIGN TABLE ingest.endereco_bh`. É preciso então acrescentar no final do mesmo arquivo SQL a cláusula de `CREATE MATERIALIZED VIEW`, **com todas as transformações desejadas**  e então executar e esperar:

```sh
psql "postgres://postgres@localhost/afa0_lake"  < endereco_bh.sql
```
O arquivo SQL completo do exemplo ilustrado foi:
```sql
-- Para a primeira vez:
--   CREATE SCHEMA ingest;
--   CREATE EXTENSION file_fdw;
--   CREATE SERVER files FOREIGN DATA WRAPPER file_fdw;
-- após eventual edição usar:
--  DROP FOREIGN TABLE ingest.endereco_bh;

CREATE FOREIGN TABLE ingest.endereco_bh (
 "FID" text,
 "IDEND" text, -- hexadecimal
 "ID_EDC" bigint,
 "STATUS" text,
 "IND_ATIVO" text,
 "ID_LOGRADOURO" bigint,
 "SIGLA_TIPO_LOGRADOURO" text,
 "NOME_LOGRADOURO" text,
 "NUMERO_IMOVEL" bigint,
 "LETRA_IMOVEL" text,
 "ID_BAIRRO_POPULAR" bigint,
 "NUM_BAIRRO_POPULAR" bigint,
 "NOME_BAIRRO_POPULAR" text,
 "ID_BAIRRO_CARTORIAL" bigint,
 "NUM_BAIRRO_CARTORIAL" bigint,
 "TIPO_BAIRRO_CARTORIAL" text,
 "NOME_BAIRRO_CARTORIAL" text,
 "ID_REGIONAL" bigint,
 "NOME_REGIONAL" text,
 "CEP" bigint,
 "GEOMETRIA" text,
 "LESTE" text,
 "NORTE" text
) SERVER  files OPTIONS (
  filename '/tmp/pg_io/ENDERECO.csv', format 'csv', header 'true'
);
-- após eventual edição usar:
--  DROP MATERIALIZED VIEW mvw_endereco_bh;
CREATE MATERIALIZED VIEW mvw_endereco_bh AS 
  SELECT "ID_LOGRADOURO"::int AS street_id,   "SIGLA_TIPO_LOGRADOURO" AS street_prefix, 
         "NOME_LOGRADOURO" AS street_name,    "NUMERO_IMOVEL"::integer AS house_number,
         "NOME_BAIRRO_POPULAR" AS bairro,     "CEP" AS cep,
	 ST_GeomFromText("GEOMETRIA",31983) AS geom_pt -- ou usar ST_transform(geom_pt,4326)
  FROM ingest.endereco_bh
; -- expected 735894 rows, as `wc -l file`

CREATE VIEW vw01counts_endereco_bh AS
  SELECT street_prefix, count(*) n, count(cep) n_cep, count(house_number) n_house_number  
  FROM mvw_endereco_bh 
  group by 1 
  order by 2 desc
;
CREATE or replace FUNCTION endereco_bh_CntGeohash(p_digits integer DEFAULT 4)
RETURNS TABLE ( 
  ghs_prefix text, n int, n_cep int, n_dstCep int, 
  n_dst_street int, n_cep_prc text, n_dstCep_prc text, n_dst_street_prc text
) AS $f$
  SELECT ghs_prefix, n::int,n_cep::int, n_dist_cep::int, n_dist_street::int,
         (100.0*n_cep/n)::NUMERIC(5,1)::text ||'%'      AS n_cep_perc,
         (100.0*n_dist_cep/ntotdist_cep)::NUMERIC(5,2)::text ||'%' AS n_distcep_perc,
         (100.0*n_dist_street/ntotdist_strt)::NUMERIC(5,2)::text ||'%' AS n_dist_street_perc
  FROM (
    SELECT st_geohash(ST_Transform(geom_pt,4326),5) ghs_prefix,
	       ntotdist_cep, ntotdist_strt,
           count(*) n, 
           count(cep) n_cep,
           count(DISTINCT cep) n_dist_cep,
		   count(DISTINCT street_id) n_dist_street
    FROM mvw_endereco_bh, (
	   SELECT count(DISTINCT cep) AS ntotdist_cep,
	          count(DISTINCT street_id) AS ntotdist_strt
	   FROM mvw_endereco_bh
	) t0
    group by 1,2,3
    order by 2 desc
  ) t1
  $f$ LANGUAGE SQL IMMUTABLE
;
```
Nota: o SRID pode vir como parâmetro já no comando `shp2pgsql`. Em caso de dúvida sobre o SRID, pode-se carregar o shape e a tabela `mvw_endereco_bh` sem  SRID, para fazer avaliação com dado bruto, e depois aplicar algo como `SELECT UpdateGeometrySRID('logradouroline','geom',31983)`.
 
Resultado de `vw01counts_endereco_bh`, baseado em arquivo `ENDERECO.csv` original de 2020-03-16:

street_prefix |   n    | n_cep  | n_house_number
--------------|--------|--------|----------------
RUA           | 642169 | 638148 |         642169
 AVE           |  49640 |  49120 |          49640
 BEC           |  33489 |  26263 |          33489
 PCA           |   2808 |   2571 |           2808
 ROD           |   2056 |   2056 |           2056
 TRV           |   2020 |   1293 |           2020
 ALA           |   1977 |   1977 |           1977
 VDP           |    814 |    110 |            814
 EST           |    714 |    701 |            714
 VIA           |     82 |     82 |             82
 RDP           |     49 |     47 |             49
 TRE           |     30 |      1 |             30
 LRG           |     25 |      8 |             25
 VDT           |     14 |      3 |             14
 TRI           |      4 |      0 |              4
 ELP           |      2 |      0 |              2
 ACS           |      1 |      0 |              1

O `endereco_bh_CntGeohash(digitos)` é baseado nas quadrículas de Geohash, com 4 depois com 5 dígitos:

ghs_pref4 |   n    | n_cep  | n_dstCep | n_dst_strt | n_Cep_prc | n_dstCep_prc | n_dst_strt_prc
-----------|--------|--------|----------|---------------|------------|----------------|--------------------
7h2w       | 328260 | 322644 |       6794 |          6776 | 98.3%      | 46.18%         | 46.21%
 7h2x       | 129362 | 127632 |       2515 |          2545 | 98.7%      | 17.09%         | 17.36%
 7h2y       | 171415 | 169021 |       3557 |          3195 | 98.6%      | 24.18%         | 21.79%
 7h2z       | 106857 | 103083 |       2217 |          2470 | 96.5%      | 15.07%         | 16.85%

ghs_pref5 |   n    | n_cep  | n_dstCep | n_dst_strt | n_Cep_prc | n_dstCep_prc | n_dst_strt_prc
----------|--------|--------|------------|---------------|------------|----------------|--------------------
7h2wj     |  9088&nbsp;&nbsp; |  8948&nbsp;&nbsp; |        256 |        259 | 98.5%      | 1.74%     | 1.77%
 7h2wm    | 18245             | 18132             |        342 |        355 | 99.4%      | 2.32%      | 2.42%
 7h2wn    | 28851&nbsp; | 28490&nbsp; |        691 |       738 | 98.7%      | 4.70%      | 5.03%
 7h2wp      |  2758 |  2459 |         65 |            84 | 89.2%      | 0.44%          | 0.57%
 7h2wq      | 45336 | 44562 |        868 |           920 | 98.3%      | 5.90%          | 6.27%
 7h2wr      | 30756 | 30277 |        853 |           840 | 98.4%      | 5.80%          | 5.73%
 7h2ww      | 45484 | 44324 |        987 |          1065 | 97.4%      | 6.71%          | 7.26%
 7h2wx      | 60949 | 60010 |       1428 |          1211 | 98.5%      | 9.71%          | 8.26%
 7h2wy      | 41215 | 41091 |        807 |           752 | 99.7%      | 5.49%          | 5.13%
 7h2wz      | 45578 | 44351 |       1026 |          1017 | 97.3%      | 6.97%          | 6.94%
 7h2xn      | 18779 | 18357 |        458 |           473 | 97.8%      | 3.11%          | 3.23%
 7h2xp      | 49506 | 48815 |       1020 |           998 | 98.6%      | 6.93%          | 6.81%
 7h2xq      | 15084 | 14851 |        299 |           307 | 98.5%      | 2.03%          | 2.09%
 7h2xr      | 45993 | 45609 |        909 |           919 | 99.2%      | 6.18%          | 6.27%
 7h2y2      | 10100 |  9564 |        339 |           373 | 94.7%      | 2.30%          | 2.54%
 7h2y8      | 62380 | 61400 |       1594 |          1263 | 98.4%      | 10.83%         | 8.61%
 7h2y9      | 16502 | 16266 |        373 |           398 | 98.6%      | 2.54%          | 2.71%
 7h2yb      | 64014 | 63637 |       1163 |          1053 | 99.4%      | 7.91%          | 7.18%
 7h2yc      | 18419 | 18154 |        328 |           322 | 98.6%      | 2.23%          | 2.20%
 7h2z0      | 63156 | 62488 |       1354 |          1392 | 98.9%      | 9.20%          | 9.49%
 7h2z1      | 29170 | 28595 |        658 |           710 | 98.0%      | 4.47%          | 4.84%
 7h2z2      | 13564 | 11061 |        254 |           412 | 81.5%      | 1.73%          | 2.81%
 7h2z3      |   967 |   939 |         39 |            41 | 97.1%      | 0.27%          | 0.28%

## Ingestão das geometrias de via
O conjunto de "arquivos shape" pode ser  carregado com `shp2pgsql`:

```sh
cd /tmp/sandbox
unzip LOGRADOURO.zip
# conferir com ls *.shp  
shp2pgsql LOGRADOUROLine.shp  |  psql "postgres://postgres@localhost/osms0_lake"`.
```

São aproximadamente 15,5 mil logradouros distintos. 
Comparando o número de identificadores (IDs) de via citados nos endereços, com o número total de IDs de via na tabela das suas geometrias:
```sql
SELECT count(gid) n_segmentos, count(distinct id_lograd) ndst, max(id_lograd) mx FROM logradouroline;
--  n_segmentos | ndst  |     mx
--        15598 | 15598 | 313488
SELECT count(*) n, count(distinct street_id) ndst, max(street_id) mx FROM mvw_endereco_bh;
-- n=735894  | ndst=14663   |   mx=313559
```
Do que concluímos que os identificadores parecem compatíveis e podemos fazer o _join_:

```sql
CREATE VIEW vw01_endereco_bh_via AS 
   SELECT m.*, g.compriment, g.geom
   FROM logradouroline g INNER JOIN mvw_endereco_bh m 
   ON g.id_lograd::int = m.street_id::int
;
-- Relatórios manuais:
SELECT COUNT(*) n FROM vw01_endereco_bh_via ; -- 694474 = 94.4% de 735894.

SELECT round( AVG(n) ) n_med,
       round( stddev_pop(n) ) n_dev,
       percentile_disc(0.5) within group (order by n) AS n_mediana,
       MAX(n) n_max, MIN(n) n_min
FROM (
  SELECT street_id, COUNT(*) n 
  FROM vw01_endereco_bh_via 
  GROUP BY 1
) t; -- n_med=50±66  | n_mediana=30  | n_max=1338  | n_min=1
--  WHERE n<=30; WHERE n>30;

SELECT round( AVG(cmpt) ) cmpt_med, 
   round( stddev_pop(cmpt) ) cmpt_dev, 
   percentile_disc(0.9) within group (order by round(cmpt)) AS cmpt_maiores,
   sum(n) n_segmentos,
   count(*) n_cmpt
FROM (
  SELECT id_lograd, SUM(compriment) cmpt, count(*) n
  FROM logradouroline -- WHERE compriment<=650; WHERE n>650
  GROUP BY 1
) t;
-- cmpt_med | cmpt_dev | cmpt_maiores | n_segmentos | n_cmpt
--      294 |      417 |          650 |       15598 |  15598
--      201 |      155 |          445 |       14038 |  14038
--     1138 |      853 |         1726 |        1560 |   1560
```
Endereços e vias estão bem casados, ~95% dos endereços referenciam geometrias de via presentes na tabela `logradouroline`. A mediana indica que 50% das vias tem 30&nbsp;endereços ou mais. O desvio padrão é alto, acima da média (50), tendo uma das vias ~1340&nbsp;endereços.

Entre as vias com número de endereços _acima da mediana_, a média é de 87±77&nbsp;endereços/via; _abaixo da mediana_ a média é de 14±9&nbsp;endereços/via. Arredondando podemos supor que as vias mais longas possuem ~90 endereços/via e as mais curtas ~15&nbsp;endereços/via.

Sobre a geomertia das vias. A equivalência entre `n_segmentos` e `n_cmpt` indica que foram modeladas como segmentos únicos. Entre os 90% das vias com comprimento menor, a média é de  ~200±160&nbsp;metros (201±155); entre as 10% maiores, a média é de ~1200±900&nbsp;metros (1138±853). 

Imaginando que fosse válida a média de endereços/via para vias curtas e longas respectivamente, teríamos a estimativa de 1200/90=13,3&nbsp;metros entre pontos nas vias maiores e 200/15=13,3&nbsp;metros nas vias menores. Ou seja, são consistentes e nos permitem supor um tamanho de "frente de lote" médio de 13&nbsp;metros, o que é razoável para espaços urbanos.

