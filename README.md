# ansible-lab

## Платформа
Yandex Cloud, базовый образ ubuntu-2404-lts.
Сборка образа: Packer (JSON-шаблон image.json) + Ansible provisioner.
Развёртывание ВМ: Ansible (deploy.yml).

## Состав образа
Ubuntu 24.04 LTS

Python 3, venv, Flask, Gunicorn

Код приложения в /opt/flaskapp

systemd-служба flaskapp.service

Nginx (порт 80 → 127.0.0.1:8000)

## Структура
image.json — шаблон Packer

deploy.yml — создание ВМ и проверка

playbooks/provisioner.yml — настройка образа

playbooks/files/app/ — код Flask

playbooks/templates/ — шаблоны systemd и Nginx

## Подготовка

```bash
export YC_TOKEN="<IAM-токен>"
export YC_FOLDER_ID="<id каталога>"
export YC_SUBNET_ID="<id подсети>"

packer plugins install github.com/hashicorp/yandex
packer plugins install github.com/hashicorp/ansible
```

## Сборка образа
```bash
packer validate image.json
packer build image.json
Сохраните ID созданного образа.
```

## Запуск ВМ
```bash
ansible-playbook deploy.yml -e yc_image_id="<ID_образа>"
Плейбук идемпотентен: повторный запуск не создаёт лишнюю ВМ. Включает и запускает flaskapp и nginx, проверяет HTTP 200.
```

## Проверка приложения
```bash
curl http://<публичный_IP_ВМ>/
```
На ВМ:

```bash
systemctl status flaskapp
systemctl status nginx
```