
# Crocodile writeup

**HTB Starting Point — Tier 1 | Very Easy | Linux**

## Contexto

Crocodile nos habla de la importancia de identificar y encadenar vectores de ataque y/o explotacion para que nos sirvan a propositos especificos.

## Enumeracion

Iniciamos la enumeracion nuevamente con un reconocimiento activo haciendo uso de `nmap` con el siguiente comando:

```bash
sudo nmap -sC -sV [IP] # En este caso 10.129.195.125
```

![01-nmap.png](assets/01-nmap.png)

> [!Hallazgo] De los 1000 puertos mas comunes que escanea nmap vemos que solo estan abiertos el 21, con un servicio ftp a la escucha, y el puerto 80, con un servidor http apache a la escucha. Pero el hallazgo mas importante de momento es que vemos que ese servicio ftp nos permite un **login anonimo**.

Dado que en nuestros hallazgos identificamos que ftp nos permite login anonimo, vamos a loguearnos utilizando el siguiente comando:

```bash
ftp [IP] # En este caso 10.129.195.125
```

![02-ftp-anonymous.png](assets/02-ftp-anonymous.png)

La autenticacion anonima fue exitosa, por lo que procedemos a hacer reconocimiento desde el punto en que nos encontramos. Lo primero sera listar los archivos que hay en el directorio actual; esto lo haremos con `ls -la` para ver tambien los archivos ocultos y que permisos tienen.

![03-ls-files.png](assets/03-ls-files.png)

> [!Hallazgo] Observamos que hay 2 archivos en el directorio actual, llamados `allowed.userlist` y `allowed.userlist.passwd`.

Tras identificar estos 2 archivos, y dado que sus nombres pueden indicarnos que tienen informacion util, procedemos con la exfiltracion con el uso de los siguientes comandos:

```bash
get allowed.userlist # El comando get descarga el archivo del objetivo a nuestra maquina
get allowed.userlist.passwd
```

![04-get-creds.png](assets/04-get-creds.png)

Bien, una vez tenemos estos archivos en nuestra maquina, lo primero que podemos intentar es leer su contenido con un simple `cat`, teniendo el siguiente resultado:

![05-cat-creds.png](assets/05-cat-creds.png)

> [!Hallazgo] Vemos que ambos archivos cuentan con lo que parecen ser nombres de usuario y contraseñas.

Vemos que ninguno de los 2 archivos cuenta con ningun tipo de cifrado, lo cual permite a cualquiera acceder a estos archivos y leer su contenido. Esto puede ser muy peligroso porque son **credenciales expuestas en texto plano** y sin ningun tipo de filtro de seguridad.

Dado que obtuvimos estas credenciales y vemos usuarios como `admin`, podemos intentar loguearnos por ftp pero con mayores privilegios — pero al intentar hacerlo ocurre lo siguiente:

![06-ftp-admin-denied.png](assets/06-ftp-admin-denied.png)

Vemos que el servicio de ftp solo permite login anonimo, no nos permite loguearnos con mas usuarios. Pero en la fase de reconocimiento observamos un servidor web escuchando en el puerto 80, por lo que vamos al navegador y ponemos la IP para ver que podemos evidenciar:

![07-web-page.png](assets/07-web-page.png)

Efectivamente en el navegador vemos que hay una pagina web hosteada en el objetivo, pero de primera mano no vemos mucho: a simple vista no vemos un boton de login o formulario donde podamos autenticarnos.

Dado que de primera mano no logramos ver mucho, podriamos optar por distintas formas de investigar el sitio web — sus tecnologias y demas elementos con los cuales opera. En este caso utilizaremos una herramienta propuesta por el writeup oficial: **Wappalyzer**, un plugin que nos permite ver las diferentes tecnologias que trae un sitio web.

![08-wappalyzer.png](assets/08-wappalyzer.png)

Si bien podemos evidenciar mayor informacion, no logramos encontrar lo que realmente buscabamos: identificar que tecnologia se utiliza en el backend (el writeup oficial nos indica que es php, pero el plugin no permitio ver esto, ni siquiera refrescando la pestaña). Esta misma informacion la podemos buscar revisando el **codigo fuente**: en este caso lo hare con `ctrl + u` para ver el codigo fuente y luego `ctrl + f` para buscar `php`:

![09-source-contact-php.png](assets/09-source-contact-php.png)

Vemos que efectivamente el sitio web maneja php: especificamente encontramos un archivo de nombre `contact.php`. Esta es una forma que existe de identificar elementos en un objetivo como un sitio web, pero existen distintas formas y distintos propositos — y una leccion: cuando una herramienta no te da el dato, el codigo fuente casi nunca miente.

Para empezar la fase de `foothold` o de acceso inicial, haremos uso de una herramienta usada anteriormente: **gobuster**, para identificar a profundidad rutas, subdominios y demas elementos en la pagina web objetivo, con el siguiente comando:

```bash
gobuster dir --url http://[IP]/ --wordlist /usr/share/wordlists/dirbuster/directory-list-2.3-small.txt -x php,html
```

![10-gobuster-login.png](assets/10-gobuster-login.png)

Vemos en el resultado que encontramos lo que buscabamos: una ruta hacia un `login.php`, por lo que empezamos la siguiente fase.

## Acceso inicial

Con nuestros hallazgos podriamos intentar acceder al objetivo de muchas formas, incluso con ataques de fuerza bruta, pero dado que en el reconocimiento encontramos credenciales, simplemente nos autenticaremos a partir de ello.

![11-login-form.png](assets/11-login-form.png)

Vemos que efectivamente existe un login, al cual accedemos simplemente agregando esa ruta a la URL: `/login.php`.

![12-login-access.png](assets/12-login-access.png)

Simplemente ponemos el usuario y contraseña (de los archivos exfiltrados por FTP) y finalmente nos logueamos, lo que nos lleva a capturar la bandera.

![13-flag.png](assets/13-flag.png)

## Lecciones
- **El FTP anonimo no siempre es la flag:** aca fue la fuente de credenciales para OTRO servicio (el login web). Encadenar hallazgos entre servicios es el patron de Tier 1 en adelante.
- **Credenciales en texto plano expuestas = hallazgo critico:** `allowed.userlist.passwd` sin cifrado, accesible por cualquiera con login anonimo.
- **Si una herramienta no da el dato, cambia de metodo:** Wappalyzer no mostro el backend → codigo fuente (`Ctrl+U` + buscar `php`) revelo `contact.php`.
- **gobuster con `-x php,html`** fuerza extensiones: asi aparece `login.php`, que la pagina principal no linkeaba.
- **No hace falta fuerza bruta si el recon ya te dio las credenciales** — probar lo que ya tenes antes de lanzar diccionarios.


## Conexión con...
- Fawn y Vaccine: FTP anonimo otra vez, pero con roles distintos — en Fawn era la flag directa, en Vaccine el zip con credenciales web, aca las listas de usuarios/passwords para el login. Mismo protocolo, tres aprovechamientos.
- Appointment: gobuster + login web de nuevo; alla entramos con SQLi, aca con credenciales legitimas encontradas en el recon.
