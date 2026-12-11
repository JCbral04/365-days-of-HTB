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

