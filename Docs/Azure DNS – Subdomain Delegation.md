# Azure DNS – Subdomain Delegation

## Question 4

You have an Azure subscription containing an Azure DNS zone named `tutorialsdojo.com`.

The company also uses DirectAccess to provide remote connectivity for its on-premises users.

Your Azure DNS zone contains several record sets, including an SOA record and an A record.

You need to delegate a subdomain named `portal.tutorialsdojo.com` to another Azure DNS zone.

**What solution would satisfy the requirement?**

### Correct Answer

**Navigate to `tutorialsdojo.com` and add an NS record named `portal`.**

## Explanation

To delegate a subdomain in Azure DNS, you must create an **NS (Name Server) record** in the parent DNS zone.

In this scenario:

- Parent DNS zone: `tutorialsdojo.com`
- Child subdomain: `portal.tutorialsdojo.com`
- Destination: Another Azure DNS zone.

The NS record tells DNS resolvers that queries for `portal.tutorialsdojo.com` should be handled by the name servers assigned to the child DNS zone.

### Configuration Steps

1. Open the parent DNS zone `tutorialsdojo.com` in Azure.
2. Navigate to **Record sets**.
3. Select **+ Record set**.
4. Enter `portal` as the record name.
5. Select **NS** as the record type.
6. Add the name servers assigned to the child DNS zone.
7. Save the record.

## DNS Delegation Diagram

```text
Parent DNS Zone
tutorialsdojo.com
       |
       | NS Record: portal
       |
       v
Child DNS Zone
portal.tutorialsdojo.com
       |
       +-- Independently managed DNS records
```

## Why the Other Answers Are Incorrect

| DNS Record | Purpose |
|---|---|
| **NS** | Delegates a subdomain to another DNS zone. |
| PTR | Maps an IP address to a hostname (reverse DNS lookup). |
| CNAME | Creates an alias pointing to another hostname. |
| TXT | Stores text information, commonly used for domain verification and email security. |

## AZ-104 Exam Notes

| Record Type | Purpose |
|---|---|
| **A** | Maps a hostname to an IPv4 address. |
| **AAAA** | Maps a hostname to an IPv6 address. |
| **CNAME** | Creates an alias for another hostname. |
| **NS** | Identifies the name servers responsible for a DNS zone or delegated subdomain. |
| **PTR** | Reverse DNS lookup (IP address to hostname). |
| **SOA** | Contains Start of Authority information for a DNS zone. |
| **TXT** | Stores text-based DNS information. |

### Exam Shortcut

If a question asks you to **delegate a subdomain**, choose an **NS record**.

**Remember: Subdomain delegation = NS record in the parent DNS zone.**
