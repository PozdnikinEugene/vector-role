# Ansible Role: Vector

Роль для установки и базовой настройки [Vector](https://vector.dev) из бинарного архива с конфигурацией systemd-сервиса.

## Требования

- Ansible >= 2.12
- Целевой хост с поддержкой `systemd` (RHEL/CentOS, Ubuntu, Debian)
- Доступ с целевого хоста к `github.com` для скачивания релиза (или локальный mirror/прокси)

## Переменные роли

Доступные переменные и их значения по умолчанию описаны в `defaults/main.yml`:

| Переменная | Значение по умолчанию | Описание |
| :--- | :--- | :--- |
| `vector_version` | `"0.42.0"` | Версия Vector для установки |
| `vector_arch` | `"x86_64-unknown-linux-gnu"` | Архитектура целевой платформы |
| `vector_install_dir` | `"/opt/vector"` | Директория распаковки бинарных файлов |
| `vector_config_dir` | `"/etc/vector"` | Директория для файла конфигурации `vector.yaml` |
| `vector_data_dir` | `"/var/lib/vector"` | Рабочая директория данных Vector (`data_dir`) |
| `vector_user` | `"vector"` | Системный пользователь для запуска сервиса |
| `vector_group` | `"vector"` | Системная группа пользователя |

## Конфигурация по умолчанию

Роль разворачивает конфигурационный файл `{{ vector_config_dir }}/vector.yaml` из шаблона `templates/vector.yaml.j2` (генерация тестовых логов `demo_logs` и отправка в локальный ClickHouse):

```yaml
# {{ ansible_managed }}
data_dir: "{{ vector_data_dir }}"

sources:
  demo_logs:
    type: demo_logs
    format: syslog
    interval: 1.0

sinks:
  clickhouse_out:
    type: clickhouse
    inputs:
      - demo_logs
    endpoint: http://127.0.0.1:8123
    database: logs
    table: vector_logs
    skip_unknown_fields: true
```

## Зависимости

Зависимости от других ролей отсутствуют.

## Пример плейбука

```yaml
---
- name: Install and configure Vector
  hosts: vector
  become: true
  tags:
    - vector
  roles:
    - role: vector
```

## Лицензия

MIT
