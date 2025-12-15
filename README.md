# Ansible WordPress Setup — Homework (Apache + MariaDB + PHP)

## Описание проекта
Этот проект представляет собой Ansible playbook для автоматизированной установки и настройки WordPress на сервере с использованием стека Apache, MariaDB и PHP. Playbook использует роли для установки компонентов и конфигурации WordPress. Проект предназначен для локального тестирования (localhost) или удаленного хоста.

## Файлы проекта
- `inventory/inventory.yaml`: YAML-инвентарь с хостами (по умолчанию localhost).
- `playbooks/site.yml`: Основной playbook, использующий роли для установки Apache, MariaDB, PHP и WordPress.
- `group_vars/all.yml`: Переменные для конфигурации (пароли БД, настройки WP).
- `roles/`: Директория с ролями:
  - `apache/`: Установка и настройка Apache с виртуальным хостом для WordPress.
  - `mysql/`: Установка и настройка MariaDB с созданием БД и пользователя для WordPress.
  - `php/`: Установка PHP и необходимых модулей.
  - `wordpress/`: Скачивание, распаковка и настройка WordPress.
- `ansible.cfg`: Конфигурация Ansible (пути к инвентарю и ролям, отключение проверки ключей хостов).
- `README.md`: Этот файл.

## Последовательность действий по применению сценария
Предполагаем, что хост — localhost (для тестирования) или удаленная VM (например, Vagrant с IP 192.168.56.10, пользователь vagrant).

1. **Подготовка инвентаря**:
   - Отредактируйте `inventory/inventory.yaml` для добавления хостов. По умолчанию настроен localhost.
     ```
     webservers:
       hosts:
         localhost:
           ansible_connection: local
         # Для удаленного хоста:
         # debian-vm:
         #   ansible_host: 192.168.56.10
         #   ansible_connection: ssh
         #   ansible_user: vagrant
         #   ansible_ssh_private_key_file: ~/.vagrant.d/insecure_private_key
         #   ansible_python_interpreter: /usr/bin/python3
     ```
   - Для SSH с паролем добавьте `ansible_ssh_pass: "vagrant"` или используйте флаг `-k`.

2. **Подготовка хоста (одноразово, если удаленный)**:
   - Убедитесь в доступе по SSH: `sudo apt update && sudo apt install -y openssh-server && sudo systemctl start ssh`.
   - Установите PyMySQL для Ansible: `pip3 install PyMySQL`.

3. **Запуск playbook**:
   - Перейдите в корневую директорию проекта.
   - Команда: `ansible-playbook playbooks/site.yml -vvv --become` (или `--ask-become-pass`, если требуется пароль sudo).
     - **Ключи**:
       - `-vvv`: Подробный вывод (задачи, установка пакетов, конфигурация).
       - `--become`: Использование sudo для установки пакетов и служб.
       - `-k`: Запрос пароля SSH, если используется.
       - `--syntax-check`: Проверка синтаксиса YAML без выполнения.
       - `-e`: Дополнительные переменные (например, `-e "mysql_root_password=newpass"`).
   - Сохранение логов: `ansible-playbook playbooks/site.yml -vvv --become > ansible-run.log 2>&1`.
   - Ожидаемое время: 5-10 минут. PLAY RECAP: ok=20+ changed=5+ (установка Apache, БД, WP; PHP/MariaDB могут быть уже установлены).

4. **Тестирование**:
   - Проверьте доступ: `curl http://localhost` или `curl http://192.168.56.10` (должен вернуть HTML WordPress).
   - Установка WP: Перейдите в браузере на `http://IP/wp-admin/install.php` (БД "wordpress", пользователь "wpuser", пароль "wppassword").
   - Логи: Проверьте `ansible-run.log` для деталей (PLAY RECAP ok=17 changed=6 ignored=1).

## Результаты запуска (тест на localhost)
- **Apache**: Активен, виртуальный хост `/etc/apache2/sites-available/wordpress.conf` для WordPress в `/var/www/html/wordpress`.
- **MariaDB**: Запущен, БД "wordpress" с пользователем "wpuser".
- **PHP**: Установлены PHP и модули (mysql, xml, mbstring, curl).
- **WordPress**: Скачан и распакован в `/var/www/html/wordpress`, `wp-config.php` настроен с данными БД.
- Логи: См. `ansible-run.log`.

## Дополнительно
- Для Git: `git init`, `git add .`, `git commit -m "Initial commit"`, `git push` на GitHub.
- Переменные в `group_vars/all.yml` можно редактировать для кастомизации (пароли, IP сервера).