# Bases del curso EST145 - Estadística (PUCP)

Microdatos del INEI (ENAHO 2025, ENDES 2025, ENAPRES 2025 y ENUT 2024) con las columnas que usamos en clase.
Formato SPSS (.sav): cada columna trae su descripción y las etiquetas de sus códigos.

```r
library(haven)   # install.packages("haven") solo la primera vez
url = "https://raw.githubusercontent.com/DBaldeonM/EST145-datos/main/"
enaho2025_mod05 = read_sav(paste0(url, "enaho2025_mod05.sav"))   # el objeto se llama como el archivo
print_labels(enaho2025_mod05$P511A)   # qué significa cada código
```

## Diccionario

- `diccionario.xlsx`: una hoja por base, con la descripción, los códigos y el rango de cada columna.
- `diccionario.csv`: la misma información en una sola tabla (se lee en R con `read.csv(paste0(url, "diccionario.csv"))`).

## Bases

| Archivo | Encuesta | Unidad estadística |
|---|---|---|
| `enaho2025_mod02.sav` | ENAHO 2025, módulo 02: características de los miembros del hogar | Persona miembro del hogar |
| `enaho2025_mod03.sav` | ENAHO 2025, módulo 03: educación | Persona miembro del hogar de 3 años a más |
| `enaho2025_mod04.sav` | ENAHO 2025, módulo 04: salud | Persona miembro del hogar |
| `enaho2025_mod05.sav` | ENAHO 2025, módulo 05: empleo e ingresos | Persona miembro del hogar de 14 años a más |
| `enaho2025_sumaria.sav` | ENAHO 2025, sumaria (módulo 34) | Hogar |
| `enaho2025_mod85.sav` | ENAHO 2025, módulo 85: gobernabilidad, democracia y transparencia | Persona de 18 años a más (una por hogar) |
| `endes2025_salud.sav` | ENDES 2025, cuestionario de salud (CSALUD01) | Persona de 15 años a más seleccionada en el hogar |
| `endes2025_ninos.sav` | ENDES 2025, hemoglobina y anemia (RECH6) | Niña o niño menor de 5 años |
| `enapres2025_cap400.sav` | ENAPRES 2025, capítulo 400: seguridad ciudadana | Persona de 15 años a más que reside en área urbana |
| `enut2024_limpieza.sav` | ENUT 2024, diario de actividades (día de semana): solo los intervalos dedicados a limpiar la vivienda | Persona que llena el diario (cada fila es un intervalo de 10 minutos de esa persona) |

## Notas

- **Todas las columnas son originales del INEI**, con sus códigos y etiquetas; no se creó ninguna. Cada base conserva todas las filas del INEI, salvo la ENUT, que solo trae los intervalos de 10 minutos en que la actividad principal fue limpiar la vivienda (las horas de cada persona se cuentan en el código del CAP 07e).
- **ENDES**: a cada persona se le unieron los datos de su hogar (`HV024`, `HV025`, del archivo RECH0) y la región natural `SREGION` (archivo REC91).
- **Solo las columnas que usamos** en el curso (y los identificadores), para que los archivos sean livianos. No se incluyen los factores de expansión: en el curso trabajamos sin ellos.
- **Módulo 85**: `P1$01`, `P1$02`, … se escriben `P1_01`, `P1_02`, … porque R no acepta `$` en un nombre.
- **Filtros**: se hacen en el código de cada capítulo, con un comentario que explica el valor. Por ejemplo, Lima Metropolitana es `DOMINIO == 8` en la ENAHO y `NOMBREPP == "LIMA" | NOMBREDD == "CALLAO"` (provincia de Lima y Callao) en la ENAPRES.

## Bases por capítulo

Una X indica que la base se usa en ese capítulo (en el código R o en las láminas). Los filtros de cada caso (por ejemplo, Lima Metropolitana o 60 años a más) están en el código R del capítulo. Los capítulos sin base del INEI (02b a 02e, 04, 05, 07d y 11a) no aparecen.

| Base | 00 | 01 | 02a | 03 | 06a | 06b | 06c | 07a | 07b | 07c | 07e | 08a | 08b | 09 | 10 | 11b | 11c | 11d | 12a | 12b | 13a | 13b | 13c |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| `enaho2025_mod02` |  |  | X |  |  |  |  |  |  |  |  |  |  | X |  |  |  |  |  |  |  |  |  |
| `enaho2025_mod03` |  | X |  |  |  |  |  | X |  |  |  |  |  |  | X |  |  |  |  |  |  |  |  |
| `enaho2025_mod04` |  | X |  |  |  |  |  |  |  |  |  |  |  |  |  |  | X |  |  |  |  |  |  |
| `enaho2025_mod05` |  |  |  | X | X | X |  | X |  |  |  |  | X |  |  | X |  | X | X |  |  | X |  |
| `enaho2025_sumaria` | X |  |  |  |  |  |  | X |  | X |  | X |  |  |  |  | X |  |  |  |  |  |  |
| `enaho2025_mod85` |  |  |  |  |  |  |  |  |  |  |  | X |  |  | X |  |  |  |  | X |  |  |  |
| `endes2025_salud` |  |  |  |  |  | X |  |  | X |  |  |  | X |  | X |  | X | X | X | X | X | X |  |
| `endes2025_ninos` |  |  |  |  |  |  | X |  |  |  |  |  |  |  |  |  |  |  |  |  |  | X | X |
| `enapres2025_cap400` |  |  |  |  |  |  | X |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| `enut2024_limpieza` |  |  |  |  |  |  |  |  |  |  | X |  |  |  |  |  |  |  |  |  |  |  |  |

Fuente original: https://proyectos.inei.gob.pe/microdatos/
