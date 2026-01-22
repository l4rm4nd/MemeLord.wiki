MemeLord builds and releases multi-arch Docker images automatically via a GitHub CI [on GHCR.IO](https://github.com/l4rm4nd/MemeLord/pkgs/container/memelord).

Therefore, you can use the pre-build images without building locally yourself.

# Versioning

MemeLord follows the [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) specification. 

Therefore, you will find `patch`, `minor` and `major` release version tags on GHCR.IO.

No one stops you from using the `latest` image tag but I recommend pinning a minor version series tag instead. This is safer for automatic upgrades and you still get recent patches as well as bug fixes. 

In short:

- Small code changes, bug fixes and refactorings will be released by bumping the patch version (e.g. from 1.4.1 to 1.4.2)
- New features will be released by bumping the minor version (e.g. from 1.4.1 to 1.5.0)
- Breaking changes will be released by bumping the major version (e.g. from 1.4.1 to 2.0.0)

# Docker Compose

An example Docker Compose file is provided in the repo's [docker directory](https://github.com/l4rm4nd/MemeLord/tree/main/docker).

To spawn MemeLord, follow these steps:

````
# create volume dir for persisted container data
mkdir -p ./volume-data/database ./volume-data/media 

# adjust ownership to www-data
sudo chown -R 33:33 volume-data/*

# spawn the container stack
docker compose -f docker-compose.yml up
````

Once the container is up and running, you can access the web portal at http://127.0.0.1:8000.

> [!WARNING]
> If you access MemeLord from a different URL than localhost or 127.0.0.1, you must set your FQDN via the env variable `DOMAIN`.
>
> Otherwise, you will observe CSRF and/or ALLOWED_HOSTS errors (e.g. `bad request (400)`).

> [!TIP]
> Instead of defining sensitive secrets as environment variables directly within the `docker-compose.yml` file, you can make use of a separate `env.example` file. This way, you do not disclose secrets in the YAML file itself.
>
> More information [here](https://docs.docker.com/compose/environment-variables/set-environment-variables/#use-the-env_file-attribute).

The default username is called `admin`. 

The default password is auto-generated. You can obtain the password via container logs:

````
docker compose -f docker-compose.yml logs -f
````

# Environment Variables

The MemeLord container takes various environment variables.

Please refer to the `env.example` file [here](https://github.com/l4rm4nd/MemeLord/blob/main/docker/env.example).


# Docker Volumes

MemeLord makes use of Docker bind mount volumes.

The Docker Compose file provided declares a two volume mappings. Here, the container's database and media folders are mapped to the Docker host server.

This is necessary to persist data over container restarts.

## Default Location

The default location where the container's database data is mounted on your Docker host server is:

````
./volume-data/database
````

Within this directory on your server, you will find:

- The `db.sqlite3` file if `sqlite3` is used as database engine (default)
- The `psql` directory, which holds your PostgreSQL database data if `postgres` is used as database engine

The default location where the container's media data (your uploads) is mounted on your Docker host server is:

````
./volume-data/media
````

Within this directory on your server, you will find:

- The media files you have uploaded

> [!NOTE]
> If you use a different storage provider than `local`, the uploaded media is stored at the storage provider.
>
> For `s3`, the data persists on the configured S3 bucket (e.g. on AWS or your Minio instance)

## Permissions

The container runs as low-privileged `www-data` user with UID/GID `33`. 

Therefore, you have to ensure proper permissions for the persistent database bind mount volume.

Otherwise, you will get the following errors:

- `sqlite3.OperationalError: unable to open database file`
- `django.db.utils.OperationalError: unable to open database file`

The following command should fix permission issues:

````bash
sudo chown -R 33:33 ./volume-data/*
````

# Storage Providers

MemeLord supports various storage providers. The default is `local`, which stores uploaded files onto the filesystem. 

Other options like S3, Dropbox, SFTP and more are documented [here](https://github.com/l4rm4nd/MemeLord/blob/main/STORAGE_BACKENDS.md).

> [!WARNING]
> Depending on your storage provider used, you may want to use the `CSP_IMG_SRC_EXTRA` env to whitelist additional CSP IMG sources.

# Reverse Proxy

The container exposes an unencrypted HTTP web service on TCP/8000. You can freely proxy to it. No specific setup required. Though, subdomain routing is recommended over path-related routing.

If a reverse proxy is used, you must set:

- `DOMAIN` to your FQDN
- `SECURE_COOKIES` optionally to `True` to get HSTS header enabled as well as the `Secure` cookie flag

Please check out the supported environment variables above for more information.

# Enabling Public Feed

A public feed can be enabled using the environment variable:

````
- ENABLE_PUBLIC_FEED=True
````

This will ask authenticated users during meme upload whether the meme shall be public. If selected to be public, a second approval modal is displayed to the user in the final step, indicating the risks. Once uploaded, the meme is public.

Public memes are displayed both in authenticated feeds for logged-in users as well as on the public feed on `/public` for anonymous users. The endpoint can be browsed by logged-in users too but does not provide benefits.

Anonymous users cannot inspect comments. They just see the image as well as upload date and author.

In case a meme was uploaded as public by accident, it must be deleted by the author to reverse the action.

# Troubleshooting

## Container Error Logging

You may find helpful error messages in the container logs:

````
docker compose logs -f
````

## Enabling Django Debug Mode

You can use the environment variable `DEBUG` and set it to `True`.

This way, if the Django web application is browsable, you will receive helpful debug messages in the browser in case something goes wrong. Also, the STDOUT Docker container logs will be more verbose and contain helpful debug information.

# Unraid Installation

For Unraid users there exists an official community app published by LRVT.

The template XML can be found [here](https://github.com/l4rm4nd/unraid-templates/tree/main/memelord).

## Install MemeLord

Choose the community app provided by LRVT and click `Install`. 

Then:

1. Ensure the latest MemeLord tag is defined at `Repository`.
2. Fill out your UNRAID IP or subdomain in the `DOMAIN` environment variable.

Afterwards, click `APPLY` to spawn the Docker container. This will pull the Docker image and start the container.

### Fix Permission Errors

The container will fail to start due to permission issues. That is normal on Unraid OS. 

To fix these permission issues, you have to adjust the share permissions and make the `www-data` user with UID/GID 33 an owner. 

Log into Unraid, spawn a terminal shell as root via the UI and execute this command:

````
chown -R 33:33 /mnt/user/appdata/memelord
````

Then restart the MemeLord docker container via the UI.

<img width="890" height="427" alt="image" src="https://github.com/user-attachments/assets/d645e832-1004-44b9-9765-a2c34c3a9564" />

Afterwards, MemeLord will be available on `http://<UNRAID-IP>:8000`.

### Obtain Login Credentials

The default admin password is auto-generated.

Just inspect the container logs and you will find them.

<img width="733" height="310" alt="image" src="https://github.com/user-attachments/assets/13b4659f-7b01-42e3-9f64-a94bfc3fda60" />
