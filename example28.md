It is assumed that a rest/redfish object has been created and a login session has been initiated as mentioned `Writing the First Test <Writing-the-First-Test>`_ section.

Example 28: Set iLO NTP servers
===============================

The method **ex28_set_ilo_ntp_servers** takes an instance of rest object , iLO host/ip address, NTP server list, iLO login user name and iLO login password as arguments. 

::

  def ex28_set_ilo_ntp_servers(restobj, host, ntp_servers, login_account, login_password):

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

For each manager in the collection get the DateTimeService collection.

::

  status, headers, datetime = rest_get( restobj, manager['Oem']['Hp']['links']
                                        ['DateTimeService']['href'], None)

       
::

Prepare the request body with NTP server list provided and perform a PATCH request.

::

  request = {'StaticNTPServers': ntp_servers}
        print ('PATCH ' + json.dumps(request) + ' to ' +
               manager['Oem']['Hp']['links']['DateTimeService']['href'])
        status, headers, response = rest_patch(
            restobj, manager['Oem']['Hp']['links']['DateTimeService']['href'],
            request)
        print_extended_error(response)
        print ('\tChanges in pending settings require an iLO reset to become '
               'active.')

::
