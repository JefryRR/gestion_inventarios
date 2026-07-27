GESTION DE CONTROL DEL INVENTARIO (INVEX) 

Sistema de registro y control de inventarios, diseñado para granjas que requieren su información organizada en tiempo real de sus ventas, consumo e ingreso de productos, insumos y el bienestar animal. 

DESCRIPCION GENERAL 

Invex es un sitio web diseñado para la administración eficiente de las granjas con múltiples módulos que permiten visualizar el estado de las ventas, perdidas de productos de la granja e insumos, notificarle al usuario desde el sitio web cuales son los próximos a vencerse, en caso de estar vencidos se registran automáticamente en pérdidas. Puede descontar y reintegrar los productos e insumos para evitar que el usuario deba realizar operaciones o modificar registros.  Facilita la generación y vista de informes, filtrar por fechas; Cada módulo tiene una función importante para cada usuario según sus funcione que desempeñe en la granja. 

Arquitectura del Sistema 

Backend 

API RESTful construida con FastAPI y Python 3.13, implementando una arquitectura modular basada en microservicios. 

Tecnologías principales: 

FastAPI para endpoints REST 

SQLAlchemy como ORM 

MySQL/MariaDB como base de datos 

JWT para autenticación y autorización 

Uvicorn/Gunicorn para servidor ASGI 

 

 

 

 

 

 

 

 

Estructura modular: 

BACKEND/ 
├── main.py                 # Punto de entrada de la aplicación 
├── core/ 
│   ├── config.py          # Configuración general y variables de entorno 
│   ├── database.py        # Conexión a base de datos 
│   └── email. py           # Servicios de correo electrónico 
├── app/ 
│   ├── router/            # Endpoints REST organizados por módulo 
│   ├── crud/              # Lógica de acceso a datos 
│   ├── schemas/           # Modelos Pydantic para validación 
│   └── models/            # Modelos SQLAlchemy 
└── services/              # Microservicio especializado 
│ ├── email.py 

└── utils/              # Microservicio para exportar archivos 
    ├── exportar_reportes.py  

 

FRONTEND: 

Interfaz diseñada para computadores con tecnologías web modernas. 

 

Tecnologías principales: 

React 18 (create-react-app) 

TypeScript 

Tailwind CSS 

Caracteristicas: 

Single Page Application (SPA) con carga dinámica de contenido 

Sistema de permisos basado en roles 

Panel de control con métricas en tiempo real 

 

Módulos principales: 

Gestión de Usuarios y Seguridad: 

Sistema de autenticación con JWT. 

Gestión de roles y permisos granulares (SuperAdmin, Administrador, Supervisor, Operario). 

Recuperación de contraseña mediante correo electrónico. 

Control de acceso basado en módulos y acciones. 

 

 Infraestructura y Monitoreo 

lotes granja y lotes producción: 

Registro de lotes de la granja con geolocalización (latitud/longitud) 

Gestión de galpones con capacidad y estado 

Control de ocupación por instalación 

 

GESTION DE INVENTARIOS:  

Inventario de producción: 

Registro de los productos recolectados. 

Clasificación por tipo de producto y lote proveniente 

Gestión de informes por producto (ingresos y salidas). 

 

Inventario insumos: 

Registro de productos comprados con factura. 

Clasificación por tipo de insumo. 

Gestión de informes por insumo. 

 

Inventario perdidas: 

Registro de productos o insumos que no se pueden vender o usar. 

Registro automático de los productos vencidos a la fecha actual. 

 

GESTION OPERATIVA: 

Alimentos: 

Catálogo de tipos de alimento 

Registro de consumo por galpón 

Seguimiento de inventario de alimento 

 

Ventas e historial 

Ventas producción: 

Registro de ventas de producción por cliente. 

Validación de productos disponibles. 

Estado de venta por si el cliente decide separar el producto 

 

Historial de producción: 

Registro de todas las ventas realizadas por cliente. 

 

Ventas platos: 

Registro de los desayunos, almuerzos o refrigerios vendidos. 

 

 

 Dashboard Analítico 

Panel de control con visualizaciones en tiempo real: 

Gráficos de ventas mensuales. 

Comparativo grafico de ventas vs perdidas por año, discriminadas por mes. 

Registro de las ventas más recientes. 

 

Sistema de Permisos 

El sistema implementa un modelo de permisos basado en roles con cuatro niveles: 

SuperAdmin 

Acceso total al sistema 

Gestión de todos los módulos 

Administración de usuarios y roles 

 

Administrador 

Acceso completo excepto gestión de SuperAdmins 

CRUD completo en todos los módulos operativos 

 

Supervisor 

Acceso a algunos módulos específicos 

Permisos de creación y edición (sin eliminación) en inventarios y solicitudes. 

 

Operario 

 

PENDIENTE 

 

Configuración del Entorno 

Requisitos del Sistema 

Backend: 

Python 3.11 o superior 

MySQL 5.7+ o MariaDB 10.3+ 

Servidor SMTP para correos 

 

Frontend: 

Navegador web moderno (Chrome, Firefox, Safari, Edge) 

Servidor web (Apache, Nginx) o servidor local 

 

 

Variables de Entorno 

Crear archivo .env en el directorio BACKEND/: 

  

# Base de datos 

DB_HOST=localhost 

DB_PORT=3306 

DB_USER=usuario_bd 

DB_PASSWORD=contraseña_bd 

DB_NAME=avisena 

  

# JWT 

JWT_SECRET=clave_secreta_segura 

JWT_ALGORITHM=HS256 

JWT_ACCESS_TOKEN_EXPIRE_MINUTES=60 

  

# Email 

GMAIL_USER=correobase@gmail.com 

GMAIL_APP_PASSWORD=contraseña del api 

 

  

# Frontend 

FRONTEND_URL=https://front_proyecto.com 

 

Instalación 

 Backend: 

cd backend 

pip install -r requirements.txt 

uvicorn main:app --reload 

 
 Frontend: 

cd frontend 

npm install 

npm install react-day-picker date-fns 

npm run dev 

 

API Endpoints Principales 

Autenticación 

POST /access/login - Iniciar sesión 

POST /access/reset-password - Recuperar contraseña 

POST /access/ forgot-password - Verificar correo de recuperación 

 

Usuarios 

GET /users/all-except-admins - Listar usuarios 

POST /users/create - Crear usuario 

PUT /users/by-id/{user_id} - Actualizar usuario 

PUT /users/by-id/{user_id}/status - Cambiar estado 

 

Inventario producción 

POST/inv_produccion/crear - Registrar la producción del lote 

GET /inv_produccion/all/produccion - Listar los insumos registrados 

PUT //inv_produccion/update/{produccion_id} - Actualizar insumo 

PUT /users/by-id/{user_id}/status - Cambiar estado 

 

Inventario insumos 

POST//inv_insumos/crear - Registrar el insumo adquirido 

GET /inv_insumos/all_insumos - Listar la producción registrada 

PUT //inv_insumos/update_by_id/{produccion_id} - Actualizar producción 

GET/ inv_insumos/factura_by_id /{id_insumo} - obtener la factura del insumo 

 

Para documentación completa de la API: http://localhost:8000/docs (Swagger UI) 

 

Seguridad 

Autenticación mediante tokens JWT 

Contraseñas hasheadas con bcrypt 

Validación de permisos a nivel de endpoint 

Protección CORS configurada 

Sanitización de entradas 

Recuperación segura de contraseñas con códigos de 9 dígitos 

 

Créditos 

Plantilla Frontend: TailAdmin React licencia libre por Pimjo 

Framework Backend: FastAPI 

Equipo de Desarrollo: Jeferson Rios y Luisa Sanches del programa ADSO 2925889 

Módulo de inventario de producción: 

 
