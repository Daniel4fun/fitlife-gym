# Proyecto FitLife Gym - Aplicación Web de Reserva de Clases

## Descripción General
FitLife Gym es una aplicación web diseñada para facilitar la reserva de clases y entrenamientos en un gimnasio. Permite a los clientes reservar clases online, a entrenadores gestionar su disponibilidad, y a administradores visualizar reportes de reservas.

## Tecnologías Utilizadas
- **Frontend**: Angular 19+ (Standalone Components)
- **Estilos**: SCSS
- **Gestión de Rutas**: Angular Router
- **Formularios**: Angular Forms (FormsModule)

## Estructura del Proyecto

### Componentes Implementados

#### Sprint 1: Configuración Base
- **LoginComponent**: Página de inicio de sesión
- **RegisterComponent**: Página de registro de nuevos usuarios

#### Sprint 2: Funcionalidades de Reserva
- **CalendarComponent**: Visualización de clases disponibles
- **BookingComponent**: Formulario para realizar reservas

#### Sprint 3: Gestión de Entrenadores
- **TrainerPanelComponent**: Panel para que entrenadores actualicen sus cupos

#### Sprint 4: Reportes y Administración
- **AdminDashboardComponent**: Panel administrativo con reportes y estadísticas

## Rutas Disponibles

| Ruta | Componente | Descripción |
|------|-----------|-------------|
| `/` | RedirectTo /login | Redirección a login |
| `/login` | LoginComponent | Página de inicio de sesión |
| `/register` | RegisterComponent | Página de registro |
| `/calendar` | CalendarComponent | Calendario de clases |
| `/booking` | BookingComponent | Formulario de reserva |
| `/trainer-panel` | TrainerPanelComponent | Panel de entrenadores |
| `/admin-dashboard` | AdminDashboardComponent | Panel administrativo |

## Funcionalidades Principales

### 1. Autenticación y Registro
- Formularios con validación de campos
- Navegación entre login y registro
- Redirección automática al calendario tras login

### 2. Gestión de Clases
- Visualización de clases en formato tabla
- Información: Fecha, hora, nombre de clase, entrenador, cupos disponibles
- Datos de ejemplo con clases reales

### 3. Reserva de Clases
- Formulario con validación (nombre, email, teléfono)
- Selección de clase desde parámetros de ruta
- Simulación de envío de email de confirmación
- Reducción de cupos al reservar

### 4. Panel de Entrenadores
- Visualización de clases asignadas
- Actualización de cupos en tiempo real
- Validaciones para cupos no negativos

### 5. Panel Administrativo
- **Reportes de Reservas**: Selecciona semana y visualiza reportes
- **Estadísticas Generales**: Total de reservas, clases, entrenadores
- **Tasa de Ocupación**: Muestra el porcentaje de ocupación por clase

## Datos de Ejemplo

### Clases Disponibles
1. **Yoga** - Ana López - 10:00 - 10 cupos
2. **Spinning** - Carlos Ruiz - 12:00 - 5 cupos
3. **Pilates** - María García - 09:00 - 8 cupos
4. **CrossFit** - Pedro Martínez - 15:00 - 0 cupos (lleno)

### Entrenadores
- Ana López (Yoga)
- Carlos Ruiz (Spinning)
- María García (Pilates)
- Pedro Martínez (CrossFit)

## Cómo Ejecutar la Aplicación

### Requisitos Previos
- Node.js 24.15.0 o superior
- npm 10.x o superior

### Pasos de Instalación
1. Navega a la carpeta del proyecto:
   ```bash
   cd "c:\Users\user\Desktop\FitLife Gym\fitlife-gym"
   ```

2. Instala las dependencias:
   ```bash
   npm install
   ```

3. Inicia el servidor de desarrollo:
   ```bash
   ng serve --open
   ```

4. La aplicación se abrirá en `http://localhost:4200` (o un puerto alternativo si está ocupado)

## Flujo de Usuario Principal

1. **Login**: Usuario ingresa credenciales (cualquier email/contraseña válida)
2. **Calendario**: Visualiza clases disponibles
3. **Reserva**: Selecciona una clase y completa el formulario
4. **Confirmación**: Recibe mensaje de éxito y email simulado
5. **Panel Entrenador**: Acceso opcional para gestionar cupos
6. **Admin**: Reportes y estadísticas del gimnasio

## Validaciones Implementadas

### Formulario de Login
- Email requerido
- Contraseña requerida
- Botón deshabilitado si hay campos vacíos

### Formulario de Registro
- Nombre requerido
- Email requerido
- Contraseña requerida
- Confirmación de contraseña coincide con contraseña
- Botón deshabilitado si los datos no son válidos

### Formulario de Reserva
- Nombre completo requerido
- Email requerido
- Teléfono requerido
- Valida que haya cupos disponibles

## Estilos y Tema

- **Color Primario**: #007bff (Azul)
- **Color Secundario**: #28a745 (Verde)
- **Fondo**: #f4f4f4 (Gris claro)
- **Diseño**: Responsivo, adaptable a diferentes tamaños de pantalla

## Próximas Mejoras (Futuro)

1. **Backend Integration**: Conectar con API REST para persistencia de datos
2. **Base de Datos**: Implementar base de datos (MongoDB, PostgreSQL, etc.)
3. **Autenticación Real**: JWT, OAuth, etc.
4. **Notificaciones por Email**: Integración con servicios como SendGrid
5. **Paginación**: Para manejar grandes volúmenes de datos
6. **Gráficos**: Mostrar estadísticas en gráficos interactivos
7. **Mobile App**: Versión nativa para iOS y Android
8. **PWA**: Convertir a Progressive Web App
9. **Testing**: Implementar pruebas unitarias e integración (Jasmine, Karma)
10. **Deployment**: Desplegar en producción (Vercel, Netlify, Azure, AWS)

## Problemas Conocidos y Limitaciones

1. Los datos son estáticos (en memoria)
2. No hay persistencia real de datos
3. Email de confirmación es simulado
4. Autenticación es básica (sin backend real)
5. No hay recuperación de contraseña

## Contacto y Soporte

Para consultas o soporte, contactar al equipo de desarrollo de FitLife Gym.

---

**Versión**: 1.0
**Última actualización**: 21 de abril de 2026
**Estado**: Desarrollo completado - Listo para testing
