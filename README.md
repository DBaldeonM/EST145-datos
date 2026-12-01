# Bases del curso EST145 - Estadística (PUCP)

Microdatos del INEI (ENAHO 2025, ENDES 2025, ENAPRES 2025 y ENUT 2024) con las columnas que usamos en clase.
Formato SPSS (.sav): cada columna trae su descripción y las etiquetas de sus códigos.

```r
library(haven)
url = "https://raw.githubusercontent.com/USUARIO/est145-datos/main/"
enaho05 = read_sav(paste0(url, "enaho2025_mod05.sav"))
print_labels(enaho05$P511A)   # qué significa cada código
```

El archivo `diccionario.csv` resume todas las columnas.
Fuente original: https://proyectos.inei.gob.pe/microdatos/
