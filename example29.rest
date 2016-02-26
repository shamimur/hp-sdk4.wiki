It is assumed that a rest/redfish object has been created and a login session has been initiated as mentioned in `Writing the First Test <Writing-the-First-Test>`_ section.

Example 29: Get power metrics average
=====================================

The method **ex29_get_powermetrics_average** takes an instance of rest object , iLO host/ip address, iLO login user name and iLO login password as arguments. 

::

  def ex29_get_powermetrics_average(restobj, host, login_account, login_password):
::

The **collection** method is a generator function that returns collection members. In this example, the collection uri passed as an argument to collection() method is '/rest/v1/Chassis' and it yields the inline items if present else yields the member links for each manager in the systems collection at /rest/v1/Chassis. 

::


     for status, headers, chassis, memberuri in collection(restobj, host,'/rest/v1/Chassis', 
                                                          None, login_account, login_password):

::

Expected chassis type is verified against  version 0 and 1 as version 1.0 will release soon.

::

           assert (get_type(chassis) == 'Chassis.0' or get_type(chassis) == 'Chassis.1')

::

For each chassis in the collection get the power metrics collection.

::

  status, headers, pwrmetric = rest_get( restobj, chassis['links']
                                         ['PowerMetrics']['href'], None)
       
::

Print the power metrics average.


::

        if ('PowerMetrics' not in pwrmetric or 'AverageConsumedWatts' not in
             pwrmetric['PowerMetrics'] or 'IntervalInMin' not in pwrmetric['PowerMetrics']):
             print ('\tPowerMetrics resource does not contain '
                   '"AverageConsumedWatts" or "IntervalInMin" property')
        else:
            print ('\t' + chassis['Model'] + ' AverageConsumedWatts = ' +
                   str(pwrmetric['PowerMetrics']['AverageConsumedWatts']) +
                   ' watts over a ' + str(pwrmetric['PowerMetrics']['IntervalInMin']) + 
                   ' minute' ' moving average')      

::
