```
mkdir my-app
cd my-app
vi Dockerfile
docker build -t my-app .
docker images
docker tag my-app gcr.io/my-google-project-id/my-app
docker images
gcloud docker push gcr.io/my-google-project-id/my-app
docker run -d -p 8080:8080 my-app 8080
```