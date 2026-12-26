# Contract Analyzer

Сервис интеллектуального анализа договоров на основе LLM.

**Стек:** Java 21, Spring Boot 3.4.1, Maven, PostgreSQL, GigaChat Java SDK, Apache PDFBox, Apache POI.

---

## Дневник разработки

### Этап 1. Каркас проекта

**Дата:** 26.12.2026  
**Время:** 21:00 — 23:00

Установила JDK 21 (Microsoft OpenJDK 21.0.13), создала Maven-проект с Git и переписала `pom.xml` под Spring Boot с зависимостями для веб-API, JPA, PostgreSQL и тестов. Переименовала стартовый класс в `ContractAnalyzerApplication` и создала `application.yml` с портом 8080.

Потом с Maven были проблемы, как итог починила синхронизацию Maven в IntelliJ, чтобы подтянулись зависимости Spring, запустила сервер и убедилась, что Tomcat работает на 8080 и отвечает ошибкой 404. В итоге каркас программы готов.

Дальше я подключу PostgreSQL и напишу первые эндпоинты.

**Скриншоты:**

**Структура проекта в IntelliJ:**
![Структура проекта в IntelliJ](docs/screenshots/01-idea-project.png)

**Синхронизация Maven:**

![Синхронизация Maven](docs/screenshots/02-maven-sync.png)

**Старт Tomcat на 8080:**

![Старт Tomcat на 8080](docs/screenshots/03-tomcat-started.png)

**Ответ 404 от сервера:**

![Ответ 404 от сервера](docs/screenshots/04-browser-404.png)

---

### Проблемы и их решение

**Проблема 1. IntelliJ не распознала проект как Maven-проект.**  
После создания проекта IntelliJ сначала открыла его как обычный Java-проект без привязки к Maven. В левой панели `pom.xml` отображался как обычный XML-файл, а не как Maven-объект, и зависимости из `pom.xml` не подтягивались.  
**Решение:** через контекстное меню по `pom.xml` выбрала `Maven → Add as Maven Project` (или `Sync Project`), после чего IntelliJ перечитала `pom.xml`, скачала зависимости из локального репозитория Maven и подключила их к модулю.

**Проблема 2. Ошибки `Cannot resolve symbol 'springframework'` в коде.**  
После замены `pom.xml` под Spring Boot класс `ContractAnalyzerApplication` подчёркивался красным: `package org.springframework.boot does not exist`, `cannot find symbol class SpringBootApplication`, `cannot find symbol variable SpringApplication`.  
**Причина:** Maven-зависимости ещё не были скачаны или не были подключены к classpath проекта.  
**Решение:** выполнила сборку через встроенный Maven IntelliJ (`mvn clean install -U` через окно Run Anything) — получила `BUILD SUCCESS`, зависимости скачались в локальный репозиторий `~/.m2/repository`. После этого выполнила `Sync Project` в панели Maven, и ошибки исчезли.

**Проблема 3. Рассинхронизация кэша IntelliJ после успешной сборки Maven.**  
Maven успешно собрал проект (`BUILD SUCCESS`), но IntelliJ всё ещё показывала красные ошибки в классе.  
**Причина:** IDE держала старый кэш classpath и не перечитала `pom.xml` после внешней сборки.  
**Решение:** выполнила `File → Invalidate Caches → Invalidate and Restart`, после перезапуска IntelliJ переиндексировала проект и подтянула зависимости — ошибки исчезли.

**Проблема 4. В терминале команда `mvn` не распознавалась.**  
При попытке выполнить `mvn clean install -U` в терминале PowerShell система выдала: `mvn : Имя "mvn" не распознано как имя команды`.  
**Причина:** Maven не установлен в систему и не добавлен в PATH, но IntelliJ использует встроенный (bundled) Maven.  
**Решение:** запустила Maven-цели через интерфейс IntelliJ (панель Maven → Execute Maven Goal / Run Anything), без использования системного терминала.

**Проблема 5. Ошибка запуска приложения: `Failed to configure a DataSource`.**  
При первом запуске Spring Boot упал с ошибкой `Failed to configure a DataSource: 'url' attribute is not specified and no embedded datasource could be configured`.  
**Причина:** в `pom.xml` добавлены зависимости `spring-boot-starter-data-jpa` и `postgresql`, но в `application.yml` ещё не настроено подключение к БД.  
**Решение:** на данном этапе временно закомментировала JPA/PostgreSQL; после устранения конфликта приложение стартовало, Tomcat поднялся на порту 8080.

---

## Запуск проекта

1. Убедись, что установлен JDK 21.
2. В корне проекта выполни:
   ```bash
   mvn spring-boot:run