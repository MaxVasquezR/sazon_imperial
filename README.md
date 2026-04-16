# Sazón Imperial

Proyecto en **React + Vite** con 2 flujos:
- **Cliente**: inicio, login, registro y confirmación.
- **Administrador**: login y panel (dashboard, cuentas, reservas, calendario y perfil del local).

## Requisitos
- Node.js (recomendado \(>= 20\))
- npm

## Instalación

```bash
npm install
```

## Ejecutar en desarrollo

```bash
npm run dev
```

Luego abre la URL que aparece en la consola (por ejemplo `http://localhost:5174/`).

## Credenciales de prueba

Las credenciales son simuladas y sirven solo para probar la navegación del proyecto.

### Administrador
- **Usuario**: `admin`
- **Clave**: `123456`

### Cliente
- **Correo**: `cliente@sazon.com`
- **Clave**: `123456`

## Rutas principales

### Cliente
- `/` (Inicio)
- `/login`
- `/register`
- `/confirmacion`

### Administrador
- `/admin/login`
- `/admin/dashboard`
- `/admin/cuentas`
- `/admin/reservas`
- `/admin/calendario`
- `/admin/perfil`

## Comandos útiles

```bash
npm run dev
npm run build
npm run preview
```

FIGMA: 
https://www.figma.com/design/qaeyFzkXs69dFA9jseMZeb/Sazon-Imperial?node-id=0-1&m=dev&t=1MjUZhW930wLgXsj-1
