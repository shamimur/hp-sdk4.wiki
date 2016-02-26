It is assumed that a rest/redfish object has been created and a login session has been initiated as mentioned in  `Writing the First Test <Writing-the-First-Test>`_ section.

Example 22: Clear Integrated Management Log
==========================================

The method **ex22_clear_iml** takes an instance of rest object , iLO host/ ip address,  iLO user name and password.


::


  def ex22_clear_iml(restobj, host, login_account, login_password):

::


The **collection** method is a generator function that returns collection members. In this example, the collection uri passed as an argument to collection() method is '/rest/v1/Systems' and it yields the inline items if present else yields the member links for each system in the systems collection at /rest/v1/Systems. 

::


     for status, headers, system, memberuri in collection(restobj, host, '/rest/v1/Systems',
                                                        None, login_account, login_password):

::

Expected type is verified against  version 0 and 1 as version 1.0 will release soon.

::

           assert (get_type(system) == 'ComputerSystem.0' or get_type(system) == 'ComputerSystem.1')


::

Log Service uri  gets retrieved from the collection.

::

        if 'Logs' not in system['links']:
            print '\tLogs not available on system resource'
            return
        logsuri = system['links']['Logs']['href']

::

Next for each Log Service  get collection.
::
       
    for status, headers, log, memberuri in collection(restobj, host, logsuri, None, 
                                                      login_account, login_password):

::

Prepare the request body for POST. 
::

            action = {'Action': 'ClearLog'}
::

Perform POST request to clear the log.

::

  print 'POST ' + json.dumps(action) + ' to ' + memberuri
         status, headers, response = rest_post(restobj, memberuri, None, action)
         print_extended_error(response)
         assert status == 200

::