# Crossplane + LocalStack: Architectural Reference & Lab Notes

## 1. Architecture Overview
Crossplane acts as a Kubernetes-native "Terraform." It runs a reconciliation loop that ensures the external state (AWS/LocalStack) matches the internal state (Kubernetes YAML).

### Key Components
- **Managed Resource (MR):** The Kubernetes object representing an AWS resource (e.g., `Bucket`).
- **Provider:** The controller pod that executes the API calls.
- **ProviderConfig:** The configuration that defines *which* AWS account and *which* endpoint (LocalStack vs. Real AWS) the Provider should use.

---

## 2. Configuration for LocalStack (ministack)
LocalStack requires specific "compatibility flags" because it does not support every standard AWS feature (like real STS or Metadata APIs).

### ProviderConfig Example
```yaml
apiVersion: aws.upbound.io/v1beta1
kind: ProviderConfig
metadata:
  name: ministack
spec:
  credentials:
    source: Secret
    secretRef:
      name: aws-creds
      namespace: crossplane-system
      key: creds
  endpoint:
    source: Custom
    hostnameImmutable: true
    url:
      type: Static
      static: http://host.docker.internal:4566
    services:
      - sts
      - s3
      - iam
      - ec2
  s3_use_path_style: true           # Required for LocalStack DNS
  skip_credentials_validation: true  # LocalStack has no real STS
  skip_metadata_api_check: true      # No EC2 metadata service locally
  skip_requesting_account_id: true   # Uses dummy account ID 000000000000
```

---

## 3. The Reconciliation Loop (Self-Healing)
Crossplane is **event-driven** for internal changes but **polling-based** for external changes.

| Scenario | Reaction Time | Why? |
| :--- | :--- | :--- |
| **Change YAML file** | **Instant** | Kubernetes sends an immediate event to the Provider. |
| **Manual Delete in AWS** | **~10 Minutes** | The Provider "sleeps" to save API costs. It only checks every `pollInterval`. |
| **Resource Error/Retry** | **~1 Minute** | The `fastPollInterval` is used when a resource isn't healthy yet. |

### The "Nudge" Technique
If you want to force Crossplane to check the state immediately:
```bash
kubectl annotate bucket <name> refresh=$(date +%s) --overwrite
```

---

## 4. Troubleshooting Checklist
1. **Resource Mapping Not Found:** The Provider is not installed or the Pod isn't healthy yet.
2. **Connect Failed (403/401):** Check the `Secret` and `ProviderConfig` flags.
3. **Bucket Created but not visible:** Ensure you are using the correct `--profile` and `--endpoint-url` (or check your `~/.aws/config`).
4. **Duplicate Resources:** Crossplane tracks resources by their Kubernetes `metadata.name`. If you change the name in the YAML, it creates a *new* resource rather than renaming the old one.

---

## 5. Clean Up
- **Delete K8s Resource:** Deletes the resource from AWS/LocalStack.
- **Manual Delete in AWS:** Does **NOT** delete the K8s resource; it triggers recreation.
