First, launch [RabbitMQ](https://hub.docker.com/_/rabbitmq/) (message broker) and [Redis](https://hub.docker.com/_/redis/) (results data base) containers.

    docker run -d --hostname my-rabbit -p 5672:5672 --name ict-rabbit rabbitmq:alpine

    docker run -d --hostname my-redis -p 6379:6379 --name ict-redis redis:alpine

By specifying *image:alpine*, the chosen image will be based on [Alpine](https://alpinelinux.org/) which is a lightweight Linux distibution. Images based on Alpine are usually smaller than other distributions.

The *-p 0000:9999* option allow us to link ports between containers (9999) and host (0000). 5672 and 6397 are the defaults ports for respectively RabbitMQ and Redis.

Then, launch the orchestrator container specifying the RabbitMQ host address.

    docker run -it --rm --env ICT_RUN_FILE=<schedule_file> ICT_SCE_FILE=<config_file> ICT_HOST=<rabbitmq_redis_host_address> integrcity/orchestrator

For the DemoGA's scenario: 

    docker run -it --rm --env ICT_RUN_FILE=run.json --env ICT_SCE_FILE=sce.json --env ICT_HOST=172.17.0.1 integrcity/orchestrator

For the sake of simplicity, all the <config_file>, <schedule_file> and <wrap_file> have been already added to the orchestrator and fmu_node images. For next simulations, those files can be transfered to containers at run time by mounting volumes between host and containers, more on data management in containers [here](https://docs.docker.com/engine/tutorials/dockervolumes/). To get the path for the different scenario files, please check the Dockerfiles used to create IntegrCiTy images [here](https://github.com/IntegrCiTy/Dockerfiles).

Wait for the orchestrator node to be running (waiting for nodes connections) and finally, launch all the simulation nodes, specifying each time the name of the dedicated wrapper file, the RabbitMQ and the Redis host addresses via environment variables *--env* option (for now the two containers needs to be on the same host). 

    docker run -d --rm --env ICT_HOST=<rabbitmq_redis_host_address> --env ICT_FILE=<wrap_file_name> integrcity/node

For the DemoGA's scenario: 

    docker run -it --rm --env ICT_FILE=hp_central.py --env ICT_HOST=172.17.0.1 integrcity/node

The *-d* option allow to detach from the container, so it will run in background and logs will not be directly available. If you use the *-it* option, the container is launch in interactive mode and stay connected to the container. You will need to open a new terminal to run other containers, more on *run* command options [here](https://docs.docker.com/engine/reference/run/).

When all the simulation nodes have acknowledge to the orchestrator via the message broker, the simulation start.