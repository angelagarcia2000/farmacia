# API Farmacia

Proyecto API REST con Django y Django REST Framework para autenticacion con JWT,
listado de productos y manejo de carrito por usuario.

## Stack
- Python 3.12
- Django 6.0.1
- Django REST Framework 3.16.1
- SimpleJWT 5.5.1
- django-cors-headers 4.9.0
- PostgreSQL (psycopg2-binary 2.9.11)

## Funcionalidad implementada
- Registro de usuarios sin roles (username, email, password).
- Login con JWT (access y refresh).
- Listado de productos.
- Carrito por usuario autenticado (listar y crear items).
- Admin de Django con Product y Cart.
- CORS habilitado para cualquier origen.
- Migraciones iniciales para Product y Cart.

## Estructura relevante
- `api_farmacia/settings.py`: configuracion del proyecto, apps instaladas, JWT, DB.
- `api_farmacia/urls.py`: rutas de la API y home.
- `app/models.py`: modelos Product y Cart.
- `app/serializers.py`: serializers para registro, productos y carrito.
- `app/views.py`: endpoints de registro, login, productos y carrito.
- `app/permissions.py`: permisos por grupo (ADMIN, CLIENTE) disponibles pero no usados.
- `app/admin.py`: registro de Product y Cart en el admin.

## Modelos
Product
- name: CharField(100)
- price: Decimal(8,2)
- stock: Integer
- image: URL (opcional)

Cart
- user: FK a User
- product: FK a Product
- quantity: Integer (default 1)

## Endpoints
Base: `http://localhost:8000/`

- `GET /`  
  Respuesta de estado.
- `POST /register/`  
  Registro de usuario.
- `POST /login/`  
  Login y entrega de tokens JWT.
- `POST /token/refresh/`  
  Refresh del token.
- `GET /products/`  
  Lista de productos (publico).
- `GET /cart/`  
  Lista items del carrito del usuario autenticado.
- `POST /cart/`  
  Crea item en el carrito del usuario autenticado.

Autenticacion para endpoints protegidos:
- Header `Authorization: Bearer <access_token>`

## Configuracion de base de datos
En `api_farmacia/settings.py` se usa PostgreSQL con:
- DB: `app_farmacia`
- USER: `farmacia_user`
- HOST: `localhost`
- PORT: `5432`

Nota: la clave y credenciales estan en claro en el repositorio. Se recomienda
mover `SECRET_KEY` y DB creds a variables de entorno.

## Instalacion y uso
1. Crear y activar un entorno virtual.
2. Instalar dependencias:
   - `pip install django djangorestframework djangorestframework-simplejwt django-cors-headers psycopg2-binary`
3. Configurar PostgreSQL y la DB `app_farmacia`.
4. Migraciones:
   - `python manage.py migrate`
5. Ejecutar servidor:
   - `python manage.py runserver`

## Notas
- `app/permissions.py` define permisos por grupos (ADMIN, CLIENTE), pero no se
  aplican en las vistas actuales.
- `CORS_ALLOW_ALL_ORIGINS = True` habilita CORS a todos los origenes.
