# CLAUDE.md

Guia permanente para Claude Code en este workspace.

## Regla critica de contexto

Antes de realizar cambios importantes, revisar siempre `CLAUDE_CONTEXT.md`. Ese archivo contiene el estado vivo del proyecto, decisiones recientes, problemas conocidos y proximos pasos. Despues de completar una tarea importante o tomar una decision tecnica relevante, actualizar `CLAUDE_CONTEXT.md` en la misma sesion.

## Vision del proyecto

Este repositorio es un workspace de investigacion y desarrollo para busqueda visual de productos, recomendaciones por similitud y RAG multimodal aplicado a e-commerce. No es un monorepo tradicional con un solo sistema de build en la raiz. La raiz agrupa varios proyectos/prototipos independientes, mas una aplicacion full-stack principal en `store-main`.

La aplicacion mas integrada es `store-main`, descrita en su README como "RAG-Enabled Visual Image Product Search". Combina:

- Cliente React/Vite para explorar productos, buscar por texto e imagen, y mostrar vistas de usuario.
- Backend Express/Node.js con API de productos.
- MongoDB para catalogo de productos.
- Milvus como base vectorial para embeddings de producto.
- `@xenova/transformers` para embeddings locales.
- Ollama/Gemma para expansion de consultas y captions de imagen.
- Docker Compose para levantar la infraestructura Milvus de desarrollo.

Los demas directorios son prototipos, repos fuente de motores vectoriales o referencias tecnicas para busqueda visual y bases vectoriales.

## Arquitectura del workspace

```text
.
|-- store-main/
|   |-- client/       React 18 + Vite + TypeScript + MUI + Tailwind/shadcn
|   |-- server/       Express + MongoDB/Mongoose + Milvus SDK + Ollama + Transformers
|-- similarity-search-weaviate-master/
|   |-- src/          Streamlit + Weaviate + multi2vec-clip prototype
|   |-- data/         Dataset/repo media placeholders
|-- jumia-visual-search-engine-master/
|   |-- app_streamlit/ Streamlit UI for Jumia product image search
|   |-- image_search_engine/ PyTorch/EfficientNet + Pinecone search code
|   |-- training/     Training/upsert utilities
|-- Reverse-image-search-main/
|   |-- app.py        Streamlit + TensorFlow/ResNet50 reverse image search
|-- Reverse-Image-Search-Fashion-Apparel-Recommendation-System-main/
|   |-- app.py        Streamlit recommender using ResNet50 + sklearn nearest neighbors
|   |-- main.py       Feature extraction script
|-- Deeplearning_Image_Similarity-master/
|   |-- server/       Legacy Flask + TensorFlow Inception image similarity server
|   |-- lib/          Search helpers and serialized neighbor data
|-- milvus-master/    Full upstream Milvus source tree: Go + C++ + Rust
|-- zvec-main/        Full upstream Zvec source tree: C++ vector DB + Python bindings
```

## Componentes principales

### `store-main/client`

Aplicacion React con Vite en TypeScript. Usa React Router para rutas, Material UI para gran parte de la UI, Tailwind/shadcn instalado para componentes reutilizables, y alias `@` hacia `src`.

Rutas principales:

- `/` - `Home`, buscador y grilla de productos.
- `/chat` - UI de chat de soporte.
- `/profile` - perfil de usuario.
- `/login`, `/signup`, `/forgot-password` - flujos de autenticacion simulados.
- `*` - `NotFound`.

Archivos clave:

- `store-main/client/src/App.tsx` - rutas, theme MUI y providers.
- `store-main/client/src/data/products.ts` - cliente API para productos, busqueda RAG e image search.
- `store-main/client/src/components/SearchBar.tsx` - busqueda por texto e imagen.
- `store-main/client/src/components/ProductCard.tsx` - tarjeta y modal de producto.
- `store-main/client/src/context/AuthContext.tsx` - autenticacion mock en memoria/localStorage.

### `store-main/server`

API Express con CommonJS. Conecta a MongoDB via Mongoose, expone rutas de productos, genera embeddings/captions y consulta Milvus.

Archivos clave:

- `store-main/server/index.js` - bootstrap Express, CORS, seguridad, rate limit, MongoDB, health check.
- `store-main/server/routes/products.js` - endpoints REST y logica de busqueda.
- `store-main/server/routes/product/schema.js` - schema Mongoose `Product`.
- `store-main/server/routes/product/MultimodalProcessor.js` - Ollama, embeddings, Milvus, captions, RAG search.
- `store-main/server/config/llm.js` - configuracion comun de LLM, Milvus y storage.
- `store-main/server/docker/docker-compose-milvus.yml` - Milvus standalone con etcd y MinIO.
- `store-main/server/scripts/data-generators/products/` - migracion CSV hacia MongoDB y Milvus.

Endpoints documentados:

- `GET /health`
- `GET /api/products`
- `GET /api/products/search?keyword=query`
- `POST /api/products/image-search`
- `GET /api/products/:id`
- `GET /api/products/category/:category`

### Prototipos Python de busqueda visual

Estos proyectos son referencias independientes. No asumir que estan integrados con `store-main` salvo que el codigo lo demuestre.

- `similarity-search-weaviate-master`: Streamlit + Weaviate + `multi2vec-clip`, pensado para buscar productos similares en un dataset de imagenes y descripciones.
- `jumia-visual-search-engine-master`: Streamlit + PyTorch/EfficientNet + Pinecone para busqueda visual de productos Jumia.
- `Reverse-image-search-main`: Streamlit + TensorFlow/Keras ResNet50 + sklearn nearest neighbors, con artefactos pickle.
- `Reverse-Image-Search-Fashion-Apparel-Recommendation-System-main`: Streamlit + TensorFlow/Keras ResNet50, scripts para extraer features y recomendar moda.
- `Deeplearning_Image_Similarity-master`: Flask legacy + TensorFlow 1/Inception, con UI REST y feature extraction.

### Motores vectoriales vendorizados o de referencia

- `milvus-master`: fuente completa de Milvus. El backend activo usa Milvus como servicio mediante `@zilliz/milvus2-sdk-node`; no compila ni importa este arbol local.
- `zvec-main`: fuente completa de Zvec, base vectorial embebida C++ con bindings Python. No hay integracion directa detectada desde `store-main`.

## Tecnologias detectadas

- Frontend: React 18, TypeScript, Vite, React Router, Material UI, Tailwind CSS, shadcn/ui, Radix UI, lucide-react, Axios, TanStack React Query.
- Backend Node: Express 4, CommonJS, MongoDB/Mongoose, Milvus Node SDK, Ollama HTTP API, `@xenova/transformers`, Sharp, Helmet, CORS, Morgan, rate limiting, dotenv.
- Infra: Docker Compose, Milvus standalone, etcd, MinIO, MongoDB externo/local, Ollama local.
- Python prototipos: Streamlit, Flask, TensorFlow/Keras, PyTorch, torchvision, timm, sklearn, Pinecone, Weaviate, PIL/Pillow, pandas, numpy.
- Vector engines: Milvus Go/C++/Rust; Zvec C++/Python bindings with CMake/scikit-build-core.

## Comandos de desarrollo

Ejecutar comandos desde el subdirectorio correspondiente. La raiz no define `package.json`, `pyproject.toml` ni Makefile global.

### Cliente principal

```bash
cd store-main/client
npm install
npm run dev
npm run build
npm run lint
npm run preview
```

Notas:

- Vite escucha en `8080` segun `vite.config.ts`.
- Configurar `VITE_API_URL`, normalmente `http://localhost:4001/api`, en `.env.development` o `.env`.
- Existe `store-main/client/.env.example`.

### Backend principal

```bash
cd store-main/server
npm install
npm run dev
npm start
```

Infraestructura Milvus local:

```bash
cd store-main/server
npm run infra:up
npm run infra:down
```

Migracion de productos:

```bash
cd store-main/server
npm run migrate:up
npm run migrate:reset
npm run migrate:reset-and-up
```

Health check:

```bash
curl http://localhost:4001/health
```

Variables esperadas por el backend:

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

Ollama:

```bash
ollama pull gemma3:12b
curl http://localhost:11434/api/tags
```

### Weaviate prototype

```bash
cd similarity-search-weaviate-master
pip install -r requirements.txt
make setup
make download
```

La app Streamlit del compose expone `http://localhost:8084`.

### Jumia prototype

```bash
cd jumia-visual-search-engine-master
pip install -r requirements.txt
python -m streamlit run app_streamlit/app.py
```

Requiere `.env` con Pinecone y artefactos de modelo.

### Reverse image search prototypes

```bash
cd Reverse-image-search-main
streamlit run app.py
```

```bash
cd Reverse-Image-Search-Fashion-Apparel-Recommendation-System-main
streamlit run app.py
python main.py
```

Estos prototipos requieren artefactos pickle/datasets que pueden no estar presentes.

### Legacy deep learning similarity

```bash
cd Deeplearning_Image_Similarity-master
python server/image_vectorizer.py
python server/rest-server.py
```

Este proyecto usa APIs legacy de TensorFlow/Flask/SciPy.

### Milvus source tree

Solo trabajar aqui cuando la tarea sea sobre Milvus upstream local, no para modificar la app principal.

```bash
cd milvus-master
make milvus
make verifiers
make unittest
go test -tags dynamic,test -gcflags="all=-N -l" -count=1 ./internal/querycoordv2/...
```

Respetar `milvus-master/CLAUDE.md` si se modifica ese arbol.

### Zvec source tree

Solo trabajar aqui cuando la tarea sea sobre Zvec local.

```bash
cd zvec-main
pip install -e ".[dev]"
pytest python/tests -v --tb=short
python -m build
cmake -S . -B build
cmake --build build
```

## Convenciones de codigo

### Frontend

- Componentes React funcionales.
- TypeScript con interfaces explicitas cuando sea practico.
- Nombres de componentes en PascalCase y variables/funciones en camelCase.
- Usar alias `@` para imports dentro de `src` cuando ya exista el patron.
- Mantener consistencia entre Material UI, Tailwind y shadcn; no introducir otro sistema visual sin necesidad.
- Variables publicas de Vite deben usar prefijo `VITE_`.

### Backend Node

- CommonJS (`require`, `module.exports`).
- Rutas bajo `store-main/server/routes`.
- Schemas Mongoose bajo `routes/product` siguiendo el patron actual.
- Configuracion compartida en `store-main/server/config`.
- Preferir errores consistentes con `AppError` y logging con el logger local existente.
- No hardcodear secretos, hosts privados ni claves; usar `.env` y ejemplos sanitizados.
- Mantener los limites de payload, CORS y rate limiting coherentes con frontend y README.

### Milvus y embeddings

- La coleccion principal por defecto es `multimodal_collection_pwllm`.
- Dimension de embedding actual: `384`, basada en `Xenova/all-MiniLM-L6-v2`.
- Campos Milvus actuales: `id`, `product_name_vector`, `image_vector`, `metadata`.
- Indices actuales: `IVF_FLAT` con `COSINE`.
- `metadata.productId` se guarda como string para cruzar con `Product.sourceId`.

### Datos y artefactos

- Evitar agregar datasets grandes, zips, embeddings generados, modelos y caches al control de versiones salvo solicitud explicita.
- Antes de tocar archivos binarios o generados (`*.pkl`, modelos, datasets, protos, mocks), confirmar si son fuente real o artefacto.
- Los proyectos importados contienen dependencias y artefactos externos; revisar README local antes de ejecutar scripts destructivos o costosos.

## Reglas de trabajo para Claude

- Revisar `CLAUDE_CONTEXT.md` antes de cambios importantes.
- Actualizar `CLAUDE_CONTEXT.md` cuando se completen tareas relevantes, se descubran problemas importantes, cambie el estado de desarrollo o se tome una decision tecnica.
- Leer primero README, manifests y archivos de configuracion del subproyecto afectado.
- Tratar `store-main` como la aplicacion principal salvo que el usuario indique otro subproyecto.
- No modificar `milvus-master` o `zvec-main` para resolver problemas de `store-main` a menos que haya una integracion demostrada.
- No revertir cambios del usuario ni limpiar archivos no relacionados.
- Ejecutar la verificacion mas cercana al cambio: lint/build/test cuando exista; si no existe, documentar la limitacion.
- En Windows, evitar rutas Unix hardcodeadas nuevas y usar APIs portables (`os.tmpdir`, `path.join`, etc.) cuando se edite Node/Python.
- Mantener documentacion util y no duplicar informacion temporal en `CLAUDE.md`; poner estado vivo en `CLAUDE_CONTEXT.md`.
