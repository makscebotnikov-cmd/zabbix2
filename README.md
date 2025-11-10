# Домашнее задание к занятию "`Система мониторинга Zabbix. Часть 2`" - `Чеботников М.Б.`

## Задание 1
Создайте свой шаблон, в котором будут элементы данных, мониторящие загрузку CPU и RAM хоста.

# Процесс выполнения
1. Выполняя ДЗ сверяйтесь с процессом отражённым в записи лекции.
2. В веб-интерфейсе Zabbix Servera в разделе Templates создайте новый шаблон
3. Создайте Item который будет собирать информацию об загрузке CPU в процентах
4. Создайте Item который будет собирать информацию об загрузке RAM в процентах
Требования к результату
 Прикрепите в файл README.md скриншот страницы шаблона с названием «Задание 1»

## Ответ 
<img width="1280" height="720" alt="11" src="https://github.com/user-attachments/assets/e4a32292-439c-4c0a-a8aa-08f41380b935" />
<img width="1280" height="720" alt="12" src="https://github.com/user-attachments/assets/5329f451-739b-4000-98d7-0a007fcfd3a1" />
<img width="1280" height="718" alt="13" src="https://github.com/user-attachments/assets/a6779aaa-7b33-4d85-8f42-b09412de372c" />
<img width="1280" height="480" alt="14" src="https://github.com/user-attachments/assets/de09320e-bb65-41da-8d09-be4840e01a26" />
<img width="1280" height="716" alt="15" src="https://github.com/user-attachments/assets/0f961bff-e670-438c-a89f-bd9ff29cff2d" />
<img width="1280" height="718" alt="16" src="https://github.com/user-attachments/assets/acd3e0c1-0e31-4afb-b40a-f3409001a89f" />
<img width="1217" height="647" alt="17" src="https://github.com/user-attachments/assets/0d013444-4ead-4f58-bbfb-d1b755d8f729" />
<img width="1276" height="717" alt="18" src="https://github.com/user-attachments/assets/0b7d67e5-eea6-44e2-9766-581553eacc4b" />
<img width="1104" height="708" alt="19" src="https://github.com/user-attachments/assets/9e3b1698-ec88-46bb-ab37-c2b38ee8bcb4" />
<img width="1279" height="711" alt="191" src="https://github.com/user-attachments/assets/2a38d355-ab5b-44d8-8f6e-e536caa686f6" />
<img width="1280" height="719" alt="192" src="https://github.com/user-attachments/assets/f65269ed-d99a-49e9-aee5-f17ec93903e9" />
<img width="1279" height="718" alt="193" src="https://github.com/user-attachments/assets/b15bb21f-7c81-4f60-8862-dee8a49e0df8" />
<img width="920" height="615" alt="194" src="https://github.com/user-attachments/assets/eeb861f3-250e-4865-881a-62f7a62b429d" />
<img width="1103" height="713" alt="195" src="https://github.com/user-attachments/assets/3ef06aa5-129e-4383-8af1-ce79225ebae7" />
<img width="1099" height="703" alt="196" src="https://github.com/user-attachments/assets/9bd551ab-89f1-4743-a512-3cb01d13354e" />


## Задание 2
Добавьте в Zabbix два хоста и задайте им имена <фамилия и инициалы-1> и <фамилия и инициалы-2>. Например: ivanovii-1 и ivanovii-2.

Процесс выполнения
Выполняя ДЗ сверяйтесь с процессом отражённым в записи лекции.
Установите Zabbix Agent на 2 виртмашины, одной из них может быть ваш Zabbix Server
Добавьте Zabbix Server в список разрешенных серверов ваших Zabbix Agentов
Добавьте Zabbix Agentов в раздел Configuration > Hosts вашего Zabbix Servera
Прикрепите за каждым хостом шаблон Linux by Zabbix Agent
Проверьте что в разделе Latest Data начали появляться данные с добавленных агентов
Требования к результату
 Результат данного задания сдавайте вместе с заданием 3

## Ответ 
<img width="1280" height="718" alt="21" src="https://github.com/user-attachments/assets/bac51e57-ee81-480c-8923-bd3d82b193d0" />


## Задание 3
Привяжите созданный шаблон к двум хостам. Также привяжите к обоим хостам шаблон Linux by Zabbix Agent.

Процесс выполнения
Выполняя ДЗ сверяйтесь с процессом отражённым в записи лекции.
Зайдите в настройки каждого хоста и в разделе Templates прикрепите к этому хосту ваш шаблон
Так же к каждому хосту привяжите шаблон Linux by Zabbix Agent
Проверьте что в раздел Latest Data начали поступать необходимые данные из вашего шаблона
Требования к результату
 Прикрепите в файл README.md скриншот страницы хостов, где будут видны привязки шаблонов с названиями «Задание 2-3». Хосты должны иметь зелёный статус подключения

## Ответ 
<img width="1280" height="454" alt="31" src="https://github.com/user-attachments/assets/cd200d17-c5fc-4e21-acae-13de89f5fd34" />
<img width="1280" height="688" alt="32" src="https://github.com/user-attachments/assets/c6cab694-1ce9-4e88-ba24-e9a79e70fcb8" />
<img width="1280" height="718" alt="33" src="https://github.com/user-attachments/assets/68b1dad7-9ccb-4572-a40b-c7eebb1d9669" />


## Задание 4
Создайте свой кастомный дашборд.

Процесс выполнения
Выполняя ДЗ сверяйтесь с процессом отражённым в записи лекции.
В разделе Dashboards создайте новый дашборд
Разместите на нём несколько графиков на ваше усмотрение.
Требования к результату
 Прикрепите в файл README.md скриншот дашборда с названием «Задание 4»

## Ответ 
<img width="1278" height="721" alt="4" src="https://github.com/user-attachments/assets/63b72712-cc70-4cfd-a4bf-23b41684253d" />






 
