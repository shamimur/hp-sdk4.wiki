It is assumed that a rest/redfish object has been created and a login session has been initiated as mentioned in `Writing the First Test <Writing-the-First-Test>`_ section.


Example 14: Get computer details
================================

The method **ex14_computer_details** takes an instance of rest object, iLO host/ ip address, iLO user name and password as arguments.


::


    def ex14_computer_details(restobj, host, login_account, login_password):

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

For each system for the systems collection print the details

::

  print '\tManufacturer:  ' + str(system['Manufacturer'])
        print '\tModel:  ' + str(system['Model'])
        print '\tSerial Number:  ' + str(system['SerialNumber'])
        if 'VirtualSerialNumber' in system:
            print ('\tVirtual Serial Number:  ' +
                   str(system['VirtualSerialNumber']))
        else:
            print ('\tVirtual Serial Number information not available on '
                   'system resource')
        print '\tUUID:  ' + str(system['UUID'])
        if 'VirtualUUID' in system['Oem']['Hp']:
            print '\tVirtualUUID:  ' + str(system['Oem']['Hp']['VirtualUUID'])
        else:
            print '\tVirtualUUID not available system resource'
        if 'AssetTag' in system:
            print '\tAsset Tag:  ' + system['AssetTag']
        else:
            print '\tNo Asset Tag information on system resource'
        print '\tBIOS Version: ' + system['Bios']['Current']['VersionString']
        print ('\tMemory:  ' + str(system['Memory']['TotalSystemMemoryGB']) +
               ' GB')
        print ('\tProcessors:  ' + str(system['Processors']['Count']) + ' x ' +
               str(system['Processors']['ProcessorFamily']))
        if 'Status' not in system or 'Health' not in system['Status']:
            print ('\tStatus/Health information not available in system '
                   'resource')
        else:
            print '\tHealth:  ' + str(system['Status']['Health'])

::

  
