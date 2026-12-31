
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

### Enumeration Methodology (2/21)

#### ¿Por qué una metodología?

- Los procesos complejos necesitan una metodología estandarizada para no perder el rumbo ni omitir aspectos por error
- Cada pentester desarrolla hábitos propios basados en experiencia, pero eso no es una metodología: es un enfoque basado en la práctica
- La enumeración es un proceso **dinámico**, por eso se diseña una metodología **estática de 6 capas** con dinámica libre interna, adaptable al entorno
- Metáfora: las capas son **muros** que hay que cruzar; la fuerza bruta (romper el muro) suele costar mucho y no garantiza entrada — mejor buscar la **brecha** (gap)
- Metáfora del laberinto: los cuadrados son las brechas/vulnerabilidades; no todas las brechas llevan al interior
- Nunca se puede afirmar 100% que no quedan vulnerabilidades (ejemplo: ataque a SolarWinds) → otra razón para seguir una metodología que lo excluya

#### Las 3 fases de la enumeración

| Fase | Alcance |
|---|---|
| Infrastructure-based | Capas 1-2 |
| Host-based | Capas 3-4 |
| OS-based | Capas 5-6 |

#### Las 6 capas

| Capa | Nombre | Qué busca |
|---|---|---|
| 1 | Internet Presence | Presencia en internet e infra accesible externamente: dominios, subdominios, vHosts, ASN, netblocks, IPs, instancias cloud, medidas de seguridad |
| 2 | Gateway | Medidas de protección: firewalls, DMZ, IPS/IDS, EDR, proxies, NAC, segmentación, VPN, Cloudflare |
| 3 | Accessible Services | Servicios accesibles: tipo, funcionalidad, configuración, puerto, versión, interfaz |
| 4 | Processes | Procesos internos: PID, datos procesados, tareas, origen, destino |
| 5 | Privileges | Permisos internos: grupos, usuarios, permisos, restricciones, entorno |
| 6 | OS Setup | Configuración del SO: tipo, parcheo, configuración de red, archivos de configuración, archivos privados sensibles |

Notas:
- Las capas 1 y 2 no aplican del todo a intranet (ej. Active Directory); la infra interna se cubre en otros módulos
- El aspecto humano (OSINT sobre empleados) se omitió de la capa 1 por simplicidad

#### Objetivo por capa

1. **Internet Presence**: identificar todos los sistemas e interfaces posibles a testear (crítico si el contrato permite buscar hosts adicionales)
2. **Gateway**: entender con qué nos enfrentamos y qué debemos tener en cuenta
3. **Accessible Services**: entender la razón y funcionalidad del servicio para comunicarnos con él y explotarlo → *la capa principal de este módulo*
4. **Processes**: entender los datos procesados y las dependencias origen-destino
5. **Privileges**: identificar qué funciones permiten los privilegios (los admins suelen pasar por alto algunas); entender qué es y no es posible con ellos
6. **OS Setup**: ver cómo los admins gestionan los sistemas y qué info interna sensible se puede extraer (refleja la capacidad del equipo administrativo)

#### Metodología vs cheat sheet

- La metodología **no es una guía paso a paso**: es un resumen de procedimientos sistemáticos hacia un objetivo
- **Cómo** se obtiene la info es dinámico: cambian las herramientas (ej. herramientas de info-gathering web, cada una con foco distinto), pero el objetivo es el mismo
- La colección de herramientas y comandos **no es parte de la metodología**: es un cheat sheet al que acudir según el caso
