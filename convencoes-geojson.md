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

O uso do JSONb de qualquer forma favorece a ingestão "as is", do dado bruto primeiro, com realização das conversões gemétricas num passo mais posterior. Isso garante ingestão no esquema geojson_ingest, com tabelas de metadados (mesma que a de terminologia `tstore`) e de dados.


