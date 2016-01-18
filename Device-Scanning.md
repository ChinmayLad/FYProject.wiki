The devices with API Level 21 and more can use Bluetooth LE.  
The startLeScan() and other features are deprecated.  
## **4 January 2016**  
**To do**: To implement the Android Bluetooth LE scan and also retrieve the rssi value.  
**Problem**: The code implemented does not scan the devices.  
**Description**: The callback code does not do anything and keeps the list empty. The problem might be because of 
* The list and callback thread mismatch.
* Wrong Implementation of ScanCallBack().
  
## **14 January 2016**
Used BluetoothGatt connection to connect with the server. The BLE module being used is MI Health Tracker.
Rssi Value is found when the readRemoteRssi() metod is called in onConnectionStateChange() method which is called as soon as the connection is established between the BLE and the android.  
**Problem faced:**
* The values are retrieved from the device. But the BLE gets disconnected after certain time on getting connected (Specifically after 29th iteration.).  
* The values are not shown in the UI Threading problem.