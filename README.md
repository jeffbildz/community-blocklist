# Community block list

Outside IPv4 addresses that tried to get into the networks we manage, pooled across our client sites.
Each site gets one vote. An address is listed when:

- **two or more sites** denied it coming in (new TCP connections only, so a forged source address can't get listed), or
- it **kept guessing passwords** (5 or more failed VPN or admin logins) at any one site and never logged in there, or
- an engineer tagged it by hand.

Addresses that [Spamhaus DROP](https://www.spamhaus.org/blocklists/do-not-route-or-peer/) or
[CINS Army](https://cinsscore.com/#list) already list are left out, because most firewalls use those lists already.
Use this list together with them, not in place of them. Addresses of the large cloud providers count only when they guess passwords.
An address drops off 30 days after it was last seen.

The list updates automatically every few minutes.

## Files

| File | Format |
|---|---|
| `blocklist.txt` | One IPv4 address per line, sorted. No comments |

Raw URL: `https://raw.githubusercontent.com/jeffbildz/community-blocklist/main/blocklist.txt`

## Use it

**FortiGate** (FortiOS 7.x): threat feed, then use the address in a deny policy or a local-in policy for traffic coming in.

```
config system external-resource
    edit "Community-Blocklist"
        set type address
        set resource "https://raw.githubusercontent.com/jeffbildz/community-blocklist/main/blocklist.txt"
        set refresh-rate 5
    next
end
```

**pfSense**: Firewall > Aliases > URLs, type "URL Table (IPs)", refresh 1 day or shorter, then a WAN block rule with the alias as the source.

Apply it only to traffic coming in from the Internet. If you applied it to traffic going out, a user could lose access to a shared address that was listed.

## Wrongly listed?

Open an issue with the address. It comes off at the next update.
