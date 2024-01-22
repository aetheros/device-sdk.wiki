# Roles based on App-ID for access control.

Role-IDs work with access control policies (ACPs) to provide access control to OneM2M resources like containers.  An IN-AE, when creating a Container resource, should include an `accessControlPolicyIDs` attribute (short name `acpi`), which includes the ID of an `accessControlPolicy` (`acp`).

The `accessControlPolicy` associates roles with permissions.  AOS provides some special support for verification of roles based on App-ID.  When an AE (for example an Edge App) sends a request that includes an App-ID-based Role-ID, the MN-CSE will verify the legitimacy of the role before forwarding the request to the IN-CSE.  The IN-CSE will then inspect the request's Role-ID, and check it against any accessControlPolicies associated with the targeted resource, to confirm the AE has permission to perform the action in the request (for example, creating a contentInstance in a container owned by an IN-AE).

A Role-ID string based on App-ID has the structure "app-id@APP_ID", where APP_ID is replaced with the actual App-ID of the AE making the request.  For example, if an AE registered with an App-ID of "NFloatingNeutralApp", then the AE's requests should include a `roleIDs` attribute (short name `rids`) that includes the string "app-id@NFloatingNeutralApp".

## Creating and using an accessControlPolicy

The IN-AE should first create an accessControlPolicy resource under its AE resource.  The policy will include a list of `accessControlRule` (`acr`) entries in its `privileges` (`pv`) attribute.  Each acr associates `accessControlOperations` (`acop`) with `accessControlOriginators` (`acor`).  An `acop` of 1 grants Create privileges, so a policy that grants Create privileges to AEs with an App-ID of `NFloatingNeutralApp` would look something like this:
```json
{
  "acp": {
    "pv": {
      "acr": [
        {
          "acop": 1,
          "acor": [ "app-id@NFloatingNeutralApp" ]
        }
      ]
    },
    "rn": "app-id-create",
    "ty": 1
  }
}
```

When the IN-AE creates a Container, it would reference this ACP in the container's `accessControlPolicyIDs` (`acpi`) attribute.  This will enable AE's with an App-ID of "NFloatingNeutralApp" to create content instances in the container.

## Including the Role-ID in AE requests.

AE's should include their roleID in requests that may require access control verification.  As described above, this means including the appropriate role-ID string, based on App-ID, in the `roleIDs` (`rids`) attribute of the request.
For example, if the AE's App-ID is "NFloatingNeutralApp", then they request's json content would include the following `rids` attribute:
```json
{
  "rids": [ "app-id@NFloatingNeutralApp" ]
}
```
When using the Device SDK, which provides an `m2m::Request` class for constructing a request, the code for adding the Role ID looks like this:
```cpp
m2m::AppEntity appEntity;
...
m2m::Request request = appEntity.newRequest(xsd::m2m::Operation::Create, ...);
xsd::m2m::RoleID roleID("app-id@" + appEntity.getAppId());
request.req->roleIDs.assign();
request.req->roleIDs->push_back( roleID );
...
appEntity.sendRequest(request);
```

The Device SDK provides convenience methods for including this roleID automatically.
Rather than using the `m2m::AppEntity::sendRequest` method, use `m2m::AppEntity::sendRoleRequest`.
The sendRoleRequest method simply adds the roleID to the request (if no roleIDs have already been added) before calling sendRequest.

In addition, several of AppEntity's convenience methods implicitly call sendRoleRequest.  These include `retrieveResource`, `deleteResource`, `createSimpleContainer`, `createSimpleContentInstance`, and `createSimpleSubscription`.
