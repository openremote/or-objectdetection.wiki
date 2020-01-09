The following example explains step by step how to connect the Objectdetection module's HTTP API to the Open Remote Manager UI.  

1. The Objectdetection is running and the API is available on the IP address.

2. Login to the manager UI

3. Select the Assets tab and click Create asset at the top of the Asset list on the left

4. Set the following:
   * Asset name: HTTP API Objectdetection
   * Parent asset: Smart Building -> Smart Building and select 'OK'
   * Asset Type: Agent

5. Click Create asset at bottom of screen

6. Click Edit asset and add a new attribute:
   * Name: ObjectdetectionApi
   * Type: Http Client

7. Click Add attribute and then expand the new attribute (using button on the right of the attribute) then         configure the Attribute configuration by setting/adding configuration items as follows:

* HTTP base URI: https://"THE IP OF THE MACHINE WHERE Objectdetection IS RUNNING":3000


**Make sure you click Add item when creating new attribute configuration items.**

8. Click Save asset at the bottom of the screen
 
**You now have a basic HTTP API protocol ready to be linked to by asset attributes. If everything ios working the attribute will turn green if not it will go red**

**NOTE: The protocol configuration status will show as UNKNOWN until an attribute is linked and a request is made; or the HTTP Ping attribute configuration items are configured.**

9. Select the Smart Building -> Smart Building asset in the asset list

10. Click Edit asset in the top right

11. Add a new attribute:
* Name: NumberOfPeople
* Type: number

12. Click Add attribute and then expand the new attribute (using button on the right of the attribute) then add the following configuration items:

* Agent protocol link: HTTP API Objectdetection -> ObjectdetectionApi
* HTTP path: ObjectdetectionApi
* Polling interval (ms): 10000


NOTE: At this point you have enough to pull back the entire response of the Objectdetection API request but this is a JSON payload so we need to extract the number of people value from this using a filter

13. Add the following additional configuration item:
* Value filters: { "path": "$.main.people", "type": "jsonPath", "returnFirst": true }

**For adding more attributes like (Speed of objects or direction of moving) you can repeat the steps after step 10. One thing to keep in mind is to change the Value filters to the correct name for the "path"**
* Value filters: { "path": "$.main.**"NAME OF VALUE"**", "type": "jsonPath", "returnFirst": true }








 
