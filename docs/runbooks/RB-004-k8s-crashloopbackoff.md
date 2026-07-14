# Runbook: Kubernetes Pod CrashLoopBackOff

**ID:** RB-004  
**Severity:** P2  
**Last Updated:** 2026-06-21  
**Owner:** DevOps Team  

---

## Overview
A Kubernetes Pod enters CrashLoopBackOff when its container starts, fails,
and Kubernetes keeps restarting it with exponential backoff delays.
The most common causes are misconfiguration, missing dependencies, or
application startup errors.

---

## Symptoms
- `kubectl get pods -n <namespace>` shows STATUS: CrashLoopBackOff
- RESTARTS count increasing on the affected Pod
- Application unavailable to users
- Liveness probe failures visible in events

---

## Impact
- Service is degraded or fully unavailable depending on replica count
- If all replicas crash — complete service outage
- Kubernetes keeps the old ReplicaSet available during rollback if needed

---

## Immediate Actions (First 5 Minutes)

1. Check pod status:
   ```bash
   kubectl get pods -n flask-app
   ```
2. Read the logs of the crashing pod:
   ```bash
   kubectl logs -l app=flask -n flask-app --previous
   # --previous shows logs from the last crashed container
   ```
3. Describe the pod for events:
   ```bash
   kubectl describe pod -l app=flask -n flask-app
   ```
4. If a previous working version exists — roll back immediately:
   ```bash
   kubectl rollout undo deployment/flask-deployment -n flask-app
   ```

---

## Investigation Steps

1. Check if Redis is running (common cause for Flask crash):
   ```bash
   kubectl get pods -n flask-app -l app=redis
   kubectl logs -l app=redis -n flask-app
   ```

2. Check the ConfigMap values are correct:
   ```bash
   kubectl get configmap flask-config -n flask-app -o yaml
   # Verify REDIS_HOST matches the redis Service name
   ```

3. Check the redis Service exists and has the correct selector:
   ```bash
   kubectl get service redis-service -n flask-app
   kubectl describe service redis-service -n flask-app
   ```

4. Test DNS resolution from inside a running pod:
   ```bash
   kubectl run debug-pod --image=busybox --restart=Never -n flask-app -- sleep 300
   kubectl exec -it debug-pod -n flask-app -- nslookup redis-service
   kubectl delete pod debug-pod -n flask-app
   ```

5. Check if image pull is failing:
   ```bash
   kubectl describe pod -l app=flask -n flask-app | grep -A5 "Events"
   # Look for: Failed to pull image
   ```

---

## Resolution Steps

### Cause A: Redis not running
1. Check Redis deployment:
   ```bash
   kubectl describe deployment redis-deployment -n flask-app
   ```
2. Delete and recreate Redis pod to force restart:
   ```bash
   kubectl delete pod -l app=redis -n flask-app
   ```
3. Wait for Redis readiness probe to pass, then Flask will reconnect

### Cause B: Wrong REDIS_HOST in ConfigMap
1. Edit the ConfigMap:
   ```bash
   kubectl edit configmap flask-config -n flask-app
   # Change REDIS_HOST to match the exact Service name: redis-service
   ```
2. Restart the Flask deployment to pick up new config:
   ```bash
   kubectl rollout restart deployment/flask-deployment -n flask-app
   ```

### Cause C: Image does not exist or wrong tag
1. Update the deployment with a known good image tag:
   ```bash
   kubectl set image deployment/flask-deployment \
     flask=<YOUR_DOCKERHUB_USERNAME>/flask-docker-app:v1.0 \
     -n flask-app
   ```

---

## Verification
- `kubectl get pods -n flask-app` shows all pods Running with 0 recent restarts
- `kubectl rollout status deployment/flask-deployment -n flask-app` shows complete
- Application accessible via `minikube service flask-service -n flask-app`
- Visit counter increments — Redis connectivity confirmed

---

## Escalation

| Condition | Escalate To | Contact Method |
|-----------|-------------|----------------|
| Rollback also crashes | Senior Engineer | Slack #incidents |
| All replicas crashed and rollback unavailable | Engineering Lead | Phone |

---

## Prevention
- Always tag Docker images with version numbers — never deploy latest in production
- Set readinessProbe on Flask to delay traffic until Redis connection is confirmed
- Use `depends_on` equivalent in init containers to wait for Redis before Flask starts
- Test image locally with docker-compose before pushing to registry

---

## Revision History

| Date | Author | Change |
|------|--------|--------|
| 2026-06-21 | DevOps Team | Initial version |
