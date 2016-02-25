It is assumed that a rest/redfish object has been created and a login session has been initiated as mentioned in Writing the First Test section.

Example 8: Modify iLO user account
===============================

The method **ex9_modify_ilo_user_account** takes an instance of rest object , iLO host/ ip address, iLO login user name, iLO login account name to modify, new ILO login name, new user name, new password, remote console privilege, iLO configuration privilege, virtual media privilege, user configuration privilege and virtual power and reset privilege.

::

  def ex9_modify_ilo_user_account(restobj, host, login_account, login_password,
                               ,ilo_login_name_to_modify, new_ilo_loginname=None, 
                               new_username=None,new_password=None, irc=Nonee, cfg=None,
                               virtual_media=None, usercfg=None, vpr=None):
::

Get the collection for '/rest/v1/AccountService' through a call to  **rest_get** function.

::


     status, headers, obj = rest_get(restobj, '/rest/v1/AccountService', None)
     assert status == 200
     account_collection = obj['links']['Accounts']['href']

::

For each account in account service collection, get the account collection data.

::

  for status, headers, account, memberuri in collection(restobj, host, account_collection,
                                                        None, login_account,login_password):


::

For the requested account to modify create a PATCH request body by adding the requested fields with value.

::

      if account['UserName'] == ilo_login_name_to_modify:
            mod_user = {}
            mod_user_oemhp = {}
            mod_user_oemhp_privs = {}

            if new_password:
                mod_user['Password'] = new_password
            if new_loginname:
                mod_user['UserName'] = new_loginname

            if new_username:
                mod_user_oemhp['LoginName'] = new_username

            if irc != None:
                mod_user_oemhp_privs['RemoteConsolePriv'] = irc
            if virtual_media != None:
                mod_user_oemhp_privs['VirtualMediaPriv'] = virtual_media
            if cfg != None:
                mod_user_oemhp_privs['iLOConfigPriv'] = cfg
            if usercfg != None:
                mod_user_oemhp_privs['UserConfigPriv'] = usercfg
            if vpr != None:
                mod_user_oemhp_privs['VirtualPowerAndResetPriv'] = vpr
::

Assign the requested privileges to the  new user, by default only the login privilege is enabled.

::

    user['Oem']['Hp']['Privileges'] = {}
    user['Oem']['Hp']['Privileges']['RemoteConsolePriv'] = irc
    user['Oem']['Hp']['Privileges']['iLOConfigPriv'] = cfg
    user['Oem']['Hp']['Privileges']['VirtualMediaPriv'] = virtual_media
    user['Oem']['Hp']['Privileges']['UserConfigPriv'] = usercfg
    user['Oem']['Hp']['Privileges']['VirtualPowerAndResetPriv'] = vpr

::

Create the account through a POST request.

::

    print 'POST ' + json.dumps(user) + ' to ' + account_collection
    status, headers, response = rest_post(restobj, account_collection,
                                          None, user)
    print 'POST response = ' + str(status)
    print_extended_error(response)

::

For a successful POST response status, get the new account uri from the response header

::

  if status == 201:
        new_account_uri = headers['location']
        print 'Account ' + new_account_uri + ' created'

::

Get the new account resource through a GET request. it is possible that a future version of iLO will
simply return the new account resource in the create response.

::

        status, headers, acct = rest_get(restobj, urlparse.urlparse(new_account_uri).path,None)
        assert status == 200

::