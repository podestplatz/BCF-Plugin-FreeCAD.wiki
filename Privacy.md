This page is not what it might have seemed from its name. It does not explain multiple techniques with which the privacy of the user is protected, because there was no specific intention to do so. However, also don't think that this plugin will scoop up your data and sell it to some third parties, that it won't do!

I just had implemented some aspect that concerns privacy, which I didn't know where else I could mention it on the wiki. 

### Data collection

Before I present the one measure, currently implemented, I want to mention the data that the BCF standard is able to hold, that might endanger the user's privacy. 
If you have already read through the [XML Documentation Page](https://github.com/BuildingSMART/BCF-XML/tree/master/Documentation) then you can skip to the next section, otherwise read on. 

The most privacy infringing data that can be collected is: 
 - the user's email address (stored as `Author` or `ModifiedAuthor` element in `Topic` and `Comment` as `Author` or `ModifiedAuthor` or `CreationAuthor`)
 - the users authoring tool id (stored in a `Component` element in `viewpoint.bcfv` as `AuthoringToolId`)
 - the users system (stored in a `Component` element in `viewpoint.bcfv` as `OriginatingSystem`)

Other, not that serious stuff that can be stored are various references to files. The danger here is that absolute paths are entered as references that are specific to the user's system. This can already reveal a great deal about the setup of the system. However, the user also holds somewhat a responsibility to not enter references that are absolute paths on his/her system. 


### Measures

The intended behavior for modifying content of a BCF file is probably that with the change, the `ModifiedAuthor` element inside `Topic` is automatically set by the application. This is also done in this plugin. However, when the user wants to change the state of the BCF file, he/she is prompted to enter his/her E-Mail address. Here he/she has the option to enter a valid E-Mail or just leave it blank. 
If left blank only the `ModifiedDate` element is set. If already the `ModifiedAuthor` field was set, prior to the users change, then it is deleted. Otherwise it would be possible to own masquerade changes as someone other's. 

Regarding the `AuthoringToolId` and `OriginatingSystem`, data for both is not collected by the plugin. **Note**: For everyone in the future wanting to contribute to this plugin, please respect the user's privacy and don't implement this specific thing as feature. If you do then do it in a Opt-In kind of fashion. 