It is assumed that a rest/redfish object has been created and a login session has been initiated as mentioned `Writing the First Test <Writing-the-First-Test>`_ section.

Example 27: Set iLO time zone
=============================

The method **ex27_set_ilo_timezone** takes an instance of rest object , iLO host/ ip address,time zone, iLO login user name, iLO login password, and active flag as arguments. The method only works if iLO is not configured to take the time settings from DHCP v4 or v6.

::

  def ex27_set_ilo_timezone(restobj, host, olson_timezone, login_account, login_password):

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

  status, headers, datetime = rest_get( restobj, 
                                      manager['Oem']['Hp']['links']['DateTimeService']['href'],
                                      None)

       
::

Find the time zone  requested and update the time zone through a PATCH request.

::

  for timezone in datetime['TimeZoneList']:
            if timezone['Name'].startswith(olson_timezone):
                request = {'TimeZone': {'Index': timezone['Index']}}
                print ( 'PATCH ' + json.dumps(request) + ' to ' +
                         manager['Oem']['Hp']['links']['DateTimeService']['href'])
                status, headers, response = rest_patch( restobj,
                         manager['Oem']['Hp']['links']['DateTimeService']['href'],
                         request)
                print_extended_error(response)
                if status == 200:
                    print '\tiLO TimeZone set to ' + timezone['Name']
                return

::


