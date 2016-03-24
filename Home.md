# General Labs DHCP Portal - Website v0.01



These instructions were tested in but not limited to OpenSUSE 3.1 32bit.

## Introduction:
   
DHCP website portal includes the Add computer, Remove Computer, Replace Computer, Vlan Information pages, it integrates with the Diskless Stations Monitoring Webpage and the DHCP Server Side Script.
All changes made through this web page will be sent and retrieved from the labs database.

## Project Purpose

This guides serves to correctly setup the DHCP portal website under linux architecture.

### Installation:

## Getting root access

Every time you want to make a change in the system, you will need root access.
You can get this by doing the following:

* Open a command line program (console).
* Type
<pre>
  su -
</pre>

The console will now ask you for the password you selected at the installation, enter that password and press enter again.
The command line text will now be red indicating that you have now root access.

## Dependencies

First if not already installed, we need to the following dependencies: 
    <pre>
	Apache 
    Mariadb
    PHP</pre>


We can find detailed guides on each specific dependency in the Common wiki of Redmine.
* [[common:Apache2 OpenSUSE Installation]]

* [[Common:Mariadb OpenSUSE Installation]]

* [[Common:PHP5 OpenSUSE Installation]]

Once we have installed everything, is only a matter of placing the webpage "files":https://172.24.99.212/redmine/attachments/download/727/glabs_dhcp_portal_v02.zip into the apache2 root folder located at:
<pre> /srv/www/htdocs/</pre>

After we are done, we need to make sure that the labs.sql database is installed or migrated to MySQL, the following command is needed:

<pre> mysql -u root -p labs < <path/to>/labs.sql </pre>

If the command does not work, first create the database called 'labs' and then retry the command.

The webpage should now be functional, we can verify this simply by accessing it. 
First open your preferred browser and go to the following url:
<pre> localhost/main.php</pre>

The browser should load the log in page.

## Testing

In order to bypass the log-in page for testing purposes, make sure to modify the code of 'login.php' as follows:
<pre> Comment out the following part of the login.php code as shown below:
    
 /*
    if (($result = ldap_authenticate($user,$pass)) == NULL)
    {
        $errorMsg = 'Authorization Failed';
        $LOGGED_IN = 0;
        return;
    }

    # Set session variables
    $_SESSION['user'] = "<username>";      # e.g. octopus.tentacles@utb.edu
    $_SESSION['uid'] = uniqid();    # random number for session ID
    $_SESSION['logtime'] = time();  # Time of login
 */
</pre>

## Troubleshooting:

The commands below may be enabled to provide additional php error reporting on the webpage which may help the user while debugging changes to the code.

At the top of common.php (right after the php branch), add the following code:
<pre>ini_set('display_errors', 'On');
error_reporting(E_ALL)
</pre>

The 'labs' database must be loaded or created with the same tables in order for the page to work, if the database is not detected by the webpage, it will only load a white screen.

We need to make sure that we can access the server root folder otherwise we can solve this by executing as root:
<pre>
find /srv/www/htdocs/ -type d | xargs chmod 755
find /srv/www/htdocs/ -type f | xargs chmod 644
chown -R 'user' /srv/www/htdocs/
</pre>

In the future, make sure all files and directories have these permissions and ownership.

*Note:* Make sure to restart apache2 server after any major modification implemented by doing:
<pre>
systemctl restart apache2.service
</pre>