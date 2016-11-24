While the provided `docker-compose` file is useful for quickly running your own lesspass instance, it doesn't work well if you are already running other web applications on the same machine, due to port conflicts (`80`/`443`) with the `nginx` proxy of the compose file.

### Solution Overview

A solution to this is to:

1. remove the nginx part from the compose file ;
1. and use your own proxy/webserver for proxying traffic to the lesspass frontend and backend.

### Step-by-step
Here are the steps you need to do when using `HAProxy`, also running in `docker`. This should work in a similar way for e.g. a new virtual host in Apache webserver:

1. Remove `nginx` from the compose file, we don't need that anymore ;
2. Without further configuration the containers started by a compose file share a new docker network. Since we want to connect to the lesspass containers from another docker container, we need to run them in the same network as the proxy container. Usually this means we need to use network mode `bridge`. In order to make the lesspass containers use the same network mode, add this line to every service in the compose file: `network_mode: "bridge"`.
3. Link your `proxy` container to the lesspass `frontend` and `backend`, for instance

        docker run --name proxy -d -p 80:80 -p 443:443 --link lesspass_backend_1 --link lesspass_frontend_1 # adjust to need
4. Now you need to proxy traffic on path `/admin` and `/api` to the lesspass `backend` on port `8000`, and everything else to the lesspass `frontend` on port `8080`. For `HAProxy` this might look like this:

        frontend https
            ...
            acl lesspass hdr_end(host) -i lesspass.example.com
            acl lesspass-backend path_beg /api /admin
    
            use_backend lesspass-backend if lesspass lesspass-backend
            use_backend lesspass-frontend if lesspass
    
    
        backend lesspass-backend
            server lesspass-backend lesspass_backend_1:8000
    
        backend lesspass-frontend
            server lesspass-frontend lesspass_frontend_1:8080
