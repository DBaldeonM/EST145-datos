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

| Archivo | Encuesta | Unidad |
|---|---|---|
| `enaho2025_mod02.sav` | ENAHO 2025, módulo 02: miembros del hogar | Persona |
| `enaho2025_mod03.sav` | ENAHO 2025, módulo 03: educación | Persona de 3 años a más |
| `enaho2025_mod04.sav` | ENAHO 2025, módulo 04: salud | Persona |
| `enaho2025_mod05.sav` | ENAHO 2025, módulo 05: empleo e ingresos | Persona de 14 años a más |
| `enaho2025_sumaria.sav` | ENAHO 2025, sumaria (módulo 34) | Hogar |
| `enaho2025_mod85.sav` | ENAHO 2025, módulo 85: gobernabilidad | Persona de 18 años a más |
| `endes2025_salud.sav` | ENDES 2025, cuestionario de salud (CSALUD01) | Persona de 15 años a más |
| `endes2025_ninos.sav` | ENDES 2025, hemoglobina y anemia (RECH6) | Niña o niño menor de 5 años |
| `enapres2025_cap400.sav` | ENAPRES 2025, capítulo 400: seguridad ciudadana | Persona de 15 años a más |
| `enut2024_limpieza.sav` | ENUT 2024, diario de actividades, resumido por persona | Persona |

Fuente original: https://proyectos.inei.gob.pe/microdatos/
