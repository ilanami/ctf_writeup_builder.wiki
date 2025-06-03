# 🚀 Installation & Setup

**🌍 Language:** [[Español](https://claude.ai/chat/Installation)](Installation) | [[English](https://claude.ai/chat/Installation-EN)](Installation-EN)

---

## System Requirements

### Minimum Requirements
- **Node.js:** 18.0 or higher
- **NPM:** 9.0 or higher
- **Browser:** Chrome 90+, Firefox 88+, Safari 14+

### Supported Operating Systems
- Windows 10/11
- macOS 10.15+
- Linux (Ubuntu 18.04+, Debian 10+)

## Local Installation

### 1. Clone the Repository

```bash
# Clone the repository
git clone https://github.com/ilanami/ctf_writeup_builder.git

# Navigate to directory
cd ctf_writeup_builder
```

### 2. Install Dependencies

```bash
# Install dependencies
npm install
```

### 3. Configure Environment Variables (Optional)

Create a `.env.local` file in the project root:

```env
# Optional configuration
NEXT_PUBLIC_APP_NAME="CTF Write-up Builder"
NEXT_PUBLIC_APP_VERSION="1.0.0"
```

### 4. Run in Development Mode

```bash
# Development server (port 3000)
npm run dev
```

The application will be available at `http://localhost:3000`

## Production Installation

### 1. Build the Application

```bash
# Create optimized build
npm run build
```

### 2. Run in Production

```bash
# Run production server
npm start
```

### 3. Code Verification (Optional)

```bash
# Linting with Next.js ESLint
npm run lint

# TypeScript type checking
npm run typecheck
```

## Cloud Deployment

### Vercel (Recommended)

1. **Fork the repository** on your GitHub account
2. **Connect your Vercel account** with GitHub
3. **Import the project** from your fork
4. **Automatic deploy** - Vercel will automatically detect the configuration

### Netlify

1. **Build Command:** `npm run build`
2. **Publish Directory:** `out`
3. **Node Version:** 18.x

### Other Platforms

The application is compatible with:
- **Railway**
- **Render**
- **DigitalOcean App Platform**
- **AWS Amplify**

## Installation Verification

### Check Everything Works

1. **Access the application** in your browser
2. **Create a new write-up** by clicking "New"
3. **Add a section** and verify the editor works
4. **Test export** to PDF or Markdown

### Correct Operation Indicators

✅ **Interface loads without errors**  
✅ **Markdown editor works**  
✅ **Exports are generated correctly**  
✅ **Data is saved locally**  

## Common Issues

### Error: "Module not found"

```bash
# Clear cache and install dependencies
rm -rf node_modules
rm package-lock.json
npm install
```

### Error: "Port 3000 already in use"

```bash
# Port is specifically configured
# Kill process on port 3000 or use another project
lsof -ti:3000 | xargs kill -9
# Then run normally
npm run dev
```

### Error: "Build failed"

1. Verify Node.js version: `node --version`
2. Update dependencies: `npm update`
3. Clear cache: `npm run clean` (if it exists)

## Recommended Initial Setup

### 1. Configure Language

- Go to **Settings** → **Language**
- Select your preferred language (Spanish/English)

### 2. Configure AI API (Optional)

- Go to **"API Key"** in the top bar
- Configure your Google Gemini or OpenAI key
- **[[See detailed guide](https://claude.ai/chat/AI-Configuration-EN)](AI-Configuration-EN)**

### 3. Configure Automatic Backup

Data is automatically saved in the browser, but we recommend:
- Use **"JSON Backup"** regularly
- Export important write-ups to multiple formats

## Application Updates

### For Local Installations

```bash
# Get latest changes
git pull origin master

# Install new dependencies
npm install

# Rebuild
npm run build
```

### For Cloud Deployments

Updates will be automatically deployed when you push to your fork repository.

---

**Next:** [[Basic Usage Guide](https://claude.ai/chat/Getting-Started-EN)](Getting-Started-EN) →

**Need help?** Check the [[Troubleshooting](https://claude.ai/chat/Troubleshooting-EN)](Troubleshooting-EN) section or [[contact support](mailto:writeup_builder@proton.me)](mailto:writeup_builder@proton.me)