# ZOWE Connector for IBM Aqua

Suppose you want to access an IBM mainframe and use Eclipse tooling. [IBM Explorer Aqua](https://www.ibm.com/docs/en/explorer-for-zos/3.3?topic=documentation-zos-explorer) provides several connectors: (s)ftp, z/OSMF, Remote System Explorer (RSE). 

But the mainframe you want to connect to only exposes its REST API (ZOWE) which is the case with IBMs [ZExplorer](https://ibmzxplore.influitive.com/). You would either have to use Visual Studio Code + ZOWE Explorer _or_: Use Aqua 3.3 and this plugin!

## Installation instructions
* Open IBM Explorer Aqua 3.3 and click "Help -> Install new Software ..."
* In "Work with:" type "https://tgmz.github.io/de.tgmz.aqua.connection.zowe/" and hit _Enter_
* Choose "ZOWE Connector for IBM Aqua Feature"

   ![Unbenannt](https://github.com/tgmz/de.tgmz.aqua.connection.zowe/assets/6095745/dc0d27a8-bab4-4f2f-a351-04c785e1c373)

* Accept the license agreements (Eclipse Public License EPL 2.0)
* The plugin isn't signend (yet) so please choose to trust it.
* Restart Aqua and open the "Host connections" view. You will find a new category "ZOWE"

  ![Unbenannt](https://github.com/tgmz/de.tgmz.aqua.connection.zowe/assets/6095745/1b8e80f3-ca7d-4d7e-800b-238e3d6b54ba)

* Add a new connection

  ![Unbenannt](https://github.com/tgmz/de.tgmz.aqua.connection.zowe/assets/6095745/66ffff11-0d4f-40a1-ab11-46bddadf773d)

* Click "Save and Connect" and type your credentials
* Done!

## Limitations
* In the z/OS Unix Files view symlinks are not displayed correctly. I haven't figuered out a way, how to compute a symlinks target with ZOWE.
* Condition code is not displayed in the jobs view

