Request adapter is , as said , an adapter for the urllib3 library. It has its own [reponse object](../blob/master/sciroccoclient/http/requestadapter.py#L151) to superior layers (http dao layer in this case).

It abstracts our project from the third party library. If you look the file mentioned above you will find more classes. That classes are handlers for differents response and metada handling. 

As you may know , scirocco-server uses HTTP custom headers for metadata, that must be converted in a [metadata object](../blob/master/sciroccoclient/metadata.py#L95)