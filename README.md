# observability
observability

## 1): Create EKS Cluster
eksctl create cluster --name=observability \
                      --region=us-east-1 \
                      --zones=us-east-1a,us-east-1b \
                      --without-nodegroup

eksctl utils associate-iam-oidc-provider \
    --region us-east-1 \
    --cluster observability \
    --approve
eksctl create nodegroup --cluster=observability \
                        --region=us-east-1 \
                        --name=observability-ng-private \
                        --node-type=t3.medium \
                        --nodes-min=2 \
                        --nodes-max=3 \
                        --node-volume-size=20 \
                        --managed \
                        --asg-access \
                        --external-dns-access \
                        --full-ecr-access \
                        --appmesh-access \
                        --alb-ingress-access \
                        --node-private-networking
# Update ./kube/config file
aws eks update-kubeconfig --name observability

## 2): Install kube-prometheus-stack
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

- Deploy the chart into a new namespace "monitoring"
kubectl create ns monitoring

helm install monitoring prometheus-community/kube-prometheus-stack \
-n monitoring \
-f ./custom_kube_prometheus_stack.yml

- Verify the Installation
kubectl get all -n monitoring

- FOR LOCAL CLUSTER like KIND:
- Prometheus UI:
kubectl port-forward service/prometheus-operated -n monitoring 9090:9090

- Grafana UI:
kubectl port-forward service/monitoring-grafana -n monitoring 8080:80

- Alertmanager UI:
kubectl port-forward service/alertmanager-operated -n monitoring 9093:9093

## 3) Kubernetes manifest
- Apply the Kubernetes manifest files to your cluster by running:
```bash
kubectl create ns dev

kubectl apply -k kubernetes-manifest/
```

## 4) Test all the endpoints
- Open a browser and get the LoadBalancer DNS name & hit the DNS name with following routes to test the application:
    - `/`
    - `/healthy`
    - `/serverError`
    - `/notFound`
    - `/logs`
    - `/example`
    - `/metrics`
    - `/call-service-b`

    - NOTE: Custom metrics implemented in the Node.js application aren't available in Prometheus UI bcz of SERVICE DISCOVERY.

## 5) Configure Alertmanager
- Before configuring Alertmanager, we need credentials to send emails. For this project, we are using Gmail, but any SMTP provider like AWS SES can be used. so please grab the credentials for that.
- Open your Google account settings and search App password & create a new password & put the password in `alerts-alertmanager-servicemonitor-manifest/email-secret.yml`
  - One last thing, please add your email id in the `alerts-alertmanager-servicemonitor-manifest/alertmanagerconfig.yml`
  - **HighCpuUsage**: Triggers a warning alert if the average CPU usage across instances exceeds 50% for more than 5 minutes.
  - **PodRestart**: Triggers a critical alert immediately if any pod restarts more than 2 times.
  - Apply the manifest files to your cluster by running:
```bash
kubectl apply -k alerts-alertmanager-servicemonitor-manifest/
```
- Wait for 4-5 minutes and then check the Prometheus UI to confirm that the custom metrics implemented in the Node.js application are available:
    - `http_requests_total`: counter
    - `http_request_duration_seconds`: histogram
    - `http_request_duration_summary_seconds`: summary
    - `node_gauge_example`: gauge for tracking async task duration

## 6) Testing Alerts
- To test the alerting system, manually crash the container more than 2 times to trigger an alert (email notification).
- To crash the application container, hit the following endpoint
- `<<LOAD_BALANCER_DNS_NAME>>/crash`
- You should receive an email once the application container has restarted at least 3 times.