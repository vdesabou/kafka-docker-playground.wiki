### Requirements

You just need to have [docker](https://docs.docker.com/get-docker/) and [docker-compose](https://docs.docker.com/compose/install/).

### Recommended Docker settings

![Diagram](https://github.com/vdesabou/kafka-docker-playground/blob/4c3e6d481fcff7353a64e666d09f0921153a70e1/ccloud/ccloud-demo/images/docker-settings.jpg?raw=true)

### Running on AWS EC2 instance

If you want to run it on EC2 instance, you can use the AWS CloudFormation template provided [here](cloudformation/README.md).

### Default Confluent Platform version

ℹ️ By default Confluent Platform version 6.0.1 is used, but you can test with another version (greater or equal to 5.0.0) simply by exporting `TAG` environment variable:

Example:

```bash
export TAG=5.5.1
```

### Default Connector version

ℹ️ By default, latest version of connectors is used (see the versions used [here](https://github.com/vdesabou/kafka-docker-playground-connect)), but you can test with another version (except for CouchBase connector) simply by exporting `CONNECTOR_TAG` environment variable:

Example:

```bash
export CONNECTOR_TAG=1.2.1
```