# 🏥 Salita Feliz — Sistema Integral de Gestión de Vacunación

Sistema web Full Stack para la gestión operativa y administrativa de un vacunatorio. Centraliza la información de pacientes, personal de enfermería, vacunas, turnos, inventario y reportes epidemiológicos en una única plataforma.

**Proyecto de desarrollo individual** realizado como aplicación práctica de conocimientos de desarrollo de software.

🌐 **Demo:** [salita-feliz.vercel.app](https://salita-feliz.vercel.app/)

---

## 📌 Descripción del proyecto

Salita Feliz busca digitalizar y centralizar los procesos de un vacunatorio, reduciendo la dependencia de registros manuales y facilitando el seguimiento de la actividad diaria.

La plataforma permite administrar pacientes, organizar turnos de vacunación, controlar existencias de vacunas y consultar información estadística para acompañar la gestión del establecimiento.

Además, incorpora automatizaciones para recordatorios, alertas de inventario y seguimiento del calendario preventivo.

## ✨ Funcionalidades principales

### 👥 Gestión de pacientes y personal
- Registro, consulta y actualización de pacientes.
- Administración del personal de enfermería.
- Consulta del historial de vacunación.
- Búsqueda y organización de registros.

### 💉 Gestión de vacunas e inventario
- Administración del catálogo de vacunas.
- Control de stock y vencimientos.
- Registro de ingresos, ajustes y movimientos de inventario.
- Seguimiento de reposiciones e incidentes.
- Cálculo de disponibilidad de dosis mediante unidades fraccionarias.

### 📅 Gestión de turnos
- Creación y administración de turnos.
- Validación de disponibilidad y vigencia de vacunas.
- Registro de aplicaciones.
- Descuento transaccional de inventario al completar una vacunación.

### 📱 Carnet Digital de Vacunación
- Generación de carnet digital imprimible.
- Incorporación de código QR.
- Página pública para consultar y verificar el carnet.

### 📊 Reportes y estadísticas
- Reportes de vacunas.
- Reportes demográficos de pacientes.
- Estadísticas del personal de enfermería.
- Reportes de vigilancia epidemiológica comparativa.
- Exportación de informes en PDF.

### 🤖 Automatización e inteligencia artificial
- Alertas predictivas relacionadas con el stock.
- Recordatorios automáticos de turnos.
- Avisos vinculados al calendario preventivo.
- Redacción asistida de notificaciones mediante Google Gemini.
- Alternativas deterministas cuando los servicios de IA no están disponibles.
- Monitor de notificaciones y procesos automatizados.

## 🛠️ Tecnologías utilizadas

| Área | Tecnologías |
|---|---|
| Frontend | Next.js, React, TypeScript |
| Estilos e interfaz | Tailwind CSS, shadcn/ui, Radix UI |
| Backend | Next.js Server Actions y Route Handlers |
| Base de datos | PostgreSQL |
| Backend como servicio | Supabase |
| Autenticación | Supabase Auth |
| Almacenamiento | Supabase Storage |
| Actualizaciones en tiempo real | Supabase Realtime |
| Inteligencia artificial | Google Gemini API, OpenAI API como alternativa |
| Mensajería | Telegram Bot API, Resend, Nodemailer, Twilio |
| Reportes | jsPDF, jsPDF-AutoTable, Recharts |
| Código QR | qrcode.react |
| Despliegue | Vercel |

## 🏗️ Arquitectura general

La aplicación utiliza Next.js App Router y organiza sus responsabilidades en diferentes áreas:

- **Presentación:** páginas, componentes y paneles de administración.
- **Lógica de negocio:** Server Actions, Route Handlers y servicios.
- **Persistencia:** PostgreSQL mediante Supabase.
- **Automatización:** servicios especializados y tareas programadas con Vercel Cron.
- **Integraciones:** servicios externos para IA, correo y mensajería.

Una parte importante del procesamiento de vacunaciones se resuelve mediante funciones RPC en PostgreSQL, permitiendo actualizar el turno, registrar la aplicación y descontar el inventario dentro de una operación transaccional.

## 🗂️ Estructura del proyecto

```text
Salita-Feliz/
├── app/
│   ├── actions/          # Acciones del servidor
│   ├── api/              # Endpoints y procesos automatizados
│   ├── dashboard/        # Panel de administración
│   ├── login/            # Autenticación
│   └── verificar/        # Verificación pública del carnet QR
├── components/           # Componentes de interfaz
├── contexts/             # Contextos de aplicación
├── hooks/                # Hooks reutilizables
├── lib/                  # Utilidades, autenticación y base de datos
├── services/              # Servicios de negocio e IA
├── scripts/               # Migraciones SQL
├── types/                 # Tipos TypeScript
├── tests/                 # Auditoría Lighthouse
├── public/                # Recursos estáticos
├── package.json
└── vercel.json            # Configuración de tareas programadas
```

## ⚙️ Configuración y ejecución local

### Requisitos previos

- Node.js compatible con Next.js 16.
- npm o pnpm.
- Proyecto propio de Supabase configurado.

### Instalación

```bash
git clone https://github.com/AlexandraMolina1993/Salita-Feliz.git

cd Salita-Feliz

npm install
```

### Variables de entorno

Crear un archivo `.env.local` en la raíz del proyecto.

La configuración requiere variables para Supabase y, según las funcionalidades que se deseen habilitar, credenciales para servicios de mensajería, correo e inteligencia artificial.

**Importante:** utilizar credenciales propias. Nunca publicar archivos `.env.local`, claves privadas ni tokens en GitHub.

La configuración completa de Supabase requiere preparar las tablas, relaciones, funciones RPC, migraciones y servicios de almacenamiento utilizados por la aplicación. Consultar los scripts SQL del directorio `scripts/` antes de ejecutar el proyecto.

### Iniciar en desarrollo

```bash
npm run dev
```

Abrir en el navegador:

```text
http://localhost:3000
```

### Compilar para producción

```bash
npm run build
npm run start
```

## 🔐 Seguridad

La aplicación incorpora autenticación mediante Supabase Auth, controles de autorización administrativa en operaciones del servidor y validación de los procesos programados mediante un secreto de ejecución.

Las credenciales administrativas se utilizan exclusivamente en el servidor.

## 🎯 Objetivos de aprendizaje y desarrollo

Este proyecto permitió aplicar y profundizar conocimientos en:

- Desarrollo de aplicaciones web Full Stack.
- Diseño e implementación de bases de datos relacionales.
- Desarrollo de APIs y lógica de servidor.
- Integración de servicios externos.
- Automatización de procesos.
- Integración de inteligencia artificial.
- Gestión transaccional de información.
- Generación de reportes y visualización de datos.
- Despliegue de aplicaciones web.

## 👩‍💻 Autora

**Alexandra Gabriela Molina**

Desarrollo de Software | Full Stack Developer

- 🌐 [Portfolio profesional](https://alexandra-portfolio-roan.vercel.app/)
- 💼 [LinkedIn](https://www.linkedin.com/in/alexandramolina1993/)
- 🐙 [GitHub](https://github.com/AlexandraMolina1993)

---

*Salita Feliz es un proyecto de desarrollo individual con fines de demostración y aplicación práctica de conocimientos de desarrollo de software.*
