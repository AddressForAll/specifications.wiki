Primeiro passo é conferir o que chegou:

```sql
select fid, fname, jsonb_agg_keys(j)
from jsonb_read_files('teste_%json') t;
```
 fid |          fname           |      jsonb_agg_keys
-----|--------------------------|--------------------------
   1 | teste_eixoviario.geojson | {crs,name,type,features}

em seguida, se o PostGIS estiver com frescurar, restringir ingestão a GeoJSON padrão, ou seja, com `crs` "WGS 1984" (`EPSG:4326`). A ingestão por fim pode ser por construção (nova tabela) ou ingestão em tabela especializada. Exemplo:

```sql
 create table lixo_ruas as 
   select   fid, crs, gname, fname, fmeta, (j2 - 'geometry') AS gmeta, 
            ST_GeomFromGeoJSON(j2->'geometry') as geom 
   FROM (
     SELECT fid,  fname, fmeta, j->'crs' AS crs, j->>'name' AS gname,
            jsonb_array_elements(j->'features') AS j2
     FROM jsonb_read_files('teste_eixoviario.geojson') t1
  ) t2
 ;
```

## Esquema de ingestão AsIs JSONb sugerido

Nas bases `ingest1`  e `ingest2`, que podem ser *dropadas* e reinicializadas sempre que desejado, é importante que seja gestão "as is", tal como nos foram oferecidos os dados originais em GeoJSON. Entre as inicializações os seguinte esquema:

```sql
-- CREATE SCHEMA ingest;

CREATE TABLE ingest.dataorigin (
 id serial NOT NULL PRIMARY KEY,
 name text NOT NULL,   -- filename or analogous
 meta JSONb NOT NULL,  -- metadata about file, request, etc.
 ingest_size int,      -- bytes
 ingest_objRoot text,  -- list of main object keys in
 ingest_date date NOT NULL DEFAULT now(),
 creation_date date,   -- creation of data origin 
 ingest_keys text[],  -- jsonb_agg_keys(j) 
 UNIQUE(name)
);

CREATE TABLE ranger.item (
 -- guid uuid NOT NULL PRIMARY KEY, -- MD5 preparado como "Globally Unique Identifier" 
 gid serial NOT NULL primarykey, -- geometry id
 dataorigin_id int NOT NULL REFERENCES ingest.dataorigin(id),
 source_control_id int, -- futura referência ao id da empresa ou fornecedor
 -- name    text NOT NULL, -- from meta
 meta    JSONb NOT NULL,  -- all keys, etc.
);
```
O uso do JSONb de qualquer forma favorece a ingestão "as is", do dado bruto primeiro, com realização das conversões gemétricas num passo mais posterior. Isso garante ingestão no esquema geojson_ingest, com tabelas de metadados (mesma que a de terminologia `tstore`) e de dados.

```sql
WITH 
INSERT INTO ingest.dataorigin 

