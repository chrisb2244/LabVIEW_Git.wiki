This document was created by the [PetranWay Autodocumentation Utility](https://bitbucket.org/ChrisCilino/labview-auto-documentation/src/master/).





# Charter

This class is used to perform "git merge" commands.
This class can be overridden to provide variations in the handling of the merge process as required.



# Location

C:\PetranWay\Reuse Development\LabVIEW_Git\Merge Operations\Interface\Merge-Delegate.lvclass



# Private Data

See the [Class Report Design](https://bitbucket.org/ChrisCilino/labview-auto-documentation/wiki/User%20Documentation/Confluence%20Report%20Printouts/Class) for an explanation of [data name](https://bitbucket.org/ChrisCilino/labview-auto-documentation/wiki/User%20Documentation/Confluence%20Report%20Printouts/Class#markdown-header-private-data-name) and [type](https://bitbucket.org/ChrisCilino/labview-auto-documentation/wiki/User%20Documentation/Confluence%20Report%20Printouts/Class#markdown-header-private-data-type) syntax.

|Name|
|-|
|No Data For this Class|




# Members

|Member Name|Scope|Dynamic Dispatch|Must Override|Must Use Parent Implementation|Description \ Prototype|
|-|-|-|-|-|-|
|CMD Return|protected|FALSE|FALSE|FALSE|<img src="https://github.com/chrisb2244/LabVIEW_Git/wiki/Developer%20Resources/APIs/Images/Merge-Delegate%20Class%20Documentation/CMD%20Returnc.png" alt="CMD Returnc.png" width="32" hieght="32" />|
|| | | | ||
|| | | | ||
|Execute Git Command|protected|FALSE|FALSE|FALSE|<img src="https://github.com/chrisb2244/LabVIEW_Git/wiki/Developer%20Resources/APIs/Images/Merge-Delegate%20Class%20Documentation/Execute%20Git%20Commandc.png" alt="Execute Git Commandc.png" width="362" hieght="95" />|
|| | | | |This VI provides a wrapper for the Git Implementation "Execute Command" method, which is Community scope. It is used to allow the Git-Merge class hierarchy to act as delegates for the purpose of merging branches.|
|| | | | ||
|Merge|public|TRUE|TRUE, |FALSE|<img src="https://github.com/chrisb2244/LabVIEW_Git/wiki/Developer%20Resources/APIs/Images/Merge-Delegate%20Class%20Documentation/Mergec.png" alt="Mergec.png" width="364" hieght="63" />|
|| | | | |Perform a merge of the "Target" into the current branch. If Target is not specified, then the branch will merge "the remote-tracking branches that the current branch is configured to use as its upstream". See https://git-scm.com/docs/git-merge for more details. The Status Message is for display only, and cannot be guaranteed for use with scripting.|
|| | | | ||


