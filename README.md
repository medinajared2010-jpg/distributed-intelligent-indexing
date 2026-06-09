# Sistema Distribuido de Indexación Inteligente

Un sistema escalable y robusto de indexación y búsqueda con capacidades de machine learning, clasificación automática, búsqueda semántica y recomendaciones predictivas.

## 🎯 Características Principales

- **Indexación Distribuida**: Elasticsearch para indexación y búsqueda escalable
- **Búsqueda Semántica**: Embeddings con transformers (BERT/MPNet)
- **Clasificación Automática**: ML para categorización automática de documentos
- **Recomendaciones Predictivas**: Motor de recomendaciones basado en similitud y patrones
- **Procesamiento Async**: Celery + Redis para tareas en background
- **API REST**: FastAPI con documentación automática
- **Docker**: Compose para deployment local y producción

## 🏗️ Arquitectura

```
┌─────────────────────────────────────────────────────────┐
│                    FastAPI (REST API)                    │
├─────────────────────────────────────────────────────────┤
│  Indexing  │ Search  │ Classification │ Recommendations │
├─────────────────────────────────────────────────────────┤
│              Services Layer                              │
│  ┌──────────────────────────────────────────────────┐  │
│  │ Elasticsearch │ Redis │ ML Models │ Embeddings   │  │
│  └──────────────────────────────────────────────────┘  │
├─────────────────────────────────────────────────────────┤
│  Celery Workers (Async Tasks)                           │
├─────────────────────────────────────────────────────────┤
│  PostgreSQL │ Elasticsearch │ Redis                     │
└─────────────────────────────────────────────────────────┘
```

## 📦 Stack Tecnológico

- **Backend**: FastAPI, Pydantic
- **Search**: Elasticsearch
- **Cache**: Redis
- **ML**: scikit-learn, transformers (HuggingFace), sentence-transformers
- **Async**: Celery
- **Database**: PostgreSQL
- **Containerization**: Docker, Docker Compose
- **Testing**: pytest, unittest

## 🚀 Inicio Rápido

### Requisitos
- Docker y Docker Compose
- Python 3.9+
- Git

### Instalación

1. **Clonar repositorio**
```bash
git clone https://github.com/medinajared2010-jpg/distributed-intelligent-indexing.git
cd distributed-intelligent-indexing
```

2. **Configurar variables de entorno**
```bash
cp .env.example .env
```

3. **Iniciar servicios**
```bash
docker-compose up -d
```

4. **Instalar dependencias Python**
```bash
pip install -r requirements.txt
```

5. **Ejecutar migraciones**
```bash
python manage.py migrate
```

6. **Entrenar modelos ML**
```bash
python ml_models/train_classifier.py
```

7. **Iniciar servidor**
```bash
uvicorn backend.app.main:app --reload
```

## 📚 Documentación API

Una vez corriendo, visita:
- **Swagger UI**: http://localhost:8000/docs
- **ReDoc**: http://localhost:8000/redoc

## 🔧 Endpoints Principales

### Indexación
- `POST /api/v1/documents/index` - Indexar documento
- `POST /api/v1/documents/bulk-index` - Indexación en lote
- `DELETE /api/v1/documents/{doc_id}` - Eliminar documento

### Búsqueda
- `POST /api/v1/search/semantic` - Búsqueda semántica
- `POST /api/v1/search/keyword` - Búsqueda por keywords
- `POST /api/v1/search/hybrid` - Búsqueda híbrida

### Clasificación
- `POST /api/v1/classify/document` - Clasificar documento
- `GET /api/v1/classify/categories` - Obtener categorías

### Recomendaciones
- `GET /api/v1/recommendations/{doc_id}` - Obtener recomendaciones
- `POST /api/v1/recommendations/batch` - Recomendaciones en lote

## 🏃 Ejecutar Tests

```bash
pytest tests/ -v
pytest tests/test_search.py -v --cov=backend
```

## 📁 Estructura del Proyecto

```
distributed-intelligent-indexing/
├── docker-compose.yml
├── Dockerfile
├── requirements.txt
├── .env.example
├── README.md
├── pytest.ini
│
├── backend/
│   ├── __init__.py
│   ├── app/
│   │   ├── __init__.py
│   │   ├── main.py
│   │   ├── config.py
│   │   ├── models.py
│   │   └── api/
│   │       ├── __init__.py
│   │       ├── indexing.py
│   │       ├── search.py
│   │       ├── classification.py
│   │       └── recommendations.py
│   │
│   └── services/
│       ├── __init__.py
│       ├── elasticsearch_service.py
│       ├── embeddings_service.py
│       ├── classification_service.py
│       ├── recommendation_engine.py
│       └── cache_service.py
│
├── ml_models/
│   ├── train_classifier.py
│   ├── embeddings_generator.py
│   └── models/
│
├── workers/
│   ├── __init__.py
│   ├── celery_app.py
│   ├── tasks.py
│   └── preprocessing.py
│
└── tests/
    ├── __init__.py
    ├── conftest.py
    ├── test_indexing.py
    ├── test_search.py
    ├── test_classification.py
    └── test_recommendations.py
```

## 🔐 Configuración de Producción

Consulta [DEPLOYMENT.md](DEPLOYMENT.md) para configuración en producción.

## 📊 Monitoreo

- **Elasticsearch**: http://localhost:9200
- **Kibana**: http://localhost:5601
- **Flower (Celery)**: http://localhost:5555
- **Redis Commander**: http://localhost:8081

## 🤝 Contribuir

Las contribuciones son bienvenidas. Por favor:
1. Fork el proyecto
2. Crea una rama para tu feature (`git checkout -b feature/amazing-feature`)
3. Commit tus cambios (`git commit -m 'Add amazing feature'`)
4. Push a la rama (`git push origin feature/amazing-feature`)
5. Abre un Pull Request

## 📝 Licencia

Este proyecto está bajo la licencia MIT. Ver archivo [LICENSE](LICENSE) para detalles.

## 👨‍💻 Autor

**Jared Medina** - [@medinajared2010-jpg](https://github.com/medinajared2010-jpg)

## 📧 Contacto

Para preguntas o sugerencias, abre un [Issue](https://github.com/medinajared2010-jpg/distributed-intelligent-indexing/issues) en GitHub.

---

⭐ Si este proyecto te fue útil, considera darle una estrella!
