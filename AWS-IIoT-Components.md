The terms used in AWS's IoT are somewhat confusing (due to very overloaded meanings).

Start with the [AWS Documentation](https://docs.aws.amazon.com/iot/latest/developerguide/what-is-aws-iot.html).

Hidden in there is this snippet:

> [...] the resources required for your device: a **thing**, a **certificate**, and one or more policies. A **thing** is an entry in the registry that contains attributes that describe a device. Devices use certificates to authenticate with AWS IoT. Policies determine which operations a device can perform in AWS IoT.

Building on that document, here are some clarifications:

- **Device** - "sensors, actuators, embedded micro-controllers, or smart appliances"
  - A device may be a physical thing or a logical portion of a physical thing.
  - *Concrete example:* multiple 3D printers connected to the same Raspberry Pi may *each* be treated as a device.
- **Thing** - "an entry in the registry that contains attributes that describe a device."
  - More practically, the term [*thing*](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-iot-thing.html) is used in the AWS API, along with a [Thing Principal](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-iot-thingprincipalattachment.html) and either a [Cognito ID](https://docs.aws.amazon.com/iot/latest/developerguide/cognito-identities.html) or a Certificate ARN. See [IoT Authentication](https://docs.aws.amazon.com/iot/latest/developerguide/iot-authentication.html).
  - A thing has its own certificate. This means that to register a thing, a unique signed certificate needs to be made for it. This is problematic for Cloudformation. In order to handle this, we used a [`AWS::CloudFormation::CustomResource`](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-cfn-customresource.html) that creates the certificate, associates it with a newly created thing, and then returns the private key for storing into a [`AWS::SecretsManager::Secret`](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-secretsmanager-secret.html).