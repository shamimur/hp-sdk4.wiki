It is assumed that a rest/redfish object has been created and a login session has been initiated as mentioned in Writing the First Test section.

Example 11: Dump iLO nic states
===============================

The method **ex11_dump_ilo_nic** takes an instance of rest object , iLO host/ ip address,  iLO login user name, iLO login password.

::

  def ex11_dump_ilo_nic(restobj, host, login_account, login_password):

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

For each managers in manager collection new collection response is collected for member links ethernet NICs uri.

::

  
   for status, headers, nic, memberuri in collection(restobj, host,manager['links']
                                                     ['EthernetNICs']['href'], None, 
                                                     login_account, login_password):


::

Expected NIC type is verified against  interface 0 and 1.

::

   assert (get_type(nic) == 'EthernetNetworkInterface.0' or get_type(nic) == 
           'EthernetNetworkInterface.1')

::

Check the response for MacAddress, if found print it.

::

            if 'MacAddress' not in nic:
                print '\tNIC resource does not contain "MacAddress" property'
            else:
                print ('\t' + nic['Name'] + ' = ' + nic['MacAddress'] + '\t(' + nic['Status']
                       ['State'] + ')' )

::