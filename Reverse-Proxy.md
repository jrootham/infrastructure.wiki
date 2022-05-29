Nginx is used as a reverse proxy for backend servers. It translates https messages from the internet and translates them to an http message to the approprate port on localhost.

In the nginx config I need to add:

location /servers/voting { proxy_pass http://127.0.0.1:8000; }

location /servers/voting { proxy_pass http://127.0.0.1:8001; }

etc.
