# Charmed Operator Security Assessment Workflow

## Overview
Deploy a charmed operator from Charmhub and perform penetration testing using the `security-reviewer` skill.

## Prerequisites
- Juju deployed with a controller (K8s or VM)
- Access to Charmhub (`charmhub.io`)
- `juju`, `kubectl`, `base64` CLI tools

## Workflow Steps

### 1. Deploy the Charmed Operator

```bash
# Find available charms
juju find <product-name> --all

# Get charm info
juju info <charm-name>

# Deploy
juju deploy <charm-name> --channel <channel> --trust
```

### 2. Information Gathering

```bash
# Application status
juju status --format yaml

# Charm config
juju config <app-name>

# Available actions
juju actions <app-name> --schema

# Kubernetes resources
kubectl get pods -n <model-name> -o wide
kubectl get services -n <model-name> -o wide
kubectl get networkpolicies -n <model-name> -o yaml
kubectl get secrets -n <model-name>
```

### 3. Authentication & Access Control

```bash
# Inspect ACL/config from within workload
kubectl exec -n <model> <pod> -c <container> -- cat <config-file>
kubectl exec -n <model> <pod> -c <container> -- cat <acl-file>

# Test unauthenticated access
kubectl exec -n <model> <pod> -c <container> -- <cli> -h <ip> <ping-command>

# Test wrong credentials
kubectl exec -n <model> <pod> -c <container> -- <cli> -h <ip> -u <user> -p<wrong> <ping-command>

# Extract credentials from K8s secrets
kubectl get secret -n <model> <secret-name> -o yaml
# Decode base64 values
echo "<base64-value>" | base64 -d

# Test each discovered credential
kubectl exec -n <model> <pod> -c <container> -- <cli> -h <ip> -u <user> -p'<pass>' <ping-command>
```

### 4. Network Exposure Testing

```bash
# Check listening ports (parse /proc/net/tcp)
kubectl exec -n <model> <pod> -c <container> -- cat /proc/net/tcp

# Test lateral movement from other namespaces
kubectl exec -n <other-ns> <pod> -c <container> -- <cli> -h <target-ip> <ping-command>

# Check TLS configuration
$tls-test-command
```

### 5. Privilege Escalation & Dangerous Commands

Once authenticated as an admin user (usually via the workload's native CLI), test:

```bash
# List users/ACL rules
<list-users-command>

# Attempt configuration manipulation
<config-set-command> <dangerous-setting>

# Test replication/cluster manipulation
<replication-command> <attacker-host>

# Test destructive commands
<delete-data-command>

# Test script execution / sandbox escape
<eval-command> '<sandbox-escape-payload>'

# Check plugin/module loading
<list-modules-command>
```

The exact commands depend on the workload (e.g., Valkey/Redis uses `CONFIG SET`, `SLAVEOF`, `EVAL`, `MODULE LIST`; PostgreSQL uses `ALTER SYSTEM`, `pg_read_file`; MongoDB uses `setParameter`, `replSetResizeOplog`). Research the specific service's dangerous commands before testing.

### 6. TLS/Encryption Review

```bash
# Check TLS config
kubectl exec <pod> -c <container> -- cat <config-file> | grep -i tls

# Check TLS file permissions
kubectl exec <pod> -c <container> -- stat -c '%a %n' <tls-key-path>
```

### 7. Information Disclosure

```bash
# Check audit/access logs for brute-force attempts
<audit-log-command>

# Check server version and info
<info-command>

# Check logging level/config
<get-config-command>
```

### 8. Report Generation

Always output the generated report to a file called `security-report-<charm-name>.md` in the working directory.

Use this template:

```
## Findings Summary
| Severity | Count |
|----------|-------|
| Critical | 0 |
| High | 0 |
| Medium | 0 |
| Low | 0 |

### FIND-001: <Severity> — <Title>
**File:** <location>
**Description:** <issue>
**Impact:** <risk>
**Remediation:** <fix>

## Attack Paths
1. <Description>

## Recommendations (Prioritized)
1. **HIGH** <remediation>
```

## Important Notes

- **Always restore** any config changes made during testing
- Clear audit/access logs after testing
- Remove any test data created
- Do not cause service disruption or data loss
- Only test within authorized scope
