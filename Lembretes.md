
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
SELECT w, metaphone(w,4) mtph, count(*) n 
from (
  SELECT   regexp_split_to_table(name,'\s+') w 
  FROM (
    SELECT distinct lower(tags->'name') AS name 
    FROM planet_osm_roads where tags?'highway'
	limit 10000
  ) t1
) t2
GROUP BY 1,2
ORDER BY 3 DESC, 1;
```

w | metaphone |  n
--|------|------
rua | R | 4246
avenida                 | AFNT | 2940
 de                      | T    | 1391
 rodovia                 | RTF  |  648
 da                      | T    |  573
 josé                    | JS   |  544
 estrada                 | ESTR |  517
 joão                    | J    |  382
 do                      | T    |  367
 doutor                  | TTR  |  344
 antônio                 | ANTN |  329
 praça                   | PR   |  267
 silva                   | SLF  |  232
 dos                     | TS   |  221
 francisco               | FRNS |  215
 acesso                  | ASS  |  189
 viaduto                 | FTT  |  171
 ponte                   | PNT  |  170
 coronel                 | KRNL |  162
 manoel                  | MNL  |  156
 pedro                   | PTR  |  156
oliveira                | OLFR |  136
\- |  |  135
joaquim                 | JKM  |  126
 santos                  | SNTS |  124
 pereira                 | PRR  |  123
 prefeito                | PRFT |  122
 alves                   | ALFS |  111
 carlos                  | KRLS |  111
 ferreira                | FRR  |  102
 souza                   | SS   |  102
 luiz                    | LS   |  101
 padre                   | PTR  |   99
 costa                   | KST  |   98
 professor               | PRFS |   98
 ribeiro                 | RBR  |   98
 rio                     | R    |   98
