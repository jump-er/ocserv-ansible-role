# ocserv

Ansible-роль: сборка [ocserv](https://www.infradead.org/ocserv/) из исходников и базовая настройка VPN (systemd, PAM/ocpasswd, sysctl, опционально NAT и self-signed TLS).

## Требования

- Ansible >= 2.14
- Debian bookworm/trixie или Ubuntu jammy/noble
- Привилегии root на целевом хосте (apt, systemd, iptables)

## Использование

```yaml
- hosts: vpn_servers
  gather_facts: true
  roles:
    - role: jump-er.ocserv   # или путь к каталогу роли
  vars:
    ocserv_nat_out_interface: eth0
    ocserv_passwd_users:
      - name: alice
        group: full
        password: "{{ vault_alice_password }}"
```

В `/etc/ocserv/config-per-group/` две политики доступа через VPN сервер:
- `full` - весь трафик (0.0.0.0/0)
- `blocked` только указанные IP/подсети

## Переменные

Полный список - в [defaults/main.yml](defaults/main.yml). Часто в использовании:

| Переменная | По умолчанию | Назначение |
|------------|--------------|------------|
| `ocserv_version` | `1.3.0` | Версия исходников |
| `ocserv_tcp_port` / `ocserv_udp_port` | `8443` | Порты |
| `ocserv_ipv4_network` / `ocserv_ipv4_netmask` | `192.168.140.0` / `255.255.255.0` | Пул клиентов |
| `ocserv_camouflage_secret` | (см. defaults) | Секрет camouflage |
| `ocserv_generate_self_signed_cert` | `true` | Генерация TLS на хосте |
| `ocserv_cert_san_dns` / `ocserv_cert_san_ips` | `localhost` / `[]` | SAN сертификата |
| `ocserv_nat_enabled` | `true` | MASQUERADE для клиентов |
| `ocserv_nat_out_interface` | `ens3` | Внешний интерфейс для NAT |
| `ocserv_passwd_users` | `[]` | Список `{name, group, password}` для `ocpasswd` |

Пароли в `ocserv_passwd_users` лучше хранить в vault.

