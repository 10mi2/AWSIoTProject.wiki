*This document is rough notes for now.*

# References

* Documentation: [Creating and Managing Jobs (CLI)](https://docs.aws.amazon.com/iot/latest/developerguide/manage-job-cli.html)
    * Different CLI example here: [Create and Track an AWS IoT Job](https://docs.aws.amazon.com/iot/latest/developerguide/ios-sdk-create-job.html)
* Javascript AWS SDK Docs: [Class: AWS.IoTJobsDataPlane](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/IoTJobsDataPlane.html)
* MQTT Topics: [Devices and Jobs](https://docs.aws.amazon.com/iot/latest/developerguide/jobs-devices.html)
* Maybe interesting, [Greengrass Discovery (Python IoT Device SDK)](https://github.com/aws/aws-iot-device-sdk-python/blob/master/samples/greengrass/basicDiscovery.py)
  * Apparently the Javascript IoT Device SDK [doesn't support GG endpoint discovery](https://github.com/aws/aws-iot-device-sdk-js/issues/198) directly, but the REST endpoint is [documented](https://docs.aws.amazon.com/greengrass/latest/developerguide/gg-discover-api.html).
* [aws iot start-signing-job](https://docs.aws.amazon.com/cli/latest/reference/signer/start-signing-job.html)

# Usage of Jobs from a Greengrass Lambda

The Greengrass Lambda SDK only explicitly support messaging and device-shadow operations, and handles the AWS authentication and authorization (AUTH). Because of this and that the [AWS IoT Device SDK](https://github.com/aws/aws-iot-device-sdk-js) also handles AUTH, and in an incompatible way, in order to access the [Job](https://github.com/aws/aws-iot-device-sdk-js#job) functionality from within a Lambda the [AWS SDK](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/IoTJobsDataPlane.html) must be used.

## Example code of using AWS.IoTJobsDataPlane from Greengrass Lambda (Javascript)

```javascript
// The thing name is put into the environment
const thingName = process.env["AWS_IOT_THING_NAME"];

// Create the iot constant
const iot = new AWS.Iot();
// Will be populated shortly
let iotjobsdataplane = undefined;

// Create an `async` wrapper function then call it immedately due
// to Node's restriction that `await` can only be used inside an `async` function
(async () => {
  try {
    // The Jobs-specific endpoint must be retrieved (can be cached)
    let { endpointAddress } = await iot
      .describeEndpoint({ endpointType: "iot:Jobs" })
      .promise();
    console.log(JSON.stringify({ endpointAddress }));

    // NOW the iotjobsdataplane object can be created
    iotjobsdataplane = new AWS.IoTJobsDataPlane({
      apiVersion: "2017-09-29",
      endpoint: endpointAddress
    });

    // To list jobs:
    // console.log("Loading jobs...");
    // let jobs = await iotjobsdataplane
    //   .getPendingJobExecutions({ thingName })
    //   .promise();
    // console.log(JSON.stringify({ jobs }));
    /* Example jobs structure:
    {
      jobs: {
        inProgressJobs: [],
        queuedJobs: [
          {
            jobId: "test3",
            queuedAt: 1111111111,
            startedAt: null,
            lastUpdatedAt: 1111111112,
            versionNumber: 1,
            executionNumber: 1
          }
        ]
      }
    }*/

    // go ahead and load the next job
    await loadNextJob();
  } catch (e) {
    throw e;
  }

  // call the async wrapper immediately
})();

// Reminder: Code here will possibly be executed *before* the contents of the async wrapper!

/**
 * Use startNextPendingJobExecution to load and accept the next job, and calls
 * `executeJob(...)` with the next job's `execution` structure if found.
 * @returns {Promise<null>} null
 */
async function loadNextJob() {
  if (!iotjobsdataplane) {
    return;
  }

  console.log("Loading next job...");

  try {
    let nextJob = await iotjobsdataplane
      .startNextPendingJobExecution({
        thingName
      })
      .promise();
    console.log(JSON.stringify({ nextJob }, null, "    "));

// Example nextJob structure:
// {
//   "data": {
//     "timestamp": 1111111111,
//     "execution": {
//       /* See executeJob description */
//     }
//   }
// };

    // If there is not another job,
    if (nextJob.execution) {
      console.log(`Job ID ${nextJob.execution.jobId} loaded`);

      executeJob(nextJob.execution);
    }
  } catch (e) {
    throw e;
  }
}

/**
 * Execute a job given an execution structure that has been received elsewhere
 *
 * @param {Object} execution - Structure provided from `startNextPendingJobExecution` or `$aws/things/${thingName}/jobs/notify-next`
 * @returns {Promise<null>} an empty promise
 *
 * @example
 * ```
 * const execution = {
 *   "jobId": "test4",
 *   "status": "QUEUED",
 *   "queuedAt": 1111111110,
 *   "lastUpdatedAt": 1111111113,
 *   "versionNumber": 1,
 *   "executionNumber": 1,
 *   "jobDocument": {
 *     // ...
 *   }
 * };
 * await executeJob(execution);
 * ```
 */
async function executeJob(execution) {
  let status = "REJECTED";

  if (execution.jobDocument) {
    // Note that startNextPendingJobExecution returns the execution.jobDocument as a string,
    // but the notify-next MQTT handler parses it into an object.
    let jobDocument =
    typeof execution.jobDocument === "string"
        ? JSON.parse(execution.jobDocument)
        : execution.jobDocument;
    /* do something with jobDocument */
    status = "SUCCEEDED";
  }

  console.log(`Marking Job ID ${execution.jobId} as ${status}`);

  await iotjobsdataplane
    .updateJobExecution({
      jobId: execution.jobId,
      thingName,
      status
    })
    .promise();

  console.log(`Marked Job ID ${execution.jobId} as ${status}`);
}

/**
 * This is the primary Labmda entry point, and is called for every incoming invocation.
 *
 * In this case, a subscription update is the trigger.
 *
 * *NOTE* Greengrass handlers are apparently not yet async-aware, so we need to use the callback.
 *
 * @param {String} event - contains the event payload as a String
 * @param {Object} context - context for this event
 * @param {Object} context.clientContext - contains the context info
 * @param {Object} context.clientContext.Custom - contains custom context
 * @param {String} context.clientContext.Custom.subject - contains the MQTT subject name
 * @param {function} callback - calleed as `callback(error, result)`
 * @returns {undefined} undefined
 */
exports.handler = (event, context, callback) => {
  if (
    !context ||
    !context.clientContext ||
    !context.clientContext.Custom ||
    !context.clientContext.Custom.subject
  ) {
    return callback(null, "whatever, no subject");
  }

  if (
    context.clientContext.Custom.subject ===
    `\$aws/things/${thingName}/jobs/notify-next`
  ) {
    console.log(
      `Topic ${context.clientContext.Custom.subject} is a job update`
    );
    let data = JSON.parse(event);
    console.log(JSON.stringify({ data }, null, "    "));

    // The job data is in the update, no need to retrieve it
    executeJob(data.execution);
  } else {
    console.log(
      `Topic ${
        context.clientContext.Custom.subject
      } was ignored`
    );
  }

  return callback(null, "done");
};

```
