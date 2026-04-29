# TatianaProject

ASP.NET Core веб-приложение с PostgreSQL базой данных для работы с метриками.

## 📋 Требования

- .NET 8.0 SDK
- PostgreSQL 12+
- Git
- Entity Framework Core Tools

## 🚀 Быстрый старт

### 1. Клонирование репозитория
```bash
git clone https://github.com/balllagurochka/TatianaProject.git
cd TatianaProject
```

### 2. Настройка базы данных PostgreSQL

#### Установка PostgreSQL (если не установлен)
- **Windows**: Скачать с [официального сайта](https://www.postgresql.org/download/windows/)
- **macOS**: `brew install postgresql`
- **Linux**: `sudo apt install postgresql postgresql-contrib`

#### Создание базы данных
```bash
# Подключиться к PostgreSQL
psql -U postgres

# В psql создать базу данных
CREATE DATABASE TatianaDb;

# Выйти из psql
\q
```

#### Альтернативно через командную строку:
```bash
createdb -U postgres TatianaDb
```

### 3. Настройка подключения к БД

Отредактируйте файл `Karina/appsettings.json` при необходимости:
```json
{
  "ConnectionStrings": {
    "KarinaDbContext": "User ID=postgres;Password=ВАШ_ПАРОЛЬ;Host=localhost;Port=5432;Database=TatianaDb;"
  }
}
```

### 4. Установка зависимостей и инструментов

```bash
# Установить Entity Framework Core Tools
dotnet tool install --global dotnet-ef

# Восстановить NuGet пакеты
dotnet restore
```

### 5. Применение миграций

```bash
# Перейти в папку DatabaseAccessLayer
cd DatabaseAccessLayer

# Применить миграции к базе данных
dotnet ef database update

# Вернуться в корневую папку
cd ..
```

### 6. Запуск приложения

```bash
# Запустить веб-приложение
dotnet run --project Karina
```

Приложение будет доступно по адресу: https://localhost:5001 или http://localhost:5000

## 🗄️ Структура проекта

```
TatianaProject/
├── DatabaseAccessLayer/      # Слой доступа к данным
│   ├── Configurations/       # Конфигурации Entity Framework
│   ├── Migrations/           # Миграции базы данных
│   ├── Models/               # Модели данных
│   └── Repositories/         # Репозитории
├── Karina/                   # Веб-приложение ASP.NET Core
│   ├── Controllers/          # Контроллеры
│   ├── Models/               # ViewModels
│   ├── Services/             # Сервисы
│   ├── Views/                # Razor Views
│   └── wwwroot/              # Статические файлы
└── README.md                 # Этот файл
```

## 🔧 Настройка окружения разработки

### Для Visual Studio:
1. Откройте `Karina.sln`
2. Установите проект запуска по умолчанию: `Karina`
3. Нажмите F5 для запуска

### Для Visual Studio Code:
1. Откройте папку проекта
2. Установите расширение C# от Microsoft
3. Нажмите F5 для запуска

## 📊 Работа с базой данных

### Проверка подключения к БД
```bash
psql -U postgres -d TatianaDb
```

### Просмотр таблиц
```sql
-- В psql после подключения
\dt
```

### Создание новой миграции
```bash
cd DatabaseAccessLayer
dotnet ef migrations add НазваниеМиграции
dotnet ef database update
```

## 🐛 Устранение неполадок

### Ошибка подключения к PostgreSQL
1. Проверьте, что PostgreSQL запущен:
   ```bash
   # Windows
   services.msc
   # Или через PowerShell
   Get-Service postgresql*
   
   # Linux/macOS
   sudo systemctl status postgresql
   ```

2. Проверьте параметры подключения в `appsettings.json`

3. Проверьте права пользователя postgres:
   ```bash
   psql -U postgres -c "ALTER USER postgres WITH PASSWORD 'root';"
   ```

### Ошибка "dotnet-ef не найдена"
```bash
dotnet tool install --global dotnet-ef
```

### Ошибка при применении миграций
Убедитесь, что база данных `TatianaDb` существует:
```bash
createdb -U postgres TatianaDb
```

## 📁 Файлы конфигурации

- `Karina/appsettings.json` - Основная конфигурация
- `Karina/appsettings.Development.json` - Конфигурация для разработки
- `DatabaseAccessLayer/DatabaseAccessLayer.csproj` - Зависимости слоя данных
- `Karina/Karina.csproj` - Зависимости веб-приложения

## 🔒 Безопасность

⚠️ **ВАЖНО**: Не коммитьте пароли и секреты в репозиторий!

Для хранения секретов используйте:
- `dotnet user-secrets` для разработки
- Переменные окружения для продакшена
- Azure Key Vault или аналоги для облачных развертываний

## 📄 Лицензия

Этот проект лицензирован под MIT License.

## 🤝 Вклад в проект

1. Форкните репозиторий
2. Создайте ветку для вашей фичи (`git checkout -b feature/amazing-feature`)
3. Закоммитьте изменения (`git commit -m 'Add amazing feature'`)
4. Запушьте в ветку (`git push origin feature/amazing-feature`)
5. Создайте Pull Request