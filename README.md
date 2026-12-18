# Online Bookstore — SSED ESE Set A

Student Uday Singh Kushwaha · Roll 2400291520268

## Architecture

React/Vite → Nginx → Express API → PostgreSQL on a persistent volume. Prometheus scrapes the API, kubelet cAdvisor and kube-state-metrics. Grafana provisions the Prometheus datasource, dashboard and alert.

## Layout

- frontend/ and backend/ contain application code and Dockerfiles.
- k8s/ contains namespace, configuration, database, application and optional ingress/HPA manifests.
- prometheus/ contains scrape configuration and queries.
- grafana/ contains provisioning, dashboard and alert rules.
- monitoring.yaml deploys the monitoring stack.

## Prerequisites

Docker, kubectl, a Kubernetes cluster with dynamic storage, and access to the image registry. Minikube with the Docker driver is suitable. HPA additionally requires metrics-server.

## Images

Build from the repository root:

```sh
docker build -t udaysinghkushwaha/bookstore-frontend:1.0.0 frontend
docker build -t udaysinghkushwaha/bookstore-backend:1.0.0 backend
docker push udaysinghkushwaha/bookstore-frontend:1.0.0
docker push udaysinghkushwaha/bookstore-backend:1.0.0
```

[Frontend](https://hub.docker.com/r/udaysinghkushwaha/bookstore-frontend) · [Backend](https://hub.docker.com/r/udaysinghkushwaha/bookstore-backend)

## Kubernetes

Select a cluster first. Create a local Secret with a strong alphanumeric password, because the backend constructs a URL from its components. Replace the placeholder below locally. Never commit the actual password. The example Secret manifest contains a placeholder and must not be applied over the real Secret.

```sh
kubectl apply -f k8s/00-namespace.yaml
kubectl apply -f k8s/01-configmap.yaml
kubectl create secret generic postgres-credentials -n bookstore --from-literal=username=bookstore --from-literal=password=REPLACE_LOCALLY
kubectl apply -f k8s/03-database-pvc.yaml -f k8s/04-database.yaml
kubectl apply -f k8s/05-backend.yaml -f k8s/06-frontend.yaml
kubectl rollout status deployment/postgres -n bookstore
kubectl rollout status deployment/backend -n bookstore
kubectl rollout status deployment/frontend -n bookstore
kubectl get all,pvc,configmap -n bookstore
kubectl port-forward -n bookstore svc/frontend 8080:80
```

Open http://localhost:8080 while port-forward is running. Browse the catalogue and select Place demo order. The API validates book IDs and stores orders in PostgreSQL. Check persistence with:

```sh
kubectl exec -n bookstore deployment/postgres -- psql -U bookstore -d bookstore -c 'SELECT * FROM orders;'
```

The database mounts a 1Gi ReadWriteOnce PVC. Frontend and backend declare CPU and memory requests and limits. Backend startup, readiness and liveness probes use /health. The frontend Service is NodePort; optional ingress requires an ingress controller. Apply k8s/08-hpa.yaml only if metrics-server is available.

## Monitoring

```sh
kubectl create configmap prometheus-config -n bookstore --from-file=prometheus/prometheus.yml --dry-run=client -o yaml | kubectl apply -f -
kubectl create configmap grafana-datasource -n bookstore --from-file=grafana/provisioning/datasources --dry-run=client -o yaml | kubectl apply -f -
kubectl create configmap grafana-dashboard-provider -n bookstore --from-file=grafana/provisioning/dashboards --dry-run=client -o yaml | kubectl apply -f -
kubectl create configmap grafana-dashboard -n bookstore --from-file=grafana/dashboards --dry-run=client -o yaml | kubectl apply -f -
kubectl create configmap grafana-alerts -n bookstore --from-file=grafana/alerting --dry-run=client -o yaml | kubectl apply -f -
kubectl apply -f monitoring.yaml
kubectl port-forward -n bookstore svc/prometheus 9090:9090
kubectl port-forward -n bookstore svc/grafana 3000:3000
```

Run port-forwards in separate terminals. Open http://localhost:9090/targets and http://localhost:3000/d/bookstore-monitoring. These addresses are local to the machine running port-forward. Grafana provisions the dashboard automatically; the JSON can also be imported through Dashboards → New → Import. Anonymous access is viewer-only for local demonstration. Restrict access before exposing Grafana beyond localhost.

The scrape configuration uses the Kubernetes service account to access kubelet metrics. TLS verification is disabled for the local kubelet endpoint; configure a trusted CA for production. Verify the backend target is UP and check prometheus/queries.md for the three queries. Request traffic is needed to populate rate charts. Backend CPU and pod readiness depend on kubelet and kube-state-metrics availability.

## Alert

grafana/alerting/bookstore.yml provisions Bookstore High HTTP 5xx Error Rate. It evaluates every minute, requires over 5% errors for two minutes and gates on at least 0.1 requests/second. Missing 5xx series are treated as zero. No data is OK and evaluation errors are reported as Error. For a controlled demonstration, temporarily substitute a test expression in a separate test rule, observe its state after two minutes, then remove the test rule. No external notifications are configured.

## Troubleshooting

Check pod events and logs with kubectl describe pod and kubectl logs in the bookstore namespace. Check PVC binding and the default StorageClass if PostgreSQL is pending. Check service endpoints and database credentials if the API cannot start. Verify kubelet access and target labels if CPU data is missing. Restart monitoring deployments after changing mounted provisioning files if changes do not appear.

## Evidence

See evidence/ for collected command output and screenshots/ for any captured desktop screenshots. ASSESSMENT_STATUS.md records verification and remaining gaps.

## Cleanup

Stop port-forwards with Ctrl+C. To remove only this assessment namespace and its data, run the following after saving any required evidence:

```sh
kubectl delete namespace bookstore
kubectl delete clusterrolebinding bookstore-monitoring
kubectl delete clusterrole bookstore-monitoring
```


## Verification evidence

Actual query results and target health are in evidence/monitoring.txt. The application test and stored order are recorded in evidence/application.txt and evidence/orders.txt. The desktop capture helper lost its browser window, so no fullscreen screenshots are included. See ASSESSMENT_STATUS.md for submission status.

During the alert demonstration, requests with an invalid numeric price were sent to the book creation endpoint. PostgreSQL rejected them, producing HTTP 500 responses without inserting records. Stop the traffic generator after observing the evaluation. The normal catalogue and order endpoints remain available.

The controlled traffic was stopped after Grafana reported Firing. The alert uses a five-minute rate window, so the state may take several minutes to clear.
