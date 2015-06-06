### **Настройки конфигурационного файла supervisor**

[program:appserv]
user=www-data
command=celery worker -A app -Q appserv -f logs/celery/appserv.log -l info --autoscale=2,1

[program:dbserv]
user=www-data
command=celery worker -A app -Q dbserv -f logs/celery/dbserv.log -l info --autoscale=2,1

[program:notify]
user=www-data
command=celery worker -A app -Q notify -f logs/celery/notify.log -l info --autoscale=2,1

[program:prcserv]
user=www-data
command=celery worker -A app -Q prcserv -f logs/celery/prcserv.log -l info --autoscale=2,1

[program:prcauto]
user=www-data
command=celery worker -A app -Q prcauto -f logs/celery/prcauto.log -l info --autoscale=2,1 --maxtasksperchild=1

[program:prcman]
user=www-data
command=celery worker -A app -Q prcman -f logs/celery/prcman.log -l info --autoscale=2,1 --maxtasksperchild=1

[program:celerybeat]
user=www-data
command=celery beat -A app -s logs/celery/celerybeat-schedule -f logs/celery/celerybeat.log --pidfile=tmp/celerybeat.pid -l info
