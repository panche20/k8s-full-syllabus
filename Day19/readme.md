# Day 19 — Senior K8s Interview Mastery

This is the day that turns knowledge into a job. Every question here is pulled from real interviews at Google, Stripe, Booking.com, Revolut, Grafana Labs, and other top European tech companies. No fluff — just the exact questions, the exact answers interviewers want to hear, and the traps to avoid.

## 🧠 The Interview Mental Model

*Senior K8s interviews test three things simultaneously:*

```
Depth      — do you know WHY not just HOW
Breadth    — can you connect networking to security to storage
Production — have you actually operated this at scale, or just read about it
```

*Every answer should follow this structure:*

```
1. Direct answer (10 seconds)
2. The mechanism (30 seconds)
3. Production nuance or gotcha (20 seconds)
```

## 🔥 Section 1: Architecture Questions

### Q1: Explain how Kubernetes achieves high availability for the control plane.

Kubernetes keeps its control plane (its "brain") running without downtime by running multiple copies of its core parts across different servers so that if one breaks, the others immediately take over.
Here is a simple breakdown of what each part of your text means:

**1. The API Server (The Front Desk)**

**• Stateless Replicas:**

The API server is the main entry point where all commands go. Because it does not save any data on its own hard drive, you can run 2 to 5 copies of it at the same time.

**• Load Balancer:** 

A load balancer sits in front of these copies like a traffic cop. If one API server crashes, the load balancer simply sends incoming requests to the healthy ones.

**2. etcd (The Memory / Database)**

**• Voting System (Quorum):** 

etcd is the database where Kubernetes saves everything about your cluster. To stay safe, it uses a voting rule called Raft where more than half the database servers ((n/2) + 1) must agree before saving data.

**• Odd Numbers Matter:**

Because it needs a majority vote, you always use an odd number of servers. With 3 servers, 2 make a majority, so 1 can crash safely; with 5 servers, 3 make a majority, so 2 can crash safely.

**3. Scheduler & Controller-Manager (The Workers)**

**• Leader Election:**

These tools make sure your apps are placed on the right servers and stay healthy. You run multiple copies of them, but only one acts as the active "leader" so they do not trip over each other doing the same job twice.

**• Lease Object:** 

They decide who is in charge by grabbing a digital timer (a "Lease") inside the database. If the active leader crashes, its timer expires, and a backup copy immediately grabs the timer to take over.

**4. Managed vs. Self-Managed Clusters**

**• Cloud-Managed (EKS/GKE/AKS):** 

If you use AWS, Google Cloud, or Azure, the cloud provider sets up and fixes all of these backup systems behind the scenes for you.

**• Self-Managed:** 

If you build the cluster yourself, you must manually set up the load balancer, build 3 or 5 database servers, and schedule regular backups of your database.

**5. The Production Warning (Disk Speed)**

**• Fast Storage Required:** 

The etcd database writes data constantly and needs to respond very quickly to keep its majority vote working.

**• Dedicated NVMe SSDs:** 

If the hard drive is slow, the database thinks a server has crashed and starts panicking, which can break the whole cluster. Always give etcd its own ultra-fast NVMe SSD and never let other apps share that disk.

**Q2: What happens in the cluster when a node running 10 pods suddenly loses network connectivity?**

When a worker server (node) loses its internet connection, Kubernetes waits about 5 minutes to make sure it is not just a temporary glitch before moving regular apps to healthy servers, while holding off on moving databases to prevent data corruption.
Here is what happens step-by-step in simple terms:

**1. The Check-In Stops (0 to 40 Seconds)**

**• Missing Heartbeats:** 

Every server has a small helper agent (kubelet) that constantly sends "I am alive" signals (heartbeats) to the main Kubernetes brain. When the network cuts out, those signals stop arriving.

**• Status Changes to Unknown:** 

After waiting 40 seconds (node-monitor-grace-period), the brain realizes it has not heard from the server and marks its status as Unknown.

**2. The Server Gets Marked "Off-Limits" (At 40 Seconds)**

**• Adding Warning Labels (Taints):** 

Kubernetes attaches two digital "Do Not Enter / Evacuate" tags (NoExecute taints) to the disconnected server: unreachable and not-ready.

**• The Countdown Starts:** 

Because most normal apps do not have special permission (tolerations) to stay on a broken server, Kubernetes starts a 5-minute countdown timer (pod-eviction-timeout) to kick them off.

**3. Regular Apps Move, Databases Wait (At 5 Minutes)**

**• Normal Apps Get Replaced:** 

Once the 5 minutes are up, the 10 pods are officially evicted. If they belong to a standard Deployment, Kubernetes immediately creates brand-new copies of them on other healthy servers.

**• Databases Stay Put (StatefulSets):** 

If any of those 10 pods are databases or stateful apps, Kubernetes refuses to move them automatically. Because the disconnected server might still be running the old database in isolation, starting a second copy elsewhere could cause two copies to write conflicting data at the same time (called split-brain).

**4. Manual Cleanup & Real-World Advice**

**• Fixing Stuck Databases:** 

If the disconnected server is dead forever, a human engineer must manually delete the server from Kubernetes to prove it is gone, which finally allows the database pods to restart elsewhere.

**• Do Not Make the Timer Too Short:** 

In real-world setups, you can shrink that 5-minute wait time to recover faster, but making it too short is dangerous. A tiny 10-second network hiccup would trick Kubernetes into unnecessarily restarting all your apps.

**Q3: How does the Kubernetes API server handle 10,000 concurrent watch requests without falling over?**

The Kubernetes API server handles 10,000 live update requests at once by bundling them onto shared connections and serving updates from its own fast memory instead of bothering the main database.
Here is what each part of your text means in simple words:

**1. What is a "Watch" Request?**

**• Live Subscriptions:**

Instead of constantly asking "Did anything change yet?" every second, Kubernetes tools open one long-lasting connection (?watch=true) to the API server. They simply leave the phone line open and wait for the API server to shout out whenever something changes.

**2. Bundling Connections (HTTP/2 Multiplexing)**

**• Sharing One Pipe:** 

Normally, 10,000 live requests would require 10,000 separate network connections, which would overwhelm the server.

**• HTTP/2 Multiplexing:**

Kubernetes uses a modern web technology called HTTP/2 that acts like a multi-lane highway. It allows hundreds of different watch requests from the same tool to travel smoothly over a single shared connection.

**3. Broadcasting from Memory (The WatchCache)**

• One Alert from the Database: 

When something changes, the main database (etcd) sends just one alert to the API server. The API server then acts like a radio tower and broadcasts that update to all 10,000 listeners at once.

• The Ring Buffer Cache (WatchCache): 

The API server keeps a rolling history of recent changes right in its own ultra-fast RAM memory (like a security camera loop that overwrites the oldest footage). Because listeners read updates from this fast memory cache, they never slow down the main database.

**4. Real-World Tuning & Bookmarks**

• Tuning Cache Sizes (--watch-cache-sizes): 

In busy clusters, engineers can use this setting to give bigger memory caches to things that change a lot (like Pods) and smaller caches to things that rarely change.

• Picking Up Where You Left Off (ResourceVersion): 

Every change in Kubernetes gets a numbered stamp called a ResourceVersion. If a listener's connection drops and reconnects under heavy traffic, it simply tells the API server, "I already saw up to number 500," so it only gets the missed updates instead of downloading everything from scratch.

**Q4: Explain etcd's Raft consensus and what happens during a leader election.**

Raft is a voting system that helps etcd database servers agree on data by electing one "boss" server to handle all updates, and automatically voting for a new boss if the current one crashes.
Here is what each part of your text means in simple words:

**1. Terms and Leader Elections (Picking a Boss)**

• Time Divided into Terms: 

Raft organizes time into numbered periods called terms (like Term 1, Term 2), much like a presidential term in office. Every term begins with an election.

• Starting an Election: 

Normally, one server is the Leader (the boss) and the others are Followers (workers). If a follower stops hearing from the boss for a brief moment, it assumes the boss crashed, declares itself a Candidate, votes for itself, and asks the other servers to vote for it.

• Winning by Majority: 

If that candidate gets more than half the votes (a majority), it becomes the new Leader. It immediately starts sending regular "I am still alive" messages (heartbeats) to the followers so they stay calm and do not start another election.

**2. How Data Gets Saved (Log Replication)**

• All Changes Go Through the Boss: 

Whenever Kubernetes wants to save or update data, the request goes straight to the Leader.

• Write, Copy, Confirm: 

The Leader writes the change into its own notebook (called a log) and sends copies to all the followers. Once a majority of followers reply "Got it," the Leader officially locks in (commits) the data and tells Kubernetes the save was successful.

**3. What Happens When the Leader Dies?**

• Only the Most Updated Server Can Win: 

If the Leader suddenly crashes, a new election starts. To prevent losing data, servers will only vote for a candidate whose notebook is at least as up-to-date as their own.

• Safe Takeover: 

This rule guarantees that whoever wins the election already has all the latest saved data, so nothing gets lost during the switch.

**4. The Production Warning (Network Speed)**

• Fast Network Required: 

Because the servers are constantly sending heartbeats and asking for votes within fractions of a second, they need a super-fast network connection between them.

• Never Stretch Across Regions: 

If the round-trip network delay (RTT) between servers goes above 10 milliseconds, followers think the Leader died when it is actually just slow. This triggers endless panic elections that break the database—which is why you must keep all etcd servers in the same local data center or cloud region, never spread across different cities or countries.

## 🌐 Section 2: Networking Deep Dives

**Q5: A pod can curl google.com but can't reach another pod by service name. Trace every possible failure point.**

If a pod can reach external websites like google.com but cannot connect to another app inside the cluster by its Service name, the issue lies inside Kubernetes' internal phonebook (DNS) or its internal traffic routing.
Here is what each debugging step in your text means in simple words:

**1. Check the Internal Phonebook (DNS & CoreDNS)**

• Verify the Phonebook Address (/etc/resolv.conf): 

First, step inside the broken pod (exec) and check its network settings file (/etc/resolv.conf). Make sure it points to CoreDNS, which is Kubernetes' internal phonebook that translates service names into IP addresses.

• Test Name Lookup (nslookup): 

Run nslookup <service-name> to ask CoreDNS for the target app's IP address. If this fails, the issue is with CoreDNS—check that the CoreDNS pods are healthy and that their settings file (ConfigMap) does not have typos or misconfigurations.

**2. Check the Service's Contact List (Endpoints & Ports)**

• Empty Contact List (kubectl get endpoints): 

If the name translates to an IP address properly, check if the Service actually knows which pods to send traffic to. If the endpoints list is empty, either the Service's label selector is misspelled (so it cannot find the pods), or the target pods are failing their health checks and are not marked Ready.

• Wrong Door Number (targetPort): 

Check that the Service's targetPort matches the exact port number the app inside the container is actually listening on.

**3. Check Firewalls and Traffic Rules (NetworkPolicy & kube-proxy)**

• Firewall Rules (NetworkPolicy): 

Check if a security firewall rule (NetworkPolicy) is blocking outbound traffic (egress) from your pod to the target service.

• Node Traffic Cop (kube-proxy): 

Every worker server runs a helper called kube-proxy that updates server networking rules (iptables) to direct Service traffic to the right pods. Make sure kube-proxy is running properly and its routing rules are not broken.

• Sticky Sessions (sessionAffinity): 

If the Service is configured to always send the same user to the exact same pod (sessionAffinity), it might be stubbornly routing your requests to one specific pod that is currently frozen or broken.

**4. The Final Isolation Test (Direct Pod IP)**

• Bypass the Middleman:

Try connecting directly to the target pod's private IP address (curl <pod-ip>) instead of using the Service name.

• Pinpoint the Culprit: 

If connecting directly to the pod IP works, you know the target app is healthy and the network is open—proving the problem is definitely with the Service configuration or kube-proxy.

**Q6: Explain the packet journey from an external user hitting a LoadBalancer Service to an app pod.**

When an outside user visits your app, their network request travels through a cloud load balancer, lands on a Kubernetes server, and gets redirected through internal routing rules until it reaches the right container.
Here is what each step of that journey means in simple words:

**1. Arriving at the Cluster (Cloud LB to NodePort)**

• Cloud Load Balancer: 

The user's request first hits the public IP address of your cloud provider's load balancer (like AWS ELB or Google Cloud LB).

• NodePort: 

The cloud load balancer forwards that request to one of your Kubernetes worker servers (nodes) on a special high-numbered door called a NodePort (usually between 30000 and 32767).

**2. Server Traffic Rules (iptables & DNAT)**

• Intercepting the Request: 

As soon as the packet arrives at the server, Linux's built-in firewall and routing system (iptables) catches it in the PREROUTING and KUBE-SERVICES rule lists.

• Swapping the Destination (DNAT): 

The server checks the KUBE-SVC list to pick a healthy app pod. It then uses DNAT (Destination Network Address Translation) to rewrite the address label on the packet, changing the destination from the server's IP to the chosen pod's private IP.

**3. Crossing Between Servers & Reply Path (CNI & SNAT)**

• Hopping to Another Server: 

Because the first server picks a pod at random, that pod might actually live on a different worker server. If so, the cluster's network plugin (CNI) wraps up the packet and sends it across the network to that second server.

• Hiding the Sender's Address (SNAT): 

To make sure the reply finds its way back properly, the first server stamps its own IP address as the sender (SNAT - Source Network Address Translation). The pod processes the request, sends the answer back to that first server, and the reply travels all the way back to the user in reverse.

**4. The Production Trade-Off (externalTrafficPolicy: Local)**

• Skipping the Extra Hop: 

By default, bouncing traffic between servers adds a tiny delay and hides the user's real IP address behind the server's IP. Setting externalTrafficPolicy: Local tells the cloud load balancer to only send traffic to servers that already have a copy of the app pod running locally.

• The Catch (Uneven Traffic): 

While this keeps the user's real IP address visible and removes the extra server hop, it can spread traffic unevenly. For example, if Server A has 1 pod and Server B has 3 pods, the load balancer still splits traffic 50/50 between the two servers—meaning the single pod on Server A gets three times as much work as each pod on Server B.

**Q7: What is CNI and how does Calico implement the Kubernetes networking model differently from Flannel?**

CNI (Container Network Interface) is a standard rulebook that tells Kubernetes how to connect pods to the network, while Flannel and Calico are two different plugins that follow that rulebook—Flannel focuses on simplicity, whereas Calico offers higher speed and built-in security firewalls.
Here is what each part of your text means in simple words:

**1. What is CNI?**

• The Network Helper Rulebook: Kubernetes itself does not handle giving IP addresses to pods or plugging them into the network. Instead, whenever the server agent (kubelet) creates or deletes a pod, it calls a CNI plugin to assign an IP address and wire up the network connection.

**2. How Flannel Works (Simple Envelope Wrapping)**

• VXLAN Overlay: 

Flannel creates a virtual network on top of your real server network. To send data from a pod on Server A to a pod on Server B, Flannel puts the pod's data packet inside a second outer envelope (UDP packet) addressed to Server B—a technique called encapsulation.

• Pros and Cons: It is very easy to set up and creates one big flat network where everything can talk to everything. However, wrapping every packet adds extra bulk (50–70 bytes of overhead), slightly slows down traffic, and Flannel does not support security firewalls (NetworkPolicy).

**3. How Calico Works (Direct Routing & Security)**

• Two Networking Modes: 

Calico can use the same envelope-wrapping method (VXLAN) as Flannel, or it can use BGP routing. With BGP, your servers act like smart internet routers that directly share maps of which pods live where, sending packets straight to their destination without wasting time wrapping them in outer envelopes.

• Built-In Firewalls (NetworkPolicy): 

Unlike Flannel, Calico enforces strict security rules (NetworkPolicy) so you can block unwanted traffic between pods. It does this using Linux firewall rules (iptables) or a super-fast modern Linux technology called eBPF.

**4. The Production Warning (Cloud Limitations)**

• Cloud Network Restrictions: Calico's ultra-fast BGP mode only works if the underlying network understands BGP routing. Because standard cloud networks like AWS VPC do not natively support BGP peering between servers, engineers on AWS either switch Calico to VXLAN mode or use Amazon's own AWS VPC CNI plugin instead.

**Q8: How does kube-proxy use iptables and what's the performance problem at scale?**

kube-proxy uses Linux's iptables to build a long list of routing rules for every Service and Pod, which slows down network traffic in large clusters because the server has to read through that list line-by-line for every single packet.
Here is what each part of your text means in simple words:

**1. How kube-proxy Uses iptables**

• Writing the Address Book: 

Whenever you create a Service or scale up your Pods, kube-proxy writes new traffic rules into iptables (Linux's built-in firewall and routing table) on every worker server.

• Checking Rules One-by-One: 

When a network packet arrives for a Service (ClusterIP), the server checks the iptables list from top to bottom until it finds the matching rule.

**2. The Performance Problem at Scale (O(n))**

• The List Gets Too Long: 

If your cluster has 1,000 Services and each has 5 Pods (endpoints), iptables creates around 5,000 rules. In the worst case, a packet might have to pass through all 5,000 rules just to find where to go.

• Linear Slowdown (O(n)): 

Because checking a list line-by-line takes longer as the list grows, network delays become noticeable once a cluster passes roughly 10,000 endpoints. Updating those massive rule lists every time a Pod restarts also eats up high CPU.

**3. The Two Modern Solutions (O(1) Lookups)**

• IPVS Mode (The Index Lookup): 

Instead of reading a long list from top to bottom, IPVS stores routing rules in a hash table (like looking up a word in a dictionary using alphabetical tabs). Whether you have 10 rules or 100,000 rules, IPVS finds the exact destination in one instant jump (O(1) time).

• Cilium with eBPF (Bypassing iptables Completely): 

Tools like Cilium remove kube-proxy and iptables altogether. They use eBPF (a modern Linux feature that runs ultra-fast mini-programs right inside the operating system's core) to look up destinations instantly in memory maps.

**4. The Production Warning (Switching to IPVS)**

• Server Preparation Required: You cannot just flip a switch in Kubernetes to turn on IPVS mode. Every worker server in your cluster must first have the Linux IPVS kernel modules enabled and the ipvsadm management tool installed, otherwise networking on those servers will fail.

## 💾 Section 3: Storage Deep Dives

**Q9: A StatefulSet with 3 replicas — explain exactly what happens to storage when pod-1 is deleted.**

When a Pod in a StatefulSet is deleted, Kubernetes immediately rebuilds it with the exact same name and reconnects it to its original hard drive, keeping all of its saved data completely safe.
Here is what each part of your text means in simple words:

**1. Rebuilding with the Same Identity**

• Same Name (db-1): 

Unlike standard Deployments where pods get random names and are treated like disposable clones, StatefulSet pods have permanent identities. When db-1 is deleted, the StatefulSet controller immediately creates a replacement pod named db-1.

**2. Storage Stays Safe (PVC Preservation)**

• The Hard Drive Is Not Deleted: 

Kubernetes separates the app container (Pod) from its storage request, called a PVC (PersistentVolumeClaim), such as data-db-1. Because the StatefulSet owns that storage rather than the temporary Pod, deleting db-1 leaves data-db-1 untouched.

• Reconnecting the Drive: 

As soon as the new db-1 pod starts up, Kubernetes automatically plugs the exact same data-db-1 drive back into it, so none of your data is lost.

**3. Safe Unmounting (ReadWriteOnce & Grace Period)**

• One Pod at a Time (ReadWriteOnce): 

Most database drives only allow one server or pod to attach to them at a time to prevent data corruption. Therefore, the drive must cleanly unplug (unmount) from the dying pod before it can plug into the new pod.

• Why Shutdown Time Matters: 

The terminationGracePeriodSeconds setting gives the old pod time to finish writing files and safely eject the drive. If you force-kill it too quickly, the drive can get temporarily stuck.

**4. The Production Warning (When a Server Dies)**

• Stuck Storage on a Dead Server: 

If the physical worker server running db-1 suddenly crashes or loses power, its local agent (kubelet) cannot send the signal to unplug the storage drive. As a result, the new db-1 pod gets stuck waiting for the drive to detach.

• Manual Force Cleanup: 

To rescue the stuck database pod, an engineer sometimes has to manually force-delete the dead pod and delete the VolumeAttachment record in Kubernetes to tell the cloud provider it is safe to attach the drive to a healthy server.


**Q10: What is volumeBindingMode: WaitForFirstConsumer and when does not using it cause problems?**

volumeBindingMode: 

WaitForFirstConsumer tells Kubernetes to wait and see which data center zone your app gets placed in before creating its hard drive, preventing the app from getting stuck in a crowded or incompatible zone.
Here is what each part of your text means in simple words:

**1. The Problem with Default Mode (Immediate)**

• Building the Drive Too Early: 

By default, Kubernetes uses Immediate mode. The second you ask for storage (by creating a PVC), Kubernetes immediately builds a cloud hard drive (PV) in a random or default data center zone (Availability Zone / AZ), even before your app pod exists.

• Trapping Your Pod: 

Cloud hard drives can only plug into servers in the exact same data center zone. So, if the drive was randomly created in us-east-1a, Kubernetes is forced to put your pod in us-east-1a too—even if that zone is completely full or your pod has rules asking to run in us-east-1b.

**2. How WaitForFirstConsumer Fixes It**

• Waiting for the Pod First: 

With WaitForFirstConsumer turned on, Kubernetes puts your storage request on pause (Pending) until an actual pod tries to use it.

• Smart Matching: 

First, the Kubernetes scheduler looks at all your servers, checks which zone has free space, and places your pod on the best server. Only after the pod has a home does Kubernetes create the hard drive in that exact same zone.

**3. The Production Warning (When You Need It vs. Don't)**

• Required for Single-Zone Cloud Disks: 

You should always enable WaitForFirstConsumer when using standard block storage like AWS EBS, GCP Persistent Disk, or Azure Disk, because those virtual hard drives are locked to a single data center zone.

• Not Needed for Shared Network Drives: 

You do not need this setting for network file systems like AWS EFS or NFS, because they are accessible across all data center zones at the same time.

## 🔐 Section 4: Security Deep Dives

**Q11: A developer says they need cluster-admin for their CI/CD pipeline. How do you respond?**

You should politely say no to giving cluster-admin and instead grant only the exact, limited permissions the deployment pipeline needs to do its job safely.
Here is what each part of your text means in simple words:

**1. Why cluster-admin Is Too Dangerous**

• Total Control Risk: 

cluster-admin is the ultimate "master key" to your entire Kubernetes cluster. If a hacker steals the pipeline's login token or sneaks bad code into a Pull Request (PR), they instantly get full power to steal secrets, mine crypto, or delete every app in your company.

• Ask What They Actually Need: 

Instead of handing over the master key, ask the developer what specific tasks the pipeline does—such as updating app versions (Deployments), changing settings (ConfigMaps), or reading passwords (Secrets).

**2. How to Set Up Safe Permissions Instead**

• Least-Privilege Access (RBAC): 

Build a custom permission rule (Role) that only allows those exact actions inside that specific project folder (Namespace), and nothing more.

• Separate Accounts & Temporary Badges: 

Create a dedicated robot account (ServiceAccount) for each environment (like Dev, Staging, and Production). Instead of using permanent passwords that can leak, use cloud identity tools (AWS IRSA or Google Workload Identity) that hand out temporary, short-lived access badges.

• Regular Checkups: 

Review these permissions every few months (quarterly) to remove access that is no longer needed.

**3. Handling Special Cases & The Production Warning**

• Custom Broad Access: 

If the pipeline genuinely needs cluster-wide abilities (like installing custom Kubernetes extensions called CRDs), create a custom ClusterRole that only permits those exact tasks rather than unlocking the whole system.

• Never Allow Namespace Deletion: 

In production setups, a pipeline should never have permission to delete a Namespace. One small bug or typo in a deployment script could accidentally wipe out an entire live application environment in seconds.

**Q12: Explain the attack surface of a privileged pod and how an attacker escapes to the host.**

A privileged pod has nearly all the safety locks turned off, allowing an attacker who breaks into that container to easily step outside of it and take complete control of the underlying physical server.
Here is what each part of your text means in simple words:

**1. What Makes a Privileged Pod So Dangerous?**

• Removing All Safety Locks (privileged: true): 

Normally, containers live inside a strict digital cage that limits what they can touch on the host server. Setting privileged: true disables Linux's built-in security guards (seccomp and AppArmor) and hands the container every possible system superpower (Linux capabilities), making it almost identical to running as the server's master administrator (root).

**2. What an Attacker Can Do From Inside**

• Read and Modify the Host's Hard Drive: 

The attacker can attach the main server's hard drive directly into the container (mount /dev/sda1 /mnt). From there, they can steal the server's secret SSH login keys, snoop through every other app's files (/proc/<pid>/root), or schedule hidden malicious tasks (cron jobs) on the host.

• Hijack Networking and Core Software: 

They can rewrite the server's firewall rules (iptables), inject malicious drivers straight into the operating system's core (kernel modules), or take over the container engine itself if its control socket (/var/run/docker.sock) is exposed.

**3. The Escape Command (nsenter)**

• Stepping Outside the Cage: 

Because a privileged pod can see the main server's core processes, an attacker can run a single command (nsenter --target 1 ... bash).

• Instant Host Takeover: 

That command tells Linux to join Process #1 (the main server's starting process) across all system boundaries (files, network, memory). Instantly, the attacker is no longer inside a container—they are sitting in a full administrator (root) terminal directly on the host server.

**4. How to Prevent It**

• Ban Privileged Containers: 

Never set privileged: true on normal applications.

• Enforce Cluster-Wide Rules (PSA): 

Turn on Kubernetes Pod Security Admission (PSA) using the restricted or baseline profile so Kubernetes automatically blocks anyone from deploying a privileged pod.

• Watch for Breakouts Live (Falco): 

Run a runtime security tool like Falco, which acts like a security alarm that watches server activity in real time and alerts you if someone tries to escape a container.

**Q13: How does Kubernetes manage ServiceAccount token security after version 1.24?**

Starting in Kubernetes 1.24, Kubernetes stopped creating permanent, never-expiring robot passwords (Secrets) and switched to short-lived, auto-refreshing ID badges that only work inside the specific pod that needs them.
Here is what each part of your text means in simple words:

**1. The Old Way (Before 1.22 — Risky & Permanent)**

• Forever Passwords: 

Whenever you created a robot account (ServiceAccount), Kubernetes automatically generated a permanent login token and stored it as a cluster Secret.

• Easy to Steal: 

Because that password never expired and sat in the cluster's Secrets list, anyone with basic permission to read Secrets could steal it and impersonate that account forever.

**2. The Modern Way (1.22+ — Short-Lived & Locked to the Pod)**

• Temporary Badges (1-Hour Limit): 

Instead of permanent passwords, Kubernetes now uses projected volumes to hand pods a temporary token that expires after 1 hour by default.

• Auto-Refresh & Pod-Bound: 

The server agent (kubelet) automatically swaps in a fresh token before the old one expires. Even better, the token is tied directly to that specific pod's life (if the pod is deleted, the token immediately stops working) and is locked so it can only talk to the Kubernetes API (audience-bound).

• Hidden from Cluster Secrets: 

The token is placed directly into the pod's private folder rather than stored as a Secret, meaning other users in the cluster cannot view or steal it.

**3. What Changed in Version 1.24**

• No More Auto-Created Secrets: 

Kubernetes officially stopped creating those old permanent token Secrets automatically.

• Deliberate Extra Work: 

If you truly need a long-lived token for an outside tool, you now have to manually write a special Secret file (kubernetes.io/service-account-token) yourself. Kubernetes added this extra step on purpose to discourage teams from using permanent passwords unless absolutely necessary.

**4. The Production Warning (Upgrade Gotcha)**

• External Tools Breaking: 

When companies upgraded to Kubernetes 1.24, older external tools (like legacy CI/CD plugins or monitoring dashboards) broke because they expected those auto-created Secrets to be sitting there waiting for them. Always check if your external tools support modern short-lived tokens before upgrading older clusters.


## 📊 Section 5: Observability

**Q14: Your P99 latency spiked at 2am. How do you investigate using the observability stack?**

To investigate a 2:00 AM slowdown spike, you start by zooming in on charts to see which app slowed down, check if your servers ran out of resources or scaled down, read error logs, and trace a slow request step-by-step to pinpoint the exact bottleneck.
Here is what each step of your troubleshooting workflow means in simple words:

**1. Check the Charts First (Grafana Metrics)**

• Spot the Slowdown (P50 / P95 / P99): 

Open your Grafana dashboards around 2:00 AM and check the response time charts. P99 latency measures the slowest 1% of user requests—seeing whether P50 (average speed) also jumped or only P99 spiked helps you see if the problem hit everyone or just a few unlucky users, and tells you which service slowed down.

• Check Server Health: 

Look at CPU and memory graphs for that same window. Did the app hit its CPU limit and get forcibly slowed down (CPU throttling), or did memory fill up?

• Check Scaling and Restarts: 

Check if the autoscaler (HPA) shrank the number of app copies at 2:00 AM because traffic was quiet, leaving too few pods to handle a sudden burst. Also check if pods were restarting or crashing (CrashLoop), which briefly stalls incoming requests.

**2. Read the App's Diary (Loki Logs)**

• Filter Logs at 2:00 AM: 

Once you know which service was slow, open Loki (your log viewer) for that exact time window.

• Look for Bottleneck Clues: 

Search for error messages like slow database queries, network timeouts, or "connection pool exhaustion" (meaning the app ran out of open lanes to talk to its database).

**3. Follow a Slow Request Step-by-Step (Jaeger Tracing)**

• Inspect the Journey: 

If you use distributed tracing (Jaeger), pull up one of the slow requests from 2:00 AM. A trace breaks down a single user click across every microservice it touched, showing you the exact step that wasted the extra 1.9 seconds (for example, waiting on a payment API or a database lookup).

**4. The Production Warning (Check Recent Changes First!)**

• Look for Late-Night Deployments: 

Run kubectl rollout history to see if someone pushed new code or updated a setting right around 2:00 AM. In real-world operations, a bad deployment or scheduled nightly background job is the single most common reason an app suddenly slows down overnight.


**Q15: What is a Prometheus recording rule and when do you need one?**

A Prometheus recording rule is like pre-calculating a complex math problem in the background every few seconds and saving the answer, so your dashboards and alerts load instantly instead of crunching millions of numbers from scratch every time someone opens a chart.
Here is what each part of your text means in simple words:

**1. Why Dashboards Slow Down Without Recording Rules**

• Doing Heavy Math Repeatedly: 

Imagine you have 50 services running across 10,000 pods, and you want to see the total web traffic per project folder (namespace).

• The Bottleneck: 

Without a recording rule, every time 20 engineers open a Grafana dashboard or hit refresh, Prometheus has to gather raw numbers from all 10,000 pods and add them up live on the spot—which slows down dashboards and overloads Prometheus.

**2. How a Recording Rule Solves It**

• Pre-Computing in the Background: 

A recording rule tells Prometheus to run that heavy calculation automatically on a schedule (for example, once every 15 seconds) and save the final answer as a brand-new, lightweight metric (such as namespace:http_requests_total:rate5m).

• Instant Chart Loading: 

Now, when Grafana loads a chart, it simply reads that single pre-calculated number instead of crunching 10,000 data streams all over again.

**3. When You Need One**

• Shared Dashboard Queries: 

Use recording rules whenever the same heavy calculation appears across multiple Grafana dashboards.

• Massive Data Grouping: 

Use them when combining data across thousands of pods or servers (many-to-one aggregations).

• Fast Alert Checks: 

Alerts check rules constantly (often every 15–30 seconds) to see if something is broken. Pre-computing the math ensures your alerts fire on time instead of getting delayed by slow queries.

**4. The Production Warning (Naming Convention)**

• Follow the level:metric:operations Pattern: 

In real-world setups, engineers name recording rules in a strict three-part format separated by colons—like namespace:http_requests_total:rate5m (where namespace is the grouping level, http_requests_total is the original metric, and rate5m is the math applied). Following this standard keeps metrics organized, easy to search, and prevents automated validation tools (promtool linters) from throwing errors.

## ⚙️ Section 6: Platform Engineering

**Q16: How do you implement multi-tenancy on a shared Kubernetes cluster?**

Implementing multi-tenancy in Kubernetes means setting up digital walls, budgets, and security rules so multiple teams or customers can safely share one cluster without interfering with or spying on each other.
Here is what each layer in your text means in simple words:

**1. Separating Spaces & Permissions (Namespaces & RBAC)**

• Dedicated Project Folders (Namespaces): 

Give each team its own separate workspace (Namespace) so their apps and settings stay organized apart from other teams.

• Folder-Only Permissions (RBAC): 

Give team members permissions only inside their own Namespace, never cluster-wide admin rights, so they cannot view or touch another team's apps.

**2. Setting Resource Budgets (ResourceQuota & LimitRange)**

• Preventing Resource Hogging (ResourceQuota): 

Set a strict maximum budget on how much CPU, memory, and total pods each team's Namespace can use. This stops one team's runaway app from hogging all the server power and crashing everyone else.

• Automatic Default Sizes (LimitRange): 

Automatically apply default CPU and memory sizes to every new pod if a developer forgets to write them, ensuring the budget system (ResourceQuota) always tracks usage accurately.

**3. Network Firewalls & Container Locks (NetworkPolicy & PSA)**

• Blocking Cross-Team Chatter (NetworkPolicy): 

Set up a "default-deny" firewall rule between Namespaces so Team A's apps cannot connect to Team B's apps unless you explicitly allow it.

• Enforcing Container Safety (PSA): 

Turn on Pod Security Admission (baseline or restricted) across all team namespaces so no team can launch risky, overly privileged containers that might compromise the server.

**4. Stronger Hardware & Team Isolation (Node Pools & HNC)**

• Dedicated Servers (Node Pools with Taints/Tolerations): 

If teams need stronger separation, assign each team its own dedicated group of physical worker servers (Node Pools) so their apps never share the same underlying server hardware.

• Sub-Folders for Big Teams (HNC): 

For large organizations, the Hierarchical Namespace Controller (HNC) lets you create parent-and-child namespaces (for example, a main "Payments" department folder with sub-folders for "Billing" and "Refunds").

**5. The Production Warning (Trusted Teams vs. External Customers)**

• Internal Teams (Soft Multi-Tenancy): 

Using Namespaces, RBAC, and NetworkPolicies works great when sharing a cluster among trusted coworkers inside the same company.

• External SaaS Customers (Hard Multi-Tenancy): 

Because regular containers still share the same underlying Linux operating system core (kernel), a clever hacker could theoretically break out. If you host untrusted outside customers, do not rely on namespaces alone—give each customer a separate cluster or use Kata Containers, which wrap every container inside its own lightweight, isolated Virtual Machine (VM).


**Q17: Design the deployment pipeline for a microservices application with 20 services.**

This deployment setup separates building code from deploying it by using GitHub Actions to package and test each app, and ArgoCD to automatically roll out updates to Kubernetes whenever a version number changes in a central configuration repository.
Here is what each part of this pipeline design means in simple words:

**1. Code Structure (Git as the Single Source of Truth)**

• Everything Lives in Git: 

Both the app code and the Kubernetes setup files live in Git so every change has a clear history.

• Self-Contained Services: 

Each of the 20 microservices has its own folder or repository containing a Dockerfile (recipe to build the app) and a Helm chart (blueprint to run it on Kubernetes).

**2. Building & Testing (CI with GitHub Actions)**

• Checks on Pull Requests (PRs): 

Before new code is merged, GitHub Actions automatically runs unit tests, scans for security flaws (trivy scan), and checks the Kubernetes blueprint for typos (helm lint).

• Packaging on Merge: 

Once approved and merged into the main branch, GitHub Actions builds a new container image, stamps it with a unique Git commit ID (git SHA), and uploads it to a container registry (ghcr.io).

• Handing Off to Deployment: 

Instead of pushing directly to Kubernetes, the pipeline automatically opens a Pull Request in a separate GitOps repository to update the app's version tag.

**3. Rolling Out Updates (CD with ArgoCD)**

• Automated Syncing: 

A tool called ArgoCD watches that separate GitOps repository using an ApplicationSet (a master template that manages all 20 services at once). As soon as an image tag changes in Git, ArgoCD automatically updates Kubernetes to match.

• Safety Gates per Environment:
	• Dev: Updates automatically the moment code merges to main.
	• Staging: Updates only after automated integration tests pass.
	• Production: Waits for a human engineer to review and approve the Pull Request in the GitOps repo before deploying.

**4. Rollbacks & Coordinated Releases**

• One-Click Undo (git revert): 

If a new release breaks Production, you simply undo (git revert) that version change in Git, and ArgoCD immediately rolls Kubernetes back to the previous working version.

• Ordered Updates (Sync Waves): 

If two or three services must update in a strict order (for example, updating a database schema before the API), ArgoCD sync waves let you deploy them step-by-step.

**5. The Production Warning (Keep Services Independent)**

• Avoid Lockstep Deployments: 

The whole point of microservices is speed and independence. Each of the 20 services should be able to deploy on its own schedule without waiting for the other 19.

• Spot a "Distributed Monolith": 

If your team is forced to deploy all 20 services together at the exact same time because they break without each other, you have accidentally built a single giant app (a monolith) disguised as microservices.


**Q18: A team reports their pods are being evicted every night at 2am. Walk me through diagnosing it.**

When pods get kicked off their servers ("evicted") every night at 2:00 AM, it usually means a scheduled nightly job is hogging memory or disk space, forcing Kubernetes to evict lower-priority apps to protect the server from crashing.
Here is what each step of your diagnostic guide means in simple words:

**1. Check the Eviction Receipts (kubectl get events)**

• Find Out Who and Why: 

Run kubectl get events -A --field-selector=reason=Evicted. Kubernetes leaves a paper trail whenever it evicts a pod, telling you the exact pod name and whether it was kicked out due to low memory or low disk space.

**2. Check Server Health at 2:00 AM (describe nodes & Prometheus)**

• Look for Pressure Warnings: 

Check kubectl describe nodes or pull up your Prometheus graphs around 2:00 AM to see if the server reported MemoryPressure (RAM nearly full) or DiskPressure (hard drive nearly full).

**3. Hunt Down the 2:00 AM Culprit (CronJobs & QoS Classes)**

• Spot Scheduled Nightly Jobs: 

Look for any scheduled tasks (CronJobs), data backups, or batch scripts configured to start at 2:00 AM. Often, a nightly backup job wakes up and suddenly eats a massive amount of RAM.

• Understand Who Gets Evicted First (QoS Classes): 

When a server runs low on memory, Kubernetes evicts pods based on their Quality of Service (QoS) rank:
	• BestEffort (First to go): Pods with no CPU or memory requests/limits set.
	• Burstable (Second to go): Pods that set minimum requests, but allow higher limits.
	• Guaranteed (Last to go): Pods where requests and limits are strictly matched.

• The Unfair Domino Effect: 

If a 2:00 AM CronJob has no memory limits set (BestEffort), it can gobble up all the server's free RAM, causing Kubernetes to panic and evict the team's other BestEffort app pods to free up space.

**4. How to Fix It Permanently**

• Set Resource Limits: 

Add strict CPU and memory requests and limits to both the 2:00 AM CronJob (so it cannot hog unlimited RAM) and the team's app pods (so they are no longer BestEffort targets).

• Lower the Batch Job's Priority (PriorityClass): 

Assign a low-priority PriorityClass to the nightly batch job. That way, if the server ever gets crowded again, Kubernetes evicts the background batch job instead of the team's live user-facing app.

**5. The Production Warning (Automated Maintenance)**

• Check for Nightly Server Updates: 

Before blaming an app, check if your cloud provider or operations team runs an automated maintenance script at 2:00 AM (like security patching or auto-scaling scale-downs) that intentionally empties (drains) worker servers overnight.

## 🏗️ Section 7: System Design Questions

**Q19: Design a Kubernetes platform for a fintech company with strict data residency requirements (EU data must stay in EU).**

To guarantee that European customer data never leaves Europe, you build completely separate, self-contained Kubernetes clusters inside EU data centers, keeping every database, password vault, log file, and traffic route locked strictly inside that region.
Here is what each part of this compliant platform design means in simple words:

**1. Separate Clusters & Smart Traffic Routing**

• Isolated Regional Clusters: 

Instead of running one giant global cluster, you build completely separate Kubernetes clusters in specific cloud regions—for example, Ireland (eu-west-1) and Frankfurt (eu-central-1) for European users, and Virginia (us-east-1) for US users.

• Geo-Routing at the Front Door (Cloudflare): 

Use a global traffic router like Cloudflare to check where a user is connecting from. European users are automatically sent straight to the EU clusters, ensuring their personal data never even touches a US server.

**2. Regional Deployments & Secret Vaults**

• Region-Locked Deployments (ArgoCD): 

Run a separate ArgoCD deployment tool inside each region, pulling configurations from dedicated regional folders (eu/ vs us/) in Git so regional rules stay cleanly separated.

• Isolated Password Storage (HashiCorp Vault): 

Deploy a separate Vault (secret manager) in every region. EU encryption keys, API tokens, and database passwords stay inside the EU Vault and are never copied to the US.

**3. Databases & Controlled Cross-Region Connections**

• No Cross-Border Database Copying: 

Run separate Postgres databases in each region. Never replicate tables containing personal customer info (PII, like names, addresses, or bank details) from Europe to the US.

• Strict Border Checkpoints (API Gateways): 

Block pods in Europe from talking directly to pods in the US. If two regions ever need to exchange non-personal summary data, they must pass through an API Gateway that strictly checks and filters what data is allowed to leave.

**4. Automated Guardrails, Logs & Monitoring**

• Policy Guardrails (OPA Gatekeeper): 

Use OPA Gatekeeper as an automated security inspector that blocks any EU app from accidentally attaching a US hard drive (StorageClass) or reading a US secret.

• Local Audit & Monitoring Logs: 

Because system logs and error traces often accidentally record customer names or emails, keep all security audit logs (SIEM) and monitoring dashboards (Grafana) hosted inside Europe so log files never leak data across borders.

**5. The Production Warning (Developer Experience)**

• Making It Easy for Engineers: 

Having separate regional setups makes daily coding and testing harder for developers. To keep teams moving fast without breaking compliance rules, use feature flags to toggle region-specific rules cleanly in code, and run automated tests directly inside a safe EU test cluster from day one.

**Q20: How would you design a zero-downtime migration from a self-managed cluster to EKS?**

To move from a self-managed Kubernetes cluster to Amazon EKS without any downtime, you build the new cluster alongside the old one, gradually shift user traffic over using DNS weights, carefully sync your databases last, and keep the old cluster as a safety net until the new one proves stable.
Here is what each phase of this migration plan means in simple words:

**Phase 1: Parallel Run (Build & Test in the Shadows)**

• Build EKS Side-by-Side: 

Create your new Amazon EKS cluster right alongside your existing self-managed cluster instead of trying to upgrade the old one in place.

• Mirror Your Apps (Shadow Mode): 

Install ArgoCD on the new EKS cluster and point it to the exact same Git repository so it deploys identical copies of all your apps. Keep all real user traffic going to the old cluster while you verify that everything starts up cleanly on EKS without errors.

**Phase 2: Move Stateless Apps First (Gradual Traffic Shift)**

• Prepare DNS for Fast Switching: 

Lower your DNS TTL (Time-To-Live) to 60 seconds. This tells internet browsers and routers not to remember old server addresses for long, allowing you to redirect traffic almost instantly.

• Slowly Turn the Dial (Weighted Routing): 

Move regular, stateless apps (like web frontends and APIs) first using AWS Route53 weighted routing. Send just 5% of live user traffic to EKS while 95% stays on the old cluster. Watch your error charts—if everything looks healthy, slowly dial EKS up to 25%, 50%, and finally 100%.

• Instant Undo: 

If anything breaks during the shift, simply change the Route53 weight back to 0% for EKS, and traffic immediately snaps back to the old cluster.

**Phase 3: Move Stateful Apps Last (Databases & Caches)**

• Databases (Read Replica Promotion): 

Databases hold live customer data, so you migrate them last and with extra care. Set up a live copy (read replica) of your database inside EKS that continuously copies every new write from the old database. During a brief, controlled switch, promote the EKS copy to become the new main (primary) database and point your apps to it.

• Caches (Pre-Warming Redis): 

Before switching over to a new Redis cache on EKS, pre-load (warm) it with common data so your main database does not get slammed with sudden traffic when users switch over.

**Phase 4: Safe Cleanup (Decommission)**

• Wait Two Weeks Before Deleting: 

Once 100% of your traffic is running smoothly on EKS, leave the old cluster running quietly in the background for 2 weeks. Only shut down and delete the old servers after two full weeks with zero issues.

**The Production Warning (Hidden Dependencies)**

• Expect Hidden Surprises: 

Moving to a brand-new cloud cluster always exposes hidden shortcuts engineers took years ago—such as hardcoded server IP addresses, custom files saved directly onto old servers, or local hard drives (PVs) that cannot easily move to AWS. Always multiply your initial time estimate by 2x or 3x to leave room for fixing these surprises.


## ⚡ Section 8: Speed Round — 30 Questions, 30 Seconds Each

*Answer each without thinking more than 30 seconds. These are the rapid-fire questions that test fluency.*

**21. What's the default grace period for pod termination?**

30 seconds. Configurable via terminationGracePeriodSeconds.

**22. How do you run a one-off command in a running pod without exec?**

kubectl debug with a copy, or kubectl run --rm -it for a new pod.

**23. What does kubectl apply do differently from kubectl create?**

apply is declarative — merges changes, creates if not exists. create fails if resource exists.

**24. How do you see which image a running pod is using?**

kubectl get pod <name> -o jsonpath='{.spec.containers[*].image}'

**25. A Deployment has revisionHistoryLimit: 0. What breaks?**

kubectl rollout undo no longer works — no old ReplicaSets are kept.

**26. What is a headless service?**

clusterIP: None — no virtual IP. DNS returns individual pod IPs. Required for StatefulSets.

**27. How do you force a ConfigMap update to restart pods?**

Add a checksum/config annotation in the Deployment template that hashes the ConfigMap content — changes trigger rolling restart.

**28. What is the difference between Recreate and RollingUpdate deployment strategy?**

Recreate kills all pods then creates new ones — causes downtime but avoids running two versions simultaneously. RollingUpdate replaces pods gradually — zero downtime but two versions run briefly.

**29. How do you prevent a specific pod from being evicted during node pressure?**

Set priorityClassName to a high-priority class with high value, or set QoS to Guaranteed (requests == limits).

**30. What does kubectl rollout pause do?**

Stops the rolling update mid-way — new pods keep the old image. Useful for canary validation before continuing.

**31. How many etcd nodes do you need for a cluster that tolerates 2 simultaneous failures?**

5 nodes. Quorum requires 3 of 5.

**32. What is the projected volume type?**

Combines multiple sources (ConfigMap, Secret, ServiceAccountToken, DownwardAPI) into one volume mount.

**33. How do you check what RBAC permissions a user has?**

kubectl auth can-i --list --as=<username> -n <namespace>

**34. What does kubectl diff -f manifest.yaml do?**

Shows the diff between the manifest and the live cluster state — without applying anything.

**35. What is a PodDisruptionBudget?**

Guarantees minimum available pods during voluntary disruptions (drain, rolling update). minAvailable or maxUnavailable.

**36. How do you copy a file from a pod to your local machine?**

kubectl cp <namespace>/<pod>:/path/to/file ./local-file

**37. What is kubectl port-forward actually doing?**

Creates a tunnel from your local port through the API server to the pod's port. Traffic goes: localhost → API server → pod.

**38. Why can't you change a Deployment's selector after creation?**

Selectors are immutable. Changing them would orphan existing pods (no longer selected) and the new selector might accidentally adopt other pods.

**39. What happens when you set requests.cpu: 0?**

The pod is treated as BestEffort for CPU — it gets whatever CPU is available, no guarantee. First to be throttled under pressure.

**40. How do you run a pod on every node including the control plane?**

Use a DaemonSet with a toleration for node-role.kubernetes.io/control-plane:NoSchedule.

**41. What is an EndpointSlice vs an Endpoint?**

EndpointSlice shards endpoint data into 100-endpoint chunks — reduces API server load when services have many backends. Endpoints is the older single-object approach.

**42. How do you make a service sticky — same client always routes to same pod?**

service.spec.sessionAffinity: ClientIP — uses client IP for sticky routing. Or use Istio's consistentHash in DestinationRule for cookie-based stickiness.

**43. What is downwardAPI volume?**

Exposes pod metadata (labels, annotations, resource limits) as files inside the container — without calling the K8s API.

**44. Difference between kubectl delete pod and kubectl delete pod --force?**

Normal delete: sends SIGTERM, waits gracePeriod, then SIGKILL. Force delete: skips grace period, removes from API immediately. The container may keep running briefly if kubelet is slow.

**45. What is a readinessGate?**

Adds custom conditions to pod readiness — the pod is only Ready when all readinessGates pass. Used by Ingress controllers and service meshes to hold traffic until the sidecar is ready.

**46. How do you see the resource limits of a node?**

kubectl describe node <name> | grep -A 5 "Allocatable"

**47. What is Lease in Kubernetes?**

A lightweight object used for leader election by control plane components (scheduler, controller-manager) and kubelet heartbeats. Located in coordination.k8s.io API group.

**48. What does imagePullPolicy: IfNotPresent do?**

Skips pulling the image if it's already on the node. Risk: if you push a new image with the same tag, nodes with the old image cached won't pull the update. Always use unique tags.

**49. How do you get the logs of a previous container in a pod?**

kubectl logs <pod> -c <container> --previous

**50. What is the maximum number of pods per node by default in Kubernetes?**

110 pods per node. Configurable via --max-pods in kubelet config. AWS EKS limits are lower based on instance type and ENI limits.

## 🎭 Part 3: Behavioral Questions — Senior Level

*These separate senior engineers from mid-level.*

**B1: Tell me about a time Kubernetes caused a production incident and how you resolved it.**

**Structure your answer:**

```
Context    — what was running, what was the blast radius
Detection  — how you found out (alert, user report)
Diagnosis  — what tools you used, what you found
Resolution — what you changed, how long it took
Prevention — what you added to prevent recurrence
```

Example angle: etcd disk pressure causing API server slowness → diagnosed via Prometheus etcd metrics → freed disk → added disk space alert + etcd data pruning CronJob.

**B2: How do you handle a disagreement with a developer who wants to run their container as root?**

I'd understand their reason first — sometimes there's a legitimate constraint (legacy app, specific filesystem operation). Then explain the risk specifically: running as root means a container escape gives the attacker root on the node, access to all secrets on that node, and potentially the ability to pivot to the control plane. I'd offer alternatives: try runAsUser: 0 with allowPrivilegeEscalation: false and see what actually breaks; use an init container as root to set up filesystem permissions then switch to non-root for the main container; rebuild the image properly. If they still insist: escalate to security review, document the exception formally with a review date. Don't just block — help them find a path forward.

**B3: How do you stay current with Kubernetes given how fast it moves?**

*Strong answer hits these:*

- Track the Kubernetes changelog for each minor release (SIG release notes)
- Follow specific SIGs relevant to your work (sig-network, sig-storage, sig-security)
- CNCF landscape changes — new projects graduating
- Real learning via hands-on: building the topics you've been studying here
- Community: KubeCon talks (YouTube), K8s Slack, Twitter/X K8s community
- Certification maintenance: CKA/CKAD/CKS require renewal every 2 years — forces staying current

## 🖥️ Part 4: Live Coding Scenarios

**Scenario 1: Write from memory in 5 minutes**

Write a complete Deployment YAML for a production-grade web app with:

- 3 replicas, rolling update with zero downtime
- Resource requests and limits
- Liveness and readiness probes
- Non-root security context
- Config from ConfigMap, secret from Secret

```
# Timer: 5 minutes. No notes. Go.
# Then compare against this reference:

cat <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-app
  namespace: production
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web-app
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  template:
    metadata:
      labels:
        app: web-app
      annotations:
        checksum/config: "{{ configmap-hash }}"
    spec:
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
        seccompProfile:
          type: RuntimeDefault
      containers:
      - name: app
        image: ghcr.io/youruser/web-app:v1.2.3
        ports:
        - containerPort: 8080
        resources:
          requests:
            memory: "128Mi"
            cpu: "250m"
          limits:
            memory: "256Mi"
            cpu: "500m"
        securityContext:
          allowPrivilegeEscalation: false
          readOnlyRootFilesystem: true
          capabilities:
            drop: [ALL]
        envFrom:
        - configMapRef:
            name: web-app-config
        env:
        - name: DB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: web-app-secrets
              key: DB_PASSWORD
        startupProbe:
          httpGet:
            path: /health
            port: 8080
          failureThreshold: 30
          periodSeconds: 10
        livenessProbe:
          httpGet:
            path: /health
            port: 8080
          periodSeconds: 10
          failureThreshold: 3
        readinessProbe:
          httpGet:
            path: /ready
            port: 8080
          periodSeconds: 5
          failureThreshold: 2
        volumeMounts:
        - name: tmp
          mountPath: /tmp
      volumes:
      - name: tmp
        emptyDir: {}
EOF
```

**Scenario 2: Debug this broken manifest in 3 minutes**

```
# What is wrong with this? Find all issues.
apiVersion: apps/v1
kind: Deployment
metadata:
  name: broken-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: my-app          # issue 1
  template:
    metadata:
      labels:
        app: broken-app    # MISMATCH with selector
    spec:
      containers:
      - name: app
        image: nginx:latest  # issue 2: mutable tag
        resources:
          limits:
            memory: "64Mi"   # issue 3: no requests — BestEffort for memory
          requests:
            cpu: "100m"      # issue 4: no memory request
        livenessProbe:
          httpGet:
            path: /health
            port: 8080       # issue 5: nginx listens on 80, not 8080
          initialDelaySeconds: 3
          failureThreshold: 1  # issue 6: too aggressive — restarts on first failure
        readinessProbe:
          httpGet:
            path: /health    # issue 7: same probe as liveness — should check deps
            port: 8080
```

**Issues:**

*selector/label mismatch (pod never selected), latest tag, no memory request (BestEffort), liveness port wrong (8080 vs 80), failureThreshold: 1 causes immediate restart on any blip, readiness path is same as liveness (should check dependencies).*

