# Mewotalk - RASA Chatbot Project

## 📌 Project Overview

Mewotalk is a chatbot project built using **RASA 3.6.21** and managed
with **Poetry**.

This project uses: - Python **3.10.9** - Poetry for dependency
management - Virtual environment (venv) managed by Poetry

------------------------------------------------------------------------

## 🐍 Python Version Requirement

This project requires:

    Python >=3.9,<3.11

Recommended version:

    Python 3.10.9

Check your Python version:

``` bash
python --version
```

------------------------------------------------------------------------

## 🔧 Install Python 3.10.9 (if not installed)

Download from: https://www.python.org/downloads/release/python-3109/

Make sure to: - ✅ Check "Add Python to PATH" - ✅ Install for current
user

------------------------------------------------------------------------

## 📦 Install Poetry

Windows (CMD):

``` bash
curl -sSL https://install.python-poetry.org | py -
```

Verify installation:

``` bash
poetry --version
```

------------------------------------------------------------------------

## 🚀 Project Setup

### 1️⃣ Clone Project

``` bash
git clone <repository-url>
cd mewotalk
```

------------------------------------------------------------------------

### 2️⃣ Set Correct Python Version

Make sure Poetry uses Python 3.10.9:

``` bash
poetry env use 3.10
```

Verify:

``` bash
poetry env info
```

You should see:

    Python: 3.10.9

------------------------------------------------------------------------

### 3️⃣ Install Dependencies

``` bash
poetry install
```

------------------------------------------------------------------------

## 🧪 Virtual Environment

Poetry automatically creates a virtual environment.

To activate shell:

``` bash
poetry shell
```

To run commands without activating shell:

``` bash
poetry run <command>
```

Example:

``` bash
poetry run rasa run
```

------------------------------------------------------------------------

## 🤖 Initialize RASA (First Time Only)

``` bash
poetry run rasa init
```

------------------------------------------------------------------------

## ▶ Run RASA Server

``` bash
poetry run rasa run
```

To enable API:

``` bash
poetry run rasa run --enable-api
```

------------------------------------------------------------------------

## 🛠 Project Structure

    mewotalk/
    ├── pyproject.toml
    ├── poetry.lock
    ├── actions/
    ├── data/
    ├── models/
    ├── domain.yml
    ├── config.yml
    └── credentials.yml

------------------------------------------------------------------------

## 🧹 Reset Environment (If Needed)

Remove virtual environment:

``` bash
poetry env list
poetry env remove <env-name>
```

Reinstall:

``` bash
poetry install
```

------------------------------------------------------------------------

## ⚠ Important Notes

-   Do NOT use Python 3.11+ (RASA 3.x is not compatible)
-   Do NOT manually add SQLAlchemy or FastAPI
-   Always use Poetry to manage dependencies

------------------------------------------------------------------------

## ✅ Recommended Workflow

``` bash
poetry install
poetry shell
rasa run
```

------------------------------------------------------------------------

## 👨‍💻 Development Best Practices

-   Keep Python version locked to 3.10.9
-   Use `poetry add <package>` to install dependencies
-   Commit both `pyproject.toml` and `poetry.lock`
-   Avoid mixing global pip installs with Poetry

------------------------------------------------------------------------

Happy Coding 🚀
