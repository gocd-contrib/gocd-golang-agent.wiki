## Data Structure

* Build:
  * Contains:
    * A BuildCommand need to be executed
    * BuildCommand execution context and where to to post back data during processing.
  * Fields (all fields except BuildCommand are string type):
    * **BuildId**: it is an unique identifier for this Build
    * **BuildLocator**: used in constructing AgentRuntimeInfo, when agent pings or reports status to server
    * **BuildLocatorForDisplay**: same with BuildLocator
    * **ConsoleUrl**: build console log (output of echo command) should be cached and flushed periodically to this url.
    * **ArtifactUploadBaseUrl**: when uploading artifacts, this is base url, the rest part of uploading url is defined in uploadArtifact command
    * **PropertyBaseUrl**: similar with ArtifactUploadBaseUrl, used in generateProperty command
    * **BuildCommand**: the build command need to be executed.

* BuildCommand
  * Fields:
    * **Name**: a string represents command name, should be lowercase characters. (see Constants)
    * **Args**: a string to string map, when value is a complex data structure (e.g. array), encode it as JSON string
    * **RunIfConfig**: GoCD's runIf configuration, see Constants for all valid values and GoCD document for how it works.
    * **SubCommands**: some commands may have sub commands, e.g. compose.
    * **WorkingDirectory**: all commands have working directory specified, it is a relative path to agent's working directory
    * **Test**: is a BuildCommand, most of time it is "test" command; Test command is a pre-test for running build command it belongs to. If Test command executed and failed, the build command it belongs to should not be executed. However, Test command execution result should not be propagated into existing build command execution context (e.g. should not fail build). Console output of Test command should not be merged into main build console log.
    * **OnCancel**: is a BuildCommand. User can define it on server side. When Build is canceled, OnCancel of current executing BuildCommand will be executed. When current BuildCommand is a sub command of another BuildCommand, then OnCancel of that BuildCommand will also be executed. Similar to Test command, OnCancel execution result will be ignored. Notice, console log of OnCancel BuildCommand should be merged into build console log. So that user can observe the OnCancel task execution.

## Constants

* Build Status Description:
  * "Passed"
  * "Failed"
  * "Cancelled"

* RunIfConfig Values:
  * "any"
  * "passed"
  * "failed"

* BuildCommand Names:
  * "compose"
  * "export"
  * "test"
  * "exec"
  * "echo"
  * "uploadArtifact"
  * "reportCurrentStatus"
  * "reportCompleting"
  * "mkdirs"
  * "cleandir"
  * "fail"
  * "secret"
  * "downloadFile"
  * "downloadDir"
  * "generateTestReport"
  * "generateProperty"

## Build Commands

To execute a build command, there are 3 phases:

* Pre-test command execution: 
  * 3 pre-tests:
     * If build is canceled, do not execute command, return without error
     * RunIfConfig: if current build status is mismatch with BuildCommand#RunIfConfig, then don't execute and return without error.
     * Test: if a Test command exists, execute the test command in a new context (or session), if test command execution failed, don't execute command and return without error.
* Execute command: the execution details various depending on command, see commands detail in the following section
* Handle OnCancel and Failure
  * If build is canceled, make sure build status is "Canceled" status and trigger OnCancel command if it existed.
  * If build is failed, log error info to console log (so that user can see details), and mark build status to "Failed". The following build commands will continue to be executed depending on RunIfConfig.

Command list:

  * "compose": This command groups a list of sub commands together.
    * No Args
    * Has a list of SubCommands
    * execution: loop through sub commands and execute them one by one.
    * when sub command report build failure, should continue to execute the rest sub commands.
  * "export": This command sets up environment variables for executing "exec" command.
    * 3 args: name, value and secure
    * all string type
    * when secure == "true", should mask value with "*******"
  * "test": This is designed to be a test command for testing file, directory or an "exec" command execution result.
    * 2 args: "flag", "left", one SubCommand in SubCommands list depending on "flag" value
    * string type
    * The flag value can be "-eq", "-neq", "-d", "-nd", "-f", "-nf".
    * when flag == "-f": "left" is a relative path to a file, test responses success when file exists
    * when flag == "-nf": similar with "-f", but only success when file does not exist
    * when flag == "-d": "left" is a relative path to a directory, test responses success when directory exists
    * when flag == "-nd": similar to "-d", but only success when directory does not exist.
    * when flag == "-eq": "left" is string content, a sub command exists in SubCommands list, execute the command and compare the execution output with value of "left".
    * when flag == "-neq": similar to "-eq", but only success when content does not match.
  * "exec"
  * "echo"
  * "uploadArtifact"
  * "reportCurrentStatus"
  * "reportCompleting"
  * "mkdirs"
  * "cleandir"
  * "fail"
  * "secret"
  * "downloadFile"
  * "downloadDir"
  * "generateTestReport"
  * "generateProperty"
