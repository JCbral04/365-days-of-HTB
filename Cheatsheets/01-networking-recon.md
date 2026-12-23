
>[!NOTE] Cheatsheet básico de redes y reconocimiento con Nmap. No incluye técnicas avanzadas: solo lo que necesito para reconocer objetivos y saber qué servicios revisar primero.

## 1. Conceptos rápidos

| Elemento | Para qué sirve |
|---|---|
| IP | Identifica el equipo o interfaz de red. |
| Puerto | Identifica un servicio dentro del equipo. |
| Protocolo | Define cómo se comunica ese servicio: TCP o UDP. |
| Host | Un equipo accesible en la red. |
| Servicio | Aplicación o función que escucha en un puerto. |

La IP me dice a que llego, el puerto me dice qué revisar y el protocolo me indica cómo se comporta o funciona la comunicación entre estos.

## 2. Rangos de puertos

| Rango | Tipo | Qué significa |
|---|---|---|
| `0-1023` | Well-known | Puerto asignado a servicios estándar. En Linux, abrirlo suele requerir root. |
| `1024-49151` | Registrados | Puertos usados con frecuencia por aplicaciones y servicios. |
| `49152-65535` | Dinámicos o efímeros | Se usan habitualmente como puertos temporales de cliente. |

## 3. Puertos y servicios que voy viendo

| Puerto | Servicio habitual | Qué revisar primero |
|---|---|---|
| 21 | FTP | Acceso anónimo y archivos expuestos. |
| 22 | SSH | Servicio y método de autenticación. |
| 23 | Telnet | Si permite acceso sin cifrar. |
| 80 | HTTP | Aplicación, rutas, título y tecnología. |
| 443 | HTTPS | Aplicación, certificado y configuración TLS. |
| 445 | SMB | Shares y autenticación permitida. |
| 3306 | MySQL | Si el servicio acepta conexiones externas. |
| 3389 | RDP | Acceso remoto y certificado. |
| 6379 | Redis | Comportamiento y protección del servicio. |
| 8000 / 8080 | HTTP alternativo | Identificar qué aplicación está detrás. |

Un puerto habitual no obliga a que el servicio sea ese. La identificación real se confirma al enumerarlo.

## 4. Antes de lanzar Nmap

| Comando | Para qué |
|---|---|
| `ip a` | Ver mis interfaces y direcciones IP. |
| `ip route get <IP>` | Saber por qué interfaz salgo hacia el objetivo. |
| `ping -c4 <IP>` | Ver si hay respuesta ICMP. |
| `mkdir -p scans` | Preparar una carpeta para guardar evidencias. |

Que `ping` falle no demuestra que la máquina esté apagada aveces los firewalls puede bloquear ICMP.

## 5. Nmap básico

```bash
# 1. Escaneo inicial de los puertos TCP más habituales
nmap <IP>

# 2. Revisar todos los puertos TCP
nmap -p- <IP> #Asi solo puede tardar mucho o no enteces aveces es mejor acelerarlo

# 3. Intentar detectar servicio y versión
nmap -sV <IP>

# 4. Usar scripts por defecto sobre el servicio
nmap -sC <IP>

# 5. Enumeración dirigida
nmap -p 21,22,80,443 -sV -sC <IP>

# 6. Revisar algunos puertos UDP con permisos
sudo nmap -sU -p 53,123,161 <IP>

# 7. Guardar el resultado en varios formatos
nmap -p- --open -sV -oA scans/escaneo-<IP> <IP>
```

## 6. Cómo interpretar lo básico

| Opción o resultado | Qué significa |
|---|---|
| `open` | El puerto responde y tiene servicio escuchando. |
| `closed` | Hay respuesta de que no hay servicio en ese estado actual. |
| `filtered` | No pude determinar el estado; algo como un firewall bloqueó la respuesta. |
| `-sV` | Intenta identificar versión; puede equivocarse o ser ocultada. |
| `-sC` | Ejecuta scripts predeterminados y muestra información adicional. |
| `-Pn` | Trata el host como activo sin hacer host discovery. |
| `-T5` | Es muy agresivo y puede perder resultados o generar ruido. |
| `-p-` | Todos los puertos TCP; no incluye UDP. |
| `--open` | Solo muestra puertos abiertos o posiblemente abiertos. |

## 7. Verificar manualmente un servicio

| Servicio | Qué haría después de verlo |
|---|---|
| HTTP / HTTPS | Abrirlo en el navegador y revisar título, rutas y tecnologías. |
| FTP | Probar acceso anónimo y listar lo permitido. |
| SSH | Verificar qué método de autenticación acepta para una cuenta. |
| SMB | Revisar shares y permisos sin suponer que todos son accesibles. |
| Redis | Confirmar comportamiento y protección sin asumir acceso completo. |

## 8. Errores que ya quiero evitar

- `-p-` no incluye UDP.
- El escaneo inicial de Nmap no cubre todos los puertos.
- Un puerto abierto no demuestra vulnerabilidad.
- `-sV` no garantiza la versión exacta.
- `filtered` no significa cerrado.
- Un servicio antiguo no es automáticamente explotable.
- Guardo comandos y resultados, no solo capturas.
- No repito `-T5` por defecto en todo objetivo.

## 9. Tema pendiente para ampliar

- Descubrimiento de hosts.
- Tipos de escaneo TCP y UDP.
- Scripts NSE con más detalle.
- Optimización de escaneos.
- Evasión y firewall.
