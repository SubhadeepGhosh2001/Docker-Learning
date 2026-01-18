# 🐳 Docker Learning

This repository contains my hands-on learning and experiments with **Docker**, focusing on understanding how containers work, how images are built, and how Docker helps in building consistent development and deployment environments.

---

## 📌 Topics Covered

- What Docker is and why it is used
- Image vs Container
- How containers run on the host OS kernel
- Writing Dockerfiles
- `docker build` vs `docker buildx`
- Multi-platform builds
- Docker Hub authentication and image push
- Common Docker errors and fixes

---

## 🧠 Core Concepts

### Image vs Container
- **Image**: Read-only blueprint
- **Container**: Running instance of an image

---

### Does Docker run its own OS?
No.  
Containers share the **host OS kernel**. Docker only provides isolation using namespaces and cgroups.

---

## 🛠️ Sample Dockerfile (Node.js)

```dockerfile
FROM node:latest

RUN npm install -g nodemon

WORKDIR /app

COPY . .

RUN npm install

EXPOSE 4000

CMD ["npm", "run", "dev"]
