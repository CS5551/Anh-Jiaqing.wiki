Jiqing Lyu   Class ID:14<br/>
Anh Tuan Nguyen   Class ID:19<br/>

***
## 1.Create your own firebase account enable authentication using email and password <br/>
![](https://github.com/CS5551/Anh-Jiaqing/blob/master/screenshot/5-1.png)<br/>
## 2.Plugin:Use at least one Cordova plugin. <br/>
Add the plugin:Notification<br/>
![](https://github.com/CS5551/Anh-Jiaqing/blob/master/screenshot/5-2.png)<br/>
Added successfully<br/>
![](https://github.com/CS5551/Anh-Jiaqing/blob/master/screenshot/5-3.png)<br/>
![](https://github.com/CS5551/Anh-Jiaqing/blob/master/screenshot/5-4.png)<br/>
Using the same method to add another plugin: Geolocation<br/>
![](https://github.com/CS5551/Anh-Jiaqing/blob/master/screenshot/5-7.png)<br/>

## 3.Save the results obtained from the step -2 into any of the cloud services like firebase Real Time Database/storageto the user’s respective account such that when he login again it should display the previously stored data.<br/>
### Create firebase application<br/>
![](https://github.com/CS5551/Anh-Jiaqing/blob/master/screenshot/Lab%205/Lab5_firebase_auth.PNG)<br/>
### Create Cloud Firestore Database<br/>
![](https://github.com/CS5551/Anh-Jiaqing/blob/master/screenshot/Lab%205/Lab5_firebase_database1.PNG)<br/>
![](https://github.com/CS5551/Anh-Jiaqing/blob/master/screenshot/Lab%205/Lab5_firebase_database2.PNG)<br/>
### Home page <br/>
Home page contains all items which were created by the user.<br/>
![](https://github.com/CS5551/Anh-Jiaqing/blob/master/screenshot/Lab%205/Lab5_home.PNG)<br/>
### Item Creation page <br/>
An item's detail will be saved on Firestore database. Data includes title, description and the user's current location (latitude and longitude) which are captured by Cordova plugin.<br/>
![](https://github.com/CS5551/Anh-Jiaqing/blob/master/screenshot/Lab%205/Lab5_create.PNG)<br/>
### Data on Firestore<br/>
![](https://github.com/CS5551/Anh-Jiaqing/blob/master/screenshot/Lab%205/Lab5_firebase_result.PNG)<br/>

***
Commit: The plugins help us to build apps with comfortable functions and components which we do not need to write them by ourselves, and the firebase served us with a online database and server to help save and control data we need to use in the application. 