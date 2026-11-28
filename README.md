# Swarm Lab: Vagrant + Ansible + Docker Swarm

یه پروژه‌ی Infrastructure as Code که با یک دستور (`vagrant up`) یه کلاستر
Docker Swarm کامل می‌سازه و یه برنامه با ۳ replica روش اجرا می‌کنه.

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
- حداقل ۴ گیگابایت RAM آزاد

## اجرا

```bash
git clone https://github.com/USERNAME/swarm-lab.git
cd swarm-lab
vagrant up
```

## تست

مرورگر: http://192.168.56.10:8080 (چند بار Refresh کن)

```bash
vagrant ssh manager1 -c "docker node ls"
vagrant ssh manager1 -c "docker service ps demo_web"
```

## پاک کردن

```bash
vagrant destroy -f
```

## نکته‌ی امنیتی

پسوردها (`vagrant`) فقط برای محیط آموزشی هستن. در دنیای واقعی
از کلید SSH و Ansible Vault استفاده کنید.