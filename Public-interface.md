Its the [object](https://github.com/eloylp/scirocco-pyclient/blob/master/sciroccoclient/client.py) received by actors once the client is instantiated. It describes the operations that are available.
   
* get
* get_all
* delete_one
* delete_all
* update_one
* pull
* push
    * At this operation populating [scirocco message](../blob/master/sciroccoclient/messages.py) object is needed
* ack