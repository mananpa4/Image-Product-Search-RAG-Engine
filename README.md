# Image Product Search RAG Engine

Workspace de investigacion y desarrollo para busqueda visual de productos, recomendaciones por similitud y RAG multimodal aplicado a e-commerce.

El proyecto principal del repositorio es `store-main`: una aplicacion full-stack tipo MERN que combina una tienda React, una API Express, MongoDB, Milvus, embeddings locales con Transformers y un LLM local via Ollama/Gemma para mejorar la busqueda de productos por texto e imagen.

## Estado del repositorio

Este repositorio agrupa varias implementaciones y referencias de busqueda visual/vectorial. No es un monorepo con un unico comando de build en la raiz.

- `store-main` es la aplicacion principal y la ruta recomendada para desarrollo.
- Los demas directorios son prototipos, investigaciones o fuentes externas usadas como referencia.
- Algunas funcionalidades estan en estado prototipo, especialmente autenticacion, chat, prototipos Python y artefactos de modelos/datasets.

## Caracteristicas principales

- Busqueda semantica de productos por texto.
- Busqueda por imagen usando caption generado por LLM y recuperacion RAG.
- Catalogo de productos en MongoDB.
- Embeddings y busqueda vectorial con Milvus.
- Procesamiento multimodal con Ollama/Gemma y `@xenova/transformers`.
- Cliente web React/Vite con busqueda, tarjetas de producto y vistas de usuario.
- Scripts para cargar productos desde CSV hacia MongoDB y Milvus.
- Prototipos adicionales con Weaviate, Pinecone, Streamlit, TensorFlow y PyTorch.

## Arquitectura principal

```text
store-main/
|-- client/
|   |-- React 18 + Vite + TypeScript
|   |-- Material UI + Tailwind/shadcn
|   |-- Busqueda por texto e imagen
|   |-- Rutas de tienda, chat, login, signup y perfil
|
|-- server/
|   |-- Express + Node.js
|   |-- MongoDB + Mongoose
|   |-- Milvus Node SDK
|   |-- Ollama/Gemma
|   |-- Transformers + Sharp
|   |-- Scripts de migracion de productos
```

Flujo simplificado:

```text
Usuario
  -> React client
  -> Express API
  -> MongoDB para datos de producto
  -> Milvus para busqueda vectorial
  -> Ollama/Gemma para captions y expansion de consulta
```

## Estructura del repositorio

```text
.
|-- store-main/        Aplicacion principal RAG/e-commerce
|-- similarity-search-weaviate-master/
|                      Prototipo Streamlit + Weaviate + multi2vec-clip
|-- jumia-visual-search-engine-master/
|                      Prototipo Streamlit + PyTorch/EfficientNet + Pinecone
|-- Reverse-image-search-main/
|                      Prototipo Streamlit + TensorFlow/ResNet50
|-- Reverse-Image-Search-Fashion-Apparel-Recommendation-System-main/
|                      Prototipo de recomendacion fashion con ResNet50
|-- Deeplearning_Image_Similarity-master/
|                      Servidor legacy Flask + TensorFlow/Inception
|-- milvus-master/     Fuente completa de Milvus
|-- zvec-main/         Fuente completa de Zvec
|-- CLAUDE.md          Guia estable para sesiones de Claude Code
|-- CLAUDE_CONTEXT.md  Memoria viva del estado del proyecto
```

## Stack tecnologico

### Aplicacion principal

- Frontend: React 18, Vite, TypeScript, React Router, Material UI, Tailwind CSS, shadcn/ui, Axios.
- Backend: Node.js, Express, CommonJS, Mongoose, Helmet, CORS, Morgan, rate limiting.
- Datos: MongoDB.
- Vector DB: Milvus standalone.
- IA/ML: Ollama, Gemma, `@xenova/transformers`, Sharp.
- Infraestructura local: Docker Compose, etcd, MinIO.

### Prototipos incluidos

- Streamlit.
- Weaviate `multi2vec-clip`.
- Pinecone.
- TensorFlow/Keras ResNet50 e Inception.
- PyTorch/EfficientNet.
- sklearn nearest neighbors.

## Requisitos

Para ejecutar la aplicacion principal:

- Node.js y npm.
- Docker y Docker Compose.
- MongoDB accesible localmente o por red.
- Ollama instalado y corriendo.
- Modelo Ollama compatible, por defecto `gemma3:12b`.

Opcional para prototipos:

- Python 3.x.
- Dependencias especificas de cada subproyecto.
- Datasets, modelos o archivos pickle requeridos por cada prototipo.

## Configuracion rapida

### 1. Clonar el repositorio

```bash
git clone <repository-url>
cd Image-Product-Search-RAG-Engine
```

### 2. Configurar backend

```bash
cd store-main/server
npm install
```

Crear un archivo `.env` en `store-main/server`:

```env
PORT=4001
MONGODB_URI=mongodb://localhost:27017/store
OLLAMA_URL=http://localhost:11434
OLLAMA_MODEL=gemma3:12b
MILVUS_ADDRESS=localhost:19530
MILVUS_COLLECTION=multimodal_collection_pwllm
IMAGE_STORAGE_PATH=./uploads
MAX_IMAGE_SIZE=5242880
BATCH_START=0
BATCH_SIZE=1000
PROCESSING_DELAY_MS=1000
PROCESSING_CONCURRENCY=3
```

Levantar Milvus:

```bash
npm run infra:up
```

Verificar Ollama:

```bash
ollama pull gemma3:12b
curl http://localhost:11434/api/tags
```

Ejecutar el backend:

```bash
npm run dev
```

El backend expone por defecto:

```text
http://localhost:4001
```

Health check:

```bash
curl http://localhost:4001/health
```

### 3. Configurar frontend

En otra terminal:

```bash
cd store-main/client
npm install
```

Crear `.env.development` o `.env`:

```env
VITE_API_URL=http://localhost:4001/api
```

Ejecutar el cliente:

```bash
npm run dev
```

El cliente Vite usa por defecto:

```text
http://localhost:8080
```

### 4. Cargar datos de ejemplo

Con MongoDB, Milvus y Ollama activos:

```bash
cd store-main/server
npm run migrate:reset-and-up
```

El script usa `store-main/server/scripts/data-generators/products/products-light.csv`.

Para procesar menos datos durante pruebas, ajustar:

```env
BATCH_START=0
BATCH_SIZE=10
```

## Comandos utiles

### Cliente

```bash
cd store-main/client
npm run dev
npm run build
npm run lint
npm run preview
```

### Backend

```bash
cd store-main/server
npm run dev
npm start
npm run infra:up
npm run infra:down
npm run migrate:up
npm run migrate:reset
npm run migrate:reset-and-up
```

Nota: `store-main/server` no tiene pruebas automatizadas configuradas todavia; el script `npm test` es un placeholder.

## API principal

Base URL local:

```text
http://localhost:4001
```

Endpoints:

```text
GET  /health
GET  /api/products
GET  /api/products/search?keyword=<query>
POST /api/products/image-search
GET  /api/products/:id
GET  /api/products/category/:category
```

Ejemplo de busqueda por texto:

```bash
curl "http://localhost:4001/api/products/search?keyword=black%20shoes"
```

Ejemplo de payload para busqueda por imagen:

```json
{
  "image": "data:image/jpeg;base64,..."
}
```

## Modelo de datos principal

Producto en MongoDB:

```text
sourceId
name
category
price
description
specification
image
productUrl
caption
rating.rate
rating.count
inStock
```

Coleccion Milvus por defecto:

```text
multimodal_collection_pwllm
```

Campos vectoriales:

```text
product_name_vector
image_vector
metadata
```

La dimension actual de embedding es `384`, basada en `Xenova/all-MiniLM-L6-v2`.

## Subproyectos de referencia

### `similarity-search-weaviate-master`

Prototipo de busqueda visual con Weaviate y `multi2vec-clip`.

```bash
cd similarity-search-weaviate-master
pip install -r requirements.txt
make setup
```

### `jumia-visual-search-engine-master`

Prototipo de busqueda visual para Jumia con PyTorch/EfficientNet y Pinecone.

```bash
cd jumia-visual-search-engine-master
pip install -r requirements.txt
python -m streamlit run app_streamlit/app.py
```

Requiere credenciales Pinecone y artefactos de modelo.

### `Reverse-image-search-main`

Prototipo Streamlit con TensorFlow/ResNet50 y artefactos pickle.

```bash
cd Reverse-image-search-main
streamlit run app.py
```

### `Reverse-Image-Search-Fashion-Apparel-Recommendation-System-main`

Prototipo de recomendacion fashion con ResNet50.

```bash
cd Reverse-Image-Search-Fashion-Apparel-Recommendation-System-main
streamlit run app.py
```

### `Deeplearning_Image_Similarity-master`

Implementacion legacy con Flask y TensorFlow/Inception.

```bash
cd Deeplearning_Image_Similarity-master
python server/image_vectorizer.py
python server/rest-server.py
```

Requiere versiones antiguas de dependencias y artefactos externos.

### `milvus-master` y `zvec-main`

Arboles fuente completos de bases vectoriales. Se conservan como referencia o investigacion. La aplicacion principal no importa estos arboles directamente.

## Limitaciones conocidas

- El cliente debe configurar `VITE_API_URL=http://localhost:4001/api`; algunos fallbacks del codigo apuntan a `localhost:3000`.
- La home del cliente puede iniciar sin productos hasta conectar/cargar datos correctamente.
- Auth y chat son prototipos mock.
- Algunos prototipos requieren datasets, modelos o archivos pickle no incluidos.
- La busqueda visual directa necesita validacion adicional del modelo de embeddings usado para imagenes.

Ver `CLAUDE_CONTEXT.md` para el estado tecnico vivo y la lista detallada de pendientes.

## Roadmap sugerido

- Consolidar `store-main` como aplicacion principal.
- Completar `.env.example` del backend.
- Corregir inconsistencias de puertos y carga inicial de productos.
- Agregar pruebas de backend, frontend y scripts de migracion.
- Validar o reemplazar el modelo de embeddings visuales.
- Decidir si los prototipos externos deben moverse a una carpeta `references/`.

## Licencia

El README original de `store-main` indica licencia MIT para la implementacion RAG/e-commerce. Los subproyectos importados pueden tener licencias propias; revisar cada directorio antes de reutilizar codigo o redistribuir artefactos.
