# Meta Ads Analyzer — Algoritmo Andrómeda

Herramienta para evaluar anuncios de Meta Ads usando IA. Analiza copy + creativo visual con 8 criterios de performance marketing.

## Deploy en Vercel (5 minutos)

### 1. Sube el proyecto a GitHub
```bash
git init
git add .
git commit -m "Meta Ads Analyzer"
git remote add origin https://github.com/TU_USUARIO/meta-ads-analyzer.git
git push -u origin main
```

### 2. Deploy en Vercel
1. Ve a [vercel.com](https://vercel.com) y conecta tu cuenta de GitHub
2. Click **"New Project"** → selecciona el repositorio `meta-ads-analyzer`
3. En **Environment Variables** agrega:
   - Key: `ANTHROPIC_API_KEY`
   - Value: `sk-ant-xxxxx` (tu API key de [console.anthropic.com](https://console.anthropic.com/settings/keys))
4. Click **Deploy**

### 3. Listo
Tu app estará en `https://meta-ads-analyzer.vercel.app` (o el dominio que elijas).

## Desarrollo local

```bash
# Instalar dependencias
npm install

# Crear archivo .env.local con tu API key
cp .env.example .env.local
# Edita .env.local y agrega tu ANTHROPIC_API_KEY

# Ejecutar
npm run dev
```

Abre [http://localhost:3000](http://localhost:3000)

## Estructura
```
├── app/
│   ├── api/analyze/route.js   ← Backend (llama a Claude API de forma segura)
│   ├── layout.js              ← Metadata
│   └── page.js                ← Frontend (UI completa)
├── .env.example               ← Template de variables de entorno
├── next.config.js
├── package.json
└── README.md
```

## Costo estimado
Cada análisis consume ~1,500 tokens de salida en Claude Sonnet. 
Aprox. $0.01-0.03 USD por análisis (más si incluye imagen).
