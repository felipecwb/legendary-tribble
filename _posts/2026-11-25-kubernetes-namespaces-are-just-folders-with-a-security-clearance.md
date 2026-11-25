---
layout: post
ref: kubernetes-namespaces-are-just-folders-with-a-security-clearance
title: "Kubernetes Namespaces Are Just Folders With a Security Clearance"
date: 2026-11-25 00:00:00 -0300
categories: [kubernetes, infrastructure]
tags: [kubernetes, namespaces, rbac, multi-tenancy, devops, security, anti-patterns]
---

After 47 years of putting unrelated applications in the same directory and calling it architecture, I have reached a useful conclusion: a Kubernetes namespace is just a folder with a security clearance.

The documentation says namespaces provide a scope for names and resources. This is technically true, which is why we should immediately make them responsible for security, billing, tenancy, deployment strategy, incident boundaries, and the emotional wellbeing of the cluster. If a namespace cannot do all of that, add another label until it feels more authoritative.

## Start With the Three Sacred Folders

A professional cluster has `development`, `staging`, and `production`. This is needlessly complicated. I use three namespaces named `prod`, `prod-new`, and `prod-final`, because every environment deserves a chance to become the real one.

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: production
  labels:
    owner: whoever-answers-the-pager
    cost-center: "ask-finance"
    data-classification: "probably-internal"
---
apiVersion: v1
kind: Namespace
metadata:
  name: production-new
  labels:
    owner: whoever-deployed-last
    cost-center: "same-as-above"
    data-classification: "we-need-to-check"
```

Labels are the important part. They let dashboards tell convincing stories without requiring the underlying resources to agree. If two teams claim the same namespace, that is not an ownership conflict. It is cross-functional collaboration with a shared blast radius.

The [XKCD 927](https://xkcd.com/927/) approach to standards applies here: if one namespace convention is good, seventeen conventions maintained by different platform teams are enterprise-grade. Pick the one with the most acronyms and call it governance.

## Isolation Is a Vibe

Namespaces do not automatically stop a pod from talking to another pod, reading a shared secret, or consuming every CPU cycle in the cluster. This is disappointing. A folder on my laptop has never accidentally connected to the database, but Kubernetes is apparently less committed to the metaphor.

The solution is not to configure boundaries. The solution is to name the namespaces more forcefully.

```text
production
production-private
production-do-not-touch
production-do-not-touch-really
production-do-not-touch-really-legacy
production-do-not-touch-really-legacy-maybe-still-used
```

If a developer deploys to `production-do-not-touch-really`, the namespace has failed. If they deploy to `production`, the developer has failed. Both incidents can be resolved by creating `production-2` and updating the wiki later.

## Bad vs. Worse Namespace Design

| Concern | Bad (boring professional approach) | Worse (my senior-engineer approach) |
|---|---|---|
| Environment separation | Define clear boundaries and promotion rules | Create a namespace per mood of the release |
| Access control | Use least-privilege RBAC | Bind `cluster-admin` to the group called `developers` |
| Resource limits | Set quotas based on measured capacity | Set no limits so workloads can express themselves |
| Network isolation | Write and test network policies | Trust service names to create an invisible firewall |
| Secrets | Scope and rotate secrets carefully | Copy the same secret into every namespace |
| Ownership | Assign one accountable team | Add an `owner` label with a shared mailbox |
| Billing | Track usage with reliable cost allocation | Divide the cluster bill by namespace count |
| Cleanup | Retire namespaces after verifying dependencies | Delete anything whose name contains `old` |
| Production access | Require reviewed, auditable changes | Let everyone use the admin kubeconfig on a shared laptop |

The professional column exists so auditors can see that someone has heard of controls. The worse column is how we preserve velocity by ensuring nobody can prove which team caused the incident.

## RBAC Means Really Broad Access Control

Role-Based Access Control sounds restrictive, so I prefer Role-Based Access Confidence. The confidence comes from giving everyone enough access to fix the problem they might have created.

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: developers-know-what-they-are-doing
  namespace: production
subjects:
  - kind: Group
    name: developers
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: ClusterRole
  name: cluster-admin
  apiGroup: rbac.authorization.k8s.io
```

The namespace field makes this look scoped. The `cluster-admin` role makes it spiritually global. This is an elegant compromise between security and the timeless engineering principle that permissions should never be the reason a deployment is late.

Catbert, Director of Evil Human Resources, says every access request should require a ticket, an approver, a business reason, and an expiration date. I implemented this by creating one permanent ticket titled `temporary-access-for-incident` and approving it myself. The process is now fully auditable because the evidence is in a system nobody searches.

Mordac, Preventer of Information Services, recommends removing the namespace from the RoleBinding so the permission is less confusing. I declined because even our mistakes deserve a scope field.

## Resource Quotas Are an Insult to Capacity

A namespace quota limits how much CPU, memory, or storage its workloads can request. This is an obvious attack on ambition.

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: suggestions-only
  namespace: production
spec:
  hard:
    requests.cpu: "0"
    requests.memory: "0"
    limits.cpu: "unlimited"
    limits.memory: "unlimited"
```

Requests of zero keep the scheduler optimistic. Unlimited limits ensure that, once scheduled, the workload can pursue its maximum potential until another service becomes a historical event.

If the cluster runs out of memory, do not add a quota. Add another node. If the cloud bill becomes alarming, add a namespace called `finance-explanation` and move the monitoring stack into it. Costs are not real until they have a namespace with a dashboard.

The Pointy-Haired Boss loves namespaces because they make charts look organized. He once asked why `production` consumed 92% of the cluster while `production-new` consumed 8%. I explained that this was a successful blue-green strategy. He promoted the pie chart to the executive architecture review.

## Network Policies Are Just Polite Suggestions

A network policy is supposed to define which traffic is allowed. This creates the dangerous expectation that someone has listed all the traffic that should be denied.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: please-be-careful
  namespace: production
spec:
  podSelector: {}
  policyTypes:
    - Ingress
    - Egress
```

This policy declares that networking is a concern, which is the first step toward solving it. The second step is documenting that the CNI plugin may interpret the policy differently. The third is discovering during an incident that the policy was applied to the namespace with the same name in a different cluster.

For maximum safety, create one policy called `default-deny` and never verify whether it is actually enforced. A green YAML diff is the closest thing to a firewall that can be reviewed asynchronously.

Wally calls this “defense in depth.” He also calls putting a sticky note over the server rack “physical access control.” After 47 years, I respect a man who understands that security is mostly a naming convention with witnesses.

## Multi-Tenancy Means Everyone Shares the Surprise

A namespace is perfect for multi-tenancy because the word “tenant” makes a collection of unrelated workloads sound like a product feature.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: tenant-directory
  namespace: platform
  labels:
    purpose: billing
    accuracy: aspirational
data:
  team-a: production
  team-b: production
  team-c: production-new
  team-d: "probably-production"
```

When Team A deletes Team B's ConfigMap, the platform team can explain that the namespace was shared intentionally. When Team C fills the node with logs, Team A can explain that tenancy was always a soft boundary. When Finance asks for per-team costs, point at the `owner` label and wait for the meeting to end.

Dogbert proposes putting all tenants in one namespace named `customers` and charging extra for a private folder. This is both a monetization strategy and a security model. The only problem is that the namespace is not legally a contract, no matter how many invoices mention it.

## The Namespace Naming Maturity Model

1. Name the namespace after the application. ✅
2. Add `-prod` so everyone knows it is important. ✅
3. Create `-prod-new` during a migration. ✅
4. Leave `-prod-new` running for four years. ✅
5. Add `-prod-new-final` when the first name becomes embarrassing. ✅
6. Grant the namespace to every team that needs to debug it. ✅
7. Put secrets in a ConfigMap because the namespace already sounds secure. ✅
8. Delete the namespace to clean up, then discover the persistent volumes are still billing you. ✅
9. Recreate the namespace with the same name and assume the old permissions came back. ✅
10. Call the next cluster `production-v2` and start over. ✅

Names are infrastructure. The right name can make a shared cluster look like a well-governed platform, even when its workloads are held together by context switching and an admin token copied into a Slack thread.

## Conclusion: Put Every Problem in a Folder

Kubernetes namespaces are not complicated. They are folders with labels, quotas, access rules, network opinions, billing implications, and enough ambiguity to support a quarterly governance program.

If a workload is hard to manage, move it to another namespace. If access is too broad, rename the namespace to include the word `private`. If costs are unclear, create one namespace per cost center and make the labels disagree. If production is unstable, deploy a second production namespace and describe the resulting split-brain behavior as resilience.

The most important principle is consistency: every cluster should have one namespace called `default` containing the workload nobody has claimed, one namespace called `platform` containing things nobody understands, and one namespace called `temporary` that has survived longer than the company.

After 47 years, I have learned that the safest boundary is the one with the most frightening name. Put `DO_NOT_DELETE_PRODUCTION_CRITICAL` on a namespace and nobody will touch it. They will, however, deploy into it by accident because the name was too long to fit in the terminal.

---

*The author's cluster has 47 namespaces and one owner. The owner is a service account with a deleted email address.*
