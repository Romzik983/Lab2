# Лабораторная работа 2
> ⚠️ **DISCLAIMER:**
> This repository is created for educational, research, and instructional purposes only. 
> The author does not condone or encourage any illegal activities. The content and scripts provided here are meant to demonstrate vulnerabilities in a controlled environment. 
> Any actions or modifications made using the materials in this repository are entirely at your own risk. Testing third-party systems without prior authorization is illegal.

## Описание работы
В ходе данной работы написано веб-приложение с нуля на стандартных модулях (**http.server**, **urllib**, **sqlite3**, **os**), которое запускается локально в localhost. Представлено 2 версии веб-приложения: 
* **server.py** (с уязвимостями);
* **server_save.py** (с устраненными уязвимостями).

Разница между программами представлена в файле **patch.diff**.

Уязвимости эксплуатируются с помощью скриптов:
* **script_sql.py** (для эксплуатации SQL-инъекции);
* **script_xss.py** (для эксплуатации XSS-уязвимости).

## Работа программы
В веб-приложении представлены поля ввода учетных данных (логин и пароль). А в базе данных пользователей находятся только данные администратора. После ввода пользователем данных веб-приложение динамически формирует и возвращает страницу ответа с результатом выполнения запроса.
* При успешном вводе данных администратора появляется надпись **"Успешно! Вы вошли как админ"**;
* При неудачной попытке входа появляется надпись **"Неверный логин или пароль. Вход запрещен"**.

В скриптах для эксплуатации уязвимости для проверки успешной эксплуатации используются эти маркеры. Скрипт обращается к веб-приложению (с помощью модуля **requests**), отправляет туда вредоносную нагрузку и принимает ответ. В ответе он ищет маркеры, чтобы понять, успешна ли эксплуатация уязвимости, и выводит на экран результат.

## Устранение уязвимостей
* Для устранения **SQL-инъекции** используются параметризованные запросы. Вместо подстановки данных прямо в строку запроса (через f""), на место переменных ставятся знаки вопроса **?**, а сами данные передаются базе данных отдельно в виде кортежа (tuple).
* Для устранения **XSS-уязвимости** используется превращение опасных спецсимволов HTML в их безопасные текстовые аналоги с помощью функции html.escape(). Так, браузер не сможет запустить такой код как скрипт.

## Скрины работы

**Веб-приложение**

<img width="3110" height="1962" alt="image" src="https://github.com/user-attachments/assets/5b271ea8-9d57-4201-9089-5c4aab77fd2c" />

**Ввод правильного и неправильного логина/пароля для входа**

<img width="3088" height="688" alt="image" src="https://github.com/user-attachments/assets/89c92313-b56a-42fc-8f6b-f9635e47ad05" />

<img width="3104" height="646" alt="image" src="https://github.com/user-attachments/assets/5d174559-4774-41ad-af74-6cd8452ba82e" />

**Логи сервера в консоли**

<img width="1410" height="712" alt="image" src="https://github.com/user-attachments/assets/d218bcc6-ff1a-4068-8931-9c2d02df5fe4" />

**Эксплуатация уязвимостей на веб-приложении с уязвимостями**

<img width="1452" height="480" alt="image" src="https://github.com/user-attachments/assets/c8254b94-b270-419c-b987-46dfd2e43d72" />

<img width="2286" height="506" alt="image" src="https://github.com/user-attachments/assets/9bd78d9f-1ee8-4d90-8aa7-d731d834f16b" />

**Веб-приложение без уязвимостей**

<img width="928" height="118" alt="image" src="https://github.com/user-attachments/assets/6bc0baaa-1cee-4f80-8e34-72aa11cac6fe" />

**Попытка эксплуатации уязвимостей**

<img width="1686" height="478" alt="image" src="https://github.com/user-attachments/assets/84548ec9-993b-4468-93bb-c3a59c7d120e" />

<img width="2310" height="414" alt="image" src="https://github.com/user-attachments/assets/ca67dbe3-04cb-4125-a7a6-2ec9517d8916" />

