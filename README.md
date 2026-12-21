# QA Automation & Python Projects

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)
![Selenium](https://img.shields.io/badge/Selenium-43B02A?style=for-the-badge&logo=selenium&logoColor=white)
![Allure](https://img.shields.io/badge/Allure-FF6A00?style=for-the-badge&logo=allure&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

Практические проекты на Python: автоматизация UI- и API-тестирования,
разработка вспомогательных инструментов для Pytest, CI-сборки в Jenkins,
контейнеризированные Linux-окружения и приложения с локальными
AI-моделями.

> Репозитории представлены как учебные, демонстрационные и pet-проекты.
> Описание отражает функциональность, заявленную в самих проектах; это
> не перечень коммерческих внедрений.

## Основные проекты

### 1. Selenium Pytest Allure Framework

**UI-автоматизация тестирования веб-приложения SauceDemo.**

Фреймворк демонстрирует организацию переиспользуемой инфраструктуры
автотестирования: Page Object Model, фикстуры, параметризацию,
BDD-сценарии, конфигурацию окружений и Allure-отчёты.

**Что реализовано:** - автоматизация сценариев авторизации и работы с
корзиной; - Page Object Model и базовые методы взаимодействия с
элементами; - параметризованные проверки и Pytest-маркеры; -
BDD-сценарии на Gherkin с использованием Pytest-BDD; - выбор окружения
через `--env` и YAML-конфигурацию; - формирование Allure-отчётов.

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Selenium](https://img.shields.io/badge/Selenium-43B02A?style=for-the-badge&logo=selenium&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)
![Pytest-BDD](https://img.shields.io/badge/Pytest--BDD-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)
![Allure](https://img.shields.io/badge/Allure-FF6A00?style=for-the-badge&logo=allure&logoColor=white)

[Открыть
репозиторий](https://github.com/redrepublics/selenium-pytest-allure-framework)

### 2. Selenium Geolocation Automation

**UI- и API-проверки геолокации.**

Проект проверяет получение координат двумя способами: через Browser
Geolocation в браузере и через внешний IP-geolocation API. Результаты
сопоставляются в рамках тестового запуска.

**Что реализовано:** - UI-автоматизация с Selenium WebDriver и Chrome
DevTools Protocol; - получение координат через браузер и API; -
использование Requests для HTTP-запросов; - Pytest fixtures, маркеры,
`skip` и `xfail`; - передача данных между UI- и API-тестами через
`request.config`; - Allure-отчёты.

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Selenium](https://img.shields.io/badge/Selenium-43B02A?style=for-the-badge&logo=selenium&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)
![Requests](https://img.shields.io/badge/Requests-2CA5E0?style=for-the-badge&logo=python&logoColor=white)
![Allure](https://img.shields.io/badge/Allure-FF6A00?style=for-the-badge&logo=allure&logoColor=white)

[Открыть
репозиторий](https://github.com/redrepublics/selenium-geolocation-automation)

### 3. Pytest Env Resolver

**Управление конфигурацией тестовых окружений.**

Инструмент демонстрирует выбор окружения и динамическую загрузку
конфигурации для UI-автотестов. Цель --- запускать одни и те же тесты в
разных окружениях без изменения тестового кода.

**Что реализовано:** - централизованная конфигурация окружений; -
конфигурационные файлы YAML и JSON; - разделение Page Objects, тестовых
данных и локаторов; - Pytest fixtures и логика выбора окружения.

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)
![YAML](https://img.shields.io/badge/YAML-CB171E?style=for-the-badge&logo=yaml&logoColor=white)

[Открыть
репозиторий](https://github.com/redrepublics/pytest-env-resolver)

### 4. QA Automation Jenkins Demo

**Демонстрация CI-сборок и публикации Allure Report в Jenkins.**

Небольшой тестовый проект, предназначенный для отработки полного цикла
автоматизированного запуска тестов в Jenkins: получение исходного кода
из GitHub, подготовка Python-окружения, установка зависимостей, запуск
Pytest и публикация результатов.

**Что демонстрирует проект:** - подключение GitHub-репозитория к Jenkins
Job; - настройку сборки для Windows- и Linux-агентов; - создание
виртуального окружения и установку зависимостей; - запуск Pytest в
рамках Build Step; - генерацию `allure-results` через `pytest.ini`; -
публикацию Allure Report с помощью Jenkins Allure Plugin; - корректную
обработку exit code тестового запуска.

**Логика CI-процесса:**

text GitHub \| v Jenkins Job \| v Checkout source code \| v Prepare
Python environment \| v Install dependencies \| v Run Pytest \| v
allure-results \| v Jenkins Allure Plugin \| v Allure Report

**Пример команд для Linux-агента:**

bash python3 -m venv .venv .venv/bin/python -m pip install -r
requirements.txt .venv/bin/python -m pytest test

**Пример команд для Windows-агента:**

bat python -m venv .venv call .venv`\Scripts`{=tex}`\activate`{=tex}.bat
python -m pip install -r requirements.txt python -m pytest test

Папка результатов задаётся в `pytest.ini`:

ini \[pytest\] addopts = --alluredir=allure-results

В Jenkins после выполнения тестов настраивается post-build action
**Allure Report** с путём `allure-results`. Jenkins Allure Plugin
использует эти файлы для построения HTML-отчёта.

**Важный момент:** ненулевой exit code Pytest должен доходить до
Jenkins. Не следует добавлять `|| true`, так как это скрывает падения
тестов и искажает статус сборки. Если в наборе есть намеренно падающие
тесты, `FAILURE` является ожидаемым результатом такой демонстрации.

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white)
![Allure](https://img.shields.io/badge/Allure-FF6A00?style=for-the-badge&logo=allure&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

-   [GitHub
    repository](https://github.com/redrepublics/qa_automation_jenkins_demo)
-   [Jenkins
    Job](https://jenkins.qa.guru/job/qa_automation_jenkins_demo/)

### 5. LocalMind

**Локальное Python-приложение для работы с AI-моделями.**

Приложение предоставляет интерфейс для общения с локальными моделями
через Ollama, анализа документов и изображений, потоковой генерации
ответов и хранения истории диалогов.

**Что реализовано:** - чат с локальными языковыми моделями; -
автоматический выбор текстовой или Vision-модели; - анализ изображений и
документов; - потоковая генерация ответов; - хранение истории в
SQLite; - экспорт ответов и истории; - сборка Windows-приложения.

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-111111?style=for-the-badge&logo=ollama&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![PyInstaller](https://img.shields.io/badge/PyInstaller-3776AB?style=for-the-badge&logo=python&logoColor=white)

[Открыть репозиторий](https://github.com/redrepublics/LocalMind)

### 6. Selenium from UI Form

**Набор UI-автотестов для форм и авторизации.**

В репозитории выделены отдельные группы тестов для сценариев
аутентификации и работы с текстовыми полями. Используются Page
Object-подход, фикстуры, тестовые данные и локаторы.

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Selenium](https://img.shields.io/badge/Selenium-43B02A?style=for-the-badge&logo=selenium&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)

[Открыть
репозиторий](https://github.com/redrepublics/selenuim_from_ui_form)

### 7. Docker Ubuntu Training

**Учебное Linux-окружение на базе Ubuntu и Docker.**

Проект поднимает Ubuntu 24.04 в контейнере и предоставляет практическую
среду для работы с Linux CLI, Docker Compose, сетевыми инструментами,
SSH и общими папками.

**Что реализовано:** - подготовка окружения Windows + WSL 2 + Docker
Desktop; - сборка и запуск Ubuntu-контейнера; - управление контейнером
через Python-меню; - просмотр статуса и логов, перезапуск и
пересборка; - подключение к контейнеру через shell и SSH; - проброс
портов и bind mount общей папки.

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)

[Открыть
репозиторий](https://github.com/redrepublics/docker-ubuntu-training)

## Общий технологический профиль

  ---------------------------------------------------------------------
  Направление                        Инструменты и технологии
  ---------------------------------- ----------------------------------
  Язык и автоматизация               Python

  UI Automation                      Selenium WebDriver, Page Object
                                     Model

  Test Framework                     Pytest, Pytest-BDD, fixtures,
                                     parametrization, markers

  API Testing                        Requests, REST API

  Reporting                          Allure Report

  CI/CD                              Jenkins, Git, GitHub

  Конфигурация                       YAML, JSON

  Контейнеризация и Linux            Docker, Docker Compose, Ubuntu,
                                     WSL 2, SSH

  AI Applications                    Ollama, Qwen, Streamlit

  Хранение данных                    SQLite
  ---------------------------------------------------------------------

## GitHub

[Все проекты и исходный код](https://github.com/redrepublics)
