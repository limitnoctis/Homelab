# Runbook: Move a service from rootful Docker to rootless Podman

Goal: move a service from a Docker VM to an AlmaLinux host, running under its own rootless user.

## 1. Stop the service cleanly

```bash
sudo docker compose down
```

Run the command in the service's directory. Without `sudo` (or membership in the docker group), it fails and the service keeps running. An archive of a running database isn't reliable, so confirm that the containers have actually stopped before continuing.

SQLite databases may leave `-wal` and `-shm` files behind. This is fine as long as they are copied together with the database.

## 2. Pack the data

With rootful Docker, files in volumes belong to real UIDs on the host. Archive each volume's `_data` directory under `/var/lib/docker/volumes/` with `tar --numeric-owner`, so the UIDs are stored as numbers rather than user names.

Archive the service's directory, containing the compose file and its configuration files, separately.

Restrict all archives to mode 600, since they contain databases and keys.

## 3. Transfer

If the old and new hosts are in networks that can't reach each other, copy the archives through your own machine:

```bash
scp -3 admin@<old-host>:/tmp/<archive>.tar admin@<new-host>:/var/tmp/
```

## 4. Import as the new user

Create the user and import the data as described in [Move a service to its own user](migrate-service-to-own-user.md), steps 1, 4 and 5. Files from the compose directory belonged to your own user on the old host and can be extracted normally. Volumes are imported with `podman volume import`, which maps the stored UIDs into the new user's range.

## 5. Fix the volume's root directory

The import sets the ownership of the contents, but the volume's top-level directory still belongs to root inside the container. A service that creates new files there fails; SQLite, for example, reports "attempt to write a readonly database".

Set the owner of the volume directory to the UID the container runs as:

```bash
podman unshare chown <container-uid>:<container-gid> <volume-directory>
```

## 6. Adjust the compose file

| Docker | Podman |
|---|---|
| Short image names such as `grafana/grafana` | Fully qualified names including the registry and a fixed version tag, such as `docker.io/grafana/grafana:<version>`. Podman doesn't guess the registry, and I avoid `latest`. |
| `restart: unless-stopped` | `restart: always`, so Podman restarts a crashed container. After a reboot, `compose-up.service` starts the stack |
| Ports published on all interfaces | Ports bound to the host's own IP |
| Bind mounts without options | Add `:Z` to every bind mount so SELinux allows the container to read it |
| External or named networks | The default network with the driver option `isolate: "true"` |

Configuration files that the container reads while running under its own UID need read permission for "others". The home directory, with mode 700, still keeps other users out.

## 7. Start and switch over

Start the service as described in step 6 of [Move a service to its own user](migrate-service-to-own-user.md), then [expose it](expose-service.md) and update everything that used the old address: proxy hosts, log shippers and dashboards.

Keep the old VM shut down for a few days before deleting it.
