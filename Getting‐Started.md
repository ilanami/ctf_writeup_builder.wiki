# 📚 Guía de Uso Básico

**🌍 Idioma:** [Español](Getting-Started) | [English](Getting-Started-EN)

---

## Tu Primer Write-up en 5 Minutos

### Paso 1: Crear un Nuevo Write-up

1. **Haz clic en "Nuevo"** en la barra superior
2. **Completa la información básica:**
   - **Título:** Nombre del CTF o challenge
   - **Descripción:** Breve resumen del reto
   - **Dificultad:** Fácil, Medio, Difícil, Extremo
   - **Categoría:** Web, Crypto, Forensics, PWN, etc.
   - **Puntos:** Puntuación obtenida
   - **Etiquetas:** Para organizar tus write-ups

### Paso 2: Estructurar tu Write-up

#### Agregar Secciones Personalizadas

La aplicación te permite crear secciones completamente personalizables:

1. **Haz clic en "Agregar Sección"**
2. **Escribe el nombre** de tu sección (ej: "Reconocimiento", "Explotación")
3. **Edita el contenido** según tu metodología
4. **Reorganiza secciones** arrastrando y soltando

#### Secciones Comunes Recomendadas

**Para cualquier tipo de CTF:**
- 🔍 **Reconocimiento** - Análisis inicial del challenge
- 🛠️ **Herramientas Utilizadas** - Software y comandos empleados
- 📋 **Proceso de Solución** - Pasos detallados seguidos
- 🚩 **Flag** - Captura de la bandera final
- ✅ **Conclusiones** - Lecciones aprendidas

### Paso 3: Agregar Contenido

#### Editor TipTap WYSIWYG

CTF Write-up Builder utiliza **TipTap** para edición rica de texto con funcionalidades avanzadas:

**Opciones de Formato:**
- **Texto en negrita** y *texto en cursiva*

#### Vista Previa en Tiempo Real

- El **panel Vista Previa** muestra la vista previa por Tablas y secciones
- Los cambios se reflejan **instantáneamente**
- **Auto-guardado** para no perder tu trabajo

### Paso 4: Agregar Screenshots

#### Subida de Imágenes

1. **Haz clic en "Agregar Screenshot"** en cualquier sección
2. **Arrastra y suelta** una imagen, o
3. **Haz clic para seleccionar** archivo

#### Mejores Prácticas para Screenshots

✅ **Usa imágenes claras y legibles**  
✅ **Recorta lo innecesario**  
✅ **Agrega anotaciones si es necesario**  
✅ **Mantén un tamaño razonable** (< 2MB por imagen)  

### Paso 5: Usar IA para Generar Contenido

#### Configurar API de IA

1. **Haz clic en "API Key"** en la barra superior
2. **Selecciona tu proveedor:** Google Gemini o OpenAI
3. **Ingresa tu clave API**
4. **[Ver guía detallada](AI-Configuration)**

#### Generar Contenido con IA

1. **Selecciona una sección**
2. **Haz clic en "Generar con IA"**
3. **Describe brevemente** lo que encontraste
4. **La IA generará contenido profesional**

**Ejemplo de prompt efectivo:**
> "Encontré una vulnerabilidad SQL injection en el parámetro 'id' del login. Usé sqlmap para extraer la base de datos y obtuve credenciales de administrador."

### Paso 6: Exportar tu Write-up

#### Formatos Disponibles

**📄 PDF Profesional**
- Dos temas a elegir, impresión con el navegador en formato pdf.
- Screenshots integrados

**📝 Markdown Standard**
- Compatible con GitHub/GitLab
- Perfecto para documentación
- Fácil de compartir

**💾 JSON Backup**
- Para respaldo completo
- Incluye metadatos
- Colaboración entre usuarios

#### Proceso de Exportación

1. **Haz clic en el formato deseado** (PDF/MD)
2. **El archivo se descarga automáticamente**
3. **Guarda en tu ubicación preferida**

## Funcionalidades Avanzadas

### Reorganización de Secciones

- **Arrastra y suelta** secciones para reordenar
- **Personaliza completamente** la estructura
- **Adapta a tu metodología** específica

### Sistema de Etiquetas

- **Organiza por categorías:** web, crypto, forensics
- **Filtra por dificultad:** easy, medium, hard
- **Etiquetas personalizadas:** htb, tryhackme, etc.

### Auto-guardado

- **Guardado automático** continuo
- **Recuperación automática** si cierras accidentalmente
- **Historial local** de cambios

### Sección de Flag

- **Campo dedicado** para la bandera capturada
- **Formato automático** y destacado
- **Fácil referencia** en exportaciones

### Preguntas y Respuestas

- **Estructura Q&A** para documentar el proceso
- **Ideal para challenges** con múltiples pasos
- **Clarifica el razonamiento** seguido

## Consejos para Write-ups Efectivos

### Estructura Clara

1. **Introducción:** Contexto del problema
2. **Metodología:** Pasos seguidos
3. **Herramientas:** Software utilizado
4. **Solución:** Proceso detallado
5. **Flag:** Resultado obtenido
6. **Conclusión:** Lecciones aprendidas

### Documentación de Comandos

Siempre documenta los comandos usados como `nmap -sV -sC target.com` y `gobuster dir -u http://target.com -w /usr/share/wordlists/dirb/common.txt`

### Explicaciones Claras

- **Explica el "por qué"**, no solo el "cómo"
- **Detalla tu proceso de pensamiento**
- **Incluye intentos fallidos** y lo que aprendiste

### Screenshots Efectivos

- **Muestra resultados clave**
- **Resalta información importante**
- **Incluye antes y después**

### Uso de Secciones Personalizadas

- **Crea secciones** que se adapten a tu estilo
- **Nombra secciones** de forma descriptiva
- **Mantén consistencia** entre write-ups

## Próximos Pasos

Una vez que domines lo básico:

- **[Configuración Avanzada de IA](AI-Configuration)** - Personaliza prompts y modelos
- **[Gestión de Screenshots](Screenshot-Management)** - Técnicas avanzadas de captura
- **[Mejores Prácticas](Best-Practices)** - Consejos de la comunidad CTF
- **[Sistema de Backup](Backup-Restore)** - Protege tu trabajo

---

**¿Tienes dudas?** Consulta las [Preguntas Frecuentes](FAQ) o [contacta con soporte](mailto:writeup_builder@proton.me)

**Siguiente:** [Configuración de API de IA](AI-Configuration) →