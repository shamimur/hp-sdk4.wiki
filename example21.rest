It is assumed that a rest/redfish object has been created and a login session has been initiated as mentioned `Writing the First Test <Writing-the-First-Test>`_ section.

Example 18: Get iLO Event Log
=============================

The method **ex21_dump_ilo_event_log** takes an instance of rest object , iLO host/ ip address,  iLO login user name, iLO login password, and active flag as arguments.

::

  def ex21_dump_ilo_event_log(restobj, host, login_account, login_password):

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