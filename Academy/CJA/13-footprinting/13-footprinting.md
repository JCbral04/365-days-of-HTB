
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

### Domain Information (3/21)

Capa 1 (Internet Presence) en la práctica. Toda la recolección aquí es **pasiva**: no tocamos la empresa directamente, navegamos como "clientes" o "visitantes" para no exponernos. El OSINT profundo va en el módulo *OSINT: Corporate Recon*.

#### Punto de partida: el sitio web principal

- Antes de herramientas, **leer** el sitio de la empresa: qué servicios ofrece (dev de apps, IoT, hosting, data science, etc.)
- Si un servicio no se conoce, toca estudiarlo: qué actividades implica y qué oportunidades ofrece
- Combinación de principios 1 y 2 de enumeración: vemos los servicios pero **no su funcionalidad**; hay que tomar la **visión del desarrollador** (qué tecnologías requiere cada servicio para existir) para entender la infra detrás

#### SSL certificates → subdominios

- El certificado SSL del sitio principal suele incluir **más de un dominio/subdominio** (SAN) → subdominios probablemente activos
- Vista previa del certificado en el navegador o con herramientas online

#### crt.sh (Certificate Transparency)

- Los logs de Certificate Transparency (RFC 6962) registran **todos** los certificados emitidos por las CA, audit-proof, para detectar certificados falsos/maliciosos
- Proveedores como Let's Encrypt comparten sus certificados con crt.sh
- Buscar subdominios de un dominio:

```bash
curl -s https://crt.sh/\?q\=<dominio>\&output\=json | jq .
```

- Filtrar subdominios únicos:

```bash
curl -s https://crt.sh/\?q\=<dominio>\&output\=json | jq . | grep name | cut -d":" -f2 | grep -v "CN=" | cut -d'"' -f2 | awk '{gsub(/\\n/,"\n");}1;' | sort -u
```

#### Filtrar hosts de la propia empresa

- Importante: **no podemos testear hosts de terceros sin permiso** (ej. bucket S3 de AWS) → solo hosts hosted por la empresa
- Resolver subdominios y quedarse solo con los de la compañía:

```bash
for i in $(cat subdomainlist); do host $i | grep "has address" | grep <dominio> | cut -d" " -f1,4; done
```

#### Shodan

- Busca dispositivos/sistemas permanentemente conectados (IoT): escanea puertos TCP/IP abiertos y filtra por criterios
- Encuentra cámaras, servidores, smart home, controladores industriales, semáforos, componentes de red
- Pasar la lista de IPs por Shodan (requiere API key):

```bash
for i in $(cat subdomainlist); do host $i | grep "has address" | grep <dominio> | cut -d" " -f4 >> ip-addresses.txt; done
for i in $(cat ip-addresses.txt); do shodan host $i; done
```

- El output muestra: ciudad/país, organización, puertos abiertos con servicio y versión, versiones SSL, parámetros Diffie-Hellman
- IPs interesantes quedan anotadas para **investigación activa posterior**

#### DNS records (`dig any`)

```bash
dig any <dominio>
```

| Registro | Qué revela |
|---|---|
| A | IP del (sub)dominio |
| MX | Servidor de correo → quién gestiona el email (si es Google, se anota y se salta) |
| NS | Name servers → identifica el hosting provider |
| TXT | Claves de verificación de terceros + SPF/DMARC/DKIM (origen de emails) |
| SOA | Info del DNS primario |

#### Lo que los TXT records delatan (terceros detrás)

| Evidencia en TXT | Qué implica |
|---|---|
| `atlassian-domain-verification` | Usan Atlassian (dev/colaboración) → probar la plataforma gratis para conocerla |
| `google-site-verification` (x3) | Gestión con Google → posibles GDrive abiertos por link |
| `logmein-verification-code` | Gestión centralizada de acceso remoto → si se compromete (ej. reúso de password), acceso total a todos los sistemas |
| `v=spf1 include:mailgun.org ...` | Mailgun → APIs de email, SMTP relays, webhooks → ojo a APIs testeables (IDOR, SSRF, POST/PUT) |
| `include:spf.protection.outlook.com` | Office 365 → OneDrive, Azure blob/file storage (interesante: Azure file storage usa SMB) |
| `MS=ms...` (INWX) | Proveedor de dominios; el valor suele parecerse al **username/ID** de la plataforma de gestión |
| IPs en el SPF (`ip4:...`) | Rango interno expuesto |

#### Lección clave

Los registros DNS parecen aburridos a primera vista, pero detrás hay un **mapa de proveedores y tecnologías** que la empresa usa: cada uno es una superficie de ataque potencial y una pista de cómo está estructurada internamente.


### Cloud Resources (4/21)

#### Por qué importa

- AWS, GCP y Azure son componentes esenciales hoy: las empresas quieren trabajar desde cualquier lugar y necesitan un punto central de gestión
- Los proveedores aseguran **su** infraestructura, pero la **configuración que hacen los admins de la empresa** puede volver los recursos vulnerables
- Empieza por los storages mal configurados: **S3 buckets (AWS)**, **blobs (Azure)**, **cloud storage (GCP)** → accesibles sin autenticación si están mal configurados
- A menudo el storage cloud aparece en el **DNS** porque los empleados lo agregan para administrarlo más fácil

#### Cómo encontrar cloud storage

**1. Google Dorks**

```
intext:<empresa> inurl:amazonaws.com
intext:<empresa> inurl:blob.core.windows.net
```

- Los resultados suelen contener PDFs, y también documentos de texto, presentaciones, código, etc.

**2. Código fuente del sitio web**

- El HTML suele cargar imágenes, JS o CSS desde el storage cloud (dns-prefetch/preconnect) → revela el dominio del bucket/blob

**3. domain.glass**

- Info de infra del dominio; de paso revela si está detrás de **Cloudflare** (medida de seguridad → anotar para la capa 2, Gateway)

**4. GrayHatWarfare**

- Buscador de cloud storage (AWS, Azure, GCP): descubre buckets, filtra por formato de archivo
- Permite explorar **pasivamente** qué archivos hay dentro

**5. Abreviaciones del nombre de la empresa**

- Muchas compañías usan abreviaciones internas en su infra → buscar esos términos también descubre storages nuevos

#### El impacto real

- Errores de empleados sobrecargados/presionados pueden ser fatales: **claves SSH privadas (`id_rsa`) filtradas** en buckets públicos
- Quien descarga la clave privada puede entrar a una o más máquinas de la empresa **sin password**
- Lección: un solo archivo mal expuesto en la nube puede comprometer toda la red interna

### Staff (5/21)

#### Qué revela el personal

- Identificar empleados en redes sociales muestra la infraestructura y composición de los equipos
- Permite deducir: tecnologías, lenguajes de programación y aplicaciones que usa la empresa
- Los posts y material compartido indican en qué está trabajando cada persona y qué considera importante

#### Fuentes

- **LinkedIn / Xing**: perfiles, habilidades, historial profesional
- **Ofertas de trabajo**: un filtro de tecnologías directo de la propia empresa

#### Las job posts como filtrón

De una sola oferta se extrae:
- **Lenguajes**: Java, C#, C++, Python, Ruby, PHP, Perl
- **Bases de datos**: PostgreSQL, MySQL, Oracle
- **Frameworks web**: Flask, Django, ASP.NET, Spring
- **APIs REST**, Git/SVN/Perforce
- **Atlassian Suite** (Confluence, Jira, Bitbucket) → posibles recursos accesibles
- Docker, Kubernetes, Redis...

#### El perfil del empleado

- La gente muestra sus skills públicamente para conseguir contactos/trabajo → comparte qué sabe
- Si sabemos que usan Flask/Django → buscar "Django security misconfigurations" → repositorios como OWASP Top 10 for Django
- Las **best practices** dicen qué buscar: muchos las siguen ciegamente e incluso nombran archivos como indican las guías

#### El doble filo para el empleado

- Mostrar proyectos ayuda profesionalmente, pero puede revelar:
  - **Email personal** en algún archivo
  - **JWT hardcodeado** en la aplicación web

#### Búsqueda eficiente en LinkedIn

- LinkedIn filtra por: conexiones, ubicación, empresa, escuela, industria, idioma, cargo, etc.
- **Mientras más filtros, menos resultados** → pensar primero el propósito de la búsqueda
- Objetivo: encontrar empleados **técnicos** (dev y seguridad) → del área de seguridad se deduce qué **medidas de seguridad** tiene la empresa

### FTP (6/21)

#### Protocolo

- Uno de los protocolos más antiguos de internet; capa de aplicación del stack TCP/IP (misma capa que HTTP/POP)
- Usa **dos canales**:
  - **Control**: TCP **21** → el cliente envía comandos, el servidor responde con códigos de estado
  - **Datos**: TCP **20** → solo transmisión de datos; si la conexión se rompe, la transferencia puede **reanudarse** al restablecer contacto
- **Activo vs pasivo**:
  - **Activo**: el cliente abre el 21 y le dice por qué puerto local recibe la respuesta → si hay firewall delante del cliente, el servidor no puede responder (conexiones entrantes bloqueadas)
  - **Pasivo**: el **servidor** anuncia un puerto y el **cliente** inicia el canal de datos → el firewall no bloquea (conexión sale del cliente)
- Protocolo **en claro**: puede sniffearse si las condiciones de red lo permiten → normalmente requiere credenciales, salvo **FTP anónimo**

#### TFTP (Trivial FTP)

- Más simple que FTP: **sin autenticación de usuario**, sin login con password
- Usa **UDP** en vez de TCP → protocolo no fiable, con recuperación en la capa de aplicación
- El acceso lo limitan solo los permisos de lectura/escritura del archivo en el SO → opera solo con archivos compartidos globalmente
- Por la falta de seguridad: **solo en redes locales protegidas**

Comandos TFTP: `connect`, `get`, `put`, `quit`, `status`, `verbose` → **no tiene listado de directorios**

#### vsFTPd — configuración por defecto

- El servidor FTP más usado en Linux; config en `/etc/vsftpd.conf`
- Recomendado: instalarlo en una VM y revisar la config a fondo (el archivo no incluye todas las opciones → el resto en el man)
- Config relevante:

| Setting | Descripción |
|---|---|
| `listen=NO` | ¿inetd o daemon standalone? |
| `anonymous_enable=NO` | ¿login anónimo? |
| `local_enable=YES` | ¿usuarios locales pueden loguear? |
| `write_enable=YES` | ¿comandos de escritura (STOR, DELE, MKD...)? |
| `ssl_enable=NO` | ¿SSL/TLS? (por defecto desactivado → tráfico en claro) |
| `chroot_local_user=YES` | ¿encerrar usuarios locales en su home? |
| `hide_ids=YES` | IDs mostrados como "ftp" en listados |
| `ls_recurse_enable=YES` | ¿permitir `ls -R` recursivo? |

- `/etc/ftpusers`: lista de usuarios **denegados** al FTP aunque existan en el sistema

#### Dangerous settings (anonymous)

| Setting | Riesgo |
|---|---|
| `anonymous_enable=YES` | login anónimo permitido |
| `anon_upload_enable=YES` | anónimo puede subir archivos |
| `anon_mkdir_write_enable=YES` | anónimo puede crear directorios |
| `no_anon_password=YES` | no pide password siquiera |
| `anon_root=/home/user/ftp` | raíz del anónimo |
| `write_enable=YES` | habilita comandos de escritura |

#### Login anónimo y enumeración

```bash
ftp <IP>
# user: anonymous
# banner 220 → suele revelar descripción y versión del servicio
ftp> status   # overview de la sesión
ftp> debug    # más verbosidad
ftp> trace    # traza de paquetes
ftp> ls -R    # listado recursivo (si ls_recurse_enable=YES)
```

- Aunque no se puedan **descargar** archivos, el **listado** solo ya genera ideas e información
- `hide_ids=YES` oculta owner real de los archivos → evita revelar nombres de usuario locales (con usernames reales se podría brute-forcear FTP/SSH)
- `ls_recurse_enable=YES` → mejor visión de la estructura de una vez

#### Descargas y subidas

```bash
ftp> get Important\ Notes.txt          # descargar uno
ftp> put testupload.txt               # subir uno

# descargar TODO lo accesible de una vez (¡puede levantar alarmas!)
wget -m --no-passive ftp://anonymous:anonymous@<IP>
# crea un directorio con la IP y guarda la estructura ahí
```

- Subir archivos a un FTP sincronizado con un web server aumenta mucho la probabilidad de **reverse shell** (web shell → ejecución de comandos internos → posible escalada)
- Los "servidores que los admins creen indescubribles" suelen tener los errores de configuración: se asume que lo interno no es accesible → hardening descuidado
- Los **logs del FTP** también pueden ser vector de ataque → hasta RCE (vale para todos los servicios detectados en enumeración)

#### Footprinting con Nmap/NSE

```bash
sudo nmap --script-updatedb                          # actualizar la DB de scripts
find / -type f -name ftp* 2>/dev/null | grep scripts # dónde están los scripts

sudo nmap -sV -p21 -sC -A <IP>
```

- Scripts FTP relevantes: `ftp-anon` (¿acceso anónimo? lista el root), `ftp-syst` (ejecuta STAT → estado y **versión** del servidor), `ftp-brute`, `ftp-bounce`, `ftp-vsftpd-backdoor`, `ftp-proftpd-backdoor`, `ftp-vuln-cve2010-4221`, `ftp-libopie`
- `-sC` ejecuta los scripts marcados por defecto según fingerprint del servicio
- `--script-trace`: ver en red qué comandos envía Nmap, qué puertos usa y qué responde el servidor

#### Interacción con el servicio

```bash
nc -nv <IP> 21
telnet <IP> 21

# si el FTP usa TLS/SSL:
openssl s_client -connect <IP>:21 -starttls ftp
```

- Con `openssl s_client` se ve el **certificado SSL**: hostname (ej. `master.inlanefreight.htb`), organización, OU, **email de admin** → incluso ubicaciones específicas si la empresa tiene varias sedes
