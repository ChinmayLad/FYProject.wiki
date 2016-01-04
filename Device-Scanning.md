The devices with API Level 21 and more can use Bluetooth LE.  
The startLeScan() and other features are deprecated.  
## **4 January 2016**  
**To do**: To implement the Android Bluetooth LE scan and also retrieve the rssi value.  
**Problem**: The code implemented does not scan the devices.  
**Description**: The callback code does not do anything and keeps the list empty. The problem might be because of 
* The list and callback thread mismatch.
* Wrong Implementation of ScanCallBack().