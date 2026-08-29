 # Política de privacidad de UpNews

  **Última actualización: 29 de agosto de 2026**

  UpNews es una aplicación desarrollada y publicada por **SOUTH DESERT STUDIO SOCIEDAD LIMITADA**.

  Esta Política de privacidad explica qué información utiliza UpNews, cómo se procesa, con qué finalidad, durante
  cuánto tiempo puede conservarse y qué opciones tiene el usuario.

  UpNews funciona sin cuentas de usuario, sin perfiles personales, sin publicidad personalizada y sin seguimiento
  entre aplicaciones o servicios. No obstante, determinadas funciones solicitadas por el usuario requieren
  transmitir información limitada fuera del dispositivo, como una ubicación aproximada para obtener información
  meteorológica o credenciales técnicas seudónimas para proteger el servicio.

  ## 1. Responsable del tratamiento

  El responsable del tratamiento es:

  **SOUTH DESERT STUDIO SOCIEDAD LIMITADA**

  Correo electrónico: **hola@southdesertstudio.com**

  Sitio web: **https://southdesertstudio.com**

  Para cualquier consulta sobre privacidad o para ejercer los derechos indicados en esta política, puedes escribir a
  la dirección de correo electrónico anterior.

  ## 2. Principios generales

  UpNews ha sido diseñada aplicando principios de minimización de datos.

  La aplicación:

  * no exige crear una cuenta ni iniciar sesión;
  * no solicita nombre, apellidos, dirección postal o número de teléfono;
  * no incorpora redes publicitarias;
  * no utiliza identificadores publicitarios;
  * no realiza seguimiento entre aplicaciones o sitios web;
  * no vende datos personales;
  * no crea perfiles comerciales de sus usuarios;
  * no utiliza datos de ubicación, movimiento o actividad para publicidad;
  * no incorpora sistemas propios de analítica individual de usuarios;
  * no conserva un historial de ubicaciones, rutas o movimientos;
  * limita las comunicaciones con servidores a la información necesaria para prestar las funciones solicitadas y
  proteger técnicamente el servicio.

  ## 3. Información procesada por UpNews

  ### 3.1. Preferencias y configuración local

  UpNews puede almacenar localmente en el dispositivo información como:

  * idioma preferido;
  * región o categoría de noticias seleccionada;
  * signo del zodiaco seleccionado;
  * configuración visual;
  * preferencias meteorológicas;
  * frecuencia de notificaciones;
  * límites diarios configurados por el usuario;
  * activación o desactivación de funciones;
  * estado local necesario para evitar repetir solicitudes o notificaciones;
  * cachés temporales de noticias, imágenes, meteorología y otros contenidos.

  Estas preferencias se utilizan exclusivamente para proporcionar y personalizar las funciones de la aplicación. No
  se emplean para publicidad ni para crear un perfil comercial.

  Algunos parámetros funcionales, como el idioma, la categoría de contenido, el signo del zodiaco o la ubicación
  aproximada, pueden transmitirse al servicio de UpNews cuando sean necesarios para obtener el contenido solicitado.

  ### 3.2. Ubicación

  UpNews puede solicitar acceso a la ubicación para ofrecer:

  * información meteorológica local;
  * nombre aproximado de la localidad;
  * cálculos locales de desplazamiento durante determinadas actividades;
  * lugares inteligentes elegidos expresamente por el usuario;
  * detección relacionada con trayectos en ascensor.

  Cuando se obtiene una lectura de ubicación para meteorología, la aplicación puede guardar localmente la última
  coordenada disponible, su origen, la fecha de actualización y el nombre aproximado de la localidad. Cada
  actualización sustituye a la anterior; UpNews no crea un historial de ubicaciones.

  Antes de enviar una coordenada al servicio meteorológico de UpNews, la latitud y la longitud se reducen a **dos
  decimales**. Esto representa una ubicación aproximada o de escala municipal, cuya precisión real puede variar
  según la zona.

  La coordenada aproximada puede transmitirse mediante conexión HTTPS al servicio de UpNews alojado en Cloudflare
  para:

  * obtener el tiempo actual;
  * consultar información meteorológica histórica agregada;
  * obtener información astronómica o sobre la fase lunar;
  * seleccionar el proveedor meteorológico adecuado para la región.

  El servicio de UpNews puede comunicar esa ubicación aproximada, o una localidad derivada de ella, a proveedores
  meteorológicos o astronómicos estrictamente para responder a la solicitud. Dependiendo de la disponibilidad y de
  la región, estos proveedores pueden incluir **AEMET**, **Open-Meteo**, **XWeather** y **FreeAstroAPI**.

  Las respuestas meteorológicas pueden almacenarse temporalmente en una caché regional de Cloudflare asociada a la
  coordenada aproximada y a la fecha. Con carácter general, esta caché expira al finalizar el día UTC
  correspondiente o antes cuando se utiliza una duración técnica más corta.

  UpNews no utiliza la ubicación para publicidad, marketing, seguimiento, venta de información ni elaboración de
  perfiles comerciales.

  ### 3.3. Geolocalización aproximada mediante dirección IP

  Si la obtención de ubicación mediante GPS falla repetidamente, UpNews puede realizar una única consulta de último
  recurso a **ipwho.is** para estimar el país, la región y una coordenada aproximada a partir de la conexión a
  Internet.

  En ese caso:

  * ipwho.is recibe necesariamente la dirección IP desde la que se realiza la consulta;
  * UpNews no solicita que la dirección IP sea incluida en la respuesta;
  * UpNews no guarda la dirección IP;
  * la aplicación recibe únicamente país, región y coordenadas aproximadas;
  * no se realiza un seguimiento continuado mediante IP;
  * la consulta no se repite automáticamente dentro del mismo ciclo de recuperación.

  La coordenada aproximada resultante puede guardarse localmente como última ubicación meteorológica y utilizarse
  para solicitar el contenido meteorológico descrito en esta política.

  El tratamiento que realice ipwho.is se regirá también por sus propias condiciones y política de privacidad.

  ### 3.4. Lugares inteligentes

  Si el usuario activa expresamente la función de lugares inteligentes y concede el permiso correspondiente, puede
  guardar uno o varios lugares asociados a una coordenada y un radio.

  Estos lugares:

  * se guardan localmente en el dispositivo;
  * pueden ser eliminados o desactivados por el usuario;
  * no se envían al servicio de UpNews como una lista de lugares guardados;
  * son utilizados por los servicios de ubicación de iOS para supervisar regiones limitadas;
  * no crean un historial de desplazamientos.

  La supervisión de regiones puede requerir el permiso de ubicación “Siempre” de iOS. UpNews solicita este permiso
  únicamente cuando el usuario activa voluntariamente una función que lo necesita. La aplicación no realiza un
  seguimiento continuo de la ubicación ni conserva rutas.

  Los servicios de localización y geocodificación de Apple pueden procesar información de ubicación conforme a la
  política de privacidad de Apple.

  ## 4. Movimiento, actividad y sensores

  UpNews puede utilizar Core Motion, el podómetro, el altímetro y lecturas puntuales de ubicación ya autorizadas
  para reconocer actividades como:

  * caminar o correr;
  * desplazarse en bicicleta;
  * viajar en vehículo;
  * realizar trayectos verticales en ascensor.

  Las muestras sin procesar de aceleración, rotación, altitud, podómetro o ubicación se utilizan temporalmente en el
  dispositivo para reconocer la actividad y no se envían al servicio de UpNews.

  La aplicación puede conservar localmente agregados como:

  * distancia aproximada por tipo de actividad;
  * duración agregada;
  * número de sesiones;
  * última actividad detectada;
  * métricas diarias de funcionamiento del ascensor inteligente;
  * perfiles locales de aprendizaje asociados a un lugar guardado.

  UpNews no conserva las muestras crudas utilizadas para calcular estos agregados y no crea un historial detallado
  de movimientos o rutas.

  Estos datos no se utilizan para publicidad, analítica individual, seguimiento ni elaboración de perfiles
  comerciales.

  ## 5. Noticias y otros contenidos informativos

  UpNews obtiene noticias, meteorología, deportes y contenidos temáticos mediante un servicio propio alojado en
  Cloudflare. Este servicio consulta proveedores externos y normaliza sus respuestas antes de enviarlas a la
  aplicación.

  Los proveedores utilizados pueden incluir:

  * NewsData.io;
  * APITube;
  * The New York Times;
  * AEMET;
  * Open-Meteo;
  * XWeather;
  * FreeAstroAPI;
  * football-data.org;
  * Hacker News;
  * AstroWay;
  * Spaceflight News API;
  * JokeAPI;
  * The Metropolitan Museum of Art Open Access.

  La lista vigente de fuentes activas se muestra dentro de la pantalla **Fuentes** de UpNews.

  Para solicitar contenido, el servicio puede procesar parámetros funcionales como idioma, país, categoría, fecha,
  signo del zodiaco o tipo de contenido. Los proveedores editoriales no reciben las muestras de movimiento, las
  métricas de actividad, los lugares inteligentes guardados ni el historial de uso del usuario.

  Cuando sea necesario para meteorología o astronomía, los proveedores correspondientes pueden recibir una
  coordenada aproximada reducida a dos decimales o una localidad derivada de ella.

  UpNews puede almacenar localmente una caché diaria de titulares, resúmenes, enlaces e imágenes públicas para
  mejorar la disponibilidad y permitir una experiencia limitada sin conexión. Estas cachés no contienen cuentas ni
  perfiles del usuario y se sustituyen o eliminan durante el funcionamiento normal de la aplicación.

  ## 6. Imágenes, artículos y enlaces externos

  Las tarjetas de noticias pueden incluir imágenes alojadas en dominios de proveedores, medios de comunicación o
  editores externos. Al descargar una imagen, solicitar el contenido de un artículo o abrir un enlace externo, el
  servidor de destino puede recibir información técnica necesaria para la comunicación, como:

  * dirección IP;
  * fecha y hora de la solicitud;
  * tipo general de dispositivo o software;
  * cabeceras técnicas de red.

  Cuando el usuario abre un sitio web, un artículo, una fuente, una página de donaciones u otro servicio externo, el
  tratamiento realizado por ese tercero se rige por su propia política de privacidad.

  UpNews no controla las prácticas de privacidad de los sitios externos y no transmite deliberadamente a esos sitios
  las métricas locales de actividad, los lugares inteligentes guardados ni un perfil personal del usuario.

  Si una donación o pago se realiza mediante un proveedor externo, los datos de pago son introducidos y tratados por
  dicho proveedor. UpNews no accede al número de tarjeta, cuenta bancaria ni credenciales de pago.

  ## 7. Seguridad e integridad mediante Apple App Attest

  UpNews puede utilizar **Apple App Attest** para comprobar que las solicitudes al servicio proceden de una
  instalación legítima de la aplicación y para prevenir fraude, automatización abusiva y repetición de solicitudes
  manipuladas.

  Para esta finalidad pueden procesarse:

  * un identificador criptográfico de clave generado por Apple para la instalación;
  * una clave pública;
  * el entorno de ejecución;
  * contadores criptográficos contra repetición;
  * fechas de registro y última verificación;
  * desafíos temporales de seguridad;
  * pruebas criptográficas de integridad.

  Este identificador es seudónimo y no se vincula por UpNews a un nombre, correo electrónico, cuenta de usuario o
  identificador publicitario. No se utiliza para publicidad, analítica de comportamiento ni seguimiento entre
  aplicaciones.

  El identificador local y el estado de registro se guardan en el Llavero de iOS. La clave privada permanece bajo el
  control de los mecanismos de seguridad de Apple.

  El servicio de UpNews conserva el identificador de clave, la clave pública, el contador y las fechas necesarias
  para validar futuras solicitudes. Los desafíos temporales expiran aproximadamente a los cinco minutos y se
  consumen después de su uso.

  El estado criptográfico de una instalación se conserva mientras la credencial permanezca activa o resulte
  necesario para proteger el servicio, prevenir repeticiones y gestionar claves inválidas. Al no existir cuentas de
  usuario ni vinculación con una identidad real, SOUTH DESERT STUDIO SOCIEDAD LIMITADA normalmente no puede asociar
  ese registro a una persona concreta utilizando únicamente su nombre o correo electrónico.

  ## 8. Datos técnicos de conexión

  Cuando UpNews se comunica con su servicio o con un proveedor externo, la infraestructura de Internet recibe
  necesariamente datos técnicos como la dirección IP, la fecha y hora, el destino solicitado y cabeceras de
  protocolo.

  El servicio de UpNews se ejecuta sobre infraestructura de **Cloudflare**. Cloudflare puede procesar datos técnicos
  de conexión y seguridad conforme a su propia política de privacidad y a sus obligaciones como proveedor de
  infraestructura.

  La lógica de aplicación de UpNews no utiliza estos datos para crear perfiles, publicidad, seguimiento o análisis
  individual de usuarios. Tampoco registra deliberadamente coordenadas completas, rutas, muestras de sensores,
  cuerpos de error de proveedores o credenciales externas.

  Los proveedores de infraestructura pueden conservar registros técnicos durante los periodos establecidos en sus
  propias políticas, contratos y obligaciones legales.

  ## 9. Servicios de Apple

  UpNews utiliza funciones del sistema operativo proporcionadas por Apple, que pueden incluir:

  * Core Location;
  * Core Motion;
  * MapKit y geocodificación inversa;
  * App Attest;
  * notificaciones locales;
  * ActivityKit y Live Activities;
  * síntesis de voz;
  * traducción mediante recursos del sistema.

  El tratamiento efectuado por Apple mediante estos servicios se rige por los términos y políticas de privacidad de
  Apple.

  El briefing hablado utiliza las funciones de síntesis de voz del sistema. UpNews no graba la voz del usuario ni
  crea archivos de audio con ella.

  Las notificaciones utilizadas por UpNews son locales. Su contenido no incluye coordenadas, pasos, métricas de
  actividad ni enlaces externos arbitrarios. UpNews no utiliza un token de notificaciones push para enviar estos
  datos a servidores propios.

  ## 10. Analítica, publicidad, venta de datos y seguimiento

  UpNews no incorpora sistemas propios destinados a:

  * publicidad personalizada;
  * redes publicitarias;
  * seguimiento entre aplicaciones o sitios web;
  * analítica individual de usuarios;
  * creación de perfiles comerciales;
  * medición publicitaria;
  * venta de datos personales.

  SOUTH DESERT STUDIO SOCIEDAD LIMITADA no vende ni alquila datos personales y no comparte datos con intermediarios
  de datos.

  La información procesada para seguridad mediante App Attest no se utiliza para seguimiento publicitario.

  ## 11. Comunicaciones con soporte

  UpNews no solicita información de contacto durante su uso normal.

  Si el usuario contacta voluntariamente con SOUTH DESERT STUDIO SOCIEDAD LIMITADA mediante correo electrónico u
  otro canal de soporte, podrán tratarse:

  * la dirección de correo electrónico;
  * el nombre que figure en el mensaje;
  * el contenido de la consulta;
  * los documentos o datos que el usuario decida adjuntar voluntariamente;
  * la información técnica necesaria para investigar el problema.

  Estos datos se utilizan exclusivamente para responder a la consulta, prestar asistencia y proteger los derechos e
  intereses legítimos de las partes.

  Las comunicaciones de soporte se conservarán durante el tiempo necesario para atender la solicitud y,
  posteriormente, durante los plazos exigidos por la normativa aplicable o necesarios para atender posibles
  responsabilidades.

  No deben enviarse contraseñas, claves privadas, datos financieros, información médica ni otros datos sensibles a
  través del canal de soporte.

  ## 12. Bases jurídicas

  Cuando la información procesada tenga la consideración de dato personal conforme a la normativa aplicable, el
  tratamiento podrá basarse, según el caso, en:

  * la prestación de una funcionalidad solicitada expresamente por el usuario;
  * el consentimiento o permiso del usuario para acceder a ubicación, movimiento o notificaciones;
  * el interés legítimo de SOUTH DESERT STUDIO SOCIEDAD LIMITADA en proteger la aplicación, evitar fraude,
  garantizar la integridad del servicio y responder a solicitudes de soporte;
  * el cumplimiento de obligaciones legales.

  El usuario puede retirar los permisos de ubicación, movimiento o notificaciones desde los ajustes de iOS. La
  retirada de un permiso no afecta a la licitud del tratamiento realizado con anterioridad, pero puede impedir que
  la función correspondiente continúe funcionando.

  ## 13. Destinatarios y proveedores

  La información puede ser tratada por proveedores técnicos únicamente en la medida necesaria para prestar la
  función solicitada. Entre las categorías de destinatarios se encuentran:

  * proveedores de infraestructura y seguridad, como Cloudflare y Apple;
  * proveedores meteorológicos y astronómicos;
  * proveedores de noticias, deportes y contenidos temáticos;
  * servicios de geolocalización aproximada mediante IP;
  * proveedores de correo electrónico o soporte;
  * sitios web, editores o servicios externos abiertos por decisión del usuario.

  Cuando un proveedor actúe por cuenta de SOUTH DESERT STUDIO SOCIEDAD LIMITADA, deberá limitar el tratamiento a la
  prestación del servicio y ofrecer una protección igual o equivalente a la exigida por esta política y por la
  normativa aplicable.

  UpNews no autoriza a estos proveedores a utilizar los datos transmitidos por la aplicación para publicidad
  personalizada, seguimiento entre servicios o venta de datos.

  Algunos proveedores o sitios externos pueden actuar como responsables independientes y aplicar sus propias
  políticas cuando el usuario accede directamente a ellos.

  ## 14. Transferencias internacionales

  Algunos proveedores tecnológicos pueden estar establecidos o prestar servicios fuera del Espacio Económico
  Europeo.

  Cuando exista una transferencia internacional de datos personales bajo responsabilidad de SOUTH DESERT STUDIO
  SOCIEDAD LIMITADA, se utilizarán los mecanismos admitidos por la normativa aplicable, como decisiones de
  adecuación, cláusulas contractuales tipo u otras garantías válidas.

  Los servicios externos a los que el usuario acceda directamente pueden realizar sus propias transferencias
  internacionales conforme a sus políticas y responsabilidades legales.

  ## 15. Conservación y eliminación

  UpNews aplica los siguientes criterios de conservación:

  * las preferencias, lugares inteligentes, agregados de actividad y última ubicación meteorológica permanecen
  localmente hasta que se sustituyen, se eliminan mediante las opciones disponibles o se borra la aplicación;
  * las cachés locales de noticias, imágenes y meteorología se sustituyen o depuran durante el funcionamiento
  normal;
  * las respuestas del Worker pueden mantenerse en cachés regionales durante periodos técnicos limitados,
  normalmente hasta el final del día UTC correspondiente;
  * los desafíos de App Attest expiran aproximadamente a los cinco minutos y se consumen después de utilizarse;
  * el estado criptográfico de App Attest se conserva mientras sea necesario para mantener la integridad y seguridad
  del servicio;
  * los datos de soporte se conservan mientras se atiende la consulta y durante los plazos legales aplicables;
  * los registros técnicos gestionados por proveedores externos se conservan de acuerdo con sus propias políticas y
  obligaciones.

  La lógica de UpNews no crea una base de datos de perfiles personales ni un historial de ubicaciones, rutas o
  muestras de sensores.

  ## 16. Controles del usuario

  El usuario puede:

  * denegar o revocar los permisos de Ubicación, Movimiento y forma física o Notificaciones desde los ajustes de
  iOS;
  * desactivar el GPS diario;
  * desactivar la función de ascensor inteligente;
  * eliminar o desactivar lugares inteligentes guardados;
  * modificar sus preferencias locales;
  * dejar de utilizar enlaces o servicios externos;
  * eliminar la aplicación para borrar sus datos locales, sin perjuicio de las copias de seguridad que pueda
  gestionar el sistema operativo;
  * contactar con SOUTH DESERT STUDIO SOCIEDAD LIMITADA para realizar una consulta o solicitud de privacidad.

  La revocación de un permiso limita únicamente las funciones que dependen de él y no impide leer otros contenidos
  disponibles en UpNews.

  ## 17. Derechos de protección de datos

  Cuando resulte aplicable la normativa de protección de datos, el usuario puede solicitar:

  * acceso a sus datos personales;
  * rectificación de datos inexactos;
  * supresión;
  * limitación del tratamiento;
  * oposición al tratamiento;
  * portabilidad, cuando corresponda;
  * retirada del consentimiento, cuando el tratamiento se base en él.

  Las solicitudes pueden dirigirse a:

  **hola@southdesertstudio.com**

  Debido a que UpNews no utiliza cuentas y no vincula los registros técnicos con nombres o correos electrónicos,
  puede que no sea posible localizar información asociada a una persona concreta. SOUTH DESERT STUDIO SOCIEDAD
  LIMITADA podrá solicitar únicamente la información razonablemente necesaria para verificar y atender la solicitud.

  El usuario también tiene derecho a presentar una reclamación ante la **Agencia Española de Protección de Datos**:

  https://www.aepd.es/

  ## 18. Menores

  UpNews no está dirigida específicamente a menores ni ha sido diseñada para recopilar conscientemente información
  personal de menores.

  La aplicación no exige registro, nombre, fecha de nacimiento ni cuenta de usuario. Si SOUTH DESERT STUDIO SOCIEDAD
  LIMITADA tuviera conocimiento de que ha recibido indebidamente información personal de un menor, adoptará las
  medidas razonables para eliminarla.

  ## 19. Decisiones automatizadas

  UpNews no adopta decisiones automatizadas que produzcan efectos jurídicos o afecten significativamente al usuario.

  La detección local de actividad o de trayectos en ascensor se utiliza únicamente para funciones informativas de la
  aplicación y no se emplea para evaluar, clasificar o elaborar perfiles comerciales de personas.

  ## 20. Seguridad

  UpNews utiliza medidas técnicas orientadas a reducir el acceso, la alteración o la divulgación no autorizada de
  información, entre ellas:

  * conexiones HTTPS;
  * minimización de coordenadas antes de transmitirlas al Worker;
  * aislamiento de credenciales de proveedores en el servidor;
  * App Attest para verificar la integridad de la aplicación;
  * almacenamiento local mediante mecanismos de iOS;
  * ausencia de cuentas y contraseñas de usuario;
  * validación y limitación de parámetros enviados al servicio;
  * reducción de la información incluida en registros y mensajes de error.

  Ningún sistema conectado a Internet puede garantizar una seguridad absoluta. En caso de detectarse un incidente
  relevante, se adoptarán las medidas exigidas por la normativa aplicable.

  ## 21. Cambios en esta política

  Esta política podrá actualizarse cuando cambien las funciones de UpNews, sus proveedores, las prácticas de
  tratamiento o los requisitos legales y de la App Store.

  La fecha situada al principio del documento indica la última actualización.

  Cuando un cambio sea material, se informará mediante medios razonables y se solicitará una nueva autorización
  cuando resulte legalmente necesaria.

  La versión vigente estará disponible en la URL pública indicada en App Store Connect y, cuando corresponda, desde
  la propia aplicación.

  ## 22. Contacto

  Para cualquier pregunta relacionada con esta Política de privacidad o con UpNews:

  **SOUTH DESERT STUDIO SOCIEDAD LIMITADA**

  **Correo electrónico:** hola@southdesertstudio.com

  **Sitio web:** https://southdesertstudio.com
