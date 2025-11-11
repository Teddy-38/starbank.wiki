---
title: Диаграмма компонентов
---
componentDiagram
  actor "Менеджер" as Manager
  actor "Пользователь" as User
  actor "Внешняя система" as ExtSystem

  node "Клиент Telegram" as TgClient
  node "Браузер" as Browser
  node "CI/CD, Мониторинг" as DevOpsTools

  package "Инфраструктура проекта" {
    [Recommendation Service (JAR)] as App
    database "PostgreSQL DB" as DB
  }
  
  node "Telegram API" as TgAPI

  User -->> TgClient : Взаимодействует
  Manager -->> Browser : Использует
  ExtSystem -->> DevOpsTools : Вызывает

  Browser -->> App : REST (Правила, Статистика)
  DevOpsTools -->> App : REST (Management)
  
  App <<-->> DB : JDBC (Чтение/запись данных)
  App <<-->> TgAPI : HTTPS (Отправка сообщений)
  TgClient <<-->> TgAPI : (Протокол Telegram)