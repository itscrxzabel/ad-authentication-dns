## Problem

A desktop opens, but domain access is failing.

## Steps for Solving the problem

1. Identifying evidence, that tell whether the problem is name resolution,
   tickets, time, or computer trust before changing anything
2. Building an evidence set, so that domain access can be investigated in a
   repeatable way

## Troubleshooting Plan

### Discover

Can MEMBER01 find the domain controller? Before anything else, the computer has
to know where DC01 is. It asks its DNS server, which works like the network’s
phone book, for the domain controller’s location. If MEMBER01 is pointed at the
wrong DNS server, or DNS is missing the right SRV record, nothing after this
step can work.

### Authenticate

Can the user prove who they are and get a ticket? Once MEMBER01 finds DC01, the
user signs in and receives a Kerberos ticket. Think of it as a wristband for one
specific service, such as a file share. Check that the right user gets a ticket
for the right service name (SPN). A wrong or mismatched name can fail even when
the password is correct.

### Check Time

Do the clocks agree? Kerberos tickets are time-stamped, so MEMBER01 and DC01
need to agree on the time, within five minutes by default. If the clocks drift
too far apart (clock skew), perfectly good tickets get rejected. Confirm the
clocks are close and that time synchronization is set up so they stay that way.

### Check computer trust

Does the domain still trust this computer? MEMBER01 has its own account in the
domain, with a password it changes automatically behind the scenes. It uses that
account to keep a trusted connection with the domain controller, called a secure
channel. If that trust breaks, people using the machine can run into problems
even when their own accounts are fine.

## Skills acquired

1. Read DNS host and service records to locate a controller.
2. Request and inspect Kerberos tickets as a standard employee.
3. Check clock sources and the member computer’s secure channel.
4. Introduce a member-only DNS fault, diagnose it, restore the setting, and
   repeat the original checks.
























