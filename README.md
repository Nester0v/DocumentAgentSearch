# RAG Chat Bot with Vector Knowledge Base

Прототип чат-бота з використанням **Retrieval-Augmented Generation (RAG)**, векторної бази знань та LLM API.
Застосунок відповідає на запити користувача **виключно на основі власної бази знань**, сформованої з PDF-документів.

---

## 1. Мета проєкту

Реалізувати чат-бот, який:

* використовує векторну базу даних для семантичного пошуку;
* інтегрований з LLM API (OpenAI);
* працює за RAG-підходом;
* демонструє високу точність відповідей за рахунок контрольованого контексту.


---

## 2. Загальна архітектура

```
PDF документи
     |
Chunking (LlamaIndex)
     |
Embeddings (OpenAI)
     |
Qdrant (Vector DB)
     |
Semantic Search (top-k)
     |
Context + Question
     |
LLM (OpenAI)
     |
Answer
```
![img.png](img.png)

### Основні компоненти:

* **FastAPI** — HTTP сервер
* **Inngest** — асинхронна оркестрація ingestion та RAG-запитів
* **Qdrant** — векторна база даних
* **OpenAI API** — ембедінги та LLM
* **LlamaIndex** — PDF reader та текстове чанкування

---

## 3. Функціональність

### 3.1 Індексація знань (Ingestion)

* Завантаження PDF-документів
* Розбиття тексту на семантичні чанки
* Генерація ембедінгів
* Збереження у Qdrant з metadata

### 3.2 Обробка запитів

* Отримання запиту користувача
* Генерація embedding запиту
* Пошук top-k релевантних фрагментів
* Передача контексту в LLM
* Генерація відповіді **тільки на основі знайденого контексту**

---

## 4. Структура проєкту

```
.
|-- main.py              # FastAPI + Inngest orchestration
|-- data_loader.py       # PDF loading, chunking, embeddings
|-- vector_db.py         # Qdrant storage & search
|-- custom_types.py      # Pydantic models
|-- .env                 # API keys & config
|-- README.md            # Project description
```

---

## 5. Опис ключових файлів

### **main.py**

* Ініціалізація FastAPI та Inngest
* Inngest-функція для ingestion PDF
* Inngest-функція для RAG-запитів
* Інтеграція з OpenAI LLM через `inngest.experimental.ai`

### **data_loader.py**

* Завантаження PDF через `PDFReader`
* Розбиття тексту:

  * *chunk_size* = 1000
  * *chunk_overlap* = 200
* Генерація embeddings через модель `text-embedding-3-large`

### **vector_db.py**

* Підключення до Qdrant
* Створення колекції при першому запуску
* Upsert ембедінгів
* Semantic search (cosine similarity)

### **custom_types.py**

* Pydantic-моделі для типізації:

  * ingestion результатів
  * результатів пошуку
  * RAG-відповідей

---

## 6. Використані технології

* Python 3.10+
* FastAPI
* Inngest
* OpenAI API
* Qdrant
* LlamaIndex
* Pydantic
* dotenv

---

## 7. Конфігурація

### `.env`

```env
OPENAI_API_KEY=your_openapi_key
```

Qdrant за замовчуванням:

```
http://localhost:6333
```

---

## 8. Запуск проєкту

### 1. Встановлення залежностей 

```bash
uv add fastapi inngest llama-index-core llama-index-readers-file python-dotenv qdrant-client uvicorn streamlit openai
```

### 2. Запуск FastAPI

```bash
uv run uvicorn main:app
```

### 3. Запуск Inngest

```bash
npx inngest-cli@latest dev -u http://127.0.0.1:8000/api/inngest --no-discovery
```

### 4. Опціонально (якщо створений docker контейнер не підтягнувся)

```bash
docker run -d --name qdrantRagDB -p 6333:6333 -v "$(pwd)/qdrant_storage:/qdrant/storage"
```

---

## 9. RAG-логіка та контроль точності

Для мінімізації галюцинацій:

* LLM отримує **тільки знайдений контекст**
* В system prompt заборонені відповіді поза контекстом
* *temperature* = 0.2
* Використовується *top-k* пошук

Це дозволяє досягати високої релевантності відповідей за умови коректно підготовленої бази знань.

---

## 10. Обмеження поточної реалізації

* Відсутній UI (готовий до підключення)
* Оцінка 95% точності потребує окремого test-set

---

## 11. Майбутне розширення

* Web / Telegram UI
