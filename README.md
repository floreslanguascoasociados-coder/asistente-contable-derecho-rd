# Asistente Contable y Derecho - República Dominicana 🇩🇴

Aplicación web full-stack para asesoría en contabilidad, impuestos y derecho dominicano.

## 📋 Características Principales

- ✅ Cálculo automatizado de impuestos (ISR, ITBIS, etc.)
- ✅ Consultas sobre normativas tributarias dominicanas
- ✅ Asesoría legal en materia fiscal
- ✅ Gestión de documentos contables
- ✅ Generación de reportes
- ✅ Base de conocimiento sobre leyes dominicanas

## 🛠 Stack Tecnológico

### Backend
- **Node.js** + **Express.js**
- **MongoDB** o **PostgreSQL**
- **JWT** para autenticación
- **API REST**

### Frontend
- **React 18+**
- **TypeScript**
- **Tailwind CSS**
- **Axios** para llamadas HTTP

## 📂 Estructura del Proyecto

```
asistente-contable-derecho-rd/
├── backend/
│   ├── src/
│   │   ├── routes/
│   │   ├── controllers/
│   │   ├── services/
│   │   ├── models/
│   │   ├── middlewares/
│   │   └── utils/
│   ├── .env.example
│   └── package.json
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   └── App.jsx
│   └── package.json
├── docs/
│   ├── impuestos-rd.md
│   └── normativas.md
├── docker-compose.yml
└── .gitignore
```

## 🚀 Inicio Rápido

### Requisitos
- Node.js 18+
- npm o yarn
- Docker (opcional)

### Instalación Backend
```bash
cd backend
npm install
cp .env.example .env
npm run dev
```

### Instalación Frontend
```bash
cd frontend
npm install
npm start
```

## 📖 Documentación

- [Guía de Impuestos RD](./docs/impuestos-rd.md)
- [Normativas Tributarias](./docs/normativas.md)
- [API Documentation](./docs/api.md)

## 👨‍💼 Autor

Flores Lenguas & Asociados

## 📝 Licencia

MIT
