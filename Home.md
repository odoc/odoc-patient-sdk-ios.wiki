# Add oDoc SDK to your iOS project
## Prerequisites
* Xcode
* Make sure that your app meets the following requirements:
   * Targets iOS version 10.0 or later
   * Add the pod 
      ```pod
      pod 'oDocPatientSdk', '~> 1.0'
      ```
## How to communicate with oDoc SDK
* Initialize oDoc SDK through your Application view contoller.
	```Swift
	let odocsdk = oDocPatientSdk.shared;
	```
      
* Call OdocPatientSdk instance.  
	```Swift
	let sdkVC = try odocsdk.createVC();
	```
* Call instance parms 

     ### Mandatory parms.  
    ```Swift
	odocsdk.attachDelegate(withSuccess: { response in});
	```
	This Callback can be implemented as follows.
	```Java 
	odocsdk.attachDelegate(withSuccess: { response in
		String token = response[Properties.authToken] as? String;
		/* This token can be saved in any data source for next use. For example, UserDefaults can be used here. */

	    UserDefaults.standard.set(token, forKey: Properties.authToken)
    };
	```
     Make sure to import followings in order to work with callBack
 
	```Swift 
    import oDocPatientSdk;
	```
	```Swift
    oodocsdk.appId = “XXX”  
    odocsdk.authToken = “XXX”; 
    /* For signUp, you can pass an empty string to setAuthToken. Next time onwards, A valid auth token should be 
    passed here. */
    odocsdk.mode = .development
	```
     ### Optional Prams
	```Swift
     odocsdk.phoneNumber = “71XXXXXXX”
     odocsdk.firstName = “Damith”
     odocsdk.lastName = “Laksitha”
     odocsdk.jsonData = “”
	```
* Open oDoc app
	```Swift
     self.present(sdkVC, animated: true)
	```

 
