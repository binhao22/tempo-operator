# Introduction
The `TempoMonolithic` Custom Resource (CR) creates a Tempo deployment in [monolithic mode](https://grafana.com/docs/tempo/latest/setup/deployment/). All components of the Tempo deployment (compactor, distributor, ingester, querier and query-frontend) are contained in a single container.

# Example Deployments
## Minimal Setup
The following manifest creates a deployment with trace ingestion over OTLP/gRPC and OTLP/HTTP, storing traces in a tmpfs (in-memory storage).

```yaml
apiVersion: tempo.grafana.com/v1alpha1
kind: TempoMonolithic
metadata:
  name: sample
```

Once the pod is ready, you can send traces to `tempo-sample:4317` (OTLP/gRPC) and `tempo-sample:4318` (OTLP/HTTP).

The Tempo API is available at `http://tempo-sample:3200`.

## Using a Persistent Volume for storage
The following Tempo deployment stores traces in a Persistent Volume.

```yaml
apiVersion: tempo.grafana.com/v1alpha1
kind: TempoMonolithic
metadata:
  name: sample
spec:
  storage:
    traces:
      backend: pv
```

Note: The size of the PVC can be configured with `.spec.storage.traces.size` and is `10Gi` by default.

## Using a S3 object storage
The following Tempo deployment stores traces in a S3-compatible object storage.

```yaml
apiVersion: tempo.grafana.com/v1alpha1
kind: TempoMonolithic
metadata:
  name: sample
spec:
  storage:
    traces:
      backend: s3
      s3:
        secret: my-storage-secret
```

`my-storage-secret` must be a Kubernetes Secret in the same namespace as the `TempoMonolithic` instance, containing the following fields: `bucket`, `endpoint`, `access_key_id` and `access_key_secret`.

For more information on setting up object storage, please refer to the [Object storage docs](https://grafana.com/docs/tempo/latest/setup/operator/object-storage/).

### Using EKS Pod Identity for S3

On Amazon EKS, the `pod-identity` credential mode lets the EKS Pod Identity Agent inject AWS credentials at runtime, removing the need for static keys or IRSA OIDC trust setup.

Prerequisites: EKS cluster with the [`eks-pod-identity-agent` add-on](https://docs.aws.amazon.com/eks/latest/userguide/pod-identity-agent-setup.html) installed.

1. Create an IAM role whose trust policy allows the EKS Pod Identity service principal:

   ```json
   {
     "Version": "2012-10-17",
     "Statement": [{
       "Effect": "Allow",
       "Principal": { "Service": "pods.eks.amazonaws.com" },
       "Action": ["sts:AssumeRole", "sts:TagSession"]
     }]
   }
   ```

   Attach an S3 access policy to this role (see the [Tempo S3 IAM policy reference](https://grafana.com/docs/tempo/latest/configuration/hosted-storage/s3/#amazon-s3-permissions)).

2. Bind the IAM role to the Tempo `ServiceAccount` (`tempo-<name>` in the same namespace as the CR):

   ```sh
   aws eks create-pod-identity-association \
     --cluster-name <cluster> \
     --namespace <tempo-namespace> \
     --service-account tempo-sample \
     --role-arn arn:aws:iam::<account>:role/<role-name>
   ```

3. Create a storage `Secret` containing only `bucket` and `region`:

   ```yaml
   apiVersion: v1
   kind: Secret
   metadata:
     name: my-storage-secret
   stringData:
     bucket: my-tempo-bucket
     region: us-east-1
   ```

4. Reference the secret with `credentialMode: pod-identity` (this must be set explicitly — there is no auto-detection for this mode):

   ```yaml
   apiVersion: tempo.grafana.com/v1alpha1
   kind: TempoMonolithic
   metadata:
     name: sample
   spec:
     storage:
       traces:
         backend: s3
         s3:
           secret: my-storage-secret
           credentialMode: pod-identity
   ```

The operator will create the `tempo-sample` ServiceAccount with no AWS-specific annotations. The EKS Pod Identity mutating webhook will inject `AWS_CONTAINER_CREDENTIALS_FULL_URI` and `AWS_CONTAINER_AUTHORIZATION_TOKEN_FILE` into the Tempo pod, and the operator additionally sets `AWS_REGION` to ensure regional STS endpoint resolution.

## Jaeger UI
The following manifests enables Jaeger UI.

```yaml
apiVersion: tempo.grafana.com/v1alpha1
kind: TempoMonolithic
metadata:
  name: sample
spec:
  jaegerui:
    enabled: true
```

Enable Ingress:
```yaml
spec:
  jaegerui:
    enabled: true
    ingress:
      enabled: true
```

Enable Route:
```yaml
spec:
  jaegerui:
    enabled: true
    route:
      enabled: true
```

## Specifying Resources
The following manifests shows how to specify resources for each component of the deployment.

```yaml
apiVersion: tempo.grafana.com/v1alpha1
kind: TempoMonolithic
metadata:
  name: sample
spec:
  resources:
    limits:
      cpu: "2"
      memory: "2Gi"
  jaegerui:
    enabled: true
    resources:
      limits:
        cpu: "2"
        memory: "2Gi"
```

# Complete Specification
A manifest with all available configuration options is available here: [tempo.grafana.com_tempomonolithics.yaml](spec/tempo.grafana.com_tempomonolithics.yaml).

**Note: This file is auto-generated and does not constitute a valid CR**.
It provides an overview of the structure, the available configuration options and help texts.
