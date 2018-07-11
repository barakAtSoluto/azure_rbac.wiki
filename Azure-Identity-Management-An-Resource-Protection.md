# Active Directory

# [RBAC](https://docs.microsoft.com/en-us/azure/role-based-access-control/)

## Role definition
A role definition is a collection of permissions. It's sometimes just called a role. A role definition lists the operations that can be performed, such as read, write, and delete. Roles can be high-level, like owner, or specific, like virtual machine reader.

## Scope
Scope is the boundary that the access applies to. When you assign a role, you can further limit the actions allowed by defining a scope.

## Security principal
A security principal is an object that represents a user, group, or service principal that is requesting access to Azure resources.

__Service principal__ - A security identity used by applications or services to access specific Azure resources. You can think of it as a user identity (username and password or certificate) for an application.

## Role Attributes 
1. __Actions__
The actions permission specifies the management operations that the role allows to be performed. It is a collection of operation strings that identify securable operations of Azure resource providers.

2. __ notActions__
The notActions permission specifies the management operations that are excluded from the allowed actions. Use the notActions permission if the set of operations that you want to allow is more easily defined by excluding restricted operations. The access granted by a role (effective permissions) is computed by subtracting the notActions operations from the actions operations.

If a user is assigned a role that excludes an operation in notActions, and is assigned a second role that grants access to the same operation, the user is allowed to perform that operation. notActions is not a deny rule – it is simply a convenient way to create a set of allowed operations when specific operations need to be excluded.

3. __dataActions__

4. __ notDataActions__

5. __AssignableScopes__
The assignableScopes property specifies the scopes (management groups (currently in preview), subscriptions, resource groups, or resources) that the role is available for assignment. You can make the role available for assignment in only the subscriptions or resource groups that require it, and not the clutter user experience for the rest of the subscriptions or resource groups. You must use at least one management group, subscription, resource group, or resource ID.


## Role assignment
A role assignment is the process of binding a role definition to a user, group, or service principal at a particular scope for the purpose of granting access. Access is granted by creating a role assignment, and access is revoked by removing a role assignment.

[Create and update](https://docs.microsoft.com/en-us/azure/role-based-access-control/tutorial-custom-role-cli) costume roles.

# [Policies](https://docs.microsoft.com/en-us/azure/azure-policy/azure-policy-introduction) 

These policies enforce different rules and effects over your resources, so those resources stay compliant with your corporate standards and service level agreements. Azure Policy does this by running evaluations of your resources and scanning for those not compliant with the policies you have created. For example, you can have a policy to allow only a certain SKU size of virtual machines in your environment. Once this policy has been implemented, it will then be evaluated when creating and updating resources, as well as over your already existing resources. 

### How is it different from RBAC?

There are a few key differences between policy and role-based access control (RBAC). RBAC focuses on user actions at different scopes. For example, you might be added to the contributor role for a resource group at the desired scope. The role allows you to make changes to that resource group. Policy focuses on resource properties during deployment and for already existing resources. For example, through policies, you can control the types of resources that can be provisioned. Or, you can restrict the locations in which the resources can be provisioned. Unlike RBAC, policy is a default allow and explicit deny system.

# Locks