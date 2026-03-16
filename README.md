# AWS Demo Web App

This repo contains a **very small Node/Express web app** that you can use to demo deployments to AWS.

It serves a single HTML page and exposes a simple health API endpoint.

## Running locally

```bash
npm install
npm start
```

Then open `http://localhost:3000` in your browser.

You can click **“Check API health”** to call `GET /api/health`.

### With Docker

Build and run with Docker:

```bash
docker build -t aws-demo-webapp .
docker run --rm -p 3000:3000 aws-demo-webapp
```

or using Docker Compose:

```bash
docker-compose up --build
```

## App structure

- `src/server.js` – Express server
  - Serves static files from `public/`
  - `GET /api/health` – returns JSON `{ status: "ok", environment: "<NODE_ENV or local>" }`
  - All other routes send `public/index.html`
- `public/index.html` – basic UI that calls `/api/health`
- `public/styles.css` – simple styling
- `package.json` – Node project metadata and scripts

## AWS deployment (EC2 with Docker Compose, Amazon Linux 2023)

These steps assume:
- You have an **EC2 instance running Amazon Linux 2023**
- You can open a shell on the instance (via EC2 Instance Connect, Session Manager, or another method)
- This repo is public on GitHub

1. **Ensure security group allows HTTP**
   - Inbound rule: **HTTP (80)** from `0.0.0.0/0` (for demo).

2. **On the instance shell: update and install Docker, Git, and Docker Compose plugin**

   ```bash
   # Update all packages
   sudo dnf update -y

   # Install Docker engine, Git, and the Docker Compose v2 plugin
   sudo dnf install -y docker git docker-compose-plugin

   # Enable and start the Docker service
   sudo systemctl enable docker
   sudo systemctl start docker
   ```

3. **Clone this repository**

   ```bash
   cd ~
   git clone https://github.com/rsvo/aws-demo.git
   cd aws-demo
   ```

4. **Adjust Docker Compose to expose port 80**

   In `docker-compose.yml`, ensure the `ports` section looks like this:

   ```yaml
   ports:
     - "80:3000"
   ```

5. **Start the app with Docker Compose**

   ```bash
   docker compose up -d --build
   ```

6. **Access the app**
   - Open `http://<EC2_PUBLIC_IP>` in your browser.
   - You should see the AWS demo web app UI.
   - Use the **“Check API health”** button to hit `GET /api/health`.

You can extend `docker-compose.yml` to add databases, caches, or other services as part of your AWS demo.

