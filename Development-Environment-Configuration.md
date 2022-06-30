### Pipeline Description

For the development stage, at this point, our focus has been directed on implementing a primary version of this component, including on the pipeline, a dummy OSM, a dummy VS, and a dummy component that interacts with a python client responsible to produce data and redirect to the respective dummy Kafka topic.

<p align="center">
  <img src="https://user-images.githubusercontent.com/32877599/110475056-4ee73a80-80d8-11eb-9756-b82e3c162688.png" />
</p>

Currently, our pipeline is composed of five main steps, each one held for:
1. VS sends to MDA a __configuration__ with dynamic variables specifying the monitored metrics 
2. MDA fetches from OSM the __metric values__ 
3. Metric __aggregation__, via TimescaleDB aggregation operation (if the case)
4. __Hash/signing__ data with operator's key making use of SHA256 and RSA algorithms
5. __Inject__ data into a DL Kafka Topic

### Deployment Instructions
This section covers all the requirements a developer may have to deploy the development scenario.

#### Additional Prerequisites
To run this component in production, the following actions are needed:
* Create a ".env" environment variable file from the template.
* Install PostgreSQL database. For Ubuntu 20.04, to use the apt repository, follow these steps:
```
# Create the file repository configuration:
sudo sh -c 'echo "deb http://apt.postgresql.org/pub/repos/apt $(lsb_release -cs)-pgdg main" > /etc/apt/sources.list.d/pgdg.list'

# Import the repository signing key:
wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -

# Update the package lists:
sudo apt-get update

# Install the latest version of PostgreSQL.
sudo apt-get -y install postgresql

# If you want to install a specific version, you can use postgresql-version instead of postgresql. For example, to install PostgreSQL version 12, you use the following command:
sudo apt-get install postgresql-12

# When you installed PostgreSQL, the installation process created a user account called postgres associated with the default postgres role. To connect to PostgreSQL using the postgres role, you switch over to the postgres account on your server by typing:
sudo -i -u postgres

# It will prompt for the password of the current user. You need to provide the password and hit the Enter keyboard.
```
* Run the kafka compose with:
```
$ docker-compose -f docker-compose-kafka.yml up --build
```

#### Deploy components

##### Deploy in Docker
To build and up the container we have:
```
$ docker-compose -f docker-compose-development.yml up --build
```
 * **Note:** If you want to deploy only one component, you can use:
```
$ docker-compose -f docker-compose-development.yml up --build <component_name>
```

##### Deploy in Kubernetes
To run the Kubernetes component, we first need to create secret kubernetes with the environment variables. To do so use the following command:
```
$ kubectl create secret generic env-file --from-env-file=.env
```
Then, to run the service we can use:
```
$ kubectl apply -f kubemanifests-development.yaml
```
To stop services and clear secrets, do:
```
$ kubectl delete -f kubemanifests-development.yaml
$ kubectl delete secret env-file
```
