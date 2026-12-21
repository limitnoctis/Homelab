# Runbook: Move a service to its own user

Goal: move a rootless Podman service from its current user to a dedicated user without reassigning permissions.

**Before you start:** take a snapshot of the VM.

## Why a simple copy does not work

Every user has its own subuid range on the host. A file owned by postgres (UID 999) inside a container is owned on the host by a UID from the old user's range. Copied with `cp` or `chown`, the UIDs would no longer match inside the new user's containers.

The solution is to archive and extract everything from the container's point of view. UID 999 then remains UID 999 inside the container, and the host UID follows automatically.

## 1. Create the user

```bash
sudo useradd -m -s /bin/bash <service>
sudo loginctl enable-linger <service>
```

`useradd` assigns the user its own subuid and subgid range. Linger keeps the user's services running without an active login.

Copy the old user's `~/.config/containers/containers.conf` to the same location in the new user's home. It contains the proxy settings for image pulls.

## 2. Stop the service as the old user

```bash
podman-compose down
```

Run the command in the service's directory. The data must not change while it is being archived.

## 3. Pack the data

**Bind mounts** (directories next to the compose file that the container writes to):

```bash
podman unshare tar -C ~/<service> -cpf /var/tmp/<service>.tar .
```

`podman unshare` runs `tar` inside the user's UID range, so ownership is stored as the container sees it.

**Named volumes** (managed by Podman):

```bash
podman volume export <project>_<volume> -o /var/tmp/<project>_<volume>.tar
```

Volumes that only hold a cache can be left behind.

**Podman secrets** belong to a single user and must be recreated. Write each secret's value to a file that only the old user can read, and delete the file once the secret has been recreated in step 5.

## 4. Hand the archives over

Move the archives into the new user's home directory and change their owner to the new user, with mode 600.

**The archives contain databases and keys.** Don't leave copies in `/var/tmp`.

## 5. Unpack as the new user

Switch to the new user. `sudo -u` isn't sufficient for rootless Podman, which requires a full user session:

```bash
sudo machinectl shell <service>@
```

Extract the bind mounts into the home directory:

```bash
podman unshare tar --no-overwrite-dir -C ~ -xpf ~/<service>.tar
```

`--no-overwrite-dir` keeps the home directory's own permissions (700).

Create and import each named volume:

```bash
podman volume create <project>_<volume>
podman volume import <project>_<volume> ~/<project>_<volume>.tar
```

The volume name must match what the compose file expects. `podman-compose` prefixes volume names with the directory name, which is now the new user's home directory.

Recreate each secret from its file with `podman secret create`, then delete the archives and the secret files.

## 6. Start

The container setup playbook installs the user unit `compose-up.service`, which runs `podman-compose up -d` for the user's stack. Enable it as the new user:

```bash
systemctl --user enable --now compose-up.service
```

I no longer use `podman-restart.service`. It only starts containers that already exist and have `restart: always`. `compose-up.service` starts the stack from the compose file, so after a reboot the containers run exactly as the file defines them.

## 7. Test and clean up

Test the service through the reverse proxy and reboot the VM once to confirm that it comes back up.

Only then remove the old user's volumes, networks, images and secrets. Its bind-mount directories are owned by subuids, so delete them as the old user with `podman unshare rm -rf`.
