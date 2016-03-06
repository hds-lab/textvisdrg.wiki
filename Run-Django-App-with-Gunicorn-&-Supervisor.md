http://agiliq.com/blog/2014/05/supervisor-with-django-and-gunicorn/
http://michal.karzynski.pl/blog/2013/06/09/django-nginx-gunicorn-virtualenv-supervisor/
https://gist.github.com/Atem18/4696071
https://github.com/rfk/django-supervisor/issues/8


in the path ~/textvisdrg/msgvis
```
python manage.py supervisor &
```

The supervisor in the project is django-supervisor
https://github.com/rfk/django-supervisor

With django-supervisor, each supervisor need a different port to run, otherwise it will shows up the following message:
```
Error: Another program is already listening on a port that one of our HTTP servers is configured to use. Shut this program down first before starting supervisor.
```

The supervisor port can be specified in .env file by
```
SUPERVISOR_PORT=<designed_port>
```

To automatically run supervisor after the system boots:
https://lincolnloop.com/blog/automatically-running-supervisord-startup/
Currently it is through a .conf file under /etc/init, similar to:
https://github.com/rfk/django-supervisor/issues/8


=============

The Gunicorn port is also specified in .env by
```
PORT=<designed_port>
```

Make sure the upstream in the /etc/nginx/conf.d is referencing to the same port of Gunicorn port.
Also, make sure the ALLOW_HOSTS has the domain name we specify in the nginx configuration files.

For static files, make sure the STATIC_ROOT in the .env matches root in the nginx configuration file.
Note that STATIC_ROOT will have /static as suffix, while the root in the nginx conf will not.
e.g., If _STATIC_ROOT=/var/www/project/static_, then root will be _/var/www/project_.

=================

The final step should be
```
fab supervisor &
```