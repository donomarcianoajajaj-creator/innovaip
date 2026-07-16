# CLAUDE.md — innovaIP

Proyecto web para recolectar historias de discriminación por origen geográfico, que luego se narran en un teatro de marionetas.

## Estructura

```
innovaIP/
├── innovaIP-back/   # API Django REST
└── innovaIP-front/  # SPA React + Vite
```

---

## Backend (`innovaIP-back`)

**Stack**: Python 3.12 · Django 6 · Django REST Framework · SQLite (dev) · PostgreSQL (prod) · Token Auth · WhiteNoise · django-cors-headers

### Comandos

> **Importante**: `python manage.py runserver` debe ejecutarlo el desarrollador manualmente. Claude nunca lo ejecuta.

```bash
cd innovaIP-back
# Activar entorno virtual primero:
.\venv\Scripts\activate          # Windows
source venv/bin/activate         # Mac/Linux

# npm run dev            ← correr manualmente en http://localhost:8000
python manage.py makemigrations
python manage.py migrate
python manage.py runserver       # ← correr manualmente
python create_superuser.py       # crea usuario 'moderador' si no existe
```

### Variables de entorno

Requiere `.env` en la raíz de `innovaIP-back/` (ver `.env.example`):
```
SECRET_KEY=...
DEBUG=True
ALLOWED_HOSTS=localhost,127.0.0.1
DATABASE_URL=postgresql://...   # Solo en producción (Railway)
CORS_ALLOWED_ORIGINS=https://tu-frontend.vercel.app  # Solo en producción
```

### Arquitectura

Entry point: `manage.py` → `config/settings.py` → apps montadas en `config/urls.py`.

App principal: `historias/` con estructura plana:
- `models.py` → modelo `Historia`
- `serializers.py` → 3 serializers
- `views.py` → 5 vistas (class-based)
- `urls.py` → rutas bajo `/api/`
- `admin.py` → panel Django Admin

**Autenticación**: DRF `TokenAuthentication`. Moderadores obtienen token via login. Token se envía como header `Authorization: Token <token>`. Solo usuarios con `is_staff=True` pueden autenticarse como moderadores.

**Roles**:
- Público: puede enviar historias sin cuenta
- Moderador (`is_staff=True`): puede ver y cambiar estado de historias
- Superuser (admin): accede a `/admin/` para promover cuentas a moderador

### API Endpoints

| Método | Ruta | Auth | Descripción |
|--------|------|------|-------------|
| POST | `/api/historias/enviar/` | Ninguna | Enviar historia pública |
| GET | `/api/historias/` | Token | Listar historias (filtrar por `?estado=`) |
| PATCH | `/api/historias/<id>/estado/` | Token | Cambiar estado de historia |
| POST | `/api/auth/registro/` | Ninguna | Registrarse como candidato a moderador |
| POST | `/api/auth/login/` | Ninguna | Login → devuelve `{token, username}` |
| POST | `/api/auth/logout/` | Token | Cierra sesión (borra token) |

### Modelo Historia

```
nombre        CharField  optional  Nombre del narrador
lugar_origen  CharField  required  Lugar de donde viene
historia      TextField  required  Texto de la experiencia
personajes    CharField  required  Personajes (1-2 palabras cada uno)
estado        CharField  required  pendiente | aprobada | usada | rechazada
fecha_envio   DateTime   auto      Se genera automáticamente
```

### Estado de moderadores

- Registro crea cuenta con `is_staff=False` (no puede loguearse al panel)
- Superuser va a `/admin/` → Users → activa `is_staff=True` para promover
- Solo `is_staff=True` puede obtener token y acceder a endpoints protegidos

---

## Frontend (`innovaIP-front`)

**Stack**: React 19 · Vite 8 · React Router 7 · Tailwind CSS 4

### Comandos

> **Importante**: `npm run dev` debe ejecutarlo el desarrollador manualmente. Claude nunca lo ejecuta.

```bash
cd innovaIP-front
npm install
# npm run dev     ← correr manualmente en http://localhost:5173
npm run build     # Build de producción → dist/
npm run preview   # Vista previa del build
```

### Arquitectura (planificada)

Entry: `src/main.jsx` → `RouterProvider` con rutas definidas en `src/router/index.jsx`

**Rutas**:
- `/` → `FormularioPage` — formulario público para enviar historia
- `/moderador/login` → `LoginPage` — login de moderadores
- `/moderador/historias` → `HistoriasPage` — panel con filtros (todos/pendientes/aprobadas/usadas/rechazadas)

**Estructura de carpetas**:
```
src/
├── pages/        # Páginas por ruta
├── components/   # Componentes reutilizables
├── services/     # Llamadas a la API (único lugar con fetch)
└── router/       # Definición de rutas
```

**Token**: se guarda en `localStorage` como `innovaip_token`. Se envía en cada request protegido como `Authorization: Token <valor>`.

**API base URL**: `http://localhost:8000` en dev. Configurar con variable de entorno `VITE_API_URL` para producción.

---

## Cómo se comunican

- Frontend llama directamente al backend en `http://localhost:8000`
- Backend permite CORS desde `http://localhost:5173` (dev) y dominio Vercel (prod)
- Sin proxy en Vite — requests van directo al backend

---

## Agregar una nueva feature

1. **Backend primero**: modelo → serializer → view → url → migrar
2. **Frontend segundo**: agregar llamada en `services/` → hook o estado en page → componente UI

Mantener lógica de negocio en `views.py` (backend) y fetch calls en `services/` (frontend). Los componentes no hacen fetch directamente.

---

## Pendientes

- [ ] Endpoint `POST /api/auth/registro/` (candidato a moderador)
- [ ] Todas las páginas del frontend
- [ ] Variables de entorno en Vercel (`VITE_API_URL`)
- [ ] Deploy: Railway (backend) + Vercel (frontend)
