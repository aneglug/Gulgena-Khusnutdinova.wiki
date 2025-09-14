# Возврат платежа
[![alt](https://github.com/aneglug/Gulgena-Khusnutdinova/raw/main/UML%20TWM%20-%20refund.png)](https://github.com/aneglug/Gulgena-Khusnutdinova/raw/main/UML%20TWM%20-%20refund.png)

**Инструмент:**  
[PlantUML](https://www.plantuml.com)

**Исходный код:**  
````
@startuml TWM_Refund_Process

actor Администратор as admin
participant "Веб-приложение\nПанель администратора" as frontend
participant "Сервер-приложение TWM" as backend
participant "База данных TWM" as DB
participant "API ЮКасса" as YooKassa

== Инициация возврата ==
admin -> frontend: Нажимает "Сделать возврат"
activate admin
activate frontend
frontend --> admin: Показывает модальное окно
deactivate frontend

admin -> frontend: Вводит причину возврата\nи нажимает "Подтвердить"
activate frontend
frontend -> backend: POST /payments/{paymentId}/refund\n(причина возврата, Bearer token)
activate backend

== Обработка возврата ==
backend -> backend: Проверка авторизации
backend -> DB: Запрос платежа по paymentId
activate DB
DB --> backend: Данные платежа
deactivate DB

backend -> backend: Валидация платежа\n(статус succeeded, нет активных возвратов)
backend -> DB: Создание записи возврата (refund)
activate DB
DB --> backend: Подтверждение создания
deactivate DB

backend -> YooKassa: POST /refunds (данные возврата)
activate YooKassa
YooKassa --> backend: Ответ с параметрами возврата
deactivate YooKassa

backend -> DB: Обновление записи возврата\n(status, external_refund_id)
activate DB
DB --> backend: Подтверждение обновления
deactivate DB

backend -> DB: Обновление платежа\n(status=refunded)
activate DB
DB --> backend: Подтверждение обновления
deactivate DB

backend -> DB: Обновление подписки\n(status=inactive, end_date)
activate DB
DB --> backend: Подтверждение обновления
deactivate DB

backend -> DB: Обновление пользователя\n(is_pro=false)
activate DB
DB --> backend: Подтверждение обновления
deactivate DB

backend --> frontend: Информация о платеже,\nдополненная информацией о возврате
deactivate backend

== Отображение результатов ==
frontend --> admin: Показывает информацию
deactivate frontend
deactivate admin
@enduml
````
