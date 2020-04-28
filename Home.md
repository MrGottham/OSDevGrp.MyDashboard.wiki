## Create image and run the image in a container
Build with docker: `docker build -t dashboard -f OSDevGrp.MyDashboard.Web.Dockerfile .`<br>
Run with docker: `docker run -p 8080:80 -it dashboard -d`<br>
<br>
Build and run with docker-compose: `docker-compose up --build -d`<br>
Secrets within the docker-compose file can be modified before running: `docker-compose`<br>

## Tag image and upload to a container registry:
Tag image with: `docker tag [Image ID] [Container Registry]/[Image ID]`<br>
Push image with: `docker push [Container Registry]/[Image ID]`