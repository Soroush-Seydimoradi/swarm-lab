# Swarm Lab: Vagrant + Ansible + Docker Swarm

## معماری

| ماشین | IP | نقش |
|---|---|---|
| control | 192.168.56.9 | اجرای Ansible |
| manager1 | 192.168.56.10 | Swarm Manager |
| worker1 | 192.168.56.11 | Swarm Worker |
| worker2 | 192.168.56.12 | Swarm Worker |

## ابزارها

- **Vagrant**: ساخت ماشین‌های مجازی
- **Ansible**: نصب Docker و ساخت Swarm
- **Docker Swarm**: اجرای کانتینرها روی چند ماشین

## پیش‌نیازها

- VirtualBox
- Vagrant

## اجرا

```bash
git clone https://github.com/Soroush-Seydimoradi/swarm-lab.git
cd swarm-lab
vagrant up
```

## تست

مرورگر: http://192.168.56.10:8080

```bash
vagrant ssh manager1 -c "docker node ls"
vagrant ssh manager1 -c "docker service ps demo_web"
```

## پاک کردن

```bash
vagrant destroy -f
```
