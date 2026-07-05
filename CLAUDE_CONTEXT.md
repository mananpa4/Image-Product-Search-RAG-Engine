# CLAUDE_CONTEXT.md

Memoria viva del proyecto. Este archivo debe actualizarse periodicamente durante el desarrollo.

Ultima revision amplia del repositorio: 2026-07-05.

## Estado actual

- La raiz es un workspace con varios proyectos importados, no un monorepo con build unico.
- La app mas activa e integrada parece ser `store-main`, una aplicacion MERN/RAG para busqueda visual de productos.
- `store-main/client` y `store-main/server` tienen `package.json` independientes.
- La raiz cuenta ahora con `README.md`, `CLAUDE.md` y `CLAUDE_CONTEXT.md`; no hay scripts globales ni workspace manager.
- Estado Git observado antes de crear estos archivos: rama `main`, con los directorios principales sin trackear (`??`). Esto sugiere que los proyectos fueron agregados al working tree pero aun no estan versionados en este repo raiz.
- `milvus-master` y `zvec-main` son arboles fuente completos de proyectos externos. No hay evidencia de imports directos desde `store-main`; `store-main` usa Milvus por servicio/SDK.

## Funcionalidades implementadas

### `store-main`

- README de alto nivel describe una busqueda visual de productos con RAG, MERN, Milvus, Transformers y Ollama/Gemma.
- Cliente React/Vite:
  - Rutas para home, chat, perfil, login, signup, forgot password y not found.
  - UI de productos con `ProductCard`, modal de vista rapida y buscador.
  - `SearchBar` soporta busqueda por texto y carga de imagen convertida a base64.
  - `data/products.ts` implementa llamadas a `/products`, `/products/search` y `/products/image-search`.
  - Auth en `AuthContext` esta mockeado con estado local y `localStorage`.
  - Chat UI funciona como simulacion con respuestas aleatorias locales.
- Backend Express:
  - `GET /health`.
  - `GET /api/products` con filtros por categoria, stock y precio.
  - `GET /api/products/search?keyword=...` con busqueda RAG y fallback a busqueda Mongo.
  - `POST /api/products/image-search` con validacion base64, caption de imagen y RAG search.
  - `GET /api/products/:id` busca por Mongo `_id` o `sourceId`.
  - `GET /api/products/category/:category`.
  - Schema `Product` con `sourceId`, `name`, `category`, `price`, `description`, `specification`, `image`, `productUrl`, `caption`, `rating`, `inStock`.
  - `MultimodalProcessor` crea/conecta coleccion Milvus con vectores `product_name_vector` e `image_vector`.
  - Scripts para migrar `products-light.csv` a MongoDB y Milvus.
  - Docker Compose local para Milvus standalone con etcd y MinIO.

### Prototipos y referencias

- `similarity-search-weaviate-master`: app Streamlit + Weaviate `multi2vec-clip` para imagenes y texto.
- `jumia-visual-search-engine-master`: app Streamlit + PyTorch/EfficientNet + Pinecone para busqueda visual de Jumia.
- `Reverse-image-search-main`: app Streamlit + TensorFlow ResNet50 + sklearn nearest neighbors con artefactos pickle.
- `Reverse-Image-Search-Fashion-Apparel-Recommendation-System-main`: app Streamlit y scripts ResNet50 para recomendacion de moda.
- `Deeplearning_Image_Similarity-master`: Flask legacy + TensorFlow Inception para similitud de imagenes.
- `milvus-master`: fuente completa de Milvus.
- `zvec-main`: fuente completa de Zvec, base vectorial embebida.

## Funcionalidades en progreso o parcialmente completas

- `store-main` tiene la arquitectura de busqueda RAG implementada, pero varios detalles impiden considerarla estable sin ajustes.
- La home importa `fetchProducts` pero no carga productos iniciales; la grilla puede iniciar vacia hasta que se haga una busqueda.
- Chat y autenticacion son prototipos mock, no integraciones backend reales.
- Image search combina caption de Ollama con RAG textual; existen metodos de busqueda visual directa/enhanced en `MultimodalProcessor`, pero no parecen conectados al endpoint principal.
- Los prototipos Python dependen de artefactos externos y no deben asumirse listos para correr tal cual.

## Decisiones tecnicas detectadas

- App principal: `store-main`.
- Backend principal: Node.js/Express con CommonJS.
- Frontend principal: React 18 + Vite + TypeScript.
- Catalogo: MongoDB con Mongoose.
- Vector DB activa: Milvus via `@zilliz/milvus2-sdk-node`.
- LLM local: Ollama, modelo por defecto `gemma3:12b`.
- Embeddings actuales: `Xenova/all-MiniLM-L6-v2`, dimension 384.
- Coleccion Milvus por defecto: `multimodal_collection_pwllm`.
- Indices Milvus: `IVF_FLAT` + `COSINE`.
- Identidad de producto: Mongo `sourceId` y Milvus `metadata.productId` como string.
- Puertos esperados: frontend Vite `8080`, backend `4001`, Milvus `19530`, Ollama `11434`.

## Problemas conocidos

### `store-main/client`

- `src/data/products.ts` y `src/data/chatMessages.ts` usan fallback `http://localhost:3000/api`, pero el backend documentado corre en `4001`. Usar `VITE_API_URL=http://localhost:4001/api` o corregir el fallback.
- `Home.tsx` no ejecuta `fetchProducts` en `useEffect`, aunque lo importa. La pagina inicial probablemente no muestra productos.
- `Chat.tsx` no usa `sendMessage` ni `fetchChatHistory`; las respuestas son aleatorias locales.
- Auth es mock; no hay endpoints reales de login/signup/password reset.
- El cliente permite imagenes de hasta 5 MB, pero el backend limita JSON a `2mb` y tambien rechaza base64 de mas de ~2 MB.

### `store-main/server`

- `routes/products.js` llama `logger.warn`, pero el logger local solo define `info`, `error`, `success` y `debug`. Esto puede romper fallbacks de busqueda.
- `processImageFile` escribe temporales en `/tmp/...`, ruta no portable en Windows.
- `MultimodalProcessor.semanticSearch` referencia `vllmClient`, que no esta definido. Parece codigo legado/no conectado.
- `migrate.js` define `BATCH_START` como `parseInt(...) || 2000`, por lo que `BATCH_START=0` termina en `2000`. La documentacion sugiere que el default deberia ser `0`.
- `migrate.js` referencia `existingVector` en un log cuando no hay `imageEmbedding`, pero esa variable no existe.
- `parse-products.js` genera `aboutProduct`, `technicalDetails`, `shippingWeight` e `images`, pero el schema espera principalmente `description`, `specification` e `image`. Puede perder descripcion en Mongo y embeddings.
- `server/.env.example` solo contiene `PORT` y `MONGODB_URI`; faltan variables de Ollama, Milvus, storage y batch descritas en README.
- `index.js` registra el middleware de errores antes de rutas/404; los errores pasados con `next(error)` desde rutas pueden no pasar por ese handler.
- `getImageEmbedding` usa el pipeline `feature-extraction` con `Xenova/all-MiniLM-L6-v2` sobre un data URL de imagen. Ese modelo es textual, por lo que los embeddings visuales pueden no ser semanticamente validos.

### Prototipos Python

- `similarity-search-weaviate-master/src/import-data.py` tiene una llamada con argumento posicional despues de keyword (`ut.import_images_text(image_path=..., store_df, ...)`), lo que produce SyntaxError.
- `similarity-search-weaviate-master/Makefile` ejecuta `docker-compose up` en foreground antes de `python src/import-data.py`; probablemente bloquea la importacion.
- `jumia-visual-search-engine-master/requirements.txt` lista dos versiones de Pillow (`9.4.0` y `10.0.0`).
- `jumia-visual-search-engine-master` requiere credenciales Pinecone y artefactos de modelo en `models/staged`.
- `Reverse-image-search-main/app.py` referencia `distance.pkl` y `myimage.jpg`, pero no se observaron en el directorio.
- `Reverse-Image-Search-Fashion-Apparel-Recommendation-System-main/app.py` espera `embeddings_large.pkl`, `filenames_large.pkl` y un directorio `uploads`; no se observaron en el directorio.
- `Deeplearning_Image_Similarity-master` usa APIs legacy: `flask.ext.httpauth`, TensorFlow 1 (`tf.Session`), `scipy.misc.imsave`, `ndimage.imread`. Requiere versiones antiguas y artefactos ImageNet/datasets externos.

## Tareas pendientes recomendadas

1. Hacer que `store-main` corra de punta a punta en local:
   - completar `.env` del server;
   - levantar MongoDB, Milvus y Ollama;
   - configurar `VITE_API_URL`;
   - ejecutar migracion con un batch pequeno.
2. Corregir bloqueadores obvios del flujo principal:
   - fallback de API del cliente;
   - carga inicial de productos en `Home`;
   - `logger.warn`;
   - ruta temporal portable para image search;
   - default real de `BATCH_START=0`;
   - `existingVector` indefinido;
   - mapeo CSV `aboutProduct` -> `description`.
3. Validar la estrategia de embeddings:
   - decidir si se mantiene MiniLM solo para texto;
   - cambiar imagenes a un modelo visual/multimodal real tipo CLIP si se requiere busqueda visual directa.
4. Agregar pruebas minimas:
   - backend: tests de health, productos, busqueda fallback y validacion de imagen;
   - frontend: render de Home/SearchBar y mapping de productos;
   - scripts: parseo de CSV y configuracion de batch.
5. Decidir si los proyectos externos deben quedarse en el repo raiz:
   - si son referencia, documentarlos como `references/` o excluirlos del desarrollo principal;
   - si son dependencias reales, definir integraciones explicitas.
6. Normalizar documentacion:
   - mantener `README.md` raiz actualizado;
   - `.env.example` completo;
   - instrucciones de setup verificadas en Windows.

## Protocolo de actualizacion

Actualizar este archivo cuando:

- se complete una tarea importante;
- se cambie arquitectura, dependencias, puertos, modelos o almacenamiento;
- se agregue o retire una funcionalidad;
- se encuentre un problema relevante;
- se tome una decision tecnica que una futura sesion de Claude deba recordar.

Mantener `CLAUDE.md` solo para informacion relativamente permanente. Mover a este archivo cualquier informacion temporal, estado de trabajo o issue vigente.

## Registro de cambios de contexto

| Fecha | Autor | Cambio |
| --- | --- | --- |
| 2026-07-05 | Codex | Creado `README.md` raiz para GitHub con descripcion del workspace, arquitectura, setup, comandos y limitaciones conocidas. |
| 2026-07-05 | Codex | Creada memoria raiz inicial tras analisis de README, manifests, puntos de entrada y configuracion de los subproyectos. |
