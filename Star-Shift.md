**WARNING: This is work-in-progress. Do NOT attempt to migrate graphs yet.**

## Introduction

The **"Star Shift"** changes the semantics of the **!** character from being a "context symbol" to being the "immutability symbol" that may appear after any context symbol. This also changes the format of "cloud numbers". Related to the Star Shift, another change is that peer roots may only contain a single contextual arc, e.g. **(=!:uuid:1111)** instead of **([=]!:uuid:1111)**.

This page describes how XDI graphs can be migrated through the Star Shift.

## Examples

Graph before the Star Shift:

<pre>
(=markus)/$ref/([=]!:uuid:1111)
([=]!:uuid:1111)/$is$ref/(=markus)
[=]!:uuid:1111[&lt;#email>]&lt;!:uuid:1111>&/&/"myemail1@test.com"
[=]!:uuid:1111[&lt;#email>]&lt;!:uuid:2222>&/&/"myemail2@test.com"
[=]!:uuid:1111[&lt;#email>]&lt;!:uuid:3333>&/&/"myemail3@test.com"
</pre>

Graph after the No Value Node Shift:

<pre>
(=markus)/$ref/(=!:uuid:1111)
(=!:uuid:1111)/$is$ref/(=markus)
=!:uuid:1111[&lt;#email>]&lt;*!:uuid:1111>&/&/"myemail1@test.com"
=!:uuid:1111[&lt;#email>]&lt;*!:uuid:2222>&/&/"myemail2@test.com"
=!:uuid:1111[&lt;#email>]&lt;*!:uuid:3333>&/&/"myemail3@test.com"
</pre>

## Resources

The term **"old XDI2"** refers to an XDI2 server and/or graph before the shift.

The term **"new XDI2"** refers to an XDI2 server and/or graph after the shift.

The following links are useful for this process:
* An instance of the "old XDI2" web tools: http://server.xdi2.org/pre-star-shift/
* An instance of the "new XDI2" web tools: http://server.xdi2.org/
* A snapshot of the "old XDI2" code base: https://github.com/projectdanube/xdi2/tree/snapshot-0.7-pre-star-shift
* The xdi2-tools: https://github.com/projectdanube/xdi2-tools

## Release considerations

Need to create releases for: xdi2, xdi2-tools

Also for xdi-js

## Manual process ("editing")

To convert a single not very large graph, the following process should be used.

1. Obtain a serialization of the "old XDI2" graph (either "XDI/JSON" or "XDI DISPLAY" format) in a text file or clipboard.
1. For example, the graph can be copied out of an "old XDI2" admin web interface.
1. Open the "old XDI2" XDI Converter tool: http://server.xdi2.org/pre-star-shift/XDIConverter
1. Paste the graph into the tool
1. As output format, select "XDI DISPLAY STARSHIFT", click Go.
1. This returns the converted "new XDI2" graph.
1. For example, the "new XDI2" graph can then be copied into a "new XDI2" admin web interface.

## Automatic process

To convert all graphs known to an XDI2 server, the following process should be used:

1. Deploy the xdi2-tools on the "old XDI2" server environment.
1. xdi2-tools itself is agnostic to either "old XDI2" or "new XDI2", but make sure it is using the "old XDI2" core code base.
1. Make sure xdi2-tools has access to the "old XDI2" server applicationContext.xml configuration file(s), as well as to all the XDI2 plugins used by the server (e.g. xdi2-mongodb, xdi2-connector-facebook, etc).
1. Make sure xdi2-tools has access to the persistence layer (e.g. MongoDB).
1. Launch xdi2-tools with the following parameters: backup-graphs mybackup.zip text/xdistarshift [path-to-applicationContext.xml]
1. This should output the file mybackup.zip, containing serialized "new XDI2" graphs
1. Look into the .zip file, make sure it contains the expected number of graphs, and open a few of them to see if they look good
1. Stop the XDI2 server, and migrate the "old XDI2" server environment to "new XDI2".
1. Manually clear the contents of the persistence layer (e.g. MongoDB).
1. Launch xdi2-tools with the following parameters: restore-graphs mybackup.zip [path-to-applicationContext.xml]
1. This should restore all graphs into the "new XDI2" server environment. If individual graphs cannot be restored, xdi2-tools should skip them and print an exception.
1. Start the XDI2 server, and make sure everything looks good.