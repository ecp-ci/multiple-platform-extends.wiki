This example shows how to run ECP gitlab-ci across multiple platforms using common sections that are executed by both platforms.  ECP gitlab-ci refers to the OnyxPoint enhanced gitlab version that contains many security and feature improvements which allow ECP users to run gitlab-ci across multiple laboratory resources safely.

These common sections of code are accessed using the extends gitlab-ci keyword.  It also shows dependencies and allows
other jobs to continue even if one of the paths fails.   This example also uses the allow_failure command which allows jobs to fail without halting the other jobs.  On multiple platforms, one may want the jobs on other platforms to continue even if a job on another platform fails.

This example is setup to run at ALCF.  To run elsewhere please change the tags and any variable settings to fit with your gitlab-ci environment.

In more detail, this example uses these features:
* Specify the stages for the CI pipeline: in this case there are two:  build and test
* only:  Specifies that this CI pipeline will 'only' run when initiated via the the web GUI (CI / CD -> Pipelines -> Run Pipeline).
* Specify the job control parameters, such as the batch scheduler environment variable settings and the tags which indicate which runner to use.  tags identify help to identify the platform and scheduler the runner corresponds to.
* The extends feature is used.  It is used to show how to run using two different platforms that share the same common base code - same code that is executed on/with two different platforms/runners.   Look for runner_platform1_shell and runner_platform2_batch to see what the platforms are.   
* It uses the allow_failure feature which allows jobs to fail without stopping the entire pipeline.  This may be useful when trying to run on multiple platforms where some jobs may fail on one platform, but you still want to see the results for the other platforms.

For more information contact me (Jim Galarowicz at jgalarowicz@newmexicoconsortium.org)