This document was created by the [PetranWay Autodocumentation Utility](https://bitbucket.org/ChrisCilino/labview-auto-documentation/src/master/).





# Charter

This merge operation only succeeds when a merge is possible without conflicts. In other cases, an error is returned.
Optionally, a merge commit can be created (this uses the "--no-ff" option), but this will still fail with this operation if there are conflicts.



# Location

C:\PetranWay\Reuse Development\LabVIEW_Git\Merge Operations\No-Conflicts Merge\No-Conflicts Merge.lvclass



# Private Data

See the [Class Report Design](https://bitbucket.org/ChrisCilino/labview-auto-documentation/wiki/User%20Documentation/Confluence%20Report%20Printouts/Class) for an explanation of [data name](https://bitbucket.org/ChrisCilino/labview-auto-documentation/wiki/User%20Documentation/Confluence%20Report%20Printouts/Class#markdown-header-private-data-name) and [type](https://bitbucket.org/ChrisCilino/labview-auto-documentation/wiki/User%20Documentation/Confluence%20Report%20Printouts/Class#markdown-header-private-data-type) syntax.

|Name|Description|Data Type|
|-|-|-|
|no-ff||Boolean|




# Members

|Member Name|Scope|Dynamic Dispatch|Must Override|Must Use Parent Implementation|Description \ Prototype|
|-|-|-|-|-|-|
|Set Create Merge Commit|public|FALSE|FALSE|FALSE|<img src="https://github.com/chrisb2244/LabVIEW_Git/wiki/Developer%20Resources/APIs/Images/No-Conflicts%20Merge%20Class%20Documentation/Set%20Create%20Merge%20Commitc.png" alt="Set Create Merge Commitc.png" width="473" hieght="47" />|
|| | | | ||
|| | | | ||
|Merge|public|TRUE|FALSE|FALSE|<img src="https://github.com/chrisb2244/LabVIEW_Git/wiki/Developer%20Resources/APIs/Images/No-Conflicts%20Merge%20Class%20Documentation/Mergec.png" alt="Mergec.png" width="364" hieght="63" />|
|| | | | |Perform a merge of the "Target" into the current branch. If Target is not specified, then the branch will merge "the remote-tracking branches that the current branch is configured to use as its upstream". See https://git-scm.com/docs/git-merge for more details. The Status Message is for display only, and cannot be guaranteed for use with scripting.|
|| | | | ||


