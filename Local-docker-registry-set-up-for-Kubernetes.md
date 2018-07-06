https://docs.docker.com/registry/deploying/

#Set up a docker reposts using default docker registry image
docker run -d -p 5000:5000 --restart=always --name registry registry:2

#update the docker client machine config to use the newly created docker registry on HTTP port. Run this on all nodes wherever you are running docker.
vi /etc/docker/daemon.json 
{
    "insecure-registries" : [ "registeyhost:5000" ]
}


#Restart docker
sudo systemctl daemon-reload
sudo systemctl restart docker

#Push the locally build docker image to newly created repo.
docker tag java.springboot  registeyhost:5000/java.springboot
docker push registeyhost:5000/java.springboot