# ReviewAI API

API REST de reseñas de productos con análisis de sentimiento usando IA.

## Características

✅ CRUD completo de reseñas  
✅ Integración con Supabase  
✅ Análisis de sentimiento con IA (OpenRouter)  
✅ Documentación automática con FastAPI  
✅ Variables de entorno  
✅ Estructura modular

## Tecnologías

- FastAPI
- Supabase
- OpenRouter (IA)
- Python
- Pydantic

## Instalación

1. Clona el repositorio:

```bash
git clone https://github.com/tuusuario/reviewai-api.git
```

2. Entra al directorio:

```bash
cd reviewai-api
```

3. Crea y activa el entorno virtual:

```bash
python -m venv venv
```

Windows:

```bash
venv\Scripts\activate
```

Linux / Mac:

```bash
source venv/bin/activate
```

4. Instala las dependencias:

```bash
pip install -r requirements.txt
```

5. Crea un archivo `.env` y agrega las claves.

6. Ejecuta el servidor:

```bash
uvicorn main:app --reload
```

## Variables de entorno

Copia el archivo `.env.example` y renómbralo como `.env`.

```env
SUPABASE_URL=tu_url
SUPABASE_KEY=tu_key
OPENROUTER_API_KEY=tu_api_key
```

## Endpoints principales

| Método | Endpoint | Descripción |
|---------|----------|------------|
| GET | /reviews | Listar todas las reseñas |
| GET | /reviews/{id} | Obtener una reseña por ID |
| POST | /reviews | Crear una nueva reseña |
| PUT | /reviews/{id} | Actualizar una reseña |
| DELETE | /reviews/{id} | Eliminar una reseña |
| POST | /review/analyze | Analizar sentimiento de un comentario |

## Pruebas de la API

Las siguientes capturas muestran pruebas realizadas en la API:

- Prueba válida 1: Crear reseña
- Prueba válida 2: Analizar sentimiento
- Prueba inválida: Datos incorrectos


