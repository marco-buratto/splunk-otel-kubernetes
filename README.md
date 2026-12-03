# Instrument Kubernetes Deployments for Splunk Observability Cloud - v.2.1

You can instrument applications and send observability data to Splunk Observability Cloud - without editing your application’s code - by adding an annotation to the application object YAML definition file.

Splunk Open Telemetry Collector ("agent") Zero-code instrumentation for Kubernetes can detect and configure the following applications and language runtimes: Java, Python, Node.js, .Net.

The following setup requires that:
* Splunk Open Telemetry Collector is already installed at cluster-level (_splunk-otel namespace_).
* Kubernetes cluster must be able to pull images from _ghcr.io_, _pkg-containers.githubusercontent.com_, _*.githubusercontent.com_.


## Annotate
The annotation you set depends on the language runtime you’re using.


**Java**

For all your Kubernetes Deployments, add the following lines to the YAML file that builds the Deployment:

    spec:
      template:
        metadata:
          annotations:
            instrumentation.opentelemetry.io/inject-java: splunk-otel/splunk-otel-collector
            resource.opentelemetry.io/service.name: my-service-name

        [...]

        spec:
          containers:
          - name: my-service-container
            image: my-service-container-image
            env:
            - name: OTEL_RESOURCE_ATTRIBUTES
              value: "parent-application-name=APPLICATION_DISPLAYED_NAME"

Where *my-service-name* is the name your service will be displayed with in Splunk Observability Web interface and *APPLICATION_DISPLAYED_NAME* is in the form *AZR_APPNAME*.

[For Splunk Administrators] For this setup to work, Splunk Observability APM Services & Traces -> Group applications based on APM indexed tag -> must be set to: "parent-application-name" (indexed)

For example:

    apiVersion: apps/v1
    kind: Deployment
    metadata:
      name: my-service-name
      namespace: my-service-namespace
    spec:
      template:
        metadata:
          annotations:
            instrumentation.opentelemetry.io/inject-java: splunk-otel/splunk-otel-collector
            resource.opentelemetry.io/service.name: my-service-name
        spec:
          containers:
          - name: my-service-container
            image: my-service-container-image:latest
            env:
            - name: OTEL_RESOURCE_ATTRIBUTES
              value: "parent-application-name=AZR_APPNAME"

By default, zero-code instrumentation instruments the first container in the Kubernetes POD spec.
You can specify multiple containers to instrument by adding an annotation.

The following example instruments Java applications running in the my-service-container-1 and my-service-container-2 containers:

    apiVersion: apps/v1
    kind: Deployment
    metadata:
      name: my-service-with-multiple-containers
    spec:
      template:
        metadata:
          annotations:
            instrumentation.opentelemetry.io/inject-java: splunk-otel/splunk-otel-collector
            resource.opentelemetry.io/service.name: my-service-with-multiple-containers
            instrumentation.opentelemetry.io/container-names: "my-service-container-1,my-service-container-2"
        spec:
          containers:
          - name: my-service-container-1
            image: my-service-container-1-image:latest
            env:
            - name: OTEL_RESOURCE_ATTRIBUTES
              value: "parent-application-name=AZR_APPNAME"
          - name: my-service-container-2
            image: my-service-container-2-image:latest
            env:
            - name: OTEL_RESOURCE_ATTRIBUTES
              value: "parent-application-name=AZR_APPNAME"


**Python**

For all your Kubernetes Deployments, add the following lines to the YAML file that builds the Deployment:

    spec:
      template:
        metadata:
          annotations:
            instrumentation.opentelemetry.io/inject-python: splunk-otel/splunk-otel-collector
            resource.opentelemetry.io/service.name: my-service-name

        [...]

        spec:
          containers:
          - name: my-service-container
            image: my-service-container-image
            env:
            - name: OTEL_RESOURCE_ATTRIBUTES
              value: "parent-application-name=APPLICATION_DISPLAYED_NAME"

Where *my-service-name* is the name your service will be displayed with in Splunk Observability Web interface and *APPLICATION_DISPLAYED_NAME* is in the form *AZR_APPNAME*.

[For Splunk Administrators] For this setup to work, Splunk Observability APM Services & Traces -> Group applications based on APM indexed tag -> must be set to: "parent-application-name" (indexed)

For example:

    apiVersion: apps/v1
    kind: Deployment
    metadata:
      name: my-service-name
      namespace: my-service-namespace
    spec:
      template:
        metadata:
          annotations:
            instrumentation.opentelemetry.io/inject-python: splunk-otel/splunk-otel-collector
            resource.opentelemetry.io/service.name: my-service-name
        spec:
          containers:
          - name: my-service-container
            image: my-service-container-image:latest
            env:
            - name: OTEL_RESOURCE_ATTRIBUTES
              value: "parent-application-name=AZR_APPNAME"

By default, zero-code instrumentation instruments the first container in the Kubernetes pod spec.
You can specify multiple containers to instrument by adding an annotation.

The following example instruments Python applications running in the my-service-container-1 and my-service-container-2 containers:

    apiVersion: apps/v1
    kind: Deployment
    metadata:
      name: my-service-with-multiple-containers
    spec:
      template:
        metadata:
          annotations:
            instrumentation.opentelemetry.io/inject-python: splunk-otel/splunk-otel-collector
            resource.opentelemetry.io/service.name: my-service-with-multiple-containers
            instrumentation.opentelemetry.io/container-names: "my-service-container-1,my-service-container-2"
        spec:
          containers:
          - name: my-service-container-1
            image: my-service-container-1-image:latest
            env:
            - name: OTEL_RESOURCE_ATTRIBUTES
              value: "parent-application-name=AZR_APPNAME"
          - name: my-service-container-2
            image: my-service-container-2-image:latest
            env:
            - name: OTEL_RESOURCE_ATTRIBUTES
              value: "parent-application-name=AZR_APPNAME"


**Node.js**

For all your Kubernetes Deployments, add the following lines to the YAML file that builds the Deployment:

    spec:
      template:
        metadata:
          annotations:
            instrumentation.opentelemetry.io/inject-nodejs: splunk-otel/splunk-otel-collector
            resource.opentelemetry.io/service.name: my-service-name

        [...]

        spec:
          containers:
          - name: my-service-container
            image: my-service-container-image
            env:
            - name: OTEL_RESOURCE_ATTRIBUTES
              value: "parent-application-name=APPLICATION_DISPLAYED_NAME"

Where *my-service-name* is the name your service will be displayed with in Splunk Observability Web interface and *APPLICATION_DISPLAYED_NAME* is in the form *AZR_APPNAME*.

[For Splunk Administrators] For this setup to work, Splunk Observability APM Services & Traces -> Group applications based on APM indexed tag -> must be set to: "parent-application-name" (indexed)

For example:

    apiVersion: apps/v1
    kind: Deployment
    metadata:
      name: my-service-name
      namespace: my-service-namespace
    spec:
      template:
        metadata:
          annotations:
            instrumentation.opentelemetry.io/inject-nodejs: splunk-otel/splunk-otel-collector
            resource.opentelemetry.io/service.name: my-service-name
        spec:
          containers:
          - name: my-service-container
            image: my-service-container-image:latest
            env:
            - name: OTEL_RESOURCE_ATTRIBUTES
              value: "parent-application-name=AZR_APPNAME"

By default, zero-code instrumentation instruments the first container in the Kubernetes pod spec.
You can specify multiple containers to instrument by adding an annotation.

The following example instruments Node.js applications running in the my-service-container-1 and my-service-container-2 containers:

    apiVersion: apps/v1
    kind: Deployment
    metadata:
      name: my-service-with-multiple-containers
    spec:
      template:
        metadata:
          annotations:
            instrumentation.opentelemetry.io/inject-nodejs: splunk-otel/splunk-otel-collector
            resource.opentelemetry.io/service.name: my-service-with-multiple-containers
            instrumentation.opentelemetry.io/container-names: "my-service-container-1,my-service-container-2"
        spec:
          containers:
          - name: my-service-container-1
            image: my-service-container-1-image:latest
            env:
            - name: OTEL_RESOURCE_ATTRIBUTES
              value: "parent-application-name=AZR_APPNAME"
          - name: my-service-container-2
            image: my-service-container-2-image:latest
            env:
            - name: OTEL_RESOURCE_ATTRIBUTES
              value: "parent-application-name=AZR_APPNAME"


**.Net**

Add the following lines to the YAML file that builds the Kubernetes Deployment for linux-x64 runtime environment:

    spec:
      template:
        metadata:
          annotations:
            instrumentation.opentelemetry.io/inject-dotnet: splunk-otel/splunk-otel-collector
            instrumentation.opentelemetry.io/otel-dotnet-auto-runtime: "linux-x64"
            resource.opentelemetry.io/service.name: my-service-name

        [...]

        spec:
          containers:
          - name: my-service-container
            image: my-service-container-image
            env:
            - name: OTEL_RESOURCE_ATTRIBUTES
              value: "parent-application-name=APPLICATION_DISPLAYED_NAME"

Or add the following lines to the YAML file that builds the Kubernetes Deployment for linux-musl-x64 runtime environment:

    spec:
      template:
        metadata:
          annotations:
            instrumentation.opentelemetry.io/inject-dotnet: splunk-otel/splunk-otel-collector
            instrumentation.opentelemetry.io/otel-dotnet-auto-runtime: "linux-musl-x64"
            resource.opentelemetry.io/service.name: my-service-name

        [...]

        spec:
          containers:
          - name: my-service-container
            image: my-service-container-image
            env:
            - name: OTEL_RESOURCE_ATTRIBUTES
              value: "parent-application-name=APPLICATION_DISPLAYED_NAME"

Where *my-service-name* is the name your service will be displayed with in Splunk Observability Web interface and *APPLICATION_DISPLAYED_NAME* is in the form *AZR_APPNAME*.

[For Splunk Administrators] For this setup to work, Splunk Observability APM Services & Traces -> Group applications based on APM indexed tag -> must be set to: "parent-application-name" (indexed)

For example:

    apiVersion: apps/v1
    kind: Deployment
    metadata:
      name: my-service-name
      namespace: my-service-namespace
    spec:
      template:
        metadata:
          annotations:
            instrumentation.opentelemetry.io/inject-dotnet: splunk-otel/splunk-otel-collector
            instrumentation.opentelemetry.io/otel-dotnet-auto-runtime: "linux-x64" # use "linux-musl-x64" for applications running in environments based on the musl library.
            resource.opentelemetry.io/service.name: my-service-name
        spec:
          containers:
          - name: my-service-container
            image: my-service-container-image:latest
            env:
            - name: OTEL_RESOURCE_ATTRIBUTES
              value: "parent-application-name=AZR_APPNAME"

By default, zero-code instrumentation instruments the first container in the Kubernetes pod spec.
You can specify multiple containers to instrument by adding an annotation.

The following example instruments .Net applications running in the my-service-container-1 and my-service-container-2 containers:

    apiVersion: apps/v1
    kind: Deployment
    metadata:
      name: my-service-with-multiple-containers
    spec:
      template:
        metadata:
          annotations:
            instrumentation.opentelemetry.io/inject-dotnet: splunk-otel/splunk-otel-collector
            instrumentation.opentelemetry.io/otel-dotnet-auto-runtime: "linux-x64" # use "linux-musl-x64" for applications running in environments based on the musl library.
            resource.opentelemetry.io/service.name: my-service-with-multiple-containers
            instrumentation.opentelemetry.io/container-names: "my-service-container-1,my-service-container-2"
        spec:
          containers:
          - name: my-service-container-1
            image: my-service-container-1-image:latest
            env:
            - name: OTEL_RESOURCE_ATTRIBUTES
              value: "parent-application-name=AZR_APPNAME"
          - name: my-service-container-2
            image: my-service-container-2-image:latest
            env:
            - name: OTEL_RESOURCE_ATTRIBUTES
              value: "parent-application-name=AZR_APPNAME"


**Go**

Work in progress. https://github.com/open-telemetry/opentelemetry-operator/blob/main/docs/auto-instrumentation/languages/go.md


**Multiple language runtimes**

You can also instrument multiple containers with specific languages. To do so, specify which languages and containers to instrument.

The following example instruments Java applications in my-service-container-1 and my-service-container-2, and Node.js applications in my-service-container-3:

    apiVersion: apps/v1
    kind: Deployment
    metadata:
      name: my-service-with-multi-containers-multi-instrumentations
    spec:
      template:
        metadata:
          annotations:
            instrumentation.opentelemetry.io/inject-java: splunk-otel/splunk-otel-collector
            resource.opentelemetry.io/service.name: my-service-with-multi-containers-multi-instrumentations
            instrumentation.opentelemetry.io/java-container-names: "my-service-container-1,my-service-container-2"
            instrumentation.opentelemetry.io/inject-nodejs: splunk-otel/splunk-otel-collector
            instrumentation.opentelemetry.io/python-container-names: "my-service-container-3"


## Memory limits
If a memory limit is set for Deployment's PODS, it should be increased by 256MB if you notice many Out of memory kill actions in the logs.

    pod/splunk-otel-collector-k8s-cluster-receiver-597466cc-4g5jw   0/1     OOMKilled
    pod/splunk-otel-collector-k8s-cluster-receiver-597466cc-vg8gz   0/1     OOMKilled



## Verify the instrumentation

To verify that the instrumentation was successful, run the following command on a pod of the application:

    kubectl describe pod <applicationPodName> --namespace <namespace>
    applicationPodName: kubectl get pods --namespace <namespace> | grep applicationDeploymentName

The instrumented pod contains an initContainer named *opentelemetry-auto-instrumentation* and the target application container should have several *OTEL_** environment variables.

For example:

*kubectl get pods --namespace spring-namespace*

    NAME                                    READY   STATUS    RESTARTS   AGE
    spring-boot-rest-api-7cd95559cd-2dgtf   1/1     Running   0          17m

*kubectl describe pod spring-boot-rest-api-7cd95559cd-2dgtf --namespace spring-namespace*

    Name:             spring-boot-rest-api-7cd95559cd-2dgtf
    Namespace:        spring-namespace
    ...
    Annotations:      cni.projectcalico.org/containerID: 6df2c51a067eff7ce5800c2d4c0e197d8954565f08a12c2109a8740559f02e66
                      instrumentation.opentelemetry.io/inject-java: splunk-otel/splunk-java-instrumentation
                      resource.opentelemetry.io/service.name: SPRING_BOOT
    Status:           Running
    Init Containers:
      opentelemetry-auto-instrumentation-java:
        ...
    Containers:
      spring-boot-rest-api:
        ...
        Environment:
          OTEL_NODE_IP:                         (v1:status.hostIP)
          OTEL_POD_IP:                          (v1:status.podIP)
          JAVA_TOOL_OPTIONS:                    -javaagent:/otel-auto-instrumentation-java-spring-boot-rest-api/javaagent.jar
          OTEL_SERVICE_NAME:                   SPRING_BOOT
          OTEL_EXPORTER_OTLP_ENDPOINT:         http://splunk-otel-collector-agent.splunk-otel.svc.cluster.local:4318
          OTEL_RESOURCE_ATTRIBUTES_POD_NAME:   spring-boot-rest-api-7cd95559cd-2dgtf (v1:metadata.name)
          OTEL_RESOURCE_ATTRIBUTES_NODE_NAME:   (v1:spec.nodeName)
          OTEL_PROPAGATORS:                    tracecontext,baggage,b3
          OTEL_RESOURCE_ATTRIBUTES:            k8s.container.name=spring-boot-rest-api,k8s.deployment.name=spring-boot-rest-api,k8s.namespace.name=spring-namespace,k8s.node.name=$(OTEL_RESOURCE_ATTRIBUTES_NODE_NAME),k8s.pod.name=$(OTEL_RESOURCE_ATTRIBUTES_POD_NAME),k8s.replicaset.name=spring-boot-rest-api-7cd95559cd,service.instance.id=spring-namespace.$(OTEL_RESOURCE_ATTRIBUTES_POD_NAME).spring-boot-rest-api,service.namespace=spring-namespace,service.version=latest
        Mounts:
          /otel-auto-instrumentation-java-spring-boot-rest-api from opentelemetry-auto-instrumentation-java (rw)
          /var/run/secrets/kubernetes.io/serviceaccount from kube-api-access-2dzsj (ro)
    ...
    Events:
      Type    Reason     Age   From               Message
      ----    ------     ----  ----               -------
      Normal  Scheduled  18m   default-scheduler  Successfully assigned spring-namespace/spring-boot-rest-api-7cd95559cd-2dgtf to worker1
      Normal  Pulling    18m   kubelet            Pulling image "ghcr.io/signalfx/splunk-otel-java/splunk-otel-java:v2.28.0"
      Normal  Pulled     18m   kubelet            Successfully pulled image "ghcr.io/signalfx/splunk-otel-java/splunk-otel-java:v2.28.0" in 1.337s (1.337s including waiting). Image size: 48891177 bytes.
      Normal  Created    18m   kubelet            Created container: opentelemetry-auto-instrumentation-java
      Normal  Started    18m   kubelet            Started container opentelemetry-auto-instrumentation-java
      ...
      Normal  Created    18m   kubelet            Created container: spring-boot-rest-api
      Normal  Started    18m   kubelet            Started container spring-boot-rest-api


## Remove "log" warnings on POD logs

If you notice many of the following *Failed to export logs* warnings, please note that this is not an issue: logs exporter is not yet set and the instrumented interpreter does not know where to send logs.

[otel.javaagent 2026-07-28 11:44:07:490 +0200] [OkHttp http://splunk-otel-collector-agent.splunk-otel.svc.cluster.local:4318/...] WARN io.opentelemetry.exporter.otlp.internal.HttpExporter - Failed to export logs. Server responded with HTTP status code 404. Error message: Unable to parse response body, HTTP status message: Not Found

To temporarily suppress all the warnings please set the _OTEL_LOGS_EXPORTER_ env var to _none_:

    apiVersion: apps/v1
    kind: Deployment
    metadata:
      name: app
    spec:
      template:
        spec:
          containers:
          - name: app-container
            image: app-container-image:latest
            env:
            - name: OTEL_LOGS_EXPORTER
              value: "none"



## View results at Splunk Observability APM

Please ask for Splunk Observability Cloud Web interface access to the Splunk Team.



## Reference

> https://github.com/marco-buratto/splunk-otel-kubernetes
