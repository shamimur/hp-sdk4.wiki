It is assumed that a rest/redfish object has been created and a login session has been initiated as mentioned in `Writing the First Test <Writing-the-First-Test>`_ section.


Example 17:Reset iLO
================================

The method **ex17_reset_ilo** takes an instance of rest object, iLO host/ ip address, iLO user name and password  as arguments.


::


    def ex17_reset_ilo(restobj, host, login_account, login_password):


::


The **collection** method is a generator function that returns collection members. In this example, the collection uri passed as an argument to collection() method is '/rest/v1/Managers' and it yields the inline items if present else yields the member links for each manager in the systems collection at /rest/v1/Managers. 

::


     for status, headers, manager, memberuri in collection(restobj, host,'/rest/v1/Managers', 
                                                          None,login_account, login_password):

::

Expected manager type is verified against  version 0 and 1 as version 1.0 will release soon.

::

           assert (get_type(manager) == 'Manager.0' or get_type(manager) == 'Manager.1')

::

Action reset request is added for the PATCH request body.

::

   action = {'Action': 'Reset'}

::
  
PATCH request for ILO reset is performed and response status is checked.

::

 print 'POST ' + json.dumps(action) + ' to ' + memberuri
        status, headers, response = rest_post(restobj,
                                              memberuri, None, action)
        print_extended_error(response)
        assert status == 200

::