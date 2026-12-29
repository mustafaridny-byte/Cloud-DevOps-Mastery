# Kubernetes Liveness vs Readiness Probes: Keeping Bad Pods Out of Traffic

When I first started working with Kubernetes, I treated health checks as a checkbox — something you add at the end if there is time. Then I watched a deployment roll out, look "Running" in the pod list, and still serve errors to real users for several minutes. The pods were up. They just weren't ready, and nothing told Kubernetes that. That is exactly the problem probes solve — and liveness and readiness probes solve two very different halves of it.

## Readiness probes: "Can this pod take traffic right now?"

A readiness probe answers one question: should this pod receive requests? Kubernetes runs the check on a schedule you set. While the probe fails, the pod is removed from the Service endpoints, so the load balancer stops sending it traffic. The pod itself keeps running — nobody kills it.

This matters most in two moments. The first is startup: many applications need 10, 30, sometimes 60 seconds to load configuration, warm caches, and connect to a database. Without a readiness probe, the pod joins the Service the moment its container starts, and users hit an application that is still booting. The second is during the pod's life: if your app temporarily can't serve — say it lost its database connection — a readiness probe pulls it out of rotation until it recovers, instead of letting it fail request after request.

A readiness probe failing is a traffic decision, not a restart decision.

## Liveness probes: "Is this pod stuck for good?"

A liveness probe answers a harder question: is this process alive but broken in a way it cannot fix itself? A deadlock, a frozen event loop, an application that is technically running but will never respond correctly again. When the liveness probe fails enough times in a row, Kubernetes kills the container and restarts it.

That restart is the whole point — and the danger. A liveness probe should only check things that mean "restart me." It should never check a dependency like a database. If the database goes down and your liveness probe checks it, Kubernetes restarts every pod; the pods come back to the same dead database, fail again, and restart again. You have turned one outage into a restart storm. Dependencies belong in readiness, never in liveness.

## What this looks like in YAML

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: orders-api
spec:
  replicas: 3
  selector:
    matchLabels:
      app: orders-api
  template:
    metadata:
      labels:
        app: orders-api
    spec:
      containers:
        - name: orders-api
          image: orders-api:1.4.2
          ports:
            - containerPort: 8080
          startupProbe:
            httpGet:
              path: /healthz
              port: 8080
            failureThreshold: 30
            periodSeconds: 2
          readinessProbe:
            httpGet:
              path: /readyz
              port: 8080
            initialDelaySeconds: 5
            periodSeconds: 5
            failureThreshold: 3
          livenessProbe:
            httpGet:
              path: /healthz
              port: 8080
            initialDelaySeconds: 15
            periodSeconds: 10
            failureThreshold: 3
```

Notice the two different endpoints. /healthz is cheap — it just confirms the process is up and responding. /readyz can check a little more, like whether the database connection pool is established. The periodSeconds and failureThreshold values control how patient Kubernetes is: the readiness probe checks every 5 seconds and pulls the pod after 3 failures, so a struggling pod leaves rotation in about 15 seconds. The liveness probe is slower and more forgiving, because a restart is a much bigger action than removing traffic.

## A lesson from practice: the slow pod that kept dying

The most common probe mistake I have seen — and made — is an aggressive liveness probe on a slow-starting application. The app needed about 45 seconds to boot. The liveness probe started checking after 10 seconds and failed three times in 30 seconds, so Kubernetes killed the container before it ever finished starting. The new container booted, got killed at the same point, and the pod sat in a crash loop forever — not because the application was broken, but because the probe gave it no time to live.

The fix is the third probe in the YAML above: the startupProbe. While one is configured, Kubernetes disables the liveness and readiness probes until the startup probe succeeds once. The example gives the application up to 60 seconds to come up (30 checks, 2 seconds apart); after that first success, the normal liveness rules take over. If your app starts slowly, tune the startup probe — don't just stretch the liveness delays, because that also means a genuinely stuck pod takes minutes to get restarted.

## The takeaway

- Readiness decides traffic: failing pods leave the Service but keep running.
- Liveness decides restarts: failing pods get killed, so only probe what a restart can fix.
- Never put a dependency check in a liveness probe — you will restart healthy pods during someone else's outage.
- Slow starters need a startup probe, not a more patient liveness probe.

Get these three probes right and Kubernetes stops sending your users to pods that can't help them — and stops killing pods that were never broken.
