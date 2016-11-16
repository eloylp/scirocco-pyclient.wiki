
An adapter for the urllib3 third party library

It abstracts our project from the third party library. If you look the file mentioned above you will find more classes. That classes are handlers for differents response and metada handling. 

As you may know , scirocco-server uses HTTP custom headers for metadata, that must be converted in a [metadata object](../blob/master/sciroccoclient/metadata.py#L95)