# Introduction

__ecx__ uses a concept of __flows__ where a __flow__ defines a request's path from a load balancer listener rule (EC2), to a target group (EC2), to a service (ECS). 

Assuming you already have an ECS cluster with at least one infrastructure, you can deploy a flow using __ecx__ commands.

The first thing you need to do is writing your JSON files for:

- load balancers
- target groups
- listeners
- listener rules
- task definitions
- and/or services

# Commands

For each command, you can use the flag `--help` or `-h` to get a description and list the available options.

## ecx

The root command helps you deploying a flow.

### Usage
```sh
ecx
```

## apply

Apply an [ecx.yaml](https://github.com/demingongo/ecx/wiki/Examples#ecxyaml) project file.

### Usage
```sh
ecx apply
```

## update-service

Update an ECS service.

### Usage
```sh
ecx update-service --cluster <cluster-name>
```
```sh
ecx update-service --cluster <cluster-name> --service <ecs-service-arn>
```