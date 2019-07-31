All files can be generated, starting from the original `geojson/limits_IT_municipalities.geojson`, 
or another similar in format, produced by you.

Aggregate layers are generated from this file, by *dissolving* the areas having a common provincial or regional code.

As a *prerequisite*, install the [mapshaper client](https://github.com/mbloch/mapshaper)

The `limits_IT_municipalities.geojson` file is a geojson file (one layer), produced out of the [OPDM](https://service.opdm.openpolis.io) database, so that the following metadata are exported, along with the
geographic coordinates:
- `name` - the name of the municipality
- `com_catasto_code` - the cadraste code (H501)
- `com_istat_code` - the ISTAT code, as text (zero-padded)
- `com_istat_code_num` - the ISTAT code, as integer
- `op_id` - the openpolis ID (for integration with legacy OP data)
- `opdm_id` - the opdm ID (for integration with OPDM data)
- `minint_elettorale` - interior minister ID
- `prov_name` - parent province name
- `prov_istat_code` - parent province ISTAT code, as text (zero-padded)
- `prov_istat_code_num` - parent province ISTAT code, as integer
- `prov_acr` - parent province acronym (ex: RM)
- `reg_name` - parent region full name
- `reg_istat_code` - parent region ISTAT code, as text (zero padded)
- `reg_istat_code_num` - parent region ISTAT code, as number

## Topojson
This section describes how to generate the `topojson` files.

### Complete municipalities list in simplified topojson
The following command will transform the original file into `topojson`, 
with a **simplification** of 5%, and retaining all the meta information.

| origin                            | destination                        |
| --------------------------------- | ----------------------------------:|
| limits_IT_municipalities.geojson  | limits_it_municipalities.topo.json |

```
mapshaper\
    -i geojson/limits_IT_municipalities.geojson -clean encoding=utf8 \
    -simplify 5% weighted \
    -o topojson/limits_it_municipalities.topo.json bbox format=topojson
```
Increase the percentage to increase limits *precision* (and size, accordingly).


### National layers
This will generate a single file containing three layers (comuni, province, regioni), 
plus two layers with provinces and regions.

Each layer (and file) will have the useful metadata.

| origin                             | destination                    |
| ---------------------------------- | ------------------------------:|
| limits_IT_municipalities.topo.json | limits_IT_all.topo.json        |
| limits_IT_municipalities.topo.json | limits_IT_provinces.topo.json  |
| limits_IT_municipalities.topo.json | limits_IT_regions.topo.json    |

```
mapshaper \
    -i topojson/limits_IT_municipalities.topo.json -clean encoding=utf8 \
    -rename-layers municipalities \
    -dissolve prov_istat_code + \
      copy-fields=prov_name,prov_istat_code_num,prov_acr,reg_name,reg_istat_code,reg_istat_code_num name=provinces \
    -target 1 \
    -dissolve reg_istat_code + \
      copy-fields=reg_name,reg_istat_code_num name=regions \
    -target 1  \
    -o topojson/limits_IT_all.topo.json bbox format=topojson target=regions,provinces,municipalities \
    -o topojson/limits_IT_regions.topo.json bbox format=topojson target=regions \
    -o topojson/limits_IT_provinces.topo.json bbox format=topojson target=provinces 
```

The metadata in each layer/file:
- municipalities (all fields of the original `limits_IT_municipalities.geojson`)
- province (`prov_name`, `prov_istat_code`, `prov_istat_code_num`, `prov_acr`, 
  `reg_name`, `reg_istat_code`, `reg_istat_code_num`)
- regioni (`reg_name`, `reg_istat_code_num`, `reg_code`)

### 20 regional limits

| origin                             | destination                              |
| ---------------------------------- | ----------------------------------------:|
| limits_IT_municipalities.topo.json | limits_R_{code}_all.topo.json            |
| limits_IT_municipalities.topo.json | limits_R_{code}_provinces.topo.json      |
| limits_IT_municipalities.topo.json | limits_R_{code}_municipalities.topo.json |

```
for REG in `seq 1 20`
do
mapshaper\
    -i topojson/limits_IT_municipalities.topo.json \
    -filter reg_istat_code_num==$REG \
    -dissolve prov_istat_code + \
      copy-fields=prov_name,prov_istat_code_num,prov_acr,reg_name,reg_istat_code,reg_istat_code_num name=provinces \
    -rename-layers municipalities,provinces target=1,2 \
    -o topojson/limits_R_${REG}_all.topo.json bbox format=topojson target=provinces,municipalities \
    -o topojson/limits_R_${REG}_provinces.topo.json bbox format=topojson target=provinces \
    -o topojson/limits_R_${REG}_municipalities.topo.json bbox format=topojson target=municipalities
done
```

### Provincial limits

| origin                             | destination                               |
| ---------------------------------- | -----------------------------------------:|
| limits_IT_municipalities.topo.json | limits_P_{code}_municipalities.topo.json  |

```
for PROV in `seq 1 111`
do
mapshaper\
    -i topojson/limits_IT_municipalities.topo.json \
    -filter prov_istat_code_num==$PROV \
    -rename-layers municipalities target=1 \
    -o topojson/limits_P_${PROV}_municipalities.topo.json bbox format=topojson
done
```

## Geojson
This section describes how to generate the `geojson` files.

### National limits (regions and provinces)

| origin                            | destination              |
| --------------------------------- | ------------------------:|
| limits_IT_municipalities.geojson  | limits_IT_provinces.json |
| limits_IT_municipalities.geojson  | limits_IT_regions.json   |

```
mapshaper \
    -i geojson/limits_IT_municipalities.geojson -clean encoding=utf8 \
    -rename-layers municipalities \
    -dissolve prov_istat_code + \
      copy-fields=prov_name,prov_istat_code_num,prov_acr,reg_name,reg_istat_code,reg_istat_code_num name=provinces \
    -target 1 \
    -dissolve reg_istat_code + \
      copy-fields=reg_name,reg_istat_code_num name=regions \
    -target 1  \
    -o geojson/limits_IT_provinces.geojson bbox format=geojson target=provinces \
    -o geojson/limits_IT_regions.geojson bbox format=geojson target=regions
```

### 20 regional limits

| origin                      | destination                      |
| --------------------------- | --------------------------------:|
| limits_IT_provinces.geojson | limits_R*_provinces.geojson      |
| limits_IT_provinces.geojson | limits_R*_municipalities.geojson |

```
for REG in `seq 1 20`
do 
  mapshaper \
    -i geojson/limits_IT_provinces.geojson -clean encoding=utf8 \
    -filter reg_istat_code_num==$REG \
    -dissolve prov_istat_code + \
      copy-fields=prov_name,prov_istat_code_num,prov_acr,reg_name,reg_istat_code,reg_istat_code_num name=provinces \
    -rename-layers municipalities,provinces target=1,2 \
    -o geojson/limits_R_${REG}_provinces.geojson bbox format=topojson target=provinces \
    -o geojson/limits_R_${REG}_municipalities.geojson bbox format=topojson target=municipalities
done
```

The `limits_R*.topo.json` files have the following layers:
- comuni (`cod_com`, `cod_pro`, `cod_reg`, `denominazione`)
- province (`cod_pro`, `cod_reg`)

### Provincial limits

| origin                         | destination         |
| ------------------------------ | -------------------:|
| oc_comuni.simplified.topo.json | limits_P*.topo.json |
| oc_comuni.geojson              | limits_P*.geojson   |

```
for PROV in `seq 1 111`
do 
  mapshaper \
    -i oc_comuni.geojson \
    -filter cod_pro==$PROV \
    -dissolve cod_pro + \
    -rename-layers comuni target=1 \
    -filter-fields cod_pro,cod_com,denominazione target=comuni \
    -o geojson/limits_P${PROV}.geojson bbox format=geojson target=comuni
done
```