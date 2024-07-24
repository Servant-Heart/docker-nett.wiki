# Prerequisites
1. [Having set up NETT in Docker.](https://github.com/Servant-Heart/docker-nett/wiki/Setting-up-NETT-in-Docker)
2. Having the NETT compose stack running. You can use `docker ps` to verify that they are running. 
3. Have commit `a5b4fc2` from `main`. This commit adds the following lines to `moodle/Dockerfile`
    ```
    # setup php error reports
    RUN echo "log_errors = On" >> /usr/local/etc/php/php.ini
    RUN echo "error_log = /var/log/apache2/error.log" >> /usr/local/etc/php/php.ini
    ```
    By default, `error_log` is blank. These lines ensure that logs are streamed to `/var/log/apache2/error.log`, which itself is a symlink to `/dev/stderr`. 

# Steps
- If you started your containers without the `-d` flag, you should have seen the setup logs. Error reports will also be streamed here.
- If you started your containers with `docker compose up -d`, or are wanting to access the logs from another shell session, you can use the following command to follow the logs. 
    ```
    docker logs -f nett
    ```

# A Note About Timezones
NETT generally uses UTC time. This is because Sierra Leone uses GMT. The times on the logs will be in UTC, and therefore are unlikely to match your computer's time. 