# Plan de Implementación Scrum — App Móvil **Cuidame**

**Proyecto:** Cuidame — Aplicación móvil para la seguridad y bienestar de los estudiantes  
**Institución:** Alberto Enrique · **Carrera:** Desarrollo de software  
**Responsable de la propuesta:** Daniela Marquines  
**Público objetivo:** Estudiantes de 12 a 18 años (educación básica superior y bachillerato), padres de familia y docentes  
**Metodología:** Ágil Scrum (4 Sprints · 8 semanas)  
**Base tecnológica:** Guía de aprendizaje autónomo con React Native y Expo (`React Native 0.88`, `Expo SDK 58`, `Expo Router`, `TypeScript`)

---

## 1. Visión del Producto y Alineación con la Guía

**Cuidame** busca resolver la inseguridad de los estudiantes al salir del colegio o desplazarse solos, así como la falta de canales rápidos ante situaciones de emergencia, bullying, ansiedad o estrés escolar. La experiencia debe permitir **pedir ayuda en menos de 3 segundos**, compartir ubicación con personas de confianza, registrar el estado emocional diario y fomentar hábitos de autocuidado.

Siguiendo la **Guía de investigación y aprendizaje autónomo**, toda la aplicación se desarrollará con un **único código fuente multiplataforma** (Android e iOS) usando **React Native 0.88 + Expo SDK 58 + Expo Router + TypeScript**, con la **Nueva Arquitectura** activada y organizada en **3 capas** (Pantallas -> Datos y Lógica -> Módulos nativos de Expo).

---

## 2. Adaptación Tecnológica (Propuesta Original vs. Stack de la Guía)

La propuesta inicial contemplaba Flutter y Firebase. Para cumplir con las tecnologías estándar de la guía, cada necesidad funcional se mapea al ecosistema Expo/React Native de la siguiente manera:

| Necesidad en la propuesta de Daniela | Tecnología original | Tecnología de la Guía (Stack adoptado) | Implementación técnica en Cuidame |
| :--- | :--- | :--- | :--- |
| App multiplataforma Android / iOS | Dart + Flutter | **React Native 0.88 + Expo SDK 58 + TypeScript** | Proyecto único creado con `create-expo-app`, probado en **Expo Go**. |
| Navegación entre pantallas | Navigator de Flutter | **Expo Router** (navegación basada en archivos) | Grupo `(tabs)/` para las vistas principales y rutas modales/secundarias. |
| Base de datos (perfil, emociones, contactos, reportes) | Firebase Firestore | **`@react-native-async-storage/async-storage`** | Persistencia local en JSON mediante módulo `lib/storage.ts`. |
| Registro / Perfil de estudiante | Firebase Auth | **Perfil local en AsyncStorage** (+ foto opcional) | Registro local rápido (nombre, curso, foto con `expo-camera` / `expo-image-picker`) para no retrasar emergencias. |
| Mapas, Zona Segura y ubicación en tiempo real | Google Maps API + GPS | **`expo-location` + `react-native-maps`** | Permiso en primer plano, coordenadas GPS actuales, `MapView`, `Marker` y cálculo Haversine (`distanciaKm`). |
| Botón SOS (< 3 s) y compartir ubicación | Firebase Cloud Messaging + alertas | **`expo-haptics` + `expo-location` + `Linking` / `Share`** | Vibración de confirmación, captura inmediata de coordenadas y apertura directa de SMS / WhatsApp / llamada hacia el contacto de confianza con enlace de mapa. |
| Alarma y recordatorios de autocuidado | Notificaciones | **`expo-notifications`** (recordatorios locales) | Alertas locales programadas para hora de salida, tareas, tomar agua y descansar. |
| Iconografía y diseño | Figma + Canva | **Figma + Canva + `@expo/vector-icons/Ionicons`** | Prototipo en Figma, recursos gráficos en Canva y barra de pestañas con `Ionicons`. |
| Compilación y distribución | Compilación nativa | **EAS Build (`eas-cli`) y EAS Update** | Generación de APK en la nube con perfil `preview` (`eas.json`) y actualizaciones OTA. |

> **Nota sobre alcance sin servidor (MVP):** Al usar `AsyncStorage` (como indica la guía), todos los datos viven en el teléfono del estudiante y las alertas SOS/ubicación segura se envían usando los canales nativos del dispositivo (SMS/WhatsApp/llamada vía `Linking`). Si en una fase posterior se requiere sincronización en la nube o notificaciones push remotas entre teléfonos, se podrá conectar un backend o Firebase usando una *development build* de Expo.

---

## 3. Arquitectura en 3 Capas y Estructura del Proyecto

El proyecto ya se encuentra inicializado en `Cuidame/` con **Expo SDK 58 (`~58.1.3`)**, **React Native `0.88.2`**, **Expo Router `~58.1.0`** y **TypeScript `~6.0.3`**.

> **Nota sobre la plantilla actual:** La plantilla inicial de `Cuidame/` ubicó las rutas dentro de `src/app/` (con alias `@/* -> ./src/*` en `tsconfig.json`). Al iniciar el Sprint 1 se puede ejecutar `npm run reset-project` para limpiar los archivos de ejemplo y mantener de forma consistente la convención `app/` o `src/app/` en todo el código.

```text
Cuidame/
├── app/ (o src/app/)
│   ├── _layout.tsx                 # Navegación raíz (Stack)
│   ├── (tabs)/
│   │   ├── _layout.tsx             # Barra de pestañas (Inicio, Contactos, Diario, Consejos, Perfil/Mapa)
│   │   ├── index.tsx               # Inicio: saludo, "¿Cómo me siento hoy?" y Botón SOS grande (< 3 s)
│   │   ├── contactos.tsx           # Mis contactos de confianza + acceso rápido de ayuda
│   │   ├── diario.tsx              # Mi diario: calendario/historial de emociones
│   │   ├── consejos.tsx            # Consejos, frases de cuidado y recordatorios de autocuidado
│   │   ├── mapa.tsx                # Zona segura: mapa con lugares seguros y "Mi ubicación segura"
│   │   └── perfil.tsx              # Mi perfil: nombre, curso, foto y botón de Reportar Bullying
│   └── reporte-bullying.tsx        # Flujo anónimo de reporte de bullying (ruta modal/stack)
├── data/
│   ├── emociones.ts                # Catálogo de emociones (feliz, triste, enojado, ansioso, tranquilo)
│   ├── consejos.ts                 # Frases motivacionales y tips de autocuidado
│   └── zonasSeguras.ts             # Puntos seguros cerca del colegio/casa + función distanciaKm()
├── lib/
│   ├── storage.ts                  # CRUD JSON en AsyncStorage (perfil, contactos, diario, alertas, reportes, recordatorios)
│   ├── sos.ts                      # Lógica de emergencia (< 3 s): GPS + háptica + envío por Linking/Share
│   └── notifications.ts            # Programación de recordatorios locales con expo-notifications
├── investigacion.md                # Respuestas a los 4 bloques de investigación de la guía
├── README.md                       # Documentación e instrucciones de ejecución
├── eas.json                        # Perfil preview para compilación APK en la nube
└── app.json                        # Permisos de cámara, ubicación, notificaciones y API Key de Google Maps
```

### Lineamientos de Diseño UI/UX (Propuesta de Daniela)
- **Paleta cromática:** Tonos suaves **azul**, **morado** y **rosado** para bienestar y calma, reservando un color de alto contraste (rojo coral/intenso) exclusivamente para el **Botón SOS**.
- **Accesibilidad:** Tipografía grande y legible para estudiantes de 12 a 18 años, botones amplios con retroalimentación háptica (`expo-haptics`) y jerarquía visual que garantice activar el SOS en **menos de 3 segundos** desde la pantalla de Inicio.
- **Regla de capas:** Ningún archivo dentro de `app/` llama directamente a `AsyncStorage`, GPS o APIs nativas sin pasar por `data/` y `lib/`.

---

## 4. Marco de Trabajo Scrum

- **Product Owner:** Daniela Marquines (con validación del profesor tutor).
- **Scrum Master y Equipo de Desarrollo:** Daniela Marquines (1 desarrollador, según recursos de la propuesta).
- **Stakeholders / Usuarios de prueba:** Grupo de estudiantes (12–18 años), padres de familia y profesor tutor.
- **Duración total:** **8 semanas** divididas en **4 Sprints de 2 semanas** cada uno.

### Ceremonias por Sprint
1. **Sprint Planning (Inicio del Sprint, 1 h):** Selección de historias del Product Backlog, desglose en tareas técnicas y verificación de dependencias Expo.
2. **Seguimiento / Daily Check-in (10–15 min cada 2 días):** Registro de avance, bloqueos técnicos y actualización de la **bitácora de errores**.
3. **Sprint Review (Fin de Sprint, 30–45 min):** Demostración funcional en celular real con **Expo Go** ante el tutor y/o estudiantes de prueba.
4. **Sprint Retrospective (Fin de Sprint, 20 min):** Evaluación de qué funcionó bien, qué errores se resolvieron y qué mejorar en el siguiente Sprint.

### Definition of Done (DoD) Global
Una historia de usuario se considera **terminada** únicamente cuando:
- Cumple la arquitectura de 3 capas (`app/`, `data/`, `lib/`) sin errores de TypeScript (`npx tsc --noEmit`).
- Maneja correctamente los **permisos denegados** (cámara, ubicación, notificaciones) mostrando mensajes claros al usuario.
- Funciona sin errores en **Expo Go** en un celular Android físico.
- Los errores encontrados durante su desarrollo quedaron documentados con causa y solución en la bitácora.

---

## 5. Product Backlog Priorizado

| ID | Historia de Usuario | Prioridad | Story Points | Sprint |
| :--- | :--- | :---: | :---: | :---: |
| **HU-01** | Como estudiante, quiero una investigación base y un prototipo visual amigable para validar la estructura de la app antes de programar. | Alta | 3 | Sprint 1 |
| **HU-02** | Como estudiante, quiero navegar fácilmente entre las pestañas principales con iconos claros y colores suaves. | Alta | 3 | Sprint 1 |
| **HU-03** | Como estudiante, quiero presionar un **Botón SOS** grande desde el inicio para enviar mi alerta con ubicación en menos de 3 segundos. | Crítica | 8 | Sprint 2 |
| **HU-04** | Como estudiante, quiero registrar y gestionar mis **contactos de confianza** (mamá, papá, profesor, familiar). | Crítica | 5 | Sprint 2 |
| **HU-05** | Como estudiante, quiero configurar **mi perfil** (nombre, curso y foto) para personalizar la app. | Media | 3 | Sprint 2 |
| **HU-06** | Como estudiante, quiero responder **"¿Cómo me siento hoy?"** con caritas para registrar mi estado emocional diario rápidamente. | Alta | 5 | Sprint 3 |
| **HU-07** | Como estudiante, quiero ver **Mi diario** con el historial y calendario de mis emociones para entender cómo me he sentido. | Alta | 5 | Sprint 3 |
| **HU-08** | Como estudiante, quiero leer **consejos y frases de autocuidado** para sentir apoyo emocional y motivación. | Media | 3 | Sprint 3 |
| **HU-09** | Como estudiante, quiero activar **alarmas y recordatorios** (hora de salida, tareas, tomar agua, descansar). | Media | 5 | Sprint 3 |
| **HU-10** | Como estudiante, quiero ver un mapa de **Zona Segura** con lugares seguros cercanos y compartir **"Mi ubicación segura"** al salir del colegio. | Alta | 8 | Sprint 4 |
| **HU-11** | Como estudiante, quiero un botón para **reportar bullying de forma anónima** cuando lo sufra o lo presencie. | Alta | 5 | Sprint 4 |
| **HU-12** | Como desarrolladora, quiero probar la app con estudiantes, incorporar una mejora autónoma y compilar el **APK con EAS Build**. | Alta | 5 | Sprint 4 |

---

## 6. Plan Detallado por Sprints

### Sprint 1 (Semanas 1–2): Investigación, Prototipo, Entorno y Base de Navegación
**Objetivo del Sprint:** Completar la investigación guiada de la tecnología, diseñar el prototipo visual de Cuidame, configurar las dependencias compatibles con Expo SDK 58 y dejar operativa la navegación por pestañas en Expo Go.

- **Historias incluidas:** `HU-01`, `HU-02`
- **Tareas técnicas:**
  1. **Investigación guiada (`investigacion.md`):** Responder los 4 bloques de la guía (Fundamentos, Componentes/Estado, Funciones del dispositivo y Publicación) citando fuentes oficiales (`docs.expo.dev`, `reactnative.dev`).
  2. **Diseño UI/UX:** Diseñar en **Figma** las pantallas principales (Inicio con SOS, Contactos, Diario, Consejos, Mapa/Zona Segura, Perfil) con paleta azul, morado y rosado; exportar iconos/recursos con **Canva**.
  3. **Preparación del entorno y limpieza:** Verificar `node -v`, `npm -v`, Expo Go y cuenta en `expo.dev`. Ejecutar `npm run reset-project` (o estructurar `src/app/`) y probar el arranque con `npx expo start`.
  4. **Instalación de dependencias oficiales de la guía:**
     ```bash
     npx expo install expo-camera expo-location expo-haptics react-native-maps @react-native-async-storage/async-storage expo-notifications
     ```
  5. **Configuración de `app.json`:** Declarar los plugins y textos de permisos (`expo-router`, `expo-camera`, `expo-location`, `expo-notifications`) orientados a Cuidame.
  6. **Navegación base (Capa 1):** Crear `_layout.tsx` raíz (`Stack`) y `(tabs)/_layout.tsx` (`Tabs`) con `Ionicons` y colores institucionales suaves.
- **Entregable (Incremento):** `investigacion.md`, prototipo en Figma y cascarón navegable de Cuidame ejecutándose en Expo Go.

---

### Sprint 2 (Semanas 3–4): Contactos de Confianza, Perfil y Botón SOS (< 3 segundos)
**Objetivo del Sprint:** Garantizar la funcionalidad crítica de seguridad: que el estudiante tenga configurados sus contactos de confianza y su perfil, y pueda disparar una alerta SOS con su ubicación GPS en menos de 3 segundos.

- **Historias incluidas:** `HU-03`, `HU-04`, `HU-05`
- **Tareas técnicas:**
  1. **Capa de almacenamiento (`lib/storage.ts`):** Definir tipos (`PerfilEstudiante`, `ContactoConfianza`, `RegistroSOS`) y funciones `leer*` / `guardar*` / `eliminar*` usando `AsyncStorage` con manejo seguro de JSON vacío.
  2. **Pantalla `perfil.tsx` (Mi perfil):** Formulario simple para nombre, curso y captura/selección de foto usando `expo-camera` (con manejo de estado si se niega el permiso de cámara).
  3. **Pantalla `contactos.tsx` (Mis contactos):** CRUD de personas de confianza (nombre, parentesco/rol: mamá, papá, profesor, familiar, y número telefónico), marcando un contacto principal de emergencia.
  4. **Lógica SOS (`lib/sos.ts`):**
     - Activar feedback háptico inmediato con `Haptics.notificationAsync(...)`.
     - Solicitar/leer coordenadas actuales con `expo-location` (con timeout corto para no superar los 3 segundos y fallback a última ubicación conocida).
     - Construir mensaje de emergencia con enlace de ubicación (`https://maps.google.com/?q=lat,lng`) y abrir envío inmediato vía SMS/WhatsApp o llamada usando `Linking`.
     - Guardar marca de tiempo y estado en el historial local de alertas.
  5. **Pantalla `index.tsx` (Inicio):** Saludo personalizado con nombre del perfil, botón SOS de gran tamaño en zona central/inferior accesible con el pulgar y selector rápido de estado emocional.
- **Criterio de aceptación crítico:** Cronometrar desde que el estudiante abre la app hasta que se dispara la acción de ayuda; el flujo completo debe requerir **1 solo toque (< 3 segundos)**.
- **Entregable (Incremento):** Módulo de seguridad funcional probado en dispositivo real con envío real de ubicación a un contacto de prueba.

---

### Sprint 3 (Semanas 5–6): Diario Emocional, Consejos de Autocuidado y Recordatorios
**Objetivo del Sprint:** Brindar las herramientas de bienestar emocional y autocuidado diario: registro con caritas, historial/calendario emocional, consejos motivacionales y recordatorios locales.

- **Historias incluidas:** `HU-06`, `HU-07`, `HU-08`, `HU-09`
- **Tareas técnicas:**
  1. **Capa de datos (`data/emociones.ts` y `data/consejos.ts`):**
     - Definir las 5 emociones de la propuesta: `feliz`, `triste`, `enojado`, `ansioso`, `tranquilo` (con emoji/carita, color suave, etiqueta y recomendación contextual).
     - Crear catálogo curado de frases de ánimo y tips de autocuidado para adolescentes.
  2. **Registro diario (`¿Cómo me siento hoy?`):** Permitir registrar la emoción desde la pantalla de **Inicio** (`index.tsx`) o desde **Mi diario**, con nota breve opcional y feedback háptico suave.
  3. **Pantalla `diario.tsx` (Mi diario):**
     - Mostrar vista tipo calendario/agrupación por fecha e historial eficiente con `FlatList` usando `useFocusEffect` (patrón de la guía).
     - Mostrar consejo de apoyo acorde al estado emocional registrado (ej. respiración guiada si marca *ansioso* o *enojado*).
  4. **Pantalla `consejos.tsx` (Consejos y Recordatorios):**
     - Tarjetas con frases y tips de cuidado filtrables por categoría.
     - Módulo `lib/notifications.ts` con `expo-notifications` para activar/desactivar recordatorios locales de **hora de salida del colegio**, **hacer tareas**, **tomar agua** y **descansar**.
- **Entregable (Incremento):** Flujo completo de bienestar emocional y recordatorios funcionando con persistencia local en Expo Go.

---

### Sprint 4 (Semanas 7–8): Zona Segura, Reporte de Bullying, Pruebas y APK con EAS
**Objetivo del Sprint:** Completar el mapa de Zona Segura y el reporte anónimo de bullying, ejecutar pruebas con estudiantes, aplicar al menos una mejora autónoma de la guía y compilar el APK instalable mediante EAS Build.

- **Historias incluidas:** `HU-10`, `HU-11`, `HU-12`
- **Tareas técnicas:**
  1. **Datos geográficos (`data/zonasSeguras.ts`):** Registrar al menos 5 puntos seguros reales cercanos al colegio y zonas frecuentes (UPC/policía, rectorado/inspección, centro de salud, paradas seguras), junto con la función `distanciaKm()` (fórmula de Haversine de la guía).
  2. **Pantalla `mapa.tsx` (Zona Segura y Mi ubicación segura):**
     - Pedir permiso con `Location.requestForegroundPermissionsAsync()` y manejar el rechazo con botón/aviso para activar en Ajustes.
     - Renderizar `MapView` (`react-native-maps`) con la ubicación del estudiante (`showsUserLocation`) y marcadores (`Marker`) de los puntos seguros.
     - Calcular y destacar la **zona segura más cercana** en kilómetros y agregar el botón **"Compartir mi ubicación segura"** para avisar llegada/salida del colegio a contactos de confianza.
  3. **Reporte de bullying (`reporte-bullying.tsx`):**
     - Formulario anónimo accesible desde Inicio/Perfil: tipo de situación (sufrida o presenciada), lugar (patio, aula, salida, redes), descripción breve y confirmación sin exigir datos personales del denunciante.
     - Guardar folio local de seguimiento y ofrecer canal de envío hacia orientación/docente de confianza.
  4. **Reto de mejora propia (según rúbrica de la guía):** Implementar al menos una mejora integrada, recomendada:
     - **Estadísticas emocionales en Mi diario:** resumen semanal de cuántas veces registró cada emoción (`reduce` / conteo), o
     - **Modo oscuro accesible** con `useColorScheme` respetando los colores suaves de Cuidame.
  5. **Pruebas con estudiantes y correcciones:** Realizar sesiones de prueba con estudiantes de 12–18 años verificando: claridad de textos, velocidad del botón SOS (< 3 s), permisos negados y estabilidad general. Documentar hallazgos y correcciones.
  6. **Compilación con EAS Build y Entregables finales:**
     - Instalar/usar `eas-cli` (`eas login`, `eas build:configure`).
     - Configurar `eas.json` con perfil `preview` (`"distribution": "internal"`, `"android": { "buildType": "apk" }`).
     - Configurar `android.config.googleMaps.apiKey` en `app.json` para que el mapa funcione en el APK compilado.
     - Ejecutar `eas build -p android --profile preview` y probar el APK instalado directamente en un teléfono Android.
     - Completar `README.md`, bitácora de errores, capturas de pantalla de todas las pestañas y video demostrativo (máx. 3 minutos).
- **Entregable (Incremento Final):** Aplicación **Cuidame** completa, repositorio en GitHub, APK generado con EAS y paquete completo de evidencias académicas.

---

## 7. Cronograma Consolidado (8 Semanas)

| Sprint | Semanas | Foco Principal | Entregable Verificable |
| :--- | :---: | :--- | :--- |
| **Sprint 1** | 1 – 2 | Investigación, diseño Figma/Canva, entorno Expo SDK 58 y navegación | `investigacion.md`, prototipo y app base con pestañas en Expo Go |
| **Sprint 2** | 3 – 4 | Perfil local, Contactos de confianza y Botón SOS (< 3 s) con GPS | Flujo SOS + GPS + Contactos probado en celular real |
| **Sprint 3** | 5 – 6 | Diario emocional, Consejos de cuidado y Recordatorios locales | Registro emocional, historial y notificaciones locales activas |
| **Sprint 4** | 7 – 8 | Mapa Zona Segura, Reporte bullying, pruebas con estudiantes y EAS APK | App validada por estudiantes, mejora propia, APK y documentación |

---

## 8. Checklist de Entregables y Criterios de Evaluación (Guía)

Para asegurar la máxima calificación (10/10 según la rúbrica de la guía) y el cumplimiento total de la propuesta de Daniela:

- [ ] **`investigacion.md`:** 12 preguntas resueltas con palabras propias y fuentes oficiales.
- [ ] **Funcionamiento en celular:** Todas las pestañas (`Inicio/SOS`, `Contactos`, `Diario`, `Consejos`, `Zona Segura`, `Perfil` y `Reportar bullying`) operativas sin errores en Expo Go y APK.
- [ ] **Mejora propia integrada:** Estadísticas emocionales en `Mi diario` y/o modo oscuro con `useColorScheme` + puntos seguros reales verificados.
- [ ] **Código y orden:** Arquitectura limpia en 3 capas (`app/` o `src/app/`, `data/`, `lib/`), TypeScript tipado y `README.md` completo en GitHub.
- [ ] **Presentación:** Capturas de pantalla de cada pestaña y video corto (máximo 3 minutos) mostrando el flujo SOS (< 3 s) y explicando decisiones técnicas.
- [ ] **Bitácora de errores:** Registro de errores encontrados (ej. configuración de políticas de scripts en PowerShell, permisos de ubicación/cámara, API Key de Maps en APK) con su causa y solución.
- [ ] **Opcional (puntos extra):** Enlace de descarga del **APK generado con EAS Build**.
