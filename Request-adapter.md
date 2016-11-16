
An adapter for the urllib3 third party library

It abstracts our project from the third party library. If you look at [this file](../blob/master/sciroccoclient/http/requestadapter.py) you can find it and its dependencies.


As you may know , scirocco-server uses HTTP custom headers for metadata, that must be converted in a [metadata object](../blob/master/sciroccoclient/metadata.py#L95)