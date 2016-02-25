It is assumed that a rest/redfish object has been created and a login session has been initiated as mentioned in `Writing the First Test <Writing-the-First-Test>`_ section.


Example 13: Set UID light
=========================

The method **ex13_set_uid_light** takes an instance of rest object , iLO host/ ip address, boolean uid (FALSE for turn off  or TRUE for turn on), iLO user name and  password as arguments.


::


    def ex13_set_uid_light(restobj, host, uid, login_account, login_password):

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

Check if the system supports PATCH operation.

::

  assert operation_allowed(headers, 'PATCH')

::

Prepare the PATCH request header based on the requested UID state parameter.

::

        uid_state = dict()
        if uid:
            uid_state['IndicatorLED'] = 'Lit'
        else:
            uid_state['IndicatorLED'] = 'Off'

::

Perform the PATCH action, check the response

::

        print 'PATCH ' + json.dumps(uid_state) + ' to ' + memberuri
        status, headers, response = rest_patch(restobj, memberuri, uid_state)
        print 'PATCH response = ' + str(status)
        print_extended_error(response)
        assert status < 300

::
 
 