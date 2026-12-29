
### Enumeration Principles (1/21)

#### ¿Qué es la enumeración?

Proceso de obtención de información, ampliamente usado en ciberseguridad. Se divide según cómo se obtiene la información:

- **Activa**: interacción directa con el objetivo (ej. escaneos)
- **Pasiva**: sin contacto con el objetivo (ej. investigación de información pública)

#### OSINT

El `OSINT` es un proceso o manera distinta de enumerar, dado que se basa netamente en enumeración pasiva.

#### ¿Por qué es importante?

- Es la **fase inicial** de casi cualquier assessment: no se puede atacar lo que no se conoce
- La calidad de la enumeración determina la calidad de todo lo que sigue (explotación, escalada, reporte)
- Busca reducir el **alcance desconocido**: identificar superficie de ataque, servicios, usuarios, tecnologías
- Un pentester experto se diferencia de uno novato principalmente por la **profundidad de su enumeración**, no por la cantidad de exploits que conoce

#### Relación con el proceso de pentesting

La enumeración no es una fase única: ocurre **antes** del ataque (footprinting, reconocimiento) y **durante** todo el engagement (enumerar tras cada acceso obtenido: usuarios, permisos, red interna, servicios ocultos).
```