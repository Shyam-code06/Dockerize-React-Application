## Docker (Development)

This project includes a `dockerfile` that runs the Vite dev server inside a container.

### Build the image

```sh
docker build -t my-react-app .
```

### Run the container

```sh
docker run --rm -it -p 5173:5173 my-react-app
```

Then open http://localhost:5173 in your browser.

