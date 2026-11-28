# EcoHarmony Park

Aplicación web para la compra de entradas de EcoHarmony Park. El proyecto incluye un frontend desarrollado con Next.js y un backend con Node.js y Express. El backend valida las compras y puede enviar una confirmación por correo electrónico.

## Tecnologías

- **Frontend:** Next.js, React y TypeScript
- **Backend:** Node.js y Express
- **Pruebas del backend:** Jest

## Requisitos

- Node.js y npm
- Una cuenta SMTP configurada si se quieren enviar correos de confirmación

## Instalación y ejecución

Abrí dos terminales en la carpeta raíz del proyecto.

### 1. Backend

Desde la raíz, instalá las dependencias y arrancá el servidor:

```bash
npm install
npm run start
```

El backend queda disponible en `http://localhost:3000`.

Para ejecutar las pruebas del backend:

```bash
npm test
```

### 2. Frontend

En la segunda terminal, instalá las dependencias y arrancá Next.js:

```bash
cd frontend
npm install --legacy-peer-deps
npm run dev
```

La aplicación queda disponible en <http://localhost:3001>.

El frontend usa `http://localhost:3000` como URL predeterminada para el backend. Para cambiarla, definí `NEXT_PUBLIC_API_URL` en `frontend/.env.local`.

## Configuración del correo

El backend lee la configuración SMTP desde `backend/.env`. Creá ese archivo localmente con tus propios datos:

```dotenv
PORT=3000
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=tu-correo@example.com
SMTP_PASS=tu-clave-de-aplicacion
```

No publiques ni compartas este archivo. Usá credenciales propias y mantenelas fuera de Git.

## API

El endpoint para procesar una compra es:

```http
POST /api/comprar-entrada
Content-Type: application/json
```

Ejemplo de cuerpo:

```json
{
  "fecha_evento": "2030-01-15",
  "cantidad_entradas": 2,
  "edad_comprador": [30, 10],
  "tipo_entrada": ["Regular", "VIP"],
  "forma_pago": "mercado pago",
  "email_usuario": "visitante@example.com"
}
```

La respuesta informa si la compra se procesó, el código de entrada y el total. El envío del correo de confirmación depende de la configuración SMTP.

## Estructura

```text
.
├── backend/       # API, validaciones, correo y pruebas
└── frontend/      # Aplicación web Next.js
```
