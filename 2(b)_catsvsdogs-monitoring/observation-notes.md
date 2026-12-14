# Observed application behaviour

Normal state: Both pods of catsvsdogs-deployment were available. The Grafana dashboard showed 2 pods available, 0 restarts and low CPU and memory. In Prometheus all three alert rules were inactive.

Test 1, application unavailable: The deployment was scaled to 0 replicas. The Pods available panel fell from 2 to 0 and turned red. CatsVsDogsDown moved from pending to firing in Prometheus. Alertmanager routed it to the ops-team receiver, and the webhook printed a FIRING notification. After the deployment was scaled back to 2, the alert resolved and the webhook printed a RESOLVED notification.

Test 2, high CPU: A busy loop was started inside one pod. The pod's CPU rose well above the 80 percent line on the CPU fraction panel. CatsVsDogsHighCPU moved from pending to firing, Alertmanager listed it, and the webhook printed a FIRING notification. When the loop stopped, the alert resolved and a RESOLVED notification was printed.

Conclusion: Prometheus collected pod status from kube-state-metrics and CPU and memory from cAdvisor. The alert rules detected both the outage and the resource problem, and Alertmanager delivered each notification to the webhook. The dashboard made the failure and the recovery clear.