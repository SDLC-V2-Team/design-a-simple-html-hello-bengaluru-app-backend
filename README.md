# Hello Bengaluru

A simple static HTML page that displays "Hello Bengaluru" with a stylish UI.

## How to run

### Option 1: Python built-in server
```bash
python3 -m http.server 8080
```
Then open http://localhost:8080 in your browser.

### Option 2: Docker (nginx)
```bash
docker build -t hello-bengaluru .
docker run -p 8080:80 hello-bengaluru
```

### Option 3: Any static file server
Just serve the `index.html` file using any HTTP server (e.g., nginx, Apache, Node.js serve, etc.)

## Project structure
- `index.html` – single-page application containing all styles and markup.
- `Dockerfile` – optional containerization using nginx alpine.
