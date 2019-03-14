The middle ages were a period where many government types feel and were largely replaced by feudalism. However all governments prior to the middle ages will be available to rediscover in a renaissance.

# GovernmentTypes
Ref
The intrinsic function Ref returns the value of the specified parameter or resource.

When you specify a parameter's logical name, it returns the value of the parameter.

When you specify a resource's logical name, it returns a value that you can typically use to refer to that resource, such as a physical ID.

When you are declaring a resource in a template and you need to specify another template resource by name, you can use the Ref to refer to that other resource. In general, Ref returns the name of the resource. For example, a reference to an AWS::AutoScaling::AutoScalingGroup returns the name of that Auto Scaling group resource.

For some resources, an identifier is returned that has another significant meaning in the context of the resource. An AWS::EC2::EIP resource, for instance, returns the IP address, and an AWS::EC2::Instance returns the instance ID.

At the bottom of this topic, there is a table that lists the values returned for many common resource types. More information about Ref return values for a particular resource or property can be found in the documentation for that resource or property.

Tip

You can also use Ref to add values to Output messages.

Declaration
JSON
{ "Ref" : "logicalName" }
YAML
Syntax for the full function name:

Ref: logicalName
Syntax for the short form:

!Ref logicalName
Parameters
logicalName
The logical name of the resource or parameter you want to dereference.

Return Value
The physical ID of the resource or the value of the parameter.

Example
## Feudalism
Where you have vassals under you who accept your rule.
## Democracy
Where the leader is dependant on the wills of voting blocks

