
# Writeup: [Nombre del laboratorio, máquina o reto]

<!--
PLANTILLA CREADA CON AYUDA DE RECURSOS DE INTERNET E IA GENERATIVA, Y BASADA EN MIS PROPIOS LABORATORIOS

- Escribe mientras resuelves y ordena el texto al terminar.
- Elimina cualquier sección opcional que no aplique. No escribas «No aplica».
- No busques completar apartados: busca explicar por qué cada paso era lógico.
- Los comandos relevantes van en texto; las capturas solo en momentos importantes.
- No publiques flags, cookies, contraseñas, claves privadas ni otros secretos.
- Comprueba las reglas de publicación de la plataforma para este laboratorio.
- Estos comentarios no se ven en la vista previa y puedes eliminarlos al final.
-->

## Información básica



| Plataforma | [HTB Academy, Starting Point, Hacker101 CTF…] |
|---|---|
| Tipo | [Laboratorio, assessment, máquina, CTF…] |
| Módulo o categoría | [Módulo, tier, categoría…] |
| Dificultad | [Si la plataforma la indica] |
| Sistema o enfoque | [Linux, Windows, web, red…] |
| Fecha | [Fecha de realización] |
| Estado | [Completado o en progreso] |

## Contexto y objetivo

**Objetivo del laboratorio:**  
[Que busca enseñar, evaluar y cuál es el resultado que debes obtener de este.]

**Punto de partida:**

- Información inicial: [IP, URL, credenciales u otros datos proporcionados].
- Acceso disponible al comenzar: [ninguno, usuario conocido, sesión limitada…].
- Restricciones o condiciones relevantes: [si las hubo].

<!--
Si trabajaste en varias sesiones, cambió la IP o respawneaste la máquina,
explícalo aquí brevemente.
-->

## Enumeración

<!--
Organiza por servicios o líneas de investigación, no por cada comando.
Duplica el bloque siguiente cuando sea necesario.

El patrón de cada paso importante es:
qué quiero saber → qué hago → qué obtengo → qué significa → qué hago después.
-->

### [Servicio, aplicación o línea de investigación]

**Objetivo o hipótesis:**  
[Qué querías comprobar y qué hallazgo anterior te llevó a mirar aquí.]

```bash
[comando completo o procedimiento utilizado]
```

**Resultado relevante:**

```text
[salida mínima que permita entender el hallazgo]
```

**Interpretación:**

- **Confirmado:** [lo que la evidencia demuestra directamente].
- **Posible o pendiente:** [hipótesis que todavía requieren validación].
- **Limitación:** [errores, falta de permisos o datos insuficientes, si aplica].

**Siguiente decisión:**  
[Qué investigarás a continuación y por qué es la opción más prometedora.]

<!-- Captura opcional en un punto decisivo. -->
![Descripción de la evidencia](assets/01-descripcion.png)

### Vectores que consideré al terminar la enumeración

- **[Vector 1]:** [evidencia a favor, requisitos pendientes y prioridad].
- **[Vector 2]:** [por qué parecía menos interesante o qué habría que comprobar].

## Análisis y acceso inicial

### Vector elegido

**Vulnerabilidad, configuración o técnica:** [descripción concreta].

**Causa raíz:**  
[Por qué existe o por qué es posible. No te limites a escribir «versión desactualizada».]

**Por qué elegí este vector:**  
[Requisitos comprobados y comparación breve con las alternativas.]

**Condiciones necesarias:**  
[Autenticación, permisos, configuración, versión, credenciales o acceso previo necesarios.]

### Procedimiento

[Explica los pasos y cualquier adaptación respecto a una guía, un exploit público o los valores predeterminados.]

```bash
[comando, configuración o procedimiento relevante]
```

**Resultado:**

```text
[evidencia esencial de acceso o ejecución]
```

![Descripción de la evidencia de acceso](assets/02-acceso-inicial.png)

### Verificación del acceso

- **Usuario o principal obtenido:** [identidad confirmada].
- **Privilegios:** [grupos o permisos realmente comprobados].
- **Tipo de acceso:** [SSH, RDP, shell, Meterpreter, acceso a archivos…].
- **Limitaciones:** [estabilidad, alcance o restricciones].

**Conclusión:**  
[Qué quedó demostrado y qué NO quedó demostrado. No confundas acceso estable con persistencia.]

## Escalada de privilegios

<!-- OPCIONAL: elimina si no existe escalada. -->

### Enumeración local

[Explica qué hipótesis buscabas comprobar internamente. Agrupa los comandos por hallazgo y no por cantidad.]

#### [Hipótesis o área investigada]

**Motivo de la revisión:** [por qué era relevante].

```bash
[comando de enumeración]
```

**Resultado:**  
[evidencia relevante y límites de la revisión].

**Interpretación:**  
[qué configuración, permiso, credencial o vulnerabilidad podría aprovecharse].

### Vector de escalada

**Vector elegido:** [técnica o configuración].

**Por qué debería funcionar aquí:**  
[Relación entre los requisitos de la técnica y los hallazgos del sistema.]

```bash
[comandos relevantes, con secretos redactados]
```

**Evidencia del cambio de privilegios:**

```text
[identidad o contexto obtenido después de la escalada]
```

**Resultado:** [contexto inicial] → [contexto final].

**Alcance real:**  
[Qué permite ahora el acceso y qué limitaciones continúan.]

## Post-explotación

<!--
OPCIONAL. Para pillaging, credenciales reutilizadas, pivots o movimiento lateral.
Elimina si no forma parte de tu solución.
-->

### [Objetivo: información, credencial o nuevo sistema]

**Motivo:** [qué buscabas y por qué era relevante].

**Proceso:** [explicación y comandos indispensables].

**Resultado:** [qué confirmaste y qué acceso adicional obtuviste].

**Consecuencia:** [cómo cambió tu siguiente decisión].

## Resultado

| Elemento | Resultado confirmado |
|---|---|
| Acceso inicial | [vector y contexto obtenido] |
| Privilegio máximo | [usuario o rol alcanzado] |
| Objetivos completados | [los que realmente hayas completado] |
| Objetivos pendientes | [limitaciones o elementos no demostrados] |

[Resumen final de dos o tres frases sobre cómo se resolvió el laboratorio.]

## Errores y cambios de ruta

<!--
Resume los intentos fallidos que de verdad enseñaron algo.
No hace falta incluir cada comando probado ni convertirlo en una autobiografía.
-->

| Intento o hipótesis | Qué ocurrió | Qué aprendí o qué hice después |
|---|---|---|
| [Intento] | [Error, rechazo o resultado inesperado] | [Decisión que tomaste a partir de ahí] |

**Si hubo un bloqueo importante:**  
[Qué suposición te estaba impidiendo avanzar y qué información cambió tu enfoque.]

## Lecciones y conexiones

### Lecciones aprendidas

- **[Concepto]:** [qué aprendiste más allá de memorizar el comando].
- **[Sobre herramientas]:** [requisito, comportamiento o limitación que ahora comprendes].
- **[Sobre el proceso]:** [qué harías de otra forma si repitieras el laboratorio].
- **[Uso honesto de ayudas]:** [si consultaste pistas o soluciones, indica qué parte y qué investigaste después para comprenderla].

### Conexiones con otros laboratorios

- **[Laboratorio relacionado]:** [qué técnica, configuración o razonamiento comparten y en qué se diferencian].
- **Lo que puedo reutilizar:** [principio que te llevarás a futuros objetivos].

## Referencias

<!-- OPCIONAL. Cita recursos que realmente utilizaste. -->

- [Nombre del recurso](https://enlace)
- [Documentación oficial, advisory o CVE relevante](https://enlace)

<!--
REVISIÓN FINAL — ELIMINA ESTE BLOQUE AL PUBLICAR

[ ] El writeup refleja lo que realmente hice, incluidas las ayudas importantes.
[ ] Los comandos clave son completos y se entiende para qué se ejecutaron.
[ ] Explico por qué funcionó o falló cada decisión importante.
[ ] Distingo hechos comprobados de hipótesis.
[ ] El resultado y el contexto de los privilegios están verificados.
[ ] Las imágenes complementan el texto y todas las rutas funcionan.
[ ] Los pasos esenciales no existen únicamente dentro de capturas.
[ ] No quedan placeholders ni secciones vacías.
[ ] No hay contraseñas, cookies, tokens, claves, datos personales ni flags no permitidos.
[ ] Cumple las reglas de publicación de la plataforma.
[ ] Está escrito con mis propias palabras y puedo explicar lo que ejecuté.
-->
