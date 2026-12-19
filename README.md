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


## Вывод логов

```
    yandex: Setting up proxy adapter for Ansible....
==> yandex: Executing Ansible: ansible-playbook -e packer_build_name="yandex" -e packer_builder_type=yandex --ssh-extra-args '-o IdentitiesOnly=yes' --extra-vars app_dir=/opt/flaskapp app_user=flaskapp app_port=8000 --scp-extra-args '-O' -e ansible_remote_tmp=/tmp/.ansible/tmp -e ansible_ssh_private_key_file=/tmp/ansible-key169429872 -i /tmp/packer-provisioner-ansible488522212 /home/alvinogradov/ansible/ansible-lab/playbooks/provisioner.yml
    yandex:
    yandex: PLAY [Provision Flask + Nginx image] *******************************************
    yandex:
    yandex: TASK [Gathering Facts] *********************************************************
    yandex: ok: [default]
    yandex:
    yandex: TASK [Install system packages] *************************************************
    yandex: changed: [default]
    yandex:
    yandex: TASK [Create application user] *************************************************
    yandex: changed: [default]
    yandex:
    yandex: TASK [Create application directories] ******************************************
    yandex: changed: [default] => (item=/opt/flaskapp)
    yandex: changed: [default] => (item=/opt/flaskapp/logs)
    yandex:
    yandex: TASK [Copy Flask application code] *********************************************
    yandex: changed: [default]
    yandex:
    yandex: TASK [Create Python virtual environment] ***************************************
    yandex: changed: [default]
    yandex:
    yandex: TASK [Install Python dependencies] *********************************************
    yandex: changed: [default]
    yandex:
    yandex: TASK [Install Gunicorn] ********************************************************
    yandex: changed: [default]
    yandex:
    yandex: TASK [Deploy systemd unit for Gunicorn] ****************************************
    yandex: changed: [default]
    yandex:
    yandex: TASK [Deploy Nginx reverse proxy configuration] ********************************
    yandex: changed: [default]
    yandex:
    yandex: TASK [Enable Nginx site] *******************************************************
    yandex: changed: [default]
    yandex:
    yandex: TASK [Remove default Nginx site (optional)] ************************************
    yandex: changed: [default]
    yandex:
    yandex: TASK [Enable and start Flask service] ******************************************
    yandex: changed: [default]
    yandex:
    yandex: TASK [Enable and start Nginx] **************************************************
    yandex: ok: [default]
    yandex:
    yandex: RUNNING HANDLER [reload systemd] ***********************************************
    yandex: ok: [default]
    yandex:
    yandex: RUNNING HANDLER [restart flaskapp] *********************************************
    yandex: changed: [default]
    yandex:
    yandex: RUNNING HANDLER [reload nginx] *************************************************
    yandex: changed: [default]
    yandex:
    yandex: PLAY RECAP *********************************************************************
    yandex: default                    : ok=17   changed=14   unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
    yandex:
==> yandex: Stopping instance...
==> yandex: Deleting instance...
    yandex: Instance has been deleted!
==> yandex: Creating image: ansible-lab-2026-12-19t18-31-26z
==> yandex: Waiting for image to complete...
==> yandex: Success image create...
==> yandex: Destroying boot disk...
    yandex: Disk has been deleted!
```