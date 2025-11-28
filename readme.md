# Real Madrid Mini Website

This project deploys a simple static Real Madrid fan website on Kubernetes using an Nginx container.

## 📁 Project Structure

```
.
├── deployment.yaml   # Kubernetes Deployment
├── service.yaml      # Kubernetes Service (NodePort)
├── index.html        # Main website file
├── styles.css        # CSS styling
```

## 🚀 Deployment

The website is deployed through a Kubernetes **Deployment** that runs two replicas of an Nginx-based container serving the static website.

### Deployment Highlights

* **Image:** `jayd87/real-madrid:latest`
* **Replicas:** 2
* **Port:** 80

## 🌐 Service

A **NodePort Service** exposes the website externally.

* **NodePort:** `30082`
* Accessible via: `http://<node-ip>:30082`

## 🖥️ Website Contents

The static website includes:

### 🏆 Club History

A brief summary of Real Madrid's origins and legacy.

### 🎖️ Achievements

A list of major titles including:

* 15 UEFA Champions League titles
* 35 La Liga titles
* 20 Copa del Rey trophies

### ⚽ Famous Players

Featuring legendary players such as:

* Cristiano Ronaldo
* Zinedine Zidane
* Raúl González
* Luka Modrić

## 🎨 Styles

The site uses a simple CSS file including basic layout and colors.

## 📦 Building Your Own Image

If building your own Docker image, a typical Dockerfile might look like:

```dockerfile
FROM nginx:latest
COPY . /usr/share/nginx/html
```

## 📌 Notes

* Ensure your Kubernetes cluster allows NodePort access.
* Update the container image reference if pushing your own version.

## ⚡ Powered by Kubernetes

Enjoy exploring and customizing this lightweight Real Madrid fan website!
