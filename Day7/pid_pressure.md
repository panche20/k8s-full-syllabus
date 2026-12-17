# PIDPressure=True 

When PIDPressure=True occurs, it means the node is running out of available Process IDs (PIDs) and has crossed the kubelet's eviction threshold. 
Kubernetes automatically adds a node.kubernetes.io/pid-pressure taint to stop scheduling new pods on that node and may begin evicting existing pods.

Follow this step-by-step troubleshooting path to diagnose and resolve it:

**1. Confirm the Condition and Check Kubelet Events**

From your control plane, verify which node is affected and check what the kubelet is reporting:

```
kubectl describe node <affected-node-name> | grep -A 10 "Conditions:"
kubectl get events --field-selector involvedObject.name=<affected-node-name> --sort-by='.lastTimestamp'
```

Look for events mentioning Evicted or pid.available.

**2. Check Node-Level PID Usage vs. Kernel Limit**

SSH into the affected EC2 node and compare how many PIDs are currently active against the system's maximum limit (pid_max):

```
echo "Max PIDs: $(cat /proc/sys/kernel/pid_max)"
echo "Current PIDs: $(ps -eLf | wc -l)"
```

(Note: Use ps -eLf instead of ps aux because Linux kernel threads and container threads each consume a PID, which ps aux hides).

**3. Identify the Culprit Process or Pod**

Determine whether a specific pod (a "noisy neighbor" or fork bomb) or a host-level service is leaking processes:

**• Check top PID-consuming cgroups/pods on the node:bash**

systemd-cgtop -p -n 1

Look under /kubepods to trace the high PID count back to a specific pod UID.

**• Check for Zombie processes: Zombies hold onto a PID until their parent reaps them.bash**

ps aux | awk '$8 ~ /^Z/ {print $0}'

If you see hundreds of zombie processes, look at their Parent PID (PPID) to find the misbehaving application.

**• Check for leaked containerd-shim processes:bash**

ps aux | grep containerd-shim | wc -l

Compare this count to your running containers (crictl ps). A massive mismatch indicates orphaned shims.

**4. Immediate Mitigation (Stop the Bleeding)**

• If a specific pod is responsible: Delete or scale down the offending deployment (kubectl scale deployment <name> --replicas=0) so the node recovers immediately.
• If the kernel limit is simply too low for your workload: AWS EC2 instances (especially smaller ones) sometimes default to 32768 or 65536 for pid_max. You can raise it temporarily:bash

sudo sysctl -w kernel.pid_max=4194304

(To make it permanent, add kernel.pid_max = 4194304 to /etc/sysctl.conf and run sudo sysctl -p.)

**5. Long-Term Prevention**

Once the node returns to PIDPressure=False, prevent a single buggy pod from taking down the entire EC2 node again:

1. Set a Per-Pod PID Limit: Configure podPidsLimit in /var/lib/kubelet/config.yaml on your nodes (e.g., podPidsLimit: 1024 or 4096) and restart kubelet (sudo systemctl restart kubelet). This ensures a runaway container hits its own ceiling and crashes rather than starving the whole node.
2. Verify Eviction Thresholds: Check /var/lib/kubelet/config.yaml under evictionHard to ensure pid.available is configured appropriately for your node size (for example, pid.available: "1000" or "10%").
