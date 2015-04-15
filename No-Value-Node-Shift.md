**WARNING: This is work-in-progress. Do NOT attempt to migrate graphs yet.**

## Introduction

The **"No Value Node Shift"** abolishes **value context nodes**. This affects the core graph model, storage, and serialization formats.

This page describes how XDI graphs can be migrated through the No Value Node Shift.

## Examples

Graph before the No Value Node Shift:

<pre>
=markus&lt;#name&gt;&amp;/&amp;/"Markus Sabadello"
=markus&lt;#email&gt;&amp;/&amp;/"markus.sabadello@gmail.com"
=markus/#friend/=drummond
</pre>

Graph after the No Value Node Shift:

<pre>
=markus&lt;#name&gt;/&amp;/"Markus Sabadello"
=markus&lt;#email&gt;/&amp;/"markus.sabadello@gmail.com"
=markus/#friend/=drummond
</pre>

## Resources

The term **"old XDI2"** refers to an XDI2 server and/or graph before the shift.

The term **"new XDI2"** refers to an XDI2 server and/or graph after the shift.

The following links are useful for this process:
* An instance of the "old XDI2" web tools: http://server.xdi2.org/pre-no-value-node/
* An instance of the "new XDI2" web tools: http://server.xdi2.org/
* A snapshot of the "old XDI2" code base: https://github.com/projectdanube/xdi2/tree/snapshot-0.7-pre-no-value-node
* The xdi2-tools: https://github.com/projectdanube/xdi2-tools

## Release considerations

Need to create releases for: xdi2, xdi2-mongodb, xdi2-tools, sdk-csp, rn-registration-service, rn-member-graph-service

Also for xdi-js

## Manual process ("editing")

To convert a single not very large graph, the following process should be used.

1. Obtain a serialization of the "old XDI2" graph (either "XDI/JSON" or "XDI DISPLAY" format) in a text file or clipboard.
1. For example, the graph can be copied out of an "old XDI2" admin web interface.
1. Open the "old XDI2" XDI Converter tool: http://server.xdi2.org/pre-no-value-node/XDIConverter
1. Paste the graph into the tool
1. As output format, select "XDI DISPLAY NVNSHIFT", click Go.
1. This returns the converted "new XDI2" graph.
1. For example, the "new XDI2" graph can then be copied into a "new XDI2" admin web interface.

## Automatic process

To convert all graphs known to an XDI2 server, the following process should be used:

1. Deploy the xdi2-tools on the "old XDI2" server environment.
1. xdi2-tools itself is agnostic to either "old XDI2" or "new XDI2", but make sure it is using the "old XDI2" core code base.
1. Make sure xdi2-tools has access to the "old XDI2" server applicationContext.xml configuration file(s), as well as to all the XDI2 plugins used by the server (e.g. xdi2-mongodb, xdi2-connector-facebook, etc).
1. Make sure xdi2-tools has access to the persistence layer (e.g. MongoDB).
1. Launch xdi2-tools with the following parameters: backup-graphs mybackup.zip text/xdinvnshift [path-to-applicationContext.xml]
1. This should output the file mybackup.zip, containing serialized "new XDI2" graphs
1. Look into the .zip file, make sure it contains the expected number of graphs, and open a few of them to see if they look good
1. Stop the XDI2 server, and migrate the "old XDI2" server environment to "new XDI2".
1. Manually clear the contents of the persistence layer (e.g. MongoDB).
1. Launch xdi2-tools with the following parameters: restore-graphs mybackup.zip [path-to-applicationContext.xml]
1. This should restore all graphs into the "new XDI2" server environment. If individual graphs cannot be restored, xdi2-tools should skip them and print an exception.
1. Start the XDI2 server, and make sure everything looks good.