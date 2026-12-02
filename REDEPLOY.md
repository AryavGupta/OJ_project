# Bringing codeon.co.in back

Taken down on 2026-12-02 to get the AWS bill to ₹0. The server and the ECR image repos were deleted, so this guide rebuilds from scratch. Takes about 30–45 minutes.

## What's gone, and what's kept

Deleted on AWS (account 711387107308, region Asia Pacific (Mumbai) / ap-south-1):
- EC2 instance `OJ_project_codeon` (t2.micro, Amazon Linux 2023) and its 18 GB disk
- ECR repos `oj_project-frontend`, `oj_project-backend`, `oj_project-compiler`

Kept on AWS (all free):
- EC2 key pair for `keys/OJ_project_codeon.pem`
- The instance's security group (ports 22/80/443)
- IAM access key `oj_project_backend` (deactivated). Not needed for this guide.

Kept elsewhere:
- **Database**: MongoDB Atlas (`cluster0.nqbi7gw.mongodb.net`). Never on AWS, so users and problems are untouched. If Atlas has paused the free cluster for inactivity, resume it in the Atlas dashboard first.
- **Code**: GitHub `AryavGupta/OJ_project`, branch `main`. Identical to what was running.
- **`.env`**: this folder's `.env` is identical to production's.
- **`server-backup/`** in this folder (gitignored, holds secrets, so don't commit it):
  - `codeon-images.tar.gz` (406 MB): the three exact Docker images that were running. Lets you skip building.
  - `codeon-config.tgz`: the server's `oj_deploy/` (compose + `.env`), `/etc/nginx` config, `/etc/letsencrypt` (SSL cert + renewal config), and the build folders.
  - `config/`: the same files unpacked, for reading. The nginx site config is `config/etc/nginx/conf.d/codeon.conf`.

Running cost once it's back: about ₹1,600/month (t2.micro + public IP + disk, incl. GST).

## Steps

Run the local commands in PowerShell from `C:\Users\aryav\AlgoDevSeason\OJ_project`.

### 1. Launch a server
AWS Console → top-right region **Asia Pacific (Mumbai)** → EC2 → **Launch instance**:
- Name: `OJ_project_codeon`
- AMI: **Amazon Linux 2023** (64-bit x86)
- Instance type: **t2.micro**
- Key pair: pick the existing one that matches `OJ_project_codeon.pem`
- Network settings → **Select existing security group** → the old one (it allows 22/80/443). If it's gone, create one allowing SSH (22) from My IP, HTTP (80) and HTTPS (443) from anywhere.
- Storage: **12 GB gp3** (the app used ~6 GB)
- Launch.

### 2. Give it a fixed IP
EC2 → Elastic IPs → **Allocate Elastic IP address** → Allocate → tick it → Actions → **Associate** → pick the instance → Associate. Note the IP (`<IP>` below).

### 3. Point the domain at it
At the registrar for codeon.co.in → DNS → set the **A records** for `codeon.co.in` and `www` to `<IP>`. Do this now so it propagates while you set up. Check with `nslookup codeon.co.in`.

### 4. SSH in
Windows rejects the key if its permissions are too open, so use a locked-down copy:
```powershell
Copy-Item keys\OJ_project_codeon.pem $env:TEMP\codeon.pem -Force; icacls $env:TEMP\codeon.pem /inheritance:r /grant:r "$(whoami):R"
```
```powershell
ssh -i $env:TEMP\codeon.pem ec2-user@<IP>
```
The user is **`ec2-user`**, not `ubuntu`.

### 5. Install Docker, Compose, nginx, certbot (on the server)
```bash
sudo dnf install -y docker nginx certbot python3-certbot-nginx
sudo systemctl enable --now docker nginx
sudo usermod -aG docker ec2-user
mkdir -p ~/.docker/cli-plugins
curl -SL https://github.com/docker/compose/releases/download/v2.27.0/docker-compose-linux-x86_64 -o ~/.docker/cli-plugins/docker-compose
chmod +x ~/.docker/cli-plugins/docker-compose
exit
```
Then SSH back in (so the docker group applies) and check: `docker compose version`.

### 6. Upload the backup (from your PC)
```powershell
scp -i $env:TEMP\codeon.pem server-backup\codeon-config.tgz server-backup\codeon-images.tar.gz ec2-user@<IP>:/tmp/
```
406 MB, a few minutes.

### 7. Restore config and images (on the server)
```bash
sudo tar xzf /tmp/codeon-config.tgz -C /
sudo chown -R ec2-user:ec2-user ~/oj_deploy ~/oj_build ~/oj_build_fe
gunzip -c /tmp/codeon-images.tar.gz | docker load
cd ~/oj_deploy && docker compose -f docker-compose.prod.yml --env-file .env up -d
docker ps
```
Three containers should be up: `oj-frontend`, `oj-backend`, `oj-compiler`. The `.env` still names the old ECR images; that's fine because `docker load` restored them under those exact names, so compose uses them locally and never contacts ECR.

### 8. nginx + SSL
```bash
sudo nginx -t && sudo systemctl reload nginx
```
The restored config already points at the restored cert. Let's Encrypt certs last 90 days, and this one was last renewed before 2026-12-02, so it has probably expired by the time you read this. Once DNS from step 3 resolves to `<IP>`:
```bash
sudo certbot renew --force-renewal
sudo systemctl reload nginx
sudo systemctl enable --now certbot-renew.timer
```
If `certbot renew` fails, start fresh: `sudo certbot --nginx -d codeon.co.in -d www.codeon.co.in`.

### 9. Check
Open https://codeon.co.in, log in, and submit a solution (this exercises frontend → backend → compiler → Atlas). Debug with `docker compose -f docker-compose.prod.yml logs backend`.

## Shipping new code later
ECR is gone, so build on the server instead of pushing images:
```bash
git clone https://github.com/AryavGupta/OJ_project.git ~/src   # or: cd ~/src && git pull
cd ~/src
R=711387107308.dkr.ecr.ap-south-1.amazonaws.com
docker build -t $R/oj_project-backend:latest ./backend
docker build -t $R/oj_project-compiler:latest ./compiler
docker build -t $R/oj_project-frontend:latest --build-arg VITE_API_URL=https://codeon.co.in/api --build-arg VITE_COMPILER_URL=https://codeon.co.in/compiler ./frontend
cd ~/oj_deploy && docker compose -f docker-compose.prod.yml --env-file .env up -d
```
The tags keep the old ECR names only so `.env` doesn't need editing. The `VITE_*` URLs are baked into the frontend at build time (`frontend/Dockerfile` takes them as build args). The frontend build may run out of memory on a t2.micro; if it does, build locally and copy over with `docker save` / `docker load` like step 6–7.

## Taking it down again (to ₹0)
1. Back up anything changed on the server (`~/oj_deploy/.env`, `/etc/nginx/conf.d/codeon.conf`, `/etc/letsencrypt`).
2. EC2 → Instances → Instance state → **Terminate (delete) instance**. Then EC2 → Volumes: make sure no volume is left (delete it if one is).
3. Elastic IPs → tick the IP → Actions → **Disassociate**, then **Release**. An unreleased Elastic IP is billed even with no server.
4. Point the A records away (or delete them) so the domain doesn't aim at an IP AWS gives to someone else.
5. Next month's bill page should show ₹0.
