# Perses Dashboards on OpenShift - Setup Guide

## Prerequisites

- OpenShift 4.15 or later
- Cluster Observability Operator (COO) 1.2+ available in the OperatorHub
- `oc` CLI with cluster-admin access
- Set `KUBECONFIG` to point to your kubeconfig file

```bash
export KUBECONFIG=/path/to/kubeconfig
```

## Step 1: Install the Cluster Observability Operator

```bash
oc apply -f 01-coo-install.yaml
```

Wait for the operator to install:

```bash
for i in $(seq 1 30); do
  csv=$(oc get subscription cluster-observability-operator \
    -n cluster-observability-operator \
    -o jsonpath="{.status.installedCSV}" 2>/dev/null)
  if [ -n "$csv" ]; then
    phase=$(oc get csv "$csv" -n cluster-observability-operator \
      -o jsonpath="{.status.phase}" 2>/dev/null)
    echo "CSV=$csv Phase=$phase"
    if [ "$phase" = "Succeeded" ]; then
      echo "COO installed successfully!"
      break
    fi
  else
    echo "Waiting for CSV..."
  fi
  sleep 10
done
```

## Step 2: Enable the Monitoring UIPlugin with Perses

```bash
oc apply -f 02-uiplugin.yaml
```

Wait for it to be ready:

```bash
oc wait --for=condition=Available --timeout=120s uiplugins monitoring
```

## Step 3: Deploy the example namespace and datasource

```bash
oc apply -f 03-namespace-and-datasource.yaml
```

## Step 4: Deploy the dashboards

```bash
oc apply -f 04-dashboard-cluster-overview.yaml
oc apply -f 05-dashboard-etcd-overview.yaml
oc apply -f 06-dashboard-top-cpu-and-node-pressure.yaml
```

Wait for all dashboards to become available:

```bash
oc wait --for=condition=Available --timeout=60s -n perses-example persesdashboards --all
```

## Step 5: Verify the deployment

```bash
oc get persesdatasource -n perses-example
oc get persesdashboards -n perses-example
```

## Step 6: Access the dashboards

1. Open the OpenShift Console.
2. Log in as `kubeadmin`.
3. Navigate to **Observe > Dashboards (Perses)**.
4. Select the `perses-example` namespace.
5. Choose a dashboard from the dropdown.

## Dashboards included

| Dashboard | Description |
|-----------|-------------|
| Cluster Overview | CPU and memory utilization stats with a welcome markdown panel |
| etcd / Overview | Comprehensive etcd monitoring: status, gRPC, DB size, disk sync, raft, traffic, peer RTT, resource usage |
| Top CPU Pods & Node Pressure | Top 10 CPU pods, node CPU/memory/disk pressure, and CPU usage by namespace |

## Cleanup

To remove everything:

```bash
oc delete persesdashboards --all -n perses-example
oc delete persesdatasource --all -n perses-example
oc delete namespace perses-example
oc delete uiplugin monitoring
oc delete subscription cluster-observability-operator -n cluster-observability-operator
oc delete csv -n cluster-observability-operator -l operators.coreos.com/cluster-observability-operator.cluster-observability-operator=
oc delete namespace cluster-observability-operator
```

## Notes

- The UIPlugin approach integrates Perses directly into the OpenShift Console (no standalone Perses instance needed).
- COO manages the Perses server internally using a file-based database on a 1Gi PVC.
- Perses supports two database backends: local file (`file`) and MySQL (`sql`). S3 is not supported.
- The `y` key in layout items must be quoted (`"y"`) in YAML to avoid it being interpreted as a boolean.
- The etcd dashboard queries use `job=~".*etcd.*"` without a `cluster` label filter, since standalone OCP clusters typically do not have a `cluster` label on etcd metrics. If you are using multi-cluster monitoring (e.g., via Thanos), you may need to add a `cluster` variable and filter back to the queries.
