# Plan de ejecución y stack técnico — Neurodescanso

## 1. Resumen ejecutivo

El proyecto se ejecutará como un MVP web orientado a conversión para validar la venta de experiencias individuales de Neurodescanso. El sitio no será una página institucional: su función principal será ayudar a una persona a reconocerse en la propuesta, entender las experiencias, elegir un siguiente paso y completar una reserva.

La solución recomendada es un sitio en WordPress administrado, mobile-first, con dos caminos de conversión:

1. WhatsApp como canal principal para orientación y consultas.
2. Agenda externa para personas que ya desean escoger un horario.

El MVP se plantea para cuatro semanas de trabajo, condicionado a que Angélica entregue y apruebe oportunamente la información comercial, operativa, visual y legal. Antes del lanzamiento deben estar confirmados el término restringido, las características reales de cada experiencia, la ciudad o zona de atención, los precios, las políticas y la disponibilidad.

## 2. Objetivos y alcance

### Objetivo principal

Publicar un sitio rápido, claro y medible que convierta tráfico cualificado en reservas confirmadas para las experiencias individuales de Neurodescanso.

### Objetivos secundarios

- Explicar la categoría “bienestar funcional” con lenguaje comprensible.
- Posicionar la propuesta para personas adultas con alta exigencia y carga física o mental.
- Orientar la elección de una experiencia sin realizar diagnósticos ni prometer resultados.
- Dar confianza mediante información real sobre Angélica, el proceso, el espacio y testimonios autorizados.
- Construir una base técnica que pueda crecer hacia SEO, automatizaciones y una oferta empresarial.
- Medir el embudo completo, diferenciando clics, conversaciones y reservas confirmadas.

### Incluido en el MVP

- Inicio comercial con hero, identificación, propuesta, proceso, experiencias y llamadas a la acción.
- Página o sección de las cuatro experiencias.
- Selector orientativo de experiencia.
- Sección “Cómo funciona”.
- Biografía y fotografías reales de Angélica.
- Testimonios autorizados o, si todavía no existen, sección “Lo que puedes esperar”.
- Preguntas frecuentes.
- Reserva mediante WhatsApp y agenda externa.
- Contacto, ubicación o zona de atención.
- Página básica de Neurodescanso Empresas para validar interés, sin presentar una oferta aún no definida.
- Política de privacidad y tratamiento de datos.
- Términos de reserva, cancelación y reprogramación.
- SEO técnico y local básico.
- Analítica de adquisición y conversión.
- Seguridad, copias de respaldo y monitoreo básico.
- Capacitación para la administración del contenido.

### Fuera del MVP

- Aplicación móvil o portal de clientes.
- Membresías, cursos o marketplace.
- CRM complejo.
- Chatbot con orientación automatizada.
- Automatizaciones avanzadas.
- Blog extenso o estrategia de contenidos a gran escala.
- Programas corporativos completos.
- Pagos en línea, salvo que se confirme que el anticipo es obligatorio para reservar.
- Desarrollo personalizado de un motor de agenda.
- Publicación de precios, duración, técnicas o resultados no aprobados.

## 3. Supuestos, restricciones y decisiones pendientes

### Supuestos de planificación

- El lanzamiento inicial será B2C y la línea empresarial tendrá un papel secundario.
- El sitio será administrado por una persona no técnica después del lanzamiento.
- La agenda se resolverá con un servicio externo, no con desarrollo a medida.
- Las reservas podrán atribuirse a una fuente mediante UTMs y campos de procedencia.
- El equipo mínimo tendrá los roles de estrategia/copy, diseño, desarrollo y aprobación de negocio. Una misma persona puede cubrir más de un rol.
- La revisión jurídica será realizada por un profesional competente en Colombia.

### Decisiones que Angélica debe cerrar en la primera semana

| Decisión | Fecha límite | Impacto si no se resuelve |
|---|---:|---|
| Término o lista exacta de términos restringidos | Día 1 | Bloquea copy, SEO, metadatos y QA editorial |
| Ciudad, dirección o área real de atención | Día 1 | Bloquea SEO local, contacto y Perfil de Empresa |
| Modalidad de atención y capacidad semanal | Día 2 | Bloquea agenda y promesa operativa |
| Ficha real de cada experiencia: alcance, exclusiones, duración y condiciones | Día 3 | Bloquea páginas comerciales y reservas |
| Precios y política de publicación de precios | Día 3 | Afecta copy y flujo de reserva |
| Reglas de anticipo, cancelación, reprogramación y no asistencia | Día 4 | Bloquea términos y configuración de agenda |
| Horarios y tiempos de respuesta por WhatsApp | Día 4 | Bloquea protocolo comercial |
| Herramientas y cuentas ya existentes | Día 2 | Evita compras o configuraciones duplicadas |
| Material visual, biografía y credenciales publicables | Día 5 | Bloquea diseño y confianza |
| Testimonios y autorizaciones disponibles | Día 5 | Define si se publica prueba social o contenido alternativo |

### Restricción editorial obligatoria

El lenguaje público debe mantenerse dentro del campo del acompañamiento y el bienestar. Se utilizarán verbos como “acompañar”, “favorecer”, “explorar”, “reconocer” y “apoyar”. No se presentará el servicio como diagnóstico, tratamiento, curación ni sustitución de atención médica o psicológica.

La lista de términos restringidos se mantendrá en un archivo o configuración privada de control editorial. El término no debe aparecer en contenido visible, URLs, títulos SEO, metadescripciones, datos estructurados, textos alternativos, formularios, mensajes prellenados, FAQ ni anuncios.

## 4. Arquitectura de la solución

### Arquitectura funcional

```text
Fuentes de tráfico
  ├── Perfil de Empresa de Google / búsqueda local
  ├── Instagram y otras redes
  ├── Recomendaciones y aliados
  └── Campañas futuras con UTMs
             │
             ▼
Sitio WordPress
  ├── Inicio y bloque de identificación
  ├── Cómo funciona y confianza
  ├── Selector orientativo
  ├── Experiencias
  ├── Sobre Angélica / testimonios / FAQ
  └── Empresas, contacto y legales
             │
       ┌─────┴─────┐
       ▼           ▼
    WhatsApp    Agenda externa
       └─────┬─────┘
             ▼
     Reserva confirmada
             │
             ▼
 Confirmación, recordatorio, experiencia y seguimiento
```

### Mapa del sitio

| Ruta propuesta | Propósito | CTA principal |
|---|---|---|
| `/` | Explicar, generar identificación y orientar | Reservar mi experiencia |
| `/experiencias/` | Comparar las cuatro experiencias | Elegir horario o conversar |
| `/como-funciona/` | Reducir incertidumbre sobre el proceso | Reservar |
| `/angelica/` | Construir confianza con información verificable | Conocer experiencias |
| `/preguntas-frecuentes/` | Resolver objeciones y límites | Conversar por WhatsApp |
| `/empresas/` | Validar interés B2B | Solicitar conversación empresarial |
| `/contacto/` | Mostrar canales, horarios y ubicación real | Contactar |
| `/reservar/` | Presentar los dos caminos de reserva | Agendar o abrir WhatsApp |
| `/privacidad/` | Informar el tratamiento de datos | Sin CTA comercial obligatorio |
| `/terminos-de-reserva/` | Informar cancelación, reprogramación y condiciones | Volver a reservar |

La página de inicio debe mantener el orden comercial definido en el requerimiento: hero, identificación, explicación breve, proceso, selector, experiencias, confianza, testimonios o expectativas, FAQ y reserva.

### Flujo de conversión

1. El visitante llega con parámetros UTM cuando la fuente lo permita.
2. El contenido le permite reconocer su necesidad sin etiquetarla clínicamente.
3. El selector orienta a una experiencia o a una conversación por WhatsApp.
4. Si tiene dudas, abre WhatsApp con un mensaje prellenado y la fuente registrada.
5. Si ya tomó una decisión, abre la agenda y selecciona un horario disponible.
6. Recibe confirmación y reglas de la reserva.
7. Se registra la reserva confirmada como conversión principal.
8. Después de la experiencia se solicita feedback y, por separado, autorización para publicar un testimonio.

## 5. Stack técnico recomendado

### Stack principal

| Capa | Tecnología recomendada | Decisión de implementación |
|---|---|---|
| CMS | WordPress administrado | Una única instalación, entorno de pruebas y producción |
| Hosting | Hosting WordPress administrado con centro de datos cercano, SSL, staging, CDN, backups y restauración | Elegir proveedor por SLA, soporte, ubicación, costo total y facilidad de restauración; evitar hosting compartido sin staging |
| Tema | Tema ligero compatible con editor de bloques | Usar GeneratePress, Kadence o equivalente; elegir uno y mantener tema hijo solo si hay código personalizado |
| Maquetación | Editor de bloques nativo de WordPress | Preferir bloques y patrones reutilizables; evitar constructores pesados para este MVP |
| Componentes | Patrones de bloques y CSS controlado | Hero, tarjetas, proceso, selector, testimonios, FAQ y CTAs reutilizables |
| Formularios | Plugin liviano con consentimiento, antispam y envío fiable | Formulario mínimo: nombre, teléfono, interés, preferencia de contacto y aceptación de privacidad |
| WhatsApp | Enlace oficial `wa.me` con mensaje prellenado y evento analítico | Evitar plugins si un enlace accesible y persistente resuelve la necesidad |
| Agenda | Servicio externo con zona horaria, disponibilidad, buffers, confirmación, recordatorios y reprogramación | Comparar Calendly, Google Calendar Appointment Schedules o herramienta ya contratada mediante una prueba operativa |
| Correo transaccional | SMTP autenticado mediante proveedor de correo | No depender del envío PHP del hosting; configurar SPF, DKIM y DMARC en el dominio |
| SEO | Un solo plugin SEO mantenido | Configurar títulos, metadescripciones, canonical, sitemap XML, robots y schema; no instalar dos plugins SEO |
| Analítica | Google Tag Manager + GA4 + Search Console | Centralizar etiquetas en GTM y documentar eventos; activar consentimiento cuando corresponda |
| Panel | Looker Studio o reporte equivalente | Mostrar únicamente KPIs accionables del embudo |
| SEO local | Perfil de Empresa de Google | Mantener nombre, dirección o zona, teléfono, horarios y URL consistentes |
| Caché y rendimiento | Caché del hosting y CDN; plugin solo si el proveedor lo exige | No duplicar capas de caché; imágenes WebP/AVIF, lazy loading y fuentes optimizadas |
| Seguridad | WAF/CDN del proveedor, MFA, mínimo privilegio, actualizaciones y backups | No exponer el usuario administrador; limitar plugins y revisar accesos cada mes |
| Privacidad | Banner/gestor de consentimiento si las etiquetas instaladas lo requieren | Bloquear etiquetas no esenciales antes del consentimiento y conservar evidencia de configuración |
| Control de cambios | Repositorio Git para código y configuración documentable | Versionar tema hijo, CSS, scripts y documentación; no versionar secretos ni archivos subidos |
| Monitoreo | Uptime, errores y alertas del hosting | Revisar disponibilidad, vencimiento SSL, formularios y fallos de agenda |

### Decisiones técnicas específicas

- No desarrollar una agenda propia.
- No instalar un plugin de WhatsApp si el enlace nativo cubre el flujo.
- No usar WooCommerce en el MVP si no hay pagos o catálogo transaccional.
- No almacenar información sensible sobre salud en WordPress ni en los formularios públicos.
- Mantener como máximo un plugin por capacidad principal: SEO, formularios, seguridad, consentimiento y optimización solo cuando el hosting no la cubra.
- Activar actualizaciones automáticas únicamente después de contar con respaldo diario y restauración probada.
- Usar un entorno de staging para cambios y actualizaciones antes de producción.
- No publicar claves, tokens, identificadores privados ni datos personales en el repositorio.

### Criterios para elegir la agenda

La prueba comparativa debe puntuar cada alternativa sobre 100:

| Criterio | Peso |
|---|---:|
| Facilidad de reserva en móvil | 20 |
| Sincronización y prevención de dobles reservas | 15 |
| Confirmaciones, recordatorios y reprogramación | 15 |
| Personalización de textos y lenguaje permitido | 10 |
| Zona horaria y disponibilidad configurable | 10 |
| Privacidad y tratamiento de datos | 10 |
| Medición de conversión y UTMs | 10 |
| Costo total y soporte | 10 |

La herramienta elegida debe superar 75 puntos y completar una reserva de prueba de extremo a extremo antes de ser aprobada.

### Entornos

| Entorno | Uso | Acceso |
|---|---|---|
| Local o repositorio | Código, documentación y revisión técnica | Equipo técnico |
| Staging | Carga, integraciones, QA y aprobación | Equipo y Angélica; no indexable |
| Producción | Sitio público | Acceso administrativo restringido y con MFA |

## 6. Plan de ejecución de cuatro semanas

### Fase 0 — Inicio y control del proyecto (medio día)

**Actividades**

- Nombrar una persona responsable de aprobar por parte de Neurodescanso.
- Definir canales, horarios de revisión y repositorio de entregables.
- Crear tablero con tareas, responsables, fecha y estado.
- Registrar decisiones y cambios de alcance.
- Confirmar accesos existentes a dominio, hosting, WordPress, Google, agenda y redes.

**Entregables**

- Matriz de responsables.
- Inventario de accesos y cuentas, sin incluir contraseñas en documentos compartidos.
- Calendario de revisiones y aprobaciones.
- Registro de riesgos y decisiones.

**Criterio de cierre**

El equipo conoce quién decide, quién ejecuta y dónde se registran entregables y aprobaciones.

### Semana 1 — Definición estratégica y operativa

**Objetivo:** cerrar la oferta, el público, las restricciones y el recorrido de reserva antes de diseñar.

**Actividades**

1. Realizar entrevista de descubrimiento con Angélica.
2. Entrevistar entre cinco y diez personas del público prioritario.
3. Confirmar las fichas de las cuatro experiencias.
4. Definir capacidad, horarios, ubicación, precios y políticas.
5. Aprobar propuesta de valor, tono, límites y lista de términos restringidos.
6. Mapear customer journey desde descubrimiento hasta seguimiento.
7. Aprobar sitemap y alcance del MVP.
8. Comparar y seleccionar agenda mediante el puntaje definido.
9. Elegir hosting y confirmar dominio.
10. Iniciar o reclamar el Perfil de Empresa de Google.
11. Entregar información al profesional jurídico para revisión.

**Entregables**

- Brief aprobado.
- Perfil de cliente prioritario y objeciones reales.
- Fichas completas de experiencias.
- Mapa del recorrido y embudo de conversión.
- Sitemap.
- Agenda y hosting seleccionados.
- Borrador de políticas y requisitos legales.

**Criterios de aceptación**

- Ninguna ficha utiliza afirmaciones no verificables o lenguaje clínico.
- Cada experiencia indica para quién puede ser adecuada, qué incluye, límites y siguiente paso.
- Se puede describir el flujo de reserva completo, incluida cancelación y reprogramación.
- La lista de términos restringidos está confirmada y disponible para QA.

### Semana 2 — Contenido, UX y diseño base

**Objetivo:** aprobar el contenido y un prototipo mobile-first antes de construir.

**Actividades**

1. Redactar inicio, experiencias, proceso, Angélica, FAQ, empresas, contacto y reserva.
2. Redactar mensajes prellenados y respuestas rápidas de WhatsApp.
3. Redactar mensajes de agenda: confirmación, recordatorio, reprogramación y seguimiento.
4. Diseñar wireframes mobile-first y estados de formulario.
5. Prototipar el selector orientativo.
6. Definir paleta, tipografía, iconografía y estilo fotográfico.
7. Seleccionar y optimizar fotografías reales.
8. Recopilar testimonios y sus autorizaciones o activar el contenido alternativo.
9. Preparar títulos, metadescripciones, URLs, encabezados y enlazado interno.
10. Probar el prototipo con cinco personas ajenas al proyecto.

**Entregables**

- Copy completo aprobado.
- Wireframes y prototipo navegable.
- Kit visual mínimo.
- Inventario de fotografías y autorizaciones.
- Matriz SEO por página.
- Informe breve de pruebas y ajustes.

**Criterios de aceptación**

- Al menos cuatro de cinco participantes identifican para quién es el servicio, qué ofrece y cómo reservar sin ayuda.
- Todas las rutas principales permiten llegar a la reserva en un máximo de dos acciones desde su CTA principal.
- El selector orienta y nunca presenta su resultado como diagnóstico.
- El contenido pasa la revisión automática y manual de términos restringidos.

### Semana 3 — Implementación e integraciones

**Objetivo:** completar un sitio funcional en staging.

**Actividades**

1. Configurar hosting, SSL, staging, DNS planificado y backups.
2. Instalar WordPress, tema, bloques y plugins mínimos.
3. Implementar plantillas, navegación y componentes reutilizables.
4. Cargar contenido e imágenes optimizadas.
5. Integrar WhatsApp, agenda y formularios.
6. Configurar SMTP y probar entregabilidad.
7. Configurar SEO técnico, sitemap, robots, canonical y datos estructurados aplicables.
8. Instalar GTM, GA4 y eventos del embudo.
9. Configurar consentimiento según las tecnologías finalmente instaladas.
10. Aplicar seguridad, MFA, roles, backups y monitoreo.
11. Completar el Perfil de Empresa con datos consistentes y enlaces medibles.

**Entregables**

- Sitio completo en staging.
- Integraciones operativas.
- Plan de medición implementado.
- Checklist de seguridad y privacidad técnica.
- Perfil de Empresa listo o en proceso de verificación externa.

**Criterios de aceptación**

- WhatsApp abre con el texto correcto desde móvil y escritorio.
- La agenda impide dobles reservas y respeta disponibilidad y zona horaria.
- Los formularios muestran éxito, error y consentimiento claramente.
- Los correos transaccionales llegan a una cuenta de prueba.
- Staging no aparece en buscadores.
- No existen errores críticos en consola ni enlaces rotos.

### Semana 4 — QA, lanzamiento y transferencia

**Objetivo:** validar todo el recorrido y publicar de forma controlada.

**Actividades**

1. Ejecutar QA funcional en móvil, tableta y escritorio.
2. Probar navegadores actuales de mayor uso.
3. Revisar accesibilidad, navegación por teclado, contraste, etiquetas y foco.
4. Medir rendimiento y corregir los principales cuellos de botella.
5. Auditar el término restringido en contenido, HTML, metadatos, URLs, schema y mensajes.
6. Validar políticas y consentimientos con la revisión jurídica recibida.
7. Ejecutar reservas de prueba desde Google, redes, WhatsApp y agenda.
8. Comprobar que los eventos y UTMs llegan a analítica.
9. Preparar backups y procedimiento de reversión.
10. Publicar, retirar el bloqueo de indexación y enviar sitemap.
11. Capacitar a Angélica y entregar manual operativo.
12. Monitorear intensivamente las primeras 48 horas.

**Entregables**

- Sitio publicado.
- Evidencias de QA y reservas de prueba.
- Dashboard inicial.
- Manual de administración y protocolo de soporte.
- Backlog priorizado para los primeros 90 días.

**Criterios de aceptación**

- No quedan defectos bloqueantes o críticos.
- Al menos una reserva real o controlada se completa de extremo a extremo.
- Los eventos de clic, conversación, inicio de agenda y reserva confirmada pueden verificarse.
- El sitio público no contiene términos restringidos ni promesas no autorizadas.
- Existe un respaldo restaurable tomado antes y después del lanzamiento.
- Angélica puede actualizar horarios, textos básicos y disponibilidad o sabe cómo solicitar el cambio.

## 7. Backlog priorizado

### MUST HAVE — lanzamiento

- Oferta y fichas de experiencias aprobadas.
- Sitio responsive con arquitectura comercial completa.
- WhatsApp, agenda y reserva comprobados.
- Biografía y material visual real.
- FAQ, privacidad y términos de reserva.
- SEO técnico básico y Perfil de Empresa.
- Analítica de clics y reservas.
- Consentimiento, seguridad, backups y monitoreo.
- Auditoría editorial de términos restringidos.
- Manual y capacitación.

### SHOULD HAVE — si no compromete el lanzamiento

- Selector orientativo.
- Recordatorios automáticos.
- Solicitud de feedback.
- Dashboard de KPIs.
- Página básica de empresas.
- FAQ por experiencia.
- Integración directa del enlace de reserva con el Perfil de Empresa.

### NICE TO HAVE — después de validar conversión

- Pagos o anticipos en línea.
- CRM ligero.
- Testimonios en video.
- Lead magnet.
- Blog y calendario editorial.
- Landing pages por segmento.
- Automatizaciones de recontacto.

## 8. Roles y gobierno

| Rol | Responsabilidades principales | Aprueba |
|---|---|---|
| Angélica / Product Owner | Veracidad de oferta, operación, agenda, imágenes, testimonios y decisiones comerciales | Alcance, contenido, diseño y lanzamiento |
| Estrategia y copy | Investigación, propuesta, arquitectura, textos, SEO editorial y protocolo de WhatsApp | Recomienda; no sustituye aprobación jurídica |
| UX/UI | Wireframes, pruebas, sistema visual, accesibilidad y diseño responsive | Entrega para aprobación de Product Owner |
| Desarrollo WordPress | Entornos, implementación, integraciones, rendimiento, seguridad y despliegue | Aceptación técnica |
| SEO/analítica | Matriz SEO, medición, Search Console, perfil local y dashboard | Validación de instrumentación |
| Jurídico colombiano | Privacidad, tratamiento de datos, testimonios y términos | Textos jurídicos y riesgos de cumplimiento |
| QA | Pruebas funcionales, editoriales, accesibilidad, rendimiento y regresión | Recomendación de salida a producción |

### Cadencia

- Reunión de inicio: 60 minutos.
- Revisión corta diaria del equipo: 15 minutos.
- Aprobaciones de Angélica: dos ventanas fijas por semana.
- Demostración al cierre de cada semana.
- Tiempo esperado de respuesta a una aprobación: máximo un día hábil.
- Todo cambio posterior a la aprobación se registra con impacto en fecha, costo y alcance.

## 9. Plan de medición

### Conversión principal

`reservation_confirmed`: reserva confirmada, no solo clic a WhatsApp o apertura de agenda.

### Eventos mínimos

| Evento | Cuándo se activa | Uso |
|---|---|---|
| `cta_reserve_click` | Clic en CTA de reserva | Comparar ubicación y página |
| `experience_select` | Selección en el orientador | Medir interés por experiencia |
| `whatsapp_click` | Apertura de WhatsApp | Microconversión y fuente |
| `scheduler_open` | Apertura de agenda | Intención de reserva |
| `booking_started` | Inicio verificable del flujo | Detectar abandono |
| `reservation_confirmed` | Confirmación de la agenda o registro operativo | Conversión principal |
| `form_submit` | Formulario enviado correctamente | Solicitud de contacto |
| `business_contact` | Solicitud empresarial | Validación B2B |

Cada evento debe incluir, cuando sea posible y sin enviar datos personales a analítica: página, CTA, experiencia, fuente, medio y campaña. No se enviarán nombres, teléfonos, textos libres ni información sensible a GA4.

### KPIs de los primeros 90 días

- Usuarios y sesiones por fuente.
- Clics en reserva.
- Conversaciones iniciadas por WhatsApp.
- Reservas confirmadas.
- Conversión de visita a reserva.
- Conversión por experiencia y fuente.
- Tiempo de respuesta por WhatsApp.
- Cancelaciones y no asistencias.
- Recompras y referidos.
- Costo por reserva cuando existan campañas.

## 10. QA y definición global de terminado

El MVP se considera terminado cuando cumple simultáneamente lo siguiente:

### Funcional

- Navegación, enlaces, formularios, WhatsApp y agenda funcionan.
- El recorrido se completa en móvil y escritorio.
- Hay mensajes claros de éxito, error y reintento.
- No se solicitan datos que no sean necesarios.

### Contenido y cumplimiento

- Angélica aprobó todos los datos factuales y comerciales.
- Jurídico revisó privacidad, tratamiento de datos y términos.
- Los testimonios tienen autorización verificable.
- No hay lenguaje diagnóstico, promesas universales ni términos restringidos.

### SEO

- Cada página indexable tiene título, descripción, encabezado principal, canonical y URL aprobados.
- Sitemap, robots y Search Console están configurados.
- Los datos locales son consistentes entre sitio, Perfil de Empresa y redes.
- Staging permanece bloqueado a indexación.

### Accesibilidad y rendimiento

- El sitio se puede operar con teclado.
- Imágenes informativas tienen texto alternativo apropiado.
- Formularios tienen etiquetas y errores comprensibles.
- Contraste, foco y jerarquía de encabezados pasan revisión.
- Imágenes, fuentes y scripts están optimizados; no se fija una meta de rendimiento sin medir primero el entorno real, pero se corrigen todos los problemas críticos detectados.

### Operación y seguridad

- SSL activo, MFA configurado y permisos mínimos.
- Backups automáticos activos y una restauración comprobada.
- SMTP, monitoreo y alertas probados.
- Existe inventario de plugins, licencias y responsables.
- Existe procedimiento documentado para actualizar y revertir.

### Analítica

- Los eventos mínimos aparecen en modo de depuración y en reportes.
- Las UTMs se conservan hasta donde lo permiten WhatsApp y la agenda.
- La reserva confirmada puede reconciliarse con el registro operativo.
- No se envían datos personales a las herramientas de analítica.

## 11. Riesgos y mitigaciones

| Riesgo | Probabilidad | Impacto | Mitigación | Responsable |
|---|---|---|---|---|
| Oferta incompleta o cambios tardíos | Alta | Alto | Cerrar fichas en semana 1 y controlar cambios | Angélica |
| Término restringido no identificado | Media | Alto | Confirmarlo el día 1 y automatizar búsqueda | Estrategia + QA |
| Retrasos en aprobaciones | Alta | Alto | Ventanas fijas y respuesta máxima de un día hábil | Angélica |
| Lenguaje interpretado como afirmación clínica | Media | Alto | Guía editorial y revisión especializada | Copy + jurídico |
| Recolección innecesaria de datos sensibles | Media | Alto | Formularios mínimos y protocolo de conversación | Jurídico + desarrollo |
| Agenda no refleja capacidad real | Media | Alto | Prueba operativa, buffers y sincronización | Operaciones |
| Clics medidos como reservas | Alta | Medio | Conversión principal separada y conciliación semanal | Analítica |
| Exceso de plugins o degradación del sitio | Media | Medio | Presupuesto de plugins y revisión mensual | Desarrollo |
| Fotografías o testimonios sin autorización | Baja | Alto | Registro de consentimiento antes de publicar | Angélica |
| Verificación externa del Perfil de Empresa tarda | Media | Medio | Iniciar en semana 1; no bloquear el sitio por este trámite | SEO local |
| Dependencia de una sola persona técnica | Media | Medio | Documentación, accesos institucionales y capacitación | Desarrollo |

## 12. Lanzamiento y operación posterior

### Checklist de salida

- Dominio y DNS confirmados.
- Backup y reversión preparados.
- Aprobaciones comercial, editorial, jurídica, visual y técnica registradas.
- Reserva completa probada desde móvil.
- WhatsApp y agenda muestran horarios y mensajes correctos.
- Analítica y UTMs verificadas.
- SEO, sitemap y bloqueo de staging revisados.
- Formularios, SMTP, consentimiento y avisos legales revisados.
- Búsqueda global de términos restringidos completada.
- Monitoreo y responsable de incidentes definidos.

### Primeras 48 horas

- Vigilar disponibilidad, errores, formularios y correos.
- Confirmar manualmente cada reserva y su atribución.
- Revisar preguntas o confusiones de usuarios.
- Corregir solo defectos o ambigüedades urgentes; registrar mejoras no críticas en backlog.

### Días 1–30

- Revisar semanalmente tráfico, clics, conversaciones y reservas.
- Registrar preguntas frecuentes recibidas por WhatsApp.
- Solicitar feedback y permisos de testimonio.
- Mejorar los puntos con abandono observable.
- Optimizar el Perfil de Empresa y responder reseñas.
- Probar una sola iniciativa de adquisición a la vez.

### Días 31–90

- Crear páginas por segmento solo cuando exista evidencia de demanda.
- Evaluar pagos, anticipos o CRM según el volumen real.
- Validar la página empresarial con conversaciones, no con funcionalidades complejas.
- Analizar recompra, referidos y experiencia más solicitada.
- Priorizar automatizaciones por horas ahorradas y errores evitados.

## 13. Estimación y control de alcance

La estimación base es de cuatro semanas calendario con disponibilidad oportuna de contenido, aprobaciones y accesos. El esfuerzo debe cotizarse después de confirmar si una persona cubrirá varios roles, el estado del branding, la existencia del dominio y las integraciones ya contratadas.

### Factores que cambian la estimación

- Branding o fotografía creados desde cero.
- Redacción o revisión jurídica extensa.
- Pagos en línea o anticipos obligatorios.
- Migración desde otro sitio.
- Integraciones con CRM.
- Agenda que no permita medir confirmaciones.
- Contenido bilingüe.
- Nuevas páginas o experiencias después de aprobar el alcance.

### Regla para incorporar cambios

Todo cambio debe documentar: objetivo, urgencia, entregable afectado, esfuerzo, riesgo y decisión. Los cambios necesarios para legalidad, seguridad o completar la reserva tienen prioridad; las mejoras estéticas o futuras se trasladan al backlog si ponen en riesgo el lanzamiento.

## 14. Próximos pasos inmediatos

1. Designar al Product Owner y al equipo responsable.
2. Resolver las decisiones pendientes de la tabla de la sección 3.
3. Crear las fichas completas y aprobadas de las cuatro experiencias.
4. Inventariar cuentas, dominio, hosting, agenda, Google y material visual existente.
5. Agendar entrevistas con Angélica y usuarios potenciales.
6. Seleccionar agenda y hosting con una prueba real, no solo por precio.
7. Iniciar la revisión jurídica y la verificación del Perfil de Empresa.
8. Aprobar sitemap, copy y wireframes antes de iniciar el desarrollo.

