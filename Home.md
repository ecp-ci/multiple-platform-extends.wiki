This example shows how to run across multiple platforms using common sections that are executed by both platforms.

These common sections of code are accessed using the extends gitlab-ci keyword.  It also shows dependencies and allows
other jobs to continue even if one of the paths fails.   This example also uses the allow_failure command which allows jobs to fail without halting the other jobs.  On multiple platforms, one may want the jobs on other platforms to continue even if a job on another platform fails.

This example is setup to run at ALCF.  To run elsewhere please change the tags and any variable settings to fit with your gitlab-ci environment.
