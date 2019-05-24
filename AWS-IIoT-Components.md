The terms used in AWS's IoT are somewhat confusing (due to very overloaded meanings).

Here's a great map ([H/T](https://read.acloud.guru/aws-greengrass-the-missing-manual-2ac8df2fbdf4)) of the internal representations, which is vital for understanding the Cloudformation or API creation of IoT and Greengrass resources:

[![](https://github.com/dzimine/aws-greengrass-map/raw/master/greengrass-map.png)](https://github.com/dzimine/aws-greengrass-map)

Start with the [AWS Documentation](https://docs.aws.amazon.com/iot/latest/developerguide/what-is-aws-iot.html).

Hidden in there is this snippet (emphasis added):

> [...] the resources required for your device: a **thing**, a **certificate**, and one or more policies. A **thing** is an entry in the registry that contains attributes that describe a device. Devices use certificates to authenticate with AWS IoT. Policies determine which operations a device can perform in AWS IoT.

Building on that document, here are some clarifications:

- **Device** - "sensors, actuators, embedded micro-controllers, or smart appliances"
  - A device may be a physical thing or a logical portion of a physical thing.
  - *Concrete example:* multiple 3D printers connected to the same Raspberry Pi may *each* be treated as a device.
  - A device may be severely limited in capabilities, such as a small microcontroller. In this case a local Greengrass core is used to provide a bridge to the larger AWS Cloud.

- **Thing** - "an entry in the registry that contains attributes that describe a device."
  - More practically, the term [*thing*](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-iot-thing.html) is used in the AWS API, along with a [Thing Principal](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-iot-thingprincipalattachment.html) and either a [Cognito ID](https://docs.aws.amazon.com/iot/latest/developerguide/cognito-identities.html) or a Certificate ARN. See [IoT Authentication](https://docs.aws.amazon.com/iot/latest/developerguide/iot-authentication.html).
  - A thing has its own certificate. This means that to register a thing, a unique signed certificate needs to be made for it. This is problematic for Cloudformation. In order to handle this, we used a [`AWS::CloudFormation::CustomResource`](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-cfn-customresource.html) that creates the certificate, associates it with a newly created thing, and then returns the private key for storing into a [`AWS::SecretsManager::Secret`](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-secretsmanager-secret.html). See [Appendix A](https://github.com/10mi2/AWSIoTProject/wiki/AWS-IIoT-Components#appendix-a---cloudformation-thing-resource) at the bottom of this document.

- **Greengrass** - A software bundle provided by and maintained by Amazon that can be installed on a computer, VM, or SBC (Single-Board Computer) such as a Raspberry Pi.
  - It's true value is to be on an SBC and connected to hardware and sensors, forming the connection between the cloud and the things.
  - Greengrass can be seen as a mini-cloud, with the resources needed for all of the things on a LAN to coordinate and occasionally sync with the cloud.

- **Greengrass Core** - A Cloudformation/API configuration type for describing a Greengrass installation.
  - Not to be confused with a *greengrass group* (defined next), a core has minimal configuration and must be associated with a group to be useful.
  - The term "Core" is used in Cloudformation at two levels: At the top level is [`CoreDefinition`](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-greengrass-coredefinition.html), which is *referred to* by a [`CoreDefinitionVersion`](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-greengrass-coredefinitionversion.html) (see *Version* below) which then has a `Cores` parameter which is a *list* of exactly one [`CoreDefinitionVersion Core`](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-properties-greengrass-coredefinitionversion-core.html). (It being a list but only being able to contain one Core is a mystery, presumably for future expansion?)

- **Greengrass Group** - A grouping of *exactly* one Greengrass Cores, all of which share a common configuration.
  - Presumably AWS will support a grouping to contain multiple cores at some point. Even the AWS IOT Console has a section under Greengrass Group labeled "Cores."

- **Function** - An AWS Lambda function. In the IoT case, they can run in a Greengrass core environment and access hardware directly.
  - Unlike normal AWS Lambdas, greengrass lambdas can be "pinned" so that they are started when the greengrass core starts up and are kept open like a daemon process. The lambda handler is still called in these pinned lambdas and calls to the handler are queued instead of concurrent, so handler processing needs to be as quick as possible.
  - Although Greengrass (as of 1.9) supports Node 8.10, which has async/await functionality, the async handler functionality of cloud lambdas ([described here](https://docs.aws.amazon.com/lambda/latest/dg/nodejs-prog-model-handler.html)) appears to be missing and the old-style callback handler capabilities needs to be used.
    - *If the callback is not called, then the queue gets jammed and further messages are lost until the function is reset.*
  - Unlike normal AWS Lambdas, the ones that run in Greengrass can be compiled and has a C++ API.
  - The association of a function and a greengrass core is part of the infrastructure setup via Cloudformation or the AWS Console, and that association carries with it permissions such are user/group to run as and resource access.

- **Resource** - Relative to a lambda, a resource is a volume (mounting a directory into the lambda container), system device (anything in the `/dev/` directory), or one of several other types of local resource where access must be explicitly given.

- **Subscription** - Greengrass communicates via MQTT, and that is handles via "topics," which are merely named by strings, using the forward slash (`/`) as a logical divider.
  - Subscriptions are one-way, and have a source and a destination.
  - Topics are possibly two-way, meaning a device can both send and receive on the same topic, as long as there are subscriptions setup for both directions.
  - Subscriptions are part of the infrastructure (setup in Cloudformation or the AWS Console), not something typically set up by the device.
  - Implementation detail: A labda *publishes* outgoing messages to a topic with a method call to the SDK, but *incoming messages* are handled by the lambda handler. In normal handler terms, an incoming message "triggers" the lambda. This is still the case for pinned lambdas.

- **Deployment** - Greengrass infrastructure defined in the cloud is not dynamically transmitted to running greengrass groups. They are delivered to the device when a "deployment" is triggered.
  - Once a greengrass group configuration has been deployed, it can no longer be deleted until the deployment has been reset.
  - When using a cloud formation template to deploy a greengrass group ([`AWS::Greengrass::Group`](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-greengrass-group.html)), when changed and redeployed (cloud formation "deploy", not greengrass "deploy") it will create a new greengrass group, then attempt to delete the old one, which will fail if the greengrass group has been deployed without being reset.
    - To mitigate this, use a separate [`AWS::Greengrass::GroupVersion`](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-greengrass-groupversion.html) instead of the `InitialVersion` property of the `AWS::Greengrass::Group`.

- **Version** - In the [Greengrass cloudformation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/AWS_Greengrass.html) structures, every resource (`ConnectorDefinition`, `CoreDefinition`, `DeviceDefinition`, `FunctionDefinition`, `Group`, `LoggerDefinition`, `ResourceDefinition`, and `SubscriptionDefinition`) has a related `*Version` type. They use of the word *version* here is very confusing.
  - *These `*Version` types describe the actual resources*, and they each refer to a non-`*Version` that is usually very simple. i.e. a `AWS::Greengrass::GroupVersion` has a property called `GroupId` that is a `!Ref` to a `AWS::Greengrass::Group`
  - Several resources have an `InitialVersion` property that is of the `*Version` type, *not a reference to one.* The `InitialVersion` all report "Update requires: Replacement" meaning that changing the content of `InitialVersion` requires a complete delete and creation cycle for the parent object. Generally, they're not worth this. See [Appendix B](#appendix-b---example-usage-of-a-version) for a simple example.

# Appendix A - Cloudformation Thing Resource

There are three components to this.

First is the `AWS::CloudFormation::CustomResource` which is a python Lambda that is embedded into the template, and handles the creation of the certificate, thing, and related policies, and wires them all up, returning the certificate info including the private key. (It also handles tear down, but punts on updates.)

Note the heavy usage of `${AWS::StackName}` - this should likely be customized for your uses.

```yaml
  IoTThing:
    # Resource creates thing, certificate key pair, and IoT policy
    Type: AWS::CloudFormation::CustomResource
    Properties:
      ServiceToken: !GetAtt CreateThingFunction.Arn
      ThingName: !Sub "${AWS::StackName}_CoreThing"
  CreateThingFunction:
    Type: AWS::Lambda::Function
    Properties:
      Description: Create thing, certificate, and policy, return cert and private key
      Handler: index.handler
      Runtime: python3.6
      Role: !GetAtt LambdaExecutionRole.Arn
      Timeout: 60
      Code:
        ZipFile: |
          import sys
          import cfnresponse
          import boto3
          from botocore.exceptions import ClientError
          import json
          import logging
          logger = logging.getLogger()
          logger.setLevel(logging.INFO)

          policyDocument = {
              'Version': '2012-10-17',
              'Statement': [
                  {
                      'Effect': 'Allow',
                      'Action': 'iot:*',
                      'Resource': '*'
                  },
                  {
                      'Effect': 'Allow',
                      'Action': 'greengrass:*',
                      'Resource': '*'
                  }
              ]
          }

          def handler(event, context):
              responseData = {}
              try:
                  logger.info('Received event: {}'.format(json.dumps(event)))
                  result = cfnresponse.FAILED
                  client = boto3.client('iot')
                  thingName=event['ResourceProperties']['ThingName']
                  if event['RequestType'] == 'Create':
                      thing = client.create_thing(
                          thingName=thingName
                      )
                      response = client.create_keys_and_certificate(
                          setAsActive=True
                      )
                      certId = response['certificateId']
                      certArn = response['certificateArn']
                      certPem = response['certificatePem']
                      privateKey = response['keyPair']['PrivateKey']
                      client.create_policy(
                          policyName='{}-full-access'.format(thingName),
                          policyDocument=json.dumps(policyDocument)
                      )
                      response = client.attach_policy(
                          policyName='{}-full-access'.format(thingName),
                          target=certArn
                      )
                      response = client.attach_thing_principal(
                          thingName=thingName,
                          principal=certArn,
                      )
                      logger.info('Created thing: %s, cert: %s and policy: %s' %
                          (thingName, certId, '{}-full-access'.format(thingName)))
                      result = cfnresponse.SUCCESS
                      responseData['certificateArn'] = certArn
                      responseData['certificateId'] = certId
                      responseData['certificatePem'] = certPem
                      responseData['privateKey'] = privateKey
                      responseData['thingName'] = thingName
                      responseData['thingArn'] = thing['thingArn']
                      responseData['iotEndpoint'] = client.describe_endpoint(endpointType='iot:Data-ATS')['endpointAddress']
                  elif event['RequestType'] == 'Update':
                      logger.info('Updating thing: %s' % thingName)
                      result = cfnresponse.SUCCESS
                  elif event['RequestType'] == 'Delete':
                      logger.info('Deleting thing: %s and cert/policy' % thingName)
                      response = client.list_thing_principals(
                          thingName=thingName
                      )
                      for i in response['principals']:
                          response = client.detach_thing_principal(
                              thingName=thingName,
                              principal=i
                          )
                          response = client.detach_policy(
                              policyName='{}-full-access'.format(thingName),
                              target=i
                          )
                          response = client.update_certificate(
                              certificateId=i.split('/')[-1],
                              newStatus='INACTIVE'
                          )
                          response = client.delete_certificate(
                              certificateId=i.split('/')[-1],
                              forceDelete=True
                          )
                          response = client.delete_policy(
                              policyName='{}-full-access'.format(thingName),
                          )
                          response = client.delete_thing(
                              thingName=thingName
                          )
                      result = cfnresponse.SUCCESS
              except ClientError as e:
                  logger.error('Error: {}'.format(e))
                  result = cfnresponse.FAILED
              logger.info('Returning response of: {}, with result of: {}'.format(result, responseData))
              sys.stdout.flush()
              cfnresponse.send(event, context, result, responseData)
```

Second is the `AWS::SecretsManager::Secret` that stores the private key for safe retrieval later.

```yaml
  IoTThingPrivateKeySecret:
    Type: AWS::SecretsManager::Secret
    Properties:
      Name: !Sub "${AWS::StackName}_PrivateKey"
      SecretString: !GetAtt IoTThing.privateKey
```

And third and least interesting is the `AWS::IAM::Role` that grants the `AWS::CloudFormation::CustomResource` lambda access to do what it needs to do.

```yaml
  LambdaExecutionRole:
    # Role used by CloudFormation created Lambda functions, used by the custom
    # resource functions to perform their objectives.
    # Overly permissive for iot:* and greengrass:* to reduce Statement complexity
    Type: AWS::IAM::Role
    Properties:
      AssumeRolePolicyDocument:
        Version: 2012-10-17
        Statement:
        - Effect: Allow
          Principal:
            Service: lambda.amazonaws.com
          Action: sts:AssumeRole
      Policies:
      - PolicyName: root
        PolicyDocument:
          Version: '2012-10-17'
          Statement:
          - Effect: Allow
            Action:
            - logs:CreateLogGroup
            - logs:CreateLogStream
            - logs:PutLogEvents
            Resource: arn:aws:logs:*:*:*
          - Effect: Allow
            Action:
            - iot:*
            Resource: "*"
          - Effect: Allow
            Action:
            - greengrass:*
            Resource: "*"
          - Effect: Allow
            Action:
            - ec2: DescribeReservedInstancesOfferings
            Resource: "*"
          - Effect: Allow
            Action:
            - iam:CreateRole
            - iam:AttachRolePolicy
            - iam:GetRole
            - iam:DeleteRole
            - iam:PassRole
            Resource: !Sub "arn:aws:iam::${AWS::AccountId}:role/greengrass_cfn_${AWS::StackName}_ServiceRole"
```

# Appendix B - Example usage of a `*Version`

Correct way:

```yaml
  MyGreengrassGroup:
    Type: "AWS::Greengrass::Group"
    Properties:
      Name: !Ref AWS::StackName
      RoleArn: !GetAtt MyGreengrassResourceRole.Arn

  GrrengrassGroupVersion:
    Type: AWS::Greengrass::GroupVersion
    Properties:
      GroupId: !Ref MyGreengrassGroup
      CoreDefinitionVersionArn: !Ref MyGreengrassCoreDefinitionVersion
      DeviceDefinitionVersionArn: !Ref MyDeviceDefinitionVersion
      FunctionDefinitionVersionArn: !Ref MyFunctionDefinitionVersion
      SubscriptionDefinitionVersionArn: !Ref MySubscriptionDefinitionVersion
      LoggerDefinitionVersionArn: !Ref MyLoggerDefinitionVersion
      ResourceDefinitionVersionArn: !Ref MyGPIOResourceDefinitionVersion
```

**Wrong way** with `IntialVersion` (see above for why):

```yaml
  MyGreengrassGroup:
    Type: "AWS::Greengrass::Group"
    Properties:
      Name: !Ref AWS::StackName
      RoleArn: !GetAtt MyGreengrassResourceRole.Arn
      InitialVersion:
        CoreDefinitionVersionArn: !Ref MyGreengrassCoreDefinitionVersion
        DeviceDefinitionVersionArn: !Ref MyDeviceDefinitionVersion
        FunctionDefinitionVersionArn: !Ref MyFunctionDefinitionVersion
        SubscriptionDefinitionVersionArn: !Ref MySubscriptionDefinitionVersion
        LoggerDefinitionVersionArn: !Ref MyTestLoggerDefinitionVersion
        ResourceDefinitionVersionArn: !Ref MyGPIOResourceDefinitionVersion
```