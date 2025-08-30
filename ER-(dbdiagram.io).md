# БД TWM
[![alt](https://github.com/aneglug/Gulgena-Khusnutdinova/raw/main/DB%20TWM.png)](https://github.com/aneglug/Gulgena-Khusnutdinova/raw/main/DB%20TWM.png)

**Инструмент:**  
[dbdiagram.io](https://dbdiagram.io/d)

**Исходный код:**
````
Table user {
  id uuid [pk, unique, not null, note: 'Уникальный идентификатор пользователя']
  first_name varchar[64] [not null, note: 'Имя пользователя']
  last_name varchar[64] [not null, note: 'Фамилия пользователя']
  birthday date [not null, note: 'Дата рождения']
  city_id uuid [not null,ref: > city.id, note: 'Место постоянного проживания']
  email varchar[255] [unique, not null, note: 'Электронная почта']
  phone varchar[20] [unique, not null, note: 'Телефон']
  password_hash varchar[255] [not null, note: 'Хэшированный пароль']
  is_pro boolean [default: false, note: 'Подписка Про']
  created_at timestamp[0] [note: 'Время создания записи']
  updated_at timestamp[0] [note: 'Время изменения записи']
}

Table subscription {
  id uuid [pk, unique, not null, note: 'Уникальный идентификатор подписки']
  user_id uuid [not null, ref: > user.id, note: 'Идентификатор пользователя']
  tariff_id uuid [not null, ref: > tariff.id, note: 'Идентификатор тарифа']
  start_date date [not null, note: 'Дата начала подписки']
  end_date date [not null, note: 'Дата окончания подписки']
  status varchar[50] [not null, note: 'Статус подписки']
  created_at timestamp[0] [note: 'Время создания записи']
  updated_at timestamp[0] [note: 'Время изменения записи']
}

Table payment {
  id uuid [pk, unique, not null, note: 'Уникальный идентификатор платежа']
  number integer(10) [unique, not null, note: 'Уникальный номер платежа']
  subscription_id uuid [ref: > subscription.id, note: 'Идентификатор подписки']
  amount decimal(10, 2) [not null, note: 'Сумма платежа']
  currency varchar[3] [not null, note: 'Валюта платежа']
  status varchar[50] [not null, note: 'Статус платежа']
  idempotence_key uuid [unique, not null, note: 'Ключ идемпотентности']
  description text [not null, note: 'Описание платежа']
  external_payment_id uuid [note: 'Идентификатор платежа во внешней системе']
  payment_url varchar[255] [note: 'URL для совершения платежа']
  created_at timestamp[0] [note: 'Время создания записи']
  updated_at timestamp[0] [note: 'Время изменения записи']
  paid_at timestamp[0] [note: 'Время успешной оплаты']   
}

Table refund {
  id uuid [pk, unique, not null, note: 'Уникальный идентификатор возврата']
  number integer(10) [unique, not null, note: 'Уникальный номер возврата']
  payment_id uuid [not null, ref: > payment.id, note: 'Идентификатор платежа']
  status varchar[50] [not null, note: 'Статус возврата']
  idempotence_key UUID [unique, not null, note: 'Ключ идемпотентности']
  reason text [not null, note: 'Причина возврата']
  external_refund_id UUID [not null, note: 'Идентификатор платежа во внешней системе']
  created_at timestamp[0] [note: 'Время создания записи']
  updated_at timestamp[0] [note: 'Время изменения записи']
  refund_at timestamp[0] [note: 'Время успешного возврата']  
}

Table country {
  id uuid [pk, unique, not null]
  name varchar[255] [not null]
  created_at timestamp[0] [note: 'Время создания записи']
  updated_at timestamp[0] [note: 'Время изменения записи']  
}

Table city {
  id uuid [pk, unique, not null]
  region_id UUID [not null,ref: > country.id]
  name varchar[255] [not null]
  longitude varchar[20]
  latitude varchar[20]
  created_at timestamp[0] [note: 'Время создания записи']
  updated_at timestamp[0] [note: 'Время изменения записи']  
}

Table tariff {
  id uuid [pk, unique, not null]
  code integer [unique, not null]
  name varchar[64] [not null]
  price decimal(10, 2) [not null]
  is_free boolean [not null]    
  description text [not null]
  created_at timestamp[0] [note: 'Время создания записи']
  updated_at timestamp[0] [note: 'Время изменения записи']  
}
````
