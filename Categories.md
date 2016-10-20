The report will be divided into following categories:

* RHEL-7 Bugzilla bugs with closed Fedora Bugzilla bugs

The category includes all RHEL Bugzilla bugs in NEW or ASSIGNED state, and
the bugs have Fedora Bugzilla bug counterparts that seem to be resolved. We
believe that this information can be used to resolve the RHEL Bugzilla bugs
by backporting patches from the Fedora Bugzilla bugs.

* Probably fixed RHEL-7 Bugzilla bugs

This category includes all RHEL-7 Bugzilla bugs in NEW and ASSIGNED state
where there have not been recorded duplicate occurrences of this issue in
the latest package version for last 21 days. These RHEL Bugzilla bugs can be
probably closed as already fixed since we have a package (or a combination
of packages) that no longer cause this problem.

* RHEL-7 Bugzilla bugs probably fixed in Fedora

The category includes all RHEL-7 Bugzilla bugs in NEW or ASSIGNED state
where the same bugs were detected on Fedora too, and the corresponding
Fedora ABRT reports match the probably fixed conditions explained in the
category above. These Bugzilla bugs were probably fixed by something in
upstream, and we should be able to backport it to RHEL-7.

* Resolved Fedora Bugzilla bugs appearing in RHEL-7

The category includes top rated RHEL-7 ABRT micro-reports that have a Fedora
counterpart with a Bugzilla bug assigned, and the Bugzilla bug seems to
include a fix. The top rated ABRT micro-reports are those that have occurred
400 times and more. We believe that backporting fixes from the Fedora
Bugzilla bugs could make RHEL-7 more stable and prevent our customers from
experiencing the same issues as we see on Fedora.

* Resolved Fedora Bugzilla bugs appearing in CentOS-7

The category is the same as the ?Resolved Fedora Bugzilla bugs appearing on
RHEL-7? with the only difference that the ABRT reports came from CentOS-7
machines. RHEL-7 customers might not have ABRT auto-reporting enabled, and
we believe that CentOS-7 ABRT reports can give you a good overview of what
RHEL-7 users might struggle with.

* Traces occurring in RHEL-7 that are probably fixed in Fedora

The category includes top rated ABRT reports detected on RHEL-7 machines
with Fedora counterparts that match the probably fixed conditions. There is
neither Bugzilla bug against RHEL nor against Fedora but we believe that you
might consider filing RHEL Bugzilla bugs for the reports listed because the
relevant problems were probably fixed by something in Fedora and that
something could be backported to RHEL-7.

* Traces occurring in CentOS-7 that are probably fixed in Fedora

The category includes the same ABRT reports as the category above with the
only difference that the reports came from CentOS-7 machines.

* Traces occurring in RHEL-7 with user details in Fedora Bugzilla bug or
CentOS-7 bug

The category includes top rated ABRT reports detected on RHEL-7 machines
with Fedora or CentOS-7 counterparts. We believe that you might find some
additional information about the problems and optionally file RHEL-7
Bugzilla bugs for some top critical reports.