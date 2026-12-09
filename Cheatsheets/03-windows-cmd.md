

## 1. Ayuda, historial y navegación

|Comando|Qué hace|
|---|---|
|`help`|Lista comandos internos de CMD|
|`help <comando>`|Muestra ayuda de un comando interno especifico|
|`<comando> /?`|Ayuda de comandos externos o con sintaxis específica|
|`cls`|Limpia la pantalla sin borrar el historial|
|`cd`|Muestra el directorio actual|
|`cd <ruta>`|Cambia de directorio|
|`cd ..`|Sube un nivel|
|`dir`|Lista archivos y carpetas|
|`dir /a`|Incluye archivos ocultos y de sistema|
|`dir /a:h`|Muestra archivos ocultos|
|`tree <ruta> /f`|Muestra árbol de directorios incluyendo archivos|
|`doskey /history`|Muestra el historial de la sesión actual|

**Historial:** ↑/↓ navegan · F3 repite el último comando · F7 abre el historial interactivo · Ctrl+C interrumpe el proceso.

## 2. Directorios y archivos

|Comando|Qué hace|
|---|---|
|`md <carpeta>` / `mkdir <carpeta>`|Crea una carpeta|
|`rd <carpeta>` / `rmdir <carpeta>`|Elimina una carpeta vacía|
|`rd /s <carpeta>`|Elimina la carpeta y todo su contenido|
|`copy <origen> <destino>`|Copia archivos|
|`move <origen> <destino>`|Mueve o renombra archivos y carpetas|
|`ren <origen> <nuevo-nombre>`|Renombra|
|`del <archivo>` / `erase <archivo>`|Elimina archivos|
|`del /f <archivo>`|Fuerza el borrado de archivos de solo lectura|
|`del /s <patrón>`|Busca también en subdirectorios|
|`del /q <archivo>`|No pide confirmación|
|`type <archivo>`|Muestra el contenido de un archivo|
|`more <archivo>`|Muestra contenido paginado|
|`echo texto > archivo`|Crea o sobrescribe un archivo|
|`echo texto >> archivo`|Agrega contenido al final|
|`fsutil file createNew <archivo> <bytes>`|Crea un archivo del tamaño indicado|

## 3. Copias robustas con Robocopy

|Comando|Qué hace|
|---|---|
|`robocopy <origen> <destino>`|Copia contenido entre directorios|
|`robocopy <origen> <destino> /e`|Incluye subdirectorios, incluso vacíos|
|`robocopy <origen> <destino> /l`|Simula la operación sin copiar ni borrar|
|`robocopy <origen> <destino> /mir`|Crea un espejo del origen|

OJO `/MIR` también **elimina del destino lo que no exista en el origen**. Probar primero con `/L`.

## 4. Búsqueda, filtrado y comparación

|Comando|Qué hace|
|---|---|
|`where <programa>`|Localiza un ejecutable en el PATH|
|`where /r <ruta> <patrón>`|Busca recursivamente; admite wildcards|
|`find "texto" <archivo>`|Busca una cadena exacta|
|`find /i "texto" <archivo>`|Ignora mayúsculas y minúsculas|
|`find /n "texto" <archivo>`|Incluye números de línea|
|`find /v "texto" <archivo>`|Muestra líneas que NO contienen el texto|
|`findstr /i "patrón" <archivo>`|Búsqueda más flexible; soporta expresiones regulares|
|`sort <archivo>`|Ordena líneas alfabéticamente|
|`sort <archivo> /unique`|Ordena y elimina duplicados|
|`comp <archivo1> <archivo2>`|Compara byte por byte|
|`fc <archivo1> <archivo2>`|Compara texto línea por línea|
|`fc /n <archivo1> <archivo2>`|Incluye números de línea|

`find` no soporta wildcards ni regex como `findstr`.

## 5. Pipes, redirección y encadenamiento

|Símbolo|Qué hace|
|---|---|
|`>`|Redirige salida y sobrescribe|
|`>>`|Redirige salida y agrega|
|`<`|Usa un archivo como entrada|
|`\|`|Pasa la salida de un comando a otro|
|`A & B`|Ejecuta A y luego B, sin importar el resultado|
|`A && B`|Ejecuta B solo si A tuvo éxito|
|`A \|\| B`|Ejecuta B solo si A falló|

Ejemplo: `ipconfig /all | find /i "IPv4"`.

## 6. Enumeración del sistema y usuario actual

|Comando|Qué muestra|
|---|---|
|`hostname`|Nombre del host|
|`ver`|Versión del sistema operativo|
|`systeminfo`|OS, build, dominio, hotfixes y configuración general|
|`whoami`|Cuenta actual en formato `HOST\usuario` o `DOMINIO\usuario`|
|`whoami /priv`|Privilegios de la cuenta y su estado|
|`whoami /groups`|Grupos a los que pertenece|
|`whoami /all`|Información completa del usuario actual|

Para una primera enumeración: `systeminfo` → `whoami /all` → `ipconfig /all`.

## 7. Variables de entorno

|Comando|Qué hace|
|---|---|
|`set`|Lista variables del proceso actual|
|`echo %NOMBRE%`|Muestra el valor de una variable|
|`set NOMBRE=valor`|Crea o modifica una variable solo para la sesión actual|
|`setx NOMBRE valor`|Guarda una variable persistentemente|
|`setx NOMBRE ""`|Asigna un valor vacío|

|Variable|Información|
|---|---|
|`%USERPROFILE%`|Perfil del usuario actual|
|`%SYSTEMROOT%`|Directorio de Windows|
|`%TEMP%`|Temporal del usuario|
|`%SYSTEMROOT%\Temp`|Temporal del sistema|
|`%PUBLIC%`|Carpeta pública compartida|
|`%LOGONSERVER%`|Servidor que procesó el logon|
|`%PATH%`|Rutas donde se buscan ejecutables|
|`%ProgramFiles(x86)%`|Programas de 32 bits; indica un sistema de 64 bits|

`setx` no actualiza la consola ya abierta: normalmente se ve en una sesión nueva.

## 8. Usuarios, grupos y recursos compartidos

|Comando|Qué hace|
|---|---|
|`net user`|Lista usuarios locales|
|`net user <usuario>`|Muestra detalles de una cuenta local|
|`net localgroup`|Lista grupos locales|
|`net localgroup <grupo>`|Muestra miembros de un grupo local|
|`net group`|Consulta grupos de dominio; normalmente contra un DC|
|`net share`|Lista recursos compartidos del host|
|`net view`|Muestra recursos conocidos de la red|

Shares administrativos habituales: `C$`, `ADMIN$` e `IPC$`.

## 9. Red

|Comando|Qué hace|
|---|---|
|`ipconfig`|IP, máscara y gateway por adaptador|
|`ipconfig /all`|Configuración completa: MAC, DHCP, DNS y más|
|`arp -a`|Caché ARP: vecinos con los que el host se comunicó|
|`netstat -an`|Conexiones y puertos en formato numérico|
|`nslookup <host>`|Consulta DNS|
|`ping <host>`|Prueba conectividad ICMP|
|`route print`|Muestra tabla de rutas|

Varias interfaces con redes distintas pueden indicar un host **dual-homed**, relevante para segmentación y pivoting.

## 10. Servicios y procesos

|Comando|Qué hace|
|---|---|
|`sc query <servicio>`|Consulta el estado de un servicio|
|`sc qc <servicio>`|Muestra su configuración y binario|
|`sc query type= service state= all`|Enumera servicios, incluidos los detenidos|
|`sc start <servicio>`|Inicia un servicio|
|`sc stop <servicio>`|Detiene un servicio|
|`sc config <servicio> start= disabled`|Deshabilita su inicio|
|`sc config <servicio> start= auto`|Configura inicio automático|
|`tasklist`|Lista procesos|
|`tasklist /svc`|Relaciona procesos con los servicios que alojan|
|`net start`|Lista servicios activos|

 En `sc`, el espacio después de `=` importa: `type= service`, no `type=service`.

Los cambios de configuración pueden persistir tras reiniciar. No todos los servicios protegidos pueden detenerse ni siquiera como administrador.

## 11. Tareas programadas

|Comando|Qué hace|
|---|---|
|`schtasks /query`|Lista tareas|
|`schtasks /query /v /fo list`|Lista tareas con detalles|
|`schtasks /query /tn "<nombre>" /v /fo list`|Detalla una tarea concreta|
|`schtasks /run /tn "<nombre>"`|Ejecuta una tarea inmediatamente|
|`schtasks /change /tn "<nombre>" /disable`|Deshabilita una tarea|
|`schtasks /change /tn "<nombre>" /enable`|La habilita|
|`schtasks /delete /tn "<nombre>"`|Elimina una tarea|

Revisar especialmente: acción ejecutada, trigger, cuenta `Run As User`, autor y estado.

## 12. Registry

|Comando|Qué hace|
|---|---|
|`reg query "<ruta>"`|Consulta una key y sus valores|
|`reg query "<ruta>" /v <valor>`|Consulta un valor específico|
|`reg query "<ruta>" /s`|Consulta recursivamente|
|`reg query HKCU /f "Password" /t REG_SZ /s /k`|Busca un patrón en nombres de keys|
|`reg add "<ruta>" /v <valor> /t REG_SZ /d "<dato>" /f`|Crea o modifica un valor|
|`reg delete "<ruta>" /v <valor> /f`|Elimina un valor|

Claves a auditar: `Run` y `RunOnce` bajo `HKCU` y `HKLM` en `Software\Microsoft\Windows\CurrentVersion`.

## 13. Permisos NTFS

|Comando|Qué hace|
|---|---|
|`icacls <ruta>`|Muestra ACLs de un archivo o directorio|
|`icacls <ruta> /grant <usuario>:R`|Concede lectura|
|`icacls <ruta> /grant <usuario>:(OI)(CI)(M)`|Concede Modify con herencia|
|`icacls <ruta> /remove <usuario>`|Elimina entradas del usuario|

|Flag|Significado|
|---|---|
|`OI`|Los archivos hijos heredan|
|`CI`|Las subcarpetas heredan|
|`IO`|Solo aplica a objetos hijos|
|`I`|Permiso heredado del padre|
|`F`|Full Control|
|`M`|Modify|
|`RX`|Read and Execute|

## 14. Event Logs

|Comando|Qué hace|
|---|---|
|`wevtutil el`|Enumera logs disponibles|
|`wevtutil gl <log>`|Muestra configuración del log|
|`wevtutil gli <log>`|Muestra estado y número de registros|
|`wevtutil qe <log> /c:5 /rd:true /f:text`|Muestra los cinco eventos más recientes|
|`wevtutil epl <log> <archivo.evtx>`|Exporta un log para análisis offline|

Event IDs iniciales: **4624** logon exitoso · **4625** logon fallido · **4672** privilegios especiales asignados.

## Notas de uso

- Enumerar antes de modificar: cada cambio innecesario genera ruido y puede romper el host.
- `net *`, cambios de servicios, tareas y Registry pueden quedar registrados.
- `robocopy /mir`, `rd /s`, `del /q` y modificaciones del Registry merecen doble verificación.
- WMIC está deprecado; puede seguir disponible, pero no conviene depender de él.
- El historial de CMD normalmente desaparece al cerrar la sesión.
