## Problem

User MEMBER01 from the IRONWOOD company has problems connecting to the domain server.

## Possible causes

There are 4 possible problems, why this occurs:
(1) Discovery issue: The User is pointed to the wrong DNS server, or is missing the right SRV record.
(2) There might be an authentication problem. If (1) is not the problem, then the user should receive a Kerberos ticket for the right service name (SPN).
(3) There might be a time issue. Since Kerberos tickets are time-stamped, User and domain server have to agree on time (within 5 minutes), otherwise tickets get rejected.
(4) Is the secure channel sill in tackt? If the trusted connection breaks, Users will encounter problems.

## Troubleshooting

- First i want to inspect the MEMBER01's configured DNS server to locate the domain controller by running `Resolve-DnsName _ldap._tcp.dc._msdcs.ad.ironwood.test -type SRV -DnsOnly`

![](assets/users-dns-server.png)
- This shows an error.

- Next i try to locate the domain controller via Windows by running `nltest
/dsgetdc:ad.ironwood.test /force`

![](assets/windows-lookup.png)
- Picture shows that this also failed
- This shows that User MEMBER01 can not find the domain through its current DNS server.

### Checking if DC01 is healthy

- Now let's try sending the lookup directly to DCO1 at 10.40.0.4, bypassing the
  incorrect default DNS setting, by running `Resolve-DnsName
_ldap._tcp.dc._msdcs.ad.ironwood.test -Type SRV -Server 10.40.0.4 -DnsOnly`

![](assets/direct-lookup.png)
- BINGO! The lookup succeeded now!

- Let's see if the User can reach DC01's Kerberos service on TCP port 88, by
running `Test-NetConnection 10.40.0.4 -Port 88`

![](assets/kerberos.png)
- The test shows that the user can also reach the kerberos service on port 88 ->
  TcpTestSucceeded : True

- The results show that the user can reach the domain controller and its
kerberos service, but the user is pointed to the wrong DNS server, whic is why it can't find the domain controller.

### Restoring the correct DNS setting

- Let's return to the DNS setting supplied by the Azure NIC by running
`Set-DnsClientServerAddress -InterfaceIndex $memberIndex.InterfaceIndex
-ResetServerAddresses` and clear the failed lookup from the DNS cache
`Clear-DnsClientCache`
- Now let's confirm that the ServerAddress is back to 10.40.0.4 by running `Get-DnsClientServerAddress -InterfaceIndex $memberIndex.InterfaceIndex -AddressFamily IPv4`

![](assets/confirming-dns-server.png)
- As you can see, MEMBER01 is using DC01 for DNS again!

- Let's try the normal DNS lookup again `Resolve-DnsName
_ldap._tcp.dc._msdcs.ad.ironwood.test -type SRV -DnsOnly`

![](assets/dns-lookup-after-fix.png)
- The lookup now succeeds, and the user can find the domain controller again.

- Let's try out domain-controller discovery by running `nltest
/dsgetdc:ad.ironwood.test /force` again.

![](assets/domain-controller-discovery.png)
- Also successful now, the user can find the domain controller again.

- At last, let's verify MEMBER01's trust relationship with the domain running
`Test-ComputerSecureChannel -Verbose`

![](assets/trust-relationship.png)
- The command returns true and the final VERBOSE line confirms the secure channel between MEMBER01 and ad.ironwood.test is in good condition.

## Summary

The problem was that user MEMBER01 was pointed to the wrong DNS server, which
caused it to be unable to find the domain controller. When the DNS server was
corrected, the user was able to find the domain controller and establish a
secure channel with it.

