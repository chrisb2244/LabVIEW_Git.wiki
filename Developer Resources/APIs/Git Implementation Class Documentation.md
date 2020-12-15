This document was created by the [PetranWay Autodocumentation Utility](https://bitbucket.org/ChrisCilino/labview-auto-documentation/src/master/).





# Charter

Empty



# Location

C:\PetranWay\Reuse Development\LabVIEW_Git\Implementation\Git Implementation.lvclass



# Private Data

See the [Class Report Design](https://bitbucket.org/ChrisCilino/labview-auto-documentation/wiki/User%20Documentation/Confluence%20Report%20Printouts/Class) for an explanation of [data name](https://bitbucket.org/ChrisCilino/labview-auto-documentation/wiki/User%20Documentation/Confluence%20Report%20Printouts/Class#markdown-header-private-data-name) and [type](https://bitbucket.org/ChrisCilino/labview-auto-documentation/wiki/User%20Documentation/Confluence%20Report%20Printouts/Class#markdown-header-private-data-type) syntax.

|Name|Description|Data Type|
|-|-|-|
|Git Application||String|
|Top Directory||Path|
|Merge-Delegate||LabVIEW Class of type "Merge-Delegate"|




# Members

|Member Name|Scope|Dynamic Dispatch|Must Override|Must Use Parent Implementation|Description \ Prototype|
|-|-|-|-|-|-|
|CMD Return|community|FALSE|FALSE|FALSE|<img src="https://github.com/chrisb2244/LabVIEW_Git/wiki/Developer%20Resources/APIs/Images/Git%20Implementation%20Class%20Documentation/CMD%20Returnc.png" alt="CMD Returnc.png" width="32" hieght="32" />|
|| | | | ||
|| | | | ||
|Execute Command|community|FALSE|FALSE|FALSE|<img src="https://github.com/chrisb2244/LabVIEW_Git/wiki/Developer%20Resources/APIs/Images/Git%20Implementation%20Class%20Documentation/Execute%20Commandc.png" alt="Execute Commandc.png" width="420" hieght="79" />|
|| | | | ||
|| | | | ||
|Add|public|FALSE|FALSE|FALSE|<img src="https://github.com/chrisb2244/LabVIEW_Git/wiki/Developer%20Resources/APIs/Images/Git%20Implementation%20Class%20Documentation/Addc.png" alt="Addc.png" width="420" hieght="63" />|
|| | | | |Add specific files from the working tree to the index (stage the files). This operation prepares the index for an upcoming Commit operation.|
|| | | | ||
|Clone|public|FALSE|FALSE|FALSE|<img src="https://github.com/chrisb2244/LabVIEW_Git/wiki/Developer%20Resources/APIs/Images/Git%20Implementation%20Class%20Documentation/Clonec.png" alt="Clonec.png" width="420" hieght="63" />|
|| | | | |Clone a repository from the Remote URL. The repository will be cloned into the directory specified as the Target Directory, which should be either nonexistent or empty. Do not use the Status Message as a parseable output - it is for user information/display only and may change between versions.|
|| | | | ||
|Commit|public|FALSE|FALSE|FALSE|<img src="https://github.com/chrisb2244/LabVIEW_Git/wiki/Developer%20Resources/APIs/Images/Git%20Implementation%20Class%20Documentation/Commitc.png" alt="Commitc.png" width="420" hieght="47" />|
|| | | | |Create a new commit containing the current contents of the index.|
|| | | | ||
|Fetch|public|FALSE|FALSE|FALSE|<img src="https://github.com/chrisb2244/LabVIEW_Git/wiki/Developer%20Resources/APIs/Images/Git%20Implementation%20Class%20Documentation/Fetchc.png" alt="Fetchc.png" width="420" hieght="47" />|
|| | | | |Fetches (updates) a repository from the remote by name or URL. When no name is specified, the default remote will be used (this is often called "origin"). Do not use the Status Message as a parseable output - it is for user information/display only and may change between versions.|
|| | | | ||
|Merge|public|FALSE|FALSE|FALSE|<img src="https://github.com/chrisb2244/LabVIEW_Git/wiki/Developer%20Resources/APIs/Images/Git%20Implementation%20Class%20Documentation/Mergec.png" alt="Mergec.png" width="420" hieght="47" />|
|| | | | |Carry out a "git merge" operation using the behaviour of the Merge-Delegate class contained within this class' private data. By default, a "No-Conflicts" Merge Delegate is used. Git merge is the second half of a "git pull" operation.|
|| | | | ||
|Push|public|FALSE|FALSE|FALSE|<img src="https://github.com/chrisb2244/LabVIEW_Git/wiki/Developer%20Resources/APIs/Images/Git%20Implementation%20Class%20Documentation/Pushc.png" alt="Pushc.png" width="420" hieght="79" />|
|| | | | |Updates remote refs using local refs, while sending objects necessary to complete the given refs.  Repository can be the name of a remote (e.g. "origin") or a URL. If it is empty, then the value is taken from the configuration for the local repository (via branch.*.remote). If no configuration exists, then "origin" is used).|
|| | | | ||
|Reset|public|FALSE|FALSE|FALSE|<img src="https://github.com/chrisb2244/LabVIEW_Git/wiki/Developer%20Resources/APIs/Images/Git%20Implementation%20Class%20Documentation/Resetc.png" alt="Resetc.png" width="420" hieght="79" />|
|| | | | |Reset the state of the repository based on the Reset Mode and the current state. Hard will modify the local directory to match the Target. Soft will not modify the local directory, but will update HEAD. Mixed will move the HEAD to the Target, and update the index, but will not change the local directory contents.  Alternatively files can be specified to be reset - in this case, the file copies will be copied from Target to the index (what would be commited if a 'Git Commit' immediately followed).|
|| | | | ||
|Status|public|FALSE|FALSE|FALSE|<img src="https://github.com/chrisb2244/LabVIEW_Git/wiki/Developer%20Resources/APIs/Images/Git%20Implementation%20Class%20Documentation/Statusc.png" alt="Statusc.png" width="420" hieght="55" />|
|| | | | |Show the working tree status. From git-scm.com/docs/git-status: Displays paths that have differences between the index file and the current HEAD commit, paths that have differences between the working tree and the index file, and paths in the working tree that are not tracked by Git (and are not ignored by gitignore). The first are what you would commit by running git commit; the second and third are what you could commit by running git add before running git commit.|
|| | | | ||
|Tag|public|FALSE|FALSE|FALSE|<img src="https://github.com/chrisb2244/LabVIEW_Git/wiki/Developer%20Resources/APIs/Images/Git%20Implementation%20Class%20Documentation/Tagc.png" alt="Tagc.png" width="420" hieght="95" />|
|| | | | |Create, list, delete or verify the signature of a tag object. By default, use this VI to create annotated tags that can be pushed using Push together with the tags option. A signed tag requires a GnuPG key associated with your committer identity, found via your git-configuration. See https://git-scm.com/docs/git-tag for further details.|
|| | | | ||
|Message to Message Option|private|FALSE|FALSE|FALSE|<img src="https://github.com/chrisb2244/LabVIEW_Git/wiki/Developer%20Resources/APIs/Images/Git%20Implementation%20Class%20Documentation/Message%20to%20Message%20Optionc.png" alt="Message to Message Optionc.png" width="305" hieght="35" />|
|| | | | ||
|| | | | ||
|Parse Push Refspecs|private|FALSE|FALSE|FALSE|<img src="https://github.com/chrisb2244/LabVIEW_Git/wiki/Developer%20Resources/APIs/Images/Git%20Implementation%20Class%20Documentation/Parse%20Push%20Refspecsc.png" alt="Parse Push Refspecsc.png" width="380" hieght="70" />|
|| | | | ||
|| | | | ||
|Upstream Error Message|private|FALSE|FALSE|FALSE|<img src="https://github.com/chrisb2244/LabVIEW_Git/wiki/Developer%20Resources/APIs/Images/Git%20Implementation%20Class%20Documentation/Upstream%20Error%20Messagec.png" alt="Upstream Error Messagec.png" width="230" hieght="35" />|
|| | | | |Provide a message for the Error case in API operations, when the operation receives an error on the input wire.|
|| | | | ||
|Format Paths|protected|TRUE|FALSE|FALSE|<img src="https://github.com/chrisb2244/LabVIEW_Git/wiki/Developer%20Resources/APIs/Images/Git%20Implementation%20Class%20Documentation/Format%20Pathsc.png" alt="Format Pathsc.png" width="412" hieght="51" />|
|| | | | |Converts an array of paths to a string that can be used to provide a "pathspec" element for Git commands.|
|| | | | ||
|Add Options|public|FALSE|FALSE|FALSE|<img src="https://github.com/chrisb2244/LabVIEW_Git/wiki/Developer%20Resources/APIs/Images/Git%20Implementation%20Class%20Documentation/Add%20Optionsc.png" alt="Add Optionsc.png" width="32" hieght="32" />|
|| | | | |Set of implemented options for the Git Add operation. These settings will not force a configured true option in your gitconfig to be set false - they can only be used to force an option to be used (not not used).  **All**: "--all". Add, modify or remove index entries as needed to match the working tree.  **Force**: "--force". Allow adding ignored files.  **Intent Only**: "--intent-to-add". Don't stage the file - just add an empty object to the index at this path. The path must exist!  **Continue on Error**: "--ignore-errors". Don't abort if an error occurs indexing files. Continue through the full list of files. The return value will still be non-zero if this occurs.|
|| | | | ||
|Force Mode|public|FALSE|FALSE|FALSE|<img src="https://github.com/chrisb2244/LabVIEW_Git/wiki/Developer%20Resources/APIs/Images/Git%20Implementation%20Class%20Documentation/Force%20Modec.png" alt="Force Modec.png" width="32" hieght="32" />|
|| | | | ||
|| | | | ||
|Output Type|public|FALSE|FALSE|FALSE|<img src="https://github.com/chrisb2244/LabVIEW_Git/wiki/Developer%20Resources/APIs/Images/Git%20Implementation%20Class%20Documentation/Output%20Typec.png" alt="Output Typec.png" width="32" hieght="32" />|
|| | | | ||
|| | | | ||
|Push Options|public|FALSE|FALSE|FALSE|<img src="https://github.com/chrisb2244/LabVIEW_Git/wiki/Developer%20Resources/APIs/Images/Git%20Implementation%20Class%20Documentation/Push%20Optionsc.png" alt="Push Optionsc.png" width="32" hieght="32" />|
|| | | | ||
|| | | | ||
|Reset Mode|public|FALSE|FALSE|FALSE|<img src="https://github.com/chrisb2244/LabVIEW_Git/wiki/Developer%20Resources/APIs/Images/Git%20Implementation%20Class%20Documentation/Reset%20Modec.png" alt="Reset Modec.png" width="32" hieght="32" />|
|| | | | ||
|| | | | ||
|Tag Operation|public|FALSE|FALSE|FALSE|<img src="https://github.com/chrisb2244/LabVIEW_Git/wiki/Developer%20Resources/APIs/Images/Git%20Implementation%20Class%20Documentation/Tag%20Operationc.png" alt="Tag Operationc.png" width="32" hieght="32" />|
|| | | | ||
|| | | | ||
|Set Git Application|public|FALSE|FALSE|FALSE|<img src="https://github.com/chrisb2244/LabVIEW_Git/wiki/Developer%20Resources/APIs/Images/Git%20Implementation%20Class%20Documentation/Set%20Git%20Applicationc.png" alt="Set Git Applicationc.png" width="420" hieght="35" />|
|| | | | ||
|| | | | ||


