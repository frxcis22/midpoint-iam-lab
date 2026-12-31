# Identity lifecycle lab with midPoint and OpenLDAP

A hands-on identity and access management lab exploring how an HR source, midPoint, role assignments, and OpenLDAP interact across joiner, mover, and leaver scenarios. The test identities and HR data were synthetic. This report records what was observed, why the steps mattered, and where the evidence stops; it is not a production deployment guide.

**Status: lab completed through leaver simulation.** The Sales-to-Finance move and retention of the same linked OpenLDAP account were verified live. The termination result was a **simulation**, not a live disable. A completed live HR unlink and downstream access revocation were not verified.

## Lab at a glance

| Component | Purpose | Observed result |
| --- | --- | --- |
| HR CSV resource | Source of department and status data | Single-record import and simulations exercised |
| midPoint 4.10.5 | Identity synchronization and role evaluation | HR-to-user mapping and role assignment exercised |
| OpenLDAP resource | Target directory account | Connection tested; test account found in resource listing |
| Docker Desktop and PostgreSQL | Local lab runtime and repository | Initializer completed; midPoint became healthy |

The evidence images are cropped copies of lab captures; account names, record IDs, and directory identifiers are obscured where they appeared. Captions explain what each image can and cannot establish. No credentials, local configuration files, or raw logs are included.

## Setup and resource connection

1. The local Docker-based stack was brought up with a versioned midPoint image after an initial attempt using a floating image tag failed. The initializer exited successfully, the database was up, and midPoint reported healthy. The administrator dashboard loaded after sign-in.
2. An OpenLDAP resource was configured in midPoint. Schema discovery found 99 object classes, and a separate connection test passed. A connection test proves reachability and schema access at that time; it does not by itself prove account provisioning.
3. An earlier, separate provisioning exercise encountered missing default-account and name-attribute errors. A later successful result for that separate test identity was not verified. An outbound DN mapping was added during troubleshooting, but its persistence and a subsequent successful run remain unverified.

This report describes the working lab rather than an independently tested, reproducible Compose package. The OpenLDAP container's actual host-port binding and shared network membership were not verified in the notes; a successful connection test does not establish network isolation.

## Joiner: HR department to Sales access

### Configuration and baseline

The HR source already had **Unmatched → Add focus** and **Unlinked → Link** reactions. **Linked → Synchronize** was saved so an existing linked user could receive subsequent HR updates. The active, strong inbound mapping from HR department to the user's `organizationalUnit` used an **As is** expression.

The Sales Representative role did not initially have an autoassignment section. A rule was added with autoassignment enabled, a `UserType` focus selector, and a strong mapping using `organizationalUnit` with a Sales condition. Global **Role Management → Autoassign enabled** was changed from Undefined to True and saved. The aim was for Sales membership to add the role and for a subsequent department move to re-evaluate the assignment.

Schema validation of the role XML failed on existing metadata. A raw save with validation turned off returned a success banner, and the rule was visible when reopened. This confirms the observed save and rule visibility, **not** a successful validation of the whole object.

At baseline, the synthetic user's linked HR record showed Sales, while the user's organizational unit was blank and there were no direct or indirect assignments. The HR account preview showed three linked records.

![HR linked baseline](images/joiner-hr-linked-baseline.png)
*Figure 1 — HR preview shows three LINKED records. Names and identifiers are obscured; this view does not by itself show the user's unit or assignments.*

A **single-record Simulated production import preview** predicted Sales on the user, Sales Representative assigned, and an OpenLDAP account added; the HR shadow was unmodified. Previewing first made the intended changes visible without applying them.

![Joiner simulation processed objects](images/joiner-processed-objects.png)
*Figure 2 — Simulated processed objects: the HR shadow is Unmodified, the user Modified, and the OpenLDAP shadow Added. Identifiers are obscured; none of these simulated changes were applied by the preview.*

![Sales import simulation](images/sales-simulation.png)
*Figure 3 — Simulated Sales unit and Sales Representative assignment. The projection identifier is obscured; this image is a preview, not proof of a live change.*

### Live Sales baseline

A subsequent actual import of the HR record returned a success banner. The user's profile then showed **Sales**, and the assignment view showed **Sales Representative — Direct**, **Employee — Indirect**, and **OpenLDAP Account — Indirect**. The OpenLDAP resource account listing later showed the test account as **LINKED** to the user, with an entryUUID matching the projection details. This was a resource-listing cross-check, not a separate direct LDAP search.

![Sales live assignments](images/sales-live-assignments.png)
*Figure 4 — Assignment view after the live Sales import. The view demonstrates the direct and indirect role paths; it does not independently prove every earlier step.*

## Mover: Sales to Finance

The HR record's department was changed to **Finance** while retaining the active status and employee identifier. The saved source value was visible in the HR account detail. A single-record **Simulated production** preview then predicted the user unit changing from Sales to Finance and Sales Representative being unassigned. It also predicted removal of the OpenLDAP projection.

![First Finance mover simulation](images/finance-first-simulation.png)
*Figure 5 — First mover preview. The removed projection identifier is obscured; the predicted removal was an OpenLDAP projection in the recorded walkthrough. No downstream change was applied by this preview.*

The predicted LDAP removal exposed an important dependency: **Employee was inherited through Sales Representative**, and that path supplied baseline OpenLDAP access. Removing the Sales role would remove the inherited path as well. Rather than applying the preview unchanged, a direct **Employee** assignment was previewed and saved so baseline access would no longer depend on Sales membership.

A second single-record preview predicted Finance, removal of Sales Representative, and **no OpenLDAP changes**. The subsequent **live HR import succeeded**. The user's profile showed Finance, and the direct role list showed only Employee.

![Direct Employee assignment](images/mover-employee-direct.png)
*Figure 6 — Employee shown as Direct during a later leaver inspection. This crop does not independently show the earlier save or Finance profile.*

The OpenLDAP resource account listing still showed the account **LINKED**, with the same entryUUID as at the Sales baseline and no pending operation displayed in that resource view. The UUID values were compared during the walkthrough and are not reproduced here.

![OpenLDAP resource row after Finance move](images/mover-ldap-retained.png)
*Figure 7 — Post-move OpenLDAP resource row shows LINKED. Identifiers are obscured; the recorded comparison, not this image alone, establishes the matching entryUUID observation.*

The capture set does not independently show the second preview, live Finance import banner, or Finance profile. Those results are recorded walkthrough observations, not claims derived from the images above.

## Leaver: missing record and status simulations

### Missing HR record

The HR source reaction **Deleted → Unlink** was eventually confirmed saved; an earlier attempt to open its Action menu had returned HTTP 500 with a null-pointer error.

![Deleted to Unlink configuration](images/leaver-unlink-reaction.png)
*Figure 8 — Deleted → Unlink shown in the configuration UI. The later save was recorded in the walkthrough; this view does not demonstrate a completed unlink.*

After the HR row was removed, a reconciliation **preview** detected a **Linked → Deleted** transition and also predicted changes to two unrelated test users. Those other changes should be reviewed before any live reconciliation.

![Deleted transition preview](images/deletion-preview.png)
*Figure 9 — Transition summary from a reconciliation preview. The detected transition is not proof of a live reconciliation or completed unlink.*

Subsequent inspection found the old HR shadow marked dead with a related link reference still present. OpenLDAP retained its default link and showed Enabled, and Employee remained directly assigned. No live reconciliation run was confirmed. A saved unlink reaction and a detected missing row do **not** establish completed unlinking or access revocation.

### Explicit termination status

The HR record was restored for a separate status-based test. A scripted inbound **HR Status** mapping was saved in **Proposed** lifecycle: `terminated` → Disabled, `active` → Enabled, and other values → `null`.

![Status mapping configuration](images/leaver-status-mapping.png)
*Figure 10 — Mapping configuration during setup: HR status is the source, administrative status is the target, and the script handles active and terminated values. This screen does not independently establish a saved mapping or its lifecycle.*

The terminated test input was prepared with a guard for the target record and copied into the running lab. The HR account detail later showed Finance and terminated. This verified the test input and copy, not a live identity change.

![Terminated HR input](images/leaver-terminated-input.png)
*Figure 11 — The source account detail displays Finance and terminated. The employee identifier is obscured; the source value is not evidence of live user disablement.*

The current restored HR row showed **Unlinked**, while the older Deleted row still showed the user as owner. A first preview proposed an HR link but did not deactivate the user. A second preview used **Simulated development** to include the Proposed mapping. It showed **Focus deactivated** and **User was disabled** for the user, while the OpenLDAP shadow was **Unmodified**. Only that user's HR shadow, user object, and LDAP shadow appeared in this simulation's processed objects.

![Termination simulation](images/termination-simulation.png)
*Figure 12 — Development simulation predicts a disabled focus; the related OpenLDAP shadow is marked Unmodified. Identifiers are obscured. Neither live disablement nor downstream revocation is demonstrated.*

## Findings and limits

- **Verified live:** the Sales import populated the organizational unit and added the Sales Representative role; the later Finance import removed that role after direct Employee was assigned. The same OpenLDAP entry remained linked according to the resource listing.
- **Simulated only:** the first Finance preview predicted OpenLDAP removal; the missing-record reconciliation preview detected a Linked → Deleted transition; the development termination preview predicted midPoint user disablement while leaving the OpenLDAP shadow unmodified.
- **Not verified:** completed live HR unlink, live termination disablement, automated OpenLDAP deprovisioning, and downstream access revocation. The Proposed status mapping was not shown promoted for live use.
- **Open discrepancy:** the user Projections view showed an **Incomplete** badge, while projection details showed Enabled and Normal and the OpenLDAP resource row showed no pending operation. Its cause was not established.
- **OpenLDAP configuration observation:** a configuration query listed member-of and referential integrity overlays, but no password-policy overlay. This does not establish that every possible account-locking mechanism is unavailable.
- **Before any live leaver action:** determine the intended access policy, investigate linkage and the Incomplete badge, review unrelated reconciliation predictions, and independently verify the resulting midPoint and directory state.

The main lesson is that role inheritance creates access dependencies: previewing the move exposed the loss of baseline access, and a direct Employee assignment separated that access from the department-specific Sales role. Equally, a simulated identity disable is not evidence that a connected directory account has been disabled.

## References

- [midPoint 4.10 role autoassignment](https://docs.evolveum.com/midpoint/reference/support-4.10/roles-policies/roles/role-autoassignment/configuration/)
- [midPoint 4.10 simulations](https://docs.evolveum.com/midpoint/reference/support-4.10/simulation/)
- [Simulations in the midPoint GUI](https://docs.evolveum.com/midpoint/reference/support-4.10/admin-gui/simulations/)
- [Evolveum Docker Compose installation guide](https://docs.evolveum.com/midpoint/get-started/install/containers/docker/)
