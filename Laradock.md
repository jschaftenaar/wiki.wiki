Updates to env file
```DATA_SAVE_PATH=~/.laradock/data/someproject
WORKSPACE_INSTALL_NODE=true
WORKSPACE_INSTALL_YARN=true
WORKSPACE_SSH_PORT=4014
NGINX_HOST_HTTP_PORT=4011
NGINX_HOST_HTTPS_PORT=4012
APACHE_HOST_HTTP_PORT=4011
APACHE_HOST_HTTPS_PORT=4012
MYSQL_PORT=4013```

updates to docker-compose.yml file, workspace section
```      ports:
        - "${WORKSPACE_SSH_PORT}:22"
        - "4015:4395"```