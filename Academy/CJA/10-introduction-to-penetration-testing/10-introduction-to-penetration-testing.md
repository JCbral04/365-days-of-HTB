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

### Pentesting vs. Vulnerability Assessment (7/21)

El pentesting y la evaluación de vulnerabilidades son dos elementos diferentes del ciclo de evaluación de seguridad. Ambos ayudan a proteger los sistemas de una organización, pero utilizan métodos diferentes y persiguen objetivos diferentes.

#### Vulnerability Assessment

Una evaluación de vulnerabilidades funciona como un **diagnóstico amplio** de los sistemas. En este buscamos examinar las redes, aplicaciones y componentes de infraestructura para identificar y documentar posibles debilidades de seguridad o vulnerabilidades.

Entre los hallazgos que puede recopilar están:

- Vulnerabilidades conocidas y CVEs.
- Configuraciones incorrectas.
- Puntos de exposición.
- Resultados obtenidos mediante análisis heurístico.

Un **CVE (Common Vulnerabilities and Exposures)** es un identificador estandarizado para una vulnerabilidad conocida que fue descubierta, documentada y divulgada públicamente. Cada entrada contiene información sobre su naturaleza, los sistemas afectados y su impacto potencial.

Los escaneos convencionales dependen principalmente de firmas y patrones predefinidos, sujetos a vulnerabilidades ya descubiertas y ampliamente documentadas. Por eso, pueden pasar por alto vulnerabilidades desconocidas o tambien llamadas **zero-days** o amenazas emergentes que todavía no estén representadas en sus bases de datos, vulnerabilidades que nadie ha descubierto aun ni documentado.

Estas evaluaciones utilizan principalmente herramientas automatizadas, como **OpenVAS**, que generan informes con las vulnerabilidades detectadas y recomendaciones para su remediación.

Su objetivo fundamental es **identificar y documentar la mayor cantidad posible de vulnerabilidades presentes**, independientemente de si son inmediatamente explotables o del impacto que puedan tener.

#### Penetration Testing

El pentesting va un paso más allá: intenta comprometer activamente la seguridad del sistema mediante **intentos controlados de explotación** siguiendo una ruta de pasos y un alcance definido.

Con autorización explícita y dentro de parámetros estrictos, el pentester adopta el rol de un atacante y utiliza herramientas que usaria uno, técnicas manuales y razonamiento creativo para simular escenarios reales sin poner en riesgo innecesariamente los sistemas.

Las pruebas persiguen objetivos estratégicos concretos, como:

- Acceder a información sensible.
- Obtener acceso no autorizado dentro del contexto autorizado de la prueba.
- Elevar privilegios.
- Alcanzar distintos niveles de control sobre los sistemas.
- Demostrar el impacto práctico de una o varias vulnerabilidades.

No se limita a confirmar que una vulnerabilidad existe: busca determinar **qué puede conseguir realmente un atacante al aprovecharla**.

#### Diferencias principales

| Aspecto | Vulnerability Assessment | Penetration Testing |
|---|---|---|
| Objetivo | Identificar y documentar vulnerabilidades | Explotarlas de forma controlada y demostrar su impacto |
| Cobertura | Amplia | Más dirigida y profunda |
| Método principal | Escaneo automatizado | Herramientas automatizadas + técnicas manuales |
| Intervención humana | Comparativamente menor | Alta; requiere conocimientos especializados |
| Vulnerabilidades | Principalmente conocidas y detectables por firmas o patrones | Conocidas o potencialmente desconocidas |
| Explotación | Normalmente no intenta explotar | Sí, dentro del alcance y la autorización |
| Resultado | Inventario de posibles debilidades y recomendaciones | Evidencia del riesgo real y del acceso o impacto alcanzable |
| Pregunta que responde | ¿Qué vulnerabilidades parecen existir? | ¿Qué puede hacer un atacante con ellas? |

#### Frecuencia recomendada por el módulo

- **Vulnerability Assessments:** Mensual o trimestralmente, y también después de modificaciones importantes en sistemas o infraestructura.
- **Pentests:** Normalmente una vez al año, después de grandes actualizaciones o cambios arquitectónicos, antes de desplegar nuevos servicios y cuando se requiera validar ciertas certificaciones o cumplimientos.

#### Son enfoques complementarios

Una estrategia de seguridad efectiva combina ambos métodos:

- La evaluación de vulnerabilidades proporciona una visión amplia y ayuda a planificar mantenimiento, parches y actualizaciones.
- El pentesting valida el riesgo práctico, demuestra escenarios de ataque y ayuda a justificar inversiones más importantes en infraestructura o seguridad.

###  Estructura de un penetration test (8/21)

Un penetration test sigue un proceso estructurado para identificar vulnerabilidades de forma metódica, documentar lo realizado y entregar hallazgos que el cliente pueda entender y corregir. La documentación no se deja para el final: se construye durante todo el engagement.

Aunque las fases se presentan en orden, en la práctica pueden solaparse o repetirse. Por ejemplo, la explotación puede revelar nuevos sistemas y obligar a retomar la recolección de información.

#### 1. Pre-Engagement

Es la base del engagement. Tester y cliente definen qué se necesita evaluar, cuáles son los objetivos, qué sistemas están dentro del alcance y durante qué fechas se trabajará.

Aquí se establecen las **Rules of Engagement (RoE)**, que precisan:

- Actividades permitidas y prohibidas.
- Sistemas, redes y horarios autorizados.
- Contactos técnicos y de emergencia.
- Procedimientos ante una caída o incidente.
- Condiciones para detener las pruebas.

También se firman documentos legales como contratos y **NDA**. La idea es que tanto el cliente como el pentester estén protegidos y no existan ambigüedades sobre lo autorizado.

#### 2. Information Gathering

Consiste en recolectar información relevante antes de intentar explotar algo. Se divide en reconocimiento pasivo y activo.

|Tipo|Interacción con el objetivo|Ejemplos|
|---|---|---|
|Pasivo|No se interactúa directamente con sus sistemas|OSINT, registros públicos, redes sociales y sitios corporativos|
|Activo|Sí existe interacción directa|Port scanning, enumeración de servicios y banner grabbing|

El reconocimiento pasivo deja menos huella en la infraestructura del objetivo, aunque las fuentes externas consultadas sí pueden registrar actividad. El activo proporciona información técnica más concreta, pero también es más intrusivo y detectable.

#### 3. Vulnerability Assessment

La información recolectada se analiza para identificar posibles debilidades en sistemas, redes y aplicaciones. Se combinan escáneres automatizados con pruebas manuales.

Esta fase no consiste únicamente en ejecutar herramientas. El pentester debe:

- Validar los resultados.
- Descartar falsos positivos.
- Comprender las condiciones necesarias para explotar cada vulnerabilidad.
- Analizar si varias debilidades pueden combinarse en una cadena de ataque con mayor impacto.

Una lista de vulnerabilidades sin contexto todavía no demuestra qué riesgo real representa para la organización.

#### 4. Exploitation

Se intenta explotar de manera controlada las vulnerabilidades validadas para demostrar su impacto real y determinar qué podría conseguir un atacante.

Durante esta fase se debe:

- Respetar las RoE.
- Evitar daños, interrupciones o pérdida de datos.
- Registrar comandos, herramientas y acciones relevantes.
- Documentar con precisión los sistemas a los que se obtuvo acceso.

La explotación permite convertir una vulnerabilidad teórica en evidencia práctica. También puede mostrar cómo varias debilidades se combinan para conseguir un acceso más profundo.

#### 5. Post-Exploitation

Comienza después de obtener el acceso inicial. Su objetivo es determinar qué alcance tendría ese acceso dentro del entorno.

Puede incluir:

- Escalada de privilegios.
- Enumeración del sistema comprometido.
- Movimiento lateral.
- Pruebas controladas de acceso o exfiltración de datos.
- Evaluación de mecanismos de persistencia autorizados.

Estas acciones deben documentarse cuidadosamente y mantener comunicación con el equipo técnico del cliente. Las pruebas relacionadas con datos o persistencia requieren especial cuidado para no afectar producción ni exponer información real innecesariamente.

#### 6. Lateral Movement

El movimiento lateral consiste en desplazarse desde el acceso inicial hacia otros sistemas y recursos de la red.

Se busca comprender:

- Qué relaciones de confianza existen entre sistemas.
- Qué credenciales o permisos permiten acceder a otros equipos.
- Hasta dónde podría propagarse un atacante.
- Qué recursos sensibles quedarían expuestos.

Puede involucrar credenciales obtenidas durante el engagement, abuso de protocolos de red o técnicas como pass-the-hash. Su valor está en demostrar que comprometer un solo equipo no necesariamente limita el impacto a ese equipo.

#### 7. Proof of Concept

El **Proof of Concept (PoC)** documenta y demuestra cómo se explotó una vulnerabilidad. Debe permitir que otra persona autorizada reproduzca el hallazgo de forma controlada.

Normalmente incluye:

- Requisitos y condiciones necesarias.
- Herramientas y configuraciones utilizadas.
- Pasos para reproducir el problema.
- Scripts o ejemplos cuando sean necesarios.
- Evidencia del resultado obtenido.

No basta con afirmar que algo es explotable: el PoC ayuda a validar el hallazgo y permite que el equipo del cliente compruebe posteriormente si su corrección funciona.

#### 8. Post-Engagement

En esta fase los resultados técnicos se transforman en información útil para el cliente mediante el reporte final.

Un reporte suele contener:

- **Resumen ejecutivo:** impacto y riesgos explicados para la dirección.
- **Hallazgos técnicos:** descripción detallada para el equipo de IT o seguridad.
- **Evidencia:** capturas, logs y resultados que respalden cada hallazgo.
- **Pasos de reproducción:** suficientes para validar la vulnerabilidad.
- **Impacto potencial:** qué podría ocurrir si se explota.
- **Severidad:** ayuda a priorizar la remediación.
- **Recomendaciones:** acciones concretas para corregir o reducir el riesgo.

El reporte debe ser claro y objetivo. No se trata de acumular vulnerabilidades, sino de explicar cuáles importan, por qué y cómo abordarlas.

#### 9. Remediation Support y Retesting

Después de entregar el reporte, el pentester puede resolver dudas y orientar al cliente durante la corrección de los hallazgos. Esto no significa que él mismo deba modificar o parchar los sistemas.

Cuando el cliente aplica las correcciones, se realiza un **retest** para comprobar:

- Que la vulnerabilidad original ya no sea explotable.
- Que la solución se haya implementado correctamente.
- Que la remediación no haya introducido nuevos problemas.

El retest cierra el ciclo: no solo verifica que se entregó un reporte, sino que la postura de seguridad realmente mejoró.

### Prerrequisitos para un penetration test (9/21)

Antes de iniciar un penetration test deben establecerse condiciones legales, técnicas y operativas que protejan tanto al cliente como al tester. Una buena preparación reduce ambigüedades, evita interrupciones innecesarias y permite que el assessment entregue resultados útiles.

#### Autorización legal y documentación

La autorización debe ser **explícita, escrita y otorgada por una persona con autoridad sobre los sistemas**. Una aprobación verbal no es suficiente.

Dos documentos habituales son el **Master Services Agreement (MSA)** y el **Statement of Work (SoW)**:

|Aspecto|MSA|SoW|
|---|---|---|
|Propósito|Establece las condiciones generales de la relación comercial|Define un proyecto o engagement específico|
|Alcance|Amplio: pagos, confidencialidad, responsabilidad y resolución de disputas|Concreto: objetivos, activos, entregables, fechas y parámetros del pentest|
|Uso|Relaciones continuas o múltiples proyectos|Cada engagement o cuando cambian sus condiciones|
|Contenido|Cláusulas generales sobre servicios, propiedad intelectual y terminación|Qué se probará, cómo, cuándo y con qué limitaciones|
|Duración|Normalmente cubre toda la relación comercial|Limitado al proyecto correspondiente|
|Autorización|Proporciona el marco general para prestar servicios|Detalla las actividades concretas autorizadas|
|Modificaciones|Suele requerir enmiendas formales|Puede ajustarse para cada proyecto sin cambiar necesariamente el MSA|

Un MSA no sustituye automáticamente al SoW: puede existir una relación comercial vigente y aun así necesitar una autorización específica para cada pentest.

También deben documentarse las **Rules of Engagement (RoE)** y la autorización que acredite que las actividades fueron aprobadas. Esta última se conoce informalmente como *Get Out of Jail Free letter*.

Aunque están relacionados, no son exactamente lo mismo:

- **RoE:** establece cómo se realizarán las pruebas, sus límites, ventanas, contactos y procedimientos.
- **Carta de autorización:** demuestra ante el cliente, su personal o terceros que el tester tiene permiso para realizar esas actividades.

#### Definición del alcance y sus límites

El alcance debe indicar con precisión qué puede probarse y qué queda excluido. Puede incluir:

- Rangos IP y sistemas individuales.
- Dominios y aplicaciones web.
- Segmentos de red.
- Servicios cloud.
- Instalaciones físicas.
- Campañas de ingeniería social.

También deben quedar explícitos los activos prohibidos, como bases de datos de producción, sistemas de respaldo, dispositivos médicos o infraestructura crítica. La ingeniería social y las pruebas físicas requieren autorización específica; no deben darse por incluidas solo porque exista un pentest técnico.

Las **ventanas de prueba** establecen cuándo pueden ejecutarse las actividades. Algunas organizaciones solo permiten pruebas fuera del horario laboral, durante fines de semana o en ventanas de mantenimiento.

La planificación debe considerar mantenimientos, backups y otras operaciones que puedan interferir con el assessment. Así se reduce el riesgo de interrumpir el negocio y se facilita disponer de personal técnico si surge un problema.

#### Recolección previa de información técnica

La información disponible depende del tipo de pentest:

- **White box:** el cliente puede entregar diagramas de red, inventarios, arquitectura, configuraciones y documentación técnica.
- **Black box o gray box:** puede ser necesario obtener parte de esa información mediante reconocimiento y OSINT, siempre dentro del alcance.

Conviene comprender:

- Sistemas operativos y versiones.
- Aplicaciones desplegadas y sus configuraciones.
- Tecnologías que componen el entorno.
- Controles de seguridad implementados.
- Estructura organizativa y personal técnico de contacto.

Esta información permite escoger metodologías y herramientas adecuadas en lugar de aplicar el mismo procedimiento a todos los entornos.

También deben identificarse los activos que requieren especial cuidado o exclusión, por ejemplo:

- Dispositivos médicos.
- Sistemas de control industrial.
- Infraestructura esencial.
- Sistemas con datos regulados por HIPAA, PCI DSS, GDPR u otros marcos.

El objetivo es evitar tanto la interrupción de servicios críticos como la exposición innecesaria de información regulada.

#### Comunicación y procedimientos de emergencia

Antes de comenzar deben definirse los canales de comunicación y los contactos relevantes:

- Personal técnico.
- Responsables del proyecto.
- Contactos de seguridad.
- Contactos de emergencia.

Además, deben existir procedimientos de escalado para situaciones como:

- Caída de un sistema.
- Afectación inesperada a producción.
- Descubrimiento de una vulnerabilidad crítica.
- Indicios de un compromiso previo o de un atacante real.
- Necesidad de detener inmediatamente las pruebas.

El plan debe especificar a quién avisar, por qué canal, con qué prioridad y bajo qué condiciones se suspende el engagement. Una vulnerabilidad crítica puede requerir notificación inmediata en lugar de esperar al reporte final.

#### Preparación del entorno de pruebas

El entorno del tester debe estar configurado antes del engagement:

- Redes aisladas cuando sean necesarias.
- Herramientas y plataformas preparadas.
- Sistemas de logging para registrar la actividad.
- Almacenamiento seguro para evidencias.
- Separación respecto a archivos personales y otros proyectos.

Esta separación evita mezclar información de distintos clientes o exponer datos por una configuración incorrecta.

Las herramientas deben estar actualizadas, revisadas y contar con las licencias correspondientes. Utilizar software sin licencia puede generar problemas legales además de técnicos.

#### Backups y recuperación

Aunque un pentest no busca causar daños, algunas pruebas pueden producir efectos inesperados. Por eso se debe confirmar que la organización dispone de backups recientes para los sistemas incluidos en el alcance.

No basta con preguntar si existen copias: también conviene conocer su cobertura, el procedimiento de restauración y quién puede ejecutarlo. Las decisiones sobre pruebas potencialmente disruptivas deben considerar la capacidad real de recuperación del cliente.

#### Requisitos de documentación y reporting

Las expectativas del reporte se acuerdan desde el principio:

- Formato de entrega.
- Nivel de detalle.
- Público al que está dirigido.
- Evidencias requeridas.
- Requisitos regulatorios o de compliance.
- Clasificación de severidad y criterios de riesgo.

Durante el assessment deben mantenerse logs detallados de las actividades. Estos registros permiten reconstruir lo realizado, respaldar los hallazgos, redactar el reporte y aclarar cualquier incidente relacionado con las pruebas.

#### Responsabilidad profesional y seguros

Cuando el pentest se presta como servicio profesional, puede ser necesario un seguro de responsabilidad que cubra actividades de seguridad ofensiva.

Este tipo de cobertura puede responder ante reclamaciones por:

- Daños accidentales a sistemas.
- Filtraciones de información.
- Interrupción del negocio.
- Otros incidentes derivados del engagement.

El cliente puede exigir montos mínimos o coberturas específicas. El seguro no reemplaza la autorización ni las buenas prácticas: es una capa adicional de protección financiera y profesional.

#### Confidencialidad y manejo de datos

Antes de comenzar deben acordarse procedimientos para la información sensible que pueda aparecer durante las pruebas:

- Cómo se comunicarán los hallazgos.
- Dónde y cómo se almacenarán las evidencias.
- Qué cifrado y controles de acceso se utilizarán.
- Cómo se transmitirán los datos.
- Quién tendrá acceso a ellos.
- Cuándo y cómo se destruirán al finalizar.

Normalmente se firma un **Non-Disclosure Agreement (NDA)**, que debe precisar:

- Qué información se considera confidencial.
- Duración de las obligaciones de confidencialidad.
- Usos permitidos de esa información.
- Requisitos de eliminación después del proyecto.
- Consecuencias de una divulgación no autorizada.

El NDA protege a ambas partes, pero no sustituye las medidas técnicas de seguridad. La confidencialidad depende tanto del acuerdo legal como del manejo seguro de la información durante todo el engagement.

### Habilidades requeridas (10/21)

El pen testing exige una combinación de conocimientos técnicos, capacidad de análisis, comunicación y criterio profesional. No se trata únicamente de saber ejecutar herramientas o exploits, también hay que comprender el entorno, trabajar sin causar daños y convertir los hallazgos en información útil para el cliente.

Seamos realistas es imposible pretender que vamos dominar todas las tecnologías existentes. Lo importante es construir fundamentos sólidos y desarrollar la capacidad de aprender rápidamente cómo funcionan los componentes desconocidos y cómo interactúan entre sí.

Además, las tecnologías, vulnerabilidades y técnicas de ataque cambian constantemente. Por eso el aprendizaje no termina al completar un módulo, obtener una certificación o conseguir el primer empleo.

#### Fundamentos de redes y sistemas

La base incluye comprender qué es un pen test, para qué sirve y cómo se relaciona con los sistemas que se evalúan.

En redes se deben entender conceptos como:

- Protocolos TCP/IP, UDP, HTTP/S y FTP.
- Arquitecturas de red.
- Subnetting y routing.
- Segmentación.
- Análisis de tráfico.
- Comunicación entre clientes, servidores y servicios.

Estos fundamentos permiten interpretar lo que muestran las herramientas y comprender cómo puede desplazarse un atacante por un entorno, en lugar de limitarse a reconocer puertos abiertos.

#### Programación y scripting

No es necesario ser desarrollador de software, pero sí conviene dominar al menos un lenguaje de programacion. **Python** por ejemplo es especialmente útil por su adopción en seguridad, mientras que **Bash** facilita el trabajo en entornos Linux, entender el codigo nos permite ver desde otra perspectiva el funcionamiento de los sistemas y en ello como romperlos o repararlos algo fundamental como profesionales de la ciberseguridad.

Comprender programación permite:

- Automatizar tareas repetitivas.
- Procesar resultados y evidencias.
- Modificar herramientas existentes.
- Crear scripts para necesidades específicas.
- Leer y entender mejor el código de terceros.

El objetivo no es programar por programar, sino resolver problemas con criterio y evitar depender completamente de herramientas prefabricadas.

#### Conocimiento de sistemas operativos

Es necesario desenvolverse tanto en **Linux como en Windows**, especialmente desde la línea de comandos.

Esto incluye saber:

- Navegar por el sistema de archivos.
- Manipular archivos y directorios.
- Gestionar usuarios, servicios y procesos.
- Consultar configuraciones y logs.
- Comprender permisos y controles de acceso.

También ayuda conocer aspectos internos como process management, file systems y mecanismos de autenticación. Estos conocimientos permiten reconocer configuraciones débiles y posibles vectores de explotación o escalada de privilegios.

Linux tiene especial importancia porque muchas herramientas de seguridad están diseñadas para ese ecosistema, pero eso no elimina la necesidad de comprender Windows y entornos de dominio.

#### Conceptos de seguridad y herramientas

Un pentester debe comprender mecanismos como:

- Autenticación y autorización.
- Cifrado.
- Controles de acceso.
- Protocolos de seguridad.
- Manejo de sesiones e identidades.

También debe conocer vulnerabilidades como buffer overflows, SQL injection, XSS y escalada de privilegios, entendiendo tanto su causa como las condiciones en que se ejecuta su explotación e impacto de estas mismas.

Entre las herramientas habituales se encuentran:

|Tipo|Ejemplos|
|---|---|
|Escáneres de vulnerabilidades|Nessus, OpenVAS|
|Análisis de red|Wireshark|
|Frameworks de explotación|Metasploit|
|Pruebas de aplicaciones web|Burp Suite|

Las herramientas apoyan el trabajo, pero no reemplazan al pentester. La habilidad real está en saber **cuándo usarlas, cómo configurarlas, cómo interpretar sus resultados y qué está ocurriendo internamente**.

#### Tecnologías web

Como las aplicaciones web están presentes en casi cualquier organización, es importante comprender tanto su parte cliente como su parte servidora.

Esto incluye:

- HTML, CSS y JavaScript.
- Tecnologías backend como PHP, Python o Node.js.
- Funcionamiento de peticiones y respuestas HTTP.
- Sesiones y cookies.
- Mecanismos de autenticación.
- Frameworks de aplicaciones web.
- Configuraciones incorrectas frecuentes.

Conocer cómo se construye una aplicación facilita identificar dónde pueden aparecer errores de lógica, validación, manejo de sesiones o control de acceso.

#### Documentación y comunicación

El trabajo no termina al obtener acceso o demostrar una vulnerabilidad. El resultado debe quedar documentado de forma clara para distintos públicos.

Un buen reporte debe:

- Describir la vulnerabilidad.
- Explicar su impacto potencial.
- Presentar evidencia suficiente.
- Indicar cómo reproducir el hallazgo.
- Proponer acciones de remediación.

El equipo técnico necesita detalles concretos, mientras que la dirección necesita comprender el riesgo para el negocio. Saber adaptar el mensaje sin distorsionar los hechos es parte central del trabajo.

La comunicación también importa durante el engagement: coordinar con el cliente, reportar incidentes, explicar conceptos complejos y colaborar con otras personas del equipo.

#### Resolución de problemas y pensamiento analítico

Muchas veces los procedimientos habituales no funcionan directamente. El pentester debe analizar la situación, relacionar información de distintas fuentes y probar nuevos enfoques dentro del alcance autorizado.

Esto implica:

- Observar antes de actuar.
- Formular y comprobar hipótesis.
- Distinguir hechos de suposiciones.
- Conectar debilidades aparentemente aisladas.
- Buscar alternativas cuando una vía falla.
- Pensar como un atacante sin abandonar los límites éticos.

La creatividad no significa actuar improvisadamente: las decisiones deben seguir siendo controladas, documentadas y autorizadas.

#### Aprendizaje continuo

La ciberseguridad podemos verlo como un campo casi infinito siempre nacen nuevas tecnoligias y con ellas nuevas vulnerabilidades, herramientas y técnicas, por lo que el pentester debe actualizar sus conocimientos de forma permanente.

Esto puede lograrse mediante:

- Laboratorios y práctica controlada.
- Lectura de blogs e investigaciones de seguridad.
- Participación en comunidades.
- Conferencias y eventos.
- Certificaciones y formación estructurada.

El aprendizaje continuo no consiste en acumular herramientas o títulos, sino en mantener la capacidad de comprender y evaluar entornos nuevos.

#### Aspectos legales y éticos

El conocimiento técnico debe ir acompañado de una comprensión clara de los límites legales y profesionales.

Esto incluye:

- Obtener autorización adecuada.
- Respetar el alcance y las RoE.
- Mantener la confidencialidad.
- Proteger los datos y evidencias.
- Saber qué actividades están prohibidas.
- Considerar regulaciones como GDPR, HIPAA o PCI DSS.

Estos requisitos también pueden influir en la metodología, los horarios, los sistemas excluidos y la forma de manejar los hallazgos.

#### Soft skills y gestión profesional

Las habilidades interpersonales y de organización son tan necesarias como las técnicas.

**Gestión de proyectos:** permite planificar el assessment, organizar actividades, definir prioridades y cumplir los entregables acordados.

**Gestión del tiempo:** ayuda a cubrir los requisitos del engagement, respetar deadlines y equilibrar varios proyectos sin sacrificar la calidad.

**Inteligencia emocional y conducta profesional:** permiten manejar situaciones de presión, comunicar hallazgos sin generar conflictos innecesarios y mantener relaciones profesionales con el cliente, por eso hay que tener el super poder de la empatia no tomarse nada personal ganarse a la gente.

También son importantes la discreción, el juicio confiable y el mantenimiento de límites profesionales, especialmente cuando se accede a información sensible o sistemas críticos.

### Metodologías y frameworks (11/21)

Las metodologías y frameworks proporcionan una estructura o base de la cual partimos para planificar y ejecutar assessments de seguridad. Ayudan a mantener consistencia, reducir omisiones y hacer que el proceso sea sistemático, documentado y repetible.

No funcionan como recetas rígidas: el entorno, el alcance y los objetivos del engagement determinan cómo aplicarlos. Su valor está en ofrecer una base organizada sin sustituir el criterio del pentester.

#### PTES

El **Penetration Testing Execution Standard (PTES)** organiza el penetration testing en siete fases:

|Fase|Propósito|
|---|---|
|Pre-engagement Interactions|Definir alcance, objetivos, autorización, contactos y condiciones del engagement|
|Intelligence Gathering|Recolectar información sobre el objetivo|
|Threat Modeling|Analizar activos, amenazas y posibles rutas de ataque|
|Vulnerability Analysis|Identificar y validar posibles vulnerabilidades|
|Exploitation|Explotar de forma controlada las vulnerabilidades confirmadas|
|Post Exploitation|Determinar el alcance e impacto del acceso obtenido|
|Reporting|Documentar hallazgos, evidencias, riesgos y recomendaciones|

PTES sirve como referencia para estructurar el proceso completo, desde el contacto inicial hasta la entrega del reporte.

#### NIST

La **Technical Guide to Information Security Testing and Assessment** de NIST ofrece una aproximación más formal a la planificación, ejecución y actividades posteriores de un assessment de seguridad.

No es estrictamente una metodología de penetration testing, pero resulta útil para organizar assessments y especialmente relevante en entidades gubernamentales u organizaciones que siguen lineamientos NIST.

#### OWASP Testing Guide

La **OWASP Testing Guide** está orientada a las pruebas de seguridad de aplicaciones web. Proporciona procedimientos y ejemplos para evaluar distintas clases de vulnerabilidades.

Entre sus categorías se encuentran:

- Information Gathering.
- Configuration and Deployment Management Testing.
- Identity Management Testing.
- Authentication Testing.

Estas no son las únicas áreas de la guía: OWASP cubre muchas otras relacionadas con autorización, sesiones, validación de entradas, lógica de negocio y configuración, entre otras.

Al ser mantenida por la comunidad, se actualiza para incorporar nuevas técnicas y amenazas. Es una referencia especialmente valiosa para construir checklists de pruebas web.

#### MITRE ATT&CK

**MITRE ATT&CK** es una base de conocimiento sobre tácticas y técnicas utilizadas por adversarios reales. No describe un proceso secuencial de pentesting como PTES.

Su utilidad está en:

- Comprender cómo operan los atacantes.
- Organizar técnicas según tácticas y objetivos.
- Diseñar escenarios realistas de simulación.
- Revisar qué comportamientos cubre un assessment.
- Relacionar las pruebas con amenazas observadas en el mundo real.

Por tanto, PTES puede ayudar a estructurar el engagement, mientras que ATT&CK ayuda a seleccionar y contextualizar comportamientos de ataque que se quieren evaluar.

#### Elección del enfoque

La metodología debe adecuarse a las características del engagement. Por ejemplo, un black box y un white box parten de niveles de información distintos, por lo que sus actividades iniciales y su profundidad de análisis también pueden variar.

En la práctica, los pentesters suelen combinar elementos de varios frameworks en lugar de seguir uno solo de forma estricta:

- PTES para organizar las fases generales.
- NIST para reforzar planificación y formalidad.
- OWASP para pruebas de aplicaciones web.
- MITRE ATT&CK para modelar comportamientos de adversarios.

Este enfoque híbrido permite mantener estructura sin perder flexibilidad.

#### Desarrollo de una metodología personal

Con experiencia, cada pentester puede construir una metodología propia a partir de frameworks reconocidos y de las lecciones aprendidas en labs y engagements.

Para desarrollarla:

1. Utilizar metodologías establecidas como punto de partida.
2. Aprender a tomar notas claras y útiles para uno mismo.
3. Practicar y mejorar el proceso de resolución de problemas.
4. Documentar técnicas y enfoques que hayan funcionado.
5. Incorporar herramientas y scripts probados, comprenderlos y adaptarlos.
6. Escribir herramientas propias cuando resuelvan una necesidad concreta.
7. Crear checklists para distintos casos: web, redes, información pública, Windows, Linux, etc.
8. Revisar y actualizar la metodología periódicamente.

Una metodología personal puede especializarse según el sector. Por ejemplo, assessments en salud requieren procedimientos específicos para proteger información médica y cumplir requisitos como HIPAA.

Las notas basadas en engagements reales deben sanitizarse: una técnica puede reutilizarse, pero los datos, credenciales, identificadores y demás información confidencial del cliente no deben incorporarse a plantillas personales.

#### Mejora continua

La metodología personal debe ser lo suficientemente flexible para adaptarse a nuevos escenarios, pero mantener un enfoque riguroso y sistemático.

También debe incluir prácticas claras de documentación para conservar consistencia entre assessments y facilitar el trabajo en equipo.

Su desarrollo es iterativo: cada lab, error, hallazgo y engagement aporta información para refinar checklists, técnicas y decisiones. Actualizarla evita que se convierta en una lista estática de comandos que deja de responder a entornos nuevos.


### Web Application Testing (12/21)

El amalgama de web application penetration testing se especializa en identificar y explotar de forma autorizada vulnerabilidades en aplicaciones web. A diferencia de un pentest de red tradicional, requiere comprender cómo funcionan las aplicaciones, cómo se comunican el cliente y el servidor y cómo interactúan sus distintos componentes.

No basta con conocer vulnerabilidades aisladas: hay que entender el flujo completo de una petición, qué datos recibe la aplicación, cómo los procesa y dónde se almacena la información.

#### Funcionamiento y arquitectura

Una aplicación web es un programa que se ejecuta sobre infraestructura servidora y al que normalmente se accede mediante un navegador. Muchas siguen una arquitectura lógica de tres capas:

|Capa|Responsabilidad|
|---|---|
|Presentación o frontend|Interfaz con la que interactúa el usuario|
|Aplicación o backend|Lógica de negocio, autenticación, autorización y procesamiento|
|Base de datos|Almacenamiento y consulta de información|

No todas las aplicaciones implementan estas capas exactamente de la misma forma, pero la separación ayuda a entender dónde puede aparecer cada debilidad.

Tecnologías y conceptos importantes:

- **HTTP/HTTPS:** comunicación entre cliente y servidor.
- **HTML, CSS y JavaScript:** estructura, presentación y comportamiento del frontend.
- **PHP, Python, Java u otros lenguajes:** implementación del backend.
- **SQL y NoSQL:** almacenamiento y consulta de datos.
- **Sesiones, cookies y tokens:** mantenimiento del estado e identidad del usuario.

Comprender cómo se conectan estos componentes permite identificar puntos donde la confianza en una entrada, una sesión o una configuración puede convertirse en una vulnerabilidad.

#### Vulnerabilidades comunes

**Injection**

Las vulnerabilidades de inyección aparecen cuando datos controlados por un usuario se interpretan como parte de un comando o consulta sin las validaciones y protecciones adecuadas.

- **SQL injection:** la entrada del usuario altera una consulta a la base de datos. Puede comprometer la confidencialidad, integridad o disponibilidad de la información, dependiendo del contexto y los privilegios.
- **Command injection:** la entrada consigue influir en comandos ejecutados por el sistema operativo del servidor.

El problema no es simplemente que exista un campo de entrada, sino que la aplicación combine datos no confiables con intérpretes sin mecanismos como consultas parametrizadas, APIs seguras o validación apropiada.

**Authentication & Session Management**

Las debilidades de autenticación pueden permitir accesos no autorizados incluso cuando el resto de la aplicación parece bien protegido.

Algunos ejemplos son:

- Políticas de contraseñas débiles.
- Gestión incorrecta de tokens de sesión.
- Sesiones que no se invalidan adecuadamente.
- Ausencia de controles contra ataques automatizados.
- Mecanismos que permiten bypass de autenticación.

También hay que distinguir autenticación de autorización: demostrar quién es el usuario no significa que deba tener acceso a todos los recursos.

Durante las pruebas se debe evaluar tanto la posibilidad de abusar del mecanismo como el impacto que tendría ese abuso.

**Cross-Site Scripting**

XSS ocurre cuando una aplicación incorpora datos controlados por un atacante en contenido que el navegador de otra persona interpreta como código ejecutable.

Puede permitir acciones como:

- Ejecutar JavaScript en el contexto de la aplicación.
- Actuar con los privilegios de la víctima.
- Robar información accesible desde su navegador.
- Manipular el contenido que visualiza.
- Intentar secuestrar sesiones o capturar credenciales.

La protección depende del contexto de salida: no basta con aplicar un filtro genérico. Se requieren mecanismos como output encoding, sanitización cuando corresponda y políticas de seguridad bien configuradas.

#### Herramientas y habilidades

|Recurso|Utilidad|
|---|---|
|Burp Suite|Interceptar, modificar y analizar tráfico HTTP/S|
|OWASP ZAP|Proxy de pruebas y análisis de seguridad web|
|Browser Developer Tools|Examinar DOM, JavaScript, almacenamiento, cookies y peticiones|
|Python|Automatizar pruebas, procesar datos y desarrollar herramientas propias|

Burp Suite Professional y OWASP ZAP son opciones habituales, pero la herramienta no sustituye el análisis. Hay que saber interpretar una petición, reconocer parámetros, comprender la respuesta y diseñar pruebas que confirmen o descarten una hipótesis.

Las Developer Tools permiten observar el comportamiento del lado del cliente. Sin embargo, los controles implementados únicamente en JavaScript no deben considerarse una barrera de seguridad si el servidor no valida también las operaciones.

El scripting ayuda a automatizar tareas repetitivas y crear pruebas específicas. Python es especialmente popular por su facilidad de uso y la cantidad de bibliotecas disponibles, pero sigue siendo necesario entender qué hace cada script antes de ejecutarlo.

#### Consideraciones legales y éticas

Toda prueba debe realizarse con autorización explícita y dentro del alcance acordado.

Esto implica:

- Probar únicamente aplicaciones y funciones autorizadas.
- Respetar exclusiones y ventanas de prueba.
- Evitar daños a la aplicación, sus datos o sus usuarios.
- No acceder a información real más allá de lo necesario para demostrar el hallazgo.
- Seguir los procedimientos de comunicación y divulgación responsable.

Una vulnerabilidad encontrada fuera del alcance no se convierte automáticamente en una autorización para explotarla. Debe notificarse y esperar las instrucciones correspondientes.

#### Objetivo profesional

El propósito no es coleccionar vulnerabilidades ni demostrar cuánto daño podría causarse. Es ayudar a la organización a mejorar su postura de seguridad.

Por eso, un buen pentester debe entregar:

- Hallazgos validados.
- Evidencia suficiente sin exponer datos innecesarios.
- Explicación clara del impacto.
- Pasos de reproducción controlados.
- Recomendaciones concretas de remediación.
- Orientación para prevenir problemas similares.

### Network Security Testing (13/21)

El `network security penetration testing` evalúa de forma sistematica la seguridad de una infraestructura de red mediante una simulación controlada de ataques reales. Su objetivo es identificar debilidades, validar su impacto y mostrar cómo podrían afectar a los sistemas y datos de la organización.

Antes de ejecutar herramientas es necesario comprender la arquitectura de la red y la forma en que se comunican sus componentes.

#### Componentes de la red

Una red puede incluir:

- Routers.
- Switches.
- Firewalls.
- Servidores.
- Endpoints.
- Controladores de dominio.
- Dispositivos inalámbricos.
- Sistemas de seguridad y monitoreo.

Cada componente puede contener vulnerabilidades, pero el riesgo no depende únicamente del dispositivo aislado. También importan sus configuraciones, relaciones de confianza, rutas de comunicación y controles de acceso.

Una debilidad aparentemente limitada puede volverse crítica si permite alcanzar otros segmentos o sistemas de mayor valor.

#### Vulnerabilidades comunes

|Vulnerabilidad|Descripción|
|---|---|
|Misconfigured Services|Servicios mal configurados, credenciales por defecto o puertos innecesarios que amplían la superficie de ataque|
|Unpatched Systems|Sistemas y aplicaciones desactualizados con vulnerabilidades conocidas|
|Weak Authentication|Contraseñas débiles, ausencia de MFA o almacenamiento inseguro de credenciales|
|Insecure Protocols|Uso de protocolos antiguos o sin cifrado, como FTP, Telnet o HTTP, cuando existen alternativas seguras|
|Network Segmentation Issues|Separación insuficiente entre zonas de seguridad, facilitando el movimiento lateral|
|Exposed Management Interfaces|Interfaces administrativas accesibles desde redes no autorizadas o desde internet|
|Missing Security Controls|Ausencia o configuración inadecuada de firewalls, IDS/IPS y controles de acceso|

Un puerto abierto no constituye por sí solo una vulnerabilidad. Debe analizarse qué servicio expone, si es necesario, cómo está configurado y quién puede acceder a él.

#### Proceso de evaluación

**1. Recolección de información**

Se reúnen rangos IP, dominios, nombres de sistemas y otros datos relevantes.

- **Métodos pasivos:** registros públicos, OSINT y documentación autorizada.
- **Métodos activos:** interacción directa con la red mediante descubrimiento y escaneos.

Esta fase permite construir una visión inicial del entorno antes de intentar interactuar con servicios específicos.

**2. Mapeo y enumeración**

Herramientas como Nmap ayudan a identificar:

- Hosts activos.
- Puertos abiertos.
- Servicios expuestos.
- Versiones y tecnologías.
- Posibles rutas de comunicación.

El resultado es un mapa inicial de la superficie de ataque. Después se debe profundizar en los servicios relevantes en lugar de tratar todos los hallazgos como si tuvieran el mismo riesgo.

**3. Análisis de vulnerabilidades**

Se buscan debilidades en los sistemas y servicios identificados. Nessus, OpenVAS y otros escáneres pueden detectar vulnerabilidades conocidas, pero sus resultados deben revisarse manualmente.

La validación permite:

- Confirmar que el hallazgo es real.
- Descartar falsos positivos.
- Comprobar si la vulnerabilidad aplica a la versión y configuración presentes.
- Determinar sus condiciones de explotación.
- Evaluar su impacto dentro del entorno concreto.

**4. Explotación controlada**

Cuando está autorizado, se prueba si una debilidad puede utilizarse para obtener acceso o demostrar un impacto concreto.

Por ejemplo, un servicio desactualizado podría requerir investigar vulnerabilidades específicas, mientras que un servicio FTP podría necesitar revisar configuraciones como el acceso anónimo.

Frameworks como Metasploit pueden facilitar estas pruebas, pero comprender la vulnerabilidad sigue siendo esencial. Ejecutar un exploit sin conocer su funcionamiento puede causar daños o producir resultados difíciles de interpretar.

**5. Post-explotación**

Si se obtiene acceso, se evalúa hasta dónde podría llegar un atacante:

- Privilegios disponibles.
- Posibilidad de escalada.
- Sistemas accesibles.
- Relaciones de confianza.
- Rutas de movimiento lateral.
- Recursos sensibles expuestos.

Estas actividades deben mantenerse dentro del alcance y evitar afectar la disponibilidad, integridad o confidencialidad más allá de lo necesario para demostrar el riesgo.

**6. Documentación**

Se registran las acciones, resultados y evidencias obtenidas durante todo el proceso. Esto permite reconstruir las cadenas de ataque y explicar al cliente no solo qué se comprometió, sino cómo fue posible y qué debe corregirse.

#### Herramientas y tecnologías

|Categoría|Herramientas|Propósito|
|---|---|---|
|Network Mapping|Nmap|Descubrimiento de hosts, puertos y servicios|
|Vulnerability Scanning|Nessus, OpenVAS|Identificación de vulnerabilidades conocidas|
|Exploitation|Metasploit Framework|Desarrollo y ejecución controlada de exploits|
|Packet Analysis|Wireshark|Captura y análisis de tráfico|
|Password Security|John the Ripper, Hashcat|Evaluación autorizada de la resistencia de contraseñas y hashes|
|Wireless Testing|Aircrack-ng|Evaluación de redes inalámbricas|

Las herramientas deben seleccionarse según el objetivo y las limitaciones de la prueba ,un escáner o herramienta más agresiva no necesariamente produce un mejor resultado.

#### Protocolos de red

Es importante comprender protocolos como lo puedn ser:

- TCP/IP.
- UDP.
- ICMP.
- HTTP.
- FTP.
- SSH.

Cada protocolo tiene su proposito, comportamientos y riesgos distintos. Conocer su funcionamiento nos permite interpretar escaneos, analizar tráfico y distinguir entre un comportamiento normal y una posible debilidad.

#### Wireless network testing

Las pruebas inalámbricas son un área especializada del network testing y pueden ser o pueden incluir algunas d las siguientes:

- Evaluación de cifrado WEP, WPA, WPA2 o WPA3.
- Revisión de mecanismos de autenticación.
- Identificación de configuraciones débiles.
- Detección de rogue access points.
- Análisis de la separación entre redes inalámbricas y recursos internos.

Suites de herramientas como Aircrack-ng pueden apoyar estas pruebas, siempre sobre redes propias o explícitamente autorizadas.

#### Errores frecuentes

- Apresurar la fase de reconocimiento y pasar por alto información importante.
- Confiar ciegamente en escáneres automatizados .
- No validar manualmente los hallazgos.
- Ejecutar exploits sin comprender su comportamiento.
- Trabajar aislado y no mantener comunicación con el cliente.
- No notificar oportunamente los hallazgos críticos.
- Documentar únicamente los éxitos y omitir intentos fallidos o falsos positivos.

Los intentos fallidos son importatnes porque aportan contexto nos muestran qué se evaluó, qué controles impidieron el ataque y qué áreas podrían requerir otra revisión.

### Cloud Security Testing (14/21)

El cloud security penetration testing evalúa vulnerabilidades y debilidades en infraestructuras, plataformas y aplicaciones desplegadas en la nube. Aunque comparte fundamentos con otras formas de pentesting, exige comprender los modelos de servicio, la gestión de identidades y las políticas del proveedor cloud.

La nube no elimina la responsabilidad de configurar correctamente los recursos: cambia qué componentes administra el proveedor y cuáles quedan bajo responsabilidad del cliente.

#### Modelos de servicio

|Modelo|Qué proporciona principalmente|Enfoque general de las pruebas|
|---|---|---|
|IaaS|Infraestructura como VMs, redes y almacenamiento|Sistemas, redes, almacenamiento, configuraciones e IAM|
|PaaS|Plataforma de desarrollo y ejecución|Frameworks, bases de datos, configuraciones de plataforma y aplicaciones|
|SaaS|Aplicación administrada como servicio|Seguridad de la aplicación, identidades, permisos y protección de datos|

Cada modelo distribuye las responsabilidades de forma diferente. Por eso no se puede trasladar exactamente la misma metodología de un entorno on-premises a todos los servicios cloud.

#### Diferencias frente al pentesting tradicional

**Modelo de responsabilidad compartida**

El proveedor y el cliente se reparten las responsabilidades de seguridad. La división depende del servicio utilizado.

El pentester debe identificar:

- Qué componentes pertenecen al cliente.
- Qué componentes administra el proveedor.
- Qué pruebas autoriza el cliente.
- Qué actividades permite la política de uso aceptable del proveedor.
- Qué recursos están expresamente fuera del alcance.

La autorización del cliente no sustituye las reglas del proveedor cloud. Ambas deben revisarse antes de probar.

**Naturaleza dinámica**

Los recursos cloud pueden crearse, modificarse o eliminarse automáticamente. Autoscaling, despliegues continuos e Infrastructure as Code pueden hacer que el entorno cambie durante el assessment.

Esto obliga a registrar con precisión qué recursos existían, cómo estaban configurados y cuándo se evaluaron.

**Identidad y controles de acceso**

Los entornos cloud suelen depender fuertemente de IAM, roles, políticas, tokens y federación de identidades. Una configuración excesivamente permisiva puede tener un impacto equivalente o mayor al de una vulnerabilidad en una VM.

#### Habilidades necesarias

- Conocimiento de AWS, Azure o Google Cloud, según el entorno.
- Comprensión de IAM y controles de acceso.
- Familiaridad con funciones de seguridad y herramientas nativas.
- Conocimiento de configuraciones incorrectas frecuentes.
- Infrastructure as Code y automatización.
- Contenedores como Docker y Kubernetes.
- Seguridad de APIs.
- Seguridad de aplicaciones web.
- Fundamentos de redes, sistemas operativos y scripting.

No todas las pruebas cloud requieren explotación tradicional. Muchas debilidades importantes surgen de permisos, configuraciones, exposición pública o relaciones de confianza entre servicios.

#### Componentes de un cloud penetration test

**1. Reconocimiento y enumeración**

Se identifican los recursos incluidos en el alcance:

- Servicios activos.
- Buckets y otros mecanismos de almacenamiento.
- Bases de datos.
- VMs y contenedores.
- Funciones serverless.
- APIs.
- Identidades, roles y políticas.

Las herramientas de enumeración ayudan a construir el inventario, pero sus resultados deben interpretarse considerando el contexto del entorno.

**2. Pruebas de controles de acceso**

Se revisa la implementación de IAM y los mecanismos de autenticación:

- Roles excesivamente permisivos.
- Políticas con privilegios innecesarios.
- Security groups mal configurados.
- Autenticación débil.
- Relaciones de confianza que podrían facilitar escalada de privilegios.

El principio de mínimo privilegio sirve como referencia: cada identidad debería tener únicamente los permisos necesarios para su función.

**3. Configuration assessment**

Se examinan los servicios en busca de configuraciones inseguras, por ejemplo:

- Almacenamiento accesible públicamente sin justificación.
- Bases de datos sin cifrado.
- Servicios expuestos innecesariamente.
- Configuraciones predeterminadas inseguras.
- Recursos sin las restricciones de acceso apropiadas.

La configuración debe evaluarse según su propósito: que un recurso sea público no implica automáticamente una vulnerabilidad si fue diseñado para publicar contenido no sensible.

**4. Network security testing**

Se revisan los componentes de red virtual:

- VPCs y redes virtuales.
- Subredes.
- Security groups.
- Network ACLs.
- Reglas de enrutamiento.
- Exposición de servicios.
- Segmentación entre entornos y cargas de trabajo.

El objetivo es determinar si las reglas limitan adecuadamente el acceso y reducen las posibilidades de movimiento lateral.

**5. Data security testing**

Se evalúan los mecanismos destinados a proteger la información:

- Cifrado en reposo y en tránsito.
- Gestión de llaves.
- Controles de acceso a datos.
- Data Loss Prevention (DLP).
- Protección de backups y snapshots.
- Registro y monitoreo de accesos.

No es necesario extraer datos sensibles reales para demostrar todos los hallazgos. La evidencia debe limitarse a lo requerido por el engagement.

**6. Application security testing**

Las aplicaciones cloud-native también pueden contener vulnerabilidades tradicionales. Se revisan:

- Código y lógica de negocio.
- APIs.
- Autenticación y autorización.
- Manejo de secretos.
- Integración con otros servicios cloud.
- Permisos asignados a las aplicaciones.

Una aplicación puede ser segura de forma aislada y volverse vulnerable por los permisos o recursos a los que tiene acceso.

#### Vulnerabilidades frecuentes

- Buckets o almacenamiento mal configurado que expone información.
- Permisos excesivos y políticas IAM inadecuadas.
- APIs inseguras que permiten acceso no autorizado o exposición de datos.
- Logging y monitoreo insuficientes.
- Contenedores ejecutados como root.
- Imágenes base desactualizadas.
- Segmentación de red deficiente.
- Security groups demasiado permisivos.
- Ausencia de cifrado en reposo o en tránsito.
- Secretos expuestos en código, configuraciones o pipelines.

La falta de logging no siempre concede acceso por sí misma, pero dificulta detectar, investigar y responder a incidentes, por lo que también representa un riesgo de seguridad.

#### Herramientas y tecnologías

|Categoría|Ejemplos|Uso|
|---|---|---|
|Evaluación nativa|Amazon Inspector, Azure Security Center|Evaluación de recursos y postura dentro del ecosistema del proveedor|
|Auditoría cloud|CloudSploit, ScoutSuite, Prowler|Revisión automatizada de configuraciones|
|Seguridad de contenedores|Clair, Trivy, Anchore|Análisis de imágenes y vulnerabilidades|
|Pruebas de APIs|Postman, Burp Suite|Inspección y prueba de peticiones, autenticación y controles de acceso|
|Herramientas tradicionales|Nmap, Metasploit y scripts|Enumeración y pruebas autorizadas cuando sean compatibles con las políticas aplicables|

Las herramientas automatizadas ayudan a revisar muchos recursos, pero no comprenden ni tienen criterio por sí solas acerca de la lógica del negocio ni el propósito de cada configuración. Los hallazgos deben validarse antes de reportarlos.

### Physical Security Testing (15/21)

El physical security penetration testing evalúa la eficacia de los controles físicos, las barreras y los procedimientos que protegen las instalaciones y los activos de una organización.

Su objetivo es identificar brechas que podrían permitir a un atacante eludir los controles y simular un acceso físico no autorizado. Estas pruebas se realizan con autorización explícita: el pentester no obtiene permiso para entrar donde quiera, sino para evaluar únicamente los escenarios definidos en el alcance.

#### Componentes de la seguridad física

El assessment puede abarcar:

- Perímetro del edificio.
- Cercas, puertas, portones y muros.
- Ventanas y otros puntos de entrada.
- Security checkpoints.
- Áreas restringidas.
- Ubicaciones donde se almacenan activos sensibles.
- Sistemas de vigilancia y detección de intrusos.
- Personal de seguridad y recepción.
- Procedimientos para visitantes y empleados.

La seguridad depende tanto de los dispositivos instalados como de su configuración, mantenimiento y aplicación práctica por parte del personal.

#### Evaluación del perímetro exterior

La revisión externa examina las barreras que delimitan la instalación y sus posibles puntos débiles.

Esto puede incluir:

- Estado y cobertura de cercas, muros y portones.
- Iluminación de accesos y zonas exteriores.
- Ubicación y cobertura de cámaras.
- Posibles puntos ciegos.
- Sistemas de detección de intrusos.
- Entradas secundarias o menos vigiladas.
- Áreas que podrían facilitar un acercamiento no detectado.

Una cámara instalada no garantiza cobertura efectiva: también importan su orientación, visibilidad, mantenimiento y la capacidad de respuesta ante lo que registra.

#### Sistemas de control de acceso

Los controles de acceso pueden incluir:

- Tarjetas y key cards.
- Lectores biométricos.
- PIN pads.
- Cerraduras mecánicas.
- Torniquetes y puertas controladas.
- Sistemas de gestión de visitantes.

El pentester evalúa tanto la tecnología como su implementación. Una cerradura robusta pierde valor si la puerta queda abierta, el marco es débil o el personal permite el paso sin verificar la identidad.

También se revisan riesgos como tailgating, puertas mal aseguradas, credenciales compartidas y procedimientos inconsistentes para visitantes.

#### Personal y procedimientos

Los guardias, recepcionistas y demás empleados forman parte del sistema de seguridad.

Durante un assessment autorizado se puede evaluar:

- Cumplimiento de los procedimientos.
- Verificación de credenciales.
- Gestión de visitantes.
- Respuesta ante actividad sospechosa.
- Aplicación uniforme de las políticas.
- Capacidad para escalar incidentes.

La ingeniería social puede utilizarse para comprobar estos controles, pero debe seguir reglas claras. El objetivo es mejorar los procesos y la formación, no humillar a los empleados ni exponerlos públicamente.

#### Metodología y enfoque

**1. Recolección de información**

Se utiliza OSINT y documentación autorizada para comprender la instalación. Las fuentes pueden incluir registros públicos, imágenes satelitales, sitios corporativos y redes sociales.

La información recolectada debe limitarse a lo necesario y manejarse respetando la privacidad de las personas.

**2. Observación**

Con la autorización correspondiente, se documentan aspectos como:

- Ubicación de cámaras.
- Puntos de entrada.
- Patrones generales de vigilancia.
- Horarios de mayor o menor actividad.
- Variaciones en los controles durante el día.
- Comportamiento de los procedimientos de acceso.

Realizar observaciones en distintos horarios puede mostrar diferencias que no serían visibles en una sola visita.

**3. Pruebas controladas**

El Statement of Work y las RoE deben definir qué técnicas están permitidas. Dependiendo del engagement, pueden evaluarse escenarios como:

- Manipulación de cerraduras.
- Clonación de tarjetas de acceso.
- Tailgating.
- Ingeniería social.
- Evasión de controles de visitantes.

No todas las técnicas son apropiadas para todas las instalaciones. Deben considerarse los riesgos para las personas, la propiedad, la continuidad del negocio y la privacidad.

**4. Documentación**

Se registran tanto los intentos exitosos como los fallidos:

- Fecha y hora.
- Área evaluada.
- Técnica autorizada utilizada.
- Resultado.
- Evidencia obtenida.
- Controles que funcionaron.
- Impacto potencial.
- Recomendaciones de mejora.

Los intentos fallidos también son útiles porque muestran qué controles resistieron la prueba y bajo qué condiciones.

#### Técnicas habituales

**Ingeniería social**

El tester puede simular el rol de un visitante legítimo para comprobar si el personal verifica identidad, autorización y propósito de la visita.

El escenario debe estar previamente aprobado. No se justifica cualquier engaño por el hecho de que exista un pentest físico.

**Evaluación de cerraduras**

Se analiza el tipo de cerradura, su instalación y su resistencia frente a técnicas de bypass autorizadas.

La manipulación de cerraduras debe realizarla personal competente, con permiso escrito y considerando la posibilidad de dañar el mecanismo o activar una respuesta de seguridad.

**Sistemas electrónicos**

La seguridad física moderna integra componentes electrónicos que también pueden evaluarse:

- Tarjetas RFID y mecanismos de clonación.
- Lectores y paneles de control.
- Integración entre sistemas de acceso y vigilancia.
- Protección de controladores y dispositivos.
- Respuesta ante fallos o pérdida de comunicación.

El objetivo no es únicamente abrir una puerta, sino comprender qué combinación de debilidades técnicas y procedimentales permitiría eludir el control.

#### Consideraciones legales y éticas

Las pruebas físicas requieren especialmente una autorización escrita, un alcance claro y procedimientos de emergencia.

Durante el engagement se debe:

- Respetar las leyes de privacidad.
- Evitar riesgos para personas y propiedades.
- No acceder a áreas excluidas.
- No interferir con servicios críticos.
- Detener las pruebas cuando lo indiquen las RoE.
- Proteger la información y evidencias obtenidas.

El tester debe portar la carta de autorización, conocida informalmente como *Get Out of Jail Free letter*. Debe incluir el alcance, la autorización del cliente, los contactos de emergencia y las ventanas de prueba.

Si personal de seguridad o autoridades detienen la actividad, el tester debe actuar con calma, no intentar evadirlos y seguir el procedimiento acordado para verificar el engagement. La carta ayuda a validar la prueba, pero no sustituye la cooperación ni garantiza que cualquier actividad fuera del alcance esté permitida.

### Social Engineering (16/21)

La ingeniería social se centra en el elemento humano de la ciberseguridad. Mientras que un exploit técnico aprovecha debilidades en sistemas o aplicaciones, la ingeniería social manipula comportamientos, emociones y relaciones de confianza para conseguir información o acceso.

Es una de las áreas más sensibles del penetration testing porque involucra directamente a personas. Una prueba mal planteada puede generar consecuencias legales, afectar la moral de los empleados y deteriorar la confianza dentro de la organización.

Por eso no basta con que un escenario funcione: también debe estar autorizado, ser proporcional y ejecutarse con medidas que eviten daños psicológicos, exposición innecesaria de información personal y represalias contra los participantes.

#### Principios psicológicos

|Principio|Cómo puede ser aprovechado|
|---|---|
|Autoridad|Las personas pueden obedecer sin cuestionar a alguien que aparenta ser un directivo, técnico o responsable|
|Urgencia|La presión por actuar rápidamente reduce el tiempo disponible para verificar una solicitud|
|Miedo|La preocupación por consecuencias negativas puede dificultar el pensamiento crítico|
|Curiosidad|El interés por conocer algo puede motivar clics, apertura de archivos o uso de dispositivos desconocidos|
|Confianza|Una relación o identidad creíble puede hacer que una solicitud parezca legítima|

Estos principios no significan que las personas sean irracionales o “el eslabón débil” por defecto. Muchas veces responden a señales que en otros contextos son normales y necesarias para trabajar.

El assessment debe evaluar el conjunto de procesos, verificaciones, cultura y controles que permite o impide el abuso, no limitarse a señalar quién “cayó”.

#### Técnicas comunes

**Phishing**

Consiste en mensajes engañosos que aparentan proceder de una fuente legítima. Buscan que el destinatario revele información o realice una acción perjudicial.

En un assessment deben definirse previamente los canales, destinatarios, contenido permitido, datos que pueden recolectarse y condiciones de finalización.

**Spear phishing**

Es una variante dirigida a personas o grupos concretos. Utiliza contenido personalizado a partir de información investigada sobre el objetivo.

Su carácter personalizado puede hacerlo más convincente, pero también aumenta la necesidad de controlar el uso de información personal y evitar escenarios excesivamente invasivos.

**Pretexting**

Consiste en construir un escenario o identidad ficticia para justificar una solicitud de información o acceso.

El pretexto suele apoyarse en investigación previa para resultar coherente. En una prueba profesional, el escenario debe estar documentado y aprobado antes de utilizarse.

**Baiting**

Aprovecha la curiosidad mediante objetos, archivos o dispositivos que la víctima podría querer examinar. Un ejemplo clásico es el uso de dispositivos USB abandonados.

En un assessment deben emplearse artefactos controlados y seguros, sin introducir malware real ni poner en riesgo los sistemas de la organización.

**Ingeniería social física**

Busca eludir controles de acceso físico mediante técnicas como:

- Tailgating.
- Suplantación de visitantes o trabajadores.
- Pretextos relacionados con entregas o mantenimiento.
- Uso de credenciales ficticias autorizadas para la prueba.

Puede requerir combinar varias técnicas, pero siempre dentro de los escenarios aprobados. Si surge riesgo para una persona o para la operación, la prueba debe detenerse.

#### Realización de un assessment

**1. Reconocimiento**

Se estudia el entorno autorizado para comprender:

- Estructura organizativa.
- Roles relevantes.
- Procesos internos.
- Canales de comunicación.
- Prácticas de seguridad existentes.
- Contexto en el que se desarrollarán los escenarios.

Las fuentes OSINT pueden incluir redes sociales, sitios corporativos, redes profesionales, registros públicos y publicaciones del sector.

Recolectar información públicamente accesible no elimina las obligaciones de privacidad. Solo debe utilizarse la información necesaria y permitida para el assessment.

**2. Diseño de escenarios**

Los escenarios se construyen según los objetivos y riesgos de la organización.

Deben ser:

- Realistas y representativos de amenazas relevantes.
- Suficientemente desafiantes para evaluar los controles.
- Proporcionales al propósito del engagement.
- Adecuados al contexto de los participantes.
- Diseñados para minimizar daños y exposición de datos.

Un escenario más cruel, invasivo o vergonzoso no es necesariamente una mejor prueba.

**3. Autorización y planificación**

Antes de ejecutar cualquier actividad deben documentarse y aprobarse:

- Objetivos.
- Alcance y exclusiones.
- Personas o grupos incluidos.
- Escenarios y canales.
- Identidades o pretextos permitidos.
- Datos que podrían obtenerse.
- Medidas para proteger esa información.
- Contactos de emergencia.
- Criterios para detener la prueba.
- Procedimiento de notificación y cierre.

La autorización escrita funciona como protección legal y como marco para mantener el assessment controlado y profesional.

**4. Ejecución y documentación**

Durante la prueba se registran las acciones y resultados sin recolectar más información de la necesaria.

La documentación debe distinguir:

- Qué ocurrió realmente.
- Qué controles funcionaron.
- Qué oportunidades de verificación existían.
- Qué factores facilitaron el resultado.
- Qué impacto podría tener un ataque real.

El análisis debe centrarse en mejorar los controles, no en elaborar rankings públicos de empleados que acertaron o fallaron.

#### Consideraciones éticas

La ingeniería social puede producir efectos que un escáner técnico no genera:

- Malestar psicológico.
- Sensación de traición o humillación.
- Exposición de información personal.
- Pérdida de confianza entre compañeros.
- Deterioro de la relación con la dirección o seguridad.
- Temor a represalias laborales.

Por eso el pentester debe:

- Proteger la información obtenida.
- Limitar quién puede acceder a los resultados individuales.
- Evitar escenarios que exploten temas personales innecesariamente.
- Revelar su identidad y detener la prueba si la situación puede volverse peligrosa.
- Comunicar los resultados con lenguaje objetivo y no acusatorio.
- Apoyar un debrief que refuerce el aprendizaje.

La organización también debe establecer mecanismos de apoyo para los empleados afectados y evitar que el assessment se utilice como excusa para castigar o ridiculizar.

### Mobile Security Testing (17/21)

El mobile security testing evalúa la seguridad de aplicaciones, dispositivos y servicios utilizados en entornos móviles. Es especialmente importante cuando estos dispositivos acceden a datos corporativos, información de clientes o sistemas internos.

Su relevancia ha aumentado por:

- **BYOD:** dispositivos personales que acceden a recursos empresariales.
- **Trabajo remoto:** más conexiones móviles a redes y servicios corporativos.
- **Coste de las brechas:** multas, consecuencias legales y daño reputacional.
- **Compliance:** requisitos de privacidad y protección de datos.
- **Amenazas:** malware, phishing y vulnerabilidades específicas de plataformas móviles.

Las organizaciones necesitan combinar políticas de uso, gestión de dispositivos, configuraciones seguras y evaluaciones periódicas sin obstaculizar innecesariamente el trabajo.

#### Superficie de ataque móvil

Una aplicación móvil no es únicamente el software instalado en el teléfono. También puede interactuar con APIs, backends, servicios cloud, otros componentes del sistema y hardware del dispositivo.

Áreas importantes:

- Almacenamiento local de datos.
- Comunicación con servicios remotos.
- Inter-Process Communication (IPC).
- Permisos de la aplicación.
- Componentes expuestos por la plataforma.
- Uso de cámara, micrófono, ubicación y otros sensores.
- Mecanismos de seguridad de Android o iOS.
- Autenticación y autorización en el backend.

Estas interacciones crean riesgos distintos a los de una aplicación de escritorio o web tradicional. Por ejemplo, un backend puede estar bien protegido mientras la aplicación almacena tokens sin protección en el dispositivo.

#### Preparación del entorno de pruebas

El entorno puede incluir dispositivos físicos, emuladores o simuladores, según las necesidades del assessment.

- En Android es útil disponer de dispositivos rooted y non-rooted.
- En iOS puede ser beneficioso contar con dispositivos jailbroken y non-jailbroken, aunque no siempre sea necesario.
- Los dispositivos de prueba deben separarse de cuentas y datos personales.

Herramientas habituales:

|Categoría|Ejemplos|Uso|
|---|---|---|
|Interacción con Android|Android Debug Bridge (ADB)|Instalación, depuración, logs y comunicación con el dispositivo|
|Reverse engineering|JADX, Ghidra|Análisis de aplicaciones y código|
|Análisis de red|Burp Suite|Intercepción y estudio de comunicaciones HTTP/S|
|Depuración|Herramientas específicas de cada plataforma|Observación y diagnóstico del comportamiento|
|Análisis dinámico|Frida, Objection|Instrumentación y evaluación de la aplicación en ejecución|

ADB es una herramienta de comunicación y depuración, no una solución MDM. La gestión de flotas y políticas empresariales corresponde a plataformas de Mobile Device Management.

#### Android Security Testing

Una aplicación Android se distribuye normalmente como un **APK**, que contiene código, recursos y el archivo manifest.

El **AndroidManifest.xml** es especialmente relevante porque declara:

- Permisos solicitados.
- Componentes de la aplicación.
- Componentes exportados.
- Configuraciones de seguridad.
- Requisitos y capacidades utilizadas.

Revisarlo permite construir una primera visión de la superficie de ataque antes de ejecutar la aplicación.

**Análisis estático**

Consiste en examinar el paquete y su contenido sin depender de su ejecución.

Puede ayudar a identificar:

- Credenciales o secretos hardcodeados.
- Prácticas inseguras de almacenamiento.
- Componentes expuestos.
- Configuraciones incorrectas.
- Problemas en la lógica.
- Uso inseguro de criptografía.
- Endpoints y servicios con los que se comunica.

JADX permite descompilar el APK y obtener una representación legible del código Java/Kotlin. Esa representación facilita el análisis, pero no siempre reproduce exactamente el código fuente original.

**Análisis dinámico**

Consiste en ejecutar la aplicación y observar su comportamiento:

- Tráfico de red.
- Operaciones sobre el sistema de archivos.
- Uso de permisos.
- Comunicación entre componentes.
- Manejo de sesiones.
- Comportamiento de funciones en runtime.

Frida permite instrumentar funciones y modificar su comportamiento durante las pruebas. Esto ayuda a comprender cómo se implementan los controles, pero debe utilizarse únicamente en aplicaciones y entornos autorizados.

#### iOS Security Testing

iOS utiliza un modelo más restrictivo que Android, pero eso no vuelve inmunes a sus aplicaciones.

Sus aplicaciones se distribuyen como archivos **IPA**. Los paquetes procedentes de la App Store suelen estar cifrados, por lo que ciertos análisis pueden requerir obtener una versión autorizada para pruebas o utilizar procedimientos específicos de desencriptado.

El modelo de seguridad de iOS incluye:

- Sandboxing.
- Code signing.
- Controles de permisos.
- Protección de datos.
- Mecanismos de seguridad implementados en hardware y software.

Áreas que merecen especial atención:

- Uso de Keychain y Data Protection.
- Implementación de certificate pinning.
- Almacenamiento local.
- Manejo de URL schemes.
- Integración de Touch ID o Face ID.
- Comunicación con backends.
- Componentes expuestos e IPC.

Frida y Objection pueden ayudar a evaluar determinados controles en runtime. La autenticación biométrica tampoco debe analizarse únicamente en el dispositivo: el backend debe seguir aplicando autorización correctamente.

#### Vulnerabilidades móviles comunes

**Almacenamiento inseguro**

Puede incluir tokens, información personal o datos empresariales guardados:

- En texto plano.
- Con cifrado débil o implementado incorrectamente.
- En ubicaciones accesibles para otras aplicaciones o backups.
- En logs, cachés o archivos temporales.
- Junto a claves criptográficas disponibles en el propio cliente.

**Comunicación de red débil**

Algunos problemas frecuentes son:

- Validación incorrecta de certificados SSL/TLS.
- Certificate pinning mal implementado.
- Envío de información sensible por canales inseguros.
- Confianza excesiva en certificados o conexiones controladas por el usuario.

Los ataques Man-in-the-Middle siguen siendo relevantes durante las pruebas, aunque requieren una configuración adecuada debido a los controles de las plataformas.

**Inyecciones del lado del cliente**

Aunque su contexto cambia respecto a una aplicación web, pueden existir:

- SQL injection en bases de datos locales.
- JavaScript injection en WebViews.
- Inyecciones mediante componentes o interfaces específicas de la plataforma.

La existencia de una entrada no basta: debe analizarse qué intérprete la procesa, qué privilegios tiene y qué impacto puede alcanzar.

**Problemas de autenticación y autorización**

Una aplicación puede ocultar botones o funciones en el cliente sin que eso impida llamar directamente al backend. Por eso deben revisarse tanto la aplicación como las APIs.

El servidor no debe confiar en que una operación es válida únicamente porque la aplicación móvil afirma que el usuario ya se autenticó.

#### Técnicas avanzadas

Con una base sólida se pueden abordar:

- Análisis de componentes nativos.
- Revisión de implementaciones criptográficas propias.
- Evaluación de mecanismos complejos de autenticación.
- Instrumentación en runtime.
- Análisis de root o jailbreak detection.
- Evaluación de anti-debugging.
- Revisión de validaciones realizadas únicamente en el cliente.

Estas técnicas permiten comprender cómo se comportan los controles, pero no convierten una validación client-side en una barrera de seguridad suficiente.

### Reverse Engineering (18/21)

El reverse engineering consiste en analizar un software, sistema o aplicación para comprender su estructura, componentes y funcionamiento partiendo del producto ya construido.

En forward engineering se parte de requisitos y diseño para crear una solución; en reverse engineering se parte del resultado final y se trabaja hacia atrás para entender cómo fue implementado.

Para un pentester resulta útil cuando:

- No existe código fuente disponible.
- La documentación es incompleta o inexistente.
- Se necesita comprender un mecanismo de seguridad.
- Hay que analizar un protocolo propietario.
- Se investigan vulnerabilidades en un binario o aplicación móvil.
- Se estudia el comportamiento de malware en un entorno controlado.

El objetivo no es simplemente obtener código descompilado, sino construir una explicación verificable de cómo funciona el programa.

#### Conocimientos necesarios

**Programación**

Comprender los lenguajes relacionados con la plataforma facilita interpretar la lógica recuperada:

- C/C++ para software nativo y componentes de bajo nivel.
- Java o Kotlin para Android.
- Swift para iOS.
- Otros lenguajes según el objetivo.

No siempre se obtiene el lenguaje original, pero conocer sus estructuras y convenciones ayuda a reconocer patrones.

**Assembly y arquitectura**

Muchos análisis terminan trabajando con instrucciones de bajo nivel. Por eso se necesita comprender:

- Arquitectura del procesador.
- Registros.
- Instrucciones.
- Calling conventions.
- Direccionamiento de memoria.
- Funciones y flujo de ejecución.

**Sistemas operativos**

Los programas interactúan constantemente con el sistema operativo. Son importantes conceptos como:

- Gestión de memoria.
- Procesos e hilos.
- System calls.
- Permisos.
- Carga de ejecutables y bibliotecas.
- Manejo de archivos y red.

**Desarrollo de software**

Los design patterns, data structures y algorithms permiten reconocer funcionalidades incluso cuando los nombres originales de clases, variables o funciones se han perdido.

**Plataformas móviles y redes**

En Android e iOS también hay que entender sus arquitecturas, sandboxing, code signing, cifrado y mecanismos de protección.

Si la aplicación se comunica con servidores, el conocimiento de protocolos y APIs ayuda a relacionar el comportamiento local con las operaciones remotas.

#### Compilación y ejecución

En un programa nativo, el código fuente puede compilarse a machine code que el procesador ejecuta mediante instrucciones específicas de su arquitectura.

No todos los lenguajes siguen exactamente ese modelo:

- Java y Kotlin suelen producir bytecode para una máquina virtual.
- Los lenguajes .NET producen Intermediate Language.
- Algunos lenguajes interpretados ejecutan código mediante un intérprete.
- Una aplicación puede combinar componentes nativos, gestionados e interpretados.

Por eso las herramientas y el resultado del análisis dependen de la tecnología utilizada. Un descompilador intenta reconstruir una representación de alto nivel, pero normalmente no recupera el código fuente original exacto.

#### Organización de la memoria

|Región o mecanismo|Función general|
|---|---|
|Stack|Gestiona llamadas a funciones, contexto de ejecución y variables locales según la arquitectura y calling convention|
|Heap|Almacena memoria reservada dinámicamente durante la ejecución|
|Segmento de código|Contiene las instrucciones ejecutables|
|Segmentos de datos|Almacenan datos globales o estáticos, según su tipo y estado de inicialización|

Comprender esta organización ayuda a seguir el flujo del programa, interpretar operaciones en memoria y analizar vulnerabilidades relacionadas con su manejo.

#### Herramientas

|Categoría|Ejemplos|Propósito|
|---|---|---|
|Disassemblers|IDA Pro, Ghidra, Radare2|Traducir machine code a assembly para analizarlo|
|Debuggers|GDB, WinDbg, x64dbg|Observar ejecución, breakpoints, registros y memoria|
|Decompilers|dnSpy, ILSpy, JADX|Reconstruir una representación de alto nivel del programa|

**Disassembler:** muestra instrucciones de bajo nivel. Es útil para analizar binarios nativos, aunque la interpretación requiere conocimiento de assembly y arquitectura.

**Debugger:** permite observar el programa mientras se ejecuta, pausarlo y estudiar cómo cambian memoria, registros y flujo de control.

**Decompiler:** genera una aproximación más legible de la lógica. Puede acelerar mucho el análisis, pero su salida puede contener errores, nombres artificiales o estructuras distintas a las originales.

Las herramientas se complementan: una vista descompilada puede orientar el análisis, mientras que el assembly y la ejecución real permiten verificar lo que realmente hace el programa.

#### Análisis estático y dinámico

|Enfoque|Cómo funciona|Qué aporta|
|---|---|---|
|Estático|Examina el programa sin ejecutarlo|Estructura, funciones, strings, imports, recursos y flujo potencial|
|Dinámico|Ejecuta el programa y observa su comportamiento|Llamadas, memoria, comunicaciones y flujo real durante la ejecución|

**Análisis estático**

Permite obtener una visión general antes de interactuar con el programa. Puede incluir:

- Revisión del formato del ejecutable.
- Identificación de funciones.
- Análisis de imports y dependencias.
- Estudio de strings y recursos.
- Reconstrucción del control flow.
- Búsqueda de credenciales o validaciones.
- Identificación de áreas que merecen análisis dinámico.

Su limitación es que el código ofuscado, empaquetado o generado en runtime puede ser difícil de interpretar sin ejecutarlo.

**Análisis dinámico**

Permite observar qué ocurre realmente:

- Uso de memoria.
- Llamadas a funciones.
- Parámetros y valores devueltos.
- Operaciones de red y archivos.
- Comportamiento de algoritmos.
- Mecanismos de cifrado.
- Respuesta a debuggers o instrumentación.

Debe ejecutarse en un entorno controlado. Si la muestra puede ser maliciosa, se requieren aislamiento, snapshots, restricciones de red y procedimientos específicos de análisis.

Ninguno de los dos enfoques sustituye completamente al otro: el estático ayuda a planificar qué observar y el dinámico permite confirmar hipótesis.

#### Escenarios habituales

**Malware analysis**

El reverse engineering ayuda a comprender capacidades, persistencia, comunicaciones e indicadores de compromiso. En defensa, este conocimiento permite mejorar detecciones y respuesta.

El análisis de malware no debe realizarse en el equipo de trabajo normal ni conectado directamente a redes sensibles.

**Validaciones de autenticación**

Puede revelar comprobaciones débiles, decisiones realizadas únicamente en el cliente o credenciales embebidas.

Encontrar una validación vulnerable no demuestra por sí solo su impacto completo: también debe evaluarse qué controles aplica el servidor.

**Protocol analysis**

Algunas aplicaciones utilizan protocolos propietarios o poco documentados. Analizar el cliente puede ayudar a comprender:

- Formato de mensajes.
- Autenticación.
- Serialización.
- Cifrado.
- Secuencia de comunicación.

Esto puede facilitar pruebas del servicio y desarrollo de herramientas propias dentro del alcance autorizado.

**Protecciones y plataformas**

El software moderno puede utilizar obfuscation, packing y anti-debugging para dificultar el análisis. Estas técnicas no significan automáticamente que el programa sea malicioso; también se emplean para proteger propiedad intelectual o dificultar manipulaciones.

Cada plataforma plantea desafíos distintos:

- Las aplicaciones móviles combinan componentes gestionados y nativos.
- Los sistemas embebidos pueden requerir hardware, firmware y arquitecturas específicas.
- Los binarios de escritorio varían según sistema operativo, compilador y arquitectura.

### Utilización de los resultados de un penetration test (19/21)

Descubrir vulnerabilidades es solamente el comienzo. El valor duradero de un penetration test está en ayudar al cliente a comprender los hallazgos, priorizarlos y corregirlos de manera viable.

El trabajo del pentester se extiende durante el ciclo de remediación: comunicar el riesgo, proponer soluciones, resolver dudas, evaluar alternativas y verificar que las correcciones funcionen.

#### Comprensión del contexto del cliente

Antes de formular recomendaciones hay que entender el entorno y las limitaciones de la organización:

- Recursos disponibles.
- Experiencia del equipo técnico.
- Presupuesto.
- Controles de seguridad existentes.
- Dependencia de sistemas legacy.
- Prioridades y operaciones del negocio.
- Tolerancia al riesgo.
- Requisitos regulatorios.

Una solución adecuada para una empresa grande puede ser inviable para una organización pequeña. Recomendar la opción técnicamente más completa no siempre significa recomendar la más útil.

Las medidas deben equilibrar seguridad, operación y recursos. Cuando la corrección principal no pueda aplicarse inmediatamente, pueden evaluarse controles compensatorios que reduzcan el riesgo temporalmente.

#### Comunicación de los hallazgos

La forma de comunicar una vulnerabilidad influye directamente en la probabilidad de que se entienda y corrija.

**Resumen ejecutivo**

Debe presentar los hallazgos más importantes en términos de negocio:

- Qué riesgos enfrenta la organización.
- Qué activos o procesos podrían verse afectados.
- Cuáles son las consecuencias potenciales.
- Qué hallazgos requieren atención prioritaria.

Para audiencias no técnicas se debe evitar jargon innecesario. El objetivo no es ocultar el detalle, sino explicar por qué el hallazgo importa.

**Hallazgos técnicos**

El equipo técnico necesita información suficiente para comprender, reproducir y corregir cada problema:

- Descripción clara.
- Detalles técnicos.
- Activos afectados.
- Evidencia.
- Pasos de reproducción.
- Impacto.
- Severidad.
- Recomendaciones de remediación.

Las capturas y logs deben respaldar el hallazgo sin exponer información sensible innecesaria.

#### Componentes de cada hallazgo

**Descripción y detalles técnicos**

Se explica qué es la vulnerabilidad, cómo fue identificada y bajo qué condiciones aparece. La descripción debe permitir que otra persona comprenda el problema sin depender únicamente del nombre que le asignó un escáner.

**Análisis de impacto para el negocio**

No basta con nombrar la vulnerabilidad. Debe explicarse qué consecuencias podría tener:

- Exposición o robo de datos.
- Interrupción de operaciones.
- Acceso no autorizado.
- Fraude o pérdidas financieras.
- Incumplimiento regulatorio.
- Daño reputacional.
- Compromiso de otros sistemas.

El impacto debe relacionarse con los activos y procesos reales del cliente, evitando tanto minimizar el riesgo como exagerarlo sin evidencia.

**Risk rating y priorización**

La prioridad debe considerar tanto la probabilidad de explotación como el impacto. Frameworks como CVSS ayudan a comunicar severidad técnica de forma estandarizada, pero no sustituyen el análisis del contexto empresarial.

Una vulnerabilidad con una puntuación alta puede tener menor prioridad si el activo está aislado y existen controles eficaces; otra con puntuación menor puede ser urgente si afecta un proceso crítico o ya está siendo explotada.

#### Estructura de un hallazgo técnico

La tabla resume qué debe documentarse. Es una plantilla descriptiva, no un hallazgo completo:

|Campo|Qué debe contener|
|---|---|
|**Título del hallazgo**|Nombre claro y específico de la vulnerabilidad, evitando títulos ambiguos o genéricos|
|**Severidad**|Nivel de riesgo asignado y criterio utilizado para justificarlo, considerando probabilidad, impacto y contexto|
|**CWE**|Identificador de la categoría de debilidad relacionada, cuando aplique, con enlace a su definición oficial|
|**Puntuación CVSS 3.1**|Puntuación obtenida y vector utilizado para calcularla, de modo que la valoración pueda revisarse y reproducirse|
|**Descripción**|Explicación técnica de la vulnerabilidad, causa raíz, condiciones necesarias, forma en que fue identificada y evidencia que confirma su existencia|
|**Impacto de seguridad**|Consecuencias técnicas y empresariales que podría producir su explotación, diferenciando el impacto demostrado del impacto potencial|
|**Dominio o activos afectados**|Dominios, sistemas, aplicaciones, URLs, IP u otros recursos afectados, identificados con la precisión necesaria para localizar el problema|
|**Evidencia y reproducción**|Capturas, logs, peticiones y pasos controlados que permitan validar el hallazgo sin exponer información innecesaria|
|**Mitigación y remediación**|Acciones concretas para corregir la causa raíz, medidas temporales si la solución no es inmediata y referencias oficiales cuando estén disponibles|

No todos los hallazgos requieren exactamente los mismos campos, pero la información debe ser suficiente para que el cliente pueda localizar, comprender, priorizar y corregir el problema.

#### Planes de remediación prácticos

Cada recomendación debe ser específica y accionable. Indicar únicamente «actualizar» o «parchear el sistema» deja demasiadas preguntas abiertas.

Cuando sea posible, se debe precisar:

- Qué parche o versión corrige el problema.
- Qué configuración debe modificarse.
- En qué activos debe aplicarse.
- Qué dependencias o pruebas previas requiere.
- Dónde encontrar documentación oficial.
- Qué riesgo permanece después de aplicar la medida.

También conviene diferenciar:

|Horizonte|Propósito|
|---|---|
|Corto plazo|Reducir rápidamente la exposición mediante correcciones sencillas, restricciones temporales o controles compensatorios|
|Largo plazo|Eliminar la causa raíz mediante cambios de arquitectura, procesos, desarrollo o administración|

Una mitigación temporal reduce el riesgo, pero no debe presentarse como equivalente a una corrección definitiva si la causa sigue presente.

#### Acompañamiento durante la remediación

Entregar el reporte no necesariamente cierra el trabajo del pentester. El apoyo puede incluir:

- Responder preguntas técnicas.
- Explicar los pasos de reproducción.
- Orientar la implementación de soluciones.
- Evaluar controles compensatorios.
- Ayudar a priorizar según recursos disponibles.
- Aclarar qué riesgos quedan aceptados o pendientes.
- Realizar retesting.

El pentester asesora y valida; el cliente conserva la responsabilidad de decidir, implementar y operar los cambios en sus sistemas.

#### Verificación y seguimiento

La corrección debe comprobarse mediante un proceso definido de retesting.

Se debe documentar:

- Qué hallazgo se volvió a probar.
- Qué metodología se utilizó.
- Qué cambios implementó el cliente.
- Qué resultado se obtuvo.
- Si la vulnerabilidad quedó corregida total o parcialmente.
- Si apareció un nuevo problema.

En proyectos grandes puede utilizarse una verificación por fases. Esto permite corregir y validar grupos manejables de hallazgos en lugar de esperar a que toda la organización termine antes de comprobar cualquier avance.

#### Mejoras de seguridad a largo plazo

Además de corregir vulnerabilidades individuales, los resultados pueden revelar problemas repetitivos o sistémicos.

Las recomendaciones pueden orientarse a:

- Programas de security awareness.
- Políticas y procedimientos internos.
- Planes de respuesta a incidentes.
- Monitoreo continuo.
- Secure development practices.
- Revisión de configuraciones.
- Gestión de activos y vulnerabilidades.

Si varias vulnerabilidades comparten una misma causa, corregirlas una por una sin cambiar el proceso que las originó probablemente permitirá que vuelvan a aparecer.

#### Obstáculos durante la remediación

El cliente puede enfrentar limitaciones de presupuesto, tecnología, sistemas legacy o resistencia al cambio. Ante esto, el pentester debe proponer alternativas realistas sin ocultar el riesgo restante.

La seguridad perfecta rara vez es alcanzable. El objetivo es mejorar la postura de seguridad mediante una gestión del riesgo que sea comprensible, medible y compatible con las necesidades del negocio.

### Rutina diaria de un penetration tester (20/21)

El trabajo diario de un pentester se parece poco a la imagen de Hollywood: no consiste en escribir frenéticamente mientras aparecen alertas y exploits en varias pantallas. La práctica profesional es estructurada, metódica y requiere tanta documentación y comunicación como conocimiento técnico.

La rutina cambia según la empresa, el equipo, la especialización y la fase del proyecto. Un día puede dedicarse a reconocimiento, otro a explotación y otro completamente a preparar un engagement, redactar un reporte o realizar un retest.

#### Habilidades que atraviesan la jornada

Independientemente de las tareas del día, el trabajo exige:

- Paciencia para investigar sin saltar directamente a conclusiones.
- Atención al detalle para detectar configuraciones o comportamientos anómalos.
- Capacidad para registrar acciones y evidencias.
- Pensamiento crítico para validar resultados.
- Comunicación clara con perfiles técnicos y no técnicos.
- Organización para cumplir alcance, tiempos y entregables.
- Conducta ética al manejar accesos e información sensible.

La explotación puede ser una parte visible del trabajo, pero no representa toda la jornada ni necesariamente su parte más extensa.

#### Inicio del día

La jornada puede comenzar revisando novedades de seguridad relevantes para los proyectos actuales o próximos:

- Nuevas vulnerabilidades.
- Actualizaciones de proveedores.
- Técnicas de ataque.
- Parches y advisories.
- Cambios en tecnologías utilizadas por el cliente.

El propósito no es leer noticias indiscriminadamente, sino identificar información que pueda modificar la prioridad o el enfoque de las pruebas.

Después puede realizarse una sesión de planificación:

- Revisar objetivos y alcance.
- Confirmar exclusiones y ventanas.
- Consultar las notas del día anterior.
- Seleccionar los siguientes activos o hipótesis.
- Coordinar actividades con el equipo.
- Preparar herramientas y entorno.
- Ajustar la metodología según la información disponible.

Durante el pre-engagement, esta planificación puede ocupar gran parte de la jornada.

#### Reconocimiento y vulnerability assessment

Una fase inicial de trabajo técnico puede centrarse en comprender el objetivo:

- Consultar fuentes públicas.
- Revisar documentación proporcionada.
- Identificar hosts, servicios y aplicaciones.
- Analizar tecnologías y configuraciones.
- Construir un mapa del entorno.
- Registrar posibles puntos de interés.

Después pueden utilizarse escáneres para descubrir vulnerabilidades o debilidades conocidas. Los resultados automatizados sirven como punto de partida, no como hallazgos finales.

El tester debe revisar si cada resultado aplica realmente al activo, a su versión y a su configuración antes de dedicar tiempo a explotarlo o reportarlo.

#### Pruebas manuales

Las pruebas manuales permiten investigar lo que las herramientas no pueden interpretar por sí solas:

- Validar vulnerabilidades.
- Descartar falsos positivos.
- Analizar lógica de negocio.
- Relacionar varias debilidades.
- Probar hipótesis específicas.
- Desarrollar scripts cuando sean necesarios.
- Evaluar el impacto de forma controlada.

Si el alcance lo permite, también pueden ejecutarse técnicas de explotación o escenarios de ingeniería social previamente aprobados.

Esta fase requiere creatividad, pero no improvisación fuera de control. Cada acción debe respetar las RoE y quedar documentada.

#### Análisis y documentación

La documentación no debe posponerse hasta el final del proyecto. Durante el día se organizan:

- Acciones ejecutadas.
- Herramientas y configuraciones utilizadas.
- Resultados obtenidos.
- Evidencias.
- Intentos fallidos.
- Falsos positivos descartados.
- Sistemas afectados.
- Impacto demostrado y potencial.
- Pendientes para continuar después.

Posteriormente, los hallazgos se transforman en contenido útil para el reporte:

- Descripción técnica.
- Pasos de reproducción.
- Evidencia suficiente.
- Valoración del riesgo.
- Impacto para el negocio.
- Recomendaciones de remediación.

No se trata de copiar la salida de una herramienta, sino de explicar qué significa y qué debe hacer el cliente.

#### Comunicación durante el día

El pentester mantiene contacto con el cliente o el equipo interno para:

- Informar el progreso.
- Coordinar ventanas y accesos.
- Resolver dudas sobre el alcance.
- Confirmar comportamientos inesperados.
- Explicar hallazgos.
- Escalar problemas que requieran atención inmediata.

Una vulnerabilidad crítica o una afectación a producción no debe esperar varios días hasta el reporte final si las RoE exigen notificación inmediata.

#### Cierre y aprendizaje continuo

Al terminar la jornada conviene dejar el trabajo organizado:

- Notas actualizadas.
- Evidencias almacenadas de forma segura.
- Estado de cada hipótesis.
- Próximos pasos definidos.
- Incidentes o dudas comunicados.
- Información sensible protegida.

Fuera del horario de trabajo, muchos profesionales continúan aprendiendo mediante cursos, laboratorios, blogs, investigación o programas de bug bounty. Estas actividades deben mantenerse dentro de sus respectivos alcances y nunca mezclar datos o accesos de clientes con proyectos personales.

El aprendizaje continuo forma parte de la profesión porque las tecnologías y amenazas cambian. Sin embargo, también requiere descanso y límites sostenibles: estar disponible permanentemente no es una condición para ser competente.

### Penetration Testing como profesión (21/21)

El pen testing ha pasado de ser un rol técnico muy especializado a formar parte de las estrategias modernas de ciberseguridad. Las organizaciones necesitan evaluar sus defensas frente a amenazas reales, lo que crea oportunidades en empresas, consultoras, entidades gubernamentales y equipos internos de seguridad.

Es una profesión exigente: combina conocimientos técnicos, análisis, documentación, comunicación y responsabilidad sobre información sensible. También ofrece distintas rutas de crecimiento y especialización.

#### Oportunidades y desarrollo profesional

Los pentesters pueden trabajar en:

- Consultoras de seguridad.
- Empresas con equipos internos.
- Proveedores de servicios gestionados.
- Entidades gubernamentales.
- Organizaciones financieras, tecnológicas o industriales.
- Prácticas independientes de consultoría.

No todas las personas comienzan directamente como penetration testers. Algunas rutas previas habituales son:

- Soporte y administración de sistemas.
- Redes.
- Desarrollo de software.
- Blue Team o SOC.
- Roles generales de seguridad.
- IT y otras posiciones técnicas.

Con experiencia se puede avanzar hacia roles senior, liderazgo de equipos, consultoría especializada, arquitectura de seguridad o dirección de seguridad. También existen modalidades de empleo a tiempo completo y trabajo independiente, cada una con responsabilidades distintas.

#### Mercado junior

Encontrar una primera oportunidad puede ser difícil, especialmente cuando una vacante denominada *entry-level* exige varios años de experiencia profesional.

Conviene buscar organizaciones que:

- Reconozcan que el aprendizaje continúa dentro del puesto.
- Valoren fundamentos, potencial y evidencia práctica.
- Ofrezcan mentoría y revisión del trabajo.
- Proporcionen herramientas, alcance y procesos adecuados.
- Tengan expectativas coherentes con un rol junior.

Una vacante exigente no siempre es imposible, pero tampoco conviene aceptar condiciones donde se espere que una persona sin experiencia asuma sola toda la responsabilidad sin supervisión ni recursos.

Los labs, proyectos personales, certificaciones y writeups permitidos pueden demostrar habilidades, pero no sustituyen completamente la experiencia trabajando con clientes, restricciones reales y equipos multidisciplinarios.

#### Habilidades y cualificaciones

La profesión requiere tres grupos de capacidades:

|Grupo|Ejemplos|
|---|---|
|Conocimientos técnicos|Redes, sistemas operativos, web, scripting, seguridad y herramientas|
|Pensamiento analítico|Resolución de problemas, validación de hipótesis, creatividad y atención al detalle|
|Soft skills|Comunicación, report writing, gestión del tiempo, trabajo en equipo y trato con clientes|

La educación formal en informática o ciberseguridad puede ayudar, pero no es la única vía. También existen profesionales formados mediante autoestudio, práctica controlada y certificaciones.

La comunicación escrita y verbal es indispensable. Un hallazgo técnicamente importante pierde valor si no puede explicarse al equipo que debe corregirlo o a la dirección que debe asignar recursos.

#### Beneficios de la profesión

**Estimulación intelectual**

Cada entorno puede presentar tecnologías, restricciones y problemas diferentes. La profesión obliga a investigar y adaptar el enfoque en lugar de repetir siempre el mismo procedimiento.

**Aprendizaje continuo**

Constantemente aparecen nuevas vulnerabilidades, herramientas y técnicas. Para quien disfruta aprender, esta evolución mantiene el trabajo variado y desafiante.

**Impacto**

El trabajo ayuda a identificar riesgos antes de que sean aprovechados por atacantes y contribuye a proteger datos, servicios e infraestructura.

**Transferencia de habilidades**

Los conocimientos adquiridos pueden aplicarse a otros roles:

- Security architecture.
- Consultoría especializada.
- Red teaming.
- Application security.
- Cloud security.
- Respuesta a incidentes.
- Liderazgo de seguridad.
- CISO, con la experiencia y competencias de gestión necesarias.

La compensación depende de la región, experiencia, especialización y organización; no todos los puestos ofrecen automáticamente salarios altos.

#### Desafíos

La misma evolución que hace interesante la profesión también genera presión por mantenerse actualizado.

Otros desafíos incluyen:

- Deadlines ajustados.
- Necesidad de documentar con precisión.
- Manejo de hallazgos críticos.
- Responsabilidad sobre información confidencial.
- Riesgo de causar impacto si una prueba se ejecuta incorrectamente.
- Periodos intensos de trabajo.
- Horarios irregulares en algunos engagements.
- Viajes o disponibilidad on-call según el puesto.
- Dificultad para separar trabajo y vida personal.

Un error no solo puede omitir una vulnerabilidad: también puede afectar sistemas, exponer datos o generar conclusiones incorrectas. Por eso la revisión y el control de calidad son parte esencial del trabajo.

#### Crecimiento y comunidad

El desarrollo profesional puede incluir:

- Certificaciones relevantes.
- Cursos y laboratorios.
- Conferencias y workshops.
- Participación en comunidades.
- Networking profesional.
- Contribuciones open source.
- Blogs e investigaciones.
- Programas de bug bounty dentro de su alcance.

Compartir conocimiento ayuda a construir reputación, pero nunca debe incluir información confidencial de clientes, datos obtenidos sin permiso ni contenido prohibido por un programa o plataforma.

El networking no consiste únicamente en acumular contactos: participar, colaborar y compartir trabajo útil permite aprender de otras personas y descubrir oportunidades.

#### Especialización y futuro

Además del pentesting general, existen áreas como:

- Cloud security.
- Mobile security.
- Web application security.
- IoT y embedded systems.
- Active Directory.
- Red teaming.
- Seguridad de sistemas de IA.
- Hardware y firmware.

La automatización y la inteligencia artificial pueden acelerar tareas como recolección de información, clasificación de resultados y análisis inicial. No eliminan la necesidad de juicio humano.

El pentester sigue siendo necesario para:

- Comprender el contexto.
- Diseñar hipótesis.
- Validar hallazgos.
- Investigar lógica compleja.
- Combinar debilidades.
- Evaluar impacto real.
- Trabajar dentro de límites éticos y legales.
- Comunicar recomendaciones útiles.

Las herramientas aumentan la capacidad del profesional, pero no asumen su responsabilidad ni garantizan que un assessment sea completo.