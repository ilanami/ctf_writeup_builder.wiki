# 🚀 Instalación y Configuración

## Requisitos del Sistema

### Requisitos Mínimos
- **Node.js:** 18.0 o superior
- **NPM:** 9.0 o superior (o Yarn 1.22+)
- **Navegador:** Chrome 90+, Firefox 88+, Safari 14+

### Sistemas Operativos Soportados
- Windows 10/11
- macOS 10.15+
- Linux (Ubuntu 18.04+, Debian 10+)

## Instalación Local

### 1. Clonar el Repositorio

```bash
# Clonar el repositorio
git clone https://github.com/ilanami/ctf_writeup_builder.git

# Navegar al directorio
cd ctf_writeup_builder
```

### 2. Instalar Dependencias

```bash
# Con npm
npm install

# O con yarn
yarn install
```

### 3. Configurar Variables de Entorno (Opcional)

Crea un archivo `.env.local` en la raíz del proyecto:

```env
# Configuración opcional
NEXT_PUBLIC_APP_NAME="CTF Write-up Builder"
NEXT_PUBLIC_APP_VERSION="1.0.0"
```

### 4. Ejecutar en Modo Desarrollo

```bash
# Servidor de desarrollo (puerto 3000)
npm run dev
```

La aplicación estará disponible en `http://localhost:3000`

## Instalación para Producción

### 1. Construir la Aplicación

```bash
# Crear build optimizado
npm run build
```

### 2. Ejecutar en Producción

```bash
# Ejecutar servidor de producción
npm start
```

### 3. Verificación de Código (Opcional)

```bash
# Linting con Next.js ESLint
npm run lint

# Verificación de tipos TypeScript
npm run typecheck
```

## Despliegue en la Nube

### Vercel (Recomendado)

1. **Fork el repositorio** en tu cuenta de GitHub
2. **Conecta tu cuenta de Vercel** con GitHub
3. **Importa el proyecto** desde tu fork
4. **Deploy automático** - Vercel detectará automáticamente la configuración

### Netlify

1. **Build Command:** `npm run build`
2. **Publish Directory:** `out`
3. **Node Version:** 18.x

### Otras Plataformas

La aplicación es compatible con:
- **Railway**
- **Render**
- **DigitalOcean App Platform**
- **AWS Amplify**

## Verificación de la Instalación

### Comprobar que Todo Funciona

1. **Accede a la aplicación** en tu navegador
2. **Crea un nuevo write-up** haciendo clic en "Nuevo"
3. **Agrega una sección** y verifica que el editor funciona
4. **Prueba la exportación** a PDF o Markdown

### Indicadores de Funcionamiento Correcto

✅ **La interfaz se carga sin errores**  
✅ **El editor de Markdown funciona**  
✅ **Las exportaciones se generan correctamente**  
✅ **Los datos se guardan localmente**  

## Solución de Problemas Comunes

### Error: "Module not found"

```bash
# Limpiar caché e instalar dependencias
rm -rf node_modules
rm package-lock.json
npm install
```

### Error: "Port 3000 already in use"

```bash
# El puerto está configurado específicamente
# Mata el proceso en puerto 3000 o usa otro proyecto
lsof -ti:3000 | xargs kill -9
# Luego ejecuta normalmente
npm run dev
```

### Error: "Build failed"

1. Verificar versión de Node.js: `node --version`
2. Actualizar dependencias: `npm update`
3. Limpiar caché: `npm run clean` (si existe)

## Configuración Inicial Recomendada

### 1. Configurar Idioma

- Ve a **Configuración** → **Idioma**
- Selecciona tu idioma preferido (Español/English)

### 2. Configurar API de IA (Opcional)

- Ve a **"API Key"** en la barra superior
- Configura tu clave de Google Gemini o OpenAI
- **[Ver guía detallada](AI-Configuration)**

### 3. Configurar Backup Automático

Los datos se guardan automáticamente en el navegador, pero se recomienda:
- Usar **"Backup JSON"** regularmente
- Exportar write-ups importantes a múltiples formatos

## Actualización de la Aplicación

### Para Instalaciones Locales

```bash
# Obtener últimos cambios
git pull origin master

# Instalar nuevas dependencias
npm install

# Reconstruir
npm run build
```

### Para Despliegues en la Nube

Las actualizaciones se desplegarán automáticamente cuando hagas push a tu repositorio fork.

---

**Siguiente:** [Guía de Uso Básico](Getting-Started) →

**¿Necesitas ayuda?** Consulta la sección de [Solución de Problemas](Troubleshooting) o [contacta con soporte](mailto:writeup_builder@proton.me).