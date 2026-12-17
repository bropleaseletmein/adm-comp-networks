# ЛР 2. Ansible + Caddy
Задача:
На целевом сервере установить Ansible и вебсервер Caddy
💡 Работу можно выполнять локально, на выданной ВМ или одновременно на обоих (см. пункт 2b раздела Задание)

# Часть 1. Установка и настройка Ansible

**Среда выполнения:**
- Целевая ВМ: Ubuntu 24.04.3 LTS (`ubuntu-lab`), пользователь `student`.
- Работа выполняется локально на этой же машине (`connection: local`), поэтому отдельный удалённый клиент не требуется.

---

## 1.1. Установка pip и Ansible

в Ubuntu 24.04 действует ограничение PEP 668 (`externally-managed-environment`), которое блокирует установку пакетов через `pip` в системный Python. Поэтому Ansible и необходимые утилиты (`python3-pip`, `curl`) установлены из штатных репозиториев Ubuntu:
![alt text](pictures/17.png)
```bash
sudo apt update
sudo apt install -y ansible python3-pip curl

ansible --version
```
## 1.2 Установка Ansible
Устанавливаем Ansible через pip:

```bash
python3 -m pip install ansible --break-system-packages
```
Проверяем, что Ansible установлен:

```bash
ansible --version
```

![alt text](pictures/1.png)

## 1.3 Создание рабочей директории, ansible.cfg и inventory/hosts
Создаём рабочую директорию и подпапку inventory:

```bash
mkdir -p ~/ansible/inventory
cd ~/ansible
```

Создаём базовый конфигурационный файл ansible.cfg:
```bash
[defaults]
host_key_checking = false
inventory = inventory/hosts
```

Создаём файл инвентаря inventory/hosts (тренируемся на localhost):
```bash
ini
[my_servers]
local_server ansible_host=localhost
```
![alt text](pictures/2.png)

## 1.4. Проверка подключения Ansible к «клиенту» (localhost)
Выполняем проверку доступности хоста модулем ping с локальным подключением -c local:

```bash
ansible my_servers -m ping -c local
```
Ожидаемый результат:

![alt text](pictures/3.png)

Дополнительно проверяем сбор фактов о системе модулем setup:

```bash
ansible my_servers -m setup -c local
```

## 1.5 Выполнение команд на «клиенте» (создание, проверка и удаление файла)

Запуск плейбука:

```bash
ansible-playbook file_ops.yml
```
![alt text](pictures/5.png)

Результат PLAY RECAP:
local_server : ok=5 changed=3 unreachable=0 failed=0 skipped=0 rescued=0 ignored=0
![alt text](pictures/4.png)

Плейбук последовательно:

1. создаёт файл /home/student/test.txt с первоначальным содержимым first;

2. проверяет существование файла модулем stat;

3. изменяет содержимое файла на second;

4. удаляет файл (state: absent).

# Часть 2. Установка Caddy

## 2.1. Создание роли `caddy_deploy`

Для автоматизации установки и настройки веб-сервера Caddy создаём отдельную роль с помощью утилиты `ansible-galaxy`:

```bash
cd ~/ansible
mkdir -p roles
cd roles
ansible-galaxy init caddy_deploy
cd caddy_deploy
```

![alt text](pictures\6.png)

## 2.2. Описание задач роли roles/caddy_deploy/tasks/main.yml
Установка выполняется напрямую через модуль apt. В задачи также добавлены шаги по созданию своей страницы index.html, применению шаблона конфигурации и перезапуску сервиса

Содержимое roles/caddy_deploy/tasks/main.yml:

![alt text](pictures\7.png)

Install caddy — обновляет кэш apt и устанавливает пакет caddy.

Create html dir — создаёт каталог /var/www/html для размещения сайта.

Copy index — копирует пользовательскую страницу index.html из каталога files роли.

Apply config — генерирует итоговый /etc/caddy/Caddyfile из шаблона Jinja2 Caddyfile.j2 с учётом переменных из vars/main.yml.

Restart caddy — перезапускает службу Caddy для применения новой конфигурации.

## 2.3. Создание плейбука caddy_deploy.yml
В рабочей директории ~/ansible создаём файл плейбука:

![alt text](pictures/8.png)

hosts: my_servers — плейбук выполняется на группе my_servers из файла inventory/hosts.

connection: local — аналог ключа -c local, подключение выполняется локально без SSH.

become: yes — выполнение задач с повышением привилегий (sudo), так как установка пакетов и запись в /etc/caddy/ требуют прав root.

roles: [caddy_deploy] — подключается созданная роль.

## 2.4. Запуск плейбука и проверка работы сервиса
Запускаем плейбук с флагом -K:
```bash
cd ~/ansible
ansible-playbook caddy_deploy.yml -K
```

При первом запуске задачи установки и копирования файлов внесли изменения (changed).
В конце выводится PLAY RECAP:

![alt text](pictures\9.png)

Проверяем, что служба Caddy запущена и активна:

![alt text](pictures\10.png)

# Часть 3. Домен и настройка Caddyfile

## 3.1. Регистрация домена на DuckDNS

Для работы веб-сервера зарегистрирован бесплатный поддомен на сервисе **DuckDNS**:
![alt text](pictures\16.png)
![alt text](pictures\11.png)

- **Домен:** `student-lab2.duckdns.org`


**Примечание по HTTPS в условиях VirtualBox:**  
Чтобы Caddy мог работать по HTTPS в локальной среде, в конфигурацию добавлена директива `tls internal` — Caddy автоматически выпускает локальный сертификат.

---

## 3.2. Переменные роли `vars/main.yml`

Для вынесения параметров конфигурации в переменные создаём файл `roles/caddy_deploy/vars/main.yml`:

```yaml
---
domain_name: student-lab2.duckdns.org

log_file: /var/log/caddy_access.log
log_level: INFO
```

Пояснение:
domain_name — имя сайта.

log_file — путь к файлу логов Caddy.

log_level — уровень логирования (INFO)

## 3.3. Шаблон конфигурации roles/caddy_deploy/templates/Caddyfile.j2
Создан шаблон Jinja2, использующий переменные из vars/main.yml. В рамках Задания 2а в конфиг добавлен собственный HTTP-заголовок X-Lab-Server, а корень сайта изменён на /var/www/html (где лежит пользовательская страница index.html):

![alt text](pictures\12.png)

Пояснение:

{{ domain_name }} — имя домена из vars/main.yml.

root * /var/www/html — корневая директория сайта (вместо стандартной /usr/share/caddy).

file_server — раздача статических файлов.

header X-Lab-Server "Ansible-Caddy" — дополнительный HTTP-заголовок (расширение конфигурации по Заданию 2а).

tls internal — локальный сертификат для HTTPS в условиях NAT.

Блок log — запись логов в JSON с параметрами из переменных.

Дополнительно в roles/caddy_deploy/files/index.html размещена своя страница:

```html
<h1>Hello world from Ansible + Caddy!</h1>
```
## 3.4. Задачи применения конфига и перезапуска сервиса
В roles/caddy_deploy/tasks/main.yml добавлены задачи, которые генерируют итоговый /etc/caddy/Caddyfile из шаблона и перезапускают Caddy:
```yaml
- name: Apply config
  template:
    src: Caddyfile.j2
    dest: /etc/caddy/Caddyfile

- name: Restart caddy
  service:
    name: caddy
    state: restarted
```
Задачи копирования страницы и создания каталога:
```yaml
- name: Create html dir
  file:
    path: /var/www/html
    state: directory

- name: Copy index
  copy:
    src: index.html
    dest: /var/www/html/index.html
```

## 3.5. Применение конфигурации и проверка Caddyfile
Запускаем плейбук роли:
```bash
cd ~/ansible
ansible-playbook caddy_deploy.yml -K
```

![alt text](pictures\13.png)

Проверяем итоговый конфигурационный файл на сервере:

```bash
cat /etc/caddy/Caddyfile
```

![alt text](pictures\14.png)

## 3.6. Проверка сайта и HTTP-заголовков
Так как ВМ работает за NAT VirtualBox и используется локальный сертификат (tls internal), проверка выполняется утилитой curl с флагами:

--resolve <домен>:443:127.0.0.1 — направить запрос к домену на localhost внутри ВМ;

-k — принимать самоподписанный сертификат.

Проверка содержимого страницы:

```bash
curl -k --resolve student-lab2.duckdns.org:443:127.0.0.1 https://student-lab2.duckdns.org
```

Проверка HTTP-заголовков
```bash
curl -kI --resolve student-lab2.duckdns.org:443:127.0.0.1 https://student-lab2.duckdns.org
```

![alt text](pictures\15.png)

Зарегистрирован домен student-lab2.duckdns.org на DuckDNS, параметры конфигурации Caddy вынесены в переменные роли. Итоговый /etc/caddy/Caddyfile формируется из шаблона Jinja2. В рамках Задания 2а в конфиг добавлен пользовательский заголовок X-Lab-Server, а корень сайта заменён на /var/www/html с собственной страницей index.html. После применения плейбука сервис Caddy перезапущен и корректно отдаёт страницу Hello world from Ansible + Caddy! и заголовок x-lab-server: Ansible-Caddy.

## Вывод по лабораторной работе

В ходе лабораторной работы были освоены основы автоматизации конфигурирования серверов с помощью Ansible.

1. Установлен Ansible в Ubuntu 24.04
2. Создана роль `caddy_deploy` с помощью `ansible-galaxy`, автоматизирующая установку веб-сервера Caddy, создание каталога сайта, копирование пользовательской страницы, генерацию конфигурационного файла из шаблона Jinja2 и перезапуск сервиса.
3. В рамках Задания 1 операции создания, проверки, изменения и удаления файла переведены с ad-hoc команд на единый плейбук `file_ops.yml`.
4. В рамках Задания 2 добавлена собственная страница `index.html` с текстом `Hello world`.
5. Настроен домен `student-lab2.duckdns.org` на DuckDNS. 
6. Проверка показала, что Caddy корректно отдаёт пользовательскую страницу (`HTTP/2 200`, `Hello world from Ansible + Caddy!`) и заданный HTTP-заголовок.
