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