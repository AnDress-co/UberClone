# Bitácora de uso de Inteligencia Artificial
## Proyecto: UberClone — Versión Conductor

### Información general

- **Responsable:** Marlon Gomez
- **Proyecto:** UberClone — Versión Conductor
- **Tecnologías mencionadas en las consultas:** React Native, Expo, Firebase, Firestore, Node.js/Express, Mercado Pago y Google Maps Platform.

> **Criterio de diligenciamiento:** esta bitácora organiza las interacciones registradas en el documento fuente. Los prompts se conservan tal como aparecen o se describe expresamente el material adjunto cuando el texto literal no está disponible. No se inventan hashes de commits ni resultados de pruebas. Los puntos que requieren comprobación se identifican como **Pendiente de confirmar**.

## Entrada #1 — Planificación del proyecto y cálculo de tarifas

### 1. Datos de la interacción
- **Fecha:** 2026-11-11
- **Integrante:** Marlon Gomez
- **Herramienta:** Claude (Claude Sonnet 5.5)
- **Tipo de asistencia:** Planificación técnica y generación de código.

### 2. Objetivo y contexto técnico
Planear el desarrollo de UberClone con React Native y Expo SDK 58, y definir una función para calcular el valor de los viajes con una comisión configurable.

### 3. Prompt utilizado
> "Necesito que me ayudes a desarrollar este proyecto en React Native con Expo en la versión 58."

**Material adjunto:** PDF `UberClone — Versión Conductor`.

### 4. Respuesta y solución propuesta por la IA
Claude consultó información sobre Expo SDK 58 y React Native 0.88. Advirtió que el uso de `react-native-maps` y `@react-native-firebase` requiere contemplar un development build. Propuso una arquitectura con Expo Router, Firestore, backend Express, Cloudinary y `expo-location`, además de un plan de trabajo dividido en nueve fases, cada una con rama y PR. También entregó los archivos `pricing.js` y `calculateFare.js`, junto con pruebas basadas en un recorrido de 8,5 km y 22 minutos.

### 5. Aplicación de la respuesta
- **Se implementó:** se identificaron como archivos de trabajo `pricing.js` y `calculateFare.js`.
- **Se modificó:** Pendiente de confirmar qué ajustes se hicieron al código propuesto.
- **Se descartó:** No se registraron descartes en la fuente.
- **Decisión del desarrollador:** Pendiente de confirmar qué partes de la arquitectura y del plan de nueve fases fueron adoptadas.

### 6. Archivos y control de versiones
- `src/config/pricing.js` — archivo relacionado con la configuración de tarifas.
- `src/utils/calculateFare.js` — función de cálculo de tarifa.
- **Rama y commit:** Pendiente de registrar el nombre de la rama y el hash real.

### 7. Pruebas y verificación
- **Prueba registrada:** No se documentó un resultado de ejecución.
- **Verificación pendiente:** ejecutar las pruebas para los casos Económico (19.200 COP de tarifa, 3.840 COP de comisión y 15.360 COP netos) y XL (26.900 COP, 5.380 COP y 21.520 COP), además de comprobar la tarifa mínima y el cálculo con propina.
- **Resultado:** Pendiente de confirmar. Los valores anteriores son los casos de prueba sugeridos en la bitácora fuente, no resultados verificados.

### 8. Aprendizaje y conclusiones
La consulta permitió identificar la importancia de separar los valores de configuración de tarifas de la lógica que realiza el cálculo. También mostró la necesidad de probar distintos tipos de servicio, comisiones y condiciones mínimas antes de integrar el cálculo al flujo de viajes.

### 9. Observaciones y pendientes
Confirmar la versión de Expo realmente utilizada en el proyecto y validar la compatibilidad de las dependencias con la versión instalada.

---

## Entrada #2 — Integración de Mercado Pago Checkout Pro

### 1. Datos de la interacción
- **Fecha:** 2026-11-11
- **Integrante:** Marlon Gomez
- **Herramienta:** Claude (Claude Sonnet 5.5)
- **Tipo de asistencia:** Investigación e integración de servicios externos.

### 2. Objetivo y contexto técnico
Determinar cómo conectar Mercado Pago al proyecto UberClone para procesar el pago de los viajes, utilizando un backend y notificaciones webhook.

### 3. Prompt utilizado
> "Como podria conectar mi proyecto a mercado pago ?"

### 4. Respuesta y solución propuesta por la IA
Claude consultó la documentación de Mercado Pago y propuso utilizar Checkout Pro. La solución contempla un backend Express que crea la preferencia de pago, un webhook que valida la firma `x-signature` mediante HMAC-SHA256 y consulta el pago en `/v1/payments/{id}`. En la aplicación móvil se propuso abrir el checkout mediante un WebView y observar el estado del viaje con `onSnapshot`. También señaló que el servidor debe recalcular el monto a partir del viaje y no confiar en un valor enviado por la aplicación. Quedó advertida la necesidad de verificar el ID token de Firebase en el endpoint que crea la preferencia.

### 5. Aplicación de la respuesta
- **Se implementó:** La fuente registra la propuesta técnica, pero no confirma qué partes quedaron implementadas.
- **Se modificó:** La propuesta contempla que el backend calcule el importe usando el identificador del viaje (`tripId`), en lugar de confiar en el monto enviado por el cliente.
- **Se descartó:** No se registraron descartes.
- **Decisión del desarrollador:** Pendiente de confirmar si se adoptó Checkout Pro y si se implementó la verificación del token de Firebase.

### 6. Archivos y control de versiones
- `server/index.js`
- `server/.env.example`
- `src/services/payments.js`
- `app/trip/[id]/checkout.jsx`
- **Commit:** Pendiente de registrar. No se dispone del hash en la fuente.

### 7. Pruebas y verificación
- **Prueba registrada:** No se documentó un pago de prueba ejecutado.
- **Verificación pendiente:** realizar un pago con un usuario y una tarjeta de prueba; revisar los logs del backend; comprobar que el viaje cambie a `paid` en Firestore; y comprobar que un webhook con firma inválida sea rechazado con HTTP 401.
- **Resultado:** Pendiente de confirmar.

### 8. Aprendizaje y conclusiones
Se identificó la separación de responsabilidades entre la aplicación móvil y el backend: la aplicación inicia el proceso de pago, mientras que el servidor crea la preferencia, valida las notificaciones y determina el estado del pago. También se reconoció la importancia de autenticar las solicitudes del usuario.

### 9. Observaciones y pendientes
Antes de considerar terminada la integración, confirmar la autenticación del endpoint de creación de preferencias y validar el flujo completo en ambiente de prueba.

---

## Entrada #3 — Configuración de la clave secreta del webhook

### 1. Datos de la interacción
- **Fecha:** 2026-11-11
- **Integrante:** Marlon Gomez
- **Herramienta:** Claude (Claude Sonnet 5.5)
- **Tipo de asistencia:** Explicación y configuración de credenciales.

### 2. Objetivo y contexto técnico
Comprender dónde obtener la clave secreta de los webhooks de Mercado Pago y cómo utilizarla para validar que las notificaciones recibidas provengan del servicio legítimo.

### 3. Prompt utilizado
> "Explica mejor esto"

**Material adjunto:** fragmento de la explicación: "En la app, abre Webhooks → Configurar notificaciones y revela la clave secreta para validar las firmas."

### 4. Respuesta y solución propuesta por la IA
Claude explicó la finalidad de la firma del webhook, indicó dónde consultar la clave secreta en el panel de desarrolladores y recomendó almacenarla como `MP_WEBHOOK_SECRET` en `server/.env`, sin subirla a Git. También explicó la diferencia entre la clave secreta del webhook y el Access Token de Mercado Pago, y mencionó la respuesta HTTP 401 como señal posible de una validación fallida.

### 5. Aplicación de la respuesta
- **Se implementó:** Se identificó `MP_WEBHOOK_SECRET` como variable de entorno que debe utilizar el backend.
- **Se modificó:** No se registra un cambio concreto confirmado.
- **Se descartó:** No se registraron descartes.
- **Decisión del desarrollador:** Mantener la clave secreta fuera del repositorio y utilizarla desde el servidor. Confirmar que esta configuración se haya realizado efectivamente.

### 6. Archivos y control de versiones
- `server/.env` — archivo local de variables de entorno; no debe versionarse.
- **Commit:** No aplica para el archivo `.env` local. Si se modificó `.gitignore` o `.env.example`, registrar el commit correspondiente.

### 7. Pruebas y verificación
- **Prueba registrada:** No se documentó una prueba ejecutada.
- **Verificación pendiente:** realizar una notificación de prueba y revisar los logs del backend para confirmar la validación de la firma.
- **Resultado:** Pendiente de confirmar.

### 8. Aprendizaje y conclusiones
Se comprendió que la clave secreta del webhook y el Access Token cumplen funciones diferentes. Las credenciales privadas deben permanecer en el backend y fuera del control de versiones.

### 9. Observaciones y pendientes
No registrar el valor real de la clave secreta en esta bitácora ni en capturas compartidas.

---

## Entrada #4 — Marcador personalizado de ubicación del conductor

### 1. Datos de la interacción
- **Fecha:** 2026-11-11
- **Integrante:** Marlon Gomez
- **Herramienta:** Claude (Claude Sonnet 5.5)
- **Tipo de asistencia:** Modificación de interfaz y geolocalización.

### 2. Objetivo y contexto técnico
Reemplazar el punto azul predeterminado de ubicación del usuario en `HomeScreen` por una imagen que represente el vehículo del conductor.

### 3. Prompt utilizado
> "Como hago para que en mi HomeScreen en vez de mostrar el tipico punto azul en mi ubicacion muestre la imagen del auto"

**Material adjunto:** archivo `HomeScreen.js`.

### 4. Respuesta y solución propuesta por la IA
Claude propuso desactivar `showsUserLocation` y representar la ubicación mediante un `Marker` con una imagen del automóvil. Recomendó configurar `anchor` para centrar el marcador, utilizar `flat` y aplicar `rotation` según el rumbo del vehículo. También explicó el uso controlado de `tracksViewChanges` para evitar parpadeos en Android. Indicó que `useDriverLocation` debe proporcionar el valor `heading` y que el marcador no se mostrará si `location` es `null`.

### 5. Aplicación de la respuesta
- **Se implementó:** La propuesta de utilizar un marcador personalizado está documentada como solución sugerida.
- **Se modificó:** Pendiente de confirmar los cambios realizados en el componente y en el hook de ubicación.
- **Se descartó:** No se registraron descartes.
- **Decisión del desarrollador:** Pendiente de confirmar si se adoptó la imagen del automóvil y la rotación según el rumbo.

### 6. Archivos y control de versiones
- `HomeScreen.js` — ubicación exacta pendiente de confirmar.
- `assets/images/car.png` — recurso gráfico mencionado.
- Hook `useDriverLocation` — posible ajuste.
- **Commit:** Pendiente de registrar.

### 7. Pruebas y verificación
- **Prueba registrada:** No se documentó el resultado.
- **Verificación pendiente:** probar en emulador y dispositivo Android; comprobar el marcador con el conductor disponible y no disponible, y verificar la rotación al cambiar el rumbo.
- **Resultado:** Pendiente de confirmar.

### 8. Aprendizaje y conclusiones
Se comprendió que un marcador personalizado permite representar visualmente el vehículo en el mapa y que su orientación puede vincularse con el rumbo obtenido por el servicio de ubicación.

### 9. Observaciones y pendientes
Comprobar el comportamiento de la imagen y del marcador en Android, especialmente el parpadeo y la actualización de la rotación.

---

## Entrada #5 — Obtención del Access Token de Mercado Pago

### 1. Datos de la interacción
- **Fecha:** 2026-11-12
- **Integrante:** Marlon Gomez
- **Herramienta:** Claude
- **Tipo de asistencia:** Configuración de credenciales e investigación.

### 2. Objetivo y contexto técnico
Identificar dónde obtener `MP_ACCESS_TOKEN` para habilitar los pagos de viajes en UberClone — Versión Conductor.

### 3. Prompt utilizado
> "de donde saco el MP_ACCESS_TOKEN"

### 4. Respuesta y solución propuesta por la IA
Claude explicó que el Access Token se obtiene en Mercado Pago Developers, dentro de la aplicación creada y en la sección de credenciales de prueba o producción. Recomendó utilizar el token de prueba (`TEST-...`) durante el desarrollo, guardarlo en un archivo `.env` del backend y no utilizarlo directamente desde la aplicación móvil. También aclaró que el Access Token no es lo mismo que la Public Key.

### 5. Aplicación de la respuesta
- **Se implementó:** Se identificó el panel de Mercado Pago Developers como lugar para obtener las credenciales.
- **Se modificó:** La configuración esperada contempla almacenar el token en el entorno del backend.
- **Se descartó:** No se debe exponer el Access Token en el código del cliente móvil.
- **Decisión del desarrollador:** Utilizar credenciales de prueba durante el desarrollo. Confirmar que el token se haya configurado correctamente en el backend.

### 6. Archivos y control de versiones
- `.env` — archivo local que no debe versionarse.
- `.gitignore` — debe excluir `.env`.
- **Commit:** No aplica al valor secreto del `.env`. Registrar un commit solo si se modificó el `.gitignore` o un archivo de ejemplo.

### 7. Pruebas y verificación
- **Prueba registrada:** La fuente indica como referencia que el token de prueba está disponible en el panel, pero no confirma una solicitud de pago exitosa.
- **Verificación pendiente:** comprobar que el backend pueda leer la variable sin imprimir ni exponer su valor.
- **Resultado:** Pendiente de confirmar.

### 8. Aprendizaje y conclusiones
Se comprendió la diferencia entre Public Key y Access Token. El Access Token es una credencial privada y debe utilizarse exclusivamente desde el backend.

### 9. Observaciones y pendientes
No copiar el valor del token en GitHub, en el código de la aplicación móvil ni en esta bitácora.

---

## Entrada #6 — Selección del tipo de integración de Mercado Pago

### 1. Datos de la interacción
- **Fecha:** 2026-11-12
- **Integrante:** Marlon Gomez
- **Herramienta:** Claude
- **Tipo de asistencia:** Comparación de alternativas y toma de decisiones técnicas.

### 2. Objetivo y contexto técnico
Elegir el tipo de integración de Mercado Pago más apropiado para cobrar los viajes de UberClone.

### 3. Prompt utilizado
> "Cual debo de escoger para mi app de uber clone"

**Material adjunto:** captura de la pantalla "Crear aplicación", con las opciones Checkout Pro, Checkout API, Suscripciones y Plataforma de e-commerce.

### 4. Respuesta y solución propuesta por la IA
Claude recomendó Checkout Pro porque permite dirigir al usuario al checkout de Mercado Pago sin que la aplicación tenga que gestionar directamente los datos de la tarjeta. Descartó Suscripciones porque el cobro de un viaje es una operación individual y señaló que la opción de e-commerce está orientada a plataformas como WooCommerce o Shopify. Propuso que el backend cree la preferencia de pago y que la aplicación abra el `init_point`.

### 5. Aplicación de la respuesta
- **Se implementó:** La elección recomendada fue Checkout Pro; confirmar que sea la opción seleccionada en el panel.
- **Se modificó:** No se registraron modificaciones de código en esta consulta.
- **Se descartó:** Se recomendaron no utilizar Checkout API, Suscripciones ni Plataforma de e-commerce para el caso descrito.
- **Decisión del desarrollador:** Checkout Pro es la alternativa propuesta para el flujo de pago por viaje.

### 6. Archivos y control de versiones
- **Archivos:** No se identifican cambios de código asociados directamente con esta consulta.
- **Commit:** No aplica si únicamente se seleccionó una alternativa en el panel de Mercado Pago.

### 7. Pruebas y verificación
- **Prueba registrada:** No se documentó una transacción de prueba.
- **Verificación pendiente:** confirmar en el panel que la aplicación fue creada con Checkout Pro y que se habilitaron las credenciales de prueba.
- **Resultado:** Pendiente de confirmar.

### 8. Aprendizaje y conclusiones
Se identificaron diferencias entre Checkout Pro, Checkout API, Suscripciones y las integraciones para plataformas de e-commerce. También se comprendió que el backend debe generar la preferencia y la aplicación debe abrir el enlace de checkout.

### 9. Observaciones y pendientes
La selección del producto de Mercado Pago no reemplaza la implementación ni las pruebas del flujo completo de pago.

---

## Entrada #7 — Instalación de dependencias faltantes en Metro

### 1. Datos de la interacción
- **Fecha:** 2026-11-12
- **Integrante:** Marlon Gomez
- **Herramienta:** Claude
- **Tipo de asistencia:** Depuración e instalación de dependencias.

### 2. Objetivo y contexto técnico
Resolver errores de Metro relacionados con paquetes que no se encontraban en `node_modules` al iniciar la aplicación.

### 3. Prompt utilizado
> "A que se debe este error"

**Material compartido:** logs de Metro relacionados con `react-native-gesture-handler`, `react-native-safe-area-context`, `@react-navigation/native`, `@react-native-async-storage/async-storage` y `firebase/auth`.

### 4. Respuesta y solución propuesta por la IA
Claude identificó que los módulos reportados no estaban disponibles en la instalación del proyecto. Recomendó instalar las dependencias compatibles con Expo mediante `npx expo install`, utilizar `npm install` cuando correspondiera, revisar compatibilidad con `npx expo install --check` y reiniciar Metro limpiando la caché con `npx expo start -c`.

### 5. Aplicación de la respuesta
- **Se implementó:** Se siguió el procedimiento de instalación de paquetes indicado para resolver los módulos faltantes.
- **Se modificó:** Se actualizaron las dependencias declaradas y/o el archivo de bloqueo, según lo registrado en la fuente.
- **Se descartó:** No se documentaron alternativas descartadas.
- **Decisión del desarrollador:** Priorizar `npx expo install` para dependencias que deben coincidir con la versión del SDK de Expo.

### 6. Archivos y control de versiones
- `package.json` — dependencias del proyecto.
- `package-lock.json` — registro de versiones instaladas.
- **Commit:** Pendiente de registrar.

### 7. Pruebas y verificación
- **Prueba registrada:** Metro logró generar el bundle y reportó `Bundled ... 1100 modules`.
- **Resultado:** Se resolvieron los errores de módulos faltantes reportados en esa ejecución.

### 8. Aprendizaje y conclusiones
Se comprendió que las dependencias de un proyecto Expo deben instalarse teniendo en cuenta la compatibilidad con el SDK utilizado. También se aprendió a limpiar la caché de Metro cuando se presentan errores relacionados con la resolución de módulos.

### 9. Observaciones y pendientes
La compilación del bundle confirma que Metro pudo resolver los módulos en esa ejecución; no demuestra por sí sola que todas las funcionalidades de los paquetes estén operativas.

---

## Entrada #8 — Corrección de rutas y archivos no encontrados

### 1. Datos de la interacción
- **Fecha:** 2026-11-12
- **Integrante:** Marlon Gomez
- **Herramienta:** Claude
- **Tipo de asistencia:** Depuración de imports y estructura de archivos.

### 2. Objetivo y contexto técnico
Resolver errores de Metro que indicaban que no encontraba los módulos `LanguageContext`, `config/firebase` y `RegistrationTabs`.

### 3. Prompt utilizado
Se compartieron los logs de Metro para:
- `./src/context/LanguageContext`
- `../config/firebase`
- `./RegistrationTabs`

La pregunta utilizada fue:
> "A que se debe este error"

### 4. Respuesta y solución propuesta por la IA
Claude explicó que los errores podían deberse a rutas incorrectas o archivos inexistentes. Detectó una diferencia de escritura entre `Language` y `Lenguage`, y sugirió comprobar los nombres reales, recuperar archivos desde Git cuando existieran o crear los módulos faltantes cuando fuera necesario. También proporcionó ejemplos para `firebase.js` y `RegistrationTabs`.

### 5. Aplicación de la respuesta
- **Se implementó:** Se identificaron las rutas y nombres de archivo que debían revisarse.
- **Se modificó:** La fuente no especifica cuáles archivos se recuperaron, renombraron o crearon finalmente.
- **Se descartó:** No se documentaron descartes.
- **Decisión del desarrollador:** Pendiente de confirmar qué solución se aplicó en cada uno de los tres módulos.

### 6. Archivos y control de versiones
- `src/context/LenguageContext.js`
- `src/config/firebase.js`
- `src/navigation/RegistrationTabs.js`
- **Commit:** Pendiente de registrar.

### 7. Pruebas y verificación
- **Prueba registrada:** Metro dejó de reportar esos módulos como no encontrados.
- **Resultado:** Se resolvieron los errores de resolución mencionados en la fuente.

### 8. Aprendizaje y conclusiones
Se comprendió la importancia de verificar la ruta, el nombre y la extensión de cada archivo importado. También se identificó que diferencias de escritura como `Language` y `Lenguage` pueden provocar errores de resolución.

### 9. Observaciones y pendientes
Unificar la escritura del término `Language` en nombres de archivos, imports y exports, si se decide corregir esa inconsistencia.

---

## Entrada #9 — Revisión de la configuración del archivo `.env`

### 1. Datos de la interacción
- **Fecha:** 2026-11-12
- **Integrante:** Marlon Gomez
- **Herramienta:** Claude
- **Tipo de asistencia:** Revisión de configuración y buenas prácticas de seguridad.

### 2. Objetivo y contexto técnico
Comprobar si el formato del archivo `.env` era correcto para las variables de Cloudinary y Firebase utilizadas por el proyecto.

### 3. Prompt utilizado
> "mi .env esta bien ?"

**Material compartido:** contenido del archivo `.env` con variables de Cloudinary y Firebase. Los valores de las credenciales se omiten en esta bitácora.

### 4. Respuesta y solución propuesta por la IA
Claude indicó que el formato de las variables era correcto para el esquema mostrado, recordó que las variables con prefijo `EXPO_PUBLIC_` se leen mediante `process.env` en el código de Expo y recomendó reiniciar Metro con `npx expo start -c`. También señaló que `.env` debe estar incluido en `.gitignore` y que la seguridad depende de configurar correctamente las reglas de Firestore, Firebase Authentication y el preset de Cloudinary.

### 5. Aplicación de la respuesta
- **Se implementó:** Se revisó el formato de las variables de entorno.
- **Se modificó:** La fuente no confirma qué líneas se cambiaron.
- **Se descartó:** No se registraron descartes.
- **Decisión del desarrollador:** Mantener los valores locales fuera del repositorio y utilizar un archivo de ejemplo sin secretos para documentar las variables necesarias.

### 6. Archivos y control de versiones
- `.env` — configuración local; no se versiona.
- `.gitignore` — debe excluir `.env`.
- `.env.example` — ejemplo sin valores secretos.
- **Commit:** Pendiente de registrar para los cambios en archivos versionados. El archivo `.env` local no debe incluirse en el commit.

### 7. Pruebas y verificación
- **Prueba registrada:** La fuente no confirma una prueba de inicialización de Firebase.
- **Verificación pendiente:** comprobar que la aplicación lea las variables necesarias y que el archivo `.env` no esté siendo rastreado por Git.
- **Resultado:** Pendiente de confirmar.

### 8. Aprendizaje y conclusiones
Se reforzó la diferencia entre variables públicas de configuración y secretos privados. El prefijo `EXPO_PUBLIC_` implica que el valor puede quedar incluido en el paquete de la aplicación, por lo que no debe utilizarse para guardar secretos de servidor.

### 9. Observaciones y pendientes
No registrar valores de credenciales en prompts, capturas ni documentación. Revisar el historial de Git si el archivo `.env` llegó a subirse al repositorio.

---

## Entrada #10 — Adaptación de expo-notifications para Expo Go

### 1. Datos de la interacción
- **Fecha:** 2026-11-12
- **Integrante:** Marlon Gomez
- **Herramienta:** Claude
- **Tipo de asistencia:** Depuración y adaptación de servicios.

### 2. Objetivo y contexto técnico
Revisar el aviso generado por `expo-notifications` en Expo Go y adaptar el servicio de notificaciones para evitar cargar el módulo en un entorno donde no se encuentra disponible la funcionalidad requerida.

### 3. Prompt utilizado
Se compartió el log de advertencia de `expo-notifications` y se preguntó:
> "Y no hay forma de cambiar esto para que no salga el aviso ?"

Posteriormente se compartió el código de `src/services/notifications.js`.

### 4. Respuesta y solución propuesta por la IA
Claude propuso detectar el entorno mediante `expo-constants`, cargar `expo-notifications` de forma condicional utilizando `require` solo cuando no se esté ejecutando en Expo Go y hacer que `registerForPushToken` devuelva `null` en Expo Go.

### 5. Aplicación de la respuesta
- **Se implementó:** La fuente registra la propuesta de adaptar la carga del módulo según el entorno.
- **Se modificó:** Se señaló `src/services/notifications.js` como archivo de intervención; confirmar el contenido final.
- **Se descartó:** No se documentaron descartes.
- **Decisión del desarrollador:** Separar el comportamiento de Expo Go del comportamiento esperado en un development build.

### 6. Archivos y control de versiones
- `src/services/notifications.js`
- **Commit:** Pendiente de registrar.
- **Referencia sugerida en código:** `// AI-assisted: see docs/AI_LOG.md #11`.

### 7. Pruebas y verificación
- **Prueba registrada:** No se dejó un resultado definitivo en la fuente.
- **Verificación pendiente:** comprobar que el aviso ya no aparezca en Expo Go y que la autenticación y el resto de la aplicación sigan funcionando.
- **Resultado:** Pendiente de confirmar.

### 8. Aprendizaje y conclusiones
Se comprendió que algunas funcionalidades de notificaciones push dependen del entorno de ejecución y que no todos los módulos nativos se comportan igual en Expo Go y en un development build.

### 9. Observaciones y pendientes
La adaptación para Expo Go no demuestra que las notificaciones push estén completamente implementadas. Probar el registro y recepción de notificaciones en el entorno compatible que se utilizará para la entrega.

---

## Entrada #11 — Internacionalización (i18n) y comparación de alternativas

### 1. Datos de la interacción
- **Fecha:** 2026-11-12
- **Integrante:** Marlon Gomez
- **Herramienta:** Claude
- **Tipo de asistencia:** Explicación conceptual y comparación de herramientas.

### 2. Objetivo y contexto técnico
Comprender qué es i18n, identificar el método utilizado en el proyecto para manejar traducciones y compararlo con librerías especializadas.

### 3. Prompt utilizado
> "Que hace i18n"

> "Esa es la mejor forma o hay alguna libreria ?"

### 4. Respuesta y solución propuesta por la IA
Claude explicó el concepto de internacionalización y el uso de un diccionario de traducciones junto con Context API y AsyncStorage. Comparó esta implementación con `i18next/react-i18next`, `i18n-js` y `expo-localization`.

### 5. Aplicación de la respuesta
- **Se implementó:** La consulta documenta la revisión de la solución propia.
- **Se modificó:** No se registraron modificaciones concretas.
- **Se descartó:** No se documenta que se haya instalado o adoptado una librería externa.
- **Decisión del desarrollador:** La fuente indica que se mantuvo la solución propia, pero se debe confirmar que esa decisión se conservó en el código final.

### 6. Archivos y control de versiones
- `src/i18n/translations.js`
- `src/context/LenguageContext.js`
- **Commit:** Pendiente de registrar.

### 7. Pruebas y verificación
- **Verificación registrada:** Revisión de la documentación del enunciado respecto al selector de idioma y el uso de AsyncStorage.
- **Prueba funcional:** Pendiente de confirmar el cambio de idioma y la persistencia de la selección al reiniciar la aplicación.

### 8. Aprendizaje y conclusiones
Se comprendió que i18n es el enfoque de internacionalización de una aplicación y que puede implementarse mediante un diccionario propio y Context API. También se conocieron librerías alternativas y los criterios para decidir cuándo vale la pena incorporarlas.

### 9. Observaciones y pendientes
Confirmar que el nombre `LenguageContext.js` se mantenga o se corrija de forma consistente en todos los imports y exports.

---

## Entrada #12 — Corrección de FormField y del contexto de idioma

### 1. Datos de la interacción
- **Fecha:** 2026-11-12
- **Integrante:** Marlon Gomez
- **Herramienta:** Claude
- **Tipo de asistencia:** Depuración de componentes, imports y Context API.

### 2. Objetivo y contexto técnico
Revisar el componente `FormField` y solucionar un error relacionado con un valor `undefined` al utilizar el hook del contexto de idioma.

### 3. Prompt utilizado
> "Que vez mal aqui:"

**Material compartido:** código de `FormField.js`.

Después:
> "Justo me pasa el error del undefined. pero mi app.js esta asi"

**Material compartido:** código de `App.js`.

### 4. Respuesta y solución propuesta por la IA
Claude señaló una posible inconsistencia entre los nombres `Language` y `Lenguage` en los imports y exports. También explicó que `t(error)` espera recibir claves existentes en el diccionario de traducciones y recomendó comprobar el nombre exacto del hook exportado y si se utiliza una exportación nombrada o por defecto.

### 5. Aplicación de la respuesta
- **Se implementó:** Se identificó la inconsistencia de nombres como punto de revisión.
- **Se modificó:** La fuente no confirma los cambios finales realizados.
- **Se descartó:** No se registraron descartes.
- **Decisión del desarrollador:** Verificar que el nombre y tipo de exportación coincidan con el import utilizado en cada componente.

### 6. Archivos y control de versiones
- `src/components/FormField.js`
- `src/context/LenguageContext.js`
- **Commit:** Pendiente de registrar.
- **Referencia sugerida en código:** `// AI-assisted: see docs/AI_LOG.md #15`, solo si el código fue modificado con asistencia de IA.

### 7. Pruebas y verificación
- **Prueba sugerida en la interacción:** inspeccionar los exports reales del módulo, por ejemplo mediante `console.log(Object.keys(modulo))`.
- **Resultado:** Pendiente de confirmar si se ejecutó esa comprobación y si el error dejó de aparecer.

### 8. Aprendizaje y conclusiones
Se comprendió que los nombres de las exportaciones e importaciones deben coincidir exactamente. También se reforzó la necesidad de que las claves enviadas a la función de traducción existan en el diccionario correspondiente.

### 9. Observaciones y pendientes
Confirmar el nombre definitivo del contexto de idioma y unificarlo en todos los archivos.

---

## Entrada #13 — Corrección de errores durante el arranque de la aplicación

### 1. Datos de la interacción
- **Fecha:** 2026-11-12
- **Integrante:** Marlon Gomez
- **Herramienta:** Claude
- **Tipo de asistencia:** Depuración de configuración, dependencias y Context API.

### 2. Objetivo y contexto técnico
Resolver varios mensajes de error y advertencia que impedían o dificultaban el inicio de la aplicación: recurso de ícono de Android no encontrado, error relacionado con `bytecode`, acceso a `incomingTripId` desde un contexto nulo y advertencia de Reanimated.

### 3. Prompt utilizado
Se compartieron los logs de error y se preguntó:
> "Unable to resolve asset ./assets/android-icon-foreground.png ... A que se debe este error:"

También se compartieron los mensajes:
- `Cannot read property 'bytecode' of undefined`.
- `Cannot read property 'incomingTripId' of null`.
- "A que se debe este error." junto con la advertencia de Reanimated.

### 4. Respuesta y solución propuesta por la IA
Claude relacionó el error del ícono con un archivo inexistente o una ruta incorrecta en `app.json`. Para `bytecode`, señaló posibles desajustes de versiones o una versión desactualizada de Expo Go, y recomendó revisar las dependencias. Para `incomingTripId`, explicó que el componente que consume el contexto no estaba dentro de `TripProvider` y que debía organizarse dentro de la jerarquía de proveedores correspondiente, incluyendo `AuthProvider`. Sobre Reanimated, indicó que el mensaje descrito era una advertencia y no necesariamente un error que impidiera iniciar la aplicación.

### 5. Aplicación de la respuesta
- **Se implementó:** La fuente indica que se realizaron cambios después de las recomendaciones.
- **Se modificó:** `app.json` y `App.js` aparecen como archivos relacionados con la solución.
- **Se descartó:** No se documenta si se aplicó alguna acción para ocultar la advertencia de Reanimated.
- **Decisión del desarrollador:** Organizar los proveedores para que los componentes consumidores estén dentro del contexto requerido y revisar las rutas de los recursos.

### 6. Archivos y control de versiones
- `app.json`
- `App.js`
- **Commit:** Pendiente de registrar.
- **Referencia sugerida en código:** `// AI-assisted: see docs/AI_LOG.md #16`, si se modificó el archivo con asistencia de IA.

### 7. Pruebas y verificación
- **Prueba registrada:** La fuente indica que el proyecto abrió correctamente después de los cambios.
- **Resultado:** Se logró iniciar la aplicación según el registro fuente.

### 8. Aprendizaje y conclusiones
Se comprendió que un contexto de React solo está disponible para los componentes que se encuentran dentro de su Provider. También se reforzó la importancia de revisar las rutas de recursos declaradas en `app.json` y distinguir entre errores que bloquean la ejecución y advertencias.

### 9. Observaciones y pendientes
Confirmar que el error de `bytecode` no vuelva a presentarse y que la advertencia de Reanimated no afecte las funcionalidades requeridas.

---

## Entrada #14 — Configuración de Google Maps API y URL del backend

### 1. Datos de la interacción
- **Fecha:** 2026-11-12
- **Integrante:** Marlon Gomez
- **Herramienta:** Claude
- **Tipo de asistencia:** Configuración de servicios externos e investigación técnica.

### 2. Objetivo y contexto técnico
Identificar dónde obtener las credenciales de Google Maps y cómo configurar la URL del backend para el proyecto UberClone.

### 3. Prompt utilizado
Se realizaron las siguientes consultas:
> "de donde obtengo para mi proyecto estos datos de las key"

Se compartieron los nombres de las variables `EXPO_PUBLIC_GOOGLE_MAPS_API_KEY` y `EXPO_PUBLIC_BACKEND_URL`.

Después:
> "Ya me sale el poryecto, sera porque lo tengo en firebase tambien?"

> "No me refiero a que google cloud en proyectos me sale el de ubeclone tal vez es porque ya lo tengo creado en firebase o que ?"

> "como lo hago ?"

Esta última consulta se relacionó con la vinculación de facturación y las alertas de presupuesto.

También se preguntó:
> "En restricciones de la apí para las credenciales que debo seleccionar."

Y:
> "No aparece Directions API / Distance Matrix API, solo sale Routes API y ya las busque en la biblioteca y tampoco"

### 4. Respuesta y solución propuesta por la IA
Claude explicó cómo crear una clave en Google Cloud y el propósito de la URL del backend. Aclaró que un proyecto de Firebase también está asociado a un proyecto de Google Cloud. Orientó sobre la vinculación de facturación, la creación de presupuestos con alertas y las restricciones de API para las credenciales. Finalmente, explicó que Directions API y Distance Matrix API corresponden a servicios anteriores y que la alternativa indicada en la consulta era Routes API, utilizando `computeRoutes`.

### 5. Aplicación de la respuesta
- **Se implementó:** Se identificaron las variables necesarias para la configuración del servicio.
- **Se modificó:** La propuesta contempla utilizar Routes API en lugar de buscar Directions API o Distance Matrix API.
- **Se descartó:** No se documenta si se habilitaron y probaron todas las API recomendadas.
- **Decisión del desarrollador:** Revisar el uso de Routes API y mantener la clave de Google Maps separada de las credenciales privadas del backend.

### 6. Archivos y control de versiones
- `.env` — variables locales.
- `.env.example` — nombres de variables sin credenciales reales.
- **Commit:** Pendiente de registrar. No versionar valores secretos.

### 7. Pruebas y verificación
- **Verificación registrada:** Se consultó la consola de Google Cloud y se identificó Routes API como alternativa disponible en la biblioteca, según el registro de la conversación.
- **Prueba funcional:** Pendiente de confirmar una solicitud real a Routes API desde el flujo previsto.
- **Resultado:** Configuración y disponibilidad revisadas; funcionamiento de la integración pendiente de confirmar.

### 8. Aprendizaje y conclusiones
Se comprendió la relación entre Firebase y Google Cloud, la función de las claves API y la diferencia entre variables públicas de la aplicación y secretos que deben permanecer en el backend. También se identificó Routes API como alternativa para calcular rutas.

### 9. Observaciones y pendientes
Las variables `EXPO_PUBLIC_*` pueden quedar incluidas en el paquete de la aplicación. Aplicar restricciones de API y no almacenar secretos del servidor en variables públicas. Confirmar con la profesora el servicio de rutas utilizado.

---

## Entrada #15 — Validación del año del vehículo

### 1. Datos de la interacción
- **Fecha:** 2026-11-12
- **Integrante:** Marlon Gomez
- **Herramienta:** Claude
- **Tipo de asistencia:** Explicación de validaciones de formularios.

### 2. Objetivo y contexto técnico
Comprender una condición de validación del formulario de información del vehículo que impide registrar un año posterior al año actual.

### 3. Prompt utilizado
> "que hace esta validacion ?"

**Material compartido:**
```js
else if (Number(f.year) > now.getFullYear()) e.year = 'err.yearFuture';
```

### 4. Respuesta y solución propuesta por la IA
Claude explicó que la condición convierte el año ingresado a número y lo compara con el año actual. Si el valor ingresado es mayor, asigna la clave de error `err.yearFuture` a `e.year`. También explicó que el orden de las condiciones dentro de la cadena de validaciones puede afectar cuál error se asigna.

### 5. Aplicación de la respuesta
- **Se implementó:** La consulta se utilizó para comprender la validación existente.
- **Se modificó:** No se registraron modificaciones de código.
- **Se descartó:** No se registraron descartes.
- **Decisión del desarrollador:** Mantener la validación si corresponde al requisito del formulario de vehículo.

### 6. Archivos y control de versiones
- **Archivo:** formulario de vehículo; ruta exacta pendiente de identificar.
- **Commit:** No aplica si solo se solicitó una explicación.

### 7. Pruebas y verificación
- **Prueba registrada:** No se documentó una ejecución.
- **Verificación pendiente:** ingresar un año futuro y comprobar que aparezca el mensaje correspondiente; probar también un año permitido.
- **Resultado:** Pendiente de confirmar.

### 8. Aprendizaje y conclusiones
Se comprendió el uso de `Number()` para convertir el dato ingresado y de `getFullYear()` para obtener el año actual. También se identificó cómo asignar una clave de traducción al error de un campo.

### 9. Observaciones y pendientes
Verificar que `err.yearFuture` exista en los diccionarios de traducción de los idiomas disponibles.

---

## Entrada #16 — Comprensión de las pruebas de tarifas, ganancias y fechas

### 1. Datos de la interacción
- **Fecha:** 2026-11-12
- **Integrante:** Marlon Gomez
- **Herramienta:** Claude
- **Tipo de asistencia:** Explicación de pruebas automatizadas.

### 2. Objetivo y contexto técnico
Comprender el propósito y funcionamiento de un archivo de pruebas que utiliza `node:assert` para validar diferentes utilidades del proyecto.

### 3. Prompt utilizado
> "Que hace esto:"

**Material compartido:** código completo del archivo de pruebas que utiliza `node:assert`.

### 4. Respuesta y solución propuesta por la IA
Claude explicó que el archivo contiene pruebas automáticas para comprobar distintos comportamientos: ejemplos de tarifas de la sección 5 del enunciado, tarifa mínima, servicio premium, propinas, saldo, resumen de viajes, validación de edad mayor de 18 años, inicio de semana y formato de moneda colombiana (COP). También indicó cómo ejecutar las pruebas con Node.js.

### 5. Aplicación de la respuesta
- **Se implementó:** Se utilizó la explicación para identificar qué valida cada bloque de pruebas.
- **Se modificó:** No se documentaron cambios al archivo de pruebas.
- **Se descartó:** No se registraron descartes.
- **Decisión del desarrollador:** Utilizar las pruebas como mecanismo de comprobación de las funciones del proyecto.

### 6. Archivos y control de versiones
- `src/utils/*.test.js` — archivos de pruebas mencionados de forma general.
- **Commit:** Pendiente de registrar.

### 7. Pruebas y verificación
- **Comando sugerido:** ejecutar el archivo de pruebas con Node.js, utilizando la ruta real del archivo correspondiente.
- **Resultado esperado mencionado:** `All tests passed`.
- **Resultado obtenido:** Pendiente de confirmar; la fuente no acredita que la ejecución haya finalizado correctamente.

### 8. Aprendizaje y conclusiones
Se comprendió la utilidad de las pruebas automatizadas y de las aserciones para comparar resultados esperados con resultados reales. También se identificó que las pruebas permiten detectar regresiones en cálculos, validaciones y formatos.

### 9. Observaciones y pendientes
Registrar el comando exacto ejecutado y el resultado real de la terminal cuando se complete la verificación.

---