
## Subdomínios, portais e endpoints

Domínio puro (`AddressForAll.org`) e subdomínio `www.AddressForAll.org`: com HTTP ou HTTPS navegam no portal `AddressForAll.org`. Paths:

* _Path_ do país, por exemplo `AddressForAll.org/br` e seus sub-paths. <br/>Navegam para a apesentação dos dados do país (bem como apresentação e documentação dos seus _webservices_).

Subdomínio `git.AddressForAll.org`:

* Raiz redireciona para https://github.com/AddressForAll ou página explicando o projeto e seu lado *git*.
* Demais paths: HTTP ou HTTPS de `git.AddressForAll.org/{path}` redirecionam para `https://github.com/AddressForAll/{path}`

Subdomínio `docs.AddressForAll.org`: Portal da documentação técnica. Paths controlados:

* Raiz: hub para toda a documentação oficial do AddressForAll-Brasil ... Importante já ir separando e lembrando que é por país.
* `docs.addressforall.org/osms`. Já está sendo simulado em http://addressforall.org/osms/ . <br/>Nota. Reparar que o Projeto OSM-Stable (OSMS) está hospedado mas não é um projeto nosso. A página precisa ser diferenciada, com logo do OSM-BR.

Subdomínio `api.AddressForAll.org`: Endpoints para todas as APIs previstas. Vale a mesma separação de path baseado em `{pais}/{estado}/{cidade}` quando a API precisar filtrar jurisdições.


-----

## GeoJSON

Ver [issue2](https://github.com/AddressForAll/specifications/issues/2):

```sql
BEGIN;
-- select count(*) n, count(housenumber) filter (where housenumber>0) as n_valid
-- from brsp_saovicente_ingest20200320; -- n-n_valid=41779-41459=320

--- TESTE DE GEOJSON BOM:
SELECT file_put_contents('/tmp/amostra_bom.geojson',   jsonb_build_object(
    'type', 'FeatureCollection',
	'features', jsonb_agg(x) 
    )::text)
FROM (
  select ST_AsGeoJSON(ST_Transform(geom,4326),7)::jsonb
       || jsonb_build_object('properties', jsonb_build_object('housenumber', housenumber))
  from brsp_saovicente_ingest20200320
  where housenumber>0 -- for RUIN: housenumber<0 
  limit 1000  -- for RUIN: -1 
) t(x)
;
COMMIT; 
```

-------

## Nomes de rua
Foi proposto o uso do nomeLex, mesmo assim alguns nomes são muito longos, portanto convem fixar algumas convenções para permitir nomes de referência abreviados. Regras simples:

* abreviação de prefixos e sufixos tais como "rua", "junior", "coronel", "santa", etc.
* uso de iniciais do nome "São José dos Campos" pode ser "S.J.Campos"
* remoção de vogal não-inicial, "Campos" pode ser "Cmps".
* Avaliação por cidade quanto à regionalização no contexto da grade (ex. Norte/Sul), de modo a reduzir o risco de ambiguidade do nome de rua. 

Algoritmo do nome de rua abreviado.

Por exeplo "Campinas Rua José Alvez, 123" na zona norte de Campinas  será  "BR-SP-CAM-N:JSAL,123".
A vantagem é que a demanda por centralização é menor, é restrita ao controle de colisões e ao controle do número de regiões.

```sql
create extension  unaccent;
create extension  fuzzystrmatch;

CREATE or replace FUNCTION cutvogals(name text) RETURNS text AS $f$
WITH parts AS (
  SELECT substr(x,1,1) fst, substr(x,2) rst
  FROM (SELECT upper(unaccent(name))) t(x)
 ) 
  SELECT fst || regexp_replace(rst, '[AEIOU]', '','gm')
  FROM parts
$f$ language SQL IMMUTABLE;
-- SELECT cutvogals('Thoomaas');

SELECT w, cutvogals(w), metaphone(w,4) mtph, count(*) n 
from (
  SELECT   regexp_split_to_table(name,'\s+') w 
  FROM (
    SELECT distinct lower(tags->'name') AS name 
    FROM planet_osm_roads where tags?'highway'
  ) t1
) t2
GROUP BY 1,2,3
ORDER BY 4 DESC, 1;
```

w            |    cutvogals    | mtph |   n
-------------|-----------------|------|-------
rua                     | R               | R    | 14042
 avenida                 | AVND            | AFNT |  9862
 de                      | D               | T    |  4627
 rodovia                 | RDV             | RTF  |  2088
 josé                    | JS              | JS   |  1872
 da                      | D               | T    |  1854
 estrada                 | ESTRD           | ESTR |  1732
 joão                    | J               | J    |  1239
 do                      | D               | T    |  1224
 doutor                  | DTR             | TTR  |  1214
 antônio                 | ANTN            | ANTN |  1040
 praça                   | PRC             | PR   |   918
 silva                   | SLV             | SLF  |   737
 francisco               | FRNCSC          | FRNS |   705
 dos                     | DS              | TS   |   686
 acesso                  | ACSS            | ASS  |   606
 coronel                 | CRNL            | KRNL |   583
 ponte                   | PNT             | PNT  |   579
 viaduto                 | VDT             | FTT  |   539
 manoel                  | MNL             | MNL  |   523
 pedro                   | PDR             | PTR  |   516
 oliveira                | OLVR            | OLFR |   505
 pereira                 | PRR             | PRR  |   426
 luiz                    | LZ              | LS   |   393
 maria                   | MR              | MR   |   379
 alves                   | ALVS            | ALFS |   376
 carlos                  | CRLS            | KRLS |   369
 santos                  | SNTS            | SNTS |   369
 prefeito                | PRFT            | PRFT |   367
 joaquim                 | JQM             | JKM  |   366
 souza                   | SZ              | SS   |   362
 padre                   | PDR             | PTR  |   356
 ferreira                | FRRR            | FRR  |   353
 rio                     | R               | R    |   346
 costa                   | CST             | KST  |   331
 professor               | PRFSSR          | PRFS |   330
 rodrigues               | RDRGS           | RTRK |   310
