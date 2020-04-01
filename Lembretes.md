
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