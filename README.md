# SkiApp: Navegador de pistas y grabador GPS para esquiadores

[![Última versión](https://img.shields.io/badge/Versi%C3%B3n-v4.6.0-0B5F63)](https://github.com/RHerAle/SkiApp-Releases/releases/tag/v4.6.0)
[![Android](https://img.shields.io/badge/Android-8.0%2B%20(Oreo%20a%2016)-34D399?logo=android&logoColor=white)](https://github.com/RHerAle/SkiApp-Releases/releases/download/v4.6.0/SkiApp-v4.6.0.apk)
[![iOS](https://img.shields.io/badge/iOS-16.0%2B-000000?logo=apple&logoColor=white)](https://github.com/RHerAle/SkiApp-Releases/releases/download/v4.6.0/SkiApp-iOS-v4.6.0.ipa)
[![Grafos](https://img.shields.io/badge/Grafos-83%20(82%20estaciones)-0284C7)](https://github.com/RHerAle/SkiApp-Releases#cat%C3%A1logo-completo-de-83-grafos-82-estaciones-y-red-de-demostraci%C3%B3n)
[![Sin conexión](https://img.shields.io/badge/Sin%20conexi%C3%B3n-100%25%20A*-F59E0B)](https://github.com/RHerAle/SkiNav)
[![Licencia de datos](https://img.shields.io/badge/Datos-ODbL--1.0%20%2B%20Copernicus-64748B)](https://opendatacommons.org/licenses/odbl/)

> Navega por pistas y remontes con rutas calculadas por A*, consulta el estado meteorológico y las esperas de Ski Bus, registra tus descensos con telemetría GNSS y barométrica, y actualiza la aplicación vía GitHub Releases. Todo funciona sin cobertura ni consumo de datos móviles en 83 grafos: 82 estaciones reales en España, Italia, Francia y China, más una red de demostración.

---

## Navegación sin conexión en grandes dominios

En estaciones de esquí de gran extensión como Baqueira Beret, Les 3 Vallées, Val Gardena o Sierra Nevada surgen dificultades frecuentes:
1. **Mapas de papel mojados o deteriorados:** En redes con decenas de kilómetros y bifurcaciones en cotas altas, entrar por error en una pista que supera tu nivel entraña riesgos.
2. **Cierres de remontes por viento o aludes:** Si el viento obliga a detener un remonte clave en un collado, el esquiador puede quedar sin ruta de regreso antes del fin de la jornada.
3. **Falta de cobertura móvil:** Los servicios basados en la nube dejan de responder y agotan la batería del teléfono al buscar señal en cumbres. SkiApp almacena toda la topología en la memoria del dispositivo y opera sin conexión a internet.
4. **Horarios de Ski Bus:** Conectar sectores distantes mediante lanzaderas por carretera exige conocer la hora exacta de salida sin esperas bajo el frío.

SkiApp resuelve estas situaciones en tu teléfono móvil sin requerir conexión de datos.

---

## Novedades de la versión 4.6.0

SkiApp 4.6.0 incorpora el Nivel 1 de puntos de quedada compartibles por enlace en Android e iOS, con cálculo de ruta según el nivel guardado y soporte en mapa 2D y visor 3D.

### Enlaces de descarga oficial

* **Paquete Android:** [SkiApp-v4.6.0.apk](https://github.com/RHerAle/SkiApp-Releases/releases/download/v4.6.0/SkiApp-v4.6.0.apk) (5,19 MB, 5.191.685 bytes, SHA-256: `6727fa271296eee9a0fdc74ece272344570a00e048510012a69f9098059368e3`)
* **Paquete iOS:** [SkiApp-iOS-v4.6.0.ipa](https://github.com/RHerAle/SkiApp-Releases/releases/download/v4.6.0/SkiApp-iOS-v4.6.0.ipa) (3,91 MB, 3.911.336 bytes, SHA-256: `edef8fe58de71499c9a10e8f9e9514559dc4b66dbb50e5de3dd0dc11ad493b15`)

### Nuevas características de la versión 4.6.0

* **Puntos de quedada compartibles por enlace (Nivel 1):** permite crear y compartir un punto de encuentro en Android e iOS con etiqueta, hora, nota opcional y nombre de quien convoca mediante enlaces `https://rherale.github.io/SkiApp-Releases/quedar` o `skiapp://quedar`.
* **Cálculo automático según nivel guardado:** al abrir un enlace en SkiApp, la aplicación resuelve la estación y el nodo más próximo y calcula la ruta y la hora estimada de llegada conforme a la dificultad máxima guardada por cada esquiador.
* **Soporte en mapa 2D y visor 3D:** muestra el pin diferenciado del punto de encuentro sobre el mapa 2D (`PintorMapa` en Android y `MapaKit` en iOS) y en la escena 3D (`Escena3d`, `Escena3D` y `visor3d.js`).
* **Puente estático clicable:** la página estática en `https://rherale.github.io/SkiApp-Releases/quedar` muestra los datos de la quedada sin requerir servidor y ofrece un enlace clicable para abrirla en SkiApp.
* **Numeración de versión:** actualiza Android (`4.6.0`, `versionCode = 17`) e iOS (`4.6.0`, `CFBundleVersion = 17`).

---

## Novedades de la versión 4.5.0

SkiApp 4.5.0 incorpora el visualizador 3D de estaciones en Android e iOS y la reproducción animada 3D de sesiones grabadas o importadas en formato `.gpx` y `.tcx`.

### Enlaces de descarga oficial

* **Paquete Android:** [SkiApp-v4.5.0.apk](https://github.com/RHerAle/SkiApp-Releases/releases/download/v4.5.0/SkiApp-v4.5.0.apk) (5,16 MB, 5.158.585 bytes, SHA-256: `56ec8657d704612a94180d88e368bbe4a78e5024232398222a390a4d7a682452`)
* **Paquete iOS:** [SkiApp-iOS-v4.5.0.ipa](https://github.com/RHerAle/SkiApp-Releases/releases/download/v4.5.0/SkiApp-iOS-v4.5.0.ipa) (3,78 MB, 3.776.315 bytes, SHA-256: `f7defc76898635b43898be4815c70a2d435b5b1a4336e90541955202c36fa9f3`)

### Nuevas características de la versión 4.5.0

* **Visualizador 3D de estaciones:** Integra MapLibre GL JS 4.7.1 en local con terreno 3D sobre teselas de elevación AWS Terrarium (`exaggeration = 1,3`), estilo Nieve 3D limpio por defecto con sombreado de relieve y conmutador a capa Mapa 3D (OSM), además de pistas coloreadas por dificultad, remontes y ruta destacada.
* **Reproducción animada 3D de bajadas:** Permite reproducir sesiones grabadas o trazas importadas por `.gpx` y `.tcx` desde el detalle de sesión, con detección automática de estación y seguimiento continuo de cámara.
* **Paridad en Android e iOS:** Añade controles nativos accesibles en `Visor3dFragment` (Android) y `PantallaVisor3D` (iOS), caché en disco para relieve DEM y teselas OSM, e integración con los temas claro, oscuro y exterior.
* **Numeración de versión:** Actualiza Android (`4.5.0`, `versionCode = 16`) e iOS (`4.5.0`, `CFBundleVersion = 16`).

---

## Novedades de la versión 4.4.2

SkiApp 4.4.2 corrige los filtros de entrada en Android para abrir y compartir archivos `.gpx` y `.tcx` desde WhatsApp, gestores de archivos y Drive.

### Enlaces de descarga oficial

* **Paquete Android:** [SkiApp-v4.4.2.apk](https://github.com/RHerAle/SkiApp-Releases/releases/download/v4.4.2/SkiApp-v4.4.2.apk) (4,89 MB, 4.889.088 bytes, SHA-256: `75596274a10abb37b1f3a079ca00ca510fe583b0832905d8a7189ed46dfc8d0c`)
* **Paquete iOS:** [SkiApp-iOS-v4.4.2.ipa](https://github.com/RHerAle/SkiApp-Releases/releases/download/v4.4.2/SkiApp-iOS-v4.4.2.ipa) (3,39 MB, 3.389.843 bytes, SHA-256: `c2c35bfa3134e2122aab2c11e6b4e90c2e0e2f25d6a0f919c3c08e7b51e85943`)

### Nuevas características de la versión 4.4.2

* **Filtros `ACTION_VIEW` para URIs `content://` opacas:** Separa el bloque de tipos MIME de los filtros de patrón de ruta, añade `CATEGORY_BROWSABLE` y amplía los tipos aceptados (`application/gpx`, `application/tcx+xml`, `application/xml`, `text/xml`, `application/octet-stream`).
* **Filtro por extensión sin MIME:** Mantiene `host="*"` y los patrones `.gpx`, `.GPX`, `.tcx` y `.TCX` para gestores que lanzan `ACTION_VIEW` sin tipo MIME.
* **Soporte `ACTION_SEND`:** Registra la acción de compartir en el manifiesto y lee `Intent.EXTRA_STREAM` o `clipData` en `MainActivity` para importar al historial archivos `.gpx` y `.tcx` compartidos desde otras aplicaciones.
* **Numeración de versión:** Actualiza Android (`4.4.2`, `versionCode = 15`) e iOS (`4.4.2`, `CFBundleVersion = 15`).

---

## Novedades de la versión 4.4.1

SkiApp 4.4.1 añade almacenamiento externo en disco para trazas grandes en Android, filtro de mediana contra picos falsos de velocidad GPS, soporte `.tcx` junto a `.gpx` y submuestreo visual para sesiones largas en Android e iOS.

### Enlaces de descarga oficial

* **Paquete Android:** [SkiApp-v4.4.1.apk](https://github.com/RHerAle/SkiApp-Releases/releases/download/v4.4.1/SkiApp-v4.4.1.apk) (4,89 MB, 4.888.512 bytes, SHA-256: `1ae60bd5d5b981a46feafbb2c52516d73aec5dcd438fe0f608d8c30833aa02e3`)
* **Paquete iOS:** [SkiApp-iOS-v4.4.1.ipa](https://github.com/RHerAle/SkiApp-Releases/releases/download/v4.4.1/SkiApp-iOS-v4.4.1.ipa) (3,39 MB, 3.389.855 bytes, SHA-256: `912a449779bc905c329ffddd266bd3e3824f1c9f9d487806e19c7bff8247a6de`)

### Nuevas características de la versión 4.4.1

* **Trazas grandes en disco (`TrazasEnDisco`):** Almacena fuera de SQLite los puntos de sesiones extensas en Android para evitar el límite de 2 MB de `CursorWindow` en Room.
* **Filtro de mediana de 5 muestras:** Suaviza la velocidad entre muestras consecutivas en Android e iOS para descartar picos falsos de velocidad máxima GPS.
* **Soporte `.tcx` junto a `.gpx`:** Permite importar entrenamientos en formato TCX desde el historial o desde el sistema en Android e iOS con cálculo completo de telemetría y control de duplicados.
* **Submuestreo visual de trazas:** Reduce los puntos dibujados en mapa y perfil de altitud cuando la sesión supera los 18 000 puntos, conservando intactos los datos registrados.
* **Numeración de versión:** Actualiza Android (`4.4.1`, `versionCode = 14`) e iOS (`4.4.1`, `CFBundleVersion = 14`).

---

## Novedades de la versión 4.4.0

SkiApp 4.4.0 incorpora la importación de archivos `.gpx` al historial de sesiones en Android e iOS con cálculo completo de telemetría, soporte de husos horarios y apertura directa desde el sistema.

### Enlaces de descarga oficial

* **Paquete Android:** [SkiApp-v4.4.0.apk](https://github.com/RHerAle/SkiApp-Releases/releases/download/v4.4.0/SkiApp-v4.4.0.apk) (4,89 MB, 4.886.032 bytes, SHA-256: `c52e40ad99e8801f2575f5103a6dafc24710f88969d1ac63cefb005379fc6065`)
* **Paquete iOS:** [SkiApp-iOS-v4.4.0.ipa](https://github.com/RHerAle/SkiApp-Releases/releases/download/v4.4.0/SkiApp-iOS-v4.4.0.ipa) (3,38 MB, 3.381.447 bytes, SHA-256: `beacbf801b9c3ff0e9c5a9d4ca4ddbefeb839a5cc50ea985a596e581a07ee5f1`)

### Nuevas características de la versión 4.4.0

* **Importación de trazas GPX:** Analiza archivos GPX 1.0 y 1.1 con cálculo de distancia, desnivel, velocidades, tiempos por actividad y calorías mediante `Acumulador`, `ActivityRecognizer` y `CalorieCalculator`.
* **Husos horarios y validaciones:** Admite marcas temporales con desplazamientos horarios distintos de UTC (como `+08:00`), limita el tamaño máximo a 20 MB, bloquea entidades XML externas y evita sesiones duplicadas en el historial.
* **Botón en Historial y apertura directa:** Añade el botón «Importar GPX» en la pestaña Historial de Android e iOS y registra el manejo de ficheros `.gpx` al abrirlos desde Archivos o WhatsApp.
* **Numeración de versión:** Actualiza Android (`4.4.0`, `versionCode = 13`) e iOS (`4.4.0`, `CFBundleVersion = 13`) para mantener alineados ambos paquetes.

---

## Novedades de la versión 4.3.2

SkiApp 4.3.2 es una actualización de mantenimiento para Android e iOS que conserva marcada la pestaña activa en pantallas hijas y desactiva el contraste alto al elegir el tema oscuro o del sistema en Ajustes.

### Enlaces de descarga oficial

* **Paquete Android:** [SkiApp-v4.3.2.apk](https://github.com/RHerAle/SkiApp-Releases/releases/download/v4.3.2/SkiApp-v4.3.2.apk) (4,87 MB, 4.874.396 bytes, SHA-256: `6e33dff81a06486d5aedee90b7bad559dfa9eb620faa937b0b8832c69e66e93c`)
* **Paquete iOS:** [SkiApp-iOS-v4.3.2.ipa](https://github.com/RHerAle/SkiApp-Releases/releases/download/v4.3.2/SkiApp-iOS-v4.3.2.ipa) (3,34 MB, 3.343.466 bytes, SHA-256: `321fa044d94f137b636277429bba67d4693e70e7c59dcbad526e4f8b77ae9dda`)

### Correcciones de la versión 4.3.2

* **Pestaña activa en pantallas hijas:** Mantiene seleccionada la pestaña correspondiente al navegar a destinos hijos (`Ajustes`, `Acerca`, `Licencias`, `Detalle`, `Cortes`) y tras recrear la actividad, además de volver a la raíz de la pestaña al pulsarla de nuevo.
* **Contraste alto y tema en Ajustes:** Desactiva el modo de contraste alto (`exterior`) al elegir «Oscuro» o «Como el sistema» en Ajustes tanto en Android como en iOS.
* **Paridad de versión en iOS:** Actualiza la numeración de compilación (`4.3.2`, `CFBundleVersion = 12`) para mantener alineados ambos paquetes.

---

## Novedades de la versión 4.3.1

SkiApp 4.3.1 es una actualización de mantenimiento para Android e iOS que corrige el solapamiento con las barras del sistema en Android 15 (`targetSdk 35`) y sincroniza el modo oscuro en toda la interfaz.

### Enlaces de descarga oficial

* **Paquete Android:** [SkiApp-v4.3.1.apk](https://github.com/RHerAle/SkiApp-Releases/releases/download/v4.3.1/SkiApp-v4.3.1.apk) (4,87 MB, 4.873.108 bytes, SHA-256: `596d36bb9d099cbf73d4519099e888191eb5f288ba2f53ad8930f84e16d07f7f`)
* **Paquete iOS:** [SkiApp-iOS-v4.3.1.ipa](https://github.com/RHerAle/SkiApp-Releases/releases/download/v4.3.1/SkiApp-iOS-v4.3.1.ipa) (3,34 MB, 3.343.394 bytes, SHA-256: `13fd0f5d3331d39dd94686c42463428dd663c612c3cfcc742b8df78476b1471a`)

### Correcciones de la versión 4.3.1

* **Márgenes de pantalla en Android 15:** Aplica los márgenes de la barra de notificaciones, el recorte de cámara y la barra de navegación en `MainActivity` y `activity_main.xml` para evitar solapamientos bajo la vista de borde a borde de Android 15 (`targetSdk 35`).
* **Sincronización del modo oscuro:** Inicializa el modo nocturno al arrancar el proceso en `SkiAppApplication`, sincroniza el fondo de ventana y los iconos de las barras del sistema con el tema activo, y desactiva la inversión automática del sistema con `android:forceDarkAllowed="false"`.
* **Paridad de versión en iOS:** Actualiza la numeración de compilación (`4.3.1`, `CFBundleVersion = 11`) para mantener alineados ambos paquetes.

---

## Novedades de la versión 4.3.0

SkiApp 4.3.0 refuerza la fiabilidad de la grabación GPS en segundo plano, migra la persistencia de sesiones en ambas plataformas, corrige la heurística A\* en los 83 grafos de estaciones, endurece el actualizador OTA y amplía la accesibilidad en Android e iOS.

### Enlaces de descarga oficial

* **Paquete Android:** [SkiApp-v4.3.0.apk](https://github.com/RHerAle/SkiApp-Releases/releases/download/v4.3.0/SkiApp-v4.3.0.apk) (4,87 MB, 4.872.620 bytes, SHA-256: `e377094e8a6c33063fc1df0b20426d399fdc0e3ef11978e3f6e486ad1142db30`)
* **Paquete iOS:** [SkiApp-iOS-v4.3.0.ipa](https://github.com/RHerAle/SkiApp-Releases/releases/download/v4.3.0/SkiApp-iOS-v4.3.0.ipa) (3,34 MB, 3.343.397 bytes, SHA-256: `018207b186314e6f31cad15c4226c7fd7d94072e631dabf1b1f033337f71f37f`)

### Nuevas características y mejoras de la versión 4.3.0

* **Grabación GPS sin bloqueos y Room con KSP:** Descarga de la escritura fuera del hilo principal, respaldo conservado hasta confirmar el guardado en Room, esquema exportado con KSP y lista ligera del historial.
* **Actualizador OTA endurecido y lotes en Open-Meteo:** Exigencia de HTTPS y limpieza de paquetes APK antiguos en la variante GitHub, junto con peticiones agrupadas en lote a Open-Meteo.
* **Heurística A\* admisible y TalkBack:** Corrección de admisibilidad en los 83 grafos, lecturas con `Formato.hablado`, aviso OSM accesible y píldora de previsión adaptada para TalkBack.
* **APK reducido y variante Google Play:** Optimización R8 de recursos y grafos (`4,87 MB`) y preparación de sabores `github` y `play` con `targetSdk = 35`.
* **Mejoras nativas en iOS:** Reloj de pared sin deriva en segundo plano, historial migrado a disco fuera de `UserDefaults`, retirada del barómetro ocioso, aislamiento `@MainActor` y protección en la Actividad en directo, mapa sin redibujo continuo, corrección OTA para `.ipa`, paridad de telemetría, GPX y VoiceOver, y nueva suite `SkiAppTests`.

---

## Novedades de la versión 4.2.0

SkiApp 4.2.0 regenera por completo la cartografía de todas las estaciones a partir de datos reales de OpenStreetMap y cotas de Copernicus GLO-30, incorpora Beidahu (China) hasta alcanzar 83 grafos, adapta la previsión meteorológica a la zona horaria y temporada de cada dominio y refuerza la robustez numérica de los motores `SkiNav` y `SkiTracker`.

### Enlaces de descarga oficial

* **Paquete Android:** [SkiApp-v4.2.0.apk](https://github.com/RHerAle/SkiApp-Releases/releases/download/v4.2.0/SkiApp-v4.2.0.apk) (5,14 MB, 5.142.802 bytes, SHA-256: `b946085225e3e8874a551d57a50e4eb4a2d17d28c36f44656b3d4e023792c31d`)
* **Paquete iOS:** [SkiApp-iOS-v4.2.0.ipa](https://github.com/RHerAle/SkiApp-Releases/releases/download/v4.2.0/SkiApp-iOS-v4.2.0.ipa) (2,94 MB, 2.937.711 bytes, SHA-256: `6af5acff13e8354950b01f82c94256c842600284c144aaa20504a27ade20357a`)

### Nuevas características y mejoras de la versión 4.2.0

* **Regeneración completa de los 82 grafos de estaciones:** Reconstrucción íntegra desde OpenStreetMap con elevaciones reales del modelo Copernicus GLO-30, sin enlaces sintéticos de autobús ni desniveles estimados. Incluye la separación de dominios colindantes y la ampliación de las cajas de cobertura geográfica.
* **Nueva estación Beidahu (Jilin, China):** Incorporación de Beidahu (`59,6 km` de pistas y 16 remontes, de `506 m` a `1.398 m`) con zona horaria `Asia/Shanghai` y calendario de temporada propio, sumando 83 grafos en total (82 estaciones reales y la red de demostración).
* **Previsión por zona horaria, temporada y desnivel real:** Evaluación de horarios de remontes en la hora local de cada estación, aviso de poca nieve natural dentro de temporada sin cierre erróneo de pistas con nieve producida y cálculo de desnivel con signo (`+` y `−`) y sentido real en rutas.
* **Pistas sin dificultad etiquetada y atribución de datos:** Las pistas de OpenStreetMap sin etiqueta de dificultad pasan a tratarse como dificultad máxima con trazo marrón en el mapa y en la leyenda. Se actualiza la atribución de licencias para incluir OpenStreetMap (ODbL 1.0) y Copernicus GLO-30.
* **Endurecimiento numérico en `SkiNav` y `SkiTracker`:** Protección frente a valores `NaN` en el cálculo Haversine y caché de ubicaciones seleccionables en `SkiNav`, junto con saneado de lecturas no finitas en el clasificador de actividad de `SkiTracker`.

---

## Novedades de la versión 4.1.1

SkiApp 4.1.1 consolida el rendimiento y la robustez de los motores de navegación topológica y telemetría alpina, integrando optimizaciones de búsqueda en grafos, clasificación telemétrica sin reservas en memoria y saneamiento defensivo tolerante a fallos.

### Enlaces de descarga oficial

* **Paquete Android:** [SkiApp-v4.1.1.apk](https://github.com/RHerAle/SkiApp-Releases/releases/download/v4.1.1/SkiApp-v4.1.1.apk) (5,47 MB, SHA-256: `6cb0f175d24bb5a6439df40fb4cf4b04627401e9aa4871645dd1f285432a79ec`)
* **Paquete iOS:** [SkiApp-iOS-v4.1.1.ipa](https://github.com/RHerAle/SkiApp-Releases/releases/download/v4.1.1/SkiApp-iOS-v4.1.1.ipa) (3,21 MB, SHA-256: `ab229a90f7ce98b4d6518514a76bdc252b521a3b0eff17b48573ed498f29f675`)

### Nuevas características y mejoras de la versión 4.1.1

* **Optimización algorítmica de búsqueda A\* (SkiNav):** Reducción de latencia y sobrecarga de CPU en el cálculo de rutas mediante precalculo trigonométrico invariant (`endLatRad`, `endLngRad`, `cosEndLat`) antes de la expansión de vecinos, ordenación natural en `PriorityQueue` sin lambdas intermedias y supresión de reservas de objetos `Pair` para aristas no asociadas a servicios de autobús.
* **Validación estricta de coordenadas y horarios (SkiNav):** Protección frente a desbordamientos numéricos en el procesado de horas y minutos, junto con descarte rápido (*fast-fail*) ante peticiones de ruta con identificadores de nodo inexistentes.
* **Clasificación telemétrica sin reservas en memoria (SkiTracker):** Supresión de la asignación continua de objetos `Iterator` y rangos flotantes en el clasificador de actividad (`ActivityRecognizer`), empleando iteración indexada directa y comparaciones escalares primitivas sobre la ventana deslizante de posiciones GNSS.
* **Cálculo de gasto metabólico optimizado y saneado (SkiTracker):** Supresión de divisiones repetidas en el modelo MET mediante el factor precalculado `0,0175f` y saneamiento defensivo de valores nulos o espurios sin lanzar excepciones en tiempo de ejecución, asegurando la estabilidad del servicio de grabación en segundo plano.
* **Flujo automatizado de ingestión y paridad de motores:** Integración continua mediante script y flujo en GitHub Actions para sincronizar de forma desatendida las actualizaciones de los repositorios de código abierto de los motores manteniendo paridad estricta byte a byte (`cmp -s`).

---

## Novedades de la versión 4.1.0

SkiApp 4.1.0 amplía las capacidades de la plataforma con la incorporación de la nueva pestaña de estaciones con pronóstico meteorológico integrado, detección automática de estación mediante geolocalización, control de pausa y reanudación de sesiones, autorecuperación frente a cierres del sistema y supresión de deriva GPS en reposo.

### Enlaces de descarga oficial

* **Paquete Android:** [SkiApp-v4.1.0.apk](https://github.com/RHerAle/SkiApp-Releases/releases/download/v4.1.0/SkiApp-v4.1.0.apk) (5,47 MB, SHA-256: `e6adba61f9fb27357e4e7c4b65db4af7e2713c75e02f2ae638b6fed84e398e04`)
* **Paquete iOS:** [SkiApp-iOS-v4.1.0.ipa](https://github.com/RHerAle/SkiApp-Releases/releases/download/v4.1.0/SkiApp-iOS-v4.1.0.ipa) (3,06 MB, SHA-256: `f65e40b89d5a932d7f58cf4efe49b6992a8674643bc89ae92f009c7cb8a7a830`)

### Nuevas características de la versión 4.1.0

* **Pestaña Estaciones (5.ª pestaña en la barra inferior):** Catálogo interactivo de las 82 estaciones con pronóstico meteorológico en tiempo real (temperatura, velocidad del viento, rachas y espesor de nieve) obtenido de Open-Meteo, enlace de licencia conforme a sus términos y resumen de remontes abiertos previstos según condiciones meteorológicas y horarios habituales, sin requerir la carga en memoria del grafo completo. Permite ordenar por proximidad al esquiador o por orden alfabético.
* **Detección automática de estación:** Detección de la estación en la que se encuentra el usuario mediante polígonos delimitadores y proximidad a remontes o pistas, cargando de forma automática el dominio esquiable sin necesidad de seleccionarlo a mano.
* **Pausa y reanudación de sesión:** Dos botones táctiles ergonómicos de 72 dp en la pantalla de grabación (Pausar/Reanudar en glaciar y Terminar con contorno suave). La pausa divide la sesión en tramos independientes en la traza y en los ficheros GPX exportados, evitando enlazar paradas con rectas ficticias.
* **Supresión de ruido y deriva GPS en parado (`Acumulador`):** Filtrado que descarta fluctuaciones de señal en reposo para no falsear la distancia ni el desnivel descendido mientras se permanece detenido en pistas o colas.
* **Persistencia y autorecuperación ante cierres del sistema:** Registro periódico en disco que permite restaurar de forma inmediata una sesión en curso en caso de que Android o iOS cierren la app por falta de memoria.
* **Guía técnica de batería y permisos de segundo plano:** Pantalla explicativa con indicaciones específicas para configurar el ahorro de energía en distintos fabricantes y garantizar una grabación continua.
* **Actualización del entorno de compilación:** Migración a Kotlin 2.3.21, Android Gradle Plugin 8.13.2, Gradle 8.14.6, Room 2.8.5 y compilación nativa contra API 36 (Android 16), manteniendo compatibilidad desde Android 8.0 (API 26).

---

### Versión 4.0.0 (Rediseño técnico alpino)

SkiApp 4.0.0 estrenó el sistema de diseño glaciar, tipografía de alta legibilidad, modo de alto contraste para sol y nieve, soporte para actividades en directo en Android e iOS, y exportación de rutas en formato GPX.

#### Pilares del sistema de diseño glaciar

* **Color de marca glaciar (`#0B5F63`):** Tono cromático primario que evoca el hielo alpino. Sobre fondo glaciar, el texto blanco `#FFFFFF` alcanza un ratio de contraste de 7,42:1. En tema oscuro adopta el valor `#7FD0D4`. Este color se distingue con nitidez de las pistas verdes, azules, rojas y negras en todas las variantes de daltonismo.
* **Superficies técnicas y jerarquía visual:** Fondos en superficie `#F4F7FA` (modo claro) y `#0F1720` (modo oscuro), tarjetas de lectura en `#FFFFFF` / `#0A1118`, textos principales en tinta `#15212E` / `#EEF2F6`, y contornos de control en `#6B7788` con separación nítida sin sombras artificiales.
* **Tipografía Atkinson Hyperlegible Next:** Incorporación de esta familia tipográfica creada por el Braille Institute para garantizar una lectura sin confusiones de caracteres bajo frío y vibración. Emplea cifras tabulares (`tnum`) para que velocímetros, altímetros y cronómetros se actualicen a 1 Hz sin oscilaciones de ancho en pantalla.
* **Modo exterior para sol y nieve:** Capa de visualización de máximo contraste diseñada para combatir los reflejos intensos de la nieve bajo sol directo. Aplica fondo blanco puro, textos y contornos en negro `#000000`, pistas con tonos reforzados (`#006B2E`, `#0044A8`, `#B0001B`), ruta en `#064448`, cifras en peso 800 y trazos de mapa con un 50 % extra de grosor. Se activa mediante el botón del sol en el mapa, en la pantalla de grabación o desde Ajustes.
* **Notificaciones en directo en Android 16:** Integración con el estándar `POST_PROMOTED_NOTIFICATIONS`. Mantiene una tarjeta viva en el panel de notificaciones y en la pantalla de bloqueo, junto con un chip en la barra de estado con la insignia de la marca y el cronómetro de sesión. Muestra el estado actual (esquiando, remonte, pausa), cota descendida, distancia y velocidad máxima.
* **Isla dinámica en iOS 16.2+:** Mediante la extensión nativa `SkiAppActividad`, proyecta la sesión en la isla dinámica de iPhone y en la pantalla de bloqueo con tipografía Atkinson y métricas en vivo.
* **Grabador GPS y exportación GPX:** Registro de posición a 1 Hz con filtrado topográfico, discriminación de ascensos y descensos, estimación de gasto metabólico MET según peso y altura, y exportación a ficheros GPX estándar para Strava o Garmin Connect.
* **Pantallas de Ajustes y Acerca de:** Nuevo panel de configuración para seleccionar unidades, alternar temas y activar sensores, junto con la sección Acerca de que detalla la versión, arquitectura y licencias de código abierto.
* **Optimización R8 en Android:** Binario reducido a un único archivo DEX con 5,64 MB de descarga, eliminando código superfluo y agilizando la apertura en frío en procesadores móviles.

---

## Galería visual de capturas de pantalla (v4.0.0)

| 01. Mapa y navegador inteligente | 02. Estado en vivo y Ski Bus |
| :---: | :---: |
| <img src="screenshots/01-mapa-navegador-baqueira.png" width="380" alt="Mapa y navegador Baqueira Beret"/> | <img src="screenshots/02-estado-en-vivo-y-skibus.png" width="380" alt="Estado en vivo y Ski Bus"/> |
| *Rutas A* por dificultad, pistas en color oficial, remontes mecánicos, telemetría meteorológica y guiado paso a paso.* | *Hoja técnica de estado de remontes, horarios de Ski Bus, cuenta atrás y gestión de cierres.* |

| 03. Grabador GPS y telemetría | 04. Catálogo de 82 estaciones | 05. Perfil y actualizador OTA |
| :---: | :---: | :---: |
| <img src="screenshots/03-grabador-gps-telemetria.png" width="320" alt="Grabador GPS y telemetría"/> | <img src="screenshots/04-catalogo-82-estaciones.png" width="320" alt="Catálogo 82 estaciones"/> | <img src="screenshots/05-perfil-y-actualizador-ota.png" width="320" alt="Perfil y actualizador OTA"/> |
| *Velocímetro digital con cifras tabulares, cota barométrica, detección de descensos y exportación GPX.* | *Buscador técnico y catálogo de 82 estaciones de España (31), Italia (48) y Francia (2).* | *Configuración corporal de gasto calórico y comprobador de versiones desde GitHub Releases.* |

### Hojas de contacto del sistema de diseño glaciar

| Hoja de contacto | Descripción técnica |
| :--- | :--- |
| <img src="screenshots/despues-1-pantallas.png" width="700" alt="Pantallas v4.0.0"/> | **Pantallas principales:** Mapa topográfico, planificador de ruta, navegación guiada, estado en vivo, grabación de sesión, historial, detalle de descenso, perfil, ajustes y acerca de. |
| <img src="screenshots/despues-2-dialogos.png" width="700" alt="Diálogos v4.0.0"/> | **Diálogos técnicos:** Selección de estación, selector de dificultad de ruta, gestión de cierres manuales de pistas y remontes, y diálogo modal de actualización OTA. |
| <img src="screenshots/despues-3-360dp-letra-130.png" width="700" alt="Accesibilidad 360dp v4.0.0"/> | **Accesibilidad y pantallas compactas:** Comprobación rigurosa en pantallas de 360 dp de ancho con escala tipográfica al 130 %, asegurando dianas táctiles aptas para guantes. |
| <img src="screenshots/despues-4-oscuro.png" width="700" alt="Tema oscuro v4.0.0"/> | **Tema oscuro técnico:** Fondo en `#0F1720` para ahorro de energía en paneles OLED bajo temperaturas gélidas, preservando el contraste cromático de seguridad en pistas. |
| <img src="screenshots/despues-5-exterior.png" width="700" alt="Modo exterior v4.0.0"/> | **Modo exterior para sol y nieve:** Fondo blanco `#FFFFFF`, trazos en negro `#000000`, ruta en `#064448` y contornos reforzados para anular el deslumbramiento en cumbres nevadas. |

---

## Explicación detallada de pantallas y funcionalidades

### 1. Mapa topográfico y navegador A* de pistas (`01-mapa-navegador-baqueira.png`)
* **Grafos topológicos reales:** Representación de cada pista clasificada por su color normativo: verde (principiante), azul (fácil), roja (intermedia) y negra (experta). Los remontes mecánicos aparecen con su trazado exacto.
* **Planificador de rutas:** Permite escoger una estación de origen (ejemplo: Baqueira 1500) y un destino (ejemplo: Beret Base).
* **Filtro de dificultad máxima:** Restringe el cálculo para omitir pistas rojas o negras si se esquía con personas en fase de iniciación.
* **Alternativas de ruta:**
  * **Ruta rápida:** Reduce la duración total entre remontes y descensos.
  * **Ruta panorámica:** Favorece pistas anchas y de pendiente suave.
  * **Ruta sin bus:** Prioriza el esquí continuo en pista y prescinde de enlaces en autobús.
* **Itinerario paso a paso:** Detalle de cada remonte, pista a descender con distancia en kilómetros y estimación de tiempo de recorrido.

### 2. Telemetría en vivo, horarios de Ski Bus y cierres (`02-estado-en-vivo-y-skibus.png`)
* **Meteorología alpina en tiempo real:** Conexión con Open-Meteo para consultar temperatura por cotas, velocidad y rachas de viento, espesor de manto nivoso y visibilidad.
* **Detección de cierres por viento:** Advertencia automática cuando las rachas superiores a 50 km/h comprometen el funcionamiento de telesillas y telecabinas.
* **Líneas de Ski Bus y horarios programados:** Muestra las líneas lanzadera internas (ejemplo: Gua-Gua Baqueira a Beret o Ski Bus Bonaigua), frecuencia de paso y tiempo restante hasta la siguiente salida.
* **Gestión de cierres:** Al pulsar sobre una pista o remonte cerrado por razones técnicas, el navegador calcula una ruta alternativa en el acto.

### 3. Grabador GPS GNSS, barómetro y gasto calórico (`03-grabador-gps-telemetria.png`)
* **Frecuencia de registro GNSS a 1 Hz:** Alta fidelidad en virajes y curvas con filtrado de rebotes en vaguadas y zonas boscosas.
* **Reconocimiento de actividad:** Detecta si el usuario baja esquiando, sube en remonte mecánico, viaja en autobús o permanece en reposo.
* **Velocímetro digital:** Indicador de velocidad instantánea y registro de velocidad punta alcanzada.
* **Altímetro barométrico:** Utiliza el sensor de presión del dispositivo para registrar la cota exacta y el desnivel vertical negativo acumulado.
* **Cálculo calórico metabólico:** Aplica el estándar MET adaptado a la pendiente, masa corporal y altura del deportista.
* **Exportación en formato GPX:** Almacena la sesión en un archivo GPX para su análisis en Strava, Garmin Connect o Google Earth.

### 4. Catálogo integrado de 83 grafos (`04-catalogo-82-estaciones.png`)
* Cobertura de 83 grafos (82 estaciones reales y 1 red de demostración):
  * **31 estaciones en España:** Pirineo Aragonés y Catalán, Cordillera Cantábrica, Sistema Central, Sistema Ibérico y Sierra Nevada.
  * **48 estaciones en Italia:** Cobertura de Dolomiti Superski, Valle de Aosta, Lombardía, Piamonte, Trentino, Alto Adigio, Friuli y Apeninos.
  * **2 dominios en Francia:** Les 3 Vallées (638 km de pistas) y Alpe d'Huez (182 km).
  * **1 estación en China:** Beidahu (Jilin, 59,6 km de pistas y 16 remontes).
  * **1 red de demostración:** Alpine Valley Resort.
* **Precarga íntegra sin conexión:** Toda la información topológica viaja en el paquete de instalación, sin requerir descargas adicionales en destino.

### 5. Perfil, Ajustes, Acerca de y actualizador OTA (`05-perfil-y-actualizador-ota.png`)
* **Perfil biométrico:** Configuración de peso, altura, edad y destreza técnica para ajustar el cálculo calórico.
* **Pantalla de Ajustes:** Configuración del tema (claro, oscuro, exterior), preferencias de navegación y parámetros de sensores.
* **Pantalla Acerca de:** Datos de versión, arquitectura técnica, enlaces a repositorios y catálogo de licencias de software y datos.
* **Canal de actualizaciones OTA vía GitHub Releases:**
  * Consulta periódica al canal público oficial (`RHerAle/SkiApp-Releases/releases/latest`).
  * Comparación semántica de versiones entre el paquete local y la versión publicada.
  * Diálogo informativo con notas de versión, barra de descarga y ejecución del instalador del sistema mediante `FileProvider`.

---

## Catálogo completo de 83 grafos (82 estaciones y red de demostración)

<details>
<summary><b>Ver las 31 estaciones de esquí de España (Desplegar)</b></summary>

| Estación de esquí | Macizo o región | Dominio esquiable | Remontes | Cotas (mín - máx) | Desnivel |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **Baqueira Beret** | Pirineo Catalán (Val d'Aran) | 152,3 km | 33 | 1.500 m - 2.610 m | 1.110 m |
| **Sierra Nevada** | Sistema Penibético (Granada) | 104,4 km | 20 | 2.100 m - 3.300 m | 1.200 m |
| **Formigal-Panticosa** | Pirineo Aragonés (Valle de Tena) | 128,2 km | 23 | 1.500 m - 2.250 m | 750 m |
| **Cerler** | Pirineo Aragonés (Valle de Benasque) | 126,5 km | 19 | 1.500 m - 2.630 m | 1.130 m |
| **Candanchú** | Pirineo Aragonés (Valle del Aragón) | 44,9 km | 37 | 1.530 m - 2.400 m | 870 m |
| **Astún** | Pirineo Aragonés (Valle del Aragón) | 30,9 km | 17 | 1.700 m - 2.300 m | 600 m |
| **La Molina** | Pirineo Catalán (La Cerdanya) | 91,4 km | 33 | 1.700 m - 2.445 m | 745 m |
| **Masella** | Pirineo Catalán (La Cerdanya) | 68,4 km | 23 | 1.600 m - 2.535 m | 935 m |
| **Boí Taüll** | Pirineo Catalán (Alta Ribagorça) | 33,9 km | 9 | 2.035 m - 2.751 m | 716 m |
| **Port Ainé** | Pirineo Catalán (Pallars Sobirà) | 20,5 km | 8 | 1.650 m - 2.440 m | 790 m |
| **Espot Esquí** | Pirineo Catalán (Pallars Sobirà) | 19,4 km | 6 | 1.500 m - 2.500 m | 1.000 m |
| **Port del Comte** | Prepirineo Catalán (Solsonès) | 30,5 km | 19 | 1.700 m - 2.400 m | 700 m |
| **Vallter 2000** | Pirineo Catalán (Ripollès) | 13,1 km | 10 | 1.910 m - 2.535 m | 625 m |
| **Vall de Núria** | Pirineo Catalán (Ripollès) | 5,9 km | 7 | 1.964 m - 2.252 m | 288 m |
| **Tavascan** | Pirineo Catalán (Pallars Sobirà) | 3,8 km | 3 | 1.750 m - 2.250 m | 500 m |
| **Alto Campoo** | Cordillera Cantábrica (Cantabria) | 19,7 km | 11 | 1.650 m - 2.125 m | 475 m |
| **San Isidro** | Cordillera Cantábrica (León) | 23,5 km | 14 | 1.500 m - 2.100 m | 600 m |
| **Fuentes de Invierno**| Cordillera Cantábrica (Asturias) | 10,2 km | 5 | 1.487 m - 1.950 m | 463 m |
| **Valgrande-Pajares** | Cordillera Cantábrica (Asturias) | 15,3 km | 6 | 1.450 m - 1.890 m | 440 m |
| **Valle Laciana - Leitariegos** | Cordillera Cantábrica (León) | 6,1 km | 6 | 1.513 m - 1.800 m | 287 m |
| **Cabeza de Manzaneda**| Macizo Galaico (Ourense) | 12,2 km | 6 | 1.500 m - 1.778 m | 278 m |
| **Valdesquí** | Sistema Central (Madrid y Segovia) | 36,0 km | 15 | 1.860 m - 2.280 m | 420 m |
| **Puerto de Navacerrada**| Sistema Central (Madrid y Segovia) | 2,9 km | 6 | 1.700 m - 2.177 m | 477 m |
| **La Pinilla** | Sistema Central (Segovia) | 11,2 km | 13 | 1.500 m - 2.050 m | 550 m |
| **Sierra de Béjar - La Covatilla** | Sistema Central (Salamanca) | 14,2 km | 4 | 1.990 m - 2.368 m | 378 m |
| **Valdezcaray** | Sistema Ibérico (La Rioja) | 15,7 km | 9 | 1.530 m - 2.125 m | 595 m |
| **Aramón Javalambre** | Sistema Ibérico (Teruel) | 8,7 km | 9 | 1.650 m - 2.000 m | 350 m |
| **Aramón Valdelinares** | Sistema Ibérico (Teruel) | 9,2 km | 12 | 1.700 m - 2.024 m | 324 m |
| **Punto de Nieve Santa Inés** | Sistema Ibérico (Soria) | 1,0 km | 2 | 1.753 m - 1.832 m | 79 m |
| **Panticosa (Sector Independiente)** | Pirineo Aragonés | 18,3 km | 15 | 1.145 m - 2.220 m | 1.075 m |
| **Lunada** | Cordillera Cantábrica (Burgos) | 6,1 km | 5 | 1.280 m - 1.445 m | 165 m |

</details>

<details>
<summary><b>Ver las 48 estaciones de esquí de Italia (Desplegar)</b></summary>

| Estación de esquí | Región o dominio | Dominio esquiable | Remontes | Cotas (mín - máx) | Desnivel |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **Val Gardena - Alpe di Siusi** | Dolomiti Superski (Südtirol) | 239,6 km | 83 | 1.236 m - 2.518 m | 1.282 m |
| **Breuil-Cervinia Valtournenche** | Valle de Aosta (Matterhorn) | 196,5 km | 35 | 1.524 m - 3.883 m | 2.359 m |
| **Alta Badia** | Dolomiti Superski (Südtirol) | 146,6 km | 54 | 1.324 m - 2.778 m | 1.454 m |
| **La Thuile (Espace San Bernardo)** | Valle de Aosta | 147,2 km | 18 | 1.440 m - 2.800 m | 1.360 m |
| **Via Lattea (Sestriere - Sauze d'Oulx)** | Piamonte | 479,9 km | 80 | 1.350 m - 2.823 m | 1.473 m |
| **3 Zinnen Dolomites (Sexten)** | Dolomiti Superski | 129,9 km | 23 | 1.130 m - 2.200 m | 1.070 m |
| **Livigno** | Lombardía | 125,0 km | 31 | 1.816 m - 2.798 m | 982 m |
| **Courmayeur Mont Blanc** | Valle de Aosta | 91,1 km | 22 | 1.210 m - 2.755 m | 1.545 m |
| **Cortina d'Ampezzo** | Dolomiti Superski (Véneto) | 90,0 km | 28 | 1.224 m - 2.930 m | 1.706 m |
| **Val di Fassa (Belvedere - Col Rodella)** | Dolomiti Superski (Trentino) | 89,2 km | 27 | 1.320 m - 2.485 m | 1.165 m |
| **Campiglio Dolomiti di Brenta** | Trentino | 88,5 km | 39 | 850 m - 2.504 m | 1.654 m |
| **Kronplatz - Plan de Corones** | Dolomiti Superski (Südtirol) | 88,2 km | 25 | 935 m - 2.275 m | 1.340 m |
| **Ski Center Latemar (Obereggen)** | Dolomiti Superski | 85,5 km | 20 | 1.540 m - 2.388 m | 848 m |
| **Bormio** | Lombardía | 72,2 km | 14 | 1.225 m - 3.012 m | 1.787 m |
| **Mondolè Ski (Prato Nevoso)** | Piamonte | 72,2 km | 24 | 1.300 m - 2.085 m | 785 m |
| **Alpe Lusia - San Pellegrino** | Dolomiti Superski | 68,4 km | 16 | 1.370 m - 2.513 m | 1.143 m |
| **Monterosa Ski** | Valle de Aosta y Piamonte | 66,5 km | 26 | 1.212 m - 3.275 m | 2.063 m |
| **Alto Sangro - Roccaraso** | Abruzos (Apeninos) | 63,8 km | 28 | 1.390 m - 2.141 m | 751 m |
| **Ski Civetta (Alleghe - Zoldo)** | Dolomiti Superski (Véneto) | 57,9 km | 26 | 1.000 m - 2.100 m | 1.100 m |
| **Arabba - Marmolada** | Dolomiti Superski (Véneto) | 57,0 km | 21 | 1.446 m - 3.269 m | 1.823 m |
| **Pontedilegno-Tonale** | Lombardía y Trentino | 55,1 km | 31 | 1.121 m - 3.016 m | 1.895 m |
| **Pila** | Valle de Aosta | 55,0 km | 16 | 1.540 m - 2.750 m | 1.210 m |
| **Bardonecchia** | Piamonte | 52,8 km | 19 | 1.312 m - 2.800 m | 1.488 m |
| **San Martino di Castrozza** | Dolomiti Superski (Trentino) | 51,0 km | 19 | 1.404 m - 2.357 m | 953 m |
| **Chiesa in Valmalenco** | Lombardía | 49,8 km | 9 | 1.000 m - 2.336 m | 1.336 m |
| **Abetone - Val di Luce** | Toscana (Apeninos) | 49,7 km | 18 | 1.240 m - 1.892 m | 652 m |
| **Monte Cimone** | Emilia-Romaña (Apeninos) | 49,0 km | 21 | 900 m - 2.165 m | 1.265 m |
| **Alpe Cimbra (Folgaria)** | Trentino | 46,9 km | 31 | 1.166 m - 1.850 m | 684 m |
| **Foppolo - Carona (Brembo Ski)** | Lombardía | 46,0 km | 12 | 1.500 m - 2.163 m | 663 m |
| **Folgarida - Marilleva** | Trentino | 42,9 km | 26 | 1.300 m - 2.180 m | 880 m |
| **Limone Piemonte (Riserva Bianca)** | Piamonte | 40,5 km | 17 | 1.050 m - 2.050 m | 1.000 m |
| **Solda all'Ortles (Sulden)** | Südtirol | 35,6 km | 11 | 1.900 m - 3.250 m | 1.350 m |
| **Santa Caterina Valfurva** | Lombardía | 34,9 km | 6 | 1.738 m - 2.880 m | 1.142 m |
| **Madesimo Valchiavenna** | Lombardía | 34,7 km | 12 | 1.550 m - 2.948 m | 1.398 m |
| **Paganella Ski (Andalo)** | Trentino | 33,1 km | 14 | 1.030 m - 2.125 m | 1.095 m |
| **Val Senales (Schnalstal)** | Südtirol | 32,3 km | 12 | 2.011 m - 3.212 m | 1.201 m |
| **Belpiano - Passo Resia** | Südtirol | 26,5 km | 14 | 1.460 m - 2.390 m | 930 m |
| **Plose (Bressanone)** | Südtirol | 25,0 km | 7 | 1.067 m - 2.505 m | 1.438 m |
| **Speikboden y Klausberg** | Südtirol (Valle Aurina) | 24,9 km | 9 | 950 m - 2.510 m | 1.560 m |
| **Carezza Dolomites** | Dolomiti Superski | 24,2 km | 13 | 1.182 m - 2.337 m | 1.155 m |
| **Tarvisio - Monte Lussari** | Friuli-Venecia Julia | 24,0 km | 17 | 754 m - 1.760 m | 1.006 m |
| **Racines-Giovo (Ratschings)** | Südtirol | 23,7 km | 11 | 1.300 m - 2.150 m | 850 m |
| **Monte Zoncolan** | Friuli-Venecia Julia | 23,7 km | 17 | 950 m - 1.970 m | 1.020 m |
| **San Domenico di Varzo** | Piamonte | 19,9 km | 7 | 1.420 m - 2.550 m | 1.130 m |
| **Gitschberg Jochtal** | Südtirol | 17,2 km | 10 | 1.307 m - 2.510 m | 1.203 m |
| **Piani di Bobbio - Valtorta** | Lombardía | 17,0 km | 12 | 1.340 m - 1.950 m | 610 m |
| **Ovindoli y Campo Felice** | Abruzos (Apeninos) | 15,4 km | 12 | 1.400 m - 2.220 m | 820 m |
| **Aprica** | Lombardía | 13,7 km | 7 | 1.180 m - 2.300 m | 1.120 m |

</details>

<details>
<summary><b>Ver los grandes dominios de Francia (Desplegar)</b></summary>

| Estación o dominio | Departamento o macizo | Dominio esquiable | Remontes | Cotas (mín - máx) | Desnivel |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **Les 3 Vallées** (Val Thorens, Méribel, Courchevel, Les Menuires) | Saboya (Alpes Franceses) | 638,2 km | 102 | 1.300 m - 3.230 m | 1.930 m |
| **Alpe d'Huez** (Grand Domaine Ski) | Isère (Grandes Rousses) | 182,3 km | 61 | 1.100 m - 3.330 m | 2.230 m |

</details>

<details>
<summary><b>Ver la estación de China y la red de demostración (Desplegar)</b></summary>

| Estación o grafo | Región o tipo | Dominio esquiable | Remontes | Cotas (mín - máx) | Desnivel |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **Beidahu** | Jilin (China) | 59,6 km | 16 | 506 m - 1.398 m | 892 m |
| **Alpine Valley Resort** | Red de demostración | Entorno de prueba | Red demo | Uso de prueba | Uso de prueba |

</details>

---

## Guía de instalación y actualización OTA

### Instalación en Android

1. **Descarga el archivo APK:** Abre el enlace de la [versión v4.6.0](https://github.com/RHerAle/SkiApp-Releases/releases/download/v4.6.0/SkiApp-v4.6.0.apk).
2. **Autoriza orígenes externos:** Si Android solicita confirmación de seguridad para paquetes descargados fuera de la tienda oficial, concede permiso al navegador o administrador de archivos.
3. **Completa la instalación:** Pulsa sobre el archivo para iniciar la aplicación y comenzar la navegación.

### Instalación en iPhone / iOS (`SkiApp-iOS-v4.6.0.ipa`)

El paquete para iOS es compatible con iOS 16.0 o versiones posteriores en iPhone. Puedes cargar el archivo `.ipa` mediante soluciones reconocidas:

1. **AltStore o SideStore:**
   - Descarga el archivo `SkiApp-iOS-v4.6.0.ipa` desde [GitHub Releases](https://github.com/RHerAle/SkiApp-Releases/releases/download/v4.6.0/SkiApp-iOS-v4.6.0.ipa).
   - En la aplicación AltStore o SideStore, pulsa el botón `+` en la pestaña de aplicaciones y selecciona el fichero `.ipa`.
2. **TrollStore:**
   - En terminales compatibles con TrollStore, descarga el archivo e instálalo para un uso continuado sin caducidad de firma de 7 días.
3. **Modo desarrollador en iOS 16+:**
   - Accede a **Ajustes > Privacidad y seguridad > Modo de desarrollador** y actívalo en el terminal.
   - En **Ajustes > General > Gestión de VPN y dispositivos**, valida el perfil asociado a tu cuenta.

### Funcionamiento de la actualización OTA

* En la esquina superior del planificador y en la pantalla de **Perfil**, dispones del control técnico de comprobación.
* Al pulsar el botón, la aplicación contacta con el servicio de versiones de GitHub:
  ```text
  GET https://api.github.com/repos/RHerAle/SkiApp-Releases/releases/latest
  ```
* Analiza los componentes numéricos de la etiqueta de release frente a la versión en ejecución.
* Si existe una entrega posterior, presenta un diálogo con los cambios destacados, descarga el paquete APK mostrando la progresión y activa el instalador del sistema a través de `FileProvider`.

---

## Licencias y atribución de código abierto

* **Código fuente de la aplicación:** [RHerAle/ski-app](https://github.com/RHerAle/ski-app)
* **Motor de navegación topológica:** [RHerAle/SkiNav](https://github.com/RHerAle/SkiNav)
* **Motor de telemetría y registro GPS:** [RHerAle/SkiTracker](https://github.com/RHerAle/SkiTracker)
* **Datos cartográficos y de estaciones:** OpenStreetMap bajo Open Database License ([ODbL 1.0](https://opendatacommons.org/licenses/odbl/)).
* **Modelo digital de elevaciones:** Copernicus GLO-30 (*produced using Copernicus WorldDEM-30 © DLR e.V. 2010-2014 and © Airbus Defence and Space GmbH 2014-2018 provided under COPERNICUS by the European Union and ESA; all rights reserved*).
