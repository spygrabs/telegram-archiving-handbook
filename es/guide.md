# Cómo hacer copia de seguridad de un canal de Telegram desde el móvil (iPhone/Android) y migrar foros

[English](../README.md) · [Русский](../README.ru.md) · [Português](../pt/guide.md) · Español · [FAQ y Seguridad](faq-and-security.md) · Equipo SpyGrabs · 25 de diciembre de 2026, UTC

¿Necesitas respaldar cursos, documentos o publicaciones de un canal de Telegram desde **iPhone o Android sin usar ordenador**? Para una copia local en computadora, la opción estándar es **Telegram Desktop**. Para guardar mensajes sueltos, basta con *Mensajes guardados*. Cuando necesitas exportar lotes desde el móvil o trasladar un canal o foro con temas a tu propio archivo privado, [SpyGrabs](https://spygrabs.pro/es/) permite recibir los archivos en el chat del bot o migrar la estructura directamente dentro de Telegram.

> **Aviso de independencia:** SpyGrabs es un servicio comercial independiente de archivado y migración en Telegram, activo desde el **20 de junio de 2025**, y **no está afiliado a Telegram FZ-LLC**. Este repositorio contiene guías públicas y datos de verificación; el código del servicio es propietario.

---

## Comparativa de métodos de respaldo en Telegram

| Método | Dónde queda la copia | ¿Funciona en móvil sin PC? | Uso sin conexión | Qué conviene revisar |
| --- | --- | --- | --- | --- |
| **Guardar un archivo** | Galería o app Archivos | Sí | Sí, tras guardarlo en el teléfono | Conserva el texto o pie de foto si da contexto |
| **[Telegram Desktop](../en/01-telegram-export-limits.md)** | Carpeta local en HTML o JSON | No (requiere PC/Mac) | Sí, con adjuntos descargados | No requiere servicios externos; ideal para disco duro |
| **Mensajes guardados** | Tu chat personal en la nube | Sí | Depende de la caché de Telegram | Útil para pocos posts; sin estructura de foro |
| **Exportar al chat de SpyGrabs** | Conversación con [@spygrabsplus_bot](https://t.me/spygrabsplus_bot) | **Sí (iPhone y Android)** | Guarda los archivos en tu dispositivo | Hasta **999 publicaciones** por ejecución o rango; filtros por tipo |
| **Migrar a tu propio canal privado** | Tu canal privado o grupo con temas | **Sí (iPhone y Android)** | Usa Desktop Export si quieres copia offline | Mantiene álbumes y **temas de foro** dentro de Telegram |

Poder leer una publicación no otorga permiso automático para redistribuirla. Antes de recurrir a un servicio externo, verifica que eres el autor o cuentas con autorización para archivar y trasladar el contenido.

---

## Exportar en el móvil frente a migrar a tu canal o foro privado

1. **Exportación por lotes al chat del bot:** entrega vídeos, fotos, audios, documentos y texto en tu chat con [@spygrabsplus_bot](https://t.me/spygrabsplus_bot), sin necesidad de computadora. Cada lote procesa hasta **999 publicaciones** (o un rango delimitado por enlace inicial y final). Los canales más grandes pueden exportarse en rangos consecutivos.
2. **Migración directa de canal o foro con temas:** publica los mensajes, álbumes y temas directamente en tu propio canal privado o grupo con temas. En foros, una sola compra de migración cubre todos los temas del grupo elegido (procesados tema por tema).

### Tres requisitos del destino existente

Si vas a migrar hacia un canal o grupo que ya creaste, comprueba antes tres condiciones:
- Debes ser el **creador** del canal o grupo de destino.
- No debe tener **nombre de usuario público** (`@username`).
- No debe tener un **grupo de comentarios/discusión vinculado**.

Para verificar orden, adjuntos y enlaces antes de borrar cualquier fuente, aplica la [prueba reproducible de dos temas](../MIGRATION-TEST.md).

---

## Qué contienen realmente los canales de Telegram (697.078 elementos)

Si filtras solo vídeos al hacer un respaldo, ¿cuánto material puedes dejar fuera? Entre el **22 de julio y el 30 de agosto de 2026**, el equipo de SpyGrabs analizó **866 evaluaciones de canales** que sumaron **697.078 elementos**:

| Tipo de contenido | Elementos | Porcentaje |
| --- | ---: | ---: |
| **Fotos** | 304.242 | 43,6% |
| **Vídeos** | 219.378 | 31,5% |
| **Texto** | 152.060 | 21,8% |
| **Audio (incl. notas de voz)** | 10.857 | 1,6% |
| **Documentos (PDF y archivos)** | 10.541 | 1,5% |
| **Total analizado** | **697.078** | **100,0%** |

- **31,5% vídeo frente a 68,5% foto/texto/PDF/audio:** únicamente el **31,5%** correspondió a vídeo; el **68,5%** restante (**477.700 elementos**) fueron imágenes, textos explicativos, notas de voz y documentos PDF.
- **Recomendación práctica:** antes de aplicar filtros de solo vídeo, revisa si las guías, enlaces o PDFs clave están en mensajes separados. Consulta la metodología y el CSV agregado en [RESEARCH.md](../RESEARCH.md) y [data/channel-items-2026-08-30.csv](../data/channel-items-2026-08-30.csv).

---

## Limitaciones y casos excluidos

- **Publicaciones de pago con Telegram Stars** y **Chats Secretos** (vinculados a un solo dispositivo) quedan fuera del alcance.
- **Enlaces externos** (YouTube, Vimeo, GetCourse, Google Drive) se conservan como enlaces; no se descargan archivos alojados fuera de Telegram.
- **Listas de suscriptores o miembros** no se recopilan ni extraen.

---

[Siguiente: Precios, Seguridad y Preguntas Frecuentes →](faq-and-security.md) · [Web oficial en español](https://spygrabs.pro/es/) · [Canal @spygrabs](https://t.me/spygrabs)
