It is assumed that a rest/redfish object has been created and a login session has been initiated as mentioned in  `Writing the First Test <Writing-the-First-Test>`_ section.

Example 5: Change boot order
============================

This is an example from HpRestfulApiExamples.py that can be used to change system bios settings.

The method **ex1_change_bios_setting** takes an instance of rest object , iLO host/ ip address, bios property of interest, the new value for the bios property, iLO user name, password and bios password as arguments.


::


  def ex1_change_bios_setting(restobj, host, bios_property, value, login_account,
                            login_password, bios_password):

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

BIOS uri  gets retrieved from the collection.

::

        if ('links' not in system['Oem']['Hp'] or 'BIOS' not in
                system['Oem']['Hp']['links']):
            print ('\tBIOS Settings resource or feature is not supported on '
                   'this system')
            return
        bios_uri = system['Oem']['Hp']['links']['BIOS']['href']

::

Next get the BIOS settings through a restful GET request using the BIOS uri.

::
       
        status, headers, bios_settings = rest_get(restobj, bios_uri, None)

::

Check to make sure the bios property of interest  is supported, if not, its OK to PATCH it but it will generate an error if not implemented.

::

        if bios_property not in bios_settings:
            print ('\tBIOS Property "' + bios_property + '" is not supported ' 
                  'on this system')
            return

::

If this BIOS resource doesn't support PATCH (response header doesn't have PATCH),  get BIOS Settings.
        
::

        if not operation_allowed(headers, 'PATCH'):   
            bios_uri = bios_settings['links']['Settings']['href']
            status, headers, bios_settings = rest_get(restobj, bios_uri, None)
         
::

Only the BIOS property we want to change needs to be sent for PATCH request.

::

        new_bios_settings = dict()
        new_bios_settings[bios_property] = value
        request_headers = dict()
        if bios_password:
            bios_password_hash = hashlib.sha256(bios_password.encode()).hexdigest().upper()
            request_headers['X-HPRESTFULAPI-AuthToken'] = bios_password_hash

::

BIOS property and it's new value are passed as a PATCH request to the BIOS settings uri.

::

        print 'PATCH ' + json.dumps(new_bios_settings) + ' to ' + bios_uri
        status, headers, response = rest_patch(restobj, bios_uri,
                                               new_bios_settings)
        print 'PATCH response = ' + str(status)
        print_extended_error(response)
        assert status < 300

::




A successful PATCH response will set the BIOS property value to the new value provided in BIOS settings, however the BIOS setting changes will get affected only after a system reset or reboot.