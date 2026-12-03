#  Bukvitsa — Распознавание речи и пересказ

Веб-приложение, которое принимает аудиофайл, распознает речь (локально) и выдает краткий пересказ (локально).

## 🛠 Стек
*   **backend:** Python, FastAPI, Vosk (STT), Ollama (LLM)
*   **Frontend:** TypeScript, Next.js, Tailwind CSS

## Как запустить локально

### 1. Бэкенд (Python)

```bash
# Перейти в папку бэкенда
cd backend

# Создать и активировать виртуальное окружение
python -m venv venv
venv\Scripts\activate      # Windows
# source venv/bin/activate # Mac/Linux

# Установить зависимости
pip install -r requirements.txt

# Запустить сервер разработки
uvicorn main:app --reload