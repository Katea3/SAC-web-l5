# Лабораторная работа №5: Безопасность WordPress

### Шаг 1. Подготовка среды
- Перейти в админ-панель WordPress.
- Убедиться, что есть доступ администратора.
- Включить отладку в `wp-config.php`:

```php
define('WP_DEBUG', true);
```
---

### Шаг 2. Управление ролями и паролями
- Создать тестового пользователя с ролью **Автор**.
- Проверить, что у администраторов:
  - пароль не менее 8 символов
  - используются буквы, цифры и символы

![](https://i.imgur.com/qqKInG2.png)
---

### Шаг 3. Обновления ядра, тем и плагинов
- Проверить наличие обновлений:
  - WordPress
  - темы
  - плагины
- Обновить всё до последних версий.
- Включить автоматические обновления.
- Проверить работоспособность сайта после обновлений.

![](https://i.imgur.com/vaPJLbT.png)
---

### Шаг 4. Базовое hardening

#### Отключение редактора файлов
Добавить в `wp-config.php`:

```php
define('DISALLOW_FILE_EDIT', true);
```
![](https://i.imgur.com/isqnRfH.png)


#### Защита wp-config.php
Добавить в `.htaccess`:

```apache
<files wp-config.php>
order allow,deny
deny from all
</files>
```
![](https://i.imgur.com/wAnYJJc.png)
---

### Шаг 5. Настройка All In One WP Security & Firewall (AIOS)

#### Установка
- Установить и активировать плагин
- Перейти в настройки AIOS

![](https://i.imgur.com/0jBbYtL.png)

#### User Login
- Включить **Login Lockdown**
  - Max Login Attempts: 5
  - Login Retry Time Period: 15 мин
  - Lockout Time: 30 мин
- Включить **Force Logout (24 часа)**

![](https://i.imgur.com/XyZ7Rfc.png)
![](https://i.imgur.com/dI0Vc9J.png)

#### User Accounts
- Проверить наличие пользователя `admin`
- При наличии — переименовать

![](https://i.imgur.com/HJzzDns.png)


#### Filesystem Security
- Запустить проверку прав
- Применить рекомендации

<div style="border-left: 5px solid #f39c12; background: #fff3cd; padding: 12px 16px; border-radius: 6px; margin: 10px 0;">
  <strong style="color: #856404;">⚠</strong>
  <p style="margin: 5px 0 0 0; color: black;">
    Так как работа выполнена в Windows и с использованием XAMPP, данный пункт был пропущен.
  </p>
</div>

#### Firewall
- Включить **Basic Firewall**
![](https://i.imgur.com/6dDbmr2.png)
- Включить защиту:
  - Bad Query Strings
      ![](https://i.imgur.com/MRFD1yA.png)
  - XSS
    ![](https://i.imgur.com/MjPpx5u.png)
  - Directory Browsing
    ![](https://i.imgur.com/5Tu2gsv.png)

#### Brute Force
- Включить **Rename Login Page**
- Изменить URL входа (например: `/login-secure`)
- Сохранить URL

![](https://i.imgur.com/wm5sIcJ.png)

#### Scanner / Malware
- Включить отслеживание изменений файлов
- Настроить уведомления на email

![](https://i.imgur.com/WcERDQV.png)

#### Backup
- Создать резервную копию БД
- Хранить вне веб-корня
- Настроить расписание

![](https://i.imgur.com/4CeHBt7.png)

---

### Шаг 6. Проверка защиты от брутфорса
- Выйти из админки
- Перейти на новый URL входа
- Ввести неправильный пароль 5–6 раз
- Проверить:
  - сработала ли блокировка
  - запись в логах (WP Security → Logs)
- При необходимости разблокировать IP

![](https://i.imgur.com/I308Dfn.png)
![](https://i.imgur.com/tE8fkb6.png)

<div style="border-left: 5px solid #f39c12; background: #fff3cd; padding: 12px 16px; border-radius: 6px; margin: 10px 0;">
  <strong style="color: #856404;">⚠</strong>
  <p style="margin: 5px 0 0 0; color: black;">
      None поставлен в IP в целях безопасности, на самом деле там IP устройства
  </p>
</div>


---

### Шаг 7. Восстановление из резервной копии
- Удалить:
  - тестовую запись
  - изображение
- Восстановить БД:
  - импорт SQL или через плагин
- Проверить:
  - восстановилась ли данные в примере аккаунты
  ![](https://i.imgur.com/0mv1vcR.png)
  ![](https://i.imgur.com/u8EggdD.png)
  После
  ![](https://i.imgur.com/7AY0yhs.png)
---

## Контрольные вопросы

### 1. Почему DISALLOW_FILE_EDIT и защита wp-config.php важны?
Они предотвращают изменение файлов через админку и закрывают доступ к конфигурации базы данных. Это снижает риск полного взлома сайта после получения доступа злоумышленником.

---

### 2. Почему выбраны такие настройки Login Lockdown?
Параметры (5 попыток, 15 минут, 30 минут блокировки) обеспечивают баланс:
- защита от брутфорса
- минимальное неудобство для пользователей

---

### 3. Разница между защитой WordPress и сервером
- WordPress (плагины, WAF):
  - защита на уровне приложения
  - фильтрация запросов
- Сервер/ОС:
  - контроль доступа
  - защита сети
  - firewall на уровне системы

---

### 4. Что входит в полный бэкап?
- база данных
- файлы сайта (wp-content, темы, плагины)
- медиафайлы

#### Проверка восстановления:
- восстановление тестовых данных
- проверка работоспособности сайта
- сравнение с исходным состоянием
