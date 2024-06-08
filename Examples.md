# ecx.yaml

```yaml
# header
api: ecx
apiVersion: 0.1

# elbv2 target groups
#
# If a target group already exists with the same
# name, it won't create it and will use the already
# existing as a reference
targetGroups:
  - key: tg-app # optional reference
    value: targetgroups/tg-app.json
  - key: tg-app2 # optional reference
    value: targetgroups/tg-app2.json

# elbv2 load balancers
#
# If a load balancer already exists with the same
# name, it won't create it and will use the already
# existing as a reference
loadBalancers:
  - key: alb # optional reference
    value: loadbalancers/alb.json

# elbv2 listeners
listeners:
  - value: listeners/httplistener.json
    loadBalancer: ref:alb # use referenced load balancer or load balancer arn or defined in the JSON file
    targetGroup: ref:tg-app2 # use referenced target group or target group arn or defined in the JSON file
    rules:
      - value: rules/rule.json
        priority: 1
        targetGroup: ref:tg-app

# cloudwatch log groups
logGroups:
  - group: /etc/app
    retention: 1
  - group: /etc/app2

# ecs task definitions
taskDefinitions:
  - taskdefinitions/taskdefinition.json
  - taskdefinitions/taskdefinition2.json

# flows:
#
# A flow could be
# - rules, targetGroup and service
# - rules and targetGroup
# - targetGroup and service
# - targetGroup
# - or service
#
# If you specify "targetGroup" and "service",
# the service should have a container port mapping 
# named "http" in its task definition.
flows:
  - service: services/service1.json
    targetGroup: ref:tg-app # use referenced target group or load balancer arn
  - service: services/service2.json
    targetGroup: ref:tg-app2
    healthCheckGracePeriodSeconds: 300 # required if "targetGroup" is defined and if that property isn't already defined in "services/service2.json"
```

If you would rather define the listener `rules` in the `flow` section, you can:
```yaml
...

# elbv2 listeners
listeners:
  - key: http-alb # reference
    value: listeners/httplistener.json
    loadBalancer: ref:alb # use referenced load balancer or load balancer arn or defined in the JSON file
    targetGroup: ref:tg-app2 # use referenced target group or target group arn or defined in the JSON file

flows:
  - service: services/service1.json
    targetGroup: ref:tg-app # use referenced target group or load balancer arn
    rules:
      - value: rules/rule.json
        priority: 1
        listener: ref:http-alb # use referenced listener or listener arn
  - service: services/service2.json
    targetGroup: ref:tg-app2
    healthCheckGracePeriodSeconds: 300 # required if "targetGroup" is defined and if that property isn't already defined in "services/service2.json"
```

## header

Required.

```yaml
api: ecx
apiVersion: 0.1
```

## flows

List of flows to deploy.
- `service`: path to the JSON file defining the ecs service.
- `healthCheckGracePeriodSeconds`: Optional. Can be defined in the JSON file of the service (**healthCheckGracePeriodSeconds**). It is required (in the JSON file or ecx.yaml) if a target group is defined.
- `targetGroup`: Optional. Can be defined in the JSON file. If defined in _ecx.yaml_, its value should be a reference (_`ref:`_) or a path to a JSON file defining the target group.
- `rules`: Optional. List of listener rules.
    - `value`: path to the JSON file defining the rule.
    - `priority`: Optional. Can be defined in the JSON file (**Priority**). The rule priority in the listener.
    - `listener`: Optional. Can be defined in the JSON file (**ListenerArn**). If defined in _ecx.yaml_, its value should be a listener arn or a reference (_`ref:`_).

```yaml
flows:
  - service: services/service1.json
    targetGroup: ref:tg-app
    rules:
      - value: rules/rule.json
        priority: 1
        listener: ref:http-alb
  - service: services/service2.json
    targetGroup: ref:tg-app2
    healthCheckGracePeriodSeconds: 300
```

## listeners

List of listeners to create.
- `value`: path to the JSON file defining the listener.
- `key`: Optional. Can be used to reference that listener elsewhere in the file.
- `loadBalancer`: Optional. Can be defined in the JSON file (**LoadBalancerArn**). If defined in _ecx.yaml_, its value should be a load balancer arn or a reference (_`ref:`_).
- `targetGroup`: Optional. Can be defined in the JSON file (**TargetGroupArn**). If defined in _ecx.yaml_, its value should be a target group arn or a reference (_`ref:`_). It will be used as a forward target for the default rule of the listener.
- `rules`: Optional. List of rules for the listener.
    - `value`: path to the JSON file defining the rule.
    - `priority`: Optional. Can be defined in the JSON file (**Priority**). The rule priority in the listener.
    - `targetGroup`: Optional. Can be defined in the JSON file (**TargetGroupArn**). If defined in _ecx.yaml_, its value should be a target group arn or a reference (_`ref:`_).

Example:
```yaml
listeners:
  - key: http-alb
    value: listeners/httplistener.json
    loadBalancer: ref:alb
    targetGroup: ref:tg-app2
    rules:
      - value: rules/rule.json
        priority: 1
        targetGroup: ref:tg-app
```

## loadBalancers

List of load balancers to deploy.
- `value`: path to the JSON file defining the load balancer.
- `key`: Optional. Can be used to reference that load balancer elsewhere in the file.

Example:
```yaml
loadBalancers:
  - key: alb
    value: loadbalancers/alb.json
```

## logGroups

List of cloudwatch log groups to create.
- `group`: name of the group.
- `retention`: Optional. Log retention in days.

Example:
```yaml
logGroups:
  - group: /etc/app
    retention: 1
  - group: /etc/app2
```

## targetGroups

List of target groups to deploy.
- `value`: path to the JSON file defining the target group.
- `key`: Optional. Can be used to reference that target group elsewhere in the file.

Example:
```yaml
targetGroups:
  - value: targetgroups/tg-app.json
  - key: tg-app2
    value: targetgroups/tg-app2.json
```

## taskDefinitions

List of task definitions to register.
- path to the JSON file defining the task definition.

Example:
```yaml
taskDefinitions:
  - taskdefinitions/taskdefinition.json
  - taskdefinitions/taskdefinition2.json
```