### Introducción (1/21)

El `pentesting` o `hacking` ético es cuando imitamos y/o simulamos de forma legal un ciberataque con el propósito de evaluar la seguridad que posee una organización. En esto evaluamos tanto la seguridad interna como la externa, según el alcance del pentest, donde buscamos y encontramos huecos en las defensas que tenga la organización. Buscamos debilidades antes de que lo haga un actor malicioso y se aproveche de estas. En un `pentest` se hace uso de herramientas y métodos que se usarían en ataques reales para evaluar los sistemas de defensa, identificando qué puntos del sistema y qué controles de seguridad se deben reforzar, para luego redactar un informe que ayude al manejo de riesgos.

### Definición

Un test de penetración o `pentest` es un tipo de evaluación realizada por profesionales de la ciberseguridad a un sistema, donde se busca identificar vulnerabilidades. Este busca explotar vulnerabilidades ya conocidas, así como vulnerabilidades nuevas, para comprobar cómo podrían aprovecharse en un ataque real. Esto puede incluir accesos no autorizados dentro del contexto autorizado de la prueba, escalamiento de privilegios, extracción de datos, etc. Todo esto se hace con el fin de identificar qué se debe parchar y minimizar la superficie de ataque que puede recibir una organización. También se hace con el propósito de que, al simular un ataque real, la organización se prepare o aprenda a lidiar con este tipo de situaciones.

Los `pentests` se llevan a cabo por profesionales de la ciberseguridad que se especializan en distintos campos. Son profesionales que tienen un profundo entendimiento de los sistemas y redes, y de cómo funcionan estos, lo que les permite saber cómo atacar o defender estos sistemas. Este tipo de pruebas se lleva siempre con autorización previa, con el conocimiento y permiso de la organización a la cual se le esté haciendo el pentest, siguiendo reglas de compromiso estrictas y un alcance definido.

El pentest sigue una línea de tareas para ejecutarse y algunas de estas las podemos encasillar en estas:

- **Reconocimiento:** En esta tarea o fase buscamos información sobre el sistema que vamos a auditar, identificamos y medimos la superficie de ataque, y podemos dividirlo entre un reconocimiento pasivo y activo.
- **Evaluación de vulnerabilidades:** En esta tarea o fase evaluamos e identificamos qué vulnerabilidades hay en el sistema a auditar.
- **Explotación:** En esta tarea o fase tomamos las vulnerabilidades identificadas y buscamos explotar esos puntos débiles.
- **Postexplotación:** En esta fase o tarea, donde ya nos encontramos en el sistema, buscamos evaluar hasta qué punto podemos llegar dentro del sistema, partiendo de ese punto que logramos explotar.
- **Reporte:** En esta fase o tarea nos encargamos de listar y organizar todos nuestros hallazgos en un informe, el cual será presentado a la organización para que esta tome acción sobre sus sistemas en base a este.

El proceso del pentest sigue más o menos un flujo así:

```mermaid
flowchart LR
    PRE["Fase previa"] --&gt; IG(("Recolección de&lt;br/&gt;información"))
    IG --&gt; VA(("Evaluación de&lt;br/&gt;vulnerabilidades"))
    VA --&gt; EX(("Explotación"))
    EX --&gt; PE(("Postexplotación"))
    PE --&gt; LM(("Movimiento&lt;br/&gt;lateral"))
    LM --&gt; POC{{"Prueba de&lt;br/&gt;concepto"}}
    POC --&gt; POST[["Cierre y&lt;br/&gt;reporte"]]

    VA -. "Nuevos hallazgos" .-&gt; IG
    EX -. "Reinicia la enumeración" .-&gt; IG
    PE -. "Nueva información" .-&gt; IG
    LM -. "Nuevos objetivos" .-&gt; EX

    EX -.-&gt; POC
    PE -.-&gt; POC
```

Las organizaciones hacen pentests a sus sistemas para encontrar fallos de seguridad antes que los crackers o hackers maliciosos.

### Objetivos de un pentest

Los objetivos de un pentest los podemos dividir en 3 grandes categorías:

- Evaluar la postura de seguridad de una organización.
- Evaluar las medidas de seguridad defensivas de una organización.
- Medir y evaluar el alcance de pérdidas y riesgos ante un ataque real.

En detalle, estas categorías consisten en, pero no se limitan solo a, estas:

1. `Identificar debilidades en la seguridad`: Consiste en desvelar vulnerabilidades en sistemas, redes y aplicaciones que puedan ser utilizadas por actores maliciosos para ser explotadas. Esto puede incluir configuraciones erróneas, fallos de software, diseños o arquitecturas erróneas o débiles, y errores dejados por el factor humano.
2. `Validar controles de seguridad`: Consiste en evaluar si los controles y políticas de seguridad que mantiene una organización se llevan a cabo correctamente y no se saltan o ignoran, determinando si estos funcionan como deberían.
3. `Evaluar capacidades de detección y respuesta`: Consiste en evaluar qué capacidades tiene una organización y qué tan buenas son a la hora de detectar ataques, anomalías o incidentes de seguridad en sus sistemas, y cómo responde a los mismos.
4. `Evaluación de impacto en el mundo real`: Consiste en simular ataques de forma realista, bien sea para evaluar la capacidad que tiene una organización para reaccionar ante estos ataques, así como prepararla para reaccionar a este tipo de ataques, y evaluar también qué pérdidas y qué impacto potencial podría tener un ataque real en la organización.
5. `Priorizar esfuerzos de remediación`: Consiste en tomar los resultados del pentest y enfocar los esfuerzos de la organización en remediar estos.
6. `Cumplimiento y diligencia`: Los marcos de regulación requieren que las organizaciones y/o empresas realicen chequeos de seguridad, como lo son los `pentests`, para mantener la seguridad.
7. `Aumentar conciencia sobre seguridad`: Cuando los pentests revelan problemas de seguridad que a veces no son tan simples de comprender o de ver a plena vista, o con la importancia y valor que merecen, es por esto que es muy importante concientizar al personal de las organizaciones, desde el equipo de IT hasta el personal no IT.
8. `Verificación del manejo de parches`: Los pentests también chequean si los parches de seguridad han remediado exitosamente X o Y vulnerabilidad.
9. `Testeo de nuevas tecnologías`: Con nuevas tecnologías o aplicaciones vienen nuevas vulnerabilidades. Es por eso que un pentest antes de lanzar estas mismas ayuda a las organizaciones a mitigar riesgos antes de desplegarlas.
10. `Proporcionar la base para mejoras de seguridad`: Un pentest expone distintas vulnerabilidades o debilidades, lo que permite a las organizaciones establecer bases para mejorar su seguridad en base a reforzar estos puntos débiles.

## Tipos de pentest (2/21)


Los pentests son una parte crítica de una estrategia de seguridad sólida y pueden clasificarse de varias formas. Cada enfoque ofrece una perspectiva diferente sobre la postura de seguridad de una organización.

Una de las clasificaciones más comunes se basa en **la cantidad y el tipo de información que la organización entrega al equipo de pentesting**: Black Box, White Box y Gray Box. Esto ayuda a adaptar la prueba a las necesidades de la organización, definir su alcance y profundidad, y simular distintos escenarios de ataque reales.

#### Clasificación según la información proporcionada

| Tipo | Información disponible | Perspectiva simulada |
|---|---|---|
| **Black Box** | Ningún conocimiento previo de los sistemas | Atacante externo que empieza desde cero |
| **White Box** | Acceso completo a arquitectura, código fuente y configuraciones | Revisión interna con máxima visibilidad |
| **Gray Box** | Conocimiento o acceso parcial | Atacante que ya obtuvo cierto acceso o información interna |

##### Ejemplo: pentest a una institución financiera

Una institución financiera contrató una empresa de ciberseguridad para evaluar su plataforma de banca en línea, sus redes internas y sus controles de seguridad física. El objetivo era descubrir debilidades antes de que un atacante pudiera explotarlas. Para realizar una evaluación más completa, utilizó varios enfoques:

- **Black Box:** El equipo comenzó sin conocimiento previo de los sistemas del banco, simulando un atacante externo. Intentó acceder a la plataforma de banca en línea mediante vulnerabilidades expuestas públicamente. Encontró, entre otros problemas, un **certificado SSL desactualizado** y una **inyección SQL en la página de inicio de sesión**.
- **White Box:** Después recibió acceso completo a la arquitectura de red, al código fuente y a las configuraciones. Esta perspectiva interna permitió identificar **reglas de firewall mal configuradas**, **políticas de contraseñas débiles** y **software sin parchear en varios servidores**.
- **Gray Box:** Finalmente, simuló un atacante con acceso interno limitado. Con conocimiento parcial de la red, descubrió una **red Wi-Fi insegura en una sucursal** y la explotó para obtener mayor acceso a la red interna.

La diferencia principal entre estos tres tipos es, por tanto, **cuánta información entrega la organización al equipo de pentesting**, no simplemente si la prueba se realiza desde dentro o desde fuera.

#### Ingeniería social y seguridad física

Además de las evaluaciones técnicas, el pentest incluyó ejercicios de ingeniería social y evaluaciones físicas para analizar vulnerabilidades relacionadas con el factor humano.

El equipo logró eludir los controles de acceso físico mediante **tailgating**: siguió de cerca a un empleado autorizado para entrar en una zona restringida sin utilizar sus propias credenciales.

Durante ese acceso, documentó varias violaciones de seguridad:

- Documentación sensible expuesta.
- Credenciales de software escritas en tableros.
- Estaciones de trabajo desatendidas.

Estos hallazgos evidenciaron deficiencias en la **política de escritorio limpio** y en la concienciación de seguridad de los empleados.

Gracias a este enfoque integral, la institución pudo identificar problemas en toda su infraestructura: sistemas expuestos, redes internas, procesos y concienciación del personal. Las mejoras incluyeron una mejor segmentación de red, políticas de seguridad actualizadas y más formación para los empleados.

#### Clasificación según la perspectiva de la prueba

| Tipo | Desde dónde se realiza | Qué simula |
|---|---|---|
| **External Testing** | Desde fuera de la organización, contra activos accesibles por Internet | Atacante remoto intentando atravesar el perímetro |
| **Internal Testing** | Desde dentro de la infraestructura de red | Insider malicioso o atacante que ya superó el perímetro |

##### External Testing

Se centra en activos y servicios públicamente accesibles, como servidores web, de correo, DNS y demás infraestructura expuesta a Internet. Evalúa cómo un atacante remoto podría identificar y explotar vulnerabilidades para atravesar las defensas externas.

##### Internal Testing

Se realiza desde dentro de la red. Simula a un empleado malicioso con acceso legítimo o a un atacante externo que ya comprometió el perímetro, por ejemplo mediante credenciales robadas o ingeniería social. Permite descubrir qué vectores de ataque estarían disponibles para alguien que ya tiene un punto de apoyo dentro de la red.

## Areas y dominios de las pruebas o test (3/21)

A parte de los 3 tipos fundamentales de pentest (black box, grey box y white box), tambien podemos dividir los pentest en base a que entorno maneja el objetivo y que area de dominio estamos manejando en la ocasion.

Este enfoque permite realizar una evaluación más especializada, concentrándose en los desafíos de seguridad y las vulnerabilidades propias de un ecosistema tecnológico o componente de infraestructura concreto, en lugar de hacer una evaluación general de toda la organización.

Los principales dominios son:

- Infraestructura de red.
- Aplicaciones web.
- Aplicaciones móviles.
- Infraestructura cloud.
- Seguridad física e ingeniería social.
- Seguridad inalámbrica.
- Seguridad de software.

Cada dominio requiere herramientas, metodologías y conocimientos específicos. Además, pueden convertirse en áreas de especialización y posibles caminos profesionales dentro del pentesting.

#### Network Infrastructure Testing

Es una de las áreas más fundamentales del pentesting. Se centra en examinar dispositivos conectados a la red, como:

- Routers.
- Firewalls.
- Switches.
- Otros equipos de red.

Se buscan configuraciones incorrectas, contraseñas débiles, firmware desactualizado y fallos de seguridad que puedan permitir accesos no autorizados.

Las actividades comunes incluyen:

- Escaneo de puertos.
- Enumeración de servicios.
- Análisis de protocolos de red.
- Revisión de la segmentación de red.

La segmentación se revisa para comprobar que las zonas sensibles estén correctamente aisladas de las zonas menos seguras. Esto ayuda a identificar posibles rutas que un atacante podría utilizar para realizar **movimiento lateral** dentro de la red.

#### Web Application Security Testing

Este dominio ha ganado importancia debido a la dependencia de las organizaciones respecto a los servicios web. Consiste en evaluar sitios web, aplicaciones web y servicios web en busca de vulnerabilidades como:

- SQL Injection.
- Cross-Site Scripting (XSS).
- Autenticación rota.
- Insecure Direct Object References (IDOR).

El proceso incluye examinar tanto el **front end** como el **back end**. Se evalúa:

- Cómo la aplicación maneja el input del usuario.
- Cómo gestiona las sesiones.
- Cómo protege los datos sensibles.
- La seguridad de los endpoints de las APIs.
- Las integraciones con servicios de terceros.

#### Mobile Application Security Testing

Se centra en identificar vulnerabilidades en aplicaciones móviles, tanto de **Android como de iOS**. Los problemas pueden estar relacionados con:

- Almacenamiento de datos.
- Protocolos de comunicación.
- Mecanismos de autenticación.

Durante las pruebas se analiza:

- Cómo la aplicación almacena información sensible.
- Si implementa correctamente el cifrado.
- Cómo se comunica con los servidores del back end.
- Las vulnerabilidades del entorno de ejecución.
- Si valida correctamente los certificados.
- Si maneja adecuadamente las comunicaciones seguras.

El objetivo es encontrar formas en las que un atacante podría comprometer los datos del usuario u obtener acceso no autorizado.

#### Cloud Infrastructure Security Testing

Este dominio evalúa la seguridad de los recursos alojados en la nube, como:

- Máquinas virtuales.
- Buckets de almacenamiento.
- Aplicaciones en contenedores.

Se buscan configuraciones incorrectas, controles de acceso inadecuados y vulnerabilidades en aplicaciones cloud-native.

Para realizar estas pruebas es necesario comprender proveedores como **AWS, Azure y Google Cloud**, junto con sus modelos de seguridad específicos.

Entre los elementos que se revisan están:

- Configuraciones de **Identity and Access Management (IAM)**.
- Grupos de seguridad de red.
- Permisos sobre el almacenamiento de datos.
- Controles de seguridad aplicados a los recursos cloud.

#### Physical Security Testing and Social Engineering

La ingeniería social evalúa el elemento humano de la organización, que suele considerarse uno de los eslabones más débiles de la seguridad.

Incluye pruebas como:

- Phishing.
- Pretexting.
- Otras técnicas de manipulación social.

La seguridad física, por su parte, evalúa ubicaciones y controles como:

- Controles de acceso.
- Cámaras de seguridad.
- Sistemas de tarjetas o badges.
- Actuación del personal de seguridad.

Los testers pueden intentar acceder a edificios sin autorización dentro del alcance de la prueba o realizar campañas simuladas de phishing. Estas pruebas permiten identificar deficiencias tanto en la concienciación de los empleados como en las medidas físicas de seguridad.

#### Wireless Network Security Testing

Se centra en evaluar redes Wi-Fi y otras comunicaciones inalámbricas. Incluye:

- Pruebas de los protocolos de cifrado inalámbrico.
- Revisión de la configuración de los access points.
- Identificación de dispositivos rogue o no autorizados.

Se buscan vulnerabilidades que puedan permitir el acceso no autorizado a una red inalámbrica o la interceptación de sus comunicaciones.

También se analiza:

- La cobertura de la señal inalámbrica.
- Los mecanismos de autenticación.
- La segmentación entre redes inalámbricas y cableadas.
- El aislamiento de las redes de invitados respecto a la red corporativa.
- La presencia de controles de seguridad adecuados.

#### Software Security Testing

Consiste en examinar aplicaciones, sistemas operativos y firmware en busca de vulnerabilidades. Se centra en identificar debilidades en:

- El código.
- La arquitectura.
- La implementación del software.

Los testers analizan tanto **ejecutables compilados** como **código fuente**. Entre las técnicas utilizadas están:

- Análisis estático.
- Análisis dinámico.
- Ingeniería inversa.
- Fuzzing.

Estas técnicas permiten identificar vulnerabilidades como buffer overflows, memory leaks y otros fallos de software. También se evalúa cómo el programa maneja la validación de entradas, la gestión de memoria y el tratamiento de errores.

#### Relación entre los dominios

Un pentest completo suele involucrar varios dominios, por lo que muchas veces es realizado por un **equipo** con distintas especializaciones.

Estos dominios no están aislados: pueden solaparse e interactuar entre sí. Por ejemplo, una aplicación web puede estar alojada en la nube y ser utilizada tanto desde una aplicación móvil como desde un navegador tradicional.

Por eso, una evaluación exhaustiva necesita una visión integral: una vulnerabilidad en un dominio puede afectar a los demás.
