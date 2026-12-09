
## 1. Ayuda y descubrimiento

|Comando|Qué hace|
|---|---|
|`Get-Help <cmdlet>`|Ayuda básica|
|`Get-Help <cmdlet> -Examples`|Ejemplos de uso|
|`Get-Help <cmdlet> -Full`|Ayuda completa|
|`Get-Help <cmdlet> -Online`|Documentación de Microsoft|
|`Update-Help`|Descarga archivos de ayuda; normalmente como admin|
|`Get-Command`|Lista comandos disponibles|
|`Get-Command -Verb Get`|Busca por verbo|
|`Get-Command -Noun *Service*`|Busca por sustantivo|
|`Get-Command *user*`|Búsqueda con wildcard|
|`<comando> \| Get-Member`|Muestra propiedades y métodos del objeto|
|`Get-Alias`|Lista aliases|
|`Get-History`|Historial de la sesión actual|

Historial persistente de PSReadLine:

```powershell
(Get-PSReadLineOption).HistorySavePath
Get-Content (Get-PSReadLineOption).HistorySavePath
```

Puede contener información sensible; revisarlo también es una tarea de auditoría.

## 2. Navegación y archivos

|Cmdlet|Aliases frecuentes|Qué hace|
|---|---|---|
|`Get-Location`|`pwd`, `gl`|Directorio actual|
|`Set-Location <ruta>`|`cd`, `sl`|Cambia de directorio|
|`Get-ChildItem`|`ls`, `dir`, `gci`|Lista contenido|
|`Get-ChildItem -Hidden`|—|Incluye elementos ocultos|
|`Get-ChildItem -Recurse -File`|—|Lista archivos recursivamente|
|`Get-Item <ruta>`|`gi`|Obtiene un objeto|
|`New-Item <ruta> -ItemType Directory`|`mkdir`|Crea carpeta|
|`New-Item <ruta> -ItemType File`|`ni`|Crea archivo|
|`Copy-Item <origen> <destino>`|`cp`|Copia|
|`Rename-Item <ruta> -NewName <nombre>`|`ren`|Renombra|
|`Remove-Item <ruta>`|`rm`, `del`|Elimina|
|`Get-Content <archivo>`|`cat`, `type`, `gc`|Lee contenido|
|`Add-Content <archivo> <texto>`|`ac`|Agrega contenido|
|`Set-Content <archivo> <texto>`|`sc`|Sobrescribe contenido|
|`Clear-Content <archivo>`|`clc`|Vacía el archivo sin eliminarlo|
|`Compare-Object <obj1> <obj2>`|`diff`|Compara objetos|

Renombrado masivo:

```powershell
Get-ChildItem -Filter *.txt | Rename-Item -NewName {$_.Name -replace '\.txt$','.md'}
```

## 3. Pipeline: seleccionar, filtrar y agrupar

|Cmdlet|Qué hace|
|---|---|
|`Select-Object Name,Status`|Selecciona propiedades|
|`Select-Object -First 5`|Primeros cinco objetos|
|`Select-Object -ExpandProperty Message`|Extrae el contenido de una propiedad|
|`Where-Object {$_.Status -eq 'Running'}`|Filtra objetos|
|`Sort-Object Name`|Ordena por propiedad|
|`Sort-Object Count -Descending`|Orden descendente|
|`Group-Object Status`|Agrupa y cuenta|
|`Measure-Object`|Cuenta objetos|
|`ForEach-Object {$_.Name}`|Ejecuta una acción por cada objeto|
|`Select-String -Pattern 'password','token'`|Busca texto o regex|

|Operador|Uso|
|---|---|
|`-eq` / `-ne`|Igual / distinto; case-insensitive por defecto|
|`-ceq`|Comparación case-sensitive|
|`-gt` / `-lt`|Mayor / menor|
|`-like '*texto*'`|Wildcards|
|`-match 'regex'`|Expresión regular|
|`-contains`|Comprueba si una colección contiene un valor|
|`-and` / `-or`|Combina condiciones|
|`-not`|Negación booleana|

Ejemplo:

```powershell
Get-Service |
    Where-Object {$_.DisplayName -like '*Defender*'} |
    Select-Object Name,DisplayName,Status,StartType
```

## 4. Búsqueda de archivos y contenido

```powershell
Get-ChildItem -Path C:\Users\<usuario> -File -Recurse -ErrorAction SilentlyContinue |
    Where-Object {$_.Extension -in '.txt','.csv','.ps1','.xml','.config'} |
    Select-String -Pattern 'password','credential','username','token'
```

- `-ErrorAction SilentlyContinue` evita que los errores interrumpan la búsqueda; **no concede permisos**.
- Revisar también AppData, carpetas ocultas, historial y tareas programadas según autorización.
- `Get-Clipboard` muestra el contenido actual del portapapeles.

## 5. Información del sistema

|Comando|Qué muestra|
|---|---|
|`Get-ComputerInfo`|Información general del sistema|
|`Get-CimInstance Win32_OperatingSystem`|Nombre, versión y build del OS|
|`Get-CimInstance Win32_Process`|Procesos mediante CIM|
|`Get-CimInstance Win32_Service`|Servicios mediante CIM|
|`Get-CimInstance Win32_Bios`|Información de BIOS/firmware|
|`Get-Process`|Procesos actuales|
|`Get-MpComputerStatus`|Estado de Microsoft Defender|

`Get-WmiObject` aparece en sistemas y material legacy; para trabajo nuevo se prefiere `Get-CimInstance`.

## 6. Usuarios y grupos locales

|Comando|Qué hace|
|---|---|
|`Get-LocalUser`|Lista usuarios locales|
|`Get-LocalUser -Name <usuario>`|Detalla una cuenta|
|`New-LocalUser -Name <usuario> -NoPassword`|Crea una cuenta local|
|`Set-LocalUser -Name <usuario> -Description "<texto>"`|Modifica atributos|
|`Get-LocalGroup`|Lista grupos locales|
|`Get-LocalGroupMember -Group <grupo>`|Lista miembros|
|`Add-LocalGroupMember -Group <grupo> -Member <usuario>`|Agrega un miembro|

Captura segura de una contraseña para una operación administrativa autorizada:

powershell

```powershell
$Password = Read-Host -AsSecureString
```

## 7. Active Directory

Requiere el módulo `ActiveDirectory`, normalmente instalado mediante RSAT:
```powershell
Get-Module -Name ActiveDirectory -ListAvailable
Import-Module ActiveDirectory
```

|Comando|Qué hace|
|---|---|
|`Get-ADUser -Filter *`|Enumera usuarios del dominio|
|`Get-ADUser -Identity <usuario>`|Consulta una cuenta|
|`Get-ADUser -Filter {Surname -eq '<apellido>'}`|Filtra por atributo|
|`Get-ADUser -Identity <usuario> -Properties *`|Incluye todas las propiedades|
|`Set-ADUser -Identity <usuario> -Description "<texto>"`|Modifica atributos|
|`Get-ADGroup -Filter *`|Enumera grupos|
|`Get-ADGroupMember -Identity <grupo>`|Lista miembros|

Atributos útiles: `Name`, `SamAccountName`, `Enabled`, `DistinguishedName`, `GivenName`, `Surname`.
`Get-ADUser` realiza la búsqueda; `Select-Object` solamente selecciona qué columnas mostrar.

## 8. Servicios

|Comando|Qué hace|
|---|---|
|`Get-Service`|Lista servicios|
|`Get-Service -Name <nombre>`|Consulta por Name|
|`Start-Service -Name <nombre>`|Inicia|
|`Stop-Service -Name <nombre>`|Detiene|
|`Restart-Service -Name <nombre>`|Reinicia|
|`Set-Service -Name <nombre> -StartupType Disabled`|Deshabilita el inicio|
|`Set-Service -Name <nombre> -StartupType Automatic`|Inicio automático|

Usar `Name` para estos cmdlets, no necesariamente `DisplayName`.

`Remove-Service` está disponible en PowerShell 7; en Windows PowerShell 5.1 se utiliza `sc.exe`.

## 9. Registry

|Comando|Qué hace|
|---|---|
|`Get-ChildItem -Path HKLM:\<ruta>`|Lista subkeys|
|`Get-ItemProperty -Path HKCU:\<ruta>`|Muestra valores y datos|
|`New-Item -Path HKCU:\<ruta>`|Crea una key|
|`New-ItemProperty -Path <ruta> -Name <valor> -PropertyType String -Value <dato>`|Crea un valor|
|`Set-ItemProperty -Path <ruta> -Name <valor> -Value <dato>`|Modifica un valor|
|`Remove-ItemProperty -Path <ruta> -Name <valor>`|Elimina un valor|

Auditoría de programas de inicio:

```powershell
Get-ItemProperty 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Run'
Get-ItemProperty 'HKLM:\Software\Microsoft\Windows\CurrentVersion\Run'
Get-ItemProperty 'HKCU:\Software\Microsoft\Windows\CurrentVersion\RunOnce'
```

Modificar o borrar Registry sin conocer la función de una entrada puede dejar el sistema inestable.

## 10. Event Logs

|Comando|Qué hace|
|---|---|
|`Get-WinEvent -ListLog *`|Lista logs y cantidad de registros|
|`Get-WinEvent -ListLog Security`|Información del log Security|
|`Get-WinEvent -LogName Security -MaxEvents 5`|Últimos cinco eventos|
|`Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4625}`|Filtra logons fallidos|
|`Get-WinEvent -FilterHashtable @{LogName='System'; Level=1}`|Eventos críticos|

Lectura completa de eventos:

```powershell
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4625} -MaxEvents 10 |
    Select-Object TimeCreated,Id,LevelDisplayName,Message
```

Filtrado posterior por fecha:

```powershell
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4625} |
    Where-Object {$_.TimeCreated -gt (Get-Date).AddDays(-1)}
```

IDs iniciales: **4624** logon exitoso · **4625** logon fallido.

## 11. Red

|Comando|Qué hace|
|---|---|
|`Get-NetIPInterface`|Configuración de interfaces|
|`Get-NetIPAddress`|Direcciones IP|
|`Get-NetNeighbor`|Vecinos; equivalente conceptual a ARP|
|`Get-NetRoute`|Tabla de rutas|
|`Test-NetConnection <host>`|Diagnóstico de conectividad|
|`Test-NetConnection <host> -Port 445`|Prueba un puerto TCP|
|`Test-WSMan -ComputerName <host>`|Comprueba WinRM|
|`Get-NetAdapter`|Lista adaptadores|
|`Restart-NetAdapter -Name <nombre>`|Reinicia un adaptador|

Acceso remoto:

```powershell
Enter-PSSession -ComputerName <host> -Credential <usuario>
Invoke-Command -ComputerName <host> -ScriptBlock {Get-Service}
Invoke-Command -ComputerName <host1>,<host2> -ScriptBlock {hostname}
```

WinRM usa normalmente **5985/HTTP** y **5986/HTTPS**.

## 12. Web y descargas

|Comando|Qué hace|
|---|---|
|`Invoke-WebRequest -Uri <url>`|Realiza una petición web|
|`Invoke-WebRequest -Uri <url> -Method Get`|GET explícito|
|`Invoke-WebRequest -Uri <url> -OutFile <archivo>`|Descarga un archivo|
|`Invoke-WebRequest -Uri <url> -UseBasicParsing`|Evita el parser HTML completo|

Propiedades útiles de la respuesta: `StatusCode`, `Headers`, `Content`, `RawContent`, `Links`, `Images` y `Forms`.

Fallback con .NET:
```powershell
(New-Object Net.WebClient).DownloadFile('<url>','<archivo-destino>')
```
En Windows PowerShell, los aliases `curl` y `wget` pueden apuntar a `Invoke-WebRequest`; no equivalen exactamente a los binarios de Linux.

## 13. Módulos y ejecución de scripts

|Comando|Qué hace|
|---|---|
|`Get-Module`|Módulos cargados|
|`Get-Module -ListAvailable`|Módulos instalados|
|`Import-Module <ruta>`|Carga un módulo|
|`Get-Command -Module <nombre>`|Comandos exportados por un módulo|
|`Find-Module -Name <nombre>`|Busca en PowerShell Gallery|
|`Get-ExecutionPolicy -List`|Políticas por scope|
|`New-ModuleManifest -Path <archivo.psd1> -PassThru`|Crea un manifest|

Extensiones: `.ps1` script · `.psm1` módulo · `.psd1` manifest.

Para ejecutar scripts revisados y autorizados sin cambiar persistentemente la política:
```powershell
Set-ExecutionPolicy Bypass -Scope Process
```

El cambio muere con la sesión. **Execution Policy no es una barrera de seguridad real.**

## Notas de uso

- El pipeline transporta **objetos**, no solamente texto.
- `Get-Member` responde «qué puedo consultar o hacer con este objeto».
- Filtrar temprano reduce output y facilita análisis.
- `Set-Content` sobrescribe; `Add-Content` agrega.
- `&&` y `||` como operadores de cadena están disponibles en PowerShell 7, no en Windows PowerShell 5.1.
- Historial, scripts, descargas, remoting y cambios de configuración pueden generar logs.
- No ejecutar módulos descargados sin revisar su contenido y procedencia.