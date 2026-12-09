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

### Beneficios de una prueba de penetración (4/21)

Las organizaciones se enfrentan a amenazas cada vez más sofisticadas y diversas que evolucionan de la mano del progreso y nacimiento de nuevas tecnologias, capaces de comprometer su seguridad y sus activos más valiosos. Como pentesters utilizamos herramientas y técnicas similares a las de los atacantes reales y nos mantenemos actualizados sobre nuevos vectores y métodos de ataque.

Nuestro trabajo no se limita a encontrar vulnerabilidades: también ayudamos a mejorar aspectos técnicos, operativos y comerciales de la organización. Entre los beneficios principales están:

- Mejorar la postura general de seguridad.
- Facilitar el cumplimiento normativo y la gestión de riesgos.
- Proteger la continuidad del negocio y su reputación.
- Validar la efectividad de los controles de seguridad.
- Promover la mejora continua.
- Generar una ventaja competitiva.

De esta forma, el pentesting conecta las implementaciones técnicas de seguridad con los objetivos del negocio.

#### Mejora de la postura de seguridad

El módulo presenta el ejemplo de **XYZ Health Systems**, un proveedor de servicios de salud que contrató un pentest para evaluar las vulnerabilidades de su red.

Durante la prueba se descubrieron:

- Software sin parchear.
- Controles de acceso mal configurados.
- Un fallo en el proceso de autenticación de una aplicación web que permitió simular el acceso a historiales de pacientes.

Este último hallazgo era especialmente crítico porque una filtración de información médica podía provocar una violación de las regulaciones **HIPAA**.

Después de la prueba, la organización implementó medidas como:

- Autenticación de dos factores.
- Aplicación regular de parches.
- Segmentación de red.

Al corregir los problemas antes de que fueran explotados, la organización mejoró su seguridad, redujo el riesgo de sanciones legales y demostró a clientes y socios su compromiso con la protección de información sensible.

#### Cumplimiento normativo y gestión de riesgos

Muchas industrias deben cumplir requisitos estrictos de protección de datos y seguridad. El pentesting puede ayudar a mantener el cumplimiento de estándares y regulaciones como:

- **PCI DSS**.
- **HIPAA**.
- **ISO 27001**.
- **GDPR**.

Realizar pruebas periódicas demuestra diligencia debida en la protección de datos sensibles y puede ayudar a evitar multas y penalizaciones por incumplimiento.

Como ejemplo, el módulo menciona a **Tesla durante Pwn2Own en marzo de 2023**. Investigadores utilizaron una cadena de dos vulnerabilidades para explotar el sistema de infoentretenimiento de un Tesla Model 3. Identificar y corregir estos fallos permitió mejorar la ciberseguridad del vehículo, reducir riesgos y reforzar la confianza de los clientes.

#### Inversión de seguridad rentable

Aunque un pentest pueda percibirse inicialmente como un gasto adicional, resulta una inversión rentable cuando se compara con las consecuencias económicas de un ciberataque real.

Un incidente puede provocar:

- Interrupción de sistemas y operaciones.
- Pérdida de ingresos.
- Pérdida o exposición de datos sensibles.
- Multas regulatorias.
- Daño prolongado a la reputación.
- Pérdida de confianza y oportunidades comerciales.

Frente a estas consecuencias, el coste predecible de realizar pruebas periódicas representa una medida de gestión de riesgos más controlable y económicamente razonable.

#### Continuidad del negocio y protección de la reputación

El pentesting contribuye a la continuidad del negocio porque permite identificar y corregir posibles puntos de fallo **antes de que afecten a las operaciones**.

Comprender cómo distintos ataques podrían afectar a los sistemas también ayuda a desarrollar:

- Planes de respuesta a incidentes más efectivos.
- Mejores estrategias de recuperación ante desastres.
- Medidas para mantener la disponibilidad de los servicios.

El módulo menciona como ejemplo a **JPMorgan Chase**, que en 2023 realizó una renovación integral de ciberseguridad que incluía pruebas de penetración periódicas para evaluar su infraestructura digital, proteger los datos de los clientes y mantener la continuidad del servicio.

#### Validación de controles de seguridad

Las organizaciones invierten recursos considerables en controles y mecanismos de seguridad, pero su existencia no garantiza que funcionen correctamente.

El pentesting permite evaluarlos en escenarios realistas para comprobar:

- Si funcionan como fueron diseñados.
- Si pueden ser eludidos.
- Si realmente reducen los riesgos para los que fueron implementados.

También proporciona evidencia sobre la efectividad del programa de seguridad ante directivos, clientes y demás partes interesadas.

Como ejemplo, el módulo señala que **Salesforce** realizó pruebas exhaustivas en 2023 como parte de sus medidas de seguridad y cumplimiento. Las pruebas revelaron vulnerabilidades menores que pudieron corregirse antes de ser explotadas, fortaleciendo la plataforma y la confianza de sus clientes.

#### Mejora continua de la seguridad

Las pruebas periódicas permiten establecer un ciclo de mejora continua. Cada pentest aporta información sobre nuevas amenazas, vulnerabilidades y debilidades, lo que permite adaptar las defensas a un entorno que cambia constantemente.

Los informes y recomendaciones posteriores funcionan como una **hoja de ruta** para:

- Priorizar las correcciones.
- Planificar mejoras de seguridad.
- Tomar decisiones informadas sobre futuras inversiones.
- Medir el progreso respecto a evaluaciones anteriores.

#### Ventaja competitiva

Un programa de seguridad sólido que incluya pentests regulares puede convertirse en una ventaja comercial.

La organización puede utilizar y demostrar su compromiso con la seguridad como elemento diferenciador al competir por contratos, especialmente en sectores donde la protección de datos es crítica.

Además, muchas alianzas y contratos exigen evidencia de pruebas de seguridad. Un programa de pentesting bien documentado puede ayudar a conseguir nuevos negocios y mantener relaciones con clientes y socios que valoran la seguridad.

### Cumplimiento normativo y pentesting (5/21)

El cumplimiento en las pruebas de penetración consiste en alinear y adaptar las evaluaciones de seguridad a los estándares, regulaciones y requisitos exigidos por el regulador o país correspondiente, según la industria de la organización.

Esta práctica permite demostrar que la organización mantiene seguras sus infraestructuras, sistemas y aplicaciones, y que cumple con los mandatos legales y regulatorios. Así puede reducir el riesgo de sanciones y aumentar la confianza en sus operaciones.

#### Regulaciones mencionadas por el módulo

| Región | Regulación o estándar | Relación con el pentesting |
|---|---|---|
| Estados Unidos | **PCI DSS** | Exige pruebas anuales a organizaciones que procesan pagos con tarjetas |
| Estados Unidos | **HIPAA** | Lo requiere indirectamente mediante sus evaluaciones de riesgos para entidades sanitarias |
| Estados Unidos | **SOC 2** | Recomienda el pentesting para validar la efectividad de los controles implementados |
| Estados Unidos | **GLBA**, bajo reglas de la FTC | Exige pruebas anuales a instituciones financieras |
| Unión Europea | **GDPR** | Exige evaluar regularmente las medidas de seguridad; el pentesting suele formar parte de ese proceso |
| Unión Europea | **NIS Directive** | Implica la necesidad de pruebas para gestionar eficazmente los riesgos de seguridad |
| Reino Unido | **Data Protection Act 2018** | Alineada con GDPR; sugiere pentesting para evaluar las medidas de seguridad |
| Reino Unido | **DSP Toolkit** | Recomienda pentesting en el sector sanitario para cumplir estándares de seguridad de datos |
| India | **RBI-ISMS** | Exige pruebas a bancos e instituciones financieras |
| Brasil | **LGPD** | Implica la necesidad de pruebas para garantizar la seguridad de los datos personales |

Estas referencias reflejan la explicación del módulo; para un engagement real hay que revisar el texto y los requisitos vigentes de cada regulación.

#### Frameworks y estándares principales

- **PCI DSS:** Las organizaciones que manejan información de tarjetas de crédito deben realizar pruebas regularmente, **al menos una vez al año y después de cambios significativos** en la infraestructura o las aplicaciones.
- **HIPAA:** Requiere evaluaciones de seguridad regulares para proteger los datos de pacientes y garantizar la **confidencialidad, integridad y disponibilidad** de la información electrónica protegida de salud (**ePHI**).
- **GDPR:** Destaca la importancia de evaluar regularmente la seguridad de los datos personales de ciudadanos de la UE. **No exige explícitamente un pentest**, pero este se considera una buena práctica para demostrar el cumplimiento de sus requisitos de seguridad.

#### Propósitos del pentesting orientado al cumplimiento

- Validar los controles de seguridad frente a estándares establecidos.
- Demostrar diligencia debida ante clientes, socios, auditores y reguladores.
- Comprobar que las medidas de seguridad cumplen requisitos específicos de la industria.
- Identificar brechas que puedan provocar violaciones regulatorias.
- Generar evidencia documentada de que la organización está tomando medidas para proteger los datos sensibles.

Este componente suele incorporarse en los pentests integrales como parte de su metodología.

#### Consecuencias del incumplimiento

El incumplimiento puede tener consecuencias técnicas, legales, financieras y comerciales:

- Multas económicas considerables.
- Procesos legales.
- Auditorías obligatorias o más frecuentes.
- Suspensión temporal de operaciones.
- Revocación de licencias.
- Restricciones para procesar ciertos datos o transacciones.
- Pérdida de confianza de clientes y socios.
- Daño reputacional y pérdida de cuota de mercado.
- Mayor supervisión regulatoria y consumo de recursos.

En sectores muy regulados, como salud o finanzas, estas consecuencias pueden afectar directamente la capacidad de la organización para operar.

#### Metodología de un pentest enfocado en cumplimiento

Este tipo de prueba necesita un enfoque estructurado y alineado con los requisitos regulatorios:

1. **Scoping:** Definir cuidadosamente los límites de la prueba según los requisitos de cumplimiento. Incluye identificar los sistemas sujetos a supervisión regulatoria y determinar la profundidad adecuada del testing.
2. **Documentación:** Mantener registros detallados de las actividades, hallazgos y recomendaciones de remediación. Esta documentación sirve como evidencia de cumplimiento y ayuda a demostrar diligencia debida ante los auditores.
3. **Evaluación de riesgos:** Valorar los hallazgos dentro del contexto regulatorio y asignar niveles de riesgo que reflejen tanto su **severidad técnica** como su **impacto regulatorio**.

Una metodología deficiente puede producir evaluaciones incompletas, documentación insuficiente, criterios inconsistentes entre frameworks, mala asignación de recursos y dificultades para priorizar vulnerabilidades.

#### Reporting para cumplimiento

Un informe orientado al cumplimiento debe incluir elementos adicionales respecto a un informe técnico convencional:

- **Resumen ejecutivo:** Visión general de los hallazgos, dirigida especialmente a los requisitos de cumplimiento y sus posibles impactos regulatorios.
- **Hallazgos detallados:** Detalles técnicos de las vulnerabilidades y su relación con requisitos o controles específicos.
- **Guía de remediación:** Recomendaciones claras y accionables para corregir los hallazgos manteniendo el cumplimiento.
- **Attestation:** Declaraciones formales o certificaciones exigidas por ciertas regulaciones, que confirmen que la prueba se realizó conforme a los estándares requeridos.

Un reporting deficiente puede provocar acciones correctivas obligatorias, pérdida de certificaciones y oportunidades comerciales, y más auditorías. Durante un incidente, también puede aumentar la responsabilidad legal y dificultar la demostración de diligencia debida.

#### Desafíos comunes

- **Gestión del alcance:** Equilibrar una evaluación completa con los requisitos regulatorios, el tiempo y los recursos disponibles.
- **Limitaciones del testing:** Algunas normas restringen ciertas actividades para evitar interrupciones en sistemas críticos. Hay que evaluar la seguridad sin superar esos límites.
- **Cumplimiento continuo:** Muchas regulaciones requieren pruebas y monitoreo continuos. El programa debe poder repetirse periódicamente manteniendo consistencia y calidad.

#### Buenas prácticas

- **Contratar testers cualificados:** Deben comprender tanto la seguridad técnica como los requisitos regulatorios aplicables.
- **Mantener un calendario de pruebas:** Debe alinearse con los intervalos exigidos y contemplar nuevas pruebas después de cambios significativos.
- **Integrar el pentesting con la gobernanza:** Las pruebas deben formar parte del programa general de **Governance, Risk and Compliance (GRC)**, no tratarse como una actividad aislada.

### Ética de una prueba de penetración (6/21)

El pentesting profesional exige estándares éticos estrictos para operar de forma legal y efectiva. Estos estándares separan a los profesionales de seguridad legítimos de los atacantes maliciosos. Las habilidades técnicas importan, pero no son suficientes: una evaluación debe realizarse sin causar daños y respetando la autorización, la confidencialidad y el alcance acordado.

Incumplir estos principios puede provocar daños a sistemas, interrupciones del negocio, exposición de datos, consecuencias legales, pérdida de certificaciones y daño permanente a la reputación profesional.

#### Principios éticos fundamentales

##### Do No Harm — No causar daño

El tester no debe dañar sistemas, corromper datos ni interrumpir las operaciones del negocio. Cada acción debe evaluarse considerando sus posibles impactos, tanto inmediatos como a largo plazo.

En los laboratorios de HTB, el alcance está definido por los ejercicios y preguntas. Si una máquina se rompe durante el aprendizaje, no pasa nada: forma parte del entorno de práctica.

##### Confidencialidad

Durante un pentest podemos acceder a vulnerabilidades, información personal, secretos comerciales y datos propietarios. Toda esa información debe mantenerse confidencial **durante y después** del engagement.

Esto también aplica a HTB: compartir contenido de módulos que no sean Tier 0, guías para resolver laboratorios o exámenes puede violar el acuerdo con la plataforma. Documentar mi aprendizaje no me autoriza a publicar soluciones o contenido confidencial.

#### Autorización y consideraciones legales

Antes de iniciar cualquier prueba es obligatorio obtener una **autorización escrita y explícita**. El contrato o statement of work debe detallar:

- Actividades autorizadas.
- Sistemas y redes que se pueden evaluar.
- Alcance de la prueba.
- Limitaciones y restricciones.
- Parámetros del engagement.

Esta documentación evita malentendidos y sirve como protección legal.

Encontrar una vulnerabilidad o un posible vector de ataque **no equivale a tener permiso para explotarlo**. Aunque descubramos algo interesante fuera del alcance, debemos respetar los límites documentados y comunicarlo al cliente en lugar de ampliar la prueba por nuestra cuenta.

#### Conducta profesional y responsabilidad

Durante el engagement se debe mantener una comunicación clara y constante con el cliente:

- Reportar rápidamente las vulnerabilidades críticas.
- Dar actualizaciones periódicas sobre el progreso.
- Explicar la metodología utilizada.
- Ser transparente sobre capacidades, limitaciones y dificultades.

Si afectamos accidentalmente un sistema o excedemos los límites autorizados, debemos notificarlo inmediatamente. No se debe ocultar ni minimizar lo sucedido: hay que explicarlo, aplicar medidas de mitigación cuando sea posible y colaborar en la resolución.

#### Manejo de datos y privacidad

Durante una evaluación podemos encontrar información personal, registros financieros o propiedad intelectual. Su manejo debe seguir estas reglas:

- **Extracción:** Solo retirar datos sensibles cuando sea necesario y esté permitido por el alcance.
- **Seguridad:** Proteger cualquier dato recopilado durante la prueba.
- **Eliminación:** Destruir completamente los datos cuando termine el engagement.
- **Uso personal:** Nunca aprovechar la información para beneficio propio.
- **Cumplimiento legal:** Respetar leyes de privacidad aplicables, como GDPR o HIPAA.

#### Documentación y reporting

La documentación debe dejar un rastro de auditoría claro y completo. Cada prueba debe registrar:

- Fecha y hora.
- Metodología empleada.
- Herramientas utilizadas.
- Configuraciones relevantes.
- Acciones ejecutadas.
- Hallazgos obtenidos en cada fase.

Los informes deben ser objetivos y basados en hechos. No se debe exagerar la gravedad de una vulnerabilidad ni utilizar los hallazgos para vender servicios innecesarios.

Las recomendaciones deben ser:

- Accionables.
- Técnicamente viables.
- Priorizadas según el riesgo.
- Acompañadas de pasos de implementación.
- Acompañadas de un método para validar que la corrección funcionó.

#### Consideraciones en ingeniería social

Las pruebas contra personas requieren especial cuidado. Deben realizarse de forma profesional y respetuosa, evitando tácticas que dañen la moral, las relaciones laborales o el bienestar psicológico de los participantes.

La organización debe ofrecer canales de apoyo, contactos y procesos de escalamiento para los empleados.

El objetivo es **educar**, no humillar: ayudar al personal a reconocer y responder ante intentos reales de manipulación. Una prueba mal planteada puede destruir la confianza, crear un ambiente tóxico y generar consecuencias legales.

#### Confianza y reputación

La confianza es fundamental en ciberseguridad. La integridad profesional pesa tanto o más que la capacidad técnica. Una sola conducta poco ética puede dañar permanentemente una carrera.

Cuando los profesionales mantienen estándares éticos sólidos, fortalecen la confianza en toda la industria y ayudan a que más organizaciones comprendan el valor de invertir en seguridad.

