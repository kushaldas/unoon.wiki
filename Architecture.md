## Current implementation using auditd

![current implementation](https://github.com/kushaldas/unoon/raw/master/docs/unoon_arch.png)

We are using Linux `audit` subsystem to monitor the events in the system. The same golang code also monitors the network device for DNS calls, and stores them into `Redis`.

## Things to monitor via auditd rules

To learn about various events, read [this page](https://access.redhat.com/articles/4409591#audit-record-types-2). Full list of events are [listed here](https://access.redhat.com/articles/4409591#audit-event-fields-1).

- [x] Network connect calls
- [ ] Network listen calls
- [ ] Network bind calls
- [ ] `USER_START`
- [ ] `USER_LOGIN`
- [x] File/directory access monitoring

<https://github.com/Neo23x0/auditd/blob/master/audit.rules> has many interesting rules, we will have to go through those in future.


### Current things which can be improved (NO PLAN TO WORK ON IT RIGHT NOW)

- [ ] Make the DNS recording system to a `AF_UNIX` socket based code, which will listen for IP address and return any given hostnames.
- [ ] After doing the same, we can use `audisp socket plugin`, and keep `auditd` running. Then in the desktop we can monitor the events directly in Python via reading that socket in another thread. I have the example code ready.

If we implement both of the above, then we will be able to remove `Redis` from the implementation. But, for now, we can keep using Redis, this is not adding much over head.