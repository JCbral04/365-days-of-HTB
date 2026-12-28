
### Enumeration (1/12)

#### Qué es la enumeración

La enumeracion es la parte mas importante del proceso esto porque no se centra en obtener acceso directamente, sino es donde **identificamos todas las formas posibles de atacar un objetivo**. Su objetivo es reunir la mayor cantidad de información hasta encontrar vectores viables de acceso o ataque.

No se centra netamente en ejecutar herramientas, de poco o nada nos sirve  si no sabemos qué hacer con los resultados. La enumeración requiere conocer distintas cosas entre estas como funcionan los servicios, qué protocolos usan y qué información ofrece cada uno.

#### La meta real

Bien durante la enumeración podemos decir que se buscan principalmente dos tipos de oportunidades:

1. **Funciones o recursos** que permiten interactuar con el objetivo o revelan información adicional.
2. **Información que conduce a más información** útil para conseguir acceso.

La mayoria de los hallazgos suele venir de configuraciones incorrectas o descuidos en servicios, no  basta con que una organización confíe en firewall, políticas de grupo y actualizaciones, cada servicio también puede exponer rutas de ataque por mala configuración.

#### Por qué «Enumeration is key» suele malinterpretarse

Muchos creen que se quedaron sin opciones porque no probaron la herramienta correcta. Con más frecuencia, el problema es que no comprenden el servicio ni saben qué interacciones son relevantes.

Aprender cómo funciona un servicio puede ahorrar varias horas, incluso días. Antes de cambiar de herramienta conviene preguntar:

- ¿Qué está diseñado para hacer este servicio?
- ¿Qué comandos o mensajes acepta?
- ¿Qué información expone al usuario?
- ¿Qué permisos o configuraciones se pueden observar?
- ¿Cómo se relaciona con otros servicios o credenciales conocidas?

#### Interacción manual con servicios

Una herramienta puede localizar puertos, protocolos o versiones, pero no sustituye a la interacción manual. Al hablar directamente con un servicio se pueden ver:

- Banners.
- Comandos permitidos.
- Respuestas inesperadas.
- Configuraciones visibles.
- Funciones que no aparecen en una simple detección automática.
- Matices que una herramienta resume o ignora.

Por eso conviene combinar automatización con una revisión manual enfocada en lo que cada servicio permite hacer.

#### Limitaciones de los escaneos automatizados

Muchas herramientas utilizan tiempos de espera. Si un servicio responde demasiado tarde, o no responde de forma habitual, la herramienta puede clasificar el puerto como cerrado, filtrado o desconocido según su lógica.

Esto puede ocultar información:

- Un puerto puede clasificarse incorrectamente por una respuesta tardía.
- Un cortafuegos puede impedir obtener un resultado útil.
- Un servicio puede requerir interacción manual para revelar información.
- La herramienta puede simplificar una respuesta compleja.

El problema no es solo no haber encontrado un puerto, sino haberlo descartado automáticamente sin entender qué ocurrió. Cuando una herramienta no muestra nada claro, debe revisarse el comportamiento, el contexto y, cuando tenga sentido, la interacción manual.

#### Enfoque correcto de enumeración

La enumeración se apoya en un ciclo:

1. Identificar el servicio.
2. Investigar cómo funciona.
3. Interactuar con él.
4. Analizar la información recibida.
5. Formar hipótesis sobre posibles vectores.
6. Volver a la etapa anterior con conocimiento nuevo.

No es una fase lineal asi como distintos procesos podemos iterar y conseguir nuevos hallazgos o no en cada iteracion. Cada dato puede abrir una nueva línea de análisis o invalidar una suposición anterior.

#### Idea principal

La cantidad de herramientas no sustituye a la atención al detalle. La clave está en comprender los servicios, identificar sus funciones y relacionar la información hasta encontrar una ruta de ataque posible. La enumeración no termina cuando aparece una salida: termina cuando el objetivo está suficientemente comprendido para decidir los siguientes pasos con base en evidencias.


### Introduction to Nmap (2/12)

#### Qué es Nmap

**Nmap** (*Network Mapper*) es una herramienta open-source de análisis de redes y auditoría de seguridad. Está escrita principalmente en C, con partes en C++, Python y Lua.

Permite examinar redes para:

- Identificar qué hosts existen.
- Detectar puertos y servicios.
- Estimar nombres, versiones y aplicaciones.
- Identificar sistemas operativos cuando es posible.
- Detectar configuraciones de cortafuegos, filtros o sistemas IDS.
- Ejecutar scripts de interacción con servicios mediante el **Nmap Scripting Engine (NSE)**.

#### Casos de uso habituales

Nmap es utilizado por administradores, profesionales de seguridad y pentesters para:

- Auditar aspectos de seguridad de una red.
- Simular pruebas de penetración autorizadas.
- Comprobar configuraciones de firewall e IDS.
- Mapear redes.
- Analizar respuestas de servicios.
- Identificar puertos abiertos.
- Apoyar la evaluación de vulnerabilidades.

Una herramienta como Nmap puede detectar condiciones interesantes, pero no sustituye el análisis de los resultados.

#### Estructura de las funciones de Nmap

Las capacidades de Nmap pueden organizarse en varios grupos:

1. **Host discovery** para encontrar sistemas activos.
2. **Port scanning** para revisar puertos y estados.
3. **Service enumeration and detection** para identificar servicios y versiones.
4. **OS detection** para inferir el sistema operativo.
5. **Nmap Scripting Engine** para ejecutar scripts sobre los servicios.

Estas funciones pueden combinarse para ampliar el reconocimiento, pero deben utilizarse dentro del alcance y con un propósito claro.

#### Sintaxis general

```bash
nmap <tipo-de-escaneo> <opciones> <objetivo>
```

- `<tipo-de-escaneo>` define la técnica usada, como `-sS`, `-sT` o `-sU`.
- `<opciones>` ajusta el comportamiento, por ejemplo puertos, temporización, scripts o formato de salida.
- `<objetivo>` indica la IP, nombre, rango u otra especificación permitida.

No todas las opciones se comportan igual en todo sistema. Algunas técnicas aprovechan mejor funciones de red cuando Nmap se ejecuta con permisos elevados.

#### Técnicas de escaneo visibles en la ayuda

Entre las técnicas que muestra `nmap --help` se encuentran:

| Opción | Tipo |
|---|---|
| `-sS` | TCP SYN scan |
| `-sT` | TCP Connect scan |
| `-sA` | TCP ACK scan |
| `-sW` | TCP Window scan |
| `-sM` | Maimon scan |
| `-sU` | UDP scan |
| `-sN` / `-sF` / `-sX` | Null, FIN y Xmas |
| `--scanflags` | Personalización de flags TCP |
| `-sI` | Idle scan |
| `-sY` / `-sZ` | Escaneos SCTP |
| `-sO` | IP protocol scan |
| `-b` | FTP bounce scan |

No todas deben usarse de entrada. La técnica correcta depende de permisos, objetivo, información buscada y efectos que se quieran evitar.

#### Escaneo TCP SYN con `-sS`

El escaneo **SYN** es una de las técnicas más usadas. Envía un paquete con el flag `SYN` y **no completa el three-way handshake**, por lo que no establece una conexión TCP completa.

La interpretación de la respuesta es:

- **SYN-ACK** → el puerto está abierto.
- **RST** → el puerto está cerrado.
- **Sin respuesta** → Nmap lo marca como `filtered`, pudiendo existir un cortafuegos que descarta o ignora paquetes.

Esta técnica puede ser rápida y permite examinar miles de puertos por segundo en condiciones favorables. Para obtener resultados claros se debe entender cómo responde cada red y cómo pueden afectar filtros, latencia o pérdidas.

#### Salida básica de Nmap

Un resultado puede parecerse a este formato:

```text
PORT     STATE SERVICE
22/tcp   open  ssh
80/tcp   open  http
```

Las columnas principales son:

| Columna | Información |
|---|---|
| `PORT` | Puerto y protocolo utilizado. |
| `STATE` | Estado detectado por Nmap. |
| `SERVICE` | Servicio habitual o resultado de la detección. |

La columna `SERVICE` puede inicialmente corresponder a un servicio asociado al puerto. No debe asumirse como identificación exacta hasta aplicar técnicas de detección adecuadas.

#### Precisión de los resultados

Nmap no inventa ni confirma vulnerabilidades. Su valor consiste en mostrar estados, respuestas y posibles servicios. Los resultados dependen de:

- Permisos del usuario.
- Tipo de escaneo elegido.
- Respuestas del objetivo.
- Cortafuegos o filtros intermedios.
- Tiempo de espera y pérdidas.
- Configuración y comportamiento de los servicios.

Una misma red puede mostrar resultados distintos si cambian las condiciones. Por ello los hallazgos deben documentarse junto con el comando utilizado y las limitaciones observadas.


### Host Discovery (3/12)

#### Objetivo de la fase

Host discovery permite determinar **qué sistemas están activos** dentro de la red o del alcance autorizado. En una evaluación interna esto sirve para construir una primera vista de los equipos antes de revisar puertos y servicios.

No se debe confundir con un escaneo de puertos: en esta etapa solo se intenta saber si un host responde o puede tratarse como activo.

#### Escanear un rango de red

```bash
sudo nmap -sn -oA scans/host-discovery <rango-autorizado>
```

Ejemplo de definición del objetivo:

```text
10.129.2.0/24
```

| Opción | Función |
|---|---|
| `-sn` | Desactiva el escaneo de puertos. |
| `-oA <base>` | Guarda el resultado en los formatos `.nmap`, `.xml` y `.gnmap`. |

Es recomendable almacenar cada escaneo para comparar resultados, documentar cambios y distinguir qué herramienta produjo cada salida. Los filtros del shell no sustituyen al archivo guardado.

#### Leer hosts desde una lista

Cuando el cliente o laboratorio entrega una lista de equipos, Nmap puede leerla con `-iL`:

```bash
sudo nmap -sn -oA scans/host-discovery -iL hosts.lst
```

El archivo `hosts.lst` debe contener una IP o identificador válido por línea. Trabajar con una lista reduce errores tipográficos, pero no sustituye la comprobación de que cada objetivo sigue dentro del alcance.

#### Escanear varias IP o un rango corto

También se pueden definir objetivos individuales:

```bash
sudo nmap -sn -oA scans/host-discovery <IP-1> <IP-2> <IP-3>
```

Cuando las direcciones son consecutivas, puede expresarse un rango dentro del octeto correspondiente:

```bash
sudo nmap -sn -oA scans/host-discovery <IP-base>-<ultimo-octeto>
```

El objetivo es mantener explícitos los hosts analizados y evitar expandir accidentalmente el alcance.

#### Escanear un solo host

Antes de revisar puertos puede comprobarse si un host está vivo:

```bash
sudo nmap -sn -oA scans/single-host <IP>
```

Una salida como `Host is up` indica que Nmap recibió evidencia suficiente para tratarlo como activo. Esta evidencia puede provenir de diferentes técnicas de descubrimiento según la red y los permisos.

#### Por qué el `-PE` inicial no mostró ICMP

El ejemplo del módulo muestra que, aunque se indique `-PE`, Nmap puede usar primero una solicitud **ARP** y responder a partir de esa prueba. Esto ocurre porque en una red local ARP suele ser el método más directo y confiable.

Para observar qué ocurre realmente:

```bash
sudo nmap -sn -oA scans/single-host -PE --packet-trace <IP>
```

| Opción | Función |
|---|---|
| `-PE` | Indica que se usen solicitudes ICMP Echo. |
| `--packet-trace` | Muestra los paquetes enviados y recibidos. |

Con `--packet-trace` se puede ver que Nmap envía `ARP who-has` y recibe `ARP reply`, considerando al host activo gracias a esa respuesta.

#### Comprender el motivo del resultado

Para ver la razón concreta por la que Nmap marcó un host como activo:

```bash
sudo nmap -sn -oA scans/single-host -PE --reason <IP>
```

| Opción | Función |
|---|---|
| `--reason` | Muestra la razón que justifica cada resultado. |

Esto ayuda a distinguir si el host se detectó por respuesta ARP, ICMP o por otro comportamiento que Nmap consideró evidencia.

#### Forzar ICMP Echo y deshabilitar ARP

Si queremos que Nmap no use solicitudes ARP y pruebe específicamente con ICMP Echo:

```bash
sudo nmap -sn -oA scans/single-host -PE --packet-trace --disable-arp-ping <IP>
```

| Opción | Función |
|---|---|
| `--disable-arp-ping` | Desactiva el uso de solicitudes ARP para host discovery. |

En el ejemplo se observa directamente:

- `Echo request` enviado por Nmap.
- `Echo reply` recibido desde el objetivo.
- Host considerado activo por respuesta ICMP.

#### Cómo interpretar los resultados

- **Host activo** significa que Nmap obtuvo respuesta mediante una técnica disponible.
- **Host inactivo** puede significar que realmente no responde, pero también que su cortafuegos descarta o ignora las solicitudes usadas.
- `filtered` en host discovery puede deberse a configuraciones que bloquean ICMP, ARP o el método seleccionado.
- Un equipo que ignora ICMP Echo no debe descartarse automáticamente sin intentar otras técnicas autorizadas.

Las solicitudes ARP funcionan directamente en redes locales; el comportamiento puede variar en rutas distintas o cuando el cortafuegos filtra el tráfico.

#### Errores típicos

- Interpretar ausencia de respuesta como apagado.
- Usar `-sn` y suponer que ya se revisaron puertos.
- Depender solo de ICMP Echo en hosts que bloquean ICMP.
- Extraer IPs con `grep` y `cut` sin conservar el archivo de salida.
- No registrar por qué se consideró activo cada host.
- Guardar escaneos con nombres genéricos que no permiten compararlos después.

#### Conclusión

Host discovery es el primer paso para obtener una vista general de una red autorizada. La combinación de `-sn`, almacenamiento con `-oA`, `--reason` y, cuando convenga, `--packet-trace` permite saber no solo **qué host está activo**, sino también **por qué Nmap llegó a esa conclusión**.

### Host and Port Scanning (4/12)

#### Por qué entender el escaneo

Para que podamos interpretar los resultados de Nmap es necesario saber **qué paquetes envía, qué respuestas espera y qué significa cada estado**. Un puerto no se clasifica por una opinión, sino por el comportamiento de la red y del objetivo.

Después del host discovery, busco una imagen más precisa del sistema:

- Puertos abiertos y servicios.
- Versiones de servicios.
- Información adicional que muestran.
- Posible sistema operativo.
- Evidencia de filtros, firewalls o sistemas de detección.

#### Estados posibles de un puerto

| Estado | Significado |
|---|---|
| `open` | La conexión al puerto se estableció. Puede ser TCP, UDP o SCTP según el tipo de escaneo. |
| `closed` | En TCP, el objetivo responde con RST, indicando que el puerto no está abierto en ese momento. |
| `filtered` | Nmap no puede determinar si está abierto o cerrado porque no llega respuesta útil o recibe una indicación de error. |
| `unfiltered` | El puerto es accesible, pero no se pudo distinguir abierto de cerrado; aparece típicamente en scans ACK. |
| `open\|filtered` | No hay respuesta suficiente para decidir; puede existir firewall, pérdida o comportamiento no determinado. |
| `closed\|filtered` | Aparece en scans IP ID idle cuando no se pudo distinguir entre cerrado y filtrado. |

#### Puertos TCP y selección del escaneo

Por defecto, cuando Nmap se ejecuta con los permisos adecuados, usa el **SYN scan** `-sS` sobre los 1000 puertos TCP más frecuentes. Sin esos permisos suele recurrir al **Connect scan** `-sT`.

| Opción | Uso |
|---|---|
| `-p 22,80,443` | Lista de puertos concretos. |
| `-p 22-445` | Rango de puertos. |
| `--top-ports=10` | Revisa el número indicado de puertos más frecuentes según Nmap. |
| `-p-` | Todos los puertos TCP. |
| `-F` | Escaneo rápido de los 100 puertos más frecuentes. |

Los **top ports** de Nmap son una referencia útil, pero no equivalen a una cobertura completa. Un servicio raro puede no aparecer.

#### SYN scan y traza de paquetes

El SYN scan envía paquetes con el flag `S` y no completa el handshake. Esto lo hace relativamente eficiente y menos visible que una conexión completa, aunque los sistemas IDS modernos pueden detectarlo.

Para aislar el comportamiento y observar paquetes se puede usar:

```bash
sudo nmap <IP> -p <puerto> --packet-trace -Pn -n --disable-arp-ping
```

| Opción | Función |
|---|---|
| `--packet-trace` | Muestra paquetes enviados y recibidos. |
| `-Pn` | Omite ICMP Echo/host discovery. |
| `-n` | Desactiva resolución DNS. |
| `--disable-arp-ping` | Evita que Nmap use ARP para el host discovery. |

Un intercambio típico de puerto cerrado se parece a:

```text
SENT ... <IP-origen>:<puerto-origen> > <IP>:<puerto> S ...
RCVD ... <IP>;:<puerto> > <IP-origen>:<puerto-origen> RA ...
```

- `S` indica SYN enviado.
- `RA` indica RST + ACK recibidos.
- El RST indica que no hay conexión en ese puerto.
- El ACK confirma recepción del paquete previo.

`--packet-trace` permite verificar que Nmap hizo lo esperado y que el host respondió de forma compatible.

#### Connect scan con `-sT`

El Connect scan utiliza el three-way handshake TCP:

1. Nmap envía SYN.
2. El objetivo responde SYN-ACK si está abierto.
3. Nmap confirma con ACK y completa la conexión.

Un puerto cerrado responde con RST.

**Ventajas:**

- Muy preciso para conocer el estado del puerto.
- Se comporta como una conexión cliente normal.
- Suele ser menos propenso a causar errores en servicios porque no deja conexiones incompletas.

**Desventajas:**

- Completa conexiones y puede generar más registros.
- Es menos sigiloso que SYN.
- Sistemas IDS/IPS pueden detectarlo con facilidad.

Se selecciona cuando se prioriza claridad y estabilidad sobre discreción, o cuando no se pueden crear paquetes SYN personalizados.

```bash
sudo nmap <IP> -p <puerto> -sT --packet-trace --disable-arp-ping -Pn -n --reason
```

La salida muestra `CONN` y la razón del estado, por ejemplo `syn-ack`.

#### Puertos filtrados: paquetes descartados

Cuando un firewall **descarta** paquetes, el objetivo no envía respuesta útil. Nmap intenta varias veces y, tras agotar las reintentos, clasifica el puerto como `filtered`.

Ejemplo de traza posible:

```text
SENT ... TCP ... <puerto> S ...
SENT ... TCP ... <puerto> S ...
```

No aparece `RCVD`. El tiempo total del escaneo aumenta porque Nmap espera reintentos.

Esto sugiere un firewall que está ignorando o descartando solicitudes, pero no demuestra el estado exacto del puerto.

#### Puertos filtrados: paquetes rechazados

Si el firewall **rechaza** el paquete, el host puede responder con un mensaje ICMP de destino inalcanzable. En el ejemplo del módulo aparece:

```text
ICMP ... Port <puerto> unreachable (type=3/code=3)
```

Aun así, Nmap puede mantener el puerto como `filtered` porque la respuesta indica que el tráfico fue bloqueado, no que existe un servicio accesible. Si ya sé que el host está vivo, esto apunta a una regla de firewall y no a que el puerto simplemente no existe.

#### Escaneo UDP con `-sU`

UDP no utiliza un three-way handshake. Nmap envía datagramas y espera una respuesta o mensajes de error ICMP, por lo que el escaneo suele ser mucho más lento.

```bash
sudo nmap <IP> -F -sU
```

| Estado UDP | Cómo se interpreta |
|---|---|
| `open` | Nmap recibió una respuesta UDP del servicio, por ejemplo `udp-response`. |
| `closed` | Se recibió `port unreachable`, ICMP tipo 3 código 3. |
| `open\|filtered` | No hubo respuesta o la información fue insuficiente; el paquete pudo perderse o el puerto estar protegido. |

El problema de UDP es que un puerto abierto solo responde si la aplicación está configurada para hacerlo. Por tanto, la ausencia de respuesta no prueba cierre. Los administradores a veces bloquean TCP pero olvidan UDP, aunque ambos deben revisarse cuando el objetivo y alcance lo permiten.

#### Detección de servicio con `-sV`

La opción `-sV` realiza sondeos adicionales sobre puertos abiertos para intentar identificar:

- Nombre del servicio.
- Versión.
- Detalles de configuración.
- Producto o tecnología relacionada.

Nmap puede mostrar algo como:

```text
445/tcp open netbios-ssn Samba smbd 3.X - 4.X (workgroup: WORKGROUP)
Service Info: Host: Ubuntu
```

El resultado de `-sV` es una inferencia basada en sondeos y patrones. Puede:

- Acertar parcialmente.
- Mostrar un rango genérico de versión.
- Equivocarse si el servicio está personalizado.
- Ocultarse o responder de forma engañosa.

Por eso una versión detectada no prueba por sí sola que una vulnerabilidad afecte al objetivo.

#### Opciones de diagnóstico combinadas

Cuando necesito saber por qué Nmap muestra un resultado concreto, la combinación habitual de diagnóstico es:

```bash
sudo nmap <IP; -p <puerto> -Pn -n --disable-arp-ping --packet-trace --reason
```

| Opción | Aporta |
|---|---|
| `-Pn` | Evita que el host discovery cambie el flujo. |
| `-n` | Evita ruido DNS y posibles cambios por resolución. |
| `--disable-arp-ping` | Permite observar técnicas como ICMP o TCP directamente. |
| `--packet-trace` | Muestra paquetes. |
| `--reason` | Explica la razón del estado. |

#### Errores típicos

- Creer que `filtered` significa cerrado.
- Suponer que no recibir respuesta UDP prueba cierre.
- Confiar ciegamente en `-sV`.
- Usar `-sT` esperando sigilo.
- Interpretar `--top-ports` o `-F` como cobertura completa.
- No revisar `--reason` cuando un puerto tiene un estado inesperado.
- Confundir SYN con una conexión completa.
- Usar tiempos agresivos para compensar respuestas lentas en lugar de ajustar reintentos o escanear con más calma.

### Saving the Results (5/12)

#### Por qué guardar cada resultado

Guardar todos los escaneos es importante para:

- Comparar resultados entre distintas técnicas y momentos.
- Documentar el comportamiento observado.
- Revisar hallazgos sin repetir un escaneo largo.
- Distinguir qué información aportó cada herramienta.
- Preparar evidencias para un informe.

Las salidas guardadas pueden mostrar resultados diferentes según la técnica utilizada, el firewall, la pérdida de paquetes o cambios en el entorno.

#### Formatos de salida de Nmap

| Opción | Extensión | Uso principal |
|---|---|---|
| `-oN` | `.nmap` | Formato normal para lectura humana. |
| `-oG` | `.gnmap` | Formato fácilmente procesable con herramientas de texto. |
| `-oX` | `.xml` | Estructura XML para herramientas, scripts e informes. |
| `-oA` | `.nmap`, `.gnmap`, `.xml` | Guarda los tres formatos usando un nombre base. |

#### Guardar en todos los formatos

```bash
sudo nmap <IP> -p- -oA <nombre-base>
```

Por ejemplo:

```bash
sudo nmap 10.129.2.28 -p- -oA target
```

Esto genera:

```text
target.gnmap
target.xml
target.nmap
```

Si no se indica una ruta completa, los archivos se guardan en el directorio actual. Conviene organizar escaneos en una carpeta específica y usar nombres descriptivos que indiquen objetivo, técnica y fecha.

#### Formato normal `.nmap`

El archivo `.nmap` contiene la salida estándar de lectura humana. Incluye el comando utilizado, el reporte, estados de puertos y un resumen final.

Es el formato más cómodo para revisar el resultado directamente en la terminal o en documentación simple.

#### Formato grepable `.gnmap`

El archivo `.gnmap` resume la información en líneas compactas pensadas para filtrar con `grep`, `cut`, `awk` u otras herramientas.

Por ejemplo:

```text
Host: 10.129.2.28 () Status: Up
Host: 10.129.2.28 () Ports: 22/open/tcp//ssh///, 25/open/tcp//smtp///
```

Este formato facilita automatización, pero su estructura puede romperse si se analiza con comandos rígidos. El archivo completo siempre debe conservarse como fuente principal.

#### Formato XML `.xml`

El XML almacena los resultados con etiquetas estructuradas. Cada puerto puede incluir:

- Protocolo.
- Número.
- Estado.
- Motivo del estado, como `syn-ack`.
- Servicio asociado.
- Confianza de la detección.
- Direcciones IP y MAC.
- Tiempos y estadísticas del escaneo.

Este formato es especialmente útil cuando herramientas externas o scripts necesitan procesar resultados de manera estructurada.

#### Convertir XML a HTML

El formato XML puede transformarse en HTML para presentar los resultados de forma más clara a personas no técnicas. La herramienta indicada por el módulo es `xsltproc`:

```bash
xsltproc <archivo>.xml -o <salida>.html
```

Después se puede abrir el HTML en el navegador para revisar una presentación estructurada del escaneo.

La disponibilidad de `xsltproc` depende del sistema. Si no está instalada, puede instalarse o utilizarse otra herramienta capaz de procesar el XML según el entorno permitido.

#### Interpretación y uso de las evidencias

- El XML conserva información más estructurada que la vista resumida.
- Las razones de estado permiten verificar por qué Nmap clasificó un puerto como abierto, cerrado o filtrado.
- Guardar el comando exacto es tan importante como guardar la salida.
- Los archivos deben protegerse si contienen información sensible.
- Las rutas relativas como `scans/target` facilitan comparar laboratorios sin mezclar evidencias.

Una salida almacenada no se convierte automáticamente en evidencia profesional: para informarla deben añadirse contexto, fecha, objetivo, comando, limitaciones y explicación del resultado.

### Service Enumeration (6/12)

#### Objetivo

Determinar la aplicación y su versión con la mayor precisión posible. Una versión exacta ayuda a buscar vulnerabilidades conocidas, revisar código fuente publicado y encontrar exploits compatibles con el servicio y el sistema operativo del objetivo.

Sin embargo, la versión detectada por Nmap es una **inferencia técnica**, no una prueba automática de que exista una vulnerabilidad.

#### Estrategia de escaneo recomendada

Un enfoque práctico consiste en dividir el trabajo:

1. Realizar un escaneo inicial rápido para identificar puertos candidatos.
2. Revisar primero esos servicios para iniciar la enumeración.
3. Ejecutar, cuando corresponda, un escaneo completo de todos los puertos TCP con `-p-`.
4. Aplicar `-sV` para obtener servicios y versiones.

El escaneo completo puede tardar bastante y generar más tráfico. Eso no siempre es deseable si el objetivo tiene mecanismos de seguridad que puedan detectar o bloquear la actividad.

#### Monitorear el progreso de un escaneo

Nmap permite conocer su estado mientras se ejecuta:

| Método | Función |
|---|---|
| Barra espaciadora | Muestra de forma interactiva el progreso y una estimación de tiempo restante. |
| `--stats-every=<tiempo>` | Muestra el estado cada cierto número de segundos o minutos. |
| `-v` / `-vv` | Aumenta el detalle y muestra puertos abiertos a medida que se detectan. |

Ejemplos:

```bash
sudo nmap <IP> -p- -sV
sudo nmap <IP> -p- -sV --stats-every=5s
sudo nmap <IP> -p- -sV -v
```

- `--stats-every=5s` muestra información cada cinco segundos.
- `-v` aporta una salida más detallada.
- Ninguna de estas opciones garantiza que el resultado final sea más preciso; solo facilitan el seguimiento.

#### Interpretación de la salida de `-sV`

Una salida típica puede incluir:

```text
PORT    STATE SERVICE VERSION
25/tcp  open  smtp    Postfix smtpd
80/tcp  open  http    Apache httpd 2.4.29
```

Las columnas muestran:

- Puerto y protocolo.
- Estado.
- Nombre del servicio.
- Versión o detección estimada.
- Información adicional de sistema, producto o plataforma cuando está disponible.

Debo diferenciar entre:

- Servicio asociado al puerto.
- Servicio detectado por sondeos.
- Versión exacta.
- Rango o familia de versión.
- Distribución, sistema operativo o metadata añadida.

#### Banner grabbing

Nmap revisa primero los banners que envían los servicios. Un banner puede indicar al cliente qué servicio está usando y a veces incluye plataforma o distribución.

Ejemplo conceptual:

```text
220 <hostname> ESMTP Postfix (Ubuntu)
```

Si Nmap no puede identificar una versión únicamente con el banner, puede usar un sistema de correspondencia basado en firmas y sondeos adicionales. Esto puede aumentar la duración del escaneo.

La automatización tiene una limitación importante: **puede omitir información** si no sabe cómo interpretarla o si el servicio no responde de la forma esperada.

#### Cuando Nmap no muestra todo

Es posible que Nmap muestre el nombre del servicio, pero no todo el banner. En ese caso la revisión manual puede aportar más información.

```bash
nc -nv <IP> 25
```

En un servicio SMTP, el servidor puede responder con:

```text
220 <hostname> ESMTP Postfix (Ubuntu)
```

Esto puede revelar el hostname y la distribución aunque la salida de Nmap esté resumida.

El banner también puede:

- Llegar tarde.
- No existir.
- Estar eliminado o personalizado.
- Ser falsificado.
- Mostrar información que no representa la configuración completa del sistema.

#### Verificar tráfico con tcpdump

Para observar qué ocurre realmente durante una conexión manual, Nmap y `nc` pueden analizarse con `tcpdump`:

```bash
sudo tcpdump -i <interfaz> host <IP-local> and <IP-objetivo>
```

Al conectarse a un servicio SMTP, por ejemplo, la traza puede mostrar:

1. **SYN** enviado desde el cliente.
2. **SYN-ACK** recibido desde el servidor.
3. **ACK** que completa el three-way handshake.
4. **PSH-ACK** del servidor enviando datos, en este caso el banner.
5. **ACK** del cliente confirmando recepción.

La secuencia `PSH-ACK` indica que el servidor está empujando datos al cliente y confirmando simultáneamente que los datos requeridos fueron enviados.

### Por qué la revisión manual sigue importando

- Nmap puede resumir información valiosa.
- Una salida automatizada no sustituye interactuar con el servicio.
- El banner original puede contener más detalle que la identificación final de Nmap.
- Ver los paquetes permite confirmar que la respuesta que estoy interpretando proviene del servicio esperado.
- La combinación de salida, traza y conexión manual produce una evidencia mucho más sólida.

### Qué registro

- Comando completo de Nmap.
- Opciones `-sV`, `-v`, `--stats-every` y diagnósticas cuando apliquen.
- Salida relevante, hostname y versión estimada.
- Banner crudo obtenido con `nc` o similar.
- Conclusión separada en:

  - Servicio confirmado.
  - Versión estimada.
  - Versión con precisión limitada.
  - Hipótesis derivada.
  - Próxima comprobación.

### Errores típicos

- Afirmar una versión exacta por una salida genérica.
- Considerar que un banner identifica todo el sistema.
- Confundir familia de versión con versión precisa.
- Ignorar banners porque Nmap «ya detectó el servicio».
- Asumir que ausencia de banner significa ausencia de servicio.
- Basar vulnerabilidades y exploits solo en la cadena devuelta por `-sV`.

### Idea principal

Nmap automatiza la recolección de servicios y versiones, pero la precisión verdadera surge de combinar su salida con interacción manual, banners crudos y análisis de la respuesta. La enumeración no termina cuando aparece `VERSION`; termina cuando sé cuánto puedo confiar en ese dato.


### Nmap Scripting Engine (7/12)

#### Qué es NSE

El **Nmap Scripting Engine (NSE)** permite ejecutar scripts en Lua para interactuar con determinados servicios, obtener más información y realizar comprobaciones especializadas.

NSE no sustituye el análisis manual. Sus resultados deben interpretarse según el servicio, el contexto y el propósito de cada script.

#### Categorías principales

| Categoría | Qué busca |
|---|---|
| `auth` | Determinar credenciales o mecanismos de autenticación. |
| `broadcast` | Descubrir hosts mediante difusión de red. |
| `brute` | Intentar inicios de sesión por fuerza bruta. |
| `default` | Scripts que ejecuta `-sC`. |
| `discovery` | Evaluar servicios accesibles. |
| `dos` | Probar condiciones de denegación de servicio. |
| `exploit` | Intentar aprovechar vulnerabilidades conocidas. |
| `external` | Usar servicios externos para ampliar el análisis. |
| `fuzzer` | Enviar entradas variables para detectar comportamientos inesperados. |
| `intrusive` | Ejecutar pruebas más intrusivas. |
| `malware` | Buscar indicios de infección. |
| `safe` | Scripts defensivos que no realizan accesos intrusivos o destructivos. |
| `version` | Extender la detección de servicios y versiones. |
| `vuln` | Identificar posibles vulnerabilidades. |

#### Cómo usar scripts

Scripts por defecto:

```bash
sudo nmap <IP> -sC
```

Una categoría concreta:

```bash
sudo nmap <IP> --script <categoria>
```

Scripts específicos:

```bash
sudo nmap <IP> -p <puerto> --script <script-1>,<script-2>
```

Por ejemplo, sobre SMTP:

```bash
sudo nmap <IP> -p 25 --script banner,smtp-commands
```

La salida puede mostrar:

- Banner del servicio, incluida la distribución.
- Comandos SMTP soportados.
- Detalles que ayudan a comprender qué interacciones está permitido realizar.

La categoría `smtp-commands` puede revelar qué comandos ofrece un servidor SMTP. Esa información es útil solo si después se analiza qué permite cada comando.

#### Escaneo agresivo con `-A`

La opción `-A` combina:

- Detección de servicios con `-sV`.
- Detección de sistema operativo con `-O`.
- Traceroute con `--traceroute`.
- Scripts NSE por defecto.

```bash
sudo nmap <IP> -p <puerto> -A
```

En el ejemplo del módulo, el resultado aporta:

- Servidor web y versión.
- Tecnología o aplicación web detectada.
- Cabecera del servidor.
- Título de la página.
- Estimaciones de sistema operativo.
- Distancia de red y ruta.

#### Detección de sistema operativo

La detección de OS no es una certeza. Nmap infiere resultados a partir de patrones y condiciones de red.

En el ejemplo aparece una advertencia indicando que el resultado puede ser poco fiable porque no se encontró al menos un puerto abierto y otro cerrado en condiciones adecuadas. Esto muestra que una estimación de 96 % no significa que el sistema esté exactamente identificado.

La detección de OS es más útil cuando se interpreta junto con:

- Servicios y versiones.
- Banners.
- Cabeceras.
- Arquitectura.
- Comportamiento de red.
- Patrones del sistema observado.

#### Categoría `vuln`

La categoría `vuln` ejecuta scripts que buscan posibles vulnerabilidades y detalles adicionales del servicio:

```bash
sudo nmap <IP> -p <puerto> -sV --script vuln
```

En el ejemplo HTTP se observan resultados como:

- Rutas interesantes.
- Indicadores de versión.
- Encabezados del servidor.
- Usuarios encontrados.
- Posibles CVE asociadas a una CPE.

Esto es una **lista de posibilidades**, no una prueba concluyente. Una salida de `vuln` puede:

- Mostrar CVE antiguas que ya no apliquen.
- Depender de versiones incompletas.
- Faltar configuraciones específicas.
- Detectar indicios que requieren validación manual.
- Basarse en recursos externos o patrones no exclusivos.

Una CVE relacionada con una versión no demuestra que el objetivo sea vulnerable. Deben comprobarse parches, configuración, requisitos y evidencia real.

#### Categorías de alto impacto

No todas las categorías son equivalentes en riesgo:

- `brute` puede generar muchos intentos y activar bloqueos.
- `dos` puede interrumpir servicios y debe evitarse salvo autorización explícita.
- `exploit` intenta aprovechar vulnerabilidades, no solo enumerar.
- `intrusive` puede realizar pruebas agresivas.
- `fuzzer` puede tardar mucho y provocar comportamientos inesperados.
- `external` puede implicar consultar servicios de terceros.
- `broadcast` actúa a nivel de red y puede descubrir hosts que no correspondan al alcance.

Antes de usarlas debo conocer el efecto del script, las reglas de compromiso y el alcance. Una categoría nombrada `safe` no elimina por completo la responsabilidad de revisar lo que ejecuta.

#### Reglas de uso razonable

- Empiezo con `-sC` o scripts específicos antes de lanzar categorías amplias.
- Reviso primero qué hace cada script relevante.
- Limito el escaneo a puertos y servicios concretos.
- Documento comandos, categorías, resultados y posibles falsos positivos.
- No presento una sugerencia automática como una vulnerabilidad confirmada.
- Evito DoS salvo que esté explícitamente autorizado.
- Compruebo si una categoría usa recursos externos cuando importa privacidad o alcance.

#### Idea principal

NSE amplía lo que puedo aprender de un servicio, pero también amplía lo que puedo equivocarme si interpreto su salida sin contexto. El mejor enfoque es usar scripts específicos, revisar sus resultados y complementarlos con enumeración manual.


### Performance (8/12)

#### Objetivo

La configuración de rendimiento permite acelerar escaneos sobre redes extensas o enlaces lentos. Sin embargo, **ganar tiempo a menudo sacrifica cobertura y precisión**.

La optimización correcta no consiste en hacer todo lo más rápido posible, sino encontrar un equilibrio entre:

- Velocidad.
- Consumo de red.
- Nivel de ruido.
- Fiabilidad de los resultados.
- Riesgo de activar mecanismos de seguridad.

#### Tiempo de ida y vuelta — RTT

El **RTT** es el tiempo que tarda un paquete en ir al objetivo y volver. Si Nmap espera poco tiempo, puede concluir que no hubo respuesta aunque el paquete esté tardando más de lo previsto.

Opciones relacionadas:

| Opción | Función |
|---|---|
| `--initial-rtt-timeout <tiempo>` | Define el tiempo inicial de espera para una respuesta. |
| `--max-rtt-timeout <tiempo>` | Establece el límite máximo de espera. |
| `--min-RTT-timeout` | Ajusta el mínimo, aunque el ejemplo del módulo se centra en inicial y máximo. |

En el ejemplo, el tiempo inicial suele partir de unos 100 ms. Si se reduce demasiado, un paquete lento puede considerarse perdido.

Ejemplo conceptual:

```bash
sudo nmap <rango> -F --initial-rtt-timeout 50ms --max-rtt-timeout 100ms
```

El escaneo optimizado terminó más rápido, pero encontró menos hosts. Esto muestra que un timeout más corto puede **pasar por alto sistemas que respondieron demasiado tarde**.

#### Reintentos

Si Nmap no recibe respuesta, puede reintentar el envío para descartar pérdidas temporales.

| Opción | Función |
|---|---|
| `--max-retries <número>` | Define cuántas veces se repite un intento cuando no hay respuesta. |

El valor predeterminado indicado por el módulo es 10. Reducirlo puede acelerar el escaneo:

```bash
sudo nmap <rango> -F --max-retries 0
```

En este caso, si no hay respuesta inicial, Nmap no vuelve a probar y avanza. En el ejemplo se encontraron menos puertos abiertos que con la configuración normal. Un número menor de reintentos puede perder puertos que respondieron tarde.

#### Tasa de envío con `--min-rate`

Nmap permite intentar enviar paquetes a una velocidad mínima:

```bash
sudo nmap <rango> -F --min-rate 300
```

| Opción | Función |
|---|---|
| `--min-rate <número>` | Indica el número mínimo de paquetes por segundo que Nmap intentará mantener. |

No significa que Nmap envíe exactamente ese número ni que respete el límite de manera infalible. En redes saturadas o poco controladas, el efecto puede variar.

Esta opción es especialmente útil cuando:

- Se conoce el ancho de banda disponible.
- Los sistemas de seguridad han sido configurados para permitir la prueba.
- Se trabaja en un entorno white-box donde no se está evaluando la detección.
- Se ha confirmado que una mayor velocidad no afectará los servicios.

#### Plantillas de temporización con `-T`

Nmap incluye seis plantillas predefinidas:

| Plantilla | Nombre | Comportamiento general |
|---|---|---|
| `-T0` | `paranoid` | Muy lenta y pausada. |
| `-T1` | `sneaky` | Lenta, pensada para reducir detección. |
| `-T2` | `polite` | Menos intensa y menos ruidosa. |
| `-T3` | `normal` | Valor predeterminado. |
| `-T4` | `aggressive` | Más agresiva. |
| `-T5` | `insane` | Muy agresiva y rápida. |

Las plantillas ajustan varias opciones internas de espera, paquetes y reintentos. No son simplemente un interruptor de «más rápido» o «más sigiloso», y no garantizan resultados idénticos.

Un escaneo demasiado agresivo puede:

- Perder paquetes.
- Generar mucho ruido.
- Ser detectado por IDS/IPS.
- Provocar bloqueos temporales.
- Afectar servicios con recursos limitados.
- Mostrar resultados incompletos o imprecisos.

#### Comparación de configuraciones

Antes de optimizar, conviene:

1. Ejecutar un escaneo con valores razonables.
2. Guardar su salida completa.
3. Ejecutar el escaneo optimizado con otro nombre.
4. Comparar:

   - Hosts encontrados.
   - Puertos abiertos.
   - Estados.
   - Tiempo total.
   - Ruido y posibles bloqueos.

Ejemplo conceptual de comparación:

```bash
sudo nmap <rango> -F -oA scans/red-default
sudo nmap <rango> -F --min-rate 300 -oA scans/red-minrate
```

Si el resultado optimizado es más rápido pero muestra menos información, no se trata de una «mejora», sino de un cambio en la cobertura.

#### Cuándo usar cada enfoque

- **Escaneo inicial:** temporización normal y cobertura suficiente.
- **Red lenta o inestable:** revisar timeouts y reintentos antes que solo acelerar.
- **Red grande y controlada:** considerar `--min-rate` si hay ancho de banda y autorización.
- **Objetivo sensible:** disminuir intensidad y aumentar precisión.
- **Comparación de resultados:** conservar ambos archivos y documentar las diferencias.

#### Errores típicos

- Pensar que un escaneo más rápido siempre es mejor.
- Reducir reintentos a cero por defecto.
- Bajar demasiado el RTT inicial sin saber la latencia real.
- Usar `-T5` para compensar errores de ruta o firewall.
- No guardar la salida del escaneo original.
- Comparar solo el tiempo total sin revisar hosts y puertos perdidos.
- Asumir que `--min-rate` produce exactamente esa tasa constante.

#### Idea principal

La optimización de Nmap es una decisión de ingeniería, no una carrera. El mejor escaneo es el que produce resultados **suficientemente completos para el objetivo** sin causar efectos no autorizados.

### Firewall and IDS/IPS Evasion (9/12)

#### Firewalls, IDS y IPS

Un **firewall** es un control de seguridad que examina el tráfico de red y decide si los paquetes se permiten, descartan o bloquean según reglas configuradas.

Un **IDS** observa el tráfico buscando patrones o firmas asociadas con ataques y genera alertas para que un administrador actúe.

Un **IPS** complementa al IDS y puede tomar medidas automáticas, como bloquear conexiones, cuando detecta actividad sospechosa.

Firewalls y sistemas IDS/IPS no son iguales:

| Sistema | Función principal |
|---|---|
| Firewall | Filtra conexiones y paquetes según reglas. |
| IDS | Detecta y reporta patrones sospechosos. |
| IPS | Detecta y puede bloquear o impedir actividad automáticamente. |

#### Determinar el comportamiento del firewall

Cuando un puerto aparece como `filtered`, puede deberse a que el firewall está **descartando** o **rechazando** paquetes.

| Comportamiento | Respuesta observada |
|---|---|
| Paquete descartado | El host no responde y Nmap no recibe información suficiente. |
| Paquete rechazado | El host o dispositivo responde de forma explícita. |

Las respuestas de rechazo pueden incluir:

- `Net Unreachable`
- `Net Prohibited`
- `Host Unreachable`
- `Host Prohibited`
- `Port Unreachable`
- `Proto Unreachable`

En TCP, un rechazo puede devolver RST. En ICMP, puede aparecer un mensaje de destino inalcanzable con un tipo y código determinados.

#### Comparación entre SYN scan y ACK scan

El **SYN scan** utiliza paquetes con SYN. Normalmente:

- Puerto abierto → respuesta SYN-ACK.
- Puerto cerrado → respuesta RST.
- Sin respuesta → posible descarte por firewall.

El **ACK scan** utiliza paquetes solo con ACK. Esto puede pasar mejor por algunos firewalls porque el firewall no siempre puede saber si la conexión fue iniciada desde dentro o desde fuera.

En el ACK scan:

- Si el puerto es accesible, el host responde con RST.
- Si no llega respuesta, puede estar filtrado.
- Un puerto accesible pero sin determinación clara puede aparecer como `unfiltered`.

Ejemplo conceptual:

```bash
sudo nmap <IP> -p <puertos> -sA -Pn -n --disable-arp-ping --packet-trace
```

En la salida del módulo, el ACK scan muestra:

- `filtered` para puertos que no devuelven respuesta.
- `unfiltered` para un puerto accesible que devuelve RST.

Esto ayuda a entender mejor qué está pasando con el firewall, pero no convierte un ACK scan en una prueba de apertura de puerto.

#### Detección de IDS/IPS

Detectar IDS/IPS es más difícil que identificar reglas de firewall porque suelen funcionar como sistemas de monitoreo pasivo.

Una forma práctica es observar las consecuencias de la actividad:

- Un host o IP deja de poder alcanzar la red.
- Aparecen bloqueos temporales.
- Cambian las respuestas de los servicios.
- El administrador toma medidas contra un escaneo agresivo.

Si una prueba controlada genera una reacción de seguridad, probablemente existe monitoreo. Esto no debe interpretarse como una licencia para continuar agresivamente, sino como señal de reducir ruido y ajustar el enfoque.

#### Uso de decoys

La opción `-D` permite usar direcciones IP de distracción como origen de algunos paquetes:

```bash
sudo nmap <IP> -p <puerto> -sS -Pn -n --disable-arp-ping -D RND:5
```

| Opción | Función |
|---|---|
| `-D RND:5` | Genera cinco direcciones IP aleatorias usadas como decoys. |
| `-D <IP1>,<IP2>,...` | Permite definir decoys manualmente. |

Puntos importantes:

- La dirección real del tester aparece mezclada con las decoys.
- Los decoys deben estar activos; si no responden, pueden quedar conexiones medias abiertas y activar mecanismos de protección.
- Los paquetes falsificados pueden ser filtrados por routers o ISP.
- Esta técnica puede generar tráfico hacia terceros si no está bien controlada.
- Debe utilizarse únicamente en escenarios autorizados.

Los decoys no hacen desaparecer la dirección real de todos los registros; solo dificultan asociar todos los paquetes al mismo origen.

#### Probar reglas con otra IP de origen

También puede probarse otro origen con `-S` y forzar una interfaz con `-e`:

```bash
sudo nmap <IP> -n -Pn -p <puerto> -O -S <IP-origen> -e <interfaz>
```

| Opción | Función |
|---|---|
| `-S <IP>` | Usa la dirección IP indicada como origen. |
| `-e <interfaz>` | Envía las peticiones por la interfaz indicada. |
| `-O` | Intenta detectar el sistema operativo. |

Esto puede revelar reglas de firewall basadas en subredes o rangos. Sin embargo, usar una IP de origen no válida o no autorizada puede impedir recibir respuestas y contaminar el escaneo.

#### DNS proxying y source port

Por defecto, Nmap realiza resolución DNS inversa salvo que se desactive con `-n`. Las consultas DNS usan habitualmente UDP 53, aunque TCP 53 se está utilizando más debido a cambios como DNSSEC e IPv6.

Opciones útiles:

| Opción | Función |
|---|---|
| `--dns-server <ns>` | Usa servidores DNS concretos. |
| `--source-port 53` | Envía el escaneo desde el puerto origen 53. |

Ejemplo:

```bash
sudo nmap <IP> -p <puerto> -sS -Pn -n --disable-arp-ping --source-port 53
```

Si un firewall confía demasiado en el tráfico DNS y no filtra correctamente ese puerto, los paquetes pueden pasar cuando otros son bloqueados. En el ejemplo del módulo, un SYN scan sobre un puerto filtrado pasa a mostrar `open` al usar `--source-port 53`.

Después puede comprobarse la conexión manual:

```bash
ncat -nv --source-port 53 <IP> <puerto>
```

Si el servicio responde, se obtiene evidencia adicional de que el tráfico fue aceptado.

#### Interpretación correcta

Estas técnicas pueden ayudar a descubrir reglas mal configuradas, pero no garantizan:

- Evasión de cualquier firewall.
- Ausencia de IDS/IPS.
- Exactitud total de la detección de OS.
- Que un resultado filtrado anterior fuera realmente cerrado.
- Que el tráfico no haya sido registrado.

Un puerto que pasa a `open` tras cambiar la IP o el puerto origen sugiere una regla de confianza, no una vulnerabilidad por sí sola.

#### Precauciones

- Realizar evasión solo dentro del alcance autorizado.
- Evitar técnicas que afecten terceros.
- No usar DoS ni generar condiciones de denegación.
- Revisar el efecto real de scripts y categorías NSE.
- Guardar trazas y comparar resultados.
- Documentar qué regla o comportamiento fue identificado.
- Recordar que las protecciones también pueden bloquear y complicar la continuidad de la prueba.

#### Idea principal

La evasión no trata de «engañar cualquier sistema», sino de comprender cómo responden firewall, IDS e IPS ante diferentes paquetes, orígenes y puertos. El resultado útil no es simplemente obtener acceso, sino demostrar cómo una regla o configuración puede permitir el tráfico que pretendía bloquear.

### Firewall and IDS/IPS Evasion - Easy Lab (10/12)
COMPLETADO - práctica de evasión de firewall con escaneo discreto

### Firewall and IDS/IPS Evasion - Medium Lab (11/12)
COMPLETADO - práctica con decoys / source port

### Firewall and IDS/IPS Evasion - Hard Lab (12/12)
COMPLETADO - escenario combinado de firewall + IDS/IPS
