# Automations

Automations are user-defined processes that will run scripts to perform quick or long-running actions.

At the very least, an automation contains a trigger and an action like run script:

<div class="mermaid">
graph TD;
    A[Every hour] --> B[Run Script: Delete file]
</div>

The purpose of an automation is to tie multiple actions together. Why wouldn't you just do it all in a script? Take the following instance:

<div class="mermaid">
graph TD;
    A[Manual trigger] --> B[Run Script: Gather Information]
    B --> C[Wait for approval]
    C --> D[Run Script: Delete File]
</div>

In this instance, the automation might be running for days while it waits for an approval from an end user. This cannot be all done in a script, so the automation is useful.

## Automation Cost Savings

Another key aspect of automations is the ability to add cost savings and track them. Most of the time when a process is automated there are cost-savings associated with the automation. If an automation saves $5 every time it runs, you want to track that somewhere! This will allow you to track how much money or time you're saving your company.

## Actionless Automations

There's also the concept of actionless automations. These are reporting-only automations that are run somewhere else. For instance, if you have a script that runs at logon on a server and want to track how often it runs and if it's successful, you can do that here.

<script src="../mermaid.min.js"></script>
<script>mermaid.initialize({startOnLoad:true});</script>