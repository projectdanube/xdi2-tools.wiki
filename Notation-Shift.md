## Introduction

The **"Notation Shift"** refers to a change to the XDI graph model in which the following rules about inner roots and their serializations change:

* There are no more restrictions on how the source and target of a relational arc may be inside or outside an inner root (previously the source and target of a relational arc had to be inside the same inner root). This affects the structure of all constructs based on inner roots, i.e. messages, link contracts, and policies.
* The XDI DISPLAY "short notation" is abolished.
* The XDI/JSON "normal notation" is abolished.
* The "inner" serialization parameter is abolished.

This page describes how XDI graphs can be migrated through the Notation Shift.

## Notations Example

XDI DISPLAY "short notation" (abolished after the shift):

<pre>
[=]!:uuid:1111/[=]!:uuid:1111/($do$if$and$or/$true/({$msg}&lt;$secret&gt;&lt;$token&gt;&lt;$valid&gt;&/&/true))
[=]!:uuid:1111/[=]!:uuid:1111/($do$if$and$or/$true/({$msg}&lt;$sig&gt;&lt;$valid&gt;&/&/true))
[=]!:uuid:1111/[=]!:uuid:1111/($do/$all/)
[=]!:uuid:1111/[=]!:uuid:1111/($do$if$and/$true/({$from}/$is/[=]!:uuid:1111))
</pre>

XDI DISPLAY "normal notation" (only valid notation after the shift):

<pre>
([=]!:uuid:1111/[=]!:uuid:1111)$do/$all/
([=]!:uuid:1111/[=]!:uuid:1111)($do$if$and/$true){$from}/$is/[=]!:uuid:1111
([=]!:uuid:1111/[=]!:uuid:1111)($do$if$and$or/$true){$msg}&lt;$secret&gt;&lt;$token&gt;&lt;$valid&gt;&/&/true
([=]!:uuid:1111/[=]!:uuid:1111)($do$if$and$or/$true){$msg}&lt;$sig&gt;&lt;$valid&gt;&/&/true
</pre>

XDI/JSON "short notation" (only valid notation after the shift):

<pre>
{
  "[=]!:uuid:1111/[=]!:uuid:1111": [
    {
      "$do/$all": [
        ""
      ],
      "$do$if$and/$true": [
        {
          "{$from}/$is": [
            "[=]!:uuid:1111"
          ]
        }
      ],
      "$do$if$and$or/$true": [
        {
          "{$msg}&lt;$secret&gt;&lt;$token&gt;&lt;$valid&gt;&/&": true,
          "{$msg}&lt;$sig&gt;&lt;$valid&gt;&/&": true
        }
      ]
    }
  ]
}
</pre>

XDI/JSON "normal notation" (abolished after the shift):

<pre>
{
  "([=]!:uuid:1111/[=]!:uuid:1111)$do/$all": [
    "([=]!:uuid:1111/[=]!:uuid:1111)"
  ],
  "([=]!:uuid:1111/[=]!:uuid:1111)($do$if$and/$true){$from}/$is": [
    "([=]!:uuid:1111/[=]!:uuid:1111)($do$if$and/$true)[=]!:uuid:1111"
  ],
  "([=]!:uuid:1111/[=]!:uuid:1111)($do$if$and$or/$true){$msg}&lt;$secret&gt;&lt;$token&gt;&lt;$valid&gt;&/&": true,
  "([=]!:uuid:1111/[=]!:uuid:1111)($do$if$and$or/$true){$msg}&lt;$sig&gt;&lt;$valid&gt;&/&": true
}
</pre>

## Resources

The term **"old XDI2"** refers to an XDI2 server and/or graph based on the old graph model and serializations.

The term **"new XDI2"** refers to an XDI2 server and/or graph based on the new graph model and serializations.

The following links are useful for this process:
* An instance of the "old XDI2" web tools: http://xdi2.projectdanube.org/pre-notation-shift/
* An instance of the "new XDI2" web tools: http://xdi2.projectdanube.org/
* A snapshot of the "old XDI2" code base: https://github.com/projectdanube/xdi2/tree/snapshot-0.5-pre-notation-shift
* The xdi2-tools: https://github.com/projectdanube/xdi2-tools

## Client considerations

For XDI clients the following considerations apply:

1. XDI clients have to make sure they are sending XDI messages in either one of the supported formats after the shift, i.e. either what used be XDI DISPLAY "normal notation", or XDI/JSON "short notation".
1. The addresses of link contracts do NOT change, i.e. XDI clients refer to link contracts the same way before and after the shift.

## Release considerations

Need to create releases for: xdi2, xdi2-mongodb, xdi2-tools, sdk-csp, rn-registration-service, rn-member-graph-service

Also for xdi-js

## Manual process 1 ("editing")

To convert a single not very large graph, the following process should be used.

1. Obtain a serialization of the "old XDI2" graph (either "XDI/JSON" or "XDI DISPLAY" format) in a text file or clipboard.
1. For example, the graph can be copied out of an "old XDI2" admin web interface.
1. Open the "old XDI2" XDI Converter tool: http://xdi2.projectdanube.org/pre-notation-shift/XDIConverter
1. Paste the graph into the tool
1. As output format, select "XDI DISPLAY NSHIFT", click Go.
1. This returns the converted "new XDI2" graph.
1. For example, the "new XDI2" graph can then be copied into a "new XDI2" admin web interface.

## Manual process 2 ("messaging")

For large graphs, this process should be used instead of manual process 1.

1. Stop the XDI2 server.
1. Migrate the "old XDI2" server environment to "new XDI2".
1. Start the XDI2 server.
1. Open the "new XDI2" admin web interface. It should have a function to execute arbitrary messages against a messaging target. Alternatively, it is also possible to send "real" messages using an XDI client.
1. Using $del messages, remove 1. the /$is$ref/([+]!:uuid:0000) "I am" statement, and 2. all known link contracts in the graph.
1. Restart the XDI2 server. The BootstrapInterceptor should recreate the standard link contracts.
1. Manually recreate any non-standard link contracts using $set messages.

## Automatic process

To convert all graphs known to an XDI2 server, the following process should be used:

1. Deploy the xdi2-tools on the "old XDI2" server environment.
1. xdi2-tools itself is agnostic to either "old XDI2" or "new XDI2", but make sure it is using the "old XDI2" core code base.
1. Make sure xdi2-tools has access to the "old XDI2" server applicationContext.xml configuration file(s), as well as to all the XDI2 plugins used by the server (e.g. xdi2-mongodb, xdi2-connector-facebook, etc).
1. Make sure xdi2-tools has access to the persistence layer (e.g. MongoDB).
1. Stop the XDI2 server.
1. Launch xdi2-tools with the following parameters: rebuild-graphs text/xdinshift [path-to-applicationContext.xml]
1. This should rebuild all graphs into the "old XDI2" server environment. If individual graphs cannot be restored, xdi2-tools should skip them and print an exception.
1. Migrate the "old XDI2" server environment to "new XDI2".
1. Start the XDI2 server, and make sure everything looks good.
