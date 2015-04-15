## Introduction

The **"Link Contract Shift"** refers to a change to the XDI graph model in which the structure of link contract addresses has changed.

* Before the Link Contract Shift, link contracts used **$to** and **$from** words.
* After the Link Contract Shift, link contracts use **inner roots**.

This page describes how XDI graphs can be migrated through the Link Contract Shift.

## Examples

Before the Link Contract Shift:

<pre>
[=]!:uuid:1111$to[=]!:uuid:1111$from$do$if$and/$true/({$from}/$is/[=]!:uuid:1111)
[=]!:uuid:1111$to[=]!:uuid:1111$from$do$if$and$or/$true/({$msg}<$secret><$token><$valid>&/&/true)
[=]!:uuid:1111$to[=]!:uuid:1111$from$do$if$and$or/$true/({$msg}<$sig><$valid>&/&/true)
[=]!:uuid:1111$to[=]!:uuid:1111$from$do/$all/
</pre>

After the Link Contract Shift:

<pre>
[=]!:uuid:1111/[=]!:uuid:1111/($do$if$and$or/$true/({$msg}&lt;$secret&gt;&lt;$token&gt;&lt;$valid&gt;&/&/true))
[=]!:uuid:1111/[=]!:uuid:1111/($do$if$and$or/$true/({$msg}&lt;$sig&gt;&lt;$valid&gt;&/&/true))
[=]!:uuid:1111/[=]!:uuid:1111/($do/$all/)
[=]!:uuid:1111/[=]!:uuid:1111/($do$if$and/$true/({$from}/$is/[=]!:uuid:1111))

</pre>

## Resources

The term **"old XDI2"** refers to an XDI2 server and/or graph that still uses the **$to** and **$from** words for link contracts.

The term **"new XDI2"** refers to an XDI2 server and/or graph that uses **inner roots** for link contracts.

The following links are useful for this process:
* An instance of the "old XDI2" web tools: http://server.xdi2.org/pre-link-contract-shift/
* An instance of the "new XDI2" web tools: http://server.xdi2.org/
* A snapshot of the "old XDI2" code base: https://github.com/projectdanube/xdi2/tree/snapshot-0.4-pre-link-contract-shift
* The xdi2-tools: https://github.com/projectdanube/xdi2-tools

## Manual process 1 ("editing")

To convert a single not very large graph, the following process should be used.

1. Obtain a serialization of the "old XDI2" graph (either "XDI/JSON" or "XDI DISPLAY" format) in a text file or clipboard.
1. For example, the graph can be copied out of an "old XDI2" admin web interface.
1. Open the "old XDI2" XDI Converter tool: http://server.xdi2.org/pre-link-contract-shift/XDIConverter
1. Paste the graph into the tool
1. As output format, select "XDI DISPLAY LSHIFT", click Go.
1. This returns the converted "new XDI2" graph.
1. For example, the "new XDI2" graph can then be copied into a "new XDI2" admin web interface.

## Manual process 2 ("messaging")

For large graphs, this process should be used instead of manual process 1.

1. Stop the XDI2 server.
1. Migrate the "old XDI2" server environment to "new XDI2".
1. Start the XDI2 server.
1. Open the "new XDI2" admin web interface. It should have a function to execute arbitrary messages against a messaging target. Alternatively, it is also possible to send "real" messages using an XDI client.
1. Using $del messages, remove 1. the /$is$ref/([+]!:0000) "I am" statement, and 2. all known link contracts in the graph.
1. Restart the XDI2 server. The BootstrapInterceptor should recreate the standard link contracts.
1. Manually recreate any non-standard link contracts using $set messages.

## Automatic process

To convert all graphs known to an XDI2 server, the following process should be used:

1. Deploy the xdi2-tools on the "old XDI2" server environment.
1. xdi2-tools itself is agnostic to either "old XDI2" or "new XDI2", but make sure it is using the "old XDI2" core code base.
1. Make sure xdi2-tools has access to the "old XDI2" server applicationContext.xml configuration file(s), as well as to all the XDI2 plugins used by the server (e.g. xdi2-mongodb, xdi2-connector-facebook, etc).
1. Make sure xdi2-tools has access to the persistence layer (e.g. MongoDB).
1. Stop the XDI2 server.
1. Launch xdi2-tools with the following parameters: rebuild-graphs text/xdilshift [path-to-applicationContext.xml]
1. This should rebuild all graphs into the "old XDI2" server environment. If individual graphs cannot be restored, xdi2-tools should skip them and print an exception.
1. Migrate the "old XDI2" server environment to "new XDI2".
1. Start the XDI2 server, and make sure everything looks good.
