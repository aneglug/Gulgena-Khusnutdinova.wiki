# System context
[![alt](https://github.com/aneglug/Gulgena-Khusnutdinova/blob/main/5.1%20SystemContext.png)](https://github.com/aneglug/Gulgena-Khusnutdinova/raw/main/5.1%20SystemContext.png)

# Containers
[![alt](https://github.com/aneglug/Gulgena-Khusnutdinova/blob/main/5.2%20Containers.png)](https://github.com/aneglug/Gulgena-Khusnutdinova/raw/main/5.2%20Containers.png)

# Components - Сервер-приложение
[![alt](https://github.com/aneglug/Gulgena-Khusnutdinova/blob/main/5.3%20Components%20-%20server.png)](https://github.com/aneglug/Gulgena-Khusnutdinova/raw/main/5.3%20Components%20-%20server.png)

# Components - Веб-приложение
[![alt](https://github.com/aneglug/Gulgena-Khusnutdinova/blob/main/5.4%20Components%20-%20web.png)](https://github.com/aneglug/Gulgena-Khusnutdinova/raw/main/5.4%20Components%20-%20web.png)

**Инструмент:**  
[structurizr](https://structurizr.com/dsl)

**Исходный код:**  
````
workspace {

    model {

        group "Пользователи TWM" {
            user = person "Пользователь соц. сети" "Или путешественник; строит маршруты, создает посты и т.д."
            admin = person "Администратор" "Управляет данными в системе"
            accountant = person "Бухгалтер" "Работает с финансовыми данными в системе"
            }

        // Основная система

        twm = softwareSystem "TripWithMe" "Социальная сеть для путешественников"{
            iosApp = container "iOS-приложение TWM" "Мобильное приложение для устройств с операционной системой iOS"{
                technology "Swift"
                }
            androidApp = container "Android-приложение TWM" "Мобильное приложение для устройств с операционной системой Android"{
                technology "Kotlin"
                }
            webApp = container "Веб-приложение TWM" "Веб-приложение для работы через браузер"{
			    technology "Java"
                webUi = component "Пользовательский интерфейс" "Предоставляет интерфейс для пользователей"
                webServer = component "Модуль серверной логики" "Обеспечивает связь с сервер-приложением"
                webAuth = component "Модуль аутентификации и  авторизации" "Обеспечивает аутентификацию и авторизацию пользователей"
                webNotice = component "Модуль уведомлений" "Обеспечивает отправку уведомлений пользователям"
                webMap = component "Модуль работы с картами" "Обеспечивает работу с картами"
                webPay = component "Модуль работы с платежами" "Обеспечивает работу с платежными системами"
                webMedia = component "Модуль работы с медиаконтентом" "Обеспечивает загрузку аудио, видео, фото"
                webDb = component "Модуль базы данных" "Обеспечивает доступ к данным"
                webFs = component "Модуль файлового хранилища" "Обеспечивает доступ к файлам"
                webApi = component "Модуль работы с API" "Обеспечивает доступ API"
                }
            webAdminApp = container "Панель администратора TWM" "Веб-приложение для работы через браузер для администраторов и бухгалтеров"{
                technology "Java"
                }
            serverApp = container "Сервер-приложение TWM" "Сервер-приложение, реализующее бизнес-логику работы клиентских приложений"{
			    technology "Java"
                publicApi = component "Public API" "Публичный программный интерфейс"
                privateApi = component "Private API" "Приватный программный интерфейс"
                authComp = component "Модуль авторизации" "Обеспечивает идентификацию, аутентификацию и авторизацию пользователей"
                userComp = component "Модуль управления пользователями" "Обеспечивает управление пользователями и данными о них"
                routeComp = component "Модуль маршрутов, транспорта и бронирования отелей" "Обеспечивает построение маршрутов, поиск транспорта и бронирование отелей"
                postComp = component "Модуль публикаций и сихронизации контента" "Обеспечивает управление контентом"
                noticeComp = component "Модуль уведомлений" "Обеспечивает отправку уведомлений"
                adminComp = component "Модуль администрирования" "Обеспечивает управление данными в системе"
                }
            db = container "База данных" "Обеспечение хранения и доступа к данным"{
			    technology "Oracle Database"
                tags "Database"
                }
            fs = container "Файловое хранилище" "Обеспечение хранения и доступа к файлам"{
			    technology "NAS"
                tags "Database"
                }
            cache = container "NoSQL База данных" "Обеспечение кэширования данных"{
			    technology "Redis"
                tags "Database"
                }                
            }

        // Внешние системы

        yk = softwareSystem "Яндекс.Карты" "Поисково-информационный картографический сервис" {
            tags "External"
        }
        camAndroid = softwareSystem "Камера Android" "Модуль мобильного устройства, позволяющий делать фото и записывать видео" {
            tags "External"
        }
        camIOS = softwareSystem "Камера iOS" "Модуль мобильного устройства, позволяющий делать фото и записывать видео" {
            tags "External"
        }
        firebase = softwareSystem "Firebase" "Сервис отправки сообщений" {
            tags "External"
        }
        devino = softwareSystem "Devinotele SMS" "Сервис отправки сообщений" {
            tags "External"
        }
        dadata = softwareSystem "DaData.Обратное геокодирование" "Сервис определения адреса по координатам" {
            tags "External"
        }
        ySchedule = softwareSystem "Яндекс.Расписания" "Сервис с актуальными расписаниями транспорта" {
            tags "External"
        }
        yTravel = softwareSystem "Яндекс.Путешествия" "Агрегатор с базой объектов размещения" {
            tags "External"
        }
        vk = softwareSystem "VK" "Социальная сеть" {
            tags "External"
        }        
        yDisk = softwareSystem "Яндекс.Диск" "Сервис облачного хранения файлов" {
            tags "External"
        }
        yookassa = softwareSystem "ЮКасса" "Платежный сервис" {
            tags "External"
        }
        partnerApp = softwareSystem "Приложения партнеров" "Различные интеграции к системе TWM" {
            tags "External"
        }        

        // Связи Context

        user -> twm "Использует"
        admin -> twm "Использует"
        accountant -> twm "Использует"

        twm -> yk "Использует для навигации и поиска мест"
        twm -> camAndroid "Использует для захвата фото"
        twm -> camIOS "Использует для захвата фото"
        twm -> firebase "Вызывает для отправки push-уведомлений"
        twm -> devino "Вызывает для отправки SMS-уведомлений"
        twm -> dadata "Вызывает для поиска адресов по координатам"
        twm -> ySchedule "Вызывает для поиска транспорта"
        twm -> yTravel "Вызывает для поиска и бронирования отелей"
        twm -> vk "Вызывает для публикации, редактирования и удаления постов"
        twm -> yDisk "Вызывает для сохранения опубликованных фото"
        twm -> yookassa "Вызывает для оплаты подписки"
        partnerApp -> twm "Используют API TWM для..."
        
        // Связи Container

        user -> iosApp "Использует"
        user -> androidApp "Использует"
        user -> webApp "Использует"
        admin -> webAdminApp "Использует"
        accountant -> webAdminApp "Использует"
        
        iosApp -> serverApp "Работает по REST API" "JSON/HTTP"
        androidApp -> serverApp "Работает по REST API" "JSON/HTTP"
        webApp -> serverApp "Работает по REST API" "JSON/HTTP"
        webAdminApp -> serverApp "Работает по REST API" "JSON/HTTP"
        serverApp -> db "Читает/Записывает данные" "ODBC"
        serverApp -> fs "Читает/Записывает файлы" "NFS/SMB"
        serverApp -> cache "Читает/Записывает данные в кэш" "TCP/IP"

        iosApp -> yk "Использует для навигации и поиска мест" "SDK"
        androidApp -> yk "Использует для навигации и поиска мест" "SDK"
        webApp -> yk "Использует для навигации и поиска мест" "SDK"
        iosApp -> camIOS "Использует для захвата фото" "SDK"
        androidApp -> camAndroid "Использует для захвата фото" "SDK"
        iosApp -> firebase "Вызывает для отправки push-уведомлений" "SDK"
        androidApp -> firebase "Вызывает для отправки push-уведомлений" "SDK"
        webApp -> firebase "Вызывает для отправки push-уведомлений" "SDK"
        serverApp -> firebase "Вызывает для отправки push-уведомлений по REST API" "JSON/HTTP"
        serverApp -> devino "Вызывает для отправки SMS-уведомлений по SOAP API" "XML/HTTP"
        serverApp -> dadata "Вызывает для поиска адресов по координатам по HTTP API" "JSON/HTTP"
        serverApp -> ySchedule "Вызывает для поиска транспорта по REST API" "JSON/HTTP"
        serverApp -> yTravel "Вызывает для поиска и бронирования отелей по REST API" "JSON/HTTP"
        serverApp -> vk "Вызывает для публикации, редактирования и удаления постов по HTTP API" "JSON/HTTP"
        serverApp -> yDisk "Вызывает для сохранения опубликованных фото по REST API" "JSON/HTTP"
        serverApp -> yookassa "Вызывает для оплаты подписки по REST API" "JSON/HTTP"
        yookassa -> iosApp "Открывает форму для оплаты" "JSON/HTTP"
        yookassa -> androidApp "Открывает форму для оплаты" "JSON/HTTP"
        yookassa -> webApp "Открывает форму для оплаты" "JSON/HTTP"
        
        // Связи Component "Веб-приложение TWM"

        webUi -> webAuth "Использует"
        webUi -> webMap "Использует"
        webUi -> webPay "Использует"
        webUi -> webMedia "Использует"
        webUi -> webDb "Использует"
        webUi -> webFs "Использует"
        webUi -> webApi "Использует"
        
        webAuth -> webServer "Использует"
        webMap -> webServer "Использует"
        webPay -> webServer "Использует"
        webMedia -> webServer "Использует"
        webDb -> webServer "Использует"
        webFs -> webServer "Использует"
        webApi -> webServer "Использует"
        webNotice -> webServer "Использует"
        
        webServer -> serverApp "Делает запросы" "JSON/HTTP"

        webMap -> yk "Использует для навигации и поиска мест" "SDK"
        webNotice -> firebase "Вызывает для отправки push-уведомлений" "SDK"
        yookassa -> webUi "Открывает форму для оплаты" "JSON/HTTP"
        
        // Связи Component "Сервер-приложение TWM"
        
        iosApp -> publicApi "Делает запросы" "JSON/HTTP"
        androidApp -> publicApi "Делает запросы" "JSON/HTTP"
        webApp -> publicApi "Делает запросы" "JSON/HTTP"
        webAdminApp -> privateApi "Делает запросы" "JSON/HTTP"
        
        publicApi -> authComp "Использует"
        privateApi -> authComp "Использует"
        authComp -> userComp "Использует"
        authComp -> adminComp "Использует"
        adminComp -> userComp "Использует"
        userComp -> routeComp "Использует"
        userComp -> postComp "Использует"
		userComp -> noticeComp "Использует"
        routeComp -> noticeComp "Использует"
        postComp -> noticeComp "Использует"

        userComp -> db "Читает/Записывает данные" "ODBC"
        routeComp -> fs "Читает/Записывает файлы" "NFS/SMB"
        authComp -> cache "Читает/Записывает данные в кэш" "TCP/IP"

        noticeComp -> firebase "Вызывает для отправки push-уведомлений по REST API" "JSON/HTTP"
        noticeComp -> devino "Вызывает для отправки SMS-уведомлений по SOAP API" "XML/HTTP"
        routeComp -> dadata "Вызывает для поиска адресов по координатам по HTTP API" "JSON/HTTP"
        routeComp -> ySchedule "Вызывает для поиска транспорта по REST API" "JSON/HTTP"
        routeComp -> yTravel "Вызывает для поиска и бронирования отелей по REST API" "JSON/HTTP"
        postComp -> vk "Вызывает для публикации, редактирования и удаления постов по HTTP API" "JSON/HTTP"
        postComp -> yDisk "Вызывает для сохранения опубликованных фото по REST API" "JSON/HTTP"
        userComp -> yookassa "Вызывает для оплаты подписки по REST API" "JSON/HTTP"        
    }

    views {
        systemContext twm {
            include *
            autoLayout tb
        }
        
        container twm {
            include *
            autoLayout tb
        }
        
        component webApp {
            include *
            exclude relationship==serverApp->firebase
            autoLayout tb
            }

        component serverApp {
            include *
            exclude relationship==iosApp->firebase
            exclude relationship==androidApp->firebase
            exclude relationship==webApp->firebase
            autoLayout tb
        }
        
        styles {
            element "External" {
                background #eeeeee
                border dashed
                color #000000
            }

            element "Database" {
                shape cylinder
            }
        }

        theme default
    }
}
````
