In order to get started with the Azure Connector for GeoEvent Server you must
deploy the transports and then import a configuration file that creates the
distinct connector types.

*Add the Azure transports to GeoEvent Server*

In this section, you will add the Azure transports to GeoEvent Server.

1.  In *GeoEvent Manager*, navigate to **Site** \> **Components** \>
    **Transports** and click **Add Local Transport**.

2.  Click **Choose Files** and browse to the *components* folder provided with
    this connector (…\\AzureConnectorForGeoEvent…\\components).

3.  Select the **azure-device-transport-10.5.0.jar** file and click **Open**.

4.  Click **Add** to add the new transport to GeoEvent Server. It will now
    appear in the list of *Transports*.

    *NOTE: The version number of the transport may differ from your version of
    GeoEvent Server and other transports. However, the Azure Connector is
    supported on all 10.5.x versions of GeoEvent Server.*

5.  Repeat steps 1-4 with each of the remaining transports in the *components*
    folder.

6.  In the search box enter **azure** and five transports should be displayed.


*Import the Connectors configuration file*

In this section, you will import a configuration file that creates the Azure
Connectors.

1.  In *GeoEvent Manager*, navigate to **Site** \> **Configuration Store** \>
    and click **Import Configuration**.

2.  Click **browse** and navigate to the *components* folder provided with this
    connector (…\\AzureConnectorForGeoEvent…\\components).

3.  Select the **connectors.xml** file and click **Next**.

4.  Select **Import Configuration** and click **Next**.

5.  Navigate to **Site** \> **Connectors.**

6.  In the search box enter **azure** and eight connectors should be displayed.