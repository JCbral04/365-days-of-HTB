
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

